# CASE-001 — PRD/ERD Engineering Meetings as a RIFL Method-Learning Playground

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (research case and experimental design; not empirically validated)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `cases/CASE-001-PRD-ERD-Engineering-Meeting.md`  
**Dependencies:** `DGML-IFL-001`–`006`; `SPEC-001-Minimal-Method-Learning-Kernel.md`; `SPEC-002-RIFL-Loop-and-Question-Protocol.md`; `SPEC-003-Method-Episode-and-Validation-Contract.md`

---

## Abstract

This case proposes a lightweight, reproducible research playground for **Residual-Driven Iterative Falsification and Localization (RIFL)** in scoped Product Requirements Document (PRD) and Entity–Relationship Diagram (ERD) engineering meetings. Rather than asking an LLM to produce a comprehensive monologue, participants maintain an explicit decision state and request **one consequential, discriminating question per iteration**. The answer is checked against available evidence, its effect on the current decision is recorded, and the next residual is localized. The resulting **Calling Path** is preserved as a **Method Episode**, potentially supporting transferable **Method Patterns** after independent evaluation.

The motivating hypothesis is that question-driven, evidence-aware interactions may identify consequential omissions and contradictions more efficiently than unstructured LLM advice. This is an experimental hypothesis, not an established performance result. A fully synthetic order-and-payment example, an ERD-focused protocol, an experiment matrix, machine-readable example records, evaluation rubrics, failure modes, and a relay handoff are provided. The case intentionally requires no autonomous coding agent, database server, vector store, or large multi-agent architecture.

---

![Fig-004: RIFL Localization Loop](../figures/Fig-004-RIFL-Localization-Loop.png)

*Bounded RIFL loop: residual detection, localization, consequential question, evidence, falsification, decision, and episode recording.*

---

## 1. Research Question and Case Position

**Primary question:** In engineering meetings with a clear scope and verifiable constraints, does a structured RIFL loop improve the discovery, prioritization, and resolution of consequential residuals compared with an open-ended LLM discussion?

**Secondary questions:**

1. Does asking one high-value question at a time reduce irrelevant analysis while maintaining or increasing important defect coverage?
2. Can evidence-backed answers cause traceable, justified changes to a PRD or ERD?
3. Can the system learn which *types of questions* work best in particular contexts, rather than merely memorizing answers?
4. Does episode-based method memory improve performance on new, independently constructed engineering tasks?
5. When does a question-driven process become counterproductive, and how should it stop or switch to prototyping, measurement, or design generation?

This is **CASE-001**, the preferred first implementation of DGML-IFL because it is low-cost, observable, naturally bounded, and permits human review of decisions. It tests method-learning infrastructure; it does **not** establish general intelligence or broad autonomous design competence.

## 2. Scope and Non-Goals

### 2.1 In scope

- Time-boxed PRD review and ERD design/review meetings.
- Requirements and domain assumptions supplied as versioned inputs.
- Explicit residuals, competing hypotheses, candidate questions, evidence references, and decision changes.
- Human–LLM collaboration with one selected critical question per round.
- Small, inspectable method library and structured event logging.
- Controlled comparison against fixed and open-ended prompting baselines.
- Prospective transfer to new PRD/ERD tasks with no leakage of answer keys.

### 2.2 Out of scope for v0.1.0

- Fully autonomous production deployment or schema migration.
- Unbounded debate, unlimited recursive questioning, and self-modifying source code.
- Claims that an LLM's explanation reveals its actual internal reasoning algorithm.
- Treating plausible LLM-generated objections as verified defects.
- Claiming that an elegant meeting transcript demonstrates method learning.
- Using private customer records without authorization and privacy safeguards.

## 3. Terminology and Objects

| Term | Meaning in this case |
|---|---|
| **Scope** | The decision boundary: what the meeting must decide, by when, under which constraints. |
| **Decision State** | Current accepted, rejected, provisional, and unresolved design choices. |
| **Residual** | An unresolved omission, conflict, uncertainty, failure, or evidence gap relevant to the decision. |
| **Hypothesis** | A testable assumption about requirements or the proposed design. |
| **Critical Question** | A focused question whose possible answers could materially change the decision. |
| **Counterexample Candidate** | A proposed scenario that could invalidate a hypothesis; not yet verified. |
| **Evidence** | A source, test, decision-maker confirmation, or observation with provenance and limitations. |
| **Localization** | Updating the active focus, hypothesis set, or design boundary in response to evidence. |
| **Calling Path** | The actual ordered sequence of questions, actions, answers, validations, and decisions. |
| **Method Episode** | A calling path plus scope, states, evidence, outcomes, costs, provenance, and limitations. |
| **Method Pattern** | A conditional policy extracted from episodes, to be tested for reuse. |

