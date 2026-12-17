# 2 Spec check

Default step file, Kuznia Relay 1.3. Every `2 Spec check` prompt, re-checks included, links it. Don't edit it for project wishes: write them in `Custom/2 Spec check.md` (see `CUSTOMIZE.md`).

## Job
Check the Spec in the task card before anything is built: can it be built as written, does it match the requirement sources, and do its tests prove its acceptance criteria. A check only finds and logs (SPEC section 6).

## The planner puts in the prompt
- A pointer to the card's **Spec**.
- The last finding ID on the card, so new IDs continue from it.
- Re-check (`2 Spec check (n)`): the finding IDs from the last round and the Spec lines tagged with them.

## Rules
- Read-only: change no code and no knowledge-base file except your report.
- Log findings in the report's Findings table, IDs continuing from the task card. Never fix them, never offer to.
- Severity: **blocker** (can't be built, wrong behaviour, contradicts a decision or a requirement), **should fix** (real problem, not fatal: missing test, edge case, unclear spec line), **nit** (polish, style, naming).
- Give options A/B/C in "Suggested fix" only when there is a real choice.
- **Evidence or drop** (`AGENT-RULES.md`): quote the Spec line each finding is about, and the code `file:line` when the finding is about the code. A finding without evidence is dropped, not logged.
- **Re-check**, in this order: (1) each finding of the last round: fixed / partly / not fixed, with the Spec line as proof; (2) only what the spec fix changed, new problems only, settled points not raised again; (3) a quick end-to-end pass over the whole Spec.
- The report's last line is `Verdict: clean` or `Verdict: fix round needed: F3, F5` (blocker and should-fix IDs only; nits alone mean clean).

## Checklist
- Every acceptance criterion links its source and is checkable.
- Every acceptance criterion has a test in **Tests** that would fail without the change.
- **Files** names every file the change needs, and nothing outside the feature.
- **Out of scope** says what not to touch.
- The Spec doesn't contradict `Decisions.md` or a stronger requirement source (`source_precedence` in `RELAY.md`).
- The Spec fits the existing code: the parts it names exist, or it says they are new.

## Report
From `Workflow/Templates/Report.md`. Fill **Previous findings** (re-check only) and **Findings**, with the Spec line as "Where". Tests: `not run (read-only step)`. Last line: the verdict.
