# TESTABLE HYPOTHESES — RP-004

*From Calling Path Intelligence to Evidence-Governed Recursive Method Growth*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Proposed experimental protocol; comparative experiments pending

## 1. Purpose and scope

This document operationalizes H1–H6 from the [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md) and connects them to C01–C10 in [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md). It distinguishes feasibility demonstrations from comparative evidence and persistent method learning from one-time solution repair.

The research objective is not to establish that every task benefits from a relay. It is to discover the conditions under which a particular method-generation, repair, packaging or organizational mechanism has comparative advantage, and to retain counterexamples when it does not.

## 2. Common experimental contract

Each trial begins with a versioned task, input distribution, explicit constraints, resource budget, permitted method library and acceptance oracle. The experimental unit is a task instance or, for cumulative learning, an entire ordered task stream. Use paired tasks and matched starting resources across arms. Record model versions, prompts, seeds where supported, tool permissions, timeouts, and all artifacts needed to reproduce observable outcomes.

Separate development tasks, validation tasks for selecting policies, and a frozen held-out test set. Split by task family or structural template where possible, not merely random instances of the same template. Do not expose held-out oracle outputs to proposal units. Freeze learned policies before evaluation unless the protocol explicitly measures online adaptation; in that case, evaluate on subsequent unseen tasks and reset state between arms.

Count all proposal tokens, tool calls, execution, validation, relay conversion, storage and maintenance costs. Report these separately rather than assuming that one token is equivalent to one solver operation. Use identical caps and compare quality-cost frontiers. A timeout, abstention, or unresolved residual is an outcome, not a discarded sample.

## 3. Primary hypotheses and decision rules

| ID | Claim links | Primary endpoint | Strong comparator |
|---|---|---|---|
| H1 | C03 | Validated proposal success at fixed budget | Independent portfolio and strongest single unit |
| H2 | C04 | Validated task success at fixed budget | Self-revision, counterexample-only, retrieval-first |
| H3 | C05, C09 | Validated repair success at fixed total budget | Flat regeneration and fixed local repair |
| H4 | C06, C09 | Cumulative cost per validated task | Conventional modular library and flat generation |
| H5 | C07, C08 | Validated success at fixed budget | Conventional hybrid and best homogeneous arm |
| H6 | C01, C02 | Held-out executable proposal success | Matched general proposal model |

All hypotheses are pending controlled comparative evaluation. For a pilot, a five-percentage-point absolute improvement in success or a ten-percent reduction in cumulative cost may serve as provisional practical-effect targets. These are design choices, not observed effects. Revise them using development data before freezing the confirmatory protocol. For H4 require success non-inferiority within a predeclared margin (provisionally two percentage points), and no critical governance violations. For other hypotheses, report cost and safety outcomes alongside the primary endpoint.

A positive result requires a confidence interval supporting improvement and the predeclared practical threshold according to the frozen analysis plan. A confidence interval excluding the target effect challenges the practical hypothesis in the tested domain; an interval spanning the target is inconclusive. Critical constraint violations block promotion regardless of average gains.

## 4. H1 — Calling Path and Imitation-Leap collaboration

**Hypothesis.** Structured exchange of transferable method structure, applicability conditions and residuals improves validated proposal success beyond independent generation and selection.

**Fixture:** [EX-001](../examples/EX-001-CoT-and-Imitation-Leap-Collaboration-Lab.md). Use contiguous partitioning and held-out related feasibility-search problems. Include tasks where transfer is inappropriate, such as negative workloads that invalidate the standard greedy feasibility test.

**Arms:** Calling Path only; Imitation-Leap only; independent portfolio; structured exchange; single-unit iterative repair. Match total generation and validation budgets, library access and available source examples. Ablate correspondence mapping and residual exchange separately.

**Measurements:** executable graph conformance, oracle-validated success, cost, transfer failures and useful structure exchanged. Compare the collaborative arm with each prespecified strong baseline; do not credit collaboration for a solution already produced independently.

**Falsification:** no reproducible practical gain beyond independent portfolio or single-unit repair, or a gain explained by extra resources. Preserve negative-transfer cases as applicability residuals.

## 5. H2 — LLM-first and IFL-following

