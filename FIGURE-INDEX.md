# MET — Figure Index

**Project:** Method Evolution and Transfer (MET)  
**Release:** v0.1.0 (research proposal)  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Conceptual research diagrams; not empirical results  
**Date:** 2026-11-15

> **Evidence note.** These figures illustrate proposed interfaces, hypotheses, and research workflows. They do not establish that method transfer, persistent method learning, or autonomous method evolution has been demonstrated. Readers should consult [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md) for validation criteria.

## 1. Purpose and reading guidance

This index maps the ten MET diagrams to their principal claims, the associated research and specification documents, and recommended insertion points. The images are explanatory assets intended to support inspection, criticism, implementation planning, and subsequent relay. **An arrow represents a proposed information flow or dependency, not proof of a functioning implementation.**

The figures can be read in three passes:

1. **Orientation:** Figures 001, 002, and 010 explain the overall architecture, the relationship to parameter learning, and the three levels of method learning.
2. **Mechanisms:** Figures 003–008 cover method representation, residuals, localization, directional exploration, the learning loop, and negative knowledge.
3. **Collective evolution:** Figure 009 shows evidence-carrying relay between agents and the governance obligations of recipient-side validation.

## 2. Complete figure catalog

| ID | Image | Principal topic | Primary documents |
|---|---|---|---|
| Fig-001 | [MET Grand Architecture](figures/Fig-001-MET-Grand-Architecture.png) | System overview and interfaces | MET-001, MET-008, README |
| Fig-002 | [From Parameter to Method Learning](figures/Fig-002-From-Parameter-to-Method-Learning.png) | Complementary learning regimes | MET-001, MET-005, EXT-001 |
| Fig-003 | [Method Transfer Unit and Slicing](figures/Fig-003-Method-Transfer-Unit-and-Slicing.png) | MTU structure and segmentation | MET-002, SPEC-001, EXT-002 |
| Fig-004 | [Method Transfer Residual](figures/Fig-004-Method-Transfer-Residual.png) | Three residual classes and bridging | MET-003, SPEC-002 |
| Fig-005 | [Structural Method Localization](figures/Fig-005-Structural-Method-Localization.png) | Method relation and contextual retrieval | MET-004, SPEC-003 |
| Fig-006 | [Directional Method Transfer](figures/Fig-006-Directional-Method-Transfer.png) | Attractors, directional residual, CDE | MET-007, SPEC-004, EXT-004 |
| Fig-007 | [Method Learning Loop](figures/Fig-007-Method-Learning-Loop.png) | Evidence-gated learning and consolidation | MET-008, SPEC-005, SPEC-006 |
| Fig-008 | [Negative Knowledge and Reactivation](figures/Fig-008-Negative-Knowledge-and-Reactivation.png) | Scoped failures, No Branch, reopening | EXT-003, SPEC-005 |
| Fig-009 | [Collective Method Relay](figures/Fig-009-Collective-Method-Relay.png) | Multi-agent method and evidence transfer | EXT-005, MET-008 |
| Fig-010 | [Three Levels of Method Learning](figures/Fig-010-Three-Levels-of-Method-Learning.png) | Compositional, exploratory, autonomous | MET-006, EXT-006 |

**Repository convention:** The links above assume that the PNG files reside under `figures/` at the repository root. The previously distributed image folder may be named `MET-v0.1.0-figures/`; copy or rename that folder to `figures/` before publishing, or update all relative links consistently.

## 3. Figure-by-figure descriptions and placement

### Fig-001 — MET Grand Architecture

![Fig-001 — MET Grand Architecture](figures/Fig-001-MET-Grand-Architecture.png)

**Purpose.** Present the proposed MET architecture as a set of connected but separately testable functions: an LLM or other proposal engine, method transfer units (MTUs), method transfer residuals (MTRs), structural localization, candidate adaptation, independent validation, and persistent relay.

**Interpretation.** Proposal and retrieval are not equivalent to validated transfer. The architecture must preserve the provenance and limitations of each method asset, and must make independent evaluation possible.

**Recommended placement:** `README.md`, immediately after the short project overview; `research/MET-001-From-Parameter-to-Method-Learning.md`, after the conceptual architecture; `research/MET-008-Method-Learning-Loop-and-Relay.md`, in its integration overview.

**Caption:** *Figure 001. Proposed MET architecture: conditional method representation, residual-aware localization, validation, and evidence-carrying relay.*

### Fig-002 — From Parameter to Method Learning

![Fig-002 — From Parameter to Method Learning](figures/Fig-002-From-Parameter-to-Method-Learning.png)

