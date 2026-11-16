# EXT-002 — Adaptive Method Segmentation

**MET — Method Evolution and Transfer | Extension 002 | v0.1.0**  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Status:** Research proposal; conceptual architecture and proposed experimental protocol, not an implemented or empirically validated system  
**License:** Apache-2.0

---

## Abstract

A transferable method is useful only if its boundaries are appropriate for the task, its state dependencies are explicit, and its evidence survives adaptation. A fixed segmentation of a successful execution trace into steps is often inadequate: an action sequence may conceal a reusable constraint-solving principle; a seemingly atomic skill may require splitting when environmental conditions change; and several small procedures may need to be composed to transfer reliably. **Adaptive Method Segmentation (AMS)** proposes treating the boundaries of Method Transfer Units (MTUs) as revisable hypotheses rather than immutable artifacts. It combines execution slicing, state–constraint slicing, and learning-history slicing with residual-driven refinement, structural localization, independent validation, and versioned Method Relay.

AMS is not claimed to discover an objectively unique or universally optimal decomposition. Its testable proposition is narrower: **under controlled task distributions, evidence-guided segmentation and re-segmentation may improve held-out method transfer, failure localization, and subsequent learning efficiency compared with fixed-size, trace-only, and strong retrieval/tool-augmented baselines, after accounting for segmentation and validation cost.**

**Keywords:** adaptive segmentation; method transfer; MTU; MTR; state constraints; execution slicing; learning-history slicing; CDE; structural localization; method learning; relay; negative transfer.

---

![Fig-003 — Method Transfer Unit and Slicing](../figures/Fig-003-Method-Transfer-Unit-and-Slicing.png)

*Figure 003. Proposed method-transfer-unit structure and three complementary slicing perspectives.*

---

## 1. Research question and scope

**Primary question:** When should a method be treated as one unit, divided into smaller units, or combined with adjacent units, and how can those choices be justified by observable transfer evidence?

Subquestions:

1. Which boundaries follow execution control flow, and which follow changes in invariants, assumptions, or objectives?
2. How can a system distinguish a reusable method from an instance-specific trace fragment?
3. When should transfer residuals trigger a split, merge, parameterization, substitution, or new method proposal?
4. How should the resulting lineage and failed alternatives be preserved for future tasks and recipients?
5. Does adaptive segmentation outperform fixed segmentation under fair evaluation, or merely increase complexity?

**Scope:** computational and embodied tasks for which state, constraints, observations, and outcome checks can be specified sufficiently to support independent validation. The initial proposal targets AI coding, simulated robot recovery, small games, beam calculations, and scheduling. It does not assume a universal symbolic decomposition of all neural cognition.

## 2. Position within MET

MET distinguishes parameter learning, implicit method competence, explicit method representation, conditional transfer, and durable method-learning improvement. AMS addresses the **representation-granularity problem** inside that sequence. A system can possess a strong method but fail to transfer it because the method was packaged at the wrong boundary.

The relevant interfaces are:

- **MTU:** a conditional, versioned procedure with a goal, state interface, assumptions, transformation, invariants, outcomes, evidence, and known limitations.
- **MTR:** a transfer residual covering applicability, transformation, or validation gaps.
- **MRG:** a typed, evidence-scoped graph of method dependencies, composition, generalization, substitution, contradiction, and transfer.
- **UTN / Calling Graph / Differential Trees:** candidate localization and dependency-change analysis, not proof of applicability.
- **CDE:** constrained generation and revision of method structures and state transitions.
- **Method Learning Loop:** observe/specify → localize/retrieve → bridge/generate → execute/validate → consolidate/relay.

AMS modifies candidate MTU boundaries within this loop. It must not bypass validation or silently rewrite a previously validated MTU.

## 3. Why fixed segmentation is insufficient

A source trace can be segmented by time, lines of code, call boundaries, motor actions, or narrative paragraphs. None of these alone guarantees a meaningful transfer unit.

**Over-segmentation:** Many fragments have insufficient context to satisfy preconditions, enforce invariants, or support a useful independent test. Recombination becomes expensive and may introduce new failure modes.

**Under-segmentation:** A monolithic method bundles domain-specific assumptions with reusable principles. A change in one boundary condition can make the whole package appear inapplicable even when most of its reasoning remains valid.

**Misaligned segmentation:** A syntactically coherent function may contain multiple distinct method obligations, while a reusable method may span several functions, agents, or time intervals.

**History-blind segmentation:** A currently successful trace may omit the earlier failed branches that explain why its guard conditions are necessary.

