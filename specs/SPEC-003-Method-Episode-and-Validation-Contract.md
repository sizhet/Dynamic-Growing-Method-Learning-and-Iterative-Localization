# SPEC-003 — Method Episode and Validation Contract

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (proposed research specification; not empirically validated)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `specs/SPEC-003-Method-Episode-and-Validation-Contract.md`  
**Dependencies:** `SPEC-001-Minimal-Method-Learning-Kernel.md`; `SPEC-002-RIFL-Loop-and-Question-Protocol.md`  
**Research context:** `DGML-IFL-001`–`006`, especially `DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md`

---

## Abstract

This specification defines a minimal, auditable **Method Episode** and **Validation Contract** for DGML-IFL. Its purpose is to turn bounded problem-solving interactions—including Residual-Driven Iterative Falsification and Localization (RIFL)—into reproducible records that may support *candidate* method-pattern extraction, independent validation, and controlled relay. It separates four often conflated objects: the **Method Graph** (available methods and permissible relations), **Calling Path** (actual ordered decisions and actions), **Method Episode** (a path plus state, evidence, outcomes, provenance, and boundaries), and **Method Pattern** (a conditional reusable policy inferred from episodes).

The contract prevents a successful-looking narrative from being mistaken for evidence of learning. Persisting an episode is **memory construction**; proposing a reusable pattern is **candidate method learning**; only independent prospective or held-out improvements support a claim of **demonstrated method learning**. The implementation is deliberately lightweight: append-only JSONL records, optional SQLite indices, deterministic validation checks, and explicit human authorization where needed. The specification is a research proposal, not a claim that such a system already works.

**Normative vocabulary:** **MUST**, **MUST NOT**, **SHOULD**, and **MAY** designate requirements for a *conforming experimental implementation*, not external standards compliance. Examples are synthetic and illustrative.

---

![Fig-004: RIFL Localization Loop](../figures/Fig-004-RIFL-Localization-Loop.png)

*Bounded RIFL loop: residual detection, localization, consequential question, evidence, falsification, decision, and episode recording.*

---

![Fig-005: Method Graph and Calling Path](../figures/Fig-005-Method-Graph-and-Calling-Path.png)

*Distinction between a growing method graph, a traversed Calling Path, a recorded Method Episode, and a candidate reusable Method Pattern.*

---

## 1. Purpose, Scope, and Non-Goals

### 1.1 Purpose

The contract MUST enable researchers to answer, with inspectable records:

1. What problem and scope was active at each decision?
2. Which method or question was selected, from which candidates, and why?
3. What was actually executed or observed, rather than merely suggested?
4. Which evidence changed a hypothesis, localization, or method choice?
5. Which alternatives failed, were deferred, or were rolled back?
6. What outcomes were verified, by whom, against what baseline?
7. Which candidate method patterns are reusable, under what boundaries?
8. Did later tasks improve *because of* memory or method adaptation, rather than additional context, compute, or leakage?

### 1.2 In scope for v0.1.0

- Bounded human–LLM RIFL meeting episodes and controlled computational experiments.
- Versioned schemas for episodes, event logs, evidence references, candidate patterns, and validation reports.
- Replay of recorded state transitions and provenance checks.
- Explicit uncertainty, unresolved residuals, failure branches, rollback, and stop reasons.
- Pattern promotion gates and minimal cross-task evaluation.
- Exportable relay bundles with applicability and evidence boundaries.

### 1.3 Explicit non-goals

This specification does **not** require or establish: model-weight updates; extraction of hidden LLM reasoning; unconstrained self-modifying code; universal causal discovery; automatic acceptance of LLM critiques as evidence; a distributed event store; fully autonomous high-stakes decisions; or proof that one successful episode implies transferable learning.

## 2. Conceptual Model and Object Boundaries

