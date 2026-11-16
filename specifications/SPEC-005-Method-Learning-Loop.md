# SPEC-005 — Method Learning Loop

**Project:** MET — Method Evolution and Transfer  
**Release:** v0.1.0 Research Relay Piece  
**Status:** Proposed research specification; not a certified implementation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**License:** Apache-2.0 (proposed repository license)

## Abstract

This specification defines a traceable, evidence-gated **Method Learning Loop (MLL)** for MET. The loop connects observation and question formulation, structural localization, method bridging and generation, independent execution and validation, and consolidation and relay. Its central object is not a transient answer but a versioned method experience: a Method Transfer Unit (MTU), associated Method Transfer Residuals (MTRs), localization hypotheses, validation evidence, and a durable Learning Ledger. The specification distinguishes candidate generation, task success, method transfer, and demonstrable improvement in future learning. It requires explicit treatment of failed attempts, conditional No Branch decisions, reactivation, uncertainty, costs, and provenance. The loop is designed for incremental, low-risk experiments and is compatible with LLM proposals, programmatic tools, CDE search, structural localization, and human or collective relay.

**Keywords:** method learning, method transfer, MTU, MTR, structural localization, validation, learning ledger, residual-first, CDE, relay, conformance.

---

![Fig-007 — Method Learning Loop](../figures/Fig-007-Method-Learning-Loop.png)

*Figure 007. Evidence-gated method learning loop, including validation, persistence, and relay.*

---

## 1. Purpose and Scope

### 1.1 Purpose

Define an implementation-independent contract for an end-to-end learning episode that can:

1. accept a task and observable context;
2. locate relevant existing methods and unresolved transfer gaps;
3. propose an adaptation, composition, or novel candidate;
4. test it under explicit independent acceptance criteria;
5. preserve useful positive *and negative* evidence;
6. make a scoped method version available for later reuse or relay; and
7. measure whether accumulated experience improves performance on previously unseen tasks.

### 1.2 Non-goals

MLL v0.1.0 does **not** claim to train a foundation model, prove consciousness, achieve autonomous recursive self-improvement, guarantee globally optimal search, or certify arbitrary real-world safety. It does not require full UTN, MRG, CDE, AQSI, or OCSRE implementations. Minimal adapters are sufficient when their limitations are explicit.

### 1.3 Normative language

**MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** express proposed conformance obligations. They become binding only within an implementation that elects to claim conformance to this research specification. This document is not an external standard.

## 2. Design Principles

- **Spec-first:** record goals, constraints, success criteria, and evidence requirements before testing.
- **Conformance before runtime:** reject malformed method artifacts and unsafe or unauthorized execution plans before deployment.
- **Residual-first:** preserve differences between source-method conditions and target-task requirements.
- **Independent validation:** a model's own assessment is not sufficient evidence of correctness.
- **Scoped conclusions:** successes and failures are indexed by environment, assumptions, and versions.
- **Explicit leftover:** unresolved residuals and untested assumptions remain visible.
- **Reversible negative knowledge:** failed or pruned branches may be reconsidered when relevant conditions change.
- **Cost-aware learning:** count search, inference, verification, and maintenance costs.
- **Relay-ready provenance:** later agents must be able to inspect the evidence and limits of a transferred method.
- **Low-hanging fruit first:** favor bounded tasks with reliable evaluation over speculative open-ended claims.

## 3. Referenced MET Contracts

| Reference | Responsibility | MLL dependency |
|---|---|---|
| SPEC-001 — MTU IR | Method identity, goal, interface, transformation, invariants, evidence, version | Method artifact and update boundary |
| SPEC-002 — MTR | Applicability, transformation, validation residuals; status; reactivation | Gap ledger and closure conditions |
| SPEC-003 — Method Relation and Localization | UTN mappings, MRG edges, Calling Graph, differential localization | Candidate discovery and provenance |
| SPEC-004 — DMT | Method attractors, directional residual, candidate scoring | Optional directional guidance |
| SPEC-006 — Validation and Conformance | Independent evidence and benchmark design | Future companion specification; provisional requirements here |

An implementation MUST record which versions of these contracts it uses. Cross-spec identifiers SHOULD remain stable and resolvable.

## 4. Core Entities and Identifiers

The loop uses the following entities:

