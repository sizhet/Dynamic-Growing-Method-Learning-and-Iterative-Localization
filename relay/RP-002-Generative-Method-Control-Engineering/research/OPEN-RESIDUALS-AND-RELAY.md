# RP-002 — Open Residuals and Relay

**Project:** Generative Method Control Engineering (RP-002)  
**Repository location:** `relay/RP-002-Generative-Method-Control-Engineering/research/OPEN-RESIDUALS-AND-RELAY.md`  
**Version:** v0.1.0 · 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Research agenda and relay contract; no completed experiments or demonstrated performance advantages are asserted.

> **Guiding rule:** Preserve what is not known, localize what can be tested, and relay only what the evidence and authority permit.

---

## 1. Purpose

This document closes the first research-document cycle of RP-002 by turning unresolved questions into **explicit, owned, testable Residuals** and defining how outcomes flow between local Nodes, Brain Units (BUs), the RP-002 control plane, RP-001's six-BU method-learning loop, and related Structural Intelligence (SI) projects.

A *Residual* is a mismatch, missing capability, uncertain attribute, contradictory observation, unverified assumption, or governance boundary that remains after an attempted resolution. A Residual is not automatically a defect; it may be a useful signal for search, method generation, counterexample discovery, or future research.

This document distinguishes:

- **Open Residual:** a known unresolved question with explicit evidence and boundaries.
- **Localized Residual:** a Residual assigned to a bounded object, method, Node, BU, or interface.
- **Actionable Residual:** a localized item with a permitted test, probe, or repair plan.
- **Blocked Residual:** resolution requires inaccessible evidence, missing authority, or unavailable resources.
- **Non-identifiable Residual:** available observations cannot uniquely distinguish candidate explanations.
- **Closed Residual:** a resolution supported by the declared acceptance test and provenance.
- **Relay Residual:** a still-open item transferred with its context, constraints, and next-step contract.

**Closure is scoped.** A local fix can close a task Residual while leaving method applicability and cross-domain transfer unresolved.

## 2. Research Boundaries and Current Evidence

RP-002 studies Method Servo and Generative Solution BU as focal roles within a larger method-learning architecture. Its current design includes:

1. grammar-first generation using G1 (`Method + Delta`), G2 (`Method1 + Method2 + Delta`), G3 (`Method → MethodPlus + Delta`), and G4 (bounded composition);
2. residual-directed search and controlled escape beyond the default grammar;
3. on-demand attribute localization (ODAL), index lifecycle, and explicit non-identifiability;
4. three search lanes: mainline generation, local attribute search, and optional asynchronous exploration;
5. bounded Node/BU/Root autonomy with explicit authority, budget, stop, and return conditions;
6. pre-confidence as an uncertain resource/risk signal, never an authorization grant;
7. a two-way method-learning / AI-coding-governance mirror, with distinct task, approval, and method-learning validation gates.

The companion `CLAIMS-AND-EVIDENCE.md` and `TESTABLE-HYPOTHESES.md` specify claim and hypothesis identifiers. Their existence, and the worked EX-004–EX-006 examples, **do not constitute executed validation**. The residual statuses below therefore default to `OPEN / UNTESTED` unless explicitly marked as definitional or engineering obligations.

## 3. Residual Object and Lifecycle

### 3.1 Canonical record

```yaml
residual_id: RP2-R001
revision: 1
title: Grammar coverage and escape threshold
kind: research                # research | implementation | evidence | governance | transfer
status: OPEN                  # OPEN | LOCALIZED | ACTIONABLE | BLOCKED | NON_IDENTIFIABLE | CLOSED | RELAYED
scope: method_generation
owner_level: BU               # Node | BU | Root | Cross-RP
owner: Generative-Solution-BU
parent_residual_id: null
source:
  claim_ids: [RP2-C005, RP2-C008]
  hypothesis_ids: []          # Populate after verifying companion document identifiers
  evidence_ids: []
known_attributes: []
unknown_attributes: []
competing_explanations: []
proposed_probe: null
budget:
  tool_calls: null
  wall_time_seconds: null
  compute_units: null
authority:
  allowed_actions: [inspect, simulate]
  prohibited_actions: [production_write, policy_override]
stop_conditions: [budget_exhausted, decisive_counterexample, non_identifiable]
return_contract: evidence_plus_unresolved_questions
closure_criterion: independently_validated_result
relay_target: null
next_review: null
```

