# FIGURE-INDEX — DGML-IFL v0.1.0

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document type:** Canonical figure register, captions, interpretation guide, and cross-reference map  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Conceptual architecture illustrations; not empirical results or implementation evidence  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Repository location:** `FIGURE-INDEX.md`

> **Figure-reading principle:** A diagram is a navigational model of a research proposal. Arrows indicate *proposed information flow or dependency*, not demonstrated causal efficacy. A depicted Method Pattern is not thereby a validated Method Pattern.

[README](README.md) · [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [GLOSSARY](GLOSSARY.md)

---

## 1. Scope and inventory

The six illustrations provide complementary views of one proposed method-learning program: its layered architecture; the dynamic method-growth process; the implicit–explicit LLM–SI interface; the Residual-Driven Iterative Falsification and Localization (RIFL) loop; the distinction between method graphs and observed calling paths; and the evidence-gated Collective Relay roadmap.

All figures are conceptual. The surrounding research documents specify hypotheses, interfaces, illustrative traces, failure modes, and prospective validation. **None of the images is an experimental measurement, a benchmark result, or evidence that a working implementation exists.**

| ID | Figure and source file | Primary question | Best entry point |
| --- | --- | --- | --- |
| Fig-001 | [DGML-IFL Grand Architecture](figures/Fig-001-DGML-IFL-Grand-Architecture.png) | How do the proposed layers relate? | [DGML-IFL-001](research/DGML-IFL-001-Research-Vision-and-Scope.md) |
| Fig-002 | [Dynamic Growth, Composition & Iteration](figures/Fig-002-Dynamic-Growth-Composition-Iteration.png) | How can methods change while remaining controlled? | [DGML-IFL-002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md) |
| Fig-003 | [LLM–SI Implicit–Explicit Bridge](figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png) | How might implicit competence become auditable method artifacts? | [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md) |
| Fig-004 | [RIFL Localization Loop](figures/Fig-004-RIFL-Localization-Loop.png) | What happens in one bounded falsification cycle? | [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md) |
| Fig-005 | [Method Graph and Calling Path](figures/Fig-005-Method-Graph-and-Calling-Path.png) | What must be preserved to learn a method rather than only an answer? | [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md) |
| Fig-006 | [Method Learning Relay Roadmap](figures/Fig-006-Method-Learning-Relay-Roadmap.png) | When can local learning be promoted and transferred? | [DGML-IFL-006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md) |

**Path note:** The canonical repository layout places the six research documents in `research/`, specifications in `specs/`, cases in `cases/`, extensions in `extensions/`, and images in `figures/`. The Markdown links in this index target that layout. If the documents are staged in a flat working folder before publication, move them into the declared directories rather than silently changing the canonical links.

---

## 2. Fig-001 — DGML-IFL Grand Architecture

![Fig-001: DGML-IFL Grand Architecture](figures/Fig-001-DGML-IFL-Grand-Architecture.png)

**File:** `figures/Fig-001-DGML-IFL-Grand-Architecture.png`  
**Recommended short caption:** *Proposed layered DGML-IFL architecture connecting execution, bounded RIFL cycles, method memory and evolution, and Collective Relay/service interfaces.*

**Extended caption.** The diagram organizes the research proposal as a layered system linking task/environment inputs to an execution and capability layer, a RIFL core, method-learning structures, meta-method adaptation, and collective/service-facing interfaces. Feedback paths indicate that residuals, independent evidence, and previous episodes can influence subsequent method selection and revision. Layer boundaries are conceptual contracts, not proof of software separation or deployment readiness.

**How to read it.** Read from task/environment through the proposed capability and learning layers; then follow the feedback arrows toward the next bounded execution. Outputs such as traceable episodes and reusable patterns are *target artifacts*, subject to validation gates. The architectural layers do not imply that every deployment must implement all components at once.

**Interpretation boundaries.** A layer labeled learning does not establish that learning occurred. The Collective Relay layer does not establish interoperability, governance, or successful transfer. An illustrated feedback connection does not establish stable convergence.

**Relevant documents:** [DGML-IFL-001](research/DGML-IFL-001-Research-Vision-and-Scope.md), [DGML-IFL-006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md), [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md), [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md), [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md).

**Evidence needed:** implementable module interfaces, traceable state transitions, end-to-end conformance tests, and an independently reproduced task-level improvement over matched baselines.

---

## 3. Fig-002 — Dynamic Growth, Composition & Iteration

![Fig-002: Dynamic Growth, Composition and Iteration](figures/Fig-002-Dynamic-Growth-Composition-Iteration.png)

**File:** `figures/Fig-002-Dynamic-Growth-Composition-Iteration.png`  
**Recommended short caption:** *Conceptual cycle for residual-guided method growth, composition, challenge, branching, pruning, and consolidation.*

**Extended caption.** The illustration presents a circular account of method evolution: identify a consequential residual; examine candidate distinctions; compose or revise method units; test with independent evidence; branch when uncertainty remains; prune active complexity when unsupported; and consolidate only defensible improvements. The cycle is adaptive rather than a requirement to traverse every depicted step on every iteration.

**How to read it.** Growth and composition are **candidate operations**, not default success conditions. A no-change decision, rejected branch, rollback, or early stop can be a correct outcome. Pruning should remove unsupported *active* structure while retaining historical episode evidence and reasons for rejection. Composition requires compatible semantic contracts and explicit provenance.

**Interpretation boundaries.** More nodes do not necessarily mean better methods; repeated iteration does not necessarily imply improvement; an apparent pattern can be a byproduct of overfitting or redundant representation. The figure does not specify an optimization objective or prove convergence.

**Relevant documents:** [DGML-IFL-002](research/DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md), [EXT-001](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md), [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md), [SPEC-001](specs/SPEC-001-Minimal-Method-Learning-Kernel.md), [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md).

**Evidence needed:** ablations separating growth from composition, complexity-adjusted performance, reversible structural edits, matched compute budgets, and held-out evaluation of proposed improvements.

---

## 4. Fig-003 — LLM–SI Implicit–Explicit Bridge

![Fig-003: LLM-SI Implicit-Explicit Bridge](figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png)

**File:** `figures/Fig-003-LLM-SI-Implicit-Explicit-Bridge.png`  
**Recommended short caption:** *Hypothesized interface from LLM-generated candidate reasoning and questions to SI-structured, evidence-traceable method artifacts.*

**Extended caption.** The left side represents capabilities that may be expressed by an LLM through task performance, such as broad knowledge, pattern recognition, candidate explanations, and heuristic problem solving. The bridge introduces explicit residual localization, question selection, evidence checks, and recorded episodes. The right side represents prospective structured artifacts: traceable reasoning steps, candidate methods, versioned patterns, and controlled Relay.

**How to read it.** The bridge is an **engineering proposal for externalizing and testing behavior**. It does not claim direct access to the model's latent internal algorithms. An LLM's generated counterexample is a hypothesis or candidate evidence until checked against an independent, admissible source. The SI layer adds inspectable contracts and records; it does not automatically make the underlying answer correct.

**Interpretation boundaries.** “Implicit” is a behavioral description, not a proven neural mechanism. “Explicit” means externally represented and auditable, not necessarily correct. Collective intelligence is a research objective, not an observed result.

**Relevant documents:** [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md), [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md), [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md), [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md), [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md).

**Evidence needed:** compare raw LLM outputs, structured questioning, independently verified RIFL, and RIFL with method memory; assess both accuracy and additional cost.

---

## 5. Fig-004 — RIFL Localization Loop

![Fig-004: RIFL Localization Loop](figures/Fig-004-RIFL-Localization-Loop.png)

**File:** `figures/Fig-004-RIFL-Localization-Loop.png`  
**Recommended short caption:** *Bounded RIFL loop: residual detection, localization, consequential question, evidence, falsification, decision, and episode recording.*

**Extended caption.** The seven-stage loop expresses the minimal RIFL research mechanism. A task scope and provisional model expose a residual. Localization identifies where the current account is weak. A discriminating question is selected and answered using time-valid, independently checkable evidence. The current hypothesis is retained, modified, suspended, or rejected according to the evidence and decision contract. The full Calling Path is recorded as an episode; the next cycle is conditional on a remaining consequential residual.

**How to read it.** Scope, uncertainty, evidence quality, and stopping criteria constrain the loop throughout. “Falsification” means a disciplined attempt to challenge a hypothesis, not an assumption that every challenge succeeds. Evidence that fails to discriminate can justify retaining uncertainty rather than changing the model. Episode recording should include failures and no-change decisions.

**Interpretation boundaries.** A generated question is not automatically a good question; a generated answer is not automatically verified evidence; repeated cycles do not imply an endless search. The controller needs explicit termination and budget rules.

**Relevant documents:** [DGML-IFL-004](research/DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md), [SPEC-002](specs/SPEC-002-RIFL-Loop-and-Question-Protocol.md), [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md), [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md), [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md).

**Evidence needed:** question-value tests, source-admissibility checks, independent counterexample verification, decision trace audits, and comparisons against open-ended questioning and static checklists.

---

## 6. Fig-005 — Method Graph and Calling Path

![Fig-005: Method Graph and Calling Path](figures/Fig-005-Method-Graph-and-Calling-Path.png)

**File:** `figures/Fig-005-Method-Graph-and-Calling-Path.png`  
**Recommended short caption:** *Distinction between a growing method graph, a traversed Calling Path, a recorded Method Episode, and a candidate reusable Method Pattern.*

**Extended caption.** The graph represents available and proposed Method Units, possible branches, composition links, and suspended alternatives. A highlighted Calling Path represents the actual sequence of selections, questions, evidence checks, revisions, and decisions for a particular task. A Method Episode adds context, provenance, outcome, costs, and failure records to that trace. A Method Pattern is a candidate abstraction derived from multiple relevant episodes and is not promoted merely because it is memorable or repeated.

**How to read it.** Follow the highlighted path through the graph, but inspect non-selected branches and reasons for abandonment. Distinguish the **space of possible methods** from the **observed execution** and from the **evidence-bearing record**. Reusable patterns require a stated scope, compatibility rules, and independent transfer tests.

**Interpretation boundaries.** A path may contain cycles, failed branches, or revisions; the image simplifies these. The diagram's visible path is illustrative, not a recorded run. “Analyze → Localize → Integrate” is a schematic pattern label, not a validated universal method.

**Relevant documents:** [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md), [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md), [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md), [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md), [CASE-002](cases/CASE-002-Pattern-Counting-Method-Discovery.md).

**Evidence needed:** trace reconstruction, provenance completeness, replay/rollback tests, method-pattern extraction controls, and out-of-distribution transfer with negative controls.

---

## 7. Fig-006 — Method Learning Relay Roadmap

![Fig-006: Method Learning Relay Roadmap](figures/Fig-006-Method-Learning-Relay-Roadmap.png)

**File:** `figures/Fig-006-Method-Learning-Relay-Roadmap.png`  
**Recommended short caption:** *Evidence-gated roadmap from local Method Units and recorded Episodes to candidate Patterns, controlled Relay, transfer, and revalidation.*

**Extended caption.** The six-stage roadmap shows how a local method may be exercised, recorded as an episode, compared against other episodes, evaluated as a candidate pattern, and—only after adequate independent testing—shared with another subject or task. Transfer requires scope matching, provenance, interface compatibility, and local revalidation. The feedback rail represents rollback, revocation, and version updates when evidence changes.

**How to read it.** The evidence gates are **requirements to define and satisfy**, not indicators that a particular pattern has already passed. A successful source-domain result does not license automatic target-domain promotion. Revalidation is part of Relay, not a one-time final stage.

**Interpretation boundaries.** The roadmap does not assert that a collective learning network has been deployed, that all gate criteria are settled, or that transfer yields positive gains. Revocation and negative transfer must remain first-class outcomes.

**Relevant documents:** [DGML-IFL-006](research/DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md), [SPEC-003](specs/SPEC-003-Method-Episode-and-Validation-Contract.md), [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md), [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md), [CASE-001](cases/CASE-001-PRD-ERD-Engineering-Meeting.md), [CASE-003](cases/CASE-003-Investment-Model-Iterative-Falsification.md).

**Evidence needed:** independently replicated source-domain results, declared pattern scope, target-domain matched baselines, provenance checks, negative-transfer detection, and operational rollback tests.

---

## 8. Figure-to-document placement matrix

**Primary** = recommended full-size inclusion; **Support** = useful reference or smaller reproduction; **Optional** = include only when it clarifies a specific claim. The table is editorial guidance, not a claim that every document already embeds the figure.

| Document family | Primary | Support / optional | Editorial purpose |
| --- | --- | --- | --- |
| `README.md` | Fig-001 | Fig-002–006 | Present the whole project, then point to detailed mechanisms |
| `START-HERE.md` | Fig-004 | Fig-001, Fig-005 | Teach the first bounded RIFL exercise and path recording |
| `DGML-IFL-001` | Fig-001 | Fig-006 | Vision, layers, and research boundaries |
| `DGML-IFL-002` | Fig-002 | Fig-005 | Growth, composition, iteration, and complexity control |
| `DGML-IFL-003` | Fig-003 | Fig-004 | Hypothesized LLM–SI bridge and external verification |
| `DGML-IFL-004` | Fig-004 | Fig-002 | Residual-driven question and evidence loop |
| `DGML-IFL-005` | Fig-005 | Fig-006 | Graph/path/episode/pattern semantics |
| `DGML-IFL-006` | Fig-006 | Fig-001 | Incremental engineering and evidence-gated Relay |
| `SPEC-001` | Fig-001 | Fig-002 | Minimal kernel components and boundaries |
| `SPEC-002` | Fig-004 | Fig-003 | Question protocol, evidence admissibility, stopping |
| `SPEC-003` | Fig-005 | Fig-006 | Episode provenance, validation, and promotion |
| `CASE-001` | Fig-004 | Fig-005 | PRD/ERD meeting trace and question selection |
| `CASE-002` | Fig-002 | Fig-005 | Method discovery without assuming pattern superiority |
| `CASE-003` | Fig-004 | Fig-006 | Falsification, time-valid evidence, held-out evaluation |
| `EXT-001` | Fig-002 | Fig-001 | Control-plane and scoring-tree evolution |
| `EXT-002` | Fig-005 | Fig-002 | Growing graph and servo branching |
| `EXT-003` | Fig-006 | Fig-001, Fig-005 | Recursive method learning and collective transfer |
| `EXT-004` | Fig-004 | Fig-003 | Method residuals and autonomous questioning |
| `EXT-005` | Fig-001 | Fig-004, Fig-006 | RISL as an auditable service interface |

---

## 9. Concept-to-figure lookup

| Concept | Most useful figures | Interpretive warning |
| --- | --- | --- |
| Structural Intelligence Framework and layered architecture | Fig-001 | Layering is proposed, not deployed |
| Dynamic/Growing/Compositional/Iterative Method Learning | Fig-002 | Growth is not automatically improvement |
| LLM implicit method competence | Fig-003 | Do not infer hidden model internals from outputs |
| Residual and Localization | Fig-004, Fig-003 | A residual is a scoped, testable mismatch or unresolved gap |
| Autonomous Questioning / AQSI | Fig-004, Fig-003 | Question quality requires discriminating tests |
| Iterative Falsification | Fig-004 | Counterexamples require independent verification |
| Control Plane and Scoring Tree | Fig-002, Fig-001 | A controller cannot solely certify its own progress |
| Method Graph and Servo Branching | Fig-005, Fig-002 | Preserve rejected and suspended branch history |
| Calling Path and Method Episode | Fig-005 | A trace alone lacks full episode context |
| Method Pattern and pattern promotion | Fig-005, Fig-006 | Candidate is not validated |
| Collective Relay and cross-task transfer | Fig-006 | Transfer must be retested under target conditions |
| RISL / Residual Intelligence as a Service | Fig-001, Fig-004 | Service interface is a research design, not an operational claim |

---

## 10. Repository asset contract and reproducibility

### 10.1 Canonical files

```text
figures/
├── Fig-001-DGML-IFL-Grand-Architecture.png
├── Fig-002-Dynamic-Growth-Composition-Iteration.png
├── Fig-003-LLM-SI-Implicit-Explicit-Bridge.png
├── Fig-004-RIFL-Localization-Loop.png
├── Fig-005-Method-Graph-and-Calling-Path.png
└── Fig-006-Method-Learning-Relay-Roadmap.png
```

The six files were prepared as compressed PNG assets for the repository, each below the project's **300 KB per-image target**. The images are visual summaries; Markdown source documents remain authoritative for definitions, scope, test conditions, and caveats. The current illustrations are raster PNGs, not editable source diagrams; if future editable diagram sources are created, version and link them separately without silently replacing the canonical PNGs.

### 10.2 Linking convention

From the repository root:

```markdown
![Fig-004 — RIFL Localization Loop](figures/Fig-004-RIFL-Localization-Loop.png)
```

From a document inside `research/`, `specs/`, `cases/`, or `extensions/`:

```markdown
![Fig-004 — RIFL Localization Loop](../figures/Fig-004-RIFL-Localization-Loop.png)
```

Prefer descriptive alt text, a numbered caption, and a sentence explaining which *claim or contract* the diagram illustrates. Do not use an image as a substitute for a textual definition. In PDFs or presentation exports, verify that labels remain legible at the final displayed size.

### 10.3 Caption and credit convention

Suggested caption format:

> **Figure N. [Title].** Conceptual DGML-IFL research architecture, v0.1.0. Sizhe Tan & GPT-Obot. Illustration of a proposed mechanism; not empirical validation.

Use the project's Apache-2.0 repository attribution for research text and identify any separate image provenance or licensing requirements in the published repository. Do not assert that a third-party publisher has endorsed the diagrams.

### 10.4 Asset-quality checks

Before release, verify that (a) all six exact filenames exist; (b) PNGs decode successfully; (c) each is below 300 KB; (d) all Markdown relative links resolve in the final directory layout; (e) title, numbering, and core terminology agree with the research text; (f) no diagram silently upgrades a hypothesis to an empirical finding; (g) compressed images remain legible; and (h) the ZIP release package contains the same versions as the repository. Record any image correction in `CHANGELOG.md` and update this index if semantics change.

---

## 11. Diagram interpretation and claims discipline

These distinctions are mandatory when citing the figures:

1. **Architecture versus implementation.** Fig-001 and Fig-003 specify conceptual roles; they do not demonstrate running modules or an implemented LLM–SI integration.
2. **Iteration versus improvement.** Fig-002 and Fig-004 depict procedures; only external evaluation can establish whether a new method performs better.
3. **Hypothesis versus evidence.** A question, critique, or model-generated counterexample remains a candidate until its evidence is admissible and independently checked.
4. **Path versus learning.** Fig-005 depicts how to preserve an episode; learning requires an independently tested change in future task performance or a similarly explicit criterion.
5. **Sharing versus transfer.** Fig-006 depicts a possible Relay pipeline; a shared pattern must be validated again for a target domain and its boundary conditions.
6. **Complexity versus capability.** Adding branches, controllers, services, or recursive layers incurs cost and may increase failure surface; simpler baselines remain essential.

The research program favors **Spec-First**, **Conformance Before Runtime**, and **Explicit Leftover**. Diagrams should therefore point to testable contracts and disclose missing validation rather than substitute visual plausibility for evidence.

---

## 12. Figure-specific validation questions

| Figure | Minimum falsifiable question | Example negative result |
| --- | --- | --- |
| Fig-001 | Can a minimal layered implementation preserve scope and evidence provenance across components? | State is lost between modules or responsibilities overlap irreconcilably |
| Fig-002 | Does controlled growth/composition improve held-out outcomes after cost and complexity are counted? | No improvement over fixed methods or simple pruning baselines |
| Fig-003 | Does explicit localization and verification improve reliability beyond an equally budgeted LLM baseline? | Added structure increases latency without reducing unsupported claims |
| Fig-004 | Does RIFL choose more consequential, verifiable questions than open-ended prompting or checklists? | Questions are redundant, unverifiable, or induce premature model changes |
| Fig-005 | Does recording paths and episodes improve reproducibility and later task performance? | Episodes are incomplete or memory adds no measurable transfer benefit |
| Fig-006 | Do validated patterns transfer across tasks without unacceptable negative transfer? | Source gains disappear in target tasks or revocation fails |

A negative result should be retained as an episode and reported, not omitted to preserve an appealing architectural narrative.

---

## 13. Figure governance and change control

- **Stable IDs:** Preserve Fig-001 through Fig-006 across v0.1.0 documentation; do not silently renumber.
- **Semantic changes:** If a module, evidence gate, or directional relationship changes meaning, revise the caption, relevant text, and change log together.
- **Visual-only changes:** Record compression, readability, or color adjustments when they materially affect interpretability; do not claim new research validation.
- **Evidence upgrades:** Only promote claims after the corresponding independent results and test conditions are available in the research/validation records.
- **Relay packages:** Include the source-document version, figure ID, explicit scope, known leftovers, and whether the illustration is conceptual or empirically grounded.

### Known leftovers

1. The six figures are high-level conceptual illustrations; no formal machine-readable graph source is included in v0.1.0.
2. Some arrows compress conditional or reversible transitions into a visually simple flow; textual specifications take precedence.
3. The precise thresholds for evidence gates, pattern promotion, and cross-task transfer remain research questions.
4. Diagram readability must be checked on the actual GitHub and PDF display sizes after repository assembly.
5. Experimental results, implementation benchmarks, and independent reproductions are not included merely by virtue of publishing these images.

---

## 14. Recommended visual reading sequence

For a first reading, start with **Fig-001** to locate the layers; use **Fig-004** to understand one bounded RIFL cycle; study **Fig-005** to distinguish a Method Graph from a recorded Calling Path; return to **Fig-002** for controlled method growth; examine **Fig-003** for the LLM–SI interface; and finish with **Fig-006** for validation and Collective Relay. This sequence deliberately moves from **structure → operation → memory → evolution → integration → transfer**.

For a skeptical review, reverse the emphasis: begin with Fig-006's evidence gates, then test the premises behind Fig-005, Fig-004, and Fig-002 before treating Fig-001 or Fig-003 as plausible implementation plans.

---

## 15. Conclusion

The figure set is intended to make DGML-IFL **navigable, testable, and relay-friendly**. The central methodological commitment remains unchanged: **localize the consequential residual, ask a discriminating question, verify the evidence, preserve the complete discovery path, and transfer only what survives independent testing.** The figures describe a proposed route toward this goal; they do not claim the destination has been reached.

**Document status:** v0.1.0 figure index complete; conceptual research material; validation and implementation remain open.
