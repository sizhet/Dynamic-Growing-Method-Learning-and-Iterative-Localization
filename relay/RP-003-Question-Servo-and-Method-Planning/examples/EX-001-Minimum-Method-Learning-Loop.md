# EX-001 — Minimum Method-Learning Loop

**RP-003: Question Generation, Intelligence Servo, and Two-Stage Method Planning**  
**Version:** 0.1.0 (research example)  
**Status:** Proposed reproducible MVP; illustrative traces are not experimental results  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## Abstract

This example specifies a deliberately small, end-to-end method-learning loop: **Root Question → TaskGraph/PRD → Servo Search → ActionGraph/ERD/Prompt → Execution → Validation → Method/SOS Archive → Optional Relay**. The purpose is to verify that planning artifacts, retrieval evidence, execution outcomes, and reusable method experience can move through stable interfaces without presupposing a large autonomous multi-agent system. It is a *contract and experiment design*, not a claim that the system has been implemented or outperformed baselines.

**Design principle:** Minimum Viable Structure, Maximum Observable Learning.

## 1. Scope and non-goals

### Required in this example

- One externally supplied Root Question; an AQSI-generated question may use the same interface later.
- One deterministic, inspectable scheduling toy problem.
- One TaskGraph/PRD draft and one ActionGraph/ERD/Prompt draft, each versioned.
- One bounded Servo retrieval call and a transparent candidate-selection record.
- One executable action in a toy simulator, independent validation, and an archived SOS experience.
- One replayable trace containing at least one negative or non-improving outcome when encountered.

### Explicit non-goals

Autonomous question governance, production-grade scheduling, distributed BUs, live fleet dispatch, full CEVI reasoning, adaptive multi-agent Servo self-evolution, global optimization guarantees, and permanent ownership of Residual/Gaps. These are extensions, not prerequisites.

## 2. Contract alignment

This example is intended to exercise the contracts defined by:

- `../specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md` — role boundaries, traceability and Relay messages.
- `../specs/SPEC-002-Adaptive-Servo-Search.md` — bounded retrieval and evidence-bearing results.
- `../specs/SPEC-003-Two-Stage-Planning-Loop.md` — TaskGraph/PRD and ActionGraph/ERD/Prompt iteration.
- `../specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md` — experience and transition retrieval.

**Compatibility rule:** The JSON below is a minimal illustrative projection, not a replacement normative schema. Implementations MUST map its fields to the canonical SPEC-001–004 definitions and resolve any naming differences before claiming conformance. Any field marked optional here is not automatically optional under those specifications.

## 3. Toy domain: three jobs, two machines

We use a small scheduling instance to avoid conflating the orchestration experiment with a difficult optimization problem.

| Job | Duration | Eligible machines |
|---|---:|---|
| J1 | 3 | M1, M2 |
| J2 | 2 | M1, M2 |
| J3 | 2 | M1, M2 |

Assumptions: two identical machines; all jobs available at time zero; jobs are non-preemptive; each machine runs at most one job at a time; no setup or travel time. Objective: minimize makespan, with a hard feasibility constraint that every job executes exactly once and no machine overlaps jobs.

**Initial state S_A:** M1 runs J1 (0–3), J2 (3–5), J3 (5–7); M2 is idle. Makespan = 7.

**Candidate operation O:** Move J3 to M2 at 0–2, leaving J1 and J2 on M1. **Result S_B:** M1 finishes at 5, M2 at 2; makespan = 5. All jobs are scheduled exactly once and machine capacities are respected. This is a transparent improvement, not an optimality claim. (For this toy instance, a separate exhaustive enumeration can establish whether 4 is attainable; the MVP does not depend on that proof.)

## 4. Minimum actors and their boundaries

| Logical role | Minimum responsibility | Not required |
|---|---|---|
| Question input | Supply one RootTask and constraints | Autonomous AQSI generation |
| Planning | Draft TaskGraph and ActionGraph | Full autonomous PRD organization |
| Servo | Retrieve a relevant method/candidate with evidence | Learned routing or self-modification |
| Execution | Apply one candidate operation in simulator | Physical deployment |
| Validation | Check constraints and calculate objective | Self-certified success by planner |
| Archive/Relay | Persist SOS, evidence, outcome and trace | Distributed knowledge graph |

