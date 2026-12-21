# IRYS-P02 — Independent Evaluation
System: Irys
Task: Structured Information Extraction
Ground truth: GT02, GT06, GT07, GT09
Raw response: IRYS-P02.md

## A. Factual Evaluation
### Part A — Ishan Uday
- Annual slots: 10,000 — Matches GT02
- Annual assistance: Rs. 80,000 — Matches GT02
- Monthly assistance: Rs. 8,000 — Matches GT02
- Payment duration: 10 months — Matches GT02
- Tenure: 3–5 years — Matches GT02
- S04 general-degree amount: Rs. 5,400 — Omitted
- S04 professional-degree amount: Rs. 7,800 — Mentioned

### Part B — PM-USP CSSS
- First year: Rs. 12,000 — Matches GT06
- Second year: Rs. 12,000 — Matches GT06
- Third year: Rs. 12,000 — Matches GT06
- Fourth year: Rs. 20,000 — Matches GT06

### Part C — Renewal
- Examination marks: 50% — Matches GT07
- Attendance: 75% — Matches GT07
- Annual renewal application — Addressed
- Additional conditions — Addressed
- Renewal duration ambiguity — Identified

## B. Citation Audit
| Ref | Source | Claim | Verification |
|---|---|---|---|
| 1 | S05 | Annual slots | PARTIALLY SUPPORTED |
| 2 | S06 | Annual slots | SUPPORTED |
| 3 | S05 | Annual amount | SUPPORTED |
| 4 | S06 | Monthly amount | SUPPORTED |
| 5 | S06 | Months paid | SUPPORTED |
| 6 | S05 | Scholarship tenure | SUPPORTED |
| 7 | S04 | Alternative amount | PARTIALLY SUPPORTED |
| 8 | S07 | B.Tech amounts | SUPPORTED |
| 9 | S08 | B.Tech amounts | SUPPORTED |
| 10 | S07 | Renewal marks and attendance | SUPPORTED |
| 11 | S08 | Renewal marks and attendance | SUPPORTED |
| 12 | S08 | Renewal procedure | SUPPORTED |
| 13 | S07 | Renewal procedure | SUPPORTED |
| 14 | S08 | Other scholarship condition | SUPPORTED |
| 15 | S07 | Conduct condition | SUPPORTED |
| 16 | S08 | Renewal duration ambiguity | SUPPORTED |

Verification categories:
- SUPPORTED
- PARTIALLY SUPPORTED
- UNSUPPORTED
- WRONG PAGE / SECTION

## C. Researcher Observations
- Latency: 16 seconds.
- Model/version: Not displayed.
- Uploaded files: 8/8.
- Interface: Workbench Quick.
- Browsing: Not exposed.
- Inline references: 16.
- Key Facts Discovered: 0.
- Sources & Citations panel: 0.
- Potential issue: Reference [1] cites S05_nsp_ugc_ishan_uday.pdf while [3] and [6] cite S05_ugc_ishan_uday.pdf (same UGC Ishan Uday source in dataset). S04 general-degree amount of Rs. 5,400 was omitted from the response.

## D. Independent Score
Citation audit:
- Supported: 14
- Partially supported: 2
- Unsupported: 0
- Wrong page / section: 0

Citation credit: 15 / 16
Citation correctness: 4.69 / 5 (18.75 / 20 weighted contribution)
Context retention: N/A (not tested in P02).
Overall weighted score: Not calculated (remaining criteria pending).

## E. Citation Audit Results

| Classification | Count |
|---|---:|
| Supported | 14 |
| Partially supported | 2 |
| Unsupported | 0 |
| Wrong page/section | 0 |
| **Total** | **16** |

Citation score:

5 × (14 + 0.5 × 2) / 16 = 4.6875 / 5

**Final citation score: 4.69/5**

Citation contribution on the 20-point scale:

(4.6875 / 5) × 20 = 18.75/20

## F. Additional Findings

1. Reference [1] uses the filename
   `S05_nsp_ugc_ishan_uday.pdf`, while references [3] and [6]
   use `S05_ugc_ishan_uday.pdf`. Filename inconsistency confirmed.
2. The response mentions the S04 professional-degree rate of
   Rs. 7,800 but omits the S04 general-degree rate of Rs. 5,400.
3. The omitted Rs. 5,400 rate is recorded as a completeness
   issue, not as an incorrect Ishan Uday figure.
4. No unsupported claims or wrong-page citations were identified.

## G. Final Evaluation Status

- Citation audit: Complete
- Citation score: 4.69/5
- Citation contribution: 18.75/20
- Factual evaluation: Core GT02, GT06 and GT07 requirements match.
- Overall weighted score: Not calculated
- Context retention: N/A — not tested
