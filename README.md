# MET — Method Evolution and Transfer

**From implicit capabilities to explicit, testable, transferable, and evolving methods**

**Research Relay Piece · v0.1.0 · 15 November 2026**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research framework and proposed specifications; **not** a validated implementation or an empirical performance claim  
**License:** Apache-2.0

> **Central question:** Can an intelligent system learn not only *solutions* and *parameters*, but also how to identify, adapt, verify, retain, and transfer the **methods** by which new solutions are obtained?

MET (Method Evolution and Transfer) is a research program for making selected problem-solving methods **explicit, conditional, inspectable, verifiable, reusable, and capable of cumulative evolution**. It explores an interface between the broad implicit capabilities of parameter-trained models and persistent, structured method learning. It does **not** assume that explicit methods replace neural learning, that every method can be fully extracted, or that a method repository automatically yields intelligence gains.

**The intended outcome is not more method descriptions. It is independently demonstrable improvement in acquiring and transferring methods across previously unseen tasks.**

![MET grand architecture](figures/Fig-001-MET-Grand-Architecture.png)

*Figure 001 — MET Grand Architecture. Conceptual architecture, not an empirical result.*

---

## 1. Why MET?

Contemporary AI can generalize through learned parameters, in-context adaptation, search, tool use, and external memory. Yet these abilities raise a distinct research question: **what would count as learning a method in a form that can be explicitly tested, revised, and relayed?**

A method may be more than an instruction or a reusable code fragment. It may include a goal, a state interface, applicability conditions, transformation rules, invariants, validation obligations, adaptation history, and negative evidence. Its value depends on whether these elements help with a **new** problem, not on whether they look persuasive in a description.

MET therefore separates four claims that are often conflated:

1. **Method proposal:** a system can describe or generate a candidate method.
2. **Task success:** that candidate helps solve a particular problem under independent evaluation.
3. **Transfer success:** the method can be adapted to a held-out task or context with measurable benefit.
4. **Persistent learning delta:** retaining and updating the method improves subsequent learning or transfer, beyond strong baselines and after accounting for cost.

Evidence for one level does not automatically establish the next.

![Parameter learning and method learning](figures/Fig-002-From-Parameter-to-Method-Learning.png)

*Figure 002 — Parameter learning and explicit method learning as potentially complementary mechanisms.*

## 2. Core research constructs

| Construct | Working meaning | Primary role |
|---|---|---|
| **MTU — Method Transfer Unit** | A conditional method representation with goal, interfaces, preconditions, transformations, invariants, evidence, and version | Make selected methods inspectable and reusable |
| **MTR — Method Transfer Residual** | The remaining gap between a source method and target use: applicability, transformation, or validation | Make transfer obstacles explicit |
| **Method Relation Graph (MRG)** | Typed, contextual relations among methods, such as calls, composes, depends, generalizes, substitutes, or contradicts | Support structural retrieval and composition |
| **Structural Method Localization** | Locate relevant methods and their transfer boundaries using structural evidence | Find *where*, *why*, and *under which conditions* a method may apply |
| **DMT — Directional Method Transfer** | Use conditional success patterns to guide exploration without assuming an exact reusable solution | Search for new methods under uncertainty |
| **Method Attractor** | An evidence-scoped pattern of desirable structural properties | Guide, not guarantee, search |
| **Negative Knowledge / No Branch** | Scoped records of failure, counterexamples, pruning, or proved infeasibility | Avoid repeated mistakes without overgeneralizing failure |
| **Reactivation** | Reopen previously rejected branches when relevant conditions or evidence change | Keep negative knowledge revisable |
| **Method Learning Loop** | Observe/specify → localize → bridge/generate → execute/validate → consolidate/relay | Turn experience into auditable method updates |
| **Collective Method Relay** | Transfer methods together with conditions, residuals, evidence, limitations, and provenance | Enable recipient-side validation and cumulative collaboration |

![MTU and three slicing views](figures/Fig-003-Method-Transfer-Unit-and-Slicing.png)

*Figure 003 — MTU and the complementary execution, state–constraint, and learning-history slicing views.*

### 2.1 MTU: what is actually being transferred?

An MTU is a **research representation**, not a claim that all human or neural expertise is already representable in a fixed schema. It may wrap executable code, a procedural plan, a solver, a learned policy, or a hybrid. Its proposed fields include:

