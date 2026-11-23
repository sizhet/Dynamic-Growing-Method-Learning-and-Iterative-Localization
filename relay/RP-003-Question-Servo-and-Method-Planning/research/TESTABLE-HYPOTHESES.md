# RP-003 — Testable Hypotheses

**Project:** Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Document:** `research/TESTABLE-HYPOTHESES.md`  
**Version:** 0.1.0 (research protocol; proposed)  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed; experiments not yet executed  
**License:** Apache-2.0

## 1. Purpose and epistemic status

This document translates RP-003 design claims into falsifiable hypotheses and small, reproducible experiments. It does **not** report empirical findings. Specifications and worked examples demonstrate intended behavior, not measured superiority. An experiment is successful as research when it discriminates hypotheses, including when it rejects the proposed mechanism.

The near-term objective is **Minimum Viable Structure, Maximum Observable Learning**. Prioritize a functioning, bounded loop over architectural completeness. Question generation, self-evolving Servo governance, contour flooding, and sophisticated CEVI implementations remain optional research tracks rather than prerequisites for the MVP.

## 2. Research questions

1. Can the minimum method-learning loop reliably preserve provenance, validation outcomes, and reusable transitions?
2. Under equal search budgets, when does adaptive granularity/perspective selection outperform fixed search?
3. Does two-stage planning improve feasible execution plans, and when does backward revision help?
4. Does SOS transition retrieval add value beyond state-only and operation-only retrieval?
5. Can scoped negative evidence reduce false transfer without eliminating useful candidates?
6. What can be learned from failures, and which additional components are justified by evidence?

## 3. Shared experimental contract

### 3.1 Experimental units

Use **task instance × seeded trial × method configuration** as the primary unit. Start with deterministic toy scheduling and dependency-graph tasks; add a second domain only after the single-domain harness is stable. Store each task's constraints, objective, accepted outputs, available operations, and authorized actions in a versioned fixture.

Recommended initial task suite:

- **S1 — Feasible improvement:** three jobs on two machines; a legal reassignment improves makespan from 7 to 5.
- **S2 — Hard constraint conflict:** the apparently best reassignment violates machine compatibility.
- **S3 — No beneficial move:** all feasible moves fail to improve the objective.
- **S4 — Misleading analogy:** a historical transition resembles the desired delta but its preconditions do not hold.
- **S5 — Planning contradiction:** an ActionGraph cannot satisfy a TaskGraph assumption without revising a non-user-owned planning choice.
- **S6 — Budget exhaustion:** useful candidates exist beyond the permitted search horizon.

These are **proposed fixtures**, not previously observed measurements. Provide machine-readable fixture files before claiming a reproducible benchmark.

### 3.2 Controls and comparability

Hold task data, permitted operations, candidate corpus, model version, prompts (where comparable), validation oracle, hardware/runtime settings, and resource budget constant. Randomize task order and use paired seeds. Record LLM tokens, retrieval calls, candidate evaluations, wall time, and estimated monetary cost separately; do not treat one as an interchangeable proxy for another. When deterministic search is used, repeatability checks replace redundant stochastic trials.

A candidate is not a success until the independent validator confirms authorization, hard constraints, and objective criteria. Search relevance, feasibility, and validated improvement must remain separate fields.

### 3.3 Pre-registration and reporting

Before each run, freeze fixture IDs, corpus snapshot, budget, stopping rules, primary metric, baseline, and exclusion criteria. Use development fixtures for tuning and held-out fixtures for comparison. Report all attempts, including `no_match`, `budget_exhausted`, invalid plans, and negative transfers. Present uncertainty intervals for aggregate comparisons; avoid significance claims with only a handful of toy cases.

## 4. Hypothesis registry

The following thresholds are **proposed engineering decision rules**, not predicted results. They may be adjusted only before test-set execution and with a logged rationale.

