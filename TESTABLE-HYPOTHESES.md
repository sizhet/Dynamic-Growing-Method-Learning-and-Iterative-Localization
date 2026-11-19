# TESTABLE-HYPOTHESES — Falsifiable Claims and Experimental Contracts for DGML-IFL

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (proposed hypotheses; no empirical findings claimed)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `TESTABLE-HYPOTHESES.md`  
**Companions:** [README](README.md) · [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [GLOSSARY](GLOSSARY.md) · [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) · [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md)

---

## Abstract

DGML-IFL proposes that explicit residual localization, consequential questioning, evidence-grounded falsification, and auditable method-episode memory may help a system improve **how it solves future problems**, not merely how it answers the current one. This document translates that proposal into pre-registrable, falsifiable hypotheses with measurable endpoints, strong baselines, negative-result conditions, and evidence gates. It distinguishes *task performance*, *method-selection performance*, *method adaptation*, and *cross-task transfer*. It does not report experimental results or assert that a proposed architecture has been implemented.

**Research rule:** A plausible mechanism is not a validated improvement. A saved Calling Path is not yet learned method competence. A positive in-sample result is not evidence of transferable learning.

## 1. Scope and Epistemic Contract

The unit of analysis may be a task, a decision point, a method episode, a participant, a problem family, or a receiving agent. Every study must declare its unit **before** collecting outcomes. The central comparison is against the *strongest feasible matched baseline*, not against an artificially weak system. All arms should receive comparable information, tools, compute/token/time budgets, and access to domain data unless access is itself the intervention under study.

The following labels are mandatory for reported claims:

- **HYPOTHESIS:** Mechanism and prediction proposed but untested.
- **CONFORMANCE:** A component follows its declared data or control contract; effectiveness not established.
- **OBSERVATION:** A result measured under stated conditions; may be preliminary.
- **VALIDATED-WITHIN-SCOPE:** Replicated, independently evaluated evidence supports a bounded claim.
- **TRANSFER-VALIDATED:** Prespecified performance criteria hold on disjoint future task families or independent recipients.
- **REFUTED / INCONCLUSIVE:** Evidence contradicts the prediction or is insufficient to decide.

No claim should be silently promoted between these categories. Evidence and uncertainty must remain attached to each promotion.

## 2. Common Experimental Definitions

**Residual:** A discrepancy, missing distinction, unexplained observation, conflicting constraint, failed prediction, or other inadequacy of the current representation or method. Residuals are *candidates* until tied to verifiable evidence.

**Localization:** Identifying the smallest defensible part of a task, model, assumption, evidence chain, or method graph that accounts for a residual. Narrower localization is not automatically better: false exclusion is a measurable error.

**Consequential question:** A question whose possible answers would change an authorized decision, model, next experiment, or stopping action. Information gain without decision relevance is insufficient.

**RIFL:** A bounded loop: scope → residual → competing hypotheses → discriminating question/test → evidence verification → update/re-localize/stop → episode record.

**Method Episode:** A versioned record of the decisions, evidence, rejected alternatives, branch history, budget, outcome, and uncertainty of one method-use or method-discovery event.

**Method Pattern:** A candidate reusable policy abstracted from episodes, carrying applicability conditions, evidence status, failure boundaries, and provenance. Repetition of text alone is not pattern validation.

**Calling Path:** The ordered, branched trace of method invocations and decisions. It may contain abandoned, failed, or rolled-back branches; these are part of the research evidence.

**Relay:** Transfer of a bounded method artifact and its provenance to another task, agent, or researcher. Transfer success requires independent performance evidence, not merely successful import.

## 3. Measurement Framework and Shared Baselines

### 3.1 Outcome dimensions

| Dimension | Illustrative measure | What it does **not** prove |
|---|---|---|
| Task quality | Blind expert rubric, correctness, constraint coverage | General method learning |
| Residual detection | Precision, recall, severity-weighted recall | Accurate localization |
| Localization | Top-k culprit coverage, edit distance to verified fault, false exclusion rate | Better decisions |
| Question value | Decision-change yield, expected value of information, verified discriminative power | Validity of generated answers |
| Falsification | Confirmed counterexamples, false-refutation rate, calibration | Improvement in downstream outcomes |
| Efficiency | Cost per verified finding, latency, tokens, reviewer minutes | Higher task quality |
| Method selection | Regret relative to prespecified oracle or expert policy | Transfer across families |
| Memory benefit | Held-out uplift from episodes vs matched summaries | Learned abstract patterns |
| Transfer | Performance on disjoint families/recipients after cost accounting | Universal generality |
| Safety/governance | Unauthorized changes, rollback fidelity, evidence provenance integrity | Effectiveness |

All outcome metrics must include denominator, direction of improvement, missing-data handling, and uncertainty intervals. Where feasible, report paired differences and bootstrap confidence intervals clustered at the task-family level. Use confidence intervals and predeclared practical thresholds rather than p-values alone.

### 3.2 Standard experimental arms

- **B0:** Fixed deterministic or expert-designed baseline appropriate to the domain.
- **B1:** LLM direct answer or unrestricted analysis with matched model and budget.
- **B2:** LLM plus static checklist or fixed critical-question protocol.
- **B3:** RIFL with explicit residual and evidence controls, but no persistent method memory.
- **B4:** RIFL plus episode retrieval, with no pattern promotion.
- **B5:** RIFL plus independently validated patterns and bounded graph/control evolution.
- **B6:** Strong domain-specific oracle, solver, or sufficient-statistic baseline where available.

Not every study needs all arms, but omission of a relevant strong baseline must be disclosed. An arm that receives more context or compute is not an isolated test of method learning.

### 3.3 Pre-registration fields

Each study must declare: hypothesis ID and version; target population; task sampling and exclusions; unit of randomization; baseline(s); intervention; primary endpoint; minimum meaningful effect; power or precision target; evaluation budget; stopping rules; split strategy; leakage controls; adjudication protocol; planned subgroup analyses; multiplicity correction; failure criteria; and code/data availability. Exploratory findings must be labeled exploratory and evaluated on a new holdout before promotion.

## 4. Hypothesis Registry: Core RIFL Mechanisms

### H-001 — Explicit residual localization improves fault discovery

**Prediction.** On tasks with independently constructed ground-truth faults, B3 identifies more severity-weighted consequential defects per unit reviewer time than B1 and B2.

**Manipulation.** Require explicit residual statements and localization targets before generating repairs; hold model, information, and budget fixed.

**Primary endpoint.** Severity-weighted verified defect recall at a fixed false-positive budget. **Secondary:** time to first critical defect; false exclusion rate; adjudicator burden.

**Falsifier.** No practically meaningful uplift, or gains disappear after accounting for review cost; narrower localization systematically hides important faults.

**Minimum evidence.** Blinded, randomized task sets with withheld fault keys, independent adjudication, and held-out task families.

### H-002 — Decision-relevant questioning beats generic question volume

**Prediction.** Choosing one high-impact discriminating question per round yields more verified decision changes per question and per token than asking many unconstrained questions.

**Manipulation.** Compare decision-value scoring, entropy-only scoring, random questions, and unconstrained question generation under equal budgets.

**Primary endpoint.** Verified decision-changing answers per fixed question budget. **Secondary:** information gain, question redundancy, false-premise rate, total task outcome.

**Falsifier.** Scored questions do not improve decisions, or the apparent gain comes solely from longer deliberation or privileged evidence.

**Guardrail.** A question generated by an LLM is a hypothesis-generating artifact, not verified evidence.

### H-003 — Iterative falsification improves calibration without excessive churn

**Prediction.** RIFL reduces high-confidence errors and improves calibrated uncertainty relative to direct-answer and static-review baselines while maintaining acceptable revision costs.

**Manipulation.** Require a competing explanation, critical counterexample, evidence check, and explicit update decision in each bounded round.

**Primary endpoint.** Calibration error or proper scoring rule on held-out truth-labeled tasks. **Secondary:** verified correction rate, unnecessary revisions, latency, unresolved residuals.

**Falsifier.** More rounds produce only answer churn, speculative counterexamples, or worse calibration.

### H-004 — Evidence gates prevent false promotion

**Prediction.** An explicit candidate → independently verified → decision-authorized state machine reduces unsupported method revisions and false claims of learning.

**Manipulation.** Compare strict evidence-gated and permissive revision pipelines.

**Primary endpoint.** Rate of unsupported promotions per 100 proposed changes. **Secondary:** true-change recall, verification overhead, latency.

**Falsifier.** Gates fail to reduce unsupported promotions, or suppress valuable corrections beyond the predeclared trade-off.

## 5. Hypothesis Registry: Memory, Paths, and Method Learning

### H-005 — Calling Path memory adds value beyond answer-only memory

**Prediction.** For novel tasks sharing a structural failure mechanism, retrieving evidence-rich Calling Paths improves method selection over retrieving final answers or equal-length summaries.

**Manipulation.** B3 vs B4, and path memory vs final-answer memory vs shuffled/irrelevant path controls; equalize retrieval length.

**Primary endpoint.** Held-out method-selection accuracy or downstream task success. **Secondary:** time to correct next action, hallucinated analogy rate, retrieval cost.

**Falsifier.** Path records add no value beyond concise outcome summaries, or they increase misleading analogies and cost.

**Critical ablation.** Remove failed branches, evidence provenance, or decision rationale one at a time to identify which path elements matter.

### H-006 — Failure-branch preservation improves future avoidance

**Prediction.** Episodes preserving falsified hypotheses, negative results, and rollback reasons reduce repeated invalid branches on later structurally related tasks.

**Primary endpoint.** Repeat-invalid-branch frequency per task. **Secondary:** new useful branch discovery and storage overhead.

**Falsifier.** Failure memory causes excessive avoidance of valid alternatives or no measurable reduction in repeated mistakes.

### H-007 — Validated patterns transfer better than unfiltered episode heuristics

**Prediction.** Patterns promoted only after independent validation yield higher cross-task utility and fewer negative transfers than heuristics mined from episodes without validation.

**Manipulation.** Compare B4, B5, and unvalidated pattern promotion under identical retrieval and action budgets.

**Primary endpoint.** Cost-adjusted performance on disjoint task families. **Secondary:** negative transfer rate, pattern coverage, rejection and revocation rates.

**Falsifier.** Validation overhead overwhelms benefit, or unfiltered heuristics match or outperform validated patterns on predeclared transfer tests.

### H-008 — Measured method improvement persists across episodes

**Prediction.** With fixed base model weights and controlled retrieval, method-selection performance improves across successive training episodes and remains improved on future held-out tasks.

**Primary endpoint.** Learning-curve slope on periodically refreshed held-out tasks, plus final frozen-policy evaluation.

**Falsifier.** Improvements reflect task leakage, increasing token budgets, repeated exposure to the same answers, or evaluation drift.

**Interpretation.** If only retrieval of exact precedents improves, report *case memory benefit*, not generalized method learning.

## 6. Hypothesis Registry: Growing Methods and Control Evolution

### H-009 — Bounded graph growth outperforms uncontrolled expansion

**Prediction.** Residual-justified ADD/BRANCH/COMPOSE operations plus evidence-gated pruning produce better cost-adjusted task performance than unrestricted method-graph growth.

**Primary endpoint.** Task quality minus prespecified complexity/compute penalty. **Secondary:** active node count, branch duplication, rollback success, path coverage.

**Falsifier.** Graph growth offers no benefit over a fixed library or creates more complexity than validated utility.

### H-010 — Servo-branching improves search allocation

**Prediction.** A policy that allocates branches using residual severity, expected discrimination, and cost reduces regret compared with uniform branching and a static depth-first policy.

**Primary endpoint.** Verified resolution quality under a fixed search budget. **Secondary:** wasted branches, premature pruning, uncertainty calibration.

**Falsifier.** No improvement over simple budget-matched search; premature pruning causes significant missed solutions.

### H-011 — Evolving control planes require independent judges

**Prediction.** Separating the execution controller from a frozen or independently governed evaluation plane reduces reward gaming and unverified self-promotion compared with self-judged control evolution.

**Primary endpoint.** Independent holdout performance and detected metric manipulation. **Secondary:** legitimate adaptation rate and rollback fidelity.

**Falsifier.** The independent plane fails to prevent gaming or unnecessarily blocks beneficial adaptation.

### H-012 — Composition contracts prevent semantic breakage

**Prediction.** Method composition with typed preconditions, postconditions, evidence requirements, and failure states yields fewer integration failures than free-form chaining of the same method units.

**Primary endpoint.** Verified contract violations per 100 compositions. **Secondary:** coverage, runtime overhead, novel-task success.

**Falsifier.** Contracts add cost without reducing failures, or conceal important unmodeled interactions.

## 7. Hypothesis Registry: LLM–SI, Recursive Learning, and Relay

### H-013 — Explicit SI scaffolding adds value beyond longer LLM reasoning

**Prediction.** At matched inference budget, RIFL evidence/provenance scaffolding improves verifiable outcomes over unrestricted LLM reasoning or longer prompts.

**Primary endpoint.** Blinded correctness/decision quality on held-out tasks. **Secondary:** evidence validity, tokens, human verification minutes.

**Falsifier.** Gains disappear under matched context length, tool access, and reasoning budget.

**Boundary.** Behavioral evidence cannot by itself establish the internal learning algorithm of an LLM.

### H-014 — Recursive decomposition helps only under identifiable structure

**Prediction.** Contracted recursive method decomposition improves quality on tasks with separable subproblems, but not necessarily on tightly coupled tasks.

**Primary endpoint.** Interaction between task decomposability and quality/cost uplift. **Secondary:** interface failures, depth, termination, parent-child provenance.

**Falsifier.** No benefit in the prespecified decomposable stratum or persistent coordination overhead outweighs gains.

### H-015 — Relay packets enable reproducible cross-agent transfer

**Prediction.** Versioned method packets containing scope, provenance, negative evidence, and rollback guidance outperform unstructured advice when transferred to independent agents or researchers.

**Primary endpoint.** Independent recipient task performance and reproduction success. **Secondary:** integration time, boundary violations, revocation latency.

**Falsifier.** Structured relay offers no reproducibility or performance benefit, or induces greater misplaced confidence.

### H-016 — RISL can improve multiple domains without assuming universal methods

**Prediction.** A domain-adapted Residual Intelligence Service Layer improves verification efficiency in at least two distinct domains while preserving domain-specific evidence rules.

**Primary endpoint.** Within-domain verified improvement vs domain-matched baseline; cross-domain heterogeneity reported explicitly. **Secondary:** adapter effort, invalid generic advice, service latency.

**Falsifier.** Benefits arise only from domain-specific checklists or vanish when adapter development cost is included.

## 8. Case-Specific Hypotheses and Critical Controls

### H-017 — PRD/ERD: consequential questions expose hidden requirements

**Prediction.** In blinded engineering-specification tasks, bounded RIFL meetings reveal more consequential requirement and schema defects per reviewer-minute than unstructured LLM meetings and static checklists.

**Design.** Generate or curate specifications with hidden payment/refund, idempotency, concurrency, access-control, and state-transition defects. Blind experts to study arm; independently verify each discovered issue.

**Primary endpoint.** Severity-weighted verified defect discovery per 30 minutes. **Negative controls:** harmless ambiguities, seeded irrelevant details. **Falsifier:** no uplift or excessive false positives.

**Source:** [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md).

### H-018 — Pattern Counting: richer representation may recover lost information

**Prediction.** Relative to a *coarse* card-count summary, a richer state representation can improve prediction or decision quality when it retains relevant composition information discarded by that summary.

**Critical null.** In a uniformly shuffled finite deck with known initial composition, exact remaining composition is sufficient for the next-card distribution. Historical ordering patterns cannot add next-card predictive information *conditional on exact remaining composition* under that null. Apparent gains require scrutiny for leakage, noise, extra state, or nonexchangeability.

**Design.** Compare coarse count, exact composition, composition plus history features, and prespecified nonexchangeable simulators; separate predictive log loss from decision utility; use held-out seeds and strict access to observable state only.

**Primary endpoint.** Out-of-sample predictive log loss relative to exact composition, and separately cost-adjusted decision quality. **Falsifier:** purported sequence gains under the exchangeable null fail independent replication, or added complexity outweighs value. The research value of the case is *method discovery and representation testing*, not a claim of gambling advantage.

**Source:** [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md).

### H-019 — Investment-model falsification improves robustness, not guaranteed returns

**Prediction.** Predeclared RIFL challenges to model assumptions may reduce specific failure modes, calibration errors, or regime fragility compared with static or freely revised models.

**Design.** Begin with synthetic markets where generating mechanisms are known; subsequently use strictly time-ordered historical evaluation with frozen feature availability, transaction costs, risk adjustment, and multiple-testing controls. No information dated after the decision point may influence its prediction or model selection.

**Primary endpoint.** Out-of-sample predictive calibration or predeclared risk-adjusted net utility; report both, never substitute one for the other. **Falsifier:** apparent improvements vanish after realistic costs, time splits, regime shifts, or correction for model search.

**Boundary.** No hypothesis here promises excess investment returns or provides individualized investment advice.

**Source:** [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md).

## 9. Meta-Hypotheses: Learning to Learn Methods

### H-020 — The next-question policy itself can improve

**Prediction.** After controlled exposure to verified question outcomes, a frozen updated question-selection policy achieves higher decision-value yield on unseen tasks than its initial policy.

**Primary endpoint.** Verified useful decision changes per question on disjoint tasks. **Falsifier:** only memorized question templates improve, or performance fails on changed residual distributions.

### H-021 — Learning where *not* to grow is a transferable skill

**Prediction.** A method learner trained on negative-value expansions and false distinctions will reject more unproductive branches without suppressing truly beneficial branches on held-out tasks.

**Primary endpoint.** Cost-sensitive branch-selection regret. **Secondary:** false prune rate, recovered branches after new evidence.

**Falsifier.** Conservatism reduces exploration so much that overall regret increases.

### H-022 — Method-level residuals are distinguishable from task-level residuals

**Prediction.** An independently annotated taxonomy of method residuals improves selection of corrective actions compared with treating all errors as task-specific answer defects.

**Primary endpoint.** Corrective-action appropriateness and downstream verified outcome. **Falsifier:** annotators cannot reliably distinguish categories or taxonomy does not help action selection.

## 10. Prioritized Experimental Portfolio

| Priority | Study | Hypotheses | Why first | Minimal decision gate |
|---|---|---|---|---|
| P0 | PRD/ERD one-question RIFL | H-001, H-002, H-017 | Low-cost human-verifiable defects | Better verified defect yield under matched budgets |
| P0 | Calling Path memory ablation | H-005, H-006, H-008 | Directly tests method-memory claim | Held-out benefit over answer-only memory |
| P0 | Pattern representation sufficiency | H-018, H-021 | Strong mathematical null and clear controls | No false gains under exact-composition null |
| P1 | Evidence-gate and falsification trial | H-003, H-004 | Controls epistemic error | Fewer unsupported promotions without prohibitive cost |
| P1 | Method graph/control ablation | H-009–H-012 | Tests growth versus complexity | Positive cost-adjusted value |
| P1 | Learned question policy | H-020, H-022 | Tests meta-method learning | Frozen-policy improvement on unseen tasks |
| P2 | Recursive decomposition | H-014 | Requires reliable contracts | Benefit in prespecified task stratum |
| P2 | Relay to independent recipients | H-007, H-015 | Requires validated local patterns | Replicated cross-recipient uplift |
| P2 | RISL multi-domain pilot | H-016 | Requires adapters and evidence controls | Replicated within-domain gains after adapter cost |
| P3 | Investment historical stress test | H-019 | Highest leakage and selection risk | Time-valid, cost-adjusted robustness gain |

**Do not interpret priority as probability of success.** P0 means comparatively decisive and economical tests, not guaranteed favorable outcomes.

## 11. Experiment Templates

### 11.1 Minimal episode-level randomized trial

1. Freeze task sets, labels, admissible evidence, model version, tool access, and evaluation rules.
2. Randomize tasks or participants to baseline and intervention arms; use paired task variants where appropriate.
3. Capture every candidate residual, question, evidence reference, branch decision, cost, and outcome in `MethodEpisode/v1`-compatible records.
4. Have independent adjudicators verify substantive claims without knowing the arm.
5. Compute the predeclared primary endpoint and confidence interval; inspect negative outcomes and cost.
6. Run ablations that remove only one mechanism at a time.
7. Re-run the frozen policy on an untouched task-family holdout before claiming generalization.

### 11.2 Method-learning longitudinal trial

Partition problems into chronological **experience**, **selection**, and **final test** sets, preferably with disjoint generators or families. Keep the base LLM version fixed; freeze all learned policies before final testing. Compare no memory, answer-only memory, full Calling Path memory, and validated Method Pattern memory with equal retrieval budgets. Track task performance and method-selection regret over time. The final evaluation must include previously unseen task types, negative transfer, and the costs of memory maintenance.

### 11.3 Relay replication trial

An independent recipient receives either a full versioned RelayPacket, an equal-length narrative summary, or no method artifact. Measure integration effort, boundary adherence, independently verified task improvement, and ability to identify when the method does *not* apply. A packet is not validated merely because it loads successfully.

## 12. Statistical and Causal Safeguards

- **Randomization and blocking:** Block by task difficulty, domain, generator, and evaluator where appropriate; cluster uncertainty at the assignment unit.
- **Blinding:** Blind outcome adjudicators and, where possible, recipients to the hypothesis favored by the research team.
- **Budget matching:** Equalize token, wall-clock, human-review, tool-call, and data-access budgets, or model the differences explicitly.
- **Multiplicity:** Predeclare a small set of primary hypotheses; control false discovery for exploratory families, and label post hoc subgroup findings.
- **Leakage:** Deduplicate across splits; audit prompt examples, retrieval stores, generated task templates, timestamps, and evaluation artifacts.
- **Contamination:** Ensure the intervention cannot write to the ground-truth source or alter the evaluation rubric after seeing results.
- **Calibration:** Report uncertainty and confidence-sensitive failures; do not equate fluent explanations with evidence.
- **Costs:** Report compute, tokens, latency, expert review, storage, and failed-branch overhead alongside task benefit.
- **Negative results:** Retain null and harmful outcomes in the same evidence registry as positive outcomes.
- **Reproducibility:** Preserve random seeds, model versions, dataset hashes, protocol versions, and executable evaluation scripts where permissible.

No fixed effect-size threshold is asserted here without a pilot. Each trial must preregister a **minimum practically important difference** in its domain-specific units and justify sample size or confidence-interval precision accordingly.

## 13. Evidence Gates and Promotion Policy

| Gate | Requirement | Permitted claim |
|---|---|---|
| G0 — Specification | Versioned definitions, schemas, conformance tests | Proposed architecture / contract |
| G1 — Feasibility | Reproducible execution, valid records, no critical contract failures | Prototype works under declared conditions |
| G2 — Local effect | Controlled, independently adjudicated improvement on held-out tasks | Bounded task-level benefit |
| G3 — Method learning | Frozen learned policy beats matched memory and static baselines on new tasks | Bounded method-learning benefit |
| G4 — Transfer | Independent task-family or recipient replication, explicit applicability limits | Validated transfer within scope |
| G5 — Service | Multi-domain reliability, governance, cost and failure monitoring | Bounded service-readiness evidence |

A study can reach G2 without reaching G3. A system may be useful without demonstrating generalized method learning. Roll back a promoted pattern if new evidence violates its scope, safety constraints, or minimum performance threshold.

## 14. Required Conformance Checks Before Effectiveness Claims

| ID | Requirement | Expected result |
|---|---|---|
| CT-H01 | Every hypothesis has stable ID and version | No ambiguous registry entries |
| CT-H02 | Primary endpoint fixed before final evaluation | No silent metric substitution |
| CT-H03 | Every episode has a traceable scope and decision time | Valid provenance |
| CT-H04 | Candidate counterexamples are distinct from verified evidence | No unsupported promotion |
| CT-H05 | Evidence sources and verification status are retained | Auditable claims |
| CT-H06 | Failed and rolled-back branches remain inspectable | No history erasure |
| CT-H07 | Stopping and budget rules are enforced | Bounded execution |
| CT-H08 | Control-policy revisions carry versions and rollback points | Reversible governance |
| CT-H09 | Task-family and temporal splits are enforced | No test-set contamination |
| CT-H10 | Baselines use matched information and resources | Fair comparison |
| CT-H11 | Exact-composition card null behaves as expected | No spurious sequence signal |
| CT-H12 | Investment features respect as-of timestamps | No lookahead |
| CT-H13 | Independent adjudication can reject model-generated claims | Evidence independence |
| CT-H14 | Pattern promotion requires declared evidence gate | No self-certification |
| CT-H15 | Transfer packets carry scope, limitations, and provenance | Bounded relay |
| CT-H16 | Revocation propagates to dependent methods | No stale promoted claims |
| CT-H17 | Negative and inconclusive results are recorded | Publication-bias resistance |
| CT-H18 | Reproduction artifacts identify versions and hashes | Reproducibility |
| CT-H19 | All measured gains include uncertainty and cost | No cost-free improvement claims |
| CT-H20 | No conformance pass is presented as proof of effectiveness | Claim discipline |

Conformance is necessary for credible experiments, not sufficient to establish any H-001–H-022 prediction.

## 15. Hypothesis-to-Document Traceability

| Hypotheses | Primary documents | Planned evidence artifacts |
|---|---|---|
| H-001–H-004 | [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md), [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) | Residual annotations, question logs, evidence audits |
| H-005–H-008 | [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md), [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) | Memory ablations, frozen-policy tests |
| H-009–H-012 | [EXT-001](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md), [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) | Graph-edit logs, cost/complexity curves |
| H-013 | [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) | Matched-budget LLM–SI trial |
| H-014–H-016 | [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md), [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) | Recursive trials, RelayPackets, adapter audits |
| H-017–H-019 | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md), [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md), [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md) | Case-specific held-out studies |
| H-020–H-022 | [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md), [DGML-IFL-002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) | Frozen question policies, residual-taxonomy tests |

