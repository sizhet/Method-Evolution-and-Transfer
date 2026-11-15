# MET — Method Evolution and Transfer
## Contents and Repository Navigation

**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research framework and proposed specifications; experimental validation remains open  
**Date:** 2026-11-15

> **Navigation principle:** This index distinguishes completed research manuscripts and figures from planned repository-support files. A documented hypothesis, proposed specification, or case-study design is not an experimentally established result.

---

## 1. Start Here

| Document | Purpose |
|---|---|
| [README.md](README.md) | Overview, research position, architecture, and full project orientation |
| [START-HERE.md](START-HERE.md) | Fast introduction, core concepts, examples, and audience-specific reading routes |
| **CONTENTS.md** | Complete repository map and cross-reference index (this file) |
| [GLOSSARY.md](GLOSSARY.md) | *Planned*: terminology, acronyms, and distinctions |
| [FIGURE-INDEX.md](FIGURE-INDEX.md) | *Planned*: figure captions, placement, and references |

**Core question:** Can selected implicit or demonstrated capabilities be represented as conditional, inspectable, reusable methods—and can their validated transfer improve future learning beyond strong alternatives?

## 2. Repository Layout

The following layout is the **intended GitHub layout**. Individual source files may initially be distributed as standalone downloads; place them in the corresponding directories before publishing links.

```text
MET/
├── README.md
├── START-HERE.md
├── CONTENTS.md
├── GLOSSARY.md                         [planned]
├── FIGURE-INDEX.md                     [planned]
├── FUTURE-DIRECTIONS.md                [planned]
├── OPEN-QUESTIONS.md                   [planned]
├── TESTABLE-HYPOTHESES.md              [planned]
├── VALIDATION-ROADMAP.md               [planned]
├── CLAIMS-AND-EVIDENCE.md              [planned]
├── BASELINES-AND-RELATED-WORK.md       [planned]
├── CHANGELOG.md                        [planned]
├── LICENSE                             [planned: Apache-2.0]
├── CITATION.cff                        [planned]
├── .zenodo.json                        [planned]
├── research/                           [8 research manuscripts]
├── specifications/                     [6 proposed specifications]
├── cases/                              [5 research case designs]
├── extensions/                         [6 research extensions]
├── figures/                            [10 conceptual diagrams]
├── GitHub-Release-Notes-v0.1.0.md      [planned]
├── ResearchGate-Description.txt        [planned]
└── MET-v0.1.0-ResearchGate-Overview.pdf [planned]
```

The 25 core texts and 10 diagrams have been drafted. The status of any future experimental implementation, test execution, benchmark, or third-party replication must be reported separately.

## 3. Research Papers — Foundations and Mechanisms (8)

| ID | Manuscript | Primary research question |
|---|---|---|
| MET-001 | [From Parameter to Method Learning](research/MET-001-From-Parameter-to-Method-Learning.md) | What distinguishes implicit competence from explicit, durable method assets? |
| MET-002 | [Method Transfer Units and Slicing](research/MET-002-Method-Transfer-Units-and-Slicing.md) | How should methods be represented and segmented for transfer? |
| MET-003 | [Method Transfer Residual](research/MET-003-Method-Transfer-Residual.md) | What remains unresolved between a source method and a target task? |
| MET-004 | [Structural Method Localization](research/MET-004-Structural-Method-Localization.md) | Where does a candidate method apply, and what must be adapted? |
| MET-005 | [LLM and Implicit Method Intelligence](research/MET-005-LLM-and-Implicit-Method-Intelligence.md) | How can LLM-generated or latent methods complement explicit method structures? |
| MET-006 | [Three Levels of Method Learning](research/MET-006-Three-Levels-of-Method-Learning.md) | How do composition, exploration, and autonomous evolution differ? |
| MET-007 | [Directional Method Transfer](research/MET-007-Directional-Method-Transfer.md) | Can successful structural precedents guide exploration without prescribing a solution? |
| MET-008 | [Method Learning Loop and Relay](research/MET-008-Method-Learning-Loop-and-Relay.md) | How can proposed methods be tested, consolidated, and relayed? |

