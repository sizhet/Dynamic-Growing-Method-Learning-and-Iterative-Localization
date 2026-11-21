# EX-002 — Global-to-Multi-Center CCC: A Bottom-Up Method-Structure Delta

**Relay Piece:** RP-001 — Bottom-Up Method Learning and Capability Transfer  
**Parent research:** Dynamic-Growing-Method-Learning-and-Iterative-Localization (DGML-IFL)  
**Type:** Engineering thought experiment / method-generation walkthrough  
**Status:** Conceptual demonstration; no CCC implementation or experimental validation claimed  
**Version:** 0.1.0  
**Date:** 2026-11-20  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## 1. Purpose and Evidence Boundary

This example traces a specific method-learning transition: a global CCC computation is found inadequate for a user-observed multi-center structure; the system localizes the mismatch, retrieves metric clustering as a candidate component, and proposes a **cluster → local CCC → relation-preserving integration** path. The purpose is to expose *how* a method structure can be changed and then learned, not to establish that a particular CCC formula is correct or that clustering always improves CCC.

**CCC is treated here as a named target computation whose formal mathematical semantics have not been supplied.** The following `CCC` functions are abstract interfaces. “Pie,” “single-center,” and “multi-pie” are user-facing metaphors for structural representation, not mathematical definitions. Before implementing a scientific or operational CCC, its domain-specific definition, invariants, and admissible outputs must be specified and independently checked. Synthetic observations and illustrative scores below are not experimental findings.

---

![CCC Method Structural Evolution](../figures/Fig-002-CCC-Method-Structural-Evolution.png)

---

## 2. Task, Objects, and Data Contract

### 2.1 Task statement

Given a collection of previously unknown metric structures, derive a CCC result that preserves the relevant structure. In the first iteration, a single global CCC is requested or implicitly accepted. After inspecting the output, the user reports that the single unified representation is unrealistic and requests multiple centers and multiple CCC regions.

The change is not automatically a bug in code: it may be a **specification gap**, a **modeling-assumption gap**, or a **method-structure gap**. Determining which is part of the learning process.

### 2.2 Simplified SQL representation

Assume BU-2 has already supplied an adequate typed representation of granularity, metrics, structural relations, and missingness. A wide SQL table is possible, but the normalized illustration below makes metric definitions and missingness explicit:

```sql
CREATE TABLE objects (
    object_id BIGINT PRIMARY KEY,
    object_type TEXT NOT NULL,
    observed_at TIMESTAMP NULL
);

CREATE TABLE metric_definitions (
    metric_id TEXT PRIMARY KEY,
    unit TEXT NULL,
    metric_semantics TEXT NOT NULL,
    comparable_with TEXT NULL
);

CREATE TABLE observations (
    object_id BIGINT NOT NULL,
    metric_id TEXT NOT NULL,
    numeric_value DOUBLE PRECISION NULL,
    missing_reason TEXT NULL,
    quality_flag TEXT NULL,
    PRIMARY KEY (object_id, metric_id),
    FOREIGN KEY (object_id) REFERENCES objects(object_id),
    FOREIGN KEY (metric_id) REFERENCES metric_definitions(metric_id)
);

CREATE TABLE structural_relations (
    source_id BIGINT NOT NULL,
    target_id BIGINT NOT NULL,
    relation_type TEXT NOT NULL,
    relation_weight DOUBLE PRECISION NULL
);
```

A `NULL` observation is **not** assumed to be zero. An absent row, an observed null, a censored value, and a structurally inapplicable metric may need different semantics. The data contract must specify units, valid ranges, time alignment, comparability, and which relations are meaningful to CCC.

### 2.3 Illustrative synthetic scenario

Suppose there are 120 objects and several numeric metrics. For explanatory purposes, imagine three partially separated groups in a two-dimensional projection. The true number of centers is **not** supplied to the method-selection system; it is only part of the synthetic evaluation fixture. Real data may be higher-dimensional, non-Euclidean, overlapping, noisy, or missing not at random.

## 3. Initial Method: Global CCC (Iteration 0)

The initial candidate is:

```text
M0: GlobalCCC
input: typed metric-structure dataset X, CCC specification S
output: one global CCC result Y0, trace T0
preconditions: data and global representation satisfy S
```

Formally, with CCC left abstract:

$$
Y_0 = M_0(X; S) = \mathrm{CCC}(X;S).
$$

The six Brain Units participate as follows:

| Brain Unit | Iteration-0 role | Evidence produced |
|---|---|---|
| BU-1 Registry | Retrieve known CCC candidates and their applicability contracts | Candidate IDs, versions, provenance |
| BU-2 Object representation | Supply typed SQL-backed object/metric/relationship view | Data-quality and missingness report |
| BU-3 Design and scoring | Select a feasible global approach and identify unresolved assumptions | Design rationale and pre-execution estimates |
| BU-4 Implementation | Implement or invoke the global CCC computation | Reproducible artifact and execution trace |
| BU-5 Validator | Check the *current* specification and declared invariants | Accept, reject, or inconclusive decision |
| BU-6 Learning | Record case, assumptions, gaps, and conditional outcome | Registry proposal, not automatic promotion |

If the first validator accepts, the correct interpretation is **“accepted under specification S0 and tests V0”**, not “the global representation is universally correct.”

## 4. User Feedback as a Structural Residual

The user observes: **“The result is one integrated pie, but the actual structures appear to have multiple centers; use multiple pies.”**

This is a new observation about desired structural fidelity. Translate it into a candidate requirement delta:

```text
Observed feedback F1:
  A single-center representation may hide distinct local structures.

Proposed specification delta ΔS1:
  Represent multiple centers when supported by evidence;
  preserve local CCC semantics and between-group relations;
  do not force multiple centers when the data support one.
```

**Critical distinction:** the phrase “multiple pies” does not prove that clustering is appropriate. The system should first check whether the issue is merely a visualization layout, a genuinely multi-modal data structure, an incorrect metric, or an invalid global CCC assumption.

### 4.1 Gap localization questions

1. Does the CCC specification permit decomposition into subsets?
2. Are observed multiple centers stable under reasonable metric and missingness choices?
3. Could a different rendering of the same global CCC satisfy the user without changing computation?
4. Does a local CCC retain its meaning on a subset of the objects?
5. Are clusters disjoint, overlapping, hierarchical, or time-dependent?
6. What information must be preserved when local results are integrated?

These questions generate a **gap map** instead of immediately jumping to code.

## 5. Candidate Generation and Comparison

BU-3 retrieves methods and proposes at least three branches:

| Candidate | Structural delta | Strength | Main risk |
|---|---|---|---|
| A — Re-render global CCC | Change presentation only | Cheap; preserves computation | Does not resolve a genuine structural mismatch |
| B — Cluster then compute local CCCs | Insert clustering, partition/weight objects, compute local results, preserve relations | Reuses mature components; explicit local structure | Artificial fragmentation; lost CCC invariants |
| C — Native multi-center CCC | Redesign CCC computation around multiple centers | May better capture intrinsic structure | High novelty, specification burden, validation cost |

A fourth branch, **abstain and request clarification**, is appropriate when CCC semantics or metric comparability are insufficiently defined.

### 5.1 Pre-execution score is not a probability by default

A practical candidate record separates:

- **Feasibility:** are preconditions and resource constraints satisfiable?
- **Structural fit:** does the proposed output represent the observed requirement?
- **Capability extension:** how much validated experience supports the candidate?
- **Transfer tension:** how far does the new task stretch the method’s assumptions?
- **Verification cost:** how cheaply can important failure modes be probed?
- **Uncertainty:** how little do we know about the preceding estimates?

One illustrative decision utility is

$$
U(M\mid P)=\mathbb{E}[V(M,P)]-\lambda\mathbb{E}[C(M,P)]-\mu\mathbb{E}[R(M,P)],
$$

where value, cost, and risk are task-specific. This expression is a design sketch, **not a calibrated success-probability estimator**. Candidate B can be selected for a low-cost pilot without claiming it is globally optimal.

## 6. Proposed New Method: Cluster → Local CCC → Integrate

Let $X$ be the metric-structure dataset and $S_1$ the revised specification. Let $d$ denote a justified metric or dissimilarity rule and $\theta$ its configuration. The method candidate is:

$$
\mathcal{C}=\mathrm{Cluster}(X;d,\theta),
$$

$$
Y_i=\mathrm{CCC}(X_i;S_1),\quad X_i\in\mathcal{C},
$$

$$
Y_1=\mathrm{Integrate}(\{Y_i\},R;S_1),
$$

where $R$ stores cross-cluster relations, provenance, membership uncertainty, and potentially overlaps. `Integrate` must **not** silently collapse multiple local CCCs into a single global pie.

The structure can be expressed as a typed workflow:

```text
SQL objects / metrics / relations / missingness
                  |
                  v
         Data Contract & Quality Gate
                  |
                  v
      Metric Selection / Normalization
                  |
                  v
    Clustering / Structure Discovery
          |        |         |
          v        v         v
        Group 1  Group 2   Group k
          |        |         |
          v        v         v
        CCC_1    CCC_2     CCC_k
          \        |        /
           \       |       /
            v      v      v
       Relation-Preserving Integration
                  |
                  v
        Multi-Center CCC Result
                  |
                  v
        Independent Validation
```

### 6.1 Example interface contracts

```python
class MetricStructureView:
    objects: object
    metrics: object
    relations: object
    missingness: object
    schema_version: str

class ClusterResult:
    memberships: object       # may be soft/overlapping
    centers: object           # only if meaningful
    uncertainty: object
    diagnostics: object

class LocalCCCResult:
    cluster_id: str
    result: object
    assumptions: object
    provenance: object

class MultiCenterCCCResult:
    local_results: list[LocalCCCResult]
    cross_cluster_relations: object
    unassigned_objects: object
    validation_summary: object
```

These are **illustrative pseudotypes**, not a runnable library or a definitive CCC API. Their purpose is to force explicit boundaries between object representation, clustering, CCC computation, and integration.

### 6.2 ERD versus execution workflow

An **ERD** is useful for object, metric, cluster, membership, and result storage. A workflow graph is needed to describe algorithm order, branches, and feedback. They are complementary artifacts and should not be conflated.

A minimal result-storage model might include:

```text
Object --< Observation >-- MetricDefinition
  |                               
  +--< ClusterMembership >-- Cluster
  |                           |
  +--< StructuralRelation >---+ (object-to-object or cluster-to-cluster)
                              |
Cluster --< LocalCCCResult >-- MethodRun
MethodRun --< ValidationRecord
MethodRun --< MethodDeltaRecord
```

Actual foreign keys and relation cardinalities depend on the CCC domain and whether cluster membership is soft or overlapping.

## 7. Low-Cost Probes Before Full Implementation

The purpose of a probe is to reduce decision uncertainty cheaply. Probes must not be mislabeled as complete validation.

| Probe | Fixture | Expected informative result | Failure signal |
|---|---|---|---|
| P1 — Known multi-center synthetic case | Separated groups with a hidden ground truth | Candidate identifies supported local structure | Merges clearly distinct groups or invents excessive groups |
| P2 — Single-center negative control | One continuous group | Does not force a multi-center answer | Spurious splitting |
| P3 — Missingness sensitivity | MCAR, MAR, and selected MNAR-like scenarios | Diagnoses sensitivity and flags unsupported cases | Centers change drastically without warnings |
| P4 — Overlap and boundary objects | Overlapping groups | Preserves ambiguity or soft membership when needed | Forced, unjustified hard assignment |
| P5 — Perturbation and resampling | Small data and metric perturbations | Stable or uncertainty-qualified structure | Fragile cluster count and CCC outputs |
| P6 — Semantic preservation | Domain-specified CCC invariants | Local and integrated outputs remain meaningful | Invariants violated by decomposition |

Missing-data mechanisms (MCAR/MAR/MNAR) require care: their truth is generally not directly identifiable from observed data alone. A synthetic fixture can control them for sensitivity testing; real-world diagnosis remains limited.

### 7.1 Sequential probing policy

1. Freeze the provisional problem specification and independent evaluation fixtures.
2. Choose a probe based on expected decision value minus cost.
3. Execute in a sandbox with reproducible seeds and bounded resources.
4. Record observations, failures, and uncertainty; do not merely overwrite the prior score.
5. Update candidate ranking and decide to proceed, revise, abstain, or reject.

The preferred next test may be the one with the greatest expected information value, not the one attached to the highest-scoring candidate.

## 8. Validation: What Must Actually Be Accepted?

BU-5 must independently assess at least four levels:

**V1 — Data validity.** Schema, units, missingness semantics, duplicate handling, and metric comparability are sound enough for the declared computation.

**V2 — Computational validity.** Code executes reproducibly; constraints, tests, and specified mathematical invariants hold.

**V3 — Structural fidelity.** The multi-center representation is warranted by the data and does not simply mirror the user’s desired visual form.

**V4 — Transfer validity.** The proposed method behaves acceptably on distinct datasets and under changed metric distributions, center counts, and missingness patterns.

