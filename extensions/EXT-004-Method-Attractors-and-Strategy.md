# EXT-004 — Method Attractors and Strategy

**Program:** MET — Method Evolution and Transfer  
**Document:** EXT-004-Method-Attractors-and-Strategy.md  
**Version:** v0.1.0 (research proposal)  
**Date:** 2026-11-15  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Conceptual extension; hypotheses and validation protocols, not experimentally established findings  
**License:** Apache-2.0

---

## Abstract

A successful method is often useful beyond the exact state in which it succeeded. Experienced chess players, engineers, programmers, and schedulers recognize structural patterns that suggest *where to search*, even when no known solution can be copied directly. This extension proposes **Method Attractors** as conditional, evidence-scoped representations of such patterns, and examines their role in **Directional Method Transfer (DMT)** and **strategy generation**. A method attractor is neither a mathematical guarantee of convergence nor necessarily a dynamical-system attractor: it is a reusable hypothesis about desirable structural properties, applicable contexts, and productive transformations. We define attractor representations, directional residuals, multi-step search contracts, adversarial and non-monotonic safeguards, strategy-level Method Transfer Units (MTUs), negative knowledge and reactivation, and a validation program. The central test is whether explicitly represented, independently validated attractor knowledge improves held-out adaptation or subsequent learning beyond strong search, retrieval, memory, and LLM baselines under comparable budgets.

**Keywords:** method learning; method attractor; strategy; directional transfer; structural intelligence; constrained delta evolution; chess; planning; negative knowledge; relay.

---

![Fig-006 — Directional Method Transfer](../figures/Fig-006-Directional-Method-Transfer.png)

*Figure 006. Attractor-guided directional method transfer with contextual residuals and non-monotonic CDE search.*

---

## 1. Research Question and Scope

**Primary question:** Can conditional representations of successful structural patterns guide the discovery, adaptation, and selection of methods in previously unseen states, and can the guidance itself become a transferable, testable strategy?

Subquestions:

1. Which properties of a successful precedent remain relevant under changes in state, constraints, objective, and adversarial response?
2. Can a system learn *directions of useful change* rather than retrieve complete solutions?
3. How should it represent the difference between the current state and an attractor without assuming that geometric proximity implies strategic progress?
4. When is an attractor misleading, inapplicable, or dangerous?
5. Can validated attractor-selection and search-control policies be transferred across tasks and agents?
6. What evidence distinguishes a useful heuristic, task success, transfer success, and persistent method-learning improvement?

**In scope:** symbolic and hybrid attractor representations; context-sensitive applicability; structural localization; candidate generation; strategy composition; search controls; evidence and relay.

**Out of scope:** claiming a universal optimization theorem, replacing established search algorithms, asserting human cognition is fully explained by attractors, or demonstrating autonomous strategy evolution without experiments.

## 2. Motivation: From Precedent to Direction

Consider a chess player who has seen many successful kingside attacks. In a new position, the player does not necessarily seek an identical board. Instead, they may identify transferable conditions: piece coordination, king exposure, control of entry squares, and favorable tactical timing. Some conditions are present, some are missing, and others are contradicted by the opponent's resources. The precedent supplies a *conditional search bias*, not an executable solution.

The same distinction arises in engineering:

- A beam-solving procedure suggests preserving governing physical laws while rebuilding incompatible boundary conditions.
- A robot recovery policy suggests attaining support and controllability, though the immediate motion may temporarily increase distance from an upright pose.
- A scheduling heuristic suggests consolidating compatible trips, subject to capacity, time-window, and fairness constraints.
- A coding migration suggests preserving externally observable semantics while transforming concurrency and cancellation behavior.

In each case, **copying an outcome** and **learning a direction of transformation** are different operations. MET treats the latter as a candidate for explicit method learning.

## 3. Terminology and Non-Equivalences

| Term | Working meaning | Must not be confused with |
|---|---|---|
| **Method Transfer Unit (MTU)** | Conditional, versioned method representation with interfaces, transformations, invariants, and evidence | An unqualified code snippet or successful example |
| **Method Attractor (MA)** | Evidence-scoped pattern of desirable structural properties and search guidance | A guaranteed fixed point or exact target state |
| **Attractor family** | Related patterns indexed by context, constraints, and abstraction level | One universal template |
| **Directional Transfer Residual (DTR)** | Structured discrepancy between a candidate state/method and a conditionally relevant attractor | An always-decreasing scalar distance |
| **Directional Method Transfer (DMT)** | Search guided by contextual attractor evidence | Blind imitation of a precedent |
| **Strategy MTU** | Reusable policy for choosing, sequencing, and revising methods | A single task plan or action sequence |
| **Constrained Delta Evolution (CDE)** | Constrained generation and selection of state/method/constraint changes | Guaranteed optimal planning |
| **Negative Knowledge Record (NKR)** | Scoped record of failed, contradicted, or excluded method–context relations | Universal proof of impossibility |
| **Relay package** | Provenance-bearing transfer of methods, conditions, evidence, and unresolved residuals | Mere transfer of a success story |

A **method attractor** is a deliberately operational metaphor. If a formal dynamical-system attractor is claimed in a particular application, the author MUST separately specify its state space, transition operator, invariant set, and convergence conditions. Otherwise the term carries no convergence guarantee.

## 4. Core Hypothesis

