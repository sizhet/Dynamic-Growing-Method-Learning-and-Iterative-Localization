# DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization

**A specification-first research program for learning not only which methods solve problems, but how methods are discovered, challenged, revised, composed, remembered, and transferred.**

**Version:** v0.1.0 (Research Relay Piece)  
**Status:** Research hypotheses, architectural proposals, experimental protocols; **not a validated implementation**  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0


![DGML-IFL Grand Architecture](figures/Fig-001-DGML-IFL-Grand-Architecture.png)

> **Core proposition:** Learn the consequential *Calling Path*, not only the successful Method Node. Find the residual; ask a discriminating question; verify the evidence; update the method with justification; retain failures and boundaries; test transfer independently.

## 1. Why this repository exists

Large language models (LLMs) can generate plausible hypotheses, identify apparent inconsistencies, propose counterexamples, and suggest problem-solving procedures. Such capabilities are valuable, but **a fluent answer is not evidence that a reusable method has been learned**. A method-learning system also needs explicit state, constraints, localization, evidence provenance, decision governance, path memory, and measurable improvements on future tasks.

DGML-IFL investigates a bridge between **implicit method competence** and **explicit, auditable Structural Intelligence (SI)**. It asks whether methods can be learned as *evolving, compositional structures*, rather than treated as a fixed list of prompts or algorithms. Its practical entry point is a bounded **Residual-Driven Iterative Falsification and Localization (RIFL)** loop. Its longer-range research direction includes Growing Method Graphs, evolving Control Planes and Scoring Trees, recursive method learning, Autonomous Questioning, Collective Relay, and a proposed Residual Intelligence Service Layer (RISL).

This is an **open research program**. Neither a dedicated internal LLM method-learning mechanism nor superior DGML-IFL performance is assumed or claimed.

## 2. Research questions

1. **Discovery:** Can a system find the *next consequential question* more reliably than unstructured critique or a fixed checklist?
2. **Localization:** Can it narrow the scope of a consequential residual without prematurely excluding valid alternatives?
3. **Falsification:** Can it distinguish an appealing, generated counterexample from independently verified evidence?
4. **Growth:** When should a Method Graph add, branch, split, compose, merge, suspend, or prune methods—and when should it remain unchanged?
5. **Memory:** Does retaining structured Calling Paths and Method Episodes outperform storing final answers or transcripts alone?
6. **Transfer:** Do validated Method Patterns improve *new* tasks under matched resource budgets and explicit applicability boundaries?
7. **Governance:** Can Control Planes, Scoring Trees, and questioning policies evolve without self-certifying their own improvement?
8. **Relay:** Can methods be exchanged between agents, teams, or applications with traceable evidence, versioning, rollback, and revocation?

## 3. Minimal conceptual model

### 3.1 The RIFL loop

```text
Task + Scope + Constraints
          |
          v
  Detect consequential residual
          |
          v
  Localize residual and uncertainty
          |
          v
  Select discriminating question / test
          |
          v
  Obtain and independently check evidence
          |
          v
  Falsify / retain / revise hypothesis
          |
          v
  Update bounded task or method state
          |
          v
  Record Calling Path + Method Episode
          |
          +----> Repeat if justified by residual, budget, and stopping rules
          |
          +----> Extract candidate Method Pattern
                         |
                  Independent validation
                         |
                  Scope-bounded Relay
```

![RIFL Localization Loop](figures/Fig-004-RIFL-Localization-Loop.png)

The loop is *iterative but bounded*. A proposed change is not automatically promoted because an LLM recommended it. Evidence must be relevant, time-valid where applicable, independently checkable, and adequate for the claim being made. Rejected and abandoned paths remain available for audit and future learning.

### 3.2 What is learned?

| Object | Meaning | Important distinction |
| --- | --- | --- |
| **Method Unit** | A bounded operation with an input/output contract | A unit is not itself a learned strategy |
| **Method Graph** | A growing network of methods and their typed relations | A graph describes possible routes, not just one execution |
| **Calling Path** | The concrete sequence of selected method operations, decisions, and branches | Paths include detours, failed hypotheses, and rollback |
| **Method Episode** | A versioned record of a task-specific path, states, evidence, outcomes, and scope | More than a transcript or final answer |
| **Method Pattern** | A candidate reusable structure abstracted from episodes | Must pass independent tests before being called validated |
| **Control Plane / Scoring Tree** | Policies for prioritization, routing, stopping, and structural change | Cannot serve as sole evaluator of its own evolution |
| **Relay Packet** | A transferable method artifact with evidence and applicability boundaries | Transfer is conditional, revocable, and revalidated |

