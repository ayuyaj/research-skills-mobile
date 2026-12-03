# fixest syntax, fixed effects and standard errors (fixest 0.14.0)

## Practice data

| Dataset | Description | Key columns |
|---|---|---|
| `trade` | bilateral trade (gravity model) | `Euros`, `dist_km`, `Origin`, `Destination`, `Year` |
| `base_did` | simulated DiD | `y`, `x1`, `id`, `period`, `post`, `treat` |
| `base_stagg` | staggered treatment timing | `y`, `x1`, `id`, `year`, `year_treated`, `time_to_treatment` |

```r
library(fixest)
data(trade, package = "fixest")
fit <- feols(log(Euros) ~ log(dist_km), data = trade)                              # no FE
fit <- feols(log(Euros) ~ log(dist_km) | Origin, data = trade)                     # one-way FE
fit <- feols(log(Euros) ~ log(dist_km) | Origin + Destination, data = trade)       # two-way FE
summary(fit)
```

`summary()` shows: estimation method, dependent variable, observations (after singleton removal), FE names and number of levels, SE type, the coefficient table (estimate, SE, t, p), R², within R², adjusted R², RMSE.

## Formula: `depvar ~ exogenous | fixed_effects | endogenous ~ instruments`

```r
y ~ x1 + x2
y ~ x1 * x2                 # x1 + x2 + x1:x2
y ~ x1:x2                   # interaction only
y ~ i(state, ref = "CA")    # categorical with reference level
y ~ log(x1) + I(x2^2)       # transformations
y ~ x1 | entity + year + industry
y ~ x1 | entity^year        # interacted FE
y ~ x_exog | fe | x_endog ~ z1 + z2
y ~ x_exog | 0 | x_endog ~ z1           # IV without FE
y ~ i(group, x1, ref = "control")       # numeric x categorical
```

| Operator | Where | Meaning |
|---|---|---|
| `+` | after `~` / after `\|` | add regressor / add FE dimension |
| `*`, `:` | after `~` | full interaction / interaction only |
| `\|` | separator | regressors \| FE \| IV |
| `^` | after `\|` | interact FE dimensions |
| `[var]` | after FE name | varying slopes |
| `i()` | regressors | categorical / interaction with reference |
| `sunab()` | regressors | Sun-Abraham DiD |
| `sw()`, `sw0()`, `csw()`, `csw0()` | regressors | stepwise / cumulative stepwise (0 = start with intercept only) |
| `c()` | left side | several outcomes |

Factors work directly (`factor(group)`); use `i()` to pick the reference. Column names must be valid R names (no spaces or special characters other than `.` and `_`).

## Multi-estimation

```r
data(base_did, package = "fixest")
fits <- feols(y ~ csw(x1, x2) | id, data = base_did)   # y~x1 ; y~x1+x2
fits <- feols(y ~ csw0(x1, x2) | id, data = base_did)  # y~1 ; y~x1 ; y~x1+x2
fits <- feols(y ~ sw(x1, x2) | id, data = base_did)    # y~x1 ; y~x2
fits <- feols(c(y, x1) ~ treat | id + period, data = base_did)   # two outcomes
etable(fits)          # pass the fixest_multi object directly, not list(fits)
fits[[1]]; summary(fits[[2]])
```

## Data and panels

fixest takes a data.frame or tibble (e.g. from `read.csv()`). No panel declaration is needed: unit and time go in the FE slot. For Newey-West or Driscoll-Kraay, set `panel.id = ~entity + year`, use `panel(df, ~entity + year)`, or `setFixest_estimation(panel.id = ~entity + year)`.

## Fixed effects

Multi-way FE are absorbed by alternating projections (Frisch-Waugh-Lovell; no dummy matrices).

| Parameter | Default | Purpose |
|---|---|---|
| `fixef.tol` | `1e-06` | demeaning convergence tolerance |
| `nthreads` | auto | threads (`setFixest_nthreads(4)`) |
| `fixef.rm` | `"perfect_fit"` | remove singletons / perfect-fit groups; also `"singletons"`, `"infinite_coef"`, `"none"` |
| `lean` | `FALSE` | store less data |

| Specification | Controls for | Use when |
|---|---|---|
| `entity + year` | fixed unit traits + common time shocks | standard panel |
| `entity^year` | one intercept per unit-year | robustness; very flexible (watch degrees of freedom) |
| `entity + year + industry` | three additive dimensions | several grouping structures |
| `entity^industry + year` | unit-industry intercepts + time shocks | differentiated panels |

**Varying slopes**: `y ~ x2 | entity[x1]` (unit-specific slopes on x1), `entity + entity[x1]` (intercepts and slopes), `entity[year]` (unit-specific linear trends, a DiD robustness check that relaxes parallel trends).

