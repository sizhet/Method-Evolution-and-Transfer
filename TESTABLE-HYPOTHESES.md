# TESTABLE HYPOTHESES — Method Evolution and Transfer (MET)

**Project:** Method Evolution and Transfer (MET)  
**Version:** v0.1.0 — Research and Relay Piece  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Status:** Proposed, falsifiable hypotheses; experiments not yet executed  
**License:** Apache-2.0 (repository-level intended license)

> **Scientific boundary.** This registry describes experiments that *could* support or weaken MET claims. It reports **no completed trials, observed effect sizes, empirical superiority, or demonstrated autonomous learning**. An implementation passing a structural specification is not evidence of transfer benefit.

---

## 1. Purpose

MET investigates whether an AI system can make selected problem-solving methods into durable, conditional, inspectable, testable, and transferable learning assets. This document turns that program into falsifiable hypotheses and specifies the minimum evidence required to discuss results responsibly.

Four different claims must remain separate:

1. **Representation:** a Method Transfer Unit (MTU) and its contracts can be expressed and checked.
2. **Task competence:** a system can solve a target task.
3. **Method transfer:** a source-derived method contributes to solving a genuinely new target task.
4. **Persistent method learning:** accumulating validated method assets improves later learning or transfer, under controlled budgets and against strong alternatives.

Success at an earlier level does not establish a later one. Autonomous method evolution is a further, more demanding research question.

## 2. Registry conventions and evidence rules

Each hypothesis has a stable ID (`MET-H001` onward), priority (`P0` foundational, `P1` structural, `P2` directional/collective, `P3` autonomous), an intervention, a comparator, observable endpoints, and an explicit weakening condition. The **null hypothesis** is no practically meaningful benefit after cost, risk, and uncertainty are accounted for; where applicable, an alternative hypothesis predicts improvement.

**Evidence statuses:** `PROPOSED`, `PROTOCOL-READY`, `RUNNING`, `SUPPORTED-WITH-LIMITS`, `NOT-SUPPORTED`, `INCONCLUSIVE`, `REPLICATED`. All entries in this initial release are `PROPOSED`. `SUPPORTED-WITH-LIMITS` must identify a particular task distribution, model, budget, and evaluation procedure; it must not be generalized without additional evidence.

**Validation ladder:** V0 conceptual plausibility; V1 structural conformance; V2 independent task acceptance; V3 held-out transfer; V4 persistent improvement over subsequent tasks; V5 bounded autonomous improvement of the *method-learning process*. This ladder is an experimental shorthand; use the authoritative profile and gate definitions in [`SPEC-006`](specifications/SPEC-006-Validation-and-Conformance.md) for implementation. No level is presumed achieved.

**Attribution:** a transfer claim requires evidence that the *specific method asset* mattered. A simple task win or favorable generated explanation is insufficient. Randomized method-asset availability, shuffled/irrelevant assets, matched retrieval baselines, and ablation tests should be used where feasible.

## 3. Common experimental protocol

### 3.1 Unit of evaluation

A unit is a target task instance with a declared source-method opportunity, environment snapshot, acceptance oracle, cost budget, and independent outcome. Group near-duplicate tasks into families before splitting. The statistical unit must reflect dependency: multiple seeds or runs on one task are not independent task samples.

### 3.2 Data isolation

Partition by task *family*, not merely by individual prompt. Keep source examples and method-induction tasks separate from target evaluation tasks. For persistent learning, use a chronological or sealed task stream with future task families not exposed during asset creation. Log suspected model pretraining contamination and prevent benchmark examples from entering prompts or tool memory during evaluation.

### 3.3 Minimum comparator suite

| Arm | Description | Main confound controlled |
|---|---|---|
| B0 | Strong LLM-only with equivalent instructions and budget | General model capability |
| B1 | LLM + unstructured retrieval of source examples | Retrieval and additional context |
| B2 | LLM + tools, tests, search, and ordinary persistent memory | Tool use and memory |
| B3 | LLM + structured MTU registry, without residual-aware adaptation | Value of representation alone |
| B4 | B3 + explicit MTR and structural localization | Value of residual-aware transfer |
| B5 | B4 + directional search/CDE or Relay as applicable | Incremental value of advanced mechanism |
| D | Strong domain-specific solver or established method | Domain algorithm competitiveness |

