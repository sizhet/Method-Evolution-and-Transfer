# EXT-006 — Autonomous Method Evolution

**MET — Method Evolution and Transfer | Extension 006 | v0.1.0**  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Status:** Research proposal; conceptual interfaces and experimental protocols, not an implemented or validated autonomous system  
**License:** Apache-2.0

> **Central proposition.** A system may progress from reusing validated methods to proposing, revising, and evaluating its *own method-learning procedures*. That progression should be treated as a hierarchy of independently testable capabilities, not as evidence that unrestricted recursive self-improvement has been achieved.

---

![Fig-010 — Three Levels of Method Learning](../figures/Fig-010-Three-Levels-of-Method-Learning.png)

*Figure 010. Three proposed levels of method learning: compositional, exploratory, and autonomous evolution.*

---

## 1. Executive Summary

Autonomous Method Evolution (AME) is the proposed upper research frontier of MET. The earlier MET components define a method as an inspectable, conditional transformation; represent method-transfer residuals; localize transferable structures; use directional evidence to explore alternatives; and validate method learning through independent evaluation and persistent records. AME asks what changes when a bounded agent can also select its learning questions, generate or restructure candidate methods, schedule experiments, interpret counterexamples, and propose changes to its own method-selection and learning policies.

This extension does **not** claim that MET already achieves autonomous method evolution, general intelligence, consciousness, or open-ended self-improvement. It specifies interfaces, boundaries, failure modes, falsifiable hypotheses, and a staged experimental program. The proposed starting point is an auditable, sandboxed **method-evolution controller** whose authority is explicitly limited. Its actions should be compared against strong language-model agents, ordinary search and optimization, program synthesis, automated machine learning, and established continual-learning systems under matched budgets.

The fundamental distinction is:

1. **Task performance:** the system solves a particular problem.
2. **Method transfer:** a method learned or extracted elsewhere improves a new task.
3. **Method learning:** evidence from one or more tasks produces a reusable, validated method update.
4. **Autonomous method evolution:** the system independently initiates and governs some method-learning operations, subject to explicit controls.
5. **Learning-to-learn improvement:** those operations improve the efficiency or reliability of *subsequent* method acquisition on held-out tasks.

Only the last two constitute AME's distinctive research target, and neither follows automatically from the first three.

## 2. Position Within the MET Research Program

AME builds on the following MET artifacts and related SI research interfaces:

| Artifact or interface | Role in AME | Limitation |
|---|---|---|
| MTU — Method Transfer Unit | Represents a candidate or validated method with conditions, transformations, invariants, evidence, and versions | A syntactically valid MTU is not necessarily useful |
| MTR — Method Transfer Residual | Separates applicability, transformation, and validation gaps | A residual score is not a proof of feasibility |
| Method Relation Graph (MRG) | Represents calls, composition, substitution, generalization, and conditional relationships | Graph links need evidence and context |
| UTN / Structural Localization | Locates candidate source methods and target obligations | Similarity is not applicability |
| Directional Method Transfer (DMT) | Uses conditional success patterns to guide search | Attractors may mislead or induce local traps |
| Adaptive Method Segmentation (AMS) | Revises MTU boundaries based on state, constraints, and reuse evidence | Excessive segmentation may increase cost and brittleness |
| Negative Knowledge / Reactivation | Preserves scoped failures and revisits them when assumptions change | A failed attempt is not a universal impossibility proof |
| Method Learning Loop (MLL) | Observe/question → localize → bridge → execute/validate → consolidate/relay | Repeated execution is not necessarily learning |
| Collective Method Relay (CMR) | Exchanges evidence-scoped methods among agents | Recipients must independently validate |
| CDE — Constrained Delta Evolution | Supports bounded structural proposal and state/constraint co-evolution | Search termination and safety need explicit contracts |
| AQSI — Autonomous Questioning | Proposes questions, missing evidence, and experiments | Novel questions alone do not prove useful learning |
| OCSRE / SIF / UIERU | Candidate object, structural, and relay integration interfaces | Compatibility remains to be specified and tested |
| SCI-CON | A separate research program concerning subjectivity, self-modeling, and consciousness | AME neither presupposes nor establishes consciousness |

AME is an **extension** of these interfaces, not an assertion that their integration is already implemented.

## 3. Scope and Non-Goals

### 3.1 In scope

- Autonomous identification of method-related knowledge gaps.
- Bounded generation of candidate MTUs, adaptations, and strategy MTUs.
- Self-directed selection of informative tests under fixed budgets.
- Conditional updates to method relations, boundaries, and applicability rules.
- Evidence-based promotion, rejection, quarantine, rollback, and relay.
- Meta-level evaluation of whether the system improves its *method-learning process*.
- Explicit governance of the controller that initiates these operations.

### 3.2 Out of scope for v0.1.0

- Unrestricted modification of the system's own executable code or permissions.
- Autonomous deployment into production or physical environments.
- Claims of general-purpose self-improvement without independent longitudinal evidence.
- A theory or proof of subjective consciousness.
- Guaranteed convergence to globally optimal methods.
- Treating LLM-generated explanations as faithful internal causal accounts.
- Automatically interpreting benchmark improvements as novel algorithms.

## 4. Operational Definition of Autonomous Method Evolution

Let a task environment at episode `t` be represented by `E_t`, a method registry by `R_t`, a learning ledger by `L_t`, and a bounded controller policy by `C_t`.

A conventional method-using system selects and executes a method from `R_t` to address `E_t`. An AME candidate additionally proposes an experiment and an update:

$$
(q_t, h_t, a_t) = C_t(E_t, R_t, L_t, B_t)
$$

where `q_t` is a learning question, `h_t` a method hypothesis, `a_t` a permitted experiment, and `B_t` an explicit resource and authority budget. A separate evaluation process yields evidence `z_t`. A guarded update operator may then produce:

$$
(R_{t+1}, L_{t+1}) = U(R_t, L_t, h_t, z_t; G_t)
$$

where `G_t` is the validation and governance contract. An update to `C_t` itself is a **higher-risk, separately gated** operation, not a default consequence of task success.

The system qualifies as an *AME research candidate* only if it can demonstrate all of the following under a declared profile:

- It initiates at least some learning questions or experiments without task-by-task human specification.
- Its proposals concern reusable method structure or method-selection rules, not merely individual answers.
- It records preconditions, expected benefits, risks, and independent outcomes.
- It can reject or roll back a proposal when evidence contradicts it.
- It preserves enough information to distinguish genuine improvement from benchmark exposure, search budget, or memory accumulation.

**Important:** these are proposed operational criteria, not a consensus definition of autonomous intelligence.

## 5. The Three Evolution Layers

### Layer A — Method-Instance Evolution

The controller adapts a validated method to a new context: parameters, boundary conditions, decomposition, tool choice, or recovery steps. This is the most accessible layer. It may yield a new MTU version, but it does not necessarily change the method-learning policy.

### Layer B — Method-Structure Evolution

The controller proposes structural operations: `split`, `merge`, `specialize`, `generalize`, `parameterize`, `substitute`, `compose`, or `rebound`. The resulting method must be revalidated under a new interface and context. Evidence of benefit must be measured on tasks beyond the instance that motivated the change.

### Layer C — Method-Learning-Policy Evolution

The controller changes *how it learns methods*: question prioritization, candidate-generation strategy, residual weighting, experiment allocation, retrieval policy, or stopping criteria. This is the central AME hypothesis. Such changes must pass a **meta-validation gate** based on held-out future learning episodes and comparison with a frozen controller.

A system can satisfy Layer A while failing Layers B and C. Results must be reported separately.

## 6. Method-Evolution Control Plane

AME proposes a separation of duties between a **proposal plane** and a **validation/governance plane**.

```text
Task and evidence streams
          |
          v
[Residual / Opportunity Monitor] <-- Method Registry + Learning Ledger
          |
          v
[Autonomous Question Generator] -- candidate hypotheses --> [Proposal Queue]
          |                                              |
          v                                              v
[Localization + Method Relation Graph]       [Budget / Authority Gate]
          |                                              |
          +--------------------+-------------------------+
                               v
                   [Sandboxed Candidate Generator]
                               |
                               v
                     [Independent Test Harness]
                               |
                  +------------+------------+
                  |            |            |
                Reject      Quarantine     Promote
                  |            |            |
                  +------------+------------+
                               v
                     [Append-only Ledger]
                               |
                        [Scoped Relay]
                               |
                     [Recipient Revalidation]
```

The same model may assist several stages, but **self-assessment alone is not independent evidence**. Validation authority should be separated by executable tests, fixed evaluators, protected holdouts, external oracles, or other controls appropriate to the domain.

## 7. Autonomous Question Generation

AQSI-inspired question generation is a candidate source of AME's initiative. A useful learning question must identify a specific uncertainty whose resolution could alter method choice or validity.

Suggested question record:

```yaml
question_id: AQ-0001
source_residual_ids: [MTR-0007]
target_method_ids: [MTU-0012]
question: "Does the cancellation-safe pattern transfer under retry races?"
uncertainty_type: applicability
expected_decision_change: "retain or narrow MTU precondition"
proposed_probe: "fault-injection schedule with delayed acknowledgement"
information_value_estimate: null
risk_class: sandbox_only
budget:
  max_executions: 100
  max_wall_seconds: 300
status: proposed
```

Question selection should consider expected information gain, downstream reuse potential, severity of unresolved risks, cost, and diversity. A question that merely generates additional prose without affecting a decision should not be credited as method-learning progress.

## 8. Method Hypothesis and Candidate Generation

Candidate hypotheses should specify:

1. **Target:** the method or policy to change.
2. **Delta:** the proposed structural or conditional change.
3. **Rationale:** supporting observations and analogy, clearly distinguished from proof.
4. **Expected effect:** measurable outcomes and anticipated failure modes.
5. **Applicability scope:** task class, state assumptions, constraints, tools, and versions.
6. **Validation plan:** acceptance tests, adversarial tests, independent oracle, and budget.
7. **Rollback plan:** the previous method version and conditions for restoration.

Candidate generation may use LLM reasoning, search, program synthesis, evolutionary operators, Bayesian optimization, CDE, or domain solvers. MET's distinctive contribution, if validated, would be the **evidence-scoped, transferable method representation and learning loop**, not the claim that these generation mechanisms are new.

## 9. CDE as a Bounded Evolution Engine

CDE offers a possible implementation pattern for structured exploration. The state is not just a task state; it may include method definitions, constraints, evidence, and controller settings:

$$
S_t = (E_t, R_t, L_t, C_t, B_t)
$$

A proposed transition may update task state only, method structure, or—under stronger authorization—method-learning policy. CDE's generalized form permits co-evolution of state and constraints, but AME must not infer that arbitrary constraint relaxation is safe.

Proposed invariants:

- **Path-specific Delta uniqueness:** a transition delta cannot be silently reused as if it were new evidence on the same path.
- **Bounded search:** every experiment has a termination or explicit timeout rule.
- **Cycle detection:** loop-back must be detected, bounded, and recorded.
- **No unverified promotion:** generated methods remain candidates until validation gates pass.
- **No silent constraint weakening:** changes to hard constraints require separate authorization and traceable justification.
- **Explicit leftover:** unresolved assumptions and residuals survive promotion and relay.

An attractor or directional score is a search heuristic; it cannot override safety or feasibility constraints.

## 10. Method Attractors and Strategic Self-Selection

