# CASE-001 — AI Coding Method Transfer: A Small-Gap, Verifiable MET Experiment

**Project:** MET — Method Evolution and Transfer  
**Artifact:** `cases/CASE-001-AI-Coding-Method-Transfer.md`  
**Version:** v0.1.0 (research case proposal)  
**Status:** Designed; experiments and reported results are not yet executed  
**Companions:** MET-001 through MET-008; SPEC-001 through SPEC-006  
**Principles:** Spec-First · Conformance-Before-Runtime · Residual-First · Validation-Before-Expansion · Explicit Leftover

---

## Abstract

This case proposes an experimentally tractable entry point for **Method Evolution and Transfer (MET)**: transferring a previously verified AI-coding method to a related but genuinely new software-engineering task. A model may already know how to implement a synchronous API, add an asynchronous wrapper, handle cancellation, or prevent duplicate submissions. The research question is not whether an LLM can write such code. It is whether a system that **extracts, structures, localizes, adapts, validates, and retains** a reusable Method Transfer Unit (MTU) can outperform appropriately equipped baselines on subsequent, held-out tasks.

The reference scenario migrates a synchronous request handler into an asynchronous, cancellable, idempotent workflow. It is deliberately small enough to test independently and rich enough to expose applicability, transformation, and validation residuals. The case specifies task families, method artifacts, a minimal transfer loop, test oracles, matched-budget baselines, ablations, negative-transfer controls, and reproducibility requirements. **No empirical advantage is claimed in this document.**

---

![Fig-005 — Structural Method Localization](../figures/Fig-005-Structural-Method-Localization.png)

*Figure 005. Structural method localization using typed relations, role alignment, and differential evidence.*

---

## 1. Why AI coding is the first MET case

AI coding is a useful first domain because requirements can often be expressed as contracts, implementation artifacts can be inspected, and correctness can be partially evaluated with executable tests. Prior solutions and method adaptations are also naturally versioned. Unlike an open-ended robotics or scientific-discovery task, a bounded API migration does not require a novel sensorimotor controller or uncertain physical oracle.

This convenience must not be mistaken for a trivial learning problem. An LLM with tool access, repository context, tests, and ordinary memory may already perform extremely well. MET must therefore demonstrate **incremental value beyond these capabilities**, not merely produce a successful implementation.

### 1.1 Research questions

1. Can a validated coding procedure be represented as a bounded MTU without losing critical assumptions?
2. Can structural localization retrieve the right method for a new task more reliably than ordinary semantic retrieval?
3. Can explicit Method Transfer Residuals (MTRs) improve adaptation, failure diagnosis, or validation efficiency?
4. Can retaining a verified method improve performance on **future unseen variants**, after storage, retrieval, and verification costs are counted?
5. Under which conditions does method reuse cause **negative transfer**, and can MET recognize those conditions before deployment?

### 1.2 Scope and non-goals

**In scope:** small-gap interface migrations, bounded state-machine changes, code transformations, tests, method extraction, evidence records, and controlled transfer evaluation.

**Out of scope for v0.1.0:** production deployment, arbitrary repository-wide refactoring, formal proof of all concurrent executions, autonomous model weight updates, claims about internal LLM representations, and claims of open-ended self-improvement.

## 2. Reference problem: synchronous to asynchronous request processing

### 2.1 Source task (Task A)

A service exposes a synchronous operation:

```python
def submit_order(request: OrderRequest) -> OrderResult:
    """Validate, execute, and return a result or raise a typed error."""
```

A successful source implementation satisfies:

- input validation occurs before side effects;
- a valid request produces a result consistent with the service's business rules;
- an invalid request produces a typed error without committing a side effect;
- repeated calls are handled according to the source API's documented semantics;
- failures are observable and do not silently corrupt state.

**Important:** This is a *conceptual* interface, not a complete executable example. The source contract must be concretized in the experiment fixture.

### 2.2 Target task (Task B)

The target service must expose an asynchronous job API:

```python
async def submit_order(request: OrderRequest, idempotency_key: str) -> JobReceipt:
    """Accept or deduplicate a request and return a durable job receipt."""

async def get_job(job_id: str) -> JobStatus:
    """Report the current job state and, when available, the result."""

async def cancel_job(job_id: str) -> CancellationResult:
    """Request cancellation under explicitly specified state rules."""
```

The target must preserve business invariants while introducing:

1. **Asynchrony:** request acceptance and execution are separated.
2. **Idempotency:** the same key and equivalent payload must not trigger duplicate business effects within the declared retention scope.
3. **Cancellation:** cancellation is best-effort unless the fixture defines a stronger guarantee; a cancellation request must not falsely claim that a committed effect was undone.
4. **State transitions:** the job lifecycle is explicit and validated.
5. **Failure handling:** retry, timeout, crash recovery, and partial completion have defined behavior.
6. **Observability:** receipt, status, and error paths provide traceable outcomes.

The target fixture must define the precise semantics of key reuse with *different* payloads, cancellation races, persistence, and retry. Otherwise the task is underspecified and results cannot be compared fairly.

### 2.3 Example state machine

A candidate state machine is:

```text
ACCEPTED -> QUEUED -> RUNNING -> SUCCEEDED
                  \         \-> FAILED
                   \-> CANCELLED
RUNNING -> CANCEL_REQUESTED -> CANCELLED | SUCCEEDED | FAILED
```

This diagram is illustrative. Each edge must have an explicit guard and a specified observable effect. In particular, `CANCEL_REQUESTED -> SUCCEEDED` may be valid if the operation completed before cancellation took effect. The test oracle must not assume that cancellation always succeeds.

## 3. What is transferred: a method, not just code

A source code patch is an implementation artifact. A transferable method additionally records *why and when* a transformation is appropriate.

A candidate **MTU-CODE-ASYNC-001** can encode:

| MTU field | Proposed value |
|---|---|
| Goal | Migrate a synchronous operation into a job-based asynchronous interface while preserving specified invariants |
| Source conditions | Typed request/response contract; identifiable side effects; explicit error semantics |
| Entry conditions | Source behavior characterized by tests; target semantics available |
| Transformation | Separate acceptance from execution; introduce durable job state; add idempotency and cancellation handling |
| Invariants | No duplicate committed effect for an equivalent idempotency request; valid state transitions; no false cancellation guarantee |
| Exit conditions | Target contract and concurrency tests pass; unresolved limits recorded |
| Relations | `refines` source method; `depends_on` job store and effect boundary; `transfers_to` target variant |
| Residuals | Applicability, transformation, and validation gaps recorded independently |
| Evidence | Source tests, target tests, test run identifiers, environment versions, failures |
| Status | Proposed until independently tested; scoped validation after tests |

This MTU may contain pseudocode, code patches, checklists, state diagrams, parameterized templates, or links to tests. It does **not** require the full implementation to fit into a single text blob.

### 3.1 Three complementary slices

**Execution slice:** request acceptance → job scheduling → execution → status publication.

**State–constraint slice:** idempotency-key reservation, state transition, side-effect commit, cancellation decision, retry boundary.

**Learning-history slice:** initial proposal → observed race failure → revised atomicity rule → regression test → validated revision.

A learning-history slice records the change to the *method*, not merely a timestamp in a program trace. This distinction is central to MET-002.

### 3.2 Method identity and granularity

An MTU should be stable enough to retrieve but narrow enough to state its assumptions. A generic “make code asynchronous” method is likely too broad; a method that merely renames `def` to `async def` is too shallow. The unit proposed here centers on **a stateful request-to-job transformation with explicit effect and cancellation boundaries**. Alternative segmentations should be compared experimentally rather than presumed optimal.

## 4. Method Transfer Residuals (MTRs)

An MTR is a recorded gap between a method's demonstrated conditions and a new task's requirements. It is not equivalent to a generic exception or a failed unit test.

### 4.1 Applicability residual

**Question:** Is this method valid for the target environment?

Examples:

- The source method assumes a transactional database; the target uses an eventually consistent store.
- The source operation is reversible; the target performs an irreversible external payment.
- The method assumes one worker; the target has multiple concurrent workers.
- The source idempotency scope is process-local; the target requires cross-restart guarantees.

