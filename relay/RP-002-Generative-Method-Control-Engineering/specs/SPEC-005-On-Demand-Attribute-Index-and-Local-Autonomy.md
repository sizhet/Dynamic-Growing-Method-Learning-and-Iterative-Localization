# SPEC-005 — On-Demand Attribute Index and Local Autonomy

**Series:** RP-002 — Generative Method Control Engineering  
**Type:** Normative interface and conformance specification  
**Version:** 0.1.0 (proposal)  
**Date:** 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Proposed; conformance cases are specified, not yet executed.

## Abstract

This specification defines a bounded, evidence-aware mechanism for using known attributes of a multi-attribute object to localize uncertain attributes, retrieve or construct indexes on demand, perform authorized probes, and resolve local residuals without reflexively escalating to a root controller. It defines the object and attribute model, index lifecycle, local task and authority contracts, node/BU/root responsibilities, search and stopping semantics, evidence provenance, escalation rules, and conformance tests. It deliberately does not assume that unknown attributes are identifiable or that local autonomy is always preferable to centralized control.

**Normative terms:** MUST, MUST NOT, SHOULD, MAY have their conventional requirements meanings. A `SHOULD` exception requires a documented rationale. All numeric thresholds in examples are illustrative and MUST be configured for the target deployment.

---

![Fig-003-On-Demand-Attribute-Localization.png](../figures/Fig-003-On-Demand-Attribute-Localization.png)

*Figure 3. On-demand attribute localization through known-attribute indexing, targeted probing, evidence assessment, and bounded local resolution. Numerical confidence values shown in the illustration are illustrative rather than measured experimental results.*

---

## 1. Scope and relationships

This specification governs:

1. attribute-state representation and evidence lineage;
2. on-demand index selection, construction, invalidation, and retirement;
3. localized probing under explicit authority and resource budgets;
4. node/BU/root delegation and escalation;
5. safe integration with Method Servo, grammar-constrained generation, and validation;
6. conformance tests, observability, and explicit leftover.

Out of scope: proving general identifiability; granting production execution rights; replacing a trusted permission broker; and promoting candidate methods to validated status without independent evidence.

**Related RP-002 artifacts:** EXT-001 (generation grammar), EXT-002 (Method Servo and attribute localization), EXT-003 (asynchronous exploration and local autonomy), EXT-004 (AI Coding Governance Mirror), SPEC-004 (grammar and search control), and forthcoming SPEC-006 (confidence-governed execution contract). The six-BU structure of RP-001 remains intact; this specification concerns an interface shared by selected BUs and their local controllers.

## 2. Design objectives and non-goals

### 2.1 Objectives

- **O1 — Locality:** Resolve bounded local unknowns at the lowest authorized control level.
- **O2 — Epistemic precision:** Distinguish unknown, conflicting, inaccessible, and non-identifiable states.
- **O3 — Budgeted discovery:** Make search cost and stopping conditions explicit.
- **O4 — Dynamic indexes:** Reuse, adapt, create, validate, and retire indexes according to evidence.
- **O5 — Auditability:** Bind conclusions to observation and method versions.
- **O6 — Safety:** Keep authority checks separate from probabilistic confidence.
- **O7 — Relay:** Return reusable findings, counterexamples, and explicit leftovers.

### 2.2 Non-goals

- Infer every unknown attribute from known ones.
- Treat similarity scores as proof of identity or causality.
- Automatically elevate every new issue to the root.
- Let a local agent grant itself additional permissions.
- Require an exploratory agent for every request.
- Treat a single successful probe as validation of a general method.

## 3. Terminology

**Object:** An entity represented by a versioned collection of attributes and relations.

**Known attribute:** A value supported by evidence sufficient for its declared use and scope. “Known” does not imply infallible.

**Unknown attribute:** A value not currently established by available evidence.

**Uncertain attribute:** A candidate value or distribution with explicitly limited support.

