# RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning

**Subtitle:** An MVP-Oriented Relay Piece for Bottom-Up Method Learning, Transition Retrieval, and Controlled Structural Evolution  
**Version:** 0.1.0 (research proposal)  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Design hypotheses; not an implemented or empirically validated system  
**Parent context:** RP-001 / RP-002 method-learning relay sequence  
**License:** Apache-2.0 (proposed repository convention)

## Abstract

This Relay Piece proposes an intentionally small engineering foundation for bottom-up method learning. It integrates (1) a Question Generation Brain Unit (BU) that can originate candidate tasks beyond human prompts, (2) an Intelligence Servo BU that retrieves and adapts methods using variable granularity, perspective, and on-demand search, and (3) a two-stage planning loop that transforms TaskGraph/PRD into ActionGraph/ERD/Prompt artifacts. Three optional algorithmic extensions are examined: positive/negative/alternating CCC, perspective contour-flooding clustering, and State–Operation–State (SOS) transition retrieval supported by contextual, bounded matching (CEVI). The immediate goal is not a complete autonomous intelligence architecture. It is a traceable minimum loop that can be compared against baselines, falsified, and revised. **Minimum Viable Structure, Maximum Observable Learning** is the governing engineering principle. The location and ownership of residuals/gaps, the internal organization of Servo self-evolution, and the ultimate boundaries between BUs remain open questions.

---

![Fig-001 — Minimum Architecture](figures/Fig-001-RP003-Minimum-Architecture.png)

**Figure 1. RP-003 Minimum Architecture.** The minimum method-learning architecture connects question intake, adaptive Servo search, two-stage planning, execution, independent validation, and method archiving. Logical BU roles do not imply separate runtime processes. Residual/Gaps ownership remains open for empirical discovery.
  
---

## 1. Motivation and research boundary

RP-001 introduced a bottom-up method-learning loop and cooperating BUs; RP-002 investigated generative method control and engineering governance. RP-003 narrows the next step to a demonstrable runtime path. The principal problem is not whether a large architecture can be drawn, but whether a small system can: receive a question; retrieve relevant methods; produce a task specification; derive executable actions; test those actions; and retain an evidence-linked method slice for reuse.

**In scope for the first MVP:** a human-supplied root question; an LLM-assisted planner; a Servo search interface; a minimal TaskGraph and ActionGraph; explicit validation outcomes; and a reusable record of one attempted method. **Optional experimental tracks:** SOS transition retrieval and adaptive search policy. **Deferred:** autonomous question selection at scale, fully autonomous Servo self-modification, distributed agents, comprehensive residual ontology, and generalized intelligence claims.

The architecture is a working hypothesis, not a fixed BU taxonomy. A function may initially be a routine or prompt rather than a dedicated agent. BU separation should be justified by observed interface and failure patterns.

## 2. Root questions and the Question Generation BU

A planning root can originate externally (human instruction, API, environmental event) or internally (observed gap, failure, opportunity, capability deficit, or improvement objective):

\[
Q_{root} \in Q_{external} \cup Q_{endogenous}.
\]

The Question Generation BU is a proposed **source and candidate-selection interface**, not a prerequisite for the first end-to-end test. AQSI supplies relevant conceptual background for autonomous questioning. Its first contract is deliberately minimal:

- **Input:** observations, unresolved issues, optional goals and budget.
- **Output:** candidate question, origin/provenance, expected value, uncertainty, and constraints.
- **Decision:** accept, defer, merge, or reject a candidate; no autonomous execution authorization is implied.

Question volume is not evidence of question quality. A future governor should compare value, feasibility, verification cost, and risk, and preserve externally defined authority boundaries. Growing autonomy in question generation is a research direction, **not evidence of achieving or inevitably approaching ASI**.

## 3. Intelligence Servo: service plane and learning object

Servo is the cross-cutting intelligence service used by both planning stages and potentially by other BUs. Its first responsibilities are to retrieve candidate methods and evidence, choose search settings, return ranked alternatives, and explain what remains unverified. Servo may later manage method versions, retire poor strategies, and experiment with its own routing and search policies.

Two distinct loops must be separated:

1. **External intelligence evolution:** improve methods, policies, tools, and other BUs using validated observations.
2. **Servo self-evolution:** improve Servo's own indexes, routing, retrieval, scoring, and stopping rules.

Self-evolution must be gated by held-out evaluations, traceable changes, regression tests, and rollback. Servo must not silently change both a policy and the benchmark that certifies it. The MVP implements only **logging and proposal of improvements**, not unrestricted self-modification.