```yaml
mtu_id: example.method.v1
version: 1.0.0
goal: "Target capability or outcome"
state_interface: "Inputs, outputs, relevant state"
preconditions: ["Context-dependent applicability conditions"]
transformation: "Procedure, policy, or composition"
invariants: ["Properties that must remain true"]
validation_obligations: ["Independent checks required"]
relations: ["Dependencies and composition links"]
transfer_residuals: ["Known applicability / transformation / validation gaps"]
evidence_refs: ["Traceable test and provenance records"]
limitations: ["Known boundaries and open questions"]
```

This is an **illustrative summary**, not a substitute for the normative proposal in `SPEC-001`.

### 2.2 MTR: where does transfer fail or remain uncertain?

- **Applicability residual:** Does the source method apply under the target's assumptions, state, and constraints?
- **Transformation residual:** What procedure, representation, control policy, or composition must change?
- **Validation residual:** What evidence is still needed to trust the adapted method?

Residuals should be scoped, traceable, and revisable; a low heuristic residual score is not independent proof of correctness.

![Three residual classes](figures/Fig-004-Method-Transfer-Residual.png)

### 2.3 Structural localization

MET explores the complementary use of **UTN**, **MRG**, **Calling Graphs**, and **Differential Trees** to identify methods and pinpoint adaptation obligations. Localization produces **candidates and evidence**, not automatic permission to execute or promote a method.

![Structural localization](figures/Fig-005-Structural-Method-Localization.png)

### 2.4 Directional transfer and non-monotonic exploration

A known successful method can sometimes reveal **structural properties worth moving toward**, even when its original solution is unusable. DMT represents the remaining directional gap and can guide a constrained multi-step search (including CDE-style exploration). Search may temporarily move away from an attractor; success patterns are **conditional heuristics, not convergence guarantees**.

![Directional method transfer](figures/Fig-006-Directional-Method-Transfer.png)

## 3. The Method Learning Loop

The proposed loop is:

1. **Observe / Question / Specify:** identify a task, result, failure, or learning opportunity; formulate an explicit method-learning question.
2. **Localize / Retrieve:** identify candidate MTUs, relationships, applicability conditions, and unresolved residuals.
3. **Bridge / Generate:** adapt, combine, segment, or create candidate methods under constraints.
4. **Execute / Validate:** test with independent checks and record failures, costs, and limitations.
5. **Consolidate / Relay:** persist evidence-scoped method updates and share them for recipient-side revalidation.

An append-only or auditable **Learning Ledger** is proposed to preserve method versions, hypotheses, evidence, negative outcomes, promotion decisions, and relay provenance. Validation gates distinguish a generated candidate from a demonstrated improvement.

![Method Learning Loop](figures/Fig-007-Method-Learning-Loop.png)

### Negative knowledge is conditional

An unsuccessful execution, an exhausted search budget, a heuristic pruning decision, and a proof of infeasibility are **different claims**. MET proposes recording their scope and evidence separately. If the state, tools, constraints, or evidence change, a previously closed branch may qualify for **reactivation**, subject to new checks and safety constraints.

![Negative knowledge and reactivation](figures/Fig-008-Negative-Knowledge-and-Reactivation.png)

## 4. Three research levels

| Level | Research target | What must be shown |
|---|---|---|
| **Level 1 — Compositional Method Learning** | Retrieve, adapt, and combine known methods for relatively small gaps | Held-out transfer benefit beyond comparable retrieval/tool baselines |
| **Level 2 — Exploratory / Directional Method Learning** | Discover less-obvious transformations using residuals, attractors, and constrained search | Robust benefit on genuinely novel structures, including negative cases |
| **Level 3 — Autonomous Method Evolution** | Improve method discovery, segmentation, validation, and learning policies themselves | Repeated, independently validated improvement in *how new methods are learned* |

These levels are **research distinctions**, not claims that MET has achieved autonomous method evolution.

![Three levels of method learning](figures/Fig-010-Three-Levels-of-Method-Learning.png)

## 5. Collective Method Relay

A relay package should convey more than a successful answer. It should include a method representation, applicable context, residuals, validation evidence, limitations, negative knowledge, versions, and provenance. The recipient must **revalidate** suitability under its own conditions; a sender's claim cannot simply be inherited as fact.

Collective Relay may enable useful learning from distributed attempts, including failures and revisions, but also introduces conflict, stale evidence, security, contamination, and governance risks.

![Collective Method Relay](figures/Fig-009-Collective-Method-Relay.png)

