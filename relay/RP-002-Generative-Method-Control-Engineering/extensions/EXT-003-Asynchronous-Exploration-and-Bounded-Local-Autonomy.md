# EXT-003 — Asynchronous Exploration and Bounded Local Autonomy

**Subtitle:** Sidecar Questioning Agents, Local Decision Rights, Evidence-Gated Relay, and Multi-Center Control in Generative Method Learning

**Series:** RP-002 — Generative Method Control Engineering  
**Artifact:** Extension 003  
**Status:** Research proposal / engineering design; not empirically validated  
**Version:** v0.1.0  
**Date:** 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0 (subject to the parent repository license)

---

## Abstract

A generative method-learning system cannot rely exclusively on a deterministic mainline search: questions arise outside the immediate task, alternative representations may expose hidden residuals, and useful method transfers may be discovered only through apparently peripheral exploration. Yet making autonomous questioning a mandatory stage of every task can increase latency, consume budgets, duplicate work, and destabilize control. This extension proposes a **three-lane architecture**: (1) a grammar-constrained mainline for task execution, (2) on-demand local attribute localization for task-relevant unknowns, and (3) optional asynchronous exploratory threads that search for counterexamples, transfer opportunities, representation failures, and new questions.

The architectural claim is that **exploration should be available without being compulsory**, and that **a novel local unknown should not automatically become a root-level decision**. Each exploratory thread receives an explicit scope, budget, authority envelope, stop conditions, and return contract. Local nodes and Brain Units (BUs) may probe, index, adapt, and resolve within delegated bounds. A root control plane arbitrates global objectives, cross-unit conflicts, permissions, and shared resource constraints. Exploratory outputs are proposals until evidence and independent validation justify promotion to reusable methods.

This text defines control contracts, state machines, arbitration policies, failure handling, falsifiable hypotheses, and an implementation roadmap. It builds on RP-001's six-BU method-learning loop, RP-002's dual focal roles of Method Servo and Generative Solution BU, EXT-001's grammar-constrained generation, and EXT-002's on-demand attribute localization. No claims of demonstrated performance are made.

**Keywords:** asynchronous agents; autonomous questioning; bounded autonomy; sidecar exploration; method learning; residual localization; evidence gates; root escalation; multi-center control; collective learning.

---

![Fig-004-Local-Autonomy-and-Coding-Mirror.png](../figures/Fig-004-Local-Autonomy-and-Coding-Mirror.png)

*Figure 4. Bounded local autonomy and the governance control sequence. Conformance, authorization, task validation, and method-learning promotion are distinct gates.*

---

## 1. Problem Statement

### 1.1 Why the mainline is insufficient

The mainline method-learning process seeks to solve a current task under constraints. It can retrieve a known method, generate a bounded delta, compile a plan, execute a probe, and revise. But a task-local objective does not exhaust the useful search space. Examples include:

- a counterexample to a method that currently appears successful;
- an alternative decomposition that reveals a hidden failure boundary;
- a transfer opportunity from another domain;
- a missing attribute that has not yet been indexed;
- a question about the assumptions of the active method-generation grammar;
- a new residual emerging from a repeated execution pattern.

An architecture that forbids such questioning risks overfitting its search to its current representation. An architecture that requires it at every node risks excessive overhead. RP-002 therefore treats autonomous questioning as a **sidecar capability** with explicit admission and return policies.

### 1.2 Why root-first escalation is also insufficient

If every novel local issue must be referred to a root controller, a distributed method-learning system can incur communication latency, global queueing, lost context, and unnecessary synchronization. Conversely, fully independent agents can violate global constraints, duplicate searches, or commit incompatible changes.

The intended middle ground is **bounded local autonomy with accountable escalation**:

> Novelty is not, by itself, a reason to escalate. Escalation is justified by authority, risk, scope, resource conflict, or inability to resolve the residual within the local contract.

### 1.3 Scope and non-goals

This extension specifies research architecture, not an assertion that the proposed mechanisms are already implemented. It does not assume that autonomous agents are conscious, independently motivated, or intrinsically trustworthy. “Bee/ant-like wandering” is a metaphor for distributed exploratory behavior, not a biological equivalence claim. It does not authorize uncontrolled web access, privileged execution, or autonomous deployment.