A meeting can produce a valid design decision without demonstrating method learning. Method learning requires later, independent improvement attributable to the reusable method or memory.

## 4. Minimal Meeting Contract

Before beginning, the facilitator records:

```yaml
meeting_id: PRD-ERD-SYN-001
scope: "Define the order-to-payment requirements and ERD cardinalities"
objective: "Agree on payment cardinality and lifecycle invariants"
non_goals:
  - "Design the entire commerce platform"
  - "Select a payment processor"
constraints:
  - "Use only synthetic requirements"
  - "No schema changes without owner approval"
decision_owner: "product/engineering lead"
participants: ["facilitator", "domain owner", "LLM reviewer"]
time_budget_minutes: 30
question_budget: 8
accepted_evidence_sources: ["approved requirements", "domain-owner confirmation", "reproducible tests"]
stop_conditions: ["decision accepted", "risk explicitly deferred", "budget exhausted", "external validation required"]
```

The LLM's default role is **critical-question generator and evidence-aware reviewer**, not an unrestricted design authority. The human decision owner remains accountable for requirements and acceptance.

### 4.1 One-round response contract

Each round should return a short structured record:

```yaml
residual_id: R-001
hypothesis_id: H-001
critical_question: "Can one order have multiple payment attempts or partial payments?"
why_this_question: "A yes answer changes the proposed 1:1 cardinality"
possible_answers:
  yes: "Reconsider cardinality and introduce payment attempts/allocations"
  no: "Retain 1:1 only if the restriction is an explicit requirement"
evidence_needed: "Approved payment policy or product-owner confirmation"
status: "proposed; not verified"
```

**Operational rule:** One residual → one critical question → one evidence update → one re-localization. This is a default, not an absolute prohibition on asking a small batch of tightly coupled questions when batching is demonstrably cheaper.

## 5. RIFL Meeting State Machine

A minimal state is:

$$
X_t=(P_t,S_t,M_t,E_t,H_t,B_t)
$$

where $P$ is problem/scope, $S$ decision state, $M$ active method configuration, $E$ evidence registry, $H$ event history, and $B$ remaining question/time budget. A conforming round follows:

1. **Observe:** Read current scope, accepted decisions, open residuals, and evidence.
2. **Localize:** Select the highest-value unresolved residual within scope.
3. **Hypothesize:** State the assumption that may fail and its applicability boundary.
4. **Challenge:** Generate candidate counterexamples and discriminating questions.
5. **Select:** Choose one question using decision impact, uncertainty, testability, and cost.
6. **Answer / Test:** Obtain human confirmation, documentation, or executable evidence.
7. **Validate:** Classify the result; do not upgrade a candidate to verified without adequate support.
8. **Update:** Accept, revise, reject, branch, defer, or roll back the affected decision.
9. **Record:** Append the state transition and its provenance to the episode.
10. **Stop or continue:** Evaluate decision sufficiency, remaining risk, and budget.

### 5.1 Question selection

A simple **heuristic**, not a calibrated probability model, is:

$$
Q(q)=\frac{I(q)\,U(q)\,T(q)}{C(q)+\epsilon}-\lambda D(q)
$$

where $I$ is expected decision impact, $U$ uncertainty, $T$ testability, $C$ investigation cost, $D$ duplication/irrelevance penalty, and $\epsilon>0$. Each quantity may be rated on a documented ordinal scale; ordinal scores must not be interpreted as precise expected utilities. If questions have different safety or business criticality, mandatory checks may override this ranking. Candidate questions and scores should be logged, including rejected alternatives.

### 5.2 Evidence-state discipline

- **Proposed:** LLM or participant supplied a challenge without verification.
- **Supported:** Evidence supports a claim, with documented strength and scope.
- **Refuted:** Evidence contradicts the claim within a specified boundary.
- **Unresolved:** Available evidence is insufficient or conflicting.
- **Deferred:** A responsible owner explicitly accepts a remaining uncertainty.