## 6. Repository map — 25 core research documents

The following paths describe the **intended repository layout**. Place the existing documents under their respective directories when assembling the repository.

### Research — conceptual foundations (8)

| Document | Focus |
|---|---|
| [MET-001 — From Parameter to Method Learning](research/MET-001-From-Parameter-to-Method-Learning.md) | Why distinguish implicit capability from explicit method learning? |
| [MET-002 — Method Transfer Units and Slicing](research/MET-002-Method-Transfer-Units-and-Slicing.md) | MTUs and multiple views of method boundaries |
| [MET-003 — Method Transfer Residual](research/MET-003-Method-Transfer-Residual.md) | Applicability, transformation, and validation gaps |
| [MET-004 — Structural Method Localization](research/MET-004-Structural-Method-Localization.md) | Finding methods and identifying transfer obligations |
| [MET-005 — LLM and Implicit Method Intelligence](research/MET-005-LLM-and-Implicit-Method-Intelligence.md) | Complementarity with latent model capabilities |
| [MET-006 — Three Levels of Method Learning](research/MET-006-Three-Levels-of-Method-Learning.md) | Composition, exploration, and autonomous evolution |
| [MET-007 — Directional Method Transfer](research/MET-007-Directional-Method-Transfer.md) | Success attractors, directional residuals, and search |
| [MET-008 — Method Learning Loop and Relay](research/MET-008-Method-Learning-Loop-and-Relay.md) | Learning ledger, validation, and cumulative relay |

### Specifications — proposed contracts (6)

| Document | Focus |
|---|---|
| [SPEC-001 — Method Transfer Unit IR](specifications/SPEC-001-Method-Transfer-Unit-IR.md) | Method representation and required fields |
| [SPEC-002 — Method Transfer Residual](specifications/SPEC-002-Method-Transfer-Residual.md) | Residual semantics, scope, and evidence |
| [SPEC-003 — Method Relation and Localization](specifications/SPEC-003-Method-Relation-and-Localization.md) | Typed relations and localization contracts |
| [SPEC-004 — Directional Method Transfer](specifications/SPEC-004-Directional-Method-Transfer.md) | Attractors, directional scores, and bounded search |
| [SPEC-005 — Method Learning Loop](specifications/SPEC-005-Method-Learning-Loop.md) | Loop events, learning ledger, and promotion gates |
| [SPEC-006 — Validation and Conformance](specifications/SPEC-006-Validation-and-Conformance.md) | Independent evaluation, baselines, and evidence levels |

### Cases — falsifiable application studies (5)

| Document | Proposed testbed |
|---|---|
| [CASE-001 — AI Coding Method Transfer](cases/CASE-001-AI-Coding-Method-Transfer.md) | Synchronous-to-asynchronous/cancellable/idempotent API adaptation |
| [CASE-002 — Robot Recovery and Action Closure](cases/CASE-002-Robot-Recovery-and-Action-Closure.md) | Recovery policies, action closure, and revisable failure |
| [CASE-003 — Chess and Success Attractors](cases/CASE-003-Chess-and-Success-Attractors.md) | Strategic transfer and non-monotonic exploration |
| [CASE-004 — Beam Boundary Condition Transfer](cases/CASE-004-Beam-Boundary-Condition-Transfer.md) | Changing physical constraints and independently checkable solutions |
| [CASE-005 — Scheduling Method Relay](cases/CASE-005-Scheduling-Method-Relay.md) | Constraint changes, scheduling adaptation, and multi-agent relay |

### Extensions — open research directions (6)

| Document | Focus |
|---|---|
| [EXT-001 — LLM Latent Method Intelligence](extensions/EXT-001-LLM-Latent-Method-Intelligence.md) | Extracting and testing implicit method capabilities |
| [EXT-002 — Adaptive Method Segmentation](extensions/EXT-002-Adaptive-Method-Segmentation.md) | Learning method boundaries, not just method contents |
| [EXT-003 — Negative Knowledge and Reactivation](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md) | Failure scope, No Branch, and revisability |
| [EXT-004 — Method Attractors and Strategy](extensions/EXT-004-Method-Attractors-and-Strategy.md) | From guided transfer to strategy learning |
| [EXT-005 — Collective Method Relay](extensions/EXT-005-Collective-Method-Relay.md) | Recipient validation and distributed method evolution |
| [EXT-006 — Autonomous Method Evolution](extensions/EXT-006-Autonomous-Method-Evolution.md) | Improving the process of method discovery itself |

