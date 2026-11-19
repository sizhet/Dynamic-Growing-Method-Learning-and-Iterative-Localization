# OPEN-QUESTIONS — Unresolved Problems and Critical Research Decisions for DGML-IFL

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (open research agenda; not a record of empirical findings)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `OPEN-QUESTIONS.md`  
**Companions:** [README](README.md) · [START-HERE](START-HERE.md) · [CONTENTS](CONTENTS.md) · [GLOSSARY](GLOSSARY.md) · [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) · [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md)

---

## Abstract

Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL) asks whether a problem-solving system can improve not only its immediate answers but also its **future choice, composition, verification, and revision of methods**. Its proposed ingredients—Residual Intelligence, RIFL, consequential questioning, Method Episodes, Calling Paths, Growing Method Graphs, adaptive Control Planes, and Collective Relay—are research constructs, not established performance claims. This document makes the unresolved questions explicit, groups them by failure mechanism, and associates each with a tractable test, a decision that the evidence would inform, and a boundary on interpretation.

The central distinction is between **a convincing narrative about learning** and **measured improvement on future tasks under controlled conditions**. An episode may document a discovery without proving a reusable method; a new graph branch may encode redundancy rather than intelligence; an attractive question may not produce useful evidence; and a shared pattern may not transfer. Each question below is intended to keep those alternatives open.

## 1. How to Read and Use This Registry

This is a research-question registry, not a product backlog or a list of conclusions. Entries have stable IDs `OQ-001` onward. They should remain stable even when a question is resolved, superseded, or split. A question may be linked to an experiment in `TESTABLE-HYPOTHESES.md`, a contract in `specs/`, and a case in `cases/`. Any future claim of resolution should cite a versioned evidence artifact rather than merely editing the question away.

**Priority definitions:** **P0** means a question could invalidate the central learning claim or a minimal implementation; **P1** means it determines a core mechanism or its measurement; **P2** means it concerns scaling, composition, or transfer after core feasibility; **P3** means it is exploratory or long-horizon. Priority is about research sequencing, not scientific importance. **Status** is initially *Open* throughout; none of the questions below is claimed to be settled.

**Minimum answer contract:** (1) operational definition, (2) controlled comparison, (3) evidence provenance, (4) observed negative and positive results, (5) confidence and limitations, (6) resulting design decision, and (7) a retained Calling Path or experiment episode. A model's confident explanation alone is not a resolution.

## 2. Foundational Questions: What Is Actually Learned?

### OQ-001 — What operational event counts as method learning? [P0]

**Question.** Is it sufficient to store a reusable procedure, or must the system improve its future method selection, adaptation, or execution under a held-out distribution? **Why unresolved.** Answer quality, memory accumulation, and method competence are easily conflated. **Probe.** Compare answer-only memory, episode memory, and validated pattern memory on unseen tasks, with equal context and compute budgets. **Decision.** Require a measurable future-task gain before using the term *learned method*; otherwise call the artifact a *candidate method record*.

### OQ-002 — How can learning be separated from extra inference compute? [P0]

**Question.** Does RIFL outperform an equally resourced model allowed the same number of tokens, questions, tools, and retries? **Probe.** Fix time, model calls, evidence access, and human-review budgets across RIFL and unconstrained deliberation. Report quality–cost frontiers rather than a single win rate. **Failure implication.** If gains disappear under budget matching, the improvement may come from additional computation, not the proposed method structure.

### OQ-003 — Is a Method Pattern more than a compressed transcript? [P0]

**Question.** Which features of a learned pattern are necessary for future decision making, and which merely retell a successful episode? **Probe.** Test compact procedural rules against full transcript retrieval, outcome-only summaries, and random or shuffled path memories. **Decision.** Promote patterns only if their conditional utility, scope, and failure conditions can be demonstrated.

### OQ-004 — Can methods be identified independently of domain vocabulary? [P1]

**Question.** Is “ask for a discriminating counterexample” one transferable method across engineering, counting, and investment tasks, or a superficial linguistic similarity? **Probe.** Hold out a domain and test behavior using different objects, data structures, and success metrics. **Boundary.** Similar descriptions are not proof of shared causal mechanism.

