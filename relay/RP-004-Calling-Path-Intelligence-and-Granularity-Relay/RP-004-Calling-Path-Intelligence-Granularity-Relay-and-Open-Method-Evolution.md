# RP-004 — Calling Path Intelligence, Granularity Relay, and Open Method Evolution

*From Implicit CoT Learning to an Open and Growing Intelligence Unit Ecology*

**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-27  
**Version:** 0.1.0  
**Parent research program:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Status:** Research proposal and specification-first architecture; experimental validation pending.  
**License:** Apache-2.0 (following the parent repository).

## Abstract

Method learning is not restricted to acquiring individual operations or improving parameters within a fixed solver. It can also involve learning how to organize intelligence resources into executable calling paths, how to change the granularity at which a problem is represented and repaired, and how to turn validated paths into reusable units that participate in subsequent method generation.

This Relay Piece connects existing chain-of-thought (CoT) research to DGML-IFL as an empirical anchor for implicit path-oriented method learning. It proposes a family of method-proposal units, including CoT, imitation-leap, retrieval and composition, initially supported by existing large language models (LLMs). An LLM-first exploration architecture is coupled with structural intelligence (SI) for execution, iterative falsification, localization and persistent accumulation. Granularity Relay is introduced as a candidate mechanism for moving unresolved problems between levels of abstraction and decomposition while preserving constraints and residuals. Recursive Path–Node Evolution allows validated method graphs to become callable units without losing their inspectable internal structure. Finally, an open method ecology admits mathematical, engineering, brain-inspired, LLM-native and hybrid methods without requiring biological correspondence.

The contribution is an integrative architecture and a falsifiable research agenda, not a claim that CoT reveals internal neural computation, that these mechanisms are individually novel, or that artificial consciousness has been achieved.

**Keywords:** method learning; calling graph; chain-of-thought; granularity relay; residual localization; method packaging; structural intelligence; open method evolution.

## 1. Introduction and research motivation

DGML-IFL studies how methods can be generated, tested, localized, revised and accumulated rather than merely selected from a static library. RP-001 introduced a bottom-up learning loop organized around functional Brain Units. RP-002 explored generative method control, constrained method grammars and on-demand servo mechanisms. RP-003 developed question generation, adaptive servo search and TaskGraph-to-ActionGraph planning.

RP-004 asks a complementary question: **what makes the method-learning system itself grow?** A larger library alone does not establish growth in organizational intelligence. The system must learn relationships, reusable paths, appropriate levels of abstraction and new ways of organizing heterogeneous resources.

Three observations motivate the proposal:

- LLMs already generate useful reasoning sequences without requiring an explicit external method library.
- A failed method may be easier to repair at another granularity or under another representation than through repeated search in its current space.
- A validated sequence of operations can become a reusable operation in a larger sequence, changing the effective vocabulary of future search.

The proposed architecture treats these observations as connected mechanisms rather than isolated capabilities.

## 2. CoT as an existing instance of implicit method learning

Chain-of-thought prompting has demonstrated improvements on certain multi-step reasoning tasks [1]. STaR uses generated rationales and answer-conditioned recovery to bootstrap reasoning training [2]. Quiet-STaR explores generating intermediate thoughts to improve future-token prediction [3]. Tree of Thoughts explores multiple candidate reasoning states [4]. Reinforcement-learning-based reasoning models provide further evidence that reasoning behavior can be strengthened through training [5].

These results motivate a broader interpretation of CoT: a generated reasoning sequence can express a candidate Calling Path, and learning to generate useful sequences can constitute implicit method learning at the behavioral level.

Three objects must remain distinct:

| Object | Meaning |
|---|---|
| Expressed reasoning path | A textual or structured account of proposed reasoning steps |
| Executed calling path | An observable sequence or graph of actual operation and tool invocations |
| Internal computational trajectory | Neural activations and computations underlying model behavior |

The first is not guaranteed to faithfully represent the third [6]. Nor does a plausible rationale establish the validity of the second. RP-004 therefore uses externally proposed and instrumented paths, not privileged access to hidden model reasoning.

