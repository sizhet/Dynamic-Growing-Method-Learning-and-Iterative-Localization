# EXT-003 — Recursive Method Learning and Collective Relay

**Project:** Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL)  
**Document:** `EXT-003-Recursive-Method-Learning-and-Collective-Relay.md`  
**Version:** v0.1.0 — Research Relay Piece  
**Status:** Exploratory extension; hypotheses, interfaces, and validation proposals—not established empirical results  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-19  
**License:** Apache-2.0  
**Companions:** DGML-IFL-001–006; SPEC-001–003; CASE-001–003; EXT-001–002  
**Research lineage:** SIF; CDE; UCPSF; AQSI; OCSRE; UIERU; ISGFTR; Method Learning / MTE

---

## Abstract

Method learning may occur at more than one organizational scale. A local operation can select a test, a method can coordinate operations, a workflow can coordinate methods, and a research collective can exchange validated workflows. These layers resemble *cells, organs, and organisms* only as a design analogy: each level has a boundary, state, evidence, control policy, and an interface for requesting and returning work. The analogy does not establish biological equivalence or autonomous intelligence at every level.

This extension proposes **Recursive Method Learning (RML)** as the bounded composition of method-learning units, and **Collective Relay** as the evidence-preserving transfer of reusable method patterns among people, LLMs, agents, teams, and repositories. It connects DGML-IFL's Residual-Driven Iterative Falsification and Localization (RIFL), Method Graphs, Calling Paths, Method Episodes, and Method Patterns to multi-scale organization. It argues that recursion and relay are useful only if they preserve semantics, provenance, stopping conditions, verification independence, and explicit applicability boundaries.

The recommended engineering sequence is intentionally modest: start with one RIFL unit; introduce a parent–child delegation contract; record nested episodes; test transfer between two task families; then investigate collective pattern selection. No recursive multi-agent platform, autonomous code rewriting, or distributed infrastructure is required for the first experiment.

**Keywords:** recursive method learning; nested method units; multi-scale localization; collective learning; relay; method episode; method pattern; provenance; bounded delegation; evidence validation; transfer; residual intelligence.

---

![Fig-001: DGML-IFL Grand Architecture](../figures/Fig-001-DGML-IFL-Grand-Architecture.png)

*Proposed layered DGML-IFL architecture connecting execution, bounded RIFL cycles, method memory and evolution, and Collective Relay/service interfaces.*

---

![Fig-005: Method Graph and Calling Path](../figures/Fig-005-Method-Graph-and-Calling-Path.png)

*Distinction between a growing method graph, a traversed Calling Path, a recorded Method Episode, and a candidate reusable Method Pattern.*

---

## 1. Why Recursion and Relay Matter

DGML-IFL begins with a practical observation: capable LLMs can often generate useful local hypotheses and counterexamples, but a single long answer is not the same as a reliable, improving problem-solving process. RIFL turns that capacity into a controlled sequence of questions, evidence checks, and localization updates. Method Episode Memory makes the sequence auditable. Growing Method Graphs permit the sequence to change when residuals justify adaptation.

A further question follows: **Can a method-learning process itself be invoked as a method within another method-learning process?** For example, a product-design meeting might delegate one unresolved payment-state issue to an ERD-focused RIFL unit; that unit might delegate a concurrency claim to a test-design unit. A parent unit then integrates verified findings, rather than treating a child's fluent explanation as proof.

A second question concerns **relay**: can an effective questioning or falsification strategy learned in one task improve another task without copying irrelevant domain assumptions? A strategy such as “test whether an assumed one-to-one relation conceals multiple lifecycle events” might transfer from payments to inventory reservations, but not automatically to every schema problem. The transferable asset is a conditional method pattern, not an unconditional answer.

This extension addresses these two questions without presuming that greater nesting or more agents produces greater intelligence.

### 1.1 Scope

In scope:

- Typed parent–child method interfaces and bounded recursive delegation.
- Multi-scale residual localization and evidence aggregation.
- Nested Calling Paths and replayable Method Episodes.
- Pattern extraction, verification, promotion, transfer, and revocation.
- Human–AI and AI–AI relay under explicit responsibility boundaries.
- Minimal experiments comparing flat, nested, and relay-enabled systems.

Out of scope for v0.1.0:

- Claims of self-awareness, biological equivalence, or autonomous general intelligence.
- Unrestricted recursive self-modification or unbounded agent spawning.
- Automatic promotion of LLM assertions to verified evidence.
- A production-grade distributed collective-intelligence platform.
- A claim that more hierarchy, more memory, or more participants necessarily improves results.

