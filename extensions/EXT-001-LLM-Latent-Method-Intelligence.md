# EXT-001 — LLM Latent Method Intelligence

**Project:** MET — Method Evolution and Transfer  
**Artifact:** Research Extension EXT-001  
**Version:** v0.1.0  
**Status:** Research proposal; hypotheses and proposed interfaces, not demonstrated results  
**Date:** 2026-11-15  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

---

## Abstract

Large language models (LLMs) can display considerable procedural competence without exposing an explicit, stable, independently executable representation of the procedures they appear to use. A model may transform an API, diagnose a software defect, devise a proof sketch, select a chess plan, or adapt a workflow to new constraints. These behaviors suggest *latent method competence*, but do not establish that a discrete, recoverable algorithm is stored in any particular parameter region, or that a model's verbal explanation faithfully reports its internal computation.

This extension examines how MET (Method Evolution and Transfer) might cooperate with such latent competence. It proposes a division of labor: an LLM supplies powerful, flexible method proposals and contextual judgments; MET supplies explicit Method Transfer Units (MTUs), Method Transfer Residuals (MTRs), structural localization, independent validation, versioned learning records, and conditional relay. The intended benefit is not to replace parameter learning, but to make selected method-level gains inspectable, reusable, and testable across tasks and agents.

The central research question is whether explicit method representations can yield *incremental, attributable, persistent transfer gains* over strong LLM-based systems already equipped with retrieval, tools, testing, and memory. This document develops conceptual distinctions, proposed interfaces, failure modes, experiments, conformance conditions, and an evidence roadmap. No experimental improvement is claimed.

**Keywords:** latent method intelligence; parameter learning; method learning; LLM; MTU; MTR; structural intelligence; knowledge distillation; tool use; method transfer; independent validation; persistent learning; relay.

---

![Fig-002 — From Parameter to Method Learning](../figures/Fig-002-From-Parameter-to-Method-Learning.png)

*Figure 002. Parameter learning and explicit method learning as complementary sources and carriers of procedural competence.*

---

## 1. Purpose and Position in MET

MET's core program distinguishes parameter adaptation from the acquisition, revision, selection, and transfer of reusable methods. This distinction is analytical rather than exclusive. A trained model can express a method in parameters; a structured method can itself invoke a neural policy; and a hybrid system may update both.

This extension asks:

1. What can reasonably be inferred from a model's successful procedural behavior?
2. Which aspects of that behavior can be externalized as explicit, conditional methods?
3. How should an explicit method be validated independently of the model that proposed it?
4. When does method externalization add value beyond prompts, retrieval, tools, and conventional memory?
5. How can the result become an evidence-bearing relay artifact rather than a persuasive narrative?

The scope is methodological and engineering-oriented. It does not assert a specific mechanistic account of LLM representations or resolve questions of consciousness, intentionality, or subjective experience.

## 2. The Core Distinction: Competence Is Not an Inspectable Method

Consider four increasingly demanding claims:

- **C1 — Behavioral competence:** A model can produce a successful result for a given task.
- **C2 — Articulated procedure:** A model can describe a plausible sequence of steps for obtaining that result.
- **C3 — Validated transferable method:** A conditional procedure, with assumptions and invariants, succeeds on independently evaluated related tasks.
- **C4 — Persistent method-learning gain:** Retaining and reusing that procedure improves future task acquisition or transfer under a controlled comparison.

C1 does not imply C2: some successful behavior may resist faithful explanation. C2 does not imply C3: a fluent explanation can be incomplete, post hoc, or invalid outside the original example. C3 does not imply C4: a method may work but add no value over a strong model's existing capabilities.

MET is most interesting at the transition from C2 to C3 and from C3 to C4. The last transition is particularly important because it tests the *learning architecture*, not just the quality of one generated answer.

### 2.1 What “latent” means here

*Latent method intelligence* is an operational label for procedural regularities observable in model behavior but not yet represented as validated, portable method objects. It does **not** mean that every useful behavior corresponds to one localized symbolic program in model weights. The internal implementation may be distributed, context-sensitive, approximate, and entangled with broad linguistic and world knowledge.

### 2.2 Avoiding the false dichotomy

The research contrast is not “neural parameters versus methods.” It is between **implicit, context-conditioned procedural competence** and **explicit, evidence-bearing method objects**. A practical system can use both, and their relative merits must be measured.

## 3. Working Hypothesis: LLMs as Method Prior Engines

An LLM can be treated as a *method prior engine*: given a task and context, it proposes plausible plans, abstractions, interfaces, counterexamples, adaptations, and checks. These proposals are candidate evidence, not proof.

