# EX-001 — CoT and Imitation-Leap Collaboration Lab

*From Independent Method Proposals to Evidence-Governed Collaborative Method Learning*

**Parent:** DGML-IFL / RP-004  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Proposed lab protocol with hand-worked example; empirical evaluation pending.

## 1. Research objective

This lab investigates whether two logically distinct Method Proposal Units can generate better reusable methods through structured collaboration than through independent proposal generation or simple portfolio selection.

The Calling Path Unit generates candidate sequences or graphs of operations from the task, constraints and residuals. The Imitation-Leap Unit retrieves a source method, identifies transferable structure, and proposes an adaptation to the target problem. Neither unit is presumed superior across all tasks. Their mechanisms may overlap, particularly when both are implemented using the same LLM.

CoT here denotes an observable proposed reasoning or calling-path representation, not access to private neural computation. The lab evaluates executable method artifacts and evidence, not the persuasiveness of a reasoning narrative.

The central question is whether explicit exchange of structural correspondences and counterexamples creates a measurable benefit beyond additional sampling.

## 2. Architectural placement

The experiment uses the contracts of [SPEC-001](../specs/SPEC-001-Calling-Path-Generation-Contract.md) and [SPEC-002](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md). Residual localization follows [SPEC-003](../specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md). Accepted methods can later be packaged under [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md).

The MVP requires no specialized model training. Two role-specific prompts using one existing LLM, a small external method library, a deterministic execution harness, and a reference validator suffice. Logical role separation does not establish independent model cognition.

```mermaid
flowchart TD
 T[Task and constraints] --> C[Calling Path Unit]
 T --> I[Imitation-Leap Unit]
 L[Source Method Library] --> I
 C --> P[Candidate portfolio]
 I --> P
 P --> V[Conformance and independent validation]
 V --> R[Counterexample and localized residual]
 R --> C
 R --> I
 C --> X[Structured exchange]
 I --> X
 X --> H[Hybrid candidate]
 H --> V
 V -->|Accepted within scope| M[Versioned Method Library]
```

## 3. Target task: contiguous workload partitioning

Given a nonempty array of nonnegative integer workloads `a` and an integer `k` between 1 and the array length, partition the array into at most k nonempty contiguous blocks, minimizing the maximum block sum. The output is the minimum achievable maximum sum, together with a feasible partition witness.

The order constraint is essential. Arbitrary assignment to machines is a different problem. Negative workloads are outside the initial domain. The method must not silently broaden its scope to them.

Example: `a=[7,2,5,10,8]`, `k=2`. The optimum is 18, achieved by `[7,2,5] | [10,8]`.

This task is selected because an exact small-instance oracle is easy to implement, a plausible direct heuristic fails, and an existing search method can be adapted through a nontrivial change in predicate semantics. It is not claimed to be a novel optimization algorithm.

## 4. Source library and transfer opportunity

The initial source library contains two versioned methods:

| Source | Established contract | Potential transfer |
|---|---|---|
| Lower-bound binary search | Find first true index in a finite monotone Boolean sequence | Search a numeric capacity threshold |
| Sequential greedy packing | Extend a contiguous block while its capacity permits | Construct a feasibility witness for a fixed capacity |

The library supplies contracts and assumptions, not the complete target solution. Binary search alone does not establish monotonicity of the target predicate. Greedy packing alone does not establish that its block count is minimal. These are target-specific proof obligations.

An imitation leap maps the source notion of an ordered index to an ordered capacity and maps the source predicate to a feasibility test. The mapping is a proposal, not evidence of correctness.

## 5. Independent Calling Path proposal

An illustrative direct proposal is to scan left to right and cut a block when adding the next workload would exceed the average target load `ceil(sum(a)/k)`, except that the final block receives all remaining workloads.

For the example, the average target is 16. The first block `[7,2,5]` has sum 14, and the remaining block has sum 18. The method happens to return the optimum.

This single success is weak evidence. For `a=[8,1,1,8]`, `k=2`, the average is 9 and the method succeeds again. But for `a=[4,4,4,9]`, `k=2`, the average is 11; the heuristic cuts after `[4,4]`, producing a final block `[4,9]` of sum 13. The optimum is 12, achieved by `[4,4,4] | [9]`.

The residual is not merely a wrong output. The cut threshold is treated as a fixed estimate rather than a decision variable, and the last block is not checked against the threshold. This localizes a structural limitation of the method.

These are authored candidate traces for the protocol, not observed outputs of an LLM experiment.

## 6. Independent Imitation-Leap proposal

