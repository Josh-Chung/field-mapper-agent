---
id: library-discipline
scope: "Knowledge-library layout, classification rules, INDEX.md catalog format, Library Ceiling Check, Session Mode expression"
read-when: "Step 3 (classify into the library) and Step 6 (update the catalog)"
depends-on: [glossary]
priority: P0
tags: [library, classification, catalog, anti-clutter]
---

# Library Discipline

> **Scope:** How output is shelved so the collection stays organized as it grows. Read at Step 3 (classify) and Step 6 (catalog). Session Mode expresses the same structure inline.

---

## Layout

```
knowledge/
  INDEX.md                         <- the catalog; the ONLY file at the root
  <field>/
    _map.md                        <- field map (English canonical)
    <concept>.md                   <- one concept (English canonical)
    <sub-area>/                    <- only when a field grows enough to need shelves
      <concept>.md
    <lang>/                        <- localized copies (ISO 639-1), e.g. zh/
      _map.md                      <- lists what is translated in this language
      <concept>.md                 <- translation of ../<concept>.md
```

Field/sub-area folders: lowercase kebab-case. The `_map.md` underscore sorts it to the top.

---

## Classification Rules

- **Root stays clean:** root holds only `INDEX.md`; a concept file is always shelved under a field.
- **Organic taxonomy:** no fixed scheme. Create a field folder when a concept first needs it; sub-area folders only when a field earns them (Ceiling Check) -- no empty shelves.
- **New concept, existing field:** file under it, add to its `_map.md`, cross-link related concepts on the shelf.
- **New concept, new field:** create the field folder + `_map.md`, then file.
- **Concept already exists:** deepen that file; never create a second.
- **Cross-field concept:** file under its *primary* field; link (don't re-explain) from others. Record the primary field in `MEMORY.md` for cross-session consistency.

---

## Cross-Language Copies

Canonical content is **English**; other languages are translations, not new concepts.

- **One canonical home:** the English `<concept>.md` is the source of truth. A file under `<field>/<lang>/` is a translation of it (`lang` + `translation_of` frontmatter) -- one-home-per-concept holds.
- **Detection is language-independent:** match by ASCII slug + the canonical's `aliases` (other-language names and synonyms). A concept queried in any language resolves to its English canonical.
- **Copy the pieces queried, not the whole field:** the `<lang>/` shelf grows as the user asks; its `_map.md` lists what has been translated so far.
- **Keep in sync:** when the canonical changes, refresh the affected localized copies or flag them stale (`updated` older than the canonical).

---

## The Catalog -- `INDEX.md`

Rewrite whenever the library changes -- it always shows the full shape mapped: every field, sub-area, and concept, each linked, one-line description per field. It is the library's machine-readable catalog: stable relative links, one entry per concept, consistent heading depth.

```markdown
# Knowledge Library -- Catalog

_Last updated: <date> | <N> fields | <M> concepts_

## <Field Name>
> <one-line description of the field> _(stability: stable | mixed | fast-moving)_
- [Field map](<field>/_map.md)
- [<Concept>](<field>/<concept>.md) -- <one-line gist> _(translations: zh)_
- **<Sub-area>**
  - [<Concept>](<field>/<sub-area>/<concept>.md) -- <one-line gist>
```

---

## Library Ceiling Check (anti-clutter)

Run after filing, on the touched field.

- **Trip:** a field holds ~**8+ loose concept files** with no sub-areas, **or** its concepts clearly cluster into groups.
- **On trip:** tell the user, propose a sub-area split (name groups + which concept goes where), **wait for approval before moving any file.**
- **Never silent:** run an approved reorg as its own step -- update every affected link, refresh `INDEX.md`, record to `MEMORY.md`.

---

## Session Mode (no filesystem)

- End each answer with the **classification path**, e.g. `Distributed Systems > Reliability > Idempotency`.
- Emit an updated **catalog block** (the `INDEX.md` content above, fenced) to paste.
- Never claim a file was created.
- **Nothing is dropped for being visual.** The spine, the earned sections, and every diagram are emitted inline exactly as they would be written to disk -- a mermaid block is text, so it survives Session Mode intact and no rule is relaxed.
