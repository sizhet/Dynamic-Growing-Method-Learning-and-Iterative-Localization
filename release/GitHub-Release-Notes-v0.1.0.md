# DGML-IFL v0.1.0 — Initial Research Release

**Dynamic and Growing Method Learning through Iterative Falsification and Localization**  
**Version:** `v0.1.0`  
**Release date:** 2026-11-19  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Artifact type:** Specification-first research framework, experimental designs, and reproducibility contracts  
**Evidence status:** Research proposal and experimental blueprint; **not** an empirically validated method-learning system

> **Preserve the discovery path. Verify the change. Learn only what transfers.**

## Release overview

DGML-IFL asks a precise question: **Can an intelligent system learn not only a solution, but also better ways to discover, challenge, select, revise, and transfer methods?**

The initial release proposes a **Residual-Driven Iterative Falsification and Localization (RIFL)** loop, explicit **Method Episodes** recording the relevant **Calling Paths**, a dynamically evolving **Growing Method Graph**, and evidence-gated promotion of candidate **Method Patterns** for reuse and **Collective Relay**. It investigates how broad, often implicit LLM problem-solving competence may be complemented by explicit Structural Intelligence (SI) contracts, localization, provenance, validation, and memory.

This release contributes **research definitions, architecture, specifications, worked case designs, figures, testable hypotheses, and validation plans**. It does **not** report a deployed system, benchmark wins, successful method transfer, or confirmed investment/prediction advantages.

## What's included

### 1. Six foundational research papers (`research/`)

| Document | Focus |
|---|---|
| `DGML-IFL-001-Research-Vision-and-Scope.md` | Research question, scope, claims, non-goals, and falsifiability |
| `DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md` | Dynamic growth, composition, iteration, and method learning |
| `DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md` | Proposed bridge between implicit LLM competence and explicit SI methods |
| `DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md` | RIFL process, localization, counterexamples, and evidence |
| `DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md` | Path-sensitive episode memory, extraction, and promotion of patterns |
| `DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md` | Minimal implementation, staged experiments, and independent relay |

### 2. Three specification contracts (`specs/`)

- `SPEC-001-Minimal-Method-Learning-Kernel.md` — minimal objects, interfaces, state transitions, and invariants.
- `SPEC-002-RIFL-Loop-and-Question-Protocol.md` — question selection, residual handling, evidence gates, and stopping criteria.
- `SPEC-003-Method-Episode-and-Validation-Contract.md` — path/episode records, validation status, versioning, and relay eligibility.

The specifications distinguish **conformance** (an implementation follows its contract) from **effectiveness** (it improves performance on appropriately controlled tests).

### 3. Three experimental cases (`cases/`)

**CASE-001 — PRD/ERD engineering meetings.** A structured questioning setting in which a bounded RIFL meeting can uncover ambiguities, conflicting requirements, missing invariants, and testable failure conditions. Proposed evaluation considers defect discovery, question cost, reviewer agreement, and held-out tasks.

**CASE-002 — Patterns Counting method discovery.** A study of how iterative questioning might expose information lost by a coarse Card Counting representation, and when richer patterns genuinely add value. **Critical boundary:** with an ideally shuffled finite deck and known complete remaining-card composition, earlier card order provides no additional information about the next draw. A pattern must be evaluated against sufficient-state baselines and out-of-sample data; apparent improvement may instead reflect recovered composition information, a different decision representation, or sampling noise.

**CASE-003 — Investment-model iterative falsification.** A stress test for locally persuasive reasoning and high-confidence counterexamples. The proposed evaluation requires point-in-time evidence, predeclared model revisions, chronological holdouts, leakage controls, realistic costs, and independent validation. **No trading recommendation or claim of excess returns is made.**

### 4. Five extensions (`extensions/`)

| Extension | Proposed research direction |
|---|---|
| `EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md` | Evidence-gated control and scoring evolution; independent oversight |
| `EXT-002-Growing-Method-Graphs-and-Servo-Branching.md` | Branch, compose, prune, rollback, and consolidate method structures |
| `EXT-003-Recursive-Method-Learning-and-Collective-Relay.md` | Multi-scale recursive methods, delegated contracts, and collective reuse |
| `EXT-004-Method-Residuals-and-Autonomous-Questioning.md` | Detect residuals in methods themselves; learn consequential question selection |
| `EXT-005-Residual-Intelligence-as-a-Service.md` | Proposed Residual Intelligence Service Layer (RISL), not a deployed service |

### 5. Six conceptual figures (`figures/`)

