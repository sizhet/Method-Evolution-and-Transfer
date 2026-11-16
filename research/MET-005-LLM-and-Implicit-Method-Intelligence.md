# MET-005 — LLM and Implicit Method Intelligence

**MET — Method Evolution and Transfer**  
**A Structural Foundation for AI Method Learning**  
**Research Relay Piece | v0.1.0 | 2026-11-15**  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research proposal; conceptual interfaces and hypotheses, not an implemented or empirically validated MET system  
**License:** Apache-2.0 (proposed repository license)

---

## Abstract

Large language models (LLMs) exhibit broad problem-solving competence that often resembles the flexible selection, composition, and adaptation of methods. Their capabilities arise from learned parameters, context processing, and training procedures, but their behavior can furnish useful *implicit method priors*: candidate decompositions, analogies, plans, programs, explanations, tests, and transfer hypotheses. **Method Evolution and Transfer (MET)** investigates whether such experience can be externalized into structured **Method Transfer Units (MTUs)**, localized against new tasks, repaired through explicit **Method Transfer Residuals (MTRs)**, independently validated, and retained for future reuse and collective relay.

This paper defines the roles and limits of LLMs in a hybrid MET architecture. It distinguishes behavioral evidence of method competence from claims about internal representations; in-context adaptation from persistent learning; a plausible proposal from verified execution; and a method library from demonstrated improvement in future learning. It proposes an evidence-preserving extraction pipeline, a provenance-aware MTU representation, controlled interfaces for structural localization and Constrained Delta Evolution (CDE), a disciplined evaluation program against strong LLM and tool-augmented baselines, and a staged low-risk implementation roadmap. The central claim is deliberately conditional: **LLMs may be powerful contributors to explicit method learning, but MET adds value only if its structured, persistent, verified method experience improves transfer or learning under controlled budgets.**

**Keywords:** method learning; LLM; implicit method prior; MET; MTU; MTR; structural intelligence; behavioral extraction; tool use; program synthesis; in-context learning; method transfer; independent validation; persistent learning; relay.

---

## 1. Motivation: A Large Source of Method-Like Competence

A contemporary LLM can often draft working code in unfamiliar APIs, explain an algorithm using another domain's vocabulary, propose a troubleshooting sequence, derive a plan from constraints, or suggest a useful abstraction for a problem it has not encountered verbatim. Such behavior motivates the hypothesis that LLMs can serve as broad *candidate sources* for method learning. It does **not** establish that a model stores discrete symbolic methods, that every explanation faithfully reveals its internal computation, or that any particular method is reliable.

MET-001 framed the transition from parameter-centered training to explicit method learning as a research opportunity, not a replacement thesis. MET-002 defined method units and slicing. MET-003 introduced transfer residuals. MET-004 proposed structural localization. The present paper addresses the source of many practical MTU candidates: **the pretrained and context-conditioned competence of an LLM**.

### 1.1 The engineering question

> Can a hybrid system convert useful LLM behavior into versioned, testable, transferable method records, then demonstrate measurable benefits on later, unseen tasks?

This is narrower, more falsifiable, and more tractable than claiming to extract the LLM's true internal reasoning algorithm.

### 1.2 Scope boundaries

- **Not a new pretraining recipe:** v0.1.0 does not require training a foundation model from scratch.
- **Not an assertion of consciousness:** functional self-monitoring, counterfactual proposals, and goal tracking do not establish subjective experience.
- **Not a claim that explicit is always superior:** parameterized policies may outperform symbolic decomposition, and hybridization can introduce overhead.
- **Not merely a prompt archive:** saved prose without interfaces, conditions, provenance, tests, and reuse evidence is not a validated MTU.
- **Not self-certification:** an LLM's judgment of its own output is evidence of a claim, not independent proof.

---

## 2. Terminology and Epistemic Separation

### 2.1 Implicit Method Prior (IMP)

An **Implicit Method Prior** is a *behavioral and operational* label for an LLM's tendency to propose potentially useful transformations, decompositions, strategies, or solutions in response to a task. It is a modeling abstraction, not an identified neural submodule.

Given task description $x$, context $c$, and model parameters $\theta$, the LLM produces a candidate $y$ sampled or selected from $p_\theta(y\mid x,c)$. The candidate may contain a method hypothesis $\hat M$. Its usefulness must be assessed outside this distribution.

### 2.2 Four distinct objects

1. **Latent competence:** what the model can behaviorally do under specified conditions.
2. **Proposed method:** a verbal, programmatic, or structural hypothesis emitted by the model.
3. **Verified MTU:** a method representation with an execution or inspection contract, conditions, evidence, and bounded claims.
4. **Learned transfer advantage:** improvement on subsequent unseen tasks attributable to persistent method experience rather than extra tokens, extra tools, or leaked examples.

