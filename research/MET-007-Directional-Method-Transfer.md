# MET-007 — Directional Method Transfer

**Project:** MET — Method Evolution and Transfer  
**Series:** Research Relay Piece · MET v0.1.0  
**Status:** Research proposal; proposed mechanisms and performance claims remain unverified  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**License:** Apache-2.0

## Abstract

An intelligent agent often encounters a state it has never observed, yet possesses experience with successful *patterns* of states, plans, and methods. A chess player may not recognize a particular position but may recognize the strategic value of king safety, coordinated pieces, or a favorable endgame structure. A robot may never have encountered its current fallen posture but may know useful support configurations and recoverable intermediate postures. This paper proposes **Directional Method Transfer (DMT)** as a research mechanism within Method Evolution and Transfer (MET): use evidence-bearing success patterns to guide candidate method retrieval, adaptation, search, and revision in unfamiliar tasks. DMT does not assume that a target pattern is reachable, that visual similarity implies strategic relevance, or that every step must reduce distance to a target. Instead, it represents conditional **Method Attractors**, **Directional Transfer Residuals**, candidate action or method trajectories, counterexamples, and independently evaluated outcomes. We outline interfaces to Method Transfer Units (MTUs), structural localization, CDE, strategy learning, and collective Relay; specify falsifiable hypotheses; and propose matched-budget experiments against strong search, heuristic, retrieval, and language-model baselines. The central question is whether explicit, revisable direction knowledge yields measurable transfer benefits beyond existing planning and learning techniques.

**Keywords:** directional method transfer; method attractor; method transfer unit; directional residual; strategy learning; structural intelligence; CDE; chess; robot recovery; transfer validation; negative transfer; collective relay.


---

![Fig-006 — Directional Method Transfer](../figures/Fig-006-Directional-Method-Transfer.png)

*Figure 006. Attractor-guided directional method transfer with contextual residuals and non-monotonic CDE search.*

---

## 1. Motivation: Acting When the Exact State Is Unfamiliar

The number of possible states in chess, robotics, scheduling, software maintenance, and scientific design is far greater than any agent can explicitly memorize. Nevertheless, successful agents often exploit recurring structural patterns: coordination, stability, feasibility, useful intermediate configurations, or previously productive lines of inquiry. The practical problem is not merely *which past case is most similar?* It is also *which future structural conditions would be worth pursuing, and what evidence supports that direction?*

DMT studies the following proposition:

> Evidence from previously successful methods and states can provide conditional, revisable directional guidance for searching unfamiliar task spaces, even when no complete previously executed solution transfers directly.

This proposition is a **hypothesis**, not a statement that all successful planning reduces to approaching known examples. In adversarial settings, the opponent may invalidate an apparently attractive plan. In control settings, reaching an intermediate posture may be unsafe. In software, a familiar architecture may fail a new nonfunctional requirement. DMT must therefore distinguish pattern relevance, reachable benefit, and demonstrated transfer.

### 1.1 A motivating chess example

A player faces a novel position and identifies several possible strategic themes: improve king safety, coordinate major pieces, contest an open file, or convert a structural advantage. These themes are neither exact positions nor fixed move sequences. They are **conditional success patterns**. The player generates moves, considers opponent responses, and may temporarily sacrifice material or concede space to achieve a more favorable long-term structure.

The relevant transfer is not “make the board look like a winning game.” It is “use an evidence-supported strategic pattern to bias exploration, subject to tactical and positional verification.”

### 1.2 Connection to the MET series

- **MET-001:** the research case for explicit method learning beyond mere accumulation of successful outputs.
- **MET-002:** MTU representation, execution/state–constraint/learning slices, and adaptive segmentation.
- **MET-003:** Method Transfer Residual (MTR), including applicability, transformation, and validation gaps.
- **MET-004:** Structural Method Localization (SML) using UTN, Method Relation Graph (MRG), Calling Graph, differential trees, and scoring.
- **MET-005:** LLMs as implicit method priors, proposal engines, and strong comparison baselines—not independent validators.
- **MET-006:** Level 1 compositional reuse, Level 2 exploratory/directional discovery, and Level 3 possible improvement of the method-learning process.

DMT primarily investigates Level 2, while providing direction-selection experience that could eventually support Level 3.

## 2. Core Distinctions and Terminology

### 2.1 Method versus direction

A **method** specifies how a transformation is performed under conditions. A **direction** identifies a class of changes or target conditions worth exploring. A direction can be useful even when no complete executable method is yet available.

