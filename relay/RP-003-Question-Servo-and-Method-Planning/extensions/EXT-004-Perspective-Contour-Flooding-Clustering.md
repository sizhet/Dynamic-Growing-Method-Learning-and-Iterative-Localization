# EXT-004 — Perspective Contour-Flooding Clustering

**RP-003: Question Generation, Intelligence Servo, and Two-Stage Method Planning**  
**Version:** v0.1.0 · **Status:** Exploratory extension / testable design hypothesis  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-22

## Abstract

This extension investigates *perspective contour-flooding clustering* (PCFC): represent candidate states, methods, observations, or residuals as a scalar landscape under a selected perspective, raise a threshold (the metaphorical water level), and track the emergence and merging of connected components. The proposed contribution is **not** threshold-based clustering itself, which has substantial precedents, but its integration with adaptive perspective selection, variable granularity, evidence-aware structural localization, and the Intelligence Servo of RP-003. The extension specifies a small reproducible prototype, explicit assumptions, baselines, failure cases, and open research questions. It deliberately does not require PCFC for the first RP-003 MVP.

## 1. Motivation and boundary

The originating intuition is simple: choose a Perspective Measure, draw contours of equal value, and let a rising water level reveal clusters. This may provide a useful operational metaphor for identifying connected regions and their persistence across scales. The hypothesis that similar threshold-and-connectivity mechanisms may be biologically inexpensive is interesting but **not established** by this extension.

**In scope:** scalarization under an explicit perspective; neighborhood topology; threshold sweeps; connected-component tracking; cluster hierarchy; optional Servo selection of perspective, scale, and threshold; falsifiable evaluation.

**Out of scope:** claims of mathematical novelty for watershed or merge trees; neural evolutionary chronology; universal clustering superiority; automatic ownership of Residual/Gaps; mandatory integration into the initial Servo runtime.

## 2. Formal problem statement

Let a finite candidate set be \(X=\{x_1,\ldots,x_n\}\). A perspective \(p\) defines a measurable scalar field \(f_p:X\to\mathbb R\), with smaller values interpreted as lower terrain. A neighborhood relation \(G_p=(X,E_p)\) defines which observations can connect. For water level \(h\), define the flooded subgraph

\[
G_{p,h}=G_p[\{x\in X:f_p(x)\le h\}].
\]

The clusters at threshold \(h\) are the connected components of \(G_{p,h}\). As \(h\) rises, components appear and merge. With a **fixed** graph and scalar field, this generates a nested filtration; existing components cannot split as the threshold increases. This is a sublevel-set construction. A high-value-first interpretation uses superlevel sets, reversing the inequality.

**Crucial distinction:** contour values alone do not determine clusters. Connectivity, discretization, and tie handling are indispensable. If \(G_p\) changes during a sweep, the nesting guarantee can fail; treat each topology revision as a new run.

## 3. What a Perspective Measure means

A perspective must be operationally specified, not just named. A Perspective Contract should include:

| Field | Meaning |
|---|---|
| `perspective_id` | Stable identifier and version |
| `target` | What is being clustered: states, method slices, SOS records, gaps, etc. |
| `feature_map` | Data-to-feature transformation |
| `scalar_measure` | Definition and direction of \(f_p\) |
| `neighborhood_rule` | Graph construction and parameters |
| `normalization` | Scale calibration across observations |
| `constraints` | Prohibited links, hard boundaries, admissible domain |
| `evidence` | Provenance, confidence, missingness |
| `validation_scope` | Conditions under which interpretation is warranted |

A perspective may emphasize cost, risk, feasibility, structural similarity, residual magnitude, or a particular transition property. Different perspectives may yield different, equally legitimate clusterings. Avoid treating a single perspective's clusters as objective natural kinds.

## 4. Water-level process

1. **Construct:** select observations, perspective, scalar field, and fixed neighborhood graph.
2. **Order:** sort distinct scalar levels \(h_1<\cdots<h_m\).
3. **Activate:** at each level, add vertices with \(f_p(x)\le h_i\).
4. **Connect:** add edges whose endpoints are both active.
5. **Track:** record component births, memberships, and merge events.
6. **Select:** choose a threshold or a persistent hierarchy level using declared criteria.
7. **Explain:** return cluster members, evidence, sensitivity, and uncertainty.

Equal-valued vertices should activate simultaneously to avoid arbitrary order-dependent merge histories. A union-find (disjoint-set) implementation can efficiently maintain components on a fixed finite graph. This is a standard computational technique, not a newly invented algorithm.

## 5. From flooding to structural localization

