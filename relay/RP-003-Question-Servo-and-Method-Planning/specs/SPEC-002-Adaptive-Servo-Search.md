# SPEC-002 — Adaptive Servo Search

**RP-003: Question Generation, Intelligence Servo, and Two-Stage Method Planning**  
**Version:** 0.1.0 (research specification)  
**Status:** Proposed / MVP-oriented; not an implementation claim  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-22

## Abstract

This specification defines a minimal, testable interface and control loop for adaptive Intelligence Servo search. The Servo selects search granularity, perspective, and budget on demand; returns ranked candidates with evidence and uncertainty; and records why it continued, refined, changed perspective, or stopped. It deliberately does not prescribe a specific retrieval engine, BU deployment boundary, or centralized Residual/Gaps manager. Its purpose is to make search behavior observable and falsifiable before building a general self-evolving intelligence system.

---

![Fig-002 — Adaptive Servo Search](../figures/Fig-002-Adaptive-Servo-Search.png)

**Figure 2. Adaptive Servo Search.** The Servo controller adjusts search granularity, perspective, retrieval strategy, and budget according to observed feedback. Candidate retrieval, constraint feasibility, and validated success remain distinct stages.

---

## 1. Scope and normative language

**MUST** indicates an MVP conformance requirement; **SHOULD** indicates a recommended practice; **MAY** indicates an optional extension. These are local research-contract terms, not standards-body assertions.

In scope: request/response contracts, perspective and granularity selection, bounded iterative retrieval, evidence/provenance, stopping, traceability, and tests. Out of scope: fully autonomous question governance, online self-modifying Servo, distributed execution, universal similarity metrics, mandatory CCC/CDE/CEVI integration, and permanent ownership of Residual/Gaps.

The contract extends RP-003 `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`; SPEC-001 is authoritative for shared Relay envelopes and identity conventions. Field names below are illustrative and MUST be reconciled with SPEC-001 before implementation. Do not create parallel incompatible message schemas.

## 2. Core objective

Given a task or planning gap, search for useful methods, cases, operations, or evidence under a finite resource budget. Adapt the *search policy* rather than merely repeating a fixed top-k query.

A policy decision is modeled as:

$$
 a_t=(g_t,p_t,b_t,r_t)
$$

where `g` is granularity, `p` perspective, `b` incremental budget, and `r` retrieval strategy/index. The controller may choose a new action based on the observed evidence and remaining budget:

$$
 a_{t+1}=\pi(q,H_t,B_{remaining})
$$

This is a design abstraction, **not** a claim that a learned optimal policy already exists. The MVP may use transparent deterministic rules.

## 3. Minimum conceptual entities

| Entity | Required meaning | Notes |
|---|---|---|
| `SearchRequest` | task/question and bounded search intent | inherits Relay trace envelope |
| `SearchStep` | one query, chosen perspective/granularity, cost, outcome | append-only per trace |
| `Candidate` | method, example, operation, or evidence item | stable identifier and source |
| `EvidenceRef` | provenance, support/contradiction, scope | no unsupported certainty |
| `SearchResult` | ranked candidates, trace summary, termination reason | success can mean *no match* |
| `SearchFeedback` | downstream validation or relevance feedback | may arrive after completion |

`Residual` or `Gap` MAY be a request trigger or an observed outcome; no BU is assigned permanent ownership in this spec.

## 4. SearchRequest contract

Minimum fields:

- `request_id`, `trace_id`, `schema_version` (aligned with SPEC-001).
- `query`: natural-language or structured task, nonempty.
- `intent`: e.g. `method`, `operation`, `case`, `evidence`, `transition`; extensible.
- `constraints`: applicable hard requirements, with explicit scope.
- `perspective_hints`: optional list, not mandatory routing.
- `granularity_hint`: optional `coarse|medium|fine|auto`.
- `budget`: finite `max_steps`, `max_candidates`, and at least one operational cost bound such as `max_tokens`, `max_calls`, or `max_ms`.
- `allowed_sources`: source scope/permission; defaults must be explicit.
- `return_count`: positive integer bounded by `max_candidates`.

