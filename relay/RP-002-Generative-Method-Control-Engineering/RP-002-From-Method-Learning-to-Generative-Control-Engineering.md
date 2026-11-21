# RP-002 — From Method Learning to Generative Control Engineering

**Subtitle:** Grammar-Constrained Method Generation, Method Servo, On-Demand Attribute Localization, Bounded Local Autonomy, and the AI Coding Governance Mirror

**Series:** Method Learning Relay Pieces  
**Status:** Research proposal and control-engineering design; mechanisms and performance claims remain to be validated  
**Version:** v0.1.0 (working research text)  
**Date:** 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0, subject to the parent repository's license  
**Predecessor:** RP-001 — Bottom-Up Method Learning and Capability Transfer

---

## Abstract

Method learning should be distinguished from the one-time generation of an answer, a program, or even a plausible solution plan. A method-learning system must be capable of producing candidate method transformations, evaluating their applicability and consequences, retaining supported improvements, and transferring those improvements to new contexts. This Relay Piece advances the bottom-up, multi-Brain-Unit research direction of RP-001 into a more specific **generative control-engineering** proposal.

The design centers on two coupled functional roles: a **Method Servo** that retrieves, adapts, combines, and sometimes refuses existing methods, and a **Generative Solution Brain Unit (BU)** that searches for new plans and method transformations. To reduce uncontrolled combinatorial expansion, the Generative BU prioritizes a small default grammar: (1) `Method + Delta`, (2) `Method1 + Method2 + Delta`, (3) `Method -> MethodPlus + Delta`, and (4) bounded compositions of these transformations. Search is directed by localized residuals, bounded by budgets, and mediated by evidence-aware pre-confidence controls.

The architecture also separates three complementary modes of inquiry: grammar-constrained mainline generation; **on-demand, known-attribute-anchored localization** of unknown or uncertain properties; and optional, asynchronous exploratory threads for autonomous questioning, counterexamples, and distant transfer opportunities. The latter are available as a capability rather than imposed as mandatory stages. Local BUs may resolve bounded unknowns without referring each new issue to a root controller. A root-level control plane remains responsible for global objectives, policy, authority, and cross-unit resource conflicts.

Finally, the same method-control kernel may be reused in **AI Coding Governance**: requirements localization, method selection, plan compilation, tool execution, validation, residual handling, and method retention. This is a proposed two-way relay, not an assertion that the architecture has already been proven effective. The paper specifies interfaces, invariants, failure modes, falsifiable hypotheses, and a staged validation program.

**Keywords:** method learning; structural intelligence; large language models; method servo; generative solution design; method generation grammar; residual-first search; on-demand indexing; local autonomy; pre-confidence; AI coding governance; relay; constrained delta evolution.

---

![Fig-001-Dual-BU-Control-Architecture.png](figures/Fig-001-Dual-BU-Control-Architecture.png)

*Figure 1. Dual-BU control architecture and cross-lane evidence relay. Task success, governance approval, and transferable method validation remain separate decisions.*

---

## 1. Research Context and Scope

### 1.1 The progression from generated artifacts to learned methods

Generative AI can produce text, images, code, and solution plans. These outputs do not, by themselves, establish that the system has learned a reusable method. RP-002 distinguishes three levels:

| Level | Typical output | Success criterion |
|---|---|---|
| L1 — Artifact generation | Text, code, image, answer | Output satisfies the immediate request |
| L2 — Plan or method proposal | Workflow, algorithm, decomposition, tool plan | Candidate plan is coherent and potentially executable |
| L3 — Method learning | Verified, versioned, reusable method delta | Improvement survives testing and transfers beyond its originating instance |

A useful conceptual expression is:

\[
\mathcal{L}(P,E,\mathcal{M}_t) \longrightarrow \mathcal{M}_{t+1}
\]

where \(P\) denotes problem context, \(E\) evidence, and \(\mathcal{M}_t\) the currently available method repertoire. A candidate update becomes a supported learning increment only after adequate validation, retention, and appropriate reuse or transfer testing.

This distinction prevents the conflation of **novelty**, **one-off success**, and **persistent capability gain**.

### 1.2 LLM AI and SI AI as complementary capabilities

The proposed architecture uses large language models (LLMs) for semantic coverage, open-ended candidate generation, synthesis, analogy, and fallback. Structural Intelligence (SI) contributes explicit representations, localization, indexing, scoring, control planes, constrained evolution, validation boundaries, and relay interfaces.