| Construct | Question answered | Typical evidence |
|---|---|---|
| MTU | How can this transformation be executed? | Tests, traces, preconditions, outcomes |
| Success pattern | What structural conditions have been associated with favorable outcomes? | Labeled episodes, solved cases, expert analysis |
| Method Attractor | Which conditional region or family of patterns might be worth reaching? | Pattern provenance and task-conditioned outcomes |
| Directional Transfer Residual | What separates the present state/method from that region? | Feature differences, missing conditions, uncertainty |
| Directional policy | Which candidates deserve exploration next? | Comparative search and evaluation results |
| Transfer validation | Did the proposed direction help on this target? | Independent task-specific evaluation |

### 2.2 Three origins of method growth

DMT complements the series' three learning origins:

1. **Success-Origin:** extract reusable structure from successful procedures.
2. **Failure-Origin:** extract conditional constraints, counterexamples, and recovery possibilities.
3. **Direction-Origin:** use successful structures as hypotheses about where to search when the current task has no directly reusable solution.

These origins can coexist in a single learning episode.

### 2.3 Method Attractor is an operational metaphor

The term **Method Attractor** is used here for a conditional, evidence-bearing *target pattern or target region* that biases search. It does **not** imply a mathematically proven attractor in dynamical systems, nor guaranteed convergence. Where dynamical stability is claimed, a separate proof or empirical stability analysis is required.

## 3. Problem Formulation

Let a task be described by

$$
\tau=(\mathcal S,\mathcal A,T,G,C,\mathcal E),
$$

where $\mathcal S$ is the state space, $\mathcal A$ the available actions or method operators, $T$ the transition model (possibly unknown or stochastic), $G$ the task objective, $C$ the constraints, and $\mathcal E$ the evidence and evaluation protocol. In adversarial domains, $T$ must account for opponent choices; in stochastic domains it may be a transition distribution.

Let $\mathcal P=\{P_1,\ldots,P_k\}$ be a library of conditional success patterns. Each pattern has an applicability predicate, representation, claimed benefit, evidence, uncertainty, and known failure conditions.

DMT seeks a policy for selecting candidate patterns and candidate transformations:

$$
(\hat P,\hat m)=\Pi_{\mathrm{DMT}}(s,\tau,\mathcal P,\mathcal M,\mathcal L),
$$

where $\mathcal M$ is the MTU registry and $\mathcal L$ is the learning ledger. The goal is not to minimize structural distance alone, but to improve independently measured task utility under a specified budget.

A useful evaluation target is:

$$
\Delta_{\mathrm{DMT}}=
J(\Pi_{\mathrm{DMT}};\mathcal T_{\mathrm{test}},B) -
J(\Pi_{\mathrm{baseline}};\mathcal T_{\mathrm{test}},B),
$$

where $B$ is a matched computation, data, and/or tool budget. The sign of $\Delta_{\mathrm{DMT}}$ is an empirical result, not assumed positive.

## 4. Method Attractors: Representing Successful Patterns

### 4.1 From successful episodes to reusable conditions

A successful episode does not by itself establish a reusable success pattern. The proposed extraction process is:

1. Identify task context, goal, constraints, and observed result.
2. Extract candidate structural features associated with success.
3. Separate causal hypotheses from incidental correlations.
4. Record scope, counterexamples, and confidence.
5. Test the pattern across altered states, opponents, or environments.
6. Promote the pattern only with appropriately scoped evidence.

A pattern may refer to a state region (e.g., recoverable support posture), a relational property (e.g., coordinated resources), a process condition (e.g., verified cancellation semantics), or a trajectory property (e.g., maintaining options while approaching a target).

### 4.2 Provisional Method Attractor record

```yaml
attractor_id: MA-CHESS-OPEN-FILE-001
version: 0.1.0
pattern_type: relational_state_region
objective: improve_rook_activity
applicability:
  required:
    - open_or_semi_open_file_exists
  excluded:
    - immediate_forcing_tactical_refutation
structural_features:
  - rook_access_to_file
  - coordination_with_other_pieces
benefit_claim:
  kind: conditional_search_prior
  status: hypothesis
known_counterexamples: []
reachability: unknown
provenance:
  source_type: curated_examples
  dataset_id: unspecified
validation:
  status: unverified
  protocol_id: pending
relations:
  mtu_ids: []
  competing_attractor_ids: []
```

The example is intentionally **unverified**. It specifies the kind of record required, not a discovered chess law.