The relevant target is therefore not minimum fragment size or maximum reuse count. It is **validated transfer utility subject to representation, execution, and verification costs**.

## 4. Three complementary segmentation views

### 4.1 Execution slicing (ES)

Segments along observable control and data dependencies: calls, steps, action sequences, input/output interfaces, events, and transaction boundaries. It is especially useful for reconstructing what executed and for creating reproducible traces.

**Strength:** operational clarity. **Limitation:** syntactic proximity is not equivalent to method identity.

### 4.2 State–constraint slicing (SCS)

Segments according to state variables, invariants, preconditions, feasibility regions, boundary conditions, safety envelopes, and acceptance criteria. A slice should state the obligations it preserves and the assumptions it consumes.

**Strength:** helps identify what must change when a target task changes. **Limitation:** constraints may be partially observed, inferred incorrectly, or computationally expensive to validate.

### 4.3 Learning-history slicing (LHS)

Segments the history of attempted methods, revisions, failure causes, hypothesis changes, and evidence accumulation. It records not only *what worked*, but *which alternatives were ruled out under which conditions*.

**Strength:** supports negative knowledge and reactivation. **Limitation:** logged history may be incomplete, biased by exploration policy, or contaminated by hindsight.

### 4.4 Multi-view alignment

A candidate MTU can contain one execution slice, several constraint slices, and references to multiple learning-history episodes. Conversely, one constraint may span several execution slices. AMS should preserve explicit **many-to-many links**, rather than forcing a single partition that erases this structure.

## 5. Formal objects and notation

Let a task episode be $E=(G,S_0,A,O,C,Y,\mathcal{H})$, where $G$ is the goal, $S_0$ the initial state, $A$ the action or transformation trace, $O$ observations, $C$ constraints, $Y$ observed outcome, and $\mathcal{H}$ the available learning history.

A segmentation proposal is a versioned collection

$$
\Sigma = (\mathcal{U},\mathcal{B},\mathcal{R},\mathcal{P}),
$$

where $\mathcal{U}$ is the set of candidate MTUs, $\mathcal{B}$ their boundary definitions, $\mathcal{R}$ typed inter-unit relations, and $\mathcal{P}$ provenance links to source evidence. The units need not be disjoint in their explanatory coverage, but execution ownership and side-effect ownership must be unambiguous when required by a target runtime.

For a candidate unit $u$, define:

$$
u=(id,goal,I,pre,T,inv,post,scope,evidence,version,parents).
$$

Here $I$ is the state interface, $pre$ the preconditions, $T$ the procedure or policy, $inv$ invariants, $post$ postconditions, and $scope$ the tested applicability domain. A neural policy may be referenced by a stable artifact identifier and interface contract; it need not be rendered as symbolic pseudocode.

The segmentation decision is contextual: $\Sigma^*(D,B,V)$ depends on task distribution $D$, resource budget $B$, and available validator set $V$. This notation **does not assert** that the global optimum can be computed or that it is unique.

## 6. Segmentation operations

AMS proposes six typed operations:

| Operation | Meaning | Typical trigger | Required check |
|---|---|---|---|
| `SPLIT` | Divide one MTU into linked subunits | Distinct constraints or failure causes | Interface coverage and preserved obligations |
| `MERGE` | Combine units into a composite MTU | High coordination cost or inseparable invariant | No hidden precondition or side-effect loss |
| `PARAMETERIZE` | Replace instance constants with bounded parameters | Repeated structurally similar transfers | Parameter range and guard validation |
| `SPECIALIZE` | Narrow applicability or create conditional variants | Negative transfer or new counterexample | Scope consistency and non-overclaiming |
| `SUBSTITUTE` | Replace a unit with a conditionally equivalent alternative | New environment or better method | Behavioral/contract equivalence within scope |
| `REBOUND` | Move a boundary without necessarily changing procedure | Misplaced responsibility or state ownership | Lineage and end-to-end regression |

Operations may be proposed by a model, human, heuristic, or search procedure. A proposal is not promoted merely because its graph is simpler or its textual explanation is compelling.

## 7. Boundary quality and decision objectives

No single structural score should be treated as ground truth. AMS can use a **multi-objective evaluation vector**:

$$
Q(\Sigma)=\bigl(T_{heldout},\ R_{valid},\ F_{localize},\ C_{run},\ C_{extract},\ C_{verify},\ N_{transfer},\ A_{audit}\bigr),
$$

where the components respectively track held-out transfer success, validated reuse, failure localization, runtime cost, extraction cost, verification cost, negative-transfer incidence, and auditability. Some are maximized and others minimized.

