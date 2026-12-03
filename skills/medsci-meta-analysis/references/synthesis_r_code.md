# Statistical synthesis: R code and rules

Load in Phase 6. Use R with the packages `meta`, `metafor` and `mada`. Every reported estimate, CI, p-value and N must come from executed code output.

**Running it from a phone:** if a code tool in this chat can run R, use it. Otherwise the student can open Google Colab in the phone browser, choose Runtime → Change runtime type → R, paste the code and upload a .csv; Posit Cloud (free tier) also works in a browser. Start each script with:

```r
install.packages(c("meta", "metafor", "mada"))   # once per session in Colab
library(meta); library(metafor); library(mada)
dat <- read.csv("my_data.csv")                    # never retype numbers by hand
str(dat)                                          # check column names before use
```

If a column name or coding is uncertain, write `[VERIFY: column]` in the code and ask. If a run fails, read the error with the student, diagnose (missing package, data format, non-convergence) and give a fix; do not silently re-run. Report results as a "Statistical results" block, then a separate "Interpretation notes" block.

## DTA meta-analysis

```r
# data: one row per study with columns TP, FN, FP, TN
# Bivariate model (Reitsma). The 0.5 correction is applied only to studies that need it.
# With ANY zero cell, report a bivariate binomial GLMM as primary (see below).
fit <- reitsma(data, formula = cbind(tsens, tfpr) ~ 1, correction.control = "single")
summary(fit)              # rows "sensitivity" and "false pos. rate", back-transformed CIs
summary(SummaryPts(fit))  # LR+, LR-, DOR with CIs derived from the bivariate fit

# SROC with confidence and prediction regions
plot(fit, sroclwd = 2, predict = TRUE, predlty = 2, main = "SROC curve")
points(fpr(data), sens(data), pch = 2)

# Paired forest plots from study-level data (mada:: because meta/metafor mask forest())
mada::forest(madad(data), type = "sens")
mada::forest(madad(data), type = "spec")
```

Bivariate binomial GLMM (for zero cells), using the `lme4` package:

```r
install.packages("lme4"); library(lme4)
long <- rbind(
  data.frame(study = data$study, dis = 1, pos = data$TP, n = data$TP + data$FN),
  data.frame(study = data$study, dis = 0, pos = data$TN, n = data$TN + data$FP))
long$sens_ind <- long$dis; long$spec_ind <- 1 - long$dis
g <- glmer(cbind(pos, n - pos) ~ 0 + sens_ind + spec_ind +
           (0 + sens_ind + spec_ind | study), family = binomial, data = long)
plogis(fixef(g))   # pooled sensitivity and specificity
```

Key DTA outputs and rules:

- Pooled sensitivity and specificity with 95% CIs.
- LR+, LR− and DOR **derived from the bivariate model**, never pooled separately (Zwinderman & Bossuyt 2008).
- SROC curve with confidence region and 95% prediction region. If an AUC is quoted, give the partial AUC over the observed FPR range.
- Heterogeneity: the between-study SDs of logit(sensitivity) and logit(FPR), their correlation, and the prediction region. **Not** univariate I² for sensitivity and specificity (Cochrane DTA Handbook ch.10). A correlation of ±1 or an SD near 0 is a boundary estimate: say so instead of interpreting it.
- Threshold effect: judged from the SROC plot and the bivariate correlation; a Spearman correlation is descriptive only, and with few studies a non-significant test does not rule a threshold effect out.
- Zero cells: the 0.5 correction pulls estimates toward 0.5; prefer the binomial GLMM.

## Intervention meta-analysis

```r
# dat: one row per study, ei/ni intervention events/total, ec/nc control events/total
res <- metabin(ei, ni, ec, nc, data = dat, studlab = study, sm = "OR",
               method.tau = "REML",                      # "PM" if REML does not converge
               method.random.ci = "HK", adhoc.hakn.ci = "se",
               common = FALSE, random = TRUE, prediction = TRUE)
summary(res)                          # tau², I², Q, prediction interval
forest(res)
funnel(res)
metabias(res, method.bias = "Harbord")   # only if k >= 10; OR: Harbord or Peters
metainf(res, pooled = "random")          # leave-one-out
```

