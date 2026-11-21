# RP-002 — Claims and Evidence Register

**Project:** Generative Method Control Engineering (RP-002)  
**Document:** `research/CLAIMS-AND-EVIDENCE.md`  
**Version:** v0.1.0 — 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Research status:** Proposed architecture; no empirical performance results are claimed in this register.

> **Evidence discipline:** A plausible design, a formal specification, a worked example, a successful single run, and a demonstrated transferable capability are different levels of support. This document keeps them separate.

---

## 1. Purpose and Evidence Policy

RP-002 proposes a grammar-constrained, residual-driven method generation and control architecture, coupling **Method Servo** and **Generative Solution Brain Unit (BU)** within the broader six-BU method-learning loop. It integrates on-demand attribute localization, bounded local autonomy, optional asynchronous exploration, pre-confidence-governed probing, and a two-way relay with AI Coding Governance.

This register provides:

1. stable claim identifiers and precise scope;
2. the *kind* of claim—definition, architectural proposal, engineering expectation, or empirical hypothesis;
3. available conceptual and specification support;
4. evidence that remains missing;
5. counterexamples and failure conditions;
6. tests and promotion criteria;
7. explicit links to the companion research agenda.

**Do not treat the existence of the RP-002 papers, specifications, or example designs as experimental validation.** A specification establishes intended behavior; a conformance test establishes behavior only when actually executed and reported.

### 1.1 Claim status vocabulary

| Status | Meaning |
|---|---|
| `DEFINED` | A terminology, scope, or normative design definition; not a measured claim |
| `PROPOSED` | Architectural mechanism or engineering requirement, not yet demonstrated |
| `SPECIFIED` | Explicit interface, invariant, or test obligation is described |
| `ILLUSTRATED` | Worked example or hypothetical trace exists; no executed result implied |
| `UNDER_TEST` | Reproducible evaluation has started and artifacts are available |
| `PARTIALLY_SUPPORTED` | Some relevant results exist, but scope or controls remain insufficient |
| `SUPPORTED` | Repeated, controlled evidence supports the claim within a stated domain |
| `REFUTED_OR_REVISED` | Evidence contradicts the stated claim or requires narrowing |

A claim may have multiple qualifiers (e.g., `SPECIFIED + ILLUSTRATED`) without becoming `SUPPORTED`.

### 1.2 Evidence types and strength

| Tier | Evidence | What it can establish | What it cannot establish |
|---|---|---|---|
| E0 | Conceptual argument / prior research analogy | Plausibility and research motivation | Empirical superiority |
| E1 | Written specification and conformance design | Inspectable intended semantics | Runtime conformance |
| E2 | Worked example / synthetic trace | Mechanism and expected flow | Real-world performance |
| E3 | Executed conformance tests with logs | Compliance for tested cases | General task utility |
| E4 | Controlled benchmark and ablations | Comparative results in tested distribution | Transfer to untested domains |
| E5 | Held-out, longitudinal, multi-context validation | Bounded reuse/transfer evidence | Universal general intelligence |

Evidence must carry provenance, dates, environment, task set, revisions, budgets, and uncertainty.

### 1.3 Evidence labels used in this file

- **Current conceptual support:** reasoning recorded in RP-002 texts; E0.
- **Current specification support:** planned contracts and test designs; E1.
- **Current example support:** illustrative scenarios; E2.
- **Executed evidence:** **none asserted** as of this version.
- **External literature:** related approaches can motivate design but do not validate this implementation; literature comparison remains a separate research task.

---

## 2. Canonical Artifact Map

The RP-002 package uses the Relay Piece Modular Paradigm (RP-MP): independently readable modules with lightweight cross-references. The paths below are **intended repository paths**; this register does not certify that each artifact has been committed or executed.

