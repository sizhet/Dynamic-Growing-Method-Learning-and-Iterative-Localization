# RP-001 — Claims and Evidence

**Relay Piece:** RP-001 — Bottom-Up Method Learning and Capability Transfer  
**Parent research:** Dynamic-Growing-Method-Learning-and-Iterative-Localization (DGML-IFL)  
**Document:** `research/CLAIMS-AND-EVIDENCE.md`  
**Version:** 0.1.0  
**Date:** 2026-11-20  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Exploratory research; the CCC example is conceptual, not an executed experiment.

## 1. Purpose and evidence discipline

This register separates (a) architectural proposals, (b) deductions from explicit assumptions, (c) analogies and plausible hypotheses, and (d) claims requiring empirical evidence. It does **not** equate a coherent design or a simulated illustration with verified method learning. Every claim has an identifier for later append-only corrections and Relay.

### Evidence-status vocabulary

| Code | Meaning | Permitted conclusion |
|---|---|---|
| D | Design proposition or definition | A specified architecture or convention, not an empirical result |
| A | Analytical argument, conditional on assumptions | A reasoned possibility, not demonstrated performance |
| C | Conceptual example or illustrative calculation | Explains a mechanism; does not validate it |
| H | Testable, presently unverified hypothesis | Requires controlled experiments |
| E | Empirically supported by a documented experiment | Only when data, code, protocol and results are available |
| X | External established background | Requires an appropriate independently checked reference before citation |

**Current evidence level:** No RP-001 claim is assigned `E`. The hypothetical CCC data, diagrams, scores, costs, and probabilities are not experimental measurements.

## 2. Claim registry

| ID | Claim | Status | Current support | Main validation gap |
|---|---|---|---|---|
| RP001-C01 | Six functional Brain Units can specify a modular method-learning workflow. | D | Explicit roles and contracts in EX-001 | Working interoperable implementation |
| RP001-C02 | Brain Units are functional roles, not one-to-one models or agents. | D | Architecture separates role from implementation | Interface and orchestration tests |
| RP001-C03 | Problem solving and method learning require distinguishable loops. | D/A | A solution may work once without transferring | Controlled transfer comparison |
| RP001-C04 | A structural gap may justify a change in computation graph rather than parameter tuning. | A/C | Global-to-multicenter CCC illustration in EX-002 | Formal CCC semantics and actual benchmark |
| RP001-C05 | Clustering followed by local CCC and relation-preserving integration is a plausible multicenter candidate. | H/C | Conceptual decomposition only | Correctness, stability and baseline comparison |
| RP001-C06 | Pre-execution confidence should be treated as an evolving, evidence-conditioned decision estimate. | D/A | Sequential search, simulation and pilot logic | Calibration and decision-utility evaluation |
| RP001-C07 | Capability extension and directional tension features may help predict transfer success. | H | Feature proposal in EX-003 | Out-of-distribution predictive tests |
| RP001-C08 | Low-cost probes can improve candidate selection relative to static scoring under some budgets. | H | Value-of-information rationale | Cost-aware randomized or paired benchmark |
| RP001-C09 | Recording reusable paths and applicability conditions can improve future task performance beyond storing outcomes alone. | H | Method-and-Path Registry design | Case-only versus path-aware ablation |
| RP001-C10 | Rejected attempts and residuals can improve subsequent search and reduce repeated failure. | H | Negative-evidence registry proposal | Failure-memory ablation |
| RP001-C11 | A method registry needs consolidation, versioning and pruning to remain useful as it grows. | D/H | Scalability and retrieval reasoning | Long-horizon retrieval/maintenance study |
| RP001-C12 | A validator must not be freely co-optimized with the candidate method it judges. | D/A | Risk of self-confirming acceptance | Independent holdout and governance tests |
| RP001-C13 | Human involvement can decrease within validated, bounded domains without removing oversight for high-risk cases. | D/H | Staged autonomy design | Safety, escalation and coverage metrics |
| RP001-C14 | OR, management science and other disciplines provide reusable methods for callable AI workflows. | A/X | Established categories of algorithms and decision tools | Concrete cross-domain integrations |
| RP001-C15 | Node, path and system-evolution intelligence are distinct useful levels of analysis. | D/A | Interface, orchestration and update distinctions | Operational definitions and ablations |
| RP001-C16 | Append-only Relay Pieces can preserve research deltas without rewriting the parent baseline. | D | Proposed documentation protocol | Usability and traceability review |
| RP001-C17 | A directional transfer field may reveal useful intermediate method-evolution paths. | H | Asymmetric-transfer reasoning | Multi-step transfer benchmark |
| RP001-C18 | The proposed DGML-IFL system can learn method-selection and method-generation strategies, not only new executable methods. | H | Meta-method concept | Held-out meta-learning evaluation |

