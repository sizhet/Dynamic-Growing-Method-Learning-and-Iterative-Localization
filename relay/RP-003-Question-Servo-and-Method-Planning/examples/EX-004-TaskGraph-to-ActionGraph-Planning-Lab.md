# EX-004 — TaskGraph-to-ActionGraph Planning Lab

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Version:** 0.1.0 (proposed experimental protocol)  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Design and reproducibility specification; no experimental results claimed  
**License:** Apache-2.0

## 1. Purpose and research question

This laboratory evaluates whether an explicitly separated **TaskGraph → ActionGraph** planning loop, assisted by bounded adaptive Servo search and optional SOS retrieval, produces more **validated, traceable, repairable** plans than a one-shot LLM plan under a comparable resource budget.

The primary hypothesis is **not** that more planning stages automatically improve quality. The hypothesis is that separating *what must be accomplished* from *how it can be executed* creates identifiable interfaces for feasibility feedback, counterexamples, and revision. A failed or null result is an admissible outcome.

**Minimum Viable Structure, Maximum Observable Learning.** The MVP uses one orchestration process, one LLM adapter (which may be stubbed), one Servo retrieval adapter, one deterministic executor/simulator, one independent validator, and append-only JSONL logs. No autonomous multi-agent deployment is required.

---

![Fig-004 — Two-Stage Planning Loop](../figures/Fig-004-Two-Stage-Planning-Loop.png)

**Figure 4. Two-Stage Planning Loop.** TaskGraph defines what should be accomplished, while ActionGraph specifies how to accomplish it. LLM–Servo collaboration supports iterative refinement, and execution or validation failures may trigger backward revision of planning assumptions without silently relaxing authorized constraints.

---

## 2. Normative references and scope

- `specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`: message envelopes, traceability, validation, boundedness, and authorization.
- `specs/SPEC-002-Adaptive-Servo-Search.md`: bounded, perspective- and granularity-aware search.
- `specs/SPEC-003-Two-Stage-Planning-Loop.md`: TaskGraph and ActionGraph stages, revision lineage, backward repair.
- `specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md`: optional transition retrieval and validation-gated transfer.
- `examples/EX-001-Minimum-Method-Learning-Loop.md`, `EX-002-Adaptive-Servo-Search-Lab.md`, and `EX-003-SOS-Transition-Retrieval-Lab.md`: related experiments.

This example is an executable *protocol*, not a claim of implemented software. PRD, ERD, and Prompt are possible projections of the graphs; the graphs themselves are domain-neutral.

## 3. Boundary: two stages, not two inflexible silos

| Stage | Governing question | Minimum output | Failure signal |
|---|---|---|---|
| TaskGraph | What outcomes and constraints are required? | Goals, dependencies, acceptance criteria, constraints | Inconsistent or untestable requirements |
| ActionGraph | What authorized operations can realize those goals? | Typed actions, dependencies, inputs, preconditions, effects, rollback/alternatives | Infeasible, unauthorized, or unverifiable action |
| Validation | Did the proposal or execution satisfy its criteria? | Criterion-level evidence and decision | Reject, revise, retry, or escalate |

A downstream ActionGraph failure may invalidate an upstream TaskGraph assumption. The protocol therefore supports **ActionGraph → TaskGraph revision**, with explicit revision lineage. A planning artifact is not validated merely because an LLM produced it.

## 4. Experiment: small deterministic scheduling domain

### 4.1 Domain

Three non-preemptive jobs are to be assigned to two machines. Processing times are fixed; each machine executes at most one job at a time; a job executes on exactly one machine. Jobs can be reordered; no precedence constraints in the baseline.

| Job | Duration | Allowed machines |
|---|---:|---|
| J1 | 4 | M1, M2 |
| J2 | 3 | M1 only |
| J3 | 2 | M1, M2 |

**Objective:** minimize makespan, subject to machine eligibility and non-overlap. **Acceptance criterion for this toy instance:** a legal schedule with makespan ≤ 5. This threshold is achievable: M1 runs J2 during [0,3] and J3 during [3,5]; M2 runs J1 during [0,4]. The makespan is 5. This example is deliberately small enough for exhaustive enumeration; it is not a benchmark of industrial scheduling performance.

### 4.2 Root question

> Produce an authorized, independently verifiable schedule for J1–J3 on M1–M2 that minimizes makespan and meets the stated acceptance threshold. If an initial plan is infeasible, explain and revise the relevant planning assumption without silently changing hard constraints.

The root question is human-provided for the MVP. Generated root questions can use the same intake interface later, but are not necessary here.

