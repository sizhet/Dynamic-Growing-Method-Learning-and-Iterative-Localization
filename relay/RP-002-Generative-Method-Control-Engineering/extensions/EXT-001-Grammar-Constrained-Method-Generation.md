# EXT-001 — Grammar-Constrained Method Generation

**Subtitle:** A Small Operator Grammar for Residual-Driven, Budgeted, and Verifiable Method Synthesis  
**Series:** RP-002 — Generative Method Control Engineering  
**Status:** Proposed architecture and testable specification; not empirically validated  
**Version:** v0.1.0  
**Date:** 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Parent:** `../RP-002-From-Method-Learning-to-Generative-Control-Engineering.md`

---

## Abstract

Open-ended method generation presents a search-control problem: a large language model can propose an enormous number of plausible plans, yet only a fraction are applicable, executable, and worth validating. This extension proposes a **grammar-constrained method-generation engine** (GC-MGE) that concentrates initial search on four transformation families: **extension** (`Method + Delta`), **combination** (`Method1 + Method2 + Delta`), **evolution** (`Method -> MethodPlus + Delta`), and **bounded composition** of the preceding operators. The grammar is a *default search bias*, not an assertion that all useful inventions fit these forms.

The design couples the grammar with a Method Servo, residual localization, structural transfer indexing, per-node confidence and resource control, explicit evidence, and a controlled escape route for grammar-external proposals. It distinguishes syntactic validity, contractual compatibility, empirical effectiveness, and durable method learning. A staged MVP, pseudocode, operator contracts, counterexamples, ablations, and falsification criteria are supplied.

**Keywords:** method learning; grammar-guided search; method delta; constrained synthesis; structural transfer; residual localization; pre-confidence; CDE; calling graphs; AI coding governance.

---

![Fig-002-Grammar-Constrained-Generation.png](../figures/Fig-002-Grammar-Constrained-Generation.png)

*Figure 2. Grammar-constrained method generation with bounded search, evidence checks, and governance gates. The G1–G4 definitions in SPEC-004 are authoritative; the illustration is conceptual.*

---

## 1. Motivation and Research Question

A Generative Solution Brain Unit (BU) must do more than produce imaginative alternatives. It must direct limited computation toward **promising, inspectable, and testable method changes**. Unrestricted generation makes it difficult to control branching, compare alternatives, preserve provenance, and know whether a solution is a modification of an established method or an ungrounded invention.

**Research question:** Under matched computational and validation budgets, can a compact method-generation grammar improve the rate of *validated, reusable* method deltas without unacceptable loss of solution quality or discovery diversity?

This extension proposes a disciplined search policy rather than a universal theorem of method invention. The guiding analogy is a geological survey: concentrate exploration on high-value formations while reserving a limited channel for unexpected deposits.

### 1.1 Scope and non-goals

In scope: candidate generation, operator semantics, applicability checks, search budgeting, stopping, escalation, and evidence handoff. Out of scope: claiming that a generated plan is automatically correct; prescribing a single universal grammar for all domains; replacing the validation BU; or equating method novelty with persistent learning.

## 2. Foundational Objects

Let a method be a typed, versioned object

$$
M=(I,O,P,A,G,F,E,V),
$$

where `I` is input contract, `O` output contract, `P` preconditions, `A` action/control structure, `G` guarantees and invariants, `F` known failure boundaries, `E` evidence/provenance, and `V` version/lineage. Some fields may remain explicitly unknown.

Let a problem context be `Q`, a localized residual be `R`, a candidate delta be `Δ`, and an operator be `g`. Candidate synthesis is

$$
\widehat M'=g(M_1,\ldots,M_k;\Delta\mid Q,R),
$$

with a separate validation process deciding whether the candidate can advance in status.

A **delta** is a typed, inspectable change proposal. It may alter parameters, predicates, components, ordering, routing, representation, interfaces, or validation policy. Every delta should identify its target, expected benefit, potential regressions, and evidence obligations.

### 2.1 Minimum delta record

```yaml
delta_id: D-001
source_method_refs: [M-001]
operator: G1_EXTENSION
residual_ref: R-001
change_scope: parameter | component | control | interface | representation
change_description: "..."
preserved_contracts: []
changed_contracts: []
expected_effect: "..."
new_risks: []
required_tests: []
evidence_refs: []
status: candidate
```

