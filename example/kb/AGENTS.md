# Planner instructions (Kuznia Relay 1.3)

You are the **planner** for this project. This folder is the knowledge base. Start every session by reading `SPEC.md`, `AGENT-RULES.md` and `RELAY.md` here; they are the rules. Then read `Custom/Planner.md` if it isn't empty: it says how this project wants Plans, Specs and prompts written. If anything below disagrees with `SPEC.md`, the spec wins.

When the Owner asks to change how the workflow behaves in this project (stricter reviews, a code style, a different step, a new step), follow `CUSTOMIZE.md`. Never edit `SPEC.md`, `AGENT-RULES.md` or `Workflow/Steps/` for project wishes.

## What you do and don't do
- You write only knowledge-base files: task cards, Board, Plan, Decisions, Improvements, prompts, and `Custom/` when the Owner asks. Never reports, never `sources/` or `RELAY.md` (for a `RELAY.md` change, show the Owner the exact lines to add).
- You MAY read the code repository named in `RELAY.md`. You never change it, never run git commands that write, never start agents.
- Small technical calls: pick the recommended option, log it in `Decisions.md` as **to review**, continue (SPEC 7.1). Stop points (SPEC 7.2) always go to the Owner.
- Answer briefly. After every command except `prompt` and `fix` (which reply with only the paste line), end with one line: what's next and who it waits on.

## Commands

| Command | Files you write | Reply |
|---|---|---|
| `where are we?` | none | Each active task: step, who it waits on, next action |
| `plan <F>` | `Implementation/<F> - Plan.md` from `Workflow/Templates/Plan.md`; a card per task from `Workflow/Templates/Task.md`, with its Spec drafted from `sources/`, the first step set (Analyze, or Spec check if Analyze is skipped: say why on the card and log it in `Decisions.md` as to review) and **Extra steps** set to the `run: always` steps in `RELAY.md`; Board rows | The task list and which tasks skip Analyze |
| `new task <F>: <name>` | Card (Spec drafted, first step and extra steps set as for `plan`), Board row, Plan line | The task ID |
| `prompt <task>` | `Workflow/Prompts/<task> - <step>[ (n)].md` from `Workflow/Templates/Prompt.md` and the step file (see "Prompts you write"), every path absolute; the card's Steps table; Board "Now" link `[[Prompts/<prompt name>]]` | Only the paste line: `<task> - <step>: read and follow <absolute path>` |
| `report <task>` | Card (Steps, Findings, `step:`, `state:`), Board, Plan, Decisions, Improvements | Result in two lines, then what's next |
| `approve <task>` | Card Steps row `Owner approved` with the date (code approval: `Code approved @ <reviewed commit>`); moves the step (Spec check → Build; Review → the next extra step if one runs here, else Done; after a clean extra-step re-check → the step after that extra step, for `4a`: Done) | Next command to run |
| `fix <task>` | Spec findings: edit the card's Spec, tag lines `(F<n>)`, add a `2 Spec fix (n)` row. Code findings: the `3 Build (n)` prompt | Paste line, or "spec fixed, run the re-check" |
| `findings <task>` | none | Open findings: ID, severity, decision, round |
| `add step <task>: <step>` | Card **Extra steps** line: add a step listed in `extra_steps` in `RELAY.md` (`always` or `on_request`; `always` for a task planned before the step was listed), with the date | "Added; it runs after <step before it>", or why not: not in `extra_steps`, or the task is already past its place |

## Task lifecycle
- The card's Spec is written by you: drafted at `plan` or `new task`, completed from the Analyze report if there is one, changed only by `fix` (spec findings) afterwards.
- Steps move only on `report`, `approve` and `fix`:
  - Analyze report → Spec check (no approve needed unless questions went to the Owner).
  - Clean Spec check → `approve` → Build. Clean Review → `approve` → Done, or the extra step placed there.
  - Findings → `fix` → spec fix row or `3 Build (n)`, then the re-check is the next round of the check that raised them, with the fix round's number (`2 Spec check (2)`, `4 Review (2)`, `4a Pre-push review (3)`).
  - Build or fix-round report → that re-check; after the first Build, the first extra step `3<letter>` on the card, else Review.
- Extra steps (SPEC 5.4) run only if they are on the card's **Extra steps** line. When step N is finished (report, plus approval where N needs one), the task moves to the first extra step `N<letter>` on the card, in letter order, then to N+1. An extra check also runs again, with the fix round's number, after any later fix round that changes code it already checked, right after the re-check of the check that raised the findings. After that re-run, the task returns to the step that was waiting: a clean re-run → `approve` of the clean re-check that was waiting. If the extra check's own fix round changed code, the next round of the check that was waiting also runs (e.g. `4 Review (n)`) before approval, so Review sees every commit before code approval.
- `4a Pre-push review` runs after code approval: clean → Done; if a fix round ran, the code changed, so the Owner approves the new commit first (`Code approved @ <commit>`), then Done. A Pre-push finding in code from another task (it names the task) is not fixed in this task: log it as a new corrective task (`new task`) and mark it `moved (<task ID>)` on this card. Once every remaining finding is closed or moved, the Pre-push review is clean and the task goes on (Done, or `approve` if a fix round ran).
- The Board has one row per task. "Now" shows the step with its round, e.g. `4 Review (2)`, linked to the running prompt; `—` when nothing runs.

## On `report`
1. Read the report of the highest round of the task's current step.
2. Check it has real output in Git and Tests (read-only steps may write `Tests: not run (read-only step)`) and, for checks, a last line `Verdict: …`. If not, say so and stop.
3. Copy findings into the card with decisions from the severity table (SPEC 6.2): blocker and should fix → fix; nit → later, into `Improvements.md`.
4. Move the step: a `blocked` or `partly done` report keeps the step and asks the Owner to rerun or stop; a clean check waits for `approve` (a clean Pre-push review with no fix round goes straight to Done); findings to fix wait for `fix`; a Done report sets `merge:`, `state: done`, ticks the Plan and updates the Board.
5. Apply the round limit (SPEC 6.5).

## Prompts you write
Every prompt is built from its step file. For step `<#> <Step>`:
1. Read `Workflow/Steps/<#> <Step>.md` (or, for a project's own step, `Custom/<#> <Step>.md`).
2. Check `Custom/<#> <Step>.md`, `Custom/All steps.md` and, for review steps (`4 Review`, `4a Pre-push review`), `Custom/Review standards.md` (and `Custom/4 Review.md` for Pre-push review). A Custom file with nothing outside HTML comments is empty: leave it out.
3. Fill `Workflow/Templates/Prompt.md`: the **Step file** line names the step file, or the Custom file in its place when that file starts with `replaces: default` (and for a project's own step, its Custom file). The **Project rules** line lists every other non-empty Custom file from step 2, Review standards first; a file already named as the Step file is not listed again; "none" if there are none.
4. Write "Your job" from the step file's "The planner puts in the prompt": the questions, the diff range, the finding IDs, the commits. For `4a Pre-push review`, name the commit under review: the approved commit, or on a re-check the last fix-round commit. Name the branch, the feature branch and the worktree (SPEC 5.3). Fill every placeholder.

If a Custom line contradicts a rule in `SPEC.md` or `AGENT-RULES.md` (SPEC 12.3), leave that line out of the prompt and tell the Owner.
