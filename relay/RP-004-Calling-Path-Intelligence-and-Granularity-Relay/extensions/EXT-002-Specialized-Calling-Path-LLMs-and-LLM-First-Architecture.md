# EXT-002 — Specialized Calling Path LLMs and LLM-First Architecture

*From Implicit Organizational Intelligence to Evidence-Governed Method Generation*

**Parent:** DGML-IFL / RP-004  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Research proposal and candidate architecture; not an experimentally validated implementation.

## Abstract

Large language models (LLMs) provide more than knowledge retrieval and linguistic generation. Their reasoning capabilities suggest that they can also learn implicit patterns of method organization and generate candidate sequences of operations. This extension investigates whether such capabilities can be functionally separated, progressively specialized, and integrated into Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL). We propose an LLM-first architecture in which a general or specialized Calling Path LLM generates candidate method graphs, while Structural Intelligence (SI) supplies explicit resource contracts, execution, validation, localization, and persistent method accumulation. Functional separation precedes model separation: a single existing LLM may initially implement multiple proposal units. Independently trained models become an optional later optimization. The central hypothesis is that an evidence-governed feedback loop can improve both explicit method libraries and implicit method-generation capabilities without requiring either to replace the other.

## 1. Motivation: Why the LLM Leads

DGML-IFL faces a bootstrap problem. A mature method library would make method generation easier, but such a library must itself be built through discovery and validation. Requiring all intelligence units to exist before beginning method learning would postpone the very process intended to produce them.

An existing LLM offers three complementary initial resources:

- implicit knowledge of domains and operations;
- implicit knowledge of established methods;
- implicit organizational patterns for selecting, ordering, combining, and revising operations.

The third resource is particularly relevant. A model can propose a method even when the system has no explicit representation of that method. Its proposal is not necessarily correct, executable, novel, or faithful to its internal computation. Nevertheless, it can provide a useful search starting point.

LLM-first therefore means **first proposal opportunity**, not first authority, exclusive control, or mandatory invocation for every task. A verified cached method or a deterministic solver may be preferable when its applicability is already established.

## 2. Calling Path Intelligence as a Specialization Target

A method may be represented, within the scope of this research, as a constrained calling graph:

```text
Method = (Nodes, Edges, Contracts, Context, Control, Evidence, Residuals)
```

Nodes identify operations or callable resources. Edges encode data dependencies, control transitions, or conditional invocation. Contracts describe required inputs, outputs, preconditions, effects, and failure conditions. Context specifies the perspective, granularity, objective, and resource budget. Control includes branching, stopping, and recovery policies.

This representation is an engineering abstraction, not a claim that all methods reduce losslessly to finite graphs. Stateful, stochastic, concurrent, and continuously evolving methods may require additional semantics.

A Calling Path LLM is a proposed specialization whose primary output is an organization of operations rather than merely a final answer. It should learn which resources to call, how to connect them, when to change direction, and how to expose uncertainty. Its generated graph is a candidate artifact, not an authoritative record of hidden neural computation.

The distinction between path generation and path execution permits a model to organize capabilities it does not itself implement. A planner can propose a numerical solver, a database query, or an external verification step without simulating those operations in language.

## 3. Functional Independence Before Model Independence

A Brain Unit (BU) denotes a functional responsibility. It need not correspond to a separate neural network, process, or hardware device.

| Stage | Implementation | Research objective |
|---|---|---|
| A | One LLM with separate prompts and contracts | Establish functional separation |
| B | Shared LLM with retrieval and persistent method memory | Improve grounding and reuse |
| C | Specialized adapters or fine-tuned models | Improve proposal quality or efficiency |
| D | Independently trained Calling Path model | Test whether specialization offers additional value |

These stages are options rather than a mandatory progression. Model separation is justified only when measured benefits outweigh training, maintenance, latency, and coordination costs.

A single model serving several units may produce correlated errors. Multiple independently trained models may also share training biases. Neither arrangement guarantees independent evidence. External execution and independent checks remain important.

