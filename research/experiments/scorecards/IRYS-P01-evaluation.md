
# IRYS-P01 — Independent Evaluation
System: Irys
Task: P01 — Factual Retrieval
Ground truth: GT01
Raw response: IRYS-P01.md

## A. Ground Truth Coverage
| Expected requirement | Addressed? | Correct? |
|---|---|---|
| Class XII eligibility | Yes | Yes (verified in S05/S04) |
| NER geographic condition | Yes | Yes (verified in S05/S06/S04) |
| First-year UG admission | Yes | Yes (verified in S04/S05) |
| Regular/full-time course | Yes | Yes (verified in S05/S06) |
| Income requirement | Yes | Yes, with S04 vs S05/S06 nuance |
| Domicile and exclusions | Yes | Yes, minor citation boundary notes |

Coverage count: 6/6
This is not a numerical accuracy score.

## B. Citation Audit
| Ref | Source | Location | Verification |
|---|---|---|---|
| [1] | S05 | pp. 1–2, Eligibility | SUPPORTED |
| [2] | S04 | Q4–Q5 | SUPPORTED |
| [3] | S06 | Q1–Q2 | SUPPORTED |
| [4] | S04 | p. 1, Q1–Q3 | SUPPORTED |
| [5] | S03 | p. 8 | WRONG PAGE / SECTION |
| [6] | S06 | Q7 | SUPPORTED |
| [7] | S05 / S04 | p. 2 / Q7–Q8 | PARTIALLY SUPPORTED |
| [8] | S05 / S06 | p. 2 / Q1 | SUPPORTED |
| [9] | S04 | p. 1, Q2 | SUPPORTED |
| [10] | S04 | pp. 2, 4, Q6/Q14 | PARTIALLY SUPPORTED |
| [11] | S06 | Q6 | SUPPORTED |
| [12] | S06 | Q8–Q11 | SUPPORTED |
| [13] | S06 | Q17 | SUPPORTED |

Use these verification values:
- SUPPORTED
- PARTIALLY SUPPORTED
- UNSUPPORTED
- WRONG PAGE / SECTION

## C. Researcher Observations
- Response latency: 9 seconds.
- Inline references: 13.
- Workbench Sources count: 13.
- Key Facts Discovered: 0.
- Sources & Citations panel: 0.
- Model version: Not displayed.
- Browsing control: Not exposed.
- Audit notes: [5] maps to S03 p. 8 (dates formatted as 16-09-2026 to 31-12-2026); [7] and [10] split details across S04/S05/S06.

## D. Independent Score

Citation audit:

- Supported: 10
- Partially supported: 2
- Unsupported: 0
- Wrong page / section: 1

Citation credit:

10 + (2 × 0.5) = 11

Total audited references: 13

Citation correctness:

5 × (11 / 13) = 4.23 / 5

Weighted citation contribution:

(4.23 / 5) × 20 = 16.92 / 20

Ground-truth coverage: 6/6.

Other numerical evaluation criteria remain pending
individual scoring.

Context retention: N/A (not tested in P01).

Overall weighted score: Not calculated.

Scoring convention: Benchmark Protocol v1.0,
Section 14.
