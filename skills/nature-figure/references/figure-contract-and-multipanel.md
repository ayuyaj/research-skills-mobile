# Figure Contract and Multi-Panel Evidence Architecture

Use this before writing any plotting code and whenever a figure has several labelled panels. The goal is a figure that serves the paper's scientific logic.

This is guidance distilled from readings of recent flagship *Nature* papers, **not an official journal requirement**. Current journal instructions, the actual evidence and the scientific question always take precedence.

## 1. The contract

```text
Core conclusion:
Results-level question:
Figure archetype:
Target journal/output:
Backend: Python or R
Final size:
Panel map:
  a:
  b:
  c:
Evidence hierarchy:
  hero evidence:
  validation evidence:
  controls/robustness:
Statistics needed:
Source data needed:
Image-integrity notes:
Reviewer risk:
```

- Do not start from a favourite template. Start from the conclusion, then choose the minimum set of panels that make it clear and defensible.
- Do not map each data table to its own figure. First group tables, metrics and experiments by the claims they support. Several tables may feed one evidence chain; one table may support several panels.
- Keep the contract user-facing but do not expose private file paths or filenames unless the student asks for the audit trail.

### Core conclusion rules

- One sentence with a verb: "Treatment X reduces Y by restoring Z", not "Treatment results".
- Every panel answers a unique question. If covering a panel would not weaken the argument, remove or merge it.
- Primary evidence gets the hero panel or the clearest axis; controls and robustness panels are visually quieter.
- If the student gives data but no claim, propose a provisional claim from the data and confirm it only if it materially changes the figure. Never add unsupported causal claims.
- If observations are matched (same dataset, subject, seed, task or specimen), decide whether the claim is about the paired change. Marginal distributions can overlap because units differ even when every paired difference points the same way.

## 2. Archetypes

| Archetype | Use when | Hero panel | Supporting panels |
|---|---|---|---|
| Quantitative grid | The claim is mainly numerical comparison | Optional; often a dominant summary metric | Shared axes, aligned scales, compact legends |
| Schematic-led composite | A workflow, mechanism, device or design must be understood first | Left or top schematic, 35–60% of the area | 2–4 quantitative validation panels |
| Image plate + quant | Microscopy, imaging, histology, spatial overlays, segmentation or blots lead | Image plate or representative image | Scale bars, overlays, crops, quantification |
| Asymmetric mixed-modality | Schematic, images, heatmaps and plots combined | One panel spans rows or columns | Smaller panels ranked by evidence value |

Observed patterns from 2026 *Nature* papers (reasoning aids, not templates):

- **Schematic-led:** the schematic takes about 45–60% of the height; supporting plots reuse the schematic's material palette; zoom callouts share one accent style (e.g. one dashed red outline); supporting plots are smaller and less saturated so the eye reads in the intended order.
- **Dark image plate:** black only inside the image region; grey context plus one or two fluorescent channels (cyan and magenta are common); consistent crops, scale bars and view boxes; white gutters and white scale bars; labels directly on the plate.
- **Clinical triptych:** a top row of longitudinal lines sharing one legend strip, a middle row of forest plots with a dashed reference line and pale category bands, a bottom row of compact summary bars; columns semantically parallel.
- **Dense categorical physical-science panel:** direct-label regions; hatching where neighbouring fills have similar lightness; identical axis limits and geometry across the grid.
- **Asymmetric genomics figure:** the central panel dominates; small panels answer narrower questions; one colour mapping reused across all modalities; whitespace, not frames, signals grouping.
- Across samples: small bold lowercase panel labels; narrative pages, not dashboards; legends often replaced by direct labels; saturated colour used sparingly for a true channel or a highlighted subgroup; slightly larger gutters where dark and light panels meet.

## 3. Panel order and visual vocabulary

Default order unless the story needs another:

1. Establish the system: sample, method, cohort, device or design.
2. Show the main effect or primary comparison.
3. Show mechanism or localization.
4. Quantify the representative image or qualitative observation.
5. Add robustness, controls, subgroups or sensitivity analysis.

For Fig. 1 or a method figure, the first panel usually defines the visual vocabulary (colours, symbols, workflow direction, sample classes, scale). Reuse it throughout the figure and the paper.

Aesthetic integration: one neutral, one signal and one accent family; the same condition always has the same colour; direct labels for stable identities; a shared legend area instead of repeated legends; unequal panel sizes when evidence is unequal; schematic and plot colours related, so the figure is one argument rather than a collage.

## 4. Start from the figure-level claim

```text
Results-level question:
Figure-level claim:
What could overturn that claim?
Decisive evidence:
Panel sequence:
  a - question | evidence role | necessary comparison
  b - question | evidence role | necessary comparison
  c - question | evidence role | necessary comparison
Destination of displaced material: main figure | another figure | Extended Data/SI
```

"One figure = one major claim" is a strong default, not a counting rule. Subordinate findings belong if they establish, qualify or bound the same claim. A panel making a separate major claim belongs in another figure. Panel letters mark reading order only: panel a need not be a schematic.

## 5. Evidence roles

Choose the smallest sufficient set.

