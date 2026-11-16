# MET-008 — Method Learning Loop and Relay

**Project:** MET — Method Evolution and Transfer  
**Series:** Research Relay Piece · MET v0.1.0  
**Status:** Research proposal; architecture, contracts, and empirical claims require implementation and independent validation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**License:** Apache-2.0

## Abstract

Method Evolution and Transfer (MET) proposes a structural approach to **persistent, verifiable method learning**: transform problem-solving episodes into explicit, evidence-bearing Method Transfer Units (MTUs); identify Method Transfer Residuals (MTRs) between previously demonstrated conditions and new tasks; localize relevant methods and relations; propose and test adaptations; and retain only appropriately qualified learning artifacts for subsequent reuse and collective Relay. This eighth paper integrates the preceding seven research papers into a **Method Learning Loop** spanning observation and questioning, structural localization, candidate generation, execution and independent validation, consolidation, and transfer. The loop is not itself evidence of learning. MET must demonstrate improvements on held-out tasks under controlled compute, retrieval, and evaluation budgets, while accounting for negative transfer, nonstationarity, provenance, and failed or inconclusive trials. We define the lifecycle of method artifacts, a reference architecture, handoff contracts, promotion and reactivation policies, a minimal implementation profile, measurable hypotheses, and a phased research program. We distinguish method reuse from method adaptation, method discovery, and improvement of the learning process itself. The intended contribution is a **specification-first, residual-first, validation-driven research interface** for investigating how LLMs, tools, structured intelligence, CDE, directional search, and collective learning can support persistent method evolution—without assuming a new foundation model, consciousness, or autonomous recursive self-improvement has already been achieved.

**Keywords:** method learning loop; method transfer unit; method transfer residual; structural localization; directional method transfer; CDE; method ledger; independent validation; persistent learning; negative knowledge; collective Relay; reproducibility; method evolution.

## 1. The Integration Problem

A method-learning system must do more than solve one problem well. It must determine **what was learned**, under which conditions it was learned, whether that experience can help on a different task, how the required changes can be located and tested, and how validated results can survive beyond the original interaction. This is an integration problem across representation, retrieval, execution, evidence, and governance.

The preceding MET papers developed complementary parts:

| Paper | Primary contribution to the proposed loop |
|---|---|
| MET-001 | Research question: can explicit method experience provide measurable transfer gains beyond strong parameter-based systems? |
| MET-002 | MTU IR, execution slices, state–constraint slices, learning slices, and adaptive segmentation |
| MET-003 | Applicability, transformation, and validation residuals; conditional failure and reactivation |
| MET-004 | Structural Method Localization (SML): UTN, MRG, Calling Graph, differential localization, and scoring |
| MET-005 | LLM implicit method prior, candidate generation, extraction, and strong LLM-centered baselines |
| MET-006 | Compositional reuse, exploratory discovery, and possible autonomous improvement of learning procedures |
| MET-007 | Directional Method Transfer (DMT), conditional success patterns, Method Attractors, and strategy learning |

MET-008 proposes an operational relationship among these components. **The architecture is a hypothesis about useful coordination**, not a claim that the listed components have already been implemented or empirically integrated.

### 1.1 The central proposition

> A system may improve its future problem-solving capability by retaining independently checked, condition-aware method experience and using that experience to localize, generate, validate, and revise methods for new tasks.

This proposition is falsifiable. An explicit method registry may be redundant, costly, brittle, or harmful relative to a sufficiently capable LLM with retrieval, tools, tests, and planning. The evaluation must permit that result.

### 1.2 What this paper does not claim

- A successful output is not automatically a learned method.
- A stored method is not automatically transferable.
- A relevant retrieved method is not a verified transfer.
- A passing test suite is not universal correctness.
- A completed learning loop is not proof of net learning.
- An expanding registry is not proof of improved generalization.
- A method-learning system need not expose or alter the LLM's internal parameters.
- Consciousness, subjective experience, and open-ended RSI are not prerequisites for MET's first experiments.

---

![Fig-001 — MET Grand Architecture](../figures/Fig-001-MET-Grand-Architecture.png)

*Figure 001. Proposed MET architecture: conditional method representation, residual-aware localization, validation, and evidence-carrying relay.*

---

![Fig-007 — Method Learning Loop](../figures/Fig-007-Method-Learning-Loop.png)

*Figure 007. Evidence-gated method learning loop, including validation, persistence, and relay.*

---

## 2. A Unified Object Model

The Method Learning Loop should operate on identifiable, versioned artifacts rather than on undocumented narrative impressions. At minimum, it needs five artifact families.

### 2.1 Task and environment record

A task record contains the goal, observations, environment version, constraints, available actions or tools, success criteria, permitted validation procedures, and uncertainty. It distinguishes **task requirements** from assumptions proposed by an agent.

### 2.2 Method Transfer Unit (MTU)

An MTU is a conditional, reusable description of a transformation or strategy. A conceptual representation is:

$$
M=(G,S,P,T,O,I,R,\Delta,E,V),
$$

where $G$ is goal, $S$ state interface, $P$ preconditions, $T$ transformation or policy, $O$ expected outcomes, $I$ invariants, $R$ relations, $\Delta$ residual information, $E$ evidence, and $V$ version/provenance. This is a conceptual tuple, not yet a canonical serialization schema; SPEC-001 will fix field-level requirements.

