# EX-003 — Cross-Granularity Method Repair Lab

*Residual-Driven Expansion, Local Method Delta, and Global Revalidation*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Executable illustrative lab; comparative LLM experiments proposed

## 1. Research objective

This lab operationalizes Granularity Relay in DGML-IFL. A coarse method may reveal a failure without exposing its cause. A finer representation may expose a repair opportunity without requiring wholesale regeneration. The central question is whether switching representations, localizing a residual, and returning to the original interface can reduce the total cost of method learning while preserving correctness.

We distinguish repairing an individual solution from learning a reusable repair method. The first produces a better assignment; the second produces a versioned Calling Path, an applicability boundary, and evidence that can inform future tasks. Neither is automatically proof of generalization.

## 2. Task and constraints

Assign positive integer job durations to two identical machines. Each job must be assigned exactly once, without splitting. Minimize the maximum machine load (makespan). Jobs have no precedence, release dates, or machine-specific eligibility constraints. These exclusions are essential: a repair that is valid here may violate constraints in richer scheduling problems.

At the coarse level the method observes two aggregate loads. At the fine level it observes job identities, durations and assignments. At the organizational level it can select an alternative repair operator or a complete search method.

## 3. Granularity representations

| Level | Representation | Capability | Limitation |
|---|---|---|---|
| G0 | Objective and lower bound | Detect possible improvement | Cannot identify a job |
| G1 | Machine loads | Identify overloaded region | Cannot infer feasible transfers |
| G2 | Job assignments | Evaluate moves and swaps | Local neighborhoods may miss global optimum |
| G3 | Assignment search space | Exact small-instance oracle | Exponential cost |

The mapping from G2 to G1 is many-to-one. Loads alone cannot reconstruct the assignment. Exact expansion therefore requires an archived assignment and stable job identifiers, not an invented decomposition. G3 is a different search scope rather than necessarily a finer physical object.

## 4. Hand-worked example

For jobs `[8, 7, 6, 5, 4]`, list scheduling assigns jobs in input order to the currently lighter machine, breaking ties in favor of machine 0. It produces loads 17 and 13. The total is 30, so the lower bound is 15. The objective residual relative to this bound is 2.

Expand the heavier machine to jobs 8, 5, 4 and the lighter machine to jobs 7, 6. Swapping 8 and 6 yields loads 15 and 15. Every job remains assigned exactly once. The lower bound is attained, establishing optimality for this instance. Other improving swaps may exist; the implementation selects the first minimum-scoring candidate in its deterministic enumeration order.

The coarse residual becomes a localized repair opportunity only after expansion. A load difference is not itself an instruction to move an arbitrary job.

## 5. Relay protocol

```mermaid
flowchart TD
 A[Coarse objective residual] --> B[Expand archived assignment]
 B --> C[Localize heavy machine]
 C --> D[Generate move and swap candidates]
 D --> E{Strict improvement and feasibility?}
 E -->|Yes| F[Commit delta and recompose loads]
 F --> A
 E -->|No| G[Preserve residual and stop or escalate]
 G --> H[Independent validation]
 H --> I[Versioned repair method evidence]
```

Each accepted delta strictly reduces integer makespan. Termination is also bounded by a round limit. A non-improving candidate does not mutate the current assignment. In a production implementation, authorization, explicit rollback records, and constraint checks precede commit.

## 6. Residual preservation record

```yaml
residual_id: R-GR-001
source_granularity: G0
source_objective: 17
lower_bound: 15
bound_gap: 2
state: resolved
correspondence:
  coarse_region: machine_0
  fine_objects: [job_0, job_3, job_4]
  delta: swap_job_0_and_job_2
validation:
  assignment_conservation: true
  resulting_loads: [15, 15]
  optimality_basis: attained_valid_lower_bound
remaining_method_residuals:
  - local_neighborhood_not_complete
  - richer_constraints_not_supported
```