The acceptance state should be one of `REJECTED`, `INCONCLUSIVE`, `CONDITIONALLY_ACCEPTED`, or `ACCEPTED_FOR_DEFINED_SCOPE`. An accepted current-case result is **not** automatically an accepted reusable method.

### 8.1 Validator governance

The candidate-generation system must not freely edit its own acceptance criteria. Changes to CCC semantics, evaluation fixtures, or critical invariants require explicit versioning and independent review. Otherwise method evolution can become self-confirming.

## 9. Two Coupled Loops

### 9.1 Inner loop: solve this CCC problem

```text
Feedback -> Gap Localization -> Candidate Generation
    -> Scoring / Probes -> Implementation -> Validation
    -> Accept, Reject, or Revise
```

The output is a task result and trace, possibly with a conditionally accepted multi-center CCC representation.

### 9.2 Outer loop: learn a reusable method

```text
Validated Task Trace -> Delta Extraction -> Method Abstraction
    -> Applicability Boundaries -> Transfer Tests
    -> Registry Review -> Future Retrieval and Adaptation
```

The outer-loop output is a conditional, executable, evidence-linked method or meta-method. The distinction is essential:

> **Problem solved ≠ method learned.**

An important candidate meta-method is:

> If a global computation loses meaningful multi-center structure, test whether a justified structural decomposition followed by local computation and relation-preserving integration improves validity and utility.

This is a **hypothesis about method generation**, not a universal rule. It should retain counterexamples and conditions of failure.

## 10. Method Delta and Registry Record

The new method structure can be represented as a typed delta:

```yaml
method_delta_id: CCC-DELTA-001
parent_method: GlobalCCC
candidate_method: ClusteredLocalCCC
change_type: structural_composition
operations:
  - insert: metric_and_missingness_quality_gate
  - insert: structure_discovery
  - replace: single_global_CCC
    with: per_cluster_CCC
  - insert: cross_cluster_relation_preservation
  - insert: multi_center_validator
trigger:
  observed_gap: global_representation_hides_possible_multiple_centers
preconditions:
  - CCC_semantics_allow_local_evaluation
  - metric_comparability_is_justified
  - cluster_evidence_is_sufficient
status: proposed_not_validated
```

An eventual registry record should also store:

- API and schema versions, code hash, dependencies, and execution environment;
- task signatures, applicability predicates, and known exclusions;
- baseline comparisons, seeds, fixtures, and validation evidence;
- negative cases and failed branches;
- capability/tension estimates and their calibration status;
- lineage: which methods and deltas produced the new path;
- promotion, deprecation, and rollback rules.

Avoid storing only the successful final output: unsuccessful branches often supply useful negative evidence for later Localization.

## 11. Capability Transfer and Directional Tension

A new task may lie outside the validated experience of `GlobalCCC` but closer to the experience of `Clustering + LocalCCC`. The key question is not merely whether two tasks are similar, but **which assumptions must change to transfer the method**.

One candidate directional tension representation is:

$$
T(M,P\rightarrow P')=f(\Delta_{\mathrm{metric}},\Delta_{\mathrm{structure}},
\Delta_{\mathrm{assumption}},\Delta_{\mathrm{missingness}},\Delta_{\mathrm{cost}}).
$$

This is a research construct, not a measured quantity. Tension may be asymmetric; a method that transfers from a simple case to a complex case may not transfer back with the same cost. Composition can create a low-cost intermediate path where direct transfer is difficult.

For engineering use, keep separate:

1. a candidate’s **ranking score**;
2. a **calibrated probability of success**, if evidence permits one;
3. uncertainty about that probability;
4. expected value, resource cost, and risk.

Do not present an arbitrary tension index or an LLM-generated percentage as a validated probability.

## 12. Minimal Experimental Program

### 12.1 Competing conditions

- **B0 — Global-only:** use `GlobalCCC` without structural modification.
- **B1 — Fixed pipeline:** always run a hand-authored cluster/local-CCC workflow.
- **B2 — Case memory:** retrieve previous example outputs but not a reusable method contract.
- **B3 — Method registry:** retrieve a conditional method-and-path record with its applicability and evidence.
- **B4 — DGML-IFL candidate:** localize gaps, generate or adapt method paths, probe, validate, and update the registry.

B4 should not be credited for merely invoking a prewritten fixed pipeline. The experiment must log whether it generated or selected a justified method delta and whether that decision transferred to held-out tasks.

### 12.2 Evaluation metrics

