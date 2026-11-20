# RP-001 — Bottom-Up Method Learning and Capability Transfer

**Parent research:** Dynamic-Growing-Method-Learning-and-Iterative-Localization (DGML-IFL)  
**Type:** Research Delta / Relay Piece (not a separate DOI)  
**Version:** 0.1.0 · **Date:** 2026-11-20  
**Authors:** Sizhe Tan & GPT-Obot · **License:** Apache-2.0  
**Research status:** Exploratory. The CCC walkthrough is a conceptual engineering demonstration, **not** an executed or independently validated experiment.

## Why this Relay Piece exists

RP-001 preserves a focused, bottom-up research increment to DGML-IFL without rewriting the parent research baseline. It connects a **six-Brain-Unit engineering loop** to a worked example of evolving a global CCC computation toward a multi-center design; then extends the discussion to **pre-execution confidence**, **capability extension and directional tension**, **low-cost probing**, **method-and-path learning**, and the transformation of disciplinary know-how into **callable intelligence**.

Its organizing distinction is:

> **Problem solved ≠ method learned.** A successful execution is evidence about one task; reusable method learning requires explicit applicability conditions, reproducible validation, a versioned method or calling path, and transfer assessment.

The central research question is how an intelligent system can **localize a gap, retrieve or generate candidate methods, test them at proportionate cost, validate results, and accumulate transferable method knowledge**.

## Start here

1. **[RP-001 main paper](RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer.md)** — argument, architectural proposal, limitations, and research agenda.
2. **[EX-001 — Six-Brain-Unit Method-Learning Loop](examples/EX-001-Six-Brain-Unit-Method-Learning-Loop.md)** — functional contracts, problem-solving versus method-learning loops, and learning records.
3. **[EX-002 — Global-to-Multi-Center CCC](examples/EX-002-Global-to-Multi-Center-CCC.md)** — a conceptual example of gap localization and method-structure evolution.
4. **[EX-003 — Pre-Confidence and Low-Cost Probing](examples/EX-003-Pre-Confidence-and-Low-Cost-Probing.md)** — capability boundaries, tension, calibration, and staged evidence acquisition.
5. **[Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md)** — what is proposed, inferred, and still unverified.
6. **[Testable Hypotheses](research/TESTABLE-HYPOTHESES.md)** — falsifiable predictions, baselines, and experiment plans.
7. **[Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md)** — unresolved questions, interfaces, and next research handoffs.

## Research deltas

| ID | Research increment | Main entry |
|---|---|---|
| D1 | Six Brain Units: method retrieval, object expression, solution design, execution, validation, learning update | EX-001 |
| D2 | CCC: structural gap from a single global result to a candidate multi-center pipeline | EX-002 |
| D3 | Nested problem-solving and method-learning loops | EX-001 |
| D4 | Capability extension, applicability boundary, and directional transfer tension | EX-003 |
| D5 | Pre-execution confidence updated by low-cost probes and evidence | EX-003 |
| D6 | Method-and-Path Intelligence: learning reusable conditional execution paths | Main paper; EX-001 |
| D7 | OR, management science, and other per-node methods as callable, composable intelligence | Main paper |

## Figures

The following images are **conceptual illustrations**, not experiment outputs. Their terminology and abbreviations should be checked against the parent DGML-IFL and related DOI definitions before publication; the written research documents are authoritative where labels differ.

| Figure | File | Intended use |
|---|---|---|
| Fig-001 | [Six-Brain-Unit Learning Loop](figures/Fig-001-Six-Brain-Unit-Learning-Loop.png) | Six functional units and feedback loops |
| Fig-002 | [CCC Method Structural Evolution](figures/Fig-002-CCC-Method-Structural-Evolution.png) | Candidate-generation and validation pipeline |
| Fig-003 | [Capability Tension and Probing](figures/Fig-003-Capability-Tension-and-Probing.png) | Experience, boundary learning, probes, transfer |
| Fig-004 | [Node–Path–System Intelligence](figures/Fig-004-Node-Path-System-Intelligence.png) | Cross-research interfaces and Relay opportunities |

**Terminology caution:** CCC is used as a working problem label in this Relay Piece, without asserting a complete mathematical definition. Do not infer a new expansion of CCC from a figure. Likewise, the canonical names of CDE, OCSRE, UTN, UIERU, and AQSI are defined in their own parent research repositories, not by diagram shorthand.

## Repository layout

```text
RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer/
├── README.md
├── RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer.md
├── examples/
│   ├── EX-001-Six-Brain-Unit-Method-Learning-Loop.md
│   ├── EX-002-Global-to-Multi-Center-CCC.md
│   └── EX-003-Pre-Confidence-and-Low-Cost-Probing.md
├── research/
│   ├── CLAIMS-AND-EVIDENCE.md
│   ├── TESTABLE-HYPOTHESES.md
│   └── OPEN-RESIDUALS-AND-RELAY.md
└── figures/
    ├── Fig-001-Six-Brain-Unit-Learning-Loop.png
    ├── Fig-002-CCC-Method-Structural-Evolution.png
    ├── Fig-003-Capability-Tension-and-Probing.png
    └── Fig-004-Node-Path-System-Intelligence.png
```

## Evidence and validation policy

- **Conceptual design is not experimental validation.** No CCC implementation, performance gain, calibration accuracy, or cross-domain transfer result is claimed here.
- **Pre-confidence scores are not automatically probabilities.** Interpret a score probabilistically only after empirical calibration and with uncertainty reported separately.
- **A new method must preserve its contracts.** Verify the task specification, missing-data handling, assumptions, independent baselines, and validator integrity.
- **Record failures and rejected paths.** Negative results can inform future localization, method selection, and capability boundaries.
- **Transfer requires new tasks.** Evaluate reuse on held-out problems and compare against no-memory, case-memory, and method/path-memory baselines.

The proposed experiments and open questions are maintained in the linked `research/` documents; they are plans, not reported findings.

## Relationship to the parent research and Relay

This piece is an **append-only research increment** under DGML-IFL. It explores interfaces with SIF, CDE, OCSRE, UTN, UIERU, AQSI, and related SI work, without claiming that those interfaces have already been implemented or validated. Future Relay Pieces may add experimental evidence, refine the capability-tension model, or supersede individual claims. Preserve claim IDs and link corrections rather than silently rewriting historical findings.

A future code/data/experiments directory should be created **only when actual implementations or experimental artifacts exist**. RP-001 does not require its own DOI metadata, citation file, or release package; citation and licensing policy follow the parent repository unless stated otherwise.

## Suggested first implementation

Start with a minimal two-method registry (`Global-CCC` and `Metric-Clustering`), a structured problem description, a three-candidate comparison (parameter adjustment, method composition, new algorithm), low-cost probes, independent validation, and a versioned method/path record. Repeat on held-out datasets to test whether learned method knowledge improves transfer rather than merely solving the original example.

---

**Research principle:** Preserve the baseline; publish the Delta; expose uncertainty; validate before promoting a candidate method; make the next Relay easier.
