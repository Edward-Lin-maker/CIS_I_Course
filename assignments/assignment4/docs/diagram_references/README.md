# Diagram references supplied by the user

These are photographs of prior assignment figures supplied on 2026-12-10. They are visual references, not an A4 solution, official A4 rubric, or source of A4 mathematical claims. Some text is too small to read reliably; do not reconstruct unseen details or grades.

| File | View illustrated | Transferable lesson |
|---|---|---|
| `01_workflow_data_flow.jpg` | Ordered registration workflow, with a side box for simulator interaction and labeled intermediate data | Show major stages, their outputs, external/provided interactions and where repeated processing occurs. |
| `02_function_calls.jpg` | Notebook entry, real function/module names, calls and data passed between major functions | Connect entry points to implementable functions; distinguish student functions from provided/library calls and identify validation-only operations. |
| `03_module_dependencies.jpg` | Module-level dependency graph with supporting data/types | Show which module depends on which, with edge meaning stated explicitly; this does not replace a temporal workflow. |

## Applying the examples to A4
- Design the A4 diagram from the actual two phases, not by replacing A3 labels mechanically. Use actual names from `approach.py`, `cooperative.py`, `jacobian.py`, `wrench.py`, `gains.py`, `virtual_fixtures.py` and the provided robot/solver/logger/evaluation interfaces only where relevant.
- Mark provided and student-owned components distinctly. Label arrows with meaningful values and their frames/units where ambiguity matters: state, body Jacobian, force, desired motion, constraints, joint increment, velocity command and trajectory record.
- Show repeated control steps, stop criteria, solver failure handling and phase transition. Distinguish per-step simulated time advancement from offline planning or final evaluation.
- Explain symbols before use, keep readable text at final report size, use a legend, and avoid crossing arrows or a crowded single diagram.
- Pair each nontrivial process with pseudocode defining its inputs/outputs, update rules and branches. A call graph alone is not a reproducible algorithm description.
- Do not reproduce these photographs as evidence of our A4 implementation. Redraw implementation-specific figures after the design is established, cite the reference source honestly if directly adapting its visual structure, and keep code and figures synchronized.

The desired coverage is workflow/data flow, major function calls and module dependencies. Separate panels or a combined figure can be used if all meanings remain clear; three separate figures are not a handout requirement.
