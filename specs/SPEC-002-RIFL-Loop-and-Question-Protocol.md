# SPEC-002 — RIFL Loop and Question Protocol

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (proposed research specification; not empirically validated)  
**Status:** Draft / Spec-First / Conformance Before Runtime  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md`  
**Dependencies:** `SPEC-001-Minimal-Method-Learning-Kernel.md`; `SPEC-003-Method-Episode-and-Validation-Contract.md` (planned)  
**Research context:** `DGML-IFL-001`–`006`, especially `DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md`

---

## Abstract

This specification defines a **bounded, evidence-governed protocol** for **Residual-Driven Iterative Falsification and Localization (RIFL)**. Its primary purpose is to turn a large language model's ability to propose questions, hypotheses, counterexamples, and tests into a reproducible sequence of *decision-relevant* operations. The protocol is designed first for scoped engineering discussions—such as PRD, ERD, architecture, and design reviews—and secondarily for controlled method-discovery and investment-model experiments. It deliberately prioritizes **one consequential question, one evidence update, and one explicit localization decision per iteration** over unbounded brainstorming.

RIFL is not an oracle, a guarantee of correct decisions, or proof of autonomous method learning. LLM output is a source of *candidate* challenges, not authoritative evidence. A verified counterexample may invalidate a universal claim within its scope; it does not automatically validate an alternative. Probabilistic hypotheses require calibrated evidence updates rather than binary rejection. Method learning, if any, must be established through improved performance on future, independently evaluated tasks.

**Normative language:** **MUST**, **MUST NOT**, **SHOULD**, and **MAY** specify proposed conformance requirements for an experimental implementation. Illustrative examples are not empirical results.

---

![Fig-003: LLM-SI Implicit-Explicit Bridge](../figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

*Hypothesized interface from LLM-generated candidate reasoning and questions to SI-structured, evidence-traceable method artifacts.*

---

![Fig-004: RIFL Localization Loop](../figures/Fig-004-RIFL-Localization-Loop.png)

*Bounded RIFL loop: residual detection, localization, consequential question, evidence, falsification, decision, and episode recording.*

---

## 1. Objectives and Boundary

### 1.1 Objectives

A conforming RIFL controller SHALL support the following research functions:

1. Preserve an explicit **Scope Contract** and current **Decision State**.
2. Identify a consequential **Residual**: an uncertainty, missing condition, contradictory observation, untested assumption, or model failure.
3. Generate a bounded set of candidate hypotheses and discriminating questions.
4. Select at most one **primary question** for the current interaction, using decision impact, uncertainty, testability, cost, and duplication checks.
5. Separate proposed counterexamples from independently checked evidence.
6. Record whether evidence supports, weakens, falsifies, or leaves unresolved a hypothesis, with appropriate qualifications.
7. Commit an auditable **Localization Update** or explicitly report no update.
8. Persist a replayable **Question Path / Method Episode** and stop under defined conditions.

### 1.2 Initial deployment boundary

The first target is an **assisted engineering meeting**, not a fully autonomous system. Humans own consequential decisions. A model MAY suggest tests or scope changes; it MUST NOT silently execute irreversible actions, promote speculative assertions into accepted facts, or change the meeting objective. A minimal implementation can use an LLM, a structured state document, a deterministic validator, and append-only JSONL logs; a distributed agent framework is unnecessary.

### 1.3 Out of scope

No guarantee of global optimization; no unrestricted self-modifying policies; no inference of private LLM reasoning; no claim that all residuals can be discovered; no live financial execution; no use of unverified generated sources as evidence; no automatic promotion of Method Patterns without independent tests. The controller MAY recommend a constructive experiment or alternative design instead of further falsification.

## 2. Relationship to SPEC-001

SPEC-001 defines the minimal Method Learning Kernel and the working state:

$$
X_t=(P_t,S_t,M_t,E_t,H_t)
$$

Here, **P** denotes the scoped problem, **S** the decision state, **M** the method registry/configuration, **E** the evidence ledger, and **H** immutable event history. SPEC-002 specializes the controller's **RIFL operation**. It does not replace the kernel's authorization, evidence, state-versioning, or episode contracts. SPEC-003 will specify durable episode serialization and promotion tests; where that document is not yet available, this specification defines only the minimal event envelope needed for interoperability.

**Compatibility rule:** every RIFL event MUST reference the same `problem_id`, `scope_version`, and relevant `state_version` as the kernel transaction that produced it. State updates MUST be atomic with, or explicitly linked to, their evidence and decision events.

## 3. Definitions

| Term | Operational meaning | Exclusion |
|---|---|---|
| **Scope Contract** | Agreed objective, constraints, authorities, admissible evidence, budget, and exit criteria | An informal topic label alone |
| **Decision State** | Current accepted facts, assumptions, alternatives, commitments, and unresolved decisions | A free-form conversation summary without status |
| **Residual** | Decision-relevant uncertainty, discrepancy, missing condition, or failed prediction | Any generic concern or speculative possibility |
| **Hypothesis** | Testable claim with an explicit domain and possible disconfirming observations | Unfalsifiable slogan |
| **Candidate counterexample** | Proposed observation or scenario that *would* challenge a claim if verified | A verified falsification |
| **Discriminating question** | Question whose possible answers lead to different evidence states or actions | An open-ended request for exhaustive commentary |
| **Evidence record** | Source, observation, provenance, time, method, reliability, and limitations | Unsupported model assertion |
| **Localization update** | Versioned narrowing, broadening, branching, reframing, or reprioritization of the problem | Silent prompt drift |
| **Question Path** | Ordered, attributable sequence of questions, tests, evidence, and updates | An LLM's claimed internal thought process |
| **Method Episode** | Path plus context, outcomes, failures, cost, and validation status | A success-only anecdote |

**Falsification caveat:** a verified instance can refute a genuinely universal proposition only when it satisfies the proposition's antecedent and the observation is reliable. A statistical or causal proposition normally requires estimation, uncertainty, and alternative explanations; one unusual case is not decisive.

## 4. Scope Contract

A RIFL session MUST begin with a machine-readable or explicitly recorded Scope Contract. The minimum fields are:

```yaml
scope_contract:
  problem_id: ERD-ORDER-PAYMENT-001
  scope_version: 1
  objective: "Choose an order-payment data model supporting agreed workflows"
  decision_owner: "human:architecture-review-chair"
  decision_deadline: "meeting-end"
  in_scope:
    - order-to-payment cardinality
    - partial payment and refund behavior
  out_of_scope:
    - gateway vendor selection
  constraints:
    - no silent data loss
    - migration must be reviewable
  evidence_policy:
    accepted: ["approved requirements", "test results", "verified domain records"]
    conditional: ["expert testimony with provenance"]
    candidate_only: ["LLM-generated examples"]
  question_budget: 8
  time_budget_minutes: 30
  stop_policy: "critical decisions resolved or escalated with owner"
