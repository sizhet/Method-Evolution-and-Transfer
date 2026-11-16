# CASE-005 — Scheduling Method Relay

**Project:** Method Evolution and Transfer (MET)  
**Version:** v0.1.0 — Research case and proposed experimental protocol  
**Status:** Design specification; no empirical performance claims  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## Abstract

Scheduling is a useful stress test for method learning because apparently similar instances may differ in hard feasibility constraints, operational objectives, information availability, and the agents that must execute a plan. This case proposes a verifiable method-transfer and relay workflow across vehicle routing, school transportation, workforce assignment, and dynamic dispatch. The central research question is whether a structured method record—rather than merely a stored solution—can be localized, adapted, validated, and relayed to a new problem or decision-making agent with measurable benefits under controlled budgets. We specify Method Transfer Units (MTUs), Method Transfer Residuals (MTRs), structural localization, directional adaptation, Constrained Delta Evolution (CDE) search, independent validation, learning ledgers, and relay packages. All scenarios and measurements below are **proposed experiments**, not completed demonstrations.

---

![Fig-008 — Negative Knowledge and Reactivation](../figures/Fig-008-Negative-Knowledge-and-Reactivation.png)

*Figure 008. Scoped negative knowledge and evidence-controlled reactivation of previously closed branches.*

--

![Fig-009 — Collective Method Relay](../figures/Fig-009-Collective-Method-Relay.png)

*Figure 009. Evidence-carrying collective method relay with recipient-side validation and versioned feedback.*

---

## 1. Scope and claims

This case studies **method relay**, not the unqualified claim that one scheduling algorithm generalizes universally. A method is a conditional procedure with preconditions, transformations, invariants, and validation evidence. A schedule is an instance-specific output. Relay is the evidence-preserving transfer of a method to another task or agent, including adaptation and revalidation.

We distinguish four claims:

1. **Execution:** the receiver produces a feasible schedule for a specified instance.
2. **Transfer:** an adapted source method contributes a measurable benefit on target instances compared with appropriate baselines.
3. **Relay:** a different agent can interpret and execute the method package without hidden source-agent state.
4. **Learning:** persistent method records improve performance on later held-out tasks, beyond the immediate transferred instance.

Success at one level does not establish the next. All empirical claims require SPEC-006 evidence and scope limitations.

## 2. Research questions

- RQ1: Which scheduling invariants survive changes in fleet size, capacity, time windows, service requirements, or objectives?
- RQ2: Can MTR decomposition identify adaptation work more reliably than generic similarity retrieval?
- RQ3: Does a method relay package outperform a plain-language tip, a retrieved example, or a stored complete schedule at equal information and compute budgets?
- RQ4: Can directional search use conditional successful patterns without assuming every local change must improve an attractor score?
- RQ5: Does a receiver retain useful negative knowledge and reactivate it when constraints change?
- RQ6: Does learning persist across task families and agents after controlling for solver access and prompt/context size?

## 3. Scheduling problem family

Let a scheduling instance be

$$
I=(J,R,T,L,C,A,D,\Omega,U),
$$

where $J$ denotes jobs or passengers, $R$ resources/vehicles, $T$ time structure, $L$ locations/travel-time model, $C$ capacities, $A$ availability and eligibility, $D$ service deadlines/windows, $\Omega$ scenario and uncertainty information, and $U$ objective and priority policy.

A candidate schedule $x$ must satisfy the **hard constraints** $H_I(x)=\mathrm{true}$. Among feasible schedules, it minimizes or Pareto-optimizes a declared vector

$$
F_I(x)=(N_{vehicles},\; total\_travel,\; max\_ride,\; lateness,\; cost,\; disruption).
$$

These objectives may conflict. A weighted sum is permitted only when weights and units are explicitly declared. Lexicographic priorities or Pareto comparisons are preferable when a safety or service requirement must not be traded away. Uncertainty is evaluated with specified scenarios or robust/chance constraints, never by silently assuming deterministic travel times.

