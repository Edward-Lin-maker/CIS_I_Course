# A4 task and source reference

## 1. Authority and reuse
- Task: `2026_assignment_4.pdf`, R. H. Taylor, November 21, 2026, 6 pages.
- Starter: course main `1cd6d42`, A4 README, `src/simulation/constants.py`, supplied loops and tools, notebook and tests.
- Read the A3 distillation in Section 7 here first. Only if it is insufficient for the current question, consult the exact A3 source named there. Historical lectures/A1/A2 summaries remain in `../../assignment3/docs/course_reference.md`; do not load that whole file automatically or treat its A3 task section as A4 requirements.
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

## 7. A3 distilled implementation and validation lessons (historical reference)

### 7.1 Provenance and limits
Evidence: A3 implementation commit `c73f3f6`, inherited unchanged through branch point `b1817d8`; `src/student/`, `tests/test_student.py`, saved notebook outputs and `validation/results/` under `assignments/assignment3/`. These were inspected, not rerun, for this distillation.

The saved A3 notebook contains a 22-test pass output; the test source defines 22 test functions. Saved offline summaries cover seven configurations with 50 runs each; saved remote summaries cover practice seeds 1-5. These are historical records, not newly verified results or A4 performance evidence. The nine A3 report sections in this checkout still contain only headings/wrappers. The user-supplied figure photographs are separate presentation references, not proof of a completed report in this repository.

### 7.2 Pipeline and component boundaries
Evidence: A3 `src/student/workflow.py`, especially `run_registration`, `register_samples`, `read_tip` and `build_report`.
- The real sequence is plan -> collect -> coarse/multi-start registration -> optional single refill round -> refit -> uncertainty -> report. Each stage has an identifiable data object, input/output and owner.
- `register_samples` attempts a coarse start, falls back to the supplied guess when coarse registration is unavailable, then selects between ICP candidates by a trimmed residual. `refill_plan` uses rejected/skipped samples to select another acquisition round. These branches must appear in a faithful workflow; a simple linear sequence omits real behavior.
- `run_remote.py` queries true TRE/outliers only after `run_registration` returns. Estimation and validation are separate stages, not one function with privileged information.
- **Transfer to A4:** describe the actual approach/cooperative entry points, per-step functions, solver, robot update and logging boundaries. Show the branches and data that the implementation really uses. Do not transfer the A3 plan, refill, multi-start ICP or server architecture as A4 tasks.

### 7.3 Frames, residuals and update rules
Evidence: A3 `workflow.tip_in_reference`, `geometry.py`, `icp.point_to_plane_jacobian` and `icp.icp`; tests for shared tracker motion and rotation-vector round trips.
- A3 converts the pointer tip with `F_ref^-1 F_ptr p_tip`; both observed frames have the same tracker destination. Its shared rigid-frame cancellation is tied to that exact composition, not a generic claim that all measurement noise cancels.
- A3 ICP uses a left pose update and recomputes correspondences/inliers; its point-to-plane step and final result are different stages. Its stopping condition checks both step size and inlier-set stability. Small steps alone do not prove globally correct registration.
- **Transfer to A4:** state each input/output frame, perturbation side, vector order, unit and update rule before a matrix formula. A4 uses a right/body incremental Jacobian; do not copy A3's left/CT Jacobian. Map a derived residual and constraints to actual solver arrays, then show how the resulting increment becomes a command.

### 7.4 Independent tests and efficient geometry
Evidence: A3 `tests/test_student.py`, `closest_point.py` and `icp.py`.
- Closest-point search is tested against a brute-force answer; transform recovery uses known transforms; translation-only predicted TRE has a closed-form check. Those offer evidence beyond simply composing two calls to the same model.
- Edge cases include obtuse/degenerate triangles, collinear registration inputs, planar reflection handling, invisible observations, patch-plan edge cases and injected outliers. End-to-end tests complement these component cases.
- The mesh implementation uses vectorized triangle work and a spatial index to prune candidates while checking exact candidate distances. Speed comes from avoiding unnecessary work, not redefining the required answer.
- **Transfer to A4:** independently check Jacobians by appropriate frame-consistent perturbations, wrench transformations with simple force/moment examples, and motion bounds against known joint states. Test zero-motion and boundary/failed-solver cases separately from full trajectories. No A3 triangle/ICP implementation needs to be imported into A4 for these lessons.

