# MVP Validation Roadmap — RP-003

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Document:** `research/MVP-VALIDATION-ROADMAP.md`  
**Version:** 0.1.0 (proposed)  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Engineering plan; no experimental outcomes claimed

## 1. Executive decision

Build and validate **one small, observable method-learning loop** before expanding the architecture. The first deliverable is not autonomous intelligence, self-evolving Servo, or a comprehensive framework. It is a deterministic, replayable pipeline in which a RootTask becomes a TaskGraph, a bounded Servo search supports an ActionGraph, a sandbox executes a candidate, an independent validator issues a decision, and a method/SOS record preserves the result—including failures.

> **Minimum Viable Structure, Maximum Observable Learning.**

**MVP success** means: a complete, bounded, authorized, independently checked run can be reproduced from recorded inputs and artifacts. Claims of improved search efficiency or transfer quality require separate comparative experiments.

## 2. Scope and explicit exclusions

### In scope

- One orchestrator; six *logical roles* may share one process.
- Human-supplied RootTask initially; optional generated questions only after intake gates exist.
- TaskGraph and ActionGraph as versioned, linked artifacts.
- Bounded Servo search with fixed-policy baselines and one adaptive policy.
- A small, synthetic SOS transition corpus and separate State-A, State-B, Operation, and Transition retrieval views.
- Deterministic sandbox execution and an independent validation function.
- Append-only trace/JSONL archive, failure records, replay script, and conformance harness.
- A small scheduling testbed plus deliberately adversarial or infeasible cases.

### Out of scope for MVP

- Autonomous question generation as an always-on agent.
- Servo self-modification, distributed multi-agent evolution, and online production actions.
- Universal Residual/Gaps ontology or assignment to a permanent BU owner.
- Mandatory CDE, CCC, CEVI, contour flooding, or large embedding infrastructure.
- Claims of AGI/ASI, general cross-domain superiority, or calibrated confidence without evidence.

All non-sandbox actions are prohibited unless separately authorized. Unresolved gaps remain explicit.

## 3. Dependency map

| Reference | Role in roadmap | Exit evidence |
|---|---|---|
| `specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md` | Envelope, RootTask, Servo request/result, artifacts, validation, archive | Schema checks and trace linkage |
| `specs/SPEC-002-Adaptive-Servo-Search.md` | Search budget, perspectives, granularity, candidate provenance | Search trace and budget conformance |
| `specs/SPEC-003-Two-Stage-Planning-Loop.md` | TaskGraph/ActionGraph revisions, backward feedback | Planning lineage and gate decisions |
| `specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md` | SOS record, retrieval indices, transfer gates | Retrieval traces and transfer validation |
| `examples/EX-001-Minimum-Method-Learning-Loop.md` | End-to-end smoke test | Validated run and archived transition |
| `examples/EX-002-Adaptive-Servo-Search-Lab.md` | Servo ablations | Search-cost/quality comparison |
| `examples/EX-003-SOS-Transition-Retrieval-Lab.md` | Retrieval ablations | Valid recall, false-transfer comparison |
| `examples/EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md` | Two-stage planning ablations | Feasibility and revision trace |
| `research/CLAIMS-AND-EVIDENCE.md` | Claims registry | Evidence attached to each assessed claim |
| `research/TESTABLE-HYPOTHESES.md` | Hypotheses and falsifiers | Predeclared evaluation outcomes |
| `research/OPEN-RESIDUALS-AND-RELAY.md` | Open issues and future relays | Prioritized leftover register |

If field names or test identifiers differ between the specifications, record the discrepancy as a versioned interface issue; do not silently rename historical records.

## 4. Reference execution architecture

```text
RootTask intake + authorization
        |
        v
LLM / deterministic planner --> TaskGraph r1
        |                      ^
        v                      | backward revision (if justified)
Bounded Servo search ---------+
        |
        v
ActionGraph r1 --> Sandbox Executor --> Independent Validator
        ^                                |
        |-------- revise/retry/escalate -+
                                         |
                                         v
                              Method / SOS Archive
                                         |
                                         v
                              Replay + Evidence Ledger
```

This is a logical graph, **not** a prescription for microservices. Every edge carries a traceable reference. Validation cannot be replaced by the same model's unsupported self-assessment.

## 5. Phase gates and implementation order

