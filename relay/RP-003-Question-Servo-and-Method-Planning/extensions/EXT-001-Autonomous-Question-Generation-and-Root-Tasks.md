# EXT-001 — Autonomous Question Generation and Root Tasks

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Version:** v0.1.0 (research draft)  
**Date:** 2026-11-22  
**Status:** Exploratory extension; not a mandatory component of the first MVP  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0

## Abstract

A method-learning system whose planning pipeline begins exclusively with human-supplied requests remains externally task-driven, even when its planning and execution are sophisticated. This extension introduces a **Question Generation Brain Unit (QG-BU)** as an optional source of candidate root tasks. It connects the RP-003 planning loop with Autonomous Questioning Structural Intelligence (AQSI), while deliberately avoiding a premature commitment to the internal architecture, ownership of residuals, or full autonomy. The near-term engineering objective is modest: produce a traceable candidate question from observed evidence, assess whether it is worth pursuing, and hand it to the existing planning interface under bounded authority.

The research hypothesis is that a disciplined question-generation interface can improve discovery of useful method-learning opportunities without requiring an autonomous, self-modifying system. This is a hypothesis to be tested, not a demonstrated performance result.

## 1. Motivation and scope

The RP-003 minimum path is:

`Root Question → LLM/Servo → TaskGraph/PRD → ActionGraph/ERD/Prompt → Execution/Validation → Method Slice/Archive`.

The **root question** need not be supplied by a human. New questions can emerge from execution anomalies, unexplained outcomes, conflicts between goals and constraints, method coverage gaps, changes in the environment, or opportunities to improve the Servo itself. QG-BU adds an input source to this path, rather than replacing the planning, validation, or governance components.

**In scope:** candidate question construction, provenance, preliminary ranking, deduplication, bounded routing, and observation of downstream outcomes.

**Out of scope for the first MVP:** open-ended independent goal setting, unrestricted execution authority, a complete taxonomy of residuals, a dedicated residual-management BU, and recursive self-evolution of the question generator.

## 2. Root-task origins

Let the set of candidate root tasks be:

\[
\mathcal Q_{root}=\mathcal Q_{external}\cup\mathcal Q_{endogenous}.
\]

External questions may come from humans, other agents, organizational requirements, or environmental events. Endogenous questions may be proposed from observed discrepancies, unmet validation criteria, low-confidence decisions, unsuccessful transfers, resource inefficiency, or Servo performance regressions.

This union describes **origins**, not authorization: an internally generated question is not automatically approved for planning or execution.

### 2.1 Illustrative question sources

| Origin | Observation | Candidate root question |
|---|---|---|
| Execution | Schedule violates a travel-time constraint | Can the current scheduling method be repaired without increasing fleet size? |
| Validation | A transfer succeeds on training cases but fails on held-out cases | Which precondition of the transferred operation was violated? |
| Servo retrieval | Search repeatedly returns irrelevant methods | Would a different perspective or granularity improve retrieval? |
| Method archive | Several tasks share a successful state-transition pattern | Can that pattern be abstracted into a reusable method slice? |
| Human | New service requirement | What task structure and actions would satisfy the requirement? |

These examples are deliberately heterogeneous. RP-003 does not require that all observations be converted into a single formal Residual type.

## 3. Relationship to AQSI and existing BUs

AQSI provides a research lineage for autonomous questioning: generating questions from structural gaps, competing perspectives, weak evidence, and uncertainty. In RP-003, QG-BU is an **interface-level integration** of that research, not a claim that AQSI has already supplied a validated production implementation.

- **QG-BU:** proposes and annotates candidate root questions.
- **Servo BU:** may supply evidence, search summaries, capability gaps, and method suggestions; it may also be the subject of a proposed question.
- **Planning BU:** accepts an authorized root task and constructs TaskGraph/PRD, then ActionGraph/ERD/Prompt.
- **Validation/Execution:** provides observations and outcomes that may inspire future questions.
- **Archive/Relay:** preserves question provenance, attempts, results, and reusable method slices.

These are logical responsibilities; RP-003 does not require separate processes, agents, services, or persistent databases for each.

## 4. Minimal question lifecycle

