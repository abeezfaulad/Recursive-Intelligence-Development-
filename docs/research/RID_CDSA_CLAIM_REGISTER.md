# RID CDSA claim register — V2

**Status:** Initial register; no claim is supported by this file alone.
**Rule:** Every status change requires an immutable evidence record and the review specified by the claim.

| Claim ID | Bounded claim | Class | Required dimensions | Initial status |
|---|---|---|---|---|
| RID-C-001 | A specified FLIS implementation satisfies its finite-set mathematical specification over the declared input domain. | Mathematical / implementation | D1, D2, D3, D7 | DRAFT |
| RID-C-002 | A specified RID mechanism improves a predeclared future-task adaptation estimand against the strongest relevant parameter/compute-matched baseline. | Empirical / transfer | D2, D3, D4, D5, D7 | DRAFT |
| RID-C-003 | A specified update mechanism preserves each protected task within declared damage bounds over a stated evaluation horizon. | Retention | D3, D4, D6, D7 | DRAFT |
| RID-C-004 | A specified structural interaction contributes predictive or adaptation value beyond matched lower-order and no-interaction controls. | Empirical / attribution | D1, D2, D4, D5, D7 | DRAFT |
| RID-C-005 | A specified method achieves a declared sample or resource reduction without unacceptable loss in the target outcome. | Empirical / efficiency | D3, D4, D5, D7 | DRAFT |
| RID-C-006 | A specified uncertainty/guarding mechanism meets predeclared harmful-admission and useful-coverage criteria on an eligible evaluation population. | Statistical / safety | D1, D2, D3, D4, D7 | DRAFT |
| RID-C-007 | A specified result independently reproduces across a declared external domain or operator without access to confirmatory outcomes during development. | Transfer / replication | D4, D5, D7 | DRAFT |

## Register rules

- These entries are candidate research questions, not endorsements that the claims are true or novel.
- Each claim must be narrowed to exact mechanism, comparator, population, metric, practical margin, and assumptions before becoming SPECIFIED.
- A claim may be split into multiple claims when its evidence requirements differ.
- D1–D7 applicability is reassessed for each version; listed dimensions are initial expectations, not a substitute for a plan.
- Existing S1–S6 results are not copied into this register as passes. They may be attached as historical, exploratory, mixed, or negative evidence only after claim-level mapping.
- RID-C-001 does not imply general FLIS F-13; the general third-derivative guarantee remains unsupported unless independently proved.
- RID-C-002 does not inherit a positive result from previous development studies; prior non-demonstration and holdout restrictions remain visible.
- RID-C-003 does not treat database atomicity as proof of knowledge retention.
- RID-C-007 requires actual independent replication; cross-platform CI is not replication.
