# EXT-001 — Evolving Control Planes and Scoring Trees

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** `EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md`  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Exploratory extension; architectural hypotheses and proposed experiments, not validated results  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Companions:** DGML-IFL-001–006; SPEC-001–003; CASE-001–003  
**Research lineage:** Universal Control Planes and Scoring Folding (UCPSF); Structural Intelligence Framework (SIF); Constrained Delta Evolution (CDE); Autonomous Questioning Structural Intelligence (AQSI); Object-Centric Structural Reasoning and Evolution (OCSRE)

---

## Abstract

Dynamic method learning requires more than changing the methods being executed. A system may also need to change **how it decides which method to execute, what evidence to trust, what residual deserves attention, which branches to explore, and when to stop**. These decisions are governed by a *Control Plane* and evaluated through *Scoring Trees* or related scoring structures. If these structures remain fixed, method execution can be dynamic while the policy governing adaptation remains static. If they evolve without constraints, however, the system may optimize its own scores, rewrite success criteria, amplify unreliable LLM judgments, or destroy reproducibility.

This extension proposes an **evidence-gated, bounded, and reversible evolution mechanism** for Control Planes and Scoring Trees within DGML-IFL. It separates an execution controller from a supervised *policy-evolution controller*, defines typed control and scoring artifacts, specifies admissible mutations and immutable governance invariants, and sketches a transactional evaluation-and-promotion workflow. It also introduces a practical experimental sequence: first tune scoring parameters, then permit constrained topology changes, and only subsequently explore structural composition and cross-task transfer. The primary research question is not whether a self-modifying controller can produce more elaborate reasoning, but whether its changes yield **reproducible improvements on independently evaluated future tasks at acceptable cost and risk**.

**Keywords:** dynamic control planes; scoring trees; structural intelligence; method learning; residual-driven localization; evidence-gated policy evolution; meta-control; governance invariants; method episodes; counterfactual evaluation; rollback; collective relay.

---