CoT is an empirical anchor for path-oriented learning, not evidence that the complete DGML-IFL architecture has already been validated.

## 3. Methods as constrained calling graphs

A useful operational abstraction is:

> Method ≈ Constrained Calling Graph.

Represent a method as `M = (V, E, C, I, O, B, P)`, where:

| Element | Role |
|---|---|
| V | Callable operations or nested methods |
| E | Control, data and dependency relationships |
| C | Preconditions, guards, invariants and resource constraints |
| I, O | Input and output contracts |
| B | Applicability and termination boundaries |
| P | Provenance, evidence and known residuals |

A linear Calling Path is a special case. General graphs may contain conditional branches, parallel execution, bounded loops, rollback and external solvers. A graph is a method representation, not a proof of correctness; some methods may require richer continuous or stochastic semantics inside individual units.

A method instance binds the graph to a problem state and parameters. A method family describes admissible variations across instances. Distinguishing these levels prevents overgeneralization from a single successful trace.

## 4. From node learning to path generation learning

Four complementary learning targets are proposed:

| Target | Learned capability |
|---|---|
| Node learning | Recognize and use available intelligence resources |
| Edge learning | Learn compatibility, ordering and dependency relationships |
| Path learning | Acquire reusable sequences or graphs of operations |
| Path generation learning | Construct or adapt paths for previously unresolved tasks |

These are not mandatory chronological stages. A model can exhibit path generation behavior without exposing explicit nodes or edges. Conversely, a symbolic planner can generate paths from explicit contracts without learning neural parameters.

The central research target is not merely storing successful paths, but improving the ability to generate valid paths under new constraints.

![From CoT to Calling Path Intelligence](figures/Fig-001-From-CoT-to-Calling-Path-Intelligence.png)

*Figure 1. Proposed relationship between resource learning, path learning and path generation intelligence.*

## 5. Specialized Calling Path LLMs

A specialized Calling Path LLM is proposed as a model or functional service optimized for method generation rather than unrestricted answer production. Existing reasoning models demonstrate specialization in reasoning behavior; they do not by themselves establish the proposed separation between planning and execution.

The service receives a problem representation, resource registry, constraints, prior method evidence and unresolved residuals. It returns candidate calling graphs with explicit assumptions, expected outputs, fallback branches and validation obligations.

A staged implementation is preferable:

1. Use an existing LLM with a structured output contract.
2. Add retrieval from validated methods and localized failure records.
3. Collect execution-grounded path examples, including rejected alternatives.
4. Consider fine-tuning or distillation only when evidence indicates a benefit over the existing service.

Training targets should reward executable validity, constraint preservation, transfer and cost-adjusted success rather than rationale length or persuasive language. Specialized models must be compared against equally resourced general models.

## 6. The growing method-proposal unit family

The original method-proposal Brain Unit can be refined into sibling functional units:

| Unit | Primary responsibility |
|---|---|
| CoT | Elaborate a candidate path within a selected representation |
| Imitation-Leap | Discover transferable structures from another problem or domain |
| Retrieval | Recover applicable validated methods and evidence |
| Composition | Assemble compatible method slices and operations |
| Emerging units | Introduce new proposal mechanisms as justified by evidence |

Functional separation does not require separate neural models. The initial implementation may use one LLM with distinct contracts. Units may call one another: a CoT path encounters a residual, an imitation-leap unit proposes a different representation, and CoT elaborates the transferred method for validation.

Each unit returns proposals, not unconditional authority to execute. A common interface records resource requirements, assumptions, expected effects, confidence basis and unresolved obligations. Confidence is provisional until grounded in execution or other appropriate evidence.

## 7. LLM-first exploration and SI-following evolution

LLM-first means using broad generative intelligence to establish promising initial search directions. It does not mean forcing an LLM call before every deterministic operation.

![LLM-first architecture](figures/Fig-002-LLM-First-and-Method-Proposal-Unit-Family.png)

*Figure 2. Method-proposal units and structural validation form a feedback loop.*

The proposed loop is:

```text
Problem / Residual
    -> LLM-supported candidate generation
    -> Contract and feasibility checks
    -> Execution or bounded simulation
    -> Evidence and falsification
    -> Localization of failure
    -> Repair, relay, or rejection
    -> Versioned method accumulation
    -> Feedback to future proposal generation
```

A known applicable method may bypass generative exploration. A difficult residual may trigger renewed LLM exploration. The division of labor should evolve according to measured cost, success and uncertainty.

SI provides explicit structural governance, not a guarantee of correctness. Validators may themselves be incomplete or erroneous. Their assumptions, versions and failure modes must be recorded.

## 8. Granularity, perspective and mechanism relay

Granularity Relay is the deliberate transfer of a problem, method or residual between levels of decomposition or abstraction to improve its discoverability, localization or repair.

Distinguish four potentially interacting dimensions:

| Dimension | Change |
|---|---|
| Granularity | Resolution or decomposition of the represented object |
| Perspective | Observational or evaluative viewpoint |
| Mechanism | Solver, representation operator or computational procedure |
| Temporal | Reuse or revision of accumulated intelligence across episodes |

A Fourier transform, for example, changes representation but need not change granularity. A subsequent frequency-band grouping may do so. These distinctions enable meaningful ablation experiments.

Let `T(g,p,k -> g',p',k')` denote a relay between granularity, perspective and mechanism settings. The relay produces a transformed state, a correspondence map, inherited constraints, declared information loss and unresolved residuals. It need not be invertible, but must expose what cannot be reconstructed.

A coarse view may expose strategic structure; a fine view may expose the failing dependency; an alternative mechanism may make a previously difficult operation tractable. No level is universally superior.

The servo should compare candidate relays using expected improvement, uncertainty, computational cost and information-loss risk. This is a proposed decision policy, not an established optimality theorem.

### 8.1 Illustrative repair

Consider a scheduling method that fails a delivery deadline. At route granularity, repeated reordering may not identify the cause. At operation granularity, localization reveals that loading time was omitted. At a coarser resource-allocation granularity, the same residual suggests changing vehicle assignment. A revised method can combine both changes and return to the original evaluation context.

The example is illustrative, not a reported experiment. A valid relay must retain the original deadline and resource constraints rather than improve an easier substituted problem.

## 9. Recursive Path–Node Evolution

A validated graph can be packaged as a callable Method Unit. Its internal graph remains available for inspection and authorized expansion.

```text
A -> B -> C -> D
        |
        | package with contract, evidence and boundaries
        v
        M
        |
        v
X ----> M ----> Y
```

![Granularity relay and recursive evolution](figures/Fig-003-Granularity-Relay-and-Recursive-Path-Node-Evolution.png)

*Figure 3. Cross-granularity repair and recursive Path-to-Node / Node-to-Path evolution.*

Packaging requires a stable interface, explicit applicability conditions, reproducible validation evidence, versioned dependencies, known residuals and an expansion reference. Repeated success is insufficient if the validation domain is narrow or biased.

When a new residual appears, the system may expand the unit, localize the failure, repair a slice and create a new version. Existing dependents must be checked before migration. Rollback restores a prior version where feasible; it does not automatically undo irreversible external effects.

This mechanism is related to procedural abstraction, hierarchical planning, cognitive chunking and learned program libraries [7,8]. RP-004 does not claim to invent abstraction. Its proposed integration is the coupling of recursive packaging with residual-preserving relay and iterative falsification across heterogeneous methods.

**Today's Calling Path may become tomorrow's Intelligence Unit. Tomorrow's Intelligence Units may generate new Calling Paths.**

## 10. Beyond brain-inspired method intelligence

Brain-inspired organization is a productive source of hypotheses, not a membership criterion for intelligence units.

Dynamic programming, mathematical optimization, Fourier analysis, indexing and finite-element methods can contribute to the same method ecology without being justified through biological analogies. LLM-native generation and hybrid SI methods may also be admitted.

Admission should depend on operational contracts, measurable contribution, applicability boundaries and evidence. The source of a method is provenance, not proof of superiority.

