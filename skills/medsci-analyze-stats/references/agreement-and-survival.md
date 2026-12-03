# Agreement and reliability; survival and time-to-event

## Part A. Inter-rater agreement and reliability

### Which coefficient
- **Cohen's kappa**: 2 raters, nominal categories.
- **Weighted kappa**: 2 raters, **ordinal** categories (linear or quadratic weights; state which).
- **Fleiss' kappa**: 3+ raters, categorical.
- **Krippendorff's alpha**: any number of raters, any level, tolerates missing ratings.
- **ICC** (intraclass correlation): continuous measurements; always state model and type.
- **Bland-Altman**: two continuous methods or raters: bias (mean difference) and 95% limits of
  agreement (bias ± 1.96 SD).
- Not for a test against a reference standard (diagnostic accuracy) or an AI-vs-readers MRMC study.

### Pseudoreplication comes first
If a subject contributes several measurements (lesions, nodules, slices, time points), the rows are
not independent. Pooling them inflates n, narrows the CI and makes P values too small. One example:
Mann-Whitney P = 0.02 on 448 pooled pairwise distances became P = 0.59 at the per-aneurysm level
(n = 112). Pick one correct path and state it:
1. **Aggregate to the independent unit** (mean per subject, majority label, or one index lesion),
   then compute agreement.
2. **Keep every measurement and carry clustering into the CI**: point estimate on the rated units;
   CI from a bootstrap that resamples **subjects**, or a variance-components model with lesions
   nested in patients and a rater term.

Always report the unit of analysis; with multiple measurements per subject a per-subject
sensitivity analysis is mandatory.

```python
import numpy as np, pandas as pd, pingouin as pg   # pingouin must be added to the notebook
df = pd.read_csv("ratings.csv")    # subject_id, lesion_id, rater1, rater2
if len(df) > df["subject_id"].nunique():
    print(f"CLUSTERED: {len(df)} rows from {df['subject_id'].nunique()} subjects; do not pool as independent")
def icc_a1(d, targets):            # ICC(A,1): two-way random, absolute agreement, single rater
    t = pg.intraclass_corr(data=d, targets=targets, raters="rater", ratings="score", nan_policy="omit")
    return t, float(t.loc[t["Type"].isin(["ICC2", "ICC(A,1)"]), "ICC"].iloc[0])
# Path 1: per-subject means
per = df.groupby("subject_id")[["rater1", "rater2"]].mean().reset_index()
print(icc_a1(per.melt(id_vars="subject_id", var_name="rater", value_name="score"), "subject_id")[0])
# Path 2: lesion targets, bootstrap over subjects
long = df.melt(id_vars=["subject_id", "lesion_id"], value_vars=["rater1", "rater2"],
               var_name="rater", value_name="score")
point = icc_a1(long, "lesion_id")[1]
rng = np.random.default_rng(42); subs = long.subject_id.unique()
by = {s: g for s, g in long.groupby("subject_id")}; boots = []
for _ in range(1000):
    draw = rng.choice(subs, size=len(subs), replace=True)
    b = pd.concat([by[s].assign(lesion_id=by[s].lesion_id.astype(str) + f"#{k}") for k, s in enumerate(draw)])
    boots.append(icc_a1(b, "lesion_id")[1])
lo, hi = np.percentile(boots, [2.5, 97.5])
print(f"ICC(A,1) = {point:.3f} (95% CI {lo:.3f}-{hi:.3f}, bootstrap over subjects)")
```

R equivalent with lesions nested in patients and raters crossed:
`m <- lmer(score ~ 1 + (1|subject_id) + (1|subject_id:lesion_id) + (1|rater), data = long)`; ICC(A,1)
= (patient + lesion-within-patient variance) / total variance. Do **not** use
var_patient / (var_patient + var_residual) from a patient-only random-effect model: it measures how
alike a patient's lesions are, not rater agreement (in one synthetic check it gave 0.33 while the
true ICC(A,1) was 0.977).

### ICC: state model and type
- Model: one-way random (different raters per subject), two-way random (same raters, generalise to
  raters), two-way mixed (these raters only).
