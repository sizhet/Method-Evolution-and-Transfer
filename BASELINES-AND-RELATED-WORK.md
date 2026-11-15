# BASELINES AND RELATED WORK

## Method Evolution and Transfer (MET) — v0.1.0

**Authors:** Sizhe Tan & GPT-Obot  
**Document status:** Research positioning, baseline protocol, and literature map  
**Date:** 2026-11-15  
**Evidence status:** Conceptual synthesis and proposed experimental comparisons; no MET performance result is asserted.

> **Central question.** Does an explicit, evidence-scoped representation of methods and their transfer residuals produce a reproducible improvement in *future method acquisition or transfer*, beyond what can be achieved by strong language models, retrieval, tools, memories, established planning methods, and domain-specific algorithms under comparable budgets?

---

## 1. Purpose and scope

This document positions Method Evolution and Transfer (MET) relative to established and emerging research. It provides a reproducible baseline policy, a map of overlapping ideas, proposed ablations, domain-specific comparators, and criteria for distinguishing a useful integration from a genuinely incremental scientific contribution.

MET is a proposed research framework rather than a demonstrated replacement for parameter learning, retrieval-augmented generation, program synthesis, hierarchical reinforcement learning, case-based reasoning, or classical optimization. Many of its component ideas have precedents. Its central testable proposition concerns whether the *joint organization* of explicit method units, transfer residuals, structural localization, independent validation, learning ledgers, and relay creates a measurable, durable benefit.

The document complements:

- [`README.md`](README.md), [`START-HERE.md`](START-HERE.md), and [`GLOSSARY.md`](GLOSSARY.md).
- [`MET-001-From-Parameter-to-Method-Learning.md`](research/MET-001-From-Parameter-to-Method-Learning.md) through [`MET-008-Method-Learning-Loop-and-Relay.md`](research/MET-008-Method-Learning-Loop-and-Relay.md).
- [`SPEC-006-Validation-and-Conformance.md`](specifications/SPEC-006-Validation-and-Conformance.md).
- [`TESTABLE-HYPOTHESES.md`](TESTABLE-HYPOTHESES.md), [`VALIDATION-ROADMAP.md`](VALIDATION-ROADMAP.md), and [`CLAIMS-AND-EVIDENCE.md`](CLAIMS-AND-EVIDENCE.md).

**Terminology:** MTU = Method Transfer Unit; MTR = Method Transfer Residual; DMT = Directional Method Transfer; DTR = Directional Transfer Residual; MRG = Method Relation Graph; CDE = Constrained Delta Evolution. These are MET research constructs; they should not be mistaken for universally adopted standards.

## 2. What MET is — and is not — claiming

### 2.1 Candidate contributions

1. **Evidence-scoped MTU representation.** A reusable method is represented with its goals, preconditions, state interface, transformation, invariants, adaptation obligations, provenance, and validation evidence.
2. **Explicit MTR accounting.** Transfer is not a binary similarity decision: applicability, transformation, and validation gaps are recorded separately.
3. **Structural method localization.** Candidate methods are retrieved and aligned using task structure, constraints, dependencies, and typed relations, not only semantic proximity.
4. **Directional transfer with guarded search.** Prior successes may provide conditional search directions without supplying a directly reusable solution or guaranteeing convergence.
5. **A closed method-learning ledger.** Proposed methods, attempted adaptations, failed branches, evidence, versions, and future reuse are connected in an auditable history.
6. **Recipient-side relay validation.** An agent receiving a method must independently reassess the method's applicability and obligations in its own context.
7. **Learning the learning process.** A longer-term research question is whether a system can improve its method acquisition policy rather than merely add more stored methods.

These are **candidate contributions or integration hypotheses**, not assertions of priority or experimental superiority. Each must be compared against the closest pre-existing mechanism, not merely against a weak generic model.

### 2.2 Nonclaims

MET does **not** claim that:

- Explicit methods replace neural parameters, learned representations, or in-context reasoning.
- Storing a method automatically constitutes learning or transfer.
- Every natural-language explanation is a faithful representation of a model's internal computation.
- A successful task solution proves reusable method learning.
- A method attractor is a mathematically established dynamical attractor or a convergence guarantee.
- No Branch always denotes proven infeasibility.
- A multi-agent relay is intrinsically superior to a shared database or a strong single agent.
- Autonomous method generation proves autonomous improvement of the learning policy, general intelligence, or consciousness.

## 3. The closest established research families

### 3.1 Transfer learning, representation learning, and meta-learning

Transfer learning studies how knowledge from a source task or domain assists a target task. Meta-learning studies adaptation across tasks and, in some settings, learning procedures that enable faster future learning. MET overlaps directly with both.

