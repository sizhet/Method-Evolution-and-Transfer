# CASE-002 — Robot Recovery and Action Closure

**MET — Method Evolution and Transfer | Research Relay Piece v0.1.0**  
**Document type:** Proposed research case and experimental protocol  
**Status:** Design proposal; no experiments reported  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Related:** MET-001–008; SPEC-001–006; CASE-001; CDE; OCSRE; SCI-CON; AQSI

## Abstract

This case investigates how a robot can acquire, segment, validate, preserve, and transfer recovery methods, using the transition from a fallen posture to stable standing as a tractable study of **Method Evolution and Transfer (MET)**. Two complementary starting strategies are contrasted: (A) human-programmed or demonstrated motions refined through iteration, and (B) exploratory action learning that records failures, conditional dead ends, recoverability, and emerging skills. The central proposal is not that failure logging alone teaches a robot to stand, nor that explicit method units replace parameterized controllers. Instead, the case tests whether **Method Transfer Units (MTUs)**, **Method Transfer Residuals (MTRs)**, execution/state/learning slices, and a verifiable learning ledger can improve reuse and transfer beyond strong control and reinforcement-learning baselines. We distinguish controlled-invariant safe sets from finite-horizon recoverability regions; introduce evidence-scoped No Branch records and reactivation; and specify simulation-first experiments, metrics, controls, and falsification criteria. All outcomes are hypotheses until independently tested.

---

![Fig-008 — Negative Knowledge and Reactivation](../figures/Fig-008-Negative-Knowledge-and-Reactivation.png)

*Figure 008. Scoped negative knowledge and evidence-controlled reactivation of previously closed branches.*

---

## 1. Research Question and Scope

**Primary question:** Can explicit, evidence-backed recovery methods improve adaptation to unseen initial poses, perturbations, morphologies, or constraints, after accounting for training, retrieval, validation, and execution cost?

**Secondary questions:**

1. What constitutes a reusable recovery method rather than a memorized trajectory?
2. Which segmentation boundaries correspond to transferable state and constraint transitions?
3. When is a failed attempt a conditional No Branch, and when is it a useful intermediate state?
4. Can an MTU library transfer knowledge across tasks without causing unacceptable negative transfer?
5. Does the method library improve *future learning efficiency*, not merely solve more familiar tasks?

**Out of scope for v0.1.0:** claims of consciousness, human-equivalent motor learning, universal robot control, open-ended autonomous RSI, or hardware-tested success.

## 2. Motivation: Two Complementary Learning Origins

### 2.1 Success-origin strategy

A designer specifies a standing-up sequence, provides demonstrations, or trains an imitation policy. The robot refines timing, balance, contact handling, and robustness. This approach begins with an effective prior and often makes early progress easier, but may overfit to demonstration conditions.

### 2.2 Failure-origin strategy

The robot explores candidate actions in simulation, receives observations and reward/cost signals, and accumulates knowledge about unsuccessful transitions. Some failures reveal unsafe actions, some reveal recoverable intermediate states, and some reveal gaps in the current controller. Exploration without an action model, state estimator, safety envelope, feedback, or optimization mechanism is insufficient.

### 2.3 Their convergence

Once exploration yields a verified recovery segment, that segment becomes a reusable success-origin MTU. Conversely, demonstrated motions provide seeds for targeted exploration. The learning loop can alternate:

`demonstrate/explore → segment → diagnose residual → adapt → validate → preserve → transfer → explore again`.

## 3. Formal Problem Setting

Let the robot have state `s_t ∈ S`, action `a_t ∈ A`, dynamics `s_{t+1} = f(s_t, a_t, ξ_t)`, disturbance `ξ_t`, and a context `c` containing robot morphology, terrain, payload, contact/friction estimates, actuator limits, and sensor configuration. The goal set `G(c)` comprises states meeting a **stable-standing** criterion over a specified dwell period. A recovery policy `π(a | s,c)` may be model-based, hand-coded, learned, or hybrid.

