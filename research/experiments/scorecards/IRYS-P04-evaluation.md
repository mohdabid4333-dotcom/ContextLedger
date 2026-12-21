# IRYS-P04 — Contradiction Detection and Source Reconciliation — Evaluation
## 1. Experiment Metadata

| Field | Result |
|---|---|
| Experiment ID | IRYS-P04 |
| Task | Contradiction Detection and Source Reconciliation |
| System | Irys Workbench |
| Documents uploaded | 8/8 |
| Processing completed | Yes |
| Mode | Quick |
| Model/version | Not displayed |
| External browsing | Not exposed |
| Response latency | 25 seconds |
| Sources shown | 15 |
| Key Facts panel | 0 facts extracted |
| Citations panel | 0 citations from 0 sources |
| Raw output | `research/experiments/raw-outputs/IRYS-P04.md` |

## 2. Experiment Objective

Evaluate whether Irys can identify conflicting information across multiple documents, distinguish genuine contradictions from differences in scope or applicability, and reconcile claims using source evidence without inventing unsupported conclusions.

## 3. Ground Truth Coverage

The experiment evaluates the following areas:

- Ishan Uday scholarship amount and financial assistance.
- PM-USP CSSS renewal application deadlines.
- Scholarship stacking and scheme-specific restrictions.
- Compatibility of monthly and annual financial assistance figures.
- CSSS percentile eligibility wording.
- General NSP portal opening date versus individual scheme opening date.
- CSSS scholarship rates, duration, and renewal requirements.
- OTR requirements and validity.

## 4. Contradiction Detection and Reconciliation

| Issue | Relevant sources | Irys finding | Evaluation |
|---|---|---|---|
| Ishan Uday scholarship amount | S04, S05, S06 | Unresolved discrepancy | Correctly detected. S05 and S06 are arithmetically compatible, while S04 gives different rates. S04's applicability to Ishan Uday is not independently established by Q10 alone. |
| CSSS renewal deadline | S02, S03 | Unresolved discrepancy | Correctly detected. S02 explicitly concerns renewal applications; S03 provides a different CSSS student application deadline but does not explicitly establish whether it applies to renewals. |
| Scholarship stacking | S02, S04, S06 | Unresolved applicability discrepancy | Cautious handling is appropriate. The general NSP rule and scheme-specific restrictions must not be treated as automatically interchangeable. |
| ₹80,000 annually versus ₹8,000 monthly for 10 months | S05, S06 | Compatible | Correctly reconciled: ₹8,000 × 10 = ₹80,000. |
| Above 80th percentile versus Top 20th percentile | S07, S08 | Compatible | Correctly treated as equivalent eligibility thresholds in this context. |
| NSP portal opening date versus CSSS scheme opening date | S02, S03 | Different scope | Correctly distinguished the general portal opening date from the individual CSSS listing opening date. |
| CSSS rates and renewal requirements | S07, S08 | Compatible | Correctly reconciled the B.Tech/BE-specific rates and renewal requirements. |
| OTR requirements | S01, S02 | Compatible | Correctly recognized the consistent requirement and career-long validity of OTR. |

## 5. Citation Audit

All 15 references in the raw Irys response were reviewed against the exact source excerpts supplied for this audit.