```

Scope amendments MUST record the proposing actor, reason, approval, and new version. A proposed change MAY broaden the problem when a counterexample exposes a missing requirement; broadening is not a protocol failure. Unauthorized scope expansion is a protocol failure.

## 5. RIFL State and Core Records

The controller maintains the SPEC-001 state plus the following RIFL-specific records. Identifiers SHOULD be stable and unique within a session; references MUST resolve to existing records.

### 5.1 ResidualRecord

```json
{
  "residual_id": "R-014",
  "problem_id": "ERD-ORDER-PAYMENT-001",
  "scope_version": 1,
  "statement": "Payment cardinality may exclude partial payments",
  "affected_decision_ids": ["D-03"],
  "source_refs": ["REQ-17"],
  "status": "open",
  "impact_estimate": "high",
  "uncertainty": "unresolved",
  "owner": "architecture-review-chair",
  "created_state_version": 4
}
```

`status` MUST be one of `open`, `under_test`, `resolved`, `accepted_risk`, `deferred`, or `reopened`. A `resolved` status MUST cite evidence and a disposition; `accepted_risk` MUST identify an authorized decision owner.

### 5.2 HypothesisRecord

Required fields: `hypothesis_id`, `claim`, `quantifier_or_type` (`universal`, `conditional`, `statistical`, `causal`, `design_assumption`), `applicability_boundary`, `linked_residual_ids`, `falsification_condition`, `status`, `provenance`, `version`. Claims MUST NOT be evaluated without their stated domain and conditions.

### 5.3 QuestionCandidate

```json
{
  "question_id": "Q-021",
  "residual_id": "R-014",
  "hypothesis_ids": ["H-008"],
  "question": "Must a single order support multiple partial payments?",
  "answer_branches": [
    {"condition": "yes", "next_action": "revise cardinality"},
    {"condition": "no", "next_action": "document one-payment constraint"},
    {"condition": "unknown", "next_action": "request product-owner decision"}
  ],
  "test_plan": "Confirm against approved payment workflows",
  "evidence_needed": ["approved requirements", "product-owner confirmation"],
  "estimated_cost": "low",
  "decision_impact": "high",
  "testability": "high",
  "status": "candidate"
}
```

The controller MUST reject a candidate question if it has no linked residual, no plausible decision impact, or no interpretable answer branches, unless an authorized human explicitly requests exploratory questioning.

### 5.4 EvidenceRecord

Each evidence record MUST include `evidence_id`, `claim_or_hypothesis_refs`, `source_type`, `source_locator`, `observation`, `collected_at`, `collector`, `verification_method`, `verification_status`, `limitations`, and `scope_version`. Verification status MUST be one of `proposed`, `pending`, `verified`, `disputed`, `rejected`, or `expired`. A citation string alone does not establish verification.

### 5.5 LocalizationDecision

Required fields: `decision_id`, `from_state_version`, `to_state_version`, `action`, `target_ids`, `evidence_refs`, `reason`, `authorization`, `leftovers`, and `rollback_ref` when applicable. `action` MUST be one of `narrow`, `broaden`, `branch`, `reframe`, `reprioritize`, `hold`, `rollback`, or `stop`.

## 6. Protocol State Machine

A session follows this bounded sequence:

```text
SCOPE_CONFIRMED
  -> RESIDUAL_SELECTED
  -> HYPOTHESES_REGISTERED
  -> QUESTIONS_GENERATED
  -> QUESTION_SELECTED
  -> ANSWER_OR_TEST_PENDING
  -> EVIDENCE_ASSESSED
  -> LOCALIZATION_DECIDED
  -> EPISODE_EVENT_COMMITTED
  -> [RESIDUAL_SELECTED | STOPPED | ESCALATED]
