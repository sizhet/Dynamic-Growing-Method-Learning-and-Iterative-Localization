# CLAIMS-AND-EVIDENCE — Research Claims, Evidence Boundaries, and Promotion Rules for DGML-IFL

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (research claims registry; no empirical effectiveness results reported)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `CLAIMS-AND-EVIDENCE.md`  
**Companions:** [README](README.md) · [GLOSSARY](GLOSSARY.md) · [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) · [OPEN-QUESTIONS](OPEN-QUESTIONS.md) · [VALIDATION-ROADMAP](VALIDATION-ROADMAP.md) · [STRUCTURAL-CLAIMS-REGISTRY](STRUCTURAL-CLAIMS-REGISTRY.md) (planned)

---

## Abstract

DGML-IFL explores whether explicit residual localization, consequential questioning, iterative falsification, and auditable method-path memory can improve the **selection and adaptation of methods on future tasks**. The architecture also proposes bounded method-graph growth, evolving control policies, recursive learning, and collective relay. These are research propositions, not demonstrated performance results. This document provides a claim-by-claim ledger that separates (a) definitional or design claims, (b) mathematical or conditional propositions, (c) experimentally testable effectiveness hypotheses, and (d) deployment and transfer claims. Each entry identifies its evidence presently available, the evidence still required, a decisive counterexample or failure condition, and the permitted wording at release time.

**Release rule:** Design completeness is not empirical validation. A generated specification is not a working implementation. A stored Calling Path is not proof of method learning. A successful local experiment is not proof of general transfer.

## 1. Scope, Audience, and Evidence Discipline

This register governs claims made in the README, Research series, SPEC contracts, CASE laboratories, Extensions, diagrams, release notes, and ResearchGate materials. It is intended for authors, reviewers, independent experimenters, and receiving agents in a Collective Relay process. Its purpose is to prevent rhetorical escalation as material passes from a research hypothesis to an engineering proposal to a publication abstract.

The present artifact set establishes **articulated research constructs and proposed test protocols**. It does not, by itself, establish that the proposed system is implemented, faster, more accurate, more general, safer, or more transferable than alternatives. A claim must be supported at the level of its own scope and quantifiers. In particular, results on a synthetic task cannot silently become claims about real-world investment decisions, software quality, human cognition, or all LLMs.

### 1.1 Claim types

| Type | Meaning | Evidence required for a strong assertion |
|---|---|---|
| **D — Definition / design** | A proposed construct, interface, or architectural decomposition | Coherent specification and cross-document consistency; implementation only if explicitly claimed |
| **M — Mathematical / conditional** | A proposition true under declared assumptions | Derivation or proof, counterexample analysis, assumption audit |
| **H — Empirical hypothesis** | An expected improvement or difference | Preregistered controlled experiment, appropriate baseline, uncertainty estimates |
| **O — Observation** | A measurement obtained in a specific run | Traceable data, protocol, sample, code/version, reproducibility package |
| **T — Transfer / service** | Generalization across tasks, agents, domains, or deployments | Independent receiving-agent or cross-domain tests, failure and cost analysis |

**Rule:** “Defined,” “proposed,” and “specified” are acceptable for design artifacts. “Demonstrated,” “outperforms,” “learns,” “reliably,” and “generalizes” require the corresponding evidence and must be bounded to the tested setting.

### 1.2 Claim states

`PROPOSED` → `SPECIFIED` → `CONFORMANT` → `OBSERVED` → `VALIDATED-WITHIN-SCOPE` → `TRANSFER-VALIDATED` are **not automatic transitions**. Each state needs its own gate and independent review where applicable. `INCONCLUSIVE`, `CONTRADICTED`, `RETRACTED`, and `SUPERSEDED` are first-class outcomes. An architectural specification may be `SPECIFIED` without ever becoming an empirical `OBSERVED` claim.

### 1.3 Evidence categories

- **E-DESIGN:** repository text, diagrams, interfaces, thought experiments, and worked synthetic examples. Supports what has been proposed, not effectiveness.
- **E-PROOF:** independently checkable derivation under explicit assumptions. Supports only its mathematical scope.
- **E-CONFORMANCE:** executable tests of declared contracts, deterministic fixtures, schema validation, and audit logs. Supports contract compliance, not task advantage.
- **E-LOCAL:** controlled task-level measurements, matched baselines, blinded assessment, and uncertainty estimates.
- **E-LONGITUDINAL:** performance on later unseen tasks after frozen learning/policy updates; distinguishes learning from one-off search.
- **E-TRANSFER:** independent recipient or disjoint task-family replication, with scope boundaries.
- **E-OPERATIONS:** deployment audits, drift detection, rollback, privacy, reliability, and end-to-end costs.