A single verified counterexample can refute a universal claim, but it does not automatically prove a replacement design. Statistical and predictive claims require appropriately powered evaluation rather than binary logic.

## 6. Worked Synthetic Case: Order, Payment, and Refund

**All entities, requirements, dialogue, and outcomes in this section are synthetic.** They illustrate the protocol; they are not observed experimental results.

### 6.1 Initial PRD excerpt

> Customers place orders and pay online. The system records the payment status and supports refunds. The initial ERD contains `Order(order_id, total_amount, payment_id, payment_status)` and `Payment(payment_id, order_id, amount, status)`. A designer proposes a one-to-one `Order`–`Payment` relationship.

**Initial hypothesis H-001:** Every order has exactly one payment record.

**Initial residual R-001:** The PRD does not define payment attempts, partial payments, or retries.

### 6.2 Round 1: Payment retries

**LLM critical question:** If a payment attempt fails and the customer retries, should both attempts remain auditable?

**Synthetic domain-owner answer:** Yes; the business needs a record of failed and successful attempts.

**Evidence status:** Domain-owner confirmation, provisionally accepted pending PRD approval.

**Localization update:** The proposed strict one-to-one `Order`–`Payment` relation is insufficient if `Payment` denotes an attempt. Separate `PaymentAttempt` from an order-level payment summary, or revise cardinality explicitly.

**Decision delta:** `Order 1 → many PaymentAttempt` becomes a candidate design; no production schema change is authorized.

### 6.3 Round 2: Partial payment

**Critical question:** Can an order be settled using more than one successful charge, such as split tenders or staged payments?

**Synthetic answer:** Not in the initial release, but the requirement is not formally approved.

**Evidence status:** Unresolved/provisional.

**Localization update:** Keep split-payment support as a documented open constraint. Do not assert that it is required; do not hard-code its impossibility without approval.

**Method observation:** The question distinguishes a genuine current requirement from speculative future-proofing.

### 6.4 Round 3: Partial refund

**Critical question:** Can a single successful charge have multiple partial refunds, and must their total be bounded by the refundable amount?

**Synthetic answer:** Yes; multiple partial refunds are supported.

**Evidence:** Synthetic approved refund policy `POL-REFUND-01` for this exercise.

**Localization update:** Introduce `Refund` as a separate entity associated with a settled payment/charge, with a validated aggregate invariant. Account for reversals, currency, and concurrent operations in implementation review.

**Candidate invariant:** For the defined simple settlement model, the sum of completed refunds must not exceed the amount successfully captured, subject to any separately modeled adjustments.

### 6.5 Round 4: Concurrency and idempotency

**Critical question:** What prevents duplicate payment captures or refunds when requests are retried concurrently?

**Synthetic answer:** The PRD has no answer.

**Evidence status:** Verified *documentation gap*, not a verified production defect.

**Localization update:** Open a high-priority requirement for idempotency keys, uniqueness constraints, and atomic settlement/refund transitions; request a concrete design test.

### 6.6 Round 5: Stop rather than overdesign

The facilitator notes that the agreed meeting goal—cardinality and lifecycle invariants—has been substantially addressed, while split tender remains unresolved and concurrency controls need implementation review. The meeting stops with a decision log, explicit owners, and open residuals rather than generating an entire payments architecture.

### 6.7 Illustrative output artifacts

**Revised candidate entities:**

```text
Order(order_id, total_amount, order_status, ...)
PaymentAttempt(attempt_id, order_id, amount, status, idempotency_key, ...)
Capture(capture_id, attempt_id, captured_amount, ...)
Refund(refund_id, capture_id, refund_amount, status, ...)
```

This is **not** a universally correct payment schema. Depending on provider semantics, settlement model, currency handling, multi-capture support, and accounting requirements, the appropriate entities and constraints may differ. The example illustrates that focused questions can change cardinality and expose missing invariants.

**Decision log:**

| Item | Status | Rationale / evidence | Owner |
|---|---|---|---|
| Preserve multiple attempts | Candidate accepted for design review | Synthetic owner confirmation | Engineering lead |
| Support split tender | Unresolved | Requirement not approved | Product owner |
| Support multiple partial refunds | Candidate accepted | Synthetic policy `POL-REFUND-01` | Payments lead |
| Define idempotency | Open high-priority residual | PRD omission | Engineering lead |
| Release production schema | Not authorized | Requires independent review | Decision owner |