| Entity | Identifier | Meaning |
|---|---|---|
| Task | `task_id` | Immutable description or versioned reference to target problem |
| Episode | `episode_id` | One attempt to learn or transfer a method for a task |
| MTU | `method_id`, `method_version` | Reusable method with entry/exit conditions and evidence |
| MTR | `residual_id` | Specific applicability, transformation, or validation gap |
| Localization hypothesis | `localization_id` | Why an existing method may be relevant |
| Candidate | `candidate_id` | Proposed adaptation, composition, or new method |
| Validation run | `validation_id` | Independent test execution and recorded outcome |
| Ledger event | `event_id` | Append-only audit record |
| Relay package | `relay_id` | Versioned export with provenance and restrictions |

Identifiers MUST NOT be silently reused for distinct objects. Mutable content MUST have explicit versions or immutable content digests.

## 5. Loop Overview

```text
Task / Observation / Question
          |
          v
[1 Observe & Specify]
          |
          v
[2 Localize & Retrieve] <------ MTU Registry / MRG / UTN / History
          |
          v
[3 Bridge & Generate] <------- LLM / Tools / CDE / DMT (optional)
          |
          v
[4 Execute & Validate] ------> Independent evaluator
          |                         |
          |                         v
          |                  Evidence + Residuals
          v
[5 Consolidate & Relay] -----> Registry / Learning Ledger / Relay
          |
          +-------- feedback / reactivation / next task --------+
```

Every stage MUST support a recorded failure or inconclusive exit. No stage may silently convert a proposal into a validated claim.

## 6. Stage 1 — Observe, Question, and Specify

### 6.1 Inputs

- task statement, objective, constraints, and relevant environment;
- available observations and source provenance;
- evaluation oracle or measurable acceptance criteria;
- risk class and allowed tools/actions;
- optional human or AQSI-generated question.

### 6.2 Outputs

A **Task Contract** with `task_id`, objective, context version, constraints, acceptance criteria, evidence plan, resource budget, and unknowns.

### 6.3 Requirements

- **MLL-001:** A task MUST have an identifiable objective and explicit acceptance criteria before validation.
- **MLL-002:** Missing environmental facts MUST be marked unknown, not inferred as established.
- **MLL-003:** Safety-relevant actions MUST have authorization and a bounded execution environment.
- **MLL-004:** The evaluation plan MUST identify whether its oracle is independent of the proposal generator.

## 7. Stage 2 — Localize and Retrieve

The localization engine retrieves candidate MTUs based on task goals, semantic roles, preconditions, invariants, relations, and evidence. It MAY use UTN alignment, MRG traversal, Calling Graph analysis, differential trees, vector retrieval, or simple rule matching.

Each retrieval result MUST preserve:

- the source method and version;
- localization rationale and confidence or uncertainty;
- matched and unmatched conditions;
- known MTRs and contraindications;
- evidence quality and relevant domain shift;
- candidate ranking provenance.

**MLL-005:** Retrieval relevance MUST NOT be reported as verified applicability.  
**MLL-006:** Contradictory or negative evidence MUST remain visible to the next stage.  
**MLL-007:** If no adequate MTU exists, the episode MUST record an explicit `no_suitable_method_found` outcome rather than fabricate a match.

## 8. Stage 3 — Bridge, Compose, and Generate

The bridge engine proposes one or more candidate methods. Supported modes:

1. **Reuse:** apply an existing MTU without change, after applicability checking.
2. **Adapt:** modify parameters, interfaces, constraints, or steps.
3. **Compose:** connect multiple MTUs with compatible interfaces and invariants.
4. **Explore:** create a new candidate from residual analysis, simulation, or search.
5. **Directional:** use a validated success pattern as a search guide, not as proof of success.

A candidate MUST include a source lineage, transformation description, intended residual coverage, predicted outcomes, assumptions, risks, and test plan.

**MLL-008:** Generated candidates MUST be labeled `proposed` until tested.  
**MLL-009:** Bridging MUST identify which residuals it attempts to address and which remain unresolved.  
**MLL-010:** A directional search MAY temporarily increase distance to a target attractor; one-step monotonic improvement MUST NOT be assumed.  
**MLL-011:** An LLM-generated explanation or test is not an independent validation oracle by itself.

