# Changelog — DGML-IFL

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Document version:** 0.1.0  
**Last updated:** 2026-11-19  
**Status:** Research Relay Piece; draft repository assembly, **not an empirically validated implementation**

This changelog records **research-artifact development**, not measured software performance. The `v0.1.0` entry describes the proposed initial research release contents; a GitHub Release, DOI, or independent validation should not be inferred from this document.

## [Unreleased]

### Planned before public release

- Complete and cross-check `CITATION.cff`, `.zenodo.json`, GitHub release notes, ResearchGate description, and the ResearchGate overview PDF.
- Verify all relative links, file paths, figure references, author credits, license files, and research-status notices in the assembled repository.
- Reconcile numerical inventories, hypothesis IDs, structural-claim IDs, evidence-gate terminology, and baseline identifiers across documents.
- Check that figure captions accurately describe the PNGs and that each figure meets the repository's image-size target of less than 300 KB.
- Confirm that cited related work is bibliographically accurate and that the survey does not claim to be exhaustive.
- Run a pre-release consistency review; record any unresolved issues as explicit leftovers rather than implying completion.

### Experimental work not yet established

- A runnable, conformant minimal Method Learning Kernel and RIFL implementation.
- Preregistered evaluations with matched token, compute, information-access, and human-review budgets.
- Independent evidence of benefit from Calling Path Memory beyond answer-only or equally sized compressed memory.
- Evidence that dynamically growing Method Graphs outperform simpler fixed alternatives on held-out tasks.
- Replicated cross-task transfer, Collective Relay benefits, or operational RISL service performance.

## [0.1.0] — 2026-11-19 (initial research-artifact draft)

### Added — Incremental Research Relay Pieces

The initial v0.1.0 public release includes the original DGML-IFL research baseline dated 2026-11-19 and four subsequent research increments:

- **2026-11-20 — RP-001:** Bottom-Up Method Learning and Capability Transfer. Six-Brain-Unit architecture, multi-center CCC exploration, pre-confidence, and low-cost probing.
- **2026-11-21 — RP-002:** Generative Method Control Engineering. Grammar-constrained method generation, Method Servo, on-demand attribute localization, and bounded local autonomy.
- **2026-11-22 — RP-003:** Question Generation, Intelligence Servo, and Two-Stage Method Planning. MVP-oriented interfaces, adaptive search, SOS transition retrieval, and TaskGraph–ActionGraph planning.
- **2026-11-27 — RP-004:** Calling Path Intelligence, Granularity Relay, and Open Method Evolution. Method proposal unit families, LLM-first and IFL-following organization, reversible path–node packaging, and deterministic reference experiments.

These Relay Pieces extend the research baseline without retroactively replacing its original claims.

The release includes limited deterministic implementation evidence. Integrated autonomous method learning, comparative LLM advantages, and persistent cross-task learning gains remain open validation objectives.

### Added — research foundations (`research/`)

- `DGML-IFL-001-Research-Vision-and-Scope.md` — motivation, research questions, scope, and limits of claims.
- `DGML-IFL-002-Dynamic-Growing-Compositional-Method-Learning.md` — dynamic, growing, compositional, and iterative method-learning concepts.
- `DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md` — a proposed bridge between implicit LLM capabilities and explicit, auditable SI methods.
- `DGML-IFL-004-Residual-Driven-Falsification-and-Localization.md` — RIFL as a bounded evidence-driven method-discovery cycle.
- `DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md` — Method Units, Calling Paths, Method Episodes, memory, and candidate Method Patterns.
- `DGML-IFL-006-Lightweight-Engineering-and-Relay-Roadmap.md` — phased, resource-conscious implementation and research handoff.

### Added — specifications (`specs/`)

- `SPEC-001-Minimal-Method-Learning-Kernel.md` — minimal state and operations for a method-learning kernel.
- `SPEC-002-RIFL-Loop-and-Question-Protocol.md` — question selection, falsification, evidence, decision, and stop/rollback contracts.
- `SPEC-003-Method-Episode-and-Validation-Contract.md` — auditable episode records and validation requirements.

### Added — case studies (`cases/`)

- `CASE-001-PRD-ERD-Engineering-Meeting.md` — critical-question discovery and requirements/design review.
- `CASE-002-Pattern-Counting-Method-Discovery.md` — representation sufficiency and the transition from Card Counting questions to proposed Pattern Counting hypotheses.
- `CASE-003-Investment-Model-Iterative-Falsification.md` — time-valid evidence, model critique, and strict out-of-sample validation.

These are **case designs and proposed experiments**, not reported demonstrations of real-world effectiveness. In particular, historical sequence patterns do not add next-card predictive information beyond full remaining-deck composition under ideal uniformly random dealing; investment case studies do not establish trading alpha.

### Added — research extensions (`extensions/`)

- `EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md` — governed evolution of controllers and scoring structures.
- `EXT-002-Growing-Method-Graphs-and-Servo-Branching.md` — branching, composition, consolidation, pruning, and rollback.
- `EXT-003-Recursive-Method-Learning-and-Collective-Relay.md` — nested method learning and evidence-bounded sharing.
- `EXT-004-Method-Residuals-and-Autonomous-Questioning.md` — meta-residuals and learning which question to ask next.
- `EXT-005-Residual-Intelligence-as-a-Service.md` — proposed Residual Intelligence Service Layer (RISL) interfaces and governance.

### Added — conceptual figures (`figures/`)

