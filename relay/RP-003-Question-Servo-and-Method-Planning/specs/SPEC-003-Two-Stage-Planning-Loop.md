# SPEC-003 — Two-Stage Planning Loop

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Version:** 0.1.0 (research specification)  
**Date:** 2026-11-22  
**Status:** Proposed; implementation and empirical claims unvalidated  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## Abstract

This specification defines a minimal, testable two-stage planning loop for bottom-up method learning. Stage I constructs a **TaskGraph / PRD** describing goals, requirements, dependencies, constraints, and acceptance criteria. Stage II constructs an **ActionGraph / ERD / Prompt** describing candidate operations, prerequisites, execution dependencies, validation and recovery procedures. Both stages alternate LLM synthesis with bounded, evidence-carrying Servo searches. The design supports backward revision from ActionGraph to TaskGraph, preserves negative results, and does not prescribe a permanent owner for Residuals or Gaps. It is a proposed contract, not a claim of demonstrated effectiveness.

## 1. Scope and non-goals

### 1.1 In scope

- RootTask intake from a human or Question Generation BU.
- Two-stage planning with explicit artifact types and versioned revisions.
- Bounded LLM–Servo iterations, evidence provenance, and stopping decisions.
- Feasibility challenges and controlled backward revisions.
- Pre-execution validation plans and execution authorization boundaries.
- Traceable relay to Execution, Validation, and Method Archive.

### 1.2 Out of scope for the MVP

- Full autonomous question governance and ASI claims.
- General-purpose agent orchestration or independent BU processes.
- Automatic Servo self-modification or unrestricted prompt execution.
- A mandatory centralized Residual/Gaps BU or ontology.
- A complete causal transfer engine, CEVI proof system, or production ERD compiler.

**Principle:** Minimum Viable Structure, Maximum Observable Learning.

---

![Fig-004 — Two-Stage Planning Loop](../figures/Fig-004-Two-Stage-Planning-Loop.png)

**Figure 4. Two-Stage Planning Loop.** TaskGraph defines what should be accomplished, while ActionGraph specifies how to accomplish it. LLM–Servo collaboration supports iterative refinement, and execution or validation failures may trigger backward revision of planning assumptions without silently relaxing authorized constraints.

---

## 2. Normative language and compatibility

**MUST**, **MUST NOT**, **SHOULD**, and **MAY** are normative only for implementations claiming conformance to this proposed SPEC-003 v0.1.0. The specification extends the conceptual contracts of `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md` and the bounded search behavior of `SPEC-002-Adaptive-Servo-Search.md`. Where concrete fields differ across revisions, an adapter MUST preserve `trace_id`, version, provenance, budget, and validation semantics; this document does not assert that other specifications already contain identical JSON schemas.

Logical roles (Question Generation, Planning, Servo, Execution, Validation, Archive) MAY be implemented within one process.

## 3. Conceptual model

```text
RootTask (human or Question Generation BU)
     |
     v
[Stage I: TaskGraph / PRD]
 LLM synthesis -> gaps/uncertainties -> bounded Servo search
        ^                                 |
        +--------- evidence/revision -----+
     |
     v
TaskGate: accept | revise | reject | escalate
     |
     v
[Stage II: ActionGraph / ERD / Prompt]
 LLM synthesis -> operation/transition candidates -> Servo search
        ^                                         |
        +--------- feasibility/critique ----------+
     |
     +---- backward change request ----> Stage I
     |
     v
ActionGate: accept | revise | reject | escalate
     |
     v
Execution authorization -> Execution -> Runtime Validation
     |
     v
MethodExperience / SOS archive -> future Servo and questions
```

A `Prompt` is an execution-facing *proposal*, not permission to execute. `ERD` is a domain-dependent engineering representation (e.g., entity relationships or execution requirements); the specification does not assume a single universal meaning.

## 4. Minimal artifacts

### 4.1 RootTask

Required: `task_id`, `trace_id`, `origin` (`human|question_bu|external_agent`), `question`, `constraints`, `created_at`. Optional: `priority`, `authorization_scope`, `context_refs`, `requested_outcomes`.

### 4.2 TaskGraph / PRD (`TaskArtifact`)

Required: `artifact_id`, `trace_id`, `version`, `root_task_id`, `goals`, `requirements`, `task_nodes`, `task_edges`, `constraints`, `acceptance_criteria`, `assumptions`, `evidence_refs`, `status`.

Each task node MUST have a stable `node_id`, a description, and a measurable or explicitly unresolved outcome. Task edges MUST identify source, target, and dependency type. A PRD may be rendered as prose but the underlying TaskArtifact MUST be machine-checkable.