The key result is **traceable decision change**, not the number of questions or the length of the generated text.

## 7. PRD-Specific Question Families

Question families are reusable *candidates* rather than fixed checklists to exhaust on every task:

| Family | Example discriminating question | Potential impact |
|---|---|---|
| Actor / authority | Who may reverse an already approved action? | Roles, authorization, audit |
| State / lifecycle | Can a cancelled item become active again? | State transitions, invariants |
| Boundary / exception | What happens when a request is repeated? | Idempotency, retry semantics |
| Time / concurrency | Can two actors modify the same record simultaneously? | Consistency and conflict handling |
| Evidence / provenance | Which requirement or user study supports this rule? | Claim confidence, approval |
| Non-functional | What is the maximum acceptable recovery time? | Availability, architecture |
| Privacy / retention | Must this record be deleted or retained for audit? | Data governance |
| Failure / rollback | What happens if the downstream action succeeds but acknowledgment fails? | Recovery, reconciliation |

The system should prioritize questions that can materially change an imminent decision. Generic “best practice” questions that do not alter the active decision should be penalized or deferred.

## 8. ERD-Specific Question Families

| Family | Example discriminating question | Possible schema consequence |
|---|---|---|
| Cardinality | Can one order have multiple payment attempts? | 1:1 → 1:N |
| Optionality | Can an order exist before any payment attempt? | Nullable relationship / lifecycle |
| Identity | Can an external payment ID be reused across providers? | Composite keys / uniqueness scope |
| Temporal history | Must earlier addresses or prices remain recoverable? | Versioned records / snapshots |
| Derived data | Is `payment_status` authoritative or derived? | Source-of-truth design |
| Integrity | Can refunds exceed captured funds? | Aggregate invariants |
| Multi-tenancy | Is uniqueness global or tenant-scoped? | Composite uniqueness |
| Deletion | What happens to audit records after account closure? | Retention and referential policy |

**Caution:** A question can reveal a legitimate alternative without proving the original schema wrong. Its effect depends on the approved requirements and operational context.

## 9. Method Library and Minimal Implementation

A first prototype needs only five operations:

```python
METHODS = {
    "localize_residual": "Identify decision-relevant unresolved gap",
    "generate_challenge": "Propose falsifiable assumption and counterexample",
    "select_question": "Rank by impact, uncertainty, testability, cost",
    "validate_update": "Classify evidence and update decision state",
    "record_episode": "Append provenance-rich event and outcome",
}
```

The orchestrator can be a script or manual worksheet. JSONL suffices for append-only logs; SQLite may index episodes and question families. A vector database, autonomous multi-agent swarm, or self-modifying control plane is not necessary for v0.1.0.

### 9.1 Pseudocode

```python
def rifl_meeting(scope, decision_state, evidence, budget, llm, reviewer, log):
    while budget.remaining() and not decision_state.ready_to_stop():
        residuals = identify_residuals(scope, decision_state, evidence)
        candidates = llm.propose_questions(residuals, scope, max_candidates=3)
        question = select_high_value_question(candidates, scope, budget)
        log.append({"type": "question_selected", "question": question})

        answer = reviewer.obtain_answer_or_test(question)
        classification = reviewer.classify_evidence(answer)
        # Unverified language-model assertions cannot become verified evidence.
        transition = update_with_provenance(
            decision_state, question, classification, reviewer.authorization
        )
        log.append({"type": "state_transition", "transition": transition})
        decision_state = transition.next_state
        budget.consume(question, answer)

    return decision_state, log.export_episode()
```

This is explanatory pseudocode, not runnable production code. The actual implementation must define schemas, deterministic guards, evidence authorization, failure handling, and replay semantics per SPEC-001–003.

## 10. Episode Contract: A Small Worked Record