No E-LOCAL, E-LONGITUDINAL, E-TRANSFER, or E-OPERATIONS evidence is asserted by this v0.1.0 document.

## 2. Validation Gates and Claim Promotion

The companion [VALIDATION-ROADMAP](VALIDATION-ROADMAP.md) defines the project-wide G0–G5 ladder. This register applies it as follows:

| Gate | What must exist | What may be claimed | What must **not** be inferred |
|---|---|---|---|
| **G0 — Defined** | Frozen construct, hypothesis, unit, endpoint, baseline, failure criteria | “A testable mechanism has been specified” | That a runtime exists or works |
| **G1 — Conformant** | Passing schema/control/termination tests, audit artifacts | “The prototype satisfies the declared contract in tested fixtures” | That it improves outcomes |
| **G2 — Local effectiveness** | Matched controlled evaluation, held-out data, costs, confidence intervals | “In the tested setting, the intervention changed the specified endpoint” | That method learning or transfer occurred |
| **G3 — Future-task method learning** | Frozen policies, temporal separation, memory ablations, future-task gains | “Within this scope, past episodes improved later method choice” | That results transfer across domains |
| **G4 — Independent transfer** | Independent recipients, disjoint task families, replayable RelayPackets | “This pattern transferred under stated recipient/task conditions” | That transfer is universal |
| **G5 — Service robustness** | Multi-domain adapters, operational failure audits, drift/revocation tests | “RISL met these measured service properties” | Unbounded autonomy, safety, or reliability |

**Promotion policy:** A claim cannot be promoted merely because more documentation was written, more examples were generated, a larger graph was constructed, or the same model re-evaluated its own output. Evidence should be independently assessable and address the claim's *actual* causal contrast.

## 3. Master Claim Ledger

**Current-state key:** `D/S` = design described / specified in research documents; `H` = untested empirical hypothesis; `M` = conditional mathematical claim requiring assumption check. None of the effectiveness claims below is marked empirically validated.