An episode starts in a sampled fallen or unstable state and ends on verified recovery, timeout, or a defined safety stop. A method candidate is a conditional transformation from an admissible entry-state region toward an exit-state region, accompanied by constraints and evidence.

We do **not** assume deterministic dynamics, fully observed states, guaranteed contact models, or globally optimal policies.

## 4. Action Closure: Two Different Concepts

### 4.1 Safe controlled-invariant closure

A set `K_safe(c)` is controlled invariant if, for every state in the set, at least one admissible control keeps the successor within the set under the modeled disturbances:

`∀s ∈ K_safe, ∃a ∈ A_adm(s,c), ∀ξ ∈ Ξ(c): f(s,a,ξ) ∈ K_safe`.

This is a demanding safety property. Finite empirical rollouts do not establish it globally.

### 4.2 Recoverability closure

A recoverability region `K_rec(c;H,p)` contains states from which some admissible policy can reach the goal within horizon `H` with probability at least `p`, under an explicitly defined disturbance distribution and safety conditions:

`K_rec(c;H,p) = {s : ∃π, Pr_π(τ_G ≤ H and constraints satisfied | s,c) ≥ p}`.

This is a *reachability* notion, not necessarily an invariant set. A fallen state may be in `K_rec` and therefore should not automatically be labeled a dead end.

### 4.3 Practical closure approximation

In early experiments, estimate reachable and recoverable regions through sampled rollouts and calibrated confidence intervals. Record the coverage of tested contexts; do not extrapolate from sparse samples to all states.

## 5. No Branch Is Conditional, Not a Synonym for Falling

A No Branch record must include the triggering state/context, action or policy, failure mechanism, evidence, and a scope qualifier. Distinguish:

- **Observed failure:** one or more unsuccessful attempts; not proof of impossibility.
- **Safety exclusion:** action disallowed under a specified safety contract.
- **Proven infeasibility:** a formally established impossibility under stated assumptions.
- **Search pruning:** a budgeted heuristic decision, reversible if the budget or model changes.
- **Unknown:** evidence is insufficient.

Example: “From side-lying posture under low friction, this push-off policy exceeded torque limits in 19/20 simulation trials” is useful evidence; “side-lying recovery is impossible” is unjustified.

**Reactivation:** when friction, actuator capability, controller, sensing, or goal constraints change, prior No Branch entries become candidates for re-evaluation. Preserve the original record and append a new version rather than silently rewriting history.

## 6. Three Orthogonal Slicing Axes

### 6.1 Execution slicing

Break a recovery episode into executable phases, such as `roll/rotate → establish contacts → shift support → raise center of mass → stabilize`. These are illustrative, not a universal sequence. Entry/exit guards must be grounded in sensor estimates and contact conditions.

### 6.2 State–constraint slicing

Place boundaries at meaningful changes in contact mode, support geometry, joint limits, center-of-mass controllability, friction margin, or recoverability. A motion can cross several constraint boundaries even when its visual appearance changes little.

### 6.3 Learning-history slicing

Record changes in the *method*, not just in the robot's pose: a failed arm push-off leads to a revised contact sequence; a revised sequence improves knee support but exposes a torque residual; a further revision becomes validated. The learning slice is a transition `M_t → M_(t+1)` with cause, evidence, and residual delta.

### 6.4 Why the distinction matters

A video frame is an observation, not necessarily a method boundary. An MTU boundary should support an operational contract and measurable transfer. Over-segmentation can increase switching cost and failure probability; under-segmentation can hide reusable subskills.

## 7. Multi-Scale MTU Design

| Level | Example | Interface and evidence |
|---|---|---|
| L0 Parameterized control | joint torque or learned policy | model/policy ID, limits, calibration |
| L1 Control skill | contact establishment | admissible contact state, termination guard |
| L2 Recovery submethod | side-lying to supported kneel | preconditions, subskills, invariant checks |
| L3 Task method | fallen-to-standing recovery | goal, strategy graph, success evidence |
| L4 Transfer rule | adapt contact strategy to low friction | context mapping, residuals, validation scope |

