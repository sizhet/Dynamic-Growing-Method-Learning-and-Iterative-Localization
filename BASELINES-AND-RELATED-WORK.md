# BASELINES-AND-RELATED-WORK — Comparative Research Landscape and Experimental Baselines for DGML-IFL

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (research survey and experimental comparison plan; not a systematic review)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `BASELINES-AND-RELATED-WORK.md`  
**Companions:** [README](README.md) · [GLOSSARY](GLOSSARY.md) · [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) · [VALIDATION-ROADMAP](VALIDATION-ROADMAP.md) · [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md)

---

## Abstract

DGML-IFL proposes a specification-first program for **dynamic, growing, compositional method learning** through residual localization, consequential questioning, iterative falsification, explicit Calling Path memory, and independently validated transfer. Many constituent ideas have substantial precedents: active learning selects informative queries; Bayesian experimental design chooses discriminating observations; scientific discovery systems revise hypotheses; program synthesis and inductive logic programming construct reusable procedures; hierarchical reinforcement learning learns temporally extended actions; meta-learning adapts learning procedures; case-based reasoning reuses past problem-solving episodes; process supervision evaluates intermediate steps; and agent-memory systems preserve execution traces. Consequently, DGML-IFL should **not** be presented as having invented questioning, falsification, memory, branching, or method composition.

The proposed research contribution is a **testable integration hypothesis**: explicit residual-centered control, evidence-governed structural edits, path-level memory, and constrained Collective Relay may yield better *future method selection and adaptation* than carefully matched alternatives. This document positions that hypothesis against relevant traditions and defines the baselines, ablations, metrics, confounders, and negative results required to evaluate it fairly. It is a curated starting bibliography, **not** a comprehensive or independently verified priority review. Publication details and coverage should be checked against primary sources before formal citation.

## 1. Comparison Contract: What Counts as Method Learning?

The principal outcome is not whether a system produces a persuasive explanation of its procedure. A candidate method-learning improvement should be demonstrated by **held-out future tasks** in which a system selects, modifies, composes, or rejects methods more effectively, under controlled access to information and comparable resources.

We distinguish five observable layers:

1. **Task execution:** solve the present task, with no claim of learned method improvement.
2. **Trace retention:** save answers, tool calls, reasoning summaries, or Calling Paths.
3. **Method adaptation:** modify a procedure or policy based on evidence.
4. **Generalized method selection:** improve method choice on new tasks after learning.
5. **Independent transfer:** a different task family, model, agent, or team obtains reproducible benefit from a validated Method Pattern.

Success at one layer does not imply success at a later layer. In particular, larger memory, more inference tokens, more elaborate graphs, and longer meetings are **confounders**, not evidence of learning by themselves.

### 1.1 A falsifiable integration claim

> Under matched evaluation budgets, explicit RIFL episodes with verified residuals, discriminating questions, decision traces, and retained failure boundaries may improve subsequent method selection beyond answer-only memory, unstructured process memory, fixed workflows, and strong retrieval-based alternatives.

This is an **unverified hypothesis**. Its null is that any observed gain is explained by additional information, extra compute, better retrieval, or evaluator leakage rather than a distinct method-learning mechanism.

## 2. Related-Work Map at a Glance

| Research tradition | Established idea relevant to DGML-IFL | Proposed point of contact | Key distinction still requiring proof |
|---|---|---|---|
| Active learning / information gain | Select informative queries | Consequential question selection | Does residual-localized questioning beat standard acquisition policies? |
| Bayesian experimental design | Select observations that discriminate hypotheses | RIFL evidence planning | Does the explicit loop add value beyond principled expected utility? |
| Scientific discovery / falsification | Generate, test, reject, revise hypotheses | Residual-to-counterexample cycle | Can machine-generated challenges be independently validated? |
| Causal inference / diagnosis | Locate mechanisms and discriminating interventions | Residual localization | Does localization identify causes rather than correlations? |
| Meta-learning / learning to learn | Adapt learning behavior across tasks | Method selection and adaptation | Is a reusable method learned, or merely a task-specific heuristic? |
| Hierarchical RL / options | Learn and reuse temporally extended actions | Composable Method Units | Are graph edits beneficial relative to learned options or policies? |
| Program synthesis / ILP | Construct and revise reusable programs | Method Pattern extraction | Are induced methods executable, sound, and transferable? |
| Case-based reasoning | Retrieve and adapt prior cases | Method Episode Memory | Does path structure outperform good case retrieval? |
| Process supervision / verification | Evaluate intermediate reasoning steps | Evidence and decision gates | Do process records improve actual outcomes, not just explanations? |
| Agent planning / tool use | Plan, act, observe, and reflect | Calling Paths and feedback loops | Does DGML-IFL improve over strong tool-using agents? |
| Continual learning / memory | Retain knowledge across changing tasks | Growing Method Graph | Can growth avoid interference, stale rules, and memory bloat? |
| Workflow/provenance systems | Record reproducible execution lineage | Episode provenance and Relay | Does a trace become a useful method rather than an audit log? |

