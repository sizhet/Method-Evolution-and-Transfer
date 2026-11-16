# MET-002 — Method Transfer Units and Slicing

**MET — Method Evolution and Transfer**  
**A Structural Foundation for AI Method Learning**  
**Research Relay Piece | v0.1.0 | 2026-11-15**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed representation and research design; not an implemented or empirically validated standard  
**License:** Apache-2.0 (proposed repository license)

---

## Abstract

For method learning to become an inspectable and transferable engineering process, the system must decide **what counts as a method unit**, **where a method begins and ends**, and **what evidence justifies reusing it elsewhere**. This paper proposes the **Method Transfer Unit (MTU)** as a typed, evidence-bearing representation of a reusable transformation, and develops a multi-scale theory of **method slicing**. A slice need not coincide with a line of code, a fixed time interval, or a visible action. It may instead capture an executable operation, a state-and-constraint transition, or a change in the method itself across learning episodes.

The paper distinguishes **execution slices**, **state–constraint slices**, and **learning slices**; examines their mappings; proposes minimum MTU fields and relations; and defines candidate segmentation, merging, and validation rules. Examples span AI code adaptation, robot recovery, chess strategy, and structural-mechanics boundary conditions. The proposal integrates the structural ideas of Constrained Delta Evolution (CDE), object-centric representation, method relations, and Method Transfer Residuals (MTRs) without assuming that any particular representation is universally optimal. A staged research plan asks whether explicit MTU boundaries and adaptive segmentation improve held-out transfer under controlled compute and evidence budgets.

**Keywords:** method transfer unit; method slicing; execution slice; learning slice; state–constraint transition; adaptive segmentation; residual; CDE; hierarchical skills; parameterized policy; method evolution; validation.

---

## 1. The Representation Problem

MET-001 introduces a program for studying whether problem-solving experience can be converted into structured, persistent, verifiable, and transferable method knowledge. This immediately creates a representation problem. A method is often visible only through a sequence of decisions and outcomes. A successful program, robot trajectory, or chess game is a *trace* of behavior; it is not automatically a reusable method.

Three questions must be kept separate:

1. **Extraction:** What transferable regularity, if any, does a trace support?
2. **Boundary selection:** Which portion of the trace or control structure should become a method unit?
3. **Transfer:** Under which new conditions does that unit retain its intended effect?

A fixed-size snapshot is insufficient for all three. A slice must carry **conditions, transformations, relations, invariants, residuals, and evidence**. In particular, a successful outcome under one condition does not establish general applicability.

### 1.1 Working definition

A **Method Transfer Unit (MTU)** is a versioned representation of a candidate reusable method with:

- a goal or intended effect;
- an explicit applicability boundary;
- an implementation or transformation interface;
- an observable outcome contract;
- relations to other methods and contexts;
- known limitations and unresolved transfer residuals;
- provenance and validation evidence.

An MTU may reference executable code, a learned controller, a planning rule, a proof procedure, a human instruction, or a combination. **An MTU is not necessarily executable by itself**; when execution is unavailable, its representation must disclose that limitation.

---

![Fig-003 — Method Transfer Unit and Slicing](../figures/Fig-003-Method-Transfer-Unit-and-Slicing.png)

*Figure 003. Proposed method-transfer-unit structure and three complementary slicing perspectives.*

---

### 1.2 Method versus instance

A particular robot rising from the floor at time $t$ is an execution instance. A parameterized recovery skill applicable to a defined family of initial poses is a candidate method. A general instruction such as “establish stable support before lifting the center of mass” is a higher-level method hypothesis. These objects differ in scope and evidentiary burden; they should not be conflated.

## 2. MTU as a Typed Intermediate Representation

We propose the conceptual form

$$
M = (G,S,P,T,O,I,R,\Delta,E,V),
$$

where:

| Symbol | Field | Meaning |
|---|---|---|
| $G$ | Goal | Intended task effect or target condition |
| $S$ | State interface | Relevant observations, state abstractions, and input/output types |
| $P$ | Preconditions | Applicability assumptions and required capabilities |
| $T$ | Transformation | Code, policy, operator, plan, or method-generation rule |
| $O$ | Outcome contract | Expected postconditions, termination, and failure signals |
| $I$ | Invariants | Safety, semantics, conservation laws, or other preserved properties |
| $R$ | Relations | Calls, composes, refines, substitutes, depends on, transfers from/to |
| $\Delta$ | Residual | Known or hypothesized applicability, adaptation, and validation gaps |
| $E$ | Evidence | Tests, traces, measurements, counterexamples, and provenance |
| $V$ | Version and governance | Identity, revision, confidence policy, and lifecycle status |

This extends the compact MET-001 notation by separating **outcome contract** and **version governance** from the transformation and evidence fields. It is a conceptual model, not yet a canonical serialization format. `SPEC-001` should establish normative field definitions and conformance tests.

### 2.1 Minimal viable MTU

The first prototype should not require all fields to be fully populated. It should, however, require a clearly identified goal, input/context boundary, proposed transformation, testable outcome, provenance, and evidence status. Unknowns must be **explicit**, not silently interpreted as success.

```yaml
method_id: MTU-ROBOT-RECOVERY-001
version: 0.1.0
status: proposed_unverified
goal: reach_stable_standing_region
state_interface:
  inputs: [body_pose, contact_state, joint_state]
  outputs: [body_pose, contact_state, stability_estimate]
preconditions:
  - supported_contact_configuration
  - available_joint_torque_within_limits
transformation:
  kind: parameterized_policy
  reference: recovery_policy_candidate
outcome_contract:
  success: stable_standing_for_required_duration
  failure: [unsafe_contact, timeout, actuator_limit]
invariants:
  - joint_and_contact_safety_constraints
relations:
  composes: [MTU-ESTABLISH-SUPPORT, MTU-RISE-AND-BALANCE]
residuals:
  applicability: unknown_for_new_body_morphology
  adaptation: unmeasured
  validation: requires_independent_trials
evidence:
  provenance: conceptual_example
  trials: 0
  status: no_empirical_support
```

This example is intentionally *not* a claim that a particular recovery controller has been built or tested.

### 2.2 Method identity is contextual

Two methods with identical code may behave differently under different physical constraints or execution environments. Conversely, different implementations may satisfy the same behavioral contract. Therefore, identity should distinguish:

- **Artifact identity:** exact implementation or stored content;
- **Contract identity:** goal, applicability, and observable effect;
- **Lineage identity:** origin, adaptation history, and evidence;
- **Context identity:** relevant environment and capability assumptions.

Deduplication based solely on text or embedding similarity is unsafe. Method equivalence should be scoped to a stated contract and evidence standard.

## 3. Three Kinds of Slicing

The word *slice* is useful only if the boundary criterion is explicit. We propose three complementary types.

### 3.1 Execution slicing: what happens during a run?

An **execution slice** is a bounded segment of an operational trace or procedure. Examples include a function call, a robot's support-establishment maneuver, or a chess tactical sequence. Its boundary may be marked by a call/return, a state event, a subgoal completion, or a control handoff.

Execution slices are useful for replay, debugging, instrumentation, and candidate MTU extraction. Yet **a trace segment alone is not a method**: its applicability and causal contribution must be inferred and tested.

### 3.2 State–constraint slicing: what changed in the reachable world?

A **state–constraint slice** captures a transition in both system state and the constraints governing feasible actions:

$$
(S_t,C_t) \xrightarrow{a_t,\,\delta_t} (S_{t+1},C_{t+1}).
$$

Here $C_t$ may include physical contact constraints, resource limits, interface contracts, or strategic restrictions. In the broader CDE formulation, constraints may themselves evolve; they need not be static throughout the episode.

For a robot, changing from back contact to hand-and-knee support is more informative than an arbitrary half-second interval. For code, changing from synchronous completion to cancellable asynchronous execution may alter the contract and error-handling constraints. For a beam model, changing support boundary conditions changes the admissible solution space even when governing equations remain related.

