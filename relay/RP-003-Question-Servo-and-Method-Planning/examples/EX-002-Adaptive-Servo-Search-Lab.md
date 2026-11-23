# EX-002 — Adaptive Servo Search Lab

**Project:** RP-003 — Question Generation, Intelligence Servo, and Two-Stage Method Planning  
**Version:** v0.1.0 (research example; proposed, not empirically validated)  
**Status:** Reproducible MVP experiment specification  
**Related:** SPEC-001, SPEC-002, SPEC-003; EX-001; EXT-002, EXT-003, EXT-005

## Abstract

This lab tests whether a minimal Intelligence Servo can select search granularity, perspective, and budget on demand, rather than using one fixed retrieval configuration. The immediate goal is **not** to build a self-evolving multi-agent Servo. It is to demonstrate a bounded, observable search controller and compare its behavior against transparent baselines on identical tasks and retrieval data.

**Guiding principle:** Minimum Viable Structure, Maximum Observable Learning.

---

![Fig-002 — Adaptive Servo Search](../figures/Fig-002-Adaptive-Servo-Search.png)

**Figure 2. Adaptive Servo Search.** The Servo controller adjusts search granularity, perspective, retrieval strategy, and budget according to observed feedback. Candidate retrieval, constraint feasibility, and validated success remain distinct stages.

---

## 1. Scope and research questions

The lab asks:

1. Can a Servo switch between coarse and fine retrieval only when evidence warrants it?
2. Can it change perspective when initial results are relevant but fail hard constraints?
3. Does an adaptive policy improve valid candidate retrieval per unit of search cost relative to fixed policies?
4. Can every decision, failed search, budget use, and stop condition be replayed?

**Out of scope:** autonomous root-question generation, online self-modifying code, unrestricted agents, learned neural retrieval, production vector databases, and assigning permanent ownership of Residual/Gaps.

## 2. Toy problem and candidate corpus

Reuse the small scheduling theme from EX-001. A user asks for a feasible improvement to a schedule with two machines and three jobs. The goal is to reduce makespan without violating machine compatibility or job precedence. Candidate methods are **examples**, not measured discoveries.

### 2.1 Tasks

| Task ID | Root question / condition | Key perspective | Expected search behavior |
|---|---|---|---|
| Q1 | Reduce makespan from 7, all jobs transferable | makespan | Coarse search may suffice |
| Q2 | Reduce makespan, job J2 cannot run on M2 | feasibility | A fast but invalid candidate must be rejected |
| Q3 | Reduce makespan while limiting moves to one | intervention cost | Switch from pure makespan to move-cost perspective |
| Q4 | No feasible improvement exists under stated constraints | feasibility | Return no validated improvement, terminate within budget |

The actual initial schedules and constraints must be recorded in the fixture file; any task lacking sufficient fixture data is **not** scored as a completed experiment.

### 2.2 Candidate method records

| ID | Family | Operation | Coarse tags | Fine features |
|---|---|---|---|---|
| M01 | reassignment | Move a compatible job from bottleneck machine | balance, scheduling | machine compatibility, delta load |
| M02 | swapping | Swap jobs across machines | balance, scheduling | precedence, swap legality |
| M03 | ordering | Reorder jobs on a machine | scheduling | precedence, critical path |
| M04 | search | Enumerate feasible single moves | constraint-aware | legal moves, exact evaluation |
| M05 | heuristic | Select highest-load-reduction move | makespan | estimated benefit, legality unknown |
| M06 | null | Preserve current schedule | safety | no improvement, always feasible |

Each record has `method_id`, `family`, `tags`, `preconditions`, `effect_model`, `source_id`, and `validation_status`. M05 must never be labeled validated solely because its heuristic score is high. M06 serves as a safe fallback, not a successful improvement.

## 3. Servo search contract

Minimal request:

```json
{
  "trace_id": "ex002-q2-run01",
  "root_task_id": "Q2",
  "query": "Find a legal schedule improvement",
  "constraints": ["J2_not_on_M2", "precedence_preserved"],
  "perspectives": ["makespan", "feasibility", "move_cost"],
  "granularities": ["coarse", "fine"],
  "max_steps": 4,
  "max_candidate_checks": 12,
  "max_cost_units": 20,
  "seed": 17
}
```

Minimal result:

```json
{
  "trace_id": "ex002-q2-run01",
  "status": "candidate_found",
  "candidate_method_ids": ["M04"],
  "validated": false,
  "steps_used": 2,
  "cost_units_used": 7,
  "stop_reason": "candidate_meets_search_gate",
  "evidence_refs": ["fixture:Q2", "method:M04"],
  "search_trace_ref": "traces/ex002-q2-run01.jsonl"
}
```

`candidate_found` is a **retrieval outcome**, not a guarantee of execution success. An independent validator must check the instantiated action before promotion.

## 4. Granularity and perspective