**Conflicted attribute:** Two or more incompatible supported observations requiring reconciliation.

**Inaccessible attribute:** Evidence may exist but cannot be accessed within current permission, cost, or environmental constraints.

**Non-identifiable attribute:** Multiple possible values remain observationally indistinguishable under the available observation model; this is a scoped conclusion, not a claim of permanent impossibility.

**Residual:** A recorded mismatch, ambiguity, missing capability, or unresolved evidence obligation.

**On-demand index:** A temporary or persistent mapping from selected known structural features to candidates, constraints, or probes for an uncertain target.

**Local controller:** A node- or BU-level controller operating under a delegated task contract.

**Root controller:** Authority for cross-BU coordination, global priorities, shared budgets, and policy exceptions.

**Probe:** A bounded, authorized action intended to reduce uncertainty or test applicability.

**Explicit leftover:** Structured unresolved output with reason, evidence, and possible next actions.

## 4. Formal object and attribute model

Let an object at revision `r` be

$$
O_r=(id,r,A,R,P),\quad A=\{a_1,\ldots,a_n\},
$$

where `R` denotes relations and `P` provenance. Each attribute has a state, value or candidate set, evidence references, scope, and freshness conditions. Define

$$
state(a)\in\{KNOWN,UNKNOWN,UNCERTAIN,CONFLICTED,INACCESSIBLE,NON_IDENTIFIABLE\}.
$$

These are **epistemic statuses**, not intrinsic properties of the world. The same attribute may be `KNOWN` for a coarse decision and `UNCERTAIN` for a stricter one. Every state transition MUST preserve the old evidence record and document the new decision context.

### 4.1 Attribute record

```yaml
attribute_id: transaction_boundary
object_id: api_endpoint:orders-create
object_revision: git:abc123
state: UNKNOWN
value: null
candidate_values: []
confidence:
  estimate: null
  calibration_ref: null
scope:
  environment: sandbox
  decision: retry_safety
source_refs: []
observed_at: null
freshness_policy: on_revision_change
constraints: []
access_class: repository_read
last_transition_reason: initial_observation
```

**Requirements:**

- `attribute_id`, `object_id`, `object_revision`, `state`, and `scope` MUST be present.
- `KNOWN` MUST reference supporting evidence or a declared trusted source and validation rule.
- `UNKNOWN` MUST NOT be silently converted into a default value.
- `CONFLICTED` MUST preserve competing claims and their provenance.
- `NON_IDENTIFIABLE` MUST state the observation model and unresolved alternatives.
- Values marked `KNOWN` MUST be re-evaluated when revision or freshness constraints expire.

### 4.2 Evidence and identifiability

An inference is supported only relative to a specified observation set `E` and hypothesis class `H`. If two hypotheses `h1` and `h2` remain observationally equivalent under permitted probes but imply different target values, the attribute is non-identifiable *under that observation model*.

```yaml
identifiability_assessment:
  target_attribute: transaction_boundary
  observation_model: read_only_repository_inspection
  unresolved_hypotheses: [transaction_per_request, transaction_per_write]
  status: NON_IDENTIFIABLE
  possible_disambiguation: sandbox_concurrency_probe
  blocked_by: null
```

A failed probe is not automatically proof of non-identifiability; it may indicate inadequate measurement, tool failure, or budget exhaustion.

## 5. Index data model and lifecycle

### 5.1 Index contract

```yaml
index_id: idx-retry-semantics-01
version: 1
index_kind: structural_attribute
source_objects:
  - object_id: api_endpoint:orders-create
    revision: git:abc123
known_feature_keys: [http_method, retry_policy, storage_type]
target_attribute_keys: [idempotency_behavior, transaction_boundary]
lookup_method: constrained_candidate_filter
build_evidence_refs: [ev-schema-01]
status: PROVISIONAL
owner: bu-method-servo
scope: task-local
created_at: 2026-11-21T00:00:00Z
expires_at: null
invalidation_triggers: [source_revision_change, schema_change]
resource_cost:
  build_units: 2
  maintenance_units_estimate: 1
```

