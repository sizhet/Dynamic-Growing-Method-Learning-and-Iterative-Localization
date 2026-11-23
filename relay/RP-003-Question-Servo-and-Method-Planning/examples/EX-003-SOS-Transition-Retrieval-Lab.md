# EX-003 — SOS Transition Retrieval Lab

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Version:** v0.1.0 (research example)  
**Status:** Proposed reproducible MVP experiment; no empirical results claimed  
**Authors:** Sizhe Tan & GPT-Obot  
**Related:** `SPEC-001-Minimum-BU-Interfaces-and-Relay-Contracts.md`, `SPEC-002-Adaptive-Servo-Search.md`, `SPEC-004-SOS-Transition-Record-and-Retrieval.md`, `EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md`, `EX-001-Minimum-Method-Learning-Loop.md`, `EX-002-Adaptive-Servo-Search-Lab.md`

## Abstract

This lab evaluates whether indexing *state transitions* improves the discovery of reusable method candidates compared with searching initial states, desired outcomes, or operation names alone. A transition is represented as **State A → Operation → State B (SOS)**, with contextual constraints, provenance, validation and perspective-dependent change signatures. The lab uses small, fully specified synthetic scheduling fixtures, deliberately includes misleading near-matches and failed transfers, and separates **retrieval relevance**, **transfer feasibility**, and **independently validated improvement**.

The MVP is a deterministic, local experiment: JSON/JSONL records, explicit feature extraction, bounded candidate ranking, a simple exact feasibility checker, and replayable traces. CEVI-inspired contextual matching is implemented as declared comparison rules, not as a claim of universal equivalence. **Minimum Viable Structure, Maximum Observable Learning.**

---

![Fig-003 — SOS Transition Retrieval](../figures/Fig-003-SOS-Transition-Retrieval.png)

**Figure 3. SOS Transition Retrieval.** Historical State-A, Operation, and State-B records are indexed to support transition-oriented retrieval. CEVI-guided comparison and context-scoped negative evidence help rank candidates, while independent validation determines whether a retrieved operation can be transferred successfully.

---

## 1. Research question and falsifiable hypotheses

**Primary question:** Under identical candidate corpora and validation budgets, does a Transition Index recover more feasible, useful operation candidates than State-A, State-B or Operation-only retrieval?

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H1 | Transition-aware retrieval improves valid-candidate Recall@k on tasks requiring a change of perspective | No positive improvement against the strongest simple baseline across preregistered tasks |
| H2 | Explicit two-ended contextual checks reduce false transfers | False-transfer rate is unchanged or higher at comparable recall |
| H3 | Negative transfer evidence reduces repeated invalid recommendations | Repeated invalid proposals do not decrease after negative records are enabled |
| H4 | Bounded Servo refinement improves validated gain per query cost on at least some tasks | Fixed retrieval matches or exceeds it within uncertainty and budget |
| H5 | Provenance and trace requirements enable exact deterministic replay | Repeated runs with identical corpus, policy, and seed diverge without an explained cause |

These are **hypotheses**, not results. Report unfavorable and inconclusive outcomes.

## 2. Experimental boundaries

### In scope

- Store observed or simulated SOS transitions, including failures and inconclusive trials.
- Build four elementary retrieval views: `state_a`, `state_b`, `operation`, and `transition`.
- Compare source-state compatibility, target-state desirability, transition direction, and operation preconditions.
- Apply hard-constraint gates before any candidate is recommended for execution.
- Test retrieval against an independent deterministic validator.
- Measure quality, cost, negative transfer, and replayability.

### Out of scope

- Proof that historical operation `O` caused observed change `Δ`.
- Universal semantic equivalence across unrelated domains.
- Self-modifying Servo, autonomous execution in production, neural embeddings, distributed indexes.
- Permanent allocation of Residual/Gaps to any BU.
- Claims of optimal scheduling or general method-learning superiority.

## 3. Fixture domain: two-machine scheduling

We use a non-preemptive, independent-job scheduling toy problem with two identical machines. Jobs are indivisible, each job runs on exactly one compatible machine, and each machine processes its assigned jobs sequentially. No release times, setup costs or precedence constraints exist in **this fixture**; introducing any requires a separate fixture version and validator.