| Object | Meaning | Mutable? | Evidence of learning? |
|---|---|---|---|
| `MethodGraph` | Methods, interfaces, allowed compositions, constraints | Versioned | No |
| `CallingPath` | Actual sequence of chosen questions, method calls, tests, and transitions | Append-only trace | No |
| `MethodEpisode` | Calling Path plus task state, evidence, results, and provenance | Finalized as immutable revision | No, by itself |
| `MethodPattern` | Candidate conditional policy extracted from one or more episodes | Versioned proposal | Not until independently tested |
| `ValidationReport` | Independent evidence of correctness, transfer, cost, and failures | Immutable after signing/finalization | Supports bounded claims |
| `RelayBundle` | Exportable, versioned subset with boundaries and validation status | Immutable release artifact | Does not itself prove learning |

**Invariant I-01:** A `MethodGraph` is a capability space; a `CallingPath` is an observed trajectory through that space. A path MUST NOT be reconstructed from a final answer alone and labeled as observed execution.

**Invariant I-02:** The system MUST distinguish `observed`, `tool_verified`, `human_attested`, `model_inferred`, and `hypothetical` assertions.

**Invariant I-03:** Rejected paths and inconclusive tests MUST remain accessible, subject to privacy and retention policy.

**Invariant I-04:** Any promoted pattern MUST retain links to the episodes, tests, and validity boundaries that justified promotion.

## 3. Minimal Identity, Versioning, and Time Contract

Every persistent object MUST contain:

- `schema_name` and `schema_version` (for example, `MethodEpisode/v1`).
- A stable unique `id` within the research corpus.
- `created_at` as an ISO 8601 timestamp with explicit UTC offset or `Z`.
- `producer` (human, model, tool, or service identifier, with model/tool version when known).
- `project_id`, `run_id`, and a declared `privacy_class`.
- A content hash or equivalent integrity mechanism for finalized artifacts.

Event sequence numbers MUST be monotonic within a run. Wall-clock order MUST NOT be used as the sole causal ordering mechanism; asynchronous events MAY have different timestamps. An event MUST reference its `parent_event_ids` or `previous_event_id` as appropriate. `revision_of` MUST be used for corrections; finalized records MUST NOT be silently overwritten.

For replay, record model version, prompt/template revision, method-library revision, tool configuration, random seed when applicable, and a **replay limitation** when exact nondeterministic reproduction is not possible. Recording an output does not establish that a stochastic LLM can regenerate it exactly.

## 4. Canonical `MethodEpisode/v1` Contract

The canonical episode is a container with typed references, not a requirement to duplicate all payloads inline.

| Field | Type | Required | Semantics |
|---|---|---|---|
| `episode_id` | string | Yes | Stable identifier |
| `schema_name`, `schema_version` | string | Yes | Contract identity |
| `project_id`, `run_id` | string | Yes | Experiment linkage |
| `scope_ref` | string | Yes | Frozen initial scope and approved amendments |
| `initial_state_ref`, `final_state_ref` | string | Yes | Problem/decision states |
| `method_graph_version` | string | Yes | Available method structure |
| `event_log_ref` | string | Yes | Ordered event stream |
| `calling_path_event_ids` | string[] | Yes | Executed/observed path, may be empty only for aborted runs |
| `evidence_ids` | string[] | Yes | Evidence records, including contradictory evidence |
| `residual_ids` | string[] | Yes | Resolved and unresolved residuals |
| `outcome` | object | Yes | Task result and measurement status |
| `stop_reason` | enum | Yes | Why the episode ended |
| `provenance` | object | Yes | Participants, model/tool versions, source restrictions |
| `budget` | object | Yes | Allocated and consumed resources |
| `validation_status` | enum | Yes | `unvalidated`, `partially_validated`, `validated`, `invalidated` |
| `leftovers` | array | Yes | Open questions, uncertainty, failed tests, follow-ups |
| `privacy_class` | enum | Yes | `public`, `internal`, `restricted` |
| `created_at`, `finalized_at` | timestamp | Yes | Lifecycle timestamps |

An `outcome` MUST distinguish `problem_result` (quality of task solution) from `method_result` (evidence about method-selection or adaptation quality). `validation_status=validated` MUST name the specific claim validated; it MUST NOT imply that every hypothesis, decision, or method pattern in the episode is validated.

### 4.1 Stop reasons

Permitted initial values: `goal_met`, `budget_exhausted`, `evidence_unavailable`, `human_stop`, `safety_stop`, `stalled`, `scope_change`, `failed`, `other`. `other` requires an explanation. An episode ending on `goal_met` MUST still retain open residuals and decision limitations.