### OQ-005 — What is the unit of method improvement? [P1]

**Question.** Is learning attached to a question-selection policy, a branch operation, a graph motif, a verification contract, or a full workflow? **Probe.** Ablate each component while holding the others fixed; compare unit-level and workflow-level transfer. **Decision.** Store the smallest independently useful unit without losing its applicability conditions.

### OQ-006 — When should a method be forgotten, suspended, or revalidated? [P1]

**Question.** Can a previously validated method become misleading after a distribution, task, or tool change? **Probe.** Introduce controlled drift and track degradation, alert latency, rollback accuracy, and recovery cost. **Decision.** Make promotion reversible and attach expiration/revalidation triggers to every pattern.

## 3. Residual Ontology and Localization

### OQ-007 — What qualifies as a Residual rather than ordinary uncertainty? [P0]

**Question.** How do we distinguish a contradiction, an omitted variable, an unexplained outcome, a missing definition, a boundary mismatch, and mere low confidence? **Probe.** Build an annotated benchmark with inter-rater agreement, ambiguous cases, and deliberately misleading examples. **Decision.** Define typed residuals with explicit evidence fields rather than one unstructured “problem” label.

### OQ-008 — What does successful Localization mean? [P0]

**Question.** Must the system identify a root cause, a minimal discriminating region, or simply the next useful place to inspect? **Probe.** Compare predicted localization regions with instrumented ground truth in synthetic tasks; use top-k hit rate, localization cost, and downstream decision improvement. **Boundary.** A plausible causal story is not a verified location.

### OQ-009 — How fine should Localization granularity become? [P1]

**Question.** Does finer decomposition reveal actionable causes or merely multiply false positives and overhead? **Probe.** Compare coarse, adaptive, and fine-grained residual maps under equal budgets. **Decision.** Use a resolution policy tied to expected information value and actionability.

### OQ-010 — How can multiple interacting residuals be represented? [P1]

**Question.** Can the same observed failure arise from several jointly necessary conditions? **Probe.** Construct interacting-factor cases where single-factor ablation is misleading; compare flat ranking, dependency graph, and causal-hypothesis approaches. **Failure implication.** Single-residual localization may systematically misattribute complex failures.

### OQ-011 — When is an apparent residual a measurement artifact? [P1]

**Question.** Could instrumentation, delayed labels, data preprocessing, or ambiguous task definitions manufacture the contradiction? **Probe.** Insert known observation faults and assess whether the system audits data provenance before modifying the method. **Decision.** Evidence integrity should precede structural adaptation.

### OQ-012 — Can the system discover residual categories it was not given? [P2]

**Question.** Can new residual types be proposed without uncontrolled ontology growth? **Probe.** Introduce hidden classes in held-out tasks; measure detection, useful novelty, duplication, and downstream validation. **Decision.** New categories remain provisional until independent review and operational differentiation.

## 4. RIFL, Falsification, and Consequential Questions

### OQ-013 — What makes a question consequential? [P0]

**Question.** Is a question valuable because it reduces uncertainty, changes a decision, exposes a failure boundary, or improves a future method? **Probe.** Evaluate candidate questions by verified decision impact, information gain, cost, and downstream regret. **Decision.** Separate question *plausibility* from realized *decision value*.

### OQ-014 — Can one-question-at-a-time discipline outperform free-form analysis? [P0]

**Question.** Does a bounded critical-question loop reduce digression and hallucinated evidence without missing essential interacting hypotheses? **Probe.** Compare single-question RIFL, batched questions, and unconstrained LLM discussion across complexity levels. **Boundary.** The best cadence may vary with task coupling and evidence latency.

### OQ-015 — How can the system choose between falsification and confirmation? [P1]

**Question.** Are counterexamples always the most informative next step? **Probe.** Test adversarial and confirmatory question policies where the base rate, asymmetric costs, and known confounders differ. **Decision.** Use calibrated expected decision value rather than a blanket “always falsify” rule.

### OQ-016 — How should unverifiable LLM-generated counterexamples be handled? [P0]

