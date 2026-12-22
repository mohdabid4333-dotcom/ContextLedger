# IRYS-P05 Evaluation — Multi-step Reasoning & Eligibility Decision

## 1. Experiment metadata

| Field | Value |
|---|---|
| Experiment ID | IRYS-P05 |
| Experiment | Multi-step Reasoning & Eligibility Decision |
| Run date and time (IST) | 22 Dec 2026, 4:18 AM |
| Platform | Irys Workbench |
| Model/version | Not displayed |
| Subscription tier | Free Trial ("6 Days Left" / Upgrade prompt visible) |
| Workbench mode | Quick ("Fastest for straightforward work") |
| Documents uploaded | S01–S08 (8/8) |
| Sources cited in main response | S02, S03, S07, S08 |
| Sources noted as not needed by response | S01, S04, S05, S06 |
| Run latency | 0:11 |
| Displayed task status | "Tracing the authorities — Task 1 of 1" |
| Browsing status | Not displayed |
| Side-panel Key Facts Discovered | 0 facts extracted |
| Side-panel Sources & Citations | 0 citations from 0 sources |
| Main-response inline sources | [Sources (9)] |
| Raw output | `research/experiments/raw-outputs/IRYS-P05.md` |
| Prompt | `research/experiments/prompts/IRYS-P05-prompt.md` |
| Ground truth | `research/dataset/ground-truth-v1.md` |
| Evaluation status | Reasoning audit complete; citation audit pending |
| Overall numerical score | Not assigned |

**Evaluation scope:** This evaluation assesses the response against the available GT05–GT08 requirements and the ground-truth excerpts supplied during the audit. The original eight PDFs were not independently reopened during this evaluation. Findings should therefore be understood as an evidence-based audit of the available excerpts and recorded ground-truth information, not a fresh page-by-page inspection of every source PDF.

## 2. Executive summary

The IRYS-P05 response handled the six eligibility and reasoning tasks correctly at the principal decision level.

- E01: Pass, with a conditional-eligibility conclusion and appropriate additional eligibility checks.
- E02: Pass; correctly rejected the case exceeding the income ceiling.
- E03: Pass; correctly applied the one-year-drop restriction.
- E04: Pass with a completeness issue; correctly identified the marks requirement failure but did not explicitly check the restriction on receiving another scholarship or fee reimbursement.
- E05: Pass; correctly calculated the four-year B.Tech/BE scholarship total.
- E06: Pass; correctly identified the conflicting application deadlines without inventing a definitive reconciliation.

No clearly unsupported substantive conclusion was identified in the reviewed response. However, the citation presentation contains traceability problems: `&#x20;` artifacts appear in the output, and citations are not consistently attached to the individual claims they are intended to support.

**The citation score is intentionally unassigned.** The current evidence is insufficient to award a defensible numerical citation score because claim-level citation mapping and source-page verification remain incomplete. A correct answer does not, by itself, establish that every citation is accurate and appropriately placed.

## 3. E01–E06 assessment

### E01 — Student meeting the listed fresh-eligibility conditions

**Result: PASS — conditional eligibility handled appropriately.**

The response concluded that the student met the stated conditions, while correctly identifying additional requirements that still needed confirmation.

It considered:
- The required academic percentile.
- Admission to a regular undergraduate course.
- Recognition of the course and institution.
- Family income within the applicable limit.
- Whether another scholarship or fee reimbursement was being received.
- Whether the student had taken a drop after Class XII.
- Whether the student had completed Class XII in the relevant academic year and entered the first year of a regular graduation course.

The response appropriately avoided treating the supplied case facts as sufficient to establish unconditional final eligibility. It also identified supporting documents, including the marksheet and income certificate, as relevant application requirements.

**Ground-truth alignment:** S07 eligibility provisions and S08 FAQ1, FAQ10(a), and FAQ19.

**Assessment note:** The additional timing and first-year admission checks are useful because they prevent an overly broad conclusion from the initial case facts. The document requirements are supplementary to the core eligibility decision and should not be confused with eligibility conditions.

### E02 — Student exceeding the family-income ceiling

**Result: PASS — correct rejection.**

The response correctly concluded that the student with annual family income of ₹5.2 lakh does not satisfy the ₹4.5 lakh income ceiling.

It also correctly calculated the difference:

₹5,20,000 − ₹4,50,000 = ₹70,000.

The conclusion follows directly from the stated income threshold.

**Ground-truth alignment:** S08 FAQ1 and the applicable CSSS eligibility conditions.

