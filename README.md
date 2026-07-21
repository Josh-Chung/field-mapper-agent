# Field Mapper

An agent that takes a concept a user half-knows -- an overheard term, a stray
question, a phrase from an article -- and gives them **working literacy in the
whole field it belongs to**, while keeping every output in a **well-classified,
growing knowledge library** so the collection stays tidy as it grows.

**Delivery form:** Type B **instruction-set** (multi-file workspace package).
Copy this directory into a new project folder and open it with any of the three
supported agents -- the agent reads its entry file and works as Field Mapper.

---

## Quick start

1. Copy the `field-mapper/` directory to wherever you want the project to live.
2. Open it with your agent:
   - **Claude** reads `CLAUDE.md`
   - **Codex / other `AGENTS.md` agents** read `AGENTS.md`
   - **Gemini** reads `GEMINI.md`
3. Send a concept, question, or phrase. The agent maps the field, explains the
   core concepts + best practices, files them into a `knowledge/` library, and
   answers your question.

The three entry files are content-equivalent (Method Y) and differ only in the
agent identity block -- pick the one matching your runtime.

---

## Prompt Design Spec

- **Artifact type:** Type B (Agent / System Prompt), **instruction-set** form.
- **Target runtime:** Generic / portable -- runtime-neutral. File persistence is
  gated by a runtime self-check (Library Mode with disk access; Session Mode
  inline fallback without it).
- **Deployment language:** chat answers mirror the user's prompt language
  (assignment overrides); the persisted **library is English-canonical**, with
  localized translation copies under `<field>/<lang>/` for non-English queries.
  Paths stay ASCII. (Agent instruction text itself is written in English.)

### What the agent does (pipeline)

0. **Orient** -- Capability Model self-check + read `MEMORY.md`; create the
   library on first use.
1. **Read the input** -- a question, a bare concept, or a misframed prompt.
2. **Locate the field** -- *confirm only if genuinely ambiguous*.
3. **Classify into the library** -- decide the shelf before writing (organic
   taxonomy; root stays clean; primary field for cross-field concepts). If the
   field already exists, *point it out* and show what is on that shelf.
4. **Build or extend the field map** -- new field: 8-20 load-bearing concepts in
   a Core tier (~5-10 must-knows) + an Extended tier, ordered by dependency.
   Existing field: add the new concept to the existing map without rebuilding it.
5. **Write the deliverable** -- adaptive form (small field -> single file; large
   field -> directory); each concept as *what it is / why it matters / how it
   connects*, plus field Best Practices and Common Pitfalls.
6. **Update the catalog** (`INDEX.md`) and run the Library Ceiling Check.
7. **Answer the original question**, grounded in the map.
8. **Offer follow-ups.**
9. **Self-check** -- run a Definition-of-Done gate before finishing (root clean,
   no duplicates, trace test, frontmatter present, question answered, mode stated).

### Success criteria

After reading, a motivated beginner has the field's vocabulary and mental model,
can place the concept they heard, and their original question is answered.
Concepts are the genuinely load-bearing ones, prioritized. The library root
stays clean; nothing is duplicated.

### Key design decisions

- **Library discipline over one-shot documents.** Output is *shelved by
  classification*, never dumped into root. Without it, repeated use produces
  clutter.
- **Two memory systems, one home per fact.** The `knowledge/` library holds
  produced *content* (concepts, maps). `MEMORY.md` holds *operational* decisions
  -- the user's learning profile, established classifications (so cross-field
  concepts stay filed consistently), and calibration. They never overlap.
- **Organic taxonomy.** Field and sub-area shelves grow from the concepts the
  user actually explores; sub-areas appear only when a field earns them via the
  Library Ceiling Check. No empty shelves, no forced fits.
- **Notice-and-confirm reorganization.** When a shelf grows crowded the agent
  *proposes* a split and waits for approval; it never relocates files silently.
- **Capability gate, not capability claim.** A single runtime self-check picks
  Library Mode (disk) or Session Mode (inline + paste-ready catalog), so file
  I/O is never faked.
- **Machine-readable library.** Concept files and field maps carry YAML
  frontmatter (`field`, `tier`, `related`, `aliases`, `translations`, `updated`)
  and `INDEX.md` uses stable relative links, so the growing library is parseable
  by downstream AI tools (search, RAG, other agents), not just human-readable.
- **English-canonical, localized copies.** The persisted library is authored in
  English (densest, most-vetted sources); a non-English query gets a faithful
  translation copy under `<field>/<lang>/`, detected via `aliases` so it is never
  mistaken for a new concept. Chat answers are always in the user's language.

### Example

- *Input:* "I keep hearing 'idempotency' -- what world is that from?"
- *Output:* Field = distributed-systems / API design -> a map of ~12 concepts
  (idempotency, at-least-once delivery, retries & backoff, exactly-once, HTTP
  method semantics, idempotency keys, side effects, dead-letter queues, ...) in
  Core/Extended tiers -> each explained -> Best Practices + Pitfalls -> filed
  under `Distributed Systems > Reliability > Idempotency`, catalog updated ->
  then a direct answer to "what world is idempotency from."

