# RP-001 — Testable Hypotheses

**Parent research:** Dynamic-Growing-Method-Learning-and-Iterative-Localization (DGML-IFL)  
**Relay Piece:** RP-001 — Bottom-Up Method Learning and Capability Transfer  
**Document type:** Research protocol / falsifiable hypotheses  
**Version:** 0.1.0  
**Date:** 2026-11-20  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Evidence status:** Proposed experiments only; no results are reported here.

## 1. Purpose and scope

This document translates the design claims in `CLAIMS-AND-EVIDENCE.md` into falsifiable experiments. It concerns the six-Brain-Unit method-learning loop, global-to-multicenter CCC adaptation, pre-execution confidence, capability extension and directional tension, low-cost probes, method/path memory, and bounded autonomy. The purpose is to **distinguish a working one-off solution from demonstrated reusable method learning**.

The CCC demonstration is conceptual. Before implementing CCC experiments, researchers must specify what CCC computes, its mathematical invariants, output semantics, and what constitutes a valid center. A user's preference for a multi-pie display is not evidence that the underlying data have multiple centers.

## 2. Experimental discipline and notation

Let `P` denote a task with specification, data, acceptance tests, and budget; `M` a candidate method or executable method graph; `H` a history of observations; `a` a probe or implementation action; and `Y(M,P)` a prespecified acceptance outcome. Define:

- `p(M,P|H)`: empirically calibrated probability of satisfying the specified acceptance tests, if calibration is supported by data.
- `U(M,P|H)`: uncertainty or coverage estimate; distinguish epistemic uncertainty from irreducible task variability when feasible.
- `V(M,P|H)`: expected net decision value, including quality, risk, execution cost, and probe cost.
- `T(M,P)`: a *candidate* directional capability-tension representation, potentially vector-valued; it is not itself a probability.
- `Delta`: an auditable change to a method graph, its applicability contract, or its selection/validation policy.

A heuristic score must not be labeled a success probability without out-of-sample calibration. All candidate methods must face identical task acceptance criteria. Freeze the evaluation specification and independent holdout tests before comparing methods. Report confidence intervals or uncertainty intervals, not only point estimates. Register failed, aborted, and timed-out runs.

**Default experimental design:** paired tasks across methods; fixed execution budgets; multiple random seeds; disjoint development, calibration, and held-out test sets; clustered uncertainty estimates when tasks share source data. All numeric thresholds below are *illustrative preregistration candidates*, not established performance claims; finalize them before running experiments.

## 3. Hypothesis registry

| ID | Falsifiable hypothesis | Related claims | Principal experiment |
|---|---|---|---|
| H01 | Six Brain Units can exchange typed artifacts and complete the intended loop without hidden manual state repair. | C01, C02 | E00 |
| H02 | A structure-changing CCC pipeline can outperform global/parameter-only alternatives on correctly specified multicenter tasks while retaining required invariants. | C04, C05 | E01 |
| H03 | Evidence-conditioned pre-execution estimates are better calibrated and more decision-useful than static or history-only scores on held-out tasks. | C06, C07 | E02 |
| H04 | Budget-aware probing improves downstream decisions at equal total budget compared with no probing and fixed/random probes. | C08 | E03 |
| H05 | A path-aware method registry improves held-out transfer relative to no memory and case-only memory. | C03, C09 | E04 |
| H06 | Retaining rejected paths and residuals reduces repeated failure without degrading useful exploration. | C10 | E04 |
| H07 | Consolidation and pruning improve registry efficiency without unacceptable loss of coverage or transfer quality. | C11 | E05 |
| H08 | Independently governed validators detect false acceptance that mutable self-validators miss. | C12 | E06 |
| H09 | Risk-gated autonomy reduces routine human workload while preserving prespecified safety and escalation performance. | C13 | E07 |
| H10 | Learned directional tension and intermediate method paths improve transfer planning across genuinely distinct task families. | C14, C15, C17 | E08 |
| H11 | Reusing a learned *method-generation policy* improves novel-task outcomes beyond storing and retrieving completed methods alone. | C18 | E08 |

The claim IDs above use the `RP001-Cxx` identifiers from `CLAIMS-AND-EVIDENCE.md`.

## 4. E00 — Six-Brain-Unit contract and loop conformance (H01)