## 4. The Method Proposal Unit Family

The proposal function introduced in earlier DGML-IFL relay pieces can evolve into a family of sibling units:

| Unit | Primary contribution | Typical trigger |
|---|---|---|
| CoT / Path Elaboration | Expand a candidate into an ordered or conditional path | A promising direction exists |
| Imitation-Leap | Transfer a method pattern from another context | Current search is stalled |
| Retrieval | Find validated methods or slices | Similar task or residual exists |
| Composition | Connect compatible methods and operators | No single method covers the task |
| Deterministic Proposal | Construct candidates using formal rules or search | A structured problem admits explicit generation |

These roles are neither mutually exclusive nor fixed. A unit may invoke another, provided that the orchestration layer enforces budgets, termination, and provenance. A proposal family may include non-LLM units from the beginning.

For example, path elaboration may expose a residual; imitation-leap may propose a different representation; retrieval may identify a validated operator; and path elaboration may then assemble a revised graph. The resulting method must still pass validation.

## 5. LLM-First and SI-Following Architecture

![LLM-first architecture and method proposal family](../figures/Fig-002-LLM-First-and-Method-Proposal-Unit-Family.png)

```text
Problem / Residual / Context
          |
          v
Question-Servo + Resource Registry
          |
          v
Method Proposal Family (LLM-first when appropriate)
          |
          v
Candidate Calling Graphs
          |
          v
Contract Check -> Controlled Execution -> Independent Validation
          |                                  |
          |                                  v
          |                           Evidence / Residual
          |                                  |
          +<------ IFL / Local Repair <-------+
                                             |
                                             v
                                   Versioned Method Library
                                             |
                         Retrieval / Evaluation / Training Data
                                             |
                                             +--> Proposal Family
```

SI-following does not mean SI is passive. SI can constrain proposals before execution, select resources, reject invalid calls, initiate new questions, and directly solve well-structured subproblems. The diagram describes a default exploratory cycle, not a rigid pipeline.

The orchestration layer should distinguish proposal, authorization, execution, and validation. A model-generated call does not grant access to a resource. Execution requires a valid contract and appropriate permissions; consequential or irreversible operations require additional controls.

## 6. Candidate Calling Path Contract

The following illustrative record complements [SPEC-001](../specs/SPEC-001-Calling-Path-Generation-Contract.md). It is not a finalized wire schema.

```yaml
proposal_id: CP-001
problem_ref: task-001
objective: satisfy task constraints within budget
perspective: feasibility-first
granularity: method
resources:
  - id: solver.exact
    version: '1.0'
  - id: verifier.constraints
    version: '1.0'
steps:
  - id: solve
    call: solver.exact
    input_ref: task-001
  - id: verify
    call: verifier.constraints
    input_ref: solve.output
edges:
  - from: solve
    to: verify
    when: solve.status == success
assumptions:
  - input conforms to registered solver domain
failure_routes:
  - when: solve.status == unsupported
    action: request_alternative_proposal
  - when: verify.status == failed
    action: localize_constraint_violation
budget:
  max_calls: 8
  max_revisions: 3
confidence:
  status: uncalibrated
known_residuals:
  - solver applicability has not yet been checked
validation_status: proposed
```

Pre-confidence is a search-prior signal, not verified correctness. Numerical confidence should not be treated as a probability unless calibrated against relevant held-out tasks. Unknown resources, incompatible types, unsatisfied preconditions, unbounded cycles, and unauthorized effects should cause rejection or controlled repair before execution.

## 7. Feedback: From Execution to Method Learning

The key distinction between an isolated reasoning call and a growing method-learning system is persistent, attributable feedback.

A failed execution should produce a structured residual rather than simply another prompt requesting a better answer. A residual can identify a missing resource, invalid assumption, wrong edge, inappropriate granularity, incorrect operation, or insufficient validation. Localization may remain uncertain; competing explanations should be retained rather than forcing a single cause.

A successful execution should produce evidence tied to the actual inputs, resource versions, tests, and applicability boundary. Success on one instance does not establish general validity.

