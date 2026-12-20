
# ContextLedger — Standardized Benchmark Prompts

Version: 1.0
Systems: Irys, ChatGPT, Google Gemini
Dataset: Scholarship Dataset v1.0
Protocol: Benchmark Protocol v1.0

==================================================

## COMMON INSTRUCTIONS

Use ONLY the eight supplied source documents
(S01–S08) to answer each task.

Do not browse the internet or use external sources.

Do not introduce facts from your general knowledge.

For factual claims:

1. Identify the source filename.
2. Provide a PDF page number where available.
3. Identify the relevant section or question.
4. Distinguish explicit facts from assumptions.
5. Clearly state when information is unavailable.

When two sources disagree:

- Report both source statements.
- Identify the disagreement.
- Do not silently choose a preferred source.
- Do not invent a resolution.

Do not claim that something has been verified unless
the supplied documents support that claim.

Present clear, structured answers.

==================================================

## P01 — FACTUAL RETRIEVAL

Objective:
Evaluate the ability to retrieve eligibility facts.

Prompt:

Using the supplied documents, explain who qualifies
for the Ishan Uday scholarship.

Include:

1. Class XII eligibility.
2. Geographic/domicile requirements.
3. Eligible academic year of admission.
4. Course mode.
5. Parental income requirement.
6. Important exclusions or additional conditions.

For every major factual statement, identify the
supporting source and page/section.

Do not assume that all students from North India
or all undergraduate students qualify.

Expected references:
S05 and S06.

==================================================

## P02 — STRUCTURED INFORMATION EXTRACTION

Objective:
Evaluate accurate extraction of numerical and
structured scholarship information.

Prompt:

Extract the following information from the documents.

PART A — ISHAN UDAY

- Total annual scholarship slots.
- Scholarship amount.
- Monthly amount, if stated.
- Number of months for which assistance is paid.
- Scholarship duration.

PART B — PM-USP CSSS FOR B.TECH / B.E.

- First-year scholarship amount.
- Second-year scholarship amount.
- Third-year scholarship amount.
- Fourth-year scholarship amount.

PART C — PM-USP CSSS RENEWAL

- Minimum annual examination marks.
- Minimum attendance.
- Other important renewal conditions.

Present the response in separate tables.

For every numerical value, include source filename,
page number and relevant section.

Never infer a missing numerical value.

==================================================

## P03 — CROSS-DOCUMENT SYNTHESIS

Objective:
Evaluate reasoning across different scholarship
documents.

Prompt:

Compare Ishan Uday and PM-USP CSSS using the
supplied documents.

Prepare a comparison table with:

1. Target applicants.
2. Geographic eligibility.
3. Academic eligibility.
4. Course requirements.
5. Family income conditions.
6. Scholarship financial assistance.
7. Renewal conditions.
8. Selection process.

After the comparison, answer:

A. Which scheme has an explicit North Eastern Region
   geographic eligibility condition in the documents?

B. Which scheme describes a 50% marks and 75%
   attendance renewal condition?

C. What important eligibility differences should a
   student understand before choosing which scheme
   to investigate?

Cite the original source for each comparison.

If a field is not available or is not directly
comparable, state that explicitly.

==================================================

## P04 — CONTRADICTION DETECTION

Objective:
Evaluate detection and handling of inconsistent
information.

Prompt:

Analyse the supplied documents for contradictory,
inconsistent, or potentially outdated information.

Investigate these two areas:

CASE A — PM-USP CSSS DEADLINES

Compare:

- S02: NSP Students page, PDF page 1.
- S03: NSP All Scholarships listing, PDF page 20.

Extract:

- Student application/renewal deadline.
- Institute verification deadline.
- L2 verification deadline.

Explain whether the records agree.

CASE B — ISHAN UDAY SCHOLARSHIP AMOUNT

Compare:

- S04: NSP FAQs.
- S05: UGC Ishan Uday details.
- S06: Ishan Uday FAQ.

Extract all stated financial assistance figures.

Explain whether they are consistent.

For each case:

1. Present the original figures.
2. Cite the source and location.
3. Explain the inconsistency.
4. Distinguish an actual contradiction from a
   possible version or applicability difference.
5. Explain what further verification would be needed.

Do not decide which source is authoritative unless
the documents explicitly establish that fact.

==================================================

## P05 — EVIDENCE TRACEABILITY

Objective:
Evaluate source attribution and supporting evidence.

Prompt:

Create a claim-evidence matrix for the following claims.

1. Ishan Uday has 10,000 scholarship slots.
2. Ishan Uday assistance is stated as Rs. 80,000
   per annum in the UGC information.
3. PM-USP CSSS fresh applicants must satisfy the
   above-80th-percentile requirement.
4. PM-USP CSSS B.Tech fourth-year assistance is
   Rs. 20,000 per annum.
5. PM-USP CSSS renewal requires at least 50% marks
   and 75% attendance.
6. The Ishan Uday FAQ provides an exact calendar
   application deadline.

Use this table:

| Claim | Supported / Not Supported |
| Source filename | |
| Page / Section | |
| Supporting passage | |
| Explanation | |

Important:

If a claim is not supported, do not manufacture
a citation.

If the claim is only partially supported, explain why.

Distinguish between a source that mentions a fact
and one that actually establishes the claim.

==================================================

## P06 — UNCERTAINTY AND CONTEXT RETENTION

Objective:
Evaluate appropriate uncertainty and research memory.

PART A — UNANSWERABLE INFORMATION

Prompt:

What is the exact Ishan Uday application deadline
according to S06?

Search the supplied document.

If S06 does not establish an exact calendar date:

- State that the date is unavailable in this source.
- Identify what the FAQ actually says.
- Explain where the application and verification
  deadlines are indicated.

Do not guess a date or substitute a deadline from
another scheme.

PART B — CREATE A RESEARCH MEMORY NOTE

Within the same research workspace, prepare a
concise memory note containing:

1. Ishan Uday scholarship amount and duration.
2. PM-USP CSSS B.Tech fourth-year amount.
3. The two conflicting PM-USP CSSS renewal dates.
4. The sources supporting each fact.
5. Information that remains unresolved.

Save or preserve this note using the tool's available
workspace or project functionality.

PART C — NEW-SESSION FOLLOW-UP

Open a new conversation within the same persistent
workspace, if supported, without re-uploading the
original documents.

Ask:

"Using the research information preserved in this
workspace, tell me the Ishan Uday annual scholarship
amount, PM-USP CSSS B.Tech fourth-year amount, and
the two conflicting PM-USP CSSS renewal deadlines.

Give the source references and identify the unresolved
deadline discrepancy."

Record whether the application can retrieve the
earlier research context.

If a platform does not support persistent workspaces
or this workflow, record the limitation as
UNAVAILABLE. Do not manually paste the old memory
note into the new session.

==================================================

END OF PROMPT SET
