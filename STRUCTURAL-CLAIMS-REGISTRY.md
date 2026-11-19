# STRUCTURAL-CLAIMS-REGISTRY — Structural Claims, Dependencies, Falsifiers, and Governance for DGML-IFL

**Project:** DGML-IFL — Dynamic and Growing Method Learning through Iterative Falsification and Localization  
**Version:** 0.1.0 (structural research registry; not an empirical results report)  
**Status:** Draft / Spec-First / Conformance Before Runtime / Explicit Leftover  
**Authors:** Sizhe Tan & GPT-Obot  
**License:** Apache-2.0  
**Repository location:** `STRUCTURAL-CLAIMS-REGISTRY.md`  
**Companions:** [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md) · [TESTABLE-HYPOTHESES](TESTABLE-HYPOTHESES.md) · [VALIDATION-ROADMAP](VALIDATION-ROADMAP.md) · [OPEN-QUESTIONS](OPEN-QUESTIONS.md) · [BASELINES-AND-RELATED-WORK](BASELINES-AND-RELATED-WORK.md)

---

## Abstract

This registry isolates the **structural assertions** in DGML-IFL: which objects exist as research constructs, which typed relationships are proposed, which invariants should hold, what dependencies must be satisfied, and what observations would refute a claimed mechanism or its practical value. It cross-references the 28 claims (C-001–C-028) in `CLAIMS-AND-EVIDENCE.md` and the 22 hypotheses (H-001–H-022) in `TESTABLE-HYPOTHESES.md`. Its purpose is not to multiply claims; it is to expose their structure, falsification conditions, and promotion gates. No prototype, successful experiment, or transferable learning result is implied by this document.

**Release discipline:** A specified structure is a proposal, a conformant implementation is an implementation result, and a demonstrated performance improvement is an empirical result. None substitutes for the next.

## 1. What Counts as a Structural Claim?

A structural claim specifies an object, relation, invariant, transition, interface, or dependency that can be inspected independently of rhetorical description. Structural claims can be **definitional (D)**, **mathematical/conditional (M)**, or **empirical hypotheses (H)**. An assertion may have a formally specified part and an unvalidated effectiveness part; the registry tracks these separately. A syntactically valid Method Episode does not demonstrate that episode memory improves later task outcomes.

| Dimension | Registry requirement | Example |
|---|---|---|
| Object | Type, identifier, lifecycle, owner | Method Episode with immutable source references |
| Relation | Source, target, direction, preconditions | Question targets a localized Residual |
| Invariant | What must remain true after a transition | A revoked pattern cannot remain silently promoted |
| Dependency | Prerequisite claim, contract, or evidence gate | Relay requires interpretable evidence and scope |
| Falsifier | Specific contradiction or measured failure | No held-out gain against capacity-matched memory |
| Evidence | Artifact, independent evaluator, gate | Registered test plus frozen evaluation set |

## 2. Epistemic Status and Evidence Gates

**Current state:** all 28 claims below are registered as proposed constructs, conditional propositions, or untested effectiveness hypotheses. Mathematical statements may be supported by explicit assumptions and derivations; no project-wide runtime or experimental efficacy is asserted. The `CLAIMS-AND-EVIDENCE.md` ledger is authoritative for claim status and permitted public wording.

- **G0 — Defined:** Versioned scope, contract, falsifier, baseline and acceptance rule.
- **G1 — Conformant:** Runnable contract checks, auditability, termination and negative-path handling.
- **G2 — Local effectiveness:** Registered matched-budget, independently judged task comparison.
- **G3 — Method adaptation:** Held-out later-task improvement with frozen policy and memory controls.
- **G4 — Independent transfer:** Recipient replication with scope, provenance and revocation.
- **G5 — Service/operational:** Cross-domain deployment with adapter cost, safety and monitoring.

**Promotion rule:** do not promote an H-type claim because its interface is specified. Do not promote a transfer claim because an originating laboratory reports a local gain. Null and negative results remain first-class evidence.

## 3. Structural Object and Relationship Inventory