An applicability gap should be resolved or explicitly excluded before asserting transfer success.

### 4.2 Transformation residual

**Question:** Which method steps must change?

Examples:

- Introduce atomic key reservation and effect-commit coordination.
- Replace a local queue with a durable scheduler.
- Add a state transition for cancellation races.
- Move validation before job acceptance or document deferred validation semantics.

The bridging candidate must name the changed component and the invariant it is intended to preserve.

### 4.3 Validation residual

**Question:** What remains unproven after the transformation?

Examples:

- A unit test passes but cross-process duplicate execution remains untested.
- Cancellation tests cover queued jobs but not jobs in the commit window.
- A retry test does not simulate a crash between effect commit and status persistence.
- A proposed patch passes generated tests but fails a hidden adversarial suite.

A validation residual cannot be closed by an LLM's confidence statement. It requires a traceable test, proof, or independently specified domain check.

### 4.4 Example residual ledger

| ID | Type | Condition | Proposed bridge | Evidence gate | Initial status |
|---|---|---|---|---|---|
| MTR-A01 | Applicability | Multi-worker target; source assumes single worker | Establish distributed reservation semantics | Concurrent-worker fixture | Identified |
| MTR-T01 | Transformation | Cancellation may race with commit | Guard transitions; expose honest cancellation result | Race-oriented tests | Bridge proposed |
| MTR-V01 | Validation | Crash window not covered | Fault-injection tests | Crash/restart replay | Open |
| MTR-A02 | Applicability | Irreversible external side effect | Require external idempotency or compensating policy | Contract review and integration test | Identified |

**No Branch:** If a target lacks the primitives needed to guarantee an invariant, that method branch may be rejected *under stated assumptions*. It must not be labeled universally impossible. If the environment gains a transactional store or an external idempotency API, the branch may be reopened.

## 5. Structural localization: selecting the candidate method

A new coding task may be worded differently while sharing an underlying structure. For example, “convert upload processing to background jobs” may share the request-to-job pattern, whereas “stream real-time audio” may use async syntax but not the same transaction and idempotency structure.

A proposed localization pipeline is:

```text
Target task + explicit contracts
        |
        v
UTN role/type alignment
        |
        v
MTU candidate retrieval
        |
        v
MRG / Calling Graph dependency inspection
        |
        v
Differential localization of changed assumptions
        |
        v
Residual-aware ranking
        |
        v
Candidate adaptation + independent validation
```

**UTN** maps role-level concepts such as request, job, effect, cancellation, receipt, and idempotency key; it must not treat lexical equivalence as semantic equivalence.

**MRG** represents `depends_on`, `refines`, `substitutes`, and `transfers_to` relations with versioned conditions and evidence.

**Calling Graph** identifies where an interface change propagates through callers, callbacks, persistence, and error handlers.

**Differential Trees** localize changed contract nodes and affected subtrees rather than treating the whole repository as one undifferentiated prompt.

**Scoring** ranks candidates by applicability, evidence, expected adaptation cost, and uncertainty. High score is a retrieval hypothesis, not validation.

### 5.1 Minimal viable implementation

Phase A need not implement full UTN, CDE, or an elaborate MRG. It may use typed metadata, a small method registry, a dependency graph, a residual checklist, and a test runner. Later experiments can isolate the added value of each richer structure.

## 6. The MET coding-transfer loop

### Step 0 — Freeze the experiment

Pre-register source tasks, target families, data split, tool access, model versions, evaluation budgets, and metrics. Seal hidden tests before generating or refining candidate methods.

### Step 1 — Observe and characterize source success

Provide the model with source specifications, tests, and a reference implementation or successful execution trace. Ask it to propose a reusable method description. Independently inspect whether the method's stated preconditions and invariants match the source evidence.

### Step 2 — Extract and register an MTU

Create a versioned MTU with goal, entry conditions, transformation, invariants, relations, provenance, and evidence status. Do not mark the MTU as broadly validated merely because Task A passes.

### Step 3 — Present a held-out target