```json
{
  "episode_id": "EP-PRD-ERD-SYN-001",
  "case_id": "CASE-001",
  "version": "0.1.0",
  "synthetic": true,
  "scope": "Order-to-payment cardinality and refund invariants",
  "initial_hypothesis": {
    "id": "H-001",
    "claim": "Each order has exactly one payment record",
    "status": "proposed"
  },
  "events": [
    {
      "event_id": "EV-001",
      "type": "critical_question",
      "residual_id": "R-001",
      "question": "Must failed payment attempts remain auditable after retry?",
      "status": "proposed"
    },
    {
      "event_id": "EV-002",
      "type": "evidence_update",
      "source_type": "synthetic_domain_owner_confirmation",
      "claim": "Both attempts must remain auditable",
      "status": "supported_within_exercise"
    },
    {
      "event_id": "EV-003",
      "type": "localization_change",
      "from": "One-to-one order/payment relation",
      "to": "Model distinct payment attempts and reassess cardinality",
      "authorization": "synthetic_design_review_only"
    }
  ],
  "open_residuals": ["Split-tender policy", "Idempotency design"],
  "pattern_candidate": "When a financial transaction relation appears 1:1, probe retries and partial operations before fixing cardinality",
  "pattern_status": "unvalidated_candidate",
  "claim_of_method_learning": false
}
```

A real conforming episode must also carry stable timestamps, versioned source references, participant roles, selected and rejected candidate questions, cost records, and complete replayable state transitions. This compact example is illustrative only.

## 11. Experiment Design

### 11.1 Conditions

| Arm | Intervention | What it isolates |
|---|---|---|
| A | Human-only scoped review | Conventional human baseline |
| B | LLM open-ended comprehensive review | Generic LLM assistance |
| C | Fixed scripted checklist | Structured questions without adaptation |
| D | LLM with RIFL, no persistent memory | Iterative localization benefit |
| E | LLM with RIFL + episode memory | Memory/retrieval contribution |
| F | LLM with RIFL + independently validated method patterns | Candidate method-learning contribution |

Use the same underlying LLM, tool access, evidence availability, time limits, and comparable token or dollar budgets where applicable. Human-only conditions should be evaluated under matched time and task constraints, with cost differences explicitly reported rather than assumed away.

### 11.2 Tasks and dataset

Create a preregistered suite of synthetic and authorized real-world PRD/ERD briefs. Each task includes a hidden evaluator key of **decision-relevant defects, ambiguity classes, and acceptable design alternatives**. Include clean documents with no planted defect to measure false alarms. Stratify by domain (payments, booking, inventory, permissions), complexity, and evidence availability. Do not reveal hidden keys to the LLM, facilitator, or memory retrieval layer during evaluation.

**Recommended initial pilot:** 8–12 tasks to test feasibility and annotation consistency; this is not a sample-size justification for efficacy. Use a larger preregistered study and uncertainty intervals before making comparative performance claims.

### 11.3 Primary metrics

1. **Validated consequential residual recall:** fraction of adjudicated high-impact gaps identified within the budget.
2. **Precision of actionable challenges:** fraction of raised challenges judged valid and relevant by blinded reviewers.
3. **Decision-quality improvement:** rubric-based quality of the final PRD/ERD relative to requirements and hidden constraints.
4. **Cost to first consequential finding:** elapsed time, turns, tokens, and reviewer effort.
5. **Evidence integrity:** unsupported claims promoted to verified status, provenance omissions, and inappropriate decision changes.

### 11.4 Secondary metrics

- Duplicate or low-value question rate.
- Unresolved residual visibility and correct deferral.
- Human intervention count and perceived cognitive load.
- False-positive design changes and unnecessary complexity.
- Replay fidelity and episode completeness.
- Performance on new domains after method-memory transfer.
- Negative transfer rate and sensitivity to context drift.

### 11.5 Annotation and adjudication

Use at least two independent domain reviewers where feasible. Record disagreement and resolve it through a documented adjudication protocol. Reviewers should be blinded to condition when scoring final artifacts. An answer's eloquence, length, or confidence must not substitute for validity. Preserve ambiguous cases rather than forcing false certainty.

### 11.6 Transfer test

Train or populate method memory only on designated development tasks. Freeze the candidate patterns and evaluation plan before testing on new tasks, including domains absent from development. Compare E/F against D at matched budgets. A method-learning claim requires repeatable prospective or held-out improvement, not just a better explanation of past successes.

## 12. Example Scoring Rubric

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Relevance | Out of scope | Tangential | Directly decision-relevant |
| Falsifiability | Unanswerable | Weakly discriminating | Clear evidence/test could distinguish outcomes |
| Evidence | Unsupported assertion | Partial or unverified support | Sufficient, traceable support for bounded claim |
| Decision impact | No effect | Minor refinement | Material requirement/design change |
| Cost discipline | Excessive/repetitive | Moderate | Efficient within budget |