The implication from (1) to (2) is often observable. The step from (2) to (3) requires independent evidence. The step from (3) to (4) is an experimental hypothesis, **not a consequence of storage alone**.

### 2.3 What “implicit” does and does not mean

An LLM may encode task-relevant regularities in distributed parameters and exploit them through attention and context. The precise organization of such regularities is a separate interpretability question. A generated chain of explanation is not necessarily a faithful account of the mechanism that produced an answer. Accordingly, MET first studies **behavioral method extraction**; neural-mechanistic identification remains an optional research track.

---

## 3. Why LLMs May Be Especially Useful to MET

LLMs can propose methods across a broad vocabulary and task distribution, including cases where an explicit registry has no exact match. Their likely roles include:

| LLM role | Candidate output | MET responsibility | Principal risk |
|---|---|---|---|
| Task interpreter | Goals, constraints, entities | Normalize and preserve uncertainty | Omitted or invented constraints |
| MTU extractor | Steps, interfaces, assumptions | Identify reusable structure | Post-hoc rationalization |
| Semantic mapper | Source–target correspondences | UTN/MRG alignment with provenance | False analogy |
| Gap analyst | Applicability and transformation hypotheses | MTR classification | Overconfident transfer |
| Method composer | Plans, code, tool sequences | Check dependencies and invariants | Hidden incompatibilities |
| Candidate generator | Alternative approaches | CDE/selection and budgets | Search explosion |
| Test designer | Properties, counterexamples, fixtures | Independent test selection | Shared blind spots |
| Failure interpreter | Proposed causes and repairs | Evidence-based diagnosis | Plausible but false explanations |
| Relay translator | Portable descriptions and adapters | Version and conformance control | Loss of domain assumptions |
| Fallback solver | Direct solution without MET | Strong comparison baseline | Confounded attribution |

An LLM can be excellent at suggesting a test without being an acceptable oracle for that test. Distinguishing those roles is foundational.

---

![Fig-002 — From Parameter to Method Learning](../figures/Fig-002-From-Parameter-to-Method-Learning.png)

*Figure 002. Parameter learning and explicit method learning as complementary sources and carriers of procedural competence.*

---

## 4. Proposed Hybrid Architecture

```text
Task / Environment / User Constraints
                 |
                 v
       LLM Candidate Proposals
   (direct solve, MTU extraction,
    analogies, plans, test ideas)
                 |
                 v
       Structural Normalization
      MTU IR + provenance + UTN
                 |
                 v
        Method Localization
   Registry / MRG / Calling Graph /
    Differential Trees / scoring
                 |
                 v
       Explicit Transfer Residual
    applicability / transformation /
             validation
                 |
                 v
      CDE / Candidate Adaptation
       (as needed, not mandatory)
                 |
                 v
       Independent Validation
   executable tests / constraints /
     simulation / external evidence
                 |
                 v
      Learning Ledger + Registry
      version / failures / costs /
        evidence / conditions
                 |
                 v
        Future Task / Relay
```

The architecture is a set of replaceable interfaces, not a mandatory serial pipeline. A small-gap coding task may need only a baseline LLM, a minimal MTU record, a test runner, and a ledger. The more complex UTN, MRG, and CDE components should be introduced **only when they resolve measured bottlenecks**.

### 4.1 Separate proposal and validation channels

The candidate generator may produce code, a plan, and proposed tests. The validator must include checks whose outcomes are not determined by that same model's assertions. Suitable evidence includes executable tests, independent reference implementations, formal or numerical constraints, held-out fixtures, and appropriately designed physical or simulated experiments. Human expert review can supplement evidence but should be recorded as such.

### 4.2 The LLM as a fallback and a baseline

MET should preserve a direct-solve path. If localization is slow, evidence is weak, or the transfer residual is too large, the system may ask the LLM to solve directly. This is not an architectural failure; it is a controlled fallback. The same direct path, with equivalent tools and budgets, is essential for evaluating MET's incremental benefit.

---

## 5. From LLM Behavior to a Candidate MTU

### 5.1 Evidence-preserving extraction sequence