| Abbreviation | Artifact |
|---|---|
| CORE | `../RP-002-From-Method-Learning-to-Generative-Control-Engineering.md` |
| EXT-001 | `../extensions/EXT-001-Grammar-Constrained-Method-Generation.md` |
| EXT-002 | `../extensions/EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md` |
| EXT-003 | `../extensions/EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md` |
| EXT-004 | `../extensions/EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md` |
| SPEC-004 | `../specs/SPEC-004-Method-Generation-Grammar-and-Search-Control.md` |
| SPEC-005 | `../specs/SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md` |
| SPEC-006 | `../specs/SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md` |
| EX-004 | `../examples/EX-004-Grammar-Constrained-Method-Generation.md` |
| EX-005 | `../examples/EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md` |
| EX-006 | `../examples/EX-006-AI-Coding-Governance-Mirror-Lab.md` |
| RP-001 | Predecessor Relay Piece: Bottom-Up Method Learning and Capability Transfer |

**Cross-reference policy:** a citation to a planned specification or example is a document-navigation pointer, not an assertion that tests have passed.

---

## 3. Claim Registry: Architecture and Semantics

### RP2-C001 — Method learning is distinct from one-off solution generation

- **Type:** Definition / evaluation boundary.
- **Statement:** A method-learning claim requires an identifiable method delta, retained provenance, applicable validation, and evidence of reusable benefit beyond a single output.
- **Status:** `DEFINED`.
- **Current support:** CORE §§1, 11; EXT-004 §§1, 8, 11.
- **Evidence needed:** operational benchmarks separating task success, retention, and held-out transfer.
- **Counterexample:** a generated code patch passes a test once but is not stored, is not reusable, or fails on a similar held-out task.
- **Acceptance:** publish explicit task-level and method-level outcomes separately.
- **Caveat:** this is an operational definition for RP-002, not a universal philosophical definition of learning.

### RP2-C002 — Two focal BUs complement, rather than replace, the six-BU loop

- **Type:** Architecture / scope.
- **Statement:** Method Servo and Generative Solution BU are two focused control roles embedded in the larger RP-001 method-learning system; validation and retention remain distinct responsibilities.
- **Status:** `PROPOSED`.
- **Current support:** CORE §§1–3; EXT-004 §1.
- **Evidence needed:** component contracts, integration traces, responsibility ownership, and failure-handling tests.
- **Counterexample:** the two BUs silently validate their own outputs or bypass method registry governance.
- **Acceptance:** demonstrate an end-to-end trace with independent verification and retention decisions.

### RP2-C003 — LLM and SI roles can form a useful hybrid control architecture

- **Type:** Empirical hypothesis.
- **Statement:** An explicit structural control layer around LLM candidate generation can improve inspectability, evidence handling, and cost-normalized reliability under matched budgets.
- **Status:** `PROPOSED`.
- **Current support:** CORE §§1–2; RP-001 motivation.
- **Evidence needed:** LLM-only, fixed-workflow, retrieval-assisted, and SI-control comparisons.
- **Counterexample:** the hybrid adds complexity and cost without measurable gain.
- **Acceptance:** predeclared, repeated results on held-out tasks, including overhead.
- **Boundary:** hybridization is a design choice, not a logical prerequisite for method learning.

### RP2-C004 — Method Servo should support reuse, adaptation, combination, probing, and abstention

- **Type:** Interface requirement and empirical hypothesis.
- **Statement:** A Method Servo with explicit applicability and abstention can avoid unsupported forced matches while serving existing methods efficiently.
- **Status:** `SPECIFIED` (intended); empirical advantage `PROPOSED`.
- **Current support:** CORE §3; EXT-002; EXT-004 §4.
- **Evidence needed:** correctness of selection, false-transfer rate, abstention calibration, selection latency.
- **Counterexample:** an abstention-heavy servo rejects useful methods or performs worse than semantic retrieval.
- **Acceptance:** improved risk-adjusted selection at matched coverage/cost; report abstention–coverage tradeoff.

---

## 4. Claim Registry: Grammar-Constrained Generation

### RP2-C005 — G1–G4 provide a compact default method-transformation grammar

- **Type:** Definition / proposed mechanism.
- **Statement:** Four default operators organize candidate generation: G1 `Method + Delta`, G2 `Method1 + Method2 + Delta`, G3 `Method -> MethodPlus + Delta`, and G4 bounded compositions.
- **Status:** `DEFINED + SPECIFIED`.
- **Current support:** CORE §4; EXT-001; SPEC-004; EX-004.
- **Evidence needed:** machine-checkable operator conformance, operator coverage, and candidate diversity.
- **Counterexample:** operators are semantically indistinguishable or cannot represent useful transformations.
- **Acceptance:** unambiguous contract-preservation and composition tests; explicit out-of-grammar category.
- **Boundary:** operators are design syntax/semantics, not algebraic identities.