Roles may be functions in **one process**. The BU terminology describes logical interfaces, not mandatory services or agents.

## 5. Example artifacts

### 5.1 RootTask

```json
{
  "message_id": "msg-root-001",
  "trace_id": "ex001-run-001",
  "type": "RootTask",
  "source": "human",
  "question": "Can we reduce the makespan without violating machine capacity?",
  "objective": {"metric": "makespan", "direction": "minimize"},
  "constraints": ["each job exactly once", "no machine overlap", "no preemption"],
  "budget": {"max_servo_calls": 2, "max_planning_revisions": 2, "max_simulations": 2}
}
```

### 5.2 TaskGraph / PRD (version 1)

```json
{
  "artifact_id": "tg-001",
  "trace_id": "ex001-run-001",
  "kind": "TaskGraph/PRD",
  "version": 1,
  "tasks": [
    {"id": "T1", "goal": "Represent jobs, machines and schedule"},
    {"id": "T2", "goal": "Find a feasible makespan-reducing operation", "depends_on": ["T1"]},
    {"id": "T3", "goal": "Validate and archive outcome", "depends_on": ["T2"]}
  ],
  "acceptance": ["all hard constraints hold", "new makespan < 7", "trace persisted"]
}
```

### 5.3 ServoSearchRequest and response (illustrative)

```json
{
  "request_id": "search-001",
  "trace_id": "ex001-run-001",
  "query": "feasible local schedule operation reducing makespan",
  "perspective": "load_balance",
  "granularity": "single_job_move",
  "budget": {"max_candidates": 3, "max_steps": 2},
  "context_refs": ["tg-001", "state-A-001"]
}
```

```json
{
  "request_id": "search-001",
  "status": "completed",
  "candidates": [
    {
      "candidate_id": "cand-move-J3",
      "operation": "move J3 from M1 to M2, start at 0",
      "evidence_refs": ["heuristic-load-balance-001"],
      "validation_status": "unvalidated",
      "score": 0.7
    }
  ],
  "score_semantics": "illustrative ranking score, NOT probability of success",
  "steps_used": 1
}
```

The candidate may come from a hand-authored local method catalog. No trained retrieval model is necessary for the first MVP. A method reference must identify a real entry in the experimental catalog; placeholder identifiers above must be populated before execution.

### 5.4 ActionGraph / ERD / Prompt (version 1)

```json
{
  "artifact_id": "ag-001",
  "trace_id": "ex001-run-001",
  "kind": "ActionGraph/ERD/Prompt",
  "version": 1,
  "taskgraph_ref": "tg-001",
  "actions": [
    {"id": "A1", "operation": "copy initial schedule to sandbox"},
    {"id": "A2", "operation": "apply cand-move-J3", "depends_on": ["A1"]},
    {"id": "A3", "operation": "validate feasibility and makespan", "depends_on": ["A2"]},
    {"id": "A4", "operation": "archive transition and evidence", "depends_on": ["A3"]}
  ],
  "execution_permission": "sandbox_only",
  "rollback": "restore state-A-001",
  "gate": "A2 cannot be promoted to production by this example"
}
```

## 6. Executable simulation and independent validation

The executor should operate on a copied schedule and return both before/after states. The validator should be a separate function that independently checks the proposed state rather than trusting the planner's self-report.

Reference pseudocode:

```python
jobs = {"J1": 3, "J2": 2, "J3": 2}
initial = {"M1": [("J1", 0), ("J2", 3), ("J3", 5)], "M2": []}

def apply_move(schedule):
    new = {m: list(items) for m, items in schedule.items()}
    new["M1"] = [(j, t) for j, t in new["M1"] if j != "J3"]
    new["M2"].append(("J3", 0))
    return new

def validate(schedule):
    seen = []
    ends = []
    for machine, entries in schedule.items():
        intervals = sorted((start, start + jobs[job], job)
                           for job, start in entries)
        for i, (start, end, job) in enumerate(intervals):
            assert start >= 0 and end > start
            assert i == 0 or intervals[i - 1][1] <= start
            seen.append(job)
            ends.append(end)
    assert sorted(seen) == sorted(jobs)
    return max(ends, default=0)

before = validate(initial)
after_schedule = apply_move(initial)
after = validate(after_schedule)
assert (before, after) == (7, 5)
print({"feasible": True, "before": before, "after": after, "improvement": 2})
```

