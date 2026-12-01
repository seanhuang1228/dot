---
name: item-ledger
description: Numbering and recording rules for trackable items (findings, tasks, questions, decisions, risks, ideas, unverified premises) inside one issue's working ledger. Use whenever a response would hand the user 4+ trackable items at once, when the user mentions an item ID like F-07 or T-03, or when the user says "record this", "track these", or "add to the ledger". The ledger is a working file in the issue's work directory, outside git; at close every open item goes to the repo's tracker or the MR description, and the file is deleted.
---

# Item Ledger

When work produces many items at once (review findings, open questions, follow-up
tasks), the user cannot trace them from chat scrollback. Every trackable item gets
a short stable ID and one line in the issue's ledger file. Later, the user or any
agent refers to the item by ID alone.

The ledger is **scoped to one issue and lives exactly as long as it**. There is no
repo-level ledger in this workflow: what the system is lives in the repo's spec,
settled decisions live in the repo's decision record, and work still to do lives in
the repo's tracker (or, when the repo has none, in the MR description). The ledger
is the scratch book between those three.

## ID grammar

```
<CAT>-<NN>        examples: F-07  T-03  Q-12
```

- **CAT** — one uppercase letter from the category registry below.
- **NN** — per-category counter, starting at `01`, zero-padded to 2 digits.
  At 100 it becomes 3 digits (`F-100`); never re-pad existing IDs.
- Exactly one canonical spelling: uppercase letter, hyphen, zero-padded number.
  Never write `f-7`, `F7`, or `F-7` — one spelling means one grep hit.

### Category registry

| Code | Meaning    | Typical source                                   | At close |
| ---- | ---------- | ------------------------------------------------ | --- |
| `F`  | Finding    | Phase check, review, investigation               | open → ticket or follow-up line |
| `T`  | Task       | Work someone must do                             | open → ticket or follow-up line |
| `Q`  | Question   | Needs an answer from the user                    | must be closed; open → reported |
| `D`  | Decision   | A choice made, with its rejected alternative     | already recorded elsewhere; pointer only |
| `R`  | Risk       | Known hazard, not yet a task                     | open → ticket or follow-up line |
| `I`  | Idea       | Maybe later; explicitly not committed            | open → ticket or follow-up line |
| `U`  | Unverified | A premise research could not confirm             | open → ticket or follow-up line |

Adding a category is allowed but rare: pick an unused uppercase letter, add a row
to the ledger's registry section first, then mint IDs. Never repurpose a code.

## Qualified ids

Inside the issue (its work directory, its orchestra, a session whose brief names the
issue) ids are unqualified: `F-03`. From anywhere else an issue item is written
`42/F-03`. The ledger file is deleted at close, so a qualified id in a durable
place (spec, code, a decision record) would dangle — **never cite a ledger id from
anything that outlives the issue**. Cite the decision record's own id instead (see
`D` below), or carry the fact itself.

## `D` rows point, they don't hold

A decision is settled the moment it is made, and it is recorded **where the repo
records decisions** — the repo's CLAUDE.md says where and in what shape (an ADR
directory, a decisions file, whatever the repo keeps); the main session asked the
user at intake when the repo didn't say. The ledger's `D` row is the pointer:

```
- D-03 done — 統一格式數值用 string，否決 f64 (→ docs/adr/data/42-decimal-as-string.md)
```

Write the record on the issue branch, in the same commit series as the work it
governs, not at close. Spec text and code cite the record's id, never `D-03`.

A repo that has no decision record (the user said "not needed" at intake) keeps
decisions in the ledger only; they are deleted with it. That is the user's call,
made once per repo, and the orchestra does not second-guess it per decision.

## Immutability rules

These make an ID safe to say in chat weeks later:

1. **Never reuse** a number, even after an item is dropped.
2. **Never renumber** existing items, even if the list looks sparse.
3. A cancelled item keeps its ID with status `dropped` — it is a tombstone,
   not a free slot.
4. Cross-reference between items inline by ID: `blocks T-03`, `answers Q-01`.

## Where it lives

