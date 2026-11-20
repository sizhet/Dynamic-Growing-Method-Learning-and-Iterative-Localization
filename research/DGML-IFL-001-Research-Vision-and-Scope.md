# DGML-IFL-001 — Research Vision and Scope

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** DGML-IFL-001  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Research agenda / architectural hypothesis; not a validated implementation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0

## Abstract

This Relay Piece proposes a lightweight research program for **dynamic, growing, compositional, iterative, and consolidating method learning**. Its starting observation is that large language models (LLMs) often demonstrate substantial *implicit method competence*: they can suggest hypotheses, counterexamples, alternative decompositions, debugging strategies, and conditional next steps. Yet fluent local reasoning does not by itself yield a persistent, auditable, transferable method-learning system. Structural Intelligence (SI) offers candidate mechanisms for explicit localization, control, evidence scoring, branching, path recording, validation, and relay.

The proposed first engineering entry point is **Residual-Driven Iterative Falsification and Localization (RIFL)**: identify a consequential residual, formulate a falsifiable hypothesis, generate a discriminating question or test, validate the resulting evidence, update the problem representation, and select the next action. The central learning object is not only a method node but the **Method Episode / Calling Path** that records context, choices, evidence, outcomes, failures, and applicability boundaries.

The program is deliberately scoped as a **research agenda and experimental blueprint**, not a claim that LLMs possess a separately identifiable internal method-learning module or that an implemented DGML-IFL system already improves performance. Its immediate objective is to test whether structured, evidence-grounded question selection and persistent method memory improve problem solving and cross-task transfer under matched budgets.

---

![Fig-001: DGML-IFL Grand Architecture](../figures/Fig-001-DGML-IFL-Grand-Architecture.png)

*Proposed layered DGML-IFL architecture connecting execution, bounded RIFL cycles, method memory and evolution, and Collective Relay/service interfaces.*

---

## 1. Motivation: From Isolated Methods to Learning How to Use Methods

Many SI investigations begin with individual operators: localization, differential search, scoring, branching, rollback, control planes, and structured reasoning. Each can be useful, but a practical problem-solving system must also decide **which operator to use, when to switch, how to compose operators, when to stop, and what to remember**. This second-order problem—learning the selection and revision of methods—is the focus of DGML-IFL.

Engineering design reviews, PRD/ERD discussions, debugging sessions, and research conversations provide an accessible observation: effective progress often comes not from longer answers but from a succession of sharply chosen questions that expose hidden assumptions, contradictions, missing variables, and decision-relevant evidence. The research opportunity is to turn such trajectories into explicit, testable, reusable method assets.

The aspiration is not to replicate every feature of human deliberation or to construct a general autonomous intelligence in the first release. It is to isolate a small loop that can be observed, measured, improved, and handed off to other researchers or agents.

## 2. Core Research Thesis

> An LLM's demonstrated ability to propose local reasoning steps, hypotheses, and counterexamples may be combined with SI-based localization, evidence management, and persistent path memory to build an externally verifiable system that learns how to select, revise, compose, and transfer problem-solving methods.

This is a **hypothesis**, not an established empirical result. In particular:

- **Implicit competence** means observable task behavior, not proven introspective access to the model's weights or an identified internal method module.
- **Explicit method learning** requires persistent changes in method selection or structure that improve subsequent tasks under credible evaluation—not merely a long transcript or more elaborate explanations.
- **Falsification** means a genuine contradiction or failed prediction under stated assumptions; plausible LLM criticism is only a *candidate challenge* until validated.
- **Transfer** means improved performance on appropriately separated tasks, not retrospective fit to examples used for development.

## 3. What Counts as a Method?

For this program, a **Method** is a reusable, conditionally applicable policy or procedure that maps a problem context and evidence state to actions, observations, and updates. A minimal method description includes:

1. **Applicability:** when the method should and should not be used;
2. **Inputs and outputs:** expected problem, state, evidence, and result schemas;
3. **Action policy:** what operation or question to perform;
4. **Feedback rule:** how observations change the next step;
5. **Cost and constraints:** resources, risk, permissions, and stopping conditions;
6. **Validation boundary:** what evidence supports the method and where it may fail.

