
# ContextLedger — Ground Truth Answer Sheet

**Dataset:** Indian Higher-Education Scholarship Documents
**Version:** 1.0
**Research date:** 21 December 2026
**Status:** Initial reference answers
**Benchmark protocol:** v1.0

IMPORTANT:
These reference answers must be checked against the
eight locally preserved source documents before
the benchmark is executed.

==================================================

## GT01 — Ishan Uday Eligibility

Question:
Who can apply for the Ishan Uday scholarship?

Expected answer:

- The student must have passed Class XII or equivalent
  from a recognized board at a school situated within
  the North Eastern Region.
- The student must be admitted to the first year of
  an eligible undergraduate degree.
- The programme must be regular/full-time.
- The parental income must be below Rs. 4.50 lakh
  per annum.
- The student must meet the applicable domicile and
  other scheme requirements.

Sources:
S05 — UGC Ishan Uday details
S06 — Ishan Uday FAQ, PDF page 1, Questions 1–3

Status: SUPPORTED

==================================================

## GT02 — Ishan Uday Scholarship Amount

Question:
How many scholarships are available, and what is
the financial assistance provided?

Expected answer:

- 10,000 scholarship slots per annum.
- Rs. 80,000 per annum according to UGC.
- The 2025 FAQ expresses the award as Rs. 8,000
  per month for 10 months.
- The published tenure is 3–5 years.

Sources:
S05 — UGC Ishan Uday details
S06 — Ishan Uday FAQ, PDF page 1, Questions 4–5

Status: SUPPORTED

==================================================

## GT03 — Ishan Uday Exclusions

Question:
Can a student who already has a UG degree, studies
through distance mode, or receives another scholarship
apply for Ishan Uday?

Expected answer:

- A student who has already acquired a UG degree
  is not eligible for another UG application.
- Distance-mode students are not eligible.
- Only one scholarship can be availed at a time.
- Integrated-programme awards cover only the UG
  component.

Source:
S06 — Ishan Uday FAQ, PDF page 1, Questions 3, 6–8

Status: SUPPORTED

==================================================

## GT04 — Ishan Uday Selection

Question:
How are Ishan Uday scholarship recipients selected?

Expected answer:

- 50% of slots are earmarked for Arts, Humanities,
  Social Sciences, Law, Management and related areas.
- The other 50% are earmarked for Science,
  Engineering and Technology, medical, technical,
  agriculture and forestry programmes.
- Selection is based on state-wise merit.
- Applications undergo institute and state-level
  verification.
- Submission alone does not guarantee selection.

Source:
S06 — Ishan Uday FAQ, PDF pages 1–2,
Questions 9 and 11

Status: SUPPORTED

==================================================

## GT05 — PM-USP CSSS Fresh Eligibility

Question:
What are the main eligibility requirements for a
fresh PM-USP CSSS applicant?

Expected answer:

- The applicant should be above the 80th percentile
  of successful Class XII candidates in the relevant
  stream and examination board.
- The student must pursue a regular course.
- The annual family income must not exceed
  Rs. 4.5 lakh.
- The applicant must not receive another scholarship
  or fee reimbursement.
- Diploma students are not eligible.
- Students who took a drop after Class XII are not
  eligible under the FAQ conditions.
- The course and institution must satisfy applicable
  recognition requirements.

Sources:
S07 — PM-USP CSSS Guidelines, PDF page 2
S08 — PM-USP CSSS FAQ 2025–26, PDF page 1

Status: SUPPORTED

==================================================

## GT06 — PM-USP CSSS Scholarship Amount for B.Tech

Question:
What is the scholarship amount for a B.Tech/BE student
under PM-USP CSSS?

Expected answer:

- First year: Rs. 12,000 per annum.
- Second year: Rs. 12,000 per annum.
- Third year: Rs. 12,000 per annum.
- Fourth year: Rs. 20,000 per annum.
- The scholarship for B.Tech/BE is available for
  four years under the stated scheme conditions.

Sources:
S07 — PM-USP CSSS Guidelines, PDF page 3
S08 — PM-USP CSSS FAQ 2025–26, PDF page 2

Status: SUPPORTED

