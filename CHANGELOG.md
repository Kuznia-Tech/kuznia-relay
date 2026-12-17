# Changelog

Spec versions. File and folder names are a contract (SPEC section 4), so any change to them is listed here.

## 1.3 (2026-12-17)
Per-step files, a project layer that wins over the defaults, extra steps, and a map for AI agents. The five steps behave as in 1.2.

`pitch/` (slide decks and rendered copies of the spec) is removed from the repo; `SPEC.md` is the only copy here.

**Naming changes (tools must update):**
- New folder `Workflow/Steps/` with one file per step: `1 Analyze.md`, `2 Spec check.md`, `3 Build.md`, `4 Review.md`, `5 Done.md`, and `4a Pre-push review.md`. Step names are unchanged.
- New folder `Custom/` at the knowledge-base root: `All steps.md`, `Planner.md`, `Review standards.md`, and `<#> <Step>.md` per step. A `replaces: default` first line makes a step's Custom file replace the step file.
- New file `CUSTOMIZE.md` at the knowledge-base root. `CLAUDE.md` now also imports it.
- Extra step names: `<#><letter> <Step>`, the number of the step they follow plus a letter. Relay ships `4a Pre-push review`; prompts and reports `<TaskID> - 4a Pre-push review[ (n)].md`.
- New optional `RELAY.md` key `extra_steps` (each entry `step`, `run: always | on_request`; absent or `none` = no extra steps).
- New planner command `add step <task>: <step>`, for any step listed in `extra_steps` (`always` or `on_request`).
- Task card: new body line `**Extra steps:**` (front matter unchanged).
- `Workflow/Templates/Prompt.md` is now a thin wrapper: new **Step file** and **Project rules** lines; the "Rules for this step" section with its "(Review) …" bullets is gone (moved to the step files).
- `Workflow/Templates/Report.md`: the per-step "Findings or changes" bullets moved to the step files; an evidence block follows the Findings table for every check.

**Rules:**
- Every prompt links its step file and the non-empty Custom files (SPEC section 9, section 12). The planner builds prompts from the step files.
- Custom files change only step-file content and the planner's defaults (`Planner.md`); `SPEC.md` and `AGENT-RULES.md` always win. Order, strongest first: `SPEC.md` and `AGENT-RULES.md`, `Custom/<step>.md`, `Custom/All steps.md`, the step file. Empty Custom files change nothing. A file that replaces the step file is linked once, as the step file.
- The six core rules a Custom file most often runs into: one step per agent in a fresh context; checks never fix; a reviewer never reviews its own code; push only to `allowed_remote`; file and folder names; the verdict line (SPEC 12.3, `AGENT-RULES.md`).
- `Custom/4 Review.md` also applies to `4a Pre-push review`; when it replaces the default, Pre-push review uses its checklist.
- Extra steps run only when listed in `extra_steps` (SPEC 5.4); each entry has `step` and `run`. When step N is finished, the task moves to the first extra step `N<letter>` on the card, in letter order, before N+1. An extra check runs again after any later fix round that changes code it already checked; then the task returns to the step that was waiting, and if the extra check's own fix round changed code, the next round of that waiting check (e.g. `4 Review (n)`) runs before approval. Approval after a clean extra-step re-check moves to the step after that extra step.
- `4a Pre-push review` sits after code approval and before Done: a fresh agent reviews the whole change against `base` (the feature branch with the commit under review merged: the approved commit, or on a re-check the last fix-round commit), runs `env.worktree_setup` and the Done test list, and re-checks every earlier outside reviewer comment with `file:line`. Its findings go through a normal fix round; its re-check shares the fix round's number. A finding in another task's code names that task and becomes a new corrective task; on this card it is marked `moved (<task ID>)`.
- New finding status `moved (<task ID>)`: fixed in a new corrective task; counts as closed for this task (SPEC 6.6).
- The round limit counts runs, not the number in the name.
- "Evidence or drop" applies to every check step (Spec check, Review, extra checks) and is in `AGENT-RULES.md`, so a replacing Custom file can't drop it.
- Review has a general quality checklist, "evidence or drop" for every finding, and a one-line reply format for fixed findings. Review steps read `Custom/Review standards.md` first when it isn't empty. Running the test commands in Review stays optional, as in 1.2.
- Fix-round reports give what changed per finding, then that reply line, and list the sibling code checked; a sibling with the same bug is reported, not fixed.
- Every prompt links its step file; extension steps link their extension file instead.
- `Custom/` is written by the Owner, or the planner when the Owner asks. Step files, templates, `SPEC.md`, `AGENT-RULES.md` and `CUSTOMIZE.md` are never edited for project wishes.

