# CDSA validation matrix — RIDPy V2

**Status:** Planning matrix only; no row is marked passed.
**Purpose:** Translate each evidence dimension into auditable work without reinstating a fixed S1–S6 sequence.

| Dimension | Core question | Required evidence examples | Initial implementation state |
|---|---|---|---|
| D1 Formal assurance | Is the claim mathematically/definitionally valid within stated assumptions? | Definitions, proofs, counterexamples, assumption checks, proof review | Claim-by-claim mapping required |
| D2 Implementation conformance | Does the implementation match its specification? | Contract/property/differential tests, reference comparisons, numerical boundaries | Existing tests require claim mapping |
| D3 Behavioral correctness | Does the system preserve specified behavior under normal and adversarial conditions? | Invariants, state-machine tests, malformed input, fault/replay/concurrency tests | Existing tests require claim mapping |
| D4 Empirical effectiveness | Does the intervention produce the prespecified effect? | Frozen protocol, matched baselines, ablations, raw observations, effect sizes and uncertainty | No broad effectiveness claim accepted by migration |
| D5 Generalization and transfer | Does the result hold beyond development conditions? | Unseen tasks/domains, distribution shifts, external evaluation, independent replication | No broad transfer claim accepted by migration |
| D6 Knowledge preservation | Are protected capabilities retained within declared bounds? | Per-task retention, aggregate damage, longitudinal evaluation, no-op controls | Sequential SQLite per-task mode remains fail-closed pending issue #176 |
| D7 Reproducibility and governance | Can evidence be traced, recomputed, reviewed, and lawfully reproduced? | Immutable manifests, data rights, protocol digests, artifact hashes, independent review | Infrastructure and review gaps remain |

## Claim-specific plan requirements

Before confirmatory work starts, each empirical claim must have:
- bounded target population and independent sampling unit;
- candidate, strongest relevant baseline, and matched resource budget;
- primary estimand and practical threshold;
- development/validation/confirmatory separation;
- sample-size or precision rationale that respects dependence;
- frozen exclusions, missingness handling, multiplicity, and stopping rules;
- source/data/protocol identity and artifact manifest;
- explicit criteria for SUPPORTED, MIXED, NOT_SUPPORTED, and INCONCLUSIVE.

## Evidence status discipline

- Existing CI and test suites may support D2/D3 only for the exact code paths they exercise.
- Synthetic evidence remains synthetic and may support only a bounded synthetic claim.
- Engineering resource measurements do not automatically support a scientific efficiency claim.
- Software transaction correctness does not establish scientific retention benefit.
- Existing S1–S6 findings remain historical and are not relabelled during migration.
- Issue #176 remains an explicit limitation for sequential SQLite per-task retention.
- General FLIS F-13 remains unsupported; no broad certificate claim is inferred.
