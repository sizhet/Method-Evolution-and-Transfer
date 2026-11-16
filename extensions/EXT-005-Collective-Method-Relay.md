# EXT-005 — Collective Method Relay

**Program:** MET — Method Evolution and Transfer  
**Artifact:** Research Extension / proposed engineering and validation framework  
**Version:** v0.1.0  
**Date:** 2026-11-15  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research proposal; interfaces, experiments, and claims below are not reports of deployed or validated performance.  
**Related:** MET-002, MET-003, MET-004, MET-006, MET-008; SPEC-001–006; CASE-001–005; EXT-001–004.

## Abstract

Collective Method Relay (CMR) investigates whether independently operating agents can accumulate, evaluate, adapt, and transmit **methods** rather than only task outputs, natural-language advice, or model parameters. A successful task solution may be useful to its producer but insufficient for a recipient facing different interfaces, constraints, resources, or objectives. A transferable method needs a conditional specification, provenance, executable or operational content, explicit residuals, validation evidence, and a recipient-side acceptance process. This extension proposes a structured relay protocol built around Method Transfer Units (MTUs), Method Transfer Residuals (MTRs), Method Relation Graphs (MRGs), Learning Ledgers, and scoped negative knowledge. It treats relay as a potentially productive *learning event* whose benefit must be demonstrated on held-out recipient tasks against strong communication and memory baselines. The proposal includes agent roles, message contracts, trust boundaries, versioning and reconciliation, conflict handling, safety constraints, failure and reactivation semantics, experimental designs, conformance requirements, and open research questions. Its central hypothesis is conditional: **explicitly validated method relay may improve the efficiency and reliability of learning across agents when the costs of representation, communication, verification, and adaptation are justified by subsequent reuse**.

---

![Fig-009 — Collective Method Relay](../figures/Fig-009-Collective-Method-Relay.png)

*Figure 009. Evidence-carrying collective method relay with recipient-side validation and versioned feedback.*

---

## 1. Motivation and Research Boundary

Multi-agent systems commonly exchange messages, plans, retrieved documents, intermediate outputs, or final answers. These exchanges are not necessarily *method learning*. An agent may receive an excellent answer yet remain unable to reproduce its underlying reasoning procedure under changed conditions. Conversely, an agent may inherit a method that works only under assumptions absent from its own environment.

CMR asks five distinct questions:

1. Can an agent extract a reusable, conditional method from its work?
2. Can another agent determine whether that method applies to a new task?
3. Can it adapt the method while preserving required invariants?
4. Can independent evidence support the adaptation and the claimed transfer?
5. Does retained, validated method knowledge improve subsequent learning on unseen tasks?

A positive answer to any one question does not establish the others. In particular, successful communication, shared-memory retrieval, and a single successful recipient task do not establish durable collective method learning.

**Scope:** explicit method artifacts, recipient adaptation, collective validation, evidence propagation, negative knowledge, and incremental method improvement.  
**Out of scope:** proof of general intelligence, consciousness, autonomous self-improvement at scale, universal superiority to parameter learning, and any claim that proposed interfaces already constitute a working system.

## 2. Core Thesis

> A method relay is not the transmission of a successful answer. It is the conditional transfer of a reusable transformation, its obligations, its evidence, and its known limits to a recipient capable of independent adaptation and validation.

We distinguish four progressively stronger events:

| Event | Observable event | What it does **not** establish |
|---|---|---|
| Information exchange | Recipient receives a message or artifact | Method applicability |
| Method adoption | Recipient instantiates an MTU | Correct task execution |
| Validated method transfer | Recipient meets acceptance criteria on a target task | Future learning improvement |
| Collective method learning | Across future tasks, retained relay evidence improves learning relative to controls | Universal or monotonic improvement |

The proposed benefit is not necessarily greater performance on every task. It may appear as fewer unsafe trials, faster adaptation, more informative failures, more accurate method selection, or improved reproducibility. Each outcome requires separate measurement.

## 3. Terminology

**Producer:** agent or team that originates a method artifact.  
**Recipient:** agent that attempts to use or adapt it.  
**Verifier:** evaluator with independent checks or reference evidence.  
**Curator:** service or agent that maintains versioned registries and provenance.  
**Relay:** recorded transfer of a method package between distinct execution or learning contexts.  
**MTU:** conditional method specification with state interface, preconditions, transformation, invariants, outputs, and evidence.  
**MTR:** unresolved applicability, transformation, or validation gap for a particular source–target relation.  
**MRG:** typed graph of method relations and contextual constraints.  
**DTR:** directional transfer residual, an evidence-scoped guide to exploring a target method space.  
**NKR:** Negative Knowledge Record: scoped failure, contradiction, pruning decision, or proof of infeasibility with possible reactivation triggers.  
**Learning Ledger:** append-only or equivalently tamper-evident event history connecting observations, candidates, evaluations, promotions, relays, and reversals.  
**Relay lineage:** provenance graph of parent method versions, transformations, and evidence.  
**Conformance:** satisfaction of a declared interface or process requirement, distinct from utility.  
**Transfer delta:** measurable target-task improvement attributable to method transfer under a specified comparison design.