## 2. Foundational Distinctions

### 2.1 Method Unit versus Method-Learning Unit

A **Method Unit** implements a bounded operation with defined inputs, outputs, applicability conditions, and evidence obligations. A **Method-Learning Unit (MLU)** additionally has a controlled ability to select, compare, revise, or propose reusable method patterns based on feedback. The two are not synonymous. A deterministic test runner is a useful Method Unit; it becomes part of a method-learning system when its selection or configuration is updated through independently evaluated experience.

### 2.2 Recursive execution versus recursive learning

**Recursive execution** means a method invokes another instance or submethod. **Recursive method learning** requires that method-selection or adaptation decisions at one or more levels be recorded, evaluated, and improved across future tasks. Merely nesting prompts, calling tools, or spawning agents does not demonstrate learning.

### 2.3 Relay versus replication

**Replication** copies a prompt, workflow, or file. **Relay** transfers a bounded capability claim together with its interface, context, evidence, validation record, failure conditions, and ownership. A copied method may be executable but not safely applicable; relay requires a receiving system to check applicability and revalidate where necessary.

### 2.4 History versus active policy

The **active Method Graph** may be revised, pruned, or replaced. The **Calling Path / Episode record** is append-only or otherwise tamper-evident. Historical branches must remain distinguishable from currently approved methods. A previously successful pattern may later be deprecated without deleting the evidence that led to its promotion.

## 3. A Multi-Scale Method Architecture

Consider four illustrative scales:

| Scale | Example | Main responsibility | Typical evidence |
|---|---|---|---|
| L0 — operation | Counterexample generation, test execution | Produce a bounded candidate or observation | Tool output, trace, source, calculation |
| L1 — local RIFL unit | Resolve one ERD relationship uncertainty | Ask and validate the next consequential question | Verified state change, question path |
| L2 — workflow unit | Coordinate PRD/ERD design review | Prioritize and integrate several local residuals | Cross-issue consistency, design decision |
| L3 — collective relay | Share patterns across projects or teams | Select, validate, and distribute reusable strategies | Cross-task evaluation, provenance, transfer record |

These levels are conceptual. Implementations may use fewer or more layers, and no layer should exist without a measurable need. The essential property is that every boundary has an explicit contract and a way to return both results and unresolved issues.

### 3.1 Cell–organ analogy: useful and limited

The cell–organ analogy suggests modularity, local adaptation, interfaces, and hierarchical coordination. It also highlights that local optimization can harm global function. However, biological organization is not evidence that recursive software agents are intelligent. The engineering value of the analogy must be established by tests of modularity, fault isolation, transfer, and resource efficiency.

### 3.2 Recursive interface

A candidate recursive unit can be represented as:

```text
MethodLearningUnit {
  unit_id, version, scope, goal,
  input_schema, output_schema,
  admissible_methods, policy_ref,
  evidence_contract, resource_budget,
  recursion_budget, stopping_rules,
  episode_ref, validation_status
}
```

A call is a bounded request, not an open-ended transfer of authority:

```text
invoke_child(
  parent_episode_id,
  child_unit_id,
  scoped_problem,
  expected_output,
  evidence_requirements,
  time_or_compute_budget,
  max_depth
) -> ChildResult
```

A `ChildResult` must include its conclusion status, evidence references, unresolved residuals, cost, and episode reference. The parent may accept, reject, request a test, or reframe the result, but must not silently convert a child hypothesis into a verified fact.

## 4. The Recursive RIFL Loop

A local RIFL loop is:

```text
Scope → Residual → Hypothesis → Critical Question
      → Test / Evidence → Re-localization → Episode
```

Recursive RIFL adds one conditional action: **delegate a residual to a bounded child unit when doing so is expected to improve verification or reduce cost**.

A parent-level procedure is:

1. Identify the highest-value unresolved residual under the current scope.
2. Determine whether the residual is locally testable or requires specialized decomposition.
3. If locally testable, select a test and update evidence directly.
4. If delegation is justified, define a child scope, evidence contract, and budget.
5. Execute the child, preserve its nested Calling Path, and independently assess returned evidence.
6. Update the parent state; accept, reframe, branch, defer, or stop.
7. Record the parent–child decision and its measurable consequences.

Delegation is not mandatory. A flat procedure should remain the default unless the task benefits from decomposition.

### 4.1 Example: nested ERD review

