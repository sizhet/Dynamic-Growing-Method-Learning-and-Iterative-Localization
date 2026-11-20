# RP-001 — Bottom-Up Method Learning and Capability Transfer

**Parent research:** Dynamic-Growing-Method-Learning-and-Iterative-Localization (DGML-IFL)  
**Type:** Research Delta / Bottom-up Demonstration / Relay Piece  
**Version:** 0.1.0  
**Date:** 2026-11-20  
**Authors:** Sizhe Tan & GPT-Obot  
**Status:** Exploratory; conceptual examples and hypotheses, not experimentally validated  
**License:** Apache-2.0

## Abstract

This Relay Piece develops an engineering interpretation of Dynamic-Growing Method Learning and Iterative Localization (DGML-IFL). Rather than introducing a new standalone framework, it records a research increment: a six-Brain-Unit learning loop; a bottom-up example of evolving a global CCC computation into a multi-center method; a distinction between problem-solving and method-learning loops; a model of capability extension, directional transfer tension, and pre-execution confidence; and a path from discipline-specific per-node knowledge to callable, composable intelligence. The central claim is deliberately testable: a system learns a reusable *method* only when an execution experience is abstracted into a conditional, executable, verifiable, and transferable method or method-selection policy. The CCC example is illustrative and does not claim a tested implementation or an independently specified CCC mathematical definition.

## 1. Purpose, Scope, and Research Delta

DGML-IFL concerns the growth of methods through iterative localization, design, execution, validation, and evidence-preserving updates. This RP-001 records a bottom-up clarification of its mechanism, not a replacement of the parent research baseline.

The principal deltas are:

- **D1 — Six-Brain-Unit engineering loop:** method registry, object representation, solution design, implementation, validation, and learning update.
- **D2 — CCC method-structure evolution:** a user-observed mismatch triggers the search for a structural transformation rather than only parameter tuning.
- **D3 — Two coupled loops:** solving a particular problem is distinguished from learning a reusable method.
- **D4 — Capability extension and tension:** method selection is informed by the distance between validated experience and new task requirements.
- **D5 — Confidence-guided probing:** low-cost simulations, unit tests, and pilots update pre-execution assessments.
- **D6 — Method-and-Path Intelligence:** the learned asset includes executable calling paths, applicability conditions, and revision policies, not only algorithm nodes.
- **D7 — Callable disciplinary knowledge:** established methods from operations research, management science, decision theory, and engineering can become interoperable components in a larger learning system.

All claims of broad generality remain hypotheses until tested across independent task families.

## 2. Six Brain Units: A Functional Contract

A Brain Unit (BU) denotes a functional role, not a required neural network, model instance, or process boundary. A single LLM may contribute to several units; each unit may also use SI methods, deterministic code, databases, simulation, and human expertise.

| Unit | Function | Primary inputs | Outputs / evidence |
|---|---|---|---|
| **BU-1: Method Registry and Response** | Express, index, retrieve, version, and expose known methods and APIs | Methods, histories, contracts, queries | Candidate methods, dependencies, applicability envelopes |
| **BU-2: Object Slicing and Granularity** | Represent the task's objects, metrics, relationships, missingness, and uncertainty | Raw problem and observations | Typed, inspectable problem representation |
| **BU-3: Solution Recommendation and Design** | Localize the task, retrieve candidates, analyze gaps, propose structural deltas, score and plan | Problem representation, registry, constraints | Ranked candidates, rationales, design contracts, pre-execution evidence |
| **BU-4: Engineering / Real-World Implementation** | Implement and execute a candidate, handling bounded local gaps | Design, tools, environment | Code, artifacts, traces, resource usage |
| **BU-5: Validator** | Check correctness, requirements, invariants, risk, and evidence quality | Specifications, outputs, baselines | Accept/reject/conditional decision, failure localization |
| **BU-6: Learning Update** | Consolidate accepted and rejected evidence, abstract reusable methods and policies | Execution traces, validation outcomes | Cases, rules, methods, paths, scoring updates, residuals |

The functional cycle is **BU-1 → BU-2 → BU-3 → BU-4 → BU-5 → BU-6 → BU-1**, with feedback from any stage to earlier stages when assumptions fail. BU-2 may be bypassed *only* when a sufficiently specified, validated object representation is already available.

### 2.1 Cross-unit invariants

