# IRYS-P03 — Independent Evaluation
- **Run ID:** IRYS-P03
- **System:** Irys
- **Task:** P03 — Cross-document Synthesis
- **Ground truth:** GT01, GT02, GT05, GT06, GT07
- **Raw response:** `research/experiments/raw-outputs/IRYS-P03.md` (unchanged)

## A. Factual Evaluation
| Criterion | Assessment | Finding |
|---|---|---|
| Ishan Uday eligibility (GT01) | Strong | Main requirements covered |
| Ishan Uday financial assistance (GT02) | Partial | Award amounts and duration correct; **10,000 annual slots omitted** |
| CSSS eligibility (GT05) | Partial | Main conditions covered; **recognition requirements not explicitly stated** |
| CSSS B.Tech/BE award (GT06) | Complete | All four annual amounts and four-year duration included |
| CSSS renewal (GT07) | Strong | Marks, attendance, annual application, and other scholarship condition covered |
| Cross-scheme distinction | Strong | Rules assessed separately; does not transfer CSSS thresholds to Ishan Uday |
| Contradiction/uncertainty handling | Strong | Avoids claiming simultaneous receipt of both scholarships |

**Note:** The two omissions (10,000 Ishan Uday annual slots and CSSS recognition requirements) are completeness gaps and do not invalidate the correctly stated award amounts or eligibility conditions.

## B. Citation Audit
| Ref | Source | Main claim | Verification | Notes |
|---|---|---|---|---|
| 1 | `S06` | Ishan Uday eligibility (PDF p. 1, FAQs 1–3, 6–7) | `SUPPORTED` | `S06` p. 1 FAQs 1–3, 6–7 match NER domicile, ₹4.5L income, 1st UG, no distance mode. |
| 2 | `S05` | Ishan Uday eligibility (PDF pp. 1–2, “Eligibility”) | `SUPPORTED` | `S05` pp. 1–2 cover NER Class XII, regular/full-time UG, recognized program, below ₹4.5L. |
| 3 | `S05` | ₹80,000 annual award & tenure (PDF p. 2) | `SUPPORTED` | `S05` p. 2 lists Tenure `3 to 5 years` and Financial Assistance `Rs. 80,000/- per annum`. |
| 4 | `S06` | ₹8,000/month for 10 months (PDF p. 1, FAQ 5) | `SUPPORTED` | `S06` p. 1 FAQ 5 confirms `Rs. 8,000/- per month for 10 months in a year`. |
| 5 | `S06` | Ishan Uday renewal (PDF p. 2, FAQ 17) | `SUPPORTED` | `S06` p. 2 FAQ 17 confirms renewal after successful 1st year via NSP; no marks/attendance threshold stated. |
| 6 | `S07` | CSSS fresh eligibility (PDF pp. 1–2, § 4) | `SUPPORTED` | `S07` pp. 1–2 § 4 covers >80th percentile, regular mode, no other scholarship, ₹4.5L cap. |
| 7 | `S08` | CSSS fresh eligibility (PDF pp. 1 & 4, FAQs 1 & 10(a)) | `SUPPORTED` | `S08` p. 1 FAQ 1 (drop/diploma ineligible) & p. 4 FAQ 10(a) (last AY Class XII, top 20th percentile). |
| 8 | `S08` | CSSS B.Tech/BE award (PDF p. 2, FAQ 3) | `SUPPORTED` | `S08` p. 2 FAQ 3 confirms `4 years only`, ₹12,000 p.a. (yrs 1–3) and ₹20,000 p.a. (yr 4). |
| 9 | `S07` | CSSS renewal marks & attendance (PDF p. 2, § 4(viii)) | `SUPPORTED` | `S07` p. 2 § 4(viii) confirms at least `50%` marks and `75%` attendance. |
| 10 | `S08` | CSSS renewal conditions (PDF p. 2, FAQs 4–5) | `SUPPORTED` | `S08` p. 2 FAQs 4–5 cover renewal application, no other scholarship, 50% marks, 75% attendance. |
| 11 | `S07` & `S08` | Missed renewal & deadline conditions | `SUPPORTED` | `S07` p. 3 § 6(vii) & `S08` p. 4 FAQ 33 match both missed-year renewal and cut-off date wording. |
| 12 | `S02` | Merit-based / simultaneous-award note (PDF p. 1) | `SUPPORTED` | `S02` p. 1 Announcements confirms 1 merit + 1 or more welfare-based schemes rule. |

## C. Summary Counts & Citation Score
| Classification | Count |
|---|---:|
| Supported | 12 |
| Partial | 0 |
| Unsupported | 0 |
| Wrong page/section | 0 |
| **Total** | **12** |

- **Citation score:** `5 × (12 + 0.5 × 0) / 12 = 5.00/5`
- **20-point weighted contribution:** `(5.00 / 5) × 20 = 20.00/20`

## D. Evaluation Status
- **Citation audit:** Complete
- **Factual omissions documented:** Yes (10,000 Ishan Uday annual slots; CSSS recognition requirements)
- **Raw output (`IRYS-P03.md`):** Unchanged
- **Overall weighted score:** Not calculated