### 4.3 ActionGraph / ERD / Prompt (`ActionArtifact`)

Required: `artifact_id`, `trace_id`, `version`, `task_artifact_ref`, `action_nodes`, `action_edges`, `preconditions`, `expected_effects`, `validation_plan`, `recovery_plan`, `evidence_refs`, `status`.

Every action node MUST reference at least one task goal or explicitly declare itself an enabling action. Candidate operations MUST NOT be marked validated merely because an LLM recommended them. Executable prompts MUST be treated as untrusted instructions until authorized by the execution boundary.

### 4.4 PlanningIteration

Required: `iteration_id`, `trace_id`, `stage`, `input_artifact_ref`, `identified_issues`, `servo_request_refs`, `servo_result_refs`, `change_summary`, `output_artifact_ref`, `cost_usage`, `decision`.

### 4.5 GapObservation (minimal, owner-neutral)

Required: `gap_id`, `trace_id`, `source_artifact_ref`, `observation`, `attempted_response`, `outcome`. Optional: `evidence_refs`, `severity`, `owner_hint`, `next_action`. The `owner_hint` MUST NOT be interpreted as permanent BU ownership.

### 4.6 GateDecision

Required: `gate_id`, `trace_id`, `stage`, `artifact_ref`, `decision`, `reasons`, `reviewer_type`, `timestamp`. Allowed decisions: `accept|revise|reject|escalate`. Runtime validation MAY additionally return `retry` when the same authorized action can safely be repeated under specified conditions.

## 5. Stage I — TaskGraph / PRD generation

1. **Initial synthesis:** LLM interprets RootTask and proposes goals, scope, constraints, task dependencies, assumptions, and measurable acceptance criteria.
2. **Identify uncertainties:** Extract actionable gaps, conflicts, and unknowns without requiring a centralized Gap Manager.
3. **Servo query:** Request on-demand retrieval with perspective, granularity, cost budget, and evidence requirements.
4. **Evidence integration:** Reconcile supporting and contradictory evidence; retain provenance and unresolved disagreements.
5. **Revision:** Produce a new immutable TaskArtifact version, with a delta summary.
6. **Gate:** Accept when acceptance criteria are testable and blocking ambiguities are resolved or explicitly deferred; otherwise revise, reject, or escalate.

Candidate SOS transitions MAY be noted in Stage I, but detailed transfer feasibility is deferred to Stage II. Human participation MAY be inserted at any gate or iteration.

## 6. Stage II — ActionGraph / ERD / Prompt generation

1. **Initial action synthesis:** Map accepted TaskArtifact goals to candidate actions, prerequisites, interfaces, resources, and expected effects.
2. **Servo search:** Retrieve relevant methods, prior action paths, SOS transitions, failure cases, and alternatives under a bounded budget.
3. **Feasibility analysis:** Check preconditions, resource and permission constraints, CEVI-style context compatibility where available, and transfer risks.
4. **Critique and falsification:** Seek counterexamples, incompatible assumptions, and failure regions; negative evidence must not silently disappear.
5. **Validation design:** Define tests, acceptance thresholds, reject/revise/retry conditions, runtime observations, and rollback or safe-stop actions.
6. **Revision:** Update the ActionArtifact and preserve delta and provenance.
7. **Gate:** Accept a candidate action plan only after structural checks and pre-execution criteria pass; acceptance is not execution authorization.

## 7. Backward revision and consistency

Stage II MAY request changes to Stage I when a task requirement is infeasible, contradictory, under-specified, or unnecessarily costly. Such a request MUST include:

- `affected_task_node_ids`
- `blocking_evidence_refs`
- `proposed_change`
- `reason` (`infeasible|conflict|ambiguity|cost|safety|other`)
- `action_artifact_ref`

A backward change creates a **new** TaskArtifact version. Previously accepted versions remain auditable. The ActionArtifact MUST be marked stale until revalidated against the revised TaskArtifact. A system MUST cap backward-revision cycles or escalate rather than loop indefinitely.

### Task–Action consistency invariant

For each accepted task goal, there MUST be either (a) one or more supporting action nodes and a validation path, or (b) an explicit unresolved/deferred marker. Each accepted action MUST map to a goal, constraint, or enabling dependency. This is traceability, not a proof of real-world feasibility.

## 8. Servo search contract within planning

A planning search request SHOULD include:

```json
{
  "trace_id": "trace-001",
  "stage": "action",
  "question": "Which operation reduces fleet count while preserving ride-time limits?",
  "perspectives": ["feasibility", "cost", "robustness"],
  "granularity": "method_or_operation",
  "max_calls": 3,
  "max_candidates": 10,
  "required_evidence": true
}
```

The Servo result MUST distinguish `candidate`, `supported`, `contradicted`, and `validated` status, or provide an equivalent unambiguous status mapping. Search scores are **ranking aids**, not probabilities of success unless calibrated and tested. The planner MUST respect budget exhaustion and report incomplete evidence instead of claiming exhaustive search.

## 9. Validation and authorization

Three distinct validation surfaces SHOULD be represented:

| Surface | What is tested | Typical result |
|---|---|---|
| Task validation | goal clarity, conflicts, measurable criteria | accept/revise/reject/escalate |
| Action validation | preconditions, dependencies, transfer suitability, test design | accept/revise/reject/escalate |
| Runtime validation | observed effects, safety, performance, side effects | accept/reject/retry/revise/escalate |

**Non-negotiable:** PlanningGate acceptance MUST NOT automatically trigger external side effects. Execution requires a separately enforced authorization scope. A rejected or failed operation MUST be archived with its failure context, not transformed into a success example.

## 10. Termination, budgets, and failure handling

Each stage MUST have finite `max_iterations` and at least one finite resource bound (`max_servo_calls`, time, or token/cost limit). Implementations MUST expose termination reasons: `accepted`, `rejected`, `escalated`, `budget_exhausted`, `stalled`, or `error`.

A stalled stage SHOULD escalate or return a partial artifact with unresolved issues. Missing evidence MUST NOT be silently filled by fabricated citations. Failure to retrieve SOS candidates MUST NOT block ordinary planning if a non-transfer baseline remains available.

## 11. Reference orchestration pseudocode

```python
def plan(root_task, limits):
    trace = new_trace(root_task.trace_id)
    task = initial_task_synthesis(root_task)
    task_gate = iterate_stage("task", task, limits.task, trace)
    if task_gate.decision != "accept":
        return partial_result(task_gate, trace)

    task = task_gate.artifact
    for cycle in range(limits.max_backward_cycles + 1):
        action = initial_action_synthesis(task)
        action_gate = iterate_stage("action", action, limits.action, trace)
        if action_gate.decision == "accept":
            return planning_result(task, action_gate.artifact,
                                   authorization="required", trace=trace)
        if action_gate.backward_change is None:
            return partial_result(action_gate, trace)
        if cycle == limits.max_backward_cycles:
            return escalated_result("backward_cycle_limit", trace)
        task = revise_task_with_evidence(task, action_gate.backward_change)
        task_gate = iterate_stage("task", task, limits.task, trace)
        if task_gate.decision != "accept":
            return partial_result(task_gate, trace)
        task = task_gate.artifact


def iterate_stage(stage, artifact, budget, trace):
    for i in range(budget.max_iterations):
        issues = identify_issues(artifact)
        if gate_conditions_met(stage, artifact, issues):
            return gate("accept", artifact)
        if budget.exhausted():
            return gate("escalate", artifact, reason="budget_exhausted")
        evidence = servo_search(issues, budget.remaining())
        artifact = revise_with_provenance(artifact, evidence, issues)
        trace.record(stage, i, issues, evidence, artifact)
    return gate("escalate", artifact, reason="iteration_limit")
```

This pseudocode is illustrative, not an executable reference implementation. Implementations MUST ensure the gate checks do not accept unresolved blocking constraints.

## 12. Minimal end-to-end example: school-bus scheduling

**RootTask:** Reduce the number of vehicles without exceeding capacity or maximum ride-time limits.

**TaskGraph:** Goal G1 = minimize vehicle count; constraint C1 = capacity; C2 = ride time; criterion A1 = no constraint violations; criterion A2 = compare fleet size against a fixed baseline.

**Stage I Servo:** Retrieve known formulations, constraints, and baseline methods; document assumptions about route times and student counts.

**ActionGraph:** A1 load data; A2 construct feasible routes; A3 apply a candidate route-merging operation; A4 validate capacity and ride time; A5 compare against baseline; A6 archive results.

**Stage II SOS search:** Retrieve prior `high_vehicle_count -> route_merge -> lower_vehicle_count` transitions, including failed cases. CEVI-guided comparisons are optional; validate transfer preconditions before trying the operation.

**Backward revision:** If ride-time limits make the target fleet size infeasible, request revision of G1 or its priority rather than repeatedly generating infeasible route merges.

