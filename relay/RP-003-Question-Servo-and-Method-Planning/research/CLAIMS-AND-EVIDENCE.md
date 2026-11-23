# RP-003 — Claims and Evidence

**Research program:** Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Document:** `research/CLAIMS-AND-EVIDENCE.md`  
**Version:** 0.1.0 (research baseline)  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed claims and evidence requirements; not an empirical validation report  
**License:** Apache-2.0

## 1. Purpose and epistemic discipline

This registry separates RP-003's architectural propositions, plausible engineering hypotheses, established background techniques, and results that must still be measured. It is deliberately **not** a collection of success claims. A design example, executable specification, or synthetic trace is evidence that an interface can be described, not evidence that a learning architecture improves performance.

The engineering principle is **Minimum Viable Structure, Maximum Observable Learning**. Build the smallest reproducible loop, retain failures, and revise claims in response to controlled experiments. Do not assign permanent ownership of Residuals/Gaps before empirical observation warrants it.

### Evidence-status vocabulary

| Label | Meaning | Permitted wording |
|---|---|---|
| D — Design | Defined in a proposal/specification | “The system is designed to…” |
| A — Analytic | Supported by an explicit derivation or invariant under stated assumptions | “Under assumptions X, property Y follows…” |
| P — Prior art | Established or explored in external literature, not necessarily this implementation | “Related methods exist…” |
| S — Synthetic illustration | Hand-constructed example or fixture | “The example illustrates…” |
| I — Implemented | Working implementation with reproducible artifacts | “The implementation passes…” |
| E — Experimental | Repeated comparative evaluation with recorded results | “Under benchmark B, method M achieved…” |
| R — Replicated | Independent or cross-environment reproduction | “The result was replicated…” |
| U — Unresolved | Insufficient evidence or open counterexamples | “It remains unknown whether…” |

Statuses are **not** a linear ladder: a claim may have both P and D but no E; a test can refute a claim despite an implementation existing.

## 2. Evidence artifacts and minimum provenance

Every empirical claim should link to a reproducible evidence bundle containing:

1. `claim_id`, protocol and benchmark version, dataset/fixture identifier, source and license;
2. executable commit, configuration, dependency versions, deterministic seed(s), hardware or API/model identifiers where applicable;
3. input questions, constraints, authorization, baseline configurations and matched budgets;
4. immutable search/planning traces with message and artifact references, including unsuccessful attempts;
5. independent validator outputs, raw measurements, aggregation script and confidence/uncertainty reporting;
6. failure analysis, known limitations and whether results were selected after inspection.

For model-backed experiments, record model version, sampling parameters, prompts, response identifiers where allowed, and approximate cost. If exact replay is impossible, distinguish **trace replay** from **stochastic rerun**. Redact private data before publication.

Recommended evidence path (illustrative, not a requirement to pre-create folders): `research/evidence/<claim-id>/<run-id>/`.

## 3. Claim registry

| ID | Claim or hypothesis | Present status | Priority | Primary falsification route |
|---|---|---|---|---|
| C-001 | A six-role logical loop can be implemented without six separate services | D | MVP-critical | Interface and replay conformance |
| C-002 | Adaptive Servo Search yields a better quality–cost tradeoff than fixed search | D, U | High | Matched-budget controlled baselines |
| C-003 | Dynamic granularity improves discovery for heterogeneous questions | D, U | High | Granularity ablation |
| C-004 | Perspective switching recovers feasible candidates missed by one perspective | D, U | High | Perspective ablation and adversarial cases |
| C-005 | Explicit budget/stop controls bound search resource consumption | D, A (conditional) | MVP-critical | Boundary and fault-injection tests |
| C-006 | Two-stage TaskGraph→ActionGraph planning improves validated feasibility | D, U | High | One-shot vs two-stage baselines |
| C-007 | ActionGraph validation can identify assumptions requiring TaskGraph revision | D, S | High | Backward-revision test fixtures |
| C-008 | A distinct SOS Transition Index improves transferable-method retrieval | D, U | High | State-only/operation-only/transition baselines |
| C-009 | Contextual CEVI-style comparison reduces false transfers | D, U | High | Constraint-shift and near-match tests |
| C-010 | Scoped negative evidence improves precision without suppressing valid reuse | D, U | Medium | Negative-evidence ablation |
| C-011 | Preserving failed transitions improves subsequent method selection | D, U | Medium | Failure-memory vs success-only archives |
| C-012 | Autonomous question generation increases useful exploration | D, U | Extension | Value-gated question trials |
| C-013 | Servo self-improvement is safe/useful under independent governance | D, U | Deferred | Sandboxed policy-update experiments |
| C-014 | Perspective contour/flooding yields useful hierarchical search clusters | D, P, U | Exploratory | Clustering baseline comparison |
| C-015 | The combined system exhibits transferable method learning beyond memorization | D, U | Long-term | Held-out task families and transfer tests |
| C-016 | Observed Residual/Gaps can guide later architectural refinement | D, U | Long-term | Longitudinal trace analysis |