Non-Brain methods may grow through parameter adaptation, structural composition, algorithm selection, new abstractions and localized repair. The framework should support these forms of evolution without forcing every method into a neural representation.

## 11. Open and growing intelligence unit ecology

![Open intelligence unit ecology](figures/Fig-004-Open-and-Growing-Intelligence-Unit-Ecology.png)

*Figure 4. Heterogeneous intelligence sources participate in a shared, evidence-governed ecology.*

The ecology has three coupled growth processes:

- **Resource growth:** new callable units enter the registry.
- **Organizational growth:** new relationships, paths and method families are discovered.
- **Representational growth:** new granularities, abstractions and organizational planes become available.

A minimal registry tracks unit identity, version, contract, mechanism, evidence, cost, applicability and dependencies. Selection should remain context-dependent; a single global score can obscure specialized value.

Collective Learning and Relay can transfer validated methods and negative results between participants. Shared records require provenance, compatibility checks and explicit trust boundaries. A method that succeeds in one environment must not silently inherit validity in another.

## 12. Engineering implications and MVP validation

The initial MVP should use existing models, a small registry, a structured graph representation and deterministic validators where possible. No specialized model training or autonomous modification of production code is required.

| Stage | Deliverable | Evaluation |
|---|---|---|
| 1 | CoT and imitation-leap interfaces | Valid candidate rate and complementarity |
| 2 | Residual localization and granularity relay | Repair success and cost against same-level repair |
| 3 | Reversible path packaging | Reuse, expansion and dependency regression |
| 4 | Heterogeneous solver integration | Hybrid method validity and transfer |
| 5 | Optional specialized model | Held-out performance versus general-model baseline |

### 12.1 Testable hypotheses

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H1 | CoT plus imitation-leap improves proposal success under matched budgets | No reproducible gain over the strongest single-unit baseline |
| H2 | LLM-first plus IFL improves validated success or repair efficiency | No improvement over direct generation or conventional search |
| H3 | Adaptive granularity relay improves repair on structurally heterogeneous failures | Equal or worse repair outcomes after accounting for relay cost |
| H4 | Path packaging improves cumulative reuse efficiency | Packaging and maintenance costs erase reuse gains or increase unacceptable failures |
| H5 | Open heterogeneous units improve performance on suitable mixed-mechanism tasks | No advantage over the best homogeneous or conventional hybrid baseline |
| H6 | Execution-grounded path training improves specialized proposal quality | No held-out improvement at matched inference resources |

Use fixed task splits, held-out problem families, repeated trials, matched token/tool/time budgets and explicit validator versions. Report success, constraint violations, localization accuracy where ground truth exists, cost, reuse, transfer and uncertainty. Include failed runs and ablations. Predefine thresholds and sample sizes before claiming confirmation.

### 12.2 Example labs

The companion labs will cover CoT–imitation collaboration, LLM-first IFL, cross-granularity repair, recursive packaging and heterogeneous method evolution. Begin with the smallest tasks that expose the mechanism under test. EX-003 and EX-004 are priority experiments because they directly examine the proposed growth mechanisms.

## 13. Scientific boundaries and open residuals

The proposal leaves several substantive questions unresolved:

- How can a servo learn when to change granularity without spending more than the repair is worth?
- Which constraints and residuals survive abstraction, and which require explicit reconstruction?
- How can validators detect failures introduced by method packaging or transfer?
- When does functional specialization justify a separate model rather than a shared LLM?
- How can method-library growth avoid redundancy, stale evidence and recursive error propagation?
- What evidence distinguishes genuine method transfer from memorization or benchmark contamination?

### 13.1 Evolutionary reproducibility and consciousness

Natural evolution motivates research into the mechanisms underlying biological intelligence and consciousness-related functions. It does not establish that digital systems can reproduce subjective experience. Functional reproduction, phenomenal experience and personal identity continuity are distinct questions.

An open method ecology may provide a framework for investigating self-modeling, metacognition and learning about one's own methods. These are candidate functional research targets, not sufficient criteria for consciousness. Biological substrate requirements and the possibility of non-biological subjective experience remain unresolved.

