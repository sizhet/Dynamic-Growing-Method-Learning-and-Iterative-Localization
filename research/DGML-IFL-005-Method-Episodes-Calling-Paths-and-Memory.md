# DGML-IFL-005 — Method Episodes, Calling Paths, and Memory

**Research series:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** DGML-IFL-005  
**Version:** v0.1.0 — Research Relay Piece  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**Status:** Proposed architecture, contracts, and testable hypotheses; not a validated implementation  
**License:** Apache-2.0  
**Companions:** `DGML-IFL-001-Research-Vision-and-Scope.md`, `DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md`, `DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md`, `DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md`

## Abstract

Method learning requires more than a repository of reusable algorithms or a transcript of successful answers. The potentially learnable object is the **conditional path of method decisions**: what the solver knew, what residual it localized, which alternatives it considered, why it selected a question or operation, what evidence was obtained, how its problem and method structures changed, and whether the result survived independent validation. This paper defines four distinct artifacts: the **Method Graph**, which represents available and permissible operations; the **Calling Path**, which records the operations and decisions actually traversed; the **Method Episode**, which enriches a path with context, evidence, cost, alternatives, outcomes, and provenance; and the **Method Pattern**, which is a cautiously generalized, testable policy for future tasks. We propose a minimal event-sourced episode ledger, evidence-gated pattern promotion, context-aware retrieval, rollback and replay semantics, and explicit rules for failure learning, branch accounting, and cross-task relay. The design is intended to support a lightweight LLM–Structural Intelligence (SI) playground, especially Residual-Driven Iterative Falsification and Localization (RIFL), without requiring continual parameter updates, unrestricted autonomous self-modification, or a large agent platform. Claims of improved transfer, efficiency, or decision quality are hypotheses to be tested against matched baselines.

**Keywords:** method learning; calling path; method episode; method graph; episodic memory; method pattern; residual localization; falsification; event sourcing; evidence provenance; transfer learning; collective relay; LLM–SI collaboration.

---

![Fig-005: Method Graph and Calling Path](../figures/Fig-005-Method-Graph-and-Calling-Path.png)

*Distinction between a growing method graph, a traversed Calling Path, a recorded Method Episode, and a candidate reusable Method Pattern.*

---

## 1. The Central Research Shift: Learn the Path, Not Merely the Node

A method library can store a valuable node—such as *score candidates*, *generate branches*, *construct a counterexample*, *perform a what-if test*, or *roll back*. It usually does not store the conditions under which that node should be chosen, how it should be composed with others, or when its use should be abandoned. These conditional decisions are often the difference between a useful method and a mechanically executed routine.

Consider two engineering reviews that both call a `counterexample_search` operator. In the first, a verified counterexample exposes an invalid universal assumption and forces a schema redesign. In the second, a plausible-sounding objection is unsupported and consumes meeting time. The operator name is identical. The **paths, evidence states, decision consequences, and learning value** are not.

The research proposition of DGML-IFL-005 is therefore:

> A reusable method-learning memory should preserve **why and when an operation was chosen, what happened after it, and under which conditions that experience is informative**—not merely the operation or its final answer.

This is a proposed design principle, not proof that path memory always outperforms simpler task memories. Its value must be established through controlled experiments.

### 1.1 What counts as learning?

Three activities must be distinguished:

1. **Logging:** retaining a trace of past actions and outcomes.
2. **Retrieval and reuse:** using prior traces to guide a new decision.
3. **Method learning:** demonstrating that validated experience improves method selection, adaptation, composition, or transfer on tasks not used to construct the memory.

Logging alone is not learning. Replaying a successful sequence without checking its preconditions is not necessarily learning. A claim of learning requires an observable change in future behavior and evidence that the change is beneficial under a defined evaluation.

### 1.2 Research questions

- Which parts of a calling path are necessary to reproduce or explain a method decision?
- Can a system distinguish a transferable decision rule from a task-specific coincidence?
- How can unsuccessful paths become useful avoidance or diagnostic patterns?
- When should a path be compressed, branched, invalidated, or forgotten?
- Can explicit episode memory improve RIFL question selection and cross-task performance beyond merely giving the LLM a longer conversation history?

---

## 2. Four Structural Objects and Their Boundaries

The following objects are related but must not be conflated.

### 2.1 Method Unit: the executable ingredient

A **Method Unit** defines a bounded operation and its contract:

$$
U=(\mathrm{id},\mathrm{preconditions},\mathrm{input},\mathrm{operation},\mathrm{output},\mathrm{cost},\mathrm{evidence\_requirements}).
$$

Examples include `localize_residual`, `generate_hypotheses`, `propose_discriminating_test`, `validate_counterexample`, `score_next_question`, `branch`, `rollback`, and `summarize_episode`. A Method Unit can be deterministic software, an LLM prompt contract, a human review step, or an external measurement. Its outputs must carry provenance and uncertainty appropriate to their source.

### 2.2 Method Graph: possible method organization

A **Method Graph** is a versioned representation of possible units, dependencies, transitions, branch conditions, and composition constraints:

$$
G^M_v=(V^M_v,E^M_v,\Gamma_v),
$$

where $\Gamma_v$ contains compatibility and governance rules. The graph describes *what could be done*, not what actually happened. It may be a DAG for a particular workflow, but a reusable method graph may include loops, guarded recursion, and revisitable units. Graph versioning is necessary because a later method definition must not silently rewrite the meaning of an earlier trace.

### 2.3 Calling Path: what actually happened

A **Calling Path** is an ordered, causally linked sequence of executed decisions and operations:

$$
\pi=(e_0,e_1,\ldots,e_n), \quad e_i\rightarrow e_{i+1},
$$

where each event records its parent, graph version, state reference, operation, and result. The representation must allow branches and joins. A linear path is a convenient view of one traversal; the complete exploration history may be a **provenance DAG** containing rejected alternatives, concurrent tests, and rollback links.

The path should capture *observable* decisions and actions. It must not be presented as a faithful extraction of an LLM's hidden internal reasoning. An LLM-generated rationale is a stated explanation or hypothesis about the choice, not privileged access to internal computation.

### 2.4 Method Episode: path plus situated evidence

A **Method Episode** adds the problem context, evidence, evaluation, cost, and outcome required to interpret the calling path:

$$
\mathcal{E}=(P,S,G,C,\pi,\mathcal{A},\mathcal{V},R,\Delta,K,O,\rho),
$$

where:

- $P$: problem definition and scope;
- $S$: relevant initial and intermediate states;
- $G$: goal and success criteria;
- $C$: constraints, including time and resource budgets;
- $\pi$: observed calling path;
- $\mathcal{A}$: alternatives considered, rejected, or deferred;
- $\mathcal{V}$: evidence items and validation status;
- $R$: residuals, including unresolved residuals;
- $\Delta$: state, hypothesis, localization, or method changes;
- $K$: resource and investigation costs;
- $O$: outcome and measured consequences;
- $\rho$: provenance, version, and reproducibility references.

An episode is a record of a **situated attempt**. A failed or inconclusive episode can be valuable if its failure conditions and evidence are faithfully recorded.

### 2.5 Method Pattern: a candidate transferable policy

A **Method Pattern** abstracts from one or more episodes:

$$
\mathcal{P}=(\mathrm{context},\mathrm{trigger},\mathrm{decision\_rule},\mathrm{expected\_effect},\mathrm{boundary},\mathrm{evidence},\mathrm{version}).
$$

For example:

> When a data-model decision assumes a one-to-one relationship, first test whether retries, partial completion, or reversal require multiple related events; if so, reopen cardinality before elaborating the schema.

This is a candidate policy, not a universally correct rule. It needs declared applicability conditions, negative cases, and independent evaluation before promotion into trusted memory.

### 2.6 A compact comparison

| Artifact | Primary question | Can change during execution? | Evidence needed for reuse? |
|---|---|---|---|
| Method Unit | What operation is available? | Versioned revisions | Interface and operational conformance |
| Method Graph | What transitions and compositions are possible? | Yes, with versioning | Compatibility and safety checks |
| Calling Path | What did the solver actually do? | Append-only history | Provenance and causal links |
| Method Episode | What happened, why was it attempted, and with what outcome? | Append events; finalize evaluation | Evidence status and outcome validity |
| Method Pattern | Under what conditions should a similar path be used? | Versioned, retractable | Independent transfer validation |

---

## 3. A Path Is a Decision History, Not a Transcript Dump

A conversation transcript is often too verbose, too weakly structured, and too ambiguous for method learning. Conversely, a bare list of tool calls discards decision context. The target is a **minimal sufficient decision trace**, subject to empirical revision.

A useful event record should answer:

1. What was the current **decision state**?
2. What residual or uncertainty made an action relevant?
3. What candidate actions were available, and which were considered?
4. Which action was selected, under what explicit criterion?
5. What observation or evidence followed?
6. Did the action change the problem, localization, method, or stopping decision?
7. Which assumptions remained unresolved?

We do **not** require recording hidden chain-of-thought or speculative internal reasoning. Structured, externally observable rationales, test specifications, evidence identifiers, and decision outcomes are sufficient for the initial playground.

### 3.1 Decision state

A compact state at time $t$ is:

$$
X_t=(P_t,S_t,M_t,R_t,E_t,H_t,B_t),
$$

where $P$ is problem representation, $S$ task state, $M$ active method graph and policy, $R$ residual set, $E$ evidence, $H$ recorded history, and $B$ remaining budget. The state is a conceptual contract, not a mandate to store all content in every event. Events may refer to immutable snapshots by identifier or content hash.

### 3.2 Branching and rejected alternatives

A path memory that stores only the winning branch is subject to survivorship bias. At minimum, the episode should preserve the **existence, reason, and evidence status** of consequential rejected branches. It need not store every low-value candidate in full. A configurable retention rule can preserve top alternatives and aggregate discarded candidates by category.

### 3.3 Rollback without erasing history