**Runtime:** Execute only in a sandbox simulator. Record successful and failed operations as distinct experiences with evidence and context.

## 13. Conformance tests

| ID | Test | Pass condition |
|---|---|---|
| P003-01 | Human RootTask intake | origin and trace preserved |
| P003-02 | Question-BU RootTask intake | same planning contract works |
| P003-03 | Stage I synthesis | TaskArtifact includes goals and criteria |
| P003-04 | Task dependency validation | invalid edges rejected or flagged |
| P003-05 | Servo evidence integration | provenance survives revision |
| P003-06 | Contradictory evidence | conflict retained, not silently discarded |
| P003-07 | Task gate | blocking ambiguity prevents acceptance |
| P003-08 | Stage II synthesis | actions map to tasks or enabling needs |
| P003-09 | SOS absence | baseline planning continues |
| P003-10 | Negative transfer case | failure preconditions flagged |
| P003-11 | Action validation plan | acceptance and recovery criteria exist |
| P003-12 | Backward revision | new TaskArtifact version created |
| P003-13 | Stale action detection | prior ActionArtifact invalidated after task change |
| P003-14 | Cycle bound | repeated backward changes terminate |
| P003-15 | Budget exhaustion | partial result and reason reported |
| P003-16 | Execution separation | accepted plan does not auto-execute |
| P003-17 | Failure archive | failed operation retains context and evidence |
| P003-18 | Gap owner neutrality | record valid without assigned BU owner |
| P003-19 | Trace replay | artifact and iteration lineage reconstructable |
| P003-20 | Human review | reviewer decision and rationale recorded |

A conforming MVP MUST pass all applicable tests; optional CEVI/CCC/SOS extensions MUST NOT be required for core conformance.

## 14. Evaluation protocol and baselines

Compare on the **same tasks, models, budgets, and execution environment**:

- **B0:** One-shot LLM plan.
- **B1:** Multi-round LLM self-revision without Servo retrieval.
- **B2:** Fixed retrieval plus LLM revision.
- **P:** Two-stage LLM–Servo planning with bounded feedback.

Measure requirement coverage, task–action traceability, constraint violation rate, executable-plan success, counterexample discovery, iteration count, latency, and total compute cost. Report variance across task seeds and disclose human interventions. An improvement claim requires predeclared criteria and replicated results; more iterations alone are not evidence of method learning.

## 15. Observability and method-learning relay

The system SHOULD log: RootTask origin; every artifact version; evidence references; Servo search parameters and costs; issue observations; gate decisions; execution authorization; runtime outcomes; and archive IDs. These observations MAY later inform Question Generation, Servo search-policy changes, or method extraction. The current MVP MUST NOT infer that archived experiences are validated general methods without additional testing.

## 16. Explicit leftovers / open residuals

1. Should Residuals/Gaps eventually have a dedicated BU, shared service, or distributed ownership?
2. Which Stage I/II boundaries remain useful outside software engineering?
3. When should TaskGraph be revised versus ActionGraph locally repaired?
4. How should CEVI matching confidence be calibrated across domains?
5. Which SOS transition features generalize without hiding causal incompatibilities?
6. How can Servo learn search policies without contaminating its own evaluation?
7. When is a human gate necessary, and how should its cost be measured?
8. Which criteria indicate that an extra BU is warranted by observed workload?

These are research questions, not hidden implementation obligations.

## 17. Relationship to RP-003 materials

- `../RP-003-Question-Servo-and-Method-Planning.md` — main research framing.
- `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md` — conceptual message contracts.
- `SPEC-002-Adaptive-Servo-Search.md` — bounded search protocol.
- `SPEC-004-SOS-Transition-Record-and-Retrieval.md` — planned SOS details.
- `../extensions/EXT-001-Autonomous-Question-Generation-and-Root-Tasks.md` — autonomous roots.
- `../extensions/EXT-002-Servo-Self-Evolution-and-Intelligence-Governance.md` — future self-evolution.
- `../extensions/EXT-003-Positive-Negative-and-Alternating-CCC.md` — candidate constraint operations.
- `../extensions/EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md` — transfer research.
- `../examples/EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md` — planned planning experiment.
- `../research/OPEN-RESIDUALS-AND-RELAY.md` — open architectural choices.

## 18. Closing principle

**Specify the minimum observable relay; do not prematurely specify the entire intelligence system.** TaskGraph and ActionGraph are revisable structures, Servo search is a bounded service, and real execution evidence—not architectural preference—should guide subsequent BU evolution.