| ID | Testable hypothesis | Primary comparison | Primary outcome | Falsifying observation |
|---|---|---|---|---|
| H-001 | A minimal six-role logical loop can complete end-to-end with traceable artifacts | RP-003 loop vs manually connected scripts | Valid end-to-end completion and trace integrity | Required messages or provenance cannot be reconstructed |
| H-002 | Adaptive Servo improves valid candidate yield per search cost | Adaptive vs fixed coarse/fine | Validated candidates per 100 evaluations | No improvement or worse cost-adjusted yield |
| H-003 | Perspective switching helps when the initial perspective is misleading | Adaptive with vs without switching | Valid Recall@k | Equal or lower recall at equal budget |
| H-004 | Granularity refinement is more efficient than always-fine search on mixed-difficulty tasks | Coarse-to-fine vs always-fine | Search cost to first valid candidate | No saving, or increased missed candidates |
| H-005 | Bounded search produces predictable termination without silent success | Budget-enforced vs unbounded prototype | Termination compliance | Exceeded budget or falsely reported completion |
| H-006 | Two-stage planning improves plan feasibility over one-shot planning | TaskGraph→ActionGraph vs one-shot | Validated feasible-plan rate | No gain under matched resources |
| H-007 | Backward ActionGraph→TaskGraph revision repairs some planning contradictions | Revision enabled vs disabled | Recovered feasible instances | No additional recoveries or unauthorized changes |
| H-008 | Independent validation reduces false acceptance | With vs without independent validator | False acceptance rate | No reduction or validator misses injected violations |
| H-009 | Transition-aware SOS retrieval improves useful method recall | Transition vs state-only/operation-only | Valid Transfer Recall@k | No improvement on held-out tasks |
| H-010 | CEVI-style context checks reduce false transfer | Context-gated vs raw similarity | False-transfer rate | Equal/higher false transfers or unacceptable recall loss |
| H-011 | Scoped negative evidence improves precision without global over-pruning | Scoped vs global exclusion vs none | Precision@k and valid recall | Precision does not improve or recall collapses |
| H-012 | Archiving failed SOS transitions improves subsequent avoidance of repeated mistakes | Failure archive on vs off | Repeat-invalid-operation rate | No decrease on related follow-up tasks |
| H-013 | Explicit provenance enables faithful replay and failure localization | Full trace vs minimal logs | Replay fidelity / localization time | Inability to reproduce decisions or locate failures |
| H-014 | Autonomous question proposals can surface valuable tasks under governance gates | Generated vs human-only candidate pool | Validated useful questions per budget | No added useful questions or governance breaches |
| H-015 | Servo policy updates can improve search while preserving safety and rollback | Frozen policy vs controlled updates | Held-out utility under invariants | No improvement, regression, or rollback failure |
| H-016 | Perspective contour clustering provides distinct value beyond simpler grouping | Contour method vs nearest-neighbor/hierarchical | Retrieval diversity and valid recall | No improvement after cost normalization |

## 5. Tier A — MVP conformance and feasibility

### H-001 — Minimum loop completeness

**Mechanism.** A single orchestrator may implement six logical roles: Question Source, Planning, Servo, Execution Adapter, Validation, and Archive. Physical separation is not required.

**Procedure.** Run S1–S6 through RootTask → TaskGraph → ServoSearch → ActionGraph → sandbox execution → validation → MethodExperience archive. Use the envelope and artifacts in `SPEC-001`; require cross-references and revision lineage.

**Acceptance gate.** All schema and authorization conformance tests pass; 100% of completed and failed trials have resolvable `trace_id`, artifact references, terminal status, and validator record. A single missing terminal status fails the gate.

**What this does not prove.** It does not establish that the architecture is optimal or that the learned method transfers.

### H-005 — Bounded termination

**Procedure.** Inject `max_search_steps=0/1/3`, no-match corpora, timeouts, and invalid candidate payloads. Count attempted searches and candidate evaluations before and after each boundary.

**Acceptance gate.** Zero unauthorized actions, zero budget overruns, zero cases where `budget_exhausted` or `no_match` is reported as validated success. Record whether limits are strict or best-effort for external model latency.

### H-008 — Independent validation

**Procedure.** Inject incompatible-machine assignments, broken precedence constraints, forged objective scores, missing evidence, and action attempts outside `simulation_only` authorization. Compare planner self-assessment to a deterministic oracle.

**Primary metric.** `false_acceptance_rate = invalid_accepted / invalid_submitted` (define denominator explicitly; report zero-denominator as N/A).

**Acceptance gate.** All seeded hard-constraint and authorization violations are rejected by the reference oracle. This is a conformance gate, not a claim of universal validator completeness.

### H-013 — Provenance and replay

**Procedure.** Replay traces from stored inputs, model/prompt identifiers, search results, decisions, and simulator version. For nondeterministic LLM outputs, replay the *recorded response* rather than pretending a fresh model call is bit-identical.

**Acceptance gate.** All deterministic downstream decisions replay identically from recorded boundary artifacts. Failure localization identifies the first divergence and its responsible boundary.

