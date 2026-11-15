# START HERE — Method Evolution and Transfer (MET)

**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research framework and proposed specifications; empirical claims require independent validation  
**License:** Apache-2.0

> **Central question:** Can an intelligent system acquire, adapt, verify, retain, and relay *methods* as reusable learning assets—and can doing so improve its performance on genuinely new tasks beyond strong parameter-based and tool-using baselines?

This guide offers a short route into the MET research program. It is written for readers who want to understand the hypothesis, assess the evidence requirements, or participate in a reproducible experiment without first reading the full repository.

---

## 1. The idea in two minutes

Modern AI systems often exhibit sophisticated procedural capabilities learned implicitly through model parameters, examples, context, and interaction. Yet the fact that a model *can perform* a procedure does not mean that the procedure has been extracted into a reliable, versioned, independently verifiable object that another task or agent can reuse.

**Method Evolution and Transfer (MET)** explores whether an additional, explicit layer of method learning is useful. It does **not** claim that parameter learning is obsolete, nor that an LLM lacks method intelligence. Instead, it asks whether selected method capabilities can be represented and managed in a form that supports:

- **Conditional reuse:** knowing where a method applies and where it does not.
- **Structural adaptation:** identifying precisely what must change for a new problem.
- **Independent verification:** distinguishing a plausible method from a demonstrated result.
- **Persistent learning:** retaining evidence about successes, failures, and revisions.
- **Collective relay:** transferring methods and their obligations between agents.
- **Evolution:** improving not just solutions but the processes used to discover methods.

The hypothesis is meaningful only if the benefits survive comparison with strong alternatives under comparable compute, data, tools, time, and verification budgets.

![MET grand architecture](figures/Fig-001-MET-Grand-Architecture.png)

*Figure 001 — A conceptual architecture, not an empirical result.*

## 2. What MET is—and is not

| MET proposes | MET does not assume |
|---|---|
| Explicit, context-scoped method representations | Every useful skill can be faithfully expressed as a short symbolic recipe |
| A transfer-residual model for adaptation gaps | Similar-looking tasks necessarily share a transferable solution |
| Structural localization before method adaptation | Retrieval or graph matching alone proves applicability |
| Independent validation and evidence-scoped promotion | An LLM's self-assessment establishes correctness |
| Negative knowledge with conditions for reactivation | A failed attempt proves universal impossibility |
| Method and strategy relay across agents | A successful answer is automatically a transferable method |
| Testable hypotheses about learning improvement | Autonomous self-improvement or general intelligence has been demonstrated |

The research object is a **method–context relationship**, not an unqualified universal algorithm. A method can be useful in one setting, require adaptation in another, and be unsafe or inapplicable in a third.

## 3. Six concepts to recognize

### 3.1 Method Transfer Unit (MTU)

An **MTU** is a proposed representation for a reusable method. Its content may include a goal, input and state interfaces, preconditions, transformations, invariants, expected outcomes, evidence, limitations, and version information. An MTU may reference executable code, an algorithm, a parameterized policy, or a composite workflow; it is not restricted to source-code fragments.

**Read:** [`research/MET-002-Method-Transfer-Units-and-Slicing.md`](research/MET-002-Method-Transfer-Units-and-Slicing.md) and [`specifications/SPEC-001-Method-Transfer-Unit-IR.md`](specifications/SPEC-001-Method-Transfer-Unit-IR.md).

### 3.2 Method Transfer Residual (MTR)

An **MTR** records what prevents straightforward transfer from a source method to a target problem:

1. **Applicability residual:** Are the required conditions actually satisfied?
2. **Transformation residual:** What must be changed or generated?
3. **Validation residual:** What remains unproven or untested?

A residual is a research and engineering obligation, not automatically a numeric distance.

**Read:** [`research/MET-003-Method-Transfer-Residual.md`](research/MET-003-Method-Transfer-Residual.md) and [`specifications/SPEC-002-Method-Transfer-Residual.md`](specifications/SPEC-002-Method-Transfer-Residual.md).

### 3.3 Structural Method Localization