---

## 2. Three Distinct Search Lanes

| Lane | Primary trigger | Main objective | Control owner | Typical output |
|---|---|---|---|---|
| **L1 — Mainline grammar search** | Active task / localized residual | Generate and validate a solution using bounded method operators | Task BU / Generative BU | Plan, candidate method delta, validation evidence |
| **L2 — On-demand local search** | Unknown attribute, applicability gap, local failure | Reduce decision-relevant uncertainty | Local BU / Method Servo | Attribute evidence, temporary index, explicit unknown |
| **L3 — Asynchronous exploration** | Opportunity, persistent residual, counterexample hypothesis, allocated curiosity budget | Discover questions, transfer candidates, grammar gaps | Exploratory thread under delegated authority | Candidate question, evidence, suggested probe or relay |

These lanes may operate concurrently but must not be conflated. L1 determines the immediate task's critical path; L2 may be invoked synchronously when a local unknown blocks progress; L3 runs opportunistically or on an explicit trigger and returns through a gate. L3 must not become an invisible dependency of L1.

### 2.1 Default scheduling policy

1. Attempt applicable Method Servo reuse or bounded mainline generation.
2. Invoke L2 when a specific uncertainty is material to the current decision.
3. Admit L3 only when its expected information or discovery value justifies the opportunity cost, or when a reserved exploration allocation is available.
4. Do not wait for L3 unless a defined safety or correctness dependency makes its evidence essential.
5. Route all candidate method promotions through the ordinary validation and registry workflow.

A small exploration budget may be reserved for serendipitous discovery even when no currently known residual points to it. The reserve must be visible and capped.

---

## 3. The Exploratory Thread as a First-Class Unit

### 3.1 Task contract

Each exploratory thread must receive a bounded task contract:

\[
T_e=(Goal,Scope,Budget,Authority,Stop,Return,Provenance).
\]

- **Goal:** the question, counterexample, transfer hypothesis, or representational uncertainty to investigate.
- **Scope:** admissible methods, objects, datasets, domains, and tools.
- **Budget:** maximum steps, time, tokens, tool calls, money, and parallel children as applicable.
- **Authority:** permitted read, search, probe, write, and external-action capabilities.
- **Stop:** success, failure, evidence saturation, budget exhaustion, cancellation, or policy conflict.
- **Return:** structured findings and unresolved residuals.
- **Provenance:** parent task, source evidence, method versions, and trace identifiers.

An example contract:

```yaml
thread_id: AQ-2026-001
parent_task_id: TASK-042
trigger: persistent_method_residual
goal: find a counterexample to candidate method M-17
scope:
  method_ids: [M-17]
  datasets: [sandbox-fixtures]
  allowed_operators: [generate_test, inspect_trace, compare_baseline]
budget:
  max_steps: 20
  max_tool_calls: 8
  max_child_threads: 0
  max_wall_seconds: 120
authority:
  read_registry: true
  sandbox_execute: true
  modify_validated_registry: false
  production_write: false
stop:
  on_budget_exhaustion: return_partial
  on_policy_violation: stop_and_escalate
return_contract: exploratory_findings_v1
```

This is an illustrative schema, not an existing runtime API.

### 3.2 State machine

```text
Proposed
   |
   v
Admission Check --rejected--> Archived (reason retained)
   |
   v
Queued --> Running --> Yielded / Suspended
             |               |
             |               +--> Resumed --> Running
             v
      Evidence Packaging
             |
             v
        Return Gate
          /     \
     Accepted  Deferred / Rejected
          |
          v
   Probe / Validation Queue
          |
          v
   Registry / Relay Decision
```

Cancellation, timeout, and policy failure must be terminal or explicitly resumable states. A thread's completion does not imply its hypothesis was confirmed.

### 3.3 Return envelope

```yaml
thread_id: AQ-2026-001
parent_task_id: TASK-042
status: completed_with_counterexample
question: "Does M-17 fail when the input dependency graph has a cycle?"
hypothesis: "M-17 assumes acyclic dependencies"
observations:
  - fixture: graph-cycle-03
    outcome: test_failed
    evidence_ref: trace://fixture-03
counterevidence: []
proposed_delta:
  kind: method_precondition
  description: require_acyclic_graph_or_use_fallback
confidence:
  estimate: provisional
  calibration_status: unknown
resource_use:
  steps: 7
  tool_calls: 3
unresolved_residuals:
  - behavior_on_large_sparse_cycles
recommended_action: validate_and_update_applicability
promotion_status: not_authorized
```