This exploratory connection belongs in EXT-006 and a cross-reference to SCI-CON. It is deliberately outside the current MVP and is not required for the validity of the method-learning architecture.

## 14. Relay invitation and conclusion

RP-004 extends DGML-IFL from a method-learning loop toward an architecture for the growth of method intelligence itself. CoT offers an existing behavioral anchor for implicit path learning; specialized proposal units provide an engineering direction; Granularity Relay and recursive Path–Node Evolution provide candidate growth mechanisms; an open ecology removes unnecessary restrictions on the origins of future methods.

The intended research progression is:

```text
Calling Path Learning
    -> Granularity / Perspective / Mechanism Relay
    -> Iterative Falsification and Localization
    -> Recursive Path–Node Evolution
    -> Open Method Ecology
    -> New Calling Path Learning
```

This is a research loop, not a mandatory execution order. Contributors are invited to implement minimal contracts, challenge the hypotheses, publish counterexamples and improve the evidence base. Negative results should be preserved as first-class relay material.

We can learn intelligence structures from the brain without requiring future intelligence to grow only in the ways the brain has grown.

## Companion documents

The following are planned companion files within this Relay Piece; links become operational as the files are generated.

| Group | Documents |
|---|---|
| Extensions | [EXT-001 CoT](extensions/EXT-001-CoT-as-Implicit-Method-and-Calling-Path-Learning.md), [EXT-002 Specialized LLMs](extensions/EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md), [EXT-003 Relay](extensions/EXT-003-Granularity-Perspective-and-Mechanism-Relay.md), [EXT-004 Path–Node](extensions/EXT-004-Recursive-Path-Node-Evolution.md), [EXT-005 Open evolution](extensions/EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md), [EXT-006 Consciousness](extensions/EXT-006-Evolutionary-Reproducibility-and-Artificial-Consciousness.md) |
| Specifications | [SPEC-001](specs/SPEC-001-Calling-Path-Generation-Contract.md), [SPEC-002](specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md), [SPEC-003](specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md), [SPEC-004](specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md) |
| Examples | [EX-001](examples/EX-001-CoT-and-Imitation-Leap-Collaboration-Lab.md), [EX-002](examples/EX-002-LLM-First-and-IFL-Following-Lab.md), [EX-003](examples/EX-003-Cross-Granularity-Method-Repair-Lab.md), [EX-004](examples/EX-004-Path-to-Node-Recursive-Growth-Lab.md), [EX-005](examples/EX-005-Non-Brain-and-Hybrid-Method-Evolution-Lab.md) |
| Research | [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable hypotheses](research/TESTABLE-HYPOTHESES.md), [Open residuals](research/OPEN-RESIDUALS-AND-RELAY.md), [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |

Related internal research directions include MET, IBMT, CDE, AQSI, MES-SI, Multi-Plane Organizational Intelligence, CEVI, SCI-CON, SIF and UIERU. These are conceptual relay relationships, not independent empirical confirmation.

## References and related work

1. Wei, J., et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*. https://arxiv.org/abs/2201.11903
2. Zelikman, E., et al. (2022). *STaR: Bootstrapping Reasoning With Reasoning*. https://arxiv.org/abs/2203.14465
3. Zelikman, E., et al. (2024). *Quiet-STaR: Language Models Can Teach Themselves to Think Before Speaking*. https://arxiv.org/abs/2403.09629
4. Yao, S., et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models*. https://arxiv.org/abs/2305.10601
5. DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning*. https://arxiv.org/abs/2501.12948
6. Turpin, M., et al. (2023). *Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting*. https://arxiv.org/abs/2305.04388
7. Ellis, K., et al. (2021). *DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning*. https://arxiv.org/abs/2006.08381
8. Sutton, R. S., Precup, D., & Singh, S. (1999). *Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning*. https://doi.org/10.1016/S0004-3702(99)00052-1

These references establish relevant precedents and research context. They do not validate the combined RP-004 architecture. Bibliographic verification and a broader related-work review remain release-preparation tasks.
