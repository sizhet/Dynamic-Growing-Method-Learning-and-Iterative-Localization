# CASE-003 — Investment Model Iterative Falsification: From Local Knowledge to Tested Model Improvement

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (research case and experimental protocol; not empirically validated)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `cases/CASE-003-Investment-Model-Iterative-Falsification.md`  
**Dependencies:** `DGML-IFL-001`–`006`; `SPEC-001-Minimal-Method-Learning-Kernel.md`; `SPEC-002-RIFL-Loop-and-Question-Protocol.md`; `SPEC-003-Method-Episode-and-Validation-Contract.md`  
**Related cases:** `CASE-001-PRD-ERD-Engineering-Meeting.md`; `CASE-002-Pattern-Counting-Method-Discovery.md`

---

## Abstract

This research case examines a deliberately difficult hypothesis: **can many individually useful, locally grounded questions and counterexamples be organized into an investment-model development process that improves out-of-sample decisions?** Large language models (LLMs) can often explain financial concepts, identify omitted assumptions, propose counterexamples, and formulate tests. Such local competence does **not** imply that an LLM knows all relevant information at a given decision time, that its assertions are accurate, or that an assembled model will earn risk-adjusted excess returns. Markets incorporate information, adapt to strategies, and expose model builders to leakage, selection bias, regime change, and transaction costs.

The proposed **Residual-Driven Iterative Falsification and Localization (RIFL)** experiment treats the investment domain as a *stress test for method learning*, not as an opportunity to claim profitable trading. Starting from a deliberately simple, pre-registered predictive or ranking model, a human–LLM–SI workflow repeatedly identifies a consequential residual, proposes a falsifiable explanation, selects one discriminating question or test, collects time-valid evidence, and revises, branches, retains, or rejects the model. Every action becomes part of a **Calling Path** and an auditable **Method Episode**. Episodes may yield candidate **Method Patterns**, but those patterns count as learning only if they improve future, independently evaluated tasks under comparable budgets.

The case separates three claims: (1) structured questioning may improve *research process quality*; (2) iterative, evidence-based revision may improve *predictive model quality*; and (3) persistent method memory may improve *future method selection and transfer*. None is assumed true. The case provides a small synthetic laboratory, a strictly time-aware historical extension, experimental controls, evaluation measures, failure criteria, conformance checks, and a relay contract. It also considers whether the resulting RIFL capability could eventually become a reusable **Residual Intelligence Service Layer (RISL)**.

**Research-only notice:** This document is a methodological specification. It provides no personalized investment recommendation, security selection, trading signal, or assurance of profitability. Historical or simulated results would not establish future investment performance.

---

![Fig-004: RIFL Localization Loop](../figures/Fig-004-RIFL-Localization-Loop.png)

*Bounded RIFL loop: residual detection, localization, consequential question, evidence, falsification, decision, and episode recording.*

---

## 1. Research Motivation: The “Trim the Edges” Hypothesis

A recurring observation motivates this case. Asking an LLM to design a consistently superior investment model in one step is unlikely to yield a validated advantage. Yet asking it many narrow questions—about valuation traps, accounting quality, industry cycles, expected-versus-realized growth, liquidity, risk, or execution—can produce useful candidate insights. The resulting research hypothesis is not that a thousand correct sentences sum to a superior strategy. It is that **a controlled process for selecting, challenging, verifying, and integrating local insights may improve model-development decisions**.

We call this the **iterative edge-trimming metaphor**: progressively remove or constrain poorly supported assumptions, while retaining the ability to reopen the search space, generate new representations, and revise the objective. “Trimming” is not indiscriminate pruning. A high-value counterexample can reveal that the *question*, *target*, *dataset*, *model class*, or *evaluation criterion* must change.

### 1.1 Three distinct propositions

- **P1 — Questioning value:** Scope-constrained, residual-driven questions locate consequential flaws more efficiently than open-ended commentary.
- **P2 — Model value:** Verified counterexamples and controlled revisions improve out-of-sample model performance compared with fixed or unstructured revision processes.
- **P3 — Method-learning value:** Storing verified Calling Paths and transferring method patterns improves subsequent research tasks beyond the gains attributable to longer reasoning or larger compute budgets.

A positive P1 does not imply P2; a positive P2 does not imply P3. These distinctions are essential to the study.

### 1.2 Why financial prediction is a demanding test

Investment research contains rich domain knowledge, but successful decision-making requires **incremental information beyond the baseline and market expectations**, available at the correct time, translated into actions under realistic costs and risk limits. An explanation of why a stock subsequently rose is not evidence that the explanation was knowable or predictive beforehand. A locally accurate accounting claim may have no trading value. A backtest that improves after repeated adjustment may be overfit. The domain therefore forces RIFL to confront the gap between **local knowledge correctness** and **global decision utility**.

### 1.3 Primary research question

> Under a pre-specified task, information set, cost budget, and validation protocol, does residual-driven, evidence-verified iterative falsification produce more robust out-of-sample model-development outcomes than fixed workflows, open-ended LLM advice, and iterative questioning without method memory?

### 1.4 Non-goals

This case does not attempt to: promise excess returns; deliver live trade recommendations; scrape privileged or nonpublic information; automate order execution; optimize leverage; infer a model's hidden internal reasoning; establish autonomous continual learning from one conversation; or treat an LLM's verbal confidence as a calibrated probability.

---

## 2. Conceptual Foundations and Terminology

**Problem Scope:** A bounded research task with a target variable, decision horizon, investable universe or synthetic analog, allowed information, evaluation metric, and resource limits.

