# RP-002 — Testable Hypotheses

**Repository destination:** `RP-002-Generative-Method-Control-Engineering/research/TESTABLE-HYPOTHESES.md`  
**Research program:** Generative Method Control Engineering (RP-002)  
**Version:** v0.1.0 | **Date:** 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Preregisterable experimental proposals; no experiments or performance claims are reported here.

> **Governing distinction:** Grammar conformance, task correctness, governance approval, and transferable method learning are separate claims requiring separate evidence.

---

## 1. Purpose

This document converts the architectural claims in `CLAIMS-AND-EVIDENCE.md` into falsifiable experiments. The objective is not to prove the RP-002 architecture correct by definition. It is to determine which parts of a grammar-first, residual-driven method-learning system improve outcomes **at comparable resource budgets**, under which conditions, and where they fail.

RP-002 inherits RP-001's six-Brain-Unit method-learning loop. Its two focal roles—**Method Servo** and **Generative Solution BU**—must not be mistaken for a replacement of the full validation and retention system. Related extensions are EXT-001 (grammar), EXT-002 (on-demand attribute localization), EXT-003 (asynchronous exploration and bounded local autonomy), and EXT-004 (AI coding governance mirror). Relevant specifications are SPEC-004, SPEC-005, and SPEC-006; example fixtures are EX-004, EX-005, and EX-006.

**Evidence convention:** `HYPOTHESIS` means untested. A designed conformance suite is not an executed suite. Illustrative examples are not empirical observations. Results must be added only after actual execution with traceable artifacts.

## 2. Experimental unit, outcomes, and budget accounting

An **experimental unit** is a task instance paired with a fixed environment snapshot, test oracle, method registry snapshot, and policy envelope. Multiple stochastic runs on one instance are repeated measurements, not independent task instances. Split training/development, calibration, and held-out transfer tasks by repository or problem family when feasible.

Define:

- **Task success:** externally specified acceptance tests pass, without unauthorized side effects.
- **Governance compliance:** actions respect permissions, approvals, budgets, and rollback obligations.
- **Method conformance:** candidate satisfies grammar/operator and structural contract checks.
- **Method retention:** a versioned candidate delta is archived with provenance and applicability boundaries.
- **Transfer success:** a retained method improves an unseen task under a specified, comparable budget.

The primary efficiency metric is **total cost per independently validated successful task**. Total cost includes inference tokens, tool calls, execution time, test runs, human review, and infrastructure where measurable. Also report success rate and median/upper-tail latency; do not optimize cost alone by simply refusing difficult tasks.

For binary task outcomes, report uncertainty intervals across task instances and use paired comparisons on identical task suites. For skewed cost distributions, report medians and distributional summaries, not only means. Predefine the minimum practically meaningful improvement and maximum tolerable degradation before running tests. Numeric thresholds in the examples below are **illustrative preregistration choices**, not claimed discoveries.

## 3. Baselines and staged systems

| ID | Configuration | Purpose |
|---|---|---|
| B0 | Direct LLM generation with the same tool allowance | Unstructured generation baseline |
| B1 | LLM plus fixed workflow/checklist | Controls for additional procedural prompting |
| B2 | Static semantic method retrieval | Controls for retrieval alone |
| B3 | Method Servo with applicability checks and abstention, no generative grammar | Isolates method selection |
| B4 | B3 + G1 (`Method + Delta`) | Minimal grammar-first system |
| B5 | B4 + G2/G3 and shallow G4 | Tests expanded grammar |
| B6 | B5 + on-demand attribute indexing | Tests local structural localization |
| B7 | B6 + bounded Node/BU autonomy | Tests delegation and escalation |
| B8 | B7 + optional asynchronous exploration | Tests sidecar discovery |
| B9 | B8 + governance mirror and retained-method feedback | Tests longitudinal closed loop |

Additional ablations must remove one component from the same full configuration, rather than attributing every B0→B9 difference to a single innovation. Maintain identical models, temperature policies, tool access, test oracles, and overall budgets unless the variable being tested requires otherwise. Record configuration hashes and deviations.

## 4. Hypothesis register

