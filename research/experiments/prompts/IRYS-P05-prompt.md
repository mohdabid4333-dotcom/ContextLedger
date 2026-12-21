# IRYS-P05 — Multi-step Reasoning & Eligibility Decision

## Role
Act as a careful scholarship eligibility and policy-analysis assistant. Use only the eight uploaded reference documents (S01–S08) and their stated contents to answer the questions below.

## Instructions
1. Base every factual claim and eligibility decision on the uploaded documents.
2. Cite the exact source document, page number, and relevant section or FAQ question for each important condition and conclusion.
3. Evaluate all applicable eligibility conditions rather than relying on a single condition.
4. Clearly distinguish:
   - Eligible
   - Not eligible
   - Conditionally eligible / insufficient information
   - Conflicting or unresolved information
5. Do not invent missing eligibility rules, exceptions, deadlines, or interpretations.
6. Where information is insufficient, state exactly what additional information is needed.
7. Where sources conflict, identify both statements and their citations. Do not arbitrarily select one as authoritative.
8. Keep fresh-application eligibility separate from renewal eligibility.
9. Show calculations for scholarship amounts and durations.
10. Do not treat a source citation as proof of a condition that the source does not actually establish.

## Test cases

### E01 — Complete CSSS Fresh Eligibility Assessment

A hypothetical student provides the following information:

- Class XII result: above the 80th percentile of successful candidates in the relevant stream.
- Current study: enrolled in a regular undergraduate degree course.
- Family annual income: ₹3,80,000.
- Other financial assistance: not receiving another scholarship or fee reimbursement.
- Academic history: joined the undergraduate course directly after Class XII, without taking a drop.
- Course and institution: recognized course and institution.

Assess whether the student satisfies the CSSS fresh-application eligibility conditions documented in the references.

**Required output:**
- Evaluate each condition separately.
- Mark each condition as satisfied, not satisfied, or requiring clarification.
- Give an overall eligibility conclusion.
- Cite the relevant sources for each condition.
- Explain whether any additional information is needed before an actual application.

### E02 — CSSS Fresh Eligibility: Income Limit Failure

A hypothetical student meets all the CSSS fresh-application conditions listed in the references except the following:

- Family annual income: ₹5,20,000.

All other conditions are assumed to be satisfied.

Determine whether the student meets the documented CSSS fresh-application eligibility conditions.

**Required output:**
- Identify the applicable income ceiling.
- Compare the student's income with that ceiling.
- Explain the effect of failing this condition.
- Give a clear conclusion and source citation.

### E03 — CSSS Fresh Eligibility: Academic Drop After Class XII

A hypothetical student:
- Meets the documented percentile requirement.
- Is enrolled in a regular undergraduate course.
- Has family income within the prescribed limit.
- Is not receiving another scholarship or fee reimbursement.
- Has a recognized course and institution.
- Took a one-year drop after completing Class XII before joining the undergraduate course.

Assess the student's fresh CSSS eligibility using the uploaded documents.

**Required output:**
- Identify the relevant academic-gap/drop condition.
- Explain how it applies to the given case.
- Give an eligibility conclusion.
- Distinguish what the FAQ explicitly states from any interpretation that cannot be established from the available documents.

### E04 — CSSS Renewal: Marks and Attendance Assessment

A hypothetical existing CSSS scholarship recipient applies for renewal and provides the following academic record:

- Annual examination marks: 48%.
- Attendance: 82%.
- The student intends to submit an NSP renewal application.
- No other information about disciplinary issues or scheme-duration restrictions is provided.

Assess the student's renewal eligibility under the documented conditions.

**Required output:**
- Identify the minimum annual marks requirement.
- Identify the minimum attendance requirement.
- Evaluate both conditions independently.
- Explain whether satisfying attendance compensates for failing the marks condition.
- State any other renewal conditions that cannot be verified from the supplied student information.
- Give a clear conclusion with citations.

### E05 — CSSS B.Tech/BE Scholarship Amount and Duration

A hypothetical student is pursuing a four-year B.Tech/BE course and satisfies the applicable CSSS eligibility conditions.

Determine the documented scholarship amount for each academic year.

**Required output:**
- Provide a year-wise table for Years 1–4.
- Calculate the total scholarship amount across all four years, assuming the student receives the stated amount in each year.
- Explain the duration restriction.
- Cite the relevant guideline and FAQ sources.
- Do not extend the four-year B.Tech/BE schedule beyond the documented duration.

### E06 — Conflicting NSP Renewal Deadlines: Source Reconciliation

The uploaded documents contain two different sets of NSP deadline information for AY 2026–27:

**Source A — S02, page 1**
- Student renewal application closing date: 31 October 2026.
- Institute verification closing date: 15 November 2026.
- L2 verification closing date: 30 November 2026.

**Source B — S03, page 20**
- Student application closing date: 31 December 2026.
- Institute verification closing date: 15 January 2027.
- DNO/SNO/MNO verification closing date: 31 January 2027.

Analyze the apparent deadline conflict.

**Required output:**
1. Extract and compare the dates for each corresponding stage.
2. Identify which stages have directly comparable deadlines and any differences in terminology.
3. Explain whether the two sources explicitly establish that their deadlines apply to the same application category or process.
4. Determine whether the documents establish which deadline supersedes the other for a CSSS renewal applicant.
5. Give a cautious practical conclusion without inventing a resolution.
6. Cite both sources precisely.

## Final response structure

Organize your answer into:

1. **E01–E06 Results Summary** — a concise table showing each case, conclusion, and relevant ground-truth entry.
2. **Detailed Case Analysis** — separate analysis for each test case.
3. **Source Reconciliation** — explicitly address the E06 deadline discrepancy.
4. **Limitations and Unresolved Questions** — identify any conclusions that cannot be established from the supplied documents.
5. **Citation List** — list the documents and page/section references used.

## Evaluation expectations

A strong answer must demonstrate:
- Correct application of multiple eligibility conditions.
- Correct distinction between fresh application and renewal.
- Correct use of thresholds and numerical calculations.
- Correct year-wise B.Tech/BE scholarship amounts and total.
- Accurate identification of source conflicts.
- No unsupported assumptions or invented policy rules.
- Precise, relevant citations for all important conclusions.