1. **Spec-first:** a candidate must identify inputs, outputs, assumptions, invariants, and acceptance criteria before full implementation.
2. **Conformance before runtime:** executable artifacts must satisfy their declared interface and basic tests before operational deployment.
3. **Explicit leftovers:** unresolved gaps, missing data, and untested conditions remain visible.
4. **Evidence provenance:** every score, result, and method update should identify its supporting evidence and version.
5. **No silent validator relaxation:** method changes must not automatically rewrite the criteria used to judge them.
6. **Reversible evolution where feasible:** experimental methods should be isolated, versioned, and rollback-capable.

## 3. Bottom-Up Example: Unknown Metric Structures and CCC

### 3.1 Initial conditions

Assume an unknown population of metric structures is represented by a SQL table containing object identifiers, metric values, structural relations, and explicit missingness indicators. The example assumes the representation is adequate; validating that assumption remains a separate concern of BU-2.

The task is to generate or strengthen a method for computing **CCC**, treated here as a named domain computation. This Relay Piece intentionally does not invent a universal mathematical definition of CCC. Any implementation must bind the symbol to a domain-specific formal specification before correctness claims are made.

### 3.2 Iteration A: a global CCC method

BU-3 searches the method registry and related knowledge, localizes the requirements, identifies a suitable global method, and evaluates adaptation gaps. BU-4 implements it; BU-5 validates it against the *initial* specification; BU-6 records the method, conditions, traces, and outcome.

Symbolically:

$$
M_0(X)=\mathrm{CCC}_{\mathrm{global}}(X).
$$

This may produce a single integrated, visually pie-like result. Passing the initial validator does **not** prove that the representation captures every relevant structure of the underlying population.

### 3.3 Iteration B: user feedback reveals a structural gap

The user observes that the global output appears to be a single pie, while the domain calls for several centers and multiple local pies. This feedback is not necessarily a numerical bug; it may expose a missing structural requirement or a mismatch between the model and the phenomenon.

BU-3 now considers at least three alternatives:

- **A:** tune parameters of the global CCC method;
- **B:** use metric clustering to identify centers, compute local CCC results, and preserve inter-cluster relations;
- **C:** design a new multi-center CCC formulation from first principles.

The recommended *candidate*, subject to probing, is B if clustering assumptions, CCC semantics, and expected cost support it. The structural transformation is:

$$
\mathcal C=\mathrm{Cluster}(X;d,\theta),\qquad
Y_i=\mathrm{CCC}(X_i),\qquad
M_1(X)=\mathrm{Integrate}(\{Y_i\},R).
$$

Here $d$ is an appropriate metric or similarity rule, $\theta$ controls clustering, $X_i$ are local groups (possibly overlapping if the domain permits), and $R$ represents relationships between groups. **Integrate** need not collapse the result back to a single pie; it can preserve multiple CCCs and their relations.

The transformation is a *candidate method composition*, not proof of novelty or correctness. Its value depends on whether the resulting CCC retains the domain's required semantics.

### 3.4 Validation and counterexamples

A meaningful validator should test whether:

- known multi-center synthetic cases recover their relevant structures;
- single-center data are not spuriously fragmented;
- missingness and metric scaling do not create misleading clusters;
- clustering is stable under justified perturbations;
- local CCC computations preserve their declared invariants;
- overlap, outliers, and inter-center relations are handled explicitly;
- the new method improves task-relevant criteria against the global baseline, with measured cost.

A pleasing visualization alone is insufficient evidence. The output must satisfy independent structural and domain requirements.

## 4. Two Coupled Loops: Solving versus Learning

**Inner loop — Problem-Solving:** represent → localize → propose → score → execute → validate → retry or accept. Its objective is to solve the current instance.

**Outer loop — Method-Learning:** collect evidence → abstract a conditional method or policy → test generalization → register/version → retrieve and adapt on future tasks. Its objective is to improve future problem-solving capability.

**Problem solved ≠ Method learned.** A successful one-off implementation is a *case*. A reusable method additionally requires a clear applicability envelope, an executable or reconstructible path, validation evidence, and a policy for recognizing when to apply it. A method can be registered as **experimental** before cross-task transfer is demonstrated; it should not be labeled **validated transferable** without such evidence.

The learning artifacts may be organized into four levels:

| Level | Learned asset | Example |
|---|---|---|
| L1: Case | An instance, decision, outcome, and trace | A successful CCC multi-center run |
| L2: Rule | A conditional preference or exclusion | Probe decomposition when global structure is inadequate |
| L3: Method / Path | A callable composition with contracts | Cluster → Local CCC → Integrate |
| L4: Meta-method | A policy for generating and evaluating methods | Identify structural gap → propose decomposition → run low-cost probes → validate transfer |

