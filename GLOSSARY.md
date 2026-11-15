# MET — Method Evolution and Transfer
## Glossary and Terminology Contract

**Version:** v0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research terminology proposal; not an implemented or standardized ontology  
**Scope:** Research papers MET-001–008; specifications SPEC-001–006; cases CASE-001–005; extensions EXT-001–006

> **Interpretation rule.** This glossary defines terms as used in the MET research program. A definition is not evidence that the corresponding mechanism has been implemented, measured, or shown superior to existing methods. Proposed interfaces and operational requirements are specified in the corresponding SPEC documents.

---

## 1. Purpose and Reading Conventions

MET asks whether selected problem-solving procedures can be represented as explicit, conditional, inspectable, reusable, and independently verifiable learning assets, and whether their transfer produces persistent improvements on future tasks. This glossary keeps that question precise across papers and experimental designs.

**Normative language.** `MUST`, `SHOULD`, and `MAY`, when used in SPEC documents, describe *proposed conformance requirements*; they do not assert adoption of an external standard. Terms such as *validated*, *proven*, *learned*, *autonomous*, and *transferable* require a stated evidence scope. “Method” is not synonymous with program, prompt, policy, strategy, or task output, although any of these may participate in a method representation.

**Notation.** `S` denotes state; `G` a goal or acceptance condition; `C` constraints; `M` a candidate method; `E` evidence; `R` residual; `Δ` a change or adaptation; `π` a policy. These symbols are explanatory and do not prescribe a unique runtime representation.

---

## 2. Foundational Concepts

### Method
A conditional transformation or procedure for moving a task-relevant state toward a specified goal while respecting stated assumptions, constraints, and verification obligations. A method can be algorithmic, heuristic, learned, human-authored, or hybrid. Its validity is *context-dependent*. **Not equivalent to:** an isolated answer or an unqualified recipe.

### Method Evolution and Transfer (MET)
The proposed research framework for identifying, representing, localizing, adapting, validating, retaining, and relaying methods across tasks and agents. MET is a hypothesis-driven architecture, not an established general learning law.

### Parameter Learning
Adaptation of model parameters through an optimization or training process. It can encode substantial procedural competence without yielding an explicit, separately auditable method record. MET is proposed as a complement, not a replacement.

### Implicit Method Intelligence / Latent Method Intelligence
Problem-solving capability expressed by a model or agent without a fully explicit, validated, portable method description. Observed competent behavior does not imply that a faithful method has been extracted.

### Explicit Method Learning
Acquisition or revision of inspectable method representations with scoped applicability, adaptation procedures, evidence, and retention mechanisms. The stronger claim of *persistent* learning requires future-task evaluation, not just writing a record.

### Method Asset
A versioned method representation plus the context and evidence necessary for responsible reuse. It may contain an executable procedure, parameterized controller, structured prompt, formal rule, test contract, or combinations thereof.

### Method Instance
A method bound to a particular task, state, parameterization, and execution context. One successful instance is not sufficient to establish general transferability.

### Method Family
A set of method variants connected by common structure, parameterization, assumptions, or validated transformations. Membership should be supported by explicit criteria, not surface resemblance alone.

### Method Transfer
Application of a source method or method-derived information to a distinct target context, potentially after adaptation. **Successful transfer** requires target-specific validation and a clearly specified comparison.

### Method Learning Delta
A measurable change in future method-acquisition performance attributable to accumulated method experience, compared with a suitable baseline. Examples include better held-out success at fixed cost, reduced adaptation cost at fixed success, or improved calibration. It is not identical to the number of saved MTUs.

### Transferability
The empirically supported range of contexts in which a method can be adapted and validated. Transferability is a conditional, evidence-bounded property rather than an intrinsic universal label.

### Small Gap
A source-to-target difference that can plausibly be bridged with limited adaptation under the chosen representation and budget. “Small” is relative to available tools, prior knowledge, constraints, and verification burden.

### Non-obvious Gap Bridging
Method adaptation requiring structural changes or new intermediate constructs not recoverable by simple parameter substitution. Difficulty and novelty must be established against strong baselines.