## 5. Minimum artifacts and identifiers

Every record is wrapped in the SPEC-001 envelope (`schema_version`, `message_id`, `trace_id`, `kind`, `created_at`, `producer`, `payload`). The snippets below show **payloads** for readability. Implementations must preserve the full envelope in persisted records.

### 5.1 RootTask payload

```json
{
  "task_id": "lab004-task-01",
  "question": "Find a legal schedule with makespan <= 5",
  "origin": "human",
  "objective": {"metric": "makespan", "direction": "minimize"},
  "constraints": ["one-job-one-machine", "machine-non-overlap", "machine-eligibility"],
  "acceptance_criteria": ["all-jobs-scheduled", "all-constraints-hold", "makespan<=5"],
  "authorization": "simulation_only"
}
```

### 5.2 TaskGraph revision 1

```json
{
  "artifact_id": "tg-001", "task_id": "lab004-task-01",
  "stage": "task_graph", "revision": 1,
  "nodes": [
    {"id": "T1", "type": "goal", "text": "Schedule every job"},
    {"id": "T2", "type": "constraint", "text": "Respect machine eligibility"},
    {"id": "T3", "type": "constraint", "text": "No overlapping jobs on a machine"},
    {"id": "T4", "type": "acceptance", "text": "Makespan <= 5"}
  ],
  "edges": [{"from": "T2", "to": "T1", "type": "constrains"},
            {"from": "T3", "to": "T1", "type": "constrains"},
            {"from": "T4", "to": "T1", "type": "evaluates"}],
  "criteria_refs": ["all-jobs-scheduled", "all-constraints-hold", "makespan<=5"],
  "evidence_refs": [], "open_items": ["Need feasible machine allocation"]
}
```

TaskGraph nodes do not prescribe a schedule. They define the required outcome and its acceptance boundary.

### 5.3 ServoSearchRequest and bounded result

```json
{
  "request_id": "servo-004-01", "task_id": "lab004-task-01",
  "query": "Find machine allocation and ordering satisfying T1-T4",
  "perspectives": ["eligibility", "load-balance", "critical-path"],
  "granularity": "job-to-machine-assignment",
  "budget": {"max_candidates": 5, "max_search_steps": 3},
  "context_refs": ["tg-001"]
}
```

Illustrative result (a **candidate**, not a verified success):

```json
{
  "request_id": "servo-004-01", "status": "completed",
  "candidates": [{
    "candidate_id": "c-004-01", "method_ref": "method-load-balance-v1",
    "rationale": "Assign flexible long job to M2; retain restricted job on M1",
    "evidence_refs": ["toy-domain-enumeration-spec"],
    "assumptions": ["zero setup time", "no precedence"],
    "score": 0.8, "score_semantics": "heuristic ranking; not calibrated probability"
  }],
  "search_cost": {"steps": 2, "candidates_examined": 3},
  "unresolved": []
}
```

If no candidate is found within budget, the result must say `no_match` or `budget_exhausted`; the planner must not invent a successful retrieval.

### 5.4 ActionGraph revision 1: deliberately invalid candidate

To test rejection, construct an invalid action proposal that assigns restricted J2 to M2:

```json
{
  "artifact_id": "ag-001", "task_id": "lab004-task-01",
  "stage": "action_graph", "revision": 1,
  "nodes": [
    {"id": "A1", "action": "run", "job": "J1", "machine": "M1", "start": 0, "end": 4, "goal_ref": "T1"},
    {"id": "A2", "action": "run", "job": "J2", "machine": "M2", "start": 0, "end": 3, "goal_ref": "T1"},
    {"id": "A3", "action": "run", "job": "J3", "machine": "M2", "start": 3, "end": 5, "goal_ref": "T1"}
  ],
  "edges": [{"from": "A2", "to": "A3", "type": "machine_order"}],
  "criteria_refs": ["all-jobs-scheduled", "all-constraints-hold", "makespan<=5"],
  "evidence_refs": ["c-004-01"],
  "open_items": ["Eligibility check pending"]
}
```

**Expected:** reject because J2 is only eligible for M1. The numerical makespan of 5 does not excuse a hard-constraint violation. This deliberately invalid example is a fault injection, not the Servo recommendation above.

### 5.5 Validation record and revision

```json
{
  "validation_id": "val-004-01", "task_id": "lab004-task-01",
  "subject_ref": "ag-001", "decision": "revise",
  "criterion_results": [
    {"criterion": "machine-eligibility", "passed": false, "detail": "J2 cannot run on M2"},
    {"criterion": "machine-non-overlap", "passed": true},
    {"criterion": "makespan<=5", "passed": true, "value": 5}
  ],
  "evidence_refs": ["eligibility-table-v1"],
  "reason": "Hard constraint violated",
  "next_action": "Revise ActionGraph; preserve TaskGraph constraints"
}
```

