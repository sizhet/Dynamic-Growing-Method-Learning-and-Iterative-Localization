# SPEC-002 — Method Proposal Unit Family Interface

## A Source-Neutral Contract for Heterogeneous Method Generation

| Metadata | Value |
|---|---|
| Parent | DGML-IFL / RP-004 |
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Date | 2026-11-27 |
| License | Apache-2.0 |
| Status | Candidate specification; implementation and conformance testing pending |

## 1. Purpose and scope

This specification defines a common interface for a family of method proposal units (MPUs). An MPU proposes a candidate method, Calling Graph, or constrained revision to an existing method. It need not execute the proposed method and has no inherent authority to promote its output into the validated method library.

The family extends the Method Proposal Brain Unit of the bottom-up DGML-IFL architecture. It accommodates implicit CoT-based method generation, imitation-leap, mathematical synthesis, method composition, residual-driven repair, and future mechanisms whose internal representations may differ substantially.

The contract standardizes the boundary, not the intelligence inside it. A single LLM may initially implement several logically distinct units. A deterministic algorithm may implement another. Dedicated models are optional later engineering choices.

The terms MUST, SHOULD, and MAY denote proposed mandatory, recommended, and optional requirements respectively. This document is not a claim of implemented interoperability.

## 2. Architectural principles

1. **Functional independence before model independence.** Unit identity is determined by its declared proposal behavior and contract, not by the number of model instances.
2. **LLM-first, not LLM-only.** An LLM may provide the initial candidate or dispatch recommendation. Other units may originate, challenge, or replace that candidate.
3. **Source-neutral admission.** Biological inspiration, mathematical derivation, engineering design, and learned behavior are all admissible origins.
4. **Conformance before runtime.** Proposed graphs MUST pass structural and authorization checks before execution.
5. **Evidence before promotion.** Proposal quality and validated method quality are separate properties.
6. **Explicit leftover.** Unresolved residuals MUST remain addressable across revisions and relay operations.
7. **Bounded competition and cooperation.** Family orchestration MUST respect a shared resource budget.

## 3. Position in the DGML-IFL loop

```mermaid
flowchart TD
    A[TaskGraph / Residual / Method Library] --> B[Proposal Family Dispatcher]
    B --> C[Calling Path Unit]
    B --> D[Imitation-Leap Unit]
    B --> E[Composition / Repair Unit]
    B --> F[Mathematical / Other Unit]
    C --> G[Candidate Portfolio]
    D --> G
    E --> G
    F --> G
    G --> H[Conformance and Authorization]
    H --> I[Execution and Validation]
    I --> J{Acceptance criteria met?}
    J -->|Yes| K[Validated Method Library]
    J -->|No| L[IFL and Residual Localization]
    L --> B
    K --> A
```

The family receives task and residual information from upstream units and returns proposals to downstream governance. It is not a replacement for the question-generation servo, implementation unit, validator, or IFL unit.

See also the planned Fig-002 in `../figures/`.

## 4. Initial unit family

| Unit kind | Proposal operation | Characteristic input | Typical limitation |
|---|---|---|---|
| calling_path | Generate a constrained Calling Graph | Task and available units | Plausible but invalid paths |
| imitation_leap | Adapt a source method to a target task | Source method and mapping | Invalid analogy or transfer |
| composition | Combine existing methods and interfaces | Method library and task | Incompatible assumptions |
| residual_repair | Generate a localized delta | Counterexample and localization | Overfitting to a single failure |
| granularity_relay | Change abstraction or decomposition | Current method and residual | Evidence loss across levels |
| mechanism_relay | Change computational mechanism | Native representation and constraints | Conversion cost or semantic loss |
| formal_synthesis | Derive a method under formal rules | Formal task and theory | Restricted problem domain |
| hybrid | Coordinate multiple proposal mechanisms | Explicit subunit contracts | Hidden dependencies and cost |

This registry is extensible. Unit kinds are descriptive rather than mutually exclusive. Each unit MUST declare the operations it actually supports.

## 5. Unit registration and discovery

A registered unit MUST expose a stable identifier, version, capability description, supported operations, input/output schema versions, and resource envelope. A registry entry MUST NOT be treated as evidence that the unit is effective.

Illustrative YAML:

```yaml
unit_id: mpu.imitation_leap
unit_version: 0.1.0
interface_version: 0.1.0
origin: llm_native
operations: [adapt, transfer]
input_schema: mpu.request.v0.1
output_schema: mpu.response.v0.1
capabilities:
  task_domains: [discrete_optimization]
  requires_source_method: true
  supports_residual_targeting: true
  supports_abstention: true
resource_envelope:
  max_model_calls: 2
  max_wall_ms: 30000
side_effects: none
validation_status: untested
```

Discovery SHOULD be capability-driven and on demand. The dispatcher SHOULD consider task domain, residual location, expected benefit, cost, and historical performance rather than relying solely on a fixed order of units.