## 4. System Model

A CMR deployment may involve heterogeneous LLM agents, conventional optimization solvers, robot controllers, human reviewers, or hybrid components. Agents need not share weights, prompts, implementation languages, or full private histories.

Each participant declares a **capability and trust profile**:

- Accepted MTU representations and schema versions.
- Available tools, solvers, execution sandboxes, and test facilities.
- Authorized data and action scopes.
- Resource limits and safety-critical restrictions.
- Supported validation levels and independent oracles.
- Allowed relay destinations and retention policies.

No participant should infer authorization merely because an artifact was received. Relay acceptance is a local decision made under recipient policy.

### 4.1 Logical architecture

```text
Producer context                         Recipient context
  Observation / task                         New task / constraints
          |                                          |
  Method extraction                            Localization
          |                                          |
  MTU + MTR + NKR + evidence ---> Relay ---> Recipient-side MTR
          |                                          |
  Producer ledger                           Adapt / compose / reject
          |                                          |
  Versioned registry <--- signed result --- Independent validation
          |                                          |
      Curator / governance <--- learning delta --- Recipient ledger
```

The registry is an index and evidence store, not an authority that can override local checks. A human review gate may be mandatory in high-consequence settings.

## 5. Relay Package Contract

A minimal relay package should contain the following fields. The structure is **illustrative**, not an adopted interoperable standard.

```yaml
relay_package:
  schema: met.cmr.relay.v0.1
  relay_id: relay-example-001
  producer_id: agent-producer-pseudonym
  created_at: "2026-11-15T00:00:00Z"
  task_family: "asynchronous-service-migration"
  method:
    mtu_id: mtu-idempotent-job-transition
    version: "0.2.0"
    goal: "Convert an operation to a cancellable, retry-safe job"
    input_contract: [request, identity_key, state_store]
    preconditions: [durable_state_store, defined_retry_semantics]
    invariants: [at_most_one_committed_effect_per_identity_key]
    transformation_ref: "artifact://method/transition-spec"
    postconditions: [terminal_status_observable]
  residuals:
    applicability: [recipient_store_transaction_semantics_unknown]
    transformation: [map_source_locking_to_target_runtime]
    validation: [fault_injection_not_yet_run]
  negative_knowledge_refs: [nkr-004]
  evidence:
    producer_test_refs: [evidence-011]
    held_out_transfer: not_tested
    independent_verifier: not_assigned
  provenance:
    parent_mtu_versions: ["mtu-idempotent-job-transition@0.1.0"]
    derivation_events: [ledger-104, ledger-119]
    content_digest: "sha256:<computed-at-packaging-time>"
  policy:
    allowed_use: "research-sandbox-only"
    privacy_class: "non-sensitive"
    recipient_revalidation_required: true
  known_leftovers: ["not validated on distributed databases"]
```

A real implementation MUST compute a digest rather than copy the placeholder; SHOULD use a canonical serialization, explicit schema versions, and authenticated provenance when trust crosses administrative boundaries. A digest checks integrity but does not establish correctness or the producer's authority.

### 5.1 Required semantic fields

An MTU package must communicate **what** it does, **when** it applies, **what must remain true**, and **how its claim was tested**. The producer must not hide critical assumptions in free-form prose when a machine-checkable predicate is available. Natural-language explanations remain useful but are insufficient alone for high-risk deployment.

### 5.2 Optional extensions

- Directional attractors and scoring features.
- State–Constraint and Learning-History slices.
- Alternative MTU implementations and cost profiles.
- Counterexamples and NKR reactivation conditions.
- Formal proof objects, simulation traces, or reproducible test fixtures.
- License, data-use constraints, model provenance, and export restrictions.

## 6. Relay Lifecycle

The canonical lifecycle is:

1. **Discover:** identify a potential method relation and candidate recipient need.
2. **Package:** normalize MTU, residuals, assumptions, evidence, and provenance.
3. **Inspect:** schema check, permission check, integrity check, and threat screening.
4. **Localize:** map source semantics, interfaces, and constraints to the recipient task.
5. **Adapt:** instantiate, specialize, split, merge, or substitute MTUs; record the delta.
6. **Validate:** independently check recipient task criteria and relevant invariants.
7. **Compare:** measure performance and cost against matched baselines.
8. **Consolidate:** promote or reject the candidate at an evidence-scoped level.
9. **Relay onward:** transmit only claims supported by the updated evidence.
10. **Reassess:** monitor regressions, context drift, revocations, and reactivation triggers.

A recipient MAY reject a package at any stage. Rejection is not proof that the source method is invalid. It may reveal a missing interface, policy incompatibility, insufficient evidence, or a true method–context mismatch.

## 7. Recipient-Side Localization

Source–target similarity is a hypothesis, not an acceptance certificate. Localization may combine:

- **UTN-style alignment:** semantic roles, types, quantities, units, state transitions, and constraints.
- **MRG traversal:** calls, depends-on, generalizes, specializes, composes-with, substitutes-for, conflicts-with, and transfers-to relations.
- **Calling Graph analysis:** control dependencies and critical-path consequences for code or workflows.
- **Differential Trees:** changed state, constraint, or method components.
- **Scoring and uncertainty:** prioritized candidates with calibrated confidence where possible.

The recipient constructs a context-specific MTR. A producer's previously closed residual is not automatically closed for the recipient.

### 7.1 Semantic alignment record

| Source obligation | Recipient counterpart | Status | Evidence |
|---|---|---|---|
| Atomic commit of effect | Transactional write API | Unverified | API documentation only |
| Stable identity key | Request identifier | Candidate mapping | Schema comparison |
| Cancellation semantics | Runtime task cancellation | Partial | Unit test |
| Duplicate retry handling | Message redelivery | Open residual | None |

This table illustrates how a seemingly reusable method can retain significant transfer risk.

## 8. Collective Method Composition

A recipient may compose multiple inherited MTUs, but local validity does not imply compositional validity. Interactions can invalidate preconditions, break invariants, or introduce race conditions.

For candidate composition `M = M3 ∘ M2 ∘ M1`, require:

- Output contracts of each component satisfy subsequent input obligations.
- Cross-method state invariants remain consistent.
- Shared resources and concurrency semantics are reconciled.
- Failure recovery, compensation, and rollback obligations are explicit.
- The composed method is independently tested, even if every component passed its own tests.

A composition ledger should record exactly which versions were used. Changes to a component must trigger impact analysis for downstream dependent methods.

## 9. Relay as an Evolutionary Operator

Relay may generate a new method rather than merely copy an old one. Candidate operations include:

| Operation | Intended effect | Typical residual |
|---|---|---|
| Copy | Reuse unchanged | Applicability |
| Parameterize | Adapt context variables | Parameter validity |
| Specialize | Narrow assumptions | Coverage loss |
| Generalize | Extend task family | Evidence insufficiency |
| Split | Expose reusable submethods | Boundary integrity |
| Merge | Combine complementary methods | Composition conflicts |
| Substitute | Replace incompatible step | Transformation |
| Rebound | Redefine method boundary | Interface stability |
| Relay-back | Feed recipient improvement to producer | Provenance and conflict |

The claim that an operation *improves* the method is empirical; the operation alone is only a transformation proposal. CDE-style search can explore such changes subject to resource bounds, no-reuse-of-identical-path-delta constraints, and explicit termination or bounded-budget policies.

## 10. Collective Learning Ledger

An event-sourced ledger should preserve at least:

```text
ObservationRecorded
MethodCandidateCreated
AssumptionDeclared
ResidualOpened
LocalizationProposed
AdaptationApplied
ValidationStarted
ValidationPassed | ValidationFailed | ValidationInconclusive
NegativeKnowledgeRecorded
MethodPromoted | MethodDemoted | MethodRevoked
RelaySent | RelayReceived | RelayRejected
ReactivationRequested | ReactivationApproved | ReactivationDenied
RegressionDetected
LearningDeltaMeasured
```

Every event should include event ID, time, actor, task-context hash or reference, relevant method versions, evidence references, and policy scope. Corrections should append new events rather than silently rewrite earlier conclusions.

### 10.1 Provenance graph

Relay lineage is a directed acyclic *version derivation* graph even when agents exchange messages cyclically. Feedback loops are represented as successive new version nodes, not as impossible circular parentage. Cyclic communication is permissible; cyclic derivation of an identical version is not.

### 10.2 Evidence decay and context drift

Evidence may lose relevance when APIs, robot morphology, solver versions, adversarial policies, or task distributions change. A package should support expiration, revalidation triggers, and explicit uncertainty. A historical pass is not an evergreen guarantee.

## 11. Negative Knowledge as a Relay Asset

Negative knowledge can prevent repeated mistakes, but poorly scoped failure records can suppress valid exploration. An NKR should distinguish:

1. **Observed failure:** one or more unsuccessful trials.
2. **Counterexample:** a concrete violation of a claimed invariant or condition.
3. **Budget exhaustion:** search stopped without proof of impossibility.
4. **Heuristic pruning:** a policy decision to defer exploration.
5. **Proven infeasibility:** a sound argument or certificate under specified assumptions.
6. **Safety prohibition:** a policy constraint independent of mathematical feasibility.

These categories must not be collapsed into a universal No Branch flag.

**Reactivation** may be considered after a changed assumption, state, tool capability, evidence set, or policy. Safety prohibitions require authorization to change; a higher heuristic score is not sufficient. Reactivation itself is a new auditable learning event, not retroactive deletion of the prior failure.

## 12. Directional Relay and Method Attractors

An agent can transmit a successful *structural pattern* without transmitting a complete solution. Examples include a chess endgame plan, a robot recovery posture, or a scheduling pattern that tends to reduce fleet count under particular constraints.

A Method Attractor package should state:

- Target structural properties and their observable features.
- Context and adversarial assumptions.
- Known counterexamples and misleading similarities.
- Directional scoring features, uncertainty, and computational cost.
- Non-monotonicity allowances and stopping criteria.
- Independent validation needed before operational use.

Directional transfer is a search prior. It is not a proof of convergence, a guarantee of optimality, or a substitute for adversarial analysis. A recipient should be able to compare attractor-guided search with conventional heuristics under equal compute budgets.

## 13. Multi-Agent Roles and Governance

Role separation can reduce correlated errors but does not guarantee independence. An LLM producer and LLM verifier sharing the same model family, prompt context, and hidden assumptions may fail in correlated ways.

**Suggested separation:** producer proposes; recipient adapts; verifier runs independent tests or formal checks; curator indexes evidence; governance authority approves high-impact deployment. In small research teams, a single system may perform multiple roles, but experiments must disclose the overlap.

### 13.1 Trust and authority

- A package is untrusted input, including embedded instructions, scripts, links, and metadata.
- Recipient tool access is granted by local policy, never by producer claims.
- Executable methods run in appropriately restricted sandboxes.
- Sensitive source data should be removed or minimized before relay.
- Authorization, intellectual-property restrictions, and licensing must be respected.
- A producer's signature establishes origin under a trust model, not safety or correctness.

## 14. Conflict, Fork, and Merge Semantics

Two agents may submit incompatible methods for the same goal. A registry should retain both as competing hypotheses until evidence supports a scoped decision. Conflict types include:

- Incompatible preconditions or postconditions.
- Different cost–quality tradeoffs.
- Contradictory validation outcomes on different distributions.
- Version incompatibility and semantic drift.
- Different safety or policy scopes.

A merge requires explicit reconciliation, new version identifiers, and revalidation. Do not silently average contradictory rules or overwrite losing evidence. Maintain an `unresolved_conflict` state when comparison is inconclusive.

## 15. Method Promotion and Revocation

Suggested evidence states:

`proposed → structurally_conformant → locally_validated → transfer_validated → learning_delta_supported`

An additional `safety_authorized` attribute is independent of these states. A method can be accurate but unauthorized. A method can be safe under narrow conditions yet not demonstrate learning advantage.

Promotion gates should require the evidence appropriate to the claim. Regression, discovered counterexamples, revoked authorization, or invalid provenance may trigger demotion or revocation. Relay recipients should receive actionable notices when they rely on affected versions.

## 16. Quantifying Collective Method Learning

Measure **both benefits and costs**:

| Metric | Definition / observation | Caveat |
|---|---|---|
| Recipient task success | Meets prespecified acceptance tests | Not learning by itself |
| Transfer success | Reused method on held-out target tasks | Needs matched controls |
| Adaptation cost | Tokens, wall time, compute, human review, tests | Must include verification |
| Trials to success | Number of attempts before valid solution | Sensitive to search policy |
| Negative transfer rate | Transfer harms vs matched control | Requires adverse-case reporting |
| Invariant violation rate | Failures of specified obligations | Depends on test coverage |
| Method reuse depth | Number and diversity of subsequent tasks | High reuse can still be poor |
| Evidence portability | Independent reproduction by recipients | Environment-dependent |
| Learning delta | Future-task improvement attributable to retained method evidence | Strongest claim; difficult to isolate |
| Relay overhead | Packaging, storage, communication, revalidation | Can erase gross gains |

An illustrative net-benefit accounting is:

$$
\Delta U_{\mathrm{net}} = (U_{\mathrm{CMR}} - U_{\mathrm{control}}) - \lambda_C(C_{\mathrm{CMR}} - C_{\mathrm{control}}) - \lambda_R(R_{\mathrm{CMR}} - R_{\mathrm{control}}),
$$

where utility, cost, and risk are predeclared and normalized appropriately. The weights are domain- and policy-specific, not universal constants. Report raw components as well as any aggregate score.

## 17. Experimental Design: Strong Baselines

A credible CMR study should compare at least:

- **B0 — Independent agent:** no cross-task memory or relay.
- **B1 — Unstructured messages:** producer shares natural-language advice or traces.
- **B2 — Retrieval memory:** recipient retrieves documents and examples without MTU structure.
- **B3 — LLM + tools/tests:** strong tool-using recipient with ordinary test feedback.
- **B4 — Structured method registry:** MTU retrieval without MTR-aware adaptation.
- **B5 — Full CMR:** MTU + MTR + localization + recipient validation + ledger.
- **B6 — CMR ablations:** remove NKR, DTR, independent verifier, or provenance one at a time.
- **B7 — Domain-specific strong solver:** when relevant, e.g., CP-SAT/OR-Tools for scheduling, established chess engines, or verified controllers.

Use equal or explicitly cost-normalized budgets, matched model families and tool access, and prespecified stopping rules. If the full system gets more computation or human help, disclose the asymmetry and avoid causal overclaims.

## 18. Data Partitioning and Leakage Control

Separate at least four sets:

1. **Source tasks:** method discovery and producer-side extraction.
2. **Development targets:** interface design, tuning, and debugging.
3. **Held-out recipient targets:** method transfer evaluation.
4. **Future-task stream:** test durable learning and repeated relay.

Split by **task family, environment, constraints, and provenance**, not merely random examples when near-duplicate leakage is likely. Freeze the test protocol before evaluation. Log all accesses to hidden target outcomes. Prevent the recipient from retrieving target answers through registry metadata or producer traces.

For LLM agents, pretraining contamination cannot be ruled out by a simple holdout; use newly generated task variants, controlled synthetic environments, and explicit limitations.

## 19. Statistical and Causal Rigor

Recommended practice:

- Predeclare primary and secondary endpoints.
- Use paired tasks and common random seeds where meaningful.
- Repeat across task families, agent pairings, and environment perturbations.
- Report confidence intervals and effect sizes, not only point estimates.
- Analyze failures and negative transfer, not just success stories.
- Correct for multiple comparisons or identify exploratory findings.
- Distinguish adaptation effects from extra compute, retrieval, or test coverage.
- Track producer–recipient correlations and dependence between repeated trials.

No universal sample size is prescribed; power analysis should use pilot variance and the smallest practically meaningful effect. Claims must be limited to the populations and conditions actually tested.

## 20. Case Study A — AI Coding Relay

**Source:** Agent P successfully migrates a synchronous operation into a cancellable, retry-safe job API.  
**Recipient:** Agent R must adapt the method to a different language, state store, and concurrency model.

**Relay contents:** MTU for request identity and state transitions, invariants for idempotent effects, test suite references, producer NKR for duplicate delivery races, and MTR for unknown target transaction semantics.

**Recipient protocol:** inspect API contracts; localize the identity key and commit operation; generate target-specific implementation; run concurrency, crash, cancellation, and retry tests; compare with an LLM+tools baseline.

**Failure criterion:** code compiles but duplicate effects occur under retries.  
**Transfer success criterion:** independently tested invariants hold on unseen target tasks.  
**Learning criterion:** a later unrelated migration family improves because the recipient retained validated MTU/MTR evidence, not merely copied the first solution.

## 21. Case Study B — Robot Recovery Relay

**Source:** A simulated robot learns a recoverable fall-to-stand sequence.  
**Recipient:** Different morphology, friction, sensor noise, or actuator limits.

Relay a multi-scale MTU (contact phases, stability constraints, recovery options), not only a motion trajectory. Recipient re-estimates reachable sets and safety boundaries. Distinguish recoverable states from irreversible failures under specified resources. Use simulation before physical execution; hardware tests require approved safety controls.

**Important:** an action successful on one morphology may violate torque, balance, or collision limits on another. Recipient-side verification is mandatory. Compare against conventional control transfer and reinforcement-learning baselines.

## 22. Case Study C — Chess and Strategy Relay

**Source:** A method package captures an evidence-scoped successful positional pattern.  
**Recipient:** A distinct position with similar strategic structure but different tactics and adversarial responses.

Relay structural features, candidate plans, counterexamples, and evaluation assumptions. The recipient may use DTR-guided search but must test tactical soundness against a strong engine or exact endgame tablebase where applicable. Avoid treating superficial board similarity as transfer success.

**Measure:** move quality, search cost, blunder rate, and generalization to unseen positions; compare against engine search and pattern-retrieval controls. The presence of an attractive strategic analogy does not certify a winning line.

## 23. Case Study D — Beam Boundary-Condition Relay

**Source:** An Euler–Bernoulli beam-solving MTU under simply supported conditions.  
**Recipient:** Cantilever or propped-cantilever constraints.

Relay the shared governing physics and symbolic workflow, while exposing boundary conditions as a transformation residual. Independently check equilibrium, dimensional consistency, boundary conditions, and reference solutions or numerical discretization. In a propped-cantilever setting, support reaction compatibility may require additional reasoning; blindly copying source integration constants is invalid.

**Learning test:** after adapting one boundary-condition family, can the recipient more efficiently adapt to another unseen support configuration than a matched solver/LLM baseline?

## 24. Case Study E — Scheduling Method Relay

**Source:** An agent discovers a useful vehicle-routing or school-bus scheduling heuristic.  
**Recipient:** Different capacities, travel-time matrices, time windows, accessibility constraints, or fleet objectives.

Relay hard constraints, objective hierarchy, solution construction method, repair operators, and negative knowledge. Recipients should verify feasibility independently and compare solution quality with mature optimization solvers. A feasible schedule is not necessarily optimal; a heuristic's success on one instance does not guarantee transfer to another.

**Collective scenario:** multiple agents propose complementary repair operators. The curator records provenance, while a verifier checks their composition. Measure fleet size, total travel, rider time, feasibility, compute cost, and negative transfer across held-out instances.

## 25. Proposed Conformance Requirements

The following are **proposed CMR requirements**, not assertions of implementation. `MUST` denotes an obligation for a system claiming the corresponding CMR conformance profile.