| Claim ID | Claim, narrowly stated | Type / state | Primary sources | Related hypotheses | Required evidence for promotion |
|---|---|---|---|---|---|
| **C-001** | Method learning can be operationalized as improved future method selection/adaptation, not merely current-task success | D / D/S | Research 001–002; SPEC-001 | H-008 | Explicit metrics and longitudinal trials |
| **C-002** | A RIFL loop can be specified as scope → residual → localization → question → evidence → decision → episode | D / D/S | Research 004; SPEC-002 | H-001–H-004 | G1 contract tests for a runtime |
| **C-003** | Explicit residual localization may improve verified defect discovery under matched budgets | H / H | Research 004; CASE-001 | H-001, H-017 | G2 blinded PRD/ERD trial |
| **C-004** | Selecting a consequential question may outperform unrestricted question volume | H / H | Research 004; EXT-004 | H-002, H-020 | G2 matched-token and human-cost trial |
| **C-005** | Iterative falsification may improve calibration and reduce unsupported model commitments | H / H | SPEC-002; EXT-004 | H-003–H-004 | G2 independent evidence audits |
| **C-006** | Calling Paths, Method Episodes, and Method Patterns are distinct representational objects | D / D/S | Research 005; SPEC-003 | H-005–H-008 | G1 schema and provenance tests |
| **C-007** | Calling Path memory may improve future choices beyond answer-only memory | H / H | Research 005; CASE-001 | H-005 | G3 capacity-matched held-out ablation |
| **C-008** | Preserving failed branches may improve avoidance of repeated errors | H / H | Research 005; EXT-002 | H-006 | G3 later-task negative-branch trial |
| **C-009** | A validated Method Pattern may transfer more reliably than an unfiltered heuristic | H/T / H | Research 005; EXT-003 | H-007, H-015 | G4 independent RelayPacket replication |
| **C-010** | Bounded Method Graph growth may offer better cost-adjusted outcomes than unbounded growth | H / H | Research 002; EXT-002 | H-009–H-010 | G2/G3 growth/branching ablations |
| **C-011** | Control Plane and Scoring Tree policies can be represented as versioned, reversible evolution proposals | D / D/S | EXT-001 | H-011–H-012 | G1 version, rollback, independent-judge tests |
| **C-012** | Evolving controllers may improve performance when evaluated by independent judges | H / H | EXT-001 | H-011 | G3 frozen-judge policy comparison |
| **C-013** | Explicit SI scaffolding may add value beyond equal-budget LLM-only reasoning | H / H | Research 003; CASE-001 | H-013 | G2 matched-model, matched-budget trial |
| **C-014** | LLM implicit method competence and SI explicit method representations are complementary research constructs | D / D/S | Research 003 | H-013 | Controlled bridging experiments; no internal-mechanism inference |
| **C-015** | Recursive decomposition may help identifiable task structures but harm others | H / H | EXT-003 | H-014 | G2 prespecified stratum interaction tests |
| **C-016** | RelayPackets can carry evidence, scope, version, failure history, and revocation metadata | D / D/S | SPEC-003; EXT-003 | H-015 | G1 interoperability tests |
| **C-017** | RISL can be specified as a residual/question/evidence/episode service layer | D / D/S | EXT-005 | H-016 | G1 API conformance and threat-model review |
| **C-018** | RISL may yield reusable value across multiple domains after adapter and audit costs | H/T / H | EXT-005 | H-016 | G5 independent multi-domain operational trials |
| **C-019** | A coarse card-counting summary may discard composition information relevant to prediction/decision | M/H / M | CASE-002 | H-018 | Explicit state mapping and exact-composition comparisons |
| **C-020** | Under ideal exchangeability, observed order adds no next-card information once exact remaining composition is known | M / M | CASE-002 | H-018 | Conditional probability derivation and simulation sanity tests |
| **C-021** | Patterns Counting can be investigated as representation discovery; incremental signal is not presumed | D/H / H | CASE-002 | H-018, H-021 | G2 null tests and held-out decision-value tests |
| **C-022** | Iterative investment-model falsification may improve robustness under time-valid evaluation | H / H | CASE-003 | H-019 | G2/G3 walk-forward tests net of costs and multiplicity |
| **C-023** | A question-selection policy may itself be a learnable method | H / H | EXT-004 | H-020 | G3 frozen-policy, unseen-task comparison |
| **C-024** | Learning when *not* to grow may reduce complexity without losing effectiveness | H / H | EXT-002; EXT-004 | H-021 | G3 growth/pruning ablations |
| **C-025** | Method-level residuals may be distinguishable from task-level residuals in a reliable taxonomy | H / H | EXT-004 | H-022 | Inter-rater agreement and predictive utility |
| **C-026** | Collective Relay requires evidence-boundary and revocation governance, not merely copying artifacts | D / D/S | Research 006; EXT-003 | H-015 | G1/G4 cross-recipient audit and rollback |
| **C-027** | A lightweight, staged implementation can test the decisive claims before a general recursive system is built | D / D/S | Research 006; VALIDATION-ROADMAP | H-001, H-005, H-018 | Execution of registered P0 tests |
| **C-028** | The proposed architecture may support a growing, compositional method-learning system | H / H | Research 002; EXT-001–005 | H-008–H-016 | G3–G5 cumulative independent evidence |

The ledger is intentionally conservative. For example, C-002 is a claim about **specifiability**; C-003 is a distinct claim about **effectiveness**. Neither implies the other.

## 4. Core Mechanism Claims: RIFL and Residual Localization

### C-002: A well-formed RIFL episode can be specified

**Supported now:** Research 004 and SPEC-002 describe a bounded state transition protocol. This is E-DESIGN. A plausible protocol is not evidence of working behavior.

**Required for G1:** A runnable implementation must enforce scope, residual provenance, question budget, evidence states, authorized decision updates, termination, and episode recording. Tests must include absent evidence, contradictory evidence, circular self-validation, invalid transitions, and exhaustion of budget.

**Potential falsifier:** The proposed state machine cannot consistently represent a necessary real workflow without ambiguous or unbounded transitions. **Response:** revise the contract and retain the failing fixture.

### C-003 and C-004: Better localization and better questions

**Hypotheses:** On unseen PRD/ERD tasks, residual-guided one-question rounds improve *verified decision-relevant defects found per unit cost* versus fixed checklists and budget-matched open-ended LLM review. Question count alone is not the primary outcome.

**Evidence required:** Ground-truth defect sets or blinded adjudication; matched information access; frozen prompt/policy versions; accounting for tokens, elapsed time, and human review; predeclared stopping rules; confidence intervals and adverse effects.

**Failure case:** More questions produce higher apparent recall but also higher false positives, review costs, or requirement churn. A credible report must publish these outcomes, not just successful examples.