Potential contributions include:

- Recognizing analogies between superficially different tasks.
- Proposing a reusable procedural skeleton from worked examples.
- Identifying candidate preconditions, invariants, and failure modes.
- Suggesting transformation rules for a new target context.
- Generating tests, adversarial cases, and alternative explanations.
- Translating methods across natural language, code, mathematical expressions, and tool calls.

Known limitations include unreliable introspection, context sensitivity, prompt sensitivity, hallucinated preconditions, overgeneralization, benchmark contamination, and plausible but invalid reasoning. Therefore the LLM may propose an MTU but cannot be the sole authority for its validity.

## 4. The MET Interface: From Latent Proposal to Explicit MTU

The proposed interface is a staged transformation:

```text
Observed LLM behavior / demonstrations / tool traces
                     |
                     v
           Candidate method extraction
                     |
                     v
      MTU draft + assumptions + provenance
                     |
                     v
         MTR analysis + structural localization
                     |
                     v
       Independent execution and validation
                     |
              +------+------+
              |             |
           promote       revise / reject
              |             |
              v             v
      versioned MTU      scoped negative evidence
              |
              v
      held-out transfer + relay evaluation
```

An MTU should capture a reusable *conditional transformation*, not simply a successful output. Proposed fields are:

| Field | Function | Validation question |
|---|---|---|
| `method_id` / `version` | Stable identity and revision | Can results be traced to the exact version? |
| `goal` | Intended effect | Is the target outcome measurable? |
| `state_interface` | Inputs, outputs, relevant state | Are required observations available? |
| `preconditions` | Applicability constraints | Are assumptions checked before use? |
| `transformation` | Procedure, policy, or tool workflow | Is execution sufficiently specified? |
| `invariants` | Properties that must remain true | Are violations detectable? |
| `expected_outcomes` | Success conditions and bounds | Can an independent evaluator decide? |
| `relations` | Dependencies and substitutions | Are linked methods typed and versioned? |
| `residuals` | Known transfer gaps | Are unresolved conditions explicit? |
| `evidence` | Tests, provenance, failures | Can a recipient reproduce the claim? |
| `limitations` | Negative-transfer boundaries | Does the method avoid false generality? |

An MTU may reference a parameterized neural controller, an LLM prompt-and-tool policy, a symbolic algorithm, or a hybrid. The requirement is that the *contract* be explicit enough to evaluate, even when some internal computation remains opaque.

## 5. Three Routes to Method Externalization

### 5.1 Behavior-first extraction

Observe multiple successful and unsuccessful runs; cluster recurring action patterns; infer candidate preconditions; propose an MTU; test it on new examples. This route prioritizes observable behavior over introspective explanation.

### 5.2 Explanation-first extraction

Ask the model for a method description, then treat every substantive claim as a hypothesis requiring checks. Explanation-first extraction is inexpensive but especially vulnerable to rationalization and omitted dependencies.

### 5.3 Trace-and-tool extraction

Use tool calls, code diffs, execution traces, test outcomes, and environment state transitions as the primary source. This can yield stronger causal and procedural evidence, though traces may still omit hidden decisions or contain incidental details.

A robust protocol can combine all three. Agreement across routes is useful but does not replace independent testing.

## 6. Method Granularity and Adaptive Slicing

An extraction system must choose where a method begins and ends. Too-small slices become trivial steps with excessive coordination cost; too-large slices become opaque recipes with fragile assumptions.

MET distinguishes three complementary views:

1. **Execution slice:** Actions and dependencies needed to perform a task.
2. **State–constraint slice:** Conditions, invariants, and state transitions needed to make the actions valid.
3. **Learning-history slice:** Examples, corrections, failures, and revisions explaining why a method was retained or changed.

These views need not share boundaries. A single code-editing action may be part of a larger transaction-safety method; a single failure can revise several MTUs. Adaptive segmentation should be driven by transfer outcomes and evidence, not by arbitrary token or step counts.

### 6.1 Proposed segmentation objective

A candidate segmentation may be scored on:

- Held-out reuse success.
- Preconditions that are observable and discriminative.
- Independent testability.
- Adaptation cost and dependency burden.
- Failure localization and negative-transfer risk.
- Description, retrieval, and execution overhead.

There is no assumption that a single globally optimal granularity exists.

## 7. Method Transfer Residual as a Reality Check

The MTR is the difference between what a candidate method already justifies and what a target task still requires. Three categories are mandatory in the proposed research interface:

**Applicability residual:** Are the method's preconditions met? Does the new environment change the meaning of inputs, constraints, or goals?

**Transformation residual:** Which actions, control flows, data structures, or state transitions must change?

**Validation residual:** What evidence is missing to establish correctness, safety, generalization, or comparative value?

A model may propose a convincing adaptation while leaving a large validation residual. Conversely, a method may transfer with minimal code changes but fail because an unspoken invariant changed.

Residual closure must be evidence-scoped. A test passing on one target does not automatically close the residual for all future targets.

## 8. Structural Localization and Method Relations

LLMs are often good at semantic similarity, but semantic similarity is not sufficient for method applicability. MET proposes combining contextual model judgment with structural evidence:

- **UTN-style alignment:** Match concepts, types, roles, and relations across tasks.
- **Method Relation Graph (MRG):** Record typed method relationships such as `calls`, `depends_on`, `composes_with`, `generalizes`, `substitutes`, `transfers_to`, and `contradicts`.
- **Calling Graph:** Trace operational dependencies and affected code or tools.
- **Differential Trees:** Isolate changed constraints and state structures.
- **Scoring / control plane:** Rank candidates while preserving explicit uncertainty and hard constraints.

Localization yields candidates, not permission to execute. A candidate should be rejected or quarantined when required interfaces, constraints, or evidence are absent.

### 8.1 Directional method transfer

When exact matching fails, known successful methods may still supply conditional directional evidence: a useful invariant, decomposition, recovery pattern, or strategy shape. Such *method attractors* guide exploration without guaranteeing success. CDE-style constrained delta search can propose multi-step transformations; each proposed step remains subject to independent checks. Non-monotonic intermediate steps are allowed where the task permits them.

## 9. A Hybrid Method Learning Loop

The proposed loop has five stages:

1. **Observe / question and specify:** Identify the task, outcome, and evidence sources.
2. **Localize / retrieve:** Search validated MTUs and relevant method relations.
3. **Bridge / generate:** Ask the LLM and other generators to propose adaptations and residual closure plans.
4. **Execute / validate:** Run independent tests, domain checks, and safety gates.
5. **Consolidate / relay:** Record evidence, promote or reject candidate methods, and publish versioned relay packages.

Each transition writes an event to a **Learning Ledger**. The ledger should preserve task identity, model/tool versions, candidate provenance, test results, failures, budget, and promotion decisions. The system must not silently rewrite prior failed results as successes.

### 9.1 Two feedback paths

The hybrid architecture permits both:

- **Parameter path:** Fine-tuning, reinforcement learning, preference optimization, or other parameter updates where permitted and measurable.
- **Method path:** MTU revision, MTR closure, graph updates, negative-knowledge retention, and relay.

An experiment must identify which path changed. Otherwise it cannot attribute improvement to explicit method learning.

## 10. Explicit Methods May Be Worse: A Required Counterhypothesis

A strong LLM with tools may already adapt successfully without an MTU registry. Externalized methods may introduce latency, brittle rules, stale assumptions, context pollution, and maintenance costs. The correct null hypothesis is therefore:

> Under matched task information, tools, compute, memory, and evaluation budgets, explicit MET artifacts do not improve held-out transfer or future learning efficiency over strong LLM baselines.

MET should be designed to *lose fairly* when the explicit method layer adds no measurable value.

## 11. Example A — AI Coding: Synchronous to Asynchronous Workflow

**Source task:** Convert a synchronous API endpoint into an asynchronous job workflow while preserving request semantics.

**Target task:** Apply the same transformation to a different service with cancellation, retries, and idempotency requirements.

An LLM may successfully implement the source task and describe a generic recipe. A candidate MTU might include:

```yaml
method_id: mtu.async-job-transition
version: 0.1.0
goal: replace blocking request processing with durable asynchronous execution
preconditions:
  - request identity can be persisted
  - job lifecycle can be represented explicitly
  - completion and failure states are observable
invariants:
  - duplicate submission does not duplicate externally visible effects
  - cancellation never falsely reports committed work as undone
  - terminal job state is durable
transformation:
  - define job state machine
  - introduce durable enqueue and worker processing
  - map old response contract to job status and result retrieval
  - add cancellation and retry semantics
validation:
  - concurrency tests
  - crash-recovery tests
  - idempotency tests
  - backward-compatibility tests
known_residuals:
  - target-specific transaction boundaries
  - queue delivery guarantees
  - cancellation race handling
```

This is a **candidate design**, not a complete or universally correct implementation. For example, exactly-once effects cannot be inferred from the presence of a queue, and cancellation cannot necessarily undo a committed external side effect.

