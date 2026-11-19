# GLOSSARY — DGML-IFL v0.1.0

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document type:** Canonical terminology, semantic boundaries, and cross-reference guide  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Research definitions and proposed contracts; not an empirically validated implementation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0

> **Terminology rule:** Distinguish a proposed mechanism from a verified result; a recorded execution from a reusable method; a plausible counterexample from independently verified evidence; and a transfer attempt from demonstrated transfer.

[README](README.md) · [START HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [RIFL research](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) · [Method episodes](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) · [Minimal kernel](specs/SPEC-001-Minimal-Method-Learning-Kernel.md)

---

## 1. Purpose, scope, and conventions

This glossary fixes the working vocabulary of the DGML-IFL research program. It is intended for authors, implementers, reviewers, and independent Relay participants who need consistent meanings across six research papers, three specifications, three experimental cases, five extensions, and six architecture figures. Definitions are **operational proposals** unless accompanied by separately identified empirical evidence. They are not assertions about the internal representations of any particular LLM.

**Conventions.** A **method** is a conditional, inspectable procedure rather than a single answer. A **method instance** is its execution on a particular task. **Evidence** has provenance, scope, and validation status. **Learning** is an empirical claim about improved future behavior, not a synonym for logging or changing a graph. **Validation** always has a stated claim, baseline, domain, and test protocol. Capitalized names identify proposed framework objects; lowercase uses may be informal.

**Status tags used in this glossary:** *Defined* (the project specifies its intended meaning), *Proposed* (architecture or mechanism awaiting validation), *Candidate* (awaiting independent testing), *Validated-in-scope* (only when an external test supports a bounded claim), and *Leftover* (unresolved). No glossary entry itself confers empirical validation.

---

## 2. Foundational research terms

### DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization

The research program investigating how systems may discover, select, challenge, revise, compose, remember, and transfer **methods** using explicit residuals, evidence, and retained decision paths. **Dynamic** means behavior can adapt to new evidence; **growing** means method structures can acquire or reorganize components; **compositional** means methods can be combined under interface contracts; **iterative** means evaluation can trigger revision. These are research objectives, not established performance properties.

### Structural Intelligence (SI)

The broader approach of representing and operating on explicit structures—such as objects, relations, constraints, control policies, scoring systems, and paths—to support auditable reasoning and adaptation. Within DGML-IFL, SI contributes **explicit localization, control, verification, and memory**; it is not assumed to replace LLMs.

### Large Language Model (LLM)

A learned model that generates and transforms language and related representations. In this program, LLMs can propose hypotheses, counterexamples, questions, and candidate methods. Their output is **not automatically independent evidence** or a validated method.

### Implicit Method Competence

Observable ability to perform method-like reasoning or procedural choices without an explicit, externally inspectable method record. This is a behavioral description; it **does not establish** that the LLM internally stores a particular Method Graph or Calling Path.

### Explicit Method Intelligence

Proposed capability to expose method choices, evidence, revisions, decision paths, and bounded reuse as structured artifacts that can be inspected and tested. Explicit representation is a prerequisite for some forms of governance, but is not proof of better task performance.

### LLM–SI Implicit–Explicit Bridge

A proposed interface that turns LLM-generated candidate questions, hypotheses, and procedures into **structured, scoped, testable method artifacts** using SI controls and evidence protocols. The bridge is a system-design hypothesis, not a claim that LLM internal cognition is directly observable.

### Method Learning

A process that **changes future method selection, execution, composition, or evaluation** based on prior experience. A claim of successful learning requires an improvement relative to a relevant baseline on new, appropriately controlled tasks. Merely storing transcripts, adding graph nodes, or fitting one example is insufficient.

### Meta-Method Learning

Learning how to **choose, modify, combine, or evaluate methods**, including the criteria used to decide which question to ask next. It is distinct from improving a fixed task-specific method.

### Method Discovery

Producing a candidate method or method structure not previously present in the active method repertoire, typically in response to a residual or failed assumption. Novelty relative to the local repertoire is not necessarily scientific novelty, nor does it establish utility.

### Method Evolution

Evidence-governed change to a method's parameters, components, topology, applicability boundaries, or control policy. Evolution may improve, degrade, or leave performance unchanged; a version change is not an improvement claim.

### Method Composition

Combining Method Units into a larger procedure or workflow under compatible input/output, evidence, authority, and termination contracts. Composition is not assumed valid merely because components are individually useful.

### Method Transfer

Applying a method or Method Pattern to a different task, domain, agent, or context. **Successful transfer** requires evaluation in the receiving context and must account for domain shift, cost, and failure modes.

### Collective Learning

A proposed process by which independently produced method evidence and bounded patterns are shared, checked, adapted, and accumulated across actors or systems. Aggregating unsupported claims does not constitute collective learning.

---

## 3. RIFL: residuals, localization, and falsification

### RIFL — Residual-Driven Iterative Falsification and Localization

The project's central proposed operational loop: **scope → detect residual → localize → choose discriminating question → gather and verify evidence → challenge hypothesis → decide and update → record episode → iterate or stop**. Implementations may combine or reorder substeps if they preserve evidence and decision contracts. See [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) and [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md).

### Residual

An **unresolved discrepancy, unexplained observation, violated constraint, uncertainty, or uncovered failure mode** relative to a specified model, goal, or expectation. A residual must be stated with a reference expectation and scope. It is not synonymous with numerical regression error; it may be structural, semantic, or evidential.

### Method Residual

A residual concerning the **method itself**—its representation, evidence rules, control choices, applicability, composition, efficiency, or transfer—not merely the task output. Example: a procedure repeatedly asks low-discrimination questions even when better tests exist. See [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md).

### Meta-Residual

A defect in the machinery that detects, prioritizes, or addresses residuals: for example, repeated questions, systematic false alarms, premature convergence, or self-serving score changes. It motivates scrutiny of the controller, not automatic recursion without limits.

### Residual Localization

Narrowing a broad discrepancy to the **smallest consequential and testable region** of assumptions, states, features, constraints, or method decisions. Localization may be provisional and must preserve plausible alternatives when evidence is weak.

### Localization Boundary

The explicit set of objects, time intervals, hypotheses, variables, and contexts being examined. It prevents a local finding from being promoted into a universal claim.

### Scope Contract

A record specifying the problem, goals, admissible evidence, exclusions, authority, resource budget, and stopping conditions. It anchors RIFL and makes later changes reviewable.

### Hypothesis

A provisional, falsifiable explanation or method proposal with explicit predicted consequences. A hypothesis should include conditions under which it would be rejected or revised.

### Counterexample

An observation or constructed case that conflicts with a claim under the claim's stated assumptions. A **candidate counterexample** generated by an LLM is not a **verified counterexample** until checked against admissible evidence or a valid proof/simulation.

### Iterative Falsification

Repeatedly challenging the most consequential current assumption or method with discriminating tests, and using outcomes to retain, narrow, revise, or reject it. It is not indiscriminate criticism or an instruction to always reject a hypothesis.

### Discriminating Question / Critical Question

A question selected because plausible answers would meaningfully separate competing hypotheses, alter a decision, or reduce consequential uncertainty. Question value depends on the **expected decision effect**, not rhetorical sophistication.

### Autonomous Questioning

A proposed mechanism that generates, ranks, and tests questions with bounded autonomy and explicit validation. It is related to the wider **AQSI** research direction; autonomy does not waive evidence, budget, or authorization requirements.

### Question Scoring

A policy for prioritizing questions using factors such as discrimination, expected decision impact, evidence availability, uncertainty reduction, cost, and risk. Scores are **selection aids**, not calibrated probabilities unless independently established.

### Information Gain

Expected reduction in uncertainty under a specified probabilistic model. It differs from **decision value**: a question may reduce uncertainty yet not change an action, and vice versa.

### Decision Value / Expected Value of Information

Expected improvement in an explicitly specified decision objective attributable to obtaining information, net of acquisition and action costs. Estimation assumptions must be recorded; it is not a guaranteed realized benefit.

### Evidence Verification

Checking a claim against sources, experiments, logical derivations, or measurements that meet stated admissibility criteria. The check should address provenance, independence, timeliness, relevance, and possible leakage.

### Evidence Independence

The degree to which corroborating observations or tests are not merely repetitions of the same unsupported source, model output, or data leakage. Multiple LLM responses do not necessarily constitute independent evidence.

### Evidence Quality

A scoped assessment of provenance, reliability, relevance, completeness, timeliness, and reproducibility. High apparent confidence is not equivalent to high evidence quality.

### Re-Localization

Updating the focus or boundary of investigation when new evidence shows that the original residual was mislocated, too broad, or secondary to a deeper issue.

### Stopping Criterion

A declared condition for ending or pausing a RIFL episode: sufficient resolution, exhausted budget, insufficient admissible evidence, marginal question value, safety constraint, or explicit human decision. A stop does not imply proof of correctness.

### “Skirt Trimming” / 剪裙边

An informal metaphor for **progressively removing unsupported assumptions, weak branches, or irrelevant complexity** while preserving evidence and revisability. It is **not** permission to prune inconvenient counterexamples, optimize only on observed cases, or erase failed paths.

---

## 4. Method objects, paths, and memory

### Method Unit (MU)

The smallest **contracted, identifiable method component**: a procedure with specified inputs, outputs, preconditions, evidence expectations, failure conditions, and version. A unit may be human-executed, algorithmic, LLM-assisted, or hybrid.

### Method Graph (MG)

A directed graph representing **available Method Units and their permitted relationships**, including sequence, branch, compose, substitute, or dependency. It describes a repertoire of possible operations; it is **not** itself a record of a particular run.

### Growing Method Graph (GMG)

A Method Graph whose nodes, edges, compositions, and applicability boundaries can change under explicit, auditable operations and validation gates. Graph growth may also include consolidation and suspension; growth is not necessarily monotonic.

### Calling Path (CP)

The **actual ordered execution/decision path** through Method Units and branches for a specific task, including selected questions, evidence checks, state transitions, and relevant alternatives. Unlike a transcript, it records causally meaningful method choices and their outcomes.

### Method Episode (ME)

A **versioned record of one bounded method execution** containing task/scope, Calling Path, states, hypotheses, residuals, questions, evidence references, decisions, outcomes, and failures. An Episode is historical evidence of what occurred, not proof the procedure was optimal.

### Episode Memory

A repository of Method Episodes with retrieval, provenance, comparison, and retention rules. Memory becomes a learning input only if it demonstrably changes future method behavior and evaluation outcomes.

### Method Pattern (MP)

A **candidate reusable abstraction** distilled from one or more Episodes, with explicit preconditions, steps, evidence requirements, applicability limits, and known failure modes. A Pattern is not considered validated solely because it was observed repeatedly.

### Candidate Method Pattern

A proposed Pattern not yet supported by sufficient independent evidence. It may be retained for testing without being promoted to production use or Relay-ready status.

### Validated Method Pattern

A Pattern supported by a documented test protocol and evidence **within specified conditions**. Validation does not imply universal transferability or permanence; new evidence may trigger revalidation or revocation.

### Method Library

An indexed collection of Method Units, Episodes, and Patterns with distinct statuses and version histories. It must not conflate executable units, historical runs, and generalized recipes.

### Path Memory

The preservation of **why a particular method path was taken**, including rejected branches, evidence, and revisions. It supports retrospective analysis and potential learning of method-selection policies.

### Branch Ledger

An auditable record of candidate branches, selection criteria, evidence, costs, statuses, and closure/reopening decisions. Pruned branches remain historically discoverable even when excluded from active execution.

### Negative Episode / Failure Episode

An Episode documenting a failed hypothesis, method, or transfer attempt, with enough context to avoid repeating the same mistake. Negative evidence is a first-class research artifact, not disposable noise.

### Episode Abstraction

Deriving a more general candidate method from specific Episodes while separating invariant procedure from context-dependent details. Abstraction is subject to overgeneralization and must be tested independently.

### Pattern Promotion

A controlled status transition from candidate to validated-in-scope or approved-for-use after independent tests, scope review, and governance checks. Promotion is reversible.

### Pattern Revocation

Disabling or withdrawing a previously promoted Pattern when new evidence contradicts its conditions, its provenance fails, or its transfer boundary is violated. Historical records remain preserved.

### Relay Packet

A portable package for another researcher/system containing a Pattern or hypothesis, scope, version, evidence, tests, known failures, provenance, and instructions for independent reproduction. A Relay Packet is not a blanket certification.

### Collective Relay

The bounded transmission and receiving-side validation of Method Patterns and associated evidence across people, agents, or systems. **Relay success** requires the recipient to reproduce or appropriately adapt the result, not simply receive a file.

---

## 5. Control, scoring, and structural evolution

### Control Plane

The explicit rules governing which Method Units or questions may execute, how budgets and priorities are assigned, when branches are opened, and when to stop or escalate. The Control Plane is separate from task content.

### Execution Control Plane

The controller responsible for **current-run** method choice, sequencing, resource use, and safety constraints under a fixed policy version.

### Policy-Evolution Plane

A separate mechanism that **proposes and tests changes** to the Execution Control Plane. It must not be the sole judge of its own improvement; independent evaluation and rollback are required.

### Scoring Tree / Scoring Forest

A structured arrangement of criteria, weights, thresholds, and conditional branches for ranking evidence, questions, methods, or outcomes. A tree may be expanded into a forest when distinct contexts require different evaluators. Scores are context-dependent and require calibration before probabilistic interpretation.

### Servo-Branching

Feedback-controlled opening, deepening, merging, suspending, or pruning of Method Graph branches based on residuals, evidence, expected value, and bounded cost. Servo-Branching is a proposed structural control policy, not unrestricted self-modification.

### Structural Edit

A versioned operation on a Method Graph or controller, such as **ADD, BRANCH, SPLIT, COMPOSE, SUBSTITUTE, MERGE, SUSPEND/PRUNE, ROLLBACK, or ABSTRACT_PATTERN**. Each edit needs preconditions, postconditions, and an evidence trail.

### Composition Contract

The explicit compatibility requirements for combining methods: inputs, outputs, assumptions, authority, evidence, error propagation, resource budget, and termination. Individual validity does not imply compositional validity.

### Explore / Discriminate / Converge / Consolidate / Transfer

Five proposed modes of method evolution: generate possibilities; test distinctions; select supported options; stabilize and compress reusable knowledge; and test it in new contexts. A system may revisit earlier modes when residuals reappear.

### Rollback

Restoring a prior approved method, policy, or graph state after a failed edit or newly discovered defect. Rollback must preserve the audit trail of the attempted change.

### Budgeted Search

Exploration limited by declared time, compute, query count, evidence availability, or risk constraints. Boundedness is part of the method contract, not an afterthought.

### Recursive Method Learning (RML)

A proposed arrangement where a method learner can invoke **contracted child method learners** and learn from their results across scales. Parent–child interfaces require termination, evidence aggregation, and responsibility boundaries. See [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md).

### Multi-Scale Residual Localization

Locating discrepancies at task, Method Unit, workflow, controller, or collective levels, with explicit mapping between levels. A residual at one level should not automatically be attributed to another.

### State Container / Delta

A state representation and a recorded change to that state, respectively, as used in adjacent SI/CDE research. In DGML-IFL, a Delta may describe a versioned method/policy revision. Its semantics must specify reversibility and history; it is not automatically equivalent to gradient descent or a proof of improvement.

---

## 6. RISL: service-layer terminology

### RISL — Residual Intelligence Service Layer

A **proposed service architecture** exposing residual detection, localization, question planning, evidence verification, decision proposals, and Episode recording to other applications. It is an optional integration layer; DGML-IFL does not depend on a deployed RISL. See [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md).

### Residual Intelligence as a Service

The service-delivery interpretation of RISL: applications submit a scoped problem and receive **traceable residual analyses and bounded proposals**, not guaranteed correct decisions or automatic authority to change production systems.

### Scope Registry

Service component storing task definitions, constraints, permissible evidence, authorities, and versioned scope changes.

### Residual Localization Service

Component proposing where a discrepancy lies and how to narrow it, with confidence/uncertainty annotations and provenance.

### Question Planner

Component generating and ranking candidate discriminating questions subject to scope, evidence feasibility, and budget.

### Evidence Verification Service

Component checking supplied or retrieved evidence against explicit admissibility and independence rules, without treating the originating model's confidence as independent confirmation.

### Decision Proposal

A **recommendation** to retain, revise, reject, escalate, or suspend a hypothesis or method. It is distinct from an **authorized decision** or external side effect.

### Episode Recorder

Component persisting versioned Calling Paths, state changes, evidence links, decisions, and failures as Method Episodes.

### Domain Adapter

A translation boundary connecting a domain's objects, constraints, tests, and actions to RISL's generic contracts. An adapter must preserve domain-specific safety and semantics.

### Human Authorization Boundary

A policy specifying which proposed actions require explicit human review before execution. Service-generated recommendations must not silently cross this boundary.

---

## 7. Evidence, evaluation, and research governance

### Spec-First

Define objects, interfaces, invariants, and failure behavior **before** claiming a working implementation. A specification is a testable design commitment, not a completed system.

### Conformance Before Runtime

Verify that a component respects its stated contract—especially evidence, scope, state transitions, authorization, and termination—before evaluating performance claims from live execution.

### Conformance Test

A test checking a contract invariant (e.g., no unsupported evidence promotion, preserved path provenance, or correct rollback). Passing conformance does **not** alone establish task-level improvement.

### Explicit Leftover

An unresolved assumption, missing validation, incomplete component, risk, or limitation recorded openly instead of silently treated as solved. Leftovers should identify a plausible next test or owner where possible.

### Baseline

A comparator chosen before evaluation: e.g., fixed checklist, unconstrained LLM analysis, fixed Method Graph, no-memory RIFL, or a conventional domain method. A baseline must be appropriate to the precise claim and cost budget.

### Ablation

A controlled experiment removing one component (e.g., Episode Memory or question scoring) while holding other factors comparable, to estimate that component's incremental contribution.

### Held-Out Evaluation

Testing on tasks or observations not used to choose methods, tune prompts, or select metrics. Repeated peeking at held-out results can invalidate independence.

### Temporal Leakage / Lookahead Bias

Using information that would not have been available at the decision time. It is especially important in investment-model experiments and time-indexed evidence.

### Selection Bias / Multiple Testing

Distortion arising from choosing promising results among many tried variants. Repeated branching and model search require explicit controls or corrected inference.

### Distribution Shift

A difference between development/validation and deployment contexts that may undermine a Method Pattern's assumptions. Transfer should report shifts and failures, not just successes.

### Overfitting

Adapting a method to idiosyncrasies of the observed tasks rather than stable, transferable structure. Growing a Method Graph increases flexibility and may increase this risk.

### Independent Validation

Evaluation conducted using evidence, tests, or reviewers not wholly dependent on the procedure that generated the candidate claim. Independence is graded and must be described, not assumed.

### Claim–Evidence Link

A traceable mapping from a bounded research claim to its supporting or contradicting observations, protocols, baselines, and limitations. A citation to a proposal alone is not experimental support.

### Structural Claims Registry

A maintained ledger of proposed structural mechanisms, their operational definitions, falsification tests, evidence status, and cross-document dependencies. Its purpose is to prevent architecture descriptions from silently becoming accepted facts.

### Research Relay Piece

A bounded, reusable research package containing a hypothesis, formalized contracts, examples, validation plans, known limitations, and provenance for independent continuation. It may be useful before a runtime implementation exists.

### Kill Criterion

A predeclared result or failure threshold that should cause a hypothesis, feature, or experimental branch to be rejected, paused, or substantially revised.

### Reproducibility

The ability for an independent party to reconstruct the experimental conditions and evaluate the same claim, including versions, inputs, metrics, baselines, and failures.

---

## 8. Case-specific terms and semantic cautions

### PRD / ERD

**Product Requirements Document / Entity–Relationship Diagram.** In CASE-001, these provide a bounded engineering-review environment for testing whether RIFL improves detection and resolution of requirement or data-model residuals. They are not claimed to be universally representative of engineering work.

### Card Counting

In CASE-002, a conventional example of compressing observed card information into a statistic relevant to a decision. The research focus is **representation sufficiency and method discovery**, not wagering advice.

### Patterns Counting

A **candidate family of richer feature or pattern representations** motivated by residuals left by simpler counts. A sequence pattern is **not presumed to provide new predictive information** under ideal random dealing once the exact remaining deck composition is known. It may be useful as a better compression, a decision feature, or a signal under separately verified non-exchangeable conditions. See [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md).

### Sufficient Statistic / Representation Sufficiency

A representation retaining all information needed for a specified prediction or decision under a stated model. Sufficiency is **relative to the target and assumptions**; richer representations can be redundant or more costly without being more informative.

### Exchangeability / Non-Exchangeability

Under exchangeability, sequence order does not add predictive information beyond the relevant composition for the next draw. Non-exchangeable mechanisms can make order informative, but must be demonstrated rather than inferred from apparent patterns.

### Investment Model Iterative Falsification

CASE-003's experimental use of RIFL to challenge investment-model assumptions and measure whether revisions improve future, net-of-cost, risk-aware outcomes. It is a **research testbed**, not financial advice or a claim of market-beating returns. See [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md).

### Local Correctness vs. Global Model Quality

A locally true observation or valid counterexample does not guarantee that incorporating it improves overall model calibration, decisions, or out-of-sample outcomes. This distinction applies to all three cases.

---

## 9. Frequently confused terms: contrast table

| Pair | Essential distinction | Practical test |
| --- | --- | --- |
| **Residual vs. Error** | Residual may be uncertainty, missing structure, or violated expectation; error often denotes a specific incorrect result. | Can the discrepancy be stated without assuming the answer is already known? |
| **Localization vs. Falsification** | Localization identifies *where* to test; falsification challenges *what* claim survives. | Are both the target boundary and rejection criterion explicit? |
| **Question vs. Evidence** | A question proposes a discrimination; evidence supplies an admissible answer. | Is the answer externally checked? |
| **LLM output vs. independent evidence** | Generated text is a candidate; validation requires admissible support. | Would the claim survive without trusting the generating model? |
| **Method Unit vs. Method Pattern** | Unit is a contracted operation; Pattern is a reusable abstraction with applicability boundaries. | Is the artifact executable, generalized, or both? |
| **Method Graph vs. Calling Path** | Graph is the available repertoire; path is one actual run. | Can one graph support multiple different paths? |
| **Calling Path vs. transcript** | Path retains consequential choices and evidence/state transitions; transcript may include irrelevant dialogue. | Can a reviewer reconstruct *why* the branch was chosen? |
| **Calling Path vs. Method Episode** | Path is execution sequence; Episode adds context, states, evidence, outcomes, versions, and failures. | Is the record sufficient to audit the run? |
| **Episode vs. Pattern** | Episode is historical instance; Pattern is candidate reusable procedure. | Was generalization separately tested? |
| **Pattern candidate vs. validated Pattern** | Candidate awaits tests; validated means supported under named conditions. | Are protocol, baseline, scope, and results attached? |
| **Learning vs. logging** | Learning changes future behavior and must be measured; logging only preserves history. | Does the memory-enabled system improve on new tasks? |
| **Graph growth vs. improvement** | More nodes/branches can increase cost and overfit. | Is there independent net improvement? |
| **Question information gain vs. decision value** | Uncertainty reduction may not change decisions. | Does the question improve the specified objective net of cost? |
| **Pruning vs. forgetting** | Pruning reduces active complexity; forgetting may destroy auditability. | Can a failed branch still be inspected and reopened? |
| **Relay vs. transfer success** | Relay sends evidence and method; success requires recipient-side testing. | Did the receiving task improve under its own conditions? |
| **Conformance vs. effectiveness** | Conformance tests contracts; effectiveness tests outcomes. | Are both test families reported? |
| **Specification vs. implementation** | Spec states intended behavior; implementation executes it. | Is there running code and an independent test record? |
| **Scope-limited validation vs. universal claim** | A successful local test does not prove generality. | Is the applicability boundary visible? |

---

## 10. Acronym and identifier index

| Acronym / identifier | Expansion / meaning | Primary source |
| --- | --- | --- |
| **DGML-IFL** | Dynamic and Growing Method Learning through Iterative Falsification and Localization | [DGML-IFL-001](research/DGML-IFL-001-Research-Vision-and-Scope.md) |
| **RIFL** | Residual-Driven Iterative Falsification and Localization | [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) |
| **SI** | Structural Intelligence | [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) |
| **LLM** | Large Language Model | [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) |
| **MU** | Method Unit | [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) |
| **MG** | Method Graph | [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) |
| **GMG** | Growing Method Graph | [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) |
| **CP** | Calling Path | [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) |
| **ME** | Method Episode | [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) |
| **MP** | Method Pattern | [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) |
| **RML** | Recursive Method Learning | [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) |
| **RISL** | Residual Intelligence Service Layer | [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) |
| **AQSI** | Autonomous Questioning Structural Intelligence (related SI research) | [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md) |
| **SIF** | Structural Intelligence Framework (related SI research) | [DGML-IFL-001](research/DGML-IFL-001-Research-Vision-and-Scope.md) |
| **CDE** | Constrained Delta Evolution (related SI research) | [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) |
| **OCSRE** | Object-Centric Structural Reasoning and Evolution (related SI research) | [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) |
| **PRD** | Product Requirements Document | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md) |
| **ERD** | Entity–Relationship Diagram | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md) |
| **SPEC** | Proposed specification/contract document | [CONTENTS](CONTENTS.md) |
| **CASE** | Experimental case design document | [CONTENTS](CONTENTS.md) |
| **EXT** | Research extension document | [CONTENTS](CONTENTS.md) |