### C-005: Falsification and evidence gates

A generated counterexample is a **candidate**. It becomes supporting or contradicting evidence only after source/time/provenance checks appropriate to the domain. A decision state should not be upgraded on model confidence alone. Evidence-gate effectiveness is tested by comparing unsupported promotions, time to decision, and reviewer burden.

**Prohibited leap:** “The system asks for counterexamples” → “the system reliably detects false assumptions.”

## 5. Method Memory Claims: Paths, Episodes, and Patterns

### C-006: Representational distinctions

- **Method Graph:** the set of available or proposed methods and their typed relations.
- **Calling Path:** a particular traversed sequence of decisions, invocations, branches, and revisions.
- **Method Episode:** a bounded, evidence-linked record of the task, path, decisions, and outcome.
- **Method Pattern:** a proposed abstraction from one or more episodes, carrying applicability, counterexamples, and validation state.

These are definitional distinctions; they do not require a performance experiment to be *proposed*. They do require G1 conformance tests before a software system claims to preserve them correctly.

### C-007: Calling Path memory beyond answer-only memory

**Decisive contrast:** Future-task method selection after training episodes with (A) no memory, (B) final-answer memory, (C) capacity-matched episode summaries, (D) full Calling Paths, and (E) verified Method Patterns. Keep the base model, accessible task facts, memory/token budget, retrieval policy, and evaluation rules comparable.

**Primary endpoint:** Prespecified held-out future-task performance **net of memory/retrieval cost**, preferably including correctness of method selection rather than answer quality alone.

**Confounds:** Larger memory capacity, richer task-specific facts, leakage of target tasks, retrieval tuning on the test set, and human curation that differs between arms.

**Disconfirming result:** Calling Paths offer no reproducible improvement over equally informative compressed summaries. **Consequence:** narrow the claim to the useful compressed information; do not insist that full paths are essential.

### C-008 and C-009: Failure branches and validated patterns

Preserving a failed branch may prevent repeat mistakes, but may also anchor a system to outdated negative evidence. Pattern promotion therefore requires explicit counterexample retention, versioning, scope limits, independent evaluation, and revocation on drift. A pattern that helps the originating agent but fails on a new recipient is **not** transfer-validated.

## 6. Dynamic Growth, Composition, and Control Claims

### C-010: Graph growth must earn its complexity

A larger graph is not an improved method. Compare bounded-growth, unbounded-growth, and fixed-graph baselines under matched resource budgets. Report cost-adjusted task quality, branch utility, search overhead, maintenance burden, and rollback frequency. Track rejected growth proposals as evidence of a possible *negative-growth skill*.

### C-011 and C-012: Evolving controllers need an external judge

The control plane may propose changes to priorities, thresholds, question scoring, or branch policies, but the proposed controller must not unilaterally rewrite the metric used to declare its own success. Freeze evaluation sets and scoring rules, maintain an independent judge, and preserve previous versions for rollback. Without these controls, apparent gains can be metric gaming.

### C-015: Recursive methods are conditional

Recursion adds coordination and interface costs. Predefine task strata where decomposition should help and strata where it may not. A valid result can be “beneficial only for separable tasks above a complexity threshold.” Do not claim that recursion is universally superior.

## 7. LLM–SI Bridge: What Can and Cannot Be Claimed

**C-014 is an architectural hypothesis about complementary roles**, not an assertion about the exact internal representations learned by a particular LLM. LLMs may exhibit implicit method competence through task performance, while SI proposals aim to make selection, evidence, and method-path memory more explicit and auditable.

A credible C-013 test must compare the same underlying model with (1) ordinary prompting, (2) longer reasoning / extra inference budget, (3) structured checklists, and (4) RIFL/SI scaffolding under matched total budgets. Report both successes and cases where explicit scaffolding creates friction or degrades performance.

**Prohibited leap:** “The LLM behaved as if it used a method” → “the model internally stores our Method Graph or RIFL algorithm.” Such internal claims require separate mechanistic evidence.

## 8. Case-Specific Evidence Boundaries

### 8.1 CASE-001 — PRD/ERD engineering meetings

**Permitted now:** A synthetic worked example and experimental design illustrate how RIFL might uncover hidden requirements, failure states, and entity-relationship ambiguities.

**Not permitted now:** “RIFL prevents production defects,” “outperforms engineering teams,” or “reduces incidents by a known percentage.”

