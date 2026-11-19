# START HERE — DGML-IFL v0.1.0

**Dynamic and Growing Method Learning through Iterative Falsification and Localization**  
**A reader's guide, first-experiment playbook, and evidence-aware research entry point**

**Version:** v0.1.0 (Research Relay Piece)  
**Status:** Research design / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0

> **One-sentence thesis:** The object of method learning is not merely a successful answer or a Method Node; it is the **evidence-governed Calling Path** through which a method is discovered, challenged, modified, selected, and eventually transferred.

![DGML-IFL Grand Architecture](figures/Fig-001-DGML-IFL-Grand-Architecture.png)

---

## 1. What is this repository?

DGML-IFL is a **research program**, not a claimed production system or demonstrated improvement over existing machine learning methods. It investigates whether a human–LLM–Structural Intelligence (SI) workflow can explicitly learn **how to solve classes of problems**, including how to discover a missing question, detect a weak assumption, falsify an inadequate model, modify a method, preserve a useful path, and test whether that path transfers to future tasks.

The central experimental mechanism is **RIFL**: **Residual-Driven Iterative Falsification and Localization**. In a bounded task, RIFL repeatedly identifies a consequential residual, localizes its source, asks a discriminating question, checks evidence, and records an authorized decision. It can propose a method change, but cannot certify its own improvement.

**What is already available:** six research papers, three proposed specifications, three experimental case designs, five extensions, and six architecture figures. These are **research artifacts and protocols**. Reproducible benchmark outcomes, deployed service results, and demonstrated cross-task gains are **not** part of the v0.1.0 evidence base.

**Why it matters:** a fluent LLM explanation may suggest a strong method, but it is not proof that a durable, generalizable method has been learned. DGML-IFL makes the discovery path, evidence, applicability boundary, and future-task performance explicit.

## 2. Choose your entry route

| Your interest | Suggested route | Approximate first pass |
| --- | --- | --- |
| **Understand the idea** | This guide → [Vision](research/DGML-IFL-001-Research-Vision-and-Scope.md) → [RIFL](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) | 25–40 min |
| **Try one engineering meeting** | [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md) → [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) | 45–75 min |
| **Prototype a minimal kernel** | [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) → [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) → [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) | 60–90 min |
| **Investigate method discovery** | [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md) → [Growing Method Graphs](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) | 45–75 min |
| **Evaluate model criticism** | [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md) → [Method Residuals and AQSI](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md) | 45–75 min |
| **Explore collective learning** | [Calling Paths and Memory](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) → [Recursive Relay](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) | 45–75 min |
| **Critically assess claims** | [Research Vision](research/DGML-IFL-001-Research-Vision-and-Scope.md) → `CLAIMS-AND-EVIDENCE.md` → `BASELINES-AND-RELATED-WORK.md` → `VALIDATION-ROADMAP.md` | As needed |

**Repository assembly note:** Some root-level governance and release documents referenced in this guide are planned companion files. If a link is not yet available, consult the case-specific validation and baseline sections and [DGML-IFL-006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md). The filenames are deliberate targets, not evidence that those documents have been published.

## 3. Five distinctions that prevent common misunderstandings

| Concept | Means | Does **not** mean |
| --- | --- | --- |
| **Residual** | A scoped, consequential uncertainty, discrepancy, failure, or missing condition | Any vague criticism or arbitrarily generated concern |
| **Localization** | Narrowing the relevant source, condition, or decision boundary | Discarding alternatives without evidence |
| **Calling Path** | A particular trace of selected method operations, questions, branches, and decisions | A static list of available Method Nodes |
| **Method Episode** | A versioned, auditable record of path, state, evidence, decisions, failures, and scope | A transcript or final answer alone |
| **Validated Method Pattern** | A candidate abstraction shown to help under independent tests and stated boundaries | An attractive generalization inferred from one successful story |

Three more distinctions matter throughout the repository:

- **Generated challenge ≠ verified counterexample.** An LLM can propose a scenario worth testing; verification requires admissible evidence or a valid controlled experiment.
- **Local model improvement ≠ general method learning.** A successful revision on one task is not evidence of improved performance on unseen tasks.
- **Explicit SI structure ≠ a known description of LLM internals.** The LLM–SI bridge is a proposed external research architecture, not a claim about inaccessible model mechanisms.