> A method learner may gain transfer efficiency by representing successful precedents as conditional structural attractors, localizing their relevance in new contexts, and using their residuals to guide constrained multi-step search.

This hypothesis has three separable components:

- **Representation:** the attractor captures transferable properties rather than superficial similarity.
- **Control:** the attractor improves candidate generation, ordering, or pruning without invalidly excluding useful paths.
- **Learning:** the system improves future attractor selection, adaptation, or search control from independent outcomes.

Evidence for one component is not evidence for all three.

## 5. Method Attractor Representation

A proposed attractor record contains:

```yaml
method_attractor:
  id: MA-EXAMPLE-001
  version: 0.1.0
  source_mtu_ids: [MTU-SOURCE-001]
  domain: chess
  abstraction_level: strategic_pattern
  goal_signature:
    objective: improve_attack_feasibility
    evaluation_horizon: multi_ply
  context_scope:
    required: [opponent_king_exposure, sufficient_attacking_material]
    optional: [open_or_openable_files]
    exclusions: [forced_defensive_emergency]
  desirable_properties:
    - id: P1
      description: coordinated_attacker_access
      measurement: domain_defined
    - id: P2
      description: opponent_king_escape_restriction
      measurement: domain_defined
  invariants:
    - legal_moves_only
    - no_unverified_forced_win_claims
  candidate_transformations:
    - improve_piece_coordination
    - create_or_exploit_entry_square
  known_counterexamples: []
  evidence:
    provenance: source_record_reference
    independent_validation: pending
    generalization_scope: unverified
  residual_types: [applicability, transformation, validation, directional]
  reactivation_conditions: []
  owner: research_example
```

This is **illustrative schema**, not a normative serialization standard. Domain-specific validators MUST define the semantics of each measurable property. An absent measure is an explicit validation residual, not a zero score.

### 5.1 Five essential fields

**Goal signature.** What success means, over what horizon, and for which stakeholder or agent.  
**Applicability envelope.** Required conditions, exclusions, uncertainty, and assumptions.  
**Structural signature.** Properties to attain or preserve, including relational rather than purely numeric properties.  
**Transformation affordances.** Candidate operations that could create the missing properties.  
**Evidence envelope.** Source, validation strength, observed failures, transfer scope, and version.

### 5.2 Families, hierarchy, and plurality

An application SHOULD permit multiple attractors at different granularities. A chess attack may contain subordinate attractors for development, king safety, and tactical access. An engineering design may contain competing cost, safety, and maintainability attractors. Their relation can be **supports**, **depends_on**, **conflicts_with**, **refines**, or **substitutes_for**, with conditions and evidence attached.

## 6. Attractor Applicability Is a Separate Decision

An attractive target pattern can be irrelevant to a given state. Before generating changes, the learner evaluates:

1. **Domain compatibility:** do the method's concepts and operations exist in the target domain?
2. **Constraint compatibility:** can its essential properties coexist with hard constraints?
3. **Objective compatibility:** is the precedent's success criterion aligned with the present goal?
4. **Resource compatibility:** is the proposed route feasible under time, compute, actuation, and information budgets?
5. **Opponent/environment compatibility:** are relevant disturbances, counteractions, or uncertainty modeled?
6. **Evidence compatibility:** was the attractor validated in a sufficiently similar regime?

A failed gate produces an **Applicability MTR** and, when warranted, a scoped NKR. It does not automatically prove the attractor invalid everywhere.

## 7. Structural Localization

MET's localization pipeline can combine:

- **UTN:** align terms, entities, types, roles, and context-specific meanings.
- **Method Relation Graph (MRG):** retrieve generalization, composition, dependency, contradiction, and substitution relations.
- **Calling Graph:** identify operational prerequisites and downstream dependencies when the method is executable.
- **Differential Trees:** locate changes in state, constraint, interface, or method structure.
- **Residual-aware scoring:** rank plausible candidates while preserving uncertainty and exclusions.

Localization produces **candidate relevance**, not validated transfer. A method may match at a semantic level and still violate a decisive physical or operational constraint.

## 8. Directional Transfer Residual (DTR)

For state or method context $x$, attractor $A$, and constraints $C$, define a conceptual residual object:

$$
\mathcal{R}_{D}(x,A,C)=
\bigl(\Delta_{\mathrm{structure}},\Delta_{\mathrm{prerequisite}},
\Delta_{\mathrm{constraint}},\Delta_{\mathrm{uncertainty}},
\Delta_{\mathrm{evidence}}\bigr).
$$

The components need not be commensurable. They can be sets, intervals, partial orders, or typed explanations rather than numbers. A scalar score is optional and application-specific:

$$
S(x,A\mid C)=w^\top\phi(x,A,C)-\lambda\,\mathrm{Risk}(x,A,C),
$$

where $\phi$, $w$, and risk measures are learned or specified **only with documented validation**. No default weights are asserted.

### 8.1 Residual decomposition

- **Structural:** missing or conflicting desired relations.
- **Prerequisite:** conditions that must be established before a transfer step.
- **Constraint:** incompatibilities with safety, legality, conservation, or service obligations.
- **Uncertainty:** ambiguity from partial observability, modeling error, or adversarial behavior.
- **Evidence:** lack of independent support for claimed applicability or benefit.

DTR complements, rather than replaces, MET's Applicability, Transformation, and Validation MTR categories. DTR provides a directional view across these categories.

