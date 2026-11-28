# EX-002 — LLM-First and IFL-Following Lab

*From Implicit Method Intelligence to Evidence-Governed Persistent Method Learning*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Proposed experimental protocol with executable deterministic reference case

## 1. Objective

This laboratory investigates whether an existing LLM can provide an effective first method proposal while Iterative Falsification and Localization (IFL) supplies the evidence-governed feedback necessary for persistent method improvement. The central question is not whether an LLM can solve one task, but whether a system can turn its initial implicit method intelligence into explicit, reusable, validated method assets at reasonable cost.

LLM-First is a proposal priority, not an epistemic privilege. IFL-Following is a feedback relationship, not a requirement that all verification wait until execution. Conformance checks precede authorized execution. Independent validation follows execution, and unresolved residuals can initiate another proposal round or a change of mechanism.

This lab operationalizes [EXT-002](../extensions/EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md) and the contracts in [SPEC-001](../specs/SPEC-001-Calling-Path-Generation-Contract.md) and [SPEC-002](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md).

## 2. Functional architecture

```mermaid
flowchart TD
 T[Task and constraints] --> L[LLM method proposal]
 L --> C[Conformance gate]
 C -->|Pass| X[Sandbox execution]
 C -->|Reject| R[Explicit residual]
 X --> V[Independent validator]
 V -->|Counterexample| R
 R --> I[IFL localization and repair request]
 I --> L
 V -->|Scoped acceptance| M[Versioned method library]
 M --> L
 I -->|Budget exhausted| U[Unresolved residual archive]
```

The proposal unit, validator, localization unit and registry are logically distinct. A single LLM may implement multiple proposal roles in the MVP, but a second LLM opinion is not automatically independent evidence. The deterministic validator in this lab provides a separate computational mechanism.

The generated Calling Path is an external method artifact, not a claim about the model's private internal reasoning.

## 3. Task family: weighted interval scheduling

Given a finite collection of jobs with integer start times, end times and nonnegative integer rewards, select a subset maximizing total reward subject to non-overlap. Intervals are half-open: `[start, end)`. Every job must satisfy `start < end`. Touching intervals are compatible. The empty schedule is valid.

The initial example is:

| Job | Start | End | Reward |
|---|---:|---:|---:|
| A | 0 | 2 | 3 |
| B | 2 | 4 | 3 |
| C | 0 | 4 | 10 |

An earliest-finish greedy method selects A and B, earning 6. The optimum is C, earning 10. The task is chosen because a familiar method for maximizing the number of intervals becomes incorrect when the objective changes to weighted reward. This is a useful setting for objective-sensitive method localization.

## 4. Initial Calling Path proposal

A plausible initial proposal is:

1. Sort jobs by finishing time.
2. Initialize an empty schedule.
3. Scan jobs in order, accepting each compatible job.
4. Return the selected schedule and total reward.

This proposal is deliberately seeded as a reproducible fault fixture. It is not an observed LLM failure. In actual LLM trials, the first proposal must be recorded without forcing this mistake; a correct first proposal must be credited as such.

The conformance gate checks input assumptions, callable operations, termination and output structure. It cannot infer optimality solely from structural conformance. A feasible schedule is not necessarily an optimal schedule.

## 5. Independent validation and residual localization

For small instances, enumerate all subsets, reject overlapping subsets, and compute the maximum reward among feasible subsets. The validator must separately check that the candidate's returned jobs exist, are unique, are compatible, and match its reported reward.

For the example, the feasible candidate has reward 6 and the oracle has reward 10. The objective gap is 4. The validator emits a counterexample, not merely a low confidence score.

The localization hypothesis is that the earliest-finish acceptance rule discards the alternative of taking a more valuable overlapping job. Sorting and compatibility checks remain useful. Localization is a hypothesis until the repaired method passes independent tests; multiple faults may coexist.

```yaml
residual_id: R-WIS-001
source_method: greedy_finish_v1
claim: maximum_total_reward
state: localized
counterexample:
  jobs: [[A, 0, 2, 3], [B, 2, 4, 3], [C, 0, 4, 10]]
  candidate_reward: 6
  oracle_reward: 10
  objective_gap: 4
localization:
  suspected_operation: unconditional_compatible_job_acceptance
  retained_operations: [sort_by_finish, compatibility_check]
  confidence_basis: explicit_counterexample_and_structural_analysis
validation_obligation: verify_revised_objective_and_feasibility
```

## 6. Revised method proposal

