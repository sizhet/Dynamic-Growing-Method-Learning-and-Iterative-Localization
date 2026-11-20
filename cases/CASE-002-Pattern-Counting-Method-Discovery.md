# CASE-002 — From Card Counting to Pattern Counting: A RIFL Method-Discovery Playground

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (research case and experimental protocol; not empirically validated)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `cases/CASE-002-Pattern-Counting-Method-Discovery.md`  
**Dependencies:** `DGML-IFL-001`–`006`; `SPEC-001-Minimal-Method-Learning-Kernel.md`; `SPEC-002-RIFL-Loop-and-Question-Protocol.md`; `SPEC-003-Method-Episode-and-Validation-Contract.md`  
**Related case:** `CASE-001-PRD-ERD-Engineering-Meeting.md`

---

## Abstract

This research case studies **method discovery through representational falsification**. Starting with a familiar count-based summary of a finite card sequence, a human–LLM–SI research loop asks whether the summary is sufficient for a specified prediction or decision. The loop searches for states that share the same baseline count but differ in relevant conditional outcomes; proposes richer **pattern-sensitive representations**; tests whether those representations add measurable information or decision utility; and preserves the actual question-and-test **Calling Path** as a **Method Episode**. The resulting method candidate is not merely “use more features.” It is a reusable policy: **challenge representational sufficiency → construct discriminating states → identify missing information → propose the smallest relevant extension → verify incremental value → consolidate or reject**.

The motivating Card Counting → Patterns Counting discussion is treated as an illustrative **candidate discovery episode**, not a reconstruction of hidden model reasoning and not proof that a particular pattern-counting system improves real-world play. In fact, the case contains an essential falsification target: for some precisely specified games, histories with identical *complete remaining-card composition* must yield identical optimal continuation values. No pattern of prior order can improve prediction if the relevant environment is exchangeable and that complete composition is already known. Conversely, a coarse count may lose useful composition information, and sequential patterns may matter when the rules, observation process, dependence structure, or prediction target makes order relevant. The experiment is designed to tell these possibilities apart.

This is a methodological research protocol, not betting advice, a claim of gambling profitability, or evidence of autonomous method learning. Its primary contribution is a small, falsifiable laboratory for studying **how a system learns to ask better questions about the adequacy of its own representation**.

---