A state–constraint slice is especially valuable when the **same visible action** has different consequences under different constraints.

### 3.3 Learning slicing: how did the method change?

A **learning slice** describes a revision in a method representation or its selection policy across trials:

$$
(M_k,E_k) \xrightarrow{\delta_k^{\mathrm{learn}}} (M_{k+1},E_{k+1}).
$$

Examples include revising a robot recovery strategy after discovering an unstable contact order; adding a cancellation invariant to a code-adaptation method; or changing a chess strategy's applicability conditions after a counterexample.

Learning slices record **hypothesis → attempted modification → observation → evidence update**. They must distinguish a genuine improvement from an untested proposal. They are the natural substrate for the MET Learning Ledger.

### 3.4 The three slices are not interchangeable

| Question | Execution slice | State–constraint slice | Learning slice |
|---|---|---|---|
| Primary axis | Time or operation | Feasible-state structure | Experience and method revision |
| Boundary event | Call, phase, subgoal | Contact, invariant, capability, constraint change | Evidence-driven method update |
| Typical artifact | Trace / callable skill | Transition contract | Versioned adaptation record |
| Main risk | Overfitting to a single trace | Missing latent constraints | Confusing iteration with learning |
| MET role | Candidate extraction | Applicability and transfer | Persistent improvement |

One execution may contain several state–constraint transitions. One learning revision may be informed by many executions. A single method may span multiple learning episodes. **MET must preserve these many-to-many mappings** rather than force every slice into one universal timeline.

## 4. Multi-Scale Method Hierarchies

Methods often form a hierarchy:

$$
\text{task} \rightarrow \text{subgoals} \rightarrow \text{skills} \rightarrow \text{controls} \rightarrow \text{parameters}.
$$

For robot recovery, a task-level MTU may compose posture transition, support establishment, rising, and balance maintenance. Each skill may call a parameterized controller. In software, a high-level migration method may compose interface transformation, concurrency control, testing, and rollback. In chess, a strategic plan may invoke positional motifs and tactical calculation.

### 4.1 Parameter learning remains inside the method stack

Let a low-level skill be $\pi_{\theta}(a\mid s,g)$, a learned policy conditioned on state and subgoal. An MTU can wrap this policy with an entry contract, termination condition, safety invariants, and empirical evidence. Consequently:

$$
\text{MTU} \supseteq \text{structural contract} + \text{optional parameterized implementation}.
$$

This is an implementation pattern, not a universal identity. Neural parameter learning may already acquire sophisticated reusable skills, and a purely symbolic MTU may perform poorly. MET's empirical question is whether the *explicit wrapper, composition, and ledger* add transfer value beyond strong learned-policy baselines.

### 4.2 Composition contracts

For $M_A$ followed by $M_B$, composition is admissible only if the postconditions of $M_A$ establish the required preconditions of $M_B$, or an explicitly verified bridging operation closes the gap:

$$
O_A \models P_B \quad \text{or} \quad \exists B_{A\to B}\text{ with validated bridge contract}.
$$

A successful historical sequence is evidence for possible composition, not proof of safe composition under new conditions. Composition must also check invariants and cumulative costs.

### 4.3 Graph relations

The **Method Relation Graph (MRG)** should distinguish edges such as `calls`, `composes`, `requires`, `refines`, `specializes`, `substitutes`, `contradicts_under`, and `transfers_to`. Each relation should carry scope and evidence. Calling Graphs can provide one subset of these relations, but **method dependency is broader than function calling**. UTN-style semantic alignment and differential-tree localization are candidate aids, not substitutes for validation.

## 5. Adaptive Method Segmentation

Fixed boundaries are convenient for humans but may be inefficient for learning or transfer. MET therefore proposes **Adaptive Method Segmentation (AMS)**: the system may propose to split, merge, or re-bound MTUs when evidence indicates a better decomposition.

### 5.1 Candidate boundary signals

Useful signals include:

- a new subgoal becoming achievable;
- a qualitative change in constraints or controllability;
- a change in error mode or residual distribution;
- a stable reusable subprocedure across different tasks;
- a repeated interface mismatch at a particular handoff;
- a change in which features predict success.

