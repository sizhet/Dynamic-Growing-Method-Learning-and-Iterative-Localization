# MVP Validation Roadmap — RP-004

*From Executable Calling Paths to Persistent, Evidence-Governed Method Growth*

**Parent:** DGML-IFL / RP-004  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** 0.1.0  
**Date:** 2026-11-27  
**License:** Apache-2.0  
**Status:** Proposed implementation and validation roadmap; integrated MVP not yet executed.

## 1. Objective and scope

RP-004 proposes a growing ecology of method intelligence in which Calling Paths can be proposed, independently challenged, repaired across granularities, packaged as callable nodes, and reused in subsequent tasks. The first engineering objective is not a universal intelligence platform. It is a small, observable, persistent loop that can demonstrate whether method-level accumulation adds value beyond repeated solution generation.

The roadmap follows three principles: functional independence before model independence; conformance before runtime; validated growth before scaling. Existing LLMs may implement multiple logical proposal roles. Deterministic algorithms retain their native mechanisms. Neither a specialized model nor a new general-purpose execution engine is a prerequisite.

The consciousness extension remains a separate scientific inquiry. No MVP gate depends on consciousness, subjective experience, or access to hidden neural reasoning.

## 2. Minimum viable closed loop

The minimum loop accepts a versioned task and a resource budget, retrieves applicable methods, requests a candidate Calling Graph, checks conformance, executes permitted operations, independently validates the result, and records residuals. A failed candidate may trigger a bounded localization and repair cycle. A validated method may be registered for later reuse; registration is not automatic promotion to universal applicability.

```mermaid
flowchart TD
    A[Task and acceptance contract] --> B[Retrieve and propose Calling Path]
    B --> C{Conformance passes?}
    C -->|Yes| D[Bounded execution]
    C -->|No| F[Residual and localization]
    D --> E{Independent validation}
    E -->|Fail or uncertain| F
    F --> G{Repair budget remains?}
    G -->|Yes| H[Relay and constrained Method Delta]
    H --> C
    G -->|No| I[Archive explicit leftover]
    E -->|Pass| J[Versioned method registry]
    J --> K[Reuse on a later unseen task]
    K --> B
```

Every task terminates with a validated result, a rejected result, or an explicit unresolved outcome. A budget-exhausted result must never be silently labeled optimal or correct. The final evaluator is separate from the proposal role; for the initial domains it is a deterministic oracle or a checkable mathematical certificate.

## 3. Minimal components and implementation boundaries

| Component | Initial implementation | Required responsibility |
|---|---|---|
| Task adapter | Python data classes or JSON | Constraints, objectives, budget and oracle identity |
| Proposal adapter | One existing LLM, separate role prompts | Observable candidate graph and applicability assumptions |
| Method library | SQLite plus immutable artifact files | Versioned graph, evidence, residuals and dependencies |
| Contract checker | Schema and semantic checks | Reject unknown operations, invalid references and missing obligations |
| Execution adapter | Allowlisted deterministic functions | Bounded, logged execution without arbitrary generated code |
| Validator | Independent reference algorithm | Feasibility, correctness or explicitly scoped quality evidence |
| IFL controller | Rule-based first, optional LLM suggestions | Localize, propose delta, revalidate and stop |
| Relay controller | Fixed policies first | Expansion, recomposition and mechanism switch with correspondence |

These are logical responsibilities, not eight independent services. A single local process is sufficient. The initial registry can use transactional SQLite and content-addressed files; this is a proposed implementation choice, not a requirement of the architecture. Generated code, if studied later, must run in a separately restricted environment with explicit permissions and resource limits.

## 4. Phase 0 — Reproduce and freeze the reference assets

**Purpose:** establish a trustworthy starting point before adding autonomous proposal generation.

Reproduce EX-001 through EX-005 using their declared inputs, seeds, oracles and implementation versions. Preserve source code, raw per-instance outcomes and environment information. EX-001 is a worked collaboration fixture, not a completed controlled LLM experiment. EX-002 through EX-005 report deterministic reference experiments; their reported counts must be independently reproduced before being treated as newly verified results.

