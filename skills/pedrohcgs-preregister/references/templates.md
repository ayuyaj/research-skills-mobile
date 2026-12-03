# Preregistration templates

Use only the section for the chosen style. Keep the MUST / SHOULD / MAY flag after each heading. Replace anything not supplied by the student with `[CLARIFY: <specific question>]` (MUST) or leave it out (MAY).

## Header (all styles)

```markdown
# Preregistration: <study title>
**Authors:** <names>   **Date:** YYYY-MM-DD   **Version:** 1.0
**Style:** <OSF | AsPredicted | AEA RCT Registry>
**Source of this plan:** <e.g. project proposal of 2026-02-10, teacher-approved>
```

## OSF style

```markdown
## 1. Hypotheses [MUST]
H1: <directional statement, e.g. "Students who sleep ≥ 8 h score higher on the reaction-time test than students who sleep < 6 h.">
H2: …

## 2. Design [MUST]
- Type: <experiment | quasi-experiment | observational | survey>
- Conditions / groups: <list>
- Randomization: <unit and method, or "not randomized">
- Blinding: <who does not know the condition> [SHOULD]

## 3. Sampling Plan [MUST]
- Data collection status: <not started | started but outcomes not looked at>
- Population and recruitment: <who, where, how>
- Target N: <number>, justified by: <power analysis | resource limit | rule of thumb>
- Stopping rule: <when collection stops>

## 4. Variables [MUST]
- Manipulated variables: <…>
- Measured outcome(s): <name, how measured, units>
- Covariates (other variables recorded and used): <…> [SHOULD]
- Indices (scores combined from several items): <how built> [MAY]

## 5. Analysis Plan [MUST]
- Primary test for each hypothesis: <named estimator, outcome, predictors, one/two-sided>
- Standard errors: <e.g. cluster-robust by class> [SHOULD]
- Secondary analyses: <…> [MAY]

## 6. Inference Criteria [MUST]
- Alpha: <0.05, two-sided>; multiple-testing correction: <Bonferroni / Holm / none, and why>
- What counts as support for H1: <e.g. coefficient positive and p < .05>

## 7. Data Exclusions [MUST]
- <concrete rules decided now, e.g. "exclude participants who fail the attention check">

## 8. Missing Data Handling [SHOULD]
- <e.g. complete-case analysis; report how many cases dropped>

## 9. Exploratory Analyses [MAY]
- <clearly labelled as exploratory; not confirmatory tests>

## 10. Other [MAY]
- <anything else: ethics approval, pilot results without outcome data, deviations policy>
```

## AsPredicted style (9 fields)

```markdown
1) Have any data been collected for this study already? [MUST]
   <No, no data have been collected | It's complicated: …>
2) What's the main question being asked or hypothesis being tested? [MUST]
   <one directional hypothesis>
3) Describe the key dependent variable(s) specifying how they will be measured. [MUST]
4) How many and which conditions will participants be assigned to? [MUST]
5) Specify exactly which analyses you will conduct to examine the main question/hypothesis. [MUST]
6) Describe exactly how outliers will be defined and handled, and your precise rule(s) for excluding observations. [MUST]
7) How many observations will be collected or what will determine sample size? [MUST]
   <number and stopping rule; no "as many as possible">
8) Anything else you would like to pre-register? (e.g., secondary analyses, variables collected for exploratory purposes, unusual analyses planned?) [MAY]
9) Name (a name for the study, not the paper title) [MUST]
```

## AEA RCT Registry style

```markdown
## Intervention [MUST]
- What the treatment group receives, start and end dates of the intervention: <…>

## Outcomes [MUST]
- Primary outcome(s): <name, measurement, timing>
- Secondary outcome(s): <…> [SHOULD]

## Primary hypotheses [MUST]
- <directional statements>

## Experimental design [MUST]
- Sample target N: <individuals>; clusters: <number and type>
- Eligibility: <who can take part>
- Randomization unit: <individual | class | school | village>
- Randomization method: <e.g. computer random number generator, stratified by school> 
- Treatment arms and sizes: <…>

## Ethics (IRB) approval [MUST]
- <approving body and approval number, or [CLARIFY: IRB approval number]>

## Trial dates [MUST]
- Intervention start / end, data collection end: <…>

## Power calculation [SHOULD for the form; expected by reviewers]
- <MDE table row and methods paragraph, see below>

## Pre-analysis plan [MAY]
- <attached document: analysis plan, estimator, exclusions, multiple-testing>

## Status [MUST]
- <not yet started | ongoing | completed>
```

## Power section (for any style)

If the student has not done a power analysis, offer one. Compute with the formulas below (use a code tool if available; otherwise show the working):

- SE = σ · √( DEFF / (P(1 − P)·N) ), DEFF = 1 + (m − 1)·ρ for clustered designs (1 otherwise).
- MDE = (z₁₋α/₂ + z₁₋β) · SE; with α = 0.05 two-sided and power 0.80 the multiplier is 2.80 (3.24 for power 0.90).
- Required N = 7.84 · σ² · DEFF / (P(1 − P) · Δ²) for α = 0.05, power 0.80.

Do not invent the outcome SD or the ICC; ask where they come from (pilot, earlier study, published paper).

Paragraph to paste:

> Assuming a baseline outcome mean of <m0> (SD <sd>), 1:1 allocation, and a two-sided
> test at α = 0.05, a total sample of <N> [<J> clusters of <m>, ICC = <ρ>] yields 80%
> power to detect a minimum effect of <Δ> (<d> SD).

## Common [CLARIFY] prompts

| Missing | Placeholder |
|---|---|
| Direction of hypothesis | `[CLARIFY: do you expect the treatment group to score higher or lower?]` |
| Estimator | `[CLARIFY: which test will you use for H1, e.g. two-sample t-test or OLS with controls?]` |
| Sample size | `[CLARIFY: target N or stopping rule]` |
| Exclusions | `[CLARIFY: which responses will you exclude, and by what exact rule?]` |
| Clustering | `[CLARIFY: you randomize whole classes but analyse students; will you use cluster-robust standard errors?]` |
| Ethics | `[CLARIFY: ethics/IRB approval body and number, or school permission]` |
