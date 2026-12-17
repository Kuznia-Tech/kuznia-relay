# 5 Done

Default step file, Kuznia Relay 1.3. Every `5 Done` prompt links it. Don't edit it for project wishes: write them in `Custom/5 Done.md` (see `CUSTOMIZE.md`). The merge rules below are also in `SPEC.md` and `AGENT-RULES.md`, so a Custom file can add to them, not change them.

## Job
Merge the approved commit into the feature branch, run the full Done test list, tag and push (SPEC section 5.2).

## The planner puts in the prompt
- The task branch and the approved commit (from the code approval row on the card).
- The feature branch, the feature worktree and the Done tag.
- The last check report: the clean Review, or the clean Pre-push review if one ran.

## Rules
- Work in the feature worktree from `RELAY.md`. This is the only step that may touch it.
- Fetch, then check `<remote>/<task branch>` equals the approved commit. If it moved, stop: the new code needs a review.
- Merge exactly that commit: `git merge --no-ff -m "[<TaskID>] Merge <task branch>" <approved commit>`.
- Run the full Done test list (`test_commands.done`), not a subset. Re-run a file that times out on its own before calling it a failure.
- Tag the merge commit with the Done tag, then push the feature branch and the tag: `git push <remote> <feature branch> <done tag>`.
- A merge conflict or a red suite after the merge: stop and report, don't push.
- Keep the task branch.

## Checklist
- Remote task branch at the approved commit, checked after fetch.
- Merge commit message `[<TaskID>] Merge <task branch>`, made with `--no-ff`.
- Full Done test list green; counts in the report.
- Tag on the merge commit; branch and tag pushed; push output in the report.

## Report
From `Workflow/Templates/Report.md`. Under "Findings or changes": merge hash, Done tag, full test output, push output.