Extract the six reported EX-003 local repair traps, the 92 historical EX-004 failures, and the two reported EX-005 budget-limited cases into replayable records. If reproduction differs, record the discrepancy instead of modifying the fixture to match a published number.

**Gate G0:** all available reference harnesses replay; expected outcomes or documented discrepancies are archived; independent oracle checks pass for accepted fixtures. Missing fixtures remain explicit blockers for claims that depend on them.

## 5. Phase 1 — Conformance and the first unscripted method loop

Implement the minimum contracts of SPEC-001 and SPEC-002. Start with weighted interval scheduling from EX-002, using a small allowlisted operation vocabulary and an independent exhaustive oracle for small instances. Ask an existing LLM to propose an executable graph rather than merely an answer. The model may emit a concise rationale, but that rationale is not treated as a faithful record of internal computation.

Use both naturally generated errors and seeded defects. Separate these categories in reporting. Provide structured IFL feedback that identifies the violated obligation and the smallest defensible fault region. Permit bounded revisions, then archive the outcome. Add EX-001 collaboration only after the single-unit loop is reliable.

**Gate G1:** positive and negative contract fixtures pass; invalid graphs cannot execute; every trial has a terminal record; at least one unscripted proposal-to-validation-to-reuse sequence succeeds across a process restart. This is a feasibility demonstration, not evidence of comparative superiority.

**Research links:** H1, H2; R-C01-01, R-C04-01, R-C03-01, R-C09-01.

## 6. Phase 2 — Granularity Relay and recursive packaging

Implement SPEC-003 and SPEC-004 incrementally. Use EX-003 to compare flat regeneration, fixed local repair and bounded cross-granularity repair. Maintain the original objective and constraint obligations across expansion and recomposition. A lower bound that is not attained is not proof that a candidate is suboptimal; use an independent oracle when claiming the exact gap.

Use EX-004 to package validated lower-bound and upper-bound paths, compose them into EqualRange, and reuse the resulting node in CountOccurrences. Preserve exact archived structures and distinguish selective expansion from reconstructed alternatives. Introduce a seeded defect, localize it, create a new immutable version, and propagate dependency impact to affected parents. Historical versions remain replayable.

**Gate G2:** every unresolved obligation has a correspondence or explicit unmapped record; dependency versions are pinned; affected parents are revalidated before promotion; rollback restores the registry selection without claiming to undo external side effects. Demonstrate reuse on a later task without regenerating the entire method.

**Research links:** H3, H4, AH2; R-C05-01, R-C05-02, R-C06-01, R-C09-01.

## 7. Phase 3 — Open heterogeneous method ecology

Use EX-005 to introduce a deterministic greedy method, mathematical certificate and budgeted dynamic programming mechanism under the same proposal and validation contracts. Start with a fixed routing policy. Only after its behavior and costs are recorded should an adaptive policy be introduced.

A mechanism switch must retain the task semantics, applicability conditions, evidence and unresolved obligations. If the target representation is only conditionally equivalent, record that condition. Compare against the strongest conventional hybrid, not merely against a weak greedy baseline.

The first learned dispatcher may be a small table or decision rule derived from development episodes. Its inputs can include problem size, estimated state-space size, prior failure class and remaining budget. Evaluate the frozen policy on held-out tasks before permitting online updates.

**Gate G3:** all mechanism switches are auditable; budget exhaustion retains residuals; the hybrid never silently weakens hard constraints; adaptive routing is compared with fixed routing under matched resource ceilings.

**Research links:** H5, AH1; R-C07-01, R-C08-01.

## 8. Phase 4 — Optional specialized Calling Path learning

Proceed only if the earlier phases identify a repeatable proposal bottleneck and provide sufficiently reliable training and evaluation records. Candidate approaches include retrieval, prompt specialization, supervised fine-tuning or other permitted model adaptation. Compare each against a matched general proposal model with equivalent tool access and inference budget.

Train on validated observable graphs, applicability boundaries and correction records, not on presumed private reasoning traces. Separate task families and prevent held-out oracle leakage. Record training cost and amortize it transparently over subsequent use.

**Gate G4:** a preregistered held-out comparison supports a practical benefit, or the specialization hypothesis is narrowed or rejected. No model training is required to complete the core MVP.

