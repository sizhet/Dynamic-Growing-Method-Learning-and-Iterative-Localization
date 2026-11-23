# SPEC-001 — Minimum BU Interfaces and Relay Contracts

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Version:** 0.1.0 (research specification)  
**Status:** Proposed / MVP contract  
**Scope:** Interface conformance, not internal BU architecture  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-22

## Abstract

This specification defines the smallest interoperable contracts needed to test a method-learning relay from a root question through planning, Servo-assisted retrieval, execution/validation, and experience archival. It intentionally does **not** assign ownership of Residuals/Gaps, require autonomous self-evolution, or prescribe an agent topology. A single process may implement several logical Brain Units (BUs). The goal is **Minimum Viable Structure, Maximum Observable Learning**.

## 1. Status, Normative Language, and Boundaries

`MUST`, `SHOULD`, and `MAY` are normative within this proposed MVP profile, not claims of a deployed standard. Conformance applies to exchanged records and observable behavior, not to the number of services, threads, models, or agents.

**In scope:** root-task intake; Servo request/result; planning artifacts; validation decisions; method/transition archival; traceability; bounded iteration; error handling.  
**Out of scope:** universal Residual taxonomy; autonomous question governance; automatic Servo code changes; production authorization; full CEVI/CCC/CDE algorithms; universal PRD/ERD semantics.

## 2. Logical Roles (Not Mandatory Processes)

| Logical role | Minimum responsibility | MVP implementation |
|---|---|---|
| Question Source / Generation BU | Submit a root question with origin and constraints | Human input or fixed test generator |
| Planning BU | Maintain TaskGraph and ActionGraph revisions | LLM plus structured records |
| Intelligence Servo BU | Return bounded candidate methods/evidence for a request | Local index + simple ranker |
| Execution Adapter | Attempt an authorized action or simulation | Deterministic sandbox |
| Validation Role | Assess specified acceptance criteria and record outcomes | Test harness / human review |
| Method Archive | Preserve traceable reusable experience | JSONL or SQLite |

These roles MAY be combined. A Question Generation BU is an explicit interface even if autonomous generation is disabled in MVP.

## 3. Common Envelope

All exchanged records MUST carry:

```json
{
  "schema_version": "rp003.spec001.v0.1",
  "message_id": "msg-00017",
  "trace_id": "trace-0003",
  "kind": "servo.search.request",
  "created_at": "2026-11-22T18:00:00Z",
  "producer": "planning",
  "payload": {}
}
```

- `message_id` MUST be unique within the run; repeated delivery with the same ID MUST be detectable.
- `trace_id` MUST remain stable across the root task and its descendant events.
- `kind` MUST identify the record type; unknown kinds MUST fail explicitly or be quarantined.
- `schema_version` MUST be checked; unsupported versions MUST not be silently interpreted.
- `created_at` MUST be an ISO-8601 timestamp with offset.
- `producer` MUST identify a logical role or implementation component.
- `payload` MUST be a JSON object.

Optional fields: `parent_message_id`, `artifact_id`, `revision`, `correlation_id`, `provenance`, `budget`, `extensions`. IDs are opaque strings; no distributed-ID infrastructure is required. Provenance MAY include source references, tool versions, and evidence identifiers.

## 4. Minimum Record Contracts

### 4.1 RootTask

```json
{
  "task_id": "task-001",
  "question": "Can we reduce vehicles while respecting route-time constraints?",
  "origin": "human",
  "objective": "Minimize vehicle count",
  "constraints": ["max_route_minutes <= 45"],
  "acceptance_criteria": ["all students assigned", "no route exceeds 45 minutes"],
  "authorization": "simulation_only"
}
```

Required: `task_id`, nonempty `question`, `origin` (`human`, `generated`, or `external_agent`), `constraints` (array, possibly empty), `acceptance_criteria` (array), `authorization`. `objective` SHOULD be supplied; if missing, planning MUST explicitly mark it unresolved rather than inventing authorization. A generated task MUST pass the same intake checks as a human task.

### 4.2 ServoSearchRequest

```json
{
  "request_id": "sr-001",
  "task_id": "task-001",
  "query": "resource-constrained route consolidation",
  "perspectives": ["feasibility", "cost"],
  "granularity": "method_family",
  "budget": {"max_candidates": 5, "max_search_steps": 3},
  "context_refs": ["tg-001-r1"]
}
```

Required: `request_id`, `task_id`, `query`, `budget`. `perspectives` and `granularity` MAY be omitted to allow Servo selection. Budget MUST contain a finite bound on at least one consumable dimension and the harness MUST enforce a finite overall run bound. Servo MUST NOT assume unlimited recursive search. Search-specific refinements belong in SPEC-002.

### 4.3 ServoSearchResult

