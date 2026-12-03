# Command-by-command mappings (Stata 18 → R 4.5; dplyr 1.2, tidyr 1.3, fixest 0.14, plm 2.6, survey 4.5, marginaleffects 0.32, rdrobust 3.0)

## Data I/O

| Stata | R | Notes |
|---|---|---|
| `use "file.dta"` | `df <- haven::read_dta("file.dta")` | keeps Stata labels as attributes |
| `use var1 var2 using file.dta` | `haven::read_dta("file.dta", col_select = c(var1, var2))` | |
| `import delimited file.csv` | `df <- readr::read_csv("file.csv")` | guesses types |
| `save file.dta, replace` | `haven::write_dta(df, "file.dta")` or `readr::write_csv(df, "file.csv")` | |
| (parquet) | `arrow::read_parquet()`, `arrow::write_parquet()` | fast columnar format |

## Creating and changing variables

```stata
gen newvar = oldvar + 7
gen category = "low" if income < 30000
replace category = "mid" if income >= 30000 & income < 80000
replace category = "high" if income >= 80000
replace income = 0 if missing(income)
rename (old1 old2) (new1 new2)
```

```r
df <- df |> mutate(newvar = oldvar + 7)
df <- df |> mutate(category = case_when(
  income < 30000 ~ "low",
  income < 80000 ~ "mid",
  TRUE ~ "high"))
# note: in the Stata code, missing income counts as +infinity and ends up "high";
# this R code does the same (NA matches no condition, so TRUE ~ "high" applies).
# If missing income should stay missing, add it explicitly:
df <- df |> mutate(category = if_else(is.na(income), NA_character_, category))
df <- df |> mutate(income = replace_na(income, 0))      # or coalesce(income, 0)
df <- df |> rename(new1 = old1, new2 = old2)
```

| Stata | R |
|---|---|
| `replace var = expr if cond` | `mutate(var = if_else(cond, expr, var))` |
| `mvdecode var, mv(-9 -99)` | `mutate(var = if_else(var %in% c(-9, -99), NA, var))` (one value: `na_if(var, -9)`) |
| `destring var, replace` | `mutate(var = as.numeric(var))` |
| `tostring var, replace` | `mutate(var = as.character(var))` |

## Selecting rows and columns, sorting

| Stata | R |
|---|---|
| `keep var1 var2` | `select(var1, var2)` |
| `keep varstem*` | `select(starts_with("varstem"))` |
| `drop var1 var2` | `select(-var1, -var2)` |
| `keep if year == 2020` | `filter(year == 2020)` |
| `drop if missing(income)` | `filter(!is.na(income))` or `drop_na(income)` |
| `keep if inlist(state, "CA", "NY")` | `filter(state %in% c("CA", "NY"))` |
| `keep in 1/10` | `slice_head(n = 10)` |
| `keep in -5/l` | `slice_tail(n = 5)` |
| `sort var1 var2` | `arrange(var1, var2)` |
| `gsort -var1 var2` | `arrange(desc(var1), var2)` |

## Groups: `by:`, `egen`, `collapse`

```r
# bysort state: egen mean_score = mean(test_score) ; gen state_count = _N ; gen state_obs = _n
df <- df |> group_by(state) |>
  mutate(mean_score = mean(test_score, na.rm = TRUE), state_count = n(), state_obs = row_number()) |>
  ungroup()

# collapse (mean) test_score (sum) enrollment (count) n=school_id, by(state)
state_stats <- df |> group_by(state) |>
  summarise(test_score = mean(test_score, na.rm = TRUE),
            enrollment = sum(enrollment, na.rm = TRUE),
            n = n())   # note: Stata (count) counts non-missing; use sum(!is.na(school_id)) to match exactly

# bysort state (year): gen prev = test_score[_n-1]   (also xtset + L./F./D.)
df <- df |> arrange(state, year) |> group_by(state) |>
  mutate(prev = lag(test_score), nxt = lead(test_score), diff = test_score - lag(test_score)) |>
  ungroup()
```