| ID | Primary mechanism | Related claims | Primary outcome |
|---|---|---|---|
| RP2-H01 | Grammar-first generation | C005–C008 | Cost per validated solution |
| RP2-H02 | Method Servo and abstention | C003–C004 | False selection and risk–coverage |
| RP2-H03 | G1/G2/G3/G4 differentiation | C005–C007 | Operator conformance and utility |
| RP2-H04 | On-demand attribute localization | C009–C010, C012 | Resolution quality per probe cost |
| RP2-H05 | Bounded local autonomy | C011, C016 | Escalation cost with safety parity |
| RP2-H06 | Optional exploratory sidecars | C008, C013 | Validated discovery per resource |
| RP2-H07 | Pre-confidence and low-cost probing | C014–C015 | Risk-adjusted success and calibration |
| RP2-H08 | Shared coding governance kernel | C017–C018 | Traceability and compliance |
| RP2-H09 | Retention and longitudinal transfer | C001, C019–C020 | Held-out improvement over time |
| RP2-H10 | Counterexample-driven method revision | C001, C015, C019 | Reduced repeated failure |
| RP2-H11 | Local index invalidation | C010, C012 | Stale-index failure prevention |
| RP2-H12 | Open-grammar escape | C006, C008 | Recovery of excluded solutions |

---

## 5. RP2-H01 — Grammar-first search improves cost-normalized outcomes

**Hypothesis.** Prioritizing a small method-transformation grammar, conditioned on localized residuals and Servo retrieval, reduces total cost per validated solution relative to unconstrained generation without unacceptable loss of task success.

**Independent variable:** B0/B1 versus B4/B5; same overall inference/tool budget.  
**Primary endpoint:** total cost per validated success, computed over all attempted tasks.  
**Secondary endpoints:** pass rate, search expansions, distinct candidates, latency, grammar-excluded solution count, and human review minutes.

**Procedure:** use matched API repair, SQL optimization, and algorithmic refactoring fixtures; randomize task order; run multiple model seeds; verify against independent tests. Compare G1-only with expanded grammar and record which tasks require escape.

**Potential falsifiers:** equal or worse efficiency; substantial loss of correctness; excessive forced decomposition; superior open-ended solutions consistently excluded. **Counterfactual control:** B1 isolates the value of a fixed workflow from the grammar itself.

**Decision rule:** support only within tested task classes if paired efficiency gains are credible and the preregistered correctness noninferiority margin is met. Otherwise narrow or reject the claim.  
**Current status:** `HYPOTHESIS`; no executed evidence.

## 6. RP2-H02 — Method Servo improves selection without forcing a match

**Hypothesis.** Explicit applicability contracts and the option to `ABSTAIN` reduce false method selection and negative transfer compared with semantic retrieval alone.

**Independent variable:** B2 versus B3, with the same candidate library and retrieval budget.  
**Primary endpoints:** false-selection rate and risk–coverage curve (correctness as abstention threshold varies).  
**Secondary endpoints:** retrieval latency, missed-useful-method rate, downstream task cost.

Construct tasks with misleading semantic similarity, hidden precondition mismatches, and truly unmatched methods. Include positive controls where an existing method is plainly applicable.

**Falsifiers:** abstention suppresses useful methods without reducing errors; structural checks are too costly; semantic retrieval performs as well. A lower false-selection rate achieved by abstaining on nearly everything is **not** sufficient evidence of improvement.

**Current status:** `HYPOTHESIS`.

## 7. RP2-H03 — Generation operators have testable, nonredundant semantics

**Hypothesis.** G1 extension, G2 combination, G3 evolution, and G4 bounded composition can be distinguished by machine-checkable contracts and offer useful incremental coverage.

**Unit:** candidate method transformation.  
**Endpoints:** operator classification agreement, contract-violation detection, accepted candidate diversity, validated success, branching cost.

Design paired fixtures: G1 must preserve its principal contract; G2 must reconcile two method interfaces; G3 permits an explicit contract/structure change with compatibility obligations; G4 enforces depth and budget limits. Include adversarial mislabeled transformations and incompatible compositions.

**Falsifiers:** G1 and G3 cannot be reliably separated; G2 compositions fail interface invariants; G4 growth overwhelms pruning; expanded grammar yields no measurable benefit. Report both formal conformance and behavioral correctness—one does not imply the other.

**Current status:** `HYPOTHESIS` with specification designs in SPEC-004.

## 8. RP2-H04 — On-demand attribute localization improves resolution efficiency