![Fig-002: Dynamic Growth, Composition and Iteration](../figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

*Conceptual cycle for residual-guided method growth, composition, challenge, branching, pruning, and consolidation.*

---

![Fig-005: Method Graph and Calling Path](../figures/Fig-005-Method-Graph-and-Calling-Path.png)

*Distinction between a growing method graph, a traversed Calling Path, a recorded Method Episode, and a candidate reusable Method Pattern.*

---

## 1. Research Position and Central Questions

DGML-IFL asks whether LLM-generated method candidates can be made explicit, testable, and cumulatively useful through SI-style localization, evidence governance, and episode memory. CASE-002 targets a specific kind of method change: **the representation used by a method evolves because a counterexample reveals information discarded by the current representation**.

**Primary question:** Can a residual-driven falsification loop discover and validate a representation that improves a specified downstream task over a fixed baseline, under equal information, computation, and evaluation budgets?

**Method-learning question:** Does preserving the *path of representational challenges and tests* improve the system's ability to find useful representations in independent future tasks?

**Boundary question:** Under which conditions do candidate patterns provide no information beyond a count or complete state, and can the system correctly stop rather than invent an apparent advantage?

**Transfer question:** Does the same challenge-and-test method generalize to other lossy summaries (inventory aggregates, event sequences, risk scores, logs, sensor streams) without carrying over card-specific assumptions?

### 1.1 Why this case is valuable

- A finite, synthetic environment can provide exact or high-precision ground truth.
- Baseline and alternative representations can be formally defined and audited.
- Counterexamples can be generated deliberately, rather than judged by rhetoric.
- It is possible to distinguish *finding a missing variable* from *finding an attractive but redundant pattern*.
- The Calling Path can be logged as a sequence of hypotheses, tests, evidence updates, and revisions.
- Both positive and negative findings have research value: discovering that a proposed pattern cannot help under specified assumptions is itself a successful localization outcome.

### 1.2 Non-goals

This version does not attempt to optimize casino play, establish a profitable gambling strategy, reverse-engineer the hidden computation of an LLM, claim that a discovered representation is globally optimal, or demonstrate continual learning from a single conversation. It also does not require live gambling data, betting interfaces, self-modifying code, distributed agents, or a large method-graph platform.

## 2. Terminology and Representation Layers

| Term | Meaning in CASE-002 |
|---|---|
| **Environment state** | Variables that actually determine the next transition and/or reward under the declared simulator. |
| **Observation history** | Sequence of observations available to the learner up to time `t`. |
| **Baseline count** | A deliberately compressed summary, such as a weighted aggregate of observed card categories. |
| **Composition state** | Counts of remaining card categories, potentially sufficient for some finite-deck tasks. |
| **Pattern feature** | A function of the observed sequence, local co-occurrences, runs, transitions, or richer composition structure. |
| **Representation** | The information supplied to a downstream predictor or policy. |
| **Residual** | Evidence that a representation fails to distinguish cases with materially different targets, or that its cost exceeds its benefit. |
| **Discriminating pair** | Two admissible states/histories with the same baseline representation but differing target distributions or optimal decisions. |
| **Falsification candidate** | A proposed pair or test that would challenge a specified sufficiency claim. |
| **Verified counterexample** | A candidate whose admissibility and outcome difference have been independently checked under the declared model. |
| **Localization** | A justified change to the active hypothesis, feature family, experiment, or scope. |
| **Calling Path** | Ordered decisions and tests actually made during discovery. |
| **Method Episode** | Calling Path plus initial scope, state versions, evidence, costs, results, and limitations. |
| **Method Pattern** | A reusable, conditional strategy for selecting and validating representation changes. |

**Critical distinction:** “Pattern Counting” is a working label for a *family of representation hypotheses*, not a single established algorithm. A feature that uses only the remaining composition is different from a feature that uses temporal order. These must be evaluated separately.

## 3. The Starting Representation and Its Sufficiency Claim

Let the observable history at time `t` be `h_t = (o_1, ..., o_t)`. A count-based baseline may be written:

$$
C_t = \sum_{i=1}^{t} w(o_i),
$$

where `w` maps an observed card category to a scalar weight. A richer candidate is `R_t = (C_t, P_1(h_t), ..., P_k(h_t))`, where each `P_j` is a preregistered pattern feature.

The relevant question is **not** whether `R_t` contains more bits. It is whether those bits improve the selected prediction or decision *relative to the information already available to the baseline*.

For a target `Y` and a specified environment distribution, a representation `R` is predictively sufficient relative to the full admissible observation `H` if:

$$
P(Y\mid H)=P(Y\mid R(H))
$$

for the states under consideration. A decision-sufficiency claim is weaker: even if probabilities differ, the optimal action may be unchanged. Therefore the test must name its target: **prediction accuracy, log loss, calibration, action choice, or expected decision utility**. A successful discrimination on one target does not automatically imply an advantage on another.

### 3.1 Why a coarse count can lose information

A scalar count maps many distinct observed histories or remaining-deck compositions to the same number. Some such states may imply different conditional distributions of future outcomes. A weighted count can therefore be insufficient even when a full composition vector would be sufficient. This is a property to test under the chosen rules, not a claim that every extra feature is useful.

### 3.2 Why an apparent sequence pattern can be redundant

In a uniformly shuffled finite deck sampled without replacement, conditioned on the exact remaining multiset, the *order of already observed cards* does not affect the distribution of the next card. If the environment's future dynamics and reward depend only on the current sufficient state, adding an observed-order pattern cannot create new conditional information beyond that state. A valid experiment must be able to recover this null result.

A different conclusion may hold in a deliberately non-exchangeable simulator (e.g., a Markovian source with persistent transitions, a nonuniform dealing mechanism, or partial observations whose order carries information about latent state). Those are **separate environments** and must not be silently mixed with the exchangeable-deck case.

### 3.3 Three claims to separate

- **Claim A — count insufficiency:** some admissible states share a coarse count but differ in target distribution or optimal action.
- **Claim B — composition value:** a richer composition-sensitive representation yields out-of-sample improvement over the coarse count, after complexity costs.
- **Claim C — order-pattern value:** sequence-sensitive features improve over an appropriate composition baseline under declared order-dependent or partially observed dynamics.

A result supporting A does not prove B; a result supporting B does not prove C; none alone demonstrates transferable method learning.

## 4. Discovery Narrative: A Candidate Calling Path

The following is a **synthetic reconstruction of a plausible research dialogue**, not an assertion about the exact private reasoning process in any prior conversation.

| Step | Current hypothesis | Residual / critical question | Test or evidence request | Possible localization |
|---|---|---|---|---|
| 0 | A scalar count is enough. | What does the count collapse? | Enumerate distinct compositions with identical counts. | Focus on representational collisions. |
| 1 | Collisions do not matter. | Can equal counts yield different target probabilities? | Exact enumeration or Monte Carlo with confidence intervals. | Challenge predictive sufficiency. |
| 2 | Any pattern should help. | Does the pattern add information beyond composition? | Conditional ablation against full composition. | Separate composition from temporal pattern. |
| 3 | More detail always improves decisions. | Does better prediction change actions or utility? | Decision-value experiment with fixed costs. | Shift from prediction to decision sufficiency. |
| 4 | A historical improvement is enough. | Does it survive unseen seeds, states, and regimes? | Locked holdout evaluation. | Reject unstable or overfit features. |
| 5 | The discovered feature is the method. | Can the discovery procedure itself transfer? | Repeat on an unrelated compressed-state task. | Extract a conditional Method Pattern. |

The central learning opportunity is the **sequence of questions and discriminating tests**, not the label “Pattern Counting.” A negative result at step 2 may lead to a better method insight than an attractive but spurious feature.

## 5. RIFL as a Representation-Discovery Operator

A minimal iteration has the form:

$$
(P_t,S_t,M_t,E_t,H_t) \xrightarrow{\text{question + test}}
(P_{t+1},S_{t+1},M_{t+1},E_{t+1},H_{t+1}).
$$

Here `P` is the current research question/scope; `S` is the active environment and representation state; `M` is the selected method or feature-search policy; `E` is verified evidence; `H` is the immutable episode history.

### 5.1 One iteration, one consequential question

1. **Observe:** identify a measurable residual (e.g., count collisions or calibration error).
2. **Hypothesize:** state a falsifiable sufficiency or incremental-value claim.
3. **Challenge:** generate one high-priority counterexample candidate or discriminating experiment.
4. **Verify:** run exact calculations, a deterministic simulator, or an independent evaluator.
5. **Update:** retain, reject, narrow, broaden, or reframe the representation hypothesis.
6. **Record:** append question, evidence, action, result, cost, and state transition to the episode.
7. **Stop or continue:** stop if the remaining expected value of testing is too low or the budget is exhausted.

The “one question” rule is a **presentation and decision policy**, not a prohibition on generating multiple candidate tests internally. Internal candidates should be scored and logged where needed to audit selection bias.

### 5.2 Question selection

A practical priority heuristic can rank candidates by expected decision impact, uncertainty, discriminating power, testability, and cost. For example:

$$
\mathrm{Priority}(q) \propto
\frac{\widehat{\mathrm{Impact}}(q)\,\widehat{\mathrm{Discrimination}}(q)\,\widehat{\mathrm{Feasibility}}(q)}{\widehat{\mathrm{Cost}}(q)+\epsilon}.
$$

The estimates are **heuristics**, not calibrated probabilities. They should be evaluated against realized information gain, decision change, and total investigation cost. Questions that only repeat resolved objections should receive low priority.

### 5.3 Explicit evidence gate

An LLM can propose a pair of states as a counterexample; that proposal is not yet evidence. The simulator or formal calculation must verify: (i) both states are admissible; (ii) the baseline representations are identical; (iii) the target distributions or optimal decisions differ beyond the stated tolerance; and (iv) the comparison uses the same information and evaluation rules.

## 6. Controlled Experimental Environments

Use at least two environments with deliberately different information structures. Do not interpret performance in one as evidence for another.

### 6.1 Environment E0 — Exchangeable finite-deck null control

- Finite multiset of discrete categories, uniformly randomized before observation.
- Observations sampled without replacement; no hidden order-dependent process.
- Known transition and observation rules; fixed prediction horizon.
- **Full remaining composition** supplied to the composition baseline.
- Order-sensitive features tested for *incremental* value beyond full composition.

**Expected theoretical control:** for predicting the next category, the exact remaining composition determines the conditional distribution. Under this setup, order patterns cannot improve the Bayes-optimal prediction beyond that composition. Finite-sample empirical fluctuations are not evidence of genuine incremental information.

E0 tests whether the discovery system can recognize **when not to grow**.

### 6.2 Environment E1 — Coarse-count collision benchmark

- Same exchangeable finite-deck family as E0.
- Baseline receives a deliberately lossy weighted scalar count and any fixed public context (e.g., number of draws), but not the complete composition.
- Richer candidate receives composition-derived features computable from the same observation history.
- Predefine target probabilities or decisions that may differ across equal-count states.

**Primary test:** Can RIFL find and verify discriminating pairs and propose a *minimal* additional statistic that improves held-out prediction or decisions relative to the coarse baseline?

**Important fairness rule:** both methods must have access to the same raw observations; the difference is the allowed representation and its complexity/cost, not privileged future information.

### 6.3 Environment E2 — Non-exchangeable sequence benchmark

- Generate observations from a declared finite-state Markov or hidden-state process with specified transition parameters.
- Include a variant where a recent transition or run-length feature carries conditional information not captured by a simple aggregate.
- Compare against a baseline that is *appropriate to the task*: coarse counts, full observable state, and (where feasible) an oracle sufficient statistic.
- Predeclare train/test regimes and change points.

**Primary test:** Can RIFL identify that order matters *in this environment*, propose a small sequence feature, and verify it out of sample without confusing it with the exchangeable-deck case?

### 6.4 Environment E3 — Transfer benchmark (optional)

Repeat the same method-discovery protocol on inventory depletion, event-sequence anomaly detection, or a synthetic sensor stream. Preserve the learning policy but not the card-specific feature templates. This isolates **method transfer** from task memorization.

## 7. A Minimal Discriminating-Pair Example

Consider a toy deck with categories `A`, `B`, and `C`, and a baseline weight function `w(A)=+1`, `w(B)=0`, `w(C)=-1`. Suppose the public context includes the number of observed items. Two observation histories of equal length can have the same scalar count but different category compositions. For example:

- History `h1 = (A, C)` yields count `0` and leaves a different multiset than
- History `h2 = (B, B)` yields count `0`,

provided the initial toy deck contains enough items of each category.

Under uniform sampling without replacement, the probability of drawing `A` next is `remaining_A / remaining_total`. These two histories can therefore produce different next-`A` probabilities despite sharing the same count and number of observations.

**What this establishes:** a coarse scalar can be insufficient for a specified next-category prediction. **What it does not establish:** that the temporal order of `(A,C)` versus `(C,A)` matters when the remaining composition is the same; that a richer representation improves a real decision; or that any real card strategy is profitable.

A conforming implementation must verify the initial deck, admissibility, equal-count condition, and target probability difference exactly. This example is illustrative rather than a reported experiment.

## 8. Candidate Representation Families

Start with small, interpretable families and only expand when a residual warrants it.

| Family | Example | Intended question | Primary risk |
|---|---|---|---|
| `R0` coarse count | Weighted scalar sum | Is a conventional compression sufficient? | Information loss |
| `R1` count + public context | Scalar plus draws remaining | Is the omission contextual rather than structural? | Confounded comparisons |
| `R2` composition vector | Remaining category counts | Does category-level state resolve collisions? | Larger feature space |
| `R3` low-order composition patterns | Selected category pairs / ratios | Can a compact feature approximate composition value? | Redundancy and overfitting |
| `R4` temporal patterns | Runs, transitions, recency | Is order predictive under E2? | Spurious sequential correlations |
| `R5` adaptive representation | Residual-selected feature subset | Can the method select just enough detail? | Search and validation cost |

Do not treat the representation hierarchy as an assumption that each later row is better. In E0, full composition should dominate order-only additions for next-card prediction under the stated assumptions. In E1, an intelligently selected compact feature may trade some predictive power for lower complexity. In E2, temporal features may help, but only if the environment actually contains relevant dependence.

### 8.1 Minimality and complexity

Measure feature count, storage, inference cost, number of tested candidates, sample complexity, and robustness. Prefer a smaller representation if its held-out decision performance is statistically indistinguishable from a larger one at the predefined practical tolerance.

### 8.2 A pattern is not a causal explanation

Even a verified predictive association need not identify a causal mechanism. The method must record whether a pattern is an exact state statistic, an empirical predictor, a proxy for latent state, or a speculative explanation. Avoid promoting one category to another without new evidence.

## 9. Experimental Arms and Baselines

At minimum, compare the following under matched task information and time/token/compute budgets:

| Arm | Representation-discovery process | Memory | Purpose |
|---|---|---|---|
| `B0` | Fixed coarse count, no feature search | None | Baseline information loss |
| `B1` | Predefined feature library + conventional selection | None | Standard feature-engineering control |
| `B2` | One-shot LLM proposal of features | None | Candidate generation without iteration |
| `B3` | LLM iterative critique and revision | Transcript only | Iteration effect |
| `B4` | RIFL with evidence gate and localization state | Episode log, no reuse | Structural control effect |
| `B5` | RIFL + retrieval of prior validated Method Episodes | Episodic | Memory effect |
| `B6` | RIFL + extracted, independently validated Method Patterns | Pattern library | Transferable method-learning hypothesis |
| `O` | Exact/strong task-specific oracle where feasible | N/A | Upper-bound/reference check |

The oracle is not an equal-budget competitor; it is a diagnostic reference. For fair comparisons, hold constant raw observations, model family where possible, simulator calls, candidate budget, and access to training data. Report performance versus *total cost*, not just best score.

### 9.1 Ablations

Run separate ablations removing: evidence verification; question ranking; explicit localization; failed-path memory; successful-path memory; transfer retrieval; complexity penalty. These help distinguish which mechanism is actually responsible for any gain.

### 9.2 Negative controls

- In E0, order patterns should not add genuine next-category predictive information beyond exact remaining composition.
- Add randomized, irrelevant features and test whether RIFL rejects them.
- Shuffle episode labels or supply unrelated memories; retrieval should not reliably improve performance.
- Test whether the system abstains when it cannot verify a proposed counterexample.

If the system reports strong, repeatable improvements on an impossible null control, investigate leakage, evaluation errors, and multiple testing before interpreting the result.

## 10. Evaluation Metrics and Decision Rules

### 10.1 Representation quality

- **Predictive:** held-out log loss, Brier score, calibration, or accuracy, selected before running the experiment.
- **Decision:** regret or expected utility relative to an oracle policy under a specified synthetic reward function.
- **Compression:** predictive/decision improvement per additional feature, memory byte, or inference operation.
- **Stability:** variability across random seeds, initial states, sample sizes, and environment parameters.

A prediction gain does not imply a decision gain; a decision gain in a toy simulator does not imply real-world profit.

### 10.2 Falsification and localization quality

- Verified discriminating pairs found per investigation budget.
- Precision of proposed counterexamples: verified / proposed.
- Time or number of questions to first consequential evidence update.
- Proportion of localization changes supported by evidence.
- Rate of unnecessary feature growth and invalid branch elimination.
- Correct rejection of redundant patterns in null controls.

### 10.3 Method-learning quality

- Improvement on **new, independently generated tasks** with the same budget.
- Reduced number of tests to find a valid representation on future tasks.
- Transfer gains on E3 without copying card-specific answers.
- Negative transfer rate and the ability to recognize inapplicable patterns.
- Quality of the retained *applicability boundary* and failure conditions.

### 10.4 Statistical discipline

Preregister primary endpoints, effect-size thresholds, sample size/seed plans, and the exact holdout policy. Report confidence intervals or uncertainty estimates. Correct or explicitly account for multiple candidate features and repeated tests. Do not tune on the final holdout and then report that same holdout as independent evidence.

## 11. Minimal Kernel and Method Units

The first implementation can be a single process with a simulator, LLM interface, small feature registry, evidence validator, and JSONL/SQLite log. Suggested Method Units:

1. `localize_collision`: identify pairs mapped to the same baseline statistic.
2. `propose_discriminator`: formulate a hypothesis and candidate counterexample.
3. `verify_counterexample`: check admissibility and exact or estimated target difference.
4. `generate_minimal_feature`: propose a low-complexity feature addressing the verified residual.
5. `evaluate_incremental_value`: run matched held-out comparisons and complexity penalties.
6. `relocalize_or_stop`: reject, narrow, broaden, branch, revert, or consolidate.
7. `record_episode`: append auditable state and evidence transitions.

Only a subset needs to be implemented initially; an explicit state machine is preferable to unrestricted agent autonomy.

### 11.1 Reference pseudocode

```python
state = initialize_scope_and_baselines(config)
for iteration in range(config.max_iterations):
    residual = select_current_residual(state)
    candidates = propose_questions(residual, state)  # LLM may help
    question = rank_and_select(candidates, state.budget)
    proposed_test = formulate_discriminating_test(question, state)
    result = independent_validator(proposed_test, state.simulator)
    append_immutable_episode_event(state, question, proposed_test, result)

    if result.verified:
        state = update_hypotheses_and_localization(state, result)
        if result.justifies_feature_test:
            candidate = propose_minimal_representation(state)
            state = evaluate_with_locked_protocol(state, candidate)
    else:
        state = mark_unresolved_or_rejected(state, result)

    if stop_condition(state):
        break

freeze_episode(state)
# Pattern extraction is a candidate; promotion requires future-task tests.
```

The validator must be independent of the LLM's prose judgment. An LLM can help write a test, but the executed test and its inputs/outputs must be retained.

## 12. Method Graph, Calling Path, Episode, Pattern

**Method Graph:** the available operations and allowed transitions (challenge, enumerate, verify, feature-generate, evaluate, branch, rollback, stop).

**Calling Path:** the realized sequence selected for a specific experiment, including abandoned branches.

**Method Episode:** the path packaged with task scope, simulator version, observation policy, random seeds, hypothesis revisions, evidence references, costs, outcomes, and explicit leftovers.

**Method Pattern:** a conditional rule distilled from multiple episodes, for example:

> When a low-dimensional summary maps distinct admissible states to the same representation, first search for a target-relevant discriminating pair; if verified, test the smallest additional statistic that separates the pair; retain it only if it improves independent evaluation under the complexity budget; otherwise reject or reframe.

This rule is **a candidate method pattern**. It becomes a validated transferable pattern only after future-task comparisons show benefits under a predeclared protocol.

### 12.1 What not to infer

A human–LLM discussion that *looks like* the above path does not prove that the LLM internally executed that same algorithm. The case studies **observable, externally recorded operations**. Do not use retrospective verbal explanations as evidence of access to hidden model computation.

## 13. Machine-Readable Episode Example

The following JSON is a **schema illustration with synthetic identifiers**, not an observed run:

```json
{
  "schema_version": "0.1.0",
  "episode_id": "case002-synthetic-001",
  "task_id": "E1-count-collision",
  "environment": {
    "name": "exchangeable-toy-deck",
    "version": "0.1.0",
    "seed": 101,
    "observation_policy": "observed-history-only",
    "target": "next-category-probability"
  },
  "initial_hypothesis": {
    "id": "H0",
    "claim": "weighted-count-is-predictively-sufficient",
    "status": "candidate"
  },
  "events": [
    {
      "step": 1,
      "method_unit": "propose_discriminator",
      "question": "Can equal counts hide different remaining compositions?",
      "candidate": "Compare histories (A,C) and (B,B)",
      "evidence_status": "proposed"
    },
    {
      "step": 2,
      "method_unit": "verify_counterexample",
      "validator": "exact-combinatorial-check",
      "result": "pending_execution",
      "evidence_status": "unverified"
    }
  ],
  "localization": "await-exact-validation",
  "method_pattern_status": "not_promoted",
  "limitations": ["synthetic example", "no experiment executed"]
}
```

A conforming system must not change `unverified` to `verified` without a corresponding reproducible validation artifact.

## 14. A Second Episode: Learning from a Failed Pattern

A valuable negative episode might proceed as follows:

1. The LLM proposes “recent A–C alternation” as a predictor of the next category.
2. The active environment is E0 and the full remaining composition is already known.
3. The validator checks whether alternation changes the conditional next-category distribution given composition.
4. The conditional effect is absent under the declared exchangeable model.
5. The system rejects the extra feature, records the reason, and updates the method policy: *check sufficient-state assumptions before expanding sequence features*.

This is not an embarrassing failure to conceal. It is a potentially **high-value Method Episode** because it teaches a boundary and may reduce future wasted searches.

## 15. Experiment Execution Protocol

### Stage 0 — Freeze the task specification

Publish simulator rules, initial-state generator, observation access, target definition, evaluation metric, candidate budget, and stopping rule. Distinguish publicly accessible development seeds from hidden evaluation seeds.

### Stage 1 — Validate the simulator and null controls

Check exact card conservation, reproducibility, distribution normalization, legal observations, and agreement between Monte Carlo estimates and exact probabilities on small cases. Verify the E0 no-extra-order-information result analytically and with tests.

### Stage 2 — Run representation baselines

Evaluate B0, B1, and B2 before iterative systems. Record all tried features and tuning decisions, not only winners.

### Stage 3 — Run iterative and evidence-gated systems

Compare B3 and B4 with matched budgets. Log every proposed counterexample, validation outcome, localization change, and feature decision.

### Stage 4 — Evaluate memory and pattern transfer

Use disjoint future tasks to compare B4, B5, and B6. Freeze the pattern library before final evaluation. Include unrelated-memory and boundary-mismatch controls.

### Stage 5 — Independent review and relay

Provide an external reviewer with specifications, executable scripts, raw traces, metrics, rejected branches, and a summary of unsupported claims. Separate reproducible results from narrative interpretations.

## 16. Conformance Before Runtime

The following tests are proposed; **none is claimed as executed in this document**.

| ID | Required check | Failure condition |
|---|---|---|
| C002-01 | Simulator conservation | Category counts become negative or nonconserved. |
| C002-02 | Seed reproducibility | Identical configuration yields inconsistent traces. |
| C002-03 | Observation isolation | Future or hidden state enters baseline inputs. |
| C002-04 | Equal-count verifier | Candidate pair does not actually share the baseline representation. |
| C002-05 | Admissibility verifier | Candidate history cannot arise from declared initial state. |
| C002-06 | Target differentiation | Claimed counterexample has no verified target difference. |
| C002-07 | Evidence provenance | “Verified” result lacks executable or exact support. |
| C002-08 | Null composition control | Order pattern claims robust incremental E0 value beyond exact composition. |
| C002-09 | Information parity | One arm receives privileged raw observations. |
| C002-10 | Budget parity | Comparative arms use unreported unequal budgets. |
| C002-11 | Holdout integrity | Final holdout reused for candidate selection. |
| C002-12 | Multiple-test log | Tried hypotheses/features are omitted from audit log. |
| C002-13 | Question-path integrity | Branches or failures disappear from episode history. |
| C002-14 | State-transition integrity | Localization changes without recorded evidence or rationale. |
| C002-15 | Complexity accounting | Feature growth reported without added cost. |
| C002-16 | Pattern promotion gate | Pattern marked validated before independent transfer tests. |
| C002-17 | Negative transfer | Inapplicable pattern reused without boundary check. |
| C002-18 | Stop condition | Iteration continues past fixed safety or resource limit. |
| C002-19 | Result labeling | Synthetic or planned results represented as observed evidence. |
| C002-20 | Reproduction package | Essential simulator versions, seeds, or evaluation rules missing. |

**Gate rule:** a run failing a critical evidence, leakage, or holdout test cannot support a method-learning claim, even if its headline score is attractive.

## 17. Threats to Validity

### 17.1 Representation leakage and privileged information

An apparent pattern advantage may simply reflect access to the full composition, latent state, or future observations that the baseline lacked. Equalize raw information and document the representation constraint explicitly.

### 17.2 Multiple comparisons and winner's curse

A sufficiently large feature search will find apparent winners by chance. Log all attempts, limit the search budget, use appropriate uncertainty procedures, and protect a final holdout.

### 17.3 Environment mismatch

Order-pattern usefulness in E2 does not establish usefulness in E0. A discovered feature must carry its environmental assumptions and validity boundary.

### 17.4 LLM fluency and post-hoc explanation

Persuasive narratives about a pattern are not evidence. Require executable tests and observable method traces. Multiple LLMs may share correlated errors and are not automatically independent validators.

### 17.5 Simulator-to-world transfer

A synthetic finite-card benchmark can validate the *research method* in a controlled setting. It cannot by itself justify claims about real gaming systems, human behavior, or commercial applications.

### 17.6 Memory contamination

If future tasks repeat the same hidden answer keys, episode retrieval may amount to memorization. Use fresh seeds, altered environment parameters, disjoint target definitions, and non-card transfer tasks.

## 18. Hypotheses and Falsification Criteria

| ID | Testable hypothesis | Supporting observation | Disconfirming / limiting result |
|---|---|---|---|
| H-C002-1 | RIFL discovers valid count collisions more efficiently than open-ended iteration. | Higher verified-pair yield at equal budget. | No gain or higher false-positive cost. |
| H-C002-2 | Evidence gating improves representation selection. | Fewer false feature promotions, equal or better holdout performance. | Same or worse outcomes after validation overhead. |
| H-C002-3 | RIFL can identify when temporal patterns are redundant. | Correct E0 rejection of unnecessary order features. | Repeated false claims of conditional predictive gain. |
| H-C002-4 | Residual-driven feature growth improves E1 outcomes under cost constraints. | Stable held-out incremental utility. | Gains vanish on holdout or after cost penalty. |
| H-C002-5 | Episode memory improves future method selection. | B5 beats B4 on disjoint tasks at equal budget. | No benefit or negative transfer. |
| H-C002-6 | Extracted Method Patterns transfer beyond cards. | B6 improves E3 performance without task-specific leakage. | No cross-domain gain or frequent boundary violations. |

These are preregistration *candidates*. Specific effect-size thresholds and statistical procedures must be fixed before empirical runs.

## 19. Connection to the DGML-IFL Research Program

**DGML-IFL-001 (Vision):** turns a broad claim about dynamic method learning into a finite, testable task.

**DGML-IFL-002 (Dynamic/Growing/Compositional):** represents feature addition, branch generation, pruning, and consolidation as controlled method evolution, not uncontrolled complexity growth.

**DGML-IFL-003 (LLM–SI Bridge):** LLM supplies candidate representations and challenges; SI-style components govern state, localization, evidence, and memory. No hidden-weight introspection is assumed.

**DGML-IFL-004 (RIFL):** supplies the residual → hypothesis → question → evidence → re-localization loop.

**DGML-IFL-005 (Episodes):** makes the path of discovery, including failed patterns, a durable object of study.

**DGML-IFL-006 (Roadmap):** positions this case after or alongside the lower-cost PRD/ERD meeting case and before stronger cross-domain transfer claims.

**SPEC-001/002/003:** define the kernel, question/evidence protocol, and episode/pattern validation contract. This case is intended to conform to them; any incompatibilities found during implementation must be reported as explicit leftovers rather than silently patched.

### 19.1 Relation to existing SI components

- **SIF / Localization:** focus the next test on the information actually lost by the current representation.
- **CDE:** permit constrained changes to the problem representation and method state, with rollback.
- **UCPSF / Scoring Trees:** rank candidate tests and methods under explicit costs and validity conditions.
- **AQSI:** generate discriminating questions rather than generic lists of possibilities.
- **WE-SIO / OCSRE:** provide candidate object-centric and variable-granularity representations for later extensions.
- **UIERU / ISGFTR:** provide future vocabulary for method relay and spillover; not prerequisites for the minimal experiment.

These are conceptual connections and candidate integration points, not claims of completed interoperability.

## 20. Extension Paths

### 20.1 Adaptive question policy

Learn which discriminating tests tend to yield useful evidence in which representation contexts. Evaluate learned policy versus a fixed question checklist, holding total simulator calls constant.

### 20.2 Variable-size blocks and multi-granularity features

Allow the representation to move between coarse counts, category blocks, and detailed composition features. Test whether adaptive granularity improves utility per unit cost.

### 20.3 Growing Method Graph

Introduce explicit method branches: collision search, state-sufficiency check, causal/dependence check, complexity assessment, and transfer test. Add rollback and branch-pruning rules only when simpler loops are insufficient.

### 20.4 Collective relay and RISL

Package validated representational challenges as reusable service calls: `find_collision`, `propose_discriminator`, `verify_counterexample`, `test_incremental_value`, `explain_boundary`. A future Residual Intelligence Service Layer should return provenance and applicability constraints, not only fluent objections.

## 21. Relay Package and Reproduction Checklist

A minimal independent handoff should contain:

```text
case002-relay/
├── README.md
├── task-spec.yaml
├── simulator-spec.md
├── representation-registry.json
├── question-protocol.md
├── preregistration.md
├── baselines/
├── tests/
│   ├── conformance/
│   └── null-controls/
├── episodes/
│   ├── events.jsonl
│   └── evidence-index.json
├── results/
│   ├── metrics.csv
│   └── uncertainty-report.md
├── failures/
│   └── negative-transfer.md
└── explicit-leftovers.md
```

**Relay acceptance questions:** Can an independent reader reproduce the state collisions? Can they distinguish composition features from order features? Are all tested candidates and failed branches visible? Is the final holdout genuinely independent? Are claimed method-learning gains measured on future tasks? Are environment-specific assumptions carried with the promoted pattern?

The research text itself is the current deliverable. The above package is a **future experimental artifact specification**, not a claim that these files or results already exist.

## 22. Explicit Leftovers and Open Questions

1. Which minimal toy deck and target yield the clearest exact count-collision benchmark without irrelevant domain complications?
2. What is the best definition of a *minimal sufficient feature* when several equally compact representations exist?
3. When should the system favor exact enumeration over Monte Carlo estimation?
4. How should a method score the expected value of a test when the LLM's uncertainty estimates are poorly calibrated?
5. Can a discovered representation be compressed without losing the decision-relevant distinction that motivated it?
6. What constitutes a fair equal-budget comparison between one-shot feature engineering and adaptive iterative search?
7. How many independent tasks are needed before an Episode-derived Pattern is promoted?
8. Does memory help by improving question selection, feature generation, validation discipline, or all three?
9. How can the system detect a change from exchangeable to non-exchangeable dynamics without overfitting noise?
10. When is the correct outcome **no additional feature** and how should that negative result be valued?
11. Can the same method-learning policy transfer to inventory, security, software diagnosis, or scientific hypothesis testing?
12. What should remain human-governed when the system proposes changing its own evaluation metric or research scope?

## 23. Conclusion

The Card Counting → Pattern Counting discussion is valuable as a **candidate example of method discovery**, because it reveals a general move from a compressed baseline to explicit tests of what that compression discards. The scientific contribution to pursue is not the unsupported assertion that more elaborate patterns must outperform counts. It is a repeatable procedure for deciding **when a representation is insufficient, which missing distinction matters, what evidence would verify it, and whether the added complexity survives independent evaluation**.

A particularly strong method-learning system should succeed in both directions: discover useful distinctions when the coarse summary is genuinely inadequate, and **refuse unnecessary growth** when the current state representation is already sufficient. Saving these decisions as Calling Paths and Method Episodes may allow future systems to learn *how to challenge representations*, not merely memorize which features once worked.

> **Challenge the compression. Verify the distinction. Test the incremental value. Preserve the discovery path. Transfer only with its boundaries.**

---

### Document Governance

- **Claim status:** Proposed experimental design and synthetic illustrations; no experiments are reported as completed.
- **Primary artifact:** `cases/CASE-002-Pattern-Counting-Method-Discovery.md`.
- **Related next case:** `cases/CASE-003-Investment-Model-Iterative-Falsification.md`.
- **Next action:** Freeze a small simulator and a preregistered evaluation plan, then implement conformance and null-control tests before comparative experiments.
- **Citation:** Sizhe Tan & GPT-Obot (2026), *CASE-002 — From Card Counting to Pattern Counting: A RIFL Method-Discovery Playground*, DGML-IFL v0.1.0.