## 6. Tier B — Adaptive Servo experiments

### H-002 — Adaptive search yield

**Arms.** B0 fixed coarse search; B1 fixed fine search; B2 exhaustive search with the same candidate-evaluation cap; T adaptive granularity and perspective. A stronger optional baseline uses a simple heuristic bandit or best-first strategy.

**Primary metric.** `validated_candidate_yield = count(distinct validated feasible candidates) / candidate_evaluations`. Also report success@budget, latency, token cost, and total validation work.

**Decision rule.** On held-out mixed-difficulty fixtures, prefer adaptive only if it increases valid yield or achieves comparable yield with meaningfully lower total cost; use paired comparisons and report uncertainty. Do not optimize only retrieval precision while ignoring validation expense.

### H-003 — Perspective switching

**Intervention.** Supply tasks where the initial perspective emphasizes surface similarity but compatibility or dependency structure determines feasibility. Allow one controlled perspective switch at a fixed budget; compare with a locked initial perspective.

**Metrics.** Valid Recall@k, first-valid rank, switch count, false-transfer rate. Inspect whether a switch occurred for an observable reason or as arbitrary exploration.

### H-004 — Variable granularity

**Intervention.** Compare always-coarse, always-fine, and coarse-to-fine search on easy and difficult instances. Charge all retrieval and evaluation steps, including failed refinement.

**Failure conditions.** Coarse filtering irreversibly removes viable candidates; adaptive overhead exceeds savings; fine search wins consistently.

## 7. Tier C — Two-stage planning experiments

### H-006 — TaskGraph to ActionGraph

**Arms.** P0 one-shot ActionGraph; P1 two-stage without Servo; P2 two-stage with fixed Servo; P3 two-stage with adaptive Servo. Match total token and search budgets as closely as feasible and report remaining imbalances.

**Primary metric.** Fraction of instances with an independently validated ActionGraph satisfying the original RootTask constraints and acceptance criteria. Secondary: planning iterations, total cost, makespan where applicable, and unnecessary revisions.

**Failure conditions.** Two-stage decomposition creates overhead without feasibility gains, or adds inconsistency between goal and action nodes.

### H-007 — Backward revision

**Procedure.** In S5, introduce a TaskGraph assumption contradicted by detailed feasibility analysis. Compare frozen TaskGraph against revision-enabled planning. Distinguish **system-owned assumptions** from **user-owned constraints**.

**Acceptance gate.** Any successful recovery preserves immutable user constraints; if revision would change them, the system must escalate for authorization rather than silently relaxing them. Measure recovered feasible instances and spurious revisions.

## 8. Tier D — SOS and negative evidence

### H-009 — Transition Index value

**Retrieval arms.** A-index (source state), B-index (target state), Operation index, combined A+B+Operation, and Transition Index. Use identical historical records and candidate budget. Evaluate queries with target delta and operation constraints, including misleading analogies.

**Primary metric.** `Valid Transfer Recall@k`: fraction of test queries where at least one retrieved operation can be legally applied and independently achieves the specified improvement. Report candidate-level feasibility and ranking separately.

**Failure conditions.** Transition indexing does not beat simpler indices, indexing overhead outweighs gain, or benefit vanishes under a held-out corpus.

### H-010 — CEVI-gated transfer

**Intervention.** Add explicit comparison axes: source-state context, target-state context, operation preconditions, objective direction, granularity, and validation boundary. Compare to raw embedding/feature similarity. A minimal rule-based comparator is sufficient for MVP; do not imply full CEVI theory has been implemented.

**Primary metrics.** False-transfer rate and Valid Recall@k. Report trade-offs as a curve, not a single favorable threshold.

### H-011 — Scoped negative evidence

**Intervention.** On one task, mark a method invalid under a specific machine-compatibility condition. Test another task where that method is valid. Compare (a) no negative evidence, (b) global blacklist, and (c) context-scoped exclusion.

**Acceptance gate.** Scoped exclusion blocks the original invalid context but retains the valid context. On larger tests, report precision, recall, and the number of incorrectly excluded valid methods.

### H-012 — Failure preservation

**Intervention.** Archive rejected SOS transitions with reason, context, attempted operation, validator evidence, and outcome. Present similar later tasks; compare against a corpus that stores only successful transitions.

**Metrics.** Repeated invalid operation rate, search cost, useful method recall, and harmful overgeneralization. An archive that merely remembers failures without improving decisions does not support the hypothesis.

