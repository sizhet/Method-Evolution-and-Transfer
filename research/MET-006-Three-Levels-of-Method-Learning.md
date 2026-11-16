# MET-006 — Three Levels of Method Learning

**Project:** MET — Method Evolution and Transfer  
**Series:** Research Relay Piece · MET v0.1.0  
**Status:** Research proposal; mechanisms and performance claims require empirical validation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**License:** Apache-2.0

## Abstract

Method learning is not a single capability. An agent may reuse and adapt an established procedure, discover a new procedure by exploring an unfamiliar gap, or improve its own method-discovery process. These activities differ in uncertainty, evidence requirements, search cost, and autonomy. This paper proposes a three-level research taxonomy for Method Evolution and Transfer (MET): **Level 1, Compositional Method Learning; Level 2, Exploratory and Directional Method Learning; and Level 3, Autonomous Method Evolution**. The levels are defined by observable operations and validation criteria, not by anthropomorphic labels or assumptions about consciousness. We examine the shared Method Transfer Unit (MTU) representation, Method Transfer Residual (MTR), structural localization, CDE-based candidate evolution, directional success patterns, and persistent learning ledger. We propose interfaces, evaluation protocols, negative-transfer controls, and an incremental roadmap that prioritizes low-uncertainty, independently verifiable tasks. The central claim is a testable research hypothesis: explicit, evidence-governed method representations may improve transfer and cumulative adaptation beyond strong language-model, retrieval, tool-use, and search baselines. No such improvement is presumed in advance.

**Keywords:** method learning; compositional transfer; exploratory transfer; autonomous evolution; MTU; residual; structural localization; CDE; directional method transfer; learning ledger; verification; collective relay.

---

![Fig-010 — Three Levels of Method Learning](../figures/Fig-010-Three-Levels-of-Method-Learning.png)

*Figure 010. Three proposed levels of method learning: compositional, exploratory, and autonomous evolution.*

---

## 1. Motivation: Different Kinds of “Learning a Method”

A system can produce a successful answer without learning a reusable method. It can also store a successful trace without demonstrating that the trace generalizes. Conversely, an agent may develop a robust new procedure while updating neural-network parameters, symbolic rules, or both. MET therefore distinguishes **task success**, **method acquisition**, **method transfer**, and **improvement in the process of method acquisition**.

Consider three situations:

1. A coding agent adapts a previously tested synchronous API wrapper to an asynchronous interface, preserving cancellation and idempotency requirements.
2. A robot learns to recover from a novel fallen posture by experimenting with contact configurations and combining partial recovery skills.
3. An agent observes which transfer searches succeed or fail, then changes its own method segmentation, retrieval, experiment design, and candidate-generation policy to improve performance on later tasks.

All three may be described informally as method learning, but they require different evidence. The proposed levels provide a practical research vocabulary, not a claim that natural or artificial intelligence necessarily progresses through three discrete stages.

### 1.1 What constitutes a learned method?

A candidate method is more than a recorded sequence. At minimum, it should expose a goal, conditions of applicability, an executable or operational transformation, observable outcomes, relevant constraints, and provenance. A **verified method** additionally carries evidence that its claims hold under specified conditions. A **transferred method** has been adapted to a distinct target context and evaluated there. A **learning improvement** requires evidence that accumulated experience changes performance on future, previously withheld tasks.

This distinction prevents a method registry from being mistaken for a learning system.

## 2. Shared Representation and Learning Loop

### 2.1 Method Transfer Unit

A provisional MTU is represented as

$$
M = (G,S,P,T,O,I,R,\Delta,E,V),
$$

where:

- **G — Goal:** intended task or outcome;
- **S — State:** relevant input, environment, and contextual state;
- **P — Preconditions:** applicability and entry conditions;
- **T — Transformation:** executable procedure, policy, plan, or callable composition;
- **O — Outcome:** predicted and observed outputs, including exit conditions;
- **I — Invariants:** constraints that must be preserved;
- **R — Relations:** dependencies, substitutions, compositions, refinements, and transfer links;
- **Δ — Residual:** known gaps, unresolved conditions, and observed discrepancies;
- **E — Evidence:** tests, experiments, failures, provenance, and confidence qualifications;
- **V — Version:** identity, lineage, and change history.

