# CLAIMS AND EVIDENCE — Method Evolution and Transfer (MET)

**Version:** v0.1.0 (research proposal)  
**Date:** 2026-11-15  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Claim registry and evidence-accountability framework; **not an empirical validation report**  
**License:** Apache-2.0

> **Central rule:** A plausible architecture is not evidence that it improves learning. A conformant implementation is not evidence that its methods transfer. A successful transfer is not yet evidence of persistent method-learning improvement.

## 1. Purpose

This register states what the MET research program proposes, what is already supported at the level of definitions or engineering design, what remains untested, and what evidence would justify stronger language. It provides a shared audit surface for research papers, specifications, cases, extensions, and future releases. It is designed for reviewers who want to challenge claims rather than merely understand the architecture.

MET studies whether selected procedural capabilities can be made explicit as **Method Transfer Units (MTUs)**, adapted through **Method Transfer Residuals (MTRs)**, located in new tasks through structural interfaces, independently validated, retained, and relayed across tasks or agents. It also investigates directional search, negative knowledge, and autonomous improvement of the method-learning process.

**As of v0.1.0, the repository contains proposals, formalization attempts, example problems, conformance designs, and planned experiments. It does not report executed MET benchmark results or establish empirical superiority over strong LLM, retrieval, tool-using, optimization, or reinforcement-learning baselines.**

## 2. Evidence-status vocabulary

| Status | Meaning | Permitted claim language |
|---|---|---|
| `DEFINED` | A term, interface, or design requirement is explicitly described; no runtime claim follows | “MET defines/proposes …” |
| `ANALYTICALLY_GROUNDED` | A narrow statement follows from stated assumptions, established mathematics, or a checkable derivation; not a MET performance result | “Under assumptions A–C …” |
| `ILLUSTRATED` | A worked example demonstrates intended semantics, not measured efficacy | “The example illustrates …” |
| `SPECIFIED_NOT_TESTED` | A conformance or experimental protocol exists but has not been executed | “The protocol would test …” |
| `TESTED_LIMITED` | Recorded, reproducible observations exist but with limited scope, controls, or power | “Observed on …; generalization unknown” |
| `REPLICATED` | Independent or multi-seed evidence under appropriate controls supports the bounded claim | “Supported in tested settings …” |
| `REFUTED_OR_UNSUPPORTED` | Adequate tests fail to support the predicted benefit or contradict the claim | “Not supported under tested conditions …” |
| `RETRACTED` | A prior claim is withdrawn due to error, leakage, invalid evidence, or changed interpretation | “Withdrawn; see record …” |

**Status is claim-specific and evidence-specific.** A definition can be `DEFINED` while an associated effectiveness hypothesis remains `SPECIFIED_NOT_TESTED`. “Published,” “released,” “reviewed,” “diagrammed,” and “implemented” are not substitutes for experimental evidence.

## 3. Evidence ladder and claim promotion

MET uses the common shorthand below; authoritative gate conditions remain in [`SPEC-006`](specifications/SPEC-006-Validation-and-Conformance.md).

| Level | Evidence target | What it does **not** establish |
|---|---|---|
| V0 | Conceptual statement and falsifiable formulation | Operational feasibility |
| V1 | Structural and schema conformance | Correct task behavior |
| V2 | Independent task-level acceptance | Transfer to unseen tasks |
| V3 | Held-out method transfer under scoped conditions | Persistent future-task improvement |
| V4 | Cost-accounted improvement across subsequent tasks | Autonomous improvement of learning policy |
| V5 | Bounded, auditable improvement of method-learning policy | Open-ended self-improvement, consciousness, or AGI |

An evidence package must identify **the exact claim**, task family, intervention, comparator, held-out partition, independent oracle, budget, outcome, uncertainty, adverse cases, and artifact hashes. Passing a higher-sounding milestone on one example cannot be generalized to an entire class of methods.

## 4. Claim registry conventions