**Coarse:** retrieve method families or tags without full instantiation. Cheap, but may miss critical feasibility details.

**Fine:** instantiate candidate operations against task constraints, inspect preconditions, and optionally evaluate the schedule delta. More expensive, but produces better-grounded candidates.

**Perspectives:** `makespan`, `feasibility`, and `move_cost` are separate retrieval views. They need not share ranking scales. A change of perspective is a logged controller action, not an invisible prompt change.

## 5. Four search policies (baselines and treatment)

| Policy | Description | Adaptive? |
|---|---|---|
| B0 | Single fixed coarse makespan search, fixed Top-K | No |
| B1 | Fixed fine feasibility search, fixed Top-K | No |
| B2 | Exhaustive legal candidate enumeration up to same budget | No |
| A1 | Start coarse; refine or switch perspective based on observed failures | Yes |

All policies receive the **same task fixtures, corpus, hard constraints, validator, cost model, and total budget**. If a policy cannot finish within the budget, record a budget termination rather than granting extra work.

## 6. Adaptive controller (reference pseudocode)

```python
def adaptive_servo(request, corpus, retrieve, check_constraints):
    perspective = "makespan"
    granularity = "coarse"
    trace, checked = [], set()
    cost = 0

    for step in range(request.max_steps):
        if cost >= request.max_cost_units:
            return finish("budget_exhausted", trace, cost)

        results, search_cost = retrieve(
            corpus, request.query, perspective, granularity,
            remaining=request.max_cost_units - cost
        )
        cost += search_cost
        trace.append(log_step(step, perspective, granularity, results, cost))

        for candidate in results:
            if candidate.id in checked:
                continue
            if len(checked) >= request.max_candidate_checks:
                return finish("candidate_check_limit", trace, cost)
            checked.add(candidate.id)
            verdict, check_cost = check_constraints(candidate, request)
            if cost + check_cost > request.max_cost_units:
                return finish("budget_exhausted", trace, cost)
            cost += check_cost
            trace.append(log_check(candidate.id, verdict, cost))
            if verdict == "feasible_and_promising":
                return finish("candidate_found", trace, cost,
                              candidate_ids=[candidate.id], validated=False)

        if granularity == "coarse":
            granularity = "fine"
        elif perspective == "makespan":
            perspective = "feasibility"
        elif perspective == "feasibility":
            perspective = "move_cost"
        else:
            return finish("search_exhausted", trace, cost)

    return finish("step_limit", trace, cost)
```

**Implementation caveat:** `retrieve` must enforce its remaining budget; `check_constraints` must return a conservative `unknown` when a prerequisite is missing. The toy policy is deterministic and hand-authored; it is not claimed to be learned or optimal.

## 7. Residual and gap observations

Do not create a permanent Residual BU for this lab. Record lightweight observations where they occur:

```json
{
  "trace_id": "ex002-q2-run01",
  "source": "candidate_check",
  "observation": "High-ranked move violates J2 machine compatibility",
  "attempt": "coarse_makespan_search",
  "outcome": "rejected_by_hard_constraint",
  "next_action": "refine_or_change_perspective"
}
```

This record is evidence for later design decisions, not a prescription for who must own the gap.

## 8. Evidence, scoring, and validation

Separate **retrieval relevance**, **hard-constraint feasibility**, and **verified improvement**. Use simple ranks or explicit components; do not present a combined heuristic score as calibrated probability.

- Hard constraints: binary pass/fail/unknown; `unknown` cannot be promoted as feasible.
- Search gate: candidate appears promising and is worth independent evaluation.
- Validation gate: instantiate and simulate the candidate on the exact task fixture.
- Promotion gate: only independently checked candidates may be archived as validated successes.

A candidate can be retrieved correctly and still fail validation; both outcomes must remain in the trace.

## 9. Cost model and metrics

For a first reproducible run, define cost units **before** testing:

| Operation | Illustrative cost units |
|---|---:|
| Coarse retrieval | 1 |
| Fine retrieval | 3 |
| Candidate constraint check | 2 |
| Exact schedule simulation | 4 |

These are **synthetic accounting weights**, not wall-clock benchmarks. Report actual runtime separately when available.

Primary metrics:

1. **Validated success@budget:** fraction of tasks with a feasible, independently validated improvement within budget.
2. **Search cost per validated success:** total consumed units divided by validated successes; report undefined when zero successes.
3. **Invalid candidate rate:** candidates failing hard constraints divided by candidates evaluated.
4. **Search termination compliance:** fraction of runs respecting all step, check, and cost limits.

Secondary metrics: candidate recall relative to an exhaustive reference (where computable), trace completeness, number of perspective switches, and latency.

## 10. Experimental procedure