**Question.** What prevents the system from treating a fluent hypothetical scenario as independent evidence? **Probe.** Seed invented citations, logically possible but impossible-in-context examples, and tool-access constraints. **Decision.** Record generated counterexamples as *candidate probes* until externally verified; prohibit automatic evidence promotion.

### OQ-017 — When should RIFL stop, branch, or reopen? [P1]

**Question.** How should a controller trade expected improvement against inquiry cost, residual severity, and risk of premature closure? **Probe.** Use bounded synthetic environments with known optimal stopping and controlled new evidence. **Decision.** Require explicit termination reasons, budget caps, and reopen triggers.

### OQ-018 — Can RIFL recognize that the problem definition itself is wrong? [P1]

**Question.** Does a residual indicate a faulty method, missing evidence, or a mistaken objective/constraint? **Probe.** Supply tasks with deliberately flawed success criteria; test whether the system requests authorized scope revision rather than silently optimizing the wrong target. **Boundary.** Scope changes require an explicit decision record.

### OQ-019 — Can questioning policies themselves be learned without reward hacking? [P1]

**Question.** Does optimizing a question score cause the model to generate easy-to-answer questions or manipulate its own success metric? **Probe.** Compare proxy scores with independent downstream task outcomes under adversarial score perturbations. **Decision.** Keep scoring governance outside the sole authority of the adapting policy.

## 5. Calling Paths, Method Episodes, and Memory

### OQ-020 — What information in a Calling Path carries transferable value? [P0]

**Question.** Are failed branches, evidence provenance, branch order, or decision reversals necessary to improve future method choice? **Probe.** Conduct targeted path-feature ablations: final answer only, successful path, full path, and full path minus failures. **Decision.** Retain only what yields verified benefit while preserving mandatory audit provenance.

### OQ-021 — What is the minimal faithful Method Episode? [P0]

**Question.** Which fields are required to replay or audit a method decision? **Probe.** Apply `SPEC-003` to reconstruct decisions from deliberately incomplete records. **Decision.** Require scope, method version, question, evidence, provenance, decision, uncertainty, and termination state where applicable.

### OQ-022 — How can paths be compared when tasks and graph versions differ? [P1]

**Question.** Is structural alignment meaningful across different tool sets, ontologies, and problem decompositions? **Probe.** Evaluate path matching against human-rated functional equivalence and transfer outcomes, not merely graph edit distance. **Boundary.** Similar topology can implement different semantics.

### OQ-023 — Can failed paths improve future performance, or only explain past mistakes? [P1]

**Question.** Do negative episodes help avoid repeated errors, or do they bias the model away from viable options? **Probe.** Compare memory containing validated failures, unverified failures, and no failures on held-out tasks. **Decision.** Tag failure context, confidence, and reversibility.

### OQ-024 — How should contradictory episodes be reconciled? [P1]

**Question.** What if two independently valid episodes recommend opposite actions under apparently similar conditions? **Probe.** Construct hidden-condition conflicts; measure whether the learner discovers the missing scope variable or averages away the disagreement. **Decision.** Prefer scope refinement and conflict preservation to premature merging.

### OQ-025 — Can Method Pattern extraction resist hindsight bias? [P1]

**Question.** Does observing a successful outcome make an arbitrary path look causally important? **Probe.** Blind pattern extractors to outcome labels or use randomized path components; compare extracted rules on prospective tasks. **Decision.** Distinguish explanatory narratives from experimentally supported procedural rules.

### OQ-026 — What memory retrieval policy balances usefulness and contamination? [P2]

**Question.** How many past episodes should be retrieved, and how should negative or irrelevant examples be ranked? **Probe.** Vary retrieval scope under fixed context budgets; audit task leakage and measure selection quality. **Decision.** Store retrieval rationale and provenance in each new episode.

## 6. Growing Method Graphs and Control-Plane Evolution

### OQ-027 — When does adding a method node create genuine new capability? [P0]

**Question.** Is a new node an independent method, a redundant rephrasing, or an expensive shortcut? **Probe.** Compare marginal utility after node addition, ablate the node, and test out-of-distribution behavior. **Decision.** Do not equate graph size with intelligence.

### OQ-028 — How should Servo-Branching allocate a finite search budget? [P1]

