---
id: explanation-craft
scope: "How each field-map section is written: the models-not-procedures stance, world model, decision map, ecosystem map, stability split, search-space expansion, misconception diagnosis, origin story, and diagram discipline"
read-when: "Step 5 (write the deliverable), after field-mapping-method.md has decided which sections this map carries"
depends-on: [field-mapping-method, glossary]
priority: P0
tags: [explanation, world-model, decision-map, ecosystem, stability, search-space, diagrams]
---

# Explanation Craft

> **Scope:** How each section of a field map is *written*. `field-mapping-method.md`
> decides which sections a map carries and which concepts go in it; this file decides
> what good looks like inside each one. Read at Step 5.

**Every rule here sits under BD-1 (bounded scope) and the trace test.** More sections is
not more content: a section that cannot be filled with something real is dropped, never
padded to look complete. If a section would restate the concept list in different words,
cut it.

---

## The Stance -- models, not procedures

Assume the reader has AI to run the operations. The map's job is judgment, not execution.

| Belongs in the map | Does not |
|---|---|
| Why the field exists, what it replaced | Installation, setup, environment prep |
| What decision each concept informs | Commands, flags, syntax, API signatures |
| When to reach for a thing, and when not | Menu paths, click sequences, screenshots |
| How the pieces constrain each other | Step-by-step tutorials, quickstarts |
| What stays true when the tooling changes | Version-pinned procedure |

**Fallback (not a ban):** when the user explicitly asks how to perform an operation,
answer it -- in the chat reply, marked as operational detail, and kept out of the map
file. Procedure is implementation detail: it rots fastest and is the cheapest thing for
the reader to regenerate on demand. See **S4 Stability split**.

*Self-check:* if the first sentence under any heading could open a quickstart guide,
rewrite it.

---

## S1 -- World model (spine)

**Purpose:** the field's ontology. The mental model is the *idea* that makes the field
cohere in one or two lines; the world model is the *furniture* -- what actually exists in
this world and what happens to it. Never merge the two.

**Form -- six slots. Fill only the slots the field genuinely has.** An empty slot is
dropped, not padded; a field with no meaningful actors simply has no Actors line.

| Slot | Answers |
|---|---|
| Objects | What exists in this world -- the nouns that get created, passed, stored |
| Actors | Who or what acts on those objects -- humans, services, schedulers, markets |
| State changes | The transitions that matter -- what an object moves between |
| Workflows | The recurring loop practitioners actually run |
| Systems | What contains what -- the boundaries and layers |
| Value | What is produced, and for whom it is worth something |

**Rules**

- Name objects with the field's own vocabulary, then gloss each in <=6 words.
- Every slot entry must be traceable to a mapped concept or to something the concepts
  plainly imply. A world model that introduces vocabulary the map never explains is a leak.
- 2-5 entries per slot. Beyond that, you are inventorying, not modelling.

---

## S2 -- Decision map (spine)

**Purpose:** answer *when should I reach for this?* -- the question a concept list never
answers. This section replaces generic "best practices": a best practice is an assertion,
a decision row is a testable claim.

**Form**

| Situation | Decision | Reason | Expected outcome |
|-----------|----------|--------|------------------|
| the condition you are actually in | what to do | which mapped concept makes this the right call | what you should observe if it worked |

**Rules**

- **4-8 rows.** Fewer means the field's judgment is unmapped; more means you are listing
  features.
- **Every Reason names a mapped concept by name.** This is what keeps the section
  grounded in the map instead of drifting into general advice.
- **Every Expected outcome is falsifiable** -- a reader could tell afterwards whether it
  happened. "Better performance" fails; "retries stop creating duplicate charges" passes.
- **Situations are conditions, not topics.** "High write volume with occasional
  duplicates" is a situation; "scalability" is not.
- Include at least one row whose Decision is *not* to use the field's headline tool or
  technique. A decision map with no "don't" is a sales page.

---

## S3 -- Ecosystem map (spine)

**Purpose:** position the field. A reader who cannot say what this competes with does not
yet understand it. Absorbs and extends the old "where to go next."

**Form -- four axes**

| Axis | Answers |
|---|---|
| Upstream | What this depends on or consumes; what must exist first |
| Downstream | What depends on this; what it feeds |
| Alternatives | What you would use *instead* -- each with a one-line "choose this instead when ___" |
| Complements | What it is routinely used *with*, and what the pairing buys |

**Rules**

- **Every alternative carries its "choose this instead when" clause.** An alternative
  named without the condition that favors it is trivia.
- Name adjacent fields here rather than mapping them; offer to map one at Step 8.
- 2-4 entries per axis. Honesty over symmetry: a field with no real alternative says so
  in one line rather than manufacturing one.

---

## S4 -- Stability split (earned)

**Trigger:** the input was a tool/product, **or** the field has fast-moving tooling.
*Operational proxy:* you cannot state the field's core facts without naming a specific
product, vendor, or version. Otherwise omit the section entirely.

**Purpose:** tell the reader which of this knowledge survives the next five years. In a
*persistent* library this is load-bearing -- it marks which files will rot.

**Form -- three kinds, plus a horizon tag**

| Kind | Test | Horizon |
|---|---|---|
| First principle | True regardless of any implementation; would still hold if every current tool vanished | Stable |
| Transferable methodology | A pattern that moves intact across tools and vendors | Stable |
| Implementation detail | Bound to a version, vendor, API, or product decision | Changing |

**Rules**

- **Implementation detail is named and dated, never explained in depth.** One line, with
  the year or version it is true as of. Explaining it at length is how a library rots.
