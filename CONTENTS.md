# CONTENTS — DGML-IFL v0.1.0

**Dynamic and Growing Method Learning through Iterative Falsification and Localization**  
**Document type:** Repository table of contents, research map, and cross-reference guide  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Research proposals and experimental designs; not an empirically validated implementation  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0

> **Navigation principle:** Follow the *discovery path*, not just the list of method nodes. Read from research question to contract, from contract to falsifiable case, and from case to independently tested transfer.

[README](README.md) · [START HERE](START-HERE.md) · [Research](#2-research-papers-six) · [Specifications](#3-specifications-three) · [Cases](#4-experimental-cases-three) · [Extensions](#5-research-extensions-five) · [Figures](#6-architecture-figures-six) · [Validation](#8-evidence-validation-and-governance-files)

---

## 1. Orientation and release scope

DGML-IFL investigates how a system could explicitly **discover, challenge, revise, compose, remember, and transfer methods**. The initial operational mechanism is **Residual-Driven Iterative Falsification and Localization (RIFL)**: identify a consequential residual, localize it, select a discriminating question, verify evidence, decide whether a revision is warranted, and preserve the complete **Calling Path** as a **Method Episode**. Only independently supported abstractions become candidates for reusable **Method Patterns**.

The v0.1.0 core consists of **six research papers, three specifications, three experimental case designs, five research extensions, and six figures**. The files define hypotheses, interfaces, examples, and evaluation plans; they do **not** establish that method-learning performance gains have been measured. Root-level governance and release documents listed below are companion artifacts prepared during repository assembly and must not be represented as completed until they exist.

| Start here | Audience | What to expect |
| --- | --- | --- |
| [README.md](README.md) | All readers | Project thesis, research boundaries, system architecture, and repository overview |
| [START-HERE.md](START-HERE.md) | New researchers and implementers | Suggested reading paths, key distinctions, and a first bounded experiment |
| **CONTENTS.md** | Navigators, reviewers, and Relay participants | Canonical inventory, document dependencies, figures, and validation cross-references |

### Evidence-state vocabulary

- **Proposed:** architecture, hypothesis, interface, or workflow has been articulated but not independently tested.
- **Specified:** a proposed behavior has explicit contracts and conformance criteria; specification is not implementation.
- **Candidate:** a possible Method Pattern, improvement, or counterexample awaiting admissible validation.
- **Validated:** independent, reproducible evidence supports a *particular claim under stated conditions*; do not apply this label to the whole framework by implication.
- **Leftover:** a limitation, untested assumption, missing artifact, or open research problem recorded explicitly.

---

## 2. Research papers (six)

The research sequence moves from the program's purpose to method evolution, the LLM–SI bridge, RIFL, Calling Path memory, and the practical validation/Relay roadmap.

| ID | Document | Primary contribution | Suggested next reading |
| --- | --- | --- | --- |
| **DGML-IFL-001** | [Research Vision and Scope](research/DGML-IFL-001-Research-Vision-and-Scope.md) | Motivation, problem formulation, scope, claims and non-claims | 002, 004 |
| **DGML-IFL-002** | [Dynamic, Growing, Compositional Method Learning](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) | Method units, growth, composition, iteration, and consolidation | EXT-001, EXT-002 |
| **DGML-IFL-003** | [LLM–SI Implicit–Explicit Method Intelligence](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) | Proposed interface between broad implicit LLM capabilities and explicit SI contracts | SPEC-001, EXT-005 |
| **DGML-IFL-004** | [Residual-Driven Falsification and Localization](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) | Bounded RIFL cycle, critical questions, counterexamples, and evidence | SPEC-002, CASE-001 |
| **DGML-IFL-005** | [Method Episodes, Calling Paths, and Memory](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) | Method Graph vs. Calling Path; path memory; reusable Method Pattern candidates | SPEC-003, EXT-003 |
| **DGML-IFL-006** | [Lightweight Engineering and Relay Roadmap](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md) | Minimal prototypes, experimental controls, evidence gates, staged Collective Relay | Cases, validation roadmap |

**Core distinction:** A **Method Graph** represents available methods and typed relations; a **Calling Path** is one concrete, possibly branching execution trace; a **Method Episode** preserves that trace together with state, evidence, decisions, failures, and versions. A **Method Pattern** is an abstraction proposed for reuse, not an automatically validated result.

---

## 3. Specifications (three)

Specifications are **proposed normative contracts** for a minimal implementation. They are designed to support independent conformance tests, not to certify a running system.

| ID | Document | Contract surface | Important acceptance concern |
| --- | --- | --- | --- |
| **SPEC-001** | [Minimal Method Learning Kernel](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) | Task scope, method units, state, control, residuals, bounded execution | Explicit state and authority; no uncontrolled growth |
| **SPEC-002** | [RIFL Loop and Question Protocol](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) | Question selection, hypothesis tests, evidence states, loop transitions, termination | Generated counterexample is not verified evidence |
| **SPEC-003** | [Method Episode and Validation Contract](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) | Calling Path recording, provenance, versions, candidate patterns, promotion and rollback | Reproducible trace and independent evidence gates |

**Recommended implementation order:** SPEC-001 → SPEC-002 → SPEC-003. Maintain the discipline **Spec-First → Conformance Before Runtime → Explicit Leftover**. A green test for a data contract does not, by itself, demonstrate better future-task performance.

---

## 4. Experimental cases (three)

The cases test *different potential failure modes* of method learning. They are not interchangeable demonstrations of a universal improvement.

| ID | Document | Research question | Essential baseline or falsification check |
| --- | --- | --- | --- |
| **CASE-001** | [PRD/ERD Engineering Meeting](cases/CASE-001-PRD-ERD-Engineering-Meeting.md) | Can RIFL select more consequential design-review questions than unstructured review or a checklist? | Matched-budget reviews; independently adjudicated defect discovery and false positives |
| **CASE-002** | [Pattern Counting Method Discovery](cases/CASE-002-Pattern-Counting-Method-Discovery.md) | Can residual-guided critique discover when a compressed representation loses information—and when a proposed pattern is redundant? | Compare coarse counts with exact remaining-deck composition and genuine sequence-dependent environments |
| **CASE-003** | [Investment Model Iterative Falsification](cases/CASE-003-Investment-Model-Iterative-Falsification.md) | Can local counterexamples and evidence-valid revisions improve a noisy model without overfitting? | Chronological splits, no lookahead, independent evaluation, risk/cost and multiple-testing controls |

### Interpretation safeguards

**CASE-001:** Finding a plausible omission is not equivalent to a verified requirement defect. Reviewers must adjudicate consequences and scope.

**CASE-002:** Under ideal random dealing, full remaining-deck composition is sufficient for the next-card distribution. Order-pattern features cannot add genuine next-card information conditional on that sufficient state; they may help recover information discarded by a coarse count or matter in independently demonstrated nonrandom environments. Pattern growth without incremental evidence is a negative result, not a failure of the research protocol.

**CASE-003:** Retrospective model refinement is especially vulnerable to selection effects and information leakage. This case does not offer investment advice or establish market-beating performance.

**Cross-case criterion:** A successful local revision is not proof of transferable **method learning**. The relevant test is whether a recorded, appropriately abstracted and validated *method* improves new tasks under comparable resource and evidence conditions.

---

## 5. Research extensions (five)

These extensions are **research surfaces** beyond the minimal RIFL kernel; none is a prerequisite for running the first controlled experiment.

| ID | Document | Proposed capability | Key control or risk |
| --- | --- | --- | --- |
| **EXT-001** | [Evolving Control Planes and Scoring Trees](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md) | Learn how prioritization, routing, stopping, and scoring policies should change | No self-certification; independent promotion and rollback |
| **EXT-002** | [Growing Method Graphs and Servo-Branching](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) | Branch, split, compose, merge, suspend, prune, and abstract method structures | Typed semantic contracts; bounded growth; preserve history |
| **EXT-003** | [Recursive Method Learning and Collective Relay](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) | Nested method units, multi-scale residuals, cross-agent method transfer | Termination, delegation contracts, scope-bound Relay |
| **EXT-004** | [Method Residuals and Autonomous Questioning](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md) | Detect residuals in the *method itself* and learn to select high-value questions | Question utility must be tested, not assumed from plausibility |
| **EXT-005** | [Residual Intelligence as a Service (RISL)](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) | Reusable localization, question planning, verification, and episode-recording services | Evidence provenance, tenant/domain boundaries, explicit authority |

### Relationship among the extensions

```text
RIFL kernel + Method Episode memory
                |
       +--------+---------+
       |                  |
  EXT-001 control    EXT-004 questioning
       |                  |
       +--------+---------+
                |
       EXT-002 Growing Method Graph
                |
       EXT-003 recursive learning + Relay
                |
       EXT-005 optional service integration (RISL)
```

This diagram is a **reading dependency sketch**, not a required runtime stack. RISL can wrap a small RIFL implementation before recursive or collective functionality exists.

---

## 6. Architecture figures (six)

All six figures use English labels and are intended for the `figures/` directory. Detailed captions, citation guidance, and file checks belong in [FIGURE-INDEX.md](FIGURE-INDEX.md) when assembled.

| Figure | Direct image | Illustrates | Best paired with |
| --- | --- | --- | --- |
| **Fig-001** | [DGML-IFL Grand Architecture](figures/Fig-001-DGML-IFL-Grand-Architecture.png) | Five conceptual layers, RIFL, method memory, Relay and RISL | README, DGML-IFL-001 |
| **Fig-002** | [Dynamic Growth, Composition, Iteration](figures/Fig-002-Dynamic-Growth-Composition-Iteration.png) | Growth, composition, falsification, evidence, branching, pruning, consolidation | DGML-IFL-002, EXT-001 |
| **Fig-003** | [LLM–SI Implicit–Explicit Bridge](figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png) | Proposed transformation from implicit capabilities to auditable methods | DGML-IFL-003 |
| **Fig-004** | [RIFL Localization Loop](figures/Fig-004-RIFL-Localization-Loop.png) | Residual → Localization → Question → Evidence → Falsification → Decision → Memory | DGML-IFL-004, SPEC-002 |
| **Fig-005** | [Method Graph and Calling Path](figures/Fig-005-Method-Graph-and-Calling-Path.png) | Available method graph, selected path, episode, reusable pattern | DGML-IFL-005, EXT-002 |
| **Fig-006** | [Method Learning Relay Roadmap](figures/Fig-006-Method-Learning-Relay-Roadmap.png) | Evidence-gated passage from method unit to revalidated cross-task Relay | DGML-IFL-006, EXT-003 |

**Diagram interpretation:** These are conceptual schematics, not benchmark plots, measurements, or demonstrations of a deployed system. A visually connected arrow is a proposed relation, not proof of integration.

---

## 7. Cross-cutting topic index

| Topic | Core source | Operational specification | Example / extension |
| --- | --- | --- | --- |
| Research thesis and non-claims | DGML-IFL-001 | — | CASE-001–003 |
| Dynamic method growth and composition | DGML-IFL-002 | SPEC-001 | EXT-001, EXT-002 |
| LLM–SI interface | DGML-IFL-003 | SPEC-001, SPEC-002 | EXT-005 |
| Residual localization | DGML-IFL-004 | SPEC-002 | CASE-001, EXT-004 |
| Falsification and evidence quality | DGML-IFL-004 | SPEC-002, SPEC-003 | CASE-002, CASE-003 |
| Question selection and autonomy | DGML-IFL-004 | SPEC-002 | EXT-004 |
| Calling Path vs. Method Node | DGML-IFL-005 | SPEC-003 | CASE-002, EXT-002 |
| Method Episodes and provenance | DGML-IFL-005 | SPEC-003 | CASE-001–003 |
| Method Pattern abstraction and promotion | DGML-IFL-005 | SPEC-003 | EXT-002, EXT-003 |
| Control Plane / Scoring Tree evolution | DGML-IFL-002 | SPEC-001 | EXT-001 |
| Multi-scale recursive learning | DGML-IFL-006 | SPEC-001, SPEC-003 | EXT-003 |
| Collective Learning and Relay | DGML-IFL-006 | SPEC-003 | EXT-003, EXT-005 |
| RISL service boundaries | DGML-IFL-003, 006 | SPEC-001–003 | EXT-005 |
| Experimental baselines and negative results | DGML-IFL-006 | SPEC-002, SPEC-003 | CASE-001–003 |

---

## 8. Evidence, validation, and governance files

The following files are part of the **intended root-level release inventory**. Their inclusion in this table is a *navigation target*, not a claim that they have already been written, validated, or published. Do not use these placeholders as evidence citations before the actual documents are present.

| Target filename | Intended function |
| --- | --- |
| `GLOSSARY.md` | Stable definitions, distinctions, abbreviations and naming rules |
| `FIGURE-INDEX.md` | Figure inventory, captions, usage notes and consistency checks |
| `FUTURE-DIRECTIONS.md` | Prioritized research directions and integration opportunities |
| `OPEN-QUESTIONS.md` | Unresolved technical and scientific questions |
| `TESTABLE-HYPOTHESES.md` | Falsifiable hypotheses with expected observations and failure conditions |
| `VALIDATION-ROADMAP.md` | Staged evaluation plan, baselines, independent tests and evidence gates |
| `CLAIMS-AND-EVIDENCE.md` | Claim-by-claim support level, counterevidence and explicit leftovers |
| `BASELINES-AND-RELATED-WORK.md` | Comparators, prior-art positioning and non-equivalence caveats |
| `STRUCTURAL-CLAIMS-REGISTRY.md` | Versioned structural claims, dependencies, status and traceability |
| `CHANGELOG.md` | Version history and material revisions |
| `CITATION.cff` | Citation metadata for the repository |
| `.zenodo.json` | Zenodo deposition metadata (must preserve leading dot) |
| `LICENSE` | Apache-2.0 license text; confirm presence before public release |

### Planned release directory

| Target filename | Intended function |
| --- | --- |
| `release/GitHub-Release-Notes-v0.1.0.md` | Release scope, contents, limitations and validation status |
| `release/ResearchGate-Description.txt` | Concise research presentation and discoverability description |
| `release/DGML-IFL-v0.1.0-ResearchGate-Overview.pdf` | Portable, reader-friendly research overview |

**Release gate:** Before tagging v0.1.0, check that the linked paths exist in the assembled repository; verify metadata and figure links; reconcile claims against the evidence registry; ensure that no synthetic demonstration is labeled as empirical validation; and list any unfinished companion artifacts as explicit leftovers.

---

## 9. Recommended reading paths

### A. Ten-minute conceptual orientation

[README](README.md) → [DGML-IFL-001](research/DGML-IFL-001-Research-Vision-and-Scope.md) (abstract and scope) → [Fig-004](figures/Fig-004-RIFL-Localization-Loop.png) → [Fig-005](figures/Fig-005-Method-Graph-and-Calling-Path.png).

**Question to keep in mind:** What does the system retain that a final answer or ordinary transcript does not?

### B. Minimal RIFL implementation

[SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md) → [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md) → [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md) → [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md).

**Exit criterion:** Produce a bounded, replayable episode with explicit evidence states, authorized transitions, termination, and at least one independently adjudicated test; do not claim transfer yet.

### C. Method discovery and representation critique

[DGML-IFL-002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) → [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md) → [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md) → [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md).

**Exit criterion:** Identify at least one representation change that survives a sufficient-state baseline, and one proposed change correctly rejected as redundant or unsupported.

### D. Skeptical evaluation in noisy domains

[CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md) → [DGML-IFL-006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md) → `VALIDATION-ROADMAP.md` (when present) → `CLAIMS-AND-EVIDENCE.md` (when present).

**Exit criterion:** Separate hypothesis generation from time-valid evidence, preregister decision rules where possible, and report negative as well as positive results.

### E. Recursive learning and Collective Relay

[DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) → [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md) → [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md) → [Fig-006](figures/Fig-006-Method-Learning-Relay-Roadmap.png).

**Exit criterion:** Define a transferable Relay Packet with provenance, applicability bounds, independent validation status, version, and revocation mechanism.

---

## 10. Traceability and repository assembly checklist

A reviewer or future Relay participant should be able to answer the following without guessing:

1. **What is being claimed?** Identify the claim ID and its precise scope; distinguish proposed mechanism from measured outcome.
2. **What is the contract?** Locate the SPEC and its conformance requirements.
3. **Where is the example?** Locate the relevant CASE, including synthetic data and assumptions.
4. **What could falsify it?** Name a baseline, counterexample, negative result, or holdout test.
5. **What was learned?** Distinguish a changed answer, changed method, changed questioning policy, and validated transfer.
6. **What is remembered?** Preserve the Calling Path, alternatives, evidence provenance, and revision history—not merely the final Method Node.
7. **What can be transferred?** State the Method Pattern's applicability boundary, version, validation state, and revocation path.
8. **What remains unfinished?** Keep explicit leftovers visible at both document and repository levels.

### Suggested publication sequence

```text
Research + Specifications + Cases + Extensions + Figures
                           |
                    README + START-HERE
                           |
                       CONTENTS
                           |
               GLOSSARY + FIGURE-INDEX
                           |
       OPEN QUESTIONS + HYPOTHESES + VALIDATION
                           |
         CLAIMS / BASELINES / STRUCTURAL REGISTRY
                           |
             CHANGELOG + CITATION + ZENODO
                           |
                Release notes + RG overview
                           |
                Final link and claim audit
```

The arrows indicate an **assembly workflow**, not evidence of completed implementation or validated performance.

---

## 11. Citation, license, and contribution principles

**Authors:** Sizhe Tan & GPT-Obot. **License:** Apache-2.0. Consult `CITATION.cff` and `.zenodo.json` once created and checked against the actual repository version and publication metadata. Do not invent a DOI, publication venue, benchmark result, or third-party endorsement.

Contributions are particularly useful when they provide a minimal reproducer, independent counterexample, contract violation, baseline comparison, negative result, or an auditable Method Episode. Proposed Method Patterns should include evidence provenance and a clearly bounded scope; a persuasive narrative alone is not sufficient for promotion.

**Research posture:** Spec-First. Conformance Before Runtime. Explicit Leftover. Independent Evidence Before Relay.

---

*End of CONTENTS.md — DGML-IFL v0.1.0.*
