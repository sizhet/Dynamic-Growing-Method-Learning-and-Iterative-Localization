# EXT-005 — SOS Transition Index and CEVI-Guided Method Transfer

**RP-003: Question Generation, Intelligence Servo, and Two-Stage Method Planning**  
**Version:** 0.1.0 (research draft)  
**Status:** Proposed retrieval architecture and falsifiable engineering hypotheses; not a demonstrated general transfer algorithm  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-22

## Abstract

This extension develops a minimal **State–Operation–State (SOS)** representation for retrieving reusable *changes*, not merely similar starting states or named methods. It proposes three complementary entry points—source-state retrieval, target-state retrieval, and **transition-oriented retrieval**—supported by operation metadata, contextual constraints, evidence, and validation records. A user or planning Brain Unit (BU) can search for historical transformations aligned with a desired direction of change, then compare the two ends of each retrieved transition using **Contextual Equality, Validation, and Intelligence (CEVI)** principles: equivalence is purpose-, perspective-, granularity-, and context-bounded, not literal equality. The Servo BU ranks candidates and exposes applicability assumptions, uncertainty, counterexamples, and low-cost validation steps to the ActionGraph/ERD/Prompt planning stage.

The near-term contribution is an **inspectable retrieval-and-recommendation MVP**, not a universal theory of analogical reasoning or automatic cross-domain transfer. Successful and failed transitions are both preserved. The extension connects RP-003 to MET, DGML-IFL, CDE, Positive/Negative/Alternating CCC, and CEVI without presuming that their full architectures must be implemented first.

## 1. Motivation: retrieve the transformation

A common retrieval workflow asks: *Which earlier problem resembles the present one?* Another asks: *Which method name is associated with this task?* Both can miss a useful analogy when source objects and vocabularies differ but the desired **structural change** is comparable.

Examples include reducing a school-bus fleet while respecting ride-time constraints, consolidating cloud instances while meeting service-level requirements, and reducing idle machines while preserving production throughput. These are not equivalent problems. Yet they may share an operation pattern such as **resource consolidation under hard service constraints**. The hypothesis is that a transition-oriented index can surface such patterns more reliably than state-only retrieval in some settings.

**Central research question:** When does searching a representation of *how a state changed* improve the discovery of applicable operations compared with searching states, methods, or text alone?

**Immediate engineering objective:** return a small, evidence-linked set of candidate operations with explicit prerequisites and falsification tests, within a fixed time and retrieval budget.

## 2. Scope and non-goals

### 2.1 In scope for RP-003 MVP

- A canonical SOS record with provenance, constraints, and observed outcome.
- Separate searchable views of State A, State B, Operation, and the transition signature.
- Query by present state, desired target, desired delta, and constraints.
- Coarse retrieval followed by CEVI-guided, two-ended applicability checks.
- Positive and negative evidence, scores with interpretable components, and abstention.
- A small reproducible example corpus, explicit baselines, and held-out evaluation.
- A handoff contract from Servo to ActionGraph planning and Validation.

### 2.2 Deliberately out of scope

- Universal semantic alignment or a single cross-domain distance metric.
- Guaranteed causal transfer, optimality, or safe autonomous execution.
- A production-scale vector database, knowledge graph, or distributed index.
- Fully learned transition embeddings, unrestricted agent self-evolution, or automatic ontology rewriting.
- Fixed assignment of Residual/Gap handling to a particular BU.

The architecture is intentionally provisional: **Minimum Viable Structure, Maximum Observable Learning**.

## 3. Definitions and distinctions

### 3.1 Canonical SOS

\[
SOS_i=(S_{A,i}, O_i, S_{B,i})
\]

- **State A:** recorded pre-operation state, including the relevant representation and measurement conditions.
- **Operation:** action, policy, algorithm, intervention, or method fragment applied between states.
- **State B:** recorded post-operation state, with observed rather than merely intended outcomes clearly marked.

The SOS triplet is the conceptual kernel. The engineering record adds context and evidence:

\[
T_i=(S_{A,i},O_i,S_{B,i},C_i,E_i,V_i)
\]