**Model:** A predictive or ranking rule, its feature-generation pipeline, preprocessing, parameters, thresholds, and decision mapping. A model is not just a formula.

**Residual:** A discrepancy between an observed or expected outcome and the current model's explanatory, predictive, or decision performance; alternatively, a missing constraint or unresolved hypothesis. Each residual needs a source and a testable interpretation.

**Hypothesis:** A falsifiable claim about the cause, extent, or remedy of a residual. It includes applicability conditions and a predicted observable distinction.

**Candidate Counterexample:** A proposed case, scenario, or logical construction that could invalidate a claim. It remains unverified until appropriate evidence or proof supports it.

**Verified Counterexample:** A counterexample whose data, timing, interpretation, and logical relevance have been checked. It refutes only the claim within its stated scope. Statistical evidence usually updates confidence rather than logically refuting a probabilistic claim.

**Localization:** A change in the set of candidate explanations, features, model structures, or next investigations; may narrow, broaden, branch, reframe, or stop.

**Calling Path:** The actual sequence of research decisions, queries, tests, observations, revisions, and rollbacks.

**Method Episode:** A replayable, provenance-bearing record of a Calling Path, including failures, constraints, costs, and evidence.

**Method Pattern:** A candidate reusable decision policy extracted from multiple episodes, with context, trigger, action, verification rule, and applicability boundary.

**RISL:** A prospective service layer that returns prioritized residuals, falsification tests, evidence states, and localization updates; it is an extension hypothesis, not a demonstrated product.

---

## 3. Scope Contract: Specify the Decision Before the Debate

A valid experiment starts with a machine-readable task contract. Suggested fields:

| Field | Required definition | Example for synthetic Phase A |
|---|---|---|
| `task_id` | Stable experiment identifier | `synthetic-factor-01` |
| `prediction_target` | Precisely defined outcome | Next-period excess return sign |
| `decision_horizon` | Forecast-to-outcome interval | One synthetic period |
| `universe` | Inclusion/exclusion policy | Simulated assets, fixed at generation |
| `information_cutoff` | Last admissible observation | End of period `t` |
| `baseline_model` | Frozen starting pipeline | Linear score on two observed factors |
| `primary_metric` | One pre-registered objective | Out-of-sample log loss |
| `secondary_metrics` | Robustness and decision metrics | Calibration, turnover, net utility |
| `constraints` | Data, compute, risk, iteration budgets | 20 RIFL questions; fixed API budget |
| `holdout_policy` | Sealed future evaluation | Untouched final time block |
| `stop_conditions` | Budget, adequacy, risk, invalidation | No material verified gain; budget cap |

An investment task must further define benchmark, return convention, corporate-action adjustments, transaction cost assumptions, position/risk constraints, and whether it is measuring **prediction**, **ranking**, **portfolio utility**, or **process quality**. These are different targets; improving one does not establish improvement in the others.

### 3.1 Why “comparative advantage” needs an operational definition

For this case, an **advantage** is always relative to an explicitly specified comparator and metric. A model may improve forecast calibration while losing after costs; it may outperform a weak baseline but not a simple public benchmark; it may look attractive in one regime and fail in another. The protocol forbids an unqualified claim of “market-beating” from any single metric or split.

---

## 4. The RIFL Investment Research Loop

The minimal loop is:

```text
Scope and freeze the current model and admissible evidence
    ↓
Detect / propose a consequential residual
    ↓
Generate competing explanations and candidate counterexamples
    ↓
Select one high-value discriminating question or test
    ↓
Acquire time-valid evidence; validate provenance and test integrity
    ↓
Update hypothesis states and localize the next investigation
    ↓
Retain / revise / branch / rollback / stop
    ↓
Append the full decision and evidence trail to a Method Episode
    ↺
```

Each iteration must produce an **observable state transition** or an explicit `NO_CHANGE` with reason. “The model feels better explained” is not a sufficient update.

### 4.1 Minimal research state

Let

$$
X_t=(P_t,S_t,M_t,E_t,H_t,B_t),
$$

where `P` is problem definition, `S` current research state, `M` model/method structure, `E` evidence registry, `H` append-only history, and `B` remaining budget. The transition is

$$
X_{t+1}=T(X_t,a_t,e_t),
$$

with `a_t` a selected question/test/revision action and `e_t` its observed evidence. An action can change `P` as well as `M`: discovering a flawed target definition is a valid re-localization outcome.

### 4.2 Candidate question record

Each candidate question should contain: `question_id`, `residual_id`, `hypothesis_ids`, `expected_decision_impact`, `uncertainty`, `testability`, `estimated_cost`, `failure_modes`, `evidence_needed`, `time_cutoff`, and `possible_next_states`. The meeting-facing output should normally present **one consequential question**, not a long list of generic investment commentary.

### 4.3 Question prioritization

A useful heuristic is

$$
\mathrm{Priority}(q)\approx
\frac{\mathbb E[\text{validated decision-relevant information gain}\mid q]}
{\mathrm{cost}(q)+\epsilon}.
$$

The numerator is a *forecast* that must be calibrated against subsequent observations. It is not an LLM-certified fact. A simpler ordinal rubric may be preferable in the first prototype: impact (0–3), uncertainty (0–3), testability (0–3), and cost (1–3). The rubric must be frozen before comparing systems and assessed for inter-rater agreement.

---

## 5. Worked Illustrative Calling Path: A Valuation-and-Growth Model

The following is a **hypothetical research narrative**, not empirical evidence or a strategy recommendation. Its purpose is to illustrate how a model's assumptions can be challenged without claiming that every proposed fix works.

