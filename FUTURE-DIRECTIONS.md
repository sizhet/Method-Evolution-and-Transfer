# FUTURE DIRECTIONS — Method Evolution and Transfer (MET)

**Version:** v0.1.0 research roadmap  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Status:** Proposed research directions; not claims of demonstrated performance  
**Repository:** Method Evolution and Transfer (MET)

## 1. Purpose and research discipline

MET investigates whether selected procedural capabilities can be represented as **Method Transfer Units (MTUs)**, adapted using explicit **Method Transfer Residuals (MTRs)**, independently validated, and accumulated as reusable learning assets. The long-term question is not simply whether an AI system solves a new task, but whether its *process for acquiring and transferring methods* measurably improves over time.

This roadmap separates near-term falsifiable experiments from speculative extensions. It prioritizes **small, verifiable tasks** before broad autonomous method evolution. Every stage follows **Spec-First → Conformance-Before-Runtime → Independent Validation → Explicit Leftover → Evidence-Scoped Relay**.

The roadmap is a research proposal, not a commitment to a particular implementation schedule or a claim that MET outperforms existing approaches.

## 2. Research priorities at a glance

| Priority | Direction | Central question | First evidence target | Main risk |
|---|---|---|---|---|
| P0 | Reproducible AI Coding benchmark | Does explicit method reuse improve held-out adaptation? | Independent tests, equal-budget baselines, transfer ablation | Leakage or tool advantage |
| P0 | MTU/MTR schema and validation harness | Can methods and residuals be checked mechanically? | Conformance fixtures and invalid-case rejection | Overly rigid representation |
| P0 | Evidence and Learning Ledger | Can learning claims be traced to actual episodes? | Reproducible provenance and promotion gates | Post-hoc storytelling |
| P1 | Structural Method Localization | Does typed localization beat strong retrieval? | Ranking and downstream success at fixed cost | Index overhead |
| P1 | Adaptive Method Segmentation | Can method boundaries be learned usefully? | Held-out reuse versus fixed segmentation | Overfragmentation |
| P1 | Negative Knowledge / Reactivation | Can scoped failures improve search without false exclusions? | Correct rejection and recovery tests | Unsafe overgeneralization |
| P2 | Directional Method Transfer / Attractors | Do success structures guide search beyond heuristics? | Search-efficiency gains with adversarial controls | Local-attractor bias |
| P2 | Cross-domain method transfer | Which invariants survive different problem structures? | Physics, robot, and scheduling cases | False analogies |
| P2 | Collective Method Relay | Can recipient agents benefit from evidence-rich packages? | Recipient-held-out improvement and revalidation | Propagated errors |
| P3 | Autonomous Method Evolution | Can systems improve the method-learning policy itself? | Repeated held-out learning-curve improvement | Self-confirmation and runaway cost |

**Priority labels indicate research sequencing, not maturity or proof.** P0 denotes the most suitable initial experiments; P3 denotes a longer-horizon hypothesis.

## 3. P0 — Establish a minimal executable MET kernel

### 3.1. Method Transfer Unit intermediate representation

Define a minimal machine-readable MTU with:

- Stable method ID, semantic version, source and provenance.
- Goal, task family, state interface, input/output contracts.
- Preconditions, exclusions, invariants, transformation steps and termination conditions.
- Required tools, assumptions, resources, and safety obligations.
- Validation evidence and confidence *scope*, not merely a confidence score.
- Known MTRs, negative-transfer warnings, related methods, and version lineage.

The first prototype should support both executable procedures and parameterized policy references. It should **not** assume all useful methods can be fully extracted into symbolic rules.

**Exit criterion:** valid MTUs pass structural checks; deliberately malformed MTUs fail with actionable diagnostics; a recipient can determine what is and is not warranted by the evidence.

### 3.2. MTR as a first-class adaptation object

Represent three distinct residual classes:

1. **Applicability Residual:** mismatches in domain, prerequisites, state, assumptions, or authority.
2. **Transformation Residual:** changes required to adapt an otherwise plausible method.
3. **Validation Residual:** missing evidence, untested behavior, and unresolved obligations.

Each residual needs a scope, severity or priority, evidence, proposed bridge, and explicit closure condition. A residual is not closed merely because a model declares it solved.

**Exit criterion:** the harness rejects transfers with unresolved mandatory residuals and produces an auditable explanation of the blocking conditions.

