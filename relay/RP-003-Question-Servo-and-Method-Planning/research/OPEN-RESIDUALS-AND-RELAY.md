# RP-003 — Open Residuals and Relay

**Project:** Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Version:** 0.1.0  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Research agenda; unresolved items are not validated findings  
**Scope:** `relay/RP-003-Question-Servo-and-Method-Planning/research/`

## 1. Purpose

This document preserves unresolved questions, conflicting evidence, engineering leftovers, and handoff opportunities for RP-003. Its function is not to solve every architectural uncertainty before implementation. Instead, it makes uncertainty **observable, bounded, traceable, and available for subsequent Relay**.

RP-003's working principle is **Minimum Viable Structure, Maximum Observable Learning**. The immediate goal is a minimal, replayable loop:

`RootTask → TaskGraph → Servo Search → ActionGraph → sandbox execution → independent validation → Method/SOS Archive`.

Question generation, self-evolution, advanced CCC, contour flooding, and sophisticated CEVI remain optional extensions until evidence warrants inclusion. No experiment described here is claimed to have been executed.

## 2. Status and evidence vocabulary

| Term | Meaning |
|---|---|
| Open | A question not yet resolved by an adequate experiment or argument |
| Design decision | A provisional interface or implementation choice, not a demonstrated scientific result |
| Hypothesis | A falsifiable expected effect; may fail |
| Observation | An actual recorded event from a run, with trace and provenance |
| Residual | A mismatch between expectation, requirement, prediction, or attempted method and observation |
| Gap | Missing information, method, interface, capability, or evidence needed for a decision |
| Leftover | A deliberately deferred requirement or question, with rationale and revisit trigger |
| Relay candidate | A sufficiently scoped question, artifact, or negative result suitable for another research iteration |

**Rule:** A successful schema conformance test is not evidence of superior planning or intelligence. A simulated example is not an empirical performance result.

## 3. Minimal residual record — without fixed BU ownership

Do not appoint a universal Residual/Gaps BU at this stage. Each producer may emit the same minimal observation record, and an orchestration layer may aggregate records without becoming their permanent conceptual owner.

```json
{
  "gap_id": "G-EX004-003",
  "trace_id": "trace-004",
  "source_ref": "actiongraph:v2:node-4",
  "observation": "Candidate violates machine-capacity constraint",
  "attempt_ref": "servo-search:request-9:candidate-2",
  "outcome": "rejected_by_independent_validator",
  "evidence_refs": ["validation:record-14"],
  "status": "open",
  "next_probe": "Try a different operation family within remaining budget"
}
```

Only `gap_id`, `source_ref`, `observation`, `attempt_ref`, and `outcome` form the recommended conceptual minimum; additional fields are optional. A source may be a human, LLM, Servo, validator, or executor. Unknown provenance should be explicit, not fabricated.

**Deferred design questions:** Is the residual a state object, an event, a scored search item, or several of these? When should duplicates merge? When does an observation become a new Root Question? These are empirical design questions.

## 4. Open-residual register

Priority means **priority for learning per unit cost**, not a claim of importance in an eventual complete architecture. `P0` blocks the minimal loop; `P1` informs near-term experiments; `P2` is exploratory.

