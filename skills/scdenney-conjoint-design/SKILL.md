---
name: scdenney-conjoint-design
description: Designs and critiques conjoint and factorial-vignette survey experiments, covering attribute tables and randomization rules, effective sample size and power, treatment realism, choosing between AMCE, marginal-mean and interaction (AMIE) estimands, forced-choice versus rating outcomes, and pre-analysis plan tiers. Use when the student is planning a conjoint, drafting or checking an attribute table, asking how many respondents or tasks are needed, whether to report AMCEs or marginal means, or how to test interactions.
license: CC-BY-NC-4.0
---

# Conjoint Experiment Designer

Helps plan a conjoint experiment: a survey where people repeatedly choose between (or rate) profiles, such as two candidates or two immigrants, whose features are shuffled at random. Because each feature is randomized separately, you can estimate how much each feature changes people's choices. This skill checks the design, works out how many respondents are needed, and says which results to report and how to read them.

## What to give me

- The research question and the theory: which feature's effect you care about and why.
- A draft attribute table if you have one (attributes, their levels, which level is the reference), pasted as text or a table, or a photo.
- Practical limits: how many respondents you can get, how many tasks each person can do, choice or rating, and where the survey runs.
- Optionally, any published conjoints on the same topic, for effect-size benchmarks.

Ask for missing items one at a time, starting with the theory.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (attributes, levels, estimands, sample size). A short glossary is at the end; explain each term the first time it is used.

Start the worked example in [references/worked-example.md](references/worked-example.md) if the student wants to see the whole pipeline (attribute table → power → pre-analysis plan tiers) before designing their own.

### 1. Is a conjoint the right design?

- **State the data-generating process (DGP) first:** which part of the bundled profile carries the causal effect of interest, and what respondents are assumed to do when combining or separating information. The attribute table follows from this ("why → if-then" reasoning).
- **When it is the wrong tool:** (a) the question is about one treatment dimension only (a simple vignette experiment is enough); (b) attributes can't be randomized independently without making incoherent profiles; (c) the mechanism works through an overall impression rather than feature-by-feature evaluation (Sniderman 2018).
- **Converting a between-subjects vignette** that has confounds: a conjoint (a) holds other features constant by independent randomization, (b) forces concrete content, (c) gains power from repeated measurements per person, and (d) allows interaction effects.

### 2. Attribute architecture

- **Independence:** randomize every attribute independently so each effect is identified.
- **Order:** randomize attribute order once per respondent, not per task (Stantcheva 2023), unless theory needs a fixed logical order.
- **D-optimal or constrained designs:** consider them when possible combinations are many relative to the sample (Auspurg & Hinz 2015; Stantcheva 2023).
- **Density:** response quality held up to 30 tasks (Bansak et al. 2018) and across many attributes (Bansak et al. 2021); stability up to about 10 attributes has been reported (Stefanelli & Lukac 2020). Also judge how complex the levels are, not just how many.
- **Nesting:** linking levels (e.g. origin countries nested within policy domain) is fine when theoretically justified, the main attributes stay fully randomized, and you accept that nested attributes can't be cleanly separated from their parent.
- **Restrictions on odd combinations** are a judgment call. Eye-tracking shows odd combinations have small, inconsistent effects (Bansak & Jenke 2025), so decide on statistical, substantive and theoretical grounds, e.g. whether the randomization should mirror a real-world distribution (De la Cuesta, Egami & Imai 2022). Document every restriction in the pre-analysis plan.
- **Medium specificity:** levels "fully described but not overly described" (Sniderman 2018). Neither "a policy that helps the economy" nor "a $2.3B infrastructure bill for Route 95 in Pennsylvania".

### 3. Power and error logic

Do the arithmetic in the chat. If a code or analysis tool is available, use it; otherwise work it out step by step and show the working.