| Evidence role | Question it answers |
|---|---|
| Setup or schematic | What system, intervention, workflow or contrast is tested? |
| Representative example | What does the phenomenon look like in a concrete case? |
| Primary quantitative evidence | Does the central effect or capability exist? |
| Baseline or control | Does it beat a credible alternative or survive the relevant control? |
| Decomposition | Which components, strata or variables account for it? |
| Stratification | Does it hold across meaningful conditions? |
| Orthogonal validation | Is it recovered with another assay, measure or evidence type? |
| Perturbation or stress test | Does it survive an attack, or fail as predicted when a necessary relation is broken? |
| Boundary or failure case | Where does it weaken, reverse or stop generalizing? |
| Mechanistic evidence | What bounded explanation is supported for why it happens? |

Panels must be independently **necessary**: covering one removes an inferential step the others cannot recover. Prefer role diversity to metric diversity.

**Weak mirror layout:** `a: R² -> b: R² pairwise tests -> c: MAPE -> d: MAPE pairwise tests`. Four panels, two roles. A second metric does not earn a main panel just by being another metric.

**Stronger layout:** `a: perturbation design -> b: decisive comparison -> c: full distribution or residual -> d: decomposition or boundary`.

## 6. Evidence-chain archetypes

- **Validation envelope** (is this system, model or intervention credible?): define the capability, establish it, test distinct failure modes, attack the claim, bound it. Consistency, leakage, safety, bias and adversarial robustness can share one figure when they are different ways the same credibility claim could fail.
- **Scale-to-instance** (population pattern needing interpretation): global map or distribution, quantity, spatial relation or scale, internal structure, representative exception or instance. The example must explain, localize or challenge the aggregate, not decorate it.
- **Discovery sequence** (each result changes the next question): hypothesis, decisive experiment, analysis, refined hypothesis, next test, mechanism validation. Keep only steps that change the claim; do not replay the lab notebook.
- **Capability ladder** (method papers): what it is, what it learned, whether it beats alternatives, whether the gain survives harder conditions, what broader ability follows. The next figure asks a stronger question instead of redrawing the same ranking.

Reusable chain: **establish, compare or control, stress-test or discriminate, broaden, bound**. Use only the moves the claim needs.

Portable lessons: several attacks on one claim can share a figure; population summaries and representative cases can be complementary steps; a later figure should ask a deeper question than the one before.

## 7. Claim escalation across figures

Within a figure, panels are sentences in one compact Results argument. Across figures, each figure makes a stronger or different claim, for example:

`Fig. 1: What is it? -> Fig. 2: Is the evaluation or resource credible? -> Fig. 3: Does the phenomenon exist? -> Fig. 4: Does it beat alternatives? -> Fig. 5: Does it survive harder conditions? -> Fig. 6: What mechanism, generality or boundary follows?`

If two figures can both be summarized as "X performs well", merge them, demote the weaker evidence, or rebuild the later one around a deeper discriminator.

## 8. Visual hierarchy follows evidence hierarchy

- Decisive evidence gets the hero position or largest area.
- Controls and robustness panels are quieter but large enough to judge.
- One condition, cohort or method mapping across panels.
- No forced equal sizes when importance differs.
- A setup schematic only when readers need it, not a decorative panel a by habit.
- Make the attack, negative result or failure boundary visible when it changes the claim.
- Keep axes, uncertainty definitions, sample definitions and comparator labels consistent where panels invite comparison; disclose any change in *n*, denominator, cohort, estimator or scale.

## 9. Necessity test and routing

1. What unique inference disappears if this panel is removed?
2. Does it establish, advance, qualify or bound the figure-level claim?
3. Is it a distinct evidence role, or the same result under another metric, estimator, seed, threshold or encoding?

Route it:

- **Main figure:** decisive evidence, a necessary control, a central falsification, or a conclusion-changing boundary.
- **Extended Data / SI:** reassurance, provenance, secondary metrics, alternative estimators, expanded subgroups, robustness that does not change the interpretation.
- **Another figure:** a separate major claim or the next rung of escalation.
- **Delete or merge:** a repeated view with no inference gain.

Never hide a result that changes the conclusion because it is negative or awkward for the layout.

## 10. Multi-panel audit (before drawing and after the final render)

| Panel | Scientific question | Evidence role | Decisive comparison | Unique inference gain | Claim dependency | Destination |
|---|---|---|---|---|---|---|
| a |  |  |  |  |  |  |
| b |  |  |  |  |  |  |

Whole-figure questions:

- Can the claim be said in one sentence with a verb?
- Do the panels together answer one Results-level question?
- Does every panel add a distinct role, not just a new metric or chart type?
- Does the order read as a chain rather than a dashboard grid?
- Is the strongest evidence visually dominant?
- Are central controls, attacks and failure boundaries present?
- Would a moved panel fit Extended Data without weakening the claim?
- Does the next figure ask the question this one creates?
- Can the caption explain what is shown and how to read it without replaying the Results?
- At final size, are shared encodings, uncertainty and panel transitions legible?

## 11. Reviewer-risk prompts

- Is the sample size visible in the legend or source data?
- Are error bars, intervals and tests defined, and is the same uncertainty definition used in every comparable panel?
- Are axes comparable across panels that invite comparison?
- Would a paired-difference view reveal an effect hidden by overlapping distributions?
- Do legend labels keep canonical capitalization and match the paper's terms?
- Do data labels clear the top of the error bars at final size?
- Are representative images quantified and traceable to raw files? Are image adjustments global and documented?
- Could the same conclusion be made with fewer panels?

Final rule: **do not begin with the number of datasets, metrics or panels available. Begin with the one sentence the figure must establish, then choose the few different evidence roles a skeptical reader needs to believe it.**