**Purpose.** Contrast parameter-encoded, often implicit procedural competence with explicit method artifacts that can be versioned, inspected, adapted, and independently tested.

**Interpretation.** These are potentially complementary mechanisms. The diagram does **not** claim that parameter learning lacks methods, that explicit representation is always better, or that LLM explanations faithfully expose internal mechanisms.

**Recommended placement:** `research/MET-001-From-Parameter-to-Method-Learning.md`, after the motivation; `research/MET-005-LLM-and-Implicit-Method-Intelligence.md`, in the implicit/explicit distinction; `extensions/EXT-001-LLM-Latent-Method-Intelligence.md`, before the extraction and validation pathways.

**Caption:** *Figure 002. Parameter learning and explicit method learning as complementary sources and carriers of procedural competence.*

### Fig-003 — Method Transfer Unit and Slicing

![Fig-003 — Method Transfer Unit and Slicing](figures/Fig-003-Method-Transfer-Unit-and-Slicing.png)

**Purpose.** Show a candidate MTU's goal, preconditions, state interfaces, transformation, invariants, outcomes, evidence, and provenance, alongside execution, state–constraint, and learning-history slices.

**Interpretation.** A method boundary is a research choice that should be justified by obligations and future reuse, not merely by a contiguous execution trace. A learned policy may be part of an MTU; explicitness need not mean hand-written source code.

**Recommended placement:** `research/MET-002-Method-Transfer-Units-and-Slicing.md`, after MTU definition; `specifications/SPEC-001-Method-Transfer-Unit-IR.md`, near the schema overview; `extensions/EXT-002-Adaptive-Method-Segmentation.md`, in the segmentation framework.

**Caption:** *Figure 003. Proposed method-transfer-unit structure and three complementary slicing perspectives.*

### Fig-004 — Method Transfer Residual

![Fig-004 — Method Transfer Residual](figures/Fig-004-Method-Transfer-Residual.png)

**Purpose.** Distinguish **Applicability Residual** (whether source assumptions hold), **Transformation Residual** (what must change), and **Validation Residual** (what evidence remains missing).

**Interpretation.** Residuals are scoped, versioned assessments, not guaranteed scalar distances. A small transformation gap does not eliminate applicability or validation obligations.

**Recommended placement:** `research/MET-003-Method-Transfer-Residual.md`, after the three-part taxonomy; `specifications/SPEC-002-Method-Transfer-Residual.md`, near required fields; `cases/CASE-004-Beam-Boundary-Condition-Transfer.md`, before boundary-condition bridging.

**Caption:** *Figure 004. The three residual classes governing conditional method transfer and evidence closure.*

### Fig-005 — Structural Method Localization

![Fig-005 — Structural Method Localization](figures/Fig-005-Structural-Method-Localization.png)

**Purpose.** Describe the proposed interaction of UTN semantic/role alignment, a typed Method Relation Graph, Calling Graph dependencies, differential structures, and scoring to locate candidate methods.

**Interpretation.** Localization identifies candidates for examination; it does not establish applicability, correctness, or superiority. Graph relationships must carry scope and evidence rather than treating all links as interchangeable.

**Recommended placement:** `research/MET-004-Structural-Method-Localization.md`, in the main architecture; `specifications/SPEC-003-Method-Relation-and-Localization.md`, after relation types; `cases/CASE-001-AI-Coding-Method-Transfer.md`, in candidate discovery.

**Caption:** *Figure 005. Structural method localization using typed relations, role alignment, and differential evidence.*

### Fig-006 — Directional Method Transfer

![Fig-006 — Directional Method Transfer](figures/Fig-006-Directional-Method-Transfer.png)

**Purpose.** Illustrate how a known successful structural pattern can guide exploration of unfamiliar states through Method Attractors, Directional Transfer Residual, and constrained multi-step search.

**Interpretation.** An attractor is conditional directional evidence, not a proof of convergence or a requirement for monotonic progress. Search may temporarily move away from a target feature to satisfy constraints or respond to an adversary.

**Recommended placement:** `research/MET-007-Directional-Method-Transfer.md`, after the attractor definition; `specifications/SPEC-004-Directional-Method-Transfer.md`, near scoring; `cases/CASE-003-Chess-and-Success-Attractors.md`, before experimental search design; `extensions/EXT-004-Method-Attractors-and-Strategy.md`, in the strategy section.

**Caption:** *Figure 006. Attractor-guided directional method transfer with contextual residuals and non-monotonic CDE search.*

### Fig-007 — Method Learning Loop

![Fig-007 — Method Learning Loop](figures/Fig-007-Method-Learning-Loop.png)

