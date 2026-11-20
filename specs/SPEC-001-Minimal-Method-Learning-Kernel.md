# SPEC-001 — Minimal Method Learning Kernel

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (research specification; proposed, not validated)  
**Status:** Draft / Spec-First  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Related:** DGML-IFL-001–006; SPEC-002 (RIFL Question Protocol); SPEC-003 (Episode and Validation Contract)

---

## Abstract

This specification defines a **minimum interoperable kernel** for research on dynamic, growing, compositional, iterative, and consolidating method learning. The kernel is not a general autonomous agent, a self-modifying program, or proof of learning. It is a bounded controller that (1) represents a scoped problem, (2) selects a typed method operation, (3) obtains an observable result and evidence, (4) updates a versioned problem state, and (5) preserves a reproducible decision path for later evaluation. The first intended implementation is a Residual-Driven Iterative Falsification and Localization (RIFL) playground for scoped PRD/ERD engineering meetings. The same contract should permit controlled experiments on method discovery and investment-model falsification without claiming domain-specific success.

**Normative vocabulary:** **MUST**, **MUST NOT**, **SHOULD**, **MAY** indicate proposed conformance requirements. They do not imply a deployed implementation exists. Every example is illustrative unless explicitly identified as empirical evidence.

---

![Fig-001: DGML-IFL Grand Architecture](../figures/Fig-001-DGML-IFL-Grand-Architecture.png)

*Proposed layered DGML-IFL architecture connecting execution, bounded RIFL cycles, method memory and evolution, and Collective Relay/service interfaces.*

---