### Profile CMR-P0 — Relay Integrity

- **CMR-001:** Every relay package MUST have a unique identifier and declared schema version.
- **CMR-002:** Every method MUST identify a stable MTU ID and exact version.
- **CMR-003:** The package MUST state preconditions, invariants, and output obligations, or explicitly mark unknown fields.
- **CMR-004:** Provenance MUST identify producer, source context, and derivation evidence references.
- **CMR-005:** The recipient MUST check package integrity and local authorization before execution.
- **CMR-006:** The recipient MUST distinguish unknown evidence from failed evidence.

### Profile CMR-P1 — Recipient Transfer

- **CMR-007:** Recipient localization MUST record source–target mappings and unresolved assumptions.
- **CMR-008:** Applicability, transformation, and validation residuals MUST be tracked separately.
- **CMR-009:** Any adapted MTU MUST receive a new version or derivation identifier.
- **CMR-010:** Recipient validation MUST test applicable invariants in the target environment.
- **CMR-011:** A source-side pass MUST NOT be presented as recipient-side validation.
- **CMR-012:** Unsupported transfer claims MUST remain explicitly provisional.

### Profile CMR-P2 — Collective Evidence

- **CMR-013:** Validation events MUST link to exact method and task-context versions.
- **CMR-014:** Independent evaluation status MUST be declared, including evaluator overlap.
- **CMR-015:** Negative knowledge MUST preserve failure category, scope, and evidence.
- **CMR-016:** No Branch MUST distinguish proven infeasibility from heuristic pruning and exhausted budget.
- **CMR-017:** Reactivation MUST record a triggering context change and authorization checks.
- **CMR-018:** Contradictory evidence MUST NOT be silently deleted or overwritten.

### Profile CMR-P3 — Learning Delta

- **CMR-019:** Claims of learning improvement MUST use held-out future tasks.
- **CMR-020:** Experiments MUST report strong baselines and material budget differences.
- **CMR-021:** Transfer benefits MUST include representation, communication, adaptation, and validation costs.
- **CMR-022:** Negative-transfer and regression outcomes MUST be reported.
- **CMR-023:** Causal attribution MUST distinguish structured method relay from generic memory and extra compute.
- **CMR-024:** The evidence level MUST match the strength of any published claim.

### Profile CMR-P4 — Governance and Reuse

- **CMR-025:** Recipient tool privileges MUST be enforced independently of relay content.
- **CMR-026:** Sensitive or restricted information MUST be governed by applicable policy before transmission.
- **CMR-027:** Version changes affecting invariants MUST trigger dependency impact analysis.
- **CMR-028:** Revocation or demotion MUST preserve an audit trail and notify known dependent consumers where feasible.
- **CMR-029:** Safety authorization MUST remain distinct from method accuracy and transfer performance.
- **CMR-030:** Every released method package MUST disclose known leftovers and revalidation conditions.

## 26. Example Conformance Fixtures

| Fixture | Input | Expected behavior | Requirement |
|---|---|---|---|
| F-01 | Package lacks schema version | Reject as nonconformant | CMR-001 |
| F-02 | Producer pass; recipient environment changed | Mark target validation open | CMR-010–011 |
| F-03 | MTU with unspecified invariant | Explicitly mark unknown; block claims needing it | CMR-003, 012 |
| F-04 | NKR says “failed once” | Preserve observed-failure scope; no universal No Branch | CMR-015–016 |
| F-05 | Reactivation requested after new tool appears | Reassess assumptions and policy; append event | CMR-017 |
| F-06 | New method version conflicts with old proof | Retain both; flag conflict and revalidate | CMR-018, 027 |
| F-07 | Relay improves success but doubles cost | Report both utility and cost; do not claim unqualified win | CMR-021 |
| F-08 | Hidden task solution embedded in producer notes | Detect leakage and invalidate affected comparison | CMR-019, 023 |
| F-09 | Unsigned code requests elevated tool permissions | Enforce recipient local policy; deny unauthorized action | CMR-005, 025 |
| F-10 | Method revoked after new counterexample | Record demotion and downstream notice | CMR-028 |
| F-11 | Independent verifier uses same prompt and model | Disclose correlated verification risk | CMR-014 |
| F-12 | Safety-critical method passes task tests but lacks approval | Block deployment, retain experimental evidence | CMR-029 |

Conformance tests are necessary process checks; passing them does not establish the utility of the underlying method.

## 27. Testable Hypotheses

Each hypothesis below is **unverified** and must be evaluated against a prespecified baseline.

