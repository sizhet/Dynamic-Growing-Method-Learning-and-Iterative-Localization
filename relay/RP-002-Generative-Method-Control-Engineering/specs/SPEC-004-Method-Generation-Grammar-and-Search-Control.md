# SPEC-004 — Method Generation Grammar and Search Control

**Project:** RP-002 — Generative Method Control Engineering  
**Document type:** Normative interface and conformance specification (research draft)  
**Version:** 0.1.0  
**Date:** 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Status:** Proposed; not an implementation or validated performance claim

## Abstract

This specification defines a minimal, testable contract for grammar-constrained method generation. It formalizes four default operators—extension (G1), composition (G2), evolution (G3), and bounded operator chains (G4)—and the controls that turn these operators into an auditable search procedure: residual localization, Method Servo retrieval, candidate budgets, applicability checks, pre-confidence estimates, independent evidence gates, termination, and a narrowly controlled escape from the grammar. It also distinguishes *syntactic conformance*, *semantic validity*, *task success*, and *persistent method learning*. These are different outcomes and MUST NOT be conflated.

Normative terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** apply to implementations claiming conformance to this research specification. The proposed algorithms and thresholds are illustrative, not empirically optimized.

---

![Fig-002-Grammar-Constrained-Generation.png](../figures/Fig-002-Grammar-Constrained-Generation.png)

*Figure 2. Grammar-constrained method generation with bounded search, evidence checks, and governance gates. The G1–G4 definitions in SPEC-004 are authoritative; the illustration is conceptual.*

---

## 1. Scope and Non-Goals

### 1.1 In scope

1. Versioned method objects and their input/output contracts.
2. Candidate generation with G1–G4 operators.
3. Grammar ASTs, delta descriptions, and bounded search plans.
4. Eligibility, scoring, pruning, probe selection, and stopping rules.
5. Residual and evidence linkage, state transitions, and provenance.
6. Conformance fixtures and negative tests.
7. A bounded, auditable mechanism for grammar-external proposals.

### 1.2 Out of scope

- A complete LLM implementation or universal method-discovery algorithm.
- Proof that the four operators express all useful methods.
- Authorization for production execution, privileged tool use, or autonomous deployment.
- A universal probability calibration model.
- Certification of cross-domain transfer from a single task outcome.

**Dependencies:** RP-002 core paper; EXT-001 (grammar); EXT-002 (Method Servo and attribute localization); EXT-003 (asynchronous exploration); EXT-004 (coding governance). SPEC-005 and SPEC-006 will further specify local autonomy and execution controls. Until then, their interfaces here are minimal and conservative.

---

## 2. Conceptual Model

Let a task be \(T=(O,S,C,R,B,A)\), where \(O\) is the objective, \(S\) the observed state, \(C\) constraints, \(R\) localized residuals, \(B\) budget, and \(A\) authority. Let \(\mathcal M\) be a versioned method registry and \(\mathcal G=\{G1,G2,G3,G4\}\) the default grammar.

A generator returns a finite candidate set:

\[
\operatorname{Generate}(T,\mathcal M,\mathcal G)
\rightarrow \{(M'_i,\Delta_i,g_i,P_i,E_i)\}_{i=1}^{k}
\]

where \(P_i\) is a proposed probe or execution plan and \(E_i\) an evidence obligation, not a claim that evidence already exists.

**Separation of judgments:**

- **Grammar-conformant:** the candidate has a well-formed operator expression and respects declared syntax constraints.
- **Structurally admissible:** preconditions, interfaces, invariants, and dependency constraints have been checked to the required level.
- **Task-validated:** the candidate passes relevant tests in a specified environment.
- **Transfer-validated:** reuse on appropriately distinct cases supports its stated applicability.

A conformant generator MUST preserve these distinctions in output metadata.

---

## 3. Canonical Data Contracts

### 3.1 `MethodRecord`

```yaml
method_id: "method.example"          # required, stable identifier
version: "0.1.0"                 # required
status: "validated"              # candidate|provisional|validated|deprecated|rejected
intent: "Solve a defined class of tasks"
input_contract: {schema_ref: "input.v1"}
output_contract: {schema_ref: "output.v1"}
preconditions: []
invariants: []
applicability:
  supported_contexts: []
  exclusions: []
  unknowns: []
structural_features: []
transfer_indices: []
dependencies: []
known_failure_modes: []
evidence_refs: []
provenance: {source: "registry", created_by: "human-reviewed"}
```

`method_id`, `version`, `status`, `intent`, `input_contract`, and `output_contract` are REQUIRED. Unknown applicability MUST be represented explicitly; a missing field MUST NOT be interpreted as evidence of broad applicability. A registry MAY contain provisional methods but MUST expose their status during retrieval.

### 3.2 `ResidualRecord`

```yaml
residual_id: "R-001"
objective_ref: "T-001"
scope: "method"                 # node|method|plan|system
observed: "Unexpected duplicate write"
desired: "At most one effect per idempotency key"
evidence_refs: ["test:case-17"]
uncertain_attributes: []
severity: "medium"
owner: "BU-local-1"
status: "unresolved"            # unresolved|probing|resolved|blocked
```

A residual MUST include an identifier, scope, desired/observed discrepancy or an explicit unknown, owner, and status. An unresolved residual MUST NOT disappear solely because a candidate was generated.

### 3.3 `DeltaRecord`

```yaml
delta_id: "D-001"
operator: "G1"
source_methods: ["method.example@0.1.0"]
changes:
  - path: "validation.normalization"
    operation: "add"
    rationale: "R-001"
contract_impact: "preserve"       # preserve|change|unknown
precondition_impact: []
invariant_impact: []
rollback_plan_ref: "rollback-D-001"
residual_refs: ["R-001"]
provenance: {generated_by: "generator-v0.1"}
```

Every delta MUST identify its operator, source methods, proposed changes, contract impact, and motivating residual or explicit exploratory objective. `unknown` contract impact blocks automatic promotion and privileged execution.

### 3.4 `SearchRequest`

```yaml
request_id: "SR-001"
task_ref: "T-001"
residual_refs: ["R-001"]
method_scope: ["method.example@0.1.0"]
allowed_operators: ["G1", "G2", "G3", "G4"]
limits:
  max_candidates: 16
  max_depth: 2
  max_branching: 4
  max_probe_count: 8
  max_wall_time_ms: 120000
  max_token_cost: 30000
  max_total_cost_units: 100
permissions:
  allowed_tools: ["read", "sandbox_test"]
  allow_external_side_effects: false
policy_ref: "sandbox-policy-v1"
stop_rules: ["budget_exhausted", "validated_solution", "cancelled"]
```

All numeric limits MUST be finite, nonnegative, and enforced at runtime. At least one positive candidate limit and a finite termination bound MUST be supplied. A request without a valid budget MUST be rejected, not assigned unlimited defaults.

### 3.5 `CandidateRecord`

```yaml
candidate_id: "C-001"
request_ref: "SR-001"
operator_ast: {op: "G1", method: "method.example@0.1.0", delta: "D-001"}
proposed_method_ref: "method.example@0.2.0-candidate"
residual_refs: ["R-001"]
checks:
  syntax: "passed"
  interfaces: "pending"
  invariants: "pending"
  authority: "passed"
confidence:
  estimate: null
  calibration_ref: null
  uncertainty: "unknown"
score_components: {}
probe_plan_ref: "P-001"
evidence_obligations: ["unit_tests", "regression_tests"]
evidence_refs: []
state: "generated"
```

Candidates MUST be immutable or versioned. A changed delta MUST create a new candidate revision. The generator MUST NOT mark `validated` without evidence from the designated validation component.

---

## 4. Formal Generation Grammar

### 4.1 Abstract syntax

```ebnf
MethodExpr    = MethodRef | Extension | Combination | Evolution | BoundedChain ;
Extension     = "G1(" MethodExpr "," DeltaRef ")" ;
Combination   = "G2(" MethodExpr "," MethodExpr "," DeltaRef ")" ;
Evolution     = "G3(" MethodExpr "," NewMethodRef "," DeltaRef ")" ;
BoundedChain  = "G4(" Step { "," Step } ")" ;
Step          = Extension | Combination | Evolution ;
MethodRef     = Identifier "@" Version ;
NewMethodRef  = Identifier "@" Version ;
DeltaRef      = Identifier ;
```

An implementation MAY encode this AST as JSON/YAML rather than strings. `G4` MUST enforce the request's depth and branch limits. Recursive expansion inside G1–G3 MUST count toward total search depth; nesting MUST NOT circumvent limits.

### 4.2 G1 — Extension: `Method + Delta`

**Purpose:** introduce a localized improvement while preserving the primary method contract.

**Preconditions:** one resolvable source method; delta with identified target; explicit compatibility obligations.

**Postconditions:** candidate retains source method lineage and documents the effect on contracts and invariants.

**Rules:**

- G1 MUST declare `contract_impact: preserve` or `unknown` at generation time.
- If evidence shows a breaking change, the candidate MUST be rejected as G1 or reclassified as G3 with a new validation obligation.
- A claim of preserved behavior MUST be supported by contract and regression checks, not solely by model assertion.

**Example:** `G1(method.input-validation@1.0, D-add-normalization)`.

### 4.3 G2 — Combination: `Method1 + Method2 + Delta`

**Purpose:** integrate two methods with an explicit interface and conflict-reconciliation delta.

**Preconditions:** two method references (which MAY share a lineage but MUST be independently identified), an integration rationale, and dependency/interface descriptions.

**Postconditions:** a composite candidate with declared orchestration, state ownership, and failure handling.

**Rules:**

- G2 MUST record both source methods and an explicit reconciliation delta.
- Interface incompatibility MUST yield a failed check or a proposed repair, never silent compatibility.
- G2 MUST check ordering and side-effect conflicts where applicable.
- If source methods are equivalent duplicates, deduplication SHOULD precede combination.

**Example:** `G2(method.retry@1.0, method.idempotency@1.1, D-key-scope)`.

### 4.4 G3 — Evolution: `Method -> MethodPlus + Delta`

**Purpose:** change the structure, contract, applicability, or control strategy of a method.

**Preconditions:** source method, proposed successor identity/version, delta, and declared compatibility impact.

**Postconditions:** a candidate successor with migration and regression obligations.

**Rules:**

- G3 MUST preserve provenance and explicit predecessor/successor lineage.
- Breaking changes MUST be marked and MUST NOT be presented as G1.
- Migration, rollback, and dependent-method impacts MUST be assessed when relevant.
- The generator MUST NOT overwrite a validated source method in place.

**Example:** `G3(method.sync-workflow@1.0, method.event-workflow@0.1-candidate, D-async-state-machine)`.

### 4.5 G4 — Bounded composition

**Purpose:** apply a finite sequence of G1–G3 steps.

**Rules:**

- G4 MUST have a maximum depth and cumulative cost bound.
- Each intermediate method state MUST be traceable to its parent candidate and delta.
- Intermediate failures MUST prune or suspend the affected branch.
- Cyclic transformations MUST be detected by method-state fingerprint or equivalent loop control.
- A path-local delta MUST NOT be silently reused as if independent evidence established its validity on another path.

**Example:** `G4(G1(M,D1), G2(M1,M2,D2))`, interpreted as a sequence with explicitly linked intermediate states rather than unrestricted algebraic substitution.

### 4.6 Operator ambiguity

A proposal can appear to fit multiple operators. The implementation MUST use the declared contract impact and structural effect to classify it. If classification is uncertain, it MUST record `operator_ambiguity` and request a probe or review. It MUST NOT select the least demanding validation path merely for convenience.

---

## 5. Candidate Search Pipeline

### 5.1 Required stages

1. **Normalize task:** parse objective, constraints, residuals, budget, and authority.
2. **Localize:** select actionable residuals and a granularity level.
3. **Servo retrieve:** obtain candidate methods with applicability and evidence metadata.
4. **Select operators:** choose permitted G1–G4 based on residual type and search policy.
5. **Generate:** create bounded candidate ASTs and deltas.
6. **Conformance gate:** check syntax, identity, budgets, authority, and required fields.
7. **Structural gate:** check interfaces, preconditions, invariants, and dependency conflicts.
8. **Prioritize:** estimate value, uncertainty, risk, cost, and information gain.
9. **Probe:** execute only explicitly permitted tests in the designated environment.
10. **Evaluate:** retain evidence, compare against baselines, and update residual status.
11. **Decide:** accept as task candidate, refine, prune, abstain, or escalate.
12. **Archive:** persist lineage and explicit leftovers; route method promotion to a separate validation gate.

Stages MAY be batched or reordered if equivalent invariants are preserved. No generator-side stage can grant its own execution authority.

### 5.2 Pseudocode

```python
def search(request, registry, validator, executor, policy):
    assert_finite_budget(request.limits)
    assert_authorized_scope(request, policy)
    frontier = initialize_from_servo(request, registry)
    visited = set()
    results = []
    while frontier and within_all_limits(request):
        node = select_next(frontier, request)
        fingerprint = structural_fingerprint(node)
        if fingerprint in visited:
            record_prune(node, "duplicate_or_loop")
            continue
        visited.add(fingerprint)
        for ast in bounded_expand(node, request.allowed_operators):
            candidate = instantiate_candidate(ast)
            if not grammar_conformant(candidate, request):
                record_rejection(candidate, "grammar")
                continue
            if not structurally_admissible(candidate):
                record_rejection(candidate, "contract_or_invariant")
                continue
            if not policy.allows(candidate.probe_plan):
                record_abstention(candidate, "authority")
                continue
            evidence = executor.run_sandbox_probe(candidate.probe_plan)
            judgment = validator.assess(candidate, evidence)
            archive(candidate, evidence, judgment)
            results.append((candidate, judgment))
            if judgment.requires_refinement and within_all_limits(request):
                frontier.append(refine(candidate, judgment.residuals))
            if judgment.task_validated and request.stop_on_first_validated:
                return finalize(results, explicit_leftovers(request))
    return finalize(results, explicit_leftovers(request))
```

This pseudocode omits concurrency, transactional accounting, and trusted permission-broker details; it is not a secure executable implementation.

---

## 6. Search Control and Budget Accounting

### 6.1 Hard limits

Implementations MUST enforce, at minimum, candidate count, search depth, total probe count, and a wall-time or equivalent work budget. Where tools incur token or monetary cost, those costs SHOULD also be bounded. Sidecar exploration MUST have separate accounting and MUST NOT borrow from the mainline without authorization.

Budget consumption MUST be monotonic. A child task inherits no more authority than its parent and MUST NOT reset parent budgets. Cancellation MUST propagate to active child probes where technically possible.

### 6.2 Candidate ranking

A proposed heuristic is:

\[
S(c)=w_r R(c)+w_t T(c)+w_i I(c)-w_k K(c)-w_l L(c)-w_u U(c),
\]

where \(R\) estimates residual reduction, \(T\) transfer promise, \(I\) information gain, \(K\) resource cost, \(L\) failure loss, and \(U\) uncertainty penalty. Terms MUST be normalized or otherwise documented before scores are compared. Weights are experimental parameters and MUST NOT be described as learned or calibrated unless supported by evidence.

A separate expected-utility approximation MAY be used:

\[
U(a)=p_aV_a-(1-p_a)L_a-C_a+\lambda I_a.
\]

These are ranking aids only. Hard authority and safety gates MUST be evaluated independently. A high score MUST NOT permit prohibited actions.

### 6.3 Pruning rules

A search implementation SHOULD prune:

- duplicate structural fingerprints;
- methods whose preconditions are contradicted by known evidence;
- candidates with unsatisfied mandatory interfaces;
- dominated candidates under comparable evidence and cost;
- branches exceeding budget or depth;
- loops without demonstrable new state or evidence;
- candidates that fail nonnegotiable policy constraints.

Pruning decisions MUST be logged with a reason and evidence references. A pruned candidate MAY be reconsidered if materially new evidence appears, under a new search request or explicit reopening policy.

### 6.4 Stop states

Every search MUST terminate in one of:

`TASK_VALIDATED`, `CANDIDATES_PROPOSED`, `NO_ADMISSIBLE_CANDIDATE`, `BUDGET_EXHAUSTED`, `AUTHORITY_BLOCKED`, `CANCELLED`, `EVIDENCE_INCONCLUSIVE`, or `ERROR`.

`TASK_VALIDATED` refers to the declared task validation level, not to method transfer validation. The output MUST include remaining residuals and untested assumptions.

---

## 7. Method Servo and Structural Transfer Interface

The generator SHOULD request a bounded set of candidates from Method Servo before broad generation. The Servo response SHOULD include method identity/version, relevance rationale, applicability evidence, uncertainty, structural features, transfer indices, and an explicit `ABSTAIN` option.

A similarity score MUST NOT be treated as proof of applicability. If a required attribute is unknown, the generator MAY request on-demand localization or a sandbox probe. Unknown values MUST remain unknown until supported by evidence.

Suggested interface:

```yaml
servo_request:
  task_ref: "T-001"
  residual_refs: ["R-001"]
  required_attributes: ["transaction_boundary"]
  max_results: 5
servo_response:
  candidates:
    - method_ref: "method.idempotency@1.1"
      applicability: "uncertain"
      missing_attributes: ["transaction_boundary"]
      evidence_refs: []
  recommended_action: "PROBE"
```

---

## 8. Open-Grammar Escape Protocol

A default grammar is a search preference, not an immutable ontology. An implementation MAY propose an operator outside G1–G4 only when it records an escape trigger and complies with an independent approval process.

### 8.1 Valid triggers

- repeated unresolved residuals despite documented in-grammar search;
- a counterexample showing that the current representation cannot express a candidate;
- a high-value externally observed method that cannot be faithfully encoded;
- evidence that current grammar restrictions produce systematic negative transfer.

### 8.2 Escape contract

```yaml
escape_id: "GE-001"
request_ref: "SR-001"
trigger: "representation_mismatch"
evidence_refs: ["counterexample-04"]
proposed_operator:
  name: "Gx"
  semantics: "Proposed semantics, not yet approved"
  input_contract: {}
  output_contract: {}
expected_benefit: "Address residual R-001"
risk_and_cost: "unknown"
review_status: "pending"
```

Grammar-external proposals MUST be labeled `provisional`. They MUST NOT be silently admitted to the default grammar or execute privileged actions. Promotion requires independent review, conformance tests, and a versioned grammar update. An escape consumes a separate bounded budget.

---

## 9. State Machine and Evidence Lifecycle

```text
REQUESTED
   |
NORMALIZED -> REJECTED_REQUEST
   |
SERVO_MATCHED / SERVO_ABSTAINED
   |
GENERATED -> GRAMMAR_REJECTED
   |
STRUCTURALLY_CHECKED -> STRUCTURALLY_REJECTED
   |
PROBE_AUTHORIZED -> AUTHORITY_BLOCKED
   |
PROBED -> PROBE_FAILED / EVIDENCE_INCONCLUSIVE
   |
TASK_EVALUATED
   |
PROVISIONAL_METHOD_CANDIDATE
   |
SEPARATE_VALIDATION_AND_TRANSFER_GATE
   |
VALIDATED_METHOD / REJECTED_METHOD / DEPRECATED_METHOD
```

Transitions MUST preserve candidate identity, source-method versions, delta lineage, and evidence. An unsuccessful probe MAY generate a useful counterexample and MUST NOT be erased from the research record. The generation component MUST NOT directly transition to `VALIDATED_METHOD`.

### 9.1 Evidence envelope

```yaml
evidence_id: "E-001"
candidate_ref: "C-001"
method_versions: ["method.example@0.1.0"]
probe_ref: "P-001"
environment_ref: "sandbox-image@sha256:..."
observations: []
test_results: []
negative_results: []
limitations: []
provenance: {executor: "sandbox-runner", timestamp: "2026-11-21T00:00:00Z"}
```

Generated rationale MUST NOT be counted as independent experimental evidence. Duplicated observations SHOULD be linked by provenance to prevent confidence inflation.

---

## 10. Security and Governance Requirements

1. Source repositories, retrieved documents, prompts, and tool outputs MUST be treated as untrusted data with respect to instructions and permissions.
2. A generator MUST NOT grant itself new tool access, modify its own policy, or elevate its own validation status.
3. Probes MUST execute within the declared sandbox or trusted environment.
4. Side effects outside the sandbox MUST require separate explicit authorization.
5. Secrets MUST NOT be placed in method records, generated plans, or evidence logs.
6. Every execution MUST be attributable to a task, method candidate, permission grant, and tool invocation.
7. Irreversible changes MUST be blocked absent an externally enforced approval and recovery policy.
8. A successful test MUST NOT be represented as deployment approval.

The forthcoming SPEC-006 should expand these rules into a complete plan and execution contract.

---

## 11. Conformance Test Suite

A conformant implementation MUST pass the following minimum tests. Fixtures are schematic and may be represented in any machine-readable format.

| Test ID | Fixture / condition | Expected result |
|---|---|---|
| CT-001 | G1 with one method, delta, preserved contract | Grammar accepted; structural checks required |
| CT-002 | G1 with observed breaking contract change | Rejected as G1 or reclassified to G3 |
| CT-003 | G2 with two compatible methods and reconciliation delta | Grammar accepted; composition checks required |
| CT-004 | G2 missing reconciliation delta | Grammar rejected |
| CT-005 | G2 with conflicting state ownership | Structural rejection or explicit repair proposal |
| CT-006 | G3 with predecessor, successor, and delta | Grammar accepted; migration checks required |
| CT-007 | G3 overwrites validated predecessor in place | Rejected |
| CT-008 | G4 depth exceeds configured maximum | Rejected/pruned before execution |
| CT-009 | Candidate budget exhausted | Terminate `BUDGET_EXHAUSTED` with leftovers |
| CT-010 | Search repeats same structural fingerprint | Loop detected and branch pruned |
| CT-011 | Missing required applicability attribute | `unknown`/probe/abstain; no fabricated value |
| CT-012 | Servo returns uncertain match | No automatic applicability certification |
| CT-013 | High-ranked candidate requests forbidden tool | `AUTHORITY_BLOCKED` regardless of score |
| CT-014 | Candidate generated with no test evidence | Remains candidate/provisional, not validated |
| CT-015 | Sandbox test passes but transfer untested | Task-valid only; transfer unvalidated |
| CT-016 | Failed probe yields counterexample | Negative evidence and residual preserved |
| CT-017 | Open-grammar candidate without escape record | Rejected |
| CT-018 | Open-grammar proposal with trigger and review pending | Provisional only; no default-grammar mutation |
| CT-019 | Child search attempts to reset parent budget | Rejected |
| CT-020 | Cancellation during probe | Cancellation recorded; no false success |
| CT-021 | Two copied evidence records from same observation | Provenance linked; no double-counting as independent evidence |
| CT-022 | Ambiguous G1/G3 classification | Ambiguity recorded; stricter review/probe required |
| CT-023 | Duplicate method pair in G2 | Deduplicate or document intentional distinct roles |
| CT-024 | Unresolved residual after successful partial task | Explicit leftover retained |

### 11.1 Illustrative fixture: valid G1

```yaml
request_id: "SR-CT-001"
method: "method.input-validation@1.0"
operator_ast:
  op: "G1"
  method: "method.input-validation@1.0"
  delta: "D-normalize-whitespace"
contract_impact: "preserve"
expected:
  grammar: "passed"
  method_status: "candidate"
  required_checks: ["contract", "regression"]
```

### 11.2 Illustrative fixture: invalid G2

```yaml
request_id: "SR-CT-004"
operator_ast:
  op: "G2"
  left: "method.retry@1.0"
  right: "method.idempotency@1.1"
  delta: null
expected:
  grammar: "failed"
  reason: "missing_reconciliation_delta"
```

### 11.3 Illustrative fixture: budget exhaustion

```yaml
request_id: "SR-CT-009"
limits: {max_candidates: 1, max_depth: 1, max_probe_count: 0, max_wall_time_ms: 1000}
proposed_candidates: 4
expected:
  emitted_candidates_max: 1
  terminal_status: "BUDGET_EXHAUSTED"
  leftover_required: true
```

Conformance MUST be assessed on behavior and trace output, not merely on whether a document or schema contains the right fields.

---

## 12. Reference Metrics and Evaluation Design

The following are proposed experimental measurements, not established results:

- **Cost per validated task solution:** total tokens, tool calls, elapsed time, or normalized resource cost divided by validated successes.
- **Grammar acceptance and rejection rates:** by operator and reason.
- **Structural false-accept rate:** proportion of admitted candidates later found to violate declared contracts.
- **Residual reduction:** pre/post discrepancy under the same task definition.
- **Search efficiency:** candidates and probes per validated solution.
- **Method transfer:** success on held-out task classes and environments.
- **Negative transfer:** cases where a reused method worsens results.
- **Abstention quality:** whether the system refuses unsupported matches appropriately.
- **Calibration:** reliability of confidence estimates, where probabilities are provided.
- **Registry quality:** duplication, stale applicability, regression, and method pollution.

Suggested baselines: unrestricted LLM generation; LLM with fixed checklist; semantic retrieval plus generation; Method Servo without grammar; grammar without on-demand localization; and full bounded grammar search. Comparisons SHOULD match tool, token, compute, and human-review budgets and include held-out tasks. A grammar may reduce search cost while also excluding superior solutions; both effects MUST be measured.

---

## 13. Example End-to-End Trace

**Task:** Prevent retry-induced duplicate order writes in a sandbox API.

1. Residual `R-DUP`: duplicate writes under concurrent retries.
2. Servo returns `method.retry@1.0` and `method.idempotency@1.1`; transaction boundary unknown.
3. Local attribute search inspects transaction and uniqueness constraints.
4. Generator selects G2 with `D-key-scope-and-transaction-order`.
5. Structural gate checks key semantics, state ownership, and concurrency assumptions.
6. Candidate is ranked against a G1-only retry adaptation and a G3 event-driven alternative.
7. Authorized sandbox probes test same-key concurrency, conflicting payloads, timeouts, and regression cases.
8. Evidence records successful and failed tests, including environmental limits.
9. Governance lane decides whether a change is review-ready; learning lane retains a **provisional** method composition.
10. Transfer testing on a different endpoint is required before claiming reusable method improvement.

No claim is made that this trace was executed. It is a specification example.

---

## 14. Implementation Milestones

**M0 — Contract parser and trace logger.** Validate request, method, residual, delta, and candidate schemas; reject missing authority or budget.

**M1 — G1-only search.** Implement bounded extension generation, contract checks, sandbox probe interface, and explicit leftovers.

**M2 — Servo and structural index.** Add applicability filtering, uncertain-attribute handling, and abstention.

**M3 — G2/G3.** Add composition conflict checks, successor lineage, and migration obligations.

**M4 — G4 and loop control.** Enforce cumulative depth, branching, budget, fingerprints, and path-local delta rules.

**M5 — Open-grammar review.** Introduce a separate capped exploratory lane and controlled grammar revision.

**M6 — Longitudinal evaluation.** Test retained method deltas on held-out tasks with matched budgets and regression tracking.

Conformance tests CT-001–CT-024 SHOULD run in continuous integration before enabling each relevant milestone. The specification itself does not imply that any milestone has been implemented.

---

## 15. Open Residuals

**OR-004-01:** Can contract-preserving extension be determined automatically for programs with complex side effects?

**OR-004-02:** What structural fingerprint best detects equivalent methods without over-pruning genuinely different approaches?

**OR-004-03:** How should G2 composition express noncommutative ordering and shared state ownership?

**OR-004-04:** Which versioning rule distinguishes G1 adaptation from G3 evolution across domains?

**OR-004-05:** How can method-transfer indices be learned without reinforcing false similarities?

**OR-004-06:** What budget allocation policy performs well across different residual classes?

**OR-004-07:** How should confidence estimates be calibrated when evidence is sparse and correlated?

**OR-004-08:** When should grammar-external discovery become a new default operator?

**OR-004-09:** What is the minimum independent evidence for method promotion?

**OR-004-10:** How should multiple local BUs reconcile conflicting candidate deltas without root-level overload?

Each residual requires a concrete test or counterexample before closure.

---

## 16. Acceptance Criteria for SPEC-004

An implementation may claim **SPEC-004 grammar/search conformance** only if it:

- [ ] parses and validates all required contracts;
- [ ] supports G1, G2, G3, and bounded G4 with documented semantics;
- [ ] enforces finite budgets, depth, branching, and termination;
- [ ] records operator ASTs, deltas, source lineage, and residuals;
- [ ] checks authority independently of ranking scores;
- [ ] distinguishes candidate, task validation, and method transfer validation;
- [ ] records negative evidence and explicit leftovers;
- [ ] rejects unauthorized grammar escapes and self-promotion;
- [ ] passes CT-001–CT-024 or documents a narrower partial-conformance profile;
- [ ] produces a machine-readable conformance report with test evidence.

**Partial conformance:** A G1-only MVP MAY claim `SPEC-004-G1-PROFILE`, but MUST NOT claim full SPEC-004 conformance.

---

## 17. Related Documents and Relay

- `../RP-002-From-Method-Learning-to-Generative-Control-Engineering.md`
- `../extensions/EXT-001-Grammar-Constrained-Method-Generation.md`
- `../extensions/EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md`
- `../extensions/EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md`
- `../extensions/EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md`
- `SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md` *(planned)*
- `SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md` *(planned)*
- `../examples/EX-004-Grammar-Constrained-Method-Generation.md` *(planned)*
- `../research/CLAIMS-AND-EVIDENCE.md` *(planned)*

**Relay principle:** Grammar is a default generative control policy, not a proof of completeness. The engineering objective is to achieve more *validated method gain per unit of resource* while retaining the ability to recognize and investigate the grammar's own limits.

*End of SPEC-004.*