**Hypothesis.** LLM-first proposal followed by structured independent falsification and localization improves validated task success or repair efficiency compared with less structured revision and conventional retrieval/search.

**Fixture:** [EX-002](../examples/EX-002-LLM-First-and-IFL-Following-Lab.md). Use weighted interval scheduling, altered objectives and constraint variants. Include naturally generated errors, not only injected faults.

**Arms:** first proposal only; self-revision; counterexample-only feedback; structured IFL; deterministic retrieval-first. Give comparable arms the same counterexamples and total budget; vary the structure of localization feedback rather than its availability alone.

**Measurements:** validated success, first-pass success, repair rounds, localization accuracy against known fault regions where available, regression failures and total cost. Log whether a corrected method is persisted and reused on later tasks.

**Falsification:** no practical gain over the strongest comparator, or gains disappear when oracle access and budget are matched. Retrieval-first may dominate familiar tasks; record this as a routing boundary rather than an architectural failure everywhere.

## 6. H3 — Adaptive Granularity Relay

**Hypothesis.** Residual-driven granularity selection improves repair outcomes on structurally heterogeneous failures after accounting for expansion, mapping, recomposition and global validation costs.

**Fixture:** [EX-003](../examples/EX-003-Cross-Granularity-Method-Repair-Lab.md). Begin with two-machine scheduling; extend to multi-machine constraints, local traps and coupled failures. Retain the six reported suboptimal cases as development residuals, not fresh held-out evidence.

**Arms:** flat regeneration; fixed single-job repair; fixed move-and-swap; adaptive granularity relay with escalation; exhaustive oracle for small instances. Match total cost caps. Include an oracle-localization diagnostic arm to separate localization error from repair-operator limitations.

**Measurements:** repair success, objective gap, affected region size, total candidate evaluations, conversion overhead, residual mapping completeness and global constraint failures. Test whether coarse signals actually guide the choice of finer representation.

**Falsification:** equal or worse outcomes at matched cost, repeated missed coupled constraints, or gains attributable solely to a stronger local operator. A positive result for fixed local search does not establish adaptive granularity intelligence.

## 7. H4 — Recursive Path–Node growth

**Hypothesis.** Evidence-governed packaging and reversible expansion reduce cumulative method reuse cost without unacceptable correctness or governance regressions.

**Fixture:** [EX-004](../examples/EX-004-Path-to-Node-Recursive-Growth-Lab.md). Start with lower/upper bound, range and count nodes; then use ordered task streams with repeated substructures, dependency revisions, injected defects and unrelated tasks.

**Arms:** flat generation; ordinary versioned function library; packaging without selective expansion; full SPEC-004-inspired packaging and expansion. All arms receive equivalent initial primitive capabilities and validation access. Charge the full cost of building, indexing and maintaining the library.

**Measurements:** cumulative cost per validated task, reuse frequency, graph size, expansion cost, stale-evidence detection, regression failures, archive growth and break-even task count. Verify recovery after restart and reproduce historical failures. Count tasks, not repeated calls within one task, as independent evaluation units where appropriate.

**Falsification:** maintenance overhead erases reuse savings, ordinary modular reuse performs equally well, or packaged abstractions conceal residuals and dependency failures. More registered nodes alone do not establish intelligent growth.

## 8. H5 — Open heterogeneous method evolution

**Hypothesis.** Source-neutral organization of heterogeneous units, with evidence-guided routing and revision, improves validated outcomes on mixed-mechanism tasks beyond the strongest conventional hybrid.

**Fixture:** [EX-005](../examples/EX-005-Non-Brain-and-Hybrid-Method-Evolution-Lab.md). Use greedy scheduling, lower-bound certification and budgeted subset-sum DP; vary workload magnitude and resource limits. Include cases where DP is too expensive and cases where a bound certifies the initial solution.

**Arms:** strongest homogeneous method; fixed conventional hybrid; heterogeneous portfolio; fixed evidence-guided relay; learned dispatcher with versioned method revision. Use the same available solvers and account for dispatch overhead. Preserve the two reported unresolved budget-limited cases as development residuals.

**Measurements:** validated success, objective gap, resource consumption, certificate coverage, abstention quality, routing regret relative to the best feasible available mechanism, and held-out benefit of persisted policy updates.