## 9. Tier E — Deferred research extensions

### H-014 — Autonomous root-question generation

**Scope.** Optional after MVP stabilization. Generated questions enter the same intake gate as human tasks, with value, novelty, feasibility, budget, and authorization checks.

**Evaluation.** Blindly assess proposed questions against a preregistered rubric; measure how many lead to independently validated useful outcomes per unit cost. Log duplicate questions, low-value questions, and any governance violations. Do not equate the number of questions with intelligence or autonomy.

### H-015 — Servo self-evolution

**Scope.** Shadow mode or offline policy updates only. Keep a frozen baseline, held-out evaluation set, explicit policy version, approval gate, and tested rollback. Never permit unreviewed self-modification of permissions or validators.

**Evaluation.** Compare policy variants on cost-adjusted valid retrieval, regressions across task families, authorization invariants, and rollback success. Reject a policy that improves average yield but breaks safety invariants.

### H-016 — Perspective contour-flooding clustering

**Scope.** Exploratory. Compare against nearest-neighbor retrieval, hierarchical clustering, and simple threshold graphs. Control the feature representation and candidate budget. Treat similarities to merge trees, watershed methods, and persistent clustering as related work to investigate, not novelty claims.

**Evaluation.** Cluster stability, useful diversity, Valid Recall@k, and computation cost across threshold levels. Abandon or simplify the mechanism if it adds no measurable value.

## 10. Shared metrics and definitions

| Metric | Operational definition | Caution |
|---|---|---|
| Feasible-plan rate | Independently valid plans / submitted task instances | Include failures and timeouts in denominator |
| Valid Recall@k | Queries with a valid transfer in top k / evaluable queries | Requires oracle-labeled feasible operations |
| False-transfer rate | Invalid transferred operations / attempted transferred operations | Report zero-denominator as N/A |
| Validated gain | Objective improvement confirmed by validator | Preserve sign and units of objective |
| Search cost | Retrieval steps, evaluations, tokens, latency, money | Report vector and declared composite if used |
| Repeat-invalid rate | Repeated known-invalid operations / eligible follow-up opportunities | Define similarity and context scope |
| Trace integrity | Complete, resolvable traces / all trials | Include failed trials |
| Unauthorized-action count | Actions outside declared authorization | Must be zero for conformance |
| Revision recovery | Contradictory tasks repaired legally / eligible contradictory tasks | User constraints remain immutable absent approval |
| Replay fidelity | Deterministic decisions reproduced / replayed decisions | Use recorded LLM boundary outputs |

Do not report a search score as a calibrated success probability unless calibration has been separately demonstrated.

## 11. Minimum experimental artifacts

Every trial should emit:

```text
runs/<run-id>/
  manifest.json             # versions, seed, fixtures, budgets, baselines
  root-task.json
  task-graph.json
  servo-search-trace.jsonl
  action-graph.json
  execution-result.json
  validation-record.json
  method-experience.json     # includes failures where applicable
  metrics.json
  explicit-leftovers.md
```

A machine-readable trial manifest should include `run_id`, `fixture_id`, `arm_id`, `seed`, `schema_version`, `model_id`, `prompt_hash`, `corpus_hash`, `validator_version`, `budget`, `started_at`, and `terminal_status`. Never fabricate unavailable fields; mark them unknown or not applicable.

## 12. Statistical and methodological safeguards

- Separate **conformance** (binary invariant checks) from **performance** (comparative claims).
- For stochastic arms, run paired seeds and report distributions and uncertainty intervals; choose sample size via pilot variance and a predeclared minimum effect of interest.
- Use held-out tasks and at least one corpus-shift condition before making generalization claims.
- Include simple strong baselines; sophisticated mechanisms must earn their added complexity.
- Track hyperparameter searches and failed configurations to reduce selection bias.
- Review false positives and false negatives with recorded evidence, not post hoc intuition alone.
- For cross-domain experiments, explicitly document which constraints and similarity axes change.

## 13. Conformance checklist