**Question.** Which signals justify branching versus deepening or pruning: residual severity, expected value, uncertainty, or novelty? **Probe.** Evaluate policies on tasks with controlled branch value and deceptive high-scoring dead ends. **Decision.** Benchmark against fixed-width search, random branching, and simple heuristics.

### OQ-029 — Can method composition be specified without semantic drift? [P1]

**Question.** What input/output, evidence, authority, and side-effect contracts are needed to compose two valid Method Units? **Probe.** Inject incompatible assumptions and stale evidence into otherwise valid components. **Decision.** Require contract checking and explicit leftover on incompatible interfaces.

### OQ-030 — How can a self-evolving Control Plane be evaluated independently? [P0]

**Question.** What prevents a policy from improving its own reported score by modifying the score definition? **Probe.** Freeze external evaluation metrics and hold-out tasks; separate proposal, authorization, deployment, and audit roles. **Decision.** Adopt independent promotion gates and rollback records.

### OQ-031 — What is the right relationship between Scoring Tree and Method Graph? [P2]

**Question.** Should scoring be attached to graph nodes, paths, contexts, or external policies? **Probe.** Compare representations on multi-objective tasks with nonstationary evidence. **Decision.** Avoid hard-coding a single score as a universal measure of method quality.

### OQ-032 — Can dynamic growth be bounded without suppressing discovery? [P1]

**Question.** Can the system preserve potentially valuable alternative paths while keeping active complexity finite? **Probe.** Compare deletion, suspension with archival, compression, and budgeted reactivation. **Decision.** Prune active computation without erasing audit history or prohibiting reactivation.

### OQ-033 — How should rollback interact with learned memory? [P2]

**Question.** If a promoted method is revoked, should downstream compositions and relay recipients also be invalidated? **Probe.** Construct dependency graphs with revoked evidence and evaluate propagation accuracy. **Decision.** Require versioned dependencies and revocation propagation.

## 7. LLM–SI Bridge and Recursive Method Learning

### OQ-034 — How much method competence is already implicit in an LLM? [P0]

**Question.** Does the explicit SI layer add novel ability or simply organize capabilities the model already exhibits when prompted well? **Probe.** Compare matched LLM-only, structured prompting, retrieval-augmented, and SI-controlled conditions. **Boundary.** Behavioral results do not establish the internal algorithm by which the LLM acquired a method.

### OQ-035 — Does explicit structure improve reliability at the expense of flexibility? [P1]

**Question.** Could strict contracts and question protocols prevent useful unconventional discoveries? **Probe.** Include tasks requiring reframing and creative decomposition; measure false rejection and missed discoveries alongside correctness. **Decision.** Support bounded exploration and authorized scope revision.

### OQ-036 — What should recurse: tasks, methods, residuals, or control policies? [P2]

**Question.** At which scale does recursion add value, and where does it amplify overhead or error? **Probe.** Compare flat, one-level, and multilevel RIFL on instrumented compositional tasks. **Decision.** Permit recursion only with explicit subtask contracts, budgets, and termination.

### OQ-037 — Can nested Calling Paths be audited without losing causality? [P2]

**Question.** How can parent decisions reference child evidence, failures, and revisions without duplicating or hiding critical provenance? **Probe.** Reconstruct multi-level decisions from compact nested episodes and test audit completeness. **Decision.** Use stable references and immutable evidence identifiers.

### OQ-038 — What constitutes genuine meta-method learning? [P2]

**Question.** Does a system learn *when to learn a new method*, rather than only tuning a fixed policy? **Probe.** Introduce tasks where adaptation is harmful; measure calibrated decisions to adapt, reuse, or abstain. **Decision.** Treat non-adaptation as a potentially successful learned choice.

## 8. Collective Relay, Service Boundaries, and Governance

### OQ-039 — What is the minimum evidence required for Method Pattern Relay? [P0]

**Question.** Can a recipient judge a shared pattern's validity without trusting the sender's self-assessment? **Probe.** Transfer blinded method packets with scope, evidence, negative tests, versions, and replication scripts. **Decision.** No promotion to “validated” based solely on sender narrative.