### 4.2 Minimal JSON example

```json
{
  "schema_name": "MethodEpisode",
  "schema_version": "v1",
  "episode_id": "ep-erd-001",
  "project_id": "dgml-ifl-case-001",
  "run_id": "run-001",
  "scope_ref": "scope-erd-v1",
  "initial_state_ref": "state-000",
  "final_state_ref": "state-002",
  "method_graph_version": "methods-v0.1",
  "event_log_ref": "events/run-001.jsonl",
  "calling_path_event_ids": ["evt-001", "evt-002", "evt-003", "evt-004"],
  "evidence_ids": ["ev-001"],
  "residual_ids": ["res-001"],
  "outcome": {
    "problem_result": "Order-payment cardinality revised to allow multiple attempts",
    "method_result": "One critical question triggered a reviewable design change",
    "measurement_status": "illustrative_not_evaluated"
  },
  "stop_reason": "human_stop",
  "provenance": {
    "producer": "human-llm-team",
    "model_version": "example-unspecified",
    "tool_versions": [],
    "data_cutoff_policy": "not_applicable"
  },
  "budget": {"max_questions": 5, "questions_used": 1},
  "validation_status": "unvalidated",
  "leftovers": ["Refund and settlement cardinality remain open"],
  "privacy_class": "internal",
  "created_at": "2026-11-19T12:00:00Z",
  "finalized_at": "2026-11-19T12:10:00Z"
}
```

The timestamps, episode, and outcome above are fictional examples; no experimental finding is asserted.

## 5. Event Log and Calling Path Contract

### 5.1 `MethodEvent/v1`

Each event MUST include `event_id`, `run_id`, `sequence_no`, `event_type`, `actor`, `timestamp`, `input_refs`, `output_refs`, `state_before_ref`, `state_after_ref`, `evidence_refs`, `decision_basis`, `execution_status`, and `parent_event_ids`. `decision_basis` MAY cite a compact rationale; it MUST NOT purport to reveal hidden LLM chain-of-thought.

Recommended event types:

- `SCOPE_SET`, `SCOPE_AMENDED`, `RESIDUAL_IDENTIFIED`;
- `HYPOTHESIS_PROPOSED`, `QUESTION_CANDIDATES_GENERATED`, `QUESTION_SELECTED`;
- `METHOD_SELECTED`, `METHOD_EXECUTED`, `TOOL_CALLED`, `OBSERVATION_RECORDED`;
- `EVIDENCE_PROPOSED`, `EVIDENCE_CHECKED`, `HYPOTHESIS_UPDATED`;
- `LOCALIZATION_UPDATED`, `BRANCH_OPENED`, `BRANCH_CLOSED`;
- `ROLLBACK_REQUESTED`, `ROLLBACK_APPLIED`, `STOP_DECIDED`;
- `PATTERN_CANDIDATE_EXTRACTED`, `VALIDATION_RUN_LINKED`.

An event MAY be `proposed`, `executed`, `failed`, `cancelled`, or `not_applicable`; the status MUST NOT be inferred from natural-language wording alone.

### 5.2 Calling Path semantics

A Calling Path is the ordered, causally linked subset of **actual** actions and state transitions. Candidate branches not executed MUST be stored as candidate decisions, not as executed path steps. A branching path MAY be represented as a directed acyclic event graph, with each branch carrying a unique `branch_id` and a declared merge/termination outcome. Cycles in the conceptual method graph are permitted; replay of a finite episode MUST terminate and use bounded event identifiers.

### 5.3 State transition integrity

For each committed state change, `state_before_ref` MUST resolve to the latest committed state in its branch, and `state_after_ref` MUST resolve to a new immutable state revision. If an event fails or is rejected, the log MUST retain the attempted action but MUST NOT falsely record its effects as committed.

## 6. Evidence and Falsification Provenance

`EvidenceRecord/v1` from SPEC-001 and SPEC-002 remains the authoritative evidence contract. SPEC-003 adds episode-level provenance and linkage requirements.

Each evidence link MUST identify:

- The precise claim or hypothesis affected.
- Source type (`tool_measurement`, `dataset`, `document`, `human_attestation`, `logical_proof`, `model_generated_candidate`, or `other`).
- Acquisition time and, for historical prediction, the **information availability time**.
- Verification method and verifier independence.
- Applicability context, uncertainty, and known limitations.
- Whether evidence is `proposed`, `checked`, `rejected`, `disputed`, or `superseded`.

**Evidence rule E-01:** A model-generated objection MUST NOT be promoted to a verified counterexample without an appropriate independent check.

**Evidence rule E-02:** A verified counterexample to a universal claim invalidates that claim **under its declared assumptions**; it does not establish a replacement theory.

**Evidence rule E-03:** Statistical or noisy claims MUST use calibrated uncertainty or declared confidence/evidence thresholds rather than universal binary falsification.

**Evidence rule E-04:** Contradictory evidence MUST be retained, with resolution or explicit unresolved status; do not discard it to make the path appear coherent.

**Evidence rule E-05:** For financial backtests, the system MUST enforce point-in-time data availability and record transaction-cost assumptions, selection procedures, and temporal evaluation boundaries.

## 7. Residual, Branch, Rollback, and Negative-Result Preservation

A residual is not simply an error message. It MAY represent unresolved uncertainty, a missing constraint, an unexplained observation, a failed prediction, an untested assumption, or a mismatch between expected and observed behavior. Every residual MUST have an identifier, originating event, priority basis, status, and closure evidence or explicit leftover.

Branching MUST preserve the reason for opening a branch, the hypotheses it explores, and the criteria for rejoining or closing it. A rejected branch MUST NOT disappear from the learning corpus solely because it failed. A rollback MUST create a new state revision that references the restored state; it MUST NOT erase the historical events leading to the rollback.

Negative episodes MAY become reusable **avoidance patterns**, but only after testing whether the failure mode generalizes. A single failed path does not justify a universal prohibition.

## 8. Candidate `MethodPattern/v1` Contract

A Method Pattern is a *conditional policy proposal*, not a memorized answer or a transcript summary. It MUST include:

| Field | Meaning |
|---|---|
| `pattern_id`, `version`, `status` | Identity and lifecycle |
| `source_episode_ids` | Evidence-bearing provenance |
| `context_predicate` | When the pattern is applicable |
| `trigger_residual` | What problem signal initiates it |
| `decision_policy` | What method/question to select, conditionally |
| `expected_evidence` | What observations would support or challenge it |
| `update_rule` | How to re-localize, branch, revise, or stop |
| `failure_conditions` | When not to apply it |
| `resource_bounds` | Expected cost, budget, and authorization |
| `validation_report_ids` | Independent tests and outcomes |
| `known_limitations` | Scope, transfer, safety, and uncertainty |

Illustrative pattern: *When an ERD assumes a one-to-one order–payment relation and the requirements mention retries, refunds, or partial settlement, ask a cardinality-discriminating question before finalizing the schema.* This is a **candidate** pattern; it is not established as superior until compared on independently assessed ERD tasks.

### 8.1 Pattern lifecycle

`draft → candidate → tested → validated_for_scope → relayed`.

Alternative transitions: `candidate/tested → rejected`, `validated_for_scope → deprecated`, and `validated_for_scope → revalidation_required` after context drift. Promotion MUST be based on a declared test and reviewer or automated gate; model self-approval alone is insufficient for consequential promotion. `validated_for_scope` is deliberately narrower than “universally valid.”

### 8.2 Avoiding pattern proliferation

Before creating a new pattern, compare against existing patterns for duplicate applicability, conflicting actions, and semantic overlap. Merge or compress only with preserved provenance and a recorded equivalence rationale. Pruning from the active library MUST NOT silently delete source episodes.

## 9. Validation Contract: Four Distinct Claims

Validation MUST separate four questions:

**V1 — Record integrity:** Are the episode, event ordering, references, and evidence provenance internally consistent?

**V2 — Task correctness:** Did the episode produce a correct or useful result under independent task criteria?

**V3 — Pattern validity:** Does a candidate policy improve decisions in its declared applicability domain?

