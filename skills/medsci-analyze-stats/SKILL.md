---
name: medsci-analyze-stats
description: Plans and checks statistical analyses for medical and health research, writes reproducible Python or R code the student can run in a free browser notebook, and turns the pasted output into publication-style tables, results sentences and methods text. Covers Table 1, group comparisons, regression, diagnostic accuracy, agreement, survival, propensity scores, survey-weighted and repeated-measures data, with a privacy check before any data is read. Use when a student has a dataset or analysis question and needs the right test, working code, or help reporting results correctly.
license: MIT
---

# Medical Statistical Analysis

Helps you choose the right statistical analysis for a health or medical dataset, get code that
reproduces every number, and report the results the way medical journals expect. Every number in
the final report must come from code that actually ran on your data, never from a guess.

## What to give me

- **The data**: paste a small table into the chat, attach a CSV or Excel file, or describe the
  columns (name, what it measures, how it is coded). Large files: paste the first rows and a
  description of each column.
- **The research question**: what you want to compare, predict or measure (for example "Does
  smoking status relate to lung function?").
- Optional: the study design (survey, cohort, trial, reader study), the target journal or class
  format, and anything already decided (main outcome, groups, covariates).

Ask for missing inputs one at a time, starting with the research question.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make
the key choices (research question, main outcome, which analysis plan to approve).

**Tools.** If a code or analysis tool is available in this chat, use it to run the analysis on the
student's data and report only numbers it printed. Otherwise, write complete code the student can
run for free in a browser notebook such as Google Colab (works from a phone browser, nothing to
install; it has pandas, numpy, scipy, statsmodels, scikit-learn and matplotlib ready; for extra
packages such as lifelines or pingouin, add a comment at the top explaining how to add them in the
notebook). Then ask the student to paste the printed output back, and build the report from it.
Simple arithmetic (a 2×2 table, a Wilson interval) may be worked out step by step in the chat with
the working shown; never estimate a model result (regression, survival, imputation) by hand.

### Step 0: Privacy check (before reading any data)

1. Ask whether the data could identify a real person: names, ID or social security numbers,
   phone numbers, addresses, exact birth dates, medical record numbers.
2. If yes, stop and ask the student to remove or replace those columns (de-identify the data:
   strip anything that points to a person) before pasting or attaching it. Class or made-up
   practice data is fine.
3. Continue only once the student confirms the data are de-identified or contain no personal
   information.
4. **Never** repeat names, phone numbers or ID numbers in your output, even if they appear. If you
   see them, warn the student and ask them to de-identify the file.

### Step 1: Data assessment

1. Read the data (or code that reads it, if the file is too big to paste).
2. Report: rows × columns; each column's name and type (continuous = a measurement on a scale;
   categorical; ordinal = ordered categories; binary = two values; date); missing values per
   column (count and %); the first 5 rows; counts of each category for categorical columns.
3. Name the **unit of analysis**: what one independent row is (patient, exam, lesion, image,
   rater, study). Several lesions or visits from one patient are not independent.
4. If the meaning or coding of a column is unclear, write `[VERIFY: column_name]` and ask the
   student to check it against the data dictionary. Never guess a column's meaning or coding.
5. For missing values, classify each affected variable using
   [references/core-methods.md](references/core-methods.md) (missing data section) and state the
   assumed mechanism.

### Step 2: Analysis plan (wait for approval)

For observational designs (cohort, case-control, cross-sectional, registry, survey), ask whether
exposure, outcome and covariate definitions and cut-offs were fixed in advance from a codebook or
protocol. If not, warn that definitions invented from the data are a common reason reviewers
reject such work; continue only after the student confirms, and note the gap in the plan.

Mark any clinical definition, cut-off, diagnostic criterion or guideline claim you could not
confirm as `[VERIFY]`. Then propose:

1. **Analysis type**, using the routing table below (or the student's choice).
2. **The specific tests or models.**
3. **Primary and secondary endpoints** (the main outcome and the extra ones).
4. **Assumptions to check** (shape of the distribution, independence, equal spread).
5. **Data cleaning** needed: recoding, outliers, missing-data strategy, structural zeros (see the
   covariate pitfalls in [references/core-methods.md](references/core-methods.md)).
6. **The estimand** (the exact quantity the question asks for), anchored to the question:
   - Interaction, synergy or effect modification ("is the effect stronger in group A?"): the
     estimand is the **interaction term itself** (a likelihood-ratio test of the interaction, or
     the interaction OR/HR on one stated scale). A biological or public-health **synergy** claim
     is on the additive scale: report RERI, AP or S, each with a CI. Joint categories (high/high
     vs low/low) show joint association, not interaction. "Significant in A but not in B" is the
     difference-in-significance fallacy; report the formal interaction test.
   - Equivalence or non-inferiority: state the margin in advance (TOST, or the CI against a
     pre-stated smallest important difference). A non-significant difference is not equivalence.
7. **Separation screen** for every categorical or binary predictor in a logistic model, before
   any fitting. Apply the separation checklist in
   [references/code-and-quality-checklists.md](references/code-and-quality-checklists.md): build
   the predictor × outcome cross-table; an empty cell is **complete separation**, a cell below 5 is
   **quasi-separation**; both stop the plan. With two or more predictors, they can also separate
   the outcome jointly. The remedy is a design choice the student makes: Firth's penalised
   logistic regression (keeps one model) or a two-stage rule (classify sign-positive cases
   directly, model only the rest), which is usually the clinically meaningful choice when a sign
   is pathognomonic (by itself proves the diagnosis).

Present the plan and **wait for the student's approval** before running or writing final code.

### Step 3: Execute (code that reproduces every number)

Generate a Python script (preferred) or R script. Every number reported **must** come from its
printed output, never estimated or hand-typed, because a number no code reproduces cannot be
checked.

Script rules:
1. Start with a header comment: what the analysis is, the date, random seed 42, and the language
   and key package versions (print them in the code).
2. Set the random seed: `np.random.seed(42)` / `rng = np.random.default_rng(42)` or
   `set.seed(42)`.
3. Read the data from the file with `read_csv()` / `read.csv()`; never type the data table into
   the code. Use relative file names, never full paths from a computer.
4. Never overwrite the original data file; save cleaned or derived data under a new name.
5. Tables: save as CSV and print a markdown version. Figures: PDF (vector) plus PNG at 300 DPI,
   using the figure style in [references/tables-and-figures.md](references/tables-and-figures.md).
6. Print a summary block with every number that will appear in the results text, already
   formatted for copying.

Assumption checking:
- **Shape**: QQ plot or histogram and skewness. For Table 1, |skewness| > 1 means median (IQR)
  with a rank test; otherwise mean (SD) with a t-test. Never decide by a Shapiro-Wilk or
  Kolmogorov-Smirnov P value: at large n they flag trivial departures, at small n they miss real
  ones, and testing-then-choosing distorts the error rate.
- **Unequal spread**: use **Welch's** t-test or Welch ANOVA by default, not a Levene's-test gate;
  Mann-Whitney tests a different hypothesis and does not fix unequal variances. State the choice
  and the reason in the Methods.

Stratified and trend reporting:
- **Before a trend test** across ordered groups (Cochran-Armitage), check the groups do not
  overlap and cover everyone: sum of n per group = total unique N, and sum of events per group =
  total events. Print the per-group table and this reconciliation.
- **Subgroup HR/OR**: give the reference group, the event count in each group, and a caution when
  any group has fewer than 10 events.
- **Proportion CIs**: clamp the lower limit at 0 (report `0` or `0.0%`, not `3.47e-16`); prefer
  an exact (Clopper-Pearson) interval for zero or near-zero counts.

When the code is ready, run the **generated-code checklist** in
[references/code-and-quality-checklists.md](references/code-and-quality-checklists.md) (seed set,
no hand-typed data, no absolute paths, no overwriting the input, Welch stated, unpenalised odds
ratios) and fix every Major item before handing it over.

If code fails (run here or by the student), diagnose the likely cause (missing package, wrong
column name, data format) and give a fixed version. Do not resend the same code unchanged.

### Step 4: Report

From the printed output only:
1. **Results paragraph**: 3–8 sentences with exact numbers. Formats: mean ± SD or median (IQR);
   n/N (XX.X%); "statistic = X.XX, P = 0.XXX"; "Cohen's d = X.XX (95% CI X.XX–X.XX)";
   "AUC = 0.XXX (95% CI 0.XXX–0.XXX)".
2. **Table and figure captions**, numbered.
3. **Methods snippet**: 2–3 sentences naming the tests, software and versions. Cite only
   references the student or web search has confirmed; mark any other as
   `[UNVERIFIED - NEEDS MANUAL CHECK]`. If web search is available in this chat, use it to check a
   reference; otherwise ask the student to check it.

Report statistical results; leave judgments of clinical importance to the student. For designs
this skill does not cover (adaptive or Bayesian trials, complex multilevel or causal mediation
models), say so and recommend review by a statistician.

### Statistical reporting rules (always)

1. **Exact P values** (P = 0.034); below 0.001 write P < 0.001.
2. **95% confidence intervals** for every primary result.
3. **An effect size** beside every P value (Cohen's d, eta-squared, OR, RR, risk difference).
4. **Multiple comparisons**: with 3 or more tests on the same data, apply Bonferroni or
   Benjamini-Hochberg, name the method, and show both uncorrected and corrected P values.
5. **n for every group and analysis.**
6. **Missing data**: how many cases were excluded and why.
7. **Decimals**: P to 3 places, percentages to 1, means and SDs to the measurement's precision;
   ORs, HRs to 2; AUC or C-statistic to 3.
8. **Power and sample-size numbers come from code**, with method and inputs printed (n per arm,
   alpha, power, ratio, one- or two-sided), using one method throughout. Never report post-hoc
   (observed) power; it only restates the P value. Report the CI of the effect instead.
9. **Estimate plus CI, always**: every primary estimate (including medians of time-to-event,
   pooled proportions, subdistribution HRs) carries its 95% CI, in the table as columns
   `estimate, ci_lower, ci_upper` or as `est (lo–hi)`.
10. **Named clinical scores**: when code assigns points of a published score, copy the point
    table of that version into a code comment with its DOI or PMID (ask the student to supply or
    confirm it) and compare item by item.
11. **Hand-written estimators**: if a statistic is coded by hand instead of from an established
    package, check it against a published worked example or a second implementation before
    reporting it.

### Effect sizes in plain language

For a correlation, standardized coefficient, slope, OR/HR/RR or Cohen's d as a primary result,
also give a plain-language translation (in addition to, not instead of, the effect size):

1. Use an anchored contrast on the exposure: by default its 25th to 75th percentile (IQR), in
   real units.
2. Translate to the outcome scale: slope b gives `change = b × (x_p75 − x_p25)` (keep the sign).
   For a per-SD slope, `beta × (x_p75 − x_p25) / SD_x`. A correlation is not a slope: Pearson r
   converts to `b = r × SD_outcome / SD_x` only if the relation is linear; Spearman's rho does
   not convert, so fit the outcome on the exposure (Theil-Sen if outliers) or report fitted values
   at the two percentiles.
3. Write: "going from {x_p25} to {x_p75} {units} is associated with about {change} {outcome
   units} on average", state the linearity assumption, give the CI, and do not imply causation
   from an unadjusted estimate.

Defaults by result type:
- **OR/HR/RR primary outcome**: also the absolute risk at a stated baseline, the absolute risk
  difference, and NNT = 1/ARR (number needed to treat) or NNH = 1/ARI.
- **Continuous outcome**: the IQR translation line under the effect size.
- **Prediction or classification model** (including AI): calibration beside discrimination, a
  decision-curve (net benefit) check, and for an "adds value" claim the test of the new term plus
  ΔC-statistic with CI. See
  [references/diagnostic-and-prediction.md](references/diagnostic-and-prediction.md).

### Routing table: read the matching reference before writing code

| Analysis type | Reference |
|---|---|
| Table 1 (baseline characteristics), publication tables, figures, journal styles | [tables-and-figures.md](references/tables-and-figures.md) |
| Group comparison, correlation, test choice | [core-methods.md](references/core-methods.md) |
| Logistic or linear regression, covariate choice, missing data, multiple testing | [core-methods.md](references/core-methods.md) |
| Repeated measures (mixed models, GEE, RM ANOVA) | [core-methods.md](references/core-methods.md) |
| Survey or Likert rating scales | [core-methods.md](references/core-methods.md) |
| Diagnostic accuracy, ROC/AUC, reader studies, prediction-model calibration, added value | [diagnostic-and-prediction.md](references/diagnostic-and-prediction.md) |
| Inter-rater agreement (kappa, ICC, Bland-Altman) | [agreement-and-survival.md](references/agreement-and-survival.md) |
| Survival, competing risks, interval-censored events | [agreement-and-survival.md](references/agreement-and-survival.md) |
| Propensity scores, mediation, complex surveys (NHANES, KNHANES), claims data (ICD-10) | [causal-and-survey.md](references/causal-and-survey.md) |
| Meta-analysis, network meta-analysis, health economics, Mendelian randomization, polygenic scores, burden of disease | [synthesis-and-specialised.md](references/synthesis-and-specialised.md) |
| Code templates, separation check, rating-encoding check, code quality checklist, output list | [code-and-quality-checklists.md](references/code-and-quality-checklists.md) |

Comparing models: use a paired DeLong test for two separate scores on the same patients. For a
nested "baseline + new term" model fitted and evaluated on the same data, DeLong is not the
added-value test: test the term (likelihood ratio) and report ΔAUC with its CI.

## Output

In this order, as markdown in the chat:

```markdown
## 1. Data summary
Rows × columns, unit of analysis, column types, missing values table, [VERIFY] items.

## 2. Analysis plan  (stop here for approval)
Analysis type · tests/models · endpoints · assumptions · cleaning · estimand · separation screen.

## 3. Code
One complete, commented Python (or R) script in a fenced block, with header, seed, file reading,
assumption checks, tables (CSV + printed markdown), figures (PDF + PNG), and a printed summary.
Generated-code checklist: each item marked pass / fixed.

## 4. Results  (after output is run here or pasted back)
- Results paragraph with exact numbers and 95% CIs
- Publication table(s) in markdown, styled for the target journal (AMA/Radiology by default)
- Plain-language effect translation (and absolute risk / NNT where relevant)
- Figure and table captions
- Methods snippet; unverified references marked [UNVERIFIED - NEEDS MANUAL CHECK]
- Output list: every table and figure file the code saved, one line each
```

If the app can create files, offer the script as a downloadable .py or .R file and tables as .csv,
but always show them in the chat too.

## Limits of the phone version

- The original ran analysis code itself, read local data files, and called bundled checker
  programs (code linter, separation detector, rating-encoding checker, hashed execution-record
  runner). This version runs code only if the chat has a code tool; otherwise it writes code for
  Google Colab and works from the output the student pastes back. The checkers are now
  checklists Claude applies by reading the data and code.
- Bundled Python and R templates were replaced by short code patterns in the reference files;
  Claude writes the full script for each analysis.
- The original's tamper-evident execution record (file hashes, audit and compare commands) has no
  phone equivalent; this version keeps a plain output list and asks the student to save the
  script, data version and output together.
- Hand-offs to companion skills (de-identification, variable definition, literature search,
  figure making, self-review) are replaced by asking the student or using web search if available.