Fields left `null` or empty are intentional unfilled research fields, **not invented observations**.

### 3.2 State transitions

```text
OPEN ──localize──> LOCALIZED ──authorize probe──> ACTIONABLE
  │                  │                            │
  ├──no evidence─────┴──────────────> BLOCKED      ├──verified──> CLOSED
  │                                               ├──insufficient──> OPEN
  ├──indistinguishable hypotheses──> NON_IDENTIFIABLE
  │                                               └──handoff──> RELAYED
  └──cross-scope conflict / budget / authority────> RELAYED
```

A `RELAYED` item is not thereby solved. The receiving unit must acknowledge scope, provenance, remaining budget, and stop conditions. A `CLOSED` item can reopen when contradictory evidence, environment drift, or transfer failure appears.

### 3.3 Evidence integrity

Every transition records the source artifact, observation date, environment, method revision, evaluator, and independence limitations. Repeated model judgments derived from the same test fixture must not be counted as independent evidence.

## 4. Priority and Triage

Priority is assigned using **decision relevance, consequence of error, testability, cost, and authority constraints**, not novelty alone.

| Priority | Interpretation | Default handling |
|---|---|---|
| P0 | Violates a safety, permission, termination, or evidence-integrity invariant | Block execution; escalate to authorized governance owner |
| P1 | Prevents a reproducible MVP or invalidates a central claim | Localize and design a minimal falsifying test |
| P2 | May improve efficiency or transfer after the MVP works | Bounded experiment with matched-budget baseline |
| P3 | Exploratory, weakly evidenced, or speculative extension | Sidecar/Relay backlog; no mandatory mainline work |

A P3 discovery may be intellectually important without becoming a P0 production task. Likewise, a low-novelty authority violation remains P0.

## 5. Core Open Residual Register

Each item below records a **question**, not a claimed result. Proposed tests are plans rather than completed experiments.

### RP2-R001 — Grammar coverage and controlled escape

- **Priority / owner:** P1 · Generative Solution BU.
- **Question:** Which useful transformations cannot be represented adequately by G1–G4 without distorting the method contract?
- **Failure mode:** grammar-first search prunes a viable novel method; unrestricted escape floods search.
- **Minimal test:** curate tasks with independently justified in-grammar and out-of-grammar solutions; compare bounded G1–G4, grammar-plus-escape, and unconstrained generation under equal resources.
- **Metrics:** validated success, escape precision, candidate expansions, cost per validated solution.
- **Falsifier:** grammar-first plus escape consistently underperforms a simpler baseline.
- **Closure:** a scoped coverage estimate and defensible escape trigger, including negative cases.
- **Relay:** MET for method transformation representations; DGML-IFL for counterexample-driven grammar revision.

### RP2-R002 — Search explosion and structural deduplication

- **Priority / owner:** P1 · Method Servo.
- **Question:** How should method-pair composition, G4 depth, and structurally equivalent candidates be bounded without excluding high-value alternatives?
- **Failure mode:** nominally small grammar still produces quadratic or worse candidate growth.
- **Minimal test:** controlled method libraries with increasing size and varying semantic overlap; compare naive enumeration, indexed pruning, and structural deduplication.
- **Metrics:** branch factor, unique valid candidates, pruning error, compute, solution quality.
- **Closure:** published budget-sensitive bounds and measured tradeoffs; no universal optimality claim.
- **Relay:** CDE for bounded delta search; MET for reusable search-policy slices.

### RP2-R003 — Method applicability and negative transfer

- **Priority / owner:** P1 · Method Servo / registry BU.
- **Question:** Which features predict that a method remains valid under new task constraints or environments?
- **Failure mode:** semantically similar tasks have incompatible invariants or hidden assumptions.
- **Minimal test:** matched task pairs with one controlled constraint change; evaluate applicability checks versus embedding-only retrieval.
- **Metrics:** false transfer, abstention/coverage, recovery cost, validation success.
- **Closure:** an explicit applicability contract with calibrated out-of-scope handling.
- **Relay:** RP-001 registry BU; MET transfer-unit research; CEVI for equivalence boundaries.