1. **Observe:** receive an event, user request, test result, or method-learning trace.
2. **Propose:** formulate one or more actionable questions with an explicit motivation.
3. **Qualify:** check scope, novelty, feasibility, evidence, risk, and cost.
4. **Route:** accept, defer, merge, reject, or escalate for human review.
5. **Plan:** pass an accepted question to the existing TaskGraph/PRD interface.
6. **Learn:** record whether pursuing the question produced useful, validated outcomes.

The process may be synchronous or asynchronous. The MVP can implement it as a single function with a human approval step.

### 4.1 Minimal candidate-question record

```yaml
question_id: Q-0001
question_text: "Can a changed search perspective improve method retrieval?"
origin: servo_observation
observation_ref: OBS-014
motivation: "Repeated low-relevance results on comparable tasks"
expected_value: "Reduce retrieval waste"
constraints:
  - "Use existing benchmark tasks"
  - "Do not modify production routing"
evidence_refs: [RUN-021, RUN-022]
uncertainties:
  - "Observed effect may be dataset-specific"
proposed_next_step: "Run bounded A/B retrieval experiment"
status: proposed
```

This is an illustrative record, not a finalized cross-BU schema. Fields may be absent when the information is unavailable; missing evidence must not be invented.

## 5. Question selection and governance

Question generation and question selection are distinct operations. A language model can propose many plausible questions; this does not establish their usefulness.

A preliminary priority heuristic may be written as:

\[
Priority(q)=\frac{Value(q)\cdot Relevance(q)\cdot Feasibility(q)}{EstimatedCost(q)+\epsilon}.
\]

This is **not** a calibrated probability, safety guarantee, or validated scoring model. Scores should be interpreted as rough comparative signals, with uncertainty reported. Hard constraints—authorization, safety, data access, resource ceilings, and prohibited actions—must be checked separately rather than traded against high scores.

A minimal governance policy should support:

- **Accept:** route an adequately specified, permitted question into planning.
- **Defer:** retain a question until evidence, budget, or prerequisites improve.
- **Merge:** consolidate duplicates and near-duplicates without losing provenance.
- **Reject:** decline questions that are irrelevant, infeasible, unsupported, or disallowed.
- **Escalate:** request human judgment for ambiguous objectives or consequential actions.

An accepted question authorizes *planning within its scope*, not arbitrary real-world execution.

## 6. Interaction with Residuals and Gaps: intentionally open

Residuals and gaps may be discovered during question generation, planning, Servo search, validation, or runtime. Their representations and ownership are not yet settled. RP-003 therefore treats them as **observations that can be referenced and relayed**, without imposing a centralized Residual BU or a universal ontology.

For the first MVP, a simple observation trace is sufficient:

`Source → Observation → Attempt → Outcome`.

A later experiment may establish whether certain observations deserve specialized handlers, dedicated indexes, or persistent agents. Those decisions should follow empirical patterns rather than precede them.

## 7. Example: a bounded self-improvement question

**Context.** On a small collection of scheduling tasks, Servo repeatedly retrieves methods that share surface vocabulary but violate a capacity constraint.

**Observation.** Several retrieved candidates fail the same feasibility check.

**Candidate question.** “Would constraint-first perspective selection improve retrieval precision for these scheduling tasks?”

**Qualification.** The question is testable with existing examples, requires no external execution, and has a measurable outcome. It is accepted for a bounded experiment.

**TaskGraph/PRD.** Define the comparison, benchmark tasks, constraint checks, budget, and acceptance thresholds.

**ActionGraph/ERD/Prompt.** Run baseline semantic retrieval and constraint-first retrieval with comparable budgets; validate feasibility and log failure modes.

**Outcome and relay.** Archive the comparison. If results are positive and repeatable, propose a Servo routing change for independent validation; otherwise preserve the negative result and conditions.

The question generator does not directly rewrite Servo's live policy.

## 8. MVP implementation sketch

A practical initial implementation needs only:

1. A small collection of observations from the existing RP-003 loop.
2. An LLM prompt or deterministic rule that proposes candidate questions.
3. A lightweight qualification checklist and duplicate check.
4. A human or explicitly authorized gate for routing into planning.
5. A trace linking each accepted question to its eventual outcome.

**Non-goals:** a new orchestration framework, autonomous multi-agent question debates, universal value functions, and unrestricted recursive learning.

### 8.1 Minimal interface