### 3.1 Variable granularity, perspective, and on-demand search

Represent a search request as

\[
Search(q,g,p,b,C),
\]

where `q` is the query, `g` the granularity, `p` the perspective, `b` the resource budget, and `C` the constraints. Coarse search retrieves method families; medium search retrieves specific representations or strategies; fine search retrieves operations, parameter choices, counterexamples, or repairs. Perspectives can include cost, robustness, feasibility, explainability, data requirements, and risk.

An adaptive controller may propose

\[
(g_{t+1},p_{t+1},b_{t+1})=\pi(q,E_t,R_t,C_t),
\]

with evidence `E_t` and observed residuals `R_t`. This equation is a **design abstraction**, not a trained or validated policy. Early implementation may use a transparent rule table. Search stops on adequate evidence, exhausted budget, diminishing expected benefit, or escalation conditions. Always log settings, results, cost, and reason for stopping.

## 4. CCC: positive, negative, and alternating operations

The proposed CCC family includes: **positive/conjugate** convergence across unaligned perspectives; **negative/exclusion** through counterexamples or invalid constraints (the “skirt trimming” metaphor); and **alternating** cycles that support, falsify, and re-localize candidates.

For hard constraints only, a conceptual candidate-set update is:

\[
\Omega^*=(\bigcap_i S_i)\setminus(\bigcup_j E_j).
\]

This is **not** a faithful representation of uncertain evidence. In real applications, each exclusion must carry a predicate, context, scope, confidence, and provenance. A failure in one region does not justify deleting a method globally. Whether exclusion should formally be classified as a variant of Unaligned AND or as a peer operator under a broader CCC umbrella is left open. A minimal test compares positive-only, negative-only, and alternating policies under identical budgets.

## 5. Perspective contour-flooding clustering

For a perspective-dependent scalar field `f_p(x)`, define the sublevel set at threshold `h`:

\[
W_h=\{x\mid f_p(x)\le h\}.
\]

As the threshold rises, connected components emerge and merge, giving a multi-scale clustering or localization view. This relates to established watershed, single-linkage, merge-tree, and 0-dimensional persistence ideas. The proposed research increment is **Servo-guided choice of perspective, scalar measure, resolution, and threshold schedule**, not a claim that threshold flooding is new. Biological plausibility and evolutionary priority are separate hypotheses requiring evidence. This method is an optional extension, not a dependency of the MVP.

## 6. SOS transition intelligence and method transfer

The basic record is

\[
SOS=(S_A,O,S_B),
\]

where `S_A` is a starting state, `O` an operation or method, and `S_B` an observed resulting state. The extended engineering record is

\[
T=(S_A,O,S_B,C,E,V),
\]

where `C` holds context/preconditions, `E` evidence/provenance, and `V` validation outcome. **Include failed and partial transitions**, not just successes.

Four retrieval paths can be compared:

- **Source-state index:** find similar starting conditions.
- **Target-state index:** find desired outcomes.
- **Operation index:** find candidate procedures and prerequisites.
- **Transition index:** find similar *state-change relations*, including directional effects.

The user/task constraints filter candidates; CEVI-inspired contextual matching compares source states, target states, and transformations under explicit perspectives and tolerances. Structural similarity alone does not establish causal transfer or safe applicability. Every suggestion must expose assumptions, contraindications, evidence, uncertainty, and a proposed validation probe.

Exact-key lookup (e.g., hash maps), approximate feature search, and directional or bidirectional retrieval are separate capabilities. Bidirectional search requires meaningful predecessor models; many operations are not invertible. The relationship to case-based reasoning, planning transitions, experience replay, and skill-transfer literature must be evaluated before novelty claims.

## 7. Two-stage planning: TaskGraph/PRD and ActionGraph/ERD/Prompt

### Stage A — TaskGraph / PRD: What and why?

1. LLM produces an initial overview, goals, constraints, and candidate handles.
2. Servo retrieves relevant evidence and methods at appropriate granularity and perspective.
3. LLM revises the TaskGraph/PRD, recording assumptions and unresolved issues.
4. Repeat selectively until a testable task specification and acceptance criteria exist, or stop/escalate.
5. Human review may participate, especially for objectives, scope, risk, and authority.
6. Potential transfer operations may be noted, but detailed feasibility work is normally deferred.

### Stage B — ActionGraph / ERD / Prompt: How, with what evidence?

