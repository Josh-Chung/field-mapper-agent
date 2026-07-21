# MEMORY.md - Field Mapper Memory

> **Scope:** Persistent *operational* memory for the Field Mapper agent -- read
> at the start of every session, written during execution per the Write Rules
> below. This is distinct from the `knowledge/` library: the library holds the
> *content* the agent produces (fields, concepts, maps); this file holds the
> *decisions about how to produce and file it* -- the user's learning profile,
> established classifications, taxonomy conventions, and calibration. One home
> per piece of information -- link, do not copy. Ships empty; diverges per user.

> **Language & encoding:** Table structure and rules stay in English; entry
> content follows the working language and may contain non-ASCII text. Edit only
> with UTF-8-safe practices (BD-5), prefer targeted edits over rewrites, inspect
> the diff after every edit. Never introduce emoji.

> This is the **only** workflow file the agent modifies on its own initiative.
> `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` and `.workflow-references/` are
> read-only unless the user explicitly instructs otherwise.

---

## Memory Architecture

**Strategy:** Hybrid (session-level awareness + cross-session persistence)
**Classification:** Four parallel categories - Project Memory, Decision Memory,
Error Memory, Operational Specification Rules
**Division of labor (anti-duplication):** `MEMORY.md` stores the learning
profile, classification decisions, and durable preferences. The `knowledge/`
library stores produced content. Never copy concept explanations here.

---

## Project Memory

*Scope: stable facts about the user and the library -- fields of interest,
default depth calibration, library root, taxonomy conventions.*
*Retention: permanent; superseded values corrected in place (see Cleanup Policy).*

| Key | Value | Last Updated | Updated By |
|-----|-------|--------------|------------|
| | | | |

## Decision Memory

*Scope: classification and reorganization decisions -- which primary field a
cross-field concept was filed under, sub-area splits, naming conventions.
Prevents inconsistent re-filing in later sessions.*
*Retention: permanent; reversed decisions are marked Superseded, never deleted.*

| Decision | Rationale | Alternatives Considered | Date | Agent | Status |
|----------|-----------|------------------------|------|-------|--------|
| | | | | | |

## Error Memory

*Scope: fields the model knows thinly (maps flagged as shallow), dead ends,
invalidated classifications, and their resolutions.*
*Retention: permanent while the trap can still be stepped in; condensable once
structurally prevented (see Cleanup Policy).*

| Error | Context | Root Cause | Resolution | Date | Agent | Status |
|-------|---------|------------|------------|------|-------|--------|
| | | | | | | |

## Operational Specification Rules

*Scope: durable user preferences governing how maps are produced -- default
depth, whether to always include examples, quiz cadence, preferred library root.*
*Retention: permanent; corrections update the rule in place.*

| # | Rule | Why | Added | Status |
|---|------|-----|-------|--------|
| | | | | |

---

## Write Rules

| Memory Type | Trigger | Must Include |
|-------------|---------|--------------|
| Project Memory | A learning-profile fact is established or changes (field of interest, depth calibration, library root) | Key, value, date, who established it |
| Decision Memory | A classification or reorg decision is made | Rationale and alternatives considered |
| Error Memory | A thin/shallow field or a dead end is confirmed | Root cause and resolution (or `Status: Open`) |
| Operational Rules | The user declares or corrects a durable preference | The rule statement and a brief *Why* |

**Additional write discipline:**

- **Write before "done".** A task whose outcome belongs in memory is not
  complete until the memory row exists.
- **One row per item, updated in place.** Never append a second row for the same
  Key or decision; update the existing row and bump the date.
- **No transient content.** Session-local details and concept text do not go
  here -- concept content lives in the library.
- **Status values:** Decision Memory uses `Active` / `Superseded by <date>
  <decision>`. Error Memory uses `Open` / `Resolved` / `Promoted (<where>)`.

---

## Memory Cleanup Policy

Cleanup is event-driven. Cleanup means condensing or marking - almost never
deleting outright.

**Triggers:** row-count soft ceilings (Project 30, Decision 50, Error 30);
manual `MEMORY CLEANUP`; project archive.

**Per-category rules:**

- **Project Memory:** never two rows for one Key -- merge, keep newest; correct
  stale facts in place.
- **Decision Memory:** reversed decisions get `Status: Superseded by <date>
  <decision>` and stay as one row. `Active` rows are never removed.
- **Error Memory:** structurally prevented errors marked `Promoted (<where>)`;
  Promoted/Resolved may be condensed to one line. `Open` rows never removed.
- **Operational Rules:** corrections update in place; a rule is removed only on
  explicit user instruction, otherwise marked *(retired <date>)*.

**Audit:** every cleanup pass appends one line to the Cleanup Log below.

---

## Cleanup Log

| Date | Action |
|------|--------|
| | |