### 7.5 Local uncertainty is not a performance guarantee
Evidence: A3 `uncertainty.registration_covariance`, `predicted_tre`, and saved `validation/results/summary.json`.
- The covariance is residual-scaled local least squares using an inverse information matrix; it is conditional on the local model, retained samples and sufficient geometric rank. A sample-count guard alone does not prove matrix invertibility or calibrated uncertainty.
- Saved offline summaries include both empirical target error and predicted error, and separately record convergence and a covariance consistency statistic. A fit residual, a prediction and a truth-based error answer different questions.
- `predicted_tre['max']` is the mean of per-draw vertex maxima, not a deterministic worst-case bound. Preserve the statistic's definition when labeling a table or plot.
- **Transfer to A4:** a small objective, solver success flag, linearized SDF constraint or nominal simulation model does not itself certify the executed trajectory. Evaluate actual distances, speeds, limits and the stopping/deceleration trace; label predictions, checks and guarantees accurately.

### 7.6 Experiments, repeats and provenance
Evidence: A3 `validation/experiments.py`, `run_remote.py`, `workflow.read_tip`, and saved summaries/raw runs.
- Offline experiments vary noise, outlier rate, acquisition count, read count and refill policy with seeds and per-run records. Controlled contrasts explain the role of a design choice better than one successful final run.
- `read_tip` averages repeated reads of one placement, not independent re-placement trials. State what is held fixed and what changes; additional reads cannot be assumed to remove all errors.
- Saved default offline results have mean wall time about 0.15 s, whereas saved remote runs have about 40-45 s. Different backends and timing scopes make these different experiments; they must not be presented as the same runtime measurement. Neither is an A4 timing prediction.
- One saved remote seed flags 7 of 8 true outliers despite a low TRE. Record missed/false decisions and the evaluated error statistic separately rather than calling all aspects perfect from a final accuracy number.
- **Transfer to A4:** preserve per-step trajectories and configuration details; vary meaningful control/design factors when justified; distinguish simulated trajectory duration from computation time. Explain what an experiment isolates and retain failures as well as successes.

### 7.7 Diagram and pseudocode lessons
Evidence: the real A3 call/data boundaries above and the user-provided photos in `diagram_references/`; the photos are not verified A3 LaTeX content.
- A workflow explains order, iteration, decisions and named intermediate data. A call graph explains which real function calls which; a dependency graph explains module relationships. State the meaning of arrows and the provided/student distinction.
- Pseudocode explains the algorithm within a stage: inputs, initialization, computations, updates, stopping and failure branches. A diagram or a list of function names does not replace it.
- **Transfer to A4:** use these complementary views to explain controller design and execution. Introduce symbols before their diagram labels, and keep all views synchronized with code. User emphasis on these views is not a claim that the PDF requires the photographed layout.

### 7.8 On-demand source lookup
All paths below are relative to the repository root; inspect only the item needed after this summary proves insufficient.
| Question | A3 source to consult |
|---|---|
| Workflow boundaries or input/output grouping | `assignments/assignment3/src/student/workflow.py` |
| Historical frame or rotation implementation | `assignments/assignment3/src/student/geometry.py`; verify A4 conventions independently |
| Least-squares/update/stopping example | `assignments/assignment3/src/student/icp.py` |
| Independent test patterns | Relevant test in `assignments/assignment3/tests/test_student.py` |
| Conditional covariance/statistic definitions | `assignments/assignment3/src/student/uncertainty.py` |
| Experiment construction, scope or saved evidence | `assignments/assignment3/validation/experiments.py`, `run_remote.py`, or the exact saved summary |
| Prior lecture or A1/A2 background | Relevant section of `assignments/assignment3/docs/course_reference.md` |

No A3 file needs to be loaded automatically for ordinary A4 work. A3 requirements such as TRE targets, patch counts, ICP tolerances, marker layouts and server APIs remain historical and are not A4 requirements, algorithms or numerical settings.
