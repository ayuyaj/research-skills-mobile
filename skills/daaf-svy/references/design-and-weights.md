# svy design and weights (svy 0.19.0)

Items marked **[unverified]** were not checked against the installed library by the original authors: inspect the signature in the notebook (`help(...)` or `inspect.signature(...)`) before relying on them.

## Two objects

1. `svy.Design`: describes how units were sampled.
2. `svy.Sample`: binds a polars DataFrame to a design. `svy.Sample(data, design=None, *, catalog=None, questionnaire=None)`; `design` is optional (a design-less Sample is only useful for writing files).

| Approach | When | What you need |
|---|---|---|
| Taylor linearization | Default, most common | Stratum, PSU and weight columns |
| Replicate weights | Producer supplies them, or medians/complex statistics | Replicate weight columns + main weight, or created from the design |

Taylor variance is deterministic in 0.19.0 (same result every run, no seed needed).

## Design patterns

```python
import svy

svy.Design(wgt="weight")                                  # unequal weights only (no strata, no clusters)
svy.Design(stratum="region", wgt="weight")                # stratified
svy.Design(psu="school_id", wgt="weight")                 # clustered
svy.Design(stratum="sdmvstra", psu="sdmvpsu", wgt="wtmec2yr")           # stratified clustered (most federal surveys)
svy.Design(stratum="stratum", psu="psu", ssu="ssu", wgt="weight")       # two-stage clusters
svy.Design(stratum=("region_id", "urban_rural"), psu="psu_id", wgt="final_weight")  # nested strata
```

Signature: `svy.Design(row_index=None, stratum=None, wgt=None, prob=None, hit=None, mos=None, psu=None, ssu=None, pop_size=None, wr=False, rep_wgts=None)`

| Parameter | Meaning |
|---|---|
| `wgt` | Weight column (effectively required) |
| `stratum` | Stratum column, or a tuple for nested strata |
| `psu` / `ssu` | First- / second-stage cluster column |
| `pop_size` | Finite population correction: a column name or `svy.PopSize(psu, ssu=None)` |
| `prob` | Selection-probability column (alternative to a weight) |
| `rep_wgts` | A `svy.RepWeights` object for existing replicate weights |
| `hit`, `mos` | PPS / multi-phase designs **[unverified]** |
| `wr` | With-replacement flag; does **not** change Taylor variance in 0.19.0. For with-replacement variance, simply omit `pop_size=` |

There is **no `fpc=` parameter**; it raises `TypeError`. This is the most common error when porting older code.

## Finite population correction (FPC)

Reduces the variance when a large share of the population was sampled. Without it, SEs are conservative (too large).

```python
svy.Design(stratum="stratum", psu="psu", wgt="weight", pop_size="fpc_pop")   # column of population sizes
svy.Design(stratum="stratum", psu="psu", ssu="ssu", wgt="weight",
           pop_size=svy.PopSize(psu="N_psu", ssu="N_ssu"))                   # two-stage [unverified]
```

Apply when: sampling fraction over about 5% within strata; certainty strata (all units taken); small populations (e.g. all schools in a small state). Skip when: large national surveys sampling far under 1% (NHANES, CPS); population size unknown; a conservative SE is acceptable.

## Existing replicate weights **[unverified path]**

```python
rep_wgts = svy.RepWeights(prefix="pwgtp", n_reps=80, method="SDR")   # matches pwgtp1..pwgtp80
design = svy.Design(wgt="pwgtp", rep_wgts=rep_wgts)
sample = svy.Sample(data, design=design)
```

The library displays the object as `RepWeights(method=Bootstrap, prefix='weight', n_reps=20, df=19.0)`. Check by introspection whether `method` takes a string or an enum (older docs: `svy.EstimationMethod` with `TAYLOR`, `BRR`, `BOOTSTRAP`, `JACKKNIFE`, `SDR`) and the name of the Fay-BRR coefficient argument.

| Scenario | Method |
|---|---|
| Replicate weights provided | Use them |
| Only strata and PSU available | Taylor |
| Medians or other non-smooth statistics | Prefer replicates |
| Complex derived statistics | Prefer replicates |
| Must match published estimates | Use the publisher's method |
| No design information at all | Design-based inference is not possible; reconsider |

## Creating replicate weights from a design

```python
bs = sample.weighting.create_bs_wgts(n_reps=200, rstate=42)   # returns a NEW Sample
print(bs.rep_wgts)        # RepWeights(method=Bootstrap, prefix='weight', n_reps=200, ...)
res = bs.estimation.mean("income", method="replication").to_polars()
```

- Signature: `create_bs_wgts(n_reps=500, *, rep_prefix=None, drop_nulls=False, rstate=None)`. New columns `weight1..weightN` (prefix = base weight name unless `rep_prefix=`), plus `svy_row_index`.
- Same `rstate` gives identical results.
- Other creators: `create_jk_wgts(...)` (jackknife; `paired=` for JK2 **[unverified]**), `create_brr_wgts(...)`, `create_sdr_wgts(...)`, `create_variance_strata(...)` **[signatures unverified]**.
- Handle singleton PSUs **before** creating replicates; the creators do not stop on them.

## Weight types

| Weight | Purpose | Use |
|---|---|---|
| Base weight | 1 / selection probability | Rarely directly |
| Nonresponse-adjusted | Corrects for people who did not respond | When it is the final step |
| Post-stratified / calibrated | Matches known population totals | Usually the "final" weight |
| Replicate | Perturbed copies for variance | With the main weight |
| Subsample | For a subset with extra measures | When using variables only that subset has |