**Interpretive rule:** Architectural similarity is not equivalence, and difference in vocabulary is not novelty. Every purported advantage needs a head-to-head experiment.

## 3. Active Learning, Query Selection, and Value of Information

Active learning provides a strong intellectual and experimental baseline for DGML-IFL's **next consequential question**. A standard acquisition policy may select the observation with the greatest expected uncertainty reduction, predictive improvement, or decision value. DGML-IFL's Question Planner proposes to localize a residual and select a question that discriminates between consequential hypotheses; this overlaps with established active learning and optimal experimental design.

A useful distinction is between **information gain** and **decision value**. The most uncertain variable is not always the variable whose resolution changes the selected method. A method-learning experiment should compare entropy reduction, expected value of information, expected regret reduction, and a RIFL-specific residual score under equal evidence-acquisition costs.

**Required baseline:** an active-learning selector using the same candidate question set and observation access. Do not compare a richly instrumented RIFL question selector only to random questions or a generic chat prompt.

**Relevant starting points:** Settles, *Active Learning Literature Survey* (2009); MacKay, *Information-Based Objective Functions for Active Data Selection* (1992); Lindley, *On a Measure of the Information Provided by an Experiment* (1956). See References.

## 4. Scientific Discovery, Falsification, and Hypothesis Revision

RIFL draws a methodological analogy to falsification: make a claim sufficiently precise to challenge, seek a counterexample, evaluate its evidential standing, and revise or reject the claim when warranted. The analogy must be applied carefully. A language model can **propose** a counterexample, but a plausible narrative is not an observation; a contradiction in generated text is not necessarily a contradiction in the world.

Automated scientific-discovery traditions already investigate hypothesis generation, experiment selection, and theory revision. DGML-IFL's research opportunity is to make the **discovery path itself** a reusable and auditable learning object, including negative branches and rejected hypotheses. That opportunity is not automatically novel; systems for experiment planning, automated discovery, and provenance already preserve portions of these processes.

**Required baseline:** hypothesis–experiment–revision without specialized Method Episode or Method Pattern memory. Test whether preserving discriminating failures helps later tasks more than storing only the final accepted hypothesis.

**Relevant starting points:** Popper, *The Logic of Scientific Discovery* (1959 English edition); King et al., *The Automation of Science* (2009); Langley et al., *Scientific Discovery: Computational Explorations of the Creative Processes* (1987).

## 5. Causal Diagnosis, Localization, and Counterfactuals

Residual Localization can mean several things: locating a mismatch in a specification, finding a missing variable, identifying a failed assumption, or inferring a causal mechanism. These are **not interchangeable**. A high-scoring residual may identify a symptom rather than a cause. In a causal domain, DGML-IFL should use explicit assumptions about confounding, interventions, and identifiability.

**Required baseline:** a diagnostic or causal model that receives the same candidate variables and evidence. Evaluate whether RIFL improves *intervention selection* and *out-of-distribution robustness*, not only post hoc explanatory coherence.

**Relevant starting points:** Pearl, *Causality* (2nd ed., 2009); Peters, Janzing, and Schölkopf, *Elements of Causal Inference* (2017).

## 6. Meta-Learning, Learning-to-Learn, and Adaptive Policies

Meta-learning explicitly studies how experience across tasks improves future learning. DGML-IFL therefore should not claim that learning methods, learning how to learn, or improving future adaptation are unprecedented. Its proposed distinction is the **representation and governance** of that adaptation: explicit residuals, evidence-gated method edits, Calling Path histories, and independently tested Method Patterns.

Comparison targets include optimization-based adaptation, metric-based meta-learning, learned optimizers, and contextual policy selection. Because some methods learn implicitly in parameters while DGML-IFL stores explicit episodes, experiments should compare not only accuracy but also data efficiency, inference cost, interpretability, auditability, and transfer failure modes.