All external claims must be supported by inspectable evidence references. A model-generated hypothesis is not itself an observation.

---

## 4. Admission, Scheduling, and Budgeting

### 4.1 Admission criteria

A candidate exploration is admitted only when:

1. its task and scope are sufficiently specified;
2. its authority is compatible with policy;
3. a budget is available;
4. it does not duplicate a materially equivalent active thread without justification;
5. it has a plausible return path into a validation or residual registry.

Possible triggers include: repeated residuals, suspiciously high confidence with thin evidence, method-transfer mismatches, newly observed failure clusters, high-impact assumptions, and scheduled exploration windows.

### 4.2 Priority and expected value

For a proposed thread \(e\), a *heuristic* priority score may be:

\[
S(e)=\alpha I(e)+\beta V(e)+\gamma D(e)-\delta C(e)-\epsilon R(e)-\zeta O(e),
\]

where \(I\) is expected information gain, \(V\) expected downstream usefulness, \(D\) diversity or coverage gain, \(C\) resource cost, \(R\) risk, and \(O\) opportunity cost. Weights are experimental policy parameters, not calibrated constants. Hard safety and permission constraints must be checked before this ranking.

Estimating information gain is itself uncertain. Early implementations may use coarse ordinal categories (low/medium/high) rather than spurious numerical precision.

### 4.3 Resource isolation

Reserve separate quotas for L1, L2, and L3. An exploratory swarm must not consume the task's essential validation budget. Apply concurrency limits, child-thread caps, cancellation propagation, and periodic budget reconciliation. Track **total system cost**, not merely the exploration thread's own tokens.

### 4.4 Stop rules

Threads stop when they produce a decisive counterexample, achieve the specified evidence target, encounter diminishing information return, exceed budget, become redundant, violate policy, or are superseded by new evidence. A valid stop result may be `unknown` or `inconclusive`.

---

## 5. Bounded Local Autonomy

### 5.1 Three control levels

**Node / Thread level.** May search local attributes, generate candidates, execute approved sandbox probes, and return evidence within its contract.

**BU level.** May select local search strategies, adapt temporary indexes, arbitrate its child nodes, propose method deltas, and coordinate with adjacent BUs within delegated authority.

**Root control plane.** Owns global objectives, shared budgets, policy and authorization boundaries, cross-BU conflicts, and high-impact changes to system contracts.

The architecture preserves RP-001's broader six-BU structure. Method Servo and Generative Solution are **focal roles**, not a replacement for method registry, engineering, validation, and falsification/iteration functions.

### 5.2 Local decision rights

A BU should be able to perform the following without mandatory root approval, **if and only if** they are within its delegated contract:

- reuse an existing index or create a temporary index;
- inspect known attributes and request permitted evidence;
- generate and rank method candidates using EXT-001 grammar;
- run low-cost, reversible, sandboxed probes;
- change search granularity or prune a local branch;
- return a bounded unresolved residual;
- stop, abstain, or recommend escalation.

It must not unilaterally change global policy, grant itself new privileges, modify validated method records without the promotion gate, or execute irreversible production actions.

### 5.3 Escalation predicate

A root escalation can be modeled as:

\[
Escalate(x)=AuthorityExceeded(x)\lor RiskGate(x)\lor
CrossBUConflict(x)\lor GlobalBudgetConflict(x)\lor
ContractChange(x)\lor LocalExhaustion(x).
\]

The predicate is a policy design sketch. **Novelty(x)** alone is intentionally absent. A novel but bounded issue can remain local.

### 5.4 Explicit leftover

When a BU cannot resolve an issue locally, it must return:

```yaml
residual_id: R-042
scope: method_applicability
what_is_known: ["input shape is compatible"]
what_remains_unknown: ["behavior under cyclic dependencies"]
probes_attempted: ["small cycle fixture"]
evidence_refs: ["trace://fixture-03"]
remaining_budget: 0
recommended_next_step: escalate_for_extended_test_budget
```