## 7. Figures — visual navigation

All figures are **conceptual illustrations**, not experimental charts. See `FIGURE-INDEX.md` when available for detailed captions and cross-references.

| Figure | Topic |
|---|---|
| [Fig-001](figures/Fig-001-MET-Grand-Architecture.png) | MET Grand Architecture |
| [Fig-002](figures/Fig-002-From-Parameter-to-Method-Learning.png) | From Parameter to Method Learning |
| [Fig-003](figures/Fig-003-Method-Transfer-Unit-and-Slicing.png) | Method Transfer Unit and Slicing |
| [Fig-004](figures/Fig-004-Method-Transfer-Residual.png) | Method Transfer Residual |
| [Fig-005](figures/Fig-005-Structural-Method-Localization.png) | Structural Method Localization |
| [Fig-006](figures/Fig-006-Directional-Method-Transfer.png) | Directional Method Transfer |
| [Fig-007](figures/Fig-007-Method-Learning-Loop.png) | Method Learning Loop |
| [Fig-008](figures/Fig-008-Negative-Knowledge-and-Reactivation.png) | Negative Knowledge and Reactivation |
| [Fig-009](figures/Fig-009-Collective-Method-Relay.png) | Collective Method Relay |
| [Fig-010](figures/Fig-010-Three-Levels-of-Method-Learning.png) | Three Levels of Method Learning |

## 8. How to read this repository

**Quick orientation (approximately 15–30 minutes):** read this README, examine Figures 001, 002, 007, and 010, then read `MET-001` and `MET-008`.

**Conceptual deep dive:** read `MET-002` through `MET-007` in order. Pay particular attention to the difference between structural similarity, justified applicability, and validated transfer.

**Implementation or benchmark design:** start with `SPEC-001` through `SPEC-006`, then select a CASE. Treat specifications as **proposals** until accompanied by an implementation and conformance report.

**Research on autonomous or collective learning:** read `EXT-002` through `EXT-006` alongside `MET-006` and `MET-008`.

**Skeptical review:** start with `SPEC-006`, the relevant CASE, and the future `CLAIMS-AND-EVIDENCE.md` / `BASELINES-AND-RELATED-WORK.md` documents. Look for independent evaluation, leakage controls, negative transfer, and fair compute/tool budgets.

## 9. Validation: what would count as progress?

MET should be evaluated against **strong, cost-matched baselines**, not only a weak prompt-only model. Candidate comparison arms include:

- A capable **LLM-only** system;
- **LLM + retrieval** over task histories or unstructured notes;
- **LLM + tools, testing, and ordinary memory**;
- **Structured method registry** without MTR-aware adaptation;
- **MTR-aware transfer**, with directional search added only where justified;
- **Domain-specific established algorithms**, including optimization solvers, chess search, robotics controllers, and engineering solvers.

A meaningful experiment should define:

1. **Held-out tasks and transfer splits** (including structurally novel cases), with leakage checks;
2. **Independent acceptance criteria** and an evaluator separate from the proposing system;
3. **Method-version and evidence provenance**, including negative outcomes;
4. **Equalized or reported budgets** for inference, tools, search, tests, human effort, and storage;
5. **Ablations** to isolate the contribution of MTU, MTR, localization, adaptive slicing, and directional guidance;
6. **Negative-transfer rates**, failure modes, and safety constraints;
7. **Statistical uncertainty** and repeatability across tasks, seeds, and contexts;
8. **Future-task performance**, if claiming persistent method learning rather than one-off transfer.

**Important:** As of v0.1.0, the documents describe **research designs, proposed interfaces, and testable hypotheses**. They do not establish benchmark wins, convergence guarantees, a deployed autonomous learner, or evidence of machine consciousness.

## 10. Connections to the Structural Intelligence research program

MET is designed as an **interface and possible relay layer**, not a claim to subsume the following projects:

| Related direction | Possible MET interface |
|---|---|
| **SIF — Structural Intelligence Framework** | Organization of structural intelligence functions and reusable components |
| **UTN / structural localization** | Locate task-relevant method structures and role correspondences |
| **CDE — Constrained Delta Evolution** | Bounded, evidence-aware exploration of method adaptations and structural changes |
| **OCSRE — Object-Centric Structural Reasoning and Evolution** | Object-native state, transformation, and local learning interfaces |
| **AQSI — Autonomous Questioning Structural Intelligence** | Generate questions about unresolved method residuals and evidence gaps |
| **SSICR / Chess-SSIL** | Competitive strategy, directional search, and adversarial validation |
| **UIERU / Collective Relay** | Exchange method artifacts, limitations, and recipient-side validation results |
| **SCI-CON** | Open questions about self-modeling, agency, and method learning; no implied consciousness claim |