Example (standalone payload fragment; shared Relay envelope omitted):

```json
{
  "request_id": "sr-001",
  "trace_id": "tr-001",
  "schema_version": "0.1.0",
  "query": "Find a low-cost method to reduce vehicles without violating ride-time limits",
  "intent": "method",
  "constraints": [{"key": "max_ride_minutes", "op": "<=", "value": 45}],
  "perspective_hints": ["feasibility", "fleet_cost"],
  "granularity_hint": "auto",
  "budget": {"max_steps": 5, "max_candidates": 30, "max_calls": 8},
  "allowed_sources": ["local_method_archive"],
  "return_count": 5
}
```

Unknown `perspective_hints` MUST be handled explicitly (mapped, ignored with trace note, or rejected); they MUST NOT silently change hard constraints.

## 5. Perspective and granularity

**Perspective** denotes an explicitly named evaluative or retrieval view, such as feasibility, cost, robustness, failure mode, resource usage, or structural transition. Different perspectives MAY use different features, filters, or rankings. Every score MUST identify its perspective and scoring version; scores across perspectives MUST NOT be treated as automatically commensurable.

**Granularity** denotes the abstraction level of retrieval:

- `coarse`: method families or broad structural patterns;
- `medium`: reusable strategies, constraints, and case clusters;
- `fine`: operations, parameters, preconditions, counterexamples, and method slices.

These labels are an MVP convention, not a universal ontology. A controller MAY jump levels if evidence warrants; it SHOULD record the reason. `auto` means the controller selects an initial level.

## 6. Minimum iterative algorithm

```text
function adaptive_servo_search(request):
    validate_request_and_permissions(request)
    remaining = initialize_budget(request.budget)
    history = []
    pool = {}
    state = choose_initial_action(request)  # deterministic rules allowed

    while budget_allows(remaining):
        action = choose_granularity_perspective_and_index(request, history, state)
        hits, usage = retrieve(action, request, remaining)
        remaining = debit_budget(remaining, usage)
        checked = filter_hard_constraints_and_attach_provenance(hits)
        pool = merge_and_deduplicate(pool, checked)
        observation = evaluate_coverage_conflicts_and_uncertainty(pool, action)
        history.append(record_step(action, usage, observation))

        if acceptance_threshold_met(pool, request):
            return result(pool, history, "sufficient_evidence")
        if no_promising_next_action(observation, remaining):
            return result(pool, history, "diminishing_returns")
        state = refine_or_switch_perspective(observation, history)

    return result(pool, history, "budget_exhausted")
```

All loops MUST terminate under configured finite limits, including when retrieval fails or returns repeated candidates. Exceptions MUST return an explicit error status and preserve the partial trace where safe.

## 7. Candidate scoring and evidence

A candidate MAY have separate components for relevance, constraint feasibility, contextual compatibility, support, contradiction, uncertainty, and estimated verification cost. A simple experimental score can be:

$$
 S(c\mid p)=w_r R(c,p)+w_e E(c,p)-w_k K(c,p)-w_u U(c,p)
$$

Weights and component definitions MUST be recorded if used. The score is a **ranking heuristic**, not a probability of success. Hard constraints MUST be checked separately; high relevance MUST NOT override a violated mandatory constraint. Unknown feasibility MUST remain `unknown`, not be coerced to `pass`.

Evidence should carry `source_id`, `claim`, `direction` (`supports|contradicts|neutral`), `scope`, `confidence_kind` (if any), and `validation_status`. A retrieval hit is **not** a validated method. Negative evidence SHOULD localize the failure condition rather than globally delete a method unless a universal exclusion is justified.

## 8. SearchResult contract

Required conceptual fields:

```json
{
  "request_id": "sr-001",
  "trace_id": "tr-001",
  "status": "completed",
  "termination_reason": "budget_exhausted",
  "candidates": [
    {
      "candidate_id": "m-017",
      "kind": "method",
      "source_id": "archive:case-017",
      "perspective": "feasibility",
      "granularity": "medium",
      "rank_score": 0.72,
      "score_version": "heuristic-v0",
      "feasibility": "unknown",
      "validation_status": "unverified",
      "evidence_refs": ["ev-009"]
    }
  ],
  "usage": {"steps": 5, "calls": 6},
  "search_trace_ref": "trace:tr-001"
}
```

Permitted `status`: `completed|partial|failed|rejected`. Termination reasons include `sufficient_evidence`, `diminishing_returns`, `budget_exhausted`, `no_candidates`, `invalid_request`, `permission_denied`, and `retrieval_error`. An empty result MUST be representable without fabricated candidates. A result MUST distinguish retrieval success from downstream validation success.

## 9. Controller policy: MVP before learning

Start with a transparent baseline policy:

1. Search coarse method families under the dominant task perspective.
2. Filter hard constraints and deduplicate.
3. If coverage is weak, change perspective; if candidates are promising but underspecified, refine granularity.
4. If contradictions emerge, inspect failure conditions or request targeted negative evidence.
5. Stop at evidence threshold, diminishing returns, or budget exhaustion.

The policy SHOULD record each choice as `action + reason + observation`. Only after collecting replayable traces should RP-003 evaluate learned routing, bandit selection, or Servo self-evolution. A new policy MUST be tested against frozen tasks before promotion; it must not rewrite its own evaluation baseline during a trial.

## 10. Integration boundaries

### 10.1 Question Generation BU

May supply external or endogenous Root Tasks. Search MUST NOT assume questions are human-authored. Task priority/governance remains outside this specification.

### 10.2 TaskGraph / PRD planning

Servo supports discovery of task patterns, constraints, examples, and missing evidence. The planner remains responsible for synthesis and acceptance of requirements.

### 10.3 ActionGraph / ERD / Prompt planning

Servo supports fine-grained operation retrieval, precondition checking, SOS transition candidates, and counterexample searches. The planner remains responsible for actionable design and explicit validation plans.

### 10.4 SOS / CEVI / CCC / CDE

These are optional plug-in strategies. `transition` retrieval may invoke SOS indexing and CEVI-bounded matching; CCC may provide positive/negative candidate filtering; CDE may track search deltas. None is a required runtime dependency for MVP conformance. Any plug-in MUST obey the same budgets, trace, provenance, and permission contract.

### 10.5 Validation and Method Archive

Downstream results MAY be attached later as `SearchFeedback` keyed to request and candidate IDs. Archive MUST distinguish retrieved, tested, failed, and validated records. Feedback is data for policy analysis, not automatic permission to self-modify.

## 11. Observability and replay

Each step SHOULD log:

`step_id`, `trace_id`, `selected_perspective`, `selected_granularity`, `index`, `query_signature`, `decision_reason`, `candidate_ids`, `evidence_refs`, `cost`, `remaining_budget`, `outcome`, `timestamp_or_sequence`.

The MVP MUST permit deterministic replay with frozen corpus and configuration, or explicitly document sources of nondeterminism. Sensitive inputs and private data MUST follow source access restrictions; logs SHOULD minimize unnecessary content.

## 12. Conformance tests

| ID | Test | Expected result |
|---|---|---|
| AS-001 | Valid request | Accepted and traceable |
| AS-002 | Empty query | Explicit rejection |
| AS-003 | Zero/invalid budget | Explicit rejection, no search |
| AS-004 | No matching candidates | Empty list and `no_candidates` |
| AS-005 | Repeated retrieval hits | Deduplicated; bounded loop |
| AS-006 | Hard constraint violation | Candidate excluded or marked ineligible |
| AS-007 | Missing feasibility evidence | `unknown`, never implicit `pass` |
| AS-008 | Perspective switch | Recorded reason and score provenance |
| AS-009 | Granularity refinement | Trace shows prior observation and new level |
| AS-010 | Budget exhaustion | Finite termination and partial evidence retained |
| AS-011 | Retrieval error | Explicit status, no invented evidence |
| AS-012 | Disallowed source | Denied before retrieval |
| AS-013 | Conflicting evidence | Both support and contradiction retained with scope |
| AS-014 | Replay on frozen corpus | Same trace/results or documented nondeterminism |
| AS-015 | Unverified candidate | Never labeled validated solely by rank |
| AS-016 | Plug-in invocation | Same budgets, permissions, and tracing enforced |

