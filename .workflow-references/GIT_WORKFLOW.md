---
id: git-workflow
scope: "Git conventions for versioning the knowledge library: commit format, branch naming, merge strategy, updating from the remote. Repo init, per-device setup and undo live in git-setup.md and git-recovery.md. Solo-focused with a Team graduation note"
read-when: "Session start in Library Mode with a remote, and any git operation (commit, branch, merge, push, undo, repo/.gitignore init), or a leaked secret"
depends-on: []
priority: P0
tags: [git, workflow, commits, branches, library]
---

# Git Workflow -- Knowledge Library (Solo)

> **Scope:** How to version the `knowledge/` library Field Mapper produces. This
> is a **Solo** workflow tuned for a single-user learning library, not a
> multi-contributor codebase. Part A is the Shared Core; Part B is Solo
> operation; Part C is a short pointer for graduating to Team mode if the library
> is ever shared. The agent never pushes, merges, or deletes a branch without
> user approval -- except updating from the remote (A.8): a fetch and a
> fast-forward of a clean branch lose nothing and need no approval; nor does
> deleting a merged local branch (A.5).

**Entry points:**

- Commit library changes -> read Part A + Part B.
- Repository init, a missing `.gitignore`, `.gitattributes`, a failed per-device check, or protecting `main` -> `git-setup.md`.
- First git operation of a session, branching from or merging into `main`, pushing -> A.8.
- Undoing a change, recovering lost work, or a leaked secret -> `git-recovery.md`.
- Asking the user to merge -> A.10.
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

New repository, or a `.gitignore` or `.gitattributes` is missing -> read
`git-setup.md` A.1, before the first commit.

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

**A merged local branch:** after a merge the user approved, delete it without asking if
`<target>`, the branch it went into, is pushed (or has no remote) and
`git merge-base --is-ancestor <branch> <target>` exits 0. Use `git branch -d`, never `-D`.
Run the check first: `-d` alone also deletes a pushed branch that was never merged.
Report the tip SHA. Ask before deleting any other branch, such as one on the remote.

### A.6 Push to a Remote (Backup)

Push at least once at the end of every session -- a library that only exists on
one machine is not backed up. **The agent proposes the push; the user runs or
approves it** (Git boundary). Update from the remote first (A.8).

### A.7 Temp File Clearing (Commit Gate + Session End)

Scratch never becomes library clutter.

| Condition | Action |
|-----------|--------|
| Staging for a commit | Stage by path, not `git add .` or `git add -A`. Then read `git diff --cached` in full and unstage whatever this change does not need: a secret, generated output, an unrelated edit |
| Before every commit | Delete the scratch files this run created (`_scratch/`, `*.tmp`), then read `git status --porcelain`: a staged scratch path is unstaged (`git restore --staged <path>`) and deleted before the commit |
| Mapping task finished | Run the same clear pass; say what was removed, or that nothing was created |
| A stray file this run did not create | Never delete it -- list it and ask |
| `INDEX.md`, field folders, `MEMORY.md` | Never temp; the clear pass never touches the library |

### A.8 Update From the Remote Before Building on a Branch

The library may be mapped from more than one device. A session that starts on
an out-of-date copy maps on top of an old commit -- and can re-map a field
another device already shelved -- and the gap shows up late, as a rejected push
or a conflict in `INDEX.md`.

**When:** the first git operation of a session; before cutting a branch from
`main`; before merging into `main`; before proposing a push. No remote, or
Session Mode (no repository): skip this section.

**Compare (read-only):**

```
git fetch --prune origin
git rev-list --left-right --count <branch>...origin/<branch>
```

The output is `<ahead> <behind>`: commits only here, then commits only on the
remote. "Clean" means `git status --porcelain --untracked-files=no` prints
nothing.

| State | Action |
|-------|--------|
| `0 0` -- up to date, or `N 0` -- unpushed commits only | Proceed (unpushed commits: A.6) |
| `0 N` -- behind, clean | Fast-forward without approval: `git merge --ff-only --no-overwrite-ignore origin/<branch>`, or `git fetch origin main:main` to move `main` from another branch. Report the incoming commits -- fields mapped elsewhere -- then proceed |
| `0 N` -- behind, uncommitted changes | Stop. Report the incoming commits and the changed files; propose committing first. Never stash or discard changes on your own initiative |
| `N M` -- diverged | Stop and report both sides. If `git rev-list --count <branch> --not --remotes` equals N, propose `git rebase --rebase-merges origin/<branch>`; if it is fewer, some commits are already pushed and a rebase would copy them -- propose `git merge origin/<branch>`. Act on approval |
| A branch cut from an older `main` | Unpushed: propose `git rebase --rebase-merges main`. Pushed: leave it; the B.2 merge brings it up to date |
| A conflict | Stop and show it. Name each side by its branch and show its content; never choose by the words "ours" and "theirs". They change places: in a merge "ours" is the current branch, in a rebase "theirs" is the user's own work. In `INDEX.md`, keep both sides' rows, then redo the catalog update so it matches the field folders. `git rebase --abort` or `git merge --abort` returns to the state before |
| A rebase has finished | Its commits are new combinations nobody has tested: run the checks again before proposing a merge or push |
| `git fetch` fails | Say the remote state is unknown; compare again before any merge or push |
| A push is rejected (`fetch first`) | Run this section again. Never force-push |
| A hook or a server rule refuses a commit or push | Stop. The refusal is a question, not an obstacle: show its message and any commits that would be lost, then ask. Never add `--no-verify` or switch a protection off on your own initiative, even when the message suggests it |

**Never** a plain `git pull` (on a diverged branch it can make an unplanned
merge commit) or a force-push to `main`.