## 3. Worked claim chain: CCC

**Initial input:** A SQL representation of objects, metrics, relationships and missingness. The example presumes this representation is adequate; that assumption is not itself tested.

**Initial method:** `Global-CCC(X)` produces a single global representation. Whether this is correct depends on a CCC specification that remains to be formalized.

**Observed feedback:** The user requests multiple centers rather than a single unified result. This is an *expressed requirement*, not proof that a cluster decomposition is the correct data-generating model.

**Localization:** Candidate explanations include visualization mismatch, incorrect granularity, unsuitable global aggregation, or genuinely multimodal data. These alternatives must be distinguished before selecting a remedy.

**Candidate delta:** `Cluster(X) -> LocalCCC(X_i) -> Integrate({CCC_i}, relations)`. The integration step must preserve the intended CCC semantics, not simply render multiple pies.

**Probe evidence to collect:** Synthetic known-center recovery; single-center false splitting; missing-data perturbation; cluster stability; invariants of CCC; comparison to direct multicenter and global baselines; runtime and resource cost.

**Learning criterion:** Passing a task-specific validator permits *solution acceptance*. Promoting the path to a reusable method requires stated applicability conditions and successful transfer to held-out tasks.

## 4. Claims about confidence: three different quantities

Do not conflate:

- `p_success(M,P | evidence)`: a calibrated estimate of meeting specified acceptance criteria;
- `u(M,P)`: uncertainty or coverage of that estimate, including distribution shift;
- `v(M,P)`: expected decision value after considering quality, risk and cost.

A heuristic ranking score is **not** automatically a probability. LLM self-reported percentages are not calibrated without independent testing. Capability tension may be a vector (structural, assumption, data, resource and governance gaps), and transfer can be asymmetric: `T(A -> B) != T(B -> A)`.

For probe action `a`, evaluate the *expected improvement in downstream decision quality* against its cost; information gain alone is not sufficient if it cannot change the decision. Record probe selection, outcome and stopping rules to avoid hindsight bias.

## 5. Minimum experiment-to-claim matrix

| Experiment | Claims | Comparison | Primary outcomes | Failure criterion |
|---|---|---|---|---|
| E01 — CCC structural change | C04, C05 | Global CCC; parameter-tuned CCC; alternative multicenter baseline | Semantic validity, center recovery, stability, cost | Multi-center pipeline fails invariants or offers no robust advantage |
| E02 — Confidence calibration | C06, C07 | Static heuristics; history-only scoring | Brier score, log loss, calibration error, ranking utility | No improvement on held-out shifted problems |
| E03 — Budgeted probing | C08 | No probes; random probes; fixed probes | Success at equal budget, regret, probe overhead | Added probes cost more than decision gains |
| E04 — Registry ablation | C03, C09, C10 | No memory; case-only; paths; paths + negative evidence | Held-out success, repeated errors, search cost | Path-aware memory fails to outperform controls |
| E05 — Method consolidation | C11 | Append-all registry | Retrieval precision, latency, maintenance cost | Pruning removes useful methods or increases failures |
| E06 — Validator independence | C12 | Mutable self-validator versus frozen holdout | False acceptance, specification violations | Independent checks reveal acceptance inflation |
| E07 — Bounded autonomy | C13 | Human-guided versus risk-gated autonomy | Escalation accuracy, safety incidents, cost | Unsafe automation or missed escalation |
| E08 — Cross-domain transfer | C14, C15, C17, C18 | Domain-specific workflows; single-step selection | Transfer performance, path reuse, meta-method gains | No generalization beyond source tasks |