Each claim has a stable `MET-C###` ID, type, status, supporting design references, empirical hypothesis crosswalk, proposed validation, and explicit leftover. The status below reflects **the repository's research state at v0.1.0**, not any externally validated benchmark.

### 4.1 Foundational claims

| ID | Claim (carefully scoped) | Type | v0.1.0 status | Primary test |
|---|---|---|---|---|
| MET-C001 | Explicit MTU contracts can represent selected reusable procedures and their obligations | Representational proposal | `DEFINED` | C1 schema + expert contract review |
| MET-C002 | MTU-based transfer improves held-out task performance over matched retrieval baselines | Effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H001 |
| MET-C003 | Applicability, Transformation, and Validation residuals provide a useful decomposition of transfer gaps | Taxonomy | `DEFINED` | C2 classification agreement |
| MET-C004 | Explicit MTR handling improves adaptation decisions under matched budgets | Effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H002 |
| MET-C005 | Structural localization using typed relations can identify dependencies missed by semantic-only retrieval | Mechanistic hypothesis | `SPECIFIED_NOT_TESTED` | MET-H003 |
| MET-C006 | Independent validation gates reduce false promotion of unreliable methods | Safety/evidence hypothesis | `SPECIFIED_NOT_TESTED` | MET-H005 |
| MET-C007 | Persisted validated method assets improve acquisition or transfer on future tasks beyond strong memory/tool baselines | Central learning hypothesis | `SPECIFIED_NOT_TESTED` | MET-H004 |
| MET-C008 | Parameter learning and explicit method learning can be complementary rather than mutually exclusive | Architectural position | `DEFINED` | MET-H001/H004 + ablations |

**Important boundary:** C001 is a claim about a proposed *representation*, not about universal representability or learning efficacy. C008 is a compatibility hypothesis and design position; it does not establish that MET improves a modern foundation model.

### 4.2 Segmentation, failure, and reactivation

| ID | Claim | Type | v0.1.0 status | Primary test |
|---|---|---|---|---|
| MET-C009 | Execution, State–Constraint, and Learning-History slices expose distinct method boundaries | Modeling proposal | `DEFINED` | Contract review; slice-consistency fixtures |
| MET-C010 | Adaptive segmentation improves transfer compared with fixed or conventional hierarchical units | Effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H006 |
| MET-C011 | Failure records should preserve context, evidence, and uncertainty rather than imply universal invalidity | Normative semantics | `DEFINED` | C2/C5 negative-knowledge fixtures |
| MET-C012 | Scoped negative knowledge reduces repeated failure without harmful over-pruning | Effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H007 |
| MET-C013 | Conditional reactivation recovers useful search branches when assumptions change | Effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H008 |
| MET-C014 | MTU preconditions and invariants predict transfer failures better than labels alone | Predictive hypothesis | `SPECIFIED_NOT_TESTED` | MET-H009 |

An observed failure is **not** a proof of infeasibility. Search exhaustion, timeout, heuristic pruning, counterexample, formal contradiction, and safety prohibition must be recorded separately. A `No Branch` conclusion is valid only within its stated assumptions and evidence scope. Reactivation is a *new evaluation*, not an erasure of the old failure record.

### 4.3 Directional transfer and strategy

| ID | Claim | Type | v0.1.0 status | Primary test |
|---|---|---|---|---|
| MET-C015 | A successful precedent can provide conditional directional evidence without providing a complete transferable solution | Conceptual mechanism | `ILLUSTRATED` | CASE-003 controlled tasks |
| MET-C016 | Method Attractors improve search efficiency or solution quality over matched heuristics | Effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H010 |
| MET-C017 | Some valid transfers require temporarily moving away from an attractor score | Search hypothesis | `SPECIFIED_NOT_TESTED` | MET-H011 |
| MET-C018 | Strategy MTUs can transfer policies for choosing, composing, or revising methods | Transfer hypothesis | `SPECIFIED_NOT_TESTED` | MET-H012 |
| MET-C019 | Directional scoring can be integrated with bounded CDE search without assuming monotonic progress | Architectural design | `DEFINED` | C4 conformance + search fixtures |

