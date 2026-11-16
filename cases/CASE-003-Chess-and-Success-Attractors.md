# CASE-003 — Chess and Success Attractors

**MET — Method Evolution and Transfer**  
**Research Relay Piece · v0.1.0 · Case Study 003**  
**Status:** Proposed research case; no experimental results are claimed  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Companion documents:** MET-001 through MET-008; SPEC-001 through SPEC-006  
**License:** Apache-2.0 (proposed repository license)

---

## Abstract

Chess offers a compact but demanding testbed for **Directional Method Transfer (DMT)**. A player routinely encounters positions never previously seen, yet can still exploit learned strategic patterns, tactical motifs, plans, and favorable structural configurations. The central hypothesis of this case is that successful precedents need not be copied as exact positions or move sequences: they may instead act as **conditional directional evidence** about promising regions of a search space. We call such evidence-bearing targets *Method Attractors*, without implying a mathematically proven attractor in the dynamical-systems sense.

This case specifies how to represent chess-oriented Method Transfer Units (MTUs), identify Directional Transfer Residuals (DTRs), use Structural Method Localization (SML) to retrieve relevant precedents, and couple candidate directions to legal adversarial search and independent evaluation. It distinguishes **position resemblance**, **plan applicability**, **reachability under opponent responses**, **task performance**, **transfer effectiveness**, and **persistent method-learning gain**. A staged experimental design starts with fully solvable miniature games and small chess endgames before considering full chess. Strong baselines, ablations, negative transfer, leakage controls, and falsification criteria are required throughout.

**Keywords:** Method Evolution and Transfer; Directional Method Transfer; Method Attractor; Chess; Strategy Learning; Structural Method Localization; Method Transfer Residual; CDE; Negative Knowledge; Relay.


---

![Fig-006 — Directional Method Transfer](../figures/Fig-006-Directional-Method-Transfer.png)

*Figure 006. Attractor-guided directional method transfer with contextual residuals and non-monotonic CDE search.*

---

## 1. Research question and scope

The motivating observation is simple: the space of chess positions is vastly larger than any individual player's experience. Nevertheless, a competent player often recognizes useful structures in an unfamiliar position: an open file that could be occupied, a weak square that might be exploited, a favorable king-and-pawn ending, a mating net, or a coordination pattern worth creating.

The proposed MET question is **not** whether humans or modern chess engines already use pattern recognition and search. They do. Rather, it is:

> Can evidence about successful strategic structures be explicitly represented as transferable method units and directional targets, then reused and revised across unseen positions with measurable benefit beyond strong search, evaluation, retrieval, and memory baselines?

This case is deliberately bounded. It does not claim that MET surpasses modern chess engines, that success-attractor language is new to chess science, or that explicit symbolic representations are always preferable to learned neural representations. It proposes an experimentally testable integration and evidence-management layer.

### 1.1 Main research objectives

1. Represent a successful chess *pattern or plan* as a scoped, evidence-bearing MTU rather than a memorized board snapshot.
2. Define residuals between an unfamiliar position and a candidate successful structure.
3. Separate strategic desirability from tactical and adversarial feasibility.
4. Permit non-monotonic paths in which temporary material or positional concessions are justified by longer-horizon gains.
5. Record both successful and failed transfers, including conditional No Branch and reactivation.
6. Test whether accumulated transfer records improve performance on held-out positions under matched computational budgets.

### 1.2 Non-goals

- Building a new grandmaster-strength chess engine in v0.1.0.
- Replacing minimax, alpha-beta, Monte Carlo tree search, or neural evaluation with a single similarity metric.
- Treating human strategic explanations as proof of causation.
- Equating larger method libraries with verified method learning.
- Claiming that a favorable board pattern is sufficient for victory.

---

## 2. The motivating distinction: position copying versus structural direction

Consider a player who knows that occupying an open file with a rook can be useful. A novel position may contain no previously seen move sequence, yet the player can still investigate whether an open-file occupation plan is relevant.

There are at least four distinct objects:

1. **Observed precedent:** a historical position or game in which a plan worked.
2. **Abstract structure:** the features thought to matter, such as open-file access, piece coordination, king safety, and tactical support.
3. **Transfer hypothesis:** the claim that the abstract structure is relevant to the present position.
4. **Validated target plan:** a legal, opponent-aware continuation whose quality is supported by evaluation or an outcome test.

