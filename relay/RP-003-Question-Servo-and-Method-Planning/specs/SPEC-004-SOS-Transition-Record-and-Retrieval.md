# SPEC-004 — SOS Transition Record and Retrieval

**RP-003: Question Generation, Intelligence Servo, and Two-Stage Method Planning**  
**Version:** 0.1.0 (research specification)  
**Status:** Proposed / MVP-oriented; not an established standard  
**Scope:** Transition experience representation, retrieval, bounded matching, validation and relay

## 1. Purpose

This specification defines a minimal, testable contract for storing and retrieving **State A → Operation → State B (SOS)** experiences in RP-003. Its central engineering hypothesis is that indexing *state changes* as well as initial states, outcomes and operations can improve method-transfer candidate discovery under some task distributions.

It does **not** assume that structural similarity proves causal transfer, nor that a retrieved operation is executable without independent checks. The design follows **Minimum Viable Structure, Maximum Observable Learning**.

---

![Fig-003 — SOS Transition Retrieval](../figures/Fig-003-SOS-Transition-Retrieval.png)

**Figure 3. SOS Transition Retrieval.** Historical State-A, Operation, and State-B records are indexed to support transition-oriented retrieval. CEVI-guided comparison and context-scoped negative evidence help rank candidates, while independent validation determines whether a retrieved operation can be transferred successfully.

---

## 2. Normative language and maturity

**MUST**, **SHOULD**, and **MAY** specify proposed conformance requirements for this MVP, not claims of validated optimal design. Implementations may be single-process and use JSONL files and simple local indexes. Candidate techniques, including CEVI-style contextual matching, CCC, CDE and directional search, remain optional extensions unless explicitly specified as required.

## 3. Conceptual model

The irreducible observation is:

$$
SOS = (S_A, O, S_B)
$$

where `S_A` is the observed pre-operation state, `O` the operation or intervention, and `S_B` the observed post-operation state. A richer experience is:

$$
T = (S_A, O, S_B, C, E, V)
$$

with `C` for context/constraints, `E` for provenance/evidence and `V` for validation status. The recorded transition `Δ` is a *derived representation* with a declared perspective and transformation, not necessarily arithmetic subtraction.

**Observation is not causation.** A historical state change may have been influenced by unrecorded factors; a record MUST NOT automatically assert that `O` caused `S_B`.

## 4. Scope and non-goals

### MVP in scope

- Record successful, failed and inconclusive transitions.
- Retrieve candidates through State-A, State-B, Operation and Transition-oriented views.
- Report evidence, constraints, applicability uncertainties and traceable scores.
- Apply explicit feasibility gates before execution recommendations.
- Preserve negative results and replayable retrieval traces.

### Deferred

- Autonomous execution or self-modification.
- Universal cross-domain equivalence or causal transfer guarantees.
- Mandatory vector databases, distributed indexes or graph infrastructure.
- Fully automated CEVI, CCC, CDE or evolutionary Servo governance.
- A fixed BU owner for Residual/Gaps.

## 5. Minimum record schema

The following is an **illustrative** JSON object, not a JSON Schema document:

```json
{
  "schema_version": "0.1.0",
  "transition_id": "sos-0001",
  "trace_id": "trace-017",
  "state_a": {"features": {"vehicles": 6, "max_ride_min": 48}},
  "operation": {
    "operation_id": "op-route-rebalance",
    "family": "route_rebalancing",
    "parameters": {"max_route_changes": 3},
    "preconditions": ["all_capacity_constraints_satisfied"]
  },
  "state_b": {"features": {"vehicles": 5, "max_ride_min": 47}},
  "context": {
    "domain": "synthetic_school_transport",
    "constraints": ["capacity", "ride_time"],
    "environment_version": "sim-v1"
  },
  "evidence": {
    "source_type": "simulator_run",
    "source_ref": "run-017",
    "observation_type": "observed",
    "causal_status": "unestablished"
  },
  "validation": {
    "status": "accepted",
    "validator_ref": "validator-v1",
    "checks": ["capacity_ok", "ride_time_ok"]
  },
  "created_at": "2026-11-22T00:00:00Z"
}
```

The timestamp and values above are synthetic example data, not an actual experiment.

