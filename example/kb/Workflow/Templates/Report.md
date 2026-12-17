# Report: PX-TY - N Step

- **Date:**
- **Result:** done / partly done / blocked

## Summary
Three lines max: what you did and what came out of it.

## Findings or changes
What goes here is in your step file's "Report" section (`Workflow/Steps/<step>.md`, or the project's `Custom/<step>.md` if it replaces it). Checks (Spec check, Review, Pre-push review) fill the two tables below. Don't fix anything and don't offer to.

### Previous findings (re-check only)
| ID | Result | Proof |
|---|---|---|
| F3 | fixed / partly / not fixed | test name, or spec line |

### Findings
Most serious first. Continue the IDs from the task card (never reuse one).

| ID | Severity | Finding | Where | Suggested fix |
|---|---|---|---|---|
| F7 | blocker / should fix / nit | one line | `file:line` or spec step | one line; options A/B/C if there is a real choice |

Evidence (every check): one block per ID under this table, with the failing test, script or exact input → wrong result; for a Spec finding or one that isn't about behaviour, the quoted line or a command and its output.

## Design check
One line per point: match, conflict (with what), or gap (not in the sources). If `RELAY.md` has a `ui_rule`: the existing component used and the screen it copies (`file:line`), or what breaks the rule.

## Decisions you made

## Different from the spec
"None" if nothing.

## Open questions / blockers

## Git
```
remote check (fetch and push URLs = allowed_remote):
base (branch + commit):
worktree:
branch:
commits (hash + message):
git diff --stat:
push output (Build, fix round, Done):
```

## Tests
Commands you ran and their result (pass/fail counts). Read-only steps may write "not run (read-only step)".

## Suggested next step

<!-- Checks only (Spec check, Review, Pre-push review): replace this comment with the verdict as the file's last line, either `Verdict: clean` or `Verdict: fix round needed: F3, F5`. -->
