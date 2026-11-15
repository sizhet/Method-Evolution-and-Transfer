# OPEN QUESTIONS — Method Evolution and Transfer (MET)

**Project:** Method Evolution and Transfer (MET)  
**Version:** v0.1.0 — Research and Relay Piece  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-15  
**Status:** Open research agenda; questions and proposed tests, not established findings  
**Companion documents:** [README](README.md) · [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) · [GLOSSARY](GLOSSARY.md)

---

## 1. Purpose and epistemic boundary

MET investigates whether methods can be represented, adapted, validated, retained, and relayed as explicit learning assets, complementing parameter-based learning and implicit procedural competence. Its central proposition remains **testable rather than demonstrated**. This register identifies uncertainties that must not be hidden behind the apparent completeness of the architecture.

Questions are organized by research dependency and empirical risk. Each question includes a suggested experiment, a potential falsifying observation, and a current status. A positive demonstration in one domain must not be promoted into a universal claim. Likewise, a failed experiment should be retained with its context, budgets, and evidence rather than generalized into universal impossibility.

### Evidence vocabulary

- **Conceptual:** a proposed definition or architecture, not an experimental result.
- **Specified:** interfaces and conformance expectations are written, not necessarily implemented.
- **Prototype:** implementation exists, but controlled evaluation may be incomplete.
- **Validated:** evidence supports a bounded claim under documented conditions.
- **Unresolved:** no sufficient evidence currently recorded in this repository.

All questions below are **unresolved** unless accompanied by separately published experimental evidence.

## 2. P0 — Is there a measurable method-learning advantage?

### OQ-001 — What qualifies as a persistent Method Learning Delta?

**Question.** What operational measurement distinguishes persistent improvement in learning new methods from improved performance on a single task, a larger prompt, a cached solution, or additional computation?

**Candidate test.** Measure performance on sequential held-out task families, with a frozen initial model and controlled memory/compute budgets. Track both task success and the marginal cost of acquiring the next validated method.

**Disconfirming evidence.** Gains vanish when retrieval, prompt length, tools, and compute are matched, or when exact task duplicates are excluded.

**Related:** [MET-001](research/MET-001-From-Parameter-to-Method-Learning.md), [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md).

### OQ-002 — When does explicit method representation outperform strong alternatives?

**Question.** Which task characteristics justify the overhead of MTU extraction, MTR bookkeeping, validation, versioning, and relay?

**Candidate test.** Compare LLM-only, LLM + retrieval, LLM + tools/tests, structured memory, and MET under equal end-to-end cost, latency, and information access. Stratify by task recurrence, structural variation, and validation cost.

**Disconfirming evidence.** Structured methods never produce a statistically or operationally meaningful net benefit after maintenance costs.

**Related:** [CASE-001](cases/CASE-001-AI-Coding-Method-Transfer.md), [EXT-001](extensions/EXT-001-LLM-Latent-Method-Intelligence.md).

### OQ-003 — How can learning be distinguished from retrieval or memorization?

**Question.** Can a system reuse a transformation rule on unseen structural variants rather than retrieve an answer or pattern-match a near duplicate?

**Candidate test.** Construct contamination-resistant task families with changed identifiers, representations, dependency structures, and constraints; include adversarial near-matches where reuse is incorrect.

**Disconfirming evidence.** Apparent transfer is explained by lexical overlap, hidden leakage, or exact-template reuse.

### OQ-004 — What is the smallest decisive MET experiment?

**Question.** Can a low-cost AI Coding experiment expose the core claim without implementing the full ecosystem?

**Candidate test.** Transfer a validated synchronous-to-asynchronous service transformation to novel repositories with cancellation, idempotency, and concurrency variations. Pre-register success metrics, baselines, and budgets.

**Disconfirming evidence.** The minimal MTU/MTR intervention adds no advantage over a competent tool-using baseline.

## 3. P0 — What exactly is a method?

### OQ-005 — What is the minimum sufficient Method Transfer Unit (MTU)?

**Question.** Which fields are essential for transfer: goal, preconditions, state interface, transformation, invariants, outcomes, evidence, provenance, or something else?

