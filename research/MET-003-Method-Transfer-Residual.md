# MET-003 — Method Transfer Residual

**MET — Method Evolution and Transfer**  
**A Structural Foundation for AI Method Learning**  
**Research Relay Piece | v0.1.0 | 2026-11-15**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research proposal and candidate contracts; not an implemented or empirically validated standard  
**License:** Apache-2.0 (proposed repository license)

---

## Abstract

A successful method in one context does not automatically solve a related task in another. Between a **source method** and a **target problem** lie differences in applicability, transformation requirements, and available validation evidence. This paper proposes the **Method Transfer Residual (MTR)** as an explicit, typed, evidence-bearing representation of those differences. Rather than treating transfer as a binary retrieval decision, MTR provides a research interface for identifying what is already reusable, what must change, what remains unknown, and what would count as verified transfer.

The proposal distinguishes three primary residual families—**Applicability Residual**, **Transformation Residual**, and **Validation Residual**—and develops their relations to Method Transfer Units (MTUs), method slicing, structural localization, Constrained Delta Evolution (CDE), directional method transfer, negative knowledge, and collective relay. It emphasizes that residuals are conditional and may be partially ordered rather than reducible to a universal scalar distance. A failed attempt can reveal useful constraints without proving global impossibility; a successful execution can close an instance-level residual without proving broad generalization. The paper provides candidate data contracts, worked cases, testable hypotheses, controlled baselines, and a staged validation program prioritizing small, independently verifiable transfers.

**Keywords:** method transfer residual; method learning; MTU; applicability; transformation; validation; negative transfer; conditional no branch; CDE; directional transfer; structural localization; evidence ledger; relay.

---

## 1. Why Method Transfer Needs an Explicit Residual

MET-001 frames method learning as the effort to turn problem-solving experience into persistent, inspectable, reusable, and evolvable knowledge. MET-002 proposes the Method Transfer Unit (MTU) and distinguishes execution, state–constraint, and learning slices. Those representations leave a crucial operational question:

> Given a source MTU and a new target task, **what exactly prevents immediate reuse, and what evidence would show that the obstacle has been overcome?**

A code module may be nearly reusable but assume synchronous execution where the target requires cancellation. A robot recovery skill may work on one platform but exceed another platform's actuator limits. A chess pattern may appear strategically attractive but fail to an opponent's tactical reply. A beam-analysis procedure may retain the same governing equations while requiring different boundary conditions.

These are not merely differences in surface similarity. They are **transfer gaps with different semantics**. Treating them as a single similarity score risks false confidence, unnecessary search, and negative transfer.

The proposed Method Transfer Residual (MTR) makes the gap itself a first-class research object. It supports four questions:

1. **Where is the gap?** Identify the relevant state, constraint, interface, relation, or evidence boundary.
2. **What kind of gap is it?** Distinguish applicability, required transformation, and verification uncertainty.
3. **What could close it?** Propose adaptations, experiments, additional observations, or alternative source methods.
4. **What was actually learned?** Persist validated changes, failures, counterexamples, and unresolved leftovers.

The claim is deliberately limited: explicit residual representation **may** improve transfer and governance. The representation alone does not establish learning gains; those must be measured against strong alternatives.

## 2. Working Definitions and Scope

### 2.1 Transfer episode

A **transfer episode** is a versioned attempt to apply or adapt a source method $M_s$ to a target task $T_t$, under context $C$, assumptions $A$, and an evidence budget $B$:

$$
\tau=(M_s,T_t,C,A,B).
$$

The source may be a single MTU, a composition of MTUs, or a candidate method extracted from an LLM, a program trace, a demonstration, or an external relay artifact.

### 2.2 Method Transfer Residual

We propose the typed residual object

$$
\mathcal R(\tau)=\bigl(R_A,R_T,R_V;\,U,\Pi,H\bigr),
$$

where:

- $R_A$: **Applicability Residual** — mismatch or uncertainty about the source method's preconditions and target context;
- $R_T$: **Transformation Residual** — changes needed in the method, its implementation, its composition, or its interfaces;
- $R_V$: **Validation Residual** — evidence still required to justify the target-specific claims;
- $U$: uncertainty annotations, including unknown or unobservable factors;
- $\Pi$: provenance, assumptions, dependencies, and versioned references;
- $H$: a history of attempted resolutions, outcomes, and revisions.

This is a **conceptual schema**, not a claim that every transfer can be represented exactly by a finite tuple.

---

![Fig-004 — Method Transfer Residual](../figures/Fig-004-Method-Transfer-Residual.png)

