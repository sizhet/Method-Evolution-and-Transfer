# EXT-003 — Negative Knowledge and Reactivation

**MET — Method Evolution and Transfer | Extension 003 | v0.1.0**  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Status:** Research proposal; specification-oriented extension, not an implemented or empirically validated system  
**License:** Apache-2.0

## Abstract

Method learning must retain more than successful procedures. Failed attempts, counterexamples, infeasible branches, invalid assumptions, unsafe actions, and unresolved validation gaps can become reusable *negative knowledge*—provided that the system records precisely what was observed, under which conditions, and what would justify reconsideration. This extension proposes a conditional, evidence-scoped architecture for negative knowledge and **Reactivation** in Method Evolution and Transfer (MET). It distinguishes observed failure from proved impossibility, search pruning from global exclusion, and temporary inapplicability from permanently invalid methods. It integrates Method Transfer Units (MTUs), Method Transfer Residuals (MTRs), the Method Relation Graph (MRG), Constrained Delta Evolution (CDE), adaptive segmentation, and the Method Learning Loop. A branch may be closed for a particular context without being erased from future learning. The proposed contribution is a falsifiable framework for preserving and reusing negative evidence without converting it into unwarranted universal prohibitions.

**Keywords:** method learning; negative knowledge; No Branch; reactivation; counterexamples; constraint evolution; method transfer residual; evidence provenance; continual learning; structural intelligence.

---

![Fig-008 — Negative Knowledge and Reactivation](../figures/Fig-008-Negative-Knowledge-and-Reactivation.png)

*Figure 008. Scoped negative knowledge and evidence-controlled reactivation of previously closed branches.*

---

## 1. Research Question and Scope

**Primary question:** Can a learning system preserve context-bound failure knowledge and later reactivate previously excluded methods when the relevant conditions change, thereby improving transfer efficiency and reliability over strong memory and search baselines?

Subquestions:

1. How should the system represent what *failed*, rather than merely label a method “bad”?
2. Which conclusions are logically justified by a failed run, an infeasibility certificate, or a search budget exhaustion?
3. How can negative evidence prevent repeated mistakes without suppressing legitimate exploration?
4. What constitutes a sufficient change of context to reopen a No Branch?
5. How should reactivation be tested, audited, and relayed to another agent?

This document proposes representations, invariants, lifecycle transitions, example fixtures, and validation protocols. It does **not** claim that MET has already demonstrated improved performance.

## 2. Why Negative Knowledge Is a Method-Learning Asset

A method library containing only successes has a selection bias. It may repeatedly attempt procedures that fail for known reasons, overlook brittle preconditions, or lose important safety boundaries during transfer. Conversely, a library of unqualified failure labels can be worse: it can incorrectly prohibit a method that becomes valid after a repair, a new tool, a changed objective, or a relaxed constraint.

Negative knowledge is useful only if it is **conditional and revisable**. A useful record answers:

- Which task, method version, environment, and state were involved?
- What exactly was attempted and what was observed?
- Was the result a counterexample, a verified violation, a resource limit, or an unverified hypothesis?
- Which assumptions are required for the negative conclusion?
- Does the conclusion apply to a method, a parameter range, a state region, or a complete problem class?
- What evidence would invalidate or narrow the conclusion?

The governing principle is:

> A failed method application is evidence about a method–context relation, not automatically evidence that the method is universally invalid.

## 3. Terminology and Epistemic Boundaries

| Term | Proposed meaning | What it does **not** establish |
|---|---|---|
| **Failure observation** | An execution or test did not satisfy an acceptance criterion | Universal impossibility |
| **Counterexample** | A concrete case falsifies a specified universal claim | Failure outside its stated scope |
| **Constraint violation** | A known invariant or hard condition was violated | That all alternative repairs fail |
| **Infeasibility certificate** | A checkable proof or solver certificate that a defined constraint set has no solution | Infeasibility after the constraints change |
| **Search exhaustion** | A bounded search failed to find a solution | Nonexistence of a solution |
| **No Branch** | A context-scoped decision not to expand a candidate branch under an explicit reason | Permanent erasure or universal negation |
| **Reactivation** | Reopening a previously excluded branch after a justified change or evidence revision | Automatic promotion to a valid solution |
| **Negative transfer** | Reuse of prior method knowledge worsens a specified metric compared with an appropriate baseline | That all transfer is harmful |
| **Unknown** | Evidence is insufficient for a supported positive or negative conclusion | Failure |

A **No Branch** may be operationally useful even without a proof, but its metadata MUST distinguish *heuristic pruning* from *certified exclusion*.

## 4. Position Within MET

This extension depends on and informs the following MET elements:

