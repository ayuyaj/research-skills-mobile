# Publication tables, journal styles and figures

Before making any publication table: apply the target journal's style below (default: AMA style as
used by Radiology), then the table-type rules. Produce the table as markdown in the chat, the code
that saves it as CSV, and, when useful, R `gtsummary` code for a Word or LaTeX export.

## Universal rules

1. No vertical lines; horizontal rules only (top, below header, bottom).
2. Editable Word tables for submission, never images, Excel or PDF.
3. Numbered in order of first mention.
4. Abbreviations defined in footnotes, separately for each table.
5. Explanations in footnotes, not headings.
6. Most journals allow 4–5 tables and figures combined.
7. Exact P values, never "NS" or "significant".
8. Variability stated: mean (SD) or median (IQR).
9. Title understandable on its own.
10. Tables and figures do not repeat the same data.

## Validation checklist (run before finalising any table)

- [ ] No vertical lines
- [ ] Binary variables show one level only (Male, not Male and Female)
- [ ] Units in headers, not cells; consistent decimals within a column
- [ ] Variability measure stated
- [ ] Statistical test named (footnote or general note); exact P values
- [ ] Effects per clinically meaningful unit (per 10 years, not per year)
- [ ] Reference category stated for categorical predictors
- [ ] Abbreviations defined, footnotes self-contained per table
- [ ] Derivable columns removed (no Total column when groups shown, unless needed)
- [ ] Under ~40–50 rows; extra rows to a supplement; no Table 3A/3B
- [ ] No colour as the only carrier of information

## Journal styles

| Item | AMA (Radiology, JAMA, AJR) | NEJM | Lancet | European Radiology (Springer) |
|---|---|---|---|---|
| Footnote markers | superscript a, b, c | *, †, ‡, §, ‖, ¶, **, †† | *, †, ‡, §, ¶, ‖, **, †† | a, b, c; *, **, *** for significance |
| P format | italic *P*, no leading zero: *P* = .03, *P* < .001 | *P* = .04, *P* < .001 | p=0.03, p=0.0023, p<0.0001 | p = 0.03 |
| P decimals | 2 above .01, 3 from .01 to .001 | same as AMA | 2 significant figures, up to 4 decimals | varies |
| 95% CI | Radiology (0.82, 0.95); JAMA 1.23 (95% CI, 0.89 to 1.70) | 1.23 (95% CI, 0.89 to 1.70) | 1.23 (0.89 to 1.70) | varies; be consistent |
| Title | **Table 1.** Title | Table 1. Title | Table 1: Title | Table 1 Title |
| Lines | top, below header, bottom; others sparingly | no internal rules | exactly 3 | 3 |

Other AMA rules: bold column headers; sentence-case row labels; at most 3 levels of nested headers;
text left-aligned, numbers centred or decimal-aligned; about 40 rows × 6–8 columns; footnote letters
assigned top-to-bottom, left-to-right; whole-table footnote marker after the title; Radiology lists
abbreviations in order of appearance (JAMA may want alphabetical) and uses "> .99" rather than
"P = 1". Only *P*, α and β drop the leading zero.

Footnote order below a table:
1. General note (no marker): "Data are median (IQR) unless otherwise noted."
2. Abbreviations: "BMI = body mass index, CI = confidence interval."
3. Specific notes (letters or symbols): "a Adjusted for age and sex."
4. Probability notes, if used: "* P < .05."

