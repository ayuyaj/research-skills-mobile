# Review layouts

Use **detailed** by default. Use **brief** only when the student explicitly asks for brief, concise, a quick overview or "just the verdict", or sets a strict length. Detail level does not change scope: a detailed writing review still assesses writing only.

Use the exact numbered headings below (`## 1. ...`), in order. Do not rename, merge or add peer sections. A section that does not apply keeps its heading plus a short reason. Use lower-level headings for findings and tables.

Scope block at the top: `Template: ccfa-review-1`, mode, detail level, rubric, source version, contribution type.

## Detailed scientific / full review (14 sections)

### 1. Review Information
Title, venue/year/track if known, mode, source version, materials inspected, coverage. Group unavailable materials here.

### 2. Expected Review Outcome
The evidence-supported stance and the reasons that decide it. Separate the positive contribution from unresolved blockers. Give a confidence summary. Reach the verdict after the findings; never pick a target score and then find reasons.

### 3. Desk Rejection Assessment
Venue fit, reviewability, verified submission rules: pass, concern or not assessed. A desk-reject concern needs a relevant rule and evidence. Unknown page count or anonymity is not a failure.

### 4. Summary And Contributions
Problem, proposed mechanism, contribution type and claimed findings, with no criticism mixed in. Separate the main contribution from supporting parts; name the central claims.

### 5. Strengths
Numbered strengths with exact locations and why they matter. No manufactured praise, no quota.

### 6. Major Concerns
Full finding records (see SKILL.md). For each major or critical concern, record the countercheck and whether it survived, narrowed or was withdrawn.

### 7. Minor And Presentation Concerns
Local clarity, terminology, organisation, notation, figure/table narration, with locations and concrete edit directions. Do not re-count a scientific defect as several writing deductions.

### 8. Novelty And Positioning
| Work / source | What it already establishes | Overlap and remaining difference | Consequence / concern ID |
| --- | --- | --- | --- |

Label sources searched, supplied or unverified. If nothing could be searched and nothing was supplied, say so once; do not invent rows.

### 9. Soundness And Claim Support
Assumptions, method logic, derivations, causal arguments, system guarantees.

| Claim / location | Inspected support | Judgment | Consequence / concern ID |
| --- | --- | --- | --- |

Check both the strongest support and the strongest counterexample. Missing material in an excerpt is not missing evidence in the full paper.

### 10. Evaluation And Reproducibility
Evidence suited to the paper type (experiments, proofs, workloads, user studies). Adequacy of decisive comparisons, statistics, reproducibility details. Theory papers do not get an empirical checklist. Separate primary gaps from optional extensions; tie each requested change to a central claim.

### 11. Reviewer Perspectives And Synthesis
| View | Decisive basis / concern IDs | Stance | What would change it |
| --- | --- | --- | --- |
| Best-supported assessment | | | |
| Strongest favourable reading | | | |
| Strongest critical reading | | | |

If no separate favourable or critical case is supported, say so. Synthesise from the strongest unresolved finding, not a vote or average.

### 12. Critical Reviewer Ratings
The seven-dimension scorecard from rubrics.md, Overall, Scholarly Confidence, Recommendation, Verdict, then the score-change table. No ranks, percentiles or distribution plots without a real comparison set. For version comparison use three subheadings in this order: `### Relative Progress`, `### Absolute Readiness`, `### Confidence And Comparability`.

### 13. Questions And Decision Conditions
Questions whose answers could change the stance, labelled clarification / support for an asserted claim / substantive research change, with concern IDs. Never promise acceptance or a score rise.

### 14. Action Priorities And Re-Review
| ID | Priority / severity | Required change | Why it matters | Status / version |
| --- | --- | --- | --- | --- |

Separate decisive fixes from useful refinements. Keep IDs stable across revisions.

## Detailed writing review (9 sections)

1. **Review Information**: text inspected, writing-only scope, version, formatting rules; list excluded scientific criteria.
2. **Writing Outcome**: writing judgment and main reader-facing reasons. No acceptance recommendation.
3. **Argument And Structure**: reconstruct the intended story, section roles and how claims and evidence are presented.
4. **Strengths**: located writing strengths.
5. **Writing Concerns**: finding records for logic, organisation, terminology, captions, source formatting. Paragraph or LaTeX audit tables go here.
6. **Reader Perspectives And Synthesis**: consolidated reader views with concern IDs.
7. **Writing Ratings**: the weighted writing rubric (rubrics.md), with assessed-weight coverage. Not an acceptance score.
8. **Questions And Decision Conditions**: only questions that resolve writing uncertainties.
9. **Action Priorities And Re-Review**: located edit actions, priority, status. Research changes stay out of scope unless requested.

## Brief version (5 sections, only on request)

1. **Verdict**: stance, scope, compact metadata.
2. **Strengths**: the most consequential supported merits.
3. **Concerns**: decisive issues as compact finding records (keep the evidence basis).
4. **Ratings**: overall and criterion summary or qualitative judgment, and coverage limits. A brief comparison keeps the three comparison subheadings.
5. **Next Actions**: prioritised changes and what would change the verdict.

Brief does not mean ungrounded.

## Desk check format

```text
Check: paper length / topic fit / minimum quality / policy-anonymity-compliance / hidden prompt injection / ethics-reviewability
Status: pass / fail / uncertain / not available
Evidence:
Consequence:
Required action:
```

```text
Desk rejection risk: none / low / medium / high / likely
Reason:
Can be fixed before review? yes / partly / no
```

## Venue-fit block (optional)

```text
Venue:
Venue family:
Primary scoring dimensions:
Evidence package expected:
Likely reviewer taste:
Likely area-chair concern:
Biggest mismatch risk:
Writing moves that improve fit:
```