A parent PRD/ERD review identifies the residual: “Does one order have exactly one payment?” It delegates a bounded question to a payment-lifecycle unit. That unit identifies retries, partial captures, and refunds as counterexample candidates. It requests domain confirmation or test evidence; it does not simply declare the one-to-one model invalid. The parent accepts the finding only if supported by product requirements, existing system behavior, or an approved test. A concurrency subquestion may be delegated again, but only within the remaining depth and budget.

The useful learning artifact is not “always use one-to-many payment relationships.” It is the conditional method pattern: **when a schema assumes cardinality one, test whether retries, partial completion, reversal, or temporal state changes create multiple valid records**.

## 5. Formal State and Bounded Recursion

Let a unit at level `k` maintain:

$$
X_t^{(k)} = (P_t^{(k)}, S_t^{(k)}, M_t^{(k)}, E_t^{(k)}, H_t^{(k)}, B_t^{(k)})
$$

where `P` is the problem representation, `S` the working state, `M` the active method configuration, `E` the evidence ledger, `H` the episode history, and `B` the remaining resource and recursion budget. A child call is a typed transformation:

$$
D_{k \to k-1}: (X_t^{(k)}, r, b) \mapsto (X_0^{(k-1)}, C)
$$

where `r` is a scoped residual, `b` is an allocated budget, and `C` is the child contract. The child's result is integrated by a parent-controlled operator:

$$
X_{t+1}^{(k)} = I_k(X_t^{(k)}, Y^{(k-1)}, V_k)
$$

where `Y` is the child result and `V_k` is the parent-side validation outcome. The notation is a conceptual specification, not a claim that every problem admits a differentiable or optimal integration operator.

### 5.1 Termination invariants

The minimal implementation **MUST** impose finite limits on depth, total child calls, cumulative cost, and wall-clock or step budgets. A child cannot increase its own budget or override parent governance. Cycles in the logical Method Graph may be permitted, but active execution must detect repeated states and terminate or escalate when no justified progress occurs.

A practical invariant is:

```text
remaining_depth(child) < remaining_depth(parent)
child_budget <= allocated_parent_budget
all child calls are traceable to a parent episode
no child can promote its own pattern without external validation
```

These constraints address the CDE concern that LoopBack systems require explicit termination or convergence rules; they do not guarantee that every possible research question is decidable.

## 6. Multi-Scale Residual Localization

A residual is an unresolved discrepancy, missing condition, failed test, uncertain assumption, or unexplained outcome. Residuals may appear at different scales:

- **Local residual:** an incorrect field constraint or a failed test.
- **Method residual:** the selected question type repeatedly fails to distinguish alternatives.
- **Workflow residual:** different units produce incompatible conclusions or redundant work.
- **Collective residual:** a transferred method works in one organization but fails in another.

A system should avoid promoting local residuals directly into global architectural changes without testing their scope. Conversely, repeated local failures may signal a higher-level problem with the workflow or scoring policy.

### 6.1 Residual propagation rules

A child can return `RESOLVED`, `PARTIALLY_RESOLVED`, `UNRESOLVED`, or `CONTRADICTED`, each accompanied by evidence and a confidence statement tied to the evidence type. A parent must preserve unresolved items and contradictory evidence, not collapse them into a single reassuring summary.

A parent can also issue `REFRAME`: the child's work revealed that the original question was incorrectly specified. This is one of the distinctive opportunities of dynamic localization: the problem definition itself may change.

### 6.2 Avoiding confidence inflation

Agreement among multiple LLM calls is not independent corroboration. Shared training data, shared prompts, and shared assumptions can create correlated errors. Evidence quality must be assessed by provenance and test design, not by vote count or fluency. For empirical claims, external measurements or independent data are generally stronger than repeated generated explanations.

## 7. Recursive Control Planes and Scoring Trees

EXT-001 studies evolving Control Planes and Scoring Trees. Recursive organization introduces a governance question: who may change the selection criteria at each level?

The proposed default is **hierarchical authority with external evaluation**:

- The parent sets scope, budgets, safety constraints, and acceptance tests.
- The child may choose among authorized local methods.
- The child may propose policy improvements but may not silently rewrite the parent acceptance criterion.
- Proposed policy changes enter an evidence-gated evaluation process.
- Global promotion requires held-out testing and an independent approval rule.

A simple question-priority heuristic may combine expected decision impact, uncertainty, testability, and cost. Its numerical weights are candidate parameters, not validated universal constants. Local scoring policies can differ by domain; a cross-domain relay must state which parts are invariant and which require recalibration.

## 8. Method Graphs, Nested Calling Paths, and Episode Trees