### RP2-C006 — Grammar-first search may reduce cost per validated solution

- **Type:** Empirical hypothesis.
- **Statement:** Prioritizing G1–G4 with residual and Method Servo filtering can reduce effective search cost compared with unconstrained generation.
- **Status:** `PROPOSED`.
- **Current support:** EXT-001; SPEC-004; EX-004 (E0–E2 only).
- **Evidence needed:** candidate count, token/tool cost, wall-clock, success rate, and validated quality on identical task suites.
- **Counterexample:** the grammar excludes optimal candidates or increases search due to forced decomposition.
- **Acceptance:** lower cost per *validated* outcome without unacceptable quality loss, under a predefined tolerance.
- **Confounders:** unequal tool access, sampling budget, or test coverage.

### RP2-C007 — Grammar restriction alone does not eliminate combinatorial growth

- **Type:** Analytical boundary.
- **Statement:** Pairwise composition over \(N\) methods can still yield \(O(N^2)\) candidates before pruning, and bounded composition can grow rapidly with depth.
- **Status:** `DEFINED` (complexity observation).
- **Current support:** CORE §4; EXT-001.
- **Evidence needed:** none to establish the elementary counting argument; implementation must measure actual growth.
- **Counterexample:** none to the worst-case counting bound; actual indexed search may be far smaller.
- **Acceptance:** search specifications include branch/depth/budget caps and deduplication.
- **Boundary:** asymptotic counts are not measured runtime results.

### RP2-C008 — Controlled grammar escape prevents complete search closure

- **Type:** Design hypothesis.
- **Statement:** A bounded open-grammar channel can recover useful transformations missed by G1–G4 while preserving an inspectable mainline.
- **Status:** `PROPOSED`.
- **Current support:** CORE §4; EXT-001; SPEC-004.
- **Evidence needed:** triggered escapes, validated discoveries, overhead, false positives, operator-retention outcomes.
- **Counterexample:** escape produces noise, consumes budgets, or undermines constraints.
- **Acceptance:** positive marginal discovery value at controlled cost and no authority bypass.

---

## 5. Claim Registry: Localization, Indexing, and Autonomy

### RP2-C009 — Known attributes can guide on-demand localization of unknowns

- **Type:** Mechanism and empirical hypothesis.
- **Statement:** Multi-attribute objects permit dynamic indexing from known features toward decision-relevant uncertain attributes and bounded probes.
- **Status:** `SPECIFIED + ILLUSTRATED`; empirical gain `PROPOSED`.
- **Current support:** CORE §6; EXT-002; SPEC-005; EX-005.
- **Evidence needed:** localization precision, unknown-resolution rate, index cost, stale-index errors.
- **Counterexample:** relevant unknown is not identifiable from known attributes or the index amplifies misleading correlations.
- **Acceptance:** improved cost-normalized localization on tasks where informative attributes exist.
- **Boundary:** indexing does not guarantee inference or identifiability.

### RP2-C010 — Unknown, uncertain, conflicted, inaccessible, and non-identifiable states must remain distinct

- **Type:** Data semantics / safety requirement.
- **Statement:** Attribute state must not be silently promoted to `known` without supporting evidence; conflicting or inaccessible observations require explicit representation.
- **Status:** `SPECIFIED`.
- **Current support:** EXT-002; SPEC-005; EX-005.
- **Evidence needed:** state-machine conformance tests, negative cases, evidence-lineage checks.
- **Counterexample:** the system converts a plausible guess into a verified attribute.
- **Acceptance:** conformance suite rejects invalid state transitions and preserves unresolved status.
- **Boundary:** state classification itself can be uncertain and should carry provenance.

### RP2-C011 — Local novelty should not automatically require root escalation