```
<main checkout>/.claude/work/<id>-<slug>/
  ledger.md      # the index — one line per item, the only source of status and counters
  F-07.md        # detail file — only for items too complex for one line
  Q-02.md
```

The work directory is outside git (gitignored, beside `.claude/worktrees/`). From a
worktree, find it with `$(git rev-parse --path-format=absolute --git-common-dir)/../.claude/work/`.
One writer: the issue's orchestra. Workers, sub-issue sessions, and subagents
report; the orchestra mints. (Standalone `/phased-implementation` runs with no
orchestra keep a ledger in their own `.claude/work/plan-<slug>/` and are their own
writer.)

- The **index** is the single source of truth for existence, status, and counters.
- A **detail file** is optional, named exactly `<ID>.md`, created only when an
  item genuinely needs more than the index line (long analysis, reproduction
  steps, option comparison, quotes). Most items should not have one.
- Detail files never duplicate status — status lives only in the index.
- When a detail file exists, its index line ends with `(→ F-07.md)`.
- Dropped items keep their detail file — tombstone includes the body.

```markdown
# Ledger — #42 multi-exchange

next: F=08 T=04 Q=03 D=04 R=02 I=01 U=02

## F — Findings
- F-07 open — gateway drops SSE heartbeat under proxy buffering (services/gateway/src/sse.rs:41)
- F-06 done — billing idempotency key missing unique index

## D — Decisions
- D-03 done — 統一格式數值用 string，否決 f64 (→ docs/adr/data/42-decimal-as-string.md)

## T — Tasks
- T-03 blocked — add retry to news fetcher; blocks on Q-02
```

Format rules:

- The `next:` line holds the next unminted number per category. Update it in the
  same edit that mints an ID. It is a working file with one writer, so a counter
  here collides with nothing.
- One line per item: `- <ID> <status> — <short title, ≤ ~100 chars>` plus an
  optional `file:line` or doc link. Long detail never goes in the index.
- Statuses: `open`, `done`, `dropped`, `blocked`. Newest item first within
  each section.
- Sections ordered by category code; omit empty sections.
- A finding the phase did not cause carries `pre-existing:` at the start of its
  title. Only the orchestra can tell, at mint time; the close step copies the
  marker into the ticket or follow-up line verbatim.

## Close

At G3, before the MR is opened, the orchestra walks the ledger once. Every row that
is still `open` or `blocked` in `F`/`T`/`R`/`I`/`U` goes to exactly one of:

- **a ticket**, through the tracker skill the repo's CLAUDE.md names (the brief
  carries the name). One item, one ticket; the ticket text is self-contained —
  the ledger line plus whatever the detail file holds, paths and numbers inline,
  because the ledger is about to be deleted. The ledger row gets the ticket id.
- **a follow-up line in the MR description**, when the repo has no tracker — a
  `## Follow-ups` section (or whatever section the repo's MR template provides
  for this), one item per line, same self-contained rule, source id at the end:
  `- **[bug] gateway drops SSE heartbeat under proxy buffering** — <symptom,
  repro, impact>. (F-07, pre-existing)`
- **accepted**: the thing is known and will not be fixed. That is a decision —
  record it where the repo records decisions, and add one line to the spec
  section it concerns. **Accepting is the user's call**: the G3 report lists the
  rows the orchestra proposes to accept, and anything the user doesn't nod to is
  ticketed instead.

`D` rows need nothing — their record already exists. An open `Q` must not exist
at close; one that does is a line in the G3 report, not something to invent an
answer for.

Then the file is left alone. `/sweep` deletes the whole work directory once the MR
is merged; nothing in it is copied anywhere at that point.

## Behavior

**When producing 4+ trackable items** (or fewer, if the user will act on them
later): mint IDs, write them to the ledger, and prefix every item in the chat
response with its ID so the user sees the same IDs that were recorded.

**When the user mentions an ID**: read the index, then the item's detail file if
one exists, resolve the item, act on it. If the ID does not exist, say so — never
guess which item was meant.

**When an item's state changes** (fixed, answered, abandoned): update its status
in the ledger in the same turn the change happens, not in a batch later.

**Overhead discipline**: do not load the ledger speculatively — read it only when
minting, resolving a mentioned ID, or updating status.