**Localization** seeks the relevant method and its precise insertion or adaptation point. Candidate interfaces include **UTN**, **Method Relation Graph (MRG)**, **Calling Graph**, and **Differential Trees**. Localization produces a candidate and a rationale—not a proof of correctness.

**Read:** [`research/MET-004-Structural-Method-Localization.md`](research/MET-004-Structural-Method-Localization.md) and [`specifications/SPEC-003-Method-Relation-and-Localization.md`](specifications/SPEC-003-Method-Relation-and-Localization.md).

### 3.4 Directional Method Transfer (DMT)

A known success pattern may help select *where to explore* in an unfamiliar problem without supplying the answer itself. A **Method Attractor** is a conditional source of directional evidence; a **Directional Transfer Residual** records the gap between a candidate and the desired structural properties. A **CDE**-style constrained search can explore multiple steps, including non-monotonic intermediate moves.

**Read:** [`research/MET-007-Directional-Method-Transfer.md`](research/MET-007-Directional-Method-Transfer.md), [`specifications/SPEC-004-Directional-Method-Transfer.md`](specifications/SPEC-004-Directional-Method-Transfer.md), and [`extensions/EXT-004-Method-Attractors-and-Strategy.md`](extensions/EXT-004-Method-Attractors-and-Strategy.md).

### 3.5 Method Learning Loop

The proposed loop is:

**Observe / Question & Specify → Localize / Retrieve → Bridge / Generate → Execute / Validate → Consolidate / Relay**

A **Learning Ledger** preserves provenance, candidate revisions, validation outcomes, failure conditions, and promotion decisions. A method is not promoted merely because a generated answer appears plausible.

**Read:** [`research/MET-008-Method-Learning-Loop-and-Relay.md`](research/MET-008-Method-Learning-Loop-and-Relay.md) and [`specifications/SPEC-005-Method-Learning-Loop.md`](specifications/SPEC-005-Method-Learning-Loop.md).

### 3.6 Negative Knowledge and Reactivation

Failures should be retained with their **scope**. A timeout, a counterexample, a heuristic prune, and a proof of infeasibility are not interchangeable. A previously closed branch may be reopened when its assumptions, constraints, resources, or evidence change. Reactivation must not bypass safety gates.

**Read:** [`extensions/EXT-003-Negative-Knowledge-and-Reactivation.md`](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md).

![Method learning loop](figures/Fig-007-Method-Learning-Loop.png)

*Figure 007 — The proposed evidence-bearing learning loop.*

## 4. A five-minute example: AI coding

Consider an existing synchronous API handler that must become an **asynchronous, cancellable, idempotent** job interface.

A conventional system might retrieve examples, generate code, run tests, and revise. MET does not discard that process. It asks whether the system can additionally:

1. Identify a reusable **MTU** for request-to-job conversion.
2. Preserve invariants such as single-effect execution, stable job identity, and explicit cancellation semantics.
3. Localize relevant call sites, persistence boundaries, and failure handlers.
4. Record the **MTR**: concurrency races, cancellation timing, retries, and missing validation evidence.
5. Generate adaptations under explicit constraints.
6. Validate independently using tests the proposer did not control.
7. Store a scoped method with failures and counterexamples.
8. Demonstrate benefit on **held-out** future migrations, not merely on the original task.

A single successful migration proves only that the task was solved. The method-learning claim requires controlled evidence that retained method structure improves later performance.

**Start here:** [`cases/CASE-001-AI-Coding-Method-Transfer.md`](cases/CASE-001-AI-Coding-Method-Transfer.md).

## 5. Choose a reading path

### Path A — Fast conceptual overview (20–30 minutes)

1. This `START-HERE.md`.
2. [`README.md`](README.md) for the repository map.
3. [`research/MET-001-From-Parameter-to-Method-Learning.md`](research/MET-001-From-Parameter-to-Method-Learning.md).
4. [`research/MET-006-Three-Levels-of-Method-Learning.md`](research/MET-006-Three-Levels-of-Method-Learning.md).
5. [`research/MET-008-Method-Learning-Loop-and-Relay.md`](research/MET-008-Method-Learning-Loop-and-Relay.md).