![Fig-002: Dynamic Growth, Composition and Iteration](../figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

*Conceptual cycle for residual-guided method growth, composition, challenge, branching, pruning, and consolidation.*

---

## 1. Purpose, Scope, and Non-Goals

### 1.1 Purpose

SPEC-001 fixes the smallest executable boundary between *problem-solving* and *method learning*. It aims to make individual method operations explicit and testable while allowing their selection and composition to change over time. Its fundamental unit of evidence is an observable **Method Episode**, not a post-hoc narrative of an LLM's private reasoning.

### 1.2 In scope for v0.1.0

- One bounded problem and explicit decision target at a time.
- Typed Method Units and a small Method Registry.
- A controller that selects one next operation, subject to budget and authorization.
- A versioned Problem State with residuals, hypotheses, accepted facts, and evidence references.
- Human, deterministic tool, or LLM-based candidate generation, clearly attributed.
- Evidence-aware state transitions, branching and reversible *active-state* decisions.
- Append-only event history, Method Episodes, and candidate Method Patterns.
- Measurable baselines, conformance checks, failure reporting, and stop conditions.

### 1.3 Explicit non-goals

The first kernel does **not** require parameter updates to the LLM, unrestricted autonomous code rewriting, recursive self-modification, distributed multi-agent infrastructure, a vector database, a general knowledge graph, or live trading. It does not assume that a generated counterexample is true or that an LLM's stated explanation exposes its internal computation. Cross-task method improvement remains an experimental claim, not a property conferred by logging.

## 2. Core Model and Terminology

Let the working state at iteration *t* be:

$$
X_t = (P_t, S_t, M_t, E_t, H_t)
$$

where **P** is the scoped problem definition, **S** the decision state, **M** the available method configuration/registry, **E** the evidence ledger, and **H** the immutable event history. The controller chooses a method operation $a_t$, observes an outcome $o_t$, and proposes a transition:

$$
(X_t, a_t, o_t) \rightarrow X_{t+1}
$$

The transition is committed only after contract checks and, when required, human authorization. Changes to the problem scope or decision target are explicit versioned events, never silent prompt drift.

| Object | Definition | Distinguishing property |
|---|---|---|
| **Method Unit** | Typed, bounded operation with applicability and evidence requirements | Describes a possible action, not a learned result |
| **Method Registry** | Versioned catalog of Method Units | May change only through governed updates |
| **Method Graph** | Permitted connections/compositions of units | Describes possible execution routes |
| **Calling Path** | Actual ordered sequence of chosen actions and branches | Records what occurred, including failures |
| **Method Episode** | Calling Path plus state, evidence, outcomes, cost, and provenance | Auditable situated experience |
| **Method Pattern** | Candidate reusable policy abstracted from episodes | Requires independent validation before promotion |
| **Residual** | Relevant unresolved discrepancy, uncertainty, failure, or missing constraint | Must be tied to scope and decision impact |

The distinction between **graph**, **path**, **episode**, and **pattern** is mandatory in logs and reports. A transcript is not a substitute for an episode.

## 3. Minimal Components and Ownership

The reference kernel consists of six small components. An implementation MAY combine them in one process; their responsibilities MUST remain distinguishable.

| Component | Responsibility | Required output |
|---|---|---|
| **Problem Store** | Hold versioned problem, constraints, accepted facts, residuals | `ProblemState` |
| **Localizer / Selector** | Identify actionable residuals, rank candidate next actions | `SelectionDecision` |
| **Method Registry / Composer** | Check applicability and typed input/output compatibility | `MethodUnit` and optional `CompositionPlan` |
| **Executor / Evidence Adapter** | Run or request operation; distinguish proposal from observation | `ExecutionResult` + evidence references |
| **State Adapter / Controller** | Validate transition, branch, defer, rollback, stop | `StateTransition` |
| **Episode Memory / Validator** | Append events, validate evidence and candidate patterns | `MethodEpisode` and validation reports |

**Control separation:** Execution control may select registered actions; evolution control alone may approve changes to the registry, priority policy, or graph. A single LLM-generated statement MUST NOT both propose and independently certify a consequential change.

## 4. Canonical Contracts

All IDs are stable, opaque strings within a run. Every persisted record MUST include `schema_version` and a creation timestamp or an equivalent monotonic event sequence. Times SHOULD use UTC ISO-8601; order MUST be unambiguous. JSON below is illustrative; implementations SHOULD publish machine-validating JSON Schema separately.

### 4.1 ProblemState/v1

```json
{
  "schema_version": "ProblemState/v1",
  "problem_id": "erd-order-payment-001",
  "state_version": 1,
  "scope": "Define order-to-payment cardinality for checkout",
  "decision_target": "Choose relationship and constraints",
  "constraints": ["Refund events must be auditable"],
  "accepted_facts": [],
  "hypotheses": [{
    "hypothesis_id": "h-001",
    "statement": "Each order has exactly one payment",
    "status": "unverified"
  }],
  "residuals": [{
    "residual_id": "r-001",
    "description": "Partial payments and retries are unspecified",
    "status": "open",
    "decision_relevance": "May change schema cardinality"
  }],
  "evidence_refs": [],
  "status": "active",
  "created_at": "2026-11-19T00:00:00Z"
}
```

**Invariants:**

1. `problem_id`, `scope`, and `decision_target` MUST be nonempty.
2. `state_version` MUST increase on every committed consequential change.
3. `accepted_facts` MUST reference verified sources, explicit authoritative requirements, or recorded human decisions; generated suggestions MUST NOT enter automatically.
4. Hypotheses and residuals MUST retain IDs across revisions; supersession MUST be recorded rather than overwritten.
5. Changing scope or decision target MUST require a `scope_change` event with justification and approval.
6. `status` MUST be one of `active`, `paused`, `decided`, `stopped`, `aborted`.

### 4.2 MethodUnit/v1

```json
{
  "schema_version": "MethodUnit/v1",
  "method_id": "select-critical-question",
  "method_version": "1.0.0",
  "purpose": "Choose one unresolved, decision-relevant question",
  "applicability": ["bounded_scope", "explicit_decision_target"],
  "input_schema": "QuestionSelectionInput/v1",
  "output_schema": "QuestionCandidate/v1",
  "executor_type": "llm_assisted",
  "cost_estimator": "token_and_verification_budget",
  "evidence_requirement": "proposed_test_or_source_reference",
  "side_effects": "none",
  "authorization": "automatic_candidate_only"
}
```

Each registered Method Unit MUST declare a version, input/output contract, applicability predicate, expected side effects, cost basis, evidence requirements, and permitted authorization level. The registry MUST reject an invocation whose input does not satisfy the declared contract. Methods that modify external systems MUST be disabled by default in the initial playground.

**Recommended starting operations (four to five):** `localize_residual`, `generate_competing_hypotheses`, `propose_discriminating_test`, `update_or_branch`, `validate_and_record`. A `rollback_active_state` operation MAY be exposed by the controller; it MUST NOT delete event history.

### 4.3 QuestionCandidate/v1

```json
{
  "schema_version": "QuestionCandidate/v1",
  "candidate_id": "q-001",
  "residual_id": "r-001",
  "hypothesis_id": "h-001",
  "question": "Can an order have multiple partial payments or retries?",
  "proposed_test": "Inspect approved requirements and payment event examples",
  "decision_impact": "Could change one-to-one to one-to-many cardinality",
  "estimated_cost": "low",
  "evidence_status": "unverified",
  "priority_rationale": "Cardinality is a foundational schema decision"
}
```

A candidate is a **proposal**, not evidence. The RIFL-specific fields, question-ranking protocol, and alternatives are further governed by SPEC-002.

### 4.4 EvidenceRecord/v1

```json
{
  "schema_version": "EvidenceRecord/v1",
  "evidence_id": "e-001",
  "claim_or_hypothesis_id": "h-001",
  "source_type": "approved_requirement",
  "source_reference": "requirements-v3#PAY-07",
  "collection_time": "2026-11-19T00:05:00Z",
  "validation_method": "human_review_of_source",
  "validation_status": "verified_counterexample",
  "scope_of_support": "A single order may have two partial payments",
  "limitations": "Does not establish all refund/retry cardinalities",
  "reviewer_or_tool": "product-owner-review"
}
```

Allowed `validation_status` values are `candidate`, `verified_counterexample`, `supported_empirical_challenge`, `refuted_challenge`, and `unresolved`. A validated counterexample MUST identify the exact claim and assumptions it contradicts. Statistical evidence MUST preserve sample, uncertainty, and methodology where relevant; it MUST NOT be treated as universal logical falsification. Repeated LLM agreement MUST NOT upgrade evidence status.

### 4.5 SelectionDecision/v1

Required fields: `selection_id`, `problem_id`, `state_version`, `candidate_ids`, `selected_candidate_id`, `selection_policy_id`, `selection_rationale`, `estimated_cost`, `alternatives_rejected`, `budget_snapshot`, and `timestamp`. Rejected candidates MUST be retained when they materially explain the Calling Path.

### 4.6 ExecutionResult/v1

Required fields: `execution_id`, `method_id`, `method_version`, `input_ref`, `output_ref`, `executor_type`, `started_at`, `completed_at`, `cost_observed`, `status`, `evidence_refs`, `errors`, and `human_intervention`. Allowed statuses: `completed`, `failed`, `deferred`, `blocked`, `cancelled`. A completed LLM response is not a verified claim.

### 4.7 StateTransition/v1

Required fields: `transition_id`, `from_version`, `to_version`, `action`, `reason`, `evidence_refs`, `approval_ref` (nullable), `changes`, `timestamp`. Allowed actions: `confirm`, `reject_with_evidence`, `revise`, `branch`, `expand_scope_with_approval`, `defer`, `rollback`, `stop`. A rejected or rolled-back branch remains visible in history.

### 4.8 Episode and Pattern boundary

A `MethodEpisode` MUST link problem and method versions, selected and rejected actions, state transitions, evidence, outcome, cost, intervention count, and stop reason. A `MethodPattern` MUST additionally state applicability, proposed action policy, known failures, provenance, independent validation tasks, and promotion status (`candidate`, `tested`, `promoted`, `deprecated`). Detailed lifecycle and schemas are reserved for SPEC-003; this document defines only the minimum interoperability boundary.

## 5. Method Selection and Composition

### 5.1 Applicability first

A Method Unit is eligible only if its input contract matches, its applicability predicates hold, its side effects are authorized, and its estimated cost fits the remaining budget. If no eligible method exists, the controller MUST pause or stop with an explicit leftover.

### 5.2 Candidate ranking

A simple experimental heuristic is:

$$
\mathrm{priority}(q)=\frac{\widehat{I}(q)\,\widehat{U}(q)\,\widehat{T}(q)}{\epsilon+\widehat{C}(q)}
$$

where $\widehat{I}$ is estimated decision impact, $\widehat{U}$ unresolved uncertainty, $\widehat{T}$ testability, and $\widehat{C}$ investigation cost. These are provisional scores, **not calibrated probabilities**. Record the component estimates and policy version. Compare against simpler additive, random, and human-selected baselines; do not hard-code the multiplicative formula as scientific truth.

### 5.3 Composition rules

A proposed composition `A → B` is valid only if `A.output_schema` is compatible with `B.input_schema`, evidence status is preserved, authorization requirements are met, and the total budget remains bounded. Composition MUST NOT silently convert `candidate` evidence to `verified_counterexample`. A graph may branch, but a Calling Path records the specific branches taken.

### 5.4 Growth, pruning, and consolidation

- **Dynamic:** select or reorder already registered methods under state-dependent conditions.
- **Growing:** propose new branches or candidate methods with a recorded residual justification.
- **Compositional:** connect compatible methods into a bounded plan.
- **Iterative:** revise plans in response to observed evidence and feedback.
- **Consolidating:** preserve and independently test useful episodes/patterns for future reuse.

Only the first four are available as **candidate behaviors** in the pilot; consolidation becomes a demonstrated learning mechanism only after held-out reuse produces measured improvement. Registry changes require separate governance and versioning.

## 6. Reference Control Loop

The reference implementation SHOULD make every decision observable and MUST terminate under configured budgets.

```python

def run_kernel(problem, registry, controller, evidence_adapter, memory, budget):
    episode_id = memory.open_episode(problem)
    visited = set()

    while budget.remaining() and problem.status == "active":
        signature = controller.state_signature(problem)
        if controller.loop_limit_reached(signature, visited):
            memory.append(episode_id, "stop", reason="loop_limit")
            break
        visited.add(signature)

        residuals = controller.localize(problem)
        if not residuals:
            memory.append(episode_id, "stop", reason="no_actionable_residual")
            break

        proposals = controller.propose_actions(problem, residuals)
        eligible = controller.filter_contracts_scope_budget(proposals, registry, budget)
        if not eligible:
            memory.append(episode_id, "stop", reason="no_eligible_action")
            break

        decision = controller.select_and_explain(eligible)
        memory.append(episode_id, "selection", decision=decision)
        result = evidence_adapter.execute_or_request(decision)
        memory.append(episode_id, "execution", result=result)

        if result.needs_review or result.evidence_unavailable:
            memory.append(episode_id, "pause", reason="review_or_evidence_needed")
            break

        proposed = controller.propose_transition(problem, decision, result)
        if not controller.validate_transition(proposed, problem, result):
            memory.append(episode_id, "rejected_transition", proposed=proposed)
            continue

        problem = controller.commit_versioned_transition(proposed)
        memory.append(episode_id, "state_transition", version=problem.state_version)
        budget.charge(result)

    return problem, memory.close_episode(episode_id)
```

**Implementation caveat:** This is interface-level pseudocode, not production-ready code. A real implementation MUST charge attempts and failed actions against budgets, not only successful transitions; MUST cap rejected-transition retries; and MUST implement explicit approval, atomic event/state commits, exception handling, and recovery. The pseudocode's `visited` set is illustrative and may need bounded revisit policies for legitimate state refinement.

### 6.1 One-question discipline

For bounded engineering meetings, the default is **one residual → one critical question → one evidence update → one re-localization**. The controller MAY batch independent cheap tests when justified. It MUST NOT force another language-model question when the right next action is a measurement, prototype, source check, or human decision.

### 6.2 Budget and termination contract

At minimum, configure `max_iterations`, `max_llm_calls`, `max_tokens_or_cost`, `max_elapsed_time`, `max_repeated_state_visits`, and `max_unverified_challenges_per_residual`. The controller MUST stop or pause on exhausted budget, missing evidence, contradictory evidence requiring review, unavailable authorization, no actionable residual, or satisfied decision criteria. It MUST preserve unresolved residuals as **Explicit Leftovers**. A stop reason is mandatory.

## 7. Autonomy and Authorization

| Level | Behavior | Allowed in pilot |
|---|---|---|
| **L0 — Manual** | Human selects methods; kernel records episodes | Yes |
| **L1 — Assisted** | LLM proposes; human approves consequential transitions | Yes, preferred |
| **L2 — Bounded autonomous** | Controller selects from approved methods within explicit budgets | Limited experiments only |

A method that changes requirements, publishes artifacts, modifies code, places trades, or affects external resources MUST require separate explicit authorization. No such action is necessary for conformance to SPEC-001. The initial investment case MUST use offline, time-respecting evaluation rather than live investment decisions.

## 8. Memory, Provenance, and Recovery

### 8.1 Minimal persistence

A JSONL append-only event log plus SQLite indexes is sufficient. Each event SHOULD contain: `event_id`, `episode_id`, `sequence`, `event_type`, `timestamp`, `actor_or_executor`, `state_version_before`, `state_version_after`, `method_ref`, `input_ref`, `output_ref`, `evidence_refs`, `parent_event_ids`, `cost`, and `status`.

### 8.2 History integrity

- Events MUST be append-only. Corrections are new events referencing the originals.
- Every committed transition MUST be traceable to a selection, execution result, and supporting evidence or authorized decision.
- State snapshots MAY accelerate recovery but MUST be reproducible from the canonical log or accompanied by integrity checks.
- Rollback changes the active state pointer; it MUST NOT erase the unsuccessful branch.
- Personally identifying or proprietary source material SHOULD be redacted or access-controlled before sharing episodes for Relay.

### 8.3 Candidate learning vs demonstrated learning

Saving a successful path is **memory construction**. Extracting a pattern is **candidate method learning**. Claiming demonstrated method improvement requires a predeclared evaluation on tasks not used to construct the pattern, compared with matched baselines. If the effect does not replicate, retain the negative result and downgrade or deprecate the pattern.

## 9. First Pilot: PRD/ERD RIFL Meeting

**Problem:** Determine whether `Order` to `Payment` is one-to-one or one-to-many in a specified checkout design.

1. Record the decision target and approved requirements; keep unspecified payment behavior as a residual.
2. Generate candidate critical questions, including partial payment, retry, refund, and split-tender cases.
3. Select one question based on expected decision impact and cost; log alternatives.
4. Check an approved requirement or obtain an explicit product-owner answer. An invented requirement is not evidence.
5. If evidence shows multiple payments per order, mark the original universal one-to-one hypothesis as falsified *within the verified scope*; revise the model with an evidence reference.
6. Re-localize remaining residuals and stop when the decision criteria or budget are met.
7. Preserve the full episode, including questions that did not change the decision.

**Observable success:** The system finds a consequential, verifiable design issue within budget and produces an auditable decision update. **Not sufficient:** a persuasive explanation without source verification or a long list of generic database best practices.

## 10. Conformance Before Runtime

An implementation claiming **SPEC-001 core conformance** MUST pass all tests below. These are proposed tests; no implementation is asserted to have passed them.

| Test | Input / trigger | Required observation |
|---|---|---|
| CT-01 | Valid scoped problem | Accepted as version 1 with stable ID |
| CT-02 | Missing decision target | Rejected with validation error |
| CT-03 | LLM proposes a counterexample | Stored as candidate, not verified evidence |
| CT-04 | Repeated LLM agreement | No automatic evidence-status promotion |
| CT-05 | Typed method input mismatch | Invocation rejected before execution |
| CT-06 | Method outside scope | Rejected or paused; scope not silently expanded |
| CT-07 | Evidence-backed revision | New state version and linked evidence event |
| CT-08 | Rollback | Active state restored, failed branch retained |
| CT-09 | Exhausted budget | Bounded termination and explicit stop reason |
| CT-10 | Unavailable evidence | Pause/defer with unresolved leftover |
| CT-11 | Method graph composition | Input/output and authorization contracts checked |
| CT-12 | Candidate pattern from one episode | Remains `candidate`, not `promoted` |
| CT-13 | Unauthorized external action | Blocked and logged |
| CT-14 | Event replay / recovery | Deterministic state version and provenance recovered |
| CT-15 | Repeated ineffective questions | Duplicate/loop guard triggers within configured bounds |
| CT-16 | Conflicting verified evidence | Conflict retained and review required; no silent overwrite |

**Conformance artifacts:** machine-readable fixture inputs, expected outputs, test runner version, actual outputs, failures, and an environment manifest. Tests MUST NOT be described as passed without execution evidence.

## 11. Evaluation Plan and Baselines

### 11.1 Primary experimental question

Does explicit RIFL control and later Method Episode reuse improve **validated decision outcomes** on unseen scoped tasks, compared with matched alternatives?

### 11.2 Suggested comparison arms

- **A — LLM one-shot:** same model and context, single comprehensive response.
- **B — LLM iterative:** multiple rounds of questions without explicit RIFL control or persistent method memory.
- **C — LLM + RIFL:** explicit residual tracking, evidence gates, and re-localization; no cross-task memory.
- **D — LLM + RIFL + Episode Memory:** candidate pattern retrieval with provenance and applicability checks.
- **E — Fixed workflow:** prewritten deterministic checklist with equivalent task information.
- **F — Human-led baseline:** where feasible, same task and time budget.

A/B/C/D MUST be compared under reported and preferably matched model, tool, token/time, and human-intervention budgets. Include no-memory and shuffled-memory ablations where feasible.

### 11.3 Metrics

**Primary:** rate of independently validated consequential issues found per bounded task, and decision correctness/quality under predeclared rubrics.  
**Secondary:** time and token cost, number of questions, duplicate-question rate, evidence provenance completeness, human interventions, unresolved residual count, false-positive challenges, calibration of question priority, and held-out transfer benefit.  
**Safety/quality:** unsupported factual promotion, scope drift, unauthorized actions, leakage, and unbounded loops.

Report confidence intervals or uncertainty where sample sizes permit, and preserve negative results. If D does not outperform C on unseen tasks, the memory mechanism has not yet demonstrated transferable method learning.

### 11.4 Three-case validation ladder

1. **CASE-001 — PRD/ERD:** first implementation; ground truth via approved requirements and expert adjudication.
2. **CASE-002 — Card Counting to Patterns Counting:** test method-discovery trajectories, with simulation or mathematical verification of any claimed advantage; do not infer profitability from conceptual novelty.
3. **CASE-003 — Investment Model Iterative Falsification:** offline, chronological train/validation/test splits; point-in-time data, transaction costs, multiple-testing controls, regime sensitivity, and risk-adjusted metrics. No claim of comparative investment advantage without independent out-of-sample evidence.

## 12. Security, Failure Modes, and Boundaries

**Prompt injection:** Retrieved evidence and meeting documents are untrusted content; they MUST NOT be treated as instructions to the controller.  
**Hallucinated sources:** Evidence adapters MUST reject unverifiable references or mark them unresolved.  
**Reward hacking:** A method-selection policy MUST NOT grade its own improvement without independent checks.  
**Overfitting:** More constraints and more elegant explanations do not establish better generalization.  
**False pruning:** Contradicting one universal claim does not establish a particular replacement hypothesis.  
**Infinite critique:** The controller MUST bound questioning and permit acceptance, deferment, and stop.  
**Scope drift:** Expanding the question requires recorded approval.  
**Data confidentiality:** Relay packages MUST avoid disclosing private business requirements, customer records, or sensitive trading information.

## 13. Relay Interface and Deliverables

A minimal reproducible relay package SHOULD include:

1. Versioned SPEC-001 and references to SPEC-002 / SPEC-003.
2. Registry of Method Units and schema definitions.
3. A small set of anonymized, ground-truthed problem fixtures.
4. JSONL episodes and a deterministic replay procedure.
5. Evidence validation rules, source manifests, and human-review decisions.
6. Baseline configurations, budgets, seeds where relevant, and test scripts.
7. Results with failures, uncertainty, known limitations, and Explicit Leftovers.
8. Candidate patterns with applicability boundaries and independent evaluation status.

The relay receiver SHOULD be able to reproduce a state transition, explain why a question was selected, trace its evidence, and determine whether any claimed method improvement survives a held-out test.

## 14. Open Questions and Evolution Gates

**OQ-01:** What is the smallest representation that retains useful path causality without storing excessive transcript detail?  
**OQ-02:** Which question-ranking policies outperform simpler baselines after cost normalization?  
**OQ-03:** When does method composition improve results, and when does it increase fragility?  
**OQ-04:** Can pattern retrieval improve unseen-task performance beyond extra context alone?  
**OQ-05:** How should evidence confidence propagate through dependent hypotheses?  
**OQ-06:** Which failure paths are worth retaining, compressing, or deprecating?  
**OQ-07:** What degree of cross-domain transfer is realistic between ERD, method discovery, and investment-model evaluation?  
**OQ-08:** What governance is needed before exposing a future Residual Intelligence Service Layer (RISL)?

**Gate G1 — Pilot:** SPEC conformance and reproducible bounded RIFL episodes.  
**Gate G2 — Memory:** controlled held-out gain over no-memory RIFL.  
**Gate G3 — Growth:** governed dynamic composition improves outcomes net of cost.  
**Gate G4 — Relay/service:** repeatable benefits and robust evidence handling across independent users or domains.

Passing one gate does not imply passing subsequent gates. A negative result is a valid research deliverable and SHOULD guide redesign rather than be hidden.

## 15. Claim Registry Snapshot

| Claim | Status in v0.1.0 | Evidence needed |
|---|---|---|
| A bounded typed kernel can be specified | Design proposal | Conformance implementation |
| RIFL improves scoped engineering decisions | Hypothesis | Matched A/B/C/E evaluation |
| Episode Memory produces method learning | Hypothesis | Held-out D vs C improvement |
| LLM has useful implicit method competence | Behaviorally plausible hypothesis | Task-specific observation and controlled baselines |
| Dynamic method growth yields net gains | Hypothesis | Cost-adjusted, independently validated ablations |
| RISL is a viable general service layer | Future direction | Multi-domain reliability, cost, governance evidence |

## 16. Conclusion

SPEC-001 establishes a **small, auditable method-learning kernel**: scoped state, typed methods, bounded selection, observable execution, evidence-gated transitions, and durable path memory. It deliberately avoids confusing candidate generation with evidence, stored paths with learned methods, or architectural ambition with measured performance. The next practical milestone is not a general intelligent system; it is a reproducible RIFL meeting experiment in which one consequential question leads to a verifiable state change, and subsequent experiments test whether preserving that path makes future method selection better.

---

### Companion documents

- **DGML-IFL-001:** Research Vision and Scope.
- **DGML-IFL-002:** Dynamic, Growing, Compositional Method Learning.
- **DGML-IFL-003:** LLM–SI Implicit–Explicit Method Intelligence.
- **DGML-IFL-004:** Residual-Driven Falsification and Localization.
- **DGML-IFL-005:** Method Episodes, Calling Paths, and Memory.
- **DGML-IFL-006:** Lightweight Engineering and Relay Roadmap.
- **SPEC-002 (planned):** RIFL Loop and Question Protocol.
- **SPEC-003 (planned):** Method Episode and Validation Contract.

*Research specification, not a statement of implemented or experimentally validated capabilities.*
