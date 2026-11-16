# MET-001 — From Parameter Learning to Method Learning

**MET — Method Evolution and Transfer**  
**A Structural Foundation for AI Method Learning**  
**Research Relay Piece | v0.1.0 | 2026-11-15**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research proposal; conceptual architecture and testable hypotheses, not a validated learning system  
**License:** Apache-2.0 (proposed repository license)

---

## Abstract

Contemporary artificial intelligence has achieved substantial capabilities through parameter optimization, large-scale pretraining, reinforcement learning, and inference-time computation. Yet the practical question of how an intelligent system can *retain, inspect, adapt, and relay a useful method* remains only partially addressed by parameter changes alone. This paper introduces **Method Evolution and Transfer (MET)** as a proposed structural research framework for studying that question. MET treats problem-solving experience as a potential source of explicit, evidence-bearing **Method Transfer Units (MTUs)**, their applicability and transformation gaps as **Method Transfer Residuals (MTRs)**, and their relationships as a navigable method structure. It proposes a verified loop in which methods are extracted or generated, localized, adapted, independently tested, consolidated, and made available for subsequent transfer.

MET does **not** assert that parameter learning lacks methods, that explicit method repositories are novel in themselves, or that a method library necessarily constitutes learning. Rather, it investigates whether an integrated representation–localization–transfer–validation process can produce *measurable gains on previously unseen tasks* beyond strong baselines, including LLMs with retrieval, tools, and testing. The initial strategy is deliberately conservative: low-uncertainty, independently verifiable tasks first; open-ended method discovery and autonomous evolution only as later, evidence-dependent extensions. This document defines the problem, the conceptual distinctions, the core research claims, the architecture, and a staged validation program for the MET Relay Piece.

**Keywords:** method learning; parameter learning; method transfer; structural intelligence; residual learning; skill abstraction; method localization; directional transfer; LLM; continual learning; verifiable adaptation; collective relay.

---

![Fig-001 — MET Grand Architecture](../figures/Fig-001-MET-Grand-Architecture.png)

*Figure 001. Proposed MET architecture: conditional method representation, residual-aware localization, validation, and evidence-carrying relay.*

---

## 1. Research Motivation

### 1.1 The missing engineering handle

An AI system may solve a difficult problem today and solve a related problem tomorrow. This observation does not by itself reveal whether it has formed a reusable method, retained a task-specific solution, relied on pretraining, performed fresh search, or merely matched a familiar pattern. These possibilities matter when we ask the engineering question:

> Can a successful problem-solving experience be turned into an identifiable, testable, reusable, and transferable method whose subsequent contribution can be measured?

The proposed MET research program begins with this question rather than with a claim about a new model architecture.

The immediate motivation is not to replace neural learning. It is to investigate whether an additional **explicit method layer** can make some learned or inferred capabilities more persistent, localizable, governable, and portable across tasks and agents.

### 1.2 Parameter learning is not the opposite of method learning

Let a parameterized system be represented by a policy or predictor $f_{\theta}$, where $\theta$ denotes learned parameters. Parameter learning changes $\theta$ to improve performance. This process may learn abstractions, skills, plans, algorithms, and strategies. Accordingly, **parameter learning can already be method learning in a behavioral or representational sense**.

MET therefore uses a narrower operational distinction:

- **Implicit method capability:** useful procedural regularities expressed in a model's behavior, internal state, parameters, or transient context, whether or not a human-readable method representation exists.
- **Explicit method artifact:** a separately addressable representation of a procedure, strategy, transformation, or policy, accompanied by conditions, relations, and evidence that support its use or adaptation.
- **Verified method learning:** an observed process in which accumulating or evolving such artifacts improves later performance on held-out tasks, after accounting for computation, retrieval, validation, and maintenance costs.

The distinction concerns **representation, persistence, interfaces, and evidence**, not a false dichotomy between neural and symbolic intelligence.

### 1.3 Why now?