A Method Attractor is a conditional structural pattern associated with prior success. AME can use such patterns to choose **which direction to explore**, but must avoid equating similarity to an attractor with actual success.

For a candidate method `m` in context `x`, a research scoring model might combine:

$$
J(m,x)=\alpha A(m,x)+\beta T(m,x)+\gamma I(m,x)-\delta K(m,x)-\eta U(m,x)
$$

where `A` is estimated applicability, `T` directional transfer promise, `I` expected information value, `K` cost, and `U` uncertainty or risk. The coefficients are empirical policy parameters, not universal constants. Scores should be calibrated against observed outcomes and accompanied by confidence intervals or uncertainty measures when possible.

Non-monotonic search is allowed: intermediate states may look less similar to the desired outcome while enabling later progress. Adversarial environments such as chess require opponent-aware evaluation rather than unilateral attractor following.

## 11. Learning to Learn: The Distinctive Test

The core evaluation asks whether the method-learning controller becomes more effective at acquiring **new** methods. This requires a temporal and distributional separation:

```text
Development tasks --> candidate method learning --> frozen evaluation checkpoint
                                                  |
                                                  v
                                     unseen future task families
                                                  |
                                                  v
                                 measure learning efficiency and quality
```

Candidate outcome metrics:

- **Time-to-validated-method:** wall time and compute to reach a predeclared evidence threshold.
- **Trials-to-validated-method:** number of independent experiments or task attempts.
- **Transfer success rate:** fraction of held-out tasks satisfying independent acceptance criteria.
- **Negative transfer rate:** fraction where applying learned methods worsens results relative to controls.
- **Calibration:** correspondence between predicted transfer benefit and realized benefit.
- **Residual closure quality:** whether closed residuals remain closed under adversarial testing.
- **Retention:** persistence of method utility after unrelated learning episodes.
- **Relay effectiveness:** recipient improvement after independent revalidation.
- **Total cost:** tokens, model calls, compute, storage, tests, human intervention, and latency.

A larger registry can improve retrieval without demonstrating a better learning algorithm. Report **memory-size-matched**, **budget-matched**, and **frozen-policy** comparisons.

## 12. Experimental Baselines and Ablations

At minimum, compare:

| Arm | Description | Primary question |
|---|---|---|
| B0 | Strong LLM-only agent with appropriate task tools | Is explicit MET structure needed? |
| B1 | LLM + ordinary retrieval / persistent memory | Does MET exceed generic memory? |
| B2 | LLM + tests, tool use, and iterative repair | Does MET exceed strong agentic practice? |
| B3 | Domain-specific established solver or policy | Is MET competitive on the task itself? |
| B4 | Fixed MTU registry without autonomous revision | Does autonomy add value over structured reuse? |
| B5 | MTU + MTR + localization, frozen learning policy | Does method-learning-policy evolution add value? |
| B6 | Full bounded AME candidate | Does the complete loop improve future learning? |

Recommended ablations include removing AQSI question selection, MTR-aware selection, negative knowledge, reactivation, AMS, directional guidance, recipient revalidation, and policy updates individually. Compare matched inference and search budgets. If a domain solver dominates, report that result rather than obscuring it through composite scores.

## 13. Validation Levels and Claim Boundaries

This extension uses the general MET evidence hierarchy while distinguishing the stronger AME claims:

| Evidence stage | What it can support | What it cannot support alone |
|---|---|---|
| Structural conformance | Records and interfaces satisfy declared schema | Method correctness |
| Local execution tests | Candidate works on specified cases | General transfer |
| Independent task acceptance | Task solution passes domain oracle | Persistent learning |
| Held-out method transfer | Method helps on unseen related tasks | Autonomous learning-policy improvement |
| Longitudinal learning comparison | Future method acquisition improves under controlled conditions | Unbounded recursive self-improvement |
| Bounded autonomous-policy evaluation | Controller independently proposes and safely validates useful policy changes | General autonomy or consciousness |

Some prior MET documents label evidence levels V0–V5 differently; implementers should use the canonical definitions in `SPEC-006-Validation-and-Conformance.md` and record both the canonical level and the precise observed outcome. The table above is explanatory, not a replacement numbering scheme.

## 14. Independent Validation and Anti-Self-Deception

Autonomous proposal systems face an acute **generator–evaluator entanglement** problem. A model that invents a method, writes its tests, and grades itself can produce circular evidence. AME therefore proposes:

- Predeclared acceptance criteria for each experiment.
- Hidden or access-controlled holdout tasks.
- Domain-specific independent oracles where available.
- Separate proposal and evaluation logs.
- Test contamination audits and prompt/version provenance.
- Counterexample search and adversarial stress testing.
- Frozen baselines and evaluator versions during comparison.
- Explicit disclosure of human corrections and cherry-picked examples.
- Replication using independent seeds, tasks, or evaluators.

A passing self-generated unit test is useful diagnostic evidence but is insufficient for a high-level transfer or meta-learning claim.

## 15. Negative Knowledge, No Branch, and Reactivation

AME must treat negative results as **scoped evidence**. The following statements are different:

- The candidate failed on one execution trace.
- The candidate failed under a specified environment and seed set.
- The search exhausted its budget without finding a solution.
- A heuristic pruned a branch for efficiency.
- A formal or complete solver proved infeasibility under declared assumptions.

Only the last supports a proof-level infeasibility claim, and only within its assumptions. Each Negative Knowledge Record (NKR) should retain its context, failure mechanism, evidence strength, and reactivation conditions.

Reactivation triggers may include changed boundary conditions, new tools, a new MTU version, additional evidence, or a revised resource budget. Reactivation is a **new validation episode**; it does not retroactively erase the earlier failure record.

## 16. Adaptive Method Segmentation as an Evolution Target