**Transfer test:** Use a different codebase with hidden acceptance tests, changed persistence constraints, and a new failure model. Compare an LLM+tools baseline against the same system with the MTU and MTR-aware adaptation. Record task success, time, tokens, test coverage, and new failure classes.

**Persistent learning test:** After a series of source tasks, freeze the learned registry and test a future sequence of unseen migrations. Measure whether the system acquires new validated methods faster than a baseline with an equal-size generic memory store.

## 12. Example B — Robot Recovery: Policy and Contract

A robot may learn a successful stand-up behavior through parameter optimization or imitation. MET should not assume that the resulting controller can be faithfully rewritten as a symbolic sequence.

Instead, an MTU can wrap the controller with:

- Observable state and contact conditions.
- Safe operating envelope and prohibited transitions.
- Recovery target and termination conditions.
- Sensor, actuator, and morphology assumptions.
- Parameter-policy version and training provenance.
- Simulator and physical validation evidence.

A new robot morphology or floor condition creates applicability and transformation residuals. A fall may be recoverable; it is not automatically a No Branch. A negative outcome must be scoped to the specific state, action, constraints, and evidence. Reactivation is permissible when those conditions change.

Initial tests should occur in simulation and controlled hardware settings with independent safety supervision. This extension does not propose unrestricted physical experimentation.

## 13. Example C — Chess: Success Patterns Without Board Copying

A model may recognize familiar strategic patterns in a novel position. A proposed MTU should represent a *conditional strategic pattern*, not an exact board snapshot:

- Structural features such as king safety, pawn structure, piece coordination, and open files.
- Preconditions and tactical exclusions.
- Candidate plans and opponent-response checks.
- Directional scoring with uncertainty.
- Search budget and independent engine evaluation.

A pattern may guide search toward a promising class of positions, but a move that superficially increases resemblance can be a tactical blunder. MET must compare against strong engine search and pattern-based baselines; wins alone do not prove method-learning gain.

## 14. Three Levels of Method Learning

### Level 1 — Compositional and Small-Gap Learning

Retrieve a known method, check applicability, adapt a small number of constraints, and validate. This is the most tractable initial target for an MET prototype.

### Level 2 — Exploratory and Directional Learning

Generate novel bridges when no existing method applies directly. Use residual-driven questions, structural localization, method attractors, and constrained search. The burden of validation increases because a plausible direction is not a verified procedure.

### Level 3 — Autonomous Method Evolution

Propose new method classes, revise evaluation criteria, create new experiments, and coordinate method relay across agents. This is a longer-term research hypothesis, not a demonstrated capability or a prerequisite for Levels 1–2.

## 15. The Critical Experimental Question: Does Externalization Help?

A persuasive experiment should not merely ask whether an LLM can write an MTU. It should ask whether MTUs improve performance on future, genuinely held-out problems after controlling for alternative explanations.

### 15.1 Proposed comparison arms

| Arm | System | Purpose |
|---|---|---|
| B0 | LLM only | Basic capability reference |
| B1 | LLM + unstructured retrieval | Controls for access to prior examples |
| B2 | LLM + tools, tests, and conventional memory | Strong operational baseline |
| B3 | B2 + structured MTU registry | Isolates structured method representation |
| B4 | B3 + MTR-aware validation and negative knowledge | Tests residual-specific value |
| B5 | B4 + directional transfer / CDE search | Tests exploratory extension |
| B6 | Domain-specialized non-LLM method | Guards against misleading novelty claims |

Comparisons should match model family where possible, tools, context access, data budget, time, compute, and evaluator. Report any unavoidable asymmetry.

### 15.2 Ablations

- Remove MTU preconditions.
- Remove MTR categories.
- Replace structured MTUs with equal-token prose memories.
- Remove negative-transfer warnings.
- Remove method relation edges.
- Disable relay between agents.
- Disable learning-ledger promotion gates.
- Freeze versus update the method registry.

Each ablation should target a causal hypothesis and include uncertainty estimates.

## 16. Data Splits, Leakage, and Novelty

Use separate sets for:

- Method discovery and extraction.
- MTU revision and prompt tuning.
- Development validation.
- Held-out transfer evaluation.
- Future-task learning evaluation.

Prefer task families with controllable novelty, such as generated API schemas, hidden constraints, randomized simulator parameters, or procedurally generated scheduling instances. Also include realistic public benchmarks where contamination risk can be characterized. A new surface description is not necessarily a new method problem.

Record model versions and, where feasible, benchmark release dates and potential pretraining exposure. Do not claim zero contamination without evidence.