A superficial resemblance between two positions establishes only a retrieval lead. It does not establish items 3 or 4.

### 2.1 Example: open-file control

A candidate target is not “make the board look like Game X.” It is closer to:

- Obtain useful rook activity on an open or semi-open file;
- Preserve king safety and tactical soundness;
- Avoid allowing a decisive counterattack;
- Retain or increase access to relevant invasion squares;
- Verify that the target remains valuable in the actual pawn structure and piece configuration.

The same visual pattern may be advantageous, neutral, or losing depending on tactics and timing. This dependence belongs in the MTU's applicability conditions and evidence scope.

---

## 3. Definitions

### 3.1 Chess state

Let a chess state be

$$
S_t=(B_t,\tau_t,C_t,E_t,H_t),
$$

where $B_t$ is the piece placement, $\tau_t$ is the side to move, $C_t$ denotes castling rights, $E_t$ the en-passant state, and $H_t$ the history-dependent information relevant to repetition and move-count rules. A FEN string captures several, but not all, history-dependent facts needed for some adjudications. Experiments requiring repetition claims must preserve the necessary history.

Let $\mathcal{L}(S)$ be the legal moves and $T(S,a)$ the rules-compliant transition.

### 3.2 Method Transfer Unit (MTU)

A chess MTU is a conditional, reusable description of a plan, maneuver, tactical motif, or decision rule. Its minimum research fields are:

$$
M=(G,S,P,T,O,I,R,\Delta,E,V),
$$

where $G$ is the goal, $S$ the state interface, $P$ preconditions, $T$ the proposed transformation or policy, $O$ expected outcomes, $I$ invariants and constraints, $R$ relations, $\Delta$ residuals, $E$ evidence, and $V$ version/provenance.

The executable component may be a parameterized policy, a plan generator, a rule, a move sequence template, or a hybrid. An MTU is not required to be purely symbolic.

### 3.3 Method Attractor

A **Method Attractor** is a set of desirable state or method properties associated with a goal, together with applicability conditions, counterexamples, and evidence. In this research program, “attractor” is an operational metaphor for a search target, **not** a claim that all trajectories converge to it.

An attractor specification may be written

$$
A=(\phi_A,\mathcal{C}_A,\mathcal{X}_A,\mathcal{E}_A),
$$

where $\phi_A(S)$ measures or tests target properties, $\mathcal{C}_A$ specifies applicability, $\mathcal{X}_A$ lists exclusions and counterexamples, and $\mathcal{E}_A$ records evidence.

### 3.4 Directional Transfer Residual (DTR)

A DTR is a typed account of what separates the current state and available methods from a candidate target. It may include:

- **Structural residual:** missing or mismatched positional features;
- **Applicability residual:** unmet prerequisites for a known plan;
- **Constraint residual:** tactical, legal, or strategic limitations;
- **Reachability residual:** uncertainty about whether the target can be reached against best or plausible opponent responses;
- **Adversarial residual:** counterplay or opponent-specific threats;
- **Validation residual:** evidence needed to support the transfer claim.

Residuals can be qualitative, numeric, interval-valued, or explicitly unknown. They must not be silently collapsed into a single uncalibrated scalar.

---

## 4. Chess-specific MTU families

| Family | Example | Typical preconditions | Validation concern |
|---|---|---|---|
| Tactical motif | Pin, fork, deflection | Exact piece geometry and tempo | Forced variations, legality |
| Positional plan | Open-file occupation | File access, rook mobility, king safety | Counterplay and timing |
| Structural transformation | Favorable pawn break | Pawn support, tactical readiness | Irreversibility and resulting structure |
| Endgame method | Opposition or triangulation | Material and tempo conditions | Tablebase correctness when covered |
| Defensive method | Exchange or blockade | Threat structure and resources | Robustness against strongest replies |
| Meta-strategy | Change plan when prerequisites fail | Residual or evidence threshold | Benefit relative to fixed strategy |

A method family may contain both human-readable conditions and learned components. MTU boundaries are hypotheses to be tested, not immutable ontological truths.

---

## 5. Three complementary slicing modes

### 5.1 Execution slicing

A plan can be segmented into meaningful actions: prepare a pawn break, activate a piece, induce a weakness, exploit an entry square. Unlike a fixed game transcript, an execution slice may admit multiple legal implementations.

### 5.2 State–constraint slicing