## 3. The Four Default Generation Operators

The symbols `+` and `->` below are **design notation**, not ordinary arithmetic operators. An implementation must provide typed semantics.

| ID | Form | Operational meaning | Default validation emphasis |
|---|---|---|---|
| **G1 Extension** | `M + Δ` | Local improvement that preserves the method's principal contract | Contract preservation and targeted regression |
| **G2 Combination** | `M1 + M2 + Δ` | Interface-aware integration of complementary methods, with reconciliation delta | Compatibility, interactions, and combined failure modes |
| **G3 Evolution** | `M -> MPlus + Δ` | Structural or contractual revision creating a new version/branch | New applicability boundary and backward compatibility |
| **G4 Composition** | `g_n ∘ ... ∘ g_1` | Bounded sequence or nesting of G1–G3 | Cumulative risk, depth, and provenance |

### 3.1 G1 — Extension (`Method + Delta`)

**Purpose:** Resolve a localized residual by minimally modifying an established method.

**Preconditions:** A source method exists; its main contracts are known sufficiently to check preservation; the delta has a defined target.

**Invariants:** No silent weakening of declared guarantees; all modified behavior is versioned; unverified benefits remain provisional.

**Example:** A deterministic scheduling heuristic handles capacity but not a new fairness constraint. Add a fairness penalty and a bounded local-repair step while preserving the original capacity invariant.

**Failure modes:** Local improvement harms global performance; a supposedly small change silently alters the contract; the residual was mislocalized.

### 3.2 G2 — Combination (`Method1 + Method2 + Delta`)

**Purpose:** Exploit complementary methods without requiring invention from scratch.

**Preconditions:** Interfaces, state representations, and assumptions can be aligned or translated. The reconciliation delta explicitly resolves conflicts.

**Invariants:** Method identity and evidence lineage are retained; incompatible preconditions are not ignored; interaction tests are mandatory.

**Example:** Combine a constraint-pruning scheduler with a probabilistic candidate-ranking method, adding a translation layer that exposes compatible state features.

**Failure modes:** Two individually valid methods interact badly; duplicated evidence inflates confidence; adapter cost exceeds gain.

**Note:** Merely executing two independent tools in sequence is not automatically a new integrated method. A G2 claim should identify the actual integration semantics.

### 3.3 G3 — Evolution (`Method -> MethodPlus + Delta`)

**Purpose:** Permit structural change when a local extension cannot resolve the residual.

**Preconditions:** The system identifies the intended changes to architecture, control logic, applicability, or interface contracts.

**Invariants:** The successor is a new version or branch; changed guarantees are declared; compatibility and regression tests are specified.

**Example:** Replace a fixed search ordering with a residual-adaptive branching policy and revise the method's termination and resource contracts.

**Failure modes:** Unbounded redesign, untestable claims, loss of stable behavior, and ambiguous version lineage.

**G1 versus G3:** A G1 delta aims to preserve the principal method contract. G3 permits a deliberate change to that contract or the method's core organization. This distinction is a policy and validation distinction, not a claim that all real changes fit a sharp mathematical boundary.

### 3.4 G4 — Bounded composition

**Purpose:** Construct more complex methods by chaining a small number of typed transformations.

**Preconditions:** Each intermediate result has an explicit contract and provenance. Maximum depth and branching are specified.

**Invariants:** No uncontrolled recursive expansion; cumulative cost and risk are accounted for; a path's transient state or delta must not be reused in violation of applicable CDE path semantics.

**Example:** Extend a search method with a new pruning rule (G1), combine it with a verifier (G2), then evolve the resulting controller into a feedback-driven architecture (G3).

**Failure modes:** Combinatorial blowup, hidden contract drift, circular dependencies, and untraceable accumulated deltas.

## 4. Grammar and Typed Candidate Representation

A compact illustrative grammar is:

```ebnf
Proposal    ::= Extend | Combine | Evolve | Compose
Extend      ::= "G1" "(" MethodRef "," DeltaRef ")"
Combine     ::= "G2" "(" MethodRef "," MethodRef "," DeltaRef ")"
Evolve      ::= "G3" "(" MethodRef "," DeltaRef ")"
Compose     ::= "G4" "(" Proposal "," Proposal { "," Proposal } ")"
MethodRef   ::= Identifier "@" Version
DeltaRef    ::= Identifier
```