---

## 3. Method Representation and Segmentation

### Method Transfer Unit (MTU)
The proposed portable unit of method knowledge. At minimum it identifies a goal, applicability conditions, state interface, transformation or policy, constraints/invariants, expected outcomes, verification obligations, provenance, and version. Optional fields include dependencies, negative knowledge, and transfer history. **See:** [SPEC-001](specifications/SPEC-001-Method-Transfer-Unit-IR.md).

### MTU Intermediate Representation (MTU-IR)
A machine-readable or structured schema for an MTU, intended to support indexing, compatibility checks, transformation, and auditing. Schema validity does not prove semantic correctness.

### Preconditions / Applicability Conditions
Conditions that must hold before a method can be responsibly attempted. They may refer to state, resources, environment, interfaces, safety, or evidence quality.

### Postconditions / Acceptance Conditions
Predicates or tests defining acceptable outcomes. They should be independently checkable wherever feasible.

### State Interface
The subset of environmental or computational state a method reads, modifies, assumes, or exposes. Interface compatibility is necessary but not sufficient for transfer.

### Invariant
A property that must hold across specified states or transitions, such as physical conservation, type safety, authorization, or scheduling feasibility. Invariants are scoped and must not be inferred from successful examples alone.

### Method Dependency
Another method, tool, resource, assumption, or capability required for an MTU to operate. Dependencies must be versioned or qualified when they affect reproducibility.

### Method Slicing
Selection of a bounded, meaningful part of a procedure or experience for reuse or analysis. The right boundary depends on execution, obligations, learning history, and future transfer evidence.

### Execution Slicing
Decomposition according to operations performed and their causal or control-flow relationships: *what was done?*

### State–Constraint Slicing
Decomposition according to state variables, invariants, and obligations: *what must remain true?*

### Learning-History Slicing
Decomposition according to the evidence, failures, corrections, and adaptation history that informed a method: *what was learned and under which conditions?*

### Adaptive Method Segmentation (AMS)
Proposed process for revising MTU boundaries in response to transfer residuals, new constraints, or evidence of reuse. Candidate operations include split, merge, parameterize, specialize, substitute, and rebound. **See:** [EXT-002](extensions/EXT-002-Adaptive-Method-Segmentation.md).

### Split / Merge
**Split:** partition a method into independently meaningful components with explicit interfaces. **Merge:** combine components into a larger method while preserving or revalidating obligations. Neither operation is automatically semantics-preserving.

### Parameterize / Specialize / Generalize
**Parameterize:** expose controlled variation as explicit inputs. **Specialize:** narrow applicability to a better-supported context. **Generalize:** broaden a method’s proposed applicability, requiring fresh evidence beyond the original cases.

### Substitute / Rebound
**Substitute:** replace a component or procedure while checking compatibility and outcomes. **Rebound:** revise the boundary of an MTU or its state/constraint interface. Rebound is not the same as relaxing safety requirements.

---

## 4. Residuals, Localization, and Relations

### Method Transfer Residual (MTR)
An explicit account of what remains unresolved when a source method is considered for a target task. MTR has three primary categories: applicability, transformation, and validation. A residual is a work item or uncertainty, not automatically a numerical error. **See:** [SPEC-002](specifications/SPEC-002-Method-Transfer-Residual.md).

### Applicability Residual
The gap between the source method’s required conditions and the target context: *may the method apply here?*

### Transformation Residual
The modifications needed to adapt the method’s interfaces, control structure, parameters, or obligations: *what must change?*

### Validation Residual
The missing evidence, tests, proofs, or independent checks needed to justify the adapted method: *what remains to be verified?*

### Residual Closure
Resolution of a specified residual through an explicit transformation, evidence, or justified exclusion. Closure must be scoped; resolving one residual does not imply that all transfer risks are gone.

### Explicit Leftover
A recorded unresolved assumption, risk, counterexample, or validation gap retained rather than silently treated as solved. Explicit leftovers should remain visible during promotion and relay.