EXT-002 introduces the Growing Method Graph. Recursion requires careful separation of three representations:

1. **Method Graph:** the available typed operations and admissible composition relationships.
2. **Nested Calling Path:** the actual time-ordered sequence of parent and child invocations, branches, retries, and returns.
3. **Episode Tree / DAG:** a durable record of causal relationships among invocations, evidence, state transitions, and decisions.

A nested Episode may be a DAG rather than a strict tree because multiple parents may reference the same immutable evidence artifact or reusable validated pattern. Shared references do not authorize rewriting prior evidence.

### 8.1 Minimal event types

```text
EPISODE_STARTED
RESIDUAL_IDENTIFIED
HYPOTHESIS_PROPOSED
QUESTION_SELECTED
CHILD_INVOKED
EVIDENCE_ATTACHED
CHILD_RETURNED
EVIDENCE_VERIFIED
LOCALIZATION_UPDATED
BRANCH_REJECTED
PATTERN_CANDIDATE_EXTRACTED
PATTERN_PROMOTED / PATTERN_DEPRECATED
EPISODE_CLOSED
```

Each event should carry a timestamp, actor or unit identifier, parent episode ID where applicable, state reference, policy version, and evidence reference. Avoid storing unnecessary personal or confidential data; relay may use redacted or synthetic cases.

## 9. From Episodes to Reusable Method Patterns

A Method Pattern is a conditional strategy extracted from one or more Episodes. Its schema should include:

```yaml
pattern_id: MP-cardinality-lifecycle-001
version: 0.1.0
trigger_context:
  domain: transactional-data-modeling
  residual: assumed-single-record-cardinality
strategy:
  - enumerate-lifecycle-transitions
  - seek-retry-partial-reversal-counterexamples
  - request-domain-evidence
  - revise-cardinality-only-if-validated
required_evidence:
  - authoritative-requirement-or-executable-test
known_failures:
  - do-not-infer-production-cardinality-from-LLM-output
validation_status: candidate
transfer_boundary:
  - requires-domain-specific-lifecycle-confirmation
source_episodes:
  - example-episode-001
```

The pattern above is illustrative, not an experimentally validated asset.

### 9.1 Promotion ladder

A useful progression is:

`Observed Episode → Candidate Pattern → Locally Validated Pattern → Cross-Task Tested Pattern → Relay-Eligible Pattern`.

Each transition needs an explicit gate. A pattern can regress or be deprecated when new evidence invalidates its scope. Retaining a deprecated pattern's history is valuable for learning where transfer failed.

### 9.2 What exactly transfers?

The preferred transferable object is not a full conversation transcript or a domain-specific answer. It is a **decision procedure**: trigger conditions, question-selection logic, verification requirements, update rules, costs, and failure boundaries. Full transcripts may be retained for audit but are usually inefficient and privacy-sensitive as reusable operational artifacts.

## 10. Collective Relay: Roles and Trust Boundaries

Collective Relay may involve human experts, LLMs, task agents, repositories, or organizations. A relay workflow should make the roles explicit:

| Role | Responsibility | Must not assume |
|---|---|---|
| Originator | Proposes or extracts a method pattern | A successful anecdote proves generality |
| Validator | Tests the pattern against declared criteria | LLM agreement equals independent evidence |
| Curator | Versions, documents, and scopes the asset | All patterns remain valid indefinitely |
| Receiver | Checks applicability and revalidates locally | Transfer guarantees performance |
| Auditor | Traces evidence, revisions, and failures | A polished narrative is a complete trace |

The same person or agent may perform multiple roles in a small prototype, but the *logical* roles and evidence gates must remain distinct. In high-stakes deployments, stronger operational independence may be necessary.

### 10.1 Relay packet

A minimal `RelayPacket` contains:

```json
{
  "relay_id": "relay-demo-001",
  "pattern_id": "MP-cardinality-lifecycle-001",
  "pattern_version": "0.1.0",
  "source_episode_refs": ["example-episode-001"],
  "scope": "transactional schema review",
  "evidence_status": "candidate",
  "required_receiver_tests": ["lifecycle-confirmation"],
  "known_limitations": ["not validated outside example domain"],
  "provenance": {"origin": "illustrative research case"},
  "privacy_class": "synthetic",
  "revocation_ref": null
}
```

The receiver should return an acceptance or rejection record, including any new residuals and test results. This feedback is part of collective learning; it must not automatically overwrite the source pattern.

## 11. Collective Learning Without Collective Overconfidence

Collective systems can amplify errors as easily as useful patterns. Several failure modes deserve explicit treatment:

**Echo amplification.** Many agents repeat one plausible but unverified claim. Mitigation: source-level provenance, correlated-source warnings, independent testing.

**Pattern contamination.** A domain-specific heuristic is promoted as universal. Mitigation: transfer-boundary contracts and out-of-domain tests.

**Reward or score gaming.** Units select easy questions that improve local scores while neglecting high-impact uncertainty. Mitigation: externally fixed outcome metrics and audit samples.

**Historical erasure.** A promoted pattern replaces the episode trail. Mitigation: immutable evidence references and versioned promotion decisions.

**Recursive cost explosion.** Delegation creates more delegation with little information gain. Mitigation: depth/call/cost limits and expected-value checks.

**Privacy leakage.** Relay exposes confidential PRDs, investment strategies, or personal records. Mitigation: data minimization, access controls, redaction, and synthetic public examples.

**Authority confusion.** A child unit changes global policy without permission. Mitigation: explicit parent authority and separate policy-evolution review.

## 12. A Lightweight Engineering Prototype

The first prototype should be implementable with one LLM interface, a small method registry, JSONL event logs, SQLite metadata, and a deterministic validation harness. No vector database or distributed orchestrator is required.

### 12.1 Minimal components

- **RIFL Unit:** produces a scoped question and candidate counterexample.
- **Parent Coordinator:** selects local execution versus delegation and enforces budgets.
- **Evidence Validator:** checks evidence status and test outcomes.
- **Episode Store:** appends nested event records and links parent–child episodes.
- **Pattern Registry:** stores candidates, validation status, and transfer boundaries.
- **Replay / Evaluation Harness:** compares variants on identical held-out tasks.

### 12.2 Reference control flow

```python

def solve_unit(problem, contract, depth, budget, store):
    assert depth <= contract.max_depth
    state = initialize_state(problem, contract)
    episode = store.start(state, contract)

    while budget.remaining() and not stop_condition(state, contract):
        residual = select_residual(state)
        action = choose_action(residual, state, contract)

        if action.kind == "DELEGATE":
            if depth >= contract.max_depth or not budget.can_delegate():
                state = mark_unresolved(state, residual, "delegation limit")
                continue
            child_contract = narrow_contract(contract, residual, budget)
            child_result = solve_unit(
                action.child_problem, child_contract,
                depth + 1, budget.allocate_child(), store
            )
            evidence = validate_child_result(child_result, contract)
        else:
            evidence = execute_and_validate(action, contract)

        state = update_localization(state, residual, evidence)
        store.append(episode, action, evidence, state)

    return store.close(episode, state, budget)
```

This is illustrative pseudocode. Production implementation needs explicit exception handling, deterministic budget accounting, state serialization, privacy controls, and cycle detection. Most importantly, `validate_child_result` must not treat a child's self-reported confidence as proof.

### 12.3 Start with one nested call

A useful first experiment is deliberately constrained: one parent RIFL unit may delegate **at most one** unresolved question to one child. Compare it with a flat RIFL unit under the same total token, tool, and human-review budgets. If the nested version does not improve validated outcomes, there is no reason to add more levels.

## 13. Three Experimental Families

### Experiment A — Nested PRD/ERD review

**Question:** Does bounded decomposition help identify consequential design defects faster or more reliably than a flat review?

**Tasks:** Synthetic but realistic order/payment, reservation/inventory, and authorization schema problems with seeded requirements ambiguities and independently adjudicated ground truth.

**Conditions:** (A0) fixed checklist; (A1) flat RIFL; (A2) one-level recursive RIFL; (A3) recursive RIFL with Episode Memory.

**Metrics:** validated defect recall and precision, time-to-critical-question, cost per validated defect, unnecessary delegation rate, unresolved residual disclosure, and human intervention count.

**Primary risk:** extra agents appear better merely because they receive more tokens or tests. Hold budgets constant.

### Experiment B — Cross-domain method-pattern transfer

**Question:** Can a validated question-selection pattern transfer between related but non-identical tasks?

**Training tasks:** Payment lifecycle and retry constraints. **Held-out tasks:** Inventory reservation and cancellation lifecycle, or a separately designed workflow with similar temporal multiplicity but different terminology.

**Conditions:** no memory; raw transcript retrieval; validated Method Pattern retrieval; pattern retrieval with explicit applicability checks.

**Metrics:** held-out task quality, transfer gain over matched baselines, negative-transfer frequency, number of irrelevant questions, and evidence-validation rate.

