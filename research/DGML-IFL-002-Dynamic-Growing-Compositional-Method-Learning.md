# DGML-IFL-002 — Dynamic, Growing, Compositional, and Iterative Method Learning

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** DGML-IFL-002  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Conceptual architecture and testable research hypotheses; not a validated implementation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Companion:** `DGML-IFL-001-Research-Vision-and-Scope.md`

## Abstract

This paper develops the structural core of **Dynamic, Growing, Compositional, Iterative, and Consolidating Method Learning**. Rather than treating a method as an isolated callable algorithm, it treats problem solving as the controlled evolution of **method choices, method compositions, problem representations, evidence states, and reusable execution paths**. The five dimensions are (1) dynamic method selection, (2) bounded growth and pruning, (3) semantically valid composition, (4) feedback-driven iteration, and (5) evidence-gated consolidation. Together they define a research agenda for learning *how to solve problems*, not only how to execute a predetermined solution procedure.

The central distinction is between a **Method Graph** (possible procedures), a **Calling Path** (what actually happened), a **Method Episode** (the path plus context, evidence, cost, and outcome), and a **Method Pattern** (a candidate transferable policy abstracted from episodes). A lightweight controller can combine LLM-generated hypotheses and method proposals with SI-style localization, scoring, explicit residuals, validation, and persistent memory. The paper specifies interfaces, transition semantics, safeguards, failure modes, evaluation criteria, and a phased implementation strategy. All performance claims remain hypotheses pending controlled experiments.

**Keywords:** method learning; structural intelligence; dynamic localization; method graphs; calling paths; residual intelligence; falsification; compositional reasoning; episodic memory; evidence-gated evolution; LLM–SI collaboration.

---