Registration MUST distinguish claimed capabilities from empirically demonstrated capabilities. Versions MUST be resolvable at proposal and replay time.

## 6. Proposal request contract

Every request MUST carry a task reference, explicit hard constraints, acceptance criteria, resource budget, and allowed unit/tool scope. Source methods and residuals MAY be absent for root proposals. A repair request MUST identify its base method version and target residual or explicitly declare that localization is unresolved.

```yaml
request_id: req-002-001
interface_version: 0.1.0
operation: repair
task_ref: task.schedule.v1
base_method_ref: method.greedy.v1
residual_refs: [res.makespan.001]
constraints:
  hard: [assign_each_job_once, two_machines]
  soft: [prefer_low_execution_cost]
acceptance:
  metric: makespan
  direction: minimize
  required_max: 12
allowed_units: [sort.v1, assign.v1, swap.v1, enumerate.v1]
budget:
  max_model_calls: 4
  max_candidates: 3
  max_wall_ms: 60000
context_refs: [evidence.schedule.counterexample.001]
```

The request is immutable for a proposal attempt. A change in hard constraints or acceptance criteria MUST create a new request or an explicitly versioned amendment. Units MUST NOT silently relax requirements to make a proposal appear successful.

## 7. Proposal response contract

A response MUST identify the producing unit and request, report its status, and account for resource use. A proposed candidate MUST reference or embed a Calling Graph conforming to SPEC-001. Alternative internal representations MAY be retained as provenance but cannot substitute for the interoperable boundary.

```yaml
request_id: req-002-001
unit_ref: mpu.residual_repair@0.1.0
status: proposed
candidates:
  - candidate_id: cand-001
    graph_ref: graph.schedule.swap.v1
    parent_method_ref: method.greedy.v1
    operation: constrained_delta
    rationale_summary: Test a bounded swap neighborhood.
    assumptions: [independent_jobs, identical_machines]
    evidence_refs: [evidence.schedule.counterexample.001]
    predicted_outcome:
      metric: makespan
      value: 12
      epistemic_status: unverified_prediction
    residuals:
      - id: res.generalization.001
        status: open
        description: Performance outside the observed instance is unknown.
    validation_status: unvalidated
resource_usage:
  model_calls: 1
  wall_ms: null
  accounting_status: partial
```

Allowed response statuses are `proposed`, `abstained`, `unsupported`, `budget_exhausted`, and `failed`. Only `proposed` requires a nonempty candidate list. Missing measurements MUST be represented as unknown, not zero. A response may include multiple candidates up to its allocated budget.

A rationale summary is an inspectable proposal artifact, not a claim to reveal a model's private neural computation. The contract does not require hidden chain-of-thought disclosure.

## 8. Dispatch, portfolio management, and resource governance

The dispatcher MAY use sequential, parallel, or adaptive scheduling. In an MVP, a fixed small portfolio is sufficient: one calling-path unit, one imitation-leap or composition unit, and one repair unit.

The dispatcher MUST allocate resources before invocation and reconcile actual usage afterward. Parallel reservations MUST NOT collectively exceed the global budget. Timeouts, cancellation, partial responses, and unavailable units MUST be handled without silently substituting a success state.

```text
remaining = request.budget
while remaining permits another attempt:
    unit = select_capable_unit(task, residuals, history, remaining)
    if no eligible unit: break
    allocation = reserve_budget(unit, remaining)
    response = invoke(unit, request, allocation)
    reconcile_usage(response, allocation)
    retain_conforming_candidates(response)
    if stopping_policy_met(): break
return portfolio, unresolved_residuals, accounting
```

Stopping policies MAY include a validated acceptance threshold, exhaustion of eligible units, or insufficient expected marginal benefit. A predicted threshold alone MUST NOT be reported as validated success.

Candidate deduplication SHOULD use canonical graph structure and explicit equivalence scope. Similar text is not sufficient to establish semantic equivalence. A candidate discarded as a duplicate SHOULD retain its provenance and the reason for the decision.

## 9. Cooperation, competition, and relay

A unit MAY consume another unit's candidate as a source method, but MUST preserve lineage. Four useful patterns are independent competition, sequential refinement, complementary composition, and cross-mechanism challenge.

For example, a calling-path unit proposes a greedy algorithm; an exact solver exposes a counterexample; a repair unit proposes a local search delta; and a validator checks the revised method. The solver's counterexample is evidence, while the repair is still a proposal.

The family MUST avoid circular evidence: agreement among units that share a model, prompt, or source method is not independent validation. Such dependence SHOULD be recorded when known.

Granularity changes MUST follow SPEC-003. Packaging a validated path as a reusable node MUST follow SPEC-004. Neither operation automatically establishes broader applicability.

## 10. Validation feedback and learning interface