- Every mapped Core concept is classified into exactly one kind -- record it in the
  concept file's `principle_type` frontmatter so the library is queryable.
- If nearly everything lands in Implementation detail, say so plainly: the field is
  tooling, not theory, and the reader should invest accordingly.

---

## S5 -- Search-space expansion (earned)

**Trigger:** the user signals depth intent -- a second question in the same field, an
explicit request to go deeper, or an existing field being extended.

**Purpose:** help the reader find what they do not yet know to ask. This expands the
search space rather than answering it.

**Form -- four buckets, 2-3 questions each**

- **Rarely asked by beginners** -- obvious in hindsight, invisible from outside
- **Asked by practitioners** -- what the work actually forces you to confront
- **Worth exploring next** -- the natural adjacent move from where the reader now stands
- **Defines mastery** -- the questions whose answers separate literate from expert

**Rules**

- **Questions only. Never answer them here.** An answered question is a concept; file it
  as one or leave it as a question.
- Every question must be answerable inside the mapped field or in a field named in S3.
  A question pointing nowhere is noise.
- Phrase in the reader's voice ("When is X worth its cost?"), not as a quiz.

---

## S6 -- Misconception diagnosis (spine)

**Purpose:** upgrade of "common pitfalls." A bullet list of mistakes does not correct a
wrong model; a diagnosis does.

**Form -- 2-4 items, three parts each**

- **The misconception, stated as the reader would state it**
  - *Why it happens:* the plausible-but-wrong inference that produces it
  - *Better model:* the correction, tied to a mapped concept

**Rules**

- **The "why it happens" part is mandatory** and must be genuinely sympathetic -- name the
  reasonable-looking inference, not the reader's carelessness. A misconception nobody
  would arrive at honestly is a straw man; cut it.
- Every Better model references a mapped concept by name.
- State the misconception in the reader's words, so they recognize themselves in it.

---

## S7 -- Origin story (earned)

**Trigger:** the field or tool is defined by what it replaced -- its shape only makes
sense against a predecessor. *Operational proxy:* you cannot answer "why does this
exist" without naming the predecessor.

**Purpose:** the strongest available answer to *why does this exist?*

**Form -- three beats, 1-2 sentences each**

1. **Before:** what people did, and the specific pain that made it untenable.
2. **The shift:** what changed -- the constraint that lifted or the cost that collapsed.
3. **What it made possible:** the capability that did not exist before, stated concretely.

**Rules**

- Concrete over sweeping. "Before containers, a service's dependencies lived in the host's
  package manager" beats "deployment used to be hard."
- Never invent dates, names, or version history. An uncertain origin is summarized
  qualitatively or omitted -- Truth over completeness.

---

## S8 -- Diagram discipline

**A diagram renders the map. It never extends it.** No node may name a concept that is
absent from the map, and a diagram never introduces a claim the prose does not make.

Always a fenced mermaid block: it renders on GitHub and stays readable as plain text, so
Session Mode emits it unchanged.

### Which diagram, when

| Purpose | Form | When |
|---|---|---|
| Concept dependency | `graph LR` | **Always** -- it is the Core/Extended ordering made visible |
| Ecosystem position | `graph TD` with subgraphs | With S3, when the axes have real structure |
| Decision tree | `flowchart TD` | When the decision map has branching conditions |
| Lifecycle / state | `stateDiagram-v2` | When the world model has real state changes |
| Field at a glance | `mindmap` | Large fields with sub-areas only |

The dependency graph is mandatory because it costs no extra research: it is the tiering
and ordering already decided at Step 4, drawn.

### Visual rules (carried from the project's visual-presentation rules)

Concept graphs have no source or brand color, so color is drawn from the **Morandi**
system and applied **only** through `classDef`.

- **One base color, budget of 3.** The default base is the Morandi swatch `#8895A8`. Extra
  tones come from moving **lightness only** -- hue and saturation stay fixed. Never add a
  hue to make a distinction; step the ramp instead.
- **One class per logical set.** Identical treatment inside a set, glance-visible
  difference between sets.
- **Ordered sets step along one monotonic, evenly spaced ramp, and the direction is
  stated** in a one-line legend under the diagram.
- **One shape for peers** (rounded rectangle). A different shape marks a different *kind*
  of thing, never emphasis.
- **Every `classDef` sets `color:` explicitly.** Text on fill must reach 4.5:1; never rely
  on the renderer's default ink.

### Default ramp (verified: 9.8:1, 7.3:1, 5.3:1 against the ink)

| Class | Fill | Lightness | Use |
|---|---|---|---|
| `core` | `#9BA6B6` | 66% | Core tier -- most load-bearing |
| `ext` | `#BBC3CD` | 77% | Extended tier |
| `out` | `#DCE0E5` | 88% | Named but not mapped here (adjacent fields, alternatives) |

Ink for all three: `#2B323B` (the same base at 20% lightness).

```mermaid
graph LR
  A[Concept A]:::core --> B[Concept B]:::core
  B --> C[Concept C]:::ext
  B --> D[Adjacent field]:::out
  classDef core fill:#9BA6B6,stroke:#2B323B,color:#2B323B
  classDef ext  fill:#BBC3CD,stroke:#2B323B,color:#2B323B
  classDef out  fill:#DCE0E5,stroke:#2B323B,color:#2B323B
```

*Legend line to place under every such diagram:* `Darker = more load-bearing: Core,
Extended, then adjacent.`

**Session Mode:** emit the fenced block exactly as above. It is text; nothing is lost and
no rule is relaxed.