An MTU can reference executable code, a parameterized policy, a plan, a search heuristic, or a human-readable procedure. These forms have different validation affordances. No single representation should be assumed universally sufficient.

### 2.3 Method Transfer Residual (MTR)

A residual records a **qualified gap** between a candidate method's demonstrated conditions and the target task:

1. **Applicability residual:** uncertain or violated preconditions, environment assumptions, and scope.
2. **Transformation residual:** missing or incompatible operations, representations, dependencies, or control policies.
3. **Validation residual:** missing evidence, untested claims, inadequate coverage, or unresolved safety constraints.

A residual should carry a status, evidence source, uncertainty, affected interfaces, proposed resolution, and recheck trigger. Residual magnitude need not be a single scalar; in many cases it is a structured set of obligations.

### 2.4 Method Relation Graph (MRG)

The MRG captures typed, conditional, evidence-bearing relations: `calls`, `depends_on`, `refines`, `substitutes`, `composes_with`, `generalizes`, `contradicts_under`, `transfers_to`, and `derived_from`. A Calling Graph is a useful specialized view, but not every method relationship is a call. UTN-like semantic alignment and differential trees can help identify candidate relations and local changes; they do not establish validity on their own.

### 2.5 Learning Ledger and Relay Package

The **Learning Ledger** is an append-only or audit-preserving record of hypotheses, retrievals, candidates, tests, failures, approvals, revisions, and outcomes. A **Relay Package** is a portable, scoped export of selected MTUs, residuals, evidence, and dependency information. A package must distinguish observations from inferences and validated results from proposals.

## 3. The Method Learning Loop

The proposed canonical loop is:

$$
\boxed{\text{Observe/Question}\rightarrow\text{Localize/Retrieve}\rightarrow\text{Bridge/Generate}\rightarrow\text{Execute/Validate}\rightarrow\text{Consolidate/Relay}}
$$

Feedback can return to any earlier stage. The sequence is a **logical protocol**, not a requirement that every implementation execute five separate software services.

### 3.1 Stage A — Observe and Question

**Input:** target task, environment state, constraints, previous evidence.  
**Output:** normalized task record, uncertainties, candidate questions, validation objectives.

An LLM or other model may summarize a task, extract candidate preconditions, propose questions, and identify possible analogies. AQSI may later prioritize information-seeking actions. However, inferred facts must remain explicitly distinguished from observed facts. A task with inadequate observability may require measurement or clarification rather than method transfer.

**Exit gate A:** goals and minimum test criteria are recorded; unknowns are not silently converted to facts.

### 3.2 Stage B — Localize and Retrieve

**Input:** task record, MTU registry, MRG, indexes, prior ledger entries.  
**Output:** ranked candidate methods, relationship paths, applicability assessments, unresolved residuals.

Localization can combine lexical/embedding retrieval, UTN semantic roles, graph relations, differential subtrees, and constraint filters. It should preserve multiple candidates when evidence is weak. A high similarity score cannot override a known safety invariant or incompatible precondition.

**Exit gate B:** candidate identities, retrieval rationale, and compatibility uncertainty are retained. No candidate is labeled verified merely because it was retrieved.

### 3.3 Stage C — Bridge and Generate

**Input:** candidates and residuals.  
**Output:** proposed adaptation, composition, new MTU, or exploratory plan with explicit hypotheses.

Small-gap bridging may change an interface, a parameter, or a local subroutine. Non-obvious transfer may require new intermediate methods, different boundary conditions, or a changed goal decomposition. CDE can provide a proposed search substrate for evolving candidate state/method containers and constraints. DMT may bias exploration toward evidence-bearing success patterns, while allowing temporary movement away from those patterns.

**Exit gate C:** each candidate has a stated intended effect, assumptions, change trace, expected failure modes, and validation plan. A model-generated rationale is not evidence of correctness.

### 3.4 Stage D — Execute and Independently Validate

**Input:** candidate method and validation plan.  
**Output:** observed results, test traces, counterexamples, uncertainty, and decision evidence.

Validation should use task-appropriate independent or externally checkable evidence: executable tests, formal constraints, simulators, physical measurements, game solvers, expert review with explicit criteria, or controlled experiments. Independence is a **property of the evidence process**, not merely the use of a second LLM. For stochastic methods, report repeated trials and confidence intervals where practical.

**Exit gate D:** outcomes are labeled `passed`, `failed`, `inconclusive`, or `not_run` with scope. A passing test supports only the tested claim under recorded conditions.

### 3.5 Stage E — Consolidate and Relay

**Input:** candidate, residual resolutions, validation evidence, dependencies, lineage.  
**Output:** accepted or quarantined MTU version, updated graph/ledger, optional Relay Package.

Promotion requires a declared evidence threshold. Failures may still be valuable as conditional negative knowledge. Inconclusive results must not be promoted as successes. The system should preserve prior versions and support rollback, revocation, revalidation, and reactivation when assumptions change.

**Exit gate E:** an artifact has an explicit status and provenance; any downstream reuse can discover its limits.

## 4. A State Machine for Method Artifacts

Suggested states:

```text
OBSERVED
   |
   v
EXTRACTED -> CANDIDATE -> UNDER_TEST
                |             | \
                |             |  -> INCONCLUSIVE
                |             v
                |           VERIFIED (scoped)
                |             |
                v             v
             REJECTED      PROMOTED -> RELAYED
                |             |
                v             v
         NEGATIVE_KNOWLEDGE  SUPERSEDED / REVOKED
                |             |
                +----> REACTIVATION_CANDIDATE
```

These states are illustrative; `VERIFIED` is always **claim-scoped**. A method can be verified for one environment and unverified for another. `REJECTED` may refer to a specific adaptation, not the universal impossibility of the underlying method. Reactivation should require a documented change in conditions, evidence, or capabilities.

### 4.1 Promotion invariants

A promoted artifact should have:

- Stable identity and version, plus derivation lineage.
- Explicit task and environment scope.
- Preconditions and constraints sufficient for intended reuse.
- At least one independent, reproducible evidence record for its promoted claim.
- Known residuals and limitations, including negative-transfer warnings.
- Dependencies and permissions appropriate to its distribution.
- A rollback or supersession path.

This is a proposed minimum; regulated or safety-critical settings may require substantially stronger controls.

### 4.2 No Branch is conditional

A failed branch may mean an infeasible action, a budget-exhausted search, an unsafe trajectory, an unreachable target under a particular model, or simply an unsuccessful attempt. These are different claims. In robotics, falling is not necessarily terminal if recovery is possible; in chess, a line dismissed under one evaluation may become relevant after a change in position or search depth. MET should never collapse all these conditions into a permanent universal prohibition.

## 5. Residual-Driven Learning Rather Than Residual Collection

Residuals are useful only when they influence decisions and can be checked. For each candidate transfer, record:

$$
\mathcal R(M,T)=\bigl(R_{app},R_{trans},R_{val}\bigr),
$$

where $T$ is the target task. Each component can be a set of obligations with severity, uncertainty, and evidence, rather than a numerical distance.

A useful loop asks:

1. Which residual blocks transfer now?
2. Which residual is actionable with available tools and evidence?
3. What minimal change could reduce it?
4. What new residual might that change introduce?
5. How will we know whether the change helped?

**Residual reduction is not sufficient**: a method may satisfy a local compatibility checklist yet reduce overall task quality. The objective is independently measured target performance under constraints, not simply fewer unresolved fields.

### 5.1 Explicit Leftover

Every loop iteration should preserve unresolved obligations. Suggested fields are `leftover_id`, `affected_claim`, `reason`, `required_evidence`, `risk`, `next_trigger`, and `owner_or_relay_target`. This prevents unfinished questions from disappearing behind a successful narrative.

## 6. Method Slicing Across Execution and Learning

MET-002 distinguishes three complementary segmentations:

- **Execution slices:** the steps or control phases performed by a method.
- **State–constraint slices:** meaningful changes in state, contact, feasibility, invariants, or available actions.
- **Learning slices:** revisions of the method itself across trials, including failure explanations and validated improvements.

A robot's rise from the floor can be segmented into support acquisition, posture transition, and stabilization. Separately, its *learning history* may contain failed contact choices, revised controllers, new recovery options, and evidence about where each option works. The two timelines should be linked but not conflated.

### 6.1 Adaptive segmentation

Segmentation is itself a hypothesis: splitting a method may improve localization and transfer but also increase coordination overhead and error propagation. Candidate splits or merges should be evaluated on held-out tasks using transfer success, execution cost, interface complexity, and failure recovery. Do not treat finer granularity as automatically superior.

### 6.2 Parameterized policies inside MTUs

An MTU can invoke a neural policy $\pi_\theta$. The learned parameters may implement motor control or high-level decisions, while the MTU makes entry conditions, exit conditions, dependencies, evidence, and reuse boundaries explicit. Parameter learning and method learning are **compatible descriptions at different interfaces**, not mutually exclusive classes of intelligence.

## 7. Directional Method Transfer Inside the Loop

DMT becomes especially relevant when no existing MTU directly solves a target. A conditional Method Attractor describes a family of favorable states or method structures, together with applicability evidence and known counterexamples. A Directional Transfer Residual describes obstacles to reaching or exploiting that family.

The direction policy should consider **value, reachability, uncertainty, constraints, future optionality, and cost**. It must not assume that progress is monotonic in a geometric or semantic distance. A chess sacrifice, robot crouch, or temporary software refactor may move away from an apparent target while enabling a better future path.

A conceptual candidate ranking is:

$$
Q(s,a,P)=\widehat V(s',P)-\lambda\widehat{Risk}(s,a)
-\mu\widehat{Cost}(a)+\nu\widehat{OptionValue}(s'),
$$

where $P$ is a conditional success pattern and $s'$ is a predicted successor. This is a design sketch, not a calibrated universal formula. Adversarial tasks require opponent responses; stochastic environments require uncertainty-aware evaluation; constrained tasks may need hard feasibility gates before ranking.

### 7.1 Direction learning as a distinct artifact

A **Directional Transfer Rule** may record: under conditions $C$, exploring target pattern $P$ tended to outperform alternatives according to evidence $E$, with counterexamples $N$. Such rules can be learned, revised, and relayed without claiming they always apply. A method registry may therefore store both *how to act* and *which directions have been worth investigating*.

## 8. LLM–MET Division of Labor

LLMs can contribute to observation summaries, method extraction, semantic alignment, candidate proposals, test generation, counterexample search, and explanation. Their pretrained capabilities may supply a rich **implicit method prior**, but a behavioral ability does not establish a particular internal representation or a consciousness mechanism.

A practical hybrid workflow is:

```text
LLM / tools / observations
          |
          v
MTU extraction + structural localization
          |
          v
Residual-aware adaptation + CDE/DMT proposals
          |
          v
Independent task-specific evaluation
          |
          v
Versioned registry + learning ledger + Relay
```

The LLM must also be treated as a **strong baseline**. If a model with the same context budget, retrieval, tools, tests, and planning already performs as well as MET, an additional explicit method layer has not yet demonstrated incremental value.

### 8.1 Preventing self-confirmation

Generating a method, generating its tests, and grading those tests with the same unconstrained model can produce circular evidence. Use independent specifications, hidden test sets, executable checkers, or external measurements when possible. LLM-based critique can improve candidate quality but is not a substitute for ground-truth checks.

### 8.2 Memory versus learning

Persisting a transcript is memory; storing an MTU is structured memory; retrieving and reusing it is transfer behavior. **Learning gain** requires a controlled demonstration that prior experience improves later performance, cost, robustness, or sample efficiency on suitable held-out tasks. A system can possess an impressive ledger and still fail this test.

## 9. Reference Architecture

The following components are logical roles; an MVP may implement several roles in one small program.

| Component | Responsibility | Primary artifact |
|---|---|---|
| Task Normalizer | Record goals, constraints, observability, environment | Task record |
| MTU Registry | Versioned method definitions and interfaces | MTU |
| Method Index / SML | Retrieve and rank structurally relevant methods | Localization report |
| MRG / UTN adapters | Relations, semantic roles, dependencies | Typed graph links |
| Residual Analyzer | Diagnose applicability, transformation, validation gaps | MTR report |
| Proposal Engine | Compose, adapt, generate, or explore methods | Candidate version |
| CDE / DMT adapters | Constrained search and directional exploration | Search trace |
| Validation Engine | Independently check claims under recorded conditions | Evidence record |
| Learning Ledger | Audit decisions, failures, promotion, lineage | Event log |
| Relay Export/Import | Transfer scoped artifacts between agents or repositories | Relay Package |

**Design rule:** avoid introducing a subsystem until a task, test, or observed residual justifies its cost. For v0.1.0, a minimal MTU store, simple retrieval, adaptation routine, test harness, and ledger may be sufficient.

## 10. Minimal Interfaces and Handoff Contracts

A possible end-to-end handoff envelope:

```yaml
schema_version: met-loop-proposal-0.1
run_id: run-example-001
task:
  id: task-example-001
  environment_version: env-v1
  goal: adapt_sync_interface_to_async
  success_criteria_ref: tests/heldout-contract.yaml
retrieval:
  candidates: [mtu-sync-adapter-v2]
  rationale_status: proposed
residuals:
  applicability: [cancellation_semantics_unknown]
  transformation: [awaitable_boundary_missing]
  validation: [race_conditions_untested]
proposal:
  candidate_id: mtu-async-adapter-candidate-v1
  lineage: [mtu-sync-adapter-v2]
validation:
  status: not_run
  evaluator_ref: null
consolidation:
  decision: pending
  explicit_leftovers: [race_conditions_untested]
relay:
  export_status: blocked_pending_validation
```

The example is illustrative, **not** a validated SPEC-005 schema. The dedicated SPEC documents should define required fields, enum values, compatibility and error handling. Do not silently convert `null`, `unknown`, and `not_run` into `passed`.

### 10.1 Required handoff questions

At each interface, ask: What is asserted? Who or what asserted it? What evidence supports it? Under which conditions? What changed from the previous version? Which obligations remain unresolved? Can another agent reproduce the result without trusting the original narrator?

## 11. Collective Relay and Cross-Agent Transfer

--

![Fig-009 — Collective Method Relay](../figures/Fig-009-Collective-Method-Relay.png)

*Figure 009. Evidence-carrying collective method relay with recipient-side validation and versioned feedback.*

---

Relay should transmit **portable learning evidence**, not merely persuasive descriptions. A useful package includes:

1. MTU identity, version, license, author/provenance, and scope.
2. Input/output interfaces, assumptions, invariants, dependencies, and environment requirements.
3. Method body or a resolvable reference, plus any necessary parameters.
4. MTRs, known failure conditions, negative-transfer warnings, and reactivation triggers.
5. Validation protocols, observed outcomes, uncertainty, and reproducibility instructions.
6. Related MTUs, directional rules, graph links, and explicit leftovers.

The receiver must **re-localize and revalidate** for its own environment. A robot with different actuators or a software service with different cancellation semantics cannot inherit a donor's validation status without checking applicability.

### 11.1 Relay as an experimental variable

Compare recipients given: no donor information, raw successful trajectories, textual advice, retrieved examples, MTU packages, and MTU packages with residual/evidence metadata. Hold total information and compute budgets as comparable as practical. Measure whether structured Relay improves transfer beyond ordinary communication.

### 11.2 Governance and trust boundaries

Imported methods are untrusted until screened. They may contain executable code, unsafe assumptions, corrupted dependencies, misleading tests, or fabricated provenance. A Relay importer should enforce permissions, isolate execution, verify signatures or hashes where appropriate, and quarantine artifacts that fail conformance checks. This is an interface requirement, not a claim that MET solves software supply-chain security.

## 12. Three Levels of Learning in One Loop

The same loop can support distinct levels of ambition:

**Level 1 — Compositional:** reuse and locally adapt known MTUs, with verified improvement on similar but unseen tasks. This is the preferred MVP.

**Level 2 — Exploratory:** discover methods or intermediate structures not already available in the registry, using residuals, DMT, CDE search, and independent evaluation.

**Level 3 — Autonomous evolution:** improve method-learning procedures themselves—retrieval, segmentation, scoring, experiment selection, or validation policy—and show that these improvements generalize. This is a long-term hypothesis, not a feature conferred merely by a self-modifying loop.

Promotion between levels should depend on **demonstrated capability**, not on terminology or architecture diagrams. A Level 2 discovery may later become a routine Level 1 MTU; a proposed Level 3 modification may be rejected or rolled back.

## 13. Worked Example A — Small-Gap AI Coding

**Target:** adapt a previously working synchronous request handler to an asynchronous interface with cancellation and duplicate-submission constraints.

**Observation:** capture interface signatures, side effects, ordering requirements, and tests.  
**Localization:** retrieve prior handler-adaptation MTUs and dependency graph slices.  
**Residuals:** missing `await` boundaries, uncertain cancellation semantics, race conditions, and inadequate test coverage.  
**Generation:** propose minimal adaptations or compose existing MTUs.  
**Validation:** compile, run independent behavioral tests, concurrency checks, and hidden cases.  
**Consolidation:** retain only the scope-verified adapter with explicit race-condition leftovers if any.  
**Relay:** package the adapter's conditions and test evidence for a different codebase.

**Primary metric:** held-out task success at matched total token, tool, retrieval, and testing cost. Secondary metrics include debugging iterations, regression count, and negative transfer.

## 14. Worked Example B — Robot Recovery and Action Closure

**Target:** recover from a set of fallen postures to stable standing in simulation.

A low-level controller may be learned through reinforcement learning, imitation learning, or conventional control. MET need not replace it. The method layer can represent posture-transition MTUs, contact-state preconditions, recovery regions, failure conditions, and validated compositions.

**Execution slices:** establish support, transfer weight, stabilize.  
**State–constraint slices:** contact changes, torque limits, balance feasibility, recoverability.  
**Learning slices:** failed attempts, modified control options, newly discovered recovery paths.

A fall is not necessarily a No Branch: it may be a recoverable intermediate state. A **recoverable action closure** is meaningful only relative to a defined dynamics model, action set, safety constraints, and recovery goal. Do not infer a general closed safe set from a finite sample of successful trajectories.

**Primary metric:** recovery success on unseen postures and perturbations, with safety and simulation-to-real limitations reported separately. **MET-specific metric:** whether explicit method reuse accelerates learning of a *new* recovery or movement task beyond the underlying controller alone.

## 15. Worked Example C — Chess and Success Patterns

**Target:** improve decisions in unfamiliar positions using conditional strategic patterns such as king safety, piece coordination, or favorable pawn structures.

The method layer stores patterns with counterexamples, applicability conditions, and candidate strategic transformations. DMT can propose promising directions; search must account for opponent responses. A method may temporarily sacrifice material or worsen a local feature to achieve a stronger future position. Thus, monotonic pattern-distance reduction is neither necessary nor sufficient.

Start with a small, fully solvable board game or constrained chess endgames. Compare against strong heuristic search, transposition tables, learned evaluation, pattern databases, and matched-budget search without MET metadata. Evaluate win/draw/loss or optimality regret, nodes expanded, and calibration of directional predictions.

## 16. Worked Example D — Beam Boundary Conditions

**Target:** transfer a beam-analysis method from a simply supported beam to a cantilever beam.

The shared governing equations do not imply interchangeable solutions. The boundary conditions, reaction forces, integration constants, and sometimes loading assumptions change. A candidate method should preserve the shared physical law while recording a transformation residual at the boundary-condition interface.

Independent analytical solutions, dimensional checks, and numerical comparisons can verify the adaptation. The case is useful precisely because superficial semantic similarity is high while the necessary structural modification is substantive.

## 17. Worked Example E — Scheduling and Cross-Task Relay

**Target:** adapt a scheduling strategy across changes in fleet size, service windows, fairness requirements, and route constraints.

An MTU may encode a decomposition heuristic or repair operator, not a complete schedule. Residuals identify changed hard constraints and objective tradeoffs. CDE-style search may generate candidate modifications; independent solvers or feasibility checkers assess results. Relay experiments can compare transfer of raw solutions, heuristics, and condition-aware MTUs.

**Primary metrics:** feasible-solution rate, objective quality under matched time budgets, robustness to changed constraints, and evidence of reduced warm-start cost. No single scheduling score should silently merge incompatible objectives.

## 18. Evaluation: What Would Count as Method Learning?

A credible evaluation must separate **task performance**, **transfer benefit**, **persistence**, and **learning-to-learn improvement**.

### 18.1 Strong baselines

At minimum, where applicable:

- LLM-only with matched prompt and inference budget.
- LLM plus retrieval or examples.
- LLM plus tools, tests, and repair loops.
- Conventional search, planning, RL, or program-synthesis baselines.
- MET with method retrieval but **without** residual metadata.
- MET with residual metadata but **without** directional rules.
- Full proposed MET variant.

The ablations are important: an apparent gain may come entirely from more retrieval, extra computation, or better tests rather than from explicit method representations.

### 18.2 Data partitions and leakage control

Use disjoint source tasks, development tasks, and held-out target tasks. Where feasible, include distribution shifts and adversarially selected transfer cases. Prevent test leakage through prompt examples, method registry entries, cached answers, or repeated tuning on the final evaluation set. Log model versions and tool availability.

### 18.3 Metrics

| Dimension | Candidate measurement | Failure interpretation |
|---|---|---|
| Transfer quality | Held-out success, reward, regret, or correctness | Negative transfer or overfitting |
| Efficiency | Total compute, tokens, wall time, tool calls, test cost | Gains vanish after accounting for overhead |
| Sample efficiency | Trials to reach a target quality threshold | No advantage over ordinary training |
| Persistence | Benefit retained across sessions and delayed tasks | Experience stored but not usable |
| Reusability | Success across multiple target families | Artifact too task-specific |
| Calibration | Predicted versus observed transfer success | Unreliable confidence or scoring |
| Robustness | Perturbation and constraint-shift performance | Brittle applicability assumptions |
| Safety | Constraint violations, unsafe actions | Method unsuitable despite nominal success |
| Relay benefit | Recipient improvement with matched information budget | Packaging adds no incremental value |
| Meta-learning | Improvement of the learner on later unseen task families | Mere growth of method inventory |

### 18.4 Operational learning-gain criterion

Let $J$ be a predeclared target-task performance metric, and let $C$ include retrieval, proposal, validation, and storage costs. A study may report:

$$
\Delta J=\mathbb E[J(\text{MET on held-out tasks})]
-\mathbb E[J(\text{strong matched baseline})].
$$

The expectation should be estimated over repeated tasks or trials with uncertainty intervals. A positive $\Delta J$ at **unmatched** cost is not sufficient to establish an efficiency gain. Report both quality and cost rather than hiding their tradeoff in a single unexplained scalar.

### 18.5 Failure as a legitimate outcome

If the registry grows while held-out performance stays flat, the experiment does **not** demonstrate useful method learning. If MET improves one task family but harms another, report the negative transfer. If the validation budget is too small to distinguish outcomes, label the result inconclusive.

## 19. Candidate Conformance Rules

These rules are **proposed** for later formalization in SPEC-005 and SPEC-006; they are not currently implemented guarantees.

| ID | Proposed rule |
|---|---|
| MET-LOOP-C01 | Every run has a stable ID and a versioned task/environment description. |
| MET-LOOP-C02 | Observed facts, inferred facts, and unresolved unknowns are distinguishable. |
| MET-LOOP-C03 | Retrieved candidates preserve source IDs, versions, and ranking rationale. |
| MET-LOOP-C04 | Applicability, transformation, and validation residuals are independently representable. |
| MET-LOOP-C05 | Candidate generation records lineage and the change hypothesis. |
| MET-LOOP-C06 | Validation records the evaluator, conditions, result, and evidence scope. |
| MET-LOOP-C07 | `not_run`, `failed`, and `inconclusive` cannot be promoted as `passed`. |
| MET-LOOP-C08 | A method is not promoted beyond its demonstrated scope. |
| MET-LOOP-C09 | Negative knowledge retains its conditions and reactivation triggers. |
| MET-LOOP-C10 | Method versions can be superseded or revoked without erasing lineage. |
| MET-LOOP-C11 | Relay imports are untrusted until local conformance and applicability checks. |
| MET-LOOP-C12 | The ledger retains failures, aborted branches, and evaluation overhead. |
| MET-LOOP-C13 | Directional rules carry evidence, counterexamples, and applicability bounds. |
| MET-LOOP-C14 | Safety-critical hard constraints cannot be overridden by similarity scores alone. |
| MET-LOOP-C15 | Experimental claims identify baselines, held-out splits, budgets, and uncertainty. |
| MET-LOOP-C16 | Explicit leftovers are exportable and are not silently resolved by summary generation. |

## 20. Testable Hypotheses

**H1 — Explicit reuse:** Condition-aware MTU reuse improves held-out small-gap adaptation success or efficiency relative to matched LLM-plus-tools and retrieval baselines.

**H2 — Residual utility:** Structured MTR annotations reduce incorrect transfers or unnecessary search compared with equivalent MTU retrieval without residual annotations.

**H3 — Localization value:** Typed method relations and differential localization improve candidate ranking or reduce validation cost beyond embedding-only retrieval at comparable budgets.

**H4 — Learning slices:** Retaining learning-history slices improves subsequent adaptation or failure diagnosis compared with retaining successful execution traces alone.

**H5 — Negative knowledge:** Conditional No Branch records reduce repeated invalid exploration without suppressing valid reactivation after task conditions change.

**H6 — Directional value:** Evidence-bearing Method Attractors improve matched-budget search on unseen states beyond conventional heuristic/pattern baselines.

**H7 — Adaptive segmentation:** Task-conditioned splitting/merging of MTUs improves cross-task reuse over fixed-granularity libraries, net of interface overhead.

**H8 — Persistent gain:** Method experience acquired in earlier sessions improves performance on later held-out tasks without changing base-model parameters.

**H9 — Relay gain:** Evidence-bearing Relay Packages produce better recipient transfer than equally budgeted raw examples or textual advice.

**H10 — Meta-method improvement:** A system that revises its localization or segmentation policy exhibits improvement on new task families beyond gains attributable solely to a larger registry.

For each hypothesis, the dedicated `TESTABLE-HYPOTHESES.md` should specify task distributions, controls, minimum effect sizes where justified, stop rules, and possible falsification outcomes.

## 21. A Phased, Low-Hanging-Fruit Roadmap

### Phase 0 — Specification and fixtures

Freeze a minimal vocabulary, MTU fixture format, residual labels, run record, and validation states. Write a handful of known-positive and known-negative conformance fixtures. **Deliverable:** auditable schema drafts and a small reproducible test corpus.

### Phase A — Verified compositional transfer

Implement a local MTU store, simple retrieval, small-gap adaptation, independent test harness, and ledger. Prefer AI Coding tasks with executable correctness checks. **Exit criterion:** repeatable held-out benefit against strong matched baselines, or an explicit report that no benefit was found.

### Phase B — Residual-aware and directional transfer

Add conditional failure records, richer localization, method composition, and DMT in a small game or bounded planning environment. **Exit criterion:** ablations show whether each added mechanism yields net benefit.

### Phase C — Cross-task and cross-agent Relay

Export and import MTUs with evidence and scope; test heterogeneous recipient environments. **Exit criterion:** reproducible recipient benefit without hidden assumptions or uncounted information advantages.

### Phase D — Learning the learning process

Experiment with adaptive segmentation, retrieval-policy updates, AQSI question generation, and limited CDE-based strategy revisions. **Exit criterion:** generalizable improvement in the learner's future performance under held-out task families and rollback-safe governance.

No phase should be considered achieved solely because the corresponding software module exists.

## 22. Integration With the SI Research Ecosystem

MET is proposed as a **coordination problem** across established SI research threads, not as a claim that all threads are already interoperable.

- **SIF:** broader structural integration and functional placement.
- **UTN:** semantic/type/name alignment for candidate localization.
- **Calling Graph:** executable and dependency relations, as a specialized view of method relationships.
- **Differential trees / scoring structures:** localizing changes and organizing candidate evidence.
- **CDE:** constrained generation and evolution of candidate state/method configurations; path memory and termination requirements remain important.
- **WE-SIO / OCSRE:** object-centric representation, local computation, and learning interfaces.
- **AQSI:** candidate question generation and information acquisition.
- **SSICR / Chess-SSIL:** strategy selection and adversarial direction evaluation.
- **UIERU / ISGFTR:** transfer packaging, heterogeneous recipients, and collective Relay hypotheses.
- **SCI-CON:** self-modeling, counterfactual simulation, negation reactivation, and other open functional interfaces; no consciousness assumption is required.

Each connection is a **proposed integration interface** until specified and experimentally demonstrated. A practical MET MVP should not depend on all of them.

## 23. Scientific Positioning and Related Work

MET overlaps with established research in hierarchical reinforcement learning and options, case-based reasoning, analogical transfer, program synthesis, library learning, retrieval-augmented generation, tool-using agents, planning, curriculum learning, meta-learning, continual learning, and experience replay. It should not claim priority for these broad ideas.

Relevant starting points include:

1. Sutton, Precup, and Singh (1999), *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning* — temporally extended actions/options.
2. Schank (1982), *Dynamic Memory* — experience structures and reuse; and Kolodner (1993), *Case-Based Reasoning* — case retrieval and adaptation.
3. Finn, Abbeel, and Levine (2017), *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks* — learning to adapt.
4. Ellis et al. (2021), *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning* — learned reusable program abstractions.
5. Wang et al. (2023), *Voyager: An Open-Ended Embodied Agent with Large Language Models* — skill libraries, execution feedback, and iterative exploration.
6. Lewis et al. (2020), *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* — retrieval as a baseline family.
7. Silver et al. (2016), *Mastering the Game of Go with Deep Neural Networks and Tree Search* — learned evaluation with search; a reminder that direction and value learning need not be explicit MTUs.

These references motivate comparisons, not validation of MET's proposed mechanisms. Bibliographic metadata should be checked before formal release; the repository's `BASELINES-AND-RELATED-WORK.md` should expand the comparison with precise citations, overlaps, and differentiating tests.

### 23.1 What MET must demonstrate to justify a distinct contribution

The potential contribution is not “methods can be reused” or “LLMs can write procedures.” It is whether a **shared, evidence-bearing method representation with explicit residuals, localization, directional guidance, and Relay governance** yields reproducible benefits that simpler systems do not. Negative or null results should refine the architecture rather than be hidden.

## 24. Threats to Validity and Failure Modes

1. **Library illusion:** more stored artifacts without improved generalization.
2. **Benchmark leakage:** held-out targets indirectly represented in prompts or registry.
3. **Compute confounding:** MET appears better because it performs more search or testing.
4. **Validation circularity:** the same generator implicitly defines its own success criterion.
5. **Representation mismatch:** MTU IR discards tacit control or context essential to transfer.
6. **Similarity trap:** high semantic resemblance masks incompatible constraints.
7. **Directional fixation:** attractive success patterns bias exploration away from novel solutions.
8. **Over-segmentation:** excessive MTUs increase interface and orchestration cost.
9. **Negative-transfer persistence:** outdated failures block valid branches after conditions change.
10. **Provenance contamination:** untrusted Relay artifacts introduce fabricated evidence or unsafe code.
11. **Nonstationarity:** environment, tools, or model versions invalidate previous evidence.
12. **Overclaiming autonomy:** policy self-modification is described as RSI without measured learning-to-learn gains.

The Learning Ledger should make these risks observable wherever possible. A failure to measure them should be an explicit limitation.

## 25. Open Questions and Explicit Leftovers

**L-001 — MTU identity:** When do two variants count as the same method versus different methods?

**L-002 — Scope:** How narrow should a validation claim be to remain useful without overgeneralizing?

**L-003 — Residual representation:** Which gaps require symbolic obligations, distributions, or learned embeddings?

**L-004 — Retrieval:** Under what task distributions do MRG/UTN/differential structures outperform simpler indexes?

**L-005 — Segmentation:** Can useful method boundaries be inferred reliably from sparse trajectories and failures?

**L-006 — Direction:** How should Method Attractors be updated when successful paths are nonmonotonic or adversarial?

**L-007 — Negative knowledge:** Which conditions justify reopening a previously rejected branch?

**L-008 — Validation:** How can confidence be calibrated when ground-truth checking is expensive or incomplete?

**L-009 — Persistence:** How can benefits be attributed to stored method knowledge rather than context or model changes?

**L-010 — Relay:** What is the minimal interoperable package across different agents, models, and embodiments?

**L-011 — Governance:** How should evidence expire, be revoked, or be superseded in changing environments?

**L-012 — Meta-learning:** What experiment distinguishes improved learning machinery from increased search budget or accumulated examples?

These leftovers are intended as first-class Relay targets. None is silently resolved by this overview.

## 26. Conclusion

The proposed Method Learning Loop connects **method representation, residual diagnosis, structural localization, candidate generation, independent validation, persistent consolidation, and collective Relay**. Its central discipline is to keep three claims separate: a method was *proposed*, a method was *verified for a specified scope*, and experience with that method *improved future performance*. The third is the research target; the first two are necessary infrastructure but not sufficient evidence.

MET's near-term opportunity is deliberately modest: start with small, checkable transfer problems, preserve both successful and failed experience, compare against strong baselines, and add structural mechanisms only when they earn their complexity. Its longer-term possibility is substantial: methods, transfer directions, and eventually method-learning policies may become persistent objects of learning and Relay. Whether this produces a distinct, scalable advantage remains an empirical question.

> **Low-Hanging Fruit First. Validation Before Expansion. Evolution Through Verified Delta.**

---

## Appendix A — Minimal Learning Ledger Record

```yaml
schema_version: met-ledger-proposal-0.1
event_id: event-example-001
run_id: run-example-001
timestamp_utc: null
event_type: validation_result
task_id: task-example-001
candidate_method_id: mtu-async-adapter-candidate-v1
source_method_ids:
  - mtu-sync-adapter-v2
residual_ids:
  - residual-cancellation-001
hypothesis: "The adapted handler preserves cancellation semantics"
validator:
  type: executable_test
  reference: tests/cancellation-contract.yaml
outcome: inconclusive
observed_evidence: []
uncertainty: "Race-condition coverage insufficient"
promotion_decision: quarantine
explicit_leftovers:
  - race_conditions_untested
provenance:
  author: example-only
  environment_version: env-v1
```

This is an illustrative record. A normative schema must specify identifiers, timestamps, status vocabularies, and evidence integrity checks.

## Appendix B — Relay Package Checklist

- [ ] Scope and task assumptions are explicit.
- [ ] MTU IDs, versions, dependencies, and provenance are included.
- [ ] Preconditions, invariants, and intended outcomes are recorded.
- [ ] Applicability, transformation, and validation residuals are visible.
- [ ] Validation evidence is independently inspectable.
- [ ] Negative results and conditional No Branch records are included where relevant.
- [ ] Known counterexamples, risks, and explicit leftovers are retained.
- [ ] Imported executable content is treated as untrusted.
- [ ] Receiving environment must recheck applicability and constraints.
- [ ] Any claims of improved learning cite matched-budget held-out evaluation.

## Appendix C — Research-Series and Specification Handoff

| Research paper | Primary follow-on specification or case |
|---|---|
| MET-001 | `TESTABLE-HYPOTHESES.md`, `CLAIMS-AND-EVIDENCE.md` |
| MET-002 | `SPEC-001-Method-Transfer-Unit-IR.md`; robot and coding cases |
| MET-003 | `SPEC-002-Method-Transfer-Residual.md`; negative knowledge extension |
| MET-004 | `SPEC-003-Method-Relation-and-Localization.md` |
| MET-005 | LLM implicit method intelligence extension; strong baseline plan |
| MET-006 | `VALIDATION-ROADMAP.md`; cross-level experiments |
| MET-007 | `SPEC-004-Directional-Method-Transfer.md`; chess case |
| MET-008 | `SPEC-005-Method-Learning-Loop.md`; `SPEC-006-Validation-and-Conformance.md`; Relay integration |

**Next implementation priority:** SPEC-001 through SPEC-006, followed by CASE-001 as the first executable validation candidate. The research papers describe proposed interfaces and hypotheses; the specifications should make them testable without retroactively treating proposals as established results.