**Important:** C-001 is a structural feasibility claim, not a statement that any particular implementation already exists. C-005 is analytic only if all tool calls, retries and branches obey a finite budget and terminate or return a bounded failure; real external services require timeout enforcement.

## 4. Detailed claim dossiers

### C-001 — Minimal interoperable method-learning loop

**Claim.** The Question Source, Planning, Servo, Execution, Validation and Archive roles can exchange a small set of typed artifacts and be deployed in one orchestrator.

**Rationale.** Logical role separation and process separation are different design choices. `SPEC-001` defines envelope and artifact contracts; `EX-001` proposes a compact loop.

**Evidence now:** D. **Needed:** executable schema validation, successful trace reconstruction, malformed-message handling, authorization checks, and failure preservation. **Failure condition:** an indispensable step cannot be represented without undocumented shared state or cannot be replayed from recorded artifacts. **Boundary:** does not establish general intelligence or performance superiority.

### C-002 — Adaptive Servo Search improves quality per unit cost

**Hypothesis.** With a matched tool-call/token/time budget, feedback-controlled changes in search depth and perspective improve validated candidate discovery relative to fixed policies on heterogeneous tasks.

**Evidence now:** D, U. **Baselines:** fixed coarse, fixed fine, fixed perspective, exhaustive within the same hard budget, and a simple heuristic controller. **Metrics:** validated success@budget, feasible recall@k, area under quality–cost curve, p50/p95 cost, termination rate. **Counterexamples:** switching overhead outweighs benefits; a strong fixed policy dominates; adaptive control oscillates. **Protocol:** `EX-002`, preregister task splits and controller rules.

### C-003 — Variable granularity is beneficial

**Hypothesis.** Coarse-to-fine or fine-to-coarse search chosen from intermediate evidence beats always-coarse or always-fine retrieval on a mixed workload.

**Evidence now:** D, U. **Test:** ablate granularity control while keeping perspective, retrieval corpus and budget constant. **Failure condition:** no reliable gain or systematic missed candidates caused by premature coarse filtering. Record cases where coarse evidence is misleading.

### C-004 — Perspective switching can escape local retrieval blind spots

**Hypothesis.** Switching between task-goal, constraint, operation, outcome and transition perspectives finds additional independently valid candidates.

**Evidence now:** D, U. **Test:** hold granularity and budget fixed; compare single-view, round-robin and feedback-triggered switching. **Failure condition:** extra candidates are duplicates, invalid, or more expensive than their marginal value. Preserve the switch trigger in traces.

### C-005 — Bounded search and explicit stopping

**Claim.** A finite `max_search_steps`/candidate budget and enforced per-call timeout can bound attempted search operations; the controller can return `budget_exhausted` rather than silently claim success.

**Evidence now:** D, conditional A. **Proof obligation:** every branch decrements a finite counter; no recursive call or external retry bypasses it; terminal statuses are exhaustive. **Tests:** zero/one-step budgets, malformed tool results, timeouts, repeated candidates and nested retries. **Limit:** a request budget alone does not bound wall-clock time unless external operations have timeouts.

### C-006 — Two-stage planning improves executable plans

**Hypothesis.** Separating **what** (TaskGraph/PRD) from **how** (ActionGraph/ERD/Prompt), with validation between and within stages, improves feasibility and traceability compared with one-shot generation.