Transitions are segmented at changes in strategic or tactical constraints: an open file appears, king safety deteriorates, a pinned defender is released, or a passed pawn becomes unstoppable. These events often define more transferable boundaries than move numbers.

### 5.3 Learning-history slicing

A system may first learn an open-file rule, discover a counterexample, revise the applicability conditions, and later recover the rule under a narrower scope. Each revision is a method-learning slice, even when no game move occurs during the revision.

**Design consequence:** execution history, board-state history, and method-revision history must have distinct identifiers and links. Treating them as one timeline obscures what was learned.

---

## 6. Structural Method Localization (SML)

A proposed localization pipeline is:

1. **Parse the task:** goal, side to move, legal state, available resources, time/search budget.
2. **Extract features:** material, king safety, pawn structure, mobility, threats, tactical motifs, and relevant history.
3. **UTN alignment:** map task concepts and stored MTU vocabulary to compatible semantic roles.
4. **Retrieve candidate MTUs and attractors:** use structural indices, embeddings, graph relations, or hybrid retrieval.
5. **Traverse Method Relation Graph (MRG):** inspect dependencies, prerequisites, substitutions, refinements, and prior transfer attempts.
6. **Compute typed DTRs:** identify missing conditions, counterplay, reachability uncertainty, and verification gaps.
7. **Generate candidate plans:** produce legal candidate moves or multi-move plan templates.
8. **Hand off to independent adversarial evaluation:** never promote a retrieval score to proof of plan quality.

Calling Graphs can represent plan subroutine dependencies; Differential Trees can localize which features changed between the source precedent and target position. These are optional engineering structures whose incremental value must be measured.

### 6.1 Localization output contract

A localization result should include: task/position ID, candidate MTU IDs and versions, feature mappings, applicability checks, typed residuals, confidence and uncertainty, counterexample links, proposed evaluation protocol, and an explicit `unverified` status until tested.

---

## 7. Directional scoring with adversarial feasibility

A provisional candidate score can be expressed as

$$
Q(S,a,A)=\alpha V(S')-\beta D(S',A)+\gamma F(S')-\delta C(a)-\eta U(S',A),
$$

where $S'=T(S,a)$, $V$ estimates position value, $D$ is a structural residual, $F$ measures future flexibility or reachability, $C$ captures costs or risks, and $U$ represents uncertainty. The formula is illustrative, not a validated universal chess evaluation function.

Chess requires an adversarial extension. For example, at finite depth $d$, the relevant quantity is based on legal alternating play, not solely the position after our move:

$$
Q_d(S,a,A) \approx \min_{b\in\mathcal L(T(S,a))}
\widehat{W}_{d-2}(T(T(S,a),b),A),
$$

for a maximizing player facing a minimizing opponent, with appropriate handling of perspective, terminal states, and search depth. Practical implementations may use alpha-beta, minimax, MCTS, or other search procedures. DMT contributes candidate ordering, plan priors, or features; it does not waive the need for opponent-aware analysis.

### 7.1 Non-monotonic progress

A strong plan may require temporary sacrifices, retreat, simplification, or loss of a superficially favorable feature. Therefore the system **must not** require

$$
D(S_{t+1},A)<D(S_t,A)
$$

at every move. Progress should be judged over a justified horizon, under constraints and adversarial responses. This is a central reason to integrate DMT with CDE-style multi-step candidate evolution rather than a greedy nearest-pattern heuristic.

### 7.2 Multiple attractors

Different strategic goals may conflict. A system may need to trade king safety, material, activity, and endgame prospects. Candidate attractors should be compared with explicit priorities, uncertainty, and constraints; a single nearest-attractor decision is insufficient.

---

## 8. CDE as a candidate-evolution substrate

Constrained Delta Evolution (CDE) can be investigated as a way to represent and govern candidate plan revisions:

$$
(P_t,S_t)\rightarrow(P_{t+1},S_{t+1}).
$$

Here $P_t$ includes the active plan, applicable constraints, candidate attractor, and scoring assumptions. $S_t$ is the board state or a simulated search state. A *delta* may alter the plan, change its decomposition, or update an applicability condition after a counterexample.

A research implementation should record:

- Parent and child candidate IDs;
- Proposed delta and its source;
- Legal move sequence or abstract plan modification;
- Position/history hash;
- Constraints and invariants checked;
- Opponent replies considered;
- Search budget and evaluation result;
- Whether a branch is pruned, refuted, or merely unexplored.