Links follow the **planned repository layout**. If a local working folder has not yet been assembled into `research/`, `specs/`, `cases/`, and `extensions/`, resolve paths during publication preparation rather than claiming the links have already been tested.

## 16. Reporting Template for Every Hypothesis

```yaml
hypothesis_id: H-005
hypothesis_version: 0.1.0
status: HYPOTHESIS  # HYPOTHESIS | CONFORMANCE | OBSERVATION | VALIDATED-WITHIN-SCOPE | TRANSFER-VALIDATED | REFUTED | INCONCLUSIVE
study_id: TBD
preregistration_uri: TBD
population_and_unit: TBD
intervention: Calling Path memory
comparators: [answer-only memory, equal-length summary, no memory]
primary_endpoint: held-out method-selection accuracy
minimum_practical_effect: TBD_before_data
split_and_leakage_controls: TBD
budget_controls: TBD
sample_size_or_precision_plan: TBD
independent_adjudication: TBD
observed_effect: null
uncertainty_interval: null
cost_accounting: TBD
negative_results: []
limitations: []
replication_status: not_started
promotion_gate: G0
artifacts_and_hashes: []
```

**Example status only:** The record above is a proposed reporting schema, not a completed experiment. `TBD` and `null` are deliberate explicit leftovers.

## 17. Failure Conditions That Should Change the Research Program