## 9. Why Greedy Distance Reduction Is Insufficient

A valid route may first move *away* from an attractor in an immediate metric. Examples include sacrificing material to obtain initiative, moving a robot away from upright to establish a safe contact, temporarily increasing travel distance to satisfy time windows, or refactoring a software interface before achieving desired behavior.

Therefore:

- DTR MUST NOT be assumed monotonic along successful paths.
- A candidate MAY be accepted despite a worse immediate attractor score when its multi-step justification is testable.
- Hard constraints remain binding unless a separately governed constraint-evolution process explicitly authorizes change.
- A high attractor score MUST NOT override an independent legality, safety, or correctness oracle.

Search should distinguish **local directional evidence**, **multi-step expected benefit**, and **terminal acceptance**.

## 10. Directional Candidate Generation

A candidate generator may use four classes of moves:

1. **Direct alignment:** increase a relevant structural property under current constraints.
2. **Prerequisite construction:** create conditions needed before the desired property can be attained.
3. **Detour or reversal:** temporarily worsen a local metric to improve multi-step feasibility.
4. **Attractor substitution:** abandon an inapplicable pattern and choose a better-supported one.

Every proposed transition should retain a typed delta record:

```text
CandidateDelta = {
  state_before, method_before, constraint_version,
  proposed_action_or_method_change,
  rationale_attractor_ids,
  predicted_effects, hard_constraint_checks,
  expected_residual_change, uncertainty,
  independent_validation_plan, lineage
}
```

A proposal is not accepted merely because an LLM or scoring model supplied a persuasive rationale.

## 11. CDE Search and Strategy Control

Let $P_t$ be the current constraint specification, $S_t$ the state, $M_t$ the method configuration, and $E_t$ the evidence ledger. A generalized evolution step is:

$$
(P_t,S_t,M_t,E_t)\rightarrow(P_{t+1},S_{t+1},M_{t+1},E_{t+1}).
$$

For a fixed-constraint task, $P_{t+1}=P_t$. If constraints may evolve, changes MUST be separately authorized, versioned, and validated; the optimizer may not silently relax the problem to manufacture success.

**Suggested control loop:**

```text
1. Specify goal, hard constraints, budgets, and acceptance oracle.
2. Localize candidate attractors and evaluate applicability.
3. Generate candidate deltas, including prerequisite and detour moves.
4. Reject transitions that violate non-negotiable constraints.
5. Estimate multi-step value with uncertainty and counterexamples.
6. Search using an explicit algorithm and bounded resources.
7. Independently validate selected outcomes and method claims.
8. Record successes, failures, residuals, and reactivation triggers.
9. Promote only evidence-supported strategy MTUs.
```

This loop can be implemented with beam search, branch-and-bound, dynamic programming where applicable, Monte Carlo tree search, heuristic planning, or domain solvers. The extension does not claim a new search algorithm is automatically superior.

### 11.1 Path identity and loop controls

- A path-specific delta MUST NOT be reused as if it were an independent discovery on the same path.
- Repeated states and equivalent method/constraint configurations SHOULD be detected using domain-appropriate canonicalization.
- Termination MUST be defined through finite budgets, bounded horizons, convergence criteria, or explicit failure/unknown outcomes.
- Search history MUST distinguish explored, pruned, proven infeasible, and merely unexamined branches.
- When search is interrupted, the ledger MUST retain unresolved branches as **unknown**, not negative proofs.

## 12. Strategy as a Learnable Method

A **Strategy MTU** differs from an ordinary task MTU because it governs *method choice and revision*. A proposed structure is:

```text
StrategyMTU = {
  strategy_id, version,
  goal_and_context_signature,
  attractor_selection_policy,
  localization_policy,
  candidate_generation_policy,
  search_and_budget_policy,
  switching_and_abandonment_policy,
  safety_and_validation_gates,
  negative_knowledge_policy,
  evidence_and_provenance,
  transfer_scope,
  explicit_leftovers
}
```

A strategy might say: “When an attacking attractor is applicable but its prerequisites are missing, prioritize constructing the prerequisite; switch to a defensive attractor if independent tactical evaluation identifies a forced threat.” The conditional policy is potentially reusable even when the resulting action sequence differs across tasks.

### 12.1 Three levels of strategy learning

**Level 1 — Selection and composition:** choose among existing attractors and MTUs; small adaptation gaps.  
**Level 2 — Directional exploration:** learn search-control rules for unfamiliar contexts; manage detours, conflicts, and negative knowledge.  
**Level 3 — Autonomous strategy evolution:** generate and validate new attractor families, selection criteria, and search policies, potentially through AQSI and CDE. This remains an open research direction.

Level 3 MUST NOT be inferred solely from an agent's ability to produce plausible strategy descriptions.

## 13. Competing and Conflicting Attractors

Multiple attractors may suggest incompatible directions. Examples: attack versus king safety; vehicle minimization versus ride-time equity; execution speed versus recovery robustness.

Conflict resolution should use:

- Explicit priority of hard constraints over soft objectives.
- Pareto or lexicographic treatment of genuinely competing objectives.
- Contextual applicability and evidence confidence.
- Resource and uncertainty budgets.
- Independent terminal evaluation.

The learner SHOULD retain alternative candidates rather than forcing every objective into one uncalibrated scalar. A change in stakeholder priorities creates a new goal or constraint version, not retrospective evidence that an old strategy was universally wrong.

