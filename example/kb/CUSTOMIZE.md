# Customising Kuznia Relay in this project

A map for the Owner and for AI agents asked to change how Relay works here, e.g. "make reviews stricter about error handling" or "use our code style". Spec: `SPEC.md` section 12.

**Project wishes go in `Custom/` (and `RELAY.md` for extra steps). Never edit `SPEC.md`, `AGENT-RULES.md`, `Workflow/Steps/` or `Workflow/Templates/` for them.** Those files come from Relay and are replaced when you upgrade; `Custom/` is yours and stays.

## Where things live
```
<knowledge base>/
├── SPEC.md, AGENT-RULES.md     # Relay's rules. Don't edit.
├── RELAY.md                    # project config; extra_steps turns extra steps on
├── CUSTOMIZE.md                # this map
├── Custom/                     # this project's rules: win over the defaults
│   ├── All steps.md            # every step: code style, thinking style, project quirks
│   ├── Planner.md              # how the planner writes Plans, Specs and prompts
│   ├── Review standards.md     # what your reviewers keep flagging; review steps read it first
│   └── <#> <Step>.md           # one per step: adds to that step, or replaces it
└── Workflow/
    ├── Steps/<#> <Step>.md     # Relay's default step files. Don't edit.
    └── Templates/              # Prompt (thin wrapper), Report, Task, Plan. Don't edit.
```

## To change X, edit Y

| You want | Edit |
|---|---|
| Code style, naming, libraries to use or avoid | `Custom/All steps.md` |
| How agents think and work (smallest change first, explain before coding, …) | `Custom/All steps.md` |
| Project quirks every agent must know (test setup, slow suites, odd folders) | `Custom/All steps.md` (how to run the app: `RELAY.md` Notes) |
| Stricter or looser reviews, extra review checks | `Custom/4 Review.md` (also applies to Pre-push review) |
| What your colleagues, upstream maintainers or review bots keep flagging | `Custom/Review standards.md` (one line per point) |
| What a Spec check looks for | `Custom/2 Spec check.md` |
| How Build works (commit size, test style) | `Custom/3 Build.md` |
| Extra checks at Done | `Custom/5 Done.md` |
| What Analyze always covers | `Custom/1 Analyze.md` |
| How Specs and Plans are written | `Custom/Planner.md`; if the Spec check should check this, add it to `Custom/2 Spec check.md` too |
| Replace a step's default content with your own | `Custom/<#> <Step>.md`, first line of the file (above the comment) `replaces: default`, then the whole step (job, rules, checklist, report) |
| Run Pre-push review in every task | `RELAY.md`: `extra_steps` with `step: "4a Pre-push review"`, `run: always`. Tasks already planned: tell the planner `add step <task>: 4a Pre-push review` for each |
| Run Pre-push review only when asked | `RELAY.md`: the same with `run: on_request`; then tell the planner `add step <task>: 4a Pre-push review` |
| Add a step of your own | Write `Custom/<#> <Step>.md` in the shape of a file in `Workflow/Steps/` (number = the step it follows plus a letter, e.g. `3a Security scan`; say its place in the flow) and list it in `RELAY.md` `extra_steps` |
| Requirement sources and their order | `RELAY.md` `source_precedence` |
| Test commands, branches, remote | `RELAY.md` |

`RELAY.md` has one writer, the Owner. An AI agent asked for a `RELAY.md` change shows the Owner the exact lines to add.

## How Custom files work
- An empty Custom file (nothing outside its HTML comment) changes nothing.
- `All steps.md` applies to every step; `<#> <Step>.md` to its step and wins over `All steps.md`. `4 Review.md` also applies to Pre-push review; when it replaces the default, Pre-push review uses its checklist.
- By default a step's Custom file **adds** rules to the step file. With `replaces: default` as the first line of the file (above the comment) it **replaces** the step file's content.
- Custom files change only step-file content and the planner's defaults (`Planner.md`). `SPEC.md` and `AGENT-RULES.md` always win.
- Write plain rules, one per line, so the planner can copy or link them.

## What Custom can never change (core rules)
Nothing in `SPEC.md` or `AGENT-RULES.md`, even with `replaces: default`. If a Custom line contradicts a rule there, that rule wins. These six are the ones a Custom file most often runs into:
1. One step per agent, in a fresh context.
2. Checks (Spec check, Review, Pre-push review) never fix.
3. A reviewer never reviews code it wrote.
4. Agents push only to `allowed_remote`.
5. File and folder names (SPEC section 4).
6. The verdict line: `Verdict: clean` or `Verdict: fix round needed: F…`, the last line of every check report.

To change anything else in the workflow itself (steps, roles, stop points), propose a change to Relay; don't edit the spec in your project.