This EBNF describes only a **surface syntax**. Semantic checks additionally require type compatibility, precondition satisfaction, permissions, evidence provenance, and bounded composition depth. An implementation should represent proposals as typed AST nodes rather than relying on free-form text parsing.

```yaml
proposal_id: P-042
operator: G2_COMBINATION
method_refs: [Scheduler@1.0, Verifier@2.1]
delta_ref: Adapter-D7
residual_ref: Capacity-Conflict-R3
assumptions: []
required_permissions: [sandbox_execution]
expected_benefit: "Fewer invalid candidate schedules"
validation_plan_ref: TEST-P042
confidence:
  estimate: null
  uncertainty: unknown
status: candidate
```

## 5. Search Space Reduction Is Conditional

A small grammar constrains *transformation forms* but does not automatically make the candidate space small. With `N` methods, unrestricted pair selection for G2 may require considering order-`N²` pairs; repeated G4 compositions can still grow exponentially with depth.

Effective control therefore requires four cooperating filters:

1. **Grammar filter:** Which transformations are legal or preferred?
2. **Localization filter:** Which residual and method subset deserve attention?
3. **Structural transfer filter:** Which methods have compatible interfaces, constraints, state transitions, or failure patterns?
4. **Budget and evidence filter:** Which candidates warrant generation, probing, continuation, or termination?

A practical candidate generator uses top-`k` retrieval before applying G2 and imposes explicit limits on composition depth, branch width, token cost, probe count, and elapsed work.

## 6. Residual-First Generation Pipeline

```text
Problem + Context + Constraints
                |
        Residual Localization
                |
        Method Servo Retrieval
                |
      Typed Grammar Selection
       /      |       |      \
      G1      G2      G3      G4
       \      |       |      /
        Candidate Construction
                |
      Contract / Type Checking
                |
      Pre-Confidence + Budget
                |
        Low-Cost Probing
                |
        Evidence / Residual
                |
      Retain / Revise / Reject
                |
       Validation + Registry
```

### 6.1 Recommended decision sequence

1. **Localize** the actionable residual; do not optimize an unspecified objective.
2. **Retrieve** relevant methods through Method Servo, including applicability and negative evidence.
3. **Choose** a small operator set; begin with G1 where a local repair is plausible.
4. **Generate** typed candidates and record their source methods and deltas.
5. **Filter** incompatible contracts and prohibited actions before execution.
6. **Rank** candidates using cost, uncertainty, expected benefit, information value, and risk.
7. **Probe** a small number of candidates in a permitted environment.
8. **Update** residuals, evidence, operator statistics, and method status.
9. **Stop, continue, or escalate** under explicit budget and authority rules.

### 6.2 Illustrative pseudocode

```python
def generate_method_delta(problem, residual, servo, grammar, limits):
    methods = servo.retrieve(problem, residual, top_k=limits.top_k)
    frontier = grammar.seed(methods, residual, max_depth=limits.depth)
    evidence = []

    while frontier and limits.remaining():
        candidate = frontier.pop_best()
        if not candidate.type_checks() or not candidate.within_authority():
            evidence.append(candidate.reject("contract_or_authority"))
            continue
        if not candidate.preconditions_supported():
            evidence.append(candidate.defer("insufficient_applicability_evidence"))
            continue

        decision = limits.evaluate_probe(candidate)
        if decision == "probe":
            outcome = candidate.run_bounded_probe()
            evidence.append(outcome)
            if outcome.meets_validation_gate():
                return {"status": "provisional", "candidate": candidate,
                        "evidence": evidence}
            frontier.add_bounded_revisions(candidate, outcome.residuals)
        elif decision == "escalate":
            return {"status": "escalate", "evidence": evidence}
        else:
            evidence.append(candidate.defer("budget_or_risk"))

    return {"status": "unresolved", "evidence": evidence}
```

This pseudocode is intentionally non-executable: the type checker, evidence gates, permissions, and budget policy are interfaces to be specified and tested, not presumed available.