![LLM–SI Implicit–Explicit Bridge](figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

## 4. The minimal RIFL loop

![RIFL Localization Loop](figures/Fig-004-RIFL-Localization-Loop.png)

```text
Define task, scope, decision authority, evidence rules, budget
                       |
                       v
             Identify a consequential residual
                       |
                       v
               Localize the uncertainty
                       |
                       v
         Select ONE discriminating question / test
                       |
                       v
       Obtain evidence; mark unverified proposals as such
                       |
                       v
       Retain / weaken / falsify / revise the hypothesis
                       |
                       v
      Make an authorized, versioned decision or no-op
                       |
                       v
           Append a Method Episode event
                       |
           +-----------+------------+
           |                        |
      Repeat if justified       Stop / consolidate
           |                        |
           +--> bounded loop        +--> candidate Method Pattern
                                            |
                                   independent transfer tests
```

A simple question-selection heuristic is:

\[
Q^* = \arg\max_{q \in Q_{\mathrm{admissible}}}
\left[\operatorname{ExpectedDecisionValue}(q)
- \lambda\operatorname{Cost}(q)
- \mu\operatorname{Risk}(q)\right].
\]

This is a **design heuristic**, not a measured or universally optimal scoring function. A first implementation can use a transparent rubric instead of estimating expected values precisely. The selected question should be *discriminating*: plausible answers should lead to meaningfully different decisions or model updates.

**Stopping is a first-class operation.** Stop when the residual is adequately resolved, new evidence cannot discriminate, the cost exceeds expected value, a scope or authority boundary is reached, or the time/iteration budget is exhausted. Report unresolved residuals explicitly.

## 5. First hands-on experiment: a 30-minute PRD/ERD review

This is the recommended entry experiment because it is small, observable, and can be performed without a complex multi-agent runtime.

### 5.1 Define a bounded example

Use a synthetic product requirement:

> “A customer can request a refund for an order, and the system must avoid duplicate refunds.”

Record the initial scope: one order, one payment capture, refund requests, asynchronous payment-provider callbacks, and a single database. Exclude chargebacks, multi-currency settlement, and fraud detection from the first pass; list them as **out of scope**, not as solved.

**Human decision owner:** a designated reviewer. **Evidence sources:** written requirements, testable state-transition rules, and a controlled mock payment-provider specification. **Budget:** up to four RIFL rounds, one primary question per round.

### 5.2 Conduct a bounded loop

| Round | Residual / hypothesis | One discriminating question | Evidence to seek | Authorized outcome |
| --- | --- | --- | --- | --- |
| 1 | “Avoid duplicate refunds” is ambiguous | Is uniqueness per request, per order, or per payment capture? | Explicit business invariant and payment identifier rules | Refine the invariant or mark unresolved |
| 2 | Duplicate callbacks may race | What happens when the same provider event arrives twice concurrently? | State-machine test and idempotency-key behavior | Add a guard only if test supports it |
| 3 | Request and settlement states may differ | Can a refund be marked complete before provider confirmation? | Callback contract and state transition table | Separate pending and settled states if required |
| 4 | Recovery path may be incomplete | How does the system recover from a timeout after provider acceptance? | Retry/reconciliation simulation | Add reconciliation, or document the leftover |

These are **candidate tests**, not claims about any actual payment system. A different answer to Round 1 may alter or eliminate later rounds. Do not mechanically run the whole table regardless of evidence.

### 5.3 Record one minimal Method Episode

The following illustrative JSON is a **conceptual starter record**. The authoritative fields and invariants are defined in [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md); do not treat this example as a validated conformant schema.

```json
{
  "episode_id": "demo-prd-001",
  "problem_id": "synthetic-refund-review",
  "scope_version": "s0",
  "method_version": "rifl-prototype-0.1",
  "round": 1,
  "residual": "Meaning of duplicate refund is unspecified",
  "question": "What entity and time window define refund uniqueness?",
  "candidate_evidence": "A proposed uniqueness rule from the LLM",
  "evidence_status": "unverified",
  "decision": "defer-invariant-change",
  "decision_owner": "human-reviewer",
  "next_action": "request explicit business invariant",
  "leftovers": ["provider retry semantics not yet tested"]
}
```

**Minimum success for the exercise:** the team can show which consequential question was asked, why it was chosen, what evidence was available, what decision changed (or did not), and what remains unresolved. This is *protocol feasibility*, not evidence of generalized method learning.

### 5.4 Compare against a baseline

Repeat the same task with an **unstructured LLM critique** or a **fixed checklist**, using matched time and model budgets. Have a reviewer blind to condition label score: decision-relevant residuals found, unsupported claims, evidence traceability, missed critical issues, time, and cost. A useful RIFL experiment should report where the structured protocol **fails** as well as where it helps.

## 6. What counts as learning, and what does not?

DGML-IFL proposes three distinct levels of claim:

1. **Task improvement:** a scoped decision or design improved on a predefined task metric.
2. **Path reuse:** a previously recorded Calling Path helps on a comparable *new* task, relative to a transcript-only or answer-only memory baseline.
3. **Method learning:** a validated Method Pattern improves held-out tasks under matched budgets, while preserving applicability limits and failure evidence.

Do not jump from Level 1 to Level 3. An elegant Method Graph or a longer reasoning trace does not itself establish learning. Prefer independent evaluators, predeclared metrics, matched baselines, negative controls, and held-out transfer tasks.

![Method Graph and Calling Path](figures/Fig-005-Method-Graph-and-Calling-Path.png)

## 7. The three cases: what each isolates

### CASE-001 — PRD/ERD engineering meetings

[Open CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md)

**Question:** Does bounded, evidence-aware questioning improve requirement and design review compared with ordinary discussion or static checklists?  
**Main observables:** consequential defects, unsupported assertions, review cost, decision traceability, and reviewer agreement.  
**Important limitation:** a synthetic or single-meeting success cannot establish cross-domain transfer.

### CASE-002 — Pattern Counting method discovery

[Open CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md)

**Question:** Can a sequence of residual localization and falsification lead from a compressed representation to a justified, richer representation—and learn the *discovery method* rather than merely the representation?  
**Critical control:** under ideal uniformly randomized finite-deck assumptions, complete remaining-deck composition is sufficient for the next-card distribution. Sequence patterns cannot create additional predictive information once that state is conditioned on. Apparent gains may reflect information lost by coarse counts, finite-sample noise, or nonrandom processes; test each explanation separately.  
**Important limitation:** the case is a method-discovery research design, not evidence of a wagering advantage.

### CASE-003 — Investment model iterative falsification

[Open CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md)

**Question:** Can systematically challenging a model's assumptions and retaining the discovery path improve future model evaluation without conflating hindsight with genuine predictive value?  
**Critical controls:** chronological information availability, no lookahead, transaction costs, multiple-testing correction, held-out evaluation, and risk-adjusted net outcomes.  
**Important limitation:** neither the proposed method nor an LLM-generated counterexample implies investment alpha.

## 8. From method nodes to paths, graphs, and Relay

![Dynamic Growth, Composition, and Iteration](figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

A **Method Graph** describes possible methods and their typed relations. A **Calling Path** is one actual execution through that graph, including detours, unsuccessful branches, counterexamples, and rollback. A **Method Episode** stores the path together with state and evidence. A **Method Pattern** is an abstraction proposed from multiple episodes; it must survive independent tests before being promoted as reusable.

The five extensions develop different aspects of this progression:

| Extension | Core question | Read |
| --- | --- | --- |
| **EXT-001** | Can a Control Plane or Scoring Tree evolve without self-certification or reward hacking? | [Evolving Control Planes and Scoring Trees](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md) |
| **EXT-002** | When should Method Graphs branch, compose, compress, or prune? | [Growing Method Graphs and Servo Branching](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) |
| **EXT-003** | Can nested method units learn and transfer across subjects and scales? | [Recursive Method Learning and Collective Relay](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) |
| **EXT-004** | Can a system learn *which question to ask next* from method-level residuals? | [Method Residuals and Autonomous Questioning](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md) |
| **EXT-005** | Can localization and evidence-governed falsification become a bounded reusable service? | [Residual Intelligence as a Service](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) |

![Method Learning Relay Roadmap](figures/Fig-006-Method-Learning-Relay-Roadmap.png)

**Relay rule:** share a method with its version, input/output contract, scope, evidence, validation status, known failures, and revocation/rollback mechanism. Sharing an unvalidated hypothesis is permitted **only if clearly labeled as unvalidated**.

## 9. Minimal implementation: build less, measure more

Start with an LLM, a structured state object, a deterministic evidence/authorization checker, and an append-only JSONL episode ledger. Do **not** begin by building a self-modifying agent ecosystem.

**Milestone A — Contract:** implement a Scope Contract, residual object, question selection record, evidence status, and human-authorized decision update.  
**Milestone B — Replay:** log immutable, versioned Method Episode events; replay a session and reconstruct its decision state.  
**Milestone C — Comparison:** run fixed-checklist, free-form LLM, and bounded RIFL baselines under equal budgets.  
**Milestone D — Memory:** compare no memory, final-answer memory, transcript memory, and structured Calling Path memory on held-out tasks.  
**Milestone E — Transfer:** propose Method Patterns and test them with independent tasks, evidence, and predefined promotion/revocation rules.

The normative reference is [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md), [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md), and [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md). The phased research plan is in [DGML-IFL-006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md).

## 10. Reviewer checklist: seven questions before accepting a claim

- [ ] Is the task and applicability scope explicit, including exclusions and decision authority?
- [ ] Is the residual decision-relevant and localized, rather than merely plausible?
- [ ] Are generated counterexamples distinguished from verified evidence?
- [ ] Is the state or method change justified and reversible, with a preserved Calling Path?
- [ ] Is the baseline fair in data, budget, model access, and evaluation procedure?
- [ ] Is any learning claim supported by independent future-task evidence, not only retrospective examples?
- [ ] Are negative results, failures, residual uncertainties, and stopping conditions retained?

If any item fails, report the limitation and downgrade the claim rather than quietly filling the gap with model-generated text.

## 11. Common failure modes and safeguards

| Failure | Safeguard |
| --- | --- |
| Endless criticism without decision value | One consequential question per round; budget and stop rules |
| Generated scenario presented as a real counterexample | Explicit `candidate` vs `verified` evidence states |
| Premature narrowing or “skirt trimming” | Preserve alternative hypotheses and reopen branches on new evidence |
| Unbounded graph growth | Complexity budgets, versioned pruning, historical retention |
| Evaluator approves its own policy change | Independent evaluation and separate policy-evolution authorization |
| A single success is marketed as method learning | Held-out tasks, matched baselines, transfer boundaries |
| Transfer beyond scope | Scope contracts, evidence-gated Relay, revocation |
| Future information leaks into an experiment | Time-valid evidence, chronological splits, audit trail |
| Failure branches disappear from memory | Append-only episode ledger and rollback links |

## 12. Repository layout and navigation

```text
DGML-IFL/
├── README.md
├── START-HERE.md
├── CONTENTS.md                        # planned companion index
├── GLOSSARY.md                        # planned terminology reference
├── FIGURE-INDEX.md                    # planned figure reference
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
└── figures/
    ├── Fig-001-DGML-IFL-Grand-Architecture.png
    ├── Fig-002-Dynamic-Growth-Composition-Iteration.png
    ├── Fig-003-LLM-SI-Implicit-Explicit-Bridge.png
    ├── Fig-004-RIFL-Localization-Loop.png
    ├── Fig-005-Method-Graph-and-Calling-Path.png
    └── Fig-006-Method-Learning-Relay-Roadmap.png
```

For the full planned governance and publication package, consult [README.md](README.md). Links assume the repository directory structure shown above, even when the files are initially distributed as individual downloads.

## 13. Explicit leftovers: what is not settled

1. **Mechanistic claims:** Whether and how LLMs internally represent transferable methods is not established by this research program.
2. **Measurement:** A reliable, non-gameable metric for the value of a *question* or *Calling Path* remains to be validated.
3. **Causality:** Improvements must be separated from extra compute, longer context, evaluator bias, and data leakage.
4. **Generalization:** Cross-task transfer may fail because of domain shift, missing evidence, incompatible contracts, or negative transfer.
5. **Method evolution:** Growing graphs and changing scoring policies introduce additional complexity, control, and safety costs.
6. **Collective governance:** Provenance, conflicting evidence, revocation, and privacy-preserving Relay need practical implementations and independent assessment.
7. **Operational evidence:** v0.1.0 provides specifications and experimental designs, not published benchmark results establishing superiority.

These are **research targets**, not documentation omissions to be papered over.

## 14. Suggested next action

**If you are a reader:** begin with [DGML-IFL-001](research/DGML-IFL-001-Research-Vision-and-Scope.md) and [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md).

**If you are an engineer:** run the four-round synthetic refund review in Section 5, preserve the episode ledger, and compare against an unstructured LLM baseline.

**If you are an independent researcher:** challenge the claim hierarchy in Section 6; propose a held-out evaluation that could **disconfirm** the supposed advantage of structured Calling Path memory.

**If you are preparing a Relay contribution:** submit the scope, protocol, negative and positive results, full evidence provenance, versioned episode, applicability boundaries, and reproduction instructions. State clearly which claims remain hypothetical.

---

## Citation, authorship, and license

**DGML-IFL v0.1.0** — *Dynamic and Growing Method Learning through Iterative Falsification and Localization*. Research Relay Piece by **Sizhe Tan & GPT-Obot** (2026). See `CITATION.cff` when included in the published repository. License: **Apache-2.0**.

> **Find the residual. Ask the consequential question. Verify the change. Preserve the Calling Path. Transfer only what survives independent testing.**
