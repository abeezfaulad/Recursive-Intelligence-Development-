# Claim-Driven Scientific Assurance (CDSA) — RID Architecture / RIDPy V2

**Status:** Proposed replacement validation architecture; adoption pending independent review
**Version:** 2.0
**Introduced:** 2026-12-12
**Scope:** Scientific claims made by RID Architecture and implemented or investigated through RIDPy
**Supersedes:** S1–S6 as the active V2 scientific acceptance framework
**Does not supersede:** RAF, which remains the separate RIDPy software/release assurance programme

## 1. Purpose

CDSA replaces the fixed S1–S6 milestone sequence with a claim-centred evidence system. The object being evaluated is no longer a numbered experiment or a fixed sequence of milestones. It is a precise scientific claim, together with its assumptions, scope, hypotheses, evidence plan, results, limitations, and review history.

The governing principle is:

> Every scientific claim must have an explicit definition, a falsifiable hypothesis, an appropriate evidence plan, and a reproducible verification procedure.

CDSA is designed to prevent three errors:
1. treating a collection of experiments as proof of a broad research thesis;
2. treating software correctness, synthetic demonstrations, or statistical significance as interchangeable forms of scientific evidence; and
3. allowing one positive result to silently upgrade unrelated claims.

## 2. Relationship to RID and RIDPy

- **RID Architecture** owns the research questions, scientific definitions, hypotheses, and claims.
- **RIDPy** provides implementations, experiment infrastructure, reproducible procedures, and evidence artifacts.
- **CDSA** governs how RID scientific claims are specified, tested, assessed, and reported.
- **RAF** governs whether a particular RIDPy software release satisfies its declared engineering, safety, compatibility, and release-integrity requirements.

CDSA and RAF are complementary, not interchangeable. A passing software gate does not establish a scientific claim. A supported scientific claim does not waive a software defect or release control.

S1–S6 are retired as the active V2 acceptance structure. Their protocols, code, datasets, raw outputs, analyses, and historical status records remain archived as historical evidence. They are not deleted, rewritten, or retroactively converted into CDSA passes. Any old result may be considered only if its provenance, eligibility, design, and fit to a newly specified claim are independently assessed. Retired, exposed, consumed, unlicensed, or otherwise disqualified evidence remains prohibited for fresh confirmatory use.

## 3. Seven evidence dimensions

The dimensions are evidence categories, not a mandatory linear sequence and not seven universal pass/fail gates. A claim uses the dimensions relevant to its content. Every omitted dimension must be marked not applicable with a reason; it must not be silently ignored.

### D1 — Formal assurance
Definitions, mathematical objects, assumptions, quantifiers, theorem statements, derivations, proof obligations, counterexamples, and explicit non-claims. Separate established mathematics from conjectures and proposed contributions. A proof is only as broad as its assumptions and domain.

### D2 — Implementation conformance
Evidence that the implementation corresponds to the formal or algorithmic specification: contract tests, differential tests, reference implementations, serialization conformance, numerical edge cases, and implementation-to-theorem mapping. Conformance does not prove empirical utility.

### D3 — Behavioral correctness
Evidence for state transitions, invariants, determinism where promised, boundary behavior, error handling, malformed inputs, fault injection, replay resistance, and regression behavior. This dimension concerns whether the system behaves as specified, not whether the research hypothesis is true.

### D4 — Empirical effectiveness
Controlled comparative evidence for a stated estimand and population. Prespecify baselines, controls, outcomes, units of analysis, sample-size rationale, practical-effect thresholds, exclusions, analysis, and stopping rules. Report effect sizes and uncertainty, not only p-values. Preserve neutral and negative outcomes.

### D5 — Generalization and transfer
Evidence for performance beyond the development conditions: unseen tasks, domains, distributions, environments, or populations. Define the target population and transfer setting. Separate interpolation, distribution shift, cross-domain transfer, and independent replication. Do not infer one from another.

### D6 — Knowledge preservation
Evidence that improvements do not cause unacceptable degradation of previously acquired or protected capabilities. Define the protected knowledge/task population, per-task and aggregate measures, allowable damage, time horizon, and update conditions. A storage or transaction invariant is not evidence of scientific retention benefit.

### D7 — Reproducibility and governance
Immutable source and data provenance, experiment manifests, deterministic or bounded-variance reproduction procedures, artifact digests, access and licensing constraints, independent review, conflicts, audit trails, and claim-status history. Reproduction by the original implementer is not independent replication.

## 4. Claim model

Every claim receives a stable ID and a versioned record. A claim record must include:

- **Claim statement:** one concise, bounded proposition.
- **Claim class:** mathematical, algorithmic, behavioral, empirical, transfer/generalization, retention, or systems/governance.
- **Scope:** model/task/data population, environment, operating envelope, time horizon, and excluded cases.
- **Definitions and assumptions:** explicit, testable where possible, with ownership and verification method.
- **Falsifiable hypothesis:** expected observation and what result would contradict it.
- **Estimand or proof obligation:** the exact quantity, relation, invariant, or theorem to establish.
- **Evidence plan:** applicable D1–D7 dimensions, methods, baselines, controls, analysis, sample unit, power/precision rationale, and stopping rules.
- **Evidence records:** immutable source revision, data/protocol identity, commands, environment, raw outputs, digests, exclusions, deviations, and analysis.
- **Limitations and counterevidence:** all known failures, negative/neutral outcomes, alternative explanations, and unresolved assumptions.
- **Review:** reviewer expertise, independence/conflicts, scope inspected, findings, date, and disposition.
- **Status and history:** current status with dated, attributable transitions.