1. **Specify a task:** record inputs, goals, environmental constraints, and what success would mean.
2. **Observe behavior:** collect the model's candidate solution and its actual tool/execution trace where available.
3. **Identify candidate slices:** propose goal-directed transformations, state–constraint transitions, and learning or repair events.
4. **Normalize the interface:** construct a versioned MTU with preconditions, outputs, invariants, dependencies, and provenance.
5. **Check against execution:** mark unsupported fields as hypotheses or unknown; do not turn a model's explanation into observed fact.
6. **Validate independently:** use tests or domain-specific checks and record their scope.
7. **Persist conditionally:** admit the MTU with a bounded status, residuals, and explicit unresolved conditions.
8. **Test reuse:** attempt a distinct, held-out task and measure incremental benefit.

### 5.2 Candidate MTU representation

A useful conceptual record is

$$
M=(G,S,P,T,O,I,R,\Delta,E,V),
$$

where $G$ is goal, $S$ state/interface, $P$ preconditions, $T$ transformation or policy, $O$ outcome contract, $I$ invariants, $R$ relations, $\Delta$ residuals, $E$ evidence, and $V$ version/provenance metadata. These are proposed semantic fields; `SPEC-001` will determine any normative serialization.

A minimal candidate extracted from an LLM coding session might be:

```yaml
method_id: MTU-CODE-ASYNC-ADAPTER-001
status: candidate_unverified
goal: adapt_sync_call_to_cancellable_async_workflow
source:
  kind: llm_generated_proposal
  model_and_prompt_provenance: required
preconditions:
  - target_api_supports_async_or_wrappable_execution
  - cancellation_semantics_are_specified
transformation:
  type: code_adapter_pattern
  steps:
    - isolate_side_effects
    - introduce_async_boundary
    - propagate_cancellation
    - handle_duplicate_submissions
invariants:
  - no_duplicate_external_side_effects
  - errors_remain_observable
residuals:
  applicability: unknown
  transformation: untested
  validation: pending
validation:
  status: not_run
  required_tests:
    - cancellation_during_execution
    - repeated_submission
    - failure_propagation
    - timeout_cleanup
```

This example is a **proposal**, not a proven reusable solution. In particular, cancellation and exactly-once effects are not automatically guaranteed by an async wrapper.

---

## 6. Three Routes from Implicit Competence to Explicit Experience

### 6.1 Route A — Success-origin extraction

A model proposes a solution that passes a task-specific independent check. The system extracts an MTU and records the conditions under which it worked. The strongest early use case is code transformation with executable tests. The danger is overgeneralization: one passing example does not justify a universal method claim.

### 6.2 Route B — Failure-origin extraction

A model's attempt fails. The system records the failed conditions, trace, suspected cause, and evidence; generates a repair hypothesis; and retests. Negative knowledge may be more valuable than the successful output when it sharply restricts an unsafe transfer. **Failure is not equivalent to No Branch:** some failed states are recoverable, and some apparently closed branches can be reopened when assumptions or capabilities change.

### 6.3 Route C — Direction-origin extraction

The LLM identifies a promising *success pattern* without specifying a complete path. In chess, the pattern may concern king safety, piece coordination, or control of a file; in robotics, stable support and recoverability; in software, an invariant-preserving architecture. MET can represent this as a **Directional Target** and use it to rank candidate adaptations. Closeness to the pattern must be weighed against reachability, adversarial responses, risk, and long-term value. A temporarily larger structural residual can be rational if it improves eventual success.

---

## 7. Prompting, Tools, and Context Are Not the Same as Persistent Learning

Three mechanisms can produce an apparent improvement:

- **In-context adaptation:** a model uses examples or instructions available in the current context. The model parameters need not change.
- **Tool-augmented execution:** the model gains capabilities from search, interpreters, test runners, or external systems.
- **Persistent method learning:** an external system accumulates validated, reusable method information that improves later behavior after the original task context has been removed.

These can coexist. MET focuses on the third mechanism while deliberately using the first two. A saved MTU is not sufficient proof of learning; the test is whether it changes performance on genuinely unseen tasks with appropriate controls.

### 7.1 Preventing context leakage

For transfer experiments, separate extraction tasks from evaluation tasks by project, template, or problem family when feasible. Record the base model, prompts, retrieval corpus snapshot, tools, budgets, and any contamination risk. Evaluate both immediate reuse and delayed reuse after the originating context is no longer supplied.

### 7.2 A note on parameter updates

MET does not prohibit fine-tuning or reinforcement learning. A verified MTU may later become training data, a reward-shaping signal, or a policy option. However, attributing improvements to explicit method memory requires experiments that isolate it from simultaneous weight updates.

---

## 8. The LLM–SML Interface

Structural Method Localization (MET-004) should treat LLM output as *candidate evidence* with uncertainty and provenance.

A localization proposal may include:

$$
L=(M,\phi,\rho,\eta,\nu),
$$