**Minimum evidence:** Blinded review of held-out specifications, ground-truth/adjudicated defects, cost-adjusted yield, false-positive and churn rates, and replicable meeting transcripts.

### 8.2 CASE-002 — Patterns Counting method discovery

The mathematical distinction is critical. Suppose a finite deck has remaining rank counts \(n_1,\ldots,n_k\), total \(N=\sum_i n_i\), and is sampled uniformly without replacement. Then

\[
P(X_{t+1}=i\mid n_1,\ldots,n_k,\text{observed order})=\frac{n_i}{N}.
\]

Under these assumptions, the **order of already observed cards** provides no additional information about the next card once exact remaining composition is known. A coarser running-count statistic may discard useful composition information, and richer patterns may recover some of that lost information. Patterns can also matter under explicitly non-exchangeable dealing/shuffling processes, but those assumptions must be tested rather than inferred from anecdotal sequences.

**Required tests:** exact-composition null, shuffled-order permutation control, held-out prediction calibration, decision utility net of complexity, and non-exchangeable positive controls. Prevent lookahead into future cards.

**Not permitted:** “Patterns Counting necessarily beats Card Counting,” or “historical order creates new predictive information under ideal exchangeability.”

### 8.3 CASE-003 — Investment-model iterative falsification

A model that generates persuasive counterarguments is not necessarily predictive or profitable. Evaluate on point-in-time data with realistic publication lags, walk-forward separation, transaction costs, survivorship controls, multiple-testing corrections, and predeclared robustness endpoints. Independent out-of-sample evaluation must be kept separate from iterative model tuning.

**Not permitted:** “RIFL beats the market,” “LLM confidence predicts returns,” or “more local counterexamples imply positive risk-adjusted alpha.”

**Potential positive bounded claim:** “On the specified historical tasks, the intervention reduced a preregistered model error or improved calibration after costs and leakage checks.”

## 9. Collective Relay and RISL Service Claims

### C-016 and C-026: Relay is a governed evidence transfer

A RelayPacket should include the originating claim and method IDs, contract versions, evidence pointers, applicability boundaries, known failures, validation state, licensing, and revocation channels. G1 tests establish that the packet is well formed; G4 tests establish whether an independent recipient can reproduce value.

### C-017 and C-018: RISL is a proposal, not an operating service

The RISL extension specifies a possible residual/question/evidence/episode service boundary. Claiming a service exists requires an actual implementation. Claiming service *value* requires multi-domain trials that count adapter construction, evidence verification, maintenance, false positives, and governance overhead. Sensitive or high-stakes deployments require domain-specific controls; the conceptual architecture does not establish safety.

**Service failure conditions:** incompatible domain semantics, inability to verify evidence, excessive review cost, leakage across tenants, failure to revoke bad patterns, or unreliable stop/rollback behavior.

## 10. Claim-to-Hypothesis Crosswalk

The 22 hypotheses in [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) are not themselves empirical findings.

| Hypothesis | Corresponding claim(s) | Minimum decisive test |
|---|---|---|
| H-001 | C-003 | Verified defect yield, matched budgets |
| H-002 | C-004 | Consequential-question versus volume ablation |
| H-003 | C-005 | Calibration and churn under falsification |
| H-004 | C-005 | Unsupported-promotion audit |
| H-005 | C-007 | Capacity-matched Calling Path memory ablation |
| H-006 | C-008 | Future-task repeated-error avoidance |
| H-007 | C-009 | Validated versus unfiltered patterns |
| H-008 | C-001, C-028 | Frozen-policy longitudinal improvement |
| H-009 | C-010 | Bounded versus uncontrolled graph growth |
| H-010 | C-010 | Servo-branching resource allocation |
| H-011 | C-012 | Independent-judge controller evolution |
| H-012 | C-011 | Semantic contract and composition failures |
| H-013 | C-013, C-014 | Matched-budget LLM-only versus SI scaffold |
| H-014 | C-015 | Recursive decomposition by task stratum |
| H-015 | C-009, C-016, C-026 | Independent RelayPacket transfer |
| H-016 | C-017, C-018 | Multi-domain RISL cost/benefit trial |
| H-017 | C-003 | PRD/ERD hidden-requirement discovery |
| H-018 | C-019, C-020, C-021 | Composition-sufficiency null and positive controls |
| H-019 | C-022 | Time-valid investment robustness evaluation |
| H-020 | C-004, C-023 | Learned next-question policy on unseen tasks |
| H-021 | C-010, C-024 | Learning to avoid unhelpful growth |
| H-022 | C-025 | Residual taxonomy reliability and utility |