![Fig-002: Dynamic Growth, Composition and Iteration](../figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

*Conceptual cycle for residual-guided method growth, composition, challenge, branching, pruning, and consolidation.*

---

## 1. The Research Shift: From Individual Methods to a Learning Method System

A library of competent methods is not yet a method-learning system. A library can answer *what operations are available*; an adaptive system must also answer:

- Which operation is appropriate **now**, given the problem, evidence, and available resources?
- Which hidden assumption should be challenged before spending more effort?
- When should a method be parameter-adjusted, suspended, replaced, or composed with another?
- When does a failed path justify a new branch, a revised problem definition, or a new method unit?
- Which experiences deserve to become reusable method patterns, and under what validity boundaries?

This shifts attention from isolated **nodes** to **decisions and transitions along paths**. A successful operation without its context and selection rationale may be impossible to reuse responsibly. Conversely, a failed operation can teach a valuable avoidance rule if its preconditions, observed evidence, and failure mode are preserved.

A useful metaphor is **ingredients → prescriptions → pharmacy → prescribing policy → learning pharmacy**. SI operators such as differential search, localization, scoring, branching, rollback, and control-plane adjustment are ingredients. A problem-specific composition is a prescription. A searchable method repository is a pharmacy. A controller selects and adapts prescriptions. Method learning occurs only when validated experience improves that controller or its method repertoire across subsequent tasks.

**Scope boundary:** This paper proposes a lightweight, experimentally tractable architecture, not a complete autonomous general-intelligence system. It does not claim that dynamic method evolution necessarily outperforms well-engineered fixed workflows.

## 2. Definitions and Structural Objects

### 2.1 Problem, state, evidence, and residual

Let a problem instance at step $t$ be represented by

$$
X_t=(P_t,S_t,G_t,C_t,E_t,R_t,B_t),
$$

where:

- $P_t$: problem representation, including current scope and decomposition;
- $S_t$: operational state and intermediate artifacts;
- $G_t$: objectives and decision criteria;
- $C_t$: constraints, permissions, and safety boundaries;
- $E_t$: evidence with provenance, timestamp, and verification status;
- $R_t$: residuals—unexplained errors, unmet requirements, contradictions, or important unknowns;
- $B_t$: remaining time, compute, tool, and human-attention budget.

The problem representation may itself change. This matters: sometimes the next useful action is not to improve an answer to $P_t$, but to discover that $P_t$ was formulated incorrectly.

### 2.2 Method Unit

A **Method Unit** is a conditionally applicable, versioned operation or policy:

$$
\mu=(id,version,preconditions,I,O,policy,feedback,cost,limits,evidenceRule).
$$

It specifies applicability, input/output schemas, action policy, feedback interpretation, expected cost, stopping conditions, and evidence requirements. Examples include:

- `LocalizeResidual`: identify a decision-relevant unresolved gap;
- `GenerateHypotheses`: propose bounded, mutually distinguishable candidates;
- `FindCounterexample`: propose a falsifying instance or discriminating test;
- `ValidateEvidence`: verify a claim using an appropriate independent mechanism;
- `ScoreAndSelect`: prioritize next actions under constraints;
- `BranchOrRollback`: change direction without erasing provenance.

LLM text generation can implement parts of these operations, but its output is **a proposal**, not automatically verified evidence.

### 2.3 Method Graph, Calling Path, Episode, and Pattern

| Object | Meaning | Mutability | Learning relevance |
|---|---|---|---|
| **Method Library** | Available versioned Method Units | Curated and versioned | Supplies reusable components |
| **Method Graph** | Permitted compositions, choices, and dependencies | Evolves through controlled proposals | Represents available strategies |
| **Calling Path** | Actual ordered decisions, branches, and executions | Append-only history | Preserves how a result arose |
| **Method Episode** | Calling Path + context + evidence + costs + outcomes | Immutable after finalization; append corrections | Primary learning record |
| **Method Pattern** | Generalized conditional policy extracted from episodes | Versioned candidate → validated | Candidate transferable knowledge |
| **Method Selector** | Policy choosing the next operation | May evolve after evaluation | Central target of method learning |

**Important:** A graph of possible actions is not the same as the path that was taken. A path log is not automatically a learned method. A repeated pattern is not automatically causal or transferable.

## 3. Five Coupled Dimensions of Method Learning

### 3.1 Dynamic — adapt the method to the evolving situation

Dynamic selection means choosing or modifying the next method based on the current state, not replaying a fixed script. The controller may:

1. select a different method when evidence changes;
2. change the depth, breadth, or precision of localization;
3. switch from language-based critique to executable tests;
4. suspend low-value branches and revisit them if new evidence appears;
5. terminate when expected incremental value falls below cost.

A dynamic policy is **not** merely a workflow with many `if` statements. The research question is whether experience produces *measurably better future choices* under comparable conditions.

**Example:** During an ERD review, an initial schema question concerns one-to-one payment relationships. A discovered partial-refund requirement changes the appropriate next operation from entity naming to transaction-state modeling. A controller that recognizes this change and re-localizes the design issue exhibits dynamic selection.

### 3.2 Growing — generate new possibilities, but also prune and compress

Growth includes new hypotheses, missing variables, perspectives, branches, compositions, and occasionally new Method Units. Without governance, growth creates an ever-larger search tree and escalating cost.

Every growth operation should therefore carry:

- a **trigger**: which residual justifies expansion;
- a **novelty claim**: what is not covered by existing branches;
- a **test plan**: how the new branch can be distinguished from alternatives;
- a **resource cap**: how much exploration is permitted;
- a **merge/prune rule**: when to eliminate or consolidate branches.

The objective is **useful structural growth**, not maximal node count. Pruning must preserve evidence and rejected-path rationale so that an invalidated branch is not silently resurrected later.

**Failure mode:** The system generates fifty plausible hypotheses but cannot prioritize or test them. This is combinatorial proliferation, not improved intelligence.

### 3.3 Compositional — make methods interoperable and context-sensitive

A useful method often consists of several operators working together:

`Residual Detection → Hypothesis Generation → Counterexample Search → Verification → Re-localization`.

Composition is valid only if the outputs, preconditions, evidence semantics, and constraints of the components are compatible. Two methods that work separately may fail when combined: for example, a probabilistic critique score cannot be treated as a proof of falsification; a tool result from a later date cannot be used as evidence for an earlier historical decision.

The system should record composition as a first-class object:

$$
\kappa=(\mu_1,\ldots,\mu_k,bindings,guards,termination,version).
$$

`bindings` specify data flow; `guards` specify when transitions are permitted; `termination` specifies when the composition should stop. Composition may be sequential, conditional, parallel, or hierarchical, but the first implementation should favor simple sequential/conditional patterns.

**Key hypothesis:** Explicit compatibility contracts and evidence provenance improve the reliability of LLM-suggested method combinations. This requires testing rather than assumption.

### 3.4 Iterative — learn from feedback, not repetition alone

An iteration is meaningful when observations update the next decision. Let $a_t$ be a chosen method action and $o_{t+1}$ its observed result:

$$
(X_{t+1},H_{t+1})=U(X_t,H_t,a_t,o_{t+1}),
$$

where $H_t$ is the append-only path history and $U$ is a constrained update rule.

A productive iteration should answer:

- What changed in the evidence state?
- Which hypothesis was strengthened, weakened, falsified, or left unresolved?
- Did the residual shrink, split, move, or reveal a mis-specified problem?
- Why is the next operation preferable to repeating the previous one?

Repeated prompting with paraphrased questions is not sufficient. The loop needs **state change, provenance, and a measurable decision consequence**.

### 3.5 Consolidating — convert validated experience into transferable method assets

Consolidation is the fifth dimension and a critical guard against mistaking exploration for learning. It involves:

1. finalizing a Method Episode;
2. identifying which decision transitions were useful;
3. abstracting a conditional Method Pattern;
4. specifying its applicability and failure boundaries;
5. validating it on held-out tasks or independent episodes;
6. versioning and publishing the pattern for future retrieval or relay.

A single impressive episode may inspire a candidate pattern, but should not be treated as established transferable knowledge. Negative episodes are equally important: they can teach when **not** to use a method.

**Consolidation rule:** `proposed → tested → validated-within-scope → transferable-candidate`; promotion requires recorded evidence, and subsequent failures can demote or narrow a pattern.

## 4. A Minimal Evolving Method System

### 4.1 Three interacting loops

The conceptual architecture has three loops, but only the first two are needed for the initial playground.

**Loop A — Problem-Solving Loop:** choose and execute methods to advance the current task.

**Loop B — Method-Learning Loop:** compare episodes, propose improvements to method selection or composition, and test those improvements on new tasks.

**Loop C — Governance/Evolution Loop (deferred):** revise control policies, scoring criteria, and structural interfaces under separate authorization and validation.

Separating these loops reduces the risk that a system improves its own score merely by changing the score definition.

### 4.2 Reference transition

A candidate next action is selected by a policy:

$$
a_t=\pi(X_t,\mathcal{M}_t,\mathcal{K}_t),
$$

where $\mathcal{M}_t$ is the current method library/graph and $\mathcal{K}_t$ is validated method memory. Execution produces an observation, which is validated and used to update the state and path log. A separate learning process may propose changes:

$$
(\mathcal{M}_{t+1},\pi_{t+1})
=\mathrm{PromoteIfValidated}(\mathcal{M}_t,\pi_t,\Delta_t).
$$

`PromoteIfValidated` is intentionally not an automatic acceptance function: proposed changes may be rejected, rolled back, or held for more testing.

### 4.3 Minimal pseudocode

```python
while budget_remaining() and not stopping_condition(state):
    residual = localize_decision_relevant_residual(state)
    candidates = propose_bounded_actions(residual, method_library, memory)
    action = rank_by_expected_value_cost_and_testability(candidates, state)
    observation = execute_with_permissions(action)
    evidence = validate_and_label(observation)
    state = update_problem_and_evidence_state(state, action, evidence)
    episode_log.append(state, action, evidence)

finalize_immutable_episode(episode_log)
propose_method_patterns_from_episodes()
# Separate evaluation gate; no automatic promotion from a single run.
evaluate_candidates_on_held_out_tasks_before_promotion()
```

The implementation can initially use a single LLM, a small library of 3–5 methods, JSON/SQLite records, and a deterministic controller. A vector database, autonomous source-code rewriting, or distributed multi-agent runtime is not required.

## 5. RIFL as the First Practical Method Composition

**Residual-Driven Iterative Falsification and Localization (RIFL)** is a concrete composition for the first experimental stage:

1. **Scope:** record objectives, constraints, current model, and known evidence.
2. **Residual:** identify the highest-consequence unresolved gap.
3. **Hypothesis:** state a claim with explicit assumptions and testable implications.
4. **Challenge:** generate a counterexample candidate or discriminating question.
5. **Validate:** obtain logic, computation, tool evidence, experiment, or domain review.
6. **Update:** reject, narrow, retain, or mark the hypothesis unresolved.
7. **Re-localize:** decide whether to deepen, branch, redefine the problem, or stop.
8. **Record:** preserve the full Calling Path and evidence status.

A useful meeting micro-protocol is:

**One Residual → One Critical Question → One Evidence Update → One Re-localization.**

This is a focus heuristic, not a universal limit: some tests require batches of related questions or parallel evidence collection.

### 5.1 Distinguish challenge from falsification

Evidence states should include at least:

- `proposed_counterexample` — plausible but unverified;
- `verified_counterexample` — contradicts the claim under explicit conditions;
- `unresolved_challenge` — evidence insufficient or disputed;
- `supporting_evidence` — supports but does not prove a general claim;
- `invalid_test` — faulty procedure, leakage, or violated assumptions.

For statistical hypotheses, update uncertainty or confidence rather than forcing binary true/false. A counterexample to a universal statement can be decisive; a single poor financial return generally cannot falsify a probabilistic forecasting model.

### 5.2 Learning which question to ask next

A candidate question may be prioritized by estimated decision impact, uncertainty reduction, testability, and cost. For example, a heuristic is:

$$
Q(a)=\frac{\widehat{\Delta V}_{\mathrm{validated}}(a)}{\widehat{C}(a)+\varepsilon},
$$

where estimates must be calibrated against actual outcomes. The controller should learn whether a question exposed a decisive missing requirement, avoided a costly false path, or merely produced another attractive explanation.

**The deeper learning target is the selection policy for the next question**, not simply the ability to generate many questions.

## 6. Method Graphs, Calling Paths, and Path Memory

### 6.1 Why a graph rather than only a tree?

Method search naturally branches, but real method compositions also rejoin, reuse components, and depend on shared evidence. A graph can represent these relationships. An append-only episode history should preserve causal order and references to graph versions, even if the active graph is later changed.

The distinction prevents two common mistakes:

- editing the current method graph and thereby erasing how an earlier result was obtained;
- copying a successful path without the state and evidence that made its choices appropriate.

### 6.2 Minimal episode schema

```json
{
  "episode_id": "example-001",
  "task_family": "engineering_design_review",
  "scope": {"goal": "validate payment relationships", "constraints": []},
  "method_graph_version": "0.1.0",
  "steps": [
    {
      "step": 1,
      "residual": "unknown partial-payment requirement",
      "hypothesis": "one order has exactly one payment",
      "action": "ask_discriminating_question",
      "question": "Must partial payments and retries be supported?",
      "evidence_status": "unresolved_challenge",
      "decision": "request product-owner confirmation"
    }
  ],
  "outcome": "pending_external_validation",
  "method_pattern_status": "not_promoted"
}
```

This is an illustrative record, not a claim of completed validation. Production records should add timestamps, provenance, tool/model versions, costs, permissions, and a way to attach corrections without rewriting historical observations.

### 6.3 Episode → Pattern → Transfer

An episode may suggest a rule such as: *When a one-to-one entity relationship is assumed but retries, partial completion, or reversal are possible, challenge cardinality before schema finalization.*

That is a **candidate pattern**. To claim method learning, test whether retrieving this pattern improves later, unseen design reviews relative to matched no-memory and fixed-workflow baselines. Record both positive and negative transfer.

## 7. Recursive and Multi-Scale Method Learning: A Bounded Extension

A method system may contain sub-method systems, much like cells, organs, and larger coordinated structures. The same abstract interface can recur at multiple scales:

$$
\mathrm{MethodSystem}(State,Goal,Evidence,Policy,Budget)
\rightarrow (Result,Trace,Residual).
$$

At a local scale, a sub-method asks one discriminating question. At a higher scale, a controller chooses whether to continue questioning, run a simulation, or change the research objective. At a collective scale, validated patterns may be shared among agents or research groups.

This is an architectural possibility, **not** a justification for unlimited recursion. Each level needs explicit ownership, resource budgets, termination rules, and a contract for propagating evidence and residuals upward. Deep recursive systems and multi-agent Relay are deliberately deferred beyond the initial prototype.

## 8. Dynamic Control Planes and Scoring Trees

Existing SI ideas suggest that control planes and scoring trees might themselves evolve. This raises a second-order problem: **who evaluates the evaluator?**

A safe experimental design separates:

- **Execution plane:** chooses and runs methods under current rules;
- **Evaluation plane:** assesses results using frozen, externally specified metrics;
- **Evolution proposal plane:** suggests changes to methods, selectors, or scores;
- **Promotion gate:** accepts changes only after independent evaluation.

A scoring rule should not be modified mid-test to retroactively declare success. Evaluation datasets, acceptance criteria, and audit logs should be protected from the component being evaluated. Changes must be versioned and reversible.

The long-term research opportunity is adaptive control; the short-term requirement is **conformance before runtime autonomy**.

## 9. Three Representative Problem Families

### 9.1 PRD / ERD engineering meetings — bounded question localization

**Task:** Find decision-critical ambiguities in a proposed requirements or data model.

**Method composition:** scope → residual → challenge → stakeholder/test evidence → update → stop.

**Measurable outcomes:** time to identify seeded defects; severity-weighted defect recall; irrelevant-question rate; participant effort; decision quality; number of unsupported claims. Compare against unconstrained LLM review and a fixed checklist.

**Expected failure mode:** The system asks sophisticated but irrelevant questions, or treats an LLM-suggested requirement as a confirmed business fact.

### 9.2 Card Counting → Pattern Counting — method discovery by residuals

**Task:** Examine whether a coarse count representation omits predictive information that a richer pattern representation can use.

**Method composition:** baseline assumption → candidate missing structure → counterexample/test → simulation → representation update.

**Measurable outcomes:** held-out predictive value, complexity-adjusted benefit, calibration, simulation variance, and stability across independently generated sequences. The example is a research illustration, not an established advantage of any specific counting scheme.

**Expected failure mode:** Adding patterns increases apparent in-sample fit but no robust out-of-sample gain.

### 9.3 Investment-model falsification — local knowledge versus global advantage

**Task:** Evaluate whether repeated, evidence-grounded challenges improve a forecasting or decision model.

**Method composition:** baseline model → identify failure regime → formulate challenge → time-valid test → revise → walk-forward evaluation.

**Measurable outcomes:** out-of-sample calibration, risk-adjusted returns net of costs (where relevant), drawdown, turnover, stability across regimes, and multiple-testing-adjusted significance. Strict point-in-time data and realistic transaction assumptions are essential.

**Expected failure mode:** A model becomes increasingly persuasive at explaining historical exceptions while its prospective performance deteriorates. High confidence in local financial facts does not guarantee a tradable informational edge.

## 10. Validation: What Would Count as Genuine Method Learning?

The central empirical claim is **not** that more iterative reasoning improves a single answer. It is that preserved, validated method experience improves *future* method selection or composition on appropriately separated tasks.

### 10.1 Baselines

- **B0 — Fixed workflow:** a predefined method sequence with no adaptive branching.
- **B1 — LLM only:** one-pass or open-ended LLM analysis without structured path memory.
- **B2 — LLM + iterative RIFL:** bounded critique/localization, no cross-task method memory.
- **B3 — LLM + RIFL + episode memory:** retrieved prior episodes, but no pattern promotion.
- **B4 — LLM + RIFL + validated method patterns:** memory with explicit transfer and promotion gates.

Keep model versions, tools, task information, human input, token/compute budgets, and evaluation criteria as comparable as practical. Report any unavoidable differences.

### 10.2 Metrics

| Dimension | Suggested observable |
|---|---|
| Problem-solving value | Correct decisions, defect discovery, task success, severity-weighted impact |
| Localization efficiency | Useful questions per unit cost, time to decisive evidence |
| Evidence integrity | Verified vs. merely proposed challenges, provenance coverage |
| Dynamic adaptation | Benefit of switching/branching relative to fixed policy |
| Composition quality | Interface violations, redundant steps, task success after composition |
| Learning | Performance on unseen tasks after exposure to previous episodes |
| Transfer | Gains across task families; negative-transfer incidence |
| Governance | Rollback success, reproducibility, budget compliance |

### 10.3 Falsifiable hypotheses

**H1.** Bounded RIFL identifies decision-critical issues more efficiently than an unconstrained LLM review under matched budgets.

**H2.** Explicit episode memory improves subsequent method selection beyond additional context length alone.

**H3.** Validated method patterns yield measurable transfer gains on held-out task families relative to raw episode retrieval.

**H4.** Controlled method growth and pruning outperform unrestricted branching on cost-adjusted task success.

**H5.** Evidence-gated promotion reduces false-confidence failures compared with unverified LLM self-critique.

Null or negative results are scientifically useful: they narrow the conditions under which explicit method learning is worth its overhead.

## 11. Threats to Validity and Design Safeguards

1. **Explanation is not introspection.** LLM-generated reasoning paths are observable artifacts, not proven descriptions of internal neural computation.
2. **Plausibility is not evidence.** Counterexamples require verification appropriate to the claim.
3. **Local correctness does not imply global advantage.** Interactions, conflicting assumptions, distribution shifts, and costs can overwhelm local gains.
4. **More branches do not imply more intelligence.** Penalize redundant exploration and measure net value.
5. **Retrospective fitting can mimic learning.** Use held-out tasks, prospective evaluation where feasible, and frozen acceptance metrics.
6. **Memory can contaminate evaluation.** Separate training/development episodes from test tasks and log retrieval access.
7. **Scoring can be gamed.** Keep independent evaluation and method-evolution permissions distinct.
8. **Over-falsification can stall decisions.** Include explicit stopping, escalation, and constructive-generation actions.
9. **Transfer has boundaries.** Store assumptions, task-family constraints, and failure cases with each pattern.
10. **Sensitive or proprietary data need governance.** Avoid uncontrolled sharing of meeting content, financial data, or confidential designs through collective Relay.

## 12. Minimal Engineering Roadmap

### Phase 0 — Specification and benchmark preparation

Define five Method Units, episode schema, evidence labels, budget limits, and a small set of scored PRD/ERD review tasks with seeded defects and independent answer keys.

### Phase 1 — Single-session RIFL playground

Implement one LLM plus a deterministic controller. Run bounded questioning, evidence updates, branch/stop decisions, and append-only episode logging. **No autonomous source-code modification.**

### Phase 2 — Cross-session method memory

Retrieve previous episodes, extract candidate patterns, and test whether they improve unseen tasks compared with no-memory and raw-memory controls.

### Phase 3 — Bounded method graph evolution

Permit proposed composition and branching changes with frozen validation, rollback, and versioned promotion. Measure added benefit against complexity.

### Phase 4 — Optional multi-scale and service Relay

Only after validated benefits, explore nested controllers, cross-agent sharing, and a possible **Residual Intelligence Service Layer (RISL)**. Service packaging is an extension hypothesis, not a requirement for the initial research kernel.

## 13. Relations to the SI Research Program

DGML-IFL is intended as a **Relay Piece**, not a replacement for prior Structural Intelligence research:

- **MTE / method-learning investigations:** supply the broader problem of learning and transferring methods.
- **SIF:** provides a conceptual home for composing localization, scoring, control, and evolution functions.
- **UCPSF:** informs explicit control and scoring governance.
- **CDE / D-BTP:** inform state-dependent branching, delta updates, rollback, and search-space evolution.
- **AQSI:** informs autonomous generation and prioritization of discriminating questions.
- **WE-SIO / OCSRE:** suggest object-centric representations and structured evidence interfaces.
- **UIERU / ISGFTR:** motivate future validated method sharing, spillover, and collective Relay.

These are conceptual research connections. Compatibility and empirical benefit remain to be established by concrete interfaces and experiments.

## 14. Open Questions for Relay

1. What is the smallest observable change that qualifies as *learning a method*, rather than remembering a task answer?
2. How should a system measure the value of a question when ground truth is delayed or unavailable?
3. When should localization deepen, broaden, branch, or change the problem definition itself?
4. How can negative episodes be reused without turning the system excessively conservative?
5. What is the minimum interface contract for reliable method composition across task families?
6. How should a Method Pattern be promoted, demoted, versioned, and retired?
7. Can a small, auditable episode memory outperform long unstructured conversation history?
8. Which changes to the control plane are safe to learn online, and which require offline evaluation?
9. When does recursive method learning provide genuine benefit rather than overhead?
10. What evidence would justify a reusable Residual Intelligence Service Layer rather than a prompt template?

## 15. Claims, Non-Claims, and Next Documents

### Claims made by this paper

- Method learning can be **operationally defined** in terms of changing selection/composition policies, explicit evidence, and measured cross-task performance.
- A small, modular architecture is **sufficient to test** core hypotheses without implementing a large autonomous framework.
- Method Graphs, Calling Paths, Episodes, and Patterns are **usefully distinct** design objects.
- RIFL is a **plausible experimental composition** for question-driven localization and evidence-grounded revision.

### Claims not made

- That LLMs contain a separately identifiable internal method-learning module.
- That RIFL or DGML-IFL has already been implemented and shown to outperform baselines.
- That a plausible counterexample is a verified falsification.
- That locally correct investment reasoning produces a persistent trading advantage.
- That unrestricted growth, self-modifying control planes, or multi-agent recursion are necessary for the first release.

### Relay to subsequent documents

- **DGML-IFL-003:** LLM–SI implicit/explicit method intelligence and division of labor.
- **DGML-IFL-004:** RIFL as a formalized falsification/localization loop.
- **DGML-IFL-005:** Method Episodes, Calling Paths, memory, and pattern extraction.
- **DGML-IFL-006:** minimal engineering implementation and validation roadmap.
- **SPEC-001/002/003:** executable contracts for the kernel, RIFL protocol, and episode validation.
- **EXT-001–005:** evolving control planes, growing method graphs, recursive Relay, autonomous questioning, and residual-intelligence services.

---

## Conclusion

The central transition proposed here is from **possessing useful methods** to **learning how, when, and why to use and revise them**. Dynamic selection supplies responsiveness; growth supplies new possibilities; composition supplies richer capabilities; iteration supplies feedback; consolidation supplies durable, testable transfer. None is sufficient by itself.

The practical research center is the **Calling Path / Method Episode**: a trace of choices, evidence, failed branches, successful transitions, and validity boundaries. An LLM may contribute rich candidate questions and method combinations; SI-style control, localization, validation, and memory may make those contributions explicit and reusable. Whether this produces genuine method learning is an empirical question. DGML-IFL proposes to answer it first with a small, bounded, auditable experimental system, then expand only when the evidence warrants it.

**Research principle:** *Grow methods only when a residual justifies growth; preserve paths only with evidence; promote patterns only after validation; relay capabilities only with their applicability boundaries.*