**Relevant precedents:** Pan and Yang's survey of transfer learning; Finn, Abbeel, and Levine's model-agnostic meta-learning; Hospedales et al.'s survey of meta-learning. These precedents challenge any suggestion that "learning to learn" or cross-task transfer is new in itself.

**MET-specific question:** Does an explicit, independently validated *method asset* with typed residuals and a persistent ledger improve held-out adaptation relative to representation-only, parameter-update, in-context, and meta-learning baselines?

**Required comparison:** Where applicable, match task distributions, demonstrations, adaptation steps, training data, and inference compute. Distinguish online adaptation, offline meta-training, and durable cross-episode memory.

### 3.2 Case-based reasoning and analogical reasoning

Case-based reasoning retrieves prior cases, adapts them, revises the result, and retains experience. Analogy maps relational structure across domains. These are among the **closest conceptual ancestors** of MTU retrieval, MTR bridging, and method retention.

**Relevant precedents:** Aamodt and Plaza's case-based reasoning cycle; Gentner's structure-mapping theory.

**Overlap:** Retrieve–reuse–revise–retain strongly resembles the proposed MET loop. Structural alignment and adaptation gaps are not novel solely because they are named MTU/MTR.

**Potential distinction to test:** A typed, independently validated residual ledger, explicit negative-knowledge reactivation, and recipient-side conformance may offer operational advantages over a well-engineered case-based reasoning system. This is an empirical hypothesis, not a settled distinction.

**Critical baseline:** Build a case-based reasoning implementation with equivalent structured cases, adaptation rules, validation tools, and storage budget. An unstructured vector database alone is not an adequate substitute for this comparison.

### 3.3 Program synthesis, inductive programming, and program repair

Program synthesis constructs programs from specifications or examples. Program repair modifies implementations while preserving specified behavior. Version control, test suites, contracts, and static analysis already provide many ingredients of explicit method reuse and verification.

**Relevant precedents:** Gulwani's work on program synthesis; Solar-Lezama's sketch-based synthesis; Weimer et al.'s automated program repair; contemporary code agents with repository search and test execution.

**Overlap:** A code-level MTU may resemble a parameterized program template, tactic, recipe, patch, or proof obligation. An MTR may resemble a specification difference or a repair constraint.

**MET-specific question:** Does tracking method-level applicability and validation residuals improve transfer to genuinely new repositories, APIs, and failure modes beyond synthesis/repair systems with equal specifications and tools?

**Required baseline:** Strong synthesis/repair or code-agent pipelines with unit tests, static analysis, search, and revision loops. Do not compare a full MET toolchain with a prompt-only model and call the difference a method-learning gain.

### 3.4 Hierarchical reinforcement learning, options, and skill discovery

Hierarchical RL represents temporally extended actions and reusable skills. The options framework includes initiation sets, internal policies, and termination conditions. This has an especially close correspondence to MTU preconditions, transformations, and completion conditions.

**Relevant precedents:** Sutton, Precup, and Singh's options framework; Bacon, Harb, and Precup's option-critic architecture.

**Overlap:** Skill segmentation, initiation conditions, and termination boundaries are established research topics. MET's adaptive method segmentation should be tested against option discovery and hierarchical policies rather than presented as a first proposal to learn reusable action boundaries.

**Possible incremental focus:** Adding explicit state–constraint and learning-history slices, typed transfer residuals, evidence-scoped reactivation, and cross-agent auditability to a skill library.

**Required baseline:** A competent hierarchical controller or learned skill library, plus domain-appropriate model-based or model-free RL. In robotics, account for simulator access, training trajectories, and hardware safety constraints.

### 3.5 Planning, heuristic search, and classical optimization

AI planning and operations research already use reusable operators, preconditions, state transitions, heuristics, constraints, no-good learning, search pruning, and proof certificates. Directional method transfer must be evaluated in that context.

**Relevant precedents:** STRIPS planning; A*; constraint programming; branch-and-bound; conflict-driven clause learning; Monte Carlo tree search.

**Overlap:** A Method Attractor may function as a learned heuristic or a library of strategic abstractions. CDE-guided exploration may overlap with constrained search and adaptive heuristic selection. Negative knowledge may overlap with learned nogoods, conflict clauses, and tabu memory.

**Key distinction:** MET must show that the proposed representation and transfer process adds measurable value beyond existing heuristic learning, warm starts, constraint learning, and adaptive search. Merely rediscovering these mechanisms under new names is insufficient.

### 3.6 Retrieval-augmented generation, external memory, and agent workflows