These are **research connections to test and refine**, not established equivalences.

## 11. Principles and research boundaries

- **Spec-First:** define the method and evidence contracts before treating runtime behavior as conformance.
- **Conformance Before Runtime:** a plausible execution trace does not replace independently testable requirements.
- **Explicit Leftover:** record unresolved assumptions, residuals, counterexamples, and known limitations.
- **Residual-First:** seek the missing conditions and transformations rather than assuming source–target similarity is sufficient.
- **Validation Before Promotion:** a candidate is not a reusable validated method until it meets its evidence gate.
- **Recipient-side Revalidation:** method relay does not transfer trust automatically.
- **Negative Evidence Preservation:** distinguish observation, pruning, budget exhaustion, and proof; allow justified reactivation.
- **Fair Comparison:** test whether MET adds value beyond existing models, tools, retrieval, and specialized solvers.
- **Bounded Evolution:** autonomous exploration requires explicit resource, termination, safety, and rollback policies.

## 12. Open questions and falsification criteria

MET may fail to offer practical value if structured method extraction is too lossy, maintenance overhead exceeds transfer benefit, method segmentation becomes brittle, retrieval baselines are equally effective, or novel targets defeat proposed structural localization.

Key falsifiable questions include:

- Can an MTU outperform a high-quality textual memory under matched information and tool budgets?
- Does explicitly representing MTR reduce failed transfer attempts or only increase bookkeeping?
- Do learned segmentation boundaries generalize better than fixed task- or program-level boundaries?
- Can Method Attractors improve search without amplifying misleading analogies?
- Does preserving scoped negative knowledge reduce repeated failures while avoiding over-pruning?
- Can recipient-side Relay improve future adaptation while preserving independent validation?
- Can a system improve its **method-learning policy**, not merely accumulate more examples?

Null results, negative transfer, and counterexamples are first-class outputs of this research program.

## 13. Repository assembly and release status

**Current milestone:** the v0.1.0 research manuscripts (8 + 6 + 5 + 6) and 10 conceptual figures have been drafted. The repository's navigation, evidence registry, reproducibility materials, citation metadata, and release artifacts are to be assembled and reviewed separately.

Suggested layout:

```text
MET/
├── README.md
├── START-HERE.md
├── CONTENTS.md
├── GLOSSARY.md
├── FIGURE-INDEX.md
├── FUTURE-DIRECTIONS.md
├── OPEN-QUESTIONS.md
├── TESTABLE-HYPOTHESES.md
├── VALIDATION-ROADMAP.md
├── CLAIMS-AND-EVIDENCE.md
├── BASELINES-AND-RELATED-WORK.md
├── CHANGELOG.md
├── CITATION.cff
├── .zenodo.json
├── LICENSE
├── research/             # MET-001 ... MET-008
├── specifications/       # SPEC-001 ... SPEC-006
├── cases/                # CASE-001 ... CASE-005
├── extensions/           # EXT-001 ... EXT-006
├── figures/              # Fig-001 ... Fig-010
└── release/              # Release notes and ResearchGate materials
```

The tree is a **target layout**, not an assertion that all listed support files already exist. Before publishing, verify that each relative link resolves, figures are readable at GitHub scale, license and citation metadata agree, and claims are matched to evidence.

## 14. Citation, attribution, and reuse

**Authors:** Sizhe Tan & GPT-Obot  
**Project:** *MET — Method Evolution and Transfer*  
**Version:** v0.1.0 (research draft)  
**License:** Apache-2.0 (planned repository license; confirm the actual `LICENSE` file before release)

A DOI should be added **only after** a real archival release assigns one. No DOI is claimed here.

Contributions, independent replications, critiques, and negative results are welcome. When reporting an implementation, specify which proposed contracts it actually satisfies and which remain unimplemented.

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Research position:** MET is an invitation to test whether methods can become durable, inspectable units of learning and relay. Its success must be demonstrated by *transfer, validation, and cumulative improvement*—not by the elegance of its diagrams or the number of method descriptions collected.