With only estimates and SEs (e.g. adjusted ORs): `metagen(TE = log(or), seTE = se, sm = "OR", ...)` with the same `method.tau` and `method.random.ci`. Harbord and Peters need 2x2 counts, so without them show the funnel plot descriptively.

Practical notes:

- `method.tau = "REML"` is the Cochrane default; if it fails, use `"PM"` (Paule-Mandel), not DerSimonian-Laird. Name the estimator in Methods.
- Hartung-Knapp (`"HK"`) **with** `adhoc.hakn.ci = "se"`: plain HK can give a CI narrower than the common-effect CI when τ² = 0. Report the classic CI as a sensitivity analysis. Use `common`/`random`, not the old `comb.fixed`/`comb.random` or `hakn = TRUE`.
- For non-rare outcomes, `meta` adds 0.5 to zero-cell studies by default. Not for rare events or single-arm proportions (below).

## Rare events

Treat as rare if: pooled event rate under 1% (under 5% → sensitivity check), any arm with zero events, or double-zero studies (these carry no information for OR and are dropped by MH/Peto: say so).

Inverse-variance methods (including DerSimonian-Laird) and 0.5 continuity corrections are to be avoided here (Cochrane Handbook 10.4.4.1). Pre-specify one of these; the others become sensitivity analyses:

```r
# 1. Peto OR: fixed effect; best with very rare events, balanced arms, modest effect
res_peto <- metabin(ei, ni, ec, nc, data = dat, studlab = study, sm = "OR",
                    method = "Peto", common = TRUE, random = FALSE)
# 2. Mantel-Haenszel without continuity correction in the pooled estimate: fixed effect
res_mh <- metabin(ei, ni, ec, nc, data = dat, studlab = study, sm = "OR",
                  method = "MH", MH.exact = TRUE, common = TRUE, random = FALSE)
# 3. Binomial-normal GLMM: the route to a random-effects rare-event pool
res_glmm <- metabin(ei, ni, ec, nc, data = dat, studlab = study, sm = "OR",
                    method = "GLMM", common = FALSE, random = TRUE)
```

Do not add random effects on top of Peto or MH (that reintroduces inverse-variance weighting); use the GLMM if heterogeneity must be modelled. Peto is biased with very unbalanced arms or large effects; then prefer the GLMM. Methods must name the method, why the rare-event branch was taken, how double-zero studies were handled, and the alternative as a sensitivity analysis. (With MH.exact the forest plot still shows per-study estimates with 0.5 added: say so in the legend.)

## Choosing the model, and saying why (PRISMA 13d)

Fixed vs random effects is a judgement about whether the studies estimate **one identical true effect**. Q and I² measure how much the results scatter; they do not answer that question. Q has little power with few studies, and I² is not a measure of the amount of heterogeneity.

Forbidden reasons:

- "A random-effects model was used because I² was 65%."
- "Because I² was 0% and Q was non-significant, a fixed-effect model was used."
- "The model was selected according to the level of heterogeneity."

Write instead (the reason lives in the studies):

> A random-effects model was used because the included studies differed in [population, setting, device, threshold …], so a single common true effect could not be assumed. Between-study variance was estimated with [REML], and heterogeneity is reported as I² and τ² with a 95% prediction interval.

Methods must also state the model, the τ² estimator, the heterogeneity statistics and the software with version (`packageVersion("meta")`). Random effects is the usual default in clinical and imaging reviews; a fixed-effect primary analysis needs an argument, not a p-value.

## Several correlated results from one study

Several outcomes, readers, thresholds or time points from the same participants are correlated. Pooling them as independent counts people twice and makes CIs too narrow. Choose and state one:

| Approach | When | R |
|---|---|---|
| One pre-specified result per study | Simplest; the hierarchy must be in the protocol | filter before `metabin`/`metagen` |
| Multivariate / multilevel model | Several outcomes truly belong in one synthesis | `metafor::rma.mv` with V from `metafor::vcalc(..., rho = )` |
| Robust variance estimation | Correlation unknown, reasonable k | `clubSandwich::coef_test(..., vcov = "CR2")` |

