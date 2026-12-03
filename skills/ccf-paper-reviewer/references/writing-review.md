# Writing review

Diagnoses how the paper communicates its science. It is not scientific validation. Writing-only scope never produces an acceptance score or asks for new experiments.

## Intake

Venue/year/track and paper type (or "generic CS conference" assumed); scope (abstract, section, full paper, appendix, LaTeX source, revised draft); mode (quick scan, standard review, paragraph-by-paragraph, LaTeX/format audit, consistency audit, revision planning); missing materials that limit confidence.

## Full writing review checklist

- Summarise the intended story in one sentence.
- Read abstract, introduction, contribution list, headings, figures/tables and conclusion before local comments.
- Check contributions as the paper states them: specific, non-overlapping, supported.
- Check the problem → gap → root challenge → insight chain.
- Include claim-evidence alignment for major claims.
- Check terminology, notation, dataset and model names across sections.
- Check related work for closest-work positioning, not citation count.
- Check figures, tables, captions, equations and algorithms when present; LaTeX when source is given.
- Severity comes from the actual consequence, never from a word or style pattern alone.

## Paragraph review

Give paragraphs stable IDs: `Abstract-P1`, `Intro-P1`, `Intro-P2`, `Related-P1`, `Method-P1`, `Experiments-P1`, `Conclusion-P1`, `Appendix-P1`.

For each paragraph check:
1. **Role**: hook, problem, gap, claim, method overview, evidence, limitation, transition, related-work contrast, result interpretation or summary.
2. **Main message**: the one sentence a reviewer should remember.
3. **Fit**: right section, right position.
4. **Logic**: cause→effect, general→specific, claim→evidence or contrast.
5. **Evidence**: claims supported, or need citation, result or qualification.
6. **Redundancy**: repeats earlier material or belongs in an appendix.
7. **Prose discipline**: empty defensive framing, unexplained labels, punctuation chains or hype hiding the meaning. Normal author voice and long connected sentences are not defects in themselves.
8. **Edit action**: keep, reorder, split, merge, cut, move, qualify, expand or rewrite.

Table (only when paragraph-by-paragraph output is explicitly requested):

```text
ID:
Current role:
Reviewer takeaway:
Main problem:
Concrete edit:
Severity: critical / major / minor, or no issue
```

Severity: **critical** = defeats the central argument or makes its meaning unreliable; **major** = materially blocks understanding or support for an important claim; **minor** = local clarity issue. A sound paragraph has no issue.

Signals to check in context: central-contribution paragraph that doesn't state the novelty; strong empirical claim with no table/figure reference; terminology shift that changes the contribution's meaning; paragraph contradicting another section; notation used before it is defined; numbers reported without saying what they support; a limitation hidden after a broad claim; related-work paragraph missing the closest comparison axis.

For long papers, prioritise abstract, introduction, conclusion, contribution paragraphs, method definitions and result paragraphs.

## Prose anti-patterns (deduct only if meaning or readability suffers)

- Empty self-defence or promotional framing replacing the actual contribution.
- `Q1`/`C1`/`RQ1` labels that leave the reader decoding; useful study identifiers can stay.
- Abstracts dominated by numbers before task, gap, insight and method are clear.
- Formula or notation dumps with no explanation of why they matter.
- Excessive quotes, colons, dashes, slashes, arrows replacing natural transitions.
- Manuscript narration ("this paper then…") displacing the scientific object.
- Repeated concepts or shifting terms; mechanically repeated sentence shapes.
- Vague ability labels with no described operation; "rather than" contrasts with no real comparator; qualifiers with no condition.

## LaTeX and format audit

When source is pasted, scan for: `\title`, `\begin{abstract}`, `\section`, `\appendix`; `\cite`, `\ref`, `\label`, bibliography commands; figure/table environments, `\resizebox`, `\vspace`; equation/align/algorithm; `\usepackage`, `\newcommand`; placeholders `TODO`, `??`, `TBD`, `xxx`, empty `\cite{}` or `\ref{}`.

Checklist: venue template and anonymous/camera-ready mode; page limit and appendix rules; abstract without undefined acronyms or numbers that disagree with the results; motivation before method, method before results; duplicate or undefined labels; missing citation keys and citation-only paragraphs; notation defined before use; self-contained captions with axes, metrics and datasets named; tables not shrunk to unreadable size; algorithm variables matching the text; spacing hacks; bibliography style.

```text
Format verdict:
Blocking compliance issues:
LaTeX/source issues:
Figure/table/caption issues:
Citation/reference issues:
Notation/equation issues:
Suggested checks:
Compilation status: not compiled (inspected only)
```

Never invent compiler errors. The student can compile in a browser-based LaTeX editor such as Overleaf and paste the log back.

## Turning findings into revision actions

Fix classes: writing-fixable · structure-fixable · prose-quality · claim-qualification · analysis-fixable (using existing results) · citation/positioning · figure/table · LaTeX/format · compression · reproducibility · requires-new-result · accepted-limitation · venue-mismatch. Keep actions that need new experiments, proofs or studies separate from writing-only fixes.

Deduction → action options (choose what matches the established defect, not all of them):

| Reviewer deduction | Actions |
| --- | --- |
| "I can't tell what is new" | One-sentence contribution claim in abstract and early introduction; state contribution type; separate new from inherited |
| "Incremental or already known" | Name the closest work and the exact difference; no "first-ever" unless verified; relabelling can't create novelty |
| "Why should this venue care?" | Tie the problem to a concrete community bottleneck; who will use it; field-specific stakes |
| "Claims may not be valid" | State assumptions and boundaries; add proof sketch, threat model, statistical test or design justification; weaken over-claims |
| "Evaluation doesn't support the claim" | Map each claim to evidence; reuse existing results; otherwise narrow the claim; put decisive evidence in main text |
| "Comparison incomplete" | Add the relevant strong comparison under a fair, matching protocol; explain differences from close work without dismissive wording |
| "Components not justified" | Ablation, controlled variant, proof or analysis for the component claim; explain how each part connects to the insight |
| "Can't reproduce" | Pseudocode, hyperparameters, preprocessing, splits, metrics, hardware, seeds, artifact availability |
| "Hard to follow" | Connect task, gap, insight, mechanism and evidence; one message per paragraph; stable terms; explanatory captions |
| "Paragraph mixes roles" | Keep a claim with its explanation; split unrelated arguments; replace vague transitions with the real logical link |
| "Looks careless / may break rules" | Fix template mode, page limit, undefined refs, missing citations, spacing hacks, unreadable tables |
| "Terms inconsistent" | One canonical term per concept; define symbols before use; align wording across sections |
| "Overstates results" | Scoped language; move speculation to discussion; state when the method works or fails; align abstract and conclusion with evidence |
| "Wrong venue" | Reframe around the venue's audience and evidence standards, or consider another venue |

Revision queue item:

```text
Priority:
Issue:
Reviewer deduction:
Criterion affected:
Fix class:
Required edit:
Evidence needed:
Where to revise:
Risk-reduction condition:
Status: open / fixed / requires new result / accepted limitation
```

Never write "improve clarity" or "polish language" without naming the exact sentence or paragraph, the missing information and the edit. Do not reward extra hedging by itself, and flag unnecessary qualifiers that hide a well-supported contribution.

## Closing an issue after revision

Mark fixed only when its condition is met at its actual location: the ambiguity is resolved; each major claim has visible evidence; closest baselines and related work are handled; limitations are honest; labels, citations, captions and notation are actually fixed in the source. A score change is not a closing condition.
