# EXT-003 — Granularity, Perspective, and Mechanism Relay

*Cross-Representation Method Learning and the Growth of Intelligence*

**Authors:** Sizhe Tan & GPT-Obot  
**Parent:** DGML-IFL / RP-004 — Calling Path Intelligence, Granularity Relay, and Open Method Evolution  
**Version:** v0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Research proposal and candidate engineering design; not an experimentally validated architecture.

## Abstract

Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL) investigates how methods can be generated, tested, repaired, accumulated, and reused. This extension proposes that method improvement need not occur within a fixed representation or at a fixed granularity. A residual that is difficult to resolve at one level may become localizable at another; a change of perspective may expose an overlooked constraint; a change of computational mechanism may replace an expensive search with a tractable operation. We call these transitions Granularity Relay, Perspective Relay, and Mechanism Relay. Their common purpose is to transfer a partially solved problem, its evidence, constraints, and unresolved residuals into a representation or mechanism with a potentially better comparative advantage. We propose a residual-preserving relay contract, an on-demand selection policy, and a bottom-up validation program. The central hypothesis is that learning when and how to relay may itself constitute reusable method intelligence.

**Keywords:** granularity relay, perspective relay, mechanism relay, calling graph, method learning, residual localization, structural intelligence, multi-plane organization, DGML-IFL.

## 1. Motivation: Beyond Fixed-Space Iteration

A conventional iterative method-learning process can be represented as `M0 → M1 → M2 → ...`, where each successor is a modification of its predecessor. This representation is useful but conceals a major degree of freedom: the space in which the modification is made.

A failed scheduling strategy may be repaired by inspecting a single resource conflict, by reconsidering the objective at the strategy level, or by replacing a heuristic with a mathematical optimizer. These interventions differ in kind. They do not merely select different points in the original search space.

DGML-IFL therefore treats the choice of representation, granularity, perspective, and mechanism as part of the method-learning problem itself. A relay is not automatically an improvement. It is a candidate intervention whose contribution must be established through execution, evidence, and falsification.

> Method intelligence may reside not only in solving a problem within a space, but also in discovering when to leave that space and how to return with a useful increment.

## 2. Three Relay Dimensions

| Dimension | What changes | Example | Principal risk |
|---|---|---|---|
| Granularity | Unit of representation or operation | Expand a method into its calling edges | Combinatorial expansion or abstraction loss |
| Perspective | View, objective, or evaluation projection | Re-examine a schedule from a resource rather than a task perspective | Conflicting objectives or incompatible evidence |
| Mechanism | Computational or reasoning procedure | Replace enumeration with dynamic programming | Invalid assumptions or translation overhead |
| Temporal (complementary) | Stage at which accumulated knowledge is reused | Retrieve a previously validated repair | Stale applicability conditions |

These dimensions are analytical distinctions, not mutually exclusive categories. A transition may change several simultaneously. A Fourier transform changes representation and may enable a different computational mechanism, but does not necessarily change granularity. Likewise, switching from a language model to an exact solver is a mechanism change even if both operate on the same problem variables.

A relay should be described by its actual changes rather than by the name of the tool performing it.

## 3. Granularity Relay

Granularity is relative to a declared task, representation, and unit of operation. A method may be a single callable node from the perspective of its caller and a complex graph from the perspective of its maintainer.

| Level | Typical objects | Candidate comparative advantage |
|---|---|---|
| Coarse | Goals, strategies, method families | Direction selection, analogy, global organization |
| Intermediate | Methods, calling graphs, subplans | Composition, sequencing, dependency management |
| Fine | Method slices, nodes, edges, predicates | Precise falsification and localized repair |
| Native | Executable state, observations, numerical values | Direct measurement and operational verification |

Native execution is a grounding role rather than necessarily the finest level: an executable solver may itself operate on aggregated objects. The levels above are illustrative and must not become a mandatory hierarchy.

Three recurring operations are proposed:

- **Downward relay:** expose internal structure, identify failing dependencies, and localize a residual.
- **Upward relay:** abstract a failure into a more general problem class, enabling retrieval or analogy.
- **Return relay:** instantiate or recompose the resulting increment and verify it against the original task.