**Workflow files changed on the remote (after every `git fetch`):** the user hears
about it before the update. Run for `<branch>`, and for `main` if it is another branch:

```
git diff --name-status <branch>...origin/<branch> -- CLAUDE.md AGENTS.md GEMINI.md MEMORY.md GIT_WORKFLOW.md memory .memory .workflow-references .claude .codex .gemini .agents .githooks
```

Add the folder of this repository's own Git hooks if it is another one, and any file its
hooks run, such as a script in another folder.

If it prints nothing, say nothing. Otherwise read the diff and tell the user, for each file:

- **Where:** the path, the section, and the commit
  (`git log --oneline <branch>..origin/<branch> -- <path>`).
- **Effect:** what agents will do differently here, in plain words. Say so when it
  loosens a rule or runs a command on this device (a hook, a setting). One line is
  enough for memory files.

Then follow the table; this adds no approval step. After the update, re-read the
changed files, and propose a new session if an entry file changed: the loaded one
is still the old text. If git refuses because it would overwrite an ignored local
file, show both versions and ask. Never drop `--no-overwrite-ignore`: without it
the local file is replaced silently.

**Per-device check (the first git operation of a session):** Git settings and
hooks do not travel with a clone, so every device needs them once. Check silently:

- `git config --get pull.ff` prints `only`.
- The file that `git rev-parse --git-path hooks/pre-push` names exists, refuses
  to delete the main branch or drop commits from it, and names this repository's
  real default branch.
- Only if a `.gitattributes` holds `filter=lfs`: `git config --get filter.lfs.process`
  prints a value, and that hook runs `git lfs pre-push`.

If one fails, and `MEMORY.md` does not say the user declined it on this device ->
read `git-setup.md`, "Per-Device Setup".

### A.9 Undo, Recovery, and Leaked Secrets

Before undoing anything, recovering lost work, or handling a leaked secret ->
read `git-recovery.md`. In force before you have read it:

- **A leaked secret** (key, password, token): never repeat its value in chat, a
  commit message, or `MEMORY.md`. If it was pushed, stop and tell the user at
  once: revoke or replace it first.
- **Pushed commits** are never rewritten, and you never force-push on your own
  initiative.
- **Ask before any command that destroys uncommitted work:** `git reset --hard`,
  `git clean`, `git stash drop`.
- **A lost commit or branch:** run nothing else first; `git reflog` still has it.

### A.10 Review Before a Merge

Before asking the user to merge, locally or through a pull request, read
`git diff <target>...<branch>` in full and answer these in a few lines:

| Question | Report |
|----------|--------|
| Does the result match the request? | Anything missing, and anything nobody asked for |
| Why did each file change? | `git diff --stat <target>...<branch>`: one reason per file or group. A file without a reason leaves the branch |
| Was a test or check removed, skipped, or made easier to pass? | Name each one and why. A passing check proves nothing if it was changed to pass |
| Is there a risky part? | New packages, permissions, keys, automatic workflows, deletions: name each, or say none |
| What was not checked? | Say it plainly |

If the user cannot follow a part, explain it or propose a simpler version before
the merge. A review by another AI helps to find problems; the decision stays
with the user.

---

## Part B - Solo Operation

### B.1 Standard Session Workflow

1. **Verify state:** `git status`
2. **Confirm branch:** `git branch --show-current`
3. **Update from the remote:** compare with `origin`; fast-forward if behind
   (A.8).
4. **New mapping work:** branch from where you are:
   `git checkout -b field/<name>` (or `concept/...`, `reorg/...`).
5. **Do the mapping:** write the field map / concept files, update `INDEX.md`.
6. **Stage:** `git add <files>` by path, then read `git diff --cached` (A.7).
7. **Commit:** `git commit -m "<type>(<field>): <description>"` (Section A.3).
8. **Backup:** propose `git push origin <branch>`; the user approves.

### B.2 Merging in Solo Mode

- Direct merge into `main` is acceptable in Solo mode, but the agent asks for a
  single confirmation before any operation touching `main`. Update `main` from
  the remote first (A.8); that fast-forward is the one operation on `main` that
  needs no confirmation.
- Before asking for the merge, give the review (A.10).
- Prefer `git merge --no-ff <branch>` so each mapping session leaves a visible
  bubble in history. A pull request uses a merge commit too.
- Right after the merge: run `git diff --quiet HEAD^2 HEAD`. Exit 0: the files equal the branch already tested. Exit 1: `main` had moved, and two changes can break each other without a conflict -- run the checks again before proposing the push. If they fail, fix it or undo the merge (A.9) first.
- After the merge, propose pushing `main`; once it is pushed, delete the merged
  local branch (A.5). **Never delete** `main`
  or the current branch; a branch with unmerged commits only when the user asks
  for it by name (report what is on it, then its tip SHA).

### B.3 Reorganization Commits (Library Ceiling Check)

A shelf reorganization is a `refactor` on its own `reorg/<field>` branch, kept
**separate** from any commit that adds new concepts -- so the file moves are
reviewable and revertible independently. This mirrors the notice-and-confirm
rule: the reorg is its own approved step, never folded into a mapping commit.

### B.4 What Solo Mode Deliberately Skips

Mandatory PR + review, and required CI -- there is no second contributor to
serve. If that changes, see Part C **before** the next person commits.

### B.5 Minimum Protection for `main`

When a remote is first connected, the repository becomes public, or a second
person joins -> read `git-setup.md`, "Protecting `main`".

---

## Part C - Graduating to Team Mode (pointer)

If the library becomes shared (a study group, a public repo, multiple editors),
turn on, in this order: protect `main` from direct pushes; require a Pull
Request per change with Conventional-Commit titles; add at least one approving
review; add CI only if the library gains build/validation tooling. The Shared
Core (Part A) already prepares the library to graduate without rework.