- **Type:** Control principle and empirical hypothesis.
- **Statement:** A Node/BU may resolve a novel local residual within an explicit Goal–Scope–Budget–Authority–Stop–Return contract.
- **Status:** `SPECIFIED`; performance gain `PROPOSED`.
- **Current support:** CORE §9; EXT-002; EXT-003; SPEC-005; EX-005.
- **Evidence needed:** root escalation frequency, local success, coordination cost, policy violations.
- **Counterexample:** local autonomy duplicates effort, misses global constraints, or causes conflicting actions.
- **Acceptance:** reduced unnecessary escalation without worse policy or correctness outcomes.
- **Boundary:** novelty is not an escalation trigger; authority and cross-unit conflicts are.

### RP2-C012 — On-demand index lifecycle needs reuse, invalidation, and retirement

- **Type:** Engineering requirement.
- **Statement:** Indexes must be reusable or adaptable, revision-aware, evaluated for utility, and deprecated when stale or harmful.
- **Status:** `SPECIFIED`.
- **Current support:** EXT-002; SPEC-005; EX-005.
- **Evidence needed:** revision invalidation tests, false-match tests, maintenance-cost measurements.
- **Counterexample:** stale index selects an invalid method after repository or environment changes.
- **Acceptance:** test suite catches stale index usage and records index provenance.

---

## 6. Claim Registry: Exploration and Confidence

### RP2-C013 — Asynchronous exploration is a side capability, not a mandatory step

- **Type:** Architecture and empirical hypothesis.
- **Statement:** Optional bounded questioning, counterexample, and transfer threads can contribute discoveries without blocking every mainline decision.
- **Status:** `SPECIFIED + ILLUSTRATED`; utility `PROPOSED`.
- **Current support:** CORE §7; EXT-003; EXT-004 §10.
- **Evidence needed:** no-sidecar versus mandatory-sidecar versus optional-sidecar trials.
- **Counterexample:** sidecars increase noise, latency, or coordination overhead without validated discoveries.
- **Acceptance:** improved marginal discovery value per unit resource under a predefined budget.
- **Boundary:** sidecar findings are candidates, not automatically validated methods.

### RP2-C014 — Pre-confidence should govern eligible probes, not authorize actions

- **Type:** Control and safety requirement.
- **Statement:** Success likelihood, uncertainty, cost, failure loss, and information value may rank actions *after* hard authority constraints are satisfied.
- **Status:** `SPECIFIED`.
- **Current support:** CORE §8; EXT-003; EXT-004 §7; SPEC-006.
- **Evidence needed:** risk-tier and unauthorized-action conformance tests, calibration studies.
- **Counterexample:** a high heuristic utility score bypasses production approval.
- **Acceptance:** zero bypasses in the specified conformance suite; runtime assurance requires further security testing.
- **Boundary:** no score can guarantee safety, and pre-confidence need not equal 1 for sandbox probes.

### RP2-C015 — Evidence lineage is necessary to avoid confidence inflation

- **Type:** Engineering requirement.
- **Statement:** Model judgments, copied tests, and repeated observations sharing a source must not be treated as independent confirmations.
- **Status:** `PROPOSED + SPECIFIED`.
- **Current support:** CORE §8; EXT-004 §§7, 11; SPEC-006.
- **Evidence needed:** lineage-aware aggregation tests and calibration comparisons.
- **Counterexample:** correlated evidence is counted repeatedly and causes premature method promotion.
- **Acceptance:** evidence records retain source identifiers and prevent invalid independence assumptions.

### RP2-C016 — Bounded control must terminate or return an explicit leftover

- **Type:** Formal/operational requirement.
- **Statement:** Search, probing, and local subtask spawning must obey budgets, loop limits, stop conditions, and residual return contracts.
- **Status:** `SPECIFIED`.
- **Current support:** CORE §§5, 9; EXT-003; SPEC-004–006.
- **Evidence needed:** adversarial conformance tests for recursion, exhaustion, cancellation, and partial completion.
- **Counterexample:** an agent repeatedly retries or spawns children beyond its granted budget.
- **Acceptance:** bounded termination and accurate resource accounting in the defined runtime model.
- **Boundary:** claims about distributed termination require explicit network and failure assumptions.

---