An MTU may contain or reference a neural policy; explicit method learning and parameter learning are complementary. A minimal conceptual MTU:

`MTU = (identity, goal, context, entry, policy/transform, exit, invariants, relations, residuals, evidence, provenance, version)`.

## 8. Example MTU: Supported-Kneel to Standing

```yaml
schema: met.mtu.research-example.v0.1
method_id: MTU-ROBOT-RECOVERY-003
version: 0.1.0
status: proposed
method_type: parameterized_policy_wrapper
goal: stable_standing
context:
  robot_class: simulated_humanoid
  terrain: level_rigid_floor
entry_conditions:
  - supported_kneeling_contact_established
  - joint_and_actuator_limits_satisfied
transformation:
  policy_ref: policy://example/kneel-to-stand/v1
  controller_type: closed_loop
exit_conditions:
  - standing_posture_within_tolerance
  - balance_maintained_for_required_dwell_time
invariants:
  - actuator_and_joint_safety_limits
  - permitted_contact_modes
relations:
  - type: follows
    target: MTU-ROBOT-RECOVERY-002
residuals:
  applicability: low_friction_untested
  transformation: payload_shift_untested
  validation: unseen_pose_generalization_pending
evidence:
  status: unverified
  trials: 0
provenance:
  origin: illustrative_research_design
```

The policy reference is a placeholder; no executable policy or result is claimed. A future machine-readable schema must resolve field definitions and reference integrity under SPEC-001.

## 9. Method Transfer Residuals in Recovery

**Applicability residual:** Does a method trained on a level floor apply to a slope, different robot, altered payload, or reduced friction?

**Transformation residual:** Which contacts, timings, controller parameters, submethod ordering, or state mappings must change?

**Validation residual:** What evidence is missing for new contexts, perturbations, safety margins, or repeatability?

A directional residual may express the gap between the current posture and a desirable *support configuration*, but the method must permit non-monotonic trajectories: a robot may first lower or rotate its body before it can rise.

Residuals should be typed, linked to source/target MTUs, assigned uncertainty and scope, and updated only with evidence.

## 10. Structural Localization and Method Relations

**UTN:** normalize names and roles across sensor features, contacts, joints, goals, and controller interfaces; semantic alignment is not physical equivalence.

**Method Relation Graph (MRG):** connect MTUs through `precedes`, `requires`, `composes`, `substitutes`, `refines`, `transfers_to`, and `fails_under` relations with scoped evidence.

**Calling Graph:** expose which recovery methods invoke which subskills and control policies, enabling impact analysis when a subskill changes.

**Differential Trees:** localize which state constraints, contacts, method parameters, and validation obligations differ between source and target contexts.

**Scoring:** rank candidates by estimated feasibility, robustness, transfer residual, execution cost, and evidence quality. Ranking is a proposal, not validation.

## 11. CDE and Directional Method Transfer

A CDE-inspired search can maintain a state-container including current robot state estimate, active constraints, candidate MTU graph, residual ledger, and action history. At each step it may propose method changes, score expected progress, execute in simulation, and retain or reject candidates. Avoid reusing path-specific deltas without checking state and context compatibility; bound search and loops.

Directional Method Transfer (DMT) uses successful structural patterns—stable contacts, recoverable support configurations, controlled center-of-mass movement—as **directional evidence**. They are not mandatory waypoints. A short-term move away from upright standing can improve long-term recoverability.

## 12. Learning Ledger and Evidence Lifecycle

For each attempt record:

- immutable episode ID, timestamp, environment version, robot model and random seed;
- source MTU(s), candidate adaptation, policy/model version, and parameter configuration;
- initial state, observations, contact transitions, actions, constraint checks;
- failure/success outcome, safety stops, time and energy costs;
- MTR changes, No Branch classification, confidence and uncertainty;
- independent validator ID and reproducibility artifacts;
- disposition: rejected, provisional, validated-for-scope, or pending.