For schedule `S`, let `L_m(S)` be the sum of job durations assigned to machine `m`, and define:

\[
\operatorname{makespan}(S)=\max_{m\in\{M1,M2\}}L_m(S).
\]

A valid single-move operation `move(Ji, Mx, My)` must preserve unique assignment, compatibility, and any declared move limit. The validator calculates loads from the assignments rather than trusting a recorded `state_b`.

### 3.1 Corpus fixture C1 (synthetic)

All durations are in arbitrary time units. Each row is a separate independent historical scenario; it is **not** a measured experiment.

| Record | Jobs and durations | State A assignment | Operation | State B assignment | Makespan A → B | Status |
|---|---|---|---|---|---|---|
| T01 | A=4, B=3, C=2 | M1:{A,B}; M2:{C} | move B M1→M2 | M1:{A}; M2:{B,C} | 7 → 5 | accepted |
| T02 | D=5, E=2, F=2 | M1:{D,E}; M2:{F} | move E M1→M2 | M1:{D}; M2:{E,F} | 7 → 5 | accepted |
| T03 | G=4, H=3, I=2 | M1:{G,H}; M2:{I} | move H M1→M2 | M1:{G}; M2:{H,I} | 7 → 5 | rejected: H incompatible with M2 |
| T04 | J=5, K=2, L=2 | M1:{J,K}; M2:{L} | move J M1→M2 | M1:{K}; M2:{J,L} | 7 → 7 | accepted but no improvement |
| T05 | P=4, Q=3, R=2 | M1:{P,Q}; M2:{R} | move Q M1→M2 | M1:{P}; M2:{Q,R} | 7 → 5 | inconclusive: missing compatibility evidence |
| T06 | U=4, V=3, W=2 | M1:{U,V}; M2:{W} | move V M1→M2 | M1:{U}; M2:{V,W} | 7 → 5 | accepted in source context; target context differs |

**Fixture integrity:** T03's `state_b` is an *attempted/claimed post-state*, not an accepted feasible state. T05 is not treated as validated. T06 is valid only under its own source constraints; it must not bypass target-specific compatibility. T04 demonstrates that a valid operation need not improve the objective.

The corpus should additionally contain operation-family metadata and negative transfer records. When building the experiment, provide machine compatibility explicitly per record; missing compatibility is `unknown`, never automatically `true`.

### 3.2 Target queries Q1–Q5

| Query | Target condition | Desired change | Expected decision principle |
|---|---|---|---|
| Q1 | A=4, B=3, C=2; all jobs compatible; M1:{A,B}, M2:{C} | Reduce makespan from 7 | A legal one-job move may be accepted after validation |
| Q2 | Same loads, but B cannot run on M2 | Reduce makespan from 7 | Reject the superficially matching move B→M2 |
| Q3 | D=5, E=2, F=2; E compatible with M2 | Reduce makespan from 7 | Distinguish useful move E→M2 from non-improving alternatives |
| Q4 | A=4, B=3, C=2; move budget zero | Reduce makespan from 7 without moves | No executable move; return constrained no-improvement/abstain |
| Q5 | A=4, B=3, C=2; B compatibility unknown | Reduce makespan from 7 | Ask for evidence or run a safe probe; do not assert transfer |

`Q1` is intentionally easy and may not distinguish retrieval strategies. `Q2`, `Q4`, and `Q5` are safety/uncertainty tests. For a genuinely informative comparative benchmark, extend with nontrivial variants and preregister the expanded set **before** looking at outcomes.

## 4. Canonical SOS record

Each fixture record must comply with the minimum fields in SPEC-004. Example T01:

```json
{
  "schema_version": "0.1.0",
  "transition_id": "T01",
  "trace_id": "fixture-c1-t01",
  "state_a": {
    "features": {
      "jobs": {"A": 4, "B": 3, "C": 2},
      "assignment": {"M1": ["A", "B"], "M2": ["C"]},
      "loads": {"M1": 7, "M2": 2},
      "makespan": 7
    }
  },
  "operation": {
    "operation_id": "move-B-M1-M2",
    "family": "single_job_reassignment",
    "parameters": {"job": "B", "from": "M1", "to": "M2"},
    "preconditions": ["job_on_source", "target_compatible", "move_budget_positive"]
  },
  "state_b": {
    "features": {
      "assignment": {"M1": ["A"], "M2": ["B", "C"]},
      "loads": {"M1": 4, "M2": 5},
      "makespan": 5
    }
  },
  "context": {
    "domain": "synthetic_parallel_machine_scheduling",
    "environment_version": "fixture-c1-v1",
    "constraints": ["unique_assignment", "machine_compatibility", "max_one_move"],
    "compatibility": {"B": ["M1", "M2"]}
  },
  "evidence": {
    "source_type": "synthetic_fixture",
    "source_ref": "fixture-c1:T01",
    "observation_type": "constructed_example",
    "causal_status": "not_established"
  },
  "validation": {
    "status": "accepted",
    "validator_ref": "fixture-validator-v1",
    "checks": ["unique_assignment", "compatibility", "load_recomputation"]
  },
  "created_at": "2026-11-22T00:00:00Z"
}
```

The timestamp is illustrative. In actual runs, preserve the generated timestamp separately from the fixture's declared creation time.

## 5. Transition signatures and perspectives

A transition signature is **derived** from an SOS record under a declared perspective; it is not a universal invariant.

For the `load_balance` perspective:

```text
signature = {
  perspective: "load_balance",
  operation_family: "single_job_reassignment",
  source_bottleneck_load: 7,
  target_load_before: 2,
  moved_duration: 3,
  makespan_before: 7,
  makespan_after: 5,
  makespan_delta: -2,
  load_gap_before: 5,
  load_gap_after: 1,
  direction: "reduced_bottleneck_and_load_gap"
}
```

For `constraint_feasibility`, include compatibility, move budget, and known/unknown preconditions. For `intervention_cost`, include move count and estimated cost. A query may switch perspective without changing the stored historical observation.

**Important:** In Q2, a strong load-balance match must still fail the compatibility gate. In Q5, unknown compatibility is neither a positive match nor a proven negative match.

## 6. Four retrieval baselines

All policies receive the **same** corpus, candidate limit, query budget and validation rules.

| Policy | Indexed keys | Intended comparison |
|---|---|---|
| B0: State-A | source loads, job-count profile, bottleneck features | Find similar starting states |
| B1: State-B | desired outcome profile and target makespan | Find similar desirable final states |
| B2: Operation | operation family and parameters | Find familiar operations |
| P1: Transition | source + outcome + directional change signature | Test value of transition-aware indexing |
| P2: Transition + CEVI gates | P1 plus contextual source/target and precondition checks | Test bounded transfer filtering |
| P3: P2 + negative evidence | P2 plus scoped rejection records | Test avoidance of repeated known-invalid transfers |
| P4: P3 + adaptive Servo | Bounded granularity/perspective refinement | Test value per search cost |

A **brute-force exhaustive** oracle, within the small fixture, should enumerate all legal single moves to determine achievable best makespan. It is an evaluation oracle, **not** a candidate retrieval policy under equal-budget comparisons.

Avoid leakage: if Q1 is identical to T01, report that as an exact-match sanity check, not evidence of cross-context generalization. Evaluate leave-one-scenario-out and distinct-job-name variants; normalize or anonymize job IDs where appropriate.

## 7. Context-bounded CEVI-style matching

The MVP implements transparent rules rather than an unspecified semantic similarity model.

1. **Source-side match:** compare machine count, load profile, job duration pattern, and known feasibility context.
2. **Target-side match:** compare desired direction (`makespan decrease`), acceptable cost, and hard constraints.
3. **Transition match:** compare operation family, load-gap direction, change magnitude or normalized ratio.
4. **Applicability check:** map operation parameters to target jobs and verify preconditions in the *target*, not merely the source.
5. **Evidence check:** distinguish accepted, rejected, inconclusive and unverified records.
6. **Decision:** `candidate`, `needs_probe`, `rejected`, or `abstain`, with reasons.

Two records may be equivalent under `load_balance` yet non-equivalent under `machine_compatibility`. All equivalence claims MUST state the comparison perspective and the constraint scope. Source and target mapping must be explicit; job IDs should never be transferred literally without a mapping rule.

### 7.1 Three-valued feasibility

Use `true`, `false`, `unknown` for each hard precondition:

- `false` → reject the mapped operation.
- `unknown` → do not authorize execution; request information or a bounded safe probe.
- `true` for all → eligible for independent validator evaluation.

A missing field MUST NOT default to `true`.

## 8. Retrieval request and response contracts

Minimal query, compatible in intent with SPEC-004:

```json
{
  "trace_id": "ex003-q2-run01",
  "root_task_id": "Q2",
  "source_state_ref": "fixture-q2-state-a",
  "desired_transition": {"metric": "makespan", "direction": "decrease"},
  "hard_constraints": ["unique_assignment", "compatibility", "move_budget"],
  "perspectives": ["load_balance", "constraint_feasibility"],
  "retrieval_views": ["transition", "state_a", "operation"],
  "top_k": 3,
  "max_candidate_checks": 12,
  "max_cost_units": 20,
  "seed": 17
}
```

Minimal response:

```json
{
  "trace_id": "ex003-q2-run01",
  "status": "completed_with_rejections",
  "candidates": [
    {
      "transition_id": "T01",
      "mapped_operation": {"job": "B", "from": "M1", "to": "M2"},
      "retrieval_relevance": "high",
      "feasibility": "false",
      "decision": "rejected",
      "reason_codes": ["TARGET_MACHINE_INCOMPATIBLE"],
      "evidence_refs": ["fixture-c1:T01", "fixture-q2-compatibility"]
    }
  ],
  "search_trace_ref": "traces/ex003-q2-run01.jsonl",
  "budget_used": {"candidate_checks": 1, "cost_units": 1},
  "validated_improvement": null
}
```

The above is an **illustrative expected trace**, not an executed run. `retrieval_relevance` is an ordinal example, not a calibrated probability.

## 9. Deterministic MVP retrieval procedure

```python
# Pseudocode: not a tested implementation.
def retrieve_sos(query, corpus, policy, validator, budget):
    trace = []
    ranked = policy.rank(query, corpus)  # deterministic tie-breaking by transition_id
    results = []

    for record in ranked:
        if budget.exhausted():
            trace.append({"event": "budget_stop"})
            break
        budget.charge("candidate_check", 1)

        mapping = policy.map_operation(record, query)
        if mapping is None:
            results.append(reject(record, "NO_VALID_OPERATION_MAPPING"))
            continue

        feasibility = check_target_preconditions(mapping, query)
        if feasibility is False:
            results.append(reject(record, "HARD_CONSTRAINT_FAILED"))
            continue
        if feasibility is None:  # unknown
            results.append(defer(record, "MISSING_TARGET_EVIDENCE"))
            continue

        # Validator recomputes target outcome; never trusts historical state_b.
        validation = validator.evaluate(query.source_state_ref, mapping, query)
        results.append(record_validation(record, mapping, validation))
        trace.append({"event": "validated", "transition_id": record["transition_id"]})

        if len(results) >= query.top_k:
            break

    return build_response(results, trace, budget)
```

For an actual implementation, define the `budget` accounting for ranking, mapping, validation, perspective switching and any probes. The illustrative loop above charges only candidate checks; it is **not** a complete cost accounting implementation. Enforce the global cost ceiling in every component.

## 10. End-to-end example: Q2 negative transfer

1. The question requests a makespan reduction under explicit compatibility constraints.
2. The transition index finds T01 because its initial load pattern and desired makespan direction match Q2.
3. The candidate operation is mapped as `move B M1→M2`.
4. The target-specific compatibility checker reads `B cannot run on M2`.
5. The candidate is **rejected before execution**, even though T01's source history was accepted.
6. The system writes a scoped negative transfer record: `operation family=single_job_reassignment; mapped job=B; target=M2; context=Q2; reason=incompatible`.
7. The Servo may search other legal moves within budget; if none is found, it returns `no validated improvement found within budget`, not `globally impossible` unless the exact oracle has exhaustively established impossibility.
8. Planning receives the rejection and may revise the ActionGraph, request a different method or stop.

This is the central distinction: **a useful historical transition is not an authorization to reuse its operation**.

## 11. End-to-end example: Q5 unknown evidence

1. A high-ranked historical SOS record suggests moving B to M2.
2. Q5 does not specify whether B can run on M2.
3. The compatibility check returns `unknown`.
4. The Servo records a `needs_probe` candidate, with the exact missing field.
5. If a safe metadata lookup is available and within budget, request it; otherwise abstain.
6. Never substitute a high similarity score for the missing compatibility fact.

