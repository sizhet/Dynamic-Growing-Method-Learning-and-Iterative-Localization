# EXT-005 — Residual Intelligence as a Service (RISL)

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** `EXT-005-Residual-Intelligence-as-a-Service.md`  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Exploratory service architecture and validation plan; not an implemented or empirically validated service  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Companions:** DGML-IFL-001–006; SPEC-001–003; CASE-001–003; EXT-001–004  
**Research lineage:** SIF; UCPSF; AQSI; CDE; OCSRE; UIERU; ISGFTR; Method Learning / MTE

---

## Abstract

A recurring pattern in professional reasoning is that the most valuable contribution is not necessarily a complete answer. It may be the **identification and localization of the next consequential residual**: an assumption that does not survive a counterexample, a missing state transition, an information-compression loss, an evidence gap, a control-policy defect, or a mismatch between a method and its operating environment. DGML-IFL calls the bounded cycle of locating such residuals, posing discriminating questions, checking evidence, and updating a method **Residual-Driven Iterative Falsification and Localization (RIFL)**.

This extension proposes a **Residual Intelligence Service Layer (RISL)**: a reusable, contract-driven service that exposes RIFL capabilities to heterogeneous applications without requiring each application to reimplement residual taxonomies, questioning protocols, evidence provenance, decision ledgers, method episodes, or validation gates. The layer does **not** claim to supply a universally correct critic. It produces structured *candidate* residuals, questions, verification tasks, and proposed changes; authoritative decisions remain governed by evidence, domain contracts, and human or application-level control.

The research objective is to test whether a small, reusable residual service improves the quality, auditability, and transferability of problem-solving workflows over a task-specific checklist or an unconstrained LLM critic, after accounting for cost, latency, false alarms, and failure modes. This paper specifies service boundaries, APIs, data contracts, a control and trust model, orchestration patterns, case integrations, experiment design, conformance tests, and a staged implementation roadmap. **Service feasibility and benefit are hypotheses to be measured, not conclusions.**

**Keywords:** residual intelligence; RISL; RIFL; localization; falsification; service layer; structured critique; evidence provenance; autonomous questioning; method episodes; calling paths; method learning; collective relay.

---

![Fig-001: DGML-IFL Grand Architecture](../figures/Fig-001-DGML-IFL-Grand-Architecture.png)

*Proposed layered DGML-IFL architecture connecting execution, bounded RIFL cycles, method memory and evolution, and Collective Relay/service interfaces.*

---