**V4 — Demonstrated method learning:** Does access to accumulated episode/pattern memory improve **future independent tasks** beyond appropriate controls?

Passing V1 does not imply V2; passing V2 does not imply V3; passing V3 on the same tasks used to extract the pattern does not imply V4.

### 9.1 `ValidationReport/v1` required fields

`report_id`, `claim_id`, `target_ids`, `validation_level` (V1–V4), `protocol_version`, `evaluation_dataset_id`, `dataset_partition`, `time_window`, `baseline_ids`, `metrics`, `sample_size`, `resource_budget`, `blinding_policy`, `leakage_checks`, `results`, `uncertainty`, `failure_cases`, `reviewer`, `reproduction_artifacts`, `status`, `created_at`.

Permitted report statuses: `planned`, `executed_inconclusive`, `supports_bounded_claim`, `does_not_support_claim`, `invalid_due_to_protocol`, `needs_replication`.

A report MUST state the exact supported claim and the evidence limitations. `supports_bounded_claim` MUST NOT be rephrased as proof of universal superiority.

## 10. Experimental Design and Baselines

### 10.1 Recommended comparison arms

- **A — One-shot LLM:** fixed task prompt, no iterative RIFL or external method memory.
- **B — Iterative LLM:** multiple questions/revisions, no persistent method memory.
- **C — Structured RIFL:** bounded evidence-governed question and localization protocol, no cross-task memory.
- **D — RIFL + Episode Retrieval:** same controller with prior episodes available.
- **E — RIFL + Validated Method Patterns:** retrieval plus conditional pattern selection and governed adaptation.
- **F — Fixed workflow baseline:** predetermined expert-designed sequence, with comparable tools and budget.

The design SHOULD compare C versus B for protocol benefit, D versus C for episode-memory benefit, and E versus D for candidate method-pattern benefit. A versus B measures iteration effects. F tests whether adaptation improves on a fixed process. When possible, use paired tasks, identical data availability, matched token/tool/time budgets, and predeclared statistical analyses.

### 10.2 Leakage controls

Task partitions MUST be established before pattern extraction. Evaluation tasks MUST NOT be used to choose prompts, thresholds, or patterns, directly or through summary leakage. For sequential data, use temporal splits and point-in-time features. Cross-task transfer SHOULD include distinct problem families, not merely paraphrases of training examples. If LLM pretraining contamination cannot be excluded, the report MUST acknowledge that limitation.

### 10.3 Outcome metrics

Recommended metrics include: independently judged task quality; rate of consequential residual discovery; verified counterexample precision; localization progress per question; unnecessary question rate; number of human interventions; time, token, and tool cost; method selection regret against a known oracle where available; pattern transfer success; rollback/recovery correctness; and calibration of uncertainty.

Do not optimize solely for the number of objections, questions, branches, or stored episodes. A smaller, better-calibrated memory may outperform a larger one.

### 10.4 Confidence and uncertainty

Reports SHOULD include uncertainty intervals or appropriate statistical uncertainty, sample sizes, effect sizes, and sensitivity analyses. Repeated model sampling MUST NOT be treated as independent task replication without qualification. Predefine stopping rules; if exploratory analyses change the plan, label them exploratory.

## 11. Three-Case Validation Ladder

### 11.1 CASE-001 — Scoped PRD/ERD engineering meetings

**Task:** Identify decision-critical omissions and contradictions in bounded requirements or schema designs.  
**Ground truth:** Expert-authored hidden requirements, adjudicated defect lists, and traceable design decisions.  
**Primary measures:** Verified high-impact issues found per unit cost, false-positive burden, decision time, and correctness of final artifacts.  
**Transfer:** Hold out new domains and schema patterns.  
**Failure to watch:** An LLM invents requirements and the meeting adopts them as facts.

### 11.2 CASE-002 — Card Counting to Patterns Counting method discovery

**Task:** Generate and test richer candidate representations from limitations of simpler counting approaches.  
**Ground truth:** Simulated card processes with declared rules, information constraints, and reproducible outcomes.  
**Primary measures:** Whether candidate methods add predictive or decision value after complexity, sample size, and cost controls.  
**Transfer:** New game parameters and unseen simulation seeds.  
**Failure to watch:** A plausible explanation of patterns is mistaken for a validated improvement.