| Object / interface | Required semantics | Forbidden conflation | Principal source |
|---|---|---|---|
| TaskScope | Problem boundary, permitted actions, budget, stop condition | Unbounded instruction to optimize everything | SPEC-001 / SPEC-002 |
| Residual | Observed discrepancy with source and uncertainty | Unsupported intuition presented as a fact | Research 004 |
| Localization | Target region, assumptions, alternatives, confidence | Proof of causal origin | Research 004 |
| Question | Decision target, discriminating outcomes, cost | Evidence of its own answer | EXT-004 |
| Evidence | Origin, timestamp, independence, verification state | LLM-generated candidate treated as observed truth | SPEC-002 |
| Decision | Authorized action and stated evidence threshold | Autonomous mutation of ground truth | SPEC-002 |
| Method Unit | Typed capability with input/output and limits | Universal method without scope | SPEC-001 |
| Method Graph | Versioned directed graph of candidate method relations | A single historical execution trace | EXT-002 |
| Calling Path | Ordered, context-bound executed/considered transitions | Whole Method Graph | Research 005 |
| Method Episode | Auditable state, path, evidence, outcome and failure record | Validated reusable method | SPEC-003 |
| Method Pattern | Scoped abstraction supported by repeated validation | One anecdotal successful episode | Research 005 |
| Control Plane | Policy choosing methods, budgets and stop conditions | Unreviewable final authority | EXT-001 |
| Scoring Tree | Versioned criteria, calibration and evaluation rules | Ground truth defined by self-scoring | EXT-001 |
| RelayPacket | Method, evidence, scope, versions, limits, revocation | Copy/paste as successful transfer | EXT-003 |
| RISL | Service boundary for residual/question/evidence/episode operations | An independently validated general intelligence service | EXT-005 |

**Minimal causal proposal (not a proven causal graph):** `TaskScope → Residual → Localization → Question → Evidence → Decision → Method Episode → Candidate Method Pattern → Independent Validation → Relay`. A `Control Plane` selects and budgets transitions; `Method Graph` records available relations; `Calling Path` records what actually occurred. Each arrow is a contract to test, not an established effect size.

## 4. Master Structural Claims Ledger (C-001–C-028)

The IDs deliberately reuse the authoritative claim ledger. `D`, `M`, and `H` indicate the **primary structural character** of the assertion, not a claim that the associated system has passed tests. Dependencies are conceptual prerequisites; they are not evidence of empirical causation.

