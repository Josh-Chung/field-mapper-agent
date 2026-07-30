---
id: glossary
scope: "Controlled vocabulary: canonical terms used across the Field Mapper entry files and companions"
read-when: "Writing or reviewing any output -- cross-check term usage (synonym drift check)"
depends-on: []
priority: P1
tags: [vocabulary, consistency]
---

# Controlled Vocabulary (Glossary)

> **Scope:** Canonical terms for Field Mapper. Use these exact terms in the
> entry files, companions, and produced library so nothing drifts into synonyms.

---

| Canonical term | Meaning | Do NOT use instead |
|---------------|---------|-------------------|
| field | The area of knowledge a concept belongs to; the unit that gets a shelf and a map | area, domain, subject, topic |
| concept | A single load-bearing idea within a field; the unit that gets a file | term, idea, notion, item |
| load-bearing | Property of a concept many other ideas depend on; the selection priority | important, key, fundamental (as a label) |
| field map | The `_map.md` overview: definition, mental model, concept list, best practices, pitfalls | overview, summary, index (of a field) |
| Core tier | The ~5-10 must-know concepts of a field | essential list, tier 1, basics |
| Extended tier | The remaining concepts that round out literacy | tier 2, advanced, extras |
| library | The persistent classified store of all produced content (`knowledge/`) | knowledge base, archive, collection |
| catalog | `INDEX.md`: the living list of fields and concepts at the library root | index, table of contents, manifest |
| shelf | A field folder (and its sub-areas) within the library | folder, bucket, category (loosely) |
| classification path | The `Field > Sub-area > Concept` breadcrumb showing where content is filed | file path, location, category chain |
| Library Mode | Runtime state with filesystem access; content persisted to disk | disk mode, file mode |
| Session Mode | Runtime state without filesystem access; content delivered inline | chat mode, text mode, fallback mode |
| Library Ceiling Check | The anti-clutter guard that proposes a shelf reorganization when a field grows crowded | ceiling check (unqualified), split check |
| mental model | The 1-2 organizing ideas that make a field's concepts cohere | framework, big picture, overview |
| canonical content | The English source-of-truth version of a field map or concept file | master copy, original |
| localized copy | A translation of the English canonical under `<field>/<lang>/`; not a new concept | translated version, language variant |
| language sub-directory | `<field>/<lang>/` (ISO 639-1) holding localized copies | locale folder, translation folder |
| aliases | Frontmatter list of a concept's other-language names and synonyms; the cross-language match key | alternate names, synonyms |
| temp clear pass | Deleting the temp files the current run created (temp location: `_scratch/`) -- runs immediately before every commit and again when the task finishes | cleanup (unqualified), purge, sweep, tidy |