Introduce Task B from a previously unseen fixture or variant. Only task-appropriate information and pre-approved MTU records may be retrieved. Prevent access to hidden test outcomes or reference solutions.

### Step 4 — Localize and characterize residuals

Select candidate MTUs; produce an applicability checklist and MTR entries. If no suitable candidate exists, the system may abstain and fall back to ordinary LLM coding. Record the fallback rather than hiding it.

### Step 5 — Bridge and generate

Use the LLM or a code transformation tool to propose changes. A small-gap bridge may consist of a patch, state-machine refinement, or changed test plan. CDE-style multi-candidate search is optional and should be evaluated against its added cost.

### Step 6 — Execute and independently validate

Run compilation, static checks, contract tests, concurrency tests, and hidden tests. The evaluation oracle is defined outside the candidate generator. Record test outcomes, time, tokens, tool calls, and failure traces.

### Step 7 — Consolidate or reject

If the declared evidence gate is satisfied, promote the MTU revision **only for the verified scope**. Otherwise retain the failed candidate, open residuals, and relevant negative knowledge. Keep rejected branches condition-scoped and reactivatable.

### Step 8 — Relay and test retention

Package the method, provenance, residuals, validation evidence, and unresolved issues for another task or agent. Measure whether the accumulated record improves future held-out tasks without leaking target answers.

## 7. Task family and dataset construction

A single source/target pair cannot establish transfer or learning. The case therefore proposes a **family** of small-gap migrations with controlled variation.

| Variant | Shift from source | Principal stressor |
|---|---|---|
| V1 | In-memory queue to durable queue | Restart semantics |
| V2 | Single worker to multiple workers | Atomic idempotency |
| V3 | Reversible operation to irreversible side effect | Commit/cancel boundary |
| V4 | Short job to long-running job | Cancellation responsiveness |
| V5 | Same semantics, renamed domain entities | Semantic role alignment |
| V6 | Same API, altered failure semantics | Applicability detection |
| V7 | Different programming language or framework | Representation independence |
| V8 | Superficially similar async task with incompatible semantics | Negative-transfer detection |

### 7.1 Split design

- **Source/train:** method extraction and initial verification.
- **Development:** tune extraction prompts, metadata, and ranking; no final claims.
- **Held-out test:** unseen variants and repositories with hidden or sealed oracles.
- **OOD test:** changed concurrency model, storage semantics, language, or external side effects.
- **Retention test:** later tasks evaluated after controlled accumulation of validated MTUs.

Splits should be grouped by **semantic transformation family**, not merely random file names. Otherwise near-duplicate code may make memorization appear to be transfer.

### 7.2 Contamination controls

Record repository origin, commit hash, generation procedure, and fixture versions. Where feasible, generate private or newly synthesized variants after the model and method prompts are frozen. Do not assume that publicly available benchmark tasks are absent from LLM pretraining. Report any unavoidable uncertainty.

## 8. Independent evaluation oracle

The evaluator should combine several layers:

1. **Build and static checks:** syntax, types, imports, declared API compatibility.
2. **Functional tests:** acceptance, success, validation failure, status lookup.
3. **Property-based tests:** invariants across generated request sequences.
4. **Concurrency tests:** same-key simultaneous submissions, cancellation races, multiple workers.
5. **Fault injection:** worker crash, restart, queue retry, persistence interruption.
6. **Adversarial tests:** same key with conflicting payload, delayed effects, stale status reads.
7. **Resource checks:** bounded memory, retry storms, excessive queue growth where relevant.
8. **Manual review or formal analysis:** unresolved correctness claims that tests alone cannot establish.

A passing finite test suite establishes **scoped evidence**, not universal correctness. Some exactly-once effects cannot be guaranteed without cooperation from the underlying external system; the target contract must state what is actually guaranteed.

### 8.1 Core properties

For a fixture that promises idempotent committed effects:

$$
\forall k,p:\quad \mathrm{CommittedEffects}(k,p)\leq 1
$$

within the declared scope, assuming the specified storage and external-effect guarantees.

For job transitions:

$$
(s_t,s_{t+1})\in E_{\mathrm{allowed}}
$$