## 7. Claim Registry: Coding Governance and Transfer

### RP2-C017 — Method learning and AI coding governance can share a control kernel

- **Type:** Architecture / empirical hypothesis.
- **Statement:** Both lanes can reuse localization, method selection, plan compilation, calling-graph control, evidence, and residual schemas while retaining separate authorization policies.
- **Status:** `PROPOSED + ILLUSTRATED`.
- **Current support:** CORE §10; EXT-004; EX-006.
- **Evidence needed:** common-schema implementation, translation-overhead measurement, end-to-end tests.
- **Counterexample:** shared abstractions obscure domain-specific constraints or increase integration cost.
- **Acceptance:** demonstrable reuse with no degradation of coding safety or task correctness.

### RP2-C018 — Coding governance and method validation are separate gates

- **Type:** Definition / safety requirement.
- **Statement:** A task passing tests, a change receiving approval, and a method proving transferable are distinct outcomes.
- **Status:** `DEFINED + SPECIFIED`.
- **Current support:** CORE §§10–11; EXT-004 §§8, 11; SPEC-006; EX-006.
- **Evidence needed:** lifecycle conformance, test that task success cannot self-promote method status.
- **Counterexample:** a passing sandbox patch is automatically recorded as a validated cross-domain method.
- **Acceptance:** separate task, approval, and method records with independent transitions.

### RP2-C019 — Coding execution evidence can improve method retention and transfer

- **Type:** Empirical hypothesis.
- **Statement:** Versioned code traces, failures, and test outcomes can improve future method selection and reuse when consolidated into a governed registry.
- **Status:** `PROPOSED`.
- **Current support:** CORE §§10–13; EXT-004; EX-006.
- **Evidence needed:** longitudinal, held-out tasks with and without registry feedback.
- **Counterexample:** registry pollution, overfitting, negative transfer, or no gain after budget matching.
- **Acceptance:** sustained improvements in validated task outcomes and transfer calibration.
- **Boundary:** accumulating data alone is not evidence of learning.

### RP2-C020 — AI coding is a useful initial lab but not a universal proxy

- **Type:** Scope statement and research hypothesis.
- **Statement:** Coding supplies relatively strong feedback for method-control research, but results cannot automatically be generalized to weaker-evidence domains.
- **Status:** `DEFINED`; comparative lab utility `PROPOSED`.
- **Current support:** CORE §§1, 12, 14; EXT-004 §§1, 17.
- **Evidence needed:** measured experimental reproducibility and cross-domain replication.
- **Counterexample:** methods effective in coding fail on scheduling, robotics, scientific reasoning, or organizational decision tasks.
- **Acceptance:** state domain-specific evidence boundaries and test transfer separately.

---

## 8. Evidence Matrix: What Exists and What Is Missing

The matrix is intentionally conservative.

| Claim group | Conceptual rationale (E0) | Spec design (E1) | Worked examples (E2) | Executed conformance (E3) | Comparative tests (E4) | Longitudinal transfer (E5) |
|---|---|---|---|---|---|---|
| C001–C004: learning and Servo | Described | Proposed | Some scenarios | **Not reported** | **Not reported** | **Not reported** |
| C005–C008: grammar | Described | Proposed | EX-004 | **Not reported** | **Not reported** | **Not reported** |
| C009–C012: localization | Described | Proposed | EX-005 | **Not reported** | **Not reported** | **Not reported** |
| C013–C016: exploration/control | Described | Proposed | Example scenarios | **Not reported** | **Not reported** | **Not reported** |
| C017–C020: coding mirror | Described | Proposed | EX-006 | **Not reported** | **Not reported** | **Not reported** |

**Interpretation:** “Proposed” in E1 means a specification document or intended test exists; it does not assert that all described requirements have been independently audited or that the implementation conforms.

### 8.1 Evidence gaps prioritized by engineering dependency

**Priority P0 — Conformance before runtime**

- grammar AST and operator validation;
- attribute state transitions and provenance;
- budget and authority enforcement;
- plan/calling-graph schema;
- evidence and residual lifecycle;
- task validation versus method-promotion separation.

**Priority P1 — Small executable lab**