A configurable decision rule may compare candidate decompositions under explicit constraints:

$$
\text{accept }\Sigma'\text{ only if }\mathrm{Safe}(\Sigma')\land\mathrm{EvidenceGate}(\Sigma')\land\mathrm{BudgetGate}(\Sigma').
$$

Where measurements are noisy, require uncertainty intervals and predeclared thresholds. Do not collapse incomparable objectives into an unexplained scalar. A scalarized ranking is acceptable only if weights and trade-offs are recorded before evaluation.

## 8. Residual-driven segmentation

An MTR is evidence that a source method does not yet transfer completely to a target task. AMS uses the **location and type of residual** to propose segmentation changes:

- **Applicability residual:** The unit's guard conditions do not hold. Prefer specialization, parameterization with new guards, or a different unit; do not merely relax a safety precondition.
- **Transformation residual:** The source-to-target procedure or state mapping is incomplete. Prefer splitting at the changed constraint, replacing a subunit, or adding a bridge.
- **Validation residual:** The candidate might work, but independent evidence is insufficient. Prefer a new test or evaluator; changing segmentation alone does not close an evidence gap.

A residual may remain open even when a candidate method passes one local test. **Residual closure is claim-specific and evidence-scoped**, never an unqualified global declaration.

## 9. Structural localization before re-segmentation

Before proposing a boundary change, the system should identify the affected state variables, dependencies, and contracts. A possible localization pipeline is:

1. Align source and target entities, roles, and types through UTN-like mappings.
2. Retrieve candidate MTUs through MRG relations and available method indexes.
3. Inspect Calling Graph dependencies and Differential Tree changes.
4. Associate MTRs with the smallest justified set of obligations and operations.
5. Propose one or more segmentation edits with explicit predicted effects.
6. Independently validate the modified units and their end-to-end composition.

Localization provides hypotheses about *where to look*. It is not itself proof of correctness or transfer.

## 10. The adaptive segmentation loop

```text
Observe task episodes and available learning history
          |
          v
Build ES / SCS / LHS views and candidate MTU graph
          |
          v
Localize target differences and classify MTRs
          |
          v
Propose SPLIT / MERGE / PARAMETERIZE / SPECIALIZE /
        SUBSTITUTE / REBOUND
          |
          v
Check interfaces, invariants, lineage, and budgets
          |
          v
Run independent task and transfer validation
          |
     +----+--------------------+
     |                         |
  Pass within scope       Fail / insufficient
     |                         |
     v                         v
Promote versioned MTU     Record residual, failure,
+ evidence-scoped claim   or reactivation condition
     |                         |
     +------------+------------+
                  v
       Update Learning Ledger / Relay package
```

This is a proposal for a bounded, auditable loop, not a claim of autonomous general intelligence.

## 11. Segment identity, versioning, and lineage

Each proposed segmentation change MUST produce a new immutable candidate identifier. The lineage record SHOULD contain:

- parent MTU IDs and versions;
- operation type and proposed new boundary;
- task/episode identifiers and evidence provenance;
- changed preconditions, invariants, interfaces, and postconditions;
- predicted improvement and measured outcome;
- tests run, failures, open MTRs, and evaluator identity;
- promotion status and rollback reference.

A recipient must be able to distinguish **same method with new packaging**, **behaviorally changed method**, and **new method hypothesis**. Version numbers alone are insufficient without semantic change records.

## 12. Boundary safety and invariant preservation

A split can break an invariant that was enforced across the original unit. A merge can hide failure detection or introduce untracked side effects. AMS therefore requires both **local** and **compositional** checks.

For each split $u \rightarrow (u_1,\ldots,u_n)$, specify the intermediate states and obligations. If $P$ is a precondition and $Q$ a postcondition, a claimed refinement should demonstrate, within its scope, that composing the subunits preserves the intended contract:

$$
\{P\}\;u_1;\cdots;u_n\;\{Q\}.
$$

The expression is a **proof obligation**, not proof by notation. Where formal verification is unavailable, use independent testing and state the unverified regions. For physical robots, safety-critical operations should be evaluated in simulation and under controlled oversight before any real-world deployment.

## 13. Negative knowledge and No Branch

A failed candidate must not be promoted to universal impossibility. Distinguish:

1. **Observed failure:** this attempt failed in this context.
2. **Search pruning:** this branch is excluded under a specified heuristic, bound, or resource limit.
3. **Proven infeasibility:** a stated model and assumptions logically exclude the branch.
4. **Unsafe or prohibited action:** an operational constraint forbids execution, regardless of mathematical feasibility.

