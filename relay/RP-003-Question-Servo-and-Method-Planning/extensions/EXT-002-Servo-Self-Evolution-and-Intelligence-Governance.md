# EXT-002 — Servo Self-Evolution and Intelligence Governance

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Artifact:** `extensions/EXT-002-Servo-Self-Evolution-and-Intelligence-Governance.md`  
**Version:** v0.1.0 (research design)  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed architecture and testable hypotheses; not a validated autonomous self-improvement system  
**License:** Apache-2.0

---

## Abstract

Intelligence Servo is proposed as a cross-cutting service plane for retrieving, selecting, adapting, evaluating, and maintaining methods used by a bottom-up method-learning system. This extension develops a further requirement: Servo must be able to improve its *own* retrieval policies, representations, routing, and governance, rather than merely manage the evolution of other methods or Brain Units (BUs). The proposal distinguishes operational service, evidence-producing evaluation, and controlled evolution. It offers a minimal record-and-replay path for an MVP, then sketches optional evolution threads/agents and promotion controls for later work. The governing boundary is explicit: self-evolution is a research objective, **not** a prerequisite for the first RP-003 MVP. No component may unilaterally redefine its own success criteria, expand its authority, or promote an unvalidated change.

**Design maxim:** *Minimum Viable Structure, Maximum Observable Learning.*

## 1. Purpose and scope

The third RP-003 discussion identified two distinct Servo responsibilities:

1. **External intelligence stewardship:** discover, retrieve, invoke, compare, maintain, improve, retire, or relay methods and capabilities used by other BUs.
2. **Servo self-evolution:** observe the effectiveness of Servo's own retrieval and selection behavior, propose alternative policies, evaluate them, and adopt them only through controlled validation.

This extension is about the second responsibility and its interaction with the first. It is **not** a mandate to build a general autonomous agent society, a universal governance layer, or an unrestricted self-modifying runtime.

### 1.1 Questions addressed

- Which parts of Servo can be learned or revised without destabilizing the service?
- How can a failed search become evidence for a better future search policy?
- How can a new policy be compared against an incumbent on equivalent tasks?
- What should remain immutable or externally controlled during an evolution trial?
- How can these capabilities be introduced incrementally, after the basic RP-003 loop works?

### 1.2 Explicit non-goals for v0.1.0

- Recursive creation of unlimited BUs, agents, or evolution threads.
- Automatic deployment of arbitrary code or changes to permissions.
- Complete classification and centralized ownership of all Residuals/Gaps.
- Formal proof of convergence, general intelligence, or ASI.
- A global optimum for method selection or resource allocation.

## 2. Position within RP-003

The baseline RP-003 path is:

`Root Question → LLM/Servo Search → TaskGraph/PRD → ActionGraph/ERD/Prompt → Execution/Validation → Method Slice/SOS Archive`.

Servo provides services **across** this path. It is not simply the final stage of a sequential pipeline. A planning BU can ask Servo for relevant method slices; Validation can ask for counterexamples; Question Generation can ask for known gaps; an archive can expose newly validated transitions.

Self-evolution is a slower, separately controlled feedback loop:

`Servo trace → performance comparison → candidate policy → offline replay → bounded trial → independent validation → promote/reject/rollback`.

The first loop should function even if the second is disabled. This separation is essential for a credible MVP and for diagnosing regressions.

## 3. What exactly may evolve?

Treat Servo as a collection of versioned *policies and representations*, not as a monolithic self-rewriting intelligence.

| Surface | Examples of proposed changes | Typical evidence |
|---|---|---|
| Retrieval routing | choose keyword, structural, transition, or hybrid retrieval | relevance and retrieval cost |
| Granularity policy | move from method family to method slice or operation detail | marginal improvement per search step |
| Perspective policy | change cost, feasibility, safety, robustness, or causal lens | task-conditioned precision/recall |
| Query formulation | reformulate a query using constraints or a known failure | improved candidate quality |
| Ranking/scoring | alter weights, calibration, diversity, uncertainty treatment | ranking and downstream success |
| Stopping/escalation | stop, broaden, request clarification, or escalate | cost, latency, unresolved risk |
| Memory/indexing | add or reorganize indexed evidence or SOS features | retrieval accuracy and maintenance cost |
| Capability governance | flag stale, unsafe, duplicate, or unsupported methods | audit and regression outcomes |

A change to one surface may affect others. The experiment record therefore needs an explicit *change scope* and versioned dependencies. Initially, prefer one policy change per experiment.

## 4. Three logical functions, not necessarily three new BUs

### 4.1 Servo Runtime — serve current tasks

Receives a request, searches with bounded resources, returns candidates with provenance, and logs decisions. It should expose enough information to reconstruct *why* a candidate was returned or a search was stopped.

