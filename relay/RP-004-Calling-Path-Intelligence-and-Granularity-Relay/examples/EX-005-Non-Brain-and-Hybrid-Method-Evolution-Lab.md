# EX-005 — Non-Brain and Hybrid Method Evolution Lab

*From Heterogeneous Tool Invocation to Evidence-Governed Method Growth*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Deterministic reference experiment completed; autonomous learning experiment proposed.

## 1. Research objective

This lab operationalizes the open Intelligence Unit Ecology proposed in [EXT-005](../extensions/EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md). A mathematical method need not imitate a biological mechanism to contribute to intelligence. It can provide a solution, a certificate, a counterexample, a representation change, or a reusable component of a newly organized method.

The experiment distinguishes tool invocation from persistent method evolution. The former returns a result; the latter changes a reusable method or routing policy and retains evidence for that change. The initial implementation is deliberately scripted: it demonstrates the structural mechanism without claiming autonomous discovery or LLM training.

## 2. Task and scope

Assign positive integer workloads to two identical machines. Each job must be assigned exactly once; jobs are independent, non-preemptive, and have no release dates or setup costs. Minimize the maximum machine load (makespan).

For workloads a and assignment x, let L(k) be the sum of workloads assigned to machine k. The objective is min max(L(0), L(1)). A valid lower bound B is max(max(a), ceil(sum(a)/2)). Attaining B proves optimality for this task. Failure to attain B does not prove suboptimality.

This narrow task makes it possible to separate method quality from the complexity of validation. The methods are established algorithms, not claims of algorithmic novelty.

## 3. Heterogeneous unit family

| Unit | Native mechanism | Contribution |
|---|---|---|
| Proposal | LLM or scripted substitute | Candidate calling graph |
| Greedy | Least-loaded machine | Cheap feasible assignment |
| Bound | Arithmetic | Lower bound and possible certificate |
| DP | Reachable subset sums | Exact alternative representation |
| Oracle | Exhaustive assignments | Independent small-instance verification |
| IFL | Structured feedback | Residual classification and repair proposal |
| Registry | Versioned records | Persistent reuse and evidence scope |

The reference harness implements Greedy, Bound, DP and Oracle. Proposal, IFL and Registry are represented by a manually specified evolution and record design, not autonomous runtime services. The proposal role may later be fulfilled by an existing LLM under SPEC-001 and SPEC-002.

## 4. Hand-worked counterexample

For jobs [2, 2, 2, 3, 3], least-loaded assignment in input order produces loads 7 and 5 (makespan 7). The bound is 6. A subset containing both jobs of size 3 has sum 6; its complement also has sum 6. Thus the initial method has a verified objective residual of 1.

The useful structure is not merely the improved assignment. The mathematical transformation maps the assignment problem into a reachable subset-sum problem. This is a Mechanism Relay: the representation and the operations change, while the task and objective remain fixed.

The IFL diagnosis is that irrevocable local assignment does not account for later combinations. Retain the cheap greedy path as a feasible initializer, add a bound check, and conditionally invoke exact DP. The DP result can be mapped back to a complete assignment. This is a scripted structural delta, not a measured LLM discovery.

## 5. Hybrid calling graph

```mermaid
flowchart TD
 A[Task and constraints] --> B[Greedy assignment]
 B --> C[Arithmetic lower bound]
 C --> D{Makespan equals bound?}
 D -->|Yes| E[Return certified assignment]
 D -->|No| F{DP budget eligible?}
 F -->|Yes| G[Subset-sum DP]
 G --> H[Return exact assignment]
 F -->|No| I[Return feasible assignment and open residual]
 E --> J[Independent validation and archive]
 H --> J
 I --> J
 J --> K[IFL and candidate policy revision]
```

The production method must not consult the exhaustive oracle for routing. The oracle is an experimental evaluator only. The reference implementation uses a total-workload threshold of 100 as a simple DP eligibility proxy, not a measured time or memory limit. Production code must enforce actual resource budgets.

## 6. Method evolution and packaging

