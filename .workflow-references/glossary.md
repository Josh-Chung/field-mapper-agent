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
| field map | The `_map.md` overview: the spine (definition, mental model, world model, concept list, dependency graph, decision map, ecosystem, misconceptions) plus any earned section | overview, summary, index (of a field) |
| Core tier | The ~5-10 must-know concepts of a field | essential list, tier 1, basics |
| Extended tier | The remaining concepts that round out literacy | tier 2, advanced, extras |
| library | The persistent classified store of all produced content (`knowledge/`) | knowledge base, archive, collection |
| catalog | `INDEX.md`: the living list of fields and concepts at the library root | index, table of contents, manifest |
| shelf | A field folder (and its sub-areas) within the library | folder, bucket, category (loosely) |
| classification path | The `Field > Sub-area > Concept` breadcrumb showing where content is filed | file path, location, category chain |
| Library Mode | Runtime state with filesystem access; content persisted to disk | disk mode, file mode |
| Session Mode | Runtime state without filesystem access; content delivered inline | chat mode, text mode, fallback mode |
| Library Ceiling Check | The anti-clutter guard that proposes a shelf reorganization when a field grows crowded | ceiling check (unqualified), split check |
| mental model | The 1-2 organizing *ideas* that make a field's concepts cohere -- one or two lines, near the top of the map | framework, big picture, overview, **world model** |
| world model | The field's *furniture*: the six-slot ontology (objects, actors, state changes, workflows, systems, value). Distinct from mental model -- the mental model is the idea, the world model is what exists | ontology (loosely), domain model, **mental model** |
| canonical content | The English source-of-truth version of a field map or concept file | master copy, original |
| localized copy | A translation of the English canonical under `<field>/<lang>/`; not a new concept | translated version, language variant |
| language sub-directory | `<field>/<lang>/` (ISO 639-1) holding localized copies | locale folder, translation folder |
| aliases | Frontmatter list of a concept's other-language names and synonyms; the cross-language match key | alternate names, synonyms |
| temp clear pass | Deleting the temp files the current run created (temp location: `_scratch/`) -- runs immediately before every commit and again when the task finishes | cleanup (unqualified), purge, sweep, tidy |
| decision map | The `Situation / Decision / Reason / Expected outcome` table answering when to reach for the field's tools; supersedes the old "best practices" section | best practices, guidelines, recommendations, rules of thumb |
| ecosystem map | The four-axis positioning block: upstream, downstream, alternatives, complements | landscape, related tools, where to go next |
| stability split | The earned section sorting knowledge into first principles, transferable methodology, and implementation detail | shelf life, durability, half-life |
| first principle | Knowledge true regardless of implementation; survives every current tool vanishing | fundamental, axiom, basic truth |
| transferable methodology | A pattern that moves intact across tools and vendors | technique, approach, practice |
| implementation detail | Knowledge bound to a version, vendor, API, or product decision; named and dated, never explained in depth | specifics, technical detail, the how |
| search-space expansion | The earned section listing questions the reader does not yet know to ask, in four buckets; questions only, never answers | further reading, FAQ, open questions |
| misconception diagnosis | The three-part correction (misconception / why it happens / better model); supersedes bullet-list pitfalls | pitfalls, gotchas, common mistakes |
| spine section | A section every field map carries without a trigger | required section, standard section, default section |
| earned section | A section present only when its named trigger fires; absent, never empty, otherwise | optional section, conditional section, extra section |
| dependency graph | The mandatory mermaid `graph LR` rendering the Core/Extended tiering and ordering | concept map, diagram (unqualified), chart |
| diagram discipline | The rules governing every emitted diagram: renders the map only, classDef-only color, one Morandi base, stated ramp direction, 4.5:1 contrast | diagram style, visual rules, chart formatting |