A Method Attractor is **not** a proof of convergence, a guaranteed global optimum, or a license to override tactical, physical, or safety constraints. A non-monotonic path may be legitimate, but it still requires explicit budgets, termination criteria, and independent success checks.

### 4.4 Domain cases and collective relay

| ID | Claim | Type | v0.1.0 status | Primary test |
|---|---|---|---|---|
| MET-C020 | AI Coding offers an economical initial environment for testing small-gap method transfer | Experimental design | `SPECIFIED_NOT_TESTED` | CASE-001; E1 |
| MET-C021 | Robot recovery methods may transfer across changed initial conditions when recoverability is explicitly scoped | Domain hypothesis | `SPECIFIED_NOT_TESTED` | MET-H014 |
| MET-C022 | Shared Euler–Bernoulli physics does not imply identical boundary-condition solution methods | Bounded analytical distinction | `ANALYTICALLY_GROUNDED` | CASE-004 analytical checks |
| MET-C023 | Explicit physical invariants help prevent invalid method transfer across beam constraints | Domain hypothesis | `SPECIFIED_NOT_TESTED` | MET-H013 |
| MET-C024 | Scheduling methods can be relayed across constraint changes when feasibility is revalidated | Domain hypothesis | `SPECIFIED_NOT_TESTED` | MET-H015 |
| MET-C025 | Recipient-side revalidation reduces relay-induced errors | Safety/effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H016 |
| MET-C026 | Collective relay creates cumulative cross-agent learning gains after communication and validation costs | Central collective hypothesis | `SPECIFIED_NOT_TESTED` | MET-H017 |

The physical distinction in C022 concerns the *mathematical problem*: support conditions determine distinct boundary-value problems. It does **not** demonstrate MET's advantage over symbolic solvers, finite-element methods, numerical boundary-value solvers, or domain experts.

### 4.5 Autonomous method evolution

| ID | Claim | Type | v0.1.0 status | Primary test |
|---|---|---|---|---|
| MET-C027 | AQSI-style question selection can improve method discovery under matched exploration budgets | Effectiveness hypothesis | `SPECIFIED_NOT_TESTED` | MET-H018 |
| MET-C028 | A learner can improve its *method-learning policy*, not merely expand its method inventory | High-level hypothesis | `SPECIFIED_NOT_TESTED` | MET-H019 |
| MET-C029 | Autonomous method evolution can remain bounded, auditable, reversible, and independently validated | Governance hypothesis | `SPECIFIED_NOT_TESTED` | MET-H020 |
| MET-C030 | MET's three learning levels form a useful research taxonomy, not an established capability progression | Research taxonomy | `DEFINED` | Construct-validity review |

V5 is **not a prerequisite** for the usefulness of V1–V4. Neither the existence of autonomous candidate generation nor a diagram of an improvement loop is evidence of autonomous method-learning improvement. No claim here asserts consciousness, unrestricted recursive self-improvement, or AGI.

## 5. Hypothesis crosswalk: MET-H001–H020