These roles are not exclusive: LLMs can perform structured reasoning, and method learning is possible through approaches that do not use this particular hybrid architecture. The research claim is narrower: **an explicit SI control layer may improve the efficiency, inspectability, retention, and transfer of LLM-supported method learning under comparable budgets**. That claim must be tested against strong baselines.

The design therefore rejects both extremes:

- **LLM-only closure:** assuming a plausible generated solution is already a learned, validated method.
- **Structure-only closure:** restricting all discovery to a permanently fixed set of indexes, grammars, and representations.

### 1.3 Why digital computation and AI coding are the initial laboratory

Programming provides comparatively clear artifacts, execution traces, unit and integration tests, version history, measurable cost, and repeatable failures. It also exposes the human–AI hybrid workflow:

1. interpret intent and requirements;
2. construct or revise PRD/ERD and a solution plan;
3. select methods, tools, and implementation paths;
4. generate code;
5. execute tests and inspect residuals;
6. revise, accept, or revert changes.

RP-002 seeks to move parts of steps 1–3 from manual human coordination toward controlled AI assistance and, where warranted, bounded autonomy. The coding environment is a **preferred testbed**, not the definition or limit of method learning. Success in coding cannot automatically be generalized to science, social decision-making, or other settings with weaker verification signals.

### 1.4 Relationship to RP-001

RP-001 establishes a bottom-up, multi-Brain-Unit method-learning loop, including method storage, decomposition, solution planning, engineering execution, verification, and counterexample-driven revision. RP-002 **does not replace or reduce that architecture to two BUs**. It concentrates on two especially consequential control roles within the larger loop and specifies the interfaces needed to connect them with validation, persistence, and multi-center coordination.

RP-002 is an **incremental Relay Piece**, not a new independent DOI claim or a retrospective rewriting of RP-001.

---

## 2. Core Thesis and Design Principles

**Central thesis.** A practical generative method-learning system should first constrain and localize its search, then expand its autonomy only where evidence, expected value, and authority permit.

The proposed principles are:

**P1 — Grammar-first, not grammar-only.** Most candidate transformations should follow a small, inspectable default method-generation grammar. Controlled grammar-external exploration remains possible.

**P2 — Residual-first.** Search should address localized failures, missing capabilities, contradictions, or applicability gaps rather than pursue novelty for its own sake.

**P3 — Method Servo before free synthesis.** The system should ask whether an existing method can be reused, adapted, combined, or appropriately rejected before starting unconstrained invention.

**P4 — Known attributes anchor unknown search.** A multi-attribute object can support on-demand indexing and probing from known features toward uncertain ones; unknown values must remain explicit when evidence is insufficient.

**P5 — Exploration is a side capability, not a mandatory mainline stage.** Autonomous question-generation threads may operate asynchronously under bounded budgets and must return candidates through an evidence gate.

**P6 — Local unknown is not mandatory root escalation.** Local BUs should have enough authority to create temporary indexes, perform permitted probes, and resolve local residuals.

**P7 — Pre-confidence is a control signal, not an oracle.** Estimated success probability, uncertainty, expected information value, risk, cost, and reversibility must be treated separately.

**P8 — Method learning requires evidence and retention.** Generated candidates are not promoted to trusted methods solely because an LLM proposed them or a single test passed.

**P9 — Shared kernel, distinct safety envelopes.** Method learning and AI coding governance may share control mechanisms, but production code execution requires explicit permissions, tests, rollback, and policy gates.

**P10 — Explicit leftover and bounded evolution.** Unresolved residuals, inconclusive evidence, exhausted budgets, and failed transfers are first-class outputs.

---

## 3. System Architecture: Two Coupled Control Centers

### 3.1 The Method Servo BU

The Method Servo is more than a retrieval library. It provides context-sensitive method service:

\[
\operatorname{Servo}(P,S,E,\mathcal{M})\rightarrow
(M,A,C,R,\Pi)
\]

where:

- \(P\): problem description and objectives;
- \(S\): state, constraints, and authority context;
- \(E\): available evidence;
- \(\mathcal{M}\): method registry;
- \(M\): retrieved or composed method candidate;
- \(A\): proposed adaptation or combination;
- \(C\): applicability/confidence assessment, with uncertainty;
- \(R\): unresolved residuals;
- \(\Pi\): provenance, boundary, and validation obligations.

