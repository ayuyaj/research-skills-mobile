# Worked example: a 4-attribute immigration conjoint

An end-to-end illustration: **attribute table → power calculation anchored on the SESOI → pre-analysis plan tiers**. Numbers are illustrative, based on Schuessler and Freitag (2020) and Stefanelli and Lukac (2020). Not a template to copy; adapt to the student's theory and literature.

## 1. Question and DGP

*Theory:* voters in high-immigration democracies weigh prospective immigrants on economic contribution, cultural compatibility and legal status.

*Estimand (Lundberg, Johnson & Stewart 2021):* population-average AMCE of each attribute level on the probability of being chosen for admission, over a uniform randomization distribution, with a secondary target-distribution AMCE (De la Cuesta, Egami & Imai 2022).

## 2. Attribute table

Forced-choice paired conjoint, 2 profiles per task, 7 tasks per respondent. Reference level in bold.

| # | Attribute | Levels (reference first) | L |
|---|---|---|---|
| 1 | Country of origin | **Germany** / Mexico / Syria / Philippines | 4 |
| 2 | Occupation | **Software developer** / Nurse / Construction worker / Unemployed | 4 |
| 3 | Language ability | **Fluent in host language** / Conversational / Limited | 3 |
| 4 | Legal status | **Documented with visa** / Asylum seeker / Undocumented | 3 |

Notes:
- Attribute order randomized once per respondent (Stantcheva 2023).
- No hard restrictions; odd combinations (e.g. "undocumented software developer from Germany") kept, following Bansak and Jenke (2025).
- A repeated task is added at the end with left/right reversed, to estimate reliability (Clayton et al. 2023).

## 3. Power calculation

**SESOI:** 0.04 (a 4-percentage-point AMCE). The median published AMCE is about 0.05 and the median non-significant one about 0.02 (Stefanelli & Lukac 2020), so 0.04 is near the floor of meaningful effects.

**Formula:** SE ≈ √(Var(Y) × L / N_eff), with Var(Y) = 0.25 for forced choice and L = 4 (largest attribute).

**Target:** SE ≈ 0.013, so 0.04 is about 3 standard errors (about 80% power, two-sided, α = 0.05).

**Solve for N_eff:**
0.013² = 0.000169 ≈ 0.25 × 4 / N_eff
N_eff ≈ 1 / 0.000169 ≈ 5,917 profile evaluations.

Each respondent gives 7 tasks × 2 profiles = 14 evaluations, so 5,917 / 14 ≈ 423 respondents for main effects. Rounding up for clustering losses and the discarded repeated task: **target about 600 respondents**.

**Interaction budget:** a confirmatory 2×2 interaction (Occupation "Unemployed" vs reference × Legal status "Undocumented" vs reference) needs about twice the N_eff, since the SE grows by about √2. So **about 1,200 respondents** if the interaction is confirmatory.

**Cross-checks:**
- N_eff at 600 respondents = 600 × 14 = 8,400, well above the ~3,000 rule-of-thumb floor.
- Confirm with a `cjpowR` simulation (run in R elsewhere).
- Optional: a `DeclareDesign` pass to check the estimator against other target distributions and simulate the multiple-testing correction when no effects are real.

## 4. Pre-analysis plan tiers

| Tier | Specification | Rationale |
|---|---|---|
| Primary (locked) | AMCE of each of the 4 attributes on forced choice, uniform distribution, Benjamini-Hochberg correction across the AMCE family | Core claims; pre-specification controls false positives (Liu & Shiraito 2023; Gelman & Loken 2014; Simmons, Nelson & Simonsohn 2011) |
| Primary (locked) | AMCE of "Undocumented" vs "Documented with visa" is negative with magnitude ≥ 0.04 | Directional hypothesis on legal status |
| Secondary (conditional) | If the "Unemployed" AMCE is significant and negative, estimate the Occupation × Legal status AMIE with `FindIt::CausalANOVA()` (Egami & Imai 2019) | Interaction tested only after main-effect detection; needs the 1,200 budget if run regardless |
| Secondary (conditional) | Marginal means (Leeper, Hobolt & Tilley 2020) by pre-registered respondent ideology tertiles | Subgroup comparison as robustness |
| Secondary | Target-distribution AMCE weighted to the census immigrant-stock distribution via `factorEx` | External-validity version of the primary estimand |
| Exploratory | `cjbart` IMCE heterogeneity scan (Robinson & Duch 2024); `CRTConjoint` factor tests (Ham, Imai & Janson 2024) | Hypothesis-generating unless moderators were pre-registered |
| Exploratory | Nested marginal means for a veto on Legal status (Dill, Howlett & Müller-Crepon 2024) | Checks whether a veto attribute dominates the others |