*Figure 004. The three residual classes governing conditional method transfer and evidence closure.*

---

### 2.3 Residual versus error

An error is a discrepancy relative to a specified output or prediction. A residual is broader: it can represent a missing precondition, an unverified invariant, an incompatible interface, a strategic obstacle, or a lack of trustworthy evidence. A residual may exist before any execution error occurs.

### 2.4 Residual versus novelty

A new target may be unfamiliar yet require no meaningful method change; conversely, a superficially similar target may invalidate a critical assumption. **Novelty, semantic distance, adaptation effort, and transfer risk are distinct quantities.**

### 2.5 Residual status

Recommended statuses are `unknown`, `identified`, `hypothesized`, `in_progress`, `resolved_for_scope`, `blocked_under_assumptions`, `refuted`, and `reopened`. `Resolved_for_scope` is intentionally narrower than an unconditional `resolved`.

## 3. Applicability Residual — Can This Method Be Used Here?

An MTU has an applicability envelope: relevant input types, environment assumptions, operating regimes, preconditions, and constraints. An applicability residual records differences between that envelope and the target.

A useful conceptual decomposition is

$$
R_A=\{r_{\mathrm{type}},r_{\mathrm{state}},r_{\mathrm{constraint}},
 r_{\mathrm{environment}},r_{\mathrm{goal}},r_{\mathrm{interaction}}\}.
$$

These fields need not be numeric. They can contain predicates, symbolic incompatibilities, confidence intervals, or unresolved questions.

### 3.1 Hard incompatibility versus soft mismatch

A hard incompatibility is a violated requirement that cannot be ignored within the current design: for example, a controller demands torque exceeding a motor's certified limit. A soft mismatch may be remediable: for example, a software method expects one naming convention and the target uses another.

The distinction is **conditional**. An adapter, hardware replacement, or revised objective may change what counts as hard.

### 3.2 Unknown is not false

An untested precondition must not be silently treated as satisfied or violated. Three-valued or richer evidence semantics are appropriate:

- **Satisfied:** supported within the specified scope;
- **Violated:** contradicted by a grounded observation or check;
- **Unknown:** insufficient evidence to decide.

This distinction prevents both reckless reuse and premature No Branch declarations.

### 3.3 Localized applicability

A method can be applicable to some sub-slices and inapplicable to others. MET should identify the **smallest defensible affected scope** rather than invalidating an entire composite MTU whenever one component differs.

## 4. Transformation Residual — What Must Change?

Even if a source method is relevant, the target may require adaptation. The Transformation Residual captures a candidate edit or a set of unresolved edit requirements.

$$
R_T=\{\delta_{\mathrm{interface}},\delta_{\mathrm{control}},
\delta_{\mathrm{structure}},\delta_{\mathrm{policy}},
\delta_{\mathrm{composition}},\delta_{\mathrm{objective}}\}.
$$

Examples include:

- **Interface:** synchronous call to asynchronous, cancellable operation;
- **Control:** changed gain, feedback schedule, or actuator model;
- **Structure:** replacing a linear pipeline with branching or recovery logic;
- **Policy:** revising action selection under a new risk profile;
- **Composition:** inserting a prerequisite MTU or reordering skills;
- **Objective:** changing the optimized quantity while preserving safety constraints.

### 4.1 Transformation plans are hypotheses

A proposed edit $\delta$ is not automatically a valid transfer. The adapted method

$$
M_t=\mathrm{Adapt}(M_s,\delta)
$$

is a **candidate** until target-specific checks establish the relevant claims. In many domains, multiple competing edits should be maintained rather than prematurely selecting one.

### 4.2 Minimal edits are not always optimal

A small edit distance can be misleading. A one-line change may violate a critical invariant; a substantial redesign may be safer and easier to verify. Thus MET should optimize **expected validated utility**, not merely edit count.

### 4.3 Transformations can alter the segmentation

The best target method may require splitting, merging, or replacing source MTU boundaries. This connects MTR to the adaptive segmentation problem in MET-002. The residual may identify not only a missing operation but a **wrong unit boundary**.

## 5. Validation Residual — What Remains Unproven?

The Validation Residual is central to MET's scientific discipline. It records the distance between a **claimed transfer** and the **evidence actually available**.

Typical evidence obligations include:

1. **Contract checks:** type, precondition, postcondition, and invariant satisfaction;
2. **Behavioral tests:** target-task success and failure behavior;
3. **Robustness tests:** sensitivity to perturbations, distribution shifts, and adversarial inputs;
4. **Comparative tests:** performance against suitable baselines under matched budgets;
5. **Reproducibility:** sufficient provenance, configuration, and random-seed reporting;
6. **Transfer tests:** success on genuinely held-out target instances or families.

A single successful trial can resolve an instance-level question but leave a large generalization residual. A formal proof can establish a narrow mathematical property while leaving deployment assumptions unverified. Conversely, an empirical success rate cannot establish an untested universal safety claim.

### 5.1 Evidence levels

Candidate labels:

| Evidence level | Interpretation | Permitted claim |
|---|---|---|
| E0 | Unchecked proposal | Candidate only |
| E1 | Static or local checks passed | Limited contract compatibility |
| E2 | Target-specific execution passed | Observed target success |
| E3 | Held-out and perturbation tests passed | Bounded generalization evidence |
| E4 | Independent replication or stronger domain assurance | Stronger scoped confidence |

These levels are **proposed reporting conventions**, not universal reliability guarantees. Domains may require different assurance criteria.

### 5.2 Independence of validation

LLMs may draft test cases and critique adaptations, but an LLM's agreement with its own proposed method is not an independent oracle. Prefer executable tests, independent reference implementations, formal checks, physical constraints, controlled simulations, or externally measured outcomes as appropriate.

## 6. Residuals Are Structured, Contextual, and Often Non-Scalar

A tempting simplification is to define a single transfer distance $d(M_s,T_t)$. Such a score can help rank candidates, but it cannot replace the residual record.

Consider two adaptations:

- Candidate A has a tiny interface mismatch but unknown safety behavior.
- Candidate B requires a larger rewrite but has strong test coverage and explicit invariants.

No context-free scalar is guaranteed to rank them correctly. We therefore recommend a **typed residual vector plus task-specific decision policy**.

For a candidate adaptation $\delta$, an illustrative decision rule is

$$
J(\delta\mid\tau)=\mathbb E[U(M_t,T_t)]
-\lambda C(\delta)-\mu\mathrm{Risk}(\delta)
-\nu\mathrm{Uncertainty}(\delta),
$$

subject to hard constraints and an evidence budget. The equation is a design scaffold; the quantities, calibration, and optimization procedure must be specified per experiment.

### 6.1 Residual dependency graph

Residuals may depend on one another. For example, validation of a robot's standing recovery is blocked until the target platform's torque limits are known; a code integration test is blocked until an asynchronous cancellation adapter exists.

A **Residual Dependency Graph (RDG)** can encode `depends_on`, `blocks`, `invalidates`, `refines`, `contradicts`, and `resolved_by` relations. This graph should link to MTUs and the broader Method Relation Graph (MRG), without assuming that all dependencies are function calls.

### 6.2 Residual conservation is not a physical law

Resolving one residual can reveal or create another. A successful interface adaptation may expose concurrency races; an improved robot posture may introduce collision risk. MET should track **residual propagation and reclassification**, not assume that total residual monotonically decreases.

## 7. Localization: Finding the Smallest Meaningful Gap

MTR becomes operational when linked to structural localization. Candidate mechanisms include:

- **UTN:** aligning names, types, roles, and semantics across contexts;
- **Method Relation Graph:** tracing dependencies, substitutions, generalizations, and contradictions;
- **Calling Graph:** locating execution and invocation dependencies;
- **Differential Trees:** narrowing changes in state, structure, or evidence;
- **Scoring / Unaligned AND:** combining heterogeneous partial matches without requiring perfect schema alignment;
- **CDE State-Containers:** preserving the state and constraint context in which a candidate delta is evaluated.

These are proposed integration roles, not claims of completed interoperability.

### 7.1 Localization procedure

A candidate pipeline is:

1. Normalize the target's goal, observable state, and constraints.
2. Retrieve plausible source MTUs by semantic and structural cues.
3. Compare entry conditions and invariants to produce $R_A$.
4. Identify mismatched interfaces, transitions, and composition to produce $R_T$.
5. Generate explicit proof and test obligations to produce $R_V$.
6. Rank candidate transfer plans using cost, uncertainty, and potential value.
7. Preserve unaddressed residuals as explicit leftovers.

The pipeline must support **abstention** when retrieval confidence is insufficient.

## 8. Residual-Driven Method Evolution with CDE

CDE provides a candidate mechanism for searching over method changes under evolving states and constraints. Let $M_t$ denote the current method hypothesis, $P_t$ its constraints, and $E_t$ accumulated evidence:

$$
(M_t,P_t,E_t)\xrightarrow{\delta_t}
(M_{t+1},P_{t+1},E_{t+1}).
$$

The transition may modify the method, the admissible search space, or the learned interpretation of the task. This is broader than tuning a fixed parameter vector, though a CDE implementation may itself use parameterized models.

### 8.1 Candidate loop

```text
Target task + candidate source MTU
    -> MTR extraction (applicability / transformation / validation)
    -> residual localization and dependency ordering
    -> generate candidate deltas or alternative MTUs
    -> execute bounded checks / tests / simulations
    -> update evidence and residual statuses
    -> retain validated method versions and failure knowledge
    -> continue, redirect, abstain, or relay
```

### 8.2 Branch memory and termination

A failed branch should record its **context, assumptions, method version, tested region, and reason**. Reusing an identical delta on an unchanged path without new information is usually wasteful and may cause loops. However, suppressing an entire family of actions because one attempt failed can discard viable solutions.

A bounded search must declare its termination rule: node budget, time budget, proof of infeasibility under explicit assumptions, convergence threshold, or verified success. Open-ended discovery is a separate research objective and cannot be inferred from the presence of a loop.

### 8.3 Residual-driven question generation

When the next useful edit is unknown, an unresolved residual can generate a focused question: “Which precondition fails?”, “What observation would distinguish the competing explanations?”, or “What small experiment would reduce uncertainty most?” This is a potential interface to AQSI; autonomous question quality remains an empirical question.

## 9. Negative Knowledge, No Branch, and Reactivation

Negative evidence is valuable only when its scope is explicit.

A robot falling after one action does not prove that the action is globally impossible. A chess move losing in one line does not prove that a strategic pattern is always bad. A software test failure does not establish that the design cannot be repaired.

We propose the record

$$
N=(\text{candidate},\text{context},\text{assumptions},
\text{failure evidence},\text{scope},\text{reopen conditions}).
$$

A **No Branch** label should mean one of the following, never an unspecified universal prohibition:

- `unsafe_under_constraints`;
- `infeasible_under_assumptions`;
- `failed_in_observed_trials`;
- `pruned_by_budget_or_policy`;
- `temporarily_unpromising`.

These statuses carry different epistemic weight. In particular, budget pruning is not evidence of impossibility.

### 9.1 Reactivation

A branch may reopen when:

- new observations alter the state estimate;
- the method or controller changes;
- constraints or goals change;
- new capabilities or Relay pieces become available;
- a previously assumed impossibility is refuted.

This is consistent with the functional **Negation Reactivation** idea explored in SCI-CON, without making any claim that consciousness is required.

### 9.2 Recovery closure versus safety closure

Robot learning illustrates why failure states require care. A fall may leave the safe operating set but remain **recoverable**. Safety invariance and finite-step recoverability are different properties. MTR should distinguish a hazardous transition from a terminal dead end and explicitly record the recovery method's own applicability and validation residuals.

## 10. Directional Method Transfer: Residuals as Search Guidance

When the exact target method is unknown, MET can use previously successful **structural patterns** as directional evidence. In chess, these may include piece coordination, king safety, or control of key squares; in robotics, stable support and recoverable posture; in software, robust cancellation and idempotency contracts.

Let $P_i$ denote a candidate success pattern, $S$ the current task state, and $a$ an action or method modification. A directional residual measures a **structured discrepancy** between the current state and the desired pattern. It is not necessarily a metric and need not decrease on every step.

An illustrative scoring form is