| Claim | Structural family | Kind | Structural assertion | Dependencies | Decisive challenge / falsifier |
|---|---|---|---|---|---|
| [C-001](CLAIMS-AND-EVIDENCE.md) | S-FOUNDATION | D | Outcome-based learning definition | None | Definition is too broad to discriminate learning from extra compute |
| [C-002](CLAIMS-AND-EVIDENCE.md) | S-RIFL | D | Typed and bounded RIFL transition graph | C-001 | A legal transition lacks provenance or termination |
| [C-003](CLAIMS-AND-EVIDENCE.md) | S-RIFL | H | Residual-localization-to-verified-defect edge | C-002 | No incremental defect yield after equal-cost controls |
| [C-004](CLAIMS-AND-EVIDENCE.md) | S-QUESTION | H | Question selection over undirected questioning | C-002 | No decision gain after controlling for question count and cost |
| [C-005](CLAIMS-AND-EVIDENCE.md) | S-EVIDENCE | H | Evidence-gated falsification transition | C-002 | Calibration or unsupported-promotion rate fails to improve |
| [C-006](CLAIMS-AND-EVIDENCE.md) | S-MEMORY | D | Graph/path/episode/pattern type separation | C-001, C-002 | Different objects are conflated or provenance is erased |
| [C-007](CLAIMS-AND-EVIDENCE.md) | S-MEMORY | H | Calling Path memory to future method selection | C-006 | Path memory loses to capacity-matched answer memory |
| [C-008](CLAIMS-AND-EVIDENCE.md) | S-MEMORY | H | Negative-branch memory to error avoidance | C-006 | Stored failures cause repetition or harmful over-pruning |
| [C-009](CLAIMS-AND-EVIDENCE.md) | S-RELAY | H | Validated pattern to scoped transfer | C-006, C-016 | Independent recipients cannot reproduce any gain |
| [C-010](CLAIMS-AND-EVIDENCE.md) | S-GROWTH | H | Budgeted graph edit and complexity control | C-002, C-006 | Growth fails to improve cost-adjusted held-out outcomes |
| [C-011](CLAIMS-AND-EVIDENCE.md) | S-CONTROL | D | Versioned reversible control-plane edit | C-002 | Edit is not auditable, reversible, or semantically valid |
| [C-012](CLAIMS-AND-EVIDENCE.md) | S-CONTROL | H | Independent evaluation of controller evolution | C-011 | Self-score improves but external frozen judge does not |
| [C-013](CLAIMS-AND-EVIDENCE.md) | S-BRIDGE | H | LLM capability plus explicit SI scaffold | C-002 | Equal-budget LLM-only control matches or exceeds scaffold |
| [C-014](CLAIMS-AND-EVIDENCE.md) | S-BRIDGE | D | Implicit/explicit interface as an operational construct | C-001 | Architecture assumes unverifiable claims about model internals |
| [C-015](CLAIMS-AND-EVIDENCE.md) | S-RECURSION | H | Contracted recursive decomposition | C-002, C-011 | Recursive overhead dominates or creates invalid subgoals |
| [C-016](CLAIMS-AND-EVIDENCE.md) | S-RELAY | D | Evidence- and scope-bearing RelayPacket | C-006 | Receiver cannot interpret version, scope, or revocation |
| [C-017](CLAIMS-AND-EVIDENCE.md) | S-SERVICE | D | RISL service boundary and typed contracts | C-002, C-016 | Service mutates authoritative state without permission |
| [C-018](CLAIMS-AND-EVIDENCE.md) | S-SERVICE | H | Reusable residual service across domains | C-017 | Adapter/audit cost erases cross-domain benefit |
| [C-019](CLAIMS-AND-EVIDENCE.md) | S-REPRESENTATION | M | Coarse count as lossy compression of composition | None | Chosen coarse statistic is sufficient for tested endpoint |
| [C-020](CLAIMS-AND-EVIDENCE.md) | S-REPRESENTATION | M | Exchangeability conditional-independence invariant | None | Counterexample violates the declared exchangeability assumption |
| [C-021](CLAIMS-AND-EVIDENCE.md) | S-REPRESENTATION | H | Pattern discovery with explicit information null | C-019, C-020 | Claimed gain disappears against exact-composition baseline |
| [C-022](CLAIMS-AND-EVIDENCE.md) | S-CASE | H | Time-valid model-falsification pipeline | C-002 | Walk-forward net-of-cost robustness fails or leaks future data |
| [C-023](CLAIMS-AND-EVIDENCE.md) | S-QUESTION | H | Meta-learning the question-selection policy | C-004, C-006 | Frozen learned policy does not generalize to unseen tasks |
| [C-024](CLAIMS-AND-EVIDENCE.md) | S-GROWTH | H | Learned no-growth and pruning policy | C-010 | Pruning discards necessary branches or saves no cost |
| [C-025](CLAIMS-AND-EVIDENCE.md) | S-RESIDUAL | H | Task-level versus method-level residual taxonomy | C-002 | Annotators cannot agree or taxonomy has no predictive utility |
| [C-026](CLAIMS-AND-EVIDENCE.md) | S-RELAY | D | Revocable and boundary-governed transfer | C-016 | Invalidated pattern remains promoted at downstream receiver |
| [C-027](CLAIMS-AND-EVIDENCE.md) | S-ROADMAP | D | Minimal-first staged evidence program | C-002, C-006 | Milestones require unbuilt dependencies or cannot be audited |
| [C-028](CLAIMS-AND-EVIDENCE.md) | S-SYSTEM | H | Compositional growing method-learning architecture | C-007, C-010, C-012, C-016 | Combined system adds complexity without future-task benefit |

## 5. Structural Families and Boundary Invariants

### 5.1 Residual-driven localization loop (`S-RIFL`)

**Invariant:** Every promoted decision is linked to a scoped residual, a discriminating question, and independently checked evidence; unresolved states remain unresolved.