A No Branch record requires scope, reason, evidence, and potential **reactivation conditions**. A changed environment, target, solver, or constraint can reopen a previously unproductive path. Reopening must not erase the original negative evidence.

## 14. Example A — AI coding: cancellation and idempotency

**Source task:** a synchronous operation performs work and returns a result. **Target task:** an asynchronous operation must support cancellation, retries, and idempotency while preserving exactly specified side-effect semantics.

A trace-only segmentation might treat the transformation as one `make_async` operation. State–constraint slicing reveals separable obligations:

- request acceptance and identity;
- cancellation-state transition;
- side-effect commit boundary;
- retry/idempotency key handling;
- completion and error reporting;
- recovery after partial failure.

A candidate AMS decomposition may split the original MTU into `AsyncLifecycle`, `CancellationProtocol`, `IdempotencyGuard`, and `CommitAndRecovery` units with explicit shared-state contracts. This is not necessarily the best decomposition: for a small pure function, a single unit may be cheaper and more reliable.

**Independent tests:** cancellation before start, cancellation during work, race with completion, duplicate requests, crash after side effect but before acknowledgement, and restart/retry. The validator must check external effects, not only return values.

**Transfer test:** reuse the resulting units on held-out services with different storage, execution, and retry semantics. Compare against strong LLM+tools and structured-memory baselines under equal budgets.

## 15. Example B — robot recovery: skill boundaries

**Source task:** a robot recovers from one simulated fall posture. **Target task:** recovery from a different contact configuration, surface friction, or actuator limitation.

Execution slicing may identify roll, support, push, stabilize, and stand phases. Constraint slicing may instead group actions by support polygon, joint limits, contact stability, energy, and recoverability. Learning-history slicing may reveal that a seemingly harmless transition repeatedly causes unrecoverable configurations.

An AMS candidate might split a monolithic recovery policy into a contact-establishment skill, a balance-transfer skill, and a rise-to-stand skill. A neural policy can remain intact inside one unit; explicit segmentation does not require reverse-engineering its weights.

**Critical distinction:** falling is not automatically No Branch. A state may be recoverable even if the current policy fails. Recovery must be evaluated against a specified state region, horizon, and safety envelope.

**Validation:** simulation sweeps, perturbation robustness, out-of-distribution postures, independent safety checks, and comparisons with hierarchical reinforcement learning or fixed skill libraries. No claim of physical-world reliability follows from simulation alone.

## 16. Example C — chess: tactical and strategic segmentation

A chess method such as exploiting a weak king can involve several tactical and strategic obligations. Segmentation by move sequence risks memorizing an exact line. A constraint-oriented MTU might instead encode conditions such as piece activity, king exposure, forcing-move availability, defensive resources, and material risk.

An attractor-guided method can be split into candidate generation, opponent-response analysis, tactical verification, and long-horizon positional evaluation. But a non-monotonic move may temporarily reduce a structural score while improving eventual outcomes. Therefore **local attractor proximity cannot substitute for adversarial search**.

Test against strong search engines, pattern retrieval, and ablations; use held-out positions, transpositions, and adversarial defenses. The outcome of one successful line is not evidence of persistent method learning.

## 17. Example D — beam boundary conditions

A simply supported beam and a cantilever can share a governing Euler–Bernoulli model while differing in boundary conditions and solution constants. AMS can preserve a common `GoverningEquation` unit while separating `BoundaryConstraintInstantiation`, `IntegrationConstants`, `ReactionAndEquilibrium`, and `SolutionValidation` units.

The split is justified only if the units have meaningful contracts and transfer to held-out boundary-value problems. A propped cantilever is a useful stress test because an additional support introduces compatibility conditions; it is not sufficient to swap an end-condition string.

Independent verification should include equilibrium, boundary-condition residuals, dimensional consistency, and numerical cross-checks. Changing segmentation does not itself solve a statically indeterminate problem.

## 18. Example E — scheduling and Method Relay

In school-bus or vehicle scheduling, a method can be decomposed by feasibility obligations (capacity, time windows, service constraints), optimization goals (fleet count, travel time, ride burden), and search operators (assignment, insertion, local improvement, branching).

A fixed method may combine a route-construction heuristic with assumptions that no longer hold after a capacity or objective change. AMS may specialize the feasibility guard and substitute the local-improvement unit while preserving validated assignment constraints.

