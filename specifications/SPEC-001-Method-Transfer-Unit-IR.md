# SPEC-001 — Method Transfer Unit Intermediate Representation (MTU-IR)

**Project:** MET — Method Evolution and Transfer  
**Version:** 0.1.0 (research specification)  
**Status:** Proposed; not an implemented or validated standard  
**Companion:** MET-002, MET-003, MET-004, MET-008; SPEC-002 through SPEC-006

## Abstract

This specification proposes a typed, evidence-aware intermediate representation for a **Method Transfer Unit (MTU)**: a bounded, reusable description of how an agent pursues a goal under stated conditions. MTU-IR separates a method's identity, applicability, transformation, state/constraint interfaces, outcomes, relations, residuals, and evidence. It supports procedural code, parameterized policies, demonstrations, control skills, and composite strategies without assuming that all methods are executable programs. The specification prioritizes explicit uncertainty, independent validation, versioned provenance, and safe transfer. It does **not** establish that representing a method improves learning; that claim requires controlled experiments.

---

![Fig-003 — Method Transfer Unit and Slicing](../figures/Fig-003-Method-Transfer-Unit-and-Slicing.png)

*Figure 003. Proposed method-transfer-unit structure and three complementary slicing perspectives.*

---

## 1. Scope and non-goals

### 1.1 Goals

1. Make methods addressable, inspectable, comparable, composable, and transferable.
2. Preserve distinctions among **observed behavior**, **inferred method**, **candidate adaptation**, and **verified transfer**.
3. Express entry and exit conditions, invariants, constraints, and failure/recovery boundaries.
4. Link method units to Method Transfer Residuals (MTRs), a Method Relation Graph (MRG), and evidence records.
5. Support execution slicing, state–constraint slicing, and learning-history slicing.
6. Permit parameterized implementations while preserving a stable structural interface.
7. Enable validation and relay without requiring a particular LLM, programming language, simulator, or learning algorithm.

### 1.2 Non-goals

- A universal ontology of all methods or a claim to recover an LLM's internal representations.
- A proof that every learned skill can be cleanly segmented.
- A replacement for formal methods, reinforcement learning, planning, or parameter optimization.
- Treating a successful run as evidence of general transferability.
- Declaring method learning or autonomous self-improvement achieved merely because an MTU registry grows.

## 2. Normative vocabulary

**MUST**, **MUST NOT**, **SHOULD**, and **MAY** denote proposed conformance requirements for implementations of this research specification, not requirements of an adopted external standard.

- **MTU:** A versioned method description with an explicit goal, applicability interface, transformation, and evidence status.
- **MTU-IR:** The serialized, typed representation of an MTU.
- **Method instance:** A particular execution or attempted application of an MTU.
- **Transfer:** Adaptation of an MTU to a task or environment not already covered by its verified applicability evidence.
- **MTR:** A recorded applicability, transformation, or validation gap (see SPEC-002).
- **Invariant:** A property that must hold over a specified scope of a method's execution or transformation.
- **No Branch:** A conditional exclusion or pruning decision, not necessarily a globally impossible state.
- **Evidence:** A traceable observation, test, proof, simulation, or review with a declared provenance and scope.
- **Relay:** Packaging a method and its conditions, residuals, and evidence for another agent or system.

## 3. Representation model

An MTU can be conceptualized as:

$$
M = (ID, G, S, P, T, O, I, C, R, \Delta, E, V)
$$

where **ID** identifies the method; **G** is its goal; **S** is the state interface; **P** its preconditions; **T** its transformation or policy; **O** its outcome specification; **I** its invariants; **C** its constraints; **R** its relations; **Δ** its residual references; **E** its evidence; and **V** its version/provenance. This tuple is explanatory; the serialized contract below is normative for this proposal.

### 3.1 Required top-level fields

| Field | Type | Requirement | Meaning |
|---|---|---|---|
| `schema_version` | string | MUST | Version of this MTU-IR schema, e.g. `0.1.0` |
| `method_id` | string | MUST | Stable identifier across revisions |
| `method_version` | string | MUST | Version of this method's contract |
| `title` | string | MUST | Human-readable method name |
| `goal` | object | MUST | Intended objective and measurable success criteria |
| `state_interface` | object | MUST | Required observations, state variables, and units |
| `applicability` | object | MUST | Preconditions, assumptions, and exclusions |
| `transformation` | object | MUST | Execution, policy, procedure, or abstract transformation |
| `outcomes` | object | MUST | Expected postconditions and possible failure outcomes |
| `constraints` | object | MUST | Hard constraints, scoped invariants, and safety limits |
| `evidence_status` | enum | MUST | Overall maturity of evidence |
| `provenance` | object | MUST | Origin and traceability |
| `relations` | array | MUST | May be empty; typed edges to other methods |
| `residual_refs` | array | MUST | May be empty; links to MTR records |
| `evidence_refs` | array | MUST | May be empty; links to evidence records |