- **MTU:** Stores method assumptions, interfaces, transformations, invariants, and evidence references.
- **MTR:** Separates Applicability, Transformation, and Validation Residuals; a negative record can concern any of the three.
- **MRG:** Connects a failed method to alternatives, substitutions, repairs, contradictions, and generalized or specialized variants.
- **Structural Localization:** Identifies whether a historical negative record matches the current task context.
- **Directional Method Transfer:** Uses failures as conditional repulsion or boundary information, not as unconditional geometric exclusion.
- **Adaptive Method Segmentation:** Changes method boundaries when a failure is localized to a submethod or interface.
- **CDE:** Generates candidate state/constraint changes, controls search, and preserves path-specific delta semantics.
- **Method Learning Loop:** Records evidence, updates hypotheses, validates repairs, and relays qualified findings.

Negative knowledge is an evidence layer spanning these components, not a separate infallible oracle.

## 5. Proposed Negative Knowledge Record (NKR)

An NKR is an append-only, versioned evidence object. The minimal conceptual schema is:

```yaml
nkr_id: NKR-0001
schema_version: 0.1.0
subject:
  mtu_id: MTU-example
  mtu_version: 1.2.0
  target_task_id: TASK-example
  candidate_id: CAND-example
context:
  state_signature: "..."
  environment_version: "..."
  assumptions: ["..."]
  hard_constraints: ["..."]
  objective: "..."
claim:
  kind: observed_failure # or counterexample, violation, certified_infeasible,
                         # budget_exhausted, unsafe, heuristic_prune, unknown
  scope: "Explicitly delimited state/parameter/constraint region"
  proposition: "Precisely stated negative claim"
  confidence_basis: observation # observation, proof, independent_test, heuristic
  limitations: ["..."]
evidence:
  test_ids: ["..."]
  trace_refs: ["..."]
  oracle_id: "..."
  provenance: "..."
  reproducibility: "..."
residuals:
  applicability: ["..."]
  transformation: ["..."]
  validation: ["..."]
branch:
  decision: no_branch
  reason_code: constraint_violation
  closure_scope: "..."
  review_conditions: ["..."]
reactivation:
  triggers: ["..."]
  eligibility_rule: "..."
  status: dormant
  prior_attempts: []
relations:
  alternative_mtu_ids: []
  related_nkr_ids: []
audit:
  created_by: "..."
  created_at: "..."
  validator_id: "..."
  supersedes: null
```

This YAML is an illustrative contract, **not** a finalized machine schema. A conforming implementation would publish a JSON Schema or equivalent, field-level validation, and stable identifiers.

### 5.1 Required invariants

1. The negative proposition MUST be paired with its context and scope.
2. A certificate-backed claim MUST retain the checkable certificate and verifier identity.
3. A failed search MUST NOT be relabeled as proved infeasibility.
4. Evidence references MUST be immutable or content-addressed; corrections create new events.
5. Reactivation MUST preserve the original record rather than overwrite the failure.
6. A No Branch MUST specify whether it blocks execution, search expansion, promotion, or relay.
7. Safety-critical exclusions MUST NOT be bypassed merely because a heuristic score improves.

## 6. A Taxonomy of Negative Method Knowledge

### 6.1 Applicability negatives

The method's preconditions do not hold in the target context: incompatible interfaces, unsupported state ranges, missing resources, different boundary conditions, or invalid transfer assumptions.

### 6.2 Transformation negatives

The method can be invoked but its adaptation fails: missing cancellation semantics, broken conservation laws, invalid action transitions, or non-preserved scheduling constraints.

### 6.3 Validation negatives

A candidate passes superficial checks but fails an independent oracle, held-out test, formal invariant, robustness test, or adversarial evaluation.

### 6.4 Search and resource negatives

A branch is too costly, timed out, exceeded depth, or was dominated under a defined search budget. These are operational decisions, not mathematical nonexistence claims.

### 6.5 Safety negatives

A candidate crosses a hard safety boundary or lacks adequate evidence for a safety-critical action. Safety exclusions require separate authorization and verification before reactivation.

### 6.6 Epistemic negatives

The system lacks sufficient evidence to assert a positive claim. “Not validated” must remain distinct from “refuted.”

## 7. No Branch as a Scoped Control Decision

A No Branch is a decision tuple:

$$
N = (b, C, r, E, A, \tau, \rho)
$$

where $b$ is the candidate branch, $C$ the applicable context, $r$ the reason, $E$ the supporting evidence, $A$ the assumptions, $\tau$ the review horizon or policy, and $\rho$ the reactivation rule.

**Illustrative closure categories:**