## 13. Experimental baselines and metrics

Compare under identical corpus, tasks, and budgets:

- **B0:** single fixed-perspective, fixed-granularity top-k retrieval;
- **B1:** multi-perspective retrieval with fixed granularity;
- **B2:** multi-granularity retrieval with fixed perspective;
- **B3:** adaptive perspective + granularity controller (this proposal).

Primary metrics: validated useful-candidate recall@k, downstream task success, hard-constraint violation rate, total retrieval calls/tokens/time, and verification cost. Secondary metrics: rank quality, diversity, failure-condition localization, and trace completeness. Report confidence intervals or repeated-trial variability where feasible. Improvement is a hypothesis; a more complex controller may underperform simpler baselines.

## 14. Failure modes and controls

- **Search drift:** changing perspectives loses the original task; retain invariant task constraints.
- **Over-refinement:** expensive fine search without marginal value; cap steps and use stopping criteria.
- **False transfer:** similar transitions hide incompatible preconditions; preserve `unknown` and validate before execution.
- **Score gaming:** controller maximizes its own score; evaluate on external downstream outcomes.
- **Evidence laundering:** retrieved claims appear as facts; attach source and validation state.
- **Premature pruning:** negative evidence applied outside scope; localize exclusions.
- **Infinite self-improvement loop:** no autonomous policy promotion in MVP.
- **Opaque ownership:** Residual/Gaps forced into one BU; leave responsibility open while preserving trace.

## 15. Open residuals and explicit leftovers

1. What is the best measurable proxy for expected information gain or Residual reduction?
2. When should the controller change perspective versus refine granularity?
3. Can scores from distinct perspectives be calibrated without distorting their meaning?
4. What minimal SOS transition representation supports reliable cross-domain retrieval?
5. Which CCC exclusion semantics are sound under weak evidence?
6. How should human intervention or escalation be triggered?
7. When is learned Servo routing justified by enough replay evidence?
8. Where should Residual/Gaps be processed? **Intentionally unresolved.**

These belong in `research/OPEN-RESIDUALS-AND-RELAY.md`, not in mandatory MVP internals.

## 16. Acceptance criteria for RP-003 MVP

A conformant prototype MUST: (i) accept a bounded request; (ii) execute at least one traceable search step; (iii) support at least two perspectives and two granularity levels; (iv) enforce hard constraints and source permissions; (v) return provenance-tagged candidates or a valid empty result; (vi) terminate within budget; (vii) expose its selection decisions; and (viii) distinguish retrieved from validated evidence. Adaptive selection SHOULD be demonstrable in at least one deterministic test case. It need not outperform baselines to be considered *implemented*; superiority is a separate empirical claim.

## 17. Relay and related RP-003 documents

- `../RP-003-Question-Servo-and-Method-Planning.md` — central architecture and MVP boundary.
- `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md` — shared Relay envelope and BU contracts.
- `SPEC-003-Two-Stage-Planning-Loop.md` — planner–Servo interaction.
- `SPEC-004-SOS-Transition-Record-and-Retrieval.md` — transition retrieval record.
- `../extensions/EXT-002-Servo-Self-Evolution-and-Intelligence-Governance.md` — controlled future evolution.
- `../extensions/EXT-003-Positive-Negative-and-Alternating-CCC.md` — evidence filtering.
- `../extensions/EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md` — transfer candidates.
- `../examples/EX-002-Adaptive-Servo-Search-Lab.md` — proposed experimental lab.
- `../research/TESTABLE-HYPOTHESES.md` — empirical hypotheses.

## Closing principle

> **Minimum Viable Structure, Maximum Observable Learning.**

Search decisions must be bounded, inspectable, and testable before Servo is entrusted with changing the mechanisms that make those decisions.