### 3.3. Independent evaluation and immutable episode records

Build a Learning Ledger recording: task specification, initial candidate set, retrieved MTUs, model/tool budgets, selected adaptations, tests, failures, corrections, final outcomes, and subsequent reuse. Separate *generation* from *evaluation*: a proposing LLM must not be the sole judge of its own success.

Use immutable or append-only event records, reproducible seeds where feasible, versioned fixtures, and independent test runners. Sensitive traces must be minimized or redacted before Relay.

**Exit criterion:** a third party can reproduce the outcome of a selected episode, including failures and discarded candidates, from the disclosed artifacts and dependencies.

## 4. P0 — AI Coding as the first discriminating experiment

The initial case is a **synchronous-to-asynchronous interface migration** that introduces cancellation, idempotency, concurrent access, retry behavior, and failure recovery. This domain is attractive because acceptance tests, concurrency tests, and differential checks can provide relatively independent evidence.

### 4.1. Task family and splits

Create multiple repositories or independently authored codebases with comparable but nonidentical interfaces. Separate:

- **Source tasks:** used to extract and refine candidate MTUs.
- **Development tasks:** used to tune localization, segmentation, and scoring.
- **Held-out transfer tasks:** unseen during method construction and prompt tuning.
- **Out-of-distribution tasks:** altered language, framework, concurrency model, or failure semantics.

Do not place target solutions, acceptance tests, or evaluation labels in the method registry or retrieval corpus. Freeze all split assignments before comparative evaluation.

### 4.2. Minimum comparison arms

| Arm | Description | Why it matters |
|---|---|---|
| B0 | Strong LLM-only, with matched task context | Measures latent method competence |
| B1 | LLM + unstructured retrieval | Tests whether MTU structure adds value over RAG |
| B2 | LLM + tools/tests and ordinary memory | Controls for iterative execution and feedback |
| B3 | LLM + explicit MTU registry | Tests structured method reuse |
| B4 | B3 + MTR-aware adaptation and conformance | Tests residual-specific contribution |
| B5 | B4 + localization / segmentation / directional search | Tests incremental mechanisms via ablation |

Equalize or explicitly report model family, context, token budget, tool calls, wall-clock budget, test access, and allowed iterations. A favorable result under a larger MET budget is not evidence of an intrinsic method-learning advantage.

### 4.3. Primary outcomes

Measure independently verified task acceptance, invariant preservation, severe failure rate, time and cost to success, transfer to held-out repositories, and **learning-curve improvement across successive unseen tasks**. Record negative transfer and cases in which structured methods impede a strong baseline.

**Go/no-go:** progress to broader experiments only if there is credible held-out evidence that at least one MET mechanism adds value beyond strong baseline capabilities at acceptable cost. A null result is publishable and should drive simplification or redesign.

## 5. P1 — Structural Method Localization

Test whether **UTN-style typed/role alignment**, a **Method Relation Graph (MRG)**, Calling Graph context, Differential Trees, and residual-aware ranking can identify candidate methods more effectively than embedding search or keyword retrieval alone.

Key experiments:

- Rank candidates with and without type, role, precondition, invariant, and graph signals.
- Measure precision/recall at k and, more importantly, downstream validated transfer success.
- Introduce deliberately misleading semantic similarities and missing prerequisites.
- Compare index maintenance and query cost against measured gains.
- Distinguish **localization** from **applicability**: retrieval never certifies safe use.

**Failure signal:** apparent ranking improvements vanish when downstream validation, latency, and negative-transfer costs are counted.

## 6. P1 — Adaptive Method Segmentation

Investigate whether MTU boundaries should change as tasks and evidence accumulate. Compare three complementary views:

- **Execution slices:** the sequence of actions actually performed.
- **State–constraint slices:** the obligations that must remain true.
- **Learning-history slices:** evidence explaining why a procedure was retained, rejected, or revised.

Candidate operations include split, merge, parameterize, specialize, substitute, and rebound. Changes must preserve provenance and create a new version rather than silently rewriting validated history.

Evaluate against fixed procedures, hand-authored hierarchical skills, program slicing, and learned option discovery. Count segmentation complexity and maintenance cost; a larger method library is not itself better learning.

**Exit criterion:** adaptive boundaries yield improved held-out reuse or lower validated adaptation cost without unacceptable error or complexity growth.

