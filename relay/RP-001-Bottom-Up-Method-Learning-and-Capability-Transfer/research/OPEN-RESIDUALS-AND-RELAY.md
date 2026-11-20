# RP-001 — Open Residuals and Relay

**Parent research:** Dynamic-Growing-Method-Learning-and-Iterative-Localization (DGML-IFL)  
**Relay Piece:** RP-001 — Bottom-Up Method Learning and Capability Transfer  
**Version:** 0.1.0  
**Date:** 2026-11-20  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Exploratory research agenda; conceptual examples are not experimental results.

## 1. Purpose and Scope

This document records unresolved questions, engineering gaps, falsifiable next steps, and cross-project handoff opportunities arising from RP-001. It is an **append-oriented research delta**, not a new DOI, a claim of demonstrated general intelligence, or a replacement for the parent DGML-IFL specification.

The core example is a transition from a single global CCC representation to a proposed multi-center CCC method over metric-structured data. Here **CCC is retained as the research program's named target computation**: its exact mathematical semantics and acceptance criteria must be supplied by the parent specification or an experiment-specific contract before numerical claims can be tested. The illustrative SQL data, clustering, local CCC computation, and integration pipeline do not establish that the method works.

### Status vocabulary

- **Design:** a proposed architecture or engineering contract.
- **Hypothesis:** a testable prediction awaiting evidence.
- **Illustration:** a conceptual walkthrough, not a measured outcome.
- **Validated:** a result supported by reproducible tests within a stated domain.
- **Rejected / Superseded:** a claim contradicted or replaced by documented evidence; retain its provenance.

No RP-001 claim is designated *Validated* by this document alone.

## 2. Research Delta at a Glance

RP-001 develops five connected ideas:

1. A six-Brain-Unit loop: method registry and response; object slicing; candidate design and scoring; implementation; validation; learning and registry update.
2. Two nested loops: solving the current problem versus learning a reusable method or method-generation policy.
3. Structural method evolution: `Global CCC -> cluster discovery -> local CCCs -> relation-preserving integration` as an illustrative candidate, not a proven improvement.
4. Capability extension, directional transfer tension, and pre-execution confidence informed by low-cost probing.
5. Movement from isolated professional **PER-NODE** methods toward callable **Node–Path–System** intelligence, with explicit contracts and governance.

The principal distinction is:

> **Problem solved does not imply method learned; method learned does not imply a transferable meta-method learned.**

## 3. Open Residual Register

Each residual has a stable identifier. Priority indicates proposed research sequencing, not scientific importance. Evidence status is **Open** unless a later, cited record changes it.

| ID | Open residual | Why it matters | Proposed next evidence | Priority |
|---|---|---|---|---|
| R01 | Formal semantics of CCC and its admissible decompositions | A visually plausible multi-center result may violate the original target computation | Mathematical contract, invariants, counterexamples | P0 |
| R02 | Object and metric representation under missingness | SQL tables may not capture all topology, provenance, uncertainty, or metric validity | Typed schema; missingness stress tests | P0 |
| R03 | Translating feedback into a structural Gap | “One pie is unrealistic” underdetermines the cause and remedy | Annotated feedback-to-hypothesis benchmark | P0 |
| R04 | Candidate-method retrieval and novelty | Retrieved or recombined methods may be mislabeled as new | Method provenance graph and novelty rubric | P1 |
| R05 | Pre-confidence measurement and calibration | Ranking scores are not necessarily success probabilities | Held-out calibration, reliability plots, Brier/log loss | P0 |
| R06 | Capability extension and directional tension | Structural distance may not predict transfer success or cost | Pairwise transfer matrix, asymmetric tests | P1 |
| R07 | Value and design of low-cost probes | Simulations can be cheap but misleading | Probe-versus-full-run predictive validity and net value | P0 |
| R08 | Validator independence and specification drift | Self-generated validators can reward incorrect outputs | Frozen invariants, independent oracle, mutation tests | P0 |
| R09 | Method promotion, consolidation, and pruning | A growing registry can accumulate duplicates and brittle paths | Promotion gates, deduplication, regression suite | P1 |
| R10 | Distinguishing case, path, method, and meta-method learning | A successful run alone proves little about transfer | Memory ablations on held-out tasks | P0 |
| R11 | Human participation and bounded autonomy | Cost-only incentives may suppress essential oversight | Risk-tiered escalation and audit experiments | P1 |
| R12 | Cross-domain callable method contracts | Node APIs may compose syntactically but fail semantically | Contract compatibility and end-to-end tests | P1 |
| R13 | CDE search over method structures | Delta search may explode combinatorially or loop | Bounded search, no-reuse/termination checks | P1 |
| R14 | Collective Relay and provenance | External contributions may be hard to trust or reproduce | Versioned evidence packages and conformance gates | P2 |
| R15 | Measuring system-level gains beyond node gains | Integration overhead can exceed benefits | End-to-end quality, latency, cost, safety comparisons | P1 |
| R16 | Nonstationarity and method obsolescence | Previously successful methods can decay after data or environment shifts | Drift detection, revalidation and rollback trials | P1 |