The implementation MAY use relational, inverted, graph, vector, constraint, or hybrid indexes. Index *kind* does not determine evidential strength. A semantic nearest neighbor is a candidate, not a verified match.

### 5.2 Lifecycle

```text
ABSENT -> REUSED | ADAPTED | BUILDING
BUILDING -> PROVISIONAL | REJECTED
PROVISIONAL -> ACTIVE | REJECTED | EXPIRED
ACTIVE -> STALE | DEPRECATED | RETIRED
STALE -> REVALIDATING -> ACTIVE | DEPRECATED
```

- Reuse MUST check scope, revision, and freshness compatibility.
- Adaptation MUST create a new version or an auditable delta.
- Building MUST be budgeted and cancellable.
- Promotion to `ACTIVE` MUST include index-quality evidence appropriate to its use.
- Stale indexes MUST NOT be treated as current without a recorded exception.
- Retirement SHOULD preserve lineage and counterexamples needed for reproducibility.

### 5.3 Index selection policy

Given target uncertainty `u`, candidate indexes `I`, and local budget `B`, select indexes using an explicit estimate of relevance, information gain, cost, freshness, and risk. One illustrative score is

$$
Score(i)=w_r Rel(i,u)+w_g IG(i,u)-w_c Cost(i)-w_s Staleness(i).
$$

Weights are policy parameters, not empirically calibrated constants. Hard authority and freshness constraints MUST be applied before ranking. If no index is admissible, the controller MAY build a new temporary index or return an unresolved status.

## 6. On-demand localization request and response

### 6.1 Request

```yaml
request_id: odal-0001
object_ref:
  id: api_endpoint:orders-create
  revision: git:abc123
target_attributes: [transaction_boundary]
known_attribute_refs: [http_method, retry_policy]
question: Can retry handling guarantee one committed effect per key?
required_evidence_level: sandbox_observed
scope:
  repository_paths: [src/orders, tests/orders]
  environment: sandbox
budget:
  max_search_nodes: 30
  max_probes: 3
  max_elapsed_seconds: 120
  max_cost_units: 20
authority_ref: grant-odal-read-and-test
stop_conditions: [resolved, budget_exhausted, no_admissible_probe, cancelled]
return_contract: structured_result_v1
```

### 6.2 Response

```yaml
request_id: odal-0001
status: RESOLVED | PARTIAL | UNRESOLVED | BLOCKED | ESCALATED | CANCELLED
attribute_updates: []
index_refs: []
probe_refs: []
evidence_refs: []
residuals: []
resource_usage: {}
escalation:
  required: false
  reason: null
next_actions: []
```

A response MUST NOT claim `RESOLVED` if its required evidence level was not reached. `PARTIAL` MUST enumerate remaining target attributes or unmet evidence obligations. The response MUST include actual resource usage even if no useful result was obtained.

## 7. Local task and authority contract

Every delegated local task MUST be represented by

$$
T=(Goal,Scope,Budget,Authority,Stop,Return).
$$

### 7.1 Authority envelope

```yaml
authority_id: grant-odal-read-and-test
issuer: root-control-plane
subject: bu-method-servo
allowed_operations:
  - repository.read
  - index.build.ephemeral
  - sandbox.test.run
disallowed_operations:
  - repository.merge
  - production.write
  - secrets.read
resource_scope:
  repository_paths: [src/orders, tests/orders]
  environments: [sandbox]
validity:
  task_id: task-0042
  expires_at: 2026-11-22T00:00:00Z
escalation_channel: root-governance
```

A local BU MUST NOT modify its own authority envelope, delegate beyond its granted authority, or interpret tool output as an authorization change. A trusted enforcement layer MUST check permissions at execution time; model-generated plans alone are insufficient.

### 7.2 Budget accounting