Expected output:

```json
{"feasible": true, "before": 7, "after": 5, "improvement": 2}
```

This result is derived from the explicit toy schedule. It is not evidence of generalization to other scheduling problems.

## 7. Validation decision and SOS archive

An accepted transition requires (a) feasibility, (b) improvement under the declared objective, and (c) provenance linking the original task, selected candidate, and executed action. A feasible but non-improving operation should be recorded as `rejected_for_objective`, not silently discarded. An invalid operation should be recorded as `rejected_for_constraint` with the violated predicate.

```json
{
  "transition_id": "sos-001",
  "trace_id": "ex001-run-001",
  "state_a_ref": "state-A-001",
  "operation_ref": "cand-move-J3",
  "state_b_ref": "state-B-001",
  "context": {"domain": "two_machine_scheduling", "constraints_ref": "msg-root-001"},
  "evidence_refs": ["search-001", "ag-001", "validation-001"],
  "validation": {
    "status": "accepted_in_toy_simulator",
    "feasible": true,
    "makespan_before": 7,
    "makespan_after": 5,
    "validator": "independent_schedule_checker_v0"
  },
  "transfer_status": "not_evaluated"
}
```

**Crucial distinction:** `accepted_in_toy_simulator` does not mean `transfer_validated`. The archived SOS is an experience candidate for later retrieval, not a universally applicable method.

## 8. End-to-end orchestration

```text
1. Receive RootTask; assign trace_id and explicit budget.
2. Draft TaskGraph/PRD v1 with acceptance criteria.
3. Call Servo with task, context, perspective and granularity.
4. Preserve candidate IDs, evidence, scores and validation status.
5. Draft ActionGraph/ERD/Prompt v1 linked to TaskGraph v1.
6. Check authorization and static preconditions.
7. Execute candidate on sandbox copy; capture State B or failure.
8. Independently validate feasibility and objective delta.
9. Archive SOS (including failures) and append trace events.
10. Optionally emit a new RootTask proposal from a gap; do not
    automatically execute it without the appropriate gate.
```

At every stage, if the budget expires, return a traceable `stopped_budget` result with unresolved items. A hard-constraint failure blocks promotion; a revised plan requires a new version and an explicit reference to the previous artifact. The executor never treats a retrieval score as permission to act.

## 9. Minimal trace and observable Residuals

Store an append-only JSONL trace with fields such as `trace_id`, `event_id`, `parent_event_id`, `timestamp`, `role`, `artifact_ref`, `event_type`, `outcome`, and optional `observation`. Keep timestamps deterministic or normalized during replay comparisons.

Example trace:

```jsonl
{"trace_id":"ex001-run-001","event_id":"e1","role":"question","event_type":"root_received","artifact_ref":"msg-root-001"}
{"trace_id":"ex001-run-001","event_id":"e2","parent_event_id":"e1","role":"planning","event_type":"taskgraph_created","artifact_ref":"tg-001"}
{"trace_id":"ex001-run-001","event_id":"e3","parent_event_id":"e2","role":"servo","event_type":"candidate_found","artifact_ref":"search-001"}
{"trace_id":"ex001-run-001","event_id":"e4","parent_event_id":"e3","role":"planning","event_type":"actiongraph_created","artifact_ref":"ag-001"}
{"trace_id":"ex001-run-001","event_id":"e5","parent_event_id":"e4","role":"validation","event_type":"accepted_in_toy_simulator","artifact_ref":"validation-001"}
{"trace_id":"ex001-run-001","event_id":"e6","parent_event_id":"e5","role":"archive","event_type":"sos_archived","artifact_ref":"sos-001"}
```

Residuals/Gaps are **observations**, not ownership assignments. If the system discovers that the initial method library contains no candidate, record e.g. `{ "source": "servo", "observation": "no applicable operation", "attempt": "load_balance search", "outcome": "empty", "status": "open" }`. Do not introduce a dedicated Residual BU in this MVP.

## 10. Conformance checklist