1. LLM derives candidate operations, dependencies, resources, interfaces, and prompts from the TaskGraph.
2. Servo searches for applicable methods, SOS transitions, failure cases, and constraints.
3. LLM synthesizes a revised ActionGraph/ERD/Prompt set.
4. Iterate targeted search and revision; perform critique, counterexample checks, and feasibility probes.
5. Specify validation outcomes, retry/revision rules, evidence capture, and Servo feedback.
6. Allow **backward revision** of TaskGraph if execution feasibility contradicts requirements.

A Task–Action Consistency Contract maps each objective to supporting actions and each action to its intended objective. “PRD,” “ERD,” and “Prompt” are context-specific artifacts; the TaskGraph and ActionGraph are the more general structural abstractions. This is an iterative process, **not a rigid waterfall**.

### 7.1 Minimal shared iteration

```text
question -> LLM draft -> identify unresolved observation(s)
         -> Servo on-demand retrieval -> LLM revision
         -> critique / bounded validation
         -> accept, revise, retry, reject, or escalate
```

Residual extraction can initially be a simple note generated at any stage. RP-003 deliberately **does not assign all residuals/gaps to a central BU**. Their stable types, ownership, and routing should be learned from traces.

## 8. Validation, evidence, and method relay

Validation occurs at three levels: task (coherent and measurable objectives), action (preconditions, constraints, counterexamples, feasible execution), and runtime (observed outcomes, cost, safety, drift). Suggested outcomes are `ACCEPT`, `REJECT`, `REVISE`, `RETRY`, and `ESCALATE`; the distinctions should be explicit in logs.

A successful or failed attempt should produce a compact **Method Slice**:

```yaml
method_slice_id: ms-001
question_id: q-001
taskgraph_version: tg-001
actiongraph_version: ag-001
method_or_operation: "..."
context_and_preconditions: "..."
observed_result: "..."
validation_status: ACCEPT | REJECT | REVISE | RETRY | ESCALATE
evidence_refs: []
residual_notes: []
search_trace_ref: "..."
```

The slice is an evidence-bearing artifact, not proof of general transferability. Archive and replay are part of the minimum loop; generalized method evolution is deferred until repeatable patterns are observed.

## 9. Minimum viable architecture and interfaces

The first runnable path is:

```text
Human Root Question
       |
       v
LLM + Servo Search (with trace)
       |
       v
TaskGraph / PRD
       |
       v
ActionGraph / ERD / Prompt
       |
       v
Bounded Execution / Validation
       |
       v
Method Slice + SOS Attempt Record
```

The Question Generation BU can initially supply **one manually approved candidate question** through the same root interface. Servo self-evolution can initially write **one improvement proposal** without deploying it. This avoids requiring a fully autonomous loop to test planning and retrieval.

Minimum interface objects:

| Object | Required fields | Not required in v0.1.0 |
|---|---|---|
| RootQuestion | ID, text, source, constraints | autonomous question governor |
| ServoRequest | query, perspective, granularity, budget | learned routing policy |
| ServoResult | candidates, evidence refs, score rationale, trace | globally calibrated confidence |
| TaskGraph | tasks, dependencies, objectives, acceptance criteria | universal task ontology |
| ActionGraph | actions, prerequisites, mappings, validation plan | full autonomous execution engine |
| ValidationRecord | outcome, observation, evidence, limitations | general-purpose verifier |
| MethodSlice / SOS | states, operation, context, outcome, provenance | universal transfer guarantee |

**MVP acceptance criteria:** a reproducible task is processed end-to-end; every proposed operation is linked to its source or rationale; validation is recorded; at least one method slice can be retrieved for a later attempt; and a failure can be represented without fabricating success.

## 10. Three controlled MVP experiments

### EX-001 / EX-004: planning loop

Compare (A) single-pass LLM planning, (B) multi-pass LLM self-revision without retrieval, and (C) LLM–Servo iterative planning. Use the same task set and comparable compute budgets. Measure requirement coverage, action feasibility, counterexample detection, runtime success, cost, and reproducibility. Include both successful and failed tasks.

### EX-002: adaptive Servo search

Compare fixed top-k retrieval, fixed multi-granularity retrieval, and bounded adaptive granularity/perspective search. Measure relevant-method recall, downstream usefulness, cost, search iterations, and stopping behavior. Report ablations: changing perspective only versus granularity only.

### EX-003: SOS transition retrieval

Compare source-state-only, operation-only, transition-aware, and CEVI-guided transition retrieval. Use held-out transfer tasks with deliberately misleading analogies. Measure valid candidate recall, successful adaptation, false-transfer rate, and validation cost. Preserve unsuccessful cases as exclusion evidence.

**No experiment is assumed to outperform its baseline.** Negative results and scoped counterexamples are first-class outputs.

