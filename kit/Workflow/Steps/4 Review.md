# 4 Review

Default step file, Kuznia Relay 1.3. Every `4 Review` prompt, re-checks included, links it; `4a Pre-push review` reuses its checklist and evidence rules. Don't edit it for project wishes: write them in `Custom/4 Review.md` (it applies to `4a Pre-push review` too), and what your reviewers keep flagging in `Custom/Review standards.md` (see `CUSTOMIZE.md`).

## Job
Review the task's code change against its Spec and the requirement sources, as a fresh agent that didn't write it. A check only finds and logs (SPEC section 6).

## The planner puts in the prompt
- The diff range: `<remote>/<feature branch>...<remote>/<task branch>`, and the commit under review.
- The last Build report and the last finding ID on the card.
- Re-check (`4 Review (n)`): the finding IDs from the last round and the fix-round report.
- `Custom/Review standards.md` first among the project rules, when it isn't empty.

## Rules
- Read-only: change no code. Work in a throwaway detached worktree. You may run the test commands there (run `env.worktree_setup` from `RELAY.md` first); it is not required.
- Read `Custom/Review standards.md` first when the prompt links it: it lists what this team's reviewers keep flagging. Check each point.
- Log findings in the report's Findings table, IDs continuing from the task card. Never fix them, never offer to.
- Severity: **blocker** (wrong behaviour, contradicts a decision or a requirement), **should fix** (real problem, not fatal: missing test, edge case), **nit** (polish, style, naming).
- **Evidence or drop.** Every finding has `file:line` and evidence: a failing test, a script, or an exact input → wrong result. For a finding that isn't about behaviour (a committed file, config, docs, style), the evidence is a command whose output shows it, or the quoted line. Write the evidence under the Findings table, one block per ID. A finding without evidence is dropped, not logged.
- **Re-check**, in this order: (1) each finding of the last round: fixed / partly / not fixed, with the test or proof command as proof; (2) only what the fix round changed, new problems only, settled points not raised again; (3) a quick end-to-end pass over the whole task.
- The report's last line is `Verdict: clean` or `Verdict: fix round needed: F3, F5` (blocker and should-fix IDs only; nits alone mean clean).

## Checklist
Go through every item. Skip one only when it can't apply, and say why in a few words.
1. **Correctness on every entry point.** Each way in (UI, API, CLI, jobs, imports) behaves as the Spec says, not only the one the tests use.
2. **Edge inputs.** Empty, missing, malformed and very large inputs.
3. **Error handling.** Errors are handled where they happen; user input never causes a server error or a crash.
4. **Security and permissions.** Who may call it, whose data it returns, injection, secrets in code or logs.
5. **Data safety.** Writes can't lose or corrupt data; migrations work both ways (up and down).
6. **Performance.** No per-item queries or calls in loops, no unbounded loops or loads.
7. **Off means old behaviour.** With the feature or its flag off, everything works as before.
8. **Tests.** Each acceptance criterion and each fixed bug has a test that fails before the change.
9. **Docs and comments.** They don't promise more than the code does.
10. **Consistency.** The change follows the codebase's existing patterns and components.
11. **Siblings.** The same bug in sibling code: the same pattern in nearby functions, files or entry points.

## Reply format for fixed findings
When a finding is fixed, the fix-round report (and any reply to a reviewer) says it in one line:

`F3: Fixed in <sha>, regression test <name>, siblings checked: <where, or "none found">`

For a finding that isn't about behaviour, `proof command <command>` takes the place of the regression test.

## Report
From `Workflow/Templates/Report.md`. Fill **Previous findings** (re-check only) and **Findings**, then the evidence blocks. Tests: the commands you ran and their counts, or `not run (read-only step)`. Last line: the verdict.