### 3.1 Primary scenario: school transport

A school-bus-style instance includes students, pickup stops, school arrival windows, vehicle capacities, maximum ride-time policies, and route eligibility. The primary illustrative objective is **minimizing vehicles** subject to service and safety constraints, with ride time and total route duration as secondary objectives. This ordering is a **scenario assumption**, not a universal school-transport policy. No real student records are used or required.

### 3.2 Transfer scenarios

| Scenario | Changed structure | Potential reusable method | Primary risk |
|---|---|---|---|
| S0: static morning routes | Known demand and travel times | Cluster → construct routes → repair | Capacity or ride-time violation |
| S1: smaller fleet | Reduced vehicle count | Vehicle-elimination neighborhood | Infeasible compression |
| S2: tighter arrival windows | More restrictive deadlines | Slack-aware insertion and repair | Late arrivals |
| S3: new accessibility needs | Eligibility and dwell-time constraints | Constraint-aware route repair | Unsafe or inequitable assignment |
| S4: dynamic road delay | Time-dependent travel and replanning | Incremental rescheduling | Plan instability |
| S5: workforce shifts | Jobs, skills, rest and availability | Constraint propagation and repair | Invalid analogy to vehicle routing |

S5 is deliberately a **far-transfer** test: shared scheduling structure must not conceal incompatible semantics.

## 4. Source method and baseline procedure

Define a conditional source method **M0: Feasible-First Route Construction and Repair**:

1. Normalize jobs, resources, travel-time assumptions, and hard constraints.
2. Construct an initial assignment using a declared insertion or clustering heuristic.
3. Evaluate every insertion against capacity, service windows, eligibility, and ride-time limits.
4. Apply feasible local moves (relocate, swap, merge, split, re-time) under a strict validation gate.
5. Attempt to remove a vehicle only if all displaced jobs can be reassigned feasibly.
6. Optimize secondary objectives without sacrificing declared higher-priority objectives.
7. Return the schedule, feasibility certificate, cost vector, solver budget, and unresolved residuals.

This is a research **candidate method**, not a novel scheduling algorithm or a guarantee of optimality. Vehicle routing and scheduling are established fields with mature operations-research baselines; MET must demonstrate value beyond those baselines.

## 5. Method Transfer Unit (MTU)

The proposed MTU separates stable procedure from instance-specific parameters.

```yaml
mtu_id: met.scheduling.feasible_first_repair
version: 0.1.0
method_kind: conditional_composite_procedure
source_domain: school_transport_static
objective_policy:
  order: [hard_feasibility, vehicle_count, max_ride_time, total_travel]
preconditions:
  - jobs_and_resource_capacities_are_explicit
  - travel_time_model_is_available
  - eligibility_and_time_windows_are_declared
inputs: [instance, constraints, objective_policy, search_budget]
submethods:
  - normalize_constraints
  - construct_feasible_seed
  - relocate_or_swap
  - vehicle_elimination_attempt
  - independent_feasibility_check
invariants:
  - no_job_unassigned_unless_explicitly_allowed
  - capacity_respected_at_each_leg
  - service_time_windows_respected
  - eligibility_and_safety_constraints_respected
outputs: [schedule, feasibility_report, objective_vector, evidence, residuals]
known_limitations:
  - no_optimality_guarantee
  - requires_revalidation_under_new_travel_times
  - source_heuristics_may_not_transfer_to_shift_scheduling
validation_status: proposed
```

The example is illustrative and must be validated against the canonical SPEC-001 schema before implementation. A receiver must not treat `validation_status: proposed` as a certification.

## 6. Three method slices

**Execution slice:** a bounded sequence of route insertion, reassignment, feasibility check, and repair operations. Its boundary is operational and may be reset after a schedule is committed.

**State–constraint slice:** a subproblem induced by a selected subset of jobs, vehicles, windows, and active constraints. Its boundary is semantic: the slice is valid only if interactions across its boundary are accounted for (e.g., vehicle capacity shared with other stops).