**Identification**: after absorbing FE, the variable of interest needs within-group variation; otherwise fixest reports it as collinear and drops it.

| FE type | Controls for | Example |
|---|---|---|
| Entity | time-invariant unobserved differences | state culture, firm management quality |
| Time | common shocks | recessions, nationwide policies, seasons |
| Two-way | both | standard panel |
| Interacted | flexible unit-time patterns | robustness |

**Recovering FE**:

```r
fe <- fixef(fit); names(fe); fe$entity; summary(fe); plot(fe)
entity_df <- data.frame(entity = names(fe$entity), fe_entity = as.numeric(fe$entity))
```

With two-way FE, values are identified only up to a normalization (one level set to zero).

**Singletons**: groups with one observation are fitted perfectly by their FE, add nothing, inflate R² and distort SEs; fixest removes them iteratively (removal in one dimension can create new ones in another). Keeping them (`fixef.rm = "none"`) is not recommended.

## Standard errors

| `vcov` | Type | When | Needs panel |
|---|---|---|---|
| `"iid"` | classical | homoskedastic independent errors (default since 0.13) | no |
| `"hetero"` | HC1 robust (Stata `robust`) | cross-sectional data | no |
| `"hc2"`, `"hc3"` | HC2/HC3 | small samples (`vcov_hetero("hc2")` needs lowercase) | no |
| `~group` | one-way cluster | errors correlated within groups | no |
| `~g1 + g2` | two-way cluster (Cameron-Gelbach-Miller: V_g1 + V_g2 − V_g1×g2) | correlation along two dimensions | no |
| `"NW"`, `NW(5)` | Newey-West HAC (5 lags) | serial correlation | yes |
| `"DK"` | Driscoll-Kraay | serial + cross-sectional dependence | yes |
| `conley(100) ~ lat + lon` | Conley spatial, 100 km cutoff (`"50mi"` for miles) | spatially correlated errors | coordinates |

```r
fit <- feols(log(Euros) ~ log(dist_km) | Origin + Destination, data = trade, vcov = ~Origin)
fit <- feols(y ~ x | fe, data = df, cluster = ~state)     # cluster = alias of vcov
summary(fit, vcov = "hetero", ssc = ssc(K.adj = FALSE))   # HC0
vcov_conley(fit, lat = "latitude", lon = "longitude", cutoff = 100)
```

- `NW ~ 5` is **not** valid (errors); use `NW(5)`. A formula after NW names panel variables (`NW ~ id + period`).
- `conley()` has no lat/lon arguments (only `cutoff`, `pixel`, `distance` = `"triangular"` or `"spherical"`); coordinates are auto-detected from names like lat/latitude/lon/longitude, or given in the formula form. Choose the cutoff deliberately.

**Choosing the cluster level**: cluster where treatment is assigned (state policy → `~state`; school intervention → `~school`; students in a clustered sample → `~classroom` or `~school`). Coarser is generally conservative; finer than the assignment level can understate uncertainty. Two-way clustering suits state-year panels with both state and year shocks.

| SE | Serial correlation | Cross-sectional dependence |
|---|---|---|
| NW | yes | no |
| DK | yes | yes |
| Clustered | depends on level | depends on level |

### Small-sample corrections: `ssc()`

| Argument (0.14 names) | Default | Meaning |
|---|---|---|
| `K.adj` | `TRUE` | (N−1)/(N−K) adjustment |
| `K.fixef` | `"nonnested"` | count FE in K: `"none"`, `"full"`, `"nonnested"` (FE nested in clusters excluded) |
| `K.exact` | `FALSE` | exact (collinearity-aware) FE count |
| `G.adj` | `TRUE` | G/(G−1) cluster adjustment |
| `G.df` | `"min"` | multiway: one G_min/(G_min−1) factor or per-dimension (`"conventional"`) |
| `t.df` | `"min"` | df of the t distribution |

Old names (`adj`, `fixef.K`, `cluster.adj`, `cluster.df`) still work as deprecated aliases. Inspect with `print(ssc())`, `getFixest_ssc()`; set with `setFixest_ssc(ssc(...))`.

### Global SE defaults

```r
setFixest_vcov(all = "hetero")
setFixest_vcov(one_FE = "cluster", two_FE = "cluster", panel = "cluster")   # pre-0.13 behaviour
setFixest_vcov(no_FE = "iid", one_FE = "iid", two_FE = "iid", panel = "iid")
```

There is no `vcov =` argument to `setFixest_vcov()`; keys are `no_FE`, `one_FE`, `two_FE`, `panel`, `all`, `reset`. `all = "cluster"` only works together with `no_FE`. `reset = TRUE` sets one_FE/two_FE/panel to "cluster" (not IID). Best practice remains an explicit `vcov` in every call.
