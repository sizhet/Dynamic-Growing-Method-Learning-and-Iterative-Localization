# EXT-004 — Recursive Path–Node Evolution

## From Validated Calling Paths to Growing Intelligence Units

**Parent program:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Relay Piece:** RP-004 — Calling Path Intelligence, Granularity Relay, and Open Method Evolution  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-27  
**Version:** v0.1.0  
**License:** Apache-2.0  
**Status:** Research proposal and candidate engineering design; empirical validation pending.

## Abstract

Method learning may accumulate not only better methods but also new units from which subsequent methods can be constructed. A validated Calling Path can become a callable Method Node at a coarser granularity, while its internal structure remains available for inspection, falsification, localization, and revision. The resulting node can participate in new Calling Paths, establishing a recursive growth mechanism. This extension proposes an evidence-governed Path-to-Node and Node-to-Path lifecycle, distinguishes structural packaging from semantic generalization and runtime optimization, and examines how heterogeneous Brain-Inspired, LLM-native, and Non-Brain methods can participate in this lifecycle. It specifies candidate admission conditions, dependency-aware invalidation, residual preservation, and a small reproducible scheduling example. The central hypothesis is that reversible structural accumulation can improve method discovery and reuse under bounded resources without sacrificing accountability. This is a testable hypothesis, not a demonstrated universal law.

**Keywords:** Calling Path, Method Node, Granularity Relay, method learning, structural accumulation, IFL, CDE, hierarchical abstraction, method reuse.

## 1. Motivation: Learning the Units of Future Learning

A conventional method library stores procedures. A growing method ecology should additionally learn which procedures deserve to become new callable units, which units should be decomposed, and which abstractions should be retired.

DGML-IFL treats method discovery as a cycle of proposal, execution, validation, falsification, localization, and revision. RP-004 adds a question: can the representational vocabulary of this cycle itself evolve?

A sequence of successful operations may initially be represented as a Calling Path. Once its applicability boundary and observable behavior are sufficiently characterized, it may be represented as a single node in a larger graph. The node is not necessarily atomic in implementation. Its atomicity is relative to the caller's perspective and granularity.

> Today's Calling Path may become tomorrow's Intelligence Unit. Tomorrow's Intelligence Units may generate new Calling Paths.

The growth mechanism is therefore not simply the addition of more procedures. It is the creation of new organizational levels and reusable interfaces.

## 2. Structural Model

Represent a candidate method as a constrained directed graph:

```text
M = (G, I, O, C, A, E, R, V)
G = (N, L)
```

Here N denotes callable operations and L denotes typed control or data dependencies. I and O are input and output contracts; C is the set of hard constraints; A is the applicability predicate; E is scoped evidence; R is the set of known residuals; V is the version and provenance record. Loops, conditional edges, and parallel branches require explicit execution semantics and termination or resource bounds.

A Path is an execution or proposal route within this graph. A Method Node is a callable abstraction of a graph or a graph fragment. A graph may support many paths, so packaging one observed trace does not automatically validate all branches.

Define a packaging operator P and an expansion operator X:

```text
P(G, contract, evidence, residuals) -> versioned Method Node
X(Method Node, requested scope) -> inspectable internal graph or fragment
```

Expansion should recover the retained implementation and its mappings, not invent a plausible explanation. If an opaque dependency cannot be expanded, its opacity must be declared.

## 3. Path-to-Node: Positive Structural Accumulation

A candidate path may be discovered by an LLM, retrieved from a library, produced by an optimizer, or assembled through IFL. Its origin does not determine its eligibility for packaging.

A minimal lifecycle is:

1. Record the proposed graph, assumptions, and intended task.
2. Execute under a controlled contract and collect observable evidence.
3. Localize failures and revise the graph where necessary.
4. Identify a stable interface and a bounded applicability region.
5. Test the candidate abstraction against relevant alternatives and counterexamples.
6. Package a versioned node with its internal graph, evidence, and residuals.
7. Make the node discoverable to future method proposals.

Packaging is not a reward for a single successful execution. A narrow node may be admitted for a narrow domain with limited evidence; broader claims require broader evidence. A candidate can remain experimental without being promoted to trusted production use.

Three distinct operations must not be conflated:

- **Structural packaging:** introducing a callable interface around an existing graph.
- **Semantic generalization:** extending the domain in which the method is expected to work.
- **Runtime optimization:** changing execution to reduce latency, memory, or other costs.

Packaging alone may reduce planning complexity without reducing execution cost. Generalization and optimization require their own evidence.

## 4. Node-to-Path: Negative Relay and Reversible Expansion

A packaged node should not become an epistemic dead end. When an unexpected residual appears, the system should be able to move from the caller's coarse representation to the relevant internal structure.

```mermaid
flowchart TD
    A[Method Node invoked] --> B[Execute and observe]
    B --> C{Contract satisfied?}
    C -->|Yes| D[Record scoped evidence]
    C -->|No| E[Record residual and context]
    E --> F[Expand relevant internal fragment]
    F --> G[Localize failure or uncertainty]
    G --> H[Propose constrained delta]
    H --> I[Revalidate affected behavior]
    I --> J{Admission criteria met?}
    J -->|Yes| K[Publish new node version]
    J -->|No| L[Retain residual or quarantine]
```

Expansion is on demand. A caller may need only a failing edge, a violated precondition, or a particular dependency version rather than the entire graph. The scope should be selected by the evidence and the available budget.

Reversible expansion means recoverability of the structural representation. It does not imply that external side effects can always be undone. Execution rollback requires separate transactional or compensating mechanisms, consistent with CDE principles.

## 5. Recursive Growth and Granularity Relay

![Granularity Relay and Recursive Path–Node Evolution](../figures/Fig-003-Granularity-Relay-and-Recursive-Path-Node-Evolution.png)

*Figure 3. Candidate architecture for cross-granularity method repair and recursive Path–Node growth. Figure to be supplied with RP-004.*

Consider an initial graph A → B → C. Packaging creates node M. A later proposal may construct X → M → Y, which itself may become node Q. A failure in Q can trigger expansion into X, M, and Y, and then further expansion into the relevant internal fragment of M.

The resulting hierarchy need not be a tree: different methods may share the same node, and different perspectives may package overlapping graph fragments. A versioned dependency graph is therefore preferable to duplicating all internal structures.

Granularity Relay changes the unit of observation and operation. The method learner may search at a coarse level when fine-grained combinations are expensive, and return to finer levels when evidence indicates a localized defect. The selection of granularity is itself a candidate learnable policy.

The hierarchy must remain bounded in practice. Recursive calls require termination conditions; expansion requires depth and resource limits; cyclic dependencies must be rejected unless their semantics and bounds are explicitly supported.

## 6. Candidate Method Node Contract

The following YAML is illustrative, not a finalized schema. SPEC-004 will define the normative candidate interface.

```yaml
method_id: schedule.two_resource_greedy
version: 0.1.0
status: experimental
interface:
  inputs: [jobs, resources]
  outputs: [assignment, makespan, residuals]
applicability:
  resources: 2
  identical_resources: true
  nonpreemptive_jobs: true
  independent_jobs: true
  nonnegative_durations: true
claims:
  - feasible_assignment_under_preconditions
  - heuristic_not_guaranteed_optimal
internal_graph:
  reference: graphs/schedule.two_resource_greedy/0.1.0
  operations: [sort_descending, choose_least_loaded, assign, validate]
  dependencies: []
evidence:
  status: illustrative_only
  records: []
known_residuals:
  - optimality_not_guaranteed
  - heterogeneous_resources_out_of_scope
expansion:
  supported_scopes: [full_graph, operation, dependency]
  preserve_source_mapping: true
provenance:
  origin: RP-004 illustrative example
  validation_required: true
```

The graph reference is conceptual; no runtime registry is supplied by this document. In an implementation, references must resolve to immutable or content-addressed artifacts. Evidence records must identify task distribution, test conditions, evaluator version, and observed outcomes.

## 7. Equivalence, Residuals, and Information Loss

The CEVI perspective is useful here: a Path and its packaged Node are not unconditionally equal. They may be equivalent with respect to a declared observable contract, under a specified domain and tolerance.

For an input x in domain A, a candidate equivalence claim is:

```text
observe(execute(G, x)) ≈_p,epsilon observe(execute(M, x))
```

The perspective p specifies which outputs, side effects, resource bounds, and constraints matter; epsilon specifies permissible deviation where appropriate. Exact constraints cannot be silently replaced by approximate ones.

