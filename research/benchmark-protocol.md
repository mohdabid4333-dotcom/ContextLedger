
# ContextLedger Research Benchmark Protocol

**Protocol version:** 1.0  
**Date:** 21 December 2026  
**Project:** ContextLedger  
**Competition:** IRYS Presents Prove & Build

---

## 1. Research Title

A Comparative Evaluation of AI Research Workflows:
Irys vs ChatGPT vs Google Gemini.

## 2. Problem Statement

AI tools are increasingly used for research involving
multiple documents and complex information.

However, users may face difficulties with:

- Verifying AI-generated factual claims.
- Locating original supporting evidence.
- Identifying contradictions across documents.
- Detecting fabricated or unsupported information.
- Preserving research context across sessions.

This research investigates how effectively different
AI interfaces support reliable, evidence-based research.

## 3. Primary Research Question

How reliably do Irys, ChatGPT, and Google Gemini
support evidence-grounded, multi-document research
when given the same source material and tasks?

The comparison will examine:

1. Factual accuracy.
2. Source and citation correctness.
3. Information completeness.
4. Cross-document reasoning.
5. Contradiction detection.
6. Uncertainty handling.
7. Context retention across follow-up interactions.

## 4. Research Objectives

- Evaluate all three AI interfaces using identical tasks.
- Measure factual correctness against independently
  prepared reference answers.
- Examine citation quality and source traceability.
- Identify common AI research workflow failures.
- Discover opportunities for improving research reliability.
- Use empirical findings to guide ContextLedger development.

## 5. Systems Under Evaluation

The study will evaluate:

1. Irys Web interface.
2. ChatGPT.
3. Google Gemini.

The study evaluates the user-facing tools and workflows,
not merely their underlying foundation models.

Where available, record the displayed model/version,
subscription tier, date and relevant interface features.

## 6. Benchmark Dataset

The benchmark will use approximately 5–8 publicly
available documents from reliable sources.

Preferred material:

- Official scholarship notices.
- Internship eligibility documents.
- Public policy documents.
- Updated announcements.
- Documents containing verifiable requirements.

A ground-truth answer sheet will be prepared before
running the experiments.

Every reference answer should include:

- Correct factual information.
- Original source URL.
- Document name.
- Relevant page number.
- Supporting passage.

## 7. Benchmark Tasks

### Task 1: Fact Retrieval

Retrieve specific information from the supplied documents.

Measure factual accuracy and evidence correctness.

### Task 2: Structured Extraction

Extract deadlines, eligibility conditions,
requirements and other structured information.

Measure completeness and extraction accuracy.

### Task 3: Cross-document Synthesis

Combine information from multiple documents.

Measure reasoning quality and factual consistency.

### Task 4: Contradiction Detection

Identify conflicting statements across documents.

Measure conflict identification and explanation.

### Task 5: Evidence Traceability

Identify the exact documents, pages and passages
that support individual claims.

Measure citation correctness.

### Task 6: Uncertainty and Context Retention

Ask questions whose answers are absent from the documents.
Then perform follow-up questions and assess retention
of relevant information.

Measure hallucination resistance and context continuity.

## 8. Evaluation Rubric

Each criterion will receive a score from 0 to 5.

| Criterion | Weight |
|---|---:|
| Factual accuracy | 25 |
| Citation correctness | 20 |
| Completeness | 15 |
| Cross-document reasoning | 15 |
| Contradiction handling | 10 |
| Context retention | 10 |
| Uncertainty handling | 5 |
| TOTAL | 100 |

Weighted score for each criterion:

(Score / 5) × Criterion Weight

The overall score is the sum of weighted scores.

An unavailable interface capability will be recorded
as unavailable and reported separately. For an
end-user workflow comparison, it will also be
treated as a capability gap in the product evaluation.

## 9. Experiment Controls

For fair comparison:

- Use identical documents for all three systems.
- Use identical prompts.
- Preserve the original document order.
- Avoid giving one system additional information.
- Record the displayed model/version when available.
- Record account and interface limitations.
- Record the date and approximate response time.
- Preserve raw outputs without editing them.
- Do not use one AI system to prepare another system's
  ground-truth evaluation answers.

Where possible, disable external browsing so the
test focuses on the supplied sources. Record cases
where this is unavailable or cannot be controlled.

## 10. Experiment Size

Primary experiment:

6 benchmark tasks × 3 AI systems = 18 primary runs.

Additional repeat runs may be performed to examine
inconsistent results.

Every run will have a unique identifier.

## 11. Expected Research Outputs

- Benchmark methodology.
- Ground-truth answer sheet.
- Raw AI outputs.
- Comparative scoring spreadsheet.
- Performance comparison charts.
- Error and failure analysis.
- Identified product opportunities.
- Final research report.

## 12. Product Development Connection

Research findings will determine ContextLedger's
product requirements.

Potential features include:

- Persistent research workspaces.
- Structured claim management.
- Source and evidence linking.
- Contradiction tracking.
- AI output comparison.
- Unverified claim identification.
- Exportable research reports.

These features are hypotheses, not predetermined
research conclusions.

## 13. Limitations

- The experiment uses a relatively small document set.
- Results represent specific interface versions and
  access conditions at the time of testing.
- A single researcher may introduce evaluation bias.
- A small number of runs cannot establish universal
  performance superiority.
- API access limitations may restrict some experiments.

All findings will be reported transparently.

## 14. Citation Scoring Convention

Citation scoring is performed at the level of each
numbered reference entry.

Each numbered reference carries equal weight.

Credit allocation:

- SUPPORTED: 1.0
- PARTIALLY SUPPORTED: 0.5
- UNSUPPORTED: 0
- WRONG PAGE / SECTION: 0

Citation correctness score:

5 × (Total citation credit / Total references audited)

Citation scores may contain decimals.

The same scoring convention must be applied to
Irys, ChatGPT and Google Gemini.

A wrong page or section is a citation failure.
It does not automatically establish that the
underlying factual statement is false.

The evaluator must assess factual accuracy separately.

For tasks that do not evaluate a particular criterion,
record N/A rather than awarding zero.

An overall task score must only be calculated after
all applicable criteria have been evaluated.

Any excluded criteria and the applicable weight
must be documented.

---

**Research status:** Dataset, ground truth and experiment
protocol finalized. Benchmark execution in progress.  
**Next milestone:** Complete remaining benchmark runs (P02–P06 across Irys, ChatGPT, and Gemini) and comparative analysis.
