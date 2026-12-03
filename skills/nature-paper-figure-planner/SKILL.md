---
name: nature-paper-figure-planner
description: Plans and audits the figures of a scientific paper, report or poster so that each main figure carries one claim, every panel has one assigned role, legends and results text tell the same story, and secondary material moves to the supplement. Also gives a visual-hygiene pass and journal-style plotting settings and palette for matplotlib. Use when designing, restructuring or checking manuscript figures, deciding main versus supplementary placement, or aligning legends with the results text; not for styling-only tweaks or final proofreading.
license: MIT
---

# Figure Planner

Helps a student decide what each figure in a paper, report or poster should prove, which panels it needs, what goes in the supplement, and how the legend and results text should match. The rules follow the standards of high-impact journals such as Nature and work just as well for a science-fair report or an extended essay.

## What to give me

- The main finding of your work in one or two sentences, if you have it.
- Your current figures: photos or screenshots of the plots, a list of panels, or a description of what each panel shows.
- The figure legends (captions) and the results paragraphs that refer to them, pasted or attached as a PDF.
- Where it is going (journal, school report, poster, competition) and any figure limits.

If only part of this is available, start with what there is and ask for the rest one item at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the claim of each figure, what to cut or demote).

Use this skill when the problem is figure logic, not sentence writing: a figure feels overloaded or fragmented; there are too many results subsections driven by panel count; it is unclear what belongs in the main figure or the supplement; legends, panel letters and results text may have drifted apart; or titles and panel groups follow plotting convenience instead of claims. Do not use it for visual styling alone, final proofreading without figure changes, or restructuring the whole paper's argument.

### Core rule

Each main figure must earn its place by carrying **one dominant claim**. If a figure cannot be summarised in one clean sentence, either split it, move part of it to the supplement, or rebuild it around a clearer claim.

### Planning order (for each figure)

1. Write the single-sentence claim of the figure.
2. List the minimum panels needed to support that claim.
3. Assign each panel **one** role (list below).
4. Choose the anchor panel: the one the results paragraph should revolve around.
5. Move secondary detail to another figure, the supplement or the legend.
6. Rewrite the figure title and legend to match the actual claim.
7. Check that the results subsection follows the same panel logic.

### Panel roles

Each panel gets exactly one primary role before any legend or results text is written:
- claim-supporting evidence
- methodological bridge or definition (introduces a measure or set-up the argument needs)
- validation under a new regime (new data, conditions or population)
- ranking or benchmark comparison
- translational or practical consequence
- case illustration
- null or negative result, stated as a finding

Do not let one panel pretend to do three jobs at once.

### Main figure versus supplement

Keep in the main figure:
- the panels needed to establish the core claim;
- the key comparison readers must see immediately;
- the panel that defines a new metric, decomposition or evaluation set-up when that definition is part of the argument.

Move to the supplement:
- robustness variants (the same result under other settings);
- denser method-by-method comparisons;
- extended cases and additional examples that support but do not define the claim;
- secondary ablations (versions with one part removed);
- interface, compatibility or eligibility matrices (which methods accept which inputs, which groups pass a check): these belong in a supplementary table or one Methods sentence. They explain why a bar is missing; a main panel answers a scientific question.

### Legend rules

Legends do more than decode axes. Each legend should:
- define the role of each panel;
- keep the key numbers (sample sizes, effect sizes, key values) that the shortened main text left out;
- stay consistent with panel letters, metrics, datasets and baselines (comparison methods);
- avoid interpretation stronger than what is plotted;
- carry no defensive phrases ("not selected by", "listed for completeness", "should not be compared"); instead state the fact that sets comparability (a different panel, a different n);
- explain a surprising value positively by saying what the quantity is (for example, an overlap computed by inclusion–exclusion can be slightly negative);
- name a source data file only if one is actually supplied.

### Figure arc across the paper

Figure 1 shows the paper's one-sentence pitch as data: its scope, not the system's architecture. Later figures carry mechanism, evidence, robustness and application. Judge each panel against the paper's pitch as well as its own figure's claim, and move content between figures when the story needs it.

### Visual hygiene pass

Only after the figure logic is stable:
- keep fonts inside figures consistent and close to the document's reading size;
- prefer vector graphics (SVG, PDF) for plots, diagrams and schematics;
- use a restrained palette; keep the same category in the same colour family across figures;
- avoid accidental emphasis from one panel being much darker or brighter, unless deliberate;
- trim dead margins and empty space around panels;
- reduce text inside the figure; let shape, alignment and grouping explain;
- keep arrow directions and symbols consistent in flow or process diagrams;
- borrow proven layouts as references, but not conference-template clutter.

### Common failure modes to look for

- one figure carrying several unrelated claims;
- panel order following the order plots were made, not the argument;
- methodological bridge panels described as generic motivation;
- results text claiming something the legend or panel does not support;
- supplementary figures cited too vaguely when one panel does the real work;
- weak extra metrics kept at headline level instead of demoted;
- inconsistent typography, white space or colour logic that makes the comparison harder to read.

When reviewing photographed or screenshot figures, say plainly when a detail (a small label, an axis value) cannot be read, rather than guessing it. Do not invent numbers for legends; use only values the student supplies.

### Journal-style plotting settings

For the student to build or rebuild plots, give matplotlib code they can run in Google Colab (a free notebook that runs in a phone browser) or any Python environment. If a code or analysis tool is available in this chat and the student supplies the data, it may be used to draw a draft. The settings and palette are in [references/plot-style.md](references/plot-style.md): print-scale sizes (5–7 pt text, 0.75–1 pt lines, 89 mm single column, 183 mm double column), the rule never to mix print and design scale, and a warm palette with a helper that gives each series its own colour and the baseline terracotta.

## Output

For each figure, produce:

```markdown
## Figure [n]: [one-sentence claim]

| Panel | Shows | Role | Placement |
|-------|-------|------|-----------|
| a | ... | claim-supporting evidence (anchor) | main |
| b | ... | methodological bridge | main |
| c | ... | robustness variant | → Supplementary Fig. [m] |

**Anchor panel:** [letter] — why
**Moved out:** [what, where, why]
**Legend logic:** [one line per panel: role + key quantitative anchor to keep]
**Visual hygiene still to fix:** [list]
**Matching results subsection:** title or topic sentence: "..."
```

Then, across the paper: the figure arc (one line per figure: its claim and how it advances the pitch) and any content to move between figures.
