# EXT-002 — Method Servo and On-Demand Attribute Localization

**Subtitle:** Evidence-Bounded Method Service, Dynamic Structural Indexing, and Local Resolution of Unknowns  
**Series:** RP-002 — Generative Method Control Engineering  
**Status:** Research design and falsifiable engineering proposal; not experimentally validated  
**Version:** v0.1.0  
**Date:** 2026-11-21  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0 (subject to the parent repository's license)

> **Scope.** This extension specifies how a Method Servo can discover, select, adapt, compose, reject, and improve method candidates while constructing **on-demand attribute indexes** to resolve local uncertainty. It is a companion to the RP-002 core paper and EXT-001, not a replacement for the six-Brain-Unit method-learning loop of RP-001.

---

## 1. Executive Thesis

A useful method service must do more than return a nearest-neighbor method from a static catalog. It must answer four questions:

1. **What is already known?** Which problem, method, and environment attributes are supported by evidence?
2. **What is actually missing?** Which unknowns matter to the next decision or to a method's applicability?
3. **Where should we look next?** Can known attributes anchor a bounded, locally constructed index or probe?
4. **What may be done now?** Should the system reuse, adapt, combine, probe, abstain, or escalate?

The proposed integration is:

```text
Task + State + Evidence
         |
  Local Control Plane
         |
  Method Servo Request
         |
  Attribute / Residual Localization
         |
  Existing Index? --- yes ---> Reuse / Refresh
         | no
  On-Demand Index Construction
         |
  Candidate Methods + Uncertainties
         |
  Applicability Checks + Low-Cost Probes
         |
  Reuse | Adapt | Combine | Explore | Abstain
         |
  Execution / Independent Validation
         |
  Evidence, Residuals, Registry and Index Updates
```

**Core proposition:** *A locally unknown attribute should normally initiate a bounded local localization attempt—not an automatic root-controller escalation.* This is a governance preference, not a guarantee that the unknown is recoverable.

---

![Fig-003-On-Demand-Attribute-Localization.png](../figures/Fig-003-On-Demand-Attribute-Localization.png)

*Figure 3. On-demand attribute localization through known-attribute indexing, targeted probing, evidence assessment, and bounded local resolution. Numerical confidence values shown in the illustration are illustrative rather than measured experimental results.*

---

## 2. Position within RP-002 and the Six-BU Loop

RP-001 proposes a bottom-up method-learning architecture involving method storage, slicing, recommendation, engineering realization, validation/archiving, and falsification/iteration. RP-002 highlights two especially consequential functions: **Method Servo** and **Generative Solution BU**. They remain embedded in that larger loop.

The Method Servo is responsible for method supply and applicability judgment. The Generative Solution BU is responsible for producing new candidate transformations, principally through the four operators specified in EXT-001:

- `G1: Method + Delta` — contract-preserving extension;
- `G2: Method1 + Method2 + Delta` — interface-aware composition;
- `G3: Method -> MethodPlus + Delta` — potentially contract-changing evolution;
- `G4: bounded combinations` — depth- and budget-limited operator sequences.

**Boundary:** The Method Servo may *propose* adaptations or compositions; it does not autonomously certify a new method as validated. Behavioral testing, independent review where necessary, and registry promotion remain separate gates.

### 2.1 Service, generation, and validation are different operations

| Operation | Primary question | Required output |
|---|---|---|
| Servo retrieval | Which known methods might apply? | Ranked candidates with applicability evidence |
| Servo localization | What information is missing for a decision? | Unknowns, candidate probes, or explicit non-identifiability |
| Generative synthesis | How could a method be extended or combined? | Candidate Delta and executable plan |
| Validation | Does the candidate meet its contract? | Test results, failures, and residuals |
| Consolidation | Should this improvement be retained and transferred? | Versioned method record and evidence status |

---

## 3. Multi-Attribute Representation

### 3.1 Objects and their attribute state

Let an object be represented by a set of attributes and relations:

\[
O=(A,R,P), \qquad A=\{a_1,\ldots,a_n\}
\]

where `R` denotes relations between attributes or objects, and `P` denotes provenance. Each attribute should have both a **value state** and an **evidence state**.

An initial state partition may be:

- `KNOWN`: supported by evidence at the required resolution;
- `UNCERTAIN`: candidate values or ranges exist but evidence is insufficient;
- `UNKNOWN`: no justified value is available;
- `INACCESSIBLE`: relevant information exists in principle but cannot be obtained within the current authority or resource envelope;
- `NON_IDENTIFIABLE`: the available observations are consistent with multiple materially different values;
- `CONFLICTED`: sources disagree and the discrepancy has not been resolved.

`UNKNOWN` is not equivalent to `FALSE`, `NULL`, or a zero-valued metric. These distinctions prevent silent fabrication of missing data.

### 3.2 A minimal attribute record

```yaml
attribute_id: method.applicability.input_scale
object_id: method.M-017
value: null
state: UNCERTAIN
candidate_values: [small, medium, large]
resolution_required: medium
source_refs: []
evidence_strength: uncalibrated
observed_at: null
scope: local
owner: method_servo
probe_policy: permitted_sandbox_only
last_checked: null
```

The schema is illustrative; production implementations should use typed fields, stable identifiers, and an explicit source/evidence model. A field such as `evidence_strength` must not be treated as a calibrated probability unless calibration has been demonstrated.

### 3.3 Attributes are not independent by default

Known attributes may constrain unknown ones through relational structure:

\[
\mathcal{C}(A,R,E) \Rightarrow \operatorname{Candidates}(a_u)
\]

However, a relation or correlation is not proof of an attribute's value. The system must distinguish logical entailment, empirical prediction, analogy, and speculative suggestion.

---

## 4. Method Servo: Service Contract

A useful service interface is:

\[
\operatorname{Servo}(T,S,E,\mathcal{M},B,\Pi)
\rightarrow (C,D,U,Q,L)
\]

where:

- `T`: task intent and acceptance criteria;
- `S`: current state and constraints;
- `E`: evidence and provenance;
- `M`: versioned method registry;
- `B`: budget and stopping limits;
- `Pi`: authority, policy, and safety envelope;
- `C`: candidate methods and applicability decisions;
- `D`: proposed deltas or method transformations;
- `U`: unresolved unknowns and residuals;
- `Q`: permitted probes or information requests;
- `L`: lineage, trace, and return status.

### 4.1 Required response states

`REUSE`, `ADAPT`, `COMBINE`, `PROBE`, `GENERATE`, `ABSTAIN`, and `ESCALATE` are distinct outcomes. A Servo may return multiple ranked options, but it must declare which option is actionable under current constraints.

```yaml
request_id: servo-req-008
selected_action: PROBE
candidate_methods:
  - method_id: M-017
    version: 1.2.0
    applicability: unresolved
    blocking_unknowns: [method.applicability.input_scale]
    evidence_refs: [test-suite-004]
proposed_deltas: []
probes:
  - probe_id: scale-boundary-test
    cost_cap: 2
    permission: sandbox
residuals:
  - missing input-scale applicability boundary
escalation_required: false
status: provisional
```

The method registry should contain input/output contracts, invariants, dependencies, failure boundaries, applicability evidence, transfer indices, and version history. If these fields are missing, the system must expose the omission.

### 4.2 Retrieval is a candidate-generation stage

Semantic similarity is one useful signal, but it is not a sufficient applicability test. Candidate ranking may combine:

\[
S(M,T)=w_sS_{semantic}+w_rS_{relational}+w_cS_{contract}
+w_eS_{evidence}-w_fR_{failure}-w_kC_{adaptation}
\]

This is a **design scoring function**, not a measured formula. Weights and normalization must be calibrated or evaluated experimentally. Hard preconditions, permissions, and incompatibilities must be checked separately rather than compensated by a high soft score.

---

## 5. On-Demand Attribute Localization (ODAL)

### 5.1 The key idea

Instead of maintaining every possible index in advance, the system constructs a **task-local index** only when an uncertain attribute is decision-relevant.

\[
K_t \xrightarrow{\text{localization}} I_t(K_t,U_t,R_t)
\xrightarrow{\text{candidate search}} C_t
\xrightarrow{\text{probe}} E_{t+1}
\]

Here `K_t` is the set of known attributes, `U_t` uncertain attributes, `R_t` relational constraints, and `I_t` the on-demand index. The index is a search aid; it need not yield a unique answer.

### 5.2 Trigger conditions

ODAL is triggered when at least one of the following holds:

1. a method precondition is unknown;
2. competing method candidates cannot be distinguished using current attributes;
3. a residual has been localized to an uncertain property;
4. a proposed transfer depends on an unverified structural correspondence;
5. a candidate's expected risk depends materially on a missing boundary condition.

It should *not* be triggered simply because an attribute is absent. A missing attribute that cannot affect the current decision may be left unresolved.

### 5.3 Index lifecycle

```text
Decision-relevant unknown
         |
Find existing index -> applicable? -> use with freshness check
         |
         no
Adapt related index -> sufficient? -> use with provenance
         |
         no
Create temporary index
         |
Search candidates / design probe
         |
Evaluate information gain and cost
         |
Retain | revise | discard | mark unresolved
```

An index may organize candidate methods by structural input shape, dependency topology, transition patterns, invariants, failure cases, calling graph signatures, or validated transfer features. Index choice must be appropriate to the target unknown; no universal index is assumed.

### 5.4 Index validity and maintenance

Each index should record its source objects, scope, creation reason, freshness conditions, known blind spots, cost of refresh, and disposal policy. A local temporary index should not silently become a globally trusted registry feature.

### 5.5 Probe design

For candidate probe `q`, a possible decision rule is:

\[
q^*=\arg\max_{q\in\mathcal{Q}_{allowed}}
\bigl[\operatorname{EVI}(q)-\lambda C(q)-\mu R(q)\bigr]
\]

`EVI` denotes expected value of information relative to the actual decision, not merely reduction in entropy. The expression is illustrative; estimated information value can be noisy and should be assessed against simple baselines such as cheapest-first probing.

A probe must declare: question, observable, test oracle, cost cap, authority, stop condition, and expected evidence update. An unobservable unknown cannot be solved by repeating the same probe.

---

## 6. Local Autonomy and Root Escalation

### 6.1 Delegation contract

Each local Servo request carries:

\[
\mathcal{T}=(Goal,Scope,Budget,Authority,Stop,Return)
\]

`Goal` defines the decision to support; `Scope` defines permitted objects and methods; `Budget` caps work; `Authority` specifies allowed actions; `Stop` gives termination rules; and `Return` specifies the required evidence and residual report.

### 6.2 What the local BU may do

Subject to policy, a local BU may:

- inspect known method metadata and relevant evidence;
- create and discard temporary indexes;
- perform read-only retrieval and approved low-cost probes;
- propose G1/G2/G3 method deltas;
- update provisional local attribute beliefs with provenance;
- return `ABSTAIN` or `UNRESOLVED` without treating these as failures.

It may not grant itself new permissions, bypass policy gates, modify a validated global method without promotion, or execute privileged production changes.

### 6.3 Escalation conditions

Escalate when a task exceeds authority or budget, creates a cross-BU conflict, changes a shared contract, needs an irreversible action, or encounters an unresolved high-impact safety or policy issue. **Novelty by itself is not sufficient grounds for escalation.**

### 6.4 Termination and loops

Every local search must stop on success, budget exhaustion, dominance/pruning, non-identifiability, cancellation, or a defined timeout/iteration cap. Repeatedly revisiting an unchanged state without new evidence should be detected as a loop and stopped. Delta path reuse must obey the implementation's CDE/path-memory rules; the phrase “CDE-compatible” is not a substitute for specifying those invariants.

---

## 7. Integration with Grammar-Constrained Generation

The Servo narrows the candidate pool and identifies applicability gaps before the Generative BU selects an operator.

| Servo finding | Preferred initial response | Generative option |
|---|---|---|
| Method fits contract and evidence | Reuse | None required |
| Small localized gap; contract preserved | Adapt | G1: `M + Delta` |
| Two complementary methods; interfaces compatible | Compose with checks | G2: `M1 + M2 + Delta` |
| Existing method's internal structure is inadequate | Propose new branch | G3: `M -> MPlus + Delta` |
| Multiple changes needed | Stage and test individually | Bounded G4 |
| No credible match | Probe, abstain, or explore | Controlled grammar-external search |

**Crucial separation:** The Servo's assessment of applicability and the Generative BU's proposal of a delta are distinct from behavioral validation. A highly ranked candidate can still fail its contract.

### 7.1 Avoiding search explosion

For `N` methods, unrestricted pairwise composition has `O(N^2)` candidates before considering deltas and deeper compositions. A structural index should produce a smaller candidate subset `k << N` where possible, but this reduction is empirical, not guaranteed. Track both the number of candidates excluded and the quality of excluded candidates to detect over-pruning.

### 7.2 Optional asynchronous explorers

Exploratory threads may suggest new attributes, counterexamples, distant transfer candidates, or index features. They are sidecar services and must return evidence-linked proposals through the same Servo/validation gates. They must not mutate global indexes or methods without authorization.

---

## 8. Worked Example A — Method Applicability Boundary in AI Coding

**Task:** Choose a parsing method for an input pipeline whose data scale is uncertain.

**Known attributes:** Input format, language/runtime, expected output contract, and memory limit.

**Unknown attribute:** Whether the input scale exceeds the current parser's tested performance boundary.

**Naive failure:** Retrieve the semantically closest parser and immediately generate code, assuming applicability.

**ODAL process:**

1. The Servo retrieves methods `M-A` (in-memory parser) and `M-B` (streaming parser).
2. It finds that `M-A` has strong small-input tests but no supported large-input boundary.
3. A temporary index links parser methods to input scale, memory behavior, and known failure cases.
4. A bounded synthetic-load probe is authorized in a sandbox.
5. The observed resource trace updates the applicability evidence; the result may still be inconclusive.
6. If `M-A` remains suitable, reuse it. If not, prefer `M-B` or propose a G1 adaptation.
7. Record the evidence and the remaining unknowns; do not promote a new method solely from one synthetic test.

**Observable metrics:** method-selection correctness, probe cost, false transfer, time-to-valid-plan, and memory regression.

**Counterexample:** If production workload distribution differs materially from the synthetic probe, the inferred boundary may not transfer. The correct output may remain `PROVISIONAL`.

---

## 9. Worked Example B — Structural Transfer Across Scheduling Tasks

**Task:** Determine whether a school-bus routing heuristic can be reused for a pickup-and-delivery problem.

**Known attributes:** Graph-based travel costs, capacity constraints, route feasibility checks, and local improvement moves.

**Unknowns:** Compatibility of pickup-before-delivery precedence, time-window semantics, and objective priorities.

**ODAL process:**

1. Retrieve methods using structural features rather than domain labels alone.
2. Index their feasibility predicates and transition invariants.
3. Compare required precedence constraints against the original heuristic's move operators.
4. Probe whether representative moves preserve feasibility under the new constraints.
5. If only a localized invariant is missing, propose `M + Delta` with a new feasibility filter.
6. If the original search control fails structurally, consider `M -> MPlus + Delta`.
7. Keep transfer status provisional until evaluated against task-specific baselines.

**Critical limit:** Similar graph structures do not imply equivalence of objectives, constraints, or acceptable failure rates.

---

## 10. Worked Example C — SQL Query Optimization

**Task:** Select a rewrite method for a slow SQL query.

**Known attributes:** Query structure, join predicates, database engine, and available indexes.

**Unknowns:** Cardinality distribution, selectivity of a predicate, and optimizer plan stability.

**ODAL process:**

1. The Servo retrieves candidate rewrite methods and checks semantic preconditions.
2. An on-demand index organizes methods by join shape, filter placement, and required statistics.
3. A permitted `EXPLAIN`/statistics probe gathers evidence; production mutation is not permitted.
4. The system proposes a bounded rewrite and verifies semantic equivalence on suitable tests.
5. Performance is measured over representative workloads, not a single lucky query.
6. A failed rewrite becomes a counterexample and a recorded applicability boundary.

**Critical limit:** Query equivalence and performance improvement are separate claims; a faster but semantically incorrect query is not an improvement.

---

## 11. Minimal Algorithms

### 11.1 Servo localization loop

```python
# Pseudocode: policy checks and evidence services are abstract interfaces.
def servo_localize(task, registry, evidence, budget, authority):
    candidates = registry.retrieve(task.known_features, limit=budget.max_candidates)
    checked = check_hard_contracts(candidates, task, authority)
    decision_unknowns = find_decision_relevant_unknowns(checked, task, evidence)

    while decision_unknowns and budget.can_probe():
        target = prioritize_unknown(decision_unknowns, task)
        index = reuse_or_build_local_index(target, checked, evidence, budget)
        probe = choose_permitted_probe(index, target, authority, budget)
        if probe is None:
            mark_unresolved(target, reason="no authorized informative probe")
            break
        result = execute_probe(probe)
        budget.charge(result.cost)
        evidence.record(result, provenance=True)
        checked = reassess_applicability(checked, task, evidence)
        decision_unknowns = find_decision_relevant_unknowns(checked, task, evidence)

    return choose_reuse_adapt_combine_abstain_or_escalate(
        checked, decision_unknowns, evidence, budget, authority
    )
```

This pseudocode omits concurrency, exceptions, cancellation, and transactional persistence. A real implementation must handle them explicitly.

### 11.2 Local index creation policy

```text
IF applicable fresh index exists:
    reuse
ELSE IF a compatible index can be adapted within budget:
    adapt locally
ELSE IF a new index has positive expected decision value and is permitted:
    build temporary index
ELSE:
    return unresolved / abstain

AFTER use:
    persist only if validated benefit exceeds maintenance and pollution costs
```

### 11.3 Decision outputs

Every Servo response should include an `action`, `evidence_refs`, `remaining_unknowns`, `budget_used`, `scope`, `status`, and `next_owner`. If the action is `ESCALATE`, the reason and requested authority must be explicit.

---

## 12. Safety, Consistency, and Evidence Invariants

**INV-01 — No fabricated attribute closure.** Unknowns remain unknown unless new evidence supports a change.

**INV-02 — Evidence lineage.** Every promoted attribute or applicability judgment records its supporting source and method of inference.

**INV-03 — Contract separation.** Soft similarity scores cannot override hard method preconditions.

**INV-04 — Budgeted search.** Every probe, temporary index, and recursive expansion consumes an accountable budget.

**INV-05 — Local authority.** No BU expands its own permissions or mutates global validated state without the required gate.

**INV-06 — Loop termination.** Search stops under explicit iteration, time, evidence-stagnation, or cost limits.

**INV-07 — Candidate/validated distinction.** A candidate method is not labeled validated based solely on generation or one passing probe.

**INV-08 — Version consistency.** Index entries refer to identifiable method versions; stale or invalidated entries are refreshed or marked stale.

**INV-09 — Failure preservation.** Negative evidence and counterexamples remain available for future selection and falsification.

**INV-10 — Explicit leftover.** Inconclusive or inaccessible questions are returned as structured residuals.

---

## 13. Validation Program and Ablations

### 13.1 Research questions

- **RQ-01:** Does ODAL reduce root escalations without reducing correctness?
- **RQ-02:** Does structural attribute indexing outperform semantic retrieval for method applicability?
- **RQ-03:** When does index creation cost exceed its downstream benefit?
- **RQ-04:** Does the Servo's abstention policy reduce unsupported method transfers?
- **RQ-05:** Can local probes resolve decision-relevant uncertainty under strict budgets?
- **RQ-06:** Do method deltas retained from these tasks improve future unseen-task performance?

### 13.2 Baselines

| Baseline | Description |
|---|---|
| B0 — LLM direct | Generate a method recommendation without explicit registry or index |
| B1 — Static semantic retrieval | Retrieve top-k methods and select without ODAL |
| B2 — Root-first routing | Escalate each uncertain attribute to central coordination |
| B3 — Static structural index | Use precomputed structural features only |
| B4 — Full proposal | Method Servo + ODAL + bounded local probes and abstention |

Match token, tool, compute, and human-review budgets wherever feasible. Include tasks where the correct response is **abstention** or **non-identifiability**, not just tasks with a discoverable answer.

### 13.3 Primary measurements

- applicability precision and recall;
- unsupported-transfer and forced-match rates;
- local uncertainty-resolution rate;
- root escalations per completed task;
- time and cost per correct method selection;
- temporary index creation/maintenance overhead;
- probe informativeness and false certainty;
- held-out transfer and longitudinal method-reuse gains;
- safety or authority violations (target: zero in controlled tests).

Report distributions and failure cases, not only mean scores. Distinguish *fewer escalations* from *better decisions*: suppressing necessary escalation is not success.

### 13.4 Ablations

Remove one component at a time: dynamic indexes, structural features, local probes, abstention, version-aware provenance, and evidence-driven re-ranking. Compare against full B4 under the same budget.

### 13.5 Falsification criteria

The hypothesis that ODAL is beneficial is weakened or rejected if, at comparable correctness and authority compliance, it consistently increases cost or latency without meaningful gains in applicability or reduced coordination. Likewise, if a static index matches ODAL across realistic changing tasks, the extra dynamic machinery may not be justified.

---

## 14. Failure Modes and Countermeasures

| Failure mode | Mechanism | Countermeasure |
|---|---|---|
| Attribute hallucination | Missing value inferred without evidence | Typed unknown states, provenance gate |
| Spurious correlation | Known feature treated as proof of unknown feature | Distinguish entailment from prediction; probe |
| Index proliferation | New indexes created for every task | Reuse-first policy, TTL, retention threshold |
| Index staleness | Method version changes | Version keys, invalidation, refresh |
| Over-pruning | Relevant method excluded early | Recall audits, sampled open search |
| Forced match | Servo never abstains | Explicit abstention outcome and tests |
| Probe loops | Repeated low-value tests | Evidence-stagnation stop rule |
| Hidden escalation | Local BU bypasses root policy | Auditable authority contracts |
| Root overload | Every unknown escalated | Local bounded delegation |
| Excessive local autonomy | Conflicting changes or budget runaway | Caps, leases, conflict detection, rollback |
| Method pollution | Weak proposals enter trusted registry | Independent validation and promotion |
| Evidence double counting | Correlated tests treated as independent | Lineage tracking and grouped evidence |

---

## 15. Relationship to Existing SI Research Directions

**WE-SIO / OCSRE:** Multi-attribute objects and structural operations provide a natural representation substrate for ODAL. This extension does not assume that all object fields are observable or that every index is native to a particular storage engine.

**CDE:** Dynamic candidate generation, localized delta changes, state containers, and explicit termination constraints inform the search controller. Implementations should define path memory, undo, and no-reuse semantics rather than merely importing terminology.

**AQSI:** Autonomous questioning can propose new attribute probes or missing dimensions. It is an optional source of exploration, not a mandatory stage in every Servo request.

**MET / DGML-IFL:** Method evolution, transfer, counterexamples, and falsification supply the evidence discipline for determining whether an adaptation should persist.

**SP-READTI:** Active waiting, evidence-aware confidence, and avoiding premature answers motivate the `PROBE` and `ABSTAIN` outputs.

**RP-001:** The six-BU loop remains responsible for broader execution, validation, archiving, and iterative learning. This extension specifies one service boundary within that loop.

These are proposed conceptual and architectural connections; they do not establish empirical integration or cross-repository conformance.

---

## 16. Open Residuals

**ODAL-R01 — Attribute ontology.** What minimal schema supports method applicability across SQL, coding, scheduling, robotics, and scientific reasoning without collapsing important domain distinctions?

**ODAL-R02 — Index selection.** How should the controller choose between relational, structural, statistical, and semantic indexes?

**ODAL-R03 — Non-identifiability detection.** How can the system recognize that no permitted observation can resolve a target attribute?

**ODAL-R04 — Probe calibration.** How accurately can expected value of information be estimated from sparse tests?

**ODAL-R05 — Dynamic index retention.** What benefit threshold justifies promoting a temporary index to persistent infrastructure?

**ODAL-R06 — Local-root boundary.** Which decisions truly require cross-BU arbitration, and how can escalation policy be learned without bypassing hard authority limits?

**ODAL-R07 — Transfer-index validity.** How can a structural correspondence be tested before adapting a method across domains?

**ODAL-R08 — Registry consistency.** How should distributed Method Servo instances reconcile conflicting evidence and method versions?

**ODAL-R09 — Causal versus predictive attributes.** Which inferred relationships are safe to use for selection, and which demand intervention or stronger testing?

**ODAL-R10 — Longitudinal benefit.** Does the index-and-Servo architecture create durable method learning rather than simply spending more computation per task?

---

## 17. Suggested Next Artifacts and Interfaces

The next engineering step is to specify machine-checkable interfaces in:

- `specs/SPEC-005-On-Demand-Attribute-Index-and-Local-Autonomy.md` — typed attribute states, index lifecycle, task contract, escalation and termination;
- `specs/SPEC-006-Confidence-Governed-Plan-and-Execution-Contract.md` — confidence, budgets, authority, plan and probe evidence;
- `examples/EX-005-On-Demand-Attribute-Search-and-Local-Resolution.md` — a reproducible local resolution trace;
- `research/TESTABLE-HYPOTHESES.md` — experimental protocol and thresholds;
- `research/OPEN-RESIDUALS-AND-RELAY.md` — outstanding questions and handoff ownership.

These are planned companion files and should not be treated as already present until created.

A minimum conformance fixture should contain one successful local resolution, one non-identifiable unknown, one stale index, one policy-blocked probe, one justified root escalation, and one incorrect method transfer caught by validation.

---

## 18. Conclusion

Method Servo becomes substantially more useful when it can identify **which missing attribute matters**, construct a bounded local search around known structural evidence, and return a justified action or explicit unresolved result. On-demand indexing avoids requiring a universal precomputed index; bounded local autonomy avoids treating every novel question as a root-level governance event. Neither feature eliminates the need for independent validation, versioned evidence, and authority controls.

The central research claim is **testable but unproven**: combining Method Servo with on-demand attribute localization may improve applicability selection, reduce unnecessary escalation, and support more efficient grammar-constrained method generation. The decisive evidence will be budget-normalized comparisons, honest abstention, failure preservation, and longitudinal transfer—not the elegance of the architecture alone.

**Relay principle:** *Known attributes guide the search; evidence bounds the conclusion; local authority bounds the action; residuals preserve what remains unknown.*

---

*End of EXT-002 — Method Servo and On-Demand Attribute Localization.*