Optional fields include `parameters`, `composition`, `segmentation`, `directional_target`, `failure_policy`, `relay`, `tags`, and `extensions`. Absence of an optional field MUST NOT be interpreted as proof that the corresponding concern is irrelevant.

### 3.2 Identifiers and versions

- `method_id` MUST remain stable for revisions of the same conceptual method.
- `method_version` MUST change when the method contract or implementation-relevant semantics change.
- A material change to goal, entry conditions, invariant scope, or transformation SHOULD trigger a new version and revalidation.
- Method IDs MUST NOT be silently reused for unrelated methods.
- Relations and evidence SHOULD identify both `method_id` and `method_version` to avoid ambiguous historical claims.
- A cryptographic artifact digest MAY be attached for reproducibility; an ID alone is not an integrity guarantee.

## 4. Goal and state interface

### 4.1 Goal contract

`goal` SHOULD contain:

- `description`: desired result;
- `success_criteria`: measurable predicates or test references;
- `objective_metrics`: optional metrics with direction (`maximize`, `minimize`, `target`);
- `horizon`: optional step, time, or episode bound;
- `task_context`: optional contextual assumptions.

A goal such as “stand up safely” is insufficient as a sole machine-checkable success criterion. An implementation SHOULD specify measurable stability, contact, time, and safety criteria where available.

### 4.2 State interface

`state_interface` SHOULD identify each required state variable's name, type, unit, source, observation uncertainty, and whether it is directly observed or estimated. Hidden-state estimates MUST NOT be mislabeled as ground truth. Changes in observation modality or units MUST be reflected in compatibility checks.

## 5. Applicability and transformation

### 5.1 Applicability

`applicability` contains `preconditions`, `assumptions`, and `exclusions`, each as a list of typed conditions or references. Conditions SHOULD distinguish:

- `verified`: supported by evidence under a declared scope;
- `hypothesized`: plausible but unverified;
- `unknown`: insufficient information;
- `contradicted`: evidence of failure in a specified context.

A condition MUST NOT be promoted from `hypothesized` to `verified` solely on an LLM's assertion.

### 5.2 Transformation kinds

`transformation.kind` MUST be one of:

- `procedure` — explicit steps, code, or workflow;
- `parameterized_policy` — policy/controller whose behavior depends on parameters;
- `composite` — orchestration of referenced MTUs;
- `demonstration` — observed behavior, not yet an executable policy;
- `abstract_rule` — a structural or strategic rule requiring instantiation.

A `demonstration` MUST NOT be represented as independently executable unless an execution adapter exists and is tested. `abstract_rule` may guide search without specifying a complete action sequence.

`transformation` SHOULD include `implementation_ref`, `inputs`, `outputs`, `termination`, and `side_effects` where meaningful. Code artifacts, models, and policies SHOULD be referenced rather than embedded in an unbounded free-text field.

## 6. Outcomes, invariants, and constraints

`outcomes` distinguishes expected postconditions, observable failure modes, and unresolved outcomes. An outcome prediction is not itself an observation.

`constraints` SHOULD distinguish:

1. **Hard constraints:** violations disqualify a candidate under the declared context.
2. **Scoped invariants:** predicates that must hold during a named interval or transition.
3. **Soft preferences:** scored objectives that may trade off.
4. **Recovery conditions:** criteria under which a temporary failure state remains recoverable.

Every invariant MUST declare its scope (`entry`, `transition`, `entire_execution`, `exit`, or an explicit interval). An invariant without a scope is ambiguous. Safety-critical execution requires domain-specific enforcement beyond this metadata specification.

## 7. Method relations and composition

`relations` contains typed edges with `target_method_id`, `target_method_version` (or a documented version range), `relation_type`, `conditions`, and `evidence_refs`.

Proposed relation types include `calls`, `depends_on`, `refines`, `generalizes`, `specializes`, `substitutes`, `conflicts_with`, `transfers_from`, and `transfers_to`. `similar_to` MAY be used for candidate retrieval, but MUST NOT imply applicability.

A `composite` method SHOULD define component ordering, input/output bindings, failure handling, and entry/exit compatibility. A method relation graph is not automatically a valid executable workflow. Cycles in composition MUST have a declared termination or bounded-loop policy before execution.

## 8. Residual references and negative knowledge