1. `Fig-001-DGML-IFL-Grand-Architecture.png`
2. `Fig-002-Dynamic-Growth-Composition-Iteration.png`
3. `Fig-003-LLM-SI-Implicit-Explicit-Bridge.png`
4. `Fig-004-RIFL-Localization-Loop.png`
5. `Fig-005-Method-Graph-and-Calling-Path.png`
6. `Fig-006-Method-Learning-Relay-Roadmap.png`

The figures illustrate **proposed structures and flows**, not completed implementations. The PNG assets are optimized to remain below **300 KB each** for convenient repository use.

### 6. Navigation, validation, and research governance

- `README.md`, `START-HERE.md`, `CONTENTS.md`, `GLOSSARY.md`, `FIGURE-INDEX.md`
- `FUTURE-DIRECTIONS.md`, `OPEN-QUESTIONS.md`, `TESTABLE-HYPOTHESES.md`
- `VALIDATION-ROADMAP.md`, `CLAIMS-AND-EVIDENCE.md`
- `BASELINES-AND-RELATED-WORK.md`, `STRUCTURAL-CLAIMS-REGISTRY.md`
- `CHANGELOG.md`, `CITATION.cff`, `.zenodo.json`

The research-governance set records **22 testable hypotheses**, **54 open questions**, and **28 registered research claims** as research organization artifacts, **not** 22 validated results or 28 proven findings. Claim status and validation evidence must be checked before citation.

## Core conceptual contribution

### RIFL: a bounded, evidence-aware loop

```text
Scope and current method/state
             |
             v
      Detect a residual
             |
             v
      Localize the gap
             |
             v
  Propose a consequential question
             |
             v
    Seek independent evidence
             |
             v
  Challenge / falsify the hypothesis
             |
             v
  Decide: retain, revise, branch,
      suspend, or terminate
             |
             v
  Record the Method Episode and
    its relevant Calling Paths
             |
             +----> Next bounded iteration
```

A **candidate counterexample** generated by an LLM is not automatically a **verified counterexample**. A method edit is not automatically a performance gain. A recorded path is not automatically a learned, transferable method.

### Four distinct research objects

| Object | Meaning | What it does **not** prove |
|---|---|---|
| **Method Graph** | Available method units and their structural relationships | That all branches were executed or useful |
| **Calling Path** | An actual sequence of method calls, questions, branches, and decisions | That the path generalizes |
| **Method Episode** | A bounded, versioned record of context, path, evidence, and outcome | That its proposed lesson is validated |
| **Method Pattern** | A candidate reusable abstraction extracted from episodes | That independent transfer succeeds |

The release's central empirical conjecture is that **path-aware memory may improve future method selection beyond answer-only memory under comparable budgets**. That conjecture is deliberately left open to falsification.

## Suggested starting points

**For new readers:** `README.md` → `START-HERE.md` → `DGML-IFL-001` → `DGML-IFL-004` → `CASE-001`.

**For implementers:** `SPEC-001` → `SPEC-002` → `SPEC-003` → `DGML-IFL-006` → `VALIDATION-ROADMAP.md`.

**For reviewers and independent replication:** `TESTABLE-HYPOTHESES.md` → `BASELINES-AND-RELATED-WORK.md` → `CLAIMS-AND-EVIDENCE.md` → `STRUCTURAL-CLAIMS-REGISTRY.md` → the relevant CASE.

**For collective method transfer:** `DGML-IFL-005` → `EXT-002` → `EXT-003` → `EXT-005`.

See `CONTENTS.md` for the complete cross-document map and `FIGURE-INDEX.md` for figure-to-document references.

## Validation priorities after v0.1.0

The following are **planned tests**, not reported findings:

| Priority | Experiment | Key comparison | What would weaken the claim? |
|---|---|---|---|
| P0 | Consequential question selection in PRD/ERD | RIFL vs. unstructured LLM and fixed checklist at comparable cost | No reliable improvement in independently scored defect discovery |
| P0 | Calling Path Memory ablation | Path-aware vs. answer-only and capacity-matched compressed memory | No held-out gain once storage, tokens, and review cost are controlled |
| P0 | Patterns Counting sufficiency | Pattern features vs. exact-composition and coarse-count baselines | No conditional information or decision benefit after state sufficiency controls |
| P1 | Dynamic control and graph edits | Fixed controller vs. evidence-gated evolution | Added complexity without stable out-of-sample benefit |
| P2 | Cross-task method transfer | Validated pattern vs. task-local learning and retrieval baselines | No reproducible improvement in a genuinely different task |
| P3 | RISL integration | Service-enabled workflow vs. matched embedded RIFL logic | Integration cost or governance risk exceeds measured benefit |