Relay recipients should receive not only the resulting schedule but the conditional method, evidence, negative-transfer cases, and adaptation instructions. Compare against mature optimization baselines such as exact mixed-integer models or CP-SAT where applicable; do not infer MET advantage from a weak heuristic comparator.

## 19. Relationship to established work

AMS is adjacent to, and should be evaluated against, several established families:

- **Hierarchical reinforcement learning and options:** temporal abstraction, initiation conditions, policies, and termination rules.
- **Program slicing and modular refactoring:** dependency-based extraction and interface preservation.
- **Task and motion planning:** hierarchical skills, preconditions, and constraints.
- **Case-based reasoning:** retrieval and adaptation of previous solutions.
- **Program synthesis and inductive program learning:** discovery and composition of reusable procedures.
- **Causal abstraction and representation learning:** selecting state variables relevant to intervention and generalization.
- **Hierarchical planning and workflow mining:** reusable subgoals and process decomposition.

AMS's proposed contribution is **not** the invention of segmentation or hierarchical methods. It is a specific cross-domain research hypothesis about combining three slicing views, residual-triggered structural edits, evidence-scoped MTUs, and auditable Method Relay. Demonstrating added value requires head-to-head comparison, not terminological relabeling.

## 20. Candidate data contracts

The following YAML is **illustrative**, not a ratified machine-readable standard:

```yaml
segmentation_proposal:
  proposal_id: AMS-P-0007
  source_mtu: MTU-ASYNC-001@1.0
  target_task: TASK-SERVICE-HELDOUT-04
  operation: SPLIT
  views:
    execution_slice_refs: [ES-17, ES-18]
    state_constraint_refs: [SCS-04, SCS-05]
    learning_history_refs: [LHS-09]
  reason:
    residual_id: MTR-VAL-012
    residual_type: transformation
    description: "Commit boundary and cancellation boundary are coupled"
  proposed_units:
    - id: MTU-CANCEL-002@candidate
      preconditions: ["request is registered"]
      invariants: ["cancelled request cannot start a new side effect"]
    - id: MTU-COMMIT-003@candidate
      preconditions: ["commit authorization is valid"]
      invariants: ["idempotency key identifies at most one committed effect"]
  evidence:
    source_episode_ids: [EP-21, EP-22]
    independent_validator: VALIDATOR-02
    result: not_run
  known_leftovers:
    - "Crash recovery semantics remain unverified"
  promotion_status: proposed
```

All IDs are illustrative. The `result: not_run` value is intentional: the example is **not evidence of an executed experiment**.

## 21. Candidate conformance requirements

The identifiers below are proposed requirements for a future AMS profile, not assertions of present implementation.

| ID | Requirement | Conformance evidence |
|---|---|---|
| AMS-001 | Every segment MUST have a stable ID and version. | Schema check |
| AMS-002 | Every candidate MUST declare goal and state interface. | Schema check |
| AMS-003 | Every candidate MUST declare preconditions and postconditions, or explicit unknowns. | Contract audit |
| AMS-004 | Safety-relevant invariants MUST remain visible across splits/merges. | Contract/regression check |
| AMS-005 | Segmentation edits MUST retain parent lineage. | Ledger audit |
| AMS-006 | A proposed edit MUST name its operation type. | Schema check |
| AMS-007 | MTR-triggered edits MUST reference the relevant residual. | Traceability audit |
| AMS-008 | Applicability and validation residuals MUST NOT be conflated. | Classification fixture |
| AMS-009 | Localization evidence MUST NOT be presented as proof of applicability. | Claims audit |
| AMS-010 | Promotion MUST require independent validation appropriate to the claim. | Evidence gate |
| AMS-011 | The system MUST record failed edits and open leftovers. | Ledger audit |
| AMS-012 | No Branch records MUST include scope and reason. | Negative-knowledge fixture |
| AMS-013 | Proven infeasibility MUST be distinguished from search failure. | Classification fixture |
| AMS-014 | Reactivation MUST preserve previous failure evidence. | Version-history fixture |
| AMS-015 | Transfer evaluations MUST use held-out target instances. | Split audit |
| AMS-016 | Baseline comparisons MUST account for compute, tokens, tools, and verification cost. | Budget audit |
| AMS-017 | Segmentation selection MUST NOT access sealed test outcomes. | Leakage audit |
| AMS-018 | Negative transfer MUST be measured, not omitted. | Outcome report |
| AMS-019 | Claims of persistent learning MUST use subsequent unseen tasks. | Longitudinal evaluation |
| AMS-020 | Relay recipients MUST revalidate transferred units in their target context. | Recipient audit |
| AMS-021 | Version rollback SHOULD be supported. | Recovery fixture |
| AMS-022 | Multiple slicing views SHOULD be retained when available. | Provenance audit |
| AMS-023 | A segmentation score SHOULD report uncertainty and weights. | Evaluation audit |
| AMS-024 | Domain-specific strong baselines SHOULD be included. | Protocol review |
| AMS-025 | Neural policy references SHOULD identify artifact, interface, and tested scope. | Artifact audit |
| AMS-026 | Cross-unit side effects SHOULD have explicit ownership. | Integration check |
| AMS-027 | Composition SHOULD be checked end-to-end after local unit tests. | Regression suite |
| AMS-028 | An edit rejected for cost SHOULD be recorded separately from an edit rejected for correctness. | Ledger fixture |