The imitation unit proposes searching capacities in the inclusive integer interval `[max(a), sum(a)]`. For capacity C, greedily scan the array, opening a new block whenever the next item would exceed C. Reject if any item exceeds C. Define `F(C)` as whether the resulting block count is at most k.

The source-to-target correspondence is:

| Source element | Target element |
|---|---|
| Ordered index | Integer capacity C |
| Boolean predicate | Existence of feasible contiguous partition |
| First true index | Minimum feasible capacity |
| Search bounds | Maximum item and total workload |
| Predicate evaluation | Greedy block counting |

Two obligations remain: show that greedy counting is a correct feasibility oracle and that feasibility is monotone. The proposal unit must expose these obligations even if it anticipates their proofs.

## 7. Structured collaboration

The direct proposal contributes a concrete scanning and cutting structure, plus a counterexample showing why a fixed threshold is insufficient. The imitation proposal contributes a threshold-search structure and a candidate feasibility predicate.

The collaboration step separates threshold selection from threshold evaluation. It removes the forced final-block exception, replaces the fixed average with a searched capacity, and preserves contiguity throughout. This is a candidate hybrid method. In this example, the independent imitation proposal may already contain the complete hybrid solution; if so, collaboration must receive no credit for inventing an additional method. Its possible contribution is improved validation, localization, or evidence completeness.

```yaml
exchange_id: EX001-X01
source_unit: calling_path
recipient_unit: imitation_leap
artifact_kind: localized_residual
counterexample:
  workloads: [4, 4, 4, 9]
  k: 2
  observed_candidate_value: 13
  reference_value: 12
localization:
  - fixed_average_threshold
  - unchecked_final_block
transferable_structure:
  - sequential_scan
  - contiguous_block_construction
requested_delta: separate_capacity_selection_from_feasibility
status: illustrative
```

The reciprocal exchange provides the capacity predicate, monotonicity obligation, and bounds. Each exchange references its originating candidate version. No unit may mark a residual resolved merely because another unit agrees.

## 8. Hybrid Calling Path and proof obligations

```python
def partition_capacity(a, k):
    assert a and all(x >= 0 for x in a)
    assert 1 <= k <= len(a)

    def pack(c):
        blocks = [[]]
        load = 0
        for x in a:
            if x > c:
                return None
            if load + x > c:
                blocks.append([])
                load = 0
            blocks[-1].append(x)
            load += x
        return blocks

    lo, hi = max(a), sum(a)
    while lo < hi:
        mid = (lo + hi) // 2
        blocks = pack(mid)
        if blocks is not None and len(blocks) <= k:
            hi = mid
        else:
            lo = mid + 1
    return lo, pack(lo)
```

The implementation assumes integer arithmetic and the declared input domain. Greedy packing takes the longest feasible prefix at each step. By induction, after any fixed number of blocks its covered prefix is at least as long as that of any feasible partition with the same number of blocks: starting farther right cannot make the remaining suffix of a feasible block heavier when workloads are nonnegative. Consequently greedy packing minimizes the number of blocks at a fixed capacity.

If a partition is feasible at C, the same partition is feasible at any larger capacity. Thus F is monotone. The lower bound is necessary because each item belongs to a block; the upper bound is feasible because one block contains all items. Binary search returns the first feasible capacity. The witness is constructed by the same greedy procedure.

The algorithm performs O(n log(U-L+1)) work when U>L, plus O(n) witness construction, where U=sum(a) and L=max(a). More uniformly the bound is O(n(1+log(U-L+1))). It stores O(n) data for the witness. A count-only feasibility routine can reduce temporary storage in the search phase.

## 9. Hand-worked validation trace

For `[7,2,5,10,8]`, k=2:

| lo | hi | mid | Greedy block count | Update |
|---:|---:|---:|---:|---|
| 10 | 32 | 21 | 2 | hi=21 |
| 10 | 21 | 15 | 3 | lo=16 |
| 16 | 21 | 18 | 2 | hi=18 |
| 16 | 18 | 17 | 3 | lo=18 |

The result is 18. Capacity 17 fails because the final two items cannot share a block and the preceding prefix requires another block. Capacity 18 succeeds. This is a hand-worked demonstration, not a benchmark measurement.

## 10. Independent reference oracle

For small n, enumerate every set of k-1 cut positions and minimize the maximum block sum. Exactly k blocks suffice for this oracle: splitting a nonnegative block cannot increase its maximum load, and k<=n. This oracle does not rely on binary search or greedy feasibility.

