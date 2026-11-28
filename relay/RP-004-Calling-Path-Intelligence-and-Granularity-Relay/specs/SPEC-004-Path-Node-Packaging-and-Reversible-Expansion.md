# SPEC-004 — Path–Node Packaging and Reversible Expansion

*An Evidence-Governed Contract for Recursive Method Growth*

**Version:** 0.1.0  
**Status:** Proposed engineering specification  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## 1. Purpose

This specification defines how a validated Calling Path becomes a reusable Method Node, how that node can be expanded for inspection and repair, and how revised paths can be repackaged without silently losing evidence, constraints, or residuals.

The objective is recursive organizational growth: today's validated path becomes tomorrow's callable resource. A new resource can participate in further paths without requiring every proposal unit to reconstruct its internal organization.

The specification implements the architectural hypothesis of [EXT-004](../extensions/EXT-004-Recursive-Path-Node-Evolution.md). It complements [SPEC-001](SPEC-001-Calling-Path-Generation-Contract.md), [SPEC-002](SPEC-002-Method-Proposal-Unit-Family-Interface.md), and [SPEC-003](SPEC-003-Granularity-Relay-and-Residual-Preservation.md).

Normative terms MUST, SHOULD and MAY indicate required, recommended and optional behavior within this proposed contract. They do not imply an implemented standard.

## 2. Semantic boundaries

A Calling Path is a constrained graph of versioned operations, data dependencies, control transitions and termination conditions. A Method Node is a callable interface backed by a particular implementation and an explicit applicability boundary.

Packaging is a change in organizational granularity. It is not automatically semantic generalization, runtime optimization, or proof of correctness.

Reversible expansion means recovery of the archived structural representation and its provenance. It does not imply reversal of physical actions, external side effects, or reconstruction of a model's hidden computation. An opaque LLM call can be retained as an opaque leaf with an observable interface.

A node can have multiple implementations, but each implementation MUST have its own identity and evidence scope.

## 3. Core invariants

1. **Structural recoverability:** an exact expansion MUST recover the canonical archived graph and dependency manifest.
2. **Boundary preservation:** packaging MUST NOT silently broaden the validated domain or weaken hard constraints.
3. **Evidence continuity:** evidence MUST remain linked to the version, conditions and claims it supports.
4. **Residual continuity:** unresolved residuals MUST remain discoverable, including those hidden by abstraction.
5. **Version immutability:** a published node version MUST NOT be overwritten by a repaired implementation.
6. **Authorization continuity:** packaging and expansion MUST NOT grant new execution privileges.
7. **Bounded recursion:** expansion and execution MUST have explicit resource and termination controls.
8. **Independent validation:** proposal, execution and acceptance MUST remain distinguishable roles.

## 4. Lifecycle and operations

| Operation | Preconditions | Result |
|---|---|---|
| PACKAGE | Graph passes conformance and scoped validation | Staged node with archived graph |
| REGISTER | Artifact integrity and acceptance policy pass | Discoverable versioned node |
| INVOKE | Domain, authorization and dependency checks pass | Execution trace or typed failure |
| EXPAND | Authorized access to archived representation | Exact graph or labeled partial view |
| LOCALIZE | Residual and trace available | Candidate affected subgraph |
| PATCH | Explicit delta and revision budget | New candidate graph |
| REPACKAGE | Revised graph passes required validation | New node version |
| INVALIDATE | Evidence or dependency no longer supports a claim | Scoped suspension and impact record |
| ROLLBACK | Prior version remains eligible | Restored routing, not erased history |

```mermaid
flowchart TD
 A[Validated Calling Path] --> B[Package and archive]
 B --> C[Register Method Node]
 C --> D[Reuse in new Calling Paths]
 D --> E{Residual or dependency change?}
 E -->|No| D
 E -->|Yes| F[Expand and localize]
 F --> G[Apply explicit delta]
 G --> H{Scoped and global validation}
 H -->|Pass| I[Register new version]
 I --> D
 H -->|Fail| J[Retain residual and quarantine candidate]
 J --> F
```

Registration MUST be atomic with respect to the node manifest and its required artifacts. A failed registration MUST NOT expose a partially usable node.

## 5. Method Node Contract

The following YAML is illustrative, not a machine-validated schema. Identifiers and evidence references are local to the example.

