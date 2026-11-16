# SPEC-002 — Method Transfer Residual (MTR)

**Project:** MET — Method Evolution and Transfer  
**Release:** v0.1.0 Research Relay Piece  
**Status:** Proposed specification; not an implemented or certified standard  
**Specification ID:** MET-SPEC-002  
**Dependencies:** MET-003; SPEC-001 (MTU-IR); planned SPEC-003, SPEC-005, SPEC-006  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0 (intended repository license)

## Abstract

A previously successful method does not automatically transfer to a new task. Its assumptions may fail, its transformation may require adaptation, or the evidence needed to establish success may be absent. **Method Transfer Residual (MTR)** is a proposed first-class, evidence-bearing representation of these gaps. This specification defines residual categories, required fields, lifecycle states, conditional negative knowledge, reactivation, linkage to Method Transfer Units (MTUs), and handoff to structural localization, directional search, constrained evolution, and independent validation. It prioritizes reproducible, falsifiable transfer claims over unverified similarity judgments.

**Normative language.** MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY express proposed conformance requirements. No implementation is claimed to conform to this draft.

---

![Fig-004 — Method Transfer Residual](../figures/Fig-004-Method-Transfer-Residual.png)

*Figure 004. The three residual classes governing conditional method transfer and evidence closure.*

---

## 1. Scope and non-goals

### 1.1 In scope

1. Represent a transfer gap between a source MTU and a target task/context.
2. Separate **applicability**, **transformation**, and **validation** residuals.
3. Record observed evidence, assumptions, uncertainty, failed attempts, and unresolved questions.
4. Support residual localization, refinement, closure, reopening, and conditional No Branch knowledge.
5. Preserve provenance and reproducibility for method transfer and Collective Relay.
6. Provide a minimal exchange format and candidate conformance checks.

### 1.2 Out of scope

- A universal metric for semantic or structural similarity.
- A claim that all method gaps are numerically measurable.
- An optimizer, planner, theorem prover, robot controller, or LLM training algorithm.
- An assumption that a residual can always be closed.
- A proof that a larger method library improves future learning.
- A requirement that a method be implemented by neural networks or symbolic programs.

## 2. Core terminology

**Source MTU:** a versioned method record with its own entry conditions, transformation, invariants, and evidence.

**Target context:** the task, environment, constraints, resources, and success criteria in which reuse is proposed.

**Transfer claim:** a falsifiable assertion that a source method can solve, contribute to, or be adapted for a target context.

**MTR:** a structured record of what prevents a transfer claim from being considered supported.

**Residual closure:** a scoped decision that the specified gap has been addressed with adequate evidence; not proof of universal applicability.

**No Branch:** a conditional pruning or infeasibility record, with a stated scope and grounds; it is not synonymous with an observed failure.

**Reactivation:** reopening a previously closed, rejected, or pruned possibility after its assumptions, environment, available capabilities, or evidence change.

**Directional residual:** a gap between a candidate state/method and a desired structural pattern or success region, potentially useful for guiding search; it is not itself evidence of reachability.

## 3. Transfer as a conditional claim

Let a source method be `M_s`, a target context be `C_t`, and a proposed adaptation be `A`. A transfer claim can be written:

`TransferClaim(M_s, C_t, A, SuccessCriterion, Evidence)`.

An MTR records unresolved obligations needed to support this claim. A useful conceptual decomposition is:

`MTR = (R_applicability, R_transformation, R_validation)`.

These are **typed collections of obligations**, not necessarily scalar distances. A single claim MAY contain several residual items in each category. An implementation MUST NOT treat an absent item as a measured zero unless a documented completeness policy warrants that interpretation.

### 3.1 Applicability residual

Questions whether the source method's assumptions, preconditions, invariants, or operating domain hold in the target context. Examples: missing API capability, different robot mass distribution, incompatible beam boundary conditions, or changed game rules.

### 3.2 Transformation residual

Describes what adaptation, composition, reparameterization, reordering, or structural invention is needed to bridge source and target. Examples: adding cancellation and idempotency to an API flow; modifying robot recovery subskills; re-planning a chess motif under new piece placement.

### 3.3 Validation residual

Describes what is not yet established by independent evidence. Examples: missing tests for concurrent requests; untested robot recovery under perturbation; no adversarial search demonstrating that a proposed chess plan is sound.

### 3.4 Category interactions

The categories interact but MUST remain distinguishable. An adaptation can close a transformation gap while creating new validation obligations. A failed validation can expose an overlooked applicability gap. An implementation SHOULD preserve this causal history instead of overwriting earlier classifications.

## 4. Minimal record model