The useful engineering output may be less the final partition than the **history of mergers**. For each component, retain its birth level, merge level, members, perspective, and graph parameters. Long-lived components can indicate relatively stable regions under the chosen representation, but persistence does not automatically establish semantic validity or causality.

Potential applications in RP-003 include:

- Grouping related method slices before expensive Servo retrieval.
- Identifying neighborhoods of similar failure contexts for Negative CCC.
- Localizing residual concentrations under a selected diagnostic perspective.
- Discovering candidate families of SOS transitions for later CEVI checks.
- Offering coarse-to-fine navigation across a large method archive.

These are **candidate uses**, not requirements for the minimum learning loop.

## 6. Servo-guided adaptive control

A future Servo may choose a tuple

\[
u_t=(p_t,g_t,h_t,b_t),
\]

where \(p\) is perspective, \(g\) is granularity / graph resolution, \(h\) is threshold, and \(b\) is search budget. Feedback may suggest revising any component. Each revision must be logged as a new configuration, so experiments do not accidentally compare incomparable filtrations.

Minimal request:

```yaml
request_id: pcfc-demo-001
target: method_slices
perspective_id: cost_reduction_v1
feature_set: demo_features_v1
neighborhood_rule: knn_symmetric_k3
threshold_policy: all_unique_levels
budget:
  max_vertices: 1000
  max_perspectives: 1
```

Minimal response:

```yaml
run_id: pcfc-run-001
perspective_id: cost_reduction_v1
clusters_at_selected_level: []
merge_events: []
parameter_sensitivity: pending
warnings: []
provenance: demo_dataset_v1
```

The contract deliberately avoids specifying a separate Residual Manager BU.

## 7. Positive, negative, and alternating CCC interaction

**Positive CCC:** use stable flooded components to generate candidate neighborhoods for corroborating evidence; a cluster is not itself positive evidence of correctness.

**Negative CCC:** attach counterexamples and excluded contexts to particular components or subregions. Exclusion must be scoped by predicate, context, confidence, and provenance; do not delete all members because one instance failed.

**Alternating CCC:** retrieve a cluster, test representative candidates, localize failures, revise the perspective or neighborhood rule, and rerun. Preserve the original and revised results for comparison.

This integration is a hypothesis about efficient search organization. CCC's logical evidence operators remain distinct from graph connectivity.

## 8. SOS and CEVI interaction

An SOS transition record \((S_A,O,S_B)\) can be represented by source-state, destination-state, operation, or change-signature features. PCFC could group records using one of these perspectives. A cluster of similar change signatures can help propose candidate operations for transfer.

However, cluster membership **does not prove** contextual equivalence, precondition compatibility, causal transferability, or safety. CEVI-guided matching and explicit validation must follow retrieval. Candidate operations should carry scores, supporting cases, failure cases, and the scope of any relaxed comparison.

## 9. A small reproducible example

Take six observations with fixed chain edges \((a,b),(b,c),(c,d),(d,e),(e,f)\), and scalar heights:

| Vertex | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Height | 1 | 2 | 5 | 1 | 2 | 6 |

- At \(h=1\): components \(\{a\}\), \(\{d\}\).
- At \(h=2\): components \(\{a,b\}\), \(\{d,e\}\).
- At \(h=5\): vertex \(c\) connects the two, producing \(\{a,b,c,d,e\}\).
- At \(h=6\): vertex \(f\) joins the component.

This example illustrates births and mergers; it does not demonstrate predictive advantage. The graph topology is deliberately explicit, because a threshold without connectivity cannot reproduce the result.

## 10. MVP experiment design

**Experiment PCFC-1: structural correctness.** Generate small synthetic graphs with known scalar values. Verify component membership, monotonic merging, tie invariance, and reproducibility against a reference connected-components implementation.

**Experiment PCFC-2: retrieval utility.** Use a fixed method-slice corpus and equal retrieval budgets. Compare:

1. Feature nearest-neighbor retrieval without clustering.
2. Standard agglomerative or single-linkage clustering.
3. Fixed-perspective sublevel-set clustering.
4. PCFC with a bounded, predeclared set of perspectives.

Measure candidate recall@k, downstream task success, false transfer rate, latency, and total computational cost. Ensure comparable tuning budgets and held-out tasks.

**Experiment PCFC-3: perspective sensitivity.** Perturb scalar normalization, neighborhood size, noise, and missingness. Measure cluster stability and downstream performance; report failure regions rather than only averages.

**Experiment PCFC-4 (optional): CCC localization.** Compare scoped exclusion of failed subregions against indiscriminate cluster-level exclusion, tracking lost valid candidates and avoided invalid candidates.

## 11. Testable hypotheses

