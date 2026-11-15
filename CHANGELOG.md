# Changelog — MET: Method Evolution and Transfer

**Research repository:** MET — Method Evolution and Transfer  
**Authors:** Sizhe Tan & GPT-Obot  
**Document status:** Research manuscript / release preparation  
**Version under preparation:** `v0.1.0`  
**Last updated:** 2026-11-15  
**License intention:** Apache-2.0 (confirm repository `LICENSE` before release)

> This changelog records the scope of the initial research-manuscript package. It does **not** claim that MET has been implemented, experimentally validated, independently reproduced, published with a DOI, or released on GitHub. Those are separate milestones requiring evidence.

## [Unreleased] — Release preparation

### Pending before the initial tagged release

- Confirm that all manuscript files and image references have been committed to their intended repository paths.
- Review scientific terminology and cross-document consistency, particularly the evidence ladder and the distinction between task success, method transfer, and persistent learning.
- Inspect the ten diagrams at publication size for legibility and semantic correctness; verify each PNG remains below the repository's 300 KB target.
- Complete or verify `LICENSE`, `CITATION.cff`, `.zenodo.json`, release notes, and ResearchGate description/overview artifacts.
- Verify the bibliography and any contemporary related-work claims against authoritative source records.
- Check all links, paths, figure citations, spelling, and release metadata; confirm that the tag, release date, and DOI fields are not prematurely populated.
- Preserve the current absence of implementation and benchmark results as an explicit limitation, not an implied achievement.

### Known limitations / explicit leftovers

- No MET implementation, executable reference system, public benchmark suite, or independently replicated evaluation is included in the manuscript package by default.
- MTU/MTR, localization, directional transfer, adaptive segmentation, negative-knowledge reactivation, collective relay, and autonomous evolution are **proposed research structures**, not demonstrated performance improvements.
- The five case studies specify research protocols and examples; they should not be described as completed experimental validations.
- The architecture's comparative advantages over strong LLM, retrieval, tool-using, planning, reinforcement-learning, and domain-specialized baselines remain unproven.
- Persistent Method Learning Delta and improvements to the process of learning methods remain central open empirical questions.
- Security, authorization, privacy, and recipient-side validation requirements need executable conformance tests before deployment claims.

---

## [0.1.0] — 2026-11-15 (manuscript baseline; release pending)

**Theme:** From implicit procedural competence to explicit, conditional, verifiable, transferable method assets.

This entry describes the content prepared for the prospective first research release. The date is the manuscript preparation date, **not** an assertion of a published release date.

### Added — Research papers (8)

| ID | File | Focus |
|---|---|---|
| MET-001 | `research/MET-001-From-Parameter-to-Method-Learning.md` | Parameter learning and explicit method-learning hypotheses |
| MET-002 | `research/MET-002-Method-Transfer-Units-and-Slicing.md` | MTU representation and method slicing |
| MET-003 | `research/MET-003-Method-Transfer-Residual.md` | Applicability, transformation, and validation residuals |
| MET-004 | `research/MET-004-Structural-Method-Localization.md` | Typed relations, structural matching, and localization |
| MET-005 | `research/MET-005-LLM-and-Implicit-Method-Intelligence.md` | LLM latent method capabilities and extraction boundaries |
| MET-006 | `research/MET-006-Three-Levels-of-Method-Learning.md` | Compositional, exploratory, and autonomous levels |
| MET-007 | `research/MET-007-Directional-Method-Transfer.md` | Directional transfer, method attractors, and residuals |
| MET-008 | `research/MET-008-Method-Learning-Loop-and-Relay.md` | Learning loop, evidence, persistence, and relay |

### Added — Proposed specifications (6)

| ID | File | Focus |
|---|---|---|
| SPEC-001 | `specifications/SPEC-001-Method-Transfer-Unit-IR.md` | MTU intermediate representation and contracts |
| SPEC-002 | `specifications/SPEC-002-Method-Transfer-Residual.md` | MTR taxonomy and evidence semantics |
| SPEC-003 | `specifications/SPEC-003-Method-Relation-and-Localization.md` | Method relation graph and localization obligations |
| SPEC-004 | `specifications/SPEC-004-Directional-Method-Transfer.md` | Directional evidence and search interfaces |
| SPEC-005 | `specifications/SPEC-005-Method-Learning-Loop.md` | Loop stages, learning ledger, and promotion controls |
| SPEC-006 | `specifications/SPEC-006-Validation-and-Conformance.md` | Independent validation and proposed conformance profiles |