![Granularity Relay and Recursive Path–Node Evolution](../figures/Fig-003-Granularity-Relay-and-Recursive-Path-Node-Evolution.png)

A relay can also remain at a similar granularity while reorganizing the units themselves. The important question is whether the transformation improves discoverability, localizability, or operability under a specified budget.

## 4. Perspective Relay

A perspective selects what is visible, relevant, or valuable in a problem state. A single state can admit multiple perspectives without becoming multiple independent realities.

For example, a scheduling system may represent the same assignments through task completion, resource occupancy, deadline risk, or fairness. A resource perspective can reveal a collision hidden by a task-oriented summary. A fairness perspective can reveal an unacceptable distribution even when aggregate throughput is high.

Perspective relay should preserve the distinction between changing the representation of an objective and changing the objective itself. The latter requires explicit authorization from the relevant subject or policy. A method must not silently redefine success to make a residual disappear.

Evidence generated under one perspective may be relevant but insufficient under another. Cross-perspective equivalence is therefore conditional on the observation, tolerance, and decision boundary being considered. This connects the proposal to CEVI and the perspective-dependent evidence structures investigated elsewhere in SI.

## 5. Mechanism Relay and Non-Brain Methods

A method-learning architecture should not restrict its callable intelligence resources to mechanisms inspired by biological cognition. Exact solvers, dynamic programming, indexing, numerical methods, and symbolic transformations may all contribute to method discovery and execution.

A language model may propose a graph decomposition, an exact algorithm may solve the resulting subproblem, and a structural validation unit may identify a violated precondition. The resulting method is hybrid even if none of its components changes internally.

Mechanism relay is justified by a callable contract and evidence of utility, not by the biological or artificial origin of the mechanism. Brain-inspired units remain valuable sources of design hypotheses, but biological correspondence is not an admission criterion.

A mechanism can itself become the object of learning: the system may learn its applicability boundary, a better parameterization, a more effective composition, or a new implementation. These are distinct achievements and should be recorded separately.

## 6. A Residual-Preserving Relay Model

Let a method-learning state be represented by

`S = (T, M, g, p, k, C, E, R, B)`

where `T` is the task, `M` the candidate method, `g` the granularity, `p` the perspective, `k` the mechanism, `C` the constraints, `E` the evidence, `R` the residual set, and `B` the remaining resource budget.

A candidate relay operator maps `S` to `S'` and returns a trace `L` describing the transformation. The trace records source and target representations, correspondence mappings, information loss, new assumptions, and obligations for return validation.

Residual preservation does not require identical residual expressions. A coarse residual may map to several fine residuals, and several fine residuals may map to one abstract failure class. The requirement is accountability: every source residual must be mapped, explicitly discharged by evidence, or retained as an unresolved obligation.

The same principle applies to hard constraints. A relaxed subproblem may be useful for exploration, but its solution cannot be promoted to a validated solution of the original task without restoring and checking the original constraints.

### Illustrative relay record

```yaml
relay_id: GR-001
source:
  method: schedule-v1
  granularity: task-plan
  perspective: task-completion
  mechanism: heuristic
  residuals: [R-overlap]
target:
  granularity: resource-interval
  perspective: resource-occupancy
  mechanism: interval-check
mapping:
  R-overlap: [R-conflict-A-B]
  hard_constraints: preserve
  information_loss: [global_strategy_context]
return_obligations:
  - restore_global_strategy_context
  - validate_all_original_constraints
  - compare_objective_and_cost
status: proposed
```

This is a conceptual example, not a normative schema. The normative interface is reserved for [SPEC-003](../specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md).

## 7. Granularity Selection Intelligence

The ability to select a useful relay is itself a candidate method. Selection may depend on the structure of a residual, prior success with similar failures, available mechanisms, estimated information gain, and the cost of translation and verification.

An initial implementation need not train a specialized selector. It may use explicit rules and a small registry of prior relay outcomes, with an LLM proposing alternatives when the rules are insufficient.

Candidate triggers include repeated failure at the current level, an ambiguous failure location, a known abstraction that supports analogy, or an exact mechanism whose preconditions appear satisfied. A successful relay can be archived with its triggering conditions and measured cost. A failed relay is also informative and should not be discarded merely because it did not improve the method.

