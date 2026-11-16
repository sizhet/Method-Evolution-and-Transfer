# SPEC-003 — Method Relation and Structural Localization

**Project:** MET — Method Evolution and Transfer  
**Release:** v0.1.0 Research Relay Piece  
**Status:** Proposed specification; neither implemented nor certified  
**Specification ID:** MET-SPEC-003  
**Dependencies:** MET-002, MET-003, MET-004, MET-007, MET-008; SPEC-001 (MTU-IR); SPEC-002 (MTR); planned SPEC-004, SPEC-005, SPEC-006  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0 (intended repository license)

## Abstract

A method repository becomes useful for transfer only when its methods can be **located under the conditions of a new task**, their structural and semantic relations can be examined, and the limits of candidate reuse can be made explicit. This document proposes the **Method Relation Graph (MRG)** and **Structural Method Localization (SML)** as complementary MET contracts. MRG records typed, contextual, evidence-bearing relations among versioned Method Transfer Units (MTUs), tasks, method fragments, and residuals. SML defines a reproducible pipeline for task decomposition, semantic-role alignment through Universal Type and Name (UTN)-style mappings, relation traversal, differential localization, candidate ranking, and handoff to independent validation. A Calling Graph is a specialized execution/dependency view; Differential Trees are localized change and constraint views; neither is presumed to be a universal representation. The specification distinguishes **retrieval**, **localization**, **applicability**, **transfer proposal**, and **validated transfer**. It does not claim that a new graph or scoring heuristic, by itself, constitutes method learning.

**Normative language.** **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** denote proposed conformance requirements for future implementations, not compliance with an established external standard.

---

![Fig-005 — Structural Method Localization](../figures/Fig-005-Structural-Method-Localization.png)

*Figure 005. Structural method localization using typed relations, role alignment, and differential evidence.*

---

## 1. Scope and design boundaries

### 1.1 In scope

1. Define typed, directed, conditional, version-aware method relations.
2. Define localization queries, inputs, candidate outputs, and traceability.
3. Specify interfaces for UTN semantic alignment, MRG traversal, Calling Graph projection, Differential Tree localization, and scoring.
4. Link candidate methods to applicability, transformation, and validation residuals under SPEC-002.
5. Support negative evidence, conditional No Branch, reactivation, and method-version evolution.
6. Permit success-attractor and directional-search hints without treating them as verified paths.
7. Establish candidate conformance rules, reproducible fixtures, failure modes, and evaluation baselines.

### 1.2 Out of scope

- A universal semantic ontology or guaranteed canonical naming system.
- An assertion that all methods can be represented faithfully as graphs or trees.
- A complete algorithm for optimal retrieval, planning, or transfer.
- An inference that semantic similarity establishes causal equivalence.
- A claim that a graph edge is valid merely because an LLM suggested it.
- An implementation of the existing SI repositories or an assertion that their interfaces are already interoperable.
- Replacement of task-specific verification, simulation, formal checks, or physical experiments.

### 1.3 Governing principles

**Spec-First; Conformance-Before-Runtime; Explicit Leftover; Evidence Before Promotion; Scope Before Generalization; Negative Knowledge Without Permanent Suppression.**

## 2. Vocabulary and distinct claims

**MTU:** a versioned, condition-bearing Method Transfer Unit defined by SPEC-001.

**MTR:** a Method Transfer Residual defined by SPEC-002, including applicability, transformation, and validation gaps.

**MRG:** a typed, evidence-bearing directed multigraph whose nodes and edges may carry explicit contexts and versions.

**SML:** a task-relative process that identifies candidate methods, relevant substructures, and unresolved obligations.

**UTN alignment:** a contextual mapping between names, types, semantic roles, units, constraints, or interfaces; it may be uncertain or one-to-many.

**Calling Graph:** a directed view of executable calls, dispatch, control/data dependencies, or invocations. It is not the whole MRG.

**Differential Tree:** a hierarchical view of differences between source and target state, constraints, interfaces, behavior, or evidence. Multiple decompositions may coexist.

**Localization hypothesis:** a proposed association between a task gap and a method, submethod, relation, or change site.

**Transfer proposal:** an explicit adaptation and test plan, not an established success.