**Specification caveat:** Normative words such as MUST and SHOULD express proposed research contracts. They do not establish implementation compliance or a recognized external standard.

### Added — Case-study research designs (5)

| ID | File | Intended evaluation |
|---|---|---|
| CASE-001 | `cases/CASE-001-AI-Coding-Method-Transfer.md` | Synchronous-to-asynchronous API adaptation, cancellation, idempotency, held-out coding tasks |
| CASE-002 | `cases/CASE-002-Robot-Recovery-and-Action-Closure.md` | Recoverability, safety constraints, action closure, learning-history slicing |
| CASE-003 | `cases/CASE-003-Chess-and-Success-Attractors.md` | Directional strategy evidence and adversarial search |
| CASE-004 | `cases/CASE-004-Beam-Boundary-Condition-Transfer.md` | Governing-equation reuse under changed boundary conditions |
| CASE-005 | `cases/CASE-005-Scheduling-Method-Relay.md` | Constraint-preserving scheduling adaptation and agent relay |

**Case-study caveat:** Case studies define testable designs and independent-oracle requirements; they are not reports of completed MET performance experiments.

### Added — Research extensions (6)

| ID | File | Focus |
|---|---|---|
| EXT-001 | `extensions/EXT-001-LLM-Latent-Method-Intelligence.md` | Complementarity of implicit and explicit method intelligence |
| EXT-002 | `extensions/EXT-002-Adaptive-Method-Segmentation.md` | Evidence-driven adjustment of method boundaries |
| EXT-003 | `extensions/EXT-003-Negative-Knowledge-and-Reactivation.md` | Scoped failure knowledge, No Branch, and reactivation |
| EXT-004 | `extensions/EXT-004-Method-Attractors-and-Strategy.md` | Conditional success attractors and strategy MTUs |
| EXT-005 | `extensions/EXT-005-Collective-Method-Relay.md` | Cross-agent method, residual, evidence, and provenance relay |
| EXT-006 | `extensions/EXT-006-Autonomous-Method-Evolution.md` | Bounded autonomous improvement of method-acquisition processes |

### Added — Ten conceptual figures

| Figure | Filename | Concept |
|---|---|---|
| Fig-001 | `figures/Fig-001-MET-Grand-Architecture.png` | System architecture |
| Fig-002 | `figures/Fig-002-From-Parameter-to-Method-Learning.png` | Complementary learning paradigms |
| Fig-003 | `figures/Fig-003-Method-Transfer-Unit-and-Slicing.png` | MTU and slicing |
| Fig-004 | `figures/Fig-004-Method-Transfer-Residual.png` | Residual taxonomy |
| Fig-005 | `figures/Fig-005-Structural-Method-Localization.png` | Localization interfaces |
| Fig-006 | `figures/Fig-006-Directional-Method-Transfer.png` | Directional search |
| Fig-007 | `figures/Fig-007-Method-Learning-Loop.png` | Observe–localize–bridge–validate–relay |
| Fig-008 | `figures/Fig-008-Negative-Knowledge-and-Reactivation.png` | Failure and reopening |
| Fig-009 | `figures/Fig-009-Collective-Method-Relay.png` | Multi-agent relay |
| Fig-010 | `figures/Fig-010-Three-Levels-of-Method-Learning.png` | Three learning levels |

The diagrams are **conceptual illustrations**, not experimental charts or evidence of convergence. Their final placement and references should be checked against `FIGURE-INDEX.md`.

### Added — Repository navigation and research governance

- `README.md` — research scope, architecture, evidence boundary, and entry point.
- `START-HERE.md` — quick introduction and audience-specific reading paths.
- `CONTENTS.md` — document navigation and crosswalks.
- `GLOSSARY.md` — terminology, abbreviations, and conceptual distinctions.
- `FIGURE-INDEX.md` — figure descriptions, links, and suggested insertion locations.
- `FUTURE-DIRECTIONS.md` — prioritized research directions.
- `OPEN-QUESTIONS.md` — unresolved theoretical and engineering questions.
- `TESTABLE-HYPOTHESES.md` — falsifiable hypotheses and comparison requirements.
- `VALIDATION-ROADMAP.md` — staged experiments and promotion gates.
- `CLAIMS-AND-EVIDENCE.md` — claim/evidence status registry.
- `BASELINES-AND-RELATED-WORK.md` — prior-art comparison and baseline design; citations require final verification.
- `CHANGELOG.md` — manuscript history and release limitations.

