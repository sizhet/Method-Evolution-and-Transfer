# MET — Validation Roadmap

**Project:** Method Evolution and Transfer (MET)  
**Release:** v0.1.0 — Research proposal  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Status:** Proposed validation plan; no experimental outcomes are claimed.

> **Research principle:** Spec-First · Conformance-Before-Runtime · Explicit Leftover · Residual-First · Validation-Before-Expansion.

## 1. Purpose and scope

This roadmap converts the MET research program into a sequence of executable, auditable investigations. The central question is not whether an agent can produce a correct answer or generate a plausible procedure. It is whether **explicit, validated method assets** improve performance on **previously unseen transfer tasks**, beyond strong alternatives, after accounting for the costs of extraction, validation, storage, retrieval, adaptation, and maintenance.

The roadmap integrates:

- **Method Transfer Units (MTUs)** and their intermediate representation;
- **Method Transfer Residuals (MTRs)**: applicability, transformation, and validation gaps;
- **Structural Method Localization**, using typed relations and state/constraint alignment;
- **Directional Method Transfer (DMT)** and conditional Method Attractors;
- **Adaptive Method Segmentation**, negative knowledge, No Branch, and reactivation;
- **Method Learning Loop**, Learning Ledger, and Collective Method Relay;
- **Autonomous Method Evolution** as a gated, longer-horizon hypothesis.

The five case families are AI coding, robot recovery, chess/strategic search, beam boundary-condition transfer, and scheduling. None should be presented as demonstrated MET superiority before its experiments are run.

## 2. Validation questions and evidence boundaries

MET proposes a chain of progressively stronger claims:

| Claim | Required evidence | What is insufficient |
|---|---|---|
| Representation conformance | Machine-checkable MTU/MTR schemas, provenance, and invariants | A readable natural-language description |
| Task success | Independent task-specific acceptance checks | A convincing generated explanation |
| Transfer success | Held-out target tasks with source-to-target lineage and matched baselines | Re-solving a previously seen task |
| Persistent method learning | Improvement across later task episodes attributable to accumulated method assets | A one-time prompt or retrieval benefit |
| Collective relay benefit | Independent recipient validation and positive cross-agent net utility | Sender-reported success alone |
| Autonomous learning-policy improvement | Repeated, held-out improvement in *how methods are acquired*, under bounded governance | Generating more method candidates |

**Evidence labels.** The validation ladder used here is aligned with the MET specifications: **V0** proposal/structural plausibility, **V1** schema and local conformance, **V2** independent task acceptance, **V3** held-out transfer, **V4** durable future-task learning improvement, and **V5** independently assessed autonomous learning-policy evolution. If a specification uses a different label mapping, the canonical specification must be reconciled before release; the substantive distinctions take precedence over numbering.

## 3. Program governance and immutable rules

### 3.1 Evidence ownership

Each experiment must designate separate roles for (a) method proposer, (b) implementer or executor, (c) evaluator, and (d) audit reviewer. These may be implemented by software components rather than four people, but **the evaluator must not rely on the candidate agent's self-reported success**. Where full independence is impractical, disclose the dependence and downgrade the evidence claim.

### 3.2 Non-negotiable controls

1. Freeze the hypothesis, primary endpoint, task split, comparison arms, and stopping rule before observing test outcomes.
2. Keep test cases and evaluator-private oracle data unavailable to candidate generation and method extraction.
3. Use versioned prompts, models, tools, schemas, datasets, environment images, seeds, and execution budgets.
4. Record unsuccessful, invalid, timed-out, and aborted attempts—not only successful demonstrations.
5. Count total resources, including MTU authoring, verification, retrieval, inference, execution, and maintenance.
6. Report negative transfer and scope violations separately from ordinary failures.
7. Never treat a heuristic No Branch as a proof of impossibility.
8. Preserve a reversible audit trail for method promotion, supersession, withdrawal, and reactivation.
9. Require explicit authorization and safety gates before real-world robot or production-code execution.
10. Mark every unexecuted test and unresolved assumption as **Explicit Leftover**.

## 4. Reference experimental arms

