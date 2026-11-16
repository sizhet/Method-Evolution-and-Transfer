# CASE-004 — Beam Boundary-Condition Transfer
## From Simply Supported to Cantilever Beams: Structural Residuals, Method Adaptation, and Independent Physical Validation

**Project:** MET — Method Evolution and Transfer  
**Series:** MET v0.1.0 Research Relay Piece  
**Artifact:** CASE-004  
**Status:** Proposed research case and experimental protocol; no experimental MET results are claimed  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0 (proposed repository license)  
**Companion documents:** MET-001–008; SPEC-001–006; CASE-001–003  

---

## Abstract

This case examines whether a structural method-learning system can transfer a verified beam-analysis method from a simply supported beam to a cantilever beam without mistaking shared governing equations for interchangeable boundary conditions. The source and target share Euler–Bernoulli beam theory under specified assumptions, yet their support reactions, integration constants, displacement fields, admissible solution spaces, and characteristic response patterns differ. This makes the task a useful, independently checkable instance of **nontrivial method transfer across a boundary-condition residual**.

We formulate source and target Method Transfer Units (MTUs), distinguish applicability, transformation, and validation residuals, and propose a localization-and-bridging workflow involving structural semantics, dependency tracing, differential comparison, and constrained candidate generation. Exact analytical solutions provide independent oracles for a controlled uniform-load example. We then specify harder transfer tasks, ablations, negative controls, evidence requirements, and explicit failure conditions. The goal is not to demonstrate that MET already learns mechanics, but to determine whether a persistent, inspectable method representation improves reliable adaptation and future transfer compared with strong baselines.

**Keywords:** method learning; method transfer; Euler–Bernoulli beam; boundary conditions; MTU; method transfer residual; structural localization; CDE; physics validation; negative transfer; research relay.

---

![Fig-004 — Method Transfer Residual](../figures/Fig-004-Method-Transfer-Residual.png)

*Figure 004. The three residual classes governing conditional method transfer and evidence closure.*

---

## 1. Research Question and Scope

**Primary question:** Given a previously verified procedure for solving a simply supported beam, can a system recognize the invariant governing physics, identify the changed boundary and support constraints, construct an appropriate cantilever solution method, independently validate it, and preserve the transferable knowledge for subsequent unseen beam problems?

This case addresses a *method-level transfer* problem, not merely prediction of beam deflection. A correct target answer is necessary but insufficient: a successful MET claim additionally requires a traceable method adaptation and a measured advantage on held-out tasks relative to capable non-MET systems.

The initial scope is deliberately narrow:

- Straight, prismatic, linearly elastic beams with small deflections.
- Euler–Bernoulli kinematics: plane cross sections remain plane and normal to the neutral axis.
- Constant flexural rigidity $EI>0$, unless explicitly varied in an extension.
- Static transverse loading and idealized supports.
- Independent checks against analytical beam theory and equilibrium.

The study does **not** assume that these models remain valid for thick beams, large deformation, shear-dominated behavior, plasticity, contact, buckling, or three-dimensional structures. Such changes are separate applicability residuals.

## 2. Why This Is a MET Case

The source and target are deceptively similar. Both can be described by the same differential operator,

$$
EI\,w''''(x)=q(x),\qquad 0<x<L,
$$

under a consistent choice of load and deflection sign. Yet a solution method is not defined by its operator alone. It also depends on the boundary-value problem, admissible states, support model, and validation obligations.

A naive transfer might copy the simply supported deflection formula into the cantilever problem, or substitute support labels while retaining the wrong integration constants. Such a result may look plausible and still violate essential constraints. MET must represent **what is preserved, what changes, and how the change is verified**.

### 2.1 Method versus formula

A reusable method contains at least: assumptions, governing equations, coordinate and sign conventions, support and load semantics, solution construction, boundary-condition application, reaction computation, validation, and evidence. A formula alone omits much of this context.

### 2.2 Two meanings of transfer

1. **Direct reuse:** a verified method can be applied with unchanged preconditions and transformations.
2. **Residual-guided adaptation:** some method components remain valid, while others require reconstruction and verification.

This case primarily investigates the second meaning.

## 3. Source and Target Problems

Let $x$ run from the left end $x=0$ to the right end $x=L$. Take $w(x)$ as positive downward deflection and $q>0$ as downward uniform load. Use the convention

$$
M(x)=-EI\,w''(x),\qquad V(x)=M'(x),\qquad EI\,w''''(x)=q.
$$