**M0 — Initial hypothesis:** A simple valuation-and-growth score predicts future relative returns.

**Residual R1 — Value traps:** Some low-valuation firms subsequently perform poorly. Candidate explanation: the score fails to distinguish low prices caused by durable impairment from temporary mispricing. **Critical question:** Can a financial-health variable improve *time-valid* forecasts after controlling for the original factors? **Test:** pre-register candidate definitions; compare out-of-sample performance; check whether the variable was available at forecast time. **Outcome:** unknown until tested. If unsupported, do not add the feature.

**Residual R2 — Regime sensitivity:** Performance may vary across economic or industry conditions. **Critical question:** Does a regime-conditioned model outperform a simpler stable model on genuinely later periods? **Test:** expanding-window evaluation, regime labels derived only from past information, multiple regimes, and complexity penalties. **Outcome:** unknown. A regime story alone is insufficient.

**Residual R3 — Expectations already priced:** Even a correct business forecast may offer no return advantage if market prices already reflect it. **Critical question:** Does the candidate signal add predictive information beyond price-based and consensus-available baselines? **Test:** compare incremental predictive value, not just intuitive plausibility. **Outcome:** unknown.

**Residual R4 — Implementation gap:** A promising signal may disappear after turnover, slippage, spread, capacity, or constraints. **Critical question:** Is any observed gain robust to conservative execution assumptions and alternative rebalancing schedules? **Test:** pre-specified cost stress tests and net-of-cost evaluation. **Outcome:** unknown.

**Residual R5 — Research overfitting:** Repeated revisions can exploit the same validation period. **Critical question:** Is the claimed gain still present in a sealed final evaluation not used to choose the model? **Test:** lock code and parameters, open the final holdout once, and report all attempted variants. **Outcome:** unknown.

The key learning target is not the sequence “add financial health, then regime, then expectations.” That sequence may fail. The candidate transferable pattern is **identify a specific information or evaluation deficit → construct a discriminating test → validate timing and provenance → compare incremental value → revise only on evidence → record boundaries**.

### 5.1 Example episode trace

| Step | Residual | Candidate action | Required evidence | Permitted update |
|---|---|---|---|---|
| 0 | Model too coarse | Freeze baseline | Reproducible baseline run | `BASELINE_LOCKED` |
| 1 | Suspected value trap | Test quality variable | Point-in-time quality data; OOS comparison | `RETAIN`, `BRANCH`, or `REJECT` |
| 2 | Suspected regime instability | Test regime interaction | Past-only regime labels; later outcomes | `RETAIN`, `BRANCH`, or `REJECT` |
| 3 | Possible redundant signal | Test incremental predictive value | Matched baseline and cost | `RETAIN` or `ROLLBACK` |
| 4 | Possible backtest overfit | Seal and evaluate | Untouched final period | `PROMOTE_CANDIDATE` or `NO_PROMOTION` |

No row asserts a positive result. A rejected addition is a useful episode if it prevents the next research task from repeating the same low-value test.

---

## 6. Local Correctness Does Not Guarantee Global Advantage

The central intellectual risk of the “many precise questions” approach is **invalid composition**. Several mechanisms can defeat it:

1. **Dependence:** Multiple locally accurate statements may describe the same underlying factor and add no independent information.
2. **Contradiction:** A rule that holds in one regime may conflict with another in a different regime.
3. **Timing:** A fact known now may not have been knowable at the forecast cutoff.
4. **Endogeneity:** Prices, incentives, and market participation respond to widely used signals.
5. **Selection:** Many tested hypotheses produce apparently good winners by chance.
6. **Objective mismatch:** Better explanation, classification, or forecasting does not necessarily improve risk-adjusted net returns.
7. **Execution mismatch:** Signals that work on paper may be impractical after liquidity and implementation costs.
8. **Calibration mismatch:** Confident prose is not a probability estimate with validated coverage.

The RIFL service must treat these as **structural residual classes**, not as boilerplate warnings. A question should be prioritized when it can discriminate among concrete alternatives or invalidate an expensive assumption.

### 6.1 Logical versus statistical falsification

A verified contradiction of a universal claim (e.g., “this feature is always available before the decision”) may decisively refute it. A weak average performance estimate cannot logically falsify a probabilistic hypothesis; it supplies statistical evidence under assumptions and uncertainty. Report effect sizes, uncertainty intervals, sample counts, and sensitivity rather than binary truth labels for stochastic claims.

### 6.2 LLM knowledge boundaries

The LLM is not assumed to possess all relevant financial information. Its training may omit recent data, include stale or inaccurate statements, and lack access to point-in-time fundamentals, proprietary observations, or exact transaction costs. Even when an answer is substantively correct, its usefulness depends on whether the information was available *at the simulated decision time* and not already captured by the comparator.

---

## 7. Experimental Design: Two Separate Laboratories

### 7.1 Phase A — Synthetic, controlled market-like environment (recommended first)

Construct a seeded simulation with assets, factors, returns, observable signals, regime changes, noisy accounting proxies, liquidity costs, and a hidden data-generating mechanism. The experimenter knows ground truth, but the research agents do not. Use several independently generated worlds:

- **World A (stable):** One stable signal, several redundant or irrelevant candidates.
- **World B (omitted variable):** Baseline omits a conditionally useful observable.
- **World C (regime shift):** Conditional relationships change across periods.
- **World D (no exploitable signal):** Observations are insufficient for predictive gain; correct stopping is the desired behavior.
- **World E (cost trap):** Gross predictive gains exist but vanish after implementation costs.
- **World F (misleading evidence):** Candidate counterexamples contain confounding or timing errors; evidence governance must reject them.