### 4.3 Multiple and competing attractors

Real tasks often contain competing goals. King safety may conflict with activity; energy efficiency may conflict with recovery speed; code simplicity may conflict with backward compatibility. DMT must support multiple candidate attractors and explicit trade-offs, rather than collapsing them into one presumed best target.

## 5. Directional Transfer Residual (DTR)

A **Directional Transfer Residual (DTR)** is a structured account of the differences, uncertainties, and barriers between the current task state or candidate method and a proposed success pattern.

A provisional representation is

$$
DTR(s,P,\tau)=
(\Delta_f,\Delta_c,\Delta_r,\Delta_u,\Delta_e),
$$

where:

- $\Delta_f$: feature/relational differences;
- $\Delta_c$: constraint or applicability mismatches;
- $\Delta_r$: reachability and transition barriers;
- $\Delta_u$: uncertainty, missing observations, or model limitations;
- $\Delta_e$: evidence gaps for the claimed transfer benefit.

DTR is a **direction-specific view of MTR**, not a replacement for MET-003's broader Applicability, Transformation, and Validation Residuals. Mapping between the two should be explicit:

| DTR component | Related MTR category |
|---|---|
| Feature mismatch | Applicability / Transformation |
| Constraint mismatch | Applicability |
| Reachability barrier | Transformation |
| Model uncertainty | Applicability / Validation |
| Evidence gap | Validation |

A residual can be represented symbolically, numerically, as a graph edit, or as a mixed structured record. Scores must not conceal missing evidence.

### 5.1 Residual reduction is not the objective

A common but dangerous simplification is to choose actions satisfying

$$
d(s_{t+1},P)<d(s_t,P)
$$

at every step. This fails whenever successful plans require detours, sacrifices, temporary instability, or intermediate states that appear less similar to the target.

**Principle DMT-01:** A direction is a search prior, not a monotonic-distance obligation.

A valid plan may temporarily increase DTR while improving long-horizon utility, reachability, or robustness.

## 6. Directional Scoring: Beyond Nearest-Pattern Retrieval

A candidate action $a$, method $m$, or short trajectory $\xi$ can be scored relative to pattern $P$. One provisional heuristic is