Use a predeclared, resource-matched set of arms, adjusting only where domain-specific comparators are essential.

| Arm | Description | What it isolates |
|---|---|---|
| B0 | Strong LLM-only with optimized prompting | Base implicit procedural competence |
| B1 | LLM + ordinary retrieval / examples | Retrieval and contextual memory |
| B2 | LLM + tools, execution, and independent tests | Tool-use and test-feedback advantage |
| B3 | LLM + generic structured memory or skills library | Structured memory without MET semantics |
| B4 | B2/B3 + validated MTU registry | Incremental value of explicit method units |
| B5 | B4 + MTR and structural localization | Incremental value of gap-aware transfer |
| B6 | B5 + DMT, segmentation, or negative-knowledge ablations | Incremental value of each advanced mechanism |
| D | Strong domain-specific solver or controller | Competitive non-LLM baseline |

**Fairness:** compare under both **equal wall-clock / token / compute budgets** and **equal quality targets**, where practical. Disclose any offline training or curation advantage. A method library assembled from test targets invalidates held-out transfer claims.

## 5. Core outcome measures

### 5.1 Primary metrics

- **Independent task acceptance rate:** fraction of target tasks passing evaluator-private acceptance criteria.
- **Held-out transfer gain:** improvement on unseen targets relative to the strongest relevant baseline.
- **Net method-learning utility:** transfer benefit minus normalized acquisition, validation, retrieval, adaptation, and maintenance costs.
- **Persistent learning slope:** change in later-episode performance as independently validated method assets accumulate, controlling for repeated exposure and budget.
- **Negative-transfer rate:** fraction of cases where reuse of a prior method reduces correctness, safety, or efficiency relative to a matched alternative.

### 5.2 Secondary metrics

Localization precision/recall, residual classification accuracy, adaptation edit distance, time to valid solution, oracle-call count, failure recovery time, method reuse frequency, calibration of applicability predictions, invalid method promotion rate, recipient revalidation rate, and evidence completeness.

### 5.3 Statistical plan

Use task-family-level splits and hierarchical or paired comparisons where repeated tasks share a source family. Predeclare the smallest practically meaningful effect, confidence intervals, number of seeds, and multiple-comparison treatment. Publish per-task results and uncertainty, not only aggregate means. A null result or wide interval must not be restated as positive evidence. Exploratory findings require a fresh confirmatory holdout.

## 6. Data architecture and reproducibility

Each run should produce the following versioned artifacts:

```text
experiments/<study-id>/
  protocol.yaml                 # preregistered design and endpoints
  environment.lock              # tools, dependencies, model identifiers
  split-manifest.json           # source/train/dev/test partition hashes
  source-task-records.jsonl     # permitted source experience
  mtu-registry.jsonl            # MTU records and version lineage
  mtr-ledger.jsonl              # scoped applicability/transformation/validation gaps
  learning-ledger.jsonl         # append-only method learning events
  execution-traces.jsonl        # tool calls, costs, failures, outputs
  oracle-results.jsonl          # independent evaluator results
  negative-knowledge.jsonl      # failed branches and reactivation conditions
  analysis.ipynb                # reproducible analysis, if applicable
  report.md                     # evidence summary and explicit leftovers
```

The exact serialization is a **proposed interface**, not a claim that these files already exist. Sensitive code, credentials, personal data, and robot telemetry must be minimized, redacted, or protected; public release should use safe synthetic or licensed data when necessary.

## 7. Milestone M0 — Specification reconciliation and harness design

**Priority:** P0. **Goal:** ensure the program can distinguish a method claim from validated evidence before running transfer experiments.

**Work packages:**

- Reconcile the six MET SPEC documents and define a canonical schema for MTU, MTR, localization candidates, directional guidance, Learning Ledger, and conformance reports.
- Establish stable IDs, typed relationships, versions, source/target context identifiers, evidence hashes, and revocation status.
- Define test harness adapters for all five cases, starting with AI coding.
- Freeze an independent evaluator interface and evaluator-private acceptance suite.
- Build a claims-to-evidence registry with statuses: `PROPOSED`, `SPECIFIED`, `LOCALLY_TESTED`, `TRANSFER_TESTED`, `PERSISTENCE_TESTED`, `REJECTED`, `INCONCLUSIVE`.