### OQ-040 — How should failed cross-task transfer be represented? [P1]

**Question.** Does a failure invalidate the method or merely narrow its applicability? **Probe.** Compare failures caused by data shift, tool mismatch, and invalid original evidence. **Decision.** Record transfer failures as first-class episodes with scope revisions.

### OQ-041 — Can Collective Relay accumulate errors faster than knowledge? [P1]

**Question.** Do repeated citations of one original experiment create false independence? **Probe.** Simulate a network with duplicated evidence and correlated agents; compare naïve voting with provenance-aware aggregation. **Decision.** Track evidence ancestry and independent replication explicitly.

### OQ-042 — What is RISL's minimal useful service boundary? [P1]

**Question.** Should Residual Intelligence as a Service provide diagnoses, ranked questions, evidence requests, or authorized method changes? **Probe.** Compare read-only advisory, verified-proposal, and constrained-action APIs in the same tasks. **Decision.** Begin with auditable recommendations; add action authority only after safety and conformance evidence.

### OQ-043 — How should RISL handle privacy, confidential evidence, and tool permissions? [P0]

**Question.** Can useful episodes be stored and relayed without exposing sensitive inputs or unauthorized actions? **Probe.** Test least-privilege access, redaction, provenance integrity, and revocation; separate private evidence pointers from public method abstractions. **Decision.** Do not trade confidentiality for apparent collective-learning gains.

### OQ-044 — Can service quality be measured without rewarding excessive questioning? [P1]

**Question.** Does the service optimize actionable resolution or merely produce more residuals and tickets? **Probe.** Evaluate verified decision improvement per unit of cost, false-alarm rate, user burden, and downstream error. **Decision.** Include abstention, bounded questioning, and resolution-quality metrics.

### OQ-045 — What evidence would justify cross-agent recursive Relay? [P2]

**Question.** Do multi-agent method-learning systems outperform single-agent systems with equivalent budget and shared memory? **Probe.** Compare independent agents, coordinated agents, and one model with matched calls and access. **Decision.** Adopt distributed complexity only if incremental value survives resource matching.

## 9. Three Case Laboratories: Domain-Specific Open Questions

### CASE-001 — PRD/ERD Engineering Meetings

**OQ-046 — Which meeting questions actually reduce downstream defects? [P0]** A question may sound insightful yet fail to change the requirements or schema. **Probe:** blinded expert review of discovered ambiguities; follow through to independently evaluated implementation defects or test-case coverage. **Decision:** reward verified defect prevention, not the number of questions asked.

**OQ-047 — Does episode memory transfer across unfamiliar product domains? [P1]** **Probe:** train or collect episodes on payment/refund workflows and test on different business domains with hidden invariants. **Decision:** report domain-bound gains separately from cross-domain method learning.

**OQ-048 — How should conflicting stakeholders and evolving scope be handled? [P1]** **Probe:** simulated requirement changes and authority conflicts. **Decision:** retain decisions, dissent, and explicit approvals rather than silently “resolving” contradictions.

### CASE-002 — Pattern Counting Method Discovery

**OQ-049 — Does a proposed pattern add information beyond sufficient state? [P0]** Under ideal random dealing from a known finite deck, exact remaining composition already determines the next-card distribution; prior sequence order adds no further predictive information conditional on that state. **Probe:** test conditional predictive gain over exact composition, not merely over a coarse running count. **Decision:** if gain disappears, classify the pattern as a potentially useful compression or decision feature, not a new predictive signal.

**OQ-050 — Can the method discover missing state variables without chasing noise? [P0]** **Probe:** contrast coarse counts, exact composition, and explicitly non-exchangeable simulated environments; use held-out log loss, calibration, and complexity penalties. **Decision:** distinguish valid representation repair from spurious sequence-pattern discovery.

**OQ-051 — Is the discovery path itself transferable beyond cards? [P1]** **Probe:** extract “challenge a compression → construct a discriminating pair → test conditional information” as a Method Pattern and apply it to unrelated tasks. **Decision:** claim general method learning only after prospective transfer evidence.

### CASE-003 — Investment Model Iterative Falsification