CDE's path-memory and loop-control ideas can be useful for method revisions and repeated searches. They should not be confused with chess rules governing repetitions, nor should “no repeated delta” be imposed as an absolute prohibition on legitimate repeated chess moves. The CDE constraint applies to a *specified method-evolution path and delta identity*, not automatically to all board transitions.

---

## 9. No Branch, negative knowledge, and reactivation

A lost game, a failed plan, and a mathematically impossible continuation are different kinds of evidence.

| Observation | Correct interpretation | Revisit? |
|---|---|---|
| A plan lost one game | Negative empirical outcome under observed conditions | Yes |
| Engine search finds a tactical refutation at bounded depth | Refutation under stated search and evaluation assumptions | Possibly |
| Tablebase proves a result in its covered endgame state | Exact outcome for that legal state under tablebase rules | Revisit if task/state changes |
| Search budget exhausted | Unknown, not impossible | Yes |
| Candidate violates legal move rules | Invalid candidate for that state | Only after state changes |

No Branch entries require scoped conditions, reason, evidence, timestamp/version, and a reactivation trigger. Examples include a new tactical resource, different move order, improved evaluation, altered target, or new evidence.

**Negative knowledge should reduce repeated mistakes without freezing exploration.**

---

## 10. Worked conceptual scenario: a novel position with a familiar plan

**Scenario (illustrative, not an analyzed legal position):** a player faces a middlegame position with a semi-open file, a backward opposing pawn, and an exposed king. The method registry contains a previously successful plan for occupying a file and increasing pressure against a weak pawn.

**Step A — Retrieve.** SML finds an open-file pressure MTU because of matching structural roles.

**Step B — Check applicability.** The new position differs: the opposing player has a forcing kingside attack and the intended rook lift leaves the back rank vulnerable.

**Step C — Record residual.** Applicability residual: insufficient king safety. Transformation residual: a defensive tempo or different rook route is required. Validation residual: tactical soundness against forcing replies is unknown.

**Step D — Generate alternatives.** Candidate 1 directly occupies the file. Candidate 2 first addresses king safety. Candidate 3 abandons the attractor and seeks simplification.

**Step E — Evaluate.** A legal search procedure evaluates all candidates under matched budgets and records the principal variations, uncertainty, and failure conditions.

**Step F — Learn.** If Candidate 2 consistently performs better on appropriately held-out positions, the registry may propose a refined rule: *file occupation is useful only after urgent king-safety constraints are satisfied*. The refined rule remains provisional until independently tested.

The key learning object is not the remembered move sequence but the **conditional direction-selection rule** and its validated limits.

---

## 11. Success-Origin, Failure-Origin, and Direction-Origin learning

**Success-Origin:** extract reusable structures from previously effective plans; verify whether those structures predict benefits outside the source examples.

**Failure-Origin:** analyze failed transfers and counterexamples; revise preconditions, branch exclusions, or recovery plans.

**Direction-Origin:** learn which kinds of structural targets tend to be useful in which classes of unfamiliar positions, even when no direct move sequence transfers.

These mechanisms may interact. A failure-origin correction can change the scoring of an attractor; a direction-origin rule can trigger retrieval of a success-origin MTU; a verified transfer can become a new precedent.

---

## 12. Strategy learning as a distinct target

MET should distinguish three levels of evidence:

1. **Method execution:** a stored plan is applied successfully in a position.
2. **Directional transfer:** a stored strategic target helps select or improve a plan for a new position.
3. **Direction-selection learning:** the system improves its *policy for choosing among candidate targets* using accumulated experience.

The third is the strongest learning claim in this case. It requires a longitudinal or sequential evaluation in which learning updates from earlier tasks improve decisions on later, unseen tasks. Merely adding more annotated games to a retrieval corpus does not by itself establish the mechanism of improvement.

A direction-selection policy might condition on $S$, goal $G$, candidate attractors $A_i$, uncertainty $U_i$, and resource budget $B$:

$$
\pi_{\mathrm{dir}}(A_i\mid S,G,U,B).
$$

Its implementation could be a rule set, a learned model, a graph policy, or a hybrid. Comparisons should isolate the contribution of explicit MTU/DTR records from generic supervised or reinforcement learning.

---

## 13. Example research record (non-normative)

