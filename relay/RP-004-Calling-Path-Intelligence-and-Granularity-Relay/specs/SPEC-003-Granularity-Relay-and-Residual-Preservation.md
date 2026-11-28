# SPEC-003 — Granularity Relay and Residual Preservation

## A Contract for Cross-Granularity Method Learning, Localization, and Evolution

| Metadata | Value |
|---|---|
| Parent | DGML-IFL / RP-004 |
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Date | 2026-11-27 |
| License | Apache-2.0 |
| Status | Proposed specification; implementation and validation pending |

## 1. Purpose and scope

Granularity Relay changes the resolution at which a method, task, evidence item, or residual is represented and operated upon. It allows DGML-IFL to move between coarse organizational decisions and fine-grained mechanisms rather than repeatedly searching within a fixed representation.

This specification defines the minimum contract for such transitions. It does not prescribe a universal hierarchy, require lossless compression of every representation, or assume that finer resolution always improves performance. Its primary requirement is that abstraction must not silently erase information needed for subsequent validation, localization, or repair.

The terms MUST, SHOULD, and MAY denote mandatory, recommended, and optional requirements within this proposed contract.

## 2. State and identity model

A relay state is represented as:

`S = (T, M, g, p, k, C, E, R, B)`

where T is the task, M the method revision, g the granularity descriptor, p the perspective, k the computational mechanism, C the constraints, E the evidence registry, R the residual registry, and B the remaining resource budget.

Granularity MUST be described relative to an entity and operation, not merely by a numeric level. For example, a scheduling method may be coarse at the machine-assignment level and fine at the task-precedence level simultaneously. Granularity descriptors MAY form a partial order; incomparable descriptors MUST NOT be forced into a single total order.

Each state MUST carry an immutable revision identifier. A relay creates a new revision rather than overwriting the source. Perspective and mechanism changes MUST be declared separately even when performed together with a granularity change.

## 3. Relay operations

| Operation | Meaning | Required output |
|---|---|---|
| ABSTRACT | Replace detailed structure with a coarser representation | Mapping, boundary contract, retained references |
| EXPAND | Reveal a finer representation or retrieve an archived structure | Expanded graph, provenance, unresolved gaps |
| LOCALIZE | Select the smallest useful region implicated by evidence | Candidate regions and localization rationale |
| REPAIR | Propose a constrained method delta in a selected region | New revision, impact set, validation obligations |
| RECOMPOSE | Integrate a revised region into its enclosing method | Integration checks and revised mappings |
| SWITCH | Change to an incomparable granularity or representation | Explicit correspondence and loss declaration |
| ROLLBACK | Restore a previously authorized revision | Restored state reference and retained audit history |

Expansion of a previously packaged method SHOULD recover its archived structure. Newly synthesized decompositions MUST be identified as proposals, not represented as recovered historical traces. Recomposition MUST check interfaces and global constraints, not only the repaired region.

## 4. Request contract

The following YAML is illustrative, not a machine-enforced schema.

```yaml
relay_request:
  contract_version: '0.1.0'
  request_id: GR-001
  source_state_ref: method://schedule/v1
  operation: EXPAND
  target:
    entity_ref: node://assign-tasks
    granularity: individual-task-assignment
    perspective: makespan-and-feasibility
    mechanism: deterministic-search
  trigger:
    residual_refs: [R-001]
    rationale: inspect the assignment responsible for excess makespan
  constraints:
    hard_refs: [C-001, C-002]
    permitted_changes: [assignment]
    forbidden_changes: [task-duration, machine-count]
  budget:
    max_candidate_evaluations: 16
    max_relay_depth: 2
  authorization: propose-only
  required_outputs:
    - correspondence_map
    - residual_disposition
    - evidence_disposition
    - validation_obligations
```

A request MUST identify the source revision, target scope, operation, constraints, budget, and authorization. A missing or ambiguous target MAY result in a clarification request or a bounded localization proposal. A proposal-only authorization MUST NOT permit execution or persistent promotion.

## 5. Response contract

```yaml
relay_response:
  request_id: GR-001
  status: proposed
  source_state_ref: method://schedule/v1
  candidate_state_ref: method://schedule/v2-candidate
  correspondence_map:
    - source: node://assign-tasks
      targets: [node://assignment-A, node://assignment-B]
      relation: decomposes-to
      coverage: partial
  information_loss:
    - item: historical-search-order
      disposition: archived
      ref: archive://schedule/v1/trace
  residual_disposition:
    - source: R-001
      targets: [R-001a]
      status: localized
      rationale: imbalance originates in the assignment region
  evidence_disposition:
    - source: E-001
      status: retained
      scope: original-revision-only
  validation_obligations:
    - check-all-tasks-assigned-once
    - check-machine-loads
    - compare-makespan-under-same-input
  resource_usage:
    candidate_evaluations: 0
  unresolved: [global-optimality-not-yet-established]
```