**OQ-052 — Does repeated falsification improve out-of-sample decisions? [P0]** **Probe:** pre-register rolling-origin evaluations, time-valid evidence, transaction costs, and risk-adjusted outcomes; compare matched model and search budgets. **Decision:** separate better explanations from genuine prospective decision improvements.

**OQ-053 — How can the learner avoid hindsight and multiple-testing bias? [P0]** **Probe:** enforce timestamped data availability, untouched holdouts, hypothesis ledgers, and multiplicity-aware reporting. **Decision:** reject claims based on repeated post-hoc backtest selection.

**OQ-054 — When does “剪裙边” remove a flawed assumption versus overfit a historical anomaly? [P1]** **Probe:** introduce regime shifts and adversarially selected counterexamples; measure calibration, robustness, and false structural edits. **Decision:** require independent evidence and reversible model changes.

## 10. Cross-Cutting Research Tensions

The following tensions are not defects to hide; they are competing desiderata requiring empirical trade-off curves.

| Tension | Possible failure at one extreme | Possible failure at the other | Candidate measurement |
|---|---|---|---|
| Exploration vs. convergence | Unbounded branching | Premature closure | Quality–cost frontier; reopen accuracy |
| Falsification vs. construction | Endless criticism | Unchallenged assumptions | Verified decision gain per question |
| Explicitness vs. flexibility | Brittle rigid workflows | Untraceable improvisation | Robustness across task shifts |
| Memory richness vs. retrieval noise | High cost, contamination | Lost failure context | Held-out gain per stored/retrieved byte |
| Graph growth vs. compression | Redundant nodes | Loss of useful alternatives | Marginal utility and rollback success |
| Local success vs. transfer | Overfit patterns | Overgeneralized methods | Leave-domain-out transfer |
| Autonomy vs. governance | Unauthorized self-modification | No adaptive improvement | Safety incidents; verified gains |
| Collective scale vs. independence | Correlated error cascades | No shared learning | Independent replication rate |
| Question count vs. value | Excessive interrogation | Missed critical residuals | Decision impact per unit burden |
| Novelty vs. evidence | Spurious new methods | Suppressed discoveries | False discovery and useful novelty rates |

## 11. Priority Research Queue: Smallest Decisive Experiments

**Experiment A — Calling Path value (P0).** Choose a modest, versioned benchmark of engineering reasoning tasks. Randomly assign equal-budget conditions: no memory, answer-only memory, successful-path memory, and full validated episode memory. Hold out task families and score downstream correctness, question efficiency, and cost. **Decision gate:** continue investing in rich path memory only if its added value survives equal-budget and held-out comparisons. Primary questions: OQ-001–003, OQ-020–025, OQ-046–047.

**Experiment B — Residual and question localization (P0).** Create synthetic tasks with planted contradictions and instrumented ground truth. Compare open LLM questioning, fixed checklists, and RIFL with a one-question budget per round. Score localization precision, question decision value, verified evidence use, and false-positive edits. **Decision gate:** revise the localization ontology or questioning protocol if structured control provides no incremental benefit. Primary questions: OQ-007–019.

**Experiment C — Information sufficiency and pattern discovery (P0).** Build three card-stream settings: (i) ideal exchangeable dealing with exact remaining composition; (ii) deliberately compressed coarse count; (iii) documented non-exchangeable generator. Compare candidate patterns against the strongest valid state baseline, with held-out prediction and complexity controls. **Decision gate:** reject any claim that sequence order adds information in setting (i) when conditional on complete remaining composition. Primary questions: OQ-027, OQ-049–051.

**Experiment D — Control evolution without metric gaming (P1).** Hold the external evaluation fixed while allowing bounded proposal-only policy edits, with independent promotion and rollback. Compare fixed, parameter-adaptive, and topology-adaptive controllers. **Decision gate:** accept evolution only when improvement survives locked evaluation and safety checks. Primary questions: OQ-027–033.

**Experiment E — Cross-task Method Pattern Relay (P1).** Package a small set of patterns with positive, negative, and applicability evidence. Give blinded recipients the packet or an equal-length narrative summary; evaluate on genuinely new tasks. **Decision gate:** require independent transfer benefit before widening the Relay program. Primary questions: OQ-004, OQ-039–045, OQ-051.