Permitted outcomes include **Reuse**, **Adapt**, **Combine**, **Explore**, and **Abstain**. Abstention is essential: a forced match can conceal a genuinely new problem or an unsupported transfer.

A minimal method object should expose:

```yaml
method_id: string
version: string
intent: string
input_contract: {}
output_contract: {}
preconditions: []
invariants: []
known_applicability: []
known_failures: []
structural_features: []
transfer_indices: []
dependencies: []
evidence_refs: []
validation_status: candidate | provisional | validated | deprecated | rejected
provenance: {}
```

Not all fields need to be populated initially; missing information must be explicitly marked as unknown, not silently guessed.

### 3.2 The Generative Solution BU

The Generative BU transforms a problem and localized residual into a bounded set of candidate plans or method deltas:

\[
\operatorname{Generate}(P,R,\mathcal{M},G,B)
\rightarrow \{(g_i,\Delta_i,\widehat{M}_i,\pi_i)\}
\]

Here \(G\) is the active generation grammar, \(B\) the available search/probe budget, \(g_i\) the chosen grammar operator, \(\Delta_i\) a proposed transformation, \(\widehat{M}_i\) a candidate method, and \(\pi_i\) an executable or testable plan.

The BU performs localization, granularity adjustment, structural transfer search, candidate synthesis, critique, plan compilation, and evidence-driven revision. It does **not** unilaterally certify its own proposals as validated methods.

### 3.3 Arbitration and shared evidence

The two BUs cooperate but also compete for resources. The Method Servo favors reuse and bounded adaptation; the Generative BU may invest in new capability. A local control plane selects among reuse, adaptation, exploration, probing, abstention, or escalation.

The decision depends on the current task and the expected future value of learning. Validation and method consolidation remain distinct responsibilities within the broader RP-001 loop.

### 3.4 Control-loop sketch

```text
Problem / Constraints / Evidence
              |
        Local Control Plane
              |
       +------+------+
       |             |
   Method Servo   Generative BU
   reuse/adapt    grammar + residual
   combine/stop   synthesize/probe
       |             |
       +------+------+
              |
      Candidate Arbitration
              |
       Plan Compilation
              |
     Execution / Validation
              |
       Evidence + Residual
              |
   Registry / Index / Delta
              |
     Local retry or relay
```

A separate asynchronous exploration path can submit candidate questions and transfer hints without blocking the mainline.

---

## 4. Grammar-Constrained Method Generation

### 4.1 The four default forms

The initial grammar intentionally limits the *shape* of method transformations:

| Operator | Expression | Intended semantics |
|---|---|---|
| G1 — Extension | \(M+\Delta\) | Add a localized capability while preserving the principal method contract |
| G2 — Combination | \(M_1+M_2+\Delta\) | Integrate two methods through explicit interfaces and a reconciliation delta |
| G3 — Evolution | \(M\rightarrow M^{+}+\Delta\) | Change internal structure, applicability, or control logic; potentially create a new method branch |
| G4 — Bounded composition | \(g_k\circ\cdots\circ g_1\) | Compose a limited number of G1–G3 steps under budget and depth constraints |

These are **design operators**, not algebraic equalities. In particular, G1 and G3 differ by contract preservation: a G1 extension is expected to preserve the method's primary contract; G3 permits contract or structural evolution and therefore requires stronger regression and compatibility checks. G2 is more than simple sequential tool calling when it creates a new integrated method.

### 4.2 Grammar-guided candidate production

A typical candidate sequence is:

1. localize the target residual;
2. retrieve a small candidate set of methods;
3. select one or more grammar operators;
4. propose a bounded delta;
5. check syntax, interface compatibility, preconditions, and invariants;
6. estimate costs, risks, and expected information gain;
7. generate a probe or executable plan;
8. validate, prune, revise, or retain.

The grammar alone does not solve combinatorial explosion. For \(N\) available methods, pairwise G2 candidates can still grow on the order of \(N^2\). Method Servo filtering, structural indexes, limited branching, and depth budgets remain necessary.

### 4.3 Grammar as a controlled search policy

Let \(g\in G\) denote a grammar operator. A search policy may allocate exploration resources using:

\[
q_t(g\mid P,R,E,B)
\]

