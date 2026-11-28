# SPEC-001 — Calling Path Generation Contract

**DGML-IFL / RP-004 — Calling Path Intelligence and Granularity Relay**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0 | **Date:** 2026-11-27  
**Status:** Proposed specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose

This specification defines the boundary between method proposal and method execution in Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL). It enables an LLM, retrieval engine, imitation-leap unit, symbolic planner, or hybrid generator to propose a structured calling graph without requiring the consumer to share its internal computational mechanism.

A calling path is a proposed organization of callable intelligence resources, not a transcript of hidden neural computation. A generated explanation may help interpret a proposal but does not establish its correctness. The contract governs externally represented methods and observable execution records.

The intended lifecycle is proposal → conformance → authorization → execution → validation → falsification/localization → revision or bounded admission to the method library.

The key words MUST, MUST NOT, SHOULD and MAY indicate requirements, recommendations and options within this proposed specification.

## 2. Scope and non-goals

The contract covers task context, candidate graphs, resource references, assumptions, constraints, budgets, evidence, residuals and revision lineage. It supports sequential, conditional and bounded iterative methods. Parallel execution is optional in the MVP.

It does not prescribe a model architecture, require disclosure of private chain-of-thought, guarantee correctness, or grant execution authority. Training a specialized Calling Path LLM is a later research option. Functional independence precedes model independence.

## 3. Conceptual model

A method candidate is represented as a constrained calling graph:

`M = (V, E, I, O, C, A, B, R)`

- V: callable operations or explicitly unresolved operation slots.
- E: control and data dependencies, including guarded transitions.
- I/O: typed inputs and outputs.
- C: inherited and local constraints.
- A: assumptions and applicability boundaries.
- B: resource and termination budgets.
- R: known residuals and unresolved obligations.

A graph is a method representation, not the method's entire semantics. The referenced operations, state model, guards, environment and execution policy are necessary to interpret it.

## 4. Roles and authority

| Role | Responsibility |
|---|---|
| Requester / Question Servo | Supply task, context, constraints and budget |
| Proposal unit | Generate candidate graphs and declare uncertainties |
| Registry | Resolve versioned operation identities and contracts |
| Conformance checker | Reject malformed or incompatible proposals |
| Execution controller | Authorize and execute permitted operations |
| Validator | Evaluate outputs against independent acceptance criteria |
| IFL unit | Localize failures and propose bounded revisions |
| Method library | Preserve validated methods, evidence and lineage |

A single implementation MAY serve multiple roles, but role-specific records MUST remain distinguishable. A proposer MUST NOT self-authorize an external action or mark its own untested prediction as observed evidence.

## 5. Request contract

The request MUST contain a unique request identifier, task statement, input schema or typed input references, acceptance criteria, hard constraints, available resource registry snapshot, and finite budget. It SHOULD include known residuals, prior attempts, perspective, granularity and preferred mechanisms.

Hard constraints MUST NOT be silently relaxed. Conflicting or insufficient requirements MUST produce a clarification or blocked result. Preferences MAY be traded off only within the supplied policy.

```yaml
contract_version: '0.1.0'
request_id: req-001
task: Find a target in an ascending integer array
inputs:
  values: {type: 'array<int>'}
  target: {type: int}
acceptance:
  - id: ac-1
    rule: Return a valid matching index or -1 iff absent
constraints:
  - id: c-1
    rule: Do not mutate input
    strength: hard
assumptions:
  - id: a-1
    rule: Input is sorted ascending
    verification: caller_contract
registry_snapshot: registry-demo-v1
budget:
  max_candidates: 2
  max_steps: 1000
  max_wall_ms: 5000
  max_model_tokens: 4000
context:
  granularity: method
  perspective: correctness_and_cost
  mechanism: unrestricted_within_registry
known_residuals: []
```

Budget limits are ceilings, not targets. A runtime MUST enforce applicable limits independently of the generator.

## 6. Response contract

The response MUST identify the request, generator and contract version. It MUST use one of `proposed`, `needs_clarification`, `blocked`, or `no_candidate`. Only `proposed` may carry executable candidates; even these are not yet authorized.

Each candidate MUST include identity, revision, entry point, nodes, edges, input/output bindings, constraints, assumptions, acceptance references, termination policy, residuals and provenance. Optional confidence estimates MUST state their basis and MUST NOT be interpreted as calibrated probabilities without calibration evidence.