A possible ranking heuristic is

`score(a) = estimated_utility_gain(a) - estimated_total_cost(a) - estimated_risk_penalty(a)`

where quantities are normalized to a declared decision scale. Hard constraints remain gates rather than penalties. Estimates are not evidence of success; actual outcomes update the selector. Under high uncertainty, a cheap probe may be preferable to a high-cost full transformation.

This proposal extends the on-demand Servo and adaptive search concepts of RP-003. It is not a claim that a universal optimal granularity exists.

## 8. Calling Paths, CoT, and Imitation-Leap Collaboration

A CoT-style proposal unit can elaborate a candidate path at its current level. When progress stalls, a relay selector can request a finer method slice or a coarser problem abstraction. An imitation-leap unit may then retrieve an analogous structure from another domain. The candidate is subsequently instantiated and tested.

```mermaid
flowchart TD
    A[Candidate calling path] --> B[Execution or check]
    B --> C{Residual detected?}
    C -->|No| D[Archive with evidence]
    C -->|Yes| E[Localize and select relay]
    E --> F[Expand to method slice]
    E --> G[Abstract and retrieve analogy]
    E --> H[Change mechanism]
    F --> I[Recompose candidate]
    G --> I
    H --> I
    I --> B
```

The loop is bounded by resource limits, repeated-state detection, and explicit stopping conditions. A language-generated reasoning trace is a candidate representation, not necessarily a faithful trace of internal model computation. Executable calling paths require separate conformance and execution evidence.

## 9. Recursive Growth: Relay Changes the Unit System

A validated path can be packaged as a callable unit, allowing a future method to operate at a coarser granularity. When a new residual appears, the unit may be expanded to expose its internal graph.

`Path → Validated package → Node in a new path → On-demand expansion`

This creates a potential feedback mechanism: method learning produces new units, and new units alter the search space of future method learning. Packaging does not automatically establish generality. A package must retain its preconditions, version, evidence, known residuals, and internal graph or an adequate localization interface.

The reverse operation is structural expansion, not a promise to undo arbitrary external side effects. Execution rollback requires its own contract.

See [EXT-004](EXT-004-Recursive-Path-Node-Evolution.md) and [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md) for the planned detailed treatment.

## 10. Bottom-Up Example: Repairing a Resource Schedule

Consider three non-preemptive jobs on one machine: A takes 3 time units and must finish by time 5; B takes 2 units and must finish by time 4; C takes 1 unit and must follow A. All jobs are available at time zero. The goal is feasibility, with makespan as a secondary objective.

An initial candidate schedules A at `[0,3)`, B at `[3,5)`, and C at `[5,6)`. B misses its deadline by one unit.

| Stage | Relay operation | Result |
|---|---|---|
| Initial check | Native execution of constraints | Residual: B completion 5 > deadline 4 |
| Downward relay | Inspect intervals and precedence | B must start no later than 2 |
| Perspective relay | View schedule by deadline slack | B has the tighter latest start |
| Mechanism relay | Enumerate precedence-feasible orders | Candidate order B, A, C |
| Return relay | Reconstruct and verify schedule | B `[0,2)`, A `[2,5)`, C `[5,6)` |

The repaired schedule satisfies all constraints and has makespan 6, equal to the sum of processing times and hence optimal for this example. This is a hand-worked demonstration, not an empirical comparison of relay policies.

A fixed-space search could also find the same answer. The research question is whether relay-guided localization and reuse improve performance on larger, held-out families under matched budgets. The earliest-deadline heuristic should not be promoted as universally valid for arbitrary precedence constraints or release times.

## 11. Experimental Design and Falsifiable Hypotheses

Use a small suite of scheduling, graph, and algorithm-repair tasks with executable checkers. Compare the following policies under matched model, tool, and total resource budgets:

| Policy | Allowed intervention |
|---|---|
| B0 | Same-granularity iteration |
| B1 | Granularity relay only |
| B2 | Perspective relay only |
| B3 | Mechanism relay only |
| B4 | Adaptive combined relay |
| B5 | Random relay with matched transformation opportunities |