Statistical tests: a marker per row when tests differ ("a Wilcoxon rank-sum test. b Fisher exact
test."), or one general note when the same test is used throughout.

## Table 1: baseline characteristics

- RCTs (CONSORT): no P values in Table 1. Observational (STROBE): P values optional; SMD preferred
  after propensity matching. Diagnostic (STARD): demographics plus index-test characteristics.
- Group size in headers ("Group A (n = 102)"); units in row labels ("Age, y").
- **Mean (SD) vs median (IQR) by skewness**: |skewness| > 1 → median (IQR). Do not use a
  |mean − median|/SD rule; skewed labs (triglycerides, glucose, creatinine) can pass it wrongly.
- **Couple statistic and test**: median (IQR) with a rank test (Mann-Whitney/Wilcoxon); mean (SD)
  with Welch's t-test. Mismatches are flagged by reviewers.
- Categorical: n (%). A Fisher P value on a table larger than 2 × 2 may be computed by random
  simulation; report an exact value or the simulation settings and seed.
- Missing data as a "Missing" row or a footnote with N complete.

```
Table 1. Baseline Characteristics of Patients
                       Group A (n=XXX)   Group B (n=XXX)   P Value
Age, y                 65.3 (12.1)       62.1 (11.8)       .04a
Sex, male              53 (52)           48 (47)           .41b
BMI, kg/m²             24.8 (3.2)        25.1 (3.5)        .52a
Data are mean (SD) or n (%). a Welch t test. b χ² test.
```

```python
import numpy as np
from scipy.stats import skew, ttest_ind, mannwhitneyu
def summarize_continuous(groups, full):
    full = full[~np.isnan(full)]
    if abs(skew(full)) > 1:
        p = mannwhitneyu(*groups, alternative="two-sided").pvalue
        return "median (IQR)", f"{np.median(full):.1f} ({np.percentile(full,25):.1f}-{np.percentile(full,75):.1f})", p
    p = ttest_ind(*groups, equal_var=False).pvalue          # Welch
    return "mean (SD)", f"{np.mean(full):.1f} ({np.std(full, ddof=1):.1f})", p
```

```r
library(gtsummary)
theme_gtsummary_journal("jama")   # or "lancet", "nejm"
tbl <- tbl_summary(df, by = group,
         statistic = list(all_continuous() ~ "{mean} ({sd})", skewed_var ~ "{median} ({p25}-{p75})",
                          all_categorical() ~ "{n} ({p}%)"),
         missing = "ifany", missing_text = "Missing") |>
  add_p(test = list(skewed_var ~ "wilcox.test", all_continuous() ~ "t.test")) |>
  bold_labels()
tbl |> as_flex_table() |> flextable::save_as_docx(path = "table1.docx")
```

## Regression tables

- State the reference category ("male vs female", "Stage III vs I–II") and clinically meaningful
  units.
- Effect measure matches the model: OR (logistic), HR (Cox), RR (log-binomial), β (linear).
- Show univariable and multivariable (or justify).
- Footnotes: model fit (C-statistic, AIC, calibration), how covariates were chosen (prespecified,
  not by univariable P value), VIF checked.

```
Table 3. Multivariable Logistic Regression for [Outcome]
Variable             Univariable OR (95% CI)  P      Multivariable OR (95% CI)  P
Age, per 10 y        1.22 (1.08-1.38)         .002   1.18 (1.03-1.35)           .02
Stage III vs I-II    2.87 (1.92-4.29)         <.001  2.54 (1.65-3.91)           <.001
OR = odds ratio, CI = confidence interval.
```

## Diagnostic accuracy tables

- 95% CI for every metric (STARD); CI method in a footnote (Wilson, Clopper-Pearson, DeLong;
  patient-level cluster bootstrap for per-lesion rows); threshold and its source; per-class plus
  macro/micro averages for multi-class; DeLong for AUC comparison, McNemar for Se/Sp; per-reader and
  pooled results for reader studies; per-patient or per-lesion stated.

```
Table 2. Diagnostic Performance of [Test] for [Condition]
          Sensitivity       Specificity       PPV               NPV               AUC
Model A   0.92 (0.87-0.96)  0.85 (0.79-0.90)  0.78 (0.71-0.84)  0.95 (0.91-0.97)  0.94 (0.91-0.97)
95% CIs by Wilson score method (one row per patient). AUC compared by DeLong test.
```

Survival, agreement, reader-study, incremental-value and meta-analysis table layouts are in the
matching reference files.

## Figures

- Save as PDF (vector) and PNG (300 DPI); width 3.5 in (single column) or 7.0 in (double).
- Axis labels with units; colour-blind-safe palette; no top/right frame lines; light grid.
- Use this matplotlib style at the top of the script (it reproduces the original style file):

```python
import matplotlib.pyplot as plt
from cycler import cycler
plt.rcParams.update({
    "font.family": "sans-serif", "font.sans-serif": ["Arial", "Helvetica", "DejaVu Sans"],
    "font.size": 9, "figure.figsize": (3.5, 3.5), "figure.dpi": 300,
    "axes.linewidth": 0.8, "axes.grid": True, "axes.titlesize": 10, "axes.titleweight": "bold",
    "axes.labelsize": 9, "axes.spines.top": False, "axes.spines.right": False,
    "axes.prop_cycle": cycler(color=["#0072B2", "#D55E00", "#009E73", "#CC79A7",
                                     "#F0E442", "#56B4E9", "#E69F00", "#000000"]),
    "grid.color": "#cccccc", "grid.linewidth": 0.5, "grid.alpha": 0.4,
    "lines.linewidth": 1.5, "lines.markersize": 4,
    "xtick.labelsize": 8, "ytick.labelsize": 8, "legend.fontsize": 8, "legend.frameon": False,
    "savefig.dpi": 300, "savefig.bbox": "tight", "savefig.pad_inches": 0.05,
})
```

Typical figures: forest plot of adjusted ORs/HRs; ROC curve; calibration plot; decision curve;
Kaplan-Meier with number at risk; CIF plot; Bland-Altman plot; Love plot; spaghetti plot; diverging
stacked bar for Likert items.
