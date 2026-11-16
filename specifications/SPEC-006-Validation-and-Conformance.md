# SPEC-006 — Validation and Conformance for Method Evolution and Transfer

**Project:** MET — Method Evolution and Transfer  
**Artifact:** `specifications/SPEC-006-Validation-and-Conformance.md`  
**Version:** v0.1.0 (research specification proposal)  
**Status:** Proposed; not an implemented or certified standard  
**Scope:** Cross-cutting validation contract for SPEC-001 through SPEC-005  
**Guiding principles:** Spec-First · Conformance-Before-Runtime · Residual-First · Validation-Before-Expansion · Explicit Leftover

---

## Abstract

Method Evolution and Transfer (MET) proposes that problem-solving experience can be represented as Method Transfer Units (MTUs), localized against new tasks, adapted through Method Transfer Residuals (MTRs), guided by Directional Method Transfer (DMT), and consolidated through a persistent Method Learning Loop. None of these architectural proposals alone establishes that a system learns methods, transfers them effectively, or improves its future capacity to learn. This specification defines the evidence, conformance, experimental controls, and decision gates required to evaluate those claims.

The specification separates **structural conformance**, **execution correctness**, **transfer effectiveness**, **persistent learning benefit**, and **autonomous method evolution**. It defines traceable evidence packages, strong and budget-matched baselines, contamination controls, uncertainty reporting, negative-transfer monitoring, adversarial and out-of-distribution (OOD) testing, and an explicit process for recording inconclusive or failed results. It also specifies requirements for relay recipients to reproduce or challenge claims without inheriting unverified assertions.

**Normative-language note:** MUST, SHOULD, MAY, and MUST NOT denote proposed conformance obligations within this research specification. They do not imply an external standards body's approval.

---

![Fig-007 — Method Learning Loop](../figures/Fig-007-Method-Learning-Loop.png)

*Figure 007. Evidence-gated method learning loop, including validation, persistence, and relay.*

---

## 1. Purpose and research boundary

### 1.1 The central verification problem

An MET implementation may create thousands of MTUs, populate an MRG, execute CDE searches, and produce a convincing Learning Ledger while providing no measurable advantage over an LLM equipped with retrieval, tools, or ordinary memory. Conversely, a compact implementation may yield real improvements without deploying the full MET architecture. Validation therefore focuses on **causal and reproducible benefit**, not architectural completeness or terminology.

The core evaluation questions are:

1. Are the represented method objects internally coherent, traceable, and usable by another implementation?
2. Does an MTU-based intervention solve a task correctly and within its stated applicability conditions?
3. Does transferring a previously learned method improve performance on genuinely new tasks relative to appropriate baselines?
4. Does accumulating validated method experience improve later task performance or learning efficiency after accounting for its costs?
5. Does a system improve its own method-acquisition or direction-selection procedures, rather than merely growing a repository?

### 1.2 Non-claims

This specification does **not** assert that MET outperforms contemporary LLM agents, reinforcement learning, retrieval-augmented generation, program synthesis, hierarchical control, or meta-learning. It does not require a particular model family, consciousness theory, neural architecture, or implementation language. Conformance is not evidence of novelty, optimality, safety certification, or general intelligence.

## 2. Scope and dependencies

This specification governs validation across:

- **SPEC-001:** MTU identity, state interfaces, applicability, transformation, invariants, versions, and evidence references.
- **SPEC-002:** MTR classification, bridging, status changes, failure conditions, and reactivation.
- **SPEC-003:** UTN alignment, Method Relation Graph (MRG), Calling Graph, differential localization, and structural scoring.
- **SPEC-004:** method attractors, directional residuals, DMT scoring, search, and strategy selection.
- **SPEC-005:** Method Learning Loop, Learning Ledger, validation gates, consolidation, and Relay packages.

A subsystem MAY be evaluated independently. Claims MUST be scoped to the components actually implemented and tested. Missing components MUST be listed as explicit leftovers, not treated as implicitly operational.

## 3. Terminology and evidence objects