This is not a failed interface. It is a controlled outcome that preserves discovery potential.

---

## 6. Evidence-Gated Relay and Method Promotion

An exploratory result may be useful in at least four ways:

1. **Immediate task advice:** a counterexample or warning changes the active plan.
2. **Local index update:** new evidence improves attribute localization.
3. **Method registry candidate:** a proposed method delta enters independent validation.
4. **Research relay:** a persistent open question is archived for future work.

Promotion should follow distinct gates:

| Gate | Question | Possible result |
|---|---|---|
| G0 — Provenance | Can the observation be traced to an inspectable source or test? | accept for review / reject |
| G1 — Structural conformance | Does the candidate satisfy schema, contracts, and operator constraints? | conformant / nonconformant |
| G2 — Behavioral validation | Does it pass relevant tests and counterexample probes? | supported / falsified / inconclusive |
| G3 — Transfer and retention | Does it remain useful on distinct instances or tasks? | validated reusable / provisional |
| G4 — Governance | Is the intended deployment or mutation authorized? | approved / blocked |

A thread may discover a valid counterexample without producing a replacement method. Such negative findings still have value and should be retained.

**No self-certification:** the proposing thread cannot simply declare its own result validated. The validation BU or designated independent gate must assess it.

---

## 7. Interactions with Method Servo and Generation Grammar

### 7.1 Method Servo as a boundary service

Before spawning exploration, the controller asks the Method Servo whether an existing method, transfer index, known failure record, or abstention decision already addresses the issue. This reduces duplicate rediscovery. If no applicable method is found, the system may invoke grammar-constrained generation or an exploratory sidecar.

### 7.2 Exploratory findings as grammar input

An L3 thread may return a proposed delta compatible with:

- **G1:** `Method + Delta`, preserving the principal method contract;
- **G2:** `Method1 + Method2 + Delta`, with explicit interface reconciliation;
- **G3:** `Method -> MethodPlus + Delta`, changing the method's structure or contract;
- **G4:** a depth- and budget-limited composition of G1–G3.

If the result does not fit the current grammar, it is labeled **grammar-external** and passed to a separate review path. It is not silently forced into G1.

### 7.3 On-demand attribute search versus open exploration

EXT-002's on-demand attribute localization is typically **question-driven and local**: an identified unknown matters to the active decision. L3 exploration may discover that a previously unmodeled attribute should exist at all. The former resolves a scoped uncertainty; the latter may change the representation or problem framing.

### 7.4 Avoiding method and index pollution

Exploratory findings must carry provenance, duplicate detection, version compatibility, and an explicit validation state. A plausible but unsupported method should remain provisional. A temporary index should not become globally authoritative merely because it improved one search.

---

## 8. Multi-Center CCC and Coordination

RP-001 introduces movement from a global controller toward multiple coordination centers. RP-002's local autonomy should not be interpreted as eliminating coordination; rather, it changes **which decisions require global coordination**.

A multi-center control design may use:

- **local ownership** of bounded tasks and indexes;
- **shared contracts** for method objects and evidence;
- **event-driven relay** of validated findings;
- **leases or version checks** for mutable shared artifacts;
- **conflict detection** for concurrent method edits;
- **root arbitration** only when global policy or shared resources are affected.

The design must distinguish a **distributed search architecture** from a **distributed consensus system**. It does not assume that independent agents always agree or that eventual consistency is safe for every state. High-consequence state transitions may require stronger synchronization and explicit approvals.

---

## 9. Example A — AI Coding: Counterexample Sidecar

**Task:** Modify a scheduling function to improve runtime while preserving behavior.

**Mainline (L1):** Method Servo retrieves a known optimization pattern. Generative BU proposes a bounded G1 adaptation. A sandbox test suite runs.

**On-demand (L2):** A test reveals an uncertain dependency assumption. The local BU constructs a temporary index over input graph shapes and tests a small cyclic case.

**Sidecar (L3):** An asynchronous thread is asked to search for adversarial boundary cases not covered by the current tests. It identifies a candidate case involving duplicate resource IDs.