Choosing: (1) which respondents have data for all your variables; (2) use the weight built for that subset; (3) check the survey documentation.
NHANES example: interview only → `wtint2yr`; exam → `wtmec2yr`; fasting subsample → `wtsaf2yr`; diet recall day 1 → `wtdrd1`.

## Calibration and adjustment **[signatures unverified]**

Namespace `sample.weighting`: `adjust`, `calibrate`, `poststratify`, `rake`, `normalize`, `trim`, plus the replicate creators.

```python
sample = sample.weighting.poststratify(controls={"18-34": 50_000_000, "35-64": 60_000_000, "65+": 40_000_000}, by="age_group")
sample = sample.weighting.rake(controls={
    "gender": {"Male": 160_000_000, "Female": 165_000_000},
    "age_group": {"18-34": 50_000_000, "35-64": 60_000_000, "65+": 40_000_000}})
sample = sample.weighting.calibrate(controls={svy.Cat("gender"): {"Male": 160_000_000, "Female": 165_000_000}})  # GREG
```

`trim(...)` caps extreme weights; `normalize(...)` rescales them. Public-use files are usually already calibrated, so students rarely need this.

## Singleton PSUs

A stratum with one PSU makes the within-stratum variance undefined; estimation raises `SingletonError`. Causes: tiny domains, subsetting, certainty selections.

`sample.singleton` has properties `exists`, `count`, `last_result`; methods `detected()`, `show()`, `keys()`, `summary()`, `raise_error()`; handlers returning a Sample: `certainty()`, `skip()`, `combine(mapping)`, `collapse(using=..., within=...)`, `pool()`, `scale()`, `center()`; and `sample.singleton.handle("center")`.

Compared with R's survey package (as tested by the original authors): `center()` = R `"adjust"`; `pool()` with one singleton stratum = R `"remove"`; `certainty()` does **not** match R `"certainty"`; `scale()` did not match R `"average"`. Safest: `center()` or pooling neighbouring strata. Always report the choice. Prevent by avoiding very small domains and by using producer replicate weights when available.

## Reading and writing files (svy.io)

```python
data = svy.io.read_stata("file.dta")      # -> polars DataFrame (not a tuple)
data = svy.io.read_sas("file.sas7bdat")   # also .xpt
data = svy.io.read_spss("file.sav")       # also .zsav, .por
svy.io.write_stata(svy.Sample(data), "out.dta")   # writers take a Sample, not a DataFrame
```

Also: `read_*_with_labels` (keeps value and variable labels), `create_from_dta/stata/sas/sav/spss/csv/parquet` (file → Sample in one step), `read_csv`, `read_parquet`, `write_csv`, `write_parquet`.

From pandas: `pl.from_pandas(pd_df)`. Column types: weight numeric; strata and PSU string or integer; analysis variables numeric (or string for proportions and grouping). Do data preparation in polars before building the Sample; `sample.data` returns the DataFrame.

## Federal survey quick reference (confirm against current documentation)

| Survey | Strata | PSU | Weight(s) | Variance | Notes |
|---|---|---|---|---|---|
| NHANES | `sdmvstra` | `sdmvpsu` | `wtmec2yr`, `wtint2yr`, subsample weights | Taylor | Masked pseudo-strata/PSUs |
| ACS PUMS | none | none | `pwgtp` (person), `wgtp` (household) | SDR, 80 reps (`pwgtp1`–`pwgtp80`) | No design variables in public file |
| CPS ASEC | `gestfips` + `gtco` (approx.) | implicit | `marsupwt` | Replicate, 160 reps | Replicates preferred |
| MEPS | `varstr` | `varpsu` | `perwt__f`, `famwt__f` | Taylor | Weight suffix = year (e.g. `perwt21f`) |
| ECLS-K:2011 | survey-specific | survey-specific | round-specific | Taylor or JKn | NCES provides jackknife weights |
| BRFSS | `_ststr` | `_psu` | `_llcpwt` | Taylor | Landline + cell since 2011 |
| NHIS | `strat_p` | `psu_p` | `wtfa_sa` | Taylor | Redesigned 2019 |
| NSDUH | provided | provided | `analwt_c` | Taylor | Varies by file version |

```python
# NHANES exam data
design = svy.Design(stratum="sdmvstra", psu="sdmvpsu", wgt="wtmec2yr")

# ACS PUMS persons (confirm the RepWeights method specifier first)
design = svy.Design(wgt="pwgtp", rep_wgts=svy.RepWeights(prefix="pwgtp", n_reps=80, method="SDR"))

# MEPS full-year file
data = svy.io.read_sas("h233.sas7bdat")
design = svy.Design(stratum="varstr", psu="varpsu", wgt="perwt21f")
```

## Combining survey cycles

```python
combined = pl.concat([cycle1, cycle2])
combined = combined.with_columns((pl.col("wtmec2yr") / 2).alias("wtmec4yr"))   # divide by number of cycles
design = svy.Design(stratum="sdmvstra", psu="sdmvpsu", wgt="wtmec4yr")
```

Only combine cycles with the same design; follow the survey's own guidelines (NHANES publishes analytic tutorials); watch for redesign years; ACS 1-year and 5-year estimates need separate methods.

## Coming from samplics

samplics is archived; svy replaces it. Old: `TaylorEstimator("mean").estimate(y=..., samp_weight=..., stratum=..., psu=...)` with numpy arrays on every call. New: build `Design` + `Sample` once, then `sample.estimation.mean("income")`. `ReplicateEstimator` → same estimation API with a replicate design; `SurveyGLM` → `sample.glm.fit(...)`; `Tabulation` → `sample.categorical.tabulate(...)` or `prop(var, by=...)`. Migration needs rewriting, not find-and-replace.
