# EXT-001 — CoT as Implicit Method and Calling Path Learning

**Parent:** DGML-IFL / RP-004 — Calling Path Intelligence, Granularity Relay, and Open Method Evolution  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-27  
**Status:** Research extension; proposed architecture and testable hypotheses  
**License:** Apache-2.0

## Abstract

Chain-of-thought (CoT) reasoning provides an existing research anchor for method learning. Rather than treating a language model solely as a repository of knowledge or a generator of answers, DGML-IFL examines its ability to generate, adapt, and organize sequences of problem-solving operations. A CoT can express a candidate Calling Path, and learning to generate useful paths can constitute implicit method learning. This interpretation does not imply that a verbal rationale faithfully exposes neural computation, that every successful rationale is a reusable method, or that CoT alone implements the DGML-IFL learning cycle. This extension distinguishes these levels, connects established reasoning research to explicit structural method learning, and proposes a contract-based CoT unit that can cooperate with imitation-leap, retrieval, composition, execution, and iterative falsification and localization (IFL).

## 1. Research motivation: learning paths, not only nodes

An intelligence resource may know how to perform a local operation without knowing when to invoke it, what should precede it, or how its result should constrain subsequent operations. Method intelligence concerns these organizational decisions.

Consider a library containing search, estimation, simulation, optimization, and verification operators. Adding another operator increases functional capacity. Learning a new arrangement of existing operators can increase problem-solving capacity even without adding an operator.

The central observation is therefore:

> A system can learn not only intelligence resources but also how to organize intelligence resources into effective problem-solving paths.

CoT research makes this distinction experimentally approachable. Language models can generate intermediate reasoning steps, and training or prompting can improve their ability to do so. DGML-IFL interprets this as evidence for a form of implicit organizational method intelligence, while leaving the precise learned mechanism open to investigation.

## 2. Three distinct meanings of Calling Path

| Level | Meaning | Observability |
|---|---|---|
| Expressed path | A verbal or symbolic sequence of proposed reasoning steps | Observable in an emitted artifact |
| Operational path | Actual calls, state transitions, tool results, and control decisions | Observable through execution instrumentation |
| Internal computational path | Neural activations and computations that produce model behavior | Only partially accessible through interpretability methods |

These levels must not be conflated. A CoT may describe a plausible operational path without actually executing it. It may also omit decisive factors or rationalize an answer after the fact. An execution trace establishes what an instrumented system did, but not necessarily why a neural model selected those actions.

DGML-IFL uses expressed paths as **candidate method artifacts**, not privileged access to private neural computation. Operational evidence is collected separately. A model need not expose hidden reasoning for the architecture to work: concise plans, structured calls, assumptions, and observable results are sufficient.

## 3. Methods as constrained Calling Graphs

A useful structural approximation is:

`Method ≈ Constrained Calling Graph`

Define a candidate method as `M = (V, E, C, B, T)`, where:

- `V` contains typed operations or intelligence units;
- `E` specifies dependencies and possible transitions;
- `C` contains preconditions, invariants, and resource constraints;
- `B` defines applicability boundaries and input/output bindings;
- `T` defines termination, failure, and escalation conditions.

A Calling Path is a particular traversal or execution instance within such a graph. A linear CoT can express one traversal; a method may additionally require branching, loops, parallel calls, rollback, and state-dependent selection.

The graph is an engineering representation, not a claim that all cognition is literally graph execution. Some methods are better implemented as continuous dynamics, numerical solvers, or opaque learned operators. Their callable interfaces may still participate in a graph.

Two paths with identical nodes can constitute different methods when their ordering, conditions, resource allocation, or failure policies differ. Conversely, different paths may be functionally equivalent under a specified perspective and applicability boundary.

## 4. Four levels of method learning

| Level | Learning target | Example |
|---|---|---|
| L1 — Node | A local operation or resource | Learn a numerical approximation |
| L2 — Edge | A useful dependency or transition | Invoke verification after estimation |
| L3 — Path | A reusable organization of operations | Estimate, bound, refine, verify |
| L4 — Path generation | A policy for constructing or adapting paths | Select a new sequence in response to a residual |