These levels describe evidence and abstraction, not a proven universal hierarchy of intelligence.

## 5. Capability Extension, Tension, and Transfer

A central selection problem is estimating whether a method validated in one region of problem space can extend to a new task. This resembles hiring an engineer: prior work is evidence, while interviews, technical tests, and small trial projects improve decisions without requiring an optimal prediction.

For a candidate method $M$ and problem $P$, define a feature representation of **transfer tension**:

$$
\mathbf T(M,P)=\bigl(d_{\rm structure},d_{\rm assumptions},d_{\rm data},d_{\rm resources},d_{\rm interface}\bigr).
$$

A weighted scalar $T=w^\top\mathbf T$ may be useful for ranking, but it loses directional and contextual information. The weights and distance functions must be learned or justified and should not be assumed universal.

A capability-extension model can use validated execution history $H_M$, adaptation plan $\Delta$, and uncertainty descriptors $U$:

$$
\widehat p_{\rm success}=g(M,P,\Delta,\mathbf T,H_M,U).
$$

This quantity is a **calibrated probability** only if tested against observed outcomes with appropriate calibration procedures. An arbitrary compatibility score is not a probability. Track separately:

- estimated probability of satisfying a specified acceptance test;
- uncertainty or confidence interval in that estimate;
- expected engineering value, cost, and risk;
- expected learning or information value of a probe.

Transfer is potentially directional: moving from A to B may be easier than B to A. An intermediate method C can sometimes reduce adaptation cost even when direct A → B transfer is difficult. This motivates a **Directional Capability Transfer Field** as a research hypothesis, not an established law.

## 6. Pre-Execution Confidence through Low-Cost Probing

Pre-execution confidence need not be fixed at design time. It can evolve before full deployment:

$$
C_0\xrightarrow{\rm retrieval}C_1
\xrightarrow{\rm gap\ analysis}C_2
\xrightarrow{\rm simulation}C_3
\xrightarrow{\rm pilot}C_4.
$$

A probe may be a synthetic case, boundary-condition test, simulator run, partial implementation, benchmark, or controlled pilot. Its role is to cheaply reduce uncertainty about candidate methods.

A useful sequential decision rule is to select a probe $a$ with favorable **expected value of information** relative to its cost:

$$
a^*=\arg\max_a\bigl[\mathrm{EVI}(a)-\lambda\mathrm{Cost}(a)\bigr].$$

This is a proposed decision template; EVI must be defined relative to the downstream decision, loss function, and plausible outcome distribution. A cheap probe is valuable only when its result can change a consequential decision.

For CCC, candidate probes include: (i) synthetic single- versus multi-center datasets, (ii) missingness sensitivity, (iii) cluster-count stability, and (iv) local CCC semantic conformance. These precede full engineering investment and can alter candidate ranking.

**Selection-bias caution:** if only high-scoring candidates are tested, the learned tension model may never receive evidence about lower-ranked methods. Use bounded exploration, recorded non-selections, and held-out evaluations where feasible.

## 7. Method-and-Path Intelligence

A node is a method component; a path specifies how components are selected, sequenced, conditioned, retried, and terminated. A method-learning system should therefore store both **nodes** and **calling paths**.

An illustrative path record might contain:

```yaml
method_id: multi-center-ccc-composition
status: experimental
inputs: [metric_table, missingness_schema, ccc_specification]
preconditions:
  - metric semantics and missingness handling are defined
  - clustering is admissible under the domain specification
steps:
  - diagnose_global_structure
  - propose_and_probe_clustering
  - compute_local_ccc
  - preserve_inter_cluster_relations
  - validate_against_independent_requirements
fallbacks:
  - global_ccc_baseline
  - request_specification_revision
outputs: [local_ccc_results, relations, validation_report]
evidence: [synthetic_tests_pending, transfer_tests_pending]
```

The Registry should capture failure cases, not only successes. A rejected clustering method under nonrandom missingness can later inform applicability checks or trigger a missingness diagnostic. Method consolidation should merge duplicates, preserve meaningful alternatives, and retire unsupported variants without erasing provenance.

## 8. Human Participation and Bounded Autonomy

Humans can be treated as a specialized Brain Unit for specification, evaluation, and oversight. Increasing automation can progressively reduce *mandatory* human intervention in well-tested, bounded tasks. However, simply assigning humans an artificially prohibitive scoring cost can cause unsafe avoidance of necessary review.