| Phase | Goal | Required artifacts | Gate to advance |
|---|---|---|---|
| P0 — Contract freeze | Choose minimum fields and boundaries | Schemas, fixtures, authorization policy, conformance runner | Required SPEC-001 messages round-trip; invalid messages rejected |
| P1 — Closed-loop smoke test | Run EX-001 without adaptive intelligence | RootTask, TaskGraph, ActionGraph, execution result, ValidationRecord, MethodExperience | One valid run and one failed run replay identically |
| P2 — Servo experiment | Test adaptive versus fixed search | Search policy variants, traces, candidate/evidence logs | All policies obey identical budget and validation rules |
| P3 — Planning experiment | Test two-stage iteration and backward revision | Graph revisions, gate decisions, constraint snapshots | No silent constraint relaxation; lineage intact |
| P4 — SOS experiment | Test retrieval/transfer under controlled cases | Indexed transitions, CEVI-like comparison, transfer validator | False transfers measurable; no retrieval score treated as success |
| P5 — Evidence review | Decide what survives and what relays | Results ledger, falsifications, leftover register, release notes | Every reported claim labeled supported / mixed / unsupported / untested |

**Do not start P2–P4 before P1 passes.** P2–P4 may subsequently run in parallel only when their fixtures and validation semantics are stable.

## 6. P0 — Contract and conformance foundation

### Work packages

1. Pin `schema_version` to `rp003.spec001.v0.1`; define compatibility handling for unsupported versions.
2. Implement envelope validation: `message_id`, `trace_id`, `kind`, `created_at`, `producer`, `payload`.
3. Implement RootTask authorization, immutable human constraints, and acceptance criteria.
4. Implement request/result correlation for Servo, versioned graph artifacts, and ValidationRecord.
5. Establish deterministic IDs or ID mapping, seeded fixtures, stable timestamps in test mode, and canonical JSON serialization for replay comparisons.
6. Store raw inputs, outputs, references, budget usage, decisions, and failures in append-only JSONL.

### Required negative tests

- Missing required fields; unknown schema version; dangling reference; duplicate/conflicting artifact revision.
- Unauthorized execution; budget exhaustion; malformed candidate; validation decision without evidence.
- Unknown optional extension must not corrupt base-schema parsing.

**Gate P0:** the contract suite passes; exceptions and unsupported optional fields are documented, not hidden.

## 7. P1 — End-to-end minimum loop

Use EX-001's small scheduling instance. Run at least:

- **Case S1:** a valid candidate that improves the objective while satisfying constraints.
- **Case S2:** a plausible but invalid candidate, rejected by the independent validator.
- **Case S3:** no feasible improvement or exhausted budget, producing a truthful partial/no-match outcome.

Record each step's input artifact references, output artifact references, revision, elapsed logical steps, and decision. A failed run must be archivable as a failed SOS experience without becoming a reusable success claim.

**Gate P1:** all three cases terminate within the declared budgets; each produces a complete trace; replay reproduces validation decisions; no case silently reports success.

## 8. P2 — Adaptive Servo Search lab

### Policies to compare

- **B0:** fixed coarse-granularity search.
- **B1:** fixed fine-granularity search.
- **B2:** exhaustive search within the same hard budget, where feasible.
- **A1:** adaptive perspective/granularity search based on observable feedback.

Use identical candidate corpus, validator, task distribution, and budget accounting. Predeclare the adaptive switching rule; do not tune it on the test set. Separate training/tuning tasks from held-out evaluation tasks.

### Measures

- `valid_candidate_recall_at_k` and `validated_success_rate`.
- Search steps, candidates evaluated, wall-clock time, and model/token cost when applicable.
- Budget violation count, constraint violation count, and termination correctness.
- Per-task paired differences, not only aggregate means.

**Gate P2:** all policies satisfy the interface and budget invariants; comparative results are reproducible. A1 need **not** win to advance—negative results are valid evidence.

## 9. P3 — Two-stage planning lab

### Ablations

- **B0:** one-shot ActionGraph without explicit TaskGraph.
- **B1:** TaskGraph → ActionGraph, no Servo feedback.
- **B2:** two-stage with fixed Servo queries.
- **A1:** two-stage with adaptive Servo and bounded revisions.
- **A2 (optional):** A1 plus SOS candidate retrieval.

### Failure injections