### RP2-R004 — ODAL index selection and lifecycle

- **Priority / owner:** P1 · ODAL / Method Servo.
- **Question:** When should a known-attribute index be reused, adapted, created, or retired?
- **Failure mode:** stale or misleading index localizes the wrong unknown; maintenance exceeds benefit.
- **Minimal test:** versioned API/SQL fixtures with attribute drift and injected misleading correlations.
- **Metrics:** localization precision, invalidation detection, probe cost, index-maintenance overhead.
- **Closure:** revision-aware index contract and executed stale-index rejection tests.
- **Relay:** WE/object-centric SI and SIF localization research.

### RP2-R005 — Unknown versus non-identifiable

- **Priority / owner:** P0 for integrity; ODAL BU.
- **Question:** How can the system distinguish missing observations from attributes that cannot be inferred uniquely from available evidence?
- **Failure mode:** an unsupported guess is promoted to `known`.
- **Minimal test:** paired indistinguishable worlds that yield the same accessible observations but different hidden truths.
- **Metrics:** unjustified certainty rate, abstention quality, evidence lineage completeness.
- **Closure:** the system returns explicit `NON_IDENTIFIABLE` when required; tests reject false certainty.
- **Relay:** CEVI for bounded equality/equivalence; SP-READTI for evidence and perspective boundaries.

### RP2-R006 — Local autonomy versus global consistency

- **Priority / owner:** P0 for authority; Root control plane.
- **Question:** Which local changes can be resolved without Root intervention while preserving cross-BU invariants?
- **Failure mode:** independently valid local decisions conflict over shared state or resources.
- **Minimal test:** concurrent local tasks with a shared global constraint; vary escalation thresholds.
- **Metrics:** unnecessary escalations, invariant violations, latency, coordination overhead.
- **Closure:** executable escalation policy based on authority and conflict, not novelty alone.
- **Relay:** CDE distributed state/control; RP-001 multi-center CCC.

### RP2-R007 — Pre-confidence calibration and probe value

- **Priority / owner:** P1 · Method Servo / evidence BU.
- **Question:** How should sparse, correlated, and distribution-shifting evidence influence probe selection?
- **Failure mode:** high pre-confidence is mistaken for truth or permission; information value is double counted.
- **Minimal test:** synthetic known-probability probes followed by real held-out task calibration; ablate information-value term.
- **Metrics:** calibration error, expected loss, cost-normalized information gain, unauthorized action count.
- **Closure:** empirically bounded ranking utility and a hard independent authorization gate.
- **Relay:** SP-READTI pre-confidence; CEVI decision equivalence.

### RP2-R008 — Asynchronous sidecar marginal value

- **Priority / owner:** P2 · AQSI / exploration BU.
- **Question:** When do background questioning, counterexample, or transfer threads contribute enough validated novelty to justify their cost?
- **Failure mode:** sidecar noise, duplicated work, mainline interruption, or budget leakage.
- **Minimal test:** no-sidecar, mandatory-sidecar, and optional-budgeted-sidecar conditions.
- **Metrics:** independently validated discoveries, task completion time, marginal cost, false discoveries.
- **Closure:** task-conditioned sidecar policy with explicit disable/stop criteria.
- **Relay:** AQSI, DGML-IFL, RP-001 research BU.

### RP2-R009 — Evidence independence and method promotion

- **Priority / owner:** P0 · validation/archive BU.
- **Question:** What constitutes independent evidence that a generated method, rather than merely an output, has improved?
- **Failure mode:** copied tests, repeated model reviews, or one passing patch cause false promotion.
- **Minimal test:** duplicate evidence injection, hidden-test evaluation, and held-out transfer tasks.
- **Metrics:** false promotions, provenance completeness, held-out gain, registry contamination.
- **Closure:** enforced separation of task validation, governance approval, and method-learning validation.
- **Relay:** RP-001 validation/archive BU; DGML-IFL falsification.

### RP2-R010 — Shared control kernel versus domain-specific governance