M0 is the greedy method. M1 adds the arithmetic certificate and a typed uncertainty state. M2 adds conditional DP relay. A future M3 may learn a better dispatch policy using archived workload features and observed costs. Each revision is a new candidate, and promotion requires independent evidence.

M2 can be packaged as HybridPartition under [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md). Its manifest must pin the greedy, bound and DP versions and preserve the original counterexample. Its external contract returns an assignment, objective, route, and certificate status. A budget-exhausted result must remain distinguishable from an optimal result.

Packaging is not implemented in the reference harness. The record below illustrates the intended registry interface.

```yaml
method_id: hybrid.partition.two_machine
version: '0.2.0'
parent: greedy.partition.v1
status: experimental_candidate
scope: positive_integer_independent_jobs_two_identical_machines
calling_path: [greedy, lower_bound, conditional_dp, return]
policy:
  dp_total_workload_cap: 100
residuals:
  - id: R-001
    description: greedy_suboptimal_on_2_2_2_3_3
    state: resolved_for_counterexample
  - id: R-002
    description: optimality_not_established_when_bound_gap_and_dp_ineligible
    state: retained
  - id: R-003
    description: actual_runtime_and_memory_budget_policy
    state: retained
provenance: scripted_reference_experiment
```

## 7. Evidence and residual semantics

For any feasible assignment with objective U, U minus B is an upper bound on its unknown optimality gap, not necessarily the actual gap. A zero gap certifies optimality. A positive gap is a trigger for possible investigation, not a proof of failure. The exhaustive oracle establishes the actual gap for small experimental instances only.

The DP method enumerates reachable subset sums and chooses a sum minimizing max(s, total-s). Every assignment corresponds to a subset and vice versa, so the recurrence is exact under the stated assumptions. The number of reachable sums is at most total+1; the approach is pseudo-polynomial, and the witness tuples in this reference implementation incur additional copying overhead.

## 8. Executable reference harness

Python 3, standard library only. Save the following block as `hybrid_lab.py` and run `python hybrid_lab.py`.

```python
from random import Random
from itertools import product

def greedy(a):
    loads=[0,0]; x=[]
    for w in a:
        j=int(loads[1]<loads[0]); x.append(j); loads[j]+=w
    return tuple(x)

def score(a,x):
    return max(sum(w for w,j in zip(a,x) if j==k) for k in (0,1))

def exact(a):
    return min(score(a,x) for x in product((0,1),repeat=len(a)))

def dp(a):
    states={0:()}
    for i,w in enumerate(a):
        nxt=dict(states)
        for s,ids in states.items():
            nxt.setdefault(s+w,ids+(i,))
        states=nxt
    s=min(states,key=lambda s:(max(s,sum(a)-s),s))
    ids=set(states[s]); return tuple(int(i in ids) for i in range(len(a)))

def hybrid(a,cap=100):
    x=greedy(a); lower=max(max(a),(sum(a)+1)//2)
    if score(a,x)==lower: return x,'bound_certificate'
    if sum(a)<=cap: return dp(a),'dp_relay'
    return x,'unresolved'

def run():
    rng=Random(42); cases=[[rng.randint(1,15) for _ in range(rng.randint(4,10))] for _ in range(200)]
    stats=dict(greedy_opt=0,hybrid_opt=0,bound_certificate=0,dp_relay=0,unresolved=0,improved=0)
    for a in cases:
        g=score(a,greedy(a)); x,route=hybrid(a); h=score(a,x); o=exact(a)
        assert len(x)==len(a) and set(x)<= {0,1} and o<=h<=g
        assert route=='unresolved' or h==o
        stats['greedy_opt']+=g==o; stats['hybrid_opt']+=h==o; stats['improved']+=h<g; stats[route]+=1
    print(stats)
if __name__=='__main__': run()
```

## 9. Observed results

The harness was executed on 2026-11-27 with seed 42, 200 instances, 4–10 jobs per instance, and integer workloads 1–15. The following are actual counts from that execution.

| Metric | Count | Percentage |
|---|---:|---:|
| Greedy optimal | 51 | 25.5% |
| Hybrid optimal (oracle verified) | 198 | 99% |
| Strict improvement over greedy | 147 | 73.5% |
| Bound certificate route | 36 | 18% |
| DP relay route | 162 | 81% |
| Unresolved route | 2 | 1% |