where \(q_t\) is an adaptive policy or weighting function, not necessarily a calibrated probability. Initial weights are experimental hyperparameters. They must not be described as empirically optimal without trials.

A useful **minimal implementation** begins with G1 only, then adds G2, G3, and shallow G4 once the previous stages are testable.

### 4.4 Controlled escape from the grammar

A fixed grammar can create a new structural cocoon. The design therefore allows **Open Grammar Search** when supported by signals such as:

- repeated inability to reduce a persistent residual;
- evidence of representation mismatch;
- exhausted in-grammar candidates with unresolved high-value goals;
- a credible counterexample to the current grammar's expressiveness.

Grammar-external proposals remain provisional and require structural normalization, validation, and explicit approval before becoming new operators. Grammar evolution should be staged after the initial fixed-grammar baseline, not enabled simultaneously with unrestricted method evolution.

---

## 5. Residual-Driven Localization and Granularity Control

A residual is an explicit discrepancy between desired and observed state, an unmet constraint, an unknown attribute, or an unresolved explanatory gap. It is not merely a scalar error score.

A residual record may contain:

```yaml
residual_id: string
target: string
observed: string
scope: node | method | plan | system
evidence_refs: []
severity: unknown
candidate_causes: []
localization_state: unresolved
next_probe: null
owner: local_bu
```

Search should prioritize the residuals that are both actionable and decision-relevant. The granularity controller may refine or coarsen the problem representation:

- coarse representations avoid unnecessary expansion;
- fine representations expose hidden constraints and local failure modes;
- intermediate representations support transfer across methods and domains.

Granularity change itself consumes budget and should be judged by its effect on evidence, candidate quality, and search cost.

The design inherits the broad motivation of Calling Graphs, Gaps Bridging, and Constrained Delta Evolution (CDE): a method system should be able to **change the search structure**, not only traverse a fixed graph. This does not imply that all prior CDE invariants transfer automatically; implementations must explicitly establish path-memory, loop termination, rollback, and delta-reuse rules.

---

## 6. On-Demand Attribute Localization

### 6.1 From known attributes to uncertain attributes

Consider a multi-attribute object:

\[
O=(a_1,a_2,\ldots,a_n)
\]

Partition its attributes into known \(K_t\), uncertain \(U_t\), and, where useful, explicitly unobservable or currently inaccessible attributes \(X_t\).

A local BU can use known features to construct or extend a temporary search index:

\[
K_t \rightarrow I_t(K_t,U_t)
\rightarrow C_t \rightarrow Probe_t \rightarrow K_{t+1}
\]

Here \(I_t\) is an on-demand index, \(C_t\) a candidate set, and \(Probe_t\) a bounded information-gathering action.

This mechanism is a **localization tool**, not a promise that every unknown can be inferred. Non-identifiability, missing observations, conflicting evidence, and irreducible ambiguity must remain explicit.

### 6.2 Index lifecycle

The index service should prefer:

1. reuse an existing applicable index;
2. locally adapt an existing index;
3. construct a temporary new index;
4. evaluate its retrieval or information gain;
5. persist only indexes that justify their maintenance cost;
6. retire or deprecate stale indexes.

Indexes can be based on structural constraints, input/output contracts, dependency shapes, failure patterns, state-transition topology, or other features—not solely semantic similarity.

### 6.3 Locality as a first-class engineering rule

A BU should not forward each missing attribute or unfamiliar subproblem to the root controller. It may search and probe within its assigned scope and authority. The governing principle is:

> **Local unknown does not imply mandatory global escalation.**

A local resolution is successful when it produces sufficient evidence or a clearly bounded unresolved remainder without exceeding its resource and policy envelope.

### 6.4 Example: unknown applicability of a method

Suppose a method's input structure and search strategy are known, but its failure boundary and transfer domain are uncertain. The local BU can:

1. locate structurally similar methods using known features;
2. compare their recorded failure conditions;
3. construct a provisional transfer index;
4. design a low-cost probe of the uncertain boundary;
5. update the method's applicability record or retain `unknown`;
6. escalate only if the unresolved issue exceeds local authority, budget, or cross-unit scope.

This process illustrates how method service, indexing, probing, and evidence retention can cooperate without an obligatory root-level round trip.

---

## 7. Autonomous Questioning and Asynchronous Exploration