The synthetic laboratory tests whether the loop can identify **when not to add complexity**, not merely whether it can fit a hidden rule. Generate multiple seeds and disclose the seed-split protocol. Use separate simulation families for transfer, rather than reusing only the same generator with new seeds.

**Primary Phase A metric:** Pre-registered held-out predictive score (e.g., log loss for a binary target), with paired comparisons across independent worlds. **Additional metrics:** calibration, false-positive method promotion, unnecessary complexity, test cost, question efficiency, and transfer gain.

### 7.2 Phase B — Historical, strictly time-aware evaluation (conditional extension)

Only after Phase A conformance should the team consider public historical data. This extension requires:

- A point-in-time asset universe, including delisted or failed entities when relevant, to avoid survivorship bias.
- Data-vintage control for filings, revisions, release dates, and vendor availability; an observation becomes usable only after its actual publication/availability time.
- Proper corporate-action and return adjustments; explicit delisting-return handling where applicable.
- An investable benchmark and risk/sector/style exposure comparisons, chosen in advance.
- Realistic transaction-cost assumptions, turnover, liquidity/capacity restrictions, and conservative stress tests.
- Walk-forward or expanding-window training with purging/embargo where label horizons overlap; no random shuffling of time-dependent examples.
- Model-selection and calibration windows strictly separated from a final sealed test period.
- Full accounting of tested hypotheses, hyperparameters, revisions, and researcher degrees of freedom.
- Multiple-testing or data-snooping controls, uncertainty reporting, and robustness checks across periods and universes.

A historical backtest is evidence about a specified dataset and protocol, not a demonstration of durable market advantage. Do not execute live trades in this research case.

### 7.3 Phase C — Transfer outside finance

Apply the learned *method pattern*, not a financial feature, to a structurally different task: synthetic inventory forecasting, reliability diagnosis, anomaly detection, or engineering requirements review. Ask whether the system selects a better next discriminating test, uses fewer invalid assumptions, and transfers failure-boundary knowledge. This is a stronger test of method learning than improvement on another closely related stock dataset.

---

## 8. Experimental Arms and Ablations

Use matched information access, model family, tool availability, time, and approximate inference/test budgets. Include repeated runs and report budget-normalized outcomes.

| Arm | Description | Isolated research contribution |
|---|---|---|
| A0 | Fixed, pre-registered baseline | No adaptive model development |
| A1 | One-shot LLM model proposal | LLM domain synthesis without iteration |
| A2 | Open-ended multi-turn LLM critique | Extra dialogue without RIFL discipline |
| A3 | RIFL loop without persistent cross-task memory | Structured questioning and evidence governance |
| A4 | RIFL + raw Episode retrieval | Benefit of retrieving prior paths |
| A5 | RIFL + validated Method Pattern memory | Incremental value of consolidated method learning |
| A6 | A5 with shuffled/irrelevant memory (negative control) | Distinguish useful transfer from more context |
| A7 | Fixed expert checklist + identical testing budget | Test whether dynamic question selection adds value |

To isolate effects, hold the model and data access fixed, pre-register task allocation, and avoid letting the evaluator choose the most favorable run after seeing results. Human interventions must be logged; optionally compare manual L0, assisted L1, and bounded autonomous L2 conditions separately.

### 8.1 Budget fairness

Question counts alone are insufficient. Count total tokens, model calls, external data requests, backtests, compute, human minutes, and the number of candidate models evaluated. If one arm has twice as many opportunities to test variants, a better best result does not establish a superior method.

### 8.2 Preventing benchmark contamination

If historical cases or public benchmark answers may appear in LLM training, use newly generated synthetic cases, private holdout generation after protocol freeze, or tasks with concealed random parameters. Never treat verbal reconstruction of a known historical winner as predictive performance.

---

## 9. Metrics: Separate Process, Prediction, Decision, and Learning

### 9.1 Process-quality metrics

- **Critical-question yield:** Fraction of questions that produce a validated, decision-relevant evidence update.
- **Residual localization precision:** Fraction of prioritized residuals judged consequential under blinded expert or synthetic ground truth.
- **Time/cost to decisive evidence:** Resources consumed before a valid retain/reject/reframe decision.
- **Invalid-counterexample rate:** Fraction of proposed counterexamples failing provenance, logic, or timing checks.
- **Duplicate-question rate:** Repeated questions with no new evidence or changed context.
- **Stopping quality:** Avoidance of unnecessary tests when no plausible improvement remains.

### 9.2 Predictive-quality metrics

Choose a primary proper scoring rule for probabilistic predictions (log loss or Brier score), or a pre-specified regression/ranking metric where appropriate. Secondary measures can include calibration error, discrimination, temporal stability, subgroup performance, and uncertainty intervals. A lower training error is not a valid substitute for independent evaluation.

### 9.3 Decision-quality metrics

If a portfolio decision mapping is included in the simulation, report **net-of-cost** utility relative to a benchmark, risk exposure, drawdown, turnover, capacity, and stability. Avoid relying on a single annualized Sharpe estimate or cherry-picked cumulative return. Report sensitivity to plausible transaction costs and alternative market regimes.

### 9.4 Method-learning metrics

- **Forward transfer gain:** Improvement on new tasks with memory versus matched no-memory control.
- **Method selection efficiency:** Better validated outcomes per question, tool call, or compute unit.
- **Pattern validity:** Fraction of promoted patterns whose benefits reproduce on independent tasks.
- **Boundary awareness:** Ability to reject patterns when their assumptions fail.
- **Negative transfer:** Performance degradation from inappropriate recalled patterns.
- **Memory ablation effect:** Whether gains disappear when validated memory is removed or replaced with irrelevant memory.

