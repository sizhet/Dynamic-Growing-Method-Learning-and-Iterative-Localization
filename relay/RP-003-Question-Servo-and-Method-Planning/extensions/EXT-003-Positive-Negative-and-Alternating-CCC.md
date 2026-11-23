# EXT-003 — Positive, Negative, and Alternating CCC

**RP-003: Question Generation, Intelligence Servo, and Two-Stage Method Planning**  
**Version:** 0.1.0 (research draft)  
**Status:** Candidate structural operators; not an empirically validated universal algorithm  
**Authors:** Sizhe Tan & GPT-Obot  
**Date:** 2026-11-22

## Abstract

This extension proposes a deliberately small operator family for candidate-space convergence and control (CCC) in method learning: **Positive CCC** (cross-perspective conjunction or conjugation of supporting evidence), **Negative CCC** (counterexample-guided exclusion or *skirt trimming*), and **Alternating CCC** (iterated support, falsification, and relocalization). It distinguishes hard constraints from weak evidence, preserves the scope and provenance of every exclusion, and treats failure as a source of reusable method-boundary knowledge. The goal is not to assert that exclusion is mathematically identical to Unaligned AND. Rather, the goal is to test whether both can be exposed through a common candidate-refinement interface while retaining distinct semantics. The immediate RP-003 deliverable is a bounded, inspectable CCC loop integrated with Servo search and the two-stage planning process.

## 1. Motivation and research boundary

A method-learning system rarely selects a method from a complete, perfectly aligned set of observations. Requirements may be partial; perspectives may use incompatible features; examples may support only local claims; and a promising method may fail under a narrow constraint. Purely positive matching over-recommends attractive candidates. Purely negative pruning can discard transferable ideas. RP-003 therefore explores three complementary refinement modes.

**In scope for the MVP:** candidate identifiers; positive/negative evidence records; scope-aware filtering; ranked alternatives; bounded iteration; explicit trace of why a candidate survives, is penalized, or is excluded; comparison with simple baselines.

**Out of scope for the MVP:** universal logical calculus; fully automated ontology alignment; unrestricted autonomous method evolution; global optimality claims; automatic promotion of a learned exclusion into a permanent rule.

## 2. Terminology

- **Candidate:** a method, operation, plan fragment, transition template, or hypothesis under consideration.
- **Perspective:** a specified way to represent or measure the task and candidate (e.g., feasibility, cost, safety, robustness).
- **Positive evidence:** observation supporting suitability within a declared context.
- **Negative evidence:** observation contradicting suitability or establishing a violation within a declared context.
- **Residual:** an unresolved discrepancy, missing prerequisite, contradictory observation, or unexplained failure; its organizational ownership is deliberately unspecified.
- **Localization:** narrowing a finding to a candidate, operation, condition, parameter region, or perspective rather than generalizing indiscriminately.
- **CCC:** here, a proposed **candidate-space convergence and control** interface; its relationship to earlier uses of CCC and Unaligned AND remains a formalization task.

## 3. Three candidate refinement operators

### 3.1 Positive CCC: cross-perspective support

For a candidate universe \(\Omega\) and hard support sets \(S_i\), a simple conjunction is:

\[
\Omega_{+}=\bigcap_{i=1}^{m} S_i.
\]

This is only a useful special case. Unaligned perspectives often require mapping \(\phi_i\) into a shared comparison frame, preserving uncertainty and provenance. In the soft-evidence case, use a candidate score \(s_{+}(c\mid q,p_i)\) rather than claiming a Boolean intersection. A positive score does **not** establish causal transferability or execution success.

### 3.2 Negative CCC: scoped exclusion (*skirt trimming*)

For verified hard-invalid regions \(E_j\):

\[
\Omega_{-}=\Omega\setminus\bigcup_{j=1}^{n} E_j.
\]

But a failed instance usually supports only a *scoped* statement: “candidate \(c\) fails when prerequisite \(r\) is absent under context \(k\).” It does not establish that \(c\) is globally invalid. Therefore each negative record MUST state its target, scope, evidence, and validation status. Unverified counterexamples cause penalties or requests for tests, not permanent deletion.

### 3.3 Alternating CCC: support → falsification → relocalization

A bounded loop alternates retrieval of promising candidates with adversarial checks and localization of discovered failures:

\[
C_{t+1}=\operatorname{Refine}(C_t,E_t^{+},E_t^{-},P_t,B_t).
\]

Here \(P_t\) is the active perspective set and \(B_t\) the remaining budget. Refinement may **re-rank, split, relax, exclude, or restore** candidates. This is not necessarily a monotonically shrinking set: perspective changes or corrected evidence may reintroduce a candidate. All such changes should be logged.

## 4. Important mathematical distinction

Positive conjunction and negative exclusion can be composed in a hard-constraint model:

\[
\Omega^*=\left(\bigcap_i S_i\right)\setminus\left(\bigcup_j E_j\right).
\]