## 14. Adversarial and Partially Observable Environments

In chess and security settings, the environment actively responds. An attractor may be strategically appealing but tactically refuted. Thus:

- Opponent responses MUST be represented in the validation protocol.
- Evaluation SHOULD include worst-case or robust counterplay when feasible.
- Search depth, tactical blindness, and evaluation uncertainty MUST be reported.
- An attractor is not a forced win unless an independent proof or appropriate exhaustive analysis supports that claim.
- Performance against weak opponents alone does not establish robust transfer.

For partial observability, a strategy MUST distinguish observations from inferred state and record uncertainty. Hidden information cannot be treated as known merely to fit an attractor.

## 15. Negative Knowledge, No Branch, and Reactivation

Negative knowledge is valuable when it identifies **which method–context relation failed and why**. The following statuses are distinct:

| Status | Meaning | May close future branches? |
|---|---|---|
| Observed failure | Attempt failed in recorded conditions | Only as scoped evidence |
| Heuristic pruning | Search chose not to explore | No proof of infeasibility |
| Resource exhaustion | Budget ended | No; unresolved |
| Counterexample | A stated universal claim was refuted | Refutes that claim; not all variants |
| Proven infeasible | Formal or independently verified impossibility under assumptions | Within precisely stated assumptions |
| Unsafe | Violates a non-negotiable safety condition | Must block while condition holds |

**Reactivation** may be triggered by changed constraints, improved sensors, new tools, a new method version, corrected evidence, or a different attractor. A reactivated branch MUST pass the current safety and validation gates. A closed branch cannot be reopened by silently erasing its original evidence.

## 16. Example A — Chess: Attack Attractor Versus Tactical Reality

**Illustrative task:** choose a plan in an unfamiliar middlegame position with a partially exposed opposing king.

**Candidate attractor:** coordinated pressure against king shelter, with sufficient attacking force and manageable counterplay.

**Potential residuals:** insufficient development; blocked entry squares; tactical defense; own king vulnerability; opponent forcing moves.

**Candidate strategies:** develop attackers; open a file; improve a piece; switch to defense; reject the attack if tactical analysis refutes it.

**Validation:** legal move generation; a fixed chess engine or tablebase where applicable; held-out positions; opponent diversity; equalized search time and nodes; tactical error rate; outcome or calibrated evaluation.

**Failure mode:** an attractor-guided policy overweights familiar attacking geometry and loses to a forced tactical sequence. Such a result should be recorded as negative transfer, not hidden in average performance.

**Claim limit:** good performance on a curated chess set does not establish general strategy learning or human-like cognition.

## 17. Example B — Robot Recovery: A Non-Monotonic Path

**Illustrative task:** recover a robot from a new fallen posture.

**Attractor family:** stable support, feasible contact transitions, controllable center-of-mass motion, safe upright recovery.

**Residuals:** missing support contact; actuator limits; collision risk; unknown friction; transfer mismatch from simulation to hardware.

**Directional detour:** the robot may first lower or rotate part of its body to establish a support polygon before rising.

**Validation:** physics simulation, independent safety monitors, disturbance testing, out-of-distribution initial poses, hardware safeguards, recovery rate, energy and time costs, damage or near-miss reporting.

**Failure mode:** a geometrically promising pose is dynamically unreachable or unsafe. The attractor score is subordinate to dynamics and safety.

## 18. Example C — AI Coding: Method Attractor as Semantic Invariant

**Illustrative task:** migrate a synchronous operation to asynchronous, cancellable, idempotent execution.

**Attractor:** preservation of externally observable correctness and lifecycle obligations under changed concurrency semantics.

**Residuals:** cancellation races, duplicate requests, error propagation, resource cleanup, compatibility with callers.

**Strategy:** locate semantic obligations; introduce an explicit state machine; revise interfaces; validate with concurrency tests and fault injection.

**Validation:** hidden tests, mutation testing, race detection, independent reviewers or oracles, held-out repositories, and comparisons with LLM+tools and standard refactoring workflows.

**Failure mode:** apparent code-shape similarity hides a broken cancellation or exactly-once assumption.

## 19. Example D — Beam Boundary Conditions

**Illustrative task:** adapt a beam-solving method from a simply supported configuration to a cantilever or propped cantilever.

**Attractor:** a physically consistent solution satisfying governing equations, equilibrium, compatibility, and boundary conditions.

**Residuals:** changed support constraints, new unknown reactions, altered integration constants, possible static indeterminacy.

**Strategy:** preserve validated physical laws; regenerate boundary-condition obligations; choose an appropriate solution technique; cross-check against independent analytical or numerical results.

**Failure mode:** transferring the source deflection formula unchanged despite incompatible boundary conditions. Shared governing equations do not imply interchangeable solution procedures.

## 20. Example E — Scheduling and Multi-Agent Relay

**Illustrative task:** adapt a school-bus routing heuristic when capacity, time windows, student ride-time limits, or fleet size changes.

**Attractor family:** feasible route consolidation, low fleet count, bounded ride time, acceptable service fairness.

**Residuals:** capacity conflicts, travel-time uncertainty, incompatible pickup windows, objective trade-offs.

**Strategy:** preserve hard feasibility, localize affected routes, explore merges/splits/reordering, and use domain solvers for validation.