- **H1 — Transfer efficiency:** CMR reduces recipient adaptation cost on held-out related tasks compared with unstructured message relay.
- **H2 — Robustness:** Explicit MTR tracking reduces silent invariant violations relative to MTU-only retrieval.
- **H3 — Cross-agent portability:** A validated MTU retains measurable utility across heterogeneous agent implementations.
- **H4 — Negative knowledge:** Scoped NKR relay reduces repeated failed trials without increasing false pruning beyond an agreed threshold.
- **H5 — Reactivation:** Conditional reactivation recovers useful branches more effectively than permanent No Branch labels.
- **H6 — Composition:** Verified MTU composition yields more reliable multi-step solutions than unverified composition under equal budgets.
- **H7 — Strategy relay:** Attractor/DTR guidance improves search efficiency on selected unfamiliar tasks without unacceptable tactical or constraint violations.
- **H8 — Evidence quality:** Independent recipient-side verification improves calibration of transfer claims.
- **H9 — Collective accumulation:** A versioned shared registry yields positive future-task learning delta over a matched generic-memory control.
- **H10 — Governance:** Provenance and revocation protocols reduce persistence of known-invalid methods in recipient deployments.
- **H11 — Boundary learning:** Adaptive method segmentation improves reuse on tasks with changed state–constraint boundaries compared with fixed MTU granularity.
- **H12 — Net benefit:** For at least one prespecified task distribution, cumulative transfer gains exceed total relay overhead.

A null or negative result is informative. For example, if a strong LLM+tools system matches CMR at lower cost, the experiment narrows the conditions under which explicit method relay is justified.

## 28. Validation Roadmap

**Phase 0 — Specification-only:** implement schema validation, immutable event references, deterministic fixtures, and a minimal registry. Do not claim method learning.

**Phase 1 — Controlled single-domain transfer:** AI coding with generated API variants and independently executed tests. Establish baselines and leakage controls.

**Phase 2 — Heterogeneous recipient tests:** vary languages, tools, agent architectures, and resource budgets. Evaluate MTU and MTR portability.

**Phase 3 — Negative knowledge and reactivation:** inject scoped failures, changed constraints, and counterexamples. Measure false-pruning rates and recovery.

**Phase 4 — Multi-agent composition:** permit method forks, merges, conflicts, and relay-back. Test provenance and validation across lineages.

**Phase 5 — Cross-domain stress tests:** scheduling, chess/endgames, beam constraints, and robot simulation. Treat domain-specific baselines as first-class controls.

**Phase 6 — Longitudinal learning:** use a frozen future-task stream, measure durable delta after repeated relays, include all overhead, and publish failures.

Advance only when preceding gates provide sufficient evidence for the next claim. A demonstration should not be promoted to a broad generalization claim merely because it is visually persuasive.

## 29. Claim–Evidence Register

| Claim ID | Proposed claim | Current status | Required evidence |
|---|---|---|---|
| CMR-C01 | MTUs can be packaged with explicit assumptions and provenance | Design proposal | Schema implementation + conformance fixtures |
| CMR-C02 | Recipients can localize and adapt MTUs | Untested hypothesis | Held-out recipient tasks + independent checks |
| CMR-C03 | MTR improves transfer reliability | Untested hypothesis | Ablation vs MTU-only |
| CMR-C04 | Negative knowledge reduces wasted exploration | Untested hypothesis | Failure/recovery experiments and false-pruning analysis |
| CMR-C05 | Directional relay improves method search | Untested hypothesis | Matched-budget search comparison |
| CMR-C06 | Multi-agent relay produces durable learning delta | Untested hypothesis | Longitudinal controlled evaluation |
| CMR-C07 | CMR is more cost-effective than strong alternatives | Untested, distribution-dependent | End-to-end net-cost and quality comparison |
| CMR-C08 | CMR supports safe operational deployment | Not established | Domain-specific safety case, authorization, monitoring |

## 30. Failure Modes and Explicit Leftovers

**Representation failure:** MTU hides an essential assumption, omits a state variable, or captures only superficial steps.  
**Localization failure:** semantic labels match while causal or physical constraints differ.  
**Validation failure:** producer and verifier share the same blind spot; tests miss a rare race or hazard.  
**Negative-transfer failure:** a compelling precedent causes overconfident adoption.  
**Governance failure:** provenance is forged, permissions are overbroad, or sensitive data leaks.  
**Registry failure:** stale versions remain discoverable without warnings.  
**Optimization failure:** relay overhead exceeds task-level benefits.  
**Collective failure:** correlated agents amplify an error through repeated relay.

**Unresolved research issues:**

1. Canonical cross-language semantics for MTU transformations.
2. Reliable estimation of method applicability under distribution shift.
3. Scalable, privacy-preserving evidence exchange.
4. Trust and reputation without circular self-validation.
5. Efficient invalidation of downstream method compositions.
6. Automated distinction between reusable method and memorized task answer.
7. Formal semantics for negative knowledge and reactivation across domains.
8. Attribution of long-horizon learning delta under changing agent models.
9. Cost-effective independent verification for complex real-world tasks.
10. Conditions under which parameter updates outperform explicit relay.

These leftovers are not defects to conceal. They define the research frontier and delimit the present proposal.

## 31. Interfaces to the SI Research Ecosystem

