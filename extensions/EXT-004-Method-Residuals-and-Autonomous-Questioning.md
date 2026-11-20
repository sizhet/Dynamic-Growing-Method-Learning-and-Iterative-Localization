# EXT-004 — Method Residuals and Autonomous Questioning

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** `EXT-004-Method-Residuals-and-Autonomous-Questioning.md`  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Exploratory extension; proposed mechanisms and testable hypotheses, not validated performance claims  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Companions:** DGML-IFL-001–006; SPEC-001–003; CASE-001–003; EXT-001–003  
**Research lineage:** AQSI; SIF; CDE; UCPSF; OCSRE; UIERU; ISGFTR; Method Learning / MTE

---

## Abstract

A method-learning system should not merely answer the questions it is given. It should identify **which question is worth asking next**, determine whether the question is answerable with available evidence, observe what the answer changes, and learn from the resulting path. This extension investigates **Method Residuals**—gaps, failures, uncertainties, mismatches, and opportunity costs in a method's selection, execution, evaluation, or transfer—and **Autonomous Questioning** as a bounded strategy for localizing and reducing them.

The proposed approach connects Autonomous Questioning Structural Intelligence (AQSI) to DGML-IFL's Residual-Driven Iterative Falsification and Localization (RIFL). An LLM supplies hypotheses, counterexample candidates, and discriminating questions; explicit SI structures track scope, evidence provenance, decision impact, residual state, method versions, and persistent episodes. The research hypothesis is that learning to select **consequential questions** may improve future problem-solving more than merely generating longer explanations or larger sets of questions. That hypothesis requires controlled experiments, not introspective claims about LLM internals.

The extension defines a residual taxonomy, a question lifecycle, an evidence-aware selection policy, method-level and meta-method-level learning loops, stopping and reopening rules, and an incremental engineering plan. It deliberately avoids unrestricted self-questioning, treating LLM-generated objections as established facts, and conflating retrospective narratives with measured learning.

**Keywords:** method residual; autonomous questioning; RIFL; AQSI; active inquiry; falsification; information gain; question scoring; localization; method episode; calling path; evidence provenance; method learning; relay.

---