```python
from itertools import combinations

def reference(a, k):
    best = None
    for cuts in combinations(range(1, len(a)), k-1):
        bounds = (0,) + cuts + (len(a),)
        score = max(sum(a[i:j]) for i, j in zip(bounds, bounds[1:]))
        best = score if best is None else min(best, score)
    return best
```

Check the returned witness independently: concatenation equals the input, blocks are nonempty, block count is at most k, and maximum block sum equals the reported optimum. A matching scalar without a valid witness is insufficient.

## 11. Experimental arms and budget control

| Arm | Proposal policy | Exchange |
|---|---|---|
| A | Calling Path only, with repeated attempts | None between roles |
| B | Imitation-Leap only, with repeated attempts | None between roles |
| C | Independent portfolio of both units | Selection only |
| D | Both units with structured exchange and IFL | Correspondence and residual exchange |
| E | Single-role iterative repair with equal feedback | Within-role only |

All arms receive identical task specifications, tool access, source-library access, validator feedback limits and total token and execution budgets. The role-specific use of the library is the intervention, not privileged access to it. Report model version, prompts, sampling settings, random seeds where available, wall-clock time, token usage and number of oracle calls. Charge exchange overhead to D. Freeze acceptance rules before evaluation.

For a stricter ablation, compare D with a version exchanging only final answers, and another exchanging structural mappings without localized residuals. This distinguishes structural collaboration from generic extra context.

## 12. Dataset and measurement

Use a development set for prompt refinement and a held-out test set for evaluation. Include random small arrays, repeated values, zeros, highly skewed loads, k=1, k=n, and near-threshold adversarial cases. Include the counterexample family only in development if its exact instances are used in prompts. Hold out structurally related variants for transfer testing. Separate invalid-domain tests from valid optimization tasks.

Evaluate method-level correctness across multiple instances rather than rewarding one correct answer. Primary metrics are the proportion of methods passing all held-out tests and total resource cost per accepted method. Secondary metrics include witness validity, time to first valid method, residual localization accuracy, unresolved proof obligations, and reuse on a related task with a changed feasibility predicate.

Use paired task seeds and report uncertainty intervals and raw counts. Do not infer general superiority from one task family. Known algorithms may be present in model training data; the lab measures observable proposal and transfer behavior, not discovery from scratch.

## 13. Testable hypotheses and acceptance criteria

- H1: Structured exchange improves held-out method acceptance over the independent portfolio at matched total budget.
- H2: Explicit source-to-target mappings reduce unsupported transfer assumptions relative to answer-only exchange.
- H3: Localized residual exchange reduces repair cost relative to scalar failure feedback.
- H4: Accepted hybrid methods transfer more reliably to related tasks when their predicate assumptions are preserved.
- H5: Collaboration overhead may outweigh its benefit on simple tasks; adaptive dispatch should outperform always-on collaboration on mixed workloads if its routing overhead is sufficiently low.

A null or negative result is a valid outcome. If B already solves the task reliably, D may offer no benefit. Record that as a comparative-advantage boundary, not as a failed research program.

Minimum conformance: executable candidate; explicit domain; source provenance; versioned exchange records; independent witness validation; no unresolved hard-constraint violations; no unsupported promotion of evidence. Empirical superiority requires separate statistical evaluation.

## 14. Relay and accumulation

Accepted artifacts should include the Calling Graph, source mapping, proof obligations and their dispositions, test manifest, cost record, counterexamples and unresolved residuals. A candidate reusable node can expose `first_feasible_capacity(predicate, bounds)` or the domain-specific partition method, but their validation scopes differ. Packaging the latter does not establish correctness of every possible predicate supplied to the former.

Future Relay directions include alternative feasibility mechanisms, cross-granularity localization, automatic selection of collaboration partners, and learning when imitation is more economical than fresh generation. The next lab, [EX-002](EX-002-LLM-First-and-IFL-Following-Lab.md), is intended to focus on LLM-first proposal and independent IFL feedback.

See [EXT-001](../extensions/EXT-001-CoT-as-Implicit-Method-and-Calling-Path-Learning.md), [EXT-002](../extensions/EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md), and [EXT-005](../extensions/EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md).

> Collaboration is not merely the addition of proposals. It is the exchange of transferable structure, explicit residuals, and validation obligations that may enable a better next proposal.

**Validation status:** The example and proof sketch are provided for inspection. No LLM comparison, statistical experiment, or production integration has been performed. Relative links to companion artifacts are intended repository paths and should be checked before release.