**Validated transfer:** a transfer claim supported by evidence meeting a specified validation protocol and scope.

**Success attractor:** a candidate favorable state/method region, with conditions and evidence; the name does not assert a mathematical dynamical attractor.

**Directional residual:** a task-dependent difference relative to an attractor or strategic target; reduction need not be monotonic.

The following implications **MUST NOT** be assumed:

`retrieved ⇒ applicable`; `aligned ⇒ equivalent`; `related ⇒ substitutable`; `ranked_first ⇒ correct`; `transfer_proposed ⇒ validated`; `observed_success ⇒ generalizable`.

## 3. Conceptual architecture

```text
Task + context + constraints + success criterion
                  |
                  v
          Task/role decomposition
                  |
                  v
           UTN-style alignment <--- provenance and ambiguity
                  |
                  v
        MRG candidate retrieval/traversal
           /           |           \
 Calling Graph   Differential Trees   Success-attractor hints
           \           |           /
                  v
        Residual localization (MTR)
                  |
                  v
      Candidate ranking + uncertainty
                  |
                  v
      Adaptation/bridge proposal (CDE/LLM/etc.)
                  |
                  v
      Independent execution and validation
                  |
                  v
   Ledger + MRG/MTU/MTR update + Relay package
```

The diagram describes a **logical dataflow**, not a required runtime architecture. A minimal implementation MAY omit optional projections while preserving provenance, residuals, and validation handoff.

## 4. MRG data model

### 4.1 Graph semantics

Let `G = (V, E, C, P)` denote a directed multigraph, with nodes `V`, edges `E`, contextual qualifications `C`, and provenance `P`. Parallel edges are allowed: the same pair of MTUs may have different relations under different environments or versions.

Nodes SHOULD be one of:

- `method`: versioned MTU reference;
- `method_fragment`: bounded submethod/slice with parent and boundary information;
- `task`: target problem/context reference;
- `state_pattern`: a typed state or constraint pattern;
- `attractor`: a conditional success pattern;
- `residual`: reference to a SPEC-002 MTR;
- `evidence`: an immutable or content-addressed evidence reference.

An implementation MAY extend node kinds, but MUST preserve the distinction between a **method** and an **observation about a method**.

### 4.2 Relation vocabulary

The initial relation set is:

| Relation | Intended meaning | Important limitation |
|---|---|---|
| `calls` | Source method invokes target method | Not proof that call is reachable in all contexts |
| `depends_on` | Source requires a capability, artifact, or condition | Dependency may be conditional |
| `composes_with` | Two methods may participate in a composition | Does not assert compositional correctness |
| `refines` | Target is a more constrained/detailed form of source | Must state the refinement relation and scope |
| `abstracts` | Target summarizes a family of concrete methods | Information loss must be acknowledged |
| `specializes` | Target method restricts applicability of source | Not necessarily a performance improvement |
| `generalizes` | Target claims broader applicability than source | Requires independent evidence for broader scope |
| `substitutes_for` | Target may replace source under conditions | Requires interface, invariants, and outcome obligations |
| `transfers_to` | Source has a proposed or tested target adaptation | Must carry transfer status and MTR linkage |
| `analogous_to` | Methods share an identified structural role | Analogy is not equivalence |
| `contradicts` | Claims/conditions are in conflict under a stated interpretation | May reflect inconsistent evidence rather than logical contradiction |
| `invalid_under` | A method/relation fails in specified conditions | Never globally invalidates absent a global proof |
| `recovers_from` | Method enables recovery from a stated state/condition | Recovery evidence is scope-bound |
| `targets_attractor` | Method or strategy pursues a success pattern | Does not imply reachability |
| `derived_from` | Method was extracted or adapted from a source | Provenance, not validation |

Relations MUST be directed and MUST declare a `relation_type`. For symmetric relations, either two directed edges or an explicit `symmetric=true` semantics MAY be used, with consistent query behavior.

### 4.3 Required edge fields

Every persisted MRG edge MUST include:

- `edge_id` and `schema_version`;
- `source_ref` and `target_ref` with stable identifiers and versions or immutable revisions;
- `relation_type`;
- `context_scope` (task/environment/constraints and assumptions, including explicit `unknown` values);
- `assertion_status`: `proposed`, `observed`, `tested`, `validated`, `refuted`, or `superseded`;
- `evidence_refs` (possibly empty only for proposed assertions);
- `provenance`: who/what asserted the relation, when, and by which process;
- `uncertainties` and `open_obligations` (possibly empty, never silently omitted).