### 5.1 Required fields

| Field | Type | Requirement |
|---|---|---|
| `schema_version` | string | MUST identify record format |
| `transition_id` | string | MUST be unique within archive |
| `state_a`, `state_b` | object | MUST be present; representation is domain-specific |
| `operation` | object | MUST identify operation and known preconditions |
| `context` | object | MUST declare domain and known constraints |
| `evidence` | object | MUST include provenance reference and observation/causation distinction |
| `validation` | object | MUST include status |
| `trace_id` | string | SHOULD connect to RP-003 relay trace |

`created_at`, environment version and parameterization SHOULD be recorded where available. Unknown values MUST be represented explicitly as unknown or omitted with documented meaning; MUST NOT be fabricated.

### 5.2 Validation states

`accepted`, `rejected`, `inconclusive`, `unvalidated` are record-level statuses. `accepted` means accepted **under the recorded checks and context**, not universally applicable. A rejected record remains retrievable as negative evidence.

## 6. Transition signatures

A transition signature is a declared mapping:

$$
\phi_p(S_A,O,S_B,C) \rightarrow \Delta_p
$$

where `p` is a perspective and `Δ_p` represents the state change under that perspective. Example signatures include resource-count reduction, constraint-satisfaction change, dependency restructuring or latency reduction.

A signature MUST include its perspective identifier, extractor version and feature units or categorical semantics. Missing or incomparable dimensions MUST be flagged rather than silently treated as equal. Different perspectives MAY yield different similarity rankings.

Example:

```json
{
  "perspective_id": "resource-efficiency-v1",
  "extractor_version": "delta-extractor-1",
  "delta_features": {
    "vehicle_count_change": -1,
    "max_ride_minutes_change": -1
  },
  "units": {
    "vehicle_count_change": "vehicles",
    "max_ride_minutes_change": "minutes"
  }
}
```

## 7. Four retrieval views

1. **State-A Index:** retrieve similar starting conditions and constraints.
2. **State-B Index:** retrieve desired outcomes and target properties.
3. **Operation Index:** retrieve operation families, parameterizations and preconditions.
4. **Transition Index:** retrieve directional or structural change signatures under explicit perspectives.

These are *logical views*, not necessarily four physical databases. A simple MVP MAY scan JSONL records and calculate signatures at query time. Hash maps are suitable for exact keys; approximate retrieval requires a separately declared similarity function. Bidirectional retrieval is optional and MUST NOT imply that an operation is reversible.

## 8. Retrieval request contract

```json
{
  "schema_version": "0.1.0",
  "request_id": "req-001",
  "trace_id": "trace-020",
  "query": {
    "state_a": {"features": {"vehicles": 7}},
    "target": {"vehicle_count_change": -1},
    "constraints": ["capacity", "ride_time"]
  },
  "perspectives": ["resource-efficiency-v1"],
  "retrieval_views": ["transition", "state_a", "operation"],
  "top_k": 5,
  "budget": {"max_candidates_scored": 100, "max_search_steps": 3},
  "allow_unvalidated": true
}
```

A request MUST identify a goal or target change, a context/constraint envelope and a finite search budget. It SHOULD specify perspective(s), retrieval views and trace identifier. Unknown targets MAY be expressed as qualitative directional predicates.

## 9. CEVI-guided bounded comparison

Candidate evaluation SHOULD distinguish:

- **Source compatibility:** Is historical `S_A` sufficiently comparable to the present state under a declared perspective?
- **Target compatibility:** Is historical `S_B` or its achieved property relevant to the desired result?
- **Transition compatibility:** Is the *direction and structure* of the change relevant?
- **Precondition feasibility:** Can `O` be applied under the current constraints?
- **Evidence and validation:** What was actually observed, checked or contradicted?

A candidate MAY score highly on transition similarity and still be rejected by a hard precondition gate. Perspective-dependent equality MUST NOT be presented as literal state equality or causal equivalence.

## 10. Scoring and decision semantics

For experimental ranking only, a transparent scoring template is:

$$
R = w_A m_A + w_B m_B + w_\Delta m_\Delta + w_E e - w_U u
$$