Here \(C_i\) contains constraints, assumptions, environment, and perspective; \(E_i\) contains provenance and supporting/contradictory observations; and \(V_i\) records validation status. The added fields are not a claim that every domain shares a universal state schema.

### 3.2 Transition signature

A **transition signature** is a task-relative description of change:

\[
\tau_i^{(p)}=\phi_p(S_{B,i})-\phi_p(S_{A,i}),
\]

where \(\phi_p\) is a declared perspective-specific representation. The subtraction is meaningful only when the representation supports it. For categorical or graph states, the signature may instead be an edit sequence, predicate change set, constraint delta, or typed transformation descriptor:

\[
\tau_i^{(p)}=\operatorname{Diff}_p(S_{A,i},S_{B,i}).
\]

**Do not silently subtract incompatible quantities or equate a shared numerical direction with shared causality.**

### 3.3 Transfer versus similarity

- **Similarity:** comparable features under a specified metric.
- **Contextual equivalence (CEVI):** sufficiently interchangeable for a declared decision, perspective, and validation boundary.
- **Applicability:** the operation's prerequisites and safety constraints plausibly hold in the target context.
- **Transfer success:** executing or simulating an adapted operation meets predefined acceptance criteria.

A high similarity score is only a retrieval signal; it does not establish applicability or transfer success.

## 4. Four retrieval views and why they differ

| View | Indexed object | Typical query | Main limitation |
|---|---|---|---|
| State-A index | Source-state features and constraints | “Where have we started from a similar condition?” | Similar starting points may require different actions |
| State-B index | Achieved target states and outcome features | “Who reached a comparable result?” | Similar outcomes may arise from incompatible mechanisms |
| Operation index | Operation type, prerequisites, parameters, costs | “Which operations consolidate resources?” | Method labels can be broad or misleading |
| **Transition index** | Direction, delta, graph edits, constraint-preserving change | “Which operations produced this kind of change?” | Directional similarity alone can produce false analogies |

The **transition index is the focal proposal**, but its effectiveness must be compared with the other three views and combinations of them. A transition record should point back to the same canonical SOS identifier; indexes are materialized views, not four disconnected archives.

### 4.1 Minimal physical implementation

For an MVP, use a small JSONL/SQLite corpus and explicit feature extractors:

1. Exact keys / inverted lists for operation family, domain, constraint types, and categorical tags.
2. Numeric or symbolic features for measurable change directions and magnitudes.
3. Optional approximate-nearest-neighbor or embedding search for unstructured descriptions.
4. Candidate union and reranking; never infer success from retrieval rank alone.

**Hash maps** support exact or bucketed lookup; they do not solve relaxed semantic matching by themselves. **Two-way search** here means using both source and target evidence to narrow candidates; it does not imply that every operation is reversible. The acronym **DFT** must be formally defined before it becomes a required implementation component. No particular index technology is mandatory in v0.1.0.

## 5. Query formulation: desired change rather than only desired destination

A request can be expressed as:

\[
q=(S_{now},G,\Delta^*,C^*,P,B),
\]

where \(G\) is the target or goal, \(\Delta^*\) is the desired change, \(C^*\) the hard/soft constraints, \(P\) the perspective set, and \(B\) the search budget. Fields may be partial or unknown.

Example: “Reduce vehicle count without violating capacity or maximum ride-time limits.” A transition query can emphasize **fewer resources + preserved hard constraints**, while State-A retrieval checks fleet and demand conditions and State-B retrieval checks achieved outcomes.

The Servo BU may ask for missing constraints or return *insufficient evidence*. It should not fabricate a complete target state from a vague request.

## 6. CEVI-guided two-ended comparison

For a historical transition \(T_i\) and target task \(q\), assess separately:

\[
M_A=\operatorname{CEVI}(S_{now},S_{A,i}\mid p_A,c_A),
\]
\[
M_B=\operatorname{CEVI}(G,S_{B,i}\mid p_B,c_B),
\]
\[
M_\tau=\operatorname{Match}(\Delta^*,\tau_i\mid p_\tau,c_\tau).
\]

The three comparisons need not use the same feature space. The **CEVI boundary** must specify: purpose of comparison, perspective, granularity, tolerance/relaxation, relevant constraints, and evidence provenance.