The correlation ρ is rarely reported: state the assumed value and re-run at e.g. 0.4, 0.6, 0.8. (For DTA, sensitivity and specificity are already handled by the bivariate model.)

## Comparative + single-arm studies together (dual approach)

| Situation | Primary | Secondary |
|---|---|---|
| Enough comparative studies (k ≥ 8) | Comparative OR/RR | Pooled proportion |
| Few comparative (k < 6), many single-arm | Pooled proportion | Comparative OR/RR |
| In between | Decide with supervisor/methodologist | – |

Pre-specify the choice in the protocol and keep it consistent. Report both, labelled PRIMARY / SECONDARY. Single-arm series may be selected (expert centres, favourable patients): report the two estimates separately and discuss any lower event rate in single-arm studies as a possible selection effect. GRADE certainty is lower for single-arm evidence.

## Single-arm proportions

```r
res_prop <- metaprop(event, n, data = dat, studlab = study,
                     sm = "PLOGIT", method = "GLMM", method.ci = "CP",
                     common = FALSE, random = TRUE, prediction = TRUE)
forest(res_prop, xlim = c(0, 1), leftcols = c("studlab", "event", "n"),
       leftlabs = c("Study", "Events", "Total"))
sum(dat$event) / sum(dat$n)   # crude rate, report alongside
```

Conventions:

1. **Logit GLMM, no continuity correction**; it handles zero-event studies. Report τ² on the logit scale and a 95% prediction interval.
2. **Lead with spread**: per-study range and prediction interval; present pooled values as descriptive summaries, not effect estimates or proof of an advantage.
3. **Boundary pools** (most studies at 0% or 100%): I² can read 0% while τ² and the prediction interval are large; HK intervals can be uninformative. Present descriptively ("five of six studies reported 100%"), keep the pooled value only with a footnote, and never call heterogeneity negligible from I² = 0 alone.
4. **Crude vs pooled:** the random-effects logit estimate is the typical-study (median) proportion; the crude rate is a size-weighted mean. Pooled below crude is common. Report both and name each.
5. **Zero-event studies:** one rule applied symmetrically; include every study that reported the outcome, zero or not. Do not include narrative "no complications" studies while dropping an explicit 0/N.
6. **Event definitions** fixed in advance (e.g. CTCAE grade ≥ 3), checked against each paper's own grading table.
7. **No Egger/Begg or funnel-asymmetry tests** for proportions (the SE depends on the proportion itself). Never write "no publication bias was found".
8. **Unit of analysis:** per-patient, per-lesion and per-session rates are different things; pre-specify one per outcome and pool each separately. For clustered data use the study's adjusted estimate or divide events and N by the design effect 1 + (m − 1)·ICC (m = average cluster size), and show robustness to the ICC assumed.
9. **Certainty:** GRADE-informed narrative starting at low, rated down for inconsistency and imprecision; report the per-outcome rating.
10. **Risk of bias:** JBI for case series, ROBINS-I for the comparative subset; agreement reported per tool.

## Kaplan-Meier reconstruction (Guyot method)

```r
install.packages("IPDfromKM"); library(IPDfromKM); library(survival)
# digitised curves: columns time, survival (probability), one file per arm
ctrl <- read.csv("digitised_control.csv"); trt <- read.csv("digitised_treatment.csv")
trisk      <- c(0, 6, 12, 18, 24, 30)          # times in the number-at-risk table
nrisk_ctrl <- c(51, 41, 30, 15, 7, 4)          # replace with the paper's numbers
nrisk_trt  <- c(50, 44, 36, 22, 12, 6)
ipd_ctrl <- getIPD(preprocess(ctrl, trisk, nrisk_ctrl, totalpts = 51, maxy = 1), armID = 0)$IPD
ipd_trt  <- getIPD(preprocess(trt,  trisk, nrisk_trt,  totalpts = 50, maxy = 1), armID = 1)$IPD
ipd <- rbind(ipd_ctrl, ipd_trt)                # columns: time, status, treat
fit_cox  <- coxph(Surv(time, status) ~ treat, data = ipd)
log_hr   <- coef(fit_cox)[["treat"]]
se_loghr <- sqrt(vcov(fit_cox)[1, 1])          # pool with metagen(log_hr, se_loghr, sm = "HR")
summary(survfit(Surv(time, status) ~ 1, data = ipd_ctrl), times = 24)  # single-arm option
```