Use only applicable arms, but explain exclusions. Equalize or explicitly account for model, prompts, access to tools, wall-clock, tokens, candidate attempts, test invocations, and compute. Domain solvers may have different resource profiles; compare quality–cost frontiers rather than claiming artificial equality.

### 3.4 Primary and secondary outcomes

Primary: independently verified target success, held-out transfer success, and **net persistent learning delta** on later tasks. Secondary: time-to-validated-solution, compute/tokens, number of failed candidates, human intervention, negative-transfer rate, constraint violations, method-reuse coverage, calibration, and relay-recipient success. Report both unconditional success and conditional success given attempted transfer.

For an evaluation stream `T`, a candidate net measure is:

`NetDelta(T) = Utility_MET(T) - Utility_best_comparator(T) - Explicit_Method_Overhead(T)`

This is a *measurement template*, not a universal scalar. Define utility and conversion of overhead to the same units **before** evaluation; otherwise report a multi-objective frontier rather than combining incompatible quantities. Avoid double-counting overhead already reflected in time or monetary cost.

### 3.5 Statistical design

Pre-register the primary endpoint, minimum practically important difference, stopping rule, task-family strata, and planned exclusions. Use paired tasks and seeds where appropriate, cluster uncertainty by task family, report confidence intervals and raw denominators, and correct or clearly label exploratory multiple comparisons. A non-significant result is not proof of equivalence. When seeking equivalence or non-inferiority, specify margins and use an appropriate design. Replication should vary model families, task families, and evaluators.

### 3.6 Safety and validation independence

No generated answer, LLM self-critique, or favorable heuristic score substitutes for an independent acceptance oracle. In physical domains, begin with simulation and safety constraints; no real-world deployment is authorized by these hypotheses. A failure to prove infeasibility must never be logged as proven `No Branch`. Reactivation requires explicit trigger and revalidation.

---

## 4. P0 — Foundational method-learning hypotheses

### MET-H001 — Explicit MTUs improve held-out transfer beyond retrieval

**Claim.** On task families with reusable procedures and changing local constraints, an MTU registry with explicit applicability and invariants improves independently verified held-out transfer relative to equal-budget unstructured source retrieval.

- **Intervention:** B3, with source methods extracted before targets are revealed.
- **Comparators:** B0, B1, B2; same underlying LLM and source-information access.
- **Primary endpoint:** percentage of held-out target tasks passing independent acceptance.
- **Secondary:** time, token/tool cost, violated invariants, negative transfer.
- **Discriminating test:** shuffle MTU-to-task associations while preserving context size; true transfer should degrade.
- **Weakening result:** no practically meaningful gain after overhead, or gains reproduced by B1/B2 with equivalent information.
- **Status:** PROPOSED. **Priority:** P0. **Links:** OQ-001–005; CASE-001; SPEC-001/006.

### MET-H002 — Explicit residuals improve adaptation decisions

**Claim.** Separating Applicability, Transformation, and Validation Residuals improves adaptation success or risk calibration relative to a structured method registry without residuals.

- **Intervention:** B4, with explicit residual estimates, closure evidence, and unresolved leftovers.
- **Comparator:** B3 and matched generic checklists.
- **Primary endpoint:** verified adaptation success at matched resource budgets.
- **Secondary:** calibration of predicted adaptation risk, invalid reuse rate, false residual closure.
- **Ablation:** remove each residual class separately; compare against a single undifferentiated “gap” field.
- **Weakening result:** no gain or residual taxonomy adds complexity without improving decisions.
- **Status:** PROPOSED. **Priority:** P0. **Links:** OQ-009/010; SPEC-002; CASE-001/004.

### MET-H003 — Structural localization exceeds semantic retrieval on dependency-sensitive tasks

**Claim.** Typed method relations and dependency-aware localization improve identification of valid reuse points where interface names are misleading or constraints propagate through multiple components.

- **Intervention:** MTU + UTN-style alignment + Method Relation Graph (MRG) + Calling Graph/differential dependency evidence.
- **Comparators:** embedding retrieval, lexical retrieval, code search, and B3 without typed relations.
- **Primary endpoint:** precision/recall of independently annotated valid reuse sites, plus downstream task acceptance.
- **Secondary:** localization latency, false positives, propagation-coverage errors.
- **Negative controls:** renamed symbols with preserved semantics; similar names with incompatible contracts.
- **Weakening result:** retrieval alone matches performance after costs, or typed relations mislead more than they help.
- **Status:** PROPOSED. **Priority:** P0. **Links:** OQ-011–013; SPEC-003; CASE-001.

