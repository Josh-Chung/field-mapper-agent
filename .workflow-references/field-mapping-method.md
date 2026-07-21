---
id: field-mapping-method
scope: "Concept-set selection criteria, Core/Extended tiering, field mental model, output templates for field map and concept files"
read-when: "Step 4 (build the field map) and Step 5 (write the deliverable)"
depends-on: [glossary]
priority: P0
tags: [method, concept-selection, templates]
---

# Field-Mapping Method

> **Scope:** How to choose a field's defining concepts and write them up. Read at Step 4 (build) and Step 5 (write). Goal: someone who understands every mapped concept has working literacy in the field.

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

---

## Output Form

- **Small/flat -> one field file** (`<field>/_map.md`): overview, mental model, all concepts, best practices, pitfalls.
- **Large/sprawling -> a directory:** `_map.md` holds overview + mental model + concept list + best practices + pitfalls; each Core concept gets its own file (sub-areas when warranted); Extended may share a file or be short map entries.

Say which form and why.

---

## Output Templates

Adapt freely; keep the shape consistent. Render labels (headings, field/concept display names) in the active language; keep file/folder names ASCII-slugged.

**Machine-readability:** open every concept file and field map with the YAML frontmatter below; keep `INDEX.md` links as stable relative paths -- so the library is parseable by downstream AI tools (search, RAG, other agents), not only human-readable. Frontmatter keys stay ASCII; values may be localized. `related` lists concept slugs (filenames without the `.md`); `aliases` collect the concept's other-language names and synonyms (the cross-language join key); `translations` lists language codes that have a localized copy under `<field>/<lang>/`.

**Canonical + localized:** author the canonical map in English; a localized copy is a faithful translation of the canonical -- same structure, same slugs -- never an independent re-map.

### Field map -- `<field>/_map.md`

```markdown
---
field: <field-slug>
updated: <YYYY-MM-DD>
concept_count: <N>
---

# <Field Name>

> <one-sentence definition of the field and what it is for>

**Filed under:** <classification path>
**Mental model:** <the 1-2 organizing ideas that make the field cohere>

## Core concepts (must-know)
1. **<Concept>** -- <one-line gist>. [details](<concept>.md)
...

## Extended concepts (rounds out literacy)
- **<Concept>** -- <one-line gist>.
...

## Best practices
- <how the field is done well, as condition-action or imperative bullets>

## Common pitfalls
- <the mistakes newcomers reliably make>

## Where to go next
- <adjacent fields / deeper sub-fields, named but not mapped here>
```

### Concept file -- `<field>/<concept>.md`

```markdown
---
field: <field-slug>
tier: core | extended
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

## Field-Level Best Practices & Pitfalls

- **Best practices:** what a competent practitioner does by default -- the habits, defaults, and decision rules that separate literate from naive use.
- **Common pitfalls:** the mistakes newcomers reliably make, phrased so the reader recognizes them beforehand.

Ground both in the mapped concepts -- reference them by name so the advice reinforces the map.