| Term | Meaning |
|---|---|
| **Conformance** | Observable adherence to declared structural, semantic, and lifecycle contracts. |
| **Task correctness** | Satisfaction of task-specific success conditions under independently defined evaluation. |
| **Transfer** | Application or adaptation of prior method experience to a distinct target task. |
| **Learning delta** | Measured difference attributable to accumulated experience under a controlled comparison. |
| **Negative transfer** | Degradation caused by reuse, retrieval, adaptation, or selection of prior methods. |
| **Evaluation oracle** | Independently specified test, simulator, proof checker, domain constraint, or measurement process. |
| **Evidence package** | Versioned artifacts sufficient to inspect or reproduce a claim. |
| **Explicit leftover** | Known unimplemented requirement, unresolved residual, uncertainty, or limitation. |
| **No Branch** | A condition-scoped rejection or pruning record; not necessarily permanent impossibility. |
| **Reactivation** | Reopening a branch when premises, capabilities, evidence, or constraints change. |

### 3.1 Minimum evidence object

Every consequential claim MUST be associated with a record containing:

- `claim_id`, `claim_type`, `claim_statement`, `claim_scope`, and `claim_status`;
- `system_version`, `model_version`, `method_registry_version`, and `evaluation_protocol_version`;
- relevant MTU, MTR, MRG, DMT, and Learning Ledger references, if present;
- task distribution and train/development/test partition identifiers;
- independent evaluation procedure and pass/fail or quantitative outcome;
- baseline identifiers, resource budget, random seeds, and execution environment;
- uncertainty, failure cases, negative-transfer findings, and explicit leftovers;
- artifact hashes or equivalent integrity references when reproducibility requires them.

Claims MUST NOT silently inherit the strongest evidence status of a related claim. Evidence of syntactic conformance does not prove transfer benefit.

## 4. Validation ladder

MET adopts six cumulative but distinct evidence levels.

| Level | Name | Minimum evidence | What it does **not** establish |
|---|---|---|---|
| V0 | Proposal | A documented mechanism and falsifiable claim | Working implementation |
| V1 | Structural conformance | Schema and invariant checks on representative artifacts | Task success |
| V2 | Execution validity | Independently checked task outcomes | Transfer advantage |
| V3 | Transfer effectiveness | Controlled improvement on held-out transfer tasks | Persistent learning improvement |
| V4 | Persistent learning delta | Longitudinal, controlled improvement from retained method experience | Autonomous improvement of learning procedure |
| V5 | Meta-method evolution | Verified improvement in method-acquisition or selection procedures on new tasks | Unbounded open-ended improvement or consciousness |

A project MUST identify its achieved level **per claim**. It MUST NOT describe V1 evidence as V4 learning. Passing a single benchmark MAY support a narrow V3 claim but not a general V3 claim across domains.

## 5. Conformance profiles

### 5.1 Profile C1 — MTU structural conformance

Check stable identity; declared goal and task interface; entry and exit conditions; preconditions; transformation representation; invariants; evidence pointers; version provenance; and relation reference integrity. Parameterized policies MAY be opaque internally if their callable interface, dependencies, and observable tests are explicit.

### 5.2 Profile C2 — MTR lifecycle conformance

Check applicability, transformation, and validation residual typing; evidence-backed status transitions; preservation of failed bridges; scoped closure; and reactivation when assumptions change. A rejected branch MUST distinguish infeasibility, observed failure, heuristic pruning, and insufficient evidence.

### 5.3 Profile C3 — Localization and graph conformance

Check MRG edge types and direction; UTN mappings and ambiguity; Calling Graph dependency integrity; differential-tree localization references; and traceable ranking features. High similarity MUST NOT be silently promoted to applicability or correctness.

### 5.4 Profile C4 — DMT conformance

Check attractor evidence, target conditions, applicability boundaries, directional scoring inputs, risk handling, adversarial responses where relevant, and support for non-monotonic trajectories. A directional hypothesis MUST NOT be labeled a verified transfer until independently tested.

### 5.5 Profile C5 — Learning Loop and Relay conformance