### 4.2 Servo Evolution — propose improvements

Examines traces, failures, and comparative results. It can generate candidate policies, new perspectives, alternative indexes, or revised stopping rules. An LLM, deterministic rule, or specialized agent may implement this role. **A distinct evolution agent is optional**, not an architectural assumption.

### 4.3 Validation and Governance — decide promotion

Tests candidate policies against preserved evaluation cases and operational constraints. The validation function should be logically independent of the candidate generator, even if the MVP runs both in one process. Production promotion remains under an authorized controller.

**Boundary:** the candidate policy cannot edit the protected test set, its own evaluation thresholds, or its permitted action scope as part of the same promotion request.

## 5. Adaptive search as the first learning target

The most practical initial target is variable-granularity, variable-perspective, on-demand search.

Represent a search decision as:

$$
 a_t=(g_t,p_t,r_t,b_t)
$$

where `g` is granularity, `p` is perspective, `r` is retrieval route, and `b` is the remaining budget. The controller observes the task and available feedback:

$$
 a_{t+1}=\pi_{\theta}(q,\mathcal E_t,\mathcal R_t,\mathcal C_t)
$$

Here `q` is the task, `E` is accumulated evidence, `R` is observed residual or uncertainty, and `C` is measured cost. This is a *design notation*, not a claim that a trained optimal policy already exists.

### 5.1 MVP policy

Start with a transparent heuristic:

1. Search at coarse granularity under the requested perspective.
2. Rank candidates and inspect coverage, constraints, and evidence quality.
3. If confidence is insufficient, refine the highest-value region or change perspective.
4. Stop on a budget limit, sufficient supported coverage, or diminishing returns.
5. Return results **and** a trace of route choices, misses, and unresolved questions.

### 5.2 Candidate policy improvements

Examples: refine earlier for hard constraints; switch perspective after repeated near-duplicates; prefer transition search for a target state-change query; stop earlier when all remaining candidates violate a non-negotiable constraint. Each is a hypothesis requiring task-conditioned validation.

### 5.3 Cost and quality must be evaluated together

Do not equate more retrieved items with more intelligence. Compare quality at equal budgets and cost at equal quality thresholds. A candidate is not an improvement if it achieves marginally higher relevance through disproportionate cost or increased unsafe recommendations.

## 6. Minimal evidence objects

Avoid premature ontology design. Four small records are sufficient to begin:

```yaml
servo_request:
  request_id: req-017
  source_bu: planning
  task_ref: task-004
  goal: find candidate operations for a constrained scheduling task
  perspective: feasibility
  granularity: method-family
  budget: {max_steps: 4, max_candidates: 12}

servo_trace:
  trace_id: trace-017
  request_id: req-017
  policy_version: servo-search-v0
  steps:
    - {route: structural, perspective: feasibility, granularity: method-family}
    - {route: sos, perspective: constraint-preservation, granularity: operation}
  selected_refs: [method-008, sos-013]
  observed_gap: insufficient evidence for transfer under capacity constraint

change_proposal:
  proposal_id: proposal-003
  target_surface: perspective-routing
  incumbent_version: servo-search-v0
  candidate_version: servo-search-v0-candidate-3
  hypothesis: switch to constraint-preservation after first infeasible result
  change_scope: search-policy-only
  evidence_refs: [trace-017]

promotion_decision:
  proposal_id: proposal-003
  decision: hold
  reason: not enough independent evaluation cases
  evaluator_ref: eval-suite-v1
  authorized_by: controller
```

These are illustrative contracts, not mandatory schemas. The canonical minimal request/response contract belongs in `specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`; adaptive search details belong in `specs/SPEC-002-Adaptive-Servo-Search.md`.

## 7. Self-evolution lifecycle

A controlled candidate proceeds through the following states:

`Observe → Localize → Propose → Replay → Compare → Bounded Trial → Decide → Archive`.

**Observe:** collect a task-specific trace, including unsuccessful retrieval and stopping decisions.  
**Localize:** identify the smallest plausible policy surface responsible for a failure or excess cost.  
**Propose:** specify a bounded alternative and a falsifiable expected effect.  
**Replay:** run incumbent and candidate on identical frozen cases.  
**Compare:** measure task quality, resource use, failure types, and variance.  
**Bounded trial:** if replay supports it, evaluate in a limited non-destructive environment.  
**Decide:** promote, reject, revise, hold, or rollback through independent governance.  
**Archive:** retain successful and failed attempts, scope, evidence, and regression history.

A rejection is a useful method-learning event when it identifies a counterexample or an applicability boundary. The system should not repeatedly rediscover the same failed change without new evidence.