## 4. Highest-Priority Research Questions

### R01 — What does CCC actually preserve?

Before implementing the illustrative multi-center algorithm, specify:

- Input types: metric spaces, weighted relations, partial metrics, SQL rows, and missing-value semantics.
- Output type: scalar, geometry, set of components, graph, or another defined structure.
- Required invariants: conservation, monotonicity, consistency, stability, or domain-specific constraints, as applicable.
- Whether local CCCs can be combined without changing the meaning of the original global CCC.
- Whether overlaps, soft membership, or inter-cluster dependencies are permissible.

**Relay task:** produce a minimal CCC contract and a small suite of cases where clustering must *not* be used. A “multi-pie” rendering alone is not an acceptance test.

### R03 — How does a natural-language objection become a method Delta?

The statement “the CCC should not be a single pie” can imply several competing diagnoses: an inadequate visualization, an incorrect objective, heterogeneous data, a faulty metric, or a genuinely multi-center structure. The system must generate and discriminate among these explanations before inserting clustering.

**Candidate process:** feedback parsing → alternative gap hypotheses → discriminating probes → ranked structural deltas → implementation decision.

**Relay task:** compare direct LLM revision, rule-based diagnosis, and evidence-guided localization on ambiguous feedback. Measure diagnosis accuracy, cost, and unnecessary method changes.

### R05/R06 — Can extension and tension support calibrated pre-confidence?

Separate three outputs:

- Estimated probability of satisfying a **specified** acceptance test.
- Uncertainty or confidence interval around that estimate.
- Expected utility after cost, latency, and risk.

A directional tension function may use structure, assumptions, data, resource requirements, and required method deltas. Its form must be learned or validated; similarity is not a substitute for calibration.

**Relay task:** compare simple retrieval scores, expert rules, empirical base rates, and tension-aware predictors on temporally or domain-held-out tasks. Include calibration and out-of-distribution evaluation.

### R07 — When is a cheap probe worth running?

A probe is useful only when its information changes the eventual decision enough to justify its cost. Synthetic examples may fail to reproduce the decisive real-world constraints.

**Relay task:** compare no-probe, fixed-probe, and value-of-information-guided strategies. Record probe cost, decision changes, final quality, and regret against an available benchmark.

### R08/R10 — What evidence permits a method to enter the registry?

Distinguish:

1. **Case record:** one successful or failed execution.
2. **Reusable path:** an executable sequence with explicit conditions.
3. **Method:** a tested, versioned path/API with domain boundaries.
4. **Meta-method:** a validated policy for generating or selecting methods across tasks.

Promotion must require independent validation and held-out transfer evidence appropriate to the claimed level. A method and its validator must not silently co-evolve to make acceptance easier.

## 5. Relay Interfaces to the Wider SI Research Program

These are **proposed interfaces**, not claims that compatible implementations already exist.