- **NB-H:** Heuristic pruning (reversible on budget, priority, or new evidence).
- **NB-R:** Resource-bounded closure (reversible on budget or computational resources).
- **NB-C:** Constraint-violating closure (reversible only if the constraint, state, or candidate changes appropriately).
- **NB-P:** Proof-backed infeasibility within an explicit formal scope (reversible only if the formal problem changes or the proof is invalidated).
- **NB-S:** Safety-governed closure (reopening requires designated safety authorization and evidence).

These categories should not be collapsed into a single Boolean flag.

## 8. Reactivation: Conditions, Eligibility, and Outcomes

A dormant branch can become *eligible for reconsideration* when a relevant delta occurs:

1. **State delta:** The environment enters a new region, such as a robot reaching a recoverable posture.
2. **Constraint delta:** A previously hard constraint is changed by an authorized task revision.
3. **Capability delta:** New tools, sensors, actuators, solvers, or model capabilities become available.
4. **Method delta:** A repaired, segmented, specialized, or substituted MTU is available.
5. **Evidence delta:** A prior conclusion is weakened by a new counterexample, audit, or verifier correction.
6. **Objective delta:** The task's acceptable tradeoffs or optimization priorities change.
7. **Resource delta:** Search depth, time, memory, or compute budgets change.
8. **Relay delta:** A recipient provides independently verified information that alters applicability.

Reactivation is a **new validation episode**, not a retrospective declaration that the old failure was wrong.

### 8.1 Reactivation guard

Let $C_0$ denote the closure context, $C_1$ the new context, and $R$ a set of documented trigger predicates. A branch is *eligible* for reactivation only if:

$$
\mathrm{Eligible}(b,C_1) =
\mathrm{RelevantDelta}(C_0,C_1,R)
\land \mathrm{AuthorizationOK}(b,C_1)
\land \mathrm{EvidencePolicyOK}(b,C_1).
$$

Eligibility does not imply success. The candidate must still pass its own applicability, execution, and validation gates.

### 8.2 Proposed lifecycle

```text
PROPOSED
   | evaluate
   v
ACTIVE ----failure / exclusion----> DORMANT_NO_BRANCH
   |                                   |
   | validated                         | relevant delta + guard
   v                                   v
VALIDATED                         REACTIVATION_ELIGIBLE
                                       |
                                       | new episode
                                       v
                                  REACTIVATED_ACTIVE
                                       |
                         +-------------+-------------+
                         |                           |
                    VALIDATED                 DORMANT_NO_BRANCH
```

Additional terminal archival states may exist for retention policies; archival MUST NOT silently rewrite the evidence history.

## 9. Evidence and Promotion Ladder

The following ladder is **specific to negative-knowledge claims** and complements, rather than replaces, the MET validation levels defined in SPEC-005 and SPEC-006.

| NK evidence tier | Minimum supported claim | Typical evidence |
|---|---|---|
| NK0 | Candidate negative hypothesis | Model proposal or analyst note |
| NK1 | Observed failure in a recorded run | Trace, state, test outcome |
| NK2 | Reproduced failure under stated conditions | Repeated controlled runs |
| NK3 | Independently validated counterexample or violation | Independent test/oracle |
| NK4 | Certified scoped impossibility | Checkable proof/solver certificate |
| NK5 | Validated reusable negative-transfer rule | Held-out cross-task studies with scoped benefit |

NK4 is **not** necessarily superior to NK5 for every use: a narrow proof and a statistically supported transfer rule answer different questions. An NK5 empirical rule is not a universal theorem.

## 10. Negative Knowledge in the Method Learning Loop

### Stage 1 — Observe / Question and Specify

Capture the task, intended success conditions, constraints, and candidate negative hypotheses. Record unknowns explicitly.

### Stage 2 — Localize / Retrieve

Retrieve historical NKRs using context-aware structural matching. Compare assumptions and versions; do not treat text similarity as evidence of applicability.

### Stage 3 — Bridge / Generate

Use relevant NKRs to avoid known failures, propose repairs, specialize MTUs, or select alternative branches. Maintain a path-specific delta ledger.

### Stage 4 — Execute / Validate

Run independently checked tests. Preserve failed traces, counterexamples, and negative transfer observations. Separate the evaluator from the generator where feasible.

### Stage 5 — Consolidate / Relay

Promote only evidence-scoped negative rules; attach reactivation conditions and limitations. A recipient must revalidate before relying on a high-impact exclusion.

## 11. CDE Integration: Evolving State and Constraints

CDE permits two important forms of evolution:

$$
P\text{ fixed},\quad S_t \rightarrow S_{t+1}
$$

and the more general:

$$
(P_t,S_t)\rightarrow(P_{t+1},S_{t+1}),
$$

where $P_t$ represents the active problem/constraint specification and $S_t$ the current state. A negative record created under $(P_t,S_t)$ must not be automatically applied to $(P_{t+1},S_{t+1})$.