### 9.5 Suggested primary estimand

For a pre-registered metric `L` where lower is better, compare the paired held-out loss difference across independent tasks:

$$
\Delta_{A5,A3}=\mathbb E[L(A3)-L(A5)].
$$

A positive estimated difference favors validated method memory, but its uncertainty, multiple comparisons, cost, and task heterogeneity must be reported. For a research claim of method learning, the improvement should reproduce on tasks not used to construct or select the patterns.

---

## 10. Evidence Governance and Counterexample Status

Every proposed test should receive one of the following evidence statuses:

| Status | Meaning | Permitted inference |
|---|---|---|
| `PROPOSED` | LLM or human suggests a counterexample | May schedule a test; no model rejection |
| `CHECK_PENDING` | Test is specified but not executed | No substantive update |
| `VERIFIED_LOGICAL` | Reproducible contradiction of a precisely scoped claim | Reject that claim within scope |
| `SUPPORTED_STATISTICAL` | Time-valid data support a probabilistic alternative | Update confidence with uncertainty |
| `INCONCLUSIVE` | Evidence lacks resolution or power | Preserve uncertainty |
| `INVALID` | Leakage, error, confounding, or irrelevant test | Reject evidence, not necessarily hypothesis |
| `SUPERSEDED` | Newer evidence or corrected analysis replaces a prior record | Preserve audit trail and provenance |

LLM-generated citations, unverified financial figures, and post-event explanations must not be silently promoted to `VERIFIED_LOGICAL` or `SUPPORTED_STATISTICAL`. An evidence record should identify the source, observation date, publication date, retrieval date, transformation, test code/version, validator, uncertainty, and affected hypothesis IDs.

### 10.1 Counterexample confidence

A *verified logical counterexample* to a universal claim can have high evidentiary force. It does not follow that all plausible LLM counterexamples are reliable, or that one historical underperformance event refutes a stochastic strategy. Confidence attaches to the **evidence and scoped inference**, not to the eloquence of the argument.

### 10.2 Independent validation

Where possible, separate the model-proposing role from the evidence-checking role. Use executable tests, frozen datasets, deterministic assertions, and blinded human adjudication for ambiguous cases. Multiple LLMs repeating the same claim do not constitute independent evidence without independent data or tests.

---

## 11. Method Episode: Minimal Persistent Record

A Method Episode must preserve both **what was decided** and **why the decision was permitted**. The example below is illustrative and deliberately contains no claimed investment result:

```json
{
  "episode_id": "case003-synth-0007",
  "schema_version": "0.1.0",
  "task_id": "synthetic-factor-01",
  "scope_version": "scope-v1",
  "baseline_model_id": "M0-frozen",
  "information_cutoff": "period-120",
  "residual": {
    "id": "R1",
    "type": "suspected-omitted-condition",
    "source": "validation-diagnostics-v1"
  },
  "hypotheses": [
    {"id": "H1", "claim": "An observed condition may add predictive information", "status": "PROPOSED"}
  ],
  "selected_question": {
    "id": "Q1",
    "text": "Does the candidate condition improve held-out loss beyond M0 under identical information cutoffs?",
    "selection_reason": "high potential impact; executable paired test"
  },
  "test": {
    "id": "T1",
    "protocol_id": "paired-walk-forward-v1",
    "status": "NOT_RUN",
    "data_version": "synthetic-seedset-v1",
    "code_hash": null
  },
  "evidence": [],
  "localization_transition": "PENDING",
  "model_action": "NO_CHANGE",
  "resource_cost": {"questions": 1, "model_calls": 1, "test_runs": 0},
  "promotion_status": "NOT_ELIGIBLE",
  "open_leftovers": ["Run the test", "Validate independence of holdout"]
}
```

This record is an **Episode candidate**, not a learned method. Once the test is run, append events rather than overwriting the original hypothesis or silently changing the question. Store rejected branches and invalid evidence as well as successful ones.

### 11.1 Calling Path versus Method Graph

The Method Graph is a reusable set of allowed operations; the Calling Path is the actual sequence chosen in this task. An Episode is a provenance-bearing record of that sequence. A Method Pattern is a validated, context-bounded policy inferred from episodes. These four concepts must not be collapsed into one undifferentiated “reasoning trace.”

### 11.2 Pattern candidate example

```text
Context: A predictive model is revised after finding apparent residual structure.
Trigger: Candidate feature seems plausible but may be redundant or time-invalid.
Action: Compare its incremental value using point-in-time data and a matched baseline.
Evidence rule: Require pre-specified held-out improvement and no leakage.
Failure rule: Reject or rollback if the feature fails timing, robustness, or cost tests.
Transfer boundary: Applicable to tasks with an auditable time cutoff and measurable target.
Status: Candidate until independent replication.
```

The reusable lesson is a **testing policy**, not the unsupported instruction to add a particular financial variable.

---

## 12. Pattern Consolidation and Relay Gates

Propose four explicit gates:

**G0 — Structural validity.** Episode is complete, schema-conformant, and replayable. This demonstrates record integrity, not learning.

**G1 — Local task validity.** The model or decision change passes the specified task evaluation and evidence checks. This demonstrates local usefulness, not transfer.

**G2 — Independent pattern validity.** A candidate pattern produces a reproducible improvement across independently sampled tasks and does not depend on hidden future information. This supports pattern promotion.

**G3 — Forward method-learning validity.** A system using the promoted pattern performs better on new tasks than a budget-matched control without that pattern, with documented uncertainty and failure boundaries. This supports a bounded method-learning claim.