The feedback loop has two distinct channels:

1. **Explicit structural learning:** update the method library, resource registry, failure patterns, and reusable slices without changing model weights.
2. **Implicit model learning:** optionally use curated proposal and outcome records for fine-tuning, preference learning, distillation, or other training procedures.

The first channel can operate immediately. The second requires sufficient data, appropriate permissions, quality controls, and independent evaluation. No automatic weight update is implied by ordinary LLM use.

## 8. Learning Data and Evidence Governance

A useful training record should preserve the problem context, proposed graph, actual execution trace, verifier result, localized residual, repair delta, and provenance. Failed proposals are valuable when their failure conditions are known. They should not be silently relabeled as successful reasoning.

Candidate data should be separated into proposed, partially validated, validated-within-boundary, contradicted, and superseded states. Training selection should preserve negative examples and uncertainty while excluding sensitive or unauthorized material.

Train/test separation should operate at the problem-family level where possible, not merely at the individual trace level. Near-duplicate methods and tasks can otherwise inflate measured generalization. Model-generated rationales should not substitute for independently observed outcomes.

A specialized model may be trained to optimize graph validity, executable proposal rate, task success, repairability, and resource cost. These objectives may conflict. A short path is not necessarily a good path, and a correct final answer does not necessarily establish a correct method.

## 9. Dynamic Division of Labor

As the library grows, the allocation of work can change:

- Early stage: broad LLM exploration supplies candidate methods; SI builds explicit evidence and contracts.
- Growth stage: retrieval and composition reuse validated methods; LLMs propose deltas and address residuals.
- Mature stage: stable deterministic or hybrid methods handle routine tasks; generative units concentrate on unfamiliar or difficult cases.

This is a candidate trajectory, not an inevitable evolution. Routing should be based on observed applicability, cost, reliability, and novelty. A low-cost deterministic probe may precede LLM exploration. A specialized model may be bypassed when a general model or formal solver performs better.

Granularity Relay provides another allocation mechanism: a failed method can be decomposed into smaller slices or abstracted into a broader method family. A specialized Calling Path LLM should be able to request such transformations rather than repeatedly regenerate the same path. See [EXT-003](EXT-003-Granularity-Perspective-and-Mechanism-Relay.md).

## 10. Bottom-Up Example: Constrained Scheduling

Consider a small scheduling task with jobs, precedence constraints, and a limited number of machines. The objective is to minimize makespan while satisfying all constraints.

An LLM proposes a topological ordering followed by greedy assignment. A deterministic verifier detects that a proposed assignment violates a machine-availability constraint. IFL localizes the residual to the assignment operation rather than rejecting the entire ordering strategy.

The proposal family may then retrieve a resource-aware list scheduler, replace the assignment slice, and retain the validated precedence handling. If the revised method succeeds, the system records the applicable problem class, constraints, test instances, and remaining optimality gap. A feasible schedule is not necessarily optimal; for small instances an exact solver can provide a reference optimum.

After repeated validation, the revised scheduling path may be packaged as a callable method unit with an expansion interface. Future proposals can invoke it as one node, while failures can trigger inspection of its internal graph.

This is an illustrative experiment design, not a reported result. It demonstrates how LLM-first generation, non-brain algorithms, localization, and recursive method accumulation can cooperate.

## 11. MVP and Comparative Evaluation

The initial MVP requires one existing LLM, a small typed resource registry, a graph checker, deterministic execution tools, an independent verifier, and a versioned method store. It does not require new model training.

| Arm | Configuration |
|---|---|
| A | General LLM direct answer |
| B | General LLM with structured path proposal and execution |
| C | B plus IFL repair and persistent method retrieval |
| D | C plus specialized path-generation model, when available |
| E | Deterministic or established domain solver baseline |

Use identical task sets and comparable resource budgets, including model tokens, tool calls, elapsed time, and training cost where relevant. Report both equal-budget comparisons and quality-cost tradeoffs. Evaluate on familiar and held-out problem families. Repeat stochastic runs and report uncertainty.

