# RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning

**An MVP-Oriented Relay Piece for Bottom-Up Method Learning, Transition Retrieval, and Controlled Structural Evolution**

**Status:** Research design / proposed MVP (v0.1.0)  
**Date:** 2026-11-22  
**Authors:** Sizhe Tan & GPT-Obot  
**Parent series:** Method Evolution and Transfer (MET) — Relay Pieces  
**License:** Apache-2.0 (intended repository license; see parent repository)

> **Minimum Viable Structure, Maximum Observable Learning.**

## 1. Purpose and scope

RP-003 converts the third-round method-learning discussion into a **small, falsifiable engineering program**. It examines three connected capabilities:

1. **Question Generation BU:** admit both externally supplied root questions and internally proposed questions, informed by Autonomous Questioning Structural Intelligence (AQSI).
2. **Intelligence Servo BU:** provide on-demand, variable-granularity and variable-perspective search; retrieve, rank, and recommend methods; and eventually learn to improve its own search and governance policies.
3. **Two-Stage Planning:** iteratively produce **TaskGraph/PRD** and **ActionGraph/ERD/Prompt** using LLM synthesis, Servo retrieval, criticism, and validation.

The research also retains three algorithmic candidates: **positive/negative/alternating CCC**, **perspective contour-flooding clustering**, and **State–Operation–State (SOS) transition retrieval** with CEVI-guided, context-bounded comparison.

**This is not a claim of a completed autonomous intelligence system, nor a commitment to implement every proposed capability in the first MVP.** The immediate goal is a minimal executable and observable method-learning path.

---

![Fig-001 — Minimum Architecture](figures/Fig-001-RP003-Minimum-Architecture.png)

**Figure 1. RP-003 Minimum Architecture.** The minimum method-learning architecture connects question intake, adaptive Servo search, two-stage planning, execution, independent validation, and method archiving. Logical BU roles do not imply separate runtime processes. Residual/Gaps ownership remains open for empirical discovery.
  
---

## 2. Research questions

- Can a Servo search policy dynamically adjust **granularity, perspective, and budget** to improve useful retrieval under controlled cost?
- Does retrieval of **state transformations** (not just states or method names) improve candidate-operation selection and cross-task transfer?
- Does an iterative **TaskGraph → ActionGraph** workflow outperform a single-pass planning baseline on feasibility and validation outcomes?
- Which residuals, gaps, and counterexamples emerge naturally during operation, and which responsibilities should remain local or cross-BU?
- Under what conditions should internal observations become new root questions, and how should their value be evaluated?

## 3. Minimal architecture

```text
External Question ─────┐
                       ├──> Root Question / Task Intake
AQSI Candidate Question┘              │
                                      ▼
                           LLM Synthesis + Servo Search
                                      │
                                      ▼
                             TaskGraph / PRD
                                      ⇅
                          ActionGraph / ERD / Prompt
                                      │
                                      ▼
                           Execution / Validation
                                      │
                                      ▼
                          Method Slice / SOS Archive
                                      │
                                      └──> Future Servo Retrieval

Servo is a cross-stage service, not only a terminal pipeline stage.
Residuals/gaps may be observed at any stage; ownership is deliberately open.
```

### Planning loop

**Stage A — TaskGraph/PRD:** initial LLM synthesis → Servo-guided exploration and focus → revised synthesis → repeat until a minimally testable task specification is available. Candidate transitions may be noted, but detailed feasibility work can be deferred.

**Stage B — ActionGraph/ERD/Prompt:** derive candidate operations → search methods and SOS transitions → check preconditions and counterexamples → revise the action design → specify validation, retry/revision/escalation, and feedback. Feasibility findings may require revising the TaskGraph.

The labels **PRD**, **ERD**, and **Prompt** are possible representations; the underlying task/action structures are intended to be usable beyond software engineering.

## 4. Servo: first engineering priority

The first Servo experiment focuses on a bounded search request:

```text
Input: task, current evidence or gap, search budget
Control: perspective, granularity, candidate method/index
Output: ranked candidates, rationale/evidence, cost, unresolved questions
Feedback: accepted/rejected candidates, test outcome, next search decision
```

Search may broaden, narrow, change perspective, or stop. Policies must be compared against fixed-search baselines. **Servo self-evolution** is an important research direction, but unrestricted self-modification is outside the initial MVP. Any future policy update should be tested against independent criteria and support rollback.

## 5. SOS transition intelligence

The basic unit is:

`SOS = (StateA, Operation, StateB)`

A practical research record may additionally retain context/constraints, provenance/evidence, and validation outcome. Both successful and failed transitions are valuable. Proposed retrieval paths include source-state, destination-state, operation, and **transition/delta** indexes.

CEVI-inspired matching should distinguish **structural resemblance**, **precondition compatibility**, **causal transferability**, and **observed validation**. A high similarity score is not permission to execute an operation. Related planning, case-based reasoning, transition-model, and experience-replay literature must be treated as baselines rather than ignored.

## 6. CCC and contour-flooding candidates

- **Positive CCC:** constrain candidates through cross-perspective support/conjugacy.
- **Negative CCC:** localize and exclude regions contradicted by scoped evidence (“trimming the skirt”).
- **Alternating CCC:** iterate support, falsification, and re-localization.
- **Perspective contour-flooding:** vary a threshold over a perspective-specific scalar field and track connected components/mergers as a candidate clustering and localization operation.