Allowed response statuses are `proposed`, `abstained`, `budget_exhausted`, and `rejected`. Validation and promotion are separate lifecycle events. The response MUST report any missing mapping, unavailable archive, or unsupported operation as an explicit residual.

## 6. Correspondence and conditional equivalence

A correspondence map MAY be one-to-one, one-to-many, many-to-one, or many-to-many. Each entry MUST identify source and target entities, relation, coverage, and relevant scope. An aggregate node can correspond to several finer nodes without claiming behavioral equivalence.

Following the CEVI perspective, equivalence MUST be conditional on a declared observable, domain, tolerance, and assumptions. For instance, two scheduling representations may be equivalent with respect to makespan while differing in fairness or robustness.

The system MUST distinguish structural correspondence, semantic equivalence, and empirical agreement. Unknown equivalence is not failure, but it MUST remain unknown until supported. A lossy transformation MAY be accepted if its loss is declared, authorized, and compatible with the target task.

## 7. Residual preservation invariants

Every source residual MUST receive an explicit disposition:

| Disposition | Meaning |
|---|---|
| retained | Remains applicable at the target level |
| localized | Mapped to one or more finer regions |
| aggregated | Represented by a coarse residual with child references |
| deferred | Preserved but not addressed in the current budget |
| out_of_scope | Not applicable to the target scope; source remains intact |
| resolved | Closure supported by evidence and an explicit criterion |
| unmapped | Correspondence is unknown; investigation remains open |

Residual identity and lineage MUST survive splitting and merging. Aggregation MUST preserve child references and MUST NOT imply that all child residuals share the same cause. An unresolved residual MUST NOT be converted into a resolved residual solely because it is invisible at the target granularity.

Resolution MUST cite a validation result, criterion, scope, and method revision. A regression MAY reopen a residual. Unknown or unmapped residuals that threaten hard constraints MUST block promotion until resolved or excluded through an authorized scope restriction.

## 8. Evidence and constraint preservation

Evidence records MUST retain provenance, observation or derivation type, original revision, and applicability conditions. A source result MUST NOT automatically become evidence for a modified target revision.

Evidence disposition values SHOULD include retained, projected, invalidated, stale, and pending-revalidation. Projection MUST state the transformation and why the evidence remains relevant. Aggregation MUST NOT count the same underlying observation as independent corroboration.

Hard constraints MUST remain enforceable after relay. If a coarse representation cannot express a constraint, a referenced checker or validation obligation MUST preserve it. A constraint change requires separate authorization. Soft objectives MAY be reprioritized only with explicit scope and policy.

## 9. Lifecycle and IFL integration

```mermaid
flowchart TD
    A[Task and residual] --> B[Select granularity and relay operation]
    B --> C[Generate candidate and correspondence]
    C --> D{Conformance checks pass?}
    D -->|No| E[Record residual or abstain]
    D -->|Yes| F[Authorized execution and validation]
    F --> G{Acceptance criteria met?}
    G -->|No| H[Localize and propose delta]
    H --> B
    G -->|Yes| I[Recompose and check global constraints]
    I --> J{Integration passes?}
    J -->|No| H
    J -->|Yes| K[Promote revision and retain lineage]
```

Conformance MUST precede runtime. Runtime validation MUST precede promotion. Local success does not establish global success. Recomposition failure returns to localization or rollback rather than silently promoting a partially repaired method.

A relay controller MUST bound depth, repeated states, and resource use. It SHOULD detect oscillation between representations. When the budget is exhausted, it MUST return the best supported state and explicit leftover obligations rather than fabricate completion.

## 10. Granularity selection as method learning

The controller SHOULD record why a relay was selected and what it achieved. A candidate selection policy may estimate expected benefit from residual localization, solution improvement, reusable structure, and uncertainty reduction, minus transformation, validation, and execution costs.

Such a score is a heuristic, not a calibrated probability or universal utility function. Hard constraints remain gates rather than compensable penalties. Metrics SHOULD be normalized within a declared task family and compared against a no-relay baseline under equal resource budgets.

