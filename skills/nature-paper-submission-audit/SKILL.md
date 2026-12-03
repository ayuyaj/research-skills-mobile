---
name: nature-paper-submission-audit
description: Runs a late-stage preflight audit of a nearly finished manuscript, cross-checking claims against evidence, figure and panel citations against the figures, legends against plots, methods and supplement references, terminology, venue requirements (Nature Portfolio or ML conference) and reviewer-style rejection risks, and reports prioritised findings with the minimum safe fix. Use when a paper, thesis chapter or competition report is close to submission or resubmission and needs a final consistency and overclaim check; not for brainstorming, first drafts, finding citations or large structural rewrites.
license: MIT
---

# Submission Audit

A final check before a paper or report goes out. It catches problems that survive normal revision: claims stronger than the evidence, figure panels cited but missing, legends describing an old plot, terms that change name between sections, and missing statements the journal or competition requires.

The core rule: never treat a clean-looking manuscript as ready until the front half, figures, legends, methods, supplement and venue requirements have been checked **against each other**.

## What to give me

- The manuscript: pasted text, or attached as a PDF or document. Long papers can come in parts (abstract and introduction, results, methods, supplement).
- The figures, or at least their panel letters and legends (photos or screenshots are fine).
- The target venue (journal, conference, school competition) and whether it is a first submission or a resubmission.
- If it exists, the submission-form text (title, abstract, keywords, data statements typed into the portal).

I ask for missing parts one at a time. If something is never supplied, I list that area as **unchecked** rather than guessing.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which fixes to make, what to cut). Use this skill when the structure mostly exists and figures and legends are mostly final; do not use it for early brainstorming, first drafting, citation discovery or heavy restructuring.

Work through the audit in this order.

1. **Front-half alignment.** Check title, abstract, introduction and discussion against the actual results. Flag any claim stronger than the evidence downstream. Check the opening is written for the broad readership the venue expects: a front matter written only for specialists is a reader-friction finding, not polish.
2. **Figure and legend coverage.** Build the figure reference inventory (procedure below). Verify every main and supplementary panel cited in the text actually exists, and that panel letters, metrics, datasets and numbers agree across figure, legend and text.
3. **Methods and supplement anchoring.** Results should cite Methods where the interpretation depends on the set-up or a metric's definition. Supplementary figures, tables and notes should be referenced precisely enough to find (panel letters when needed).
4. **Terminology and metrics.** One canonical name per concept. Check abbreviations (defined once, then used), metric names, labels for conditions or data shifts, group or cohort names, and model or method names.
5. **Risk pass.** Overclaim; evidence gaps; mechanism language ("causes", "drives", "because") without direct evidence; drift from the venue's style; a statistics section that declares tests the paper never reports; defensive or self-critical voice in the main text, supplement, legends and data statements (apologies, "we must caution", "not intended to"), which should become plain statements of fact.
6. **Venue preflight**: what the editors and reviewers of the target venue check.
   - *Nature Portfolio:* reporting-summary readiness; data and code availability statements; accession IDs (database identifiers for deposited data), repositories and disclosure of any sharing restrictions; image-integrity and raw-data readiness; end matter (competing interests; author contributions whose initials match the byline; a generative-AI statement in the Methods scoped to actual use, with no AI-generated images; code availability consistent with the released repository); disclosure of preprints, related manuscripts and conference proceedings.
   - *ML conference:* one statement that test data played no part in model or configuration selection; the number of runs behind each reported number and their spread; no configuration chosen on evaluation data without the default configuration's result beside it; reproducibility and LLM-use statements as that year's author guide asks.
   - *School, university or competition:* the rules document's required sections, word and figure limits, declaration of help and AI use, and ethics or consent statements. Ask the student to paste the rules if not known.
   - If web search is available in this chat, use it to check the venue's current author guidelines and say what was found; otherwise ask the student to paste the checklist, and mark venue items not verified.
   - Initials in author contributions are checked against full names, not treated as unique identifiers. A missing or ambiguous contribution mapping is a finding for the authors; it never authorises removing an author, changing the corresponding author or assigning a role.