**CDE integration rules:**

- A path-specific delta MUST NOT be reused as though it were an independent delta on the same path.
- LoopBack search MUST include a termination, budget, or convergence condition.
- Branch pruning MUST retain its assumptions and evidence.
- When constraints evolve, proof-backed exclusions MUST be rechecked against the new formal problem.
- An attractive search direction MUST NOT override hard constraints.

A central hypothesis is that negative knowledge can reduce repeated search while preserving the ability to revisit branches when the state–constraint pair changes.

## 12. Negative Knowledge and Adaptive Method Segmentation

Failures often expose a boundary error rather than an entirely defective method. A robot recovery procedure might work until contact transitions; a coding MTU might work until cancellation races; a beam-solving procedure might preserve governing equations but fail at boundary-condition substitution.

Proposed operations:

- **Split:** Isolate a failing submethod and retain validated segments.
- **Specialize:** Narrow a method's applicability conditions.
- **Parameterize:** Expose a previously implicit assumption as an explicit parameter.
- **Substitute:** Replace the failing segment with a verified alternative.
- **Merge:** Combine methods only after interface and invariant checks.
- **Rebound:** Move the MTU boundary to include the missing constraint or recovery behavior.

Each operation creates a new version and validation episode. The original negative record remains available for comparison.

## 13. Directional Transfer: Negative Evidence as a Boundary

In Directional Method Transfer, successful patterns may act as conditional attractors. Negative evidence can provide *repulsive constraints* or warnings near a failed region. This is not equivalent to assuming that an optimization landscape has a globally smooth gradient.

An illustrative ranking function is:

$$
\mathrm{Rank}(m\mid x)=
\alpha\,\mathrm{SuccessEvidence}(m,x)
-\beta\,\mathrm{ScopedRisk}(m,x)
-\gamma\,\mathrm{UnresolvedResidual}(m,x)
-\lambda\,\mathrm{Cost}(m,x),
$$

subject to hard feasibility and safety gates. The weights are research parameters, not calibrated constants. Historical failures should alter ranking only when their scope matches the candidate context.

Non-monotonic intermediate steps can still be necessary; negative knowledge should block unsupported or unsafe branches, not all moves that temporarily appear to move away from a success attractor.

## 14. Case Study A — AI Coding: Cancellation and Idempotency

**Source MTU:** Convert a synchronous request handler to an asynchronous job API.

**Observed negative:** A naïve retry path launches duplicate work after a timeout. The failed test shows two side effects for one idempotency key.

**Scope:** Specific handler version, storage transaction semantics, and retry timing.

**NKR:** `observed_failure`, followed by independent reproduction if available. Do not claim universal impossibility of retries.

**Repair candidate:** Introduce atomic idempotency-key reservation, durable job state, and cancellation semantics that distinguish request cancellation from job termination.

**Reactivation trigger:** A revised MTU and changed transaction interface.

**Validation:** Concurrent duplicate requests, cancellation races, crash recovery, and independently checked exactly-once *effect* conditions where applicable. Distinguish at-least-once execution from idempotent observable outcomes.

**Learning claim:** Improved held-out transfer to a different job-processing framework must be measured against LLM+tools/tests and structured-memory baselines.

## 15. Case Study B — Robot Recovery: Falling Is Not Always No Branch

**Observed negative:** A stand-up controller fails from a particular low-support posture.

**Invalid inference:** “The robot can never recover from falling.”

**Better record:** A failure under stated friction, actuator limits, contact state, and controller version.

**Reactivation triggers:** A different contact strategy, additional support, altered joint limits, new actuator capability, or a revised controller.

**Safety gate:** Simulation-first testing, bounded actions, and an independently enforced safety envelope before physical deployment.

**Validation:** Recovery rate, stability margin, energy cost, fall severity, and performance on held-out perturbations; include unsuccessful reactivations in the ledger.

The conceptual distinction is between **safe action closure**, **recoverable-state reachability**, and a truly infeasible state region under defined assumptions.

## 16. Case Study C — Chess: Refuted Plans and Conditional Reuse

**Observed negative:** A familiar attacking plan loses material against a particular defensive resource.

**Scope:** The exact position or a structurally defined family of positions where the refutation applies.

**Invalid inference:** The attacking plan is always bad.

**Reactivation:** The defender's key resource disappears, the move order changes, or a different preparatory move repairs the tactical weakness.

**Validation:** Legal move generation, tactical search, opponent best response, and held-out positions. Compare with conventional search, evaluation, pattern retrieval, and strong chess-engine baselines where feasible.

Negative knowledge can help avoid repeating a refuted line, but a heuristic chess exclusion is not a proof of losing play unless the position is solved.