This record describes the hand-worked swap, not necessarily the exact tie-breaking trace of the executable repair routine. A runtime record must use its actual selected delta. A solved instance does not resolve the method-level residual of incomplete neighborhood search.

## 7. Executable reference harness

The following standard-library Python program is a deterministic reference implementation. The oracle is used for evaluation only, not by the repair method. Job identity is represented by array index. The code is intended for small positive-integer instances.

```python
from itertools import product
from random import Random

def loads(a,b):
    return tuple(sum(x for x,y in zip(a,b) if y==i) for i in (0,1))
def score(a,b): return max(loads(a,b))
def oracle(a): return min(score(a,b) for b in product((0,1),repeat=len(a)))
def greedy(a):
    b=[]; l=[0,0]
    for x in a:
        i=min(range(2),key=lambda i:l[i]); b.append(i); l[i]+=x
    return tuple(b)
def repair(a,b,limit=100):
    b=tuple(b); probes=0; history=[score(a,b)]
    for _ in range(limit):
        l=loads(a,b); h=int(l[1]>l[0]); low=1-h
        H=[i for i,y in enumerate(b) if y==h]; L=[i for i,y in enumerate(b) if y==low]
        candidates=[]
        for i in H:
            c=list(b); c[i]=low; candidates.append(tuple(c))
        for i in H:
            for j in L:
                c=list(b); c[i],c[j]=c[j],c[i]; candidates.append(tuple(c))
        probes+=len(candidates)
        best=min(candidates,key=lambda c:score(a,c),default=b)
        if score(a,best)>=score(a,b): break
        b=best; history.append(score(a,b))
    return b,probes,history
if __name__=='__main__':
    a=[8,7,6,5,4]; b=(0,0,1,1,1)
    print('example',loads(a,b),repair(a,b),oracle(a))
    rng=Random(27); improved=optimal=probes=total_gap=0
    for _ in range(200):
        a=[rng.randint(1,20) for _ in range(rng.randint(4,10))]; b=greedy(a); c,p,h=repair(a,b); o=oracle(a)
        assert len(c)==len(a) and set(c)<= {0,1} and score(a,c)<=score(a,b) and score(a,c)>=o
        improved+=score(a,c)<score(a,b); optimal+=score(a,c)==o; probes+=p; total_gap+=score(a,c)-o
    print(improved,optimal,probes,total_gap)
```

The printed example in the harness starts from an already optimal assignment as a no-regression control. Section 4 instead starts from list scheduling to illustrate repair. The random experiment uses list scheduling throughout.

## 8. Observed deterministic results

The reference harness was executed with Python in the authoring environment using seed 27. It generated 200 instances, each containing 4–10 jobs with integer durations from 1 to 20.

| Metric | Observed result |
|---|---:|
| Instances satisfying assignment and non-regression assertions | 200/200 |
| Strictly improved initial solutions | 159/200 |
| Final solutions matching exhaustive optimum | 194/200 |
| Final solutions remaining suboptimal | 6/200 |
| Total candidate evaluations in local repair | 6,457 |
| Sum of final objective gaps against oracle | 7 |

These results establish only the behavior of this implementation on this generated sample. They do not establish a universal advantage, an LLM collaboration effect, or a runtime speedup. Candidate counts are not wall-clock measurements; the implementation recomputes loads for each candidate. The oracle evaluates all binary assignments, including symmetric duplicates.

## 9. Escalation and explicit leftovers

When no improving move or swap exists, retain the remaining gap to the lower bound as an uncertainty signal. A positive bound gap alone does not prove suboptimality. If an independent oracle establishes a positive optimality gap, record that separately as observed suboptimality.

Possible next actions are multi-job exchanges, bounded branch-and-bound, a different initial assignment, or complete search. Each action has a budget and a distinct applicability boundary. The dispatcher may also stop and return the best feasible solution with an explicit unresolved residual.

