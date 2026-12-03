# Design objects and replicate weights (survey 4.5)

## svydesign() patterns

```r
library(survey)
des <- svydesign(ids = ~1, weights = ~weight, data = df)                       # weights only
des <- svydesign(ids = ~1, strata = ~region, weights = ~weight, data = df)     # stratified
des <- svydesign(ids = ~school_id, weights = ~weight, data = df)               # clustered
des <- svydesign(ids = ~psu_id, strata = ~stratum, weights = ~weight,
                 data = df, nest = TRUE)                                        # stratified + clustered
```

| Parameter | Meaning | Default |
|---|---|---|
| `ids` | PSU/cluster formula; `~1` for no clustering | required |
| `strata` | stratum formula | `NULL` |
| `weights` | weight formula | `NULL` |
| `fpc` | finite population correction: population size or sampling fraction column | `NULL` |
| `data` | data frame | required |
| `nest` | `TRUE` if PSU IDs are only unique within strata | `FALSE` |

**nest = TRUE**: in masked federal designs PSU "1" in stratum A is a different unit from PSU "1" in stratum B. If PSU IDs are unique across the whole file, the default `FALSE` is right.

**FPC** (only when over about 5–10% of the population was sampled):

```r
svydesign(ids = ~psu_id, strata = ~stratum, weights = ~weight, fpc = ~pop_size, data = df, nest = TRUE)       # population size
svydesign(ids = ~psu_id, strata = ~stratum, weights = ~weight, fpc = ~samp_fraction, data = df, nest = TRUE)  # fraction 0-1
```

Check the version and design: `packageVersion("survey")`, `degf(des)`.

## Federal survey quick reference (confirm against current documentation)

| Survey | Strata | PSU | Weight(s) | Variance | nest |
|---|---|---|---|---|---|
| NHANES | `sdmvstra` | `sdmvpsu` | `wtmec2yr`, `wtint2yr`, subsample weights | Taylor | TRUE |
| ACS PUMS | none | none | `pwgtp` / `wgtp` | replicate, `type = "ACS"`, 80 reps | n/a |
| CPS ASEC | none | none | `marsupwt` | SDR, 160 reps (`repwtp`) | n/a |
| MEPS | `varstr` | `varpsu` | `perwt__f` (year-specific, e.g. `perwt21f`) | Taylor | TRUE |
| ECLS-K:2011 | survey-specific | survey-specific | round-specific | Taylor or JKn | TRUE |
| BRFSS | `_ststr` | `_psu` | `_llcpwt` | Taylor | TRUE |
| NHIS (2019+) | `pstrat` | `ppsu` | `wtfa_a` (adult), `wtfa_c` (child) | Taylor | TRUE |

NHIS history: 2016–2018 `pstrat`/`ppsu` with `wtfa_sa`; 2006–2015 `strat_p`/`psu_p`/`wtfa_sa`.

NHANES weight by population: interview → `wtint2yr`; exam → `wtmec2yr`; fasting subsample → `wtsaf2yr`; dietary day 1 → `wtdrd1`.

```r
# NHANES
des <- svydesign(ids = ~sdmvpsu, strata = ~sdmvstra, weights = ~wtmec2yr, data = nhanes_data, nest = TRUE)
# MEPS
des <- svydesign(ids = ~varpsu, strata = ~varstr, weights = ~perwt21f, data = meps_data, nest = TRUE)
```

### Combining cycles

```r
# INTENT: combine two NHANES 2-year cycles for a larger subgroup sample
# REASONING: NHANES guidelines: divide 2-year weights by the number of cycles
# ASSUMES: both cycles share the same design structure
combined <- rbind(cycle1, cycle2)
combined$wt_4yr <- combined$wtmec2yr / 2
des <- svydesign(ids = ~sdmvpsu, strata = ~sdmvstra, weights = ~wt_4yr, data = combined, nest = TRUE)
```

## Taylor vs replicate weights

| Approach | How | When |
|---|---|---|
| Taylor linearization | formula using strata and PSU | default; needs design variables |
| Replicate weights | re-estimate with perturbed weights; variance = spread across replicates | producer supplies them; medians/quantiles; complex derived statistics; matching published figures |

Estimation calls are identical for both: the design object decides the variance method.

## svrepdesign()

```r
des <- svrepdesign(weights = ~main_weight, repweights = "prefix[0-9]+", type = "BRR", data = df)
des <- svrepdesign(weights = ~finalwgt, repweights = paste0("brr_wt", 1:64), type = "BRR", data = df)  # explicit names
```

| Parameter | Meaning |
|---|---|
| `weights` | main analysis weight |
| `repweights` | regex for replicate columns, or a matrix/data frame |
| `type` | `"BRR"`, `"Fay"`, `"JK1"`, `"JKn"`, `"bootstrap"`, `"ACS"`, `"successive-difference"`, `"JK2"`, `"other"` |
| `rho` | Fay coefficient for `type = "Fay"` (often 0.3–0.5) |
| `mse` | `TRUE`: variance around the full-sample estimate (default `TRUE` for ACS) |
| `combined.weights` | `TRUE` (default) if replicate weights already include the base weight |

