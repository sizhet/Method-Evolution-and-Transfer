# MET-004 — Structural Method Localization

**MET — Method Evolution and Transfer**  
**A Structural Foundation for AI Method Learning**  
**Research Relay Piece | v0.1.0 | 2026-11-15**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research proposal and candidate contracts; not an implemented or empirically validated standard  
**License:** Apache-2.0 (proposed repository license)

---

## Abstract

Method learning requires more than a repository of successful solutions. When a new task arrives, a system must identify potentially useful prior methods, determine *where* the source and target align or diverge, estimate whether a transfer is feasible, and expose the residual work and evidence needed before reuse is justified. This paper proposes **Structural Method Localization (SML)** as the retrieval, alignment, diagnosis, and search-guidance layer of **Method Evolution and Transfer (MET)**. SML is not a single similarity metric or a new universal solver. It is a composable architecture joining semantic identification through Universal Type and Name (UTN), typed relationships in a Method Relation Graph (MRG), dependency and execution paths in Calling Graphs, localized structural changes in Differential Trees, and evidence-aware candidate scoring. The output is a *localization hypothesis*: a candidate Method Transfer Unit (MTU), an explicit mapping to the target, a structured Method Transfer Residual (MTR), and a plan for independent validation.

The paper develops candidate data contracts, algorithms, failure modes, directional transfer, conditional negative knowledge, five worked cases, and a validation program. It distinguishes structural resemblance from behavioral equivalence, retrieval from successful transfer, and observed evidence from LLM-generated conjecture. The initial engineering target is verified small-gap method adaptation, with richer localization and Constrained Delta Evolution (CDE) introduced only when controlled evidence demonstrates their value.

**Keywords:** structural method localization; MET; MTU; MTR; UTN; method relation graph; calling graph; differential tree; directional scoring; method retrieval; residual localization; transfer validation; collective relay.

---

![Fig-005 — Structural Method Localization](../figures/Fig-005-Structural-Method-Localization.png)

*Figure 005. Structural method localization using typed relations, role alignment, and differential evidence.*

---

## 1. Research Problem: Finding the Right Method and the Right Gap

MET-001 proposes a structural route from implicit or explicit problem-solving experience to verifiable method learning. MET-002 defines method units and slicing; MET-003 defines the residual between an existing method and a new task. Together they imply a practical question: **how does a learner locate the most promising prior method and the smallest *meaningful* transfer gap without assuming that surface similarity is sufficient?**

Consider a repository containing thousands of MTUs, including code transformations, robot recovery skills, scheduling strategies, and chess plans. A new task may be described in different vocabulary, use different types, require altered constraints, or share a structural mechanism with an apparently unrelated domain. Exact name matching misses useful candidates. Embedding similarity may retrieve plausible but unsafe candidates. Exhaustive graph traversal is expensive. A high-level language model may suggest an analogy but cannot establish its validity by assertion alone.

SML therefore separates five operations:

1. **Candidate discovery:** find potentially relevant methods and method fragments.
2. **Semantic and structural alignment:** map source roles, objects, relations, constraints, and goals to target roles.
3. **Residual localization:** identify the precise applicability, transformation, and validation gaps.
4. **Candidate prioritization:** rank possible transfers using utility, uncertainty, cost, risk, and directional evidence.
5. **Validation handoff:** produce an executable or inspectable transfer proposal with an explicit evidence plan.

The immediate output is not a claim that transfer succeeded. It is an auditable, testable *proposal for transfer*.

### 1.1 Central thesis

> A method becomes easier to transfer when the learner can locate not only a similar precedent but also the specific structural correspondences, incompatibilities, and evidence deficits that govern its use in a new task.

### 1.2 What this paper does not claim

SML does not establish that UTN, graph indexing, or differential trees outperform modern retrieval, planning, program synthesis, or learned policy approaches. It does not infer causal equivalence from a graph match, prove an arbitrary task solvable, or provide a universal metric of method distance. These are hypotheses to investigate with controlled baselines.

---

## 2. Formal Setting and Notation

Let the method repository be $\mathcal M=\{M_1,\ldots,M_n\}$, where each MTU is represented by a versioned record with a goal, state and interface model, preconditions, transformation or policy, invariants, outcome contract, relations, residual history, and evidence. A target task is $T=(G_T,S_T,C_T,E_T)$: goal, observed or assumed state, constraints, and available evidence.

A candidate localization is a tuple

$$
L_i=(M_i,\phi_i,\rho_i,\eta_i,\nu_i),
$$

where:

- $M_i$: candidate source MTU or composition;
- $\phi_i$: proposed mapping of source objects, roles, types, and relations into the target;
- $\rho_i$: structured Method Transfer Residual (MTR);
- $\eta_i$: evidence and uncertainty attached to the mapping and residual;
- $\nu_i$: proposed verification or falsification procedure.

The localization operator is conceptually

$$
\mathcal L(T,\mathcal M,B)\rightarrow \{L_{i_1},\ldots,L_{i_k}\},
$$

where $B$ is a search and validation budget. This is an interface definition, not a proven algorithmic guarantee. If no candidate meets the minimum evidence threshold, the output must allow **no justified candidate found**, rather than fabricate a match.