Retrieval-augmented generation (RAG), tool-using agents, and long-term agent memory systems already allow models to access prior examples, procedures, traces, and documentation.

**Relevant precedents:** Lewis et al.'s RAG; ReAct; Reflexion; Generative Agents; Toolformer. The exact systems selected for benchmarking must be current and independently reproducible at experiment time.

**Overlap:** Persistent method storage can be a specialized memory architecture. Self-critique and tool-based verification can resemble a method-learning loop.

**Required comparison:** LLM-only, LLM+retrieval, LLM+tools/tests, LLM+episodic memory, LLM+structured procedures, and LLM+MET. Control for access to the same source traces, task descriptions, evaluator, and compute.

**Important caution:** If MET adds tests, search, or extra model calls that baselines lack, an observed improvement does not isolate explicit method learning.

### 3.7 Knowledge graphs, workflow systems, and provenance

Knowledge graphs and workflow engines already represent typed entities, relations, dependencies, lineage, and versioned execution histories. Formal provenance models support traceability of decisions and data transformations.

**Overlap:** MRG resembles a typed knowledge graph; a Learning Ledger resembles event sourcing and provenance tracking; Relay Packages resemble interoperable workflow artifacts.

**Potential contribution:** A unified, transfer-specific schema linking method obligations, validation evidence, negative outcomes, and recipient revalidation. Interoperability and conformance should be evaluated against existing workflow and provenance formats.

### 3.8 Multi-agent learning, federated learning, and collective intelligence

Distributed agents can exchange parameters, experiences, policies, messages, and tools. Multi-agent systems already study coordination, shared memory, communication cost, trust, and nonstationarity.

**Overlap:** Collective Method Relay is not the first concept of sharing reusable procedures or learned experience among agents.

**Distinctive hypothesis:** Evidence-scoped method packages may enable more reliable transfer and conflict resolution than answer-only messages or opaque shared memories. Compare against shared retrieval, shared databases, federated/centralized training where appropriate, and a strong single-agent system with equal aggregate compute.

## 4. Concept-by-concept overlap map

| MET construct | Closest related ideas | What must be demonstrated beyond them |
|---|---|---|
| MTU | Options, program templates, skills, cases, planning operators | Better conditional reuse and auditability |
| MTU slicing | Program slicing, skill discovery, hierarchical RL | Improved transfer under changing constraints |
| MTR | Adaptation cost, domain shift, specification diff, repair obligations | Better prediction and closure of transfer gaps |
| Structural localization | Analogy, graph matching, case retrieval, dependency analysis | Better relevant-method selection at matched cost |
| MRG | Knowledge graphs, call graphs, workflow DAGs | More reliable method composition and versioned transfer |
| DMT / DTR | Heuristic search, analogical transfer, value guidance | Generalization to unseen task structures |
| Method Attractor | Strategic templates, learned heuristics, subgoal abstractions | Positive net benefit without brittle fixation |
| Negative knowledge | Nogoods, counterexamples, failure memory, tabu search | Safer scoped pruning and useful reactivation |
| Method Learning Loop | Case-based reasoning cycle, agent reflection, continual learning | Durable held-out method-acquisition gain |
| Learning Ledger | Event sourcing, provenance, experiment tracking | Causal attribution and reproducible relay |
| Collective Relay | Shared memory, multi-agent messaging, policy sharing | Recipient-validated benefit at matched resources |
| Autonomous evolution | Meta-learning, AutoML, self-improvement loops | Improvement of learning policy, not merely candidate count |

**Interpretation rule:** This table is a map of possible overlap, not an exhaustive novelty or patent search. A formal priority claim requires a separately verified literature review.

## 5. Baseline ladder and experimental arms

Use the strongest relevant comparator, not only the simplest one. Suggested common arms:

- **B0 — Strong direct model:** A capable LLM with carefully tuned prompts, examples, and the same task budget.
- **B1 — Retrieval:** B0 plus retrieval over the same source artifacts and histories available to MET.
- **B2 — Tools and verification:** B0 plus execution tools, tests, iterative repair, and comparable evaluator access.
- **B3 — Generic persistent memory:** B2 plus unstructured or episodic long-term memory, with matched capacity.
- **B4 — Structured method baseline:** B2 plus structured recipes/cases/options, with adaptation and validation, but without MET-specific residual/relay mechanisms.
- **B5 — MET core:** B4 plus MTU, typed MTR, structural localization, and evidence-scoped ledger.
- **B6 — MET directional:** B5 plus DMT, DTR, and CDE-guided search where applicable.
- **B7 — MET collective:** B5/B6 plus recipient-side Relay Package validation and feedback.
- **BD — Domain specialist:** Strong domain-specific algorithm or solver; the label denotes a family, not a single universal system.