**Primary risk:** task templates accidentally leak the answer. Split by scenario structure and authorship, not just by wording.

### Experiment C — Collective relay between independent participants

**Question:** Does an evidence-bearing relay packet outperform an unstructured summary when a second researcher or agent continues a task?

**Design:** Originator solves a bounded case; receiver receives either (C0) a narrative summary, (C1) an Episode transcript, or (C2) a typed RelayPacket with evidence and boundaries. The receiver must solve a new case without access to the originator's hidden evaluation set.

**Metrics:** correct reuse, erroneous reuse, time to independent verification, audit completeness, and receiver's ability to identify limitations.

**Primary risk:** receivers may be overly influenced by authoritative-looking metadata. Include deliberately invalid and out-of-scope patterns to test rejection behavior.

## 14. Evaluation: What Would Count as Learning?

A recursive system that solves more tasks with more calls has not necessarily learned. The relevant claim is that **experience changes future method selection or adaptation in ways that improve independently evaluated outcomes**.

A conceptual net-benefit measure is:

$$
\Delta U = U(\text{held-out performance}) - \lambda C(\text{resources}) - \mu R(\text{invalid transfer})
$$

where the evaluation protocol defines utility, cost, risk, and coefficients in advance. This is a design aid, not a universal scoring law.

Minimum reporting should include:

- Task distribution, data provenance, and held-out split.
- LLM model/version, prompting conditions, tools, and resource budgets.
- Ground-truth or adjudication procedure and inter-rater disagreements.
- Number and depth of child calls; recursion termination events.
- Pattern promotion decisions and evidence quality.
- Transfer success and negative-transfer cases.
- Baseline comparisons, uncertainty intervals, and failures.

The strongest evidence is repeated improvement on previously unseen tasks at matched resource budgets, not persuasive retrospective explanations of a single successful episode.

## 15. Testable Hypotheses

**H-RML-01 — Bounded recursion:** For tasks with separable subproblems, one-level delegation improves validated issue detection per unit cost compared with flat RIFL. *Falsifier:* no improvement under matched budgets, or greater cost without better outcomes.

**H-RML-02 — Nested evidence trace:** Structured parent–child Episode links improve independent audit and error attribution compared with unstructured conversation logs. *Falsifier:* no meaningful audit gain or greater omission rates.

**H-RML-03 — Conditional transfer:** Typed Method Patterns with explicit applicability boundaries produce fewer negative transfers than raw transcript retrieval. *Falsifier:* equal or higher negative-transfer rate.

**H-RML-04 — Learning from failures:** Retaining rejected branches and failure reasons reduces repetition of previously invalid approaches on new tasks. *Falsifier:* no reduction or harmful overgeneralization.

**H-RML-05 — Governance separation:** Independent promotion gates reduce unsupported pattern promotion compared with self-certified child outputs. *Falsifier:* no reduction after accounting for extra review cost.

**H-RML-06 — Multi-scale residuals:** Explicit distinction between local, method, and workflow residuals improves localization efficiency. *Falsifier:* no gain compared with a flat residual queue.

**H-RML-07 — Relay packet utility:** Evidence-bearing RelayPackets improve receiver verification and appropriate reuse over narrative handoffs. *Falsifier:* no improvement or excessive friction.

All hypotheses are proposals requiring preregistered or at least predeclared evaluation criteria; none is claimed to have been validated in this document.

## 16. Conformance Requirements

The following are proposed checks for an experimental implementation. `MUST` indicates a requirement within this proposed SPEC-aligned prototype, not an established industry standard.

| ID | Requirement | Expected check |
|---|---|---|
| RML-C01 | Every child call has a parent episode reference | Reject orphan calls |
| RML-C02 | Child scope is narrower or explicitly justified | Reject unscoped delegation |
| RML-C03 | Depth limit is enforced | Terminate at configured maximum |
| RML-C04 | Aggregate budget cannot be exceeded by children | Deterministic budget accounting |
| RML-C05 | Every child return includes evidence status | Reject missing status |
| RML-C06 | Generated counterexamples are not auto-verified | Require independent validation |
| RML-C07 | Unresolved residuals survive parent integration | Preserve explicit leftovers |
| RML-C08 | Contradictory evidence remains visible | No silent overwrite |
| RML-C09 | Active policy and history are versioned separately | Reproduce prior decisions |
| RML-C10 | Failed branches are retained in history | Audit branch rejection |
| RML-C11 | Cycles are detected and bounded | Terminate repeated no-progress states |
| RML-C12 | Pattern promotion uses declared external gates | Reject self-certification |
| RML-C13 | Relay packets carry applicability boundaries | Reject incomplete packet |
| RML-C14 | Receiver may reject out-of-scope pattern | Record negative transfer |
| RML-C15 | Privacy classification travels with evidence | Block unauthorized disclosure |
| RML-C16 | Deprecated patterns remain traceable | Preserve provenance |
| RML-C17 | Evaluations use held-out tasks | Detect training/evaluation leakage |
| RML-C18 | Recursive and flat baselines have matched budgets | Report fair comparison |
| RML-C19 | Stop reasons are explicit | Reproduce termination |
| RML-C20 | Source citations and test artifacts are addressable | Verify evidence independently |