### MET-H004 — Method learning produces a durable future-task delta

**Claim.** A system that consolidates independently validated MTUs from earlier tasks learns later, unseen tasks more efficiently than matched systems with no persistent assets or ordinary unstructured memory.

- **Intervention:** chronological Method Learning Loop with versioned Learning Ledger and validated promotion gates.
- **Comparators:** reset-state B0, B2 with ordinary memory, and B3 with static assets.
- **Primary endpoint:** cumulative independently validated success at a fixed total resource budget across a sealed task stream.
- **Secondary:** marginal cost per later success, regret, transfer success by task age, maintenance burden.
- **Discriminating test:** compare frozen versus accumulated assets and ablate earlier ledger events.
- **Weakening result:** gains vanish with matched memory, context, or total compute; asset accumulation causes degradation.
- **Status:** PROPOSED. **Priority:** P0. **Links:** OQ-001–004/033; MET-008; SPEC-005/006.

### MET-H005 — Independent validation prevents false method promotion

**Claim.** Independent acceptance checks and evidence-scoped promotion reduce the rate of invalid or unsafe methods entering the reusable registry.

- **Intervention:** strict promotion gate requiring independent V2/V3 evidence as appropriate.
- **Comparator:** self-assessed promotion or tests authored and evaluated by the same agent.
- **Primary endpoint:** invalid promoted assets per 100 promotions, adjudicated by a separate evaluator.
- **Secondary:** false rejection, evaluation cost, latency to useful promotion.
- **Weakening result:** no meaningful reduction in invalid promotions, or validation cost overwhelms the benefit.
- **Status:** PROPOSED. **Priority:** P0. **Links:** OQ-035/036; SPEC-005/006.

## 5. P1 — Representation, segmentation, and negative knowledge

### MET-H006 — Adaptive segmentation improves cross-context reuse

**Claim.** Evidence-driven split, merge, parameterize, specialize, substitute, and rebound operations produce MTUs with better held-out reuse than fixed trace-based segmentation.

- **Intervention:** Adaptive Method Segmentation using execution, state–constraint, and learning-history slices.
- **Comparators:** fixed function boundaries, fixed-length traces, manually curated modules, B3.
- **Primary endpoint:** valid transfer rate across task families at matched asset complexity.
- **Secondary:** number/size of units, composition failures, maintenance cost.
- **Ablation:** disable one slicing view or one boundary operation at a time.
- **Weakening result:** boundary adaptation gives no generalization benefit or fragments methods into unmaintainable pieces.
- **Status:** PROPOSED. **Priority:** P1. **Links:** OQ-005–008; EXT-002; CASE-002.

### MET-H007 — Scoped negative knowledge reduces repeated failures

**Claim.** Reusing failure records with explicit assumptions and evidence reduces repeated invalid attempts without incorrectly suppressing feasible alternatives.

- **Intervention:** Negative Knowledge Records (NKR) linked to MTUs and contexts.
- **Comparators:** no failure memory, free-text failure notes, global blacklists.
- **Primary endpoint:** repeated invalid attempts and missed feasible solutions, reported jointly.
- **Secondary:** false pruning, runtime, memory growth, evidence quality.
- **Negative controls:** deliberately changed constraints under which formerly failing methods become valid.
- **Weakening result:** fewer retries but more missed valid solutions, or no gain over ordinary notes.
- **Status:** PROPOSED. **Priority:** P1. **Links:** OQ-018–020; EXT-003.

### MET-H008 — Conditional reactivation restores useful search branches

**Claim.** Trigger-based reactivation of previously closed branches improves success after relevant environment or method changes, while preserving proof-backed safety exclusions.

- **Intervention:** scoped No Branch status with reactivation triggers and independent rechecks.
- **Comparators:** permanent pruning, always-reopen, heuristic reopen without proof scope.
- **Primary endpoint:** valid recoveries after controlled changes, alongside unsafe reopen rate.
- **Secondary:** wasted exploration, termination, revalidation cost.
- **Safety gate:** never override a still-valid proof of infeasibility or hard safety prohibition.
- **Weakening result:** reactivation adds search cost without recovery, or improperly reopens prohibited states.
- **Status:** PROPOSED. **Priority:** P1. **Links:** OQ-018–020; CASE-002; EXT-003.

