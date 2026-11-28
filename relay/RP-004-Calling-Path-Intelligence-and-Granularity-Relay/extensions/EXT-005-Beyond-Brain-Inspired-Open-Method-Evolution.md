# EXT-005 — Beyond Brain-Inspired Open Method Evolution

## From Brain Unit Families to an Open and Growing Intelligence Unit Ecology

**Parent program:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Relay Piece:** RP-004 — Calling Path Intelligence, Granularity Relay, and Open Method Evolution  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-27  
**Version:** v0.1.0  
**License:** Apache-2.0  
**Status:** Research proposal and candidate engineering design; empirical validation pending.

## Abstract

Brain-inspired functional decomposition provides a productive starting point for method learning, but it need not define the boundaries of artificial method intelligence. Mathematical algorithms, engineering structures, language-model-native capabilities, and newly generated hybrid methods may all contribute to an open intelligence ecology. More importantly, these resources need not remain static tools: their selection policies, applicability boundaries, internal structures, and compositions may themselves evolve through iterative falsification and localization (IFL). This extension proposes a source-neutral admission contract, distinguishes functional intelligence from organizational intelligence, and connects cross-mechanism and granularity relay with recursive Path–Node evolution. A small scheduling example illustrates how an exact optimization method can supply evidence that changes a learned dispatch policy. The proposed ecology is a research architecture, not a claim that heterogeneous composition necessarily improves performance or produces general intelligence.

**Keywords:** Non-Brain Methods, open method evolution, Intelligence Unit, Brain Unit, Calling Graph, Granularity Relay, hybrid intelligence, IFL, structural learning.

## 1. Motivation: Inspiration Is Not an Admission Boundary

The initial Brain Unit decomposition of DGML-IFL identifies functional responsibilities needed for a method-learning loop. It is a useful organizational hypothesis inspired partly by human cognition. It does not require that each responsibility be implemented by a biological analogue, a separate neural model, or even a learned algorithm.

RP-004 extends the proposal in two directions. First, existing LLM capabilities such as chain-of-thought (CoT) generation can provide initial implementations of several proposal functions. Second, mathematical and engineering methods can enter the same ecology without being translated into brain-like mechanisms.

The second direction is not merely a tool-use proposal. An optimization algorithm may expose a residual that causes a new heuristic to be discovered. A deterministic indexing mechanism may acquire a new partition policy. A hybrid Calling Graph may become a reusable Method Node. The method vocabulary itself changes as these structures are validated and accumulated.

> Brain-inspired intelligence is a source of method intelligence, not a boundary on its evolution.

The research question is whether a common organizational and evidential environment can support this growth while preserving the native advantages of heterogeneous methods.

## 2. A Source-Neutral Intelligence Unit Abstraction

An Intelligence Unit (IU) is a callable functional abstraction that contributes to a task or to the learning of methods. The term is operational: it does not imply consciousness, agency, or general reasoning ability.

A Brain Unit remains a useful role-oriented specialization of this abstraction. A Method Node is a callable representation of a method or graph fragment at a selected granularity. A Method Node may implement an IU; not every IU must have an expandable internal graph.

The proposed ecology admits multiple origins:

| Origin or mechanism | Examples | Potential contribution |
|---|---|---|
| Brain-inspired | Imitation, self-modeling, adaptive attention | Transfer, monitoring, exploration |
| LLM-native | CoT generation, language-conditioned planning | Candidate path generation and synthesis |
| Mathematical | Dynamic programming, Fourier transforms, branch and bound | Exact or approximate computation under defined assumptions |
| Engineering | Indexing, compilers, finite-element solvers | Efficient addressing, transformation, numerical execution |
| SI-native or hybrid | CDE, proposed Mountain-Echo Search, generated compositions | Structured revision, discovery, cross-mechanism organization |

These categories are descriptive, overlapping tags rather than mutually exclusive classes. Non-Brain denotes a method whose admission does not depend on a biological analogue; it does not establish that no such analogue exists.

A unit's origin is useful provenance, but its admission should depend on its contract, evidence, applicability and resource requirements.

## 3. Functional and Organizational Intelligence

Functional intelligence concerns what a unit can accomplish under a specified contract. Organizational intelligence concerns how units are selected, connected, scheduled, evaluated and revised.

A shortest-path solver can have strong functional capability without knowing when its graph representation is appropriate. An LLM may suggest a graph representation but fail to calculate a reliable optimum. A validator can identify infeasibility without proposing a repair. Their combination can be useful precisely because their responsibilities differ.

A candidate method is represented as a constrained Calling Graph:

```text
Method = (Graph, Contracts, Applicability, Evidence, Residuals, Version)
```

Graph edges express typed data or control dependencies. They may include conditional calls, bounded iteration, fallback, and explicit transitions between representations. The organization is itself a method and can be learned independently of the implementation of its constituent units.