## 8. Governance invariants

The following are proposed invariants for any trial that may affect operational behavior:

**G1 — Bounded authority.** Candidate policies cannot gain new tools, credentials, deployment permissions, or access rights by modifying their own code or prompts.

**G2 — Independent acceptance.** Protected benchmarks, acceptance thresholds, and promotion permissions are controlled outside the candidate's change scope.

**G3 — Reproducibility.** Preserve incumbent/candidate versions, task inputs, environment, budgets, and evaluation outputs sufficient for comparison.

**G4 — Reversibility.** Keep a known-good policy and a tested rollback path; avoid irreversible production changes in MVP experiments.

**G5 — Evidence provenance.** Preserve the source and scope of claims, especially for weak evidence and cross-domain SOS transfers.

**G6 — Failure visibility.** Do not silently discard rejected candidates, failed searches, regressions, or unresolved constraints.

**G7 — Resource limits.** Bound evolution trials by time, search steps, compute cost, and allowed side effects.

**G8 — No self-certified success.** A candidate's own narrative explanation is not sufficient validation evidence.

These safeguards are intentionally more specific than a generic instruction to 'be safe': they identify what must remain controlled when Servo becomes a learning object.

## 9. Relationship to Residuals, Gaps, and Question Generation

Residuals may arise in any BU. RP-003 deliberately does **not** assign universal ownership of residual discovery, taxonomy, resolution, or archiving to Servo. For the MVP, record a lightweight observation:

`Source → Observation/Gap → Attempt → Outcome`.

Servo may consume such observations to improve search. Question Generation may convert some into candidate Root Questions. Validation may produce counterexamples; Planning may revise a TaskGraph. The routing rule should be discovered through examples rather than fixed prematurely.

A proposed Servo self-improvement question might be: *Why does the current search policy miss feasible SOS operations under a new perspective?* The question is not automatically authorized for execution. It first passes task prioritization and resource checks.

## 10. External intelligence governance

Servo's stewardship of other methods can use the same evidence discipline without requiring those methods to be self-modifying. A minimal capability registry may store:

- capability identifier and version;
- task/perspective applicability;
- required inputs, constraints, and outputs;
- supporting examples and counterexamples;
- validation status and known limitations;
- replacement, rollback, or deprecation relationships.

An archive entry is not a proof of capability. Historical success under one context should not be promoted to universal competence. For SOS transfer, applicability must be checked under the target context using CEVI-guided comparisons and explicit preconditions.

## 11. Evolution threads and agents: future design, not MVP dependency

Later work may use several specialized evolution threads:

| Candidate thread | Investigates | Escalation trigger |
|---|---|---|
| Retrieval-quality thread | missing or irrelevant results | repeated validated misses |
| Perspective thread | useful alternate lenses | persistent constraint mismatch |
| Index-maintenance thread | stale, duplicated, or unindexed transitions | retrieval degradation |
| Cost-control thread | latency, token/compute use | budget overruns |
| Method-governance thread | outdated or contradicted method claims | new counterexamples |
| Meta-evaluation thread | benchmark drift and overfitting | replay/field divergence |

Threads should share a bounded experiment queue and a single promotion authority. Running many agents concurrently is not evidence of better self-evolution; it may increase noise, correlated errors, and evaluation cost.

## 12. Evaluation design and falsifiable hypotheses

### H1 — Adaptive retrieval efficiency

Against a fixed-granularity, fixed-perspective baseline, a bounded adaptive Servo policy improves downstream candidate utility at matched search cost on a predeclared task set.

**Falsification:** no consistent improvement on held-out tasks, or gains vanish when budget and candidate count are matched.

### H2 — Trace-driven policy revision

A policy change proposed from localized failure traces outperforms an equally sized random or manually chosen policy change on independent replay cases.

**Falsification:** improvements appear only on the originating traces, not on held-out cases.

### H3 — Controlled promotion reduces regressions

An evaluation gate with frozen tests and rollback reduces the frequency or severity of harmful policy promotions compared with ungated replacement.

**Falsification:** the gate fails to detect meaningful regressions or introduces unacceptable overhead without risk reduction.

### H4 — Cross-task transfer has bounded value

Servo learns reusable search-policy adaptations across related tasks without degrading performance on unrelated tasks beyond an explicit tolerance.

**Falsification:** apparent gains depend on leakage, narrow benchmark tuning, or unreported regressions.

**Suggested metrics:** downstream task success, constraint violations, top-k candidate utility, calibration, search steps, latency, total compute/token cost, false-transfer rate, regression count, and rollback success. Report variance and negative cases, not only aggregate means.

## 13. Concrete MVP experiment: policy replay