- **H1:** Under a fixed graph, implementation produces nested components as thresholds increase. *Falsifier:* an unexplained split or nonreproducible tie outcome.
- **H2:** On at least one predeclared retrieval benchmark, PCFC improves downstream validated candidate recall per unit cost over a matched baseline. *Falsifier:* no improvement within uncertainty bounds.
- **H3:** Adaptive perspective selection outperforms a fixed perspective on heterogeneous tasks under the same budget. *Falsifier:* equal or worse held-out performance.
- **H4:** Scoped Negative CCC on PCFC neighborhoods preserves more valid candidates than whole-cluster exclusion. *Falsifier:* no reduction in false exclusion.
- **H5 (biological speculation):** threshold-and-connectivity operations may be realizable with relatively simple neural mechanisms. This requires a separately designed neuroscience model or experiment; software benchmarks cannot establish evolutionary precedence.

## 12. Failure modes and safeguards

| Failure | Consequence | Mitigation |
|---|---|---|
| Poor perspective measure | Meaningless clusters | Validate semantics and compare perspectives |
| Arbitrary neighborhood graph | Spurious mergers | Sensitivity tests and explicit graph contract |
| Density bridges / chaining | Unrelated regions merge | Compare alternative graphs and density-aware baselines |
| Scale or normalization drift | Thresholds lose meaning | Version normalization and recalibrate |
| Noisy or missing evidence | Unstable components | Report uncertainty and robustness |
| Overfitting perspective selection | Inflated benchmark scores | Held-out evaluation, bounded tuning |
| Treating clusters as causal proof | Unsafe method transfer | CEVI and execution validation |
| Too many perspectives / levels | Search explosion | Explicit budget and stopping rules |

## 13. Relationship to established work

Relevant antecedents include sublevel-set filtrations and merge trees in computational topology, connected-component thresholding, single-linkage hierarchical clustering, watershed methods in image analysis, and zero-dimensional persistent homology. These established concepts must be credited in any future academic publication. The RP-003 research question is whether **perspective-guided, Servo-controlled use of such constructions** improves structural localization or method retrieval in a specific, reproducible setting. Novelty and superiority remain unproven.

## 14. Integration policy for RP-003

**Now:** preserve the extension, define an optional retrieval adapter, and run a tiny correctness test if time permits.

**Later, if evidence warrants:** add PCFC as one candidate search strategy under `SPEC-002-Adaptive-Servo-Search.md`; use the same Servo request/response contract and evaluation harness as other strategies.

**Not now:** dedicated PCFC BU, autonomous evolution agents, universal clustering framework, or a new mandatory Residual subsystem.

The core RP-003 MVP must remain executable without PCFC.

## 15. Open residuals and future relay

1. How should perspective measures be learned without leaking benchmark labels?
2. Which neighborhood graphs best preserve operational rather than superficial similarity?
3. Can merge histories improve retrieval beyond ordinary hierarchical clustering?
4. How should uncertainty in scalar measures propagate into component stability?
5. When should Servo change perspective versus refine granularity?
6. Can SOS change-signature clusters predict cross-domain transfer, or merely correlate with it?
7. How should failed transfer evidence be scoped across cluster hierarchies?
8. Are biological analogies explanatory, predictive, or only heuristic?

These remain open; no premature BU ownership is assigned.

## 16. Claims and evidence status

| Claim | Status |
|---|---|
| Fixed-graph sublevel sets yield nested connected components | Mathematical consequence of definitions |
| Merge events can be computed with standard graph algorithms | Established computational technique |
| Perspective choice changes resulting clusters | Structural consequence; task utility untested |
| PCFC improves method retrieval | Testable, not demonstrated |
| PCFC assists Negative CCC localization | Proposed integration, not demonstrated |
| Flooding-style computation appeared earlier in brain evolution | Speculative; no evidence presented |

## 17. Conclusion

Perspective contour-flooding is a useful **candidate structural search primitive**, especially when interpreted as a family of thresholded connectivity analyses under explicit perspectives. Its value for method learning must be established by comparative experiments, not by the appeal of the flooding metaphor. RP-003 should keep this mechanism modular, observable, and optional while prioritizing the shortest LLM–Servo–Planning–Validation–Archive loop.

> **Minimum Viable Structure, Maximum Observable Learning.**

---

### Related RP-003 documents

- `../RP-003-Question-Servo-and-Method-Planning.md`
- `EXT-003-Positive-Negative-and-Alternating-CCC.md`
- `EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md`
- `../specs/SPEC-002-Adaptive-Servo-Search.md`
- `../research/TESTABLE-HYPOTHESES.md`
- `../research/OPEN-RESIDUALS-AND-RELAY.md`

**License:** Apache-2.0 (subject to the parent repository's license file).