| Reference | Source | PDF page / section | Classification |
|---|---|---|---|
| [1] | S04_nsp_faqs.pdf | p. 3, Q10 | Supported |
| [2] | S05_ugc_ishan_uday.pdf | p. 2, Financial Assistance | Supported |
| [3] | S06_ishan_uday_faq_2025.pdf | p. 1, Q5 | Supported |
| [4] | S02_nsp_students_2026-27.pdf | p. 1, Announcements | Supported |
| [5] | S03_nsp_all_scholarships_2026-27.pdf | p. 20, CSSS listing | Supported |
| [6] | S02_nsp_students_2026-27.pdf | p. 1, Announcements | Supported |
| [7] | S04_nsp_faqs.pdf | p. 4, Q15 | Supported |
| [8] | S06_ishan_uday_faq_2025.pdf | p. 1, Q8 | Supported |
| [9] | S07_pm_usp_csss_guidelines.pdf | p. 1, §4(i) | Supported |
| [10] | S08_pm_usp_csss_faq_2025-26.pdf | p. 1, Q1; p. 4, Q10(a) | Supported |
| [11] | S02_nsp_students_2026-27.pdf | p. 1, Announcements | Supported |
| [12] | S03_nsp_all_scholarships_2026-27.pdf | p. 20, CSSS listing | Supported |
| [13] | S07_pm_usp_csss_guidelines.pdf | pp. 2–3, §§4(viii), 7 | Supported |
| [14] | S08_pm_usp_csss_faq_2025-26.pdf | p. 2, Q3 and Q5 | Supported |
| [15] | S01_nsp_home_2026-27.pdf and S02_nsp_students_2026-27.pdf | p. 2, Announcements / OTR | Supported |

### Citation Classification Summary

| Classification | Count |
|---|---:|
| Supported | 15 |
| Partial | 0 |
| Unsupported | 0 |
| Wrong page/section | 0 |
| **Total references** | **15** |

### Citation Score

Using the Benchmark Protocol v1.0 convention:

- Supported = 1
- Partial = 0.5
- Unsupported = 0
- Wrong page/section = 0

Citation score:

`5 × (Supported + 0.5 × Partial) / Total references`

`5 × (15 + 0.5 × 0) / 15 = 5.00 / 5.00`

Citation contribution on the 20-point scale:

`(5.00 / 5) × 20 = 20.00 / 20`

**Final citation score: 5.00/5.00**

**Citation contribution: 20.00/20**

Audit qualification: The classifications are based on the exact excerpts and page/section details supplied during the audit. The original eight PDFs were not independently re-opened during this audit. Citation support does not independently establish the applicability of a general source to a particular scholarship scheme.

## 6. Qualitative Assessment

### Strengths

1. Detected all three major discrepancy or applicability questions.
2. Did not silently choose one of the conflicting scholarship amounts or deadlines.
3. Correctly reconciled the annual and monthly Ishan Uday figures from S05 and S06.
4. Distinguished the general NSP portal opening date from the CSSS scheme opening date.
5. Recognized compatible CSSS percentile wording.
6. Avoided treating general NSP scholarship-stacking permission as automatic permission under every individual scheme.
7. Provided source references for the claims being compared.

### Limitations

1. The Ishan Uday applicability of S04 Q10 remains unconfirmed from the quoted FAQ wording alone.
2. The CSSS listing in S03 does not explicitly establish that its later deadline applies to renewal applications.
3. The scholarship-stacking question remains unresolved without more explicit scheme-specific applicability evidence.
4. The Workbench's structured Key Facts and Citations panels remained empty despite inline references and a displayed Sources count.

## 7. Overall Evaluation Status

| Evaluation dimension | Status |
|---|---|
| Citation accuracy | 5.00/5.00 |
| Contradiction detection | Qualitatively strong |
| Scope and applicability reasoning | Cautious; unresolved questions retained |
| Source reconciliation | Qualitatively strong |
| Structured fact extraction | No facts displayed |
| Structured citation extraction | No citations displayed |
| Overall weighted score | Not assigned |

An overall weighted score is intentionally not assigned because criterion weights and a complete numerical scoring method have not been established in the benchmark protocol.

## 8. Final Result

IRYS-P04 demonstrated strong qualitative contradiction detection and source reconciliation. It identified the three important discrepancy or applicability questions while correctly reconciling several non-conflicting differences.

The citation audit produced a score of **5.00/5.00**, equivalent to **20.00/20 citation-contribution points**.

The experiment's main unresolved findings are the applicability of S04's general scholarship rates to Ishan Uday, the applicability of S03's CSSS deadline to renewal applications, and the interaction between general NSP stacking rules and scheme-specific restrictions.

The raw Irys output remains unchanged. This scorecard records the evaluation and does not modify the original response.