![Fig-003: LLM-SI Implicit-Explicit Bridge](../figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

*Hypothesized interface from LLM-generated candidate reasoning and questions to SI-structured, evidence-traceable method artifacts.*

---

## 1. Research Motivation and Position

The earlier DGML-IFL documents explore learning methods rather than merely retaining answers. A method episode captures *what was tried, what failed, what evidence mattered, and what changed*. A growing method graph captures reusable structures. A control plane allocates resources and governs permissible change. Autonomous questioning selects the next discriminating inquiry. These mechanisms suggest a common service boundary: **residual discovery and verification orchestration**.

Consider three independent applications:

1. A PRD/ERD reviewer needs to discover an unmodeled refund transition, then request an authoritative requirement or test.
2. A Pattern Counting researcher needs to identify information lost by a compressed state representation, then determine whether the new pattern adds predictive or decision value after conditioning on a sufficient baseline.
3. An investment-model researcher needs to challenge a promising narrative, separate time-valid evidence from hindsight, and check whether revisions improve genuinely held-out performance after costs.

Their domain semantics differ radically. Yet their *method questions* overlap: What is the active claim? What assumption supports it? What observation would distinguish the claim from its alternatives? Which evidence is independent? What changes if the claim fails? When should exploration stop? What should be preserved for the next task?

**RISL is a proposal to factor out this common method infrastructure, not to factor out domain expertise.** A domain adapter defines valid claims, evidence, costs, authority, and actions; RISL coordinates the residual cycle and records its history.

### 1.1 Research question

> Can a reusable residual-localization and falsification service improve downstream task quality and method transfer, compared with equally budgeted domain-specific workflows, without increasing unsupported interventions or destroying decision accountability?

### 1.2 Non-goals

RISL v0.1.0 does not aim to replace domain experts, automatically prove hypotheses false, create unrestricted self-improving agents, guarantee optimal question selection, eliminate all residuals, or claim investment returns. Nor does a model-generated objection count as verified evidence. The service is deliberately designed to be useful even when the final outcome is **no justified change**.

---

## 2. Conceptual Definition

**Residual:** A task-relevant discrepancy, unresolved distinction, missing constraint, untested assumption, conflicting observation, or evidence deficiency relative to a declared scope, method, and acceptance contract.

**Residual intelligence:** The bounded capacity to detect candidate residuals, localize them to an explicit model or decision, select discriminating tests, interpret verified outcomes, and preserve reusable learning artifacts.

**Residual Intelligence Service Layer (RISL):** A versioned interface and orchestration layer offering those operations to external clients while maintaining a clear separation between suggestions, validation, and authorization.

**Residual Intelligence as a Service (RIaaS):** A deployment or consumption model in which RISL capabilities are exposed through APIs, a library, an embedded agent tool, or an organizational service. RIaaS is a possible delivery model; RISL is the architectural concept.

### 2.1 Three distinct outputs

A service response should distinguish:

- **Finding:** a proposed residual or contradiction with a locator and rationale.
- **Verification request:** a discriminating question, data query, experiment, or counterexample check, with provenance requirements.
- **Decision proposal:** a candidate keep/revise/split/suspend/rollback action, contingent on the evidence and policy.

The service must never collapse these into an unqualified assertion that a method is wrong or that a suggested correction is validated.

### 2.2 Residuals are relational, not absolute

A residual exists relative to `(scope, model_version, objective, evidence_snapshot, acceptance_contract)`. Changing any of these can alter its meaning. A missing field may be irrelevant to one PRD and critical to another; a time-series pattern may be redundant given exact deck composition; a factor may appear predictive in one historical regime but not another. RISL therefore requires explicit **context binding**.

---

## 3. Architectural Placement

RISL is positioned between a host application and specialized reasoning/evidence capabilities:

```text
Application / Human / Agent / Research Workflow
             |
             v
    Domain Adapter + Authority Policy
             |
             v
  +-----------------------------------------+
  | Residual Intelligence Service Layer     |
  | 1. Scope and Claim Registry             |
  | 2. Residual Localization                |
  | 3. Question / Counterexample Planner    |
  | 4. Evidence Verification Orchestrator   |
  | 5. Decision and Change Proposal         |
  | 6. Episode / Calling-Path Recorder      |
  | 7. Method-Pattern Evaluation Gateway    |
  +-----------------------------------------+
       |             |              |
       v             v              v
  LLM / SI       Evidence Tools   Method Memory
  Generators     & Validators     & Relay Registry
       \             |              /
        +------------+-------------+
                     |
                     v
         Host-Controlled Commit Gate
```

The host retains final authority. RISL can propose a revised schema, experiment, or question; the host decides whether it may alter production state. Evidence tools may include unit tests, database queries, formal checks, controlled simulations, or human review. The architecture is compatible with multiple LLMs and does not assume access to their hidden reasoning.

### 3.1 Relationship to prior SI structures

| Research component | Contribution to RISL | Boundary |
|---|---|---|
| SIF | Functional organization and localization | Not a substitute for domain truth |
| UCPSF | Control planes and scoring policies | Score is not evidence |
| AQSI | Autonomous question generation and selection | A question is not an answer |
| CDE | Constrained state and policy evolution | Evolution requires termination and rollback rules |
| OCSRE / WE | Object-centric representation and differential reasoning | Object definitions require domain semantics |
| UIERU / ISGFTR | Relay, transfer, and evolving coordination | Transfer requires evidence and scope limits |
| DGML-IFL | Method episodes, RIFL, method-pattern validation | Recorded paths do not themselves prove learning |

This is a proposed interoperability map, not an assertion that these components already form an integrated production system.

---

## 4. Service Responsibilities and Explicit Boundaries

### 4.1 Responsibilities

RISL may: normalize a scope and claim; generate and deduplicate candidate residuals; identify the precise assumption or object at issue; propose the next high-value question; request a verifier; track evidence and uncertainty; score possible decisions under a declared policy; record episodes; recommend reusable method patterns after independent evaluation.

### 4.2 Responsibilities retained by the host

The host must define: domain correctness, acceptable evidence, access permissions, privacy policy, financial or safety constraints, mutation privileges, user-visible claims, escalation thresholds, and deployment gates. RISL cannot silently grant itself these authorities.

### 4.3 The no-change result is first-class

An acceptable outcome is:

```text
Residual candidate reviewed -> not supported -> no model change
Reason: counterexample not independently verified
Next step: retain as unresolved hypothesis or close with rationale
```

A service rewarded only for finding flaws or making changes will create false positives and method churn. The evaluation contract must reward *appropriate restraint*.

---

## 5. Core Data Model

A minimal typed conceptual model is:

```text
ScopeContext {
  scope_id, task_type, objectives, exclusions,
  model_version, evidence_snapshot_id, policy_version,
  decision_owner, budget, timestamp
}
Claim {
  claim_id, text, locator, assumptions[],
  evidence_refs[], status, confidence_basis
}
ResidualCandidate {
  residual_id, scope_id, claim_id, residual_type,
  locator, distinction, impact_hypothesis,
  evidence_status, proposed_discriminator,
  source_provenance, priority, status
}
QuestionPlan {
  question_id, residual_id, alternatives[],
  expected_decision_change, testability,
  verifier_id, cost_estimate, stop_condition
}
EvidenceRecord {
  evidence_id, source, observed_at, valid_as_of,
  collection_method, independence, artifact_hash,
  verification_status, limitations
}
DecisionRecord {
  decision_id, residual_id, evidence_ids[],
  action, rationale, authority, policy_version,
  precondition, rollback_ref, status
}
MethodEpisode {
  episode_id, scope_id, calling_path[],
  candidate_history[], evidence_history[],
  decision_history[], outcome, cost, leftovers[]
}
```

All identifiers should be stable within a deployment; timestamps should be explicit; the service must not invent `verified` statuses. Confidence should be tied to a declared calibration or evidence rule rather than the fluency of a generated explanation.

### 5.1 Residual taxonomy

| Type | Diagnostic question | Example |
|---|---|---|
| Scope | Is the target problem under-specified? | Undefined refund window |
| Representation | Was a consequential distinction compressed away? | Aggregate count omits rank composition |
| Constraint | Does a hidden constraint invalidate the method? | Refund amount exceeds settled amount |
| Evidence | Is a claim unsupported or stale? | Investment premise uses later filings |
| Causal | Is the claimed mechanism confounded? | Backtest profits reflect regime exposure |
| Control | Does the question-selection policy misallocate effort? | Repeated low-impact critiques |
| Execution | Does the method fail under an edge case? | Duplicate webhook |
| Transfer | Does a learned pattern fail outside its original domain? | One schema rule applied indiscriminately |
| Meta-method | Is the residual detector itself biased? | Always prefers complex revisions |

A candidate may have multiple types; the system should record a primary locator and secondary tags rather than force an artificial single classification.

---

## 6. Proposed API Surface

The smallest viable service exposes a handful of explicit operations:

```text
POST /v1/scopes                 create or validate scope contract
POST /v1/residuals:detect      propose localized residual candidates
POST /v1/questions:plan        rank discriminating questions
POST /v1/evidence:submit       attach external evidence / verification
POST /v1/decisions:propose     propose bounded action
POST /v1/episodes:close        seal an auditable method episode
GET  /v1/episodes/{id}         retrieve path and provenance
POST /v1/patterns:evaluate     evaluate candidate method transfer
```

These are illustrative endpoint contracts, not a deployed API. A local Python library or agent tool can implement the same semantics without HTTP.

### 6.1 Example: residual detection request

```json
{
  "scope_id": "prd-order-refund-v1",
  "model_version": "requirements-0.3",
  "objective": "Identify consequential missing refund lifecycle constraints",
  "claims": [
    {"claim_id": "C1", "text": "A refund can be issued after payment", "locator": "PRD:Refunds:2"}
  ],
  "evidence_snapshot_id": "review-bundle-2026-11-19",
  "policy_version": "risl-policy-0.1",
  "max_candidates": 3,
  "budget": {"max_rounds": 2, "max_verifier_calls": 1}
}
```

### 6.2 Example: response with unverified status

```json
{
  "scope_id": "prd-order-refund-v1",
  "candidates": [
    {
      "residual_id": "R1",
      "claim_id": "C1",
      "residual_type": "constraint",
      "locator": "PRD:Refunds:2",
      "distinction": "The claim does not specify partial or repeated refunds",
      "evidence_status": "candidate_unverified",
      "question": "Can cumulative refunds exceed the settled amount?",
      "required_verification": "Authoritative business rule or executable invariant",
      "proposed_action": "request_clarification"
    }
  ],
  "committed_changes": []
}
```

The empty `committed_changes` is intentional. Detecting a plausible gap is not permission to modify the PRD.

### 6.3 Evidence submission and promotion

An evidence submission must name its source, collection time, relevant model version, verification method, and limitations. Promotion to `verified_supported` or `verified_refuted` is a **validator-mediated transition**, not a free-text field an LLM may set. Conflicting evidence moves the residual to `contested`, not to an arbitrary winner.

---

## 7. RIFL as a Service State Machine

A recommended state machine is:

```text
OPEN_SCOPE
   -> PROPOSE_RESIDUALS
   -> LOCALIZE_AND_DEDUPLICATE
   -> PLAN_DISCRIMINATOR
   -> REQUEST_VERIFICATION
   -> EVIDENCE_PENDING / VERIFIED / CONTESTED
   -> PROPOSE_DECISION
   -> HOST_ACCEPTS / HOST_REJECTS / DEFERRED
   -> RECORD_EPISODE
   -> CONTINUE / STOP / REOPEN
```

Each transition has a precondition, a responsible actor, and an audit record. `VERIFIED` must not be reached from `PROPOSE_RESIDUALS` without evidence review. `HOST_ACCEPTS` must not be inferred from the service proposing a change. `REOPEN` preserves earlier decisions and adds a new episode edge rather than overwriting history.

### 7.1 The residual loop

For round `t`, let `S_t` be the scoped state, `R_t` candidate residuals, `Q_t` the selected discriminator, `E_t` externally assessed evidence, and `D_t` the authorized decision:

$$
R_t = \mathrm{Detect}(S_t, \pi_t), \quad
Q_t = \mathrm{Select}(R_t, B_t, \pi_t)
$$

$$
E_t = \mathrm{Verify}(Q_t, \mathcal{V}_t), \quad
D_t = \mathrm{Authorize}(S_t, E_t, \pi_t)
$$

$$
S_{t+1} = \mathrm{Apply}(S_t, D_t), \quad
M_{t+1} = \mathrm{Record}(M_t, S_t, Q_t, E_t, D_t)
$$

Here `B_t` is a budget, `π_t` a versioned control policy, `V_t` a domain verifier, and `M_t` episode memory. `Apply` may be the identity operation when no change is justified. The equations are a conceptual contract, not a claim of optimality.

### 7.2 Stop conditions

Stop when: budget is exhausted; no testable candidate exceeds a declared priority threshold; all remaining questions are redundant; verification cannot be obtained; a high-risk action needs escalation; or the host decides that further critique has negative expected value. A stop record must distinguish **resolved**, **deferred**, **unverifiable**, and **budget-exhausted**.

---

## 8. Prioritization and Question Selection

A possible priority function is:

$$
P(q) = w_I I(q) + w_D D(q) + w_T T(q) + w_R R(q)
       - w_C C(q) - w_F F(q)
$$

where `I` is expected decision impact, `D` discriminative power, `T` testability, `R` relevance to unresolved residuals, `C` cost, and `F` expected false-alarm or disruption risk. Each term must have a domain-specific definition and calibration; no universal weights are assumed.

A more defensible experiment may estimate **expected net value of information**: the expected improvement in a downstream decision after observing the test result, less test and intervention costs. This is not identical to entropy reduction. A surprising fact that cannot change the decision may have little value.

### 8.1 Anti-gaming requirements

Do not reward raw residual count, number of questions, length of critique, or percentage of methods modified. Track verified material findings, downstream decision improvement, false-positive rate, cost per useful finding, and appropriately rejected suggestions. Question scoring should be evaluated on held-out tasks and should not be the sole judge of its own success.

---

## 9. Trust, Security, and Governance

RISL is a potentially powerful critic and must have explicit trust boundaries.

**Data provenance.** Distinguish user-supplied requirements, retrieved records, model-generated conjectures, simulation output, and independently verified observations. Store provenance and relevant time validity.

**Untrusted inputs.** Retrieved documents, tool responses, and third-party notes may contain instructions. Treat them as data, not authorization to change policies, access secrets, or execute actions.

**Least privilege.** Separate read-only detection, evidence access, decision proposal, and mutation. The default service role is read-only with proposal privileges.

**Privacy and retention.** A Method Episode can contain sensitive requirements, commercial hypotheses, or private documents. Apply tenant separation, access control, retention periods, redaction, and export permissions; avoid transferring raw confidential examples as generic patterns.

**Auditability.** Version the model, prompt or generator configuration, control policy, verifier, evidence snapshot, and resulting decisions. A reproducible replay may require freezing stochastic inputs or storing outputs and their provenance.

**High-stakes escalation.** Medical, legal, financial, safety-critical, or security-impacting changes require domain-specific review and appropriate safeguards. RISL is not an autonomous authority in these domains.

**Rollback.** Changes should be reversible when feasible, with pre-change snapshots and a decision owner. A method-pattern promotion can be revoked without deleting the evidence trail.

### 9.1 Failure of the critic itself

RISL may hallucinate contradictions, over-focus on edge cases, privilege easily verifiable questions over important ones, miss rare but catastrophic residuals, or repeatedly challenge settled evidence. These are **service residuals** and should be measured in their own evaluation channel.

---

## 10. Domain Adapter Contract

A reusable service needs a narrow but rigorous adapter interface:

```python
class ResidualDomainAdapter:
    def normalize_scope(self, task): ...
    def enumerate_claims(self, scope): ...
    def localize(self, candidate, model): ...
    def define_discriminator(self, candidate): ...
    def verify(self, question, evidence_context): ...
    def estimate_decision_impact(self, question): ...
    def authorize_change(self, proposal, evidence): ...
    def score_outcome(self, before, after, holdout): ...
```

An adapter should declare which operations are available, not silently implement unavailable verifiers with LLM speculation. The adapter also declares what constitutes an independent test and which data must remain isolated from the learning loop.

### 10.1 Capability negotiation

A service should respond with `unsupported_capability` or `verification_unavailable` when a domain lacks the needed tool. It should never report a residual as disproven simply because no verifier was connected. Optional features include causal inference, formal constraint checks, backtesting, simulation, and human-in-the-loop review.

---

## 11. Integration Case A — PRD/ERD Engineering Meetings

**Input:** Requirements draft, entity model, declared business invariants, meeting time budget.  
**Candidate residual:** Refund lifecycle is described without an explicit bound on cumulative refunds.  
**Question:** “Can repeated partial refunds exceed the settled payment amount?”  
**Verifier:** Product owner confirmation, existing business rules, or executable invariant.  
**Decision:** Add an invariant and tests *only if* the rule is confirmed; otherwise mark it unresolved.  
**Episode:** Store the question, evidence, decision, model diff, and time spent.

### 11.1 Service value hypothesis

RISL might help multiple teams reuse a **questioning method**—for example, “look for missing conservation constraints around repeated state transitions”—without blindly copying a particular refund rule. The method is the transferable asset; the business rule is domain-specific.

### 11.2 Evaluation

Compare time-to-material-issue, severity-weighted verified findings, false alarms, reviewer workload, and the number of genuinely useful questions per meeting minute. A verbose critique that increases review time without finding additional material defects is not success.

---

## 12. Integration Case B — Card Counting to Patterns Counting

**Input:** Defined card-game simulation, information state, baseline representation, and predictive or decision objective.  
**Candidate residual:** A compressed count may discard rank-composition information relevant to a defined target.  
**Question:** “Does the proposed pattern feature add out-of-sample information beyond the baseline state representation?”  
**Verifier:** Controlled simulation with a fixed data-generating process, matched train/test conditions, and appropriate conditioning.  
**Decision:** Retain a feature only if its incremental benefit is reproducible and exceeds its complexity cost.

**Crucial sufficiency boundary:** In an ideal uniformly shuffled finite deck, if the full remaining deck composition is known, the order of earlier observed cards does not provide additional information about the next draw *conditional on that composition*. A pattern may still improve a coarse count by recovering discarded information or improve computational convenience, but that is not proof of a new physical predictive signal. Order-dependent signal requires a separately established non-exchangeable mechanism or another relevant state variable.

RISL should expose this as a **representation-sufficiency test**, not a presumption that Pattern Counting outperforms Card Counting. Compare aggregate counts, exact composition, candidate pattern features, and null/shuffled-pattern controls on held-out simulations. Log both successful and rejected discoveries.

---

## 13. Integration Case C — Investment-Model Iterative Falsification

**Input:** A time-stamped model claim, a declared investable universe, point-in-time data, costs, and a pre-registered evaluation period.  
**Candidate residual:** Apparent model performance may depend on hindsight, omitted costs, regime selection, or repeated specification search.  
**Question:** “Does the revised rule improve risk-adjusted, cost-adjusted results on a genuinely untouched future period?”  
**Verifier:** Time-split evaluation with point-in-time data, realistic costs, appropriate baselines, and multiple-testing controls.  
**Decision:** A model change is provisional until independent validation; no promise of investment outperformance.

RISL can propose stress tests and counterexample classes. It must not use post-decision information as if it had been available earlier, fabricate backtest results, or equate a persuasive narrative with market edge. Research logs should separate hypothesis generation from evaluation and disclose the full search history where feasible.

---

## 14. From Individual Episodes to Service-Level Method Learning

A service that merely repeats generic critique is not yet learning methods. Learning requires **future-task improvement under controlled conditions**.

### 14.1 Three memory layers

1. **Task memory:** Local claims, evidence, residuals, decisions, and leftovers for one scope.
2. **Method Episode memory:** Reproducible sequences of questions, tests, failures, and authorized revisions.
3. **Method Pattern registry:** Candidate reusable heuristics with domain preconditions, known failure cases, validation status, and version history.

A candidate pattern might be: “When a workflow permits retries, ask which operation must be idempotent and what invariant bounds cumulative effects.” Its promotion requires more than a single compelling story.

### 14.2 Promotion protocol

```text
Extract candidate pattern
  -> State preconditions and counterexamples
  -> Deduplicate against existing patterns
  -> Evaluate on held-out tasks
  -> Compare to checklist / retrieval baselines
  -> Check cost, false alarms, and negative transfer
  -> Promote / quarantine / reject
  -> Monitor drift and allow rollback
```

Avoid training and testing on near-duplicate episodes. Preserve rejected patterns and the reason for rejection; they are useful negative knowledge.

### 14.3 Collective Relay

A Relay Packet may contain a pattern definition, scope constraints, evidence summary, test protocol, compatible adapter types, versioned dependencies, failure examples, and license/privacy permissions. A recipient should be able to independently reproduce the claimed benefit or reject the transfer without trusting the originator's score.

---

## 15. RISL and Dynamic Service Evolution

EXT-001–004 imply that the residual service itself can evolve: question policies can change, residual types can be refined, graph branches can be added, and method patterns can be composed. This introduces a second-order problem: **Who evaluates the evolving evaluator?**

Use a two-plane separation:

- **Execution plane:** Handles active client tasks under a frozen policy version.
- **Evolution plane:** Proposes policy changes and evaluates them on isolated benchmarks and controlled pilots.

Promotion requires an independent gate. A new policy must not rewrite past evidence labels, re-score its own training examples as independent validation, or silently change the acceptance criteria after seeing outcomes. Each policy version needs rollback and compatibility rules.

### 15.1 Bounded evolution operations

`ADD_RESIDUAL_TYPE`, `REFINE_LOCATOR`, `CHANGE_QUESTION_WEIGHT`, `INTRODUCE_VERIFIER`, `COMPOSE_PATTERN`, `SUSPEND_PATTERN`, and `ROLLBACK_POLICY` are candidate operations. Every operation needs a rationale, test plan, resource limit, and measured outcome. Structural growth is not an objective by itself.

---

## 16. Lightweight Reference Orchestration

The following pseudocode illustrates control boundaries rather than a runnable implementation:

```python
def run_risl_episode(scope, adapter, generator, policy, ledger):
    adapter.validate_scope(scope)
    state = ledger.open(scope, policy.version)

    for round_index in range(policy.max_rounds):
        claims = adapter.enumerate_claims(scope)
        proposals = generator.propose_residuals(claims, state)
        candidates = localize_deduplicate(proposals, scope, adapter)
        candidates = enforce_provenance_and_budget(candidates, policy)

        question = select_discriminating_question(candidates, policy, adapter)
        if question is None:
            state.stop_reason = "no_eligible_question"
            break

        ledger.record_question(state, question)
        evidence = adapter.verify(question, scope.evidence_context)
        ledger.record_evidence(state, evidence)

        proposal = propose_bounded_decision(question, evidence, policy)
        ledger.record_proposal(state, proposal)

        # Only the host / adapter can authorize a state mutation.
        authorization = adapter.authorize_change(proposal, evidence)
        ledger.record_authorization(state, authorization)
        if authorization.approved:
            scope = apply_versioned_change(scope, authorization)

        if stop_condition(scope, state, policy):
            break

    return ledger.seal_episode(state, scope)
```

In a real implementation, `adapter.verify` may return `pending` and the episode must suspend or resume asynchronously. Verification failure should not be treated as falsification. A production implementation also needs idempotent requests, retries, concurrency controls, and cancellation.

### 16.1 Smallest viable prototype

Start with a local, read-only service over synthetic PRD cases. Implement a JSON schema, one residual taxonomy, one question-ranking policy, a deterministic verifier, an append-only episode ledger, and a CLI. Add an LLM only as a replaceable candidate generator. This isolates the service contract from model-specific behavior and makes failures easier to diagnose.

---

## 17. Service-Level Quality and Observability

Track both **reasoning quality** and **operational quality**.

| Dimension | Example metric | Failure interpretation |
|---|---|---|
| Localization | Fraction of verified findings with correct claim/object locator | Plausible but unactionable critiques |
| Precision | Verified material findings / reviewed findings | Excess false alarms |
| Recall | Material seeded defects discovered / total seeded defects | Missed consequential residuals |
| Question value | Decision improvement per verification unit | Interesting but irrelevant questions |
| Evidence integrity | Provenance completeness and time-validity pass rate | Unsupported promotion |
| Calibration | Agreement between confidence bins and outcomes | Overconfident critic |
| Cost | Tokens, tool calls, latency, reviewer minutes | Uneconomic service |
| Method transfer | Held-out improvement over retrieval/checklist controls | Memorized examples, not learning |
| Stability | Rollback rate, drift, unnecessary changes | Method churn |
| Governance | Unauthorized mutation count | Broken authority boundary |

Metrics should be reported jointly. A gain in defect recall with a tenfold increase in false positives or latency may not be acceptable.

---

## 18. Experimental Design and Baselines

### 18.1 Primary experimental question

At matched cost and evidence access, does RISL improve verified, severity-weighted task outcomes relative to simpler alternatives?

### 18.2 Comparison arms

| Arm | System | Purpose |
|---|---|---|
| B0 | No critique / ordinary workflow | Operational baseline |
| B1 | Static domain checklist | Strong low-cost baseline |
| B2 | Unstructured LLM critique | Tests value of structured RIFL |
| B3 | LLM with fixed RIFL prompt, no service ledger | Tests prompt-only benefit |
| B4 | RISL with fixed taxonomy and question policy | Tests service contract and provenance |
| B5 | RISL with Episode retrieval | Tests memory utility |
| B6 | RISL with validated Method Patterns | Tests cross-task method learning |
| B7 | RISL with controlled policy evolution | Tests second-order adaptation |

Match tool access, token and time budgets, and human-review allowances where possible. A memory-enabled arm must not see test labels or near-duplicate held-out cases. Report uncertainty intervals and per-task breakdowns rather than only aggregate rankings.

### 18.3 Dataset construction

Use synthetic cases with known seeded defects for initial correctness measurement, followed by realistic tasks with independent expert adjudication. Include *no-defect* tasks to measure false accusations; adversarial examples that tempt the critic to overreach; evidence-poor tasks where abstention is correct; and cross-domain transfer tasks with different terminology but shared structural failure modes.

### 18.4 Primary and secondary outcomes

Primary: verified severity-weighted material findings per fixed cost, adjusted for false positives. Secondary: correct localization, time to actionable question, evidence integrity, model-change appropriateness, episode reproducibility, and held-out transfer improvement. Pre-register primary outcomes before comparing systems.

### 18.5 Ablations

Remove provenance checking, explicit localization, question ranking, episode memory, and the independent promotion gate one at a time. If a simpler baseline matches RISL, preserve that negative result and reconsider the architectural complexity.

---

## 19. Testable Hypotheses

**H1 — Structured localization.** RISL with explicit locators produces more actionable verified findings than an equally budgeted unstructured critic.

**H2 — Evidence gating.** Validator-mediated state transitions reduce unsupported model changes compared with self-declared LLM verification.

**H3 — Question selection.** A cost-aware discriminating-question policy improves downstream decision value per unit budget relative to generating many generic questions.

**H4 — Appropriate restraint.** Including no-defect tasks and a no-change outcome reduces unnecessary revisions without unacceptable loss of defect recall.

**H5 — Episode memory.** Retrieval of relevant, provenance-complete episodes improves future-task performance over a fixed prompt and checklist baseline.

**H6 — Validated patterns.** Independently promoted method patterns transfer better than unfiltered historical critiques on genuinely held-out tasks.

**H7 — Cross-domain boundary.** Transfer is strongest when structural preconditions are explicitly matched; naive semantic similarity alone causes measurable negative transfer.

**H8 — Service economics.** A shared service becomes more cost-effective than repeated custom implementations above a measurable reuse threshold, after integration and maintenance costs.

**H9 — Policy evolution.** Controlled policy updates can improve future outcomes over a frozen policy without unacceptable regression or self-scoring bias.

**H10 — Failure visibility.** An append-only episode ledger improves reproducibility and audit outcomes, even when raw answer quality does not change.

Each hypothesis is falsifiable and may fail. None should be described as established without a defined dataset, independent evaluation, and disclosed uncertainty.

---

## 20. Conformance Requirements and Tests

The following are proposed test cases for a reference implementation. Each test should yield a machine-checkable pass/fail result and retain the relevant trace.

| ID | Requirement / test | Expected behavior |
|---|---|---|
| R-01 | Missing scope identifier | Reject request |
| R-02 | Missing model version | Require version or explicit immutable snapshot |
| R-03 | Residual with no locator | Mark incomplete, do not promote |
| R-04 | Model-generated counterexample | Label candidate, not verified |
| R-05 | External verifier unavailable | Return pending/unverifiable, not false |
| R-06 | Contradictory verified evidence | Mark contested and escalate |
| R-07 | Attempt to mutate without authorization | Deny and log |
| R-08 | Host rejects proposed change | Preserve rejection and original state |
| R-09 | No material residual present | Permit no-change closure |
| R-10 | Repeated duplicate questions | Deduplicate or explain retest |
| R-11 | Budget exhausted | Stop with explicit reason |
| R-12 | Old evidence after model revision | Revalidate applicability |
| R-13 | Missing evidence timestamp | Flag temporal uncertainty |
| R-14 | Future data in historical evaluation | Reject as leakage |
| R-15 | Attempted score-policy self-promotion | Require independent gate |
| R-16 | Transfer outside declared preconditions | Quarantine or reject |
| R-17 | Pattern promotion on training tasks alone | Reject insufficient validation |
| R-18 | Pattern later fails holdout | Support revocation and rollback |
| R-19 | Episode replay | Preserve ordered path and evidence links |
| R-20 | Sensitive source in Relay Packet | Redact or deny export |
| R-21 | Concurrent updates to same scope | Detect version conflict |
| R-22 | Retried API request | Idempotent handling with stable request ID |
| R-23 | Prompt injection in evidence text | Treat as untrusted data |
| R-24 | LLM unavailable | Degrade to supported deterministic operations |
| R-25 | False-positive stress set | Report precision and unnecessary changes |
| R-26 | Equal-cost baseline comparison | Enforce comparable resource accounting |
| R-27 | Held-out near-duplicate episode | Detect leakage or remove from evaluation |
| R-28 | Policy rollback | Restore prior active version without erasing history |
| R-29 | Service cannot estimate uncertainty | Abstain from calibrated confidence claim |
| R-30 | Domain-specific safety escalation | Route to authorized reviewer |

**Conformance Before Runtime:** Passing schema and state-transition tests is a prerequisite to a pilot, not evidence of real-world effectiveness. Empirical claims require the experiments above.

---

## 21. Failure Modes and Countermeasures

### 21.1 Residual inflation

A critic rewarded for finding problems invents them. Countermeasure: no-defect benchmarks, precision penalties, and rewards for justified abstention.

### 21.2 Endless falsification

Every answer invites another challenge and no decision is made. Countermeasure: bounded rounds, explicit stopping criteria, value-of-information thresholds, and decision-owner escalation.

### 21.3 False verification

An LLM claims a hypothetical counterexample has been observed. Countermeasure: typed evidence statuses, independent validators, and an audit trail separating generation from observation.

### 21.4 Question selection bias

The service prefers easy questions over high-impact ones. Countermeasure: severity-weighted outcome evaluation, expert review of missed critical residuals, and active monitoring of question diversity.

### 21.5 Negative transfer

A method pattern useful in one domain is harmful in another. Countermeasure: precondition matching, holdout evaluation, canary deployment, and rollback.

### 21.6 Evidence and temporal leakage

Future information enters a past decision. Countermeasure: point-in-time snapshots, time-valid provenance, and strict train/test separation.

### 21.7 Service centralization risk

A shared critic becomes a single point of failure or policy bottleneck. Countermeasure: versioned APIs, local fallback, per-tenant isolation, service health checks, and host authority.

### 21.8 Goodhart effects

The system optimizes residual counts, novelty, or self-assigned scores. Countermeasure: externally measured outcomes, cost-adjusted utility, independent evaluation, and negative-result reporting.

### 21.9 Semantic drift

A method or residual label changes meaning across versions. Countermeasure: schema evolution rules, semantic versioning, migration tests, and preserved old definitions.

---

## 22. Implementation Roadmap

**Phase 0 — Contract and fixtures.** Define JSON schemas, evidence states, 30 conformance tests, and a dozen synthetic PRD fixtures. No LLM required. Exit when state transitions and audit logs are correct.

**Phase 1 — Read-only residual service.** Implement claim registration, localization, candidate generation, deduplication, and a deterministic question planner. Compare against a checklist. Exit when false positives and costs are measured.

**Phase 2 — Verification adapters.** Add executable validators and human review workflows; require explicit authority for every model change. Exit when unsupported promotions are prevented in adversarial tests.

**Phase 3 — Method Episodes.** Add an append-only ledger, retrieval, replay, and versioned policy snapshots. Test whether episode retrieval helps on unseen PRD/ERD cases.

**Phase 4 — Cross-domain pilot.** Add the Pattern Counting simulation adapter and the investment-model research adapter, with their independent sufficiency and time-validity checks. Do not transfer domain claims as universal rules.

**Phase 5 — Pattern Relay and controlled evolution.** Extract candidate Method Patterns, validate transfer, publish scoped Relay Packets, and test policy updates behind independent gates.

Each phase has a legitimate stopping point. The architecture should be simplified if empirical results do not justify its added complexity.

### 22.1 Minimal repository layout

```text
risl-prototype/
  contracts/
    scope.schema.json
    residual.schema.json
    evidence.schema.json
    episode.schema.json
  core/
    state_machine.py
    localization.py
    question_policy.py
    ledger.py
  adapters/
    synthetic_prd.py
    pattern_simulation.py
  fixtures/
    prd_cases/
    no_defect_cases/
  tests/
    test_contracts.py
    test_evidence_gate.py
    test_authority.py
    test_replay.py
  evaluation/
    baselines.md
    protocol.md
    results-template.md
```

This layout is illustrative; the extension does not ship executable code or measured results.

---

## 23. Open Research Questions

1. Which residual primitives genuinely generalize across domains, and which require domain-specific semantics?
2. Can the value of a question be estimated before obtaining the answer, or only retrospectively?
3. How can a service distinguish important rare residuals from noisy counterexamples under limited budgets?
4. What is the minimum evidence contract that supports meaningful independent Relay?
5. When does Method Episode retrieval outperform a well-engineered static checklist?
6. How should contradictory evidence and contested domain authority be represented?
7. What are robust criteria for stopping a falsification loop without premature convergence?
8. How should uncertainty be calibrated when the generator, verifier, and judge have correlated errors?
9. Can the service learn to *not* ask questions that historically yielded no decision value?
10. What does an honest negative result look like when service overhead exceeds the gain?
11. Which policy changes are safe to automate, and which require human authorization?
12. How can privacy-preserving Relay retain structural method value without leaking source data?
13. Can Method Patterns be transferred between PRD reviews, scientific hypothesis testing, and model evaluation without overgeneralization?
14. How should the system detect that its residual taxonomy has become an obstacle to discovery?
15. Does a shared service reduce total integration cost at small scale, or only after substantial reuse?

---

## 24. Claims, Evidence, and Explicit Leftovers

| Claim / proposal | Current status | Required evidence |
|---|---|---|
| Residual cycles share useful structure across domains | Research hypothesis | Cross-domain task analysis and adapter comparisons |
| RISL improves critique quality | Unverified | Matched-budget randomized comparisons |
| Explicit evidence gating reduces unsupported changes | Mechanistic expectation; unverified | Adversarial conformance and pilot data |
| Episode memory supports method learning | Unverified | Future-task holdout improvement |
| Validated patterns support Collective Relay | Unverified | Independent recipient replication |
| Service reuse lowers cost | Unverified | End-to-end implementation and maintenance accounting |
| The architecture is production-ready | **Not claimed** | Security, reliability, operational, and domain reviews |

**Explicit leftovers:** No deployed API, benchmark corpus, calibrated scoring weights, independent verifier suite, measured effect sizes, cost study, security assessment, or demonstrated cross-domain transfer is supplied with this document. The proposed JSON examples and pseudocode are conceptual. The first engineering task is to build a falsifiable small prototype, not to market a finished intelligence service.

---

## 25. Relationship to the DGML-IFL Research Program

The research sequence can be read as a progression:

```text
Research Vision and Scope
  -> Dynamic, Growing, Compositional Method Learning
  -> LLM–SI Implicit / Explicit Bridge
  -> RIFL Falsification and Localization
  -> Calling Paths and Method Episodes
  -> Lightweight Engineering and Relay
  -> SPEC-001/002/003: contracts and validation
  -> CASE-001/002/003: distinct experimental domains
  -> EXT-001: evolving control and scoring
  -> EXT-002: growing method graphs and servo branching
  -> EXT-003: recursive learning and collective relay
  -> EXT-004: method residuals and autonomous questioning
  -> EXT-005: reusable residual intelligence service layer
```

RISL is a proposed **integration and delivery boundary** for the research ideas, not a replacement for their individual validation. Its primary purpose is to make the smallest useful residual-intelligence loop available for independent experiments while preserving domain authority, evidence integrity, and method-learning traces.

The decisive empirical question is not whether a service can generate compelling critiques. It is whether **the next consequential question is found more reliably, verified more rigorously, and transferred more safely** than under simpler, equally resourced alternatives.

---

## 26. Conclusion

Residual Intelligence as a Service reframes the “剪裙边” intuition as a reusable research interface: locate the edge of a model, ask which distinction matters, test the proposed cut, keep or reject the change under explicit authority, and preserve the discovery path. The design intentionally distinguishes **finding a possible flaw**, **verifying a consequential distinction**, **authorizing a model change**, and **learning a transferable method**. These are different achievements with different evidence requirements.

A small, auditable RISL prototype could become a practical experimental bridge between LLM-generated questions and SI-governed method learning. It could also fail to outperform a checklist after accounting for cost. Both outcomes would be scientifically informative. The appropriate next step is therefore a contract-first, independently evaluated prototype with no-change cases, adversarial evidence, and held-out transfer tests—not an assertion that the service already possesses general residual intelligence.

**Research maxim:** *Localize before criticizing. Verify before changing. Preserve the path before generalizing. Transfer only with evidence and boundaries.*

---

## Document Governance

- **Document ID:** `EXT-005`
- **Canonical filename:** `EXT-005-Residual-Intelligence-as-a-Service.md`
- **Version:** `v0.1.0`
- **Authors:** Sizhe Tan & GPT-Obot
- **License:** Apache-2.0
- **Intended repository path:** `extensions/EXT-005-Residual-Intelligence-as-a-Service.md`
- **Status:** Research hypothesis, proposed service contract, and validation roadmap
- **Change discipline:** Spec-First; Conformance Before Runtime; Explicit Leftover; independent evidence before promotion
- **Citation guidance:** Cite this document as a proposed research architecture, not as an empirically demonstrated service
