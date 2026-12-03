# Survey weighting: formulas, conventions and sources

"Convention of this skill" marks a default that no primary source sets.

## Raking (iterative proportional fitting)

- Start from base weights w (1 for everyone unless the student has design or panel weights). For each weighting variable in turn, multiply the weight of every respondent in category k by (target share of k × weight total) / (current weighted total of k). One pass over all variables is one iteration. Repeat until every margin is within the tolerance (Deming and Stephan 1940, as restated step by step by Battaglia, Hoaglin and Frankel 2009).
- Respondents with the same combination of categories on all weighting variables always end with the same weight. So raking can be done on the table of cell counts instead of on individual rows: multiply each cell's weight, and compute totals as count × weight.
- Count targets that agree on one population total (within 1%) can be raked straight to the totals, so weights sum to the population. With shares or percents, weights are rescaled to average 1. Count totals that disagree: ask the student which scale to use; never guess a population total (convention of this skill).
- Target units (convention of this skill): a column named percent/share/count or a % sign states the unit; otherwise a total within 0.01 of 1 means shares, within 1 of 100 means percents (rounding), any other total means counts, except totals between 0.9 and 1.1 or 90 and 110, which are ambiguous: ask. Shares or percents outside the rounding slack: ask before rescaling. A number like `1,020` is ambiguous (thousands comma or decimal comma?): ask.
- Infeasible targets: if a category with a positive target has no weight left during raking (zero targets on one margin removed everyone another margin needs), stop; do not report all-zero weights. Before reporting, check weights are finite, non-negative, with a positive total, and every margin within tolerance (also after trimming).
- Raking matches the margins, not the joint distribution: the sample's interaction structure is kept. For two variables, the odds ratio of the sample table is preserved (Mosteller 1968; Bishop, Fienberg and Holland 1975).

## Convergence

- Default tolerance: every margin within 1 × 10⁻⁶ of its target share; cap 1,000 iterations (convention of this skill). By hand, 0.1 percentage point is a practical tolerance; say which you used. Battaglia et al. (2009): raking "generally converges after a small number of iterations, say 3 to 10".
- Iteration counts differ by when the check runs (start or end of a pass); report the count with how it was counted.
- No convergence usually means the targets conflict with the sample's structure (e.g. every woman in the sample is young, but targets need 50% women and 30% young). Collapse or drop a variable.

## Cell weighting (post-stratification)

- Weight = base weight × (target share of the cell × weight total) / (base-weighted total of the cell). Every cell matches its target exactly (Kish 1965; Lohr 2010).
- Needs the joint population table and at least one respondent in every cell with a positive target. Flag cells with fewer than 5 respondents as unstable (convention of this skill); treat 5 to 20 as worth a second look (a "20 per cell" rule is sometimes quoted but was not confirmed against a source).
- Raking needs only margins and copes with more variables; it is the standard method of Pew Research Center and many public pollsters (Mercer, Lau and Kennedy 2018).
- Cell weights are not trimmed (trimming would break the exact cell match).

## Base weights, missing values and collapsing

- Base weights: rows with a missing, zero or unreadable base weight are excluded and counted; refuse if over 5% of rows (convention). Excluded rows get a blank weight; rows in a zero-target category get weight 0.
- Missing values on a weighting variable: refuse by default. Options after asking: map them to a category that has a target, or "skip margin" (those respondents keep their weight on that margin, and the target shares apply to respondents with a known value; convention of this skill). Imputing the value before raking is the other option (Battaglia et al. 2009).
- Collapse categories that are small in the sample or the targets: under about 2% are candidates; convergence "may be slow if any categories contain fewer than 1% of the sample cases" (Battaglia et al. 2009). The 2% line marks a candidate to inspect, not a rule: combining categories changes what the margin controls.

## Trimming

- Cap weights at R × the mean weight (and optionally floor at r × the mean), re-rake, and repeat until both the bounds and the margins hold (Battaglia et al. 2009 describe trimming to bounds inside the raking loop "to reduce the mean squared error (MSE) of the key outcome estimates").
- R = 5 is a common choice: flagging weights over 4 or 5 times the mean is one common procedure and "there are no strict rules" (Izrael, Battaglia and Frankel 2009; known only from a search summary by the original author). Warn above 5 × the mean; trim only if asked.
- The cap applies to the final weight relative to the mean. With unequal base weights this can trim legitimate selection weights; capping the adjustment (final / base) is the other convention.
- Zero weights stay at 0 and are not floored.
- If re-raking pulls weights back past the cap, the cap is reported as not met (the margins win). Also warn when a positive weight is under 0.01 × the mean (convention): that respondent barely counts. The remedy beyond collapsing is bounded calibration (Deville and Särndal 1992; R `survey::calibrate` with bounds, Lumley 2010), not covered here.
- Trimming trades bias for variance: report estimates with and without trimming when they differ.

## Design effect and effective sample size

- Kish design effect from unequal weighting: deff = n Σw² / (Σw)² = 1 + CV², where CV is the coefficient of variation of the weights (standard deviation with divisor n, divided by the mean). Effective sample size n_eff = (Σw)² / Σw² = n / deff.
- Also report max/min weight (Battaglia et al. 2009). It is undefined when any weight is 0: say so and count the zero weights.
- Flag deff above 2 (convention: the weighted sample is then worth half its size).
- Equal weights give deff exactly 1.
- Kish's deff covers unequal weights only. Clustering and stratification add their own design effects. It is an approximation: calibration on variables related to an outcome can reduce that outcome's variance.
- Weight quantiles use linear interpolation (R type 7): position h = (n − 1) × p in the sorted list (counting from 0); value = w[floor h] + (h − floor h) × (w[floor h + 1] − w[floor h]).

