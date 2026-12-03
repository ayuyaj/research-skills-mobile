---
name: daaf-stata-r-translation
description: Translates Stata commands, do-files and habits into equivalent R code (dplyr/tidyr for data management, fixest for regress/areg/reghdfe/ivregress, plm for xtreg re, survey for svy:, marginaleffects for margins, etable/modelsummary for esttab, ggplot2 for graphs, rdrobust, did, MatchIt and others for causal methods), explains where the two languages think differently, and can annotate R code with matching Stata commands. Use when a student who knows Stata needs to write, read or check R code, convert a do-file, or understand why R behaves differently from Stata.
license: LGPL-3.0
---

# Stata-to-R Translation

Helps a student who learned Stata (often from a textbook, class or replication package) move an analysis to R, or understand R code through Stata eyes. Claude maps commands one by one, warns where the two languages behave differently, and writes R code that gives the same results.

## What to give me

One of:
- **A Stata command or do-file** to translate (pasted, or a photo of the code).
- **R code** you want explained in Stata terms.
- **An R error or surprising result** after translating something yourself.

Helpful extras: what the data looks like (one row = ?), and whether you want `# Stata:` comments above each R line. Ask for missing details one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide how literal or idiomatic the translation should be.

1. **Read the whole Stata code first.** Note which dataset is "in memory" at each point, every `if` condition, missing-value handling, `by:`/`_n`/`_N` use, macros, and options such as `robust`, `cluster()`, `absorb()`.
2. **Map each operation** with the tables in [references/commands.md](references/commands.md) (data management, strings, dates, labels, regression, post-estimation, standard errors, causal methods) and the concepts in [references/paradigm-and-workflow.md](references/paradigm-and-workflow.md).
3. **Check the paradigm traps** (Top differences and the trap list below) for every line: missing values, `na.rm`, `ungroup()`, merge diagnostics, reference levels, default standard errors.
4. **Write the R code** as a script from top to bottom: `library()` calls first, then load, transform, model, output. Use the native pipe `|>`. If the student wants it, put one `# Stata:` comment on the line above each non-trivial operation (format below).
5. **Add checks that replace Stata's automatic messages**: row counts before and after `filter()` and joins (Stata prints "(n observations deleted)" and `_merge`), counts of missing values, and `stopifnot()` for expected conditions.
6. **Say how close the match is**: Very High (near-identical API), High (same capability, similar syntax), Medium (same capability, different API), Low (different paradigm). Name any setting needed to reproduce Stata's numbers exactly (e.g. HC1 robust SEs, small-sample corrections).
7. **Explain how to run it**: Google Colab can run R from a phone or computer browser (runtime type R), or posit.cloud's free RStudio. Install needed packages in the first cell with `install.packages(c("dplyr", "fixest", ...))`. Stata `.dta` files can be read with `haven::read_dta()` after uploading.
8. **Check pasted output** against the student's Stata results if they have them, and explain any differences (usually SE defaults, small-sample corrections, reference levels, or dropped missing values).

If a code tool is available in this chat and can run R, small examples may be tested there; otherwise reason carefully and say the code has not been run. Never claim two outputs match unless both were seen.

### Top paradigm differences

| # | Friction point | Stata | R |
|---|---|---|---|
| 1 | Datasets | one dataset in memory, commands implicit | many data frames; name the one you mean |
| 2 | Missing values | `.` counts as +infinity; 27 kinds (`.a`–`.z`) | `NA` makes comparisons `NA`; `filter()` drops NA rows |
| 3 | Value labels | integer codes + label layer | `factor()` with levels and labels |
| 4 | Groups | `bysort g: gen x = _N` | `group_by(g) \|> mutate(x = n()) \|> ungroup()` |
| 5 | Modification | `replace` changes data in place | `df <- df \|> mutate(...)`: must reassign |
| 6 | Macros | `` `local' ``, `$global` text substitution | ordinary variables, `paste0()`, `as.formula()` |
| 7 | Models | `regress y x1 x2` | `feols(y ~ x1 + x2, data = df)` formula |
| 8 | Grammar | commands | verbs in a pipe (`filter`, `mutate`, `select`, `summarise`) |
| 9 | Indexing | 1-based | also 1-based (little friction) |
| 10 | Packages | `ssc install`, then use | `install.packages()` once, `library()` in every script |

### Trap list (check every translation)

- **`na.rm = TRUE`**: Stata's `mean`, `sum`, `egen` ignore missing; R's `mean()`, `sum()`, `sd()`, `min()`, `max()` return `NA` unless `na.rm = TRUE`. `n()` counts NA rows; count non-missing with `sum(!is.na(x))`.
- **Missing comparisons**: Stata `count if income > 50000` includes missing (missing is huge); R `filter(income > 50000)` drops NA. A translation that keeps Stata's defensive `& !missing(income)` is harmless; one that relies on Stata's behaviour is wrong. Never write `x == NA`; use `is.na(x)`.
- **`ungroup()`** after `group_by() |> mutate()`, or later steps stay grouped.
- **`drop if cond`** becomes `filter(!(cond))`; watch the negation and the NA rows. Example: Stata `drop if income < 0` keeps rows with missing income (missing is not below 0), but R `filter(!(income < 0))` drops them because the condition is `NA`. To match Stata exactly: `filter(!(income < 0) | is.na(income))`.
- **Merges are silent in R**: no `_merge`. Bare `merge` = `full_join()`; `keep(3)` = `inner_join()`; `keep(1 3)` = `left_join()`. Check row counts and duplicate keys (`stopifnot(nrow(df) == pre_count)`).
- **`rowtotal`** treats missing as 0; use `rowSums(pick(x1, x2, x3), na.rm = TRUE)`.
- **Reference level**: Stata uses the lowest code; R uses the first factor level (alphabetical for text). Set it with `relevel(factor(x), ref = "...")` or `i(x, ref = ...)`.
- **Robust SEs are not automatic in base R**: `lm()` needs `sandwich`/`lmtest` (`coeftest(fit, vcov = vcovHC(fit, type = "HC1"))`); with fixest use `vcov = "hetero"` for Stata's `robust`.
- **fixest default SEs are IID**; always write `vcov =` to match `robust` or `cluster()`.
- **Package conflicts**: `dplyr::filter()` vs `stats::filter()`; the last `library()` wins; use `dplyr::filter` if unsure.
- **Syntax false friends**: `.` is not missing; `//` is not a comment (use `#`); backticks quote odd names, not macros; `$` extracts a column, not a global; no `gen`, `replace`, `_n`, `_N`, `L.`, `i.`, `quietly`, `display` (use `mutate`, `if_else`, `row_number()`, `n()`, `lag()`, `factor()`, nothing, `cat()`).
- **Dates**: Stata counts days from 1960-01-01, R from 1970-01-01 (hidden once parsed); `dow()` 0 = Sunday vs `wday()` 1 = Sunday.