A rollback changes the **active state**, not the historical fact that an action was attempted. Therefore, rollback is a new event with a target state reference and an explanation. Deleting the failed path would remove precisely the evidence from which the system might learn an avoidance pattern.

### 3.4 Repeated loops and termination

A method graph may revisit the same unit; the calling path must record the visit count, changed state, and reason for re-entry. The controller should enforce a budget, a maximum no-progress streak, and a stop or escalation policy. Cyclic execution with no new evidence is not method learning.

---

## 4. The Episode Lifecycle

A lightweight lifecycle separates observation from promotion:

**OPEN → EXECUTING → EVIDENCE_PENDING → EVALUATED → ARCHIVED**

Additional terminal labels may include `ABORTED`, `BUDGET_EXHAUSTED`, or `INVALIDATED`. `EVALUATED` does not imply success. Evidence may arrive later; a later correction must be appended with provenance rather than silently overwriting the old evaluation.

### 4.1 Open

Freeze the task identifier, scope, acceptance criteria, baseline method, evidence cutoff, graph version, and evaluation budget. These fields prevent retrospective goal changes from masquerading as success.

### 4.2 Execute

Append decision and operation events. Each event references its parent(s), input state, selected method unit, available alternatives when relevant, and output artifacts.

### 4.3 Validate

Attach evidence and distinguish proposed observations from independently verified results. A counterexample that is plausible but untested cannot automatically eliminate a hypothesis. Statistical evidence should retain sample design, uncertainty, and any multiple-testing concerns.

### 4.4 Evaluate

Measure task outcome **and** method-process outcome separately. A correct final answer may arise from an inefficient or lucky path; a failed final answer may still yield a valuable generalizable diagnostic pattern.

### 4.5 Consolidate

Extract candidate patterns from eligible episodes, compare them with existing patterns, run boundary checks, and promote only after specified validation gates. Preserve the original episode even when a compressed pattern is created.

### 4.6 Relay

Package the promoted pattern with scope, evidence, limitations, version, and reproducibility artifacts. A relay recipient must be able to decide whether the pattern applies to its own context, not merely trust a success label.

---

## 5. A Minimal Event-Sourced Memory Contract

For the first implementation, **JSONL files plus SQLite** are sufficient. A graph database, vector database, distributed ledger, or autonomous multi-agent infrastructure is not required.

### 5.1 Canonical event fields

| Field | Purpose |
|---|---|
| `event_id`, `episode_id`, `parent_event_ids` | Identity and causal linkage |
| `timestamp`, `sequence` | Ordering; timestamps alone do not define causality |
| `problem_id`, `scope_version` | Task and scope anchoring |
| `method_graph_version`, `method_unit_id` | Executable semantics |
| `event_type` | Question, branch, test, evidence, revision, rollback, stop, etc. |
| `state_before_ref`, `state_after_ref` | Reproducible state references |
| `residual_ids`, `hypothesis_ids` | Why this event occurred |
| `selected_action`, `alternatives_ref` | Decision and candidate set |
| `evidence_refs`, `evidence_status` | Supporting or contradicting material |
| `observed_result`, `decision_impact` | Outcome and effect on localization |
| `cost`, `actor`, `tool_version` | Resource and provenance accounting |
| `confidence`, `confidence_basis` | Calibrated estimate if available; otherwise explicitly uncalibrated |
| `validation_status`, `leftovers` | Evidence gate and unresolved issues |

### 5.2 Illustrative JSONL event

```json
{
  "event_id": "evt-0007",
  "episode_id": "ep-erd-001",
  "parent_event_ids": ["evt-0006"],
  "sequence": 7,
  "event_type": "question_selected",
  "problem_id": "order-payment-erd",
  "scope_version": "scope-v1",
  "method_graph_version": "rifl-v0.1",
  "method_unit_id": "propose_discriminating_question",
  "residual_ids": ["res-cardinality-01"],
  "hypothesis_ids": ["hyp-one-order-one-payment"],
  "selected_action": {
    "question": "Can an order have multiple partial payments or retries?",
    "selection_reason": "A yes answer changes the cardinality decision"
  },
  "alternatives_ref": "artifact://ep-erd-001/candidates-0007",
  "state_before_ref": "state://ep-erd-001/0006",
  "state_after_ref": "state://ep-erd-001/0007",
  "evidence_refs": [],
  "evidence_status": "pending",
  "observed_result": null,
  "decision_impact": "awaiting stakeholder or requirements evidence",
  "cost": {"llm_calls": 1, "human_minutes": 0},
  "actor": "llm-question-proposer",
  "tool_version": "unspecified",
  "validation_status": "unverified",
  "leftovers": ["Confirm refund and settlement requirements"]
}
```

This example is a **schema illustration**, not an actual observed experiment. URI-like references are logical identifiers, not required external services.

### 5.3 Data integrity rules

- Event identifiers are immutable; revisions create new events.
- Causal parents must exist and cannot introduce a cycle into the **history DAG**.
- A graph version and unit version must be recoverable for replay.
- Evidence status must not be inferred from an LLM's confident wording.
- A `verified` label requires an explicit validator and a validation artifact.
- A path may contain failed, deferred, or unresolved branches without being treated as corrupted.
- Sensitive meeting or financial data should be minimized, access-controlled, and redacted before cross-team relay.