An MTU MUST retain links to relevant MTRs rather than overwriting failed attempts with a later successful version. Each residual record SHOULD specify:

- residual category (`applicability`, `transformation`, `validation`);
- source and target contexts;
- observation or hypothesis;
- affected conditions or relations;
- status and evidence;
- candidate remediation;
- reactivation conditions, where applicable.

A No Branch record MUST state whether it is `proven_infeasible`, `empirically_failed`, `pruned_by_budget`, `unsafe`, or `unknown`. A budget-pruned branch MUST NOT be described as mathematically impossible. A failed method under one set of assumptions MUST NOT be globally prohibited without a broader proof.

## 9. Evidence status and provenance

### 9.1 Evidence-status vocabulary

`evidence_status` MUST be one of:

- `proposed` — authored or inferred but not independently tested;
- `observed` — at least one attributable observation exists;
- `tested` — a specified test suite or experiment has been executed;
- `validated_for_scope` — predefined acceptance criteria met in a declared domain;
- `refuted_for_scope` — predefined criteria failed in a declared domain;
- `deprecated` — retained for history but not recommended for new use.

These are **not** necessarily a linear ladder: a method can be validated for one scope and refuted for another. Implementations SHOULD attach scope-specific verdicts in evidence records rather than reducing conflicting results to a single unqualified status.

### 9.2 Provenance

`provenance` MUST include `origin_type` (e.g., `human_authored`, `llm_proposed`, `learned_from_experience`, `imported_relay`, `derived_composition`), creation timestamp, and source references when available. The record SHOULD identify model/tool versions, training or simulation context where known, and any licensing or access restrictions. Unknown provenance MUST be explicitly labeled.

### 9.3 Independent verification

A model-generated explanation or self-assessment is a proposal, not independent verification. Where feasible, validation SHOULD use external tests, formal constraints, simulators, measured outcomes, or blinded review. Evidence records MUST distinguish proposed test cases from executed test results.

## 10. Segmentation and multiscale MTUs

### 10.1 Execution slicing

A slice captures a bounded execution segment with entry state, transition, exit state, and relevant constraints. A segment boundary MAY be based on time, event, control mode, or state transition.

### 10.2 State–constraint slicing

A slice captures a meaningful change in feasible state region, contact mode, constraint set, or controllability/recoverability conditions. The representation SHOULD record which constraints changed and why the boundary matters.

### 10.3 Learning-history slicing

A slice captures a method revision or discovery event: hypothesis, attempted change, evidence, residual update, and decision to retain or reject the revision. This is distinct from a physical execution segment.

### 10.4 Adaptive segmentation

A system MAY split, merge, or redefine MTU boundaries. Such edits MUST preserve lineage and trigger compatibility and validation review. Segmentation quality SHOULD be evaluated against task performance, transfer performance, interface complexity, and switching overhead—not merely number of units.

### 10.5 Multiscale nesting

MTUs MAY nest across task, strategy, subgoal, skill, control policy, and parameter levels. A parameterized controller can implement a lower-level MTU; parameter learning and method learning are therefore complementary, not mutually exclusive.

## 11. Directional targets and attractor references

The optional `directional_target` field MAY reference a successful structural pattern, target region, or method attractor. It SHOULD contain `target_ref`, `target_scope`, `distance_or_score_ref`, `reachability_assumptions`, and `evidence_refs`.

A directional target is a **search heuristic**, not proof of reachability or monotonic progress. Temporary increases in structural distance MAY be necessary for eventual success. Adversarial settings MUST consider opponents' responses or worst-case branches as appropriate.

## 12. Transfer and compatibility procedure

A proposed MTU transfer SHOULD follow these gates:

1. **Parse and schema check:** required fields, types, references, version semantics.
2. **Goal compatibility:** intended objective and acceptance criteria align with the target task.
3. **State/semantic alignment:** map variables, units, roles, and observations (UTN or other tools may assist).
4. **Applicability check:** evaluate preconditions, assumptions, exclusions, and uncertainty.
5. **Constraint check:** identify invariant and safety conflicts.
6. **Residual creation:** record unresolved applicability, transformation, and validation gaps.
7. **Candidate adaptation:** produce a new version or derived MTU, preserving lineage.
8. **Independent validation:** test in the target scope and record results.
9. **Promotion/relay decision:** publish only the claims supported by evidence.

Passing a localization or similarity check MUST NOT automatically pass a transfer validation gate.

## 13. Minimal illustrative MTU record

The following YAML is a **non-executable example**, not a finalized machine-validated schema. Referenced tests and artifacts are illustrative placeholders.