### MET-H009 — MTU contracts predict transfer failures better than labels

**Claim.** Explicit preconditions, invariants, state interfaces, and evidence predict whether a candidate method can transfer more accurately than natural-language method names or surface similarity.

- **Intervention:** contract-aware applicability classifier using declared MTU fields.
- **Comparators:** title/description matching, embedding similarity, LLM-only suitability judgment.
- **Primary endpoint:** calibrated prediction of actual independently adjudicated transfer validity.
- **Secondary:** Brier score, precision at high confidence, abstention effectiveness.
- **Weakening result:** contracts do not improve calibration or are too costly to obtain reliably.
- **Status:** PROPOSED. **Priority:** P1. **Links:** OQ-005/006/010; SPEC-001/002.

## 6. P2 — Directional search, physical transfer, and strategy

### MET-H010 — Method attractors improve search efficiency under bounded conditions

**Claim.** Conditional success-pattern attractors improve the quality–cost frontier of search in unfamiliar tasks, compared with generic heuristics and standard domain solvers.

- **Intervention:** directional method transfer with applicability-scoped attractor features and DTR.
- **Comparators:** unguided search, conventional heuristic search, learned policy/value guidance, domain engines.
- **Primary endpoint:** optimality gap or win/solve rate under fixed compute and identical search rules.
- **Secondary:** node expansions, tactical blunders, attractor misapplication, calibration.
- **Testbed:** exhaustively solvable toy games first; chess endgames later with independent engine adjudication.
- **Weakening result:** no advantage over strong heuristics or systematic attraction to strategically losing states.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-014–017; CASE-003; EXT-004.

### MET-H011 — Non-monotonic directional search is necessary in some transfers

**Claim.** In task classes where feasible solutions require temporary movement away from a selected success-pattern metric, multi-step non-monotonic search outperforms greedy monotonic attraction.

- **Intervention:** bounded CDE-style search allowing justified negative intermediate progress.
- **Comparators:** greedy attractor descent, matched beam search without directional residual, ordinary search.
- **Primary endpoint:** success rate on pre-constructed instances with proven temporary regressions.
- **Secondary:** exploration cost, invalid-state rate, termination.
- **Weakening result:** no improvement after matching search width/depth, or search complexity dominates.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-015/017; EXT-004.

### MET-H012 — Strategy MTUs transfer search policies across task families

**Claim.** Representing *when and why to select, revise, or abandon a method* as a Strategy MTU improves later strategy selection beyond a fixed heuristic or unstructured experience log.

- **Intervention:** evidence-scoped Strategy MTUs with failure/abstention conditions.
- **Comparators:** fixed policies, prompt-only strategy advice, ordinary reinforcement/policy-learning baseline where feasible.
- **Primary endpoint:** held-out task utility under matched compute.
- **Secondary:** strategy switching errors, adaptation latency, robustness under adversarial shifts.
- **Weakening result:** apparent improvement attributable to more search or model context rather than transferable strategy assets.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-016; CASE-003; EXT-004.

### MET-H013 — Physical invariants constrain valid method transfer

**Claim.** Encoding physical invariants and boundary conditions in MTUs/MTRs reduces invalid transfer from one mechanical system to another.

- **Intervention:** contract-aware beam method transfer with explicit boundary-condition residuals.
- **Comparators:** formula retrieval, LLM-only derivation, conventional symbolic/numerical solvers.
- **Primary endpoint:** proportion of derived solutions satisfying governing equation, boundary conditions, equilibrium, and independent reference solution.
- **Secondary:** derivation effort, false confidence, error propagation.
- **Cases:** simply supported to cantilever, then propped cantilever with compatibility constraints.
- **Weakening result:** no improvement beyond established mechanics solvers or failure to preserve basic invariants.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-021/022; CASE-004.

### MET-H014 — Robot recovery methods transfer under scoped recoverability

**Claim.** Recovery MTUs with explicit recoverable-state sets and safety constraints improve adaptation to unseen postures or perturbations relative to matched control and hierarchical-policy baselines.