**Critical failure:** An LLM assertion is treated as verified without external support; an iteration cannot terminate.

### 5.2 Question choice as a controlled intervention (`S-QUESTION`)

**Invariant:** Question scores are versioned and evaluated against realized decision consequences, not only verbal plausibility.

**Critical failure:** Longer question lists win only because of larger budgets.

### 5.3 Method graph, path, episode, and pattern separation (`S-MEMORY`)

**Invariant:** A path has ordered events; an episode includes scope, outcome and provenance; a pattern carries a generalization claim plus limits.

**Critical failure:** A graph edge or one successful episode is silently promoted to a validated pattern.

### 5.4 Bounded graph evolution and no-growth choice (`S-GROWTH`)

**Invariant:** Each structural edit has a budget, precondition, semantic contract, independent test, and rollback route.

**Critical failure:** Graph size grows while cost-adjusted held-out outcomes stagnate.

### 5.5 Evolving controller under external evaluation (`S-CONTROL`)

**Invariant:** Controller candidates cannot rewrite the frozen acceptance metric for their own promotion.

**Critical failure:** Self-scoring policy changes look good only under the new self-selected judge.

### 5.6 Recursive delegation with contract boundaries (`S-RECURSION`)

**Invariant:** Each child invocation has scope, budget, typed output, termination and parent-side verification.

**Critical failure:** Circular delegation or subtask drift causes unbounded work.

### 5.7 LLM implicit capability to explicit SI interface (`S-BRIDGE`)

**Invariant:** External behaviors may be studied without claiming access to or proof of the LLM’s internal learning mechanism.

**Critical failure:** Performance differences are explained solely by extra tokens or tools.

### 5.8 Pattern discovery under sufficient-statistic constraints (`S-REPRESENTATION`)

**Invariant:** For ideal exchangeable draws, exact remaining composition is sufficient for next-card probabilities; order patterns cannot create new conditional signal.

**Critical failure:** A pattern appears predictive only due to leakage, selection or an incomplete baseline.

### 5.9 Collective Relay as scoped evidence transfer (`S-RELAY`)

**Invariant:** Receiving parties must retain origin, limits, versions, failures and revocation, then independently test transfer.

**Critical failure:** A stale or revoked pattern is reused as if currently validated.

### 5.10 RISL as a bounded service interface (`S-SERVICE`)

**Invariant:** Service proposals are non-authoritative until authorized; evidence and scope travel with each request/response.

**Critical failure:** An adapter bypasses provenance or modifies client state without authorization.

## 6. Structural Dependency Map and Critical Paths

```text
TaskScope + evidence contract
  └─ C-002 RIFL loop
       ├─ C-003/C-004/C-005 local residual/question/evidence hypotheses
       ├─ C-006 typed path/episode/pattern representations
       │    ├─ C-007/C-008 memory and failed-branch experiments
       │    └─ C-016 RelayPacket contract ─ C-009/C-026 transfer governance
       ├─ C-010 graph growth ─ C-024 no-growth learning
       ├─ C-011 versioned controller ─ C-012 independent evolution test
       ├─ C-023 learned question policy
       └─ C-017 RISL interface ─ C-018 multi-domain effectiveness

Independent CASE-002 mathematical checks: C-019/C-020 → C-021
Integration hypothesis: C-028 depends on verified components, not their mere existence.
```

**Critical path A — evidence validity:** C-002 → C-005 → trustworthy episode claims. **Critical path B — learning rather than storage:** C-006 → C-007 → H-005 → G3. **Critical path C — growth rather than complexity:** C-010 → C-024 → cost-adjusted G3. **Critical path D — transferable method:** C-016 → C-009 → H-015 → G4. **Critical path E — service value:** C-017 → C-018 → G5. Do not advance a downstream empirical conclusion before its upstream evidence is available.

## 7. Crosswalk: Structural Claims, Hypotheses, and Experiments