```yaml
contract_version: '0.1.0'
request_id: req-001
response_id: resp-001
generator: {id: proposal-unit-demo, version: '0.1.0'}
status: proposed
candidates:
  - id: binary-search-candidate
    revision: 1
    parent_revision: null
    registry_snapshot: registry-demo-v1
    entry: n1
    nodes:
      - id: n1
        operation: binary_search@1.0.0
        inputs: {array: '$input.values', key: '$input.target'}
        outputs: {index: int}
    edges: []
    outputs: {index: '$node.n1.index'}
    terminal_nodes: [n1]
    constraint_refs: [c-1]
    assumption_refs: [a-1]
    acceptance_refs: [ac-1]
    termination: {max_steps: 1000, on_limit: blocked}
    evidence: []
    residuals:
      - id: r-1
        location: n1
        description: Boundary behavior not yet tested
        status: open
        blocking: true
    provenance: {mechanism: llm_proposal, validation_status: untested}
```

The example is illustrative; registry entries and acceptance rules require concrete implementations. Blocking residuals prevent production admission, but MAY permit authorized sandbox tests intended to resolve them.

## 7. Node and edge semantics

Every node MUST have a unique identifier within its graph. An executable node MUST reference a registry operation by immutable version or content identity. An unresolved slot MUST be explicitly marked non-executable. Inputs MUST bind to request inputs, constants, or available upstream outputs with compatible types. Effects, permissions, failure modes and cost bounds are obtained from the registry and checked against request policy.

An edge MUST specify source, destination and kind (`control` or `data`). Conditional control edges MUST include machine-evaluable guards. Multiple outgoing guards MUST be mutually exclusive or have an explicit priority rule; missing coverage MUST lead to a defined failure state. Data edges MUST specify ports. A join MUST define which predecessors are required.

Cycles are prohibited in the initial MVP unless represented as a registered bounded-loop operation. Later graph-native cycles MUST declare an iteration ceiling, progress condition and failure exit. All reachable execution branches MUST terminate or fail within enforced budgets. Static reachability alone does not prove termination.

## 8. Evidence, confidence and residuals

Evidence records MUST distinguish `hypothesis`, `observed`, `derived`, and `external_reference`. Observed records require a run identifier, input identity, operation versions, output or artifact reference, evaluator identity and outcome. Derived records require premises and derivation provenance. External references do not automatically validate a candidate.

Residual records MUST include identity, description, scope, location (node, edge, graph, assumption or environment), status and blocking flag. A residual MAY have multiple possible locations until localization improves. Unknown location MUST be represented explicitly rather than guessed.

A revision MUST preserve unresolved residual identities or record a justified mapping to replacement residuals. Closing a residual requires evidence and a closure reason. Removing a failed branch from a graph does not erase the evidence of its failure.

Pre-confidence is a proposal prioritization signal. Post-validation confidence is conditional on tested scope and evaluator reliability. Neither substitutes for hard constraints.

## 9. Conformance before runtime

The checker MUST verify the following in order, returning structured diagnostics:

| Code | Condition |
|---|---|
| CP-001 | Required fields and supported contract version |
| CP-002 | Unique identities and valid references |
| CP-003 | Registry operation resolution and version compatibility |
| CP-004 | Type compatibility and available data bindings |
| CP-005 | Entry, reachable terminal states and guard semantics |
| CP-006 | Constraint inheritance and effect/permission compatibility |
| CP-007 | Finite budgets and supported termination policy |
| CP-008 | Explicit assumptions, acceptance obligations and residuals |
| CP-009 | Evidence provenance and revision lineage integrity |

A checker MUST reject unknown mandatory semantics rather than interpret them optimistically. A conformance pass means structural admissibility, not semantic correctness. Authorization and independent validation remain separate gates.

## 10. Execution and IFL feedback

```mermaid
flowchart TD
    A[Task and residual] --> B[Proposal unit]
    B --> C{Conformance pass?}
    C -->|No| D[Structured diagnostics]
    D --> B
    C -->|Yes| E{Authorized sandbox?}
    E -->|No| F[Blocked]
    E -->|Yes| G[Execute and record]
    G --> H{Acceptance satisfied?}
    H -->|No| I[Localize residual]
    I --> J[Bounded delta or relay]
    J --> B
    H -->|Yes| K[Evidence and bounded admission review]
```

