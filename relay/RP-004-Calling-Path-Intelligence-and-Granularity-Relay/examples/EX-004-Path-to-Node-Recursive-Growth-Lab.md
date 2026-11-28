# EX-004 — Path-to-Node Recursive Growth Lab

*From Validated Calling Paths to Reusable and Revisable Intelligence Units*

**Version:** 0.1.0  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Executed deterministic reference lab; broader hypotheses pending

## 1. Research objective

This lab operationalizes [EXT-004](../extensions/EXT-004-Recursive-Path-Node-Evolution.md) and [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md). Its central question is whether validated Calling Paths can become reusable nodes that participate in higher-level paths while retaining recoverable structure and revision lineage.

Growth means more than adding entries to a library. It means increasing the repertoire of callable organizations available to subsequent method proposals. Packaging does not by itself establish generalization, efficiency, or autonomous learning.

## 2. Experimental domain

Use sorted integer arrays and occurrence counting. The task is deliberately small so an independent oracle is cheap. The primitive operations are integer comparison, midpoint calculation, interval update and subtraction. The first two composite methods find the lower and upper bounds of a target. The next method returns their pair, and the final method subtracts the bounds to count occurrences.

The domain requires ascending sorted finite arrays, integer targets, and half-open search intervals. Empty arrays and absent targets are valid. The harness assumes these preconditions rather than enforcing them at runtime.

## 3. Three generations of organization

| Generation | Callable structure | Contract |
|---|---|---|
| G0 | Comparison and interval updates | Primitive operations |
| G1 | LowerBound and UpperBound | First index >= target and first index > target |
| G2 | EqualRange | Pair of bounds |
| G3 | CountOccurrences | Difference of bounds |

```mermaid
flowchart TD
 P[Primitive operations] --> L[LowerBound]
 P --> U[UpperBound]
 L --> R[EqualRange]
 U --> R
 R --> C[CountOccurrences]
 C --> F[Independent oracle]
 F -->|Residual| E[Expand affected dependency]
 E --> D[Patch and revalidate]
 D --> U2[New UpperBound version]
 U2 --> R2[New EqualRange version]
 R2 --> C2[New CountOccurrences version]
```

The reference harness represents G1 as compact executable descriptors, not a complete explicit graph of primitive operations. G2 and G3 explicitly pin their dependencies. This is a minimal demonstration of structural containment, not full SPEC-004 conformance.

## 4. Packaging and expansion

Each archived descriptor has a stable versioned key, canonical JSON representation, SHA-256 digest and residual references. Dependencies must already exist. The registry rejects duplicate keys. Expansion retrieves the descriptor and checks its digest before interpretation.

This gives recoverability of the archived representation, not access to hidden neural computations. The digest is an integrity check, not evidence of semantic correctness or a security boundary against an attacker who can modify both archive and digest.

The harness uses an in-memory registry and stages all artifacts. Production registration requires independent acceptance, persistent storage, authorization and atomic publication. The deliberately faulty version is a staged negative control, not a validated production node.

## 5. Counterexample and localization

For array `[1, 2, 2, 4]` and target `2`, the correct lower bound is 1, upper bound is 3 and count is 2. Inject a fault into UpperBound: on equality, update the upper endpoint instead of advancing the lower endpoint. The faulty UpperBound becomes another LowerBound.

| Observation | Faulty | Expected |
|---|---:|---:|
| LowerBound | 1 | 1 |
| UpperBound | 1 | 3 |
| CountOccurrences | 0 | 2 |

Expand CountOccurrences to EqualRange, then inspect the two bound nodes independently. The residual is localized to the equality transition of UpperBound. LowerBound and the subtraction operation do not require a structural change.

## 6. Constrained delta and repackaging

Change `advance_equal` from false to true in UpperBound. Create UpperBound@2 rather than overwriting @1. Rebind EqualRange in a new version and then rebind CountOccurrences in another new version. The lower-bound dependency is reused unchanged.

The repair is local in implementation but its validation obligations propagate through dependent methods. Old versions remain inspectable and the original failure remains reproducible. The harness does not automatically discover the affected subgraph; localization and rebinding are scripted to demonstrate the proposed process.

## 7. Residual and evidence record

```yaml
residual_id: R-UPPER
source: upper@1
counterexample: {values: [1, 2, 2, 4], target: 2}
observed_count: 0
expected_count: 2
localization: equality_transition
revision: upper@2
unchanged_dependency: lower@1
revalidation_scope: [upper@2, range@2, count@2]
status: pending_policy_acceptance
```

The record preserves the original counterexample. Passing finite tests supports the tested domain only. The revised node retains a pending-validation residual in the reference registry; it is not silently promoted. A production evidence record should include test seeds, harness revision, dependency digests and acceptance decision.

## 8. Executable reference harness

Save the following as `ex004.py` and run with Python 3. It requires only the standard library. Assertions must remain enabled. The `bisect` functions and direct counting provide independent reference implementations.