However, **Negative CCC is not automatically a special case of Unaligned AND**. Unaligned AND may denote alignment of multiple supporting constraints, whereas exclusion uses refutation, complement, or incompatibility. RP-003 proposes a *shared interface*, not an unproven equivalence theorem. Formal equivalence requires separately stated semantics and proof.

Weak evidence additionally invalidates naive set subtraction: a single noisy negative report should not erase multiple independent positive observations. Hard feasibility checks must remain separate from probabilistic or heuristic rankings.

## 5. Evidence record: minimal contract

```yaml
id: EV-017
polarity: negative               # positive | negative | mixed
candidate_id: METHOD-04
claim: "Operation violates capacity constraint"
perspective: capacity-feasibility
scope:
  task_family: small-vehicle-routing
  condition: "demand > capacity"
evidence_type: executable-test   # observation | test | proof | simulation | judgment
source_ref: CASE-009
validation: confirmed            # proposed | checked | confirmed | disputed
strength: 1.0                    # optional calibrated value, not truth probability
observed_at: 2026-11-22
```

The record should not be promoted to a universal rule unless the evidence supports that scope. Preserve the original evidence even when later overturned; append a superseding record instead of silently rewriting history.

## 6. Candidate state and update actions

Recommended candidate states: `active`, `needs-probe`, `conditionally-excluded`, `hard-excluded`, `reinstated`. A candidate can be hard-excluded **only within a defined scope** by a verified hard constraint. The controller can take one of these actions:

| Action | Trigger | Trace requirement |
|---|---|---|
| `support` | compatible positive evidence | which evidence and perspective |
| `penalize` | uncertain or partial contradiction | uncertainty and scope |
| `probe` | high-value unresolved discrepancy | proposed test and cost |
| `split` | mixed results across contexts | resulting context partitions |
| `exclude` | confirmed scoped hard violation | rule, evidence, scope |
| `reinstate` | correction, new context, or failed exclusion | reason and prior decision |
| `stop` | budget exhausted or sufficient validated plan | stopping criterion |

## 7. Servo integration

Servo receives the current question, candidate set, evidence records, search budget, and perspective configuration. It may request new evidence or change perspective/granularity, but it must return an inspectable decision trace. A minimal API sketch:

```python
refine_candidates(
    question, candidates, evidence,
    perspectives, budget, policy
) -> {
    "ranked_candidates": [...],
    "exclusions": [...],
    "probes": [...],
    "residuals": [...],
    "trace": [...],
    "stop_reason": "..."
}
```

This is an interface sketch, not a promise of a particular implementation. Residuals may be emitted by any participating BU and are not assigned to a permanent Residual BU.

## 8. Connection to TaskGraph and ActionGraph

**TaskGraph / PRD phase:** positive CCC consolidates supporting needs and objectives; negative CCC detects incompatible requirements, missing acceptance criteria, and impossible constraints. Do not over-prune candidate goals before feasibility is understood.

**ActionGraph / ERD / Prompt phase:** positive CCC identifies plausible operations and SOS transitions; negative CCC tests preconditions, invariants, counterexamples, and execution constraints. Alternating CCC revises the plan and may send a justified change request back to TaskGraph.

**Runtime / Validation phase:** execution failures create scoped negative evidence and possibly new questions. Validated success yields positive evidence with a declared environment and measurement protocol.

## 9. Relation to SOS and CEVI

For a historical transition \(T=(S_A,O,S_B,C,E,V)\), Positive CCC can identify transitions with compatible source state, desired change direction, and operation prerequisites. Negative CCC can reject a transfer when a critical invariant is violated. CEVI-style contextual matching helps specify **which perspective and conditions** make a comparison meaningful. Similarity of \(\Delta S\) alone does not prove that the operation causes the desired change in the new context.

Suggested transfer score components (not calibrated probabilities):

\[
Score(T,q)=w_a M_A+w_b M_B+w_d M_{\Delta}+w_o M_O-w_r Risk.
\]

All weights, metrics, and thresholds must be selected or learned against held-out tasks; never interpret an arbitrary aggregate as verified success likelihood.

## 10. Worked example: simplified school transport

**Question:** reduce vehicle count while maintaining capacity and ride-time constraints.

**Candidates:** `C1` consolidate two routes; `C2` move a stop; `C3` reassign one student group.

1. Positive CCC finds historical consolidation cases suggesting `C1` may reduce vehicle count.
2. A capacity check shows `C1` violates a hard constraint for a specific high-demand morning. Negative CCC excludes `C1` **for that demand configuration**, not globally.
3. `C2` remains plausible but has uncertain travel-time effects. Servo requests a low-cost route-time probe.
4. The probe fails for a narrow time window. The system splits `C2` into applicable and non-applicable contexts rather than deleting the operation.
5. `C3` survives preliminary tests and enters ActionGraph validation; it is **not** declared successful until execution or an accepted simulation validates it.
6. The method archive stores both successful and failed transitions with scopes and provenance.

This is an illustrative scenario, not a measured result.