### Conformance profiles

- **AMS-P0 — Traceable:** AMS-001–006, 011, 022; descriptive segmentation only.
- **AMS-P1 — Residual-aware:** P0 plus AMS-007–009, 012–014, 026.
- **AMS-P2 — Validated transfer:** P1 plus AMS-010, 015–018, 020, 027.
- **AMS-P3 — Persistent learning research:** P2 plus AMS-019, 023–025, 028, with longitudinal evidence.

Profiles are **proposed** and may require refinement after reference implementations and conformance fixtures exist.

## 22. Testable hypotheses

| ID | Hypothesis | Falsification-oriented test |
|---|---|---|
| H-AMS-01 | SCS-informed boundaries improve held-out transfer over trace-only segmentation. | Equal-budget ablation across unseen constraint changes |
| H-AMS-02 | LHS improves negative-transfer avoidance. | Remove failure-history view; compare scoped false positives |
| H-AMS-03 | Residual-driven re-segmentation improves transfer success. | Compare adaptive and frozen MTU registries |
| H-AMS-04 | Over-segmentation harms cost-adjusted utility. | Sweep unit granularity with full overhead accounting |
| H-AMS-05 | Under-segmentation harms localization under changed constraints. | Controlled perturbation benchmark |
| H-AMS-06 | Typed split/merge lineage improves auditability and rollback. | Blinded reconstruction and recovery task |
| H-AMS-07 | Multi-view alignment improves failure attribution. | Compare attribution to independent ground-truth fault injection |
| H-AMS-08 | Segmentation improves subsequent learning efficiency, not only immediate success. | Longitudinal held-out learning curves |
| H-AMS-09 | Adaptive segmentation reduces unsafe or invalid transfers. | Constraint/safety counterexample suite |
| H-AMS-10 | Cross-agent Relay of segmented methods improves recipient adaptation. | Controlled donor/recipient transfer trial |
| H-AMS-11 | A strong LLM+tools baseline can match or exceed AMS in some task regimes. | Pre-register regimes and test superiority/non-inferiority |
| H-AMS-12 | Adaptive granularity depends on task distribution and validator quality. | Factorial variation of domain shift and oracle strength |

A null or negative result is scientifically informative and should remain in the public evidence record.

## 23. Experimental design and strong baselines

### 23.1 Comparison arms

- **B0:** strong LLM-only task solver.
- **B1:** LLM with retrieval of unstructured past examples.
- **B2:** LLM with tools, tests, and comparable memory budget.
- **B3:** fixed-size or trace-only MTU segmentation.
- **B4:** fixed state–constraint segmentation.
- **B5:** AMS with ES + SCS + LHS and residual-driven edits.
- **B6:** AMS without learning-history view.
- **B7:** AMS without residual-triggered re-segmentation.
- **B8:** mature domain-specific solver, where relevant.

All arms should receive comparable training data, task access, tools, execution budgets, and independent verification. If parity is impossible, document the asymmetry and report sensitivity analyses.

### 23.2 Splits and leakage control

Use source tasks for candidate extraction, development tasks for choosing segmentation policies, and **sealed held-out tasks** for transfer evaluation. For longitudinal learning, introduce a later sequence of new tasks after method consolidation. Avoid leakage through copied code, near-duplicate problem templates, benchmark solutions, or model-generated explanations that contain target answers.

### 23.3 Outcome measures

Report at least:

1. Task acceptance and hard-constraint satisfaction.
2. Held-out transfer success and negative-transfer rate.
3. Failure-localization accuracy and time-to-diagnosis.
4. New-task sample efficiency and wall-clock/compute cost.
5. Extraction, segmentation, verification, and relay overhead.
6. Recovery and rollback reliability.
7. Reproducibility across seeds, task families, and evaluators.
8. Confidence intervals and predeclared decision thresholds.

