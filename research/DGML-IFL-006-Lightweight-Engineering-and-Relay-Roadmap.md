# DGML-IFL-006 — Lightweight Engineering and Relay Roadmap

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Research agenda, reference design, and experimental roadmap; not a validated implementation  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Companion papers:** DGML-IFL-001 through DGML-IFL-005

---

## Abstract

Dynamic, growing, compositional, iterative, and consolidating method learning is an ambitious research objective. Attempting to implement the complete architecture at once would obscure the very claim the program aims to test: whether explicit control, evidence-grounded falsification, and persistent records of method-selection paths can improve future problem-solving behavior beyond ordinary large-language-model (LLM) prompting. This paper specifies a **lightweight engineering and relay roadmap** for DGML-IFL. Its first implementation target is a bounded **Residual-Driven Iterative Falsification and Localization (RIFL)** loop that asks a high-value question, obtains or requests evidence, updates the problem state, and records the consequential decision path. Its second target is a small method-memory layer that can extract, validate, retrieve, and selectively reuse candidate Method Patterns. Its third target—conditional on demonstrated benefits—is bounded growth and composition of Method Graphs.

The roadmap defines a minimal architecture, explicit data contracts, implementable algorithms, evidence and control gates, evaluation baselines, domain-specific case studies, phased deliverables, failure conditions, and a relay package for independent researchers or agents. Particular attention is paid to separating **good local criticism from genuine global model improvement**, **plausible counterexamples from verified evidence**, and **saved transcripts from demonstrated method learning**. The proposed research starts with PRD/ERD engineering meetings and controlled method-discovery tasks; investment-model falsification is a harder, explicitly guarded evaluation domain. A future Residual Intelligence Service Layer (RISL) is retained as an extension rather than a prerequisite. The intended contribution of v0.1.0 is a falsifiable research blueprint, not a claim of achieved autonomous method learning.

**Keywords:** method learning; structural intelligence; iterative falsification; residual localization; LLM–SI collaboration; calling path; method episode; method memory; evidence governance; engineering meetings; relay; research reproducibility.

---

![Fig-001: DGML-IFL Grand Architecture](../figures/Fig-001-DGML-IFL-Grand-Architecture.png)

*Proposed layered DGML-IFL architecture connecting execution, bounded RIFL cycles, method memory and evolution, and Collective Relay/service interfaces.*

---

## 1. Purpose and Position in the Six-Paper Series

The first five DGML-IFL papers establish complementary research objects:

| Paper | Primary contribution | Engineering implication |
|---|---|---|
| DGML-IFL-001 | Research vision, scope, and claims discipline | Build a bounded, falsifiable pilot rather than a universal intelligence platform |
| DGML-IFL-002 | Dynamic, growing, compositional, iterative, and consolidating methods | Specify which structural operations are permitted and observable |
| DGML-IFL-003 | LLM implicit method competence and SI explicit method structures | Use LLMs as candidate generators; ground promotion in external behavior and evidence |
| DGML-IFL-004 | Residual-Driven Iterative Falsification and Localization (RIFL) | Make critical-question selection and evidence updates the first executable loop |
| DGML-IFL-005 | Method Graphs, Calling Paths, Episodes, Patterns, and memory | Record consequential decisions and evaluate cross-task reuse |
| **DGML-IFL-006** | **Engineering plan, validation gates, and relay** | **Turn research claims into reproducible experiments and handoff artifacts** |

This paper is intentionally more operational than its predecessors. It asks: **What is the smallest experiment that could show the approach works—or that its central assumptions need revision?**

### 1.1 Guiding principle

> Build the smallest loop that can produce a verified change in localization; preserve the path that produced it; claim method learning only when subsequent behavior improves under controlled evaluation.

### 1.2 What v0.1.0 does not claim

- No demonstrated outperforming of expert teams, baseline LLMs, or established optimization systems.
- No access to, or faithful extraction of, an LLM's hidden internal reasoning.
- No proof that a generated counterexample is true merely because it sounds plausible.
- No guarantee that repeated local corrections improve a global decision model.
- No requirement for continuous weight updates, multi-agent swarms, distributed execution, or recursive self-modifying code.
- No claim that historical financial backtests establish persistent future investment advantage.

These are **open empirical questions**. A successful Relay Piece must preserve the difference between hypothesis, design, observation, and validated result.

---

## 2. Research Objectives, Non-Goals, and Scope Boundary

### 2.1 Three measurable first-order objectives

**O1 — Better question selection.** In a fixed-scope engineering task, identify consequential unresolved assumptions more efficiently than a baseline that asks an LLM for a broad, one-shot critique.

**O2 — Better evidence-driven localization.** Convert a verified finding into a traceable change in the problem representation, candidate solution, or next investigative action.

**O3 — Better subsequent method selection.** Test whether retained and validated Method Episodes or Patterns help solve **new** tasks, rather than simply making previous tasks easier to explain retrospectively.