**Candidate test.** Ablate MTU fields and assess transfer success, validation reliability, and authoring cost across domains.

**Disconfirming evidence.** A much simpler procedure or structured note performs equally well.

**Related:** [SPEC-001](specifications/SPEC-001-Method-Transfer-Unit-IR.md).

### OQ-006 — Can implicit neural policies be valid MTUs?

**Question.** How should a parameterized controller, learned heuristic, or neural policy be packaged when its internal procedure is not human-interpretable?

**Candidate test.** Wrap policies with explicit state interfaces, operating envelopes, invariants, calibration tests, and rollback procedures; compare with symbolic MTUs.

**Disconfirming evidence.** The wrapper fails to support reliable transfer or meaningful inspection.

**Related:** [CASE-002](cases/CASE-002-Robot-Recovery-and-Action-Closure.md).

### OQ-007 — Where should a method begin and end?

**Question.** Is the best segmentation determined by execution traces, state obligations, adaptation residuals, future reuse, or a combination?

**Candidate test.** Compare fixed procedural chunks with adaptive Execution, State–Constraint, and Learning-History slicing.

**Disconfirming evidence.** Adaptive segmentation produces unstable boundaries or additional cost without better held-out transfer.

**Related:** [EXT-002](extensions/EXT-002-Adaptive-Method-Segmentation.md).

### OQ-008 — When is method composition semantically safe?

**Question.** How can independently validated MTUs be composed when their state assumptions, side effects, resource constraints, or invariants interact?

**Candidate test.** Introduce compositional proof obligations and integration tests; systematically vary conflicting assumptions.

**Disconfirming evidence.** Local validation is routinely insufficient and compositional obligations are too expensive to discharge.

## 4. P0/P1 — Residuals, localization, and adaptation

### OQ-009 — Are three Method Transfer Residual classes sufficient?

**Question.** Do Applicability, Transformation, and Validation Residual adequately describe real transfer failures, or are additional categories necessary?

**Candidate test.** Blindly classify failures from AI Coding, robotics, games, mechanics, and scheduling; measure inter-rater agreement and predictive value.

**Disconfirming evidence.** Frequent ambiguous or unclassifiable cases require major restructuring.

**Related:** [SPEC-002](specifications/SPEC-002-Method-Transfer-Residual.md).

### OQ-010 — Can residual estimates predict transfer cost and risk?

**Question.** Are MTR descriptions merely explanatory, or do they help choose the correct adaptation and validation strategy?

**Candidate test.** Compare adaptation policies with and without residual decomposition; measure calibration and downstream outcomes.

**Disconfirming evidence.** Residual scores are uncalibrated and do not improve decisions.

### OQ-011 — What makes Structural Method Localization better than retrieval?

**Question.** Do UTN, Method Relation Graph (MRG), Calling Graph, and Differential Trees identify transferable roles more reliably than embeddings, graph search, or code analysis alone?

**Candidate test.** Benchmark role/constraint alignment on structurally equivalent but lexically divergent tasks, including misleading near-neighbors.

**Disconfirming evidence.** Additional structural machinery offers no incremental value under fair baselines.

**Related:** [SPEC-003](specifications/SPEC-003-Method-Relation-and-Localization.md), [MET-004](research/MET-004-Structural-Method-Localization.md).

### OQ-012 — How should the MRG encode conditional relations?

**Question.** Which relation types—calls, composes, depends, generalizes, substitutes, contradicts, transfers—need context, confidence, temporal validity, or proof obligations?

**Candidate test.** Construct versioned relation graphs and evaluate whether typed, scoped edges reduce unsafe transfer.

**Disconfirming evidence.** Complex relation typing is not reproducible or fails to improve selection.

### OQ-013 — When does the source method cease to be the right abstraction?

**Question.** At what residual magnitude should the system stop adapting an old MTU and generate a new one?

**Candidate test.** Compare adapt, specialize, compose, substitute, and restart policies under measured costs.

**Disconfirming evidence.** Adaptation decisions are dominated by simple heuristics or domain-specific solvers.