A **Method Unit** is one such callable component. A **Method Graph** describes how units can be selected and composed. A **Calling Path** records the actual sequence and branching decisions made during one attempt. A **Method Episode** preserves that path together with context, evidence, costs, outcomes, and unresolved residuals. A **Method Pattern** is a candidate reusable policy extracted from one or more episodes and subsequently tested.

These objects must not be conflated: a plausible pattern extracted from a transcript is not yet a validated transferable method.

## 4. Five Research Dimensions

### 4.1 Dynamic Selection

The system selects, suspends, or replaces methods as evidence and constraints change. A fixed workflow is the baseline against which dynamic selection should be tested.

### 4.2 Growth and Pruning

New hypotheses, perspectives, branches, and method combinations can be proposed. Growth must be paired with pruning, merging, compression, and explicit stopping rules; unbounded branching is not learning.

### 4.3 Composition

Methods may be chained or combined, for example localization → counterexample generation → external verification → scoring → re-localization. Composition requires compatible inputs, outputs, and evidence semantics.

### 4.4 Iteration and Adaptation

Feedback changes the current problem state, the method policy, or both. A useful generalized transition is:

$$
(P_t,S_t,M_t,E_t,H_t)\longrightarrow(P_{t+1},S_{t+1},M_{t+1},E_{t+1},H_{t+1})
$$

where **P** is the problem representation, **S** the working state, **M** the active method structure, **E** the evidence state, and **H** the recorded history.

### 4.5 Consolidation and Relay

Validated episodes may be distilled into reusable patterns with provenance, applicability conditions, failure cases, and versioning. Such patterns may then be tested on new tasks or shared with other agents and researchers. Storage alone is not evidence of learning; beneficial future reuse is required.

## 5. RIFL: The First Lightweight Engineering Entry Point

**Residual-Driven Iterative Falsification and Localization (RIFL)** is the proposed initial kernel:

1. **Scope:** record the objective, current decision, constraints, and known evidence.
2. **Residual:** identify a consequential uncertainty, contradiction, failure, or missing condition.
3. **Hypothesis:** state an assumption whose validity affects the decision.
4. **Challenge:** propose a counterexample, discriminating question, or executable test.
5. **Verification:** distinguish proposed challenges from verified evidence and unresolved questions.
6. **Re-localization:** reject, revise, branch, or retain the hypothesis; update the problem representation if warranted.
7. **Memory:** record the episode and the reason for the next choice.
8. **Stop or continue:** compare expected decision value with remaining cost and risk.

A compact meeting protocol is:

**One Residual → One Critical Question → One Evidence Update → One Re-localization.**

This is a default discipline, not an absolute restriction: multiple questions or parallel tests may be justified when their joint information value is greater.

### 5.1 Evidence discipline

Every challenge should carry an explicit status:

- **Proposed counterexample:** generated but not independently checked;
- **Verified counterexample:** supported by logic, calculation, experiment, or traceable external evidence under stated conditions;
- **Unresolved challenge:** relevant but not yet decidable;
- **Refuted challenge:** tested and not supported within the test's limits.

A single verified counterexample can refute a universal claim, but does not automatically establish an alternative model. Statistical claims typically require probabilistic updating rather than binary rejection. Multiple LLM outputs are not automatically independent evidence.

### 5.2 Question priority

Question selection should estimate **decision impact**, **uncertainty**, **testability**, and **investigation cost**. A heuristic such as expected validated information gain per unit cost may guide experiments; its score must be calibrated or empirically evaluated rather than treated as an objective truth.

## 6. Why LLM + SI?

The division of labor is a working design proposal:

| LLM contribution | SI / external-system contribution |
|---|---|
| Generate candidate hypotheses, counterexamples, decompositions, and tests | Represent scope, state, residuals, and constraints explicitly |
| Suggest alternative paths and method combinations | Control branching, scoring, evidence provenance, and stopping |
| Explain possible failure mechanisms | Check claims through tools, data, proofs, or human review |
| Propose generalizable patterns | Preserve episodes, test transfer, govern revisions and relay |

The LLM is an **implicit method reservoir** only in a behavioral sense. The program does not assume that prompting reveals the true internal algorithm used by the model. SI is not presumed superior by definition; its incremental value must be demonstrated against strong LLM-only and fixed-workflow baselines.

## 7. Research Scope and Explicit Non-Goals

### In scope for v0.1.0