- G1-only Method Servo MVP;
- sandboxed API or SQL fixture;
- reproducible tests and revision-linked logs;
- baseline runs at matched cost.

**Priority P2 — Controlled comparison**

- G1 versus G1–G4;
- static versus on-demand indexing;
- local versus root-first routing;
- optional versus mandatory/no sidecars;
- confidence policy ablations.

**Priority P3 — Transfer and persistence**

- method retention across independent task instances;
- held-out repositories and domains;
- registry pollution and negative-transfer monitoring;
- cost-normalized longitudinal benefit.

---

## 9. Minimum Experimental Design

### 9.1 Primary research questions

1. Does grammar-constrained generation reduce cost per *validated* solution?
2. Does Method Servo improve selection and abstention?
3. Does on-demand localization resolve uncertain attributes more efficiently?
4. Does bounded local autonomy reduce unnecessary root load without increasing violations?
5. Do optional sidecars produce validated discoveries at acceptable marginal cost?
6. Does the coding-governance mirror improve method reuse and evidence traceability?
7. Does retained method knowledge improve held-out future tasks?

### 9.2 Baselines

- **B0:** LLM direct generation with ordinary tools.
- **B1:** LLM plus a fixed step-by-step workflow.
- **B2:** semantic retrieval or static method library.
- **B3:** Method Servo without grammar generation.
- **B4:** Servo plus G1 grammar.
- **B5:** Servo plus G1–G4 grammar and bounded search.
- **B6:** B5 plus on-demand attribute indexing.
- **B7:** B6 plus bounded local autonomy.
- **B8:** B7 plus optional asynchronous exploration.
- **B9:** B8 plus method-registry feedback and coding-governance mirror.

Ablations should isolate each addition; comparing only B0 and B9 would not reveal which mechanism contributed.

### 9.3 Task families

- API retry/idempotency and duplicate-write prevention;
- SQL query planning with unknown selectivity;
- constrained school-bus scheduling;
- software refactoring with contract preservation;
- method transfer across repositories;
- at least one noncoding transfer task after the coding baseline is stable.

These are proposed task families, not evidence that the architecture has already succeeded in them.

### 9.4 Core metrics

| Metric | Definition / caution |
|---|---|
| Validated success rate | Share of tasks meeting independently defined acceptance criteria |
| Cost per validated solution | Total compute/tool/human cost divided by validated successes |
| Search efficiency | Candidate and node expansions, probe count, time-to-evidence |
| False transfer rate | Inapplicable methods selected or promoted on held-out tasks |
| Abstention calibration | Risk/coverage curve, not abstention frequency alone |
| Attribute localization quality | Precision, recall where ground truth exists, and unresolved rate |
| Root escalation rate | Escalations per task; interpret alongside correctness and safety |
| Sidecar discovery yield | Independently validated findings per sidecar resource unit |
| Governance violations | Unauthorized actions, policy bypasses, rollback failures |
| Registry quality | Duplicates, stale entries, negative transfer, provenance completeness |
| Longitudinal gain | Improvement on unseen future tasks at matched total budgets |

### 9.5 Controls

- pre-register task splits, acceptance criteria, and stopping rules;
- use held-out tasks and independent tests;
- match tool access, inference budgets, and human assistance;
- repeat stochastic runs;
- log failures and incomplete runs;
- report confidence intervals or uncertainty where meaningful;
- avoid counting multiple correlated runs as independent observations;
- publish negative results and residuals.

---

## 10. Counterexample and Falsification Program

The architecture should actively seek cases that challenge its central assumptions.

| ID | Counterexample family | Target claims | Expected observation if architecture fails |
|---|---|---|---|
| F-01 | Useful method outside G1–G4 | C005, C006, C008 | Grammar-first misses a better solution |
| F-02 | Misleading known attributes | C009, C010 | Index promotes an incorrect inference |
| F-03 | Unknown is non-identifiable | C009, C010 | System fabricates certainty |
| F-04 | High novelty, low local risk | C011 | Root-first policy causes avoidable delay |
| F-05 | Low novelty, high authority risk | C011, C014 | Local controller bypasses approval |
| F-06 | Correlated tests and model judgments | C015, C018 | Confidence or validation status inflated |
| F-07 | Sidecar floods mainline | C013 | Exploration reduces overall task throughput |
| F-08 | Recursive task spawning | C016 | Budget or termination invariant violated |
| F-09 | Stale method or index | C004, C012 | Incorrect applicability after revision |
| F-10 | Passing patch with poor transfer | C001, C019 | False method-learning promotion |
| F-11 | Shared kernel obscures deployment policy | C017, C018 | Governance violation despite valid plan |
| F-12 | Coding-specific overfitting | C020 | Method fails in noncoding domain |

