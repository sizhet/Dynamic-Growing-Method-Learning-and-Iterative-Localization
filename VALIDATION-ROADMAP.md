# VALIDATION-ROADMAP — Staged Experimental Validation for DGML-IFL

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (proposed validation plan; no empirical findings claimed)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `VALIDATION-ROADMAP.md`  
**Companions:** [README](README.md) · [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [GLOSSARY](GLOSSARY.md) · [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) · [OPEN-QUESTIONS](OPEN-QUESTIONS.md) · [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md)

---

## Abstract

This roadmap converts the DGML-IFL research program into an **ordered, resource-conscious, falsifiable validation portfolio**. Its first priority is not a large autonomous agent or an ever-growing Method Graph. It is the narrower question: *Can residual localization, consequential questions, verified falsification, and Calling Path memory improve future method selection under fair, held-out, cost-matched evaluation?* The roadmap specifies prerequisites, experimental units, baseline arms, outcome measures, stopping rules, evidence gates, deliverables, negative-result handling, and Relay criteria. The research program must be willing to reduce its claims when evidence fails.

**Epistemic notice:** All stages, metrics, thresholds, and protocols below are proposals. No result, performance advantage, implementation status, or validated transfer is asserted. Numeric thresholds are *illustrative planning defaults*, not discovered effect sizes; each experiment must pre-register its own thresholds before evaluation.

## 1. Research Objective and Validation Philosophy

DGML-IFL distinguishes four questions that must not be conflated:

1. **Task utility:** Did the system produce a better decision, answer, or verified defect report on this task?
2. **Method-selection utility:** Did it select a more appropriate method or next question, rather than merely spending more tokens or receiving better information?
3. **Method learning:** Did retained experience improve performance on *later unseen tasks*, beyond equivalent answer-only memory and matched retrieval?
4. **Transfer and Relay:** Did a method pattern independently validated in one setting help another task family, implementation, or recipient, with scope boundaries preserved?

The minimum credible claim is not “the system generated a plausible counterexample”; it is “a pre-specified comparison shows a replicable benefit on a pre-specified endpoint, without hidden evidence leakage or unequal budgets.”

### 1.1 Governing principles

- **Spec-First:** define state, contracts, invariants, baselines, and outcome scoring before runtime experiments.
- **Conformance Before Runtime:** test interfaces, provenance, versioning, termination, and evidence gates before interpreting effectiveness.
- **Explicit Leftover:** publish unresolved assumptions, missing implementations, negative findings, and untested transfers.
- **Independent Evidence:** distinguish LLM-suggested counterexamples from independently verified counterexamples.
- **Fair Budgets:** compare matched information, model family, inference budget, human review time, tools, and domain data.
- **Frozen Evaluation:** freeze candidate policies and pattern libraries before the held-out test set is exposed.
- **No Self-Judging Promotion:** a candidate method's author/controller cannot be its sole evaluator.
- **Reproducible Relay:** publish sufficient artifacts for another researcher to reproduce or refute the result.

## 2. Validation Objects and Required Contracts

| Object | Minimum evidence-bearing fields | Principal validation concern |
|---|---|---|
| Task / Scope | Task ID, environment version, objective, constraints, time boundary | Are comparisons solving the same problem? |
| Residual | Observable discrepancy, localization target, uncertainty, evidence pointer | Is it a genuine gap rather than a speculative assertion? |
| Critical Question | Candidate alternatives, decision relevance, predicted discriminating outcomes, cost | Does it discriminate hypotheses rather than generate verbosity? |
| Evidence Record | Source, timestamp, access scope, verification status, independence | Can a reader reproduce the check? |
| RIFL Decision | Retain/revise/reject/defer, reason, confidence, next state | Does the transition follow the evidence contract? |
| Method Unit | Input/output types, preconditions, postconditions, cost, version | Is the operation composable and auditable? |
| Calling Path | Ordered nodes/edges, branches, counterexamples, rollback | Is the process preserved without post-hoc rewriting? |
| Method Episode | Immutable run reference, path, outcome, evaluator, scope | Can an independent party audit the learning record? |
| Method Pattern | Extraction rule, source episodes, applicability, contraindications | Is the proposed abstraction warranted? |
| Relay Packet | Pattern version, evidence grade, license, dependencies, revocation | Can a recipient evaluate rather than merely trust it? |

Normative sources: [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md), [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md), and [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md). In any disagreement, resolve and version the contract before using results for a stronger claim.

## 3. Evidence Ladder and Promotion Gates

The evidence ladder is deliberately asymmetric: a failed prerequisite blocks promotion, while success at one level does not automatically imply success at the next.

| Gate | Name | Minimum artifact | Permitted claim | Not yet permitted |
|---|---|---|---|---|
| G0 | Definition and registration | Versioned specs, hypotheses, units, baselines, test plan | The claim is operationally defined | System works |
| G1 | Conformance | Passing contract tests, provenance audit, termination proof/check | A prototype conforms to the declared contract | Better performance |
| G2 | Local task effectiveness | Held-out task results, confidence intervals, cost accounting | Improvement in the tested setting | Method learning or transfer |
| G3 | Longitudinal method learning | Frozen memory/policy ablations on later unseen tasks | Evidence of learned method selection in the tested family | Universal transfer |
| G4 | Cross-task/recipient transfer | Independent recipients, scope-bound replication, failures | Bounded transfer under documented conditions | General intelligence or universal service |
| G5 | Service and governance robustness | Multi-domain RISL trials, drift/revocation audits, operational costs | Validated service properties in tested environments | Unbounded autonomy or safety |

**Promotion rule:** advance only when the registered primary endpoint, minimum effect threshold, evidence integrity checks, and budget constraints all pass. Report inconclusive results as inconclusive; do not convert a non-significant result into proof of no effect or cherry-pick a favorable secondary metric.

## 4. Experimental Portfolio and Prioritization

| Priority | Experiment | Primary hypotheses | Why now | Promotion condition |
|---|---|---|---|---|
| P0-A | PRD/ERD one-question RIFL | H-001, H-002, H-017 | Human-verifiable, low-cost defects | Higher verified defect yield per matched budget |
| P0-B | Calling Path memory ablation | H-005, H-006, H-008 | Direct test of method learning | Held-out benefit over answer-only and equivalent-memory controls |
| P0-C | Pattern representation sufficiency | H-018, H-021 | Strong mathematical null and falsification opportunity | No spurious information gain under sufficient-state null; bounded gains only where justified |
| P1-A | Evidence-gate and falsification trial | H-003, H-004 | Prevents confident false promotion | Reduced unsupported promotion at acceptable cost |
| P1-B | Method Graph / Control Plane ablation | H-009–H-012 | Tests growth against complexity | Positive cost-adjusted benefit over fixed policy |
| P1-C | Next-question policy learning | H-020, H-022 | Tests meta-method learning | Frozen policy improves future question choices |
| P2-A | LLM–SI matched-budget comparison | H-013 | Tests explicit scaffold value | Held-out gain beyond longer LLM deliberation |
| P2-B | Recursive decomposition | H-014 | Requires mature contracts | Gains in pre-registered structured tasks |
| P2-C | Collective Relay replication | H-007, H-015 | Requires validated local patterns | Independent recipient reproduces bounded benefit |
| P2-D | RISL multi-domain pilot | H-016 | Requires reliable adapters | Replicated domain gains net of integration cost |
| P3-A | Investment model historical stress test | H-019 | High leakage/selection risk | Time-valid robustness benefit; no assumed alpha |

The portfolio does not require completing every experiment before publishing negative results or releasing a minimal reference implementation. Priorities may be revised only with a documented decision and an explanation of the change.

## 5. Phase 0 — Repository, Registration, and Baseline Freeze

**Goal:** make all later evidence interpretable. **Dependencies:** the 17 research documents, three specifications, hypothesis registry, and case protocols. **Deliverables:** experiment manifest, data dictionary, environment lock, metric definitions, independent scoring rubric, baseline implementations, immutable split IDs, and governance checklist.

### 5.1 Required actions

1. Map every active hypothesis H-001–H-022 to an experiment ID, primary endpoint, test family, and rejection condition.
2. Select unit of randomization and unit of analysis (task, decision, episode, participant, organization, or recipient). Prevent pseudo-replication.
3. Pre-register eligible data, exclusions, data-split logic, sample-size rationale, stopping rule, and planned uncertainty intervals.
4. Define baseline arms: **B0** no assistance / human baseline where appropriate; **B1** direct LLM; **B2** longer deliberation at matched cost; **B3** fixed checklist or static method; **B4** RIFL without persistent memory; **B5** RIFL with answer-only memory; **B6** RIFL with Calling Path / validated pattern memory. Adapt names per study but preserve intervention isolation.
5. Specify information access and evidence timestamps; document every external tool, retrieval source, and human review step.
6. Freeze test prompts and annotation guidelines; prevent evaluators from seeing the treatment assignment when feasible.
7. Establish versioned artifacts: `experiment-manifest.yaml`, `data-card.md`, `baseline-configs/`, `scoring-rubric.md`, `preregistration.md`, `audit-log.jsonl`.

**Exit gate G0:** no ambiguous primary endpoint, unregistered baseline change, or unresolved leakage route. **Failure action:** remain in Phase 0 and revise the spec rather than run an uninterpretable trial.

## 6. Phase 1 — Minimal Kernel and Conformance Before Runtime

**Goal:** establish a trustworthy execution and recording substrate, not performance superiority.

### 6.1 Minimal components

- `ScopeRegistry`: immutable task context, permitted evidence, termination budget.
- `ResidualDetector`: candidate residuals with provenance and uncertainty.
- `QuestionSelector`: bounded candidate generation and one consequential next question.
- `EvidenceVerifier`: independent evidence status, source and time checks.
- `RIFLController`: allowed transitions, reject/defer/relocalize/stop.
- `EpisodeRecorder`: append-only Calling Path, failures, forks, decisions and versions.
- `Evaluator`: separate from the controller being evaluated.

### 6.2 Conformance suite

| ID | Required behavior | Failure signal |
|---|---|---|
| C-01 | Every run has stable task and scope IDs | Missing or changing IDs |
| C-02 | A residual links to an observable discrepancy or explicitly states uncertainty | Unsupported certainty |
| C-03 | Every consequential question identifies a discriminating decision | Unscored generic questioning |
| C-04 | Suggested counterexamples are not labeled verified without independent checks | Evidence-status inflation |
| C-05 | Evidence carries source, access scope, and timestamp where applicable | Untraceable evidence |
| C-06 | Decisions refer to prior evidence and policy version | Unsupported state transition |
| C-07 | Rejected branches remain auditable | History deletion |
| C-08 | Calling Paths distinguish attempted from successful operations | Retrospective path rewriting |
| C-09 | Episode records support deterministic replay where environment permits | Unreproducible run |
| C-10 | Budget/depth/loop controls terminate bounded experiments | Unbounded recursion |
| C-11 | Candidate Method Patterns are not silently promoted | Unauthorized promotion |
| C-12 | Version mismatch is detected and reported | Silent contract drift |
| C-13 | Method composition checks pre/postconditions | Invalid composition accepted |
| C-14 | Frozen test sets cannot be used for training or pattern selection | Leakage |
| C-15 | Evaluator and candidate controller are separated | Self-grading |
| C-16 | Rollback and revocation preserve provenance | Untraceable rollback |
| C-17 | Missing or negative evidence remains explicit | Positive-only logging |
| C-18 | Relay Packet identifies scope and contraindications | Context-free transfer |
| C-19 | Costs include model, tools, verification and human review | Hidden overhead |
| C-20 | Reports distinguish conformance, effectiveness, and transfer | Inflated claims |

**Exit gate G1:** all safety-critical and evidence-integrity checks pass; other failures are documented with explicit waiver criteria, never silently ignored. A passing G1 is not a claim of effectiveness.

## 7. Phase 2 — Three P0 Decisive Experiments

### 7.1 P0-A: PRD/ERD consequential-question experiment

**Research question:** under equal time and information budgets, does RIFL find more *verified, decision-relevant* requirement and data-model defects than direct LLM advice or a static checklist?

**Design:** create synthetic but realistic PRD/ERD scenarios with independently planted ambiguities and fault classes, including refund idempotency, state transitions, permission boundaries, missing cardinalities, and contradictory business rules. Reserve unseen scenario families and paraphrases. Randomize task allocation and blind defect adjudicators to treatment. Include real anonymized cases only after access/consent and privacy review.

**Arms:** B1 direct LLM; B2 extended LLM reasoning; B3 fixed checklist; B4 bounded RIFL; optional human-only B0. **Primary endpoint:** adjudicated consequential defects discovered per total cost or fixed time budget. **Secondary:** false-positive rate, severity-weighted yield, time to first verified issue, question count, reviewer burden, and reproducibility. **Failure criterion:** no cost-adjusted improvement, or gains driven only by extra review or leakage. **Deliverables:** scenario cards, blinded labels, question logs, adjudication records, negative cases, aggregate analysis.

### 7.2 P0-B: Calling Path versus answer-only memory

**Research question:** do saved decision paths, falsifications, and failed branches improve *future* method choice beyond equivalent answer-only memories?

**Design:** construct sequential episodes with disjoint train/development/test task families. Train or build memories only on permitted earlier episodes. Freeze retrieval and selection policies before test evaluation. Compare B4 RIFL/no memory, B5 answer-only memory, B6 full Calling Path memory, and a **matched-size compressed-summary memory** to separate content from token volume. Randomize task order; use repeated independent seeds and clusters by problem family.

**Primary endpoint:** future-task method-choice correctness or verified task outcome, with cost-normalized performance. **Secondary:** avoidable repeated mistakes, calibration, retrieval latency, memory footprint, failure-branch reuse, and cross-family generalization. **Critical controls:** equal retrieval tokens, identical models/tools, no answer leakage, matched retrieval quality, no hidden manual curation. **Disconfirmation:** gains vanish under token-matched or held-out controls, or are explained entirely by task-specific answer memorization. **Deliverables:** versioned Episode corpus, ablation configurations, frozen policy snapshots, failure analysis, reproducible results.

### 7.3 P0-C: Pattern Counting information-sufficiency stress test

**Research question:** when does richer pattern representation recover information discarded by a coarse summary, and when is it merely redundant?

**Mathematical null:** under an ideal uniformly random permutation of a known finite deck, the complete remaining rank composition is sufficient for the distribution of the next card. Conditional on exact composition, the *order of previously observed cards* cannot improve next-card prediction. A method claiming otherwise in this environment indicates leakage, evaluation error, or overfitting.

**Environments:** E0 exchangeable ideal deck with full composition known; E1 compressed count that discards composition details; E2 explicitly non-exchangeable synthetic generation with documented state dependence; E3 decision-oriented environment where computationally convenient features may improve decisions without adding predictive information. **Arms:** coarse count, exact composition, pattern-enriched count, pattern plus exact composition, and complexity-matched nonpattern controls.

**Primary endpoints:** held-out proper scoring rules (log loss/Brier where appropriate) for prediction, and task-specific decision value under identical information and costs. **Mandatory negative control:** no incremental predictive signal from historical ordering after conditioning on exact composition in E0. **Failure criterion:** any claimed universal pattern advantage; a positive E0 result not explained by implementation fault; or only in-sample gains. **Deliverables:** simulation generator, randomization proof/assumptions, conditional baselines, split seeds, preregistered tests, falsification report.

**Boundary:** this case is a study of representation and method discovery, not evidence of a practical wagering advantage.

## 8. Phase 3 — Evidence-Gate Quality and Question-Policy Learning

### 8.1 Evidence and falsification (H-003, H-004)

Introduce plausible but unverified counterexamples, stale sources, contradictory evidence, and deliberate missing-data cases. Compare evidence-gated RIFL against ungated revision. Measure unsupported method promotions, erroneous model changes, abstention appropriateness, verification costs, and time to correction. A good gate should reduce unsupported changes *without blocking all useful adaptation*. Use independent adjudication and document the cost of conservative deferral.

### 8.2 Learned next-question policy (H-020, H-022)

Compare a fixed question-selection rule with an adaptively trained rule using only development episodes. Freeze the learned policy before unseen task families. Measure verified information value, decision impact per question, diversity of useful probes, calibration, and unnecessary questioning. Include a negative control where the policy receives random or shuffled episode feedback; gains must not persist if the alleged learning signal is removed.

**Exit gate:** evidence of policy improvement beyond longer prompts, more questions, or richer access to evidence; otherwise retain the static policy and publish the negative result.

## 9. Phase 4 — Growing Method Graph and Evolving Control Plane

**Scope:** H-009–H-012 and the research designs in [EXT-001](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md) and [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md).

Compare a fixed method graph, unrestricted graph growth, and bounded residual-driven graph edits. Isolate ADD, BRANCH, SPLIT, COMPOSE, MERGE, PRUNE/SUSPEND, ROLLBACK, and ABSTRACT_PATTERN operations with versioned semantic contracts. Run independent evaluation of candidate Control Plane changes: no controller may revise the scoring criterion and then declare its own improvement solely on that revised criterion.

**Metrics:** verified future-task gain, compute and annotation cost, graph size, graph churn, invalid compositions, recovery after rollback, repeated branch exploration, and degradation under distribution shift. **Stopping rules:** halt growth when incremental utility falls below pre-registered minimum, complexity exceeds budget, evidence integrity fails, or error rises. **Required negative case:** an unnecessary branch that must be rejected or pruned while its historical Episode remains intact.

**Promotion gate:** bounded growth must outperform both fixed and uncontrolled baselines on a pre-specified net-value criterion. If not, keep the simpler fixed structure.

## 10. Phase 5 — LLM–SI Bridge and Recursive Learning

### 10.1 LLM–SI scaffold comparison (H-013)

Use the same base LLM, tasks, tools, and total token/time budgets for direct reasoning, longer deliberation, explicit RIFL scaffolding, and RIFL with validated memory. Distinguish *visible process trace* from evidence of an internal LLM algorithm. Measure held-out outcome quality, verified question value, error calibration, and cost. If the scaffold helps only by spending more tokens, do not claim a distinct method-learning advantage.

### 10.2 Recursive decomposition (H-014)

Test structured tasks with meaningful subproblem boundaries and unstructured tasks where decomposition is unnecessary. Compare flat, fixed recursive, and contract-checked adaptive recursive approaches. Include cycle detection, bounded depth, subtask provenance, parent/child validation, and independent end-to-end scoring. Claim benefit only within the pre-registered stratum where decomposition genuinely helps.

## 11. Phase 6 — Independent Collective Relay

**Scope:** H-007 and H-015; [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md).

A source team extracts a candidate Method Pattern from training Episodes. A separate reviewer validates it and records failure conditions. An independent recipient receives a **Relay Packet** containing version, method contract, training evidence summary, applicability boundaries, contraindications, expected costs, test instructions, and revocation rules. The recipient evaluates on its own held-out tasks, without source-team test-set access.

**Arms:** no Relay; raw final-answer examples; unfiltered Episodes; validated Method Pattern plus boundary metadata. **Primary endpoint:** recipient's verified net improvement on new tasks. **Secondary:** replication rate across recipients, integration cost, invalid transfer frequency, rollback success, and performance under shifted conditions. **Failure action:** downgrade the pattern, narrow its scope, or revoke it; preserve the failed transfer as a new Episode. Publication of a Relay Packet is not itself successful Relay.

## 12. Phase 7 — RISL Multi-Domain Service Validation

**Scope:** H-016 and [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md).

Only after local evidence and transfer gates should the research program attempt a reusable Residual Intelligence Service Layer. Prototype with two independent domain adapters before expanding: for example, engineering review and synthetic method-discovery tasks. Keep investment-model testing isolated until its temporal validity and audit requirements are satisfied.

**Service properties to test:** input contract conformance, evidence isolation, latency and cost, provenance, tenant/subject boundary enforcement, false-promotion control, graceful abstention, drift detection, pattern revocation, and adapter portability. **Primary claim:** bounded cross-domain service utility *after integration costs*, not a universal residual oracle. **Kill condition:** adapter overhead exceeds benefit, evidence provenance cannot be maintained, or unsupported promotions are systematically induced.

## 13. Phase 8 — Investment Model Falsification as a High-Risk Stress Test

**Scope:** H-019 and [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md).

Start with synthetic market generators whose mechanisms are known. Historical evaluation, if undertaken, must use point-in-time data, survivorship-aware universes, realistic trading frictions, explicit execution assumptions, and nested walk-forward selection. Freeze model-selection rules before the final test. Report risk, drawdowns, turnover, transaction costs, and uncertainty alongside predictive calibration. Use deflated or otherwise multiplicity-aware inference where many hypotheses were screened. Compare against simple, strong, pre-registered baselines and random-search/extra-compute controls.

**Permitted claim:** improved model robustness or falsification quality in the tested setting, if supported. **Not permitted:** promised excess returns, proof of market-beating performance, or causal inference from retrospective narrative. A convincing negative result remains a useful validation of the research method's boundaries.

## 14. Cross-Experiment Metrics and Statistical Discipline

### 14.1 Metric families

| Family | Candidate measure | Interpretation caution |
|---|---|---|
| Correctness | Blinded verified defect yield, task success, proper scoring loss | Use independently defined truth labels |
| Question value | Decision-changing verified evidence per question | Do not reward question volume |
| Falsification | Unsupported promotion rate, correction latency, calibrated abstention | Over-conservatism may harm utility |
| Method learning | Future-task gain over answer-only memory | Control for extra tokens and retrieval quality |
| Growth | Net utility versus graph size, edit cost, churn | Larger graphs are not inherently better |
| Transfer | Independent recipient uplift, scope violation rate | New recipient is the real test |
| Service | Latency, total cost, failure isolation, audit completeness | Integration overhead matters |

### 14.2 Analysis safeguards

- Register **one primary endpoint per experiment** and a decision-relevant minimum effect. Label other analyses exploratory.
- Prefer paired or blocked comparisons on the same task sets when valid; cluster uncertainty at the true independent unit (for example, task family or recipient).
- Report effect sizes, confidence/credible intervals as appropriate, denominators, missing data, exclusions, and the full number of tests attempted.
- Use sample-size or precision planning; do not repeatedly inspect significance and stop opportunistically.
- Address multiple comparisons across many hypotheses and adaptive model selections; report the correction strategy.
- Replicate across random seeds, task distributions, and at least one independent implementation where practical.
- Disclose model/version drift, annotation disagreements, evaluation artifacts, and adverse cases.

**Illustrative decision rubric (must be replaced by preregistered study-specific values):** accept a claim only if the lower confidence bound exceeds a predeclared minimum useful effect and no evidence-integrity gate fails. If uncertainty remains wide, label the result inconclusive rather than successful or refuted.

## 15. Schedule, Dependencies, and Resource-Aware Milestones

The schedule is expressed in *milestones rather than calendar promises*, recognizing a small researcher-plus-AI team.

| Milestone | Prerequisite | Smallest publishable artifact | Go / no-go question |
|---|---|---|---|
| M0 Registration | Existing documents and hypotheses | Manifest + split and rubric | Are endpoints and baselines frozen? |
| M1 Kernel conformance | M0 | Minimal runner + 20 checks | Are evidence and paths trustworthy? |
| M2 PRD/ERD pilot | M1 | Blinded pilot and failure report | Does RIFL improve verified yield? |
| M3 Memory ablation | M1, Episodes | Held-out memory comparison | Does Calling Path add future value? |
| M4 Pattern null test | M0 | Reproducible simulator and null result | Are representation claims mathematically sound? |
| M5 Question/gate study | M2–M4 | Frozen-policy evaluation | Is adaptive questioning worthwhile? |
| M6 Graph/control study | M3, M5 | Cost-adjusted graph-edit trial | Does controlled growth beat fixed methods? |
| M7 Relay replication | M3, M6 | Independently evaluated Relay Packet | Can method gains transfer? |
| M8 RISL pilot | M7 | Two-adapter audit | Is service reuse net beneficial? |
| M9 Investment stress test | M0, mature auditing | Walk-forward robustness report | Do claims survive temporal controls? |

**Parallelism:** M2, M3, and M4 may run in parallel once their prerequisites are met. Do not delay publication of an informative negative result merely because a later milestone remains incomplete.

## 16. Experiment Manifest and Run Record Templates

### 16.1 Registration manifest (illustrative YAML)

```yaml
experiment_id: DGML-IFL-P0-B-001
version: 0.1.0
status: proposed
hypotheses: [H-005, H-006, H-008]
primary_endpoint: held_out_method_selection_accuracy
unit_of_analysis: task_family
arms:
  - rifl_no_memory
  - rifl_answer_only_memory
  - rifl_calling_path_memory
  - rifl_token_matched_summary_memory
budget_policy: identical_model_tools_and_retrieval_tokens
splits:
  train: frozen_before_evaluation
  development: disjoint_from_test
  test: sealed_until_policy_freeze
preregistration:
  minimum_useful_effect: define_before_run
  uncertainty_method: define_before_run
  multiplicity_plan: define_before_run
  stopping_rule: define_before_run
evidence_gates: [G0, G1, G2, G3]
independent_evaluator: required
claim_status: hypothesis_only
```

### 16.2 Episode and result record (illustrative JSON)

```json
{
  "experiment_id": "DGML-IFL-P0-B-001",
  "run_id": "example-not-a-real-run",
  "task_id": "synthetic-task-001",
  "scope_version": "v0.1",
  "policy_version": "frozen-candidate-v0.1",
  "arm": "rifl_calling_path_memory",
  "residual_ids": ["residual-example-1"],
  "question_ids": ["question-example-1"],
  "evidence": [{"id": "evidence-example-1", "status": "unverified"}],
  "calling_path_ref": "example-path-ref",
  "episode_ref": "example-episode-ref",
  "decision": "defer_pending_verification",
  "evaluator_ref": null,
  "primary_endpoint_value": null,
  "cost_record": {"tokens": null, "tool_calls": null, "human_minutes": null},
  "claim_status": "illustrative_schema_only"
}
```

The templates are examples, not evidence that the referenced experiment or software exists. A production implementation must validate against versioned schemas, maintain immutable audit logs, and keep private or sensitive data out of public Relay artifacts.

## 17. Evidence Register and Claims Discipline

Every published result should link: **claim ID → hypothesis ID → experiment ID → protocol version → dataset/split → run artifacts → independent evaluation → statistical summary → scope and limitations**. Distinguish the following statuses:

| Status | Meaning |
|---|---|
| PROPOSED | Mechanism described, not tested |
| CONFORMANT | Interface/invariant checks passed; effectiveness unknown |
| SUPPORTED-LOCAL | Pre-registered local test supports a bounded claim |
| SUPPORTED-LONGITUDINAL | Later unseen tasks show method-learning evidence |
| SUPPORTED-TRANSFER | Independent recipient or task-family transfer replicated |
| INCONCLUSIVE | Data insufficient or uncertainty too wide |
| CONTRADICTED | Valid test contradicts the stated prediction |
| REVOKED | Earlier claim withdrawn due to discovered fault, drift, or non-replication |

Do not upgrade a claim because it appears frequently in narrative text or figures. Maintain a machine-readable claims registry and attach failures, not just successes.

## 18. Negative Results, Stop Rules, and Research Redirection

The following outcomes should actively redirect the program:

1. **No gain over matched longer LLM reasoning:** narrow the claim to an auditability or workflow benefit, not a new effectiveness mechanism.
2. **No gain from Calling Paths after token matching:** stop claiming path-specific learning; investigate which episode fields, if any, are useful.
3. **Pattern advantage under the ideal-deck exact-composition null:** audit leakage, conditioning, simulation, and scoring before interpreting the result.
4. **Adaptive questioning underperforms a static checklist:** prefer the checklist until a revised policy survives a fresh held-out test.
5. **Graph growth increases complexity without net utility:** freeze or shrink the graph; keep the rejected edits in the ledger.
6. **Self-evaluation creates score inflation:** separate governance and evaluation, invalidate affected promotion decisions.
7. **Relay fails outside source tasks:** narrow applicability and record contraindications; do not assert general transfer.
8. **RISL adapters are costly or unreliable:** retain domain-specific RIFL modules rather than forcing a common service layer.
9. **Investment-model gains vanish after point-in-time controls:** report non-robustness; do not tune repeatedly on the final holdout.
10. **Unreliable provenance or missing negative branches:** suspend all promotion until audit integrity is restored.

**Stop versus defer:** stop a branch when evidence contradicts it or budget is exhausted; defer when evidence is missing but the hypothesis remains viable. Both states must remain explicit and reversible under a new versioned experiment.

## 19. Crosswalk: Hypotheses, Questions, Cases, and Extensions

| Research cluster | Hypotheses | Main artifacts | Planned evidence |
|---|---|---|---|
| RIFL and question selection | H-001–H-004, H-017 | [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md), [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md), [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md) | Defect-yield and evidence-gate trials |
| Calling Path and learning | H-005–H-008 | [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md), [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) | Future-task memory ablations |
| Graph and control evolution | H-009–H-012 | [EXT-001](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md), [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) | Versioned edit and cost trials |
| LLM–SI bridge | H-013 | [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) | Matched-budget scaffolding trial |
| Recursive/Relay/RISL | H-014–H-016 | [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md), [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) | Recipient replication and service audit |
| Three cases | H-017–H-019 | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md), [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md), [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md) | Domain-specific controlled evaluations |
| Meta-method learning | H-020–H-022 | [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md), [DGML-IFL-002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) | Frozen question-policy and residual-taxonomy tests |

