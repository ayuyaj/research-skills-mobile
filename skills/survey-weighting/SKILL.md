---
name: survey-weighting
description: Weights a survey sample to known population shares by raking (iterative proportional fitting) to separate margins or by cell weighting to a joint table, optionally trims extreme weights and re-rakes, and reports the design effect, Kish effective sample size, weight distribution and weighted against unweighted estimates. Also reports the design effect of weights the student already has. Use when the student says their sample has too many of one group (girls, older people, one year group), asks to weight, rake or post-stratify a survey, or asks about design effect or effective sample size.
license: MIT
---

# Survey Weighting

Gives each respondent a weight so the sample matches known population shares (for example sex, age group, school year, region), then says what that weighting cost in precision. Weighting fixes the mix of the sample on the variables you weight on. It does not fix people choosing not to answer for other reasons.

## What to give me

- **The targets** (the one input that must never be invented): which population the survey should represent, the share of each category in it, and where those shares come from (source and year), e.g. "school roll for 2025: 52% girls, 48% boys".
- **The sample**, in one of these forms:
  - a table of counts per category combination (e.g. girls Year 10: 34, girls Year 11: 41, …), typed or pasted, which is enough to weight by hand; or
  - respondent-level data (one row per person) pasted as CSV or attached as a spreadsheet.
- **One or two key questions** whose answers you want to compare unweighted vs weighted (categorical answers such as Yes/No).