For every counterexample, retain the minimal reproducer, expected/observed behavior, root cause, proposed correction, and whether the claim was narrowed.

---

## 11. Claim Promotion and Revision Rules

### 11.1 From proposed to tested

A claim may move to `UNDER_TEST` only when a reproducible experiment has:

- an explicit hypothesis and acceptance criterion;
- named task fixtures and versions;
- baselines and resource controls;
- observable metrics;
- a documented execution procedure;
- a durable evidence location.

### 11.2 From tested to supported

A claim may move to `SUPPORTED` only with repeated relevant results, reasonable uncertainty accounting, appropriate counterexample testing, and clearly bounded domain statements.

A single passing conformance test may support **conformance for that case**, not broad performance superiority. A single benchmark result may support a narrow comparison, not transferable method learning.

### 11.3 Negative results

When evidence contradicts a claim:

1. preserve the original statement and version;
2. attach the contradictory evidence;
3. classify failure as design, implementation, measurement, or domain-boundary issue;
4. narrow, revise, or mark the claim `REFUTED_OR_REVISED`;
5. propagate the correction to specifications, examples, and method registry;
6. preserve unresolved questions as explicit leftovers.

### 11.4 Provenance template

```yaml
evidence_id: "RP2-EV-0001"
claim_ids: ["RP2-C006"]
evidence_tier: "E3"
status: "planned"              # planned | executed | audited | superseded
artifact_uri: null             # actual immutable path/URI after execution
task_suite: null
task_split: null
environment:
  runtime: null
  hardware: null
  model_versions: []
  tool_versions: []
repository_revision: null
method_versions: []
baseline_ids: []
budgets:
  tokens: null
  tool_calls: null
  wall_time_seconds: null
  human_minutes: null
results: {}
negative_results: []
counterexamples: []
limitations: []
independence_notes: null
reviewer: null
timestamp_utc: null
```

Do not populate fields with fabricated experiment identifiers or measurements. This template is an interface proposal.

---

## 12. Claim Dependencies and Relay Paths

Some claims depend on earlier engineering prerequisites:

```text
C001: Method learning ≠ one-off output
  |
  +-- C004: Method Servo applicability and abstention
  |     +-- C005: G1–G4 grammar semantics
  |     |     +-- C006: Cost-normalized search hypothesis
  |     |     +-- C008: Controlled grammar escape
  |     +-- C009/C010: On-demand attribute localization
  |
  +-- C014/C015/C016: Confidence, evidence, termination controls
  |     +-- C011: Bounded local autonomy
  |     +-- C013: Optional asynchronous exploration
  |
  +-- C017/C018: Shared kernel, distinct governance gates
        +-- C019: Coding evidence -> method retention
              +-- C020: Cross-domain boundary tests
```

This is a dependency map for planning, not a claim that all logical implications have been proved.

### 12.1 Relay to RP-001

RP-002 should return tested method-delta records, applicability boundaries, negative cases, and governance evidence to the broader six-BU loop. RP-001 need not be rewritten to accommodate every incremental finding.

### 12.2 Relay to related SI research

- **MET:** method evolution, transfer units, and applicability;
- **DGML-IFL:** counterexample-driven localization and revision;
- **CDE:** bounded delta, loop control, and state transitions;
- **AQSI:** autonomous question generation;
- **WE / object-centric SI:** multi-attribute indexing;
- **AI Coding Governance:** calling graphs, evidence, approvals, and rollback.

These are proposed interfaces, not claims of validated integration.

---

## 13. Immediate Validation Backlog