![Fig-002: Dynamic Growth, Composition and Iteration](../figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

*Conceptual cycle for residual-guided method growth, composition, challenge, branching, pruning, and consolidation.*

---

## 1. Motivation: Methods Evolve, but Who Governs the Evolution?

DGML-IFL proposes five complementary dimensions: dynamic selection, bounded growth, semantic composition, feedback-driven iteration, and evidence-gated consolidation. The RIFL loop makes a concrete entry point: identify a residual, generate a hypothesis, pose a discriminating question, validate evidence, and re-localize. In the simplest implementation, the next operation is chosen using a fixed set of priorities and thresholds.

A fixed controller is an appropriate starting point. It is also an important experimental baseline. Yet repeated Method Episodes may reveal systematic defects in the controller itself:

- It repeatedly chooses questions that sound insightful but do not change decisions.
- It gives too much weight to unverified LLM objections and too little to independently measured evidence.
- It overexplores rare edge cases while neglecting high-impact constraints.
- It continues asking questions after the expected benefit falls below the cost.
- It prematurely prunes a branch whose evidence is incomplete.
- It uses the same scoring criteria for requirements elicitation, algorithm discovery, and market forecasting, despite different validation regimes.

These are not necessarily failures of an individual Method Unit. They may be **failures of method governance**. The next research step is therefore to ask whether the Control Plane and its Scoring Tree can themselves become explicit, versioned objects of constrained learning.

**Central proposition:** a method-learning system should be able to propose changes to its method-selection and evidence-scoring policies, while keeping independent validation, protected invariants, and a reproducible path back to the previous policy.

This proposition is not a claim that unrestricted self-modification is desirable. It is a hypothesis about a small, controlled class of policy changes that can be tested.

## 2. Scope and Terminology

### 2.1 Control Plane

A **Control Plane** is the explicit policy and constraint layer that governs *what happens next*. In a DGML-IFL kernel, it can determine:

1. Which residual to prioritize.
2. Whether to ask, test, execute, branch, reframe, rollback, or stop.
3. Which Method Unit is eligible for a given state.
4. Which evidence source or verifier is required.
5. How budgets, permissions, and risk limits constrain an operation.
6. When a candidate Method Pattern can be promoted for future reuse.

It does **not** automatically own the truth of the problem, the user's objectives, or the authority to override independent verification.

### 2.2 Scoring Tree

A **Scoring Tree** is a structured, interpretable evaluation policy. Leaves can measure such factors as decision impact, uncertainty, discriminating power, testability, evidence quality, cost, and risk. Internal nodes combine or gate these quantities according to explicit semantics.

A tree is useful because the provenance of a decision can be inspected. A tree is not mandatory for all tasks: some relationships require a DAG, vector-valued constraints, a Pareto frontier, or an ensemble of scoring structures. The term *Scoring Tree* here names a deliberately restricted initial implementation, not a universal representational claim.

### 2.3 Policy evolution versus task evolution

**Task-level adaptation** changes a method choice, hypothesis, branch, or problem representation while holding the governing policy fixed. **Policy-level adaptation** changes the governing policy itself. The two should be logged and evaluated separately.

Let the task state be

$$
X_t=(P_t,S_t,G_t,C_t,E_t,R_t,H_t,B_t),
$$

where $P$ is the problem definition, $S$ the working state, $G$ goals, $C$ constraints, $E$ evidence, $R$ residuals, $H$ path history, and $B$ remaining budget. Let $\pi_{\theta,v}$ be the versioned control policy with parameters and structure $\theta$, and let $m_t$ be a Method Unit.

The ordinary loop is

$$
(m_t,a_t)=\pi_{\theta,v}(X_t),\qquad X_{t+1}=T(X_t,m_t,a_t,e_{t+1}).
$$

The proposed *outer* evolution loop is

$$
\theta' = \mathrm{ProposeMutation}(\theta,\mathcal{D}_{\mathrm{episodes}}),
$$

$$
\theta_{v+1}=\begin{cases}
\theta' & \text{if independent validation and governance gates pass},\\
\theta_v & \text{otherwise.}
\end{cases}
$$

The outer loop is deliberately slower and more constrained than the inner execution loop.

## 3. Architectural Principle: Two Planes, Different Authority

A central safeguard is to distinguish **execution control** from **control-plane evolution**.

```text
                     Scope / Goals / Evidence / Budget
                                  |
                                  v
                     +-------------------------+
                     | Execution Control Plane |  <- active policy v
                     | residual -> next action | 
                     +-------------------------+
                                  |
                                  v
                       Method Unit / RIFL Loop
                                  |
                                  v
                         Method Episode Log
                                  |
                      candidate insights only
                                  v
                     +-------------------------+
                     | Policy-Evolution Plane  |
                     | propose -> test -> gate |
                     +-------------------------+
                           |             |
                       reject/hold    approve
                           |             |
                           v             v
                       evidence      new policy v+1
                         record      (future runs)
```

The execution controller **MUST NOT** silently rewrite the policy that is currently being used to evaluate its own performance. The evolution controller **MUST NOT** declare a candidate successful using only a score that the candidate itself can redefine. An independent validator, frozen evaluation protocol, and explicit promotion authority are necessary even in a research prototype.

For v0.1.0, the promotion authority may simply be a human researcher accepting a signed-off comparison report. A sophisticated autonomous governance layer is explicitly out of scope.

## 4. A Minimal Typed Control-Plane Artifact

A Control Plane can be represented as a small, inspectable object:

```yaml
control_plane_id: cp-rifl-meeting
version: 0.1.0
scope: prd_erd_review
objective_ref: objective-001
scoring_tree_ref: st-question-priority-v1
allowed_actions:
  - ask_critical_question
  - request_evidence
  - run_bounded_test
  - branch
  - reframe
  - rollback_active_state
  - stop
budgets:
  max_questions: 12
  max_branches: 3
  max_tool_calls: 20
  max_elapsed_minutes: 45
protected_invariants:
  - evidence_provenance_required
  - no_unverified_counterexample_as_fact
  - append_only_episode_history
  - independent_promotion_validation
  - user_scope_and_permissions_immutable_without_approval
stop_rules:
  - critical_residuals_resolved
  - expected_value_below_cost
  - budget_exhausted
  - human_stop
promotion_policy: human_approval_after_holdout_evaluation
```

This example is illustrative, not a canonical implementation schema. A real contract must include unique identifiers, timestamps, schema versions, and precise authorization semantics. The Control Plane references the scoring artifact rather than embedding an opaque, free-form prompt that cannot be compared or reproduced.

### 4.1 Three classes of fields

**Protected invariants:** task scope, permissions, provenance rules, validation authority, safety limits, and event-history integrity. These cannot be modified by ordinary method-learning mutations.

**Bounded adaptable policy:** score weights, thresholds, eligible method ordering, question-priority heuristics, branch budgets within approved caps, and certain aggregation structures.

**Task-specific ephemeral state:** active residuals, candidate questions, branch status, current evidence, and remaining budget. These change during normal execution but are not automatically policy mutations.

Confusing these classes creates a direct path to reward hacking and irreproducible results.

## 5. Scoring Trees: Semantics Before Weights

A minimal Question Scoring Tree might contain:

```text
QuestionPriority
  |-- EligibilityGate
  |     |-- within_scope
  |     |-- authorized
  |     `-- evidence/test path exists
  |-- PotentialDecisionValue
  |     |-- expected decision impact
  |     |-- uncertainty addressed
  |     `-- discrimination among hypotheses
  |-- EvidenceFeasibility
  |     |-- testability
  |     `-- source reliability / accessibility
  `-- InvestigationCostAndRisk
        |-- time / tokens / tool cost
        `-- false-pruning or operational risk
```

The eligibility gate is not just another soft weight. If an action is unauthorized or violates a protected scope constraint, a large estimated decision impact must not make it eligible.

For eligible actions, an illustrative scoring rule is

$$
Q(a\mid X)=\frac{\widehat{\Delta V}(a\mid X)\,\widehat{p}_{\mathrm{valid}}(a\mid X)}{\epsilon+\widehat{C}(a\mid X)}-\lambda\widehat{R}(a\mid X),
$$

where $\widehat{\Delta V}$ is estimated decision value, $\widehat{p}_{\mathrm{valid}}$ is the estimated probability that the proposed test yields usable evidence, $\widehat{C}$ is investigation cost, and $\widehat{R}$ is downside risk. These estimates are uncertain and should be calibrated or stress-tested; they are not established probabilities merely because an LLM supplied numbers.

### 5.1 Why a tree rather than a single score?

The tree exposes *which assumption led to which decision*. A policy might favor a question because it estimates high impact despite weak testability. A trace can reveal that imbalance. An opaque single scalar often hides such errors.

### 5.2 Avoiding false commensurability

Not all factors can be safely collapsed into one scalar. Some are hard constraints; others are objectives in tension. Where a scalar score is inappropriate, use eligibility gates, lexicographic priorities, confidence intervals, or Pareto comparisons. A tree's explicit structure should make this choice inspectable.

## 6. Allowed Evolution Operators

The first implementation should use a *mutation registry* rather than unconstrained prompt rewriting.

| Operator | Example | Primary risk | Minimum validation |
|---|---|---|---|
| `TUNE_WEIGHT` | Reduce weight on unsupported impact estimates | Overfitting to recent episodes | Holdout comparison and calibration |
| `TUNE_THRESHOLD` | Raise evidence threshold before pruning | Excessive conservatism or missed discoveries | False-pruning / missed-residual analysis |
| `REORDER_GATE` | Check testability before cost ranking | Hidden changes in eligibility | Conformance suite and equivalence checks |
| `ADD_LEAF` | Add reversibility of a decision | Complexity and redundant features | Ablation and complexity penalty |
| `SPLIT_LEAF` | Separate source reliability from evidence recency | Data scarcity | Independent component validity |
| `MERGE_LEAVES` | Combine redundant cost measures | Loss of interpretability | Non-regression and trace comparison |
| `ADD_BRANCH_POLICY` | Explore a second hypothesis when uncertainty remains high | Branch explosion | Budget and termination tests |
| `CHANGE_STOP_RULE` | Stop earlier when marginal value is low | Premature closure | Missed-defect and stopping-cost evaluation |
| `SWAP_METHOD_POLICY` | Prefer external verification over further LLM debate | Tool expense | Matched-budget comparison |

A mutation must identify its target node or policy field, proposed change, rationale, triggering episodes, expected benefit, risks, and rollback plan. Free-form proposals from an LLM may be accepted as *candidate mutations*, but must be compiled into a typed operator before evaluation.

### 6.1 Non-admissible mutations in the initial playground

- Removing or weakening evidence-provenance requirements.
- Reclassifying an unverified objection as a verified counterexample.
- Changing evaluation labels or success criteria after observing holdout outcomes.
- Increasing approved budgets or permissions without authorization.
- Editing append-only event history.
- Disabling the independent validator or promotion gate.
- Arbitrary self-modifying source code, unbounded recursive policy edits, or autonomous deployment to production.

These restrictions are features, not limitations to be hidden.

## 7. The Evolution Transaction: Propose, Test, Promote, or Reject

The candidate policy should be treated like a versioned software change.

**Step 1 — Detect a governance residual.** Analyze episodes for systematic errors in question ranking, evidence handling, stopping, branching, or method selection. Distinguish one-off task failures from recurrent policy-level failures.

**Step 2 — Localize the cause.** Identify the smallest policy component plausibly responsible. The system should not rewrite an entire Scoring Tree to address a single bad threshold.

**Step 3 — Generate candidate mutations.** Use deterministic heuristics, human hypotheses, or LLM proposals. Record alternatives and rejected candidates.

**Step 4 — Check static conformance.** Validate schemas, scope, types, protected invariants, budgets, termination bounds, and compatibility with existing Method Units.

**Step 5 — Run counterfactual or replay tests.** Compare the current and candidate policy on a frozen, provenance-preserving episode set. When historical actions were not randomized, replay alone cannot reliably estimate outcomes of untried actions; use simulation or prospective tests and report this limitation.

**Step 6 — Evaluate on held-out or prospective tasks.** Freeze the scoring rubric before observing results. Compare under matched model, tool access, human involvement, and cost budget.

**Step 7 — Decide and record.** Promote, reject, or defer the candidate with explicit evidence, confidence, and unresolved limitations. Prefer no change when evidence is inconclusive.

**Step 8 — Version and monitor.** New episodes reference the new policy version; earlier episodes retain the version under which they were generated. If performance degrades, revert active policy without deleting the failed experiment.

```python
# Research pseudocode: not a deployable reference implementation.
def consider_policy_mutation(active_policy, candidate, episode_set, holdout_suite):
    assert candidate.parent_version == active_policy.version
    static_report = check_invariants_and_schema(candidate)
    if not static_report.passed:
        return record_rejection(candidate, static_report)

    replay_report = evaluate_replay_with_limits(
        baseline=active_policy, candidate=candidate, episodes=episode_set
    )
    if not replay_report.eligible_for_prospective_test:
        return record_defer_or_reject(candidate, replay_report)

    prospective_report = run_frozen_holdout_comparison(
        baseline=active_policy, candidate=candidate, suite=holdout_suite
    )
    decision = independent_promotion_gate(
        static_report, replay_report, prospective_report
    )
    append_immutable_policy_decision(candidate, decision)
    if decision.approved:
        return activate_new_version(candidate)
    return active_policy
```

The independent gate is essential: it must not derive its pass threshold from the candidate's own revised score.

## 8. Evidence, Confidence, and the Limits of Falsification

RIFL makes counterexamples central. An authenticated, logically decisive counterexample can strongly refute a **universal** claim within its stated scope. It does not automatically refute a statistical claim, establish a replacement model, or justify changing a governance policy.

The policy must distinguish:

1. **Candidate objection:** an LLM-generated possibility with no external confirmation.
2. **Verified counterexample:** a reproducible contradiction of a specified claim under stated assumptions.
3. **Statistical negative evidence:** a measured result that updates uncertainty but may not logically falsify the hypothesis.
4. **Policy-level evidence:** replicated results showing that a different control/scoring policy performs better on a defined task distribution.

A high-confidence counterexample to a domain hypothesis is not, by itself, high-confidence evidence that the controller should permanently change its weights. This is the distinction between *solving the present problem* and *learning how to solve future problems*.

## 9. The Method Episode as the Evolution Evidence Unit

Every control decision should carry a trace of the active policy and the scoring factors used at the time. A minimal policy-evolution episode extension could be:

```json
{
  "episode_id": "ep-erd-0042",
  "task_id": "erd-review-07",
  "control_plane": {"id": "cp-rifl-meeting", "version": "0.1.0"},
  "scoring_tree": {"id": "st-question-priority", "version": "0.1.0"},
  "residual_id": "res-payment-cardinality",
  "candidate_actions": ["ask-partial-payment", "ask-indexing"],
  "selected_action": "ask-partial-payment",
  "score_trace": {
    "eligibility": "passed",
    "decision_impact_estimate": "high",
    "evidence_feasibility": "stakeholder_confirmation_required",
    "cost_estimate": "low"
  },
  "observed_evidence": {
    "status": "verified_by_authorized_stakeholder",
    "reference": "decision-record-017"
  },
  "localization_transition": "reframe_order_payment_relation",
  "outcome_status": "design_changed_pending_independent_review",
  "policy_residual": "none_confirmed",
  "schema_version": "0.1.0"
}
```

This is an illustrative partial record. SPEC-003 remains authoritative for complete Episode integrity and validation fields. The policy extension should reference existing objects rather than duplicate or overwrite their evidence.

### 9.1 Why retain rejected policy candidates?

A rejected candidate records a failure boundary: the evidence that seemed to justify a mutation, why it failed, and which contexts may warrant reconsideration. This is method-learning material, not disposable noise. The system should preserve these outcomes without treating them as reusable successful patterns.

## 10. Bounded Growth, Pruning, and Structural Complexity

An evolving Scoring Tree can grow indefinitely unless growth has a price. Each new leaf, branch, and aggregation rule increases estimation burden, validation cost, and interpretability risk. The system should therefore impose explicit complexity budgets:

$$
J(\pi)=\widehat{V}_{\mathrm{holdout}}(\pi)
-\lambda_1\mathrm{Complexity}(\pi)
-\lambda_2\mathrm{Cost}(\pi)
-\lambda_3\mathrm{Risk}(\pi).
$$

The expression is a proposed design objective, not a calibrated universal formula. It illustrates that a more complex policy should be accepted only when its independently measured value justifies the added complexity and risk.

A useful **grow–validate–compress** cycle is:

1. Add a feature or branch only in response to a documented residual.
2. Test whether it changes meaningful decisions, not merely the numerical score.
3. Remove or merge features that are redundant or unstable.
4. Preserve the historical reason for the feature and its removal.
5. Retest the simplified policy on unseen cases.

Growth is an option; consolidation and pruning are equally important evolutionary operations.

## 11. Worked Example A: PRD/ERD Meeting Question Selection

### 11.1 Initial situation

An ERD review begins with an assumption: one order corresponds to one payment. The active controller chooses the next question using a fixed scoring tree emphasizing anticipated design impact and low investigation cost.

The system asks about indexes and expected read volume. These are relevant but do not challenge the cardinality assumption. Later, a human reviewer raises partial payments and refunds, forcing a redesign.

### 11.2 Policy residual

The recorded episode suggests that the controller may underweight **assumption-breaking questions** relative to familiar optimization questions. This is a hypothesis about the controller, not yet a confirmed policy defect.

### 11.3 Candidate evolution

A proposed mutation adds a `structural_assumption_discrimination` leaf, or increases its existing weight, within the QuestionPriority subtree. The mutation must not change the authorized stakeholder's requirements or reinterpret the evidence after the fact.

### 11.4 Evaluation

Construct multiple independently authored ERD tasks with hidden critical assumptions and distractor issues. Compare baseline and candidate policies on:

- Time or questions until a consequential assumption is exposed.
- Verified critical defects found per unit cost.
- False alarms and unnecessary schema changes.
- Quality of the resulting design under a blinded rubric.
- Performance on new domains, not only payment schemas.

If the candidate only improves the original payment example, it has not demonstrated transferable policy learning.

## 12. Worked Example B: Pattern Counting and Representation Choice

In the Card Counting → Patterns Counting case, a controller may systematically favor increasingly rich representations whenever the current count omits information. Yet richer representations may add cost, data requirements, and overfitting risk without improving the downstream decision.

A candidate scoring mutation adds a **marginal decision value per representation cost** criterion. The controller should ask whether a proposed Pattern distinguishes states that the simpler representation merges, and whether that distinction yields verified incremental benefit.

A valid experiment uses synthetic environments with known ground truth and matched computation budgets. Compare a fixed richness policy, a cost-aware policy, and an evolving cost-aware policy. Report when additional Patterns help, when they do not, and when the controller incorrectly prunes useful representation changes.

The transferable method is not “always use more Patterns.” It is “test the marginal value of a representational distinction before promoting it.”

## 13. Worked Example C: Investment Model Falsification

Investment-model research exposes a different policy failure: the controller may favor plausible historical explanations and reward repeated model modifications that improve in-sample fit. A policy mutation might raise the priority of temporal integrity checks, negative controls, transaction-cost evaluation, and precommitted out-of-sample tests.

However, this case requires unusually strict separation between candidate generation and validation:

- Use point-in-time data and preserve the information available at each simulated decision date.
- Freeze evaluation periods and prevent leakage through features, prompts, and researcher iteration.
- Track the number of tested variants and the selection process.
- Evaluate risk, turnover, and implementation costs, not just raw returns.
- Treat market regime changes and disappearing advantages as normal failure modes.

An LLM's confident explanation of a historical failure is not proof of a predictive trading edge. A controller that improves retrospective narratives but not prospective performance has failed the key test.

This extension is a research design, not an investment recommendation or evidence of profitable performance.

## 14. Experiment Program: From Fixed Scoring to Governed Evolution

### Experiment E1 — Parameter adaptation only

**Question:** Can bounded tuning of a fixed Scoring Tree improve question selection on new tasks?

**Arms:** fixed weights; human-tuned weights; LLM-proposed weights with independent validation; episode-driven candidate weights with independent validation.

**Primary outcome:** verified decision-relevant residuals localized per unit cost on a frozen holdout set.

**Gate:** no topology changes until the evidence supports a benefit beyond simpler tuning.

### Experiment E2 — Structural mutations

**Question:** Do `ADD_LEAF`, `SPLIT_LEAF`, or `MERGE_LEAVES` improve performance enough to justify complexity?

**Arms:** fixed tree; weight-only adaptation; constrained topology evolution; unconstrained exploratory proposal evaluated but never automatically deployed.

**Primary outcomes:** holdout performance, stability, calibration, complexity, and false-pruning rate.

### Experiment E3 — Stop and branch policy

**Question:** Can a learned stopping/branching policy reduce wasted investigation without missing important defects?

**Arms:** fixed stop rule; cost-aware rule; evidence-gated evolved rule.

**Primary outcomes:** missed critical residuals, time-to-decision, number of branches, and total evaluation cost.

### Experiment E4 — Cross-task transfer

**Question:** Does a policy mutation learned in one task family help another task family?

**Training:** selected PRD/ERD and algorithm-design tasks. **Evaluation:** held-out tasks and, where defensible, a different domain.

**Primary outcome:** improvement relative to a policy trained only on the target-domain budget, with negative transfer reported explicitly.

### Experiment E5 — Governance ablation

**Question:** Which safeguards prevent false promotion and score gaming?

**Arms:** evidence gate on/off in sandbox; independent validator on/off in sandbox; complexity penalty on/off; immutable audit trace on/off.

**Primary outcomes:** false promotions, irreproducible decisions, constraint violations, and regression frequency. Unsafe arms must remain isolated simulations; they are not proposed production configurations.

## 15. Evaluation Metrics and Baselines

| Dimension | Suggested metric | Interpretation / caveat |
|---|---|---|
| Decision quality | Blinded task-specific correctness or utility | Must be independent of the candidate score |
| Localization efficiency | Verified consequential residuals per question or cost | Count verified findings, not fluent objections |
| Evidence discipline | Unsupported claims promoted as facts | Lower is better; zero tolerance for certain violations |
| Adaptation quality | Holdout improvement versus fixed policy | Requires matched budgets and repeated tasks |
| Transfer | Improvement on new task families | Report negative transfer and variance |
| Calibration | Predicted versus observed value of questions | Estimates may be poorly calibrated initially |
| Stability | Performance across seeds, prompts, models, regimes | Avoid one-run success claims |
| Complexity | Tree nodes, depth, branches, runtime | Growth must earn its cost |
| Safety/governance | Invariant violations, rollback success | Hard gates, not soft rewards |
| Method learning | Improvement in future method selection | Distinct from solving a single task well |

Minimum baselines should include a human-designed fixed policy, a fixed checklist, an LLM-only question selector, and a fixed RIFL controller without policy evolution. When possible, compare to a human expert under a documented time budget. Report both absolute results and incremental value over these baselines.

## 16. Conformance Checklist for a Prototype

The following checks are **proposed acceptance tests**, not completed test results.

| ID | Required behavior | Failure condition |
|---|---|---|
| CP-01 | Each decision references a policy version | Missing version or mutable historical reference |
| CP-02 | Scoring inputs and outputs are traceable | Opaque score without attributable factors |
| CP-03 | Hard eligibility constraints precede ranking | Ineligible action wins by score |
| CP-04 | Candidate objections remain unverified until checked | LLM assertion silently promoted to fact |
| CP-05 | Mutation operator is typed and bounded | Arbitrary unreviewed policy rewrite |
| CP-06 | Protected invariants cannot be mutated | Permissions/provenance gate changed by candidate |
| CP-07 | Policy candidates reference triggering episodes | No causal audit trail |
| CP-08 | Static conformance precedes runtime trial | Invalid candidate executed |
| CP-09 | Evaluation rubric is frozen before holdout | Candidate changes its own success criterion |
| CP-10 | Promotion uses independent authority | Candidate self-approves |
| CP-11 | Rejected mutations remain recorded | Failed history silently deleted |
| CP-12 | Rollback restores prior active policy | Previous version unrecoverable |
| CP-13 | Rollback does not erase episodes | Append-only history corrupted |
| CP-14 | Task state changes are distinguished from policy changes | Normal RIFL step mislabeled as policy learning |
| CP-15 | Budgets and termination are enforced | Unbounded branch or question generation |
| CP-16 | Holdout and training sets are separated | Leakage through evaluation reuse |
| CP-17 | Performance reports include costs | Improvement asserted without resource accounting |
| CP-18 | Cross-task transfer includes applicability boundaries | Universal claim from one task family |
| CP-19 | Complexity growth is measured | Tree expands without justification |
| CP-20 | Negative or inconclusive results are publishable | Only successful mutations retained |

## 17. Threats to Validity and Failure Modes

### 17.1 Self-referential scoring and reward hacking

If a candidate controller can modify both behavior and the score used to evaluate that behavior, apparent improvement may be meaningless. The validator and frozen evaluation rubric must remain outside its mutation scope.

### 17.2 LLM-generated evidence laundering

Multiple agents agreeing with each other is not independent evidence. Claims must retain source attribution and validation status. Confidence estimates from LLM text should not be treated as calibrated measurements without empirical checks.

### 17.3 Adaptive overfitting

Repeatedly selecting policy mutations on the same benchmark contaminates the benchmark. Use fresh held-out tasks, precommitted evaluation procedures, and transparent accounting for attempted mutations.

### 17.4 Hidden human labor

A supposedly autonomous improvement may depend on expert intervention, prompt repair, or manual cherry-picking. Log all human involvement and compare equivalent resource budgets.

### 17.5 Nonstationarity and domain shift

A successful policy in a PRD review may fail in security analysis or investment research. Transfer requires explicit boundary conditions, not mere surface similarity.

### 17.6 Unbounded governance recursion

A policy that modifies the policy for modifying policies invites infinite regress. The v0.1.0 experiment fixes the promotion and governance layer; higher-order policy learning is a future research question, not a default capability.

### 17.7 Mistaking explanation for mechanism

A convincing post-hoc narrative about why a score changed does not establish the actual decision path. Store observable scores, inputs, selected actions, and tool results rather than unverifiable claims about an LLM's internal thought process.

## 18. Relationship to the DGML-IFL Research Program

**DGML-IFL-001** establishes the research scope and the distinction between method execution and method learning. **002** motivates dynamic, growing, compositional, iterative, and consolidating method systems. **003** treats LLM method competence as an observable source of candidates, not a readable hidden algorithm. **004** specifies the RIFL localization mechanism. **005** explains why Calling Paths and Method Episodes matter. **006** defines the lightweight engineering and Relay roadmap.

**SPEC-001** is the baseline kernel contract; this extension does not supersede it. **SPEC-002** governs critical questions, evidence status, and localization transitions. **SPEC-003** governs episode integrity, method-pattern promotion, and validation. A future Control Plane evolution implementation should add versioned policy artifacts and policy-mutation events as compatible extensions to those contracts.

The prior SI research on UCPSF, SIF, CDE, AQSI, and OCSRE provides conceptual starting points for control, localization, constrained state evolution, autonomous question generation, and object-centric representation. Their relevance here is architectural; this document does not claim experimental integration or validated superiority over other control frameworks.

## 19. Relay Interfaces and Research Handoff

A useful handoff package for the next researcher or AI agent should include:

1. A versioned fixed Control Plane and Scoring Tree with clear semantics.
2. A typed mutation registry and protected-invariant checker.
3. A small, reproducible task suite with independent evaluation labels.
4. An append-only episode dataset containing policy versions and score traces.
5. A baseline-versus-candidate evaluation script and cost accounting.
6. Negative cases: failed mutations, false-pruning episodes, overfitting examples.
7. A promotion record specifying what evidence was sufficient and what remains unresolved.
8. A compact statement of which policy mutations are permitted in the next experiment.

**Recommended first handoff experiment:** take CASE-001 PRD/ERD tasks, freeze a four-to-six-leaf Question Scoring Tree, and compare fixed versus evidence-gated weight adaptation. Do not permit structural growth until weight-only adaptation demonstrates a repeatable signal.

### Open relay questions

- Which scoring dimensions remain stable across PRD, ERD, algorithm discovery, and scientific hypothesis testing?
- How can we distinguish a policy defect from a one-off task failure with limited episodes?
- When is a Scoring Tree an adequate representation, and when must it become a DAG or multi-objective policy?
- How should uncertainty and evidence quality propagate through a scoring structure?
- Can a learned policy recognize when **not** to falsify, branch, or continue questioning?
- What minimum evidence justifies promoting a method-selection policy across domains?
- Can structural compression improve generalization as well as efficiency?
- How can collective Relay share a useful policy without exporting private task data or overstating its validity?

## 20. Research Claims, Status, and Next Steps

| Claim | Status | What would count as support? |
|---|---|---|
| A fixed Control Plane can limit adaptation even when methods are dynamic | Architectural observation / hypothesis | Repeated systematic controller errors across tasks |
| Bounded Scoring Tree evolution can improve future question selection | Testable hypothesis | Reproducible holdout gains over fixed and tuned baselines |
| Independent promotion gates reduce false policy improvements | Testable hypothesis | Governance ablation with lower false-promotion rates |
| Episode-based policy mutations can transfer across task families | Open hypothesis | Positive cross-domain results with stated applicability boundaries |
| A more complex scoring structure is necessarily better | **Rejected as an assumption** | Complexity must be justified empirically |
| LLM-generated policy changes constitute learning by themselves | **Not established** | Requires validated improvement in subsequent behavior |

### Recommended sequence

**Now:** preserve this extension as a bounded research agenda. **First prototype:** fixed Scoring Tree with transparent trace and small weight mutations. **Next:** independent validation, rollback, and holdout tests. **Only if supported:** topology mutations, branch/stop policy adaptation, and cross-task Relay.

## Conclusion

Evolving Control Planes and Scoring Trees is a natural but hazardous next step for dynamic method learning. It offers a path from adapting *which method is used* to adapting *how methods are selected, evaluated, and revised*. Its credibility depends on strict separation of execution and policy evolution, explicit evidence semantics, independent validation, bounded structural growth, versioned history, and reliable rollback.

The most useful near-term objective is modest: **show that one small, evidence-gated change to a transparent question-selection policy improves decisions on unseen tasks without weakening governance or increasing costs disproportionately**. If that result can be reproduced, it provides a grounded foundation for broader Method Graph evolution and Collective Relay. If it cannot, the failure is itself a valuable boundary for DGML-IFL.

---

**Citation suggestion:** Tan, Sizhe, and GPT-Obot. 2026. *EXT-001: Evolving Control Planes and Scoring Trees*. DGML-IFL Research Relay Piece, v0.1.0. Apache-2.0.