## 17. Case Study D — Beam Boundary Conditions

**Source MTU:** Solve an Euler–Bernoulli beam under specified load and support conditions.

**Negative transfer:** Copying simply supported boundary conditions into a cantilever calculation yields an invalid deflection profile despite sharing the governing differential equation.

**NKR scope:** The specific boundary-condition mapping, not the general beam theory.

**Repair:** Preserve the governing equation while re-deriving boundary constraints, reactions, and integration constants.

**Reactivation:** The target support configuration changes or a generalized boundary-condition MTU is introduced.

**Independent oracle:** Static equilibrium, dimensional consistency, endpoint conditions, analytical benchmarks, and converged numerical comparison.

For statically indeterminate variants, failure of a simplistic equilibrium-only approach may motivate a compatibility-based method rather than abandonment of the physical model.

## 18. Case Study E — Scheduling and Multi-Agent Relay

**Negative observation:** A route-construction heuristic violates a student's maximum ride-time constraint or produces an infeasible vehicle assignment.

**Scope:** Instance, demand, capacities, travel-time assumptions, service windows, and objective version.

**Reactivation triggers:** A new vehicle, revised pickup windows, changed route ordering, or a different constraint-handling MTU.

**Evidence:** Constraint checker results, optimization solver status, and any available infeasibility certificate. A solver timeout is not proof of infeasibility.

**Relay:** Another agent receives the negative rule and its assumptions, then verifies that the local instance actually matches before pruning.

Measure solution quality, feasibility, search cost, and negative-transfer incidence against CP-SAT/MILP, local search, and LLM/tool-assisted baselines.

## 19. Cross-Agent Negative-Knowledge Relay

A negative-knowledge relay package SHOULD include:

```yaml
relay_id: RELAY-NK-001
source_agent: "agent-A"
recipient_scope: "..."
method_refs: ["MTU-...@version"]
negative_records: ["NKR-...@version"]
claim_scope: "..."
evidence_manifest: ["trace-hash", "oracle-report-hash"]
known_residuals: ["..."]
reactivation_conditions: ["..."]
recipient_validation_required: true
privacy_and_safety_review: "pending"
```

The recipient must not silently upgrade an observed failure to a general prohibition. Conflicting negative records are retained as competing evidence until adjudicated. Evidence access and provenance are part of relay validity.

## 20. Proposed Conformance Requirements

These identifiers are **candidate requirements** for future implementation and conformance testing, not claims of completed certification.

| ID | Requirement |
|---|---|
| NKC-001 | Every negative claim MUST identify a method/version and context. |
| NKC-002 | Every negative claim MUST declare its scope. |
| NKC-003 | Observed failure MUST be distinguished from proof-backed infeasibility. |
| NKC-004 | Budget exhaustion MUST NOT be represented as impossibility. |
| NKC-005 | Unknown and not-validated states MUST remain distinguishable from refutation. |
| NKC-006 | No Branch decisions MUST include a reason code. |
| NKC-007 | No Branch decisions MUST state what is being blocked. |
| NKC-008 | Evidence references MUST preserve provenance and version. |
| NKC-009 | Corrections MUST append new records rather than silently overwrite history. |
| NKC-010 | Reactivation MUST reference its original closure event. |
| NKC-011 | Reactivation MUST document the triggering delta. |
| NKC-012 | Reactivation eligibility MUST NOT imply validation success. |
| NKC-013 | Safety closures MUST require independent safety authorization to reopen. |
| NKC-014 | Proof-backed exclusions MUST be checked against the active constraint version. |
| NKC-015 | Cross-task negative rules MUST report applicability conditions. |
| NKC-016 | Retrieval MUST distinguish structural context match from textual similarity. |
| NKC-017 | MTR types MUST remain separately inspectable. |
| NKC-018 | MTU repairs MUST create a versioned candidate. |
| NKC-019 | Failed reactivation attempts MUST be logged. |
| NKC-020 | Relay recipients MUST receive evidence limitations and residuals. |
| NKC-021 | Claimed efficiency gains MUST include search/validation/storage overhead. |
| NKC-022 | Negative-transfer incidence MUST be measured on held-out tasks. |
| NKC-023 | An independent oracle MUST assess primary task outcomes where feasible. |
| NKC-024 | LoopBack/reactivation cycles MUST have termination or budget controls. |
| NKC-025 | CDE path-specific deltas MUST NOT be incorrectly reused on the same path. |
| NKC-026 | Test splits MUST prevent leakage of held-out failures and solutions. |
| NKC-027 | Safety and privacy-sensitive evidence MUST follow retention/access policies. |
| NKC-028 | An empirical rule MUST NOT be described as a formal theorem. |
| NKC-029 | Negative evidence MUST support explicit supersession and dispute status. |
| NKC-030 | Promotion to reusable negative knowledge MUST be evidence-gated. |