All experiments should preregister task splits, metrics, thresholds, compute budgets and statistical uncertainty where feasible. Do not use test tasks to tune the method and then report them as independent transfer evidence.

## 6. External baseline and related-work families

These are **research comparison categories**, not claims of novelty or a verified bibliography:

- Operations research: mathematical programming, constraint programming, vehicle routing, scheduling, decomposition and heuristics.
- Decision analysis: Bayesian decision theory, expected value of information and sequential experimental design.
- Machine learning: meta-learning, transfer learning, active learning, calibration and distribution-shift evaluation.
- Software engineering: program synthesis, workflow orchestration, regression testing, contracts and versioned artifact registries.
- Agent systems: tool use, planning, memory, execution feedback and bounded autonomy.
- Organizational learning: knowledge management, standard operating procedures and case-based reasoning.

A formal related-work review must establish which mechanisms are established, which are adaptations and which are genuinely new. Avoid claiming that method composition, probing or method registries were invented here.

## 7. Evidence provenance and acceptance record

Every future empirical result should carry:

```yaml
claim_id: RP001-C05
experiment_id: E01
method_version: <immutable-version>
problem_spec_version: <immutable-version>
dataset_id: <dataset-and-split>
baseline_versions: []
validator_version: <independently-controlled-version>
protocol: <path-or-DOI>
code_commit: <hash>
run_date: <YYYY-MM-DD>
metrics: {}
uncertainty: {}
limitations: []
result: pending  # supported | mixed | contradicted | inconclusive
```

A result must not be marked `supported` solely because a demo renders successfully or a generated program passes tests written from the same unchecked assumptions.

## 8. Corrections, supersession and Relay

Maintain stable claim IDs. Future Relay Pieces may add new evidence, narrow a claim, or supersede it by recording `(claim_id, new_evidence, status_change, rationale, successor_piece)`. Preserve the original statement and its original evidence state for historical traceability. Correct factual errors explicitly rather than silently editing the research record.

### Priority residuals

1. Define CCC and its required invariants before making mathematical correctness claims.
2. Specify how missingness changes metric distance, clustering and CCC semantics.
3. Operationalize directional tension without confusing similarity with success probability.
4. Design cheap probes that predict full-run outcomes rather than merely fit synthetic examples.
5. Establish independent validator governance and test-set isolation.
6. Determine the minimum evidence required to promote a successful path to a reusable method.
7. Measure whether method-and-path memory improves transfer under equal resource budgets.

## 9. Related RP-001 files

- `../RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer.md` — main argument.
- `../examples/EX-001-Six-Brain-Unit-Method-Learning-Loop.md` — functional architecture and nested loops.
- `../examples/EX-002-Global-to-Multi-Center-CCC.md` — conceptual CCC method delta.
- `../examples/EX-003-Pre-Confidence-and-Low-Cost-Probing.md` — capability extension, tension and probing.
- `TESTABLE-HYPOTHESES.md` — planned detailed experimental hypotheses.
- `OPEN-RESIDUALS-AND-RELAY.md` — unresolved questions and handoff opportunities.

---

**Research integrity note:** This document is a claim ledger for an exploratory Relay Piece. It intentionally reports no experimental successes and makes no assertion that the DGML-IFL architecture, the CCC variant or its confidence models have already been empirically validated.