## 5. P1/P2 — Directional transfer, attractors, and strategy

### OQ-014 — What is a Method Attractor in operational terms?

**Question.** Can a successful precedent be represented as conditional structural features that guide search without prescribing a final state?

**Candidate test.** Define observable attractor features and compare guided search with heuristic search, learned evaluation functions, and domain solvers.

**Disconfirming evidence.** Attractor guidance adds no predictive or computational benefit.

**Related:** [EXT-004](extensions/EXT-004-Method-Attractors-and-Strategy.md), [CASE-003](cases/CASE-003-Chess-and-Success-Attractors.md).

### OQ-015 — How should Directional Transfer Residual (DTR) be measured?

**Question.** Can a directional score distinguish useful progress from superficial similarity, especially when successful paths are non-monotonic?

**Candidate test.** Use adversarial search environments and known-optimal toy games to test calibration, rank correlation, and false-positive rates.

**Disconfirming evidence.** The score consistently prefers strategically losing or infeasible paths.

### OQ-016 — Can MET learn strategies rather than only task procedures?

**Question.** Can a Strategy MTU encode when to explore, exploit, backtrack, change representations, or abandon a method?

**Candidate test.** Transfer strategy-selection policies across related task distributions, with held-out shifts and budget-matched meta-learning baselines.

**Disconfirming evidence.** Improvements are attributable to extra search rather than transferable strategy knowledge.

### OQ-017 — What convergence or termination guarantees are possible?

**Question.** Under which finite-state, monotonic-constraint, or bounded-search assumptions can CDE-based method exploration terminate or converge?

**Candidate test.** Formalize finite-step or leaf-convergence conditions; test loop-back detection and non-reusable path deltas.

**Disconfirming evidence.** Proposed guarantees depend on assumptions violated by intended use cases.

**Boundary.** A Method Attractor is **not** a mathematical convergence guarantee.

## 6. P1 — Negative knowledge, No Branch, and reactivation

### OQ-018 — How should failure evidence be scoped?

**Question.** What minimal context distinguishes observed failure, heuristic pruning, timeout, counterexample, and proven infeasibility?

**Candidate test.** Maintain typed Negative Knowledge Records (NKR) with assumption sets, budgets, proof status, and version provenance.

**Disconfirming evidence.** Recorded negatives cause widespread false pruning when reused.

**Related:** [EXT-003](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md).

### OQ-019 — What should reactivate a closed branch?

**Question.** Which changes in state, constraints, tools, evidence, or model capabilities justify revisiting a previously failed method?

**Candidate test.** Create controlled task changes that selectively invalidate prior negative knowledge; compare reactivation policies.

**Disconfirming evidence.** Reactivation either creates unbounded repeated search or misses feasible recovered branches.

### OQ-020 — How can safety-critical No Branch decisions be protected?

**Question.** Can conditional reactivation preserve hard safety invariants while allowing non-safety-related pruning decisions to be reconsidered?

**Candidate test.** Separate immutable safety constraints from revisable search decisions; require independent authorization for safety-boundary changes.

**Disconfirming evidence.** A heuristic update silently overrides safety obligations.

## 7. P2 — Domain transfer and physical constraints

### OQ-021 — How far can method transfer cross domain boundaries?

**Question.** Are reusable structures shared between code transformations, robot recovery, chess strategy, beam mechanics, and scheduling, or do they remain domain-specific analogies?

**Candidate test.** Predefine cross-domain transfer mappings, use negative controls, and compare with general-purpose analogical reasoning baselines.

**Disconfirming evidence.** Cross-domain proposals fail independent validators or depend on manually supplied answers.

### OQ-022 — How should physical invariants constrain transfer?

**Question.** Can a method retain governing equations while correctly adapting boundary conditions, contact constraints, or resource conservation?

**Candidate test.** Use analytic beam solutions, verified numerical solvers, and robot safety envelopes; perturb constraints systematically.

**Disconfirming evidence.** The system confuses shared equations with interchangeable solution methods.