**Evidence now:** D, U. **Baselines:** one-shot LLM, two-stage without Servo, two-stage with fixed Servo, full adaptive two-stage. **Metrics:** hard-constraint satisfaction, independently validated task completion, revision count, cost and human intervention. **Failure condition:** extra planning creates no measurable gain or merely shifts errors between stages. **Protocol:** `EX-004`.

### C-007 — Backward revision of TaskGraph is necessary in some cases

**Claim.** When ActionGraph feasibility checks invalidate a TaskGraph assumption, an explicit backward revision is more faithful than silently altering execution or user constraints.

**Evidence now:** D, S. **Tests:** impossible resource assumption, inconsistent dependency, infeasible deadline, changed environment. **Invariant:** human-origin constraints and acceptance criteria are immutable absent authorization; revised artifacts retain lineage. **Boundary:** this is a governance and correctness requirement; it does not guarantee an eventual feasible plan.

### C-008 — SOS Transition Index provides retrieval value

**Hypothesis.** Indexing `(State A, Operation, State B)` and its change signature retrieves applicable transformations that state-only and operation-only indices miss.

**Evidence now:** D, U. **Baselines:** State-A nearest neighbor, State-B nearest neighbor, operation-tag search, combined state search, transition-aware search. **Metrics:** valid recall@k, false-transfer rate, validated improvement, retrieval latency and index storage. **Counterexample:** transition features encode spurious similarities and degrade feasibility. **Protocol:** `SPEC-004`, `EX-003`.

### C-009 — CEVI-guided comparison can control unsafe equivalence

**Hypothesis.** Context-, perspective- and constraint-conditioned comparisons outperform raw similarity when selecting historical SOS operations for new settings.

**Evidence now:** D, U. **Protocol:** compare exact-match, naive embedding/feature similarity, constraint-filtered similarity, and CEVI-guided matching on deliberately confusable examples. **Failure condition:** CEVI-style matching adds complexity without lowering invalid transfers. **Guardrail:** similarity score is not a calibrated probability and cannot replace execution validation.

### C-010 — Scoped negative evidence and alternating CCC

**Hypothesis.** Alternating positive candidate construction with conditional counterexample-driven exclusion increases precision at acceptable recall and cost.

**Evidence now:** D, U. **Test:** positive-only, global blacklist, scoped negative evidence, alternating CCC. **Metrics:** precision/recall, valid candidate loss, repeat failure rate. **Counterexample:** overly broad exclusion eliminates useful methods. **Invariant:** negative evidence must retain context, criterion and scope; do not globally delete a method based on a local failure.

### C-011 — Failure-preserving archives aid learning

**Hypothesis.** Recording unsuccessful transitions with reason, evidence and context reduces repeated failure and improves future method selection.

**Evidence now:** D, U. **Test:** success-only archive vs success+failure archive vs no archive; use time-ordered evaluation to prevent leakage. **Metrics:** repeated-failure rate, cost-to-valid-solution, recovery from constraint shifts. **Counterexample:** stale failures cause excessive avoidance. **Requirement:** failures remain distinguishable from universally invalid operations.

### C-012 — Generated Root Questions can contribute useful exploration

**Hypothesis.** A question-generation role can propose valuable, feasible and novel root tasks, subject to authorization and budget gates.

**Evidence now:** D, U. **Not MVP-required.** **Test:** human-only vs generated proposals under a fixed review budget. **Metrics:** acceptance rate, downstream validated utility, redundancy, risk and cost. **Failure condition:** increased question volume without useful outcomes. **Guardrail:** self-generated questions cannot expand authorization or silently consume unbounded resources.

### C-013 — Servo self-evolution with governance

**Hypothesis.** A Servo can propose policy changes that improve later search without destabilizing system behavior, if evaluated against held-out cases with rollback.

**Evidence now:** D, U. **Deferred.** **Test:** shadow-mode policy candidates, frozen validation suite, independent promotion gate, versioned rollback. **Failure condition:** reward hacking, regressions, untraceable policy changes, or self-approval. No claim of autonomous safe self-improvement is established.