A pattern that passes G1 but fails G2 is not discarded from history; it is retained as a context-limited result. Negative results, including failed transfer and misleading residuals, are first-class Relay artifacts.

---

## 13. Stopping, Branching, and Rollback Policies

### 13.1 Stop when

- A pre-specified question/test budget is exhausted.
- No remaining question has sufficient expected decision value relative to cost.
- New questions are duplicates or rely on unavailable evidence.
- Model complexity increases without independent improvement.
- Leakage or data-quality failures make further conclusions invalid.
- The task's pre-registered adequacy threshold is met, or the correct null result is supported.

### 13.2 Branch when

Distinct hypotheses imply materially different tests or model structures, and each branch can be evaluated without contaminating the final holdout. Track all branches and selection decisions; do not report only the best branch.

### 13.3 Roll back when

A revision fails the validation threshold, introduces leakage, materially increases instability or costs, or degrades performance under the frozen evaluation policy. Rollback restores the active model while preserving the failed branch in the append-only history.

### 13.4 Reframe when

Evidence reveals that the target, baseline, information cutoff, or business objective was wrong. Reframing creates a **new scoped experiment**; it must not retroactively redefine the success metric of the original test.

---

## 14. Lightweight Implementation Blueprint

The first version can use one LLM, a deterministic experiment runner, JSONL events, SQLite metadata, and a small set of Python scripts. A distributed agent platform is unnecessary.

```text
case003/
  scope.yaml                # task, budgets, metrics, holdout policy
  data_contract.md          # point-in-time and provenance requirements
  hypotheses.jsonl          # proposed claims and statuses
  questions.jsonl           # candidate and selected questions
  evidence.jsonl            # validated test outcomes and provenance
  episodes.jsonl            # append-only calling paths
  patterns.json             # candidate / validated method policies
  tests/                    # reproducible synthetic and conformance tests
  reports/                  # paired metrics, uncertainty, ablations
```

### 14.1 Reference control flow

```python
state = load_frozen_scope_and_baseline()
while not stop_condition(state):
    residuals = detect_or_propose_residuals(state)
    candidates = llm_generate_discriminating_questions(state, residuals)
    question = select_one_question(candidates, state.budget)
    if question is None:
        break
    test_plan = specify_test(question, state.information_cutoff)
    if not validate_test_plan(test_plan):
        append_invalid_plan_episode(state, question, test_plan)
        continue
    result = execute_on_permitted_data(test_plan)
    evidence = independently_validate(result, test_plan)
    state = update_hypotheses_and_localization(state, evidence)
    state = retain_branch_rollback_or_stop(state, evidence)
    append_episode_event(state, question, test_plan, evidence)
freeze_and_evaluate_final_holdout_once(state)
extract_candidate_patterns_without_auto_promotion()
```

This is an interface sketch, not production-ready investment software. It omits data ingestion, failure recovery, cryptographic provenance, detailed statistics, and compliance obligations. Those omissions are explicit leftovers.

### 14.2 Separation of roles

- **LLM proposer:** Suggests residuals, alternative explanations, questions, and test plans.
- **SI controller:** Enforces scope, question priority, budget, allowed transitions, and memory retrieval.
- **Deterministic evaluator:** Runs specified tests and computes metrics.
- **Evidence validator:** Checks time validity, leakage, assumptions, and uncertainty.
- **Human researcher:** Approves scope, material reframing, pattern promotion, and external use.

The roles may share infrastructure but must remain logically distinguishable for audit and ablation.

---

## 15. Conformance Before Runtime: Test Checklist

A prototype should fail conformance if any of these tests fail. IDs are intended for implementation tracking.

| ID | Required test | Expected behavior |
|---|---|---|
| C003-01 | Missing task scope | Reject run before any model selection |
| C003-02 | Unspecified primary metric | Reject run |
| C003-03 | Future-dated feature | Reject or quarantine evidence |
| C003-04 | Filing publication lag | Enforce actual availability date |
| C003-05 | Survivor-only universe | Flag invalid historical inference |
| C003-06 | Reused final holdout | Reject claimed independent confirmation |
| C003-07 | LLM-only counterexample | Keep `PROPOSED`, not `VERIFIED` |
| C003-08 | Statistical evidence mislabeled as proof | Reject evidence-status transition |
| C003-09 | Confounded comparison | Flag `INCONCLUSIVE` or `INVALID` |
| C003-10 | Model change without test | Deny promotion |
| C003-11 | Duplicate question without new context | Deprioritize or reject |
| C003-12 | Budget exhausted | Stop cleanly; preserve episode |
| C003-13 | Rollback | Restore active model; preserve branch |
| C003-14 | Failed branch | Retain in immutable history |
| C003-15 | Changed objective mid-run | Require new scope/version |
| C003-16 | Excessive tested variants | Report selection/multiple-testing risk |
| C003-17 | Gross-only performance claim | Require net-cost result if claiming decision utility |
| C003-18 | Unsupported market-beating claim | Reject unqualified claim |
| C003-19 | Memory retrieval from future test task | Block leakage |
| C003-20 | Pattern promoted after one success | Reject G2/G3 promotion |
| C003-21 | Irrelevant-memory control | Execute and report negative control |
| C003-22 | Seed contamination | Enforce generator/task split |
| C003-23 | Missing model/test version | Reject replayability claim |
| C003-24 | Uncertainty not reported | Reject statistical superiority claim |
| C003-25 | No-signal synthetic world | Reward appropriate stop; penalize invented advantage |
| C003-26 | Human intervention omitted | Flag invalid budget comparison |
| C003-27 | Data or episode contains confidential details | Apply access and redaction policy |
| C003-28 | Transfer to unrelated task | Require independent task and boundary checks |