![Fig-003: LLM-SI Implicit-Explicit Bridge](../figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

*Hypothesized interface from LLM-generated candidate reasoning and questions to SI-structured, evidence-traceable method artifacts.*

---

## 1. Research Motivation

Many professional tasks have an explicit scope but an incomplete problem formulation. A PRD meeting may omit a lifecycle state; an ERD review may assume a one-to-one relation that breaks under retries; an algorithm may compress away a consequential distinction; an investment hypothesis may fit historical examples while lacking out-of-sample value. In each case, asking *one well-selected question* can change the model more than producing a long list of general recommendations.

DGML-IFL therefore asks a second-order question: **Can the system learn how to find its next best question?** This is not equivalent to asking an LLM to generate many questions. It requires recording the alternatives considered, the reasons for selection, the evidence obtained, the localization update, the costs incurred, and whether a similar questioning policy improves later tasks.

The motivating observation is a plausible complementarity: LLMs often possess broad implicit competence for suggesting questions and counterexamples, while explicit SI mechanisms can preserve decision state, audit evidence, control exploration, and compare paths. Neither component alone guarantees reliable improvement.

### 1.1 Scope

In scope:

- Residual detection at the problem, method, control, evidence, and transfer levels.
- Generation, deduplication, prioritization, testing, and retirement of questions.
- Question selection as an explicit, versioned method policy.
- Differentiation of counterexample proposals from verified falsification.
- Method Episode records that capture questions and their downstream effects.
- Bounded autonomous inquiry with budgets, stopping conditions, and human oversight.
- Cross-task evaluation of question policies and Method Patterns.

Out of scope for v0.1.0:

- Claims that LLMs can read their own hidden reasoning mechanisms.
- Unbounded self-directed research, autonomous financial trading, or unrestricted tool use.
- Treating all uncertainty as removable through dialogue alone.
- Equating the number of generated questions with intelligence or progress.
- Production-grade distributed agents or fully autonomous policy self-modification.

## 2. Definitions and Distinctions

**Residual:** A decision-relevant mismatch between a current representation, prediction, method behavior, evidence state, or objective and what is required or observed. A residual can be observed, inferred, or merely suspected; its status must be recorded.

**Method Residual:** A residual attributable to the method or its use, rather than solely to the external problem. Examples include selecting an inapplicable method, omitting a discriminating test, using a stale scoring policy, or transferring a method beyond its validated boundary.

**Question Candidate:** A proposed information-seeking or hypothesis-discriminating action, with an explicit target, possible outcomes, evidence plan, and estimated cost.

**Critical Question:** A selected candidate whose plausible answers could materially alter a decision, hypothesis status, localization, or next method action.

**Autonomous Questioning:** A controlled process that proposes and selects questions based on current residuals and feedback. It does not imply unrestricted autonomy or a conscious questioning subject.

**Question Policy:** A reusable rule or learned strategy for deciding which question to ask, when to ask it, how to test it, and when to stop.

**Question Path:** The observed sequence of question selections, answers, tests, evidence updates, and resulting state transitions. It is a subset of a Calling Path and belongs in a Method Episode.

**Method Learning:** Demonstrable improvement in future method selection, adaptation, composition, or transfer under independent evaluation. Logging a good question is memory; learning requires evidence of better future behavior.

## 3. Taxonomy of Method Residuals

| Residual class | Diagnostic question | Possible next action |
|---|---|---|
| **Representation** | What consequential distinction is missing from the model? | Reframe, split a variable, add a state |
| **Applicability** | Does the selected method fit this context? | Check preconditions, substitute method |
| **Evidence** | Which claim is unsupported, stale, or correlated with its alleged proof? | Seek independent source or test |
| **Discrimination** | Can current evidence distinguish competing hypotheses? | Design a differentiating experiment |
| **Execution** | Where did the method fail despite valid preconditions? | Localize failure, debug, rollback |
| **Control** | Is the system selecting poor questions or stopping incorrectly? | Compare and revise question policy |
| **Composition** | Are individually sound methods incompatible when combined? | Test interfaces, ordering, dependencies |
| **Transfer** | Which source-task assumptions fail in the new task? | Restrict applicability, revalidate |
| **Efficiency** | Is additional inquiry worth its cost? | Stop, defer, or choose cheaper test |
| **Governance** | Who is authorized to change the model, metric, or policy? | Escalate, freeze, audit |

Residuals may overlap. The system should preserve multiple hypotheses about their origin rather than prematurely assigning a single cause. A question may expose a previously unknown residual class; taxonomy is a starting aid, not a closed ontology.

### 3.1 Residual status

Each residual should be labeled as one of: `suspected`, `observed`, `verified`, `resolved`, `deferred`, or `reopened`. These labels describe the evidence and workflow state, not metaphysical certainty. A resolved residual can reopen if new evidence invalidates its resolution.

## 4. Questioning as a Localization Operation

A conventional search process chooses among candidates in a fixed space. RIFL may also change the search space itself: it can narrow a hypothesis set, branch into alternatives, broaden the scope, change the representation, or redefine the question being solved.

Let the current working state be

$$
X_t=(P_t,S_t,M_t,E_t,H_t,C_t),
$$

where $P$ is the problem formulation, $S$ the task state, $M$ the active method structure, $E$ the evidence ledger, $H$ the event history, and $C$ the control policy and budget. A question action $q_t$, followed by an observed or verified result $o_t$, may induce

$$
(X_t,q_t,o_t)\longrightarrow (X_{t+1},\Delta L_t),
$$

where $\Delta L_t$ is a traceable localization change. The change can be `NARROW`, `BROADEN`, `BRANCH`, `REFRAME`, `ROLLBACK`, `CONFIRM`, `DEFER`, or `STOP`.

A question is not useful merely because it produces an answer. Its value depends on whether it produces credible evidence, changes a consequential decision, reduces uncertainty, reveals an overlooked branch, or establishes that further inquiry is not worthwhile.

### 4.1 The one-question discipline

For bounded engineering meetings, the default protocol is:

> One Residual → One Critical Question → One Evidence Update → One Re-localization.

This is a scheduling heuristic, not a ban on multiple tests. Some questions require parallel evidence collection; some decisions require asking a small batch to avoid confounding. The key is to make each question's expected and actual contribution visible.

## 5. The RIFL–AQSI Question Lifecycle

A proposed minimal lifecycle is:

1. **Scope:** Establish decision objective, constraints, evidence cut-off, authorized actions, and stopping criteria.
2. **Detect:** Identify candidate residuals and their provenance.
3. **Hypothesize:** Generate competing explanations, including the possibility that no material residual exists.
4. **Question:** Generate candidate counterexamples, clarifying questions, and discriminating tests.
5. **Score:** Estimate impact, uncertainty, testability, novelty, risk, and cost.
6. **Select:** Choose one or a bounded batch, recording rejected alternatives.
7. **Verify:** Obtain evidence from a trusted human, tool, formal proof, simulation, or appropriately designed measurement.
8. **Localize:** Update hypotheses, problem state, and method choices with explicit reasons.
9. **Record:** Append events to the Method Episode, including negative and null results.
10. **Continue or stop:** Decide whether further questioning is justified; reopen only on new evidence or a changed objective.

The loop must not silently transform an LLM-generated answer into a verified observation. If a question cannot currently be tested, it can remain an unresolved challenge or motivate an experiment, rather than forcing a binary conclusion.

## 6. Selecting the Next Question

A practical question policy should optimize **expected decision value**, not eloquence or raw question count. A conceptual utility model is

$$
U(q\mid X_t)=\mathbb{E}[\Delta V_{\mathrm{validated}}\mid q,X_t]
-\lambda_c\,\mathrm{Cost}(q)
-\lambda_r\,\mathrm{Risk}(q)
-\lambda_d\,\mathrm{Duplication}(q).
$$

Here $\Delta V_{\mathrm{validated}}$ represents the expected value of evidence-backed improvement in the decision or subsequent method selection. It is not assumed to be directly observable or accurately estimated by an LLM. The coefficients are explicit policy parameters, not universal constants.

### 6.1 Lightweight scoring approximation

For an initial prototype, score each question on bounded ordinal scales:

| Dimension | Question |
|---|---|
| Decision impact | Would different credible answers change a real decision? |
| Uncertainty | Is the answer currently unresolved? |
| Discriminating power | Would it distinguish live competing hypotheses? |
| Testability | Is a credible check available? |
| Novelty | Does it add information not already in the episode? |
| Evidence independence | Would the proposed test avoid circular support? |
| Cost and risk | Is the expected gain proportionate to time, money, and harm? |

Use a transparent weighted score initially. Compare it with a fixed checklist, random selection, and LLM-only ranking. Do not tune weights against the final held-out evaluation set.

### 6.2 High-confidence counterexamples

A **verified counterexample** to a universal claim can be decisive within the claim's stated domain. However, a convincing counterexample narrative is not equivalent to a verified counterexample; statistical hypotheses rarely admit simple logical falsification; and refuting one model does not establish that a replacement model is superior. Question scoring must reflect these distinctions.

## 7. Learning the Question Policy

This extension proposes three learning levels:

**L0 — Question generation:** An LLM suggests questions and a human selects them. No claim of autonomous method learning.

**L1 — Bounded selection:** A transparent policy ranks candidates; the system records selections and outcomes, with human review for consequential decisions.

**L2 — Evidence-gated policy adaptation:** The system proposes changes to ranking, question templates, or branching rules based on prior episodes; proposed changes are evaluated on held-out tasks before promotion.

A more ambitious **L3 — Transferable questioning patterns** remains an extension: the system extracts conditional policies that improve question selection in different task families without importing invalid domain assumptions.

### 7.1 Example candidate Method Pattern

```yaml
pattern_id: QP-ONE-TO-MANY-LIFECYCLE-v0
trigger:
  task_family: entity_relationship_design
  suspected_residual: assumed_one_to_one_relation
question_strategy:
  - ask_about_retries
  - ask_about_partial_completion
  - ask_about_reversals_or_refunds
verification:
  required: stakeholder_confirmation_or_product_spec
promotion_status: candidate
applicability_boundary:
  - transactional_entities_with_lifecycle_events
known_failures:
  - purely_static_one_to_one_reference_data
```

This is a candidate pattern, not an experimentally validated one. Promotion requires evidence that it improves future decisions over relevant baselines.

## 8. Meta-Residuals: When the Questioning Method Fails

A question-selection policy can itself develop residuals. For example:

- **Repetition:** The system asks semantically equivalent questions.
- **Over-falsification:** It repeatedly challenges settled decisions without new evidence.
- **Easy-question bias:** It favors easily answered questions over consequential but difficult tests.
- **Confirmation bias:** It chooses questions that support a favored explanation.
- **Question flooding:** It overwhelms human decision makers.
- **Proxy gaming:** It maximizes an internal information-gain score without improving actual outcomes.
- **Scope drift:** It expands inquiry beyond the authorized objective.
- **Premature convergence:** It stops after an apparently strong but unverified answer.

A meta-level RIFL loop may investigate these failures. However, the controller proposing a change must not be the sole evaluator of its own improvement. Preserve independent evaluation, fixed outcome metrics, versioned policies, and rollback.

## 9. Example A — PRD / ERD Engineering Meeting

**Scope:** Decide whether an order-to-payment relation can be modeled as one-to-one.

**Initial assumption:** Every order has exactly one payment.

**Residual:** Payment retries, partial payments, or refunds may imply multiple payment-related events.

**Critical question:** “Must the product support multiple payment attempts, partial captures, or partial refunds for one order?”

**Evidence plan:** Confirm with product requirements, payment provider behavior, and domain owner; distinguish attempts, captures, refunds, and settlements rather than conflating them.

**Possible localization updates:**

- If verified requirements include multiple attempts, reject the one-payment-attempt-per-order assumption and revise the relevant relationship.
- If requirements explicitly exclude those flows, retain the simplified model within the stated scope and document the limitation.
- If requirements are undecided, preserve the unresolved branch and request a product decision.

**Method residual:** Did the reviewer ask the lifecycle question early enough, or waste time on low-impact naming conventions? A later episode can test whether a lifecycle-first questioning pattern improves review efficiency.

## 10. Example B — Card Counting to Pattern Counting

**Scope:** Evaluate whether a coarse card-count representation preserves all information needed for a specified prediction or decision task.

**Residual:** Distinct underlying card compositions may map to the same coarse count yet imply different conditional distributions or optimal decisions.

**Discriminating question:** “Can two states with identical coarse counts but different compositions produce materially different target probabilities under the same rules?”

**Evidence plan:** Construct exact finite-deck counterexamples or simulations with controlled rules, then compare predictive and decision performance.

**Localization update:** If the counterexample is verified, the coarse representation is insufficient for the specified target; this does **not** establish that arbitrary temporal patterns improve performance. New representations must be tested for incremental value, complexity, and out-of-sample robustness.

**Method-learning target:** Learn a transferable strategy: *challenge an information compression by searching for distinct source states with the same representation but different target outcomes*.

## 11. Example C — Investment Model Iterative Falsification

**Scope:** Study whether a model-revision procedure improves predictive performance in a time-respecting experimental setting; not to prescribe securities or promise returns.

**Initial model:** Valuation and growth factors.

**Residual candidates:** Value traps, industry regime dependence, market expectations already priced in, transaction costs, look-ahead leakage, multiple-testing bias.

**Critical question example:** “Does the apparent advantage persist when every feature is restricted to information actually available at the decision date, with costs and a held-out time period?”

**Evidence plan:** Use point-in-time data, predeclared evaluation criteria, transaction cost assumptions, temporal holdouts, and a locked final test set.

**Method residual:** A question policy that repeatedly explains historical failures may produce an impressive narrative but no genuine predictive advantage. Evaluate question policies by future research efficiency and held-out model performance, not retrospective coherence.

## 12. Minimal Data Contracts

The first implementation can use JSONL event logs plus SQLite indexes. Suggested records:

```json
{
  "episode_id": "EP-0001",
  "turn_id": "T-0003",
  "scope_id": "ERD-PAYMENT-01",
  "residual_id": "R-0002",
  "residual_status": "suspected",
  "hypothesis_ids": ["H-ONE-TO-ONE"],
  "question_id": "Q-0007",
  "question_text": "Can one order have multiple payment attempts?",
  "selection_policy_version": "QP-v0.1.0",
  "candidate_alternatives": ["Q-0005", "Q-0006"],
  "predicted_decision_impact": "high",
  "evidence_refs": [],
  "evidence_status": "pending",
  "localization_before": "one_payment_per_order",
  "localization_after": null,
  "action": "request_verification",
  "cost_units": 1,
  "outcome_verified": false
}
```

Required invariants:

1. Every promoted conclusion references evidence or a valid formal derivation.
2. Every question has an explicit scope and intended decision impact.
3. Proposed counterexamples remain separate from verified ones.
4. Every localization update records before/after state and justification.
5. Every policy modification is versioned and reversible.
6. A historical episode is append-only; active policies may change without rewriting history.
7. A method pattern carries applicability boundaries and failure cases.
8. The system can return `unknown`, `defer`, or `stop` without fabricating closure.

## 13. Reference Control Loop

```python

def rifl_question_step(state, generator, scorer, verifier, ledger):
    assert state.scope_is_valid()
    if state.budget_exhausted() or state.stop_condition_met():
        return state.stop_with_reason()

    residuals = state.get_active_residuals()
    candidates = generator.propose_questions(state, residuals)
    candidates = filter_scope_duplicates_and_unsafe_actions(candidates, state)

    if not candidates:
        return state.defer_or_stop("no_valid_question")

    selected = scorer.rank(candidates, state)[0]
    ledger.append_question_selection(state, selected, candidates)

    evidence = verifier.request_or_execute(selected, state)
    ledger.append_evidence(evidence)

    if evidence.status == "verified":
        next_state = apply_supported_localization_update(state, selected, evidence)
    else:
        next_state = state.record_unresolved_challenge(selected, evidence)

    ledger.append_transition(state, next_state)
    return next_state
```

The functions are illustrative interfaces, not a complete executable implementation. Tool execution, permissions, validation, and budgets must be supplied by the host system. In particular, the LLM generator cannot label its own unsupported claim as verified evidence.

## 14. Experimental Design

### 14.1 Baselines

| Arm | Question strategy | Memory / adaptation |
|---|---|---|
| A | Human-only or established expert checklist | Existing workflow |
| B | LLM open-ended analysis | No structured episode |
| C | LLM one-question-at-a-time | No persistent method memory |
| D | Fixed RIFL question templates | Event log only |
| E | RIFL with explicit question scoring | Event log; fixed policy |
| F | RIFL with episode retrieval | Retrieval; fixed policy |
| G | RIFL with evidence-gated policy adaptation | Learned candidate patterns; independent evaluation |

Use matched task information, tool access, human intervention rules, and budgets where feasible. Report total cost and time, not merely per-question token count.

### 14.2 Primary metrics

- **Validated decision improvement:** Difference in independently assessed task outcomes.
- **Critical residual recall:** Fraction of seeded or expert-confirmed consequential issues discovered.
- **False challenge rate:** Unsupported or incorrect objections presented as consequential.
- **Time to consequential discovery:** Time or tokens until a verified issue changes a decision.
- **Question efficiency:** Validated impact per question and per unit cost.
- **Duplication and scope-drift rate:** Repeated or unauthorized inquiry.
- **Calibration:** Alignment between predicted question value and observed outcomes.
- **Transfer gain:** Improvement on new task families relative to no-memory and fixed-policy controls.

A system may improve question efficiency while worsening decision quality; report both rather than combining them into a single opaque score.

### 14.3 Evaluation safeguards

Pre-register task families and metrics where possible; reserve held-out tasks; avoid using the same LLM's self-ratings as the only ground truth; blind expert reviewers to treatment arms when practical; preserve null and negative results; test sensitivity to model version and question budget; report uncertainty intervals and failure cases.

## 15. Testable Hypotheses

**H1 — Consequential-question advantage.** Under matched budgets, RIFL question selection identifies more verified decision-changing residuals than unrestricted long-form LLM analysis.

**H2 — Evidence gating.** Explicit evidence-status controls reduce false model revisions without materially reducing discovery of genuine issues.

**H3 — Question memory.** Recording and retrieving prior question paths reduces duplication and time to discovery on related but unseen tasks.

**H4 — Policy adaptation.** Evidence-gated adaptation of question selection improves held-out performance over fixed RIFL policies.

**H5 — Transfer with boundaries.** Conditional question patterns transfer between task families more reliably than unrestricted reuse of complete question sequences.

**H6 — Meta-residual correction.** Monitoring repetition, scope drift, and premature convergence improves overall inquiry efficiency.

**H7 — Stopping quality.** An explicit stop/defer policy reduces unnecessary questioning without increasing consequential missed residuals beyond a predeclared tolerance.

**H8 — Question-first vs answer-first.** For scoped engineering reviews, a question-first protocol produces more traceable decisions per unit cost than answer-first prompting; the effect may depend on task complexity and reviewer expertise.

Each hypothesis must be treated as falsifiable and potentially false. The extension is valuable even if only a subset survives evaluation.

## 16. Conformance Requirements

| ID | Requirement |
|---|---|
| AQ-01 | Every question is linked to a scoped residual or explicit exploration objective. |
| AQ-02 | Question candidates preserve their generation provenance. |
| AQ-03 | Duplicate questions can be detected or explicitly justified. |
| AQ-04 | Selection scores and policy versions are logged. |
| AQ-05 | Unanswered questions are not recorded as resolved. |
| AQ-06 | LLM-generated objections default to candidate status. |
| AQ-07 | Verified evidence has an identifiable source and verification method. |
| AQ-08 | Contradictory evidence triggers review rather than silent overwrite. |
| AQ-09 | Localization changes record before/after states. |
| AQ-10 | Reframing or scope broadening is visible and authorized. |
| AQ-11 | The system can defer an untestable question. |
| AQ-12 | Question budgets and stopping conditions are enforced. |
| AQ-13 | Failed branches remain in immutable episode history. |
| AQ-14 | Policy evolution is separated from its independent evaluation. |
| AQ-15 | Promoted Method Patterns include applicability boundaries. |
| AQ-16 | A revoked pattern is not silently reused. |
| AQ-17 | Held-out evaluation tasks are not used to tune policies. |
| AQ-18 | Performance reports include costs, null results, and negative outcomes. |
| AQ-19 | Human approvals and tool permissions are respected. |
| AQ-20 | A receiving Relay system rechecks context and evidence requirements. |

## 17. Failure Modes and Boundaries

**Fluent falsification without facts.** LLMs can invent persuasive counterexamples. Mitigation: independent verification and explicit evidence states.

**Question proliferation.** More questions may obscure the main decision. Mitigation: impact-based selection, deduplication, budgets, and stop rules.

**Overfitting the inquiry policy.** A strategy optimized for one benchmark may fail elsewhere. Mitigation: holdouts, cross-family transfer tests, and versioned rollback.

**Metric capture.** A question policy may learn to maximize its own score. Mitigation: external outcome metrics and evaluator independence.

**Over-pruning.** A counterexample to a broad claim may be misapplied to all narrower versions. Mitigation: precise claim scopes and conditional revisions.

**Unbounded recursion.** Asking why a question was selected can recursively generate further questions. Mitigation: depth limits, cost budgets, and explicit meta-inquiry triggers.

**Evidence dependence.** Several apparently independent LLM critiques may share the same assumptions. Mitigation: source diversity, direct tests, and dependence-aware confidence.

**Unsafe autonomy.** Questions can imply consequential external actions. Mitigation: separate inquiry from execution authority, with human approval for high-impact actions.

## 18. Lightweight Implementation Roadmap

**Phase 0 — Manual RIFL protocol:** Use a structured meeting sheet with scope, one critical question, evidence status, and localization update. Compare against ordinary open-ended discussion.

**Phase 1 — Question ledger:** Implement JSONL episodes, residual identifiers, deduplication, and a fixed transparent question-ranking policy.

**Phase 2 — Memory retrieval:** Retrieve prior episodes and candidate question patterns; evaluate whether retrieval improves unseen-task outcomes.

**Phase 3 — Policy adaptation:** Permit bounded proposals to modify ranking weights or templates; promote only after independent validation and preserve rollback.

**Phase 4 — AQSI / Collective Relay:** Explore transfer of question strategies across teams or agents, with evidence, context, and governance contracts. This phase is contingent on earlier evidence, not a v0.1.0 commitment.

## 19. Relationship to the DGML-IFL Research Program

- **DGML-IFL-001** supplies the research vision and scope boundaries.
- **DGML-IFL-002** defines dynamic, growing, compositional, iterative, and consolidating method learning.
- **DGML-IFL-003** defines the proposed LLM–SI implicit–explicit collaboration.
- **DGML-IFL-004** supplies the core RIFL falsification and localization framework.
- **DGML-IFL-005** defines Calling Paths, Method Episodes, and Method Patterns.
- **DGML-IFL-006** supplies the lightweight engineering and relay roadmap.
- **SPEC-001** defines the minimal kernel interfaces; **SPEC-002** the question protocol; **SPEC-003** the episode and validation contract.
- **EXT-001** studies evolving control and scoring; **EXT-002** growing method graphs and servo-branching; **EXT-003** recursive learning and collective relay.
- **AQSI** motivates autonomous question generation, while this extension focuses on evidence-gated question selection and the measurable learning of questioning policies.

The relationship is conceptual and architectural; it does not assert that these repositories already constitute a tested integrated system.

## 20. Open Questions for Relay

1. How should a residual be represented when the problem formulation itself is unstable?
2. Can we estimate the value of a question without an expensive oracle or self-confirming LLM judge?
3. When should a system broaden the search instead of pruning a failed hypothesis?
4. Which question patterns are domain-general, and which encode hidden domain assumptions?
5. How can evidence dependence be modeled in multi-LLM questioning?
6. Can the system learn a calibrated `STOP` policy without suppressing rare high-impact residuals?
7. How should conflicting stakeholder objectives alter question priority?
8. What is the minimal evidence required to promote a question strategy to a Method Pattern?
9. How should question-policy evolution be governed when the evaluation criteria themselves change?
10. Can method-residual monitoring improve long-horizon research tasks without exploding complexity?
11. What forms of negative or null-result episodes are most useful for later transfer?
12. Which improvements persist when the underlying LLM is changed or upgraded?

## 21. Proposed Relay Package

A downstream experiment should provide:

- A scoped task set and frozen evaluation criteria.
- Question-policy version and prompts or selection rules.
- Residual taxonomy and labeling instructions.
- Full question candidate lists, selections, and discarded alternatives.
- Evidence provenance, verification status, and uncertainty.
- Before/after localization states and decision impacts.
- Append-only Method Episodes with negative results.
- Baseline comparison, cost accounting, and held-out results.
- Extracted Method Patterns with applicability and failure boundaries.
- Explicit leftover issues and a recommendation to promote, defer, revise, or reject the hypothesis.

A successful Relay is not a persuasive report alone. It is a reproducible package that allows another investigator to test whether the question strategy works in a different setting.

## 22. Conclusion

Autonomous Questioning offers a concrete route from LLM-generated knowledge to explicit, testable method learning. The key unit is not a long answer or a large list of objections; it is a **consequential question whose evidence changes a traceable localization state**. A Method Residual reveals where inquiry may be needed; RIFL organizes the question–evidence–update cycle; Method Episodes preserve the path; and independent evaluation determines whether a reusable questioning strategy deserves promotion.

The long-term research opportunity is to learn **where to question, what to test, when to branch, and when to stop**. The near-term engineering opportunity is much smaller: implement a bounded, auditable question loop for scoped professional tasks and compare it against simple baselines. Growth, recursion, and collective relay should follow demonstrated value, not precede it.

> **Find the residual. Ask the consequential question. Verify what changes. Preserve the path. Learn the next question only when future evidence shows improvement.**

---

### Suggested Citation

Tan, Sizhe, and GPT-Obot. (2026). *Method Residuals and Autonomous Questioning*. DGML-IFL Research Relay Piece, Extension EXT-004, version 0.1.0. Apache License 2.0.

### Document Status

This document proposes a research agenda and engineering contracts. No performance improvement, autonomous learning, or transfer capability is claimed as experimentally established by this text.