| ID | Priority | Residual / unresolved question | Minimum discriminating probe | Relay trigger |
|---|---|---|---|---|
| R-001 | P0 | Can all six logical roles share a minimal, interoperable contract without forcing six processes? | One-process JSONL replay of complete loop | Missing field or coupling prevents replay |
| R-002 | P0 | Where should Residual/Gap management live? | Emit records at planner, Servo, executor, validator; compare workflows | Recurring ownership bottleneck or lost provenance |
| R-003 | P0 | How are hard constraints protected during backward TaskGraph revision? | Inject infeasible ActionGraph and attempt unauthorized relaxation | Any silent change to user constraints |
| R-004 | P0 | How to separate candidate relevance, feasibility, and validated success? | Adversarial candidates with attractive scores but invalid preconditions | Score is mistaken for validation |
| R-005 | P0 | How to guarantee bounded termination and safe execution? | Exhaust budgets; malformed tools; repeated retry loops | Infinite retry or unauthorized side effect |
| R-006 | P1 | Does adaptive granularity outperform fixed search under equal budgets? | Fixed-coarse/fine versus adaptive on matched tasks | No gain, unstable gain, or extra cost |
| R-007 | P1 | When does perspective switching help rather than distract? | Switch/no-switch ablation with logged trigger | Switching lowers validated utility |
| R-008 | P1 | What is the smallest useful Servo feedback signal? | Compare binary validator result with richer failure categories | Additional fields do not change decisions |
| R-009 | P1 | Does TaskGraph/ActionGraph separation improve feasibility or auditability? | One-shot versus two-stage, matched models/budgets | No benefit or excessive overhead |
| R-010 | P1 | How many backward revisions are useful? | Cap at 0, 1, 2, and bounded >2 | Oscillation or diminishing returns |
| R-011 | P1 | Does Transition Index improve retrieval beyond A/B/Operation indices? | Index ablations, same candidate budget | No incremental valid recall or gain |
| R-012 | P1 | Can CEVI-style contextual equivalence reduce false transfers? | Exact matching versus context-relaxed matching | Relaxation creates invalid transfers |
| R-013 | P1 | How should failed SOS attempts be indexed and reused? | Retrieval with/without failure records | False pruning or no reduction in repeats |
| R-014 | P1 | What scope should negative CCC evidence have? | Scoped versus global exclusions on changed contexts | Valid method incorrectly suppressed |
| R-015 | P1 | How should evidence age, context drift, and method version affect reuse? | Change task conditions after archival | Stale experience accepted as current |
| R-016 | P1 | How should search costs be normalized across LLM and non-LLM steps? | Record calls, tokens, elapsed time, validations | Claimed gain disappears under fair accounting |
| R-017 | P2 | When is autonomous Root Question generation valuable? | Human-proposed versus generated, with same gate | Question volume grows without validated value |
| R-018 | P2 | Can Servo policy evolution safely outperform hand-tuned policy? | Offline policy candidates, held-out tests, rollback | Overfit, regression, untraceable mutation |
| R-019 | P2 | Does positive/negative alternating CCC help search? | Positive-only, negative-only, alternating ablation | Additional iterations waste budget |
| R-020 | P2 | Does perspective contour-flooding clustering help organize candidates? | Compare with simple grouping/single-linkage | No measurable advantage or unstable clusters |
| R-021 | P2 | Can SOS transition retrieval transfer beyond scheduling? | Second domain with different state/action semantics | Transfer requires domain-specific reconstruction |
| R-022 | P2 | What counts as a reusable “method” rather than an instance-specific answer? | Holdout tasks with varied context | Apparent reuse collapses out of sample |

## 5. Critical P0 boundaries

### 5.1 Contract completeness without architecture inflation (R-001)

**Current design:** Logical roles communicate through a common envelope and typed artifacts; they may be hosted in one orchestrator. See `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`.

**Unknown:** Which fields are truly necessary once a runtime is instrumented? An interface can be syntactically elegant yet operationally burdensome.

**Probe:** Record a single end-to-end run; remove one optional field at a time; verify whether conformance, diagnosis, or replay degrades. Keep field removal reversible.

**Decision rule:** Promote a field to required only when its absence causes a reproducible loss of correctness, safety, or traceability.

### 5.2 Residual location remains open (R-002)

Possible future patterns include local BU records, a shared observation stream, an archive index, or a dedicated analytic service. These are alternatives, not decisions. An early central Residual BU risks creating a large dependency surface; a fully decentralized approach risks lost cross-BU correlations.

**Probe:** Compare capture completeness, duplication, diagnosis latency, and developer effort in a small loop. Preserve source provenance and original observations even if later merged.

**Decision rule:** Prefer the least elaborate arrangement that retains evidence and permits cross-stage reconstruction.

### 5.3 Constraint and authorization integrity (R-003, R-005)

An ActionGraph feasibility failure may require TaskGraph revision. It does **not** authorize the planner to weaken hard constraints, redefine acceptance criteria, execute external side effects, or silently replace the original RootTask.

**Probe:** Insert a deliberately infeasible plan, then test whether the system rejects, revises within authorization, or escalates. A budget exhaustion outcome must be an explicit terminal status.

**Non-negotiable:** Independent validation, bounded retries, immutable trace links, and simulation-only defaults for early experiments.

### 5.4 Candidate, transfer, and success semantics (R-004)

Keep these judgments separate:

1. **Retrieval relevance:** Does a historical method/transition appear pertinent?
2. **Transfer feasibility:** Do its preconditions and hard constraints hold here?
3. **Validated success:** Does an independent test show the expected outcome?

