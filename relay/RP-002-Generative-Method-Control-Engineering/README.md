# RP-002 — Generative Method Control Engineering

**Subtitle:** Grammar-Constrained Method Generation, On-Demand Localization, Bounded Local Autonomy, and AI Coding Governance Relay

**Status:** Research design / proposed mechanisms (not yet experimentally validated)  
**Date:** 2026-11-21  
**Series:** Method Learning Relay Pieces  
**Predecessor:** RP-001 — Bottom-Up Method Learning and Capability Transfer  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0 (subject to the parent repository's license)

## 1. Purpose

RP-002 records a focused research delta: moving from a broad bottom-up method-learning architecture toward **implementable control engineering for generative method design**. It identifies two tightly coupled functional centers—**Method Servo** (retrieval, applicability assessment, adaptation, and abstention) and **Generative Solution Brain Unit** (constrained method transformation, synthesis, and plan compilation)—while retaining the larger multi-Brain-Unit architecture of RP-001.

The central proposition is that method learning should not be equated with producing a plausible new plan. A genuine method-learning increment requires **generation, evidence-based validation, retention, and transfer**, with explicit uncertainty and failure records.

## 2. Research Thesis

A practical method-learning system can reduce open-ended search and unnecessary root-level coordination by combining:

1. **Grammar-constrained generation:** prioritize a small family of method transformations.
2. **Residual-driven localization:** direct search toward specific unresolved gaps rather than arbitrary novelty.
3. **Method Servo:** reuse, adapt, combine, explore, or abstain based on applicability evidence.
4. **On-demand attribute indexing:** navigate from known attributes toward unknown or uncertain attributes using local, dynamically constructed indexes and probes.
5. **Asynchronous exploratory threads:** keep autonomous questioning, counterexamples, and distant analogies available without making them mandatory stages of the main workflow.
6. **Confidence-governed control:** allocate probing, search, execution, and escalation budgets according to uncertainty, expected information value, risk, reversibility, and cost.
7. **Bounded local autonomy:** resolve local unknowns locally when possible; escalate to the root only for authority, scope, budget, or cross-unit coordination limits.
8. **AI Coding governance mirror:** reuse a shared method-control kernel in software planning, code generation, validation, and evidence retention, with separate execution-safety controls.

These are **testable engineering hypotheses**, not claims of demonstrated performance.

## 3. Four Default Method-Generation Forms

The initial generation grammar is intentionally small:

| Form | Notation | Intended semantics |
| --- | --- | --- |
| Extension | `M + Δ` | Local modification while preserving the core method contract |
| Composition | `M1 + M2 + Δ` | Combine complementary methods with explicit interface and conflict resolution |
| Evolution / branching | `M → M+ + Δ` | Revise structure, control logic, or applicability boundaries; create a traceable variant |
| Controlled compound | Bounded combinations of the above | Multi-step synthesis under depth, width, and budget constraints |

`Δ` is a proposed change, **not automatically a validated improvement**. Method combinations must specify interfaces, preconditions, and verification criteria. The grammar is a **default search bias**, not a closed ontology: persistent residuals may trigger bounded, grammar-external exploration.

## 4. Reference Control Architecture

```text
Problem / Context / Constraints / Residuals
                    |
             Local Control Plane
                    |
       +------------+-------------+
       |                          |
  Method Servo             Generative Solution BU
  - method lookup          - grammar selection
  - applicability          - localization / granularity
  - structural transfer    - method + delta generation
  - adapt / abstain        - plan / ERD / prompt compilation
       |                          |
       +------------+-------------+
                    |
       Confidence / Cost / Risk Arbitration
                    |
          Low-Cost Probes & Validation
                    |
        Evidence / Residual / Method Registry
                    |
          Retention / Transfer / Relay

Side channel: asynchronous question / counterexample / analogy agents
  -> evidence-gated proposals; no uncontrolled mainline mutation

Escalation to Root: authority, budget, scope, or coordination limits
```

The two highlighted Brain Units are **control priorities**, not a replacement for RP-001's broader six-unit architecture. Validation and consolidation remain indispensable.

## 5. On-Demand Attribute Localization

For a multi-attribute object, let `K` be observed attributes and `U` be unknown or uncertain attributes. A local service may generate an index or probe from `K`, narrow candidate interpretations for `U`, and update the evidence state:

```text
Known attributes -> on-demand index -> candidate set
                 -> low-cost probe -> updated evidence
                 -> resolved / uncertain / unidentifiable
```

**Local unknown does not imply mandatory root escalation.** However, known attributes do not guarantee that every unknown is identifiable. The system must preserve unresolved uncertainty, stop within budget, and escalate only when a stated control boundary is reached.

## 6. Mainline, Local Search, and Exploratory Side Channels

| Lane | Trigger | Goal | Boundary |
| --- | --- | --- | --- |
| Grammar-constrained mainline | Active task and residual | Generate and validate focused candidates | Search depth, branch width, budget |
| On-demand local search | Missing or ambiguous attributes | Resolve local uncertainty | Identifiability, probe cost, scope |
| Asynchronous exploratory threads | Opportunity, contradiction, or allocated exploration budget | Discover counterexamples, new questions, remote analogies | Time/resource budget, evidence gate |

Exploratory threads may operate independently of the current residual, but their findings are proposals—not authorization to change the active plan or method registry.

## 7. Pre-Confidence and Per-Node Governance

Pre-confidence is not a universal pass/fail threshold. The control plane should consider estimated success probability, calibration uncertainty, information gain, failure impact, action reversibility, cost, and permission level. A low-confidence **sandbox probe** may be rational even when a low-confidence **production action** is unacceptable.

Per-node state should include method/version, evidence provenance, residual, uncertainty, resource budget, parent/child dependencies, and stop/escalation conditions. Shared evidence must not be double-counted across branches. Safety-critical constraints remain hard gates rather than quantities offset by expected reward.

## 8. AI Coding Governance Mirror

AI Coding offers an executable, testable laboratory for method-learning control. A shared kernel can support:

- Requirements and defect localization;
- Method, design-pattern, API, and tool retrieval;
- Architecture and implementation-plan generation;
- PRD/ERD/prompt and Calling Graph compilation;
- Sandbox tests, conformance checks, rollback, and explicit leftovers;
- Reusable method updates from validated execution evidence.

**Learning mode** prioritizes candidate discovery and method improvement. **Governance mode** prioritizes delivery, permissions, auditability, and safe execution. They may share control primitives but must not share unrestricted execution authority.

## 9. Planned Repository Contents

The following documents are **planned**; their presence should not be inferred from this README alone.

### Core

- `RP-002-From-Method-Learning-to-Generative-Control-Engineering.md` — full argument, architecture, limitations, and relay agenda.

### Extensions (`extensions/`)

- `EXT-001-Grammar-Constrained-Method-Generation.md`
- `EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md`
- `EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md`
- `EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md`

### Specifications (`specs/`)

- `SPEC-004-Method-Generation-Grammar-and-Search-Control.md`
- `SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md`
- `SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md`

### Examples (`examples/`)

- `EX-004-Grammar-Constrained-Method-Generation.md`
- `EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md`
- `EX-006-AI-Coding-Governance-Mirror-Lab.md`

### Research (`research/`)

- `CLAIMS-AND-EVIDENCE.md`
- `TESTABLE-HYPOTHESES.md`
- `OPEN-RESIDUALS-AND-RELAY.md`

### Figures (`figures/`)

- `Fig-001-Dual-BU-Control-Architecture.png`
- `Fig-002-Grammar-Constrained-Generation.png`
- `Fig-003-On-Demand-Attribute-Localization.png`
- `Fig-004-Local-Autonomy-and-Coding-Mirror.png`

Figure assets should be optimized for repository use (target **under 300 KB per image**).

## 10. Testable Hypotheses

| ID | Hypothesis | Indicative comparison |
| --- | --- | --- |
| GC-001 | Default grammar reduces effective search cost without unacceptable loss of solution quality | Unconstrained vs grammar-constrained search at matched budget |
| GC-002 | Known-attribute-anchored indexes improve local resolution efficiency | Static retrieval vs on-demand indexing, with abstention tracked |
| GC-003 | Budgeted side-channel exploration improves useful counterexample/transfer discovery | Mainline-only vs mainline plus side threads |
| GC-004 | Bounded local autonomy reduces root workload and coordination latency | Root-centric vs delegated control, with error and safety rates |
| GC-005 | A shared method-control kernel improves coding governance outcomes | LLM-only vs fixed workflow vs LLM+SI vs learning-enabled control |

All comparisons should track task success, compute/token cost, validation effort, failure severity, method reuse, transfer, and longitudinal improvement. Distinguish the gains from additional search budget from gains attributable to structural control.

## 11. Open Residuals and Falsification Targets

1. **Grammar bias:** When does a small default grammar exclude genuinely better methods?
2. **Index validity:** When do known attributes fail to identify the unknown, or induce spurious transfer?
3. **Local autonomy:** What are the minimal sufficient conditions for escalation, and how can local loops be bounded?
4. **Confidence calibration:** How should pre-confidence and uncertainty be measured before method novelty has empirical history?
5. **Method contamination:** How are unvalidated, obsolete, conflicting, and duplicate methods quarantined or deprecated?
6. **Causal attribution:** How can experiments distinguish actual method learning from more compute, better prompts, or benchmark leakage?
7. **Coding mirror limits:** Which controls transfer across learning and production governance, and which require separate safety contracts?

Negative results and failed transfer attempts are first-class relay evidence.

## 12. Implementation Sequence

1. Define the **Method Object / applicability / evidence / residual** contract and Method Servo abstention behavior.
2. Implement the four-form generation grammar with bounded search depth and explicit candidate provenance.
3. Add on-demand attribute indexing and low-cost local probes.
4. Introduce per-node confidence, budget, stop, and escalation controls.
5. Add optional asynchronous exploratory agents behind an evidence gate.
6. Run reproducible AI Coding governance comparisons.
7. Consolidate validated method deltas into a versioned registry; retain failures and unresolved residuals.

Use **spec-first, conformance-before-runtime, explicit-leftover** practices throughout.

## 13. Relationship to the Research Lineage

RP-002 extends RP-001's bottom-up method-learning loop and multi-center CCC. It also draws research concepts from Structural Intelligence Framework (SIF), CDE, AQSI, DGML-IFL, object-centric reasoning, Task/Action Calling Graphs, and Gaps Bridging. These are **conceptual research relationships**, not claims that all referenced implementations are integrated or validated.

The organizational pattern—an independent Relay Piece directory containing a core paper, extensions, specifications, examples, research evidence, and figures—is the **Relay Piece Modular Paradigm (RP-MP)**. It supports incremental research without rewriting earlier relay history and permits validated pieces to be integrated or promoted to a standalone research release.

## 14. Suggested Reading Order

1. This `README.md` for scope and navigation.
2. Core RP-002 paper for the argument and control architecture.
3. `EXT-001` and `EXT-002` for the primary engineering mechanisms.
4. `SPEC-004` and `SPEC-005` for implementable contracts.
5. `EXT-003`, `SPEC-006`, and the examples for distributed control and validation.
6. `EXT-004` and `EX-006` for AI Coding governance transfer.
7. Research files for claims, counterexamples, open residuals, and next relays.

## 15. Citation and Contribution

**Suggested descriptive citation:** Tan, Sizhe, and GPT-Obot (2026). *RP-002: Generative Method Control Engineering — Grammar-Constrained Method Generation, On-Demand Localization, and Bounded Local Autonomy*. Method Learning Relay Pieces, research design draft.

This README is a roadmap for proposed work. It does not assert implementation, benchmarking, peer review, or independent empirical validation. Contributions should identify the affected method contract, evidence, residual, and relay destination.

---

**Core principle:** *Constrain the mainline, localize unknowns on demand, explore asynchronously, and escalate only when control boundaries require it.*