| Hypothesis | Structural claims | Decisive experiment | Minimum claim gate |
|---|---|---|---|
| H-001 | C-002,C-003 | Matched-budget verified-defect yield | G2 |
| H-002 | C-004 | One consequential question vs unrestricted question volume | G2 |
| H-003 | C-005 | Falsification, calibration and harmful churn | G2 |
| H-004 | C-005 | Independent evidence-gate audit | G2 |
| H-005 | C-006,C-007 | Capacity-matched path vs answer-only memory | G3 |
| H-006 | C-008 | Failed-branch preservation on later tasks | G3 |
| H-007 | C-009 | Validated patterns vs unfiltered heuristics | G4 |
| H-008 | C-001,C-028 | Frozen-policy longitudinal later-task evaluation | G3 |
| H-009 | C-010 | Bounded vs unbounded method graph | G3 |
| H-010 | C-010 | Servo-branching allocation ablation | G2/G3 |
| H-011 | C-011,C-012 | Frozen external judge of evolving controller | G3 |
| H-012 | C-011 | Semantic-contract violation and rollback tests | G1 |
| H-013 | C-013,C-014 | Equal-budget LLM-only vs explicit SI scaffolding | G2 |
| H-014 | C-015 | Recursive vs flat by prespecified task strata | G2 |
| H-015 | C-009,C-016,C-026 | Independent recipient RelayPacket replication | G4 |
| H-016 | C-017,C-018 | RISL multi-domain adapter-cost study | G5 |
| H-017 | C-003 | Blind PRD/ERD hidden-requirement study | G2 |
| H-018 | C-019,C-020,C-021 | Exact-composition conditional null and positive controls | G2 |
| H-019 | C-022 | Walk-forward investment robustness net of costs | G2/G3 |
| H-020 | C-004,C-023 | Frozen learned question policy on unseen tasks | G3 |
| H-021 | C-010,C-024 | No-growth policy cost-effectiveness ablation | G3 |
| H-022 | C-025 | Residual taxonomy agreement and utility | G2 |

## 8. Case-Specific Structural Stress Tests

### 8.1 CASE-001: PRD/ERD engineering meetings

**Stress:** Can the loop expose a missing requirement or data constraint without treating generated speculation as a verified defect? A positive result requires blinded expert review, comparable human and LLM budgets, predeclared defect taxonomy, and evidence-linked episodes. A negative result includes plausible-sounding but non-actionable questions, repeated questioning, or inflated defect counts. Primary claims: C-002–C-005, C-007, C-023.

### 8.2 CASE-002: Card Counting → Patterns Counting method discovery

**Stress:** Can iterative falsification discover when a coarse count loses relevant composition information while refusing false discoveries from historical order under ideal exchangeability? Under a uniformly randomized finite deck with known exact remaining composition `R`, the next-card probability is `P(next rank = r | R, observed order) = R_r / sum_j R_j`. Thus order-based patterns add no conditional predictive information in that null model. A richer representation can still recover information lost by a coarse count, support decision approximation, or identify genuinely nonexchangeable dynamics—each requires a separate test. Primary claims: C-019–C-021. Never use unrevealed future-card data.

### 8.3 CASE-003: investment model iterative falsification

**Stress:** Does the model change improve time-valid, walk-forward robustness rather than retrospectively explain selected outcomes? Require point-in-time features, pre-registered hypotheses, turnover and costs, multiple-testing safeguards, realistic capacity constraints, and comparison against simple frozen models. No implied guarantee of market outperformance. Primary claim: C-022.

## 9. Structural Counterexamples and Negative Controls

| Control | What it attacks | Required response |
|---|---|---|
| Hallucinated source | Evidence provenance | Mark candidate/unverified; prevent promotion |
| Question without discriminating outcomes | Question scoring | Reject as non-testable or revise |
| Longer-context-only advantage | Path memory | Equalize token and storage budgets |
| Graph growth with no value | Growth hypothesis | Stop/prune, preserve failure episode |
| Controller rewrites its score | Self-evaluation | Freeze external judge; reject policy |
| Order-pattern gain under exchangeability | Representation sufficiency | Audit leakage and exact-composition baseline |
| Temporal leakage in investment study | Time-valid evidence | Invalidate affected experiment |
| Relay without scope or revocation | Collective governance | Reject packet or quarantine method |
| Cross-domain service with huge adapter cost | RISL effectiveness | Report total cost; downgrade claim |
| One lucky run | Experimental inference | Replicate with seeds and independent data |