These are **hypotheses for boundaries**, not automatic proof of a useful unit.

### 5.2 A provisional objective

Given a segmentation $\mathcal P$, consider:

$$
J(\mathcal P) = \alpha\,\widehat{L}_{\mathrm{transfer}}(\mathcal P)
+\beta\,C_{\mathrm{interface}}(\mathcal P)
+\gamma\,C_{\mathrm{storage}}(\mathcal P)
+\eta\,C_{\mathrm{validation}}(\mathcal P).
$$

Here $\widehat{L}_{\mathrm{transfer}}$ estimates held-out transfer loss; the remaining terms penalize interface, storage, and validation costs. The goal is not maximal fragmentation but **a useful tradeoff between reuse and complexity**. Estimates must be derived without leaking held-out evaluation cases into segmentation selection.

### 5.3 Split, merge, retain, and retire

A proposed split should show that the child units have meaningful independent contracts or improve transfer. A merge should show that the combined unit reduces handoff costs without hiding important failure modes. A boundary may also remain unchanged when evidence is inconclusive. Deprecated units should retain lineage and counterexamples so that the learning history is not erased.

AMS itself is a learning hypothesis. Its value should be tested against fixed human-authored boundaries and simpler segmentation baselines.

## 6. Case Study A — AI Coding as the Initial Low-Hanging Fruit

Suppose an existing synchronous operation must be adapted into a cancellable, duplicate-safe asynchronous interface. An LLM can propose code changes, but the method to be retained may be decomposed into:

1. identify the original contract and side effects;
2. identify concurrency, cancellation, and idempotency requirements;
3. transform control flow and state management;
4. test races, cancellation timing, duplicate requests, and error propagation;
5. retain a validated adaptation rule with known limitations.

**Execution slices** correspond to concrete edits and tests. **State–constraint slices** correspond to contract changes, such as adding cancellation semantics. **Learning slices** capture revisions after failed tests reveal previously missed races.

An MTU may store the general adaptation pattern, but should not automatically transplant it into unrelated codebases. Applicability residuals include runtime semantics, threading model, side-effect guarantees, and test coverage.

The strongest early evaluation compares LLM-only, LLM+retrieval, LLM+tools/testing, and LLM+MET under equalized budgets. Success means improved performance on **new adaptation tasks**, not merely successful reproduction of the original example.

## 7. Case Study B — Robot Recovery and Action Closure

Robot recovery illustrates why action slicing and learning slicing differ. A controller may learn through reinforcement learning, imitation, trajectory optimization, classical control, or combinations of these. MET does not replace those methods; it proposes an explicit layer for capturing reusable skills and their conditions.

### 7.1 A possible recovery hierarchy

$$
\text{ground pose} \to \text{establish support} \to \text{shift center of mass}
\to \text{rise} \to \text{stabilize}.
$$

These are **candidate conceptual phases**. Actual optimal segmentation depends on morphology, actuation, contacts, and learned behavior. A real controller may use continuous transitions that do not align with human labels.

### 7.2 No Branch is conditional

A fall, unsuccessful attempt, or temporarily inaccessible posture is **not automatically a permanent No Branch**. A state may become recoverable after the system learns a new maneuver, acquires a tool, or changes constraints. Store negative knowledge as a conditional claim:

$$
N=(\text{state region},\text{action family},\text{conditions},\text{evidence},\text{revisit trigger}).
$$

This enables *negation reactivation*: re-evaluate an earlier exclusion when assumptions change. A failed trial is evidence about that trial and its conditions, not proof of universal impossibility.

### 7.3 Two kinds of closure

**Safety closure** concerns a set $K$ that a controlled system can keep invariant under admissible actions. **Recoverability closure** concerns states from which a policy can return to a target set $G$ in finite time, under stated disturbances and resource limits. They are distinct. A robot may safely remain crouched without being able to stand; it may also temporarily enter a risky posture yet remain recoverable.