**Suggested foundation sequence:** MET-001 → MET-002 → MET-003 → MET-004 → MET-007 → MET-008. Read MET-005 and MET-006 for wider context.

## 4. Specifications — Proposed Contracts (6)

These documents specify intended semantics and conformance tests; they do **not** by themselves certify a working implementation.

| ID | Specification | Contract focus |
|---|---|---|
| SPEC-001 | [Method Transfer Unit IR](specifications/SPEC-001-Method-Transfer-Unit-IR.md) | MTU fields, preconditions, invariants, provenance, versions |
| SPEC-002 | [Method Transfer Residual](specifications/SPEC-002-Method-Transfer-Residual.md) | Applicability, transformation, and validation residuals |
| SPEC-003 | [Method Relation and Localization](specifications/SPEC-003-Method-Relation-and-Localization.md) | Typed method relations, candidate retrieval, localization evidence |
| SPEC-004 | [Directional Method Transfer](specifications/SPEC-004-Directional-Method-Transfer.md) | Method attractors, directional scores, constrained exploration |
| SPEC-005 | [Method Learning Loop](specifications/SPEC-005-Method-Learning-Loop.md) | Loop stages, event ledger, candidate promotion, relay |
| SPEC-006 | [Validation and Conformance](specifications/SPEC-006-Validation-and-Conformance.md) | Independent verification, baselines, holdouts, and reproducibility |

**Implementation-oriented sequence:** SPEC-001 → SPEC-002 → SPEC-003 → SPEC-005 → SPEC-006; add SPEC-004 when evaluating directional search.

## 5. Case Studies — Testable Research Designs (5)

| ID | Case | Primary transfer stress test | Independent validation target |
|---|---|---|---|
| CASE-001 | [AI Coding Method Transfer](cases/CASE-001-AI-Coding-Method-Transfer.md) | Synchronous API to asynchronous, cancellable, idempotent behavior | Tests, concurrency/race checks, contract invariants |
| CASE-002 | [Robot Recovery and Action Closure](cases/CASE-002-Robot-Recovery-and-Action-Closure.md) | Recovery across changing postures and constraints | Simulation, safety constraints, recovery metrics |
| CASE-003 | [Chess and Success Attractors](cases/CASE-003-Chess-and-Success-Attractors.md) | Success-pattern-guided search in unfamiliar positions | Legal moves, game outcomes, strong search baselines |
| CASE-004 | [Beam Boundary Condition Transfer](cases/CASE-004-Beam-Boundary-Condition-Transfer.md) | Reuse of physics under changed support conditions | Boundary conditions, equilibrium, analytic/numerical cross-checks |
| CASE-005 | [Scheduling Method Relay](cases/CASE-005-Scheduling-Method-Relay.md) | Method adaptation and multi-agent relay under changed constraints | Feasibility, objective values, optimization baselines |

**Experimental status:** These are research designs and proposed test cases, not reports of completed MET superiority experiments. Task success alone does not demonstrate transferable learning.

## 6. Extensions — Research Frontiers (6)

| ID | Extension | Proposed frontier |
|---|---|---|
| EXT-001 | [LLM Latent Method Intelligence](extensions/EXT-001-LLM-Latent-Method-Intelligence.md) | Extracting and validating selected latent method capabilities |
| EXT-002 | [Adaptive Method Segmentation](extensions/EXT-002-Adaptive-Method-Segmentation.md) | Learning when to split, merge, or re-bound methods |
| EXT-003 | [Negative Knowledge and Reactivation](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md) | Scoped failures, No Branch semantics, and conditional reopening |
| EXT-004 | [Method Attractors and Strategy](extensions/EXT-004-Method-Attractors-and-Strategy.md) | Directional evidence and strategy-level MTUs |
| EXT-005 | [Collective Method Relay](extensions/EXT-005-Collective-Method-Relay.md) | Cross-agent transfer with recipient-side validation |
| EXT-006 | [Autonomous Method Evolution](extensions/EXT-006-Autonomous-Method-Evolution.md) | Autonomous questioning, method revision, and bounded learning-policy evolution |