**Required baseline:** a simple learned method selector or contextual bandit trained on the same task history, plus at least one practical meta-learning or fine-tuning baseline when feasible.

**Relevant starting points:** Finn, Abbeel, and Levine, *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks* (2017); Hospedales et al., *Meta-Learning in Neural Networks: A Survey* (2021).

## 7. Hierarchical Reinforcement Learning and Reusable Skills

Hierarchical reinforcement learning already represents reusable behavior through **options**, skills, subpolicies, and termination conditions. DGML-IFL's Method Units and recursive composition share this family resemblance. A Growing Method Graph should be evaluated against options-based or hierarchical planning methods rather than described as the first mechanism for compositional methods.

Potential distinctions worth testing are whether explicit residual annotations and evidence-gated structural edits help identify **when a skill should be split, merged, suspended, or retired**. Those benefits may come with significant overhead.

**Required baseline:** fixed skill library with learned selection; a hierarchical planner with no graph growth; a dynamic skill library without explicit RIFL evidence gates.

**Relevant starting points:** Sutton, Precup, and Singh, *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning* (1999); Bacon, Harb, and Precup, *The Option-Critic Architecture* (2017).

## 8. Program Synthesis, Inductive Logic Programming, and Procedure Induction

Program synthesis and inductive logic programming offer a particularly demanding comparison because they seek explicit, reusable structures whose behavior can be checked. A Method Pattern extracted from an episode may be no more than a textual heuristic unless it has a **typed interface, preconditions, invariants, expected effects, failure cases, and a verification protocol**.

DGML-IFL should test whether RIFL produces better candidate programs, more informative counterexamples, or more efficient search over methods. It should not conflate a Method Graph diagram with an executable or semantically validated program.

**Required baseline:** a fixed domain-specific-language search or program-synthesis system; a prompt-to-program approach; an induction method with counterexample-guided refinement where applicable.

**Relevant starting points:** Solar-Lezama et al., *Combinatorial Sketching for Finite Programs* (2006); Muggleton, *Inductive Logic Programming* (1991); Gulwani, Polozov, and Singh, *Program Synthesis* (2017 survey chapter).

## 9. Case-Based Reasoning, Episodic Memory, and Retrieval

Case-based reasoning has long organized reasoning as **retrieve, reuse, revise, retain**. This is an especially close predecessor to Method Episode Memory. DGML-IFL must show that storing the *path of method discovery* has value beyond retrieving similar solved cases, solution rationales, or failure annotations.

Fair comparisons must equalize memory capacity, retrieval quality, task exposure, and indexing cost. A path-rich memory containing more tokens than an answer-only memory is not a clean demonstration of path-specific value. Include a **matched-token compressed trace** and a **matched-information case record**.

**Required baseline:** answer-only retrieval, conventional case-based retrieval, full execution-trace retrieval, and a compressed failure-aware case memory.

**Relevant starting points:** Aamodt and Plaza, *Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches* (1994); Schank, *Dynamic Memory* (1982).

## 10. Process Supervision, Self-Correction, and Agent Reflection

Process supervision evaluates intermediate steps rather than only final answers. Tool-using agents and reflection-oriented systems also record action–observation sequences, critique failures, and revise plans. These are direct comparison targets for DGML-IFL's explicit Calling Path and falsification loop.

A central risk is **self-verification illusion**: an LLM may endorse a counterexample that it also invented. Independent checkers, executable tests, held-out labels, external measurements, and provenance separation are essential where feasible. Longer reasoning traces may improve some outcomes while degrading others through error propagation or spurious rationalization.

**Required baseline:** same-model self-reflection; a tool-using agent with full trace memory; process-supervised critique when accessible; an independently verified RIFL variant. Track verifier cost separately.

**Relevant starting points:** Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models* (2023); Shinn et al., *Reflexion: Language Agents with Verbal Reinforcement Learning* (2023); Lightman et al., *Let's Verify Step by Step* (2023); Madaan et al., *Self-Refine: Iterative Refinement with Self-Feedback* (2023).

## 11. Continual Learning, Structural Growth, and Memory Management

Growing Method Graphs resemble approaches in continual learning that add, select, or preserve capabilities over time. More structure can reduce interference but also increase search cost, stale-rule exposure, and accidental reinforcement of mistakes. The research target is **net utility**, not graph size.

