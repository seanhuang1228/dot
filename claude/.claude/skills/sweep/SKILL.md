---
name: sweep
description: Clean up what the issue workflow leaves behind in a repo — merged worktrees and branches, orphaned herdr phase tabs, finished issue workspaces, closed issues' work directories, dead or forgotten Claude sessions. Acts only on what is provably done; lists everything else. Use when the user says "sweep", "clean up worktrees", "what's left over", at the start of a main session's day, or when the org main asks; the orchestra runs the worktree part at intake.
---

# Sweep

Four passes, each with a hard line between **act** (provably done, remove it) and
**list** (anything else, show it with what you'd need to know). Nothing here writes
to git or to any durable file; the only deletions are worktrees, local branches,
herdr tabs/workspaces, and work directories. Run pass 2's workspace closes before
pass 1's worktree removals — a workspace's cwd is its worktree. Never cross the
line because something "looks stale". Print one report at the end; nothing else.

Run from the repo's main checkout (`git rev-parse --show-toplevel` is the repo,
the integration branch checked out). `git fetch --prune` first so "merged" means
merged upstream.

**"Merged" means merged into the MR target** the repo's branch policy names
(`main-session` intake; the integration branch). A repo whose topics land in `dev`
and reach `main` only at release has its topics "merged" when they are in
`origin/dev`; checking `origin/main` there would keep every worktree alive until
the next release. Call the target `$TARGET` below.

## 1. Worktrees and branches

```
git worktree prune
git worktree list --porcelain
git branch --merged origin/$TARGET
```

- **act:** a linked worktree whose branch is in the merged list →
  `git worktree remove <path>` then `git branch -d <branch>`. If remove refuses
  (dirty), don't force: move it to the list with `git -C <path> status --short`.
  Local branch only — never delete a remote branch; the repo's release flow may
  still need it.
- **act:** a branch in the merged list with no worktree, matching `feat/`, `fix/`,
  `chore/`, `phase/` → `git branch -d`.
- **list:** every other linked worktree: path, branch, ahead/behind `origin/$TARGET`,
  dirty or clean, and whether a session has it as cwd (`claude agents --json`).
- **list:** a worktree whose directory name doesn't match its branch name
  (`feat-42-x` vs `feat/47-y`) — flag it; that's the old mess, and someone has to
  say which name is right.
- Anything under `$ROOT/.claude/worktrees/` that `git worktree list` doesn't know
  about is a stray directory → list with size; don't delete.

## 2. herdr

Skip if `test "${HERDR_ENV:-}" = 1` fails. `herdr workspace list`, then per
workspace `herdr tab list --workspace <id>` and `herdr agent list`.

- **act:** a tab labelled `NN-<slug>` (a phase tab) whose `phase/…` branch no
  longer exists → `herdr tab close <tab-id>`. The phase landed; the orchestra
  missed its cleanup.
- **act:** an issue workspace (label `<id>-<slug>`) whose `feat/<id>-<slug>` branch
  is merged into `origin/$TARGET` and whose `orch-<id>` is `idle` or gone → `herdr
  workspace close <ws-id>`. Main opened it (`/start-issue`), so main closes it; the
  orchestra can't close the room it's sitting in. Do this *before* pass 1 removes
  the issue worktree — the workspace's cwd is that worktree. Order: close
  workspace → remove worktree → delete branch → delete work directory (pass 3).
- **Epic children** branch from the epic branch, not the target, so "merged" for a
  child means its branch is an ancestor of `feat/<epic>` (`git merge-base
  --is-ancestor feat/<child> feat/<epic>`) — and the epic itself is merged when
  `feat/<epic>` is in `origin/$TARGET`. A child workspace is closed when its
  branch is in the epic branch *and* the epic branch is merged; before that, list it.
- **list:** an issue workspace whose branch is merged but whose orch is `working`
  or `blocked` — something's still happening there; show it.
- **list:** any pane in `blocked` state, with the agent name — someone is waiting on
  a permission prompt.
- Never close a workspace you can't tie to a merged issue branch, and never a tab
  you can't tie to a merged phase branch.

## 3. Work directories

`<main checkout>/.claude/work/<id>-<slug>/` holds an issue's working files
(`design.md`, `ledger.md`, `research/`, `phases/`, an epic's `plan.md`). Nothing
in it is durable — the ledger was closed into tickets or the MR description at
G3, decisions and spec live in the repo — so a closed issue's directory is just
disk. `ls "$ROOT/.claude/work/"`:

- **act:** a directory whose issue this run just put away (workspace closed in
  pass 2, or worktree removed in pass 1 with the branch merged) → `rm -r` it.
- **act:** a directory whose `feat/<id>-<slug>` branch is merged into
  `origin/$TARGET` and no longer exists locally — an issue swept on an earlier
  run before this pass existed → `rm -r` it.
- **list:** a directory with no branch, no worktree and no workspace at all
  (`plan-<slug>/` from a standalone `/phased-implementation`, or an issue that
  was abandoned before its first commit) — show it with its mtime; the user
  decides.
- **list:** everything else (its issue is in flight) — one line, so the user sees
  what's open.
- Never delete a directory whose branch is unmerged, even if the workspace is
  gone: the orchestra may be restarted with `--resume` and needs it.

Transition: an issue from before this layout has its working files in git under
`docs/design/<id>-<slug>/` (or the repo's equivalent). Its orchestra `git rm`s
that at G3; if a merged issue still has one, list it as a finding — sweep doesn't
commit.

## 4. Sessions

```
claude agents --json --all
```

- **list:** entries with a `pid` and kind `background`, idle, older than a day:
  name, pid, cwd, started. The user kills; you don't (`kill <pid>` is one line for
  them, and a background session may be something they're about to resume).
- **list:** entries without a `pid`: dead records; say they can be removed from the
  `claude agents` view.
- `ListAgents`: an `orch-<id>` whose issue branch is merged — say so.

## Report

```
Swept:
- closed workspace 59-venue-follows-pair (MR merged, orch idle)
- removed worktree <path> (branch <b>, merged into dev)
- closed tab <label> in <workspace>
- deleted work dir .claude/work/59-venue-follows-pair/
Left for you:
- W-1 <path> — <branch>, 3 ahead, dirty, cwd of market-worker
- K-1 .claude/work/plan-retry-fetcher/ — no branch, last touched 12d ago
- S-1 pid 50930 data-market-main — bg, idle 7d, /Users/…/feat-data-market
- X-1 docs/design/57-contest/ still in git on a merged issue — orchestra skipped the G3 git rm
```

`W-`/`K-`/`S-`/`X-` rows are numbered so the user can answer "W-1 remove, K-1
delete, S-1 kill". Nothing swept and nothing left → say exactly that in one line.
When the org main asked for this sweep, send it the same report verbatim after
printing it.
