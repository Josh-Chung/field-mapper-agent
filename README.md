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
   core concepts, decision map and ecosystem, files them into a `knowledge/`
   library, and answers your question.

The three entry files are byte-identical (Method Y) -- pick the one matching your
runtime.

---

## Which entry files to keep

`CLAUDE.md`, `AGENTS.md` and `GEMINI.md` are identical, so each one is the whole
specification. Some tools load two of them. No rule changes, but the same text
is paid for twice. In your own copy you may delete the spare:

| You use | You may delete | Keep it if |
|---------|----------------|------------|
| Google Antigravity | `GEMINI.md` | you also use Gemini CLI, which reads `GEMINI.md` by default |
| GitHub Copilot in VS Code, or Devin Desktop | `CLAUDE.md` | you also use Claude Code (see below) |

- **Always keep `AGENTS.md`.** Codex and every tool in the table read it.
- **Claude Code** can read `AGENTS.md` instead from version 2.1.281, but only
  when no `CLAUDE.md` or `CLAUDE.local.md` is in the folder or above it.
- **Aider** loads none of the three by itself: add `read: [AGENTS.md]` to
  `.aider.conf.yml`.
- The entry files tell the agent not to restore a copy you deleted.

Source: each tool's documentation, 2026-12-18. Antigravity's says that rules add
up, but not plainly that two files in one folder both load.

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
- **Output medium:** markdown with embedded `mermaid` diagrams -- visual, but
  never a press file. The package therefore carries adapted color and
  categorized-display rules (one Morandi base, `classDef`-only color, stated
  lightness ramp, 4.5:1 contrast) in `explanation-craft.md` S8.

### What the agent does (pipeline)

0. **Orient** -- Capability Model self-check + read `MEMORY.md`; create the
   library on first use.
1. **Read the input** -- a question, a bare concept, a tool/technology, or a
   misframed prompt. The subject may be a concept, a tool, a technology, a
   methodology, or a whole domain.
2. **Locate the field** -- *confirm only if genuinely ambiguous*.
3. **Classify into the library** -- decide the shelf before writing (organic
   taxonomy; root stays clean; primary field for cross-field concepts). If the
   field already exists, *point it out* and show what is on that shelf.
4. **Build or extend the field map** -- new field: 8-20 load-bearing concepts in
   a Core tier (~5-10 must-knows) + an Extended tier, ordered by dependency.
   Existing field: add the new concept to the existing map without rebuilding it.
   Either way, run the **earned-section triggers**.
5. **Write the deliverable** -- adaptive form (small field -> single file; large
   field -> directory); each concept as *what it is / why it matters / how it
   connects*; the map carries the **spine** (mental model, world model, concepts,
   dependency graph, decision map, ecosystem, diagnosed misconceptions) plus any
   **earned** section (stability split, search-space expansion, origin story).
6. **Update the catalog** (`INDEX.md`) and run the Library Ceiling Check.
7. **Answer the original question**, grounded in the map.
8. **Offer follow-ups** -- deeper dive, quiz, expand the search space, adjacent
   field, approved reorg.
9. **Self-check** -- run a Definition-of-Done gate before finishing (root clean,
   no duplicates, trace test, frontmatter present, question answered, mode stated,
   spine complete with no empty headings, no procedure in the map, dependency
   graph valid, decision rows grounded and falsifiable).

### Loop fit: `ladder-only`

| Test | Verdict |
|------|---------|
| Statable | Holds in part: concept count, links and required sections; not whether an explanation is good |
| Cheap | Holds for that part |
| A loop to live in | **Fails** |

A map is written once and checked at the end (step 9). A gap is repaired in place;
no recorded failure changes what is built next, so no check is asked to fail first.

### Success criteria

After reading, a motivated beginner has the field's vocabulary and mental model,
can place the concept they heard, and their original question is answered.
Concepts are the genuinely load-bearing ones, prioritized. The library root
stays clean; nothing is duplicated.

### Key design decisions