Record success rate, constraint violations, residual localization precision and recall where ground truth exists, total compute and wall time, translation overhead, and held-out reuse. Report paired differences and uncertainty intervals across tasks and seeds. Include cases where the initial representation is already adequate, where abstraction loses essential information, and where a proposed mechanism is inapplicable.

- **H1:** Granularity relay improves budget-matched repair success on tasks with localized hidden failures. Reject or narrow the claim if improvement is absent or offset by cost.
- **H2:** Perspective relay improves detection of constraints poorly exposed by the initial view. Reject if additional detections are predominantly false positives.
- **H3:** Mechanism relay improves cost or success on tasks with identifiable alternative algorithmic structure. Reject if translation and verification overhead eliminates the advantage.
- **H4:** A learned relay selector outperforms random and fixed relay policies on held-out tasks. Reject if gains disappear after controlling for search budget and task leakage.
- **H5:** Residual-preserving contracts reduce silent constraint loss compared with untracked transformations. Reject if violations are not reduced or if the cost is prohibitive for the intended domain.

No numerical outcomes are asserted. Thresholds, sample sizes, and acceptance criteria should be fixed before evaluation. See [EX-003](../examples/EX-003-Cross-Granularity-Method-Repair-Lab.md) and the [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 12. Governance and Open Residuals

Relay introduces new failure modes: loss of constraints during abstraction, excessive expansion, invalid analogy, conflicting perspectives, oscillation between representations, and propagation of incorrect packaged methods. A practical implementation should enforce explicit mappings, budget limits, cycle detection, provenance, original-task validation, and quarantine of invalidated packages.

Open questions include how to discover new granularity systems, how to compare evidence across incompatible representations, how to select a relay without spending more than direct search, and how to preserve useful uncertainty rather than forcing premature equivalence. The applicability of a relay may be learned at a different granularity from the relay itself, creating a further meta-learning problem.

These residuals are intentional research openings, not implementation promises.

## 13. Related Work and Research Delta

Hierarchical planning, abstraction in search, multigrid methods, adaptive discretization, temporal abstraction in reinforcement learning, program refactoring, and algorithm selection already demonstrate important forms of changing units, representations, or mechanisms. The present proposal does not claim to originate those operations.

Its proposed contribution is to study their integration as explicit, residual-preserving, learnable relay operations inside a growing method-learning architecture, including the accumulation of evidence about when to switch and how to return. The integration and its comparative advantage remain to be validated.

Selected reference anchors (bibliographic details should be checked before release):

1. Knoblock, C. A. (1994). Automatically generating abstractions for planning. *Artificial Intelligence*, 68(2), 243–302.
2. Sutton, R. S., Precup, D., & Singh, S. (1999). Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning. *Artificial Intelligence*, 112, 181–211.
3. Rice, J. R. (1976). The algorithm selection problem. *Advances in Computers*, 15, 65–118.
4. Wei, J., et al. (2022). Chain-of-thought prompting elicits reasoning in large language models. *NeurIPS*. https://arxiv.org/abs/2201.11903
5. Yao, S., et al. (2023). Tree of thoughts: Deliberate problem solving with large language models. *NeurIPS*. https://arxiv.org/abs/2305.10601

## 14. Relay Invitation and Conclusion

The immediate engineering priority is a small, executable relay loop, not a comprehensive taxonomy or a newly trained model. Contributors are invited to supply counterexamples, alternative relay policies, explicit mapping contracts, and reproducible budget-matched experiments.

The long-term hypothesis is that the organization of method intelligence can itself become a learned object. Different granularities, perspectives, and mechanisms can contribute complementary increments, while validated paths can become new callable units. Non-brain and hybrid methods can participate on equal evidential terms.

> A residual is not only a signal to repair a method. It may also be a signal to change the granularity, perspective, or mechanism through which the method is being learned.

### Companion documents

- [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md)
- [EXT-001 — CoT and Calling Path Learning](EXT-001-CoT-as-Implicit-Method-and-Calling-Path-Learning.md)
- [EXT-002 — Specialized Calling Path LLMs](EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md)
- [EXT-005 — Open Method Evolution](EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

Companion links and figure references follow the approved RP-004 directory plan; some targets are planned rather than currently available.