**Setup.** Implement minimal interfaces for (BU1) method registry and retrieval, (BU2) task/object representation, (BU3) candidate design and scoring, (BU4) implementation, (BU5) independent validation, and (BU6) evidence/registry update. Use a small set of deterministic synthetic tasks with deliberate invalid inputs and implementation failures.

**Controls.** A hand-wired end-to-end script; a workflow omitting explicit artifact contracts. **Measures:** schema-conformance rate, trace completeness, reproducibility, unintended manual interventions, rollback correctness, and time to isolate a failed unit.

**Disconfirmation.** The proposed modular interfaces cannot complete the loop reproducibly without undocumented human fixes, or offer no operational benefit relative to a simpler orchestration baseline. Passing E00 establishes engineering feasibility, **not** method learning.

## 5. E01 — Global-to-multicenter CCC (H02)

### 5.1 Specification gate

Before generating data, publish: (i) CCC definition and valid outputs; (ii) whether multiple centers are mathematically meaningful; (iii) invariants under permutation, scale, missingness, and aggregation where applicable; (iv) center/cluster ground truth definition; (v) admissible overlap and inter-center relations. If these cannot be specified, run a **representation study** rather than claim algorithmic improvement.

### 5.2 Task families

- Single-center controls where splitting is an error.
- Separated multicenter synthetic data with known generative structure.
- Overlapping and unequal-density centers; varying center count and sample size.
- Missing-at-random and structured missingness, including deliberately adversarial missingness patterns.
- Noise, outliers, non-Euclidean metrics, and incompatible metric scales.

### 5.3 Candidate methods and controls

`M0`: global CCC; `M1`: tuned global CCC; `M2`: metric clustering → local CCC → relation-preserving integration; `M3`: a credible direct multicenter or decomposition baseline chosen from existing literature, if compatible with the formal CCC definition. Include an oracle-center diagnostic **only as an upper-bound analysis**, never as a deployable competitor.

### 5.4 Outcomes and falsification

**Primary:** CCC semantic validity and task-defined quality on held-out multicenter data. **Secondary:** center recovery (when ground truth exists), false-split rate on single-center data, missing-data robustness, stability under perturbation, runtime, memory, and sensitivity to hyperparameters. Use paired comparisons and report failure modes.

**Disconfirmation:** `M2` violates CCC invariants, produces spurious clusters, or fails to show a robust, cost-aware advantage over appropriately tuned baselines. A more attractive visualization alone does not count as success.

## 6. E02 — Pre-execution confidence and capability tension (H03)

**Dataset.** Historical `(method, task, context, outcome, cost)` records; held-out problems separated by time, task family, and distribution shift. Avoid data leakage from the same generated tasks into training and testing.

**Predictors.** (A) constant/base-rate predictor; (B) LLM or static heuristic ranker; (C) history-only model; (D) history plus structural-gap features; (E) history plus learned capability extension/tension features. A rank score becomes a probability only after calibration against observed outcomes.

**Measures.** Brier score, log loss, reliability plots/calibration error, selective risk at fixed coverage, top-k choice quality, decision regret, and inference cost. Report performance separately on in-distribution and shifted tasks. For uncertainty, assess interval coverage and detection of out-of-scope tasks.

**Disconfirmation:** adding tension features fails to improve held-out predictive or decision performance, or improves only by exploiting leakage, task identity, or unreported calibration changes. Do not infer universal monotonicity between tension and success.

## 7. E03 — Low-cost probing and sequential confidence evolution (H04)

**Treatments.** No probe; fixed probe suite; random budget-matched probes; a decision-value-guided policy selecting simulations, unit tests, synthetic perturbations, or small pilots.

**Fairness.** Count *all* probe, model, simulation, human-review, and final-execution costs against the same total budget. Prevent probes from seeing final holdout answers. Fix stopping criteria in advance.

**Primary outcome.** Accepted task solutions or net utility at matched total cost. **Secondary:** regret, time-to-rejection of bad candidates, calibration gain, and unnecessary probe frequency.

**Disconfirmation:** adaptive probes consume more resources than the downstream benefit they produce, or fail to improve decisions against budget-matched fixed/random probing. Information gain without decision improvement is not sufficient.