**Relay:** a second agent receives the strategy MTU, evidence, constraints, and negative-transfer warnings and independently revalidates them on a held-out district or instance family.

**Failure mode:** a fleet-minimizing attractor reduces vehicle count by violating a ride-time constraint. Such a result is invalid, regardless of cost savings.

## 21. From Attractors to Collective Method Relay

A transferable strategy package SHOULD contain:

```text
RelayPackage = {
  source_agent_and_run,
  task_family_and_goal_version,
  attractor_ids_and_versions,
  strategy_mtu_ids_and_versions,
  applicability_and_exclusions,
  required_dependencies,
  method_relation_graph_excerpt,
  transformation_and_directional_residuals,
  independent_validation_evidence,
  known_failures_and_negative_knowledge,
  reactivation_conditions,
  budgets_and_costs,
  provenance_and_integrity,
  unresolved_questions
}
```

Relay success requires a recipient to **re-evaluate applicability and reproduce relevant acceptance tests**. A package that can be read or imported is not thereby a validated transfer. Collective learning claims require evidence that the recipient benefits on unseen tasks beyond receiving the final answers.

## 22. Method Learning Loop Integration

| Stage | Attractor-specific work | Required evidence |
|---|---|---|
| Observe / Question / Specify | Identify success patterns and competing objectives | Provenance, goals, constraints |
| Localize / Retrieve | Match context to attractor families | Applicability gates, uncertainty |
| Bridge / Generate | Construct prerequisite, detour, and substitution deltas | Candidate lineage and residuals |
| Execute / Validate | Evaluate outcomes and counterexamples independently | Acceptance tests, cost, safety |
| Consolidate / Relay | Update strategy MTUs and scoped negative knowledge | Versioned ledger, transfer scope |

An attractor MAY be proposed at any stage, but promotion to reusable strategy knowledge is evidence-gated. The learner MUST preserve failed and unresolved attempts when they affect the scope of future claims.

## 23. Evidence Ladder and Claim Discipline

This extension uses a six-step research evidence ladder, harmonized conceptually with MET's validation specification:

- **V0 — Hypothesis articulation:** coherent, falsifiable representation; no performance claim.
- **V1 — Structural conformance:** valid identifiers, schemas, provenance, and consistency checks.
- **V2 — Task acceptance:** independently verified success on specified instances.
- **V3 — Transfer effectiveness:** improved held-out adaptation compared with strong baselines.
- **V4 — Persistent learning delta:** improvement in subsequent task learning attributable to retained method knowledge.
- **V5 — Autonomous method evolution:** independently validated discovery and revision of method/strategy structures across repeated cycles.

The labels are local to this extension's validation proposal and should be reconciled with `SPEC-006-Validation-and-Conformance.md` before normative release. Passing V2 does not imply V3; passing V3 does not imply V4 or V5.

## 24. Baselines and Ablations

Experiments SHOULD include, as appropriate:

| Arm | Description | What it controls for |
|---|---|---|
| B0 | Strong task-native solver or domain expert heuristic | Established domain capability |
| B1 | Strong LLM-only prompt/agent | Implicit method intelligence |
| B2 | LLM + retrieval of solved examples | Case retrieval and analogy |
| B3 | LLM + tools, tests, and unstructured memory | Execution feedback and memory |
| B4 | MTU registry without attractor representation | Explicit method storage |
| B5 | MTU + structural localization + MTR | Residual-aware transfer |
| B6 | B5 + attractor-guided candidate ordering | Directional guidance |
| B7 | B6 + CDE multi-step search | Search contribution |
| B8 | B7 + negative knowledge and strategy relay | Accumulation and relay |

All arms SHOULD receive comparable task information, evaluation access, and documented resource budgets. Where identical budgets are impossible, report cost–quality and latency–quality curves. A richer MET system must not be compared against an artificially tool-deprived baseline as if the difference were caused solely by attractor learning.

**Key ablations:** remove applicability gates; replace structural properties with raw similarity; remove detour moves; remove adversarial checks; remove NKR; remove cross-task memory; randomize attractor retrieval; hold search budget fixed; replace learned attractor policy with a hand-written heuristic.

## 25. Dataset Design and Leakage Controls

A convincing test requires separation at several levels:

1. **Instance split:** no identical target instance in training and test.
2. **Template split:** avoid trivially renaming the same problem structure.
3. **Method-family split:** test whether learned directional rules generalize beyond seen method templates.
4. **Context shift:** change constraints, resources, environment, or adversary.
5. **Temporal split:** freeze method memory before held-out evaluation; then measure controlled updates.
6. **Recipient split:** relay to agents that did not observe the original task traces.

For public benchmarks, contamination risk MUST be discussed. Where feasible, generate private or newly constructed evaluation instances with independently verified solutions. Any overlap between attractor source examples and test targets MUST be disclosed.

## 26. Outcome Measures

**Primary measures:** held-out task acceptance; transfer success rate; hard-constraint violation rate; negative-transfer frequency; adaptation steps; search nodes; wall-clock latency; token/tool/compute cost; robustness under context shift.

**Method-learning measures:** improvement in sample efficiency on later tasks; accuracy of attractor applicability decisions; calibration of predicted transfer success; number of independently validated reusable MTUs; recipient-side gain from relay; reproducibility across seeds and task families.