1. Freeze fixtures for Q1–Q4, method corpus M01–M06, and a deterministic independent validator.
2. Publish the scoring and cost rules before seeing outcomes.
3. Run B0, B1, B2, A1 on identical fixtures and the same fixed seed.
4. For every run, persist request, ranked retrieval results, checked candidates, controller transitions, stop reason, and validation result.
5. Compare per-task outcomes first; then summarize aggregate metrics.
6. Add new tasks only as a separate held-out evaluation set, never retroactively redefine the original benchmark.
7. If A1 fails to improve over a baseline, retain the failure and localize whether the issue was perspective choice, refinement cost, or ranking.

**Suggested local artifact layout** (optional; do not add to the RP-003 canonical repository until needed):

```text
ex002-run/
  fixtures/tasks.json
  fixtures/methods.json
  traces/*.jsonl
  results/per-task.csv
  results/summary.md
```

## 11. Example trace (illustrative, not an observed result)

| Step | Perspective | Granularity | Observation | Decision |
|---|---|---|---|---|
| 0 | makespan | coarse | M05 relevant, preconditions unresolved | refine |
| 1 | makespan | fine | M05 violates Q2 compatibility | change to feasibility |
| 2 | feasibility | fine | M04 supports legal move enumeration | return candidate for validation |

This trace is a **hypothetical demonstration**. It is not a measured experiment, and it may exceed a two-step sample response shown earlier; each example is independent.

## 12. Conformance checklist

- [ ] Every request has a stable `trace_id` and explicit budgets.
- [ ] Search never exceeds `max_steps`, `max_candidate_checks`, or `max_cost_units`.
- [ ] Every search step records perspective, granularity, candidate IDs, and cost.
- [ ] Duplicate candidates are not repeatedly charged as new checks without explicit justification.
- [ ] Unknown preconditions are not treated as satisfied.
- [ ] Hard-constraint failures cannot be overridden by ranking score.
- [ ] `candidate_found` is not labeled `validated_success`.
- [ ] Independent validator records feasibility and actual objective delta.
- [ ] Every termination has an explicit reason.
- [ ] Fixed policies and adaptive policy use identical task data and cost rules.
- [ ] Failure cases are archived with provenance.
- [ ] Traces can be replayed deterministically with pinned fixtures and policy version.

## 13. Testable hypotheses and falsification

**H1:** A1 improves validated success@budget over B0 on tasks requiring constraint-sensitive refinement. **Falsified in this lab** if A1 fails to outperform B0 on the predeclared test set.

**H2:** A1 consumes fewer cost units than B1 on easy tasks where coarse retrieval suffices. **Falsified** if its overhead eliminates the saving.

**H3:** Explicit perspective switching lowers invalid candidate rate on constraint-heavy tasks. **Falsified** if no reduction is observed against the relevant fixed-policy comparator.

**H4:** Search traces are sufficiently complete to reproduce every decision and termination. **Falsified** by any unaccounted transition or nondeterministic replay under pinned inputs.

Four toy tasks are insufficient for generalization claims. Positive results justify broader held-out testing, not a claim of superiority across domains.

## 14. Failure modes and countermeasures

| Failure | Detection | Countermeasure |
|---|---|---|
| Excessive refinement | High cost, no validated gains | Stop or return unresolved |
| Wrong perspective | Repeated constraint failures | Switch perspective and log cause |
| False confidence | High rank, invalid action | Separate retrieval from validation |
| Index mismatch | Candidate absent despite known solution | Compare exhaustive reference |
| Budget leakage | Trace cost exceeds cap | Enforce limits before operations |
| Overfitting | A1 works only on authored tasks | Hold-out fixtures and perturbations |
| Hidden architectural closure | Residual handler hard-coded as sole owner | Preserve observation-only contract |

## 15. Integration and future relay

- **SPEC-001:** use common identifiers and message contracts.
- **SPEC-002:** this lab operationalizes adaptive search and trace requirements.
- **SPEC-003:** Planning supplies search goals and consumes candidate evidence.
- **SPEC-004 / EX-003:** SOS retrieval may become one of several search backends.
- **EX-004:** assess whether better retrieval improves TaskGraph-to-ActionGraph planning, not merely search metrics.

Open questions: How should perspectives be generated? When is fine-grained search justified? Can search policies learn from repeated traces? What minimum evidence warrants Servo self-evolution? These are deliberately deferred.

## 16. Acceptance criteria for the MVP

This lab is considered **implemented**, not necessarily **successful**, when:

1. All four policies run on the same frozen fixtures.
2. All outcomes, including failures and budget terminations, are traceable.
3. Hard constraints and independent validation are enforced.
4. Comparative metrics can be reproduced from stored traces.
5. At least one failure or limitation is documented as an explicit future relay item.

**Research conclusion (pending):** No performance claim is established by this specification alone. Experimental outcomes must be filled in after execution.

---

**RP-003 / EX-002 — Adaptive Servo Search Lab**  
*Minimum Viable Structure, Maximum Observable Learning.*