The following table defines the proposed interoperable core.

| Field | Type | Requirement | Meaning |
|---|---|---|---|
| `schema_version` | string | MUST | MTR schema revision |
| `residual_id` | string | MUST | Stable identifier |
| `transfer_claim_id` | string | MUST | Parent transfer claim |
| `source_mtu` | object | MUST | MTU ID and immutable version/reference |
| `target_context` | object | MUST | Target task/context reference and version or digest |
| `category` | enum | MUST | `applicability`, `transformation`, `validation` |
| `statement` | string | MUST | Precise unresolved gap or obligation |
| `status` | enum | MUST | Lifecycle state (Section 6) |
| `scope` | object | MUST | Assumptions, constraints, and validity bounds |
| `evidence` | array | MUST | May initially be empty; evidence records are typed |
| `provenance` | object | MUST | Originator, timestamp, generation process |
| `uncertainty` | object | SHOULD | Unknowns, confidence basis, or calibrated estimate |
| `localization` | array | SHOULD | Related MTU parts, graph nodes, state transitions |
| `candidate_bridges` | array | SHOULD | Proposed repairs and their status |
| `negative_knowledge` | object | MAY | Conditional No Branch or failed attempt details |
| `reactivation_triggers` | array | SHOULD | Events that warrant reassessment |
| `relations` | array | MAY | Depends-on, refines, contradicts, derived-from links |
| `revision` | integer | MUST | Monotonically increasing record revision |

All identifiers SHOULD be stable and namespaced. External references SHOULD carry content hashes or immutable version identifiers when feasible.

## 5. Evidence and uncertainty contracts

Each evidence item SHOULD contain:

- `evidence_id`, `kind`, `source`, `observed_at`, `artifact_ref`, `context_digest`;
- `procedure` or a reproducible test reference;
- `result` and `interpretation`, kept separate;
- `limitations`, including untested conditions;
- `independence`, identifying whether the evaluator was independent of the proposing model.

Allowed evidence kinds MAY include `observation`, `test`, `simulation`, `formal_check`, `measurement`, `human_review`, `model_judgment`, and `external_report`. These kinds have different evidentiary strengths. **Model judgment alone MUST NOT be represented as independent execution or formal validation.**

Uncertainty SHOULD distinguish `unknown`, `estimated`, and `measured`. Numerical confidence values MUST identify their calibration method or be labeled uncalibrated. A similarity score MUST NOT be silently promoted to a probability of success.

## 6. Residual lifecycle

Proposed states:

`identified → localized → bridge_proposed → testing → {resolved | unresolved | refuted}`

Additional transitions:

- `unresolved → localized` after new evidence or better decomposition;
- `resolved → reopened` if assumptions or tests are invalidated;
- `refuted → reopened` when a materially changed target context or new capability warrants reassessment;
- any active state `→ superseded` when a new record replaces it with traceable lineage.

**Transition rules:**

1. `resolved` MUST identify a scoped closure criterion and supporting evidence.
2. `refuted` MUST identify the specific claim and conditions refuted; it MUST NOT imply impossibility in all contexts.
3. `reopened` MUST preserve prior evidence and record the triggering change.
4. `superseded` MUST link to the replacement residual.
5. Status transitions MUST be append-only in the event history, even if a materialized current-state view is maintained.

A residual may remain `unresolved` indefinitely. That is an acceptable outcome and SHOULD be visible in Relay packages.

## 7. Residual localization and graph relations

Localization attempts to identify **where** a gap resides and **which neighboring structures** are relevant. Candidate tools include:

- **UTN:** align names, types, roles, and semantic correspondences; ambiguity MUST be retained when unresolved.
- **Method Relation Graph (MRG):** record method-level `calls`, `depends_on`, `refines`, `substitutes`, `generalizes`, `contradicts`, and `transfers_to` edges with conditions and evidence.
- **Calling Graph:** locate operational dependencies and downstream effects, especially in code or workflow methods.
- **Differential Trees:** compare source/target state, constraint, and method decompositions at variable granularity.
- **Scoring/weak evidence:** prioritize hypotheses; scores are candidate-ranking signals, not proof of applicability.

A localization output SHOULD include candidate locations, confidence basis, competing explanations, and tests that could discriminate between them. Unaligned semantic mappings MUST remain explicit.

## 8. Bridging and CDE integration

A **bridge proposal** SHOULD specify:

1. Preconditions and target obligations it addresses.
2. A proposed delta to method structure, state, parameters, or constraints.
3. Preserved and changed invariants.
4. Expected residual reduction, including possible new residuals.
5. Required independent tests and rollback/recovery plan.
6. Search provenance and branch history.