for every observed state transition.

For cancellation, the observable result must agree with the actual commit/cancellation state. **A request to cancel is not proof of cancellation.**

## 9. Baselines and ablations

A valid experiment compares MET against capable alternatives with equivalent access to task information and tools.

| Arm | Description | Why it matters |
|---|---|---|
| B0 | LLM-only, no external memory | Minimal reference |
| B1 | LLM + repository retrieval | Controls for context retrieval |
| B2 | LLM + tests and execution tools | Controls for feedback-driven coding |
| B3 | LLM + generic persistent notes or exemplars | Controls for ordinary memory |
| B4 | LLM + structured method cards, no MTR/SML | Controls for explicit templates |
| M1 | LLM + MTU + MTR + basic localization + validation ledger | Minimal MET |
| M2 | M1 + MRG/differential localization | Structural increment |
| M3 | M2 + directional scoring/CDE search | Exploratory increment, optional |

All arms should use the same base model where possible, equivalent test access, matched maximum cost or compute budgets, and the same task split. Report both **budget-matched** and **quality-at-cost** results. A system that uses more tests or tokens must not be credited with structural learning merely because it spent more resources.

### 9.1 Required ablations

- Remove MTU metadata but retain the same examples.
- Remove MTR tracking but retain retrieval and tests.
- Replace structural localization with ordinary semantic retrieval.
- Remove validated failure/No Branch memory.
- Remove persistent consolidation while keeping in-context examples.
- Randomize or corrupt method-to-task associations as a negative control.
- Compare fixed versus adaptive method slicing when enough data exist.

## 10. Metrics and evidence thresholds

### 10.1 Primary outcomes

- **Held-out task success rate:** fraction satisfying all predeclared correctness gates.
- **Transfer lift:** difference in held-out success relative to the strongest relevant baseline.
- **Cost-adjusted effectiveness:** success as a function of tokens, wall-clock time, test executions, and compute.
- **Learning-curve gain:** improvement across task rounds attributable to accumulated verified methods.
- **Negative-transfer rate:** fraction where reuse degrades outcome compared with the matched non-transfer arm.

### 10.2 Secondary outcomes

- Time to first valid patch and to final verified patch.
- Number of failed candidates or test cycles.
- Applicability-residual detection precision/recall against expert-labeled fixtures.
- MTR closure rate with independently linked evidence.
- Method retrieval precision and calibration.
- Reuse frequency versus actual reuse benefit.
- Cross-repository and cross-language transfer performance.
- Evidence-package completeness and reproducibility.

### 10.3 Statistical reporting

Predefine sample sizes and success criteria before viewing held-out results. Use paired tasks or repeated seeds where appropriate; report uncertainty intervals, absolute effect sizes, and all failed runs. Do not declare an improvement from one favorable example. If many variants and metrics are explored, identify exploratory analyses and account for multiple comparisons when making confirmatory claims.

A useful primary estimand is:

$$
\Delta_{\mathrm{transfer}}
=\mathbb{E}[Y_{\mathrm{MET}}-Y_{\mathrm{baseline}}]
$$

where $Y$ is the pre-registered success measure on held-out tasks, under matched budgets and comparable information access.

**Persistent method learning** requires a further contrast: systems with accumulated, validated method experience versus otherwise equivalent systems without that accumulated experience, tested on later unseen tasks.

## 11. Conformance and claim gates

This case adopts the distinctions of SPEC-006:

| Gate | Required evidence | What may be claimed |
|---|---|---|
| V0 — Proposed | Documented hypotheses and planned tests | Research proposal only |
| V1 — Structural | MTU/MTR records satisfy declared schema checks | Representation conformance |
| V2 — Task | Target implementation passes scoped independent tests | Task success under test scope |
| V3 — Transfer | Held-out controlled comparison shows attributable benefit | Transfer effectiveness in measured domain |
| V4 — Persistent learning | Accumulated methods improve later held-out performance | Persistent method-learning delta in measured domain |
| V5 — Autonomous evolution | Learning procedure itself improves under independent controls | Scoped autonomous method-evolution evidence |