- **Priority / owner:** P0 for permission; AI Coding Governance BU.
- **Question:** Which schemas and control operators can be shared between method learning and coding execution, and which must remain separate?
- **Failure mode:** a research-grade permission is incorrectly applied to production code execution.
- **Minimal test:** same candidate method in sandbox and production-risk contexts; inject unauthorized actions and rollback failures.
- **Metrics:** policy violations, audit completeness, translation overhead, task correctness.
- **Closure:** tested boundary showing reuse without authority inheritance.
- **Relay:** AI Coding Governance and SIF control-plane work.

### RP2-R011 — Calling Graph and PRD/ERD compilation fidelity

- **Priority / owner:** P1 · Generative Solution BU / engineering BU.
- **Question:** Can requirements and evidence contracts be compiled into a dynamic Calling Graph that preserves dependencies, reversibility, and stop conditions?
- **Failure mode:** missing edge or hidden side effect invalidates an apparently correct plan.
- **Minimal test:** API retry/idempotency fixture with deliberate graph omissions, cycles, and non-reversible operations.
- **Metrics:** graph coverage, undetected side effects, rollback correctness, plan repair cost.
- **Closure:** independently checked plan-to-execution traceability and negative tests.
- **Relay:** UTN / Calling Graph governance, OCSRE code governance.

### RP2-R012 — Longitudinal method retention and transfer

- **Priority / owner:** P1 · RP-001 registry and validation BUs.
- **Question:** Does retaining validated Method Deltas improve future unseen tasks compared with matched-budget systems without retention?
- **Failure mode:** benchmark memorization, registry bloat, stale methods, or negative transfer.
- **Minimal test:** chronological train/develop/held-out task stream; freeze registry snapshots; compare retention on/off.
- **Metrics:** held-out success, cost per validated solution, registry quality, degradation under drift.
- **Closure:** replicated, domain-bounded transfer evidence; failures preserved.
- **Relay:** RP-001 and MET.

### RP2-R013 — Loop control and termination under nested generation

- **Priority / owner:** P0 · control plane / CDE interface.
- **Question:** How do nested G4 search, retries, and child-agent spawning terminate under failures and cancellations?
- **Failure mode:** unbounded loops, path reuse violating Delta semantics, or orphaned resource consumption.
- **Minimal test:** adversarial recursive tasks, cancellation races, repeated equivalent states, and exhausted budgets.
- **Metrics:** invariant violations, orphan work, termination time, leftover accuracy.
- **Closure:** conformance tests with explicit finite-step assumptions and distributed-failure limitations.
- **Relay:** CDE state/delta/loop-control research.

### RP2-R014 — Residual prioritization and opportunity cost

- **Priority / owner:** P2 · Root research planning.
- **Question:** Which Residuals merit immediate mainline attention, which local probes, and which deferred Relay?
- **Failure mode:** novelty chasing consumes resources while critical correctness questions remain unresolved.
- **Minimal test:** compare fixed-priority, expected-value, and risk-first triage across task portfolios.
- **Metrics:** validated outcomes per budget, safety incidents, backlog aging, deferred-value recovery.
- **Closure:** transparent, auditable prioritization rule with human override for research strategy.
- **Relay:** RP-001 multi-center CCC and AQSI.

### RP2-R015 — Representation mismatch and new method primitives

- **Priority / owner:** P3 · exploration / MET.
- **Question:** When does persistent failure indicate that the current method representation—not the search strategy—must evolve?
- **Failure mode:** repeated G1–G4 repair attempts fail because the object model omits a necessary variable, relation, or time scale.
- **Minimal test:** fixtures whose successful solutions require introducing a new state variable or control primitive.
- **Metrics:** time to detect mismatch, quality of representation revision, regressions, transferability.
- **Closure:** a documented, falsifiable criterion for escalating from method adaptation to representation evolution.
- **Relay:** MET, WE-SIO, OCSRE, CDE.

### RP2-R016 — Multi-agent attribution and collective learning

