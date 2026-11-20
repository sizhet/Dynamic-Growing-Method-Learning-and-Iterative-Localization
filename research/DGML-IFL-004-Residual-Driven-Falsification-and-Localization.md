# DGML-IFL-004 — Residual-Driven Falsification and Localization

**Research series:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Version:** 0.1.0 — Research Relay Piece  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**Status:** Proposed architecture and testable research hypotheses; not a validated performance claim  
**License:** Apache-2.0

## Abstract

Large language models (LLMs) can produce many plausible answers, objections, hypotheses, and design alternatives, yet broad, one-shot responses frequently diffuse attention rather than resolve a bounded engineering decision. This paper proposes **Residual-Driven Iterative Falsification and Localization (RIFL)** as a lightweight, evidence-governed process for turning such generative capacity into a sequence of discriminating questions and testable model revisions. A residual is a decision-relevant gap between the current problem representation, available evidence, desired outcome, and observed behavior. RIFL identifies a consequential residual; generates competing hypotheses and potential counterexamples; selects a high-value question or test; evaluates its evidence; and updates the problem representation, candidate method, and next search region. The process explicitly separates a *proposed objection* from a *verified counterexample* and a *statistical challenge*. Its goal is not endless criticism but the economical reduction of decision-relevant uncertainty while retaining unresolved alternatives and stopping when further investigation has insufficient expected value. We specify a minimal state machine, evidence and question contracts, path-memory requirements, stopping and rollback rules, and falsifiable evaluations for engineering meetings, method discovery, and investment-model research. The contribution is a research blueprint, not a claim that repeated LLM questioning alone produces a superior predictive model.

**Keywords:** structural intelligence; method learning; residual intelligence; falsification; localization; critical questions; hypothesis testing; LLM–SI collaboration; calling paths; method episodes; engineering decision support

---