### By type

- **BRR** (balanced repeated replication: splits each stratum's 2 PSUs into half-samples): `type = "BRR"`. Needs 2 PSUs per stratum; `as.svrepdesign(type = "BRR")` splits even counts into pairs but stops on odd counts and single-PSU strata (use JKn or bootstrap instead).
- **Fay's BRR**: perturbs weights by rho instead of deleting half-samples; steadier for small domains. `type = "Fay", rho = 0.5`. NHANES III uses rho = 0.3; ECLS-K varies by round.
- **JK1** (delete-one jackknife, unstratified): `type = "JK1"`; pass `scale = (n - 1)/n` (n = number of PSUs), otherwise R warns and uses the number of replicates.
- **JKn** (stratified jackknife, common in federal surveys): `type = "JKn", scale = 1, rscales = jk_rscales` with per-replicate (n_h − 1)/n_h from the documentation. Without them: "Must provide rscales for combined JKn weights".
- **Bootstrap**: `type = "bootstrap"`. 50–200 replicates are adequate for SEs; 500+ for good CI coverage.
- **ACS PUMS (successive difference replication)**: always `type = "ACS"` (sets `mse = TRUE` and the right scale). Persons: `pwgtp` + `pwgtp1`–`pwgtp80`; households: `wgtp` + `wgtp1`–`wgtp80`. No strata or PSU needed.
- **CPS ASEC**: SDR, not BRR/Fay:

```r
des <- svrepdesign(weights = ~marsupwt, repweights = "repwtp[1-9]+",
                   type = "successive-difference", combined.weights = TRUE, mse = TRUE, data = asec)
# scale 4/160 applied automatically
```

Other surveys: SIPP uses BRR (`repwgt`, main `wpfinwgt`, panel-specific); ECLS-K:2011 uses JKn (round-specific).

### Converting a Taylor design

```r
des_jkn  <- as.svrepdesign(des_taylor, type = "JKn")
des_boot <- as.svrepdesign(des_taylor, type = "bootstrap", replicates = 200)
des_brr  <- as.svrepdesign(des_taylor, type = "BRR")   # 2 PSUs per stratum (even counts split)
```

Useful for quantiles and medians, or to share replicate weights. `as.svrepdesign()` applies the `survey.lonely.psu` option.

### ACS example

```r
library(survey)
acs <- read.csv("acs_pums_2022.csv")
# INTENT: ACS PUMS with successive difference replication
# REASONING: public file has no design variables; replicate weights carry the design
# ASSUMES: person-level analysis; 80 replicate columns
des <- svrepdesign(weights = ~pwgtp, repweights = "pwgtp[0-9]+", type = "ACS", data = acs)
svymean(~pincp, design = des, na.rm = TRUE)
svyby(~pincp, ~sex, design = des, svymean, na.rm = TRUE)
```

## Lonely PSUs

Error: `Stratum (...) has only one PSU at stage 1`. Set before building the design:

```r
options(survey.lonely.psu = "adjust")     # centre at grand mean (safest general choice)
# "remove": stratum adds zero variance (not conservative); "certainty": zero variance, only for true certainty selections
# "average": average of other strata's contributions
```

Prevent: avoid very rare domains, use producer replicate weights, collapse strata with few PSUs. Document the choice.

## Calibration

| Function | Use |
|---|---|
| `postStratify()` | match marginal totals of one variable |
| `rake()` | match marginal totals of several variables (iterative) |
| `calibrate()` | general calibration with categorical or continuous variables |

```r
pop_totals <- data.frame(gender = c("Male", "Female"), Freq = c(160e6, 165e6))
des_cal <- postStratify(des, ~gender, pop_totals)
des_raked <- rake(des, list(~gender, ~age_group), list(gender_pop, age_pop))
des_greg <- calibrate(des, formula = ~age_group, population = pop_totals_vector)
```

Public-use weights are usually already calibrated. Only calibrate raw base weights, for a specific target population, or when the documentation says so. Calibration variables must not contain NAs.

## R survey vs Python svy

| Feature | R survey | Python svy |
|---|---|---|
| Design object | `svydesign()` | `svy.Design()` + `svy.Sample()` |
| Variables | formula `~var` | string `"var"` |
| Categorical in regression | `factor(var)` | `svy.Cat("var")` |
| Domains | `svyby(~v, ~g, des, svymean)` | `sample.estimation.mean("v", by="g")` |
| Subsetting | `subset(des, cond)` | `where=pl.col(...)` |
| Quasi-families | `quasibinomial()`, `quasipoisson()` | handled by `family="binomial"` |
| Ordinal / Cox | `svyolr()`, `svycoxph()` | not available |
| Lonely PSU | `options(survey.lonely.psu = ...)` | `sample.singleton.*()` |
| Data | data.frame | polars DataFrame |
| Replicate weights | `svrepdesign()` | `svy.RepWeights()` + `create_*_wgts()` |