### 2.2 Secondary objectives

- Make candidate hypotheses, evidence provenance, decision impact, and leftover uncertainty explicit.
- Support human-supervised operation before bounded autonomous operation.
- Distinguish useful branch growth from unnecessary complexity and repeated questioning.
- Provide a compact, stable interface suitable for eventual use by other SI components or external services.
- Produce reusable experimental materials for Collective Learning and Relay.

### 2.3 Deliberate non-goals for the first runnable pilot

Do not implement a complete SIF runtime, generalized CDE engine, autonomous code rewrites, arbitrary nested Method Graphs, automatic live trading, full knowledge graphs, elaborate vector databases, or open-ended agent collaboration. Those ideas remain legitimate extensions, but each would introduce additional degrees of freedom and weaken the pilot's causal interpretability.

---

## 3. The Minimum Viable Engineering Architecture

### 3.1 Six small components

1. **Problem State Store:** scope, decision target, constraints, accepted facts, hypotheses, residuals, and versioned decisions.
2. **Question/Method Selector:** ranks candidate questions and chooses a bounded next action.
3. **LLM Candidate Generator:** proposes hypotheses, counterexamples, alternative formulations, and tests; outputs structured candidates, not authority claims.
4. **Evidence/Validation Adapter:** checks deterministic assertions where possible, obtains human or tool evidence, and records unresolved challenges.
5. **Localization and Control Loop:** updates state, branches, revises, pauses, or stops according to explicit policies.
6. **Episode/Pattern Memory:** appends a causal event history and stores only properly qualified reusable patterns.

**Implementation recommendation:** a single Python process or equivalent, a small JSON schema, JSONL event logs, and optional SQLite indexes. No separate orchestration platform is required initially.

### 3.2 Two loops, not one undifferentiated agent

**Problem-solving loop:** identify a residual → propose a challenge → obtain evidence → revise the problem or decision state → continue or stop.

**Method-learning loop:** inspect completed episodes → compare candidate policies → extract a bounded pattern → validate on separate tasks → promote or reject → use it to guide later question selection.

The second loop must not be assumed to exist simply because the first loop repeats. A record of repeated activity is not itself evidence of learning.

### 3.3 Three levels of autonomy

| Level | Human role | System role | Recommended status |
|---|---|---|---|
| L0 — Instrumented manual | Selects questions and validates updates | Suggests, logs, and displays | First baseline and debugging mode |
| L1 — Assisted | Approves impactful updates and evidence promotion | Ranks, asks, proposes changes, records | **First implementation target** |
| L2 — Bounded autonomous | Sets budget, approves external or consequential actions | Executes preauthorized tests and low-risk revisions | Only after L1 validation |

Unbounded autonomy is out of scope. Every level must permit a stop, rollback, and explicit uncertainty state.

---

## 4. Minimal Data Contracts

Contracts are intentionally small; precise schemas and validation rules belong in the companion SPEC documents.

### 4.1 ProblemState

```json
{
  "problem_id": "prd-001",
  "scope": "Define order-payment data relationships",
  "decision_target": "Select cardinality and constraints",
  "constraints": ["Support auditable refunds"],
  "accepted_facts": [],
  "hypotheses": [],
  "residuals": [],
  "decision_version": 1,
  "status": "active"
}
```

**Invariant:** A newly generated statement is not automatically an accepted fact. Every accepted fact must have a source or validation reference and a timestamp or version context when relevant.

### 4.2 MethodUnit

```json
{
  "method_id": "critical-question-selection-v1",
  "purpose": "Select a decision-changing unresolved question",
  "applicability": ["bounded_scope", "explicit_decision_target"],
  "input_schema": "QuestionSelectionInput/v1",
  "output_schema": "QuestionCandidate/v1",
  "cost_estimator": "tokens_plus_verification_time",
  "evidence_requirement": "source_or_test_reference"
}
```

Start with four to five method operations: **localize residual**, **generate competing hypotheses**, **propose discriminating test**, **update/branch**, and **validate/record**. Treat these as typed operations rather than a large general-purpose agent toolbox.

### 4.3 RIFL QuestionCandidate

```json
{
  "residual_id": "r-007",
  "hypothesis_id": "h-004",
  "question": "Can one order have multiple partial payments?",
  "proposed_test": "Check product requirements and payment event examples",
  "decision_impact": "May change one-to-one to one-to-many cardinality",
  "estimated_cost": "low",
  "evidence_status": "unverified",
  "priority_rationale": "Affects primary schema constraint"
}
```

The rationale is a **proposal**, not an established measurement of importance.

### 4.4 EvidenceRecord

Required fields: `evidence_id`, `claim_or_hypothesis_id`, `source_type`, `source_reference`, `collection_time`, `validation_method`, `validation_status`, `scope_of_support`, `limitations`, and `reviewer_or_tool`.

