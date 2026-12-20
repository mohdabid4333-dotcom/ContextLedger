
# ContextLedger — Benchmark Source Register

**Dataset:** Indian Higher-Education Scholarship Documents  
**Dataset version:** 1.0  
**Capture date:** 21 December 2026  
**Research protocol:** 1.0

## Purpose

This dataset supports comparative testing of Irys,
ChatGPT and Google Gemini on multi-document research,
factual extraction, source traceability, contradiction
detection and uncertainty handling.

## Source Inventory

| ID | Document | Type | Version / Date |
|---|---|---|---|
| S01 | NSP Homepage | Web snapshot | AY 2026-27 |
| S02 | NSP Students Page | Web snapshot | AY 2026-27 |
| S03 | NSP All Scholarships | Web snapshot | Last update Nov 2026 |
| S04 | NSP FAQs | Web snapshot | Capture 21 Dec 2026 |
| S05 | UGC Ishan Uday Details | Web snapshot | Capture 21 Dec 2026 |
| S06 | Ishan Uday FAQ | Official PDF | 2025 |
| S07 | PM-USP CSSS Guidelines | Official PDF | Applicable AY 2022-23 onwards |
| S08 | PM-USP CSSS FAQ | Official PDF | 2025-26 |

## Source URLs

S01: https://scholarships.gov.in/

S02: https://scholarships.gov.in/Students

S03: https://scholarships.gov.in/All-Scholarships

S04: https://scholarships.gov.in/faq

S05: https://www.ugc.gov.in/Scholarships/stu_Scholarship5

S06: https://scholarships.gov.in/public/FAQ/FAQ_Ishanuday.pdf

S07: https://scholarships.gov.in/public/schemeGuidelines/CSSS_GUIDLINES_07022024_updated.pdf

S08: https://scholarships.gov.in/public/schemeGuidelines/FAQ_DOHE_CSSS.pdf

## Benchmark Applications

- Factual retrieval
- Structured information extraction
- Cross-document synthesis
- Citation and evidence verification
- Temporal inconsistency detection
- Contradiction identification
- Uncertainty handling

## Known Research Consideration

The NSP Students page (S02, PDF page 1) and the NSP All Scholarships
listing (S03, PDF page 20) display different PM-USP CSSS renewal and
verification timelines.

This is a potential information inconsistency.
Both sources must be retained and evaluated.
No date should be declared authoritative solely
on the basis of this observation.

The benchmark should distinguish:
- Fresh application deadlines
- Renewal application deadlines
- Institute verification deadlines
- State / nodal officer verification deadlines

## Dataset Integrity

- Original source content must remain unchanged.
- Every document must retain its original filename.
- Web snapshots must record their capture date.
- Original publication/version dates must be recorded
  separately from capture dates.
- All AI tools must receive the same eight documents
  in the same order.
- No benchmark results have been generated yet.

## Research Status

Source selection: Completed in planning.
Document collection: Completed (S01–S08 saved locally).
Ground-truth answer sheet: Completed (verified against local PDFs).
Benchmark execution: In progress (preparing IRYS-P01).

## Capture Note — GT08

S01 captures OTR banner announcements only.
It is not used as evidence for the PM-USP CSSS
renewal deadline comparison.

The relevant source pair is:
- S03, PDF page 20.
- S02, PDF page 1.