The separation is relative rather than absolute: an optimization unit may internally organize many operations, while an organizational planner is a functional unit from the perspective of its caller. Granularity Relay makes this relativity explicit.

## 4. From Tool Use to Method Evolution

Calling a solver is not sufficient evidence of method learning. A stronger claim requires a persistent, attributable change that affects future method generation or execution.

| Level | Persistent change | Example |
|---|---|---|
| L0: Invocation | None required | Call a fixed solver |
| L1: Selection learning | Routing or applicability policy | Prefer a solver for a validated task class |
| L2: Configuration learning | Reusable parameter or representation policy | Select decomposition or discretization based on evidence |
| L3: Structural learning | Internal method or Calling Graph revision | Replace a failing greedy rule with a bounded search |
| L4: Organizational growth | New callable abstraction or composition policy | Package a validated hybrid path and reuse it in new methods |

These levels are not a mandatory sequence or a universal intelligence scale. A deterministic method may remain unchanged internally while its surrounding selection and composition methods evolve. Conversely, a learned internal algorithm may improve without creating any new organizational structure.

For DGML-IFL, each persistent change should identify its parent version, motivating residual, scope of evidence, and conditions for rollback. This prevents ordinary repeated tool use from being mislabeled as learning.

## 5. Relay Across Mechanisms and Granularities

EXT-003 distinguishes granularity, perspective, and mechanism relay. Open method evolution depends on all three, but they must not be conflated.

A Fourier transform changes representation; it need not change granularity. A finite-element discretization changes the computational representation and resolution; it introduces approximation obligations. Dynamic programming reorganizes a problem around reusable subproblems when an adequate state representation and recurrence exist. Branch and bound exploits valid bounds to exclude regions of a search space.

Each method has native semantics that must survive organizational integration. A planner should not treat a heuristic score as a certified bound, a numerical approximation as an exact equality, or a language explanation as an execution trace.

A relay should therefore carry a translation contract specifying what is preserved, what is approximated, and what remains unresolved. If the target mechanism cannot represent a source constraint, the transition is rejected or explicitly restricted to exploratory use. The source residual is not silently marked as resolved.

## 6. LLM-First Without LLM-Only

An LLM can bootstrap an ecology by proposing representations, methods, and combinations before a large explicit method library exists. SI can then provide structured execution, verification, localization and accumulation. This is the LLM-First and SI-Following architecture discussed in EXT-002.

As the library grows, the appropriate routing policy may change. A known task with a validated exact algorithm need not incur an LLM call. A novel task may benefit from LLM-generated proposals. A failed numerical method may require a domain-specific diagnostic rather than additional natural-language reasoning.

LLM-first is therefore an exploration strategy, not a permanent scheduling rule. The routing policy should compare expected value, cost, uncertainty, and applicability, while retaining hard constraints as gates rather than weighted preferences.

The resulting explicit method records may later provide training or evaluation data for specialized Calling Path models. Such parameter learning is optional and should be evaluated separately from structural accumulation.

## 7. Candidate Admission and Evolution Contract

A minimal registry can be implemented using ordinary versioned files or a small database. The following illustrative YAML is not a normative replacement for SPEC-002 or SPEC-004.

```yaml
unit_id: scheduling.exact_partition
version: 0.1.0
origin_tags: [mathematical, non_brain]
role: candidate_generator_and_reference_solver
inputs:
  jobs: nonnegative_integer_durations
  machines: 2
outputs:
  assignment: machine_index_per_job
  makespan: nonnegative_integer
applicability:
  - independent_nonpreemptive_jobs
  - identical_machines
  - bounded_instance_size
hard_constraints:
  - every_job_assigned_exactly_once
resource_policy:
  enumeration_limit: 4096
  on_limit: return_budget_exhausted
validation:
  independent_checker: scheduling.assignment_checker
  evidence_status: illustrative_only
known_residuals:
  - exponential_search_cost
  - no_release_dates_or_precedence_constraints
provenance:
  implementation: pending
  parent_version: null
expansion:
  available: true
  graph_ref: pending
lifecycle: proposed
```

Admission to the registry does not authorize execution. Contract conformance, capability permissions, resource limits and validation status govern runtime eligibility. An unverified unit can be retained as a proposal without being promoted to a trusted default.

Units may progress through proposed, conformant, experimentally validated, restricted, deprecated and retired states. Validation is scoped to a task class and version. A change in a dependency may invalidate only part of the evidence, requiring targeted revalidation rather than unconditional promotion or deletion.

## 8. The Growing Ecology

![Open and Growing Intelligence Unit Ecology](../figures/Fig-004-Open-and-Growing-Intelligence-Unit-Ecology.png)