**Exit gate M0-G:** all mandatory schema fixtures pass; the evaluator can reject a deliberately invalid MTU; a sample negative-transfer event is recorded; no undocumented test leakage is detected.

**Stop / revise if:** the representations cannot consistently express preconditions, invariants, residual scope, and validation provenance. Fix the specification before adding advanced mechanisms.

## 8. Milestone M1 — Minimal AI-coding transfer experiment

**Priority:** P0. **Case:** `cases/CASE-001-AI-Coding-Method-Transfer.md`.

**Task family:** migrate synchronous operations to asynchronous, cancellable, and idempotent interfaces across multiple unfamiliar codebases. Vary programming language, runtime, cancellation semantics, concurrency model, failure handling, and persistence requirements. Avoid superficial template matching.

**Procedure:**

1. Curate source tasks and extract candidate MTUs only from permitted source data.
2. Build task-family-disjoint development and test sets; seal hidden acceptance tests.
3. Run B0–B5 with matched tool access and budgets.
4. Require an explicit MTR for each claimed source-to-target transfer.
5. Evaluate correctness, cancellation races, exactly-once/at-least-once semantics where applicable, fault injection, resource leaks, and regressions.
6. Record every method proposal, rejection, promotion, and later reuse event.

**Primary endpoint:** independently accepted held-out tasks per total resource budget, with a prespecified comparison to the strongest B0–B3 arm.

**Exit gate M1-G:** reproducible independent evaluation and at least one fully auditable transfer episode. **A positive MET gain is a research outcome to be tested, not a required gate to declare the harness valid.** If gain is absent, document the null result and investigate overhead, incorrect segmentation, weak applicability checks, and baseline strength.

## 9. Milestone M2 — Persistent learning and segmentation

**Priority:** P0/P1. **Cases:** AI coding and robot recovery in simulation.

**Questions:** Does the method library improve future held-out episodes? Does adaptive segmentation outperform fixed-granularity skills when constraints change?

**Design:** randomly assign task sequences and compare (a) no persistent memory, (b) generic memory, (c) fixed MTUs, and (d) adaptively segmented MTUs. Freeze the base model between episodes where feasible; otherwise explicitly isolate parameter updates. Evaluate on fresh task families after the acquisition phase.

**Required ablations:** execution-only slices; state–constraint slices; learning-history slices; combined slices; split/merge disabled; residual-driven segmentation disabled.

**Exit gate M2-G:** traceable method-version lineage, reproducible adaptation events, and a measured learning curve with uncertainty. If no durable gain appears, downgrade the persistent-learning claim and retain the result.

## 10. Milestone M3 — Negative knowledge, No Branch, and reactivation

**Priority:** P1. **Cases:** robot recovery, scheduling, and AI coding.

**Question:** Can scoped failure knowledge reduce repeated mistakes without suppressing valid alternatives?

**Protocol:** create controlled changes to tools, environmental constraints, robot support conditions, or scheduling resources. Record four distinct outcomes: observed failure, budget exhaustion, heuristic pruning, and proven infeasibility. Test whether reactivation is triggered only by a documented scope change and followed by renewed validation.

**Primary risks:** over-generalized failure claims, unsafe reactivation, repeated loops, and false impossibility proofs.

**Exit gate M3-G:** no test fixture treats an unproven heuristic branch closure as universal impossibility; reactivation decisions are auditable; false suppression and wasted-retry rates are reported.

## 11. Milestone M4 — Directional transfer and strategy learning

**Priority:** P2. **Cases:** chess and constrained scheduling.

**Sequence:** begin with finite, enumerable games or small scheduling instances with known optima, then move to selected chess endgames and larger constrained searches.

**Comparators:** ordinary heuristic search, strong engine or solver, learned evaluation functions, retrieval of successful patterns, and MET attractor-guided search with and without DTR/CDE.

**Tests:**