- Missing prerequisite; incompatible resource; unrealistic action duration; stale assumption.
- TaskGraph objective conflicts with immutable RootTask constraint.
- ActionGraph reveals upstream infeasibility requiring a **new TaskGraph revision**.
- LLM suggests relaxing a human-set constraint without authorization.

### Measures and gate

Measure action feasibility, accepted objective value, number of revisions, time/cost to valid plan, and trace completeness. **Gate P3:** all backward revisions preserve lineage; authorization and acceptance criteria remain intact; the validator rejects injected violations.

## 10. P4 — SOS transition retrieval lab

### Retrieval arms

- State-A only; State-B only; Operation only.
- Transition-aware retrieval.
- Transition + context/perspective/CEVI-style matching.
- Optional negative-evidence filtering and adaptive Servo.

Use the synthetic historical SOS corpus from EX-003, including successful and failed transitions. Index provenance and operation preconditions. For each retrieved candidate, independently test feasibility in the new context before claiming transfer success.

### Measures

- `valid_recall_at_k`, precision of feasible transfers, false-transfer rate.
- Validated objective gain, abstention quality, retrieval/search cost.
- Coverage by case type, especially contradictory or misleading similarities.

**Gate P4:** retrieval is replayable; failed transitions remain queryable; at least one deliberate misleading match is rejected; scores are not mislabeled as calibrated probabilities.

## 11. P5 — Evidence adjudication and Relay decision

For each claim/hypothesis, issue one of:

- **Supported in tested scope:** evidence meets predeclared criterion and survives relevant baselines.
- **Mixed:** gains in some cases, losses or tradeoffs in others.
- **Unsupported in tested scope:** no observed benefit or falsifier triggered.
- **Untested:** insufficient runs, missing baseline, or invalid instrumentation.

Do not infer generality beyond the tested synthetic setting. Record implementation version, dataset/fixture hash, policy configuration, random seed, validator version, raw trace locations, analysis script, and known limitations. Prepare a short Relay package: claim, evidence, counterexample, reproducible fixture, lowest-cost next experiment.

## 12. Cross-cutting invariants

| Invariant | Enforcement | Evidence |
|---|---|---|
| Boundedness | Max search steps, candidates, revisions, and execution attempts | Budget trace and terminal status |
| Authorization | Simulation-only default; no silent permission escalation | Authorization snapshot and rejected-action logs |
| Constraint integrity | RootTask constraints immutable absent approved change | Diff of each graph revision against root |
| Independent validation | Validator separate from proposal generation | Validator implementation and decision log |
| Evidence provenance | Candidate and claim cite source records | Resolvable evidence refs |
| Revision integrity | Parent/revision links for TaskGraph and ActionGraph | Graph lineage audit |
| Failure preservation | Append failed attempts and validation reasons | Archived failed SOS records |
| Replayability | Seeded fixtures and stable versions | Replay report and matching decisions |
| Honest uncertainty | No-match/partial/untested states allowed | Status and unresolved fields |
| Loose coupling | BU roles are interfaces, not forced processes | Single-process reference implementation |

## 13. Measurement protocol

1. **Pre-register** primary metrics and comparisons before running held-out tests.
2. Use a fixed synthetic task suite with a documented generator and seeds; partition tuning and evaluation.
3. Apply the **same independent validator** across all comparison arms.
4. Count all costs, including rejected candidates and repeated searches; no free retries.
5. Run multiple seeds where stochastic components exist; report sample size, distribution, and uncertainty intervals rather than isolated best cases.
6. Inspect regressions and counterexamples individually; preserve all raw records.
7. Report both **conformance pass rate** and **performance deltas**; never conflate them.
8. Avoid arbitrary claims of statistical significance on tiny or selectively chosen fixtures.

Suggested evidence table:

| Run ID | Fixture | Policy | Seed | Valid? | Objective | Search cost | Revision count | Decision | Trace ref |
|---|---|---|---|---|---|---|---|---|---|
| `demo-001` | `sched-small-01` | `fixed` | `0` | pending | pending | pending | pending | untested | pending |

The row is a **template**, not a reported result.

## 14. Minimum repository/runtime deliverables