**Related:** [CASE-004](cases/CASE-004-Beam-Boundary-Condition-Transfer.md), [CASE-002](cases/CASE-002-Robot-Recovery-and-Action-Closure.md).

### OQ-023 — What makes a robot action recoverable?

**Question.** Can finite-horizon reachability and contact constraints distinguish safe, recoverable, and irrecoverable robot states without assuming a fall is terminal?

**Candidate test.** Evaluate in simulation across disturbances and hardware-relevant constraints before any physical deployment.

**Disconfirming evidence.** Recovery claims are unstable under small model or sensor errors.

### OQ-024 — Can scheduling methods transfer without hiding infeasibility?

**Question.** How should vehicle capacity, time windows, fairness, safety, and objectives be adapted when the task family changes?

**Candidate test.** Compare with mixed-integer programming, constraint programming, and established vehicle-routing heuristics using independently checked feasibility.

**Disconfirming evidence.** MET violates hard constraints or yields no cost-adjusted advantage.

**Related:** [CASE-005](cases/CASE-005-Scheduling-Method-Relay.md).

## 8. P2 — Collective Method Relay and governance

### OQ-025 — What must travel with a method across agents?

**Question.** Is an MTU plus evidence sufficient, or must relay include residuals, negative knowledge, environment fingerprints, licensing, trust boundaries, and version history?

**Candidate test.** Remove individual relay fields and measure recipient-side validation failures and transfer costs.

**Disconfirming evidence.** A simple shared repository or structured memory performs equally well.

**Related:** [EXT-005](extensions/EXT-005-Collective-Method-Relay.md).

### OQ-026 — How can recipients independently revalidate a method?

**Question.** How should a recipient assess source evidence without blindly trusting the sender, while avoiding prohibitively expensive repetition?

**Candidate test.** Use tiered conformance, environment-specific tests, evidence hashes, and sampled independent audits.

**Disconfirming evidence.** Relay either spreads invalid methods or costs more than local rediscovery.

### OQ-027 — How should conflicting methods and versions coexist?

**Question.** Can a registry preserve alternative MTUs with scoped applicability, competing evidence, and rollback paths instead of forcing a premature global winner?

**Candidate test.** Introduce deliberate version conflicts and distribution shifts; measure erroneous promotion and rollback latency.

**Disconfirming evidence.** Governance cannot prevent silent regressions or unsafe substitutions.

### OQ-028 — Can collective learning yield cumulative improvement?

**Question.** Does a multi-agent community acquire validated methods faster than agents working independently under the same total resource budget?

**Candidate test.** Compare isolated, unstructured-sharing, and structured-relay groups; include coordination and verification costs.

**Disconfirming evidence.** Benefits vanish after controlling for shared compute and information.

## 9. P3 — Autonomous Method Evolution

### OQ-029 — Can an AI identify productive method-learning questions?

**Question.** Can autonomous questioning locate high-value method residuals rather than generate more superficially novel tasks?

**Candidate test.** Compare AQSI-inspired question selection with random, uncertainty-based, and expert-curated task selection.

**Disconfirming evidence.** Autonomous questions increase activity but not validated method acquisition.

**Related:** [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md).

### OQ-030 — Can the system improve its own method-learning policy?

**Question.** Can it learn better segmentation, localization, experiment selection, and validation policies across held-out task families?

**Candidate test.** Freeze evaluation tasks and compare successive learning-policy versions under identical budgets and independent assessment.

**Disconfirming evidence.** Apparent improvement is due to test-set leakage, more compute, or evaluator drift.

### OQ-031 — How should autonomous method changes be governed?

**Question.** Which operations can be automatically proposed, tested, promoted, rolled back, or relayed, and which require external approval?

**Candidate test.** Define bounded permission profiles and failure-injection tests; verify that runtime changes cannot bypass conformance gates.

**Disconfirming evidence.** Self-modification breaks provenance, auditability, safety, or reproducibility.

### OQ-032 — Does autonomous method evolution imply consciousness or general intelligence?

**Question.** Which behavioral capabilities are actually measured, and what claims about consciousness, subjective experience, or AGI remain outside the evidence?

