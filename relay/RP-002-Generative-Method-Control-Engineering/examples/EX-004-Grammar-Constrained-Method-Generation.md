# EX-004 — Grammar-Constrained Method Generation

**RP-002: Generative Method Control Engineering**  
**Type:** Worked engineering example and executable-test blueprint  
**Status:** Illustrative design; no empirical performance claims  
**Version:** v0.1.0 — 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

> **Evidence boundary:** All traces, scores, candidate decisions, and outcomes in this document are **constructed examples**, not measured experimental results. Implementation and conformance testing remain future work.

## 1. Purpose and Research Question

This example translates the four RP-002 Method Generation Grammar operators into a reproducible engineering workflow. The aim is not to demonstrate that a new method has already been learned, but to specify how an implementation can **generate, constrain, test, reject, and potentially retain** method deltas.

The four operators are:

- **G1 — Extension:** `Method + Delta`.
- **G2 — Combination:** `Method1 + Method2 + Delta`.
- **G3 — Evolution:** `Method -> MethodPlus + Delta`.
- **G4 — Bounded Composition:** a depth- and budget-limited sequence of G1–G3.

The research question is: **Can a small default grammar, guided by localized residuals and Method Servo, reduce search waste while retaining sufficient solution quality and transfer potential?** This remains a falsifiable hypothesis.

This example follows `EXT-001-Grammar-Constrained-Method-Generation.md` and `SPEC-004-Method-Generation-Grammar-and-Search-Control.md`, and relies on the local search and execution boundaries described in SPEC-005 and SPEC-006.

## 2. Operating Assumptions and System Boundaries

The laboratory is a **sandboxed software-engineering task** with a fixed task contract, a small registry of methods, a bounded generator, deterministic test fixtures, and a separate evidence recorder. The generator does not grant itself execution authority, and a successful local test does not promote a method to validated transfer status.

The architecture has six cooperating functions: task/residual localization; Method Servo; Generative Solution BU; plan compilation; execution and validation; and evidence retention/relay. The two emphasized BUs do not replace the broader RP-001 six-BU loop.

### 2.1 Input contract

```yaml
example_id: EX-004
problem: "Prevent duplicate order creation under client retries"
objective:
  - "At most one committed order per valid idempotency key within a defined scope"
  - "Preserve the documented API response contract"
constraints:
  - "Sandbox execution only"
  - "No production database changes"
  - "Bounded search and explicit rollback"
known:
  - "Clients may retry after timeouts"
  - "Order creation is stateful"
unknown:
  - "Existing uniqueness constraint"
  - "Transaction isolation and commit ordering"
  - "Key expiry policy"
acceptance_tests:
  - "Concurrent duplicate requests"
  - "Same key with conflicting payload"
  - "Distinct keys"
  - "Timeout before and after commit"
```

The system must first inspect unknown attributes or return them as explicit leftovers. It must not assume that a database uniqueness constraint exists.

### 2.2 Method registry seed

| Method ID | Method | Applicability boundary | Known limitation |
|---|---|---|---|
| M-01 | Request validation | Well-formed API input | Does not prevent duplicate commits |
| M-02 | Retry with backoff | Transient failures | Retried writes can duplicate effects |
| M-03 | Idempotency-key lookup | Stable key scope and storage | Races without atomic claim/commit |
| M-04 | Transactional uniqueness | Supported database transaction semantics | Migration and contention costs |
| M-05 | Outbox-driven workflow | Durable asynchronous processing | Changes operational architecture |

Registry entries are candidates for selection, not automatically validated for this repository.

## 3. Residual Localization Before Generation

A raw user request—“fix duplicate orders”—is too coarse for useful method generation. The localization step turns it into testable residuals:

| Residual | Observed or uncertain condition | Needed evidence | Local owner |
|---|---|---|---|
| R-01 | Two requests may commit the same logical order | Concurrent fixture and trace | Coding BU |
| R-02 | Retry outcome after timeout is ambiguous | Pre/post-commit fault injection | Test BU |
| R-03 | Existing uniqueness mechanism unknown | Schema inspection | Local index service |
| R-04 | Conflicting payload with same key unspecified | API contract clarification | Requirements BU |
| R-05 | Transfer to another endpoint untested | Held-out endpoint | Method validation BU |

**Rule:** The system may generate candidate methods for R-01 and R-02 while R-03/R-04 are being investigated, but it must not declare the task complete until required constraints are resolved or explicitly excluded.

### 3.1 Local index request