```yaml
schema_version: "0.1.0"
node_id: method.lower_bound
version: "1.0.0"
status: staged
interface:
  inputs:
    values: sorted_integer_array
    target: integer
  outputs:
    index: integer
  semantics: first_index_with_value_ge_target_or_length
applicability:
  preconditions: [ascending_order, finite_array]
  postconditions: [index_in_closed_range_0_to_length]
  effects: none
implementation:
  graph_ref: graph.lower_bound.v1
  canonical_digest_ref: digest.lower_bound.v1
  dependencies:
    - id: op.compare_integer
      version: "1.0.0"
  expansion_mode: exact_archived_graph
  max_iterations: input_length_plus_one
evidence:
  - ref: evidence.lb.handworked.v1
    kind: illustrative
    scope: enumerated_examples_only
residuals:
  - id: R-LB-001
    state: retained
    description: exhaustive_validation_not_yet_performed
provenance:
  parent_graph: graph.lower_bound.v1
  supersedes: null
authorization:
  required_capabilities: [pure_compute]
```

The staged status is intentional: illustrative evidence alone does not establish production readiness. A real registry MUST resolve every mandatory reference and verify the digest against a declared canonicalization algorithm.

The interface MUST specify input/output types, semantics, preconditions, postconditions, effects and failure modes. The manifest MUST identify the exact graph, dependencies, evidence, residuals, and provenance. Resource bounds MAY be input-dependent but MUST be enforceable.

## 6. Packaging procedure

The packager MUST freeze the source graph revision and resolve its dependencies. It MUST derive an external interface and verify that internal constraints remain enforced at the boundary or inside the implementation.

The acceptance policy MUST specify which evidence is sufficient for the proposed use. For example, finite test coverage can justify experimental registration without justifying universal correctness.

The packager MUST archive the canonical graph, manifest, relevant evidence references, residual mapping and authorization requirements. It MUST then check artifact integrity and register the version atomically.

Packaging SHOULD be justified by expected reuse, reduced proposal complexity, improved localization, or another measurable benefit. Packaging every path indiscriminately may increase registry overhead and create redundant abstractions.

## 7. Reversible Expansion Contract

```yaml
request:
  node_id: method.lower_bound
  version: "1.0.0"
  mode: exact
  purpose: residual_localization
  residual_ref: R-LB-001
  budget:
    max_depth: 2
    max_nodes: 30
response:
  status: complete
  graph_ref: graph.lower_bound.v1
  integrity_check: required_before_release
  correspondence_ref: mapping.lb.v1
  unresolved_residuals: [R-LB-001]
  opaque_leaves: []
```

Three modes are distinguished:

- **Exact:** retrieve the canonical archived graph and verify integrity.
- **Selective:** expose a bounded subgraph with explicit frontier references.
- **Reconstructed:** propose a new representation when the original is unavailable. This MUST NOT be labeled exact expansion.

The example response is a template, not an observed successful integrity check. A runtime MUST report partial, unavailable, unauthorized or integrity-failed status when appropriate. Partial expansion MUST identify omitted regions and MUST NOT imply complete inspection.

Expansion itself is read-only. Executing an expanded graph requires separate authorization.

## 8. Residual localization and CDE repair

A residual can originate at the external interface, within a node, in its dependency, or in the composition of otherwise valid nodes. Localization SHOULD begin at the coarsest informative level and expand only where evidence warrants it.

A repair record MUST include the source version, residual identifier, affected subgraph, explicit delta, expected effect, validation obligations and rollback reference.

A local patch MUST be checked against both local contracts and affected global constraints. A successful local test does not establish compositional correctness.

Residual states follow SPEC-003: Retained, Localized, Aggregated, Deferred, Out of Scope, Resolved and Unmapped. A residual MUST NOT be marked Resolved merely because a node was repackaged.

## 9. Dependency-aware evolution

The registry MUST maintain forward dependency references and support reverse impact queries. When a dependency changes, the system SHOULD identify affected node versions and their evidence obligations.

A new dependency version MUST NOT silently replace a pinned dependency. Rebinding requires a new candidate revision and an explicit compatibility decision.

Evidence inheritance is claim-specific. Unaffected evidence MAY be reused when its assumptions and dependency scope remain valid. Otherwise, it MUST be marked stale or pending revalidation.

Rollback changes active routing to an eligible earlier version. It does not delete the failed candidate or its residuals, and it cannot undo external effects.

Recursive calls require explicit termination controls. The structural containment relation used for archival expansion SHOULD be acyclic in the MVP; runtime recursion, if supported later, is a separate concern.

## 10. CEVI and conditional equivalence

Let P denote an archived path and N its packaged node. Under a declared domain D, observation projection O, and tolerance epsilon, a behavioral equivalence claim requires:

`distance(O(P(x)), O(N(x))) <= epsilon` for every x in the claimed domain, subject to declared execution conditions.