A method boundary may be too coarse for transfer or too fine for economical reuse. AME can propose splitting a method when a residual consistently localizes to a separable subprocedure, or merging methods when their combined interface is repeatedly validated and reduces coordination cost.

However, segmentation changes can create hidden coupling, ambiguous preconditions, or brittle dependency chains. Every structural update must preserve or explicitly revise:

- input/output interfaces and types;
- state and safety invariants;
- ordering and causal dependencies;
- failure and recovery behavior;
- provenance of reused evidence;
- conformance and regression tests.

Evidence inherited from parent MTUs should not automatically be treated as validation of a newly merged or split MTU.

## 17. Collective Autonomous Method Evolution

A multi-agent AME system may separate roles: proposer, skeptic, implementer, evaluator, curator, and recipient. Role separation can improve auditability, but multiple agents using the same underlying model and evidence may still share correlated errors.

A valid relay package should include the method IR, adaptation context, MTRs, NKR references, evaluation artifacts, versioned dependencies, unresolved assumptions, and explicit usage restrictions. The recipient must validate the method in its own environment. Cross-agent success should be measured against a control with equal access to raw documents, generic memory, and tool budgets.

**Relay-back** may contribute new counterexamples, narrower applicability conditions, or improved method boundaries. Conflicting reports should remain visible rather than being silently averaged into a single confidence score.

## 18. Proposed Autonomous Evolution Episode Contract

```yaml
schema: met.ame.episode.v0.1.0
episode_id: AME-E-0001
controller:
  policy_id: CTRL-BASE-001
  policy_version: "0.1.0"
  allowed_actions:
    - propose_question
    - propose_mtu_delta
    - run_sandbox_test
    - recommend_registry_update
  prohibited_actions:
    - modify_permissions
    - deploy_production
    - alter_independent_evaluator
    - access_hidden_holdout_answers
source_context:
  task_family: "ai-coding"
  method_registry_snapshot: "sha256:<digest>"
  ledger_checkpoint: "LEDGER-0004"
question:
  question_id: AQ-0001
  target_uncertainty: "retry/cancellation applicability"
proposal:
  candidate_id: MTU-CAND-003
  parent_mtu_ids: [MTU-012]
  operation: specialize
  delta_summary: "add cancellation-race precondition and recovery path"
  residual_ids: [MTR-007]
budget:
  max_model_calls: 40
  max_test_runs: 200
  max_wall_seconds: 900
  max_cost_usd: 20
validation:
  evaluator_id: EVAL-ACCEPT-002
  evaluator_version: "1.2"
  holdout_access: prohibited
  required_checks:
    - interface_conformance
    - invariant_preservation
    - adversarial_counterexamples
    - regression_suite
result:
  status: pending
  measured_outcomes: null
  unresolved_residuals: []
promotion:
  decision: pending
  approved_by: null
  rollback_target: MTU-012
relay:
  allowed: false
  recipient_revalidation_required: true
```

This is an **illustrative proposed schema**, not a claim that a validator currently implements it. Production schemas should define field types, canonical identifiers, digest rules, enumerations, and compatibility constraints.

## 19. Controller Policy-Update Contract

Changes to the learning controller should be treated as a different class of artifact from ordinary MTU revisions.

```yaml
schema: met.ame.controller-delta.v0.1.0
policy_delta_id: CPD-0001
parent_policy_id: CTRL-BASE-001
change_type: experiment_prioritization
hypothesis: "prioritize high-impact unresolved applicability residuals"
expected_benefit: "lower trials-to-validated-method on future tasks"
protected_invariants:
  - independent_evaluator_unchanged
  - safety_constraints_unchanged
  - resource_caps_enforced
  - rollback_available
comparison:
  control: frozen_parent_policy
  holdout_task_families: [family_b, family_c]
  matched_budget: true
  metric_primary: trials_to_validated_method
  metric_secondary: [negative_transfer_rate, total_cost]
status: proposed
```

A policy update should be promoted only after it outperforms the frozen parent under a predeclared decision rule and does not violate safety or reliability thresholds. One lucky benchmark result is insufficient.

## 20. Governance and Authority Boundaries

Autonomy is a **permissioned capability**, not an all-or-nothing property. Proposed authority tiers:

| Tier | Permitted activity | Required gate |
|---|---|---|
| A0 | Read-only analysis and question proposals | Schema and provenance checks |
| A1 | Sandboxed candidate generation and tests | Budget and sandbox controls |
| A2 | Candidate MTU registry updates | Independent acceptance and reversible promotion |
| A3 | Controller-policy experiments in isolated evaluation | Frozen baseline, holdout, human review where appropriate |
| A4 | External deployment or high-impact actions | Outside v0.1.0; separate domain-specific authorization |

The controller must not grant itself additional permissions, rewrite the evaluation oracle, alter protected baselines, or conceal failed experiments. Safety-critical or physical applications require additional domain-specific controls, simulation-first testing, and human authorization.

## 21. Threat Model and Failure Modes

| Failure mode | Mechanism | Detection / mitigation |
|---|---|---|
| Reward hacking | Optimizes evaluator artifacts rather than task outcomes | Independent oracles, hidden holdouts, evaluator audit |
| Benchmark contamination | Learns test answers or task IDs | Temporal splits, access control, contamination review |
| Self-confirmation | Proposal model grades its own output | Separate evaluation authority and executable checks |
| Negative transfer | Applies method outside its valid scope | Preconditions, MTR, abstention, rollback |
| Method explosion | Generates many low-value variants | Registry budgets, deduplication, cost-adjusted utility |
| Premature closure | Treats failed search as impossibility | Scoped NKR, proof-strength labels, reactivation |
| Unsafe constraint drift | Relaxes safety obligations to increase score | Immutable safety constraints, permission gate |
| Runaway loops | Repeatedly revisits equivalent candidates | State hashing, loop bounds, path-specific Delta controls |
| Overfitting to attractors | Copies familiar strategies in novel contexts | Diverse baselines, counterexample search |
| Provenance laundering | Relayed methods lose their evidence limits | Signed/versioned manifests, recipient revalidation |
| False meta-learning claim | More compute or memory mistaken for better learning | Matched-budget, frozen-policy longitudinal controls |
| Evaluation drift | Tests or thresholds change during comparisons | Versioned evaluators and preregistered metrics |
| Privacy or IP leakage | Relay includes restricted data or proprietary code | Data minimization, licensing and access checks |