### 23.4 Attribution

A task success cannot be attributed to segmentation if a stronger base model, more tests, or more tool calls explain the improvement. Use paired instances, matched budgets, ablations, and blinded evaluation where feasible. Report failures and uncertainty; do not select only the successful transfers.

## 24. Suggested reference fixtures

| Fixture | Expected behavior | Failure it detects |
|---|---|---|
| F-01: Pure-function extraction | Preserve semantics under a safe split | Incorrect interface extraction |
| F-02: Cross-boundary invariant | Reject split lacking state obligation | Hidden invariant loss |
| F-03: Duplicate side effect | Identify idempotency/commit boundary | Unsafe asynchronous adaptation |
| F-04: Missing target validator | Keep validation residual open | False evidence promotion |
| F-05: Changed robot friction | Narrow scope or revalidate | Overgeneralized skill transfer |
| F-06: Recoverable fall | Avoid universal No Branch | Incorrect impossibility claim |
| F-07: Chess tactical refutation | Reject attractor-only shortcut | Heuristic overreach |
| F-08: Propped cantilever | Introduce compatibility obligation | Formula substitution error |
| F-09: Scheduling capacity shift | Preserve hard feasibility checks | Objective-only optimization |
| F-10: Relay recipient drift | Require recipient revalidation | Unscoped cross-agent reuse |
| F-11: Test-set leakage | Block candidate promotion | Contaminated transfer claim |
| F-12: Failed split then rollback | Restore prior validated method | Broken lineage/recovery |

These are proposed fixture descriptions, not claims that test artifacts already exist.

## 25. Threats to validity

**Construct validity:** “Method” and “boundary quality” may be operationalized in ways that favor AMS. Include behavioral and cost-based metrics, not only schema completeness.

**Internal validity:** An LLM proposer may exploit benchmark artifacts or receive more opportunities to repair failures. Fix budgets and record all attempts.

**External validity:** Benefits on code refactoring may not generalize to embodied control, adversarial games, or physics. Report domain-specific conclusions before cross-domain claims.

**Oracle dependence:** If validators are weak or share the proposer’s errors, apparent method quality may be overstated. Independent oracles and adversarial tests are necessary.

**Selection bias:** Publishing only successful segmentations would hide negative transfer and overhead. Keep the full candidate ledger.

**Causal ambiguity:** Better retrieval or more data may explain improvement. Explicitly compare with strong retrieval and structured-memory controls.

**Representation lock-in:** Prematurely imposing a symbolic MTU can destroy useful flexibility in a neural policy. Preserve opaque policy modules where justified and evaluate whether segmentation helps.

## 26. Practical adoption and release gates

### Gate A — Descriptive integrity

The system can reconstruct source episodes, identify segmentation proposals, and link all candidate MTUs to their evidence without invented provenance.

### Gate B — Contract integrity

Candidate units declare interfaces, assumptions, and invariants. A split or merge does not silently remove required state obligations.

### Gate C — Local correctness

Independent tests establish the claimed local behavior within a specified scope; open residuals remain visible.

### Gate D — Held-out transfer

A pre-registered evaluation demonstrates whether segmented methods transfer to unseen tasks under fair resource constraints. No improvement is presumed.

### Gate E — Persistent learning

A longitudinal evaluation shows whether the resulting method repository helps solve *later* tasks more effectively than strong baselines, including overhead and negative transfer.

### Gate F — Relay integrity

An independent recipient can inspect the package, revalidate applicability, reproduce relevant checks, and identify conditions requiring reactivation or rollback.

Failing a gate should limit the corresponding claim, not necessarily invalidate the entire research program.

## 27. Explicit leftovers and open questions

1. Is there a stable operational definition of a “method boundary” across symbolic and neural systems?
2. How can a validator detect hidden state or causal dependencies without exhaustive testing?
3. When should a system retain overlapping method units rather than a partition?
4. Can segmentation policy itself be learned without overfitting held-out tasks?
5. How can costs be normalized across different tool and compute ecosystems?
6. Which negative-knowledge records are worth retaining versus summarizing?
7. How should segmentation handle multi-agent methods with shared state and distributed authority?
8. Can methods transfer across representationally different domains without misleading analogies?
9. How can a recipient verify provenance without access to proprietary source data?
10. What constitutes convincing evidence of durable *method learning* beyond improved retrieval?
11. Which AMS components are redundant with hierarchical RL, program synthesis, or existing planning systems?
12. Under what regimes is no segmentation the rational choice?