### Path B — Implementer / system designer

1. [`specifications/SPEC-001-Method-Transfer-Unit-IR.md`](specifications/SPEC-001-Method-Transfer-Unit-IR.md).
2. [`specifications/SPEC-002-Method-Transfer-Residual.md`](specifications/SPEC-002-Method-Transfer-Residual.md).
3. [`specifications/SPEC-003-Method-Relation-and-Localization.md`](specifications/SPEC-003-Method-Relation-and-Localization.md).
4. [`specifications/SPEC-005-Method-Learning-Loop.md`](specifications/SPEC-005-Method-Learning-Loop.md).
5. [`specifications/SPEC-006-Validation-and-Conformance.md`](specifications/SPEC-006-Validation-and-Conformance.md).
6. [`cases/CASE-001-AI-Coding-Method-Transfer.md`](cases/CASE-001-AI-Coding-Method-Transfer.md).

### Path C — Researcher / critical evaluator

1. [`research/MET-005-LLM-and-Implicit-Method-Intelligence.md`](research/MET-005-LLM-and-Implicit-Method-Intelligence.md).
2. [`extensions/EXT-001-LLM-Latent-Method-Intelligence.md`](extensions/EXT-001-LLM-Latent-Method-Intelligence.md).
3. [`specifications/SPEC-006-Validation-and-Conformance.md`](specifications/SPEC-006-Validation-and-Conformance.md).
4. [`TESTABLE-HYPOTHESES.md`](TESTABLE-HYPOTHESES.md) and [`VALIDATION-ROADMAP.md`](VALIDATION-ROADMAP.md) when those companion files are available.
5. [`CLAIMS-AND-EVIDENCE.md`](CLAIMS-AND-EVIDENCE.md) and [`BASELINES-AND-RELATED-WORK.md`](BASELINES-AND-RELATED-WORK.md) when available.

### Path D — Directional search and strategy

1. [`research/MET-007-Directional-Method-Transfer.md`](research/MET-007-Directional-Method-Transfer.md).
2. [`cases/CASE-003-Chess-and-Success-Attractors.md`](cases/CASE-003-Chess-and-Success-Attractors.md).
3. [`extensions/EXT-004-Method-Attractors-and-Strategy.md`](extensions/EXT-004-Method-Attractors-and-Strategy.md).
4. [`extensions/EXT-003-Negative-Knowledge-and-Reactivation.md`](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md).

### Path E — Collective learning and autonomy

1. [`extensions/EXT-002-Adaptive-Method-Segmentation.md`](extensions/EXT-002-Adaptive-Method-Segmentation.md).
2. [`extensions/EXT-005-Collective-Method-Relay.md`](extensions/EXT-005-Collective-Method-Relay.md).
3. [`extensions/EXT-006-Autonomous-Method-Evolution.md`](extensions/EXT-006-Autonomous-Method-Evolution.md).
4. [`specifications/SPEC-006-Validation-and-Conformance.md`](specifications/SPEC-006-Validation-and-Conformance.md).

## 6. Five cases, five different transfer pressures

| Case | Research pressure | What would count as meaningful evidence? |
|---|---|---|
| [AI coding](cases/CASE-001-AI-Coding-Method-Transfer.md) | Interfaces, concurrency, code dependencies | Better held-out migration results with equal testing/tool budgets |
| [Robot recovery](cases/CASE-002-Robot-Recovery-and-Action-Closure.md) | Contact dynamics, recoverability, safe action closure | Safe recovery transfer across unseen initial conditions or perturbations |
| [Chess](cases/CASE-003-Chess-and-Success-Attractors.md) | Adversarial, non-monotonic directional search | Improvement beyond matched search/evaluation baselines on unseen positions |
| [Beam boundary conditions](cases/CASE-004-Beam-Boundary-Condition-Transfer.md) | Same governing physics, changed constraints | Correct transfer under independently checked boundary conditions and analytic/numeric oracles |
| [Scheduling](cases/CASE-005-Scheduling-Method-Relay.md) | Capacity, time windows, objectives, multi-agent relay | Feasible solutions and measurable transfer value beyond optimization baselines |