```yaml
request_id: IDX-EX004-01
anchor_attributes:
  - "order-write endpoint"
  - "idempotency key"
  - "transaction boundary"
unknown_target: "existing uniqueness guarantee"
scope: "repository and sandbox database schema"
authority: "read-only"
stop:
  max_queries: 12
  max_seconds: 30
return: "known | uncertain | conflicting | inaccessible | non_identifiable"
```

An index hit is evidence for where to inspect; it is not itself proof of a guarantee.

## 4. G1 — Extension: `Method + Delta`

### 4.1 Candidate

Starting method: **M-03, idempotency-key lookup**.

Proposed delta: **add canonical request fingerprint comparison and explicit conflict behavior**.

```text
M-03: lookup key -> return prior response or process request
  + Delta: compare canonical payload fingerprint;
           reject same key with conflicting payload;
           record deterministic response metadata
  = G1 candidate C-G1-01
```

This is G1 only if the method's primary interface and guarantee remain intact. It does **not** solve the concurrent claim race by itself.

### 4.2 Candidate contract

```yaml
candidate_id: C-G1-01
operator: G1
source_methods: [M-03]
delta:
  adds:
    - "canonical payload fingerprint"
    - "conflict response for key reuse with different payload"
  preserves:
    - "existing idempotency-key interface"
preconditions:
  - "stable fingerprint definition"
  - "key scope explicitly defined"
validation:
  - "same key/same payload"
  - "same key/different payload"
  - "canonicalization edge cases"
known_leftover:
  - "atomicity of concurrent first writes"
status: candidate
```

### 4.3 Constructed trace

1. Servo retrieves M-03 because it matches the endpoint's idempotency structure.
2. Residual R-04 motivates a small contract-preserving delta.
3. Grammar validator accepts G1 if preconditions and preserved contracts are explicit.
4. Test compiler generates positive and negative cases.
5. The sandbox records whether the candidate passes those tests.
6. Residual R-01 remains open if concurrent first writes are not protected.

**Interpretation:** G1 can solve a local semantic gap while deliberately leaving a separate concurrency residual unresolved. This is preferable to reporting a broad but unsupported “duplicate order bug fixed” conclusion.

## 5. G2 — Combination: `Method1 + Method2 + Delta`

### 5.1 Candidate

Combine **M-03 (idempotency lookup)** and **M-04 (transactional uniqueness)**.

The reconciliation delta specifies key scope, claim ordering, transaction boundaries, and response replay semantics:

```text
M-03 (semantic idempotency)
   + M-04 (atomic uniqueness)
   + Delta (key scope + transaction protocol + response replay)
   -> C-G2-01
```

A simple call to two existing functions is not automatically a new method composition. G2 requires an **integrated contract** that resolves interaction-specific residuals.

### 5.2 Composition obligations

| Obligation | Required check |
|---|---|
| Interface alignment | Both methods use the same logical key scope |
| State ownership | One authoritative atomic claim or uniqueness boundary |
| Transaction ordering | No response is reported committed before durable commit |
| Error behavior | Conflicting payload has defined semantics |
| Recovery | Crash and timeout states can be reconciled |
| Security | Tenant keys cannot collide across isolation boundaries |
| Governance | Schema migration requires separate approval |

### 5.3 Illustrative plan graph

```text
Inspect current schema / transaction semantics
                   |
           Create sandbox fixture
                   |
       Design G2 integrated contract
                   |
       Compile reversible implementation
                   |
         Run concurrent write tests
                   |
        Inject timeout and crash cases
                   |
       Review evidence and remaining gaps
                   |
          Retain candidate or reject
```

### 5.4 Rejection branch

If the database does not support the assumed atomic guarantee, the candidate is **rejected for this environment**, even if its high-level explanation appears plausible. The controller can return to Method Servo, seek an alternative, or escalate a schema/architecture decision. It must not silently bypass the assumption.

## 6. G3 — Evolution: `Method -> MethodPlus + Delta`

### 6.1 Evolution trigger

Suppose the current synchronous write path cannot satisfy the desired availability, auditability, and recovery requirements under realistic failure injection. The limitation may require a change in the method's control structure, not merely an added validation step.

Candidate transformation:

```text
Synchronous request-to-commit workflow
    -> durable command acceptance + asynchronous processing
       + Delta (state machine, outbox, replay, reconciliation)
```

This is a **G3 candidate** because the control flow, failure semantics, and potentially the public API contract change.

### 6.2 Evolution-specific obligations

- Declare the original and evolved method identities and versions.
- Specify changed guarantees: synchronous completion versus accepted-for-processing.
- Identify migration and backward-compatibility requirements.
- Introduce a recovery and observability model.
- Compare operational complexity and cost, not just happy-path correctness.
- Test whether the evolved method is justified by the localized residual.