The **primary incremental contrast** should usually be B5 versus B4, because B4 controls for the benefits of structured procedures and storage. B5 versus B0 is informative for practical deployment but does not isolate the proposed mechanism.

### 5.1 Equal-resource comparison

Match or report, at minimum:

1. Model weights/version, decoding configuration, and available context window.
2. Total input/output tokens and model calls.
3. Wall-clock latency, CPU/GPU time, tool invocations, and solver time.
4. Number of source demonstrations, training tasks, and retrieved artifacts.
5. Test/evaluator access and number of feedback rounds.
6. Human intervention, manual labeling, and engineering effort.
7. Storage footprint, retrieval index cost, and method maintenance.
8. Safety restrictions and failure-recovery privileges.

When exact matching is impossible, report performance–cost Pareto curves rather than a single unadjusted success rate.

### 5.2 Pre-registration

Before evaluating held-out tasks, fix the principal outcome, task split, baseline configurations, stopping rules, exclusion criteria, statistical method, and treatment of failed/timeout episodes. Keep exploratory analyses clearly labeled.

## 6. Ablation design

Ablations should isolate the benefit of each added mechanism. Suggested comparisons:

| Ablation | Remove or replace | Hypothesis isolated |
|---|---|---|
| A1 | MTU schema → plain text notes | Does structured method representation help? |
| A2 | Typed MTR → undifferentiated adaptation note | Do residual classes improve bridging? |
| A3 | Structural localization → embedding-only retrieval | Does structure improve candidate selection? |
| A4 | Adaptive segmentation → fixed boundaries | Do learned boundaries improve transfer? |
| A5 | DMT/attractors → conventional heuristic | Does directional prior add value? |
| A6 | Negative knowledge → success-only memory | Does scoped failure memory improve decisions? |
| A7 | Reactivation disabled | Does conditional reopening recover useful options? |
| A8 | Independent validation → model self-judgment | How much does independent evidence matter? |
| A9 | Learning Ledger disabled | Does traceability aid reuse and error correction? |
| A10 | Recipient revalidation disabled | Does it reduce invalid relay? |
| A11 | Relay-back disabled | Does feedback improve future collective performance? |
| A12 | Method-policy adaptation disabled | Is the learner improving its learning policy? |

Report ablation interactions: the effect of a mechanism may depend on the presence of another. Avoid claiming that a component is essential solely because a particular ablation was poorly implemented.

## 7. Task-specific strong baselines

### 7.1 CASE-001 — AI coding method transfer

**Task family:** Converting synchronous services to asynchronous, cancellable, idempotent workflows under repository-specific constraints.

**Comparators:** Strong code LLM; repository-aware code agent with search and tests; retrieval over prior migrations; structured refactoring recipes; static analysis and program transformation tools where applicable.

**Primary measures:** Held-out acceptance tests, race-condition and cancellation tests, idempotency correctness, regression rate, engineering cost, and transfer performance across repositories.

**Leakage risks:** Shared code templates, duplicated repositories, benchmark-specific examples, and tests inadvertently available during method extraction.

**Falsifier:** B4/B2 matches or exceeds B5 after equalizing tool access and budget, or MET improvements vanish on unrelated repositories.

### 7.2 CASE-002 — Robot recovery and action closure

**Task family:** Recovery from perturbations under varying contact conditions, actuator constraints, and initial postures.

**Comparators:** Model predictive control, motion planning, hierarchical RL/options, imitation learning, learned recovery controllers, and hybrid model-based/model-free systems.

**Primary measures:** Recovery success, safety violations, contact feasibility, sample efficiency, out-of-distribution robustness, and sim-to-real gap where relevant.

**Boundary:** A fall is not automatically an unrecoverable state. Distinguish proven safety violations, empirical failure, and search exhaustion.

**Falsifier:** Explicit MTU segmentation adds no transfer or interpretability benefit beyond a competent skill library under matched data and controller access.

### 7.3 CASE-003 — Chess and success attractors

**Task family:** Unseen positions and strategic motifs, preferably beginning with small exhaustively solvable games and tablebase-verified endgames.

**Comparators:** Alpha–beta search with established evaluation, Monte Carlo tree search, strong chess engines, pattern databases, learned value/policy heuristics, and retrieval-based strategy templates.

**Primary measures:** Move quality against exact or strong oracles, win/draw/loss outcomes, search nodes, compute, robustness to adversarial replies, and held-out motif transfer.

**Boundary:** An attractor is conditional guidance, not proof of a winning line; tactical deterioration must be penalized by independent search/evaluation.