The [OPEN-QUESTIONS](OPEN-QUESTIONS.md) registry contains 54 unresolved questions. Each experiment owner should explicitly list the OQ IDs it addresses; answering one question does not automatically close adjacent conceptual questions.

## 20. Reproducibility and Collective Relay Package

A minimally useful independent handoff contains: experiment protocol and preregistration; versioned code or executable pseudocode; dependency/environment lock; synthetic data generators or lawful access instructions; task/split identifiers; scoring rubric; baseline configs; raw anonymized decision/evidence/episode logs; negative-result ledger; analysis notebook or script; claims/evidence mapping; known failure cases; and a short recipient replication guide. Include license and authorship metadata and distinguish public artifacts from sensitive/private records.

For every Relay claim, ask: *Could a competent independent researcher reproduce the finding without contacting the authors, and would a failed replication be recorded without erasing the original evidence?* If not, the artifact is a useful proposal, not yet a validated Relay unit.

## 21. Explicit Leftovers

- No reference implementation or run logs are supplied by this document.
- No empirical power calculations or sample sizes are fixed; they depend on pilot variance and the chosen independent unit.
- The best formal definition of a **method** versus a **task-specific heuristic** remains open.
- Calling Path compression may remove precisely the counterfactual information needed for transfer; its optimal representation is unknown.
- The causal contribution of explicit RIFL scaffolding versus extra reasoning, retrieval, and reviewer attention remains unmeasured.
- Graph edit semantics, controller-governance independence, and cross-agent method compatibility require implementation and validation.
- A general RISL interface may not outperform specialized local tools; service boundaries are hypotheses.
- Pattern Counting's apparent advantage must be reconciled with exact-state sufficiency and data-generation assumptions.
- Investment-model falsification faces nonstationarity, multiple testing, temporal leakage, and changing market regimes.
- Future versions must reconcile experiment IDs and claim states with `CLAIMS-AND-EVIDENCE.md` and `STRUCTURAL-CLAIMS-REGISTRY.md` once those companion documents are authored.

## 22. Conclusion

The DGML-IFL validation program should start with **three small, decisive experiments**: verified consequential questioning in PRD/ERD reviews, Calling Path memory ablations on unseen tasks, and a Pattern Counting information-sufficiency null test. These studies directly challenge the strongest assumptions of the proposal at modest cost. Only then should the program promote adaptive Control Planes, Growing Method Graphs, recursive composition, Collective Relay, or RISL into larger engineering commitments.

**Research discipline:** *Localize the residual. Ask the consequential question. Verify the evidence. Preserve the path. Freeze the test. Promote only what replicates. Publish the leftover.*

---

## Document Governance

- **Maintainers:** Sizhe Tan & GPT-Obot.
- **License:** Apache-2.0.
- **Revision triggers:** new experiments, changed contracts, negative results, external replication, evidence-integrity failures, and revised scope boundaries.
- **Change control:** maintain versioned protocols and append-only decision history; never silently rewrite pre-registered endpoints after observing results.
- **Citation guidance:** cite this roadmap as a *research and validation proposal*, not an empirical validation report.