---

## 6. RIFL as the First Episode Generator

RIFL is a practical source of method episodes because its transitions are naturally observable:

$$
R_t \rightarrow H_t \rightarrow Q_t/T_t \rightarrow E_{t+1} \rightarrow \Delta(P,S,M,R) \rightarrow R_{t+1}.
$$

A single iteration can record:

- **Residual:** Which decision-relevant gap was localized?
- **Hypothesis:** Which explicit claim was challenged?
- **Question/test:** What discriminating observation was sought?
- **Evidence:** What was actually observed, and by whom or what?
- **Update:** Was a hypothesis rejected, narrowed, retained, or left unresolved?
- **Next move:** Did the system deepen, broaden, branch, roll back, execute, or stop?

The question itself is a method choice. A valuable episode may show that the best next action was to request a missing requirement, rather than generate another long explanation.

### 6.1 Worked example: ERD cardinality

**Initial assumption:** One order maps to one payment.  
**Residual:** Payment retries and partial settlement have not been specified.  
**Chosen question:** Can an order have multiple payment attempts or partial captures?  
**Evidence:** A signed requirement or stakeholder confirmation establishes that multiple attempts are supported.  
**Localization update:** Reopen one-to-one cardinality; evaluate `Order → PaymentAttempt` as one-to-many, with settlement semantics modeled separately.  
**Potential pattern:** When a proposed one-to-one business relation involves retries, reversals, or partial completion, test those lifecycle cases before finalizing cardinality.

The pattern remains **candidate** until tested on additional designs. The fact that a question changed one ERD does not prove it is always the optimal first question.

### 6.2 Worked example: Card Counting to Patterns Counting

**Starting method:** A count-based representation.  
**Residual:** Aggregate counts may omit strategically relevant conditional composition information.  
**Hypothesis:** Some compact pattern features improve decisions beyond aggregate counts under a specified ruleset.  
**Discriminating test:** Compare matched simulations with and without pattern features, including complexity and information costs.  
**Episode outcome:** Record measured performance, uncertainty, failures, and whether the richer representation survives out-of-sample testing.

This is a **research scenario**, not an assertion that pattern features necessarily improve advantage. A recorded conversation that suggests a richer method is a discovery candidate; the method's efficacy still requires empirical evaluation.

### 6.3 Worked example: investment-model refinement

**Starting model:** Valuation and growth factors.  
**Residual:** Apparent historical performance may reflect sector exposure, look-ahead bias, or transaction costs.  
**Chosen challenge:** Does the signal survive point-in-time data, realistic costs, and a temporally held-out period?  
**Evidence:** Reproducible backtest with a frozen evaluation protocol.  
**Update:** Retain, narrow, or reject the signal; record uncertainty and regime dependence.

Repeatedly explaining historical failures is not evidence of an investable edge. Episode memory must distinguish *explanation quality* from *prospective predictive performance* and prevent adaptive reuse of holdout results.

---

## 7. From Episodes to Method Patterns

Pattern extraction is a **hypothesis-generation step**, not an automatic certification step.

### 7.1 Candidate extraction

Given episodes $\mathcal{E}_1,\ldots,\mathcal{E}_n$, an extractor proposes a compact policy:

$$
\widehat{\mathcal{P}} = \mathrm{Abstract}(\mathcal{E}_{1:n}),
$$

with explicit trigger conditions, recommended actions, expected effect, failure boundaries, and evidence references. Extraction may be performed by an LLM, deterministic rules, or human review. Its provenance must be recorded.

### 7.2 Generalization hazards

A pattern can fail because of:

- **Selection bias:** only successful episodes were saved.
- **Confounding:** an apparent gain was caused by extra tools, time, or human help.
- **Overgeneralization:** the rule was applied outside its original scope.
- **Outcome leakage:** the extractor saw evaluation answers that a deployed solver would not know.
- **Correlated evidence:** many similar LLM-generated critiques were treated as independent confirmations.
- **Prompt dependence:** the pattern works only with a specific model or wording.
- **Reward hacking:** the system learns to optimize an easily measured proxy, such as number of objections.

For these reasons, patterns need both positive and negative evidence, and their boundaries should be treated as first-class data.

### 7.3 Evidence-gated promotion states

Proposed states:

`DRAFT → CANDIDATE → TESTED → VALIDATED → RELAYABLE`

A pattern may also become `RESTRICTED`, `SUPERSEDED`, or `RETRACTED`. `TESTED` means an evaluation was conducted; it does not imply the result was positive. `VALIDATED` requires prespecified criteria and adequate independent evidence. `RELAYABLE` additionally requires an intelligible interface, scope boundary, reproducibility information, and disclosure of known failures.

Promotion should be reversible. A newly observed counterexample can narrow a pattern's scope or retract its recommendation without deleting the history of why it was originally accepted.

### 7.4 A candidate pattern card