**Relay:** The sidecar returns a reproducible failing fixture. The validation BU confirms the failure. The method's applicability record is updated, and the Generative BU proposes a repair delta.

**Control boundary:** The sidecar may add a proposed test fixture in the sandbox, but cannot merge code or change production deployment policy.

**Measurements:** additional defects found per unit cost; false-positive rate; mainline latency; regression rate; transfer of the newly recorded failure boundary to later tasks.

This is a proposed experiment, not a report of completed results.

---

## 10. Example B — School Bus Scheduling: Local Search Without Root Escalation

**Task:** Reduce the number of vehicles while respecting capacity, pickup windows, and ride-time constraints.

**Mainline:** A scheduling BU applies a known constructive heuristic and records an infeasible route cluster.

**Local on-demand search:** The BU identifies uncertainty in stop compatibility and builds a temporary index of route overlap, time-window intersection, and vehicle constraints.

**Sidecar exploration:** A thread probes whether a different decomposition—grouping by time-window conflicts rather than geography—could expose a better method combination.

**Bounded autonomy:** The BU may test alternative groupings on a synthetic or authorized dataset under a fixed compute budget. It does not require root approval for every unfamiliar route pattern.

**Escalation:** If the proposed change would alter global service-level constraints, exceed shared compute allocations, or require policy decisions about maximum student ride time, root review is necessary.

**Evidence:** Compare feasible vehicle count, ride-time distribution, computation cost, and constraint violations. No optimization gain should be claimed without reproducible trials.

---

## 11. Example C — SQL Method Transfer and Grammar Escape

**Task:** Improve a SQL query plan under a fixed correctness contract.

**Method Servo:** Retrieves candidate indexing and join-order methods.

**Generative BU:** Tests G1 index adjustment and G2 combination with predicate pushdown.

**Exploration thread:** Investigates why performance degrades on a skewed distribution despite apparently favorable estimates.

**Possible return:** The thread discovers that the method representation lacks a statistic describing heavy-tail skew. It proposes a new attribute and a probe to estimate its impact.

**Result handling:** The attribute becomes a provisional addition to the local index schema. If the existing grammar cannot express the needed plan transformation, the thread files a grammar-external proposal rather than modifying the grammar automatically.

**Evaluation:** Query correctness, latency distribution, plan stability, index maintenance cost, and robustness to unseen data skew.

---

## 12. Reference Algorithm (Pseudocode)

```text
function RUN_TASK(task, control_contract):
    assert authorized(task, control_contract)
    registry_view = MethodServo.retrieve(task)
    mainline = GenerativeBU.plan(task, registry_view, grammar=G1_to_G4)

    if mainline.has_blocking_unknown:
        local_result = ODAL.resolve(
            unknown=mainline.blocking_unknown,
            scope=control_contract.scope,
            budget=control_contract.local_probe_budget)
        mainline.update_from(local_result)

    if exploration_admission_policy(task, mainline, control_contract):
        launch_sidecar_async(
            question=derive_exploration_question(task, mainline),
            scope=control_contract.exploration_scope,
            budget=control_contract.exploration_budget,
            authority=control_contract.exploration_authority)

    while mainline.has_work and within_budget(control_contract):
        action = mainline.next_authorized_action()
        evidence = execute_or_probe(action)
        mainline.update(evidence)
        for result in collect_completed_sidecars_nonblocking():
            if provenance_gate(result):
                validation_queue.enqueue(result)
        if escalation_predicate(mainline):
            return ESCALATE_WITH_EXPLICIT_LEFTOVER(mainline)

    return package_task_result(mainline, validation_queue, unresolved_residuals)
```

The pseudocode is intentionally schematic. Production implementations must provide cancellation, transactional state updates, retries, permission enforcement, budget accounting, race handling, and durable evidence storage. Nonblocking sidecar collection must not be implemented as an uncontrolled busy loop.

---

## 13. Safety, Reliability, and Failure Modes