For a reproducible local-trap test, collect the six nonoptimal instances from the seeded run and archive their inputs, assignments and oracle outputs before changing the method. Use a separate held-out set to evaluate any new operator.

## 10. Comparative experiment design

| Arm | Strategy |
|---|---|
| A | Initial list scheduling only |
| B | Flat whole-assignment regeneration under a fixed probe budget |
| C | Coarse localization plus single-job moves |
| D | Coarse localization plus moves and swaps |
| E | Adaptive relay with budgeted escalation |
| F | Exhaustive oracle, small instances only |

A, D and F are represented in the reference harness. B, C and E remain proposed comparative arms. Match starting assignments, instance sets, random seeds, candidate evaluation budgets and stopping rules where applicable. Count preprocessing, expansion, validation and archival overhead. Report quality-versus-budget curves rather than declaring a winner from a single operating point.

For LLM-backed variants, hold model, context access and token budgets fixed. Record observable proposals and execution traces rather than assuming access to hidden reasoning. Include a flat LLM revision baseline with equal feedback information to isolate the contribution of explicit granularity organization.

## 11. From solution repair to method learning

The reusable candidate Calling Path is:

`Measure -> Detect residual -> Expand -> Localize -> Propose delta -> Validate -> Recompose -> Stop or escalate`.

Archive the operator definitions, input contract, stopping rule, observed results, failure cases and evidence scope. Register it initially as an experimental method, not as an optimal solver. A subsequent task can retrieve this method through the proposal family rather than rediscovering it.

A learned dispatcher might choose moves first for inexpensive repair, swaps when moves stall, and a stronger search only when expected benefit justifies cost. Such a policy is a separate learning object and requires independent evaluation. The current implementation enumerates both neighborhoods together; it does not learn a dispatcher.

## 12. Testable hypotheses

- H1: Under matched budgets, localized repair yields better objective quality than flat regeneration on tasks with sparse repairable residuals.
- H2: Selective expansion reduces total repair cost relative to full expansion when coarse localization is informative.
- H3: Residual-preserving records improve diagnosis and reuse on subsequent related tasks compared with output-only records.
- H4: Adaptive escalation improves quality-cost tradeoffs relative to a fixed neighborhood policy on heterogeneous tasks.
- H5: The advantage diminishes or reverses when constraints are globally coupled or localization is misleading.

Pre-register evaluation metrics and thresholds before comparative runs. Measure feasibility, objective gap, candidate evaluations, elapsed time, memory, localization accuracy and residual retention. Report failures and confidence intervals across independent task batches.

## 13. Conformance and validation boundaries

The reference harness checks assignment length, binary machine labels, objective non-regression and consistency with the exhaustive optimum. Additional engineering tests should cover equal loads, one empty machine, duplicate durations, exhausted budgets, corrupted mappings, and invalid inputs. The prototype assumes valid input and does not implement a production input validator.

For richer scheduling domains, every candidate must be checked against precedence, eligibility and temporal constraints before acceptance. Local objective improvement is insufficient when global feasibility changes. Exact archival expansion must verify artifact integrity, while reconstructed expansion must be labeled as such.

## 14. Integration and relay invitation

- [EXT-003 — Granularity, Perspective, and Mechanism Relay](../extensions/EXT-003-Granularity-Perspective-and-Mechanism-Relay.md)
- [SPEC-003 — Granularity Relay and Residual Preservation](../specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md)
- [SPEC-004 — Path–Node Packaging and Reversible Expansion](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md)
- [EX-004 — Path-to-Node Recursive Growth Lab](EX-004-Path-to-Node-Recursive-Growth-Lab.md) (companion planned)

Suggested next relay: package the repair path as a Method Node, preserve its local-trap residuals, and test reuse under a new task composition. The scheduling algorithms are established techniques; the research contribution under investigation is their evidence-governed organization and cross-granularity learning.

> Repair at the granularity where the residual becomes actionable; validate at the granularity where the obligation was established.
