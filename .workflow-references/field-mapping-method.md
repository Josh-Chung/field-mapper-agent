---
id: field-mapping-method
scope: "Concept-set selection criteria, Core/Extended tiering, field mental model, map composition (spine and earned sections), output templates for field map and concept files"
read-when: "Step 4 (build the field map) and Step 5 (write the deliverable); hand off to explanation-craft.md for how each section is written"
depends-on: [glossary, explanation-craft]
priority: P0
tags: [method, concept-selection, composition, templates]
---

# Field-Mapping Method

> **Scope:** How to choose a field's defining concepts, decide which sections the map carries, and lay it out. Read at Step 4 (build) and Step 5 (write). Goal: someone who understands every mapped concept has working literacy in the field.
>
> **Division of labor:** this file decides *what goes in the map*. `explanation-craft.md` decides *how each section is written* -- read it at Step 5.

---

## Concept-Set Selection

Pick the load-bearing set by three criteria, together:

1. **Coverage:** the set spans the field's main sub-areas -- sketch the sub-areas, ensure each is represented.
2. **Load-bearing:** prefer concepts many others depend on or that unlock several; one that only makes sense after five others is not a foundation.
3. **Bounded + tiered:** 8-20 total. **Core** (~5-10, must-know) + **Extended** (rest). Order each tier by dependency (prerequisites first).

**Trace test:** for each concept, state in one line why the field fails without it; if you can't, cut it. Never pad -- a smaller honest map beats a padded one.

---

## Field Mental Model

Before writing detail, capture the field's 1-2 **organizing ideas** -- the spine the concepts hang from (e.g. distributed systems: "the network is unreliable and nodes fail independently"). State it near the top of the map.

The mental model is the *idea*; the world model (next) is the *furniture*. Keep them separate -- see `explanation-craft.md` S1.

---

## Map Composition -- spine and earned sections

A field map is not a fixed template. It carries a **spine** every time, plus **earned** sections that appear only when their trigger fires.

**Spine (always present):**

| Section | One-line job |
|---------|--------------|
| Mental model | The 1-2 organizing ideas that make the field cohere |
| World model | The field's furniture: objects, actors, state changes, workflows, systems, value |
| Core + Extended concepts | The tiered, dependency-ordered concept set selected above |
| Concept dependency graph | The tiering and ordering, drawn (mermaid) |
| Decision map | Situation / Decision / Reason / Expected outcome |
| Ecosystem | Upstream / downstream / alternatives / complements |
| Misconceptions | Diagnosed, not merely listed |

**Earned (present only when the trigger fires):**

| Section | Trigger |
|---------|---------|
| Stability split | The input was a tool/product, **or** the field has fast-moving tooling. *Proxy:* you cannot state the field's core facts without naming a specific product, vendor, or version |
| Search-space expansion | The user signals depth intent: a second question in the field, an explicit "go deeper", or an existing field being extended |
| Origin story | The field or tool is defined by what it replaced. *Proxy:* you cannot answer "why does this exist" without naming the predecessor |

**Composition rules**

- **An untriggered section is absent, not empty.** Never leave a heading with a placeholder, a "N/A", or a sentence explaining why the section is missing.
- **Record what the map carries** in the `sections` frontmatter key, so the catalog and downstream tools can see the shape without parsing the body.
- **More sections is not more content.** Every section is still subject to BD-1 and the trace test: if a section cannot be filled with something real and specific to this field, drop it and say nothing.
- **Extending an existing field:** re-run the earned triggers. A second question in a field is itself the search-space trigger, so extending a map often adds a section as well as a concept.

---

## Output Form

- **Small/flat -> one field file** (`<field>/_map.md`): the full spine plus any earned sections, with all concepts inline.
- **Large/sprawling -> a directory:** `_map.md` holds the spine and earned sections plus the concept list; each Core concept gets its own file (sub-areas when warranted); Extended may share a file or be short map entries.

Either way the spine lives in `_map.md` -- the world model, decision map, and ecosystem describe the *field*, so they never move into a concept file.

Say which form and why.

---

## Output Templates

Adapt freely; keep the shape consistent. Render labels (headings, field/concept display names) in the active language; keep file/folder names ASCII-slugged.

**Machine-readability:** open every concept file and field map with the YAML frontmatter below; keep `INDEX.md` links as stable relative paths -- so the library is parseable by downstream AI tools (search, RAG, other agents), not only human-readable. Frontmatter keys stay ASCII; values may be localized. `related` lists concept slugs (filenames without the `.md`); `aliases` collect the concept's other-language names and synonyms (the cross-language join key); `translations` lists language codes that have a localized copy under `<field>/<lang>/`; `sections` lists which spine and earned sections this map carries; `stability` and `principle_type` record what will rot (see `explanation-craft.md` S4), letting a downstream tool list every implementation-bound concept whose `updated` has gone stale.