## 11. Primary Sources and Artifact Traceability

The links below are to **repository-authored research proposals**, not external empirical corroboration. A future empirical source must be listed separately with dataset, run ID, evaluator, and date.

| Claim family | Research source | Contract / case / extension |
|---|---|---|
| Vision and learning definition | [Research 001](research/DGML-IFL-001-Research-Vision-and-Scope.md), [Research 002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) | [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) |
| LLM–SI bridge | [Research 003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md) |
| RIFL | [Research 004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) | [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) |
| Path and episode memory | [Research 005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) | [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) |
| Lightweight validation and relay | [Research 006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md) | [VALIDATION-ROADMAP](VALIDATION-ROADMAP.md) |
| Control and graph evolution | [EXT-001](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md) | [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) |
| Recursive and collective | [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) | [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md) |
| Residual service | [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) | [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) |
| Domain tests | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md), [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md) | [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md) |

The six architecture figures are indexed in [FIGURE-INDEX](FIGURE-INDEX.md). Figures communicate structure; they are E-DESIGN, never E-LOCAL or E-TRANSFER.

## 12. Prioritized Evidence Collection: Smallest Decisive Experiments

### P0-A — One-question RIFL in PRD/ERD review

**Claims:** C-003–C-005. **Design:** randomized, held-out requirements documents with adjudicated defects; fixed checklist, open LLM, and one-question RIFL arms. **Primary outcome:** verified consequential defects per normalized review cost. **Stop/narrow condition:** no advantage or excess false-positive burden. **Deliverables:** registration, blinded rubric, traces, negative cases.

### P0-B — Calling Path memory ablation

**Claims:** C-007–C-009. **Design:** freeze training episodes and future tasks; equalize memory/retrieval budget; compare no memory, answer-only, episode summary, full paths, and validated patterns. **Primary outcome:** later-task method-selection success net of cost. **Stop/narrow condition:** no reproducible improvement over equally informative summaries. **Deliverables:** split manifest, memory snapshots, retrieval logs, held-out results.

### P0-C — Patterns Counting information sufficiency

**Claims:** C-019–C-021. **Design:** ideal exchangeable deck null, coarse-count information-loss case, and explicitly non-exchangeable positive-control process. **Primary outcome:** held-out conditional prediction/decision improvement relative to exact composition. **Stop/narrow condition:** spurious improvement on the exchangeable null or leakage. **Deliverables:** simulator seeds, probability derivation, permutation tests, calibration curves.

### P1 — Evidence gates and evolving controllers

**Claims:** C-005, C-010–C-012, C-023–C-025. **Design:** independent evidence audits; fixed versus evolved controllers; bounded versus unbounded growth; frozen evaluation. **Primary outcome:** validated quality and error rate net of computation and governance costs. **Stop/narrow condition:** metric gaming, uncontrolled growth, or unverified promotions.

### P2 — Relay and service pilots

**Claims:** C-009, C-016–C-018, C-026. **Design:** independent receiving agents and at least two domain adapters with preregistered costs. **Primary outcome:** independently reproduced task benefit and operational conformance. **Stop/narrow condition:** transfer failure or adapter costs overwhelming local gains.

### P3 — Investment-model stress test

**Claim:** C-022. **Design:** time-valid walk-forward and independent held-out tests; multiple-testing and realistic cost controls. **Primary outcome:** preregistered robustness metric, not an ex-post best backtest. **Stop/narrow condition:** lookahead, selection bias, nonrobust gains, or unbounded tuning.

## 13. Evidence Record Contract

Every empirical result should be represented by a machine-readable record. The following is an **illustrative empty record**, not a result:

```yaml
claim_id: C-007
hypothesis_ids: [H-005]
claim_type: empirical
state: PROPOSED
evidence_gate_target: G3
protocol_id: null
preregistration_uri: null
run_id: null
run_date_utc: null
dataset_id: null
split_manifest_sha256: null
implementation_commit: null
model_and_prompt_version: null
baseline_ids: []
primary_endpoint: future_task_method_selection_net_cost
sample_size: null
point_estimate: null
confidence_interval: null
statistical_analysis: null
negative_results: []
independent_evaluator: null
limitations: []
applicability_scope: null
artifact_uris: []
review_decision: NOT_EVALUATED
revocation_or_revalidation_trigger: null
```

