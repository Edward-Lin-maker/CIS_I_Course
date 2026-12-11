# A4 report and design guidance

## Source boundaries
The A4 handout (`2026_assignment_4.pdf`, November 21, 2026) gives the task, control-loop sketches, output requirements and AI/formulation expectations. The course README and supplied modules document implementation conventions and grading checks. The user's additional emphasis is design rationale, workflow diagrams and pseudocode; the three photographs illustrate useful presentation styles. Do not claim the handout prescribes their exact layout or three separate diagrams.

Historical implementation/validation lessons are summarized in `course_reference.md` Section 7. Consult full A3 files only for a specific unresolved detail; historical thresholds, APIs and results are not A4 instructions.

## Design first, with explicit reasons
- Approach: explain the straight tip path, fixed-axis orientation path, common motion fraction, start/end rest, and how joint travel/velocity/acceleration constrain timing. Define the period's target and the units used by the optimizer.
- Cooperative control: explain how wrist wrench is resolved, how the force produces desired tip displacement, and how the position-dependent kappa functions are selected and combined. Explain centering and orientation preferences and their interaction with hard constraints.
- Virtual fixtures: identify each structure's distance/gradient frame, active range, clearance convention, safe-speed behavior and stopping behavior. Distinguish hard constraints from objectives and biases.
- Discuss scaling/weights, numerical margins and fallback choices only when introduced, with rationale and validation. Preserve unspecified values as such rather than treating arbitrary values as given requirements.

## Workflow and pseudocode - emphasized by the user
- Provide an end-to-end two-phase workflow with setup, provided interfaces, state readings, optimization, command output, logging, stop/failure decisions and phase handover.
- Show major function calls and module dependencies, with their edge meanings distinct. Use actual code names, label important data, and distinguish provided and student components.
- Include pseudocode for the nontrivial student algorithms as well as an explanation of how they fit the supplied outer loops. State input/output shapes, units, frames, initialization, iterations, constraints, stopping and failure handling.
- Derivation, diagram, pseudocode and implementation must describe the same method. Proposed designs must be labeled until implemented. Do not introduce unexplained symbols in a diagram to anticipate later derivations.
- Use `diagram_references/README.md` for interpretation of the supplied photos. Prefer readable, purpose-specific views over an overloaded graph.

## Validation and reporting
- Independently check body Jacobians and frame/wrench transformations before using them in the controller. Verify incremental and continuous-time units separately.
- Check approach path and coordinated progress, initial/final rest, joint limits and the cooperative structure distances/speeds. Include the deceleration trace: a final zero command is not proof of an instantaneous stop.
- Explain infeasible/failed solver behavior and finite-step limitations; do not rely on simulator clipping as proof that the requested motion obeyed constraints.
- Preserve the required tool-pose and structure-distance time trace, include units/phase labels, and relate numerical checks and plots to the exact source requirements. Distinguish evaluator tolerances from problem specifications.
- Report actual observed failures and limitations alongside achieved behavior. Do not carry over A3 TRE, ICP, remote-session assumptions or the A3 execution-time requirement.
- Disclose substantive AI assistance and prompts concisely. The handout expressly requires the team's virtual-fixture and gain formulation/rationale; explain and verify AI-assisted functions rather than merely supplying code.

Detailed report organization can be decided when report writing starts. No completed report or experimental result is implied by these guidelines.
