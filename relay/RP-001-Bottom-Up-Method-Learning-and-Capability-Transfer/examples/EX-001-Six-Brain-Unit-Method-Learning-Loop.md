# EX-001 — Six-Brain-Unit Method-Learning Loop

**Relay Piece:** RP-001 — Bottom-Up Method Learning and Capability Transfer  
**Parent research:** Dynamic-Growing-Method-Learning-and-Iterative-Localization (DGML-IFL)  
**Type:** Engineering thought experiment / reference workflow  
**Status:** Conceptual design; not experimentally validated  
**Version:** 0.1.0  
**Date:** 2026-11-20  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## 1. Purpose and Scope

This example specifies a minimal, modular **six-Brain-Unit (BU)** workflow for generating, implementing, evaluating, and retaining problem-solving methods. It makes the DGML-IFL research program concrete without claiming that the proposed architecture has been implemented or validated. The primary output is an auditable *method-and-path record*, not merely a successful answer.

A **Brain Unit** denotes a functional role with an explicit interface. It is not necessarily a separate model, process, or neural module. One LLM may support several BUs; a single BU may combine LLMs, SQL, structural-intelligence (SI) algorithms, solvers, human judgment, and deterministic software.

---

![Six-Brain-Unit Learning Loop](../figures/Fig-001-Six-Brain-Unit-Learning-Loop.png)

---

![Node–Path–System Intelligence](../figures/Fig-004-Node-Path-System-Intelligence.png)

---

## 2. Six Brain Units and Their Contracts

| Unit | Responsibility | Minimal inputs | Minimal outputs | Failure / uncertainty |
|---|---|---|---|---|
| **BU-1 — Method Registry & Response** | Express, index, retrieve, version, and serve known methods and paths | Task signature; context; evidence filters | Ranked method records, API contracts, applicability boundaries | No applicable method; stale or conflicting evidence |
| **BU-2 — Object Slicing & Granularity** | Represent the problem as objects, metrics, relations, missingness, and constraints | Raw problem and observations | Typed object/metric schema, quality report, assumptions | Inadequate representation; unknown metric semantics |
| **BU-3 — Solution Design & Selection** | Localize gaps, retrieve candidates, propose adaptations/compositions, score and plan | BU-2 representation; BU-1 candidates; budgets | Candidate plans, predicted fit/risk/cost, probe proposals | Uncalibrated confidence; unresolved structural gap |
| **BU-4 — Implementation & Execution** | Implement selected plan, including bounded repairs of small gaps | Selected plan, tool permissions, execution specification | Code/artifacts, execution traces, costs, exceptions | Runtime failures; scope or resource violations |
| **BU-5 — Independent Validation** | Check correctness, constraints, robustness, and acceptance criteria | Frozen specification; outputs; traces; baselines | Accept/reject/conditional result with evidence | Inconclusive test; specification or validator defect |
| **BU-6 — Learning & Consolidation** | Extract deltas, residuals, reusable rules, method paths, and transfer boundaries | Validation evidence; plan; trace; outcome | Candidate method update, case record, negative evidence, registry proposal | Overgeneralization; duplicate method; insufficient evidence |

**Contract rule:** each BU must expose provenance, version, declared assumptions, and uncertainty. A BU may ask for upstream revision instead of silently guessing.

## 3. Two Nested Loops

### 3.1 Inner loop: problem solving

```text
Task / user constraints
        |
        v
BU-2 Object representation ----> BU-1 Method retrieval
        |                              |
        +------------+-----------------+
                     v
           BU-3 Localization
           Gap -> Candidates -> Scoring
                     |
              cheap probes (optional)
                     |
                     v
             BU-4 Execution
                     |
                     v
             BU-5 Validation
                 /       \
          reject         accept / conditional
             |                  |
             +--> BU-3         v
                        deliver solution
```

A rejection returns a *reasoned residual* (e.g., invalid metric, broken assumption, failed constraint), not merely a Boolean. An accepted solution is a task-level result; it does **not** yet establish a generalizable learned method.

### 3.2 Outer loop: method learning

```text
Validated execution + rejected attempts
                 |
                 v
        BU-6 Delta extraction
                 |
                 v
   Abstraction + applicability conditions
                 |
                 v
   Transfer tests + duplicate detection
                 |
                 v
      BU-1 registry update
                 |
                 v
        Future task retrieval
```