- Type: **agreement** (penalises systematic rater bias) vs **consistency** (does not); **single**
  vs **average** measures (average-of-k only if the clinical use averages k raters).
- Report like: ICC(2,1) = 0.82 (95% CI 0.74–0.88), two-way random, absolute agreement, single rater.

### Agreement is not reliability
- Agreement: do raters give the same value (Bland-Altman, absolute-agreement ICC).
- Reliability: do raters rank subjects consistently (consistency ICC, correlation). A constant
  offset gives high reliability with poor agreement. Use the coefficient the claim needs.
- Never report Pearson/Spearman r as agreement; it ignores constant and proportional bias.

### Reporting
- Coefficient with 95% CI, ICC model/type, unit of analysis and clustering handling; n subjects,
  n raters, replicates per subject.
- Interpretation band (e.g. Landis-Koch for kappa; ICC > 0.90 excellent, 0.75–0.90 good, 0.50–0.75
  moderate, < 0.50 poor), without over-reading a point estimate whose CI spans two bands.
- Kappa is prevalence-sensitive: give observed agreement beside it.
- Bland-Altman: bias with CI, limits of agreement with a CI on each limit, check whether the limits
  widen with magnitude (if so log-transform or model the SD), and compare with a predefined
  clinically acceptable difference.
- Check each rater column refers to the same examination, target and definition; a mismatched
  pairing changes the coefficient without any error.
- Never hand-type a coefficient or CI.

```
Table 3. Inter-rater Reliability and Agreement for [measurement] (n = [N] subjects, [R] raters, [k] replicates)
Measure                  Estimate (95% CI)     Notes
ICC                      0.88 (0.82-0.92)      two-way random, absolute agreement, single [ICC(2,1)]
Weighted κ               0.74 (0.65-0.82)      quadratic weights
Bland-Altman bias        1.2 (0.6 to 1.8)      rater A − rater B
  Limits of agreement    −4.8 to 7.2           ±1.96 SD; CI of each limit in footnote
```

## Part B. Survival and time-to-event

Reviews fail on three things: **competing risks** ignored (1 − Kaplan-Meier overestimates
incidence); a **single averaged hazard ratio** when hazards are clearly not proportional, with no
prespecified alternative estimand; and **estimand drift** (using a subdistribution HR for a causal
question or a cause-specific HR for an absolute-risk question).

### When to use what
- One event type, right-censored (follow-up ends without the event): Kaplan-Meier curves, log-rank
  test, Cox model for adjusted HR with 95% CI.
- Competing events (death before recurrence): cumulative incidence functions (CIF) plus
  cause-specific Cox or Fine-Gray.
- Prognostic model discrimination: a C-index matched to censoring plus time-dependent AUC at a
  clinical horizon.
- Events found only at scheduled visits: interval-censored methods (below).

### Competing risks first
Treating a competing event as censoring makes 1 − KM overestimate the cumulative incidence. Use the
Aalen-Johansen CIF instead.

```python
from lifelines import AalenJohansenFitter, KaplanMeierFitter   # lifelines must be added to the notebook
import pandas as pd
df = pd.read_csv("survival.csv")    # time, event_type (0 censored, 1 interest, 2 competing)
ajf = AalenJohansenFitter().fit(df["time"], df["event_type"], event_of_interest=1)
print(ajf.cumulative_density_.tail(1))
kmf = KaplanMeierFitter().fit(df["time"], (df["event_type"] == 1).astype(int))
print("naive 1-KM (overestimates):", float(1 - kmf.survival_function_.iloc[-1, 0]))
```