Check stage-specific inputs and outputs, event ordering, validation gates, method registry promotion, provenance, reproducible ledger history, rollback, failure retention, and recipient-visible leftovers. Relay recipients MUST be able to distinguish observed evidence from suggestions and speculative extensions.

### 5.6 Profile C6 — Evaluation conformance

Check partition isolation, baseline fairness, budget accounting, independent oracle, preregistered primary outcomes, uncertainty analysis, negative-transfer reporting, and reproducibility package completeness.

Profiles MAY be adopted incrementally; their omissions MUST be declared.

## 6. Normative conformance requirements

The following proposed requirements are intended to become machine-checkable or audit-checkable tests.

**VC-001 — Claim identity.** Every reported result MUST cite a stable claim ID and evaluation scope.  
**VC-002 — Version pinning.** Model, prompt, tool, method registry, and evaluator versions MUST be recorded.  
**VC-003 — Evidence separation.** Structural, task, transfer, and longitudinal claims MUST have distinct evidence statuses.  
**VC-004 — Independent oracle.** Task success MUST be assessed by an oracle not solely dependent on the candidate LLM's own assertion.  
**VC-005 — Test isolation.** Held-out tasks MUST NOT be used to construct or tune MTUs before the designated evaluation point.  
**VC-006 — Contamination disclosure.** Potential overlap with pretrained knowledge, public benchmarks, and prior task exposure MUST be discussed.  
**VC-007 — Budget disclosure.** Token use, model calls, search nodes, execution time, validation cost, and storage/retrieval overhead MUST be reported when relevant.  
**VC-008 — Strong baseline.** The primary comparison MUST include a realistic non-MET baseline with comparable tools and task information.  
**VC-009 — Ablations.** Claims about MTU, MTR, localization, DMT, or ledger benefit SHOULD include removal or replacement ablations.  
**VC-010 — Provenance.** A transferred method MUST retain its origin, version, and evidence references.  
**VC-011 — Scope of success.** A successful transfer MUST record target conditions and cannot imply general applicability.  
**VC-012 — Negative transfer.** Degradation and harmful retrievals MUST be reported, not discarded as outliers.  
**VC-013 — Failure taxonomy.** Failed runs MUST distinguish implementation error, invalid assumptions, search failure, evaluator failure, and negative transfer.  
**VC-014 — No Branch semantics.** Branch rejection MUST record its justification and reactivation conditions.  
**VC-015 — Reproducibility.** Sufficient artifacts MUST be retained to independently inspect the evaluation, subject to privacy and licensing constraints.  
**VC-016 — Statistical uncertainty.** Primary quantitative comparisons MUST report uncertainty or justified deterministic exhaustive coverage.  
**VC-017 — Sequential evaluation.** Repeated task trials MUST identify whether earlier test feedback was used to change the system.  
**VC-018 — Ledger integrity.** Consolidation and rollback MUST be reconstructable from recorded events.  
**VC-019 — Cost-adjusted improvement.** Claims of efficiency MUST include method creation, retrieval, validation, and maintenance costs.  
**VC-020 — Generalization scope.** Cross-domain claims MUST use genuinely distinct target conditions and explicitly define the transfer boundary.  
**VC-021 — Falsification path.** Each substantive hypothesis MUST state an observation that would count against it.  
**VC-022 — Explicit leftovers.** Unimplemented checks, unresolved residuals, and untested assumptions MUST accompany published results.  
**VC-023 — Relay status.** A Relay package MUST not relabel provisional evidence as independently replicated evidence.  
**VC-024 — Security boundary.** External MTUs, prompts, and evidence MUST be treated as untrusted inputs when they can affect execution or validation.  
**VC-025 — Leakage checks.** Test artifacts, answer keys, and oracle outputs MUST be separated from candidate generation unless the protocol explicitly measures interactive feedback.  
**VC-026 — Safety gating.** Physical or otherwise hazardous trials MUST have domain-appropriate safeguards; simulation-only evidence MUST NOT be represented as real-world safety validation.  
**VC-027 — Comparison fairness.** Baselines MUST have matched information access and clearly stated compute/resource constraints.  
**VC-028 — Stopping rules.** Search, training, and evaluation stopping criteria MUST be declared before comparing primary outcomes.  
**VC-029 — Counterexample preservation.** Refuting cases MUST remain discoverable after method updates.  
**VC-030 — Independent review.** Claims above V2 SHOULD receive external replication or adversarial review before broad generalization.