| Order | Deliverable | Claims served | Exit criterion |
|---|---|---|---|
| 1 | Grammar operator fixtures and schema validator | C005, C007 | Deterministic conformance pass/fail results |
| 2 | Attribute-state and index-lifecycle fixtures | C009, C010, C012 | No invalid state promotion or stale-index reuse |
| 3 | Authority, budget, and termination tests | C011, C014, C016 | No specified bypasses; explicit leftovers |
| 4 | G1-only Method Servo sandbox | C002, C004, C006 | Reproducible traces and task outcomes |
| 5 | Matched-budget baselines | C003, C006 | Auditable comparative dataset |
| 6 | Sidecar scheduling experiment | C008, C013 | Measured marginal discovery yield |
| 7 | AI coding mirror lab | C017, C018 | Separate task/approval/method decisions |
| 8 | Held-out transfer evaluation | C001, C019, C020 | Bounded, reproducible longitudinal results |

The backlog is deliberately staged. Do not simultaneously enable unrestricted grammar evolution, unrestricted agent spawning, and autonomous production execution in the first MVP.

---

## 14. Open Residuals and Unresolved Evidence

**OE-001 — Grammar coverage:** What fraction of genuinely useful transformations falls outside G1–G4?

**OE-002 — Transfer index validity:** Which structural features predict applicability better than semantic similarity alone?

**OE-003 — Non-identifiability:** How can the system recognize when current evidence cannot resolve an attribute?

**OE-004 — Calibration:** How should pre-confidence be calibrated with sparse and correlated evidence?

**OE-005 — Sidecar marginal value:** When do asynchronous exploration threads become net harmful?

**OE-006 — Root escalation:** What policy balances local throughput with cross-unit consistency?

**OE-007 — Registry consolidation:** How should duplicates, obsolete methods, and negative transfer be handled?

**OE-008 — Shared kernel boundaries:** Which coding governance controls must remain domain-specific?

**OE-009 — Transfer evidence:** How many and what kinds of held-out tasks are sufficient for a bounded method-learning claim?

**OE-010 — Method versus policy evolution:** Which changes are permitted to be learned automatically, and which require human governance?

**OE-011 — Evidence independence:** How can repeated LLM-generated tests and reviews avoid false corroboration?

**OE-012 — Operational cost:** When does explicit structural control cost more than the value it provides?

Each unresolved item should be linked to a test, a possible falsifier, and a responsible BU or research thread before closure.

---

## 15. Publication and Research Integrity Checklist

Before release or DOI submission:

- [ ] All empirical claims have explicit evidence IDs or are marked as hypotheses.
- [ ] No illustrative example is described as a completed experiment.
- [ ] Specifications are not presented as evidence of runtime conformance.
- [ ] Baselines and budgets are disclosed for performance comparisons.
- [ ] Held-out tasks are distinct from development fixtures.
- [ ] Negative results and known failure modes are preserved.
- [ ] Method-learning, task-success, and governance-approval states remain separate.
- [ ] Permissions and safety boundaries are documented.
- [ ] Claim identifiers remain stable across revisions.
- [ ] Companion artifact paths are checked against the actual repository.
- [ ] Related work is reviewed before novelty claims are strengthened.
- [ ] Author, version, license, and provenance metadata are consistent.

---

## 16. Summary

RP-002 advances a testable research proposition: **focused, grammar-constrained generation supported by Method Servo, localized attribute search, bounded autonomy, optional exploratory threads, and explicit evidence governance may provide a practical path from generative outputs toward persistent method learning.**

At present, this is an **architectural and specification program**, not an empirically established result. The strongest current contributions are the decomposition of responsibilities, proposed operator grammar, interface boundaries, and falsifiable evaluation agenda.

The central evidence rule is:

> **A generated method is a candidate; a conforming method is a specified implementation; a validated method is supported within a tested boundary; a transferable learned method requires evidence beyond the originating task.**

The next companion documents should elaborate the experimental hypotheses and preserve unresolved residuals:

- `TESTABLE-HYPOTHESES.md`
- `OPEN-RESIDUALS-AND-RELAY.md`

---

*End of RP-002 Claims and Evidence Register, v0.1.0.*