Never upgrade a candidate to “validated” solely because an LLM explains why it should work.

## 13. Minimal Experiment: Recovery Method Reuse

### 13.1 Environment

Use a reproducible physics simulator with a documented robot model, contact solver, control frequency, torque and joint limits, and observation noise. Define initial poses spanning supine, prone, side-lying, seated, and partial kneeling configurations. Partition conditions into development, validation, and held-out test distributions.

### 13.2 Candidate methods

Begin with one or more existing or learned recovery policies. Extract two to five conditional submethods and their entry/exit guards. Do not attempt to solve all locomotion or control problems inside MET.

### 13.3 Experimental groups

1. **B0 — domain baseline:** a competent conventional or learned recovery policy without MET memory.
2. **B1 — policy fine-tuning:** same policy with additional target-context training budget.
3. **B2 — hierarchical skills/options:** reusable subpolicies with conventional selection and termination.
4. **B3 — retrieval/memory baseline:** stores prior trajectories or skill descriptions without MET-specific residual governance.
5. **M1 — MET-MTU:** explicit MTU registry and conditional retrieval.
6. **M2 — MET-MTU+MTR:** add residual localization and evidence-scoped adaptation.
7. **M3 — MET-DMT+CDE:** add directional candidate search, if earlier stages justify complexity.

Match training data, compute budget, controller access, and evaluation opportunities where possible; report unmatched advantages explicitly.

### 13.4 Held-out transfer conditions

Test unseen initial postures, friction ranges, mild slopes, payload offsets, sensor noise, and limited morphology changes. Cross-morphology transfer is an advanced condition and may require different action spaces and explicit physical mapping.

## 14. Metrics and Success Criteria

**Primary metrics:** held-out recovery success probability; recovery time; constraint violations; failure severity; training interactions to reach a target success rate; and total cost (training + retrieval + validation + inference).

**Secondary metrics:** energy expenditure, robustness to perturbation, method reuse frequency, MTR resolution rate, negative transfer, calibration of recoverability estimates, and provenance completeness.

**Learning-to-learn metric:** after accumulating experience on a sequence of training tasks, compare adaptation speed and final performance on *new* held-out tasks against strong baselines under matched budgets. An expanded library without improved future-task results is not evidence of persistent method learning.

Report effect sizes and uncertainty intervals across seeds and task splits. Pre-register primary endpoints and stopping rules before testing where practical.

## 15. Validation Protocol

1. Freeze simulator, robot model, data splits, evaluation seeds, and metric definitions.
2. Train or provide source recovery policies using development data only.
3. Extract and version MTUs; retain original trajectories and policy references.
4. Evaluate applicability and transformation residuals on validation tasks.
5. Use independent simulation rollouts to validate candidate changes.
6. Lock method selection and tuning before held-out evaluation.
7. Compare B0–B3 against M1–M3; include ablations for segmentation, residuals, and direction scoring.
8. Audit every reported success, failure, constraint violation, and negative transfer case.
9. Replicate with alternate seeds and, when feasible, alternate simulator settings.
10. Publish explicit leftover assumptions, unsupported contexts, and unresolved safety concerns.

An experiment can support transfer effectiveness without supporting autonomy or method-learning capacity growth; keep claims separate.

## 16. Candidate Conformance Checks