| Stata `egen ..., by(g)` | R inside `group_by(g) \|> mutate()` |
|---|---|
| `mean(x)` | `mean(x, na.rm = TRUE)` |
| `sum(x)` / `total(x)` | `sum(x, na.rm = TRUE)` |
| `count(x)` | `sum(!is.na(x))` |
| `sd(x)`, `min(x)`, `max(x)` | `sd(x, na.rm = TRUE)`, `min(...)`, `max(...)` |
| `rank(x)` | `rank(x)` or `min_rank(x)` |
| `rowtotal(x1 x2 x3)` | `rowSums(pick(x1, x2, x3), na.rm = TRUE)` (missing counts as 0, like Stata) |
| `rowmean(x1 x2 x3)` | `rowMeans(pick(x1, x2, x3), na.rm = TRUE)` |
| `group(a b)` | `cur_group_id()` after `group_by(a, b)` |
| `tag(g)` | `row_number() == 1` inside `group_by(g)` |

## Merge and append

| Stata | R |
|---|---|
| `merge 1:1 key using f` (no `keep()`) | `full_join(df2, by = "key")` (keeps matched + both unmatched) |
| `merge ..., keep(3)` | `inner_join(df2, by = "key")` |
| `merge ..., keep(1 3)` | `left_join(df2, by = "key")` (typical m:1 / 1:m use) |
| `merge ..., keep(2 3)` | `right_join(df2, by = "key")` |
| (none) | `anti_join()` (rows without a match), `semi_join()` (rows with a match) |
| different key names | `left_join(states, by = c("stfips" = "state_fips"))` |
| `append using f2` | `bind_rows(df1, df2)` (fills missing columns with NA) |

```r
pre_count <- nrow(df)
df <- df |> left_join(states, by = "state_fips")
cat("Rows before:", pre_count, "after:", nrow(df), "\n")
stopifnot(nrow(df) == pre_count)        # catches duplicate keys in 'states'
# Stata's tab _merge: count unmatched
anti_join(df_original, states, by = "state_fips") |> nrow()
```

`left_join(..., relationship = "many-to-one")` makes dplyr stop on unexpected duplicate keys (like `merge m:1`).

## Reshape

```r
# reshape long income, i(id) j(year)
df_long <- df |> pivot_longer(cols = starts_with("income"), names_to = "year",
                              names_prefix = "income", names_transform = list(year = as.integer),
                              values_to = "income")
# reshape wide income, i(id) j(year)
df_wide <- df |> pivot_wider(id_cols = id, names_from = year, names_prefix = "income", values_from = income)
```

## Duplicates

| Stata | R |
|---|---|
| `duplicates report` | `df \|> count(across(everything())) \|> filter(n > 1)` |
| `duplicates tag key, gen(dup)` | `add_count(key, name = "dup") \|> mutate(dup = dup - 1)` |
| `duplicates drop` | `distinct()` |
| `duplicates drop key, force` | `distinct(key, .keep_all = TRUE)` |

## Strings (stringr; both 1-indexed)

| Stata | R |
|---|---|
| `strpos(s, "pat") > 0`, `regexm(s, "pat")` | `str_detect(s, "pat")` |
| `subinstr(s, "old", "new", 1)` | `str_replace(s, "old", "new")` |
| `subinstr(s, "old", "new", .)` | `str_replace_all(s, "old", "new")` |
| `substr(s, 1, 3)` | `str_sub(s, 1, 3)` |
| `regexs(1)` after `regexm` | `str_match(s, "(pat)")[, 2]` or `str_extract()` |
| `strlower`, `strupper`, `strproper` | `str_to_lower`, `str_to_upper`, `str_to_title` |
| `strtrim(s)` | `str_trim(s)` |
| `strlen(s)` | `str_length(s)` |
| `word(s, 1)` | `word(s, 1)` |
| `s1 + " " + s2` | `paste(s1, s2)` / `paste0(s1, " ", s2)` |
| `string(n)`, `real(s)` | `as.character(n)`, `as.numeric(s)` |

```r
# gen clean_name = strproper(strtrim(strlower(name)))
df <- df |> mutate(clean_name = name |> str_to_lower() |> str_trim() |> str_to_title())
```

## Dates (lubridate)

