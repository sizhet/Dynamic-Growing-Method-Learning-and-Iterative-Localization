# EXT-004 — Method Learning and AI Coding Governance Mirror

**RP-002: Generative Method Control Engineering**  
**Subtitle:** A Bidirectional Relay Between Generative Method Learning and Governed AI Software Engineering  
**Status:** Research extension / specification-oriented proposal; empirical claims unvalidated  
**Version:** v0.1.0 — 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

> **Scope note.** This extension proposes a shared control kernel and two distinct operating envelopes. It does not claim that an autonomous coding system is production-safe, or that successful code generation proves general method learning.

---

## Abstract

AI coding is a promising experimental environment for generative method learning because it supplies executable artifacts, observable traces, tests, regressions, and explicit constraints. The same environment also exposes the need for AI coding governance: requirements interpretation, authority control, tool-call traceability, dependency management, verification, rollback, and evidence retention. These two research directions can reinforce one another without being collapsed into the same activity.

This extension develops the **Method Learning–AI Coding Governance Mirror** as a bidirectional relay. On the learning side, the system attempts to discover, adapt, compose, test, and retain reusable methods. On the governance side, it applies candidate or validated methods to concrete software changes under explicit permissions, acceptance criteria, and recovery obligations. Both sides share a structural kernel: task and residual localization, Method Servo, grammar-constrained generation, calling-graph construction, plan compilation, pre-confidence and budget control, execution evidence, and counterexample-driven revision.

The mirror is deliberately asymmetric. A sandbox experiment may tolerate uncertain hypotheses and reversible failures; a production deployment must enforce hard authorization, safety, and operational gates. Method proposals do not automatically become approved implementations, and successful implementations do not automatically become validated transferable methods.

The paper specifies a dual-lane architecture, artifact and evidence contracts, governance state transitions, a worked coding scenario, failure modes, falsifiable hypotheses, and a staged laboratory program.

**Keywords:** method learning; AI coding governance; structural intelligence; Method Servo; generative solution BU; calling graph; PRD; ERD; code validation; provenance; rollback; residual localization; method transfer; collective learning.

---

![Fig-004-Local-Autonomy-and-Coding-Mirror.png](../figures/Fig-004-Local-Autonomy-and-Coding-Mirror.png)

*Figure 4. Bounded local autonomy and the governance control sequence. Conformance, authorization, task validation, and method-learning promotion are distinct gates.*

---

## 1. Position in the RP-002 Relay

RP-001 proposed a bottom-up method-learning loop organized around six cooperating Brain Units (BUs). RP-002 focuses on generative method control, especially the interaction between a **Method Servo BU** and a **Generative Solution BU**, while retaining the broader six-BU learning, validation, and archival responsibilities.

The companion extensions define complementary pieces:

- **EXT-001:** Grammar-constrained generation (`Method + Delta`, composition, evolution, bounded combinations).
- **EXT-002:** Method Servo and on-demand localization from known to uncertain attributes.
- **EXT-003:** Asynchronous exploratory threads, bounded local autonomy, and evidence-gated relay.
- **EXT-004 (this text):** Reuse of these mechanisms within a governed AI coding laboratory, and the feedback of coding evidence into method learning.

The question here is not whether an LLM can generate code. It is whether **a common, explicit method-control structure** can make both method learning and coding governance more measurable, reusable, and dependable.

### 1.1 Two distinct objectives

**Learning objective:** improve a method repertoire over time, including its applicability boundaries, composition operators, and failure knowledge.

**Governance objective:** deliver a requested software change that meets a specific contract while respecting authority, reliability, security, cost, and auditability requirements.

The objectives overlap but are not equivalent. Governance may choose a well-tested, less novel method; learning may choose an inexpensive sandbox probe of a speculative alternative.

### 1.2 What “mirror” means

A *mirror* is a mapping between structurally analogous operations and artifacts—not an assertion of identical risks, goals, or evaluation metrics.