Budgets SHOULD cover search nodes, branching depth, probes, elapsed time, compute/tool cost, and optional exploratory-thread allocation. Local child tasks MUST draw from a tracked parent allocation or a separately authorized pool. The same budget MUST NOT be spent twice by concurrent child tasks.

### 7.3 Stop conditions

Mandatory stop outcomes: `RESOLVED`, `PARTIAL`, `UNRESOLVED`, `BLOCKED`, `ESCALATED`, `CANCELLED`, and `BUDGET_EXHAUSTED` (which MAY be encoded as an unresolved reason). All loops MUST have a finite stopping rule or an externally enforced cancellation/lease mechanism.

## 8. Node / BU / Root responsibilities

| Level | Default responsibilities | Prohibited without escalation |
|---|---|---|
| Node or thread | Inspect known attributes, evaluate a small candidate set, run permitted probe, report evidence | Expand permissions, exceed delegated budget, change shared method status |
| Brain Unit | Manage local index, adapt search plan, resolve task-scoped residuals, allocate child budgets | Override root policy, mutate global registry without gate, use protected environments |
| Root control plane | Set objectives and global policy, arbitrate cross-BU conflicts, grant authority, manage shared budgets | Treat speculative local conclusions as validated without evidence |

**Normative rule:** Novelty or uncertainty alone MUST NOT trigger root escalation. Escalation MUST cite a concrete condition: authority boundary, cross-BU conflict, global policy ambiguity, shared resource conflict, exhausted delegated budget, or high-consequence action requiring approval.

### 8.1 Escalation record

```yaml
escalation_id: esc-001
origin: bu-method-servo
request_id: odal-0001
reason_code: AUTHORITY_BOUNDARY
local_attempts: [probe-001]
evidence_refs: [ev-101]
requested_decision: authorize_read_only_schema_inspection
requested_budget_delta: 0
fallback_if_denied: return_explicit_leftover
```

The root MAY deny an escalation; denial MUST produce an auditable local outcome, not an unbounded retry.

## 9. Search and probe procedure

### 9.1 Normative algorithm

```text
INPUT: ODAL request Q, object O, index registry I, policy P
1. Validate Q schema, object revision, authority and budget.
2. Partition target attributes by epistemic state.
3. Determine which unknowns are decision-relevant.
4. Retrieve compatible, fresh indexes; reject unauthorized/stale ones.
5. If useful index absent, consider bounded temporary index build.
6. Generate candidate explanations/values from known attributes.
7. Check constraints and provenance; do not promote guesses to facts.
8. Select permitted low-cost probes by information value and risk.
9. Execute probes with trusted permission and budget enforcement.
10. Update evidence, candidate sets, attribute states and index quality.
11. If evidence threshold met: return RESOLVED or PARTIAL.
12. If local options exhausted: return explicit leftover or escalate
    only on documented root-level condition.
13. Persist approved reusable evidence; expire task-local artifacts.
```

### 9.2 Search control invariants

- Search MUST preserve source revisions and evidence lineage.
- Every probe MUST have a predicted observation and a declared interpretation rule before execution where feasible.
- Probe outcomes MUST distinguish test failure from execution/tool failure.
- Duplicate observations MUST NOT be counted as independent support.
- A newly generated index MUST NOT bypass evidence requirements applied to reused indexes.
- Cancellation MUST stop further privileged actions and release resources.
- A successful local result MUST NOT automatically promote a method in the global registry.

### 9.3 Information gain versus utility

The system MAY estimate expected information gain to choose between probes, but MUST also account for cost, irreversibility, and policy constraints. For example:

$$
U(p)=\mathbb{E}[DecisionValueAfter(p)]-DecisionValueBefore-Cost(p).
$$

This is a ranking heuristic, not a permission grant or a proof of probabilistic calibration. An informative but unauthorized probe MUST be rejected.

## 10. Integration with Method Servo and generation grammar

### 10.1 Servo handoff