![Fig-003: LLM-SI Implicit-Explicit Bridge](../figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

*Hypothesized interface from LLM-generated candidate reasoning and questions to SI-structured, evidence-traceable method artifacts.*

---

![Fig-004: RIFL Localization Loop](../figures/Fig-004-RIFL-Localization-Loop.png)

*Bounded RIFL loop: residual detection, localization, consequential question, evidence, falsification, decision, and episode recording.*

---

## 1. Research Problem and Motivation

An engineering meeting with a clear scope typically does not lack possible answers. It lacks a reliable mechanism for deciding **which unresolved assumption should be examined next**. A request such as “review this design comprehensively” may yield a lengthy and largely sensible list without identifying which issue changes the decision. Similarly, an LLM can explain numerous factors affecting a financial model, but assembling those explanations into a robust, out-of-sample advantage is a different problem.

RIFL begins from a narrower proposition: use the LLM as a rich *candidate generator* and a structured intelligence (SI) controller as an *evidence- and decision-oriented localization mechanism*. Instead of rewarding the number of critiques, reward verified improvements in decisions, calibration, and the efficient discovery of meaningful limitations.

Three research motivations follow:

1. **Question selection is a method.** Choosing the next discriminating question is an observable, learnable operation rather than an incidental conversational act.
2. **Counterexamples can reshape the search space.** A validated failure may expose a missing variable, mistaken boundary, incompatible assumption, or defective evaluation criterion—not merely reject a candidate answer.
3. **The path matters.** The sequence of hypotheses, tests, evidence, revisions, and stops is a potential *Method Episode* from which transferable *Method Patterns* may be extracted after validation.

RIFL is deliberately a narrow entry point into the larger DGML-IFL program. It does not assume that all method learning is falsification, nor that the first implementation must support autonomous agents, self-modifying code, or recursive control-plane evolution.

## 2. Definitions and Epistemic Boundaries

### 2.1 Residual

A **residual** is a recorded, decision-relevant mismatch or uncertainty not satisfactorily resolved by the current model and evidence. It may concern prediction error, untested assumptions, inconsistent requirements, missing variables, incomplete coverage, unexplained outcomes, or conflicting stakeholder goals. A residual is not automatically an error: it may reflect measurement noise, a genuine trade-off, or a currently unanswerable question.

### 2.2 Hypothesis and candidate counterexample

A **hypothesis** is a proposition whose truth, usefulness, or scope can be assessed under specified conditions. A **candidate counterexample** is a proposed observation, case, or construction that would challenge the hypothesis if authentic and relevant. LLM-generated objections remain candidates until checked.

A **verified counterexample** is a case supported by sufficient evidence that contradicts a *specified universal claim* within its declared scope. It does not automatically prove any replacement claim. For probabilistic or statistical hypotheses, adverse observations ordinarily update uncertainty or reject a prespecified test at a defined error threshold; they do not logically falsify a probabilistic law by themselves.

### 2.3 Localization

**Localization** is the iterative selection and revision of a high-value subproblem, assumption, evidence gap, test, or method region. It can both narrow and expand the active search region. When an unexpected result reveals that the original question was ill-posed, localization may change the problem representation itself.

### 2.4 Method learning versus problem solving

A **problem result** is a decision, artifact, prediction, or explanation obtained for the current task. A **method result** is a validated improvement in how future tasks are approached—such as a better question-selection policy, a reusable counterexample template, or a context-dependent stopping rule. One successful meeting does not establish method learning; cross-task tests are needed.

### 2.5 Evidence status

All substantive claims should carry a status:

| Status | Meaning | Permitted effect |
|---|---|---|
| `PROPOSED` | LLM or participant suggests a challenge | Create a test or branch; do not eliminate a hypothesis |
| `SUPPORTED` | Relevant evidence favors a claim but does not conclusively establish it | Update confidence and priority |
| `VERIFIED_COUNTEREXAMPLE` | A checked case contradicts a well-specified universal claim | Reject or restrict that claim within its scope |
| `STATISTICALLY_CHALLENGED` | A prespecified statistical test or calibration check gives adverse evidence | Revise confidence/model under the test protocol |
| `INCONCLUSIVE` | Evidence insufficient or conflicting | Preserve unresolved branch and explicit leftover |
| `REFUTED_CHALLENGE` | Candidate objection shown inapplicable or erroneous | Retire the objection, retaining the audit trail |

Confidence must be tied to the evidence and proposition actually tested. An LLM's fluent explanation is not independent evidence, and multiple similarly trained models do not automatically provide independent confirmation.

## 3. The Central RIFL Loop

A minimal iteration is:

**Residual → Hypothesis → Critical Question / Test → Evidence → Decision Update → Re-localization.**

A practical protocol for scoped meetings is:

> **One consequential residual → one discriminating question → one evidence update → one re-localization.**

This is a *default discipline*, not a rule against parallel experiments when parallelism is economical. The objective is to preserve a traceable causal relationship between a question and the resulting decision.

### 3.1 State representation

Let the state at iteration $t$ be

$$
X_t=(P_t,S_t,M_t,R_t,E_t,H_t,B_t),
$$

where:

- $P_t$: problem statement, goals, and explicit scope;
- $S_t$: known operational or domain state;
- $M_t$: current model, solution candidate, or method graph;
- $R_t$: residual register and uncertainty map;
- $E_t$: evidence ledger, provenance, and confidence;
- $H_t$: question/calling-path history and method episodes;
- $B_t$: remaining budget for time, tests, compute, and human attention.

A controller selects an investigation action $a_t$, receives an observation $o_t$, and updates:

$$
(X_{t+1},o_t)=\mathrm{RIFLStep}(X_t,a_t).
$$

The action can ask a question, request a measurement, run a simulation, test an assertion, branch a hypothesis, revise a model, or stop. Neither $P_t$ nor $M_t$ must remain fixed. An informative counterexample may change both.

### 3.2 Minimal operational algorithm

```text
INPUT: scope, current model, constraints, available evidence, budget
INITIALIZE: residual register, hypothesis set, evidence ledger, episode log

WHILE budget remains:
    1. Localize the highest-value unresolved residual.
    2. Generate a bounded set of competing hypotheses or challenges.
    3. Propose discriminating questions and executable tests.
    4. Rank proposals by expected decision value, evidence quality,
       cost, reversibility, and coverage of major failure modes.
    5. Execute one selected question/test or a justified small batch.
    6. Classify evidence; record provenance and uncertainty.
    7. Confirm, restrict, revise, branch, or retire hypotheses.
    8. Update problem scope, method structure, and residual priorities.
    9. Log the complete episode, including failed paths and leftovers.
   10. Stop if a decision is adequate or investigation has low net value.

OUTPUT: decision or bounded uncertainty, evidence ledger,
        unresolved residuals, reproducible calling path,
        candidate reusable method pattern (not yet promoted)
```

The algorithm is a conceptual specification. A reproducible implementation must supply domain-specific validators and a question-scoring policy.

## 4. Selecting the Next Question

A large number of plausible objections is not an asset unless questions are ranked. A useful *heuristic*, not a calibrated formula, is:

$$
U(q\mid X_t) \approx
\frac{\mathbb{E}[\Delta V_{\mathrm{decision}}\mid q,X_t]
\;\times\;\Pr(\text{answer can be validated}\mid q,X_t)}
{\mathrm{Cost}(q)+\varepsilon}
-\mathrm{Risk}(q).
$$

Here $\Delta V_{\mathrm{decision}}$ means the expected improvement in decision quality, *not* the rhetorical strength of the objection. Cost includes attention, delay, tool calls, testing expense, and downstream rework. Risk includes false rejection, biased tests, confidentiality exposure, and overfitting. This utility is generally unknown and must be approximated or learned from episodes.

Useful ranking dimensions are:

- **Decision impact:** Would plausible answers change the selected architecture, model, or action?
- **Uncertainty:** Is the issue genuinely unresolved rather than repeatedly discussed?
- **Discriminability:** Would the proposed test distinguish competing explanations?
- **Testability and provenance:** Can a trusted tool, dataset, proof, or accountable expert check it?
- **Cost and reversibility:** Can the question be answered economically, and can a mistaken revision be undone?
- **Novelty and redundancy:** Does it cover a new failure mode rather than paraphrase an earlier objection?
- **Boundary sensitivity:** Could the result change the problem definition or applicability region?

The highest-value question is often not the most technically complex. A simple query about whether an order supports partial payment can invalidate a proposed one-to-one entity relationship before substantial implementation begins.

## 5. Evidence-Governed Falsification

### 5.1 Logical and empirical challenges differ

For a universal claim “all cases in domain $D$ satisfy property $A$,” a single authentic $x\in D$ with $\neg A(x)$ is decisive against that formulation. The scope and observation must both be checked.

For a forecast such as “strategy $S$ has positive expected risk-adjusted return,” one losing trade does not falsify the claim. Proper evidence requires a defined outcome metric, sampling protocol, confidence intervals or uncertainty estimates, realistic costs, and independent evaluation.

### 5.2 Verification ladder

1. **Language-level challenge:** generate candidate contradictions and missing assumptions.
2. **Consistency check:** confirm that the challenge targets the actual claim and declared scope.
3. **External check:** use proof, executable test, trusted record, simulation, or expert review.
4. **Independent replication:** where warranted, repeat under changed seeds, samples, operators, or evaluators.
5. **Decision update:** apply only the warranted conclusion and retain remaining uncertainty.

Do not conflate a plausible counterargument with a verified counterexample. Evidence may be strong for a narrow proposition and weak for a broad generalization.

### 5.3 Explicit leftover

Every iteration should preserve what remains unresolved: missing data, uncertain boundary conditions, untested alternatives, contested evidence, and known tool limitations. “No counterexample found” means *not found under the recorded search*, not “none exists.”

## 6. Localization Can Reshape the Problem

RIFL supports at least four transitions:

| Transition | Trigger | Example |
|---|---|---|
| **Narrow** | Evidence rules out a subregion | Remove a disproven schema assumption |
| **Branch** | Distinct explanations remain plausible | Separate data-quality failure from model failure |
| **Expand** | Missing variables or constraints discovered | Add market expectations to a valuation model |
| **Reframe** | Evaluation target or problem formulation is defective | Replace “explain past returns” with “predict unseen risk-adjusted returns” |

Thus the process is not monotonically shrinking search. It may temporarily enlarge the hypothesis space to avoid premature closure. This is consistent with a dynamic structural evolution view in which $(P_t,S_t,M_t)$ may all change over time.

**Guardrail:** an added feature, rule, or branch is a *candidate* improvement until it demonstrates net value. Growth without pruning, compression, and validation can make the system less reliable.

## 7. RIFL for Scoped Engineering Meetings

A meeting is a useful first laboratory because scope, stakeholders, evidence, and decisions can often be recorded with low infrastructure cost. The proposed **RIFL Meeting Protocol** requires an explicit meeting charter:

- Decision to be made and deadline;
- In-scope and out-of-scope issues;
- Existing commitments and reversible assumptions;
- Available evidence and authorized validation sources;
- Decision owner and acceptable residual risk.

For each round, the LLM returns a compact four-field card:

```yaml
residual: "Which consequential issue remains unresolved?"
hypothesis: "Which explicit assumption is being challenged?"
critical_question: "What single answer/test best distinguishes alternatives?"
decision_impact: "How would different outcomes change the decision?"
```

An evidence steward—human or trusted tool—then records the answer and provenance. The controller updates the decision state before asking another question. The meeting facilitator can override question priority, and the system must record the override rather than silently rewriting history.

### 7.1 Example: ERD design

**Current assumption:** each order maps to one payment record.  
**Residual:** payment lifecycle and partial settlement are unspecified.  
**Critical question:** must the product support partial payments, multiple payment attempts, partial refunds, or split tender?  
**Evidence:** signed requirements or a decision by the authorized product owner.  
**Possible update:** if any requirement implies multiple payment events, revise the cardinality and distinguish payment attempts, captures, and refunds.  
**Leftover:** whether legacy imports and reconciliation require additional entities.

The point is not that the LLM already knows the answer. It identifies a high-impact question whose verified answer changes the design.

### 7.2 Meeting anti-patterns

Avoid unconstrained lists of “20 concerns,” repeatedly asking variants of a resolved question, converting speculation into requirements, substituting model consensus for stakeholder authorization, and continuing criticism after the expected decision benefit has fallen below its cost.

## 8. Case Study: From Card Counting to Pattern Counting

The recent Card Counting / Patterns Counting discussion provides a *candidate episode* for examining method discovery, not proof of an optimal gambling strategy. The methodological trajectory can be expressed as:

1. Start with an existing summary statistic and its claimed sufficiency.
2. Ask which distinct states the statistic collapses into the same representation.
3. Construct hypothetical states with identical summaries but potentially different decision implications.
4. Test whether richer pattern features carry incremental predictive or decision value.
5. Penalize complexity, data requirements, and estimation error.
6. Retain a richer representation only if independent tests show net improvement.

The transferable pattern is **challenge representational sufficiency → construct discriminating cases → test incremental information → adopt only validated complexity**. This is a method candidate, not a claim that the particular richer representation has been empirically validated.

## 9. Case Study: Investment Model Iterative Falsification

Investment research illustrates both the attraction and danger of “trimming the edges” through many high-quality local questions. A model may begin with valuation and growth, then face challenges involving value traps, cash-flow quality, regime shifts, market expectations, liquidity, transaction costs, and risk exposure. Each challenge can motivate a revised feature or constraint.

But local explanatory accuracy is not sufficient for an investable edge. Market prices may already incorporate the information; historical fit may reflect selection bias; public narratives can be retrospective; and market structure changes. Therefore the correct test target is **incremental, out-of-sample, risk-adjusted decision performance net of costs**, not the number of historically explained cases.

### 9.1 Required financial safeguards

- Use point-in-time data and realistic publication lags; prevent look-ahead and survivorship bias.
- Separate model discovery, tuning, and final holdout evaluation chronologically.
- Track all tried hypotheses to control data snooping and multiple testing.
- Include transaction costs, slippage, turnover, liquidity, and portfolio constraints.
- Test across market regimes and report uncertainty, not just best-period returns.
- Compare with simple, predeclared baselines and equalize research budgets.
- Avoid claiming that a historical backtest demonstrates a durable future advantage.

The investment case should initially be a **research benchmark or simulation**, not an autonomous trading recommendation or live deployment.

## 10. Calling Paths, Method Episodes, and Learning

A method graph describes available operations and relationships; a **calling path** records the actual sequence selected under a particular state; a **method episode** packages that path with context, evidence, feedback, cost, and outcome. These objects must not be conflated.

Suggested minimal episode record:

```json
{
  "episode_id": "example-001",
  "scope": "ERD payment cardinality",
  "initial_hypothesis": "one order has one payment",
  "residual": "partial settlement requirements unknown",
  "question": "Are split or partial payments supported?",
  "evidence_status": "SUPPORTED",
  "evidence_source": "authorized requirements decision",
  "action": "revise relationship model",
  "decision_effect": "cardinality changed",
  "cost": {"questions": 1, "tests": 0},
  "leftovers": ["legacy reconciliation rules"],
  "pattern_candidate": "test lifecycle multiplicity before fixing cardinality",
  "pattern_validated_across_tasks": false
}
```

This is an illustrative schema, not a completed experiment. A candidate pattern should be promoted to reusable method memory only after independent tasks show that its application conditions, costs, and failure boundaries are sufficiently understood.

### 10.1 What should the system learn?

Potential learnable policies include residual prioritization, question templates, selection of validators, when to branch versus narrow, when to reframe, how much evidence is enough, and when to stop. The learner should preserve negative results: failed paths can prevent repeated wasted effort.

### 10.2 Path learning versus node memorization

Memorizing “ask about partial payments” is a narrow node-level heuristic. Learning **when to challenge cardinality, what evidence settles the issue, and how the result changes a schema** is a transferable path-level pattern. The latter is the stronger hypothesis of method learning and needs cross-task validation.

## 11. Minimal Engineering Kernel

A first implementation can use one LLM, a small set of structured prompts, a controller, JSON/SQLite state, and domain-specific validation hooks. No distributed agent architecture or vector database is required.

**Minimal components:**

1. **Scope and State Register** — goals, constraints, decisions, uncertainties.
2. **Residual Selector** — identifies the most consequential unresolved issue.
3. **Hypothesis / Question Generator** — proposes bounded alternatives and discriminating tests.
4. **Evidence Validator** — checks sources, execution outcomes, and evidence status.
5. **Localization Controller** — revises state, branches, prunes, or stops.
6. **Episode Memory** — records paths and extracts candidate patterns.

An interface sketch:

```text
RIFL.next(
    scope,
    current_model,
    residuals,
    evidence_ledger,
    episode_history,
    remaining_budget
) -> {
    selected_residual,
    hypothesis,
    critical_question_or_test,
    rationale,
    expected_decision_impact,
    validation_plan,
    evidence_needed,
    stop_option
}
```

An external caller—not the LLM alone—must determine whether the evidence meets the declared validation rule. This permits the same kernel to serve meetings, software tests, scientific hypotheses, and simulations.

## 12. Evaluation Program

### 12.1 Research hypotheses

- **H1 — Focus:** Under matched time/token budgets, RIFL identifies more consequential, verifiable engineering defects than unrestricted one-shot LLM review.
- **H2 — Evidence discipline:** Explicit evidence statuses reduce false elimination of valid hypotheses compared with unstructured critique loops.
- **H3 — Question efficiency:** A learned or structured question-selection policy yields higher validated decision improvement per unit investigation cost than random or fixed-order questioning.
- **H4 — Method memory:** Reusing validated episode-derived patterns improves performance on held-out, related tasks beyond an otherwise identical RIFL loop without memory.
- **H5 — Transfer boundaries:** Improvements are conditional on domain similarity and evidence quality; out-of-domain reuse can fail and must be measured.

### 12.2 Baselines

| Condition | Description | Isolates |
|---|---|---|
| A | One-shot LLM review | General generation capacity |
| B | Multi-round LLM critique without explicit evidence ledger | Value of iteration |
| C | Fixed question checklist with validation | Value of structured questioning |
| D | RIFL with evidence ledger, no persistent memory | Value of localization and evidence governance |
| E | RIFL with validated episode memory | Incremental value of method learning |

Hold the underlying model, retrieval tools, human access, task set, and total budgets constant where feasible. Predefine outcomes and blind human evaluators to condition when possible.

### 12.3 Metrics

Primary: verified critical defects found, decision quality against task-specific ground truth, false-rejection rate, and validated improvement per unit cost. Secondary: questions to resolution, redundant-question rate, unresolved residual coverage, human interventions, calibration, time, and cross-task transfer. For investment tasks, use independent forward-time performance and realistic execution costs rather than retrospective explanation quality.

### 12.4 Failure and ablation tests

Deliberately inject misleading counterexamples, incomplete evidence, correlated LLM opinions, adversarial requirements, and stale data. Remove evidence validation, question ranking, or episode memory one at a time. A claimed benefit must survive these tests and reasonable task variations.

## 13. Stop, Rollback, and Governance

RIFL must not become an infinite objection generator. Stop when a decision owner accepts bounded residual risk, the next test's expected value is below cost, the budget is exhausted, or an external authority must resolve the issue. Distinguish **decision-ready**, **insufficient evidence**, and **blocked by external dependency** outcomes.

Rollback is required when a newly introduced rule degrades validation performance, conflicts with stronger evidence, or creates excessive complexity. Preserve immutable episode history even if the active method graph changes. In high-stakes contexts, the service must respect access controls, confidentiality, domain-specific regulations, and accountable human decision ownership.

## 14. Service-Layer Extension: Residual Intelligence Service Layer (RISL)

RIFL may be packaged as a reusable **Residual Intelligence Service Layer (RISL)** for design reviews, model research, and agent workflows. This is a proposed direction, not a claim of an established market category.

Three conceptual levels are:

- **L1 — Critique:** propose high-value residuals and counterexamples.
- **L2 — Iterative localization:** test, update, branch, and stop under evidence constraints.
- **L3 — Method learning:** retain validated episodes, improve selection policies, and relay patterns with applicability boundaries.

The service should return the **next best question and its validation contract**, not necessarily seize control of the domain system. Its value should be judged by validated downstream decisions net of total investigation cost. The companion extension `EXT-005-Residual-Intelligence-as-a-Service.md` can develop interoperability, incentives, security, and governance questions.

## 15. Connections to the Structural Intelligence Research Program

RIFL is intended as a relay piece rather than a replacement for prior work:

- **MTE / method-learning research:** RIFL supplies a narrow, observable candidate mechanism for learning question and revision paths.
- **SIF:** supplies a conceptual home for localization, scoring, and control functions.
- **CDE:** motivates evolving problem, state, and method representations rather than fixed search spaces.
- **UCPSF / Scoring Trees:** motivate explicit prioritization and governance of question-selection policies.
- **AQSI:** connects autonomous question generation to evidence-driven selection and feedback.
- **OCSRE / WE-SIO:** suggest object-centric state and evidence representation for later integrations.
- **UIERU / ISGFTR:** motivate transfer and collective relay of validated method patterns, with explicit boundaries.

These are conceptual research relationships. Interface compatibility and performance gains require independent implementation and validation.

## 16. Research Limitations and Open Questions

1. How can decision impact be estimated without assuming that the LLM's confidence is calibrated?
2. How should the controller distinguish genuinely novel questions from paraphrases?
3. When does broadening the search space outperform further narrowing?
4. How can causal improvement be attributed to question selection rather than more computation or human effort?
5. What constitutes independent evidence when multiple agents share sources or model families?
6. How can method patterns be compressed without erasing the context that makes them safe?
7. When should a system choose direct experimentation, synthesis, or implementation instead of falsification?
8. How can learned stopping rules avoid both premature closure and endless criticism?
9. What are the transfer limits between meetings, scientific inference, software debugging, and finance?
10. Which service interfaces preserve privacy, provenance, and accountable decision authority?

## 17. Recommended Relay Sequence

**Near term:** formalize the meeting protocol, implement an evidence ledger and episode log, and run controlled PRD/ERD tasks with predefined defects.  
**Next:** compare fixed question lists, open-ended critique, and RIFL under matched budgets.  
**Then:** introduce pattern memory and evaluate held-out task transfer.  
**Later:** test method-graph growth, adaptive scoring, and service-layer reuse only after measurable benefits are established.

A future contributor should be able to reproduce an episode, inspect what evidence supported each branch, rerun the test, and identify what remains unknown. That is the minimum standard for meaningful relay.

## 18. Conclusion

RIFL proposes a disciplined change in how LLMs participate in bounded problem solving: **from producing comprehensive answers to selecting consequential questions whose answers can change decisions**. Its unit of progress is not an eloquent objection but a validated evidence update and a traceable change in localization. Its unit of possible learning is not a stored answer but a reproducible path linking context, question, evidence, revision, and outcome. The central hypothesis is that evidence-governed, path-aware iterations can turn some of the LLM's broad implicit method competence into explicit, testable, reusable method assets. Whether this improves decision quality and transfers across tasks remains an empirical question—and the reason to build the lightweight playground.

---

## Companion Documents

- `DGML-IFL-001-Research-Vision-and-Scope.md` — research charter and boundaries.
- `DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md` — method evolution architecture.
- `DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md` — implicit/explicit collaboration.
- `DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md` — path-based learning and memory (planned).
- `DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md` — validation and implementation roadmap (planned).
- `SPEC-002-RIFL-Loop-and-Question-Protocol.md` — operational contract (planned).
- `CASE-001-PRD-ERD-Engineering-Meeting.md` — scoped meeting evaluation (planned).
- `CASE-003-Investment-Model-Iterative-Falsification.md` — financial modeling stress test (planned).
- `EXT-005-Residual-Intelligence-as-a-Service.md` — proposed service-layer direction (planned).

## Citation Guidance

Tan, Sizhe, and GPT-Obot. (2026). *DGML-IFL-004: Residual-Driven Falsification and Localization* (v0.1.0). DGML-IFL Research Relay Piece. **DOI: pending; do not cite an unassigned DOI.**

**License:** Apache-2.0.  
**Research integrity note:** Architectural proposals, illustrative examples, and hypotheses in this document are not substitutes for empirical validation or domain-specific professional judgment.