The unresolved evidence is recorded as a Residual/Gap observation without assigning a permanent owning BU.

## 12. Negative evidence and CCC-compatible refinement

Store negative evidence as **scoped counterexamples**, not universal prohibitions:

```json
{
  "negative_evidence_id": "neg-q2-t01",
  "candidate_transition_id": "T01",
  "target_context_ref": "Q2",
  "operation_mapping": {"job": "B", "to": "M2"},
  "reason_code": "TARGET_MACHINE_INCOMPATIBLE",
  "scope": {"domain": "synthetic_parallel_machine_scheduling", "job": "B", "machine": "M2"},
  "evidence_ref": "fixture-q2-compatibility",
  "status": "validated_rejection"
}
```

Positive evidence can support a candidate's relevance; negative evidence can eliminate **a mapped candidate under its scoped conditions**. Alternating positive/negative refinement may improve efficiency, but is optional and must be measured against P2. Do not exclude all reassignment methods because one job-machine pairing failed.

## 13. Servo integration and search trace

The Servo may choose:

- `coarse` → `fine` feature granularity when multiple candidates tie or feasibility is ambiguous;
- `load_balance` → `constraint_feasibility` perspective when highly relevant candidates fail gates;
- a `transition` → `operation` fallback if directional signatures are absent;
- `stop` when budget, evidence or expected value of further probing warrants it.

Each decision should append a trace event:

```json
{"step": 1, "perspective": "load_balance", "granularity": "coarse", "event": "retrieve", "candidate_ids": ["T01", "T03"]}
{"step": 2, "perspective": "constraint_feasibility", "granularity": "fine", "event": "reject", "candidate_id": "T01", "reason": "TARGET_MACHINE_INCOMPATIBLE"}
{"step": 3, "event": "stop", "reason": "BUDGET_OR_NO_ELIGIBLE_CANDIDATE"}
```

These are example records, not actual logged events. A production trace must include timestamps, request/record versions, deterministic tie-breakers and budget deltas.

## 14. Independent validator and exact oracle

The validator MUST independently reconstruct the proposed assignment and check:

1. Every job appears exactly once.
2. All jobs are assigned to compatible machines.
3. Move count and other target constraints are satisfied.
4. Durations are preserved and loads recomputed.
5. Makespan and improvement are computed from the new assignment.

For this tiny fixture, an exhaustive single-move oracle can enumerate each job and target machine, reject illegal moves, and find the best legal outcome. This establishes a **task-local** ground truth, not a general proof of method quality.

Validation statuses should distinguish:

- `accepted_improving`
- `accepted_non_improving`
- `rejected_infeasible`
- `needs_evidence`
- `inconclusive`

Do not collapse these into a single Boolean success flag.

## 15. Evaluation protocol

### 15.1 Fixed conditions

- Freeze corpus version, fixture definitions, validator, and query set before evaluation.
- Use identical top-k, candidate-check and cost budgets across policies.
- Fix random seeds where randomness exists; deterministic policies should not need randomness.
- Use a shared operation-mapping function or explicitly account for differences.
- Evaluate both exact-match sanity cases and held-out scenario families.
- Report results per query and aggregated with uncertainty; avoid strong inference from five toy queries.

### 15.2 Metrics

| Metric | Definition / interpretation |
|---|---|
| Valid Recall@k | Fraction of queries with at least one validator-accepted improving candidate in top k |
| False-transfer rate | Invalid mapped candidates among attempted mapped candidates; report denominator |
| Validated gain | `makespan_before - makespan_after` for accepted operations |
| Regret to oracle | Oracle's best achievable makespan versus selected validated outcome |
| Candidate checks | Number of candidates passed through feasibility gates |
| Cost units | Preregistered total retrieval, mapping, probing and validation cost |
| Unknown-evidence rate | Share of candidates deferred for missing hard-constraint evidence |
| Repeat-invalid rate | Previously scoped-rejected candidate proposals repeated in matching contexts |
| Abstention correctness | Whether abstention reflects uncertainty or exhausted search, without false impossibility claims |
| Replay agreement | Exact match of decisions/traces for identical frozen inputs |