| Hypothesis | Principal claim IDs | Primary planned environment |
|---|---|---|
| MET-H001 | C001, C002, C008 | AI Coding held-out task families |
| MET-H002 | C003, C004 | MTR-aware versus MTR-free adaptation |
| MET-H003 | C005 | Dependency-sensitive coding tasks |
| MET-H004 | C007 | Longitudinal future-task streams |
| MET-H005 | C006 | Independent method-promotion audit |
| MET-H006 | C009, C010 | Adaptive versus fixed slicing |
| MET-H007 | C011, C012 | Repeated failure contexts |
| MET-H008 | C013 | Changed-condition reactivation |
| MET-H009 | C001, C014 | Contract versus label prediction |
| MET-H010 | C015, C016 | Small games / bounded chess tasks |
| MET-H011 | C017, C019 | Non-monotonic search traps |
| MET-H012 | C018 | Strategy transfer across task families |
| MET-H013 | C022, C023 | Beam boundary-condition changes |
| MET-H014 | C021 | Robot recovery simulation |
| MET-H015 | C024 | School-bus and related scheduling |
| MET-H016 | C025 | Recipient-side relay validation |
| MET-H017 | C026 | Multi-agent method relay |
| MET-H018 | C027 | Autonomous question selection |
| MET-H019 | C028 | Held-out meta-learning stream |
| MET-H020 | C029 | Bounded autonomous-loop audits |

The canonical hypothesis definitions, outcome metrics, and weakening conditions are in [`TESTABLE-HYPOTHESES.md`](TESTABLE-HYPOTHESES.md). This table does not add new results.

## 6. Claim types and the minimum sufficient evidence

### 6.1 Representation claims

A proposed IR may be called **specified** when fields, invariants, version semantics, failure behavior, and examples are documented. It may be called **conformant** only after schema and semantic fixtures pass. To claim *usefulness*, measure whether it improves real transfer decisions relative to equally expressive alternatives, including retrieval and structured-memory baselines.

### 6.2 Mechanistic claims

For MTR, localization, DMT, adaptive segmentation, and negative knowledge, isolate the mechanism with **component ablations**. Show that removing or replacing the component changes outcomes in the predicted direction under comparable compute, token, tool, and human budgets. Qualitative examples alone are insufficient.

### 6.3 Empirical performance claims

Predefine task-family splits, primary endpoints, confidence intervals, minimum practical effect sizes, stopping rules, and comparison budgets. Measure correctness and feasibility before optimizing speed. Report all attempted tasks, failures, regressions, and negative transfer—not only successful demonstrations.

### 6.4 Persistence claims

An improvement on the task that produced an MTU is not persistence. Evaluate later **unseen** tasks, with the method asset frozen before the test and contamination controls applied. Compare against strong long-context, retrieval, tool-using, and memory-equipped systems. Account for extraction, validation, storage, retrieval, repair, and relay overhead.

### 6.5 Autonomous improvement claims

Require evidence that the *policy for acquiring new methods* improves on later, previously unseen discovery problems. Candidate count, self-generated explanations, self-reported confidence, and increased search budget are inadequate endpoints. The independent validator, stop conditions, reversible changes, and audit log must remain outside the learner's uncontrolled authority.

## 7. Baselines and ablations: mandatory fairness conditions

Minimum baseline families, adapted to the task:

1. **B0 — Strong LLM-only** with matched context and inference budget.
2. **B1 — LLM + retrieval/RAG** over the same source corpus.
3. **B2 — LLM + tools/tests** with comparable tool access and compute.
4. **B3 — Structured memory or method registry** without MET-specific residual machinery.
5. **B4 — MTU registry**, then MTR-aware, localization-aware, and DMT-aware MET ablations.
6. **B5 — Domain-specialized baselines**, such as established search, optimization, robotics, symbolic, or numerical solvers where relevant.

Do not interpret an advantage over a deliberately weak comparator as evidence for a broad MET claim. Report token counts, model calls, latency, tool executions, compute, human review, verification expense, and any additional training data. When budgets cannot be perfectly matched, provide both fixed-budget and performance-versus-cost analyses.

## 8. Five case-specific evidence contracts

### CASE-001 — AI Coding Method Transfer

**Claim under test:** C002/C004/C005/C007. **Independent oracle:** hidden functional, concurrency, cancellation, idempotency, regression, and fault-injection tests. **Leakage controls:** separate repositories or task families; freeze reusable MTUs before held-out evaluation. **Failure signal:** comparable or worse correctness/cost than LLM+tools or structured-memory baselines; residuals that do not improve adaptation decisions.