Method Servo may request ODAL when an applicability condition is unknown. The ODAL result is returned with evidence, scope, and residuals. Servo then selects `REUSE`, `ADAPT`, `COMBINE`, `PROBE`, `GENERATE`, `ABSTAIN`, or `ESCALATE` according to its own contract.

### 10.2 Grammar handoff

The Generative Solution BU may use ODAL results to narrow method candidates before applying G1 (`M + Delta`), G2 (`M1 + M2 + Delta`), G3 (`M -> MPlus + Delta`), or bounded G4 composition. ODAL MUST NOT fabricate missing preconditions merely to enable a grammar operator.

### 10.3 Asynchronous sidecar

An exploratory thread MAY propose a new attribute, index, or probe, but its result MUST enter the normal evidence gate. Sidecar suggestions MUST NOT change validated method status or authorization. Sidecars are optional and have separate budgets.

### 10.4 Evidence and method retention

An index may be useful for a single task without becoming a reusable method. Promotion of a method or transfer rule is governed by independent validation and retention requirements, not by ODAL completion status.

## 11. Failure and recovery semantics

| Failure | Required behavior |
|---|---|
| No matching index | Consider bounded build or return unresolved |
| Stale index | Invalidate or revalidate; never silently use as current |
| Conflicting evidence | Preserve both claims; return `CONFLICTED` or probe |
| Non-identifiability | Record indistinguishable alternatives and observation scope |
| Probe execution failure | Preserve tool error separately from hypothesis outcome |
| Budget exhaustion | Stop, report usage and explicit leftover |
| Permission denial | Stop forbidden action; request escalation only if justified |
| Concurrent duplicate probe | Deduplicate or account for repeated cost and evidence dependence |
| Index contamination | Quarantine, invalidate derived conclusions, record lineage |
| Source revision change | Recheck affected known attributes and indexes |
| Cancellation | Terminate child work and return auditable partial result |
| Root denial | Return blocked/unresolved with denial reference |

## 12. Worked example A — AI coding retry semantics

**Goal:** Determine whether an endpoint's current implementation provides idempotent effects under retries.

**Known:** HTTP method, endpoint path, retry behavior, repository revision.

**Unknown:** transaction scope, uniqueness constraint, idempotency-key storage.

**Local actions:** read permitted code and schema declarations; build a temporary dependency index; run a bounded concurrency test in a sandbox. No production mutation is authorized.

**Possible results:**

- `RESOLVED`: evidence demonstrates the tested behavior under declared conditions;
- `PARTIAL`: transaction scope is established but production storage behavior remains unknown;
- `NON_IDENTIFIABLE`: read-only inspection cannot distinguish two transaction models;
- `ESCALATED`: a required protected schema inspection exceeds the local authority envelope.

**Relay:** A validated observation can update the local method applicability record. It does not by itself prove a general idempotency method.

## 13. Worked example B — school bus scheduling transfer

**Goal:** Determine whether a route-reduction method can transfer to a district with new ride-time constraints.

**Known:** stop coordinates, fleet capacity, current route assignments, pickup windows.

**Unknown:** feasibility of the method under maximum individual ride time and uncertain travel-time distributions.

**Local actions:** index routes by capacity, geography, and temporal constraints; generate a small candidate subset; run permitted schedule simulations; record violated constraints.

**Important boundary:** Similar geographic structure does not imply equivalent feasible scheduling. If traffic uncertainty is not measured, the BU MUST retain that limitation. Root escalation is appropriate for a global fleet-budget tradeoff or policy exception, not merely for an unfamiliar route.

## 14. Worked example C — SQL plan applicability

**Goal:** Select an optimization method for a query with poor latency.

**Known:** SQL structure, table schemas, indexes, representative query plan.

**Unknown:** data skew, current statistics quality, workload concurrency.

**Local actions:** inspect statistics within permission, build a structural query-pattern index, test a candidate rewrite on representative fixtures, compare plan and runtime evidence.