## 10. Registry Governance: States and Change Operations

**States:** `PROPOSED → SPECIFIED → CONFORMANT → LOCALLY_SUPPORTED → ADAPTATION_SUPPORTED → TRANSFER_SUPPORTED → OPERATIONALLY_SUPPORTED`; independent orthogonal flags: `CONTESTED`, `REFUTED`, `REVOKED`, `SUPERSEDED`. These are process states, not automatically conferred achievement badges. A claim can remain `SPECIFIED` indefinitely. Mathematical propositions require explicit assumption tracking rather than being scored by the same empirical ladder as effectiveness claims.

**Allowed operations:** `REGISTER`, `CLARIFY`, `SPLIT`, `LINK_DEPENDENCY`, `ATTACH_EVIDENCE`, `CHALLENGE`, `PROMOTE`, `DOWNGRADE`, `REVOKE`, `SUPERSEDE`. Every change records a timestamp, author/reviewer, reason, artifact reference, and prior state. No deletion of refuted claims or failed paths; retain them as discoverable negative evidence.

**Independent-judge invariant:** the method that proposes an improvement must not be the sole authority promoting that improvement. If a claim changes scope, restart the relevant evidence check; evidence for a narrow task is not inherited by a broader claim.

## 11. Machine-Readable Claim Record (Illustrative)

```yaml
structural_claim_id: C-007
family: S-MEMORY
claim_kind: empirical_hypothesis
version: 0.1.0
status: PROPOSED
statement: >-
  Calling Path memory may improve later-task method selection
  beyond answer-only memory under capacity-matched evaluation.
depends_on: [C-006]
hypotheses: [H-005]
source_artifacts:
  - research/DGML-IFL-005-Method-Episodes-Calling-Paths-and-Memory.md
  - specs/SPEC-003-Method-Episode-and-Validation-Contract.md
required_gate: G3
experiment:
  primary_endpoint: held_out_method_selection_quality
  baseline: capacity_matched_answer_only_memory
  controls: [same_model, same_tasks, same_budget, independent_judge]
  preregistration: pending
evidence_records: []
negative_results: []
revocation_status: not_applicable
permitted_public_wording: proposed_and_testable
```

This example is a **schema illustration**, not an experimental result or a completed registration. Evidence pointers must resolve to immutable artifacts before any promotion.

## 12. Conformance Requirements for a Future Registry Runtime

- **SCR-T01:** Every structural claim ID is unique and immutable across versions.
- **SCR-T02:** Every empirical claim links to at least one testable hypothesis or states why it does not.
- **SCR-T03:** Every dependency resolves to a known claim and the graph has no unreviewed circular prerequisite.
- **SCR-T04:** Every claim identifies its kind: definitional, conditional mathematical, or empirical.
- **SCR-T05:** Every claim states assumptions and scope; broadening scope invalidates automatic evidence inheritance.
- **SCR-T06:** Every effectiveness claim has a falsifier and a cost-matched baseline.
- **SCR-T07:** Every evidence record includes source, timestamp, evaluator, version, and validation state.
- **SCR-T08:** Unverified LLM-generated statements cannot satisfy an evidence gate.
- **SCR-T09:** A G1 conformance test cannot auto-promote a claim to G2 effectiveness.
- **SCR-T10:** No self-scoring controller may change its own promotion judge during evaluation.
- **SCR-T11:** Method Graph, Calling Path, Method Episode, and Method Pattern use distinct identifiers.
- **SCR-T12:** Failed branches and negative outcomes are retained with provenance.
- **SCR-T13:** Revoked patterns are blocked from silent downstream reuse.
- **SCR-T14:** RelayPacket validation includes scope, license, version and revocation semantics.
- **SCR-T15:** CASE-002 exchangeability null rejects spurious order-based predictive gain.
- **SCR-T16:** CASE-003 time-split tests reject features unavailable at decision time.
- **SCR-T17:** Every structural edit has a rollback or explicit irreversibility rationale.
- **SCR-T18:** Conformance logs report both passes and failures, not pass counts alone.
- **SCR-T19:** Cross-task transfer claims require independent receiving-side tests.
- **SCR-T20:** All registry changes preserve prior versions and a human-readable change rationale.