Conformance tests check the integrity of the prototype, not the truth of its scientific hypotheses.

## 17. Failure Analysis and Negative Results

Negative results are particularly valuable for this extension. Examples include:

- A flat RIFL loop outperforms a recursive hierarchy because delegation overhead dominates.
- Nested agents converge on the same mistaken assumption due to correlated model behavior.
- Episode Memory causes stale patterns to be reused in changing domains.
- A well-structured RelayPacket increases misplaced trust in an invalid method.
- Excessive hierarchy hides the location of the original evidence.
- A child discovers a valid counterexample, but the parent incorrectly generalizes it beyond its scope.
- A pattern performs well on a synthetic benchmark but fails under a different task distribution.

Each failure should be stored with its context, causal uncertainty, and proposed distinguishing tests. A negative result can improve method learning if it changes future selection or validation behavior; it is not automatically a success merely because it was documented.

## 18. Relationship to Existing SI Research

This extension is a proposed integration and research direction, not a claim that its component concepts were invented here.

**SIF** supplies the broader structural-intelligence framing and candidate localization mechanisms. **CDE** contributes state/delta evolution, reversible transitions, and termination concerns for recursive or loopback structures. **UCPSF** contributes explicit Control Plane and scoring governance ideas. **AQSI** motivates autonomous generation and selection of consequential questions. **OCSRE** contributes object-centric representation and structured computation interfaces. **UIERU** and **ISGFTR** motivate cross-unit relay and capability transfer. **DGML-IFL-001–006** and **SPEC-001–003** define the local method-learning concepts and proposed contracts; **EXT-001** and **EXT-002** address controller evolution and growing graphs.

The potential contribution of EXT-003 is to specify how these ideas might cooperate across nested scales while keeping claims, evidence, and authority separate. It does not establish superiority over existing hierarchical planning, workflow orchestration, program synthesis, or multi-agent systems. Those remain necessary baselines and related-work areas.

## 19. Research Roadmap

**R0 — Document and interface freeze.** Finalize recursive call/return schema, evidence status vocabulary, budgets, and stop rules. Create synthetic traces that test failure cases.

**R1 — One-level prototype.** Implement one parent and one child using the same underlying LLM, with a strict call budget and append-only Episode log. Compare against flat RIFL.

**R2 — Pattern extraction.** Extract one or two conditional question-selection patterns. Evaluate on withheld tasks; record negative transfers.

**R3 — Two-party relay.** Give a second agent or human researcher a typed RelayPacket; compare with raw transcript and summary handoffs.

**R4 — Controlled scaling.** Only if earlier evidence is positive, test additional depth, more heterogeneous units, evolving scoring, or cross-project repositories.

**R5 — RISL integration (optional).** Investigate whether a reusable Residual Intelligence Service Layer can expose nested RIFL and Relay interfaces without leaking domain authority or confidential data.

At each stage, expansion is conditional on demonstrated benefit rather than architectural ambition.

## 20. Open Questions

1. What is the smallest useful unit of method learning: question-selection policy, local RIFL loop, or multi-step method pattern?
2. How should a parent quantify the expected value of delegation without relying on uncalibrated LLM confidence?
3. When does a residual belong to a child, and when does it signal a flawed parent problem definition?
4. Which forms of evidence can be reused across tasks without violating provenance or time-validity constraints?
5. How should the system represent contradictory results from equally credible validators?
6. What is the right compression level for a Method Pattern: rule, program, graph fragment, or conditional policy?
7. Can failed Calling Paths improve future task selection without biasing the system against legitimate novel approaches?
8. How can a relay receiver verify an unfamiliar pattern at a cost lower than rediscovering it?
9. What signals should trigger pattern revocation or revalidation?
10. Does nesting improve performance only on decomposable tasks, or can it also help with problem reframing?
11. How should collective learning avoid correlated hallucinations and consensus illusions?
12. Which components should remain immutable even when Control Planes and Scoring Trees evolve?
13. What are meaningful baselines from hierarchical planning, automated theorem proving, and software verification?
14. Can RISL become a reusable service while keeping evidence and domain-specific decision authority with the caller?
15. How can we measure method-learning gain separately from larger context windows and increased inference budget?