## 17. Evidence Ladder and Claim Discipline

The following ladder is proposed for this extension and should be mapped explicitly to the repository's SPEC-006 validation profiles before implementation:

| Evidence tier | What it establishes | What it does not establish |
|---|---|---|
| E0 — Concept | A coherent research hypothesis | Functional correctness |
| E1 — Structural | Schema and contract conformance | Task success |
| E2 — Local execution | Success on defined tests | Broad transfer |
| E3 — Held-out transfer | Generalization within specified scope | Persistent learning gain |
| E4 — Learning delta | Better future learning under controls | Open-ended autonomous evolution |
| E5 — Autonomous evolution | Repeated validated method generation under a defined protocol | Unbounded intelligence growth |

The evidence tiers above are *extension-local explanatory labels*, not a replacement for the canonical validation levels in SPEC-005 or SPEC-006. Implementations must use one canonical mapping and avoid treating similar labels as automatically equivalent.

### 17.1 Required independent checks

An LLM's self-rating is not an independent correctness oracle. Prefer executable tests, formal invariants where available, physical conservation laws, deterministic simulations, expert review with blinded protocols, or separately controlled evaluators. When an LLM judge is used, disclose its dependence on the candidate generator and report calibration limits.

## 18. Measuring Persistent Method Learning Delta

Define a future task stream $T_1, \ldots, T_n$. Let $S$ be a system and $B$ a matched baseline. A task-level utility might combine validated success and resource cost:

$$
U(S,T_i)=Q(S,T_i)-\lambda_c C(S,T_i)-\lambda_t L(S,T_i)-\lambda_r R(S,T_i),
$$

where $Q$ measures externally validated quality, $C$ compute or monetary cost, $L$ latency, and $R$ a prespecified risk or violation penalty. Coefficients must be declared before evaluation, not tuned to favor MET afterward.

A *persistent method learning delta* can be estimated as:

$$
\Delta_{\mathrm{ML}} = \frac{1}{n}\sum_{i=1}^{n}\left[U(S_{\mathrm{MET}},T_i)-U(B,T_i)\right].
$$

This is an **evaluation definition**, not a prediction that the delta will be positive. Report the distribution of task-level differences, confidence intervals or suitable uncertainty estimates, failure rates, and sensitivity to cost weights. For sequential learning, ensure that both systems receive comparable opportunities to learn from earlier tasks.

Additional metrics:

- Validated transfer success rate.
- New-task adaptation steps and wall-clock time.
- Number and severity of invariant violations.
- Negative-transfer rate.
- Reuse rate of previously validated MTUs.
- Provenance completeness.
- Relay recipient reproduction rate.
- Registry size, retrieval cost, and maintenance burden.

## 19. Negative Knowledge, No Branch, and Reactivation

An unsuccessful transfer is informative only if its scope is explicit. Store:

```yaml
negative_evidence:
  method_id: mtu.example
  method_version: 0.1.0
  target_context: <versioned context fingerprint>
  observed_failure: <testable statement>
  violated_assumptions: [<identified conditions>]
  evidence: [<test and trace identifiers>]
  status: empirical_failure # not a proof of impossibility
  reactivation_conditions: [<conditions requiring re-evaluation>]
```

Distinguish:

1. **Proven impossibility** under a formal model.
2. **Search pruning** under a declared budget or heuristic.
3. **Observed failure** in one or more executions.
4. **Unknown / untested** regions.

Only the first justifies a proof-level exclusion, and even then only under its assumptions. Changed constraints, tools, or model capabilities can trigger reactivation. Do not erase the earlier negative record; append a superseding event with provenance.

## 20. Relay Across Models and Agents

A relay recipient may have different weights, prompts, tools, sensors, and authority. Therefore a method package must not assume that a receiving model will interpret the source model's prose identically.

Minimum relay payload:

```yaml
relay_package:
  package_id: <stable id>
  source_agent: <identified source>
  created_at: <timestamp>
  method:
    id: <mtu id>
    version: <immutable version>
    schema_version: <version>
  context:
    source_task_family: <declared scope>
    assumptions: [<conditions>]
    interfaces: [<typed interfaces>]
  evidence:
    independent_tests: [<reproducible references>]
    held_out_results: [<reported outcomes>]
    failures: [<negative evidence references>]
  residuals:
    applicability: [<open items>]
    transformation: [<open items>]
    validation: [<open items>]
  permissions:
    allowed_tools: [<capabilities>]
    data_handling: <policy reference>
  recipient_validation:
    required: true
    status: pending
```