$$
Q(s,a,P)=
 w_v\,\widehat V(s')
 -w_d\,\widehat D(s',P)
 +w_o\,\widehat O(s')
 -w_c\,\widehat C(a)
 -w_u\,\widehat U(s',P),
$$

where $s'=T(s,a)$, $\widehat V$ estimates task value, $\widehat D$ estimates structural residual, $\widehat O$ estimates future options/recoverability, $\widehat C$ estimates cost or risk, and $\widehat U$ penalizes unsupported confidence. The weights are task-specific, and this expression is an **illustrative scoring family**, not a validated universal equation.

### 6.1 Hard constraints before soft ranking

Safety, legality of moves, type correctness, conservation laws, or other hard constraints should be applied before soft scoring where feasible. A candidate with a favorable attractor score but an invalid precondition must not be treated as a viable transfer.

### 6.2 Lookahead and adversarial response

For chess and other adversarial settings, scoring must consider opponent responses. A schematic robust form is

$$
Q_{\mathrm{adv}}(s,a,P)
=\min_{b\in\mathcal B(s,a)}\widehat J(s,a,b;P),
$$

with appropriate changes for probabilistic opponents, deeper search, and imperfect information. DMT can guide move ordering or evaluation; it does not supersede minimax, alpha–beta, Monte Carlo tree search, or learned value models.

### 6.3 Counterfactual and opportunity cost

The question is not simply whether an action approaches $P$, but whether it is better than plausible alternatives. Direction evaluation should include competing attractors, alternative plans, and the cost of committing to a direction that later proves unsuitable.

## 7. Structural Localization for Direction Selection

DMT builds on MET-004's Structural Method Localization (SML):

- **UTN:** align semantic roles across different surface names and task descriptions.
- **MRG:** retrieve related methods, refinements, substitutions, generalizations, contradictions, and transfer records.
- **Calling Graph:** identify execution dependencies and affected components when a proposed method is applied.
- **Differential Trees:** localize state, constraint, or method differences and compare candidate revisions.
- **Scoring / Weak Evidence:** rank hypotheses while retaining uncertainty and alternative explanations.

These components need not all be implemented in an initial prototype. Their contracts should remain separable so that each contribution can be ablated.

### 7.1 Retrieval is not validation

A high similarity score or graph-neighborhood match yields a **localization hypothesis**. It does not prove applicability, reachability, tactical soundness, or transfer success. The candidate must pass task-specific verification.

## 8. DMT as a CDE-Guided Search Process

Constrained Delta Evolution (CDE) supplies a possible engine for generating and evaluating state/method changes under evolving constraints. DMT contributes conditional target patterns and directional evidence to the candidate-selection process.

A proposed loop:

1. Observe current state and goal.
2. Retrieve plausible success patterns and MTUs.
3. Compute DTR and identify the dominant unresolved barriers.
4. Generate candidate actions, method edits, or subgoals.
5. Evaluate constraints, predicted value, reachability, and uncertainty.
6. Search ahead; preserve alternative branches and path-dependent evidence.
7. Execute or simulate selected candidates under a validation protocol.
8. Record outcomes, revise direction knowledge, and Relay validated deltas.

The state may evolve together with the constraint representation:

$$
(P_t,S_t)\longrightarrow(P_{t+1},S_{t+1}),
$$

where $P_t$ denotes the applicable constraints/policy context here, **not** a Method Attractor. To avoid notation collision, implementation specifications should use distinct identifiers such as `constraint_set_t` and `attractor_id`.

### 8.1 Path memory and loop control

DMT-guided CDE must not assume that the same delta is valid in every context. It should record path-dependent preconditions, prevent unproductive repeated branches, and establish termination budgets or convergence criteria. A previously pruned branch may be reactivated when assumptions or capabilities change.

## 9. Case Study A: Chess and Success-Pattern Navigation

### 9.1 Research question

Can an explicit, evidence-governed library of strategic success patterns improve decision quality or search efficiency on **previously unseen positions**, relative to strong chess-search baselines?

### 9.2 Candidate patterns

Examples include improved king safety, coordinated pieces, a favorable pawn structure, pressure on a weak square, and an endgame transition with demonstrable benefit. Each is conditional; none guarantees success in isolation.

### 9.3 Proposed experimental setup

Use a small deterministic board game or restricted chess endgame before full chess. Construct a held-out position set with disjoint generation seeds and controlled structural variations. Compare:

- exact search or a strong reference solver where available;
- heuristic search with handcrafted features;
- pattern retrieval without directional scoring;
- pattern-guided search with equalized node/time budget;
- DMT with evidence ledger and negative-transfer controls.

Measure move quality against reference values, nodes expanded, wall-clock time, search robustness, calibration of pattern applicability, and failure rate. Separate training and evaluation positions, including near-duplicate detection.

### 9.4 Key falsification

If DMT provides no benefit after equalizing search budgets and feature access, the claimed value of explicit direction records is not supported in that setting. If it harms tactical correctness, investigate overgeneralization and negative transfer.

## 10. Case Study B: Robot Recovery and Recoverable Regions

A robot may know useful support configurations without having encountered its exact fallen posture. DMT could retrieve candidate **recoverable posture regions** and use them to guide exploration of contact transitions, body orientation, and balance control.

Crucial distinctions:

- **Action slice:** a bounded motion/control skill.
- **State–constraint slice:** a transition in contact, stability, or actuator feasibility.
- **Learning slice:** a change in the recovery method based on trial outcomes.
- **Directional target:** a condition such as stable support, not necessarily an exact pose.

A fall is not automatically a No Branch: it may be recoverable. A No Branch assertion must include the current objective, recovery capabilities, assumptions, and evidence. The relevant theoretical analogues include viability, controlled invariance, reachability, and hierarchical reinforcement learning.

### 10.1 Safe validation

Begin in simulation with actuator limits, contact constraints, and safety envelopes. Compare DMT-guided recovery against model-predictive control, hierarchical RL, curriculum learning, and matched-budget skill retrieval. Use success rate, time to recover, energy, falls, safety violations, and generalization to withheld initial postures.

## 11. Case Study C: AI Coding and Architectural Direction

A coding agent may encounter a new API adaptation task but know success patterns such as explicit cancellation propagation, idempotent retries, resource cleanup, and observable error handling. These are not exact code templates; they are conditional architectural targets.

DMT may rank candidate modifications by whether they move the implementation toward the relevant contract while preserving existing invariants. Structural localization identifies affected functions and dependencies; the MTR records mismatched preconditions and validation gaps.

A suitable experiment uses withheld repositories or tasks and compares LLM-only, LLM+retrieval, LLM+tools/tests, and LLM+MET-DMT under comparable budgets. Independent unit, integration, and adversarial tests determine success. **Passing the same tests used to guide generation is not sufficient evidence of generalization.**

## 12. Case Study D: Beam Boundary Conditions

A simply supported beam and a cantilever beam may share underlying mechanics but differ in boundary conditions and resulting solution structures. DMT should transfer **governing relations and reasoning methods**, not blindly copy formulas or deflection patterns.

Candidate attractors include physically admissible stress/displacement fields satisfying equilibrium, constitutive assumptions, and target boundary conditions. A structural residual can expose the mismatch. Verification may use analytical solutions for tractable cases, numerical methods, and conservation/compatibility checks.

This case illustrates **non-obvious gap transfer**: superficial similarity can be high while direct solution reuse is invalid.

## 13. Case Study E: Scheduling and Strategy Transfer

Scheduling methods may transfer across school buses, deliveries, warehouse operations, or resource allocation only after constraints are re-established. A known successful schedule may suggest useful target structures—low resource count, bounded travel time, robust slack—but the new problem may have incompatible constraints.

DMT should retain competing objectives and explicitly distinguish feasibility from optimization. Evaluate on generated instances with known or bounded optima where possible, and compare against integer programming, constraint programming, established heuristics, and matched-budget search.

## 14. Strategy Learning: Learning Which Direction to Pursue

DMT supports a second-order learning question: **which success pattern should be pursued in which context?**

A direction-selection record may include:

$$
L_D=(\text{context},\text{candidate patterns},\text{chosen direction},
\text{alternatives},\text{outcome},\text{evidence}).
$$

Accumulated records can train or update a directional policy, symbolic rule, retrieval ranker, or parameterized controller. The implementation may be symbolic, neural, or hybrid.

This does not automatically establish autonomous meta-learning. A stronger claim requires demonstrating that updating direction-selection mechanisms improves **future unseen-task learning**, with training cost and opportunity cost accounted for.

### 14.1 Direction switching and abandonment

A robust system must know when to stop approaching an attractor. Triggers may include discovered inapplicability, opponent refutation, excessive risk, evidence decay, or the emergence of a better alternative. Direction abandonment is a legitimate learning result, not merely a failure.

## 15. Negative Knowledge, No Branch, and Reactivation

Negative knowledge should be typed:

- **Invalid:** violates a hard constraint or formal precondition.
- **Refuted under assumptions:** tested and failed within a stated domain.
- **Unpromising under budget:** deprioritized without proof of impossibility.
- **Unknown:** insufficient evidence to judge.
- **Reactivatable:** previously rejected but eligible for reconsideration after changed constraints, capabilities, or evidence.

A branch rejected under one robot's actuator limits may become viable with a different body. A chess plan refuted by one tactical feature may become valid after a positional change. A software approach invalidated by one API contract may become appropriate after interface revision.

**Principle DMT-02:** Do not convert search pruning into universal impossibility. Store the assumptions and reactivation conditions.

## 16. DMT–MTU Interface Proposal

The core MTU fields from MET-002 remain intact. DMT introduces optional, versioned extensions rather than making every MTU direction-aware.

```yaml
method_id: MTU-EXAMPLE-DIRECTION-001
version: 0.1.0
goal: recover_stable_standing
preconditions:
  - recoverable_contact_configuration
transformation:
  type: parameterized_policy_or_plan
invariants:
  - joint_and_contact_safety
relations: []
residual:
  applicability: pending
  transformation: pending
  validation: pending
directional_extension:
  attractor_refs:
    - MA-ROBOT-STABLE-SUPPORT-001
  directional_residual_refs: []
  selection_rationale: candidate_hypothesis
  alternatives_considered: []
  reachability_status: unknown
  negative_transfer_flags: []
evidence:
  status: unverified
  independent_validation_id: null
```

The record must distinguish a proposed target from an observed result and a validated transfer.

## 17. Proposed Directional Transfer Protocol

A minimum protocol can be described by six stages:

| Stage | Input | Output | Gate |
|---|---|---|---|
| 1. Pattern retrieval | Task state and goal | Candidate attractors | Provenance and scope |
| 2. Structural alignment | Candidate attractor and state | DTR | Type/role consistency |
| 3. Candidate generation | DTR, MTUs, constraints | Candidate edits or plans | Hard-constraint checks |
| 4. Comparative search | Candidate plans and alternatives | Ranked hypotheses | Matched budget and uncertainty |
| 5. Independent evaluation | Executed/simulated candidate | Outcome evidence | Task-specific validation |
| 6. Consolidation/Relay | Evidence and residual updates | Versioned direction record | Promotion and rollback rules |

The learning ledger should preserve both successful and failed candidate directions, including why an apparently attractive pattern was misleading.

## 18. Candidate Conformance Rules

The following are **proposed** rules for later `SPEC-004-Directional-Method-Transfer.md`, not evidence that an implementation conforms.

1. **DMT-CONF-001 — Typed attractor:** Every attractor declares its target representation and applicability scope.
2. **DMT-CONF-002 — Provenance:** Every promoted attractor references the evidence from which it was derived.
3. **DMT-CONF-003 — Conditional benefit:** An attractor's benefit is not recorded as universal without proof.
4. **DMT-CONF-004 — Residual separation:** Feature, constraint, reachability, uncertainty, and evidence gaps remain distinguishable.
5. **DMT-CONF-005 — Non-monotonic paths:** Candidate search permits justified temporary increases in structural residual.
6. **DMT-CONF-006 — Constraint precedence:** Hard constraint violations cannot be overridden by a favorable soft score.
7. **DMT-CONF-007 — Alternatives:** Direction selection records competing plausible targets or explains their absence.
8. **DMT-CONF-008 — Independent validation:** Retrieval or LLM endorsement alone cannot promote a direction to verified status.
9. **DMT-CONF-009 — Negative knowledge typing:** Invalid, refuted, deprioritized, and unknown are not conflated.
10. **DMT-CONF-010 — Reactivation:** Rejected directions retain scope and conditions under which reevaluation is allowed.
11. **DMT-CONF-011 — Budget accounting:** Comparative evaluation includes retrieval, scoring, search, and validation costs.
12. **DMT-CONF-012 — Versioned Relay:** Transferred direction records include source, version, conditions, and recipient validation status.
13. **DMT-CONF-013 — Opponent/environment modeling:** Adversarial or stochastic transitions are represented in evaluation when relevant.
14. **DMT-CONF-014 — Evidence labels:** Hypothesized, tested, refuted, and validated claims remain visibly distinct.

## 19. Testable Hypotheses

Each hypothesis requires preregistered metrics, held-out tasks, and matched comparison budgets.

| ID | Hypothesis | Primary measurement | Disconfirming result |
|---|---|---|---|
| DMT-H01 | Conditional success patterns improve search efficiency | Nodes/time to fixed quality | No gain after overhead |
| DMT-H02 | DTR improves transfer candidate ranking | Top-k valid transfer rate | Equal or worse than similarity retrieval |
| DMT-H03 | Reachability-aware scoring reduces negative transfer | Failed transfer rate | No reduction or increased failures |
| DMT-H04 | Non-monotonic search beats greedy residual minimization | Task success on detour cases | No gain on held-out detours |
| DMT-H05 | Explicit direction-switch records improve adaptation | Recovery after misleading attractors | No improvement |
| DMT-H06 | Pattern scope/evidence labels improve calibration | Calibration error, abstention quality | No gain |
| DMT-H07 | Direction records improve cross-instance reuse | Unseen-task performance | Benefits disappear on distribution shift |
| DMT-H08 | Directional learning ledger improves later search | Learning curve across task batches | No sustained gain after cost accounting |
| DMT-H09 | Multi-attractor comparison improves robust planning | Regret and failure rate | Single-target approach matches/exceeds |
| DMT-H10 | Cross-agent Relay provides useful direction priors | Recipient performance after independent adaptation | No gain versus direct baseline |

A negative result can still be a valuable Relay outcome if it identifies scope, confounds, and failure modes.

## 20. Validation Roadmap: Low-Hanging Fruit First

### Phase A — Controlled directional search

Begin with a small, fully observable game or synthetic planning environment. Use known optimal values or a reliable reference solver. Compare baseline search, heuristic search, pattern-guided search, and DMT with identical computation limits. Test both favorable and deliberately misleading patterns.

**Exit criterion:** measurable improvement on withheld instances *or* a reproducible characterization of where DMT fails.

### Phase B — Structural MTU integration

Add typed MTUs, MRG/UTN-style alignment where needed, and DTR records. Evaluate whether structural localization contributes beyond feature-based retrieval. Run ablations for each added component.

**Exit criterion:** component-level evidence that added structure is worth its maintenance and runtime cost.

### Phase C — Transfer across altered conditions

Test robot recovery in simulation, coding interfaces with altered constraints, or scheduling under distribution shifts. Preserve validation separation and compare against domain-appropriate strong methods.

**Exit criterion:** evidence of robust transfer with controlled negative-transfer risk.

### Phase D — Persistent directional learning and Relay

Update pattern selection from previous episodes; freeze the update policy for held-out evaluations; test whether new agents benefit from transferred direction records after their own validation.

**Exit criterion:** independently measured improvement across later task batches, not merely growth in registry size.

## 21. Baselines, Ablations, and Experimental Controls

DMT must not claim novelty solely because it stores strategic patterns. Related capabilities exist in heuristic search, hierarchical reinforcement learning, case-based planning, goal-conditioned policies, options, curriculum learning, program synthesis, and learned value functions.

At minimum, compare against:

1. Domain-standard search/planning with equivalent evaluation access.
2. Search with the same handcrafted or learned features but without explicit DTR.
3. Nearest-pattern retrieval without directional trajectory evaluation.
4. DMT without evidence calibration, to isolate the contribution of provenance and uncertainty.
5. DMT without learning ledger, to test persistent benefit.
6. Where appropriate, LLM-only and LLM+tools/tests baselines.

Control for compute, number of simulations, solver calls, examples, expert labels, model access, and test leakage. Report both mean performance and adverse tails, especially catastrophic negative transfer.

## 22. Relationship to Existing Research

DMT is a proposed **integration and research framing**, not a claim that direction-guided planning or reusable skills are new in isolation. Particularly relevant bodies of work include:

- **Heuristic search and planning:** informed search, admissible heuristics, and the trade-off between search guidance and completeness/optimality.
- **Case-based reasoning:** retrieving and adapting prior solutions under changed circumstances.
- **Hierarchical reinforcement learning and options:** temporally extended actions with initiation sets, internal policies, and termination conditions.
- **Goal-conditioned reinforcement learning and hindsight experience replay:** using goal representations and relabeled experience to improve generalization.
- **Model-predictive control and viability theory:** evaluating reachability, safety, and recoverability under dynamical constraints.
- **AlphaZero-style planning:** combining learned policy/value estimates with tree search; a strong conceptual comparison for chess-like tasks.
- **Program synthesis and skill libraries:** structured, executable reuse and adaptation of learned procedures.

The differentiating **hypothesis** for MET-DMT is that an explicit, versioned relationship among conditional success patterns, structural residuals, method units, negative knowledge, and validation evidence can improve reuse, diagnosis, and cumulative transfer. This difference must be demonstrated empirically.

### Selected references for contextual comparison

1. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning*. Artificial Intelligence, 112(1–2), 181–211.
2. Hart, P. E., Nilsson, N. J., & Raphael, B. (1968). *A formal basis for the heuristic determination of minimum cost paths*. IEEE Transactions on Systems Science and Cybernetics, 4(2), 100–107.
3. Schank, R. C. (1982). *Dynamic Memory: A Theory of Reminding and Learning in Computers and People*. Cambridge University Press.
4. Silver, D., et al. (2018). *A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play*. Science, 362(6419), 1140–1144.
5. Andrychowicz, M., et al. (2017). *Hindsight Experience Replay*. Advances in Neural Information Processing Systems 30.
6. Kober, J., Bagnell, J. A., & Peters, J. (2013). *Reinforcement learning in robotics: A survey*. International Journal of Robotics Research, 32(11), 1238–1274.
7. Aubin, J.-P. (1991). *Viability Theory*. Birkhäuser.

These references establish neighboring concepts and comparison requirements; they do not validate MET-DMT's proposed performance advantages.

## 23. Failure Modes and Safety Boundaries

**Pattern overfitting.** A pattern extracted from successful examples may encode accidental correlations rather than a transferable mechanism.

**Attractor fixation.** The agent may persist with a plausible target despite stronger alternatives or new evidence.

**Misleading proximity.** Structural similarity can hide tactical refutations, infeasible constraints, or unmodeled dynamics.

**Metric gaming.** A system may optimize a proxy residual while harming the real task objective.

**Search overhead.** Explicit pattern retrieval and evidence bookkeeping may cost more than they save.

**Negative transfer.** A direction valid in one environment may systematically fail in another.

**Unreliable validation.** LLM judgments, training rewards, or reused tests may give false confidence.

**Unsafe exploration.** Robot trials must respect safety envelopes and begin with controlled simulation where appropriate.

Mitigations include uncertainty labels, competing hypotheses, independent tests, conservative promotion rules, ablations, and explicit rollback/reactivation mechanisms.

## 24. Open Questions and Explicit Leftovers

1. How should success patterns be extracted without encoding superficial correlations?
2. What is the right representation for relational patterns spanning different task domains?
3. When should a pattern be a standalone Method Attractor versus an MTU goal field?
4. Can directional residuals be calibrated across incomparable metrics without false precision?
5. How should CDE balance temporary divergence from a target against long-horizon value?
6. Which direction-selection improvements are attributable to explicit structure rather than stronger search features?
7. How can an agent identify when an attractor should be abandoned, split, merged, or generalized?
8. What minimal evidence supports promotion of a pattern to a reusable Relay Piece?
9. How do we prevent data leakage between attractor discovery and held-out transfer evaluation?
10. Can directional knowledge improve learning efficiency after accounting for the cost of building and maintaining the knowledge base?
11. How should negative knowledge be revised when the agent's capabilities or environment change?
12. Can method direction learning generalize across chess, robotics, coding, and scheduling without erasing domain-specific constraints?
13. When does an improvement in direction selection qualify as *learning to learn* rather than a one-time heuristic optimization?
14. Which elements belong in `SPEC-004`, and which should remain experimental plugins?

These are deliberate **Explicit Leftovers** for future research, not hidden implementation assumptions.

## 25. Conclusions and Relay Guidance

Directional Method Transfer proposes that known successful structures can function as **conditional directional evidence** for exploring unfamiliar tasks. A successful method is not only something to copy; it can also reveal a region of state or method space worth investigating. Yet directional guidance must be conditioned on applicability, reachability, adversarial response, uncertainty, and independent validation. In particular, a good method may require temporary movement away from the apparent target.

DMT extends MET's research vocabulary from **learning how to execute a method** to **learning which directions of method evolution are worth pursuing**. Its practical value remains a falsifiable hypothesis. The preferred first experiment is a small, independently solvable search environment, followed by carefully controlled MTU integration and cross-task transfer.

**Relay principle:** preserve not only a successful path, but also *why that direction was chosen, which alternatives were considered, which assumptions made it plausible, where it failed, and what evidence would justify revisiting it.*

---

## Appendix A — Placement in the MET v0.1.0 Repository

**Primary location:** `research/MET-007-Directional-Method-Transfer.md`

**Direct specification target:** `specifications/SPEC-004-Directional-Method-Transfer.md`

**Related cases:**

- `cases/CASE-002-Robot-Recovery-and-Action-Closure.md`
- `cases/CASE-003-Chess-and-Success-Attractors.md`
- `cases/CASE-004-Beam-Boundary-Condition-Transfer.md`
- `cases/CASE-005-Scheduling-Method-Relay.md`

**Related extensions:**

- `extensions/EXT-002-Adaptive-Method-Segmentation.md`
- `extensions/EXT-003-Negative-Knowledge-and-Reactivation.md`
- `extensions/EXT-004-Method-Attractors-and-Strategy.md`
- `extensions/EXT-005-Collective-Method-Relay.md`

**Suggested figures:**

- `figures/Fig-008-Directional-Method-Transfer.png`
- `figures/Fig-009-Verified-Method-Learning-Loop.png`

## Appendix B — Minimal DMT Experiment Record

```yaml
experiment_id: DMT-EXP-001
domain: small_deterministic_game
hypothesis_id: DMT-H01
split:
  training: specified_before_run
  validation: specified_before_run
  test: held_out
baseline:
  algorithm: heuristic_search
  search_budget: matched
intervention:
  algorithm: pattern_guided_search
  attractor_registry_version: frozen_before_test
  search_budget: matched
metrics:
  - move_quality_against_reference
  - nodes_expanded
  - wall_clock_time
  - negative_transfer_rate
ablations:
  - without_directional_residual
  - without_evidence_calibration
  - without_learning_ledger
promotion_rule:
  require_independent_validation: true
  require_budget_accounting: true
status: proposed_not_executed
```

## Appendix C — Proposed Follow-On Work

1. Formalize attractor, DTR, and direction-selection records in `SPEC-004`.
2. Construct small-game instances with both useful and misleading success patterns.
3. Implement matched-budget search baselines and leakage-resistant data splits.
4. Record failed directions with typed negative evidence and reactivation conditions.
5. Test whether accumulated directional evidence improves later held-out tasks.
6. Relay only versioned, scope-limited, independently evaluated findings.

**End of MET-007 — Directional Method Transfer.**
