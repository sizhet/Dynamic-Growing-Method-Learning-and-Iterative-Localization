# FUTURE-DIRECTIONS — Research Agenda for Dynamic and Growing Method Learning

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (research agenda; not an implementation or empirical validation report)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `FUTURE-DIRECTIONS.md`  
**Companion documents:** [README](README.md) · [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [GLOSSARY](GLOSSARY.md) · [FIGURE-INDEX](FIGURE-INDEX.md)

---

## Abstract

DGML-IFL investigates whether a system can improve not only its answers, but also the *methods by which it discovers, challenges, repairs, selects, composes, and transfers answers*. Its core hypothesis is that residual localization, consequential questioning, iterative falsification, evidence-grounded revision, and auditable Calling Path memory may support reusable method learning. The hypothesis remains unproven. The next research phase must therefore prioritize controlled comparisons, explicit failure conditions, and lightweight implementations before autonomous growth or large-scale service deployment.

This document identifies twelve research directions, organizes them into a dependency-aware experimental portfolio, proposes falsifiable questions and minimum evidence gates, and defines what can be relayed to independent researchers. It distinguishes four kinds of progress: **better task outcomes**, **better method selection**, **better method adaptation**, and **demonstrably transferable method learning**. Improvements in one category do not automatically establish another.

**Guiding principle:** *Preserve the discovery path, but promote a method only when independent evidence demonstrates that it improves future decisions under declared scope and cost constraints.*

## 1. Research Position and Non-Goals

The program builds on six research papers (`DGML-IFL-001`–`006`), three specifications (`SPEC-001`–`003`), three experimental cases (`CASE-001`–`003`), and five extensions (`EXT-001`–`005`). These texts constitute a **research proposal and test architecture**, not evidence of a deployed, general-purpose method-learning engine.

DGML-IFL asks five linked questions:

1. Can a system identify consequential *residuals*—what its present representation, model, or method fails to explain?
2. Can it select questions and falsification tests that efficiently discriminate between competing explanations?
3. Can it revise methods while preserving evidence, constraints, alternatives, and rollback paths?
4. Can it learn reusable method patterns from episodes without confusing memorization, verbosity, or uncontrolled graph growth with learning?
5. Can validated patterns transfer to new tasks, people, or agents with explicit applicability boundaries?

Non-goals for v0.1.0 include claims of autonomous general intelligence, guaranteed financial alpha, an empirically superior card-game strategy, demonstrated LLM internal method algorithms, and a production-grade multi-agent platform. These would require separate evidence.

## 2. A Four-Level Evidence Ladder

| Level | Demonstration | What it does **not** establish |
|---|---|---|
| E0 — Structural conformance | Correct state transitions, evidence provenance, audit logs, bounded termination | Better decisions or learning |
| E1 — Local task utility | Better held-out task outcomes versus cost-matched baselines | Cross-task generalization |
| E2 — Adaptive method utility | Better performance from learned selection/revision than from fixed methods | General method transfer |
| E3 — Transfer and relay | Reusable patterns improve genuinely new tasks or independent agents | Unbounded or universal intelligence |

Each proposed direction below should identify its target level, a predeclared baseline, a failure condition, and a minimum reproducible artifact. A successful demonstration at E0 must never be described as an E3 result.

## 3. Direction A — Residual Ontology and Localization Quality

**Research question:** What constitutes a useful residual, and how accurately can a system locate the *cause* of a deficiency rather than merely describe its symptoms?

Residuals may arise from missing variables, insufficient representation, contradictory evidence, scope mismatch, violated assumptions, control-policy errors, uncertain interfaces, or failed transfer. A taxonomy is useful only if it improves subsequent action selection.

**Candidate experiments:**

- Build a small labeled corpus of synthetic and human-reviewed residuals, including ambiguous and multi-cause cases.
- Compare free-form LLM criticism, fixed checklists, and typed RIFL localization under identical token/time budgets.
- Require a predicted location, proposed discriminating test, and explicit confidence; evaluate localization accuracy and downstream decision impact separately.
- Include deliberately misleading residual descriptions to test whether the system requests evidence rather than inventing a cause.

**Measures:** top-k causal localization, time-to-discriminating-test, false-localization rate, unnecessary branch count, and eventual task quality. **Kill criterion:** typed localization adds cost without reliably improving decisions over simpler checklists. **Primary links:** `DGML-IFL-004`, `SPEC-002`, `EXT-004`.

## 4. Direction B — Learning Which Question to Ask Next

**Research question:** Can a question-selection policy learn to prefer high-value falsification probes over plausible but low-impact commentary?

A candidate question should be evaluated on *decision sensitivity*, discriminative power, testability, expected evidence reliability, risk, and cost. Expected information gain alone may be misleading when the answer cannot change a decision.

A minimal scoring hypothesis is:

\[
U(q \mid s) = \mathbb{E}[\Delta V_{\mathrm{decision}} \mid q,s] - \lambda C(q) - \mu R_{\mathrm{evidence}}(q),
\]

where all terms must be operationalized before testing; the formula is a research scaffold, not a validated universal scoring law.

**Experiments:** random question, fixed checklist, LLM free-choice, static question scoring, and episode-informed question scoring. Blindly score question usefulness before examining downstream outcomes; then measure actual decision changes on held-out tasks. Record cases where the best question is **no question**, because existing evidence suffices or further probing costs more than it can return.

**Failure modes:** circular scoring, self-generated evidence, repeated questions, proxy gaming, and excessive skepticism. **Primary links:** `EXT-004`, `SPEC-002`, `CASE-001`.

## 5. Direction C — Dynamic Control Planes and Scoring-Tree Evolution

**Research question:** When should the controller change its own thresholds, weights, branching policy, or topology?

Proceed from least to most powerful: frozen controller → calibrated weights → bounded threshold changes → gated structural edits → independently validated policy promotion. Preserve the previous version and all evaluation records. The policy proposing a change must not be the only evaluator of that change.

**Required safeguards:** immutable held-out evaluation sets, separation of proposer and validator, explicit promotion authority, rollback, versioned decision rules, and a cap on structural growth. Compare adaptive controllers against frozen controllers under matched compute and evidence budgets.

**Measures:** regret against a declared oracle where available, error calibration, cost-adjusted task utility, policy churn, rollback frequency, and out-of-distribution degradation. **Primary link:** `EXT-001`.

## 6. Direction D — Growing Method Graphs, Servo-Branching, and Pruning

**Research question:** Can method graphs grow only where residuals justify additional complexity, while retaining useful alternatives and avoiding search explosion?

Study ADD, BRANCH, SPLIT, COMPOSE, SUBSTITUTE, MERGE, SUSPEND, ROLLBACK, and ABSTRACT_PATTERN as *proposals with contracts*, not unrestricted self-modification. A graph edit should declare the unresolved residual, expected gain, cost, preconditions, termination budget, and rollback target.

**Key distinction:** removing a branch from active search does not erase the historical Calling Path or the negative evidence that justified suspension. Pruned branches may need reactivation when scope, evidence, or environment changes.

**Benchmarks:** finite synthetic method-selection tasks with known optimal policies, compositional software-workflow tasks, and deliberately deceptive tasks where extra branching appears attractive but cannot improve outcomes. Track search cost, useful branch discovery, redundant growth, and reproducible recovery from wrong pruning. **Primary link:** `EXT-002`.

## 7. Direction E — Calling Paths, Episodes, and Method-Pattern Extraction

**Research question:** What must be retained from an experience for future method selection to improve?

Test at least five memory representations: final answer only; answer plus rationale; raw transcript; structured Method Episode; and structured Episode plus validated Method Pattern. Match retrieval budgets to avoid attributing improvements merely to more stored text.

An Episode should record scope, method version, alternatives considered, key question, evidence provenance, rejected hypotheses, observed outcome, costs, and unresolved residuals. A Pattern is a **candidate abstraction** until tested across independent episodes. The system should distinguish:

- **Trace preservation:** a historical record exists.
- **Retrieval utility:** the record can be found when relevant.
- **Selection utility:** retrieval improves the next method choice.
- **Transfer utility:** the learned pattern improves a new task family.

**Experiments:** ablate individual Episode fields; test retrieval on near-duplicate versus structurally analogous tasks; inject contradictory and stale episodes; measure negative transfer and retrieval overhead. **Primary links:** `DGML-IFL-005`, `SPEC-003`, `EXT-002`.

## 8. Direction F — The Implicit–Explicit LLM–SI Bridge

**Research question:** Can explicit SI structures add measurable value to an LLM's existing implicit reasoning and heuristic competence?

Avoid asserting that an LLM internally executes a particular symbolic method. Instead, evaluate observable behavior under controlled interventions. Compare plain prompting, prompt-with-checklist, self-critique, tool-assisted evidence verification, structured RIFL, and RIFL with validated memory. Keep model, task set, evidence access, and compute budget comparable; report both unconstrained and budget-matched results.

A central hypothesis is that the bridge is most useful when evidence must be checked, constraints persist over multiple steps, or past failed paths matter. A counterhypothesis is that a capable LLM with well-designed prompts matches RIFL at lower complexity. Both deserve serious testing.

**Primary link:** `DGML-IFL-003`; **related:** `DGML-IFL-006`.

## 9. Direction G — Three Case Studies as Distinct Falsification Laboratories

### G1. PRD/ERD engineering meetings

Use synthetic and reviewer-validated requirements with seeded contradictions, omissions, and decision dependencies. Compare defect discovery, severity-weighted coverage, resolution accuracy, meeting time, and unnecessary questions. Human reviewers should be blinded to experimental arm where feasible. Success means improved engineering decisions, not simply longer meeting notes. See `CASE-001`.

### G2. Card Counting → Pattern Counting method discovery

This case tests *representation criticism* and *method discovery*, not claims of profitable play. Under ideal uniformly shuffled finite-deck assumptions, the exact remaining composition is a sufficient state for the distribution of the next card: sequence patterns cannot add predictive information once that state is fully known. Patterns may still recover information discarded by coarse count compression, improve decision-efficient representations, or capture genuine nonexchangeable dynamics when independently established. Distinguish these possibilities experimentally. Compare coarse count, exact composition, order-derived features, and complexity-matched learned features; use independent simulations and held-out regimes. See `CASE-002`.

### G3. Investment-model iterative falsification

Use synthetic environments first, then strictly time-valid historical data with predeclared model revisions, chronological splits, no look-ahead, transaction costs, risk adjustment, multiple-testing correction, and survivorship-bias controls. A persuasive counterexample or an attractive backtest is not proof of forecasting edge. Report negative and unstable outcomes. See `CASE-003`.

**Cross-case objective:** identify which Method Patterns survive transfer *between* cases and which must remain domain-specific. Treat failure to transfer as valuable boundary evidence.

## 10. Direction H — Recursive Method Learning and Multi-Scale Residuals

**Research question:** Can method units be nested into workflows without losing local accountability or creating unbounded delegation?

Start with a single parent–child boundary, then two-level recursion, then heterogeneous agents only if earlier stages justify the added complexity. Require explicit task contracts, evidence-return rules, timeouts, depth and budget limits, parent validation, and failure propagation. Compare flat versus recursive RIFL on tasks with and without natural decomposition.

**Measures:** decomposition gain, integration defects, cost, termination, interface failures, and cross-level residual localization. **Primary link:** `EXT-003`.

## 11. Direction I — Collective Relay, Provenance, and Revocation

**Research question:** What must be transferred so another researcher or agent can reproduce, reject, or adapt a method pattern without inheriting unsupported confidence?

A minimum RelayPacket should contain method identifier and version, semantic contract, applicable scope, validation protocol, positive and negative evidence, known failure modes, originating Episode references, license, and revocation/revalidation policy. A recipient must be able to *decline* promotion if its environment differs from the source.

**Experiments:** sender–receiver task transfer with hidden environment shifts; compare unstructured narrative transfer, structured patterns, and structured patterns plus counterexamples. Measure acceptance calibration, transfer gain, harmful transfer, and successful revocation after contradictory evidence. **Primary links:** `EXT-003`, `DGML-IFL-006`, `SPEC-003`.

## 12. Direction J — Residual Intelligence as a Service (RISL)

**Research question:** Can residual localization and evidence-grounded questioning become a small, interoperable service without requiring a monolithic autonomous agent?

Begin with a read-only API that accepts a scoped task and returns typed residual candidates, evidence requests, and traceable question proposals. Only later add versioned Episode storage, validated pattern retrieval, and controlled decision proposals. Do not grant automatic authority to modify external systems in the initial prototype.

**Service properties to test:** idempotency, auditability, provenance, privacy isolation, cost predictability, uncertainty signaling, failure recovery, and domain adapter conformance. Evaluate whether service overhead is justified by gains in client workflows. **Primary link:** `EXT-005`.

## 13. Direction K — Safety, Adversarial Robustness, and Epistemic Governance

Method-learning systems may become highly effective at rationalizing their own outputs unless verification is structurally independent. Key adversarial cases include fabricated citations, evidence laundering through repeated agents, question-scoring manipulation, hidden changes to success criteria, malicious RelayPackets, and poisoned Episode memory.

Priorities are evidence provenance, role separation, immutable evaluation records, explicit human authorization for consequential changes, and revocation of patterns invalidated by new evidence. Tests should include malicious but syntactically valid records and benign records that merely contradict existing beliefs. A robust system must not confuse disagreement with attack.

## 14. Direction L — Method Learning as a Science of Search Policies

A longer-horizon theoretical program should investigate what constitutes a *method*, when methods are composable, which path histories are sufficient for future selection, and how residual-driven search relates to active learning, Bayesian experimental design, program synthesis, hierarchical reinforcement learning, causal discovery, and meta-learning.

The central open question is whether DGML-IFL contributes a distinctive, testable mechanism beyond existing approaches or a useful integration of them. A strong research program must accept either result. Formalization should proceed from operationally validated examples rather than retrofitting impressive terminology to an untested architecture.

## 15. Prioritized Research Portfolio

| Priority | Work package | Minimum artifact | Evidence target | Prerequisites |
|---|---|---|---|---|
| P0 | RIFL loop conformance | State-machine reference runner + audit log | E0 | `SPEC-001`, `SPEC-002` |
| P0 | Independent evidence checks | Provenance and contradiction test suite | E0 | `SPEC-003` |
| P0 | PRD/ERD question selection | Seeded defect benchmark + blind rubric | E1 | `CASE-001` |
| P1 | Calling Path memory ablation | Five-arm memory comparison | E2 | E0 runner, Episode schema |
| P1 | Pattern Counting sufficiency tests | Exact-composition and nonexchangeable simulations | E1 | `CASE-002` |
| P1 | Static vs adaptive controller | Frozen/learned policy benchmark | E2 | `EXT-001` |
| P1 | Graph branching and rollback | Finite search benchmark | E2 | `EXT-002` |
| P2 | Cross-case Method Pattern transfer | Scope-bound transfer evaluation | E3 | E1/E2 positive results |
| P2 | Recursive method contracts | Parent–child validation prototype | E1/E2 | `EXT-003` |
| P2 | RISL read-only API | Domain-neutral service prototype | E0/E1 | Stable schema, E0 |
| P3 | Collective Relay across agents | Versioned RelayPacket study | E3 | Validated patterns |
| P3 | Investment historical validation | Time-split reproducible protocol | E1/E2 | `CASE-003`, independent data governance |

**Resource discipline:** P0 is deliberately narrow. A one-person-plus-AI team should not attempt all P1–P3 work simultaneously. Select one experiment that can *disconfirm* a major hypothesis cheaply before expanding the architecture.

## 16. The First Three Experiments

### Experiment 1 — Does structured questioning improve PRD/ERD defect discovery?

**Setup:** 30–50 synthetic requirements tasks with seeded issues and a frozen grading rubric; compare checklist, LLM free critique, and RIFL with matched evidence/time budgets. **Primary endpoint:** severity-weighted correct issue discovery minus a declared question/time penalty. **Secondary endpoints:** false alarms, missed critical issues, reproducibility. **Decision gate:** if RIFL does not beat the simpler alternatives on held-out tasks, simplify the loop rather than adding memory or agents.

### Experiment 2 — Does Calling Path memory improve the next task?

**Setup:** generate independent training and held-out task families; compare no memory, answer memory, transcript memory, Episode memory, and validated Pattern memory. **Primary endpoint:** held-out task improvement per retrieval cost. **Critical control:** prevent direct answer leakage from train to test and equalize context windows. **Decision gate:** if structured episodes do not improve selection over simple summaries, reconsider the proposed memory schema.

### Experiment 3 — Can the system reject an attractive but redundant Pattern?

**Setup:** simulate a uniformly shuffled finite deck and expose exact remaining composition. Propose additional order-pattern features, then compare calibrated prediction and decision value. Repeat with a coarse count that loses rank information, and separately with a genuinely nonexchangeable data-generating process. **Expected discriminant:** no incremental predictive signal beyond exact composition in the exchangeable setting, possible gain relative to coarse compression, and possible conditional gain in nonexchangeable settings. **Decision gate:** the system must reject unsupported pattern claims even if they appear plausible.

These experiments test distinct capabilities: consequential questioning, memory utility, and epistemic restraint. A system should not be called a method learner on the basis of any single success.

## 17. Shared Measurement and Reproducibility Protocol

All experiments should predeclare:

1. **Task and scope:** input distributions, exclusions, decision authority, and expected outputs.
2. **Baselines:** fixed-method and strong LLM baselines, with compute, tool, and evidence access documented.
3. **Splits:** training, development, and genuinely held-out test cases; temporal splits where necessary.
4. **Metrics:** task utility, question utility, calibration, evidence validity, latency, token/tool cost, and negative transfer.
5. **Ablations:** remove localization, independent evidence checks, Episode memory, learned scoring, and transfer in turn.
6. **Statistics:** uncertainty intervals, multiple-comparison handling, and clear distinction between exploratory and confirmatory analysis.
7. **Audit trail:** seed, model/version, prompts, data provenance, policy version, rejected branches, and failure reports.
8. **Promotion rule:** predeclared thresholds and independent reviewer or validator, not post-hoc self-certification.

A useful negative result must be published with enough information to explain why a hypothesis failed. Failed methods and discarded Calling Paths are research assets when their conditions are preserved.

## 18. Failure Modes That Should Redirect the Roadmap

| Observed failure | Likely research response |
|---|---|
| Many questions, no better decisions | Optimize decision sensitivity and stopping, not question count |
| Growing graphs, no task gain | Cap growth; prioritize compression and pruning |
| Rich episodes, no retrieval gain | Simplify memory; test whether paths contain unique information |
| High in-sample gains, poor transfer | Narrow applicability contracts; strengthen held-out testing |
| LLM-generated counterexamples treated as facts | Require independent evidence and provenance |
| Self-scoring controller claims success | Separate proposal from validation and promotion |
| Relay causes negative transfer | Add recipient-side tests, scope checks, and revocation |
| Service complexity exceeds benefit | Retain a lightweight library or protocol instead of RISL deployment |
| Investment model backtests improve after repeated revisions | Audit leakage, multiple testing, regime shifts, and net costs |
| Pattern Counting appears to beat exact composition in ideal exchangeable simulation | Investigate simulation leakage, feature access, sampling variance, or implementation defects |

## 19. Integration with the Wider Structural Intelligence Program

DGML-IFL is intended as a *research integration point*, not a replacement for prior SI work. Candidate relationships include:

- **SIF:** organizing localization, control, validation, memory, and relay as interoperable functions.
- **UCPSF / Scoring Trees:** evaluating candidate questions, branches, and method edits under explicit scoring policies.
- **AQSI:** generating and selecting questions that target consequential residuals.
- **CDE / D-BTP:** bounded state and constraint evolution, branching, rollback, and path-sensitive search.
- **WE-SIO / OCSRE:** object-centric representations, state deltas, and in-place reasoning/learning interfaces.
- **UIERU / ISGFTR:** transferring method patterns and evaluating whether their utility survives cross-system relay.
- **SCI-CON:** exploring, without presupposing consciousness, the role of self-modeling and counterfactual simulation in method selection.

Each relationship is a **proposed interface or analogy** until tested against explicit contracts. Shared vocabulary is not sufficient evidence of architectural interoperability.

## 20. Relay Packages and Independent Replication

For each promoted research result, release a minimal package containing: a short claim; a precise scope; a runnable or inspectable specification; baseline and ablation definitions; data-generation or data-access instructions; seed/configuration; complete aggregate metrics with uncertainty; positive and negative examples; Episode/Calling Path records; known limitations; and a change log.

A receiving researcher should be able to reproduce the finding, substitute an alternative LLM or controller, challenge the scoring rule, and decline the pattern without depending on the originating team. Preserve rejected hypotheses and the reason for rejection. This is the difference between sharing a conclusion and relaying a research method.

## 21. Explicit Leftovers and Unresolved Questions

The following remain open, and should not be described as solved by v0.1.0:

- A validated general ontology of method residuals and causal localization.
- A universally reliable metric for the value of a question or method edit.
- A proven sufficiency criterion for Method Episode memory.
- A formal account of semantic compatibility for method composition.
- A safe and efficient algorithm for unrestricted Growing Method Graph evolution.
- Evidence that explicit SI methods outperform strong cost-matched LLM baselines broadly.
- A reproducible demonstration of positive cross-domain Method Pattern transfer.
- A reliable policy for when to reactivate previously rejected branches.
- Robust adversarial and privacy guarantees for multi-agent RelayPackets.
- A production-tested RISL interface and service-level operational evidence.
- A defensible relationship between method learning, self-modeling, and consciousness.
- A clear theoretical account of which DGML-IFL mechanisms are novel relative to existing method-learning and active-learning literature.

These leftovers are a **research agenda**, not deficiencies to be hidden. Prioritize them by falsifiability, expected insight, engineering cost, and transfer potential.

## 22. Suggested Milestone Gates

**Gate 0 — Contracts first.** State machine, Episode schema, provenance, termination, and rollback pass conformance tests. No learning claim.

**Gate 1 — Useful questions.** RIFL improves held-out task utility against simple, well-tuned baselines under a comparable budget. Claim limited task-level benefit only.

**Gate 2 — Useful memory.** Structured episodes measurably improve future method selection beyond transcript or answer memory. Claim bounded method adaptation.

**Gate 3 — Useful evolution.** Controller or graph changes improve held-out outcomes without excessive cost, churn, or hidden evaluation leakage. Claim bounded method evolution.

**Gate 4 — Transfer.** A validated pattern improves independent tasks under declared applicability conditions, with failures and negative transfer reported. Claim scoped transferable method learning.

**Gate 5 — Service/Collective Relay.** Independent users or agents reproduce results through versioned interfaces, provenance, and revocation. Claim validated relay capability within tested environments.

Failure at any gate should trigger a redesign, narrower claim, or halt—not automatic expansion into a more complex architecture.

## 23. Conclusion

The most valuable near-term direction is not maximal autonomy or the largest possible Method Graph. It is a **small, auditable RIFL experiment** that establishes whether the next consequential question, independently checked evidence, and preserved Calling Paths actually improve future work. From that foundation, dynamic control, compositional methods, recursive structures, and RISL can be introduced only when they pass explicit evidence gates.

The longer-term ambition remains substantial: systems that can learn *how to improve their methods*, not merely accumulate answers. The path toward that ambition must itself be learned through disciplined localization, falsification, comparison, and Collective Relay.

---

## Document Governance

- **Status:** Research roadmap and hypotheses; no empirical validation claimed.
- **Compatibility:** DGML-IFL v0.1.0 research, specs, cases, and extensions.
- **Update trigger:** New controlled results, validated baselines, changed applicability boundaries, or newly identified residuals.
- **Change discipline:** Preserve previous claims, record why they changed, and link supporting or contradictory evidence.
- **Authors:** Sizhe Tan & GPT-Obot.
- **License:** Apache-2.0.