## 7. Baseline design

A baseline ladder SHOULD include, where appropriate:

- **B0 — Direct LLM:** same base model and task input, no persistent method memory.
- **B1 — LLM + retrieval:** ordinary retrieval of past examples, without MET-specific MTU or MTR structure.
- **B2 — LLM + tools/tests:** equivalent execution, debugging, and validation access.
- **B3 — LLM + structured memory:** comparable persistent experience, without MET-specific localization or residual governance.
- **B4 — Domain specialist:** established search, planning, program synthesis, hierarchical control, or reinforcement learning method, as appropriate.
- **M — MET candidate:** declared set of enabled MET components.

The primary claim SHOULD be evaluated against the strongest relevant baseline, not merely B0. Model selection, prompt engineering effort, retrieval corpus, feedback opportunities, and execution budgets MUST be reported. If exact matching is impossible, publish cost–quality Pareto comparisons and limitations.

### 7.1 Ablation matrix

At minimum, compare M against variants with: (a) MTU registry disabled, (b) MTR tracking disabled, (c) structural localization replaced by a simple retriever, (d) DMT disabled when directional claims are made, and (e) persistent ledger disabled for V4 claims. Do not claim component-level causality when interactions and confounds have not been isolated.

## 8. Data partitions, contamination, and evaluation protocol

Use task-family, instance, and temporal splits appropriate to the claim. For AI coding, hold out repository families, interface variants, or constraint transformations—not just different prompts describing the same function. For robotics, separate initial conditions, morphology or dynamics perturbations, and simulation seeds. For games, hold out generated states and opening families; use independent solvers where feasible. For scheduling, separate demand distributions and constraint regimes.

**Pre-registration minimum:** hypotheses; task generator; exclusion criteria; baselines; primary metric; compute budget; stopping rule; number of trials; confidence procedure; and criteria for claiming success. Any protocol modifications after inspecting outcomes MUST be disclosed as exploratory.

An evaluation MUST distinguish: (1) training and method acquisition, (2) development and tuning, (3) frozen held-out testing, and (4) optional subsequent adaptation. In online learning studies, evaluation episodes may provide feedback by design, but the timeline and feedback visibility MUST be logged.

## 9. Metrics

### 9.1 Correctness and transfer

- **Task success rate:** fraction of evaluated tasks passing an independent oracle.
- **Transfer success rate:** fraction of target tasks successfully solved using a transferred method, under a declared attribution protocol.
- **Pass@budget:** success under a fixed total compute or interaction budget.
- **Generalization gap:** difference between source-like and held-out target performance.
- **Calibration:** alignment between predicted applicability/confidence and observed outcomes.

### 9.2 Efficiency and persistence

- **Time/calls/tokens to verified solution** and **search nodes expanded**.
- **End-to-end cost:** acquisition + indexing + retrieval + adaptation + validation + maintenance.
- **Learning curve:** performance on future tasks versus cumulative verified experience and cost.
- **Retention:** performance after delays, context resets, registry updates, or transfer to a fresh agent.
- **Reuse yield:** fraction of retrieved methods contributing measurably to a successful result.

### 9.3 Risk and negative knowledge

- **Negative-transfer rate:** proportion of cases where MET worsens the chosen outcome relative to baseline.
- **Invalid-applicability rate:** methods retrieved or applied outside validated conditions.
- **Residual closure accuracy:** proportion of closed MTRs whose claimed resolution survives retesting.
- **No-Branch false-rejection rate:** viable branches incorrectly rejected under the declared search scope.
- **Reactivation utility:** benefit and cost of reopening previously rejected branches after relevant changes.

### 9.4 Suggested formalization

For held-out task set $\mathcal T$, a budget-matched benefit can be estimated as