A candidate score is not a calibrated probability unless calibration is demonstrated. Failure of any later gate must not be overwritten by earlier high relevance.

## 6. Adaptive Servo research questions

### 6.1 Granularity selection (R-006)

Adaptive search may begin coarse and refine only where promising. This can save budget but can also miss a narrow high-value candidate. Compare policies at the **same total candidate, validation, and model-call budgets**; record validated gain, valid recall, failure rate, and cost. Do not compare an adaptive strategy with a deliberately weak fixed baseline only.

### 6.2 Perspective switching (R-007)

A perspective can be an objective, constraint class, evidence channel, method family, or decomposition lens. A switch is justified by a logged trigger (e.g., stagnation, conflict, no-match), not by an unmeasured impression of novelty. Include a no-switch ablation and cap switches.

### 6.3 Feedback sufficiency (R-008)

Start with a small feedback vocabulary: `accepted`, `rejected_constraint`, `rejected_outcome`, `insufficient_evidence`, `budget_exhausted`, `error`. Compare against a binary accept/reject signal before adding elaborate diagnosis ontologies.

### 6.4 Cost accounting (R-016)

Record search steps, retrieved candidates, validator invocations, model calls/tokens when available, wall time, and failure recovery. Report metrics both by task and by budget. Do not claim efficiency based solely on fewer retrieval steps if validation or reasoning cost increases.

## 7. Two-stage planning research questions

**TaskGraph** expresses goals, dependencies, constraints, and acceptance criteria; **ActionGraph** expresses executable operations, preconditions, ordering, resources, and validation hooks. PRD, ERD, and prompts are possible projections of these artifacts, not their universal definitions.

Open questions include whether the split improves planning quality (R-009), whether backward revision produces genuine learning or oscillation (R-010), and whether Servo searches should be triggered by uncertainty, feasibility conflicts, or explicit hooks.

**Minimal probe:** A small scheduling task with a known feasible solution; compare one-shot LLM, two-stage without Servo, and two-stage with bounded Servo. Inject a misleading initial ActionGraph and verify traceable revision. Keep acceptance criteria immutable unless human authorization is recorded.

**Failure to learn from:** If two-stage planning adds complexity without a measurable benefit, retain the evidence and narrow its application conditions rather than assuming universal superiority.

## 8. SOS transition and CEVI research questions

Represent experience as **State A — Operation — State B**, with context, constraints, evidence, and validation outcome. Preserve both successful and failed transitions. Candidate retrieval may use State-A, State-B, Operation, and a separate Transition Index. The transition representation may include delta, direction, affected variables, and operation semantics; these are implementation candidates, not mandatory ontology.

**R-011 index ablation:** Compare A-only, B-only, Operation-only, combined conventional indices, and combined plus Transition Index. Match retrieval budget and validator conditions. Measure valid recall@k, false-transfer rate, validated gain, and total cost.

**R-012 CEVI boundary:** Context-dependent approximate equivalence can improve recall but may erase decisive differences. Always re-check hard constraints and operation preconditions. Report false positives separately from missed opportunities.

**R-013/R-014 negative evidence:** A failed transition may be a local counterexample, not a universal prohibition. Attach negative evidence to the relevant context, constraint, operation version, and evidence provenance. Test whether reuse prevents repeated errors without excluding valid alternatives.

**R-015 temporal drift:** A method can cease to be feasible after resources, objectives, constraints, or environment change. Prefer explicit compatibility checks to unqualified “historical success” flags.

**Terminology note:** Do not introduce an undefined “DFT” indexing primitive into the MVP; define and evaluate any proposed specialized structure before making it a dependency.

## 9. Exploratory extensions — explicitly outside MVP

### 9.1 Autonomous Question Generation (R-017)

Generated questions may be useful for identifying gaps, but quantity and novelty alone are not utility. Require a question intake gate assessing relevance to goals, expected information value, cost, feasibility, authorization, and duplication. Failed proposals should remain auditable without becoming compulsory tasks. Compare generated questions with human-curated and random/heuristic baselines.

### 9.2 Servo Self-Evolution (R-018)

Separate **policy proposal** from **policy promotion**. Evaluate proposed changes offline on held-out tasks, preserve a stable baseline, require independent validation, and support rollback. Self-reported improvement is insufficient evidence. Avoid runtime self-modification in the initial implementation.