## 28. Integration with related MET documents

- **MET-001:** parameter learning versus explicit method learning.
- **MET-002:** MTU structure and slicing foundations.
- **MET-003:** residual taxonomy and evidence-scoped gap closure.
- **MET-004:** structural method localization.
- **MET-006:** compositional, exploratory, and autonomous levels of method learning.
- **MET-007:** directional transfer and attractor-guided exploration.
- **MET-008 / SPEC-005:** the Method Learning Loop and persistent ledger.
- **SPEC-001–004:** MTU, MTR, relation/localization, and directional transfer contracts.
- **SPEC-006:** validation and conformance gates.
- **CASE-001–005:** domain-specific stress tests.
- **EXT-001:** latent LLM method competence and the risks of overclaiming explicit extraction.

AMS is a proposed extension to these interfaces; it does not redefine their evidence requirements.

## 29. Proposed implementation sequence

**Phase 0 — Baseline characterization:** Choose two bounded domains (for example, AI coding and scheduling), build fixed-segmentation and strong LLM+tools baselines, and pre-register metrics.

**Phase 1 — Instrumentation:** Log episodes, state–constraint dependencies, failures, and method versions. Implement only descriptive segmentation and lineage checks.

**Phase 2 — Residual-aware edits:** Add a bounded edit proposer and independent validator; support `SPLIT`, `SPECIALIZE`, and `PARAMETERIZE` before more complex operations.

**Phase 3 — Held-out transfer:** Evaluate segmentation variants on unseen tasks with full overhead accounting and negative-transfer reporting.

**Phase 4 — Longitudinal learning:** Assess whether accepted MTUs accelerate later tasks rather than merely storing earlier solutions.

**Phase 5 — Recipient Relay:** Transfer packages between independent agents or environments and measure revalidation effort, adaptation quality, and rollback reliability.

Stop or narrow the program if improvements vanish against strong baselines, overhead dominates, or segmentation creates unacceptable safety risks.

## 30. Conclusion

Adaptive Method Segmentation reframes a method's boundary as a **testable, revisable engineering decision**. Execution slicing explains what happened; state–constraint slicing explains what must remain true; learning-history slicing explains how evidence and failure shaped the method. Their combination may enable better localization, controlled structural edits, and more reliable Method Relay—but only if independent validation, negative-transfer accounting, and longitudinal comparisons support that claim.

The central proposal is therefore not “smaller methods are smarter.” It is:

> **A transferable method should be segmented at boundaries justified by state obligations, adaptation residuals, and evidence of future reuse—not merely by the shape of its original execution trace.**

Whether that principle yields measurable improvements remains an open, falsifiable research question.

---

## Appendix A — Minimal proposal lifecycle

```text
DRAFT -> STRUCTURALLY_CHECKED -> LOCALLY_VALIDATED
      -> TRANSFER_TESTED -> PROMOTED -> RELAYED
                 |                |
                 v                v
          REJECTED / REVISED   DEPRECATED / ROLLED_BACK
```

Every transition should have a timestamped ledger event, the responsible actor, and an evidence reference. A failed or deprecated version remains inspectable.

## Appendix B — Example segmentation decision record

```yaml
record_id: AMS-DECISION-001
candidate: AMS-P-0007
status: rejected_pending_evidence
reason: "Held-out transfer has not been tested"
checks:
  structural_contracts: passed
  local_tests: passed
  heldout_transfer: not_run
  longitudinal_learning: not_run
costs:
  extraction: unmeasured
  verification: unmeasured
open_residuals:
  - MTR-VAL-012
next_action: "Run sealed held-out transfer evaluation"
```

This record is illustrative and intentionally does not claim experimental success.

## Appendix C — Claim–evidence matrix

| Proposed claim | Minimum appropriate evidence | Insufficient evidence |
|---|---|---|
| A segmentation is well formed | Schema and interface checks | A persuasive diagram |
| A split preserves behavior | Independent contract and regression checks | The proposer’s own explanation |
| A method transfers | Held-out target validation | Source-task success |
| AMS improves transfer | Matched strong-baseline comparisons | A single successful example |
| AMS improves learning | Longitudinal unseen-task gains, costs included | Larger MTU registry |
| Relay is reliable | Independent recipient revalidation | Package delivery confirmation |
| AMS is broadly general | Replicated results across materially different domains | One domain benchmark |

---

**Research status:** All architectures, schemas, fixtures, hypotheses, and conformance profiles in this document are proposed. No experiment is reported as completed, and no superiority over existing approaches is asserted.