---

## 11. Minimal semantic contracts for authors and implementers

A conforming research artifact should be able to answer the following questions:

1. **Scope:** What exact task, assumptions, constraints, and time boundary apply?
2. **Residual:** What observed or hypothesized discrepancy motivated this step, and relative to what expectation?
3. **Localization:** What candidate locus is being examined, and which alternatives remain open?
4. **Question:** Which hypotheses or decisions could the next question discriminate?
5. **Evidence:** Where did the answer come from, and what independent checks support it?
6. **Decision:** What changed, why, under whose authority, and with what rollback option?
7. **Path:** Which Method Units and branches were actually invoked, including failures?
8. **Episode:** Can another researcher audit the full sequence and reproduce the relevant test?
9. **Pattern:** What, if anything, is generalized from this episode, with which applicability boundaries?
10. **Transfer:** What held-out or receiving-side evidence supports future reuse?
11. **Status:** Is this proposed, specified, candidate, validated-in-scope, rejected, or leftover?
12. **Cost and termination:** What were the resource budget, stopping criterion, and observed cost?

These are **semantic checks**, not claims that any particular runtime or benchmark has already passed them.

---

## 12. Canonical process example: one residual, one question, one episode

**Illustrative engineering task:** A PRD states that a payment request must never be charged twice. A proposed ERD contains a `payment` record but does not specify an idempotency key or a retry policy.

