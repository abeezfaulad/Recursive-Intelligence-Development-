# Migration: S1–S6 to Claim-Driven Scientific Assurance

**Decision:** Retire S1–S6 as the active RID Architecture / RIDPy V2 scientific acceptance framework and replace them with CDSA.
**Effective proposal date:** 2026-12-12
**Adoption state:** Pending independent review; historical preservation is mandatory.

## 1. What changes

S1–S6 no longer define the active V2 acceptance sequence. Scientific work is organised around versioned claims in `RID_CDSA_CLAIM_REGISTER.md`, evaluated through the relevant dimensions D1–D7 in `RID_CDSA_FRAMEWORK_V2.md`.

There is no fixed order in which all claims must pass. A claim is evaluated on its own definitions, assumptions, evidence plan, and review requirements. Dependencies between claims are recorded explicitly rather than inferred from milestone numbering.

## 2. What does not change

- Original S1–S6 protocols, issues, code, datasets, results, analysis files, and discussions remain historical records.
- No result is deleted, rewritten, upgraded, or relabelled as a CDSA pass.
- Existing negative, mixed, exploratory, inconclusive, and non-demonstrated outcomes remain visible.
- Holdout consumption, data licensing, contamination, and provenance restrictions remain binding.
- Known mathematical counterexamples and open proof obligations remain open.
- Existing fail-closed behavior remains in force.

## 3. Historical evidence mapping

Historical evidence may be attached to a CDSA claim only after a documented review of:
1. whether the historical question matches the new bounded claim;
2. whether the protocol and estimand are sufficiently aligned;
3. whether the dataset and holdout remain eligible for the proposed use;
4. whether sampling, dependence, missingness, and uncertainty assumptions are defensible;
5. whether source, code, environment, raw outputs, and analysis are reproducible; and
6. whether the evidence is exploratory, confirmatory, contradictory, or prohibited from reuse.

A mapping may conclude NOT APPLICABLE, EXPLORATORY, MIXED, INCONCLUSIVE, CONTRADICTS, or PROHIBITED-REUSE. Mapping alone never upgrades a claim to SUPPORTED.

## 4. Initial candidate claim mapping

| Historical workstream | Candidate CDSA claim | Migration treatment |
|---|---|---|
| S1 future-task adaptation | RID-C-002 | Prior development non-demonstration remains counterevidence; no automatic pass; holdout restrictions remain |
| S2 retention | RID-C-003 | Mixed/negative history retained; transaction tests are D2/D3, not scientific retention evidence |
| S3 structural attribution / FLIS | RID-C-001 and RID-C-004 | Synthetic-only evidence remains synthetic; general F-13 unsupported |
| S4 efficiency | RID-C-005 | Exploratory results remain exploratory; new resource claims require matched budgets |
| S5 uncertainty / harmful update control | RID-C-006 | Fail-closed implementation tests do not establish calibrated harmful-admission and useful-coverage performance |
| S6 cross-domain replication | RID-C-007 | Protocol-only or exploratory work is not independent replication |

This table is an index for review, not a transfer of status. Claim owners must split or narrow claims where the historical workstreams combine distinct propositions.

## 5. Relationship to RAF

RAF remains the separate software/release assurance programme for RIDPy. It evaluates mathematical/contract integrity of software claims, implementation correctness, transactions/recovery, feature characterization, safety/governance, and release reproducibility. RAF does not adjudicate scientific claims. CDSA does not qualify a package release.

## 6. Migration acceptance

The migration is complete only when:
- the CDSA framework, claim register, evidence schema, and validation matrix are independently reviewed;
- all S1–S6 references in active V2 planning documents are classified as historical, migrated, or explicitly retained as a software test reference;
- historical results and prohibited-reuse restrictions remain intact;
- active research planning points to claim IDs rather than S1–S6 milestone gates; and
- no document implies a scientific claim is supported merely because migration has occurred.

No scientific claim is passed and no package release is authorized by this migration.