Replace unconditional greedy acceptance with an include/exclude dynamic programming decision. Sort jobs by end time. For each job i, find the latest compatible predecessor p(i). Let F(i) be the optimal reward using the first i jobs, with F(0)=0.

`F(i) = max(F(i-1), reward(i) + F(p(i)))`

Here p(i) is the number of earlier jobs ending no later than job i starts. The two alternatives partition all feasible schedules according to whether job i is selected. This yields the recurrence by induction. Recover a schedule by tracing the selected alternatives backward.

For the fixture, sorted order A, B, C gives F values 0, 3, 6, 10. The revised method selects C. The method changes its decision mechanism while preserving useful parts of the original path. With binary-search predecessor lookup, runtime is O(n log n), and auxiliary storage is O(n).

This is a standard algorithm, not a claim of algorithmic novelty. The research contribution under test is the proposal–falsification–localization–repair organization.

## 7. Executable deterministic reference case

The following Python uses only the standard library. It is a reference harness, not an LLM integration. Jobs are tuples `(id, start, end, reward)`.

```python
from bisect import bisect_right
from itertools import combinations


def check_input(jobs):
    assert len({j[0] for j in jobs}) == len(jobs)
    assert all(s < e and w >= 0 for _, s, e, w in jobs)


def feasible(selection):
    ordered = sorted(selection, key=lambda j: j[1])
    return all(a[2] <= b[1] for a, b in zip(ordered, ordered[1:]))


def reward(selection):
    return sum(j[3] for j in selection)


def greedy(jobs):
    chosen = []
    for j in sorted(jobs, key=lambda j: (j[2], j[1], j[0])):
        if not chosen or chosen[-1][2] <= j[1]:
            chosen.append(j)
    return chosen


def oracle(jobs):
    check_input(jobs)
    best = []
    for k in range(len(jobs) + 1):
        for subset in combinations(jobs, k):
            if feasible(subset) and reward(subset) > reward(best):
                best = list(subset)
    return best


def revised(jobs):
    check_input(jobs)
    a = sorted(jobs, key=lambda j: (j[2], j[1], j[0]))
    ends = [j[2] for j in a]
    n = len(a)
    dp = [0] * (n + 1)
    pred = [0] * (n + 1)
    take = [False] * (n + 1)
    for i, j in enumerate(a, 1):
        p = bisect_right(ends, j[1], 0, i - 1)
        pred[i] = p
        include = j[3] + dp[p]
        take[i] = include > dp[i - 1]
        dp[i] = include if take[i] else dp[i - 1]
    selected = []
    i = n
    while i:
        if take[i]:
            selected.append(a[i - 1])
            i = pred[i]
        else:
            i -= 1
    return list(reversed(selected))


def validate(jobs, selected):
    assert len(set(selected)) == len(selected)
    assert all(j in jobs for j in selected)
    assert feasible(selected)
    return reward(oracle(jobs)) - reward(selected)


fixture = [('A', 0, 2, 3), ('B', 2, 4, 3), ('C', 0, 4, 10)]
assert validate(fixture, greedy(fixture)) == 4
assert validate(fixture, revised(fixture)) == 0
```

The exhaustive oracle is restricted to small instances. For larger tasks, use a separately implemented exact solver or justified bounds; never label an unverified candidate optimal merely because the oracle budget expired.

## 8. Test suite and boundary cases

| Case | Expected optimal reward |
|---|---:|
| Empty input | 0 |
| Single job with reward 7 | 7 |
| Two touching jobs with rewards 2 and 5 | 7 |
| Two identical intervals with rewards 2 and 5 | 5 |
| Seeded counterexample A/B/C | 10 |
| All jobs have zero reward | 0 |

Generate additional instances with repeated end times, nested intervals, sparse and dense overlaps, and reward distributions that break greedy assumptions. Hold out a fixed test partition from the proposal and repair units. Invalid inputs must be rejected rather than silently normalized. Tie-breaking may differ provided feasibility and objective are preserved.

## 9. Controlled experimental arms

| Arm | Strategy |
|---|---|
| A | LLM first proposal, no repair |
| B | LLM self-revision without structured external feedback |
| C | LLM plus counterexample only |
| D | LLM plus counterexample, localization and explicit repair obligations |
| E | Deterministic method-library retrieval first, then equivalent validation and repair |

Use the same model version, task distribution, library access and execution permissions where applicable. Match total resource ceilings, including validator calls, generated tokens and execution time. Report actual consumption as well as ceilings. Arm A may leave budget unused; include a repeated independent proposal baseline in sensitivity analysis to separate iteration effects from structured feedback effects.

