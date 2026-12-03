# Estimator Playbook

One rule governs everything below: match the estimator to the variation that identifies the effect, then report the diagnostic that would expose the estimator if it were wrong. Each section gives the estimand (the exact quantity being estimated), the modern default with example calls, the diagnostics a referee will demand, the right inference, reply scripts for common objections, and a do-not list.

Package calls are examples to adapt. Check them against current package documentation before relying on them. Stata packages are added with `ssc install <name>`; R packages with `install.packages("<name>")`; in Google Colab, add Python packages in the first cell with `!pip install <name>`.

---

## 1. Staggered difference-in-differences

**Estimand.** ATT(g,t): the average treatment effect on the treated for adoption cohort g at calendar time t, aggregated to event time or an overall ATT.

**Default estimator.** Callaway and Sant'Anna (2021): doubly robust ATT(g,t) with not-yet-treated controls.

| Stack | Call |
|---|---|
| Stata | `csdid y x, ivar(id) time(t) gvar(first_treat) method(dripw)` then `estat event` (packages `csdid`, `drdid`) |
| R | `did::att_gt(yname="y", tname="t", idname="id", gname="first_treat", est_method="dr", control_group="notyettreated")` then `aggte(..., type="dynamic")` |
| Python | package `differences`: `ATTgt(data=panel, cohort_column="first_treat").fit(formula="y ~ x", control_group="not_yet_treated")` |