All 200 assignments passed the feasibility and non-degradation assertions. All 198 certified or DP-routed cases matched the oracle. The two unresolved cases did not attain the oracle optimum in this run. These are explicit leftovers, not errors to hide. No wall-clock performance or memory comparison was measured.

The 36 bound-certified cases avoided DP. This is a route count, not proof of speedup. The oracle was run on every case for evaluation, and its cost must be separated from deployment cost.

## 10. Proposed comparative experiments

| Arm | Strategy |
|---|---|
| A | Greedy only |
| B | Exact DP whenever eligible, greedy fallback |
| C | Scripted hybrid certificate and DP relay |
| D | LLM-generated hybrid with structured IFL feedback |
| E | LLM-generated hybrid with unstructured feedback |
| F | Exhaustive oracle, evaluation only |

A, C and F are represented in the completed reference run. B, D and E remain proposed. Compare on identical task sets, information access and declared resource budgets. Include a separate held-out distribution with larger workloads, and log oracle cost separately. For LLM arms, fix model versions, prompts, token budgets and sampling settings; use multiple independent trials and report uncertainty.

Ablate the bound unit, the explicit residual record and the persistent registry separately. This distinguishes savings from certificate-based routing, benefits from structured feedback, and gains from actual reuse.

## 11. Testable hypotheses

- H1: Certificate-based routing reduces unnecessary exact solver calls without reducing correctness relative to an equivalent always-DP policy on eligible instances.
- H2: Structured residual feedback improves the rate of valid revised calling graphs relative to unstructured feedback under matched budgets.
- H3: Persistent reuse of a validated hybrid node reduces proposal effort on held-out related tasks without broadening its applicability boundary.
- H4: Learned dispatch policies can improve the quality-cost frontier relative to a fixed threshold on held-out workload distributions.
- H5: Removing explicit uncertainty states increases unsupported optimality claims in budget-limited cases.

Each hypothesis may fail. Report null and negative outcomes. The completed run supports the feasibility of the scripted hybrid only; it does not establish H2–H5 or actual runtime savings under H1.

## 12. From tool use to persistent learning

A tool call that solves one instance is L0 invocation. A fixed conditional router demonstrates an organization of tools, but not learned selection. Learning begins when feedback changes a persistent policy, configuration or calling graph and the revised artifact is reused under independent evaluation.

The next experiment should archive the initial graph, collect counterexamples, ask a proposal unit for an explicit delta, validate on training and held-out cases, and register only revisions satisfying a declared acceptance policy. The registry should preserve unsuccessful revisions and their residuals. Model weights need not change for external method learning to occur.

A future proposal may switch to meet-in-the-middle search for large integer magnitudes, or to a mathematical programming solver for richer constraints. Neither alternative is evaluated here. Any new mechanism must declare its own applicability and resource boundary.

## 13. Conformance and open residuals

Before execution, check positive integer workloads, nonempty input, two-machine semantics, dependency identity and authorization. The harness assumes valid inputs; it is not a full input validator or sandbox. Its assertions check feasibility and objective consistency on the generated test set only.

Future conformance tests should include invalid inputs, exact threshold boundaries, forced resource exhaustion, stale dependencies, missing evidence, archive recovery, and rollback. A persistent method registry and automatic IFL localization are not yet implemented.

Important open residuals include real resource measurement, generalization to more machines and additional constraints, automatic mechanism selection, and distinguishing a genuinely learned routing policy from a manually authored one.

## 14. Relay and conclusion

This lab connects [EXT-005](../extensions/EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md), [SPEC-002](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md), [SPEC-003](../specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md), and [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md). It follows EX-001 through EX-004 by adding an explicitly heterogeneous mechanism relay.

> A mathematical method can contribute not only a solution, but also a reason to reorganize the intelligence that proposed it.

The open ecology is a research architecture, not a claim that every algorithm is conscious or independently learning. The immediate relay opportunity is to replace the scripted revision with an evidence-governed proposal and persistent validation loop, then measure whether the resulting organization learns better methods over time.