**Core distinction:** `Problem Solved != Method Learned`. A reusable method requires an explicit contract, evidence, applicability boundary, and evidence of transfer or a clearly provisional status.

## 4. Minimal End-to-End Walkthrough

**Illustrative task:** Given a SQL table describing an unknown group of metric structures, produce a CCC result. Here **CCC is treated as a domain-specific output contract**; this example does not assume a particular CCC mathematical definition. The table is assumed to encode object granularity, metrics, relations, and missing-data markers adequately. This assumption deliberately bypasses most BU-2 research, but BU-2 must still validate the input contract.

1. **BU-2:** Emit `MetricObjectTable/v1` with row IDs, metric metadata, null semantics, constraints, and a data-quality report.
2. **BU-1:** Retrieve applicable global CCC methods and related structural techniques, including their prerequisites and known failure cases.
3. **BU-3:** Identify fit and gaps; rank candidates by structural compatibility, evidence, risk, and expected implementation/probe cost. Keep probability estimates separate from uncalibrated scores.
4. **BU-4:** Implement the selected global CCC plan with deterministic seeds, reproducible configuration, and trace logging.
5. **BU-5:** Test input integrity, invariants, correctness against baselines where available, and user-defined acceptance criteria.
6. **BU-6:** Record the case, tested parameters, result, failure modes, and any reusable adaptation. Propose a registry update only at the evidence level actually supported.

**Second task / feedback:** The user finds the one-piece CCC representation inconsistent with an apparent multi-center structure. This creates a *new or revised requirement*, not necessarily a bug in the first computation.

1. BU-3 localizes the mismatch between a global-output assumption and multi-center expectations.
2. BU-1 retrieves metric clustering and related partitioning methods.
3. BU-3 proposes `Cluster -> Local CCC -> Integrate Relations` and alternatives (parameter adjustment, overlapping groups, other models).
4. BU-4 implements a prototype; BU-5 tests whether the result reflects genuine structure rather than forced partitioning.
5. BU-6 records the composition as a **provisional method candidate**, with conditions for reuse and transfer tests.

This second pass changes the **method graph**, not just a numerical parameter. It is a candidate instance of method generation by structural composition.

## 5. Candidate Scoring and Pre-Execution Confidence

BU-3 must not conflate a heuristic rank with a calibrated success probability. A candidate record should distinguish:

- **Fit score:** semantic/structural alignment with the task.
- **Capability extension:** how far validated past experience plausibly transfers.
- **Capability tension:** assumption, data, resource, and structural changes needed.
- **Uncertainty:** lack of evidence, distribution shift, or untested dependencies.
- **Expected value and cost:** likely task benefit, probe cost, implementation cost, and risk.

A possible *research model*, not a validated law, is

$$
T(M,P)=\sum_k w_k d_k(M,P), \qquad
\hat p_{\mathrm{success}}=g(T,E,H,\text{probe evidence}).
$$

Here `T` is an interpretable tension score, `E` an extension descriptor, and `H` historical evidence. The function `g` requires empirical calibration before its output can be treated as a probability. Directional transfer matters: adaptation from A to B need not cost the same as B to A.

BU-3 can choose a cheap diagnostic probe based on expected decision improvement relative to cost, rather than committing immediately to the highest-ranked full implementation.

## 6. Suggested Inter-Unit Record Schemas

These JSON-like schemas are *illustrative*; field names are not yet standardized APIs.

```json
{
  "task_id": "task-001",
  "spec_version": "1.0",
  "object_schema_ref": "MetricObjectTable/v1",
  "requirements": ["valid CCC output", "respect missingness"],
  "acceptance_tests": ["invariants", "baseline comparison"],
  "risk_class": "research-prototype"
}
```

```json
{
  "candidate_id": "method-candidate-002",
  "parent_methods": ["global-ccc", "metric-clustering"],
  "method_path": ["cluster", "compute-local-ccc", "integrate-relations"],
  "assumptions": ["metric semantics defined", "clusterability tested"],
  "fit_score": null,
  "success_probability": null,
  "uncertainty": "high: no transfer tests yet",
  "probes": ["synthetic multi-center", "single-center negative control", "missing-data stress"],
  "status": "proposed"
}
```