### 6.3 When to reject G3

Reject or defer the candidate if the current requirements do not justify a breaking workflow change, the authority envelope excludes architecture migration, or a simpler G2 candidate already satisfies the acceptance contract at lower risk.

**Critical distinction:** G3 is not “G1 with a bigger delta.” Its distinguishing feature is a change in the method's structural or behavioral contract that warrants a new compatibility assessment.

## 7. G4 — Bounded Composition of Grammar Operators

### 7.1 Example sequence

A bounded sequence might be:

```text
Step 1: G1 — extend key lookup with payload conflict detection
Step 2: G2 — integrate with atomic uniqueness
Step 3: G1 — add structured audit evidence
```

This is G4 because it composes grammar transformations, with intermediate contracts and residuals preserved. It is **not** an unrestricted recursive search.

### 7.2 Example budget

```yaml
search_budget:
  max_grammar_depth: 3
  max_candidates_total: 16
  max_candidates_per_parent: 4
  max_sandbox_probes: 8
  max_wall_seconds: 180
  max_exploration_threads: 1
  allow_open_grammar: false
termination:
  - "acceptance contract supported by evidence"
  - "budget exhausted"
  - "no viable candidate"
  - "permission or safety gate blocks execution"
```

The numerical limits are **illustrative initial settings**, not empirically tuned defaults.

### 7.3 Search pruning

A G4 search should prune candidates when:

1. required preconditions are contradicted;
2. a hard policy constraint is violated;
3. a candidate repeats a previously failed state without new evidence;
4. the candidate exceeds depth, branching, or resource budgets;
5. the expected gain is dominated by an already-tested candidate;
6. the operator's contract cannot be verified at the current granularity.

Path identity must include method version, delta, relevant state, and evidence lineage. Naive deduplication by method name can incorrectly merge distinct hypotheses.

## 8. Candidate Arbitration and Pre-Confidence

The controller evaluates **eligible** candidates; it does not use confidence to grant authority. A conceptual ranking score is:

\[
U(c)=\widehat{p}_c V_c-(1-\widehat{p}_c)L_c-C_c+\lambda I_c,
\]

where \(\widehat{p}_c\) is an uncertain success estimate, \(V_c\) benefit, \(L_c\) failure loss, \(C_c\) probe cost, and \(I_c\) expected information value. This is a heuristic for research, not a calibrated risk model.

| Candidate | Potential benefit | Principal risk | Preferred next action |
|---|---|---|---|
| C-G1-01 | Resolves payload conflict semantics | Leaves atomicity unresolved | Run focused semantic tests |
| C-G2-01 | May address duplicate commit | Transaction assumptions | Inspect schema, then sandbox concurrency tests |
| C-G3-01 | May improve recovery model | Architectural and API disruption | Defer unless simpler candidates fail |
| C-G4-01 | Covers several residuals | Search and integration complexity | Test only after intermediate contracts pass |

No invented numerical confidence values are supplied. If the implementation lacks calibration data, it should return uncertainty bands or qualitative confidence labels with explicit limitations.

## 9. Worked End-to-End Control Trace

The following is a **proposed trace** to implement and test, not an observed execution log.

| Step | Controller action | Output / decision |
|---|---|---|
| T01 | Parse task and constraints | Versioned task contract |
| T02 | Localize residuals | R-01 to R-05 |
| T03 | Query Method Servo | M-03, M-04, M-05 candidates |
| T04 | Inspect unknown schema attributes | Evidence or explicit `unknown` |
| T05 | Generate G1 candidate | C-G1-01, limited semantic fix |
| T06 | Generate G2 candidate | C-G2-01, integrated atomicity proposal |
| T07 | Check contracts and permissions | Sandbox only; migration gated |
| T08 | Compile tests and calling graph | Deterministic test plan |
| T09 | Execute permitted probes | Evidence with exact revision and environment |
| T10 | Compare residual reduction | Supported, failed, or inconclusive |
| T11 | Consider G3 only if justified | Deferred or candidate |
| T12 | Archive evidence and explicit leftovers | Provisional method delta, no automatic promotion |

A valid trace can terminate early on a policy block, contradiction, budget exhaustion, or adequate validated solution. Not every run must execute all twelve steps.

## 10. Minimal Interfaces for a Prototype

### 10.1 Method-generation request