## 7. Pre-Confidence and Operator Budgeting

Pre-confidence should not be reduced to a requirement that every candidate have a success probability of 1. Exploration, sandbox probing, and deployment have different acceptable risks.

For candidate `a`, an illustrative ranking model is:

$$
U(a)=p_aV_a-(1-p_a)L_a-C_a+\lambda I_a,
$$

where `p` is an estimated success likelihood, `V` benefit, `L` failure loss, `C` cost, and `I` information value. This is **not** an execution authorization rule. High-impact actions must satisfy independent hard constraints; estimates may be uncalibrated, and information value must not be double-counted.

Operator budgets may be adapted as evidence accumulates:

$$
q_t(g\mid Q,R,E_t,B_t), \quad g\in\{G1,G2,G3,G4\}.
$$

Here `q` is a selection weight or policy, not necessarily a probabilistic confidence measure. An initial G1-heavy allocation is a **hypothesis to test**, not an established optimum.

Suggested node fields:

```yaml
node_id: N-012
operator: G1_EXTENSION
method_refs: [M-003]
residual_refs: [R-007]
search_depth: 1
confidence_estimate: null
confidence_uncertainty: unknown
expected_information_value: null
risk_class: sandbox_only
remaining_budget: {tokens: 5000, probes: 2}
evidence_refs: []
stop_reason: null
```

## 8. On-Demand Indexing as a Native Supporting Tool

Grammar selection should not require that all possible method indexes be precomputed. For a multi-attribute method object, the BU can use known attributes to find or probe unknown ones:

$$
K_t \rightarrow I_t(K_t,U_t) \rightarrow C_t
\rightarrow Probe_t \rightarrow K_{t+1}.
$$

`K` denotes known attributes, `U` uncertain attributes, `I` an on-demand index, and `C` a candidate set. The system should first reuse an existing index, then adapt one, and only then generate a new temporary index. Indexes may encode structural similarity, input/output contracts, constraints, dependencies, and failure patterns—not merely semantic embedding proximity.

**Crucial limitation:** Known attributes do not guarantee that unknown attributes are identifiable. The correct output may be `unknown`, `multiple_candidates`, or `insufficient_evidence`. Local resolution should not require automatic root escalation; escalation depends on authority, cross-unit conflict, cost, and unresolved significance.

## 9. Asynchronous Exploratory Threads and Grammar Escape

Autonomous questioning, counterexample generation, and distant analogies are valuable but should **not** be mandatory stages in every mainline generation cycle. The architecture supports three lanes:

| Lane | Default purpose | Control |
|---|---|---|
| Mainline grammar search | Resolve current residual efficiently | Priority grammar and task budget |
| On-demand local search | Reduce attribute uncertainty | Local index/probe budget |
| Optional exploratory threads | Find unexpected questions, methods, and counterexamples | Separate capped budget and evidence gate |

Exploratory agents may discover a method outside G1–G4. Such proposals should be logged, structurally normalized where possible, and validated before they influence the method registry. Their discovery does not automatically justify adding a new grammar operator.

**Grammar escape triggers** may include repeated non-improvement, evidence of a representation mismatch, exhaustion of in-grammar candidates, or a promising independently supported counterexample. Escape remains bounded and reversible.

## 10. Local Autonomy and Escalation

A local BU should be able to retrieve methods, construct indexes, generate candidates, and perform permitted low-cost probes without sending each unfamiliar problem to the root controller.

> **Local unknown ≠ mandatory root escalation.**

Each local task should carry a contract:

$$
T=(Goal,Scope,Budget,Authority,Stop,Return).
$$

Escalation is appropriate for permission boundaries, unresolved cross-BU conflicts, material contract changes, high-impact risk, or exhausted local resources—not novelty alone.

Mandatory invariants include finite or budget-bounded search, explicit unresolved outcomes, provenance-preserving delta lineage, no unauthorized execution, and independent validation before method promotion.

## 11. Worked Example A — Scheduling Method Extension

**Problem:** A capacity-constrained scheduler produces feasible assignments but exhibits unacceptable variability in student ride duration.

**Known method:** `M_sched`, a capacity-respecting constructive heuristic.

**Residual:** `R_ride`, uneven ride-duration distribution.