Packaging may hide internal details from the caller but must not erase their relevance. A residual record should retain its originating node and version, triggering input, violated claim, evidence, severity, and mapping to affected internal fragments. Unresolved residuals must propagate to dependent methods when relevant.

A useful principle is **abstraction without evidence amnesia**. The system may reduce what it displays or searches, but it should retain access to the information required to challenge its claims.

## 8. Dependency-Aware Revision and Governance

Suppose Q depends on M version 1. A failure motivates M version 2. Replacing M silently inside Q would invalidate the interpretation of Q's previous evidence.

Instead, pin dependencies by version, record the proposed migration, identify affected contracts, and revalidate dependent methods in proportion to the changed behavior. Preserve old versions where safe and useful. Quarantine nodes with critical contract violations; do not allow a stale success score to override a known hard failure.

Candidate governance states include experimental, validated-within-scope, deprecated, quarantined, and retired. These states describe evidence and operational policy, not intrinsic intelligence.

A node may be split when its interface becomes too broad, merged with another node when equivalence is established, or retired when maintenance costs exceed reuse benefits. Growth is not synonymous with monotonically increasing library size.

## 9. Worked Example: From Greedy Scheduling to Hybrid Method Growth

Consider two identical resources and independent nonpreemptive jobs with durations 8, 7, 6, 5, and 4. The objective is to minimize makespan.

An LLM or a conventional heuristic proposes a longest-processing-time-first path: sort jobs descending, assign each to the currently least-loaded resource, then validate the assignment. With deterministic tie-breaking toward resource A, the assignments are A = [8,5,4] and B = [7,6], giving loads 17 and 13. The total duration is 30, so the lower bound is 15. A feasible assignment A = [8,7], B = [6,5,4] achieves 15, proving optimality for this instance.

The greedy method is feasible but not optimal here. The residual is an objective gap of 2 relative to the demonstrated optimum, not a feasibility failure.

A fine-grained repair may swap jobs of durations 5 and 7 between resources, producing loads 19 and 11; that is worse and should be rejected. Swapping jobs of durations 5 and 6 produces loads 18 and 12, also worse. A coordinated exchange of jobs 5 and 4 for job 7 produces the optimal partition. This illustrates why the neighborhood definition matters.

A candidate hybrid graph is:

```text
Validate input
  -> GreedySchedule
  -> Compute lower bound
  -> If gap is zero: return certified optimum
  -> Else: invoke bounded subset-sum / exact partition search
  -> Validate assignment and certificate
  -> Return result with remaining gap or proof
```

The exact search can be implemented by enumeration for this tiny case, or by integer subset-sum dynamic programming for suitable bounded integer durations. If the budget expires, the system returns the best verified feasible assignment and an unresolved gap; it must not claim optimality.

GreedySchedule can remain a reusable heuristic node. The hybrid path may later be packaged as a separate node with a stronger contract, conditional on the exact solver's completion and correctness. The original node need not be overwritten. Both become resources for future proposals.

This is a hand-checkable illustrative example, not a reported benchmark or an executed DGML-IFL experiment.

## 10. Non-Brain and Hybrid Method Evolution

The example also demonstrates why method growth should not be restricted to cognitive analogues. Sorting, subset-sum, lower-bound calculation, and deterministic validation can be first-class callable units. An LLM can propose their organization without being responsible for executing every operation.

A successful hybrid method may eventually be invoked directly, without an LLM on the runtime path. The LLM remains useful for unfamiliar residuals, new constraints, and alternative graph proposals. This is consistent with LLM-First as a bootstrap and exploration strategy rather than a permanent requirement for every call.

The open ecology can therefore accumulate new symbolic, numerical, statistical, and hybrid units. Their admission depends on contracts and evidence rather than biological resemblance.

## 11. Related Work and Research Delta

Hierarchical task networks decompose tasks into subtasks; hierarchical reinforcement learning and the options framework represent temporally extended actions; cognitive chunking studies the organization of experience into larger units; software abstraction and program synthesis support reusable procedural structures. DreamCoder demonstrates a learned library of reusable program abstractions in a specific program-synthesis setting.

RP-004 does not claim to originate procedural abstraction, hierarchical planning, or library learning. Its proposed integration emphasizes residual-driven granularity switching, evidence-scoped packaging, reversible localization, heterogeneous method admission, and explicit feedback between structural libraries and LLM proposal units.