## 7. P1 — Negative Knowledge, No Branch, and Reactivation

Develop scoped **Negative Knowledge Records (NKRs)** that distinguish:

- Observed task failure.
- Search timeout or budget exhaustion.
- Heuristic pruning.
- Counterexample to a stated claim.
- Proven infeasibility under explicit assumptions.
- Safety or authorization prohibition.

Only the final two categories can justify strong exclusions, and even those must retain their exact assumptions. A failed branch must not become a global ban on a method.

**Reactivation** is a controlled operation triggered by changed constraints, state, tools, assumptions, versions, or evidence. It must be separately authorized and revalidated; it must not bypass hard safety constraints. For CDE-based search, prevent reuse of a path delta within the same path and impose termination, budget, or convergence controls.

**Exit criterion:** reduced repeated futile exploration without increased false exclusion, unsafe revival, or unbounded search.

## 8. P2 — Directional Method Transfer and Method Attractors

A **Method Attractor** is a conditional description of successful structural properties that may guide exploration. It is **not** a guarantee of convergence, a fixed target state, or a substitute for evaluation.

Research questions:

1. Can successful precedents supply useful directional evidence even when their exact solution is inapplicable?
2. Can **Directional Transfer Residuals (DTRs)** identify which structural properties are missing or misaligned?
3. When is temporary movement *away* from an attractor necessary for eventual success?
4. Can a system learn when to abandon an attractor that has become misleading?
5. Can **Strategy MTUs** capture transferable policies for selecting and revising search directions?

Start with finite, exhaustively evaluable games; then use controlled chess endgames and scheduling instances. Compare against alpha–beta search, MCTS, learned evaluation, domain heuristics, and established optimizers as appropriate. Report adversarial responses and out-of-distribution failures.

**Exit criterion:** a demonstrable, reproducible advantage on specified task distributions that survives strong domain-specific baselines and matched compute budgets.

## 9. P2 — Cross-domain transfer stress tests

The five case families are not evidence of generality by themselves; they are *testbeds for different failure modes*.

| Case | Transfer challenge | Independent validator | Distinctive failure mode |
|---|---|---|---|
| AI Coding | New API semantics and concurrency | Executable acceptance and race tests | Hidden behavioral regression |
| Robot recovery | State-dependent action closure | Simulator, safety envelope, hardware review | Irrecoverable unsafe action |
| Chess | Directional precedent under opposition | Legal move generator, engine/search benchmark | Misleading attractor |
| Beam boundary conditions | Shared physics, changed constraints | Analytic solutions, equilibrium, numerical solver | Reused invalid boundary condition |
| Scheduling | New capacities, windows, objectives | Constraint checker and optimization baseline | Feasible but inferior or infeasible plan |

The beam case is especially useful for separating *shared governing equations* from *interchangeable solution procedures*. The scheduling case tests the difference between relaying a solved instance and relaying a method with explicit adaptation obligations.

Cross-domain results must specify which representation and mechanisms were shared, which were redesigned, and which benefited from domain-specific tuning. Avoid claiming domain-general transfer from unrelated bespoke demonstrations.

## 10. P2 — Collective Method Relay

A Relay Package should contain a versioned MTU, open and closed MTRs, validation scope, negative knowledge, assumptions, dependencies, provenance, safety constraints, and a recipient revalidation protocol.

Suggested experiment:

1. Agent A learns a method on source tasks and produces a frozen Relay Package.
2. Agent B receives the package without A's hidden context or private evaluator labels.
3. B checks applicability, bridges residuals, and independently validates on new tasks.
4. B returns validated improvements, negative knowledge, and versioned lineage.
5. Compare with B receiving only a natural-language answer, code snippet, RAG documents, or no relay.

Primary metrics: recipient held-out success, adaptation cost, evidence completeness, failure propagation, and benefit of relay-back. Include a **contaminated-package test** in which an apparently credible method contains a hidden invalid assumption; the recipient must reject or quarantine it.

**Exit criterion:** recipient-side improvement attributable to structured, evidence-rich method transfer—not simply additional information volume.

## 11. P3 — Autonomous Method Evolution

The most ambitious MET hypothesis is that a system can improve not only task methods but also the **policy by which it discovers, validates, and transfers methods**.

Three nested levels:

1. **Compositional method learning:** reuse and combine existing validated units for relatively small gaps.
2. **Exploratory/directional method learning:** discover non-obvious bridges under changing constraints and incomplete information.
3. **Autonomous method evolution:** identify method-learning deficiencies, propose structural changes, test them, and retain improvements in the learning process itself.

Possible interfaces include AQSI for question generation, OCSRE for object-centric computation and learning, CDE for constrained state/method evolution, SIF for functional integration, and UIERU for Relay. These are **research interfaces**, not evidence that an integrated implementation already exists.

### 11.1. Autonomy boundaries

Early autonomous experiments should run in sandboxes with fixed resource limits, explicit permission boundaries, independent evaluators, reversible changes, audit logs, and a human-governed promotion gate for high-impact actions. Recursive self-modification should not be inferred from successful one-off prompt revision.

### 11.2. What would count as progress?

Demonstrate that, over repeated unseen task families, a method-learning controller improves sample efficiency, cost-adjusted transfer success, calibration, or safety relative to a fixed controller and strong adaptive baselines. The effect must persist beyond the tuning distribution and survive independent replication.

**Stop condition:** halt promotion when error, unsafe behavior, negative transfer, evidence drift, or resource usage exceeds prespecified limits.

## 12. An explicit experimental evidence ladder

For future MET publications, maintain the following distinctions:

| Evidence stage | What it establishes | What it does **not** establish |
|---|---|---|
| E0 — Concept | A coherent proposed mechanism | Feasibility or performance |
| E1 — Structural conformance | An artifact satisfies a declared schema | Correct task execution |
| E2 — Local task validation | A method works on specified test instances | Transfer to unseen contexts |
| E3 — Held-out transfer | Adaptation succeeds beyond source instances | Persistent improvement in learning |
| E4 — Persistent learning delta | Reuse improves later learning under controls | Broad autonomous intelligence |
| E5 — Autonomous policy improvement | The learning procedure itself improves across tasks | Open-ended, unrestricted self-improvement |

These **E0–E5 roadmap labels** are explanatory and must not silently replace the validation-level definitions in `specifications/SPEC-005-Method-Learning-Loop.md` or `specifications/SPEC-006-Validation-and-Conformance.md`. Before release, reconcile terminology in the formal specification and reference it as the normative source.

## 13. Statistical design and attribution

Every confirmatory study should predeclare the primary endpoint, unit of analysis, split construction, sample-size rationale, cost budget, exclusion criteria, and stopping rules. Use multiple task seeds and independent task families; report confidence intervals or uncertainty estimates, not just averages.

Ablate each MET mechanism independently where possible. Preserve failed runs and timeouts. Prevent benchmark leakage through retrieval, generated test fixtures, prior model prompts, and manual tuning. If a model is updated during the experiment, report this as a separate learning mechanism rather than attributing the result solely to explicit MTU reuse.

Where rigorous statistical power is not feasible, label results **exploratory** and report the limitation plainly.

## 14. Method-learning economics

A transferable method has acquisition, extraction, validation, storage, retrieval, adaptation, and maintenance costs. Evaluate the **lifecycle cost**, not only per-task inference speed.

A useful exploratory accounting identity is:

\[
C_{\mathrm{lifecycle}} = C_{\mathrm{extract}} + C_{\mathrm{validate}} + C_{\mathrm{store}} + \sum_{i=1}^{N}(C_{\mathrm{retrieve},i} + C_{\mathrm{adapt},i} + C_{\mathrm{execute},i} + C_{\mathrm{revalidate},i}) + C_{\mathrm{maintain}}.
\]

Compare this against the cost and quality of strong alternatives over the *same* task sequence. Method assets that are expensive to curate and rarely reused may not be worthwhile. Explicit method learning should be allowed to lose when latent model competence already suffices.

## 15. Interoperability and open research artifacts

Publish the smallest practical interoperable package:

- A versioned MTU/MTR schema and validation examples.
- A Method Relation Graph interchange format with typed edges and provenance.
- Learning Ledger event schema and example episode traces.
- Relay Package schema with recipient-side validation requirements.
- Benchmark task generators, frozen splits, acceptance tests, and baseline harnesses.
- Failure reports, negative-transfer examples, and reactivation fixtures.
- A claims-and-evidence registry linking every empirical claim to its test artifacts.