### 7.1 Why questioning is not a fixed stage

Autonomous question generation, counterexample search, distant analogies, and grammar-external exploration are valuable. Making them compulsory in every mainline step, however, can inflate latency, cost, and cognitive noise.

RP-002 therefore proposes three complementary search lanes:

| Lane | Trigger | Objective | Typical budget |
|---|---|---|---|
| Mainline grammar search | Current task and residual | Efficient solution generation | Primary task budget |
| Local on-demand search | Missing/uncertain attribute or applicability | Reduce local uncertainty | Small bounded probe budget |
| Asynchronous exploration | Opportunity, persistent residual, or scheduled exploratory allocation | Discover new questions, counterexamples, transfer hints | Separate capped budget |

The asynchronous lane may be implemented with optional threads or agents. It is not assumed to be continuously active.

### 7.2 Exploration return contract

An exploratory thread returns a structured proposal:

```yaml
thread_id: string
trigger: string
question_or_hypothesis: string
candidate_method_or_transfer: null
supporting_evidence: []
counterevidence: []
estimated_value: unknown
cost_consumed: 0
recommended_next_action: defer
status: proposed
```

Exploratory threads must not silently mutate validated methods, execute privileged operations, or interrupt the mainline merely because a new idea appears. Their results pass through an evidence and arbitration gate.

### 7.3 Protecting open discovery

Not all exploration should be tied to a known residual. A small, explicit portion of the exploration budget may support weakly targeted or serendipitous discovery. This protects the architecture from becoming fully trapped by its own current grammar and method indexes.

---

## 8. Pre-Confidence as Resource and Risk Control

### 8.1 Avoid the false requirement of certainty

Requiring pre-confidence equal to one for every exploratory action would suppress useful low-cost experiments. Conversely, low-confidence execution of irreversible, high-impact operations is unacceptable.

The system must distinguish at least:

- hypothesis generation;
- sandbox probe;
- bounded code modification;
- integration into a controlled environment;
- production deployment or other high-consequence action.

Different actions require different evidence and authorization.

### 8.2 A minimal decision model

For candidate action \(a\), an illustrative utility model is:

\[
U(a)=p_aV_a-(1-p_a)L_a-C_a+\lambda I_a
\]

where \(p_a\) is estimated success likelihood, \(V_a\) successful outcome value, \(L_a\) failure loss, \(C_a\) action cost, and \(I_a\) anticipated information value. This model is a **heuristic**, not a calibrated probability model or a safety authorization rule. Information value must not be counted twice if already included in the success value.

The controller should track uncertainty around \(p_a\), not just a point estimate, and use hard policy constraints independently of expected utility.

### 8.3 Per-node control

A candidate node can be represented as:

\[
N_i=(S_i,M_i,E_i,C_i,R_i,B_i,\Pi_i)
\]

where \(S_i\) is state, \(M_i\) the method, \(E_i\) evidence, \(C_i\) confidence and uncertainty, \(R_i\) residuals, \(B_i\) budget, and \(\Pi_i\) permissions and provenance.

Relevant precedents include tree search (e.g., exploration bonuses), branch-and-bound pruning, Bayesian acquisition functions, and model predictive control. These are sources of design ideas, not evidence that any particular transplant is optimal.

**Candidate controls:** probe, expand, change granularity, prune, pause, revert, abstain, or escalate.

### 8.4 Evidence hygiene

Confidence estimates must not be inflated by counting duplicated evidence from parent and child nodes as independent support. Where feasible, store evidence lineage and distinguish observed test outcomes from model-generated judgments.

---

## 9. Bounded Local Autonomy and Root Escalation

### 9.1 Division of authority

| Control level | Authorized activities | Escalation triggers |
|---|---|---|
| Node / Thread | Local attribute search, low-cost permitted probes, candidate generation | Budget exhaustion, evidence conflict, scope boundary |
| Brain Unit | Method adaptation, local grammar search, index construction, bounded plan revision | Cross-BU conflict, policy/authority limit, major contract change |
| Root Control Plane | Global objectives, governance, shared budgets, cross-unit arbitration | Reserved for genuinely global decisions |

**Novelty alone is not an escalation condition.** A new problem can often be handled by a local BU if its authority and budget permit.

### 9.2 Local task contract

Each local task should carry:

\[
T=(Goal,Scope,Budget,Authority,Stop,Return)
\]