*Figure 4. Candidate source-neutral ecology. The figure is a planned companion artifact.*

```mermaid
flowchart TD
    A[Problem or residual] --> B[Method proposal family]
    B --> C[LLM-native units]
    B --> D[Mathematical and engineering units]
    B --> E[Brain-inspired and hybrid units]
    C --> F[Constrained Calling Graph]
    D --> F
    E --> F
    F --> G[Execute and independently validate]
    G --> H{Evidence supports promotion?}
    H -->|Yes| I[Versioned method registry]
    H -->|No or uncertain| J[Localize residual and revise]
    J --> B
    I --> B
    I --> K[Package reusable Method Node]
    K --> I
```

The feedback edges are central. Without them, the architecture is only a heterogeneous execution pipeline. With persistent evidence, scoped revisions and reuse, it becomes a candidate method-learning system.

Path-to-Node packaging (EXT-004) allows a validated composition to become a new callable unit. Its internal graph and evidence remain available for authorized inspection and localization. If the unit is an external opaque service, the registry must instead record that limitation; reversibility cannot be assumed.

Growth is not measured merely by the number of units. Redundant, unreliable or expensive units may be merged, restricted or retired. A smaller registry with better routing and coverage can represent meaningful growth.

## 9. Bottom-Up Example: A Scheduling Method Learns From a Non-Brain Method

Consider two identical machines and independent nonpreemptive jobs with durations 8, 7, 6, 5, 4. The objective is to minimize makespan. This is a hand-checkable example, not an executed benchmark.

An LLM proposes longest-processing-time-first (LPT), a known dispatch heuristic: sort jobs by descending duration and assign each to the currently least-loaded machine, breaking ties by machine index.

| Job | Machine A load | Machine B load |
|---|---:|---:|
| 8 | 8 | 0 |
| 7 | 8 | 7 |
| 6 | 8 | 13 |
| 5 | 13 | 13 |
| 4 | 17 | 13 |

The makespan is 17. An independent lower bound is half the total duration, namely 15. The gap of 2 is a residual relative to the lower bound; by itself it does not prove that the heuristic is suboptimal.

A small exact partition search finds A = {8, 7}, B = {6, 5, 4}. Both loads equal 15, attaining the lower bound and certifying optimality for this instance. The exact solver supplies evidence unavailable from the heuristic alone.

IFL localizes the discrepancy to the assignment decisions rather than to the objective definition or feasibility checker. One possible repair is a bounded post-processing search over pairwise job swaps. Swapping job 8 on A with job 6 on B changes the original loads from 17 and 13 to 15 and 15. This repair is valid for the example; it is not guaranteed to attain the optimum on other instances.

The candidate learned method is now:

```text
LPT -> independent feasibility check -> lower-bound gap
    -> if gap exceeds threshold and budget permits:
         bounded pairwise-swap improvement
    -> independent validation -> archive evidence and residuals
```

For small instances, exact search can provide reference labels. For larger instances, it may be too costly and should not be required at runtime. The revised policy is admitted only after tests on independent instances, including cases where pairwise swaps do not help.

This example demonstrates a concrete distinction: the exact algorithm is not merely called to solve a task. Its evidence motivates a persistent candidate change in the heuristic's organization. The candidate can later become a Method Node if its contract and comparative performance justify promotion. Neither LPT nor pairwise local search is claimed as a new algorithm.

## 10. Comparative Validation Design

Use a fixed generator of scheduling instances, a held-out test split, identical feasibility checkers and explicitly recorded compute budgets. Separate training or discovery costs from deployment costs. Where exact solutions are available, report optimality gaps; otherwise report certified bounds and avoid claiming optimality.

| Arm | Configuration |
|---|---|
| A | Fixed LPT heuristic |
| B | LLM proposal with independent checker, no persistent learning |
| C | Fixed LPT plus bounded swap search |
| D | Evidence-governed routing and persistent method revision |
| E | D with Path-to-Node packaging and cross-task reuse |

Arm C is essential: it tests whether gains attributed to learning are simply the result of adding a known stronger heuristic. Match inference and search budgets where possible, and report unmatched costs separately. Use multiple seeds for stochastic proposal mechanisms. Measure feasibility rate, optimality gap, runtime, proposal cost, reuse rate, and regression after dependency changes.

Record unsuccessful relays, rejected proposals, and tasks outside applicability boundaries. An improvement on one scheduling family is not evidence of domain-general method evolution.

## 11. Testable Hypotheses

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| H1 | Source-neutral admission expands useful task coverage under a fixed budget. | Added mechanisms provide no coverage gain or increase failures and costs. |
| H2 | Cross-mechanism evidence improves subsequent method selection or revision. | Persistent revision performs no better than a matched fixed hybrid baseline. |
| H3 | Granularity-aware packaging improves reuse without reducing constraint conformance. | Reuse gains disappear or constraint violations increase. |
| H4 | Residual-preserving localization reduces repair cost after failures. | Matched systems without localization repair equally well or better. |
| H5 | Adaptive routing reduces unnecessary LLM calls on known tasks without unacceptable quality loss. | Cost savings are offset by degraded outcomes or routing overhead. |