CDE MAY provide state-container transitions, constrained candidate generation, branch pruning, search/DP/branch-and-bound integration, and delta memory. A bridge MUST NOT be considered successful solely because a CDE search generated it. A path-specific delta MUST NOT be assumed reusable in a different path without rechecking its conditions.

For cyclic or self-modifying search, implementations SHOULD declare termination, resource bounds, or explicit timeout/unknown outcomes rather than assuming convergence.

## 9. No Branch and negative knowledge

A negative-knowledge record SHOULD distinguish:

| Class | Interpretation | Required caution |
|---|---|---|
| `observed_failure` | An attempted action failed in a documented context | Not universal infeasibility |
| `constraint_violation` | A specified invariant or limit was violated | Scope to the constraint model |
| `proven_infeasible` | A proof/check establishes infeasibility under assumptions | Include proof/checker and assumptions |
| `budget_pruned` | Exploration stopped due to resource limits | Not evidence of impossibility |
| `dominated_candidate` | A candidate was inferior under a declared metric | Revisit if metrics change |
| `unknown` | Insufficient evidence | Do not prune as failure |

**Robot example:** falling is not automatically No Branch; if recovery is feasible, falling may be an intermediate state. A No Branch claim must refer to a particular goal, recovery capability, safety envelope, and evidence.

Negative knowledge SHOULD record a reactivation trigger, such as new actuator capability, changed constraint, revised goal, improved planner, or newly discovered MTU.

## 10. Directional residual and method attractors

For exploratory tasks, an MTR MAY reference a **method attractor**: a verified or hypothesized region of desirable structural properties, not necessarily a single target state. A directional record SHOULD contain:

- `attractor_ref` and its evidence status;
- the relevant structural features and comparison function;
- estimated reachability and risk;
- alternative directions and reasons for rejection;
- a lookahead horizon and resource budget.

**Non-monotonicity rule:** the system MUST NOT assume that every valid step reduces distance to an attractor. Chess sacrifices and robot recovery maneuvers can temporarily increase local residual while improving long-horizon feasibility. In adversarial domains, opponent responses MUST be modeled or explicitly identified as an untested limitation.

## 11. Cross-scale and learning-history residuals

MTRs MAY apply at several scales:

- task method;
- subgoal/strategy;
- skill or execution slice;
- state–constraint transition;
- parameterized controller;
- learning-history revision.

A method-segmentation change (split, merge, re-boundary) MUST preserve references to the previous units and record why the new segmentation was proposed. Improved segmentation is a **hypothesis** until tested for transfer success, cost, stability, or other declared metrics.

## 12. Relay and provenance

A transferable MTR package SHOULD include:

1. Source MTU version and target-context description.
2. Gap statement and typed residual items.
3. Localization hypotheses and rejected alternatives.
4. Bridge attempts, including failures and No Branch scopes.
5. Test artifacts, validation results, and remaining obligations.
6. Assumptions, limitations, licensing, and provenance.
7. Reactivation triggers and next-step questions.

Relay receivers MUST re-evaluate applicability when their target environment, embodiment, model, toolchain, or success criterion differs. A residual marked `resolved` in one environment MUST NOT be treated as globally resolved.

## 13. Security and misuse considerations

Method transfer can propagate unsafe procedures, false confidence, sensitive data, or environment-specific assumptions. Implementations SHOULD:

- enforce permission and safety boundaries before executing candidate bridges;
- treat retrieved MTUs, graph edges, and Relay packages as untrusted inputs;
- avoid embedding secrets or personal data in evidence artifacts;
- distinguish simulation evidence from physical-world validation;
- use sandboxed execution and rollback where applicable;
- record tool/model versions and dependency changes;
- prevent prompt-injection instructions in external method records from becoming authority.

## 14. Minimal YAML example: AI coding transfer

```yaml
schema_version: "0.1.0"
residual_id: "MTR-CODE-001"
transfer_claim_id: "TC-CODE-001"
source_mtu:
  id: "MTU-SYNC-SUBMIT"
  version: "1.0.0"
target_context:
  id: "ASYNC-CANCELLABLE-SUBMISSION"
  version: "1"
  digest: "example-only-not-a-real-hash"
category: "applicability"
statement: "The source method assumes synchronous completion; the target requires cancellation."
status: "identified"
scope:
  assumptions:
    - "Submission API exposes a cancellation signal"
  constraints:
    - "No duplicate side effects"
evidence: []
provenance:
  origin: "illustrative research example"
  created_at: "2026-11-15"
uncertainty:
  kind: "unknown"
  note: "No target execution has yet been performed"
localization:
  - kind: "calling_graph_node"
    ref: "submit_request"
candidate_bridges:
  - id: "BRIDGE-001"
    proposal: "Introduce cancellation-aware async state handling"
    status: "proposed"
reactivation_triggers:
  - "API contract changes"
revision: 1
```