**Falsifier:** Attractor-guided search underperforms a standard learned heuristic at matched nodes/time, or apparent benefits disappear with tactical controls.

### 7.4 CASE-004 — Beam boundary-condition transfer

**Task family:** Euler–Bernoulli beam problems with different supports, loads, and compatibility conditions.

**Comparators:** Symbolic algebra, classical analytical derivation, finite-element solvers, numerical boundary-value solvers, and reusable engineering templates.

**Primary measures:** Boundary-condition satisfaction, equilibrium, dimensional consistency, error versus analytic reference, convergence, and adaptation time.

**Boundary:** Shared governing equations do not imply interchangeable solution constants or support reactions. A propped cantilever is a useful harder follow-up because compatibility must be resolved.

**Falsifier:** MET adds overhead without improving correctness or adaptation relative to symbolic/numerical tools with the same physical specifications.

### 7.5 CASE-005 — Scheduling method relay

**Task family:** School transport and related routing/scheduling with capacities, time windows, ride-time limits, and multi-objective tradeoffs.

**Comparators:** Mixed-integer programming, constraint programming/CP-SAT, vehicle-routing heuristics, large-neighborhood search, warm starts, and multi-agent/shared-memory coordination.

**Primary measures:** Feasibility first, fleet size, ride-time distribution, objective gap, solve time, robustness to constraint changes, and relay overhead.

**Boundary:** Infeasibility must be distinguished from timeout or heuristic failure; objective comparisons must use identical constraints and priorities.

**Falsifier:** Solver-native warm starts or a shared case library match the MET relay benefit with lower overhead.

## 8. Data design and held-out transfer

A credible MET benchmark needs more than random train/test splits. Define:

- **Source tasks:** Cases from which methods may be extracted.
- **Development tasks:** Cases used to tune prompts, MTU schemas, scoring, and adaptation rules.
- **Held-out target tasks:** Unseen task instances used for primary evaluation.
- **Cross-family targets:** Tasks that share some method structure but differ materially in surface form or constraints.
- **Negative-transfer targets:** Tasks where a superficially similar method is invalid.
- **Reactivation targets:** Tasks where a previously invalid method becomes applicable after a documented context change.
- **Relay targets:** Tasks executed by a recipient agent without privileged access to the sender's hidden state.

Split by *task family, repository, environment, problem generator, and method lineage* as appropriate. Deduplicate near-identical instances. Track provenance to avoid indirect leakage through retrieval indices or previous agent memories.

**Transfer difficulty tiers:**

- **T0:** Same method, new instance parameters.
- **T1:** Small adaptation with preserved invariants.
- **T2:** Constraint or boundary changes requiring structural repair.
- **T3:** Cross-family relational analogy with uncertain applicability.
- **T4:** New method discovery, not merely method adaptation.

Do not pool tiers without reporting disaggregated results. A gain at T0 does not establish general method discovery.

## 9. Measurement and causal attribution

### 9.1 Outcomes

**Task success:** Did the target problem satisfy independently specified acceptance conditions?

**Transfer success:** Was a method extracted from a source task demonstrably useful in a held-out target, compared with a no-transfer or alternative-transfer control?

**Persistent learning delta:** Did accumulated method experience improve *subsequent* held-out task acquisition or transfer, after accounting for memory, retrieval, model calls, and maintenance costs?

**Method-policy learning delta:** Did the policy for selecting, generating, testing, or revising methods improve on future tasks, beyond simply growing the library?

### 9.2 Suggested metrics

- Verified success rate with uncertainty intervals.
- Time/compute/tokens to first independently validated solution.
- Adaptation attempts and validation cycles per success.
- Negative transfer rate and severity.
- Calibration of applicability and residual predictions.
- Method retrieval precision/recall where labels exist.
- Number and cost of retained methods, including invalidated versions.
- Reproducibility and recipient-side conformance pass rate.
- Learning curve across sequential task episodes.
- Cost-adjusted improvement against B4 and BD.

### 9.3 Causal controls

Use paired tasks, randomized episode order, multiple independent seeds, and identical evaluators. Where possible, run an **experience swap**: supply equivalent experience volume in unstructured, structured, and MET forms. Also test **shuffled or incorrect MTUs** to detect whether gains come from useful content or merely extra tokens and prompting structure.

For cumulative learning, evaluate after fixed experience budgets and freeze model weights unless the experiment explicitly studies parameter updates. Separate improvements due to online model adaptation from improvements due to external method assets.

## 10. Statistical analysis and reporting

Pre-register a primary endpoint and minimally important effect size. Report uncertainty intervals, not only point estimates. Use paired bootstrap or appropriate hierarchical models when tasks cluster by repository, environment, or generator. Correct or explicitly qualify multiple exploratory comparisons.