### C-014 — Perspective contour/flooding clustering

**Hypothesis.** A hierarchical clustering of perspective-conditioned method landscapes can organize search more efficiently than flat retrieval in some domains.

**Evidence now:** D, P, U. **Prior-art neighbors:** hierarchical agglomeration, single-linkage, watershed/merge-tree ideas, persistent-topology approaches. **Test:** compare with standard clustering and approximate nearest-neighbor retrieval using equal compute/storage budgets. **Boundary:** biological analogy is a design inspiration, not evidence of neural mechanism or novelty.

### C-015 — Generalizable method learning rather than case memorization

**Hypothesis.** The architecture can transfer useful operations across tasks with changed surface forms, constraints or domains.

**Evidence now:** D, U. **Test:** train/archive on one task family, evaluate on held-out families and shifted constraints, audit overlap and leakage. **Metrics:** validated transfer gain, negative-transfer rate, adaptation cost and robustness. **Counterexample:** improvements disappear when superficial overlap is removed. **Boundary:** no AGI/ASI inference from a narrow transfer benchmark.

### C-016 — Architecture refinement from observed Residuals/Gaps

**Hypothesis.** Logging source–observation–attempt–outcome records enables evidence-driven decisions about where gap handling belongs.

**Evidence now:** D, U. **Test:** longitudinal categorization of gap traces, repeated failure localization and architectural change experiments. **Counterexample:** patterns are too task-specific or the logging overhead dominates. **Guardrail:** keep ownership deliberately undecided in MVP.

## 5. Related work and attribution boundaries

RP-003 integrates familiar lines of research; conceptual proximity does not establish priority or novelty. Relevant areas include:

- **Classical planning and hierarchical planning:** task decomposition, plan refinement, preconditions and backward chaining.
- **Case-based reasoning and analogical transfer:** retrieval, reuse, revision and retention of prior solutions.
- **Reinforcement learning and model-based control:** transitions, policy evaluation, adaptive exploration and feedback.
- **Information retrieval and active search:** coarse-to-fine retrieval, query reformulation, adaptive allocation of search budget.
- **Program synthesis and automated planning:** candidate generation, constraint checking, counterexample-guided refinement.
- **Scientific hypothesis generation / active learning:** proposing questions or experiments under value-of-information considerations.
- **Hierarchical clustering and topological data analysis:** candidate analogies for contour/flooding organization.

**Attribution rule:** cite precise publications, implementations and dates in a future literature review before making comparative novelty statements. This document deliberately does not invent bibliographic entries or assert that the above mechanisms were originated by RP-003. The research contribution under investigation is their **specific interoperable, traceable, testable composition** and any demonstrated advantage.

## 6. Evidence matrix: experiment-to-claim mapping

| Experimental artifact | Primary claims | Required controls | Key outputs |
|---|---|---|---|
| `EX-001-Minimum-Method-Learning-Loop.md` | C-001, C-005, C-011 | deterministic validator; malformed/failure traces | schema pass rate, replay, boundedness |
| `EX-002-Adaptive-Servo-Search-Lab.md` | C-002, C-003, C-004, C-005 | fixed policies, matched budgets | success@budget, quality–cost curve |
| `EX-003-SOS-Transition-Retrieval-Lab.md` | C-008, C-009, C-010, C-011 | state-only, operation-only, no CEVI, no negative evidence | valid recall@k, false-transfer rate |
| `EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md` | C-006, C-007, C-015 | one-shot and two-stage ablations | validated feasibility, revisions, cost |
| Future question-generation lab | C-012 | human-only, random proposals, fixed review budget | accepted useful questions per cost |
| Future shadow self-evolution lab | C-013 | frozen controller, independent holdout | improvement, regression, rollback |
| Future clustering lab | C-014 | standard hierarchical/ANN baselines | recall, latency, compute, memory |
| Longitudinal trace study | C-016 | predefined coding rubric and blinded samples | gap patterns and governance impact |

## 7. Pre-registration and statistical reporting

Before running a comparative study, record the primary outcome, sample size rationale, task distribution, seeds, stopping rule and exclusion criteria. Use paired tasks where possible. Report distributions and uncertainty intervals rather than only averages; include both absolute gains and additional costs. Separate development tasks from held-out evaluation tasks. Account for multiple comparisons when evaluating many configurations. If tests are exploratory, label them exploratory.