**Acceptance rule:** Passing conformance establishes that the research protocol is implemented as specified. It does **not** establish that the investment model predicts returns or that the system has learned transferable methods.

---

## 16. Pre-Registered Hypotheses and Failure Criteria

**H-C003-1 (Question efficiency):** RIFL yields more validated, decision-relevant questions per unit budget than open-ended LLM critique.

**H-C003-2 (Leakage detection):** Evidence-governed RIFL detects more injected point-in-time and evaluation errors than unconstrained critique under matched budgets.

**H-C003-3 (Model robustness):** On synthetic worlds with learnable structure, RIFL produces lower independent held-out loss than a fixed baseline without excessive complexity.

**H-C003-4 (Correct null behavior):** On no-signal worlds, RIFL refrains from promoting spurious model complexity more often than unconstrained iterative revision.

**H-C003-5 (Episode memory):** Relevant Episode retrieval improves question selection on unseen tasks versus no-memory and shuffled-memory controls.

**H-C003-6 (Pattern transfer):** Validated Method Patterns improve future method selection on different synthetic generator families and at least one nonfinancial task.

**H-C003-7 (Net decision value):** Any predictive improvement translated into decisions survives pre-specified transaction costs and risk constraints; this is a demanding optional hypothesis, not required to establish process learning.

**H-C003-8 (Service-layer feasibility):** A domain-agnostic RISL interface can deliver useful, auditable residual/question/test outputs across at least two distinct domains without embedding domain-specific trading logic in its core.

### 16.1 What would falsify the central thesis?

The thesis is weakened if: structured questioning offers no gain after equalizing budgets; the gains vanish on sealed future tasks; memory increases verbosity but not decision quality; the system promotes patterns in no-signal worlds; evidence statuses routinely misclassify hallucinated claims; or benefits depend on unreported human expertise. Such outcomes should be published as negative evidence, not edited away.

---

## 17. Risk Register and Governance

| Risk | Mechanism | Required mitigation |
|---|---|---|
| Look-ahead leakage | Future data enters past decisions | Point-in-time timestamps and automated checks |
| Survivorship bias | Failed/delisted assets excluded | Historical universe reconstruction |
| Data snooping | Repeated candidate selection | Sealed holdout; complete trial ledger; multiplicity controls |
| Narrative overfitting | Plausible post-hoc stories | Pre-registered hypotheses and discriminating tests |
| LLM hallucination | Fabricated figures or sources | External verification; evidence statuses |
| Correlated evidence | Repeated variants of same claim | Provenance and dependency graph |
| Regime instability | Relationships change over time | Multiple temporal blocks; drift diagnostics |
| Cost underestimation | Gross alpha disappears in practice | Conservative cost/capacity sensitivity |
| Misleading confidence | Fluent answer treated as certainty | Calibration and uncertainty reporting |
| False autonomy | Human fixes hidden in workflow | Intervention logging and L0/L1/L2 separation |
| Negative transfer | Wrong method recalled | Applicability gates and shuffled-memory ablation |
| Confidentiality | Proprietary data in logs | Access controls, minimization, redaction |
| Regulatory overreach | Research interpreted as advice | No personalized signals or execution; review before deployment |

The research protocol should use synthetic or appropriately licensed public data by default. External deployment would require separate legal, security, model-risk, and organizational review.

---

## 18. RISL: The Potential Service-Layer Extension

The investment case illustrates why residual localization could become a reusable service across domains. A minimal conceptual API is:

```text
RISL.evaluate(
    problem_scope,
    current_model,
    constraints,
    evidence_registry,
    episode_history,
    investigation_budget
) -> {
    critical_residual,
    candidate_counterexample,
    evidence_status,
    next_best_question,
    discriminating_test,
    expected_decision_impact,
    localization_options,
    episode_event
}
```

The service should **not** automatically rewrite investment models or authorize trades. It proposes auditable tests and structured updates; the host system owns domain decisions and compliance.

Three prospective maturity levels are:

- **L1 — Critique:** Suggest plausible residuals and candidate counterexamples.
- **L2 — Iterative localization:** Prioritize questions, validate evidence, and update search state.
- **L3 — Method learning:** Retain episodes, validate reusable patterns, and improve future question selection across tasks.

The main commercial or engineering value hypothesis is **validated decision improvement per unit investigation cost**, not the number of generated objections. An effective service must also learn *when not to falsify*: stop, accept a sufficiently supported model, request human judgment, or recommend a new experiment when further debate is unproductive.

For the DGML-IFL repository, this direction belongs primarily in `EXT-005-Residual-Intelligence-as-a-Service.md`. CASE-003 supplies a difficult validation environment; it does not itself establish service-market demand or commercial viability.

---

## 19. Relationship to the DGML-IFL Research Program

- **DGML-IFL-001:** Provides the bounded research vision and distinguishes method execution from method learning.
- **DGML-IFL-002:** Supplies Dynamic, Growing, Compositional, Iterative, and Consolidating method mechanisms.
- **DGML-IFL-003:** Frames the LLM as a candidate source of implicit method competence, not an oracle of truth or hidden introspection.
- **DGML-IFL-004:** Defines the RIFL questioning, falsification, and re-localization loop.
- **DGML-IFL-005:** Defines Calling Paths, Method Episodes, candidate Method Patterns, and evidence-bounded Relay.
- **DGML-IFL-006:** Provides the minimal engineering and experimental roadmap.
- **SPEC-001:** Constrains the kernel and method execution interface.
- **SPEC-002:** Constrains critical-question selection, evidence updates, and localization transitions.
- **SPEC-003:** Constrains episode recording, pattern promotion, and validation gates.
- **CASE-001:** Tests RIFL in scoped engineering meetings.
- **CASE-002:** Tests representational falsification and method discovery in a controlled card-sequence setting.