The contract identifies the task goal, permissible scope, budget, execution authority, termination conditions, and required result format.

Minimum invariants:

1. no local action exceeds its authority;
2. all probes are accounted against a budget;
3. loops terminate or yield an explicit unresolved status;
4. failures preserve useful residual evidence;
5. promotion to a validated method requires an independent validation gate;
6. root escalation occurs only for documented conditions.

### 9.3 Failure modes

Local autonomy can fail through runaway subtask spawning, duplicated searches, stale indexes, inconsistent method versions, uncontrolled feedback loops, or hidden conflicts between BUs. Mitigations include leases, budget caps, cancellation, idempotency keys, provenance, conflict detection, and periodic reconciliation.

These are implementation requirements, not demonstrated properties of the proposed system.

---

## 10. Plan Compilation and AI Coding Governance Mirror

### 10.1 A shared method-control kernel

The central relay hypothesis is that method learning and AI coding governance can share core operations:

\[
\text{Intent}\rightarrow\text{Localization}\rightarrow
\text{Method/Plan}\rightarrow\text{Execution}\rightarrow
\text{Evidence}\rightarrow\text{Revision}
\]

The learning mode emphasizes discovering and retaining improved methods. The governance mode emphasizes safe and auditable use of methods for concrete software tasks.

| Method-learning capability | AI coding governance counterpart |
|---|---|
| Problem / residual localization | Requirements and defect localization |
| Method Servo | Pattern, tool, API, and workflow selection |
| Grammar-constrained generation | Bounded architecture and implementation alternatives |
| Structural transfer index | Cross-repository and cross-task pattern lookup |
| Plan compilation | PRD / ERD / prompts / calling graphs / test plan |
| Pre-confidence control | Readiness, probing, risk, and approval gates |
| Validation and consolidation | Tests, code review, evidence retention, rollback |
| Relay | Cross-agent, cross-project, and cross-repository reuse |

### 10.2 Plan compilation contract

A generated plan should include more than a prose prompt:

```yaml
plan_id: string
intent: string
requirements: []
constraints: []
method_refs: []
method_deltas: []
calling_graph: {}
preconditions: []
tool_permissions: []
test_oracles: []
expected_outputs: []
failure_recovery: {}
rollback: {}
evidence_requirements: []
unresolved_residuals: []
```

PRD, ERD, and prompts are useful representations, but none is a substitute for executable constraints, tests, and explicit authority.

### 10.3 A separate execution safety envelope

The shared control kernel does not imply shared execution privileges. Coding governance must enforce sandbox boundaries, secrets handling, dependency and supply-chain checks, approval policies, deployment gates, and rollback capability.

A speculative method proposal may be cheap to test in a sandbox but unacceptable to deploy automatically. Safety-critical constraints are **hard gates**, not values that can be traded away by an expected-utility score.

### 10.4 Two-way feedback

The proposed relay is bidirectional:

- method learning supplies more structured plans and method-selection policies to coding governance;
- coding governance supplies reproducible tests, traces, failures, and revisions that can improve the method registry.

The value of this feedback must be measured, including whether retained improvements actually help on unseen tasks.

---

## 11. Method Registry, Validation, and Retention

### 11.1 Candidate status is not validation status

Suggested lifecycle:

```text
Candidate
   |
Provisional
   |
Validated
   |
Deprecated / Rejected
```

A deprecated method may later be reactivated when context or evidence changes. The registry should preserve version lineage, counterexamples, applicability boundaries, and transfer evidence.

### 11.2 Three validation gates

**Gate A — Structural conformance:** schema, dependencies, contracts, preconditions, and grammar/operator constraints.

**Gate B — Behavioral evidence:** tests, probes, comparative performance, counterexamples, and uncertainty accounting.

**Gate C — Transfer and retention:** reuse under a different instance or task distribution, versioned persistence, and regression monitoring.

Not every research prototype must pass all three before being discussed. But a claim of **validated reusable method learning** requires evidence beyond one successful generation.

### 11.3 Avoid method pollution

An expanding method registry can degrade if it accumulates duplicate, conflicting, obsolete, or low-quality entries. Consolidation therefore needs deduplication, provenance, applicability filtering, version management, regression checks, and rejection/abstention mechanisms.

---

## 12. Control-Engineering MVP

A practical MVP should be deliberately small.