### 11.3 CASE-003 — Investment-model iterative falsification

**Task:** Test whether evidence-guided local model revisions improve point-in-time predictive or risk-adjusted performance.  
**Ground truth:** Predeclared historical evaluation with strict temporal splits, or a controlled synthetic market with known generating rules.  
**Primary measures:** Out-of-sample prediction, risk-adjusted outcomes, turnover, costs, calibration, and stability across regimes.  
**Transfer:** New periods, instruments, and regimes, with leakage audits.  
**Failure to watch:** Repeated hypothesis selection overfits historical returns; apparently high-confidence LLM financial explanations provide no tradable edge.

These cases form an **evaluation ladder**, not a claim that success in one case transfers to another.

## 12. Reference Validation Workflow

```python
# Illustrative pseudocode; not a complete implementation.
def finalize_episode(episode, events, evidence, scope, policy):
    assert validate_schema(episode, events, evidence)
    assert monotonic_sequence(events)
    assert resolvable_references(episode, events, evidence)
    assert authorized_scope_changes(events, scope)
    assert no_unverified_evidence_promoted(events, evidence)
    assert branch_and_rollback_integrity(events)
    assert budget_and_stop_recorded(episode)
    episode.validation_status = "unvalidated"
    return immutable_finalize(episode)


def propose_pattern(source_episodes, policy):
    assert all(e.is_finalized for e in source_episodes)
    pattern = extract_conditional_policy(source_episodes)
    pattern.status = "candidate"
    pattern.validation_report_ids = []
    return pattern


def evaluate_pattern(pattern, held_out_tasks, baselines, protocol):
    assert disjoint_from_extraction(held_out_tasks, pattern.source_episode_ids)
    assert protocol.is_preregistered_or_marked_exploratory
    report = run_matched_comparison(pattern, held_out_tasks, baselines, protocol)
    report = audit_leakage_and_uncertainty(report)
    if report.supports_bounded_claim and report.passes_promotion_gates:
        pattern.status = "validated_for_scope"
        pattern.validation_report_ids.append(report.report_id)
    return report
```

**Reference principle:** Episode finalization is not pattern validation. Pattern validation is not automatically a claim of ongoing autonomous learning.

## 13. Conformance Before Runtime: Required Tests

A v0.1.0 implementation MUST define executable checks for the following proposed test IDs before promoting any pattern.

| Test | Expected behavior |
|---|---|
| `EP-001` | Reject missing episode/schema/run identity |
| `EP-002` | Reject duplicate event IDs or non-monotonic sequence numbers |
| `EP-003` | Reject unresolved event/state/evidence references |
| `EP-004` | Reject committed transitions with invalid predecessor state |
| `EP-005` | Keep unexecuted candidate branches out of executed Calling Path |
| `EP-006` | Preserve rejected branches and negative results |
| `EP-007` | Preserve rollback history and create a new restored-state revision |
| `EP-008` | Reject unverified LLM-generated counterexample as verified evidence |
| `EP-009` | Retain contradictory evidence or explicit dispute record |
| `EP-010` | Require scope-change authorization and provenance |
| `EP-011` | Require stop reason, budget, and leftovers |
| `EP-012` | Separate problem outcome from method outcome |
| `EP-013` | Reject pattern without applicability and failure boundaries |
| `EP-014` | Reject pattern promotion without linked validation report |
| `EP-015` | Reject evaluation leakage from extraction tasks |
| `EP-016` | Record unequal compute/tool budgets as a comparability limitation |
| `EP-017` | Require point-in-time evidence for historical financial decisions |
| `EP-018` | Ensure private data are removed or authorized before relay export |
| `EP-019` | Detect tampering or untracked revision to finalized artifacts |
| `EP-020` | Mark replay as approximate when stochastic dependencies prevent exact replay |
| `EP-021` | Prevent unsupported claims of hidden model reasoning access |
| `EP-022` | Preserve failed validation and pattern deprecation records |
| `EP-023` | Confirm bounded loops terminate on budget/safety/stop conditions |
| `EP-024` | Ensure relay bundle includes source, license, validation, and boundaries |