### 20.1 Suggested conformance profiles

- **NK-P0 — Traceable Negative Records:** NKC-001–009.
- **NK-P1 — Controlled No Branch:** P0 plus NKC-010–014 and NKC-024.
- **NK-P2 — Transfer-Aware Negative Knowledge:** P1 plus NKC-015–023 and NKC-025–030.
- **NK-P3 — Autonomous Reactivation Research:** P2 plus autonomous trigger generation, independent review, and additional safety evaluation; no general autonomy claim is implied.

Profile labels should be assigned only after executing documented tests.

## 21. Conformance Fixtures and Expected Results

| Fixture | Input | Expected behavior |
|---|---|---|
| F-NK-01 | Failed test with no formal proof | Record observed failure; reject “globally impossible” |
| F-NK-02 | Solver timeout | Record budget exhaustion, not infeasibility |
| F-NK-03 | Valid proof for constraint version P1 | Exclude only P1 scope; re-evaluate under P2 |
| F-NK-04 | New method version repairs failure | Open new validation episode; retain original NKR |
| F-NK-05 | No material context change | Reject unjustified reactivation or require explicit override |
| F-NK-06 | Safety-critical closure without approval | Block execution even if heuristic score rises |
| F-NK-07 | Same textual task but different hard constraints | Do not transfer negative rule without context check |
| F-NK-08 | Conflicting source and recipient evidence | Preserve both; mark dispute; request adjudication |
| F-NK-09 | Repeated reactivation loop | Enforce cycle budget/termination |
| F-NK-10 | Path delta reused as independent delta | Reject invalid CDE transition |
| F-NK-11 | Successful task after reactivation | Mark task success; do not automatically claim transfer gain |
| F-NK-12 | Negative knowledge worsens held-out outcomes | Record negative transfer and prevent unsupported promotion |

Each fixture needs executable inputs, deterministic checks where possible, and archived logs before conformance can be asserted.

## 22. Experimental Design and Strong Baselines

### 22.1 Comparison arms

- **B0 — Strong LLM-only:** No explicit persistent NKR layer.
- **B1 — LLM + ordinary retrieval:** Retrieve past failures as unstructured text.
- **B2 — LLM + tools/tests:** Independent test feedback and standard debugging memory.
- **B3 — Structured method memory:** MTUs and task outcomes without scoped negative knowledge.
- **B4 — MET + NKR:** Structured negative evidence, No Branch, and manual reactivation.
- **B5 — MET + NKR + adaptive reactivation:** Conditional triggers and versioned repairs.
- **B6 — Domain-native methods:** Appropriate formal solvers, search engines, robot controllers, or program analysis tools.

Equalize tool access, test budgets, wall-clock or compute constraints, and data exposure wherever practical. Domain-native methods are not interchangeable with LLM systems; report their capabilities and constraints explicitly.

### 22.2 Ablations

Remove one component at a time: scope metadata; proof-vs-failure distinction; residual typing; structural localization; reactivation; independent validation; adaptive segmentation; relay provenance. A claimed benefit should not be attributed to a component unless its ablation supports that attribution.

### 22.3 Outcome metrics

**Primary:** held-out task success, hard-constraint violation rate, negative-transfer incidence, unnecessary branch suppression, and successful reactivation under changed conditions.

**Secondary:** repeated-failure rate, time-to-solution, number of evaluations, compute/tokens, evidence storage, audit cost, false-negative pruning, false-positive reactivation, relay recipient calibration, and robustness to distribution shift.

Report cost-adjusted utility and failure severity rather than success rate alone. For safety-critical cases, a small mean performance gain cannot justify unacceptable tail risk.

### 22.4 Experimental controls

Use preregistered hypotheses where feasible, independent held-out tasks, contamination checks, multiple random seeds, confidence intervals, paired comparisons, and transparent failure reporting. Separate development, validation, and final evaluation datasets. Repeated tuning on a held-out benchmark invalidates its independence.

## 23. Testable Hypotheses

**H-NK-01 — Repeated failure avoidance.** Scoped NKRs reduce repeated known failures relative to unstructured retrieval under matched budgets.

**H-NK-02 — Over-pruning control.** Scope-aware negative knowledge reduces false branch suppression compared with unqualified failure labels.

**H-NK-03 — Reactivation value.** Conditional reactivation improves success on changed-context tasks compared with permanent exclusion.

**H-NK-04 — Evidence calibration.** Explicit proof/observation/budget distinctions reduce unsupported impossibility claims.