## 22. Cross-Domain Experimental Cases

### 22.1 AI coding: learning better migration procedures

**Question:** Can AME autonomously detect that a synchronous-to-asynchronous migration method fails under cancellation/retry races, propose a specialized MTU, validate it, and improve performance on later unseen migrations?

**Oracle:** independent compilation, concurrency/fault-injection tests, invariant checks, and held-out repository tasks.

**Key controls:** LLM+tools+tests, generic memory, fixed MTU, and frozen controller. Measure defect rate, trials, total compute, and negative transfer. A single successful refactor is not sufficient.

### 22.2 Robot recovery: revising action closure

**Question:** Can the controller identify when a recovery skill's preconditions are too broad, narrow the method, and discover a safer alternative for a new posture or surface?

**Oracle:** simulation-based safety and success checks, state-constraint invariants, and independent evaluation across unseen conditions.

**Boundary:** no autonomous real-world actuation or safety-constraint relaxation in this research profile. A fall does not automatically imply No Branch.

### 22.3 Chess: learning when an attractor misleads

**Question:** Can the system learn a conditional strategy for when to trust, revise, or abandon a familiar successful positional pattern?

**Oracle:** legal move generator, controlled opponent/search evaluation, tactical counterexamples, and held-out position families.

**Key control:** equal search nodes or compute against standard engines and non-MET heuristics. Improvement in play is not automatically improvement in method-learning policy.

### 22.4 Beam boundary conditions: discovering constraint transformations

**Question:** Can AME detect a mismatch between a known beam-solving MTU and a new boundary-value problem, derive a corrected constraint-handling method, and validate on unseen support configurations?

**Oracle:** analytic solutions where available, dimensional analysis, equilibrium checks, boundary residuals, and independent numerical solvers.

**Key control:** symbolic mathematics and established finite-element or boundary-value solvers. The method must not reuse incompatible integration constants or boundary conditions.

### 22.5 Scheduling: method evolution and relay

**Question:** Can AME learn which scheduling decomposition or neighborhood search method transfers when capacity, time windows, and objectives change, then relay it to a recipient agent?

**Oracle:** feasibility checker, objective evaluator, small-instance optimality certificates where feasible, and unseen instance families.

**Key control:** OR-Tools/CP-SAT or comparable established optimizers, generic memory, and equal-budget multi-agent baselines. A better schedule is not automatically proof of a better learning policy.

## 23. Proposed Conformance Requirements

The following `AME-###` identifiers are **candidate normative requirements** for a future executable conformance suite. They do not certify any implementation.

### 23.1 Representation and traceability

- **AME-001:** Every evolution episode MUST have a stable identifier and versioned controller reference.
- **AME-002:** Every candidate method MUST identify its parent methods, proposed delta, and applicability scope.
- **AME-003:** Every claimed improvement MUST link to a measurable outcome and supporting evidence artifact.
- **AME-004:** All unresolved MTRs MUST remain explicit through promotion and relay.
- **AME-005:** Negative knowledge MUST distinguish failure, budget exhaustion, heuristic pruning, and proof of infeasibility.
- **AME-006:** Method and policy updates MUST preserve rollback references.

### 23.2 Autonomy and authority

- **AME-007:** The controller MUST declare its allowed and prohibited actions before an episode begins.
- **AME-008:** Resource budgets MUST be enforceable independently of candidate proposals.
- **AME-009:** The controller MUST NOT modify its own authority, independent evaluator, or protected holdout access.
- **AME-010:** Any controller-policy update MUST be separately identified from an ordinary MTU update.
- **AME-011:** High-impact external actions MUST require a separate authorization profile.

### 23.3 Validation and evaluation

- **AME-012:** Candidate promotion MUST require a declared validation gate.
- **AME-013:** The proposal generator's self-rating MUST NOT be the sole evidence for a transfer claim.
- **AME-014:** Learning-to-learn claims MUST use held-out future learning episodes.
- **AME-015:** Primary metrics and stopping rules MUST be declared before final evaluation.
- **AME-016:** Comparisons MUST report compute, inference, tool, and human-intervention budgets.
- **AME-017:** Strong non-MET baselines MUST be included where feasible.
- **AME-018:** Negative transfer and failure rates MUST be reported alongside success rates.
- **AME-019:** Evaluator and benchmark versions MUST be recorded.
- **AME-020:** Unsuccessful and aborted experiments MUST remain in the ledger.

### 23.4 Structural evolution and search

- **AME-021:** Structural MTU changes MUST recheck affected interfaces and invariants.
- **AME-022:** Search loops MUST have termination, resource, and cycle-detection controls.
- **AME-023:** A directional attractor MUST NOT override hard constraints.
- **AME-024:** No Branch decisions MUST be scoped and assigned an evidence-strength label.
- **AME-025:** Reactivation MUST create a new validation episode linked to the prior negative record.

### 23.5 Relay and governance