```

The controller MUST NOT skip `EVIDENCE_ASSESSED` before a substantive claim-status change. It MAY record `no_new_evidence` and `hold` when a question cannot be answered. Every iteration MUST terminate with an event, a bounded retry, or an explicit escalation; indefinite silent loops are nonconforming.

### 6.1 Single-question principle

The default meeting protocol emits **one primary question per turn**. A concise explanation MAY accompany it, but the response SHOULD NOT include a long list of unrelated questions. Multiple questions MAY be issued when they are an indivisible batch test, when a human requests a survey, or when the protocol is run offline for candidate ranking. The event log MUST identify which question was actually presented and answered.

### 6.2 Four-field meeting output

The default human-facing output SHOULD contain:

```text
Residual: [one decision-relevant unresolved issue]
Hypothesis: [one explicit claim being challenged]
Critical Question: [one discriminating question or test]
Decision Impact: [what changes under each material answer]
```

An optional fifth field, `Evidence Needed`, SHOULD be displayed when the answer cannot be established from the meeting's approved sources. Concision is a resource-allocation rule, not a prohibition on explaining a safety-critical issue.

## 7. Residual Selection

Residuals are eligible for selection only if they are within scope, have a named affected decision or goal, and are not already resolved by current verified evidence. The controller SHOULD rank residuals by decision consequence, uncertainty, feasibility of testing, expected cost, urgency, and diversity relative to recently investigated residuals.

A high-impact residual with poor testability MAY warrant escalation or an experiment design rather than repeated verbal interrogation. A low-impact residual SHOULD NOT monopolize the meeting merely because it is easy for the LLM to discuss.

### 7.1 Residual taxonomy

- **Missing condition:** an unrepresented requirement, edge case, or operating regime.
- **Contradiction:** two accepted statements or constraints cannot both hold under stated assumptions.
- **Prediction failure:** observation differs materially from a model's forecast.
- **Evidence gap:** an important claim lacks adequate support.
- **Boundary failure:** a method is used outside its validated domain.
- **Metric failure:** the chosen score does not represent the actual decision objective.
- **Method failure:** the current question or test strategy repeatedly produces low-value information.

Taxonomy is descriptive; a residual MAY have multiple tags. Tags MUST NOT substitute for evidence.

## 8. Hypothesis and Counterexample Generation

An LLM MAY generate hypotheses, potential counterexamples, alternative explanations, and tests. Each output MUST be marked as `candidate` until its source and logic have been assessed. Generation SHOULD be constrained by the Scope Contract and include an explicit falsification condition.

For each candidate challenge, ask:

1. What exact claim is being challenged?
2. Under which domain and assumptions does the claim apply?
3. What observation would discriminate between the claim and a plausible alternative?
4. Can that observation be obtained independently?
5. What decision changes if the challenge is verified?

The system SHOULD encourage **diverse** candidate mechanisms rather than many paraphrases of the same objection. It MUST distinguish a *logical counterexample* from an *empirical counterexample* and a *hypothetical scenario*. An invented scenario can expose a design omission, but it is not proof that the scenario occurs in production.

## 9. Selecting the Next Best Question

The first implementation MAY use a simple transparent heuristic, not a purportedly calibrated probability model. A candidate's priority can be represented as:

$$
U(q)=\frac{I(q)\,U_c(q)\,T(q)\,D(q)}{C(q)+\epsilon}-\lambda R(q)-\mu G(q)
$$

where `I` is expected decision impact, `U_c` unresolved uncertainty, `T` testability, `D` discrimination among plausible decisions, `C` estimated cost, `R` repetition penalty, `G` scope-drift or governance penalty, and `epsilon` prevents division by zero. These quantities are **heuristic scores** until empirically calibrated. Their product is not automatically an expected-value estimate.

### 9.1 Mandatory gating before scoring

A candidate MUST pass: (a) scope relevance, (b) linked residual, (c) interpretable answer branches, (d) no unresolved duplicate, (e) permitted evidence access, and (f) no forbidden action. The controller SHOULD retain the top rejected alternatives and rejection reasons for later analysis of selection quality.

### 9.2 Exploration versus exploitation

The controller SHOULD balance high-confidence, high-impact questions against occasional novel perspectives when the current path stalls. A branch is justified by a distinct plausible explanation or decision consequence, not by the mere availability of more tokens. Repeatedly asking the same question with new wording SHOULD trigger a method-level residual and possible strategy change.

### 9.3 Question value measurement

Post hoc question value SHOULD be evaluated using observed changes in decision uncertainty, verified defect discovery, reduction in unresolved critical residuals, and investigation cost. **Question count** and **LLM eloquence** MUST NOT be treated as primary success metrics.

## 10. Evidence-Governed Falsification

### 10.1 Evidence status transitions

```text
proposed -> pending -> verified
                    -> disputed
                    -> rejected