The example is illustrative and deliberately **unvalidated**. The digest is a placeholder, not a cryptographic digest.

## 15. Case patterns

### 15.1 AI coding: synchronous to asynchronous workflow

An existing method may satisfy the functional goal but violate new timing, cancellation, and idempotency requirements. Applicability residuals identify missing assumptions; transformation residuals capture revised control flow; validation residuals specify concurrency, cancellation, and duplicate-submit tests. Success requires executable evidence on unseen task variants, not just code that looks plausible.

### 15.2 Robot recovery: action closure

A source recovery policy may assume a specific joint range, mass distribution, or floor friction. Falling is an observation, not an automatic No Branch. An MTR can isolate failed contact transitions, propose a new support sequence, and request simulation and physical safety validation. Recovery-state reachability is distinct from a forward-invariant safe set.

### 15.3 Chess: success-pattern guidance

A familiar strategic pattern may be structurally attractive but tactically unreachable. Directional residuals record the missing coordination, threats, and opponent responses. The system must permit non-monotonic paths and compare against strong search/heuristic baselines.

### 15.4 Beam boundary conditions

Transferring a solution from a simply supported beam to a cantilever may preserve governing physical principles but change boundary conditions, reaction constraints, and admissible solution forms. The MTR should isolate these differences and demand independent analytical or numerical verification.

### 15.5 Scheduling and collective relay

A route-consolidation method may transfer across school-bus or logistics problems only when vehicle capacity, travel-time constraints, fairness, and passenger burden are re-evaluated. A Relay record must preserve which constraints were tested and which remain unresolved.

## 16. Proposed conformance requirements

A conforming draft implementation would be expected to pass the following candidate checks:

- **MTR-C01:** Every residual has a stable ID, schema version, revision, source MTU, and target context.
- **MTR-C02:** Every residual has exactly one primary category from the three defined categories.
- **MTR-C03:** Residual statements identify a testable or inspectable obligation.
- **MTR-C04:** Missing evidence is represented as missing, not as successful validation.
- **MTR-C05:** Closure includes a scoped criterion and linked evidence.
- **MTR-C06:** A model-generated judgment is not labeled independent validation.
- **MTR-C07:** Refutation identifies the claim and assumptions refuted.
- **MTR-C08:** No Branch distinguishes failure, infeasibility, and budget pruning.
- **MTR-C09:** Reopening retains the previous history and its trigger.
- **MTR-C10:** A superseded record links to its replacement.
- **MTR-C11:** A bridge proposal identifies changed and preserved constraints.
- **MTR-C12:** Localization records provenance and unresolved ambiguity.
- **MTR-C13:** Directional scoring is not treated as proof of reachability.
- **MTR-C14:** A transfer across contexts rechecks applicability.
- **MTR-C15:** Versioned MTU references are immutable or content-addressed.
- **MTR-C16:** Learning-history edits preserve prior segmentation lineage.
- **MTR-C17:** Evidence records distinguish observed result from interpretation.
- **MTR-C18:** Unresolved residuals remain visible in exported Relay packages.
- **MTR-C19:** Repeated failed attempts are deduplicated without losing independent evidence.
- **MTR-C20:** Unknown and timeout outcomes are not coerced to failure or success.

These are proposed requirements, not reports of tests already run.

## 17. Testable hypotheses

**H1 — Residual decomposition:** typed MTRs improve failure diagnosis or transfer debugging relative to unstructured natural-language notes under matched budgets.

**H2 — Localization:** MTRs linked to MRG/Calling Graph/differential structures reduce time to identify the correct adaptation point.

**H3 — Validation discipline:** separating validation residuals reduces false-positive transfer acceptance.

**H4 — Negative knowledge:** scoped failure records improve sample efficiency without excessive false pruning.

**H5 — Reactivation:** conditional No Branch reopening recovers useful options after changed assumptions more effectively than permanent pruning.

**H6 — Directional residuals:** attractor-guided search improves fixed-budget performance on unseen instances relative to strong heuristic and search baselines.

**H7 — Cross-agent relay:** provenance-rich MTR packages reduce transfer failures when methods move between environments or agents.

**H8 — Persistence:** validated MTR histories improve future unseen-task performance after accounting for retrieval, maintenance, and validation cost.

A null or negative result should be recorded as a research outcome, not hidden as an implementation failure.

## 18. Validation protocol