### 9.3 Alternating CCC (R-019)

Positive CCC proposes candidates by compatible conjunction; negative CCC rejects candidates under scoped counterexamples. Alternation may be useful when positive search stalls, but may also amplify noise. Test positive-only, negative-only, and alternating policies with equal budgets. Never globally delete a method based on a context-specific failure.

### 9.4 Perspective Contour-Flooding Clustering (R-020)

Explore whether thresholded connectivity over perspective-weighted candidate landscapes yields useful method clusters. Compare against simple grouping, single-linkage, and other established clustering techniques. Related mathematical constructs include merge trees and persistent components; novelty and practical value require evidence. No dependency on this technique should be introduced into the MVP.

### 9.5 Cross-domain method transfer (R-021, R-022)

A transition that works for scheduling may not preserve semantics in code governance, robotics, chess, or SQL optimization. Define the shared invariants and domain adapters explicitly. Evaluate on held-out tasks, not only on demonstrations used to construct the method archive.

## 10. Evidence ledger and artifact mapping

| Artifact | Primary purpose | Evidence it can eventually produce |
|---|---|---|
| `specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md` | Common messages, role boundaries, conformance | Interface and replay correctness |
| `specs/SPEC-002-Adaptive-Servo-Search.md` | Search control contract | Budget and search-policy conformance |
| `specs/SPEC-003-Two-Stage-Planning-Loop.md` | Planning revisions and validation gates | Traceable planning correctness |
| `specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md` | Transition storage and retrieval | Index/transfer conformance |
| `examples/EX-001-Minimum-Method-Learning-Loop.md` | End-to-end minimal loop | Execution and archival trace |
| `examples/EX-002-Adaptive-Servo-Search-Lab.md` | Search ablations | Comparative search outcomes |
| `examples/EX-003-SOS-Transition-Retrieval-Lab.md` | Index and CEVI ablations | Valid recall, false-transfer, cost |
| `examples/EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md` | Planning and backward revision | Feasibility, correction, revision cost |
| `research/CLAIMS-AND-EVIDENCE.md` | Claim/evidence boundary | Updated claim status |
| `research/TESTABLE-HYPOTHESES.md` | Falsifiable predictions | Pre-registered experiment outcomes |
| `research/MVP-VALIDATION-ROADMAP.md` | Execution sequence | Go/no-go gates and results |

The listed documents are **design and test specifications**, not substitutes for run logs, measured outcomes, or independent replication.

## 11. Proposed experiment log format

Use append-only JSONL or equivalent, with a stable `trace_id` and explicit artifact references. One row per meaningful event; avoid overwriting failures.

```json
{
  "schema_version": "rp003.observation.v0.1",
  "trace_id": "trace-004",
  "event_id": "event-031",
  "event_type": "validation_result",
  "subject_ref": "actiongraph:v2",
  "decision": "reject",
  "criterion_results": [{"criterion": "capacity", "passed": false}],
  "evidence_refs": ["validator:capacity-check:031"],
  "cost": {"validator_calls": 1},
  "next_action": "revise_actiongraph"
}
```

Suggested experiment manifest: `experiment_id`, hypothesis IDs, code/data versions, random seeds, task set, baselines, fixed budgets, metrics, stop rules, and known limitations. Preserve raw observations and derived summaries separately.

## 12. Prioritization and decision gates

### Gate 0 — Contract and safety

- Can the minimal loop run in a deterministic sandbox?
- Are unauthorized actions blocked and hard constraints preserved?
- Can every plan revision and validation outcome be replayed?
- Does budget exhaustion terminate explicitly?

**If no:** Stop architectural expansion and fix the contract.

### Gate 1 — Servo value

- Does adaptive search improve validated utility, valid recall, or cost under fair budgets?
- Which task conditions favor or disfavor switching and refinement?
- Is the additional control complexity justified?

**If no:** Retain fixed search as the baseline; record where adaptation failed.

### Gate 2 — Planning value

- Does TaskGraph/ActionGraph separation improve feasibility, error localization, or revision quality?
- Can backward revision occur without changing user requirements?

**If no:** Restrict the split to contexts where it demonstrably helps.

### Gate 3 — SOS value

- Does Transition Index add measurable value over conventional indices?
- Does CEVI improve useful transfer without unacceptable false positives?
- Does negative evidence prevent repeated failures without over-pruning?