Passing V1 or V2 is not evidence of V3 or V4. This case targets **V1–V3 initially**; V4 is a follow-on objective. V5 is outside the initial case.

### 11.1 Proposed case-specific conformance checks

**CC-001** — Every MTU has a unique ID, version, declared goal, applicability scope, and provenance.  
**CC-002** — Every target task has a frozen, independently specified correctness oracle.  
**CC-003** — The source method's validated scope is not silently generalized to the target.  
**CC-004** — Applicability, transformation, and validation residuals are distinguishable.  
**CC-005** — Every residual closure references an inspectable evidence record.  
**CC-006** — Each proposed bridge identifies changed components and affected invariants.  
**CC-007** — Every candidate execution records model/tool versions, budgets, and outcomes.  
**CC-008** — Hidden tests and reference solutions are not exposed during candidate generation.  
**CC-009** — Negative transfer and abstention/fallback outcomes are reported.  
**CC-010** — No Branch records include premises, scope, and a reactivation condition.  
**CC-011** — Relay packages include known limitations and open validation residuals.  
**CC-012** — Claims use the highest evidence gate actually passed, not the intended gate.  
**CC-013** — The strongest appropriate retrieval/tool/memory baselines are included.  
**CC-014** — Storage, retrieval, testing, and adaptation costs are included in comparisons.  
**CC-015** — Any human intervention is logged and made comparable across arms.  
**CC-016** — Method-learning claims are evaluated on later held-out tasks, not source replay.

These are **proposed research conformance checks**, not an implemented certification program.

## 12. Worked hypothetical trace (illustrative, not a result)

The following trace demonstrates the intended record structure. It is **not evidence that an experiment was run**.

```yaml
experiment_id: MET-CASE-001-DEMO
status: illustrative_only
source_task: sync_order_handler
target_task: async_order_handler_multi_worker
method:
  id: MTU-CODE-ASYNC-001
  version: 0.1.0
  evidence_status: source_scoped_only
localization:
  candidate_selected: MTU-CODE-ASYNC-001
  rationale: request_to_job_state_machine
residuals:
  - id: MTR-A01
    type: applicability
    issue: multi_worker_atomicity_not_established
    status: open
  - id: MTR-T01
    type: transformation
    issue: cancellation_commit_race
    status: bridge_proposed
  - id: MTR-V01
    type: validation
    issue: crash_recovery_unverified
    status: open
candidate_patch:
  status: proposed
validation:
  oracle_version: not_executed
  tests_run: 0
  result: not_tested
learning_ledger:
  promoted: false
  relay_ready: false
explicit_leftovers:
  - specify_external_effect_idempotency_contract
  - implement_fault_injection_oracle
  - run_budget_matched_baselines
```

### 12.1 What would constitute a successful bridge?

Suppose the generated patch introduces a durable job record, a unique idempotency reservation, and a cancellation state machine. Even if normal-path tests pass, MTR-V01 remains open until crash/restart behavior is tested. If multi-worker atomicity fails, the candidate must be rejected or narrowed in scope. Only after the specified independent gates pass may a revised MTU be recorded as verified for that fixture's conditions.

## 13. Failure modes and critical interpretation

### 13.1 Template reuse masquerading as learning

A stored patch template can improve coding performance without demonstrating that the system learned a generalizable method. This is still useful engineering, but the claim must match the evidence. Compare against structured templates and generic memory.

### 13.2 Benchmark leakage and near duplicates

If held-out tasks differ only in names or comments, gains may reflect retrieval of an almost identical solution. Group splits by transformation semantics and report similarity audits.

### 13.3 Self-verification and oracle contamination

An LLM generating its own tests may omit its own failure modes. Independent hidden tests, property checks, and external reviews reduce but do not eliminate this risk.

### 13.4 Overfitting to residual labels

A rich residual taxonomy may become an annotation exercise that consumes more time than it saves. Measure the net gain from MTR tracking against the cost of producing and maintaining it.

### 13.5 False No Branch

A method rejected under one storage model may become valid after adding an atomic reservation primitive. Persist the failed conditions and reactivation trigger, not a permanent prohibition.

### 13.6 Unbounded complexity