A practical gate order is:

1. **Hard incompatibility gate:** exclude verified violations of non-negotiable prerequisites or safety constraints.
2. **Source applicability:** check whether the operation can start from the present state, possibly after bounded adaptation.
3. **Target and delta fit:** check whether the observed historical change points toward the requested outcome.
4. **Evidence quality:** inspect whether State B was observed, simulated, estimated, or merely asserted.
5. **Counterexample scan:** retrieve cases where the same operation failed in a similar context.
6. **Low-cost probe:** recommend simulation, unit test, or bounded trial before execution.

**Important:** CEVI here is an interface to contextual comparison, not a claim that a complete CEVI engine already exists in the MVP.

## 7. Ranking, abstention, and uncertainty

A transparent candidate-ranking *heuristic* may be written as:

\[
R_i = w_A M_{A,i}+w_B M_{B,i}+w_\tau M_{\tau,i}
+w_E E_i-w_C C_i-w_F F_i,
\]

where \(E_i\) is evidence quality, \(C_i\) adaptation cost, and \(F_i\) a penalty for relevant failure evidence. Scores must be normalized or calibrated before combining; otherwise the expression is only a design sketch. **Hard constraints are gates, not soft penalties** that can be outweighed by attractive scores.

For the MVP, prefer a decomposed scorecard over a single opaque number:

| Field | Meaning |
|---|---|
| `source_fit` | Similarity/applicability at State A |
| `target_fit` | Alignment of achieved State B with goal |
| `transition_fit` | Alignment of observed change with desired delta |
| `precondition_status` | pass / fail / unknown |
| `evidence_strength` | observed / simulated / asserted; plus quality |
| `counterexample_risk` | Scoped contradictory evidence |
| `adaptation_cost` | Estimated changes needed before use |
| `recommendation` | probe / consider / reject / abstain |

A candidate can rank highly for exploration while remaining **unapproved for execution**. Low evidence, unresolved prerequisites, and out-of-distribution tasks should trigger abstention or additional probing.

## 8. Negative evidence and CCC integration

Historical failure records should not be discarded. They support **Negative CCC**: exclude a candidate *within the failure's verified scope*, or downgrade it when the evidence is weak. Positive examples support **Positive CCC** across multiple perspectives. Alternating CCC revisits candidate selection after a new probe or counterexample.

A record such as “resource consolidation violated maximum latency under burst traffic” should not become “resource consolidation never works.” The exclusion scope includes burst-traffic conditions, latency limits, system configuration, and confidence in the observation.

A bounded cycle is:

1. Retrieve candidate transitions using positive evidence.
2. Localize likely precondition mismatches and counterexamples.
3. Reject hard-invalid candidates; retain conditional alternatives.
4. Probe top surviving candidates with low-cost tests.
5. Update evidence and rerank; stop on budget, acceptance, or insufficient progress.

See `EXT-003-Positive-Negative-and-Alternating-CCC.md` for the proposed common candidate-refinement interface.

## 9. Relationship to CDE, MET, DGML-IFL, and AQSI

- **MET:** SOS records may become reusable Method Transfer Units or supply their operational evidence; an SOS record is not automatically a generalized method.
- **DGML-IFL:** failures and mismatches localize the conditions under which a transfer breaks; counterexamples constrain generalization.
- **CDE:** candidate adaptations may be represented as state/plan deltas with traceable branches and rollback; full CDE execution is not required for retrieval MVP.
- **AQSI / Question Generation BU:** an unexplainable transfer failure may become a candidate Root Question, but ownership and prioritization are left open.
- **Servo Self-Evolution:** logged retrieval outcomes can later improve indexing and routing policies, subject to independent validation and rollback.

These are **integration hypotheses and interfaces**, not evidence that the combined architecture is already implemented.

## 10. Handoff to the two-stage planning process

### 10.1 TaskGraph / PRD stage

The planning BU may request **coarse transfer opportunities**: method families, precedent transitions, possible goal decompositions, and risk notes. This stage should not commit to a specific operation solely because it appears analogous.

### 10.2 ActionGraph / ERD / Prompt stage