**Learning-history slice:** an evidence-linked record of attempted adaptations, failures, counterexamples, and subsequent revisions. Its boundary is temporal and may span multiple tasks and agents.

These slices must not be conflated. A short execution trace is not automatically a reusable method; a local repair is not automatically globally feasible; a history record is not automatically evidence of learning.

## 7. Method Transfer Residual (MTR)

For source method $M_s$ and target instance family $I_t$, define a typed residual

$$
\mathrm{MTR}(M_s,I_t)=(R_A,R_T,R_V,R_G),
$$

where $R_A$ is applicability residual, $R_T$ transformation residual, $R_V$ validation residual, and $R_G$ governance/relay residual. The fourth field is a case-level extension for operational transfer and must be mapped explicitly into the canonical MTR contract.

| Residual | Example | Required response |
|---|---|---|
| Applicability | Source assumes fixed travel times; target has rush-hour variation | Introduce time-dependent travel model or reject |
| Transformation | Target needs wheelchair-accessible vehicles | Add eligibility and dwell-time checks |
| Validation | Route repair has no independent ride-time checker | Implement separate checker before promotion |
| Governance | Receiver lacks access to confidential student data | Relay sanitized method and synthetic tests only |

**Residual closure** means that a specified gap has been resolved with evidence, not that the target is globally optimal or that all future gaps have disappeared.

## 8. Structural Method Localization

The receiver constructs a canonical structural signature for the target: resource constraints, temporal precedence, spatial graph, objective priority, stochasticity, and available repair operators. Localization may combine:

- **UTN:** stable naming and type alignment for jobs, vehicles, capacity, windows, and constraints;
- **MRG:** method relation graph connecting construction, insertion, repair, validation, and objective policies;
- **Calling Graph:** execution and validation dependencies;
- **Differential Trees:** differences between source and target constraint structures;
- **Scoring:** conditional relevance, residual cost, prior validation scope, and risk.

A high localization score permits **candidate consideration**, never direct deployment. In particular, a workforce shift is not a bus route merely because both contain time windows and assignments.

## 9. Directional Method Transfer (DMT)

A successful prior route can provide a **conditional attractor**: e.g., a small fleet with adequate slack, clustered stops, and low ride-time variance. Such features can guide candidate generation, but they do not define a universally monotonic potential function. A temporary increase in travel distance may enable removal of a vehicle; a local detour may restore feasibility.

Candidate ranking may use

$$
S(c)=\alpha\,\Delta\mathrm{Feasibility}(c)+\beta\,\Delta\mathrm{PriorityObjective}(c)
-\gamma\,\mathrm{ResidualRisk}(c)-\delta\,\mathrm{ComputeCost}(c),
$$

subject to explicit ordering and **hard feasibility gates**. Coefficients are protocol-defined, not asserted universal constants. If feasibility is binary, the first term should be treated as a gate or lexicographic criterion rather than an arbitrary numerical reward.

Directional evidence must include counterexamples and domain qualifiers. An attractor from S0 may become actively misleading in S3 when eligibility constraints dominate geographic clustering.

## 10. CDE-guided adaptation

Represent a search node as

$$
q_t=(x_t,C_t,P_t,L_t),
$$

with current schedule $x_t$, active constraints $C_t$, method policy $P_t$, and path ledger $L_t$. An admissible delta may alter a route, assignment, time, method parameter, or—in a separately governed policy-evolution branch—the candidate-generation strategy.

A proposed CDE loop:

```text
initialize target instance and source MTU
localize applicable submethods and record MTR
construct feasible target seed or explicit infeasibility report
while budget remains and no terminal criterion is reached:
    propose bounded candidate deltas
    reject duplicate path deltas according to declared path identity
    check local constraints, then independent global feasibility
    score surviving candidates under declared objective priority
    retain a bounded search frontier and path evidence
    record failed branches with scope and reactivation conditions
    update best verified incumbent if improved
consolidate only supported method revisions
emit schedule, residuals, evidence, and relay record
```