These are **research candidates**, not mandatory dependencies of the first end-to-end MVP. Existing watershed, hierarchical clustering, merge-tree, and topological methods are relevant comparators; biological priority claims remain hypotheses.

## 7. MVP experiments and baselines

| Experiment | Minimum comparison | Primary observations |
|---|---|---|
| EX-001 — Minimum Method Learning Loop | One bounded task, end-to-end trace | completion, method record quality, traceability |
| EX-002 — Adaptive Servo Search | adaptive vs fixed granularity/perspective | retrieval utility, cost, iterations, missed candidates |
| EX-003 — SOS Transition Retrieval | state-only / operation-only vs transition-aware retrieval | candidate relevance, transfer success, false-transfer rate |
| EX-004 — Two-Stage Planning | one-pass LLM vs iterative planning with Servo | task coverage, action feasibility, counterexample detection, execution results |

Use a **shared small task family** where possible to reduce dataset and implementation overhead. Report failures and null results. Avoid claiming improvement before controlled tests.

## 8. Repository contents

```text
RP-003-Question-Servo-and-Method-Planning/
├── README.md
├── RP-003-Question-Servo-and-Method-Planning.md
├── extensions/
│   ├── EXT-001-Autonomous-Question-Generation-and-Root-Tasks.md
│   ├── EXT-002-Servo-Self-Evolution-and-Intelligence-Governance.md
│   ├── EXT-003-Positive-Negative-and-Alternating-CCC.md
│   ├── EXT-004-Perspective-Contour-Flooding-Clustering.md
│   └── EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md
├── specs/
│   ├── SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md
│   ├── SPEC-002-Adaptive-Servo-Search.md
│   ├── SPEC-003-Two-Stage-Planning-Loop.md
│   └── SPEC-004-SOS-Transition-Record-and-Retrieval.md
├── examples/
│   ├── EX-001-Minimum-Method-Learning-Loop.md
│   ├── EX-002-Adaptive-Servo-Search-Lab.md
│   ├── EX-003-SOS-Transition-Retrieval-Lab.md
│   └── EX-004-TaskGraph-to-ActionGraph-Planning-Lab.md
├── research/
│   ├── CLAIMS-AND-EVIDENCE.md
│   ├── TESTABLE-HYPOTHESES.md
│   ├── OPEN-RESIDUALS-AND-RELAY.md
│   └── MVP-VALIDATION-ROADMAP.md
└── figures/
    ├── Fig-001-RP003-Minimum-Architecture.png
    ├── Fig-002-Adaptive-Servo-Search.png
    ├── Fig-003-SOS-Transition-Retrieval.png
    └── Fig-004-Two-Stage-Planning-Loop.png
```

**Document status:** This tree is the **planned deliverable structure**. Listed files are not implied to exist until individually produced. The four figures are planned PNGs, targeted below 300 KB each.

## 9. Reading and implementation order

1. Read the [core Relay Piece](RP-003-Question-Servo-and-Method-Planning.md) for motivation, architecture, scope, and claims.
2. Read [SPEC-001](specs/SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md), [SPEC-002](specs/SPEC-002-Adaptive-Servo-Search.md), and [SPEC-003](specs/SPEC-003-Two-Stage-Planning-Loop.md) for minimum contracts.
3. Run [EX-001](examples/EX-001-Minimum-Method-Learning-Loop.md) and [EX-002](examples/EX-002-Adaptive-Servo-Search-Lab.md) first; add SOS retrieval only when a small case corpus is ready.
4. Use [claims/evidence](research/CLAIMS-AND-EVIDENCE.md), [testable hypotheses](research/TESTABLE-HYPOTHESES.md), and [validation roadmap](research/MVP-VALIDATION-ROADMAP.md) to separate hypotheses from demonstrated findings.
5. Review [open residuals](research/OPEN-RESIDUALS-AND-RELAY.md) before introducing new permanent BU responsibilities.

## 10. Explicit leftovers / non-goals

The first MVP **does not require**:

- a fully autonomous ASI-level question generator;
- a centralized Residual/Gaps BU or permanent ownership taxonomy;
- unrestricted Servo self-modification or recursive BU hierarchies;
- all CCC and contour-flooding variants integrated into runtime;
- production-grade distributed execution, broad multi-agent orchestration, or a universal ontology;
- evidence-free claims of novelty, transfer success, or biological plausibility.

Instead, capture observations minimally, for example:

`source → observation/gap → attempted response → outcome → evidence reference`

Let repeated operational evidence determine whether a stronger abstraction is justified.

## 11. Connections and prior Relay Pieces

RP-003 builds on **RP-001** (bottom-up method learning and capability transfer) and **RP-002** (generative method control and engineering), while relating to AQSI, MET, DGML-IFL, CEVI, CDE, and Unaligned AND / CCC. These connections describe **research lineage and candidate interfaces**, not proof of empirical superiority.

## 12. Research integrity and contribution

Distinguish *proposal*, *specification*, *prototype*, *test result*, and *validated claim*. Record baseline definitions, evaluation data, failures, and known limitations. External implementations and prior art should be credited where applicable.

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 (research design)  
**License:** Apache-2.0, subject to the parent repository's LICENSE file.

---

**Guiding boundary:** *We do not assume that the final BU boundaries are already known. The architecture itself is an object of learning.*