The planning BU requests **deep transition retrieval and applicability analysis**: exact prerequisites, input/output contracts, adaptation steps, counterexamples, validation probes, fallback actions, and evidence links. It then maps accepted candidate operations into ActionGraph nodes.

If a transition reveals that a TaskGraph objective is infeasible, the system should be able to propose a **backward TaskGraph revision** with explicit justification rather than indefinitely patching the ActionGraph.

### 10.3 Minimal recommendation contract

```yaml
recommendation_id: REC-001
query_id: Q-001
sos_id: SOS-017
operation_ref: OP-resource-consolidation
source_fit: 0.78          # illustrative, not calibrated
target_fit: 0.72          # illustrative, not calibrated
transition_fit: 0.85      # illustrative, not calibrated
precondition_status: unknown
required_adaptations:
  - check_capacity_and_peak_demand
supporting_evidence:
  - EV-023
counterexamples:
  - EV-031
next_validation: run_capacity_and_ride_time_simulation
decision: probe
execution_authorized: false
```

The `execution_authorized` flag is explicit to prevent a retrieval recommendation from being confused with permission to act.

## 11. Minimal data contracts

A practical SOS record can be serialized as follows:

```json
{
  "sos_id": "SOS-017",
  "domain": "resource_scheduling",
  "state_a": {"resource_count": 12, "service_violations": 0},
  "operation": {
    "family": "constraint_aware_consolidation",
    "parameters_ref": "PARAM-017"
  },
  "state_b": {"resource_count": 10, "service_violations": 0},
  "transition": {
    "resource_count_delta": -2,
    "constraint_preservation": ["service_violations=0"]
  },
  "context": {
    "perspective": ["resource_efficiency", "service_feasibility"],
    "hard_constraints": ["service_violations=0"],
    "environment_ref": "ENV-017"
  },
  "evidence": {
    "kind": "simulation",
    "source_ref": "SIM-017",
    "counterexample_refs": []
  },
  "validation": {
    "status": "simulated_only",
    "acceptance_ref": "VAL-017"
  }
}
```

**Illustrative synthetic data only.** The two resource counts do not establish general transferability or real-world performance. Production data should include timestamps, units, versioned feature definitions, access controls, and missing-data indicators as needed.

## 12. Bounded retrieval algorithm (MVP pseudocode)

```text
function SOS_RETRIEVE(query, archive, budget):
    assert query.hard_constraints are explicit or marked unknown
    views = build_query_views(query)  # A, B, O, transition
    ids = union(topK(index.search(views[v])) for v in enabled_views)
    candidates = []

    for id in ids while within(budget):
        t = archive[id]
        if verified_hard_incompatibility(t, query):
            log_scoped_rejection(id)
            continue
        fit = compare_A_B_and_transition(t, query, perspectives=query.P)
        pre = check_preconditions(t.operation, query)
        neg = retrieve_relevant_counterexamples(t, query)
        candidates.append(scorecard(t, fit, pre, neg))

    candidates = rank_with_explicit_uncertainty(candidates)
    if no_candidate_meets_probe_threshold(candidates):
        return ABSTAIN_WITH_RESIDUALS(candidates)
    return TOP_CANDIDATES_WITH_PROBES(candidates)
```

This algorithm **retrieves and recommends**. It does not execute the operation, mutate the archive automatically, or promote an unverified adaptation to a validated method.

## 13. Worked example: scheduling transfer without false equivalence

### 13.1 Target task

A school transportation planner asks whether a fleet can be reduced from 12 vehicles while preserving maximum ride-time and capacity constraints. The target operation and achievable count are unknown.

### 13.2 Historical candidates

| SOS | Historical context | Operation | Observed change | Main concern |
|---|---|---|---|---|
| T1 | School-route simulation | Route consolidation | 12 → 10 vehicles; constraints satisfied in simulation | Same domain; demand assumptions may differ |
| T2 | Cloud resource scheduling | Capacity-aware consolidation | 12 → 9 instances; service targets satisfied in simulation | Cross-domain mapping may be invalid |
| T3 | School-route simulation | Aggressive consolidation | 12 → 8 vehicles; ride-time constraint violated | Negative CCC exclusion under comparable limits |