Evaluate growth under changing task distributions, conflicting episodes, and stale evidence. Test deletion, suspension, rollback, provenance retention, and rediscovery after invalidation. Compare against a fixed-size library, recency-weighted retrieval, and budgeted memory replacement.

**Relevant starting points:** Parisi et al., *Continual Lifelong Learning with Neural Networks: A Review* (2019); Kirkpatrick et al., *Overcoming Catastrophic Forgetting in Neural Networks* (2017).

## 12. Workflow Provenance, Process Mining, and Reproducibility

Calling Paths also resemble workflow traces, execution provenance, event logs, and process-mining records. Such systems can reconstruct **what happened**, but that is not automatically equivalent to learning **which method should be used next**. The additional scientific question is whether a representation of a path, including rejected branches, supports predictive selection and transfer.

**Required baseline:** a conventional event-log and retrieval system with the same observability. Test whether typed Method Episodes provide incremental future-task benefit beyond provenance alone.

**Relevant starting points:** van der Aalst, *Process Mining: Data Science in Action* (2016); Moreau et al., *PROV-DM: The PROV Data Model* (W3C Recommendation, 2013).

## 13. Relation to the Existing Structural Intelligence Program

The following are **internal conceptual dependencies**, not independent empirical baselines:

| SI program | Relationship proposed for DGML-IFL | Verification boundary |
|---|---|---|
| SIF / UCPSF | Localization, control-plane governance, and scoring structures | Integration is conceptual until interfaces and tests are implemented |
| AQSI | Autonomous generation and selection of consequential questions | Question quality and future utility require controlled comparisons |
| CDE / D-BTP | Bounded structural changes, branching, rollback, and search | Method-graph edits must obey their own invariants and termination contracts |
| WE-SIO / OCSRE | Object-centric representations, state, evidence, and computation | A common schema does not establish semantic or performance equivalence |
| UIERU / ISGFTR | Method transfer, receiving agents, and Collective Relay | A received pattern is not proven useful until independently retested |
| SCI-CON / method-learning research | Broader questions about agency, self-modeling, and learning processes | No inference about consciousness follows from method-learning behavior |

Repository cross-references: [DGML-IFL-003](research/DGML-IFL-003-LLM-SI-Implicit-Explicit-Method-Intelligence.md), [DGML-IFL-005](research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md), [EXT-001](extensions/EXT-001-Evolving-Control-Planes-and-Scoring-Trees.md), [EXT-002](extensions/EXT-002-Growing-Method-Graphs-and-Servo-Branching.md), [EXT-003](extensions/EXT-003-Recursive-Method-Learning-and-Collective-Relay.md), [EXT-004](extensions/EXT-004-Method-Residuals-and-Autonomous-Questioning.md), and [EXT-005](extensions/EXT-005-Residual-Intelligence-as-a-Service.md).

## 14. Shared Experimental Baseline Ladder

The following labels provide a **common comparison vocabulary** across the three CASEs and the Extensions. They are experiment arms, not claims that corresponding software already exists.

| Arm | Description | Controls / interpretive purpose |
|---|---|---|
| **B0** | Task-appropriate simple rule, checklist, or non-LLM heuristic | Establish an inexpensive floor |
| **B1** | Fixed LLM, direct answer or standard prompt | Establish unstructured model capability |
| **B2** | Same LLM with generic iterative critique or reflection | Separate generic extra reasoning from RIFL |
| **B3** | Same LLM with fixed structured questions or active-learning policy | Test whether residual-specific question selection adds value |
| **B4** | RIFL loop with no persistent cross-task memory | Isolate within-task control effects |
| **B5** | RIFL with answer-only or case-based memory | Control for retrieval and accumulated examples |
| **B6** | RIFL with full Calling Path / Method Episode memory | Test the marginal value of path representation |
| **B7** | RIFL with independently validated Method Patterns | Test generalization beyond episode retrieval |
| **B8** | B7 plus bounded graph/control evolution or Collective Relay | Test incremental structural or cross-agent benefit |

**Mandatory fairness:** Match task sets, information access, model versions, retrieval corpus, tool permissions, training exposure, token/compute limits, wall-clock or monetary budgets where possible, and independent evaluation. If perfect matching is impossible, report all differences and include a **cost–quality frontier**, not a single headline score.

### 14.1 Targeted ablations