| Failure mode | Mechanism | Proposed mitigation |
|---|---|---|
| Agent swarm explosion | Threads spawn descendants recursively | Child caps, depth caps, admission quotas |
| Mainline starvation | Sidecars consume shared compute | Budget isolation, priority ceilings |
| Duplicate discovery | Many agents ask the same question | Query fingerprints, active-work registry |
| Hallucinated evidence | Model statements treated as observations | Trace references, test reproduction, provenance gate |
| Uncontrolled privilege growth | Thread requests broader execution rights | Immutable delegated authority, root approval |
| Stale method or index | Sidecar acts on outdated versions | Version pinning, freshness checks |
| Feedback-loop amplification | One weak finding triggers many searches | Evidence thresholds, deduplication, cooldown |
| Root bottleneck | Local issues escalated indiscriminately | Explicit escalation predicate and local contracts |
| Local inconsistency | Parallel BUs mutate shared state | Leases, conflict checks, transactional promotion |
| Exploration bias | Only familiar questions are pursued | Limited diversity budget, grammar-external queue |
| Hidden negative results | Failed probes are discarded | Explicit leftover and negative-evidence registry |
| Overconfidence | Duplicate evidence inflates estimates | Evidence lineage, calibration checks |

Risk is action-specific. Sandbox experiments and production actions must not share identical permission policies.

---

## 14. Validation Program

### 14.1 Baselines

Compare the following at matched total compute and human-review budgets:

- **B0:** single mainline LLM/agent, no structured local autonomy;
- **B1:** grammar-constrained mainline with root-first escalation;
- **B2:** grammar-constrained mainline plus local on-demand search;
- **B3:** B2 plus *mandatory synchronous* questioning;
- **B4:** B2 plus *optional asynchronous* exploration (proposed design).

Where feasible, add a strong multi-agent baseline with established scheduling and review controls. Avoid selecting weak baselines merely to favor B4.

### 14.2 Metrics

**Primary:** validated task success per unit total cost; root escalations per task; mainline critical-path latency; valid novel findings per exploration budget; regressions and policy violations.

**Secondary:** duplicated search rate; sidecar acceptance rate; calibration error; unresolved residual quality; cross-task transfer; registry pollution; human-review load.

Report absolute costs and quality metrics alongside ratios, because favorable ratios can conceal severe quality degradation.

### 14.3 Ablations

Remove or vary, one at a time: sidecar exploration; local autonomy; on-demand indexing; budget isolation; provenance gate; grammar constraints; evidence-based promotion. Compare fixed and adaptive sidecar admission, and synchronous versus asynchronous return policies.

### 14.4 Study design

Use reproducible coding and scheduling fixtures, held-out tasks, randomized task order where appropriate, repeated trials, and uncertainty intervals. Record negative findings. Separate **discovery of a candidate** from **confirmation of a valid improvement** and from **longitudinal method reuse**.

---

## 15. Falsifiable Hypotheses

All hypotheses below are **unvalidated proposals**.

**H-EXT003-01 — Locality.** Bounded local autonomy reduces root escalations and coordination latency without materially increasing constraint violations compared with root-first control.

**H-EXT003-02 — Sidecar efficiency.** Optional asynchronous exploration yields more independently validated discoveries per unit total cost than mandatory synchronous questioning, at comparable task quality.

**H-EXT003-03 — Nonblocking execution.** Sidecars do not significantly increase mainline critical-path latency when they are not required for a correctness gate and their budgets are isolated.

**H-EXT003-04 — Evidence gates.** Independent provenance and validation gates reduce unsupported method promotion compared with self-certified exploratory results.

**H-EXT003-05 — Diversity.** A bounded grammar-external exploration allocation improves coverage of representation failures relative to exclusively grammar-constrained search.

**H-EXT003-06 — Transfer.** Retaining validated counterexamples and applicability deltas improves performance on held-out tasks compared with discarding exploratory findings after immediate task completion.

**Falsification examples:** B4 costs more without improved validated discovery; local autonomy increases policy violations; exploratory threads generate mostly duplicate or nonreproducible claims; evidence gates create more overhead than benefit; method transfer fails on held-out tasks.

---

## 16. Implementation Roadmap

### Stage 0 — Contracts and instrumentation

Define thread, local task, evidence, and escalation schemas. Implement durable logs, version identifiers, and total-budget accounting. No autonomous mutation of validated methods.

### Stage 1 — Single bounded sidecar

Add one optional counterexample thread to a deterministic mainline. Return structured findings without blocking task completion. Measure latency, cost, and reproducibility.