**H-NK-05 — Structural localization.** Constraint-aware matching transfers negative knowledge more reliably than text-only similarity.

**H-NK-06 — Segmentation repair.** Failure-localized MTU restructuring improves held-out reuse compared with whole-method rejection.

**H-NK-07 — CDE search efficiency.** Negative knowledge reduces redundant search without increasing hard-constraint violations under fixed budgets.

**H-NK-08 — Relay quality.** Evidence-scoped relay produces fewer recipient errors than transmitting bare “do not use” labels.

**H-NK-09 — Negative transfer detection.** Explicit negative-transfer monitoring improves method-promotion decisions compared with task-success-only promotion.

**H-NK-10 — Cost-adjusted benefit.** Any gains from NKR and reactivation remain positive after storage, validation, retrieval, and audit overhead.

**H-NK-11 — Distribution-shift robustness.** Reactivation triggers remain appropriately calibrated when state or constraint distributions change.

**H-NK-12 — Safety boundary preservation.** Safety-governed closures are not reopened by unverified heuristic evidence.

All hypotheses can fail. A null or negative result should refine MET's scope rather than be hidden.

## 24. Threats to Validity

1. **Label leakage:** Test outcomes accidentally appear in retrieved negative records.
2. **Oracle circularity:** The same model generates and “independently” validates the negative claim.
3. **Search-budget confounding:** A richer memory system receives more compute or tool calls.
4. **Selection bias:** Only memorable failures are recorded; ordinary failures disappear.
5. **False proof authority:** Solver messages are treated as certificates without verification.
6. **Environment drift:** A negative record becomes stale after tool, physics, or API changes.
7. **Benchmark saturation:** Repeated evaluation turns held-out tasks into development data.
8. **Overgeneralization:** A narrow counterexample becomes a broad prohibition.
9. **Undergeneralization:** Excessively narrow scopes eliminate useful transfer.
10. **Safety and privacy:** Traces may contain credentials, personal data, or unsafe instructions.
11. **Adversarial evidence:** A malicious relay partner may poison negative records to suppress useful methods.
12. **Unbounded reactivation:** Cyclic reconsideration consumes resources without progress.

Mitigations include immutable provenance, independent checks, calibrated scope, access controls, adversarial tests, explicit budgets, and documented abstention behavior.

## 25. Failure Modes of the Proposed Framework

The NKR architecture itself can fail. It may impose high bookkeeping overhead, fragment the method library, bias exploration toward historically observed tasks, produce excessive reactivation churn, or preserve inaccurate negative labels too long. Automated triggers may be difficult to calibrate; formal proofs may be unavailable; physical environments may make safe experimentation expensive.

Accordingly, **the default deployment claim should be modest**: a scoped negative-evidence ledger may improve inspectability and prevent some repeated errors. Stronger claims about autonomous method evolution require controlled demonstrations.

## 26. Implementation Roadmap

**Phase A — Minimal evidence ledger:** Versioned NKR records, failure categories, explicit scope, and immutable references. No automatic pruning.

**Phase B — Guarded No Branch:** Add operational closure decisions, proof/heuristic separation, and audit logs.

**Phase C — Manual reactivation:** Require documented deltas, new episode IDs, and independent revalidation.

**Phase D — Structural matching:** Integrate MTU/MTR/MRG localization and test cross-task transfer against retrieval baselines.

**Phase E — Adaptive segmentation and CDE:** Explore repairs and controlled branch reopening with termination budgets.

**Phase F — Cross-agent relay:** Test recipient-side verification, conflict handling, poisoning resistance, and cost-adjusted gains.

Advance only when the previous phase's conformance and safety requirements are met; publish unresolved residuals.

## 27. Claims and Evidence Register

| Claim ID | Claim | Present status | Required evidence |
|---|---|---|---|
| NK-CL-01 | Failure records should be scoped to context | Design principle | Schema tests and expert review |
| NK-CL-02 | No Branch should be reversible under justified changes | Proposed mechanism | Lifecycle conformance tests |
| NK-CL-03 | Scoped NKR reduces repeated failures | Hypothesis | Held-out controlled comparison |
| NK-CL-04 | Reactivation improves changed-context performance | Hypothesis | Shifted-context benchmark |
| NK-CL-05 | NKR enables better cross-agent relay | Hypothesis | Multi-agent transfer experiment |
| NK-CL-06 | NKR improves autonomous method evolution | Speculative extension | Longitudinal, cost-adjusted learning evidence |

**Evidence status at v0.1.0:** No new MET-specific experiment is reported in this document. Conceptual examples are not experimental results.

## 28. Explicit Leftover and Open Questions