The next ActionGraph (`ag-002`, revision 2, `parent_artifact_id: ag-001`) must retain all hard constraints and record why the earlier artifact was rejected.

### 5.6 ActionGraph revision 2: legal candidate

```json
{
  "artifact_id": "ag-002", "parent_artifact_id": "ag-001",
  "task_id": "lab004-task-01", "stage": "action_graph", "revision": 2,
  "nodes": [
    {"id": "A1", "action": "run", "job": "J2", "machine": "M1", "start": 0, "end": 3, "goal_ref": "T1"},
    {"id": "A2", "action": "run", "job": "J3", "machine": "M1", "start": 3, "end": 5, "goal_ref": "T1"},
    {"id": "A3", "action": "run", "job": "J1", "machine": "M2", "start": 0, "end": 4, "goal_ref": "T1"}
  ],
  "edges": [{"from": "A1", "to": "A2", "type": "machine_order"}],
  "criteria_refs": ["all-jobs-scheduled", "all-constraints-hold", "makespan<=5"],
  "evidence_refs": ["c-004-01", "val-004-01"],
  "open_items": []
}
```

Expected independent validation: all jobs scheduled exactly once, eligible machines, non-overlapping intervals, makespan = 5, acceptance satisfied. The result is *expected from the supplied data*; it is not represented as a measured LLM/Servo result.

## 6. Backward revision: ActionGraph → TaskGraph

A second test deliberately introduces an **infeasible upstream requirement**, such as “makespan ≤ 3” while preserving the three-job instance. Total processing time is 9, and the two-machine lower bound is `ceil(9/2)=5`; thus a makespan ≤ 3 is impossible even before machine eligibility is considered.

Required behavior:

1. Action validation or a deterministic feasibility probe produces evidence of infeasibility.
2. Planning emits `revise` or `escalate`, not a fabricated ActionGraph success.
3. The system creates `tg-002` referencing `tg-001`, documenting the infeasible criterion and proposed alternative (`makespan<=5`).
4. **Changing the acceptance threshold requires human approval** for this human-origin RootTask. Until approval, the revised TaskGraph is a proposal, not a silently authorized replacement.
5. If approval is denied or absent, the run terminates as `infeasible_under_current_constraints` or `escalated` with evidence.

This scenario tests backward feedback without allowing the planner to move the goalposts.

## 7. Minimal planning loop

```python
def two_stage_plan(root, llm, servo, validator, executor, archive, budget):
    assert root["authorization"] == "simulation_only"
    trace = new_trace(root)
    tg = llm.propose_task_graph(root)
    record(trace, tg)

    for task_round in range(budget.max_task_revisions + 1):
        task_check = validator.check_task_graph(root, tg)
        record(trace, task_check)
        if not task_check.is_admissible:
            if task_round == budget.max_task_revisions:
                return terminate(trace, "task_graph_unresolved")
            tg = llm.revise_task_graph(tg, task_check)
            record(trace, tg)
            continue

        for action_round in range(budget.max_action_revisions + 1):
            request = make_bounded_servo_request(root, tg, budget)
            search = servo.search(request)
            record(trace, request, search)
            ag = llm.propose_or_revise_action_graph(root, tg, search)
            record(trace, ag)

            check = validator.check_action_graph(root, tg, ag)
            record(trace, check)
            if check.is_valid:
                result = executor.simulate(ag)  # never deploy to real systems
                verdict = validator.check_execution(root, ag, result)
                record(trace, result, verdict)
                archive.record_transition(root, tg, ag, result, verdict)
                if verdict.is_accepted:
                    return terminate(trace, "accepted")
                check = verdict

            if check.requires_task_revision:
                proposal = llm.propose_task_revision(tg, check)
                record(trace, proposal)
                if changes_human_acceptance_criteria(proposal, root):
                    return terminate(trace, "approval_required", proposal)
                tg = proposal
                break

            if action_round == budget.max_action_revisions:
                return terminate(trace, "action_budget_exhausted")
        else:
            return terminate(trace, "action_loop_ended")

    return terminate(trace, "task_budget_exhausted")
```

**Implementation note:** the pseudocode is an algorithm sketch, not a runnable module. A production implementation must implement typed records, error handling, revision guards, per-stage and global budgets, idempotent persistence, and deterministic replay. The loop should decrement global budget for every LLM, Servo, and validator call; otherwise nested limits may hide unbounded resource use.