A minimal evidence vocabulary:

- `candidate`: generated assertion or objection without independent verification.
- `verified_counterexample`: counterexample validated against a clearly stated universal claim and its assumptions.
- `supported_empirical_challenge`: empirical observation with stated uncertainty, sample, and method; not automatically decisive falsification.
- `refuted_challenge`: challenge contradicted by better evidence.
- `unresolved`: material question awaiting evidence.

**Invariant:** The system must not promote `candidate` directly to `verified_counterexample` merely by repeated LLM agreement.

### 4.5 MethodEpisode and MethodPattern

An **Episode** contains task context, state versions, selected and rejected actions, evidence references, outcomes, costs, human interventions, and stop reason. It must distinguish a *candidate method change* from a *validated method improvement*.

A **Pattern** adds: applicability conditions, action policy, expected observable effects, known failure cases, validation datasets or tasks, provenance, version, and promotion status (`candidate`, `tested`, `promoted`, `deprecated`).

A Method Pattern is a proposed reusable policy; it is **not** an assertion that the model internally executed the same hidden reasoning process.

---

## 5. Reference RIFL Control Loop

### 5.1 Minimal algorithm

```python

def run_rifl(problem, budget, methods, llm, evidence_adapter, memory):
    while budget.remaining() and not problem.stop_condition_met():
        residuals = methods.localize(problem)
        if not residuals:
            memory.record_stop(problem, reason="no_actionable_residual")
            break

        candidates = llm.propose_questions(problem, residuals)
        candidates = methods.filter_duplicates_and_scope(candidates, problem)
        ranked = methods.rank_by_expected_decision_value(candidates, problem)
        if not ranked:
            memory.record_stop(problem, reason="no_viable_question")
            break

        action = ranked[0]
        memory.record_selection(problem, action, alternatives=ranked[1:])
        result = evidence_adapter.check_or_request(action, problem)
        memory.record_evidence(problem, action, result)

        if result.requires_human_review:
            problem.pause_for_review(action, result)
            memory.record_pause(problem, reason="human_review")
            break

        old_version = problem.version
        problem = methods.update_or_branch(problem, action, result)
        memory.record_transition(old_version, problem.version, action, result)
        budget.consume(action, result)

    return problem, memory.episode_summary(problem)
```

This pseudocode describes a **research interface**, not a complete implementation. The evidence adapter must explicitly handle unavailable evidence and asynchronous human decisions. The loop must not hallucinate a validation result to keep moving.

### 5.2 One-question discipline

For scoped meetings, the default interaction is:

> One residual → one critical question → one evidence update → one re-localization.

This is a *default*, not an absolute rule. Multiple parallel tests may be justified when evidence is independent, cheap, and time-sensitive. A single question may be deferred if the correct next action is to measure, prototype, or obtain domain expertise.

### 5.3 Question priority: a heuristic, not an oracle

A practical ranking function may combine expected decision impact, unresolved uncertainty, testability, and estimated cost:

$$
\mathrm{Priority}(q) =
\frac{\widehat{I}(q)\,\widehat{U}(q)\,\widehat{T}(q)}{\epsilon+\widehat{C}(q)}
$$

where all estimates are provisional, domain-calibrated scores, not automatically probabilities. This multiplicative form is one baseline; experiments should compare it with additive, rule-based, random, and human-selected policies. Record when the predicted priority failed to correlate with measured decision improvement.

### 5.4 Re-localization actions

Allowed updates: `confirm`, `reject_with_evidence`, `revise`, `branch`, `expand_scope_with_approval`, `defer`, `rollback`, and `stop`. Never silently change the original decision target or scope. Each consequential transition requires a state version and an evidence or explicit human-decision reference.

### 5.5 Stop conditions

Stop or pause when: the decision criteria are met; no high-value unresolved question remains; expected investigation benefit is below cost; the time/token budget is exhausted; evidence is unavailable; contradictory evidence requires adjudication; repeated questions or loops exceed limits; or the next action requires authorization. The system must preserve unresolved leftovers rather than forcing artificial closure.

---

## 6. Path Memory and Method Learning: The Minimum Honest Claim

### 6.1 Preserve decisions, not just chat text

Each recorded event should answer: **what was known, what was considered, why this action was selected, what was observed, what changed, and what remained uncertain?** Preserve rejected alternatives when feasible; they are useful negative examples and support auditability.

Suggested event kinds: `scope_set`, `residual_opened`, `hypothesis_proposed`, `question_ranked`, `question_selected`, `test_requested`, `evidence_received`, `claim_status_changed`, `decision_revised`, `branch_created`, `rollback`, `pattern_candidate`, `pattern_promoted`, `pattern_deprecated`, `episode_closed`.

### 6.2 From Episode to Pattern

A candidate pattern can be extracted only after an episode reaches an interpretable outcome:

1. Identify a recurrent decision context, not merely similar words.
2. Identify the selected action and plausible alternatives.
3. Determine whether the action yielded verified evidence or measurable decision value.
4. State boundary conditions and negative cases.
5. Test on tasks not used for extraction.
6. Promote only if a prespecified improvement criterion is met.

**Guardrail:** If the only supporting evidence is the originating episode, retain `candidate` status. Avoid treating a post hoc narrative of success as proof of transferable skill.

### 6.3 Minimal persistence

- `events.jsonl`: append-only event stream.
- `episodes.jsonl`: one structured episode summary per completed task.
- `patterns.jsonl`: candidate and promoted patterns with versions.
- `experiments.csv`: condition assignments, costs, outcomes, and review status.
- Optional SQLite tables: indexed references and queryable episode metadata.

For early experiments, deterministic schemas, immutable event identifiers, and reproducible task snapshots are more valuable than sophisticated semantic retrieval.

---

## 7. Experimental Design: What Must Be Compared

### 7.1 Primary comparison arms

| Arm | Setup | Isolates |
|---|---|---|
| A — One-shot LLM | Same model given the task and asked for a comprehensive answer | Baseline one-shot competence |
| B — Iterative LLM | Same model allowed multi-round questioning without structured RIFL or persistent method memory | Benefit of interaction alone |
| C — RIFL without memory | Explicit residuals, question ranking, evidence states, and re-localization; no cross-task method reuse | Benefit of structured falsification and control |
| D — RIFL + Episode Memory | Same as C, with episode retrieval and candidate pattern suggestions | Benefit of retained experience |
| E — RIFL + Validated Patterns | Same as D, but only independently validated patterns guide selection | Benefit of evidence-gated method learning |
| F — Fixed workflow | Hand-designed deterministic question/checklist policy where applicable | Baseline against structural complexity |

The critical distinction is **D versus C**, and **E versus D** on *held-out tasks*. A versus B alone cannot establish method learning. Match or report LLM model versions, context length, tool access, task exposure, token/time budgets, and human intervention. Include repeated trials and uncertainty intervals rather than single showcase demonstrations.

### 7.2 Outcome categories

**Question quality:** rate of nonredundant, in-scope, decision-relevant questions; blinded expert review; discovery of seeded defects.

**Localization quality:** correctly identified constraints, narrowed or revised hypotheses, verified decision-state changes, and unresolved high-impact residuals.

**Evidence quality:** verified-versus-proposed challenge ratio, source traceability, false-claim rate, and handling of ambiguous evidence.

**Method learning:** change in held-out performance after prior episodes, cross-domain transfer, negative transfer, and improvement per unit of total compute and human effort.

**Operational cost:** elapsed time, LLM tokens, tool calls, human review minutes, loop count, branch count, and memory/storage overhead.

**Governance:** unauthorized scope changes, missing evidence references, silent promotion of unverified claims, rollback failures, and unreported leftovers.

### 7.3 Primary and secondary metrics

Pre-register one **primary endpoint** per experiment, e.g., proportion of independently seeded, consequential defects correctly identified and verified under a fixed time budget. Keep other metrics secondary. This reduces the temptation to cherry-pick whichever measurement happens to favor the proposed system.

### 7.4 Statistical discipline

Use task-level randomization where possible; evaluate on multiple tasks and, ideally, multiple reviewers; report confidence intervals and uncertainty; avoid leakage of test tasks into prompt examples or method memory; disclose all trials and exclusions. If the sample is too small to support inferential claims, describe the study as exploratory and publish the raw protocol.

---

## 8. Three Case Studies and Their Validation Ladders

### 8.1 CASE-001 — PRD/ERD Engineering Meeting (first priority)

**Question:** Can a one-question-at-a-time RIFL protocol identify consequential hidden assumptions and converge on a defensible decision more efficiently than unrestricted LLM critique?

**Minimal task:** Define order/payment/refund cardinality, with deliberately incomplete requirements and a fixed decision deadline.

**Seeded uncertainties:** multiple partial payments, retries, refunds, partial shipments, idempotency, and historical audit requirements. Some may be irrelevant under a given task's scope; the system must discriminate rather than indiscriminately raise all possibilities.

**Ground truth:** an independently prepared requirement set, domain-expert adjudication, and a predeclared rubric for material defects.

**Primary endpoint:** consequential seeded defects correctly discovered and verified within the time budget.

**Failure signal:** RIFL asks more questions but finds no more consequential issues, or increases review burden without improving decision quality.

**Deliverable:** anonymized task specification, prompts, state transitions, evidence references, decisions, and reviewer scores.

### 8.2 CASE-002 — Card Counting to Patterns Counting (method-discovery case)

**Question:** Can residual-focused challenges to a baseline representation lead to a testable, improved method representation rather than merely a persuasive conceptual story?