### Structural Method Localization
Identification of relevant methods, components, dependencies, and transfer boundaries within a structured knowledge or execution space. Retrieval rank is not a proof of applicability. **See:** [MET-004](research/MET-004-Structural-Method-Localization.md) and [SPEC-003](specifications/SPEC-003-Method-Relation-and-Localization.md).

### Universal Topological Network (UTN)
A related structural framework used in MET to represent or align task, role, dependency, or semantic relationships. Here UTN is an *interface to the broader SI research program*, not a claim of universal formal coverage.

### Method Relation Graph (MRG)
A typed graph of method relations, such as `calls`, `depends-on`, `composes-with`, `generalizes`, `specializes`, `substitutes`, `transfers-to`, and `contradicts`. Edges require context, versioning, and evidence where relevant.

### Calling Graph
A graph of invocation or operational dependencies among procedures, tools, or components. It describes *who calls whom*; it does not alone establish transfer semantics.

### Differential Tree
A structured representation of changes, mismatches, or behavior deltas between source and target states, methods, or executions. Useful for locating adaptation work; differences are not necessarily errors.

### Structural Alignment
A proposed correspondence between source and target roles, interfaces, constraints, or substructures. Similarity and alignment are hypotheses to verify against target semantics.

### Localization Score
A ranking signal for candidate methods or method fragments. It may combine compatibility, evidence, graph distance, constraints, and cost. A high score does not substitute for independent validation.

### Method Compatibility
A conditional judgment that two methods or interfaces can interact without violating specified obligations. Compatibility must distinguish syntactic, semantic, state, and safety dimensions.

---

## 5. Directional Transfer, Search, and Strategy

### Directional Method Transfer (DMT)
Use of successful method patterns as *conditional directional evidence* for discovering or adapting methods in unfamiliar contexts. It guides search but does not guarantee convergence or success. **See:** [SPEC-004](specifications/SPEC-004-Directional-Method-Transfer.md).

### Method Attractor
A representation of desirable structural properties associated with prior successful methods or states, including scope, exclusions, and evidence. It is a heuristic target or region, **not necessarily** a dynamical-system attractor with a mathematical convergence proof.

### Directional Transfer Residual (DTR)
The mismatch between a current candidate and a conditionally relevant method attractor, considering structural features, preconditions, constraints, uncertainty, and counterevidence. DTR is distinct from the three-part MTR taxonomy but may inform it.

### Directional Scoring
A heuristic or learned evaluation of candidate adaptations according to evidence-backed progress toward relevant structural properties, while enforcing hard constraints. It must not assume every intermediate step improves the score.

### Non-monotonic Search
Exploration that may temporarily move away from a goal or attractor to reach a better eventual solution. This is particularly relevant in adversarial games, robot recovery, and constrained optimization.

### Constrained Delta Evolution (CDE)
A related SI research framework for generating and evaluating constrained state or structural changes, potentially including evolving constraints and search policies. MET uses CDE as a proposed search/evolution interface; the full CDE theory is not redefined here.

### Delta
A state, structure, method, or policy change relative to a specified reference. Delta identity and path provenance matter; identical-looking edits may have different effects in different states.

### Path Memory
Recorded sequence and context of attempted transformations, used to avoid invalid repetition, detect loops, and support reproducibility. Path memory does not imply that all repeated states are forbidden.

### Strategy
A policy for selecting, sequencing, combining, adapting, or abandoning methods under a goal, constraints, and evidence. A strategy is not merely a single method execution.

### Strategy MTU
A proposed MTU whose transformation operates on *method selection or search policy* rather than directly on the original task state. Strategy MTUs require validation at the policy and downstream task levels.

### Strategy Learning
Improvement in choosing and revising methods or search directions across tasks, supported by held-out evaluation. A strong single-game result is not sufficient to demonstrate strategy learning.

### Search Budget
Explicit limits on compute, time, tool calls, samples, simulation, human intervention, or other resources. Fair comparisons should account for total budget, including validation and memory maintenance.

---

## 6. Failure, Negative Knowledge, and Reactivation

### Negative Knowledge
Evidence that a method, transformation, or strategy failed or is inapplicable *under specified conditions*. It includes counterexamples, violated assumptions, unsafe states, and validated impossibility claims, with distinct confidence levels.