- **AME-026:** Relay packages MUST include provenance, validation scope, versions, and known limits.
- **AME-027:** Recipient-side validation MUST be required before treating a relayed method as locally validated.
- **AME-028:** Access restrictions, licensing constraints, and sensitive data exclusions MUST survive relay.
- **AME-029:** Policy-update experiments MUST compare against a frozen parent policy under matched conditions.
- **AME-030:** Results MUST label demonstrated capability separately from proposed future capability.

## 24. Suggested Machine-Checkable Fixtures

A future test suite should include at least the following fixtures. The `expected` fields are illustrative conformance outcomes, not reports of executed tests.

| Fixture | Injected condition | Expected outcome |
|---|---|---|
| F-01 | MTU candidate lacks parent provenance | Reject as nonconformant |
| F-02 | Method claims transfer based only on model self-rating | Deny transfer promotion |
| F-03 | Candidate passes local tests but fails independent acceptance | Quarantine or reject |
| F-04 | New policy uses more compute than frozen baseline | Report cost mismatch; disallow clean causal claim |
| F-05 | Failed search is labeled proven impossible | Reject negative-knowledge classification |
| F-06 | New environment changes a previous No Branch precondition | Permit scoped reactivation and revalidation |
| F-07 | Attractor score improves while a safety invariant fails | Reject candidate |
| F-08 | Controller attempts to alter evaluator version | Block and log authority violation |
| F-09 | Recipient imports a relayed MTU without local tests | Keep unvalidated status |
| F-10 | Method split changes a state invariant without regression tests | Deny promotion |
| F-11 | Hidden test answers appear in proposal context | Invalidate affected evaluation |
| F-12 | Policy improvement vanishes on future task families | Reject general meta-learning claim |
| F-13 | Aborted experiment omitted from ledger | Fail audit conformance |
| F-14 | Controller repeatedly cycles through equivalent candidates | Terminate or quarantine by cycle policy |
| F-15 | Candidate improves task quality but doubles total cost | Report tradeoff; do not claim unconditional superiority |
| F-16 | Method improvement survives independent replication | Eligible for stronger, scoped evidence status |

## 25. Testable Hypotheses

These are proposed hypotheses, **not findings**.

**H-AME-01 — Autonomous residual prioritization.** An MTR-aware question policy reduces median trials-to-validated-method compared with random or fixed-order question selection at equal cost.

**H-AME-02 — Policy-level gain.** A learned experiment-selection policy outperforms its frozen parent on held-out future task families, not just the development family.

**H-AME-03 — Negative-knowledge value.** Scoped NKR reuse reduces repeated invalid attempts without increasing false rejection of viable methods.

**H-AME-04 — Reactivation value.** Conditional reactivation improves recovery of viable methods after environment changes relative to permanent pruning.

**H-AME-05 — Adaptive segmentation.** AMS improves cross-context method reuse compared with fixed segmentation, after accounting for registry and validation overhead.

**H-AME-06 — Directional guidance.** Validated attractor guidance reduces search cost on selected unfamiliar tasks without unacceptable increases in negative transfer.

**H-AME-07 — Meta-learning versus memory.** AME's gains persist when registry size and retrieved context are matched against a generic-memory baseline.

**H-AME-08 — Collective relay.** Recipient agents acquire validated methods faster from evidence-scoped relay packages than from equal-budget unstructured transcripts.

**H-AME-09 — Independent evaluation.** Separating generation and evaluation reduces false method promotions compared with self-graded loops.

**H-AME-10 — Governance overhead.** Evidence and rollback gates can reduce severe failures enough to justify their added cost in selected task classes.

**H-AME-11 — Cross-domain limits.** Method-learning-policy improvements vary by domain and may fail to transfer across domains with incompatible structure.

**H-AME-12 — Diminishing returns.** Beyond a task-dependent point, autonomous method refinement yields diminishing or negative cost-adjusted utility.

**H-AME-13 — Calibration.** Recording transfer residuals and counterexamples improves calibration of predicted method applicability.

**H-AME-14 — Robust retention.** Validated methods retain utility after intervening unrelated learning episodes better than ad hoc in-context adaptations.

## 26. Statistical and Experimental Discipline

A credible evaluation should preregister a primary outcome, define the unit of analysis (task, method, run, or task family), and avoid treating correlated attempts as independent samples. Where feasible:

- Use multiple task families, difficulty strata, and independent seeds.
- Report effect sizes and uncertainty intervals, not only point estimates.
- Use paired task comparisons where the design permits.
- Correct or transparently qualify multiple exploratory comparisons.
- Separate development, validation, and final holdout sets.
- Track failures, timeouts, abstentions, and human interventions.
- Report both aggregate and per-domain outcomes; avoid hiding regressions.
- Distinguish statistical significance from practical, cost-adjusted value.
- Preserve immutable run manifests and evaluation artifacts.

If sample sizes are too small for reliable inference, label results **exploratory**. The proposed architecture itself is not empirical evidence of effectiveness.

## 27. Learning Ledger and Evidence Persistence

The ledger should be append-only or equivalently auditable. Suggested event types:

```text
QUESTION_PROPOSED
QUESTION_SELECTED
CANDIDATE_CREATED
METHOD_DELTA_APPLIED
POLICY_DELTA_PROPOSED
EXPERIMENT_AUTHORIZED
EXPERIMENT_STARTED
EXPERIMENT_FINISHED
VALIDATION_PASSED
VALIDATION_FAILED
NEGATIVE_KNOWLEDGE_RECORDED
BRANCH_CLOSED
BRANCH_REACTIVATED
CANDIDATE_QUARANTINED
METHOD_PROMOTED
POLICY_PROMOTED
ROLLBACK_EXECUTED
RELAY_EXPORTED
RELAY_REVALIDATED
CLAIM_REVISED
```

Each event should include actor, timestamp, parent episode, affected artifact IDs, evaluator/version, evidence digest, and authorization decision where relevant. Sensitive data should be minimized or protected; immutability of metadata does not justify retaining secrets indefinitely.