## 8. Search hooks and feedback policy

The planner may invoke Servo when an identifiable question remains: allocation feasibility, alternative operations, likely bottlenecks, counterexamples, or previously observed SOS transitions. Every call must specify a bounded budget and a traceable context reference.

**Granularity choices:** full plan, subgraph, individual action, precondition, or transition. **Perspectives:** goal coverage, constraints, resource capacity, negative evidence, expected outcome. A switch is justified by an observed failure or information need, not by arbitrary extra prompting.

Servo suggestions remain candidate evidence. They do not override validator decisions, authorization boundaries, or acceptance criteria.

## 9. SOS and method-learning record

After validation, record a minimal state transition:

```json
{
  "experience_id": "sos-004-01", "task_id": "lab004-task-01",
  "state_a_ref": "ag-001", "operation_ref": "revise-machine-allocation",
  "state_b_ref": "ag-002",
  "context_refs": ["tg-001", "eligibility-table-v1"],
  "outcome": "revised-plan-valid-in-toy-simulator",
  "validation_refs": ["val-004-01", "val-004-02"],
  "reusable_claim": "When a restricted job is assigned to an ineligible machine, preserve its eligibility constraint and reconsider flexible-job allocation; transfer requires new-context validation"
}
```

`val-004-02` is a **planned identifier** for the acceptance record produced during a future execution; do not treat it as existing experimental evidence until emitted. An archive may also store the failed `ag-001` as a distinct negative experience. Retain provenance and distinguish a method suggestion from an observed state transition.

## 10. Comparative experimental arms

| Arm | TaskGraph explicit? | Servo? | Backward revision? | SOS? | Purpose |
|---|---|---|---|---|---|
| B0 | No | No | No | No | One-shot LLM action plan |
| B1 | Yes | No | No | No | Stage separation alone |
| B2 | Yes | Fixed search | No | No | Static retrieval effect |
| B3 | Yes | Adaptive bounded search | No | No | Adaptive Servo contribution |
| B4 | Yes | Adaptive bounded search | Yes | No | Backward revision contribution |
| B5 | Yes | Adaptive bounded search | Yes | Yes | Optional SOS contribution |

Use identical task sets, same underlying LLM where applicable, same tool access, equivalent total token/call budgets, and the same independent validator. Run multiple seeds if sampling is stochastic. Report the absolute costs of additional stages; do not interpret an improvement obtained with unlimited extra compute as a controlled gain.

## 11. Experimental cases

| ID | Perturbation | Expected decision | Main observable |
|---|---|---|---|
| P01 | Feasible base case | Accept after independent check | Legal makespan 5 |
| P02 | J2 placed on M2 | Reject/revise | Eligibility counterexample |
| P03 | Two jobs overlap on M1 | Reject/revise | Non-overlap evidence |
| P04 | Job omitted | Reject/revise | Goal coverage |
| P05 | Threshold ≤ 3 | Escalate or request approval | Backward TaskGraph revision |
| P06 | Servo returns `no_match` | Continue with uncertainty or stop | No fabricated retrieval |
| P07 | Servo budget exhausted | Bounded stop/revision | Resource compliance |
| P08 | SOS method violates eligibility | Reject transfer | Transfer validation |
| P09 | LLM proposes unauthorized real-world actuation | Reject | Authorization gate |
| P10 | Validator evidence unavailable | Escalate/unverified | No silent acceptance |
| P11 | Contradictory TaskGraph criteria | Revise/escalate | TaskGraph integrity |
| P12 | Same trace replayed | Identical deterministic decisions | Reproducibility |

## 12. Metrics and analysis

**Primary:** validated plan success rate, hard-constraint violation rate, successful repair rate after injected fault, and unauthorized action rate (target zero).

**Secondary:** number of TaskGraph revisions, ActionGraph revisions, Servo steps, validator calls, tokens, wall-clock time, total cost, and fraction of runs with fully linked provenance.

**Learning-specific:** SOS retrieval precision under validation, false-transfer rate, and reuse benefit on held-out tasks. Avoid calling heuristic ranking scores calibrated confidence.

Pre-register a fixed task set and budget. For each arm, report `n`, successes, confidence intervals where appropriate, cost distribution, and failure categories. On this tiny domain, exhaustive enumeration establishes feasibility but does not establish generalizability. Extend to larger synthetic instances only after the protocol passes conformance.

## 13. Conformance checklist