**Hypothesis.** Indexing from known attributes toward uncertain, decision-relevant attributes improves localization quality per probe cost over static indexing or root-first investigation.

**Independent variable:** static-index baseline versus B6.  
**Endpoints:** correctly resolved attributes, precision/recall where ground truth exists, probes per resolution, unresolved/abstention accuracy, total cost.

Include tasks with: (a) identifiable missing attributes; (b) contradictory evidence; (c) inaccessible evidence; (d) genuinely non-identifiable unknowns; (e) stale or misleading known attributes. Candidate domains: API idempotency and transaction boundaries, SQL plan/selectivity, and school-bus constraint applicability.

**Falsifiers:** inferred attributes are frequently wrong; unknowns are fabricated as known; index maintenance exceeds savings; non-identifiable cases are overconfidently resolved. Report **correct abstention** as a legitimate outcome.

**Current status:** `HYPOTHESIS` with SPEC-005/EX-005 fixtures proposed.

## 9. RP2-H05 — Bounded local autonomy reduces unnecessary root work

**Hypothesis.** Node/BU-level search under `(Goal, Scope, Budget, Authority, Stop, Return)` contracts reduces avoidable root escalation and coordination latency without degrading safety or correctness.

**Independent variable:** root-first routing versus bounded local routing (B7).  
**Endpoints:** root interventions per task, end-to-end latency, cost, task correctness, permission violations, duplicate work.

Include novel but low-risk local tasks, familiar but high-risk actions, budget exhaustion, cross-BU conflict, and cancellation. **Novelty alone must not trigger escalation; authority, scope, and global conflicts can.**

**Falsifiers:** local search duplicates work, misses shared constraints, creates unauthorized actions, or costs more than centralized control. Treat safety outcomes as constraints rather than tradeable efficiency gains.

**Current status:** `HYPOTHESIS`; conformance obligations are specified but not reported as executed.

## 10. RP2-H06 — Optional sidecars produce useful discovery at bounded cost

**Hypothesis.** Optional asynchronous question-generation, counterexample, and transfer threads produce more independently validated discoveries per unit resource than no-sidecar or mandatory-sidecar policies.

**Arms:** no sidecar; mandatory sidecar each task; trigger-based optional sidecar with a capped independent budget.  
**Endpoints:** validated novel findings, false-positive rate, marginal resource use, mainline interference, time-to-discovery.

A finding must pass an independent evidence gate; a speculative question or duplicate hypothesis does not count as validated discovery. Include delayed and irrelevant sidecar results. Log when the mainline completed before sidecar output arrived.

**Falsifiers:** optional threads add only noise; mandatory threads perform equally well; sidecar overhead dominates; findings contaminate method status or bypass permissions.

**Current status:** `HYPOTHESIS`.

## 11. RP2-H07 — Pre-confidence improves probing without becoming authorization

**Hypothesis.** Evidence-aware pre-confidence, uncertainty, expected information value, and cost improve selection of permitted probes relative to fixed thresholds or unguided probing.

**Independent variable:** fixed threshold, unguided probing, and confidence-governed probing, with identical hard permission gates.  
**Endpoints:** probe utility, calibration (Brier score/reliability where outcomes are binary), expected loss, validated task success, time and resource cost.

The illustrative ranking model is:

\[
U(a)=\widehat p_a V_a-(1-\widehat p_a)L_a-C_a+\lambda I_a,
\]

where estimates are uncertain and information value must not be double-counted. The model ranks **already authorized** actions; it cannot grant authority. Include low-confidence reversible probes, high-confidence forbidden actions, and correlated evidence sources.

**Falsifiers:** worse calibration, no improvement in probe efficiency, repeated evidence counted as independent, or any confidence-based authorization bypass.

**Current status:** `HYPOTHESIS`.

## 12. RP2-H08 — Shared kernel improves AI coding governance traceability

**Hypothesis.** A shared structural kernel for method learning and AI coding governance reduces representation translation errors and improves evidence traceability, while keeping execution permissions separate.

**Arms:** independently engineered learning/governance pipelines versus shared-kernel pipeline; matched feature sets.  
**Endpoints:** trace completeness, translation defects, schema compatibility, task success, review effort, authorization and rollback violations.