### Negative Knowledge Record (NKR)
A versioned record describing a failed or rejected candidate, its context, evidence, reason, scope, known limitations, and conditions for reconsideration. **See:** [EXT-003](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md).

### No Branch
A search branch excluded or closed under an explicitly recorded reason and scope. It may mean proven infeasibility, unsafe operation, heuristic pruning, or resource exhaustion; these meanings **must not be conflated**.

### Observed Failure
A method did not meet acceptance criteria in one or more observed trials. This supports a scoped empirical claim, not universal impossibility.

### Proven Infeasibility
An infeasibility conclusion backed by a valid proof or sound solver certificate for the stated model and assumptions. It does not automatically extend to changed models or constraints.

### Heuristic Pruning
A decision to stop exploring a branch based on a heuristic or budget policy, without proof of impossibility. Such branches should remain distinguishable from proven exclusions.

### Reactivation
Conditional reopening of a previously excluded or failed branch when relevant state, constraints, tools, evidence, or method versions change. Reactivation does not waive safety checks or independent validation.

### Counterexample
A concrete case violating a claimed invariant, applicability statement, or expected outcome. Counterexamples must include sufficient context to determine which claim they refute.

### Negative Transfer
A transfer attempt that degrades performance, safety, reliability, or cost-adjusted utility relative to an appropriate baseline. Negative transfer should be reported, not filtered out of aggregate results.

### Action Closure
A context-scoped property of an action set and state region concerning whether permitted transitions remain within acceptable states or support recovery. **Safety closure** and **recoverability** are distinct; a robot falling does not by itself establish a terminal No Branch.

### Recoverability Region
A set of states from which an acceptable recovery policy is available under specified dynamics, resources, and constraints. A region estimated by simulation must not be described as formally proven without appropriate evidence.

---

## 7. Learning Loops, Persistence, and Relay

### Method Learning Loop (MLL)
The proposed cycle: **Observe/Question & Specify → Localize/Retrieve → Bridge/Generate → Execute/Validate → Consolidate/Relay**. Each stage must preserve assumptions, provenance, unresolved residuals, and evidence. **See:** [SPEC-005](specifications/SPEC-005-Method-Learning-Loop.md).

### Observe / Question & Specify
Capture a task, outcome, failure, or unresolved question and convert it into an explicit goal and testable obligations. A proposed question is not yet evidence of a useful method.

### Localize / Retrieve
Identify candidate methods and relevant structures. Retrieval must not be counted as successful transfer before target-specific checks.

### Bridge / Generate
Propose modifications, compositions, or new methods to address recorded residuals. Candidate generation does not imply validity.

### Execute / Validate
Run the method or analyze it with an independent oracle or acceptance procedure appropriate to the domain. Execution traces and self-reported success are insufficient by themselves.

### Consolidate / Relay
Promote evidence-supported assets to a versioned repository and, when appropriate, transmit them with limitations and provenance to another context or agent.

### Learning Ledger
An append-only or auditable history of task observations, candidate generation, method versions, residuals, decisions, validations, failures, promotions, and relay events. A ledger records learning *events*; it does not alone establish learning *benefit*.

### Evidence-Scoped Promotion
Advancing a method candidate to a more trusted state only within the conditions supported by recorded evidence. Promotion is reversible or supersedable when new counterevidence appears.

### Method Registry / Repository
A searchable collection of MTUs and related assets, with versions, provenance, constraints, and evidence. Repository growth is a storage metric, not a learning-performance metric.

### Relay Package
A portable bundle containing method representations, assumptions, residuals, validation evidence, negative knowledge, provenance, version identifiers, and recipient obligations.

### Collective Method Relay (CMR)
Transfer of method assets among agents or teams with recipient-side compatibility checks, independent validation, and potential relay-back of improvements. It is not simply sharing answers or prompts. **See:** [EXT-005](extensions/EXT-005-Collective-Method-Relay.md).

### Recipient-side Validation
Independent checking by the receiving agent or environment that a relayed method is applicable and satisfies local acceptance and safety conditions. Sender evidence informs, but does not replace, recipient checks.