## 9. Stage 4 — Execute and Validate

### 9.1 Validation levels

- **V0 — Structural checks:** schema, references, interfaces, constraint declarations.
- **V1 — Local tests:** candidate executes and satisfies selected examples.
- **V2 — Task validation:** predeclared acceptance tests and relevant adversarial cases pass.
- **V3 — Transfer validation:** method succeeds on held-out tasks or shifted conditions.
- **V4 — Learning validation:** persisted experience improves future unseen-task performance against strong baselines under controlled budgets.

Passing V1 does not imply V2; passing V2 does not imply V3; passing V3 does not imply V4.

### 9.2 Evidence record

Every run MUST record test identity, environment and evaluator versions, input and output references, result, resource usage, reproducibility information, and any violations. The evaluator SHOULD be insulated from candidate-generation prompts and hidden benchmark labels.

**MLL-012:** Validation evidence MUST be traceable to a reproducible or independently inspectable run.  
**MLL-013:** Validation failures MUST create or update MTRs without erasing earlier evidence.  
**MLL-014:** Claims MUST specify the validated scope and test level.  
**MLL-015:** Leakage between candidate development and held-out evaluation MUST be identified and controlled.

## 10. Stage 5 — Consolidate, Version, and Relay

After validation, the system decides whether to:

- promote a candidate to a scoped, versioned MTU;
- retain it as a tested but unvalidated hypothesis;
- reject or quarantine it with failure evidence;
- revise existing methods or method relations;
- export a Relay Package for downstream use.

A Relay Package SHOULD contain:

```yaml
relay_id: RELAY-EXAMPLE-001
source_episode: EP-EXAMPLE-001
method_ref:
  id: MTU-EXAMPLE-001
  version: 0.1.0
claim:
  level: V2
  scope: "specified simulator configuration"
evidence_refs:
  - VAL-EXAMPLE-001
residual_refs:
  - MTR-EXAMPLE-001
assumptions:
  - "actuator limits match declared profile"
negative_transfer_warnings:
  - "not evaluated on different robot morphology"
open_leftovers:
  - "cross-morphology transfer remains untested"
provenance:
  producer: "MET research prototype"
  schema_version: "0.1.0-proposed"
```

**MLL-016:** A promoted method MUST retain its source lineage and evidence references.  
**MLL-017:** A Relay Package MUST NOT omit known applicability restrictions or unresolved critical residuals.  
**MLL-018:** Importing a Relay Package MUST NOT automatically upgrade its validation status in the recipient environment.

## 11. Learning Ledger: Append-Only Event Contract

The Learning Ledger is the durable record of *what was attempted, why, under which conditions, and with what evidence*. It MUST support event ordering, immutable event IDs, provenance, and replay of method status changes.

Suggested event types:

| Event | Example payload |
|---|---|
| `task_registered` | task contract reference |
| `method_retrieved` | MTU version and localization rationale |
| `residual_identified` | MTR reference and classification |
| `candidate_proposed` | candidate reference and lineage |
| `validation_started` | evaluator and budget |
| `validation_completed` | result and evidence reference |
| `branch_pruned` | condition, reason, expiry/review trigger |
| `branch_reactivated` | changed conditions and justification |
| `method_promoted` | version, scope, validation level |
| `method_deprecated` | reason and replacement if any |
| `relay_exported` / `relay_imported` | package digest and recipient context |

Example:

```json
{
  "event_id": "EVT-00042",
  "episode_id": "EP-00007",
  "event_type": "validation_completed",
  "timestamp": "2026-11-15T20:00:00Z",
  "object_ref": "CAND-00003",
  "evidence_ref": "VAL-00009",
  "result": "failed",
  "scope": "simulator-v2 / morphology-A",
  "actor": "independent-evaluator",
  "previous_event_ref": "EVT-00041"
}
```

The timestamp and identifiers above are illustrative only. **MLL-019:** Ledger corrections MUST be new events rather than destructive overwrites. **MLL-020:** Private or sensitive data MUST be minimized or access-controlled before relay.

## 12. State Machines and Gating

### 12.1 Episode states

`registered -> specified -> localized -> candidate_ready -> testing -> evaluated -> consolidated -> closed`