Rubric scores should be reported separately as well as in any prespecified aggregate. A high score on question quality does not automatically establish improved engineering outcomes.

## 13. Failure Modes and Countermeasures

| Failure mode | Countermeasure |
|---|---|
| LLM fabricates a requirement | Require source or authorized owner confirmation |
| Endless skeptical questioning | Enforce stop rules and marginal-value threshold |
| Important issue missed because only one question is asked | Maintain candidate queue; permit justified branching |
| False certainty from a single anecdote | Match evidence strength to claim type |
| Overdesign from speculative future scenarios | Separate current requirement from optional extension |
| Confirmation bias from initial ERD | Generate alternative hypotheses and disconfirming tests |
| Repeated questions across rounds | Deduplicate against question/evidence memory |
| Prompt leakage of answer key | Separate evaluator data and lock task splits |
| Method memory merely copies previous answers | Test on novel contexts and require conditional transfer |
| Human reviewer rubber-stamps LLM claims | Independent evidence checks and blinded scoring |
| Sensitive PRD data exposed | Redaction, access controls, retention limits, approved tooling |
| Wrongful schema change | Explicit decision-owner authorization and rollback plan |

## 14. Conformance Tests (Proposed)

A v0.1.0 implementation should pass these tests before being used for evaluation:

- **C-001 Scope:** Every question references an active scope or an explicitly approved scope change.
- **C-002 Residual:** Every question identifies the unresolved gap it addresses.
- **C-003 Hypothesis:** A challenge states what assumption it tests.
- **C-004 Evidence:** Unsupported LLM text cannot set `verified=true`.
- **C-005 Provenance:** Every accepted evidence update records its source and limits.
- **C-006 Decision impact:** Each question logs how alternative answers would affect decisions.
- **C-007 Candidate history:** Selected and rejected question candidates are traceable.
- **C-008 Duplicate suppression:** Previously answered questions are not silently repeated.
- **C-009 Budget:** Time/turn limits cannot be exceeded without authorization.
- **C-010 Stop:** Every episode has an explicit stop reason.
- **C-011 Unresolved:** Deferred residuals remain visible at closeout.
- **C-012 Rollback:** A reversed decision retains its prior history.
- **C-013 Authorization:** No production action occurs without the responsible owner's approval.
- **C-014 Replay:** Logged events reproduce the same recorded decision state.
- **C-015 Pattern boundary:** Every extracted pattern includes applicability and failure conditions.
- **C-016 Promotion gate:** No pattern is labeled validated based solely on its originating episode.
- **C-017 Transfer:** Evaluation tasks are isolated from pattern construction and tuning.
- **C-018 Negative results:** Failed and inconclusive trials remain in the record.

These are **proposed acceptance tests**, not claims that an implementation has passed them.

## 15. Lightweight Execution Plan

**Milestone M0 — Manual tabletop (1–2 sessions):** Use a facilitator, an LLM, a fixed template, and a shared decision log. Confirm that questions are intelligible, evidence can be classified, and scope stays bounded.

**Milestone M1 — Scripted pilot:** Add a JSONL logger, question deduplication, deterministic status transitions, and basic conformance checks. Run synthetic tasks with seeded gaps and clean controls.

**Milestone M2 — Controlled comparison:** Evaluate open-ended review, checklist, and RIFL under matched budgets; adjudicate outcomes blind to condition. Report effect sizes, uncertainty, and negative findings.

**Milestone M3 — Episode memory:** Save completed episodes, extract candidate patterns, and test reuse on held-out PRD/ERD tasks. Measure transfer and negative transfer.

**Milestone M4 — Conditional expansion:** Only if justified by results, explore evolving question-selection policies, branching method graphs, and RISL service interfaces.

Do not confuse a roadmap with a delivered implementation.

## 16. Method Learning: What Must Actually Be Learned?

The target is not a library of domain-specific answers such as “payment attempts are one-to-many.” A transferable **method pattern** is a conditional questioning policy, for example:

> When a proposed one-to-one relation represents an operation with retries, reversals, or partial completion, ask whether the system must retain multiple historical occurrences; validate the answer against approved requirements before changing cardinality.

This pattern includes a trigger, action, expected information gain, evidence requirement, applicability boundary, and failure condition. It may transfer to inventory adjustments, booking retries, or authorization attempts—but only after independent tests. A pattern that increases irrelevant questioning in new domains should be downgraded or retired.