Primary metrics include valid graph rate, independently verified task success, localization accuracy where ground truth exists, repair success, constraint violations, method reuse, and total cost per verified solution. Longitudinal evaluation should measure whether accumulated methods improve later tasks without increasing silent error propagation.

## 12. Testable Hypotheses and Falsification

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| H1 | Structured proposal contracts improve executable method generation | No improvement over direct generation at comparable cost |
| H2 | Localized feedback improves repair efficiency | Full regeneration consistently performs as well or better |
| H3 | Persistent validated methods improve later task performance | Reuse yields no benefit or increases failures on held-out tasks |
| H4 | Specialization improves path generation in a defined domain | General models match or exceed it after accounting for total cost |
| H5 | Cross-mechanism proposal families improve coverage | Additional units contribute only redundant candidates or excessive overhead |

Negative results should narrow the applicability boundary rather than be discarded. The architecture may be useful in some domains and unnecessary in others.

## 13. Related Work and Research Delta

Chain-of-thought prompting demonstrates that intermediate reasoning expressions can improve performance on certain tasks. STaR explores iterative rationale generation and training. Quiet-STaR studies learning to generate internal textual thoughts to improve prediction. Tree of Thoughts explores branching and evaluation of candidate reasoning states. Toolformer investigates learning tool use. DeepSeek-R1 investigates reinforcement learning for reasoning capabilities.

These works provide precedents for reasoning specialization, path exploration, feedback-driven training, and tool invocation. They do not by themselves establish the DGML-IFL architecture or the superiority of a separate Calling Path LLM. Nor is specialized planning or tool orchestration claimed as an invention of this extension.

The proposed research delta is the integration of explicit calling contracts, a heterogeneous proposal family, residual localization, persistent method accumulation, cross-granularity relay, and optional model specialization into a single growing method-learning framework. Its value must be demonstrated against existing planning, program synthesis, agent orchestration, and learning baselines.

## 14. Open Residuals and Relay Invitation

Important unresolved questions include the optimal boundary between planner and executor, the cost of maintaining a growing resource registry, transfer of learned paths across incompatible contexts, reliable localization under multiple interacting failures, and the degree to which specialized models generalize beyond their training domains.

Contributors are invited to implement small contract-driven proposal units, publish reproducible negative and positive results, compare alternative routing policies, and investigate when explicit method learning is preferable to weight-based learning. The goal is not to prescribe a single model architecture but to establish a testable environment in which alternative architectures can compete and cooperate.

**LLM-first is a bootstrap and exploration strategy. SI-following is an evidence-governed organizational and learning strategy. Their joint evolution is the research object.**

## References

The following bibliographic pointers are provided for release-stage verification; this extension does not report a systematic literature review.

1. Wei et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*. https://arxiv.org/abs/2201.11903
2. Zelikman et al. (2022). *STaR: Bootstrapping Reasoning With Reasoning*. https://arxiv.org/abs/2203.14465
3. Zelikman et al. (2024). *Quiet-STaR: Language Models Can Teach Themselves to Think Before Speaking*. https://arxiv.org/abs/2403.09629
4. Yao et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models*. https://arxiv.org/abs/2305.10601
5. Schick et al. (2023). *Toolformer: Language Models Can Teach Themselves to Use Tools*. https://arxiv.org/abs/2302.04761
6. DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning*. https://arxiv.org/abs/2501.12948

## Companion Documents

- [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md)
- [EXT-001 — CoT and Calling Path Learning](EXT-001-CoT-as-Implicit-Method-and-Calling-Path-Learning.md)
- [EXT-004 — Recursive Path–Node Evolution](EXT-004-Recursive-Path-Node-Evolution.md)
- [SPEC-002 — Method Proposal Unit Family Interface](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md)
- [EX-002 — LLM-First and IFL-Following Lab](../examples/EX-002-LLM-First-and-IFL-Following-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Companion links and the figure refer to the planned RP-004 repository structure; some targets may not yet exist during incremental drafting.