This is a research-level semantic model. Normative schemas and field constraints belong in `SPEC-001-Method-Transfer-Unit-IR.md`.

### 2.2 Residuals and evidence

For source method $M_s$ and target task $X_t$, a transfer proposal should record at least three distinct residuals:

$$
\Delta_{s\to t}=(\Delta_A,\Delta_T,\Delta_V),
$$

where $\Delta_A$ denotes applicability gaps, $\Delta_T$ required transformations, and $\Delta_V$ validation gaps. These are structured descriptions or sets of obligations, not necessarily scalar distances. Unknown, failed, and proven-impossible conditions must not be conflated.

### 2.3 The shared loop

**Observe / Question → Localize / Retrieve → Bridge / Generate → Execute / Validate → Consolidate / Relay.**

Each stage emits evidence and explicit leftovers. The loop may be instantiated at any of the three levels, but the scope of what is changed differs substantially.

## 3. Level 1 — Compositional Method Learning

### 3.1 Definition

**Level 1** acquires and improves task solutions chiefly by **retrieving, parameterizing, adapting, sequencing, or composing previously available methods**. The target may be new, but its essential structure is covered by existing method primitives and relatively modest bridging transformations.

Typical operations include:

- finding MTUs whose preconditions approximately match the target;
- aligning types, roles, names, and constraints through UTN-like semantic interfaces;
- substituting an implementation while preserving specified invariants;
- composing methods along a Calling Graph or Method Relation Graph;
- parameter tuning, local repair, and test-driven revision;
- recording success and failure conditions for subsequent retrieval.

Level 1 does not imply a purely symbolic implementation. An MTU may encapsulate a learned neural policy or a language-model-generated subroutine.

### 3.2 Example: coding interface adaptation

A validated method handles a synchronous service call. The target requires asynchronous execution, cancellation, and protection against duplicate submissions. The source method is not directly applicable; nevertheless, the main behavioral contract is recognizable. MET retrieves the relevant MTU, records new obligations, proposes a wrapper or redesign, runs independent tests, and stores a conditional transfer link.

The crucial evidence is not that the agent generated code. It is that a previously stored method contributed to a reliable, measurable improvement on withheld adaptation tasks under controlled budgets.

### 3.3 Level 1 success criteria

- Transfer succeeds on novel instances with preserved invariants.
- The registry improves quality, sample efficiency, or total cost relative to strong baselines.
- Method provenance and the role of retrieved material are auditable.
- Performance survives ablations of superficial identifiers and near-duplicate examples.
- Negative transfer is measured rather than silently omitted.

### 3.4 Boundaries

If a retrieved method requires substantial conceptual redesign, the activity may cross into Level 2. The boundary is empirical and task-dependent, not determined by a fixed edit distance.

## 4. Level 2 — Exploratory and Directional Method Learning

### 4.1 Definition

**Level 2** addresses problems for which the available MTUs do not supply an obvious, sufficiently validated composition. The agent must **discover or substantially reconstruct a bridging method**, often using uncertain evidence, hypothesis generation, controlled search, and new validation procedures.

The distinguishing feature is not a larger search space alone. It is the need to **learn a new transformation, decomposition, or direction of inquiry** rather than merely selecting a known recipe.

### 4.2 Directional Method Transfer

When the exact solution is unfamiliar, verified success patterns can provide directional evidence. A chess player facing a previously unseen position may pursue structural advantages—king safety, piece coordination, favorable endgame transitions—without reproducing a memorized board state. A robot may aim for a recoverable support configuration rather than directly matching an upright posture.

Let $\mathcal{P}$ be a library of candidate success patterns. A proposed action or method transformation $a$ can be evaluated by a task-specific score such as