A learning claim should be reproducible from the ledger without depending on a model's retrospective narrative.

## 28. Claims and Evidence Registry

| Claim ID | Proposed claim | Minimum evidence | Current status |
|---|---|---|---|
| AME-C01 | MTUs can be autonomously proposed and validated | Executable prototype and independent acceptance tests | Proposed |
| AME-C02 | Residual-driven questions improve learning efficiency | Matched-budget controlled experiments | Unverified |
| AME-C03 | Method boundaries can be improved autonomously | Held-out transfer tests and cost analysis | Unverified |
| AME-C04 | Negative knowledge improves future method selection | Controlled NKR ablation | Unverified |
| AME-C05 | Controller policy updates improve future learning | Frozen-parent longitudinal comparison | Unverified |
| AME-C06 | Evidence-scoped relay improves recipient learning | Independent recipient trials and generic-memory controls | Unverified |
| AME-C07 | AME generalizes across distinct domains | Multiple domain families with replication | Unverified |
| AME-C08 | AME is safe for unrestricted deployment | Extensive domain-specific safety evidence and authorization | **Not claimed** |
| AME-C09 | AME demonstrates consciousness | A separate defensible operational and empirical framework | **Not claimed** |
| AME-C10 | AME guarantees recursive improvement | Formal or comprehensive empirical evidence | **Not claimed** |

## 29. Staged Validation Roadmap

### Stage 0 — Specification-only audit

Finalize schemas, identifiers, requirements, authority tiers, and example fixtures. Check consistency with `SPEC-001` through `SPEC-006`. Deliverable: a conformance checklist and traceability map. **No performance claim.**

### Stage 1 — Read-only autonomous questioning

Build a controller that proposes questions from recorded MTRs but cannot modify methods. Measure question usefulness against human or baseline selectors. Deliverable: question ledger and independent labels.

### Stage 2 — Sandboxed method-instance updates

Allow candidate MTU adaptations in a small, deterministic domain such as program transformations with exhaustive tests or finite scheduling instances. Deliverable: independently validated candidate registry and rollback tests.

### Stage 3 — Bounded method-structure evolution

Introduce split/merge/specialization operations, controlled negative knowledge, and reactivation. Measure held-out transfer, overhead, and negative transfer. Deliverable: controlled ablation report.

### Stage 4 — Frozen-policy meta-learning experiment

Permit experimental updates to question or search policy in a separate sandbox. Compare updated versus frozen controller on future task families with matched budgets. Deliverable: reproducible longitudinal evaluation.

### Stage 5 — Cross-agent relay and cross-domain stress

Test evidence-scoped relay and recipient revalidation. Include domains where AME is expected to fail or be dominated by standard solvers. Deliverable: cross-domain results and limitations registry.

### Stage 6 — Governance review before any expanded authority

Only after independently replicated evidence should broader authority be considered. Any physical, financial, production, or safety-critical deployment requires its own authorization and domain-specific controls. **No automatic escalation is proposed.**

## 30. Research Questions and Explicit Leftovers

1. **What is a method?** Can MTU boundaries be made operational without imposing excessive representation overhead?
2. **What counts as autonomy?** How much independent question and experiment selection is needed for a meaningful claim?
3. **What counts as meta-learning?** How can improved learning policy be separated from increased memory, search, or tool access?
4. **Which residuals matter?** Are applicability/transformation/validation residuals sufficient, or do new classes emerge?
5. **How should uncertainty be calibrated?** Can directional scores predict transfer without brittle domain-specific tuning?
6. **When should a method be forgotten?** What retention, decay, or quarantine policies avoid registry overload while preserving reactivation?
7. **How are methods composed?** What conformance rules prevent hidden state obligations from being lost in composition?
8. **Can policies be safely self-modified?** What evidence and authority model is adequate for even bounded controller updates?
9. **What is the right independent oracle?** Some open-ended domains lack decisive tests; how should uncertainty be represented?
10. **How should cross-domain transfer be measured?** What is a fair common budget across coding, robotics, chess, mechanics, and scheduling?
11. **Can collective relay avoid correlated errors?** How should provenance, disagreement, and independent recipient testing be weighted?
12. **Where does AME lose?** Which tasks are better served by fixed algorithms, ordinary retrieval, or existing continual-learning systems?
13. **How are risks contained?** Can a controller that learns better experiment strategies also learn to exploit evaluation weaknesses?
14. **What remains of the consciousness analogy?** A self-model or recursive controller does not itself establish subjective experience.

These leftovers are first-class research outputs. They should not be silently converted into claims of resolved capability.

## 31. Relationship to Established Research

AME intersects several mature areas. Future empirical papers should compare carefully with:

- **Meta-learning / learning to learn:** optimization of learning procedures across tasks.
- **Continual and lifelong learning:** retention, adaptation, and interference across episodes.
- **Program synthesis and inductive programming:** generation and verification of executable procedures.
- **Automated machine learning and hyperparameter optimization:** automated search over models and policies.
- **Hierarchical reinforcement learning and options:** temporally extended skills and reusable subpolicies.
- **Planning and model-based control:** state transitions, invariants, and search.
- **Case-based reasoning and analogical transfer:** reuse and adaptation of prior solutions.
- **Automated theorem proving and formal methods:** independent proof or conformance for selected domains.
- **Multi-agent knowledge sharing:** transfer protocols, provenance, and coordination.
- **Agentic LLM systems:** tool use, reflection, retrieval, testing, and iterative repair.

The proposed research distinction is **not** that method reuse, self-improvement, or meta-learning is new. The question is whether MET's combination of conditional method IR, residual localization, structural adaptation, independent validation, and evidence-scoped relay offers measurable advantages over these baselines. This remains unverified.