For small samples, emphasize effect-size uncertainty and case-level traces rather than binary significance. Report failed runs, timeouts, resource overruns, and safety stops. Avoid selecting only successful trajectories for qualitative presentation.

A practical report should include:

1. Dataset/task generator version and split manifest.
2. Baseline and MET configuration hashes.
3. Model/tool/solver versions and resource budget.
4. Primary and secondary endpoints.
5. Aggregate results with uncertainty and per-tier breakdowns.
6. Ablation results and negative-transfer cases.
7. Representative success *and failure* traces.
8. Provenance and independent validator identity.
9. Explicit limitations and untested claims.

## 11. Evidence ladder and claim discipline

The following is a **working MET evidence ladder** aligned conceptually with SPEC-006; the exact labels should be cross-checked against the authoritative specification before release:

| Evidence stage | What it establishes | What it does not establish |
|---|---|---|
| Conceptual proposal | A construct and a falsifiable mechanism are specified | Operational correctness |
| Schema/conformance | Records and interfaces satisfy declared contracts | Task success |
| Local task validation | A candidate works under stated conditions | Transfer to unseen tasks |
| Held-out transfer validation | Reuse improves or enables target performance | Persistent future learning |
| Persistent learning validation | Accumulated experience improves later tasks | Autonomous improvement of learning policy |
| Autonomous-policy validation | Learning-policy improvement is measured under controls | Unbounded RSI, AGI, or consciousness |

**Do not promote a claim across stages without the corresponding evidence.** A diagram, case narrative, or formal-looking schema is not empirical validation.

## 12. Negative knowledge, No Branch, and reactivation

Negative outcomes must be classified with provenance and scope:

- **Observed failure:** A specific attempt failed; alternatives may exist.
- **Search exhaustion:** A budget was consumed; feasibility remains unresolved.
- **Heuristic pruning:** A branch was deprioritized by an algorithm; the decision may be reversible.
- **Counterexample:** A stated generalization was falsified under specified conditions.
- **Proven infeasibility:** A valid proof/certificate excludes a defined feasible set under explicit assumptions.
- **Safety prohibition:** An action is barred by an operational safety rule, independent of whether it might solve the task.

A No Branch record must not be generalized beyond its evidence scope. Reactivation requires an identifiable change in assumptions, environment, capabilities, constraints, or evidence, followed by renewed validation. Compare against solver-native nogood learning, failure-memory baselines, and conventional backtracking.

## 13. Collective relay and recipient validation

A relay package should specify the sender, method version, task context, prerequisites, transformation, evidence, known residuals, negative cases, and authorization constraints. The recipient must verify that its environment satisfies the prerequisites and independently validate the adapted result.

**Relay experiments:** Compare answer-only messages, raw execution traces, shared retrieval, structured case packages, and full MET Relay Packages. Measure end-to-end performance including communication, storage, validation, and conflict-resolution costs.

**Threats:** Incorrect source claims, stale methods, incompatible tools, hidden assumptions, correlated agent errors, feedback loops, and evidence laundering (multiple agents repeating the same unverified result).

**Minimum governance:** Signed or traceable provenance where appropriate, immutable source records, explicit versioning, revocation/invalidation, conflict handling, and a recipient-side validation gate.

## 14. Autonomous method evolution: a higher bar

Autonomous method evolution should not be assessed by the number of proposed methods. The key outcomes are improvements in the *method-learning policy*: question selection, method segmentation, localization, experiment choice, adaptation, validation efficiency, and future transfer.

A controlled study should compare:

1. Fixed learning policy with a growing method library.
2. Adaptive retrieval only.
3. Adaptive method generation with fixed evaluation policy.
4. Adaptive evaluation or search policy with frozen method content.
5. Full bounded MET policy adaptation.

Keep explicit budgets and stopping rules. Prevent unbounded recursive loops, unauthorized tool use, unsafe self-modification, and circular self-validation. Improvements must persist on fresh held-out task families.

## 15. Failure modes and alternative explanations

| Observation | Plausible alternative explanation | Required control |
|---|---|---|
| MET beats prompt-only LLM | Extra tests, retrieval, or compute | B2/B4 with matched resources |
| MTU retrieval helps | Ordinary episodic memory suffices | B3 and structured-case B4 |
| MTR improves adaptation | Better task decomposition alone | Same decomposition, residual types removed |
| Directional scoring helps | Standard heuristic already captures signal | Matched heuristic/search baseline |
| Multi-agent relay helps | More total compute or parallel search | Strong single-agent equal-compute arm |
| Learning curve rises | Repeated exposure or test leakage | Fresh task families and lineage isolation |
| Few failures are recorded | Failed cases were filtered out | Full ledger and intent-to-treat reporting |
| More methods are generated | Library bloat rather than learning | Cost-adjusted future performance |
| Method explanation sounds plausible | Post-hoc rationalization | Behavioral intervention and independent tests |
| No Branch reduces search | Incorrect irreversible pruning | Reactivation and completeness audits |