LLMs can often propose plans, synthesize programs, explain transformations, generate candidate abstractions, and adapt solutions in context. These capabilities make them useful *suppliers of method candidates*. At the same time, their outputs can be incorrect, overgeneralized, or sensitive to context. MET proposes to combine such generative capacity with explicit structural localization and independent validation, rather than treating fluent explanation as proof of method correctness.

## 2. The MET Thesis and Its Limits

**Central research thesis.** AI method learning may be advanced by converting implicit and explicit problem-solving experience into structured, evidence-bearing, transferable, and evolvable method units, then validating their contribution through repeated use on new tasks.

This thesis is decomposed into five hypotheses:

**H1 — Representability.** A useful subset of task-solving experience can be expressed as MTUs with sufficiently precise goals, entry conditions, transformations, invariants, relationships, and evidence to support reuse.

**H2 — Localizability.** Structural indices and relation-aware retrieval can identify applicable methods or relevant fragments more effectively than unstructured similarity alone for at least some task families.

**H3 — Residual-guided transfer.** Explicitly identifying applicability, transformation, and validation residuals can improve method adaptation and reduce inappropriate transfer.

**H4 — Directional transfer.** Previously verified successful patterns can guide search in unfamiliar states, provided reachability, adversarial responses, and long-horizon consequences are considered.

**H5 — Verified accumulation.** Persisting validated method changes and failures can improve future held-out performance, beyond the gains obtainable by simply increasing context length, test budgets, or search effort.

None of these hypotheses is established by this document. Each requires operational definitions, baseline comparisons, and experiments. H5 is especially demanding: a running feedback loop is not evidence of cumulative learning unless its retained experience causally improves subsequent performance.

---

![Fig-002 — From Parameter to Method Learning](../figures/Fig-002-From-Parameter-to-Method-Learning.png)

*Figure 002. Parameter learning and explicit method learning as complementary sources and carriers of procedural competence.*

---

## 3. Method Transfer Units: What Is Being Learned?

### 3.1 A provisional MTU representation

For research purposes, a Method Transfer Unit may be represented as:

$$
M=(G,S,P,T,R,\Delta,I,E)
$$

where:

| Symbol | Field | Intended meaning |
|---|---|---|
| $G$ | Goal | Task objective or desired outcome |
| $S$ | State | Relevant context, state variables, or state abstraction |
| $P$ | Preconditions | Applicability and initiation conditions |
| $T$ | Transformation | Program, policy, procedure, search rule, or structured operation |
| $R$ | Relations | Dependencies, composition, substitution, refinement, and transfer links |
| $\Delta$ | Residual | Known or estimated gaps, mismatches, and unresolved conditions |
| $I$ | Invariants | Constraints that must remain satisfied |
| $E$ | Evidence | Tests, provenance, outcomes, confidence qualifications, and version history |

This tuple is **a conceptual starting point**, not a finalized schema. Some fields may be unknown or only partially observable. Unknown values must be marked explicitly rather than silently filled with plausible guesses. The executable and serialization contracts belong to `SPEC-001-Method-Transfer-Unit-IR.md`.

An MTU may encapsulate a deterministic program, a stochastic policy, a parameterized controller, a search heuristic, a human-authored procedure, or a composite of other MTUs. The method interface and the implementation mechanism need not be identical.

### 3.2 Three distinct forms of slicing

A useful lesson from robotics is that “slicing” is not restricted to dividing an observed trajectory into consecutive video frames:

1. **Execution slicing:** segment a procedure or trajectory into reusable actions or stages.
2. **State–constraint slicing:** segment according to meaningful changes in contact conditions, feasibility, invariants, or controllability.
3. **Learning slicing:** preserve transitions between method versions, including failures, revisions, evidence, and changed assumptions.

For example, a robot learning to recover from the floor might use parameterized low-level controllers while the explicit method layer represents “roll into support,” “establish a stable contact configuration,” and “transition to standing.” A separate learning slice records *why* an earlier attempt failed and what modification improved the result.