Use clear license and attribution information. Do not release private code, credentials, personal data, or unsafe robot-control artifacts without appropriate review. A published method's evidence must remain inspectable even if the method is later deprecated.

## 16. Milestone sequence and decision gates

| Milestone | Deliverable | Gate to proceed |
|---|---|---|
| M0 — Contract freeze | Minimal MTU/MTR and conformance fixtures | Schemas reject invalid examples |
| M1 — Reproducible benchmark | AI Coding held-out tasks and strong baselines | Independent evaluation is reproducible |
| M2 — First transfer test | MTU + MTR ablations and cost analysis | Credible held-out incremental benefit or informative null |
| M3 — Structural refinement | Localization, segmentation, negative knowledge | Improvements survive ablation and overhead |
| M4 — Directional experiments | Finite games / chess and constrained search | Gains survive domain baselines |
| M5 — Relay experiments | Two-agent recipient revalidation and relay-back | Benefits are attributable and failures contained |
| M6 — Autonomous learning policy | Bounded controller that proposes and tests method changes | Repeatable learning-curve improvement with safeguards |

Milestones are **conditional**: failure at one gate calls for revision, not automatic advancement. The roadmap intentionally contains no invented delivery dates.

## 17. Critical falsification scenarios

MET should be revised, narrowed, or rejected in a given domain if:

1. A strong LLM with tools and ordinary memory matches or exceeds MET at lower lifecycle cost.
2. Explicit MTUs are too brittle across meaningful task variations.
3. MTRs mostly restate obvious differences without improving adaptation decisions.
4. Localization increases apparent retrieval relevance but not validated outcomes.
5. Adaptive segmentation causes uncontrolled fragmentation or invalid merges.
6. Method Attractors bias search toward attractive but strategically inferior regions.
7. Negative knowledge creates more false exclusions than it prevents repeated failures.
8. Relay spreads unsupported confidence or unsafe assumptions across agents.
9. Autonomous method evolution improves training tasks but not held-out learning trajectories.
10. The claimed benefit cannot be separated from added tokens, tools, compute, or human curation.

Negative results should be retained in the Learning Ledger and published with their scope. A smaller, robust method-learning mechanism is preferable to a broader but unsupported architecture.

## 18. Open theoretical problems

### 18.1. What is a method?

A method may be a program, policy, controller, strategy, proof procedure, or mixed symbolic-neural object. What invariants make two executions instances of the *same* transferable method? How should method identity evolve when segmentation changes?

### 18.2. What is transferable structure?

Which aspects of a source method survive changes in representation, task distribution, physical constraints, or available tools? Can transferability be predicted before costly adaptation, or only established through experiments?

### 18.3. What constitutes learning-to-learn?

How can we distinguish better retrieval, greater inference budget, memorization, and genuine improvement in the method acquisition policy? What is the smallest convincing repeated-task experiment?

### 18.4. How should uncertainty be represented?

Method confidence should be conditional on assumptions, task family, validator quality, and evidence provenance. Scalar scores may conceal important unresolved obligations. Can uncertainty propagate through compositions and Relay without becoming misleading?

### 18.5. How do constraints and methods co-evolve?

In CDE terms, both the state and constraint system may change: \((P_t,S_t)\to(P_{t+1},S_{t+1})\). What prevents circular justification when the system proposes a method and relaxes the criteria used to validate it? Independent invariants and explicit authorization are necessary starting points.

### 18.6. Can strategy learning be composed safely?

Strategy MTUs may choose which methods to try, when to revise them, and when to terminate. How can competing strategies be compared without optimizing solely for short-term reward or benchmark artifacts?

## 19. Relation to the existing SI research ecosystem

MET is proposed as a complementary research layer, not a replacement for existing structures:

| Research line | Potential MET interface | Boundary |
|---|---|---|
| SIF | Integration of method learning with localization, scoring, and relay | Architectural fit remains to be demonstrated |
| UTN | Typed semantic and role-based method alignment | Matching is not validation |
| CDE | Constrained generation and revision of methods, states, and search policies | Must maintain termination and path-delta discipline |
| WE-SIO / OCSRE | Object-native method representation, in-place learning, code governance | Integration requires executable contracts |
| AQSI | Autonomous generation of method-learning questions | Generated questions are not evidence |
| SSICR / Chess-SSIL | Competitive strategy generation and directional search tests | Domain baselines are essential |
| UIERU / Collective Relay | Versioned method packages and recipient feedback | Relay does not confer trust automatically |
| SCI-CON | Conceptual questions about subject, agency, and self-modeling | Method-learning success does not establish consciousness |