- **No localization:** replace targeted residual selection with generic critique.
- **No question prioritization:** use fixed order or random eligible questions.
- **No external evidence gate:** allow self-assessed counterexamples; measure unsupported revisions.
- **No failure branches:** retain only successful paths.
- **No path order:** store the same events as an unordered bag; test whether sequence matters.
- **No graph edits:** hold method topology fixed.
- **No memory compression:** measure storage and retrieval trade-offs.
- **No independent promotion:** permit unverified patterns; measure contamination.
- **No relay:** retain learning within the originating agent.

Each ablation must have a declared prediction and a plausible null outcome. Avoid post hoc reinterpretation of any improvement as evidence for every DGML-IFL component.

## 15. Evaluation Metrics and Statistical Discipline

| Construct | Candidate metrics | Important confounders |
|---|---|---|
| Current-task quality | Correctness, defect recall/precision, verified issue yield | Judge bias, test leakage, longer deliberation |
| Question quality | Discriminative value, decision-changing rate, evidence yield per cost | Question pool difficulty, oracle availability |
| Localization | Time/queries to identify validated residual, localization precision | Hidden ground truth, ambiguous causal structure |
| Evidence discipline | Unsupported claim rate, false counterexample rate, verification latency | Shared model as proposer and judge |
| Future method choice | Regret, held-out task utility, method-selection accuracy | Training/test overlap, task family shift |
| Path-memory benefit | Gain over equal-token answer/case memory, retrieval hit quality | More memory, better indexing, answer leakage |
| Structural evolution | Net utility per edit, rollback rate, complexity-adjusted gain | Unbounded search and tuning |
| Transfer / Relay | Receiver-side gain, failure rate, scope violation, reproducibility | Shared prompts, shared training, hidden adaptation |
| Operational cost | Tokens, tool calls, latency, human review, storage, maintenance | Hidden verifier or annotation costs |

**Analysis protocol:** Pre-register primary outcomes, task splits, and stopping rules. Report paired uncertainty intervals, repeated seeds where stochasticity matters, negative cases, multiple-comparison handling, and effect sizes. Use task-family-level splits for transfer claims. A within-family improvement cannot automatically be generalized to other domains.

## 16. Case-Specific Comparative Designs

### 16.1 CASE-001 — PRD/ERD engineering meetings

Compare ordinary meetings, fixed checklists, generic LLM critique, structured active questioning, RIFL without memory, RIFL with answer-only memory, and RIFL with path memory. Primary outcomes: independently verified critical omissions discovered, downstream rework prevented, review time, and unsupported issue rate. Use blinded reviewers and seeded or retrospectively confirmed defects. Avoid scoring verbosity as defect discovery.

**Critical comparison:** Does a learned *question-selection method* reduce future missed requirements, or merely produce more comments?

### 16.2 CASE-002 — Card Counting to Patterns Counting

Compare scalar counts, exact remaining-deck composition, candidate sequence-pattern features, and complexity-matched predictive/decision models. Under an ideal uniformly shuffled finite deck, **the exact remaining composition is sufficient for the distribution of the next card**; historical order cannot supply additional conditional predictive information about that next card. A pattern may still be useful as a **compressed representation**, as a feature for a different target or decision, or when a verified non-exchangeable process is present. These are distinct hypotheses.

Use permutation tests, held-out simulation seeds, calibration, and exact-state baselines. Do not infer a novel predictive signal from improvements against a lossy count baseline. Separate predictive information, decision value, and computational efficiency. The purpose is **method discovery and falsification**, not wagering advice or a claim of profitable play.

### 16.3 CASE-003 — Investment-model iterative falsification

Compare fixed models, simple transparent benchmarks, generic LLM analysis, iterative critique, RIFL without memory, and RIFL with independently validated method memory. Use point-in-time data, time-ordered splits, transaction costs, survivorship-bias checks, realistic execution assumptions, and multiple-testing controls. Distinguish improved research discipline from improved risk-adjusted returns.

**Critical comparison:** Does the procedure identify model failure modes and improve future decisions after all information and research costs, or does it simply rationalize historical outcomes? No expected investment outperformance is asserted.

## 17. Priority Experiments for a Lightweight Research Team