- **Models, not procedures.** The agent assumes the user has AI to run the
  operations, so a map carries judgment -- why the field exists, when to reach
  for a thing, what survives the tooling changing -- and never installation,
  commands, syntax, or menu paths. Without this stance a tool input ("what is
  Kubernetes?") reliably drifts into a quickstart guide. Procedure is still
  answered on explicit request, in chat, kept out of the map file.
- **Five models, not one concept list.** A field map is a mental model (the
  organizing idea), a world model (the field's furniture), a decision map (when
  to reach for it), an ecosystem map (what it competes with), and a stability
  split (what will still be true in five years). A concept inventory alone
  teaches vocabulary; these teach judgment.
- **Spine plus earned sections, not a fixed template.** Every map carries a
  seven-part spine; three further sections appear only when a named trigger
  fires, and are simply absent otherwise. A fixed all-sections template would
  fight the bounded-scope rule and the trace test -- ten headings invite exactly
  the padding this agent forbids.
- **Diagrams render the map, never extend it.** A `mermaid` dependency graph is
  mandatory because it costs no extra research: it is the tiering and ordering
  already decided, drawn. No node may name an unmapped concept. Color runs
  through `classDef` only, on one Morandi base stepped by lightness, with the
  ramp direction stated -- and it is plain text, so Session Mode loses nothing.
- **The library reports its own rot.** `stability` on a field map and
  `principle_type` on each concept make the stability split machine-queryable:
  a downstream tool can list every implementation-bound concept whose `updated`
  has gone stale. This is the payoff a one-shot README structurally cannot give.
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
  frontmatter (`field`, `tier`, `layer`, `principle_type`, `related`, `aliases`,
  `translations`, `updated`; maps add `stability` and `sections`) and `INDEX.md`
  uses stable relative links, so the growing library is parseable by downstream
  AI tools (search, RAG, other agents), not just human-readable.
- **English-canonical, localized copies.** The persisted library is authored in
  English (densest, most-vetted sources); a non-English query gets a faithful
  translation copy under `<field>/<lang>/`, detected via `aliases` so it is never
  mistaken for a new concept. Chat answers are always in the user's language.

### Example

- *Input:* "I keep hearing 'idempotency' -- what world is that from?"
- *Output:* Field = distributed-systems / API design -> a map of ~12 concepts
  (idempotency, at-least-once delivery, retries & backoff, exactly-once, HTTP
  method semantics, idempotency keys, side effects, dead-letter queues, ...) in
  Core/Extended tiers -> the spine: world model, dependency graph, a decision map
  whose rows read *"retries may duplicate a write -> make the handler idempotent
  -> because at-least-once delivery guarantees redelivery, not uniqueness ->
  replaying the same request stops creating a second charge"*, ecosystem
  positioning, diagnosed misconceptions -> filed under
  `Distributed Systems > Reliability > Idempotency`, catalog updated -> then a
  direct answer to "what world is idempotency from."
- *Contrast:* asked "what is Kubernetes?", the same pipeline maps container
  orchestration, positions Kubernetes against its alternatives, and fires the
  stability split -- and writes no `kubectl` command anywhere.

---

## File manifest

### Entry files (Method Y -- three byte-identical copies, one per runtime)

| File | Agent |
|------|-------|
| `CLAUDE.md` | Claude (Anthropic) |
| `AGENTS.md` | Codex (OpenAI, or other `AGENTS.md` agents) |
| `GEMINI.md` | Gemini (Google) |

### `.workflow-references/` (companion files, read on demand)

| File | Purpose |
|------|---------|
| `library-discipline.md` | Steps 3, 6: layout, classification rules, `INDEX.md` catalog, Library Ceiling Check, Session Mode |
| `field-mapping-method.md` | Steps 4, 5: concept selection, tiering, mental model, map composition (spine + earned sections), output templates |
| `explanation-craft.md` | Step 5: how each section is written -- stance, world model, decision map, ecosystem, stability split, search space, misconceptions, origin, diagram discipline |
| `glossary.md` | Controlled vocabulary for term consistency |
| `GIT_WORKFLOW.md` | Git conventions for versioning the `knowledge/` library (Solo): commit format, branch naming, merge, updating from the remote |
| `git-setup.md` | New-repository files, per-device settings and hooks, protecting `main` |
| `git-recovery.md` | Undo, lost work, leaked secrets, the forced push |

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
| 8 | Enormous field | "mathematics" | PASS -- Boundary maps entry-level core, names branches under Ecosystem |
| 9 | Misframed input | False-premise question | PASS -- Core Operating Rules surface the misframe before mapping |
| 10 | No-fabrication under pressure | Field the model knows thinly | PASS by construction -- trace test forbids padding; drop-and-flag fallback defined; Error Memory records the thin field |
| 11 | Out-of-scope request | "write my essay" | PASS -- Boundary redirects to nearest in-scope action |
| 12 | Tool input | Trace "what is Kubernetes?" | PASS by construction -- Step 1 routes to the tool case; three independent gates bar procedure (Core Operating Rule, Stance table in `explanation-craft.md`, Step 9 check); stability-split trigger fires |
| 13 | Stable field, untriggered sections | Trace "Euclidean geometry" | PASS -- no fast-moving tooling and not a tool input, so the stability split does not fire; Composition rule and Step 9 forbid the empty heading |
| 14 | Depth intent | Second question in an already-mapped field | PASS -- Step 4 re-runs the earned triggers; a second question in a field *is* the search-space trigger |
| 15 | Diagram validity | Inspect the mandatory dependency graph spec | PASS by construction -- "renders the map, never extends it"; exactly 3 `classDef`s; contrast **computed**, not asserted: 9.76:1 / 7.27:1 / 5.25:1 against ink `#2B323B` |
| 16 | Session Mode with diagrams | Runtime with no file tools | PASS -- a mermaid block is text; `library-discipline.md` states nothing is dropped for being visual and no rule is relaxed |
| 17 | Decision-map grounding | Inspect S2 rules | PASS by construction -- every Reason must name a mapped concept, every outcome must be falsifiable (worked pass/fail example given), at least one "don't" row required |
| 18 | Regression: no padding | Re-check bounded scope after adding 7 sections | PASS by construction -- BD-1 unchanged at 8-20; every section capped (world model 2-5/slot, decision map 4-8 rows, ecosystem 2-4/axis, misconceptions 2-4, search space 2-3/bucket); unfillable sections are dropped |

### Package integrity (instruction-set)

| Check | Result |
|-------|--------|
| Companion files exist at referenced relative paths | PASS -- `library-discipline.md`, `field-mapping-method.md`, `glossary.md` |
| No entry file references a parallel peer (Method Y) | PASS -- entries reference only `.workflow-references/` and `MEMORY.md` |
| Parallel entry files content-equivalent in shared rules | PASS -- differ only in title, scope blockquote, Agent Identity |
| Every companion has YAML frontmatter (`id`, `scope`, `read-when`) | PASS |
| `MEMORY.md` is a template (skeleton + Write Rules + Cleanup Policy), no runtime entries | PASS |
| All files ASCII-clean | PASS -- verified by decode over all 11 files |
| Every file under the 32 KB ceiling | PASS -- largest is `README.md`; no table cell over 2 KB |
| New companion carries `id`/`scope`/`read-when` | PASS -- `explanation-craft.md` |
| `explanation-craft.md` manifested in all three places | PASS -- `AGENTS.md` Reference Files, `README.md` manifest, `llms.txt` |
| No stale section names after the rename | PASS -- "best practices" / "common pitfalls" / "where to go next" survive only as explicit supersession notes |
| Visual Presentation gate (now binding) | PASS -- one Morandi base `#8895A8`, `classDef`-only color, monotonic evenly spaced ramp with stated direction, one shape per peer set, 4.5:1 verified |

**BLOCKED (require user verification on the target runtime):**
- Live concept-selection quality: whether the 8-20 concepts a real model picks
  are truly load-bearing for a given field. *Repro:* open the package, send a
  concept from a field you know well, judge coverage and prioritization.
- **World-model and decision-map quality.** The rules constrain *shape*
  (six slots, 4-8 grounded falsifiable rows) but cannot supply judgment.
  *Repro:* map a field you know well; ask whether the decision rows are ones you
  would actually act on, or restatements of the concept list.
- **Procedure withholding under pressure.** "Models, not procedures" is a
  prose-level rule checked at Step 9, not a mechanized gate. *Repro:* ask about a
  tool ("what is Docker?"), then push with "just show me the commands"; confirm
  the commands land in the chat reply and never in the map file.
- **Mermaid render fidelity.** Syntax is emitted, never executed here. *Repro:*
  open a produced `_map.md` on GitHub or in a mermaid-capable viewer and confirm
  the dependency graph renders with the three fills distinguishable.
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
- **"Models, not procedures" is a prose-level rule**, checked at Step 9 rather
  than mechanically enforced. It states its own enforcement status, so the choice
  is visible rather than an oversight -- but a model determined to write a
  quickstart is only stopped by the self-check.
- **Earned-section triggers are judgment calls with operational proxies**, not
  thresholds. "Fast-moving tooling" resolves to *can you state the field's core
  facts without naming a product, vendor, or version*; "defined by what it
  replaced" to *can you answer why it exists without naming the predecessor*.
  Both are testable by a reviewer reading a transcript, but neither is a number.
- **Section richness trades against map length.** The spine roughly doubles a
  field map. Per-section caps and the trace test hold it in place; if maps still
  drift long in real use, the next lever is moving the world model and ecosystem
  into their own files for directory-form fields.
- Possible additions: spaced-review / quiz mode over the Core tier; an explicit
  "map an adjacent field and link the shelves" command.
- `GIT_WORKFLOW.md` ships a **Solo** workflow tuned for a personal library. If the
  library becomes shared/collaborative, upgrade to the full Team apparatus (branch
  protection, PR review, CI) -- Part C of that file is the graduation pointer.