### 18.1 Baselines

Compare against (a) LLM-only problem solving, (b) LLM with retrieval, (c) LLM with tools/tests, and (d) an equivalent method registry without typed residuals. For search tasks include strong domain-specific heuristic/search baselines. Equalize or report model, tool, token, compute, and test budgets.

### 18.2 Measurements

- transfer success on held-out tasks;
- false acceptance and negative-transfer rate;
- residual localization accuracy and time;
- number and cost of independent validation calls;
- method reuse/retention across task distributions;
- recovery from conditional No Branch;
- latency, compute, storage, and maintenance overhead;
- evidence completeness and auditability.

### 18.3 Ablations

Remove one feature at a time: residual typing, localization graph, negative-knowledge ledger, reactivation, directional scoring, or evidence gates. A feature should be promoted from optional to required only after measurable benefit or a clear safety/auditability need is demonstrated.

### 18.4 Failure criteria

A candidate is **not validated** if it passes only self-authored LLM assertions, leaks held-out answers, relies on unverifiable similarity judgments, or succeeds solely through increased unreported search/test budgets.

## 19. Implementation guidance: minimal viable MTR

For MET v0.1.0, a minimal implementation can use a JSON/YAML record store, stable MTU IDs, a small typed residual taxonomy, a test-result ledger, and manual or LLM-assisted bridge proposals. UTN, full MRG, CDE, and DMT can initially remain adapters or interfaces. The first objective is **verified incremental method reuse**, not autonomous RSI.

Recommended progression:

1. Record residuals for small-gap AI coding transfers.
2. Add test-linked closure and reopening.
3. Evaluate structural localization against plain retrieval.
4. Introduce scoped No Branch and directional search in small controlled environments.
5. Explore autonomous residual discovery only after a reliable baseline exists.

## 20. Explicit leftovers and open questions

1. What constitutes a sufficiently stable cross-domain residual ontology?
2. How should multiple conflicting residual explanations be ranked and revised?
3. When should a residual be split, merged, or retyped?
4. Can directional distance be calibrated to expected downstream success?
5. How can physical-world validation costs be managed safely?
6. What is the minimum evidence required for `resolved` in different domains?
7. How should residuals be aggregated across multiple agents without hiding minority failure cases?
8. How can method segmentation and residual localization co-evolve without uncontrolled complexity?
9. What privacy-preserving representations permit useful Relay?
10. Under what conditions does maintaining an MTR ledger outperform a strong LLM+tools baseline?

## 21. Relationship to the MET research program

- **MET-001:** motivation and boundaries of method learning.
- **MET-002 / SPEC-001:** method unit identity, slicing, interfaces, and evidence.
- **MET-003:** conceptual treatment of transfer residuals.
- **MET-004 / SPEC-003:** localization and method relation structures.
- **MET-005:** LLM as implicit method prior and proposal engine, not validation oracle.
- **MET-006:** compositional, exploratory, and autonomous learning levels.
- **MET-007 / SPEC-004:** directional transfer and method attractors.
- **MET-008 / SPEC-005:** learning ledger, persistence, and Relay.
- **SPEC-006:** conformance, independent validation, and benchmark contracts.

The architecture is a proposed integration of research ideas; this specification does not assert that the referenced components are already interoperable.

## 22. Related foundations and attribution

MTR should be evaluated against existing approaches in transfer learning, domain adaptation, program repair, hierarchical reinforcement learning/options, case-based reasoning, planning with learned heuristics, constraint solving, causal diagnosis, and experiment tracking. Conceptual overlap is expected; the research contribution to test is whether **typed, evidence-bearing transfer gaps with lifecycle and Relay semantics** yield measurable engineering value.

Useful foundational references for comparison include:

- Sutton, Precup, and Singh (1999), *Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning*.
- Pan and Yang (2010), *A Survey on Transfer Learning*.
- Lake et al. (2017), *Building machines that learn and think like people*.
- Ellis et al. (2021), *DreamCoder: Bootstrapping inductive program synthesis with wake-sleep library learning*.

These references establish relevant neighboring research, not validation of MET's hypotheses.

## 23. Release and change control

**v0.1.0:** Initial proposed MTR contract; typed categories, lifecycle, negative knowledge, reactivation, directional interfaces, evidence and conformance candidates. Future revisions SHOULD include machine-readable JSON Schema, fixture-based tests, cross-document field reconciliation, and empirical results. Breaking field changes MUST increment the schema version and provide a migration note.

---

**Relay principle:** *A method-transfer gap is useful knowledge only when its conditions, evidence, attempted bridges, and unresolved obligations remain inspectable and reusable.*