- Do conditional Method Attractors improve search efficiency without reducing solution quality?
- Can the agent take locally adverse steps when globally justified?
- Does attractor mismatch cause negative transfer?
- Does a learned **Strategy MTU** outperform reuse of instance-level methods on held-out task families?

**Exit gate M4-G:** fair solver-budget accounting, adversarial/opponent-aware evaluation, and documented failure cases. No claim of guaranteed convergence without a separate proof.

## 12. Milestone M5 — Cross-domain and collective method relay

**Priority:** P2. **Cases:** beam boundary conditions, scheduling, AI coding, and optionally robot simulation.

**Transfer design:** compare within-domain transfer first; treat cross-domain transfer as a stronger, separately reported hypothesis. The beam case must independently verify governing equations, boundary conditions, static equilibrium, dimensional consistency, and analytical or numerical reference solutions. Do not count copying a known formula as novel transfer.

**Collective relay design:** assign separate sender and recipient agents. The sender packages MTU, MTR, applicability assumptions, validation evidence, negative knowledge, provenance, and versions. The recipient must revalidate in its own context. Measure net recipient benefit, packaging overhead, failure propagation, and feedback relay.

**Exit gate M5-G:** a complete sender-to-recipient audit trail, recipient-side independent acceptance, and a comparison against ordinary text advice, retrieval, and generic shared memory.

## 13. Milestone M6 — Bounded autonomous method evolution

**Priority:** P3; gated by earlier results. **Case families:** selected low-risk synthetic or simulated tasks.

**Question:** Does an agent learn a better *policy for acquiring methods*, not merely accumulate more methods or spend more compute?

**Bounded loop:**

```text
Question / detect residual
  → propose method or segmentation change
  → predict applicability and cost
  → run sandboxed experiment
  → independently evaluate
  → promote / reject / quarantine
  → update learning-policy hypothesis
  → test on fresh held-out tasks
```

Use fixed budgets, bounded recursion depth, explicit stop conditions, immutable evidence logs, and external approval for any privileged action. Compare against an equally budgeted automated search or agentic baseline. Measure the quality of **future method acquisition**, not the volume of proposals.

**Exit gate M6-G:** reproducible held-out improvement in learning-policy efficiency with independent evidence. Otherwise report exploratory or inconclusive results and do not claim recursive self-improvement, general intelligence, or consciousness.

## 14. Case-specific acceptance matrices

| Case | Independent oracle | Transfer stressor | Principal failure mode |
|---|---|---|---|
| AI coding | Hidden tests, fault injection, static/runtime checks | Language/runtime/concurrency change | Reused pattern breaks cancellation or idempotency |
| Robot recovery | Simulation safety envelope, reachability and recovery tests | New posture, friction, morphology, support | Unsafe action or false No Branch |
| Chess | Legal move engine, tablebase where applicable, matched search | Novel positions and opponent responses | Pattern resemblance mistaken for sound strategy |
| Beam mechanics | Analytical solution, boundary-condition checks, independent FEM | Changed support/load/constraint structure | Incorrect boundary assumptions or compatibility |
| Scheduling | Constraint checker, optimal solver on small cases, feasible-bound metrics | Fleet, capacity, windows, objective changes | Infeasible schedule or false optimality |

All oracles require versioning. Domain-specific solvers may be stronger than MET; report this openly.

## 15. Claims-to-evidence traceability

Maintain a registry that maps each `MET-H001`–`MET-H020` hypothesis from `TESTABLE-HYPOTHESES.md` to:

- the exact protocol and dataset split;
- the baseline and MET treatment arms;
- the primary endpoint and minimum effect size;
- an independent evaluator identifier;
- the run IDs, artifacts, and reproducibility status;
- an evidence grade and decision (`SUPPORTED`, `NOT_SUPPORTED`, `INCONCLUSIVE`, `NOT_TESTED`);
- known limitations and next discriminating experiment.

Do **not** silently reassign hypothesis IDs. If the canonical hypothesis document defines different groupings, preserve its IDs and update the crosswalk rather than rewriting results to fit this roadmap.

## 16. Release and publication gates

### 16.1 v0.1.0 research-repository release