- **Cause-specific hazard** (Cox censoring the competing event): etiologic question ("does X change
  the rate among those still at risk?").
- **Fine-Gray subdistribution hazard** (R `cmprsk::crr` or `survival::finegray`): prognostic /
  absolute-risk question ("does X change cumulative incidence?").
- Use competing-risk methods when competing events are common (> 5% of events); name them; check
  the subdistribution proportional-hazards assumption; report sHR with the cause-specific HR beside
  it; plot CIFs, not 1 − KM. Gray's test compares CIFs between groups.

### Proportional hazards and RMST
A Cox HR is a time-average. **Prespecify the estimand** (HR and, for example, RMST difference or
survival difference at a fixed horizon τ) rather than switching after a PH test. The Schoenfeld
test depends on sample size; use scaled Schoenfeld residual plots to *describe* how the effect
changes. RMST (restricted mean survival time: average event-free time up to τ) is valid without
proportional hazards (R `survRM2::rmst2(time, status, arm, tau = 3)`). If the effect changes over
time, describe it with a piecewise HR at a clinically sensible cut or a time-varying term.

### Follow-up and discrimination
- **Median follow-up by reverse Kaplan-Meier**: swap the event indicator (censored become
  "events"). Median survival time is a different quantity.
- Harrell's C is biased under heavy censoring: report Uno's IPCW C and time-dependent AUC at a
  stated horizon.

### Operational rules
- **Censoring date**: censor no later than the date up to which event-free status is actually
  known (not necessarily the data extraction date).
- **Inverse-probability-of-censoring weights**: report the weight distribution and an agreed
  diagnostic before describing what weighting achieved.
- **Before turning time-to-event into yes/no at a fixed time**, check who was followed less than
  that time without an event; their outcome is unknown.
- **EPV gate**: events / number of covariates ≥ 10 before a Cox model; otherwise fewer covariates
  or Firth-penalised Cox with profile-likelihood CIs (R `coxphf`). Penalisation is never the
  default; a ridge penalty shrinks every HR toward 1, so label it.
- **Nested units** (several lesions, both eyes, repeated episodes): cluster-robust (sandwich)
  variance by subject (`coxph(..., cluster = id)`, lifelines `cluster_col=`).
- **Horizon vs follow-up**: do not report a KM or CIF value beyond where data exist; if the horizon
  exceeds the reverse-KM median follow-up, restrict it or report the number at risk there.
- **Quantile estimands** (time to 25% incidence, median): always with 95% CI and the events/n;
  "not reached" when the curve does not reach that level.

### Interval-censored events
When an event is only detected at a visit, dating it at the visit makes all times too late and
standard KM overestimates event-free time.
- If event dates come from scheduled visits, make an interval-censored model primary (or at least a
  prespecified sensitivity analysis). R: `icenReg`, `interval` (Turnbull estimator), `survival`
  `Surv(type = "interval2")`. Parametric Weibull or log-logistic via `icenReg::ic_par()`, compare AIC.
- Midpoint imputation only as a sensitivity analysis.
- Multistate models (`msm`): account for subject clustering and check constant transition rates.
- Report standard KM for comparability and the interval-censored estimate.

### Reporting
- KM curves **with a number-at-risk table**; median survival with 95% CI or "not reached".
- Cox HR (95% CI) with the PH check stated; for competing risks, CIF and which HR type.
- Events and person-time per group; reverse-KM median follow-up; EPV.
- The estimand and horizon stated once and kept the same in Abstract, Methods and Results; do not
  re-designate the primary endpoint, model or horizon after seeing results.

```
Table 3. Cox Proportional Hazards for [Outcome] (events = [E] / N = [N]; median follow-up [X.X] y, reverse KM)
Variable           Events/N   IR*    Univariable HR (95% CI)  P     Multivariable HR (95% CI)  P
Age, per 10 y      —          —      1.28 (1.11-1.47)        <.001  1.21 (1.04-1.41)         .01
Sex, male vs fem.  120/410    3.8    ...
*IR = incidence rate per 100 person-years. Reference categories: ... PH assessed by Schoenfeld
residuals. C-index [0.xx]. Cluster-robust variance if nested units.
```

Common failures: competing risks ignored; one averaged HR when effects clearly change over time;
Harrell's C under heavy censoring; median survival reported as follow-up; estimand drift. Never
hand-type an HR, median, CIF or CI; do not report a Cox HR without the PH check the code ran.