The algorithm must specify finite budgets, loop detection, path identity, deterministic tie-breaking where needed, and a valid terminal state. The rule that the same path delta cannot be reused must be enforced according to the CDE path-identity contract, without accidentally forbidding legitimate equivalent operations on different states.

## 11. No Branch and reactivation

A `No Branch` record is a **scoped failure**, not a universal impossibility theorem. Examples:

- A vehicle cannot be removed **under the current capacity, pickup, and arrival constraints**.
- A particular insertion fails because a route exceeds its maximum ride-time bound.
- A repair heuristic exhausts its allotted budget; this means **not found**, not **proven infeasible**.

A branch may reactivate when a new vehicle becomes available, a school time window changes, a road reopens, a different constraint model is validated, or a stronger search method is introduced. Preserve the original evidence and append a new event; never rewrite history to make an old failure disappear.

## 12. Multi-agent relay architecture

A relay involves at least a **source producer**, **receiving planner**, and **independent validator**. A fourth governance actor may approve deployment in high-stakes environments. Source and receiver can be different software agents or separate configurations of one system; experimental protocols must disclose shared weights, prompts, tools, and memory.

```text
Source planner → MTU + scoped evidence + MTR + negative knowledge
                    ↓ schema / integrity / license checks
Receiver planner → localize → adapt → generate candidates
                    ↓ independent target-specific validation
Learning ledger  ← results + failures + costs + provenance
                    ↓ evidence-gated consolidation
Relay package    → next receiver / held-out target family
```

A relay must be executable without hidden conversation state, undocumented solver settings, or undisclosed source data.

## 13. Relay package contract

```yaml
relay_id: met.case005.relay.example.001
schema_version: 0.1.0
status: proposed_example
source:
  agent_id: planner_A
  method_id: met.scheduling.feasible_first_repair
  method_version: 0.1.0
  domain: static_school_transport
receiver:
  agent_id: planner_B
  target_domain: dynamic_school_transport
artifacts:
  mtu_uri: artifacts/mtu.yaml
  mtr_uri: artifacts/residuals.yaml
  test_suite_uri: tests/target_feasibility.json
  ledger_uri: evidence/ledger.jsonl
  example_instance_uri: examples/synthetic_instance.json
applicability:
  required_features: [capacity, time_windows, explicit_objective_order]
  excluded_conditions: [unmodeled_accessibility_requirements]
validation:
  source_evidence_level: design_only
  target_revalidation_required: true
  independent_checker_required: true
privacy:
  contains_personal_student_data: false
provenance:
  content_hashes_required: true
  license: Apache-2.0
leftovers:
  - dynamic_traffic_uncertainty_not_yet_validated
  - no_cross_agent_empirical_result
```

This is an illustrative package, not a claim that the referenced artifact paths exist. A production package needs resolved content-addressed artifacts, schema validation, and a signed or otherwise authenticated provenance policy where appropriate.

## 14. Learning ledger and evidence

Every proposed method update should create an append-only record with:

- run, task, agent, source-method, target-method, and parent-event identifiers;
- instance-family signature and train/validation/test partition identifiers;
- method hypothesis, candidate delta, changed assumptions, and MTR closure claims;
- solver and model versions, prompts, seeds, search budgets, wall time, and token/compute costs;
- independent feasibility results, objective vector, constraint violations, and uncertainty evaluation;
- failure category, counterexample, No Branch scope, and reactivation trigger;
- artifact hashes, provenance, licensing, privacy classification, and promotion decision.

The ledger is not a reward counter. It is a reproducibility and accountability structure. Evidence status should be typed as `proposed`, `generated`, `executed`, `tested`, `validated_in_scope`, or `rejected`, with explicit transitions and reviewer/checker identity.

## 15. Worked synthetic transfer walkthrough