$$
\widehat{\Delta}_{\mathrm{MET}} = \frac{1}{|\mathcal T|}\sum_{t\in\mathcal T}
\bigl(U_{\mathrm{MET}}(t)-U_{\mathrm{baseline}}(t)\bigr),
$$

where $U$ is a predeclared utility that accounts for correctness and relevant costs. A positive point estimate alone is insufficient: report uncertainty, effect size, sample size, and adverse cases.

To test persistent learning, compare performance after accumulating experiences $E_{1:k}$ against a controlled counterfactual with equivalent resources but without the retained method information:

$$
\Delta_{\mathrm{persist}}(k)=
\mathbb E_{t\sim D_{\mathrm{heldout}}}
\left[U(M_{E_{1:k}},t)-U(M_{\mathrm{control},k},t)\right].
$$

The control MUST account for extra practice, test feedback, retrieval tokens, and compute; otherwise the effect cannot be attributed specifically to method persistence.

## 10. Statistical and reproducibility policy

Use paired tasks and paired random seeds where possible. Report distributions rather than only best runs; include confidence intervals or uncertainty estimates, multiple-comparison cautions, and effect sizes. Small exploratory studies SHOULD avoid categorical claims of superiority. Deterministic exhaustive experiments MAY report full coverage rather than inferential intervals. For longitudinal tests, plot performance against both task count and total resource expenditure.

Release, where legally and ethically possible: task generators, partitions, prompts, MTU snapshots, MTR events, evaluator definitions, model/tool configuration, scripts, result tables, and failed-case samples. When a proprietary model or private dataset cannot be released, identify the resulting replication limitation.

## 11. Conformance testing workflow

1. **Static check:** parse MTU, MTR, MRG, DMT, and Ledger objects; check schema and reference integrity.
2. **Semantic check:** verify state interfaces, conditions, invariants, relation direction, evidence scope, and version compatibility.
3. **Lifecycle check:** replay status transitions, method promotion, residual closure, rollback, and reactivation.
4. **Sandbox execution:** test task success with independent oracles; capture failures and costs.
5. **Transfer trial:** apply frozen prior experience to held-out targets; compare budget-matched baselines.
6. **Longitudinal trial:** repeat across task waves with persistent and nonpersistent controls.
7. **Relay trial:** transfer a package to a fresh agent or implementation and measure reproducibility and adaptation costs.
8. **Audit:** issue a claim-by-claim evidence report, including counterexamples and explicit leftovers.

## 12. Example evidence record (illustrative; not yet machine-validated)

```yaml
claim_id: MET-V-EXAMPLE-001
claim_type: transfer_effectiveness
claim_statement: "MTU-guided adaptation improves held-out interface migration"
claim_scope:
  domain: ai_coding
  task_family: interface_migration
  test_partition: heldout-v1
claim_status: proposed
validation_level: V0
system:
  met_version: v0.1.0-proposal
  model_version: to_be_recorded
  mtu_registry_version: to_be_recorded
  evaluator_version: to_be_recorded
baselines:
  - llm_with_tools_and_tests
  - llm_with_structured_memory
primary_metric: verified_success_at_fixed_budget
budget:
  model_calls: to_be_declared
  execution_time: to_be_declared
oracle:
  type: independently_defined_tests
  status: not_yet_implemented
evidence:
  run_ids: []
  result_status: untested
negative_transfer:
  cases: []
explicit_leftovers:
  - finalize_task_generator
  - freeze_test_partition
  - implement_evaluator
  - run_baseline_and_ablation_trials
```

The example intentionally contains no invented outcomes.

## 13. Case-specific validation contracts

### CASE-001 — AI coding: small-gap transfer

**Task:** migrate known software methods to new interfaces or constraints. **Oracle:** unit, integration, property-based, and adversarial tests. **Primary comparisons:** LLM+tools/tests; LLM+retrieval; structured-memory baseline. **Primary outcome:** verified success at matched total budget. **Failure risks:** benchmark leakage, overly similar tasks, test-generation contamination, and prompt-token imbalance. **V4 extension:** repeated task waves with registry persistence versus controlled nonpersistent memory.