```yaml
pattern_id: erd-cardinality-lifecycle-check
version: 0.1.0
status: candidate
context:
  domain: data_modeling
  decision: relationship_cardinality
trigger:
  - proposed_one_to_one_relation
  - lifecycle_events_not_yet_checked
recommended_action:
  ask: "Can retries, partial completion, or reversals create multiple records?"
expected_effect:
  - earlier_detection_of_cardinality_mismatch
applicability_boundary:
  - requires_business_requirement_confirmation
  - does_not_imply_one_to_many_in_every_case
supporting_episodes:
  - ep-erd-001
negative_episodes: []
validation:
  status: not_yet_independently_tested
  evaluation_plan: held_out_erd_cases
relay:
  allowed: false
```

---

## 8. Retrieval: When Is a Past Path Relevant Now?

A memory is useful only if the system can decide **when not to reuse it**. Similar words do not imply similar decision structures.

### 8.1 Context-sensitive retrieval

A candidate relevance score may combine:

$$
\mathrm{Rel}(\mathcal{P},X)=
 w_1\mathrm{ScopeMatch}+
 w_2\mathrm{ResidualMatch}+
 w_3\mathrm{ConstraintMatch}+
 w_4\mathrm{EvidenceQuality}-
 w_5\mathrm{BoundaryRisk}-
 w_6\mathrm{UseCost}.
$$

The weights and component scores are placeholders to be calibrated, not validated universal constants. Hard incompatibilities—such as missing required evidence or prohibited actions—should be handled as gates rather than merely soft penalties.

### 8.2 Retrieve patterns before full episodes

For a lightweight implementation:

1. Filter patterns by declared preconditions and domain constraints.
2. Rank eligible patterns by residual type, evidence quality, and expected utility.
3. Retrieve one or two supporting episodes when explanation or adaptation is necessary.
4. Ask the controller to choose, adapt, or decline the pattern.
5. Record the choice and outcome as a new episode.

This avoids injecting an entire historical transcript into every prompt. Keyword and structured-field search are sufficient initially; semantic retrieval can be introduced only if a measured recall gap justifies it.

### 8.3 Negative memory

The system should also retrieve **avoidance patterns**: known failure modes, invalid assumptions, unproductive loops, and contexts in which a previously successful method failed. Negative memory must not become a permanent blacklist; changed conditions may justify re-testing a previously unsuccessful method.

### 8.4 Versioning and drift

A pattern validated with one LLM, tool version, market regime, or organizational process may degrade under another. Track environment versions and periodically re-evaluate important patterns. Degradation should trigger restriction or revalidation, not silent continued use.

---

## 9. Path Comparison, Credit Assignment, and Learning Signal

Comparing two episodes is harder than comparing two final answers. One path may be faster but less reliable; another may identify a valuable hidden assumption yet fail to complete the task within budget.

### 9.1 Two outcome channels

**Problem outcome** measures task-level results: correctness, decision quality, forecast performance, design defect rate, or stakeholder acceptance under a prespecified rubric.

**Method outcome** measures process quality: useful residuals discovered, validated decision changes, evidence quality, cost, unnecessary branches, robustness, and transfer potential.

These channels should be reported separately before any scalar aggregation.

### 9.2 Counterfactual comparisons

The strongest practical test of a learned method pattern is a matched comparison:

$$
\Delta U = U(\text{new task with eligible pattern})-U(\text{same task under baseline policy}).
$$

In stochastic systems, estimate the difference over repeated trials or randomized tasks; do not interpret one observed difference as causal proof. Match LLM model, prompt budget, tools, data access, and human assistance. Predefine the evaluation metric and holdout split.

### 9.3 Credit assignment along paths

A successful final outcome does not imply every intermediate action was useful. Approximate credit can be assigned using:

- **Ablation:** remove one method choice and re-run matched tasks.
- **Branch comparison:** compare alternative branches from a common state.
- **Information gain:** estimate whether an action reduced decision-relevant uncertainty.
- **Cost-adjusted outcome:** compare value gained per resource consumed.
- **Human audit:** verify whether a purportedly critical question actually changed a decision.

These approaches have different costs and biases. The first playground should use simple matched ablations and explicit decision-impact labels rather than claim precise causal attribution to every event.

### 9.4 Avoiding self-confirming memory

A controller that both proposes a pattern and judges its success can overstate improvement. Independent test data, separate validators, frozen rubrics, and auditable evidence references are necessary safeguards. Human approval can help, but human agreement alone is not objective validation.

---

## 10. Memory Consolidation, Compression, and Forgetting

Unbounded episode accumulation creates retrieval noise, storage cost, privacy risk, and the illusion of progress. The memory therefore needs lifecycle management.

### 10.1 Three retention tiers

**Tier A — Raw episode ledger:** immutable or append-only events with controlled retention and access.  
**Tier B — Evaluated episode summary:** compressed state transitions, decisive evidence, branch outcomes, costs, and leftovers.  
**Tier C — Validated method pattern:** a short reusable policy with supporting evidence and boundaries.

Not every episode should yield a pattern. Not every pattern should be promoted.