**All quantities in this section are illustrative design inputs, not observed experimental results.**

Suppose S0 has 36 synthetic pickups, 6 identical vehicles, capacity 10 each, a common school arrival window, and a known travel-time matrix. The source method generates a feasible route set using insertion and repair. S1 changes available vehicles to 5 while preserving all other constraints. A stored S0 schedule is not directly transferable because its vehicle assignment is invalid.

1. **Observe:** encode the S1 capacity and timing requirements.
2. **Localize:** retrieve the vehicle-elimination submethod of M0.
3. **Residual:** identify the missing reassignment of jobs from the eliminated vehicle and possible ride-time violations.
4. **Generate:** propose bounded relocations and route merges.
5. **Validate:** check each route leg, capacity, arrival, ride-time, and eligibility with a checker separate from the generator.
6. **Consolidate:** if a five-vehicle solution is found, record its objective vector and the method changes that enabled it; if not, record whether the result is a proven lower bound, a solver-certified infeasibility, or merely search exhaustion.
7. **Relay:** send only the method adaptation and evidence to a second planner, then test on fresh S1-like instances.

A second target S3 introduces accessibility eligibility. The receiver must **not** assume a five-vehicle solution remains feasible. Its applicability residual increases and the source attractor may need to be rejected.

## 16. Experimental design and datasets

### 16.1 Instance generation

Generate synthetic scheduling families with controlled variations in fleet count, demand density, travel-time distributions, capacity heterogeneity, window tightness, and accessibility constraints. Publish generator code, seeds, instance definitions, and objective policies. Include both feasible and deliberately infeasible instances with independently established status where practical.

### 16.2 Splits and leakage control

Partition by **instance families and transformation types**, not only random seeds. Reserve unseen constraint combinations and at least one far-transfer family. Freeze test instances before tuning. Deduplicate near-identical generated instances. Prevent retrieval of target solutions, evaluation labels, and hidden test outcomes through the method registry or LLM context.

### 16.3 Independent validators

Use separate feasibility code and, for small instances, exact MILP/CP-SAT or exhaustive enumeration where feasible. For larger instances, distinguish solver bounds from proof of optimality. Validate time-dependent travel and uncertainty under explicitly sampled or held-out scenarios. A generator's self-reported success is not sufficient.

### 16.4 Repeated runs

Use multiple seeds and target instances. Report uncertainty intervals, paired comparisons, distribution tails, and failure frequencies. Pre-register primary metrics and comparison budgets when possible. Publish failed runs and aborted searches, not only best cases.

## 17. Strong baselines

Compare MET under controlled resource budgets with:

| ID | Baseline | What it tests |
|---|---|---|
| B0 | Domain-specific greedy insertion + local repair | Standard heuristic competence |
| B1 | MILP or CP-SAT with declared time limits | Strong exact/constraint solver reference |
| B2 | Adaptive large neighborhood search or comparable VRP heuristic | Established search quality |
| B3 | LLM-only planner with feasibility tools | General-purpose reasoning and tool use |
| B4 | LLM + retrieval of prior examples | Retrieval advantage without MTU structure |
| B5 | LLM + structured memory and tests | Memory/validation advantage without MET-specific transfer |
| B6 | Case-based reasoning with adaptation rules | Classical method reuse |
| B7 | MET without cross-agent relay | Value of local method learning alone |
| B8 | Full MET relay with independent validation | Incremental relay hypothesis |

Baseline selection must match the task; an LLM is not a substitute for a strong OR solver. Equalize access to feasibility tools, test data, compute limits, and relevant source experience. Report quality–cost Pareto frontiers where equalization is impossible.

## 18. Ablations

- Remove MTU structure; relay only prose and examples.
- Remove typed MTR; use undifferentiated similarity.
- Remove structural localization; use embedding retrieval alone.
- Remove directional attractors; use unbiased candidate generation.
- Remove No Branch memory and reactivation.
- Remove the learning ledger and provenance metadata.
- Remove independent target validation (analysis only; do not deploy outputs).
- Remove receiver adaptation; apply source method unchanged.
- Remove persistent consolidation; reset memory between tasks.
- Replace relay with an equal-token context summary.