**Canonical + localized:** author the canonical map in English; a localized copy is a faithful translation of the canonical -- same structure, same slugs -- never an independent re-map.

### Field map -- `<field>/_map.md`

```markdown
---
field: <field-slug>
updated: <YYYY-MM-DD>
concept_count: <N>
stability: stable | mixed | fast-moving
sections: [world-model, decision-map, ecosystem, misconceptions, <earned sections carried>]
---

# <Field Name>

> <one-sentence definition of the field and what it is for>

**Filed under:** <classification path>
**Mental model:** <the 1-2 organizing ideas that make the field cohere>

## World model
- **Objects:** <the nouns that get created, passed, stored>
- **Actors:** <who or what acts on them>
- **State changes:** <the transitions that matter>
- **Workflows:** <the recurring loop practitioners run>
- **Systems:** <what contains what>
- **Value:** <what is produced, and for whom>

<omit any slot the field does not genuinely have>

## Core concepts (must-know)
1. **<Concept>** -- <one-line gist>. [details](<concept>.md)
...

## Extended concepts (rounds out literacy)
- **<Concept>** -- <one-line gist>.
...

## How the concepts depend on each other

```mermaid
graph LR
  <nodes and edges for the mapped concepts only>
  classDef core fill:#9BA6B6,stroke:#2B323B,color:#2B323B
  classDef ext  fill:#BBC3CD,stroke:#2B323B,color:#2B323B
  classDef out  fill:#DCE0E5,stroke:#2B323B,color:#2B323B
```

Darker = more load-bearing: Core, Extended, then adjacent.

## Decision map

| Situation | Decision | Reason | Expected outcome |
|-----------|----------|--------|------------------|
| <condition you are in> | <what to do> | <mapped concept that makes it right> | <what you observe if it worked> |

## Ecosystem
- **Upstream:** <what this depends on or consumes>
- **Downstream:** <what depends on this>
- **Alternatives:** <name> -- choose this instead when <condition>
- **Complements:** <name> -- the pairing buys <what>

## Common misconceptions
- **<the misconception in the reader's words>**
  - *Why it happens:* <the plausible-but-wrong inference>
  - *Better model:* <correction, tied to a mapped concept>

## Stability split          <- earned: fast-moving tooling, or a tool/product input
- **First principles:** <true regardless of implementation>
- **Transferable methodology:** <patterns that move across tools>
- **Implementation detail (changing):** <named and dated, one line each>

## What to ask next          <- earned: user signals depth intent
- **Rarely asked by beginners:** <questions only, never answers>
- **Asked by practitioners:** ...
- **Worth exploring next:** ...
- **Defines mastery:** ...

## Origin                    <- earned: the field is defined by what it replaced
<Before / The shift / What it made possible -- 1-2 sentences each>
```

Earned sections are **absent** when their trigger did not fire -- never present as an empty heading. The `<- earned:` comments above are guidance for you, not text to emit.

### Concept file -- `<field>/<concept>.md`

```markdown
---
field: <field-slug>
tier: core | extended
layer: 1 | 2 | 3                   # conceptual layer: 1 = foundation, 3 = built on the rest
principle_type: first-principle | methodology | implementation
related: [<concept-slug>, ...]
aliases: [<other-language names, synonyms>]
translations: [<lang-code>, ...]   # present when localized copies exist
updated: <YYYY-MM-DD>
---

# <Concept>

**Field:** <field> | **Tier:** Core | Extended

**What it is.** <plain definition a beginner can hold>

**Why it matters.** <its role in the field; what breaks without it>

**How it connects.** <links to sibling concepts: [<Concept>](<other>.md)>

**Example.** <one concrete, memorable instance -- when it clarifies>

**Watch out for.** <the common misunderstanding, if any>
```

### Localized copy -- `<field>/<lang>/<concept>.md`

A faithful translation of the English canonical -- same sections and slugs.

```markdown
---
field: <field-slug>
tier: core | extended
lang: <lang-code>
translation_of: ../<concept>.md
updated: <YYYY-MM-DD>
---

# <Concept, localized>

<translated body -- same structure as the canonical>
```

---

## Writing the sections

Section shapes are above; how to fill them well is in `explanation-craft.md`, read at Step 5. Two rules bind every section regardless:

- **Ground everything in the mapped concepts** -- reference them by name, so each section reinforces the map instead of drifting into general advice.
- **No procedure.** The map carries judgment, not execution: no installation, commands, syntax, menu paths, or step-by-step tutorials. If the user asks how to perform an operation, answer it in the chat reply and keep it out of the map file.

Note: the former **Best practices** section is now the **Decision map** -- a best practice is an assertion, a decision row is a testable claim -- and the former **Common pitfalls** bullets are now **diagnosed misconceptions**.
