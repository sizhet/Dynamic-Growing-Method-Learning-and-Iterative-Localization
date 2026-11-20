# EXT-002 — Growing Method Graphs and Servo-Branching

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** `EXT-002-Growing-Method-Graphs-and-Servo-Branching.md`  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Exploratory extension; architectural proposals and testable hypotheses, not validated results  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Companions:** DGML-IFL-001–006; SPEC-001–003; CASE-001–003; EXT-001  
**Research lineage:** Structural Intelligence Framework (SIF); Constrained Delta Evolution (CDE); Universal Control Planes and Scoring Folding (UCPSF); Autonomous Questioning Structural Intelligence (AQSI); Object-Centric Structural Reasoning and Evolution (OCSRE); Universal Intelligence Evolution and Relay Unit (UIERU)

---

## Abstract

A method-learning system cannot be adequately characterized by a fixed sequence of calls to individually capable methods. Real investigations discover new residuals, change their problem representation, construct and reject branches, combine previously independent procedures, and compress repeated trajectories into reusable strategies. These behaviors motivate a **Growing Method Graph (GMG)**: a typed, versioned, evidence-governed structure whose nodes represent method operations and whose edges represent admissible data, control, evidence, and recovery relationships. The graph can change during problem solving, but its changes must be traceable, bounded, and independently evaluated.

This extension introduces **servo-branching**, a feedback-controlled branching mechanism in which residuals, uncertainty, evidence quality, decision impact, and resource budgets determine when and where a method graph grows, narrows, pauses, merges, or contracts. The term *servo* denotes a closed-loop controller responding to observed error or residual; it does not imply that a single scalar error function exists for every intellectual task. We distinguish the mutable **active Method Graph** from the append-only **Calling Path / Method Episode history**, specify typed growth and composition operators, introduce safeguards against premature pruning and uncontrolled recursion, and define experiments that can separate useful method learning from mere graph expansion.

The initial engineering proposal is deliberately small: a few typed Method Units, a branch ledger, an external verifier, a bounded selection policy, and replayable Episode records. The long-term research question is whether a system can learn *where to grow, how to combine, what to prune, and when to stop*—and transfer those learned decisions to new tasks with demonstrable gains.

**Keywords:** growing method graph; servo-branching; structural intelligence; dynamic localization; method composition; residual-driven search; calling path; method episode; graph compression; evidence-gated evolution; bounded autonomy; collective relay.

---