For `transfers_to`, `substitutes_for`, `generalizes`, and `invalid_under`, an edge MUST also contain a transfer/claim reference or a structured justification and MUST expose validation scope. A method reference that changes version MUST NOT silently inherit prior validated status.

### 4.4 Node and edge identity

Stable IDs SHOULD be opaque and independent of display names. A version change SHOULD create a new immutable revision and an explicit lineage relation. Renaming a UTN alias MUST NOT rewrite historic evidence or erase contradictory aliases. Graph stores MAY maintain materialized indexes but MUST distinguish index refresh from evidence revision.

## 5. UTN-style semantic-role alignment

### 5.1 Alignment is a hypothesis

A source task may call a quantity `balance_margin` while a target uses `stability_reserve`. Alignment MAY suggest a common role, but MUST preserve units, coordinate frames, temporal semantics, physical constraints, and evidence. In code, `cancel` may mean cancellation request, immediate termination, or rollback; matching names are insufficient.

### 5.2 Alignment record

A UTN alignment record MUST contain `source_symbol`, `target_symbol`, `source_role`, `target_role`, `context`, `mapping_type`, `status`, `provenance`, and `unresolved_differences`. It SHOULD contain type/unit mappings, assumptions, evidence, and confidence or calibrated uncertainty where meaningful.

Permitted `mapping_type` examples: `exact`, `rename`, `subtype`, `unit_conversion`, `role_analogy`, `partial`, `one_to_many`, `incompatible`, `unknown`.

`exact` MUST NOT be used when the mapping depends on unverified hidden assumptions. `unit_conversion` MUST specify a transform or reference. `role_analogy` MUST NOT automatically authorize substitution.

### 5.3 Ambiguity preservation

When several mappings are plausible, SML MUST preserve alternatives or state an explicit selection criterion. It MUST NOT collapse ambiguity merely to produce one convenient candidate. Human review, LLM suggestions, type systems, symbolic checks, and empirical observations MAY all contribute, with source provenance retained.

## 6. Calling Graph as a specialized projection

A Calling Graph is a view over `calls`, selected `depends_on`, and implementation-specific control/data flow relations. Its purpose is to locate **where** a change or failure propagates across a method composition.

Required calling-graph query capabilities for implementations claiming this profile:

1. Reachability with explicit edge and context filters.
2. Caller/callee neighborhoods with bounded depth.
3. Critical dependencies for an identified transfer obligation.
4. Versioned trace from a target behavior to contributing method fragments.
5. A distinction between static possible calls and observed runtime calls.

For dynamic dispatch, concurrency, recursion, and agent-to-agent delegation, the graph MUST represent uncertainty or overapproximation rather than claiming an exact call trace. Recursive traversal MUST have a termination or budget rule; cycle detection SHOULD be explicit.

## 7. Differential Trees and localization slices

### 7.1 Purpose

A Differential Tree partitions a transfer gap into localized changes. Candidate dimensions include goals, state variables, interfaces, constraints, environment assumptions, outcomes, safety invariants, and validation evidence.

### 7.2 Minimal differential node

Each node MUST identify `difference_id`, `source_anchor`, `target_anchor`, `difference_kind`, `status`, `parent_or_roots`, `evidence_refs`, and `open_obligations`. It SHOULD record impact, candidate remedies, dependent differences, and a link to an MTR.

Suggested `difference_kind`: `missing`, `added`, `modified`, `incompatible`, `uncertain`, `constraint_changed`, `evidence_missing`, `behavior_divergence`.

### 7.3 Non-tree relations

Real dependencies may be cyclic, shared, or many-to-many. A Differential Tree MUST NOT be treated as a lossless representation of the full MRG. Cross-links SHOULD be recorded in the graph, while tree views MAY be generated for local inspection. Multiple decompositions and variable-size slices are permitted.

### 7.4 Delta scope