A broad thesis must be decomposed into narrower claims. No claim inherits another claim's status merely because they share code, data, or terminology.

## 5. Claim lifecycle and status semantics

The lifecycle is evidence-driven, not a fixed stage gate. Claims may branch, be split, narrowed, challenged, or withdrawn.

| Status | Meaning |
|---|---|
| DRAFT | Claim wording or scope is still being defined |
| SPECIFIED | Definitions, assumptions, falsifiable hypothesis, and evidence plan are recorded |
| IN_PROGRESS | Evidence collection or analysis is active under the recorded plan |
| SUPPORTED | Evidence supports the bounded claim within its stated scope, with required review complete |
| MIXED | Evidence is heterogeneous, conflicting, or sensitive to defensible assumptions |
| NOT_SUPPORTED | Evidence does not support the claim under the completed valid evaluation |
| INCONCLUSIVE | Evidence is insufficiently precise or valid to decide |
| EXPLORATORY | Useful preliminary evidence exists, but confirmatory requirements are unmet |
| WITHDRAWN | Claim is abandoned or replaced; history remains immutable |

**SUPPORTED is not universal truth.** It means the stated evidence supports the bounded claim under the stated assumptions. A result may be statistically distinguishable from zero yet practically negligible. Practical significance and external validity must be assessed separately.

No automated workflow may promote a claim to SUPPORTED. CI can attach evidence and detect failures; claim adjudication requires documented human review. A status update must never erase earlier states or counterevidence.

## 6. Evidence quality and validity

For each evidence record, assess separately:

1. construct validity — does the measure represent the stated concept?
2. internal validity — do the design and controls support the causal/comparative inference?
3. statistical validity — are sampling, dependence, missingness, multiplicity, and uncertainty handled appropriately?
4. external validity — does the evidence cover the claimed population and conditions?
5. provenance validity — are source, data, protocol, and artifact identities authentic and eligible?
6. analytical validity — can the result be recomputed from retained raw evidence?
7. independence — is the evidence independent of development/tuning and, where claimed, independently replicated?

A weakness in one dimension cannot be concealed by strength in another. Recomputing caller-supplied observations does not authenticate their source or prove sampling independence. A large number of correlated examples does not create a large number of independent tasks.

## 7. Experimental design requirements

For empirical claims, the protocol must be frozen before confirmatory outcomes are accessed. At minimum record:

- target population and sampling unit;
- development/validation/confirmatory separation;
- eligible datasets and licensing/provenance;
- candidate and strongest relevant baseline;
- parameter, data, compute, and tuning budgets;
- primary and secondary outcomes;
- practical-effect threshold and uncertainty procedure;
- dependence structure, missingness, multiplicity, and power/precision rationale;
- exclusion, missing-data, and stopping rules;
- source commit, environment, protocol digest, and artifact manifest.

Development results are not confirmatory results. Post-hoc analyses must be labelled exploratory. A failed attempt remains in the record and cannot be erased by changing the metric after observing the outcome.

## 8. Retention and recursive-improvement claims

Claims that a system improves its own learning process require at least two separately testable propositions:
- the proposed update improves a declared future-task or learning-process objective; and
- protected prior capabilities remain within declared damage bounds.

The evaluation must distinguish a genuine improvement from extra parameters, extra compute, data leakage, task selection, evaluator leakage, and ordinary optimization effects. It must include relevant no-op and conventional controls, ablations, and adversarial cases. A software-level safety gate can prevent an invalid commit but cannot by itself demonstrate that the update is scientifically beneficial.

## 9. Review and adjudication

- Mathematical claims require review by a person competent in the relevant mathematics.
- Empirical/statistical claims require review of the design, estimand, analysis, dependence assumptions, and raw evidence.
- Security, provenance, and governance claims require review appropriate to those disciplines.
- The implementer cannot be the sole reviewer of a release-critical or headline scientific claim.
- AI-generated analysis and CI are supporting tools, not independent human review.
- Reviewers must inspect source artifacts and limitations, not only summaries.

## 10. Initial migration decision

- S1–S6 are retired as the active V2 acceptance framework.
- Their historical records and statuses are preserved unchanged.
- CDSA claim records begin as DRAFT or SPECIFIED; no scientific claim is automatically passed by migration.
- Existing evidence is mapped claim-by-claim only after provenance and validity review.
- RAF remains the independent RIDPy software/release qualification framework.
- No migration document authorizes merge, release, tag, or publication.

## 11. Non-claims

CDSA itself does not prove RID's thesis, establish novelty, guarantee recursive self-improvement, or demonstrate transfer. It is an evidence architecture for making such claims precise and testing them honestly.