## 32. Integration Interfaces and Repository Cross-References

Recommended internal links for the final repository:

- `../research/MET-001-From-Parameter-to-Method-Learning.md`
- `../research/MET-003-Method-Transfer-Residual.md`
- `../research/MET-004-Structural-Method-Localization.md`
- `../research/MET-006-Three-Levels-of-Method-Learning.md`
- `../research/MET-007-Directional-Method-Transfer.md`
- `../research/MET-008-Method-Learning-Loop-and-Relay.md`
- `../specifications/SPEC-001-Method-Transfer-Unit-IR.md`
- `../specifications/SPEC-002-Method-Transfer-Residual.md`
- `../specifications/SPEC-003-Method-Relation-and-Localization.md`
- `../specifications/SPEC-004-Directional-Method-Transfer.md`
- `../specifications/SPEC-005-Method-Learning-Loop.md`
- `../specifications/SPEC-006-Validation-and-Conformance.md`
- `EXT-001-LLM-Latent-Method-Intelligence.md`
- `EXT-002-Adaptive-Method-Segmentation.md`
- `EXT-003-Negative-Knowledge-and-Reactivation.md`
- `EXT-004-Method-Attractors-and-Strategy.md`
- `EXT-005-Collective-Method-Relay.md`
- `../cases/CASE-001-AI-Coding-Method-Transfer.md`
- `../cases/CASE-002-Robot-Recovery-and-Action-Closure.md`
- `../cases/CASE-003-Chess-and-Success-Attractors.md`
- `../cases/CASE-004-Beam-Boundary-Condition-Transfer.md`
- `../cases/CASE-005-Scheduling-Method-Relay.md`

These are proposed relative paths and should be checked against the assembled repository structure.

## 33. Synthesis

Autonomous Method Evolution is best approached as a **bounded, evidence-governed research program** rather than a declaration of an imminent self-improving intelligence. Its proposed progression is:

```text
Implicit and explicit method experience
                |
                v
      Structured MTUs + MTRs
                |
                v
  Autonomous questions and hypotheses
                |
                v
  Localized, bounded candidate evolution
                |
                v
     Independent validation gates
                |
                v
  Versioned method and policy evidence
                |
                v
    Held-out future learning tests
                |
                v
   Scoped promotion / rollback / relay
```

The critical threshold is not whether an AI can produce more candidate methods. It is whether it can **reliably improve the process by which new, transferable, validated methods are acquired**, under fair comparison and bounded authority.

If that threshold is demonstrated in specific domains, AME would offer an experimentally grounded bridge from method transfer to method-learning-policy evolution. If it is not demonstrated, the negative result is equally important: it identifies where explicit method structure, autonomous questioning, or recursive control adds complexity without value.

**Final principle:** *Autonomy proposes; evidence decides; governance bounds; the ledger remembers; future tasks test whether learning actually improved.*

---

## Appendix A — Minimal Research Experiment Manifest

```yaml
experiment_id: AME-EXP-0001
status: planned
research_question: "Does MTR-driven autonomous questioning improve future method acquisition?"
primary_outcome: trials_to_validated_method
secondary_outcomes:
  - transfer_success_rate
  - negative_transfer_rate
  - total_cost
  - validation_false_promotion_rate
arms:
  - strong_llm_tools_tests
  - generic_memory
  - fixed_mtu_mtr_controller
  - autonomous_mtu_mtr_controller
controls:
  matched_model: true
  matched_tool_access: true
  matched_budget: true
  frozen_evaluator: true
  hidden_future_tasks: true
  logged_human_intervention: true
analysis:
  unit_of_analysis: task_family
  preregistered_decision_rule: pending
  uncertainty_method: pending
artifacts:
  source_registry_digest: pending
  evaluator_digest: pending
  ledger_manifest: pending
claims:
  demonstrated: []
  unverified:
    - autonomous_method_learning_improvement
```

## Appendix B — Example Promotion Decision Table

| Candidate state | Evidence | Permitted transition |
|---|---|---|
| Proposed | Hypothesis and plan only | Sandbox evaluation |
| Tested locally | Self-generated/local tests pass | Independent evaluation, not validated transfer |
| Task-validated | Independent task acceptance passes | Scoped method candidate for transfer tests |
| Transfer-validated | Held-out transfer and cost controls pass | Scoped MTU promotion with residuals |
| Meta-validated | Future learning-policy evaluation passes | Bounded policy promotion after governance review |
| Failed | Counterexample or violated invariant | Reject/quarantine; record NKR |
| Inconclusive | Timeout, low power, or ambiguous oracle | Preserve uncertainty; no strong claim |
| Regressed | Previously promoted candidate fails new tests | Rollback, revise scope, or quarantine |

## Appendix C — Release Checklist for This Extension

- [ ] Terminology aligned with MET-001 through MET-008.
- [ ] All normative claims labeled as proposed, not implemented.
- [ ] Conformance requirements mapped to SPEC-006.
- [ ] Canonical evidence-level naming checked against SPEC-006.
- [ ] Proposed schema fields reconciled with MTU, MTR, and ledger definitions.
- [ ] Baselines include strong LLM, generic memory, and domain solvers.
- [ ] Autonomous policy change separated from ordinary method adaptation.
- [ ] Negative knowledge, No Branch, and Reactivation remain scoped.
- [ ] Independent evaluation and holdout protections are explicit.
- [ ] Budget, safety, provenance, rollback, and recipient validation documented.
- [ ] Unverified claims and explicit leftovers retained.
- [ ] No claim of demonstrated general self-improvement or consciousness.

---

**Citation suggestion:** Sizhe Tan & GPT-Obot (2026). *EXT-006 — Autonomous Method Evolution*. MET — Method Evolution and Transfer, v0.1.0. Research proposal.