Alternative states include `blocked`, `inconclusive`, `aborted`, and `reopened`. An implementation MUST record why a transition was blocked or reversed.

### 12.2 Candidate states

`proposed -> structurally_checked -> tested -> validated_in_scope -> promoted`

Candidates MAY instead become `refuted`, `quarantined`, or `superseded`. Validation level is an evidence attribute, not merely a lifecycle label.

### 12.3 Promotion gate

Promotion requires a valid MTU structure, explicit applicability scope, passing predefined acceptance criteria, linked evidence, and a recorded residual inventory. Promotion does **not** imply transferability outside the tested scope.

## 13. Negative Knowledge, No Branch, and Reactivation

The ledger distinguishes:

- **observed failure:** an attempted action failed in a documented context;
- **proven infeasibility:** a branch is impossible under explicit assumptions and sound reasoning;
- **search pruning:** a branch is skipped under a particular budget or heuristic;
- **unknown:** no adequate evidence yet exists.

These MUST NOT be collapsed into a permanent universal No Branch label.

Each negative record SHOULD include a reactivation predicate, such as changed actuator capability, new evidence, relaxed constraints, or improved recovery policy. A recovered robot state may be a useful intermediate state rather than a terminal failure.

**MLL-021:** A reactivated branch MUST preserve its earlier failure history.  
**MLL-022:** A pruning decision MUST record its budget or heuristic assumptions.

## 14. Residual Closure and Explicit Leftover

An MTR may be closed only when its claimed scope and supporting evidence are identified. A candidate may solve a task while leaving method-level residuals unresolved; such residuals MUST remain open. The system SHOULD emit an **Explicit Leftover Report** at the end of each episode:

```text
Episode: EP-00007
Validated: local recovery in simulator-v2 / morphology-A
Unresolved applicability: different limb lengths
Unresolved transformation: policy retuning across actuator profiles
Unresolved validation: physical hardware trials
Negative knowledge: side-roll attempt failed under torque limit X
Next recommended test: held-out morphology-B
```

## 15. Method Learning Versus Method Library Growth

The system MUST distinguish four claims:

1. **Artifact production:** a new MTU or relation was recorded.
2. **Task success:** a candidate passed a specified task test.
3. **Transfer success:** an MTU helped on a previously unseen target task.
4. **Learning improvement:** accumulated experience improved subsequent performance against a strong, controlled baseline.

The fourth claim requires held-out evaluation and a controlled comparison. Library size, number of episodes, or number of generated methods are insufficient proxies.

## 16. Evaluation Design and Baselines

Suggested comparison arms:

- **B0:** LLM-only, without persistent MET artifacts.
- **B1:** LLM with retrieval of unstructured past examples.
- **B2:** LLM with tools, tests, and conventional memory.
- **B3:** LLM with MTU registry and basic retrieval.
- **B4:** B3 plus MTR-aware localization and validated consolidation.
- **B5:** B4 plus optional DMT/CDE mechanisms.

Keep base model, task distribution, test oracle, resource budget, and allowed tools as comparable as possible. Report uncertainty across multiple seeds and tasks.

Metrics SHOULD include held-out task success, transfer success, number of test calls, compute/time cost, sample efficiency, negative-transfer rate, reproducibility, retention, and evidence quality. If the proposed method is more expensive, report the tradeoff rather than hiding it.

## 17. Incremental Deployment Profiles

### Profile P0 — Minimal verified reuse

Task contracts + MTU registry + simple retrieval + independent tests + append-only ledger. No autonomous question generation required.

### Profile P1 — Residual-aware adaptation

Adds MTR classification, scoped closure, versioned adaptation, and failure reactivation.

### Profile P2 — Directional exploration

Adds method attractors, DMT scoring, bounded CDE search, and non-monotonic multi-step evaluation.

### Profile P3 — Autonomous method evolution (research only)

Adds autonomous question selection, self-modification proposals, and meta-level evaluation of the learning process. Must maintain independent governance and validation gates.

Profiles are additive aspirations, not evidence of achieved capability.

## 18. End-to-End Example A — AI Coding Interface Adaptation

**Task:** Convert a synchronous operation into an asynchronous, cancellable interface while preventing duplicate submissions.