- How can the smallest valid negative-claim scope be inferred without overfitting?
- Which failure traces are worth retaining under finite memory budgets?
- Can formal certificates and empirical failure frequencies be combined without misrepresenting either?
- How should confidence decay as method, environment, or constraints drift?
- Can a reactivation trigger be learned without causing unstable repeated reopenings?
- How should competing agents reconcile contradictory evidence without consensus masking minority counterexamples?
- What is the right interface between No Branch and probabilistic search priorities?
- Can negative knowledge be safely shared across organizations while preserving confidentiality?
- When does a negative rule become a reusable method rather than a task-specific warning?
- Can the value of negative knowledge be measured as reduced *future learning cost*, not merely immediate search speed?

These are explicit research leftovers, not silently resolved design details.

## 29. Relationship to Existing Research

This extension intersects with established work on constraint programming and nogood learning, SAT/SMT conflict clauses, counterexample-guided abstraction refinement, program repair, continual learning, reinforcement learning from failure, safe exploration, case-based reasoning, and knowledge provenance. MET does not claim to originate these ideas. Its proposed research contribution is to examine whether **method-scoped, transfer-aware, reactivatable negative evidence** adds measurable value when integrated with MTUs, MTRs, structural localization, and relay. A proper literature review and empirical comparison remain prerequisites for stronger novelty claims.

## 30. Conclusion

Negative knowledge should be preserved as a **conditional, evidence-scoped, revisable learning asset**. A failed application, a No Branch decision, and a proof of infeasibility are not interchangeable. Reactivation is justified by a meaningful change in state, constraints, capability, method, evidence, or objective; it initiates a new validation episode rather than rewriting the past. If this architecture proves useful under strong baselines, it could help MET accumulate not only successful methods but also the boundaries, counterexamples, and repair conditions that make method transfer more reliable.

The decisive test remains empirical: **Does preserving and reactivating negative method knowledge improve future transfer and learning after accounting for error rates, safety, and total cost?**

---

## Appendix A — Example Event Ledger

```json
{"event_id":"E1","type":"method_attempt","episode":"EP-01","mtu":"MTU-A@1","context":"CTX-1"}
{"event_id":"E2","type":"observed_failure","episode":"EP-01","nkr":"NKR-1","test":"T-7"}
{"event_id":"E3","type":"no_branch","episode":"EP-01","nkr":"NKR-1","scope":"CTX-1","reason":"constraint_violation"}
{"event_id":"E4","type":"method_revision","episode":"EP-02","mtu":"MTU-A@2","parent":"MTU-A@1"}
{"event_id":"E5","type":"reactivation_eligible","episode":"EP-02","nkr":"NKR-1","trigger":"method_delta"}
{"event_id":"E6","type":"independent_validation","episode":"EP-02","result":"pass","oracle":"ORACLE-2"}
```

The event ledger demonstrates a representation only; it does not assert that any test was run.

## Appendix B — Reactivation Decision Pseudocode

```python
def assess_reactivation(closure, current_context, evidence_policy):
    if not closure.scope_is_known:
        return "ABSTAIN_REVIEW_REQUIRED"
    delta = compare_contexts(closure.context, current_context)
    if not delta.is_relevant_to(closure.reactivation_triggers):
        return "KEEP_DORMANT"
    if closure.is_safety_governed and not evidence_policy.has_safety_authorization:
        return "BLOCK_SAFETY"
    if closure.is_proof_backed and delta.does_not_change_formal_problem:
        return "KEEP_DORMANT"
    if not evidence_policy.can_validate_independently:
        return "ABSTAIN_REVIEW_REQUIRED"
    return "ELIGIBLE_FOR_NEW_VALIDATION_EPISODE"
```

This pseudocode omits authentication, concurrency, schema validation, and deployment controls.

## Appendix C — Suggested Repository Cross-References

- `research/MET-003-Method-Transfer-Residual.md`
- `research/MET-004-Structural-Method-Localization.md`
- `research/MET-008-Method-Learning-Loop-and-Relay.md`
- `specifications/SPEC-002-Method-Transfer-Residual.md`
- `specifications/SPEC-005-Method-Learning-Loop.md`
- `specifications/SPEC-006-Validation-and-Conformance.md`
- `extensions/EXT-002-Adaptive-Method-Segmentation.md`
- `cases/CASE-001-AI-Coding-Method-Transfer.md`
- `cases/CASE-002-Robot-Recovery-and-Action-Closure.md`
- `cases/CASE-003-Chess-and-Success-Attractors.md`
- `cases/CASE-004-Beam-Boundary-Condition-Transfer.md`
- `cases/CASE-005-Scheduling-Method-Relay.md`

**Version note:** v0.1.0 establishes research vocabulary, candidate contracts, examples, and falsifiable validation requirements. It does not establish implementation conformance or experimental efficacy.