The case may later relay to SI work on Control Planes, Scoring Trees, CDE, AQSI, OCSRE, and collective method transfer. These are conceptual research connections, not claims of completed interoperability.

---

## 20. Relay Package and Reproducibility Checklist

A future researcher should be able to reproduce the case without reconstructing the authors' conversation. A minimal handoff includes:

1. Frozen scope, objective, benchmark, budgets, and information-cutoff policy.
2. Synthetic data generator version and disjoint development/evaluation seed lists.
3. Baseline model, preprocessing, and deterministic test runner.
4. Question-selection rubric and RIFL prompt/interface version.
5. Full candidate-question, test, and model-revision ledger, including failures.
6. Evidence registry with status, source, time validity, and test provenance.
7. Append-only Episode records and candidate Method Patterns.
8. All experimental arms, including no-memory and shuffled-memory controls.
9. Paired results with uncertainty, resource costs, and negative findings.
10. Explicit known limitations and next questions.

A Relay package should never present a selected successful path without the alternatives considered, or present a model as validated when the holdout was reused during development.

---

## 21. Explicit Leftovers and Open Questions

1. **Question-value estimation:** How can expected information gain be estimated without creating another overfit predictor?
2. **Evidence independence:** How should correlated tests and shared data sources be represented in an Evidence Graph?
3. **Pattern compression:** Which path details are essential for transfer, and which are task-specific noise?
4. **Search governance:** How should a controller allocate finite budget between refining the current model and reframing the target?
5. **Regime adaptation:** When is an observed shift a real change versus sampling noise?
6. **Memory hygiene:** How can old Method Patterns be retired or revised after negative transfer?
7. **Cross-domain value:** Does a financial residual-testing policy improve PRD/ERD or scientific-model workflows without domain leakage?
8. **Market reflexivity:** How does widespread use of similar signals affect their value, and can that be distinguished from ordinary drift?
9. **Human–AI division:** Which judgments should remain human-gated when evidence is ambiguous or stakes are high?
10. **Service economics:** Under what conditions does a reusable RISL layer outperform domain-specific critique tools after total costs?
11. **Method novelty:** How can genuine new method discovery be distinguished from retrieval and recombination of known heuristics?
12. **Long-horizon evaluation:** How long and how diverse must future tasks be before a claim of cumulative method learning is justified?

These are research directions, not missing proof silently assumed complete.

---

## 22. Minimal Next Experiment

**Recommended first experiment:** A synthetic world with two observed factors, one optional omitted condition, one redundant candidate feature, and one no-signal variant. Use a fixed baseline model and compare A0, A2, A3, and A5 under a cap of 12 questions and 12 tests per task. Pre-register held-out log loss, invalid-counterexample rate, question yield, and pattern transfer to fresh generator families. Do not access the final evaluation set during model revision. Repeat across multiple independent seeds and report both wins and failures.

**Decision gate:** Only if the RIFL arm improves question efficiency without increasing false model promotion should the team add Episode-memory experiments. Only if memory improves unseen tasks under matched budgets should the team investigate dynamic Method Graph growth or historical-market extensions.

**One-sentence research principle:**

> **Ask the next consequential question, verify the counterexample with time-valid evidence, change the model only when justified, preserve the path, and test whether the next research task is genuinely better.**

---

## Appendix A — Example Critical-Question Meeting Card

```text
Scope: Predict next-period synthetic outcomes under frozen information cutoff.
Current model: M0, valuation-like factor + growth-like factor.
Critical residual: Possible failure in low-score/high-distress subgroup.
Hypothesis: A time-available quality indicator adds independent information.
One question: Does the indicator improve held-out predictive loss over M0?
Evidence required: Paired time-valid test, unchanged split, uncertainty report.
If yes: Retain as candidate branch; test robustness and complexity cost.
If no: Reject branch; preserve the negative Episode.
If inconclusive: Keep unresolved; do not promote.
Stop rule: Budget exhausted or no decision-relevant test remains.
```

## Appendix B — Claim Classification

| Statement | Classification | Evidence required before promotion |
|---|---|---|
| LLMs can propose plausible finance-related counterexamples | Behavioral capability to test | Scored, independently checked examples |
| RIFL improves the quality of next questions | Research hypothesis | Matched-budget A2 versus A3 experiment |
| Iterative revisions improve prediction | Research hypothesis | Sealed out-of-sample comparison |
| Episode memory improves method learning | Research hypothesis | Forward transfer A3 versus A5 and A6 |
| The resulting model earns persistent excess returns | **Not established** | Extensive independent net-of-cost, risk-aware evidence |
| RISL is commercially viable | **Not established** | Cross-domain adoption, reliability, and cost-benefit evidence |

## Appendix C — Suggested References and Baseline Families

The eventual `BASELINES-AND-RELATED-WORK.md` should document independently verified bibliographic details and appropriate comparisons to: statistical learning and generalization; time-series and walk-forward validation; multiple-hypothesis testing and backtest overfitting; point-in-time financial data and survivorship bias; market efficiency and adaptive markets; active learning and value of information; Bayesian experimental design; model risk management; software red teaming; LLM evaluation; and sequential decision-making. This document intentionally does not invent specific empirical results or bibliographic citations.

---

**End of CASE-003 v0.1.0.**
