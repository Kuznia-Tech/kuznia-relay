# 3 Build

Default step file, Kuznia Relay 1.3. Every `3 Build` prompt, fix rounds (`3 Build (n)`) included, links it. Don't edit it for project wishes: write them in `Custom/3 Build.md` (see `CUSTOMIZE.md`).

## Job
- **First Build:** build the approved Spec on the task branch, with its tests, and push it.
- **Fix round (`3 Build (n)`):** fix only the finding IDs the prompt lists, and nothing else.

## The planner puts in the prompt
- First Build: a pointer to the approved Spec, the task branch, the feature branch and the task worktree path to create.
- Fix round: the finding IDs, the report they came from, any decision that picked an option, and the commit the worktree head must be at (the last commit in the previous Build report).

## Rules
- Stay on the task branch and inside the Spec. If the Spec is wrong or unclear, stop and say so in the report. Don't invent a different fix.
- First Build: create the task branch and its worktree from the remote feature branch with `--no-track`, push with `-u` (commands in `AGENT-RULES.md`).
- Fix round: reuse the existing task worktree. First check its head equals the commit named in the prompt; if not, stop and report.
- Fix round: fix only the listed IDs. For each, add a test that fails on the old code, or, for a finding that isn't about behaviour (a committed file, config, docs), a command whose output proves the fix. One commit: `[<TaskID>] Fix F3-F5`.
- Fix round: look for the same bug in sibling code (the same pattern in nearby functions, files or entry points). List what you checked. A sibling with the same bug goes under "Open questions / blockers"; don't fix it in this round.
- A fix that needs a file or a change the Spec doesn't cover: stop and report. It goes through a spec fix first.
- Stage files by name and check `git status` before committing. Never commit build output or caches.
- Commit messages start with `[<TaskID>]`. Push after each commit, to the allowed remote, with an explicit target.

## Checklist
- The remote check passed and the base commit is in the report.
- Every acceptance criterion is covered by a test that passes.
- The test commands from `RELAY.md` pass; counts are in the report.
- `git status` is clean; nothing generated is committed.
- The branch is pushed; the push output is in the report.

## Report
From `Workflow/Templates/Report.md`. Under "Findings or changes":
- First Build: what changed, file by file.
- Fix round: one row per finding ID: what changed, then the reply line from `4 Review.md`: `F3: Fixed in <sha>, regression test <name> (or proof command <command>), siblings checked: <where>`.

Git and Tests hold real output, push output included.