- **SIF:** architectural home for localization, scoring, control, and relay interfaces.
- **UTN:** semantic and role alignment between source and recipient contexts.
- **OCSRE / WE-SIO:** object-native representation, differential reasoning, and local evidence updates.
- **CDE:** constrained generation and evolution of method candidates, with explicit search controls.
- **AQSI:** questions generated from unresolved transfer residuals and failed assumptions.
- **SSICR / Chess-SSIL:** strategy-level method selection and competitive evaluation.
- **UIERU / Relay:** compositional, cross-agent transfer and evolution interfaces.
- **SCI-CON:** conceptual questions about subject boundaries, self-modeling, and agency; CMR does **not** establish consciousness or require it.

These are conceptual interface opportunities, not claims that all components are already interoperable or empirically validated.

## 32. Suggested Repository Integration

**Primary location:** `extensions/EXT-005-Collective-Method-Relay.md`.

Suggested cross-links:

- `research/MET-008-Method-Learning-Loop-and-Relay.md` — learning-loop semantics.
- `specifications/SPEC-001-Method-Transfer-Unit-IR.md` — MTU representation.
- `specifications/SPEC-002-Method-Transfer-Residual.md` — residual categories.
- `specifications/SPEC-003-Method-Relation-and-Localization.md` — localization and MRG.
- `specifications/SPEC-004-Directional-Method-Transfer.md` — DTR and attractors.
- `specifications/SPEC-005-Method-Learning-Loop.md` — ledger and promotion.
- `specifications/SPEC-006-Validation-and-Conformance.md` — validation and claim levels.
- `extensions/EXT-002-Adaptive-Method-Segmentation.md` — evolving MTU boundaries.
- `extensions/EXT-003-Negative-Knowledge-and-Reactivation.md` — NKR and reactivation.
- `extensions/EXT-004-Method-Attractors-and-Strategy.md` — strategy relay.
- `cases/CASE-005-Scheduling-Method-Relay.md` — scheduling application.

## 33. Conclusion

Collective Method Relay proposes a route from isolated problem solving to cumulative, cross-agent **method knowledge**. Its distinguishing requirement is not more elaborate communication, but a closed chain of conditional representation, explicit transfer residuals, independent recipient validation, persistent evidence, and measured improvement on future tasks. The strongest version of the hypothesis remains open: that such structured relay can produce durable learning advantages beyond powerful LLMs, tools, retrieval systems, and domain-specific solvers at comparable total cost. The appropriate next step is therefore an implementable minimal protocol and a falsifiable experimental program, not a declaration of success.

---

## Appendix A — Minimal Relay Acceptance Pseudocode

```python
# Illustrative only; not production-ready or a safety certification.
def accept_relay(package, recipient_task, local_policy, verifier):
    validate_schema_and_integrity(package)
    enforce_local_authorization(package, local_policy)
    candidate, residuals = localize(package.method, recipient_task)
    if residuals.has_unresolved_safety_obligation():
        return record_rejection("unresolved safety obligation", residuals)
    adapted = adapt_with_versioned_delta(candidate, residuals)
    result = verifier.evaluate_independently(adapted, recipient_task)
    append_ledger_event(adapted, result, residuals)
    if not result.meets_prespecified_acceptance:
        record_scoped_negative_knowledge(adapted, result)
        return "not promoted"
    return promote_at_supported_evidence_level(adapted, result)
```

## Appendix B — Example Relay Experiment Matrix

| Domain | Producer–recipient change | Main hazard | Independent oracle | Strong control |
|---|---|---|---|---|
| AI coding | Language/runtime/database | Duplicate side effects | Fault-injection tests | LLM + tools/tests |
| Robot recovery | Morphology/friction | Unsafe trajectory | Simulator + safety checks | Controller transfer / RL |
| Chess | Position/opponent | Tactical refutation | Engine/tablebase | Engine search |
| Beam mechanics | Support conditions | Invalid boundary conditions | Analytic/numerical solver | Conventional solver |
| Scheduling | Fleet/time windows | Constraint violation | Feasibility checker + CP-SAT | OR solver |

## Appendix C — Proposed Relay Report Template

```markdown
# Relay Evaluation Record
- Relay ID / MTU version / recipient version:
- Producer task and data provenance:
- Recipient task and holdout partition:
- Source assumptions and target mapping:
- Open applicability / transformation / validation residuals:
- Negative knowledge consulted:
- Independent evaluator and potential overlap:
- Tests and invariant checks:
- Baselines and budget parity:
- Task success / transfer success / future learning delta:
- Full costs, uncertainty, and negative-transfer cases:
- Promotion status, revalidation triggers, and explicit leftovers:
```

## References and Related Research Directions

This extension is a research design rather than a systematic literature review. Empirical implementations should benchmark against relevant work on hierarchical reinforcement learning and options, program synthesis and software component reuse, transfer learning, case-based reasoning, multi-agent coordination, retrieval-augmented generation, distributed provenance, formal verification, causal evaluation, and operations research. The MET repository documents listed above are conceptual companion artifacts; their existence does not substitute for external experimental evidence.

**License intent:** Apache-2.0, subject to the repository's actual license file and applicable third-party rights.