### Stage 2 — Local on-demand autonomy

Allow the Method Servo or local BU to create temporary indexes and run approved sandbox probes. Implement explicit `unknown` and `abstain` outcomes.

### Stage 3 — Multi-thread admission and deduplication

Add a small concurrency cap, exploration priority, duplicate suppression, cancellation, and budget isolation. Compare fixed versus adaptive admission.

### Stage 4 — Evidence-gated method relay

Connect findings to validation, method registry versioning, counterexample retention, and transfer testing. Separate proposal from promotion authority.

### Stage 5 — Multi-center coordination

Test cross-BU conflicts, stale versions, shared budget disputes, and root escalation. Introduce stronger synchronization only where evidence and risk justify it.

**MVP success criterion:** measurable, reproducible improvement on at least one predefined metric without unacceptable regression in correctness, cost, or governance compliance. This is a validation target, not a claim of success.

---

## 17. Open Residuals and Future Relay

**R-EXT003-01 — Curiosity allocation.** How much budget should be reserved for exploration without a known immediate residual?

**R-EXT003-02 — Trigger quality.** Which observable signals predict useful exploratory findings rather than noise?

**R-EXT003-03 — Thread granularity.** What is the right unit of exploration: question, hypothesis, method delta, or entire subproblem?

**R-EXT003-04 — Credit assignment.** How should the system value a thread whose negative finding prevents a future failure?

**R-EXT003-05 — Delayed relay.** When should late sidecar results be applied to an already completed task, versus only to future method versions?

**R-EXT003-06 — Structural diversity.** How can search avoid repeatedly sampling near-identical methods and questions?

**R-EXT003-07 — Governance boundary.** Which local actions remain safe as tool access and deployment impact increase?

**R-EXT003-08 — Root load.** When does decentralization cease to reduce coordination cost and begin to produce inconsistency?

**R-EXT003-09 — Confidence calibration.** How should uncertain, correlated evidence from multiple agents be aggregated?

**R-EXT003-10 — Grammar evolution.** What evidence justifies promoting a grammar-external proposal into a new operator?

**R-EXT003-11 — Longitudinal method value.** How should validated exploratory findings be assessed across task distributions and time?

**R-EXT003-12 — Safety and termination.** What formal guarantees are feasible for nested local exploration with mutable methods and indexes?

Every open residual should retain a proposed owner, validation path, current evidence, and explicit leftover status in the research registry.

---

## 18. Interfaces and Cross-References

This extension is designed to integrate with:

- `../RP-002-From-Method-Learning-to-Generative-Control-Engineering.md` — main research thesis and dual focal control roles.
- `EXT-001-Grammar-Constrained-Method-Generation.md` — generation grammar, bounded search, and grammar escape.
- `EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md` — known-attribute-anchored local search and Method Servo service.
- `EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md` — planned governance mirror and safety envelope.
- `../specs/SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md` — planned formal local-authority contract.
- `../specs/SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md` — planned pre-confidence and execution contract.
- `../examples/EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md` — planned localized search example.
- `../research/TESTABLE-HYPOTHESES.md` — planned consolidated evaluation register.

The references marked *planned* are not claims that those artifacts already exist. RP-001 remains the foundational six-BU architecture. RP-002 follows the **Relay Piece Modular Paradigm (RP-MP)**: a modular, versioned, testable relay increment that can be validated and integrated without rewriting its predecessor.

---

## 19. Conclusion

The proposal's central distinction is between **the ability to explore** and **the obligation to explore**. Autonomous questioning can be valuable without becoming a mandatory step in every solution path. Local autonomy can improve responsiveness without eliminating root governance. Both depend on explicit task contracts, finite budgets, evidence provenance, controlled promotion, and well-defined escalation.

The engineering target is a system in which the mainline remains focused, local uncertainty is resolved locally when authorized, and exploratory threads contribute discoveries through a nonblocking, evidence-gated relay. Whether this architecture outperforms simpler alternatives is an empirical question. RP-002 should treat the proposed controls as testable hypotheses and retain both positive and negative results for subsequent method learning.

---

*End of EXT-003 — Asynchronous Exploration and Bounded Local Autonomy.*
