---
name: start-issue
description: Turn a request into a running issue — create or resolve the GitLab issue, open the issue worktree, work directory and herdr workspace, start the orchestra session, and brief it so it begins intake. Run from the repo's main session. Use when the user says "start an issue for …", "make this an issue", "kick off #42", when a request fails the main session's sub-issue cap, or when an epic orchestra asks for its next child.
---

# Start an issue

From one sentence to an `orch-<id>` session running `/issue-orchestration` intake.
You do the mechanical part; the orchestra does the thinking. Total time should be
under a minute.

## Preconditions

- `test "${HERDR_ENV:-}" = 1` — without herdr, stop and tell the user; this skill
  has no manual fallback worth automating.
- `glab auth status` succeeds.
- You are in the main checkout on the integration branch, `git status --porcelain`
  empty, `git pull --rebase` done. Anything else → fix it or stop; never branch an
  issue off a stale or dirty base. (Epic children: see Epics — the caller is the
  epic orchestra in its worktree.)
- The repo facts and branch policy are settled (`main-session` intake). If you
  don't have them, that intake didn't happen — run it first.

## Steps

1. **Issue id.** Three cases, in this order:
   - The user named one (`#42`, a URL, a tracker ticket id) → `glab issue view 42
     --comments`, or the tracker skill's read for a ticket id. It must be open; a
     closed one is a stop-and-ask. A tracker ticket with no GitLab issue yet gets
     one through the tracker skill if it does that, else through `glab`.
   - Not named → search before creating: `glab issue list --search "<2-3 key
     words>"` (open issues). One plausible match → show it and ask "this one?";
     several → list them; none → create.
   - Create: through the tracker skill when the repo has one and it owns issue
     creation; otherwise `glab issue create --title "<short title>" --description
     "<the user's words, verbatim, plus any AC they stated>"` in the repo's
     language. Never invent requirements to pad the description; the orchestra's
     research fills that in.

   For an existing issue, the issue body and its comments are the requirement, not
   the user's one-liner — carry both into the brief (step 6), the issue text
   verbatim or, past ~40 lines, as a summary with a note that the orchestra must
   read the full issue itself.

   **Work id.** The id the repo's docs and MR titles use for this piece of work:
   the tracker ticket id when the repo has a tracker that issues them, else the
   GitLab issue number. The brief names it; the orchestra uses it wherever the
   repo's conventions want an id (decision records, commit subjects, MR title).
2. **Slug.** Kebab-case, ≤ 4 words, from the title: `42-multi-exchange`. Check
   `.claude/work/` and `git branch -a --list '*feat/42-*'` — a collision means the
   issue was started before. Without `--resume`, stop and tell the user which
   worktree/branch/work directory exists. **With `--resume`** (`/start-issue #42
   --resume`): take the existing branch (fetch it if it's only on `origin`), keep
   its slug, skip issue creation, and in step 3 create the worktree *from that
   branch* instead of `-b`: `herdr worktree create --cwd "$ROOT" --branch
   feat/<id>-<slug> --path "$ROOT/.claude/worktrees/feat-<id>-<slug>" …` (existing
   branch, no `--base`). The brief (step 6) says `Resume: yes — find where it
   stands from the work directory and git log; don't redo landed phases`.
   Used when an orchestra died. **Same machine only**: the work directory is not in
   git, so on another machine there is no `design.md` to resume from — there the
   orchestra re-runs intake from the branch and the MR, and the brief says so.
3. **Worktree + workspace.** The base is the branch policy's topic base (the
   integration branch when the policy names none); for an epic child it is the
   epic branch (see Epics).
   ```
   git worktree prune
   ROOT=$(git rev-parse --show-toplevel)
   herdr worktree create --cwd "$ROOT" --branch feat/<id>-<slug> --base <topic-base> \
     --path "$ROOT/.claude/worktrees/feat-<id>-<slug>" --label <id>-<slug> --no-focus
   ```
   **`--path` must be absolute.** Verified 2026-09-11: a relative `--path` is
   resolved against the herdr *workspace's* cwd, not the repo root and not `--cwd`,
   which is how worktrees end up outside the repo. `--cwd` must point inside the
   repo or herdr refuses (`not_git_worktree`). Run it from the main session, whose
   workspace already is the repo: when the calling workspace is a different repo,
   herdr silently creates and focuses an extra "source" workspace for the repo as a
   side effect (also verified), which you'd then have to close.

   Output (verified): `.result.workspace.workspace_id`, `.result.root_pane.pane_id`,
   `.result.tab.tab_id`. The tab comes labelled `1`; `herdr tab rename` it to `orch`.

   **Split the orch tab half/half** before starting anything: the orchestra lives
   in the left (root) pane, the right pane is the user's shell for reading
   `design.md`, the spec diff, and the MR without leaving the workspace.
   ```
   herdr pane split --pane <root_pane> --direction right --ratio 0.5 \
     --cwd "$ROOT/.claude/worktrees/feat-<id>-<slug>" --no-focus
   ```
   The orchestra goes into `<root_pane>` (step 5), never into the split. Phase tabs
   (opened later by the orchestra) stay single-pane; nobody reads in them.
   If the command fails, fall back to the two-step form: `git worktree add -b
   feat/<id>-<slug> "$ROOT/.claude/worktrees/feat-<id>-<slug>" <topic-base>`, then
   `herdr workspace create` and `herdr tab create --workspace <ws> --cwd <path>
   --label orch --no-focus`. Either way, confirm with `git worktree list` that the
   new path is under `$ROOT/.claude/worktrees/` before going on.