| Metric | Measurement question |
|---|---|
| Constraint satisfaction | Are domain-specific CCC invariants and data constraints met? |
| Structural fidelity | Are meaningful centers captured without forced splitting? |
| Robustness | How sensitive are outputs to missingness, noise, and metric changes? |
| Generalization | Does the learned path transfer to held-out datasets? |
| Search efficiency | How many candidates, probes, and executions are needed? |
| Resource cost | What are compute, latency, and human-review costs? |
| Confidence calibration | Do predicted success frequencies match outcomes where estimable? |
| Auditability | Can a reviewer reproduce and explain the selected delta? |

### 12.3 A falsifiable central hypothesis

**H-EX002-01:** On a prespecified family of multi-center CCC tasks for which local CCC semantics are valid, a registry-enabled DGML-IFL workflow will improve held-out task success or reduce validation/search cost relative to global-only and fixed-pipeline baselines, under a matched resource budget.

**Potential falsifiers:** no held-out improvement; gains disappear when probe budget is matched; improvement comes only from knowing the synthetic center count; local CCC violates invariants; method-registry memory adds no value over case memory.

The experiment should preregister the task family, budgets, acceptance criteria, and baselines. No numerical performance claim is made here.

## 13. Failure Modes and Counterexamples

1. **Visualization-only mismatch:** multi-pie rendering may be enough; changing the algorithm is unnecessary.
2. **CCC non-decomposability:** local CCC values may not preserve global semantics; the candidate is invalid.
3. **False clusters:** forced clustering can satisfy visual preference while corrupting inference.
4. **Metric mismatch:** distance may be meaningless across units, missingness, or heterogeneous object types.
5. **Boundary loss:** hard partitions can discard relationships across clusters.
6. **Unstable center count:** apparent centers may be artifacts of sample size or preprocessing.
7. **Validator leakage:** generated methods alter their own tests to secure acceptance.
8. **Overgeneralization:** one successful example is promoted to a broad method without transfer evidence.
9. **Registry inflation:** redundant variants are stored without consolidation or pruning.
10. **Selection bias:** only highly ranked candidates are tested, corrupting future confidence estimates.

The system must be allowed to conclude **“insufficient evidence to choose a new CCC method.”** Abstention is a valid and sometimes optimal outcome.

## 14. Relay Interfaces

| Research interface | Contribution to this example | Boundary |
|---|---|---|
| **DGML-IFL** | Six-BU method generation and learning loops | Parent research; not validated by this example |
| **SIF** | Organization of functional intelligence roles | Does not determine CCC mathematics |
| **WE-SIO / OCSRE** | Typed objects, metrics, SQL-facing representation and differential computation | Requires domain-specific data contracts |
| **CDE** | Search and evolution of method-structure deltas | Search termination and admissibility must be defined |
| **Scoring / Weak Evidence** | Candidate ranking under incomplete evidence | Scores require calibration before probabilistic interpretation |
| **UIERU / Relay** | Reuse and transfer of evidence-linked method records | Cross-domain transfer remains a hypothesis |

### Suggested handoff tasks

- **R1 — Formalize CCC:** supply the domain-specific definition, invariants, and allowed decomposition rules.
- **R2 — Build a synthetic fixture:** one-center, multi-center, overlap, and missingness variants with hidden evaluation labels.
- **R3 — Implement baselines:** global-only, fixed cluster pipeline, and case-memory retrieval.
- **R4 — Implement method-delta tracking:** typed plan transformations with provenance and rollback.
- **R5 — Evaluate transfer:** held-out distributions and explicit resource budgets.
- **R6 — Calibrate selection:** distinguish ranking, success probability, uncertainty, and expected value.

## 15. Conclusion

The proposed evolution from `GlobalCCC` to `Clustering → LocalCCC → Relation-Preserving Integration` is a compact demonstration of **method-structure learning**. The decisive event is not that a user requests a different picture; it is that a system recognizes a possible mismatch between global method assumptions and observed structure, considers alternative explanations, generates a justified method delta, and submits the result to independent testing.

A successful current-case implementation would be useful. A **reusable learned method** requires more: explicit applicability conditions, evidence-linked validation, negative cases, and transfer to new problems. This distinction is the engineering bridge from a single algorithmic repair to DGML-IFL’s larger goal of dynamic, auditable method-and-path intelligence.

---

**Related RP-001 materials:** `../RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer.md`, `EX-001-Six-Brain-Unit-Method-Learning-Loop.md`, and the planned `EX-003-Pre-Confidence-and-Low-Cost-Probing.md`.