**Minimal task:** Compare a simple count-based representation with one or more preregistered pattern-sensitive representations in a controlled simulated card environment. Specify game rules, observations, action space, data access, and computation budget.

**Evaluation:** out-of-sample prediction or decision utility under matched information and cost constraints; compare against fixed feature engineering and uninformed feature growth.

**Caution:** This is a methodological case, not a claim that any particular card strategy has a proven advantage. Generated patterns must be independently tested and evaluated for complexity costs and multiple-comparison bias.

**Deliverable:** a reproducible simulation protocol, representation candidates, evidence-gated pruning log, and held-out evaluation.

### 8.3 CASE-003 — Investment Model Iterative Falsification (high-difficulty case)

**Question:** Can many reliable local checks and counterexamples improve an integrated predictive model under stringent temporal and cost-aware validation?

**Initial objective:** evaluate model-revision quality on historical or synthetic datasets, **not** deploy capital or claim persistent market-beating performance.

**Required safeguards:** chronological splits, point-in-time data availability, survivorship-bias checks, transaction costs and slippage, corporate actions, multiple-testing corrections, regime sensitivity, and a held-out evaluation period not reused during iterative design.

**Key distinction:** A high-confidence local statement (e.g., a financial metric is misstated) can invalidate a specific premise, but cannot by itself establish an exploitable investment signal. The market may already price the information.

**Primary endpoint candidate:** held-out, cost-adjusted decision utility relative to a predeclared benchmark, with uncertainty estimates; for an earlier pilot, use prediction calibration or defect discovery instead.

**Failure signal:** improvement confined to development data, excessive rule growth, unstable performance across regimes, or high investigation cost.

**Deliverable:** documented data provenance, chronological evaluation plan, falsification log, model revisions, and negative results.

### 8.4 Cross-case transfer

Use at least one held-out task family to test whether a learned *question-selection policy* transfers beyond the domain from which it was extracted. Separate transfer of generic procedure (e.g., verify a cardinality assumption) from transfer of domain facts (e.g., payment-specific requirements). Do not interpret mere retrieval of an old answer as learning a method.

---

## 9. Phased Roadmap with Exit Gates

### Phase 0 — Research Relay Piece (DGML-IFL v0.1.0)

**Build:** six research papers, three SPECs, three CASEs, five planned Extensions including RISL, figures, claim registry, baselines, hypotheses, validation roadmap, and release metadata.

**Exit gate:** terminology and claims are consistent; research hypotheses are distinguished from observations; all proposed interfaces and experiments have named owners or open ownership; outstanding uncertainties are listed.

**Do not claim:** implementation success or empirical superiority.

### Phase 1 — RIFL Meeting Playground (first executable milestone)

**Build:** ProblemState; question generator; deduplication and scope filter; simple question ranking; evidence status; state-version transitions; human approval; append-only Episode Log; stop rules.

**Experiment:** CASE-001 under Arms A/B/C/F.

**Exit gate:** the loop runs reproducibly, all consequential state changes are auditable, the evidence-status contract is respected, and comparison metrics are collected on a fixed test set. Positive performance is desirable but **not required to publish a negative result**.

**If it fails:** examine whether questions are poorly ranked, verification is too expensive, or scope constraints suppress important alternatives before expanding the architecture.

### Phase 2 — Method Episode Memory and Pattern Reuse

**Build:** Episode schema, extraction rubric, pattern candidate store, retrieval, independent validation, promotion/deprecation, and negative-transfer tracking.

**Experiment:** CASE-001 plus held-out meeting types and CASE-002, using Arms C/D/E.

**Exit gate:** evidence of improved held-out question selection or decision outcomes after prior episodes, measured under comparable resources. If absent, retain memory as an audit feature rather than claim it as a learning mechanism.

### Phase 3 — Bounded Growing Method Graph

**Build:** controlled method branching, composition, pruning, rollback, limited Control Plane adaptation, and graph complexity accounting.

**Experiment:** compare static workflow, RIFL, and bounded growth on tasks requiring different sequences of tests.

**Exit gate:** graph adaptation yields net benefits on held-out tasks after counting added complexity, evaluation cost, and failure modes.

**If it fails:** reduce the method inventory, tighten applicability constraints, or revert to the simpler RIFL loop.

### Phase 4 — Relay and Service Exploration (conditional)

**Build only if earlier gates justify it:** standardized RIFL service interface, provenance-preserving Method Pattern exchange, independent conformance tests, domain-specific evidence adapters, and optional RISL prototype.

**Exit gate:** a second implementation or independent evaluator can consume the released artifacts and reproduce at least one core result without undocumented coordination.

No calendar deadlines are assumed; phases are evidence-gated, not schedule-gated.

---

## 10. RISL: A Service-Layer Extension, Not a Dependency

The proposed **Residual Intelligence Service Layer (RISL)** would expose functions such as `identify_residuals`, `propose_discriminating_question`, `evaluate_evidence`, `recommend_relocalization`, and `record_episode` to external agents and human teams. A potential interface is:

```text
RISL.evaluate(problem, current_model, constraints, evidence, history, budget)
    -> residuals, candidate_challenges, evidence_status,
       next_question, suggested_test, decision_impact, episode_reference
```

Service-level questions include: who owns the evidence; what can be transmitted across organizational boundaries; how are sensitive cases anonymized; how is model version drift handled; and when should the service abstain? The service must not silently modify a client's model or turn unverified critiques into decisions.

Three possible maturity levels are **critique generation**, **iterative localization**, and **validated method-learning service**. The last level requires evidence of cross-task improvement, not merely a longer prompt or more persistent storage.

For this repository, RISL belongs in `extensions/EXT-005-Residual-Intelligence-as-a-Service.md`. Its existence is a hypothesis about reusable infrastructure, not a prerequisite for the Phase 1 pilot.

---

## 11. Engineering Governance: Spec-First, Conformance Before Runtime, Explicit Leftover

### 11.1 Spec-First

Define and version the data contracts before expanding runtime behavior. Every field that affects evidence status, method promotion, or state mutation should have a testable meaning. Keep implementation-specific optimizations out of the conceptual contract.

### 11.2 Conformance Before Runtime

A runnable demo is not sufficient. The implementation should pass minimal contract tests:

- An unsupported claim remains `candidate` or `unresolved`.
- A verified counterexample refers to a precise claim and stated assumptions.
- Every state revision is linked to a decision and evidence reference.
- Duplicate questions are detected or explicitly justified.
- Scope expansion requires an explicit authorization record.
- Rollback preserves immutable history.
- An unvalidated Method Pattern cannot be promoted automatically.
- The loop stops on budget exhaustion, unresolved blocking evidence, or cycle limits.

### 11.3 Explicit Leftover

Each episode closes with an **Unresolved Residual Register**: what remains unknown, why it matters, what evidence would resolve it, and what conditions would reopen the investigation. This register is not an embarrassment to hide; it is a key Relay asset.

### 11.4 Risk and access controls

Log only necessary data. Redact credentials, proprietary requirements, personal information, and sensitive business details. Separate internal evidence references from shareable Relay packages. Do not make consequential financial or operational changes without explicit authorization and domain-specific safeguards.

---

## 12. Failure Modes, Counterarguments, and Kill Criteria

| Risk | Observable symptom | Mitigation or research response |
|---|---|---|
| Eloquence mistaken for evidence | Plausible LLM criticism accepted without testing | Evidence-status gate; external verification |
| Local-to-global fallacy | Many correct local observations, no better integrated outcome | Hold-out end-to-end utility measurement |
| Endless skepticism | More questions with diminishing decision value | Stop rules; marginal-value thresholds |
| Overfitting by repeated pruning | Development performance rises, hold-out declines | Locked test sets; complexity penalty; trial disclosure |
| Shared model bias | Multiple LLMs repeat the same unsupported objection | Independent tools, data, and human adjudication |
| Method memory as transcript cache | Retrieval helps recall but not policy selection | Held-out procedural transfer tests |
| Graph growth without utility | Branches and costs grow faster than benefit | Prune/merge; compare against fixed workflow |
| Reward or metric gaming | Optimized scores diverge from actual decision quality | Independent endpoints and blinded review |
| Hidden human labor | Apparent automation relies on extensive review | Measure all intervention minutes |
| Context or time leakage | Future data contaminates earlier decisions | Time-stamped, point-in-time inputs |
| Premature service generalization | Common API hides incompatible domain evidence semantics | Domain adapters and explicit applicability boundaries |

**Predeclared kill/revision criteria:** If the RIFL pilot cannot outperform or at least produce distinct interpretable benefits versus a simple fixed checklist under matched cost, do not expand to a growing Method Graph. If memory fails to improve held-out behavior, retain it for audit and study retrieval quality instead. If the evaluation cannot reliably adjudicate claims, improve the testbed before claiming model gains. Negative findings are valid research outcomes.

---

## 13. Relation to the Broader SI Research Program

DGML-IFL is a **Relay Piece**, not a replacement for existing structural-intelligence work. The following are proposed interfaces and conceptual continuities, not assertions that integration is already implemented:

- **MTE / method-learning investigations:** supplies the research question of learning reusable problem-solving methods rather than only executing algorithms.
- **SIF:** provides a possible organizing framework for Localization, Scoring, Control, and evidence-bearing components.
- **UCPSF:** motivates separation between execution policy, scoring, and governance of policy evolution.
- **CDE:** informs bounded state-and-constraint co-evolution, branching, rollback, and dynamic localization.
- **AQSI:** motivates selecting which question is worth asking next.
- **WE-SIO / OCSRE:** offer possible object-centric representations and in-situ evidence updates.
- **UIERU / ISGFTR:** motivate future method-pattern transfer and Collective Relay, subject to provenance and applicability checks.
- **RCPA / Patterns Counting discussion:** offers a candidate method-discovery case emphasizing the importance of the *path* from a baseline representation to a new representation.