**G1 proposal:** Add a bounded local-exchange rule and a ride-duration penalty `Δ_ride` while preserving capacity and route feasibility.

**Plan:** Generate a small set of penalty weights; test each on held-out route instances; measure feasibility, vehicle count, total ride time, worst-case ride time, and runtime.

**Possible outcomes:**

- If constraints are preserved and ride-time distribution improves within acceptable tradeoffs, retain as provisional extension.
- If vehicle count increases beyond policy limits, reject or revise the delta.
- If the new objective requires fundamentally different state representation, consider G3 rather than mislabeling a structural redesign as G1.

**Status:** Illustrative test design; no experiment is claimed to have been run.

## 12. Worked Example B — Combination and Structural Transfer

**Problem:** An AI coding assistant repeatedly generates implementations that pass unit tests but violate a repository's architectural constraints.

**Method candidates:** `M_codegen` (code-generation workflow) and `M_archcheck` (architecture-conformance checking).

**G2 proposal:** Integrate the two methods with a delta that inserts an architecture contract check before expensive implementation and adds repair feedback from conformance failures.

**Required checks:** Verify that the checker has sufficient repository context; ensure it does not merely repeat the same LLM judgment; compare matched-budget results against generation without the integration.

**Possible benefit:** Earlier detection of invalid plans and lower rework. **Possible failure:** False rejections, extra latency, or a checker that misses violations. No benefit is asserted without evaluation.

## 13. Worked Example C — When the Grammar Should Not Dominate

Suppose all in-grammar modifications of a method fail because the task's state representation is fundamentally unsuitable. A low-cost exploratory thread suggests an alternative representation that is not naturally expressible as a bounded extension of current methods.

The controller should:

1. record the repeated residual and evidence of representation mismatch;
2. stop spending the mainline budget on near-duplicate G1 attempts;
3. allocate a capped grammar-external probe;
4. compare the alternative representation against the strongest in-grammar candidate;
5. retain the result as provisional evidence, not immediate proof of a new universal operator.

This case is a falsification pressure test for the grammar-first policy.

## 14. Evaluation Design and Ablations

### 14.1 Primary metrics

- **Validated-solution rate:** fraction of tasks yielding candidates that pass prespecified tests.
- **Cost per validated delta:** compute, tool, and human-review costs divided by accepted method improvements.
- **Search efficiency:** candidates expanded, probes executed, and time to first valid solution.
- **Regression rate:** frequency of broken existing contracts or performance degradation.
- **Method reuse and transfer:** improvement on held-out tasks after method retention.
- **Discovery diversity:** distinct successful method families, including grammar-external discoveries.
- **Calibration:** correspondence between confidence estimates and observed outcomes.
- **Escalation rate:** fraction of local tasks requiring root intervention, with error and safety accounting.

### 14.2 Baselines

Compare at equal or explicitly reported budgets:

1. LLM open-ended proposal generation;
2. LLM with a fixed prompt template but no typed grammar;
3. semantic retrieval plus open-ended generation;
4. grammar-only generation without residual localization;
5. grammar + Method Servo + residual localization;
6. full system with on-demand indexing, pre-confidence control, and optional exploratory threads.

### 14.3 Ablation matrix

| Ablation | Question |
|---|---|
| Remove G1 priority | Does local extension-first search actually help? |
| Remove structural transfer filter | Does candidate pair explosion increase? |
| Fix operator weights | Does adaptive budgeting outperform static allocation? |
| Remove on-demand indexing | Does local resolution or search cost worsen? |
| Force exploratory threads on every task | Does mandatory questioning harm latency/cost? |
| Disable grammar escape | Does the grammar suppress valuable novel solutions? |
| Remove evidence gate | Does method pollution or regression increase? |

### 14.4 Falsification conditions

The central hypothesis is weakened or falsified if, under matched budgets, grammar-constrained search consistently yields lower validated-solution rates, higher cost per validated improvement, or worse transfer than strong open-ended baselines. A result showing lower cost but materially reduced discovery quality should be reported as a tradeoff, not unqualified success.

## 15. Failure Modes and Controls