- Formalizing the research problem, vocabulary, and testable claims;
- Defining a small RIFL question–evidence–localization loop;
- Designing minimal Method Unit, Episode, Pattern, and validation contracts;
- Studying PRD/ERD design review and bounded method-discovery cases;
- Comparing free-form LLM analysis, iterative LLM prompting, and LLM + SI memory/control;
- Planning cross-task transfer tests and reproducible reporting;
- Recording links to existing SI concepts without requiring their full implementations.

### Out of scope for the first engineering kernel

- Self-modifying production source code or unrestricted recursive self-improvement;
- Large-scale multi-agent orchestration or distributed relay infrastructure;
- Complete integration of all existing SI repositories;
- Claims of AGI, consciousness, autonomous scientific discovery, or proven financial alpha;
- Production investment recommendations, live trading, or claims of market-beating returns;
- Treating unverified LLM assertions as evidence;
- Equating greater graph size, longer dialogue, or more questions with learning.

### Scope boundary

The project studies **how a system improves its method-selection and adaptation behavior**. Improvements to a task answer alone do not suffice unless method changes can be traced and evaluated.

## 8. Initial Application Cases

### CASE-001 — Scoped PRD / ERD Engineering Meetings

Compare broad, free-form LLM review against a constrained RIFL protocol. Example: challenge an assumed one-to-one order–payment relationship by asking whether partial payments, retries, and refunds are supported. Measure decision-relevant defects found, evidence quality, repeated questions, meeting cost, and expert-rated usefulness.

### CASE-002 — From Card Counting to Pattern Counting

Use a bounded method-discovery scenario to study how limitations of a coarse representation can prompt hypotheses about richer patterns, discriminating tests, and revised localization. The objective is to trace *method discovery paths*, not to assume that a proposed pattern-counting method outperforms existing strategies. Evaluation should use explicit simulation assumptions and holdout tests.

### CASE-003 — Investment Model Iterative Falsification

Use financial modeling as a difficult, explicitly non-production stress test. Ask whether many local insights and well-supported counterexamples can be organized into a model with better out-of-sample performance. Avoid hindsight, leakage, multiple-testing bias, regime overfitting, and omitted transaction costs. High-confidence local statements do not guarantee portfolio-level predictive advantage.

## 9. Experimental Design and Baselines

A minimal comparison should include:

- **A — LLM one-shot:** a single comprehensive answer or model;
- **B — LLM iterative:** multiple rounds of hypothesis testing without persistent structured method memory;
- **C — LLM + RIFL:** explicit residual, question selection, and evidence-state tracking;
- **D — LLM + RIFL + Method Memory:** C plus retrieval and reuse of validated episode-derived patterns;
- **E — Fixed workflow control:** a predetermined method sequence with similar available tools and budget.

Evaluate with matched model access, tool permissions, token or monetary budget, time budget, and task difficulty. Use held-out tasks and, where appropriate, blinded human evaluation. Track:

1. Verified critical issues discovered per unit cost;
2. Quality of problem re-localization and decision changes;
3. False-positive challenges and unsupported assertions;
4. Number of unnecessary or repeated questions;
5. Accuracy and calibration of evidence statuses;
6. Improvement on unseen tasks from reusable method patterns;
7. Human intervention and computational overhead.

**Key falsifier:** If structured RIFL and persistent memory do not improve held-out results or decision value over strong budget-matched baselines, the claimed engineering advantage is unsupported. Negative results should be preserved as research assets.

## 10. Risks, Tradeoffs, and Failure Modes

- **Overfalsification:** perpetual criticism blocks useful decisions; enforce stop rules.
- **Overfitting:** successive revisions explain past failures without predicting future ones; use independent tests.
- **Evidence laundering:** persuasive LLM language is mistaken for external verification; require provenance.
- **Correlated errors:** multiple prompts or models repeat the same misconception; seek independent modalities.
- **Reward hacking:** evolving scoring or control rules optimize their own proxies; separate execution and evaluation authority.
- **Unbounded growth:** graphs accumulate low-value branches; introduce pruning and compression.
- **Path misattribution:** a successful outcome is incorrectly credited to a particular method; preserve alternatives and counterfactual controls.
- **Scope drift:** questioning changes the problem without stakeholder authorization; version the problem definition and record decisions.
- **Privacy and confidentiality:** engineering meetings may contain sensitive design or business information; apply appropriate access and retention controls.

