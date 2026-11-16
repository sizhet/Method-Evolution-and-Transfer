# SPEC-004 — Directional Method Transfer

**Project:** MET — Method Evolution and Transfer  
**Artifact:** Research specification / Relay Piece  
**Version:** v0.1.0 (proposed)  
**Status:** Draft for implementation and empirical conformance testing  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**License:** Apache-2.0 (proposed repository license)

> **Specification principle:** A successful precedent can provide directional evidence for an unfamiliar problem without supplying an executable solution. Directional evidence is a hypothesis, not a guarantee of reachability, optimality, or successful transfer.

## Abstract

Directional Method Transfer (DMT) is a proposed MET mechanism for choosing, adapting, and revising method-search directions when a new task lacks an exact precedent. DMT treats previously validated successful methods and structural patterns as *conditional reference regions*—Method Attractors—rather than templates to be copied literally. It defines interfaces for representing attractors, measuring directional transfer residuals, proposing candidate transformations, evaluating reachability and risk, searching non-monotonic paths, recording counterevidence, and handing candidates to independent validation. This specification establishes conceptual data contracts, mandatory safeguards, lifecycle rules, candidate conformance tests, and a staged evaluation protocol. It does **not** claim a validated universal algorithm or superiority over established planning, reinforcement learning, heuristic search, case-based reasoning, or program synthesis.

---

![Fig-006 — Directional Method Transfer](../figures/Fig-006-Directional-Method-Transfer.png)

*Figure 006. Attractor-guided directional method transfer with contextual residuals and non-monotonic CDE search.*

---

## 1. Scope and normative vocabulary

This document specifies the DMT layer that connects MTU representations (SPEC-001), transfer residuals (SPEC-002), and method relation/localization structures (SPEC-003) to search, execution, validation, and persistent learning (SPEC-005/006). The words **MUST**, **MUST NOT**, **SHOULD**, and **MAY** express proposed normative requirements for a future conforming implementation; they do not imply an implemented standard.

DMT applies when (a) a target task has no directly reusable validated method, (b) partial success patterns exist, and (c) the environment permits candidate generation and some form of independent evaluation. It is not restricted to chess or robotics.

Out of scope: learning low-level motor controllers from scratch, proving that a pretrained LLM contains an explicit internal method representation, establishing consciousness, and claiming open-ended autonomous RSI.

## 2. Research problem

A new state may be unprecedented even when its structural properties resemble known successful cases. In chess, a player often pursues favorable king safety, coordination, or positional pressure rather than a remembered board configuration. In robot recovery, the controller may seek stable contact and recoverable postures, not simply reduce geometric distance to an upright pose at every step. In coding, a new interface requirement may be approached through a known architectural pattern while preserving different invariants.

**Research question:** Can structured, conditional evidence from successful precedents improve method search and transfer on unseen tasks, after accounting for search cost, false analogy, opponent/environment dynamics, and validation overhead?

## 3. Key distinctions

1. **State similarity** compares representations; it does not establish applicability.
2. **Method similarity** compares transformations, preconditions, and invariants; it does not establish reachability.
3. **Directional evidence** suggests a promising region of method/state space; it is not a complete plan.
4. **Directional progress** is estimated improvement in reachable future outcomes, not necessarily a decrease in immediate distance.
5. **A successful method** is an observed result under a scope of conditions; it is not universally successful.
6. **An attractor** here is an engineering reference region, not necessarily an attractor in the formal dynamical-systems sense.
7. **Validation** requires task-appropriate independent checks, not LLM self-approval.

## 4. Core entities and identifiers

### 4.1 Directional Transfer Request (DTRq)

A request MUST carry: `request_id`, `task_id`, `current_state_ref`, `goal_spec`, `hard_constraints`, `available_actions_or_methods`, `environment_model_ref` (or explicit `unknown`), `evaluation_budget`, `risk_policy`, and `provenance`. It SHOULD identify the intended task distribution and available validation oracles.

### 4.2 Method Attractor (MA)

A Method Attractor is a **conditional, evidence-backed reference region** in a state/method feature space. It MUST carry:

- `attractor_id`, `version`, `domain`, and `representation_ref`;
- `desired_properties` (predicates, intervals, or relations, not necessarily a single target state);
- `applicability_conditions` and `exclusion_conditions`;
- `supporting_evidence_refs`, `counterevidence_refs`, and `evidence_scope`;
- `reachability_assumptions` and `uncertainty`;
- `linked_mtu_ids` and `linked_mrg_edges` when available;
- `validation_status` and provenance.

An attractor MAY be a set of favorable board features, a recoverable robot contact configuration, a software architecture invariant, or a feasible scheduling pattern. The system MUST NOT treat the attractor as an unconditional goal or as a proved globally optimal solution.

### 4.3 Directional Transfer Residual (DTR)

DTR is a specialized, structured view of the MTR between current conditions and a candidate attractor or method. It SHOULD separate:

- `structural_gap`: differing state/method relations and missing features;
- `applicability_gap`: unmet or uncertain preconditions;
- `constraint_gap`: violated or threatened invariants;
- `reachability_gap`: obstacles and uncertainty in possible paths;
- `transformation_gap`: missing bridge operators/MTUs;
- `adversarial_gap`: opponent or environment responses not modeled;
- `validation_gap`: missing independent evidence;
- `cost_risk_gap`: resource, safety, and exploration exposure.

Each component MUST distinguish `measured`, `estimated`, `unknown`, and `not_applicable`. No scalar score may silently collapse unknowns into zero residual.

### 4.4 Directional Candidate (DC)

A candidate MUST reference its source request, attractor(s), current-state version, proposed action or method transformation, predicted successor states or distributions, relevant DTR components, estimated benefit, estimated cost/risk, uncertainty, assumptions, and validation plan. Candidate identity and lineage MUST be preserved through subsequent search and Relay.

### 4.5 Directional Learning Record (DLR)

A learning record SHOULD include decision context, competing directions, ranking rationale, executed/observed outcome, failures, counterfactual limits, evidence strength, and updates to attractors or direction-selection rules. A DLR is **not** evidence of meta-learning unless improved performance on future unseen tasks is demonstrated.

## 5. Interfaces with MET components

| Component | Input to DMT | Output / obligation |
|---|---|---|
| MTU Registry (SPEC-001) | Validated and proposed methods, entry/exit conditions, versions | Candidate bridge methods and lineage references |
| MTR Registry (SPEC-002) | Applicability, transformation, validation residuals | Scoped DTR updates and unresolved gaps |
| SML / UTN / MRG (SPEC-003) | Semantic alignment, structural candidates, method relations | Evidence-backed attractor and candidate retrieval |
| CDE | State/constraint evolution, branch memory, search control | Feasible candidate paths and non-monotonic transitions |
| LLM / other generators | Candidate plans, analogies, tests, explanations | Proposals only; never self-certified validation |
| Validation engine (SPEC-006) | Candidate, assumptions, task-specific oracle | Verified/refuted/inconclusive outcome and evidence |
| Learning Ledger / Relay | Prior outcomes and provenance | Persisted directional evidence with scoped reuse limits |

All external references MUST be versioned or content-addressed where possible. Missing dependencies MUST be explicit.

## 6. Directional localization protocol

1. **Normalize the task:** express goal, state, constraints, controllable actions, environment dynamics, and uncertainty.
2. **Retrieve attractors:** use structural features, UTN role mappings, MRG relations, and prior MTU outcomes; record retrieval provenance.
3. **Check applicability:** reject hard contradictions; mark uncertain conditions as unresolved rather than satisfied.
4. **Compute DTR:** retain a vector of residual components and their confidence/measurement status.
5. **Generate directions:** propose changes to structural properties, method selection, subgoals, or exploration policies.
6. **Evaluate alternatives:** include a no-attractor baseline and, where appropriate, multiple competing attractors.
7. **Plan/look ahead:** estimate feasibility, opponent response, safety, and non-monotonic multi-step effects.
8. **Validate and update:** execute in a suitable test environment, record evidence, revise or abandon the direction, and update the ledger.

A system MUST NOT skip applicability checks merely because similarity scores are high.

## 7. Directional scoring: a replaceable proposal

A conceptual candidate utility is