Ask for the targets first: "What population should the sample represent, and where do the target shares come from?" If the student has none, help them find an official source (a census or statistics office table, the school's own figures) and confirm the categories match the questionnaire before weighting. If web search is available in this chat, it may be used to locate such a table, but the student must confirm the figures; never fill in shares from memory. Ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which variables to weight on, whether to collapse a category, whether to trim). Formulas, conventions and worked checks are in [references/method.md](references/method.md).

1. **Choose the method.**
   - **Raking** when the targets are separate margins (share by sex, share by age, …). Needs only the margins and copes with several variables.
   - **Cell weighting** (post-stratification) when the targets are a joint table (share of each sex × age combination). Every cell then matches exactly.
   - **Diagnostics only** when the student already has weights and wants the design effect and effective n: compute those and change nothing.
2. **Check the inputs.**
   - List each weighting variable's categories in the data and in the targets. Every data category needs a target, and every target category with a positive share needs at least one respondent. If not, stop and propose a collapse (combining categories, e.g. 65–74 and 75+ into 65+), applied to both data and targets. Matching ignores case and spacing, but report spellings that were merged.
   - Check the target units: percents should add to 100 (±1 for rounding), shares to 1 (±0.01). Totals near but not at 100 or 1 (90–110, 0.9–1.1) are ambiguous: ask. Counts that disagree between variables: ask which population total to use.
   - Missing values on a weighting variable: stop and ask. Options: map them to a category that has a target, or leave those respondents' weight unchanged on that margin ("skip margin"). Say which was chosen.
   - Flag categories under about 2% of the sample or of the targets as candidates for collapsing. Ask before collapsing: it changes what the margin controls.
   - For cell weighting, flag cells with fewer than 5 respondents as unstable.
   - Never edit respondents' answers.
3. **Compute the weights.** Work on the table of cell counts (every respondent in the same combination of categories gets the same weight).
   - **Raking:** start all weights at 1 (or the base weights). For each variable in turn, multiply each category's weight by target total ÷ current weighted total. One pass over all variables is one iteration. Repeat until every margin is within tolerance. Show iteration 1 in full and then a summary row per iteration.
   - **Cell weighting:** weight = target share × n ÷ cell count.
   - If a code or analysis tool is available, use it for the calculation and show the result tables; otherwise work it out step by step and show the working. By hand, use a tolerance of 0.1 percentage point and say so. Hand arithmetic over many iterations is error-prone, so without a tool only weight small count tables (at most 3 variables and about 12 cells) by hand. At the end, recompute every weighted margin from the final weights and show that it matches its target. For anything larger, use the Colab code below.
   - For respondent-level data too large to do by hand and no code tool, give the student the ready-to-run code in [references/colab-code.md](references/colab-code.md) for Google Colab, and ask them to paste back what it prints.
   - Stop and explain if: a category with a positive target has no weight left (the targets cannot all be met, so raking cannot create people: fix zero targets or collapse); it does not converge (two variables nearly the same in the sample: collapse or drop one).
   - Rescale weights to average 1 (or to sum to the population total when the targets are agreed counts; say which).
4. **Read the diagnostics.**
   - Margins: weighted share equals target for every category.
   - Kish design effect deff = n Σw² ÷ (Σw)² = 1 + CV², effective sample size n_eff = (Σw)² ÷ Σw² = n ÷ deff (explain: the weighted sample carries about as much information as n_eff unweighted respondents).
   - Weight distribution: min, 5th percentile, median, 95th percentile, max, max/mean, max/min (undefined if any weight is 0; count the zeros instead).
   - Mean weight per category (which groups were scarce in the sample).
   - Warnings: largest weight over 5 × the mean (offer trimming); a positive weight under 0.01 × the mean (that respondent barely counts: collapse sparse categories or drop a variable); deff above 2 (the sample is worth less than half its size).
5. **Trim only if needed, and compare.** If max/mean is above 5 or the deff is far higher than the student can afford, offer to cap weights at 5 × the mean (and optionally floor at 0.2 × the mean), then re-rake, repeating until the bounds and the margins both hold. Margins win: if re-raking pushes a weight back over the cap, report "cap not met" with the actual max/mean. Cell weights are not trimmed. Show key estimates with and without trimming. Bounded calibration (R `survey::calibrate` with bounds) is the next step beyond this and is not done here.
6. **Estimate.** For each key question: unweighted share, weighted share (Σw of those giving the answer ÷ Σw of those who answered), and an approximate 95% Wilson interval computed on the effective n of those who answered (formula in the method notes). Label the interval as an approximation.
7. **Deliver the weights.** Give a table of weights per category combination that the student can copy into their spreadsheet as a new column (match each respondent to their combination). If file creation is available, offer a CSV with the original rows plus a `weight` column; never overwrite the student's original file. Rows in a zero-target category get weight 0; rows excluded for an unusable base weight get a blank weight.
8. **Say what weighting fixes and what it costs.**

### Common mistakes to prevent

- Inventing or guessing target shares, or taking them from a different population (all adults for a survey of pupils).
- Category definitions that do not match the questionnaire (age bands, "other" gender, year-group boundaries).
- Weighting on many variables with small cells, which inflates the design effect for little bias reduction.
- Reporting the weighted total as the sample size, or running significance tests on weighted counts.
- Trimming silently, or comparing survey waves weighted on different variables or targets.
- Claiming weights make a volunteer sample representative: they fix only the weighted variables.

### Checks before answering

- Did the targets come from the student or a named source, with population and date stated?
- Do all margins match their targets (or is the trimming trade-off stated)?
- Are deff and effective n reported next to n?
- Are collapsed categories, missing-value handling and trimming stated?
- Is max/mean reported, trimming offered when it passes 5, and an unmet cap or a weight under 0.01 × the mean stated?
- Are weighted estimates shown next to unweighted ones, with intervals labelled approximate?
- Was every number either computed in the chat (with working shown or a tool used) or pasted back by the student, and nothing invented?

## Output

```markdown
## Weighting: <survey>, <n> respondents

**Targets:** <variables>, from <source, year>, for <population>.
**Method:** raking on <k> variables, converged in <i> iterations (margins within <tol>) | cell weighting | diagnostics of existing weights only.
<Trimmed at <R> × mean and re-raked (cap met | cap not met: largest <x> × mean) | Not trimmed.>

| Variable | Category | n | Before weighting | Target | Weighted | Mean weight |
|---|---|---|---|---|---|---|

| n | Kish effective n | Design effect (1 + CV²) | Efficiency | Min | 5th pct | Median | 95th pct | Max | Max / mean | Max / min |
|---|---|---|---|---|---|---|---|---|---|---|

**Cost in precision:** design effect from unequal weighting <deff> (Kish, 1 + CV²), effective n <n_eff> of <n> (<eff>%). Weights from <min> to <max> (max <x> × mean).

**Weights to use:** <table: category combination → weight>

**What changed:** <key estimates, unweighted vs weighted, with approximate 95% intervals>

| Answer | n | Unweighted | Weighted | 95% interval (Kish approx.) |
|---|---|---|---|---|

**Caveats:** <weighting variables only; intervals use the Kish approximation; collapsed categories; trimming; missing values handled how>.
**Warnings:** <any from step 4>
```

## Limits of the phone version

The original runs a bundled Python script on the student's CSV files (reading any delimiter or encoding, detecting survey-platform headers, raking to a 10⁻⁶ tolerance, trimming, and writing a new CSV with a weight column), and can pull responses from an online survey platform. Here Claude does the same calculation in the chat on a table of category counts (or with a code tool if one is available), and gives ready-to-run code for Google Colab when the respondent-level data is too large to handle by hand. The platform connection and the hand-off to companion cross-tabulation skills were dropped.