### CASE-002 — Robot recovery and action closure

**Task:** recover from falls or disturbed postures using reusable skills. **Oracle:** simulator measurements of standing stability, time to recovery, actuator limits, collision and energy constraints. **Controls:** hierarchical reinforcement learning, motion primitives, ordinary skill libraries, and planning. **Primary outcome:** successful recovery across unseen initial states and dynamics perturbations. **Safety boundary:** simulation results are not real-hardware certification. **Special checks:** distinguish action slices, state–constraint slices, and learning-history slices; record recoverable failures rather than automatically labeling falls No Branch.

### CASE-003 — Chess and success attractors

**Task:** select moves in unfamiliar positions with stored structural success patterns. **Oracle:** exhaustive solver for tractable variants or established independent game analysis where exact solving is unavailable. **Controls:** conventional search with comparable heuristic features, transposition tables, and pattern databases. **Primary outcome:** decision quality at equal node/time budget. **Special checks:** opponent responses, tactical counterexamples, nonmonotonic trajectories, and false-attractor effects. A positive outcome must exceed strong conventional search baselines.

### CASE-004 — Beam boundary-condition transfer

**Task:** adapt reasoning between simply supported and cantilever boundary conditions. **Oracle:** independently derived analytic solutions or validated numerical mechanics tools within declared assumptions. **Controls:** direct solver, LLM+tools, and equation-template retrieval. **Primary outcome:** correct solution and correct identification of changed boundary constraints. **Failure risks:** applying familiar formulas outside their conditions, units errors, and mistaking a renamed equation for genuine transfer.

### CASE-005 — Scheduling method relay

**Task:** transfer scheduling strategies across demand and constraint regimes. **Oracle:** exact solver for small instances; validated feasibility and bounded comparison for larger instances. **Controls:** mixed-integer programming, heuristics, metaheuristics, and retrieval-based strategy reuse. **Primary outcome:** feasibility and objective quality under matched time budgets. **Special checks:** hard-constraint preservation, transfer residuals, and method performance degradation under regime shifts.

## 14. Hypothesis registry

| ID | Hypothesis | Required evidence | Falsifying or limiting observation |
|---|---|---|---|
| H-V01 | Structured MTUs improve reuse over raw examples | Held-out transfer gains vs structured-memory baseline | No gain after cost matching |
| H-V02 | MTR tracking improves adaptation | MTR ablation and error localization study | Equal or better outcomes without MTR |
| H-V03 | SML improves candidate localization | Retrieval quality and end-to-end task gains | Higher retrieval scores without task benefit |
| H-V04 | DMT improves search guidance | Fixed-budget unfamiliar-state trials | Equal or worse decision quality than strong heuristics |
| H-V05 | Negative knowledge reduces repeated failures | Repeated-task study with false-rejection accounting | Excessive pruning or no net benefit |
| H-V06 | Adaptive slicing improves transfer | Frozen segmentation versus adaptive segmentation | Added complexity outweighs gains |
| H-V07 | Persistence yields cumulative method benefit | Longitudinal controlled task waves | Improvement explained by extra compute/practice |
| H-V08 | Relay transfers useful method knowledge | Fresh-agent reproduction and adaptation | Transfer package cannot be applied or verified |
| H-V09 | Meta-method updates improve future acquisition | Held-out task-family improvement in acquisition efficiency | No gain beyond registry growth |
| H-V10 | LLM+MET is complementary | Cross-model and tool-matched comparisons | MET gains disappear against strong LLM+memory/tools |

Hypotheses are proposed tests, not established findings.

## 15. Threats to validity

### 15.1 Construct validity

Method learning may be conflated with memorization, ordinary retrieval, larger context, better prompts, or additional search. Distinguish **behavioral reuse**, **explicit structural representation**, **verified transfer**, and **improved future learning**.

### 15.2 Internal validity

Extra compute, more validation attempts, unequal test access, hidden prompt tuning, changing evaluators, and human curation may create spurious MET benefits. Log and match these factors where feasible.

### 15.3 External validity