### Relay-back
Returning adaptations, failures, counterexamples, or improved method versions to a shared method ecosystem, with evidence and attribution.

### Provenance
Traceable information about a method’s origin, authorship, source tasks, transformations, tools, datasets, versions, and validation history. Provenance supports auditing but does not itself establish truth.

### Versioned Evidence
Evidence bound to the exact method, evaluator, environment, task, and relevant dependencies used in validation. Changing any of these may invalidate prior conclusions.

### Collective Learning
Learning in which multiple participants contribute and benefit from shared experiences or structures. MET investigates a specific candidate mechanism—method-level relay—without claiming that all collective learning requires MTUs.

---

## 8. Validation, Conformance, and Evidence

### Specification Conformance
Satisfaction of a proposed schema, protocol, or behavioral contract. Conformance alone does not imply task correctness, transfer benefit, or autonomous learning.

### Independent Validation
Evaluation performed using criteria or evidence sufficiently separated from the method generator to reduce self-confirmation and leakage. Independence is a design property to document, not merely a label.

### Validation Oracle
A test, theorem prover, simulator, formal specification, trusted measurement, or qualified external evaluator used to judge outcomes. Oracle assumptions and failure modes must be documented.

### Evidence Ladder
A sequence of increasingly demanding claims and associated evidence. In this repository, distinguish **structural/schema conformance**, **local task acceptance**, **held-out transfer effectiveness**, **persistent future learning improvement**, and **autonomous method-evolution improvement**. Some documents use V0–V4 and SPEC-006 may use a more granular V0–V5 framing; always cite the governing SPEC’s exact levels rather than assuming numbers have identical meanings across drafts.

### Task Success
Satisfaction of acceptance criteria for a particular target instance. Task success does not show that a source method was causally useful.

### Transfer Success
Demonstrated benefit of a transferred method or method component on target tasks under a specified protocol, with leakage and baseline concerns addressed.

### Persistent Method Learning
Sustained improvement in acquiring or adapting methods on *future, held-out tasks*, attributable to retained method experience rather than extra compute, hidden examples, or evaluator leakage.

### Autonomous Method Evolution (AME)
Proposed capability to discover method gaps, formulate questions, generate candidate method changes, validate them, revise learning policies, and retain evidence under bounded governance. It is a research objective, not an established system capability. **See:** [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md).

### Method-Learning-Policy Evolution
Modification of the policy for *how to discover, select, test, or retain methods*. It is distinct from adapting a method to one task and requires separate longitudinal evidence.

### Baseline
A comparator intended to isolate the incremental contribution of MET. Relevant baselines include LLM-only, LLM with retrieval, LLM with tools/testing, structured memory, and strong domain-specific algorithms.

### Ablation
An experiment removing or modifying a MET component while keeping other conditions controlled, to estimate that component’s contribution.

### Held-out Task
A task excluded from the method-construction and tuning process according to a documented split. Related-task leakage and repeated evaluation can compromise the holdout.

### Cross-domain Transfer
Application of a method across meaningfully different task domains, with the degree of difference and target validation specified. Shared vocabulary alone does not establish cross-domain transfer.

### Cost-adjusted Benefit
Performance gain evaluated relative to total resource consumption, including generation, retrieval, adaptation, execution, verification, maintenance, and relay.

### Calibration
Agreement between a system’s reported confidence or applicability estimate and observed outcomes. Useful method ranking should not be mistaken for calibrated uncertainty without measurement.

### Reproducibility
Ability to repeat a result under documented inputs, versions, seeds, environments, evaluation protocols, and budgets. Deterministic repetition and statistical replication are related but different goals.

### Claim–Evidence Registry
A structured index mapping each claim to evidence, status, assumptions, counterexamples, and outstanding tests. Proposed claims must remain explicitly labeled as hypotheses.

### Conformance Profile
A declared subset of proposed requirements implemented and tested by a system. A profile must identify omissions and unsupported capabilities rather than imply complete MET conformance.