| Stata | R |
|---|---|
| `date("2024-03-15", "YMD")` | `ymd("2024-03-15")` |
| `date("March 15, 2024", "MDY")` | `mdy("March 15, 2024")` |
| `mdy(3, 15, 2024)` | `make_date(2024, 3, 15)` |
| `year()`, `month()`, `day()`, `quarter()` | same names |
| `dow(date)` (0 = Sunday) | `wday(date)` (1 = Sunday) |
| `mofd(date)` | `floor_date(date, "month")` |
| `date + 30` | `date + days(30)` |
| add one calendar month | `date %m+% months(1)` |
| `date2 - date1` | `as.numeric(date2 - date1)` |
| `format date %td` | not needed: R prints dates readably |

## Labels and factors (forcats)

| Stata | R |
|---|---|
| `label define lbl 1 "A" 2 "B"` + `label values var lbl` | `factor(var, levels = c(1, 2), labels = c("A", "B"))` |
| `encode strvar, gen(numvar)` | `as.numeric(factor(strvar))` |
| `decode numvar, gen(strvar)` | `as.character(numvar)` (if a factor) |
| `label list lbl` | `levels(var)` |
| remove labels | `as.numeric(as.character(var))` |
| `label variable var "text"` | no built-in; comments or `attr(df$var, "label")` (haven keeps them) |
| `ib2.region` | `relevel(factor(region), ref = "South")` |
| (frequency order, lump rare levels, reverse) | `fct_infreq()`, `fct_lump_n(x, n = 5)`, `fct_rev()` |

haven-imported labelled columns: `haven::as_factor(var)` turns Stata value labels into an R factor.

## Regression

```r
library(fixest)
fit <- feols(y ~ x1 + x2, data = df)                         # regress y x1 x2
fit <- feols(y ~ x1 + x2, data = df, vcov = "hetero")        # , robust (HC1)
fit <- feols(y ~ x1 + x2, data = df, vcov = ~state)          # , vce(cluster state)
fit <- feols(y ~ x1 + x2, data = df, vcov = ~state + year)   # two-way cluster
fit <- feols(y ~ x1 + x2 | state, data = df)                 # areg, absorb(state)
fit <- feols(y ~ x1 + x2 | state + year, data = df, vcov = ~state)   # reghdfe, absorb(state year) cluster(state)
fit <- feols(y ~ x1 + x2 | state^year, data = df)            # absorb(state#year)
```

| Stata | fixest | base R `lm()` |
|---|---|---|
| `_b[x1]` | `coef(fit)["x1"]` | `coef(fit)["x1"]` |
| `_se[x1]` | `se(fit)["x1"]` | `summary(fit)$coefficients["x1", "Std. Error"]` |
| `e(N)` | `nobs(fit)` | `nobs(fit)` |
| `e(r2)` | `r2(fit)` | `summary(fit)$r.squared` |
| `predict yhat, xb` | `predict(fit)` / `fitted(fit)` | `fitted(fit)` |
| `predict r, residuals` | `resid(fit)` | `resid(fit)` |
| `estimates store m1` | `m1 <- feols(...)` | |

Panel random effects and Hausman (`xtreg, re`; `hausman fe`):

```r
library(plm)
fe_fit <- plm(y ~ x1 + x2, data = df, index = c("entity", "year"), model = "within")
re_fit <- plm(y ~ x1 + x2, data = df, index = c("entity", "year"), model = "random")
phtest(fe_fit, re_fit)
```

IV (`ivregress 2sls y x_exog (x_endog = z1 z2)`; `ivreghdfe ..., absorb(state year) cluster(state)`):

```r
fit <- feols(y ~ x_exog | 0 | x_endog ~ z1 + z2, data = df)
fit <- feols(y ~ x_exog | state + year | x_endog ~ z1, data = df, vcov = ~state)
fitstat(fit, "ivf"); summary(fit, stage = 1)
```

Dynamic-panel GMM (`xtabond`): `plm::pgmm()`. LIML has no fixest equivalent.

GLMs:

```r
fit <- glm(y ~ x1 + x2, data = df, family = binomial(link = "logit")); exp(coef(fit))   # logit, or
fit <- glm(y ~ x1 + x2, data = df, family = binomial(link = "probit"))                  # probit
fit <- fepois(y ~ x1 + x2 | state + year, data = df)                                    # ppmlhdfe
fit <- MASS::glm.nb(y ~ x1 + x2, data = df)                                             # nbreg
fit <- feglm(y ~ x1 + x2 | state, data = df, family = binomial)                         # logit with FE
fit <- fenegbin(y ~ x1 + x2 | state, data = df)                                         # nbreg with FE
fit <- MASS::polr(factor(y, ordered = TRUE) ~ x1 + x2, data = df, Hess = TRUE)          # ologit
fit <- nnet::multinom(y ~ x1 + x2, data = df)                                           # mlogit
```

SUR (`sureg (eq1: y1 x1 x2) (eq2: y2 x3 x4)`): `systemfit::systemfit(list(eq1 = y1 ~ x1 + x2, eq2 = y2 ~ x3 + x4), method = "SUR", data = df)`; cross-equation test `car::linearHypothesis(fit, "eq1_x1 = eq2_x3")`. (plm has no SUR.)

### Formula syntax

| Feature | Stata | fixest | base R |
|---|---|---|---|
| no intercept | `nocons` | `y ~ x - 1` | `y ~ x - 1` |
| interaction | `c.x1#c.x2` | `x1:x2` | `x1:x2` |
| full cross | `c.x1##c.x2` | `x1*x2` | `x1*x2` |
| factor | `i.group` | `factor(group)` or `i(group)` | `factor(group)` |
| base level | `ib3.group` | `i(group, ref = 3)` | `relevel(factor(group), ref = "3")` |
| fixed effects | `absorb(fe)` | `\| fe` | dummies only |
| square | `c.x#c.x` | `I(x^2)` | `I(x^2)` |
| several outcomes | not in base | `c(y1, y2) ~ x` | no |
| stepwise sets | not native | `sw(x1, x2)`, `csw(...)` | no |

### Standard errors

| Stata | fixest |
|---|---|
| (default) | `vcov = "iid"` |
| `, robust` | `vcov = "hetero"` (HC1) |
| `, vce(hc2)` / `vce(hc3)` | `vcov = "hc2"` / `"hc3"` |
| `, vce(cluster cl)` | `vcov = ~cl` |
| two-way cluster | `vcov = ~cl1 + cl2` |
| Newey-West | `vcov = NW ~ unit + year` (or `panel.id = ~unit + year, vcov = "NW"`) |
| Driscoll-Kraay | `vcov = DK ~ unit + year` |

`summary(fit, vcov = "hetero")` switches SEs after estimation; `etable(fit, vcov = list("iid", "hetero"))` compares them. `xtreg, fe vce(cluster state)` and reghdfe two-way clustering match fixest's default small-sample corrections.

### Post-estimation

```r
library(car)                                            # test x1 x2 ; test x1 = x2
linearHypothesis(fit, c("x1 = 0", "x2 = 0")); linearHypothesis(fit, "x1 = x2")
library(marginaleffects)                                # lincom / nlcom
hypotheses(fit, "x1 + x2 = 0"); hypotheses(fit, "x1 = x2")

fit <- glm(y ~ x1 + x2 + x3, data = df, family = binomial)
avg_slopes(fit)                                         # margins, dydx(*)
avg_slopes(fit, variables = "x1")                       # margins, dydx(x1)
predictions(fit, newdata = datagrid(x1 = c(0, 1)))      # margins, at(x1=(0 1))
avg_slopes(fit, variables = "x1", by = "group")         # margins group, dydx(x1)
```

### Tables (`eststo` / `esttab`)

```r
m1 <- feols(y ~ x1, data = df); m2 <- feols(y ~ x1 + x2, data = df)
etable(m1, m2); etable(m1, m2, tex = TRUE); etable(m1, m2, dict = c(x1 = "Education"))
modelsummary::modelsummary(list(m1, m2), stars = c("*" = 0.1, "**" = 0.05, "***" = 0.01))   # esttab, star(* 0.10 ** 0.05 *** 0.01)
```

## Causal inference

