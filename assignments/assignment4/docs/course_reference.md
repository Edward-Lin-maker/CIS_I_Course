# A4 task and source reference

## 1. Authority and reuse
- Task: `2026_assignment_4.pdf`, R. H. Taylor, November 21, 2026, 6 pages.
- Starter: course main `1cd6d42`, A4 README, `src/simulation/constants.py`, supplied loops and tools, notebook and tests.
- Historical lectures/A1/A2 lessons: `../../assignment3/docs/course_reference.md` relative to this docs folder. Use relevant background only; A3 registration requirements do not apply to A4.
- User emphasis: design reasoning, workflow/data-flow diagrams and pseudocode. Example photos are in `diagram_references/`.

## 2. Handout map (requirements, not a derived solution)
| Pages | Content |
|---|---|
| 1-2 | Body incremental wrist motion, constrained weighted optimization each period, state/command sequence and joint limits; output tool-pose and anatomy-distance traces. |
| 3 | Tube/critical structure definitions; autonomous straight-line and fixed-axis approach with common progress, start and finish at rest; introductory wrench conversion. |
| 4 | Cooperative force response, centering/orientation preferences, no penetration and safe-speed constraints, type-D stopping distance <= 0.2 mm; ignore torque in the desired compliance law, though optimization may tilt the tool. |
| 5 | dt = 0.020 s; tool offset [I, -150 z] mm; tube radius 10 mm; initial/target poses; force limit 5 N; nominal robot and joint limits; derive/check the Jacobian. |
| 6 | Explain virtual fixtures and kappa formulation/rationale; identify AI prompts including expected inputs and outputs. |

The free-space text targets about 25 mm/s. Preserve incremental motion versus speed units when deriving kappa; do not silently equate Delta p with velocity. The type-D criterion must be evaluated after stopping as well as when initiating a stop.

## 3. Actual starter interfaces
- Student modules: `jacobian`, `wrench`, `virtual_fixtures`, `approach`, `gains`, `cooperative`; function names/signatures and expected values are in their docstrings and the README.
- Provided outer loops: `approach.move_tool_to` and `cooperative.cooperative_control_mode`. Each computes `dq` through student functions and sends `dq / dt` to the robot. Their stopping logic uses `robot.halt`, not a fictional immediate zero-velocity state.
- `src/tools/solver.py` supplies constrained least squares; no need to invent a replacement solver before formulating the actual problem.
- `src/tools/logger.py` supplies `TrajectoryLog` with t, q, qdot, R, p, structure distances, phase and rc. Evaluation uses recorded motion, not only requested commands.
- Robot kinematics imports A2's nominal `robot.py`; shared frame types are from root data_types. The A2 calibrated model is not imported.
- `constants.py` supplies geometry, motion limits, poses, force parameters and eight structure specifications. These are code-sourced when not present in this supplied PDF.

## 4. Source differences and unresolved points
These are source observations, not user-approved corrections to the PDF.
| Topic | Supplied PDF | Starter source/handling |
|---|---|---|
| Wrench transform | Printed block matrix on p. 3 | README flags a typo; derive from force/moment frame relations and verify rather than copy it. |
| Cooperative command | p. 4 pseudocode prints Delta q times Delta t | Provided loop sends dq / dt; SendCommand is documented as a velocity input. Derive units explicitly when discussing this difference. |
| Initial Euler rotation | p. 5 gives Rot(rx, ry, rz) without a composition convention | README/constants use Rz(rz) Ry(ry) Rx(rx). |
| Detailed anatomy/d_range | Detailed structure list and d_range values are not specified in these six pages | constants.py supplies the list and d_range = 10 mm; do not attribute these to the supplied PDF. |
| Donut and hand-force definitions | Detailed formulas are not specified in the supplied six-page PDF | README describes corrections relative to additional handout material; label these as starter conventions, not locally verified PDF typos. |
| Tip/tool shaft | p. 4 omits shaft-anatomy intersections while preferring shaft alignment inside tube | Verify the starter's tip-distance model; do not claim full shaft collision avoidance. Tool shaft radius is named but its numerical value is not specified in the supplied PDF. |
| Joint 2 at start | Given poses/limits on p. 5 | README/constants note q2 = +300 mm, exactly at its upper limit; include this boundary in design/validation. |
| Nominal equation indices | p. 5 repeats theta_s / n1,n2,n3 wording | Actual robot uses the documented Cartesian-plus-wrist chain; flag index discrepancies before proposing corrections. |

## 5. Notation (living section)
No report notation table has been authored. Begin with the handout's F_RW, F_WT, F_RT, q, J_RW/J_RT, Delta q, zeta = [tau; phi] and anatomical distance quantities. Define the frame and units at first use; add report-to-code mappings when the theory is written.

## 6. Confirmed decisions and current state
The user requests an A4 branch based on current A3, the supplied PDF, additional design/workflow/pseudocode emphasis and use of three prior figures as references. No A4 controller design, numerical tuning or validation claim has been approved or completed during setup.