### Spec-First / Conformance-Before-Runtime
Research-engineering discipline of defining interfaces, obligations, and testable requirements before treating a runtime demonstration as validation. It does not prohibit prototyping; it prohibits confusing prototype behavior with validated conformance.

### Validation-Before-Expansion
Principle of testing narrowly scoped claims and failure modes before extending them to broader domains or stronger autonomy claims.

---

## 9. Three Levels of Method Learning

| Level | Name | Central question | Evidence boundary |
|---|---|---|---|
| **1** | Compositional Method Learning | Can known methods be retrieved, composed, and adapted to nearby tasks? | Target correctness and held-out transfer against strong baselines |
| **2** | Exploratory / Directional Method Learning | Can structural residuals, attractors, and search discover non-obvious adaptations? | Incremental gains over strong search, planning, and domain methods |
| **3** | Autonomous Method Evolution | Can a system improve how it discovers, validates, and retains methods? | Longitudinal, held-out improvement under bounded, independent governance |

These are **research levels**, not a universal taxonomy of intelligence or a claim that progression is inevitable. Level 3 is not required to test Levels 1–2. “Autonomy” is not evidence of consciousness.

---

## 10. Cross-domain Terms Used in MET Cases

| Term | MET-specific use | Important distinction |
|---|---|---|
| **AI Coding Method Transfer** | Transfer of code-change procedures across software tasks | Passing tests on one repository is not proof of reusable method learning |
| **Idempotency** | Repeated operations produce the intended equivalent effect under defined semantics | Not identical to executing exactly once |
| **Cancellation Safety** | An asynchronous operation handles cancellation without violating obligations | Cancellation requests can race with completion |
| **Robot Recovery** | Learning and transfer of action policies that restore acceptable states | A failed trial is not necessarily an unrecoverable state |
| **Chess Success Pattern** | A conditional strategic structure guiding search | Not a fixed board arrangement or guaranteed winning plan |
| **Adversarial Response** | Opponent or environment actions that may invalidate a proposed strategy | One-sided search can misstate transfer benefit |
| **Boundary Condition Transfer** | Adaptation of a physical solution method when supports or constraints change | Shared differential equations do not imply identical solutions |
| **Euler–Bernoulli Beam Model** | A classical model used to test transfer under changed supports | Valid only within its modeling assumptions |
| **Propped Cantilever** | A cantilever with an additional support, used as a harder structural transfer case | May require compatibility conditions and statically indeterminate analysis |
| **Scheduling Method Relay** | Transfer of constraint-handling and optimization methods between instances or agents | Reusing a schedule is not the same as reusing a scheduling method |
| **Feasibility** | Satisfaction of all specified hard constraints | Feasible does not mean optimal |
| **Optimality Certificate** | Evidence that a solution is optimal for a stated model | Solver timeout does not establish optimality or infeasibility |

---

## 11. Acronym Index

| Acronym | Expansion | Primary reference |
|---|---|---|
| **MET** | Method Evolution and Transfer | [MET-001](research/MET-001-From-Parameter-to-Method-Learning.md) |
| **MTU** | Method Transfer Unit | [SPEC-001](specifications/SPEC-001-Method-Transfer-Unit-IR.md) |
| **MTU-IR** | Method Transfer Unit Intermediate Representation | [SPEC-001](specifications/SPEC-001-Method-Transfer-Unit-IR.md) |
| **MTR** | Method Transfer Residual | [SPEC-002](specifications/SPEC-002-Method-Transfer-Residual.md) |
| **MRG** | Method Relation Graph | [SPEC-003](specifications/SPEC-003-Method-Relation-and-Localization.md) |
| **UTN** | Universal Topological Network | [MET-004](research/MET-004-Structural-Method-Localization.md) |
| **DMT** | Directional Method Transfer | [SPEC-004](specifications/SPEC-004-Directional-Method-Transfer.md) |
| **DTR** | Directional Transfer Residual | [MET-007](research/MET-007-Directional-Method-Transfer.md) |
| **CDE** | Constrained Delta Evolution | [MET-007](research/MET-007-Directional-Method-Transfer.md) |
| **MLL** | Method Learning Loop | [SPEC-005](specifications/SPEC-005-Method-Learning-Loop.md) |
| **AMS** | Adaptive Method Segmentation | [EXT-002](extensions/EXT-002-Adaptive-Method-Segmentation.md) |
| **NKR** | Negative Knowledge Record | [EXT-003](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md) |
| **CMR** | Collective Method Relay | [EXT-005](extensions/EXT-005-Collective-Method-Relay.md) |
| **AME** | Autonomous Method Evolution | [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md) |
| **AQSI** | Autonomous Questioning Structural Intelligence | [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md) |
| **SIF** | Structural Intelligence Framework | [README](README.md) |
| **OCSRE** | Object-Centric Structural Reasoning and Evolution | [README](README.md) |
| **UIERU** | Universal Intelligence Evolution and Relay Unit | [README](README.md) |
| **SSICR** | Strategic Structural Intelligence and Competitive UIRTU Relay | [EXT-004](extensions/EXT-004-Method-Attractors-and-Strategy.md) |