### 10.2 Compression rules

Compression must preserve decision-critical details: initial scope, key residuals, chosen tests, verified evidence, rejected alternatives, important rollbacks, outcome, costs, and applicability boundaries. It may omit repetitive conversational phrasing. A compression artifact should retain links to the original evidence where access is permitted.

### 10.3 Conflict handling

Two patterns may recommend different actions for apparently similar contexts. Do not automatically merge them. Preserve the conflict, identify the differentiating variables, and generate a discriminating test. **Pattern conflict is itself a residual** and may motivate a new RIFL episode.

### 10.4 Privacy and data rights

Professional meetings, code reviews, and investment analyses can contain confidential information. Separate reusable method structure from private task content; redact or aggregate where appropriate; attach access policy to episode and pattern artifacts. Collective Relay should not imply automatic publication of underlying proprietary evidence.

---

## 11. Lightweight Architecture and Reference Workflow

The first playground can be implemented as six modules:

1. **Task State Store:** scope, constraints, acceptance criteria, residuals, evidence references.
2. **Method Registry:** a small set of versioned units and their contracts.
3. **RIFL Controller:** select a residual, generate candidate questions, choose an action, and enforce budgets.
4. **Episode Logger:** append causal events and state references.
5. **Validator:** check evidence, outcomes, and test status independently of generation when feasible.
6. **Pattern Memory:** extract candidates, gate promotion, retrieve eligible patterns, and record reuse.

### 11.1 Reference pseudocode

```python
def solve_with_episode(task, registry, memory, validator, budget):
    episode = open_episode(task, registry.version, budget)
    state = initialize_state(task)

    while not stopping_condition(state, budget):
        residual = select_residual(state)
        candidates = propose_next_actions(state, residual, registry, memory)
        action = select_action_with_constraints(candidates, state, budget)
        append_event(episode, "decision", state, action, candidates)

        observation = execute_or_request_evidence(action, state)
        evidence = validator.assess(observation, task.evidence_policy)
        next_state = update_localization(state, action, evidence)
        append_event(episode, "evidence_update", state, action, evidence, next_state)

        state = next_state
        budget = account_cost(budget, action)

    evaluation = evaluate_episode(episode, state, task.success_criteria)
    finalize_episode(episode, evaluation, unresolved_residuals=state.residuals)

    candidate_patterns = propose_patterns(episode, memory)
    store_as_candidates(candidate_patterns)  # Never auto-label as validated.
    return state, episode, evaluation
```

This is conceptual pseudocode. Production implementations must handle timeouts, idempotency, external tool errors, concurrent branches, and data governance.

### 11.2 First implementation exclusions

Do not require unrestricted code self-modification, distributed consensus, multi-agent debate, autonomous publication, recursive method generation without bounds, or comprehensive SIF integration. These are possible extensions only after the minimal episode-and-transfer mechanism has demonstrated value.

---

## 12. Experimental Program: Does Path Memory Improve Method Learning?

The core research claim should be tested through **unseen tasks**, not only retrospective case narratives.

### 12.1 Controlled systems

| Arm | Configuration | What it isolates |
|---|---|---|
| A | LLM one-shot, no structured iteration | General implicit method competence |
| B | LLM + RIFL loop, no persistent memory | Benefit of structured questioning |
| C | LLM + RIFL + raw transcript retrieval | Benefit of ordinary historical context |
| D | LLM + RIFL + structured episode retrieval | Benefit of structured path memory |
| E | LLM + RIFL + validated method patterns | Incremental benefit of pattern consolidation |
| F | Fixed scripted workflow with comparable tools | Benefit over a deterministic baseline |

Match token/tool budgets as closely as practical. Report budget-adjusted results where exact matching is infeasible. Keep pattern extraction and selection separated from held-out evaluation tasks.

### 12.2 Tasks

**Task family 1 — PRD/ERD decisions.** Create design problems with hidden but documented requirements, such as retries, refunds, multi-party permissions, and state transitions. Measure critical defects identified, correctness of final decisions, question count, and meeting time.

**Task family 2 — Method discovery.** Use controlled search or simulation problems in which a baseline representation omits a known useful variable. Measure whether the system proposes an informative test, distinguishes true from spurious features, and generalizes to a related but unseen problem.

**Task family 3 — Quantitative models.** Use synthetic markets or properly time-separated historical tasks with point-in-time inputs and realistic cost assumptions. Measure out-of-sample results and false discoveries; do not treat historical explanation as investment success.

### 12.3 Primary metrics

- **Task success:** prespecified accuracy, design quality, or decision utility.
- **Validated residual discovery:** number and severity of independently supported issues identified.
- **Question efficiency:** validated decision improvement per question, token, or unit cost.
- **Transfer gain:** improvement on unseen tasks with pattern memory enabled.
- **Calibration:** correspondence between claimed confidence and observed correctness.
- **Negative transfer:** frequency and severity of inappropriate pattern reuse.
- **Human effort:** minutes and interventions required for equivalent quality.
- **Memory efficiency:** performance relative to stored and retrieved memory volume.