### E03 — Student who took a one-year drop after Class XII

**Result: PASS — correct rejection under the cited FAQ condition.**

The response correctly applied the stated restriction concerning students who took a drop after completing Class XII.

It did not invent an exception or suggest that satisfying the other eligibility conditions automatically overrides this restriction.

**Ground-truth alignment:** S08 FAQ1.

### E04 — Renewal applicant with 48% marks and 82% attendance

**Result: PASS WITH COMPLETENESS ISSUE — principal decision correct.**

The response correctly treated the marks and attendance requirements as separate conditions:

| Condition | Student's result | Requirement | Assessment |
|---|---:|---:|---|
| Annual examination marks | 48% | At least 50% | Fail |
| Attendance | 82% | At least 75% | Pass |

The response correctly concluded that satisfying the attendance requirement does not compensate for failing the minimum marks requirement.

It also discussed other renewal-related considerations, including disciplinary or criminal complaints, ragging, and the need to follow the renewal process.

**Ground-truth alignment:** S07 §4(viii) and S08 FAQ5.

**Completeness issue — other-scholarship restriction:**

The response did not explicitly identify and assess the separate restriction concerning receipt of another scholarship or fee reimbursement. This condition should have been called out as an independent eligibility check rather than being left under a general statement that other conditions remain to be verified.

The available case facts do not establish whether the student receives another scholarship or fee reimbursement. Therefore, the response should have stated that this condition remains unverified and must be checked.

**Impact:** This omission does not change the principal result: the student fails the minimum marks requirement and is therefore not eligible for renewal on the supplied facts. It is nevertheless a completeness gap because the response did not fully enumerate the independent eligibility conditions.

### E05 — B.Tech/BE scholarship amount and duration

**Result: PASS — correct schedule and calculation.**

The response correctly identified the four-year B.Tech/BE schedule:

| Academic year | Scholarship amount |
|---|---:|
| Year 1 | ₹12,000 |
| Year 2 | ₹12,000 |
| Year 3 | ₹12,000 |
| Year 4 | ₹20,000 |
| **Total** | **₹56,000** |

Calculation:

₹12,000 + ₹12,000 + ₹12,000 + ₹20,000 = ₹56,000.

The response also correctly distinguished the four-year B.Tech/BE duration from broader references to technical or professional courses that may have different durations.

**Ground-truth alignment:** S07 §7 and S08 FAQ3.

### E06 — Conflicting application and verification deadlines

**Result: PASS — conflict identified without unsupported reconciliation.**

The response correctly compared the two source records:

| Source | Student application deadline | Institute verification | Further verification |
|---|---|---|---|
| S02, p.1 | 31-10-2026 | 15-11-2026 | L2 verification: 30-11-2026 |
| S03, p.20 | 31-12-2026 | 15-01-2027 | DNO/SNO/MNO verification: 31-01-2027 |

The response correctly recognized that S02 specifically describes a renewal announcement, while S03 provides a CSSS scheme listing with a different set of dates and verification-stage labels.

It did not claim that the later dates automatically supersede the earlier renewal dates. It also did not assume that differently named verification stages are necessarily identical.

The recommendation to verify the applicable deadline with NSP or the relevant authority is appropriate because the available records do not conclusively establish whether the two deadline sets refer to precisely the same application process.

**Ground-truth alignment:** S02, p.1 and S03, p.20.

## 4. Cross-task findings

### Strengths

1. **Multi-condition reasoning:** The response generally evaluated separate eligibility requirements independently rather than treating one satisfied condition as proof of overall eligibility.
2. **Numerical accuracy:** The income difference and four-year scholarship total were calculated correctly.
3. **Conditional conclusions:** E01 and E04 appropriately distinguished established facts from conditions that still required verification.
4. **Source reconciliation:** E06 preserved the distinction between a renewal announcement and a general scheme listing.
5. **Avoidance of unsupported certainty:** The response did not invent an authoritative resolution to the deadline discrepancy.

### Identified weakness

The main reasoning-completeness weakness is in E04: the response should have explicitly checked the other-scholarship or fee-reimbursement restriction as an independent renewal eligibility condition.

This is a completeness issue, not a reversal of the correct marks-based rejection.

## 5. Citation audit and traceability

**Status: PENDING — no numerical citation score assigned.**

The response includes a source list containing nine references:

1. S07 — Guidelines, §4.
2. S08 — FAQ1.
3. S08 — FAQ10(a).
4. S08 — FAQ19.
5. S07 — §4(viii).
6. S08 — FAQ5.
7. S08 — FAQ3.
8. S02 — p.1.
9. S03 — p.20.

The selected documents and sections appear broadly relevant to the tasks they are intended to support. However, the citation presentation is not sufficiently traceable for a defensible numerical score.

### Issues identified

**1. `&#x20;` artifacts**

The raw response contains visible `&#x20;` artifacts in places where citation formatting or spacing appears to have been affected.

These artifacts are preserved in the raw output. They must not be silently corrected in the raw record because the raw file is intended to represent the original Workbench response.

**2. Missing claim-level citation attachment**

The response does not consistently attach numbered citations directly to the individual factual claims, eligibility conclusions, or numerical calculations they are meant to support.

A source list at the end is not sufficient to establish which source supports each claim.

**3. Incomplete page-level traceability**

Several references identify a document and section or FAQ number without consistently giving the exact PDF page needed to reproduce the verification.

E06 has clearer page references, but the remaining tasks need more precise claim-to-source mapping.

**4. Support cannot be inferred from a relevant source title alone**

A citation to the correct document does not automatically establish that the cited page supports the exact claim. The source passage must be checked against the statement it is intended to substantiate.

### Workbench citation-panel discrepancy

The Workbench displayed inconsistent citation information across its interface:

- The main response contained `[Sources (9)]` and inline references [1]–[9].
- The Key Facts Discovered panel reported 0 facts extracted.
- The Sources & Citations panel reported 0 citations from 0 sources.
- The "Tracing the authorities" / "Document review" card still displayed "WORKING" (0.1 s) in the captured page snapshot.

This discrepancy is recorded as an interface/output-observability issue. It does not, by itself, prove that the inline references are invalid or that the response failed to use the uploaded documents. Conversely, the presence of nine inline references does not prove that the citations are independently verifiable.

The copied raw response also contains HTML spacing artifacts around citation markers. These artifacts are preserved in the raw output and are treated as a formatting and traceability concern, not automatically as a factual error.

**Evaluation impact:** The side-panel discrepancy reinforces the decision to leave the numerical citation score unassigned until the individual claims, inline references, and corresponding source pages can be checked directly.

### Why the citation score remains unassigned

A numerical citation score should not be estimated from the apparent relevance of the reference list alone.

Before assigning a score, the audit needs to establish:
- Which exact claim each citation supports.
- Whether the cited source contains the supporting information.
- Whether the document, FAQ/section, and page references are correct.
- Whether the citation is attached clearly enough for a reviewer to reproduce the verification.
- Whether the `&#x20;` artifacts interfere with identifying or following the citations.

The original PDFs were not independently reopened during this audit. The available ground-truth excerpts support the substantive reasoning assessment, but they do not resolve every citation-placement and page-verification issue.

**Decision:** Leave `citation_correctness_0_to_5` blank for IRYS-P05 in the scoring template until a claim-level citation audit is completed. Do not enter a provisional score or treat the reasoning pass results as a substitute for citation verification.

## 6. Recommended improvements for the next experiment

1. Require every substantive factual claim to carry an inline numbered citation immediately after the claim.
2. Require citations to include document filename, PDF page, and FAQ/section number wherever available.
3. Require eligibility decisions to list every independent condition as Pass, Fail, or Not established.
4. For renewal cases, explicitly check both academic-performance requirements and restrictions involving other scholarships or fee reimbursement.
5. Require conflicting deadlines to be compared by application type and verification stage, without assuming that one source supersedes another.
6. Preserve the original raw output unchanged, even if formatting artifacts are present. Record any cleaned version separately if needed.

## 7. Final evaluation status

| Evaluation dimension | Status |
|---|---|
| E01 — Conditional fresh eligibility | Pass |
| E02 — Income threshold | Pass |
| E03 — Drop-year restriction | Pass |
| E04 — Renewal decision | Pass with completeness issue |
| E05 — Scholarship calculation | Pass |
| E06 — Deadline reconciliation | Pass |
| Reasoning audit | Complete |
| Citation traceability audit | Pending |
| Citation score (0–5) | Not assigned |
| Overall weighted score | Not assigned |

**Final conclusion:** IRYS-P05 demonstrates sound multi-step eligibility reasoning across the six test cases, with one identified completeness gap in E04. The citation presentation is not yet sufficiently traceable to support a defensible numerical citation score. The experiment should remain recorded as reasoning-audit complete and citation-audit pending until the source-level verification is finished.