```python
from bisect import bisect_left,bisect_right
from random import Random
from hashlib import sha256
import json
registry={}
def package(name,version,graph,residuals=()):
    key=f'{name}@{version}'
    assert key not in registry
    for dep in graph.get('deps',[]): assert dep in registry
    raw=json.dumps(graph,sort_keys=True,separators=(',',':'))
    registry[key]=(raw,sha256(raw.encode()).hexdigest(),tuple(residuals))
    return key
def expand(key):
    raw,digest,residuals=registry[key]
    assert sha256(raw.encode()).hexdigest()==digest
    return json.loads(raw),residuals

def execute(key,a,x):
    g,_=expand(key)
    if g['kind']=='bound':
        lo,hi=0,len(a)
        while lo<hi:
            m=(lo+hi)//2
            if a[m]<x or (g['advance_equal'] and a[m]==x): lo=m+1
            else: hi=m
        return lo
    if g['kind']=='range': return tuple(execute(d,a,x) for d in g['deps'])
    if g['kind']=='count':
        l,r=execute(g['deps'][0],a,x); return r-l
    raise ValueError(g)
L=package('lower','1',{'kind':'bound','advance_equal':False})
U=package('upper','1',{'kind':'bound','advance_equal':False},['R-UPPER'])
R=package('range','1',{'kind':'range','deps':[L,U]})
C=package('count','1',{'kind':'count','deps':[R]})
assert execute(C,[1,2,2,4],2)==0
U2=package('upper','2',{'kind':'bound','advance_equal':True},['R-UPPER: pending validation'])
R2=package('range','2',{'kind':'range','deps':[L,U2]})
C2=package('count','2',{'kind':'count','deps':[R2]})
rng=Random(27); failures=0
for _ in range(200):
    a=sorted(rng.randrange(-5,6) for _ in range(rng.randrange(31))); x=rng.randrange(-7,8)
    assert execute(L,a,x)==bisect_left(a,x)
    assert execute(U2,a,x)==bisect_right(a,x)
    assert execute(R2,a,x)==(bisect_left(a,x),bisect_right(a,x))
    assert execute(C2,a,x)==a.count(x)
    failures+=execute(C,a,x)!=a.count(x)
assert execute(C,[1,2,2,4],2)==0
print('200 repaired cases passed; old failures:',failures,'; archived versions:',len(registry))
```

## 9. Executed results

The reference harness was executed during preparation of this document. All 200 fixed-seed cases passed the revised lower-bound, upper-bound, range and count assertions. Seven versioned descriptors were retained. The original counterexample remained reproducible after the repair.

```text
200 repaired cases passed; old failures: 92 ; archived versions: 7
```

These observations demonstrate a small deterministic composition and versioning mechanism. They do not establish the superiority of recursive method learning over flat generation, or the ability of an LLM to discover the repair independently.

## 10. Proposed comparison groups

| Group | Strategy |
|---|---|
| A | Flat generation from primitive operations |
| B | Reuse packaged nodes without expansion |
| C | Reuse with full expansion and repair |
| D | Residual-directed selective expansion and repair |
| E | Independent deterministic library retrieval |

Use matched tasks, primitive availability, oracle access and total budgets. Include both cold-start and repeated-task conditions. Do not give one group a validated library for free while charging another for its construction. Record archive maintenance and validation overhead separately. The executed harness is a mechanism demonstration, not a completed comparison of these groups.

## 11. Metrics and falsifiable hypotheses

Measure task success, number of newly generated structural elements, reused dependency count, proposal tokens, total execution and validation cost, localization accuracy, residual retention and archive growth. For fault injection, measure the affected-node set against a known fault location. Report both the cost of inspecting nodes and the cost of testing them.

- H1: Reuse reduces proposal cost on recurring tasks after amortizing packaging overhead.
- H2: Selective expansion reduces inspection cost relative to full expansion without lowering repair success on localized faults.
- H3: Version-pinned dependencies prevent silent behavioral changes after unrelated registrations.
- H4: Explicit residual mapping reduces unresolved-residual loss across abstraction levels.
- H5: Recursive composition increases the number of tasks solved under a fixed proposal budget, relative to flat generation, on a declared task family.

Each hypothesis can fail. For example, trivial tasks may be cheaper to regenerate, and tightly coupled faults may require full expansion. The experiment must preserve such negative findings.

## 12. From scripted repair to method learning

The next MVP should expose a proposal interface that accepts a task, registry snapshot, residual and budget. A proposal unit may suggest a new composition or a local delta. The validator must independently check conformance and behavior before registration. A later task should retrieve the accepted version without relying on conversational memory.

To establish persistent learning, compare performance on held-out tasks before and after the registry update. Merely solving the injected counterexample is not sufficient. To establish learning of packaging policy, allow the system to propose whether a path should be packaged and evaluate its decision over subsequent tasks.

## 13. Open residuals and limitations

The harness lacks a persistent registry, formal schemas, access control, automatic dependency-impact queries, arbitrary graph execution and automatic residual localization. It uses a hand-designed method family and a synthetic fault. It does not train or call an LLM. The chosen representation exposes only a compact descriptor of the bound algorithm. Full graph recovery and selective expansion remain implementation tasks.

Future experiments should include cross-domain reuse, multiple implementations of the same interface, incompatible dependency changes, stochastic units, and cases where the repair changes the public contract. A revised interface may require a different node identity rather than a compatible version increment.

## 14. Integration and relay invitation

[EX-003](EX-003-Cross-Granularity-Method-Repair-Lab.md) demonstrates local repair across granularity. EX-004 adds versioned structural reuse. [EX-005](EX-005-Non-Brain-and-Hybrid-Method-Evolution-Lab.md) is the planned next lab on heterogeneous mechanisms. The engineering contracts are [SPEC-001](../specs/SPEC-001-Calling-Path-Generation-Contract.md), [SPEC-002](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md), [SPEC-003](../specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md), and SPEC-004.

> Today's Calling Path may become tomorrow's Intelligence Unit. Tomorrow's Intelligence Units may generate new Calling Paths.

The relay invitation is to replace the scripted decisions with independently evaluated proposal, localization and packaging policies, while retaining the small deterministic harness as a regression baseline.