$$
Q(S,a,P_i)=\widehat V(S')-\alpha\widehat R(S',P_i)
+\beta\widehat F(S')-\gamma\widehat C(a),
$$

where $S'$ is a predicted successor, $\widehat V$ estimated utility, $\widehat R$ structural residual, $\widehat F$ future flexibility, and $\widehat C$ cost or risk. For adversarial games, $S'$ and the value estimate must account for opponent responses.

**Crucial limitation:** a good strategy may temporarily increase distance from a successful pattern to achieve a better eventual outcome. Directional transfer therefore requires lookahead, alternative attractors, and an ability to abandon a misleading pattern. It is not greedy nearest-neighbor matching.

The MTR role here is to state **which aspects of the successful pattern are missing, incompatible, or unverified**, then support candidate transformations and evidence collection.

## 11. Worked Case A — AI Coding: Synchronous to Cancellable Asynchronous Workflow

### 11.1 Source and target

A source MTU implements a synchronous request handler. The target must support asynchronous execution, cancellation, duplicate submissions, and deterministic cleanup.

### 11.2 Residual decomposition

| Residual | Example observation | Proposed response |
|---|---|---|
| Applicability | Source assumes one request completes before the next | Identify concurrency assumptions and state ownership |
| Transformation | No cancellation token or idempotency guard | Introduce cancellation propagation and deduplication state |
| Validation | No tests for races, retries, or partial completion | Add concurrency tests and fault injection |

A method extractor may identify the original validation logic as reusable while isolating the invocation and lifecycle portions as requiring change. This is an example of **localized rather than whole-method transfer**.

### 11.3 Acceptance criteria

Candidate checks include successful cancellation before commit, exactly-once externally visible effects under a defined idempotency contract, absence of stale state after cancellation, and deterministic test outcomes under specified interleavings. The system must state which guarantees are achievable and which are merely best-effort.

### 11.4 Negative transfer

A naive “wrap the synchronous call in a future” adaptation may pass happy-path tests but fail under duplicate requests. This illustrates why low edit distance and plausible code generation are insufficient without a Validation Residual.

## 12. Worked Case B — Robot Recovery: From Failed Motion to Reusable Skill

A robot trained in simulation may have parameterized low-level controllers but lack a reliable floor-to-standing recovery routine. Candidate MTUs might represent rolling, establishing contact support, transferring weight, and stabilizing posture.

- **Applicability Residual:** pose, friction, support geometry, actuator capability, collision envelope;
- **Transformation Residual:** action sequence, feedback policy, contact timing, MTU segmentation;
- **Validation Residual:** success rate across initial poses, disturbance tolerance, safety margin, sim-to-real uncertainty.

Execution slices describe motion phases; learning slices describe successive revisions to the recovery method. The two should be linked but not conflated.

A recorded fall may be a **recoverable intermediate state**, not a terminal No Branch. Hardware trials require safety supervision and constraints; initial research should favor simulation and bounded experiments.

**Transfer question:** Can a validated recovery MTU reduce adaptation cost on a robot with different mass distribution or joint limits, compared with training a fresh controller under matched resources?

## 13. Worked Case C — Chess: Unknown Positions and Success Patterns

A chess player routinely encounters unseen positions but uses learned strategic and tactical patterns. MET can represent such patterns as candidate directional MTUs with explicit applicability conditions and counterexamples.

Suppose a method recommends occupying an open file with a rook. Its applicability residual includes whether the file is actually accessible, whether the rook can safely occupy it, and whether immediate tactical threats override the strategic plan. Its transformation residual concerns the sequence of preparatory moves; its validation residual concerns adversarial replies and search depth.

A structurally similar position can invalidate the method because of a single tactical detail. Thus the experiment must compare MET's pattern-guided search with **strong search and heuristic baselines**, not only random play.

The desired evidence is improvement on held-out positions at fixed computation, or lower search cost at matched decision quality—not merely plausible explanations of chess plans.

## 14. Worked Case D — Beam Analysis: A Non-Obvious Boundary-Condition Gap

A simply supported beam and a cantilever beam may share governing mechanics but differ fundamentally in boundary conditions, reactions, deflection profiles, and admissible solution forms.

- **Applicability Residual:** source boundary assumptions do not hold;
- **Transformation Residual:** boundary conditions, integration constants, reaction treatment, and possibly solver representation must change;
- **Validation Residual:** analytical or independently computed checks of deflection, moments, equilibrium, and units.

A method transfer system should preserve genuinely shared mathematical structure while refusing to reuse unsupported formulas. This case tests whether structural localization improves transfer beyond superficial equation or vocabulary matching.

## 15. A Candidate MTR Record and Lifecycle Contract

The following is an **illustrative draft**, not the canonical schema; `SPEC-002` should define field types, requiredness, versioning, and conformance rules.

```yaml
mtr_id: MTR-EXAMPLE-001
schema_version: 0.1.0
source_mtu: MTU-SYNC-HANDLER-v1
target_task: ASYNC-CANCELLABLE-HANDLER
context:
  environment: test-harness-v1
  assumptions:
    - cancellation_is_cooperative
    - side_effects_require_idempotency_key
applicability:
  status: identified
  items:
    - predicate: single_request_at_a_time
      target_status: violated
      evidence_ref: TEST-CONCURRENCY-001
transformation:
  status: hypothesized
  candidates:
    - change: add_cancellation_propagation
      affected_slices: [invocation, lifecycle]
    - change: add_idempotency_guard
      affected_slices: [commit]
validation:
  status: in_progress
  obligations:
    - cancel_before_commit
    - retry_same_idempotency_key
    - concurrent_duplicate_requests
uncertainty:
  unresolved:
    - behavior_under_process_crash
negative_knowledge: []
provenance:
  proposal_source: llm_assisted_analysis
  independent_oracle: executable_test_suite
history: []
claim_scope: target_test_harness_only
```

### 15.1 Minimum lifecycle rules

1. **Identify:** create a residual record tied to a concrete source MTU and target task.
2. **Scope:** declare assumptions, affected slices, and unresolved unknowns.
3. **Hypothesize:** record one or more candidate resolutions without presenting them as facts.
4. **Test:** attach evidence from an identified validation mechanism.
5. **Update:** revise statuses and preserve failed attempts and provenance.
6. **Consolidate:** promote a candidate MTU only when stated acceptance criteria are met.
7. **Relay:** package the method, residual history, evidence, limits, and reopen conditions.

### 15.2 Versioning and invalidation

If an MTU, target specification, environment, or validation oracle changes, previously resolved residuals may become stale. MET should use versioned references and explicit invalidation rules; a historical pass is not automatically current evidence.

### 15.3 Privacy, safety, and authority

Relay artifacts may contain proprietary code, operational traces, or sensitive environment information. The system should minimize unnecessary data, track provenance and permissions, and avoid treating external method artifacts as authoritative instructions. Verification and execution privileges must be governed separately.

## 16. Learning from Residuals Rather Than Merely Recording Them

A residual ledger becomes a **learning system** only when accumulated evidence changes future decisions in a way that generalizes. Examples of candidate learning mechanisms include:

- updating MTU applicability boundaries from observed successes and failures;
- learning which adaptation families succeed under which constraints;
- refining retrieval weights or structural alignment rules;
- learning when to split or merge MTU slices;
- prioritizing validation tests by expected information gain;
- discovering recurring residual patterns that justify a new reusable MTU;
- revising directional success patterns when they cause negative transfer.

Some of these mechanisms may update explicit rules or records; others may train parameters. **Method learning and parameter learning are complementary**, not mutually exclusive.

### 16.1 What would constitute verified incremental learning?

At minimum, compare a system with persistent residual knowledge against an otherwise matched system without that accumulated knowledge, on future held-out tasks. Improvement must survive controls for increased context, extra retrieval, test budget, model changes, and task leakage.

The central claim is not that the system has a ledger, but that the ledger **causally improves subsequent transfer**.

## 17. Candidate Conformance Rules

The following are proposed for later formalization in `SPEC-002` and `SPEC-006`:

**MTR-C01 — Typed residuals.** Every transfer attempt distinguishes applicability, transformation, and validation questions, even when some are `unknown` or empty by justified inspection.

**MTR-C02 — Explicit scope.** Every residual is tied to source version, target specification, and context.

**MTR-C03 — Evidence separation.** Hypotheses, observations, test outcomes, and proven properties are distinguishable.

**MTR-C04 — No silent closure.** A residual cannot become `resolved_for_scope` solely because an LLM asserted success.

**MTR-C05 — Conditional negative knowledge.** No Branch records carry assumptions, failure type, scope, and reopening conditions.

**MTR-C06 — Traceable transformation.** A claimed adaptation links to changed MTU slices and relevant invariants.

**MTR-C07 — Validation specificity.** Test outcomes identify the exact obligation and target conditions checked.

**MTR-C08 — Nonmonotonic updates.** New evidence may reopen previously resolved residuals.

**MTR-C09 — Abstention.** The system may refuse or defer transfer when residual uncertainty or risk exceeds an explicit threshold.

**MTR-C10 — Relay completeness.** Exported knowledge includes limitations, negative evidence, and validation status—not only successful outputs.

**MTR-C11 — Budget accounting.** Candidate generation, retrieval, testing, and human intervention costs are measured.

**MTR-C12 — Generalization discipline.** Claims about transfer improvement require held-out evaluation and suitable baselines.

## 18. Testable Hypotheses

**H1 — Localization efficiency.** Typed MTRs reduce the time or search cost needed to identify a transfer-blocking condition relative to unstructured notes under matched budgets.

**H2 — Transfer quality.** MTR-guided adaptation improves held-out task success or reduces cost compared with LLM-only and LLM-plus-tools/testing baselines.

**H3 — Negative transfer control.** Explicit applicability and validation residuals reduce inappropriate reuse of superficially similar methods.

**H4 — Persistent learning.** Reusing a versioned residual ledger improves later transfer on unseen task families beyond gains attributable to extra examples or context length.

**H5 — Adaptive segmentation.** Residual-localized splitting or merging of MTUs outperforms fixed segmentation for at least some task distributions, after accounting for overhead.

**H6 — Directional search.** Residual-aware success-pattern guidance improves decision quality at fixed search budget in selected planning environments, compared with strong heuristic baselines.

**H7 — Negative knowledge reactivation.** Conditioned failure records with explicit reopening criteria improve recovery from changed environments compared with permanent blacklisting.

**H8 — Relay utility.** Transferring method-plus-residual-plus-evidence packages across agents improves target adaptation relative to transferring method descriptions alone.

These are hypotheses, not reported experimental results.

## 19. Validation Roadmap and Baselines

### Phase A — Small-gap software transfer

**Task family:** controlled interface adaptations (synchronous to asynchronous, cancellation, retries, schema evolution).  
**Oracle:** executable test suites, property checks, and fault injection.  
**Baselines:** (B0) LLM-only; (B1) LLM plus retrieval; (B2) LLM plus tools/tests; (B3) LLM plus unstructured persistent notes; (B4) LLM plus typed MTR and MTU registry.  
**Metrics:** held-out pass rate, time/cost to validated solution, number of failed iterations, false-confidence rate, residual localization accuracy, and maintenance of invariants.

### Phase B — Directional and non-obvious transfer

**Task family:** small-board games, constrained scheduling, and boundary-condition changes.  
**Oracles:** exact game solvers where tractable, independent schedulers or feasibility checks, and analytical/independent numerical solutions.  
**Baselines:** strong search with standard heuristics, tool-assisted LLMs, and pattern retrieval without explicit residual typing.  
**Metrics:** quality at fixed search budget, negative transfer, pattern selection calibration, and successful cross-instance adaptation.

### Phase C — Learning and relay

**Task family:** sequentially revealed task distributions and cross-agent transfers.  
**Design:** freeze base-model versions, randomize task order, prevent benchmark leakage, and compare ledger-enabled versus ledger-disabled systems.  
**Metrics:** forward transfer, retention, cumulative compute, robustness to changed assumptions, and usefulness of negative evidence.

### 19.1 Ablations

At minimum, remove one component at a time: applicability typing, transformation typing, validation obligations, negative knowledge, dependency graph, directional guidance, and persistence. An apparent MET advantage should not be attributed to MTR if it is explained by additional test calls or a larger prompt.

### 19.2 Stopping and failure criteria

A prototype should be reconsidered if typed residual extraction is too unreliable, the overhead exceeds gains, localization does not outperform simpler representations, or transfer improvement disappears under matched strong baselines. Negative results are legitimate Relay outcomes when reproducible.

## 20. Relation to Existing Research

The proposed MTR is related to several established areas:

- **Transfer learning and domain adaptation:** characterize differences between source and target tasks, but often through learned representations or distributional assumptions.
- **Program synthesis, program repair, and counterexample-guided inductive synthesis (CEGIS):** use specifications and counterexamples to refine candidate programs.
- **Hierarchical reinforcement learning and options:** represent temporally extended skills with initiation and termination conditions.
- **Case-based reasoning:** retrieve, adapt, and retain solutions across related cases.
- **Constraint solving and model-based planning:** expose feasibility conditions, state transitions, and search obligations.
- **Software verification and assurance cases:** distinguish implementation claims from supporting evidence.
- **Meta-learning and continual learning:** investigate adaptation across tasks and preservation of acquired capability.

MET does **not** claim to originate these ideas. Its proposed research contribution is a common, explicit **residual contract spanning applicability, method transformation, and validation**, linked to versioned method units, localization structures, negative knowledge, and cross-agent relay. Whether this integration offers measurable benefits is the experimental question.

### Selected background references

1. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning*. Artificial Intelligence, 112(1–2), 181–211.
2. Pan, S. J., & Yang, Q. (2010). *A survey on transfer learning*. IEEE Transactions on Knowledge and Data Engineering, 22(10), 1345–1359.
3. Minton, S. (1990). *Quantitative results concerning the utility of explanation-based learning*. Artificial Intelligence, 42(2–3), 363–391.
4. Solar-Lezama, A., Tancau, L., Bodik, R., Seshia, S., & Saraswat, V. (2006). *Combinatorial sketching for finite programs*. ASPLOS XII.
5. Finn, C., Abbeel, P., & Levine, S. (2017). *Model-agnostic meta-learning for fast adaptation of deep networks*. ICML.
6. Ellis, K., et al. (2021). *DreamCoder: Bootstrapping inductive program synthesis with wake-sleep library learning*. PLDI.

References are contextual starting points; they do not establish empirical support for the MET-specific hypotheses.

## 21. Open Questions and Explicit Leftovers

1. **Representation completeness:** Which residual types are genuinely general, and which require domain-specific extensions?
2. **Granularity:** When is a residual attached to an MTU, a sub-slice, a composition, or an entire task?
3. **Comparability:** Can partial orders or calibrated multi-objective scores replace misleading scalar gap measures?
4. **Evidence semantics:** How should probabilistic, symbolic, empirical, and human judgments coexist without conflation?
5. **Counterfactuals:** How can a system distinguish a causal transfer obstacle from a correlated failure signal?
6. **Residual discovery:** Can LLM-generated residual hypotheses be audited efficiently enough to justify their cost?
7. **Branch reopening:** What evidence should trigger reactivation, and how can repeated failures be prevented?
8. **Cross-domain transfer:** Which structural roles persist when vocabulary, physical dynamics, or objectives change?
9. **Method identity:** When does a large transformation yield a new MTU rather than a version of the old one?
10. **Directional misguidance:** How should the system detect and abandon attractive but unreachable success patterns?
11. **Collective relay:** How can evidence provenance, permissions, and conflicting negative knowledge be reconciled?
12. **Evaluation:** Which tasks are sufficiently hard to demonstrate real transfer but sufficiently controlled for causal attribution?
13. **Autonomy:** What additional contracts are required before residual-driven question generation or method evolution can be trusted without human review?
14. **Theory:** Under what restricted assumptions can residual-guided search provide completeness, safety, or sample-efficiency guarantees?

These questions remain open in v0.1.0 and should not be silently answered by future documentation without evidence.

## 22. Conclusions and Relay Guidance

The Method Transfer Residual is proposed as the **missing explicit interface between retrieving an old method and justifiably using it in a new context**. Its three principal components answer distinct questions:

- **Applicability:** Does the old method's operating envelope match the new task?
- **Transformation:** What must change in the method or its composition?
- **Validation:** What evidence is still needed before the transfer claim is warranted?

The broader research opportunity is to make these residuals localizable, actionable, versioned, and reusable. A residual can direct an edit, generate a test, reveal a flawed segmentation boundary, motivate a new method, or prevent unsafe negative transfer. Its value lies not in terminology but in whether accumulated residual knowledge improves future adaptation under controlled comparison.

**Relay recommendation:** Start with small-gap, independently testable software adaptations. Persist both successes and conditional failures. Only after establishing measurable benefits should the program extend to directional search, robot recovery, non-obvious physical transfers, and autonomous method evolution.

> **A method becomes transferable not merely when it has succeeded before, but when the gap between its demonstrated conditions and a new task can be identified, addressed, and verified.**

---

## Appendix A — Suggested Links to the MET Series

- **MET-001:** From Parameter to Method Learning — research thesis, scope, and learning loop.
- **MET-002:** Method Transfer Units and Slicing — method representation and multi-scale boundaries.
- **MET-003:** Method Transfer Residual — typed transfer gaps and evidence lifecycle (this paper).
- **MET-004:** Structural Method Localization — UTN, method relations, Calling Graph, and differential trees.
- **MET-005:** LLM and Implicit Method Intelligence — proposal generation, latent method priors, and independent validation.
- **MET-006:** Three Levels of Method Learning — compositional, exploratory, and autonomous research tiers.
- **MET-007:** Directional Method Transfer — success patterns, search direction, and strategic learning.
- **MET-008:** Method Learning Loop and Relay — consolidation, persistence, and collective transfer.

## Appendix B — Proposed Follow-On Specifications

- `SPEC-001-Method-Transfer-Unit-IR.md` — canonical MTU representation.
- `SPEC-002-Method-Transfer-Residual.md` — canonical MTR schema and lifecycle.
- `SPEC-003-Method-Relation-and-Localization.md` — graph and localization contracts.
- `SPEC-004-Directional-Method-Transfer.md` — success-pattern and directional scoring contracts.
- `SPEC-005-Method-Learning-Loop.md` — orchestration and ledger contracts.
- `SPEC-006-Validation-and-Conformance.md` — evidence, acceptance, and comparative evaluation.

**End of MET-003 — Method Transfer Residual (v0.1.0).**