## 11. MVP algorithm sketch

```text
INPUT: task, candidate methods, evidence, perspectives, budget
C <- initial candidates
repeat while budget remains:
    C <- apply confirmed hard constraints within their scopes
    C <- rank with perspective-specific positive and negative evidence
    if a validated candidate meets acceptance criteria: STOP/ACCEPT
    gap <- select highest-value unresolved contradiction or missing check
    if no affordable informative probe exists: STOP/ESCALATE
    result <- run bounded search, test, or counterexample probe(gap)
    append evidence and decision trace
    if evidence changes applicability: split, re-rank, or reinstate
OUTPUT: ranked candidates, scoped exclusions, residuals, trace, stop reason
```

The algorithm deliberately leaves `select highest-value gap` as a replaceable policy. It is not necessary to solve all Residual routing or question-generation governance to implement this loop.

## 12. Baselines and falsifiable hypotheses

**B0:** positive-only ranking without explicit negative records.  
**B1:** negative-only pruning with hard constraints.  
**B2:** one-pass positive-plus-negative scoring.  
**B3:** bounded alternating CCC with localization and probes.

| Hypothesis | Measurement | Possible falsification |
|---|---|---|
| H1: alternating CCC improves feasible-candidate precision | precision among top-k validated candidates | no improvement over B2 at matched cost |
| H2: scoped exclusions reduce false global rejection | fraction of transferable methods wrongly discarded | no reduction relative to unscoped pruning |
| H3: negative evidence improves probe efficiency | valid plans per test/time budget | equal or worse efficiency than B0/B2 |
| H4: traceable decisions improve diagnosis | time to identify cause of wrong recommendation | no improvement in blinded evaluation |

Use fixed task splits, identical initial candidate pools, and matched budgets. Report uncertainty, failed tasks, and costs—not just success cases. Where possible, include out-of-domain transfer tasks.

## 13. Failure modes and safeguards

- **Over-exclusion:** one counterexample generalized too broadly → mandatory scope and reinstatement.
- **Confirmation bias:** Servo searches only for supporting evidence → dedicated falsification probes.
- **Evidence double-counting:** correlated observations treated as independent → provenance grouping.
- **Perspective drift:** ranking criteria change silently → explicit perspective versioning.
- **Metric gaming:** system optimizes score instead of task success → held-out validation and runtime checks.
- **Search explosion:** alternating probes consume budget → hard budget, stop, and escalation conditions.
- **Nonstationarity:** old evidence becomes stale → context/time stamps and reevaluation.
- **False transfer:** structurally similar SOS operation violates hidden preconditions → precondition and invariant checks.

## 14. What is novel, and what is not yet established

Conjunctive filtering, constraint propagation, elimination, counterexample-guided refinement, branch-and-bound, and active testing have substantial prior art. This extension **does not claim invention of exclusion or alternating refinement**. Its proposed contribution is the combination of perspective-bounded positive and negative evidence, explicit localization, Servo-driven adaptive search, and traceable method-learning relay under a minimal common contract. Comparative novelty and performance remain to be established against relevant baselines.

## 15. Open residuals

1. Which CCC semantics best preserve the original meaning of Unaligned AND across unaligned representations?
2. When should negative evidence become a hard exclusion versus a score penalty?
3. How should correlated evidence, uncertain observations, and contradictory sources be combined?
4. How should a candidate be reinstated after an exclusion is falsified?
5. Can learned perspective-selection policies outperform fixed policies without excessive overhead?
6. Should exclusion knowledge live in Servo, the method archive, the validator, or a shared record store? **Do not decide prematurely.**
7. Can alternating CCC improve cross-domain SOS transfer beyond simple reranking?

## 16. Suggested relay and document links

- `../RP-003-Question-Servo-and-Method-Planning.md` — overall MVP architecture.
- `EXT-002-Servo-Self-Evolution-and-Intelligence-Governance.md` — search control and guarded improvement.
- `EXT-005-SOS-Transition-Index-and-CEVI-Transfer.md` — transition-level transfer and contextual matching.
- `../specs/SPEC-002-Adaptive-Servo-Search.md` — search interface (planned).
- `../specs/SPEC-004-SOS-Transition-Record-and-Retrieval.md` — evidence-bearing transition records (planned).
- `../examples/EX-002-Adaptive-Servo-Search-Lab.md` — comparative search experiments (planned).
- `../research/TESTABLE-HYPOTHESES.md` and `../research/OPEN-RESIDUALS-AND-RELAY.md` — test plan and explicit leftovers (planned).

## 17. Closing principle

**Use positive evidence to find possibilities, negative evidence to localize impossibilities, and alternating validation to discover the boundary between them.**

The RP-003 objective is a small, testable mechanism that makes method-search decisions observable and corrigible—not a premature grand unified calculus. Preserve every meaningful failure as a scoped, reusable learning signal.

---

*Research status: conceptual design and proposed MVP experiments. No empirical performance claims are made in this document.*