These are **fabricated instructional cases**, not empirical findings.

### 13.3 Retrieval and CEVI checks

1. State-A search retrieves T1 and T3 because fleet structure is similar.
2. Transition search also retrieves T2 because the desired direction is resource reduction under service constraints.
3. CEVI-guided comparison recognizes T2 as a *structural analogy*, not an interchangeable operation: passenger routes, geographic travel, and ride-time constraints have no direct cloud-instance equivalent.
4. Negative CCC identifies T3's verified ride-time violation and excludes that specific operation/configuration under matching constraints.
5. Servo recommends T1 for bounded simulation; T2 remains an analogy worth inspecting, not an executable school-route plan.

**Outcome:** the method retrieves potentially useful patterns without treating numeric similarity or a shared goal as proof of transfer.

## 14. MVP experiment design

### 14.1 Dataset

Create a small versioned corpus of SOS records with at least two domains and both successful and failed cases. Partition by **task family or scenario**, not only by individual record, to reduce leakage from near-duplicate transitions. Include out-of-distribution and missing-prerequisite queries.

### 14.2 Baselines

| System | Retrieval features | Purpose |
|---|---|---|
| B0 | Keyword / text search | Low-cost lexical reference |
| B1 | State-A only | Conventional source-state matching |
| B2 | State-A + State-B | Two-ended matching without transition features |
| B3 | Operation family only | Named-method lookup |
| P1 | Transition-aware + A/B checks | Test the transition index contribution |
| P2 | P1 + CEVI boundary + negative evidence | Test bounded transfer and counterexample handling |

Keep the same corpus, query set, top-K limit, and compute budget across comparable conditions. Use ablations to isolate each added capability.

### 14.3 Metrics

- **Recall@K / Precision@K:** relevance of retrieved operation candidates, judged with a preregistered rubric.
- **Applicability precision:** fraction of recommended candidates meeting declared prerequisites.
- **False-transfer rate:** fraction of recommended operations rejected by held-out applicability or execution checks.
- **Validation yield:** proportion of recommended low-cost probes producing actionable information.
- **Time / token / compute cost:** efficiency under matched budgets.
- **Abstention quality:** whether the system declines unsupported transfers appropriately.
- **Trace completeness:** fraction of recommendations with source, assumptions, counterexamples, and test plan.

No metric alone establishes general intelligence or ASI.

### 14.4 Falsifiable hypotheses

**H1 — Transition benefit.** Under controlled query sets, P1 improves relevant operation Recall@K over B1 for tasks where source-state vocabulary differs but change structure is shared. **Falsified** if no robust improvement is observed or gains disappear after controlling for additional features and compute.

**H2 — CEVI safety benefit.** P2 lowers false-transfer rate relative to P1 at comparable useful-retrieval yield. **Falsified** if the gate mostly rejects valid transfers or does not improve applicability precision.

**H3 — Negative evidence benefit.** Scoped failure records reduce repeated invalid recommendations without suppressing unrelated valid adaptations. **Falsified** if exclusion overgeneralizes or fails to reduce recurring errors.

**H4 — Budgeted utility.** Multi-view retrieval provides better validated candidates per unit cost than exhaustive search. **Falsified** if the index overhead outweighs the gains at MVP scale.

## 15. Failure modes and safeguards

| Failure mode | Symptom | MVP safeguard |
|---|---|---|
| Superficial delta match | Same numerical improvement, different causal structure | Check operation prerequisites and domain-specific constraints |
| Target leakage | Evaluation uses near-identical records | Scenario-level held-out splits |
| Outcome confusion | Claimed success treated as observed success | Distinguish observed, simulated, and asserted evidence |
| Over-relaxed CEVI | False equivalence across domains | Explicit comparison purpose, tolerance, and hard gates |
| Overbroad exclusion | One failure eliminates an entire method family | Scope each negative record |
| Irreversible operation | Two-way search assumes reversibility | Treat reverse lookup as evidence search, not inverse execution |
| Score gaming | High rank hides unknown prerequisites | Decomposed scorecard and abstention |
| Archive contamination | Failed probe stored as successful method | Validation status and immutable provenance |
| Budget explosion | Many perspectives and adaptations explored | Top-K, bounded depth, stopping rules |

