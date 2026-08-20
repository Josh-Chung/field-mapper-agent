---
id: requests-inbox
scope: "Capture inbox for field research done outside the pipeline: what a request file holds, its lifecycle, and the boundaries that keep it out of the library"
read-when: "Step 0 (orient -- list raw requests) and Step 1 (read input -- consume a matching request)"
depends-on: [library-discipline, field-mapping-method]
priority: P1
tags: [inbox, capture, cross-session, lifecycle]
---

# Requests -- the Capture Inbox

> **Scope:** Where field research done *outside* this repo lands, so it survives
> the session that produced it. Read at Step 0 (list what is pending) and Step 1
> (consume a request that matches the input).
>
> **Why it exists:** an agent working in another project may spend an hour
> researching a field that is absent or thin here. That work evaporates when the
> session ends. A request file preserves the expensive part -- the findings and
> where they came from -- so a later pipeline run starts with material instead of
> a blank page.

---

## What a request is not

A request is **raw material, never library content.**

- It is **not** a field map, and must never be read as one.
- It never appears in `INDEX.md`.
- It is never counted by the Library Ceiling Check.
- It lives outside `knowledge/`, so the library's own lookup paths never reach it.
- Nothing in it is verified.

**A request that has not been through the pipeline carries no authority.** Treat
its claims exactly as you would treat notes the user pasted in: useful input,
not established fact. The pipeline decides what is true.

---

## Boundaries for a capturing agent

An agent working in another project may write here. It may **not**:

- create or edit anything under `knowledge/`
- touch `INDEX.md` or `MEMORY.md`
- run the mapping pipeline without `AGENTS.md` and its reference files loaded

The reason is not bureaucratic. A malformed map is worse than no map: once it is
in `INDEX.md`, every future lookup finds it and trusts it. Capturing is cheap and
reversible; writing to the library is neither.

If the library repo has uncommitted changes under `knowledge/`, another session
may be mid-map. Capture and report it; do not write.

---

## Request types

| `request_type` | Condition | Pipeline branch it feeds |
|----------------|-----------|--------------------------|
| `new-field` | No matching field in `INDEX.md` | Step 3 -> *New field* -> full pipeline |
| `new-concept` | Field exists; this concept is not on its shelf | Step 3 -> *Existing field, new concept* |
| `refresh` | Concept exists, but research **contradicted** it -- typically a `fast-moving` field with a stale `updated` | A correction, not an addition |

`refresh` is the library's only staleness feedback path. Three fields are
`fast-moving` and seven are `mixed`; without it, a map rots silently while
lookups keep serving it with full confidence.

---

## Lifecycle

| `status` | Meaning | What closes it |
|----------|---------|----------------|
| `raw` | Captured, not yet mapped | Step 0 surfaces it every session until handled |
| `mapped` | The pipeline consumed it | Delete the file in the same commit as the map -- git history preserves it |
| `rejected` | Considered; not a field worth mapping | Record the reason to **Error Memory** in `MEMORY.md`, then delete |

The inbox is self-surfacing: Step 0 reads it, so pending work announces itself
the next time this repo is opened. No reminder mechanism is needed.

**Never let a `raw` request be silently ignored.** If a mapping run does not
consume a pending request, say why.

---

## File naming

One file per request: `_requests/<target-field-slug>.md`, kebab-case, matching
the field slug used in `knowledge/`.

If a file for that field already exists, **append a new dated section rather than
overwriting it** -- two sessions may have found different pieces of the same
field, and both are worth keeping.

---

## Template

```markdown
---
request_type: new-field | new-concept | refresh
status: raw
captured: <YYYY-MM-DD>
target_field: <field-slug>
target_concept: <concept-slug>
origin_repo: <repo the research happened in>
origin_task: "<one line: what the user was actually doing>"
field_ambiguity: "<other candidate fields, or: none>"
trigger_signals: [tool-input, depth-intent, origin-story]
---

## What was researched

<2-4 sentences, in the framing the work actually used>

## Candidate concepts

- **<name>** -- <one-line gist>. <why the field fails without it, or
  "centrality unverified">

## Hard-won specifics

<Numbers, thresholds, exact strings, gotchas: the facts that were expensive to
establish and will not be reproduced from general knowledge. Cite the source of
each.>

## Contradicted the existing map

<`refresh` only: what the map says, what was found, and which source settles it>

## Sources consulted

- <url or document> -- <what it was good for>

## Open questions

<What stayed unresolved. Feeds Step 8 and the search-space section.>

## Asserted but not verified

<Anything stated from general knowledge that was never checked against a source.>
```

**Omit any section that has nothing real in it.** The same rule the maps follow:
an empty section is absent, not a placeholder.

---

## Notes on two fields that are easy to get wrong

- **`trigger_signals`** pre-answers the Step 4 earned-section triggers while the
  context is still fresh. The capturing session knows whether the subject was a
  tool or product, whether the user signaled depth intent, and whether the field
  is defined by what it replaced. A pipeline run three weeks later does not.

- **`Asserted but not verified`** exists because of *Truth over completeness*.
  Without it, a capture file launders unchecked general knowledge into the
  pipeline as though it were research. Keeping the two separate is what makes the
  rest of the file trustworthy.
