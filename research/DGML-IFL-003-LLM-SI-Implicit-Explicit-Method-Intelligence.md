# DGML-IFL-003 — LLM–SI Implicit–Explicit Method Intelligence

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** DGML-IFL-003  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Architectural hypothesis and experimental research specification; not a validated implementation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Companions:** `DGML-IFL-001-Research-Vision-and-Scope.md`; `DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md`

## Abstract

Large language models (LLMs) display extensive **implicit method competence**: in a suitable context, they can propose decompositions, identify assumptions, generate counterexamples, compare alternatives, and select plausible next investigative steps. These abilities are observable in behavior, but neither their internal representation nor their persistence across tasks should be inferred from fluent explanations alone. This paper proposes a complementary role for **Structural Intelligence (SI)**: make candidate method operations explicit, locate residuals, control method selection and branching, distinguish conjectures from evidence, preserve calling paths, validate outcomes, and consolidate transferable method patterns. The resulting **implicit–explicit bridge** is a research hypothesis about system design, not a claim that SI can directly read an LLM's latent algorithms.

The first testable realization is a lightweight **Residual-Driven Iterative Falsification and Localization (RIFL)** loop. An LLM supplies candidate hypotheses, counterexamples, and discriminating questions; an explicit controller selects a bounded next action, obtains independent evidence where feasible, updates the problem state, and records a method episode. Across tasks, validated episodes may inform method retrieval and policy revision. We specify operational boundaries, interfaces, failure modes, evidence contracts, baselines, and experiments to determine whether the explicit layer adds value beyond ordinary prompting, long-context conversation, and fixed workflows.

**Keywords:** LLM; Structural Intelligence; implicit method competence; explicit method learning; residual-driven localization; falsification; calling path; method episode; evidence provenance; question selection; collective relay.

---