### Phase 0 — Baselines and fixtures

Select a limited suite of reproducible programming and algorithmic tasks. Record LLM-only, LLM-with-fixed-workflow, and retrieval-assisted baselines under comparable tool and token budgets.

### Phase 1 — Method Servo and G1

Implement a small method registry with explicit applicability and evidence. Support `Method + Delta` only. Require structured residuals, bounded candidate count, and validation status.

### Phase 2 — On-demand localization

Introduce multi-attribute objects, index reuse/adaptation/generation, local probes, and `unknown` outcomes. Measure local resolution rate and root escalation frequency.

### Phase 3 — Expanded grammar and pre-confidence

Add G2, G3, shallow G4, adaptive budgets, per-node risk/cost controls, and stopping rules. Compare against Phase 1 at equal budgets.

### Phase 4 — Optional exploration threads

Introduce capped asynchronous questioning and counterexample agents. Measure discovery gain versus latency, cost, and false-positive rate.

### Phase 5 — AI coding governance mirror

Compile method proposals into PRD/ERD/calling graph/test contracts and execute within a sandbox. Compare code correctness, regression rate, governance overhead, and retained method value.

**Human-in-the-loop is a feature of the early MVP, not a failure.** Human review provides intermediate governance value while the system's autonomy is being tested.

---

## 13. Testable Hypotheses and Measurements

The following are **proposed hypotheses**, not established findings.

| ID | Hypothesis | Suggested measurements | Primary comparison |
|---|---|---|---|
| H1 | A small generation grammar reduces effective search cost without unacceptable quality loss | Cost per validated solution, success rate, search nodes | Open-ended generation at matched budget |
| H2 | Method Servo improves applicability selection and avoids forced matches | Correct method selection, abstention calibration, false-transfer rate | Semantic retrieval alone |
| H3 | On-demand attribute indexing improves local uncertainty resolution | Probe cost, localization precision, root escalation rate | Static index / root-first routing |
| H4 | Optional exploration threads discover useful candidates at acceptable overhead | Novel validated findings, false positives, resource use | No exploration / mandatory exploration |
| H5 | Confidence-governed probing improves risk-adjusted search | Expected loss, probe efficiency, calibration, task success | Fixed thresholds / unguided search |
| H6 | Shared method-control mechanisms improve AI coding governance | Test pass rate, regressions, rollback incidents, review burden | LLM coding and fixed workflow baselines |
| H7 | Retained method deltas improve future performance on unseen tasks | Transfer success, longitudinal gain, reuse frequency | Stateless repeated problem solving |

Recommended experimental safeguards:

- fixed task suites plus held-out transfer tasks;
- equalized compute, tool, and human-review budgets;
- ablation of grammar, indexing, confidence, and exploration;
- separation of proposal quality from execution correctness;
- recording of negative results, costs, and unresolved residuals;
- no claim of statistically meaningful improvement without adequate repeated trials.

---

## 14. Critical Limitations and Counterarguments

### 14.1 A constrained grammar can hide the best solution

A narrow grammar may lower cost while excluding the most effective method. The architecture therefore needs measured escape conditions and a comparison with open-ended generation.

### 14.2 Known attributes may not identify unknown attributes

An index can narrow candidates without resolving ambiguity. The system must represent non-identifiability and refrain from fabricating missing properties.

### 14.3 More autonomy can reduce reliability

Local decision-making may reduce root bottlenecks but increase coordination errors, duplicate work, and policy violations. Delegation must be bounded, audited, and evaluated against centralized alternatives.

### 14.4 Confidence may be poorly calibrated

LLM judgments and sparse tests are not reliable probabilities by default. Calibration, uncertainty intervals, evidence provenance, and conservative permission gates are necessary.

### 14.5 One-off success is not learning

A better coding result may arise from extra tokens, additional tools, or lucky sampling. Method-learning claims require persistent, budget-normalized, held-out improvements.

### 14.6 Coding is not a universal proxy

Code tests offer unusually strong feedback. Cross-domain claims must be tested in settings with incomplete, delayed, or contested evidence.

### 14.7 Recursive method control can become unbounded

If methods, indexes, grammars, and controllers all evolve freely at once, the system risks uncontrolled meta-learning recursion. RP-002 proposes staged evolution and limited meta-control depth.

---

## 15. Open Residuals and Relay Agenda