| Research line | Potential contribution to RP-001 | Required interface / unresolved boundary |
|---|---|---|
| DGML-IFL | Parent method-learning and iterative-localization framework | Canonical Brain-Unit and Method-Registry contracts |
| SIF | Functional orchestration and localization domains | Node roles, execution graph, validation hooks |
| CDE / D-BTP | Candidate method-structure Delta search | State container, reversible deltas, termination, no invalid path reuse |
| WE-SIO / OCSRE | Object-centric representation and differential computation | Typed object/metric/missingness schema, provenance |
| UTN | Calling graph, dependencies, critical-path governance | Traceable execution path and dependency contract |
| UIERU / ISGFTR | Relay and transfer between capabilities | Evidence package, transfer boundary, version compatibility |
| AQSI | Autonomous generation of diagnostic questions | Probe proposal, information value, stop rules |
| UCPSF / SSI | Scoring and subject-aware control | Calibrated scores, authority, escalation and decision ownership |
| SELS-P | Constraint and metric-structure testbed | Independent baselines and explicit problem contracts |

A cross-repository dependency should be recorded as a **claim or proposed interface** until an executable conformance test demonstrates interoperability.

## 6. Minimal Relay Experiment: CCC Method Evolution

**Goal:** determine whether a system can learn and later transfer a reusable multi-center method, rather than merely produce a better-looking output on one task.

**Prerequisite:** formalize CCC semantics and evaluation invariants (R01).

**Data:** synthetic single-center, multi-center, overlapping, noisy, and missing-data cases; then a held-out set with changed center counts and metric distributions. Preserve seeds and data-generation code.

**Candidates:**

- B0: original global CCC method.
- B1: parameter-tuned global CCC.
- B2: fixed clustering plus local CCC pipeline.
- B3: DGML-IFL candidate selection and probing, without persistent method memory.
- B4: DGML-IFL with case memory only.
- B5: DGML-IFL with versioned method/path memory.
- B6: exploratory meta-method policy, if enough training tasks exist.

**Measurements:** validity against CCC invariants; task quality; stability under missingness; search and compute cost; probe efficiency; confidence calibration; transfer success; human intervention; regression failures.

**Acceptance principle:** a successful B5 transfer on held-out tasks is stronger evidence of method learning than a successful first-run B2. A B6 advantage must be demonstrated separately; it cannot be inferred from B5.

**Failure modes to preserve:** false clustering, overfragmentation, data leakage, unstable boundaries, incorrect aggregation, validator drift, and misleading simulations.

## 7. Method-Registry and Evidence-Package Contract

Each candidate or promoted method should carry at least:

```yaml
method_id: example.multi_center_ccc.v0
status: experimental  # experimental | validated | deprecated
parent_method_ids:
  - example.global_ccc.v0
  - example.metric_clustering.v0
problem_contract: path/to/specification
input_schema: path/to/schema
output_schema: path/to/schema
assumptions: []
known_failure_boundaries: []
implementation_ref: null
validator_ref: null
baseline_refs: []
probe_results: []
full_validation_results: []
transfer_results: []
confidence_model_ref: null
provenance:
  relay_piece: RP-001
  claim_ids: []
  dataset_versions: []
  code_commit: null
promotion_decision: pending
```

This is a proposed record shape, not an implemented schema. Validation evidence must point to reproducible artifacts rather than prose claims alone. Preserve rejected candidates with reasons, while controlling registry growth through deduplication and periodic consolidation.

## 8. Human-in-the-Loop and Autonomous Operation

Human expertise is one callable resource among others, but increasing its scoring cost must not suppress necessary oversight. A safer progression is:

1. **Human-guided:** human defines key gaps and accepts high-impact changes.
2. **Human-on-demand:** system performs low-risk, reversible work and escalates uncertainty or boundary violations.
3. **Bounded autonomy:** autonomous method updates occur only within tested scopes, with audit trails, rollback, and human authority to stop.

**Open question:** how should the system measure the *value of human intervention* rather than simply treating it as a cost? A useful experiment would compare fixed escalation thresholds with risk- and information-sensitive escalation.

## 9. PER-NODE to Callable System Intelligence

Operations Research, management science, decision theory, quality engineering, and related fields already contain mature optimization, forecasting, control, and validation methods. The RP-001 research opportunity is not to claim these methods were previously unstructured; it is to make their **cross-domain discovery, semantic compatibility, composition, testing, and evolution** more explicit and callable.

Three separate outcomes must be measured:

- **Node quality:** does each component solve its own contract?
- **Path quality:** does the composition preserve semantics and improve task outcomes?
- **System evolution:** does feedback improve future method choice or construction?