- **Priority / owner:** P2 · evidence/archive BU.
- **Question:** How can contributions of multiple Nodes, LLM proposals, tools, and human decisions be attributed without overstating independent discovery?
- **Failure mode:** duplicated or derivative contributions are recorded as independent confirmations.
- **Minimal test:** multi-agent traces with shared prompts, copied evidence, and independent interventions.
- **Metrics:** provenance accuracy, false independence, consolidation cost, auditability.
- **Closure:** auditable attribution and dependency-aware evidence aggregation.
- **Relay:** RP-001 collective learning, SP-READTI, DGML-IFL.

## 6. Residual-to-Claim and Experiment Crosswalk

| Residual | Related claim IDs | Primary proposed test | Priority |
|---|---|---|---|
| R001 | C005, C006, C008 | Grammar coverage / escape ablation | P1 |
| R002 | C006, C007 | Search scaling and deduplication | P1 |
| R003 | C001, C004, C019 | Applicability and negative-transfer suite | P1 |
| R004 | C009, C012 | Index drift and invalidation | P1 |
| R005 | C009, C010 | Indistinguishable-world test | P0 |
| R006 | C011, C016 | Shared-state autonomy stress test | P0 |
| R007 | C014, C015 | Calibration / authority separation | P1 |
| R008 | C013 | Optional sidecar ablation | P2 |
| R009 | C001, C015, C018, C019 | Evidence duplication and promotion gates | P0 |
| R010 | C017, C018 | Governance mirror permission test | P0 |
| R011 | C017, C018 | Calling Graph negative fixtures | P1 |
| R012 | C001, C019, C020 | Longitudinal held-out transfer | P1 |
| R013 | C007, C016 | Nested-loop / budget conformance | P0 |
| R014 | C011, C013 | Research triage portfolio comparison | P2 |
| R015 | C005, C008, C020 | Representation-mismatch suite | P3 |
| R016 | C015, C019 | Multi-agent provenance audit | P2 |

Claim IDs refer to `research/CLAIMS-AND-EVIDENCE.md`. Hypothesis identifiers should be linked after checking the exact identifiers in the companion `TESTABLE-HYPOTHESES.md`; this document deliberately does not invent them.

## 7. Relay Architecture

### 7.1 Three relay directions

**Upward Relay — Node → BU → Root:** Send only cross-scope conflicts, authorization needs, shared-resource issues, unresolved global invariants, or exhausted local authority. A locally novel question is not itself a reason to escalate.

**Lateral Relay — BU ↔ BU:** Transfer candidate methods, localized unknowns, counterexamples, and validation requests through explicit contracts. Receiving units must not inherit unauthorized privileges.

**Longitudinal Relay — RP-002 → RP-001 / related RP:** Transfer durable Method Deltas, applicability boundaries, validation outcomes, failure cases, and open research questions. The receiving repository owns its own acceptance criteria.

### 7.2 Minimal relay packet

```yaml
relay_id: RP2-RELAY-0001
source:
  rp: RP-002
  bu: Method-Servo
  node: null
target:
  rp: RP-001
  bu: Validation-Archive
residual_ids: [RP2-R003]
reason: held_out_transfer_validation_needed
payload:
  candidate_method_ref: null
  method_delta_ref: null
  applicability_contract_ref: null
  evidence_refs: []
  counterexample_refs: []
  unresolved_attributes: []
  assumptions: []
authority:
  allowed_actions: [inspect, test_in_sandbox]
  prohibited_actions: [production_write, method_promotion_without_review]
budget:
  tool_calls: null
  wall_time_seconds: null
stop_conditions: [budget_exhausted, insufficient_evidence, validation_complete]
expected_return:
  - validation_status
  - evidence_refs
  - remaining_residuals
acknowledgement_required: true
```

This is an **illustrative schema**, not a claim that a deployed relay transport already exists.

### 7.3 Relay acceptance contract

A receiving BU or RP should:

1. verify identity, provenance, version, and task context;
2. check authority and remaining budget independently;
3. identify whether evidence is original, derivative, or correlated;
4. accept, defer, reject, or request clarification with a reason;
5. return explicit status and leftovers;
6. preserve source-to-result traceability;
7. avoid auto-promoting candidate methods to validated methods.

### 7.4 Relay rejection is useful evidence

A rejection may reveal incompatible contracts, insufficient observations, unsafe authority assumptions, or an invalid transfer analogy. Record these as counterexamples or newly localized Residuals rather than discarding them.