These are **proposed testbeds**, not reports of completed experiments.

## 7. Three levels of method learning

**Level 1 — Compositional Method Learning.** Reuse and adapt explicit methods when the transfer gap is small and verifiable. This is the most practical initial target.

**Level 2 — Exploratory / Directional Method Learning.** Discover methods through constrained search, structural attractors, residual-driven adaptation, and evidence about failed branches. This is a stronger and more difficult research claim.

**Level 3 — Autonomous Method Evolution.** Improve the policy for asking questions, generating methods, selecting tests, changing method boundaries, and deciding what to relay. This is a **long-term hypothesis**, not a prerequisite for Level 1 and not an achieved capability of this repository.

![Three levels of method learning](figures/Fig-010-Three-Levels-of-Method-Learning.png)

*Figure 010 — A proposed research progression; the levels are not certified milestones.*

## 8. The evidence ladder: what counts as success?

Avoid collapsing distinct claims into one metric:

| Claim | Minimum kind of evidence | What it does **not** prove |
|---|---|---|
| **Representation conformance** | Schema and invariant checks | Task effectiveness |
| **Local task success** | Independent acceptance tests | General transferability |
| **Method transfer effectiveness** | Held-out source-to-target tests with controlled baselines | Persistent learning improvement |
| **Persistent method-learning delta** | Repeated future-task gains attributable to retained method assets | Autonomous self-improvement |
| **Autonomous method evolution** | Reproducible improvements in the method-learning process under bounded governance | Unbounded growth, AGI, or consciousness |

The specifications use validation and conformance levels to make these distinctions operational. Consult [`SPEC-006`](specifications/SPEC-006-Validation-and-Conformance.md) for the authoritative proposed protocol; this quick-start table is a conceptual guide rather than a substitute for the formal requirements.

**Important:** A method proposed by the same LLM that judges it is not independently verified. Independent tests, external oracles, counterexamples, or appropriately separated evaluators are needed for stronger claims.

## 9. A minimal experiment worth running

**Question:** Does a verified MTU + MTR record improve performance on new code-migration tasks over equally equipped alternatives?

**Suggested design:**

1. Construct a collection of related but non-identical migration tasks; split by project, API family, and failure mode to reduce leakage.
2. Keep source and held-out target tasks separated before extracting method units.
3. Define comparable budgets for model calls, tokens, tools, execution time, and test access.
4. Compare at least: **LLM-only**, **LLM + retrieval**, **LLM + tools/tests**, **structured memory without MET residuals**, and **MET with verified MTU/MTR**.
5. Hold independent acceptance tests and hidden edge cases outside the proposing agent's control.
6. Record success, safety violations, adaptation effort, cost, negative transfer, and failures.
7. Repeat across task families and random seeds; report uncertainty and unsuccessful runs.
8. Perform ablations: remove residuals, localization, independent validation, and persistent relay separately.
9. Assess whether performance on *later* held-out tasks improves due to retained methods, rather than increased context, examples, or compute.

**Falsification matters.** If MET does not outperform strong matched baselines, or improves only when given more resources, report that result. It may show that the representation is useful for auditability but not for measurable learning efficiency in that domain.

## 10. Conformance before runtime

A prototype should not be treated as conformant merely because it can produce a plausible workflow. Before claiming an implemented MET profile, check at least:

- The MTU declares interfaces, assumptions, invariants, provenance, and version.
- Every adaptation has a scoped MTR, including unresolved validation residuals.
- Localization records its rationale and does not assert applicability without tests.
- The validation oracle is independent enough for the claim being made.
- Failed attempts and negative knowledge preserve scope and reactivation conditions.
- Ledger events can be traced to specific candidates, tests, and outcomes.
- A relay recipient checks compatibility and revalidates rather than blindly trusting the sender.
- Evaluation reports baselines, budgets, data splits, uncertainty, and negative results.
- Unresolved obligations remain visible as **Explicit Leftover**.