## 1.2 (2026-11-06)
From the first external review (Codex and Claude dry runs).

**Naming changes (tools must update):**
- Board "Now" links include the folder: `[[Prompts/P1-T2 - 3 Build]]`.
- The check verdict is the report's last line, `Verdict: clean` or `Verdict: fix round needed: F3, F5`; the header field is gone.
- Step names are fixed: `1 Analyze`, `2 Spec check`, `3 Build`, `4 Review`, `5 Done`. A spec fix is a Steps-table row `2 Spec fix (n)`, with no prompt or report.
- Task branches and Done tags cover sub-tasks (`wip/p1-t7c-<slug>`); the slug rule is defined.
- Done merge commits start with `[<TaskID>] Merge`. Finding ranges use an ASCII hyphen (`F5-F9`).
- `RELAY.md` config lives in YAML front matter; new keys `base`, `worktrees`, `allowed_remote.url`, `test_commands.done`.
- Paste line: `P1-T2 - 3 Build: read and follow <path>`.

**Rules:**
- Done has a prompt and a report; the planner records it on `report`. `approve` writes a Steps-table row.
- New section 5.3 on branches and worktrees; the commands are in `AGENT-RULES.md`.
- Fix rounds: a proof command instead of a test for findings that aren't about behaviour; new files go through a spec fix first.
- Prompts use absolute paths; agents check the remote URL against `allowed_remote`.
- New `plan <F>` command and Plan and Improvements templates.
- The planner may read the repo; agents decide only things that don't change behaviour; the Owner's review of a decision goes through the planner.
- The round limit also stops when the same finding is reopened twice.
- `SPEC.md` and `AGENT-RULES.md` are copied into the knowledge base.
- The first Build creates the task branch with `--no-track` and pushes it with `-u`; every push names its target.
- Feature delivery: the Owner opens the feature pull request and cleans up worktrees and branches.
- The remote check covers push URLs too. Code approval names the reviewed commit, and Done merges exactly that commit.
- Scratch folders start with the repo folder name. Reports are published by renaming a temp file. A blocked report keeps the task on its step.
- QA failures become a new corrective task; Done tasks are never reopened.
- The planner's task lifecycle (who writes the Spec, when steps move, Analyze skips decided at `plan`) is in `kit/AGENTS.md`.
- Extensions may add task ID forms, steps and config keys.

## 1.1 (2026-11-05)
- Coordinator, morning summaries, machines, load limits and multi-planner locks moved to `extensions/coordinator.md`.
- QA and the Validator role moved to `extensions/qa.md`; special task IDs (`P1-QA`) are defined there.
- Building tools moved to `docs/tools.md`.
- `Status.md` folded into `Board.md`; `<F> - Log.md` folded into the task card and the Plan; `Decisions to review.md` merged into `Decisions.md`; `Messages.md` removed.
- Task IDs allow one sub-level (`P1-T7c`, not `P1-T7c2a`); free-text round qualifiers removed.
- Source precedence is one ranked list in `RELAY.md`; the agency-specific default list and the UI design rules are no longer in the spec (`ui_rule` stays as an optional config key).
- Rules for agents live only in `AGENT-RULES.md`.
- The report contract and project config point to their templates instead of repeating them; the state diagram is replaced by the rules it carried.
- Links may be plain Markdown, except the Board "Now" table.
- "Kuznia" is spelled without the ź in English text.

## 1.0 (2026-11-05)
- First version: spec, agent rules, templates.