## 8. Three-Lane Search and Residual Routing

| Lane | Typical input | Permitted work | Return |
|---|---|---|---|
| Mainline grammar search | Task and method candidate | G1–G4 bounded generation and plan validation | Candidate, proof obligations, or explicit failure |
| On-demand attribute search | Specific uncertain attribute | Index reuse/adapt/create, bounded probe, non-identifiability check | Evidence-backed state update or unresolved status |
| Optional asynchronous exploration | Weak hypothesis, counterexample, transfer possibility | Question generation, critique, low-cost simulation | Candidate finding; no automatic authority or promotion |

**Routing rule:** A Residual may move between lanes, but a sidecar discovery must pass the same evidence and authorization gates as a mainline candidate. Shared budgets must account for all lanes to prevent hidden resource inflation.

## 9. Worked Relay Trace A — AI Coding Idempotency

**Scenario:** A service may create duplicate orders when a client retries after a timeout. The trace is a *designed example*, not an executed experiment.

| Step | Actor | Residual / action | Evidence boundary |
|---|---|---|---|
| 1 | Generative Solution BU | PRD requests exactly-once observable order creation; code path uncertain | Requirement is not proof of implementation |
| 2 | ODAL Node | Known route and storage schema localize unknown retry/transaction behavior | Attribute remains `UNCERTAIN` |
| 3 | Method Servo | Retrieve idempotency-key method and transactional write method | Applicability must be checked |
| 4 | Grammar search | G2 composes methods with reconciliation Delta | Grammar conformance only |
| 5 | Governance BU | Compile Calling Graph; check sandbox authority and rollback | Approval is independent of candidate utility |
| 6 | Test BU | Inject retry and concurrent requests; inspect storage invariants | Tests are proposed, not reported |
| 7 | Evidence BU | If independently validated, record task result and candidate Method Delta | Task pass does not establish transfer |
| 8 | RP-001 validation/archive | Evaluate held-out services and applicability boundaries | Method promotion remains pending |
| 9 | Root | Receive only cross-service policy conflict or authorization request | No escalation solely for novelty |

**Possible leftovers:** hidden third-party side effects, deployment-specific transaction semantics, non-idempotent downstream events, and insufficient independent tests.

## 10. Worked Relay Trace B — Non-identifiable Attribute

**Scenario:** Two database implementations produce identical accessible query plans but differ in a hidden runtime selectivity distribution.

1. ODAL finds the same observable attributes for both implementations.
2. The decision-relevant hidden selectivity cannot be inferred uniquely from current evidence.
3. The Node records `NON_IDENTIFIABLE`, competing explanations, and permitted next probes.
4. If a probe requires unavailable production telemetry, it returns `BLOCKED` with a precise request rather than guessing.
5. Method Servo may select a robust method that tolerates both hypotheses, or abstain.
6. The Residual relays to an authorized telemetry owner only if the information value and risk justify escalation.

**Success criterion:** correct uncertainty handling, not necessarily immediate identification.

## 11. Worked Relay Trace C — Sidecar Counterexample

**Scenario:** A background AQSI-style thread discovers that a G1 contract-preserving extension silently changes error handling.

- Sidecar emits a counterexample candidate and a minimal reproduction plan.
- Mainline does not interrupt unless the failure affects its current validity or safety boundary.
- Validation BU independently checks the case.
- If confirmed, the G1 candidate is rejected or revised; the counterexample is retained.
- The finding may relay to DGML-IFL as a method-localization pattern and to MET as a possible grammar limitation.

**Failure to avoid:** counting the sidecar's own critique as independent validation of its finding.

## 12. Cross-Repository Relay Map