For precise proposed requirements, consult the six files in [`specifications/`](specifications/), especially [`SPEC-006`](specifications/SPEC-006-Validation-and-Conformance.md).

## 11. How this relates to neighboring research

MET is designed to be interoperable with, not to subsume, other research strands:

- **LLMs and parameter learning:** strong implicit priors, generation, reasoning, and a necessary baseline.
- **SIF / Structural Intelligence:** structural organization and integration of intelligence components.
- **UTN and method graphs:** typed structural relationships and localization interfaces.
- **CDE:** constrained state-and-method evolution, including branching and non-monotonic exploration.
- **OCSRE:** object-centric reasoning, computation, and structural learning interfaces.
- **AQSI:** autonomous question generation and gap discovery.
- **SSICR / Chess-SSIL:** strategy generation, competition, and directional search testbeds.
- **UIERU and Collective Relay:** transferring versioned capabilities and evidence across agents.
- **SCI-CON:** questions about subject boundaries, self-modeling, and consciousness; MET makes no consciousness claim.

These are conceptual research connections. Their compatibility, implementation quality, and comparative effectiveness require separate validation.

## 12. How to contribute or critique

A useful contribution need not be a new architecture. The most valuable early contributions may be:

- A **counterexample** showing an MTU fails under a previously unstated condition.
- A **baseline** that matches or exceeds MET under equal resources.
- A **minimal executable fixture** with independent acceptance tests.
- A **better representation** of method preconditions or validation residuals.
- A **negative-transfer case** where reuse is worse than solving from scratch.
- A **recipient-side relay test** that exposes missing assumptions or incompatible versions.
- A **replication package** with data partitions, code, budgets, seeds, and full failures.

Please distinguish **proposal**, **implemented artifact**, **observed result**, and **independently replicated result** in every contribution. Prefer specific, falsifiable claims over broad assertions about intelligence.

## 13. Repository orientation

```text
README.md                         Full project introduction
START-HERE.md                     This quick-start guide
CONTENTS.md                       Document navigation (planned companion)
GLOSSARY.md                       Terminology (planned companion)
FIGURE-INDEX.md                   Figure navigation (planned companion)
research/                         8 research papers
specifications/                   6 proposed engineering specifications
cases/                            5 proposed case studies
extensions/                       6 research extensions
figures/                          10 conceptual architecture figures
TESTABLE-HYPOTHESES.md            Planned cross-document hypothesis index
VALIDATION-ROADMAP.md             Planned research validation roadmap
CLAIMS-AND-EVIDENCE.md            Planned claims/evidence register
BASELINES-AND-RELATED-WORK.md     Planned baseline and literature guide
```

The document names in this guide describe the intended v0.1.0 repository layout. Some companion navigation and release files may still be under preparation; a link is not evidence that a file has already been published.

## 14. The one-page takeaway

**Problem:** Implicit procedural competence does not automatically yield durable, auditable, transferable method assets.

**Proposal:** Represent selected methods as **MTUs**, characterize transfer gaps as **MTRs**, find structural adaptation points, validate independently, and retain both successful and failed evidence in a persistent **Method Learning Loop**.

**Research escalation:** From compositional reuse, through directional exploration and strategy learning, toward bounded autonomous method evolution and collective relay.

**Critical test:** Does the approach improve future held-out problem solving, learning efficiency, or reliability beyond strong, fairly matched alternatives—and where does it fail?

**Scientific boundary:** MET v0.1.0 is a structured research program, not proof of a new scaling law, universal method-learning engine, AGI, or consciousness.

---

### Suggested next read

For the central thesis, open **[`MET-001 — From Parameter to Method Learning`](research/MET-001-From-Parameter-to-Method-Learning.md)**. For a concrete experimental starting point, open **[`CASE-001 — AI Coding Method Transfer`](cases/CASE-001-AI-Coding-Method-Transfer.md)**. For evaluation requirements, open **[`SPEC-006 — Validation and Conformance`](specifications/SPEC-006-Validation-and-Conformance.md)**.

*MET v0.1.0 · Sizhe Tan & GPT-Obot · Research proposal; evidence before claims.*