Each ablation must preserve comparable budgets and report when removal changes the available information rather than merely the architecture.

## 19. Metrics and statistical tests

**Feasibility:** fraction of schedules satisfying all hard constraints, violation count/severity, and certified infeasibility handling.

**Solution quality:** fleet count, travel distance/time, maximum and percentile ride times, lateness, fairness/coverage measures where relevant, and optimality gap only when a defensible bound exists.

**Transfer:** target success rate, adaptation attempts, MTR closure precision, negative-transfer rate, and held-out target-family improvement.

**Relay:** schema acceptance, independent reproduction rate, receiver adaptation success, cross-agent performance difference, and provenance completeness.

**Learning:** sample efficiency, tasks-to-threshold, performance on future held-out instances after consolidation, retention after source context removal, and improvement over memory/retrieval controls.

**Cost:** solver runtime, model tokens, wall time, memory size, human intervention, and validation overhead.

Define a primary endpoint before experiments. For instance, compare **feasible solutions within a fixed budget** and use fleet count as a secondary lexicographic measure. Report paired confidence intervals or bootstrap intervals, effect sizes, and correction for multiple comparisons where appropriate. A small numerical gain without uncertainty analysis is not a supported learning claim.

## 20. Conformance checks (proposed)

The following are candidate requirements for alignment with SPEC-001 through SPEC-006, not assertions of current implementation compliance.

- **SCH-C01:** Every instance declares hard constraints separately from soft objectives.
- **SCH-C02:** Objective priority and units are explicit and versioned.
- **SCH-C03:** MTU source assumptions and exclusion conditions are machine-readable.
- **SCH-C04:** Each candidate transfer records applicability, transformation, and validation residuals.
- **SCH-C05:** Structural localization records its matching evidence and confidence scope.
- **SCH-C06:** A localization match never bypasses target feasibility checking.
- **SCH-C07:** All schedule candidates are checked for complete job coverage where required.
- **SCH-C08:** Capacity is checked along each relevant resource trajectory.
- **SCH-C09:** Eligibility, accessibility, and time-window requirements are enforced.
- **SCH-C10:** Time-dependent travel assumptions are explicit and tested where applicable.
- **SCH-C11:** Source and target task identifiers are distinguishable.
- **SCH-C12:** No Branch distinguishes search exhaustion from proven infeasibility.
- **SCH-C13:** Reactivation preserves the original failure record and adds new evidence.
- **SCH-C14:** CDE path identity, duplicate-delta policy, and termination budgets are specified.
- **SCH-C15:** A directional attractor includes validity conditions and counterexamples.
- **SCH-C16:** Non-monotonic intermediate steps are allowed when governed by feasibility and budget constraints.
- **SCH-C17:** Every promoted method revision cites independent validation evidence.
- **SCH-C18:** A receiver can reject a relay package without altering source evidence.
- **SCH-C19:** Relay packages disclose versions, artifacts, licenses, and unresolved residuals.
- **SCH-C20:** Relay does not require undisclosed private data or hidden conversation state.
- **SCH-C21:** Experiment splits prevent target-solution leakage.
- **SCH-C22:** At least one domain-specific strong solver baseline is included.
- **SCH-C23:** Runtime, compute, and validation costs are reported.
- **SCH-C24:** Transfer and persistent learning are evaluated as separate claims.
- **SCH-C25:** Negative transfer is measured and reported, including safety-relevant failures.
- **SCH-C26:** The learning ledger supports append-only audit and version rollback.
- **SCH-C27:** Human override and safe fallback are specified for any operational deployment.
- **SCH-C28:** Unverified research proposals are not labeled production-certified methods.

## 21. Test scenarios