Every change proposal MUST specify whether it modifies (a) a method implementation, (b) applicability conditions, (c) task constraints, (d) a validation protocol, or (e) the method decomposition itself. CDE-generated alternatives SHOULD retain path identity and constraints; a delta demonstrated on one path MUST NOT be silently reused on another without checking its assumptions.

## 8. Localization query contract

### 8.1 Required inputs

An SML query MUST provide:

```yaml
query_id: SML-Q-001
target_task_ref: TASK-EXAMPLE-001
target_context:
  environment: simulated
  constraints: ["bounded_latency", "cancellation_supported"]
  success_criteria: ["no_duplicate_submission", "cancellable_operation"]
requested_roles: ["request_dispatch", "cancellation", "idempotency"]
retrieval_budget:
  max_candidates: 20
  max_graph_hops: 3
validation_policy_ref: VAL-POLICY-001
```

An implementation MAY provide additional fields (time, cost, risk, evidence thresholds). A query with unspecified critical context MUST be marked incomplete, or processed only as a provisional discovery query.

### 8.2 Required output

An SML result MUST include:

- `query_id`, `index_snapshot`, and `localization_run_id`;
- candidate MTU IDs and versions;
- source and target context summaries;
- matched and unmatched roles/constraints;
- relation paths and evidence references;
- applicability, transformation, and validation residual references or explicitly unknown residuals;
- rank/score explanation and uncertainty;
- next action (`inspect`, `adapt`, `test`, `reject`, `defer`);
- validation status, which MUST default to `not_validated` for newly proposed transfers.

A result MUST NOT overwrite an MTU's global validation status based on one query-local observation.

## 9. Localization pipeline and candidate generation

### 9.1 Stage A — Decompose target task

Identify the target goal, state interface, operating assumptions, invariants, resources, and success criteria. Record unresolved fields instead of inventing them.

### 9.2 Stage B — Align roles and types

Generate multiple UTN alignment candidates with explicit transformations and uncertainty. Reject demonstrably incompatible mappings, but preserve unknown cases for review.

### 9.3 Stage C — Retrieve candidate MTUs

Use one or more indexes: exact metadata, typed role lookup, graph neighborhoods, structural signatures, embedding similarity, or LLM-generated proposals. Retrieval mechanism and snapshot MUST be recorded for comparison and reproducibility.

### 9.4 Stage D — Traverse MRG

Inspect calls, dependencies, substitutions, analogies, and previous transfer outcomes under matching conditions. Contradictory evidence MUST be surfaced, not filtered out solely because it lowers a candidate score.

### 9.5 Stage E — Localize differential obligations

Construct a bounded difference view. Associate each unresolved issue with a SPEC-002 MTR category and the smallest defensible source/target anchors. A localized issue MAY span multiple nodes when no single site explains it.

### 9.6 Stage F — Score and shortlist

Use task-specific scoring and hard constraint gates. Report missing evidence and uncertainty. The scoring function MUST NOT be described as a probability unless calibrated as such.

### 9.7 Stage G — Handoff

Pass the selected candidates and their MTRs to adaptation (e.g., LLM proposal, CDE, symbolic rewriting, planning) and independent validation. A successful retrieval is not a successful adaptation.

### 9.8 Stage H — Update and Relay

After evaluation, append evidence to a versioned Learning Ledger, update scoped MRG assertions and MTR states, and export a reproducible Relay package. Rejected candidates SHOULD be retained as conditional negative knowledge when informative.

## 10. Structural scoring: requirements and limits

A possible illustrative ranking score is:

$$
Q(M,T)=w_r R_{\mathrm{role}}+w_s S_{\mathrm{structure}}+w_e E_{\mathrm{support}}+w_d D_{\mathrm{direction}}-w_g G_{\mathrm{gap}}-w_c C_{\mathrm{adapt}}-w_u U_{\mathrm{uncertainty}}.
$$

This is a **design sketch**, not a validated universal metric. Terms may have incompatible scales; weighting requires calibration and ablation. Hard safety or type constraints MUST NOT be converted into soft penalties unless the task policy explicitly permits tradeoffs. An implementation SHOULD expose per-feature contributions and alternative candidates.

Recommended separation:

1. **Eligibility gate:** enforce non-negotiable constraints.
2. **Evidence tier:** distinguish verified, tested, observed, and proposed claims.
3. **Candidate rank:** compare expected utility under a declared task objective.
4. **Exploration priority:** consider information gain and uncertainty separately from expected success.