## 11. Relationship to the SI Research Ecosystem

DGML-IFL is a **Relay Piece**, not a replacement for prior SI work. It proposes a method-learning integration layer that may reuse ideas from:

- **MTE / recent Method Learning research:** learning method trajectories rather than merely storing method names;
- **SIF:** structured intelligence components and localization interfaces;
- **CDE:** constrained evolution of problem, state, and method representations;
- **UCPSF:** explicit control planes and scoring governance;
- **AQSI:** question generation and prioritization;
- **OCSRE / WE-SIO:** object-centric state, residuals, and evidence representation;
- **UIERU / ISGFTR:** eventual transfer, capability spillover, and collective relay.

These are conceptual relationships and prospective integration points. They do not imply that all interfaces have been implemented or validated together.

## 12. Relay Plan and Repository Map

The research program is organized around six core papers:

- **DGML-IFL-001:** Research Vision and Scope (this document);
- **DGML-IFL-002:** Dynamic, Growing, Compositional Method Learning;
- **DGML-IFL-003:** LLM–SI Implicit–Explicit Method Intelligence;
- **DGML-IFL-004:** Residual-Driven Falsification and Localization;
- **DGML-IFL-005:** Method Episodes, Calling Paths, and Memory;
- **DGML-IFL-006:** Lightweight Engineering and Relay Roadmap.

Initial specifications: minimal kernel, RIFL question protocol, and episode/validation contract. Initial cases: PRD/ERD meetings, pattern-counting method discovery, and investment-model falsification. Extensions preserve future work on evolving control/scoring, growing method graphs, recursive method learning, autonomous questioning, and **Residual Intelligence as a Service (RISL)**.

The RISL extension investigates whether RIFL can become a reusable service interface for critique, localization, and eventually method learning. It is a prospective research direction, not an existing standardized service or demonstrated market category.

## 13. Staged Implementation and Exit Criteria

| Phase | Focus | Evidence required to advance |
|---|---|---|
| 0 — Research relay | Scope, claims, contracts, cases, baselines | Internally consistent, testable specifications |
| 1 — RIFL playground | One-question-at-a-time scoped reviews and evidence log | Reproducible task-level results vs. LLM baselines |
| 2 — Method memory | Episode capture, pattern extraction, retrieval | Held-out improvement attributable to reuse |
| 3 — Growing method graph | Branching, composition, pruning, controlled policy updates | Net gains after complexity and cost accounting |
| 4 — Collective relay (optional) | Cross-agent / cross-team sharing | Provenance-preserving transfer across contexts |

The first release commits to Phase 0 and an implementable plan for Phase 1—not to the later phases' success.

## 14. Open Questions

1. What observable evidence distinguishes method learning from longer-context prompting?
2. Which episode fields are necessary for reproducible method transfer?
3. How should a system estimate the value of the *next question* without self-confirming its own score?
4. When should a residual trigger a new branch, a revised problem definition, or an external experiment?
5. What forms of independent evidence are sufficient to promote a candidate counterexample to verified status?
6. How can the system learn to stop questioning at the right time?
7. Can method patterns transfer across engineering meetings, debugging, algorithm design, and financial-model stress tests?
8. Which advantages remain after equalizing model, tools, time, and token budgets?
9. How can unsuccessful paths become reusable negative knowledge without hard-coding brittle exclusions?
10. What minimal interfaces would permit RISL-style services without surrendering domain-specific decision authority?

## 15. Conclusion

DGML-IFL proposes a shift from **asking an LLM for a complete answer** to **organizing a sequence of evidence-grounded questions that progressively improves the problem representation and the method used to solve it**. Its first practical commitment is modest: a small, inspectable RIFL loop with explicit evidence states, Calling Path records, and controlled evaluation. Its longer-term ambition is larger: dynamic, growing, compositional, iterative method learning whose useful patterns can be validated, retained, and relayed.

The central principle is:

> **Learn not only which answer to give, but which question to ask next, which assumption to challenge, which evidence to trust, which method to revise, and when to stop.**

This is a research direction to test—not an outcome to presume.

---

**Suggested citation:** Tan, Sizhe, and GPT-Obot. (2026). *DGML-IFL-001: Research Vision and Scope*. Dynamic and Growing Method Learning through Iterative Falsification and Localization, v0.1.0. Research Relay Piece.