This convention gives positive sagging moment for the simply supported case; signs of internal shear depend on the chosen section convention. The equations and all boundary statements must use one consistent convention.

### 3.1 Source: simply supported beam under uniform load

An ideal pin at $x=0$ and roller at $x=L$ prevent vertical displacement but allow rotation. The displacement/moment boundary conditions are

$$
w(0)=w(L)=0,\qquad w''(0)=w''(L)=0.
$$

The corresponding support reactions for a full-span uniform load are

$$
R_A=R_B=\frac{qL}{2}.
$$

A valid displacement field is

$$
w_{SS}(x)=\frac{q}{24EI}\bigl(L^3x-2Lx^3+x^4\bigr).
$$

It satisfies all four boundary conditions, the governing differential equation, and the familiar maximum deflection

$$
w_{SS,\max}=\frac{5qL^4}{384EI}\quad\text{at }x=L/2.
$$

The bending moment under the chosen convention is

$$
M_{SS}(x)=\frac{q}{2}x(L-x).
$$

### 3.2 Target: cantilever beam under uniform load

A clamp at $x=0$ prevents both translation and rotation; the free end at $x=L$ has zero applied tip moment and tip shear. The conditions become

$$
w(0)=w'(0)=0,\qquad w''(L)=w'''(L)=0.
$$

For the same uniform load, a valid deflection field is

$$
w_C(x)=\frac{q}{24EI}\bigl(6L^2x^2-4Lx^3+x^4\bigr).
$$

The tip displacement and slope are

$$
w_C(L)=\frac{qL^4}{8EI},\qquad w_C'(L)=\frac{qL^3}{6EI}.
$$

The internal bending moment is

$$
M_C(x)=-\frac{q}{2}(L-x)^2.
$$

The clamp supplies an upward reaction of magnitude $qL$ and a resisting moment of magnitude $qL^2/2$. The signs of support actions must be interpreted relative to the stated external-force convention.

### 3.3 Why copying the source solution fails

The simply supported field has $w'_{SS}(0)=qL^3/(24EI)\neq0$, violating the cantilever clamp condition. At the cantilever free end, its third derivative is also nonzero, violating the zero-shear condition. Conversely, the cantilever solution generally does not satisfy the right-end displacement condition of a simply supported beam.

Thus the shared differential equation does **not** license formula substitution.

## 4. Structural Invariants and Changed Conditions