A research-proposal release may proceed **without completed experiments** if it contains: complete versioned texts, consistent terminology, clear proposed status, accessible figures, explicit validation roadmap, honest claim/evidence registry, license and citation metadata, and a known-leftovers list. Release notes must say **research framework**, not **validated method-learning system**.

### 16.2 Experimental evidence release

For each reported result require protocol, data/split manifest or access explanation, baseline settings, execution costs, negative results, independent oracle report, statistical uncertainty, and reproducible code or a justified reproducibility limitation.

### 16.3 Promotion to stronger claims

- **Task competence:** V2 evidence.
- **Transfer advantage:** V3 held-out evidence over strong matched baselines.
- **Persistent method-learning advantage:** V4 across independent future episodes.
- **Autonomous method-learning-policy advantage:** V5 evidence and governance audit.

No promotion by rhetorical inference from a lower level.

## 17. Threats to validity

**Construct validity:** A method unit may merely rename ordinary prompting or retrieval. Require mechanism ablations and independently inspectable artifacts.

**Internal validity:** Extra tokens, tools, tuning, or task-specific curation may explain gains. Match budgets and log offline costs.

**External validity:** Success in a small synthetic task may not transfer to production code, real robots, or broad scientific reasoning. Report the domain of validity precisely.

**Statistical validity:** Repeated tests on correlated tasks inflate apparent confidence. Split by task family and report uncertainty.

**Evaluator validity:** Candidate-generated tests and self-grading can overstate success. Keep independent, hidden acceptance criteria.

**Safety validity:** Robot recovery and scheduling can be safety-critical. Start in simulation; require domain expert review and risk controls before real-world deployment.

**Relay validity:** Shared mistakes can spread across agents. Require recipient revalidation, provenance, and revocation propagation.

## 18. Failure-response decision table

| Observation | Required response | Forbidden inference |
|---|---|---|
| MET loses to strong LLM+tools baseline | Publish negative result; profile overhead and assumptions | “MET still wins conceptually” as an empirical claim |
| Method works on source but fails on target | Log scoped MTR and negative knowledge; revalidate | Universal invalidity of the source method |
| No legal or feasible action found | Classify search exhaustion vs proof; preserve reactivation conditions | No Branch = proven impossibility |
| Attractor guidance worsens search | Report negative transfer; calibrate or disable guidance | Guaranteed convergence from successful precedent |
| Relay recipient fails validation | Quarantine method in recipient context; notify sender | Sender success implies recipient applicability |
| More candidate methods but no future improvement | Keep autonomous-evolution claim unverified | Proposal volume = learning to learn |
| Safety invariant violated | Stop affected experiment; audit and remediate | A higher average score excuses the violation |

## 19. Minimum conformance fixture set

The following are **proposed fixtures**, to be implemented and reconciled with `SPEC-006-Validation-and-Conformance.md`:

- `CF-001`: Reject MTU missing preconditions or invariants.
- `CF-002`: Reject MTR without type, context scope, and evidence link.
- `CF-003`: Reject localization claim that lacks a typed source-to-target mapping.
- `CF-004`: Distinguish candidate method from independently validated method.
- `CF-005`: Reject promotion based solely on candidate-generated tests.
- `CF-006`: Detect leakage of held-out target into method extraction.
- `CF-007`: Preserve method lineage across split, merge, and substitution.
- `CF-008`: Distinguish heuristic No Branch from proven infeasibility.
- `CF-009`: Require changed conditions and renewed tests for reactivation.
- `CF-010`: Record negative-transfer outcomes and total compute costs.
- `CF-011`: Reject relay acceptance without recipient-side revalidation.
- `CF-012`: Roll back invalid promotion and propagate revocation.
- `CF-013`: Verify append-only ledger and provenance hashes.
- `CF-014`: Stop bounded autonomous loop at configured limits.
- `CF-015`: Require evidence level and explicit leftovers in reports.
- `CF-016`: Confirm that no V4/V5 claim is supported only by V2 evidence.

## 20. Suggested execution order and decision checkpoints