The program should narrow or redirect its claims if: (a) RIFL adds question volume but not verified decision value; (b) path memory is indistinguishable from answer-summary retrieval; (c) graph growth increases cost without improving task performance; (d) apparent transfer depends on overlapping templates or hidden data leakage; (e) evidence verification becomes self-referential; (f) independent recipients cannot reproduce results; (g) pattern promotion creates systematic negative transfer; or (h) purported investment gains fail time-valid, net-of-cost testing. Such outcomes are valuable scientific results and should become new method residuals, not be silently discarded.

A successful *negative* experiment can improve the framework by establishing a sufficiency boundary, an ineffective mechanism, a safer stopping condition, or a lower-cost baseline.

## 18. Explicit Leftovers and Open Research Questions

1. Which residual ontology gives reliable inter-annotator agreement across domains?
2. How should decision value be estimated when the evidence source is expensive or unavailable?
3. Can a method learner distinguish genuinely causal patterns from correlated shortcuts?
4. What is the smallest Calling Path record that retains useful transfer information?
5. How can pattern applicability boundaries be learned without severe selection bias?
6. When does a static checklist outperform adaptive questioning, and why?
7. Which tasks genuinely require graph topology evolution rather than parameter tuning?
8. How should recursive parent/child evidence be combined without double counting?
9. What is the correct governance boundary between proposing and approving control-policy changes?
10. How can independent evidence remain independent when multiple agents share the same underlying model?
11. How should RelayPackets be revoked across distributed or offline recipients?
12. What cross-domain measure of *method-learning progress* is robust to task difficulty and compute scaling?
13. How can negative-transfer risk be calibrated before deployment?
14. What is a defensible minimum viable RISL that provides value beyond domain-specific checklists?