Report at least one alternative estimator as a robustness row: imputation (Borusyak, Jaravel and Spiess 2024: `did_imputation` in Stata, `didimputation` or `did2s` in R, `did2s` in `pyfixest`) or `did_multiplegt` (de Chaisemartin and D'Haultfœuille 2020).

**Required diagnostics.**
- [ ] Goodman-Bacon decomposition: share of TWFE weight on forbidden already-treated comparisons (`bacondecomp` in Stata, `bacondecomp::bacon` in R).
- [ ] Event-study plot from the robust estimator, never from TWFE leads and lags.
- [ ] Joint pre-trends test reported as a p-value, not an eyeball (Roth 2022).
- [ ] Honest DiD relative-magnitude or smoothness bounds (`honestdid` in Stata, `HonestDiD` in R).
- [ ] Heterogeneity by treatment cohort.

**Inference.** Cluster at the level where treatment is assigned. With fewer than about 50 clusters, use the wild cluster bootstrap (`boottest` / `fwildclusterboot` / `wildboottest`; Cameron, Gelbach and Miller 2008).

| Objection | Run | Reply |
|---|---|---|
| "TWFE gives a different answer; which is right?" | Goodman-Bacon decomposition | "X% of the TWFE weight falls on forbidden already-treated comparisons, which explains the gap; the heterogeneity-robust estimate is the design-consistent one." |
| "The pre-trend test is underpowered" | Honest DiD bounds (Rambachan and Roth 2023) | "The post-period effect stays away from zero for violations up to M-bar = m of the largest pre-period deviation." |
| "Units anticipated treatment" | Re-estimate allowing anticipation periods and a shifted treatment date | "Allowing k periods of anticipation leaves the dynamic path unchanged." |

**Do not:** run TWFE with a single treat dummy on staggered data; use already-treated units as controls; declare parallel trends from a flat plot alone; aggregate cohorts without showing cohort-level heterogeneity.

## 2. Canonical 2×2 difference-in-differences

**Estimand.** ATT for one treated group at one treatment date (like the minimum-wage design of Card and Krueger 1994).

**Default.** TWFE is valid here, and only here: simultaneous timing, never-treated controls, homogeneous effects plausible.

| Stack | Call |
|---|---|
| Stata | `reghdfe y i.treat#i.post, absorb(id t) vce(cluster id)` |
| R | `fixest::feols(y ~ treat:post \| id + t, data, cluster = ~id)` |
| Python | `pyfixest.feols("y ~ treat:post \| id + t", data, vcov={"CRV1": "id"})` |

**Diagnostics.** Pre-period trend plot with CIs; joint pre-test if several pre-periods; a falsification outcome that should not respond.

**Inference.** Cluster at the treatment-assignment level; with one or two treated clusters use permutation or randomisation inference, not cluster-robust SEs.

| Objection | Run | Reply |
|---|---|---|
| "Only a handful of clusters" | Wild cluster bootstrap (MacKinnon and Webb 2017) | "Bootstrap p-values are reported in every table; conclusions are unchanged." |
| "Effects may be heterogeneous after all" | A heterogeneity-robust estimator as a robustness row | "The 2×2 and robust estimates coincide, as the design implies." |

**Do not:** stretch the 2×2 label over quietly staggered adoption; pick the control group after seeing outcomes.

## 3. Event studies (Sun-Abraham and imputation)

**Estimand.** Dynamic ATT by event time relative to adoption, free of cross-cohort contamination.

**Default.** Interaction-weighted event study (Sun and Abraham 2021), or the imputation estimator (Borusyak, Jaravel and Spiess 2024) when efficiency matters.

| Stack | Call |
|---|---|
| Stata | `eventstudyinteract` (Sun-Abraham) or `did_imputation y id t first_treat, horizons(0/5) pretrend(5)` |
| R | `fixest::feols(y ~ sunab(first_treat, t) \| id + t, data)` or `did2s::did2s(...)` |
| Python | `pyfixest` `did2s` for imputation |

**Diagnostics.** Joint test on all leads; reference period and endpoint binning stated in the figure note; side-by-side contrast with the naive TWFE event study when the two disagree.

**Inference.** Cluster as in section 1; simultaneous (not pointwise) confidence bands when the claim is about the whole dynamic path.

| Objection | Run | Reply |
|---|---|---|
| "Your leads and lags are contaminated" | Re-estimate with `sunab` or imputation | "All event-study figures use the interaction-weighted estimator, which avoids cross-cohort contamination." |
| "Results hinge on the reference period" | Alternative reference periods | "Estimates are invariant to the base period, as shown in the appendix." |

**Do not:** assemble leads and lags by hand on staggered data; bin endpoints silently; test each lead separately and call it a joint test.

## 4. Instrumental variables (with weak-IV-robust inference)

**Estimand.** The LATE (local average treatment effect) for compliers (units whose treatment responds to the instrument), under monotonicity; the ATE only if effects are homogeneous.

**Default.** 2SLS with fixed effects, with weak-IV-robust inference alongside.

| Stack | Call |
|---|---|
| Stata | `ivreghdfe y x (d = z), absorb(id t) cluster(id)` then `weakivtest` (packages `ivreg2`, `ranktest`, `weakivtest`, `ivreghdfe`) |
| R | `fixest::feols(y ~ x \| id + t \| d ~ z, data)`; diagnostics with `ivDiag::ivDiag` |
| Python | `linearmodels`: `IV2SLS.from_formula("y ~ 1 + x + [d ~ z]", data).fit(cov_type="clustered", clusters=df.id)` |

**Diagnostics.**
- [ ] Effective F (Montiel Olea and Pflueger 2013), valid under clustering, not the homoskedastic first-stage F.
- [ ] Anderson-Rubin confidence set as primary inference for just-identified models (Andrews, Stock and Sun 2019).
- [ ] First stage and reduced form shown in full.
- [ ] Placebo outcome the instrument should not predict.
- [ ] Plausibly-exogenous sensitivity bound (Conley, Hansen and Rossi 2012).

**Inference.** AR sets keep correct size at any instrument strength; the tF adjustment (Lee, McCrary, Moreira and Porter 2022) rescales the usual t-ratio in the just-identified case. Stock and Yogo (2005) critical values assume homoskedasticity.

| Objection | Run | Reply |
|---|---|---|
| "First-stage F of 12 is not strong" | `weakivtest` or `ivDiag`; add the AR set | "We report the effective F and take the Anderson-Rubin set as primary inference, valid at any instrument strength." |
| "The exclusion restriction is untestable" | Instrument-on-placebo regression plus Conley-Hansen-Rossi bounds | "The conclusion survives direct effects of the instrument up to gamma = g, several times any plausible violation." |
| "The LATE is not the policy parameter" | Characterise compliers (covariate means by complier status) | "Compliers resemble the policy-relevant population on the observables that drive the mechanism." |

**Do not:** cite F > 10 as evidence about test size; defend exclusion with "we control for X"; hide the reduced form.

## 5. Shift-share / Bartik

**Estimand.** The effect of an exposure-weighted aggregate shock; what is identified depends on which of two assumptions you commit to.

| Route | Assumption | Report | Tooling |
|---|---|---|---|
| Exogenous shares (Goldsmith-Pinkham, Sorkin and Swift 2020) | Pre-period exposure shares conditionally as-good-as-random | Rotemberg weights; top-5 shares scrutinised | R `bartik.weight` |
| Exogenous shocks (Borusyak, Hull and Jaravel 2022) | Aggregate shocks as-good-as-random | Shock-level inference; effective number of shocks | Shock-level SE code from the BHJ and AKM replication files |

**Diagnostics.** Rotemberg weights (shares route) or effective number of shocks and shock-level SEs (shocks route); pre-trends of outcomes against the instrument; balance of shares or shocks against predetermined characteristics.

**Inference.** Region-level clustering understates uncertainty when shocks identify; use shock-level SEs (Adão, Kolesár and Morales 2019).

| Objection | Run | Reply |
|---|---|---|
| "Which exogeneity assumption are you making?" | Commit to one route; run its diagnostics | "Identification comes from exogenous shocks; shares are only exposure weights, and inference is at the shock level." |
| "A few industries drive everything" | Rotemberg weight table | "The top-5 Rotemberg-weight shares are examined individually and none is confounded by the obvious alternative channel." |

**Do not:** hand-wave between the shares and shocks stories; cluster only by region when shocks identify; omit the weight diagnostics.

## 6. Regression discontinuity

**Estimand.** The average effect at the cutoff (sharp), or the effect for cutoff compliers (fuzzy).

**Default.** Local linear, triangular kernel, MSE-optimal bandwidth, robust bias-corrected CI: the `rdrobust` defaults (Calonico, Cattaneo and Titiunik 2014).

| Stack | Call |
|---|---|
| Stata | `rdrobust y x, c(0) p(1) kernel(triangular) bwselect(mserd)` (packages `rdrobust`, `rddensity`) |
| R | `rdrobust::rdrobust(y, x, c = 0, p = 1, kernel = "triangular", bwselect = "mserd")` |
| Python | `rdrobust(y, x, c=0, p=1, kernel="triangular", bwselect="mserd")` (packages `rdrobust`, `rddensity`) |

**Diagnostics.**
- [ ] Manipulation density test at the cutoff: `rddensity` (Cattaneo, Jansson and Ma 2020), preferred to McCrary (2008).
- [ ] Covariate balance at the cutoff (predetermined covariates as placebo outcomes).
- [ ] Placebo cutoffs away from the true threshold.
- [ ] Bandwidth sensitivity across at least three bandwidths around `mserd`.
- [ ] RD plot via `rdplot` with the binning method stated.
- [ ] Donut RDD if there is bunching right at the cutoff.

**Inference.** The robust bias-corrected CI, not the conventional one; cluster on the running variable only when it is discrete.

| Objection | Run | Reply |
|---|---|---|
| "Agents manipulate the running variable" | `rddensity` plus a donut specification | "The density test does not reject (p = p), and the donut estimate excluding observations within h of the cutoff is unchanged." |
| "The bandwidth was chosen to get the result" | Estimate across a bandwidth grid | "The estimate is stable from half to twice the MSE-optimal bandwidth." |
| "Why not a global polynomial?" | Local linear (Gelman and Imbens 2019) | "High-order global polynomials put extreme weight at the boundary; we use local linear throughout." |

**Do not:** fit polynomials above order 2; report one hand-picked bandwidth; skip the density test because the plot "looks smooth".

## 7. Synthetic control

**Estimand.** The treated unit's post-period outcome gap relative to a weighted synthetic counterfactual built from the donor pool.

**Default.** Classic SCM (Abadie, Diamond and Hainmueller 2010); `gsynth` for several treated units (Xu 2017); `augsynth` for poor pre-fit (Ben-Michael, Feller and Rothstein 2021); `synthdid` (Arkhangelsky et al. 2021).

| Stack | Call |
|---|---|
| Stata | `synth` or `synth2` (classic SCM only) |
| R | `Synth`, `gsynth::gsynth`, `augsynth::augsynth`, `synthdid::synthdid_estimate` |
| Python | No production-grade package; run the estimation in R |

**Diagnostics** (Abadie 2021 checklist):
- [ ] In-space placebo: SCM on every donor; report the treated unit's rank.
- [ ] In-time placebo: fake pre-treatment intervention dates.
- [ ] Permutation (Fisher exact) p-value from the placebo distribution.
- [ ] Weight vector in the appendix; discuss any donor above 10% weight.

**Inference.** Permutation inference from the in-space placebo distribution; a good visual fit is not inference.

| Objection | Run | Reply |
|---|---|---|
| "The synthetic unit tracks well, so what?" | Full in-space placebo distribution | "The treated unit's post/pre RMSPE ratio ranks 1st of N donors, a permutation p-value of 1/N." |
| "One donor drives the counterfactual" | Leave-one-out over high-weight donors | "Dropping each donor above 10% weight in turn leaves the gap intact." |
| "Pre-treatment fit is mediocre" | `augsynth` bias correction | "The augmented estimator corrects the pre-fit bias and gives the same conclusion." |

**Do not:** present SCM without placebo inference; keep donors exposed to spillovers; tune the predictor set after seeing the post-period gap.

## 8. Randomised controlled trials

**Estimand.** ITT (intention-to-treat effect of being assigned) from random assignment; LATE under imperfect compliance, with assignment as the instrument (section 4).

**Default.** OLS of outcome on assignment with randomisation-strata fixed effects; ANCOVA with the baseline outcome when available (McKenzie 2012).

| Stack | Call |
|---|---|
| Stata | `reghdfe y treat, absorb(strata) vce(cluster cluster_id)`; power via `power` and `clustersampsi` |
| R | `fixest::feols(y ~ treat \| strata, data, cluster = ~cluster_id)`; power via `pwr` |
| Python | `pyfixest.feols("y ~ treat \| strata", data)`; power via `statsmodels.stats.power` |

**Diagnostics.**
- [ ] Registry registration and pre-analysis plan posted before unblinding.
- [ ] Balance table on baseline covariates by arm.
- [ ] Attrition by arm, with Lee (2009) trimming bounds if differential (`leebounds`).
- [ ] Minimum detectable effect (MDE) and power calculation (Duflo, Glennerster and Kremer 2007).
- [ ] Multiple-hypothesis correction over the pre-specified outcome family (Romano and Wolf 2005; `wyoung` for the stepdown of List, Shaikh and Xu 2019).

**Inference.** Cluster at the unit of randomisation; randomisation inference (Young 2019; `ritest` in Stata, `ri2` in R) when N is small or leverage is concentrated.

| Objection | Run | Reply |
|---|---|---|
| "Too many outcomes; some significance is chance" | Romano-Wolf stepdown over the pre-specified family | "All primary outcomes survive the Romano-Wolf correction; exploratory outcomes are labelled." |
| "Differential attrition breaks randomisation" | Lee trimming bounds | "The Lee bounds interval excludes zero, so attrition cannot explain the effect." |
| "The null arms are just underpowered" | Report the MDE against the CI | "The design had 80% power to detect an effect of size m, and the CI rules out effects above that." |

**Do not:** report "not significant" as "no effect" without the MDE; mine subgroups outside the pre-analysis plan without labelling them exploratory; ignore the design effect when assignment is clustered.