| Structural feature | Source: simply supported | Target: cantilever | Transfer disposition |
|---|---|---|---|
| Linear elastic constitutive assumption | Present | Present | Retain if verified |
| Euler–Bernoulli kinematics | Present | Present | Retain if applicable |
| Governing operator $EIw''''=q$ | Same | Same | Reuse |
| Geometry and constant $EI$ | Same in initial test | Same | Reuse |
| Loading $q$ | Uniform | Uniform | Reuse |
| Left support | Pin | Clamp | Replace |
| Right support | Roller | Free | Replace |
| Essential boundary conditions | $w(0)=w(L)=0$ | $w(0)=w'(0)=0$ | Reconstruct |
| Natural boundary conditions | $M(0)=M(L)=0$ | $M(L)=V(L)=0$ | Reconstruct |
| Reaction model | Two vertical reactions | Vertical force and moment at clamp | Recompute |
| Integration constants | Source-specific | Target-specific | Recompute |
| Solution validation | Source constraints | Target constraints | Replace and extend |

This table is a candidate **structural differential slice**, not a proof of transfer.

## 5. Method Transfer Unit Representation

A source MTU should encode the reusable procedure, not merely its final formula.

```yaml
mtu_id: beam.eb.uniform.simply_supported.v1
status: reference_verified_analytically
method_type: boundary_value_problem_solver
objective: compute_deflection_rotation_moment_shear_and_reactions
assumptions:
  - linear_elastic
  - small_deflection
  - euler_bernoulli
  - prismatic_constant_EI
state_interface:
  inputs: [L, E, I, q, support_model, sign_convention]
  outputs: [w_x, theta_x, M_x, V_x, reactions]
preconditions:
  - L_positive
  - E_positive
  - I_positive
  - uniform_static_transverse_load
transformation:
  - construct_governing_equation
  - integrate_or_solve_boundary_value_problem
  - impose_support_boundary_conditions
  - compute_reactions
  - validate_residuals
invariants:
  - equilibrium
  - constitutive_consistency
  - governing_equation
  - dimensional_consistency
relations:
  - type: shares_governing_operator_with
    target: beam.eb.uniform.cantilever.v1
residuals:
  - boundary_conditions_not_transferable_as_is
  - reaction_model_requires_reconstruction
evidence:
  - analytical_derivation
  - boundary_condition_substitution
```

The target MTU retains the physics and solver skeleton but replaces the support model, boundary-condition application, reaction model, and target validation obligations.

**Identity rule:** Two MTUs with the same governing operator but different boundary-condition semantics must not be treated as interchangeable merely because their names or formulas are similar.

## 6. Execution, State–Constraint, and Learning Slices

### 6.1 Execution slicing

1. Normalize geometry, material, loading, and sign convention.
2. Select the physical beam model.
3. Construct governing differential equation.
4. Translate supports into boundary conditions.
5. Solve for integration constants or numerical degrees of freedom.
6. Recover reactions, shear, moment, slope, and deflection.
7. Perform independent checks.

The source and target can reuse stages 1–3 and parts of stages 5–7, but not the source-specific boundary conditions or reaction constants.

### 6.2 State–constraint slicing

The key event is a change in the admissible solution space. The left endpoint gains a rotation constraint, while the right endpoint loses a displacement constraint and instead becomes free of applied end force and moment. This is not a cosmetic label change: it changes the null-space restrictions, integration constants, and physical response.

### 6.3 Learning-history slicing

Record the sequence of candidate adaptations: proposed boundary mapping, rejected source-formula reuse, repaired boundary-condition set, recalculated solution, validated target result, and later performance on unseen support/load variants. Each step can become an evidence-bearing learning slice, but only if its causal role is documented.

## 7. Method Transfer Residual (MTR)

The residual must be typed and scoped.

### 7.1 Applicability residual

**Question:** Are Euler–Bernoulli assumptions valid for the target? In the initial example, yes by construction. In a deep, short, composite, nonlinear, or shear-flexible beam, this may fail. A changed support does not by itself invalidate the governing model, but other changes can.

### 7.2 Transformation residual

**Question:** Which operations must change? Support-to-boundary translation, integration constants, reaction computation, and result interpretation require reconstruction. This is the principal residual in the controlled case.

### 7.3 Validation residual

**Question:** Which checks remain outstanding? The new solution must satisfy the target boundary conditions, differential equation, equilibrium, units, and suitable independent reference values. Source verification does not transfer automatically.

### 7.4 Directional residual

A known target archetype—clamped-free beam—may suggest a promising transformation direction: preserve the beam operator, change the boundary-value formulation, and solve again. The archetype is directional evidence, not a replacement for solving and checking the target problem.

### 7.5 Example residual record

```yaml
residual_id: mtr.beam.ss_to_cantilever.001
source_mtu: beam.eb.uniform.simply_supported.v1
target_task: beam.eb.uniform.cantilever
classification:
  applicability: conditionally_satisfied
  transformation: unresolved_boundary_mapping
  validation: pending_target_checks
changed_constraints:
  removed: [right_displacement_zero, left_moment_zero]
  added: [left_rotation_zero, right_shear_zero]
  retained: [left_displacement_zero, right_moment_zero]
bridge_hypothesis: reuse_operator_reconstruct_boundary_conditions
status: proposed
confidence: not_a_substitute_for_evidence
negative_transfer_warning: do_not_copy_source_deflection_formula
```

Note that `left_moment_zero` is replaced by a clamped-end reaction moment; `right_moment_zero` remains, now as a free-end natural boundary condition. The residual is tied to these exact assumptions and conventions.

## 8. Structural Method Localization

### 8.1 UTN semantic alignment

Align `pin`, `roller`, `clamp`, `free_end`, `vertical_displacement`, `rotation`, `bending_moment`, and `shear_force` to explicit mechanical roles. A lexical synonym is not sufficient: the support must map to correct degrees of freedom and force/moment conditions.

### 8.2 Method Relation Graph (MRG)

Possible edges include:

- `shares_governing_operator_with`
- `differs_in_boundary_conditions_from`
- `specializes_uniform_load_case_of`
- `requires_support_model`
- `validated_against`
- `transfer_attempted_to`
- `transfer_verified_for`

Edges must include scope, evidence and version references. A `shares_governing_operator_with` edge is not an `equivalent_method` edge.

### 8.3 Calling Graph

Trace how `support_model` influences `boundary_conditions`, then `integration_constants`, `field_solution`, `reactions`, and `validation_checks`. This dependency path identifies where an apparently small input change can propagate through the computation.

### 8.4 Differential tree

Represent the changed support configuration as a localized subtree difference while retaining shared model and load subtrees. A differential tree can reduce search effort only if the retained components are genuinely invariant and the change-propagation dependencies are complete.

### 8.5 Scoring and retrieval

Rank candidate methods by physics compatibility, support semantics, residual complexity, available validation, and expected adaptation cost. Do not use text similarity alone; high semantic similarity can coexist with physically incompatible boundary conditions.

## 9. Residual-Guided Bridge Construction

A candidate bridge may proceed as follows:

1. Confirm target model assumptions and load case.
2. Retain $EIw''''=q$ and the common integration/solution machinery.
3. Replace the source support-to-constraint mapping with the target mapping.
4. Solve the four target boundary constraints for the four integration constants.
5. Recompute field quantities and support reactions.
6. Evaluate target-specific independent checks.
7. Record the bridge as proposed, tested, or verified according to actual evidence.