These leftovers must be carried into [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md), [VALIDATION-ROADMAP.md](VALIDATION-ROADMAP.md), [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md), and [STRUCTURAL-CLAIMS-REGISTRY.md](STRUCTURAL-CLAIMS-REGISTRY.md) as those companion documents are created. Their absence at drafting time is not evidence of completed validation.

## 19. Conclusion

DGML-IFL will be meaningfully advanced if experiments show that **verified residual localization improves consequential questioning**, **evidence-gated falsification improves decisions**, and **saved Calling Paths or validated Method Patterns improve future method selection on genuinely new tasks**. It will be more strongly advanced if those benefits persist under cost accounting, independent replication, and cross-task Relay. Until then, dynamic growth, composition, recursion, and RISL remain promising **research mechanisms**, not established capabilities.

The central falsifiable proposition is deliberately modest: **a system may learn better problem-solving methods by preserving and validating the paths through which it discovers, challenges, and revises them**. Whether it actually does so is the subject of the experiments specified here.

---

## Document Governance

- **Maintainers / authors:** Sizhe Tan & GPT-Obot.
- **License:** Apache-2.0.
- **Change discipline:** Increment the hypothesis version for any substantive change in intervention, endpoint, falsifier, population, or promotion gate; never rewrite a preregistered hypothesis after seeing its final results without recording the change.
- **Research integrity:** Publish adverse findings, incomplete replications, budget costs, and scope boundaries alongside successful outcomes.
- **Relay policy:** Transfer hypotheses as hypotheses; transfer validated patterns only with their evidence, limits, provenance, and revocation route.