| Test | Setup | Expected outcome |
|---|---|---|
| T01 | Valid static synthetic route set | Independent checker accepts all hard constraints |
| T02 | Overcapacity insertion | Checker rejects candidate and records counterexample |
| T03 | Time-window violation | Candidate rejected despite reduced fleet count |
| T04 | S0 method applied unchanged to S3 | Applicability gap detected before promotion |
| T05 | Vehicle elimination fails within budget | Status is `not_found`, not `infeasible_proven` |
| T06 | Constraint relaxation after No Branch | Scoped reactivation event created |
| T07 | Repeated CDE delta on same path identity | Duplicate policy enforced without infinite loop |
| T08 | Source and receiver have disjoint memory | Receiver reconstructs method from relay package |
| T09 | Missing evidence hash or license | Package rejected or quarantined |
| T10 | Held-out target has new constraint combination | No leakage; independent target revalidation |
| T11 | Directional attractor conflicts with safety constraint | Safety gate overrides attractor score |
| T12 | Source example removed after consolidation | Persistence tested on new target instances |

Passing these tests would establish specified local conformance properties, not broad empirical superiority.

## 22. Testable hypotheses

**H1 — Structured transfer:** With equal source information and compute budgets, typed MTU+MTR relay improves held-out target feasibility or adaptation efficiency over example retrieval.

**H2 — Residual specificity:** Typed residuals reduce invalid adaptation attempts compared with untyped similarity matching.

**H3 — Conditional attractors:** Directional attractors improve search efficiency in some structurally related target families without increasing hard-constraint violations.

**H4 — Negative transfer detection:** Explicit exclusion conditions reduce failures on far-transfer instances such as workforce scheduling.

**H5 — Failure memory:** Scoped No Branch records reduce repeated unproductive search without preventing valid reactivation.

**H6 — Cross-agent relay:** A receiver using only a complete relay package reproduces method behavior more reliably than a receiver given an equal-length prose summary.

**H7 — Persistent learning:** Consolidated method records improve performance on later held-out task families after source examples and immediate conversation context are removed.

**H8 — Cost-adjusted benefit:** Any observed transfer gain remains meaningful when validator, memory, retrieval, and adaptation overhead are included.

**H9 — Solver complementarity:** MET-assisted method selection or warm starts provide additional benefit to a strong solver under at least one pre-registered distribution shift.

**H10 — Reactivation calibration:** Explicit reactivation triggers improve recovery after genuine constraint changes compared with permanently pruning failed branches.

Null results, regressions, and negative transfer are scientifically informative. Hypotheses must be narrowed or rejected when evidence fails.

## 23. Staged implementation roadmap

**Stage A — Verifiable scheduling kernel.** Implement synthetic instance schema, deterministic seed handling, objective priority, and an independent feasibility checker. Validate against small exactly solved instances.

**Stage B — Source MTU and residuals.** Encode the feasible-first repair method, its preconditions, negative examples, and MTRs for S1/S2/S3. Compare against plain example retrieval.

**Stage C — Learning ledger and reactivation.** Add append-only events, bounded search, scoped No Branch, and controlled reactivation tests.

**Stage D — Relay between isolated agents.** Export/import a complete package, remove hidden shared state, and measure reproduction and adaptation on held-out instances.

**Stage E — Directional/CDE extension.** Add attractor-guided candidate generation and non-monotonic search, with ablations and strong solver baselines.

**Stage F — Cross-family and persistent learning.** Test S4/S5 and future held-out families with frozen protocols and cost-adjusted metrics.

Stop or revise a stage if hard-constraint validation is unreliable. Do not scale an unverified method registry into operational scheduling.

## 24. Safety, privacy, and governance

Real school transport and workforce scheduling can involve minors, personal location data, accessibility needs, labor constraints, and safety-critical decisions. This case uses **synthetic data by default**. If real data are later used, apply purpose limitation, access controls, minimization, retention policies, and applicable consent and legal requirements. Do not relay student identities or detailed movement histories in an MTU. Separate method provenance from operational personally identifying records. Human approval, safe fallback schedules, and incident procedures are required for deployment. The research protocol alone does not authorize real-world use.

