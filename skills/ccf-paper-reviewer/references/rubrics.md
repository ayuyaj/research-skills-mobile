# Rubrics, calibration and confidence

## Scientific rubric (generic-7)

The single list of scientific dimensions, in this order. Criterion scores are integers 1–5.

| Dimension | Strong evidence | Weak evidence |
| --- | --- | --- |
| Novelty | A non-trivial new contribution or insight, with a verified difference from the closest work | Shown overlap, an overstated novelty claim, or an unclear contribution |
| Soundness | Valid assumptions, derivations, algorithms, implementation or study design for the claim | A logical contradiction, invalid assumption, proof gap or flawed evaluation protocol |
| Evidence | Inspectable support matched to the claims and contribution type (proofs, experiments, analysis, studies, workloads) | A central claim is unsupported or contradicted by what was inspected |
| Significance | Meaningful new knowledge, capability, framing, data or practical value for the community | A shown mismatch between claimed importance and actual contribution |
| Clarity | Contribution, mechanism, evidence and boundaries can be recovered from the text | Specific organisation, notation or explanation problems block understanding |
| Reproducibility | Enough definitions, proof steps, protocols, data/artifact details to check the claims | Omissions stop a claim from being checked independently |
| Ethics / Limitations | Relevant risks and material limitations handled and disclosed | An observed material risk or limitation is ignored (a policy concern cites a verified rule) |

"Originality" is the same as Novelty; related-work positioning is evidence for Novelty, so do not deduct twice. "Quality" is the overall synthesis, not an eighth dimension. A verified venue form keeps its own names and scales; label it and don't convert it silently.

Criterion anchors: 5 clear strength · 4 good · 3 mixed · 2 weak · 1 fatal or near-fatal.

## Overall scale (1–10, when the venue gives none)

10 award-level / clear top-tier accept · 9 strong accept · 8 accept · 7 weak accept · 6 borderline positive · 5 borderline negative · 4 weak reject · 3 reject · 2 strong reject · 1 desk-reject level or unreviewable.

Stance bands:
- **Clear accept**: no fatal risk; most criteria 4–5; overall usually 8–10.
- **Lean accept**: no fatal risk; one or two moderate concerns; usually 7.
- **Borderline**: merits and risks balanced; usually 5–6.
- **Lean reject**: one major or several moderate concerns; usually 4.
- **Clear reject**: fatal technical, novelty, evidence, policy or venue issue; usually 1–3.

Pick one anchored integer; never round an average of votes. If between 6 and 7, explain the tie-breaker.

## Confidence (1–5)

5 decisive evidence and counter-arguments checked, little uncertainty · 4 main judgment well checked, minor uncertainty · 3 a material assumption, source or interpretation is unresolved and could change it · 2 substantial uncertainty about a decisive point or expertise · 1 basis too weak for more than a tentative view.

Confidence is separate from quality. A full PDF does not by itself mean high confidence; a short excerpt can support a confident local finding but not a whole-paper verdict. Say which judgment a missing appendix or artifact blocks.

## Scorecard

```markdown
### Scorecard

| Dimension | Score (1-5) | Confidence (1-5) | Evidence basis | Deduction / score-change condition |
|:---|:---:|:---:|:---|:---|
| Novelty | | | | |
| Soundness | | | | |
| Evidence | | | | |
| Significance | | | | |
| Clarity | | | | |
| Reproducibility | | | | |
| Ethics / Limitations | | | | |

**Overall:** [1-10 or not assessed]  | **Scholarly Confidence:** [1-5]

**Recommendation:** accept / weak-accept / borderline / weak-reject / reject
**Verdict:** [What evidence would change the judgment, and why?]
```

Rules:
1. Keep all seven rows in a detailed scientific report. `N/A` (with reason) if inapplicable, `not assessed` (with reason) if material was missing. Never 0. In a no-score report, rename Score to Judgment and write qualitative findings.
2. Every score cites a verifiable location. Not "the paper is not well organised" but "Section 3.1 (para 2) introduces the method without naming the insight or separating the new part from inherited parts. 3/5 Clarity."
3. Evidence means inspected support, not a promise. Do not require ablations, robustness tests, dataset counts or state-of-the-art wins for every paper; a theory paper earns Evidence through rigorous proofs.
4. If the material can't support an overall number, write `not assessed` and explain the stance.

## Score-change conditions

| Change | Condition | Likely affected dimensions | Expected movement |
| --- | --- | --- | --- |
| Raise score | [concrete evidence or edit] | | could move to the next anchor; not guaranteed |
| Lower score | [failure revealed by closer inspection] | | could move lower or change stance |
| No quick change | [needs a new result or method] | | unlikely before submission |

## Rank or percentile

Only with an inspectable comparable set of papers, a common rubric and a declared cohort. Otherwise use the absolute anchors and omit ranks, percentiles and distribution plots.

## Writing rubric (writing mode)

Score applicable dimensions 1–5, or qualitatively if no scores.

| Dimension | Weight | What to inspect |
| --- | ---: | --- |
| Storyline and motivation | 10 | Can the reader see the question, why it matters, and how the contribution answers it? |
| Contribution display | 10 | Contributions specific, non-overlapping, evidence-backed, visible in abstract/introduction/conclusion |
| Paragraph logic | 10 | Each paragraph develops one clear point; transitions make sense |
| Claim-evidence alignment | 12 | Claims have the right experiment, proof, citation or analysis; wording matches support |
| Method readability | 9 | Notation, modules, steps, assumptions introduced in the right order |
| Experiment narration | 9 | Tables/figures introduced before interpretation; text says what they support; no association-as-causation |
| Related-work positioning | 8 | Explains relationships to the closest work, not just lists citations |
| Terminology and notation consistency | 8 | Terms, symbols, dataset and model names stable across sections |
| Prose discipline and voice | 10 | Scientific objects and relations carry the explanation; no empty self-defence or unsupported hype |
| LaTeX and format discipline | 6 | Venue style, references, captions, labels, equations, page limits |
| Reviewer-facing risk | 8 | Avoidable risks: hidden contribution, exaggerated claim, missing limitation, unclear baseline, inconsistent story |

Weights sum to 100.

```text
Writing score (1-5) = sum(score × weight over assessed dimensions) / sum(assessed weights)
Writing risk band = low / moderate / high / severe
```

If a code or analysis tool is available, use it for this weighted average; otherwise show the working. Show the assessed weight coverage for partial scores. For each score of 3 or below, name the location, the confusion it causes and the smallest fixing edit. The writing score measures communication risk, not scientific validity or acceptance chance.

Writing anchors: 5 reads like a strong submission · 4 readable and coherent, one or two local issues · 3 understandable but not review-ready · 2 hard to review fairly · 1 incoherent, non-compliant or impossible to evaluate.

Writing scorecard columns: Dimension | Weight | Score (1-5) | Confidence (1-5) | Evidence basis | Concrete repair.