**Suggested frontier sequence:** EXT-001 → EXT-002 → EXT-003 → EXT-004 → EXT-005 → EXT-006. These extensions are proposals and should not be interpreted as demonstrated autonomous learning capabilities.

## 7. Figures — Conceptual Architecture Set (10)

The diagrams are conceptual illustrations, **not empirical plots**. All paths assume the final GitHub `figures/` directory.

| Figure | Caption | Primary related texts |
|---|---|---|
| [Fig-001](figures/Fig-001-MET-Grand-Architecture.png) | MET Grand Architecture | README, MET-001, MET-008 |
| [Fig-002](figures/Fig-002-From-Parameter-to-Method-Learning.png) | From Parameter to Method Learning | MET-001, MET-005, EXT-001 |
| [Fig-003](figures/Fig-003-Method-Transfer-Unit-and-Slicing.png) | Method Transfer Unit and Slicing | MET-002, SPEC-001, EXT-002 |
| [Fig-004](figures/Fig-004-Method-Transfer-Residual.png) | Method Transfer Residual | MET-003, SPEC-002 |
| [Fig-005](figures/Fig-005-Structural-Method-Localization.png) | Structural Method Localization | MET-004, SPEC-003 |
| [Fig-006](figures/Fig-006-Directional-Method-Transfer.png) | Directional Method Transfer | MET-007, SPEC-004, CASE-003, EXT-004 |
| [Fig-007](figures/Fig-007-Method-Learning-Loop.png) | Method Learning Loop | MET-008, SPEC-005, SPEC-006 |
| [Fig-008](figures/Fig-008-Negative-Knowledge-and-Reactivation.png) | Negative Knowledge and Reactivation | EXT-003, CASE-002 |
| [Fig-009](figures/Fig-009-Collective-Method-Relay.png) | Collective Method Relay | EXT-005, CASE-005 |
| [Fig-010](figures/Fig-010-Three-Levels-of-Method-Learning.png) | Three Levels of Method Learning | MET-006, EXT-006 |

For a reader-facing overview, begin with **Fig-001**, **Fig-007**, and **Fig-010**. For engineering detail, use Fig-003 through Fig-006.

## 8. Concept-to-Document Crosswalk

| Concept | Definition / theory | Proposed contract | Case or extension |
|---|---|---|---|
| Parameter vs. method learning | MET-001, MET-005 | SPEC-006 | EXT-001 |
| MTU and method slicing | MET-002 | SPEC-001 | CASE-001, CASE-002, EXT-002 |
| MTR and gap bridging | MET-003 | SPEC-002 | CASE-001, CASE-004 |
| Method relations and localization | MET-004 | SPEC-003 | CASE-004, CASE-005 |
| Directional transfer / attractors | MET-007 | SPEC-004 | CASE-003, EXT-004 |
| Method Learning Loop | MET-008 | SPEC-005, SPEC-006 | CASE-001, EXT-006 |
| Negative knowledge / reactivation | MET-008 | SPEC-002, SPEC-005 | CASE-002, EXT-003 |
| Collective Relay | MET-008 | SPEC-005, SPEC-006 | CASE-005, EXT-005 |
| Autonomous method evolution | MET-006, MET-008 | SPEC-006 (research-facing checks) | EXT-006 |

## 9. Reading Paths by Audience

**New reader (20–40 minutes):** [START-HERE](START-HERE.md) → [MET-001](research/MET-001-From-Parameter-to-Method-Learning.md) → [Fig-001](figures/Fig-001-MET-Grand-Architecture.png) → [CASE-001](cases/CASE-001-AI-Coding-Method-Transfer.md).

**Engineer or implementer:** [MET-002](research/MET-002-Method-Transfer-Units-and-Slicing.md) → [SPEC-001](specifications/SPEC-001-Method-Transfer-Unit-IR.md) → [SPEC-002](specifications/SPEC-002-Method-Transfer-Residual.md) → [SPEC-003](specifications/SPEC-003-Method-Relation-and-Localization.md) → [SPEC-005](specifications/SPEC-005-Method-Learning-Loop.md) → [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md).