### Error message translation

| Stata | R | Meaning |
|---|---|---|
| `variable x not found` | `object 'x' not found` | column/variable does not exist |
| `type mismatch` | `non-numeric argument to binary operator` | wrong type (e.g. number stored as text) |
| `no observations` | 0-row data frame | a filter removed everything |
| `r(601) file not found` | `cannot open file` | wrong path or file not uploaded |
| `merge: key not unique` | more rows than expected after a join | duplicate keys |
| `command unrecognized` | `could not find function` | package not loaded with `library()` |
| `last estimates not found` | object not found | model not saved to a name |

### Annotation format (when the student wants Stata comments)

```r
# Stata: keep if enrollment > 500
df <- df |> filter(enrollment > 500)

# Stata: bysort state: egen mean_score = mean(test_score)
df <- df |> group_by(state) |> mutate(mean_score = mean(test_score, na.rm = TRUE)) |> ungroup()

# Stata: reghdfe wage education experience, absorb(industry year) cluster(state)
fit <- feols(wage ~ education + experience | industry + year, data = df, vcov = ~state)

# Stata: merge 1:1 school_id using "districts.dta", keep(3) nogen
df <- df |> inner_join(districts, by = "school_id")
```

Rules: one single-line `# Stata:` comment directly above each logical operation; annotate data wrangling, models, plots, causal and survey calls; do not annotate `library()`, printing/checking lines or file loading boilerplate. These comments go alongside (not instead of) comments explaining intent, reasoning and assumptions.

### Command mapping overview

| Stata | R package | Fidelity | Key difference |
|---|---|---|---|
| `regress`, `areg`, `reghdfe` | fixest | Very High | FE after `\|` in the formula |
| `xtreg, fe` | fixest | Very High | no `xtset`; FE in the formula |
| `xtreg, re` | plm | High | needs `index = c("id", "year")` |
| `ivregress`, `ivreg2`, `ivreghdfe` | fixest | Very High | three-part formula `y ~ x \| fe \| endog ~ z` |
| `logit`, `probit`, `ologit`, `mlogit` | stats `glm` / MASS / nnet | High | `family = binomial`; separate packages for ordered/multinomial |
| `poisson`, `ppmlhdfe`, `nbreg` | fixest `fepois` / MASS `glm.nb` | Very High | multi-way FE in `fepois` |
| `margins`, `marginsplot` | marginaleffects | High | different function names (`avg_slopes`, `predictions`) |
| `test`, `lincom`, `nlcom` | car / marginaleffects `hypotheses()` | High | string hypotheses |
| `esttab`, `outreg2` | fixest `etable()` / modelsummary | High | flexible output formats |
| `gen`, `replace`, `drop`, `keep`, `sort` | dplyr | Medium | verbs instead of commands |
| `merge`, `append` | dplyr joins, `bind_rows` | High | named join types, no `_merge` |
| `collapse`, `egen` | dplyr `summarise` / `mutate` + `group_by` | High | choose aggregate vs keep rows |
| `reshape long/wide` | tidyr `pivot_longer` / `pivot_wider` | High | explicit column arguments |
| `graph twoway`, `histogram`, `graph bar` | ggplot2 | Medium | layered grammar of graphics |
| `svyset`, `svy:` | survey | Very High | `svydesign()` + `svymean()` etc. |
| `rdrobust`, `rdplot` | rdrobust | Very High | same project, same API |
| `binsreg` | binsreg | Very High | same project (use `binsglm` for logit/probit versions) |
| `synth` | augsynth / Synth | High | several implementations |
| `local`, `global`, `foreach`, `forvalues` | variables, `for` loops | Low | value binding instead of text substitution |

## Output

- **Translation**: a two-column table (Stata line → R line) for short snippets, or a complete R script in a fenced block (with `# Stata:` comments if requested) for do-files, followed by "Things that behave differently" (bullet list of traps that apply) and "How close is the match" (fidelity and settings for identical numbers).
- **Explanation of R code**: for each block, what it does and the Stata command a Stata user would have written.
- **Debugging**: the error translated into Stata terms, the cause, and corrected code.

## Limits of the phone version

The original skill is part of a data-analysis framework where agents write and execute R scripts in a fixed container (with some packages unavailable and installs blocked) and add Stata comments on request. On the phone, Claude does not run Stata or R: it translates, explains and checks code, and the student runs it in Google Colab's R runtime, posit.cloud or a school computer, where any package can be installed.