| Stage | First deliverable | Decision checkpoint |
|---|---|---|
| M0 | Schema fixtures + evaluator harness | Can the system reject invalid evidence? |
| M1 | AI-coding benchmark report | Is any held-out transfer gain measurable? |
| M2 | Persistent learning / slicing report | Does retained method knowledge help later tasks? |
| M3 | Negative-knowledge / reactivation report | Does failure memory help without unsafe suppression? |
| M4 | Attractor-guided search report | Does directional evidence improve matched search? |
| M5 | Recipient relay + cross-domain report | Does conditional method transfer survive independent reuse? |
| M6 | Autonomous method-acquisition report | Is the learning policy itself improving? |

Stages may overlap for engineering efficiency, but **claim promotion must respect the evidence gates**. There is no obligation to continue to M6 if M1–M5 yield null results or unacceptable safety/cost trade-offs.

## 21. Immediate low-cost implementation backlog

1. Create canonical MTU/MTR JSON schemas and negative fixtures.
2. Implement append-only Learning Ledger with stable method versions.
3. Curate a small, contamination-checked AI-coding task-family benchmark.
4. Add evaluator-private tests for cancellation, idempotency, and recovery.
5. Run B0–B3 before adding MET complexity to establish a credible ceiling.
6. Introduce MTU-only and MTR-aware ablations one at a time.
7. Publish a pilot report, including failed runs and complete cost accounting.
8. Decide whether the next discriminating test should concern segmentation, negative knowledge, or persistence.

This backlog is a **proposal**, not a report of completed implementation.

## 22. Explicit leftovers

The following remain open at v0.1.0:

- No canonical, executable cross-SPEC schema bundle is asserted to exist.
- No independent MET benchmark results are asserted to exist.
- No experimentally established MET advantage over strong LLM/tool baselines is asserted.
- No general proof of DMT or attractor convergence is asserted.
- No verified cross-domain method-transfer superiority is asserted.
- No verified autonomous method-learning-policy improvement is asserted.
- No safety certification for real-world robot or scheduling deployment is asserted.
- Statistical power, task counts, hardware budgets, and exact acceptance thresholds must be preregistered for each experiment rather than fabricated in this roadmap.
- Canonical conformance numbering must be reconciled against the six SPEC files before an implementation claims compliance.

## 23. Related repository documents

**Core research:** `research/MET-001-From-Parameter-to-Method-Learning.md` through `research/MET-008-Method-Learning-Loop-and-Relay.md`.

**Specifications:**

- `specifications/SPEC-001-Method-Transfer-Unit-IR.md`
- `specifications/SPEC-002-Method-Transfer-Residual.md`
- `specifications/SPEC-003-Method-Relation-and-Localization.md`
- `specifications/SPEC-004-Directional-Method-Transfer.md`
- `specifications/SPEC-005-Method-Learning-Loop.md`
- `specifications/SPEC-006-Validation-and-Conformance.md`

**Cases:** `cases/CASE-001-AI-Coding-Method-Transfer.md` through `cases/CASE-005-Scheduling-Method-Relay.md`.

**Extensions:** `extensions/EXT-001-LLM-Latent-Method-Intelligence.md` through `extensions/EXT-006-Autonomous-Method-Evolution.md`.

**Repository governance:** `TESTABLE-HYPOTHESES.md`, `OPEN-QUESTIONS.md`, `FUTURE-DIRECTIONS.md`, `CLAIMS-AND-EVIDENCE.md` (when created), and `BASELINES-AND-RELATED-WORK.md` (when created).

## 24. Closing criterion

The objective of this roadmap is not to guarantee that MET will succeed. It is to make the program **falsifiable, inspectable, reproducible, and useful for future relay**. A clear negative result, a carefully bounded positive result, or a discovered mismatch between the proposed representation and real task behavior can each be a valuable research outcome.

**A validated method-learning claim requires independently verified, held-out, cost-accounted evidence of improved future method acquisition or transfer—not merely a compelling architecture.**

---

*MET v0.1.0 — Research proposal. Authors: Sizhe Tan & GPT-Obot. This document is a roadmap for future validation, not a report of completed experiments.*