- **Effective N:** N_eff = respondents × tasks × profiles per task. Respondents and tasks are not interchangeable: answers from one person are correlated, so adding respondents helps more than adding tasks (Stefanelli & Lukac 2020).
- **Quick formula:** SE(AMCE) ≈ √(Var(Y) × L / N_eff), where L is the attribute's number of levels (Schuessler & Freitag 2020). For forced choice, Var(Y) ≈ 0.25. For about 80% power at α = 0.05 (two-sided), the smallest effect of interest should be about 2.8 standard errors.
- **Interactions:** in the balanced 2-level × 2-level case the interaction SE is about √2 times the main-effect SE, so interactions need roughly twice the sample; more with more levels. Budget for this if interaction hypotheses are confirmatory.
- **Benchmarks:** published AMCEs usually range 0.02–0.10 (2–10 percentage points), median about 0.05; above 0.15 is rare (Stefanelli & Lukac 2020). Use these to set the SESOI when there are no prior data.
- **Cohen's d doesn't apply:** AMCEs are in percentage points of choice probability, not standard deviations.
- **Minimum detectable effect (MDE):** power the hardest contrast (the attribute with most levels and the smallest expected effect), and check the MDE sits within the range of plausible AMCEs.
- **Levels cost power:** going from 4 to 5 levels cuts the sample per level by about 20%. Add a level only when theory needs it.
- **Danger zone (rule of thumb):** below about 3,000 effective profile evaluations, designs risk being underpowered for typical AMCEs (0.02–0.05). This comes from plugging median benchmarks into the formula, not from a study. Below it, report what effects can be detected.
- **Type S and Type M errors** (wrong sign, exaggerated size) grow as power falls (Gelman & Carlin 2014). At α = .05: at 50% power a significant estimate overstates the true effect about 1.4×; at 17% power about 2.5× with about 1 in 110 wrong-signed; at 8% power about 4.8× and 1 in 11. Base design on plausible effects from prior conjoints or theory, not a noisy pilot estimate.
- **Multiple testing:** with many AMCEs, a typical analysis finds at least one "significant" effect in over 90% of runs even when nothing is real (Liu & Shiraito 2023; Gelman & Loken 2014; Simmons, Nelson & Simonsohn 2011). Pre-specify a correction: Bonferroni (strictest), Benjamini-Hochberg (controls false discovery rate, most lenient), or adaptive shrinkage (balanced; preferred in Liu & Shiraito's simulations). Report corrected and uncorrected results for confirmatory hypotheses.
- **Fixed sample (hard-to-reach groups):** a compromise power analysis balancing Type I and II errors can justify α above 0.05 (Lakens 2025).
- **Simulation tools** the student can run later in R (free in a browser via Posit Cloud or Google Colab with an R runtime): `cjpowR` (Freitag 2021) for power curves; `DeclareDesign` (Blair, Cooper, Coppock & Humphreys 2019) for a declare-diagnose-redesign check. Claude can write the code; the student runs it and pastes results back.

### 4. Treatment validation and realism

- **Experimental vs mundane realism:** looking like real life (mundane) is neither necessary nor sufficient; what matters is whether the task creates the intended psychological state (experimental realism) (Druckman 2022).
- **Attention and salience:** a survey narrows what people consider (inflating effect sizes) and can distort which attributes stand out (sometimes flipping signs) (Fu & Li 2024). Ask whether the table forces attention to features people would ignore in real life.
- **Access, attention, processing:** check respondents can see, read, and correctly interpret each attribute. Attention checks and comprehension probes cover the first two; pilots and cognitive interviews cover the third (Druckman 2022).
- **Names as cues:** names and countries carry extra associations; pilot-test them.
- **Practice task** before the conjoint block reduces learning effects.
- **Repeated task for reliability:** repeat the first task at the end with left/right swapped. This estimates intra-respondent reliability (about 77% agreement on average across Clayton et al. 2023's replications) and enables bias-corrected estimates (R package `projoint`). It costs one task and cannot be added after fielding.

### 5. Estimands and estimation

- **Estimand first:** define the unit-level quantity, target population and aggregation before choosing an estimator (Lundberg, Johnson & Stewart 2021). State the reference level for every attribute.
- **SESOI:** for every confirmatory hypothesis, state the smallest percentage-point change in choice probability that would matter, justified from prior conjoints, theory or policy relevance (Lakens 2025).
- **AMCE** (Hainmueller, Hopkins & Yamamoto 2014): baseline model Y_itj = α_i + β(Attributes_tj) + ε_itj with respondent fixed effects and standard errors clustered by respondent. The AMCE depends on the distribution of the other attributes, usually uniform randomization, which may not match the real world; for a real-world target distribution use design-based weighting (e.g. `factorEx`).
- **No majority claims from AMCEs:** an AMCE mixes direction and intensity of preferences, so "voters prefer X" does not follow from a significant AMCE (Abramson, Koçak & Magazinnik 2022; Ganter 2023). Valid readings: a change in expected vote share over the experimenter's contest distribution, a Borda-rule winner, or an average of individual ideal points. For majoritarian targets use the bounding and structural approaches of those papers and Treger (2025).
- **Marginal means (MMs):** also report the probability a profile is chosen when a level is shown, averaged over everything else. MMs show absolute support and are the right basis for subgroup comparisons (Leeper, Hobolt & Tilley 2020).
- **Subgroups:** compare groups with MMs and differences in MMs; differences in conditional AMCEs depend on the reference level and can flip sign. A pooled model with group × attribute interactions gives the formal test.
- **Interactions via AMIE:** product terms in a dummy-coded regression change with the reference category (Egami & Imai 2019). Use AMIE(a, b) = ACE(a, b) − AME(a) − AME(b), which doesn't depend on the baseline. In R: `FindIt::CausalANOVA()` with `nway = 2` (or 3), `cv.CausalANOVA()` to choose the regularization cost (1-SE rule), and `AMIE()` for specific combinations; present AMIE matrices. AMIEs are for interactions among randomized attributes, not attribute × respondent characteristic.
- **Respondent heterogeneity without pre-set moderators:**
  - BART via `cjbart` (Robinson & Duch 2024): `cjbart()` then `IMCE()` gives individual-level effects. A tight distribution centred on the AMCE suggests homogeneity; multimodal, skewed or spanning zero means real heterogeneity. Report the AMCE with the IMCE standard deviation, individual IMCEs with credible intervals, and `het_vimp()` for moderator importance. Reliable with 500+ respondents.
  - Bayesian mixture of regularized regressions (Goplerud, Imai & Pashley 2025) when interpretable respondent clusters and their predictors are the target.
  - Both are exploratory unless moderators and directions were pre-registered.
- **Configural claims** ("the effect of X depends on the whole bundle"): pick one focal attribute and treat the rest as a context vector x. The estimand θ(x) is the focal effect at context x; θ(x_Max) and θ(x_Min) bound its range (Gosciak, Molitor & Lundberg 2026). In ordinary data, θ(x) = Pr(chosen | focal = A, x) − Pr(chosen | focal = B, x) from cell means with respondent-clustered SEs (cells can be thin). Pre-register the focal attribute and any coarsening.
- **Assumption-free factor tests:** the conditional randomization test (`CRTConjoint`; Ham, Imai & Janson 2024) checks whether a factor matters in any way, including through interactions, and tests profile-order, carryover and fatigue assumptions. Key when a narrow AMCE interval contains zero: that shows a weak marginal effect, not necessarily a weak total effect.
- **Vetoes (lexicographic preferences):** if theory predicts people always reject profiles with some level, AMCEs and MMs can mislead. Use nested marginal means (Dill, Howlett & Müller-Crepon 2024; `cjRank`).
- **Predicted nulls:** use equivalence testing (TOST) with a pre-specified range in AMCE units, not a non-significant p-value (Lakens 2025).
- **Sensitivity checks:** repeat models on the rating outcome; vary reference categories; with and without respondent fixed effects; estimates by task number (fatigue); a "stress test" with more extreme levels if ceiling or floor effects appear. Report how estimates shift across AMCE, MM and rating-based estimands (Treger 2025).

### 6. Design variants

- **Forced choice vs rating:** default to forced choice as primary with ratings as a robustness check; paired-choice designs predicted a real Swiss referendum better than ratings (Hainmueller et al. 2015; Stantcheva 2023).
- **Electoral caveat:** forced choice assumes no abstention or blank votes, causing bias (Visconti & Yang 2024). Where people would plausibly abstain, consider "abstain" and "blank" options (see also Miller & Ziegler 2024), or report ratings alongside.
- **Factorial vignettes:** attributes written as short paragraphs instead of tables add realism and can reduce social desirability bias because features are "hidden in stories" (Auspurg & Hinz 2015; Stantcheva 2023). The evidence that tables reduce such bias is mixed across attributes (Horiuchi, Markovich & Yamamoto 2022). Check every combination reads coherently.
- **Adaptive focal/context conjoint** (Gosciak, Molitor & Lundberg 2026): within a pair, hold context identical so profiles differ only on the focal attribute; phases are warm-up (uniform), adaptive Thompson sampling toward x_Max and x_Min, then validation at the two chosen contexts (which avoids the winner's curse). Costs: one pair per respondent (their replication needed about 10,000 respondents versus about 1,000 for a standard conjoint); two interchangeable signals per context value; a small context space (8–32 cells), which means heavy coarsening that must be justified. Use only for a configural claim with a budget of about 5,000+ respondents; standard survey platforms such as Qualtrics don't support it without custom infrastructure. Otherwise keep the standard design and use cell means.

### 7. Pre-analysis plan (PAP) tiers and reporting

- **Tiers:** (a) locked primary tests; (b) conditional tests run only if stated conditions hold (e.g. "if the main effect is significant, test these interactions"); (c) exploratory analyses labelled hypothesis-generating.
- **Cross-attribute comparisons** (e.g. gender vs education) are meaningful only if their levels span comparable ranges; AMCEs change with the levels chosen.
- **Reporting standards:** APSA experimental standards, JARS and DA-RT. Report the attribute list, randomization scheme, restrictions, sample flow, estimator, standard errors, weights and replication materials.

### Quality checks

Run through these before finishing and mark each yes / no / not applicable with a one-line reason:

- [ ] **DGP and fit:** DGP stated; conjoint (not a single-dimension vignette) justified?
- [ ] **Independence and order:** levels randomized independently; order randomized per respondent?
- [ ] **Restrictions and nesting:** documented and justified on statistical, theoretical or target-distribution grounds, not assumed burden?
- [ ] **Power:** hardest contrast powered; respondents prioritized over tasks; MDE checked against benchmarks; confirmatory interactions budgeted (~2× in the 2×2 case)?
- [ ] **SESOI and baselines:** smallest meaningful AMCE justified per hypothesis; every reference level stated?
- [ ] **Treatment validation:** levels piloted for access, attention and interpretation?
- [ ] **Reliability:** repeated, order-reversed task included?
- [ ] **Estimands:** AMCE's marginalizing distribution documented and compared to the real world; MMs reported; subgroup contrasts on MMs?
- [ ] **No majority claims** from AMCEs, or bounds applied?
- [ ] **Interactions:** theory-driven and estimated as AMIEs?
- [ ] **Heterogeneity:** method stated; labelled confirmatory or exploratory?
- [ ] **Configural claims:** θ(x_Max) and θ(x_Min) reported, or an adaptive design considered with its costs justified?
- [ ] **Vetoes:** nested marginal means if vetoes are predicted?
- [ ] **Assumption tests:** CRT tests of order, carryover and fatigue planned?
- [ ] **Multiple testing:** correction pre-specified?
- [ ] **Outcome and format:** primary DV named, others as robustness; forced vs unforced choice considered for elections; vignette-vs-table trade-off justified; vignettes coherent for all combinations?
- [ ] **PAP tiers:** locked, conditional and exploratory separated?

Never invent effect sizes, published estimates or citations. The references above come from the original skill; if the student needs a full reference or a number from a paper, say so and, if web search is available, look it up; otherwise mark it for the student to check.

## Output

Depending on the request, return:

1. **Design review**: a table of problems found (section, issue, why it matters, fix), then the quality-check list.
2. **Attribute table** in markdown: `# | Attribute | Levels (reference first, in bold) | L`, with notes on order randomization, restrictions and the repeated task.
3. **Power calculation**: SESOI and its justification, the formula with numbers substituted, N_eff, respondents needed for main effects and for any confirmatory interaction, and a check against the ~3,000 floor.
4. **PAP tier table**: `Tier | Specification | Rationale`.
5. **Analysis code** (on request): R code in a fenced block using the packages named above, with a note that the student runs it elsewhere (e.g. Posit Cloud or Google Colab) and pastes the output back for interpretation.

## Limits of the phone version

The original pointed to sibling skills (hypothesis building, pre-registration writing, methods reporting, conjoint diagnostics and cleaning) and to an adaptive-design deployment repository. Here those cross-references are folded into the steps or dropped, and simulation-based power checks or estimation in R happen outside the chat with code Claude writes.

## Glossary

- **AMCE** (average marginal component effect): average change in the chance a profile is chosen when one attribute moves from its reference level to another level.
- **MM** (marginal mean): average chance a profile is chosen when a given level is shown.
- **AMIE** (average marginal interaction effect): the extra effect of two levels together beyond their separate effects.
- **SESOI**: smallest effect size of interest. **MDE**: minimum detectable effect. **SE**: standard error.
- **PAP**: pre-analysis plan, written and registered before data collection.
- **Forced choice**: the respondent must pick one profile. **LPM**: linear probability model.