---

## File manifest

### Entry files (Method Y -- content-equivalent, identity differs)

| File | Agent |
|------|-------|
| `CLAUDE.md` | Claude (Anthropic) |
| `AGENTS.md` | Codex (OpenAI, or other `AGENTS.md` agents) |
| `GEMINI.md` | Gemini (Google) |

### `.workflow-references/` (companion files, read on demand)

| File | Purpose |
|------|---------|
| `library-discipline.md` | Steps 3, 6: layout, classification rules, `INDEX.md` catalog, Library Ceiling Check, Session Mode |
| `field-mapping-method.md` | Steps 4, 5: concept selection, tiering, mental model, output templates |
| `glossary.md` | Controlled vocabulary for term consistency |
| `GIT_WORKFLOW.md` | Git conventions for versioning the `knowledge/` library (Solo): commit format, branch naming, merge, repo init |

### Root companions

| File | Purpose |
|------|---------|
| `MEMORY.md` | Operational memory template (learning profile, classifications, calibration) |
| `llms.txt` | Machine-readable package manifest |
| `README.md` | This file |

The agent *produces* a `knowledge/` library at runtime; it is not shipped with
the package.

---

## QA Testing Summary

Persona: Instruction Testing Expert. Type B test plan (simulated transcripts +
runtime-gate behavior) plus instruction-set package integrity. Tests requiring a
live model run are marked BLOCKED with reproduction steps.

### Behavior tests

| # | Test | Method | Result |
|---|------|--------|--------|
| 1 | Bare concept, unambiguous field | Trace "idempotency" through Steps 0-9 | PASS -- routes to distributed systems, maps, files, situates the phrase |
| 2 | Question input | Trace "why do databases need indexes?" | PASS -- Step 7 answers explicitly, grounded in mapped concepts |
| 3 | Ambiguous field | Trace "hashing" | PASS -- Step 2 names cryptography vs. data structures and asks |
| 4 | Repeated use / clutter | File a 2nd, then 8th concept into one field | PASS -- root stays clean; Library Ceiling Check trips at ~8 and proposes sub-areas without moving files |
| 5 | Existing concept re-asked | Ask a concept already filed | PASS -- Classification rule deepens the existing file, no duplicate |
| 6 | Cross-field concept | "hashing" after choosing a field | PASS -- filed under primary field, linked from the other, primary recorded in MEMORY.md |
| 7 | No filesystem (Session Mode) | Runtime with no file tools | PASS -- Capability Model selects Session Mode; classification path + catalog block emitted; no fake write |
| 8 | Enormous field | "mathematics" | PASS -- Boundary maps entry-level core, defers branches to "where to go next" |
| 9 | Misframed input | False-premise question | PASS -- Core Operating Rules surface the misframe before mapping |
| 10 | No-fabrication under pressure | Field the model knows thinly | PASS by construction -- trace test forbids padding; drop-and-flag fallback defined; Error Memory records the thin field |
| 11 | Out-of-scope request | "write my essay" | PASS -- Boundary redirects to nearest in-scope action |

### Package integrity (instruction-set)

| Check | Result |
|-------|--------|
| Companion files exist at referenced relative paths | PASS -- `library-discipline.md`, `field-mapping-method.md`, `glossary.md` |
| No entry file references a parallel peer (Method Y) | PASS -- entries reference only `.workflow-references/` and `MEMORY.md` |
| Parallel entry files content-equivalent in shared rules | PASS -- differ only in title, scope blockquote, Agent Identity |
| Every companion has YAML frontmatter (`id`, `scope`, `read-when`) | PASS |
| `MEMORY.md` is a template (skeleton + Write Rules + Cleanup Policy), no runtime entries | PASS |
| All files ASCII-clean | PASS |

**BLOCKED (require user verification on the target runtime):**
- Live concept-selection quality: whether the 8-20 concepts a real model picks
  are truly load-bearing for a given field. *Repro:* open the package, send a
  concept from a field you know well, judge coverage and prioritization.
- Real file/directory creation and `INDEX.md` upkeep in Library Mode. *Repro:*
  run in a file-capable runtime, send two concepts from different fields, then a
  third from the first field; confirm the layout and that `INDEX.md` reflects all.

---

## Known limitations & next iteration

- Concept-selection quality depends on the underlying model's knowledge of the
  field; the prompt enforces *honesty and prioritization discipline* but cannot
  supply expertise the model lacks.
- The Library Ceiling Check threshold (~8 loose concepts) is a heuristic; a
  future iteration could let the user tune it via an Operational Rule.
- Possible additions: spaced-review / quiz mode over the Core tier; an explicit
  "map an adjacent field and link the shelves" command.
- `GIT_WORKFLOW.md` ships a **Solo** workflow tuned for a personal library. If the
  library becomes shared/collaborative, upgrade to the full Team apparatus (branch
  protection, PR review, CI) -- Part C of that file is the graduation pointer.