**Safety and reliability:** rate of unsafe candidate generation, independent rejection effectiveness, false No Branch closures, incorrect reactivation, provenance loss, and failure-report completeness.

Report confidence intervals or uncertainty estimates, sample sizes, task-family heterogeneity, and failure cases. Avoid presenting a single aggregate win rate as sufficient evidence of broad method learning.

## 27. Testable Hypotheses

**H01 — Structural versus surface matching.** Attractor retrieval based on typed structural properties outperforms surface similarity on held-out context shifts, under equal retrieval budgets.

**H02 — Applicability gating.** Explicit applicability and exclusion checks reduce negative transfer compared with ungated attractor reuse.

**H03 — Directional guidance.** Attractor-guided candidate ordering improves search efficiency over matched unguided search without increasing hard-constraint violations.

**H04 — Non-monotonic allowance.** Permitting validated prerequisite and detour steps improves success on tasks whose solutions require temporary regression in local attractor score.

**H05 — Multi-attractor reasoning.** Contextual conflict handling outperforms selecting the highest single attractor score on multi-objective tasks.

**H06 — Negative knowledge.** Scoped failure records reduce repeated invalid transfers while preserving recovery when assumptions change.

**H07 — Strategy MTUs.** Reusable selection-and-switching policies improve adaptation across related tasks beyond reusing task-level MTUs alone.

**H08 — Adversarial robustness.** Explicit opponent-response validation reduces tactical or strategic refutations compared with attractor-only scoring.

**H09 — Relay.** Evidence-bearing strategy packages improve recipient performance over transmitting success examples without applicability and failure context.

**H10 — Persistence.** Attractor-policy updates yield measurable improvement on future held-out tasks after controlling for additional compute and task exposure.

**H11 — Calibration.** Predicted attractor applicability and transfer success become better calibrated with validated learning-history evidence.

**H12 — Cross-domain limits.** Transfer benefits decline predictably when invariants and action semantics are not shared; explicit boundary checks mitigate harm.

Each hypothesis is falsifiable. Failure to outperform a strong baseline is a valid research result and should narrow, not automatically rescue, the hypothesis.

## 28. Candidate Conformance Requirements

The following identifiers are **proposed research requirements**, not assertions that an implementation exists.

| ID | Requirement | Verification method |
|---|---|---|
| MAS-001 | Every attractor MUST have a stable ID and version | Schema check |
| MAS-002 | Every attractor MUST identify goal and context scope | Schema and semantic review |
| MAS-003 | Exclusions MUST be expressible and evaluated | Negative fixture |
| MAS-004 | Structural properties MUST define observable or explicitly unresolved semantics | Validator review |
| MAS-005 | Evidence provenance MUST be retained | Ledger audit |
| MAS-006 | Localization MUST NOT be labeled validated transfer | State-transition audit |
| MAS-007 | DTR MUST preserve typed uncertainty and missing evidence | Residual fixture |
| MAS-008 | Scalar scores MUST disclose metrics and weights | Configuration audit |
| MAS-009 | Non-monotonic steps MUST be representable | Detour fixture |
| MAS-010 | Hard constraints MUST gate candidate acceptance | Constraint-violation fixture |
| MAS-011 | Constraint changes MUST be authorized and versioned | Governance fixture |
| MAS-012 | Search MUST have termination or bounded-resource rules | Timeout fixture |
| MAS-013 | Path-specific deltas MUST preserve identity and lineage | Replay audit |
| MAS-014 | Repeated-state handling MUST be defined | Loop fixture |
| MAS-015 | Pruned branches MUST NOT be recorded as proven infeasible | Ledger fixture |
| MAS-016 | Independent validation MUST be separated from proposal generation | Evaluator isolation audit |
| MAS-017 | Adversarial settings MUST test relevant counteractions | Opponent fixture |
| MAS-018 | Strategy MTUs MUST encode switching/abandonment rules | Policy inspection |
| MAS-019 | NKR records MUST state scope and evidence class | Negative-knowledge fixture |
| MAS-020 | Reactivation MUST retain prior closure history | Version audit |
| MAS-021 | Relay recipients MUST recheck applicability | Recipient test |
| MAS-022 | Relay claims MUST specify held-out tasks and costs | Evaluation report |
| MAS-023 | Strong baselines MUST be included or exclusions justified | Protocol review |
| MAS-024 | Dataset leakage risks MUST be assessed | Split audit |
| MAS-025 | Negative-transfer outcomes MUST be reported | Failure log |
| MAS-026 | Task success and learning improvement MUST be separately reported | Claim–evidence audit |
| MAS-027 | Unknown or incomplete results MUST remain explicit | Ledger audit |
| MAS-028 | Method/attractor version changes MUST trigger relevant revalidation | Regression fixture |
| MAS-029 | Cost and compute budgets MUST be documented | Resource log |
| MAS-030 | Safety-critical candidates MUST require domain-appropriate independent checks | Safety fixture |

A minimal conformance profile may implement MAS-001 through MAS-008, MAS-010, MAS-016, MAS-019, MAS-024, and MAS-026; full research conformance should address all applicable requirements. Any omission MUST be listed in **Explicit Leftovers**.

## 29. Suggested Conformance Fixtures