### Clarified — Scientific and engineering boundaries

1. **Parameter learning versus method learning:** These are potentially complementary, not mutually exclusive.
2. **Method proposal versus validation:** An extracted or generated MTU is not automatically reliable.
3. **Localization versus applicability:** Structural similarity does not prove safe transfer.
4. **Task success versus transfer success:** Completing one target task does not establish reusable transfer.
5. **Transfer success versus persistent learning:** The strongest claim requires improvement on future, held-out tasks with cost accounting.
6. **Success attractor versus guaranteed convergence:** Attractors guide candidate search conditionally; non-monotonic steps and adversarial responses matter.
7. **Observed failure versus proven impossibility:** No Branch must carry scoped evidence and reactivation conditions.
8. **Method relay versus answer sharing:** Relay includes assumptions, versions, residuals, provenance, and recipient-side validation.
9. **Autonomous generation versus autonomous method-learning improvement:** More proposals do not establish improved learning policy.
10. **Specifications versus conformance evidence:** A written contract is not an executed conformance test.

### Proposed research integration interfaces

The manuscript explores conceptual interfaces to prior Structural Intelligence work, including SIF, UTN, CDE, OCSRE, AQSI, SSICR/Chess-SSIL, and UIERU/Collective Relay. These references indicate possible architectural relationships, **not** demonstrated interoperability or a merged implementation.

### Validation priorities for the next iteration

- **P0:** Establish versioned MTU/MTR schemas, deterministic test fixtures, strong LLM/tool/retrieval baselines, and an independently evaluated AI Coding transfer benchmark.
- **P1:** Test adaptive method segmentation, residual attribution, negative-transfer detection, and reactivation correctness.
- **P2:** Test conditional attractor-guided search and cross-agent relay against matched-budget baselines.
- **P3:** Explore bounded autonomous method evolution only after earlier validation gates pass.

### Release evidence policy

Every future changelog entry reporting performance, correctness, or interoperability **SHOULD** include:

- exact code and data versions;
- task family, split design, and leakage checks;
- evaluator and independent-oracle details;
- baseline and ablation configurations;
- cost and resource accounting;
- uncertainty, negative results, and known failure modes;
- links to reproducible artifacts when publicly available.

If those records are absent, describe the change as **proposed**, **documented**, or **implemented but not validated**, as appropriate—not as demonstrated improvement.

---

## Versioning and release policy

The project uses a SemVer-style label for document-package organization, without implying that an API or software implementation has reached stability.

- **`v0.1.0`:** Initial research manuscript and proposed contracts.
- **`v0.1.x`:** Editorial corrections, link fixes, metadata corrections, and clarifications without material changes to the research claims.
- **`v0.2.0` or later:** Substantive additions to schemas, hypotheses, test protocols, or empirical evidence; each such change should be itemized.

If a correction changes a claim's evidence status, record the original claim, the reason for revision, and the replacement wording. Never silently convert a proposed claim into a validated claim.

## Maintenance checklist

- [ ] Verify all repository paths and relative links.
- [ ] Verify all ten figure names and the image-size requirement.
- [ ] Verify cross-references among `TESTABLE-HYPOTHESES.md`, `VALIDATION-ROADMAP.md`, and `CLAIMS-AND-EVIDENCE.md`.
- [ ] Confirm bibliographic records and current related-work coverage.
- [ ] Confirm authorship, license, citation metadata, release date, and repository URL.
- [ ] Create and review the release notes and ResearchGate materials.
- [ ] Preserve all untested claims and explicit leftovers in release-facing language.
- [ ] Add a dated changelog entry only when an actual revision or release occurs.

---

**Suggested citation until publication:** Sizhe Tan & GPT-Obot, *MET — Method Evolution and Transfer*, research manuscript, version 0.1.0 (release preparation, 2026). Formal DOI and publication details: **not yet assigned or verified**.
