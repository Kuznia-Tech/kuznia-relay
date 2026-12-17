# 1 Analyze

Default step file, Kuznia Relay 1.3. Every `1 Analyze` prompt links it. Don't edit it for project wishes: write them in `Custom/1 Analyze.md` (see `CUSTOMIZE.md`).

## Job
Read the code and answer the questions in the prompt, so the planner can complete the task's Spec.

## The planner puts in the prompt
- The questions to answer, numbered.
- The branch to read (`<remote>/<feature branch>`) and the throwaway worktree path.

## Rules
- Read-only: change no code. Work in a throwaway detached worktree (see "Where you work" in `AGENT-RULES.md`).
- Answer every question with `file:line` references. If the code can't answer one, say so; don't guess.
- No findings, no verdict.

## Checklist
- Every question has an answer or "can't tell from the code: <why>".
- Every answer points at `file:line`.
- Conflicts between the requirement sources and the code are under "Design check".

## Report
From `Workflow/Templates/Report.md`. Under "Findings or changes": one heading per question from the prompt, with its answer and `file:line` references. Tests: `not run (read-only step)` unless the prompt asks you to run something.