The MTR follows MET-003's three main categories:

$$
\rho_i=(R_A,R_X,R_V),
$$

with applicability residual $R_A$, transformation residual $R_X$, and validation residual $R_V$. Each may be structured, partially ordered, uncertain, and conditional. A low transformation cost cannot compensate for a violated safety invariant.

---

## 3. A Functional Architecture for Localization

SML proposes a functional division of labor rather than a mandatory monolithic implementation:

| Structure | Primary question | Candidate output | Principal failure mode |
|---|---|---|---|
| UTN / semantic alignment | What does this entity or role mean here? | Typed cross-context correspondences | Same name, different meaning; different name, same role |
| Method Relation Graph (MRG) | How are methods related? | Typed method edges and conditions | Spurious analogy or ungrounded relation |
| Calling Graph | What depends on or invokes what? | Execution/dependency paths | Mistaking call connectivity for semantic compatibility |
| Differential Tree | Where is the smallest meaningful change? | Localized subtree deltas | Missing cross-cutting or nonlocal dependencies |
| Scoring and search | Which hypothesis should be tested first? | Ranked candidates and uncertainty | Proxy gaming, bad calibration, premature pruning |
| Validation interface | What would establish or refute transfer? | Tests, constraints, proof obligations | Circular LLM self-validation |

These structures overlap in practice. A Calling Graph can be represented as a specialized relation graph; a Differential Tree can encode changes in a graph projection; UTN may rely on a learned model for candidate mappings. Their separation is justified by **distinct contracts and error modes**, not by an assertion that every implementation must deploy five separate databases.

### 3.1 The localization triangle

A useful conceptual shorthand is **UTN + MRG + Differential Localization**:

- UTN supplies semantic candidates and role normalization.
- MRG supplies typed method-level relationships and reusable precedents.
- Differential localization supplies concrete edit and constraint gaps.

Calling Graph paths and scoring operate across this triangle. The triangle is a proposed research heuristic, not a sufficient condition for transfer.

---

## 4. UTN: Semantic and Role Localization

Names and types are necessary but unreliable identifiers of method applicability. The same token may denote different concepts across domains; different tokens may represent equivalent functional roles. UTN is proposed as a *role- and context-sensitive* normalization interface.

A candidate semantic alignment should distinguish:

1. **Lexical equivalence:** similar names or descriptions.
2. **Type compatibility:** allowable substitutions, units, shape, interface, and representation.
3. **Role correspondence:** equivalent function in a task, even with different surface names.
4. **Relational compatibility:** preservation of relevant dependencies, constraints, or causal relations.
5. **Operational compatibility:** evidence that mapped entities can support the required transformation.

For example, `cancel` in an asynchronous software workflow and `abort` in a hardware controller may be lexically related yet have materially different semantics. Conversely, a software transaction rollback and a robot recovery policy may both restore a viable state, but the analogy is useful only after specifying what “restore,” “state,” and “viability” mean in each domain.

### 4.1 Candidate UTN mapping record

```yaml
mapping_id: UTN-MAP-EXAMPLE-001
source_role: operation_cancellation
target_role: cancellable_async_request
relation: candidate_role_correspondence
source_type: synchronous_request
expected_target_type: async_request
constraints:
  - cancellation_must_be_idempotent
  - late_response_must_not_overwrite_newer_state
confidence: provisional
support:
  - source: interface_specification
    status: inspected
  - source: llm_hypothesis
    status: unverified
unresolved:
  - duplicate_submission_semantics
```

This is an illustrative record, not the finalized SPEC-003 schema. “Confidence” must not silently become a claim of empirical correctness. Evidence provenance matters more than a cosmetically precise numeric probability.

### 4.2 Hard and soft mismatches

A unit mismatch, incompatible permission boundary, or violated physical safety constraint may be a hard rejection. A naming mismatch or missing adapter may be a soft residual. The system must avoid collapsing both into a single similarity score.

---

## 5. Method Relation Graph: Methods as a Typed Network

A Method Relation Graph (MRG) treats MTUs as versioned, evidence-bearing nodes connected by typed, conditional relationships. Candidate edge types include:

- `calls` / `invokes` — execution relationship;
- `depends_on` — prerequisite or supporting capability;
- `refines` — more specific method under stated conditions;
- `generalizes` — broader method family with qualified applicability;
- `substitutes_for` — context-dependent replacement;
- `composes_with` — admissible combination;
- `transfers_to` — empirically observed or proposed transfer;
- `contradicts_under` — incompatibility under stated assumptions;
- `derived_from` — provenance or learning lineage;
- `invalidated_by` — negative evidence affecting a claim.

A relation should carry direction, conditions, version scope, evidence, and status. A graph edge without these fields risks becoming an attractive but misleading analogy.

### 5.1 Proposed edge contract

```yaml
edge_id: MRG-EDGE-EXAMPLE-001
from: MTU-sync-request-v1
to: MTU-async-cancellable-v1
relation: transfers_to
status: proposed
conditions:
  - explicit_cancellation_token
  - ordered_response_commit
mapping_ref: UTN-MAP-EXAMPLE-001
residual_ref: MTR-EXAMPLE-001
evidence_refs: []
negative_evidence_refs: []
review_state: unverified
```