## 8. E04 — Case, path, and negative-evidence memory (H05–H06)

**Arms.** (A) no persistent memory; (B) solved-case memory; (C) reusable method/path contracts with applicability conditions; (D) C plus rejected attempts, residuals, and failure boundaries. Keep base model, tools, retrieval budget, and evaluation tasks fixed.

**Task protocol.** Teach the system a decomposition path on source tasks; evaluate on new datasets, altered constraints, and unrelated-looking tasks where the same structural strategy may or may not apply. Include adversarial tasks where path reuse is harmful.

**Measures.** Held-out acceptance rate, transfer lift, repeated failure rate, search steps, retrieval precision, time/cost, and negative-transfer frequency. **Disconfirmation:** path memory does not beat case-only memory, or negative evidence merely suppresses productive exploration. The strongest evidence of method learning is successful reuse under new conditions *without re-supplying the original human hint*.

## 9. E05 — Method consolidation and pruning (H07)

**Compare:** append-all registry, duplicate merging, provenance-aware consolidation, and constrained pruning. Grow each registry through the same chronological stream of method deltas; do not tune using the final evaluation set.

**Measures:** method retrieval precision/recall, retained coverage, downstream task success, index latency, storage, maintenance effort, and ability to recover superseded methods. **Disconfirmation:** consolidation removes rare but valuable methods, increases retrieval errors, or fails to reduce maintenance burden. Preserve provenance and reversible retirement; do not silently delete failed evidence.

## 10. E06 — Validator independence (H08)

**Design.** Deliberately include incorrect but plausible candidate implementations. Compare (A) candidate-adjustable acceptance tests, (B) independently frozen specification and holdout tests, and (C) independently governed validator updates with audit trails. Track whether an agent can make a method pass by weakening its tests.

**Measures:** false-accept rate, invariant violations, hidden-test pass rate, detection latency, and cost. **Disconfirmation:** independent validation provides no measurable protection under a realistic error model, or its cost dominates without risk reduction. Validator changes require separate review and versioning.

## 11. E07 — Human-guided versus bounded autonomy (H09)

**Scope.** Start with reversible, low-stakes simulated workflows; do not interpret this experiment as authorization for unrestricted real-world autonomy.

**Arms:** human review at every step; fixed-rate review; risk- and uncertainty-gated escalation with explicit human stop/override. **Measures:** unsafe acceptance, missed escalation, human review load, completion time, recoverability, and task success. Define non-negotiable safety thresholds before testing.

**Disconfirmation:** risk-gated autonomy misses consequential escalations, fails to preserve bounded safety, or reduces review effort only by concealing uncertainty. Human cost is a legitimate optimization term, not a license to force oversight out of high-risk workflows.

## 12. E08 — Cross-domain, directional, and meta-method transfer (H10–H11)

**Domains.** Select at least three structurally distinct, explicitly specified families (for example, CCC decomposition, scheduling, and constrained search). Establish compatible task and method representations without pretending the domains share identical semantics.

**Comparisons.** Domain-specific single-step selection; nearest-method retrieval; static composition templates; directional tension-guided multi-step planning; and a learned meta-method policy that proposes search, decomposition, probing, or graph deltas.

**Directional test.** Estimate `A → B` and `B → A` separately. Compare direct transfer with `A → intermediate B → target C` at equal budgets. Test whether predicted useful intermediate paths improve observed transfer rather than merely adding steps.

**Measures:** held-out success, number of valid method deltas, adaptation cost, transfer asymmetry, negative transfer, and performance on novel task families. **Disconfirmation:** learned transfer guidance does not outperform simple retrieval/templates; intermediate steps do not justify their cost; meta-method gains disappear when source-specific hints are removed.

## 13. Proposed preregistration and acceptance rubric

For each experiment, record *before execution*:

1. Formal task and acceptance specification; immutable holdout and exclusions.
2. Dataset generation/provenance, missingness mechanisms, and train/calibration/test split.
3. Methods, versions, hyperparameter search spaces, and allowed tool access.
4. Compute, human, probe, and implementation budgets; timeouts and stopping rules.
5. One primary endpoint and a smallest practically meaningful improvement.
6. Statistical analysis plan: paired contrasts, intervals, multiplicity handling, and seed count.
7. Failure and safety gates; rules for handling incomplete or invalid runs.
8. Artifact hashes, executable environment, logs, and validator version.