| Method | Stata | R | Fidelity |
|---|---|---|---|
| TWFE DiD | `reghdfe y treated_post, absorb(unit year) cluster(unit)` | `feols(y ~ treated_post \| unit + year, vcov = ~unit)` | Very High |
| Sun-Abraham | `eventstudyinteract` | `feols(y ~ sunab(first_treat, year) \| unit + year)`; `summary(fit, agg = "ATT")`; `iplot(fit)` | Very High |
| Callaway-Sant'Anna | `csdid y, ivar(unit) time(year) gvar(first_treat) method(dripw)` | `did::att_gt(yname = "y", tname = "year", idname = "unit", gname = "first_treat", data = df, control_group = "nevertreated", est_method = "dr")`; `aggte(out, type = "simple")` / `"dynamic"`; `ggdid(out)` | Very High |
| Imputation DiD | `did2s` | `did2s::did2s()` | High |
| de Chaisemartin-D'Haultfoeuille | `did_multiplegt` | `DIDmultiplegt::did_multiplegt()` | High |
| Event study | `reghdfe y ib(-1).rel_year, absorb(unit year) cluster(unit)` | `feols(y ~ i(rel_year, ref = -1) \| unit + year, vcov = ~unit)`; `iplot(fit, ci_level = c(0.9, 0.95))` | Very High |
| RD | `rdrobust Y X, c(0)`; `rdplot`; `rdbwselect`; `fuzzy(T)` | `rdrobust(Y, X, c = 0)`; `rdplot(Y, X, c = 0)`; `rdbwselect(Y, X)`; `fuzzy = T` | Very High |
| Density test | `rddensity X` | `rddensity::rddensity(X)` | Very High |
| PS matching | `teffects psmatch (y) (treat x1 x2 x3)`, `psmatch2` | `MatchIt::matchit(treat ~ x1 + x2 + x3, data = df, method = "nearest")` | Very High |
| CEM | `cem x1 x2 x3, treatment(treat)` | `matchit(..., method = "cem")` | Very High |
| AIPW | `teffects aipw` | `AIPW` / `lmtp` packages | High |
| Synthetic control | `synth` | `augsynth::augsynth(y ~ treat, unit = unit, time = year, data = df)`; classic `Synth` | Very High |
| Binscatter | `binsreg y x, nbins(20) controls(x2 x3)` | `binsreg::binsreg(y, x, w = ~ x2 + x3, data = df, nbins = 20)` | Very High |
| IV + FE | `ivreghdfe` | `feols(y ~ x \| fe \| d ~ z)` | Very High |

After `matchit()`: check balance with `summary(m)` and `plot(m, type = "jitter")`, extract `match.data(m)`, then estimate `lm(y ~ treat, data = matched_df, weights = weights)` with cluster-robust SEs (pair membership as cluster) or the bootstrap. These SEs do not include the Abadie-Imbens adjustment that `teffects psmatch` uses, so numbers will differ from Stata; SEs ignoring the matching step are only valid in limited cases (Abadie & Spiess 2022).

## Surveys (`svyset` / `svy:`)

```r
library(survey)
design <- svydesign(ids = ~psu_id, strata = ~stratum_var, weights = ~finalwgt, data = df, nest = TRUE)
```

| Stata | R |
|---|---|
| `svyset psu_id [pw=finalwgt], strata(stratum_var)` | `svydesign(...)` above |
| `svy: mean income` | `svymean(~income, design, na.rm = TRUE)` |
| `svy: total population` | `svytotal(~population, design)` |
| `svy: proportion employed` | `svymean(~factor(employed), design)` |
| `svy: regress y x1 x2` | `svyglm(y ~ x1 + x2, design)` |
| `svy: logit y x1 x2` | `svyglm(y ~ x1 + x2, design, family = quasibinomial())` |
| `svy, over(gender): mean income` | `svyby(~income, ~gender, design, svymean)` |
| `svy, subpop(female): mean income` | `svymean(~income, subset(design, female == 1))` |

R also offers `svyolr`, `svycoxph`, calibration (`calibrate`, `rake`, `postStratify`) and replicate weights (`svrepdesign`). Set `options(survey.lonely.psu = "adjust")` to mirror Stata's `singleunit(centered)`.