- **Intervention:** multi-scale recovery MTUs plus residual-aware selection and simulation validation.
- **Comparators:** fixed recovery policy, retrained policy, hierarchical skills, model-predictive control where appropriate.
- **Primary endpoint:** safe recovery success on held-out perturbation distributions.
- **Secondary:** falls, constraint violations, energy/time, transfer adaptation budget.
- **Weakening result:** no improvement or unsafe overgeneralization of recoverable states.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-023; CASE-002.

### MET-H015 — Scheduling methods relay across constraint changes

**Claim.** A validated scheduling MTU and its adaptation evidence improve solving related but nonidentical scheduling instances, without disguising infeasibility.

- **Intervention:** relay of method/constraint templates and residuals between scheduling agents.
- **Comparators:** fresh optimization, warm starts, standard solver reuse, generic memory, LLM+solver.
- **Primary endpoint:** feasible solution quality versus runtime on held-out instances.
- **Secondary:** optimality bounds, false feasibility claims, number of vehicles, service-time burden.
- **Weakening result:** conventional warm starts or solvers match results, or relay violates hard constraints.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-024; CASE-005.

## 7. P2 — Collective method relay and evidence governance

### MET-H016 — Recipient-side revalidation prevents relay-induced errors

**Claim.** A recipient that rechecks MTU assumptions, residuals, provenance, and acceptance criteria before reuse has fewer invalid transfers than a recipient that trusts sender success reports.

- **Intervention:** structured Relay Package plus independent recipient-side validation.
- **Comparators:** raw answer relay, unstructured explanation relay, trusted-MTU relay without revalidation.
- **Primary endpoint:** recipient transfer validity under deliberately shifted conditions.
- **Secondary:** false acceptance, abstention, validation overhead, provenance completeness.
- **Weakening result:** no safety or accuracy benefit, or excessive validation cost for intended use.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-025–027; EXT-005.

### MET-H017 — Collective relay yields cumulative cross-agent improvement

**Claim.** Multiple agents exchanging independently validated method assets improve future held-out performance beyond equally resourced agents sharing only raw traces, retrieval memory, or model outputs.

- **Intervention:** versioned, provenance-preserving method relay with relay-back corrections.
- **Comparators:** isolated agents, shared document store, shared trajectories, centralized single-agent memory.
- **Primary endpoint:** cumulative verified task success per total group compute on a sealed multi-agent task stream.
- **Secondary:** method conflict rate, version churn, negative-transfer rate, recipient revalidation cost.
- **Discriminating test:** withhold a subset of high-value validated MTUs and assess causal contribution.
- **Weakening result:** no net group advantage or increasing coordination overhead and contamination.
- **Status:** PROPOSED. **Priority:** P2. **Links:** OQ-025–028; EXT-005.

## 8. P3 — Autonomous method evolution

### MET-H018 — Autonomous question selection improves method discovery

**Claim.** A bounded agent that selects which method gaps to investigate obtains more validated, transferable method assets per resource unit than fixed or random investigation schedules.

- **Intervention:** AQSI-style question generation and prioritization from MTR/ledger evidence.
- **Comparators:** random selection, expert fixed curriculum, uncertainty sampling, active-learning baselines.
- **Primary endpoint:** independently validated new MTUs yielding held-out transfer per total budget.
- **Secondary:** redundant questions, false novelty, question-selection overhead.
- **Weakening result:** no benefit over active-learning baselines or reward hacking via easy but low-value tasks.
- **Status:** PROPOSED. **Priority:** P3. **Links:** OQ-029; EXT-006.

### MET-H019 — A system can improve its method-learning policy, not merely its method inventory

**Claim.** Under a fixed, independently evaluated future-task distribution, modifying the *policy for extracting, segmenting, localizing, validating, or selecting methods* yields gains beyond adding more stored methods.

- **Intervention:** bounded policy updates with immutable baseline snapshots and rollback.
- **Comparators:** frozen learning policy with growing registry, static registry, extra search/compute.
- **Primary endpoint:** improvement in acquisition efficiency and held-out transfer after controlling for inventory size and compute.
- **Secondary:** regression rate, stability, policy-update cost, rollback frequency.
- **Crucial ablation:** freeze inventory while testing policy improvements; then freeze policy while growing inventory.
- **Weakening result:** all gains explained by additional assets, more compute, or evaluator leakage.
- **Status:** PROPOSED. **Priority:** P3. **Links:** OQ-030/031; EXT-006.