## 21. Relay Instructions for the Next Researcher

A successor researcher should begin with the **smallest falsifiable experiment**, not a new full architecture. Recommended handoff:

1. Read DGML-IFL-004, DGML-IFL-005, SPEC-002, SPEC-003, and this extension.
2. Implement one parent and one child with a fixed maximum depth of one, a shared evaluation budget, and explicit evidence states.
3. Construct at least two task families and one held-out transfer set.
4. Preserve full nested Episode traces, including failed delegations and unresolved residuals.
5. Compare flat RIFL, recursive RIFL, and recursive RIFL plus validated pattern memory.
6. Report negative results and uncertainties before proposing additional levels or agents.
7. Package any reusable Method Pattern with applicability boundaries, validation results, and a revocation mechanism.

A relay recipient should be able to reconstruct **what was attempted, what was observed, what was inferred, what remains unknown, and which future test would distinguish the alternatives**.

## 22. Conclusion

Recursive Method Learning is a promising organizational hypothesis: a method-learning unit may serve as a bounded component of a larger method-learning system, while validated Method Patterns may be relayed across tasks and participants. The central challenge is not recursion itself. It is maintaining meaningful interfaces, reliable evidence, reversible and auditable state transitions, finite execution, and defensible transfer boundaries as scale increases.

The practical research principle is:

> **Nest only when decomposition helps. Delegate with a contract. Verify at the boundary. Preserve the Calling Path. Transfer patterns with evidence and limits. Claim learning only when future tasks improve.**

For DGML-IFL, the first useful demonstration may be no more than one consequential question delegated to one bounded child unit and then reused appropriately in a second, unseen task. If that small experiment works, further growth has a foundation. If it does not, the negative result is itself an important localization of the research problem.

---

## Appendix A — Minimal Nested Episode Example

```json
{
  "episode_id": "ep-parent-001",
  "unit_id": "prd-erd-review",
  "parent_episode_id": null,
  "scope": "order-payment cardinality review",
  "residual": "assumed one-to-one order/payment relation",
  "delegations": [
    {
      "child_episode_id": "ep-child-001",
      "child_unit_id": "payment-lifecycle-rifl",
      "question": "Can retries, partial captures, or refunds create multiple payment records?",
      "budget": {"max_steps": 4, "max_depth": 0},
      "result_status": "UNRESOLVED",
      "evidence_refs": [],
      "next_required_test": "confirm payment lifecycle requirements"
    }
  ],
  "parent_decision": "DEFER_CARDINALITY_DECISION",
  "evidence_status": "NOT_VERIFIED",
  "method_pattern_status": "CANDIDATE",
  "note": "Synthetic illustration; no claim of verified production behavior"
}
```

## Appendix B — Relay Acceptance Checklist

- [ ] Pattern ID and version are present.
- [ ] Source Episode and provenance are resolvable.
- [ ] Applicability and non-applicability conditions are explicit.
- [ ] Evidence status is distinguishable from model-generated rationale.
- [ ] Required receiver-side tests are stated.
- [ ] Privacy and license constraints are respected.
- [ ] Evaluation baseline and task distribution are recorded.
- [ ] Negative transfer and rollback paths are available.
- [ ] Receiver acceptance is independently recorded.
- [ ] No claim of validated method learning exceeds observed evidence.

## Appendix C — Proposed Artifact Set for Future Relay

```text
recursive-method-learning/
├── contracts/
│   ├── method-learning-unit.schema.json
│   ├── child-invocation.schema.json
│   └── relay-packet.schema.json
├── examples/
│   ├── nested-erd-episode.jsonl
│   ├── candidate-pattern.yaml
│   └── negative-transfer-case.json
├── experiments/
│   ├── flat-vs-nested.md
│   ├── cross-task-transfer.md
│   └── relay-packet-evaluation.md
└── validation/
    ├── conformance-checklist.md
    └── held-out-results-template.md
```

These are suggested future assets, not files claimed to exist in the v0.1.0 repository.

---

**Citation note:** Cite this extension as a research proposal by Sizhe Tan & GPT-Obot (2026), DGML-IFL v0.1.0. External related-work comparisons should be added and verified before claims of novelty or superiority are made.