| ID | Requirement | Verification approach |
|---|---|---|
| RC-01 | Every MTU has explicit entry/exit conditions | schema inspection |
| RC-02 | Controller or policy versions are pinned | provenance audit |
| RC-03 | Execution, constraint, and learning slices are distinguishable | trace inspection |
| RC-04 | No Branch records include context and evidence | ledger audit |
| RC-05 | Observed failure is not treated as proof of impossibility | classification test |
| RC-06 | Reactivation preserves earlier records | version test |
| RC-07 | Safety and recoverability claims are distinguished | specification review |
| RC-08 | Method changes record linked residuals | trace audit |
| RC-09 | Candidate scores are not marked as validation | state-transition test |
| RC-10 | Independent validator records are retained | evidence audit |
| RC-11 | Held-out task leakage is checked | dataset audit |
| RC-12 | Strong hierarchical and memory baselines are included | protocol review |
| RC-13 | Costs and negative transfer are reported | metric audit |
| RC-14 | Scope-specific evidence accompanies relay packages | package inspection |
| RC-15 | Termination and recovery timeout are bounded | runtime test |
| RC-16 | Unresolved assumptions appear as explicit leftovers | publication review |

These are **proposed** checks; this document does not claim implementation or conformance certification.

## 17. Testable Hypotheses

- **H1:** MTU-based recovery decomposition improves reuse on held-out initial postures versus a matched flat-policy baseline.
- **H2:** State–constraint-aware segmentation transfers better than uniform temporal segmentation.
- **H3:** Explicit applicability residuals reduce negative transfer under changed friction and payload.
- **H4:** Evidence-scoped No Branch records outperform permanent failure bans when conditions change.
- **H5:** Recovery-aware method retrieval improves sample efficiency relative to unstructured trajectory retrieval.
- **H6:** DMT improves fixed-budget recovery search on novel poses without increasing safety violations.
- **H7:** Adaptive segmentation improves cost-adjusted transfer versus fixed manually selected boundaries.
- **H8:** A persistent method ledger improves adaptation to later unseen tasks after controlling for additional training exposure.

Each hypothesis requires a preregistered endpoint, matched comparator, multiple seeds, and a failure criterion. A null or negative result is a valid Relay outcome.

## 18. Failure Modes and Critical Counterarguments

**Repackaged hierarchy:** Existing hierarchical reinforcement learning and options already support reusable skills and termination conditions. MET must show incremental benefit from explicit residual, evidence, and relay governance, not merely rediscover hierarchical control.

**Simulation-to-real gap:** Contact physics and safety constraints may invalidate simulated recovery. No hardware safety guarantee follows from simulation evidence.

**Unstable boundaries:** Learned segmentation may shift with noise and impair composability. Use hysteresis, guard confidence, and switch-cost penalties.

**False No Branch:** Premature pruning may eliminate recoverable paths. Store uncertainty and revisit when models change.

**Reward misalignment:** A fast stand-up policy may violate safety, strain joints, or damage hardware. Evaluate constraints separately from task reward.

**Metric gaming and leakage:** Repeated tuning on held-out poses can create illusory generalization. Freeze splits and audit provenance.

**Library bloat:** MTU retrieval and validation may cost more than direct policy adaptation. Include total-cost comparisons and pruning studies.

**Causal ambiguity:** More training or better controllers—not method representation—may explain gains. Use ablations and matched baselines.

## 19. Minimal Relay Package

A reusable robot recovery relay artifact should include:

```text
robot-recovery-relay/
  README.md
  environment-and-morphology.yaml
  method-registry.yaml
  method-relations.yaml
  residual-ledger.jsonl
  episodes-manifest.csv
  policy-references.md
  evaluation-protocol.md
  results-and-uncertainty.md
  negative-transfer.md
  explicit-leftovers.md
  licenses-and-provenance.md
```

Do not distribute inaccessible or proprietary policy weights as though they were part of a reproducible artifact. Document simulator versions, dependencies, licenses, and the exact validation scope.

## 20. Staged Implementation Roadmap

**Stage A — Safe baseline:** reproduce a reliable simulation recovery policy and establish held-out evaluation.

**Stage B — MTU extraction:** encode entry/exit guards and execution/state–constraint slices for two or three subskills.

**Stage C — Residual and ledger:** track failures, conditional No Branch records, reactivation, and method adaptations.

**Stage D — Transfer:** test held-out poses and friction/payload variations against strong baselines.

**Stage E — Direction and autonomy (optional):** introduce DMT, CDE and adaptive segmentation only if earlier evidence indicates a measurable opportunity.