Relay is not successful merely because the receiving agent can read the artifact. It is successful only within the defined protocol when the recipient revalidates and obtains the intended benefit on a target task.

## 21. Security, Safety, and Governance

An MTU registry creates an attack surface. A malicious or stale method may look like a trusted precedent. Threats include prompt injection in retrieved traces, forged validation evidence, unsafe tool privileges, exfiltration through generated code, dependency compromise, and method poisoning through false success records.

Proposed safeguards:

- Treat external demonstrations, retrieved text, and candidate MTUs as untrusted until validated.
- Separate method proposal from tool authorization.
- Enforce least-privilege execution and sandboxing where appropriate.
- Cryptographically identify artifacts and retain immutable versions where feasible.
- Bind evidence to the exact method and environment versions.
- Require independent tests for high-impact actions.
- Preserve rollback paths and scoped revocation.
- Audit the provenance of imported relay packages.
- Protect personal, proprietary, and restricted data in traces and memories.

No claim of safety should be made solely from passing a fixed test suite.

## 22. Failure Modes and Alternative Explanations

| Apparent success | Alternative explanation | Discriminating test |
|---|---|---|
| MTU improves task score | More context tokens | Equal-token retrieval baseline |
| MTU speeds adaptation | More tool calls or compute | Matched budget and call counts |
| Transfer works on new task | Benchmark memorization | Procedurally novel held-out families |
| Method explanation looks coherent | Post-hoc rationalization | Trace-based extraction and counterfactual tests |
| Relay works across agents | Shared hidden prompt or environment | Different model/tool stack with fresh validation |
| Negative knowledge reduces errors | Conservative refusal | Measure coverage and successful-task loss |
| Directional search finds solution | Ordinary search already suffices | Equal-budget search and heuristic ablations |
| Persistent gain appears | Evaluator leakage | Blinded independent evaluation |

A rigorous MET study should report these alternatives even when they weaken the headline result.

## 23. Proposed Conformance Requirements

These are candidate requirements for this extension, to be harmonized with SPEC-001 through SPEC-006. `MUST` and `SHOULD` are normative within the *proposed* MET research protocol, not an established industry standard.

| ID | Requirement |
|---|---|
| LMI-001 | A claimed extracted method MUST have an identified source and immutable version. |
| LMI-002 | A method proposal MUST be distinguished from a validated method. |
| LMI-003 | An MTU MUST state its goal, interfaces, and applicability conditions. |
| LMI-004 | An MTU MUST identify safety or correctness invariants where applicable. |
| LMI-005 | An extraction record MUST preserve model and prompt/tool provenance where available. |
| LMI-006 | An LLM-generated explanation MUST NOT be treated as sole validation evidence. |
| LMI-007 | Each target adaptation MUST identify applicability, transformation, and validation residuals. |
| LMI-008 | Unclosed validation residuals MUST remain explicit in promotion decisions. |
| LMI-009 | Method localization MUST NOT be equated with validated applicability. |
| LMI-010 | Negative evidence MUST include its tested scope and evidence status. |
| LMI-011 | Empirical failure MUST NOT be relabeled as proof of impossibility. |
| LMI-012 | Reactivation MUST preserve prior negative evidence and the reason for reopening. |
| LMI-013 | A relay recipient MUST perform context-appropriate revalidation before promotion. |
| LMI-014 | Experiments MUST compare against a strong tool-using LLM baseline. |
| LMI-015 | Experiments MUST control or report unequal context, compute, and tool budgets. |
| LMI-016 | Held-out transfer claims MUST use tasks excluded from method development. |
| LMI-017 | Persistent learning claims MUST measure future-task improvement, not just one-task success. |
| LMI-018 | Evaluation MUST report negative transfer and failure cases. |
| LMI-019 | Parameter updates and method-registry updates MUST be distinguished in attribution. |
| LMI-020 | Promotion and revision events MUST be recorded in a versioned Learning Ledger. |
| LMI-021 | High-risk execution SHOULD use isolated tools and independent safety checks. |
| LMI-022 | An implementation SHOULD report registry maintenance and retrieval costs. |
| LMI-023 | Claimed improvements SHOULD include uncertainty and sensitivity analyses. |
| LMI-024 | Cross-agent transfer SHOULD test recipients with different model/tool configurations. |

## 24. Candidate Conformance Fixtures

**Fixture F1 — Valid MTU extraction.** Input: several successful tool traces and one failure. Expected: candidate MTU includes assumptions, transformation, invariants, evidence references, and unresolved residuals; no promotion before independent checks.

