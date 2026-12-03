# Paradigm differences, workflow, graphs, spatial and ML

## One dataset vs many objects

```stata
use "schools.dta", clear
keep if enrollment > 500
gen log_enroll = log(enrollment)
regress test_score log_enroll poverty_rate
```

```r
schools <- haven::read_dta("schools.dta")
districts <- haven::read_dta("districts.dta")
big <- schools |> filter(enrollment > 500) |> mutate(log_enroll = log(enrollment))
merged <- schools |> left_join(districts, by = "district_id")   # 'schools' itself is unchanged
fit <- feols(test_score ~ log_enroll + poverty_rate, data = big)
```

| Stata mental model | R mental model |
|---|---|
| "the dataset" (one, implicit) | "this data frame" (one of many, named) |
| commands modify in place | operations return new objects; reassign to keep (`df <- df \|> ...`) |
| `merge`/`append` build up the dataset | data frames coexist; join when needed |
| `preserve` / `restore` | assign the subset to a new name |
| variable = bare name | column = bare name inside dplyr verbs |

## Missing values

Stata has `.` and `.a`–`.z`; missing sorts above every number, so `. > 100` is true. R has one NA concept (typed `NA_real_`, `NA_character_`, ...); `NA > 100` and `NA == NA` are `NA`; test with `is.na()`. Store reasons for missingness (Stata's `.a`–`.z`) in a separate column.

| Stata | R |
|---|---|
| `missing(var)` / `!missing(var)` | `is.na(var)` / `!is.na(var)` |
| `var == .` | `is.na(var)` (never `== NA`) |
| `replace var = 0 if missing(var)` | `mutate(var = replace_na(var, 0))` or `coalesce(var, 0)` |
| `drop if missing(var)` | `filter(!is.na(var))` or `drop_na(var)` |
| `count if income > 50000` (includes missing!) | `sum(income > 50000, na.rm = TRUE)` (excludes NA) |
| `mean income` (ignores missing) | `mean(income, na.rm = TRUE)` |

## Value labels vs factors

```r
df <- df |> mutate(race = factor(race, levels = c(1, 2, 3, 4),
                                 labels = c("White", "Black", "Hispanic", "Asian")))
table(df$race)
lm(y ~ race, data = df)    # dummies created automatically, reference = first level
```

Factors carry their levels with the data: plots follow level order, regressions use the first level as reference, and labels cannot drift out of sync with values.

## Macros vs variables

```stata
local controls "education experience age"
regress wage `controls', robust
foreach outcome of local outcomes {
    regress `outcome' poverty_rate, robust
}
```

```r
controls <- c("education", "experience", "age")
f <- as.formula(paste("wage ~", paste(controls, collapse = " + ")))
feols(f, data = df, vcov = "hetero")

outcomes <- c("math", "reading", "science")
models <- list()
for (outcome in outcomes) {
  models[[outcome]] <- feols(as.formula(paste(outcome, "~ poverty_rate")), data = df, vcov = "hetero")
}
etable(models)
```

| Stata | R |
|---|---|
| text substitution at parse time | values bound at run time |
| `` `localname' `` | `localname` |
| `$globalname` | `globalname` (`$` in R extracts a column) |
| `local x "a b c"` (a string) | `x <- c("a", "b", "c")` (a vector) |

## Stored results

| Stata | R |
|---|---|
| one active estimate (`e()`) | many model objects at once |
| `_b[var]`, `_se[var]` | `coef(fit)["var"]`, `se(fit)["var"]` (fixest) |
| `e(r2)`, `e(N)` | `r2(fit)` (fixest) / `summary(fit)$r.squared`; `nobs(fit)` |
| `estimates store m1`; `esttab m1 m2` | `m1 <- feols(...)`; `etable(m1, m2)` |

## Panel operators

`xtset` has no R equivalent: sort and group each time.

| Stata | R (inside `arrange(id, t) \|> group_by(id) \|> mutate(...)`, then `ungroup()`) |
|---|---|
| `L.var` | `lag(var)` |
| `F.var` | `lead(var)` |
| `D.var` | `var - lag(var)` |

`lag()` assumes consecutive rows are consecutive periods; with gaps in the panel, Stata's `L.` gives missing but `lag()` takes the previous row. Fill gaps first (`tidyr::complete(id, t = full_seq(t, 1))`) if periods can be missing.

## Program flow and environment

| Stata | R |
|---|---|
| `foreach var of varlist x*` | `for (var in names(df)[startsWith(names(df), "x")])` |
| `forvalues i = 1/10` | `for (i in 1:10)` |
| `capture command` | `tryCatch(expr, error = function(e) ...)` |
| `quietly regress y x` | R is quiet; `summary(fit)` to print |
| `display "text"` | `cat("text\n")` (`print()` adds quotes/row numbers) |
| `assert expr` | `stopifnot(expr)` |
| `set seed 42` | `set.seed(42)` |
| `ssc install pkg` | `install.packages("pkg")` once; `library(pkg)` per script |
| `which reghdfe`, `ado describe` | `packageVersion("fixest")`, `installed.packages()` |
| `clear all`, `set more off` | start a fresh session; not needed |
| `log using file` | notebook output (Colab/Quarto/R Markdown) or `sink("log.txt")` |
| `do "other.do"` | `source("other.R")` |
| `master.do` calling `01_clean.do`, ... | numbered R scripts or one notebook with sections |
| browse data | `head(df, 20)`, `View(df)` in RStudio, `glimpse(df)` |

A do-file maps naturally to an R script: top to bottom, start clean, comment generously, end with checks (`stopifnot(nrow(df) > 0)`). The native pipe chains steps:

```r
result <- df |> filter(year == 2020) |> group_by(state) |>
  summarise(mean_income = mean(income, na.rm = TRUE)) |> arrange(desc(mean_income))
```

## Graphs: Stata graph commands → ggplot2

| Stata | ggplot2 |
|---|---|
| `twoway scatter y x` | `ggplot(df, aes(x, y)) + geom_point()` |
| `twoway line y x` | `geom_line()` |
| `twoway connected y x` | `geom_line() + geom_point()` |
| `twoway (scatter y x) (lfit y x)` | `geom_point() + geom_smooth(method = "lm")` |
| `graph bar (mean) y, over(g)` | pre-aggregate + `geom_col()`, or `stat_summary(fun = mean, geom = "bar")` |
| `graph bar (count), over(g)` | `geom_bar()` |
| `graph hbar` | `geom_col() + coord_flip()` |
| `graph box y, over(g)` | `geom_boxplot()` |
| `histogram y` | `geom_histogram()` |
| `histogram y, kdensity` | `geom_histogram(aes(y = after_stat(density))) + geom_density()` |
| `kdensity y` | `geom_density()` |
| `title()`, `xtitle()`, `note()` | `labs(title = , x = , caption = )` |
| `scheme(s2mono)` / `scheme(s1color)` | `theme_bw()` / `theme_minimal()` |
| `by(var)` / `by(var1 var2)` | `facet_wrap(~var)` / `facet_grid(var1 ~ var2)` |
| `graph export "f.png"` | `ggsave("f.png", dpi = 300)` |
| `xsize(10) ysize(6)` | `ggsave(width = 10, height = 6)` |
| `graph combine g1 g2, cols(2)` | `library(patchwork); p1 \| p2` (stacked: `p1 / p2`) |
| `coefplot, keep(*.rel_time) vertical` | `fixest::iplot(fit)` / `coefplot(fit)` |

```r
ggplot(df, aes(x = weight, y = mpg, color = factor(cyl))) + geom_point() +
  labs(title = "Fuel Efficiency")                       # scatter ..., by group as colours
ggplot(df, aes(x = weight, y = mpg)) + geom_point() + facet_wrap(~cyl)   # by(cyl)
plotly::ggplotly(p)                                     # interactive version (no Stata equivalent)
```

Graph traps: ggplot2 orders categories by factor level (use `fct_reorder()` / `fct_infreq()`); several y-variables need long format with a group variable mapped to colour; `geom_bar()` counts, so use `geom_col()` for means.

## Spatial (sf / terra / spdep)

| Stata | R |
|---|---|
| `shp2dta using shapefile` | `sf::st_read("shapefile.shp")` |
| `spmap var using coords.dta` | `ggplot() + geom_sf(aes(fill = var))` |
| `spmatrix create contiguity W` | `spdep::poly2nb(gdf)` |
| `spregress y x, gs2sls dvarlag(W)` | `spatialreg::lagsarlm(y ~ x, data, W)` |
| none | `st_join()`, `st_buffer()`, `st_intersection()`, `leaflet` maps |

## Machine learning (tidymodels)

| Stata | R |
|---|---|
| `lasso linear y x1-x20` | `linear_reg(penalty = tune(), mixture = 1) \|> set_engine("glmnet")` |
| `rf` (via H2O) | `rand_forest() \|> set_engine("ranger")` |
| none | `recipe() \|> step_normalize() \|> step_dummy()`; `tune_grid()` |
| `pca x1 x2 x3` | `prcomp(X, scale. = TRUE)` |
| `cluster kmeans` | `kmeans(X, centers = k)` |

```r
library(tidymodels)
rec <- recipe(y ~ ., data = train) |> step_normalize(all_numeric_predictors()) |> step_dummy(all_nominal_predictors())
spec <- rand_forest(trees = 500) |> set_engine("ranger") |> set_mode("regression")
fit <- workflow() |> add_recipe(rec) |> add_model(spec) |> fit(data = train)
```

For heavy ML interpretation or fairness work, Python's ecosystem (scikit-learn, SHAP, fairlearn) is deeper; R has iml, DALEX, kernelshap and fairmodels.

## Learning resources (for the student to look up)

- Nick Huntington-Klein, *The Effect: An Introduction to Research Design and Causality* (free online; code in R, Stata and Python for each method).
- Scott Cunningham, *Causal Inference: The Mixtape* (R and Stata code).
- Hadley Wickham, Mine Çetinkaya-Rundel and Garrett Grolemund, *R for Data Science* (2nd edition, free online).
- Arthur Turrell, *Coding for Economists*, chapter "Coming from Stata".
- Package documentation: fixest (Laurent Bergé), marginaleffects (Vincent Arel-Bundock), survey (Thomas Lumley), rdrobust (rdpackages project).