These levels are not a mandatory developmental ladder. A model may learn several jointly, and a successful output does not identify which level caused the improvement.

CoT prompting may elicit previously learned capabilities without changing parameters. Training on reasoning trajectories may modify the policy that generates paths. External accumulation of validated paths changes a structural method library without requiring parameter updates. These are complementary but distinct forms of adaptation.

The stronger claim that a model has learned a transferable method requires evidence on new instances, changed constraints, and held-out problem families, not merely reproduction of a familiar explanation.

## 5. Existing research and the DGML-IFL delta

| Research | Relevant contribution | Boundary of the analogy |
|---|---|---|
| Chain-of-Thought Prompting (Wei et al., 2022) | Intermediate reasoning demonstrations can improve performance on certain tasks | Prompting is not persistent learning |
| STaR (Zelikman et al., 2022) | Iterative generation and training on successful rationales, including answer-conditioned rationalization | Correct answers do not certify every intermediate step |
| Tree of Thoughts (Yao et al., 2023) | Search over alternative reasoning states | Search does not itself guarantee persistent method accumulation |
| Quiet-STaR (Zelikman et al., 2024) | Learning to generate intermediate thoughts useful for future token prediction | Token prediction is not equivalent to an executable method contract |
| DeepSeek-R1 (Guo et al., 2025) | Reinforcement learning and distillation for reasoning capabilities | Reasoning improvement does not establish a general explicit method library |
| Faithfulness studies (Turpin et al., 2023) | Demonstrate that verbal explanations can omit influential factors | Requires independent verification rather than rejection of all reasoning artifacts |

DGML-IFL does not claim to originate CoT, reasoning search, hierarchical planning, or learning from successful trajectories. Its proposed research delta is their integration into an open, persistent, residual-aware structural learning cycle:

1. Generate candidate Calling Graphs using learned intelligence.
2. Bind proposed operations to actual callable resources.
3. Execute and collect independent evidence.
4. Localize failures and preserve unresolved residuals.
5. Revise the path, its constraints, or its granularity.
6. Accumulate validated method artifacts and reuse them across tasks.
7. Optionally use accumulated evidence to improve a learned path generator.

The integration and its incremental value remain to be tested.

## 6. CoT as a sibling Method Proposal Unit

The original proposal Brain Unit need not remain monolithic. A family of proposal units can expose different comparative advantages.

| Unit | Primary responsibility |
|---|---|
| CoT / Calling Path Unit | Elaborate a candidate sequence or graph |
| Imitation-Leap Unit | Transfer a structural method from another domain or perspective |
| Retrieval Unit | Locate previously validated methods and relevant slices |
| Composition Unit | Combine methods under compatibility constraints |
| Non-Brain proposal operators | Generate candidates through symbolic search, optimization, or other algorithms |

These are functional roles, not mandatory separate models. Initially, one LLM can implement several roles through different contracts. Later, a dedicated model or deterministic operator can replace a role if evidence justifies the change.

A useful interaction is `CoT → Residual → Imitation-Leap → CoT → Execution → IFL`. The reverse interaction is equally possible: a retrieved method may seed CoT, or a CoT failure may trigger symbolic search. The architecture should not impose a universal fixed order.

## 7. LLM-first exploration and SI-following governance

An LLM offers broad implicit knowledge, methods, and path-generation capabilities. It can provide a low-cost initial candidate rather than requiring an explicit method library to be complete before operation begins.

SI contributes typed resources, explicit state, constraints, independent verification, localization, and persistent accumulation. The division is complementary rather than exclusive: an LLM may assist verification, and deterministic methods may propose the initial candidate.