**Illustrative decision rubric (must be fixed per study):**

- **Engineering pass:** conforms to interfaces and independent task tests.
- **Evidence of local improvement:** beats the relevant baseline on a preregistered primary metric with a meaningful effect and acceptable cost.
- **Evidence of reusable method learning:** retains the improvement on independent transfer tasks without repeated task-specific human instructions.
- **Evidence of meta-method learning:** improves method discovery or adaptation on held-out task families beyond direct method retrieval.
- **No claim of generality:** unless broad task coverage and replication support it.

A null or negative result is an important research output and must be recorded in the Relay chain.

## 14. Minimal execution roadmap

**Phase 0 — Formalization:** define CCC and data/validator contracts; implement E00.  
**Phase 1 — Local method delta:** run E01 and identify whether structural composition truly helps.  
**Phase 2 — Confidence and probes:** collect execution histories; run E02 and E03.  
**Phase 3 — Learning versus solving:** run E04 and E05 with held-out transfer.  
**Phase 4 — Governance and cross-domain relay:** run E06–E08 once prior interfaces and evidence quality are adequate.

Do not promote an exploratory method to a stable registry entry based solely on one successful CCC demonstration. Publish method contracts, failure boundaries, and independent transfer evidence alongside promotion decisions.

## 15. Evidence record template

```yaml
experiment_id: E01
hypothesis_ids: [H02]
claim_ids: [RP001-C04, RP001-C05]
status: planned  # planned | running | completed | inconclusive | invalidated
specification_version: TBD
dataset_version: TBD
method_versions: []
validator_version: TBD
preregistered_primary_metric: TBD
minimum_meaningful_effect: TBD
budget_and_stopping_rule: TBD
random_seeds: []
artifact_hashes: []
results: null
confidence_interval: null
failure_modes: []
limitations: []
conclusion: not_yet_evaluated
supersedes: []
```

## 16. Open residuals and relay opportunities

- **R01 — CCC semantics:** what mathematical object is CCC, and when is multicenter decomposition meaningful?
- **R02 — Gap diagnosis:** how can the system distinguish a visualization request from a data-structure mismatch?
- **R03 — Tension representation:** scalar, vector, graph, or learned directional field—and how to compare them fairly?
- **R04 — Probe reliability:** when do cheap simulations predict full deployment, and when do they mislead?
- **R05 — Selection bias:** how can the registry learn from candidates that were never executed?
- **R06 — Transfer validity:** which invariants and applicability conditions must be preserved across domains?
- **R07 — Validator governance:** who authorizes changes to acceptance criteria and how is independence maintained?
- **R08 — Method identity:** when is a composition a genuinely reusable new method versus a task-specific pipeline?
- **R09 — Registry scaling:** how can method graphs grow without duplicate explosion or destructive pruning?
- **R10 — Human autonomy boundary:** which task classes permit automatic method promotion, and which require oversight?

Each residual can seed a later append-only Relay Piece. Any claim correction should reference its original ID and preserve the historical evidence record.

## 17. Related files and research interfaces

- `../RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer.md` — central argument.
- `../examples/EX-001-Six-Brain-Unit-Method-Learning-Loop.md` — functional architecture and dual loops.
- `../examples/EX-002-Global-to-Multi-Center-CCC.md` — conceptual structural-delta case.
- `../examples/EX-003-Pre-Confidence-and-Low-Cost-Probing.md` — confidence, tension, and active probes.
- `CLAIMS-AND-EVIDENCE.md` — authoritative RP-001 claim IDs and current evidence status.
- `OPEN-RESIDUALS-AND-RELAY.md` — planned Relay handoff register.

**Adjacent conceptual interfaces:** SIF (functional organization), CDE (method-graph deltas), OCSRE/WE (object and data representations), UTN (calling paths), and UIERU/Relay (transfer and evolution). These are proposed connections, not experimentally demonstrated integrations.

---

**Research integrity statement:** This document proposes falsifiable studies. It reports no executed experiments, empirical success rates, calibrated confidence estimates, or validated CCC algorithm improvements. Subsequent evidence must be versioned, attributable, and open to correction.
