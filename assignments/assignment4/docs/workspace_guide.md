# Assignment 4 workspace guide

## Branch and scope
The local `assignment4` branch starts from `assignment3` merge commit `b1817d8`; A4 starter code was imported from course main `1cd6d42`. A3 implementation and documentation remain inherited and unchanged. This setup does not reset or distill A3, publish a branch, or implement A4 algorithms.

## Files
| Location | Origin and purpose |
|---|---|
| `README.md`, `requirements.txt`, `notebooks/`, `src/`, `tests/` | Course A4 starter; unchanged during setup. README contains installation/running instructions. |
| `AGENTS.md`, `CLAUDE.md` | A4 assistant rules and loader; emphasis on design, diagrams and pseudocode. |
| `.gitignore` | Local A4 rules for docs PDFs and future report/build previews. |
| `docs/2026_assignment_4.pdf` | User-supplied authoritative handout, copied unchanged from Downloads. |
| `docs/course_reference.md` | A4 source map, task facts, implementation conventions and unresolved differences. |
| `docs/report_guidelines.md` | Design, workflow/pseudocode and validation expectations, with source boundaries. |
| `docs/diagram_references/` | Three user-supplied photos and an explanation of their distinct views. |
| `docs/progress_log.md` | Fresh A4 work log, not the old A3 log. |
| `docs/workspace_guide.md` | This onboarding guide. |

No A4 report source has been created yet. Do not mistake A3's report or its saved results for A4 work. If a report template is requested, retain the useful layout while clearing historical content/signatures and rewriting the title and sources for A4.

## Workflow
Read the six-page handout and the relevant starter conventions -> establish frames/units and derive Jacobians/wrench/constraint relations -> design the two control phases, gains and failure handling -> describe the design with diagrams and reproducible pseudocode -> implement student TODOs -> independently test functions and full trajectories -> write measured results and honest limitations.

Introduce definitions only when needed. Use the supplied outer loops as the integration boundary and show where student functions are called. Keep diagrams, pseudocode and code in agreement, distinguishing proposed and implemented behavior. Record substantive AI help concisely when used; do not produce a mechanical transcript of routine Git operations.

Read `diagram_references/README.md` before borrowing a figure structure. Three separate figures are not mandatory: the requirement is readable coverage of workflow/data flow, function calls and module dependencies. A4 design means control/constraint/gain decisions; it is not A3 marker geometry with labels replaced.

## Git
Review from the repository root:
```bash
git diff --name-status assignment3...HEAD
git status --short
```
Uncommitted setup files appear only in the second command. Commit/push when requested; follow the work-commit plus separate hash-fill log commit convention. Other assignment directories are outside the default edit scope.