### MET-H020 — Autonomous evolution can remain bounded, auditable, and reversible

**Claim.** A constrained method-evolution loop can preserve safety/authorization boundaries, provenance, termination budgets, and rollback while exploring new method structures.

- **Intervention:** policy-controlled CDE loop with bounded candidate generation, validation gates, immutable event ledger, and rollback.
- **Comparators:** unconstrained autonomous search and fixed manual workflows.
- **Primary endpoint:** conformance violations per evolution episode and proportion of reproducibly accepted changes.
- **Secondary:** termination, cost, recovery after invalid proposals, human-review load.
- **Weakening result:** uncontrolled loops, silent constraint drift, unverifiable self-approval, or irrecoverable state changes.
- **Status:** PROPOSED. **Priority:** P3. **Links:** OQ-031/032; EXT-006; SPEC-006.

---

## 9. Hypothesis-to-document and case matrix

| Hypothesis IDs | Main concern | Primary research artifacts | Suggested case |
|---|---|---|---|
| H001–H005 | Foundational transfer, residuals, localization, persistence, evidence | MET-001–004, MET-008; SPEC-001–003, 005–006 | CASE-001 |
| H006–H009 | Segmentation, negative knowledge, reactivation, contracts | EXT-002–003; SPEC-001–002, 005 | CASE-001, CASE-002 |
| H010–H012 | Attractors, directional search, strategy | MET-007; SPEC-004; EXT-004 | CASE-003 |
| H013 | Physics-constrained transfer | MET-003–004; SPEC-002–003 | CASE-004 |
| H014 | Safe action recovery | MET-002, MET-006; EXT-002–003 | CASE-002 |
| H015 | Scheduling transfer | MET-008; EXT-005 | CASE-005 |
| H016–H017 | Recipient validation and collective learning | MET-008; SPEC-005–006; EXT-005 | CASE-005 |
| H018–H020 | Autonomous question, policy, and bounded evolution | MET-006/008; EXT-006 | Multi-case benchmark |

The matrix is a proposed linkage, not a claim that the cited documents contain completed experimental evidence.

## 10. Five first experiments, in execution order

### E1 — AI Coding: method transfer versus retrieval (P0)

**Primary hypotheses:** H001, H002, H003, H005.  
**Tasks:** synchronous-to-asynchronous API adaptation, cancellation, idempotency, retries, partial failure, and interface contract changes.  
**Protocol:** construct source/target task families with sealed held-out targets; run B0–B4 with matched tools and cost accounting; independent test harness includes concurrency races and negative controls.  
**Decision gate:** only proceed to larger claims if a practically meaningful transfer gain survives strong B2 and retrieval comparisons and does not inflate invalid behavior.

### E2 — Persistent learning stream (P0)

**Primary hypothesis:** H004.  
**Protocol:** pre-register a chronological stream of related-but-nonidentical tasks; freeze evaluation tasks; compare validated method accumulation with ordinary persistent memory and reset controls; track every ledger promotion and rollback.  
**Decision gate:** evidence must show future-task gains attributable to earlier validated assets, not simply more tokens or repeated exposure.

### E3 — Segmentation and failure knowledge (P1)

**Primary hypotheses:** H006–H009.  
**Protocol:** compare fixed and adaptive MTU boundaries; introduce controlled changes that make previously invalid methods valid; audit false pruning and reactivation.  
**Decision gate:** adaptive boundaries and scoped failure knowledge must improve the quality–cost frontier without unacceptable false exclusion.

### E4 — Directional attractors on solvable small games (P2)

**Primary hypotheses:** H010–H012.  
**Protocol:** start with small deterministic games whose optimal values can be computed; generate attractors from source positions only; compare greedy, non-monotonic, ordinary search, and strong heuristic search at matched node budgets.  
**Decision gate:** proceed to chess only if directionality adds measurable value beyond strong search baselines.

### E5 — Cross-agent relay with changed constraints (P2)

**Primary hypotheses:** H015–H017.  
**Protocol:** one agent derives a validated scheduling method; another receives either a structured relay package or baseline memory, then solves changed instances with independent constraint checking and a domain solver reference.  
**Decision gate:** evidence must show recipient-side value net of communication and revalidation overhead.