```yaml
case_id: CASE-003-ILLUSTRATIVE-001
status: proposed_unverified
task:
  domain: chess
  position_id: held_out_position_001
  side_to_move: white
  objective: maximize_expected_result
candidate_attractor:
  id: ATTR-OPEN-FILE-PRESSURE
  target_features:
    - useful_rook_file_activity
    - sustainable_pressure_on_weakness
  applicability:
    - tactical_soundness_required
    - king_safety_adequate
  exclusions:
    - forcing_counterattack_unanswered
method_unit:
  id: MTU-FILE-OCCUPATION
  version: 0.1.0-proposal
  execution_type: conditional_plan_template
residuals:
  applicability:
    - king_safety_unresolved
  transformation:
    - move_order_adaptation_needed
  validation:
    - opponent_aware_search_pending
candidate_directions:
  - direct_file_occupation
  - improve_king_safety_then_occupy
  - switch_to_defensive_simplification
verification:
  engine_or_solver: not_run
  result: unverified
  independent_evidence: []
learning_ledger:
  provenance: conceptual_example
  next_action: evaluate_on_held_out_positions
```

A production schema should be defined in the SPEC series; this example illustrates the conceptual contract only.

---

## 14. Experimental program: low-hanging fruit first

### Phase 0 — Infrastructure and validity

Implement or reuse a rules-correct game environment, a deterministic position identifier, legal move generation, game-result adjudication, reproducible seeds, and evaluation logging. Validate the evaluator against independent known positions and unit tests. Maintain separate training, development, and test sets.

### Phase 1 — Fully solvable miniature games

Start with a small deterministic adversarial game whose states can be exhaustively solved. Extract success-pattern candidates from a restricted training subset, then test whether direction-based retrieval or ordering improves search efficiency on unseen states without changing the optimal result.

**Why this matters:** exact minimax values provide a reliable oracle and expose cases where a visually appealing attractor is strategically wrong.

### Phase 2 — Chess endgame microdomains

Select a narrowly defined endgame family with exact tablebase coverage. Compare explicit MTU/DTR guidance with tablebase-based or standard-search baselines. Avoid leaking tablebase answers into features used by the experimental condition while withholding them from baselines.

### Phase 3 — Small-board or constrained middlegame tasks

Introduce longer horizons, competing attractors, tactical traps, and non-monotonic routes. Test plan switching, counterexample recording, and reactivation. Ensure the rules and adjudication of any chess variant are clearly specified.

### Phase 4 — Full chess, only if justified

Investigate whether the structural layer adds measurable value to a strong, fixed engine under equal compute and training conditions. Expect small or null gains; a null result is informative. Do not imply that success in miniature games establishes superiority in full chess.

---

## 15. Baselines and controlled comparisons

At minimum, compare:

| ID | Baseline or condition | Purpose |
|---|---|---|
| B0 | Rules-correct unguided search | Minimal search reference |
| B1 | Search with standard handcrafted evaluation | Conventional structural heuristic baseline |
| B2 | Search with learned value/policy prior | Learned guidance baseline |
| B3 | Search with ordinary case retrieval or pattern library | Tests value beyond precedent retrieval |
| B4 | Search with generic structured memory | Tests value beyond persistent memory |
| M0 | MET with MTU retrieval only | MTU contribution |
| M1 | MET + typed DTR | Residual contribution |
| M2 | MET + attractor-based DMT | Directional contribution |
| M3 | MET + revision ledger and reactivation | Longitudinal learning contribution |

Ablate each structural component under equal position sets, engine/search versions, hardware, inference budget, and tuning opportunities. Count retrieval, graph traversal, LLM calls, memory maintenance, and validation overhead as part of total cost.

A particularly important comparison is **strong engine + same strategic features but without MET's persistent residual/transfer governance**. Without it, any gain could simply reflect better features or more search rather than a new method-learning mechanism.

---

## 16. Evaluation metrics

### 16.1 Task performance

- Exact optimal-move agreement in solved microdomains;
- Win/draw/loss or normalized outcome against fixed opponents;
- Regret relative to exact or sufficiently strong reference evaluation;
- Tactical blunder rate and rule violations.

### 16.2 Search and cost

- Nodes expanded to reach a fixed decision-quality threshold;
- Wall-clock time, memory, energy or compute where measurable;
- Retrieval and localization latency;
- LLM token and validation costs;
- Variance across random seeds and positions.

### 16.3 Transfer quality