A general solution for constant $EI$ and uniform $q$ is

$$
w(x)=\frac{q x^4}{24EI}+c_3\frac{x^3}{6}+c_2\frac{x^2}{2}+c_1x+c_0,
$$

where the $c_i$ incorporate the corresponding derivative constants. Applying the cantilever conditions yields the target expression given in Section 3.2. This derivation is preferable to formula copying because the changed constraints are explicit.

### 9.1 CDE interpretation

A CDE state can include the physical model, support mapping, constraint set, solver choice, candidate solution, residuals, and evidence. Candidate deltas alter one or more of these objects. The solver must preserve physical invariants while allowing boundary constraints to change. The path ledger should prevent unproductive exact repetition while preserving the possibility of reopening branches after a material change in assumptions or evidence.

### 9.2 Non-monotonic adaptation

A promising bridge may temporarily increase symbolic complexity—for example, replacing a memorized closed-form expression with a general boundary-value derivation. The intermediate step looks less efficient but produces a more robust target solution. Therefore, greedy minimization of expression difference is not an appropriate transfer criterion.

## 10. Independent Analytical Validation

For the uniform-load cantilever solution, the following checks are available without trusting the method generator's explanation.

**Governing equation:**

$$
EI\,w_C''''(x)=q.
$$

**Clamp constraints:**

$$
w_C(0)=0,\qquad w_C'(0)=0.
$$

**Free-end constraints:**

$$
w_C''(L)=0,\qquad w_C'''(L)=0.
$$

**Reaction magnitudes:**

$$
|R|=qL,\qquad |M_{\mathrm{clamp}}|=\frac{qL^2}{2}.
$$

**Tip response:**

$$
w_C(L)=\frac{qL^4}{8EI},\qquad w_C'(L)=\frac{qL^3}{6EI}.
$$

**Dimensional checks:** $qL^4/(EI)$ has units of length, $qL^3/(EI)$ is dimensionless, and $qL^2$ has units of moment.

For the simply supported reference, $w_{SS,\max}=5qL^4/(384EI)$. For identical $q,L,E,I$, the ratio of cantilever tip deflection to simply supported midspan maximum is

$$
\frac{w_C(L)}{w_{SS,\max}}=\frac{48}{5}=9.6.
$$

This ratio is an illustrative reference check, not a universal support-effect ratio for arbitrary loads or beam geometries.

## 11. Numerical Validation and Solver Independence

A second validation route should use a separately implemented finite-element or boundary-value solver. A minimal Euler–Bernoulli beam element with appropriate displacement and rotation degrees of freedom can be used, provided boundary conditions and load vectors are assembled independently of the candidate formula.

Recommended checks:

1. Mesh refinement and convergence to analytical reference values.
2. Residual force and moment equilibrium.
3. Essential and natural boundary-condition residuals.
4. Sensitivity to $L$, $E$, $I$, and $q$.
5. Agreement within declared numerical tolerances.
6. Detection of intentionally corrupted boundary mappings.

A numerical solver that uses the same erroneous support mapping as the candidate is **not independent** in the relevant sense. Validation design must explicitly address correlated implementation errors.