All studies should predeclare outcomes, track data/provenance, control leakage and selection bias, preserve negative results, and publish sufficient details for independent reproduction.

## Explicit limitations and non-claims

- **No implementation claim.** This is a specification-first research release; complete working RIFL, GMG, or RISL software is not asserted.
- **No demonstrated general method learning.** Learning is a hypothesis to be tested by performance on future, held-out tasks, not inferred from documentation or graph growth.
- **No demonstrated LLM internals.** The implicit–explicit bridge is a functional research hypothesis, not a claim about the hidden internal representations of a particular model.
- **No validated predictive edge in card patterns.** Ideal-shuffle sufficient-state constraints apply; any additional signal requires a defensible model and evidence.
- **No investment-performance claim.** Historical backtests and hypothetical reasoning are insufficient without leakage-free, cost-aware, independently validated evaluation.
- **No autonomous self-certification.** Control-plane modifications, scoring changes, and promoted Method Patterns require evidence gates and independent oversight.
- **No universal transfer claim.** Collective Relay must carry provenance, scope, negative cases, and revocation/versioning mechanisms.

These boundaries follow the project's **Spec-First / Conformance Before Runtime / Explicit Leftover** research discipline.

## Research interfaces and related SI work

DGML-IFL proposes interfaces—not proven integrations—with the broader Structural Intelligence research program: **SIF** for structural organization and localization, **AQSI** for autonomous questioning, **CDE** for constrained structural evolution, **OCSRE** for object-centric reasoning and evolution, **UIERU** for evolution/relay, and related evidence/scoring/control structures. Such connections should be assessed at the contract and experiment level rather than assumed from terminology alone.

## Reproducibility and contributions

Researchers are invited to:

1. Implement the **minimal kernel** from `SPEC-001` and demonstrate conformance to `SPEC-002` and `SPEC-003`.
2. Reproduce at least one CASE with explicit baselines, held-out evaluation, and resource accounting.
3. Submit **negative results**, counterexamples, boundary conditions, or simpler alternative explanations.
4. Share a versioned **Method Episode** with source provenance and a clearly identified verification state.
5. Propose a **Method Pattern** only with a stated applicability domain and independent validation plan.

Useful reports should specify: research question, task distribution, model/tool versions, data provenance, compute/token/human budgets, baseline configuration, preregistered metrics, uncertainty, failures, and evidence supporting each conclusion. No unverified result should be silently upgraded to a validated claim.

## Citation, licensing, and DOI

**Authors:** Sizhe Tan & GPT-Obot  
**Title:** *DGML-IFL: Dynamic and Growing Method Learning through Iterative Falsification and Localization*  
**Version:** v0.1.0 (2026-11-19)  
**License:** Apache-2.0

Use the repository-root `CITATION.cff` for citation metadata and `.zenodo.json` for archive metadata. **No DOI is claimed in these notes**; add a verified DOI only after the corresponding archived release is published. Before tagging, check that the release tag, authors, title, date, archive record, and root metadata agree.

## Release readiness checklist

- [ ] Verify all referenced files are committed under the intended `research/`, `specs/`, `cases/`, `extensions/`, and `figures/` paths.
- [ ] Verify links from `README.md`, `CONTENTS.md`, and `FIGURE-INDEX.md` resolve on GitHub.
- [ ] Confirm all six PNGs display correctly and are each under 300 KB.
- [ ] Check `CITATION.cff`, `.zenodo.json`, and these notes for title, author, version, date, and license consistency.
- [ ] Confirm the repository has an actual `LICENSE` file containing Apache-2.0 terms; metadata alone does not create the license file.
- [ ] Check that research claims are not described as experimental results.
- [ ] Resolve or explicitly document outstanding release blockers and placeholder references.
- [ ] Create the `v0.1.0` GitHub tag and release, then verify the Zenodo archive and DOI if DOI minting is enabled.

## Looking ahead

The next milestone is not a larger diagram or a more elaborate method taxonomy. It is a **small, reproducible test** of whether **RIFL plus Calling Path Memory** makes a measurable difference to the selection of methods on future problems. Subsequent work on growing graphs, recursive method learning, and RISL should be justified by that evidence.

---

**DGML-IFL v0.1.0 is an invitation to test a method-learning hypothesis, including its failure conditions—not a claim that the hypothesis has already been confirmed.**