![Fig-003: LLM-SI Implicit-Explicit Bridge](../figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

*Hypothesized interface from LLM-generated candidate reasoning and questions to SI-structured, evidence-traceable method artifacts.*

---

## 1. Research Question and Motivation

A striking feature of contemporary LLM use is the contrast between **strong local answers** and **unreliable end-to-end problem solving**. A model may explain a valuation caveat, expose a database cardinality error, or suggest a debugging experiment accurately, yet fail to assemble a robust investment model, schema, or software system. The distinction matters: the first requires a competent local response; the second requires the coordinated selection, ordering, verification, revision, and preservation of many responses under changing constraints.

This paper asks:

> Can observable LLM method competence be converted, through an explicit SI-style control and evidence layer, into a system that accumulates *validated improvements in how it chooses and revises methods*?

The intended contribution is not to assert that LLMs lack methods, nor to assume that their generated rationales reveal hidden computation. Rather, it is to explore whether a **division of labor** improves reliability and transfer:

- **LLM:** a rich, context-sensitive generator of candidate methods, hypotheses, analogies, questions, and counterexamples.
- **SI:** an explicit substrate for problem localization, structured control, method composition, scoring, evidence status, path logging, and validation.
- **External world / tools / people:** the source of measurements, executable tests, domain decisions, and adjudication when textual reasoning is insufficient.

The bridge is successful only if it produces measurable benefits, not merely longer or more elaborate traces.

## 2. What “Implicit Method Intelligence” Does—and Does Not—Mean

### 2.1 An operational definition

Here, **implicit method competence** means an LLM's *observable ability* to perform a method-like operation without being given a fully specified, executable method graph. Examples include selecting a decomposition, asking a discriminating question, constructing a counterexample, or revising a plan after feedback.

This is a behavioral definition. It does **not** establish that the model contains a discrete internal method library, a human-like intention, an inspectable execution path, or durable learning from every conversation.

### 2.2 Four distinguishable capability levels

| Level | Behavioral claim | Illustrative evidence | What is *not* established |
|---|---|---|---|
| M1 — Recognition | Reproduce or identify a known method | Explain a standard debugging or evaluation procedure | Independent method invention |
| M2 — Selection / composition | Choose and combine methods for context | Select differential testing before broad refactoring | Optimality or robust transfer |
| M3 — Within-task adaptation | Revise method choice after observed feedback | Switch hypotheses after a failed test | Persistent cross-task learning |
| M4 — Cross-task method learning | Improve future method policies through retained experience | Higher held-out performance using validated episodes | Automatic parameter-level learning or universal generalization |

The proposed DGML-IFL system aims to test M4 **at the system level** through external memory and policy adaptation. It does not require changes to the LLM's weights.

### 2.3 Why generated explanations are not internal traces

An LLM may describe a convincing sequence of steps after producing an answer. That description is useful as a **candidate explanation or method proposal**, but should not be treated as direct access to the actual internal computation. Likewise, a multi-turn conversation that appears to discover a new method does not establish that the same sequence occurred inside the model. Claims about latent representations require independent mechanistic or behavioral investigation.

A practical rule follows: **extract observable operations, not alleged hidden thoughts**. Preserve what was asked, proposed, tested, accepted, rejected, and revised; do not infer inaccessible internal processes.

## 3. The Complementary SI Role: Explicit Method Structure

SI is used here as a family of *candidate engineering structures*, not as an empirically proven superior reasoning paradigm. Its relevant functions are:

1. **Localization:** identify the current decision-relevant residual rather than exploring every possible issue.
2. **Control Plane:** constrain scope, budget, permitted actions, stop conditions, and responsibility for decisions.
3. **Scoring:** rank candidate questions or tests by likely decision impact, uncertainty reduction, testability, and cost.
4. **Branching and rollback:** preserve alternatives, reverse unsupported updates, and reopen previously closed questions when evidence changes.
5. **Evidence ledger:** record provenance, validity boundaries, and the difference between a candidate counterexample and a verified one.
6. **Calling Path / Episode Memory:** preserve actual method choices and consequences, including failed and abandoned branches.
7. **Consolidation and Relay:** promote recurring validated patterns for reuse, with versioning and applicability boundaries.

These functions can be implemented initially with ordinary structured records, a small controller, tests, and an LLM API. Full autonomous agents, distributed infrastructure, and self-modifying source code are out of scope for the first experiment.

## 4. The Implicit–Explicit Bridge

### 4.1 Three distinct objects

Avoid conflating:

- **Implicit competence:** the LLM's observed ability to propose a useful step.
- **Explicit candidate method:** a structured proposal with inputs, preconditions, expected evidence, and possible failure conditions.
- **Validated reusable method pattern:** a candidate method that has passed defined checks and shows value on new tasks.

The conversion from the first to the third is **not automatic**. It requires selection, external testing, and cautious consolidation.

### 4.2 Bridge pipeline

```text
Task / Scope / Constraints / Evidence
                |
                v
        LLM Candidate Generator
   hypotheses | methods | counterexamples
                |
                v
      SI Localization + Scoring
   relevance | uncertainty | testability
                |
                v
       Selected Question / Test
                |
                v
      Independent Evidence Check
   execution | documents | measurement
                |
                v
   Update Problem State + Method Graph
                |
                v
     Record Calling Path / Episode
                |
                v
   Validate Pattern on New Problems
                |
                v
   Promote / Restrict / Reject / Relay
```

**Interpretation:** the LLM provides proposals; the explicit layer maintains the *state of warranted belief* and the *history of decisions*. A fluent proposal is not yet a validated method asset.

### 4.3 State representation

For a lightweight implementation, let

$$
X_t=(P_t,S_t,G_t,C_t,E_t,R_t,M_t,H_t,B_t),
$$

where $P$ is the problem representation; $S$ is current working state; $G$ is the goal; $C$ is constraints; $E$ is the evidence ledger; $R$ is the residual set; $M$ is the active method graph; $H$ is calling-path history; and $B$ is the remaining budget. The state is intentionally a **design abstraction**, not a claim that every variable must be explicitly modeled in a first prototype.

A candidate action $a_t$ might be `ask`, `test`, `branch`, `revise`, `retrieve`, `stop`, or `escalate`. Its outcome updates both problem state and, when justified, the method-selection policy:

$$
(X_{t+1},\,\Delta\pi_t)=\mathrm{EvaluateAndUpdate}(X_t,a_t,o_t).
$$

A nonzero $\Delta\pi_t$ should be **evidence-gated**: one plausible answer is not sufficient to promote a new policy.

## 5. RIFL as the First Engineering Interface

**Residual-Driven Iterative Falsification and Localization (RIFL)** is the deliberately narrow entry point. It asks the LLM to supply a **small number of discriminating candidate questions**, not an unconstrained essay.

A minimal cycle:

1. **Locate residual:** identify an unresolved issue that can change a decision.
2. **State hypothesis:** make assumptions and predicted consequences explicit.
3. **Generate challenge:** request a counterexample or test that discriminates among plausible hypotheses.
4. **Select next action:** score decision impact, uncertainty, testability, cost, and risk.
5. **Obtain evidence:** execute a test, consult authoritative sources, or request a human decision.
6. **Update:** reject, narrow, revise, branch, defer, or retain the hypothesis.
7. **Record:** save the question path, evidence status, outcome, and cost.
8. **Stop or repeat:** apply bounded stopping rules; do not require endless critique.

The meeting-friendly shorthand is:

> **One Residual → One Critical Question → One Evidence Update → One Re-localization.**

This is a **default interaction discipline**, not an absolute restriction: some tasks require parallel tests, creative proposal generation, or direct execution.

### 5.1 Question selection

A candidate question should be evaluated for its expected **decision-relevant information gain** and cost. A provisional heuristic is:

$$
\mathrm{Priority}(q) \approx
\frac{\mathrm{Impact}(q)\,\mathrm{Uncertainty}(q)\,\mathrm{Testability}(q)}{\mathrm{Cost}(q)+\epsilon}.
$$

This is not a calibrated probability or a validated universal score. A first prototype can use ordinal judgments with explicit rationales, then compare those judgments to observed outcomes. High-impact questions with low testability may be routed to a human or marked unresolved rather than discarded.

### 5.2 Evidence status and falsification semantics

| Status | Meaning | Permitted consequence |
|---|---|---|
| `proposed` | LLM-generated challenge without verification | Queue for evaluation |
| `supported` | Some relevant evidence exists, with caveats | Update confidence conditionally |
| `verified_counterexample` | A reproducible counterexample contradicts a stated universal claim under its assumptions | Reject or restrict that claim |
| `inconclusive` | Evidence cannot distinguish alternatives | Preserve uncertainty; design next test |
| `refuted_challenge` | Candidate counterexample failed verification | Retain original hypothesis provisionally |
| `out_of_scope` | Challenge is irrelevant to current decision boundary | Defer or discard with rationale |

A verified counterexample to a universal statement can have decisive logical force **within the specified assumptions**. A single adverse observation about a probabilistic claim normally cannot. Distinguish logical contradiction, statistical evidence, causal inference, and operational failure.

## 6. Why High-Confidence Local Answers Do Not Guarantee a Strong Global Model

A recurring motivation is the observation that LLMs may answer many narrow domain questions competently while struggling to build a consistently superior end-to-end system. Consider an investment-model example: the model can discuss valuation traps, cash-flow quality, industry cycles, expectations, and execution costs. A RIFL controller might use those observations to propose successive revisions.

However, **locally accurate domain explanations do not automatically imply predictive alpha**. Important obstacles include correlated errors, incompatible assumptions, changing regimes, selection bias, data leakage, transaction costs, and the possibility that information is already reflected in prices. Repeatedly revising a model until it explains historical failures can increase overfitting.

A defensible workflow therefore distinguishes:

- **Logical refinement:** remove internal contradictions and missing assumptions.
- **Empirical improvement:** improve pre-registered, held-out, or forward-looking metrics.
- **Economic value:** improve net risk-adjusted outcomes after costs, capacity, and uncertainty.

These are different claims. The first does not prove the second; the second does not automatically prove the third. Investment applications should be treated as a **stress-test research case**, not a promise of profitable trading or investment advice.

## 7. Learning the Falsification Strategy Itself

RIFL becomes **method learning** only when experience changes subsequent method behavior. For example, a system may learn that checking for data leakage is often more valuable than tuning a scoring threshold, or that questioning an ERD's assumed one-to-one relation is more useful than discussing index selection before cardinality is settled.

The learning target is a policy over **next method actions**, not simply a collection of correct answers:

$$
\pi(a\mid P,S,E,R,H,B) \longrightarrow \text{selection of the next bounded investigation action}.
$$

A candidate pattern should record:

- **Context:** when the method applies and when it does not.
- **Trigger residual:** what kind of uncertainty or contradiction warrants its use.
- **Action sequence:** which question, test, or branch was selected and why.
- **Evidence requirement:** what would count as confirmation or falsification.
- **Observed effect:** decision change, verified error discovery, cost, and downstream outcome.
- **Failure and stop conditions:** when not to use the pattern.

The system should learn both **where to cut** and **when not to cut**. More questions, more branches, and more elaborate methods are not inherently better.

## 8. Method Graph, Calling Path, Episode, and Pattern

These objects must remain distinct:

| Object | Definition | Primary purpose |
|---|---|---|
| **Method Unit** | Callable procedure with typed inputs, outputs, preconditions, and evidence needs | Reusable action |
| **Method Graph** | Available operations and valid composition/branching relationships | Space of possible action paths |
| **Calling Path** | Actual ordered or partially ordered actions taken | What happened |
| **Method Episode** | Calling path plus problem state, evidence, costs, outcomes, and residuals | Auditable experience |
| **Method Pattern** | Generalized, conditionally reusable selection or adaptation rule | Candidate cross-task learning |

The **execution graph** may be mutable; the **episode record** should be append-only or otherwise preserve revision history. Rewriting history to match a later successful interpretation destroys useful evidence about the learning process.

### 8.1 Minimal episode example

```json
{
  "episode_id": "example-erd-001",
  "task_type": "ERD_review",
  "scope": "order_payment_relationship",
  "residual": "payment_cardinality_undefined",
  "hypothesis": "each_order_has_exactly_one_payment",
  "candidate_question": "Are partial payments, retries, or refunds supported?",
  "evidence_status": "inconclusive",
  "evidence_source": null,
  "action": "request_product_owner_clarification",
  "decision_change": null,
  "outcome": "pending",
  "cost_units": 1,
  "pattern_promotion": "blocked_pending_validation"
}
```

This is an **illustrative schema instance**, not a measured experimental result. A later verified product requirement may justify changing the ERD; the question alone does not.

## 9. Architecture Boundaries and Responsibility

A reliable LLM–SI collaboration should separate **proposal**, **selection**, **verification**, and **authorization**.

| Function | Proposed owner | Boundary |
|---|---|---|
| Generate hypotheses and candidate questions | LLM | No automatic evidence status upgrade |
| Maintain scope, constraints, and action budget | Explicit controller | Cannot silently override human policy |
| Rank candidate method actions | Scoring policy + optional LLM estimate | Scores must be logged and calibrated |
| Run deterministic tests | Tools / test harness | Preserve inputs and outputs |
| Adjudicate domain-dependent claims | Domain expert or trusted evidence process | Record uncertainty and provenance |
| Update active problem and method state | Controller | Reversible, versioned where feasible |
| Promote transferable patterns | Validation gate | Require cross-task evidence |
| Authorize high-impact decisions | Accountable human / designated system | Separate from model fluency |

For first implementation, **conformance-before-runtime** and **explicit leftover** are useful governance principles: define allowable state transitions before automating them, and record what remains unknown or unverified.

## 10. Failure Modes and Countermeasures

### 10.1 Plausible but fabricated counterexamples

**Risk:** LLM supplies a vivid scenario unsupported by facts.  
**Countermeasure:** status `proposed`; independent test or authoritative evidence before promotion.

### 10.2 Shared model bias and artificial debate

**Risk:** several LLM agents agree because they share training biases, not because evidence is independent.  
**Countermeasure:** distinguish independent evidence sources from repeated model assertions; measure source diversity.

### 10.3 Endless falsification and scope drift

**Risk:** the controller continually invents new objections and never decides.  
**Countermeasure:** explicit scope, time budget, decision threshold, risk-based stop rule, and escalation path.

### 10.4 Local-to-global inference failure

**Risk:** individually sensible revisions interact badly or overfit prior examples.  
**Countermeasure:** system-level tests, holdout tasks, ablations, complexity penalties, and checks for interaction effects.

### 10.5 Reward hacking in evolving scoring policies

**Risk:** a system learns to maximize its own question score or validation proxy rather than actual decision quality.  
**Countermeasure:** separate proposal policy from validation criteria; freeze evaluation sets; audit score changes.

### 10.6 Memory contamination and spurious transfer

**Risk:** a pattern learned under one scope is reused in an incompatible domain.  
**Countermeasure:** applicability contracts, provenance, confidence calibration, versioning, and negative-transfer tracking.

### 10.7 Post-hoc method narratives

**Risk:** a fluent explanation is logged as if it were the true causal path.  
**Countermeasure:** capture action-time events, tool results, and decisions; distinguish recorded behavior from retrospective interpretation.

### 10.8 Sensitive data and unsafe actions

**Risk:** shared method memory exposes confidential meeting content, proprietary strategies, or sensitive user information.  
**Countermeasure:** minimize retained data, apply access controls and redaction, obtain authorization for external calls, and keep deployment-specific privacy rules outside the LLM's unilateral control.

## 11. Minimal Experimental Program

The central empirical question is **incremental benefit over strong baselines**. The experiment must not compare an elaborate SI system to an artificially weak one-shot prompt alone.

### 11.1 Systems to compare

- **A — LLM-only, one-shot:** a well-specified direct response, matched for relevant instructions.
- **B — LLM-only, iterative:** structured questioning and revision without persistent cross-task method memory.
- **C — LLM + fixed RIFL workflow:** explicit residual/question/evidence loop but no learned policy changes.
- **D — LLM + RIFL + Episode Memory:** retrieval of prior validated episodes; fixed selection rule.
- **E — LLM + RIFL + adaptive Method Policy:** bounded policy updates based on verified outcomes.

This ladder separates the benefits of **iteration**, **structure**, **memory**, and **method learning**.

### 11.2 Evaluation tasks

**Experiment 1 — PRD/ERD reviews.** Use seeded requirement contradictions, ambiguous cardinalities, hidden constraints, and expert-scored decision outcomes. Primary measure: verified critical defects found per unit cost; secondary measure: time to correct decision and false-alarm rate.

**Experiment 2 — Method discovery by counterexample.** Give a baseline algorithm and controlled cases that reveal its limitations, as in the Card Counting → Patterns Counting discussion. Evaluate whether the system proposes testable representations and whether improvements survive independent simulation. Do not equate rediscovering a known concept with a novel algorithmic discovery.

**Experiment 3 — Cross-task transfer.** Train or collect episodes on one family of tasks; test on withheld, structurally related tasks. Primary measure: incremental held-out success and investigation efficiency versus B–D. Include unrelated tasks to detect negative transfer.

**Experiment 4 — Investment-model stress test (optional).** Use time-respecting splits, pre-registered metrics, transaction costs, and multiple-testing controls. Report net performance with uncertainty; do not claim alpha from in-sample explanatory fit.

### 11.3 Metrics and controls

Track:

1. **Verified defect / residual localization rate**, not merely the number of criticisms.
2. **Decision quality** under expert or executable adjudication.
3. **Question efficiency:** verified decision-changing findings per token, minute, or tool call.
4. **Evidence calibration:** correspondence between confidence and verification outcomes.
5. **Transfer gain** on held-out tasks and **negative transfer** rate.
6. **Human intervention** and review burden.
7. **Memory usefulness:** retrieved patterns actually used, validated, and rejected.
8. **Cost and latency** at matched task and tool budgets.

Use fixed model versions where possible, randomized task ordering, blinded scoring, confidence intervals, and multiple seeds or repeated runs. Avoid contamination between train, development, and test tasks. Pre-register the primary endpoint before evaluating adaptive policy changes.

### 11.4 Minimal falsifiable hypotheses

- **H-003-1:** B detects more decision-relevant defects per budget than A on scoped engineering tasks.
- **H-003-2:** C improves evidence quality or reduces false alarms relative to B.
- **H-003-3:** D improves efficiency on held-out related tasks relative to C.
- **H-003-4:** E improves held-out performance relative to D without unacceptable increases in cost or false alarms.
- **H-003-5:** Patterns with explicit applicability boundaries produce less negative transfer than patterns without such boundaries.

Each may fail. In particular, if E does not beat D, a fixed RIFL loop plus retrieval may be sufficient for the tested tasks; the research should report that outcome.

## 12. Engineering Blueprint: Smallest Useful Kernel

The first implementation can be deliberately modest:

```text
Input: Scope + Goal + Constraints + Current Evidence
Store: JSONL or SQLite for states, questions, evidence, episodes
LLM: Candidate hypothesis/question/test generator
Selector: Small scoring rule, bounded to one next action
Verifier: Human answer, deterministic test, or trusted evidence
Updater: Residual list + decision state + explicit leftovers
Logger: Append-only method episode
Output: Next best question OR decision-ready summary OR stop
```

Suggested first-release exclusions: unrestricted recursion, multi-agent debate swarms, automatic source-code self-modification, distributed relay, and automatic trading. The research value comes from **measuring the learning loop**, not from infrastructure scale.

A simple controller pseudocode:

```python
while budget.remaining() and not state.stop_condition_met():
    residual = localize_high_impact_residual(state)
    candidates = llm.propose_questions(residual, state.scope, state.evidence)
    action = selector.choose(candidates, budget, state.constraints)
    observation = verifier.run_or_request(action)
    state = update_with_evidence(state, action, observation)
    episode_log.append(record_step(state, action, observation))

pattern_candidates = extract_candidates(episode_log)
validated_patterns = evaluate_on_held_out_tasks(pattern_candidates)
method_memory.promote_only(validated_patterns)
```

The pseudocode expresses **required behavior**, not an existing codebase. In particular, `verifier.run_or_request` must return an unresolved status when verification is unavailable; it must not fabricate a result.

## 13. Relation to the Wider SI Research Program

DGML-IFL is a **Relay Piece**, not a replacement for the existing research streams. Its relationship to them is conceptual and subject to future interface validation:

- **MTE / Method Learning:** broader motivation and method-learning research direction.
- **SIF:** candidate organization of localization, scoring, control, and other SI capabilities.
- **CDE:** state-and-constraint evolution, branching, reversible deltas, and search-space change.
- **UCPSF:** explicit control-plane and scoring governance ideas.
- **AQSI:** autonomous question generation and prioritization.
- **OCSRE / WE-SIO:** possible object-centric state and evidence representations.
- **UIERU / ISGFTR:** future capability transfer, relay, and cross-system reuse.

These links should be described as **candidate interoperability paths**, not as experimentally established integrations. A future RISL (**Residual Intelligence Service Layer**) could expose the RIFL loop as a reusable service, but service-layer economics and cross-domain reliability remain open questions.

## 14. Research Claims and Evidence Boundaries

| Claim | Status | Needed evidence |
|---|---|---|
| LLMs can generate useful local method proposals | Plausible behavioral observation; task-dependent | Task-level accuracy and reproducibility |
| LLM-generated rationales expose actual internal algorithms | **Not established** | Independent mechanistic evidence |
| RIFL improves scoped meeting decisions | Hypothesis | Controlled PRD/ERD trials |
| Explicit episode memory improves method selection | Hypothesis | Held-out transfer and ablations |
| Adaptive method policy outperforms fixed workflow | Hypothesis | E vs D controlled comparisons |
| Verified counterexamples can narrow universal claims | Logical principle under stated assumptions | Valid contradiction and correct scope |
| Repeated local corrections yield profitable investment models | **Not established** | Forward, cost-adjusted, risk-aware evaluation |
| RIFL can become a general reusable service | Architectural possibility | Multi-domain reliability, cost, and governance tests |

A good research record should preserve **negative results, unresolved challenges, and failed transfer attempts** as first-class assets. These often reveal the boundaries of a method more clearly than a polished success narrative.

## 15. Open Questions

1. What minimum structured state is necessary to outperform a carefully prompted LLM-only iterative baseline?
2. Which question-priority heuristic best predicts *verified* decision impact rather than rhetorical persuasiveness?
3. How can one distinguish a genuinely reusable method pattern from a task-specific prompt artifact?
4. How many independent tasks and what degree of distribution shift should be required before pattern promotion?
5. Can method memory be compressed without losing failure context and applicability boundaries?
6. When should a controller ask another question, run a test, generate a new method, or stop?
7. Can a system detect when the problem representation itself—not just its proposed answer—must change?
8. What evidence is sufficient to authorize changes to a Control Plane or Scoring Tree?
9. How should the system attribute improvement among the LLM, explicit control, retrieved memory, and added compute?
10. Can a shared residual-localization service remain useful across domains with radically different evidence standards?

## 16. Relay Instructions and Next Documents

For researchers or agents continuing this work:

1. **Start with one narrow domain**, preferably seeded PRD/ERD reviews with verifiable outcomes.
2. **Keep all four layers separate:** proposal, selection, evidence, and promotion.
3. **Preserve actual calling paths** and failed branches; never replace them with post-hoc narratives.
4. **Compare against strong iterative baselines** before claiming explicit method learning.
5. **Promote patterns only after independent validation** and document applicability boundaries.
6. **Report costs, uncertainty, negative transfer, and explicit leftovers.**

The immediate next document, `DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md`, should define the RIFL operator and question-selection process in greater detail. `DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md` should specify how actual trajectories become auditable, candidate transferable assets. `DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md` should turn the claims above into an incremental implementation and validation plan.

## 17. Conclusion

LLMs may already exhibit extensive **implicit method competence**, but that observation should not be confused with evidence of a directly inspectable internal method library or persistent autonomous method learning. SI-style structures offer a plausible way to externalize *observable method operations*: choose a consequential residual, propose a discriminating question, obtain evidence, revise the problem and method state, preserve the calling path, and validate transferable patterns.

The proposed bridge is deliberately modest. Its first success criterion is not a grand claim about general intelligence. It is whether a **small, evidence-governed, memory-aware LLM–SI loop** reliably improves the next question, the next decision, and eventually the next task—under fair comparison with simpler alternatives.

---

**Citation guidance:** Cite this document as a conceptual research proposal by Sizhe Tan & GPT-Obot (2026), version v0.1.0. Claims of performance require separate experimental results.  
**License:** Apache License 2.0.