1. **Specify:** cancellation semantics, error behavior, concurrency rules, tests, and performance budget.
2. **Localize:** retrieve MTUs for async conversion, cancellation propagation, idempotency, and interface compatibility.
3. **Residualize:** identify gaps in cancellation safety, duplicated calls, and test coverage.
4. **Generate:** LLM proposes code changes and a composed method; system records provenance.
5. **Validate:** run independent unit, integration, concurrency, and fault-injection tests.
6. **Consolidate:** promote only the tested scope; record unresolved platform-specific cases.
7. **Relay:** export the MTU, tests, failures, and warnings for the next project.

**Learning test:** compare future unseen API adaptation tasks with and without the persisted MTU under equivalent budgets.

## 19. End-to-End Example B — Robot Recovery

A robot in simulation attempts to recover from a fall. Execution slices capture physical action phases; state–constraint slices capture support/contact and stability changes; learning slices capture successive policy revisions. Parameterized controllers may execute each MTU. Failed attempts are conditioned on morphology, simulator version, and control limits. A fall is not necessarily a terminal No Branch if recovery remains feasible. Transfer to a new morphology requires fresh applicability and validation evidence.

## 20. End-to-End Example C — Chess and Directional Transfer

An unseen position is mapped to strategic features and candidate success patterns, such as improved king safety or piece coordination. The system retrieves directionally relevant MTUs, generates moves, evaluates adversarial replies, and records when a promising pattern was misleading. The system MUST NOT assume a single move toward a pattern is globally optimal. Evaluation compares against strong heuristic search under matched node or time budgets.

## 21. Interfaces and Minimal API Sketch

The following interfaces are illustrative, not normative wire protocols:

```text
register_task(task_contract) -> task_id
localize(task_id, registry_snapshot) -> localization_set
identify_residuals(task_id, localization_set) -> residual_set
propose_candidates(task_id, localization_set, residual_set) -> candidate_set
validate(candidate_id, evaluation_contract) -> validation_record
consolidate(episode_id, evidence_set) -> promotion_decision
export_relay(method_id, version, target_context) -> relay_package
import_relay(relay_package, recipient_context) -> provisional_method_ref
```

All interfaces SHOULD return explicit error and inconclusive states, rather than silently succeeding.

## 22. Conformance Checklist

An implementation claiming **MLL-P0** conformance MUST demonstrate:

- [ ] Task contract with independent acceptance criteria.
- [ ] Stable episode and artifact identifiers.
- [ ] Traceable candidate source lineage.
- [ ] Distinct proposed, tested, and validated states.
- [ ] Recorded test environment and evaluator version.
- [ ] Append-only ledger with reproducible event ordering.
- [ ] Scoped method promotion with evidence references.
- [ ] Explicit leftover report.
- [ ] Preservation of failures and negative-transfer warnings.
- [ ] A documented comparison against at least one relevant baseline before claiming learning improvement.

Higher profiles additionally require their specified residual, direction, and autonomous-governance capabilities.

## 23. Testable Hypotheses

- **H1:** MTU reuse improves held-out success or reduces effort compared with unstructured example retrieval.
- **H2:** MTR-aware localization reduces inappropriate transfers compared with similarity-only retrieval.
- **H3:** Recording failed transfers reduces repeat failure rates on related tasks.
- **H4:** Conditional reactivation outperforms permanent failure blacklisting under changing conditions.
- **H5:** Scoped evidence gates reduce false method-promotion claims.
- **H6:** Directional attractors improve search efficiency on selected tasks under matched budgets.
- **H7:** Persistent, validated experience improves future unseen-task performance beyond an LLM-plus-tools baseline.
- **H8:** Relay packages containing negative evidence transfer more safely than packages containing only successful examples.

Each hypothesis requires a predefined dataset or simulator, baseline, metric, budget, and falsification criterion.

## 24. Failure Modes and Threats to Validity

1. **Self-confirmation:** same LLM generates the answer and grades it.
2. **Benchmark contamination:** held-out tasks leak into prompts, retrieval, or tuning.
3. **Method-library inflation:** more artifacts without measurable utility.
4. **Spurious localization:** semantic similarity conceals incompatible constraints.
5. **Negative transfer:** a successful source method harms target performance.
6. **Premature residual closure:** a local test is misrepresented as general validity.
7. **Over-segmentation:** excessive MTU boundaries increase overhead.
8. **Under-segmentation:** monolithic methods cannot be adapted or inspected.
9. **Ledger inconsistency:** overwritten failures or ambiguous version history.
10. **Unbounded exploration:** resource exhaustion or unsafe physical trials.
11. **Evaluation mismatch:** benchmark rewards proxy behavior rather than genuine task success.
12. **Selection bias:** only successful episodes are published or relayed.