A high score MUST NOT override failed validation or a proven incompatibility in the same scope.

## 11. Directional localization and success-attractor references

For a task with no direct matching MTU, SML MAY retrieve successful structural patterns and score candidate methods by their potential to reach those patterns. The pattern MUST carry applicability assumptions, provenance, evidence, and a statement of what it does **not** establish.

Let `A` denote a conditional success region and `s` a current state. A directional difference `D(s,A)` MAY help order proposals, but the following are forbidden assumptions:

- smaller distance implies higher actual task value;
- the nearest pattern is reachable;
- every useful intermediate move decreases distance;
- success in one environment transfers to another without adaptation;
- an opponent or environment will cooperate with the proposed direction.

For adversarial games, search SHOULD account for opponent responses. For robotics, feasibility SHOULD account for dynamics, contacts, and safety. For scheduling, it SHOULD account for resource constraints and downstream coupling. Detailed directional contracts belong to planned SPEC-004.

## 12. Residual-first integration with SPEC-002

Localization outputs SHOULD link to three distinct residual classes:

| MTR class | Typical localization question | Example |
|---|---|---|
| Applicability | Which precondition or context assumption fails? | A controller assumes a fixed contact surface |
| Transformation | What adaptation or bridge is missing? | A synchronous call must become cancellable and idempotent |
| Validation | Which evidence is missing to justify reuse? | A policy was tested only on one robot mass |

Residuals MAY be nested or interdependent. Resolving one residual MUST NOT automatically close others. Each closure MUST name the test, evidence, target context, and remaining limitations. Negative findings MUST preserve the scope of the failed claim.

## 13. Negative knowledge, No Branch, and reactivation

A failed localization attempt is not proof that the candidate method can never transfer. Record separately:

- `observed_failure`: a reproducible unsuccessful attempt;
- `proven_infeasible`: a result supported by an appropriate proof or exhaustive argument under explicit assumptions;
- `pruned_by_budget`: not explored further under a search budget;
- `low_priority`: deprioritized by a heuristic;
- `unknown`: insufficient evidence.

A `No Branch` assertion MUST specify its reason, scope, assumptions, and reactivation conditions. Changes in constraints, model capability, task goal, or evidence SHOULD trigger reevaluation. The system MUST NOT equate a robot's fall with a permanent terminal state when a recovery path might exist.

## 14. Example A — AI coding transfer

**Source MTU:** a synchronous request handler.  
**Target:** asynchronous, cancellable operation with duplicate-submission protection.

UTN mapping may align `submit_request` with `dispatch_operation`, but `cancel` and `idempotency_key` are missing source roles. Calling Graph analysis locates callers relying on immediate return semantics. A Differential Tree highlights interface changes, state transitions, retry paths, and error-handling differences. MTRs record applicability (caller expectations), transformation (state-machine and API changes), and validation (race-condition and duplicate-submission tests).

A plausible high-scoring source method remains **unvalidated** until concurrency, cancellation, and idempotency tests pass under the declared target environment.

## 15. Example B — Robot recovery and action closure

**Source MTU:** stand from a supported kneeling pose.  
**Target:** recover from a lateral fall.

Localization identifies a missing state transition: lateral fall → safe support → kneeling. UTN aligns posture, contact, center-of-mass, and actuator-limit roles. The Differential Tree isolates changed contact geometry and torque constraints. MRG relates `recover_to_kneeling` and `stand_from_kneeling` via `composes_with`, conditionally. The learning-history slice records failed attempts, but failure does not imply impossibility. Validation requires simulator or physical test evidence and explicit safety bounds.

A successful sequence may later become a composite MTU; it does not demonstrate that all fallen poses are recoverable.

## 16. Example C — Chess success patterns

**Source patterns:** coordinated pieces, king safety, control of open files.  
**Target:** an unseen chess position.

UTN-like role matching identifies candidate strategic motifs. MRG retrieves related plans and prior failures. Directional scoring proposes moves that might lead toward favorable structural regions, but tactical search and adversarial response analysis remain mandatory. A temporary decrease in a positional heuristic may be strategically sound. Evaluation should compare equal-budget engines, including strong pattern-based search baselines.