For deterministic exact interfaces, epsilon can be zero. For stochastic implementations, the observation and statistical acceptance criteria must be specified separately.

The claim MUST account for relevant side effects, failure behavior and constraints. Finite tests support only their stated coverage unless supplemented by a valid proof.

Structural recovery, behavioral equivalence and resource equivalence are separate claims. A node may preserve outputs while changing latency or memory usage.

## 11. Bottom-up example: lower-bound search

Consider a sorted array `[1, 2, 2, 4]` and target `2`. A lower-bound method must return index `1`, not merely any matching index.

A candidate path initializes `lo=0, hi=4`, chooses `mid=floor((lo+hi)/2)`, sets `lo=mid+1` when `values[mid] < target`, and otherwise sets `hi=mid`. It terminates when `lo=hi`.

Hand-worked trace:

| Step | lo | hi | mid | Decision |
|---|---:|---:|---:|---|
| 1 | 0 | 4 | 2 | hi=2 |
| 2 | 0 | 2 | 1 | hi=1 |
| 3 | 0 | 1 | 0 | lo=1 |
| End | 1 | 1 | — | return 1 |

The loop invariant is that all indices below lo have values below target, and all valid indices at or above hi have values at least target. The interval strictly shrinks.

Suppose a proposed implementation instead returns immediately on equality. The same example returns index 2 and falsifies the first-occurrence contract. Expand the candidate, localize the equality branch, replace early return with `hi=mid`, and revalidate.

Additional cases include empty arrays, all-equal arrays, absent targets, and targets outside the array range. A linear scan provides an independent reference implementation.

Once accepted under a declared validation policy, the corrected path can be packaged and reused in a range-query method together with an independently specified upper-bound node. The example demonstrates structural reuse, not measured runtime improvement.

## 12. MVP architecture and acceptance tests

The minimum implementation consists of an immutable artifact store, a node registry, a graph packager, an expansion service, a conformance checker and an independent validation harness. A file-based registry is sufficient initially; a specialized LLM is not required.

| ID | Test | Required result |
|---|---|---|
| T01 | Package valid graph | Manifest and archive resolve |
| T02 | Package missing dependency | Reject |
| T03 | Exact expansion | Canonical digest matches |
| T04 | Corrupt archive | Integrity failure |
| T05 | Selective expansion | Omitted frontier explicitly reported |
| T06 | Unresolved residual | Discoverable after packaging |
| T07 | Broaden domain without evidence | Reject or stage for validation |
| T08 | Unauthorized invocation | Deny without side effects |
| T09 | Local repair | New immutable candidate version |
| T10 | Dependency revision | Impact and stale-evidence records |
| T11 | Failed global validation | Candidate not promoted |
| T12 | Rollback | Eligible prior version restored; history retained |
| T13 | Expansion budget exhausted | Explicit partial result |
| T14 | Recursive containment cycle | Reject in MVP |

These are proposed acceptance tests, not executed results. The first implementation SHOULD prioritize T01–T06 and T09–T11, while enforcing authorization and termination from the outset.

## 13. Evaluation and open residuals

Compare flat path generation with packaged-node reuse under matched tasks and resource budgets. Measure proposal graph size, generation cost, execution cost, task success, localization cost, archive overhead and residual preservation rate. Report cold-start and repeated-use performance separately.

A second comparison should evaluate full expansion versus selective expansion under injected faults, using localization accuracy and total repair cost. A third should compare dependency-aware evidence invalidation with indiscriminate full revalidation.

Open questions include optimal packaging granularity, duplicate-node detection, evidence inheritance across stochastic implementations, registry growth control, and safe treatment of unavailable or proprietary internals.

The initial design deliberately leaves packaging thresholds and dispatcher scoring configurable. Their comparative advantage is an empirical question.

## 14. Integration and relay

SPEC-001 supplies the Calling Path contract. SPEC-002 allows packaged nodes and proposal units to be discovered through heterogeneous interfaces without requiring identical internal mechanisms. SPEC-003 supplies granularity transitions and residual preservation. SPEC-004 adds persistent structural identity, recoverability and version-governed recursive reuse.

See also [EXT-003](../extensions/EXT-003-Granularity-Perspective-and-Mechanism-Relay.md), [EXT-005](../extensions/EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md), and the [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md).

> Package for reuse; expand for understanding; revise through evidence; preserve the unresolved.

The intended growth mechanism is not irreversible compression. It is an expanding repertoire of callable intelligence units whose underlying structures remain available, within declared access and representation boundaries, for continued learning.