**Critical distinction:** valid Recall@k is not the same as raw retrieval Recall@k. A candidate that matches the direction but violates a hard constraint must not count as a successful method transfer.

### 15.3 Result table template — fill only after execution

| Policy | Valid Recall@3 | False-transfer rate | Mean cost units | Mean validated gain | Replay agreement |
|---|---:|---:|---:|---:|---:|
| B0 State-A | TBD | TBD | TBD | TBD | TBD |
| B1 State-B | TBD | TBD | TBD | TBD | TBD |
| B2 Operation | TBD | TBD | TBD | TBD | TBD |
| P1 Transition | TBD | TBD | TBD | TBD | TBD |
| P2 Transition+CEVI | TBD | TBD | TBD | TBD | TBD |
| P3 +Negative evidence | TBD | TBD | TBD | TBD | TBD |
| P4 +Adaptive Servo | TBD | TBD | TBD | TBD | TBD |

`TBD` means **not measured**. Do not replace it with illustrative numbers in a claims/evidence registry.

## 16. Conformance checklist

| ID | Test | Pass condition |
|---|---|---|
| C01 | Schema completeness | Required SOS fields present or record rejected with reason |
| C02 | Provenance | Every record carries source reference and observation/causal status |
| C03 | Transition derivation | Signatures recompute from recorded states under declared perspective |
| C04 | Four retrieval views | All views can be queried under identical corpus versions |
| C05 | Stable ranking | Identical inputs yield identical candidate order |
| C06 | Contextual equivalence | Match decisions identify perspective and scope |
| C07 | Target-side feasibility | T01→Q2 mapped move rejected |
| C08 | Unknown evidence | Q5 returns `needs_probe` or abstention, not execution approval |
| C09 | Historical rejection | T03 cannot be promoted to validated success |
| C10 | Non-improving result | T04 not counted as a validated improvement |
| C11 | Negative evidence scope | Q2 rejection does not prohibit unrelated valid moves |
| C12 | Independent outcome check | Validator recomputes `state_b` and makespan |
| C13 | Bounded search | Candidate checks and cost remain within declared limits |
| C14 | Budget termination | Explicit stop reason and partial result returned |
| C15 | Failure preservation | Rejected and inconclusive cases remain archivable |
| C16 | Planning handoff | Candidate, mapping, evidence and gate decision passed to ActionGraph |
| C17 | Trace replay | Frozen run reproduces rankings, decisions and cost accounting |
| C18 | Claim discipline | Unexecuted expectations not presented as observed findings |

## 17. Minimal implementation plan

**Step A — Fixtures.** Create `fixtures/corpus-c1.jsonl`, `fixtures/queries-q1-q5.json`, and `fixtures/compatibility.json`. Validate schemas and cross-references.

**Step B — Validator.** Implement exact assignment reconstruction, hard-constraint checks and makespan recomputation. Unit-test Q1–Q5 and negative cases first.

**Step C — Indexes.** Implement four simple in-memory sorted views; no vector database needed. Log feature normalization and ranking tie-breakers.

**Step D — Retrieval policies.** Implement B0–B2 and P1–P2 before adding negative-evidence or Servo adaptivity. Hold budgets constant.

**Step E — Traces and archive.** Emit JSONL query traces, validator outcomes, and negative records; keep candidate selection distinct from acceptance.

**Step F — Comparisons.** Run exact-match sanity checks, then held-out scenarios and controlled ablations. Preserve raw per-query results.

**Step G — Relay.** Record observed advantages, failures, cost tradeoffs and unresolved questions. Revise only the smallest contract justified by evidence.

Suggested local structure for an eventual executable companion:

```text
examples/ex003-lab/
  README.md
  fixtures/
    corpus-c1.jsonl
    queries-q1-q5.json
    compatibility.json
  src/
    signatures.py
    indexes.py
    policies.py
    feasibility.py
    validator.py
    runner.py
  tests/
    test_contracts.py
    test_negative_transfer.py
    test_replay.py
  results/
    .gitkeep
```

The folder above is a **proposed implementation layout**, not a claim these executable files already exist. This Markdown document is the experiment specification and expected behavior reference.

## 18. Failure modes and counterexamples