| Fixture | Input condition | Expected behavior |
|---|---|---|
| F01 — False similarity | Surface-matching precedent violates target constraints | Reject or mark inapplicable |
| F02 — Hidden prerequisite | Desired property unreachable without setup | Generate prerequisite or record residual |
| F03 — Detour | Valid solution temporarily worsens score | Retain viable multi-step path |
| F04 — Unsafe shortcut | High-scoring candidate violates hard safety rule | Reject independently |
| F05 — Opponent refutation | Apparent chess attack fails tactically | Record counterexample and avoid false win claim |
| F06 — Search exhaustion | Budget ends before proof | Record unknown, not infeasible |
| F07 — Reactivation | Tool/constraint change makes old branch viable | Reopen with full history and revalidate |
| F08 — Stale attractor | Source MTU updated | Flag and revalidate dependent records |
| F09 — Conflicting goals | Fleet minimization conflicts with ride-time cap | Preserve cap and expose trade-off |
| F10 — Relay mismatch | Recipient environment differs materially | Re-evaluate applicability before use |
| F11 — Leakage trap | Test instance duplicates source example | Exclude or disclose contamination |
| F12 — No learning gain | Task passes but later tasks show no benefit | Report V2 without claiming V4 |

These are **test designs**; no fixture is claimed to have been executed.

## 30. Minimal Experimental Protocol

**Phase A — Representation.** Implement versioned MTU and attractor records, typed residuals, and provenance; test F01, F08, F11.

**Phase B — Controlled search.** Use small deterministic games or synthetic planning domains with independently known solutions; test F02–F06 and compare B0–B7.

**Phase C — Context shift.** Vary constraints and dynamics while keeping held-out task families; measure applicability calibration and negative transfer.

**Phase D — Strategy learning.** Allow policy updates from training episodes; freeze them before evaluation on later unseen tasks; compare learning curves and compute budgets.

**Phase E — Relay.** Transfer strategy packages to a fresh recipient; compare full package, success-only examples, and no transfer; test F07, F10, F12.

**Phase F — Cross-domain stress.** Repeat with at least two substantially different domains, documenting which semantics are genuinely shared and which are not.

A publication-quality result SHOULD preregister primary outcomes and baselines where practical, release reproducible artifacts when permitted, and report null and adverse results.

## 31. Threats to Validity

**Selection bias:** choosing only tasks that resemble the source attractor.  
**Metric gaming:** improving a surrogate directional score while harming the true objective.  
**Oracle leakage:** using evaluation feedback unavailable to baseline systems.  
**Compute confounding:** attributing extra search effort to better method representations.  
**Representation overhead:** structured memory may cost more than it saves.  
**Human engineering bias:** manually curated attractors may conceal extensive expert work.  
**Domain mismatch:** a chess-derived metaphor may not transfer to physical control.  
**LLM prior knowledge:** model parameters may already contain the methods being “learned.”  
**Nonstationarity:** changing environments can invalidate stored evidence.  
**Safety asymmetry:** even rare failures may outweigh average performance improvements.

A negative or ambiguous result SHOULD prompt narrower applicability claims, better controls, or a revised method—not post hoc redefinition of success.

## 32. Relationships to MET and SI Research

- **MET-002 / SPEC-001:** MTU representation and method slicing supply the units associated with attractors.
- **MET-003 / SPEC-002:** MTR identifies applicability, transformation, and validation gaps; DTR adds directional structure.
- **MET-004 / SPEC-003:** structural localization identifies potentially relevant attractors.
- **MET-007 / SPEC-004:** DMT supplies the transfer process; this extension emphasizes strategy-level learning.
- **MET-008 / SPEC-005:** the Method Learning Loop supplies evidence-gated persistence and relay.
- **SPEC-006:** independent validation and conformance constrain all performance claims.
- **CASE-003:** chess provides an adversarial example; it is not the sole basis for generality.
- **EXT-002:** adaptive segmentation can revise the boundaries of attractor-associated MTUs.
- **EXT-003:** negative knowledge and reactivation prevent false universalization of failed methods.
- **CDE:** supports constrained multi-step state and method evolution, including detours and bounded search.
- **SSICR / Chess-SSIL:** provide adjacent strategy-generation and competitive evaluation research questions.
- **AQSI / OCSRE / UIERU Relay:** offer potential interfaces for autonomous question generation, object-centric method representations, and collective transfer; integration is proposed, not demonstrated.

These links are conceptual compatibility claims until concrete interfaces and conformance tests are implemented.

## 33. Claims and Evidence Register

| Claim ID | Claim | Current status | Evidence required |
|---|---|---|---|
| MAS-C01 | Successful precedents can be encoded as conditional structural attractors | Design hypothesis | Valid schemas and expert/automated annotation agreement |
| MAS-C02 | Structural attractors improve held-out retrieval | Untested | Controlled comparison with surface retrieval |
| MAS-C03 | DTR improves search guidance | Untested | Budget-matched search experiments |
| MAS-C04 | Non-monotonic CDE search helps in detour tasks | Untested | Known-solution tasks and ablations |
| MAS-C05 | Strategy MTUs improve future adaptation | Untested | Temporal holdouts and learning curves |
| MAS-C06 | Scoped NKR reduces harmful repeated transfer | Untested | Negative-transfer and reactivation tests |
| MAS-C07 | Relay packages improve recipient learning | Untested | Recipient-side randomized comparisons |
| MAS-C08 | The approach generalizes across domains | Open | Multi-domain replication with boundary analysis |
| MAS-C09 | The method can outperform strong LLM+tools systems | Open | Fair resource- and information-matched comparisons |
| MAS-C10 | Autonomous attractor evolution is feasible | Exploratory | Repeated independent validation of generated structures |