---

## 12. Disambiguation Rules: Terms That Must Not Be Collapsed

1. **Method ≠ method instance ≠ task answer.** A successful output does not establish a reusable transformation.
2. **Implicit capability ≠ faithful explicit extraction.** Explanations may be plausible without being causally faithful.
3. **Schema conformance ≠ semantic correctness.** A valid MTU-IR can encode an incorrect method.
4. **Localization ≠ applicability.** Retrieving a candidate does not establish its preconditions.
5. **MTR ≠ DTR.** MTR enumerates transfer obligations; DTR expresses direction-relative mismatch or guidance.
6. **Attractor ≠ convergence guarantee.** A success pattern may guide exploration without guaranteeing a solution.
7. **Observed failure ≠ proven impossibility.** Distinguish trial failures, budget limits, heuristic pruning, and certificates.
8. **No Branch ≠ permanent exclusion.** Scope and reactivation conditions matter.
9. **Validation evidence ≠ independent validation.** Self-generated tests may be correlated with the generator.
10. **Task success ≠ transfer success ≠ persistent learning delta.** Each requires stronger evidence.
11. **Relay ≠ acceptance.** The recipient must revalidate applicability and safety.
12. **Autonomous method generation ≠ autonomous method-learning improvement.** Quantity of proposals is not longitudinal gain.
13. **Method learning ≠ consciousness.** MET does not settle subjective experience or self-awareness.
14. **More memory ≠ better learning.** Storage growth can add cost, contamination, or negative transfer.
15. **Feasibility ≠ optimality.** Both require separately stated criteria in scheduling and engineering cases.

---

## 13. Document and Figure Crosswalk