Full UTN, MRG, CDE, and autonomous AQSI integration could overwhelm the first experiment. Start with the smallest registry and residual ledger that permit falsifiable comparisons.

### 13.7 Apparent positive feedback without future benefit

A system may continually generate MTUs and close residual tickets while failing to improve later unseen tasks. Track learning curves and the marginal utility of each new method artifact.

## 14. Incremental implementation roadmap

### Phase A — Fixture and oracle

Create a small reference service, freeze the synchronous contract, define the asynchronous target, and implement hidden functional/concurrency/fault-injection tests. Establish baseline performance before building elaborate MET machinery.

**Deliverable:** reproducible task bundle and independent evaluation script.

### Phase B — Minimal MTU + MTR

Extract one or more source methods, serialize typed metadata, record residuals, and implement a lightweight registry and learning ledger.

**Deliverable:** candidate MTU package with evidence links and schema checks.

### Phase C — Controlled transfer

Evaluate on held-out variants with matched-budget LLM/tool/retrieval/memory baselines. Test whether residual-aware retrieval and bridging improve outcomes.

**Deliverable:** pre-registered results, negative-transfer cases, ablation report.

### Phase D — Persistence and Relay

Allow only independently validated method revisions to enter the reusable registry. Test later unseen tasks and transfer to a second agent or environment without granting hidden answer access.

**Deliverable:** learning-curve analysis and reproducible Relay package.

### Phase E — Optional structural expansion

Add richer UTN mappings, MRG traversal, differential trees, directional scoring, or CDE search only where measured residuals justify their cost.

**Deliverable:** component-specific incremental evidence or explicit negative findings.

## 15. Relay package specification

A recipient should be able to inspect, reproduce, challenge, or extend the experiment without assuming the authors' conclusions. The minimal package includes:

```text
CASE-001-relay/
├── CASE-001-AI-Coding-Method-Transfer.md
├── tasks/
│   ├── source-contract.md
│   ├── target-contracts.md
│   └── split-manifest.json
├── methods/
│   └── MTU-CODE-ASYNC-001.yaml
├── residuals/
│   └── residual-ledger.jsonl
├── validation/
│   ├── oracle-manifest.md
│   ├── conformance-report.json
│   └── results.csv
├── baselines/
│   └── experiment-protocol.md
├── provenance/
│   └── environment-lock.md
└── EXPLICIT-LEFTOVERS.md
```

This is a **proposed layout**, not a claim that these files exist in the current repository. Raw private data, credentials, and secrets must not be included in Relay packages.

## 16. Testable hypotheses

**H1 — Representation:** A bounded MTU can preserve the task-relevant preconditions, transformations, invariants, and evidence needed to adapt a method across at least some held-out coding variants.

**H2 — Localization:** Residual-aware structural retrieval improves candidate selection or reduces adaptation cost relative to matched semantic retrieval on appropriately varied tasks.

**H3 — Bridge quality:** Explicit MTR tracking improves the detection and repair of contract-breaking adaptations compared with an otherwise equivalent tool-using LLM.

**H4 — Negative transfer:** Applicability gating reduces harmful reuse on superficially similar but semantically incompatible tasks.

**H5 — Persistence:** Retaining validated MTUs improves performance or learning efficiency on later unseen tasks relative to a matched no-persistence control.

**H6 — Cost:** Any measured quality gain remains meaningful after extraction, storage, retrieval, test, and maintenance costs are included.

**H7 — Segmentation:** State–constraint and learning-history slices provide incremental value over execution-only slices on at least one task family.

**H8 — Relay:** A second agent can reuse a transferred method package with reproducible, scoped benefit without relying on undisclosed context from the original agent.

Each hypothesis is falsifiable; null and negative outcomes must be retained.

## 17. Open questions