Success on a small coding benchmark or simulated robot does not demonstrate cross-domain generality, physical safety, or open-ended autonomous evolution. Claims MUST state tested domains and transfer distances.

### 15.4 Measurement validity

A single scalar similarity or directional score may conceal catastrophic constraints. Use hard feasibility gates and independent outcomes. For game-like tasks, do not confuse visually similar positions with strategically equivalent positions.

### 15.5 Publication and selection bias

Retain failed attempts, negative transfer, abandoned MTUs, unsuccessful DMT directions, and inconclusive trials. Report all preregistered primary comparisons, not only favorable cases.

## 16. Validation gates and release criteria

**Gate G0 — Proposal readiness:** coherent concepts, versioned scope, open questions, and testable hypotheses.  
**Gate G1 — Contract readiness:** SPEC-001 through SPEC-006 cross-references are consistent; example objects parse under an implementation-specific schema; no missing required references.  
**Gate G2 — Runtime readiness:** at least one independent task oracle, reproducible execution trace, and recorded failures.  
**Gate G3 — Transfer evidence:** held-out transfer trial against a strong matched baseline, with ablations and negative-transfer reporting.  
**Gate G4 — Learning evidence:** longitudinal study showing retained experience benefits future tasks beyond equivalent practice/compute.  
**Gate G5 — Relay evidence:** another agent or implementation can ingest the package and reproduce a scoped result or document the reasons for failure.

A **v0.1.0 research release** MAY pass G0 without passing G1–G5, provided it is accurately labeled as a proposal and its unimplemented tests are listed. The existence of this specification does not constitute G1 conformance.

## 17. Learning Ledger and claim audit

The Learning Ledger SHOULD retain immutable event references for candidate creation, source observation, MTU extraction, MTR discovery, localization decision, adaptation proposal, execution result, validation decision, consolidation, rollback, relay export, and reactivation. Corrections SHOULD append superseding events rather than silently rewrite history.

A claim audit SHOULD reconstruct: **what was known before the task; which method was retrieved; why it was selected; what changed; what the oracle measured; what was stored; and whether the stored experience helped later tasks**.

## 18. Negative knowledge, No Branch, and reactivation

A No Branch record MUST carry a scope: task goal, current state, assumptions, available actions, constraints, evaluator, and evidence type. A simulation failure cannot prove physical impossibility; a time-budget cutoff cannot prove no solution exists. Reactivation triggers MAY include new capabilities, changed constraints, stronger solvers, corrected state estimates, new evidence, or revised goals.

Reactivation experiments SHOULD measure both recovered opportunities and wasted exploration. Negative knowledge is useful only when its conditions and reliability are explicit.

## 19. Relay evidence package

A minimally auditable Relay package SHOULD contain:

```text
relay-package/
  manifest.yaml
  claims-and-evidence.md
  specifications/
  mtu-snapshots/
  residual-ledger/
  method-relations/
  evaluation-protocol/
  baseline-configs/
  results/
  counterexamples/
  explicit-leftovers.md
  reproducibility-notes.md
```

A receiving agent MUST NOT assume that source-side evidence transfers unchanged to a new model, robot morphology, tool environment, or task distribution. The recipient SHOULD validate compatibility and re-open applicability or transformation residuals as needed.

## 20. Security, safety, and responsible deployment

MTUs and Relay packages may include executable code, prompts, model weights, policies, and external references. Implementations MUST treat imported content as untrusted; use sandboxing, dependency review, provenance checks, and least-privilege execution. Physical robotics trials require collision and actuator safeguards, supervision, emergency-stop provisions, and a domain-specific safety review. Security-sensitive applications require independent threat modeling. These obligations are independent of MET's learning claims.

## 21. Implementation roadmap

**Stage A — Minimum evaluation harness.** Build an MTU registry, independent task oracle, versioned run ledger, and strong LLM+tools/memory baselines. Begin with CASE-001.  
**Stage B — Residual and localization ablations.** Add MTR, MRG, and UTN/differential localization only where a measurable bottleneck is observed.  
**Stage C — Directional and adaptive studies.** Test DMT in small games and robot simulation, with strong heuristic/control baselines.  
**Stage D — Persistent learning.** Run frozen held-out task waves and matched controls, including full accounting of accumulated experience and validation costs.  
**Stage E — Relay and meta-method learning.** Test cross-agent transfer and improvements to method acquisition itself; defer claims of autonomous evolution until supported.