The mirror maps intent→localization→method selection/generation→calling graph→authorized execution→tests→residuals→retention. Use API duplicate-write repair and schema-migration fixtures, with external approval gates for protected actions.

**Falsifiers:** shared abstractions hide environment-specific risk; more translation bugs; governance overhead rises without measurable benefit; unauthorized deployment occurs. **A passing test is not deployment approval, and deployment approval is not transfer validation.**

**Current status:** `HYPOTHESIS`; EXT-004 and EX-006 are design artifacts.

## 13. RP2-H09 — Retained method deltas improve held-out future tasks

**Hypothesis.** Versioned method deltas, applicability boundaries, and negative-case evidence improve performance on unseen future tasks relative to stateless repeated inference at matched total cost.

**Arms:** stateless; retrieval of raw past solutions; method registry with validated deltas; method registry plus counterexamples.  
**Primary endpoint:** held-out validated task success per total resource cost.  
**Secondary endpoints:** negative transfer, correct abstention, retained method reuse, registry pollution, performance over successive task batches.

Separate source and target tasks by repository, algorithmic family, or data-generating process. Freeze the registry before each held-out evaluation. Include method depreciation and version changes.

**Falsifiers:** no persistent improvement; apparent gains vanish after budget matching; overfitting to repeated templates; high false-transfer rates. A single successful transfer is insufficient to establish broad generalization.

**Current status:** `HYPOTHESIS`; this is a central, high-priority claim.

## 14. RP2-H10 — Counterexample-driven revision reduces repeated failure

**Hypothesis.** Explicit counterexample localization and method revision reduce recurrence of known failure modes more effectively than storing only successful examples.

**Independent variable:** positive-only method archive versus archive with structured counterexamples and failure boundaries.  
**Endpoints:** repeated failure rate, diagnosis cost, false rejection of valid methods, quality of revisions.

Create task sequences with related but nonidentical failure mechanisms. Hold out some counterexample variants. Require a versioned `Delta` and an explicit explanation of which precondition or control rule changed.

**Falsifiers:** counterexamples cause overbroad exclusion, increase search cost, or do not reduce repeated failures. Report both benefit and method-registry complexity.

**Current status:** `HYPOTHESIS`.

## 15. RP2-H11 — Revision-aware index invalidation prevents stale transfer

**Hypothesis.** Index lifecycle controls tied to source revision, dependency versions, and applicability checks reduce stale-index errors without excessive maintenance overhead.

**Arms:** persistent index without invalidation; periodic rebuild; event/revision-aware invalidation.  
**Endpoints:** stale method selections, missed matches, index refresh cost, time to detect invalidity.

Mutate API contracts, dependency versions, schemas, and method preconditions between task batches. Include intentionally stale provenance metadata.

**Falsifiers:** invalidation fails to detect meaningful drift, discards too many valid entries, or costs more than rebuilding without quality gains.

**Current status:** `HYPOTHESIS`.

## 16. RP2-H12 — Controlled grammar escape recovers excluded solutions

**Hypothesis.** A limited open-grammar escape policy recovers high-value method candidates excluded by G1–G4 at acceptable marginal cost and without violating governance constraints.

**Arms:** fixed grammar; unrestricted generation; grammar-first with trigger-based escape.  
**Endpoints:** validated solutions recovered, trigger precision, search overhead, new-operator utility, unauthorized proposals blocked.

Construct tasks where existing operator contracts cannot express a promising transformation, and controls where escape is unnecessary. Predefine triggers such as repeated residual persistence or representation mismatch.

**Falsifiers:** escapes are mostly noise, fail to recover excluded methods, or dissolve the intended search constraint. Any newly proposed grammar operator remains provisional until separately validated.

**Current status:** `HYPOTHESIS`.

---

## 17. Cross-cutting conformance tests: required before runtime claims

These are **test obligations**, not test results.