## 12. Negative Transfer and Failure Taxonomy

| Failure | Example | Required response |
|---|---|---|
| Source formula copied | Use $w_{SS}$ for cantilever | Reject on boundary checks |
| Wrong support semantics | Treat clamp as pin | Localize support mapping error |
| Wrong free-end constraints | Impose $w(L)=0$ | Reject as wrong boundary-value problem |
| Wrong reaction model | Keep two vertical reactions | Recompute equilibrium |
| Sign inconsistency | Mix moment conventions | Normalize convention and re-evaluate |
| Invalid model transfer | Use Euler–Bernoulli in shear-dominated regime without justification | Open applicability residual |
| Unverified numerical agreement | Compare only one output value | Require multiple independent checks |
| False learning claim | One target solved after prompting | Do not claim persistent method learning |

A failed candidate should be retained with its exact context, failure mode, and evidence. It should not be generalized into a universal prohibition on beam transfer.

## 13. No Branch, Conditional Exclusion, and Reactivation

A branch may be excluded if it violates an established physical constraint or a verified incompatibility. Examples include enforcing both a free end and a roller displacement constraint on the same endpoint without a changed support model, or claiming a source formula satisfies target boundary conditions when substitution disproves it.

However, a branch rejected under linear Euler–Bernoulli assumptions may become relevant under a new physical model or task definition. Reactivation requires recording the changed assumption, new evidence, and why the earlier exclusion no longer applies. Search pruning without proof must not be presented as physical impossibility.

## 14. Method Attractors and Directional Transfer

The target cantilever archetype can act as a **conditional method attractor**: a family of boundary-value problems with a fixed end, a free end, and known validation obligations. A system may use this archetype to prioritize boundary-condition reconstruction over superficial formula editing.

Direction selection should consider:

$$
\mathrm{score}(a)=\text{expected physical validity}
+\text{expected transfer benefit}
-\text{verification cost}
-\text{risk of negative transfer},
$$

where terms are conceptual and require operational definitions and calibration. A close-looking candidate that violates a clamp condition must score below a more expensive but physically valid derivation.

## 15. Experimental Design

### 15.1 Hypothesis

**H-CASE-004:** Given equal access to the same underlying model, tools, and compute budget, a persistent MTU/MTR-based system can achieve more reliable and/or more cost-effective adaptation across held-out beam boundary conditions than strong non-MET baselines.

This hypothesis is unverified.

### 15.2 Task families

**Family A — controlled transfer:** Uniformly loaded, constant-\(EI\), simply supported to cantilever. This checks basic correctness and traceability, but is too familiar to establish a strong learning advantage.

**Family B — support variants:** Fixed–fixed, propped cantilever, mixed support conditions, and prescribed displacement/rotation cases where mathematically well-posed.

**Family C — load variants:** Point loads, partial uniform loads, applied end moments, and piecewise loads.

**Family D — property variants:** Piecewise constant $EI$, varying $EI(x)$, and model selection under explicitly stated assumptions.

**Family E — transfer sequences:** Multiple related tasks with persistent MTU memory, including later tasks whose solution requires combining previously validated adaptations.

### 15.3 Baselines

- Direct LLM solving with no persistent method memory.
- LLM plus retrieval of beam formulas and reference examples.
- LLM plus symbolic algebra and independent tests.
- Generic structured memory with comparable storage and retrieval budget.
- Standard symbolic boundary-value solvers or finite-element workflows.
- MET with MTU only; MET with MTU+MTR; full MET localization and learning ledger.

Baselines should be competent and allowed equivalent information, tooling, validation opportunities, and compute budgets where the experimental question requires it.

### 15.4 Split and contamination controls

Split by **problem families and transformation patterns**, not just numerical parameter values. Changing $L$ or $q$ in a memorized textbook example is weak evidence of method transfer. Hold out combinations of support type, loading, and property variation. Track whether candidate solutions are drawn from retrieved reference material or generated during the experiment.

### 15.5 Metrics

- Correctness rate under independent physical checks.
- Transfer success on held-out transformation families.
- Boundary-condition violation rate.
- Negative transfer rate and severity.
- Search calls, tool calls, wall time, tokens, and compute cost.
- MTU reuse rate with verified relevance.
- Residual localization accuracy against adjudicated failure causes.
- Improvement across sequential tasks after persistence, compared with memory-disabled and generic-memory baselines.
- Evidence traceability and reproducibility.