| Stage | Example record | Evidence status |
| --- | --- | --- |
| Scope | Payment retry semantics; exclude unrelated billing features | Specified task boundary |
| Residual | Retry behavior appears underspecified relative to the no-double-charge requirement | Candidate residual |
| Localization | API idempotency and transaction boundary | Candidate locus |
| Hypothesis | A unique request key plus transactional guard could prevent duplicate processing | Proposed solution |
| Critical question | Can two concurrent retries pass the current check before either commits? | Discriminating question |
| Evidence | A reproducible concurrency test with transaction logs | Requires independent execution |
| Decision | Retain or revise the proposal based on observed interleavings | Pending test result |
| Calling Path | Scope → identify gap → test concurrency → evaluate evidence → decide | Planned path |
| Method Episode | Versioned scope, path, test artifacts, decision, and unresolved branches | Record after execution |
| Candidate Pattern | “For retry-sensitive operations, test concurrent duplicate requests at the commit boundary” | Candidate until cross-task testing |

This example illustrates the difference between **a useful question** and **a verified solution**. The proposed guard is not asserted to work without a valid concurrency model and test evidence.

---

## 13. Term governance and change policy

- **Canonical definition ownership:** This glossary defines project-level terms; individual SPEC files define their machine-facing fields, invariants, and allowed transitions. Where a SPEC adds a narrower technical definition, the SPEC governs that interface; the glossary should be updated to remain consistent.
- **No silent synonym merging:** Do not use *Method Episode*, *Calling Path*, and *Method Pattern* interchangeably. Likewise, do not collapse *proposed*, *specified*, and *validated* into “working.”
- **Versioned changes:** A material change to a term's meaning should be recorded in `CHANGELOG.md`, reflected in dependent research and SPEC documents, and accompanied by a migration note if it affects serialized artifacts.
- **Evidence discipline:** A definition, architecture diagram, or simulation proposal cannot independently substantiate a real-world performance claim.
- **Multidisciplinary terminology:** Where terms such as *sufficiency*, *information gain*, *falsification*, or *causality* have established technical meanings, authors must specify the relevant assumptions and avoid loose equivalences.
- **Future growth:** Additional domain adapters and Collective Relay contributions may propose new terms, but should include their relation to existing objects, tests, and compatibility boundaries.