- Held-out position performance with and without source-method access;
- Accuracy of MTU applicability predictions;
- Calibration of attractor confidence and DTR uncertainty;
- Negative transfer frequency and severity;
- Benefit under distribution shift, including changed tactical constraints.

### 16.4 Persistent learning

- Improvement across successive batches of unseen tasks;
- Retention after method updates;
- Reuse of validated transfer rules across disjoint position families;
- Performance when prior learning records are removed or shuffled;
- Net gain after accounting for all learning and memory costs.

Report confidence intervals and per-position paired comparisons where appropriate; avoid selecting only successful examples.

---

## 17. Leakage and confounding controls

Chess is unusually vulnerable to hidden memorization because games, openings, endgame tables, and engine analyses are widely available. A valid experiment must specify:

1. Whether the base model or engine may have seen test positions or close transpositions;
2. How train/test splits handle transpositions, near-duplicate structures, and source-game families;
3. Whether annotations, evaluations, or tablebase outputs enter retrieval indexes;
4. Whether the experimental condition receives additional compute or stronger search;
5. Whether MTU extraction uses the same test positions later claimed as unseen;
6. Whether method selection is tuned on the test set;
7. How stochastic variation and opponent selection are controlled.

Where strict contamination guarantees are impossible, report the limitation rather than claiming clean out-of-distribution generalization.

---

## 18. Proposed conformance checks

These are **candidate requirements** for future executable conformance tests, not tests already run.

- **C003-01:** Every tested position must have a rules-correct, reproducible state identifier.
- **C003-02:** Every MTU must declare its goal, applicability, source, version, and evidence status.
- **C003-03:** Every attractor must distinguish target features from applicability conditions.
- **C003-04:** Attractor resemblance must never imply automatic transfer validation.
- **C003-05:** Candidate moves and continuations must be legal under the recorded state.
- **C003-06:** Search-based evaluations must include opponent responses or state the approximation.
- **C003-07:** DTRs must preserve their types and unresolved uncertainties.
- **C003-08:** Direction scoring must support non-monotonic trajectories.
- **C003-09:** A No Branch record must include scope, evidence, and reactivation conditions.
- **C003-10:** Search exhaustion must be labeled unknown rather than impossible.
- **C003-11:** Learning-history revisions must link to their triggering evidence.
- **C003-12:** MTU revisions must preserve provenance and version relationships.
- **C003-13:** Training and test evidence must be separated and auditable.
- **C003-14:** Baselines must have comparable compute and tuning budgets.
- **C003-15:** Negative transfer and failed attractors must be reported.
- **C003-16:** Evaluation must include total system overhead.
- **C003-17:** Task success, transfer success, and persistent learning gain must be separate claims.
- **C003-18:** Relay exports must include known exclusions, unresolved residuals, and limitations.

---

## 19. Testable hypotheses and falsification criteria

| ID | Hypothesis | Suggested test | Evidence against |
|---|---|---|---|
| H003-01 | Scoped MTUs improve reuse over raw example retrieval | Held-out miniature positions | No gain against B3 |
| H003-02 | Typed DTRs reduce negative transfer | Add misleading precedents | Same or worse misapplication |
| H003-03 | Attractor guidance reduces search cost | Matched-budget solved positions | No node/time savings |
| H003-04 | Opponent-aware DMT outperforms greedy residual reduction | Tactical trap positions | Greedy performs as well or better |
| H003-05 | Non-monotonic plan search improves target reachability | Sacrifice/retreat scenarios | No improvement after overhead |
| H003-06 | Conditional No Branch reduces repeated failed exploration | Recurrent counterexample sets | Repeated failures unchanged |
| H003-07 | Reactivation prevents stale negative knowledge | Change prerequisites or evaluation | Valid options remain suppressed |
| H003-08 | Direction-selection rules transfer across position families | Family-disjoint held-out sets | Gains disappear under shift |
| H003-09 | Adaptive segmentation improves MTU usefulness | Fixed vs learned plan boundaries | Added complexity without gain |
| H003-10 | Persistent ledger improves future task learning | Sequential task batches, memory ablation | No sustained, attributable improvement |

Pre-register primary metrics, evaluation budgets, stopping rules, and exclusion criteria where feasible. A hypothesis should be marked unsupported if evidence does not meet the predefined threshold.

---

## 20. Evidence ladder

This case adopts the general MET evidence distinction:

- **V0 — Proposed:** a conceptual mechanism or hypothesis;
- **V1 — Conformant representation:** records meet a specified schema or contract;
- **V2 — Task execution:** a method can be applied and produces measured outcomes;
- **V3 — Transfer effectiveness:** improvement on unseen target tasks against appropriate baselines;
- **V4 — Persistent method-learning delta:** retained experience improves subsequent unseen-task performance;
- **V5 — Autonomous method-evolution evidence:** the system improves aspects of its own method-learning process under independent evaluation.

These labels describe proposed evidence requirements; they do not certify any current MET implementation. **CASE-003 currently remains V0.**

---

## 21. Method Learning Loop walkthrough

**Observe/Question:** Identify an unfamiliar position and a strategic uncertainty: should the system seek open-file control, king safety, simplification, or another target?

**Localize/Retrieve:** Match position features to MTUs and attractors, with UTN role alignment and MRG relation checks.

**Bridge/Generate:** Construct legal candidate moves, plan variants, and required changes to applicability conditions; record DTRs.

**Execute/Validate:** Search with opponent replies, consult exact solvers when available, measure outcomes, and classify failures.

**Consolidate:** Persist only appropriately scoped evidence; revise methods, confidence, and negative knowledge without overwriting provenance.

**Relay:** Export the transferable method, conditions, counterexamples, verification protocol, and unresolved residuals.

The loop may generate a better move without generating a new method. It may also generate a useful method record without yet improving future learning. These outcomes must remain distinguishable.

---

## 22. Collective Relay package

A portable chess method Relay Piece should contain:

```text
relay-package/
  manifest.yaml
  method-units/
  attractors/
  relations/
  residuals/
  evidence/
  counterexamples/
  validation-protocol/
  learning-history/
  explicit-leftover.md
```

The manifest should declare source domain, ruleset, engine/model versions, dataset scope, method dependencies, known negative-transfer cases, and license/provenance. The receiver must revalidate under its own engine, evaluation budget, and target-position distribution before treating transferred evidence as applicable.

Cross-domain relay—for example, from chess to scheduling or robot motion—is a **research hypothesis**, not an established consequence of shared terminology such as “strategy” or “attractor.” Transfer must identify which structural roles survive the domain change.

---

## 23. Relationship to other MET and SI research

- **MET-002 / SPEC-001:** MTU representation, execution/state/learning slicing, adaptive segmentation.
- **MET-003 / SPEC-002:** typed MTR/DTR, negative knowledge, scoped closure, reactivation.
- **MET-004 / SPEC-003:** UTN alignment, MRG, Calling Graph, Differential Trees, structural retrieval.
- **MET-005:** LLM as candidate generator and implicit method prior, not as an independent truth oracle.
- **MET-006:** compositional, exploratory, and autonomous method-learning levels.
- **MET-007 / SPEC-004:** Method Attractors, DMT, directional scoring, non-monotonic search.
- **MET-008 / SPEC-005:** persistent learning loop and Relay.
- **SPEC-006:** conformance profiles, baselines, leakage controls, and evidence levels.
- **Chess-SSIL and SSICR:** earlier strategic-structural intelligence and competitive strategy-relay research programs; the present case proposes a MET-specific experiment, not a claim of completed integration.
- **CDE / OCSRE / AQSI:** possible candidate evolution, object-centric reasoning, and autonomous question-generation interfaces for later phases.

---

## 24. Related work and positioning

This case is adjacent to substantial existing literature:

1. **Minimax and alpha-beta search:** foundational adversarial decision procedures; DMT must demonstrate value beyond strong search and move ordering.
2. **Pattern-based and heuristic chess evaluation:** longstanding use of pawn structure, king safety, piece activity, and strategic features.
3. **Neural policy/value guidance and self-play:** learned representations can already encode useful strategic priors; explicit MTUs are not presumed superior.
4. **Case-based reasoning and plan reuse:** retrieving and adapting prior solutions is a well-established idea.
5. **Hierarchical reinforcement learning and options:** temporally extended skills provide a relevant analogue for MTUs.
6. **Experience replay, curriculum learning, and meta-learning:** persistence and transfer are established research areas with which MET must be compared.

Suggested starting references (bibliographic details should be verified during release preparation):