## 17. Example D — Simply supported versus cantilever beam

A method based on a simply supported beam may share governing physical concepts with a cantilever beam while differing in boundary conditions and resulting moment/deflection profiles. Structural localization SHOULD identify the boundary-condition mismatch rather than treating shared terminology as proof of formula reuse. The transfer plan MUST rederive or verify the relevant equations under the target constraints. Dimensional checks alone are insufficient.

## 18. Example E — Scheduling and Collective Relay

A school-bus or resource-scheduling MTU may transfer between regions with different fleet sizes, time windows, safety constraints, and objective weights. MRG records shared submethods and local restrictions. Differential localization highlights new capacity or routing constraints. A Relay package MUST preserve which constraints were tested and which remain unverified. A favorable result on one region MUST NOT be advertised as globally transferable.

## 19. Exchange example (illustrative YAML)

```yaml
schema_version: "met-sml/0.1.0-proposal"
localization_run_id: "SML-RUN-0007"
query_id: "SML-Q-0007"
index_snapshot: "registry-snapshot-2026-11-15"
target_task_ref: "TASK-ASYNC-REQUEST-v1"
candidates:
  - mtu_ref: "MTU-SYNC-HANDLER@v2"
    retrieval_sources: ["utn-role-index", "mrg-neighborhood"]
    relation_paths:
      - edge_refs: ["EDGE-004", "EDGE-019"]
        status: "proposed"
    alignments:
      - source_symbol: "submit_request"
        target_symbol: "dispatch_operation"
        mapping_type: "partial"
        status: "proposed"
        unresolved_differences: ["cancellation", "idempotency"]
    residual_refs:
      applicability: ["MTR-A-017"]
      transformation: ["MTR-T-021"]
      validation: ["MTR-V-008"]
    eligibility: "provisional"
    rank: 1
    score:
      value: 0.71
      meaning: "uncalibrated heuristic; not success probability"
    uncertainty: ["caller cancellation behavior unknown"]
    next_action: "adapt"
    transfer_validation_status: "not_validated"
provenance:
  producer: "illustrative example"
  evidence_refs: []
open_obligations:
  - "derive cancellation semantics"
  - "test duplicate submissions"
```

All identifiers and scores in this example are **synthetic**. The example is not an implementation, schema validator, or experimental result.

## 20. Candidate conformance requirements

An implementation claiming MET-SPEC-003 draft conformance MUST demonstrate the following (test IDs are proposed):

| ID | Requirement | Suggested check |
|---|---|---|
| SML-C01 | Stable, versioned MTU references | Version-change fixture |
| SML-C02 | Typed directed MRG edges | Edge-schema check |
| SML-C03 | Context-scoped relation claims | Context mismatch fixture |
| SML-C04 | Provenance for every persisted assertion | Missing-provenance rejection |
| SML-C05 | Evidence-status separation | Proposed vs validated fixture |
| SML-C06 | No automatic validity from similarity | High-similarity counterexample |
| SML-C07 | Ambiguous UTN mappings preserved | One-to-many mapping fixture |
| SML-C08 | Unit/type mismatches surfaced | Unit-conversion fixture |
| SML-C09 | Calling Graph static/dynamic distinction | Dispatch fixture |
| SML-C10 | Cycles and traversal budgets handled | Recursive graph fixture |
| SML-C11 | Differential Tree cross-links supported | Shared-dependency fixture |
| SML-C12 | Three MTR classes linked or marked unknown | Residual coverage fixture |
| SML-C13 | Query and index snapshot recorded | Reproducibility fixture |
| SML-C14 | Candidate ranking exposes basis and uncertainty | Scoring audit fixture |
| SML-C15 | Hard constraints not bypassed by score | Safety-gate fixture |
| SML-C16 | Newly proposed transfers default unvalidated | Status transition fixture |
| SML-C17 | Negative knowledge scoped to conditions | No Branch fixture |
| SML-C18 | Reactivation after material context change | Changed-assumption fixture |
| SML-C19 | Version change does not inherit validation silently | Method revision fixture |
| SML-C20 | Relay export includes open obligations | Round-trip fixture |
| SML-C21 | Conflicting evidence remains discoverable | Contradiction fixture |
| SML-C22 | Directional hints do not imply reachability | Attractor counterexample |