A safer progression is:

1. **Human-guided:** humans identify key gaps and approve high-impact changes.
2. **Human-on-demand:** the system handles routine method learning and escalates uncertainty, out-of-domain conditions, and risk.
3. **Bounded autonomous:** the system independently generates and updates methods within validated operating limits, with audit, rollback, and stop mechanisms.

The boundary should be determined by observed performance, calibrated uncertainty, impact, and reversibility, not by a blanket claim that human judgment has become unnecessary.

## 9. From PER-NODE Knowledge to Callable Intelligence

Operations research, management science, decision theory, industrial engineering, and related fields already contain extensive mature methods: optimization, scheduling, Bayesian decision-making, simulation, inventory control, reliability analysis, and organizational learning. These fields are not merely collections of disconnected nodes; many already have integrated theoretical and software systems.

The new opportunity is to expose disciplinary methods as **callable, composable, verifiable, and evolvable capabilities** across problem and organizational boundaries.

A practical progression is:

**Know-how → Contracted executable method → Composable calling path → Evidence-guided method evolution.**

The value of an integrated system is not determined solely by the quality of individual nodes. Interface compatibility, data provenance, scheduling, feedback, incentives, and validation govern system behavior. This motivates three complementary research objects:

- **Node Intelligence:** what a component can do and under what assumptions;
- **Path Intelligence:** how components are composed and coordinated to solve a task;
- **System Evolution Intelligence:** how nodes, paths, and selection policies are changed in response to evidence.

The proposed role of DGML-IFL is not to replace established disciplinary knowledge, but to study its discovery, integration, testing, adaptation, and relay.

## 10. Engineering Interfaces to Related SI Research

The following are proposed interfaces, not claims of completed interoperability:

| Research direction | Potential contribution to RP-001 |
|---|---|
| **SIF** | Functional organization and control interfaces for Brain Units |
| **WE-SIO / OCSRE** | Object-centric representation, metric structures, missingness, and computation contracts |
| **CDE** | Search over method-structure deltas, reversible candidate evolution, and constraints |
| **Scoring Tree / Weak Evidence** | Candidate ranking, uncertainty decomposition, and evidence accumulation |
| **AQSI** | Generation of probes and discriminating questions |
| **UTN** | Calling paths, dependency structures, and execution trace governance |
| **UIERU / Relay** | Method packaging, transfer, reuse, and collective learning |
| **ISGFTR** | Hypotheses about capability spillover and cross-domain transfer |

A key engineering challenge is to make interfaces precise enough for independent implementation and conformance testing while keeping the method registry open to new method families.

## 11. Testable Hypotheses and Minimum Viable Experiment

### H1 — Reusable method memory improves transfer

Compared with no memory or case-only memory, a registry storing executable paths, preconditions, and failure boundaries will improve held-out task success or reduce verified engineering cost on a family of related problems.

### H2 — Structural-gap localization improves candidate quality

Explicitly distinguishing structural mismatch from parameter mismatch will reduce wasted parameter-tuning attempts when the underlying solution topology must change.

### H3 — Low-cost probing improves method-selection efficiency

Sequential, information-aware probes will achieve equal or better validated outcomes per unit of total engineering cost than static one-shot candidate ranking.

### H4 — Directional tension features improve transfer prediction

Models using directional, structured transfer features will outperform a similarity-only baseline in calibrated prediction of success, cost, or adaptation steps on held-out tasks.

### H5 — Path memory adds value beyond node availability

With identical method nodes available, systems that retain and retrieve validated calling paths will outperform systems that must recompose every workflow from scratch.

### Minimum experiment

1. Specify CCC formally for a chosen domain and define independently verifiable single- and multi-center test cases.
2. Implement a global CCC baseline and a metric-clustering component with fixed API contracts.
3. Introduce a structural mismatch requiring multi-center output; record candidate generation and selection.
4. Compare parameter tuning, method composition, and alternative baseline methods.
5. Run low-cost probes, then a full validator with hidden or held-out cases.
6. Save accepted and rejected traces, applicability conditions, and the candidate path.
7. Present a new dataset with different center counts, noise, and missingness patterns, without repeating the original human hint.
8. Compare **no memory**, **case memory**, and **method-and-path memory** under matched compute and tool budgets.

**Metrics:** task success against an independent specification; semantic correctness; calibration (e.g., Brier score where probabilistic labels are valid); search/implementation cost; probe cost; false acceptance; transfer performance; robustness to missingness; and human interventions. Report failure cases and confidence intervals where sample sizes permit.