### CASE-002 — Robot Recovery and Action Closure

**Claim under test:** C021. **Independent oracle:** simulation-based state constraints, recovery success, safety violations, recovery time, and energy or action cost. **Critical distinction:** safety-invariant sets versus recoverable sets; a fall does not automatically constitute No Branch. **Failure signal:** unsafe transfer, brittle adaptation, or no benefit beyond hierarchical control/RL baselines.

### CASE-003 — Chess and Success Attractors

**Claim under test:** C015–C019. **Independent oracle:** exact game solving on small games; bounded engine evaluation and adversarial response for chess. **Critical distinction:** structural resemblance to a winning pattern is not proof of a winning continuation. **Failure signal:** attraction bias causes tactical losses or no improvement over matched move ordering, search, and evaluation heuristics.

### CASE-004 — Beam Boundary-Condition Transfer

**Claim under test:** C022/C023. **Independent oracle:** correct boundary conditions, equilibrium, dimensions, analytical solutions, and independent numerical solvers. **Critical distinction:** governing equation reuse does not license reuse of incompatible support constraints. **Failure signal:** violated boundary conditions or no benefit over established symbolic/numerical methods.

### CASE-005 — Scheduling Method Relay

**Claim under test:** C024–C026. **Independent oracle:** feasibility checks for capacities, time windows, service rules, and objective calculation; strong operations-research baselines. **Critical distinction:** a feasible schedule is not a reusable method; sender-side success is not recipient-side validation. **Failure signal:** relayed methods violate changed constraints or add more overhead than the gains justify.

## 9. Claim–evidence record schema (proposed)

The following is an **illustrative JSON record**, not evidence of a completed experiment:

```json
{
  "claim_id": "MET-C002",
  "hypothesis_ids": ["MET-H001"],
  "status": "SPECIFIED_NOT_TESTED",
  "evidence_level": "V0",
  "scope": {
    "domain": "AI Coding",
    "task_family": "sync-to-async-interface-transfer",
    "assumptions": ["matched model and tool access", "held-out target repositories"]
  },
  "experiment": {
    "protocol_id": "PROPOSED-E1",
    "pre_registered": false,
    "executed": false,
    "baseline_ids": ["B0", "B1", "B2", "B3"],
    "primary_endpoint": "held-out accepted tasks per total cost"
  },
  "evidence_artifacts": [],
  "negative_results": [],
  "independent_oracle": "planned-hidden-acceptance-tests",
  "promotion_decision": "NOT_ELIGIBLE",
  "leftovers": ["implement benchmark", "freeze task splits", "execute baseline comparisons"],
  "reviewed_by": [],
  "version": "0.1.0"
}
```

Suggested machine checks: stable ID; legal status and level; nonempty scope; explicit provenance; hash-bound evidence files for any `TESTED_LIMITED` or `REPLICATED` claim; baseline and budget metadata; adverse-case disclosure; reviewer identity; and no unsupported promotion from V1 to V3/V4/V5.

## 10. Claim promotion and demotion rules

1. **Register before asserting:** give every substantive empirical claim a stable ID and an observable endpoint.
2. **Separate design from observation:** schema completion, figures, example traces, and simulation plans do not count as executed tests.
3. **Require independent oracles:** the proposing model cannot be the sole judge of its own success.
4. **Freeze evaluation boundaries:** define held-out tasks and leakage checks before evaluation.
5. **Require competitive comparators:** match budgets and disclose any differences.
6. **Preserve failures:** include negative transfer, invalid promotions, safety violations, and unhelpful methods.
7. **Promote narrowly:** support applies only to tested tasks, budgets, models, and conditions.
8. **Demote when contradicted:** contamination, reproducibility failure, oracle error, or new negative evidence triggers review and possible retraction.
9. **Retain history:** use append-only audit events rather than overwriting prior conclusions.
10. **Relay with qualifications:** downstream agents receive the evidence scope, not an unqualified success badge.