P3 experiments should not be described as validated autonomous method learning before P0/P1 instrumentation and independent evaluators are mature.

## 11. Minimum machine-readable experiment record

The following JSON is a **proposed illustrative schema instance**, not an executed experiment or certified schema:

```json
{
  "experiment_id": "MET-E1-EXAMPLE",
  "hypothesis_ids": ["MET-H001", "MET-H002"],
  "status": "PROPOSED",
  "protocol_version": "0.1.0-draft",
  "task_family": "async-api-adaptation",
  "split_manifest_hash": "TO_BE_COMPUTED",
  "model_and_tool_manifest": "TO_BE_RECORDED",
  "arms": ["B0", "B1", "B2", "B3", "B4"],
  "budget_policy": "PRE_REGISTER_BEFORE_RUN",
  "independent_oracle": "TO_BE_IMPLEMENTED",
  "primary_endpoint": "verified_held_out_transfer_rate",
  "minimum_important_difference": "TO_BE_PRE_REGISTERED",
  "raw_result_location": null,
  "analysis_code_location": null,
  "result_status": "NOT_RUN",
  "known_leftovers": [
    "Task-family split not finalized",
    "Independent test harness not implemented",
    "No empirical measurements available"
  ]
}
```

Every actual run should also record task and source IDs, asset versions, random seeds, environment and dependency hashes, prompt/tool transcripts as permitted, candidate traces, test outcomes, time and resource usage, evaluator identity, and exclusions. Sensitive information and proprietary code must be redacted or handled under explicit access controls; redaction must be disclosed as a reproducibility limitation.

## 12. Claim–evidence ledger template

| Field | Required content |
|---|---|
| Claim ID | Stable MET-H identifier and exact scope |
| Intervention | Method assets and algorithm versions |
| Comparator | Strongest applicable matched baseline |
| Dataset | Source/target family split and contamination audit |
| Oracle | Independent, versioned acceptance procedure |
| Metric | Pre-registered primary endpoint and practical margin |
| Outcome | Raw numerator/denominator, uncertainty, costs |
| Attribution | Ablations and negative controls |
| Failure modes | Negative transfer, invalid reuse, unsafe outcomes |
| Replication | Independent rerun and environment manifest |
| Decision | Supported with limits / not supported / inconclusive |
| Leftover | What remains unverified and why |

Claims must be narrowed when evidence covers only one task family, model, or budget. A favorable anecdote can motivate a hypothesis but cannot satisfy the ledger.

## 13. Stop, revise, and abandon criteria

MET is a research program, not a premise that must succeed. The following outcomes should trigger explicit revision:

- **No benefit over strong B2:** narrow claims to interpretability, auditability, or specialized contexts rather than general performance advantage.
- **Benefit disappears after cost accounting:** report the method as a research structure, not an efficiency improvement.
- **Frequent negative transfer:** strengthen applicability contracts, abstention, and residual calibration; consider restricting deployment.
- **Method assets cannot be independently validated:** suspend claims of validated transfer and focus on oracle design.
- **Persistent gains explained by ordinary memory:** revise the claim from “method learning” to “effective memory organization,” unless additional causal evidence emerges.
- **Attractor search loses to established heuristics:** keep attractors as an interpretive hypothesis or a niche heuristic; do not imply general search superiority.
- **Collective relay adds overhead without cumulative gain:** restrict claims to provenance and collaboration, not learning acceleration.
- **Autonomous evolution violates safety or rollback:** stop the autonomy experiment, preserve evidence, and return to bounded human-reviewed evaluation.

Negative findings and inconclusive trials should be published alongside positive ones. No Branch records must distinguish proven impossibility, conditional invalidity, and incomplete search.

## 14. Threats to validity

**Construct validity:** “method” and “learning” may be defined too broadly; method extraction may merely relabel a solution trace. Counter with operational MTU contracts, transfer ablations, and future-task endpoints.

**Internal validity:** MET arms may receive more tokens, tests, tools, or source data. Match budgets, randomize conditions, and report full overhead.

**External validity:** a successful AI Coding study does not prove robot or physical-system transfer. Report domain boundaries and conduct independent cross-domain tests.

**Evaluation validity:** LLM judges may reward plausible descriptions instead of correct behavior. Use deterministic tests, proof obligations, or independent domain solvers where possible.