**Falsification:** no advantage over conventional hybrid routing, or learned organization overfits and fails to transfer. A scripted hybrid can establish feasibility, not autonomous evolution.

## 9. H6 — Specialized Calling Path proposal learning

**Hypothesis.** Training or adapting a proposal model using execution-grounded path artifacts improves held-out executable proposal quality at matched inference resources.

**Arms:** general model with ordinary prompting; same model with structured contract prompting; retrieval-augmented proposal; execution-grounded fine-tuned proposal model. Where feasible, match base model, training token budget and inference resources; report training cost separately. Compare against a fine-tuning control using equally sized non-execution-grounded data.

**Data:** observable graphs, executable artifacts, validation outcomes, counterexamples and revision records. Do not treat private neural reasoning as accessible ground truth. Deduplicate task templates and separate training from held-out task families.

**Measurements:** graph validity, executable success, transfer, calibration of declared uncertainty, repairability and total cost. Separate text fluency from actual method quality.

**Falsification:** no held-out gain over matched controls, gains limited to memorized templates, or improved textual plausibility without improved execution. Specialized training is deferred until functional separation has demonstrated value.

## 10. Cross-cutting auxiliary hypotheses

These identifiers extend rather than replace H1–H6.

| ID | Hypothesis | Test / disconfirming observation |
|---|---|---|
| AH1 | Relay selection itself is learnable (C08) | Persist a policy update and compare on unseen tasks against frozen routing; no transfer gain challenges the claim. |
| AH2 | Residual preservation improves safe reuse (C09) | Inject hidden residuals and stale evidence; compare detection and regression rates with and without preservation, including overhead. |
| AH3 | Observable method artifacts support functional self-model revision (C10, EXT-006) | In a separate SCI-CON study, test prediction of own failure and correction under controlled perturbations; no inference of subjective experience follows. |

AH3 is outside the current MVP. No behavioral benchmark here can establish phenomenal consciousness or personal continuity.

## 11. Analysis, replication and reporting

Use a development pilot (for example 30 paired tasks per family) to estimate variability, then determine confirmatory sample size from the smallest practically important effect and desired power. The pilot size is not a power calculation. Repeat stochastic arms with multiple independent seeds or runs; cluster uncertainty estimates by task or task stream. Use paired bootstrap intervals or suitable paired tests, and predeclare multiplicity control for confirmatory comparisons (for example Holm adjustment across the six primary hypotheses). Report effect sizes and intervals, not just p-values.

Record raw outcomes, failure classes, cost distributions, exact model and code versions, and exclusions with reasons. Keep unresolved residuals and historical counterexamples distinct. Report both successful and failed runs. Independent replication should use fresh seeds and preferably another implementation or task family.

```yaml
trial_record:
  hypothesis_id: H3
  task_id: heldout_task_001
  arm: adaptive_relay
  artifact_version: null
  budget_ref: frozen_budget_v1
  validated_success: null
  objective_gap: null
  cost_record_ref: null
  residual_refs: []
  evidence_refs: []
  status: planned
```

Null values denote unmeasured fields, not zero cost or failure. This is an illustrative record, not a completed experiment or validated schema.

## 12. MVP priority and current evidence boundary

First reproduce the deterministic fixtures and archive raw traces. Next implement minimal proposal and IFL interfaces and execute H1/H2 pilots. Then test H3 and H4 with controlled repair and task streams. Add heterogeneous routing for H5; defer H6 training until the earlier gates justify it. AH2 is a governance requirement throughout, while AH1 is an incremental research target.

The existing evidence registry reports EX-002: 200/200 revised scheduling cases; EX-003: 194/200 optimal after local repair; EX-004: 200/200 revised cases with 92 historical failures; EX-005: 198/200 optimal with two unresolved cases. EX-001 is a worked example. These are distinct fixture outcomes, not pooled success rates and not confirmation of H1–H6. No new experiments were run in preparing this protocol.

See [SPEC-001](../specs/SPEC-001-Calling-Path-Generation-Contract.md), [SPEC-002](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md), [SPEC-003](../specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md), and [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md) for interface obligations. Future residual and roadmap documents should preserve these hypothesis identifiers.

> Learn not only which method succeeds, but under which conditions, at what cost, and with which unresolved obligations it succeeds.