These hypotheses are candidate research claims. Thresholds, sample sizes, task distributions and stopping criteria should be specified before experiments. Negative results should narrow the applicability boundary rather than be discarded.

## 12. Scientific Boundaries and Open Residuals

An open ecology does not guarantee useful emergence. Heterogeneous methods may be incompatible, translation costs may dominate, and an expanding registry may make selection harder. An LLM may invent invalid preconditions or produce persuasive but false explanations. A validated component may fail when composed with another component whose assumptions differ.

Method evolution must therefore preserve the distinction between proposal confidence and validated evidence. It must also preserve uncertainty about the internal behavior of opaque components. Automated method generation is not unrestricted permission to modify executable code or objectives; candidate changes require controlled evaluation and appropriate authorization.

Open questions include how to discover new unit boundaries, how to learn relay policies without overfitting, how to compare heterogeneous evidence, and how to detect harmful dependency propagation. The possibility of genuinely novel Non-Brain mechanisms remains an open research direction, not an established outcome.

The related question of whether consciousness-related functions can be reproduced through nonbiological mechanisms belongs to EXT-006. Functional method growth does not establish subjective experience, consciousness, or personal identity continuity.

## 13. Relationship to Existing Research and DGML-IFL Delta

Algorithm portfolios and per-instance algorithm selection already study the comparative advantages of different solvers. Automated algorithm configuration and hyper-heuristics address selection and generation of heuristics. Hierarchical reinforcement learning and program synthesis investigate reusable abstractions. Tool-augmented language models investigate external capability invocation. These are important precedents, not merely analogies.

The proposed DGML-IFL delta is their integration into an explicit, residual-preserving method-learning lifecycle in which granularity, mechanism, and the callable vocabulary can evolve together. Whether this integration offers advantages beyond established approaches is an empirical question. No priority claim is made for algorithm selection, abstraction, hybrid computation or automatic heuristic discovery individually.

### Selected references

1. Rice, J. R. (1976). The Algorithm Selection Problem. *Advances in Computers*, 15, 65–118.
2. Burke, E. K., et al. (2013). Hyper-heuristics: A Survey of the State of the Art. *Journal of the Operational Research Society*, 64, 1695–1724.
3. Sutton, R. S., Precup, D., & Singh, S. (1999). Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning. *Artificial Intelligence*, 112, 181–211.
4. Ellis, K., et al. (2021). DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning. *Proceedings of PLDI*. https://arxiv.org/abs/2006.08381
5. Schick, T., et al. (2023). Toolformer: Language Models Can Teach Themselves to Use Tools. https://arxiv.org/abs/2302.04761

Bibliographic details are provided as research anchors and should be verified before release.

## 14. Conclusion and Relay Invitation

The DGML-IFL architecture can begin with brain-inspired functional decomposition without remaining bound to that decomposition. Existing mathematical and engineering methods, LLM-native proposal capabilities, and emerging hybrid structures can enter a shared organizational environment through source-neutral contracts.

The important transition is from invoking heterogeneous resources to learning how to select, revise, combine and package them. A Non-Brain method can be both a contributor to learning and an object of learning. Its native computational advantages should be preserved, not erased by a uniform implementation requirement.

> An open method ecology grows not only by acquiring new intelligence units, but also by learning new ways to organize, transform, validate, and regenerate them.

The immediate Relay invitation is modest: implement the scheduling example, compare persistent revision against fixed hybrid baselines, and preserve all residuals. Extend to additional mechanisms only when the evidence justifies the added complexity.

### Companion artifacts

- [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md)
- [EXT-002 — Specialized Calling Path LLMs](EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md)
- [EXT-003 — Granularity, Perspective, and Mechanism Relay](EXT-003-Granularity-Perspective-and-Mechanism-Relay.md)
- [EXT-004 — Recursive Path–Node Evolution](EXT-004-Recursive-Path-Node-Evolution.md)
- [EXT-006 — Evolutionary Reproducibility and Artificial Consciousness](EXT-006-Evolutionary-Reproducibility-and-Artificial-Consciousness.md)
- [SPEC-002 — Method Proposal Unit Family Interface](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md)
- [SPEC-004 — Path–Node Packaging and Reversible Expansion](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md)
- [EX-005 — Non-Brain and Hybrid Method Evolution Lab](../examples/EX-005-Non-Brain-and-Hybrid-Method-Evolution-Lab.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Some companion artifacts are planned and may not yet exist in the repository.