```text
Problem + context + residual
        |
        v
LLM / proposal unit family
        |
        v
Candidate Calling Graph + assumptions
        |
        v
Contract checking -> execution -> evidence
        |                         |
        |                         v
        +<---- revision <---- IFL / localization
                                  |
                                  v
                       Validated method library
                                  |
                                  +--> retrieval / future proposals
```

LLM-first is a default exploration policy, not a requirement to call an LLM when a known reliable method already solves the task more cheaply.

## 8. Minimal Calling Path artifact

The following illustrative YAML is a candidate artifact, not the normative schema of SPEC-001.

```yaml
method_id: estimate-refine-verify
status: proposed
problem_type: bounded-numerical-estimation
assumptions:
  - objective is evaluable
  - refinement budget is finite
nodes:
  - id: estimate
    operation: coarse_estimator
  - id: refine
    operation: local_refinement
  - id: verify
    operation: independent_error_check
edges:
  - from: estimate
    to: refine
  - from: refine
    to: verify
termination:
  success: error_within_tolerance
  failure: budget_exhausted_or_invalid_state
residuals:
  - applicability_to_discontinuous_objectives_unknown
evidence: []
```

The artifact must be checked against registered operations and their contracts before execution. An empty evidence list is intentional: a proposed path is not a validated method. Any confidence estimate emitted by the proposer is provisional and should be calibrated against observed outcomes.

## 9. Bottom-up example: repairing a search method

Suppose a task is to locate the first occurrence of a target in a sorted array containing duplicates. A proposal unit suggests ordinary binary search, returning immediately upon equality.

The method finds a matching element but fails the first-occurrence requirement. For input `[1, 2, 2, 2, 4]` and target `2`, returning index `2` is incorrect because index `1` is the required result (zero-based indexing).

IFL localizes the failure to the equality branch rather than the entire search method. A revised path records the candidate index and continues searching the left interval. An independent oracle can compare the result with a linear scan.

The resulting method slice is not merely a new answer. It is a conditional control-flow modification with a known applicability boundary: sorted input, compatible comparison semantics, and an explicit absent-target policy.

After validation on empty arrays, absent targets, duplicate runs, and boundary cases, the path may become a reusable method unit. This is a small illustration of Path-to-Node growth. No experiment is claimed to have been executed here.

## 10. Granularity Relay and path repair

A failed CoT need not be regenerated wholesale. Depending on the residual, the system may:

- descend to an individual operation, edge, parameter, or precondition;
- ascend to a method family or problem abstraction;
- change perspective to expose a hidden constraint;
- change mechanism, for example from language-based search to exact optimization;
- return to the original task with a revised candidate.

Granularity changes must preserve traceability to the original task. A repair that solves an abstracted problem but drops a critical original constraint is not a successful relay.

Once a path is repeatedly validated within a declared boundary, packaging it as a callable node can reduce future search complexity. Expansion must remain available when a new residual invalidates the package assumptions. See EXT-003 and EXT-004 for the proposed relay and recursive growth mechanisms.

## 11. Specialized Calling Path LLMs

A specialized path generator could learn from problem representations, available resource contracts, candidate graphs, execution outcomes, and localized failures. Its output would be a proposed method graph rather than necessarily a final answer.

Three incremental implementation stages are proposed:

1. **Contract specialization:** use an existing LLM with structured path-generation outputs.
2. **Structural specialization:** add retrieval of validated methods, negative examples, and IFL feedback.
3. **Model specialization:** investigate fine-tuning or distillation after sufficient quality-controlled data have accumulated.

Training objectives may include graph validity, execution success, constraint satisfaction, resource cost, and transfer performance. A model should not be rewarded merely for producing long or persuasive rationales. Failure trajectories are valuable when paired with trustworthy localization and correction labels.

Dedicated reasoning models already exist. A domain-general model specifically optimized for the proposed DGML-IFL contract is an engineering hypothesis, not an established capability or a claim of historical priority.

## 12. Testable hypotheses and evaluation