**Adaptive Method Segmentation** is a later hypothesis: the system may learn where method boundaries should lie. Over-segmentation can increase switching and interface costs; under-segmentation can prevent reuse. Segmentation quality must therefore be evaluated, not presumed.

## 4. Method Transfer Residual: What Prevents Reuse?

Similarity between two tasks is not sufficient to establish transferability. A familiar method can fail because its assumptions, execution dynamics, boundary conditions, or success tests differ.

MET proposes **Method Transfer Residual (MTR)** as an explicit record of such differences, provisionally divided into:

- **Applicability residual:** Which preconditions or environmental assumptions do not match?
- **Transformation residual:** Which steps, parameters, interfaces, or structural relationships require change?
- **Validation residual:** Which claims remain untested, uncertain, or contradicted by evidence?

Residuals may be categorical, symbolic, numerical, or probabilistic. Their meaning and units must be declared. A residual is not automatically a scalar distance and cannot always be reduced by a locally greedy action.

A successful transfer attempt should produce more than a working output: it should update the method's applicability envelope, record the modifications made, identify surviving invariants, and preserve the evidence used to judge success.

**Negative knowledge matters.** A failed branch may record a genuine infeasibility result, a safety exclusion, or merely an unsuccessful attempt under a limited search budget. These must not be conflated. A “No Branch” entry should retain its assumptions and evidence and permit **reactivation** when constraints, tools, objectives, or available methods change. A robot's fall, for example, is not necessarily a terminal failure if a recovery policy exists.

## 5. Structural Localization and Method Relations

A method repository becomes more useful when a new task can locate *which method, fragment, relation, or missing condition* matters. MET proposes a structural localization layer with complementary roles:

- **UTN-oriented alignment:** candidate semantic, type, name, and role correspondences across tasks and methods.
- **Method Relation Graph (MRG):** typed, evidence-bearing links such as `calls`, `depends-on`, `refines`, `substitutes`, `generalizes`, `contradicts`, and `transfers-to`.
- **Calling Graph:** execution and dependency relationships, especially useful in program and workflow adaptation.
- **Differential trees / variable-size structural indices:** localization of changed substructures, alternative decompositions, and candidate modification sites.
- **Scoring and weak evidence:** ranking plausible matches while keeping uncertainty visible.

The architecture should not presume that every method requires every index. The minimal implementation can begin with a compact MTU registry, simple typed relations, and a small set of retrieval rules. More elaborate localization mechanisms should be introduced only when they produce measurable gains.

## 6. Directional Method Transfer: Learning Where to Search

A chess player regularly faces positions not previously encountered in exactly the same form. Nevertheless, known strategic patterns, tactical motifs, and favorable structural conditions can guide candidate moves. A robot may similarly aim for stable support configurations rather than replaying an identical recorded trajectory.

MET proposes **Directional Method Transfer (DMT)** to investigate whether validated patterns can serve as *directional evidence* for unfamiliar problems.

Let $\mathcal{A}=\{P_1,\ldots,P_k\}$ be candidate favorable patterns or **method attractor references**. The term *attractor* is heuristic here and does not assert a dynamical-systems attractor. For a current state $s$, action $a$, and candidate target pattern $P$, a provisional score may combine:

$$
Q(s,a,P)=w_1 V(s')-w_2 R(s',P)+w_3 F(s')-w_4 C(a),
$$

where $s'$ is a candidate successor, $V$ is task value, $R$ is structural residual, $F$ estimates future feasibility or freedom of action, and $C$ captures risk and cost. This expression is illustrative, not a universal objective; dimensions and weights require calibration.

Crucially, **good transfer need not monotonically reduce residual**. A chess sacrifice or robot's preparatory lowering of its center of mass may temporarily move away from a superficial target while improving long-horizon outcomes. DMT must therefore accommodate multi-step lookahead, opponents or disturbances, reachability, and strategic reversals.

This motivates a distinction between **learning a method** and **learning which method direction to explore**. Their interaction is a central research question for `MET-007-Directional-Method-Transfer.md`.

## 7. The Role of LLMs: Implicit Method Prior, Not Validation Oracle

A pretrained LLM may exhibit broad procedural knowledge without exposing an explicit, stable internal method library. MET can use such behavior as an **implicit method prior** and as a source of candidate procedures. This does not require claims about consciousness or direct access to the model's internal representations.

Potential LLM contributions include:

1. Extracting candidate MTUs from examples, explanations, code, and traces.
2. Suggesting correspondences between source and target task structures.
3. Generating transfer adaptations and alternative method decompositions.
4. Proposing counterexamples, tests, and candidate failure explanations.
5. Summarizing verified evidence into reusable method records.

An LLM may also act as a strong baseline, fallback solver, or search component. But **LLM self-assessment is not independent validation**. MET should use executable tests, formal checks where feasible, environment feedback, measured outcomes, or independent domain constraints to verify consequential claims.

The proposed hybrid relationship is:

**LLM candidate generation → structural localization → residual-guided adaptation → independent validation → persistent method record.**

This loop can be investigated without updating the LLM's pretrained weights. In-context adaptation, persistent external memory, and parameter updates must be reported separately.

## 8. Three Research Levels

### Level I — Compositional and incremental method learning

Reuse, adapt, and combine known methods in low-uncertainty settings: API changes, interface migration, data transformation, test repair, and bounded workflow modifications. This is the preferred initial research level.

### Level II — Exploratory and non-obvious transfer

Investigate transfers where the relationship is structural rather than superficial: changed mechanical boundary conditions, unfamiliar robot states, strategic chess patterns, or scheduling constraints. Methods may require substantial transformation and search.

### Level III — Autonomous method evolution

Explore self-generated questions, learned method segmentation, strategy revision, persistent failure analysis, cross-agent relay, and evolving method representations. AQSI, CDE, OCSRE, and SCI-CON-related functional interfaces may be relevant, but **consciousness is not an engineering prerequisite**, and autonomous recursive self-improvement is not claimed as an existing MET capability.

The levels are research scopes, not a guaranteed developmental sequence or a hierarchy of intrinsic intelligence.

## 9. A Verified Method Learning Loop

The proposed operating loop is:

1. **Observe / Question:** identify a task, an example, a failure, or an opportunity for transfer.
2. **Localize / Retrieve:** find relevant MTUs, relations, patterns, and unresolved assumptions.
3. **Bridge / Generate:** propose adaptations, compositions, new segments, or exploratory directions.
4. **Execute / Validate:** evaluate against independent tests, constraints, and held-out cases.
5. **Consolidate / Relay:** version validated changes, preserve negative evidence, and make eligible units available for later reuse.

Every stage should emit an **Explicit Leftover**: unknown assumptions, unsupported claims, unverified branches, or missing evidence. The ledger should distinguish `proposed`, `tested`, `validated-in-scope`, `failed-under-conditions`, `superseded`, and `reactivation-candidate` states.

**A repository that grows is not necessarily a system that learns.** Evidence of method learning requires measurable improvements attributable to retained experience on genuinely new tasks. A suitable outcome vector is:

$$
\mathcal{M}=(\text{success},\text{quality},\text{cost},\text{latency},\text{transfer},\text{retention},\text{negative-transfer}).
$$

No single metric is sufficient. A higher success rate that requires vastly greater compute or repeated hidden retries may not represent a useful gain.

## 10. First Engineering Target: Low-Hanging Fruit First

The initial MET prototype should avoid attempting a general autonomous agent. A minimal configuration contains:

- **MTU Registry:** versioned method artifacts with provenance and scope.
- **Method Index:** simple retrieval and typed relations.
- **Transfer Adapter:** LLM-assisted or rule-based candidate modifications.
- **Validation Engine:** independent tests and conformance checks.
- **Learning Ledger:** successes, failures, residuals, and retained evidence.

**Recommended first domain: AI coding interface adaptation.** Consider a source method implementing a synchronous operation and a target task requiring asynchronous behavior, cancellation, or duplicate-request handling. The transfer system must identify changed contracts, modify the method, and pass independent tests. This is a useful setting because inputs, interfaces, failure conditions, and outputs can be specified and checked.

### Required baseline comparisons

- **B0:** LLM alone under a controlled inference budget.
- **B1:** LLM with retrieval or exemplars but no structured MET residuals.
- **B2:** LLM with tools, tests, and iterative repair.
- **B3:** LLM with a conventional reusable skill or code library.
- **M:** matched-budget MET with explicit MTU, residual, and evidence management.

The baseline set matters: retrieval, hierarchical skills, and reusable program libraries are established ideas. MET must demonstrate the incremental value of its *specific combination and contracts*, not merely the benefit of remembering a successful solution.

### Experimental safeguards

Use task-family splits and held-out variants; record the source and timing of every method artifact; prevent test leakage; cap and report total model calls, tokens, tool invocations, wall time, and validation effort; evaluate failure and negative transfer; and perform ablations of MTU structure, residual tracking, and relation-aware retrieval. Pre-register decision criteria when practical.

An early positive result would be a statistically credible, reproducible improvement on held-out adaptations at a comparable resource budget. An early negative result would still be valuable if it identifies which proposed structure adds no benefit.

## 11. Relationship to Existing Research

MET stands on substantial prior work and should be evaluated in that context.

**Hierarchical reinforcement learning and options.** Temporally extended actions, initiation sets, policies, and termination conditions provide a mature foundation for skill abstraction. MTUs should not be presented as the first reusable action units. MET's proposed emphasis is the joint treatment of explicit transfer residuals, typed method relations, evidence, and cross-task relay.

**Program synthesis and library learning.** DreamCoder demonstrates how reusable program abstractions and search policies can co-evolve. MET must distinguish its structural transfer and validation proposals from established library-learning mechanisms.

**LLM agents with persistent skills.** Voyager demonstrates an LLM-powered agent with an accumulating executable skill library and environment feedback. MET's hypothesis is not that persistent skill libraries are new, but that richer applicability contracts, directional residuals, and independent transfer evidence may improve their reliability and portability.

**Planning, case-based reasoning, retrieval, continual learning, and meta-learning.** Each already addresses parts of adaptation, memory, abstraction, or learning-to-learn. MET should be treated as a proposed integrative research framework until controlled comparisons identify a distinctive advantage.

### Selected references

1. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*. Artificial Intelligence, 112(1–2), 181–211. https://doi.org/10.1016/S0004-3702(99)00052-1
2. Bacon, P.-L., Harb, J., & Precup, D. (2017). *The Option-Critic Architecture*. AAAI. https://ojs.aaai.org/index.php/AAAI/article/view/10916
3. Ellis, K., et al. (2021). *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning*. PLDI. https://doi.org/10.1145/3453483.3454080
4. Wang, G., et al. (2024). *Voyager: An Open-Ended Embodied Agent with Large Language Models*. Transactions on Machine Learning Research. https://arxiv.org/abs/2305.16291

This is a **selected orientation**, not a comprehensive novelty review. The dedicated repository file `BASELINES-AND-RELATED-WORK.md` should broaden and systematically compare the literature before any strong priority or novelty claims.

## 12. Connections to the Structural Intelligence Research Program

MET is proposed as an integration problem for existing Structural Intelligence (SI) research directions, not as evidence that those components already form a unified runtime:

| SI research direction | Proposed MET role |
|---|---|
| SIF | Functional integration and structural interfaces |
| UTN | Cross-method semantic, type, and role alignment |
| Calling Graph / Differential Trees | Dependency and modification-site localization |
| CDE | Constraint-aware candidate generation and method evolution |
| OCSRE | Object-centric representation, execution, and learning interfaces |
| AQSI | Candidate question and exploration generation |
| SSICR / Chess-SSIL | Direction selection, strategy, and adversarial evaluation |
| UIERU / ISGFTR | Cross-agent method relay and evidence portability |
| SCI-CON | Functional research interfaces for self-models, counterfactuals, and negation reactivation |

These are **proposed mappings**. Each integration requires a separately defined contract and conformance evidence. The first prototype need not implement the entire SI ecosystem.

## 13. Falsifiability, Failure Modes, and Open Boundaries

MET should be revised or narrowed if experiments show that:

- MTU extraction is too lossy or expensive to be useful.
- Explicit residuals do not improve transfer relative to strong test-driven baselines.
- Method retrieval mostly returns superficially similar but inapplicable cases.
- Persisted methods overfit task families or introduce negative transfer.
- The cost of maintaining method relations exceeds any performance benefit.
- Directional attractors mislead search when a target pattern is unreachable or adversarially unsafe.
- Learned segmentation creates more interface overhead than reusable structure.
- Reported gains disappear after controlling for additional context, tool calls, or validation effort.

Important unresolved questions include: What is the right identity criterion for a method? When is a method representation sufficiently complete? How should uncertain or contradictory evidence be stored? What should trigger reactivation of a failed branch? How can directional knowledge be transferred across heterogeneous embodiments? When should a method be retired, generalized, split, or merged? How can collective relay prevent unverified claims from being laundered into apparent evidence?

## 14. Research Program and Relay Contract

The v0.1.0 Relay Piece is organized around eight research documents, six specifications, five cases, and six extensions. This opening paper establishes motivation and hypotheses. Subsequent documents define MTU slicing, transfer residuals, localization, LLM integration, learning levels, directional transfer, and the persistent learning loop.

A future contributor should be able to relay any MET claim with at least:

1. **Claim:** what is proposed or observed.
2. **Scope:** tasks, environments, assumptions, and exclusions.
3. **Method artifact:** representation and version, if applicable.
4. **Evidence:** tests, outcomes, baseline, and reproducibility details.
5. **Residual:** remaining mismatch, uncertainty, or negative result.
6. **Next test:** the smallest useful falsification or confirmation step.

This is the proposed **Spec-First → Conformance-Before-Runtime → Explicit-Leftover** discipline for MET.

## 15. Conclusion

The move “from parameter learning to method learning” should not be understood as abandoning neural parameters, nor as asserting that current AI systems lack procedural knowledge. It is a proposal to make some of that knowledge **addressable, testable, transferable, and capable of evidence-guided evolution**.

MET's proposed engineering handles are **Method Transfer Units**, **Method Transfer Residuals**, **structural localization**, **Directional Method Transfer**, and a **verified learning ledger and relay loop**. Its initial commitment is modest: begin with well-specified tasks and demonstrate incremental transfer gains against strong baselines. Its longer-term ambition is broader: explore whether accumulated, independently validated methods can support increasingly adaptive problem solving and eventually more autonomous method evolution.

The guiding research discipline is:

> **Low-Hanging Fruit First. Validation Before Expansion. Evolution Through Verified Delta.**

MET v0.1.0 is therefore an invitation to test a structural route toward AI method learning—not a declaration that the route has already succeeded.

---

## Document Control

- **Document:** `research/MET-001-From-Parameter-to-Method-Learning.md`
- **Project:** MET — Method Evolution and Transfer
- **Version:** v0.1.0
- **Date:** 2026-11-15
- **Authors:** Sizhe Tan & GPT-Obot
- **Type:** Research thesis / Relay Piece foundation
- **Evidence status:** Proposed hypotheses and architecture; no MET experimental results claimed
- **Companion documents:** MET-002 through MET-008; SPEC-001 through SPEC-006; `TESTABLE-HYPOTHESES.md`; `VALIDATION-ROADMAP.md`; `CLAIMS-AND-EVIDENCE.md`; `BASELINES-AND-RELATED-WORK.md`