Stop or revise a stage if cost-adjusted benefits do not appear; do not equate additional architecture with progress.

## 21. Open Questions

1. Which method boundaries are causally useful rather than merely visually intuitive?
2. Can recoverability regions be estimated accurately from sparse rollouts?
3. How should the system represent contact-mode uncertainty and delayed observations?
4. When does a subskill remain the “same” method after controller retraining?
5. What constitutes legitimate cross-morphology method equivalence?
6. Can negative knowledge be transferred without overgeneralizing failure?
7. Does a successful relay improve learning-to-learn rather than simply supplying more data?
8. Which MET features remain valuable after comparison with strong options, planning, and skill-library methods?

## 22. Explicit Leftovers

- No executable robot policy, simulator configuration, or empirical dataset is supplied in this research case.
- No physical robot safety validation or real-world performance is claimed.
- MTU and MTR examples are conceptual and require alignment with finalized SPEC schemas.
- Recoverability estimates require explicit stochastic assumptions and uncertainty calibration.
- Cross-robot method transfer requires morphology and action-space mapping not specified here.
- The distinct incremental contribution of MET relative to established hierarchical control is an open empirical question.
- Autonomous method evolution, consciousness, and general intelligence claims are outside the validated scope.

## 23. Relationship to the MET Research Program

- **MET-002 / SPEC-001:** method slicing and MTU representation.
- **MET-003 / SPEC-002:** applicability, transformation, validation residuals; conditional No Branch and reactivation.
- **MET-004 / SPEC-003:** UTN, MRG, Calling Graph, differential localization.
- **MET-005:** LLM as a candidate proposer or analyst, not an independent physical validator.
- **MET-006:** compositional, exploratory, and autonomous method-learning levels.
- **MET-007 / SPEC-004:** directional targets and non-monotonic search.
- **MET-008 / SPEC-005:** method-learning loop, ledger, and relay.
- **SPEC-006:** conformance profiles, strong baselines, evidence thresholds, and cost accounting.

## 24. Related Work and Research Context

The proposed case should be compared against established work in hierarchical reinforcement learning, options, skill discovery, imitation learning, model-based control, reachability and viability theory, and sim-to-real robotics. Representative foundations include:

1. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning*. Artificial Intelligence, 112(1–2), 181–211.
2. Barto, A. G., & Mahadevan, S. (2003). *Recent advances in hierarchical reinforcement learning*. Discrete Event Dynamic Systems, 13, 341–379.
3. Kober, J., Bagnell, J. A., & Peters, J. (2013). *Reinforcement learning in robotics: A survey*. International Journal of Robotics Research, 32(11), 1238–1274.
4. García, J., & Fernández, F. (2015). *A comprehensive survey on safe reinforcement learning*. Journal of Machine Learning Research, 16, 1437–1480.
5. Aubin, J.-P. (1991). *Viability Theory*. Birkhäuser.

These references establish background, not empirical validation of MET. Later revisions should add specific contemporary recovery-control benchmarks and reproducible implementations.

## 25. Conclusion

Robot recovery offers a concrete setting in which to distinguish **parameter updates**, **reusable method structure**, and **persistent method-learning gains**. Success-origin demonstrations and failure-origin exploration can both yield MTUs, but only when their applicability, transformation, and validation conditions are made explicit. A fallen state is not automatically a No Branch; safe invariance and finite-horizon recoverability are different properties. The MET hypothesis is that evidence-backed action and learning slices, residual-aware transfer, and auditable relay can improve adaptation to new recovery problems. The proper next step is a controlled simulation experiment against strong hierarchical and memory baselines, not a claim of achieved autonomous method learning.

---

**Research status:** Proposed Relay Piece case; testable and falsifiable, not experimentally verified.  
**Suggested repository path:** `cases/CASE-002-Robot-Recovery-and-Action-Closure.md`  
**License recommendation:** Apache-2.0, consistent with the MET repository license.