These concepts are related to viability theory, reachability, and control invariance. MET's proposed contribution is not inventing closure theory but **representing verified recovery procedures and their boundaries as transferable method knowledge**.

### 7.4 Safety and evidence

Initial experiments should use simulation with explicit collision, joint-limit, energy, and timeout constraints. Real-world deployment requires additional safety engineering and cannot be inferred from simulation success alone. A successful recovery MTU should report trial distributions, starting-state coverage, disturbance robustness, and failure cases.

## 8. Case Study C — Chess and Directional Method Slices

A chess player rarely encounters an identical previously studied position. Reusable knowledge often concerns **structural motifs**, **strategic conditions**, and **plans**, rather than complete memorized games. An MTU might encode “contest an open file when entry squares and king safety permit,” with conditions, candidate moves, opponent responses, and counterexamples.

A **Directional Method Transfer (DMT)** unit may reference a family of favorable target structures, provisionally called a **method attractor**. This is an engineering metaphor, not a claim that chess positions form a proven dynamical attractor. The transfer residual measures mismatch between the current position and a target pattern, subject to reachability and adversarial search.

Crucially, a good move need not decrease superficial distance to the target on every ply. Sacrifices, prophylaxis, and temporary retreats may improve long-horizon prospects. Therefore, method slices must preserve **conditional strategy and lookahead**, not merely a monotonic similarity score.

For early experiments, small games with exact solvers provide a more reliable oracle than subjective assessments of chess plans. A directional MTU must outperform strong search and pattern-based baselines under controlled budgets before its incremental value is claimed.

## 9. Case Study D — Structural Mechanics Boundary Conditions

A simply supported beam and a cantilever may share governing physical principles but differ in boundary conditions, reaction forces, and admissible solution forms. A method slice that only stores a familiar formula will transfer incorrectly. A stronger MTU stores:

- the governing equations and assumptions;
- boundary and loading conditions;
- the derivation or numerical method;
- invariant physical constraints;
- applicability limits and validation checks.

The **transfer residual** is not merely lexical difference between problem descriptions. It includes the mismatch in mathematical constraints and solution structure. This case illustrates why MTU contracts should describe *what makes a method valid*, not just *what outputs it produced previously*.

## 10. Method Slicing as a Localization Problem

An unfamiliar task presents two linked localization questions:

1. **Method localization:** Which existing MTUs may help?
2. **Boundary localization:** At which point should the retrieved method be split, adapted, or bridged?

UTN-like semantic alignment may locate related roles or names; MRG may expose dependencies and transfer lineage; differential trees may isolate changed constraints and localized failures; CDE may explore candidate state/method revisions. No single tool guarantees correct localization. Candidate matches must be checked against the MTU's applicability contract and evidence.

A useful retrieval result is not simply “similar method found,” but:

```text
candidate MTU
  + matched goal and structural conditions
  + unmatched preconditions
  + required bridge/adaptation
  + known counterexamples
  + validation plan
```

This explicitly exposes the **Method Transfer Residual (MTR)** and avoids treating retrieval confidence as execution correctness.

## 11. Learning Slices, Evidence, and Versioned Lineage

A learning slice should record at minimum:

| Field | Purpose |
|---|---|
| Parent method/version | Establish lineage |
| Triggering task and context | Preserve conditions |
| Observed residual or failure | Explain why revision was attempted |
| Proposed delta | Identify what changed |
| Validation protocol | Separate proposal from evidence |
| Outcome and uncertainty | Prevent unjustified promotion |
| New version and relation | Enable replay, rollback, and relay |

An update should not be promoted merely because an LLM explains it persuasively or because it passed a single familiar test. Independent tests, counterexamples, and held-out evaluations are essential. Negative results should remain discoverable with their conditions and potential reactivation triggers.

### 11.1 The method-learning loop

$$
\text{Observe/Question}
\to \text{Localize}
\to \text{Slice/Adapt}
\to \text{Execute/Validate}
\to \text{Consolidate/Relay}.
$$

A loop's existence does not prove learning. **Learning evidence** requires improvement on later, previously unseen tasks relative to appropriate baselines, with the costs of extraction, indexing, validation, and retrieval included.