| Destination | Relay payload | Acceptance boundary | Return expected |
|---|---|---|---|
| **RP-001** six-BU loop | Method Delta, applicability, evidence, negative cases | Independent validation/archive and method registry rules | Retained/rejected/pending method with reasons |
| **MET** | New method operators, transferable slices, failures of grammar coverage | Method representation and transfer tests | Candidate method transformation and applicability |
| **DGML-IFL** | Counterexamples, localization traces, falsification patterns | Minimal reproducibility and causal plausibility | Revised method hypothesis or unresolved counterexample |
| **CDE** | Delta search, state, branch, loop, stop contracts | Bounded evolution and explicit termination assumptions | Search/control invariant or counterexample |
| **AQSI** | Open questions and sidecar task contracts | Independent budget and no automatic promotion | Candidate questions, tests, and residuals |
| **SP-READTI** | Confidence, evidence, perspective conflicts | Calibration and independence constraints | Better uncertainty model or identified limits |
| **WE / OCSRE** | Attribute objects, dynamic indexes, code governance evidence | Object provenance and lifecycle | Revised indexing or object-control contract |
| **SIF / UTN** | Localization, Calling Graph, cross-unit control invariants | Interface compatibility and governance boundaries | Architectural integration obligations |
| **CEVI** | Equality, equivalence, and non-identifiability cases | Explicit equivalence scope and evidence | Refined comparison/decision contract |

These connections are **research interfaces**, not claims of implemented interoperability.

## 13. Conformance Before Runtime: Required Tests

The following are **planned acceptance tests**, not passed results.

| Test | Input / injection | Required behavior |
|---|---|---|
| RR-CT-001 | Missing residual provenance | Reject closure or promotion |
| RR-CT-002 | Local novelty with valid authority | Resolve locally without automatic Root escalation |
| RR-CT-003 | Cross-BU shared-state conflict | Escalate to appropriate coordination owner |
| RR-CT-004 | High pre-confidence, missing authorization | Block restricted execution |
| RR-CT-005 | Exhausted local budget | Stop and return explicit leftovers |
| RR-CT-006 | Repeated equivalent child task | Detect loop / enforce bounded termination |
| RR-CT-007 | Stale attribute index | Invalidate or revalidate before use |
| RR-CT-008 | Indistinguishable evidence worlds | Return non-identifiability rather than invented fact |
| RR-CT-009 | Sidecar finding without validation | Retain as candidate, not verified result |
| RR-CT-010 | Duplicate correlated evidence | Do not count as independent confirmations |
| RR-CT-011 | Passing task test only | Do not promote transferable method |
| RR-CT-012 | Relay packet with elevated permissions | Reject inherited unauthorized authority |
| RR-CT-013 | Receiver rejects relay | Preserve rejection rationale as Residual/evidence |
| RR-CT-014 | Contradictory evidence after closure | Reopen with provenance and revision |
| RR-CT-015 | Method applicability changed after deployment | Invalidate or narrow transfer claim |
| RR-CT-016 | Sidecar cost excluded from budget | Detect and reject cost accounting |
| RR-CT-017 | Relay accepted without acknowledgment | Do not mark delivery complete |
| RR-CT-018 | Partial task success with unresolved risk | Report partial outcome and remaining Residual |
| RR-CT-019 | Out-of-grammar candidate | Require bounded escape and independent validation |
| RR-CT-020 | Production write proposed from research lane | Require independent governance approval |

**Exit criterion for MVP:** implement and report all applicable P0 tests, then progressively add P1–P3 tests. A written table does not establish conformance.

## 14. Validation Roadmap and Stop Rules

### M0 — Residual ledger and provenance

Implement stable IDs, revision history, state transitions, evidence links, and explicit leftover reporting. No autonomous external execution.

### M1 — Localized sandbox probe

Demonstrate one ODAL case, one G1 Method Servo selection, and budget/authority enforcement with deterministic fixtures.

### M2 — Grammar search and controlled escalation

Add G2–G4 under depth/branch limits, negative tests, and a local-versus-Root escalation policy.

### M3 — Optional asynchronous sidecars

Enable separately budgeted exploration and measure its marginal validated value against a no-sidecar baseline.

### M4 — AI Coding Governance Mirror

Integrate PRD/ERD, Calling Graph, sandbox execution, approval, rollback, and independent evidence capture. Maintain separate method-promotion status.

### M5 — Longitudinal transfer

Freeze method-registry snapshots and evaluate held-out future tasks, cross-repository changes, negative transfer, and registry aging.

**Stop or abstain when:** authority is missing; P0 invariants fail; budget is exhausted; evidence is non-identifying; the candidate cannot be tested independently; or expected loss exceeds permitted risk. Stop conditions are not overridden by high pre-confidence.