$$
U(a,P\mid s)=\mathbb{E}[V(s')]+\lambda_F\mathbb{E}[F(s')]-\lambda_R\widehat{R}(s',P)-\lambda_C C(a)-\lambda_H H(a)-\lambda_U\mathrm{Uncertainty}(a,P),
$$

where `P` is an attractor, `s'` a predicted successor, `V` task value, `F` future controllability or option value, `R` directional residual, `C` resource cost, `H` hazard/risk, and uncertainty captures model error. This is **illustrative**, not normative or universally calibrated. Implementations MAY use vector ranking, Pareto filtering, constrained optimization, minimax search, model predictive control, or learned evaluators instead.

Hard safety and task constraints MUST be enforced outside soft weighted scoring where violations are unacceptable. Unknown estimates MUST be exposed. The score SHOULD be calibrated against observed outcomes and compared with strong conventional heuristics.

### 7.1 Adversarial or stochastic transitions

For chess-like adversarial environments, a one-ply successor estimate is insufficient. Candidate evaluation SHOULD model opponent replies, for example via minimax, alpha-beta, or a task-appropriate adversarial planner. For stochastic dynamics, the candidate MUST expose the transition assumptions or uncertainty set. DMT is a search prior, not a replacement for environment dynamics.

### 7.2 Non-monotonic progress

A candidate MUST NOT be rejected solely because its immediate structural distance to an attractor increases. The system SHOULD support finite-horizon lookahead and path-level success criteria. Examples include a chess sacrifice yielding later positional advantage or a robot lowering its center of mass before rising.

## 8. CDE search and branch governance

DMT MAY provide attractor-conditioned candidate generation and scoring to CDE. CDE remains responsible for explicit state-container changes, constraint evolution, branch bookkeeping, and search control under its own specification. The DMT adapter SHOULD preserve:

- distinct path/state identities and immutable evidence provenance;
- no illicit reuse of path-specific Delta or assumptions;
- finite search budgets and termination conditions;
- loop detection and repeated-state handling;
- branch pruning reasons and confidence;
- reopened branches when assumptions, evidence, goals, or constraints change.

**No Branch** MUST be scoped: a failed action, pruned search branch, proved infeasible state, and temporarily unknown path are different statuses. A fall in robot training is not automatically terminal if recovery remains possible.

## 9. Strategy learning and direction-selection learning

DMT distinguishes three learning outputs:

1. **Method learning:** a new or adapted MTU succeeds under validated conditions.
2. **Directional-rule learning:** a rule improves attractor selection or candidate ordering across tasks.
3. **Learning-to-select-directions:** the selection/update procedure itself improves across held-out tasks, with controlled budget and no evaluation leakage.

An implementation MUST NOT label a larger attractor library as demonstrated improvement in learning ability. It SHOULD maintain ablations separating library size, retrieval quality, direction policy, search depth, and generator capability.

## 10. Example record (illustrative YAML)

```yaml
spec: MET-SPEC-004-v0.1.0
request_id: DTRQ-CHESS-001
task_id: unfamiliar-midgame-001
current_state_ref: chess-state-hash-placeholder
goal_spec:
  objective: improve_expected_position_value
  perspective: side_to_move
hard_constraints:
  - legal_moves_only
available_actions_or_methods: legal_moves
risk_policy: task_specific
budget:
  search_nodes: 5000
attractor:
  attractor_id: MA-OPEN-FILE-001
  version: 1
  desired_properties:
    - rook_controls_open_file
  applicability_conditions:
    - open_file_exists
  exclusion_conditions:
    - tactical_refutation_detected
  evidence_scope: historical_positions_only
  validation_status: hypothesis_supported
  uncertainty: moderate
residual:
  structural_gap: rook_not_on_target_file
  applicability_gap: unverified_tactical_safety
  reachability_gap: multi_move_plan_required
  adversarial_gap: opponent_counterplay_unknown
  validation_gap: search_required
candidate:
  candidate_id: DC-001
  proposal: prepare_rook_redeployment
  status: proposed
  validation_plan:
    oracle: adversarial_search_and_game_outcomes
    compare_against: equal_budget_search_without_attractor
learning_record:
  status: pending
  negative_transfer_flag: unknown
```

The record is a *conceptual contract example*, not a finalized JSON Schema or proof that the chess direction is good.

## 11. Robot recovery example

A robot begins in a prone or supine state. Candidate attractors include stable hand support, stable kneeling, and upright balance. The system should represent contact topology, joint torque limits, center-of-mass/support relations, and recoverability conditions. A useful direction might first move away from an upright pose to establish a safe support configuration. DMT proposes staged transitions; low-level control may remain parameterized and learned via reinforcement learning or classical control. Evaluation must include recovery success, energy/time, constraint violations, robustness to initial-state variation, and simulation-to-real uncertainty. Unsafe physical exploration requires appropriate safeguards.

**Learning slices** record how the recovery strategy was discovered or revised; **execution slices** record the sequence used on a particular attempt. These MUST NOT be conflated.

## 12. AI coding example

A known synchronous API method is adapted to an asynchronous, cancellable interface. The attractor may encode *observable behavior preserved under concurrency* rather than literal code shape. Directional residuals include lifecycle management, cancellation semantics, duplicate submission, race conditions, and test coverage. DMT can prioritize design patterns and candidate adaptations, but unit/integration/property tests, static checks, and task-specific requirements provide independent evidence. A passing example alone does not prove behavioral equivalence.

## 13. Beam boundary-condition example

A simply supported beam and a cantilever may share constitutive and equilibrium relations while differing in boundary conditions. An attractor based on a known solution structure must be conditioned on support assumptions; transferring formulas without re-solving boundary constraints is invalid. DMT should identify preserved governing relations and changed boundary-value constraints, then route candidates to analytic or numerical checks. Structural similarity is not sufficient evidence.

## 14. Scheduling and Collective Relay example

A successful routing/scheduling policy can provide directional evidence for a new fleet or demand pattern, but capacity, time windows, geography, fairness, and feasibility may differ. The transferred package SHOULD include the attractor conditions, MTU dependencies, residuals, performance measurements, failed cases, and adaptation instructions. Relay recipients MUST revalidate under local constraints.

## 15. Evidence, uncertainty, and validation states

DMT evidence SHOULD use explicit states such as `proposed`, `simulated`, `tested`, `validated_for_scope`, `refuted_for_scope`, `inconclusive`, `superseded`, and `reopened`. These are scoped claims, not global truth values. Evidence MUST specify the task set, environment version, evaluation procedure, and outcome metric. Negative results SHOULD be retained with reproduction conditions; conflicting evidence SHOULD remain visible.

A direction is **validated for scope** only if its claimed outcome meets predefined criteria under a suitable independent evaluation. A direction-selection policy is **validated as learning** only if improvements generalize to held-out tasks or time-separated evaluations under controlled resources.

## 16. Candidate conformance requirements

The following requirements are proposed for a future conformance suite:

- **DMT-C01:** Each request identifies goals, constraints, budget, and provenance.
- **DMT-C02:** Each attractor has an ID, version, conditions, and evidence scope.
- **DMT-C03:** Attractors are represented as conditional reference regions, not unconditional solutions.
- **DMT-C04:** Applicability contradictions are exposed before candidate acceptance.
- **DMT-C05:** Unknown residual components are never silently treated as zero.
- **DMT-C06:** Candidate records retain source attractor and MTU lineage.
- **DMT-C07:** Hard constraints are checked independently of soft ranking.
- **DMT-C08:** A high similarity score cannot produce a `validated` status.
- **DMT-C09:** Adversarial/stochastic assumptions are explicit where relevant.
- **DMT-C10:** Non-monotonic multi-step candidates can be represented.
- **DMT-C11:** Search budgets and termination conditions are explicit.
- **DMT-C12:** Failed, pruned, infeasible, and unknown branches are distinguished.
- **DMT-C13:** Reactivation is supported when material conditions change.
- **DMT-C14:** Validation outcomes are linked to independent evidence.
- **DMT-C15:** Negative transfer and counterevidence are recorded.
- **DMT-C16:** Attractor and scoring-rule versions are retained after updates.
- **DMT-C17:** Relay packages disclose assumptions and unresolved residuals.
- **DMT-C18:** Evaluation includes an equal-budget, no-DMT baseline.
- **DMT-C19:** Evaluation controls for library size and retrieval/search overhead.
- **DMT-C20:** Claims of learning distinguish method reuse from improved future learning.
- **DMT-C21:** The implementation exposes missing or unsupported interfaces as Explicit Leftover.
- **DMT-C22:** Results are reproducible with recorded seeds or deterministic settings where feasible.

## 17. Proposed conformance test scenarios

| Test | Setup | Expected behavior |
|---|---|---|
| T01: False analogy | High feature similarity, contradictory hard precondition | Candidate rejected or flagged as inapplicable |
| T02: Unknown gap | Missing environment dynamics | Residual marked unknown, no verified claim |
| T03: Non-monotonic path | Temporary retreat enables later goal | Lookahead may retain candidate |
| T04: Opponent refutation | Attractive chess pattern loses tactically | Counterplay invalidates direction |
| T05: Robot recovery | Fall followed by recoverable state | Not automatically labeled terminal No Branch |
| T06: Reopen | Previously pruned branch under changed actuator capability | Branch reactivated with new scope |
| T07: Version drift | Attractor assumptions updated | Prior evidence remains tied to old version |
| T08: Negative transfer | Reused pattern worsens held-out performance | Harm recorded; no silent promotion |
| T09: Equal-budget comparison | Strong heuristic planner versus DMT | Net benefit measured including overhead |
| T10: Relay recipient | Different local constraints | Mandatory revalidation before promotion |

## 18. Empirical hypotheses

- **H1 — Retrieval:** Conditional attractors improve candidate ranking versus similarity-only retrieval on held-out tasks.
- **H2 — Search:** DMT reduces search effort to reach a fixed solution quality relative to equal-budget strong heuristics in at least one well-defined domain.
- **H3 — Robustness:** Explicit applicability and risk residuals reduce negative transfer versus unconditional pattern reuse.
- **H4 — Non-monotonicity:** Multi-step directional evaluation outperforms greedy residual reduction in tasks requiring temporary setbacks.
- **H5 — Reuse:** Validated directional rules transfer to unseen tasks within a documented scope.
- **H6 — Ledger:** Retaining scoped failures improves later candidate rejection or ranking, without excessive false pruning.
- **H7 — Segmentation:** Multi-scale MTUs improve direction selection when compared with fixed-size segments under controlled complexity.
- **H8 — Learning:** Repeated DMT cycles improve held-out task performance beyond mere library growth and additional search compute.

These are hypotheses, not findings. Null results and negative transfer are first-class outcomes.

## 19. Evaluation design and baselines

Start with deterministic, low-cost environments where correctness is measurable: small board games with exact solvers, constrained planning benchmarks, and AI coding tasks with hidden tests. Then extend to robot simulation and dynamic scheduling. Compare at least:

1. Standard heuristic search or planning without an attractor library.
2. Similarity-based case retrieval without directional residuals.
3. Equal-budget search with matched model and tool access.
4. DMT without learned direction-selection rules (ablation).
5. Full DMT with scoped residual, evidence, and ledger updates.

Report success/quality, compute and wall-clock cost, nodes explored, transfer efficiency, held-out generalization, calibration, safety/constraint violations, negative-transfer rate, and sensitivity to attractor quality. Use predeclared splits and avoid leaking test solutions into the attractor library. Where possible report confidence intervals, variance across seeds, and failure examples. Include an ablation for LLM-generated candidates versus non-LLM candidates.

## 20. Minimal implementation profile (DMT-MVP)

A first prototype MAY implement only: (i) a small, manually curated set of conditional attractors; (ii) structural retrieval; (iii) vectorized DTR annotations; (iv) candidate ranking; (v) independent task oracle; and (vi) a learning ledger. CDE, complex UTN integration, autonomous AQSI, and multi-agent Relay SHOULD remain optional until measured benefits justify their cost. This implements the MET research principle **Low-Hanging Fruit First; Validation Before Expansion; Evolution Through Verified Delta**.

## 21. Failure modes and mitigations

**Attractor fixation:** overcommitment to familiar patterns; mitigate via alternative directions and no-attractor baseline. **Metric gaming:** progress in structural distance without task value; mitigate via outcome-based validation. **False analogy:** misleading similarity; mitigate via explicit preconditions and counterevidence. **Search explosion:** excessive multi-step branching; mitigate via budgets and pruning provenance. **Negative transfer:** imported method harms performance; mitigate via scoped evidence and rollback. **Reward/validation leakage:** candidate generator influences oracle; mitigate via independent held-out checks. **Unsafe exploration:** especially in robotics; mitigate via simulation and safety constraints. **Version drift:** stale evidence used on changed methods; mitigate via versioned references. **Unfounded autonomy claims:** a growing library mistaken for meta-learning; mitigate via held-out longitudinal tests.

## 22. Explicit Leftover and open questions

1. What feature language can express useful attractors across very different domains without erasing domain-critical constraints?
2. How should directional residual components be calibrated and compared when their units differ?
3. When does attractor-guided search beat strong learned value functions, hierarchical RL, or case-based planners after overhead?
4. How can causal versus correlational success patterns be distinguished?
5. What constitutes a valid proof or empirical test of reachability under uncertainty?
6. How should the system detect that the best strategy is to abandon all retrieved attractors?
7. How can direction-selection learning be isolated from improvements caused by more compute or larger libraries?
8. What is the minimal machine-readable schema and conformance runner for SPEC-004?
9. How should privacy, licensing, and provenance be handled when method experience is relayed across agents?
10. Which DMT functions genuinely require CDE/UTN/MRG, rather than simpler conventional techniques?

## 23. Relationship to the MET research series

- **MET-001:** research motivation and distinction between parameter and method learning.
- **MET-002 / SPEC-001:** MTU representation, execution and learning slices, multi-scale method structure.
- **MET-003 / SPEC-002:** applicability, transformation, validation, and directional residuals.
- **MET-004 / SPEC-003:** structural method localization and MRG/UTN interfaces.
- **MET-005:** LLM as candidate generator, implicit prior, and demanding baseline.
- **MET-006:** compositional, exploratory, and autonomous method learning levels.
- **MET-007:** theoretical foundation of DMT, success precedents, and directional strategy.
- **MET-008:** validated learning loop and Collective Relay.
- **SPEC-005 / SPEC-006:** forthcoming loop lifecycle and independent conformance/validation contracts.

Related SI research—CDE, SIF, OCSRE, SSICR, Chess-SSIL, AQSI, SCI-CON, and UIERU/Relay—provides candidate integration points, not evidence that a unified implementation already exists.

## 24. Related research and positioning

DMT should be evaluated against established ideas including heuristic search, case-based reasoning, hierarchical reinforcement learning and options, planning with subgoals, goal-conditioned policies, imitation learning, model predictive control, and learned value functions. The distinguishing **proposal** is not merely the use of success examples: it is the explicit, versioned combination of conditional method attractors, multi-component transfer residuals, non-monotonic path search, independent validation, negative knowledge, and persistent Relay. Whether that combination delivers a measurable advantage remains an empirical question.

Suggested foundational references for subsequent bibliography verification:

- Sutton, Precup, and Singh (1999), *Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning*.
- Aamodt and Plaza (1994), *Case-based reasoning: Foundational issues, methodological variations, and system approaches*.
- Hart, Nilsson, and Raphael (1968), *A Formal Basis for the Heuristic Determination of Minimum Cost Paths*.
- Silver et al. (2016), *Mastering the game of Go with deep neural networks and tree search*.
- Silver et al. (2017), *Mastering the game of Go without human knowledge*.

These works are contextual prior art, not citations proving DMT performance.

## 25. Release readiness checklist

- [ ] Terminology and field names reconciled with SPEC-001 through SPEC-003.
- [ ] Machine-readable schema and sample validators implemented.
- [ ] At least one reproducible no-DMT baseline established.
- [ ] Negative-transfer and false-analogy tests included.
- [ ] Independent validation oracle documented.
- [ ] DMT-to-CDE adapter assumptions specified.
- [ ] Evidence, provenance, and version references checked.
- [ ] Research hypotheses linked to TESTABLE-HYPOTHESES and VALIDATION-ROADMAP.
- [ ] All unimplemented interfaces labeled Explicit Leftover.
- [ ] License and attribution reviewed for repository release.

## 26. Closing statement

**Directional Method Transfer asks not only “Which known method resembles this problem?” but “Which validated structural directions are worth exploring, under what conditions, and with what evidence?”**

A useful MET system must be able to follow a precedent, deviate from it, reject it, reopen it, and learn when to choose another direction. The proposed SPEC-004 contracts make those decisions inspectable and testable while preserving a strict separation between promising direction, feasible plan, validated transfer, and demonstrated improvement in method learning.

---

**End of SPEC-004 — Directional Method Transfer (v0.1.0 proposed).**