All arms receive the same final independent evaluation. Only feedback available during method generation differs. Arm E tests whether LLM-First is beneficial relative to a strong non-LLM-first baseline. No arm is assumed superior in advance.

## 10. Proposal and repair protocol

Ask the proposal unit to return an explicit graph or pseudocode, applicability conditions, predicted complexity, assumptions and unresolved questions. Do not request hidden chain-of-thought. Store the proposal before validation.

For the structured feedback arm, send the failing input, observed output, oracle result, violated claim, candidate affected operations and constraints that must remain unchanged. Ask for a bounded delta or a justified replacement mechanism, not an unrestricted rewrite by default.

Stop when the declared acceptance policy passes, the budget is exhausted, or no authorized repair remains. A correct initial proposal bypasses repair. Repeated failures may trigger deterministic retrieval or a different proposal unit. The fallback and its cost must be recorded.

## 11. Persistent method accumulation

Store accepted methods as versioned artifacts with the external interface, graph, evidence scope, dependency manifest and residuals. Distinguish fixture evidence, development evidence, held-out evidence and formal justification. Do not overwrite failed revisions.

```yaml
method_id: weighted_interval_scheduling
version: 0.2.0
parent: greedy_finish_v1
mechanism: include_exclude_dynamic_programming
status: experimental_candidate
repair_of: R-WIS-001
validation:
  scope: small_nonnegative_integer_weight_instances
  held_out_results: pending
residuals:
  - id: R-WIS-002
    state: retained
    description: empirical_transfer_and_cost_not_yet_established
```

A later task can retrieve this method, adapt it and create a new version. Reuse must respect the original domain: adding setup times, multiple machines or precedence constraints may invalidate the recurrence. Persistent external method learning does not imply model weight updates.

## 12. Metrics and falsifiable hypotheses

Measure first-proposal success, final success, objective gap, invalid-output rate, number of repair rounds, localization accuracy on seeded faults, token usage, validator cost, total wall time and reuse success on held-out related tasks. Report uncertainty across tasks and repeated model runs. Count unresolved residuals and failures explicitly.

- H1: Structured IFL improves final correctness over counterexample-only feedback under matched budgets.
- H2: Localization reduces repair scope and total repair cost relative to unrestricted self-revision.
- H3: LLM-First reduces initial proposal cost on unfamiliar task variants relative to retrieval-first, but may lose on familiar tasks with exact library matches.
- H4: Validated external method reuse improves performance on related held-out tasks without model retraining.
- H5: Explicit applicability boundaries reduce invalid transfer relative to storing method text alone.

Each hypothesis is rejected or narrowed when the corresponding controlled comparison fails to show the specified advantage. Report negative results as method-selection evidence.

## 13. MVP execution plan

Phase 1: run the deterministic fixture and boundary tests. Phase 2: add one existing LLM behind the SPEC-001 interface and capture actual first proposals. Phase 3: run the five arms on a frozen task set, with separate development and held-out partitions. Phase 4: register accepted methods and evaluate reuse on related tasks. Phase 5: evaluate whether specialization of the proposal model is warranted by observed bottlenecks.

The MVP needs no specialized training, autonomous agent swarm or distributed infrastructure. A local registry, sandbox, deterministic oracle and structured feedback records are sufficient. Generated code must be treated as untrusted and executed only in a restricted environment with explicit time and memory limits.

## 14. Relay and open questions

This lab complements [EX-001](EX-001-CoT-and-Imitation-Leap-Collaboration-Lab.md), where heterogeneous proposal mechanisms exchange structure. [EX-003](EX-003-Cross-Granularity-Method-Repair-Lab.md) extends localization across granularity, and [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md) governs packaging accepted paths as reusable nodes.

Open questions include when LLM-First should yield to deterministic retrieval, how to learn feedback granularity, how to avoid overfitting to counterexamples, and how to distinguish persistent method improvement from repeated sampling gains.

> Let the LLM contribute its existing method intelligence first; let independent evidence determine what survives, what changes, and what remains unresolved.

The deterministic fixture is a demonstration of the architecture, not empirical evidence that LLM-First or IFL-Following outperforms alternatives. Controlled LLM experiments remain future work.

### Reference harness verification

The embedded Python fixture and 200 seeded random instances (seed 27, 0–9 jobs per instance, starts 0–9, durations 1–5, rewards 0–14) were executed during document preparation. All revised schedules passed feasibility and matched the exhaustive oracle. This is limited deterministic implementation evidence, not a controlled LLM experiment or a substitute for the proposed held-out evaluation.