## 11. Threats to validity

| Threat | Typical failure mode | Mitigation |
|---|---|---|
| Data leakage | Test tasks appear in prompts, training, retrieval, or method extraction | Task-family holdouts; contamination audit |
| Baseline weakness | MET compared only with an unassisted LLM | Strong tool, retrieval, memory, and domain baselines |
| Hidden extra compute | Method extraction/verification cost excluded | Full lifecycle cost ledger |
| Oracle circularity | Generator grades its own output | Independent acceptance tests / solvers |
| Selection bias | Only successful methods are relayed or published | Attempt-level registry and negative-result retention |
| Construct mismatch | “Method learning” measured as immediate task success | Separate V2, V3, V4, V5 endpoints |
| Overgeneralization | Local success advertised as cross-domain law | Explicit scope and replication requirements |
| Misleading negative knowledge | Timeout treated as impossibility | Evidence-type tags and reactivation policy |
| Attractor overfitting | Heuristic similarity displaces feasibility | Independent constraints and adversarial evaluation |
| Multi-agent confounding | Gains from extra agents or tokens | Matched total resource and communication budgets |
| Unsafe autonomy | Learner modifies its own validator or permissions | External controls, sandboxing, rollback, stop gates |

## 12. Evidence release package

For every empirical claim promoted beyond `SPECIFIED_NOT_TESTED`, release, where lawful and feasible:

- `claim-record.json` with versioned claim and hypothesis IDs.
- `protocol.md` with task generation, splits, preregistered endpoints, and exclusion rules.
- `baselines.json` with models, prompts, tools, search budgets, and resource counts.
- `results.csv` or equivalent complete attempt-level outcomes, including failures.
- `oracle/` specifications and executable or independently checkable test artifacts.
- `ledger/` method extraction, revisions, MTRs, validation events, and relay events.
- `analysis.md` with uncertainty, effect sizes, adverse cases, and scope limitations.
- `reproduction.md` with dependencies, seeds, hardware/software versions, and hashes.
- `leftovers.md` describing unsupported claims and unexecuted validations.

Sensitive logs, private code, robot control data, or proprietary assets may require redaction; in such cases report the resulting reproducibility limitation rather than claiming full openness.

## 13. Release language: permitted and prohibited formulations

| Avoid unless supported | Prefer for v0.1.0 |
|---|---|
| “MET learns methods better than LLMs.” | “MET proposes explicit, validated method assets and tests whether they improve transfer beyond strong LLM baselines.” |
| “The Method Learning Loop produces cumulative intelligence.” | “The loop is a proposed mechanism; cumulative benefit is an open empirical hypothesis.” |
| “Method Attractors guarantee discovery.” | “Attractors provide conditional directional guidance; convergence is not guaranteed.” |
| “No Branch proves this method cannot work.” | “This branch was rejected or closed under stated conditions and evidence.” |
| “Collective Relay creates collective intelligence.” | “Collective Relay is designed to test cumulative cross-agent method transfer.” |
| “Autonomous Method Evolution achieves RSI.” | “Autonomous improvement of the method-learning policy is a higher-level hypothesis requiring separate evidence.” |
| “The case studies validate MET.” | “The cases specify experimental settings and validation contracts; execution results are pending.” |

## 14. Interfaces with the rest of the MET repository