**Contamination:** pretrained knowledge or near-duplicate benchmarks can masquerade as transfer. Use newly constructed task families, family-level splitting, and explicit leakage audits.

**Researcher degrees of freedom:** adaptive task selection, post-hoc metric changes, and selective reporting inflate apparent gains. Pre-register and preserve all trials.

**Selection bias:** only successful method assets may be counted. Include extraction failures, rejected assets, failed transfers, and maintenance costs in denominators.

## 15. Conformance versus empirical support

The specifications define proposed machine-checkable interfaces and governance rules. Conformance to an MTU schema, MTR lifecycle, or Learning Ledger is **necessary for a particular implementation profile** but **not sufficient** for any H001–H020 empirical claim. Conversely, a non-MET baseline may achieve superior task performance without conforming to MET structures; this must be reported fairly.

Use [`SPEC-006`](specifications/SPEC-006-Validation-and-Conformance.md) for detailed conformance requirements and validation profiles; [`VALIDATION-ROADMAP.md`](VALIDATION-ROADMAP.md) for planned execution gates once that file is available; [`CLAIMS-AND-EVIDENCE.md`](CLAIMS-AND-EVIDENCE.md) for evidence status once populated. References to planned files do not imply their present existence.

## 16. Relationship to the five cases

- **CASE-001 — AI Coding:** best initial test of H001–H005, with executable acceptance tests and comparatively low physical risk.
- **CASE-002 — Robot Recovery:** tests recoverability, method segmentation, safety, and negative knowledge (H006–H008, H014); simulation first.
- **CASE-003 — Chess and Success Attractors:** tests directional search and strategy transfer (H010–H012); independent game engines and exhaustive toy games.
- **CASE-004 — Beam Boundary Conditions:** tests preservation of physical invariants and conditional method transfer (H002, H009, H013).
- **CASE-005 — Scheduling Method Relay:** tests constraint-aware method reuse and multi-agent relay (H015–H017); compare with operations-research solvers.

## 17. Explicit leftovers at v0.1.0

1. No implementation of a canonical MTU/MTR validator is asserted here.
2. No independent task benchmark or held-out task-family manifest has been released with this document.
3. No power analysis, sample size, or practical-effect threshold has been finalized; these require pilot variance and task-cost estimates.
4. No completed experiments or quantitative results are reported.
5. No empirical proof of cross-domain transfer, persistent learning delta, collective learning advantage, or autonomous method evolution is claimed.
6. Method Attractor metrics, residual calibration, and autonomous policy-update controls remain research designs.
7. Physical and safety-critical cases require independent domain expertise, simulation validation, and separate deployment authorization.
8. The proposed registry should be updated when protocols, counterexamples, negative results, or replications become available; never silently overwrite historical claims.

## 18. Reader and Relay invitation

Researchers can contribute by implementing an independent oracle, publishing a matched baseline, constructing a leakage-resistant held-out task family, identifying an invalid method-transfer assumption, or replicating a negative result. Each contribution should state which `MET-H` identifier it addresses and supply the evidence-ledger fields in Section 12.

The strongest useful contribution may be a counterexample: a case where explicit method representation fails, where negative knowledge wrongly excludes a feasible path, or where a mature domain solver makes MET unnecessary. Such results define the actual boundary of the proposed approach.

---

## 19. Companion documents

- [`README.md`](README.md) — research overview and repository navigation.
- [`START-HERE.md`](START-HERE.md) — accessible entry point.
- [`CONTENTS.md`](CONTENTS.md) — document map.
- [`GLOSSARY.md`](GLOSSARY.md) — terminology and distinctions.
- [`OPEN-QUESTIONS.md`](OPEN-QUESTIONS.md) — unresolved research questions.
- [`FUTURE-DIRECTIONS.md`](FUTURE-DIRECTIONS.md) — research priorities and sequencing.
- [`SPEC-006-Validation-and-Conformance.md`](specifications/SPEC-006-Validation-and-Conformance.md) — proposed validation contract.
- [`MET-008-Method-Learning-Loop-and-Relay.md`](research/MET-008-Method-Learning-Loop-and-Relay.md) — learning and relay framework.

**Closing principle:** The goal is not to maximize the number of plausible method-learning claims. It is to make a small number of consequential claims sufficiently precise that they can survive—or fail—independent testing.