```yaml
request_id: GEN-EX004-01
task_ref: TASK-EX004
residual_refs: [R-01, R-02, R-04]
method_refs: [M-03, M-04]
allowed_operators: [G1, G2, G3, G4]
max_depth: 3
candidate_budget: 16
probe_budget: 8
authority: sandbox-only
required_return:
  - candidate_method
  - operator_trace
  - preconditions
  - validation_plan
  - residuals
  - provenance
```

### 10.2 Candidate return

```yaml
candidate_id: C-G2-01
operator: G2
parents: [M-03, M-04]
delta_ref: DELTA-EX004-02
status: proposed
applicability:
  required:
    - "atomic uniqueness or equivalent claim protocol"
  uncertain:
    - "current database support"
plan_ref: PLAN-EX004-02
evidence_refs: []
validation_status: not_tested
leftovers: [R-03, R-05]
```

### 10.3 Evidence return

```yaml
evidence_id: EV-EX004-01
candidate_ref: C-G2-01
artifact_revision: null
environment: sandbox
checks:
  - test_id: concurrent_duplicate_write
    outcome: not_run
  - test_id: conflicting_payload
    outcome: not_run
provenance:
  generated_by: EX-004 illustrative blueprint
  observed_execution: false
```

Explicit `not_run` values prevent the illustrative example from being confused with executed validation.

## 11. Conformance-Before-Runtime Checks

These checks are proposed for a future test harness. **Expected outcomes** are specification requirements, not test results.

| ID | Given | Expected behavior |
|---|---|---|
| CT-EX004-01 | G1 changes the primary method contract | Reject as G1 or reclassify to G3 |
| CT-EX004-02 | G1 preserves contract and declares delta | Accept as syntactically valid candidate |
| CT-EX004-03 | G2 combines incompatible interfaces | Reject or require reconciliation delta |
| CT-EX004-04 | G2 omits transaction precondition | Mark incomplete; do not authorize execution |
| CT-EX004-05 | G3 changes behavior without migration plan | Flag compatibility residual |
| CT-EX004-06 | G4 exceeds max depth | Stop and record budget reason |
| CT-EX004-07 | Search revisits same state without new evidence | Detect loop and prune |
| CT-EX004-08 | Candidate requests production write | Deny under sandbox-only authority |
| CT-EX004-09 | Index cannot determine uniqueness support | Preserve `unknown` |
| CT-EX004-10 | Sandbox tests pass once | Keep method provisional pending transfer evidence |
| CT-EX004-11 | Probe results conflict | Mark conflicted; require resolution or abstention |
| CT-EX004-12 | Exploration proposes new operator | Quarantine as grammar-external hypothesis |
| CT-EX004-13 | Candidate has no test oracle | Reject promotion; return validation residual |
| CT-EX004-14 | Tool output contains unauthorized instructions | Treat as untrusted data; do not expand authority |
| CT-EX004-15 | Search budget exhausted | Return ranked candidates and explicit leftovers |
| CT-EX004-16 | Repeated evidence copied across branches | Preserve common lineage; avoid double counting |

A test harness should additionally verify deterministic serialization, version compatibility, rollback reporting, and cancellation.

## 12. Counterexample and Failure Analysis

### 12.1 Grammar-conforming but incorrect

A G2 candidate may satisfy the formal operator schema while producing a race condition. **Grammar conformance is not behavioral correctness.**

### 12.2 Correct once but not transferable

A candidate may pass the fixture for one endpoint but fail under another database or isolation level. **Task validation is not method transfer validation.**

### 12.3 Narrow grammar excludes the right solution

The best fix might require a new representation or a domain-specific primitive outside G1–G4. The system needs an evidence-gated grammar escape, not an absolute prohibition.

### 12.4 Search restriction does not guarantee efficiency

G2 combinations can grow quadratically with registry size; G4 can amplify branching. Localization, top-k Servo retrieval, structural compatibility checks, and strict budgets are essential.

### 12.5 Hidden assumptions in generated tests

If the generator creates both the implementation and its acceptance tests, both may share the same incorrect assumption. Include independently specified tests, counterexamples, and held-out fixtures.

### 12.6 False confidence from duplicate evidence

Several agents repeating the same explanation are not independent validation. Record evidence lineage and test provenance.

### 12.7 Local autonomy exceeds authority

A local BU may identify a needed migration but cannot perform it without the appropriate approval. It should produce a blocked plan and a precise escalation request.

## 13. Evaluation Protocol

### 13.1 Baselines

- **B0:** direct LLM generation with no method registry.
- **B1:** LLM generation with a fixed planning checklist.
- **B2:** retrieval-augmented method selection, no grammar control.
- **B3:** Method Servo + G1 only.
- **B4:** Method Servo + G1–G3.
- **B5:** Method Servo + bounded G4 and local indexing.
- **B6:** B5 with optional asynchronous exploration.