**Task:** retrieve feasible operations for a small, constrained scheduling problem using a frozen method/SOS corpus.

**Baseline A:** fixed keyword/structural search and fixed perspective.  
**Baseline B:** fixed two-pass search (coarse then fine).  
**Candidate C:** adaptive search that changes perspective after evidence of constraint incompatibility.

**Procedure:**

1. Prepare a small labeled task set, including easy cases, misleading analogies, and infeasible transfers.
2. Freeze the corpus, labels, budgets, and evaluation rules before comparing policies.
3. Run all policies on the same tasks with the same candidate and cost ceilings.
4. Evaluate feasible-operation recall, invalid recommendations, ranking quality, and cost.
5. Inspect where C wins or fails; preserve trace-level explanations.
6. Optionally propose a revised C, but validate it on a separate held-out set.
7. Archive the result without automatically promoting the policy to production.

**Minimum acceptance for the experiment:** reproducible traces, fair baselines, recorded failures, and an explicit decision. Statistical superiority is not required to declare the experiment informative.

## 14. Failure modes and countermeasures

| Failure mode | Mechanism | Countermeasure |
|---|---|---|
| Self-confirmation | candidate chooses favorable tests | protected evaluation suite |
| Reward/metric gaming | optimize proxy rather than task utility | multiple metrics and downstream validation |
| Search thrashing | repeated perspective/granularity switching | switching costs and step limits |
| Catastrophic forgetting | new routing harms old task families | regression replay across task strata |
| Index contamination | weak or fabricated evidence treated as validated | provenance and validation labels |
| False SOS transfer | similar state changes hide incompatible preconditions | CEVI scope checks and counterexamples |
| Agent proliferation | too many self-improvement threads | bounded queue and explicit ownership |
| Silent policy drift | unversioned prompts/rules change behavior | versioned artifacts and trace logging |
| Circular governance | Servo changes its own gate | independent authority boundary |

## 15. Open residuals — deliberately unresolved

1. Should Servo remain one BU, become a service plane with several BUs, or be a shared interface implemented by multiple components?
2. Which residual categories emerge empirically, and who should handle them?
3. When is a perspective switch more useful than a granularity refinement?
4. What representation best supports transition-index retrieval across domains?
5. Which policy improvements genuinely transfer across tasks and which are task-specific?
6. What evidence threshold is sufficient for limited trial versus production promotion?
7. How should evolution threads compete for finite experiment budgets?
8. Can a lightweight independent evaluator avoid becoming a second large architecture?
9. How should Question Generation prioritize self-improvement against user-facing work?
10. What is the smallest meaningful interface between Servo evolution and Method Archive?

These are **research questions**, not missing mandatory modules. Keep them visible in `research/OPEN-RESIDUALS-AND-RELAY.md` and resolve them only when experiments supply discriminating evidence.

## 16. Recommended relay sequence

**Now (RP-003 MVP):** version search policies, log traces, run a bounded adaptive-search experiment, and preserve failures. No autonomous self-modification required.

**Next:** generate candidate search-policy revisions from observed failures; compare them by offline replay and frozen evaluation.

**Later:** add bounded evolution threads, controlled promotion, method governance, and cross-domain policy transfer only when they show incremental value.

**Long horizon:** investigate meta-method learning in which Servo learns how to learn, while preserving independent validation and explicit authority boundaries. Do not treat open-ended recursive improvement as established capability.

## 17. Relationship to companion work

- **RP-003 main text:** overall MVP architecture, two-stage planning, and scope.
- **EXT-001:** Question Generation BU, Root Questions, and AQSI connection.
- **EXT-003:** positive, negative, and alternating CCC search/constraint operations.
- **EXT-004:** perspective contour-flooding clustering as a candidate localization mechanism.
- **EXT-005:** SOS transition retrieval and CEVI-guided method transfer.
- **SPEC-001 / SPEC-002:** minimal BU contracts and adaptive Servo search behavior.
- **EX-002:** adaptive Servo search experiment and baseline comparisons.
- **Research files:** claims, hypotheses, open residuals, and MVP validation roadmap.

Related research programs include AQSI, MET, DGML-IFL, CEVI, CDE, and the RP-001/RP-002 Relay Pieces. These are conceptual connections, not claims of completed integration.

## Conclusion

The key insight is recursive but operationally bounded: **Servo should eventually be able to learn how to improve the methods by which it serves and improves other methods.** The first engineering obligation, however, is simpler: make its decisions observable, compare alternatives fairly, preserve failures, and introduce controlled change only after validation. This preserves the ambition of self-evolving structural intelligence without sacrificing the tractability of the RP-003 MVP.

---

*End of EXT-002 — Servo Self-Evolution and Intelligence Governance (v0.1.0).*