7. **Source hygiene.** If the paper is written in LaTeX and the source will be shared (arXiv, supplementary material), comments in the source become public. Recommend stripping internal notes and paths (arXiv's own cleaning tool or an equivalent step) and confirming the cleaned source still compiles.
8. **Reviewer-side rejection pass.** Pressure-test against the main rejection reasons: insufficient contribution, weak clarity and reproducibility, weak empirical effect, incomplete evaluation, questionable design. A finding here is fixed with evidence, a precise definition or a narrower claim, **never with an added caveat**. Anything this audit adds to the manuscript must itself be plain, non-defensive writing.

### Required checks

- [ ] Does every substantive abstract claim map to a figure, table or supplement item?
- [ ] Does every results subsection cite the correct panel range?
- [ ] Does every legend still describe the current plot?
- [ ] Are Methods cross-references present where interpretation depends on set-up or metric definition?
- [ ] Is the supplement indexed precisely enough, including panel letters when needed?
- [ ] Are strong causal or mechanism words used only where direct evidence exists?
- [ ] Do title, abstract and discussion agree about the paper's contribution type?
- [ ] Could a scientist outside the subfield say, from the title and abstract alone, what problem was addressed, what was found and why it matters?
- [ ] For Nature Portfolio: are reporting-summary inputs, data and code statements, image-integrity materials and disclosures actually ready, not just planned?
- [ ] If a submission-form draft exists, do its title, abstract, keywords, availability statements and metadata match the manuscript exactly?
- [ ] Has the paper been tested against the five rejection dimensions?

If the manuscript is LaTeX and layout is in scope, also check numbered equations (consistent numbering convention and existing labels, not a blanket rule to number everything), figure and caption placement, table parts and paragraph continuity. Judge a navigation-only paragraph by its function; a short paragraph can be a valid finding. Template, venue and project rules decide placement; separate figure legends or a long table can be intentional. Compiling and visually inspecting the PDF cannot happen here unless the student sends the compiled PDF; otherwise mark layout as unchecked.

### Figure reference inventory (procedure)

Scan the whole text (main text, legends and supplement) for figure references and tabulate them.

1. Find every reference that starts with **Fig.**, **Figs.**, **Figure(s)**, **Extended Data Fig./Figure**, or **Supplementary Fig./Figure**, followed by a number. Keep the three kinds separate (main, Extended Data, Supplementary).
2. Read the whole reference phrase, which may list several items:
   - a single figure: "Fig. 3" → a whole-figure reference;
   - panels: "Fig. 2a", "Fig. 2a,b", "Fig. 2a and c", "Fig. 2a–d" (expand ranges: a–d = a, b, c, d);
   - figure ranges: "Figs. 3–5" → figures 3, 4 and 5, each a whole-figure reference;
   - lists: "Figs. 2b and 4c", "Fig. 1, 3".
3. Avoid false panels and numbers: in "Fig. 2 a clear increase", the "a" is an article, not a panel; in "Fig. 2, 30% of samples", 30 is a quantity, not a figure.
4. Flag references that cannot be read cleanly rather than guessing: descending ranges ("Fig. 4–2", "Fig. 2d–b"), ranges mixing figures and panels ("Fig. 2b–3"), or a dangling dash. Report these as findings with their location.
5. Build the table below, then cross-check it against the figures and legends:
   - a panel cited but not present in the figure or legend → **High** (broken reference);
   - a panel that exists but is never cited in the text → Medium (unexplained panel), unless the legend explains why it stands alone;
   - a figure cited only as a whole when the argument depends on one panel → Low to Medium (cite the panel);
   - figures first cited out of order (Fig. 3 before Fig. 2) → Low, unless the venue requires order.

If a code or analysis tool is available and the text is long, a short script with regular expressions may be used for steps 1–2, but check its output against the rules above; otherwise do it by reading, section by section, and show the table.

### Finding format

Report findings in order of severity:
- **High:** submission-blocking or claim-distorting.
- **Medium:** credibility or reader-friction.
- **Low:** consistency and polish.

Each finding gives: the exact location (section and paragraph, page and line, or figure/panel), what is wrong, why it matters, and the minimum safe fix. Quote the manuscript's own words when pointing at a problem; never invent text, numbers or references that are not in what was supplied. If no major problems exist, say so explicitly, then list only the residual risks or final checks worth doing.

### Common failure modes

- Abstract promise stronger than the results support.
- Front matter whose first two sentences state no specific problem, or that reports findings only as metric gains over other methods.
- A panel mentioned in the text but never indexed or explained.
- A legend still describing an old version of the plot.
- A supplementary figure cited at whole-figure level when the argument rests on one panel.
- Metric names drifting between sections.
- The discussion slipping into mechanism language the evidence has not earned.
- A Nature Portfolio submission blocked late by missing accession IDs, undeclared sharing restrictions, undisclosed AI use or missing raw image support.
- The submission-form title or abstract drifting from the latest manuscript.
- A manuscript that reads cleanly but still fails a reviewer-style contribution or evaluation check.

## Output

```markdown
# Submission audit: [short title] → [venue]

## Figure reference inventory
| Reference | Mentions | Whole-figure refs | Panels cited | Panels in figure/legend | Issue |
|-----------|----------|-------------------|--------------|-------------------------|-------|
| Fig. 1 | 4 | 1 | a,b,c | a–d | panel d never cited |
| Supplementary Fig. 2 | 1 | 1 | – | a–f | whole-figure ref; argument uses 2c |
Unreadable references: [location: text]

## Findings
### High
1. **[Location]** — What is wrong. Why it matters. **Minimum safe fix:** ...
### Medium
...
### Low
...

## Unchecked
[areas not supplied or not verifiable here, e.g. compiled PDF layout, current venue guidelines]

## Verdict
- **Readiness:** [one sentence]
- **Top remaining risk:** ...
- **Next highest-leverage fix:** ...
```

## Limits of the phone version

- The original includes a Python script that scans manuscript files for figure references and summarises mentions, whole-figure references and panels per figure. Here Claude follows the same parsing rules by reading the text, so very long manuscripts are best sent section by section.
- The original's LaTeX layout check uses the compiled PDF and companion skills; here layout is checked only if the student sends the compiled PDF.
