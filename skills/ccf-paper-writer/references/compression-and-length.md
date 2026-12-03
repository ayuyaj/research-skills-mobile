# Compression and length

Compress only when the student asks, gives a word or page limit, or asks for a submission-ready version. For a new paper, finish the content and alignment check first; going over a future venue limit is not a reason to cut a first draft.

## Modes

- **Quick** (one paragraph, one subsection, a word-count cut): keep facts and numbers exactly; return the shorter text.
- **Standard** (full section or paper, page limit, camera-ready): make a private cut plan, check claim-evidence preservation, and ask only when moving or deleting important science leaves a real choice.

Slightly over budget (≤ 10%): tighten wording, repeated motivation and low-value background first. Substantially over (> 10%): make a section-level cut plan before rewriting.

## What to cut, in order

1. Repeated motivation.
2. Generic field background.
3. Unneeded adjectives and promotional phrasing.
4. Duplicate definitions.
5. Overlong transitions.
6. Implementation details that can move to an appendix.
7. Secondary experiments or extended analyses that can move to an appendix.
8. Low-impact related-work sentences (after the closest work is covered).
9. Caveats that duplicate the Limitations section.

## What to protect

Central problem and root challenge; core insight and mechanism; claims tied to contributions; numbers, metrics, datasets and baseline names; limitations that prevent over-claiming; reproducibility details the venue requires; ethics, threat model or user-study details when required.

## Appendix or delete?

Move to appendix: important for checking but not for first understanding (proof details, extra tables, hyperparameters, implementation, secondary analysis), when the main text already states the takeaway.

Delete: repeats an earlier point; unsupported and not essential; generic boilerplate; background-only citation not needed for positioning; empty assurance.

Ask once about a real trade-off after doing the unaffected cuts, for example:

```text
The two main comparisons cannot both fit at readable size. Which should stay in the main text, [comparison A] or [comparison B], with the other moved to the appendix?
```

## Field-specific priorities

- **AI / ML / CV / NLP**: keep problem, insight, mechanism and evidence summary; compress background and low-impact related work first; keep baseline and ablation rationale.
- **Databases / systems / networks**: keep workload, deployment assumptions, architecture, bottleneck and end-to-end results; move low-level implementation and extra sensitivity studies.
- **Security**: keep threat model, assumptions, guarantees, ethics and disclosure scope.
- **HCI**: keep research questions, participant and procedure essentials, analysis method, claim scope; move instrument details and long coding examples.
- **Theory / PL / formal methods**: keep theorem statements, assumptions, proof idea and relation to prior bounds; move proof details, not the proof roadmap.

## Sentence-level moves

Replace broad openings with specific problem statements; merge citations that support the same contrast; turn repeated clauses into one scoped claim; use one term consistently; prefer "because" and "therefore" over long rhetorical bridges; turn verbose contribution bullets into claim + evidence pairs; remove empty defensive padding before cutting substance. Don't squash every sentence into the same short template.

## After cutting

Recheck newly adjacent sentences: a removed definition, missing antecedent, unintroduced symbol or broken link is a regression even if the page count improves. Reconcile abstract, contributions, captions, appendix references and conclusion where meaning changed. Internally label each change preserved / weakened / moved-to-appendix / deleted / risk; show the list only if asked.

Never shrink template fonts or margins to evade limits, never add filler to fill a page, and never invent content to lengthen a short paper (add only a real missing explanation).

## Establishing the real constraint

Before fitting, find: venue, year, track, template, which sections count toward the limit, main-body limit, protected sections and figures. References, appendices, acknowledgements and limitations sections count differently at different venues; don't assume. Without compilation, any page count is an estimate; say so.

## Rough section lengths (9-page AI/ML paper, for fitting only)

| Section | Typical range |
| --- | --- |
| Abstract | 150–250 words |
| Introduction | 1.0–1.5 pages |
| Related Work | 0.75–1.25 pages |
| Background / Preliminaries | 0.5–0.75 page |
| Method | 2.0–3.5 pages |
| Experiments | 2.0–3.0 pages |
| Discussion / Analysis | 0.5–1.0 page |
| Conclusion | 0.2–0.4 page |

These are heuristics, not quotas. Allocate space by scientific importance: a benchmark paper needs room for task definition and construction; theory needs statements and proof ideas.