```json
{
  "request_id": "sr-001",
  "status": "completed",
  "candidates": [{
    "candidate_id": "cand-01",
    "method_ref": "method-route-merge",
    "rationale": "Potential reduction in vehicles",
    "evidence_refs": ["case-17"],
    "assumptions": ["capacity constraints satisfied"],
    "score": 0.71,
    "score_semantics": "local_ranker_v1"
  }],
  "search_cost": {"steps": 2},
  "unresolved": ["travel-time uncertainty"]
}
```

Required: matching `request_id`, `status` (`completed`, `partial`, `no_match`, `error`, `budget_exhausted`), `candidates` array, `search_cost` object. Each candidate MUST have a stable `candidate_id`, a rationale, and explicit assumptions (possibly empty). Scores are **not** probabilities unless calibrated and declared; `score_semantics` MUST accompany any numeric score. A result MUST distinguish absence of evidence from evidence of impossibility.

### 4.4 PlanningArtifact

```json
{
  "artifact_id": "tg-001",
  "task_id": "task-001",
  "stage": "task_graph",
  "revision": 1,
  "nodes": [{"id": "T1", "description": "assign all students"}],
  "edges": [],
  "criteria_refs": ["all students assigned"],
  "evidence_refs": ["case-17"],
  "open_items": ["travel-time uncertainty"]
}
```

Required: `artifact_id`, `task_id`, `stage` (`task_graph` or `action_graph`), positive integer `revision`, `nodes`, `edges`, `open_items`. Node identifiers MUST be unique within an artifact; edges MUST reference existing nodes. An ActionGraph SHOULD reference the TaskGraph revision it implements, and MUST identify the task goals it addresses or explicitly mark them uncovered. PRD/ERD/Prompt are possible projections, not required parallel databases. Detailed stage rules belong in SPEC-003.

### 4.5 ValidationRecord

```json
{
  "validation_id": "val-001",
  "task_id": "task-001",
  "subject_ref": "ag-001-r2",
  "decision": "revise",
  "criterion_results": [{"criterion": "max route <= 45 minutes", "passed": false}],
  "evidence_refs": ["simulation-run-5"],
  "reason": "One route exceeds limit",
  "next_action": "revise_action_graph"
}
```

Required: `validation_id`, `subject_ref`, `decision` (`accept`, `reject`, `revise`, `retry`, `escalate`), `criterion_results`, `reason`. Acceptance MUST be supported by recorded criterion outcomes. `retry` MUST have a bounded retry policy; `escalate` MUST not be silently converted into acceptance. `reject` MUST NOT erase the failed candidate or its evidence.

### 4.6 MethodExperience / SOS (Optional in Minimal Profile)

```json
{
  "experience_id": "exp-001",
  "task_id": "task-001",
  "state_a_ref": "state-before-1",
  "operation_ref": "route-merge-1",
  "state_b_ref": "state-after-1",
  "context_refs": ["capacity-constraints-v1"],
  "outcome": "failed",
  "validation_refs": ["val-001"],
  "reusable_claim": "Do not apply this merge when travel-time bound is violated"
}
```

The minimal archive MUST store at least a trace reference, attempted method/action, and validation outcome. SOS fields SHOULD be populated when both states and an operation are observable; unavailable fields MUST remain explicit rather than fabricated. The full SOS/CEVI retrieval contract belongs in SPEC-004.

## 5. Minimal Relay Sequence

1. Accept `RootTask`; validate schema, authorization and bounded task scope.
2. Planning creates `TaskGraph` revision 1, optionally requesting Servo evidence.
3. Planning creates `ActionGraph` referencing the TaskGraph; further Servo requests MAY occur.
4. Execution Adapter runs an authorized sandbox action or returns a reason it cannot run.
5. Validation records `accept`, `reject`, `revise`, `retry`, or `escalate` with evidence.
6. Archive stores the attempted path, outcome, and reusable experience when available.
7. The run terminates on acceptance, rejection, escalation, or exhausted budget; it MUST NOT loop indefinitely.

Backward revision from ActionGraph to TaskGraph is permitted and MUST increment the relevant revision and preserve lineage. A new RootTask MAY be proposed from observed gaps but MUST be re-admitted through the root-task interface.

## 6. Residual / Gap Handling: Deliberately Unassigned

A `gap` MAY appear as an `open_items` entry, `unresolved` search result, validation reason, or separate event. The MVP MUST preserve its source reference and observed consequence; it MUST NOT require a dedicated Residual BU or central ontology. Recommended minimal optional shape:

```json
{"gap_id":"gap-3","source_ref":"sr-001","observation":"No validated travel-time estimate","attempt_ref":null,"outcome":"open"}
```

A future Relay MAY classify, route, or assign ownership of gaps after empirical evidence accumulates. The interface MUST tolerate unknown `extensions` fields without assigning them mandatory semantics.

## 7. Relay Invariants