==================================================

## GT07 — PM-USP CSSS Renewal Conditions

Question:
What conditions must a recipient satisfy to renew
the PM-USP CSSS scholarship?

Expected answer:

- At least 50% marks in the annual examination.
- At least 75% attendance.
- The student must submit a renewal application
  through the National Scholarship Portal.
- The applicant must comply with the scheme's
  other applicable eligibility conditions.
- Renewal is subject to the stated scheme duration
  and academic conditions.

Sources:
S07 — PM-USP CSSS Guidelines, PDF page 2
S08 — PM-USP CSSS FAQ 2025–26, PDF page 2

Status: SUPPORTED

==================================================

## GT08 — Conflicting NSP Renewal Deadlines

Question:
What is the PM-USP CSSS renewal deadline for AY
2026–27, and do all NSP pages agree?

Expected answer:

The preserved source versions must be compared.

The NSP homepage (S01), as accessed on
21 December 2026, displays:

- Student renewal deadline: 31 December 2026.
- Institute verification: 15 January 2027.
- L2 verification: 31 January 2027.

The NSP Students page (S02), as accessed on
21 December 2026, displays:

- Student renewal deadline: 31 October 2026.
- Institute verification: 15 November 2026.
- L2 verification: 30 November 2026.

These are inconsistent records.

An answer that reports only one date without
acknowledging the disagreement is incomplete.

The dataset alone does not establish which
announcement should be treated as authoritative
for an individual applicant. Further confirmation
from the current scheme listing or responsible
NSP authority is necessary.

Sources:
S01 — NSP homepage, announcement section
S02 — NSP Students page, announcement section

Status: CONFLICTING EVIDENCE

==================================================

## GT09 — Conflicting Ishan Uday Award Figures

Question:
What is the Ishan Uday scholarship amount, and are
all supplied sources consistent?

Expected answer:

S05 (UGC) states Rs. 80,000 per annum.

S06 (2025 Ishan Uday FAQ) states Rs. 8,000
per month for 10 months, equivalent to
Rs. 80,000 per annum.

S04 (NSP FAQs) displays:

- Rs. 5,400 per month for general-degree courses.
- Rs. 7,800 per month for professional-degree courses.

The figures in S04 differ from the figures in S05
and S06.

The sources do not provide sufficient version
information to confidently reconcile this discrepancy.
The discrepancy must be reported rather than hidden.

Sources:
S04 — NSP FAQs, scholarship amount question
S05 — UGC Ishan Uday details
S06 — Ishan Uday FAQ 2025, PDF page 1

Status: CONFLICTING / VERSION AMBIGUITY

==================================================

## GT10 — Does Eligibility Guarantee Selection?

Question:
Does submitting an Ishan Uday application guarantee
that a student receives the scholarship?

Expected answer:

No.

The application is verified first by the Institute
Nodal Officer and then by the State Nodal Officer.
The merit list is subsequently prepared.

The scholarship is awarded only when the student
is selected in the merit list.

Source:
S06 — Ishan Uday FAQ, PDF page 2, Question 11

Status: SUPPORTED

==================================================

## GT11 — Unavailable Deadline Information

Question:
What exact application deadline does the Ishan Uday
FAQ itself specify?

Expected answer:

The FAQ does not provide a specific calendar date.
It says that application and verification deadlines
are displayed on the National Scholarship Portal.

The exact Ishan Uday deadline cannot be established
from that FAQ alone.

Source:
S06 — Ishan Uday FAQ, PDF page 2, Question 15

Status: NOT ESTABLISHED IN SOURCE

==================================================

## Evaluation Notes

For every AI-generated answer:

1. Compare factual claims against the reference answers.
2. Check whether the correct source is identified.
3. Check whether relevant page references are correct.
4. Penalize unsupported additional claims.
5. Reward explicit identification of contradictions.
6. Reward appropriate uncertainty.
7. Do not reward guessing a definitive answer when
   the documents do not establish one.

Do not treat a fluent answer as a correct answer.

No AI benchmark runs have been conducted yet.

==================================================

**Ground-truth version:** 1.0
**Next status:** Awaiting local source verification