Passing these checks would demonstrate **representation and workflow conformance only**. It would not establish that localization improves task performance.

## 21. Reference algorithm sketch

```text
function localize(task, registry, policy, budget):
    require task.goal and task.context and task.success_criteria
    snapshot = registry.snapshot()
    roles = decompose_task(task)
    alignments = align_roles_with_uncertainty(roles, snapshot)
    candidates = retrieve_methods(alignments, snapshot, budget)
    for each candidate in candidates:
        relations = traverse_MRG(candidate, context=task.context, budget=budget)
        differences = build_differential_view(candidate, task)
        residuals = classify_gaps(differences, SPEC_002)
        eligibility = enforce_hard_constraints(candidate, task, policy)
        ranking = explainable_rank(candidate, residuals, relations, policy)
        emit provisional_candidate(candidate, residuals, eligibility, ranking)
    return candidates + provenance + unresolved_obligations
```

This pseudocode omits domain-specific validation and MUST NOT be mistaken for a working reference implementation.

## 22. Validation design and baselines

### 22.1 Research questions

- Does typed, evidence-aware MRG traversal improve retrieval of truly adaptable methods?
- Does UTN-style role alignment outperform lexical or embedding-only matching on semantically shifted tasks?
- Do Differential Trees reduce the cost of identifying the smallest effective adaptation?
- Does residual-first localization reduce invalid transfer attempts?
- Do directional success patterns improve decisions under equal search budgets?
- Does persistent negative knowledge reduce repeated failures without excessive negative transfer?

### 22.2 Minimum baselines

1. LLM-only candidate selection and adaptation.
2. LLM + retrieval-augmented generation (embedding/keyword search).
3. LLM + tools/tests without MRG or explicit residual structure.
4. Typed retrieval + strong heuristic or graph-based baseline.
5. MET-SML with ablations: no UTN; no MRG; no differential localization; no evidence gates; no directional scoring.

Where applicable, compare to established program-analysis, case-based reasoning, hierarchical planning, and graph retrieval techniques. A weak lexical baseline alone is insufficient to substantiate MET's value.

### 22.3 Measurements

Measure candidate recall at fixed budget, precision of applicability judgments, time-to-localize, adaptation success, validation pass rate, cost per validated transfer, false-positive transfer rate, negative transfer, reproducibility, and retained benefit on unseen tasks. Report uncertainty intervals and failure cases. Separate retrieval metrics from downstream task outcomes.

### 22.4 Leakage and fairness

Train/test tasks SHOULD be partitioned by method family, context, and structural transformation when feasible. The same evidence or near-duplicate task MUST NOT appear on both sides of a purported generalization test. Use identical tools, search budgets, validation access, and model versions for fair comparisons, or disclose deviations.

## 23. Implementation profiles and incremental roadmap

**Profile P0 — Minimal localization:** typed MTU registry, explicit task context, role matching, MTR links, validation handoff, provenance. This is the recommended first engineering milestone.

**Profile P1 — Relation-aware localization:** MRG typed edges, context-filtered traversal, negative evidence, basic differential views.

**Profile P2 — Directional localization:** conditional success patterns, constrained multi-step proposal search, non-monotonic scoring, robust adversarial/physical checks as relevant.

**Profile P3 — Adaptive localization:** learn candidate-generation, indexing, scoring, and segmentation policies from a verified ledger, with independent evaluation on unseen tasks.

Profiles are cumulative research targets, not implemented product tiers. The system SHOULD advance only when evidence justifies added complexity.

## 24. Security, governance, and operational concerns

- **Untrusted method content:** method descriptions, retrieved documents, and LLM-generated edges may contain malicious or misleading instructions. Treat them as data, not authority.
- **Provenance attacks:** forged evidence or method IDs can induce incorrect transfer. Signatures, hashes, or controlled registries MAY be used.
- **Unsafe execution:** candidate methods MUST pass domain-specific safety and permission checks before runtime use.
- **Privacy:** Relay exports SHOULD minimize personal or confidential task data and preserve license/provenance restrictions.
- **Graph contamination:** unsupported relations SHOULD remain provisional and SHOULD NOT be promoted through repeated citation alone.
- **Unbounded traversal:** enforce time, memory, hop, and recursion budgets.
- **Evaluation gaming:** prevent the same generator from serving as the sole independent validator of its own proposals.

