# RID Architecture CDSA and RIDPy RAF — authority and evidence crosswalk

**Status:** Proposed migration control; no scientific claim or software gate passed by this document.

## 1. Three distinct records

| Area | Governing framework | Question answered |
|---|---|---|
| RID Architecture scientific research | Claim-Driven Scientific Assurance (CDSA) | Which bounded research claims are supported by what evidence? |
| RIDPy software qualification | RID Assurance Framework (RAF) | Does the package satisfy its declared software, safety, compatibility, and release contracts? |
| Historical research programme | S1–S6 archive | What was previously attempted, measured, and concluded? |

CDSA replaces S1–S6 as the active V2 scientific acceptance framework. RAF remains separate and does not adjudicate scientific claims. Neither framework can pass the other.

## 2. Historical S1–S6 disposition

S1–S6 are retired as active V2 acceptance gates. Their original protocols, issues, datasets, source revisions, results, analysis, discussions, and status histories remain preserved as historical records. They are not deleted, rewritten, or retroactively converted into CDSA claim passes.

| Historical milestone | Candidate CDSA claim | Historical limitation that must remain visible |
|---|---|---|
| S1 future-task adaptation | RID-C-002 | Prior development result did not demonstrate superiority; holdout restrictions remain |
| S2 knowledge retention | RID-C-003 | Prior retention evidence remains mixed/negative; transaction correctness is not scientific retention |
| S3 structural attribution / FLIS | RID-C-001, RID-C-004 | Synthetic-only attribution remains synthetic; general FLIS F-13 remains unsupported |
| S4 sample/resource efficiency | RID-C-005 | Exploratory efficiency evidence remains exploratory |
| S5 uncertainty / harmful-update control | RID-C-006 | Fail-closed tests do not establish calibrated harmful-admission risk with useful coverage |
| S6 cross-domain generalization / replication | RID-C-007 | Protocol or exploratory work is not independent replication |

The mapping is an index for claim-level review, not a status transfer. Evidence can be excluded as prohibited reuse, retained as exploratory, classified as mixed or inconclusive, or used as counterevidence.

## 3. Evidence boundaries

- **SOFTWARE-ONLY:** may support applicable RAF requirements and narrowly scoped CDSA D2/D3 claims; it cannot establish empirical effectiveness or transfer.
- **SCIENTIFIC:** may support a CDSA claim only when the protocol, population, estimand, provenance, and review match that claim.
- **SHARED-INFRASTRUCTURE:** a primitive may serve both programmes, but each programme must independently validate the property it relies on.
- **PROHIBITED-REUSE:** retired, consumed, unlicensed, exposed, contaminated, or otherwise disqualified evidence/data cannot be reused to manufacture confirmatory support.

Every evidence record must identify immutable source revision, artifact digest, procedure, environment, data/protocol identity, provenance, reviewer, and limitations.

## 4. Non-transferable conclusions

1. RAF software tests do not establish scientific superiority or future-task transfer.
2. Database atomicity does not establish scientific knowledge retention.
3. Finite-set FLIS implementation tests do not establish general scientific attribution.
4. Engineering runtime measurements do not establish scientific sample/compute efficiency.
5. Fail-closed or audit tests do not establish calibrated harmful-admission risk and useful coverage.
6. Cross-platform package compatibility does not establish cross-domain generalization or independent replication.
7. A supported scientific claim does not waive a software defect, security issue, or release-control failure.

## 5. Authority and migration

The CDSA framework and migration record define the active scientific claim process. The original S1–S6 artifacts remain historical. RAF governs only RIDPy software/release qualification. No claim or gate is passed by migration, and no merge, tag, release, or publication is authorized by this crosswalk.