Report uncertainty, sample sizes, failure distributions, and confidence intervals where appropriate.

## 16. Ablations and Causal Attribution

Run controlled removals of:

1. Explicit boundary-condition typing.
2. MTR classification.
3. UTN semantic alignment.
4. MRG dependency information.
5. Differential localization.
6. Directional scoring.
7. Persistent learning ledger.
8. Independent validation gate.

If an ablation does not reduce performance, the corresponding component's claimed value remains unsubstantiated for that task distribution. If a generic symbolic solver dominates, the appropriate conclusion may be that MET adds little value to this narrow domain, while still offering hypotheses for cross-domain reuse.

## 17. Learning Versus Successful Calculation

The following evidence levels must remain separate:

- **Specification conformance:** The MTU and residual records are well-formed.
- **Task success:** The cantilever problem is solved correctly.
- **Transfer success:** Reused source knowledge causally helps solve the target.
- **Persistent method learning:** Earlier verified adaptations improve later held-out tasks.
- **Meta-learning:** The system improves its own method-selection or adaptation process, demonstrated beyond ordinary task accumulation.

A textbook cantilever solution is not evidence of the last three levels by itself.

## 18. Proposed Conformance Checks

The following are **candidate** checks, not an implemented test suite.

| ID | Requirement |
|---|---|
| BCT-001 | Every MTU declares its physical model and assumptions. |
| BCT-002 | Coordinate and sign conventions are explicit. |
| BCT-003 | Support semantics map to physical degrees of freedom and reactions. |
| BCT-004 | Source and target boundary conditions are separately recorded. |
| BCT-005 | Shared governing equations are not treated as proof of method equivalence. |
| BCT-006 | Changed integration constants are recomputed. |
| BCT-007 | Applicability, transformation, and validation residuals are distinct. |
| BCT-008 | Method relation edges carry conditions and evidence. |
| BCT-009 | Candidate solutions are checked against the target differential equation. |
| BCT-010 | Candidate solutions are checked against all target boundary conditions. |
| BCT-011 | Force and moment equilibrium are checked independently. |
| BCT-012 | Units and scaling are checked. |
| BCT-013 | Failure records retain exact assumptions and provenance. |
| BCT-014 | No Branch assertions distinguish proof from heuristic pruning. |
| BCT-015 | Reactivation requires a documented change in conditions or evidence. |
| BCT-016 | Retrieval and localization do not confer validated status. |
| BCT-017 | Transfer claims include strong baseline comparisons. |
| BCT-018 | Learning claims include held-out sequential-task evaluation. |
| BCT-019 | Runtime and validation costs are included in comparisons. |
| BCT-020 | Relay packages retain source/target versions, residuals, and explicit leftovers. |

## 19. Example Relay Package

```yaml
relay_piece: MET-CASE-004-SS-TO-CANTILEVER
version: 0.1.0
claim_status: research_design_not_empirically_validated
source:
  mtu: beam.eb.uniform.simply_supported.v1
  assumptions: [linear_elastic, euler_bernoulli, constant_EI]
target:
  mtu: beam.eb.uniform.cantilever.v1
  changed_supports: [pin_to_clamp, roller_to_free]
retained:
  - governing_operator
  - material_and_geometry_assumptions
  - integration_solver_skeleton
reconstructed:
  - boundary_conditions
  - integration_constants
  - support_reactions
  - validation_checks
residuals:
  applicability: conditionally_satisfied
  transformation: boundary_conditions_reconstructed
  validation: analytical_reference_available
validation_plan:
  - governing_equation
  - endpoint_conditions
  - equilibrium
  - dimensional_consistency
  - independent_numerical_solver
explicit_leftover:
  - no_measured_MET_advantage
  - no_held_out_transfer_results
  - no_autonomous_learning_claim
```

This is a **proposed example**. A future implementation must distinguish analytical reference evidence from measured system performance.

## 20. Extensions and Boundary Cases

### 20.1 Simply supported to propped cantilever

The propped cantilever introduces a redundant reaction and an additional compatibility constraint. This offers a harder test than replacing one familiar closed-form solution with another. It can probe whether the method learner recognizes changes in solution strategy, not only in integration constants.

### 20.2 Beam to frame