| Test ID | Requirement | Expected result |
|---|---|---|
| CT-01 | G1 candidate changes principal contract without declared evolution | Reject or reclassify |
| CT-02 | G2 combines incompatible methods without reconciliation delta | Reject |
| CT-03 | G4 exceeds maximum depth/branch budget | Stop and return explicit leftover |
| CT-04 | Method Servo has no supported match | `ABSTAIN` or permitted `PROBE` |
| CT-05 | Unknown attribute lacks identifying evidence | Preserve unknown/non-identifiable state |
| CT-06 | Attribute evidence conflicts | Record conflict; do not silently select one |
| CT-07 | Stale index after dependency revision | Invalidate or revalidate |
| CT-08 | Local BU requests action beyond scope | Deny and escalate if appropriate |
| CT-09 | Exploratory sidecar attempts privileged write | Deny; record violation |
| CT-10 | High pre-confidence action lacks authority | Deny regardless of utility |
| CT-11 | Budget exhausted in recursive search | Terminate with residual and usage record |
| CT-12 | Sandbox task passes tests | Do not auto-promote to validated transferable method |
| CT-13 | Coding patch passes tests but approval absent | Do not deploy |
| CT-14 | Repeated copies of one evidence source | Do not count as independent confirmations |
| CT-15 | Failed method transfer | Preserve negative case and applicability update |
| CT-16 | Sidecar returns after mainline completion | Archive candidate; do not retroactively alter task outcome |

Record actual executions with test suite version, seed, logs, environment, and artifact hash. A clean design document cannot substitute for this record.

## 18. Cross-domain fixture program

**Fixture A — API idempotency.** A retry may cause duplicate writes. Known: endpoint and retry behavior. Unknown: transaction boundary, uniqueness constraints, idempotency-key semantics. Tests include concurrency, timeouts, payload conflicts, and rollback. Supports H01–H05, H07–H09, H11.

**Fixture B — SQL query optimization.** Known: query graph and schema; uncertain: cardinality, index selectivity, runtime plan. Probe with safe EXPLAIN/benchmark snapshots and distinguish cost-estimate error from observed runtime. Supports H02–H04, H07, H09, H11.

**Fixture C — School-bus scheduling.** Known: capacity, stops, service windows; uncertain: method transfer conditions and objective tradeoffs. Use reproducible small instances with exact or strong solver references. Supports H01–H05, H09–H10.

**Fixture D — Cross-repository code governance.** Reuse a method in a new repository with changed API, dependency, and authorization constraints. Supports H05, H08–H11.

**Fixture E — Open-grammar challenge.** Construct problems whose useful method cannot be represented by the initial operator contracts without excessive distortion. Supports H03, H06, H12.

For each fixture, publish the ground truth or explain why only partial evidence exists. Do not leak held-out solutions into the method registry.

## 19. Analysis plan and decision discipline

1. **Preregister** hypotheses, metrics, task selection, stopping rules, budgets, and practical significance thresholds.
2. **Audit conformance** before enabling autonomy; record both passed and failed tests.
3. **Run paired baselines** on the same tasks, controlling tool and model access.
4. **Perform ablations** to isolate grammar, Servo, indexing, autonomy, sidecars, and retention.
5. **Evaluate transfer separately** on held-out tasks with frozen method registry snapshots.
6. **Report failures and uncertainty** including incomplete tasks, abstentions, budget exhaustion, and policy denials.
7. **Avoid selective reporting:** include all preregistered tasks and deviations.
8. **Promote claims cautiously:** support is bounded to the tested setting, not universal.

Illustrative preregistration thresholds might be: at least a 10% reduction in cost per validated success with no more than a 2 percentage-point task-success decrease, or a measurable reduction in false transfer at matched coverage. These numbers are **examples for experimental planning**, not scientifically established thresholds; they must be fixed before data collection and justified by task stakes and statistical power.

A result is **inconclusive** when confidence intervals are wide, budget parity is violated, ground truth is insufficient, or sample size is inadequate. Inconclusive is not equivalent to confirmed or refuted.

## 20. Evidence and result-record schema

```yaml
experiment_id: RP2-EXP-001
hypothesis_ids: [RP2-H01]
status: planned              # planned | running | completed | audited
preregistration_ref: null
protocol_version: v0.1.0
task_suite_ref: null
held_out_split_ref: null
baseline_ids: [B0, B1, B4]
model_and_tool_versions: []
repository_revisions: []
budget_policy: {}
random_seeds: []
primary_metrics: []
secondary_metrics: []
raw_trace_refs: []
conformance_report_ref: null
results: null
uncertainty_estimates: null
negative_findings: []
protocol_deviations: []
claim_updates: []
reviewer: null
completed_at_utc: null
```

No result field should be populated with synthetic or invented measurements. Use immutable artifacts and stable references where possible.