![Method Graph and Calling Path](figures/Fig-005-Method-Graph-and-Calling-Path.png)

### 3.3 Dynamic, growing, compositional, iterative

- **Dynamic:** Change method selection as new evidence changes the problem state.
- **Growing:** Add or refine methods when an identified residual warrants additional structure.
- **Compositional:** Combine method units under explicit semantic contracts.
- **Iterative:** Repeat localization, falsification, validation, and revision under stopping rules.
- **Consolidating:** Compress validated experience into retrievable patterns without erasing provenance or failures.

![Dynamic Growth, Composition, and Iteration](figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

## 4. Start here: reading paths

**New reader (approximately 30–45 minutes):** `START-HERE.md` → [Research Vision](research/DGML-IFL-001-Research-Vision-and-Scope.md) → [RIFL](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) → [PRD/ERD case](cases/CASE-001-PRD-ERD-Engineering-Meeting.md).

**Implementer:** [Lightweight Roadmap](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md) → [Minimal Kernel](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) → [Question Protocol](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) → [Episode and Validation Contract](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) → `VALIDATION-ROADMAP.md`.

**Method-learning researcher:** [Dynamic Method Learning](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) → [LLM–SI Bridge](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) → [Calling Paths and Memory](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) → [Method Graphs](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) → [Collective Relay](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md).

**Critical evaluator:** `CLAIMS-AND-EVIDENCE.md` → `BASELINES-AND-RELATED-WORK.md` → `TESTABLE-HYPOTHESES.md` → `STRUCTURAL-CLAIMS-REGISTRY.md` → the three case protocols. The listed root governance documents are planned companion files and may be added during repository assembly.

## 5. Repository map

```text
DGML-IFL/
├── README.md
├── START-HERE.md
├── CONTENTS.md
├── GLOSSARY.md
├── FIGURE-INDEX.md
├── FUTURE-DIRECTIONS.md
├── OPEN-QUESTIONS.md
├── TESTABLE-HYPOTHESES.md
├── VALIDATION-ROADMAP.md
├── CLAIMS-AND-EVIDENCE.md
├── BASELINES-AND-RELATED-WORK.md
├── STRUCTURAL-CLAIMS-REGISTRY.md
├── CHANGELOG.md
├── CITATION.cff
├── .zenodo.json
├── LICENSE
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
├── figures/
│   ├── Fig-001-DGML-IFL-Grand-Architecture.png
│   ├── Fig-002-Dynamic-Growth-Composition-Iteration.png
│   ├── Fig-003-LLM-SI-Implicit-Explicit-Bridge.png
│   ├── Fig-004-RIFL-Localization-Loop.png
│   ├── Fig-005-Method-Graph-and-Calling-Path.png
│   └── Fig-006-Method-Learning-Relay-Roadmap.png
└── release/
    ├── GitHub-Release-Notes-v0.1.0.md
    ├── ResearchGate-Description.txt
    └── DGML-IFL-v0.1.0-ResearchGate-Overview.pdf
```

**Assembly note:** The map describes the intended release layout. The six research papers, three specifications, three cases, five extensions, and six figures form the core content. Root navigation, evidence/governance, metadata, and release artifacts are completed separately. A link in this README does not establish that the referenced companion file has already been added to the repository.

## 6. Research documents

| ID | Document | Contribution |
| --- | --- | --- |
| 001 | [Research Vision and Scope](research/DGML-IFL-001-Research-Vision-and-Scope.md) | Research question, hypotheses, scope, non-claims |
| 002 | [Dynamic, Growing, Compositional Method Learning](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) | Method evolution, composition, consolidation |
| 003 | [LLM–SI Implicit–Explicit Method Intelligence](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) | Hypothesized bridge between capabilities and explicit methods |
| 004 | [Residual-Driven Falsification and Localization](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) | RIFL as the minimal learning loop |
| 005 | [Method Episodes, Calling Paths, and Memory](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) | Path-first experience and memory contracts |
| 006 | [Lightweight Engineering and Relay Roadmap](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md) | Phased build, baselines, evidence gates, relay |

## 7. Specifications

| Specification | Purpose |
| --- | --- |
| [SPEC-001 — Minimal Method Learning Kernel](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) | Bounded execution state, method units, controls, residuals |
| [SPEC-002 — RIFL Loop and Question Protocol](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) | Candidate questions, evidence checks, transitions, termination |
| [SPEC-003 — Method Episode and Validation Contract](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) | Traceability, provenance, pattern promotion, validation |

**Design discipline:** Spec-First → Conformance Before Runtime → Explicit Leftover. The specifications describe testable contracts; they do not imply a completed reference implementation.

## 8. Three experimental cases

### CASE-001 — PRD/ERD engineering meetings

[Read CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md). A bounded design-review setting in which the next high-impact question may reveal an omitted requirement, contradictory state transition, missing constraint, or ERD mismatch. Compare against free-form LLM review, fixed checklists, and matched-budget RIFL variants. Measure independently adjudicated defect discovery, relevance, cost, false positives, and transfer.

### CASE-002 — Card Counting to Patterns Counting: method discovery

[Read CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md). A case about **how a representation is challenged**, not a claim of superior gambling outcomes. Distinguish coarse count information from exact remaining-deck composition and true order-dependent effects. Under ideal random dealing, order patterns cannot create predictive information beyond a sufficient representation of remaining composition. Additional features require controlled evidence of incremental predictive or decision value, and should be rejected when redundant.

### CASE-003 — Investment-model iterative falsification

[Read CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md). A high-stakes, noisy test of whether well-chosen counterexamples and time-valid evidence improve model quality. Require chronological splits, prevention of lookahead leakage, independent evaluation, cost-aware risk measures, and multiple-testing controls. **This is a research protocol, not investment advice or evidence of market-beating returns.**

## 9. Extensions and integration surfaces

| Extension | Research direction |
| --- | --- |
| [EXT-001 — Evolving Control Planes and Scoring Trees](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md) | Evidence-gated control-policy and scoring-structure changes |
| [EXT-002 — Growing Method Graphs and Servo Branching](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) | Dynamic branching, composition, pruning, and rollback |
| [EXT-003 — Recursive Method Learning and Collective Relay](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) | Nested method units, multi-scale residuals, validated relay |
| [EXT-004 — Method Residuals and Autonomous Questioning](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md) | Learning how to ask the next consequential question |
| [EXT-005 — Residual Intelligence as a Service](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) | Candidate reusable residual-localization and verification service |

DGML-IFL is designed to **interface with**, not subsume or claim implementation of, related SI research on Structural Intelligence Framework (SIF), Universal Control Planes and Scoring Folding (UCPSF), Autonomous Questioning Structural Intelligence (AQSI), Constrained Delta Evolution (CDE), Object-Centric Structural Reasoning and Evolution (OCSRE), Universal Intelligence Evolution and Relay Unit (UIERU), and intelligence spillover/transfer/relay. These are proposed research connections; integration requires compatible contracts and independent tests.

![LLM–SI Implicit–Explicit Bridge](figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

## 10. Validation: what would count as progress?

The program evaluates **future task performance**, not merely whether a model can produce a compelling explanation of a method.

**Recommended comparisons:** fixed human-authored workflow; checklist; unconstrained LLM critic; structured RIFL without memory; RIFL with episode retrieval; RIFL with independently validated method patterns; and, when appropriate, dynamic graph/control variants. Compare under matched time, model-call, token, and external-evidence budgets.

**Measure:** residual localization precision; verified critical-defect detection; question discrimination; evidence provenance; false-alarm and unjustified-change rates; task success; latency and compute cost; reproducibility; held-out transfer; memory retrieval quality; and rollback/revocation correctness.

**Reject or revise a claim when:** improvement disappears under matched budgets; evidence is circular or time-invalid; gains vanish on held-out tasks; a more complete baseline explains the purported novelty; graph growth adds cost without benefit; or a learned pattern fails outside its stated applicability boundary.

A generated counterexample is a *candidate*, not verified evidence. A saved path is *experience*, not necessarily learning. A method pattern is *candidate reuse* until independently validated. A successful demonstration is *not* a general performance guarantee.

## 11. Lightweight implementation sequence

1. **Phase A — Contracts and baseline:** freeze a small task family, evaluation rubric, method-unit schema, and evidence rules.
2. **Phase B — RIFL MVP:** implement one bounded residual–question–evidence–decision loop, including termination and a complete decision ledger.
3. **Phase C — Episode memory:** record structured Calling Paths; compare with transcript-only and no-memory baselines.
4. **Phase D — Pattern extraction:** propose reusable patterns from episodes; validate independently on held-out tasks and record negative results.
5. **Phase E — Controlled structural evolution:** permit limited branching/composition and score-policy changes only after measurable benefit.
6. **Phase F — Relay and service experiments:** test versioned, scope-bounded transfer and optional RISL APIs, with rollback and revocation.

**Start small.** A single-domain, single-controller prototype with clear evidence and conformance tests is preferable to a large multi-agent architecture that cannot isolate causal contributions.

![Method Learning Relay Roadmap](figures/Fig-006-Method-Learning-Relay-Roadmap.png)

## 12. Open issues and explicit leftovers

- There is no established proof that the proposed method representation is necessary, sufficient, or more efficient than strong prompting or workflow baselines.
- Selecting the most consequential question requires calibrated utility and may itself become a learned, biased, or gameable policy.
- A negative result can reflect insufficient signal, a weak question planner, unreliable evidence, or an unsuitable benchmark; protocols must distinguish these possibilities.
- Compression of episodes into Method Patterns may discard the context that made a method work; versioning and applicability boundaries are mandatory.
- Dynamic growth can cause uncontrolled complexity, evaluation leakage, circular validation, and policy self-approval.
- Collective Relay introduces provenance, compatibility, trust, privacy, contamination, revocation, and governance questions.
- The relationship between observed LLM method competence and any particular internal mechanism remains an open scientific question.
- The six figures are **conceptual diagrams**, not evidence that every depicted layer has been built or empirically verified.

## 13. Figures

| Figure | Caption |
| --- | --- |
| [Fig-001](figures/Fig-001-DGML-IFL-Grand-Architecture.png) | Grand architecture and proposed learning layers |
| [Fig-002](figures/Fig-002-Dynamic-Growth-Composition-Iteration.png) | Dynamic growth, composition, iteration, consolidation |
| [Fig-003](figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png) | Implicit–explicit LLM–SI bridge |
| [Fig-004](figures/Fig-004-RIFL-Localization-Loop.png) | Bounded RIFL localization and falsification loop |
| [Fig-005](figures/Fig-005-Method-Graph-and-Calling-Path.png) | Graph, path, episode, and pattern distinctions |
| [Fig-006](figures/Fig-006-Method-Learning-Relay-Roadmap.png) | Evidence-gated validation and collective relay |

All six figures are prepared as repository-friendly PNG assets (each under 300 KB). See `FIGURE-INDEX.md` when available for detailed captions and placement guidance.

## 14. Reproducibility and contributions

Independent researchers are encouraged to challenge assumptions, propose counterexamples, test simpler baselines, reproduce failed as well as successful episodes, and submit **minimal relay packets** containing task scope, input snapshot, method version, full Calling Path, evidence provenance, outcome, costs, negative results, and applicability limits.

Before claiming replication, document the model and tool versions, random seeds where applicable, evaluation datasets, time boundaries, adjudication rules, budgets, and stopping conditions. Avoid including private or restricted data in public relay artifacts. Use explicit consent and access controls for externally sourced material.

**Release checklist:** verify all relative links after placing files in the directories shown above; confirm conformance tests and claim registry; include Apache-2.0 `LICENSE`; complete citation and Zenodo metadata; verify images and release artifacts; clearly label all unimplemented components and unvalidated claims.

## 15. Citation and license

**Suggested citation (until an official DOI is assigned):**

> Tan, S., & GPT-Obot. (2026). *DGML-IFL: Dynamic and Growing Method Learning through Iterative Falsification and Localization* (v0.1.0, Research Relay Piece). Research repository. DOI: pending.

No DOI is asserted here. Once released and archived, update the citation to the actual registered DOI and consult `CITATION.cff` and `.zenodo.json` for canonical metadata.

**License:** Apache License 2.0. See `LICENSE` in the published repository. Research claims, illustrations, and architectural hypotheses are provided without performance guarantees.

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**Research principle:** *Preserve the path; verify the change; learn only what transfers.*
