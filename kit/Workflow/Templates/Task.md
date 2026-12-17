---
id: PX-TY
feature: PX
step: 1 Analyze
state: active
branch:
merge:
---
# PX-TY Task name

Feature: [[PX - Plan]] · Tracker: [[Board]] · Config: [[RELAY]]

**Step:** 1 Analyze · **Waiting on:** Owner · **Next:** `prompt PX-TY`

**Extra steps:** none (the `run: always` steps from `RELAY.md`, set at `plan` or `new task`, plus any added with `add step`)

## Goal
One or two sentences.

## Steps
| Step | Prompt | Report | Result | Date |
|---|---|---|---|---|
| 1 Analyze | | | | |

Other rows: `2 Spec fix (n)` (planner, no prompt or report), `Owner approved` (from `approve`), and each prompt run. Link prompts and reports as `[[Prompts/…]]` and `[[Reports/…]]`; write `—` when a row has none.

Step names: `1 Analyze`, `2 Spec check`, `3 Build`, `4 Review`, `5 Done`, plus the extra steps listed above (e.g. `4a Pre-push review`), with `(n)` for later rounds.

## Analysis summary
The planner fills this in after the Analyze report.

## Spec
The planner writes this. The Owner approves it.
- **Build:** what to build
- **Acceptance criteria:** checkable list, each linked to its source
- **Files:** where the change goes
- **Tests:** what to add
- **Out of scope:** what not to touch

## Findings
From Spec checks, Reviews and Pre-push reviews, filled in on "report". blocker / should fix → **fix**; nit → **later** ([[Improvements]]).

| ID | Found in | Severity | Finding | Decision | Fixed in | Status |
|---|---|---|---|---|---|---|
| | | | | | | |

Status: open → fixed → verified. Or: later, won't fix, blocked, reopened, moved (<task ID>).

## Open questions