## 13. Prioritized Validation Queue

| Priority | Structural target | Test | Go/no-go decision |
|---|---|---|---|
| P0 | C-002/C-005 | Minimal RIFL loop and evidence-state conformance | No efficacy claim before G1 |
| P0 | C-007 | Calling Path vs answer-only memory on held-out tasks | Do not scale memory architecture without incremental value |
| P0 | C-019–C-021 | Exact-composition and exchangeability null checks | Reject pattern claims that fail sufficient-statistic controls |
| P1 | C-003/C-004 | Blind PRD/ERD defect and question-value trial | Continue only if cost-adjusted gain survives |
| P1 | C-010/C-012 | Graph-growth and independent-controller ablations | Freeze/rollback harmful edits |
| P2 | C-009/C-026 | Recipient-side RelayPacket replication | Do not claim transfer on packet delivery alone |
| P2 | C-017/C-018 | RISL service pilot including adapter/audit costs | No service efficacy claim before operational evidence |
| P3 | C-022 | Walk-forward investment robustness | No financial claims from in-sample or synthetic outcomes |

## 14. Interface with Other Repository Documents

| Companion | Authority | Relationship |
|---|---|---|
| CLAIMS-AND-EVIDENCE.md | Claim wording, status, evidence rules | This file mirrors C-IDs and adds structural dependency/falsifier views |
| TESTABLE-HYPOTHESES.md | H-001–H-022 experimental hypotheses | This file links structural invariants to hypotheses |
| VALIDATION-ROADMAP.md | G0–G5 and staged experiments | This file names prerequisite gates and critical paths |
| OPEN-QUESTIONS.md | Unresolved questions | This file converts open questions into falsifiers and dependencies |
| BASELINES-AND-RELATED-WORK.md | Fair controls and scholarly positioning | This file must not imply novelty without comparison |
| SPEC-001–003 | Typed kernel, loop and episode contracts | Future runtime conformance depends on these specifications |
| CASE-001–003 | Domain-specific stress tests | No single case licenses a universal conclusion |
| EXT-001–005 | Proposed evolvable subsystems | Subsystem designs require separate validation |

## 15. Explicit Leftovers and Open Questions

- No runnable reference implementation or complete automated claim-registry validator is supplied here.
- No independent experimental dataset, preregistered results, confidence intervals, or effect sizes are reported.
- The minimal causal semantics of “method learning” versus ordinary task-specific adaptation remain under investigation.
- The cost of preserving full Calling Paths versus compressed sufficient episode summaries has not been established.
- Question-value calibration, evidence independence, and counterexample quality require operational measurement.
- General-purpose structural graph edits and recursive delegation may create new failure modes.
- Cross-agent Relay compatibility, privacy, licensing, and revocation protocols require real recipient testing.
- The boundaries between domain-specific residual adapters and shared RISL abstractions are unverified.
- Literature novelty and citations require ongoing verification against current external work.
- Any later evidence must be added with provenance and must trigger downstream dependency review when it changes a foundational claim.

## 16. Conclusion

DGML-IFL should grow by **validated structural distinctions**, not by accumulating architectural vocabulary. The registry’s most consequential question is whether the preserved path of residual localization, consequential questioning, falsification and revision improves later method choice under independent, cost-matched evaluation. If it does not, the claim and the architecture must be narrowed accordingly. A well-governed structural registry makes such negative findings usable: the failed branch becomes evidence for the next method-learning episode rather than something to conceal.

---

## Document Governance

- **Maintainers:** Sizhe Tan & GPT-Obot.
- **Version:** 0.1.0 — initial structural claims register, aligned with C-001–C-028 and H-001–H-022.
- **License:** Apache-2.0.
- **Update policy:** preserve claim IDs; version all edits; keep refutations, scope restrictions and revoked dependencies discoverable; do not change empirical status without auditable independent evidence.
- **Disclaimer:** Research proposal and validation framework; not a demonstrated AI system, investment recommendation, or evidence of universal method learning.