| Method-learning operation | AI coding governance mirror | Shared structural concern |
|---|---|---|
| Problem framing | User intent / requirements clarification | Scope and objective |
| Residual localization | Bug / requirement gap localization | Find actionable mismatch |
| Method Servo | Design pattern / API / workflow selection | Applicable known method |
| Grammar-constrained method generation | Controlled architecture or implementation alternatives | Candidate transformation |
| Transfer index | Cross-repository pattern / dependency lookup | Retrieval and applicability |
| Generative Calling Graph | Tool and action dependency graph | Executable ordering |
| Method specification | PRD / ERD / interfaces / test plan | Explicit contract |
| Pre-confidence and probing | Sandbox experiments / test selection | Cost and uncertainty |
| Validation | Tests, review, security and integration checks | Evidence |
| Method registry | Approved implementation patterns and runbooks | Retention and provenance |
| Counterexample / residual relay | Regression / incident / failed-test feedback | Revision |
| Method evolution | Governed pattern or workflow version update | Longitudinal improvement |

The mirror becomes useful only if the mappings produce **testable engineering behavior**, not merely similar vocabulary.

---

## 2. Shared Structural Control Kernel

We propose a minimal kernel:

\[
K=(O,S,R,M,G,P,A,E,V,\Delta)
\]

where:

- \(O\): objective, constraints, and acceptance criteria;
- \(S\): current state and structural context;
- \(R\): localized residuals and unresolved unknowns;
- \(M\): candidate or selected methods;
- \(G\): grammar operators and generative search policy;
- \(P\): compiled plan and calling graph;
- \(A\): action authority, budgets, and safety envelope;
- \(E\): observations, traces, and evidence provenance;
- \(V\): validation judgments and their limitations;
- \(\Delta\): proposed, tested, or retained changes.

A controller iterates:

\[
(O,S,R) \rightarrow \operatorname{Servo/Generate}
\rightarrow P \rightarrow \operatorname{AuthorizedExecute}
\rightarrow (E,V,R') \rightarrow \operatorname{Revise/Retain}.
\]

This is a conceptual architecture, not a proof of convergence.

### 2.1 Invariants

1. Every action has an identified task, owner, and authority envelope.
2. A proposed method is distinguishable from an approved or validated method.
3. The calling graph records prerequisites, effects, and observable outputs.
4. An unresolved residual remains visible after failure or budget exhaustion.
5. Evidence is linked to the exact artifact, environment, and method version tested.
6. Irreversible or privileged actions require explicit gates outside heuristic confidence scoring.
7. Method promotion requires evidence beyond the candidate generator's self-assessment.
8. Local autonomy cannot silently expand its own permissions.
9. A failed or rolled-back change must not be misreported as a successful capability transfer.
10. Retained method deltas must support rollback, supersession, or deprecation.

### 2.2 The shared kernel is not a universal executor

The kernel specifies contracts and control relationships. The coding laboratory still requires a concrete runtime: repository access, sandbox, tests, version control, permission broker, observability, and a human approval interface where appropriate.

Likewise, a method-learning laboratory requires a method registry, task fixtures, transfer evaluations, and evidence consolidation. These may reuse code, but they need not share all state or permissions.

---

## 3. Dual-Lane Architecture

```text
                         User / Research Goal
                                  |
                    Intent + Scope + Constraints
                                  |
                     Shared Structural Kernel
              +-------------------+-------------------+
              |                                       |
       METHOD-LEARNING LANE                    CODING-GOVERNANCE LANE
              |                                       |
       Method Servo +                             Method Servo +
       Generative Solution BU                     Plan Compiler
              |                                       |
       Grammar / Transfer /                         PRD / ERD /
       Exploration Candidates                       Calling Graph
              |                                       |
       Sandbox Hypothesis Tests               Authorized Code Changes
              |                                       |
       Transfer Validation                   Tests / Review / Rollback
              |                                       |
       Versioned Method Delta                 Governed Change Evidence
              |                                       |
              +------------ Evidence Relay -----------+
                                  |
                    Registry / Residual / Provenance
```

**Critical separation:** A result discovered in the learning lane cannot enter a protected coding environment without passing the coding lane's authority and validation gates.

### 3.1 Learning-to-governance direction

The learning lane supplies:

- reusable method specifications with preconditions;
- tested transformations and compatible composition rules;
- structural transfer indexes;
- known failure boundaries and counterexamples;
- candidate calling-graph templates;
- recommended probes and validation obligations.

The coding lane must still check local applicability, policy, compatibility, and deployment readiness.

### 3.2 Governance-to-learning direction

The coding lane supplies:

- task and requirement structures;
- selected method and actual plan traces;
- successful and failed executions;
- regression and integration-test outcomes;
- tool, latency, and review costs;
- unexpected residuals;
- evidence of where a method did or did not transfer.

These records may generate method-learning hypotheses. They do **not** automatically prove method generality.

### 3.3 Why the relay is bidirectional

Without the learning-to-governance direction, governance risks remaining a collection of fixed workflows. Without the governance-to-learning direction, method learning risks optimizing plausible proposals without reliable execution feedback.

The hypothesis is that a common representation lowers the cost of transferring *validated* knowledge between the two, while distinct control envelopes preserve task-appropriate risk boundaries.

---

## 4. Method Servo in the Coding Laboratory

### 4.1 Servo decision outcomes

For a coding task \(T\), Method Servo may return:

| Outcome | Meaning | Example |
|---|---|---|
| `REUSE` | Known method fits the task and constraints | Existing transactional migration pattern |
| `ADAPT` | Small delta preserves principal contract | Add an optional validation rule |
| `COMBINE` | Two methods can be integrated with interface checks | Cache invalidation + optimistic locking |
| `GENERATE` | Existing methods insufficient; create candidate | New bounded reconciliation strategy |
| `PROBE` | Applicability uncertain; gather low-cost evidence | Reproduce issue in a fixture |
| `ABSTAIN` | No adequately supported choice | Unknown dependency or ambiguous acceptance criterion |
| `ESCALATE` | Crosses authority, risk, or resource boundary | Production schema change requiring approval |

A forced method match is not a success. The ability to abstain protects both reliability and method-learning quality.

### 4.2 Method applicability is structural

Semantic similarity between descriptions is useful but insufficient. A candidate method should be evaluated against:

- input/output schema and types;
- state-transition semantics;
- concurrency and transaction boundaries;
- dependency constraints;
- failure and rollback behavior;
- performance envelopes;
- security and authorization assumptions;
- observable acceptance criteria.

### 4.3 On-demand attribute localization

If a method's applicability depends on an unknown property—such as whether an endpoint is idempotent—the local BU may search relevant code paths, inspect configuration, or run a sandbox probe within its authority.

Known attributes guide the index; uncertain attributes remain explicit. The BU should not fabricate the missing property or automatically escalate each uncertainty to the root.

---

## 5. Grammar-Constrained Coding Method Generation

The four default RP-002 grammar operators are applied to **methods**, not indiscriminately to source files.

### G1 — `Method + Delta`

Extend an existing method while preserving its main contract.

**Example:** A known API input-validation method gains a localized normalization step, while preserving error semantics and backwards compatibility.

Required checks: contract preservation, affected call sites, tests, and negative cases.

### G2 — `Method1 + Method2 + Delta`

Compose two methods with an explicit reconciliation delta.

**Example:** Combine a retry strategy with idempotency-key handling. The delta must reconcile retry semantics, deduplication state, and timeout behavior.

Required checks: interface compatibility, state ownership, ordering, and composition-specific failure modes.

### G3 — `Method -> MethodPlus + Delta`

Evolve the method's internal structure or applicability boundary.

**Example:** Replace a synchronous request workflow with an event-driven, recoverable workflow. This is not a mere additive patch; it changes control flow, observability, and failure semantics.

Required checks: migration, compatibility, operational assumptions, and broader regression tests.

### G4 — Bounded composition

Compose a small number of G1–G3 transformations.

**Example:** Add validation (G1), combine with an audit trail (G2), then evolve the workflow into a state machine (G3), subject to a strict depth and cost budget.

**Warning:** Restricting operators does not itself eliminate combinatorial explosion. Candidate pruning, structural transfer indexing, localized residuals, and bounded branching remain necessary.

### 5.1 Grammar escape

An open-grammar proposal is permitted when the current operators repeatedly fail to express a promising alternative or reveal a representation mismatch. It is submitted as a provisional hypothesis and must pass separate conformance and validation checks before any grammar change is retained.

---

## 6. PRD, ERD, Prompt, and Calling-Graph Compilation

The coding mirror can be understood as a controlled transformation from intent to executable, inspectable artifacts.

### 6.1 PRD as an intent and acceptance contract

A lightweight Product Requirements Document should specify:

- problem and stakeholders;
- scope and exclusions;
- functional acceptance criteria;
- nonfunctional requirements;
- policy and risk constraints;
- unresolved assumptions and questions.

The PRD should not silently convert speculative user intent into verified requirements.

### 6.2 ERD and structural representations

An Entity Relationship Diagram or equivalent schema model is appropriate when data relationships are material. Other tasks may require a dependency graph, API contract, state machine, component graph, or temporal workflow instead.

**ERD is not a mandatory stage for every coding task.** The system should select representations on demand according to the residual and task structure.

### 6.3 Prompt as a compiled execution instruction

A prompt can carry an executable task slice, but it is not the source of truth. It should be derived from the versioned task contract, with constraints, tools, evidence obligations, and stop conditions made explicit.

### 6.4 Generative Calling Graph

The Calling Graph represents nodes and dependencies:

\[
CG=(N,E_c,\mathcal{C})
\]

where \(N\) are actions, \(E_c\) are dependency or control edges, and \(\mathcal{C}\) are contracts attached to nodes.

A node can be:

```yaml
node_id: implement-api-validation
intent: "Validate input before persistence"
method_ref: "validation-method@0.3"
inputs: ["api_schema", "requirements"]
preconditions: ["test_fixture_available"]
tools: ["editor", "sandbox_test"]
authority: "sandbox-write"
budget:
  max_attempts: 3
  max_runtime_seconds: 120
expected_outputs: ["patch", "test_results"]
validation: ["unit_tests", "negative_case_tests"]
on_failure: "revert_and_record_residual"
evidence_refs: []
```

The graph may be revised when new residuals emerge. However, dynamically inserting nodes must respect permission boundaries, loop limits, and resource accounting.

### 6.5 Granularity control

A task can be decomposed into smaller nodes when a failure is localized, or aggregated when individual nodes generate unnecessary overhead. Granularity changes should be evaluated by their effect on evidence quality, completion rate, and cost—not treated as intrinsically beneficial.

---

## 7. Pre-Confidence, Probing, and Execution Gates

### 7.1 Distinguish confidence from authority

A heuristic value model may help rank permitted probes:

\[
U(a)=p_aV_a-(1-p_a)L_a-C_a+\lambda I_a.
\]

Here \(p_a\) is an uncertain success estimate, \(V_a\) expected benefit, \(L_a\) failure loss, \(C_a\) cost, and \(I_a\) information value. The equation is illustrative, not a calibrated risk model.

**No utility score can override a hard authorization gate.**

### 7.2 Risk tiers

| Tier | Typical action | Default governance |
|---|---|---|
| T0 | Read-only inspection | Log scope and provenance |
| T1 | Ephemeral sandbox probe | Budget, isolation, cleanup |
| T2 | Reversible repository patch | Tests, diff review, revert path |
| T3 | Shared-branch or integration change | Integration gates and reviewer approval as required |
| T4 | Production or irreversible operation | Explicit authorization, change management, recovery plan |

Risk tier must be determined by environment and effect, not by the LLM's stated confidence.

### 7.3 Low-cost probes

Examples include:

- a focused unit test;
- a minimal reproduction;
- static type checking;
- dependency inspection;
- a mocked API response;
- a read-only schema query;
- a benchmark on representative fixture data.

A probe is useful when its expected information value justifies its cost and its safety envelope is satisfied.

### 7.4 Confidence evidence hygiene

Model-generated judgments, repeated prompts, duplicated traces, and copied test results are not independent evidence. Evidence lineage should be retained so confidence is not inflated by double-counting.

---

## 8. Governance State Machine

A coding change follows a state machine distinct from the method registry lifecycle:

```text
REQUESTED
    |
SCOPED
    |
PLANNED
    |
AUTHORIZED
    |
SANDBOX_IMPLEMENTED
    |
TESTED
    |
REVIEWED
    |
INTEGRATED
    |
DEPLOYED (if applicable)
```

Failure, cancellation, and rollback branches can leave any eligible state:

```text
FAILED -> RESIDUAL_RECORDED -> REPLAN | ABSTAIN | ESCALATE
CANCELLED -> CLEANUP -> CLOSED
ROLLED_BACK -> EVIDENCE_ARCHIVED -> CLOSED | REPLAN
```

No state transition should be inferred merely from the existence of a generated file or a successful tool invocation.

### 8.1 Change evidence record

```yaml
change_id: "CHG-0001"
task_id: "TASK-0001"
repository_revision_before: "commit-hash"
repository_revision_after: null
method_refs: []
plan_ref: "PLAN-0001"
authority_record: "AUTH-0001"
environment: "sandbox"
tests:
  executed: []
  passed: []
  failed: []
  skipped: []
security_checks: []
review:
  status: "pending"
rollback:
  available: true
  exercised: false
residuals: []
provenance: {}
status: "sandbox_implemented"
```

### 8.2 Method promotion is a separate decision

A change may pass its acceptance tests and still be too specialized to register as a general method. Promotion should require:

1. a documented reusable method delta;
2. explicit preconditions and invariants;
3. a suitable comparison against an existing method;
4. negative-case and regression evidence;
5. evidence from another task instance or a declared limitation on transfer;
6. provenance and a versioned retention decision.

---

## 9. Worked Example — A Retry-Induced Duplicate-Write Defect

This example is **illustrative**, not an executed experiment.

### 9.1 Task

An API occasionally creates duplicate records when a client retries after a timeout.

**Desired outcome:** prevent duplicate writes without suppressing legitimate distinct requests.

**Constraints:** preserve existing API response contracts, maintain auditability, and avoid unapproved production database changes.

### 9.2 Residual localization

Initial residual:

```yaml
residual_id: "R-DUP-001"
observed: "Same logical request sometimes creates two records"
desired: "At most one committed effect per idempotency key"
known_attributes:
  endpoint: "POST /orders"
  retry_behavior: "client may retry after timeout"
unknown_attributes:
  idempotency_key_storage: "unknown"
  transaction_boundary: "unknown"
  uniqueness_constraint: "unknown"
```

The local BU first performs read-only code and schema inspection. It must not assume the uniqueness constraint exists.

### 9.3 Servo selection

Candidate methods:

- M1: client retry with exponential backoff;
- M2: server-side idempotency-key deduplication;
- M3: transactional uniqueness constraint.

M1 alone does not guarantee at-most-once effects. M2 and M3 have different failure and deployment assumptions.

### 9.4 Grammar choice

Use **G2: `M2 + M3 + Delta`**, where Delta specifies a consistent key scope, transactional ordering, and response replay behavior. If database schema changes are not authorized, the system can design and test the method in a sandbox but must not deploy the schema change.

### 9.5 Compiled calling graph

```text
Inspect endpoint and transaction boundaries
          |
Inspect existing uniqueness constraints
          |
Build minimal duplicate-write fixture
          |
Generate candidate deduplication plan
          |
Implement in sandbox
          |
Run concurrency and retry tests
          |
Check regressions and response compatibility
          |
Review evidence / request approval if needed
          |
Archive method delta and residuals
```

### 9.6 Validation obligations

Tests should include:

- identical key, identical payload, concurrent retries;
- identical key, conflicting payload;
- timeout before commit;
- timeout after commit;
- missing or malformed key;
- legitimate distinct requests;
- error and response replay behavior;
- storage and expiration boundary conditions.

A passing test suite is evidence about the tested implementation and environment, not a proof of global exactly-once behavior.

### 9.7 Two-way relay

**Governance output:** a tested patch, review artifacts, and a deployment decision.

**Learning output:** a provisional method composition with applicability constraints, counterexamples, and transfer tests for a second endpoint or service.

The method is not promoted as generally validated until transfer evidence supports that claim.

---

## 10. Local Autonomy and Asynchronous Exploration in Coding

### 10.1 Local resolution

A local BU may:

- inspect code within permitted paths;
- create temporary structural indexes;
- run allowed sandbox probes;
- propose a bounded patch;
- revise a plan within the task budget;
- return an explicit unknown or residual.

It must escalate for unapproved privilege changes, shared-resource conflicts, security-sensitive actions, policy exceptions, or exhausted authority.

**A novel bug is not automatically a root-level decision.**

### 10.2 Optional exploratory sidecars

An asynchronous thread might search for:

- hidden race conditions;
- negative cases absent from the test suite;
- alternative method combinations;
- opportunities to transfer a successful pattern;
- contradictions between PRD, ERD, and implementation.

Its outputs are **candidate findings**. The thread cannot merge code, approve itself, or alter production resources.

### 10.3 Exploration scheduling

A sidecar should have a separate budget, a cancellation mechanism, and a return contract. Evaluate its marginal benefit against no-sidecar and mandatory-sidecar baselines. Always-on exploration is not assumed beneficial.

---

## 11. Evidence, Versioning, and Collective Learning

### 11.1 Two linked registries

**Method Registry:** method identity, operators, applicability, validation status, transfer evidence, counterexamples, versions.

**Governance Evidence Registry:** task, code revision, calling graph, tool traces, tests, reviews, authority, deployment outcome, rollback evidence.

Link them through stable references rather than copying claims into free-form prose.

### 11.2 Method delta record

```yaml
delta_id: "MD-0001"
source_method_refs: ["M2@0.2", "M3@0.1"]
operator: "G2"
proposed_method_ref: "M-RETRY-IDEMPOTENT@0.1-candidate"
problem_context: "retry-induced duplicate write"
contract_changes: []
preconditions: []
known_limitations: []
evidence_refs: ["CHG-0001"]
counterexample_refs: []
transfer_tests: []
status: "provisional"
```

### 11.3 Explicit leftover

Every completed task should be allowed to return:

- achieved acceptance criteria;
- untested assumptions;
- unresolved requirements;
- inconclusive tests;
- unsupported transfer claims;
- known risks;
- suggested next probes.

A clean output must not erase unresolved scientific or engineering questions.

### 11.4 Collective learning and provenance

Different agents or teams may contribute plans, probes, tests, counterexamples, and method updates. Provenance is required to reconcile conflicting claims and to avoid treating repeated derivatives of the same observation as independent confirmations.

---

## 12. Implementation Blueprint

### 12.1 Minimum components

1. **Task Contract Store** — objective, constraints, permissions, acceptance tests.
2. **Method Registry** — versions, applicability, structural transfer attributes.
3. **Method Servo** — retrieve, adapt, combine, abstain, or probe.
4. **Generative Solution BU** — grammar-constrained candidate creation.
5. **Plan Compiler** — PRD/ERD when needed, calling graph, execution and test contract.
6. **Permission Broker** — tool allowlist, environment boundaries, approval gates.
7. **Sandbox Executor** — bounded tools and rollback.
8. **Evidence Collector** — traces, tests, revisions, residuals.
9. **Validation and Retention Gate** — task success and method-learning decisions kept separate.
10. **Optional Exploration Scheduler** — sidecar threads with independent budgets.

### 12.2 Minimal control algorithm

```python
def governed_method_loop(task, registry, policy):
    contract = localize_requirements(task)
    residuals = identify_residuals(contract)
    method_candidates = servo_search(contract, residuals, registry)

    if method_candidates.need_probe:
        probe_evidence = run_permitted_probes(
            method_candidates.probes, policy.sandbox_budget
        )
        method_candidates = servo_update(method_candidates, probe_evidence)

    if not method_candidates.applicable:
        method_candidates += grammar_generate(
            contract, residuals, policy.search_budget
        )

    plan = compile_plan(contract, method_candidates)
    decision = authorize(plan, policy)

    if not decision.allowed:
        return explicit_leftover(plan, decision.reason)

    execution = sandbox_execute(plan, decision.authority)
    validation = validate_against_contract(execution, contract)
    archive_evidence(plan, execution, validation)

    if not validation.passed:
        rollback_if_needed(execution)
        return relay_residuals(validation)

    change_result = request_required_review_or_integration(
        execution, validation, policy
    )
    propose_method_delta_for_separate_validation(
        plan, validation, registry
    )
    return change_result
```

**Pseudocode only.** Actual authorization, rollback, and review must be implemented by trusted external mechanisms, not by trusting the generator's own output.

### 12.3 Spec-first acceptance checks

- Every task has acceptance criteria or an explicit unresolved-requirements status.
- Every candidate method has a status and provenance.
- Every generated plan names its permitted tools and stop conditions.
- Every execution produces linked evidence and a rollback assessment.
- Every failed test creates or updates a residual.
- No learning candidate can self-promote to validated status.
- No exploratory thread can bypass the governance state machine.
- Every retained method can be superseded, deprecated, or reverted.

---

## 13. Validation Roadmap

### Experiment A — Shared-kernel feasibility

Implement the kernel for a narrow class of code changes. Test whether one method object and one residual schema can support both learning and governance without excessive translation overhead.

**Measures:** schema conformance, artifact completeness, translation errors, implementation complexity.

### Experiment B — Servo versus direct generation

Compare:

- B0: LLM direct code generation;
- B1: LLM with a fixed coding checklist;
- B2: retrieval-augmented method selection;
- B3: Method Servo with abstention and applicability checks;
- B4: Servo plus G1 grammar generation.

**Measures:** correctness, test coverage, false method selection, abstention quality, cost per successful change.

### Experiment C — Grammar operators

Add G2, G3, and bounded G4 progressively. Test whether composition and evolution improve results at matched search budgets.

**Measures:** validated solution rate, regressions, search expansion, method novelty, transfer success.

### Experiment D — On-demand localization and local autonomy

Compare static indexes, root-first routing, and bounded local search.

**Measures:** unknown-resolution rate, escalation count, tool cost, unauthorized-action attempts, incorrect inferences.

### Experiment E — Governance mirror feedback

Feed coding traces into a method registry, then evaluate on held-out repositories and tasks.

**Measures:** longitudinal improvement, transfer gain, negative transfer, registry pollution, review burden.

### Experiment F — Sidecar exploration

Compare no exploration, mandatory exploration, and optional asynchronous exploration.

**Measures:** validated novel findings, false positives, latency, cost, mainline interference.

### Experimental controls

Use fixed and held-out task sets, repeated runs, matched tool and compute budgets, logged human intervention, and clearly separated test versus production environments. Report failures and uncertainty. Avoid claiming generality from one repository or one successful example.

---

## 14. Testable Hypotheses

The following claims are **hypotheses only**.

| ID | Proposed hypothesis | Falsification condition |
|---|---|---|
| H-MIR-01 | A shared kernel reduces translation overhead between learning and governance. | Separate pipelines match or beat it at comparable quality and cost. |
| H-MIR-02 | Method Servo reduces incorrect pattern selection. | Direct retrieval or generation performs as well or better on held-out tasks. |
| H-MIR-03 | Grammar-constrained generation improves cost-normalized coding outcomes. | It excludes useful solutions or raises cost without reliable quality gains. |
| H-MIR-04 | On-demand localization reduces unnecessary root escalation. | It increases error, duplication, or total coordination cost. |
| H-MIR-05 | Coding evidence improves retained method transfer. | Registry-fed methods fail to outperform stateless baselines on unseen tasks. |
| H-MIR-06 | Evidence-gated sidecars improve discovery under bounded overhead. | Extra findings are unvalidated, redundant, or too costly. |
| H-MIR-07 | Explicit governance envelopes reduce unsafe execution. | Comparable baselines have equal or fewer violations and regressions. |
| H-MIR-08 | Separate task and method validation prevents false learning claims. | The distinction adds overhead without improving calibration or transfer reliability. |

A valid negative result is useful evidence for narrowing or revising the architecture.

---

## 15. Failure Modes and Critical Boundaries

### 15.1 Self-certifying method generation

A generator creates a method, writes its tests, and declares success. This can produce correlated mistakes. Independent or adversarial tests, externally specified acceptance criteria, and held-out evaluation are needed.

### 15.2 Governance theater

A PRD, ERD, or calling graph can appear rigorous while omitting the true risk. Compliance must be checked against executable permissions, effects, and evidence—not document completeness alone.

### 15.3 Method registry pollution

Repeated code fixes can produce a large collection of task-specific patches mislabeled as general methods. Require deduplication, applicability boundaries, and transfer evidence.

### 15.4 False equivalence between learning and deployment

A successful sandbox experiment is not authorization for production. Maintain separate policy gates, approval records, and operational monitoring.

### 15.5 Tool and prompt injection

Repository text, issue descriptions, test output, and retrieved documents can contain malicious instructions. Treat them as untrusted task data. Tool permissions must not be delegated through such content.

### 15.6 Stale structural indexes

An index may describe an earlier repository revision. Bind index validity to source revision, dependency versions, and invalidation rules.

### 15.7 Excessive local autonomy

Unbounded retries or subtask spawning can amplify cost and risk. Use budgets, depth limits, cancellation, leases, and root arbitration for cross-unit conflicts.

### 15.8 Goodhart effects

Optimizing test pass rate alone can encourage narrow tests, superficial patches, or benchmark overfitting. Use held-out tasks, regression monitoring, and operationally meaningful measures.

### 15.9 Transfer failures

A method that works for one language, architecture, or concurrency model may fail elsewhere. Transfer claims need explicit structural conditions and negative cases.

### 15.10 Overclaiming general method learning

Better code generation may reflect additional compute or tools rather than retained learning. Compare against matched-budget baselines and test persistence across time and tasks.

---

## 16. Open Residuals and Future Relay

**R-MIR-001 — Shared representation.** Which method and calling-graph fields are genuinely common across learning and governance?

**R-MIR-002 — Independent validation.** How should tests be generated or sourced to reduce correlated generator/test errors?

**R-MIR-003 — Contract preservation.** Can G1 extensions be checked automatically for behavioral compatibility?

**R-MIR-004 — Method combination.** What interface algebra can make G2 composition safer and more searchable?

**R-MIR-005 — Method evolution.** When does a G3 delta warrant a new method identity rather than a version increment?

**R-MIR-006 — Index validity.** How can structural indexes track repository revisions and dependency drift efficiently?

**R-MIR-007 — Confidence calibration.** What evidence supports pre-confidence estimates at each execution tier?

**R-MIR-008 — Local authority.** How should autonomy adapt to task criticality without constant root intervention?

**R-MIR-009 — Exploration value.** Which sidecar triggers generate useful counterexamples at low marginal cost?

**R-MIR-010 — Longitudinal transfer.** What experimental design separates retained method gain from additional inference resources?

**R-MIR-011 — Production governance.** Which external authorization and audit mechanisms are required before deployment?

**R-MIR-012 — Cross-domain generalization.** Which components transfer from coding to SQL, scheduling, robotics, or scientific hypotheses, and which do not?

Each residual should be assigned a proposed probe, evidence owner, and closure criterion in subsequent specifications or experiments.

---

## 17. Relations to the Broader SI Research Program

The extension is intended to connect, without collapsing, several research threads:

- **SIF / Structural Intelligence:** explicit control structures, scoring, and integration of intelligent units.
- **CDE / Constrained Delta Evolution:** bounded state and method changes, localization, loop and path controls.
- **WE / Object-centric reasoning:** multi-attribute objects and on-demand structural indexes.
- **AQSI:** autonomous questioning as a sidecar discovery capability.
- **MET / Method Evolution and Transfer:** method units, reuse, and structural transfer.
- **DGML-IFL:** counterexample-driven falsification and localization.
- **RP-001:** six-BU bottom-up method-learning loop and evidence retention.
- **RP-002 EXT-001–003:** grammar, Method Servo, indexing, and bounded asynchronous exploration.

These are conceptual integration points. Specific compatibility and performance improvements require conformance tests.

---

## 18. Conclusion

The Method Learning–AI Coding Governance Mirror proposes that the same explicit control primitives can support two mutually informative activities: **learning reusable methods** and **governing concrete AI-generated software changes**. The shared kernel localizes objectives and residuals, selects or generates methods, compiles calling graphs, manages uncertainty and budgets, and preserves evidence. The two lanes remain separate where their goals, authority, and risks differ.

The most important architectural discipline is:

> **Share method-control structure; do not share unearned confidence or execution authority.**

AI coding is therefore both an application and an experimental source of method-learning evidence. A governed code change may yield a useful candidate method delta; only independent validation and transfer evidence can justify promoting it into the persistent method repertoire.

The next engineering step is a small, sandboxed, spec-first laboratory with matched-budget baselines, explicit permission gates, and a versioned evidence registry. Success would be measured by validated correctness, cost, reduced false transfers, safer governance, and longitudinal method reuse—not by the volume of generated code or the number of autonomous agents.

---

## Companion Artifacts

- `../RP-002-From-Method-Learning-to-Generative-Control-Engineering.md`
- `EXT-001-Grammar-Constrained-Method-Generation.md`
- `EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md`
- `EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md`
- `../specs/SPEC-004-Method-Generation-Grammar-and-Search-Control.md` *(planned)*
- `../specs/SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md` *(planned)*
- `../specs/SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md` *(planned)*
- `../examples/EX-006-AI-Coding-Governance-Mirror-Lab.md` *(planned)*
- `../research/CLAIMS-AND-EVIDENCE.md` *(planned)*
- `../research/TESTABLE-HYPOTHESES.md` *(planned)*
- `../research/OPEN-RESIDUALS-AND-RELAY.md` *(planned)*

*End of EXT-004.*
