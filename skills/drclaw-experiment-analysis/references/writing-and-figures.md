# Writing the Results section and designing figures

Load this when drafting text, tables or figure specifications.

## Results section

**Purpose:** present the results objectively and show they support the paper's claims. Not a repeat of Methods (how it was done) and not Discussion (what it means).

Recommended structure:

```markdown
## Results

### Overview of main findings
[1–2 paragraphs summarising the core results]

### Experimental setup
[Brief: datasets, training settings, number of runs, seeds, hardware; details in the appendix]

### Performance comparison
[Against baselines, with a table and/or figure]

### Ablation study
[Contribution of each component]

### Additional analysis
[Robustness, cross-dataset tests, hyperparameter sensitivity]

### Statistical significance
[Tests, assumption checks, effect sizes, corrections]

### Qualitative analysis
[Case studies, examples, error analysis]
```

### Writing principles

1. **State the purpose of each experiment.** Not "Table 1 shows the results" but "To test whether the method generalises across datasets, we evaluated it on three benchmarks. Table 1 shows the results."
2. **Guide the reader.** Not "Figure 2 shows the training curves" but "Figure 2 shows the training curves: our method converges within 10 epochs, while the baseline needs 30 to reach similar accuracy."
3. **Give complete statistics:** mean, SD or SE (labelled), number of runs, test, statistic, df, p-value, effect size.
4. **Text and figures work together:** the figure shows the data; the text points to the key observation.
5. **Stay within the evidence:** "on the three datasets we tested, our method outperformed all baselines", never "this proves our method is the best".
6. **Report negative results** (in the appendix if needed) and limitations.

### Useful sentence patterns

- Introducing: "To test [hypothesis], we [experiment]." / "We first evaluate [method] on [dataset]."
- Describing: "Our method reaches [value], compared with [value] for [baseline]." / "Compared with [baseline], our method improves [metric] by [x] points ([y]% relative)."
- Significance: "This difference is statistically significant (paired t-test, t(9) = 4.23, p = 0.002, d = 1.3)." / "After Bonferroni correction, the difference remains significant."
- Ablation: "Removing [component] lowers accuracy by [x] points, indicating that [conclusion]."

## Tables

Performance comparison:

| Method | Accuracy ↑ | F1 ↑ | Latency (ms) ↓ |
|---|---|---|---|
| Baseline | 82.1 ± 1.8 | 79.3 ± 2.1 | 45 |
| Method A | 84.2 ± 1.5 | 81.7 ± 1.9 | 42 |
| **Ours** | **85.3 ± 2.1** | **83.5 ± 2.0** | **38** |

- Bold the best value in each column (only if it really is the best; mark ties).
- Arrows show direction: ↑ higher is better, ↓ lower is better.
- Include the error (± SD or SE) and say which in the caption.

Ablation (first row is the full model; each row removes one component; Δ is the change from the full model):

| Configuration | Accuracy | Δ |
|---|---|---|
| Full model | 85.3 | – |
| w/o component A | 83.1 | −2.2 |
| w/o component B | 84.5 | −0.8 |

## Figures

| Chart | Use for | Key rules |
|---|---|---|
| Line chart | Training curves, trends | Shaded error band (alpha 0.2–0.3) rather than error bars; line width 1.5–2 pt; markers 4–6 pt; light grid |
| Bar chart | Comparing methods, ablations | Error bars; equal bar widths; gaps 20–30% of bar width |
| Box plot | Distribution over runs, outliers | Shows median, quartiles, outliers; can overlay points |
| Scatter plot | Relationships, predicted vs true | Suitable point size and transparency; shapes for categories |
| Heatmap | Confusion matrix, correlations, attention | Sequential (one-hue) or diverging (two-hue) colour scale; labelled colour bar; values in cells if space allows |

**Rules**
- Vector format (PDF, EPS, SVG) for charts; photos as PNG at 600 DPI or more; never JPG for charts.
- Colour-blind-safe palette, at most 5–7 colours, no red–green pairs, plus different line styles (solid, dashed, dotted) so it reads in black and white.
- Okabe-Ito palette: orange #E69F00, sky blue #56B4E9, green #009E73, yellow #F0E442, blue #0072B2, vermillion #D55E00, pink #CC79A7, black #000000. (Paul Tol's palettes are an alternative.)
- Bar charts start the y-axis at 0. If an axis must be cut, show a break mark and say why in the caption.
- Axis labels 10–12 pt with units; tick labels 8–10 pt; legend 8–10 pt and not covering data.
- No title inside the figure; use a caption that stands on its own: what is shown, the setup, the error type and the key observation.
- Size: single column 3.5 in (≈ 9 cm) wide × 2–3 in; double column 7 in (≈ 18 cm) wide × 3–5 in.
- At most 5–7 lines per chart; split into panels otherwise.

Figure specification template:

```markdown
**Figure N: <short name>**
- Type: <bar / line / box / ...>
- X axis: <variable (unit)> · Y axis: <variable (unit)>, starts at 0
- Series: <list>, colours Okabe-Ito <hex codes>, line styles <...>
- Error: <SD/SE/95% CI> over <n> runs
- Size: <3.5 × 2.5 in>, saved as PDF
- Caption: "<self-contained caption>"
```

## Pre-submission checklist

### Statistics
- [ ] All runs reported (no cherry-picking: never report only the best run)
- [ ] SD or SE clearly labelled, with number of runs
- [ ] Analysis plan fixed before looking at results (no p-hacking: trying tests until one is significant)
- [ ] Assumptions checked; test fits the design (paired vs independent)
- [ ] Multiple comparisons corrected
- [ ] p-values and effect sizes reported
- [ ] Enough runs (at least 3–5)

### Figures
- [ ] Colour-blind-safe and readable in black and white
- [ ] Error bars or bands, with type stated in the caption
- [ ] Sensible axis ranges (bar charts from 0)
- [ ] Vector format; fonts 8 pt or larger
- [ ] Self-contained captions

### Writing
- [ ] Purpose of each experiment stated
- [ ] Conclusions limited to what the data support
- [ ] Negative results and limitations reported
- [ ] Setup and hyperparameters described

### Reproducibility
- [ ] Random seeds listed
- [ ] Hyperparameter search ranges and method (grid, random, Bayesian) reported, tuned on a separate validation set
- [ ] Compute reported (GPU/CPU type, hours)
- [ ] Code and data available (anonymous link during review if needed)
- [ ] Environment and exact steps documented