**Do not** infer learning merely because a candidate score rises: the change must correspond to improved independently validated outcomes on appropriately held-out tasks.

## 8. Negative evidence and failed hypotheses

A failed experiment is a first-class output. Record:

```json
{
  "claim_id": "C-008",
  "experiment_id": "EX-003-run-placeholder",
  "status": "not_run",
  "baseline": "state_only",
  "treatment": "transition_index",
  "observed_outcome": null,
  "failure_or_limit": null,
  "evidence_refs": [],
  "next_action": "run_matched_budget_comparison"
}
```

This is a **schema illustration**, not a result. If a method fails under context K, archive the scoped failure with its validator reason; do not convert it into an unconditional prohibition for all contexts.

## 9. MVP evidence gates

| Gate | Exit criteria | Claims touched |
|---|---|---|
| G0 — Contract | required artifacts parse; references resolve; invalid messages rejected | C-001 |
| G1 — Closed loop | deterministic fixture runs end-to-end; failures archived; replay possible | C-001, C-005, C-011 |
| G2 — Servo comparison | matched-budget adaptive/fixed baselines run on held-out cases | C-002–C-004 |
| G3 — SOS comparison | independent validation and false-transfer analysis completed | C-008–C-011 |
| G4 — Planning comparison | TaskGraph/ActionGraph ablations and backward-revision cases completed | C-006, C-007 |
| G5 — Synthesis | claims updated with links, uncertainty, negative results and explicit leftovers | all tested claims |

**Exit criteria are prospective.** No gate is marked complete in this document.

## 10. Open evidence deficits

1. No executed, independently verifiable benchmark results are supplied here.
2. No measured gains are available for adaptive Servo versus strong fixed or heuristic baselines.
3. No measured advantage of Transition Index over simpler retrieval is established.
4. CEVI matching requires operational definitions, calibration and hard-constraint evaluation.
5. Question quality and Servo self-evolution need external governance and long-horizon tests.
6. Cross-domain transfer requires leakage-resistant evaluation and clear task-family definitions.
7. Perspective flooding/clustering remains an exploratory idea with substantial prior-art overlap.
8. The organizational placement of Residuals/Gaps remains intentionally unresolved.

## 11. Update protocol

For every claim revision:

- preserve the stable claim ID and prior wording in version control;
- attach evidence references and explicit experiment dates;
- distinguish measured results from interpretation and speculation;
- record counterexamples, uncertainty, and applicability limits;
- change the status only after verifying the underlying evidence bundle;
- update `TESTABLE-HYPOTHESES.md`, `OPEN-RESIDUALS-AND-RELAY.md`, and `MVP-VALIDATION-ROADMAP.md` when scope or priorities change.

A claim may be narrowed, rejected, or retired without implying failure of the entire research program.

## 12. Internal document links

- [`../specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`](../specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md)
- [`../specs/SPEC-002-Adaptive-Servo-Search.md`](../specs/SPEC-002-Adaptive-Servo-Search.md)
- [`../specs/SPEC-003-Two-Stage-Planning-Loop.md`](../specs/SPEC-003-Two-Stage-Planning-Loop.md)
- [`../specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md`](../specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md)
- [`../examples/EX-001-Minimum-Method-Learning-Loop.md`](../examples/EX-001-Minimum-Method-Learning-Loop.md)
- [`../examples/EX-002-Adaptive-Servo-Search-Lab.md`](../examples/EX-002-Adaptive-Servo-Search-Lab.md)
- [`../examples/EX-003-SOS-Transition-Retrieval-Lab.md`](../examples/EX-003-SOS-Transition-Retrieval-Lab.md)
- [`../examples/EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md`](../examples/EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md)

---

**Research position:** RP-003 offers a falsifiable engineering program for method learning, not a claim of demonstrated autonomous general intelligence. Its strongest near-term contribution will be a small, inspectable, budget-bounded system in which candidate methods, failed transfers, planning revisions and independent validations can all be traced and compared.