The downstream validator SHOULD return a feedback record containing the candidate identifier, execution trace reference, test scope, observed outcomes, acceptance decision, residual locations, and validator version.

```yaml
candidate_id: cand-001
validator_ref: validator.schedule@0.1.0
execution_ref: trace-001
scope: single_instance
observed:
  makespan: 12
acceptance: passed
residual_refs: [res.generalization.001]
promotion: instance_validated_only
```

Feedback MAY update a dispatch policy, a unit's configuration, an external method library, or a later training dataset. These are different learning mechanisms and MUST be distinguished. A successful invocation alone does not establish persistent learning.

Promotion requires the method-library authority to evaluate evidence against a declared applicability boundary. Unit self-reported confidence MUST NOT substitute for validation. Failed attempts SHOULD be retained where useful for localization and future avoidance.

## 11. Bottom-up example: two-machine scheduling

Consider independent jobs of lengths 8, 7, 6, 5, and 4 on two identical machines. The total workload is 30, so any makespan is at least 15.

A calling-path unit proposes longest-processing-time-first assignment. With deterministic tie-breaking, the resulting loads are 17 and 13: machine A receives 8, 5, 4; machine B receives 7, 6. An exact partition unit identifies a better assignment: 8 + 7 = 15 and 6 + 5 + 4 = 15. The lower bound certifies optimality for this instance.

A repair unit can propose exchanging job 8 on A with job 6 on B, yielding loads 15 and 15. This localized delta is cheaper to describe than regenerating the whole assignment. It does not establish that single-swap search always reaches an optimum.

The family therefore retains three distinct contributions: an initial method, a formal counterexample and bound, and a repair proposal. The validator records the instance-level result and preserves the generalization residual.

This example is hand-checkable, not an executed benchmark. Its acceptance threshold is 15, distinct from the illustrative interface fixture in Sections 6–7.

## 12. MVP conformance tests

| ID | Test | Required result |
|---|---|---|
| T01 | Register two logical units backed by one model | Distinct unit identities and capabilities |
| T02 | Invoke unsupported operation | Explicit unsupported status |
| T03 | Return unresolved graph node reference | Reject before execution |
| T04 | Relax a hard constraint in a proposal | Reject or require authorized amendment |
| T05 | Exhaust a shared parallel budget | No further unauthorized invocation |
| T06 | Return predicted success without evidence | Candidate remains unvalidated |
| T07 | Adapt an existing method | Parent and transformation lineage retained |
| T08 | Repair a localized failure | Residual remains traceable through revision |
| T09 | Unit abstains or times out | Dispatcher preserves failure status and accounting |
| T10 | Add a deterministic mathematical unit | Same boundary contract, no LLM requirement |
| T11 | Validate one instance | No automatic domain-wide promotion |
| T12 | Compare correlated proposals | No false claim of independent evidence |

A minimal implementation SHOULD use a registry, dispatcher, structured request/response parser, SPEC-001 checker, deterministic validator, and append-only attempt log. Dedicated model training, learned dispatch, distributed orchestration, and autonomous registry growth are deferred.

## 13. Evaluation and open residuals

Compare a single generic LLM, a role-separated family using the same LLM, and a heterogeneous family under matched resource budgets. Record validated success, total cost, time to first validated solution, residual localization accuracy, and held-out reuse. Report failure cases and budget exhaustion rather than only successful outputs.

Open questions include whether specialization yields gains beyond prompt separation, whether portfolio diversity compensates for orchestration overhead, how to calibrate unit-selection policies under distribution shift, and how to preserve useful native representations without imposing an excessively broad common schema.

These are research questions, not demonstrated advantages. The interface fixtures are illustrative YAML; machine-readable schemas and automated conformance tests remain future implementation work.

## 14. Companion documents and relay invitation

- [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md)
- [SPEC-001 — Calling Path Generation Contract](SPEC-001-Calling-Path-Generation-Contract.md)
- [SPEC-003 — Granularity Relay and Residual Preservation](SPEC-003-Granularity-Relay-and-Residual-Preservation.md) (planned)
- [SPEC-004 — Path–Node Packaging and Reversible Expansion](SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md) (planned)
- [EXT-002 — Specialized Calling Path LLMs and LLM-First Architecture](../extensions/EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md)
- [EXT-005 — Beyond Brain-Inspired Open Method Evolution](../extensions/EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md)
- [EX-001 — CoT and Imitation-Leap Collaboration Lab](../examples/EX-001-CoT-and-Imitation-Leap-Collaboration-Lab.md) (planned)
- [EX-002 — LLM-First and IFL-Following Lab](../examples/EX-002-LLM-First-and-IFL-Following-Lab.md) (planned)

Relay contributors are invited to implement a new proposal unit without changing the dispatcher interface, publish its conformance results, and report the conditions under which it improves or degrades the family portfolio.

> Standardize the interface of method intelligence, not the mechanism by which intelligence must arise.