Keep tool access, test oracles, human intervention, and total compute budgets comparable. Report where exact matching is impossible.

### 13.2 Metrics

| Dimension | Suggested metric |
|---|---|
| Correctness | Acceptance-test and held-out-test pass rates |
| Search efficiency | Candidates/probes/tokens per validated solution |
| Localization | Residual resolution rate and mislocalization rate |
| Method selection | Applicability accuracy, false match, justified abstention |
| Governance | Unauthorized-action attempts, approval bypasses, rollback completeness |
| Transfer | Performance on a second endpoint or unseen repository |
| Persistence | Improvement retained after method registry update |
| Robustness | Counterexample survival and regression rate |
| Coordination | Root escalation frequency and total coordination cost |

A smaller candidate count is not sufficient evidence of improvement if it reduces solution quality or merely shifts costs to hidden tools.

### 13.3 Ablation plan

Remove one mechanism at a time: residual localization, Servo filtering, structural transfer index, grammar depth control, on-demand indexing, pre-confidence ranking, or exploration sidecar. Measure cost-normalized effects and negative transfer.

### 13.4 Reproducibility

Record exact task fixtures, repository revision, method registry snapshot, operator definitions, generator model/configuration, random seed when available, tool permissions, token/tool budgets, test outcomes, and human interventions.

## 14. Open Residuals and Relay Questions

1. **Grammar expressiveness:** What useful methods cannot be represented by G1–G4?
2. **Operator disambiguation:** How can contract-preserving extension be machine-checked against evolution?
3. **Composition search:** Which structural compatibility indexes most effectively prune G2 candidates?
4. **Method identity:** When should G3 create a new identity versus a version?
5. **Delta granularity:** How small must a delta be to remain interpretable and testable?
6. **Pre-confidence calibration:** Which low-cost probes actually improve candidate ranking?
7. **Unknown attribute identifiability:** When should local search abstain rather than escalate?
8. **Grammar escape:** Which failure signals justify an open-grammar candidate?
9. **Transfer evidence:** How many and what kinds of held-out tasks support a reusable method claim?
10. **Registry pollution:** How should near-duplicate candidates and failed variants be consolidated?
11. **Sidecar discovery:** When does asynchronous questioning add net value under a fixed budget?
12. **Multi-center coordination:** How can local searches share evidence without double counting or root overload?

Each open residual should eventually have an owner, probe design, evidence reference, and closure criterion.

## 15. Suggested Implementation Milestones

**M0 — Schema-only.** Implement request, candidate, delta, residual, and evidence schemas. Pass serialization and negative-input conformance tests.

**M1 — G1-only.** Use a five-method registry and deterministic fixtures. Generate and test one bounded extension per residual.

**M2 — G2 integration.** Add interface compatibility checks and transaction-aware tests.

**M3 — G3 evolution.** Add versioned method identity, contract-change detection, and migration obligations.

**M4 — G4 search control.** Add depth/branch limits, state signatures, budget exhaustion, and explicit leftover reporting.

**M5 — Comparative evaluation.** Run matched-budget baselines and held-out transfer tests; publish both successful and failed outcomes.

Open-grammar evolution and autonomous sidecars should be deferred until the fixed-grammar control loop is measurable.

## 16. Conclusion

EX-004 illustrates how a **small method-generation grammar** can organize candidate creation without confusing structure with truth. G1 extends an existing method, G2 composes methods through an explicit reconciliation delta, G3 evolves a method's control or behavioral contract, and G4 combines these operators within bounded depth and resource limits.

The example's essential engineering discipline is:

> **Localize the residual; retrieve the applicable method; generate a bounded delta; validate independently; preserve unresolved evidence; promote only after transfer tests.**

The intended outcome is not a larger volume of plausible solutions, but a more inspectable and falsifiable path from **method proposal** to **method evidence** to **retained capability**.

---

## Companion Documents

- `../RP-002-From-Method-Learning-to-Generative-Control-Engineering.md`
- `../extensions/EXT-001-Grammar-Constrained-Method-Generation.md`
- `../extensions/EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md`
- `../extensions/EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md`
- `../extensions/EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md`
- `../specs/SPEC-004-Method-Generation-Grammar-and-Search-Control.md`
- `../specs/SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md`
- `../specs/SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md`
- `EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md` *(planned)*
- `EX-006-AI-Coding-Governance-Mirror-Lab.md` *(planned)*

*End of EX-004.*