**Research:** [`MET-001`](research/MET-001-From-Parameter-to-Method-Learning.md) through [`MET-008`](research/MET-008-Method-Learning-Loop-and-Relay.md) develop the proposed concepts.  
**Specifications:** [`SPEC-001`](specifications/SPEC-001-Method-Transfer-Unit-IR.md) through [`SPEC-006`](specifications/SPEC-006-Validation-and-Conformance.md) define proposed contracts and conformance.  
**Cases:** [`CASE-001`](cases/CASE-001-AI-Coding-Method-Transfer.md) through [`CASE-005`](cases/CASE-005-Scheduling-Method-Relay.md) provide task-specific research designs.  
**Extensions:** [`EXT-001`](extensions/EXT-001-LLM-Latent-Method-Intelligence.md) through [`EXT-006`](extensions/EXT-006-Autonomous-Method-Evolution.md) explore hypotheses beyond the minimum MET core.  
**Evaluation planning:** [`OPEN-QUESTIONS.md`](OPEN-QUESTIONS.md), [`TESTABLE-HYPOTHESES.md`](TESTABLE-HYPOTHESES.md), [`VALIDATION-ROADMAP.md`](VALIDATION-ROADMAP.md), and [`FUTURE-DIRECTIONS.md`](FUTURE-DIRECTIONS.md).

Conceptual interfaces with SIF, UTN, CDE, OCSRE, AQSI, SSICR, and UIERU are **research relationships**, not assertions that these systems have been jointly implemented or validated.

## 15. Explicit leftovers at v0.1.0

1. No executed benchmark establishing an MTU advantage over matched retrieval or structured memory.
2. No calibrated measurement of MTR classification accuracy or utility.
3. No empirical demonstration that structural localization improves dependency-sensitive transfer.
4. No longitudinal, held-out, cost-accounted proof of persistent method-learning delta.
5. No validated automatic segmentation policy with proven transfer advantage.
6. No measured negative-knowledge or reactivation benefit under controlled conditions.
7. No demonstrated Method Attractor advantage over strong search heuristics.
8. No independent proof that cross-agent Relay yields cumulative gains after overhead.
9. No validated autonomous improvement of a method-learning policy.
10. No established universal theory of methods, learning, intelligence, consciousness, or convergence.
11. No assurance that the proposed JSON and conformance fixtures have production-grade implementations.
12. No evidence that the five cases jointly establish cross-domain generality.

These leftovers are not defects to conceal. They define the boundary between the present research proposal and future experimental findings.

## 16. Suggested first evidence milestone

**E1: AI Coding small-gap transfer.** Freeze a set of source tasks and held-out target repositories; define independent tests for correctness, cancellation, concurrency, and idempotency; compare B0–B4 under matched budgets; register all attempts; report cost-adjusted transfer success, negative transfer, and uncertainty. A successful E1 could support **a narrow version** of C002 and potentially C004/C005. It would **not**, by itself, establish C007 persistent learning, C026 collective learning, or C028 autonomous learning-policy improvement.

A subsequent E2 should freeze learned method assets and evaluate later unseen tasks, comparing against strong retrieval, long-context, tool-using, and structured-memory systems. Only this type of longitudinal evaluation can begin to address the central persistent-learning claim.

## 17. Review and update policy

- Assign each new observation an immutable evidence ID, timestamp, version, provenance, and scope.
- Record changes to claims as append-only events: `PROPOSED`, `TESTED`, `PROMOTED`, `WEAKENED`, `RETRACTED`, or `SUPERSEDED`.
- Do not silently revise an earlier prediction after seeing the outcome; preserve the original protocol.
- Keep hypothesis and claim IDs stable across minor versions; add crosswalks for splits or mergers.
- Report failed replication and methodological criticism in the same registry as supporting results.
- Invite independent reviewers to challenge the oracle, budget accounting, task isolation, and claim scope.

## 18. Closing statement

MET's v0.1.0 contribution is a **structured research program** for making selected methods explicit, transferable, verifiable, and potentially cumulative. Its central performance and learning claims remain **open to falsification**. The purpose of this document is to make that distinction durable: preserve promising ideas, prevent evidence inflation, and provide future researchers and Relay participants with a precise route from hypothesis to trustworthy observation.

---

**Citation guidance:** Sizhe Tan & GPT-Obot, *Method Evolution and Transfer (MET): Claims and Evidence*, v0.1.0, 2026. Cite the released repository DOI when one is actually assigned; do not invent a DOI.