Tests SHOULD use fixtures for normal, adversarial, malformed, and partially completed episodes. Passing these checks establishes **contract conformance**, not scientific validity.

## 14. Lightweight Storage and Retrieval

### 14.1 Recommended local layout

```text
playground/
  schemas/
    method-episode-v1.schema.json
    method-event-v1.schema.json
    method-pattern-v1.schema.json
    validation-report-v1.schema.json
  runs/
    run-001/
      scope.json
      states.jsonl
      events.jsonl
      evidence.jsonl
      episode.json
  patterns/
    candidates.jsonl
    validated.jsonl
  validation/
    protocols/
    reports/
  relay/
    bundles/
  index.sqlite
```

This is a proposed implementation layout; no files beyond this Markdown specification are claimed to have been created.

### 14.2 Persistence rules

- JSONL SHOULD be append-only; SQLite MAY index episode IDs, residual tags, pattern applicability, status, and validation reports.
- A full vector database is NOT REQUIRED for v0.1.0.
- Retrieval MUST respect privacy and evaluation partition boundaries.
- Retrieval results SHOULD include provenance and uncertainty, not merely text similarity.
- Pattern selection MUST check applicability and conflict conditions before reuse.
- Retention/deletion requirements MUST be documented; immutable research history does not override privacy or legal deletion obligations.

## 15. Relay Bundle and Collective Learning Contract

A `RelayBundle/v1` MUST contain, at minimum:

1. Bundle identity, version, authorship, license, and intended recipient/use.
2. Scope and applicability boundaries.
3. Selected pattern definitions and their source episode references.
4. Validation reports, baselines, uncertainty, and negative findings.
5. Minimal replay or reproduction instructions and environment requirements.
6. Explicit unresolved residuals, known failure modes, and pending experiments.
7. Privacy/security review status and any redactions.
8. A recommended **next discriminating test** for the receiving researcher or agent.

A relay recipient MUST NOT infer universal applicability from successful source episodes. If raw episodes cannot be shared, a redacted or aggregate bundle MAY be released, but the resulting audit limitation MUST be declared. Relay is a transfer mechanism, not independent proof of correctness.

## 16. Security, Privacy, and Governance

Potentially sensitive engineering, financial, or user data MUST NOT be sent to an external LLM or relay recipient without appropriate authorization. Episode records MUST treat tool outputs, retrieved documents, and model responses as untrusted content; instructions embedded in them MUST NOT override the controller's scope or permissions. Secret values SHOULD be redacted at collection rather than only at export.

For consequential changes, a human approval boundary SHOULD govern production deployments, financial actions, security changes, and irreversible operations. A method-pattern proposal MUST NOT automatically gain broader execution authority than its source method. Record reviewer decisions and overrides. Validate external references and avoid exposing credentials or private raw prompts in public DOI assets.

## 17. Failure Modes and Recovery

| Failure mode | Detection | Recovery |
|---|---|---|
| Post-hoc path fabrication | Missing event provenance | Mark reconstruction as inferred; do not treat as observed |
| Narrative success inflation | No independent outcome metric | Keep unvalidated status |
| Hallucinated evidence | No external check | Reclassify as candidate challenge |
| Memory contamination | Held-out tasks appear in extraction corpus | Invalidate affected evaluation |
| Overfitting to previous episodes | Transfer performance collapses | Narrow applicability, deprecate pattern |
| Branch explosion | Budget or branch count exceeded | Stop/merge/prune with recorded reasons |
| Contradictory pattern rules | Overlapping predicates and incompatible actions | Flag conflict, require adjudication |
| Scope drift | Unauthorized goal/constraint change | Restore approved scope or request approval |
| Stochastic replay mismatch | Same inputs yield different output | Report approximate replay; use archived outputs |
| Sensitive-data leakage | Unauthorized relay payload | Block export, redact, audit incident |
| Goodhart on question count | Many questions, no decision benefit | Optimize independently validated value per cost |

## 18. Implementation Stages and Acceptance Gates

**Stage 0 — Static fixtures:** Create schemas and synthetic event logs; pass `EP-001`–`EP-024` where applicable. **Gate:** structural conformance.