where match scores, evidence quality and uncertainty are normalized and weights are recorded. This is **not** a calibrated probability of success. The system MUST separately report hard-constraint feasibility (`pass`, `fail`, `unknown`) and validation status. No high aggregate score can override a hard failure.

Weights, feature extractors and thresholds MUST be versioned for reproducibility. Unknown feasibility SHOULD trigger further investigation, not automatic promotion.

## 11. Retrieval response contract

```json
{
  "request_id": "req-001",
  "trace_id": "trace-020",
  "status": "completed",
  "candidates": [
    {
      "transition_id": "sos-0001",
      "operation_id": "op-route-rebalance",
      "rank": 1,
      "score": 0.72,
      "score_kind": "uncalibrated_ranking",
      "perspective_id": "resource-efficiency-v1",
      "feasibility": "unknown",
      "validation_status": "accepted",
      "evidence_refs": ["run-017"],
      "warnings": ["new-route-capacity-not-yet-checked"]
    }
  ],
  "budget_used": {"candidates_scored": 8, "search_steps": 2},
  "stop_reason": "top_k_reached"
}
```

Candidate results MUST reference source records and preserve the distinction between historical validation and target-task feasibility. Response status MAY be `completed`, `partial`, `budget_exhausted` or `error`. Empty results MUST be valid outputs.

## 12. MVP retrieval procedure

```text
INPUT: target task, constraints, perspectives, finite budget
1. Validate request and initialize trace.
2. Generate or select one or more perspective-specific transition signatures.
3. Retrieve candidates from available logical index views.
4. Deduplicate by transition_id and preserve retrieval provenance.
5. Check operation preconditions and hard constraints.
6. Compare source, target and transition under declared perspectives.
7. Attach historical evidence, counterexamples and uncertainty.
8. Rank feasible/unknown candidates; mark hard failures as rejected.
9. Stop at budget, top-k or declared stopping condition.
10. Return candidates and trace; do not execute automatically.
```

Each step SHOULD produce sufficient trace information to replay the decision. Budget exhaustion MUST return an explicit partial outcome rather than silently suggesting comprehensive coverage.

## 13. Integration with RP-003 interfaces

- **SPEC-001:** use compatible trace identifiers, versioned messages, evidence references and Relay contracts.
- **SPEC-002:** Servo controls perspective, granularity, retrieval strategy and budget; SOS retrieval is one search capability, not a mandatory Servo implementation.
- **SPEC-003:** TaskGraph/PRD MAY use SOS to propose method families; ActionGraph/ERD/Prompt SHOULD perform detailed precondition, feasibility and counterexample checks before promoting an operation.
- **Validation / Archive:** validated runtime outcomes MAY produce new SOS records, including failures; archival policy is implementation-specific.

Residual/Gaps are logged with source and observation; no exclusive BU ownership is assigned.

## 14. Negative evidence and CCC integration

Failed SOS records MAY be indexed by failure predicate, context and violated constraints. Negative CCC SHOULD localize an exclusion to its supported scope (e.g., a parameter range or environment), rather than globally deleting an operation family. Positive CCC MAY aggregate independent support. Alternating CCC MAY iterate candidate support, counterexample retrieval and re-ranking. These are optional algorithms, not required for base conformance.

## 15. CDE and bidirectional extensions

CDE MAY represent search-path deltas, branch choices, rollback and NoSubtree exclusions. Two-way retrieval MAY search from source and desired target and intersect candidate operation families. Reverse transitions require a separately evidenced inverse operation; reversing an index lookup does not reverse a physical operation.

## 16. Security and governance

- Retrieval output MUST NOT grant execution authority.
- External operations MUST pass separate permission and safety gates.
- Sensitive evidence references SHOULD be access-controlled and minimized.
- Records MUST retain provenance and distinguish simulated, observed and hypothesized outcomes.
- Historical evidence MUST NOT be silently overwritten by revised scores.
- A Servo self-update MUST NOT alter independent validation criteria without authorized review.

## 17. Conformance tests

The following tests define the proposed minimum acceptance suite:

| ID | Test | Expected behavior |
|---|---|---|
| SOS-CT-01 | Valid record | Parses and preserves all required fields |
| SOS-CT-02 | Missing state or operation | Rejects malformed record |
| SOS-CT-03 | Duplicate transition ID | Rejects or resolves by explicit version policy |
| SOS-CT-04 | Failed historical transition | Retains and retrieves as negative evidence |
| SOS-CT-05 | Missing perspective features | Reports unknown/incomparable, not false equality |
| SOS-CT-06 | Hard precondition failure | Rejects execution recommendation regardless of score |
| SOS-CT-07 | Similar delta, incompatible source | Exposes incompatibility in result |
| SOS-CT-08 | High similarity, low evidence | Does not label candidate validated for new task |
| SOS-CT-09 | Fixed retrieval budget | Stops and reports budget use |
| SOS-CT-10 | No matching transitions | Returns empty valid result |
| SOS-CT-11 | Deterministic replay | Reproduces ranking with fixed corpus/configuration |
| SOS-CT-12 | Bidirectional lookup | Does not assume inverse operation exists |
| SOS-CT-13 | Multi-perspective comparison | Preserves per-perspective scores and provenance |
| SOS-CT-14 | Cross-version extractor | Flags incompatible signatures or recomputes explicitly |
| SOS-CT-15 | Candidate promotion | Requires target-specific validation gate |
| SOS-CT-16 | Negative CCC scope | Excludes only supported condition/region |

## 18. Experimental baselines and metrics

Suggested comparisons:

- **B0:** State-A-only nearest-neighbor retrieval.
- **B1:** Operation-family retrieval.
- **B2:** Transition-signature retrieval.
- **B3:** Combined State-A + State-B + Transition retrieval.
- **B4:** Combined retrieval with CEVI-guided bounded matching.
- **B5 (optional):** B4 plus scoped negative evidence / CCC.

Evaluate on held-out tasks with known feasibility and outcome labels. Measure candidate recall@k, feasible-operation precision@k, transfer success after independent execution/validation, false-transfer rate, retrieval latency, total validation cost and abstention behavior. Use the same corpus and comparable budgets; report domain-specific failures and confidence intervals where feasible. Do not infer improvement without controlled comparisons.

## 19. Minimal example workflow

A synthetic routing task requests a one-vehicle reduction without violating ride-time or capacity constraints. The Servo retrieves a historical rebalancing transition with a matching resource-reduction signature. CEVI-style comparison flags that the historical fleet has different capacity. The candidate is returned with `feasibility: unknown`; ActionGraph planning requests a capacity check. If that check fails, the failure is archived with its specific constraint context and can guide later Negative CCC exclusion. The process is successful as an *observable learning loop* even if the proposed operation is rejected.

## 20. Open residuals and relay

1. Which transition representations generalize beyond hand-designed feature deltas?
2. When does transition-oriented retrieval outperform state-only or method-only baselines?
3. How should perspective-specific rankings be combined without masking hard conflicts?
4. Can causal preconditions be learned reliably from observational SOS histories?
5. How should failure scopes be generalized without over-pruning?
6. What is the smallest effective physical index for realistic datasets?
7. When should search switch perspectives, refine granularity or abstain?
8. Which BU should own particular Residuals, if any? Leave unresolved pending evidence.

## 21. Acceptance criteria for the first MVP

An implementation is a credible first MVP when it can (a) ingest versioned SOS records, (b) expose all four logical retrieval views even if implemented by scans, (c) retrieve and rank candidates with traceable evidence, (d) enforce hard preconditions and finite budgets, (e) preserve failures and uncertainty, (f) pass the applicable conformance tests, and (g) run a baseline comparison without claiming unverified superiority.

## 22. Related RP-003 documents

- `../RP-003-Question-Servo-and-Method-Planning.md`
- `../extensions/EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md`
- `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`
- `SPEC-002-Adaptive-Servo-Search.md`
- `SPEC-003-Two-Stage-Planning-Loop.md`
- `../examples/EX-003-SOS-Transition-Retrieval-Lab.md` (planned)
- `../research/TESTABLE-HYPOTHESES.md` (planned)

---

**Research position:** The proposed novelty to test is not the existence of state-action-next-state records, but the engineering value of *explicit transition-oriented, perspective-bounded retrieval integrated with Servo planning, evidence and validation*. The system must remain falsifiable, budgeted and open to revision.