**Research links:** H6; R-C02-01. R-C10-01 and AH3 remain outside the engineering critical path.

## 9. Experimental design and promotion rules

Use the common contract in [Testable Hypotheses](TESTABLE-HYPOTHESES.md). Run paired tasks under matched resource ceilings, retain all timeouts and abstentions, and report quality-cost frontiers. For cumulative learning, compare ordered task streams with identical initial libraries; reset state between experimental arms. Include a conventional modular library baseline to distinguish recursive growth from ordinary code reuse.

| Gate | Required evidence | Does not establish |
|---|---|---|
| G0 | Replay records and oracle agreement | Autonomous method learning |
| G1 | Unscripted bounded loop and persistence | LLM-first superiority |
| G2 | Traceable repair, packaging and reuse | Long-run net advantage |
| G3 | Governed heterogeneous routing | Universal hybrid superiority |
| G4 | Controlled specialization comparison | General intelligence or consciousness |

The provisional practical-effect targets in the hypotheses document are pilot design parameters: five percentage points in success or ten percent in cumulative cost, with a two-point non-inferiority margin for H4. Freeze or revise these before confirmatory evaluation. Critical contract violations block promotion regardless of average gains. Inconclusive comparisons remain open residuals rather than positive findings.

## 10. Minimal persistent experiment record

```yaml
trial_id: rp004-p1-0001
phase: P1
hypothesis_ids: [H2]
task_ref: weighted-interval/held-out/0001
arm: structured-ifl
model_ref: null  # populate at execution
method_before: null
method_after: null
budget:
  proposal_tokens: 4000
  max_repair_rounds: 3
  execution_timeout_ms: 2000
outcome: not_run
validation:
  oracle_ref: exhaustive-interval-v1
  evidence_refs: []
residual_refs: []
observed_costs: null
artifact_refs: []
```

This is an illustrative record, not an executed trial or a replacement for the normative SPEC contracts. Budget values are proposed pilot defaults. Store immutable input and output artifacts, actual resource use, model and prompt versions, dependency versions and oracle results. The registry should support retrieval by task signature, method applicability, residual class and version.

## 11. Suggested implementation layout and stopping discipline

```text
implementation/rp004-mvp/       # proposed, not yet created
  contracts/
  adapters/
  runtime/
  registry/
  validators/
  experiments/
  tests/
  artifacts/
  README.md
```

Start with one task adapter, one proposal adapter and one oracle. Add only the component required by the next failing acceptance test. Avoid distributed services, unrestricted plugin discovery and a universal graph language in the first implementation. Stop an episode on success, exhausted budget, repeated equivalent state, invalid authorization or an unrecoverable contract violation. Archive the best validated incumbent separately from unresolved candidates.

The smallest useful Relay contribution is a replayable failing fixture, a contract test, a localized delta, or a controlled comparison with raw evidence. Contributors need not implement the full roadmap. A failed gate should produce a specific residual and a bounded next task, not an indefinite expansion of scope.

## 12. Companion assets and next relay

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [SPEC-001](../specs/SPEC-001-Calling-Path-Generation-Contract.md), [SPEC-002](../specs/SPEC-002-Method-Proposal-Unit-Family-Interface.md), [SPEC-003](../specs/SPEC-003-Granularity-Relay-and-Residual-Preservation.md), [SPEC-004](../specs/SPEC-004-Path-Node-Packaging-and-Reversible-Expansion.md)
- [EX-001](../examples/EX-001-CoT-and-Imitation-Leap-Collaboration-Lab.md), [EX-002](../examples/EX-002-LLM-First-and-IFL-Following-Lab.md), [EX-003](../examples/EX-003-Cross-Granularity-Method-Repair-Lab.md), [EX-004](../examples/EX-004-Path-to-Node-Recursive-Growth-Lab.md), [EX-005](../examples/EX-005-Non-Brain-and-Hybrid-Method-Evolution-Lab.md)

The immediate next implementation relay is G0 followed by a single unscripted G1 loop. All gates remain pending integrated execution. The roadmap is a research plan, not a report of completed implementation.

> Build the smallest loop that can preserve a validated method, learn from a localized failure, and demonstrate useful reuse on the next task. Then let evidence determine how the loop should grow.