Each proposed integration should have an independent interface test. Similar vocabulary across repositories is not proof of architectural compatibility or empirical benefit.

---

## 14. Relay Package: What Another Researcher Must Receive

A useful Relay package should permit a collaborator, human or AI, to answer: **What was hypothesized, what was actually tested, what failed, what remains unknown, and what is the next smallest experiment?**

### 14.1 Repository artifacts

```text
DGML-IFL/
├── README.md
├── START-HERE.md
├── CONTENTS.md
├── GLOSSARY.md
├── FIGURE-INDEX.md
├── FUTURE-DIRECTIONS.md
├── OPEN-QUESTIONS.md
├── TESTABLE-HYPOTHESES.md
├── VALIDATION-ROADMAP.md
├── CLAIMS-AND-EVIDENCE.md
├── BASELINES-AND-RELATED-WORK.md
├── STRUCTURAL-CLAIMS-REGISTRY.md
├── CHANGELOG.md
├── CITATION.cff
├── .zenodo.json
├── research/
│   ├── DGML-IFL-001-Research-Vision-and-Scope.md
│   ├── DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md
│   ├── DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md
│   ├── DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md
│   ├── DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md
│   └── DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md
├── specs/
│   ├── SPEC-001-Minimal-Method-Learning-Kernel.md
│   ├── SPEC-002-RIFL-Loop-and-Question-Protocol.md
│   └── SPEC-003-Method-Episode-and-Validation-Contract.md
├── cases/
│   ├── CASE-001-PRD-ERD-Engineering-Meeting.md
│   ├── CASE-002-Pattern-Counting-Method-Discovery.md
│   └── CASE-003-Investment-Model-Iterative-Falsification.md
├── extensions/
│   ├── EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md
│   ├── EXT-002-Growing-Method-Graphs-and-Servo-Branching.md
│   ├── EXT-003-Recursive-Method-Learning-and-Collective-Relay.md
│   ├── EXT-004-Method-Residuals-and-Autonomous-Questioning.md
│   └── EXT-005-Residual-Intelligence-as-a-Service.md
├── figures/
│   ├── Fig-001-DGML-IFL-Grand-Architecture.png
│   ├── Fig-002-Dynamic-Growth-Composition-Iteration.png
│   ├── Fig-003-LLM-SI-Implicit-Explicit-Bridge.png
│   ├── Fig-004-RIFL-Localization-Loop.png
│   ├── Fig-005-Method-Graph-and-Calling-Path.png
│   └── Fig-006-Method-Learning-Relay-Roadmap.png
└── release/
    ├── GitHub-Release-Notes-v0.1.0.md
    ├── ResearchGate-Description.txt
    └── DGML-IFL-v0.1.0-ResearchGate-Overview.pdf
```

The tree is a **planned deliverable map**. Listing a file here does not assert that it has already been written, tested, or released. Illustrations should remain readable while targeting practical GitHub-friendly sizes (e.g., under 300 KB per PNG when feasible).

### 14.2 Minimum experiment handoff manifest

```yaml
experiment_id: rifl-prd-001
research_question: Does RIFL improve verified defect discovery?
status: planned
protocol_version: 0.1.0
task_set: TBD
holdout_policy: preregister_before_testing
model_and_version: TBD
comparison_arms: [one_shot, iterative, rifl, fixed_workflow]
primary_endpoint: verified_consequential_defects_per_fixed_budget
human_review_policy: TBD
budget_policy: TBD
evidence_sources: TBD
reproduction_steps: TBD
observed_results: not_yet_available
unresolved_residuals: []
next_experiment: implement_L1_meeting_playground
```

The manifest must be updated with actual model versions, datasets, budgets, and results before a study is presented as empirical evidence.

### 14.3 Relay-readiness checklist

A receiving researcher should be able to: identify the current claim status; execute or inspect the minimal contract tests; reconstruct the decision path; locate the evidence for promoted claims; rerun at least one benchmark; see negative cases and uncertainty; and propose a next test without reverse-engineering undocumented assumptions.

---

## 15. Open Research Questions for the Next Relay