## 16. Open residuals: do not prematurely close the architecture

1. **Transition representation:** which typed change descriptors transfer best across domains without erasing essential constraints?
2. **Perspective choice:** should Servo choose perspectives heuristically, from task metadata, or through learned policies?
3. **CEVI boundary:** what constitutes sufficient equivalence for retrieval versus actual operation execution?
4. **Causality:** when can observed transition evidence support a causal claim, and what additional interventions are needed?
5. **Index strategy:** at what corpus scale do specialized transition indexes outperform simple metadata and brute-force comparison?
6. **Failure generalization:** how should one failed transition influence other contexts and operation variants?
7. **Residual routing:** which BU should own an unresolved mismatch? **Do not fix this in RP-003 v0.1.0.**
8. **Method abstraction:** when does a collection of SOS records justify promotion into a reusable method unit?
9. **Self-evolution:** how should retrieval performance feedback alter Servo policies without contaminating independent validation?
10. **Privacy and provenance:** how should sensitive state traces be minimized or access-controlled before cross-task reuse?

These questions are to be investigated through examples and validation, not solved by adding speculative BU layers now.

## 17. Integration and relay plan

### Immediate deliverables

- `specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md`: canonical fields, query/recommendation contracts, and conformance checks.
- `examples/EX-003-SOS-Transition-Retrieval-Lab.md`: synthetic corpus, baselines, expected traces, and evaluation rubric.
- `specs/SPEC-002-Adaptive-Servo-Search.md`: budgeted multi-view routing interface.
- `specs/SPEC-003-Two-Stage-Planning-Loop.md`: coarse PRD versus deep ERD transfer handoff.
- `figures/Fig-003-SOS-Transition-Retrieval.png`: index architecture and CEVI/CCC validation gates.

### Future relay, only after evidence

Potential extensions include learned transformation embeddings, graph-edit and causal-mechanism indexing, multi-hop transition composition, adaptation-cost prediction, distributed experience libraries, and Servo policy evolution. Each requires its own baseline and failure analysis before promotion to the core architecture.

## 18. Claims and evidence discipline

| Claim | Current status | Required evidence |
|---|---|---|
| State–action–next-state records are useful primitives | Established in several existing research traditions | Appropriate prior-work review and citations in future publication |
| A transition-oriented index is a useful RP-003 engineering design | Proposed architecture | Working implementation and inspectable traces |
| Transition retrieval improves cross-domain transfer | Untested hypothesis | Held-out, budget-matched baseline comparison |
| CEVI-guided gates reduce false transfer | Untested hypothesis | Applicability and false-transfer experiments |
| SOS + CCC + Servo enables autonomous method evolution | Long-term conjecture | Multi-stage runtime evidence, independent validation |

Related traditions include case-based reasoning, planning transition models, experience replay, model-based reinforcement learning, skill/option reuse, and analogical transfer. **This extension does not claim academic novelty for indexing transitions in general.** Its proposed research contribution is the specific, testable combination of transition-oriented retrieval, two-ended contextual matching, scoped counterevidence, and an MVP planning handoff.

## 19. Conclusion

**Retrieve transformations; verify applicability; recommend probes before action.** SOS provides a compact experience unit. The Transition Index makes the *direction and structure of change* searchable. CEVI constrains what it means for two states or changes to be equivalent for a particular purpose. CCC brings positive and negative evidence into candidate refinement. Servo turns the resulting evidence into ranked, traceable recommendations for the ActionGraph planning stage.

The decisive question is empirical: **Does this combination find more genuinely usable operations, at acceptable cost and with fewer false transfers, than simpler retrieval?** RP-003 should answer that question with a small corpus and a reproducible lab before enlarging the architecture.

---

**Research principle:** *Minimum Viable Structure, Maximum Observable Learning.*  
**License context:** Apache-2.0 (subject to the parent repository's actual license and attribution files).  
**Suggested citation:** Tan, Sizhe, and GPT-Obot. “EXT-005 — SOS Transition Index and CEVI-Guided Method Transfer.” RP-003 research draft, v0.1.0, 2026.
