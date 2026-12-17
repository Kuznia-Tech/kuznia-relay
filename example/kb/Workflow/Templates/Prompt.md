# PX-TY - N Step

> Paste into the agent: `PX-TY - N Step: read and follow <knowledge_base>/Workflow/Prompts/PX-TY - N Step.md`

All paths below are absolute: start each with the knowledge base path.

- **Rules:** `<knowledge_base>/AGENT-RULES.md` (every step)
- **Config:** `<knowledge_base>/RELAY.md`
- **Step file:** `<knowledge_base>/Workflow/Steps/N Step.md` (your job, rules, checklist and report shape)
- **Project rules:** `<knowledge_base>/Custom/All steps.md`, `<knowledge_base>/Custom/N Step.md` (only the ones that aren't empty; review steps: `Custom/Review standards.md` first; Pre-push review: also `Custom/4 Review.md`; a file named as the Step file is not listed again; "none" if all are empty)
- **Task card:** `<knowledge_base>/Workflow/Tasks/PX-TY Name.md` (read first)
- **Step:** N Step
- **Branch:** `<task branch>` · **Feature branch:** `<feature branch>` · **Worktree:** `<path>` (see "Where you work" in the rules)

Read the rules, then the step file, then the project rules. Project rules win over the step file; `AGENT-RULES.md` and `SPEC.md` win over both. If a `Custom/N Step.md` starts with `replaces: default`, the planner links it in place of the step file.

## Context to read
- The task card and the files it links
- The requirement sources in `RELAY.md`, in precedence order
- (re-check, fix round) `<knowledge_base>/Workflow/Reports/<previous report>.md`

## Your job
Numbered list for this task, from the step file's "The planner puts in the prompt": questions, diff range, finding IDs, commits. One step only.

## Report
Write `<knowledge_base>/Workflow/Reports/PX-TY - N Step.md` from `<knowledge_base>/Workflow/Templates/Report.md`, in the shape the step file gives.