### 12.4 Minimum falsification criteria

The proposed architecture is weakened if:

- D does not outperform C on matched unseen tasks, suggesting structured episodes add little over transcripts;
- E does not outperform D, suggesting pattern consolidation adds no value;
- gains disappear after matching computation and human assistance;
- memory increases confident but unsupported claims or negative transfer;
- stored paths cannot be reproduced because state, evidence, or method versions are missing.

Negative results should be retained as first-class research outcomes and used to revise the design.

---

## 13. Relationship to the DGML-IFL Research Program

This document occupies the **memory and transfer** layer of the research program:

- **DGML-IFL-001:** defines the overall research vision, scope, and non-claims.
- **DGML-IFL-002:** distinguishes dynamic, growing, compositional, iterative, and consolidating method operations; introduces method graphs and paths.
- **DGML-IFL-003:** explains how LLM-generated method proposals can be externalized and governed by SI without claiming to read model internals.
- **DGML-IFL-004:** specifies RIFL as an observable episode-generating process centered on evidence and localization.
- **DGML-IFL-005 (this paper):** defines what to preserve, how to extract reusable patterns, and how to validate transfer.
- **DGML-IFL-006 (planned):** will translate these interfaces into a staged engineering and Collective Relay roadmap.

The design is compatible in principle with Structural Intelligence Framework (SIF), Constrained Delta Evolution (CDE), Universal Control Planes and Scoring Folding (UCPSF), Autonomous Questioning Structural Intelligence (AQSI), Object-Centric Structural Reasoning and Evolution (OCSRE), and intelligence relay research. Compatibility is a **proposed integration path**, not evidence of tested interoperability.

In particular, the following mappings merit investigation:

| SI concept | Possible episode-memory role |
|---|---|
| Localization | Record which uncertainty or search region was selected and revised |
| Residual | Preserve the trigger for a method choice and the leftover after it |
| Scoring Tree / Control Plane | Record selection criteria, versions, and changes in policy |
| CDE delta | Represent state and method transitions with reversible references |
| AQSI | Generate candidate next questions and measure their value |
| Relay / Collective Learning | Share validated method patterns with scope and evidence boundaries |

---

## 14. Relay Package: What Another Researcher Needs

A transferable pattern should be accompanied by a compact **Relay Manifest**:

```yaml
relay_manifest_version: 0.1.0
pattern_id: example-pattern
pattern_version: 0.1.0
status: candidate
problem_family: engineering_design
required_inputs:
  - current_scope
  - decision_state
  - unresolved_residuals
method_graph_version: rifl-v0.1
applicability_boundary:
  - explicit_requirements_available
supporting_episode_ids: []
negative_episode_ids: []
validation_artifacts: []
known_failure_modes:
  - unsupported_counterexample
  - wrong_scope_transfer
unresolved_questions:
  - cross_domain_transfer_not_tested
recommended_next_test: independent_held_out_cases
```

A relay recipient should be able to answer: *What does this method do? Under which conditions? What evidence supports it? What failed? What must be tested before reuse?* A manifest that omits negative evidence or limitations is incomplete even if its demonstration looks compelling.

### 14.1 Conformance before promotion

Following the program's **Spec-First / Conformance-Before-Runtime / Explicit-Leftover** orientation:

1. Validate schema and provenance before accepting an episode into the canonical ledger.
2. Validate preconditions and evidence before promoting a pattern.
3. Report unresolved residuals and transfer boundaries rather than hiding them.
4. Keep candidate and validated assets visibly distinct.

### 14.2 Human–AI collective learning

Human participants can supply domain judgments, external evidence, and final authority. LLMs can propose hypotheses, candidate questions, episode summaries, and pattern abstractions. SI-style controllers can manage explicit state, admissible transitions, budgets, and validation gates. This division is a practical architecture hypothesis; the optimal allocation of work remains an empirical question.

---

## 15. Open Problems and Research Risks

**P1 — Minimal sufficient memory.** How much path context is needed for transfer without retaining irrelevant dialogue?

**P2 — Credit assignment.** Which decisions actually caused improved outcomes, rather than merely accompanying them?

**P3 — Evidence calibration.** How should deterministic counterexamples, uncertain measurements, and statistical evidence be represented in a common interface without false equivalence?

**P4 — Path equivalence.** When do two superficially different calling paths instantiate the same reusable method pattern?

**P5 — Context drift.** When should a validated pattern be downgraded after changes in models, tools, organizations, or environments?

**P6 — Negative transfer.** How can the system detect that a once-useful pattern is now misleading?

**P7 — Privacy-preserving relay.** Can method structure be shared while sensitive task data remains protected?

**P8 — Memory contamination.** How can we prevent held-out outcomes and future data from leaking into retrieval or extraction?

**P9 — Adaptive governance.** Can scoring and control policies evolve safely without rewriting evaluation criteria after the fact?

**P10 — Genuine method learning.** What evidence would distinguish durable policy improvement from better prompting or more computation?

These are explicit leftovers, not hidden assumptions of a completed solution.

---

## 16. Testable Hypotheses