- [ ] A RootTask is accepted with a stable trace ID and explicit constraints.
- [ ] TaskGraph and ActionGraph are separately versioned and cross-referenced.
- [ ] Servo retrieval obeys search and candidate budgets.
- [ ] Candidate scores are never labeled validated success probabilities.
- [ ] Execution occurs only on a sandbox copy with an authorization check.
- [ ] Validator independently detects duplicate/missing jobs and overlap.
- [ ] Validator computes the objective from observed State B.
- [ ] Both accepted and rejected transitions can be archived.
- [ ] Archived SOS includes provenance and contextual validation status.
- [ ] Trace can be replayed to reproduce the deterministic outcome.
- [ ] Budget exhaustion and unresolved gaps are explicit terminal outcomes.
- [ ] No BU ownership for Residual/Gaps is assumed.

## 11. Baselines and evaluation

**Baseline B0:** A single LLM (or hand-authored plan) proposes an operation without Servo retrieval.  
**Baseline B1:** Fixed keyword/Top-K retrieval and a single planning pass.  
**Candidate M1:** Bounded Servo retrieval with explicit evidence and two-stage planning.

Measure across a *set of instances*, not only this worked example:

| Metric | Operational definition |
|---|---|
| Feasibility rate | Fraction of executed candidates satisfying all hard constraints |
| Improvement rate | Fraction of feasible candidates strictly improving the objective |
| Mean makespan delta | Before minus after, with distribution and failures reported |
| Evidence completeness | Fraction of decisions with traceable evidence references |
| Replay success | Fraction of traces yielding identical deterministic results |
| Resource cost | Calls, retrieval steps, wall time and/or token cost |
| Archive utility | Improvement on later held-out tasks using stored SOS vs no archive |

Use fixed instances and budgets, random seeds where applicable, and identical validation for all baselines. The toy example is a **smoke test**, not a statistical comparison. For archive utility, use held-out tasks and avoid leakage of the test instances into the method catalog.

## 12. Failure injections

1. **Duplicate job:** schedule J3 twice; validator must reject.
2. **Overlap:** place J2 on M1 at time 2 while J1 runs 0–3; validator must reject.
3. **No improvement:** move J3 to M2 but schedule it at 7–9; valid schedule, rejected for objective.
4. **No retrieval hit:** Servo returns empty candidates; preserve gap and stop or revise within budget.
5. **Expired budget:** stop with `stopped_budget`, preserving partial artifacts.
6. **Missing evidence:** block promotion or mark incomplete per normative SPEC.
7. **Invalid transition transfer:** reuse a move on an incompatible machine eligibility constraint; reject on precondition before execution.

Each injection must produce an auditable outcome rather than silently dropping the record.

## 13. Extension hooks and deliberate leftovers

- **AQSI:** root proposals from validation gaps, subject to a separate selection gate.
- **Adaptive Servo:** replace fixed perspective with bounded perspective/granularity selection.
- **CCC:** attach positive and negative evidence to candidate screening.
- **CEVI:** evaluate contextual equivalence before cross-domain SOS reuse.
- **CDE:** record state deltas, branch alternatives and rollback paths.
- **Servo self-evolution:** compare retrieval policies in replay before any controlled promotion.
- **Residual governance:** infer useful routing/ownership patterns from accumulated traces; do not impose them here.

These hooks do not alter the minimal success criteria for EX-001.

## 14. Expected deliverables and completion gate

An implementation of EX-001 is complete when it produces: (1) versioned RootTask/TaskGraph/ActionGraph records; (2) a bounded Servo search result; (3) an executable sandbox state transition; (4) independent validation; (5) a contextual SOS archive entry; and (6) an append-only, replayable trace including explicit failures. Passing the toy schedule and failure injections establishes **interface-level MVP feasibility only**.

The next experiments are:

- `EX-002-Adaptive-Servo-Search-Lab.md` — does adaptive search outperform fixed retrieval?
- `EX-003-SOS-Transition-Retrieval-Lab.md` — does transition-aware retrieval improve transfer?
- `EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md` — does two-stage planning improve feasibility and traceability?

## 15. Research integrity and Relay note

This document proposes a minimal test harness. It makes no claim of deployed functionality, novel mathematical priority, general scheduling superiority, or autonomous intelligence. All reported numerical values refer to the explicitly specified toy schedule. Negative outcomes, unknowns, and counterexamples are first-class method-learning assets.

**Relay principle:** Build the shortest observable loop first; let repeated evidence inform the next architecture revision.