### 11.2 Relay contract

An MTU Relay Piece should include its representation, scope, dependency manifest, validation evidence, known failure modes, and revision history. Transfer to another agent or robot requires re-checking assumptions; success in the originating environment does not automatically confer portability.

## 12. Proposed Conformance Rules

The following are candidates for `SPEC-001` and `SPEC-006`, not claims of implemented compliance.

**C-01 — Explicit boundary:** Each MTU declares its entry and outcome conditions, or marks them unknown.

**C-02 — Typed implementation:** The transformation identifies whether it is executable code, parameterized policy, procedural instruction, or unimplemented hypothesis.

**C-03 — Evidence status:** Proposed, tested, validated-for-scope, contradicted, and retired states are distinguishable.

**C-04 — Residual preservation:** Applicability, adaptation, and validation gaps are not silently discarded during transfer.

**C-05 — Relation provenance:** Composition and transfer edges identify supporting evidence and assumptions.

**C-06 — Version lineage:** Splits, merges, and revisions preserve parent links and reproducible change descriptions.

**C-07 — Conditional negative knowledge:** No Branch claims retain conditions and possible reactivation criteria.

**C-08 — Independent validation:** LLM-generated judgments do not replace task-appropriate oracles.

**C-09 — Budget accounting:** Method extraction and maintenance costs are included in evaluation.

**C-10 — Explicit leftover:** Unsupported contexts, unresolved failure modes, and unverified assumptions remain visible.

## 13. Testable Hypotheses

| ID | Hypothesis | Primary evaluation |
|---|---|---|
| H-MTU-01 | Contract-bearing MTUs improve held-out reuse compared with unstructured example retrieval | Transfer success at matched cost |
| H-MTU-02 | State–constraint boundaries transfer better than fixed temporal slices on tasks with changing feasibility | OOD robustness and adaptation cost |
| H-MTU-03 | Recording learning slices improves future debugging and adaptation over storing only final successful methods | Time-to-fix and repeated-failure rate |
| H-MTU-04 | Adaptive segmentation outperforms fixed human boundaries for at least some task families | Held-out performance net of overhead |
| H-MTU-05 | Explicit residuals reduce harmful negative transfer | Failure severity and detection rate |
| H-MTU-06 | Multi-scale MTUs improve compositional transfer over flat method catalogs | Compositional generalization and cost |

Each hypothesis may be falsified. A negative result should narrow the conditions under which a proposed MET mechanism is useful rather than be explained away by redefining success.

## 14. Validation Roadmap

### Stage 0 — Representation consistency

Create a small set of hand-authored MTUs from existing verifiable coding tasks. Test schema consistency, provenance, versioning, and retrieval of explicit residuals. **Deliverable:** a minimal MTU registry and conformance suite.

### Stage 1 — Fixed slicing baseline

Compare whole-task examples, function-level slices, and state/contract-change slices for related coding tasks. Keep LLM, tools, tests, and inference budget matched. **Deliverable:** an initial estimate of whether slice boundaries matter.

### Stage 2 — Adaptive segmentation

Permit evidence-driven split/merge proposals while preserving lineage. Evaluate on held-out tasks and count maintenance overhead. **Deliverable:** evidence for or against adaptive boundaries.

### Stage 3 — Multi-domain transfer

Use a small exact-solver game, simulated robot recovery, or bounded mechanics problems to test whether the same MTU contract is expressive across domains. Do not interpret a common schema as proof of cross-domain method transfer. **Deliverable:** domain-specific results and explicit limits.

### Stage 4 — Collective relay

Transfer MTUs between distinct agents, environments, or controller morphologies. Measure revalidation requirements, adaptation residuals, and failure modes. **Deliverable:** a scoped relay protocol and reproducibility report.

## 15. Relation to Existing Research

MET's proposed method slicing intersects established work in **hierarchical reinforcement learning and options**, **program slicing and modular software design**, **skill discovery**, **case-based reasoning**, **program synthesis**, **experience replay**, and **continual learning**. It must not present hierarchical skills, program modules, or reusable procedures as inventions of MET.