## 25. Failure modes and explicit leftover

| Failure mode | Risk | Mitigation / leftover |
|---|---|---|
| Superficial domain analogy | Invalid transfer | Typed preconditions and far-transfer rejection tests |
| Hidden objective substitution | Fewer vehicles but excessive ride times | Lexicographic objective and hard limits |
| Checker shares generator bug | False feasibility | Independent implementation and exact small-case tests |
| Solver advantage mistaken for method learning | Misattributed improvement | Strong OR baselines, ablations, budget matching |
| Retrieval contamination | Apparent held-out success | Family-based splits and artifact audit |
| Search exhaustion called impossibility | Incorrect No Branch | Distinct proof/status fields |
| Attractor overfitting | Negative transfer | Counterexamples and conditional gating |
| Relay loses assumptions | Unsafe reuse | Versioned package and receiver revalidation |
| Method registry grows without improvement | False learning claim | Future held-out learning endpoint |
| Dynamic uncertainty unmodeled | Brittle plans | Scenario-based tests and explicit uncertainty model |

**Explicit leftover:** The optimal granularity of MTUs, portable cross-solver method semantics, reliable learned attractor metrics, agent-isolation guarantees, statistical power requirements, and the extent of cross-domain generalization remain open. No numerical advantage or autonomous learning capability is claimed.

## 26. Relationship to MET and adjacent research

This case operationalizes the following MET components:

- **MET-001/002:** explicit method learning and MTU slicing;
- **MET-003 / SPEC-002:** typed transfer residuals;
- **MET-004 / SPEC-003:** structural localization;
- **MET-007 / SPEC-004:** directional transfer and conditional attractors;
- **MET-008 / SPEC-005:** persistent learning loop and evidence relay;
- **SPEC-006:** independent validation, baselines, conformance, and claim boundaries.

It is conceptually compatible with the SI program's **CDE**, **UTN**, **SIF**, **UIERU/Relay**, and **OCSRE** research directions, but this compatibility is an architectural hypothesis rather than an implemented integration. Related established fields include vehicle routing, constraint programming, mixed-integer optimization, adaptive large neighborhood search, transfer learning, case-based reasoning, and multi-agent planning. Their established contributions must be acknowledged in any future empirical publication.

## 27. Acceptance and release checklist

- [ ] Synthetic instance schema and generator published.
- [ ] Independent feasibility checker validated on small cases.
- [ ] Hard constraints and objective hierarchy declared.
- [ ] MTU and MTR artifacts conform to canonical schemas.
- [ ] Source/receiver isolation and relay package completeness tested.
- [ ] No Branch, reactivation, and CDE termination tests pass.
- [ ] Strong domain-specific baselines implemented or reproducibly configured.
- [ ] Ablations and cost accounting completed.
- [ ] Held-out family and negative-transfer tests executed.
- [ ] Learning claims limited to demonstrated evidence levels.
- [ ] Privacy, licensing, and provenance reviewed.
- [ ] Unresolved limitations preserved in Explicit Leftover.

## 28. Conclusion

Scheduling offers a concrete environment in which the difference between **reusing a solution**, **transferring a method**, **relaying a method between agents**, and **learning to transfer methods better** can be measured. The proposed MET workflow preserves source assumptions, localizes structural commonality, makes adaptation residuals explicit, explores candidate deltas under feasibility constraints, validates independently, and records both successes and failures for future relay. Its distinctive research claim is not that it replaces mature scheduling solvers, but that **evidence-governed, persistent method transfer may complement them**. That claim remains to be tested.

---

**Research integrity note:** All scenarios, contracts, and experiments are proposed. No implementation, benchmark result, real-world deployment, or validated performance improvement is asserted by this document.