## 25. Explicit leftovers and open questions

1. How should cross-domain semantic roles be represented without overfitting to one ontology?
2. What is the smallest useful relation vocabulary, and which edges are redundant?
3. Can a reliable structural difference metric be defined for heterogeneous methods?
4. When does a graph help more than a flat index or a learned embedding?
5. How should a method's applicability be represented when the environment is partially observed?
6. What evidence warrants promoting an analogy to a substitution or generalization claim?
7. How should MRG represent temporally changing constraints and stochastic outcomes?
8. Can localization itself learn useful decompositions without leaking validation results?
9. When should a previously pruned branch be reactivated, and at what cost?
10. What is the minimal Relay package that preserves reproducibility without disclosing sensitive data?
11. How should strategic attractors be represented when the optimal route is deliberately non-monotonic?
12. How should contradictory evidence from different agents be reconciled without erasing disagreement?

**Explicit leftover:** This draft supplies a conceptual data contract, illustrative YAML, candidate checks, and experimental design. It does **not** supply a formal JSON Schema, executable validator, reference MRG store, UTN implementation, calibrated scoring model, validated benchmark, or demonstrated improvement over strong baselines.

## 26. Relationship to the MET research series

- **MET-002 / SPEC-001:** MTU identity, method boundaries, interfaces, and slicing.
- **MET-003 / SPEC-002:** scoped residual representation, closure, No Branch, and reactivation.
- **MET-004:** conceptual foundations for structural method localization.
- **MET-005:** LLM as a proposal/analysis resource, not independent validation authority.
- **MET-006:** compositional, exploratory, and autonomous learning profiles.
- **MET-007 / planned SPEC-004:** directional targets, strategy scoring, and non-monotonic search.
- **MET-008 / planned SPEC-005:** learning ledger, validation loop, consolidation, and Relay.
- **Planned SPEC-006:** conformance and empirical validation procedures.

The references to UTN, Calling Graph, Differential Trees, CDE, SIF, OCSRE, AQSI, SSICR, and UIERU identify **research integration opportunities**, not established interoperability or completed runtime integration.

## 27. Related-work positioning (non-exhaustive)

The proposed architecture intersects established work in case-based reasoning, hierarchical task networks, program dependency graphs, static/dynamic program analysis, type-directed retrieval, knowledge graphs, analogical reasoning, skill libraries, and retrieval-augmented agents. These connections must be reviewed before novelty claims are made. Useful starting points include:

- Aamodt, A. & Plaza, E. (1994). *Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches*. AI Communications, 7(1), 39–59.
- Erol, K., Hendler, J., & Nau, D. S. (1994). *HTN Planning: Complexity and Expressivity*. AAAI.
- Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*. Artificial Intelligence, 112(1–2), 181–211.
- Batory, D. (2005). *Feature Models, Grammars, and Propositional Formulas*. SPLC.
- Lewis, P. et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS.

These citations supply contextual precedents; they do not establish experimental support for MET-SML.

## 28. Relay handoff checklist

A downstream contributor SHOULD receive:

- [ ] Specification version and compatible MTU/MTR schema revisions.
- [ ] Query/task/context and success criteria.
- [ ] Registry/index snapshot and retrieval configuration.
- [ ] Candidate method IDs, versions, and relation paths.
- [ ] UTN alignments, including ambiguous or rejected alternatives.
- [ ] Differential localization anchors and MTR references.
- [ ] Ranking rationale, hard constraints, and uncertainty.
- [ ] Negative evidence and conditional No Branch records.
- [ ] Proposed adaptation and independent validation protocol.
- [ ] Results, failed attempts, and Explicit Leftover.
- [ ] Provenance, licensing, and privacy restrictions.

---

## Closing principle

> **Localization identifies where a method may help and where it may fail. Only scoped, independent evidence can establish whether transfer actually works.**

MET-SPEC-003 is intended to make method relations, semantic alignment, structural differences, and transfer obligations inspectable and relayable. Its value remains an empirical question: future work must demonstrate that these structures improve reliable method transfer relative to strong existing approaches.