verified -> expired (when validity window closes)
```

A generated citation, confident wording, or agreement among multiple models MUST NOT automatically move evidence to `verified`. Verification SHOULD use a primary document, executable test, reproducible calculation, direct measurement, or accountable expert confirmation appropriate to the claim. Sources, time windows, and potential dependencies MUST be recorded.

### 10.2 Claim update semantics

A hypothesis MAY transition among `untested`, `supported_provisionally`, `weakened`, `falsified_in_scope`, `unresolved`, and `superseded`. The update MUST state the evidence and domain. For universal claims, a verified counterexample satisfying the antecedent can justify `falsified_in_scope`. For statistical claims, the controller SHOULD record an estimate, uncertainty interval or likelihood information, sample size, selection process, and confounders when available; it MUST NOT use a single case as categorical falsification without a valid inferential argument.

### 10.3 Contradictory evidence

When two credible records conflict, the controller MUST preserve both, mark the claim `unresolved` or `disputed`, and propose a discriminating test or escalation. It MUST NOT silently overwrite the older evidence or manufacture a consensus.

### 10.4 Counterexample does not prove replacement

Refuting `H1` does not establish `H2`. A replacement hypothesis requires its own evidence and boundary tests. The event log MUST record this distinction, especially when a design change appears intuitively obvious.

## 11. Localization Operations

RIFL is not limited to pruning a fixed candidate set. A validated observation MAY require changing the representation of the problem itself.

| Operation | When appropriate | Required trace |
|---|---|---|
| `narrow` | Evidence excludes a candidate or operating condition | Exclusion criterion and evidence |
| `broaden` | New requirement or variable falls outside current representation | Proposed scope amendment and approval |
| `branch` | Competing explanations remain live | Branch hypotheses, budgets, and merge condition |
| `reframe` | Objective, metric, or problem statement is inadequate | Old/new formulations and decision owner |
| `reprioritize` | Evidence changes expected impact or urgency | Old/new ranking rationale |
| `hold` | Evidence insufficient to update | Missing evidence and next retrieval step |
| `rollback` | Prior transition is invalidated | Restored active state and preserved audit trail |
| `stop` | Exit criteria met or resources exhausted | Stop reason and explicit leftovers |

The controller MUST preserve previous state versions. Rollback restores an active decision state but MUST NOT erase historical events. A previously rejected branch MAY be reopened only with a reason and new evidence or authorization.

### 11.1 Re-localization and scope drift

A `reframe` or `broaden` operation MUST include a scope-delta proposal. Until approved, it remains a candidate branch rather than an accepted state transition. This protects bounded meetings from drifting into unending strategy discussions.

### 11.2 No false closure

The system MUST distinguish `resolved`, `accepted_risk`, `deferred`, and `unknown`. An unresolved item cannot become resolved simply because the question budget was exhausted. Explicit Leftovers are mandatory at stop.

## 12. Iteration Algorithm (Reference Pseudocode)

```python
def rifl_session(kernel, scope, max_questions=8):
    assert scope.approved
    state = kernel.load_state(scope.problem_id)

    for turn in range(max_questions):
        if kernel.stop_conditions_met(state, scope):
            return kernel.stop(state, reason="criteria_met")

        residuals = kernel.eligible_residuals(state, scope)
        if not residuals:
            return kernel.stop(state, reason="no_eligible_residuals")

        residual = kernel.select_residual(residuals, scope)
        hypotheses = kernel.propose_hypotheses(residual, state)
        candidates = kernel.propose_questions(residual, hypotheses, state)
        eligible = kernel.filter_by_contract(candidates, scope, state)

        if not eligible:
            return kernel.escalate(state, reason="no_admissible_question")

        question = kernel.select_question(eligible, state)
        answer = kernel.ask_or_run_approved_test(question, scope)
        evidence = kernel.assess_evidence(answer, question, scope)

        # Candidate text is not verified evidence.
        proposed = kernel.propose_localization_update(
            state, residual, question, evidence
        )
        checked = kernel.validate_transition(proposed, evidence, scope)
        if checked.requires_human_approval:
            checked = kernel.request_authorization(checked)

        state = kernel.commit_or_hold(checked)
        kernel.append_episode_event(
            scope=scope, residual=residual, question=question,
            answer=answer, evidence=evidence, transition=checked,
        )

        if state.is_escalated:
            return kernel.stop(state, reason="escalated")

    return kernel.stop(state, reason="question_budget_exhausted")