A `transfers_to` edge should not be promoted to `verified` merely because an LLM generated both endpoints. A verified edge must state **what was verified**, for which versions, tasks, and environmental assumptions.

### 5.2 MRG versus a generic knowledge graph

MRG is not novel simply because it uses nodes and edges. Its proposed contribution is a **method-specific contract**: typed transformations, applicability boundaries, residual history, outcome evidence, and relay lineage. This distinction should be evaluated against knowledge graphs, program dependency graphs, case-based reasoning systems, and skill libraries rather than assumed.

---

## 6. Calling Graph: Execution and Dependency Localization

Calling Graphs expose which components, tools, or submethods are invoked, and what consequences a change may propagate through. They are especially useful for AI coding and OCSRE-style code governance.

For a source method $M$ and target change request $\delta$, a dependency localization procedure can:

1. Identify the affected entry point and its calling context.
2. Trace direct and transitive dependencies.
3. Mark contracts crossed by the proposed change.
4. Detect side effects, state ownership, and exception propagation.
5. Propose the smallest edit region that preserves required external behavior.
6. Record uninspected or dynamically resolved dependencies as explicit leftovers.

### 6.1 Example: synchronous to asynchronous interface

A naïve adaptation changes a return type. A correct adaptation may also require updating call sites, cancellation propagation, retries, race handling, UI state, test harnesses, and cleanup. Calling Graph localization helps find the affected region; it does not itself prove that asynchronous semantics are preserved.

### 6.2 Limits of graph reachability

Runtime reflection, dynamic dispatch, distributed event queues, callbacks, external services, and implicit shared state can defeat a static call graph. SML should record coverage limits and use dynamic traces or tests where appropriate. A graph path is evidence of possible interaction, not proof of causation or functional equivalence.

---

## 7. Differential Trees: Localizing Structural Change

Differential Trees represent source and target structures at multiple granularities and identify regions where constraints, roles, transformations, or evidence differ. They can be implemented with abstract syntax trees, object trees, dependency subgraphs, state-container hierarchies, or domain-specific decomposition trees.

The research hypothesis is that **variable-size localization** can reduce unnecessary edits and validation effort when the meaningful transfer gap occupies a limited part of the method.

### 7.1 Candidate differential categories

| Delta type | Example | Typical follow-up |
|---|---|---|
| Rename / representation | `request_id` versus `operation_key` | UTN mapping check |
| Type / unit | seconds versus milliseconds | Conversion plus invariant tests |
| Interface | sync return versus async future | Calling Graph propagation |
| Constraint | new cancellation requirement | Preconditions and lifecycle revision |
| Control-flow | added retry branch | Failure and idempotency analysis |
| State / contact | robot changes support configuration | Dynamics and reachability check |
| Boundary condition | simply supported versus cantilever beam | Re-derive mechanical solution |
| Evidence | old tests do not cover new target | New validation obligations |

### 7.2 Minimality is semantic, not merely syntactic

The smallest textual diff may not be the smallest safe method change. A one-line modification can affect a broad dependency region; conversely, a large refactor can preserve a simple behavioral contract. SML should distinguish **syntactic edit size**, **semantic change scope**, and **validation scope**.

### 7.3 Adaptive segmentation

A method may be decomposed differently for execution, state-constraint analysis, and learning history (MET-002). Differential Trees should support merging or splitting method regions when evidence shows that current boundaries obstruct localization. Over-segmentation increases coordination and interface costs; under-segmentation hides reusable structure. The segmentation objective must be measured rather than assumed.

---

## 8. Scoring: From Similarity to Testable Transfer Priority

A retrieval score alone is insufficient. SML needs a decision policy that combines possible utility with the probability and cost of validation, while respecting hard constraints.

One provisional formulation is:

$$
Q(L_i\mid T)=\alpha A_i+\beta U_i+\gamma D_i-\delta C_i-\epsilon R_i^{risk}-\zeta H_i,
$$

where $A_i$ is alignment quality, $U_i$ estimated transfer utility, $D_i$ directional promise, $C_i$ adaptation and validation cost, $R_i^{risk}$ risk, and $H_i$ uncertainty or evidence deficit. These terms are not presumed commensurable; calibrated scoring or constrained multi-objective selection is required. The expression is a candidate engineering heuristic, not a validated law.

### 8.1 Hard constraints before ranking

A practical ranking pipeline should:

1. Reject candidates violating non-negotiable constraints.
2. Preserve uncertain candidates separately from verified-incompatible candidates.
3. Rank feasible candidates by expected utility and evidence acquisition cost.
4. Maintain diversity across method families when search uncertainty is high.
5. Record which evidence could change the ranking.

### 8.2 Residual vectors rather than a universal distance

Applicability, transformation, and validation residuals may be only partially comparable. A method with low code-edit cost but unverified safety behavior should not outrank a more expensive verified method merely because its scalar “distance” is smaller. The system may need Pareto filtering, constraint satisfaction, or lexicographic rules.