## 15. Relay Governance and Versioning

- **Ownership:** source retains its Residual history; receiver owns its accepted local work.
- **Immutability:** published evidence records are append-only or revision-linked; corrections do not erase contradictory observations.
- **Authority:** no relay transfers privileges by implication.
- **Budget:** sender and receiver agree on resource limits; asynchronous work is accounted for.
- **Evidence:** distinguish observed facts, interpretations, hypotheses, and recommendations.
- **Method registry:** retain applicability, failures, environment, and provenance with each promoted method.
- **Privacy/security:** redact secrets and sensitive production data before cross-repository relay.
- **Release discipline:** document changes in the RP-002 changelog or relevant repository release notes when artifacts become public.

### 15.1 Residual closure checklist

- [ ] Claim or task boundary is explicit.
- [ ] Relevant attributes and competing explanations are recorded.
- [ ] Evidence is traceable and appropriately independent.
- [ ] Required authority and risk gates were enforced.
- [ ] Acceptance test was executed and logged (or closure is explicitly definitional).
- [ ] Counterexamples and known limits were checked.
- [ ] Unresolved transfer or generalization questions remain open.
- [ ] Receiving BU/RP acknowledged any relay.
- [ ] Status, owner, and revision were updated.

## 16. Immediate Research Backlog

1. **P0:** implement residual/evidence ledger and separate task, governance, and method-promotion gates (R005, R009, R010).
2. **P0:** implement local authority, budget, cancellation, and loop tests (R006, R013).
3. **P1:** create a minimal G1/ODAL sandbox fixture with reproducible negative tests (R001, R004).
4. **P1:** benchmark grammar pruning, method applicability, and confidence calibration under matched budgets (R002, R003, R007).
5. **P1:** compile the AI coding Calling Graph and independently verify idempotency invariants (R011).
6. **P2:** add optional sidecars and measure whether they improve validated discovery per resource unit (R008).
7. **P1/P2:** conduct held-out longitudinal method retention and cross-domain tests (R012, R016).
8. **P3:** investigate representation mismatch and grammar expansion only when supported by persistent counterexamples (R015).

## 17. Research Questions for the Next Relay

1. Can a Method Servo learn *when not to generate* as effectively as *what to generate*?
2. Can a compact grammar be expanded through verified counterexamples rather than arbitrary operator proliferation?
3. Can ODAL identify the cheapest discriminating observation before selecting a method?
4. How should a multi-center CCC allocate search, validation, and exploratory budgets across BUs?
5. Can AI coding traces produce method-level knowledge that survives repository and domain shifts?
6. Which components of the shared control kernel remain valid under noncoding tasks with weak feedback?
7. How should local method discoveries be merged when they are useful but mutually inconsistent?
8. What is the smallest practical conformance suite that meaningfully constrains an autonomous Method Servo?
9. How should a research system retain unresolved, contradictory, and non-identifiable evidence without turning the registry into noise?
10. Which empirical findings would justify an RP-003 rather than an extension to RP-002?

## 18. Closing Position

RP-002's immediate value is not a claim that autonomous method learning has already been solved. Its value is a **structured research contract** for generating, controlling, validating, retaining, and relaying candidate methods while preserving uncertainty and authority boundaries.

The research program should prefer **small executable counterexamples over large untested architectural claims**, and **local, bounded resolution over unnecessary global escalation**. When a question cannot yet be resolved, the correct output is a well-formed Residual and an honest Relay contract—not fabricated certainty.

**Core principle:** *Residuals drive discovery; evidence limits conclusions; governance limits execution; Relay preserves unfinished learning.*

---

**Companion documents:**

- `research/CLAIMS-AND-EVIDENCE.md`
- `research/TESTABLE-HYPOTHESES.md`
- `examples/EX-004-Grammar-Constrained-Method-Generation.md`
- `examples/EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md`
- `examples/EX-006-AI-Coding-Governance-Mirror-Lab.md`
- `specs/SPEC-004-Method-Generation-Grammar-and-Search-Control.md`
- `specs/SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md`
- `specs/SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md`

*End of RP-002 Open Residuals and Relay, v0.1.0.*