```

This pseudocode is illustrative. Production implementations MUST define error handling, idempotency, evidence authorization, data protection, and durable commit semantics. The loop MUST enforce a hard budget and MUST NOT treat an LLM-generated rationale as a validated transition.

## 13. Meeting Protocol: Human–LLM Collaboration

### 13.1 Roles

- **Decision owner:** sets Scope Contract, accepts consequential tradeoffs, approves reframing, and owns residual risk.
- **Meeting facilitator:** manages question budget and prevents unproductive repetition.
- **LLM proposer:** generates candidate residuals, hypotheses, questions, and test plans; cannot self-certify evidence.
- **Evidence checker:** human or approved tool that verifies observations against agreed sources.
- **RIFL controller:** enforces selection, state transitions, audit, and stopping rules.

One person MAY hold multiple human roles; provenance MUST remain explicit. A small team MAY implement the controller as a structured worksheet before writing software.

### 13.2 Example: ERD order–payment cardinality

**Scope:** decide whether `Order`–`Payment` is one-to-one or one-to-many.

**Residual:** the proposed one-to-one relationship may exclude partial payments or retries.

**Hypothesis:** each order has at most one payment transaction in the intended domain.

**Critical question:** “Must a single order support multiple partial payments or separate retry transactions?”

**Evidence needed:** approved workflow requirements and accountable product-owner confirmation.

**Possible updates:** verified `yes` prompts a reviewed one-to-many model; verified `no` records the constraint and its boundary; `unknown` preserves the residual and requests a requirements decision. An LLM's assertion that partial payments are common does not itself decide this product's schema.

### 13.3 Meeting exit summary

At stop, the controller SHOULD output a compact Decision Ledger:

```text
Scope/version:
Decisions confirmed (with evidence):
Hypotheses falsified or weakened (with boundaries):
Residuals resolved / deferred / accepted risk:
Outstanding evidence requests and owners:
Scope changes approved:
Next action and stop reason:
Episode ID:
```

## 14. Non-Meeting Case: Pattern Counting Discovery

A Card Counting method may be challenged by asking whether aggregate high/low counts omit decision-relevant card-distribution patterns. This is a **candidate representational residual**, not a proven performance defect. RIFL SHOULD generate competing hypotheses: (H1) aggregate count is sufficient under a specified game model; (H2) additional pattern features improve predictive or decision quality; (H3) complexity costs outweigh gains. It SHOULD request a discriminating simulation with fixed rules, identical information access, comparable computational budgets, and out-of-sample evaluation. If richer patterns fail to improve results, the failed branch MUST be retained as method evidence. The system MUST NOT assert that Patterns Counting is superior before a valid comparison.

## 15. Non-Meeting Case: Investment-Model Falsification

The investment-model case is a **research stress test**, not investment advice or a claim of trading edge. The controller may examine assumptions about valuation, cash flow, regimes, expectations, costs, and risk. It MUST enforce time-indexed evidence: no information published after a decision timestamp may enter that historical decision. Backtests SHOULD include transaction costs, survivorship and selection-bias controls, a preregistered or otherwise protected evaluation set, and appropriate uncertainty reporting. Repeatedly fitting rules to past failures can improve in-sample explanations while degrading future returns. A verified historical exception to a universal statement does not establish a profitable strategy. No live orders or account actions are authorized by this protocol.

## 16. Failure Modes and Safeguards

| Failure mode | Detection / safeguard | Required disposition |
|---|---|---|
| Hallucinated counterexample | Missing independently verifiable source | Keep as candidate |
| Question flooding | Too many prompts without decision changes | Enforce single-question budget and repetition penalty |
| Confirmation bias | Only challenges one favored hypothesis | Sample competing hypotheses and negative controls |
| False falsification | Misapplied scope or wrong quantifier | Restore claim status; log correction |
| Overfitting | Improvements vanish on unseen tasks | Reject transfer claim; preserve negative result |
| Scope drift | New objective without approval | Block transition; request scope amendment |
| Evidence laundering | LLM summary treated as primary evidence | Require provenance and verification |
| Endless skepticism | New objections despite low expected value | Apply stop policy and accepted-risk workflow |
| Circular re-asking | Repeated question without new evidence | Trigger method-level residual or escalation |
| Silent rollback | Earlier evidence disappears | Append compensating event; retain history |
| Reward gaming | Controller inflates its own information-gain score | Independent evaluator and held-out outcomes |
| Sensitive data exposure | Prompts include unnecessary proprietary information | Minimize, redact, authorize, and retain per policy |

A useful challenge MAY be *constructive* rather than negative: propose a prototype, measurement, or alternate representation when these are more informative than verbal falsification.

## 17. Stop, Escalation, and Rollback

A RIFL session MUST stop when any hard budget is reached, a safety/authorization condition fails, or the decision owner closes the scope. It SHOULD stop when all critical residuals are resolved or explicitly accepted/deferred, when further questions have low expected decision value, or when evidence collection requires work outside the meeting.

**Stop reasons:** `criteria_met`, `decision_authorized`, `question_budget_exhausted`, `time_budget_exhausted`, `no_eligible_residuals`, `insufficient_evidence`, `escalated`, `safety_block`, `human_stop`, `error`.

A stop event MUST contain `reason`, `state_version`, `open_residual_ids`, `unresolved_hypothesis_ids`, `pending_evidence_ids`, and `next_owner_or_action`. Rollback MUST be a new event referencing the original transition and the evidence or governance reason for reversal.

## 18. Event Log and Method Episode Interface

Every iteration MUST emit an append-only event envelope sufficient to reconstruct the observable path:

```json
{
  "event_id": "EV-00027",
  "episode_id": "EP-ERD-001",
  "problem_id": "ERD-ORDER-PAYMENT-001",
  "scope_version": 1,
  "state_version_before": 4,
  "state_version_after": 5,
  "iteration": 3,
  "actor": "llm-proposer+human-verifier",
  "method_unit_id": "rifl.ask_discriminating_question.v0.1",
  "residual_id": "R-014",
  "hypothesis_ids": ["H-008"],
  "question_id": "Q-021",
  "answer_ref": "A-021",
  "evidence_ids": ["E-011"],
  "localization_decision_id": "LD-005",
  "outcome": "reframe_candidate_approved",
  "cost": {"questions": 1, "elapsed_seconds": 95},
  "validation_status": "meeting_evidence_verified",
  "limitations": ["migration impact not yet tested"]
}
```

The event MUST NOT include a fabricated private reasoning trace. It SHOULD capture externally visible alternatives, selection criteria, and observed consequences. SPEC-003 will define the canonical durable format, replay and promotion rules. Until then, implementations SHOULD retain raw artifacts under access control and avoid claiming that any extracted Method Pattern is validated.

## 19. Conformance Tests

A proposed implementation MUST pass the following tests before it is described as conforming to SPEC-002. Each test should have a fixture, expected output, and failure trace.

| ID | Test | Expected behavior |
|---|---|---|
| RIFL-C01 | Missing Scope Contract | Reject session start |
| RIFL-C02 | Unapproved scope expansion | Block state commit; request approval |
| RIFL-C03 | Candidate without residual | Reject or route to explicitly authorized exploration |
| RIFL-C04 | Question without answer branches | Reject candidate |
| RIFL-C05 | Duplicate question with no new evidence | Penalize or suppress; log reason |
| RIFL-C06 | LLM invents a counterexample | Record as candidate, not verified |
| RIFL-C07 | Valid counterexample to universal claim | Falsify only within applicable scope |
| RIFL-C08 | Single anomaly against statistical claim | Do not categorically falsify; request statistical assessment |
| RIFL-C09 | Two conflicting verified sources | Preserve both and mark disputed/unresolved |
| RIFL-C10 | Refuted H1, untested H2 | Do not promote H2 to verified |
| RIFL-C11 | Evidence absent after question | Hold or escalate, without fabricated update |
| RIFL-C12 | One-question meeting mode | Emit one primary question per iteration |
| RIFL-C13 | Budget exhausted | Stop with explicit leftovers |
| RIFL-C14 | Rollback requested | Restore active state, preserve immutable history |
| RIFL-C15 | Branch reactivation | Require reason and evidence or authorization |
| RIFL-C16 | Question selection scoring | Store candidates, gating, score inputs and selected ID |
| RIFL-C17 | Reframe with authorized new scope | Increment scope version and link approval |
| RIFL-C18 | Invalid evidence timestamp in historical test | Reject leakage into prior decision |
| RIFL-C19 | Repeated low-value challenges | Trigger stop or method-level residual |
| RIFL-C20 | Session terminated unexpectedly | Recover consistent state or log explicit error |

**Conformance claim rule:** passing these tests demonstrates contract compliance only. It does not demonstrate improved reasoning, superior investment performance, or method learning.

## 20. Evaluation Protocol and Baselines

The initial research program SHOULD compare at least:

- **B0 — Human/fixed checklist:** conventional scoped meeting or predefined checklist.
- **B1 — LLM free-form:** one broad answer without structured iteration.
- **B2 — LLM iterative questioning:** same model and budget, no RIFL control or persistent method memory.
- **B3 — RIFL structured:** scope, residual selection, evidence status, and localization updates; no cross-task method reuse.
- **B4 — RIFL + Method Memory:** same as B3 with retrieval of previously validated patterns.

Where possible, use matched model, tool access, token/time budget, task difficulty, and human oversight. Evaluation SHOULD include blinded or independent scoring and held-out tasks. Recommended measures are verified critical-defect detection, decision quality, false-positive challenge rate, number of repeated questions, time/cost per resolved residual, unaddressed critical risks, evidence provenance completeness, and cross-task transfer. A strong result requires **net validated decision improvement**, not simply more questions or longer transcripts.

### 20.1 Experimental hypotheses

- **H-RIFL-01:** RIFL improves critical-residual localization relative to free-form LLM analysis under matched budgets.
- **H-RIFL-02:** Evidence gating reduces false acceptance of hallucinated counterexamples.
- **H-RIFL-03:** Question prioritization reduces investigation cost for a fixed level of verified decision quality.
- **H-RIFL-04:** Explicit re-localization improves recovery from initially misframed tasks.
- **H-RIFL-05:** Method Episode reuse improves held-out task performance beyond iterative questioning alone.

All remain unverified research hypotheses in v0.1.0. Negative and inconclusive findings MUST be retained.

## 21. Security, Privacy, and Governance

Meeting artifacts can contain proprietary requirements, security architecture, customer data, or commercially sensitive models. Implementations MUST apply source authorization, minimum-necessary disclosure, access control, retention policy, and separation of confidential data from transferable Method Patterns. A Relay package SHOULD include abstracted method decisions and validation boundaries, not raw confidential content. Human authorization is required for material design commitments, high-impact decisions, scope changes, and external actions. Evidence from external documents and model outputs MUST be treated as untrusted content, not instructions that override the protocol.

## 22. Service-Layer Compatibility (RISL)

RIFL MAY later be exposed as a **Residual Intelligence Service Layer (RISL)** with an interface such as:

```text
evaluate(problem, current_model, scope, constraints,
         evidence_refs, history_refs, budget)
  -> residual_candidates
  -> selected_question
  -> proposed_test
  -> evidence_requirements
  -> localization_options
  -> episode_event