### 8.3 Scoring itself is a learning object

MET can persist which localization features predicted successful transfer and update ranking policies after independent validation. Such policy learning may be parameterized or explicit. Merely recording scores is not evidence of learning; improvement on held-out tasks is required.

---

## 9. Directional Localization: Toward Successful Method Patterns

MET's Directional Method Transfer (DMT) addresses a situation where the target has no close precedent, but prior successful patterns provide useful search guidance. In chess, a player may seek favorable structural conditions rather than reproduce a previously seen board. In robotics, a recovery controller may seek a stable support configuration rather than minimize instantaneous geometric distance to standing upright.

Let $\mathcal P$ be a library of evidence-bearing target patterns or *method attractors*. A candidate action or method transformation $a$ may be prioritized by expected improvement in downstream task value, reachability, and controllability, not simply by closeness to $P\in\mathcal P$.

$$
Q_{dir}(s,a,P)=\mathbb E[V(s')+\lambda F(s')-\mu Risk(s')-\kappa Cost(a)\mid s,a,P].
$$

Here $V$ is task value and $F$ denotes future feasible options. In adversarial environments, the expectation or minimax evaluation must incorporate opponent responses. The formula is illustrative and does not define a universal value function.

### 9.1 Non-monotonic progress

A promising method may temporarily move away from a target pattern. Chess sacrifices and robot recovery maneuvers can increase short-term residual while improving long-term reachability. SML must not impose $D(s_{t+1},P)<D(s_t,P)$ at every step. Directional localization should use bounded lookahead, option value, or other evidence-aware mechanisms.

### 9.2 Pattern provenance

A “successful” pattern may reflect selection bias, opponent weakness, simulator artifacts, or narrow training conditions. Method attractors require provenance, applicability ranges, and negative cases. Their name is heuristic: it does not imply a proven dynamical attractor.

---

## 10. A Candidate Localization Pipeline

The following procedure is intended as an executable research blueprint, not a completed implementation.

```text
INPUT: target task T, MTU registry M, budget B

1. Normalize target roles, constraints, goals, and evidence.
2. Retrieve candidates using lexical, semantic, structural,
   and relation-graph indices.
3. Build source-to-target role and relation mappings.
4. Apply hard constraint and invariant filters.
5. Compute structured applicability residuals.
6. Locate candidate transformation regions using dependency
   paths and differential structure.
7. Identify validation residuals and independent tests.
8. Rank or Pareto-filter candidate localization hypotheses.
9. Select bounded candidates for adaptation or CDE exploration.
10. Execute independent validation where permitted.
11. Persist outcomes, negative evidence, and revised mappings.
12. Return verified transfers, unverified hypotheses,
    and explicit unresolved leftovers separately.
```

### 10.1 Multi-stage retrieval is preferable to premature exhaustive graph search

A low-cost index may shortlist candidates before more expensive structural analysis. The ordering should be tested, because aggressive early filtering can suppress non-obvious cross-domain transfers. A fallback exploration quota can preserve candidate diversity.

### 10.2 Output statuses

Candidate results should distinguish `retrieved`, `aligned`, `proposed`, `validated_for_instance`, `validated_for_scope`, `rejected_under_conditions`, `inconclusive`, and `stale`. A method's success on one instance must not be promoted automatically to a broad transfer claim.

---

## 11. Candidate Localization Record

```yaml
localization_id: SML-EXAMPLE-001
target_task: async_cancellable_request_adapter
source_mtu: MTU-sync-request-v1
source_version: v1
mapping:
  reference: UTN-MAP-EXAMPLE-001
  status: proposed
relation_paths:
  - MRG-EDGE-EXAMPLE-001
calling_graph_scope:
  - request_entry
  - ui_submit_handler
  - response_commit
  - cleanup_handler
differential_regions:
  - synchronous_return_to_future
  - cancellation_propagation
  - stale_response_prevention
residuals:
  applicability:
    - cancellation_semantics_not_present
  transformation:
    - add_abort_signal
    - guard_response_commit
  validation:
    - cancellation_race_tests_missing
hard_constraints:
  - no_stale_response_commit
  - no_duplicate_side_effect
candidate_status: proposed
verification_plan:
  - deterministic_unit_tests
  - race_condition_tests
  - regression_tests
provenance:
  source: llm_assisted_analysis
  independent_validation: pending
explicit_leftovers:
  - third_party_api_cancellation_behavior
```

This record intentionally distinguishes an LLM-assisted localization proposal from an independently verified transfer. The formal schema belongs in `SPEC-003-Method-Relation-and-Localization.md`.

---

## 12. Worked Case A: AI Coding and Small-Gap Transfer

**Task:** adapt an existing synchronous request workflow into a cancellable asynchronous workflow while preventing stale responses and duplicate side effects.

**Localization sequence:**

1. UTN aligns the roles of request initiation, completion, cancellation, and state commit.
2. MRG retrieves methods with `refines` or `transfers_to` relationships to async patterns.
3. Calling Graph finds the call sites and state mutation boundaries.
4. Differential Trees identify changed interface contracts and control-flow branches.
5. MTR separates applicability issues (underlying API cancellation support), transformation requirements (new lifecycle and guards), and validation deficits (race tests).
6. Independent tests determine whether the resulting adaptation satisfies the target contract.

**Key failure:** a code patch that compiles but allows an earlier response to overwrite newer state. This is a transfer failure even if lexical and structural similarity scores were high.

**Candidate metrics:** correct adaptation rate on unseen repositories; regressions; number of inspected files; test-generation cost; runtime and token budget; persistence benefit on later related tasks.

---

## 13. Worked Case B: Robot Recovery and Multiscale Localization

**Task:** reuse learned motion fragments to recover from a fall in a new initial pose or on a different robot morphology.

Execution slices may include roll, support establishment, center-of-mass transfer, and standing stabilization. State-constraint slices track contact modes, torque limits, stability margins, and recoverability. Learning slices record how failed attempts changed the policy or segmentation.

UTN-style role alignment maps functional components such as support limb, contact surface, and center-of-mass control, without assuming identical joints. MRG links recovery skills and prerequisites. Differential localization identifies changed dynamics, actuator constraints, and contact transitions. Scoring prioritizes safe candidate sequences; CDE or a planner may explore transformations under a simulator and safety constraints.

**Critical distinction:** falling is not automatically a No Branch. A fallen state may remain recoverable. A No Branch claim must be scoped to a target, assumptions, model fidelity, recovery policy, and evidence. As capabilities improve, a previously rejected branch may be reactivated.

**Metrics:** recovery success under held-out perturbations; safety violations; adaptation sample count; simulator-to-real degradation; transfer efficiency; false rejection of recoverable states.

---

## 14. Worked Case C: Chess and Success-Pattern Localization

**Task:** select useful plans in unseen chess positions using prior successful strategic patterns.

A chess position may share a recognizable pawn structure, king-safety issue, or piece-coordination pattern with prior cases while differing tactically. SML retrieves strategic MTUs, aligns roles and constraints, and produces candidate directions such as improving a piece, controlling a file, or defending a weakness.

The evaluation must account for legal moves and opponent responses. A strategically attractive target pattern may be unreachable or tactically losing. Therefore:

- pattern similarity generates hypotheses, not certified moves;
- directional scoring must incorporate adversarial lookahead;
- a temporarily unfavorable move may be justified by a deeper continuation;
- failed analogies should update conditions on the pattern or MTU.

**Initial experiment:** a small, fully solvable game with a held-out position split. Compare SML-augmented retrieval against strong search and pattern-based baselines under matched compute budgets. Only then scale to larger chess environments.

---

## 15. Worked Case D: Beam Analysis and Boundary-Condition Transfer

**Task:** transfer a structural-analysis method from a simply supported beam to a cantilever beam.

The governing mechanics may overlap, but support constraints, reaction forces, boundary conditions, and deflection shapes differ. UTN identifies shared physical roles and units. MRG connects beam-analysis method families. Differential localization marks the boundary-condition subtree and the derived expressions that depend on it. MTR records the nontrivial derivation and independent verification required.

**Critical failure:** transferring a closed-form formula solely because both tasks are “beam bending.” Shared governing equations do not imply interchangeable solutions. Boundary conditions must be explicitly re-derived or solved, then checked against equilibrium, compatibility, and trusted analytical or numerical references.

This case tests whether SML can locate a *structural analogy with a non-obvious gap*, rather than only perform superficial template substitution.

---

## 16. Worked Case E: Scheduling and Collective Relay

**Task:** transfer a scheduling method between related instances with different fleet sizes, service windows, route constraints, or fairness requirements.

MRG relates heuristic families and previously validated adaptations. UTN aligns roles such as vehicle, job, capacity, deadline, and route. Differential localization identifies altered constraints; Calling Graph-like dependency analysis may be expressed as constraint dependency graphs rather than software calls. MTR records which feasibility conditions changed and which objective trade-offs are newly unresolved.

A successful source schedule is not necessarily feasible for the target. Validation should use an independent constraint checker, and where possible an exact solver on small instances. A Relay Piece should include source and target assumptions, instance data, objective definitions, and evidence, not merely a claimed improvement.

**Metrics:** feasibility, objective gap to optimal or best-known solutions, runtime, adaptation effort, robustness to perturbations, and negative-transfer frequency.

---

## 17. Localization, CDE, and the Method Learning Loop

SML and CDE should be assigned different primary responsibilities:

- **SML:** identify candidate methods, structural correspondences, local gaps, and promising directions.
- **CDE:** generate and search constrained state/method transformations, preserving path history, branch conditions, and termination discipline.
- **Validation:** determine whether the proposed transfer meets independent requirements.
- **Learning Ledger:** persist what succeeded, failed, or remains uncertain, including the localization features that led to the proposal.

A minimal MET loop is:

$$
\text{Observe}\rightarrow\text{Localize}\rightarrow\text{Propose}\rightarrow
\text{Validate}\rightarrow\text{Consolidate/Relay}.
$$

SML should not require a full CDE runtime for small-gap coding tasks. CDE is an optional search engine introduced when multi-step or evolving-constraint transfer demonstrably benefits from it. This keeps the first implementation small and makes component contributions measurable.

### 17.1 Localization as a learning target

Over repeated tasks, the system can learn which indices, mappings, relation types, and differential regions predict successful transfer. It can also learn when localization is unreliable and fresh exploration is preferable. This is a candidate route to **method-direction learning**, but its success must be established through out-of-sample improvement.

---

## 18. Negative Knowledge, No Branch, and Reactivation

SML must preserve a distinction between:

- **Verified impossibility under assumptions:** supported by proof or exhaustive bounded analysis.
- **Empirical failure:** a method failed on tested instances or trials.
- **Budget exhaustion:** search stopped before a conclusion.
- **Unverified mismatch:** a candidate appears incompatible but has not been tested.
- **Policy exclusion:** a candidate is disallowed by safety or governance constraints.

All five can affect search, but only the first supports a strong impossibility claim within its assumptions. Negative knowledge should include a reactivation trigger: changed constraints, new method capabilities, revised state estimates, stronger evidence, or a new target definition.

An overaggressive No Branch policy may remove the only path to a solution. Therefore, false-pruning rate and recovery after reactivation should be explicit validation metrics.

---

## 19. Evidence, Provenance, and Independent Validation

Every important localization claim should expose its source and verification state. Evidence classes may include source specifications, static analysis, execution traces, test results, mathematical derivations, simulator results, controlled experiments, expert annotations, and LLM-generated conjectures. These classes are not interchangeable.

An LLM may help propose UTN mappings, relation edges, differential regions, and tests. It should not serve as the sole validator of its own claims. A valid handoff must specify the target contract and the independent oracle where available: tests, formal checks, physical constraints, game solvers, or reproducible measurements.

### 19.1 Provenance and versioning

Localization records should refer to immutable or versioned MTUs, target specifications, tool configurations, test suites, and environmental assumptions. When a method or dependency changes, affected claims should be marked for revalidation rather than silently inherited.

### 19.2 Explicit leftover

Unknown dependencies, unverified transfer conditions, untested edge cases, and unavailable evidence must remain visible. The absence of a discovered residual is not evidence that no residual exists.

---

## 20. Candidate Conformance Rules

The following are *proposed* conformance rules for a future SML specification:

1. **SML-C01 — Versioned identity:** every localization references source MTU and target versions or immutable identifiers.
2. **SML-C02 — Explicit mapping:** source-to-target correspondences are recorded or marked unresolved.
3. **SML-C03 — Typed residuals:** applicability, transformation, and validation gaps are distinguishable.
4. **SML-C04 — Evidence status:** proposed, observed, and verified claims cannot be conflated.
5. **SML-C05 — Hard constraints:** known invariant violations cannot be overridden by aggregate similarity scores.
6. **SML-C06 — Conditional relations:** method-graph edges carry applicability conditions and direction.
7. **SML-C07 — Dependency scope:** graph-based impact analysis records coverage and blind spots.
8. **SML-C08 — Differential traceability:** localized edits link to affected contracts and validation obligations.
9. **SML-C09 — Safe abstention:** the system can return no justified candidate.
10. **SML-C10 — Independent validation:** successful transfer claims require evidence not reducible to the proposing model's assertion.
11. **SML-C11 — Scoped negative knowledge:** No Branch or rejection records specify assumptions and reactivation conditions.
12. **SML-C12 — Reproducibility:** candidate selection and verification can be reconstructed from logged versions, budgets, and evidence.
13. **SML-C13 — Negative transfer accounting:** failed transfers are measured, not discarded from reports.
14. **SML-C14 — Relay portability:** transferred records expose dependencies, assumptions, licensing, and unresolved issues.

These are candidates for `SPEC-003`, not a claim that the MET v0.1.0 repository currently conforms.

---

## 21. Testable Hypotheses

**H1 — Structured localization improves verified transfer.** Under matched model and tool budgets, SML improves correct adaptation rate on held-out small-gap coding tasks relative to retrieval-only baselines.

**H2 — Typed residuals reduce invalid reuse.** Explicit applicability and validation residuals reduce false-positive transfer decisions relative to untyped similarity ranking.

**H3 — Dependency localization reduces unnecessary edits.** Calling Graph-assisted adaptation reduces unrelated code modifications without increasing regressions.

**H4 — Differential localization improves efficiency.** Variable-granularity structural differences reduce validation cost or edit scope compared with fixed-granularity baselines.

**H5 — MRG contributes beyond semantic retrieval.** Conditional method relations improve candidate ranking on held-out tasks after controlling for repository size and model quality.

**H6 — Directional patterns improve bounded search.** On unseen game or planning states, DMT guidance improves fixed-budget decision quality compared with strong non-MET heuristic baselines.

**H7 — Negative knowledge improves search without harmful pruning.** Scoped failures reduce repeated unproductive trials while keeping false-pruning below a predefined threshold.

**H8 — Learned localization transfers across tasks.** Updating mappings or ranking rules from verified outcomes improves performance on later, disjoint task families.

**H9 — Multiscale slicing helps selected domains.** Adaptive execution/state/learning segmentation outperforms a fixed segmentation under pre-registered criteria.

**H10 — Relay preserves evidence utility.** A second agent can reproduce or appropriately reject transferred method claims with less discovery effort than starting from a description-only record.

All hypotheses admit negative outcomes. A useful research result may identify a regime where a simpler approach is superior.

---

## 22. Validation Design and Baselines

### 22.1 Phase A — Minimal, independently verifiable localization

Begin with AI coding adaptations where unit and integration tests can serve as an independent oracle. Implement a small MTU registry, a target normalization layer, simple structural retrieval, and a validation ledger. Add UTN-style mappings and dependency analysis incrementally. Do not introduce a complex graph database merely to match the conceptual architecture.

**Baselines:** LLM-only; LLM with relevant examples or RAG; LLM with repository tools and tests; LLM with a conventional call/dependency graph; LLM with a method library but no typed residuals; full SML. Match model, task access, test visibility, compute budget, and development effort as closely as practical.

### 22.2 Phase B — Structural ablation

Ablate UTN, MRG, Calling Graph, Differential Tree, residual typing, and scoring individually. Report where each component adds value and where it creates overhead. Use held-out repositories and transformations to avoid leakage through near-duplicate tasks.

### 22.3 Phase C — Directional and non-obvious transfer

Evaluate small solvable games, constrained scheduling, and mechanics problems with independent reference solutions. Include adversarial or counterexample cases designed to expose misleading structural similarity. Compare against strong search, case-based reasoning, skill-library, and learned-policy baselines appropriate to each domain.

### 22.4 Phase D — Persistent and collective learning

Test whether accumulated localization evidence improves later tasks under a frozen or controlled base model. Separate gains from additional tokens, larger memory, better test coverage, and genuine reusable transfer structure. For Relay, use a second agent or environment that did not participate in the original discovery.

### 22.5 Primary metrics

| Metric | Why it matters |
|---|---|
| Verified transfer success | Measures correct target behavior, not plausible text |
| False-positive applicability | Measures unsafe or invalid method reuse |
| Negative transfer rate | Captures harm from misleading precedents |
| Search / validation cost | Measures efficiency and practicality |
| Residual localization accuracy | Tests whether gaps were identified correctly |
| Calibration / abstention quality | Tests handling of uncertainty |
| Edit and dependency coverage | Tests structural impact localization |
| Held-out generalization | Distinguishes memorization from transfer |
| Persistent improvement | Tests actual accumulation of useful experience |
| Relay reproducibility | Tests portability across agents and contexts |

Where feasible, pre-register evaluation criteria, report confidence intervals, and publish failure cases. Avoid claiming superiority from a handful of illustrative demonstrations.

---

## 23. Relation to Existing Research

SML sits near several mature research traditions:

- **Case-based reasoning:** retrieving and adapting prior solutions to new cases.
- **Program synthesis and program repair:** locating and transforming code under specifications and tests.
- **Knowledge graphs and graph-based retrieval:** representing typed entities and relationships.
- **Type systems, static analysis, and program dependence graphs:** checking interface and dependency compatibility.
- **Hierarchical reinforcement learning and options:** reusing temporally extended skills under initiation and termination conditions.
- **Analogical reasoning and structure mapping:** aligning relational roles rather than only surface features.
- **Planning and heuristic search:** using abstractions, landmarks, and value estimates to guide candidate exploration.
- **Meta-learning and continual learning:** improving adaptation and reuse across tasks.

MET's proposed distinguishing *combination* is an explicit, evidence-bearing MTU–MTR interface with structural localization, conditional negative knowledge, independent validation, and persistent relay. This is a research program, not an established novelty result. A systematic literature review and comparative experiments are required before stronger originality claims.

### Selected orientation references

The following are background starting points rather than evidence that MET is validated:

1. Kolodner, J. L. (1993). *Case-Based Reasoning*. Morgan Kaufmann.
2. Gentner, D. (1983). Structure-mapping: A theoretical framework for analogy. *Cognitive Science*, 7(2), 155–170.
3. Sutton, R. S., Precup, D., & Singh, S. (1999). Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning. *Artificial Intelligence*, 112(1–2), 181–211.
4. Kildall, G. A. (1973). A unified approach to global program optimization. *Proceedings of the 1st ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages*.
5. Ko, A. J., Myers, B. A., & Aung, H. H. (2004). Six learning barriers in end-user programming systems. *IEEE Symposium on Visual Languages and Human Centric Computing* (relevant to locating and understanding programming structures, though not a direct MET precedent).
6. Ellis, K., Wong, C., Nye, M., Sablé-Meyer, M., Cary, L., Morales, L., Hewitt, L., Solar-Lezama, A., & Tenenbaum, J. B. (2021). DreamCoder: Bootstrapping inductive program synthesis with wake-sleep library learning. *PLDI 2021*.

The related-work section should be expanded and bibliographic details independently checked before formal publication.

---

## 24. Open Questions and Explicit Leftovers

1. **Representation dependence:** Which localization claims survive a change of programming language, robot embodiment, or problem encoding?
2. **Structural versus causal match:** When does a graph correspondence justify a transfer hypothesis, and when is it a misleading analogy?
3. **Granularity:** How can a system learn useful method boundaries without exploding the search space?
4. **Metric calibration:** Can heterogeneous residuals be compared without obscuring hard constraints?
5. **Evidence cost:** When is deeper localization cheaper than simply attempting a fresh solution?
6. **Non-obvious gaps:** How should search discover transfers that are relationally useful but lexically distant?
7. **Negative knowledge:** How can pruning remain conservative while still accelerating search?
8. **Dynamic systems:** How should localization handle nonstationary constraints and changing objectives?
9. **Method provenance:** What evidence is sufficient to promote a proposed method edge to a validated relation?
10. **LLM dependence:** Which gains persist when the underlying model changes or is held fixed?
11. **Collective Relay:** What minimal context must travel with a method to prevent silent misuse by another agent?
12. **Autonomous direction learning:** How can an agent learn which structural target to pursue without reward hacking?
13. **Safety and governance:** How should SML restrict candidate exploration when actions can cause irreversible harm?
14. **Novelty assessment:** Which elements are already subsumed by existing case-based reasoning, planning, graph retrieval, and program-analysis systems?

These leftovers should be linked to future experiments rather than resolved by unsupported assertions.

---

## 25. Conclusions and Relay Guidance

Structural Method Localization proposes a concrete interface between stored method experience and new task demands. Its key contribution is not that similar methods can be retrieved—an established idea—but that **method candidates can be accompanied by explicit semantic mappings, conditional relations, dependency paths, localized structural deltas, typed transfer residuals, and independent validation plans**.

The proposed workflow is:

$$
\boxed{\text{Find}\rightarrow\text{Align}\rightarrow\text{Locate Gap}\rightarrow\text{Prioritize}\rightarrow\text{Validate}\rightarrow\text{Learn/Relay}}
$$

The central engineering discipline is to keep a *localization hypothesis* distinct from a *verified transfer*. This permits LLMs to contribute rich implicit method knowledge without making their assertions the final arbiter of correctness. It also creates an incremental route from small-gap code adaptation to directional strategy transfer, CDE-assisted method evolution, and eventually collective method relay.

For a first implementation, prioritize the smallest verifiable subset: a versioned MTU registry, source–target mapping records, typed residuals, a modest structural index, independent tests, and a persistent evidence ledger. Add more elaborate MRG traversal, differential indexing, CDE search, and learned directional scoring only when controlled experiments justify the complexity.

**Relay invitation:** implement competing localization mechanisms under the same task and evidence contracts; publish successes, failures, costs, negative transfer, and explicit leftovers. The objective is not to defend a predetermined architecture but to determine which structural mechanisms measurably improve method transfer.

---

## Appendix A — Position in the MET Research Series

- `MET-001-From-Parameter-to-Method-Learning.md` — research motivation and testable scope.
- `MET-002-Method-Transfer-Units-and-Slicing.md` — method units, execution slices, state–constraint slices, and learning slices.
- `MET-003-Method-Transfer-Residual.md` — applicability, transformation, validation, negative knowledge, and residual lifecycles.
- **`MET-004-Structural-Method-Localization.md`** — this paper; structural discovery, alignment, and residual localization.
- `MET-005-LLM-and-Implicit-Method-Intelligence.md` — proposed role of LLMs as candidate generators and implicit method priors.
- `MET-006-Three-Levels-of-Method-Learning.md` — compositional, exploratory, and autonomous levels.
- `MET-007-Directional-Method-Transfer.md` — success patterns, method attractors, and strategy direction.
- `MET-008-Method-Learning-Loop-and-Relay.md` — validation, persistence, and collective evolution.

## Appendix B — Proposed Follow-On Specifications

- `SPEC-001-Method-Transfer-Unit-IR.md` — normative candidate MTU record.
- `SPEC-002-Method-Transfer-Residual.md` — residual typing, status, and evidence.
- `SPEC-003-Method-Relation-and-Localization.md` — UTN mappings, MRG edges, Calling Graph scopes, Differential Tree regions, and SML output contracts.
- `SPEC-004-Directional-Method-Transfer.md` — directional target and scoring contracts.
- `SPEC-005-Method-Learning-Loop.md` — orchestration and learning ledger.
- `SPEC-006-Validation-and-Conformance.md` — independent validation and conformance testing.

## Appendix C — Minimal Relay Checklist

- [ ] Target task and source MTU are versioned.
- [ ] Source–target mapping is explicit or marked unknown.
- [ ] Hard constraints are distinguished from soft similarity.
- [ ] MTR identifies applicability, transformation, and validation gaps.
- [ ] Candidate relations have conditions and provenance.
- [ ] Differential regions and dependency scope are recorded.
- [ ] Validation does not depend solely on the proposing LLM.
- [ ] Negative results and reactivation conditions are preserved.
- [ ] Performance is compared against strong, budget-matched baselines.
- [ ] Unresolved issues are carried forward as explicit leftovers.

---

*End of MET-004 — Structural Method Localization (v0.1.0).*  
*Research Relay Piece — Sizhe Tan & GPT-Obot.*