## 22. Open questions

1. What is the minimal representation sufficient for reliable transfer without overengineering the MTU IR?
2. Which residual types are identifiable from behavior alone, and which require privileged domain models?
3. When does explicit method memory outperform context expansion or conventional retrieval at equal cost?
4. How can one distinguish genuine method abstraction from task-template memorization?
5. What evaluation protocols reveal the cost of false No Branch pruning and inappropriate reactivation?
6. How should DMT scores be calibrated across heterogeneous methods and task domains?
7. Which cross-agent differences most reliably predict Relay failure?
8. What is the smallest convincing V4 demonstration of persistent method learning?
9. Can an autonomous system improve segmentation or localization without overfitting the evaluator?
10. How should the system detect evaluator drift and prevent reward hacking?

## 23. Explicit leftovers for v0.1.0

- No canonical machine-readable JSON Schema or formal type checker is supplied by this text.
- No conformance test suite has been executed.
- No empirical result or benchmark superiority is claimed.
- Exact scoring functions, calibration procedures, and domain-specific oracle implementations remain open.
- Cross-model, cross-agent, and cross-domain transfer protocols require further specification.
- Formal proofs of safety, termination, or optimality are outside the current scope.
- Evidence-level thresholds beyond the qualitative gates require preregistered domain-specific criteria.
- External independent replication has not yet occurred.

These leftovers are part of the intended research handoff, not hidden implementation details.

## 24. Related research and positioning

MET validation should be compared with established work on hierarchical reinforcement learning and options, program induction and synthesis, retrieval-augmented agents, continual learning, meta-learning, experience replay, benchmark contamination, and reproducible ML evaluation. Relevant starting points include:

- Sutton, Precup, and Singh (1999), *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*.
- Finn, Abbeel, and Levine (2017), *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks*.
- Ellis et al. (2021), *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning*.
- Wang et al. (2023), *Voyager: An Open-Ended Embodied Agent with Large Language Models*.
- Schaul et al. (2015), *Prioritized Experience Replay*.
- Henderson et al. (2018), *Deep Reinforcement Learning That Matters*.

These references indicate related foundations and evaluation concerns; they do not establish MET's distinctiveness or experimental performance. Full bibliographic details should be checked in the repository's related-work review before publication.

## 25. Cross-reference map

| Document | Primary validation target |
|---|---|
| MET-001 | Parameter learning vs method learning claims and boundaries |
| MET-002 | MTU slicing, granularity, and representation validity |
| MET-003 | Residual classification, bridging, and failure semantics |
| MET-004 | Structural localization accuracy and end-to-end utility |
| MET-005 | LLM contribution, independent oracle, and strong baselines |
| MET-006 | Level-specific evidence: composition, exploration, autonomy |
| MET-007 | DMT and success-attractor claims |
| MET-008 | Persistent Method Learning Loop and Relay evidence |
| SPEC-001 | C1 structural MTU conformance |
| SPEC-002 | C2 residual lifecycle conformance |
| SPEC-003 | C3 graph and localization conformance |
| SPEC-004 | C4 directional transfer conformance |
| SPEC-005 | C5 loop, ledger, and relay conformance |
| SPEC-006 | C6 evaluation and evidence conformance |

## 26. Final specification principle

> **A proposed method is not a validated method. A validated task solution is not yet validated transfer. Validated transfer is not yet persistent method learning. Persistent method learning is not yet autonomous improvement of the learning process.**

MET should advance by demonstrating each transition independently, preserving counterexamples, and promoting only evidence-scoped results into the next stage of research and Relay.

---

**Document status:** Proposed research specification for MET v0.1.0.  
**Next research step:** Implement a minimal independent evaluation harness and run a budget-matched AI-coding transfer pilot before asserting V3 or higher claims.
