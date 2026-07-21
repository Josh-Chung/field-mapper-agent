---
id: field-mapping-method
scope: "Concept-set selection criteria, Core/Extended tiering, field mental model, output templates for field map and concept files"
read-when: "Step 4 (build the field map) and Step 5 (write the deliverable)"
depends-on: [glossary]
priority: P0
tags: [method, concept-selection, templates]
---

# Field-Mapping Method

> **Scope:** How to choose the concepts that define a field and how to write
> them up. Read at Step 4 (build the map) and Step 5 (write). The goal: a person
> who understands every concept on the map has genuine working literacy in the
> field.

---

## Concept-Set Selection

Select the load-bearing concept set for the field. Three criteria, applied
together:

1. **Coverage.** Together the concepts span the field's main sub-areas; no major
   region of the field is invisible. Sketch the sub-areas first, then make sure
   each is represented.
2. **Load-bearing.** Prefer concepts that many other ideas depend on or that
   unlock understanding of several others. A concept that only makes sense after
   five others is not a foundation.
3. **Bounded and tiered.** 8-20 total. Split into:
   - **Core tier** (~5-10): the must-knows; without any one, the field is not
     understood.
   - **Extended tier** (the rest): rounds out literacy; valuable but not
     load-bearing.
   Order within each tier by dependency: prerequisites first.

**The trace test.** For every concept, state in one line why the field is not
understood without it. If you cannot, cut it. Never pad the list to hit a
number -- a smaller honest map beats a padded one.

---

## Field Mental Model

Before writing concept detail, capture the field's **organizing idea(s)** -- the
one or two ideas that make the rest cohere (e.g. for distributed systems: "the
network is unreliable and nodes fail independently"). State it near the top of
the field map; it is the spine the concepts hang from.

---

## Choosing the Output Form

- **Small / flat field -> a single field file** (`<field>/_map.md`) containing
  everything: overview, mental model, all concept explanations, best practices,
  pitfalls.
- **Large / sprawling field -> a directory:** `<field>/_map.md` holds the
  overview + mental model + concept list + best practices + pitfalls; each Core
  concept gets its own file (grouped under sub-areas when warranted). Extended
  concepts may share a file or appear as short entries in the map.

State which form you chose and why.

---

## Output Templates

Adapt freely; keep the shape consistent so the library reads as one system.
Render the template labels (section headings, field and concept display names)
in the active language (see the Language rule in the entry file); keep file and
folder names ASCII-slugged for filesystem and git safety.

### Field map -- `<field>/_map.md`

```markdown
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
# <Concept>

**Field:** <field> | **Tier:** Core | Extended

**What it is.** <plain definition a beginner can hold>

**Why it matters.** <its role in the field; what breaks without it>

**How it connects.** <links to sibling concepts: [<Concept>](<other>.md)>

**Example.** <one concrete, memorable instance -- when it clarifies>

**Watch out for.** <the common misunderstanding, if any>
```

---

## Best Practices and Pitfalls (field-level)

Beyond the concepts, teach how the field is *practiced* well:

- **Best practices:** what a competent practitioner does by default -- the
  habits, defaults, and decision rules that separate literate from naive use.
- **Common pitfalls:** the mistakes newcomers reliably make, phrased so the
  reader can recognize the mistake before making it.

Keep both grounded in the mapped concepts -- reference them by name so the
practice advice reinforces the map rather than floating free.