Mitigations include independent evaluation, versioned artifacts, preregistered criteria, failure retention, budget caps, and explicit domain-shift checks.

## 25. Validation Roadmap

| Phase | Deliverable | Evidence gate |
|---|---|---|
| A0 | MTU registry, task contract, ledger, basic evaluator | Schema and traceability tests |
| A1 | AI Coding small-gap adaptation | Held-out tests vs LLM+tools baseline |
| B1 | MTR-aware retrieval and failure memory | Negative-transfer and retrieval ablations |
| B2 | DMT in a small fully evaluable game | Fixed-budget search comparisons |
| C1 | Robot recovery in simulation | Cross-start-state and cross-morphology tests |
| C2 | Cross-agent Relay packages | Independent recipient revalidation |
| D | Autonomous loop proposals | Meta-level held-out gains, governance and safety gates |

Advancement is evidence-gated. Failure at one phase is useful research output, not a reason to suppress negative findings.

## 26. Open Questions

- What is the smallest MTU representation that preserves transfer-relevant information?
- Which residual types are predictive of transfer failure rather than merely descriptive?
- When is a method change a new version, a new MTU, or a new segmentation?
- How can independent validation remain affordable as tasks become open-ended?
- How should a system trade off exploitation of successful methods against exploration of uncertain directions?
- What evidence is sufficient to reactivate a previously pruned branch?
- How should cross-agent trust and provenance be represented without central authority?
- How can persistent method learning be separated empirically from larger context windows or stronger retrieval?
- What is a robust measure of *learning to learn* that does not reward benchmark memorization?

## 27. Relationship to the MET Research Series

- **MET-001:** motivates method learning beyond parameter-only descriptions.
- **MET-002:** supplies MTU representation and execution/state/learning slicing.
- **MET-003:** defines residual-driven adaptation and negative knowledge.
- **MET-004:** supplies structural localization mechanisms.
- **MET-005:** defines LLM as implicit method prior and candidate generator, not sole oracle.
- **MET-006:** distinguishes compositional, exploratory, and autonomous levels.
- **MET-007:** supplies directional method transfer and strategy learning.
- **MET-008:** frames the overall learning and relay architecture.

This specification operationalizes the loop described in MET-008 while delegating deeper artifact contracts to SPEC-001 through SPEC-004 and future SPEC-006.

## 28. Relation to Existing Research

MET's proposed loop intersects established work on hierarchical reinforcement learning and options, case-based reasoning, program synthesis, retrieval-augmented systems, agent memory, automated testing, and continual/meta-learning. The novelty of any specific MET mechanism is **not established by this document**. A proper empirical comparison must isolate the incremental value of MTU structure, MTR-aware localization, evidence gates, and relay provenance against strong existing approaches.

Selected orientation references (bibliographic details should be checked before formal publication):

- Sutton, Precup, and Singh (1999), *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*.
- Aamodt and Plaza (1994), *Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches*.
- Ellis et al. (2021), *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning*.
- Wang et al. (2023), *Voyager: An Open-Ended Embodied Agent with Large Language Models*.
- Schaul et al. (2015), *Universal Value Function Approximators*.

## 29. Relay Handoff Summary

**Proposed contribution:** an auditable, versioned, evidence-gated loop for extracting, adapting, validating, retaining, and transferring methods.  
**Current status:** research specification; no claim of completed implementation or measured advantage.  
**First implementation target:** AI Coding small-gap transfer with MTU Registry, independent tests, and Learning Ledger.  
**Primary falsification target:** failure to improve held-out performance or efficiency relative to strong LLM-plus-tools and retrieval baselines.  
**Explicit leftover:** executable schemas, reference implementation, benchmark datasets, independent replication, and cross-domain validation remain open.

---

*MET v0.1.0 — Research Relay Piece. Proposed for critical evaluation, implementation, falsification, and collective extension.*