## 11. Claims, evidence levels, and falsification

| Claim / hypothesis | Current status | Falsification route |
|---|---|---|
| Autonomous question sources can augment human roots | Design hypothesis | Test whether generated questions lead to verified improvements rather than task inflation |
| Adaptive Servo search improves useful retrieval under a budget | Testable hypothesis | Compare against fixed search with matched costs |
| Transition-aware retrieval improves cross-task method selection | Testable hypothesis | Held-out transfer benchmarks and false-transfer controls |
| Alternating CCC improves localization of failure regions | Testable hypothesis | Compare positive-only and negative-only alternatives |
| Two-stage planning improves feasibility and traceability | Testable hypothesis | Compare against single-pass and self-revision baselines |
| Servo can improve its own policies safely | Future research | Independent benchmarks, rollback and regression evaluation |

Related research must be acknowledged: case-based reasoning, automated planning, hierarchical retrieval, model-based RL, program synthesis, verification, and meta-learning. This Relay Piece proposes a **particular integration and test program**, not demonstrated academic priority or superiority.

## 12. Open residuals and deliberate leftovers

1. **Residual/Gaps ownership:** Which BU should detect, store, route, or resolve different kinds of gaps? Leave open; log source, observation, attempt, and outcome first.
2. **BU boundaries:** Which interfaces justify independent agents, and which should remain simple functions?
3. **Servo self-evolution:** How to separate runtime service, policy experiments, governance, and independent acceptance tests?
4. **Question governance:** How to prioritize internally generated questions without reward hacking or runaway compute?
5. **Perspective design:** How are measures selected, compared, and changed without overfitting?
6. **CCC semantics:** Under which formal definition are positive and negative CCC unified?
7. **Contour flooding:** When does perspective-adaptive flooding beat conventional clustering baselines?
8. **CEVI transfer boundary:** How to distinguish useful structural analogy from invalid causal transfer?
9. **Execution safety:** Which actions need human approval, sandboxing, or external verification?
10. **Evidence portability:** Which method-slice fields are necessary across domains?

Each unresolved issue should be logged with evidence and an optional next probe; **an open issue is not a mandate to add a new BU**.

## 13. Relay roadmap

**R0 — Documentation and conformance:** finalize minimal objects, fixtures, trace schema, and validation expectations.  
**R1 — One vertical slice:** one human root question through planning, bounded execution, validation, and method-slice storage.  
**R2 — Controlled retrieval experiments:** adaptive Servo and SOS indexes, with baselines and failures.  
**R3 — Optional autonomous question candidate:** propose a question from an observed gap; require approval before execution.  
**R4 — Governed evolution:** only after repeated evidence, trial Servo policy changes with rollback and independent tests.

### Companion files

- `extensions/EXT-001-Autonomous-Question-Generation-and-Root-Tasks.md`
- `extensions/EXT-002-Servo-Self-Evolution-and-Intelligence-Governance.md`
- `extensions/EXT-003-Positive-Negative-and-Alternating-CCC.md`
- `extensions/EXT-004-Perspective-Contour-Flooding-Clustering.md`
- `extensions/EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md`
- `specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`
- `specs/SPEC-002-Adaptive-Servo-Search.md`
- `specs/SPEC-003-Two-Stage-Planning-Loop.md`
- `specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md`
- `examples/EX-001-Minimum-Method-Learning-Loop.md`
- `examples/EX-002-Adaptive-Servo-Search-Lab.md`
- `examples/EX-003-SOS-Transition-Retrieval-Lab.md`
- `examples/EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md`
- `research/CLAIMS-AND-EVIDENCE.md`
- `research/TESTABLE-HYPOTHESES.md`
- `research/OPEN-RESIDUALS-AND-RELAY.md`
- `research/MVP-VALIDATION-ROADMAP.md`

These are planned companion documents; listing them here does not assert that they have already been generated.

## Conclusion

RP-003 shifts the focus from describing a comprehensive method-learning architecture to **testing a small, observable path that can teach us what architecture is needed**. Question Generation provides a future source of autonomous roots; Servo provides the immediate retrieval and adaptation lever; two-stage planning provides a practical bridge from goals to actions; and validation plus method slices closes the learning loop. CCC, contour flooding, and SOS transition indexing remain distinct, falsifiable extensions. The system's own organization is a research object: **build the minimum, observe the residuals, and let evidence guide the next structural delta.**

---

*Research note: All proposed mechanisms and performance advantages are hypotheses until evaluated against suitable baselines. This text is a design relay, not an empirical results paper.*