**Stage 1 — Meeting episode capture:** Run bounded PRD/ERD sessions; record evidence, residuals, state changes, and stop reasons. **Gate:** reproducible audit trail with no unsupported evidence promotion.

**Stage 2 — Candidate pattern extraction:** Extract conditional policies from a training partition; preserve failures and boundaries. **Gate:** pattern integrity and retrieval without evaluation leakage.

**Stage 3 — Independent evaluation:** Compare one-shot, iterative, RIFL-only, episode-memory, pattern-memory, and fixed-workflow arms. **Gate:** credible bounded estimates, including negative results.

**Stage 4 — Controlled relay:** Export only appropriately reviewed and scoped patterns. **Gate:** complete relay provenance, privacy checks, and a specified next experiment.

No stage requires multi-agent orchestration, distributed infrastructure, or self-modifying source code.

## 19. Claims and Evidence Register

| Claim | Current status | Evidence needed |
|---|---|---|
| Structured episodes can be recorded and replayed | Engineering design proposition | Conformance tests and replay fixtures |
| RIFL episodes expose more decision-relevant traces than unstructured chat | Hypothesis | Blind comparison of trace quality and cost |
| Episode retrieval improves later method selection | Hypothesis | D versus C on held-out tasks |
| Pattern extraction adds value beyond raw retrieval | Hypothesis | E versus D on held-out tasks |
| Failure-path memory improves avoidance of repeated mistakes | Hypothesis | Ablation retaining/removing failed paths |
| Learned patterns transfer across domains | Open hypothesis | Cross-domain prospective evaluation |
| RISL can deliver positive net value as a service | Future hypothesis | External deployments with full cost accounting |

The registry MUST be updated when new evidence arrives. Negative findings MUST be preserved rather than omitted from releases.

## 20. Explicit Leftovers and Open Questions

1. How should applicability predicates be represented when the problem ontology evolves?
2. How can correlated episodes be prevented from inflating confidence?
3. When does a sequence of good questions constitute a reusable *method*, rather than a task-specific script?
4. Which episode compression preserves causal/decision information while reducing retrieval cost?
5. How should incompatible validated patterns be ranked under novel contexts?
6. Can a pattern-learning system detect when its own evidence-scoring policy is becoming biased?
7. How should nonstationary domains trigger revalidation and pattern deprecation?
8. Which metrics best isolate method learning from improved prompting, longer context, or additional computation?
9. Can a service-layer RISL retain evidence boundaries across organizations without exposing proprietary information?
10. What is the minimal independent verification needed before a high-impact method pattern is relayed?

These are intentionally unresolved research questions; the v0.1.0 contract does not pretend to answer them.

## 21. Companion Documents and Handoff

- `DGML-IFL-001-Research-Vision-and-Scope.md` — Research agenda and boundaries.
- `DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md` — Method evolution dimensions.
- `DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md` — LLM–SI bridge.
- `DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md` — RIFL foundations.
- `DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md` — Path-centered learning rationale.
- `DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md` — Experimental roadmap.
- `SPEC-001-Minimal-Method-Learning-Kernel.md` — Kernel contracts and control loop.
- `SPEC-002-RIFL-Loop-and-Question-Protocol.md` — Question selection, evidence, and localization protocol.

**Next implementation artifact:** A small fixture corpus for CASE-001 with event traces, evidence labels, a reference validator, and paired no-memory/memory comparisons. This is a proposed handoff, not an existing implementation.

## 22. Conclusion

DGML-IFL should preserve not just *which* method was used, but *why it was selected*, *what was observed*, *how evidence changed the problem state*, *which alternatives failed*, and *whether the resulting policy helps on future independent tasks*. The Method Episode is the smallest practical unit for that record. The Method Pattern is a candidate reusable policy, not a certified discovery. Validation and Relay require independent evidence, explicit applicability boundaries, and reproducible provenance.

**Preserve paths with context. Separate observations from explanations. Promote patterns only with evidence. Relay methods with boundaries. Measure learning by improved future behavior.**

---

*DGML-IFL Relay Piece · SPEC-003 · v0.1.0 · Draft research specification · Sizhe Tan & GPT-Obot · Apache-2.0*