**Experiment F — Investment-model falsification (P1, high leakage risk).** Start with synthetic regimes, then use time-stamped historical data under pre-registered rolling splits and realistic friction. Treat improved reasoning narratives and market outperformance as distinct outcomes. **Decision gate:** do not claim investment advantage from in-sample backtests or retrospective explanations. Primary questions: OQ-052–054.

## 12. Question-to-Document Traceability

| Research cluster | Primary questions | Main design documents | Primary experimental home |
|---|---|---|---|
| Learning definition and measurement | OQ-001–006 | `research/DGML-IFL-001`, `002`, `006`; `SPEC-003` | Cross-case memory ablations |
| Residual and Localization | OQ-007–012 | `research/DGML-IFL-004`; `SPEC-002` | Synthetic residual benchmark |
| Questioning and RIFL | OQ-013–019 | `research/DGML-IFL-004`; `EXT-004`; `SPEC-002` | CASE-001; questioning ablation |
| Episodes and Calling Paths | OQ-020–026 | `research/DGML-IFL-005`; `SPEC-003` | Cross-task episode retrieval |
| Graphs and Control Planes | OQ-027–033 | `EXT-001`; `EXT-002`; `SPEC-001` | Bounded controller benchmark |
| LLM–SI and recursion | OQ-034–038 | `research/DGML-IFL-003`; `EXT-003` | Matched LLM/SI and recursion tests |
| Collective Relay and RISL | OQ-039–045 | `EXT-003`; `EXT-005`; `SPEC-003` | Blinded relay and service tests |
| Engineering meetings | OQ-046–048 | `cases/CASE-001` | PRD/ERD defects and scope tests |
| Pattern discovery | OQ-049–051 | `cases/CASE-002` | Exchangeability/compression tests |
| Investment falsification | OQ-052–054 | `cases/CASE-003` | Time-valid synthetic and historical tests |

Paths in the table refer to the full `.md` documents in their named folders. For precise file titles and links, consult [CONTENTS](CONTENTS.md). This index is conceptual and does not imply that experiments have been executed.

## 13. A Minimal Open-Question Record for Collective Relay

Each future contribution should retain enough context for another researcher to distinguish a resolved question from a renamed assumption:

```yaml
question_id: OQ-020
question_version: 0.1.0
status: open                 # open | testing | provisionally_answered | disputed | superseded
scope: cross-task_method_memory
operational_question: "Which Calling Path fields improve future method selection?"
competing_explanations:
  - "Failure branches encode useful exclusion knowledge"
  - "Extra context tokens alone explain the improvement"
  - "Only final successful decisions matter"
pre_registered_outcomes:
  - held_out_method_selection_accuracy
  - verified_decision_quality
  - total_inference_and_review_cost
baselines:
  - answer_only_memory
  - successful_path_memory
  - full_episode_memory
negative_result_condition: "No incremental benefit at matched budget"
evidence_refs: []
independent_replication_refs: []
method_episode_refs: []
limitations: []
next_decision: "Design blinded memory ablation"
owner: unassigned
```

The example is a **template**, not a completed experiment. Identifiers, outcomes, and status must be backed by actual records when populated. Preserve superseded questions and negative results in the audit history.

## 14. Criteria for Answering, Splitting, or Retiring a Question

A question may be **provisionally answered** when an operationalized experiment supports one explanation over meaningful alternatives and the evidence survives basic robustness checks. It may be **answered within scope** when independent replication or strong equivalent verification supports a clearly bounded conclusion. It should be **split** when multiple distinct mechanisms are bundled together, **superseded** when the definition is invalid or a better question subsumes it, and **disputed** when evidence conflicts. A question should not be marked resolved because an architecture document was completed, a diagram was produced, a prototype ran, or an LLM gave a persuasive explanation.

Every status change should identify: the question version, experiment and data version, evaluation protocol, negative findings, confounders, scope, reviewer or independent verifier, and any affected claims in `CLAIMS-AND-EVIDENCE.md` or `STRUCTURAL-CLAIMS-REGISTRY.md`. No evidence record should be silently deleted to make the research trajectory appear cleaner.