**Purpose.** Present the research loop: observe/question and specify → localize/retrieve → bridge/generate → execute/validate → consolidate/relay, with feedback to future episodes.

**Interpretation.** Repeated execution is not automatically learning. Evidence of a persistent method-learning delta requires held-out tasks, strong baselines, leakage control, and cost-aware measurement. A Learning Ledger should preserve all relevant decisions and failures.

**Recommended placement:** `START-HERE.md`, after the introductory example; `research/MET-008-Method-Learning-Loop-and-Relay.md`, at the loop overview; `specifications/SPEC-005-Method-Learning-Loop.md`, before stage contracts; `specifications/SPEC-006-Validation-and-Conformance.md`, near evidence levels.

**Caption:** *Figure 007. Evidence-gated method learning loop, including validation, persistence, and relay.*

### Fig-008 — Negative Knowledge and Reactivation

![Fig-008 — Negative Knowledge and Reactivation](figures/Fig-008-Negative-Knowledge-and-Reactivation.png)

**Purpose.** Explain the difference between observed failure, resource-limited search termination, heuristic pruning, and proven infeasibility, and show how changed assumptions or new evidence can trigger conditional reactivation.

**Interpretation.** A failed method application is evidence about a method–context relation, not universal invalidity. Reactivation must preserve safety constraints and require renewed validation. A No Branch marker must not silently become a theorem.

**Recommended placement:** `extensions/EXT-003-Negative-Knowledge-and-Reactivation.md`, after the evidence taxonomy; `cases/CASE-002-Robot-Recovery-and-Action-Closure.md`, near recoverability; `cases/CASE-005-Scheduling-Method-Relay.md`, near infeasibility and pruning.

**Caption:** *Figure 008. Scoped negative knowledge and evidence-controlled reactivation of previously closed branches.*

### Fig-009 — Collective Method Relay

![Fig-009 — Collective Method Relay](figures/Fig-009-Collective-Method-Relay.png)

**Purpose.** Illustrate the transfer of MTUs, residuals, provenance, validation evidence, negative knowledge, and version information between agents, followed by recipient-side checks and relay-back.

**Interpretation.** A relay package is not merely a successful answer or an instruction. A recipient must independently re-evaluate applicability and safety in its own context. Collective improvement is a testable hypothesis, not a guaranteed consequence of exchanging artifacts.

**Recommended placement:** `extensions/EXT-005-Collective-Method-Relay.md`, in the architecture; `research/MET-008-Method-Learning-Loop-and-Relay.md`, in the relay section; `cases/CASE-005-Scheduling-Method-Relay.md`, in multi-agent transfer.

**Caption:** *Figure 009. Evidence-carrying collective method relay with recipient-side validation and versioned feedback.*

### Fig-010 — Three Levels of Method Learning

![Fig-010 — Three Levels of Method Learning](figures/Fig-010-Three-Levels-of-Method-Learning.png)

**Purpose.** Position three research levels: (1) compositional reuse and small-gap transfer, (2) exploratory/directional transfer, and (3) autonomous method evolution and learning-policy improvement.

**Interpretation.** These are proposed capability levels, not a validated maturity scale. Level 3 is not demonstrated by generating many candidate methods; it requires evidence that the method-acquisition process itself improves on held-out future tasks.

**Recommended placement:** `README.md`, in the research roadmap; `START-HERE.md`, in the levels overview; `research/MET-006-Three-Levels-of-Method-Learning.md`, after level definitions; `extensions/EXT-006-Autonomous-Method-Evolution.md`, in the autonomous learning-policy section.

**Caption:** *Figure 010. Three proposed levels of method learning: compositional, exploratory, and autonomous evolution.*

## 4. Cross-reference matrix

The following is an **editorial placement plan**, not a claim that each Markdown source already embeds the figure.

| Figure | Research | Specification | Case | Extension |
|---|---|---|---|---|
| 001 | MET-001, MET-008 | SPEC-005 | CASE-001 | EXT-005 |
| 002 | MET-001, MET-005 | SPEC-001 | CASE-001 | EXT-001 |
| 003 | MET-002 | SPEC-001 | CASE-002 | EXT-002 |
| 004 | MET-003 | SPEC-002 | CASE-004 | EXT-003 |
| 005 | MET-004 | SPEC-003 | CASE-001 | EXT-002 |
| 006 | MET-007 | SPEC-004 | CASE-003 | EXT-004 |
| 007 | MET-008 | SPEC-005, SPEC-006 | CASE-001 | EXT-006 |
| 008 | MET-008 | SPEC-005 | CASE-002, CASE-005 | EXT-003 |
| 009 | MET-008 | SPEC-006 | CASE-005 | EXT-005 |
| 010 | MET-006 | SPEC-006 | CASE-003 | EXT-006 |