Whether this integration offers measurable advantages over existing library-learning and hierarchical methods remains an empirical question.

## 12. Testable Hypotheses and MVP

| ID | Hypothesis | Comparison and falsification condition |
|---|---|---|
| H-PN1 | Packaging reduces proposal cost on related tasks. | Compare flat and packaged libraries under equal total budgets; reject the benefit claim if held-out cost does not improve at matched quality. |
| H-PN2 | Expandable nodes improve failure localization. | Compare opaque and expandable nodes with injected faults; reject if localization accuracy or time does not improve. |
| H-PN3 | Scoped evidence reduces unsafe reuse. | Compare scope-aware and success-only admission on shifted tasks; reject if contract violations are not reduced. |
| H-PN4 | Recursive growth improves transfer. | Compare fixed and growing libraries on held-out task families; reject if gains vanish after accounting for packaging and maintenance costs. |
| H-PN5 | Hybrid units improve the quality-cost frontier. | Compare LLM-only, conventional-only, and hybrid methods; reject if the hybrid is dominated under matched constraints. |

A minimal implementation requires a small versioned graph registry, a deterministic executor, a test harness, residual records, and an expansion interface. One existing LLM may propose graphs; no new model training is required.

Use separate development and held-out tasks. Record model and prompt versions, seeds where supported, execution costs, failures, and human intervention. Charge library construction and revalidation costs to the growing system, reporting both cold-start and amortized performance. Compare against a flat library with equivalent primitive operations and against a manually packaged baseline. Predefine metrics and stopping rules before collecting results.

## 13. Open Residuals and Relay Opportunities

- How should the system identify a useful packaging boundary rather than merely a frequent subgraph?
- How much evidence is sufficient for a particular scope and risk level?
- When should a residual trigger expansion, replacement, or a change of perspective?
- How can overlapping abstractions be indexed without excessive duplication?
- How should dependency invalidation scale in a large growing library?
- Can validated structural paths improve a specialized Calling Path LLM without reinforcing spurious reasoning traces?

These questions invite independent experiments and alternative architectures. The objective is not to prescribe one universal granularity hierarchy, but to discover when structural accumulation is beneficial and when it becomes a burden.

## 14. Conclusion

Recursive Path–Node Evolution proposes a concrete interpretation of Dynamic and Growing: methods can change the set of units available for subsequent method learning. Positive Relay packages validated structures; negative Relay exposes internal structure for falsification and localization. Neither direction should erase constraints, evidence, or unresolved residuals.

The deeper research object is not simply a larger method library, but a method ecology capable of revising its own organizational vocabulary. Its value must be established through controlled comparisons, not inferred from architectural elegance.

## References and Related Reading

1. Sutton, R. S., Precup, D., & Singh, S. (1999). Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning. *Artificial Intelligence*, 112, 181–211.
2. Erol, K., Hendler, J., & Nau, D. S. (1994). HTN planning: Complexity and expressivity. *AAAI*.
3. Miller, G. A. (1956). The magical number seven, plus or minus two: Some limits on our capacity for processing information. *Psychological Review*, 63, 81–97.
4. Ellis, K., et al. (2021). DreamCoder: Bootstrapping inductive program synthesis with wake-sleep library learning. *PLDI*.
5. Parnas, D. L. (1972). On the criteria to be used in decomposing systems into modules. *Communications of the ACM*, 15, 1053–1058.

Bibliographic details should be checked before public release; these works provide related conceptual context, not empirical validation of RP-004.

## Internal Navigation

- [RP-004 main paper](../RP-004-Calling-Path-Intelligence-Granularity-Relay-and-Open-Method-Evolution.md)
- [EXT-003 — Granularity, Perspective, and Mechanism Relay](EXT-003-Granularity-Perspective-and-Mechanism-Relay.md)
- [EXT-005 — Beyond Brain-Inspired Open Method Evolution](EXT-005-Beyond-Brain-Inspired-Open-Method-Evolution.md)
- [SPEC-004 — Path–Node Packaging and Reversible Expansion](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md)
- [EX-004 — Path-to-Node Recursive Growth Lab](../examples/EX-004-Path-to-Node-Recursive-Growth-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Some companion files and figures are planned and may not yet exist at the time of drafting.