4. **Work directory.** The issue's working files live outside git, in the main
   checkout:
   ```
   WORK="$ROOT/.claude/work/<id>-<slug>"
   mkdir -p "$WORK"
   git check-ignore -q "$WORK" || echo ".claude/work/" >> "$ROOT/.git/info/exclude"
   ```
   `.git/info/exclude` is local to this clone and not part of the repo, so adding
   the line there is yours to do; if the repo's own `.gitignore` doesn't cover
   `.claude/work/`, say so in the report once — whether to add it to the repo is
   the user's call. Resume → the directory already exists; leave it.
5. **Start the orchestra.**
   ```
   herdr agent start orch-<id> --kind claude --pane <root_pane> -- \
     -n orch-<id> --model <fable|opus> --add-dir "$WORK"
   ```
   `--add-dir` is what lets a session whose cwd is the worktree write into the
   work directory; without it every ledger edit hits a permission prompt.

   **You pick the orchestra's model.** `fable` (`claude-fable-5-1`) when the issue
   has judgment in it — any of: cross-domain (fe + be), a new module or a contract
   to shape, the request is ambiguous, or it touches a module whose spec doesn't
   exist yet. Needing research is *not* a reason — research runs on sonnet
   subagents whatever the orchestra is. `opus` when it's execution against an
   existing pattern: single domain, spec already describes the module, the phases
   are obvious from the request ("add exchange #4 like the other three"). If the
   user named a model, that wins. Say which you chose and why in one line of the
   report. This blocks until the session is ready (~5 s). Failure → close the tab,
   leave the worktree, report.
6. **Brief it.** `SendMessage` to `orch-<id>`, one message, self-contained:
   ```
   Issue #<id> <slug> — run /issue-orchestration from intake.
   GitLab: <issue url>          Work id: <REQ-0055 | #42>
   Request, in the user's words: "<verbatim>"
   Issue body / comments: <verbatim, or summary + "read the full issue with glab issue view <id> --comments">
   Work dir: <absolute path>    (your design.md, ledger.md, research/, phases/ go here; not in git)
   Repo facts: spec=<rule>  decisions=<rule | none>  tracker=<skill | none>  mr=<skill | none>  contracts=<list | none>
   Branches: target=<branch>  topic-base=<branch>  <anything else the policy says>
   Epic: none | #<epic-id> — plan at <epic work dir>/plan.md, entries PH-01..PH-03 are yours; report to orch-<epic-id> at G3, not an MR
   Resume: no | yes — <one line>
   Related spec files: <paths per the spec rule, your best guess; "none known" if none>
   Context the user gave: <links / MR ids / anything pasted, or none>
   Mockup: none | <path, in whatever repo it lives> — this is spec; cite it, don't copy it
   Gates G1/G2/G3 and blockers go to the user, not to me. Do not message me at all — cross-issue facts are in the other issues' work directories and git worktree list.
   ```
7. **Report to the user**, four lines: workspace label, orchestra name and model
   (with the one-line why), "next thing you'll see is G2 (design.md) — or G1 if
   research raises questions". Then you're done with this issue.

## Epics

An epic is an issue whose phases are issues. Its orchestra (`orch-<epic-id>`)
holds the epic branch `feat/<epic-id>-<slug>` as the integration branch for its
children and stays alive until the last child has merged (see
`issue-orchestration`, "Epic orchestra"). Children are started from here:

`/start-issue … --epic <epic-id> PH-xx..PH-yy` — same steps, with three changes:

- the GitLab issue is created as a child of the epic's issue (`glab issue create …
  --linked-issues <epic-id>` or the tracker's own way), slug `<epic-slug>-<xx>-<yy>`;
- the worktree's base is `feat/<epic-id>-<slug>` (fetch it first if the epic
  orchestra pushed it), **not** the topic base — a child depends on what the
  previous children landed, and the epic branch is where they landed;
- the brief's `Epic:` line points at the epic's work directory plan and the
  entries, and says the child reports to `orch-<epic-id>` at G3 instead of opening
  an MR.

**The epic orchestra runs this itself**, from its own worktree, when a child's
`Depends on` are all landed — it holds the plan and the landing order, and
orchestras never message main. The preconditions change accordingly: the
calling session is `orch-<epic-id>` in `.claude/worktrees/feat-<epic-id>-<slug>`,
not main; `git status --porcelain` empty there; `$ROOT` is still `git rev-parse
--show-toplevel`. `Parallel-ok` children may be started together from the same
epic sha. The report in step 7 goes to the user from the epic orchestra.

## Not this skill's job

Deciding whether it should have been a `/sub-issue` (the main session does that
before calling this), reading the tracker to enrich the description (the
orchestra's research does that), or waiting for the orchestra (it reports to the
user directly).