**Research boundary.** Improvements in autonomous method learning do **not**, by themselves, establish consciousness, agency in a philosophical sense, or general intelligence. These require separate operational definitions and evidence.

## 10. Measurement, baselines, and falsifiability

### OQ-033 — What are the right unit economics?

Measure **total** cost: method extraction, annotation, localization, generation, independent verification, storage, retrieval, relay, maintenance, and failure recovery. Report task success, valid transfer rate, time-to-validated-method, future-task learning slope, and negative-transfer incidence. Which combination best predicts operational value?

### OQ-034 — How can leakage and benchmark gaming be prevented?

Pre-register splits by task family and structural novelty; hold out repositories, environments, and constraints; freeze evaluator definitions; log tool and retrieval access. How much of observed gain survives these controls?

### OQ-035 — How can evidence be reproduced independently?

Publish machine-readable task manifests, versioned MTUs, MTRs, validation logs, seeds, costs, and failure records where licensing and privacy permit. Can a third party reproduce the bounded claim without author assistance?

### OQ-036 — What results would cause MET to narrow or abandon a claim?

Examples include: no cost-adjusted benefit over strong baselines; repeated negative transfer; non-reproducible segmentation; uncalibrated residuals; failed independent validation; or collective relay that amplifies error. Are stop conditions defined before experimentation?

**Related:** [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md), [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md).

## 11. Research prioritization matrix

| Priority | Questions | Why first | Minimum credible artifact |
|---|---|---|---|
| **P0 — Decisive** | OQ-001–005, OQ-033–036 | Test whether explicit method learning adds measurable value | AI Coding benchmark, strong baselines, cost ledger, independent tests |
| **P1 — Structural** | OQ-006–013, OQ-018–020 | Improve the quality and safety of reusable method assets | MTU/MTR conformance suite, segmentation and negative-knowledge ablations |
| **P2 — Transfer and Relay** | OQ-014–017, OQ-021–028 | Test directional, cross-domain, and collective benefits | Chess/toy-game, mechanics, scheduling, multi-agent transfer studies |
| **P3 — Autonomous** | OQ-029–032 | Evaluate learning-to-learn only after lower-level gates | Bounded autonomous research loop with external evaluation |

A question's position in this table reflects **recommended research order**, not its importance in principle.

## 12. Suggested falsification-first experiments

### Experiment A — AI Coding transfer with negative controls

**Intervention:** MTU/MTR-aware transfer of a synchronous-to-asynchronous service method.  
**Controls:** LLM-only; retrieval; LLM + tools/tests; structured memory without MET.  
**Held-out changes:** cancellation races, idempotency, repository architecture, error semantics.  
**Primary endpoint:** independently validated transfer success at matched total cost.  
**Critical failure mode:** MET merely increases context length or test-time compute.

### Experiment B — Segmentation and residual ablation

**Intervention:** adaptive MTU boundaries with explicit Applicability/Transformation/Validation residuals.  
**Controls:** fixed chunks, procedural traces, flat retrieval.  
**Primary endpoint:** held-out transfer success per unit adaptation cost.  
**Critical failure mode:** excessive fragmentation or unstable method identities.

### Experiment C — Attractor-guided search in small games

**Intervention:** conditional Method Attractors plus DTR/CDE search.  
**Controls:** standard heuristic search, learned evaluation, unguided search.  
**Primary endpoint:** solved-position rate and search efficiency under equal budgets.  
**Critical failure mode:** attraction toward strategically losing configurations.

### Experiment D — Scoped negative knowledge

**Intervention:** typed NKR with condition-aware No Branch and reactivation.  
**Controls:** no negative memory; permanent blacklist; unconditional retry.  
**Primary endpoint:** fewer repeated failures without loss of recovered feasible solutions.  
**Critical failure mode:** false pruning or unbounded reactivation loops.

### Experiment E — Cross-agent method relay

**Intervention:** versioned MTU/MTR/evidence relay package with recipient-side validation.  
**Controls:** no sharing; free-text sharing; ordinary shared memory.  
**Primary endpoint:** new validated methods acquired per total collective cost.  
**Critical failure mode:** propagated invalid assumptions and verification overhead.