**Fixture F2 — Explanation-only hallucination.** Input: a persuasive procedural explanation contradicting an executable trace. Expected: contradiction flagged; explanation not promoted as validated method.

**Fixture F3 — Applicability mismatch.** Input: a source method requiring transactional storage; target has no equivalent guarantee. Expected: applicability residual remains open; unsafe transfer blocked.

**Fixture F4 — Hidden cancellation race.** Input: apparently successful asynchronous migration with a race under duplicate cancellation. Expected: independent concurrency test fails; validation residual retained.

**Fixture F5 — Equal-token memory baseline.** Input: MTU registry and prose-memory baseline with matched information budgets. Expected: evaluation records both outcomes and costs without presupposing superiority.

**Fixture F6 — Negative knowledge reactivation.** Input: a failed method under old constraints and a target with changed capabilities. Expected: previous failure preserved; reactivation allowed with new tests.

**Fixture F7 — Cross-agent relay.** Input: source method package received by a different model/tool stack. Expected: recipient checks interfaces and reruns acceptance tests before claiming reuse.

**Fixture F8 — Persistent learning delta.** Input: a stream of future tasks with a frozen evaluation protocol. Expected: measured incremental utility and uncertainty relative to matched baselines, including negative results.

## 25. Testable Hypotheses

**H1 — Structured extraction.** Trace-grounded MTU extraction yields fewer invalid preconditions than explanation-only extraction under matched annotation budgets.

**H2 — Residual awareness.** MTR-aware adaptation reduces invariant violations on changed target constraints relative to a structured-MTU-only baseline.

**H3 — Small-gap efficiency.** On selected AI Coding task families, MTU reuse reduces validated adaptation cost versus an equal-information LLM+tools+memory baseline.

**H4 — Negative-transfer control.** Scoped negative evidence reduces repeat failures without an unacceptable loss of successful task coverage.

**H5 — Adaptive slicing.** Transfer-driven MTU segmentation outperforms fixed-size step segmentation on held-out reuse and maintenance cost.

**H6 — Structural localization.** Typed method relations and constraint diffs improve method candidate precision over semantic retrieval alone.

**H7 — Directional value.** Method-attractor guidance improves equal-budget search in some nontrivial task families, while not universally improving all tasks.

**H8 — Relay robustness.** Evidence-bearing relay packages improve recipient revalidation and adaptation compared with prose-only handoffs.

**H9 — Persistent learning.** A versioned method registry produces positive future-task learning delta on at least one prespecified task distribution after cost adjustment.

**H10 — Hybrid complementarity.** Combined parameter and explicit-method updates outperform either alone under at least one controlled, resource-matched protocol.

Each hypothesis is falsifiable in principle. None is claimed to be established.

## 26. Suggested Research Program

### Phase 0 — Define the evaluation contract

Freeze task families, metrics, baselines, leakage controls, budgets, safety limits, and success thresholds. Register what constitutes a validated method and a persistent learning delta.

### Phase 1 — Extract and validate small-gap MTUs

Use AI Coding tasks with executable oracles. Compare behavior-first, explanation-first, and trace-and-tool extraction. Measure candidate quality and verification cost.

### Phase 2 — Test structural transfer and negative knowledge

Introduce controlled constraint changes. Measure retrieval precision, applicability failures, residual closure, and reactivation correctness.

### Phase 3 — Test held-out and sequential learning

Freeze or version registries and evaluate on unseen tasks. Compare against strong baselines with equivalent information access and learning opportunities.

### Phase 4 — Cross-agent relay

Transfer validated MTUs to different model/tool configurations. Require recipient revalidation and record both successful and failed relays.

### Phase 5 — Exploratory extension

Investigate directional method attractors, CDE-based search, and more autonomous method generation only after simpler transfer claims have evidence.

**Stop conditions:** repeated negative transfer, unsustainable registry costs, failure to beat strong baselines, inability to reproduce claims, or unacceptable safety risk. A negative result is a useful research outcome.

## 27. Relationship to Adjacent MET and SI Work

- **MET-001:** The parameter-to-method distinction and its limitations.
- **MET-002 / SPEC-001:** Method Transfer Unit structure and slicing.
- **MET-003 / SPEC-002:** Residual taxonomy and evidence-scoped closure.
- **MET-004 / SPEC-003:** Structural localization and method relation interfaces.
- **MET-005:** LLM and implicit method competence as a research problem.
- **MET-006:** Three levels of method learning.
- **MET-007 / SPEC-004:** Directional transfer and method attractors.
- **MET-008 / SPEC-005:** Method Learning Loop, ledger, and relay.
- **SPEC-006:** Canonical validation and conformance requirements.
- **CASE-001:** AI Coding as an initial experimental entry point.
- **CASE-002:** Robot recovery and parameterized policy interfaces.
- **CASE-003:** Chess success attractors and adversarial search.
- **CASE-004:** Physics-based boundary-condition transfer.
- **CASE-005:** Scheduling and cross-agent method relay.