The relationships above are hypotheses and interfaces for collaborative investigation. Their inclusion should not be mistaken for completed software integration or empirical confirmation.

## 20. Recommended near-term publication path

A focused first empirical paper could be titled **“Does Explicit Method Representation Improve Held-Out AI Coding Transfer?”** It should include a frozen benchmark, a minimal MTU/MTR implementation, a transparent ledger, strong LLM/tool/memory baselines, a cost model, and negative results. This is more discriminating than a large demonstration that combines every MET mechanism at once.

A second paper could isolate **Adaptive Method Segmentation and Negative Knowledge**. A third could test **Directional Method Transfer** in controlled search environments. **Collective Relay** and **Autonomous Method Evolution** should follow only after lower-level contracts are credible.

## 21. Research collaboration and Relay invitation

MET welcomes independent replications, counterexamples, alternative method representations, stronger baselines, and domain-specific testbeds. Contributions should specify the claim being tested, task distribution, baseline, evidence level, resource budget, failure cases, and reproducible artifacts.

A useful Relay contribution can be a falsification, a simplified schema, or an example showing that explicit method representation is unnecessary. The objective is cumulative understanding of when and why method learning works—not protection of a preferred hypothesis.

## 22. Companion documents

- [`README.md`](README.md) — overall research orientation.
- [`START-HERE.md`](START-HERE.md) — short introduction and reading routes.
- [`CONTENTS.md`](CONTENTS.md) — complete document navigation.
- [`GLOSSARY.md`](GLOSSARY.md) — terms and conceptual distinctions.
- [`FIGURE-INDEX.md`](FIGURE-INDEX.md) — architecture figures and suggested placements.
- [`research/MET-006-Three-Levels-of-Method-Learning.md`](research/MET-006-Three-Levels-of-Method-Learning.md) — learning-level distinctions.
- [`research/MET-008-Method-Learning-Loop-and-Relay.md`](research/MET-008-Method-Learning-Loop-and-Relay.md) — learning-loop and relay rationale.
- [`specifications/SPEC-005-Method-Learning-Loop.md`](specifications/SPEC-005-Method-Learning-Loop.md) — learning-loop contract.
- [`specifications/SPEC-006-Validation-and-Conformance.md`](specifications/SPEC-006-Validation-and-Conformance.md) — validation requirements.
- [`cases/CASE-001-AI-Coding-Method-Transfer.md`](cases/CASE-001-AI-Coding-Method-Transfer.md) — recommended first experiment.
- [`extensions/EXT-002-Adaptive-Method-Segmentation.md`](extensions/EXT-002-Adaptive-Method-Segmentation.md) — evolving method boundaries.
- [`extensions/EXT-003-Negative-Knowledge-and-Reactivation.md`](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md) — scoped failures and recovery.
- [`extensions/EXT-004-Method-Attractors-and-Strategy.md`](extensions/EXT-004-Method-Attractors-and-Strategy.md) — directional search and strategy.
- [`extensions/EXT-005-Collective-Method-Relay.md`](extensions/EXT-005-Collective-Method-Relay.md) — cross-agent transfer.
- [`extensions/EXT-006-Autonomous-Method-Evolution.md`](extensions/EXT-006-Autonomous-Method-Evolution.md) — long-horizon autonomy hypothesis.

Additional companion files planned for the repository include `OPEN-QUESTIONS.md`, `TESTABLE-HYPOTHESES.md`, `VALIDATION-ROADMAP.md`, `CLAIMS-AND-EVIDENCE.md`, and `BASELINES-AND-RELATED-WORK.md`. These should become the authoritative locations for detailed question registries, experimental protocols, evidence status, and baseline comparisons.

---

## Closing perspective

**The next meaningful MET result is not a larger architecture diagram; it is a carefully controlled observation that an explicit, validated method asset improves the acquisition of a genuinely new capability—and an equally careful account of when it does not.**

The research program should grow through evidence, preserve its failures, and relay only what its tests justify.

*End of FUTURE-DIRECTIONS.md — MET v0.1.0*
