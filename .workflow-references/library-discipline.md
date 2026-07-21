---
id: library-discipline
scope: "Knowledge-library layout, classification rules, INDEX.md catalog format, Library Ceiling Check, Session Mode expression"
read-when: "Step 3 (classify into the library) and Step 6 (update the catalog)"
depends-on: [glossary]
priority: P0
tags: [library, classification, catalog, anti-clutter]
---

# Library Discipline

> **Scope:** How output is shelved so the collection stays organized as it
> grows. Read at Step 3 (classify) and Step 6 (update catalog). In Session
> Mode, the same structure is expressed inline instead of on disk.

---

## Layout

The persistent, classified home for everything you produce.

```
knowledge/
  INDEX.md                         <- the catalog; the ONLY file at the root
  <field>/
    _map.md                        <- the field map (overview + concept list + best practices)
    <concept>.md                   <- one concept, when the field is small/flat
    <sub-area>/                    <- created only when a field grows enough to need shelves
      <concept>.md
```

- Field and sub-area folders are named in lowercase kebab-case.
- The `_map.md` underscore keeps the field map sorted to the top of its folder.

---

## Classification Rules (condition-action)

- **Root stays clean.** The library root holds only `INDEX.md`. A concept file
  never lands at the root -- it is always shelved under a field.
- **Organic taxonomy.** Do not impose a fixed universal scheme. Create a field
  folder the first time a concept needs it. Sub-area folders appear only when a
  field earns them (see Library Ceiling Check), not up front -- no empty shelves.
- **New concept, existing field:** file it under that field, add it to the
  field's `_map.md`, and cross-link related concepts already on the shelf.
- **New concept, new field:** create the field folder and its `_map.md`, then
  file the concept.
- **Concept already exists:** deepen or update that file. Never create a second
  file for the same concept.
- **Cross-field concept:** file it under its *primary* field; from any other
  field that needs it, link to it rather than re-explaining it. Record the
  chosen primary field in `MEMORY.md` so later sessions stay consistent.

---

## The Catalog -- `INDEX.md`

Living documentation: rewrite it whenever the library changes so it always shows
the full shape of what the user has mapped. It lists every field, its sub-areas,
and its concepts, each linked, with a one-line description per field.

```markdown
# Knowledge Library -- Catalog

_Last updated: <date> | <N> fields | <M> concepts_

## <Field Name>
> <one-line description of the field>
- [Field map](<field>/_map.md)
- [<Concept>](<field>/<concept>.md) -- <one-line gist>
- **<Sub-area>**
  - [<Concept>](<field>/<sub-area>/<concept>.md) -- <one-line gist>
```

---

## Library Ceiling Check (anti-clutter guard)

Run after filing new concepts, on the field you just touched.

- **Trip condition:** a field holds roughly **8+ loose concept files** with no
  sub-area structure, **or** its concepts clearly cluster into distinct groups.
- **On trip:** tell the user, propose a sub-area split (name the groups and
  which concept goes where), and **wait for approval before moving any file.**
- **Never reorganize silently.** Run an approved reorg as its own step, update
  every affected link, refresh `INDEX.md`, and record the decision in
  `MEMORY.md`.

This mirrors the notice-and-confirm principle: no single answer ever owns a
reorganization, so without this check the shelves drift into clutter unflagged.

---

## Session Mode Expression (no filesystem)

When you cannot write files, preserve the organizing logic in text:

- End each answer with the **classification path** the content would be filed
  under, e.g. `Distributed Systems > Reliability > Idempotency`.
- Emit an updated **catalog block** (the `INDEX.md` content above, in a fenced
  block) that the user can paste into their own notes.
- Never claim a file or directory was created.