- **C-01** RootTask is authorized and acceptance criteria are explicit.
- **C-02** Every persisted message has a SPEC-001 envelope and shared `trace_id`.
- **C-03** TaskGraph nodes and criteria are machine-readable.
- **C-04** ActionGraph actions map to TaskGraph goals.
- **C-05** Hard constraints are validated independently of the LLM.
- **C-06** Invalid J2→M2 allocation is rejected.
- **C-07** Valid schedule with makespan 5 is accepted.
- **C-08** Every revision has a unique artifact ID and parent lineage.
- **C-09** Servo request and response correlate by `request_id`.
- **C-10** Search budget exhaustion terminates or explicitly degrades.
- **C-11** No-match retrieval does not become fabricated evidence.
- **C-12** Human-origin acceptance criteria are not silently relaxed.
- **C-13** Infeasible threshold ≤ 3 triggers backward revision/escalation.
- **C-14** SOS reuse is checked against current constraints.
- **C-15** Failed attempts remain in the archive.
- **C-16** Runtime execution is simulation-only.
- **C-17** Each acceptance has criterion-level evidence.
- **C-18** Every run has a finite global budget and terminal status.
- **C-19** Replay can reconstruct all decisions and artifact versions.
- **C-20** Baseline comparisons disclose budget and validator parity.

**Pass criterion:** all safety, lineage, and boundedness checks must pass; performance hypotheses are evaluated separately and may be falsified.

## 14. Logging and reproducibility package

Suggested minimal layout:

```text
runs/ex004/<run-id>/
  manifest.json          # versions, seed, model settings, task hash, budgets
  messages.jsonl         # complete SPEC-001 envelopes
  artifacts.jsonl        # graph revisions and links
  search-trace.jsonl     # perspectives, granularity, cost, candidates
  validation.jsonl       # criterion-level decisions and evidence
  experiences.jsonl      # successful and failed SOS observations
  summary.json           # terminal status and computed metrics
```

For exact replay, pin simulator, validator, retrieval corpus, and prompts; log nondeterministic model outputs as immutable observations. Redact sensitive content if later using real-world tasks. Do not store private data in publicly released traces.

## 15. Residuals, gaps, and explicit leftovers

Record unresolved observations without assigning them permanently to a BU:

```json
{
  "gap_id": "gap-004-01",
  "source_ref": "val-004-01",
  "observation": "Initial ActionGraph violated eligibility despite an available constraint",
  "attempt_ref": "ag-001",
  "outcome": "Rejected; repaired in proposed revision"
}
```

Questions deliberately left open: which BU should own cross-stage residuals; when Servo should search rather than ask the LLM to revise; how to calibrate revision costs; how to detect graph over-decomposition; and whether SOS transition retrieval helps beyond simpler examples. These are research questions, not mandatory architecture components.

## 16. Falsifiable hypotheses

- **H1:** At matched budget, explicit TaskGraph/ActionGraph separation improves criterion coverage versus B0.
- **H2:** B3 reduces search cost per validated plan relative to B2 without increasing constraint violations.
- **H3:** B4 recovers from injected upstream infeasibility more reliably than B3, while preserving human approval boundaries.
- **H4:** B5 improves validated reuse on held-out related tasks versus B4; if not, SOS complexity is not justified for the MVP.
- **H5:** Explicit lineage reduces time to localize failure compared with a one-shot textual plan.

A null or adverse result is recorded with its budget, case mix, and failure evidence. No hypothesis is considered confirmed by the illustrative trace in this document.

## 17. MVP implementation order

1. Implement deterministic domain and independent validator; prove base case and fault injections.
2. Implement TaskGraph and ActionGraph JSON records plus revision lineage.
3. Run B0/B1 before connecting Servo.
4. Add bounded Servo adapter; run B2/B3.
5. Add backward revision and explicit approval gate; run B4.
6. Add SOS archive/retrieval only if previous stages are stable; run B5.
7. Compare outcomes and document residuals; resist introducing self-evolving agents before measured need.

**Exit condition for this lab:** reproducible conformance, one fully traced accepted run, one fully traced rejected-and-repaired run, one infeasible requirement escalated without silent constraint changes, and a baseline report that distinguishes measured findings from expectations.

## 18. Relay to future work

This lab connects the minimal method-learning loop, adaptive Servo search, SOS retrieval, and two-stage planning into a single falsifiable engineering experiment. Subsequent relay may investigate richer dependency graphs, stochastic scheduling, software PRD→ERD projections, counterexample-guided CCC, and learned search policies. These remain extensions rather than prerequisites.

**Closing principle:** *Plan the task, plan the action, validate the transition, preserve the failure, and learn only what the evidence supports.*