Negative results are valid outputs. They may identify where structured methods are too expensive, too brittle, redundant with existing algorithms, or not worth maintaining.

## 16. Proposed minimum benchmark package

For a first reproducible MET evaluation, release a small, high-quality benchmark rather than an expansive unverified platform:

```text
benchmark/
  README.md
  task_manifest.jsonl
  source_tasks/
  dev_tasks/
  heldout_tasks/
  negative_transfer_tasks/
  baseline_configs/
  method_registry/
  validators/
  run_manifests/
  learning_ledger/
  results/
  failure_cases/
  analysis/
```

Each task should include a stable identifier, domain, generator/version, allowed resources, target constraints, oracle or independent validator, and split designation. Each run should record method candidates, retrieval decisions, MTR changes, tool actions, cost, validation, and terminal status. Keep private evaluation answers inaccessible to method extraction.

**First recommended experiment:** CASE-001 AI Coding, comparing B2, B3, B4, and B5 on multiple repository families with independent tests. Follow with a negative-transfer stress test before moving to autonomous evolution.

## 17. Prior-art and citation verification policy

The references below are **representative anchors, not a comprehensive or fully audited bibliography**. Before public release:

1. Verify titles, author lists, publication venues, years, DOIs, and stable URLs against primary publisher or archival records.
2. Add current 2025–2026 work on agent memory, procedural retrieval, program synthesis, continual learning, skill libraries, and multi-agent coordination.
3. Include directly competitive systems even if they weaken MET novelty claims.
4. Separate historical precedents from currently best-performing baselines.
5. Distinguish cited results from proposed MET interpretations.
6. Record search date, databases, keywords, and inclusion/exclusion criteria if a systematic review is claimed.

Do not call this document a systematic literature review until such a search and verification have been completed.

## 18. Selected foundational references (verification required)

The following works are widely recognized starting points; bibliographic metadata and links should be verified before release.

1. **Pan, S. J., and Yang, Q. (2010).** “A Survey on Transfer Learning.” *IEEE Transactions on Knowledge and Data Engineering.* DOI: `10.1109/TKDE.2009.191`.
2. **Finn, C., Abbeel, P., and Levine, S. (2017).** “Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks.” *ICML*. https://arxiv.org/abs/1703.03400
3. **Hospedales, T. M., Antoniou, A., Micaelli, P., and Storkey, A. J. (2021).** “Meta-Learning in Neural Networks: A Survey.” *IEEE TPAMI*. https://arxiv.org/abs/2004.05439
4. **Aamodt, A., and Plaza, E. (1994).** “Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches.” *AI Communications*, 7(1).
5. **Gentner, D. (1983).** “Structure-Mapping: A Theoretical Framework for Analogy.” *Cognitive Science*, 7(2).
6. **Sutton, R. S., Precup, D., and Singh, S. (1999).** “Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning.” *Artificial Intelligence*, 112(1–2).
7. **Bacon, P.-L., Harb, J., and Precup, D. (2017).** “The Option-Critic Architecture.” *AAAI*. https://arxiv.org/abs/1609.05140
8. **Gulwani, S. (2011).** “Automating String Processing in Spreadsheets Using Input-Output Examples.” *POPL*.
9. **Solar-Lezama, A. (2008).** “Program Synthesis by Sketching.” PhD thesis, University of California, Berkeley.
10. **Weimer, W., Nguyen, T., Le Goues, C., and Forrest, S. (2009).** “Automatically Finding Patches Using Genetic Programming.” *ICSE*.
11. **Fikes, R. E., and Nilsson, N. J. (1971).** “STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving.” *Artificial Intelligence*, 2(3–4).
12. **Hart, P. E., Nilsson, N. J., and Raphael, B. (1968).** “A Formal Basis for the Heuristic Determination of Minimum Cost Paths.” *IEEE Transactions on Systems Science and Cybernetics*.
13. **Lewis, P. et al. (2020).** “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.” *NeurIPS*. https://arxiv.org/abs/2005.11401
14. **Yao, S. et al. (2023).** “ReAct: Synergizing Reasoning and Acting in Language Models.” *ICLR*. https://arxiv.org/abs/2210.03629
15. **Shinn, N. et al. (2023).** “Reflexion: Language Agents with Verbal Reinforcement Learning.” *NeurIPS*. https://arxiv.org/abs/2303.11366
16. **Park, J. S. et al. (2023).** “Generative Agents: Interactive Simulacra of Human Behavior.” *UIST*. https://arxiv.org/abs/2304.03442
17. **Schick, T. et al. (2023).** “Toolformer: Language Models Can Teach Themselves to Use Tools.” *NeurIPS*. https://arxiv.org/abs/2302.04761
18. **Silver, D. et al. (2016).** “Mastering the Game of Go with Deep Neural Networks and Tree Search.” *Nature*, 529.
19. **Silver, D. et al. (2018).** “A General Reinforcement Learning Algorithm That Masters Chess, Shogi, and Go Through Self-Play.” *Science*, 362.
20. **Liu, J. et al. (2023).** “AgentBench: Evaluating LLMs as Agents.” *ICLR 2024*. https://arxiv.org/abs/2308.03688