| Priority | Experiment | Minimum feasible comparison | Go / no-go interpretation |
|---|---|---|---|
| P0-A | PRD/ERD consequential question selection | B2 vs B3 vs B4 | Proceed if independently verified yield improves at matched cost |
| P0-B | Calling Path memory ablation | B5 vs B6, equal tokens and retrieval | Proceed only if path-specific gains survive controls |
| P0-C | Pattern information sufficiency | Scalar count vs exact composition vs patterns | Reject incremental-information claims absent conditional gain |
| P1-A | Method Pattern promotion | B6 vs B7 on unseen tasks | Promote only after repeated held-out improvement |
| P1-B | Control-plane / graph evolution | B7 vs B8 with complexity penalty | Retain evolution only if net benefit exceeds overhead |
| P2-A | Cross-agent Relay | Originator vs independent receiver | Claim transfer only after receiver-side replication |
| P3-A | RISL service evaluation | Embedded workflow vs service API | Measure portability, governance, latency, and net cost |

The initial experiments should be small enough to fail clearly. A failed P0 experiment is a useful research result and may justify revising the architecture before further investment.

## 18. Novelty Claims: Permitted and Prohibited Wording

**Permitted at v0.1.0:**

- “DGML-IFL proposes an integration of residual-centered questioning, evidence-gated method revision, explicit Calling Path memory, and controlled method transfer.”
- “The repository specifies experiments intended to test whether path-level memory adds value beyond answer-only and case-based memory.”
- “The proposed architecture is related to active learning, meta-learning, case-based reasoning, process supervision, and hierarchical planning.”

**Not permitted without further evidence:**

- “DGML-IFL is the first method-learning system.”
- “LLMs already learn methods internally by the exact DGML-IFL algorithm.”
- “RIFL guarantees better reasoning or investment returns.”
- “Patterns Counting adds predictive information beyond a sufficient state representation.”
- “A recorded path, larger graph, or successful Relay proves general intelligence or consciousness.”
- “A conceptual integration has been validated by implementation.”

## 19. Related-Work and Baseline Maintenance Protocol

1. Record bibliographic details from primary publisher, institutional, or archival sources before a formal release.
2. Classify each comparison as conceptual precedent, directly comparable implementation, or evaluation methodology.
3. Maintain a **novelty challenge log**: when a prior method already supplies a claimed mechanism, narrow the claim rather than renaming the mechanism.
4. Preserve exact experimental configurations, prompt templates, model versions, seeds, data splits, verifier roles, and cost records.
5. Keep negative outcomes and failed transfer attempts in the Method Episode / evidence registry.
6. Review new related work at release time; this curated list is not a claim of exhaustive coverage through November 2026.
7. For every promoted Method Pattern, state what competing approach was tested and what was not.

## 20. Selected References and Reading Pointers

The references below are **selected foundational and representative works**, not an exhaustive 2026 literature search. Titles, publication years, and identifiers should be checked before scholarly submission; links are provided where well established.

### Query selection, experimental design, and causal reasoning