| Topic | Research / SPEC | Case / Extension | Figure |
|---|---|---|---|
| Overall MET architecture | [MET-001](research/MET-001-From-Parameter-to-Method-Learning.md) | [EXT-001](extensions/EXT-001-LLM-Latent-Method-Intelligence.md) | [Fig-001](figures/Fig-001-MET-Grand-Architecture.png) |
| Parameter versus method learning | [MET-005](research/MET-005-LLM-and-Implicit-Method-Intelligence.md) | [EXT-001](extensions/EXT-001-LLM-Latent-Method-Intelligence.md) | [Fig-002](figures/Fig-002-From-Parameter-to-Method-Learning.png) |
| MTU and slicing | [MET-002](research/MET-002-Method-Transfer-Units-and-Slicing.md), [SPEC-001](specifications/SPEC-001-Method-Transfer-Unit-IR.md) | [EXT-002](extensions/EXT-002-Adaptive-Method-Segmentation.md) | [Fig-003](figures/Fig-003-Method-Transfer-Unit-and-Slicing.png) |
| MTR | [MET-003](research/MET-003-Method-Transfer-Residual.md), [SPEC-002](specifications/SPEC-002-Method-Transfer-Residual.md) | [CASE-004](cases/CASE-004-Beam-Boundary-Condition-Transfer.md) | [Fig-004](figures/Fig-004-Method-Transfer-Residual.png) |
| Localization | [MET-004](research/MET-004-Structural-Method-Localization.md), [SPEC-003](specifications/SPEC-003-Method-Relation-and-Localization.md) | [CASE-001](cases/CASE-001-AI-Coding-Method-Transfer.md) | [Fig-005](figures/Fig-005-Structural-Method-Localization.png) |
| Directional transfer | [MET-007](research/MET-007-Directional-Method-Transfer.md), [SPEC-004](specifications/SPEC-004-Directional-Method-Transfer.md) | [CASE-003](cases/CASE-003-Chess-and-Success-Attractors.md), [EXT-004](extensions/EXT-004-Method-Attractors-and-Strategy.md) | [Fig-006](figures/Fig-006-Directional-Method-Transfer.png) |
| Learning loop | [MET-008](research/MET-008-Method-Learning-Loop-and-Relay.md), [SPEC-005](specifications/SPEC-005-Method-Learning-Loop.md) | [CASE-005](cases/CASE-005-Scheduling-Method-Relay.md) | [Fig-007](figures/Fig-007-Method-Learning-Loop.png) |
| Negative knowledge | [SPEC-005](specifications/SPEC-005-Method-Learning-Loop.md) | [EXT-003](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md) | [Fig-008](figures/Fig-008-Negative-Knowledge-and-Reactivation.png) |
| Collective relay | [MET-008](research/MET-008-Method-Learning-Loop-and-Relay.md) | [EXT-005](extensions/EXT-005-Collective-Method-Relay.md) | [Fig-009](figures/Fig-009-Collective-Method-Relay.png) |
| Three learning levels | [MET-006](research/MET-006-Three-Levels-of-Method-Learning.md) | [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md) | [Fig-010](figures/Fig-010-Three-Levels-of-Method-Learning.png) |
| Validation and conformance | [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md) | All five CASE studies | — |

**Repository layout note:** This file assumes the intended publication layout: `research/`, `specifications/`, `cases/`, `extensions/`, and `figures/`. The downloadable source documents may initially be stored as flat files; move them into the corresponding directories before publishing to make these links resolve.

---

## 14. Open Terminology Questions

The following are deliberately unresolved and should not be silently treated as settled definitions:

- What is the minimal MTU-IR that remains useful across software, robotics, physical modeling, games, and scheduling?
- How can causal faithfulness of an LLM-extracted method be assessed beyond behavioral agreement?
- Which parts of applicability, transformation, and validation residuals admit reliable quantitative metrics?
- Under what conditions does a Method Attractor provide predictive value beyond ordinary heuristic search?
- Can method segmentation boundaries be learned without excessive search or maintenance overhead?
- What evidence supports safe generalization of a Negative Knowledge Record beyond its original context?
- Which recipient-side checks are indispensable for secure, useful cross-agent Relay?
- What longitudinal study would distinguish persistent method learning from larger context windows, retrieval, extra compute, or task contamination?
- Can a method-learning policy improve while the underlying generator remains fixed?
- Which formal guarantees, if any, can be established for bounded CDE-based method evolution?

These questions are research opportunities, not omissions to hide. See [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md), [TESTABLE-HYPOTHESES.md](TESTABLE-HYPOTHESES.md), and [VALIDATION-ROADMAP.md](VALIDATION-ROADMAP.md) when those repository-wide documents are available.

---

## 15. Maintenance and Citation Guidance

- Prefer the **first explicit definition** in this glossary for consistent language across repository navigation files.
- For schema fields, event names, normative identifiers, and test fixtures, defer to the relevant `SPEC-00x` document and record any discrepancy as an explicit leftover.
- For research claims, cite the originating `MET-00x`, `CASE-00x`, or `EXT-00x` document and distinguish proposed from validated mechanisms.
- When a term changes, update this glossary, affected crosswalks, figure labels, and the changelog together.
- Do not assign a maturity or evidence status based solely on inclusion in this glossary.

**Suggested citation:** Sizhe Tan & GPT-Obot (2026). *MET — Method Evolution and Transfer: Glossary and Terminology Contract*, v0.1.0. Research repository companion document.

**License intent:** Apache-2.0, subject to the repository's final `LICENSE` file.
