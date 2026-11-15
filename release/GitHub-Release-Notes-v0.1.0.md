# MET v0.1.0 — Initial Research Framework and Validation Blueprint

**Project:** Method Evolution and Transfer (MET)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** `v0.1.0` (proposed; publish only after repository checks)  
**License:** Apache-2.0 (subject to presence of the repository `LICENSE` file)  
**Artifact type:** Specification-first research manuscript and proposed validation program

## Release summary

MET v0.1.0 introduces a research framework for representing, adapting, validating, retaining, and relaying **methods** as explicit, inspectable units. The motivating question is whether systems that preserve and revise reusable methods can achieve measurable improvements in *future method acquisition and transfer*, beyond what strong language-model, retrieval, tool-use, and domain-specific baselines already provide.

The framework does **not** assume that parameter learning and method learning are mutually exclusive. Instead, it investigates interfaces between implicit model capabilities and explicit, evidence-governed method structures. This release presents conceptual models, proposed interface specifications, worked research cases, falsifiable hypotheses, and a staged evaluation roadmap. **It does not report a validated performance improvement or an implemented MET runtime.**

## What's included

### Core research program — 8 papers

- `research/MET-001-From-Parameter-to-Method-Learning.md` — research motivation and conceptual distinctions.
- `research/MET-002-Method-Transfer-Units-and-Slicing.md` — Method Transfer Units (MTUs), interfaces, and segmentation.
- `research/MET-003-Method-Transfer-Residual.md` — explicit applicability, transformation, and validation residuals.
- `research/MET-004-Structural-Method-Localization.md` — structural retrieval and method relations.
- `research/MET-005-LLM-and-Implicit-Method-Intelligence.md` — LLMs as method proposal and extraction engines, with limits.
- `research/MET-006-Three-Levels-of-Method-Learning.md` — compositional, exploratory, and autonomous levels.
- `research/MET-007-Directional-Method-Transfer.md` — directional search, method attractors, and strategy transfer.
- `research/MET-008-Method-Learning-Loop-and-Relay.md` — learning lifecycle, evidence ledger, and relay.

### Proposed contracts — 6 specifications

- `specifications/SPEC-001-Method-Transfer-Unit-IR.md`
- `specifications/SPEC-002-Method-Transfer-Residual.md`
- `specifications/SPEC-003-Method-Relation-and-Localization.md`
- `specifications/SPEC-004-Directional-Method-Transfer.md`
- `specifications/SPEC-005-Method-Learning-Loop.md`
- `specifications/SPEC-006-Validation-and-Conformance.md`

These documents define proposed representations, interfaces, evidence expectations, and conformance profiles. They are **design specifications**, not declarations of an already-conformant implementation.

### Research cases — 5

- `cases/CASE-001-AI-Coding-Method-Transfer.md` — software interface evolution, including asynchronous behavior, cancellation, and idempotency.
- `cases/CASE-002-Robot-Recovery-and-Action-Closure.md` — safe recovery, execution closure, and conditional failure knowledge.
- `cases/CASE-003-Chess-and-Success-Attractors.md` — directional transfer from successful strategic structures.
- `cases/CASE-004-Beam-Boundary-Condition-Transfer.md` — engineering method transfer under changed boundary conditions.
- `cases/CASE-005-Scheduling-Method-Relay.md` — constraint-aware scheduling and transfer across instances.

The cases illustrate proposed mechanisms and independent acceptance criteria; they should not be read as completed benchmark studies.

### Exploratory extensions — 6

- `extensions/EXT-001-LLM-Latent-Method-Intelligence.md`
- `extensions/EXT-002-Adaptive-Method-Segmentation.md`
- `extensions/EXT-003-Negative-Knowledge-and-Reactivation.md`
- `extensions/EXT-004-Method-Attractors-and-Strategy.md`
- `extensions/EXT-005-Collective-Method-Relay.md`
- `extensions/EXT-006-Autonomous-Method-Evolution.md`

### Diagrams — 10

The `figures/` directory is planned to include `Fig-001` through `Fig-010`, covering the grand architecture, parameter-to-method distinction, MTU slicing, residuals, localization, directional transfer, learning loop, negative knowledge/reactivation, collective relay, and the three levels of method learning. Verify all referenced PNGs and their file sizes in the actual repository before tagging.

### Navigation, validation, and governance

The initial package also includes or plans the following root-level artifacts:

- `README.md`, `START-HERE.md`, `CONTENTS.md`, `GLOSSARY.md`, `FIGURE-INDEX.md`
- `FUTURE-DIRECTIONS.md`, `OPEN-QUESTIONS.md`
- `TESTABLE-HYPOTHESES.md` — 20 proposed falsifiable hypotheses (`MET-H001`–`MET-H020`).
- `VALIDATION-ROADMAP.md` — staged experiments, independent oracles, comparator design, and evidence gates.
- `CLAIMS-AND-EVIDENCE.md` — 30 tracked research claims (`MET-C001`–`MET-C030`) and their evidence status.
- `BASELINES-AND-RELATED-WORK.md` — related approaches, strong baselines, and proposed ablations.
- `CHANGELOG.md`, `CITATION.cff`, `.zenodo.json`, and `LICENSE` (verify presence and correctness).