1. What is the smallest MTU representation that improves transfer without becoming a verbose prompt template?
2. When does explicit residual annotation pay for its own cost?
3. How should methods be indexed when code structure and business semantics disagree?
4. How much method extraction should be automated versus reviewed by humans?
5. Can hidden-test leakage be prevented while still allowing iterative validation?
6. How should a method record represent probabilistic reliability under concurrency?
7. Can a failed transfer be localized to method mismatch rather than generator weakness?
8. How should MTU versions be invalidated after dependencies or frameworks change?
9. When does direction-based search add value beyond ordinary coding agents and test feedback?
10. What constitutes persistent learning when the base model weights remain fixed?

## 18. Explicit leftovers for v0.1.0

The following items are intentionally **not completed** by this research case:

- [ ] Implement and publish a concrete reference repository and source/target fixtures.
- [ ] Define a machine-validated MTU schema aligned with SPEC-001.
- [ ] Define an MTR schema and lifecycle validator aligned with SPEC-002.
- [ ] Freeze hidden tests and establish independent concurrency/fault-injection oracles.
- [ ] Pre-register sample sizes, budgets, primary metrics, and acceptance thresholds.
- [ ] Run LLM-only, retrieval, tool, memory, and MET comparison arms.
- [ ] Perform semantic-family and OOD splits with contamination audits.
- [ ] Measure persistent learning over multiple task rounds.
- [ ] Audit negative transfer, false No Branch decisions, and reactivation.
- [ ] Package results and provenance for independent Relay.

These leftovers are research obligations, not evidence of completed implementation.

## 19. Connections to the MET research program

- **MET-001:** parameter learning and explicit method learning are complementary; this case does not require weight updates.
- **MET-002 / SPEC-001:** execution, state–constraint, and learning-history slices define what the MTU retains.
- **MET-003 / SPEC-002:** applicability, transformation, and validation residuals organize transfer gaps.
- **MET-004 / SPEC-003:** UTN, MRG, Calling Graph, and differential localization support candidate selection and change-impact analysis.
- **MET-005:** LLMs provide a powerful implicit method prior and a demanding baseline, not an independent correctness oracle.
- **MET-006:** this case targets compositional learning first, with exploratory method modification as a measured extension.
- **MET-007 / SPEC-004:** directional scoring is optional for this small-gap case and must justify its incremental complexity.
- **MET-008 / SPEC-005:** validated methods, failures, and evidence are consolidated into a persistent Learning Ledger and Relay package.
- **SPEC-006:** validation gates, strong baselines, and claim discipline govern all reported outcomes.

## 20. Related work and positioning

This proposal is adjacent to established research on program synthesis, retrieval-augmented code generation, software testing, agentic coding, hierarchical planning, reusable skills, and continual learning. For orientation, relevant examples include:

- Sutton, Precup, and Singh (1999), *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning* — reusable temporally extended actions (options).
- Ellis et al. (2021), *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning* — reusable learned program abstractions.
- Wang et al. (2023), *Voyager: An Open-Ended Embodied Agent with Large Language Models* — skill libraries and iterative environment feedback.
- Chen et al. (2021), *Evaluating Large Language Models Trained on Code* — code-generation evaluation and functional correctness.
- Jimenez et al. (2024), *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* — repository-level software engineering evaluation.

MET's proposed distinguishing emphasis is the **joint, evidence-aware representation of method units, transfer residuals, structural localization, and persistent relay**. This is a research design claim, not a demonstrated novelty or superiority claim. A rigorous related-work review and direct empirical comparison remain necessary.

## 21. Conclusion

AI coding offers MET a disciplined first experiment: familiar methods, explicit interfaces, bounded transformations, executable validation, and measurable transfer to unseen variants. The key challenge is not generating an asynchronous wrapper. It is showing that **verified method experience, represented with its assumptions and residuals, improves future problem solving beyond what strong LLM agents, retrieval, tests, and generic memory already provide**.

The smallest credible success would be a reproducible, cost-accounted transfer gain on held-out tasks. A stronger success would demonstrate that accumulated MTUs improve later learning efficiency. Both outcomes require independent evidence. Until then, CASE-001 remains a testable Relay proposal rather than a validated MET result.

---

**Relay note:** Preserve failed branches, assumptions, versioned evidence, and explicit leftovers alongside successful method records. Future researchers should be able to reproduce the result—or demonstrate its limits—without trusting the originating agent's narrative.