```text
propose_questions(observations, task_context, budget)
  -> candidate_questions[]

qualify_question(candidate, constraints, evidence)
  -> {decision, reasons, missing_information}

submit_root_task(accepted_question)
  -> {task_id, planning_status}

record_question_outcome(question_id, validation_ref, outcome)
  -> archive_reference
```

Implementations should record model/prompt version, source references, and decision rationale when feasible, so later comparisons are reproducible.

## 9. Testable hypotheses and baselines

**H1 — Useful discovery.** Given the same observation history and a fixed exploration budget, QG-assisted selection discovers more *validated, non-duplicate* improvement opportunities than human-only or simple rule-based selection. The null hypothesis is no measurable advantage.

**H2 — Traceability.** Explicit provenance and qualification reduce ungrounded or unactionable root tasks relative to unconstrained LLM question generation.

**H3 — Downstream value.** Questions selected using bounded feasibility and value criteria lead to better validated outcomes per unit cost than random selection from the same candidate pool.

Suggested measurements: validated useful questions per 100 proposals, duplicate rate, unsupported-claim rate, planning acceptance rate, downstream success rate, time/compute cost, and false-positive improvement claims. Evaluation should include held-out tasks and report uncertainty.

## 10. Failure modes and falsification

| Failure mode | Observable signal | Mitigation / test |
|---|---|---|
| Question flooding | Candidate count grows without validated benefit | Budget caps and selection baselines |
| Self-confirming objectives | System proposes only questions it can easily pass | Independent task sets and external criteria |
| Novelty illusion | Rephrased questions counted as discoveries | Deduplication and human review samples |
| Goodhart effects | Proxy score rises while outcomes stagnate | Measure downstream validated utility |
| Scope creep | Candidate task triggers unapproved actions | Separate planning and execution permissions |
| Feedback contamination | Evaluation data reused in question tuning | Hold-out cases and versioned experiments |

A negative experiment is useful evidence. It should update the claims registry, not be hidden or reinterpreted as success.

## 11. Open residuals and future relay

1. Should question qualification remain inside QG-BU, move to Servo, or be a shared service?
2. Which residual types, if any, require dedicated handlers?
3. How can long-horizon questions be compared with cheap short-horizon tasks without a misleading single score?
4. How can the system discover genuinely new goals while retaining human-defined authority boundaries?
5. Under what conditions does self-generated questioning improve method learning rather than merely increase activity?
6. Can question-generation strategies themselves be learned from archived question–outcome trajectories?
7. What evidence would distinguish open-ended capability improvement from benchmark overfitting?

These questions remain open by design. They are not prerequisites for the first RP-003 MVP.

## 12. Relationship to other RP-003 artifacts

- **Main paper:** `../RP-003-Question-Servo-and-Method-Planning.md` — overall architecture and MVP boundary.
- **EXT-002:** Servo self-evolution and governance.
- **EXT-005:** SOS transition retrieval as a possible source of new questions.
- **SPEC-001:** minimum BU interfaces and relay contracts.
- **SPEC-003:** two-stage planning contract receiving an accepted root task.
- **EX-001:** minimum method-learning loop.
- **research/TESTABLE-HYPOTHESES.md:** consolidated hypothesis and baseline registry.
- **research/OPEN-RESIDUALS-AND-RELAY.md:** unresolved ownership and architectural decisions.

## 13. Claims and limits

**Proposed design:** QG-BU can provide a traceable, qualified source of endogenous root tasks to an existing planning loop.

**Supported conceptual relationship:** the design draws on autonomous questioning, active learning, planning, and method-learning ideas; its specific integration is a research proposal.

**Not established:** that adding QG-BU improves task success, that a particular priority score is optimal, or that autonomous question generation by itself implies AGI or ASI.

The long-term direction may include increasingly autonomous discovery and method evolution, but those capabilities require independent evidence and governance.

## 14. Conclusion

Question Generation BU is best introduced first as a **small, observable root-task interface**. It broadens the source of questions without requiring the team to solve residual ownership, full Servo self-evolution, or open-ended autonomy in advance. The engineering discipline is to propose, qualify, route, validate, and learn from questions under bounded budgets and explicit authority.

> **Minimum Viable Structure, Maximum Observable Learning.**

---

**Research note:** This document is an exploratory extension within RP-003, not an assertion of validated autonomous intelligence performance. Contributions, counterexamples, and reproducible experiments are welcome.