The learning hierarchy is:

```text
Question asked → Evidence obtained → Decision updated
             → Calling Path preserved → Episode assembled
             → Candidate Method Pattern extracted
             → Held-out transfer evaluated
             → Validated / rejected / revised / deferred
```

The decisive criterion is whether the later system behaves better on new tasks under controlled conditions.

## 17. Relationship to DGML-IFL and Prior SI Work

- **DGML-IFL-001:** Supplies the vision, scope, and distinction between method execution and method learning.
- **DGML-IFL-002:** Supplies dynamic, growing, compositional, iterative, and consolidating method dimensions.
- **DGML-IFL-003:** Frames the LLM as a candidate source of implicit method competence, not a privileged source of self-explanation.
- **DGML-IFL-004:** Defines the RIFL logic and question-driven localization.
- **DGML-IFL-005:** Defines the separation of Method Graph, Calling Path, Episode, and Pattern.
- **DGML-IFL-006:** Defines the lightweight engineering and relay roadmap.
- **SPEC-001:** Governs the minimal method-learning kernel and state transitions.
- **SPEC-002:** Governs the question protocol, evidence status, and localization updates.
- **SPEC-003:** Governs event provenance, validation, pattern promotion, and relay boundaries.

Related SI ideas—Scoring Trees, Control Planes, CDE, AQSI, and Collective Relay—may inform later extensions, but this case does not depend on implementing them in full.

## 18. Relay Package for Independent Researchers

A reproducible handoff should contain:

```text
CASE-001-relay/
├── README.md                       # task scope and instructions
├── tasks/                          # synthetic PRD/ERD briefs
├── hidden-evaluation/              # access-controlled adjudication keys
├── protocols/                      # prompts, roles, budgets, stop rules
├── schemas/                        # event and episode JSON schemas
├── logs/                           # append-only redacted episode records
├── outputs/                        # revised PRDs/ERDs and decision logs
├── metrics/                        # scoring rules and aggregate results
├── failures/                       # false positives, misses, negative transfer
└── open-questions.md               # explicit leftovers
```

All artifacts must be versioned and carry source/authorization metadata where appropriate. Public relay bundles must not expose private meeting transcripts, customer data, or confidential requirements.

## 19. Explicit Leftovers and Open Research Questions

1. How much of the benefit comes from one-question pacing versus evidence tracking versus the LLM's underlying capability?
2. What is the best way to estimate question value without unreliable pseudo-probabilities?
3. When should the system broaden scope or switch from critique to constructive design?
4. Can a learned questioning policy transfer between PRD and ERD, and to unrelated domains?
5. Does the method reduce total decision cost once human validation time is counted?
6. How should the system represent competing stakeholders and contradictory authorized requirements?
7. What evidence is sufficient to promote a method pattern from candidate to validated?
8. How do we prevent shared LLM biases from creating correlated false counterexamples?
9. When is an open-ended brainstorming phase preferable to strict RIFL?
10. Can a RISL service preserve the necessary context without becoming invasive or expensive?

## 20. Conclusion

A scoped engineering meeting is a promising **first experimental playground** for DGML-IFL because its inputs, decisions, residuals, questions, evidence, and outcomes can be recorded and independently reviewed. The proposed RIFL protocol changes the LLM's default role from comprehensive commentator to **focused generator of consequential, testable questions**. SI-inspired state management then makes each evidence update and localization change explicit.

The proposed contribution is not the claim that iterative questioning already outperforms conventional design review. It is an **auditable, falsifiable path for finding out**—and, if supported, for preserving and transferring the methods that make future reviews better.

> **Ask the next consequential question. Verify what it changes. Preserve the path. Test whether the next path improves.**

---

### Document governance

- **Claim status:** Research proposal and synthetic illustration; no empirical efficacy claim.
- **Next dependencies:** `CASE-002-Pattern-Counting-Method-Discovery.md`; `CASE-003-Investment-Model-Iterative-Falsification.md`.
- **Suggested future update:** Add preregistered task set, concrete JSON schemas, reviewer rubric examples, and actual pilot results after validation.
- **Citation:** Sizhe Tan & GPT-Obot (2026), *CASE-001 — PRD/ERD Engineering Meetings as a RIFL Method-Learning Playground*, DGML-IFL v0.1.0.