## 13. Open-question submission template

Future contributors may append questions using the following fields:

```yaml
id: OQ-037
short_title: "<descriptive title>"
status: unresolved  # unresolved | specified | prototype | validated | closed
priority: P1
claim_at_risk: "<which MET claim could be weakened>"
question: "<falsifiable question>"
assumptions: []
proposed_test: "<independent evaluation design>"
strong_baselines: []
primary_metric: "<pre-registered outcome>"
negative_controls: []
resource_budget: "<total end-to-end budget>"
possible_disconfirmation: "<what would count against the claim>"
related_documents: []
evidence_links: []
explicit_leftover: []
```

Do not mark a question **validated** without linking the evaluation artifact and its applicable scope. Do not remove a question merely because an initial experiment failed: revise its status and retain the negative evidence.

## 14. Interfaces to the MET repository

| Topic | Primary documents |
|---|---|
| Research premise and parameter/method complementarity | [MET-001](research/MET-001-From-Parameter-to-Method-Learning.md), [EXT-001](extensions/EXT-001-LLM-Latent-Method-Intelligence.md) |
| MTU and method slicing | [MET-002](research/MET-002-Method-Transfer-Units-and-Slicing.md), [SPEC-001](specifications/SPEC-001-Method-Transfer-Unit-IR.md), [EXT-002](extensions/EXT-002-Adaptive-Method-Segmentation.md) |
| Residual semantics | [MET-003](research/MET-003-Method-Transfer-Residual.md), [SPEC-002](specifications/SPEC-002-Method-Transfer-Residual.md) |
| Structural localization | [MET-004](research/MET-004-Structural-Method-Localization.md), [SPEC-003](specifications/SPEC-003-Method-Relation-and-Localization.md) |
| Directional transfer and strategy | [MET-007](research/MET-007-Directional-Method-Transfer.md), [SPEC-004](specifications/SPEC-004-Directional-Method-Transfer.md), [EXT-004](extensions/EXT-004-Method-Attractors-and-Strategy.md) |
| Learning loop and evidence | [MET-008](research/MET-008-Method-Learning-Loop-and-Relay.md), [SPEC-005](specifications/SPEC-005-Method-Learning-Loop.md), [SPEC-006](specifications/SPEC-006-Validation-and-Conformance.md) |
| Negative knowledge | [EXT-003](extensions/EXT-003-Negative-Knowledge-and-Reactivation.md) |
| Collective relay | [EXT-005](extensions/EXT-005-Collective-Method-Relay.md) |
| Autonomous method evolution | [EXT-006](extensions/EXT-006-Autonomous-Method-Evolution.md) |

## 15. Explicit leftover and release caution

At v0.1.0, the repository's architecture, examples, and proposed protocols should not be mistaken for an implemented, benchmarked MET runtime. In particular:

1. There is no repository-wide evidence here that MET beats modern LLM, retrieval, tool-using, or domain-specific systems.
2. The proposed MTU/MTR/relay schemas require independent implementation and conformance testing.
3. Cross-domain transfer and collective learning benefits are hypotheses, not measured outcomes.
4. Directional search has no general convergence guarantee merely because an attractor is defined.
5. Autonomous method evolution is a bounded research direction, not an established autonomous self-improvement capability.
6. Any future empirical claim should cite a reproducible artifact, report negative results, and state its scope and resource costs.

**Guiding principle:** *A research architecture earns credibility by making its most consequential uncertainties explicit, testable, and revisable.*

---

**Suggested next companion:** [`TESTABLE-HYPOTHESES.md`](TESTABLE-HYPOTHESES.md), followed by [`VALIDATION-ROADMAP.md`](VALIDATION-ROADMAP.md) and [`CLAIMS-AND-EVIDENCE.md`](CLAIMS-AND-EVIDENCE.md).

**License intent:** Apache-2.0 for repository materials, subject to the repository's actual `LICENSE` file and any third-party material notices.