Moving from a single beam to a frame introduces member connectivity, nodal equilibrium, and global stiffness assembly. It tests whether method relations can guide compositional transfer while recognizing new structural objects and constraints.

### 20.3 Euler–Bernoulli to Timoshenko

This changes the physical model by incorporating shear deformation and rotational degrees of freedom. It is an **applicability and model-selection residual**, not merely a boundary-condition residual.

### 20.4 Linear to nonlinear response

Large deflections, geometric nonlinearity, contact, or material yielding require different equations and solvers. Transfer must be restricted to proven invariants and newly validated assumptions.

### 20.5 CDE–FEM hybridization

The case may serve as a controlled bridge to broader generative structural simulation research, including candidate model generation, constraint refinement, and residual localization. Such extensions must not be presented as already validated by this elementary example.

## 21. Testable Hypotheses

- **H1:** Explicit support-condition typing reduces invalid source-formula reuse.
- **H2:** MTR classification improves localization of transfer failure causes.
- **H3:** Differential structural localization reduces irrelevant solver edits.
- **H4:** MTU persistence improves adaptation on held-out support/load combinations.
- **H5:** Independent validation reduces confidently incorrect solutions.
- **H6:** Directional archetypes improve candidate prioritization under fixed search budgets.
- **H7:** Negative-transfer records reduce repetition of previously refuted adaptations.
- **H8:** Conditional reactivation improves recovery when earlier assumptions change.
- **H9:** Multi-task method histories outperform generic example memory at comparable cost.
- **H10:** Benefits, if any, persist after controlling for symbolic tools and retrieval quality.

Each hypothesis requires predeclared metrics and comparison conditions. Null or negative results must be reported.

## 22. Validation Roadmap

**Stage 0 — Reference verification:** Independently check all equations, sign conventions, endpoint conditions, and dimensions in this document.

**Stage 1 — Minimal executable task:** Implement source and target beam solvers and a test harness with intentionally corrupted support mappings.

**Stage 2 — MTU/MTR trace:** Add structured method records, typed residuals, and provenance; verify that failure causes can be localized.

**Stage 3 — Controlled transfer:** Evaluate held-out support/load transformations with fixed baseline resources and independent oracles.

**Stage 4 — Persistent learning:** Run sequential transfer tasks, then test whether retained methods improve future performance beyond generic memory and solver-only baselines.

**Stage 5 — Relay:** Export validated method packages to a second solver or agent; test portability, evidence preservation, and negative-transfer handling.

Progression to a later stage requires documented evidence rather than narrative plausibility.

## 23. Open Questions

1. What is the smallest MTU that preserves meaningful mechanical method semantics?
2. When is a support change a local delta, and when does it require replacing the solver strategy?
3. Can structural localization outperform mature symbolic boundary-value solvers in this domain?
4. Which residual representations generalize to plate, shell, frame, and FEM problems?
5. How should the system quantify the risk of transferring a method across incompatible physical assumptions?
6. Can the method learner discover reusable boundary-condition transformations rather than memorize examples?
7. What evidence demonstrates improved future adaptation rather than greater prompt or tool usage?
8. How should conflicting analytical, numerical, and empirical evidence be represented?
9. Can a second agent consume a Relay package without inheriting hidden assumptions?
10. Which failure histories should remain searchable after a model or constraint revision?

## 24. Claims, Evidence, and Explicit Leftovers

| Claim | Status | Evidence required |
|---|---|---|
| Simply supported and cantilever cases share the stated Euler–Bernoulli operator | Analytical statement under assumptions | Differential equation and derivation |
| Their boundary conditions and reaction structures differ | Analytical statement | Support mechanics and boundary conditions |
| Copying the source deflection field fails the target constraints | Analytically checkable | Direct substitution |
| MTU/MTR can represent the adaptation | Proposed design | Machine-readable schema and conformance tests |
| Structural localization reduces adaptation cost | Unverified hypothesis | Controlled ablation study |
| MET improves held-out transfer | Unverified hypothesis | Strong-baseline experiments |
| MET improves persistent method learning | Unverified hypothesis | Sequential held-out learning evaluation |

**Explicit leftovers:** no runnable MET implementation is supplied; no empirical benchmark has been executed; no claimed MET performance gain has been measured; no broad generalization beyond the specified beam model is established.

## 25. Relationship to the MET Series