- Shannon, C. E. (1950). *Programming a Computer for Playing Chess*. Philosophical Magazine.
- Knuth, D. E., and Moore, R. W. (1975). *An Analysis of Alpha-Beta Pruning*. Artificial Intelligence.
- Sutton, R. S., Precup, D., and Singh, S. (1999). *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*. Artificial Intelligence.
- Silver, D., et al. (2017). *Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm*. arXiv:1712.01815.
- Schrittwieser, J., et al. (2020). *Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model*. Nature.

**Novelty claim boundary:** the proposed contribution is the integrated, auditable MTU–DTR–Attractor–Learning-Ledger research contract and its validation program. Whether that integration yields a new, practically valuable method-learning capability remains open.

---

## 25. Risks, limitations, and explicit leftovers

### 25.1 Principal risks

- **Pattern illusion:** a visually similar position supports the wrong plan.
- **Horizon mismatch:** a short search misses long-term positional compensation.
- **Opponent dependence:** a plan only works against weak or cooperative replies.
- **Attractor overfitting:** the system learns convenient but non-generalizable targets.
- **Representation cost:** explicit method governance adds more overhead than value.
- **Strong-baseline gap:** modern engines already encode equivalent information more efficiently.
- **Unmeasured contamination:** apparent transfer is memorization of related positions.
- **Over-segmentation:** too many MTUs create brittle interfaces and switching costs.

### 25.2 Explicit leftovers

1. A machine-checkable attractor schema and confidence calibration protocol.
2. Formal semantics for strategy-level applicability and exclusions.
3. A standardized position-family split robust to transpositions.
4. A defensible mapping between qualitative residuals and numeric search guidance.
5. Reliable criteria for when to abandon an attractor rather than revise its path.
6. CDE delta identity and loop rules suitable for adversarial game trees.
7. Longitudinal experiments isolating memory effects from additional compute.
8. Cross-domain tests that do not rely on hand-selected analogies.
9. An implementation-independent benchmark and public replication package.
10. Empirical evidence for any V3–V5 learning claim.

These are deliberately unresolved; they are Relay opportunities, not hidden completed features.

---

## 26. Recommended first implementation

A minimal experimental prototype can be built without a new foundation model:

1. Use a rules-correct small game with exact minimax values.
2. Define 5–10 simple, scoped attractor features.
3. Extract MTU records from a training partition only.
4. Store candidate MTUs, typed DTRs, and negative examples in a small registry.
5. Implement attractor-guided move ordering on top of an unchanged search engine.
6. Compare with the same engine using conventional handcrafted ordering and ordinary retrieval.
7. Test unseen states under equal search-node and wall-clock budgets.
8. Persist corrections from training episodes and evaluate subsequent held-out episodes.
9. Publish all failures, compute costs, ablations, and dataset-split rules.
10. Expand to chess endgames only after a reproducible positive or informative negative result.

The first milestone is **verified incremental transfer under matched resources**, not autonomous chess mastery.

---

## 27. Conclusion

The central insight motivating this case is that a successful precedent can be more than a solution to copy: it can supply **conditional directional evidence** for exploring an unfamiliar state space. In chess, this means learning which strategic structures are worth approaching, when they are applicable, how adversarial responses alter their value, and when a seemingly promising direction should be abandoned.

MET proposes to make those judgments explicit and reusable through Method Transfer Units, Method Attractors, typed Directional Transfer Residuals, Structural Method Localization, multi-step candidate evolution, independent validation, and a persistent Learning Ledger. The resulting architecture may help study not only *how to execute a known plan*, but *how to choose a direction when the path is unknown*.

The decisive research test is not whether an agent can describe a good chess plan. It is whether validated directional experience measurably improves decisions and subsequent learning on unseen positions, against strong and fairly matched baselines. Until such results exist, this case remains a structured, falsifiable research proposal.

---

## Relay summary

**Problem:** Most encountered chess positions are novel, while successful strategic precedents are abundant but context-dependent.

**Hypothesis:** Scoped, evidence-bearing success structures can guide unknown-position search through explicit directional method transfer.

**Mechanism:** MTU + Method Attractor + DTR + SML + adversarial search + Learning Ledger.

**Key safeguard:** Similarity is not applicability; proximity is not reachability; a successful move is not proof of persistent method learning.

**First experiment:** Exact-solver miniature game, fixed-budget move-ordering and transfer tests, strong baselines, and memory ablations.

**Relay invitation:** Implement, falsify, refine, or replace the proposed structures while preserving provenance, negative evidence, and explicit leftovers.