**R-001 — Grammar expressiveness.** What fraction of useful method improvements can G1–G4 capture? What is the cost of excluding grammar-external alternatives?

**R-002 — Operator semantics.** How can the distinction between extension, combination, and structural evolution be made machine-checkable?

**R-003 — Structural transfer.** Which attributes and relational features support transfer across superficially dissimilar tasks?

**R-004 — Identifiability.** How should local search distinguish unknown, unknowable-with-current-evidence, and inaccessible attributes?

**R-005 — Pre-confidence calibration.** How can success estimates, information gain, and loss estimates be calibrated with limited evidence?

**R-006 — Exploration scheduling.** When should asynchronous threads launch, pause, or return without degrading mainline performance?

**R-007 — Local versus root authority.** What escalation policy minimizes coordination cost without losing global coherence?

**R-008 — Method consolidation.** How should the registry merge duplicates, retain counterexamples, and prevent method pollution?

**R-009 — Longitudinal evaluation.** How can persistent method learning be separated from more expensive inference and retrieval?

**R-010 — Coding governance transfer.** Which control mechanisms can be shared directly, and which require environment-specific safety envelopes?

These residuals should be carried forward with owners, evidence links, test proposals, and explicit closure criteria.

---

## 16. Integration with the RP-MP Paradigm

RP-002 follows the **Relay Piece Modular Paradigm (RP-MP)**: an important discussion delta becomes an independently readable, versionable, testable research module, connected to its predecessor through lightweight links.

The recommended repository organization is:

```text
relay/
  RP-001-Bottom-Up-Method-Learning-and-Capability-Transfer/
  RP-002-Generative-Method-Control-Engineering/
    README.md
    RP-002-From-Method-Learning-to-Generative-Control-Engineering.md
    extensions/
      EXT-001-Grammar-Constrained-Method-Generation.md
      EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md
      EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md
      EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md
    specs/
      SPEC-004-Method-Generation-Grammar-and-Search-Control.md
      SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md
      SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md
    examples/
      EX-004-Grammar-Constrained-Method-Generation.md
      EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md
      EX-006-AI-Coding-Governance-Mirror-Lab.md
    research/
      CLAIMS-AND-EVIDENCE.md
      TESTABLE-HYPOTHESES.md
      OPEN-RESIDUALS-AND-RELAY.md
    figures/
      Fig-001-Dual-BU-Control-Architecture.png
      Fig-002-Grammar-Constrained-Generation.png
      Fig-003-On-Demand-Attribute-Localization.png
      Fig-004-Local-Autonomy-and-Coding-Mirror.png
```

The listed companion artifacts form a **planned package**; their presence should not be assumed until generated. RP-001 remains the predecessor snapshot, with only minimal navigation and cross-reference updates.

---

## 17. Conclusions

RP-002 proposes a transition from a broad method-learning architecture to a tractable generative control-engineering research program. Its principal contribution is the **joint design** of:

1. a Method Servo that can reuse, adapt, combine, or abstain;
2. a Generative BU guided by a small method-transformation grammar;
3. residual-driven localization and dynamic granularity control;
4. on-demand attribute indexing and bounded local search;
5. optional asynchronous questioning and counterexample exploration;
6. pre-confidence-governed probing and explicit execution authority;
7. evidence-based method retention and transfer;
8. a shared control kernel with a distinct AI coding governance safety envelope.

The strongest engineering principle is not unrestricted autonomous invention. It is **focused generation with structured opportunities for discovery**, in which local uncertainty can be addressed locally, while evidence and authority determine when broader coordination is necessary.

The immediate next step is not to claim general method-learning capability. It is to build a minimal, reproducible implementation, compare it with strong baselines, retain negative results, and test whether the proposed control structure yields measurable gains in efficiency, reliability, reuse, and transfer.

---

## Suggested Companion Documents

- `extensions/EXT-001-Grammar-Constrained-Method-Generation.md`
- `extensions/EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md`
- `extensions/EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md`
- `extensions/EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md`
- `specs/SPEC-004-Method-Generation-Grammar-and-Search-Control.md`
- `specs/SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md`
- `specs/SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md`
- `examples/EX-004-Grammar-Constrained-Method-Generation.md`
- `examples/EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md`
- `examples/EX-006-AI-Coding-Governance-Mirror-Lab.md`

*End of RP-002 core research text.*