**H-005-1 — Structured episode advantage.** Under matched budgets, structured episode retrieval yields higher task success or question efficiency than raw transcript retrieval on held-out engineering tasks.

**H-005-2 — Pattern consolidation advantage.** Evidence-gated patterns improve cross-task method selection beyond retrieving unabstracted episodes alone.

**H-005-3 — Failure-memory advantage.** Preserving negative paths reduces repeated unproductive actions or unsupported objections compared with success-only memory.

**H-005-4 — Boundary-awareness advantage.** Explicit applicability boundaries reduce negative transfer compared with pattern retrieval that uses semantic similarity alone.

**H-005-5 — Reproducibility advantage.** Versioned event-sourced traces permit more reliable reconstruction of decisions and evidence than unstructured conversation summaries.

**H-005-6 — Cost-adjusted learning.** A bounded memory-consolidation policy achieves equal or better decision utility per unit of compute and human review than unbounded episode accumulation.

Each hypothesis requires a preregistered operational metric, a suitable baseline, and a task distribution not used to author the patterns. Failure to support a hypothesis should narrow the architectural claim.

---

## 17. Suggested First Milestone

The smallest credible demonstration is not a general-purpose learning agent. It is a **two-round PRD/ERD question-selection experiment**:

1. Assemble a small, versioned set of engineering cases with independently specified requirements and evaluation rubrics.
2. Run RIFL without persistent memory, recording all relevant events and evidence.
3. Extract candidate patterns from a designated training subset; review and validate them against a separate development subset.
4. Freeze the patterns, controller, and budgets.
5. Compare no-memory, transcript-memory, episode-memory, and pattern-memory conditions on unseen cases.
6. Report correctness, useful questions, cost, negative transfer, and unresolved residuals, including negative results.

This experiment can be implemented with a handful of method units and a local SQLite/JSONL store. It tests the proposed path-to-pattern mechanism directly and provides a concrete handoff to subsequent DGML-IFL research.

---

## 18. Conclusion

The central object of method learning is not a catalog of clever operations, nor a polished narrative of how a solution was reached. It is a **situated, evidence-linked history of decisions and transitions** from which future method choices can be improved and independently tested. Method Graphs describe available procedures; Calling Paths record observed traversals; Method Episodes preserve the circumstances and consequences of those traversals; Method Patterns propose transferable conditional policies. The transition from one artifact to the next must be governed by explicit evidence, applicability boundaries, and reversible promotion decisions.

RIFL offers a tractable first source of such episodes: each iteration produces a localized residual, a question or test, evidence, and a decision update. If structured path memory and evidence-gated consolidation outperform matched baselines on unseen tasks, they would provide empirical support for an important part of the DGML-IFL research agenda. If they do not, the recorded failures will still clarify where method learning requires different representations, stronger validators, or alternative control policies.

**Research principle:** *Preserve the path with its context; distinguish observations from explanations; consolidate only with evidence; transfer only with boundaries; and measure learning by future behavior rather than retrospective eloquence.*

---

## Appendix A. Minimal Relational Tables

A first SQLite schema can use `episodes`, `events`, `evidence`, `patterns`, `pattern_episode_links`, and `evaluations`. Events reference immutable state snapshots stored as JSON documents. Foreign-key constraints enforce event-to-episode and evidence-to-event integrity; application checks enforce parent ordering and valid promotion transitions. Add indexes for `problem_family`, `residual_type`, `validation_status`, and `pattern_id`. Avoid embedding confidential raw meeting transcripts in broadly shared pattern records.

## Appendix B. Glossary of Key Distinctions

- **Method execution:** running an available procedure.
- **Method adaptation:** changing a procedure or its parameters in response to feedback.
- **Method learning:** validated improvement in future method decisions attributable to experience.
- **Method Graph:** versioned space of available and composable procedures.
- **Calling Path:** observable, causally ordered execution/decision history.
- **Method Episode:** a path enriched with task context, evidence, alternatives, costs, and outcomes.
- **Method Pattern:** conditional, candidate transferable decision policy abstracted from episodes.
- **Residual:** unresolved, decision-relevant gap or mismatch.
- **Evidence gate:** validation requirement before a claim or pattern receives stronger status.
- **Relay:** controlled transfer of a method asset with provenance and applicability boundaries.

## Appendix C. Related-Work Positioning (Non-exhaustive)

The design intersects with case-based reasoning, episodic memory, process mining, event sourcing, hierarchical reinforcement learning, program synthesis, automated debugging, active learning, and scientific hypothesis testing. These established fields contain important prior art for storing experiences, extracting policies, attributing outcomes, and selecting informative experiments. DGML-IFL should not claim novelty for episodic memory, branching workflows, counterexample generation, or retrieval alone. Its proposed research contribution is the **explicit combination of evidence-governed RIFL paths, method-graph evolution, pattern validation, and cross-task relay within a lightweight LLM–SI engineering program**. A rigorous literature comparison and implementation baselines remain necessary before stronger novelty or performance claims can be made.

---

**End of DGML-IFL-005 — v0.1.0**