## Weighted estimates and their intervals

- Weighted share = Σw over respondents in the answer category / Σw over respondents who answered the question. If that Σw is 0, no weighted estimate exists.
- Interval: Wilson (1927) on the Kish effective n of those who answered, with z = 1.96:
  - centre = (p + z²/(2n)) / (1 + z²/n)
  - half-width = z × √(p(1 − p)/n + z²/(4n²)) / (1 + z²/n)
  - interval = centre ± half-width, clipped to 0–1.
- This is an approximation: it ignores that raking reduces variance for outcomes correlated with the weighting variables, and ignores clustering. Publication-grade standard errors need replicate weights or linearization (R `survey` package: `svydesign` + `rake` + `svymean`; Lumley 2010).
- Answers like `5 - Very likely` and `5` are one category when every answer has a numeric code; otherwise categories are the exact trimmed text (`Yes` and `YES` differ). Matching data values to target categories ignores case and spacing, but warn when spellings were merged.

## Choosing variables and targets

- Pew's experiment (Mercer, Lau and Kennedy 2018) raked opt-in samples on a core set (age, sex, education, race and ethnicity, region) and an expanded set; the choice of variables mattered more than the method. Weighting removes bias only on what it adjusts for and on outcomes related to those variables.
- Targets must describe the same population the survey claims to represent, come from a named source with a date, and use the same category definitions as the questionnaire.

## Worked checks (use to test yourself or the student's code)

**Cell weighting by hand.** 16 respondents in four gender × age cells with counts 4, 6, 2, 4; targets 20/30/25/25%. Weights = target share × 16 / cell count: 0.2 × 16/4 = 0.8; 0.3 × 16/6 = 0.8; 0.25 × 16/2 = 2.0; 0.25 × 16/4 = 1.0. Σw² = 10 × 0.64 + 2 × 4 + 4 × 1 = 18.4, so n_eff = 16²/18.4 = 13.913. If q1 = Yes for 2, 2, 1, 1 people in those cells: (1.6 + 1.6 + 2.0 + 1.0)/16 = 38.75%.

**Raking by hand, 2 × 2.** Counts F-young 30, F-old 10, M-young 20, M-old 40 (n = 100). Targets: gender F 70 / M 30; age young 45 / old 55.
- Iteration 1, gender: F total 40, M total 60. Factors 70/40 = 1.75 and 30/60 = 0.5. Weights 1.75, 1.75, 0.5, 0.5.
- Iteration 1, age: young total 30×1.75 + 20×0.5 = 62.5; old 10×1.75 + 40×0.5 = 37.5. Factors 45/62.5 = 0.72 and 55/37.5 = 1.4667. Weights 1.26, 2.5667, 0.36, 0.7333.
- Iteration 2, gender: F 63.47, M 36.53, so factors 1.1029, 0.8212 … and so on.
- Converges (within 0.01 points) by iteration 6 to weights F-young 1.321, F-old 3.036, M-young 0.268, M-old 0.616. Check: F = 30×1.321 + 10×3.036 = 70.0; young = 30×1.321 + 20×0.268 = 45.0.
- n_eff = 62.0, deff = 1.61, max/mean = 3.04. Odds ratio of the weighted table = (30×1.321 × 40×0.616)/(10×3.036 × 20×0.268) = 6.0, the same as the sample's 30×40/(10×20) = 6.

**Three-variable reference.** 200 synthetic respondents: gender 135 F / 65 M; age groups 45 / 70 / 85; region 66 / 67 / 67; targets gender 51/49, age 30/33/37, region 35/40/25 (percents). A correct raking gives (mean-1 weights): min 0.505, max 2.375, n_eff 166.6, deff 1.200; q1 = Yes 41.5% unweighted, 47.6% weighted. (This needs the original respondent file, so it is only a check for code.)

## Sources

- Battaglia, M. P., Hoaglin, D. C. & Frankel, M. R. (2009). Practical considerations in raking survey data. *Survey Practice* 2(5). doi:10.29115/SP-2009-0019.
- Bishop, Y. M. M., Fienberg, S. E. & Holland, P. W. (1975). *Discrete Multivariate Analysis*. MIT Press.
- Deville, J.-C. & Särndal, C.-E. (1992). Calibration estimators in survey sampling. *JASA* 87(418):376-382.
- Deming, W. E. & Stephan, F. F. (1940). On a least squares adjustment of a sampled frequency table when the expected marginal totals are known. *Ann Math Stat* 11(4):427-444.
- Izrael, D., Battaglia, M. P. & Frankel, M. R. (2009). Extreme survey weight adjustment as a component of sample balancing (a.k.a. raking). SAS Global Forum, paper 247-2009.
- Kish, L. (1965). *Survey Sampling*. Wiley. Kish, L. (1992). Weighting for unequal Pᵢ. *J Official Stat* 8(2):183-200.
- Kolenikov, S. (2014). Calibrating survey data using iterative proportional fitting (raking). *Stata Journal* 14(1):22-59.
- Lohr, S. L. (2010). *Sampling: Design and Analysis*, 2nd ed. Brooks/Cole.
- Lumley, T. (2010). *Complex Surveys: A Guide to Analysis Using R*. Wiley.
- Mercer, A., Lau, A. & Kennedy, C. (2018). For weighting online opt-in samples, what matters most? Pew Research Center.
- Mosteller, F. (1968). Association and estimation in contingency tables. *JASA* 63:1-28.
- Wilson, E. B. (1927). Probable inference. *JASA* 22:209-212.

These references were listed by the original skill's author; Claude has not checked them in this chat. Cite them as "as listed in the method notes" unless they can be verified.