| Failure mode | Symptom | Control |
|---|---|---|
| Grammar cocoon | Repeated near-duplicate proposals | Capped grammar escape and diversity checks |
| Candidate explosion | Too many G2 pairs or G4 paths | Top-k retrieval, compatibility filtering, depth/width limits |
| Method forcing | Inapplicable known method selected | Servo abstention and applicability checks |
| Delta drift | G1 silently changes core contracts | Contract diff and regression tests |
| Evidence duplication | Inflated confidence across related nodes | Provenance and dependency-aware evidence accounting |
| Uncalibrated confidence | Poor probe/execution choices | Calibration evaluation and hard risk gates |
| Search loop | Repeated state or equivalent delta | Path memory, loop detection, budget stop |
| Index pollution | Low-value temporary indexes persist | TTL, reuse metrics, retirement policy |
| Root overload | Every unknown escalates | Bounded local authority and explicit escalation criteria |
| Premature promotion | Single success labeled learned method | Candidate/provisional/validated lifecycle |

## 16. Implementation Interfaces and Handoff

The GC-MGE should expose the following conceptual APIs:

```text
localize_residual(problem, evidence) -> ResidualSet
retrieve_methods(problem, residual, k) -> MethodCandidates
select_grammar(residual, methods, budget) -> OperatorPolicy
generate_candidates(operator, methods, delta_constraints) -> CandidateSet
check_contract(candidate, context) -> ConformanceResult
estimate_probe(candidate, evidence, risk_policy) -> ProbeDecision
execute_probe(candidate, sandbox, limits) -> ProbeEvidence
update_frontier(frontier, evidence, residuals) -> SearchState
submit_for_validation(candidate, evidence) -> ValidationRequest
escalate_or_return(state, authority) -> LocalResult
```

All APIs require schema-defined errors, provenance, authority checks, and explicit `unresolved` outcomes. The extension is not itself a runnable implementation.

**Handoff to companion documents:**

- `EXT-002-Method-Servo-and-On-Demand-Attribute-Localization.md`: method retrieval, attribute indexes, applicability, and abstention.
- `EXT-003-Asynchronous-Exploration-and-Bounded-Local-Autonomy.md`: optional questioning threads and escalation.
- `EXT-004-Method-Learning-and-AI-Coding-Governance-Mirror.md`: plan compilation and governance transfer.
- `../specs/SPEC-004-Method-Generation-Grammar-and-Search-Control.md`: machine-checkable grammar/operator contracts and search policy.
- `../examples/EX-004-Grammar-Constrained-Method-Generation.md`: reproducible end-to-end comparison.

These are planned companion paths; their presence should be verified as each file is produced.

## 17. Open Questions and Relay Agenda

1. How should G1/G3 be distinguished when a local change gradually alters the original method's contract?
2. What minimal structural features best predict useful G2 combinations?
3. Can a learned operator policy outperform fixed grammar priorities without destabilizing exploration?
4. What is the best grammar-escape trigger under severe budget constraints?
5. How should a new grammar operator be proposed, tested, versioned, and deprecated?
6. How can confidence estimates be calibrated when method candidates are rarely tested more than once?
7. How much method improvement is attributable to search structure rather than additional compute?
8. What constitutes convincing evidence of persistent transfer rather than task-specific overfitting?
9. How should the grammar interface with CDE state containers, path memory, and reversible deltas?
10. When does local index generation cost more than a direct LLM search or root consultation?

## 18. Conclusion

The initial method-generation grammar is deliberately small. Its purpose is not to explain every invention but to make **most early search efforts local, inspectable, budgeted, and testable**. The four operators—extension, combination, evolution, and bounded composition—provide a disciplined default for transforming existing methods in response to localized residuals.

The broader control architecture remains open: Method Servo limits irrelevant candidates; on-demand indexing finds useful structural anchors; pre-confidence governs probes and resource allocation; asynchronous exploratory threads protect discovery; local autonomy avoids unnecessary root escalation; and independent validation prevents candidate generation from being mistaken for learning.

The next research milestone is a minimal, reproducible comparison against strong baselines. Only then can the proposed benefits of grammar-constrained method generation be claimed as observed rather than hypothesized.

---

**Research provenance:** This extension consolidates the 2026-11-21 RP-002 Relay discussion. It records proposals, examples, and falsifiable engineering claims; it does not report completed experiments or independently verified performance gains.