Pitfalls: `getIPD()` returns a list (data in `$IPD`); `preprocess()` has no `mateflag` argument; `maxy = 100` if the axis is in %; `armID` is only a label; never use `sum(status)/nrow(ipd)`; time-to-event outcomes are pooled as HRs; check the rebuilt curve against the figure.

## Ratio CI check (before pooling transcribed OR/RR/HR/IRR)

Columns: study, measure, estimate E, lower L, upper U, optional CI level (default 95%) and CI method.

1. **Impossible (Major):** any value negative, or L ≤ E ≤ U cannot hold even allowing for rounding.
2. **Asymmetric (Minor):** a Wald CI is symmetric on the log scale. Compute
   `r = |ln U + ln L − 2 ln E| / ((ln U − ln L) / 2)`.
   If r > 0.10, recheck allowing each printed value to move by half its last decimal (e.g. 1.35 could be 1.345–1.355): take the smallest possible numerator and the largest possible denominator. Flag only if r is still above 0.10. Skip the check if the CI method is exact, profile-likelihood or bootstrap (those can be asymmetric), and mark NOT ASSESSED if a value is 0 or the interval has zero width.
3. **SE for pooling:** `SE = (ln U − ln L) / (2 × z)`, z = 1.96 for 95%, 1.645 for 90%, 2.576 for 99%.
4. Rows with labels like "aOR" or "Odds ratio" should be listed so they are not silently skipped.

Worked example: OR 1.80 (95% CI 1.20 to 3.96). ln values: 0.588, 0.182, 1.376. Numerator |1.376 + 0.182 − 1.176| = 0.382; half-width (1.376 − 0.182)/2 = 0.597; r = 0.64 → asymmetric. Check whether the upper bound should be 2.70 (r ≈ 0).

## Subgroups and meta-regression

Pre-specified covariates only; continuous moderators by meta-regression; report the interaction (between-subgroup) test p-value, not just each subgroup's p-value. Subgroups with k < 4 are descriptive.

```r
update(res, subgroup = region)                 # subgroup analysis in meta
metareg(res, ~ mean_age)                       # meta-regression
```

## Publication bias (small-study effects)

- DTA: Deeks' test, k ≥ 10 only:
  ```r
  m_dor <- metabin(TP, TP + FN, FP, FP + TN, data = data, sm = "DOR")
  metabias(m_dor, method.bias = "Deeks"); funnel(m_dor, yaxis = "ess")
  ```
  Standard funnel plots and Egger/Begg/Harbord/Peters should not be used for DTA.
- Intervention: funnel plot plus a test matched to the measure: OR → Harbord or Peters; RR → Peters; SMD → Pustejovsky; MD → Egger.
- Proportions and pooled AUCs: no test.
- Fewer than 10 studies: no test.
- Asymmetry means small-study effects; publication bias is only one possible cause. Trim-and-fill is a sensitivity analysis, never a "corrected" estimate.

## Sensitivity analyses

Leave-one-out; excluding high risk-of-bias studies; excluding overlapping cohorts; including/excluding borderline studies; excluding composite exposures; alternative models (classic CI vs HK, other τ² estimator, other rare-event method). Each must be **recomputed** on the modified data.

## Risk-of-bias traffic-light plot

```r
install.packages("robvis"); library(robvis)
rob <- read.csv("rob_table.csv")   # Study, D1..Dn, Overall (Low / Some concerns / High …)
rob_traffic_light(rob, tool = "ROB2")   # also "QUADAS-2", "ROBINS-I", "Generic"
rob_summary(rob, tool = "ROB2")
```

## Interpreting output the student pastes back

- Copy numbers exactly from the output; do not round differently in different places.
- For each pooled result give: estimate, 95% CI, prediction interval, τ², I², k and N.
- Check that k in the output equals the pool lock's k for that analysis (distinct studies, not rows).
- If I² = 0% while risk of bias (e.g. QUADAS verification/timing items) is high or unclear across the board, say the homogeneity may reflect a bias shared by all studies and frame the estimate as an upper bound.