```yaml
schema_version: "0.1.0"
method_id: "MTU-ROBOT-RECOVERY-001"
method_version: "0.1.0"
title: "Supported posture to stable standing"
goal:
  description: "Recover a stable standing posture"
  success_criteria:
    - id: "standing_stable"
      predicate_ref: "tests/standing_stability_v1"
state_interface:
  inputs:
    - {name: "contact_state", type: "categorical", source: "estimated"}
    - {name: "joint_state", type: "vector", unit: "mixed", source: "measured"}
    - {name: "base_orientation", type: "quaternion", source: "estimated"}
applicability:
  preconditions:
    - {id: "supported_posture", status: "hypothesized"}
  assumptions:
    - {id: "actuator_capability", status: "unknown"}
  exclusions: []
transformation:
  kind: "parameterized_policy"
  implementation_ref: "policies/recovery_policy_v1"
  termination: {type: "bounded", max_steps: 500}
outcomes:
  expected_postconditions:
    - {predicate_ref: "tests/standing_stability_v1"}
  failure_modes:
    - "loss_of_support"
    - "actuator_limit_reached"
constraints:
  hard:
    - {predicate_ref: "constraints/joint_limits_v1"}
  invariants:
    - {predicate_ref: "constraints/no_hard_collision_v1", scope: "entire_execution"}
  soft: []
evidence_status: "proposed"
provenance:
  origin_type: "human_authored"
  created_at: "2026-11-15T00:00:00Z"
  source_refs: []
relations: []
residual_refs: []
evidence_refs: []
segmentation:
  kind: "state_constraint"
  entry_boundary: "supported_posture"
  exit_boundary: "stable_standing"
```

**Interpretation:** This record does not establish that the policy exists, is safe, or can stand up. The `proposed` status and unresolved assumptions prohibit presenting it as a verified capability.

## 14. Example: coding transfer

A code-adaptation MTU may describe “convert synchronous request handling to cancellable asynchronous execution.” Its method interface would include language/runtime version, input/output contract, cancellation semantics, side effects, and idempotency constraints. An MTR might record that a source implementation assumes single submission while the target permits concurrent duplicate requests. The MTU may be structurally similar yet inapplicable until concurrency behavior is changed and tested. Passing a unit test for the original method does not validate the target transfer.

## 15. Example: chess strategy

A chess MTU may encode “contest an open file” as an `abstract_rule` with board-derived preconditions, a directional target, counterplay considerations, and evidence scope. It does not prescribe a unique move. A board position superficially resembling a successful example may still fail due to tactical refutation. Such a method is useful for candidate generation and search ordering, not as a substitute for adversarial lookahead.

## 16. Example: beam boundary-condition transfer

A structural-analysis MTU may encode an equation-solving procedure under simply supported boundary conditions. Transferring it to a cantilever requires explicit boundary-condition mapping and potentially a different solution, even if the governing differential equation is shared. The MTU-IR must expose boundary assumptions and verification requirements; relabeling the method is not sufficient.

## 17. Candidate conformance rules

The following rules are proposed for automated or human conformance testing:

- **C-001:** All required top-level fields exist with correct types.
- **C-002:** `schema_version` and `method_version` are independently specified.
- **C-003:** Each MTU has a measurable or explicitly unresolved success criterion.
- **C-004:** Transformation kind belongs to the declared enumeration.
- **C-005:** Every invariant declares a scope.
- **C-006:** Referenced methods and evidence use stable identifiers and version resolution.
- **C-007:** A candidate transfer does not inherit validation status from its source automatically.
- **C-008:** `similar_to` edges do not imply `transfers_to` or verified applicability.
- **C-009:** Every No Branch has a reason and contextual scope.
- **C-010:** A budget-pruned branch is not labeled proven infeasible.
- **C-011:** Learning-history slices retain revision lineage.
- **C-012:** Adaptive segmentation changes trigger compatibility review.
- **C-013:** A `demonstration` is not marked executable without a validated adapter.
- **C-014:** Evidence status is supported by linked records or explicitly remains `proposed`.
- **C-015:** Transfer claims identify target task/environment and acceptance criteria.
- **C-016:** Relay packages preserve known residuals, failed tests, and uncertainty.
- **C-017:** Composition cycles have bounded or otherwise justified termination policies.
- **C-018:** Unknown units, observations, or provenance are not silently filled by inference.

These rules require executable fixtures and a formal schema before claiming implementation conformance.

## 18. Validation plan

### 18.1 Representation validation

Test serialization, parsing, type checks, version compatibility, reference integrity, round-trip preservation, and migration between schema versions. Measure field completeness and agreement among independent annotators for applicability and residual categories.