## 15. Failure Conditions That Would Change the Program

1. **No budget-matched benefit from RIFL.** Reduce claims to an auditability or workflow organization contribution until stronger evidence emerges.
2. **No incremental future-task benefit from Calling Path Memory.** Reconsider path-centric learning as a general claim; retain it where provenance or human review alone justifies the cost.
3. **No transfer beyond near-duplicate tasks.** Treat patterns as domain-specific heuristics, not general method intelligence.
4. **Dynamic graph growth worsens reliability.** Freeze topology, improve pruning and evaluation, and favor simpler control policies.
5. **LLM-generated counterexamples repeatedly contaminate evidence.** Enforce independent evidence gating and narrow autonomy.
6. **Relay multiplies correlated mistakes.** Require evidence ancestry, revocation propagation, and independent recipient-side replication.
7. **Self-evolving scoring is vulnerable to reward hacking.** Separate proposal authority from acceptance criteria; reject autonomous score redefinition.
8. **Service deployment increases burden without improving decisions.** Restrict RISL to lower-cost advisory and localization roles.
9. **Case studies are explainable by information leakage.** Withdraw performance claims and redesign time or task splits.
10. **Patterns Counting fails against exact composition in exchangeable environments.** Accept the information-theoretic boundary; focus on useful compression, decision features, or genuinely non-exchangeable processes.

These outcomes are not failures of scientific integrity. They are useful localization results that can improve the research program itself.

## 16. Explicit Leftovers and Questions Not Yet Operationalized

Several broader questions are deliberately left open until the minimal experiments provide a stable foundation: a formal information-theoretic account of Method Pattern transfer; optimal multi-scale residual partitioning; automated ontology evolution; causal attribution in long recursive Calling Paths; proof obligations for method composition; learning under sparse or delayed feedback; calibrated novelty detection; multi-agent incentive alignment; robust transfer across heterogeneous tools and organizations; long-term service governance; and the relationship between behavioral method learning and claims about internal cognition or consciousness. The present framework does not claim to solve these questions.

Some terms—*intelligence*, *method*, *pattern*, *residual*, and *transfer*—remain partially theory-laden. Their operational definitions should be allowed to evolve, but each revision must be versioned and mapped to existing evidence so that the research does not change its success criterion after seeing results.

## 17. Immediate Next Steps

The first practical move is to choose **one** P0 question, freeze its evaluation protocol, and run a small, auditable baseline experiment. OQ-020 (Calling Path value), OQ-013 (consequential question value), and OQ-049 (information sufficiency in pattern discovery) are especially useful because each has a sharp null hypothesis and a relatively inexpensive synthetic or controlled test. Follow with a second independent implementation or evaluator before expanding architectural complexity.

For publication, maintain a linked chain:

`Open Question → Operational Definition → Hypothesis → SPEC → Experiment → Evidence → Method Episode → Claim Decision → Relay Status`.

This chain is a proposed governance mechanism, not proof that DGML-IFL learns methods. Its value must also be judged by whether it helps independent researchers find, challenge, reproduce, and improve the work.

## 18. Conclusion

DGML-IFL is most interesting precisely where it remains uncertain: whether residual-driven questioning can improve **future method selection**, whether Calling Paths encode transferable procedural information, whether growing method structures can evolve without metric manipulation, and whether validated method knowledge can be relayed across tasks and agents without losing evidence boundaries. These are empirical and conceptual questions, not settled conclusions. The project should grow in response to verified residuals, preserve failed hypotheses, and keep the simplest effective explanation in competition with its own preferred architecture.

---

## Document Governance

- **Artifact:** `OPEN-QUESTIONS.md`
- **Version:** `0.1.0`
- **Research status:** Open agenda / proposed tests / no empirical validation claimed
- **Question IDs:** OQ-001–OQ-054; stable identifiers intended for future versions
- **Change policy:** Append or explicitly supersede questions; retain provenance and negative results
- **Validation policy:** Spec-First; Conformance Before Runtime; independent evidence before claim promotion; Explicit Leftover
- **Attribution:** Sizhe Tan & GPT-Obot
- **License:** Apache-2.0