## Main research proposals

**Method Transfer Unit (MTU).** An inspectable representation of a reusable method with goal, state interface, applicability conditions, transformation, invariants, expected outcomes, provenance, and evidence. An MTU may describe a computational procedure, policy, or hybrid method; it need not be equivalent to executable source code.

**Method Transfer Residual (MTR).** Explicit accounting for what is not yet justified in a proposed transfer: applicability gaps, transformation gaps, and validation gaps. A plausible analogy or retrieved method is not automatically a valid transfer.

**Structural Method Localization.** Retrieval and alignment through typed method relationships, calling/dependency structures, state constraints, and contextual scoring. Localization narrows candidates; it does not substitute for an independent validity check.

**Directional Method Transfer (DMT).** Search guided by structural features of successful methods or states, including method attractors and multi-step adaptation. Directional progress is a hypothesis to test, not a guarantee of monotonic improvement or success.

**Method Learning Loop and Relay.** A proposed cycle of observation/question formation, localization, bridging, execution/validation, and evidence-scoped consolidation. Relay packages should preserve contracts, versions, failure knowledge, provenance, and recipient-side revalidation obligations.

**Three levels of method learning.** (1) Compositional reuse, (2) exploratory and directional adaptation, and (3) bounded autonomous method evolution. Level 3 is a longer-term research direction, not an established capability of this release.

## Validation priorities

The proposed first experimental program focuses on:

1. **AI coding transfer:** compare MET variants against strong LLM-only, LLM+retrieval, and LLM+tools/tests baselines under matched or transparently cost-accounted budgets.
2. **Persistent learning:** test whether validated method artifacts improve later held-out tasks, rather than merely growing a memory inventory.
3. **Segmentation and negative knowledge:** evaluate adaptive MTU boundaries, scoped No Branch records, and conditional reactivation.
4. **Directional search:** compare method-attractor guidance with uninformed and established heuristic search on independently checkable tasks.
5. **Cross-agent relay:** measure recipient-side transfer after changes in assumptions, constraints, and execution context.

Domain-specific solvers and established methods remain essential comparators for robotics, games, mechanics, and scheduling. Evaluation must account for leakage, model/tool budgets, candidate counts, oracle independence, uncertainty, and negative transfer.

## Evidence and limitations

At the time this manuscript package was prepared:

- The architecture, specifications, cases, and experiments are **research proposals**.
- No MET-wide benchmark advantage has been established.
- No independently replicated improvement in durable method learning has been established.
- No autonomous method-evolution result is claimed.
- A well-formed MTU, successful task execution, successful transfer, and persistent learning improvement are distinct evidence levels.
- Bibliographic metadata and current related-work coverage require final verification before scholarly dissemination.

A negative or inconclusive experimental result should be retained with its conditions and artifacts. Claims should be promoted, qualified, or withdrawn based on evidence rather than narrative consistency.

## Suggested reading order

1. `START-HERE.md` — orientation and research boundaries.
2. `research/MET-001-From-Parameter-to-Method-Learning.md` — motivation.
3. `research/MET-002-Method-Transfer-Units-and-Slicing.md` and `research/MET-003-Method-Transfer-Residual.md` — core abstractions.
4. `research/MET-004-Structural-Method-Localization.md` and `research/MET-007-Directional-Method-Transfer.md` — retrieval and exploration.
5. `research/MET-008-Method-Learning-Loop-and-Relay.md` — learning and relay.
6. `specifications/SPEC-006-Validation-and-Conformance.md`, `TESTABLE-HYPOTHESES.md`, and `VALIDATION-ROADMAP.md` — testability.
7. `CLAIMS-AND-EVIDENCE.md` and `BASELINES-AND-RELATED-WORK.md` — epistemic status and competing approaches.

## Before publishing this GitHub release

- [ ] Verify the actual repository tree against every path listed above.
- [ ] Confirm all 10 figures exist, render correctly, and meet size targets.
- [ ] Confirm the Apache-2.0 `LICENSE` file and metadata consistency.
- [ ] Validate `CITATION.cff` and `.zenodo.json`; add the real repository URL when known.
- [ ] Check cross-references, claims, dates, and bibliography.
- [ ] Tag the final commit as `v0.1.0` and ensure this text matches the tagged content.
- [ ] After publication, record the actual release URL, release date, and Zenodo DOI (if minted) without backdating or inventing them.

## Citation and reuse

Please cite the final tagged repository release and, when available, its Zenodo DOI. The repository's `CITATION.cff` and `.zenodo.json` are the intended metadata sources. The research program is designed for critical examination, independent baselines, falsification, and collective method-learning relay.

---

**Release status:** Draft release notes for a proposed initial public research release; publication and DOI assignment are not asserted by this document.