---

## 14. Cross-reference map

| Research concern | Start with | Follow with |
| --- | --- | --- |
| Why method learning? | [DGML-IFL-001](research/DGML-IFL-001-Research-Vision-and-Scope.md) | [DGML-IFL-002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) |
| Implicit vs. explicit methods | [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) | [Fig-003](figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png) |
| RIFL question/evidence loop | [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) | [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) |
| Calling Paths and memory | [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) | [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) |
| Smallest engineering kernel | [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) | [DGML-IFL-006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md) |
| Control and scoring evolution | [EXT-001](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md) | [Fig-002](figures/Fig-002-Dynamic-Growth-Composition-Iteration.png) |
| Method Graph and branching | [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) | [Fig-005](figures/Fig-005-Method-Graph-and-Calling-Path.png) |
| Recursive/collective methods | [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) | [Fig-006](figures/Fig-006-Method-Learning-Relay-Roadmap.png) |
| Autonomous questions | [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md) | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md) |
| Service-layer deployment hypothesis | [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) | [Fig-001](figures/Fig-001-DGML-IFL-Grand-Architecture.png) |
| Representation discovery | [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md) | [DGML-IFL-002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) |
| Model falsification and leakage | [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md) | [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) |

**Repository note:** Links above follow the planned GitHub layout (`research/`, `specs/`, `cases/`, `extensions/`, `figures/`). Move the completed source documents into these directories when assembling the repository; the current standalone downloads may initially reside in a flat working folder.