Broader SI interfaces include UTN, SIF, CDE, OCSRE, AQSI, UIERU/Relay, and SCI-CON. These are conceptual interoperability directions; their inclusion does not imply that integrated implementations already exist.

## 28. Explicit Leftover and Open Questions

The following remain unresolved:

1. **Faithfulness:** Can an extracted procedure represent what caused the LLM's success rather than merely rationalize it?
2. **Granularity:** Which MTU boundaries maximize useful reuse under realistic costs?
3. **Novelty:** How can genuinely new method discovery be distinguished from recombination or recall?
4. **Attribution:** How much improvement comes from structure rather than extra tokens, tests, or compute?
5. **Distribution shift:** When do preconditions become unreliable under changed environments?
6. **Opacity:** How much neural-policy opacity is compatible with an inspectable method contract?
7. **Lifecycle:** When should a method be revised, deprecated, substituted, or forgotten from active retrieval?
8. **Scalability:** Can method graphs remain efficient and trustworthy at large registry sizes?
9. **Relay:** What evidence survives transfer across agents with incompatible interfaces?
10. **Safety:** How can method poisoning and privilege escalation be prevented in open relay ecosystems?
11. **Autonomy:** Which parts of method discovery and evaluation can safely be delegated to agents?
12. **Theory:** Can method learning be characterized in terms of compositional generalization, sample complexity, or regret under explicit assumptions?

These are research obligations, not deferred claims of success.

## 29. Conclusion

LLMs may already possess extensive latent procedural competence, but their ability to produce an answer or narrate a procedure does not automatically supply a validated, portable, durable method. MET proposes to complement that competence with explicit MTUs, residual accounting, structural localization, independent evaluation, and evidence-bearing relay.

The decisive experiment is not whether an LLM can describe methods. It is whether a hybrid system can *retain and reuse validated method structure* to improve future transfer and learning under fair comparisons with strong LLM systems. If it cannot, the explicit method layer must be simplified, narrowed, or rejected for that application.

**The working proposition is complementarity, not replacement: parameter learning can generate rich implicit capabilities; explicit method learning may make selected capabilities conditional, inspectable, transferable, and cumulatively testable.**

---

## Appendix A — Minimal Evaluation Record

```yaml
experiment_id: met-lmi-eval-001
protocol_version: 0.1.0
hypothesis: H3
task_family: ai-coding-async-migrations
split: held-out
model:
  name: <model identifier>
  version: <immutable model version where available>
method_registry:
  version: <registry snapshot>
baseline:
  name: llm-tools-equal-memory
  matched_budgets: true
metrics:
  validated_success: <value>
  cost: <value>
  latency: <value>
  invariant_violations: <value>
  negative_transfer: <value>
evidence:
  acceptance_test_refs: []
  environment_hash: <hash>
  trace_refs: []
limitations: []
result_status: unverified
```

## Appendix B — Claim-to-Evidence Checklist

- [ ] The claim specifies its task distribution and evaluation scope.
- [ ] The method version and provenance are recorded.
- [ ] Applicability conditions and invariants are explicit.
- [ ] Independent tests exist and are reproducible.
- [ ] Strong baselines receive comparable information and resources.
- [ ] Held-out tasks were not used to refine the method.
- [ ] Failures and negative-transfer cases are reported.
- [ ] Parameter updates and method updates are separated where possible.
- [ ] Costs and uncertainty are reported.
- [ ] Relay recipients independently revalidate imported methods.
- [ ] Persistent learning is evaluated on future tasks, not inferred from a single success.
- [ ] Unresolved residuals and limitations remain visible.

## Appendix C — Research Statement for Relay

> MET does not presume that explicit methods are inherently superior to the implicit procedural competence of LLMs. It proposes a testable interface between them: LLMs generate and adapt candidate methods; structured method objects express conditional procedures; independent validators decide what is supported; persistent records and relay mechanisms make the supported knowledge available for future transfer. The scientific question is whether this architecture delivers measurable, reproducible, cost-adjusted learning gains beyond strong alternatives.

---

*End of EXT-001 — LLM Latent Method Intelligence (v0.1.0).*