**Citation note:** Some entries omit full metadata intentionally rather than inventing details. Verify primary sources and update this list before DOI submission.

## 19. Suggested evidence table for the repository

Maintain the following fields for each proposed MET contribution:

| Field | Meaning |
|---|---|
| Claim ID | Stable reference to `CLAIMS-AND-EVIDENCE.md` |
| Mechanism | MTU, MTR, localization, DMT, ledger, relay, etc. |
| Closest precedent | Specific prior system, paper, or algorithm |
| Distinguishing hypothesis | Precise incremental mechanism under test |
| Baseline | Strongest applicable B-arm and domain specialist |
| Ablation | Mechanism-removal experiment |
| Held-out setting | Transfer tier and split policy |
| Primary metric | Independently validated and cost-aware |
| Current evidence | Proposed / tested / supported / refuted / inconclusive |
| Explicit leftover | What remains unknown |

This prevents a broad architectural narrative from substituting for evidence about individual mechanisms.

## 20. Release-readiness checklist

- [ ] All cited references verified against primary sources.
- [ ] Recent competing approaches added and dated.
- [ ] Each proposed contribution mapped to closest prior work.
- [ ] Strong structured-method baseline B4 implemented or explicitly marked missing.
- [ ] Domain-specialist baselines specified for each CASE.
- [ ] Data lineage and held-out splits documented.
- [ ] Equal-budget protocol and cost metrics fixed.
- [ ] Independent validators identified.
- [ ] Negative-transfer and No Branch controls included.
- [ ] Statistical analysis and failure reporting pre-specified.
- [ ] No performance or novelty claim exceeds available evidence.
- [ ] Open questions and explicit leftovers linked to future experiments.

## 21. Explicit leftovers and open research risks

1. **Novelty uncertainty:** A broader contemporary literature search may reveal systems with substantial or complete overlap with particular MET mechanisms.
2. **Benefit uncertainty:** Structured method assets may not outperform well-designed memories, procedural retrieval, options, or program synthesis.
3. **Cost uncertainty:** Extraction, schema maintenance, conformance, and recipient validation may exceed benefits on short or rapidly changing tasks.
4. **Generalization uncertainty:** Apparent method transfer may collapse outside narrow task families.
5. **Measurement uncertainty:** Durable method-learning gains may be difficult to disentangle from richer context and improved search.
6. **Safety uncertainty:** Incorrect transfer and stale negative knowledge may create harmful decisions if validators are weak.
7. **Autonomy uncertainty:** Improved candidate generation does not establish improved learning policy.
8. **Interoperability uncertainty:** MTU/MTR schemas may be too domain-specific for reliable cross-agent relay.

These are not editorial footnotes; they are central research questions. The appropriate outcome of an experiment may be to narrow, modify, or reject an MET claim.

## 22. Closing research position

MET is best understood as a **testable integration hypothesis** at the intersection of transfer learning, case-based reasoning, program and skill representations, structural analogy, search, independent validation, and persistent multi-agent knowledge exchange. Its value will depend on whether its proposed interfaces and feedback mechanisms yield measurable advantages over the strongest relevant prior art.

A defensible claim is therefore modest and concrete:

> **MET proposes to investigate whether explicitly represented, residual-aware, independently validated, and relayable method assets can improve future method transfer and acquisition under controlled conditions.**

The next scientific step is not a broader claim. It is a reproducible experiment in which the strongest plausible alternatives are given a fair chance to win.

---

**Repository:** MET — Method Evolution and Transfer  
**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**License intention:** Apache-2.0 (subject to repository `LICENSE`)  
**Status:** Research proposal and comparative validation plan; not a claim of implemented or experimentally validated superiority.