**Research reviewer:** [MET-001](research/MET-001-From-Parameter-to-Method-Learning.md) → [MET-006](research/MET-006-Three-Levels-of-Method-Learning.md) → [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md) → [CASE-001](cases/CASE-001-AI-Coding-Method-Transfer.md) → [CASE-004](cases/CASE-004-Beam-Boundary-Condition-Transfer.md).

**Strategy and search researcher:** [MET-007](research/MET-007-Directional-Method-Transfer.md) → [SPEC-004](specifications/SPEC-004-Directional-Method-Transfer.md) → [CASE-003](cases/CASE-003-Chess-and-Success-Attractors.md) → [EXT-004](extensions/EXT-004-Method-Attractors-and-Strategy.md).

**Collective-learning researcher:** [MET-008](research/MET-008-Method-Learning-Loop-and-Relay.md) → [CASE-005](cases/CASE-005-Scheduling-Method-Relay.md) → [EXT-003](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md) → [EXT-005](extensions/EXT-005-Collective-Method-Relay.md) → [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md).

## 10. Validation and Claim Boundaries

MET distinguishes the following claims:

1. **A method was proposed or described.** An artifact or explanation exists.
2. **The method passed structural checks.** Its representation satisfies a declared contract.
3. **The method solved a target task.** An independent evaluator accepted the task outcome.
4. **The method transferred.** Reuse or adaptation succeeded on appropriately separated target tasks.
5. **Method learning improved future acquisition.** Held-out performance or learning efficiency improved against strong, budget-matched baselines.
6. **Autonomous method evolution occurred.** The system improved the method-acquisition process itself under an independently evaluated, bounded protocol.

Higher claims cannot be inferred automatically from lower ones. Report negative transfer, failed cases, leakage risks, compute and tool budgets, and uncertainty. Use [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md) for the proposed evaluation contract.

## 11. Relationship to the Wider SI Research Program

MET is intended to interface with—not replace—related research directions:

- **SIF / UTN:** structural intelligence organization and localization.
- **CDE:** constrained delta generation, branching, search, and state/constraint evolution.
- **OCSRE / WE-SIO:** object-centric representations, differential computation, and learning interfaces.
- **AQSI:** autonomous question and residual generation.
- **SSICR / Chess-SSIL:** strategy generation and adversarial evaluation.
- **UIERU / Relay:** reusable intelligence units and collective transfer.
- **SCI-CON:** questions about subjectivity and consciousness; no consciousness claim follows from MET alone.

These are conceptual interfaces. Cross-framework compatibility and empirical gains require explicit tests.

## 12. Repository Publication Checklist

- [x] Eight Research manuscripts drafted.
- [x] Six proposed Specifications drafted.
- [x] Five Case study designs drafted.
- [x] Six Extensions drafted.
- [x] Ten conceptual figures drafted.
- [x] README, START-HERE, and CONTENTS drafted.
- [ ] Place files into the intended GitHub directory layout and verify all relative links.
- [ ] Complete GLOSSARY and FIGURE-INDEX; reconcile terminology and captions with source texts.
- [ ] Complete OPEN-QUESTIONS, TESTABLE-HYPOTHESES, VALIDATION-ROADMAP, CLAIMS-AND-EVIDENCE, and BASELINES-AND-RELATED-WORK.
- [ ] Complete FUTURE-DIRECTIONS, CHANGELOG, Apache-2.0 LICENSE, CITATION.cff, and .zenodo.json.
- [ ] Complete GitHub Release Notes, ResearchGate description, and overview PDF.
- [ ] Review all claims, examples, conformance identifiers, and figure labels for consistency.
- [ ] Perform release-time checks for links, figure sizes, metadata, and attribution.

**Publication status:** Manuscript completion does not imply DOI assignment, software conformance, empirical confirmation, or external peer review.

---

**Citation and attribution:** Sizhe Tan & GPT-Obot. *Method Evolution and Transfer (MET), v0.1.0*. Research proposal and specifications. Formal citation metadata will be supplied in `CITATION.cff` and `.zenodo.json` when prepared; do not assume an assigned DOI until one exists.

**License intention:** Apache License 2.0; include the actual `LICENSE` file before publication.