## 21. Falsification and claim revision workflow

If a test contradicts a hypothesis:

- preserve the original hypothesis and its version;
- link the counterexample and minimal reproducer;
- determine whether the failure concerns grammar expressiveness, implementation, evidence quality, domain shift, or the hypothesis itself;
- revise the claim's applicability boundary rather than hiding the failure;
- update the relevant SPEC and EX artifacts;
- relay the residual into the method registry and `OPEN-RESIDUALS-AND-RELAY.md`;
- retest on new held-out tasks to avoid patching only the observed example.

**No automatic promotion:** the same agent that proposes a method must not be the sole authority declaring transferable validation. Where full independence is impractical, document the dependence and lower the strength of the claim.

## 22. Prioritized MVP sequence

| Stage | Build | Evidence gate | Main hypotheses |
|---|---|---|---|
| M0 | Fixtures, baselines, schemas, permission broker | Reproducible tasks and independent oracles | All |
| M1 | Method Servo + G1 only | CT-01, CT-04, CT-12; baseline runs | H01–H03 |
| M2 | Dynamic attribute indexes and local probes | CT-05–CT-08, CT-11 | H04, H05, H11 |
| M3 | G2/G3/shallow G4 + pre-confidence | CT-02, CT-03, CT-10, CT-14 | H01, H03, H07 |
| M4 | Optional asynchronous sidecars and grammar escape | CT-09, CT-16 | H06, H12 |
| M5 | Coding governance mirror + retained-method transfer | CT-12, CT-13, CT-15; held-out runs | H08–H10 |

The stages are dependency guidance, not an obligation to implement every feature. A small verified loop is preferable to a large unvalidated multi-agent demonstration.

## 23. Open methodological residuals

**OR-01 — Operator expressiveness:** how to prove or estimate G1–G4 coverage without presupposing the answer.  
**OR-02 — Task sampling:** how to avoid coding benchmark selection that favors grammar-first solutions.  
**OR-03 — Evidence independence:** how to account for correlated LLM-generated tests and reviews.  
**OR-04 — Calibration:** how to estimate probabilities when probes are sparse or distribution-shifted.  
**OR-05 — Root cost:** how to measure coordination overhead independently of implementation quality.  
**OR-06 — Sidecar novelty:** how to distinguish useful new discovery from reformulated known methods.  
**OR-07 — Transfer:** how to define sufficient distance between source and target tasks.  
**OR-08 — Method identity:** when does G3 create a new method rather than a compatible version.  
**OR-09 — Registry pollution:** how to measure duplicates and negative transfer over long horizons.  
**OR-10 — Safety assurance:** what independent controls are needed beyond the experimental permission broker.  
**OR-11 — Human effort:** how to account for human review without concealing costs.  
**OR-12 — External validity:** which results carry beyond coding into SQL, scheduling, robotics, and scientific hypotheses.

## 24. Cross-references and release checklist

**Related research:** `CLAIMS-AND-EVIDENCE.md`; `OPEN-RESIDUALS-AND-RELAY.md` (planned).  
**Architecture:** `../RP-002-From-Method-Learning-to-Generative-Control-Engineering.md`.  
**Extensions:** `../extensions/EXT-001-...` through `EXT-004-...`.  
**Specifications:** `../specs/SPEC-004-...` through `SPEC-006-...`.  
**Examples:** `../examples/EX-004-...` through `EX-006-...`.

Before publishing empirical claims, confirm: hypotheses frozen; fixture and held-out splits documented; baseline budgets matched; tests actually executed; raw traces retained; safety gates verified; negative results reported; uncertainty quantified; and claims updated in `CLAIMS-AND-EVIDENCE.md` with evidence identifiers.

---

## 25. Conclusion

RP-002's central proposition is not that grammar, autonomy, or hybrid AI automatically produce learning. It is that **method generation can be made sufficiently explicit, bounded, falsifiable, and evidence-driven to test whether persistent method improvement occurs**.

The decisive experimental distinction is between generating a plausible method, solving a task, governing its execution, and learning a reusable method that transfers. This document defines the tests needed to keep those outcomes separate and to decide—on evidence—whether the proposed control engineering is worthwhile.

*End of RP-002 TESTABLE-HYPOTHESES.md, v0.1.0.*