| ID | Hypothesis | Evaluation |
|---|---|---|
| H1 | Structured path proposals improve executability relative to free-form rationales | Contract pass rate and execution success |
| H2 | CoT and imitation-leap units provide complementary candidates | Compare each alone and their combination under equal budgets |
| H3 | Localized path repair outperforms whole-path regeneration on localized failures | Repair success, calls, latency, and cost |
| H4 | Validated path retrieval improves transfer to new instances | Held-out problem-family success and constraint retention |
| H5 | Path-generator specialization improves method generation beyond a general model | Controlled comparison with matched resources and task splits |

Use the same underlying model where possible to isolate architectural effects. Record token budgets, tool calls, wall-clock time, failed attempts, and verifier cost. Include direct-answer, CoT-only, retrieval-only, and whole-path retry baselines. Separate development examples from held-out evaluation; avoid leakage through the method library.

Ablations should remove localization, granularity relay, and persistent retrieval individually. Report negative results and uncertainty. A null or negative result is a legitimate research outcome and a source of further localization.

## 13. Open residuals and scientific boundaries

- How much of useful path generation reflects transferable method learning rather than memorization or task-specific heuristics?
- Which operational abstractions preserve enough information for reliable repair?
- When does explicit graph generation cost more than it saves?
- How can a verifier detect a plausible but causally incorrect rationale?
- How should method libraries prevent erroneous paths from becoming trusted reusable nodes?
- When is a specialized model preferable to a shared LLM with retrieval and contracts?

The extension does not infer consciousness, subjective experience, or faithful internal reasoning from CoT behavior. It also does not claim that all methods can be fully expressed in language or that successful path generation proves general intelligence.

## 14. Relay invitation and conclusion

CoT offers a practical starting point for studying implicit method and Calling Path learning. DGML-IFL proposes to complement this learned capability with explicit contracts, execution evidence, localized repair, cross-granularity relay, and persistent method accumulation.

> Learning an operation increases what a system can do. Learning how to organize operations increases the methods by which it can act. Learning how to generate and revise those organizations opens a further dimension of method intelligence.

The next research step is not to build every specialized unit at once, but to test a small proposal–execution–IFL loop and measure whether validated path accumulation produces transferable gains.

## Related RP-004 artifacts

- [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md)
- [EXT-002 — Specialized Calling Path LLMs](EXT-002-Specialized-Calling-Path-LLMs-and-LLM-First-Architecture.md)
- [EXT-003 — Granularity, Perspective, and Mechanism Relay](EXT-003-Granularity-Perspective-and-Mechanism-Relay.md)
- [EXT-004 — Recursive Path–Node Evolution](EXT-004-Recursive-Path-Node-Evolution.md)
- [SPEC-001 — Calling Path Generation Contract](../specs/SPEC-001-Calling-Path-Generation-Contract.md)
- [SPEC-002 — Method Proposal Unit Family Interface](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md)
- [EX-001 — CoT and Imitation-Leap Collaboration Lab](../examples/EX-001-CoT-and-Imitation-Leap-Collaboration-Lab.md)
- [EX-002 — LLM-First and IFL-Following Lab](../examples/EX-002-LLM-First-and-IFL-Following-Lab.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Companion links refer to the planned RP-004 repository layout and may remain unresolved until those artifacts are generated.

## References

1. Wei, J., et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*. https://arxiv.org/abs/2201.11903
2. Zelikman, E., et al. (2022). *STaR: Bootstrapping Reasoning With Reasoning*. https://arxiv.org/abs/2203.14465
3. Yao, S., et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models*. https://arxiv.org/abs/2305.10601
4. Zelikman, E., et al. (2024). *Quiet-STaR: Language Models Can Teach Themselves to Think Before Speaking*. https://arxiv.org/abs/2403.09629
5. Guo, D., et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning*. https://arxiv.org/abs/2501.12948
6. Turpin, M., et al. (2023). *Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting*. https://arxiv.org/abs/2305.04388

References are selected research anchors, not an exhaustive literature review. Bibliographic metadata and links should be checked before release.