- `Fig-001-DGML-IFL-Grand-Architecture.png`
- `Fig-002-Dynamic-Growth-Composition-Iteration.png`
- `Fig-003-LLM-SI-Implicit-Explicit-Bridge.png`
- `Fig-004-RIFL-Localization-Loop.png`
- `Fig-005-Method-Graph-and-Calling-Path.png`
- `Fig-006-Method-Learning-Relay-Roadmap.png`

Figures are explanatory architecture illustrations, **not proof of implementation or validation**.

### Added — repository navigation and research governance

- `README.md` — project overview and repository orientation.
- `START-HERE.md` — entry routes and minimal experimental starting points.
- `CONTENTS.md` — document and topic index.
- `GLOSSARY.md` — shared terminology and semantic boundaries.
- `FIGURE-INDEX.md` — figures, captions, and document cross-references.
- `FUTURE-DIRECTIONS.md` — prioritized research opportunities.
- `OPEN-QUESTIONS.md` — open questions and failure-oriented research directions.
- `TESTABLE-HYPOTHESES.md` — proposed falsifiable hypotheses.
- `VALIDATION-ROADMAP.md` — phased experiments, gates, and acceptance criteria.
- `CLAIMS-AND-EVIDENCE.md` — evidence obligations and claim-status discipline.
- `BASELINES-AND-RELATED-WORK.md` — comparison families, ablations, and related-work positioning.
- `STRUCTURAL-CLAIMS-REGISTRY.md` — structural claims, dependencies, and challenge/revision controls.
- `CHANGELOG.md` — this research-artifact history.

### Established conceptual distinctions

- **Graph ≠ Path ≠ Episode ≠ Validated Pattern ≠ Successful Relay.** A stored trace alone is not evidence of method learning.
- **Candidate counterexample ≠ independently verified evidence.** Generated critique must be checked against an appropriate evidence source.
- **Conformance ≠ effectiveness.** Passing a specification does not prove a measurable benefit on unseen tasks.
- **Growth ≠ improvement.** Additional nodes, branches, prompts, and computation must be justified against simpler baselines.
- **Local improvement ≠ transferable learning.** Method transfer needs new-task evaluation and scope limits.
- **Self-evaluation ≠ independent validation.** Controllers may evolve but must not be the sole judges of their own success.

### Research governance and safeguards

- Adopted **Spec-First**, **Conformance Before Runtime**, and **Explicit Leftover** as guiding publication and engineering principles.
- Required preservation of failed hypotheses, rejected branches, rollback history, evidence provenance, and scope constraints when feasible.
- Specified comparison against fixed/checklist baselines, ordinary LLM critique, answer-only memory, and equal-budget alternatives.
- Required time-split and lookahead controls for financial experiments; sufficiency-aware baselines for card-pattern experiments.
- Defined candidate, validated, promoted, downgraded, and revoked states for reusable method claims and Relay artifacts.

### Known limitations at v0.1.0

1. Most claims are **proposals or testable hypotheses**, not demonstrated empirical effects.
2. The repository has specifications and worked examples but no claim of a production-ready implementation.
3. The specific incremental value of path memory, dynamic graph growth, and autonomous questioning remains to be established.
4. Quantitative benefit, computational efficiency, and generalization across domains remain open.
5. Literature coverage and cross-document consistency require a final pre-release review.
6. RISL, recursive method learning, and collective transfer are longer-range research directions, not operational services.

## Change-management policy

### Versioning

- **Patch (`0.1.x`)**: editorial corrections, links, metadata, clarifications, and non-semantic figure changes.
- **Minor (`0.x.0`)**: new experiments, case studies, interfaces, or backward-compatible method contracts.
- **Major (`x.0.0`)**: incompatible semantic changes to core method objects, evidence gates, or Relay contracts.

Version numbers indicate artifact evolution, **not increasing empirical confidence**. Confidence changes belong in evidence records and claim registries.

### Required entry for future changes

Each substantive entry should record:

| Field | Requirement |
|---|---|
| Date / version | When the change was recorded and the affected artifact version |
| Artifact(s) | Exact file paths and relevant identifiers |
| Change type | Added, Changed, Fixed, Deprecated, Removed, or Security |
| Rationale | Which residual, question, or counterexample motivated the change |
| Evidence | Supporting test, review, or explicitly unverified hypothesis |
| Compatibility | Effect on Method Episodes, contracts, figures, and downstream Relay |
| Follow-up | Remaining validation, rollback conditions, and owner if assigned |

### Claim corrections and negative results

Do not erase superseded claims or failed tests. Add a dated entry, preserve the earlier claim identifier, link the contradicting evidence, state whether the claim was narrowed, downgraded, or revoked, and identify dependent documents requiring revision. Negative results are legitimate research artifacts.

### Release integrity

Before tagging a release, compare the repository tree with `CONTENTS.md` and `FIGURE-INDEX.md`; confirm the metadata files, version, authorship, license, and status; check that release notes distinguish **what was authored** from **what was validated**. Do not claim a DOI until one is assigned by the relevant registration service.

## Research continuity

The initial research question remains: **Does preserving and validating the discovery Calling Path improve method selection on later, unseen tasks beyond preserving the final answer alone?** The next meaningful milestone is a reproducible, equal-budget test of that proposition—not simply a larger collection of method descriptions.

---

**Citation / authorship:** Sizhe Tan & GPT-Obot. *DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization*, v0.1.0 research draft (2026). Apache-2.0. Formal citation metadata and DOI, if any, must be verified at publication.
