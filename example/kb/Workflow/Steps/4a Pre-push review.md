# 4a Pre-push review

Extra step shipped with Kuznia Relay 1.3. It runs only in projects that list it under `extra_steps` in `RELAY.md` (SPEC section 5.4). Every `4a Pre-push review` prompt, re-checks included, links it. Don't edit it for project wishes: write them in `Custom/4a Pre-push review.md`; review rules in `Custom/4 Review.md` apply here too (see `CUSTOMIZE.md`).

**Place in the flow:** after code approval (`4 Review` clean and approved), before `5 Done`. Done pushes the feature branch, which is what outside reviewers (colleagues, upstream maintainers, review bots) see, so this is the last look before that push.

## Job
As a fresh agent that didn't write the code, review the **whole change** the push will carry: the feature branch with the commit under review merged in, against `base` from `RELAY.md`. Then re-check every earlier outside reviewer comment: handled or not. A check only finds and logs (SPEC section 6).

**The commit under review** is the approved commit, or, on a re-check, the last fix-round commit.

## The planner puts in the prompt
- The commit under review (the approved commit, or on a re-check the last fix-round commit), the task branch, the feature branch and `base`.
- The outside review comments to re-check: a pull request link, or a file in `sources/` the Owner saved them to, or "none yet".
- The last finding ID on the card.
- Re-check (`4a Pre-push review (n)`): the finding IDs from the last round and the fix-round report.
- `Custom/Review standards.md` first among the project rules, when it isn't empty, and `Custom/4 Review.md` when it isn't empty (its review rules apply here too).

## Rules
- Read-only: change no code, commit nothing, push nothing.
- Work in a throwaway detached worktree at `<remote>/<feature branch>`. Run `env.worktree_setup` from `RELAY.md` first. Build the whole change there without committing: `git merge --no-ff --no-commit <commit under review>`. If it conflicts, stop and report. Review `git diff $(git merge-base <base ref> HEAD)`, where `<base ref>` is `<remote>/<base>` if `base` is a branch, or `base` itself if it is a tag (the whole change against `base`, the merge included).
- Run the full Done test list (`test_commands.done`) on that tree and report the counts.
- Use the checklist, the evidence rule ("evidence or drop") and the severities from `4 Review.md`. When `Custom/4 Review.md` replaces the default (`replaces: default`), use its checklist instead. Read `Custom/Review standards.md` first when the prompt links it.
- **Outside comments.** For every earlier outside reviewer comment: handled (with the `file:line` that handles it) or not handled (with the `file:line` that still has the problem). A comment that isn't handled is a finding, severity **should fix** unless it is a blocker.
- **Findings outside this task's diff** (code from other tasks already merged into the feature branch): say so in the finding and name the task the code came from. They are not fixed in this task's fix round; the planner logs each as a new corrective task and marks it `moved (<task ID>)` on this card. Once every remaining finding is closed or moved, this check is clean.
- Log findings in the report's Findings table, IDs continuing from the task card. Never fix them, never offer to.
- **Re-check**, in this order: (1) each finding of the last round: fixed / partly / not fixed, with proof; (2) only what the fix round changed; (3) a quick end-to-end pass over the whole change, outside comments included.
- The report's last line is `Verdict: clean` or `Verdict: fix round needed: F3, F5` (blocker and should-fix IDs only; nits alone mean clean).

## Checklist
- The review checklist (from `4 Review.md`, or from `Custom/4 Review.md` if it replaces it), applied to the whole change, not only this task's diff.
- Every outside comment is in the Outside comments table.
- Nothing in the change that shouldn't go out: debug code, local paths, secrets, unrelated files, generated files.
- The full Done test list passes on the merged tree.

## Report
From `Workflow/Templates/Report.md`. Under "Findings or changes", an **Outside comments** table:

| Comment | By | Result | Where |
|---|---|---|---|
| one line, or a link | reviewer | handled / not handled (F<n>) | `file:line` |

Write "No outside comments yet" when there are none. Then **Previous findings** (re-check only), **Findings** (a finding outside this task's diff names its task) and the evidence blocks. Last line: the verdict.