- **Traceability:** Every planning artifact, Servo result, validation record, and archived experience MUST link to a root task via `task_id` or `trace_id`.
- **Evidence separation:** Candidate suggestions MUST NOT be presented as validated facts.
- **Revision integrity:** Revising an artifact MUST create a new revision; prior evidence MUST remain accessible.
- **Boundedness:** Each run MUST have finite iteration or cost limits and an explicit terminal status.
- **Authorization:** Execution MUST obey declared permission scope; a simulation-only task MUST NOT trigger real-world actions.
- **Failure preservation:** Rejections, negative examples, and unsuccessful SOS transitions MUST remain representable.
- **Loose coupling:** No BU MUST assume the internal implementation of another BU.
- **No silent success:** Missing criteria, tool errors, or exhausted budget MUST NOT produce `accept`.

## 8. Error and Retry Contract

Every role SHOULD return a structured error with `error_code`, `message`, `retryable`, and `related_ref`. Suggested codes: `INVALID_SCHEMA`, `UNSUPPORTED_VERSION`, `UNAUTHORIZED_ACTION`, `MISSING_REFERENCE`, `BUDGET_EXHAUSTED`, `NO_CANDIDATE`, `VALIDATION_FAILED`, `EXECUTION_ERROR`. A transient failure MAY be retried within budget; a schema or authorization failure MUST be corrected or escalated rather than retried unchanged.

## 9. Conformance Tests (MVP Gate)

| ID | Test | Pass condition |
|---|---|---|
| C-01 | Valid RootTask intake | Trace initialized and task accepted |
| C-02 | Malformed envelope | Explicit rejection, no silent coercion |
| C-03 | Servo request/result correlation | Matching request ID and bounded cost |
| C-04 | Empty Servo results | `no_match` or equivalent; no invented candidate |
| C-05 | TaskGraph to ActionGraph | Lineage and goal coverage represented |
| C-06 | Backward planning revision | New revision with prior revision retained |
| C-07 | Failed validation | `reject`/`revise` with criterion evidence |
| C-08 | Budget exhaustion | Terminal or escalated outcome, no infinite loop |
| C-09 | Failed experience archive | Failure preserved and traceable |
| C-10 | Simulation-only authorization | Real-world action blocked |
| C-11 | Unknown extension field | Preserved/ignored without changing core meaning |
| C-12 | Unsupported schema version | Explicit error |

**Minimum demonstration:** one successful trace, one failed/revised trace, and one budget-exhausted trace; all MUST pass C-01 through C-12 where applicable. This is interface conformance, not proof of intelligence improvement.

## 10. MVP Implementation Profile

A practical first build MAY use one orchestrator, one LLM adapter, one local search index, one deterministic simulator, and one JSONL archive. It SHOULD include a replay harness and a small curated case set. Distributed agents, persistent evolution threads, dynamic question generation, and production connectors are NOT required. Prefer deterministic fixtures for contract tests and separately measure model variability.

## 11. Evaluation and Observability

Record at minimum: `trace_id`, task origin, search count, planning revisions, validation outcomes, terminal reason, consumed budget, and archived experience count. Useful experimental metrics include valid-plan rate, constraint-violation rate, search cost, number of revisions, evidence coverage, and transfer success on held-out tasks. Do not infer superiority without matched baselines and repeated trials.

## 12. Dependencies and Interfaces to Other RP-003 Files

- `SPEC-002-Adaptive-Servo-Search.md`: search policy, granularity, perspective, budgets and stopping.
- `SPEC-003-Two-Stage-Planning-Loop.md`: TaskGraph/ActionGraph semantics and iteration rules.
- `SPEC-004-SOS-Transition-Record-and-Retrieval.md`: detailed transition representation and CEVI-aware retrieval.
- `EX-001-Minimum-Method-Learning-Loop.md`: end-to-end conformance demonstration.
- `research/OPEN-RESIDUALS-AND-RELAY.md`: deliberately unresolved architecture questions.

These files MAY refine their own payloads but SHOULD retain the common envelope and invariant semantics defined here. Any incompatible change MUST increment the schema version and document migration behavior.

## 13. Open Residuals and Deferred Decisions

1. Whether Residual/Gaps deserve a shared event bus, dedicated BU, or remain local annotations.
2. Whether Question Generation is a standalone process or a planning/Servo capability.
3. How to calibrate Servo scores across perspectives and method families.
4. How much TaskGraph/ActionGraph formalism is necessary before it burdens MVP.
5. When a successful SOS experience becomes a reusable method rather than a single case.
6. How to validate Servo self-evolution without self-approval bias.
7. How to distinguish legitimate retries from unproductive loops.

**No premature closure:** these are empirical research questions, not missing mandatory components.

## 14. Claims, Limitations, and Relay

This specification proposes an interoperable MVP contract. It does not establish that the proposed BU decomposition is optimal, that SOS retrieval improves transfer, or that autonomous questioning leads to ASI. Those are separate testable hypotheses. The intended relay is from a minimal observable loop to progressively refined contracts justified by real execution traces and counterexamples.

**Design maxim:** *Minimum Viable Structure, Maximum Observable Learning.*

---

*RP-003 / SPEC-001 v0.1.0 — Proposed research specification. Apache-2.0 project licensing applies where adopted by the repository.*