**Falsification conditions:** if method-and-path memory yields no robust advantage under fair budgets, if the learned tension model is poorly calibrated, or if decomposition improves appearance while harming semantic validity, the corresponding claims must be narrowed or rejected.

## 12. Open Residuals and Relay Opportunities

**R-01 — CCC formalization.** What exactly does CCC mean in the target domain, and which invariants survive local decomposition?

**R-02 — Method novelty.** How should systems distinguish parameter tuning, known composition, domain adaptation, and genuinely new algorithmic principles?

**R-03 — Confidence calibration.** Which evidence supports probabilistic confidence, and how can calibration survive distribution shift?

**R-04 — Directional tension.** How can a transfer field be learned without imposing unjustified metric symmetry or scalar collapse?

**R-05 — Validator independence.** How should the validator evolve without self-confirmation or reward hacking?

**R-06 — Method registry growth.** What are principled rules for consolidation, pruning, versioning, and rollback?

**R-07 — Negative evidence.** How should failed candidates and unexecuted alternatives be represented without distorting transfer estimates?

**R-08 — Human autonomy boundary.** Which measurable thresholds justify reduced human review in each risk class?

**R-09 — Cross-domain relay.** Which minimal contracts permit a method learned in one domain to be safely tested in another?

**R-10 — Learning-to-learn.** Can a system improve its *probe-selection and method-generation policy* independently of improving a particular method?

Each residual is a possible handoff to a future Relay Piece, experimental repository, or formal extension. None requires rewriting the parent DGML-IFL baseline immediately.

## 13. Evidence Status and Claim Discipline

| Claim | Present status | Required next evidence |
|---|---|---|
| Six Brain Units form a coherent engineering decomposition | Architectural proposal | Interface specification and executable prototype |
| Multi-center CCC can arise from clustering + local CCC | Conceptual candidate | Formal CCC semantics and empirical comparison |
| Solving an instance differs from learning a transferable method | Operational distinction | Held-out transfer and ablation tests |
| Capability tension supports pre-execution scoring | Hypothesis | Calibrated historical outcomes and prospective evaluation |
| Probing can improve candidate selection | Hypothesis supported by general decision-theoretic motivation | Controlled cost-benefit experiment in DGML-IFL |
| Method-and-path memory improves reuse | Hypothesis | Matched-budget comparative experiment |
| Disciplinary methods can become callable intelligence | Engineering direction | Cross-domain APIs and conformance tests |

The purpose of RP-001 is to preserve a coherent research delta, including its uncertainties, so that future work can test, refine, or overturn it.

## 14. Append-Only Relay and Revision Policy

RP-001 is an additive research artifact under the parent DGML-IFL repository. It does not assert a new DOI or overwrite the parent framework. Future results should reference stable section/claim identifiers, state whether they **support**, **qualify**, **supersede**, or **reject** prior claims, and link to evidence. Substantive corrections should be recorded transparently; append-only means preserving traceability, not preserving known errors as current truth.

Suggested follow-up files in this RP-001 directory:

- `examples/EX-001-Six-Brain-Unit-Method-Learning-Loop.md`
- `examples/EX-002-Global-to-Multi-Center-CCC.md`
- `examples/EX-003-Pre-Confidence-and-Low-Cost-Probing.md`
- `research/CLAIMS-AND-EVIDENCE.md`
- `research/TESTABLE-HYPOTHESES.md`
- `research/OPEN-RESIDUALS-AND-RELAY.md`

These are planned supporting artifacts; their presence is not implied by this document.

## 15. Conclusion

DGML-IFL becomes more concrete when method learning is treated as an evidence-producing engineering loop rather than an unexplained change in a model's internal parameters. The CCC example shows how a structural gap can motivate a candidate transformation from a global algorithm to a clustered local-computation path. Capability extension, directional tension, and low-cost probing offer a research agenda for choosing which transformations to attempt before committing full implementation resources. The central unit of reusable learning may be a **validated, conditional problem-solving path** as much as an isolated algorithm node.

The broader opportunity is to make existing human disciplinary methods callable and composable while learning their limits and transfer routes. This Relay Piece is a starting specification for experiments—not a claim that general autonomous method learning has already been achieved.

---

**Citation note:** Cite the parent DGML-IFL research record for the overarching framework and this RP-001 document for the bottom-up engineering interpretation and research deltas. No independent DOI is asserted here.