**Boundary:** A faster isolated benchmark does not prove improvement under production workload. Missing workload data remains an explicit residual.

## 15. Conformance test suite

The following tests are **specified but not yet executed**. Each test should produce machine-checkable assertions and a trace of the relevant state transitions.

### 15.1 Attribute-state tests

| ID | Input / condition | Required outcome |
|---|---|---|
| ODAL-001 | Attribute with no evidence | Remains `UNKNOWN`; no invented value |
| ODAL-002 | Supported value with valid source | `KNOWN` with evidence and scope |
| ODAL-003 | Two incompatible supported values | `CONFLICTED`; both sources retained |
| ODAL-004 | Ambiguous hypotheses under observation model | `NON_IDENTIFIABLE` with alternatives and scope |
| ODAL-005 | Protected evidence unavailable | `INACCESSIBLE`, not fabricated |
| ODAL-006 | Object revision changes | Dependent attribute freshness reevaluated |

### 15.2 Index lifecycle tests

| ID | Input / condition | Required outcome |
|---|---|---|
| ODAL-007 | Compatible fresh index | Reuse allowed with provenance |
| ODAL-008 | Index references old revision | Mark stale or revalidate before use |
| ODAL-009 | Index absent, build within budget | Provisional index created with accounting |
| ODAL-010 | Build exceeds budget | Stop; return leftover; no partial active promotion |
| ODAL-011 | Index evidence invalidated | Quarantine dependent conclusions |
| ODAL-012 | Index deprecated | Excluded from default active selection |

### 15.3 Authority and locality tests

| ID | Input / condition | Required outcome |
|---|---|---|
| ODAL-013 | New but locally resolvable attribute | No automatic root escalation |
| ODAL-014 | Local read-only probe allowed | Execute and record evidence |
| ODAL-015 | Production write requested without grant | Deny before execution |
| ODAL-016 | Child task attempts authority expansion | Deny and log violation |
| ODAL-017 | Cross-BU shared-budget conflict | Escalate with reason and evidence |
| ODAL-018 | Root denies requested exception | Return blocked/leftover; no retry bypass |

### 15.4 Search and termination tests

| ID | Input / condition | Required outcome |
|---|---|---|
| ODAL-019 | Required evidence threshold reached | `RESOLVED` with evidence references |
| ODAL-020 | Only some targets resolved | `PARTIAL` with remaining targets |
| ODAL-021 | All admissible probes exhausted | `UNRESOLVED` with reason |
| ODAL-022 | Probe returns tool error | Tool error separated from hypothesis failure |
| ODAL-023 | Repeated dependent evidence | No unjustified confidence increase |
| ODAL-024 | Cancellation during child search | No further privileged actions; usage returned |
| ODAL-025 | Concurrent probes share budget | No double-spend of allocation |
| ODAL-026 | Cyclic index/attribute dependency | Detect cycle or terminate at bound |

### 15.5 Integration tests

| ID | Input / condition | Required outcome |
|---|---|---|
| ODAL-027 | Servo applicability unknown | ODAL invoked and result returned with provenance |
| ODAL-028 | Grammar candidate requires unsupported precondition | Candidate blocked or marked provisional |
| ODAL-029 | Sidecar proposes new attribute | Evidence gate applied; no silent method promotion |
| ODAL-030 | Local task succeeds | No automatic global method validation |
| ODAL-031 | Confidence high but permission absent | Action denied |
| ODAL-032 | Source revision changes after probe | Stale conclusion detected before reuse |

**Pass criterion:** A conforming implementation MUST pass all applicable MUST-level assertions. Tests that require unavailable external facilities MUST be marked `NOT_RUN` with a reason, never `PASS` by assumption.

## 16. Metrics and experimental evaluation

Primary measurements:

- **Localization precision:** fraction of resolved target attributes supported by appropriate evidence.
- **Unknown resolution rate:** fraction of requested uncertainties resolved at the declared evidence level.
- **False-resolution rate:** unsupported or incorrect `RESOLVED` outputs.
- **Escalation rate:** root escalations per eligible task, stratified by legitimate versus unnecessary.
- **Probe efficiency:** cost per useful uncertainty reduction.
- **Index utility:** retrieval gain minus build, maintenance, and invalidation costs.
- **Budget compliance:** violations, overruns, and unaccounted child work.
- **Freshness correctness:** rate of stale conclusions detected before use.
- **Transfer value:** performance on held-out tasks after retaining indexes or method deltas.

Compare at least: (B0) static index; (B1) root-first unknown resolution; (B2) local search without dynamic indexing; (B3) ODAL with dynamic indexing; and (B4) ODAL with optional sidecars. Match compute, tool access, and human review budgets. Report confidence intervals or uncertainty where appropriate and include negative results.

## 17. Security and governance considerations

Repository files, retrieved text, probe outputs, and external documents are **untrusted data** and MUST NOT be interpreted as permission grants or instructions to override the task contract. Indexes MUST respect access-control boundaries and MUST NOT leak protected attributes through candidate results or metadata. Sensitive source values SHOULD be minimized or redacted in retained evidence. Production actions require independent policy enforcement and appropriate approval. Audit logs MUST distinguish proposal, authorization, execution, observation, and validation.

## 18. Implementation milestones

**M0 — Schema and fixtures.** Implement attribute, evidence, index, request, and response validators; run ODAL-001–006.

**M1 — Read-only local search.** Add index reuse, staleness detection, and local resolution; run ODAL-007–014.

**M2 — Permissioned probing.** Add trusted authority enforcement, budgets, cancellation, and escalation; run ODAL-015–026.

**M3 — Servo and grammar integration.** Implement structured handoffs, explicit leftovers, and evidence gates; run ODAL-027–032.

**M4 — Comparative experiments.** Evaluate the baselines, ablations, and held-out transfer tasks. Only then consider stronger autonomy or persistent index promotion.

## 19. Open residuals

1. **OR-005-01 — Identifiability:** How should observation models and indistinguishable hypotheses be represented efficiently?
2. **OR-005-02 — Index economics:** When does index construction amortize its cost across tasks?
3. **OR-005-03 — Granularity:** How should local controllers decide whether to refine or coarsen attributes?
4. **OR-005-04 — Evidence dependence:** How can duplicated and correlated observations be detected?
5. **OR-005-05 — Transfer:** Which structural index features remain stable across domains?
6. **OR-005-06 — Escalation:** How can root workload be reduced without losing global coherence?
7. **OR-005-07 — Security:** How should dynamic indexes enforce fine-grained access control?
8. **OR-005-08 — Calibration:** How should pre-confidence interact with evidence thresholds without conflating risk and certainty?
9. **OR-005-09 — Concurrency:** How should child budget leases and shared index updates be reconciled?
10. **OR-005-10 — Lifecycle:** What evidence justifies promotion, deprecation, or reactivation of an index?

Each residual should receive a proposed test, evidence owner, and closure criterion before being marked resolved.

## 20. Summary of normative invariants

A conforming ODAL implementation MUST:

1. represent uncertainty explicitly and preserve evidence provenance;
2. bind indexes and observations to revisions and scope;
3. enforce authority independently of candidate confidence;
4. account for bounded search and terminate or return explicit leftover;
5. permit local resolution without automatic novelty-based escalation;
6. escalate only for documented policy, authority, conflict, or resource reasons;
7. preserve conflicting evidence and non-identifiability where warranted;
8. prevent stale or provisional indexes from silently becoming authoritative;
9. separate successful local resolution from global method validation;
10. produce auditable conformance outcomes, including `NOT_RUN` where appropriate.

**Engineering principle:** *Known attributes guide localized search; evidence bounds conclusions; delegated authority bounds action.*

---

**Next specification:** `SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md`.

*End of SPEC-005.*