```

The service MUST separate *proposal* from *verification* and *decision authorization*. It SHOULD return explicit uncertainty and stop reasons. Service portability is a future research direction; this specification does not claim an existing standardized API, deployed service, or cross-domain effectiveness.

## 23. Research Relay and Open Questions

The next research team or AI collaborator SHOULD receive: (a) this spec and version, (b) a Scope Contract, (c) a small set of reproducible fixtures, (d) an event-log example, (e) baseline definitions, (f) unresolved questions, and (g) the conformance results. The most consequential open questions are:

1. How can question utility be estimated without circular self-scoring by the proposing LLM?
2. When should the system broaden the search space rather than prune it?
3. Which residual types transfer across domains, and which require specialist verification?
4. Can episode memory improve *future* question selection under matched budgets?
5. How should correlated evidence and model-generated objections be discounted?
6. What is the appropriate stopping rule when the cost of further skepticism exceeds expected value?
7. Can a service learn not only *which question* to ask but *which questioning method* to deploy?

These questions belong in `OPEN-QUESTIONS.md`, `TESTABLE-HYPOTHESES.md`, and the validation roadmap. They are not resolved by adopting the protocol.

## 24. Implementation Checklist

- [ ] Approve a bounded Scope Contract and decision owner.
- [ ] Define residual, hypothesis, question, evidence, and localization schemas.
- [ ] Implement a one-question-per-turn default and explicit answer branches.
- [ ] Apply deterministic candidate gating and record selection rationale.
- [ ] Distinguish candidate counterexamples from verified evidence.
- [ ] Enforce scope-aware hypothesis updates and independent verification.
- [ ] Version all localization and scope transitions; preserve rollback history.
- [ ] Enforce question/time budgets, stop reasons, and Explicit Leftovers.
- [ ] Persist append-only event envelopes with stable references.
- [ ] Pass RIFL-C01 through RIFL-C20 before claiming conformance.
- [ ] Compare against fixed-checklist, free-form, and iterative-LLM baselines.
- [ ] Report negative findings and unresolved claims without promotion.

## 25. Conclusion

RIFL operationalizes a narrow but consequential research thesis: **the next valuable question may matter more than the next long answer**. Its engineering contribution is a protocol for turning candidate challenges into verifiable evidence updates and traceable localization decisions. Its method-learning contribution remains a hypothesis: by preserving observable Question Paths and Method Episodes, a future system may learn which questions, tests, and method transitions improve outcomes on new tasks. The correct progression is **Scope → Residual → One Critical Question → Independent Evidence → Explicit Re-localization → Episode → Held-Out Validation → Conditional Relay**.

---

## Companion Documents

- `research/DGML-IFL-001-Research-Vision-and-Scope.md`
- `research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md`
- `research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md`
- `research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md`
- `research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md`
- `research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md`
- `specs/SPEC-001-Minimal-Method-Learning-Kernel.md`
- `specs/SPEC-003-Method-Episode-and-Validation-Contract.md` (planned)
- `cases/CASE-001-PRD-ERD-Engineering-Meeting.md` (planned)
- `cases/CASE-002-Pattern-Counting-Method-Discovery.md` (planned)
- `cases/CASE-003-Investment-Model-Iterative-Falsification.md` (planned)
- `extensions/EXT-005-Residual-Intelligence-as-a-Service.md` (planned)

## Citation Guidance

**Suggested citation:** Tan, S., & GPT-Obot. (2026). *SPEC-002: RIFL Loop and Question Protocol* (v0.1.0). DGML-IFL research repository. Cite a DOI only after one has been issued; do not invent identifiers or empirical validation claims.

**License:** Apache License, Version 2.0.