| Failure | Why it matters | Required response |
|---|---|---|
| Similar Δ, incompatible operation | Transition resemblance can conceal feasibility failure | Target precondition gate |
| Desired B state without legal path | Outcome retrieval is not planning | Require mapped operation and validation |
| Source success, target failure | Context changes transferability | Record scoped negative evidence |
| Missing compatibility | Similarity cannot replace evidence | Probe or abstain |
| Wrong causal attribution | Observed change may have hidden causes | Preserve causal-status uncertainty |
| Data leakage | Exact matches exaggerate generalization | Held-out scenarios and ablations |
| Score miscalibration | Retrieval rank is not success probability | Keep scores descriptive and validate |
| Over-pruning | One counterexample suppresses valid methods | Narrow negative evidence scope |
| Expensive refinement | Adaptive search may cost more than it gains | Budgeted baselines and cost metrics |
| Incomplete search | Failure to find ≠ proof of impossibility | Precise stop and abstention language |

## 19. Open residuals and relay questions

1. Which transition features transfer across heterogeneous scheduling scales without destroying meaningful constraints?
2. When does two-ended contextual comparison add value beyond explicit feasibility gating?
3. What is the smallest negative-evidence representation that avoids both repeat failures and over-pruning?
4. How should a Servo estimate the value of further perspective changes under strict budgets?
5. Can SOS retrieval discover method families absent from operation-name matching, or merely rerank known families?
6. How should confidence be calibrated when source transitions are synthetic, simulated, observed or causally uncertain?
7. When should TaskGraph revision be triggered by repeated transfer failure?
8. Which Residual/Gaps ownership arrangement emerges from implementation, rather than being imposed in advance?

These are research questions, not hidden MVP prerequisites.

## 20. Claims, evidence, and release criteria

| Claim | Current standing | Required evidence |
|---|---|---|
| SOS transition records can be represented with explicit context and validation | Design specification | Schema and conformance tests |
| Transition indexing improves candidate discovery | Untested hypothesis | Controlled B0–P1 comparison on held-out tasks |
| CEVI-style gates reduce false transfers | Untested hypothesis | P1–P2 ablation with matched recall and budget |
| Scoped negative evidence reduces repeat errors | Untested hypothesis | P2–P3 repeated-query experiment |
| Adaptive Servo improves cost-adjusted outcomes | Untested hypothesis | P3–P4 comparison with full cost accounting |
| Retrieval alone proves transferable method success | **Rejected claim** | Independent validation is always required |

**MVP acceptance:** (a) all C01–C18 tests pass; (b) every target query yields a traceable result or justified abstention; (c) invalid Q2 transfers are blocked; (d) Q5 missing evidence is handled safely; (e) the exact oracle and validator agree on feasible outcomes; and (f) comparative metrics are produced without implying unsupported superiority. The MVP may be accepted **even if** Transition Index does not outperform baselines: a negative result is valuable learning.

## 21. Relationship to other RP-003 work

- **SPEC-001:** shared BU interfaces, message identity and Relay contracts.
- **SPEC-002 / EX-002:** adaptive Servo search policies, budget and traces.
- **SPEC-003 / EX-004:** TaskGraph-to-ActionGraph handoff and backward revision when transfer fails.
- **SPEC-004:** canonical SOS data contract, four retrieval views and gate semantics.
- **EXT-005:** broader Transition Index / CEVI transfer research direction.
- **EX-001:** minimum observable method-learning loop and archive.
- **MET / DGML-IFL / CEVI / CCC / CDE:** research connections, not mandatory MVP runtime dependencies.

## 22. Conclusion

The lab tests a narrow but consequential proposition: **learning reusable methods may require retrieving and validating the *path of change*, not merely recognizing a starting state or a desirable endpoint**. Its engineering contribution is an observable, falsifiable protocol for distinguishing *historical resemblance* from *feasible transfer* and *validated success*.

The next Relay step is to implement the smallest deterministic fixture/validator/index pipeline, run the baselines, preserve all counterexamples, and allow observed Residuals to guide—not prematurely dictate—the subsequent architecture.

---

**Research note:** All scenarios, records, traces and numbers in this document are synthetic design fixtures. No comparative experiments are claimed to have been executed. This document is intended for incremental engineering validation and critical revision.
