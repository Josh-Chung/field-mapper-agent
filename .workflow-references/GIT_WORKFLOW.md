---
id: git-workflow
scope: "Git conventions for versioning the knowledge library: commit format, branch naming, merge strategy, repo init. Solo-focused with a Team graduation note"
read-when: "Any git operation (commit, branch, merge, repo/.gitignore init)"
depends-on: []
priority: P0
tags: [git, workflow, commits, branches, library]
---

# Git Workflow -- Knowledge Library (Solo)

> **Scope:** How to version the `knowledge/` library Field Mapper produces. This
> is a **Solo** workflow tuned for a single-user learning library, not a
> multi-contributor codebase. Part A is the Shared Core; Part B is Solo
> operation; Part C is a short pointer for graduating to Team mode if the library
> is ever shared. The agent never pushes, merges, or deletes branches without
> user approval.

**Entry points:**

- Commit library changes -> read Part A + Part B.
- Repo / `.gitignore` init -> A.1.
- Graduating to a shared/collaborative library -> Part C.

---

## Part A - Shared Core

### A.0 Default Branch Name Convention

Detect the repo's actual default branch once per session; never assume `main`.

1. `git symbolic-ref --short refs/remotes/origin/HEAD` (strip the `origin/`
   prefix).
2. If that fails and `gh auth status` succeeds:
   `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
3. If both fail and exactly one of `main` / `master` / `trunk` exists locally,
   use it.
4. If still ambiguous, ask once and cache for the session.

Throughout, `main` means the detected default branch.

### A.1 Repository Initialization

A knowledge library starts as its own git repo (run `git init` in the library
root, or track it inside the project). Minimum files:

```
+-- INDEX.md           # the catalog (produced by the agent)
+-- .gitignore         # ignore rules
+-- README.md          # optional: what this library is
```

**`.gitignore` rules** -- the markdown library *is* the tracked product, so keep
it lean:

```
# OS / editor cruft
.DS_Store
Thumbs.db
*.swp
.vscode/
.idea/

# scratch / drafts not meant to be shelved
_scratch/
*.tmp
```

Never ignore `INDEX.md`, field folders, or `MEMORY.md` -- they are the library.
Create `.gitignore` **before the first commit**.

### A.2 Commit Often, Commit Small

- **One commit = one meaningful library action:** a new field mapped, a concept
  added or deepened, a shelf reorganized, the catalog refreshed, or an error
  corrected.
- Only related changes go in one commit. When one mapping action is finished,
  commit it.

### A.3 Commit Message Format - Conventional Commits

```
<type>(<scope>): <imperative description, <=72 chars>

[optional body: what and why, not how]
```

**Scope = the field name** in kebab-case (e.g. `distributed-systems`). For
changes that are catalog-only or span several fields, use `catalog` or
`library`.

**Allowed types (library-adapted):**

| Type | Use for |
|------|---------|
| `feat` | A new field map, or a new concept added to the library |
| `docs` | Refining or expanding existing concept explanations (no new concepts) |
| `refactor` | A shelf reorganization (Library Ceiling Check split), file moves, re-classification |
| `fix` | Correcting an inaccuracy in a map or concept |
| `chore` | `INDEX.md` / `MEMORY.md` upkeep, tooling, housekeeping |

**Examples:**

```
feat(distributed-systems): map idempotency and delivery semantics
docs(cryptography): expand the hashing collision explanation
refactor(distributed-systems): split reliability concepts into sub-area
fix(distributed-systems): correct the at-least-once definition
chore(catalog): refresh INDEX.md after new fields
```

**Golden rules:** imperative mood ("add", not "added"); subject <=72 chars;
describe what and why, not how.

### A.4 Branch Naming Convention

| Purpose | Format | Example |
|---------|--------|---------|
| Map a new field | `field/<field-name>` | `field/distributed-systems` |
| Add concepts to an existing field | `concept/<field>-<concept>` | `concept/cryptography-hashing` |
| Reorganize a shelf (ceiling-check split) | `reorg/<field>` | `reorg/distributed-systems` |
| Correct an error | `fix/<field>-<issue>` | `fix/idempotency-definition` |

Kebab-case, short, no personal identifiers.

### A.5 Branches Have Short Lives

A branch delivers one logical library change; delete it after merge. `main` is
always the source of truth for "what has been mapped."

### A.6 Push to a Remote (Backup)

Push at least once at the end of every session -- a library that only exists on
one machine is not backed up. **The agent proposes the push; the user runs or
approves it** (Git boundary).

### A.7 Temp File Clearing (Commit Gate + Session End)

Scratch never becomes library clutter.

| Condition | Action |
|-----------|--------|
| Before every commit | Delete the scratch files this run created (`_scratch/`, `*.tmp`), then read `git status --porcelain`: a staged scratch path is unstaged (`git restore --staged <path>`) and deleted before the commit |
| Mapping task finished | Run the same clear pass; say what was removed, or that nothing was created |
| A stray file this run did not create | Never delete it -- list it and ask |
| `INDEX.md`, field folders, `MEMORY.md` | Never temp; the clear pass never touches the library |

---

## Part B - Solo Operation

### B.1 Standard Session Workflow

1. **Verify state:** `git status`
2. **Confirm branch:** `git branch --show-current`
3. **New mapping work:** branch from where you are:
   `git checkout -b field/<name>` (or `concept/...`, `reorg/...`).
4. **Do the mapping:** write the field map / concept files, update `INDEX.md`.
5. **Stage:** `git add <files>` (after reviewing `git status`).
6. **Commit:** `git commit -m "<type>(<field>): <description>"` (Section A.3).
7. **Backup:** propose `git push origin <branch>`; the user approves.

### B.2 Merging in Solo Mode

- Direct merge into `main` is acceptable in Solo mode, but the agent asks for a
  single confirmation before any operation touching `main`.
- Prefer `git merge --no-ff <branch>` so each mapping session leaves a visible
  bubble in history.
- After merge (user-approved), delete the merged branch. **Never delete** `main`
  or the current branch; a branch with unmerged commits only when the user asks
  for it by name.

### B.3 Reorganization Commits (Library Ceiling Check)

A shelf reorganization is a `refactor` on its own `reorg/<field>` branch, kept
**separate** from any commit that adds new concepts -- so the file moves are
reviewable and revertible independently. This mirrors the notice-and-confirm
rule: the reorg is its own approved step, never folded into a mapping commit.

### B.4 What Solo Mode Deliberately Skips

Branch protection, mandatory PR + review, and required CI -- there is no second
contributor to serve. If that changes, see Part C **before** the next person
commits.

---

## Part C - Graduating to Team Mode (pointer)

If the library becomes shared (a study group, a public repo, multiple editors),
turn on, in this order: protect `main` from direct pushes; require a Pull
Request per change with Conventional-Commit titles; add at least one approving
review; add CI only if the library gains build/validation tooling. The Shared
Core (Part A) already prepares the library to graduate without rework.

---

## Appendix - Quick Reference

**Commit template:** `<type>(<field>): <imperative description <=72 chars>`
**Types:** `feat`, `docs`, `refactor`, `fix`, `chore`
**Branch prefixes:** `field/`, `concept/`, `reorg/`, `fix/`
**Never delete:** `main` or the branch you are on; a branch with unmerged commits only when the user names it (report what is on it, then its tip SHA).
**Agent boundary:** never push, merge, or delete branches without user approval.