## 5. Insertion conventions

For root-level Markdown files such as `README.md`:

```markdown
![MET Grand Architecture](figures/Fig-001-MET-Grand-Architecture.png)

*Figure 001. Proposed MET architecture: conditional method representation, residual-aware localization, validation, and evidence-carrying relay.*
```

For Markdown files under `research/`, `specifications/`, `cases/`, or `extensions/`, use the parent-relative path:

```markdown
![Method Transfer Residual](figures/Fig-004-Method-Transfer-Residual.png)

*Figure 004. The three residual classes governing conditional method transfer and evidence closure.*
```

Do not use absolute local paths, temporary download links, or case-insensitive assumptions in repository Markdown. Keep image filenames and numbering stable across releases. Prefer one figure at the first substantive explanation, with links elsewhere rather than repeating the same large image excessively.

## 6. Diagram semantics and scientific caution

- **Boxes:** proposed entities, operations, or evidence records; they do not imply implementation completeness.
- **Solid arrows:** intended information or control flow; not a proof of causation.
- **Feedback arrows:** proposed iterative updates; not proof of convergence or recursive self-improvement.
- **Attractor arrows:** conditional search guidance; not a monotonic optimization guarantee.
- **Validation gates:** independent checks that must be specified and executed before promoting claims.
- **No Branch symbols:** scope-dependent negative knowledge; not necessarily global impossibility.
- **Agent-to-agent arrows:** a relay protocol proposal; not evidence of measured collective benefit.

The exact semantics of each graphic must be reconciled against its primary SPEC before release. In particular, check that the diagram does not conflate (a) localization with applicability, (b) task success with transfer success, (c) transfer success with persistent learning, or (d) candidate generation with autonomous improvement.

## 7. Visual quality and repository release checks

Before a GitHub/Zenodo release:

- [ ] Confirm that all ten named PNG files exist in `figures/` and links resolve with exact case.
- [ ] Confirm each image is **under 300 KB**, as required for this repository's lightweight figure policy.
- [ ] Inspect each diagram at normal browser scale; correct unreadable text, clipped labels, or ambiguous arrows.
- [ ] Confirm terminology and acronym expansions against `GLOSSARY.md` and SPEC-001 through SPEC-006.
- [ ] Verify that diagrams do not imply validated experiments where only research proposals exist.
- [ ] Verify that insertion captions match this index and that figure numbers are unique.
- [ ] Check alt text for accessibility and keep meaningful content outside images in searchable Markdown.
- [ ] Check that images are embedded in their intended documents; the placement matrix alone does not insert them.
- [ ] Record any diagram revisions in `CHANGELOG.md` and avoid silently reusing a figure ID for a different concept.
- [ ] Recheck the images after GitHub rendering and before DOI archiving.

## 8. Figure inventory and size verification

The ten named files are the release targets. Size should be checked on the **actual files included in the release**, for example:

```bash
find figures -maxdepth 1 -name 'Fig-*.png' -print | sort
find figures -maxdepth 1 -name 'Fig-*.png' -size +299k -print
```

The second command is a preliminary filesystem check; for a strict decimal 300,000-byte limit use a byte-accurate script. Passing a size check does not substitute for visual or terminology review.

## 9. Suggested reader pathways

**Architecture-first:** Fig-001 → Fig-002 → Fig-010 → Fig-007.  
**Engineering-first:** Fig-003 → Fig-004 → Fig-005 → Fig-007.  
**Exploration-first:** Fig-006 → Fig-008 → Fig-010.  
**Collective-learning-first:** Fig-009 → Fig-007 → Fig-008 → Fig-010.

## 10. Related repository documents

- [README](README.md) — project overview and entry point.
- [START-HERE](START-HERE.md) — concise introduction and guided reading paths.
- [CONTENTS](CONTENTS.md) — full document navigation.
- [GLOSSARY](GLOSSARY.md) — definitions and terminology boundaries.
- [MET-008](research/MET-008-Method-Learning-Loop-and-Relay.md) — loop and relay synthesis.
- [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md) — evidence and conformance requirements.
- [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md) — proposed autonomous evolution research direction.

---

**Research status:** MET v0.1.0 is a specification-first research program. The figures support conceptual communication and future tests; they should not be cited as independent experimental validation.

**Attribution:** Sizhe Tan & GPT-Obot.  
**License:** Apache-2.0 (subject to the repository's published license and applicable asset rights).