```text
mvp/                              # proposed implementation workspace, not required in RP-003 docs tree
  schemas/                        # versioned message schemas
  fixtures/                       # small tasks, candidates, SOS histories
  policies/                       # fixed and adaptive search
  planner/                        # TaskGraph / ActionGraph revisions
  sandbox/                        # deterministic task simulator
  validator/                      # independent hard-constraint checks
  archive/                        # append-only trace + SOS records
  replay/                         # replay and audit runner
  tests/                          # conformance + fault injection
  reports/                        # generated results, not manually asserted
```

A single Python application is sufficient. No external database, distributed scheduler, or multi-agent orchestration is required for the first gate.

## 15. Prioritized acceptance checklist

### Must pass before any performance claim

- [ ] Valid and invalid envelopes handled according to SPEC-001.
- [ ] RootTask constraints and authorization are preserved.
- [ ] Every Servo request is correlated with a result or explicit error.
- [ ] Search and planning iterations terminate within finite budgets.
- [ ] TaskGraph and ActionGraph revisions have resolvable lineage.
- [ ] Execution occurs only inside the authorized sandbox.
- [ ] Validation is independent of candidate generation.
- [ ] Failed operations and no-match outcomes are archived truthfully.
- [ ] All reported runs have replayable traces and versioned fixtures.
- [ ] Results distinguish observed data from design expectations.

### Required before claiming a component improves performance

- [ ] Baseline is implemented and uses the same evaluation conditions.
- [ ] Primary metrics and failure criteria are predeclared.
- [ ] Held-out tasks are evaluated without leakage.
- [ ] Negative and mixed outcomes are included.
- [ ] Resource cost and invalid transfer rate are reported.
- [ ] Scope of inference is explicitly bounded.

## 16. Risk register and mitigations

| Risk | Failure mode | Mitigation |
|---|---|---|
| Interface drift | Examples no longer match specs | Schema versioning and contract tests |
| Validator contamination | Proposal judged by its own unsupported reasoning | Independent deterministic constraints |
| Search overfitting | Adaptive policy memorizes test fixtures | Held-out tasks, fixed budgets |
| False SOS transfer | Similar delta masks incompatible preconditions | Hard feasibility gate and negative cases |
| Silent goal relaxation | Planner changes RootTask requirements | Immutable root and authorization checks |
| Unbounded iteration | Servo/planner loops without convergence | Explicit step/revision caps and terminal statuses |
| Architecture inflation | Premature BU ownership or infrastructure | One-process MVP and explicit leftovers |
| Evidence inflation | Design examples reported as experiments | Evidence ledger with untested default |

## 17. Open Residuals and deferred decisions

The following remain deliberately unresolved until runtime evidence exists:

1. **Residual/Gaps ownership:** local annotations, shared event stream, or dedicated index?
2. **Servo adaptation:** rule-based switching versus learned switching; what is the simplest effective policy?
3. **CEVI matching semantics:** which context axes materially reduce false transfer?
4. **Transition Index:** when does it outperform source/target/operation retrieval after accounting for cost?
5. **Planning feedback:** how frequently should ActionGraph failure trigger upstream TaskGraph revision?
6. **Method reuse:** which failure experiences can safely support exclusion in a *bounded context*?
7. **Generalization:** what survives a second domain beyond toy scheduling?
8. **Self-evolution:** what independent validation/rollback protocol is sufficient for a future Servo version?

These are not blockers for P0–P1. Record `source_ref`, `observation`, `attempt_ref`, and `outcome` when a gap surfaces; defer ownership decisions.

## 18. Release / no-release decision

**Release a research MVP** when P0 and P1 pass and at least one comparative lab (P2, P3, or P4) produces reproducible evidence, including negative results if applicable. Label all unrun labs as planned. A broader performance claim requires the corresponding lab, baselines, and evidence adjudication; a production or autonomous deployment claim is outside this roadmap.

**Do not release a performance claim** if the validator is not independent, traces cannot be replayed, budget accounting is missing, or a comparison lacks an appropriate baseline.

## 19. Next Relay

After the first complete run, the highest-value next question is not “How many more BUs should we add?” but:

> **Which minimal observable decision—Servo search refinement, TaskGraph revision, or SOS transfer gating—actually improves validated outcomes per unit cost?**

Carry the answer, counterexamples, trace IDs, and open gaps into the next Relay. Allow the architecture itself to become a subject of method learning, but only after there is evidence to learn from.

---

**Research note:** This roadmap specifies tests and gates; it does not assert that RP-003 has been implemented or empirically validated. Any later results must be reported separately with reproducible evidence.