A run record MUST distinguish proposed nodes from actually invoked nodes. It MUST record skipped branches, failures, resource consumption and observable outputs. Execution MUST stop when authorization, safety or budget conditions fail. The controller MUST NOT infer permissions from generated text.

IFL feedback SHOULD identify the smallest supported failure scope, relevant counterexample, affected constraints and candidate repair options. When localization is uncertain, alternative hypotheses SHOULD be preserved. A repair MAY change a node, edge, guard, assumption, representation or mechanism; changes to hard requirements require requester authorization.

## 11. Revision and granularity relay

Each revision MUST reference its predecessor and declare its delta. Changes to operation versions, assumptions, guards or applicability boundaries invalidate affected evidence until reviewed. Evidence reuse MUST be justified by dependency and scope analysis.

A cross-granularity revision SHOULD record source and target representations, correspondence mappings, information loss and unresolved obligations. A mechanism change (for example, heuristic search to exact optimization) does not necessarily change granularity. See [SPEC-003](SPEC-003-Granularity-Relay-and-Residual-Preservation.md).

A validated graph MAY become a callable method node only under the packaging and expansion requirements of [SPEC-004](SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md). Packaging MUST NOT imply broader applicability than the supporting evidence.

## 12. Bottom-up conformance lab

Use the binary search request above and a local registry containing a deterministic binary search operation. An independent oracle computes whether the returned index matches the target and whether absence is correctly reported.

| Input | Target | Expected result |
|---|---:|---|
| [] | 3 | -1 |
| [3] | 3 | 0 |
| [1,3,5] | 5 | 2 |
| [1,3,5] | 4 | -1 |
| [1,3,3,5] | 3 | 1 or 2 |

Test a deliberately faulty operation that uses a strict loop condition and misses the last remaining element. The singleton case exposes the defect. IFL should localize the candidate failure to the operation implementation or its loop guard, not merely regenerate the entire method. Register a corrected immutable version, revise the graph, and rerun the tests. The sorted-input assumption remains explicit; unsorted inputs are outside the declared contract unless a separate validation or sorting step is authorized.

These are expected outcomes and proposed tests, not reported execution results.

## 13. Minimum acceptance suite

| Test | Expected behavior |
|---|---|
| Valid single-node candidate | Pass structural conformance; remain unvalidated |
| Missing registry version | Reject CP-003 |
| Wrong input type | Reject CP-004 |
| Unbounded graph cycle | Reject CP-007 |
| Mutation forbidden by request | Reject CP-006 |
| Fabricated observed evidence without run record | Reject CP-009 |
| Blocking residual | Prevent production admission |
| Exhausted runtime budget | Stop and record blocked outcome |
| Revised dependency with stale evidence | Require affected evidence review |
| Duplicate candidate identity | Reject CP-002 |

The MVP SHOULD implement a deterministic checker, a local operation registry, a sandbox executor and a separate oracle. Machine-readable schemas and automated tests are subsequent implementation artifacts; the YAML examples in this document are not a complete formal schema.

## 14. Evaluation and relay invitation

Compare free-form LLM proposals, contract-constrained proposals and contract-constrained proposals with IFL feedback using matched task sets and resource budgets. Record conformance rate, validated success rate, localization accuracy, repair cost, residual retention, and total execution cost. Report failed and blocked cases rather than excluding them from denominators. Use held-out tasks to distinguish reuse from generalization.

The research hypothesis is that explicit calling contracts can improve the inspectability, repairability and cumulative reuse of method proposals. Whether they improve end-to-end performance remains empirical. Specialized models may later learn from validated graphs and counterexamples, but the contract does not depend on that training.

### Related RP-004 documents

- [Core paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md)
- [EXT-001 — CoT and Calling Path Learning](../extensions/EXT-001-CoT-as-Implicit-Method-and-Calling-Path-Learning.md)
- [EXT-002 — Specialized Calling Path LLMs](../extensions/EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md)
- [SPEC-002 — Method Proposal Unit Family](SPEC-002-Method-Proposal-Unit-Family-Interface.md)
- [EX-002 — LLM-First and IFL-Following Lab](../examples/EX-002-LLM-First-and-IFL-Following-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Some companion documents are planned at the time of drafting.

**Design principle:** Generate freely within explicit constraints; execute only under authorization; learn only with traceable evidence; preserve what remains unresolved.