```json
{
  "validation_id": "val-002",
  "candidate_id": "method-candidate-002",
  "spec_version": "1.1",
  "verdict": "inconclusive",
  "tests_run": [],
  "failures": [],
  "residuals": ["requires independent multi-center ground truth"],
  "registry_action": "retain as provisional; do not promote"
}
```

## 7. Validator Independence and Safe Learning

The validator must use a versioned specification and tests that a candidate implementation cannot silently rewrite. Validator improvements require separate evidence and review. In particular:

- An aesthetically pleasing multi-center output does not establish correctness.
- The system must test false-positive clustering on single-center data.
- Missing-data handling and metric definitions must remain explicit.
- A task-level acceptance decision and method-level promotion decision are separate.
- Human review may be reduced within proven low-risk boundaries, but not eliminated by artificially inflating its scoring cost.

## 8. BU-6 Learning Outputs and Promotion States

BU-6 should persist both positive and negative results. Suggested record types:

| Record | Example | Promotion status |
|---|---|---|
| Case | Global CCC run on a specific table | Observed case |
| Failure / residual | Single-center model fails multi-center requirement | Negative or revised-spec evidence |
| Rule | Probe clusterability before selecting multi-center CCC | Hypothesis until tested |
| Method | Cluster -> Local CCC -> Integrate | Provisional method |
| Meta-method | Decompose -> local compute -> integrate for global-structure mismatch | Transfer hypothesis |

Suggested states: `proposed -> prototyped -> task-validated -> transfer-tested -> reusable`, with `rejected`, `superseded`, and `restricted` branches. Promotion should require evidence appropriate to the claim; a single success cannot justify general applicability.

## 9. Minimal Experiment and Ablations

**Goal:** determine whether a persistent method-and-path record improves performance on new but related CCC tasks.

**Conditions:** (A) no persistent method memory; (B) case-only memory; (C) structured method/path registry with applicability conditions and failure evidence.

**Datasets:** synthetic single-center, multiple-center, overlapping-center, missing-data, and distribution-shift cases; hold out at least one dataset family for transfer evaluation.

**Measures:** valid solution rate, constraint violations, number/cost of probes, implementation effort, failure-detection rate, calibration error for probabilistic predictions, and success on held-out transfer tasks.

**Controls:** fixed compute/tool budget, matched baseline solvers, preregistered acceptance tests, multiple random seeds, and audit logs. A useful result would be improved held-out transfer or lower verification cost, not merely a prettier output.

## 10. Connections to the Wider Research Program

- **DGML-IFL:** orchestration of method retrieval, iterative localization, and learning.
- **SIF:** composable functional roles and control-plane integration.
- **CDE:** constrained deltas over solution and *method-graph* states.
- **OCSRE / WE-SIO:** object-centric metric representation and structural computation.
- **Scoring / Weak Evidence:** candidate ranking and uncertainty-aware evidence accumulation.
- **UIERU / Relay:** transfer of validated methods, paths, and residuals across tasks or agents.

These are proposed architectural interfaces, not demonstrated integrations.

## 11. Open Residuals and Relay Tasks

1. Define a precise CCC output contract and independent correctness oracle.
2. Formalize method-graph delta operators, compatibility checks, and rollback.
3. Learn and calibrate directional capability-tension functions from execution history.
4. Quantify when cheap probes are more valuable than immediate implementation.
5. Prevent method-registry inflation via equivalence detection and consolidation.
6. Specify human escalation, validator governance, and risk boundaries.
7. Demonstrate transfer beyond CCC (e.g., scheduling or inventory optimization).

## 12. Conclusion

The six-Brain-Unit loop offers a testable *engineering decomposition* of method learning: represent, retrieve, localize/design, implement, validate, and consolidate. Its strongest claim is not that a newly composed algorithm automatically constitutes learning, but that **validated experience can be transformed into reusable method-and-path knowledge** whose applicability and limits improve over subsequent tasks. The CCC walkthrough illustrates the mechanism; experiments must establish its effectiveness.

---

**Research status note:** All CCC examples and scoring formulations in this file are conceptual. No runtime, measured confidence calibration, or transfer result is claimed.