1. **Question value:** How can expected decision impact be calibrated rather than inferred solely from LLM rhetoric?
2. **Evidence economics:** When is an expensive verification step worth more than several cheap candidate questions?
3. **Method extraction:** What is the smallest episode representation that preserves transferable policy without retaining irrelevant transcript details?
4. **Counterexample semantics:** How should logical falsification, statistical evidence, and domain-expert judgment coexist without false equivalence?
5. **Adaptive scope:** When should the system broaden a problem rather than continue narrowing it?
6. **Composition:** Which interface constraints make method combinations reliably better than isolated methods?
7. **Memory transfer:** How can we distinguish policy transfer from retrieval of task-specific facts?
8. **Negative transfer:** When does a successful method from one domain harm performance in another?
9. **Consolidation:** How much independent evidence is sufficient to promote a candidate pattern?
10. **Service economics:** Can a domain-agnostic RISL offer net value after verification, governance, and human review costs?
11. **Autonomy boundary:** Which state changes can safely be automated, and which require explicit human authorization?
12. **Scientific interpretation:** What empirical findings would justify the stronger term *method learning* instead of *prompted iterative refinement*?

These questions should be tracked in `OPEN-QUESTIONS.md` and tied to falsifiable hypotheses where possible.

---

## 16. Recommended Immediate Next Experiment

**Experiment:** A small, controlled PRD/ERD meeting study.

**Inputs:** Ten or more independently prepared short engineering scenarios, each with a clear scope, decision target, a handful of consequential hidden assumptions, and an expert-reviewed answer rubric. A pilot may use fewer scenarios to debug instrumentation, but should not claim generalizable superiority from that pilot.

**Procedure:** Assign scenarios to one-shot LLM, iterative LLM, RIFL, and fixed-checklist conditions; match investigation budgets; capture each question, response, evidence status, decision revision, and time cost; have blinded reviewers assess consequential defects and decision quality.

**Output:** One table of primary outcomes; a small set of complete, anonymized Episode traces; a list of false or redundant questions; and a transparent register of unresolved findings.

**Decision after the experiment:** If structured RIFL shows a measurable advantage, proceed to memory reuse. If it does not, investigate question ranking, verification overhead, and scope definition. **Do not treat adding more architecture as the default solution to a negative result.**

This is the lowest-cost path from the current research discussion to an interpretable result.

---

## 17. Conclusions

DGML-IFL should begin as a **small, inspectable, evidence-bearing research instrument**, not as a comprehensive autonomous intelligence platform. The proposed RIFL loop makes the next question, its evidence, and its effect on localization observable. The Episode/Pattern distinction prevents a transcript archive from being mistaken for method learning. Matched baselines and held-out transfer tests distinguish a promising narrative from measurable capability growth. Spec-First contracts, Conformance-Before-Runtime checks, and Explicit Leftover records make negative findings and incomplete results useful to subsequent researchers.

The longer-range possibility is significant: an LLM may contribute a large reservoir of candidate method competence, while SI provides explicit control, validation, memory, and structured Relay. Yet the decisive research question remains empirical: **does the system learn to select and adapt better methods on new problems, under honest cost and evidence accounting?**

> **Start with one consequential question. Verify what it changes. Preserve the path. Test whether the next path becomes better. Grow only when the evidence warrants growth.**

---

## Appendix A. Minimal Conformance Tests (Illustrative)

```text
CT-01: Candidate challenge without evidence cannot become a verified counterexample.
CT-02: Every material decision update has a preceding evidence or human-decision event.
CT-03: Duplicate question proposals are detected and their treatment is logged.
CT-04: Budget exhaustion terminates the loop without inventing closure.
CT-05: Scope expansion is rejected without explicit approval.
CT-06: Rollback restores active state while preserving prior event history.
CT-07: Pattern promotion requires a separate validation reference.
CT-08: A new task cannot access its held-out answer through method memory.
CT-09: Unresolved residuals remain visible in the episode summary.
CT-10: Evaluation reports include human time, token cost, and negative outcomes.
```

## Appendix B. First-Week Engineering Checklist (Optional, Not a Deadline)

- Define two or three representative PRD/ERD tasks and independent rubrics.
- Freeze the first version of ProblemState, EvidenceRecord, and MethodEpisode schemas.
- Implement a human-supervised RIFL loop with a strict question budget.
- Log selected questions, rejected candidates, evidence, and state revisions.
- Run one-shot, iterative, RIFL, and fixed-checklist dry runs.
- Inspect failures and update the SPEC before adding method memory.

## Appendix C. Claim Status Summary

| Claim | Status in v0.1.0 | Required next evidence |
|---|---|---|
| LLMs can generate many candidate questions and counterexamples | Working capability assumption; quality is task-dependent | Measure relevance and factual validity on scoped tasks |
| RIFL improves localization efficiency | **Hypothesis** | Controlled comparison with matched budgets |
| Episode memory enables reusable method learning | **Hypothesis** | Held-out improvement beyond no-memory RIFL |
| Growing Method Graphs improve complex tasks | **Hypothesis** | Net-benefit study against static workflows |
| RISL can become a reusable cross-domain service | **Research extension** | Interface conformance and multi-domain cost/benefit evidence |
| The full DGML-IFL architecture is implemented and validated | **Not claimed** | Independent runtime and benchmark results |

---

**End of DGML-IFL-006 — Lightweight Engineering and Relay Roadmap (v0.1.0).**