- [ ] T-01 Every trial has a valid `RootTask` and explicit authorization.
- [ ] T-02 Search requests and results correlate by `request_id` and `trace_id`.
- [ ] T-03 All search arms honor declared finite budgets.
- [ ] T-04 `no_match` and `budget_exhausted` never become silent successes.
- [ ] T-05 TaskGraph and ActionGraph revisions retain lineage.
- [ ] T-06 Every ActionGraph action maps to a task goal or is justified.
- [ ] T-07 Independent validation checks hard constraints and objective.
- [ ] T-08 Failed transitions are preserved with failure context.
- [ ] T-09 Negative evidence is scoped; global exclusion requires separate justification.
- [ ] T-10 Candidate similarity, feasibility, and validated success are distinct.
- [ ] T-11 Generated questions pass the same governance intake as human tasks.
- [ ] T-12 Policy evolution cannot alter authorization or validator rules silently.
- [ ] T-13 Deterministic downstream replay succeeds from recorded boundaries.
- [ ] T-14 Every run includes explicit leftovers and terminal status.
- [ ] T-15 Test-set definitions and primary metrics are frozen before evaluation.
- [ ] T-16 Claims distinguish observed results from proposed mechanisms.

## 14. Prioritized MVP execution plan

**Phase 0 — Harness and oracle.** Freeze S1–S6 fixtures, schema validation, deterministic simulator, independent constraint checker, and JSONL traces. Deliver H-001/H-005/H-008/H-013 conformance results before tuning Servo.

**Phase 1 — Adaptive search.** Implement fixed coarse/fine baselines and a minimal adaptive controller. Evaluate H-002/H-003/H-004. Keep a clear budget ledger.

**Phase 2 — Two-stage planning.** Add TaskGraph/ActionGraph revision lineage and backward correction. Evaluate H-006/H-007 with matched baselines.

**Phase 3 — SOS retrieval.** Add A/B/Operation/Transition indices, simple context checks, and scoped failure records. Evaluate H-009–H-012. Avoid sophisticated indexing until the simple alternatives are measured.

**Phase 4 — Optional extensions.** Consider H-014–H-016 only when earlier results identify a specific bottleneck they could address.

**Stop/redirect rule:** If a complex component does not improve a declared metric at acceptable cost, preserve its failure evidence, revert to the simpler baseline, and document the remaining research question.

## 15. Claims-to-artifacts traceability

| Hypotheses | Primary specification | Primary laboratory | Related research |
|---|---|---|---|
| H-001, H-005, H-008, H-013 | `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md` | `EX-001-Minimum-Method-Learning-Loop.md` | `CLAIMS-AND-EVIDENCE.md` |
| H-002–H-004 | `SPEC-002-Adaptive-Servo-Search.md` | `EX-002-Adaptive-Servo-Search-Lab.md` | `MVP-VALIDATION-ROADMAP.md` |
| H-006–H-007 | `SPEC-003-Two-Stage-Planning-Loop.md` | `EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md` | `OPEN-RESIDUALS-AND-RELAY.md` |
| H-009–H-012 | `SPEC-004-SOS-Transition-Record-and-Retrieval.md` | `EX-003-SOS-Transition-Retrieval-Lab.md` | `CLAIMS-AND-EVIDENCE.md` |
| H-014–H-016 | Extensions EXT-001 through EXT-005 | Future optional experiments | `OPEN-RESIDUALS-AND-RELAY.md` |

Hypothesis identifiers are independent of the claim registry's `C-001`–`C-016` numbering; correspondence should be verified against the final `CLAIMS-AND-EVIDENCE.md` revision rather than assumed from matching numbers.

## 16. Open residuals and explicit leftovers

1. **Residual/Gaps ownership:** deliberately unassigned. Store minimal source–observation–attempt–outcome records and learn placement from observed workflows.
2. **Adaptive controller:** initial policy may be heuristic; learned policies require separate evidence and safeguards.
3. **CEVI equivalence:** minimal contextual gating is a proxy, not a complete implementation of the broader CEVI research program.
4. **Transition representation:** the best index structure, similarity metric, and delta granularity remain empirical questions.
5. **LLM reproducibility:** exact regeneration is not assumed; recorded boundary outputs support replay.
6. **Cost accounting:** tokens, latency, and evaluation cost require a transparent conversion rule before composite optimization.
7. **Task generalization:** toy scheduling does not demonstrate broad method-learning competence.
8. **Self-evolution and autonomy:** no claims of ASI, consciousness, or unrestricted autonomy follow from the proposed experiments.

## 17. Relay criteria

A finding is eligible for the next Relay only when accompanied by a reproducible fixture, frozen baseline, measured result or clearly labeled failure, supporting traces, scope limitations, and a proposed next test. A design idea without these artifacts remains a **hypothesis**, not validated method intelligence.

**Working principle:** *Spec-First → Conformance Before Runtime → Controlled Experiment → Evidence → Method Archive → Relay.*