A collection of strong nodes does not guarantee a strong system. Integration overhead, conflicting objectives, and invalid assumptions can erase gains.

## 10. Prioritized Handoff Packages

### Package A — CCC Contract and Counterexamples (P0)

**Deliverables:** formal CCC specification; five or more diagnostic cases; invariants; baseline evaluation script.  
**Exit criterion:** an independent implementer can determine whether a CCC result is valid without judging visual appearance.

### Package B — Feedback-to-Delta Localization (P0)

**Deliverables:** annotated ambiguous feedback set; competing gap diagnoses; localization trace format; scoring rubric.  
**Exit criterion:** measured improvement over direct unstructured revision on held-out cases.

### Package C — Pre-Confidence and Probe Calibration (P0)

**Deliverables:** candidate-feature dataset; prediction targets; calibration report; probe policy; cost accounting.  
**Exit criterion:** reproducible comparison against simple baselines, including failures and distribution shifts.

### Package D — Method Registry and Transfer (P0/P1)

**Deliverables:** versioned registry schema; promotion rules; case/path/method memory ablations; held-out transfer tasks.  
**Exit criterion:** demonstrated reusable benefit beyond memorizing the original CCC example.

### Package E — Cross-Disciplinary Callable Methods (P1)

**Deliverables:** two or three existing OR/management-science methods wrapped in typed APIs; semantic composition tests; validator ownership.  
**Exit criterion:** measurable end-to-end benefit with explicit limitations and integration costs.

## 11. Relay Submission Protocol

A follow-on Relay Piece should include:

1. **Parent and dependency IDs:** which RP-001 claims and residuals are addressed.
2. **Delta statement:** what changed, and why it was not already established.
3. **Evidence level:** design, hypothesis, illustration, validated, rejected, or superseded.
4. **Artifacts:** specifications, datasets, code versions, seeds, validators, and results where relevant.
5. **Comparators:** relevant baselines, ablations, and counterexamples.
6. **Boundary:** known limitations, uncertainty, and conditions under which results may fail.
7. **Relay request:** concrete next work that another researcher or agent can undertake.

Prefer **append-only correction records** to silent rewriting. If a claim is overturned, link the new evidence and mark the earlier claim superseded while retaining its original wording and date.

## 12. Suggested Next Relay Pieces (Not Yet Created)

- **RP-002 — Feedback-to-Structural-Delta Localization:** focus on the inference from natural-language critique to method redesign.
- **RP-003 — Capability Tension Calibration and Probe Economics:** empirically evaluate extension/tension predictors and active testing.
- **RP-004 — Method Registry Promotion and Transfer:** compare case, path, method, and meta-method memory.
- **RP-005 — Callable OR/Management Method Integration:** evaluate Node–Path–System intelligence with established disciplinary methods.

These are planning labels only; they should not be treated as commitments or existing repository assets.

## 13. Relations to Other RP-001 Documents

- `../RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer.md` — main argument and research delta.
- `../examples/EX-001-Six-Brain-Unit-Method-Learning-Loop.md` — architecture walkthrough.
- `../examples/EX-002-Global-to-Multi-Center-CCC.md` — illustrative method-structure change.
- `../examples/EX-003-Pre-Confidence-and-Low-Cost-Probing.md` — confidence and probing framework.
- `CLAIMS-AND-EVIDENCE.md` — claim-level evidence status.
- `TESTABLE-HYPOTHESES.md` — falsifiable predictions and experiments.

The residual IDs in this file are a **handoff index** and are not asserted to be identical to hypothesis or claim IDs in sibling files. Crosswalks should be added only after checking those files directly.

## 14. Closing Position

RP-001's central research bet is that method learning can be engineered as a traceable sequence of **representation → localization → candidate generation → probing → execution → validation → abstraction → transfer**, without assuming that every participating AI or domain tool learns through the same internal mechanism.

Its most consequential unanswered question is not whether a system can produce a plausible new CCC workflow once. It is whether it can **reliably discover when that workflow is appropriate, validate it independently, learn its limits, and reuse or revise it on genuinely new tasks**.

The purpose of this file is to make that uncertainty actionable for future research and Collective Relay.