$$
Q(s,a,p)=\widehat{V}(s')-\lambda_R\widehat{R}(s',p)
+\lambda_F\widehat{F}(s')-\lambda_C\widehat{C}(a),
$$

where $s'$ is the predicted successor state, $p\in\mathcal{P}$, and the terms estimate task value, structural residual, future feasibility, and risk/cost. This is an illustrative heuristic, **not** a universal optimality result. In adversarial settings, opponent responses and deeper lookahead must be modeled. Progress may require temporarily increasing distance from a favored pattern.

### 4.3 Exploration from failure

Robot recovery illustrates **failure-origin method learning**. A failed attempt may reveal insufficient support, torque saturation, or an unsafe contact transition. However, a fall is not automatically a No Branch: a fall may be recoverable and may even provide a useful intermediate state. A No Branch record must be scoped by goal, constraints, available recovery methods, and evidence. When these conditions change, the branch may be reactivated.

The exploratory system can extract:

1. **Execution slices:** observed action segments;
2. **State–constraint slices:** transitions in contacts, support regions, or feasibility;
3. **Learning slices:** changes in the method hypothesis across experiments.

The last category is particularly relevant to MET: it captures how a method came to exist, not just how it executes.

### 4.4 CDE and structural search

Constrained Delta Evolution (CDE) is a proposed mechanism for evolving candidate states and, where justified, candidate constraints. A Level 2 system may use it to generate alternatives, preserve branch provenance, manage loops, and compare directional residuals. A branch-specific delta should not be assumed reusable on another path without revalidation. Termination or explicit resource bounds are required for practical search.

### 4.5 Level 2 success criteria

- The system solves withheld tasks for which no direct source MTU is applicable.
- A newly constructed method is reproducible and independently validated.
- The new method transfers beyond the instance on which it was discovered.
- Directional retrieval or residual-guided exploration improves outcomes over matched search and heuristic baselines.
- Discovery cost, failure cost, and unsafe exploration are accounted for.

### 4.6 Boundaries

Novelty must not be asserted merely because a human-readable method description looks new. An LLM may already possess a related implicit procedure; a search algorithm may discover it without persistent learning. The evaluation must distinguish **new to the registry**, **new to the task distribution**, and **new relative to the baseline system**.

## 5. Level 3 — Autonomous Method Evolution

### 5.1 Definition

**Level 3** is a research target in which an agent can **monitor, evaluate, and deliberately improve parts of its own method-learning machinery**—for example, method segmentation, localization policy, candidate generation, validation planning, or transfer strategy—under explicit governance and evidence requirements.

This is not synonymous with consciousness, unrestricted recursive self-improvement, or autonomous goal setting. It is an operational claim about bounded, observable improvement in learning procedures.

### 5.2 Candidate mechanisms

- **AQSI:** generate discriminating questions or experiments when transfer uncertainty remains high;
- **Adaptive Method Segmentation:** split, merge, or redefine MTU boundaries when evidence indicates better reuse or transfer;
- **CDE:** search over method variants and, under governance, selected structural rules;
- **OCSRE:** provide object-centric execution, reasoning, and in-situ update interfaces;
- **Learning Ledger:** accumulate cross-task outcomes, failed hypotheses, and validated improvements;
- **UIERU / Relay:** exchange versioned method artifacts with provenance and conformance checks;
- **SCI-CON interfaces:** investigate self-modeling, counterfactual simulation, and reactivation as functional mechanisms without requiring claims about phenomenal consciousness.

These are architectural research interfaces, not proof of implemented integration.

### 5.3 What exactly evolves?

Level 3 must identify the target of change. Examples include:

| Evolving object | Example update | Evidence required |
|---|---|---|
| Retrieval policy | Rank by transfer success conditioned on task features | Held-out retrieval and task outcomes |
| MTU boundaries | Split an overgeneral method into stable submethods | Better transfer after complexity penalties |
| Candidate generator | Prefer experimentally productive delta families | Matched-budget discovery yield |
| Validation planner | Select tests that better discriminate failure modes | Fault detection and false-confidence rates |
| Direction selector | Revise which success patterns guide search | Out-of-distribution task performance |
| Relay policy | Admit only transferable, independently checked artifacts | Cross-agent transfer with negative-transfer tracking |

Changing any one of these does not automatically demonstrate a general self-improving intelligence. It establishes a narrower, testable improvement claim.

### 5.4 Evidence for learning-to-learn

A strong Level 3 evaluation requires at least three separated stages:

1. **Experience stage:** the agent receives tasks and records method-learning outcomes.
2. **Adaptation stage:** the agent modifies an explicitly identified learning procedure.
3. **Evaluation stage:** the modified procedure is tested on fresh tasks, with comparable compute, tools, data access, and validation budgets.

Ideally, the evaluation uses multiple task families, independent random seeds, and repeated cycles. Improvements must be compared against a frozen version of the agent and a control system receiving the same additional experience without the proposed meta-level update.

## 6. A Capability Matrix Rather Than a Ladder of Prestige

| Dimension | Level 1: Compositional | Level 2: Exploratory | Level 3: Autonomous evolution |
|---|---|---|---|
| Primary question | Which existing methods can be reused? | What missing method or bridge can be discovered? | How should the learning process itself change? |
| Typical source | MTU library, examples, LLM prior | Residuals, hypotheses, search, experiments | Learning ledger, cross-task evidence |
| Main transformation | Compose / adapt | Generate / restructure / discover | Modify learning policy or representation |
| Validation | Target conformance | New method + transfer tests | Held-out learning-efficiency gains |
| Principal risk | Misapplied precedent | Search explosion / false discovery | Self-confirmation / metric gaming |
| Minimum deliverable | Verified transfer record | Verified novel bridge | Verified meta-level improvement |

The levels can coexist in one system. A sophisticated Level 3 controller may routinely invoke Level 1 methods; a Level 1 task may contain a neural controller trained with reinforcement learning. **Levels classify the observable learning operation, not the intrinsic intelligence of a component.**

## 7. Three Sources of Method Growth

The levels should also be distinguished from three **origins** of learning:

- **Success-origin:** extract and generalize from demonstrated success.
- **Failure-origin:** use residuals, counterexamples, and recovery trajectories to revise methods.
- **Direction-origin:** exploit partially applicable success patterns as search guidance under uncertainty.

These origins are orthogonal to the levels. For example, Level 1 may adapt a successful coding template; Level 2 may learn a robot recovery skill from failed attempts; Level 3 may revise how it selects directional patterns across many tasks. A system can use all three origins within one experiment.

## 8. Cross-Level Promotion and Demotion

### 8.1 Promotion to a reusable method

A Level 2 discovery should be **promoted** into the Level 1 library only after its scope, preconditions, invariants, and evidence are sufficiently specified. Promotion is not permanent: regression failures, environment drift, or conflicting evidence may require qualification or withdrawal.

### 8.2 Promotion to a learning rule

A repeated pattern of successful transfers may suggest a general rule for method selection. Such a rule becomes a Level 3 candidate only when the system tests whether adopting it improves future learning outcomes beyond merely remembering past successes.

### 8.3 Negative knowledge and reactivation

Failures should be stored with contextual qualifiers: `failed_under`, `tested_on`, `constraints`, `observed_failure`, `confidence`, and `reactivation_trigger`. An infeasible action under one actuator limit may become feasible after a hardware change. An unpromising chess line may become promising after a different move order. Thus No Branch is a conditional decision record, not a timeless ontological prohibition.

## 9. LLM–MET Division of Labor Across the Levels

LLMs may assist all three levels without any assumption that their internal method representations are directly observable.

| Function | LLM contribution | MET responsibility |
|---|---|---|
| Extraction | Propose candidate method descriptions | Check structure, provenance, and evidence |
| Localization | Suggest semantic analogies | Track relation conditions and residuals |
| Bridging | Generate plans, code, and hypotheses | Enforce constraints and validate outcomes |
| Direction | Suggest success patterns | Measure reachability, risk, and transfer utility |
| Meta-improvement | Propose revisions to learning workflow | Run controlled comparisons and gate adoption |

The LLM is simultaneously a resource and a demanding baseline. LLM-only, LLM+retrieval, LLM+tools/tests, and LLM+MET comparisons must use matched information and compute budgets where possible. LLM-generated rationales cannot serve as independent proof of correctness.

## 10. Structural Localization and the Role of Existing SI Components

A possible localization stack is:

1. **UTN semantic alignment:** identify roles, types, names, and structural correspondences.
2. **Method Relation Graph:** represent calls, depends-on, substitutes, refines, generalizes, contradicts, and transfers-to relations, with conditional evidence.
3. **Calling Graph:** expose operational dependencies and critical paths.
4. **Differential Trees:** localize changing substructures and support what-if comparisons.
5. **Scoring / CDE:** rank and evolve candidate adaptations while respecting constraints.

The stack should remain modular. No component is presumed necessary until ablation studies demonstrate incremental value. Structural resemblance alone is not a transfer certificate.

## 11. Method Segmentation as a Cross-Level Problem

A single method can be segmented at multiple scales: task, subgoal, skill, control policy, and parameterized primitive. In robotics, **execution slicing** records action phases; **state–constraint slicing** records meaningful feasibility transitions; **learning slicing** records revisions between successive policy hypotheses. In software, corresponding units may be workflows, modules, interface contracts, and code-level operations.

Adaptive segmentation asks whether splitting or merging MTUs improves transfer, not merely whether the resulting representation is more detailed. A provisional objective may include held-out success, reuse frequency, interface complexity, switching overhead, and validation cost. Over-segmentation can be as harmful as under-segmentation.

At Level 1, boundaries are largely fixed. At Level 2, a new task may force a new decomposition. At Level 3, the system can evaluate and revise its **segmentation policy** across task families.

## 12. Reference Architecture and Artifact Lifecycle

A minimal research implementation can consist of:

- **MTU Registry:** versioned methods, conditions, invariants, and provenance;
- **Method Index / Localization:** semantic and relational retrieval;
- **Transfer Engine:** adaptation, composition, candidate generation;
- **Validation Engine:** independent tests, simulations, or domain-specific oracles;
- **Learning Ledger:** attempts, outcomes, residuals, and negative-transfer events.

A candidate artifact moves through statuses such as `proposed → structurally_checked → experimentally_tested → conditionally_validated → transferable`, with explicit rejection, supersession, and reactivation paths. These names are illustrative; normative status semantics are deferred to the SPEC series.

A Level 3 controller may modify parts of this pipeline, but **the controller must not unilaterally redefine its own acceptance criteria and then count the resulting higher acceptance rate as learning progress**. Independent evaluation and immutable audit records are essential.

## 13. Worked Example A — Small-Gap Software Transfer

**Source:** a tested synchronous request handler.  
**Target:** asynchronous handling with cancellation and duplicate-submission safety.

1. Retrieve a method with matching core business invariants.
2. Record applicability residuals: concurrency, cancellation, idempotency.
3. Propose composition with known async and idempotency MTUs.
4. Execute unit, integration, concurrency, and fault-injection tests.
5. Record the transfer with its conditions and unresolved edge cases.

This is primarily Level 1 if the relevant methods already exist. If the system must invent a new protocol for an unfamiliar failure mode, a Level 2 component enters. If later evidence changes the agent's method retrieval or test-selection policy and improves withheld transfers, that constitutes a Level 3 candidate.

## 14. Worked Example B — Robot Recovery

**Task:** recover from a set of fallen postures to a stable standing region in simulation.

At Level 1, the robot sequences known roll, support, kneel, and stand skills. At Level 2, it explores a novel contact transition, records failed supports, and discovers a verified recovery policy. At Level 3, it learns which contact-state decompositions and exploratory probes most efficiently yield recovery skills across new body configurations.

Safety and realism matter. Random unrestricted physical exploration is not an acceptable default. Simulated dynamics, actuator limits, recovery feasibility, and sim-to-real gaps must be tracked. Falling does not necessarily mean terminal failure; a recoverable fallen state may be part of a valid plan.

## 15. Worked Example C — Chess and Success Patterns

**Task:** decide in previously unseen positions with a fixed search budget.

Level 1 reuses known tactical and strategic patterns where their conditions apply. Level 2 employs directional patterns to propose candidate plans, but permits tactical detours and adversarial responses. Level 3 evaluates whether learned pattern-selection policies improve future decision quality across withheld positions and opening families.

Compare against strong search, evaluation-function, pattern-database, and neural-guided baselines. A favorable outcome on familiar motifs alone is insufficient to establish method-learning gains.

## 16. Worked Example D — Beam Boundary-Condition Transfer

**Source:** a method for a simply supported beam.  
**Target:** a cantilever with different boundary conditions.

Shared governing equations do not imply interchangeable solutions. The method must identify boundary-condition residuals, reconstruct the correct formulation, and validate against analytic or numerical references. This can serve as a Level 1 or Level 2 test depending on which transformation rules are already represented. The distinction should be fixed before evaluation, not assigned after observing success.

## 17. Evaluation Protocol

### 17.1 Core metrics

- **Task success:** independently checked correctness or goal attainment.
- **Transfer efficiency:** performance per unit compute, wall time, tool use, or sample budget.
- **Method reuse:** successful application across genuinely distinct tasks.
- **Out-of-distribution robustness:** performance under changed structures or constraints.
- **Negative transfer:** harm caused by irrelevant or misleading methods.
- **Evidence quality:** calibration, provenance completeness, and reproducibility.
- **Retention:** performance after subsequent tasks or updates.
- **Autonomous discovery yield:** validated new methods per search budget.
- **Meta-learning gain:** future task improvement attributable to changing the learning process itself.

### 17.2 Required baselines

At minimum, consider a capable LLM-only agent, LLM with retrieval, LLM with tools and tests, and a matched-budget LLM+MET system. For chess, robotics, and planning, include competent domain-specific methods. The exact baseline set must match the task; a straw-man baseline invalidates the central comparison.

### 17.3 Leakage and confounding controls

- Partition source tasks, adaptation tasks, and evaluation tasks by meaningful structural families.
- Prevent near-duplicate method traces from leaking into test sets.
- Track context length, retrieved tokens, tool calls, compute, and validation budget.
- Use frozen registry and frozen learning-policy ablations.
- Evaluate multiple seeds and report uncertainty, not only best runs.
- Separate **method library growth** from **learning-to-learn improvement**.

## 18. Candidate Conformance Rules

The following are research candidates for later normative specification:

**CR-01 — Explicit level claim.** Every experiment identifies which level is being tested and what evidence would support it.

**CR-02 — Method identity.** MTUs retain stable identity, version, and provenance.

**CR-03 — Conditioned applicability.** Transfer claims specify preconditions and relevant environment assumptions.

**CR-04 — Residual separation.** Applicability, transformation, and validation gaps remain distinguishable.

**CR-05 — Independent validation.** Candidate generation and acceptance are not conflated.

**CR-06 — Negative evidence retention.** Failed transfers are recorded with scope and potential reactivation conditions.

**CR-07 — Novelty qualification.** Reports distinguish registry novelty from broader algorithmic novelty.

**CR-08 — Cost accounting.** Search, retrieval, execution, and verification costs are included.

**CR-09 — No automatic level promotion.** A successful transfer is not itself proof of Level 3 learning.

**CR-10 — Frozen evaluation.** Meta-level improvements are tested against frozen controls on withheld tasks.

**CR-11 — Auditable governance.** Changes to validation criteria are separately approved and tracked.

**CR-12 — Explicit leftovers.** Unknown assumptions and unresolved residuals remain visible in published results.

## 19. Testable Hypotheses

**H1 — Compositional advantage.** On small-gap software adaptation tasks, verified MTU retrieval and composition improve success or total cost over matched strong baselines.

**H2 — Residual utility.** Explicitly separating residual types improves fault localization and reduces invalid transfer attempts.

**H3 — Directional exploration.** Success-pattern-guided search improves fixed-budget outcomes on withheld planning or chess tasks over comparable heuristic search.

**H4 — Failure-conditioned transfer.** Retaining scoped negative knowledge reduces repeated invalid attempts without suppressing useful reactivation.

**H5 — Adaptive segmentation.** Evidence-driven MTU split/merge operations improve transfer after accounting for added representation and switching costs.

**H6 — Cross-task discovery.** Level 2 methods discovered on one task family transfer to at least one genuinely distinct family under independently checked conditions.

**H7 — Meta-learning gain.** A learned retrieval, segmentation, or validation policy improves future tasks over a frozen policy given the same experience and compute.

**H8 — Relay gain.** Independently validated MTUs transferred across agents improve downstream performance while keeping negative-transfer rates measurable and bounded.

All hypotheses are falsifiable and currently **unverified in MET**.

## 20. Incremental Research Roadmap

### Phase A — Low-hanging fruit: verified reuse

Implement a small MTU registry and ledger; use software interface adaptation and other strongly testable tasks. Establish reliable baselines, failure taxonomies, and provenance. Target Level 1 only.

### Phase B — Residual-driven exploration

Add structural localization, constrained candidate generation, and limited directional patterns. Test small chess or planning environments and robot recovery simulation. Target bounded Level 2 claims.

### Phase C — Learning-process adaptation

Introduce controlled changes to retrieval policy, segmentation, or validation planning. Freeze evaluation tasks and compare against unchanged controls. Make narrow Level 3 claims only when future-task gains are demonstrated.

### Phase D — Collective relay

Exchange versioned, independently checked MTUs among agents or research teams. Study transfer residuals, incompatible assumptions, provenance, and the cost of conformance checking.

Progression between phases is **evidence-gated**, not calendar-gated. A failed experiment can still contribute valuable residual knowledge.

## 21. Relationship to the MET Research Series

- **MET-001:** motivation, scope, and testable foundation for method learning.
- **MET-002:** MTU representation, multi-scale slicing, and adaptive segmentation.
- **MET-003:** applicability, transformation, and validation residuals.
- **MET-004:** UTN, MRG, Calling Graph, differential localization, and scoring.
- **MET-005:** LLM implicit method prior and the hybrid division of labor.
- **MET-006 (this paper):** three levels, their boundaries, and evidence for progression.
- **MET-007:** directional method transfer and success-pattern guidance.
- **MET-008:** learning loop, persistent evidence, and collective relay.

Related normative documents are planned as `SPEC-001` through `SPEC-006`; cases and extensions should refer to those contracts rather than silently inventing incompatible definitions.

## 22. Open Questions and Explicit Leftovers

1. **Level boundaries:** Can reliable operational tests distinguish composition from substantive discovery across different domains?
2. **Implicit prior:** How can one tell whether an LLM-generated “new” method is genuinely learned during the experiment rather than retrieved from latent training experience?
3. **Method identity:** When does a modified method remain the same MTU versus becoming a new one?
4. **Segmentation:** Which task-independent metrics, if any, predict useful MTU granularity?
5. **Residual metrics:** Which residual components can be quantitatively calibrated without erasing crucial logical constraints?
6. **Search guidance:** Under what conditions do success patterns mislead exploration, especially in adversarial settings?
7. **Evidence portability:** How should a method validated in simulation be qualified when transferred to physical hardware?
8. **Negative knowledge:** How can No Branch records remain useful without hardening into obsolete prohibitions?
9. **Meta-learning:** How much improvement is due to learning-policy revision rather than extra compute or additional task data?
10. **Collective relay:** What minimum provenance and conformance information is required for trustworthy cross-agent method transfer?
11. **Governance:** How should an autonomous learner propose changes to its own validation policy without circular self-approval?
12. **Scientific scope:** Which MET mechanisms provide genuine benefits over established hierarchical reinforcement learning, program synthesis, case-based reasoning, and agent memory systems?

These are research obligations, not gaps to be concealed.

## 23. Related Work and Research Positioning

The proposed taxonomy connects to established areas rather than replacing them:

- **Hierarchical reinforcement learning and options:** temporally extended actions and reusable skills provide a close analogue to executable MTUs.
- **Case-based reasoning:** retrieve–reuse–revise–retain cycles motivate evidence-aware method adaptation.
- **Program synthesis and library learning:** systems such as DreamCoder investigate reusable abstractions and learned program libraries.
- **Meta-learning:** learning-to-learn research provides methods and evaluation cautions for Level 3.
- **Model-based planning and search:** established planning methods already exploit goals, heuristics, and reachable-state estimates; DMT must demonstrate additional utility.
- **LLM tool-use and agent memory:** external procedures and persistent experience are strong baselines, not evidence of novelty by themselves.

MET's proposed contribution is an **integrated, residual-first and evidence-governed interface** linking method representation, structural localization, directional transfer, discovery, and method-learning-policy adaptation. Whether this integration offers measurable advantages remains an open empirical question.

### Selected references

1. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning*. Artificial Intelligence, 112(1–2), 181–211.
2. Aamodt, A., & Plaza, E. (1994). *Case-based reasoning: Foundational issues, methodological variations, and system approaches*. AI Communications, 7(1), 39–59.
3. Lake, B. M., Salakhutdinov, R., & Tenenbaum, J. B. (2015). *Human-level concept learning through probabilistic program induction*. Science, 350(6266), 1332–1338.
4. Ellis, K., et al. (2021). *DreamCoder: Bootstrapping inductive program synthesis with wake-sleep library learning*. Proceedings of PLDI 2021.
5. Finn, C., Abbeel, P., & Levine, S. (2017). *Model-agnostic meta-learning for fast adaptation of deep networks*. Proceedings of ICML 2017.
6. Andrychowicz, M., et al. (2016). *Learning to learn by gradient descent by gradient descent*. Advances in Neural Information Processing Systems 29.
7. Silver, D., et al. (2016). *Mastering the game of Go with deep neural networks and tree search*. Nature, 529, 484–489.
8. Wang, G., et al. (2023). *Voyager: An open-ended embodied agent with large language models*. arXiv:2305.16291.

References are provided as conceptual context; no empirical result from them should be attributed to MET without a direct MET experiment.

## 24. Conclusion

MET should not treat “method learning” as one undifferentiated achievement. **Compositional learning** tests whether verified methods can be reused and adapted. **Exploratory learning** tests whether a system can bridge genuinely missing methods through residual-guided generation and validation. **Autonomous method evolution** tests whether the system can improve how it learns methods, with the improvement verified on future tasks under controlled conditions.

The three levels share MTUs, residuals, localization, validation, and a persistent ledger; they differ in the object being learned and the strength of evidence required. Success patterns can guide search without becoming rigid targets. Failure records can constrain exploration without becoming permanent prohibitions. Parameter learning can remain inside each method while explicit structural learning operates above and across methods.

The practical principle is **Low-Hanging Fruit First, Validation Before Expansion, Evolution Through Verified Delta**. The research objective is not to claim a new foundation model prematurely, but to construct a falsifiable path from reliable method reuse toward cumulative, transferable, and eventually self-improving method learning.

---

## Appendix A — Minimal Experiment Record

```yaml
experiment_id: MET-L3-EXAMPLE-001
claimed_level: 3
learning_target: retrieval_policy
experience_split: training_tasks_v1
held_out_split: evaluation_tasks_v1
baseline_policy: frozen_retrieval_v1
candidate_policy: learned_retrieval_v2
method_registry_snapshot: registry_hash_required
compute_budget: matched
validation_oracle: independent_tests
metrics:
  - verified_success_rate
  - total_cost_per_success
  - negative_transfer_rate
  - performance_confidence_interval
result_status: not_run
explicit_leftovers:
  - cross_domain_generalization_unverified
```

## Appendix B — Terminology Crosswalk

| Term | Intended meaning | Not equivalent to |
|---|---|---|
| MTU | Versioned, conditional method representation | Any arbitrary text chunk |
| MTR | Structured gap and outstanding evidence | A single similarity distance |
| DMT | Directional use of success patterns in transfer | Blindly approaching a target state |
| No Branch | Scoped negative or pruned branch record | Universal impossibility |
| Level 1 | Reuse and adaptation of available methods | Mere retrieval without validation |
| Level 2 | Verified exploratory bridge construction | Any long chain of thought |
| Level 3 | Verified improvement of learning procedure | Consciousness or unrestricted RSI |
| Relay | Transfer of versioned method artifacts and evidence | Unqualified copying of solutions |

## Appendix C — Relay Handoff Checklist

- [ ] Identify the method-learning level and task distribution.
- [ ] Freeze the relevant baseline and evaluation budgets.
- [ ] Specify MTU preconditions, invariants, and provenance.
- [ ] Record applicability, transformation, and validation residuals.
- [ ] Separate generated hypotheses from independently verified results.
- [ ] Track failures, negative transfer, and reactivation conditions.
- [ ] Test transfer on withheld tasks rather than only demonstrations.
- [ ] Preserve unresolved questions and incompatible assumptions.
- [ ] Publish reproducible experiment definitions and versioned evidence.
- [ ] Promote claims only to the level supported by the evidence.

---

**Research status:** Proposed architecture and falsifiable hypotheses; no MET-specific performance improvement is asserted without experiments.  
**Relay invitation:** Implement, critique, compare, falsify, and extend the interfaces while preserving evidence and explicit leftovers.