![Fig-002: Dynamic Growth, Composition and Iteration](../figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

*Conceptual cycle for residual-guided method growth, composition, challenge, branching, pruning, and consolidation.*

---

![Fig-005: Method Graph and Calling Path](../figures/Fig-005-Method-Graph-and-Calling-Path.png)

*Distinction between a growing method graph, a traversed Calling Path, a recorded Method Episode, and a candidate reusable Method Pattern.*

---

## 1. Motivation: From Method Inventory to Method Ecology

An inventory of methods answers: *What procedures are available?* A workflow answers: *In what order are they called?* A growing method system must answer additional questions:

- Which residual indicates that the current workflow is insufficient?
- Should the system deepen an existing branch, create an alternative, combine two methods, or reframe the problem?
- How does evidence change the admissibility and priority of branches?
- How are failed branches retained as learning evidence without cluttering active execution?
- When can a repeated subpath become a reusable Method Pattern?
- What would count as evidence that graph growth improved future problem solving rather than merely consuming more computation?

The DGML-IFL research program treats **Dynamic**, **Growing**, **Compositional**, **Iterative**, and **Consolidating** as distinguishable capabilities. This extension concentrates on the middle three while preserving the interfaces to selection and consolidation. It does not assert that all tasks need a growing graph. A fixed workflow may be simpler, safer, and better for many tasks; it is therefore a mandatory baseline.

A key insight is that **growth must be residual-justified rather than growth-seeking**. A branch is not valuable because it is novel. It is valuable if it resolves a consequential uncertainty, changes a decision, improves validated performance, or produces a reusable method pattern at acceptable cost.

## 2. Scope, Non-Goals, and Working Assumptions

### 2.1 In scope

1. A small, typed, mutable Method Graph for bounded problem-solving sessions.
2. Residual-driven proposals to add, split, connect, substitute, merge, suspend, and prune method branches.
3. Servo-branching policies that react to observed evidence and budget changes.
4. Separation of execution graph, control policy, and immutable historical event log.
5. Semantic compatibility checks for method composition.
6. Independent validation of candidate graph changes and later cross-task transfer.
7. Replayable interfaces for future Method Memory and Collective Relay.

### 2.2 Out of scope for v0.1.0

- Autonomous rewriting of arbitrary source code or verifier logic.
- Unlimited graph growth, unconstrained recursive self-modification, or distributed execution.
- Claims of human-like introspection or direct extraction of internal LLM algorithms.
- A universal graph ontology that must fit every scientific or engineering discipline.
- A claim that a graph-based representation is intrinsically superior to a tree, a DAG, or a simple workflow.
- Production financial advice, unsupervised business decisions, or autonomous deployment of unverified methods.

### 2.3 Assumptions

The system has a stated scope, explicit resource limits, a finite set of allowed operations, and at least one way to assess candidate outcomes. An LLM may propose graph edits and questions, but its self-assessment alone is not accepted as proof. When ground truth is unavailable, evidence status remains provisional and the system must preserve uncertainty.

## 3. Four Distinct Structures: Do Not Confuse Graph, Path, Episode, and Pattern

The research architecture requires four separately managed objects.

| Object | Meaning | Mutation rule | Research use |
|---|---|---|---|
| **Method Graph** | Currently admissible methods, dependencies, alternatives, and composition edges | Versioned, controlled edits | What the system *can* do next |
| **Calling Path** | Actual ordered/partially ordered sequence of executed method calls | Append events; no rewriting of past calls | What the system *did* |
| **Method Episode** | Calling Path plus problem state, evidence, decisions, failures, costs, and outcomes | Append-only provenance; corrections as new events | Why a trajectory appeared to succeed or fail |
| **Method Pattern** | Abstracted, conditionally reusable strategy extracted from episodes | Candidate → validated → promoted / deprecated | What may transfer to future tasks |

The Method Graph may contain cycles or contingent re-entry edges, but **the executed history is recorded as an acyclic, time-ordered event structure**. A cycle in the active graph never authorizes an infinite execution loop. This distinction allows an agent to revisit a method without erasing the evidence of earlier attempts.

### 3.1 A compact formalization

Let the current session be

$$
X_t=(P_t,S_t,G_t,C_t,E_t,H_t,B_t),
$$

where:

- $P_t$: problem definition, goals, and constraints;
- $S_t$: current problem state;
- $G_t$: active typed Method Graph;
- $C_t$: versioned Control Plane and scoring policy;
- $E_t$: evidence ledger with provenance and verification status;
- $H_t$: append-only execution and decision history;
- $B_t$: remaining time, computation, risk, and intervention budgets.

A candidate graph edit $\delta_t$ is proposed under the current residual $R_t$:

$$
(G_{t+1},S_{t+1})=\mathrm{Apply}(G_t,S_t,\delta_t)
$$

only if eligibility checks, resource constraints, and applicable verification gates are satisfied. *Proposing* an edit and *promoting* an edit are separate events. In a high-risk setting, promotion can require human approval.

## 4. Method Graph Schema and Edge Semantics

A Method Graph is not merely a diagram. Its edges must have operational meaning.

### 4.1 Minimal node contract

A `MethodUnit` should declare:

```yaml
method_id: generate_counterexample
version: 0.1.0
kind: hypothesis_operation
input_schema: [problem_state, hypothesis, evidence_refs]
output_schema: [counterexample_candidates]
preconditions: [hypothesis_is_explicit]
side_effects: []
resource_cost_model: estimated_tokens_and_time
verification_requirement: external_check_before_rejection
rollback_support: not_required_for_pure_generation
```

### 4.2 Typed edges

- **Data edge:** passes typed output into a compatible input.
- **Control edge:** determines which operation is eligible after a state transition.
- **Evidence edge:** binds a claim or edit to supporting and challenging evidence.
- **Alternative edge:** represents mutually exclusive or competing procedures.
- **Recovery edge:** points to a permissible rollback or fallback method.
- **Composition edge:** declares a valid multi-method interface, not merely adjacency.
- **Abstraction edge:** links an episode subpath to a candidate reusable pattern.

Unspecified edge semantics should be rejected by the minimal runtime, not silently interpreted as executable control flow.

### 4.3 Semantic compatibility

Composition requires more than matching JSON field names. The graph should check units, time validity, preconditions, confidence semantics, side effects, authority boundaries, and failure behavior. For example, a method returning an *unverified objection* must not be connected directly to an operation that *irreversibly rejects a hypothesis*.

## 5. Servo-Branching: Closed-Loop Growth Under Residual Feedback

**Servo-branching** is the proposed mechanism for deciding when a method graph should change. It uses observed residuals and verified feedback to regulate branching behavior.

The core loop is:

1. Observe a consequential residual or uncertainty.
2. Diagnose whether the current graph can address it.
3. Generate candidate actions: deepen, branch, compose, reframe, test, pause, prune, or stop.
4. Estimate expected decision value, information gain, cost, and risk.
5. Select a bounded action under the current Control Plane.
6. Execute or test; obtain evidence from an appropriate verifier.
7. Update graph version, branch ledger, and Method Episode.
8. Reassess the residual and stop or repeat.

This is a *servo* only insofar as the feedback actually affects later action selection. Repeating a fixed prompt with different wording is not sufficient.

### 5.1 Illustrative selection criterion

For candidate action $a$, a heuristic utility may be written as:

$$
U(a\mid X_t)=w_1\,\widehat{\Delta V}(a)
+w_2\,\widehat{IG}(a)
-w_3\,\widehat{Cost}(a)
-w_4\,\widehat{Risk}(a)
-w_5\,\widehat{Complexity}(a).
$$

Here $\widehat{\Delta V}$ is estimated downstream decision improvement, $\widehat{IG}$ is expected information gain, and the remaining terms penalize resource use, safety risk, and structural expansion. The estimates are *uncertain predictions*, not measured gains. Their weights and meanings must be declared before evaluation and must not be altered opportunistically to declare success.

For tasks where information gain cannot be quantified, ordinal scoring with explicit evidence and uncertainty intervals is preferable to fabricated numerical precision.

### 5.2 Residual classes and plausible actions

| Residual class | Example | Candidate action |
|---|---|---|
| Missing information | Unknown payment cardinality | Ask discriminating question |
| Contradictory evidence | Two sources disagree | Branch by source hypothesis; verify |
| Representation loss | Aggregate count hides composition | Split or augment representation |
| Method failure | Search repeatedly stalls | Substitute method; rollback |
| Unmodeled condition | New business constraint | Reframe scope; add branch |
| Redundant exploration | Two branches duplicate tests | Merge or suspend |
| Excess complexity | Graph grows without gains | Compress, prune, or stop |

The table is a proposal for experimental policies, not a universal decision rule.

## 6. Growth Operators: What Is Allowed to Change?

A minimal operator set should be explicit, reversible where feasible, and easy to log.

### 6.1 `ADD_METHOD`

Introduce a Method Unit with a typed contract, eligibility conditions, and provenance. The new unit remains a candidate until its required checks pass.

### 6.2 `BRANCH`

Create an alternative method or hypothesis route from a specific state. Branches share immutable prior evidence but maintain separate assumptions and budgets.

### 6.3 `SPLIT`

Divide an overbroad method into narrower procedures—for example, separating *generate counterexample* from *verify counterexample* to prevent authority confusion.

### 6.4 `COMPOSE`

Connect two or more compatible methods into a bounded composite. Composition must specify ordering, input/output mapping, failure handling, and the evidence required to judge the composite.

### 6.5 `SUBSTITUTE`

Replace an underperforming operation while retaining the old version for replay and comparison. The replacement must be evaluated against the original under matched conditions.

### 6.6 `MERGE`

Consolidate redundant branches only when their preconditions, outputs, evidence obligations, and failure semantics are equivalent for the declared scope. Superficial textual similarity is not sufficient.

### 6.7 `SUSPEND` and `PRUNE`

Suspend an unpromising branch without deleting its history. Prune only from the *active graph* and retain the historical record, evidence, and reason. An unresolved branch should not be labeled false merely because its priority is low.

### 6.8 `ROLLBACK`

Restore a prior validated graph/state checkpoint when a candidate edit violates an invariant or reduces independently measured performance. Any irreversible external action must be explicitly declared and cannot be undone by graph rollback alone.

### 6.9 `ABSTRACT_PATTERN`

Extract a repeated subpath into a candidate Method Pattern with context, decision rule, evidence requirement, failure boundary, and version. Promotion requires tests on tasks not used to create the pattern.

## 7. Servo-Branching Across Growth Phases

The phrase *growth-phase servo-branching* suggests that branch policy should depend on the maturity of the current investigation.

| Phase | Dominant objective | Typical branch policy | Failure to avoid |
|---|---|---|---|
| **Explore** | Discover plausible explanations and missing dimensions | Permit diverse, low-cost branches | Premature convergence |
| **Discriminate** | Separate competing hypotheses | Prioritize high-information tests | Endless brainstorming |
| **Converge** | Stabilize a decision under evidence | Tighten evidence gates and budgets | Overfitting to objections |
| **Consolidate** | Compress successful/failed paths into candidate patterns | Compare, abstract, validate | Mistaking recollection for learning |
| **Transfer** | Test patterns on unseen tasks | Reopen branches on boundary failure | Unjustified generalization |

A phase is a **control-state hypothesis**, not a mandatory universal lifecycle. The system may return from Converge to Explore when a new residual invalidates the previous framing. Transitions must be justified by observable events, not solely by an LLM declaration that it has 'finished exploring.'

## 8. Branch Ledger and Budgeted Search

Every branch requires a ledger entry:

```json
{
  "branch_id": "br-017",
  "parent_branch_id": "br-009",
  "created_from_residual": "R-004",
  "hypothesis": "A single order may have multiple payment attempts",
  "graph_version": "g-12",
  "status": "active",
  "evidence_refs": ["ev-103"],
  "unresolved_checks": ["confirm partial-payment requirement"],
  "budget": {"question_limit": 2, "tool_calls": 3},
  "last_decision": "branch_to_discriminate",
  "pruning_reason": null
}
```

The ledger should distinguish **active**, **paused**, **rejected by verified evidence**, **superseded**, **validated**, and **budget-exhausted**. A budget-exhausted branch is *not* a disproven branch.

### 8.1 Bounded growth invariants

A prototype should impose configurable limits on active nodes, branch depth, total executed calls, token/tool budget, wall-clock time, and repeated visits to equivalent states. If a limit is reached, the controller must stop, compress, request human intervention, or preserve unresolved work for later—not silently bypass the limit.

### 8.2 Loop prevention

Represent an execution state fingerprint from the relevant problem state, graph version, unresolved residual set, and evidence version. Detect repeated transitions without meaningful evidence or state change. A repeated loop may be allowed only with an explicit decreasing budget or progress measure. Finite termination must be guaranteed for the bounded prototype.

## 9. Composition: From Individual Ingredients to Reusable Prescriptions

A central motivation for DGML-IFL is the shift from isolated algorithms to **composable method prescriptions**. The following example is intentionally simple:

```text
Identify residual
    → Generate hypotheses
    → Select discriminating question
    → Obtain evidence
    → Verify evidence
    → Update localization
    → Decide: revise / branch / stop
```

A different task may need a composition such as:

```text
Detect representation loss
    → Construct paired counterexample
    → Evaluate alternative representation
    → Measure incremental utility
    → Promote or reject representation change
```

The value of composition lies in the *conditional choice and interfaces*, not in placing many method names on a chart. A composite is not automatically reusable: it must state applicability, assumptions, evidence dependencies, and negative-transfer risks.

### 9.1 Composite Method Contract

```yaml
pattern_id: falsify_then_relocalize
inputs: [problem_state, explicit_hypothesis, evidence_ledger]
steps:
  - generate_counterexample_candidates
  - choose_discriminating_test
  - verify_result
  - update_localization
outputs: [updated_problem_state, evidence_update, next_action]
required_gates:
  - no_verified_rejection_from_llm_text_alone
  - preserve_unresolved_hypotheses
  - bounded_execution
transfer_boundary: tasks_with_testable_hypotheses
status: candidate_unvalidated
```

## 10. Example A: PRD/ERD Meeting as a Growing Method Graph

**Scope:** design order–payment relationships for a transaction service. The initial proposal assumes one order has one payment record.

**Initial graph:** `read requirements → propose entities → review cardinality → finalize ERD`.

**Residual:** the requirements do not specify whether payment attempts, partial payments, and refunds are distinct entities.

**Servo-branching episode:**

1. The LLM proposes a discriminating question: *Can one order have multiple payment attempts or partial settlements?*
2. A domain owner answers that retries and partial refunds are required. This answer is recorded as source-attributed evidence; it is not invented by the LLM.
3. The controller creates two branches: one models payment attempts separately; another models payment and refund events separately.
4. Each branch generates an ERD candidate and checks cardinality, idempotency, and reconciliation requirements.
5. A verifier evaluates both against an agreed acceptance checklist.
6. The accepted composition becomes a candidate pattern for future commerce-related ERD reviews.

**What changed?** Not just the ERD answer: the *review method graph* acquired a reusable conditional branch for payment lifecycle uncertainty.

**What remains unproven?** Whether the acquired pattern improves review performance on independent ERD tasks, compared with a fixed checklist and equal-budget LLM review.

## 11. Example B: Patterns Counting and Representation Growth

**Scope:** study whether a coarse aggregate representation loses decision-relevant information in a controlled card-sequence environment.

**Initial method:** compute a summary count and evaluate a decision rule.

**Residual:** two states with the same summary may have different conditional outcome distributions. This is a testable possibility, not an assumption that richer patterns always help.

**Graph evolution:**

1. Branch into `test coarse representation sufficiency` and `construct paired-state counterexample`.
2. If a valid paired counterexample exists, add a candidate representation-refinement method.
3. Compare coarse counts, composition features, and sequence-pattern features under matched compute and information budgets.
4. Validate incremental predictive or decision utility on held-out simulations.
5. Prune unnecessary feature families; retain negative results and the circumstances in which richer representations do not help.

The graph should be able to **grow and contract**. If additional patterns offer no out-of-sample improvement after costs, the correct learned action may be to preserve the simpler method.

The purpose is method discovery and representation sufficiency, not a claim of profitable gambling strategy.

## 12. Example C: Investment Model Falsification

**Scope:** evaluate whether iterative challenge and method-graph adaptation improve a research workflow for model development. This is a methodological case, not a recommendation to trade.

An initial valuation-and-growth model may encounter residuals involving value traps, macro regimes, priced-in expectations, data leakage, transaction costs, and regime instability.

The servo controller should **not** add a feature for every plausible objection. Instead it should branch to tests that distinguish competing explanations, require point-in-time data, and reserve untouched holdout periods for final assessment. A proposed branch may be:

```text
Observed underperformance
  ├─ Test data leakage / survivorship bias
  ├─ Test regime dependence
  ├─ Test implementation costs
  └─ Test whether feature expansion adds held-out value
```

Branches that merely improve in-sample fit should not be promoted. Repeated model selection against the same holdout contaminates that holdout; final claims require a genuinely untouched evaluation set or a carefully specified nested temporal design. The benchmark must include fixed models, fixed checklists, and equal-budget iterative LLM baselines.

The key research outcome is **whether the graph-editing strategy transfers**, not whether one retrospectively tuned portfolio happens to outperform a benchmark.

## 13. Graph Compression, Consolidation, and Forgetting Without Erasure

Unbounded accumulation would turn a growing graph into an expensive archive of near-duplicates. Consolidation should therefore operate on two separate stores:

- **Historical Episode Store:** append-only provenance, including failed and rejected branches.
- **Active Method Store:** compact, versioned set of currently useful Method Units and candidate/promoted patterns.

A proposed compression process:

1. Identify recurring subpaths with similar preconditions and outcomes.
2. Check whether their evidence obligations and side effects are semantically compatible.
3. Abstract a candidate pattern with a precise applicability boundary.
4. Compare the compressed pattern with the uncompressed path on held-out tasks.
5. Promote only if performance, cost, and safety criteria are met.
6. Preserve links back to source episodes and the prior graph version.

A smaller graph is not automatically better; compression must not erase meaningful alternatives or conceal contradictory evidence.

## 14. A Minimal Engineering Architecture

The first prototype can use a single LLM, a small Python runtime, JSONL for append-only events, and SQLite for indexing. No vector database, distributed graph engine, or autonomous source-code rewriting is required.

### 14.1 Components

1. **Problem State Store:** scope, goals, constraints, current residuals.
2. **Method Registry:** 3–5 typed Method Units with explicit preconditions.
3. **Graph Manager:** versioned nodes, edges, candidate edits, and rollback checkpoints.
4. **Servo Controller:** bounded action selection and branch ledger.
5. **Evidence Verifier:** source-specific checks; may require a human or deterministic tool.
6. **Episode Logger:** immutable event sequence and method-path references.
7. **Evaluation Harness:** fixed baselines, held-out tasks, matched budgets.

The seven conceptual components may be implemented in one process and a handful of modules. Architectural separations are logical contracts, not a demand for microservices.

### 14.2 Minimal method set

`localize_residual`, `generate_counterexample`, `design_discriminating_test`, `verify_evidence`, `update_or_branch`, and `stop_or_rollback` are sufficient for an initial RIFL experiment. Some can be merged for implementation convenience provided their evidence and authority boundaries remain explicit.

### 14.3 Reference pseudocode

```python
def run_session(problem, graph, policy, budget, verifier, log):
    state = initialize(problem, graph, policy, budget)
    while state.budget.remaining() and not state.is_terminal:
        residual = select_residual(state)
        proposals = propose_actions(residual, state.graph, state.evidence)
        eligible = [a for a in proposals if contracts_pass(a, state)]
        action = choose_bounded_action(eligible, state.policy, state.budget)
        if action is None:
            log.append("stop", reason="no_admissible_action")
            break
        log.append("action_proposed", action=action, state_ref=state.id)
        result = execute_in_sandbox(action, state)
        verdict = verifier.check(result, action, state)
        log.append("action_evaluated", verdict=verdict, evidence=verdict.refs)
        state = apply_governed_transition(state, action, verdict)
        log.append("state_transition", state_ref=state.id,
                   graph_version=state.graph.version)
    return state, log
```

The pseudocode omits exception handling and storage transactions. A real implementation must ensure atomic graph version changes, durable event logging, and explicit handling of verifier failure.

## 15. Evidence Gates and Governance Invariants

A growing graph should never become its own unquestioned judge. The following are proposed invariants for the prototype:

1. **Scope authority:** graph edits cannot silently rewrite user goals or acceptance criteria.
2. **Evidence provenance:** each consequential claim retains source and verification status.
3. **No false promotion:** LLM-generated objections are candidates, not verified counterexamples.
4. **Immutable history:** graph pruning cannot delete prior Calling Path events.
5. **Bounded execution:** every loop has explicit resource and termination conditions.
6. **Typed composition:** incompatible inputs, outputs, units, or authority levels are rejected.
7. **Independent evaluation:** policy changes cannot alter the held-out evaluator used to judge them.
8. **Versioned rollback:** every promoted graph mutation has a recoverable prior state where feasible.
9. **Explicit leftover:** unresolved hypotheses and evidence gaps remain visible.
10. **Privacy and access control:** episodes and relay artifacts do not leak confidential meeting or market data.

These constraints are especially important when EXT-002 is combined with EXT-001's evolving Control Planes and Scoring Trees. The controller may learn, but it must not gain unilateral authority to redefine what counts as success.

## 16. Method Episodes as Training Data for Branching Policies

A graph edit is a candidate *action*. An Episode is a record of *what happened after that action*. To learn branching strategies, the system needs both positive and negative examples, including abandoned branches and expensive dead ends.

### 16.1 Minimum branch-event record

```json
{
  "episode_id": "ep-042",
  "event_id": "evt-011",
  "graph_before": "g-12",
  "graph_after": "g-13-candidate",
  "residual_id": "R-004",
  "action": "BRANCH",
  "reason": "unresolved payment cardinality",
  "predicted_value": {"decision_impact": "high", "confidence": "uncalibrated"},
  "verification": {"status": "pending", "evidence_refs": []},
  "observed_outcome": null,
  "resource_cost": {"tool_calls": 1},
  "policy_version": "cp-02",
  "promotion_status": "candidate"
}
```

Once verification occurs, append a new verdict event rather than overwriting the earlier uncertainty. A later learner can compare predicted and observed utility, learn when branching is beneficial, and detect cases where the same policy repeatedly overexplores.

### 16.2 What is the learning target?

Not simply `branch = good`. The target is a conditional policy such as:

> When a high-impact design decision depends on an unresolved cardinality assumption, first ask a discriminating lifecycle question; branch into alternative schema designs only if the answer leaves more than one viable interpretation.

Such a policy can be tested on new ERD problems. It should not be transferred to a market-model task without rechecking its assumptions and verification method.

## 17. Research Hypotheses

The following are **unverified** and should be registered before experiments:

- **H-GMG-01 — Residual-directed growth:** a bounded growing graph resolves more consequential residuals per unit cost than a fixed workflow on tasks requiring adaptive method selection.
- **H-GMG-02 — Servo-branching:** evidence-feedback branching outperforms fixed-depth or fixed-width branching under matched budgets.
- **H-GMG-03 — Semantic composition:** typed, contract-checked compositions have fewer invalid transitions than unconstrained LLM-proposed chains.
- **H-GMG-04 — Historical separation:** preserving an immutable Episode history while pruning the active graph improves reproducibility without requiring unbounded active complexity.
- **H-GMG-05 — Learned branch policy:** policies trained on earlier episodes improve branch choice on held-out tasks compared with memoryless RIFL.
- **H-GMG-06 — Compression:** evidence-gated method-pattern compression reduces execution cost without materially reducing held-out task performance.
- **H-GMG-07 — Negative transfer detection:** explicit applicability boundaries reduce performance degradation when a learned method is applied to a new domain.

A failed hypothesis is a legitimate research result and should be preserved in the claims registry.

## 18. Experimental Program and Baselines

### 18.1 Baseline systems

| ID | System | Purpose |
|---|---|---|
| B0 | Fixed deterministic workflow | Establish a simple reproducible baseline |
| B1 | LLM free-form iterative prompting | Measure gains from generic dialogue alone |
| B2 | Fixed RIFL loop, no graph edits | Isolate RIFL from growth |
| B3 | Bounded graph growth, fixed branch policy | Isolate graph expressiveness |
| B4 | Servo-branching, no persistent memory | Isolate feedback-driven branch selection |
| B5 | Servo-branching + Episode Memory | Test persistence benefits |
| B6 | Servo-branching + validated Method Patterns | Test cross-task method learning |

All LLM variants should use the same base model and comparable tool access. Match or explicitly account for token, tool, latency, and human-intervention budgets. Report results both at equal budget and as performance–cost curves.

### 18.2 Task suites

**Suite A — Structured engineering review:** synthetic PRD/ERD cases with hidden but independently specified requirement defects. Measure detection, valid correction, false alarms, and time to decision.

**Suite B — Representation sufficiency:** controlled environments where information lost by aggregation can be quantified. Measure whether graph growth adds held-out decision value.

**Suite C — Method transfer:** hold out families of tasks that share abstract method requirements but differ in surface vocabulary. Measure whether saved patterns improve the next task without leaking solutions.

**Suite D — Controlled model research:** simulated nonstationary prediction environments, then optional point-in-time historical studies. Measure leakage resistance, generalization, and search cost; do not equate a backtest gain with deployable financial advantage.

### 18.3 Metrics

- **Validated residual resolution rate:** consequential residuals resolved with adequate evidence divided by evaluated residuals.
- **Decision improvement:** task-specific correctness or utility measured by an independent evaluator.
- **Branch efficiency:** validated improvements per branch, per tool call, and per unit cost.
- **Graph complexity:** active nodes, edges, depth, and duplicate-branch rate.
- **Invalid transition rate:** type, evidence, scope, or governance violations.
- **Revisit/loop rate:** repeated equivalent states without meaningful progress.
- **Transfer gain:** held-out task improvement attributable to learned branching/pattern memory.
- **Calibration:** correspondence between predicted branch value and observed outcome.
- **Intervention burden:** number and duration of human clarifications and approvals.

No single scalar metric should conceal important safety or reproducibility failures.

## 19. Conformance Tests for a Minimal Prototype

A candidate implementation should pass at least the following tests before empirical comparison.

| Test | Required behavior |
|---|---|
| GMG-C01 | Reject node with missing method ID or version |
| GMG-C02 | Reject edge with unknown semantic type |
| GMG-C03 | Reject composition with incompatible typed I/O |
| GMG-C04 | Block irreversible action without declared authority |
| GMG-C05 | Preserve history when an active branch is pruned |
| GMG-C06 | Distinguish paused from evidence-rejected branches |
| GMG-C07 | Refuse verified-hypothesis rejection based only on LLM assertion |
| GMG-C08 | Record residual ID and reason for every growth proposal |
| GMG-C09 | Enforce branch-count and execution-budget limits |
| GMG-C10 | Detect repeated state loops without progress |
| GMG-C11 | Preserve previous graph version for rollback |
| GMG-C12 | Log proposed, tested, rejected, and promoted edits distinctly |
| GMG-C13 | Prevent candidate graph edit from modifying held-out evaluator |
| GMG-C14 | Reject graph edit that silently changes problem scope |
| GMG-C15 | Maintain evidence provenance across branch merges |
| GMG-C16 | Keep unresolved residuals visible after termination |
| GMG-C17 | Reproduce a Calling Path from its event log and version refs |
| GMG-C18 | Require held-out evidence before promoting a Method Pattern |
| GMG-C19 | Detect and record failed or negative-transfer applications |
| GMG-C20 | Apply privacy redaction before cross-subject relay |
| GMG-C21 | Recover consistently from verifier timeout or failure |
| GMG-C22 | Reject non-terminating recursive method definitions |
| GMG-C23 | Report cost and performance of graph growth separately |
| GMG-C24 | Re-run a fixed baseline under the same task and budget |

These tests specify intended behavior; their inclusion does not imply that a reference implementation currently exists.

## 20. Threats to Validity and Failure Modes

### 20.1 More graph is not more intelligence

A larger graph can merely enumerate redundant possibilities. Report both utility and complexity; require ablation studies showing that graph edits cause improvement.

### 20.2 Confirmation by the same LLM

A generator that also judges its own branch may systematically favor its preferred explanations. Use independent tools, human-labeled outcomes, deterministic checks, or separated evaluation protocols where feasible.

### 20.3 Premature pruning

A branch can be low-priority because evidence is missing, not because it is false. Preserve its unresolved status and permit reopening when new evidence appears.

### 20.4 Search overfitting

Repeated adaptation to the same benchmark or market period can make a policy appear to learn. Reserve untouched test families and report the number of attempted policy variants.

### 20.5 Semantic drift

Method names may remain stable while assumptions, units, and evidence semantics change. Version the full contract and require compatibility checks on reuse.

### 20.6 Self-referential governance

If the graph-editing policy can also change its own evaluation criteria, measured progress becomes untrustworthy. Keep independent validators and governance invariants outside the candidate mutation scope.

### 20.7 Hidden cost of coordination

Composing methods may add latency, handoffs, and failure points. Compare with simpler monolithic or fixed workflows, not only with weak baselines.

### 20.8 Domain-specific evidence limits

Engineering requirements, mathematical counterexamples, and financial forecasts have different verification standards. A shared interface must not imply identical confidence semantics.

## 21. Relationship to the DGML-IFL Research Program

- **DGML-IFL-001** provides the research vision and scope; this extension explores one architectural dimension rather than expanding the MVP mandate.
- **DGML-IFL-002** defines dynamic, growing, compositional, iterative, and consolidating method learning; this document operationalizes graph growth and branching.
- **DGML-IFL-003** motivates the LLM–SI implicit–explicit bridge; LLMs propose candidate edits while SI structures govern evidence and traceability.
- **DGML-IFL-004** defines the RIFL loop; servo-branching uses residual feedback to choose the next operation.
- **DGML-IFL-005** defines Method Graph, Calling Path, Episode, and Pattern; this extension preserves those distinctions.
- **DGML-IFL-006** specifies the lightweight engineering and relay roadmap; EXT-002 belongs after the minimal RIFL loop and Episode logging have been validated.
- **SPEC-001** provides kernel contracts; **SPEC-002** specifies RIFL question protocol; **SPEC-003** governs episode evidence and pattern promotion.
- **EXT-001** governs evolving Control Planes and Scoring Trees; EXT-002 governs evolving method topology. Their evolution mechanisms must not jointly bypass independent evaluation.

**SIF** offers the broader integration context; **CDE** motivates state/delta evolution and constrained branching; **AQSI** relates to autonomous generation of discriminating questions; **OCSRE** offers object-centric representation and computation interfaces; **UIERU** provides a longer-term relay perspective. These are research connections, not claims that all systems have already been integrated or validated.

## 22. Relay Interfaces and Handoff Package

A future implementation team should be able to receive a small package containing:

```text
relay-package/
  README.md
  method-registry.json
  method-graph.schema.json
  graph-versions.jsonl
  branch-ledger.jsonl
  method-episodes.jsonl
  evidence-ledger.jsonl
  policy-versions.json
  conformance-results.json
  experiment-manifest.yaml
  baseline-results.csv
  unresolved-residuals.md
  claims-and-evidence.md
```

The package should document input task families, versioned contracts, evidence provenance, verification procedures, measured costs, known failures, and explicit limits on reuse. If private data are involved, provide synthetic or redacted examples with a clear account of what was removed.

### 22.1 Minimal next implementation step

Before building a full graph runtime, implement **one branch ledger and two graph-edit operators (`BRANCH` and `PRUNE`)** inside a PRD/ERD RIFL experiment. Record the reason for each edit and whether it improved independently checked decisions. Add `COMPOSE` only after the simpler system demonstrates useful, reproducible behavior.

### 22.2 Open research questions

1. Which residual features most reliably predict that branching will be useful?
2. Can branch value be calibrated across different task families?
3. When does a tree suffice, and when do graph merges or cross-links add measurable value?
4. How should evidence dependencies be preserved when branches are merged?
5. Can a system learn a stopping policy without optimizing against a flawed evaluator?
6. What constitutes a transferable branching *method*, rather than a memorized domain checklist?
7. How should failed paths be compressed without losing useful negative evidence?
8. What is the minimum graph complexity at which composition yields measurable benefit?
9. How can independent validators remain effective when the graph and its Control Plane co-evolve?
10. Under what conditions does servo-branching outperform a strong fixed workflow with the same budget?

## 23. Claims, Evidence Status, and Research Boundaries

| Claim | Status | Required evidence |
|---|---|---|
| A typed growing graph can represent alternative and compositional method paths | Architectural proposal | Executable schema and conformance tests |
| Residual feedback can regulate graph growth | Testable hypothesis | Controlled servo-vs-fixed branching experiment |
| Episode memory can improve later branch decisions | Testable hypothesis | Held-out transfer gain over memoryless baseline |
| Graph compression can preserve value at lower cost | Testable hypothesis | Matched-budget ablation with independent evaluator |
| LLM-generated branches can be governed by SI evidence contracts | Engineering hypothesis | Reliable provenance, verifier separation, failure tests |
| The framework already constitutes autonomous general method learning | **Not claimed** | Would require much broader reproducible evidence |

The novelty claimed here is a **research synthesis and a proposed, testable organization of mechanisms**. Similar ideas exist in program synthesis, planning, adaptive search, workflow orchestration, causal experimentation, and meta-learning. A future related-work review must compare these bodies of work directly before asserting originality or performance superiority.

## Conclusion

A Growing Method Graph should be understood as an **evidence-governed, versioned workspace for method evolution**, not as a license for unlimited complexity. Servo-branching supplies a concrete hypothesis for controlling growth: observe a consequential residual, propose the smallest useful structural change, test it, retain the path, and revise the policy only when independent evidence warrants doing so.

The decisive research question is not whether an LLM can draw an elaborate method graph. It is whether a bounded system can learn **which branch to create, which method to compose, which path to retire, and when to stop**—then demonstrate that this learned behavior improves subsequent tasks.

**Research principle:** *Grow where the residual justifies it. Compose only with semantic contracts. Prune active complexity without erasing history. Promote learned paths only after independent validation. Relay methods together with their boundaries.*

---

## Appendix A — Proposed Graph-Edit Event Schema

```json
{
  "event_type": "graph_edit_proposed",
  "event_id": "evt-102",
  "session_id": "session-008",
  "timestamp": "2026-11-19T12:00:00Z",
  "problem_state_ref": "state-022",
  "graph_version_before": "g-12",
  "candidate_graph_version": "g-13-candidate",
  "operator": "COMPOSE",
  "targets": ["generate_counterexample", "verify_evidence"],
  "residual_ref": "R-004",
  "reason": "prevent unsupported hypothesis rejection",
  "preconditions_checked": true,
  "evidence_refs": [],
  "policy_version": "cp-02",
  "status": "proposed",
  "verifier_ref": null,
  "rollback_to": "g-12"
}
```

The timestamp is illustrative. A real event must use the actual execution time and a stable event identifier. Subsequent `graph_edit_tested`, `graph_edit_promoted`, or `graph_edit_rejected` events should refer back to the proposal rather than overwrite it.

## Appendix B — Prototype Acceptance Checklist

- [ ] The graph is typed, versioned, and reconstructable.
- [ ] Every branch has a residual reference and an explicit budget.
- [ ] The system distinguishes candidate objections from verified evidence.
- [ ] Pruning preserves historical Episode records.
- [ ] Branching, rollback, and stopping are bounded.
- [ ] Graph edits cannot rewrite evaluation criteria.
- [ ] Fixed-workflow and memoryless RIFL baselines are implemented.
- [ ] Held-out tasks are not used to tune promoted patterns.
- [ ] Failures, unresolved residuals, and negative transfer are reported.
- [ ] Relay artifacts include applicability boundaries and provenance.

## Appendix C — Suggested First Experiment Card

**Title:** Does bounded servo-branching improve PRD/ERD review efficiency?  
**Task:** Review 30–60 synthetic requirement documents with independently seeded, consequential omissions and contradictions.  
**Conditions:** fixed checklist; fixed RIFL; RIFL + fixed branching; RIFL + servo-branching.  
**Controls:** same LLM, same tools, equal or reported budgets, blinded independent defect scoring.  
**Primary outcome:** verified consequential defects found per unit cost.  
**Secondary outcomes:** false positives, branch count, time to decision, unresolved residuals, intervention burden.  
**Failure condition:** servo-branching adds complexity or cost without improving independently verified outcomes.  
**Relay artifact:** task generator, seeds, frozen evaluator, policy versions, complete Episodes, and negative results.

---

*DGML-IFL · EXT-002 · v0.1.0 · Sizhe Tan & GPT-Obot · Apache-2.0*