where $M$ is candidate MTU, $\phi$ source–target mapping, $\rho$ residual diagnosis, $\eta$ supporting evidence and uncertainty, and $\nu$ proposed validation plan.

The LLM can propose mappings between vocabulary and functional roles; UTN can normalize those roles; MRG can expose dependency and substitution relations; Calling Graphs can bound affected execution paths; Differential Trees can isolate structural changes. **None of these alone establishes behavioral equivalence.**

### 8.1 Structural analogy versus verified transfer

A model may notice that a queue consumer and a robot action scheduler both involve cancellation, retries, and resource limits. That analogy is useful for generating a question or a candidate MTU. It does not establish that the same control method is safe in both domains. Preconditions, invariants, dynamics, and independent tests remain decisive.

### 8.2 Residual-aware abstention

When the applicability residual is unresolved, MET should allow the LLM to say “unknown,” request missing evidence, or switch to direct solving. The architecture should penalize unjustified certainty, not merely low task success.

---

## 9. LLMs as Candidate Generators for CDE

Constrained Delta Evolution (CDE) can treat LLM suggestions as proposed state/method deltas rather than trusted transitions. A candidate delta may change code, a plan, a decomposition, an MTU interface, or a directional target. Each delta needs explicit constraints, validation conditions, and path identity.

A simplified loop is:

$$
(M_t,C_t)\xrightarrow{\text{LLM proposal }\delta_t}
(\widehat M_{t+1},\widehat C_{t+1})
\xrightarrow{\text{independent check}}
(M_{t+1},C_{t+1})\text{ or reject}.
$$

The final arrow is conditional: an invalid candidate is not promoted. CDE's no-path-reuse, branch-pruning, and termination concerns should be specified for any bounded search implementation. An LLM may generate alternatives, but it must not be permitted to silently rewrite hard constraints to make a candidate appear successful.

### 9.1 Small-gap first

Use an LLM-generated adapter for a narrowly changed interface, then test it. Only when failures reveal repeated localization or search problems should the system add MRG traversal, differential subtrees, or deeper CDE branching. This preserves engineering tractability.

---

## 10. LLMs and Directional Method Transfer

Directional Method Transfer (DMT) studies how success patterns guide exploration when exact prior solutions are unavailable. An LLM may propose a *method attractor*: a target family of desirable states or method properties, not necessarily a literal historical state or a dynamical-system attractor.

For a current state $s$, action $a$, and target pattern $P$, a candidate score can combine predicted utility, structural residual, reachability, uncertainty, and cost:

$$
Q(s,a,P)=\widehat U(s,a)-\lambda_R\widehat R(s',P)
+\lambda_F\widehat F(s')-\lambda_C\widehat C(a)
-\lambda_U\widehat{\mathrm{Uncertainty}}.
$$

This is an illustrative heuristic, **not a validated universal scoring law**. Chess requires opponent-aware lookahead; robotics requires dynamics and safety checks. The system must allow moves that temporarily increase distance to a success pattern. LLM suggestions can diversify candidate directions, but empirical evaluation determines whether they improve search beyond strong heuristic and learned-value baselines.

---

## 11. Three Levels of LLM-Assisted Method Learning

| Level | Learning target | LLM contribution | Required evidence |
|---|---|---|---|
| **I. Compositional** | Retrieve, adapt, and combine existing MTUs | Explain task, map roles, propose adapters | Held-out reuse and correct execution |
| **II. Exploratory** | Bridge non-obvious residuals and revise methods | Analogies, alternatives, hypotheses, counterexamples | Validated novel transfer under controlled search |
| **III. Autonomous** | Generate tasks, select learning directions, evolve method structures | Question generation, planning, self-model proposals | Longitudinal gains, bounded autonomy, negative-transfer control |

The levels are a research taxonomy, not guaranteed developmental stages. A strong LLM may display exploratory behavior without a persistent MTU store. Conversely, an MTU store can remain at Level I indefinitely.

### 11.1 AQSI and SCI-CON interfaces

AQSI can supply candidate questions and uncertainty probes. SCI-CON motivates functional studies of self-models, counterfactual simulation, and reactivation of previously rejected branches. Neither autonomous questioning nor consciousness is required to validate the first MET prototype. Claims about subjective experience lie outside the scope of this paper.

---

## 12. Independent Validation and Evidence Governance

The fundamental epistemic rule is:

> **LLM-generated plausibility must not be promoted to verified method knowledge without independent, scope-appropriate evidence.**

### 12.1 Evidence classes

- **E0 — Proposal:** model-generated idea, untested.
- **E1 — Structural inspection:** interfaces and constraints checked for internal consistency.
- **E2 — Executed local tests:** behavior observed on specified fixtures.
- **E3 — Held-out transfer:** independent target tasks passed under stated conditions.
- **E4 — Replicated transfer:** repeated across task variants, seeds, or environments.

These levels are proposed labels, not universal scientific standards. Evidence must retain test identifiers, environment versions, failures, and known limitations. A higher label does not imply unrestricted generalization.

### 12.2 Validation independence is relative

An LLM can propose tests, but if those tests are the only checks, shared blind spots remain possible. Better evidence uses externally defined specifications, hidden tests, independent solvers, property-based generation, simulation, or human domain review. Test independence is a property to document, not merely assert.

### 12.3 Failure and negative knowledge

Record the exact failed condition, observed behavior, uncertainty, and reactivation trigger. A method that fails on one hardware morphology or API version may work under another. A No Branch should be conditioned on its assumptions, not made globally permanent.

---

## 13. Research Cases

### 13.1 CASE-001 — AI coding: synchronous to asynchronous interface

**Source competence:** the LLM knows common adapter patterns. **MTU extraction:** isolate cancellation, error propagation, idempotency, and side-effect ordering. **MTR:** mismatch in lifecycle, concurrency, and tests. **Independent check:** executable integration tests with held-out failure cases. **Transfer test:** a new API family not seen during MTU extraction. **Potential advantage:** fewer retries or fewer tokens than an equally equipped direct LLM solver. **Key failure:** superficial syntax adaptation that violates runtime semantics.

### 13.2 CASE-002 — Robot recovery and action closure

**Source competence:** LLM proposes high-level action phases; a control policy or simulator supplies physical dynamics. **MTU extraction:** posture transitions, contact conditions, stable support, recoverability. **MTR:** morphology, actuator, and contact differences. **Validation:** simulation-based safety and recovery tests. **Boundary:** textual LLM proposals do not replace low-level control learning. Distinguish execution slices from learning slices; a fall may be recoverable rather than a No Branch.

### 13.3 CASE-003 — Chess and success patterns

**Source competence:** LLM suggests plans such as improving piece coordination. **MTU extraction:** strategic motifs with entry conditions and counterexamples. **MTR:** differences in tactical threats and opponent options. **Validation:** game engine or exact solver in small games, under matched compute budgets. **Boundary:** a superficially similar position may be tactically lost; the target pattern is a search guide, not a guarantee.

### 13.4 CASE-004 — Simply supported versus cantilever beam

**Source competence:** LLM identifies shared governing equations and changed boundary conditions. **MTU extraction:** model construction and boundary-condition transformation. **MTR:** changed constraints, reaction forces, displacement conditions, and solution validity. **Validation:** independent analytical or numerical checks with dimensional and boundary-condition consistency. **Boundary:** a plausible analogy cannot justify directly reusing a formula derived for different support conditions.

### 13.5 CASE-005 — Scheduling and collective relay

**Source competence:** LLM proposes a heuristic or decomposition. **MTU extraction:** constraint-handling strategy, objective, feasibility repair. **MTR:** new resource capacities, fairness constraints, and demand patterns. **Validation:** exact solver on small instances, feasibility checks, and out-of-distribution comparisons. **Relay:** transmit the method plus assumptions and evidence, not merely a successful schedule.

---

## 14. Evaluation: Demonstrating Added Value Beyond the LLM

### 14.1 Mandatory baselines

At minimum, compare:

1. **LLM-only:** direct solve, with the same model and equivalent total budget.
2. **LLM + tools/tests:** direct solver with the same execution and feedback access as MET.
3. **LLM + retrieval/RAG:** access to relevant examples or prior solutions without MET-specific MTU/MTR structure.
4. **LLM + conventional skill library or agent memory:** a strong persistent-memory baseline where available.
5. **LLM + MET:** structured extraction, localization, residual handling, verification, and persistent ledger.

Additional baselines may include program synthesis, task planners, hierarchical reinforcement learning, and domain-specific optimizers. A weak no-tool baseline alone is insufficient.

### 14.2 Measurements

- Held-out transfer success and correctness.
- Task completion time, token use, tool calls, and compute cost.
- Number of iterations or tests required to reach a valid result.
- Performance under changed constraints and new domains.
- Retention across sessions after original context removal.
- Calibration, abstention, and unsafe-transfer frequency.
- Negative-transfer rate and cost of false analogies.
- Method-library growth, duplication, and maintenance burden.
- Improvement in *future learning speed*, not merely repeated-task lookup.

### 14.3 Ablation studies

Remove one component at a time: MTU structure, residual typing, UTN mapping, MRG relations, directional target, negative knowledge, evidence gating, and persistent memory. Keep model, tasks, and budgets matched. An observed MET gain without ablations cannot identify which structural feature caused it.

### 14.4 Statistical discipline

Pre-register or freeze task splits and success criteria where feasible. Use repeated runs for stochastic models, report uncertainty intervals, and account for selection bias when only successful extracted MTUs are retained. Track the cost of extraction and maintenance as part of the total MET budget.

---

## 15. Candidate Conformance Rules

The following are proposed requirements for future `SPEC-001`, `SPEC-005`, and `SPEC-006`, not a completed standard.

- **LLM-CR-01:** Every LLM-derived MTU identifies its model/prompt/tool provenance or explicitly marks it unavailable.
- **LLM-CR-02:** Generated explanations are labeled as claims unless supported by independent observation.
- **LLM-CR-03:** MTU status distinguishes candidate, locally tested, held-out validated, and deprecated records.
- **LLM-CR-04:** Preconditions and invariants may be unknown; missing values are not silently assumed true.
- **LLM-CR-05:** Applicability, transformation, and validation residuals remain separately inspectable.
- **LLM-CR-06:** LLM-produced tests are identified separately from independently specified tests.
- **LLM-CR-07:** A failed transfer preserves counterexample, environment, and reactivation conditions.
- **LLM-CR-08:** A validated method records the scope of its evidence, not an unrestricted success claim.
- **LLM-CR-09:** Persistent reuse can be evaluated with the original extraction context removed.
- **LLM-CR-10:** Fallback to direct LLM solving is allowed and logged.
- **LLM-CR-11:** Transfer performance is compared with budget-matched tool-augmented and memory baselines.
- **LLM-CR-12:** Model, tools, retrieval corpus, and MTU versions are reproducibly identified where possible.
- **LLM-CR-13:** Hard constraints cannot be silently relaxed by an LLM proposal.
- **LLM-CR-14:** Unresolved assumptions are carried forward as Explicit Leftovers.

---

## 16. Testable Hypotheses

**H1 — Extractability.** For a constrained class of coding transformations, LLM behavior can be converted into MTUs whose preconditions and outcomes are sufficiently precise for independent checking.

**H2 — Verified reuse.** A validated MTU registry improves held-out transfer success or reduces total solve cost relative to budget-matched LLM + retrieval and LLM + tools baselines.

**H3 — Residual utility.** Explicit applicability/transformation/validation residuals reduce invalid transfers compared with untyped free-text method notes.

**H4 — Structural localization.** UTN/MRG/differential localization improves useful candidate retrieval under vocabulary or interface shifts, relative to strong embedding and graph baselines.

**H5 — Negative knowledge.** Conditioned failure records reduce repeated unsafe or futile adaptations without suppressing recoverable branches.

**H6 — Directional transfer.** Success-pattern guidance improves fixed-budget search quality on held-out small-game or planning instances beyond established heuristic/value baselines.

**H7 — Persistent learning.** Improvements survive removal of the original task context and remain attributable to the retained method artifacts.

**H8 — Cost boundary.** There exist task regimes where MET overhead exceeds its gains; identifying these regimes improves fallback selection.

**H9 — Cross-agent relay.** Method records with conditions, residuals, and evidence transfer more reliably between differing agents than bare solutions or unstructured summaries.

**H10 — Learning-to-learn.** Accumulated method records reduce the sample or search budget needed to acquire *new* skills, not just to repeat previously solved tasks.

Each hypothesis requires an explicit dataset or task generator, independent outcome measure, baseline, and falsification condition. No hypothesis is claimed as demonstrated here.

---

## 17. A Low-Hanging-Fruit Implementation Roadmap

### Phase A — Minimal, independently testable prototype

Implement only: (i) an LLM with tool access, (ii) a minimal MTU record, (iii) task/test provenance, (iv) a small retrieval index, and (v) a learning ledger. Choose one coding transformation family with automatically checked behavior. Freeze an evaluation split. Test whether persistent MTUs beat direct solving and conventional retrieval after accounting for all costs.

### Phase B — Residual-aware adaptation

Add typed MTRs, conditional negative knowledge, and targeted repair. Focus on failure cases that recur across tasks. Introduce UTN mappings or differential localization only where simpler methods demonstrably fail.

### Phase C — Directional and multi-step transfer

Use small games, planning puzzles, or simulated control tasks to test success-pattern guidance, candidate branching, and bounded CDE search. Compare against established heuristic search and learned policies.

### Phase D — Longitudinal and collective learning

Test delayed reuse, cross-agent relay, version compatibility, reactivation of negative knowledge, and changes in learning speed over time. AQSI and self-model interfaces are optional research extensions, not MVP dependencies.

**Promotion rule:** do not expand architecture solely because a component is conceptually elegant; require evidence that it addresses a measured failure mode or enables a previously unavailable test.

---

## 18. Risks, Counterarguments, and Failure Modes

### 18.1 “The LLM already knows the method”

This may be true for many tasks. MET must demonstrate an incremental benefit, not redescribe a pretrained capability. The best comparison is often the same LLM with equivalent context, tools, and budget.

### 18.2 “Method extraction is only post-hoc storytelling”

A serious risk. Separate model-generated narratives from executable behavior, test the extracted method on new inputs, and treat unverifiable rationale as hypothesis rather than fact.

### 18.3 “A library is not learning”

Correct. Library growth is an intermediate mechanism. The empirical target is improved generalization, adaptation efficiency, or future learning speed.

### 18.4 “Explicit methods are too brittle”

They can be. Preserve parameterized policies and learned representations as valid MTU implementations. Support fallback, partial matching, uncertainty, and revisions rather than insisting on rigid symbolic rules.

### 18.5 “Verification is expensive or impossible”

In open-ended tasks, complete verification may be unavailable. MET should express evidence limitations and refrain from high-confidence promotion. Early studies should select domains with independent, affordable checks.

### 18.6 “The method store will accumulate errors”

Use versioning, evidence scope, deprecation, counterexamples, and periodic revalidation. Relay should propagate caveats and provenance, not merely claims of success.

### 18.7 “MET may merely reproduce established agent memory and skill learning”

This is a legitimate challenge. MET's proposed contribution is the combination of typed transfer residuals, structural localization, conditional negative knowledge, directional targets, and evidence-gated relay. Whether this combination yields a novel and useful result must be established by related-work comparison and ablations.

---

## 19. Relationship to Existing Research

MET is informed by, and should be compared against, established lines of research:

- **In-context learning and language-model prompting:** models can adapt behavior from context without persistent parameter updates.
- **Tool-using language agents:** external tools and feedback can improve problem solving; tool use alone is not MET-specific.
- **Skill libraries and agent memory:** prior systems have stored executable skills or textual experiences for later reuse.
- **Program synthesis and inductive program learning:** explicit programs and abstractions can be inferred and recombined.
- **Hierarchical reinforcement learning / options:** temporally extended actions already provide a formal basis for reusable skills.
- **Retrieval-augmented generation:** retrieval of external examples or knowledge is a strong baseline for MTU retrieval.
- **Meta-learning and transfer learning:** improving adaptation across tasks is an established research objective.
- **Interpretability and mechanistic analysis:** internal representations are studied with methods distinct from behavioral extraction.

### Selected references for orientation

1. Brown, T. B., et al. (2020). *Language Models are Few-Shot Learners.* NeurIPS. https://arxiv.org/abs/2005.14165
2. Ouyang, L., et al. (2022). *Training language models to follow instructions with human feedback.* NeurIPS. https://arxiv.org/abs/2203.02155
3. Schick, T., et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools.* NeurIPS. https://arxiv.org/abs/2302.04761
4. Yao, S., et al. (2023). *ReAct: Synergizing Reasoning and Acting in Language Models.* ICLR. https://arxiv.org/abs/2210.03629
5. Wang, G., et al. (2023). *Voyager: An Open-Ended Embodied Agent with Large Language Models.* https://arxiv.org/abs/2305.16291
6. Ellis, K., et al. (2021). *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning.* PLDI. https://arxiv.org/abs/2006.08381
7. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning.* Artificial Intelligence, 112(1–2), 181–211.
8. Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* NeurIPS. https://arxiv.org/abs/2005.11401
9. Finn, C., Abbeel, P., & Levine, S. (2017). *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks.* ICML. https://arxiv.org/abs/1703.03400
10. Shinn, N., et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* https://arxiv.org/abs/2303.11366

These references identify adjacent foundations; they do not independently validate MET or establish priority for its proposed combination. A dedicated `BASELINES-AND-RELATED-WORK.md` should compare mechanisms and claims in detail.

---

## 20. Open Questions

1. Which aspects of LLM behavior are best represented as MTUs rather than prompt examples or parameterized policies?
2. How can method extraction avoid treating a plausible explanation as a faithful internal trace?
3. What is the smallest useful MTU interface for cross-task reuse?
4. Which provenance fields are essential without making the method store prohibitively costly?
5. How should confidence and validation scope be updated after conflicting outcomes?
6. When does structural localization outperform embeddings, ordinary retrieval, or program search?
7. Can an LLM reliably propose reactivation conditions for prior No Branch decisions?
8. How can DMT avoid attractive but unreachable or tactically losing success patterns?
9. Which tasks demonstrate improved *learning-to-learn*, rather than cached-answer reuse?
10. How can different LLMs exchange method units without hiding incompatible assumptions?
11. What prevents a self-updating method registry from reinforcing systematic errors?
12. Which components should remain optional so that MET does not become an overengineered agent framework?

---

## 21. Explicit Leftovers and Non-Claims

**Unresolved implementation choices:** normative MTU schema; confidence calibration; MRG edge semantics; UTN interoperability; differential localization algorithms; CDE search bounds; method version compatibility; relay security; validation evidence grades.

**Unresolved empirical questions:** extraction reliability, transfer efficiency, total-cost improvement, negative-transfer control, cross-agent portability, and sustained longitudinal gains.

**Not claimed:** that an LLM contains explicit human-readable method modules; that its generated explanations reveal internal mechanisms; that consciousness is required for method learning; that MET is already a foundation model; that a persistent registry automatically creates intelligence growth; or that MET exceeds established agent architectures without controlled evidence.

---

## 22. Conclusion

LLMs provide an unusually broad and practical starting point for studying method learning because they can propose candidate methods across domains, synthesize adaptations, and expose useful behavioral regularities without requiring a new foundation-model training effort. MET seeks to turn selected behavior into **structured, condition-aware, independently validated, persistent method experience**. Its distinctive research focus is not the claim that LLMs lack methods, but the question of whether explicit MTUs, typed MTRs, structural localization, directional transfer, and evidence-gated relay can add measurable learning and transfer value beyond the LLM's existing capabilities.

The recommended first experiment is deliberately modest: extract and validate a small set of coding MTUs, remove the original task context, and measure their contribution on held-out adaptations against strong, budget-matched baselines. Only verified positive deltas should justify additional architecture. In this sense, **LLM competence is both the initial resource and the demanding benchmark for MET**.

---

## Appendix A — Cross-Paper Position

- `MET-001-From-Parameter-to-Method-Learning.md` — foundational research problem and boundaries.
- `MET-002-Method-Transfer-Units-and-Slicing.md` — MTU structure, execution/state/learning slices.
- `MET-003-Method-Transfer-Residual.md` — typed gaps, negative knowledge, and reactivation.
- `MET-004-Structural-Method-Localization.md` — UTN/MRG/Calling Graph/Differential Tree localization.
- **`MET-005-LLM-and-Implicit-Method-Intelligence.md`** — this paper; LLM competence, extraction, verification, and baselines.
- `MET-006-Three-Levels-of-Method-Learning.md` — compositional, exploratory, and autonomous learning.
- `MET-007-Directional-Method-Transfer.md` — success patterns and strategy-guided search.
- `MET-008-Method-Learning-Loop-and-Relay.md` — persistence, longitudinal validation, and collective relay.

## Appendix B — Proposed Follow-On Artifacts

- `SPEC-001-Method-Transfer-Unit-IR.md`
- `SPEC-002-Method-Transfer-Residual.md`
- `SPEC-003-Method-Relation-and-Localization.md`
- `SPEC-004-Directional-Method-Transfer.md`
- `SPEC-005-Method-Learning-Loop.md`
- `SPEC-006-Validation-and-Conformance.md`
- `CASE-001-AI-Coding-Method-Transfer.md`
- `EXT-001-LLM-Latent-Method-Intelligence.md`
- `EXT-005-Collective-Method-Relay.md`

## Appendix C — Minimal LLM-to-MTU Relay Checklist

- [ ] Source task and model/tool context recorded.
- [ ] LLM proposal separated from observed execution.
- [ ] MTU preconditions, outputs, and invariants stated or marked unknown.
- [ ] Applicability, transformation, and validation residuals explicit.
- [ ] Independent validation and its scope recorded.
- [ ] Failed branches and reactivation conditions preserved.
- [ ] Method version, provenance, and evidence accessible to future agents.
- [ ] Held-out reuse tested without original context leakage.
- [ ] Budget-matched LLM + tools/retrieval/skill-memory baselines included.
- [ ] Negative transfer, maintenance costs, and Explicit Leftovers reported.

---

*End of MET-005 — LLM and Implicit Method Intelligence (v0.1.0).*  
*Research Relay Piece — Sizhe Tan & GPT-Obot.*