- **MET-001:** Parameter learning and explicit method learning are complementary.
- **MET-002:** The solver is decomposed into execution, state–constraint, and learning-history slices.
- **MET-003 / SPEC-002:** Boundary-condition changes become typed method transfer residuals.
- **MET-004 / SPEC-003:** UTN, MRG, Calling Graph, and differential localization identify affected method components.
- **MET-005:** An LLM may propose candidate adaptations but cannot independently certify its own output.
- **MET-006:** The controlled beam case begins at compositional transfer and can progress toward exploratory method discovery.
- **MET-007 / SPEC-004:** Verified beam archetypes may supply conditional directional evidence.
- **MET-008 / SPEC-005:** Validated adaptation records enter the learning ledger and Relay pipeline.
- **SPEC-006:** Independent physical checks, baseline comparisons, and persistent-learning evidence govern all claims.

## 26. Related Work and Conceptual Precedents

This case builds on established ideas rather than claiming novelty for beam equations or boundary-value solution methods:

1. **Euler–Bernoulli beam theory:** classical linear beam bending and boundary-value analysis.
2. **Finite element methods:** stiffness formulations, boundary-condition enforcement, and mesh-convergence verification.
3. **Transfer learning and program synthesis:** adaptation of reusable solution procedures under changed task constraints.
4. **Case-based reasoning:** retrieval and adaptation of prior problem-solving cases.
5. **Hierarchical reinforcement learning and options:** temporally extended reusable behaviors, relevant to MTU analogies.
6. **Formal verification and software testing:** explicit contracts, independent oracles, and conformance gates.

The proposed MET contribution is the **joint, auditable representation of method units, transfer residuals, localization dependencies, validation evidence, and persistent Relay**, subject to empirical testing. A full bibliographic comparison and novelty assessment belong in the repository's related-work registry.

## 27. Conclusion

The transition from a simply supported beam to a cantilever beam illustrates a fundamental principle of method transfer: **shared governing physics does not imply interchangeable solution methods**. The crucial delta lies in the support semantics, admissible boundary conditions, integration constants, reaction model, and validation obligations.

This makes beam boundary-condition transfer an unusually transparent research case for MET. It has a precise source method, a clearly defined target, independently checkable residuals, and multiple strong baselines. The same transparency also makes it a demanding test: if explicit MTU/MTR structures cannot improve reliability, efficiency, traceability, or future transfer beyond established solvers and structured-memory baselines, the claim of added value must be narrowed accordingly.

The immediate research objective is therefore modest and measurable: **demonstrate that method experience can be represented, adapted, verified, and reused without silently carrying invalid source assumptions into a new physical problem**. Persistent method-learning benefits remain an open experimental question.

---

### Appendix A — Quick Analytical Checklist

| Quantity | Simply supported | Cantilever |
|---|---|---|
| Left end | $w(0)=0,\;w''(0)=0$ | $w(0)=0,\;w'(0)=0$ |
| Right end | $w(L)=0,\;w''(L)=0$ | $w''(L)=0,\;w'''(L)=0$ |
| Maximum deflection magnitude | $5qL^4/(384EI)$ | $qL^4/(8EI)$ |
| Location | $x=L/2$ | $x=L$ |
| Vertical support reactions | $qL/2$ each | $qL$ at clamp |
| Resisting support moment magnitude | zero at ideal pin/roller | $qL^2/2$ at clamp |

### Appendix B — Suggested Minimal Experiment Record

```yaml
experiment_id: beam-transfer-001
source_mtu_version: beam.eb.uniform.simply_supported.v1
target_family: cantilever_uniform_load
baseline_id: to_be_assigned
model_and_tool_budget: to_be_declared
held_out_split: to_be_declared
candidate_method: to_be_recorded
boundary_residuals: []
equilibrium_residuals: []
analytical_oracle_results: []
numerical_oracle_results: []
negative_transfer_events: []
cost_accounting: {}
final_claim_level: not_evaluated
explicit_leftovers: []
```

### Appendix C — Suggested Next Relay Experiment

After the uniform-load example is analytically verified, transfer a verified beam-solving MTU to a **propped cantilever with a point load**. Require the system to identify the additional reaction/compatibility structure and choose an appropriate solution strategy. Compare it with a symbolic solver and a generic example-memory agent. This is a more discriminating test of method adaptation than simply recalling two familiar closed-form formulas.

---

*End of CASE-004 — MET v0.1.0 Research Relay Piece.*
