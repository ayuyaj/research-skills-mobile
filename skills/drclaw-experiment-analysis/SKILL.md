---
name: drclaw-experiment-analysis
description: Analyses machine-learning or other experiment results, checks data quality, chooses and runs the right significance tests with effect sizes and multiple-comparison corrections, compares models and ablations, specifies publication-quality figures, and drafts a Results section with a quality checklist. Use when the student asks to analyse experimental results, compare model performance, test whether a difference is significant, create results visualisations, or write a Results section from their data.
license: AGPL-3.0
---

# Experiment Results Analysis

Turns a student's experiment results into sound statistics, clear figures and an honest Results section, following the standards reviewers expect in ML/AI papers.

## What to give me

- The results: pasted as a table (CSV text works, e.g. `run,accuracy,f1_score,training_time`), typed in, attached as a file or photographed. One row per run (a run is one repeat of the experiment, usually with a different random seed) is best.
- What was compared: methods or models, datasets, and which is the student's own.
- Optionally: random seeds, hyperparameters, hardware and training time, and what the analysis is for (a report, a science fair, a paper).

Ask for one missing item at a time. If only averages are given, ask whether the individual runs are available, because the tests need them.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which test, which comparisons, what to claim). If a code or analysis tool is available, use it for the calculations; otherwise work them out step by step and show the working. Statistical details, formulas and critical values are in [references/statistics.md](references/statistics.md); writing, table and figure rules are in [references/writing-and-figures.md](references/writing-and-figures.md).

Pipeline: data loading → validation → statistical analysis → comparison → visualisation → writing → quality check. The student can ask for only part (e.g. "just the comparison" or "just figure specs").

### Step 1: Load and validate the data

Restate the data as a clean table and check:
- **Completeness:** missing values, impossible values (accuracy over 100%), outliers (IQR rule or |z| > 3). For an outlier, first ask whether it is a data error; never delete it silently.
- **Consistency:** same metrics, units and number of runs for every method.
- **Reproducibility:** seeds, versions and settings recorded. Flag fewer than 3 runs per method: statistics on 1–2 runs are unreliable, so recommend 3–5 (5–10 preferred, 10+ for noisy tasks).
- **Design:** are the measurements **paired** (every method run on the same datasets or seeds) or **independent**? This decides the test.

### Step 2: Statistical analysis

1. **Descriptive statistics** for each method and metric: mean, SD, SE, 95% CI, and n. Always label SD vs SE.
2. **Assumption checks** before t-tests or ANOVA: normality (Shapiro-Wilk for n < 50, Q-Q plot), equal variances (Levene), independence. With 3–5 runs, say these checks have little power.
3. **Choose the test** with the decision tree in the reference: paired t-test / Wilcoxon signed-rank; independent t-test / Welch / Mann-Whitney U; ANOVA / Welch's ANOVA / Kruskal-Wallis / Friedman for 3+ methods, with post-hoc tests (Tukey HSD, Dunnett for comparisons with one baseline, Dunn). Explain why this test fits. Decide before seeing p-values, and never switch tests to get significance (p-hacking).
4. **Compute** the statistic, degrees of freedom and p-value (exact with a code tool; otherwise as a range against the critical values), plus an **effect size** (Cohen's d, η² or r) and its size label.
5. **Correct for multiple comparisons** when more than one test is run (Bonferroni α' = α/k, Holm, or Benjamini-Hochberg). Show α' and which results survive.
6. **Check consistency** of any statistics the student already wrote: df matches the test, p fits t and df, d fits the means and SDs.

### Step 3: Compare models

- **Dimensions:** accuracy or other performance metrics, training time and inference speed, model size (parameter count), robustness and generalisation.
- **Baseline comparison:** same data splits, same tuning effort, same number of runs for every method; flag unfair comparisons.
- **Ablation study** (removing one component at a time): table with the full model first and a Δ column; rank components by contribution.
- **Cross-dataset results:** note where gains are larger or smaller and avoid generalising beyond the datasets tested.
- **Hyperparameter sensitivity:** report the search range and method, and that tuning used a validation set, not the test set.

### Step 4: Visualisation

Recommend the chart type for each message (line for training curves, bar for comparisons and ablations, box for run distributions, heatmap for confusion matrices, scatter for relationships) and write a **figure specification** for each: axes, series, Okabe-Ito colours, error type, size, caption. Rules: error bars or bands with the type stated, colour-blind-safe and readable in black and white, bar charts starting at 0, vector format, at most 5–7 lines per chart.
- If the student wants the actual figures, write complete matplotlib code they can run in Google Colab (free, runs in the phone's browser) that saves PDF files. If a code tool is available here, draw a preview.
- Optionally show a quick text table or Mermaid chart in the chat.

### Step 5: Write the Results section

Draft text using the structure in the reference: overview of main findings, brief setup, performance comparison, ablation, statistical significance, qualitative analysis. For each experiment, state what it tests, point the reader to the key observation, give complete statistics, and stay within what the data show. Include negative results and limitations. Write it as a draft for the student to edit, not as finished work.

### Step 6: Quality check

Run the checklist under Output and mark each item ✅, ⚠️ (partly) or ❌ with a one-line fix.

### Guardrails

- **Never fabricate.** Use only numbers the student gave or that you computed from them. Never invent runs, seeds, p-values, baselines or citations. Mark anything assumed.
- **No cherry-picking:** report all runs, not the best one. **No over-claiming:** "on the datasets tested", not "best overall".
- Do not change the student's data; suggest corrections and let them decide.

## Output

Give the student an **analysis report** and, if asked, a **Results draft** and **figure specifications**.

```markdown
# Experiment Analysis Report

## Summary
- [3–5 bullets: main findings, with numbers, test results and effect sizes]

## 1. Data check
| Method | Metric | n runs | Missing | Outliers | Notes |
Design: paired / independent. Issues: ...

## 2. Descriptive statistics
| Method | Metric | Mean | SD | SE | 95% CI | n |
(SD = standard deviation over n runs.)

## 3. Significance tests
Assumption checks: ...
| Comparison | Test (why) | Statistic (df) | p | Effect size | Significant after correction? |
Correction: Bonferroni, α' = 0.05 / k = ...

## 4. Comparison / ablation
| Configuration | Metric | Δ |
Key findings: ...

## 5. Suggested figures
**Figure 1:** type, axes, series, colours, error type, size, caption

## 6. Quality checklist
- [ ] All runs reported; SD or SE labelled; number of runs given
- [ ] Test method and significance level stated; assumptions checked
- [ ] p-values and effect sizes reported; multiple comparisons corrected
- [ ] Figures readable in black and white, with error bars or bands
- [ ] Hyperparameter search ranges reported
- [ ] Compute reported (GPU/CPU type, time)
- [ ] Random seeds stated
- [ ] Code and data available

## 7. Next steps
[Missing runs, extra baselines, error analysis, limitations to state]
```

If the app can create files, offer the report or Results draft as a downloadable document and the tables as .csv; otherwise everything stays in the chat.

## Limits of the phone version

The original reads result files, TensorBoard logs and pickles from disk and saves PDF figures and report files through a command and agent pipeline. Here the student pastes or attaches results; Claude computes statistics with a code tool if one is available, or by hand with critical-value ranges instead of exact p-values; figures are specified and written as matplotlib code for Google Colab rather than saved directly.