A learned relay policy MAY recommend a finer or coarser representation, a mechanism switch, or no relay. The policy itself is a versioned method and is subject to the same evidence and residual governance. A successful instance does not establish general superiority of its relay strategy.

## 11. Bottom-up example: two-machine scheduling

Consider four independent tasks with durations 8, 7, 6, and 5, assigned without preemption to two identical machines. Each task must be assigned exactly once. The objective is minimum makespan.

A coarse proposal assigns tasks 8 and 7 to machine A and 6 and 5 to machine B. The loads are 15 and 11. The total duration is 26, yielding a lower bound of 13. Residual R-001 is the gap of 2 between the current makespan and this bound. The bound alone does not prove that 13 is achievable.

EXPAND reveals individual assignments. LOCALIZE identifies the assignment region as a candidate cause of the gap. REPAIR exchanges tasks of durations 7 and 5. The revised loads are 13 and 13. The new schedule is feasible and meets the lower bound, proving optimality for this particular instance.

RECOMPOSE returns the repaired assignment to the coarse scheduling method. R-001 can be closed for this input with the feasible schedule and lower-bound proof as evidence. The broader residual, whether the exchange heuristic reliably finds optimal schedules on unseen inputs, remains open.

This example illustrates a valid local-to-global proof under simple assumptions. It does not establish that the same exchange rule works with precedence, heterogeneous machines, or additional objectives. Those extensions require separate contracts and validation.

## 12. MVP conformance and acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| GR-T01 | Abstract a graph with an open residual | Preserve residual identity and references |
| GR-T02 | Expand an archived node | Recover the correct revision or declare archive unavailable |
| GR-T03 | Synthesize a new decomposition | Mark it as proposed, not historical |
| GR-T04 | Split one residual into two | Preserve parent-child lineage |
| GR-T05 | Aggregate residuals | Preserve child references and closure criteria |
| GR-T06 | Attempt closure without evidence | Reject closure |
| GR-T07 | Reuse evidence after method modification | Require applicability check or revalidation |
| GR-T08 | Hide a hard constraint during abstraction | Preserve checker obligation or reject |
| GR-T09 | Repair locally but violate global constraint | Reject promotion |
| GR-T10 | Exceed relay budget | Return bounded result with explicit leftovers |
| GR-T11 | Roll back a failed revision | Restore source and retain audit history |
| GR-T12 | Execute the scheduling example | Obtain feasible makespan 13 and scoped proof |

These tests are proposed acceptance criteria, not executed results. The MVP SHOULD begin with a small graph, an append-only registry, deterministic checkers, and an LLM-based relay proposer. A dedicated granularity-selection model is not required.

## 13. Integration boundaries

- [SPEC-001 — Calling Path Generation Contract](SPEC-001-Calling-Path-Generation-Contract.md): supplies candidate graph and validation lifecycle.
- [SPEC-002 — Method Proposal Unit Family Interface](SPEC-002-Method-Proposal-Unit-Family-Interface.md): exposes granularity relay as a proposal capability.
- [SPEC-004 — Path–Node Packaging and Reversible Expansion](SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md): specializes archival packaging and expansion.
- [EXT-003 — Granularity, Perspective, and Mechanism Relay](../extensions/EXT-003-Granularity-Perspective-and-Mechanism-Relay.md): provides conceptual foundations.
- [EX-003 — Cross-Granularity Method Repair Lab](../examples/EX-003-Cross-Granularity-Method-Repair-Lab.md): provides the intended experimental companion.

CDE supplies a compatible constrained-delta and rollback perspective; CEVI supplies conditional equivalence semantics; RP-003 supplies on-demand servo and variable-resolution retrieval concepts. These are conceptual integration points, not claims of existing interoperable implementations.

![Granularity relay and recursive path-node evolution](../figures/Fig-003-Granularity-Relay-and-Recursive-Path-Node-Evolution.png)

*Planned Fig-003: bidirectional granularity transitions with evidence, residual lineage, and recursive method growth.*

## 14. Open residuals and relay invitation

The specification leaves open the choice of a machine-readable schema, granularity descriptor algebra, scalable correspondence storage, calibrated relay utility, and efficient invalidation of dependent evidence. Further research should compare adaptive relay with fixed-granularity search under matched budgets, including cases where relay overhead makes performance worse.

Contributors are invited to implement the smallest conforming loop, report counterexamples, and propose constrained deltas to the contract. Negative results should be retained alongside successful cases.

**A granularity transition may change what intelligence sees and how it operates, but it must not silently change what intelligence knows, owes, or has yet to establish.**