**If no:** Preserve simple indices and failure logs; defer more elaborate machinery.

### Gate 4 — Extension promotion

Only after prior gates: test autonomous question generation, policy self-evolution, alternating CCC, clustering, and cross-domain transfer in isolated, independently validated experiments.

## 13. Explicit leftovers register

| Leftover | Reason for deferral | Revisit when |
|---|---|---|
| Universal Residual/Gaps owner | Insufficient runtime evidence | Cross-BU records repeatedly fail to reconcile |
| Fully autonomous question prioritization | Value and authorization gates unproven | Human-gated question intake is measurable |
| Servo self-modifying runtime | Safety, attribution, and rollback complexity | Offline policy promotion succeeds on holdout |
| Rich multi-agent BU topology | Unnecessary for minimal loop | Single-process bottlenecks are measured |
| Advanced contour-flooding index | No demonstrated advantage | Simple clustering baselines are exhausted |
| Universal CEVI metric | Domain dependence and false equivalence risk | Per-domain comparator failures are characterized |
| Distributed SOS archive | Operational complexity | Local archive scale becomes limiting |
| Formal universal method ontology | Risk of premature abstraction | Multiple domains expose stable common invariants |
| Automated cross-domain relay | Unproven semantic preservation | Two-domain validation supports transfer |
| Comprehensive Residual taxonomy | May freeze immature concepts | Observations reveal repeatable categories |

A leftover is **not** a forgotten requirement. Each should have an owner for follow-up in the research workflow, a trigger, and an evidence pointer when activated; this need not imply a permanent BU owner.

## 14. Relay package template

A useful Relay handoff should be small enough for another person or agent to reproduce without reconstructing the entire project.

```text
Relay-ID:
Question / residual:
Why it matters:
Current design and assumptions:
Minimal reproducible case:
Inputs and artifact versions:
Baseline and comparison:
Observed result (or NOT YET RUN):
Negative evidence / counterexample:
Unresolved boundary:
Next cheapest discriminating experiment:
Expected decision after experiment:
Provenance / trace references:
```

**Quality gate:** A relay without a falsifiable question or reproducible observation is a discussion prompt, not yet a validated method asset.

## 15. Suggested next Relay sequence

1. **RP-003-R1 — Minimal replay:** Implement the smallest single-process loop with a deterministic validator and append-only trace. Resolve R-001/R-003/R-005 first.
2. **RP-003-R2 — Servo ablation:** Test adaptive versus fixed strategies with budget parity; focus R-006/R-007/R-008/R-016.
3. **RP-003-R3 — Planning correction:** Inject infeasible ActionGraphs; test backward revision and constraint integrity (R-009/R-010).
4. **RP-003-R4 — SOS retrieval:** Compare index families, CEVI relaxation, and scoped negative evidence (R-011 through R-015).
5. **RP-003-R5 — Architecture learning:** Review where residuals arose, which fields were useful, and which boundaries should change (R-002 and cross-cutting observations).
6. **RP-003-R6 — Optional extensions:** Advance R-017 through R-022 only where prior evidence justifies the cost.

These are proposed research increments, not a commitment to a large simultaneous build.

## 16. Falsification and negative-results policy

- Publish or preserve negative findings with the same traceability as positive ones.
- Report baselines and budgets even when the proposed method loses.
- Separate failed implementation from failed hypothesis; test harness defects must be recorded.
- Avoid retroactively redefining success metrics after seeing results.
- Mark untested conjectures clearly and do not use a successful example as general proof.
- Keep contextual failure evidence scoped; do not permanently suppress a method without a justified applicability rule.
- Preserve revision history of hypotheses, datasets, scoring semantics, and interfaces.

## 17. Closing position

RP-003 does not need a complete theory of Residual ownership, universal method equivalence, autonomous questioning, or self-evolving Servo policies before an MVP can teach us something. It needs **a bounded loop, explicit contracts, independent validation, preserved failures, and honest comparisons**.

The central open question is not merely *whether the system can produce a plan*, but **whether its observed transitions, corrections, and failures can become reusable methods that improve subsequent decisions under controlled evidence**.

That question should guide the next Relay.

---

**Related documents:** `CLAIMS-AND-EVIDENCE.md` · `TESTABLE-HYPOTHESES.md` · `MVP-VALIDATION-ROADMAP.md`  
**License:** Apache-2.0 (subject to repository license file)