For a mathematical proposition, replace statistical fields with assumptions, proof artifact, independent proof check, and counterexample search. For a design claim, attach a specification version and conformance results only when those results actually exist.

## 14. Claim Review, Conflict, and Revocation Workflow

1. **Register:** assign a stable `C-###` identifier, exact quantifiers, type, version, source, and falsifier.
2. **Freeze:** preregister endpoints, data splits, baselines, and decision thresholds before effectiveness evaluation.
3. **Collect:** store original observations, raw outputs, seeds, run environment, evidence provenance, and failed runs.
4. **Audit:** check leakage, source independence, cost accounting, multiple comparisons, and contract compliance.
5. **Decide:** promote only to the gate supported by evidence; otherwise mark `INCONCLUSIVE` or `CONTRADICTED`.
6. **Relay:** package the bounded claim and all relevant negative evidence; do not omit scope restrictions.
7. **Revalidate or revoke:** react to distribution shift, invalidated evidence, implementation changes, or contradictory independent replication.

Conflicting studies should remain visible. A favorable experiment does not delete a negative one; disagreements may arise from task distributions, budgets, evaluation leakage, different operational definitions, or real heterogeneity. Resolve these through stratified replications rather than averaging incompatible outcomes without explanation.

## 15. Recommended Wording for README, Abstracts, and Release Notes

| Unsupported wording | Evidence-aligned wording for v0.1.0 |
|---|---|
| “DGML-IFL learns methods” | “DGML-IFL proposes and operationalizes hypotheses for learning reusable methods” |
| “RIFL improves reasoning accuracy” | “RIFL is a proposed residual-guided falsification loop whose effects require controlled evaluation” |
| “Calling Paths are more important than nodes” | “Calling Path memory is a central, falsifiable hypothesis to be tested against answer-only and compressed-memory baselines” |
| “SI reveals how LLMs learn internally” | “SI offers an explicit external framework for studying and governing method-like behavior” |
| “Patterns Counting adds predictive information” | “Richer representations may recover information lost by coarse counts; under exact-composition exchangeability, observed order adds none” |
| “The system evolves better control policies” | “The framework specifies reversible control-policy evolution subject to independent evaluation” |
| “Collective Relay transfers intelligence” | “The framework proposes evidence-bound Method Pattern relay; transfer requires independent replication” |
| “RISL works across domains” | “RISL is a proposed service architecture with multi-domain validation outstanding” |
| “Investment falsification creates alpha” | “Investment-model robustness is a proposed stress test with strict time-valid evaluation requirements” |

**Recommended short public statement:**

> DGML-IFL v0.1.0 is a specification-first research program for residual-guided, evidence-audited, dynamically growing method learning. It proposes a RIFL loop, Method Episode and Calling Path memory, bounded method-graph evolution, and Collective Relay. The repository provides hypotheses, contracts, cases, and validation plans; it does not claim empirical superiority or cross-domain transfer without independent testing.

## 16. Common Evidence Failures and Countermeasures

| Failure | How it creates false confidence | Required countermeasure |
|---|---|---|
| Illustrative case presented as a measured result | Narrative plausibility masquerades as data | Label synthetic examples and retain raw evaluations |
| Same LLM generates and judges a claim | Correlated errors and self-confirmation | Independent evaluator, external evidence, blinded rubric |
| More tokens in intervention arm | Compute advantage masquerades as method gain | Match and report total inference/review budgets |
| More stored facts in path-memory arm | Information volume masquerades as path value | Capacity- and retrieval-matched ablations |
| Post-hoc selection of successful tasks | Selection bias | Frozen holdouts and preregistration |
| Repeated tuning on test set | Adaptive overfitting | Separate development, validation, final test |
| Failure branches erased | Inflated success rate and poor transfer | Immutable episode ledger, explicit negatives |
| Controller changes its own judge | Metric gaming | Independent frozen evaluator and rollback |
| Non-exchangeable pattern asserted without mechanism | Spurious sequence prediction | Exact-composition null and permutation controls |
| Investment backtest uses future information | Lookahead and survivorship bias | Point-in-time datasets, realistic lags, walk-forward |
| Recipient copies a pattern without verifying scope | False transfer claims | Independent receiving-agent trial and revocation |
| Conformance test mistaken for outcome proof | Correct plumbing mistaken for usefulness | Separate G1 from G2–G5 gates |

## 17. Independent Reviewer Checklist

Before endorsing an effectiveness claim, the reviewer should be able to answer **yes** to each applicable question:

- Is the claim's unit, population, task distribution, and time horizon explicit?
- Is the current claim type and evidence gate visible?
- Is the hypothesis preregistered with a falsifiable primary endpoint?
- Are baselines strong and resource-matched?
- Is the evaluator independent from the method generator?
- Is the evaluation held out, time-valid, and protected against leakage?
- Are uncertainty intervals, negative outcomes, and implementation costs reported?
- Are task performance, method learning, and transfer kept distinct?
- Are Calling Path benefits compared against equal-capacity alternative memories?
- Are control changes versioned and independently judged?
- Are all known counterexamples and applicability boundaries retained?
- Can another researcher reconstruct the run from supplied artifacts?
- Does public-facing language match the highest justified evidence gate?

A “no” does not always invalidate a study; it limits the claim that may be drawn from it.

## 18. Structural Claims Registry Interface

This file is the **epistemic and evidence-facing register**. The companion `STRUCTURAL-CLAIMS-REGISTRY.md` (planned at the time of this document) should hold finer-grained structural assertions about invariants, object relations, graph edits, calling-path semantics, and cross-document dependency contracts. Avoid duplicating status authority: structural claim entries should reference `C-###` when they imply empirical value, and empirical claims should cite structural prerequisites.

Suggested mapping:

```yaml
structural_claim_id: SC-XXX
related_claim_ids: [C-006, C-010]
structural_assertion: "A Method Episode references a versioned Calling Path"
required_contract: SPEC-003
conformance_fixture: null
empirical_value_claim: C-007
status: SPECIFIED
```

This mapping keeps a **structural invariant** distinct from the **empirical benefit** hypothesized to follow from it.

## 19. Explicit Leftovers and Unresolved Evidence Questions

1. **Method learning definition:** Which future-task metrics distinguish policy learning from memorization, extra inference, or favorable task sampling?
2. **Memory equivalence:** What is a fair capacity metric for full paths versus compressed summaries with different retrieval characteristics?
3. **Residual ontology:** Can method-level residuals be reliably annotated across heterogeneous domains?
4. **Question value:** Can the marginal value of a question be estimated without leaking evaluator feedback into the learner?
5. **Growth economics:** How should complexity, latency, maintenance, and reviewer attention be priced into graph evolution?
6. **Mathematical boundaries:** Which non-exchangeable sequence mechanisms are identifiable from available observations in CASE-002?
7. **External validity:** How far do synthetic and document-review gains carry into production engineering?
8. **Investment data:** Which public point-in-time datasets and lag rules support a truly independent study?
9. **Relay governance:** How should a downstream recipient propagate later retractions or narrowed scopes?
10. **RISL operations:** What minimum evidence service can be useful without exposing sensitive data or over-automating consequential decisions?
11. **Independent replication:** Who can serve as a genuinely independent evaluator, and how should shared model contamination be controlled?
12. **Evidence maintenance:** What review cadence should demote stale or contradicted patterns?

These leftovers are part of the release, not defects to conceal. A negative result that narrows a claim can be a substantive research contribution.

## 20. Conclusion

DGML-IFL v0.1.0 provides a structured research program for learning *how to solve future problems* through residual localization, consequential questioning, falsification, path memory, and controlled method evolution. Its current support is **conceptual and specification-level**. The next scientific step is not to declare a general method learner, but to test the smallest discriminating hypotheses: whether RIFL finds more consequential defects under matched budgets, whether Calling Path memory improves later method selection beyond compressed memory, and whether richer pattern representations pass mathematically sound null tests. Claims should grow only when independent evidence warrants them; when evidence fails, the claim must shrink, branch, or be retired.

---

## Document Governance

- **Document ID:** DGML-IFL-CLAIMS-AND-EVIDENCE-001
- **Version:** 0.1.0
- **Authors:** Sizhe Tan & GPT-Obot
- **License:** Apache-2.0
- **Claim IDs:** `C-001`–`C-028` are stable within v0.1.0; do not silently renumber.
- **Update policy:** Add evidence with immutable run identifiers and timestamps; preserve superseded wording, negative findings, and retractions.
- **Related documents:** `TESTABLE-HYPOTHESES.md`, `OPEN-QUESTIONS.md`, `VALIDATION-ROADMAP.md`, `BASELINES-AND-RELATED-WORK.md` (planned), `STRUCTURAL-CLAIMS-REGISTRY.md` (planned).
- **Research status:** Specification-first proposal. No experimental superiority, longitudinal method learning, cross-task transfer, or deployed RISL effectiveness is claimed.