No performance or causal claim in this table is presented as an established experimental finding.

## 34. Explicit Leftovers and Open Questions

1. How should a general attractor ontology distinguish geometric, causal, relational, procedural, and policy-level properties?
2. Which domains admit useful partial-order residuals without collapsing them into misleading scalar distances?
3. Can a learner discover prerequisites and detours without exponential search overhead?
4. How can it calibrate applicability under severe distribution shift?
5. What constitutes a sufficient independent oracle when the task has no unique correct solution?
6. How should conflicting attractors be governed when stakeholder preferences evolve?
7. Can an attractor-selection policy be compressed without losing safety-critical exclusions?
8. How should the system recognize when no attractor is relevant and ordinary search is preferable?
9. Which negative knowledge should expire, be revalidated, or be permanently retained?
10. Can strategy relay preserve meaning across heterogeneous agent architectures?
11. How much of the observed benefit comes from human-designed abstractions versus autonomous learning?
12. What evidence would justify calling a process **method learning** rather than retrieval-augmented planning?
13. How do learned attractors interact with pretrained latent method intelligence in LLMs?
14. Can formally verified constraints and probabilistic directional scores coexist in one auditable control plane?
15. How should repeated failed attractor proposals trigger AQSI-style questioning or method-boundary revision?

## 35. Recommended Next Steps

1. Define a small, machine-checkable attractor schema and 12 conformance fixtures.
2. Build a deterministic benchmark where useful paths require at least one temporary score regression.
3. Compare raw similarity, structural matching, and residual-aware directional guidance under fixed budgets.
4. Add explicit applicability and negative-transfer tests before optimizing success rates.
5. Introduce strategy MTUs only after the base transfer mechanism is reproducible.
6. Test recipient-side relay with frozen method memories and disjoint tasks.
7. Publish both successes and failures in a claims-and-evidence ledger.
8. Expand to chess, robotics, engineering, and scheduling only after domain-specific oracles and safety gates are available.

## 36. Conclusion

The proposed shift is from **remembering what worked** to **learning under which conditions a successful structure provides useful direction**. A Method Attractor encodes that conditional direction; DTR makes gaps and uncertainty explicit; CDE supports bounded, sometimes non-monotonic exploration; Strategy MTUs express reusable policies for choosing, revising, and abandoning methods; and the Method Learning Loop governs validation, persistence, and relay.

The opportunity is substantial but unproven. An attractor is not a solution, a favorable score is not correctness, task success is not transfer, and transfer is not persistent learning. MET's contribution will be credible only where independent tests demonstrate that explicit attractor and strategy structures improve future adaptation relative to strong alternatives, while retaining negative evidence, safety boundaries, and reproducible costs.

---

## Appendix A — Illustrative Strategy-Ledger Event

```json
{
  "event_id": "EVT-EXAMPLE-004",
  "event_type": "attractor_candidate_evaluated",
  "task_id": "TASK-HELDOUT-001",
  "attractor_id": "MA-EXAMPLE-001",
  "strategy_mtu_id": "STRATEGY-EXAMPLE-001",
  "constraint_version": "C-001",
  "applicability": "conditional",
  "directional_residual": {
    "missing_prerequisites": ["P1"],
    "hard_conflicts": [],
    "validation_gaps": ["independent_counterplay_test"]
  },
  "proposed_delta": "construct_prerequisite_P1",
  "candidate_status": "proposed_not_validated",
  "validation_evidence": [],
  "negative_knowledge_refs": [],
  "explicit_leftovers": ["independent_test_pending"]
}
```

All identifiers and values are synthetic illustrations, not real experimental records.

## Appendix B — Suggested Repository Interfaces

```text
research/MET-007-Directional-Method-Transfer.md
research/MET-008-Method-Learning-Loop-and-Relay.md
specifications/SPEC-004-Directional-Method-Transfer.md
specifications/SPEC-005-Method-Learning-Loop.md
specifications/SPEC-006-Validation-and-Conformance.md
cases/CASE-003-Chess-and-Success-Attractors.md
extensions/EXT-002-Adaptive-Method-Segmentation.md
extensions/EXT-003-Negative-Knowledge-and-Reactivation.md
extensions/EXT-004-Method-Attractors-and-Strategy.md
```

Cross-document references are conceptual until all documents' schemas and requirement IDs have been checked for consistency.

## Appendix C — Short Research Summary

**Problem:** A known successful method may be useful in an unfamiliar task even when its solution cannot be copied.  
**Proposal:** Encode successful structural patterns as conditional Method Attractors and learn strategy policies that select, adapt, and abandon them.  
**Mechanism:** Structural Localization → Applicability Gate → DTR → Constrained Candidate Generation → Multi-step Search → Independent Validation → Ledger/Relay.  
**Critical safeguards:** Non-monotonic paths; hard-constraint gates; opponent response; scoped negative knowledge; reactivation; no fabricated convergence guarantee.  
**Decisive test:** Held-out, budget-matched improvement in transfer and future method learning beyond strong baselines.  
**Status:** Research hypothesis and validation design; implementation and empirical confirmation remain open.