The research distinction to investigate is narrower: **can one explicit, evidence-bearing representation connect execution boundaries, changing constraints, learning revisions, and transfer residuals across task families in a way that measurably improves future adaptation?** This remains an open empirical question.

### Selected background references

1. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*. Artificial Intelligence, 112(1–2), 181–211.
2. Weiser, M. (1981). *Program Slicing*. Proceedings of the 5th International Conference on Software Engineering, 439–449.
3. Kolodner, J. L. (1992). *An Introduction to Case-Based Reasoning*. Artificial Intelligence Review, 6, 3–34.
4. Barto, A. G., & Mahadevan, S. (2003). *Recent Advances in Hierarchical Reinforcement Learning*. Discrete Event Dynamic Systems, 13, 41–77.
5. Ellis, K., et al. (2021). *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning*. Proceedings of PLDI 2021.
6. Wang, G., et al. (2023). *Voyager: An Open-Ended Embodied Agent with Large Language Models*. arXiv:2305.16291.

These references identify adjacent lines of work; they do not establish the novelty or effectiveness of the MET proposal.

## 16. Open Questions and Explicit Leftovers

1. **Unit identity:** When are two context-dependent policies meaningfully the same method?
2. **Causal extraction:** How can a successful trace be distinguished from incidental correlations?
3. **Boundary discovery:** Which signals reliably identify useful slice boundaries across domains?
4. **Scope calibration:** How much evidence is needed to promote a method from local success to reusable skill?
5. **Representation overhead:** When do rich MTU contracts cost more than they save?
6. **Continuous control:** Can discrete MTU boundaries preserve essential properties of continuous feedback policies?
7. **Non-monotonic progress:** How should a method represent temporary movement away from an attractive goal structure?
8. **Negative knowledge:** What evidence warrants a No Branch claim, and when must it be revisited?
9. **Transfer validity:** How can adaptation residuals be estimated without relying on self-confirming LLM judgments?
10. **Meta-segmentation:** Can an agent learn *how to segment methods* without evaluation leakage or unbounded search?
11. **Collective governance:** How are conflicting MTUs reconciled across independent agents?
12. **Method learning claim:** What evidence separates genuine cumulative improvement from increasingly large retrieval stores?

## 17. Conclusions and Relay Guidance

Method learning requires more than collecting successful traces. It requires **units whose boundaries are meaningful, whose conditions are explicit, whose transformations can be examined, whose residuals survive transfer, and whose usefulness can be independently tested**.

This paper proposes MTUs and three complementary slices: **execution**, **state–constraint**, and **learning**. It further proposes multi-scale composition and adaptive segmentation, while treating their effectiveness as hypotheses. Parameterized controllers and LLMs remain legitimate method implementations and candidate generators; MET's additional layer is intended to make selected experiences **addressable, versioned, and transferable with evidence**.

**Relay instruction:** Start with low-risk, independently verifiable tasks. Preserve unsuccessful and ambiguous evidence. Compare against strong baselines. Promote a slicing mechanism only when it yields measured gains on unseen tasks after accounting for its costs. Let the structure evolve through verified deltas, not through untested architectural expansion.

---

### Series Cross-References

- **MET-001:** From Parameter Learning to Method Learning — framing, boundaries, and program-level hypotheses.
- **MET-003 (planned):** Method Transfer Residual — taxonomy and bridging logic.
- **MET-004 (planned):** Structural Method Localization — UTN, MRG, Calling Graph, differential trees.
- **MET-005 (planned):** LLM and Implicit Method Intelligence — extraction, proposal, and independent verification.
- **MET-007 (planned):** Directional Method Transfer — success patterns and strategic search.
- **SPEC-001 (planned):** Normative MTU IR schema and conformance examples.
- **SPEC-006 (planned):** Validation and Conformance — evidence levels and baseline protocols.

**Research note:** This document is a specification-oriented proposal for a research Relay Piece, not a claim of deployed or independently validated AI method-learning capability.