---

## 15. Open terminology questions (Explicit Leftovers)

1. **Path equivalence:** When are two Calling Paths equivalent for method-learning purposes despite differing surface dialogue?
2. **Method identity:** How much can a Method Unit change before it should receive a new identity rather than a version increment?
3. **Pattern sufficiency:** What minimum diversity of Episodes and tasks is needed before a reusable Pattern is meaningfully supported?
4. **Evidence independence:** How should dependence between LLM-generated tests, synthetic simulations, and external data be quantified?
5. **Question value:** Can discrimination and decision value be calibrated reliably across domains with different costs and harms?
6. **Residual granularity:** How can a system choose the right localization scale without systematically overlooking cross-layer causes?
7. **Meta-learning boundaries:** How can a Policy-Evolution Plane be assessed without allowing self-serving metric changes?
8. **Collective Relay trust:** What provenance and revocation protocols are sufficient when Relay participants use different models and evidence standards?
9. **Memory utility:** When does preserving additional path detail improve future outcomes, and when does it merely increase retrieval noise and cost?
10. **Service guarantees:** Which RISL components can be given formal safety/conformance guarantees, and which remain empirical heuristics?

These questions are intentionally unresolved. Their presence is part of the project's **Explicit Leftover** discipline.

---

## 16. Conclusion

DGML-IFL uses a compact conceptual chain:

**Residual → Localization → Critical Question → Evidence → Falsification / Decision → Calling Path → Method Episode → Candidate Method Pattern → Independent Validation → Bounded Transfer / Collective Relay.**

The essential distinctions are: **a graph is not a path; a path is not an episode; an episode is not a validated pattern; a shared pattern is not a successful transfer; and an architecture is not empirical proof.**

**Maintainer guidance:** Use this glossary as the default semantic reference when drafting `FIGURE-INDEX.md`, `TESTABLE-HYPOTHESES.md`, `VALIDATION-ROADMAP.md`, `CLAIMS-AND-EVIDENCE.md`, and `STRUCTURAL-CLAIMS-REGISTRY.md`. Preserve the boundaries above when preparing the v0.1.0 release.

---

*DGML-IFL v0.1.0 · Sizhe Tan & GPT-Obot · Apache-2.0 · 2026-11-19*