- Settles, B. (2009). *Active Learning Literature Survey*. University of Wisconsin–Madison, Computer Sciences Technical Report 1648. [Survey PDF](https://burrsettles.com/pub/settles.activelearning.pdf).
- MacKay, D. J. C. (1992). “Information-Based Objective Functions for Active Data Selection.” *Neural Computation*, 4(4), 590–604.
- Lindley, D. V. (1956). “On a Measure of the Information Provided by an Experiment.” *Annals of Mathematical Statistics*, 27(4), 986–1005.
- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference*, 2nd ed. Cambridge University Press.
- Peters, J., Janzing, D., & Schölkopf, B. (2017). *Elements of Causal Inference*. MIT Press.

### Scientific discovery and theory revision

- Popper, K. (1959). *The Logic of Scientific Discovery* (English edition). Hutchinson.
- Langley, P., Simon, H. A., Bradshaw, G. L., & Zytkow, J. M. (1987). *Scientific Discovery: Computational Explorations of the Creative Processes*. MIT Press.
- King, R. D., et al. (2009). “The Automation of Science.” *Science*, 324, 85–89.

### Meta-learning, hierarchical methods, and synthesis

- Finn, C., Abbeel, P., & Levine, S. (2017). “Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks.” *ICML*. [arXiv:1703.03400](https://arxiv.org/abs/1703.03400).
- Hospedales, T. M., et al. (2021). “Meta-Learning in Neural Networks: A Survey.” *IEEE TPAMI*. [arXiv:2004.05439](https://arxiv.org/abs/2004.05439).
- Sutton, R. S., Precup, D., & Singh, S. (1999). “Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning.” *Artificial Intelligence*, 112(1–2), 181–211.
- Bacon, P.-L., Harb, J., & Precup, D. (2017). “The Option-Critic Architecture.” *AAAI*. [arXiv:1609.05140](https://arxiv.org/abs/1609.05140).
- Muggleton, S. (1991). “Inductive Logic Programming.” *New Generation Computing*, 8, 295–318.
- Solar-Lezama, A., et al. (2006). “Combinatorial Sketching for Finite Programs.” *ASPLOS*.
- Gulwani, S., Polozov, O., & Singh, R. (2017). “Program Synthesis.” *Foundations and Trends in Programming Languages*.

### Case memory, agent traces, and process verification

- Aamodt, A., & Plaza, E. (1994). “Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches.” *AI Communications*, 7(1), 39–59.
- Schank, R. C. (1982). *Dynamic Memory: A Theory of Reminding and Learning in Computers and People*. Cambridge University Press.
- Yao, S., et al. (2023). “ReAct: Synergizing Reasoning and Acting in Language Models.” *ICLR*. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629).
- Shinn, N., et al. (2023). “Reflexion: Language Agents with Verbal Reinforcement Learning.” *NeurIPS*. [arXiv:2303.11366](https://arxiv.org/abs/2303.11366).
- Lightman, H., et al. (2023). “Let's Verify Step by Step.” [arXiv:2305.20050](https://arxiv.org/abs/2305.20050).
- Madaan, A., et al. (2023). “Self-Refine: Iterative Refinement with Self-Feedback.” *NeurIPS*. [arXiv:2303.17651](https://arxiv.org/abs/2303.17651).

### Continual learning and provenance

- Parisi, G. I., et al. (2019). “Continual Lifelong Learning with Neural Networks: A Review.” *Neural Networks*, 113, 54–71.
- Kirkpatrick, J., et al. (2017). “Overcoming Catastrophic Forgetting in Neural Networks.” *PNAS*, 114(13), 3521–3526.
- van der Aalst, W. (2016). *Process Mining: Data Science in Action*, 2nd ed. Springer.
- Moreau, L., et al. (2013). *PROV-DM: The PROV Data Model*. W3C Recommendation. [W3C](https://www.w3.org/TR/prov-dm/).

## 21. Explicit Leftovers and Open Comparative Questions

- **L-001:** Which existing systems already retain failure-aware, typed, reusable method-discovery paths under equivalent names?
- **L-002:** How should one measure *method novelty* separately from problem novelty and representation novelty?
- **L-003:** Can a fair equal-information baseline be built for free-form Calling Paths without destroying their structure?
- **L-004:** What is the smallest independent evidence verifier that avoids self-confirmation bias?
- **L-005:** When does active-learning information gain outperform residual-weighted decision value?
- **L-006:** Are Method Graph edits more useful than a fixed library with a sufficiently strong selector?
- **L-007:** What failure-path details survive compression while preserving transfer benefit?
- **L-008:** How much benefit survives across unrelated task families and independent receiving models?
- **L-009:** What are the security, privacy, intellectual-property, and provenance constraints of Collective Relay?
- **L-010:** Which claims need revision after a systematic review of post-2023 agent-memory and method-learning work?
- **L-011:** How should RISL's incremental service overhead be separated from its governance benefits?
- **L-012:** What evidence would warrant abandoning the explicit path-memory hypothesis entirely?

These leftovers are part of the research contract. They should remain visible until independently addressed, not silently reclassified as solved by the existence of an architecture document.

## 22. Conclusion

DGML-IFL sits at the intersection of mature research traditions rather than outside them. Its defensible near-term agenda is **comparative experimental science**: isolate the incremental value of residual localization, consequential questions, independently verified counterexamples, Calling Path memory, and evidence-governed method evolution. Strong baselines and negative results are essential. If the integration fails to outperform simpler alternatives, the research should contract accordingly. If it succeeds on future tasks and independent transfers, the evidence—not the vocabulary—will justify stronger claims.

---

## Document Governance

- **Owner:** DGML-IFL research repository.
- **Release:** v0.1.0; research proposal and comparative evaluation plan.
- **Authors:** Sizhe Tan & GPT-Obot.
- **License:** Apache-2.0.
- **Change policy:** Add references with source verification; revise comparison claims when prior art is identified; record experiment configurations and negative results; never silently promote hypotheses into established findings.
- **Next linked artifacts:** `STRUCTURAL-CLAIMS-REGISTRY.md`, `CHANGELOG.md`, and the release metadata package.