### 18.2 Transfer validation

Use held-out target tasks with controlled baselines: LLM-only, LLM plus retrieval, LLM plus tools/tests, and LLM plus MTU-based localization/transfer. Hold inference and search budgets comparable. Measure success, test coverage, transfer latency, token/compute cost, negative transfer, and robustness under changed assumptions.

### 18.3 Segmentation validation

Compare fixed hand-designed segments, learned segments, and no explicit segmentation. Measure unseen-task transfer performance, retrieval quality, segmentation overhead, and failures introduced at boundaries.

### 18.4 Evidence integrity

Audit whether each promoted claim has independent evidence, whether failed attempts remain accessible, and whether method revisions invalidate prior acceptance results.

### 18.5 Minimum viable prototype

A useful first prototype needs only a small MTU registry, one method family (e.g., code interface adaptations), a basic retrieval index, MTR records, independent tests, and an append-only learning ledger. Full CDE, autonomous AQSI, and consciousness-related interfaces remain optional research extensions.

## 19. Security, safety, and governance

MTU metadata is not a sandbox. Executing imported methods or code requires separate isolation, permissions, and resource limits. Relay packages may contain untrusted instructions, unsafe procedures, or misleading evidence. Systems SHOULD verify provenance, restrict execution privileges, record external side effects, and avoid treating retrieved method text as authority over higher-priority safety constraints. Physical robot policies MUST undergo domain-appropriate safety assessment before deployment.

## 20. Interoperability and relay package

A minimal relay package SHOULD include:

1. MTU-IR record and schema version;
2. referenced artifacts and integrity metadata where available;
3. relation graph subset needed for interpretation;
4. residual and negative-knowledge records;
5. evidence and test manifests;
6. target-scope restrictions and unresolved questions;
7. license, provenance, and version history.

Receiving systems MUST re-evaluate applicability in their own environment. Successful transfer in one robot, codebase, or game setting does not imply universal portability.

## 21. Open questions and explicit leftovers

- What is the minimum sufficient MTU representation for each method family?
- Which invariants can be learned reliably rather than manually supplied?
- When should a method be split, merged, or represented as an abstract strategy?
- How should probabilistic applicability and uncertainty be calibrated?
- How can latent LLM competence be extracted without inventing unsupported causal explanations?
- Which relations improve transfer beyond strong embedding retrieval and program-library baselines?
- How should conflicting evidence across environments affect method status?
- Can learned directional targets improve search without overfitting to familiar success patterns?
- How should privacy, licensing, and safety restrictions propagate through derived methods?
- What evidence demonstrates *learning to learn*, rather than accumulating examples?

These remain open research questions; this specification does not resolve them.

## 22. Related work and research positioning

MTU-IR overlaps with established concepts in hierarchical reinforcement learning (options and temporally extended actions), program synthesis and reusable libraries, planning operators and hierarchical task networks, skill discovery, case-based reasoning, provenance-aware workflow systems, and representation learning. MET's proposed contribution is to integrate method representation with explicit transfer residuals, structural localization, directional targets, evidence scopes, and relay. Novelty and usefulness must be established empirically against these prior approaches.

**Selected foundational references (for context, not proof of MET claims):**

- Sutton, Precup, and Singh (1999), *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*.
- Erol, Hendler, and Nau (1994), *HTN Planning: Complexity and Expressivity*.
- Aamodt and Plaza (1994), *Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches*.
- Ellis et al. (2021), *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning*.
- Wang et al. (2023), *Voyager: An Open-Ended Embodied Agent with Large Language Models*.

## 23. Proposed acceptance criteria for SPEC-001 v0.1.0

SPEC-001 is ready for a prototype only when (a) a machine-readable schema or equivalent validator exists, (b) the example fixtures parse, (c) the conformance rules have tests, (d) evidence and MTR references resolve consistently, and (e) an end-to-end transfer attempt demonstrates that unknowns and failures remain explicit. Until then, this document is a **research contract proposal**, not a certified standard.

## 24. Handoff to subsequent specifications

- **SPEC-002:** residual taxonomy, lifecycle, and reactivation semantics.
- **SPEC-003:** MRG, UTN alignment, localization interfaces, and relation scoring.
- **SPEC-004:** directional targets, attractor references, and search policy.
- **SPEC-005:** method learning loop, ledger, version transitions, and relay.
- **SPEC-006:** evidence standards, conformance fixtures, validation gates, and baselines.

---

**Research principle:** *Represent methods explicitly; preserve uncertainty; validate transfer independently; accumulate only evidence-qualified Delta.*
