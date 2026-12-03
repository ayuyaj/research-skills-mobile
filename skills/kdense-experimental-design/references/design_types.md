# Design types, pseudoreplication and sequential designs

Choosing a design structure is mostly about matching the **unit of randomization** and the **unit of replication** to the question, and respecting any nesting in the analysis.

## Completely randomized design

Units are assigned to treatments purely at random, with no blocking. Fine when units are similar and there is no identifiable nuisance factor. Analyse with one-way ANOVA or regression. If units are not similar, the nuisance variation inflates the error; block instead.

## Randomized complete block design (RCBD)

Group units into **blocks** of similar units (day, batch, litter, shelf) and randomize all treatments within each block. Every treatment appears once per block. Between-block variation is removed from the error, which sharply improves precision when blocks differ. Analyse with `treatment + block` in the model. This is the default upgrade over a completely randomized design whenever a nuisance factor exists.

## Latin square

Controls **two** nuisance factors at once with a square layout: each treatment appears exactly once in every row and every column (e.g. row = day, column = position, cell = treatment). Needs number of treatments = number of rows = number of columns, and assumes no interaction between the blocking factors and the treatment. Graeco-Latin squares extend this to three nuisance factors.

Example 3 x 3 (treatments A, B, C; rows = days, columns = positions). Randomize by shuffling rows, then columns, then which letter means which treatment.

```
        Pos1 Pos2 Pos3
Day 1    A    B    C
Day 2    B    C    A
Day 3    C    A    B
```

## Repeated measures and crossover

Each subject receives more than one condition and acts as its own control. This removes between-subject variation (usually the largest noise source), but the gain depends on within-subject correlation and carry-over assumptions; it is not automatic.

- **Repeated measures**: the same units measured under several conditions or over time.
- **Crossover**: each subject gets each treatment in sequence, with **washout** periods in between. Subjects are randomized to treatment **orders** (AB or BA; a Williams square for 3 or more treatments balances order).

Watch for:
- **Carry-over**: the previous treatment's effect lingers into the next period. Adequate washout is essential, or the design is biased.
- **Period effects**: systematic change over time (learning, tiredness, practice). Balanced orders separate period from treatment.
- **Within-subject correlation**: repeated observations are not independent; the analysis must model it (mixed model or repeated-measures ANOVA). Sample size depends on that correlation and is best found by simulation.

## Split-plot designs

Arise when some factors are **hard to change** (applied to large units) and others are **easy to change** (applied to sub-units). The hard factor is randomized to whole plots; the easy factor to subplots within each whole plot. Example: oven temperature (whole plot: cannot be reset per sample) x coating type (subplot: applied per sample). There are **two error terms**, one for whole-plot factors and one for subplot factors, and the analysis must use both. Analysing a split plot as an ordinary factorial gives wrong, usually over-confident, tests for the whole-plot factor. Recognize when a factor cannot be reset for every run.

## Cluster (group-randomized) designs

When the intervention is delivered to a group (a class's teaching method, a clinic's protocol, a village water supply), only groups can be randomized. The **cluster is the unit of randomization** and, because members are correlated, effectively the unit of replication.

- Power depends far more on the **number of clusters** than on the number of people, and on the **intraclass correlation (ICC)**: how similar members of the same cluster are (0 = no more similar than strangers, 1 = identical). Adding people to existing clusters helps much less than adding clusters.
- **Design effect** `DEFF = 1 + (m - 1) x ICC` (m = cluster size) approximates how much the variance is inflated for equal-sized clusters. Example: m = 25, ICC = 0.05 gives DEFF = 2.2, so 500 pupils carry roughly the information of 227 independent pupils. Unequal sizes need other calculations.
- Analyse with a method that accounts for clustering (mixed model with a cluster random effect, GEE, or cluster-level summaries). Treating individuals as independent is pseudoreplication.

## Nested designs and pseudoreplication

**Pseudoreplication** is treating non-independent measurements as independent replicates. Statistics cannot create independent replication that was never collected. If enough independent units exist, a mistaken analysis can be fixed by respecting the nesting; but no model rescues one independently treated unit per group.

The principle: **the replicate is whatever the treatment is independently applied and randomized to.** Measurements below that level are biological subsamples (cells in a mouse) or technical repeats. They describe that unit; they are not independent tests of the treatment.

Worked examples:
- **One dish per treatment, 50 cells imaged**: n = 1 per treatment. You need several independently treated dishes.
- **3 mice per group, 100 cells each**: n = 3, not 300. Average within mouse, or use a mixed model with mouse as a random effect.
- **One tank of fish on a diet, every fish measured**: the tank is the unit; n = number of tanks. Shared water, temperature and social effects make fish in a tank correlated.
- **One fertilizer per tray of seedlings**: the tray is the unit, not the seedling.
- **Repeated measurements over time on one subject** are nested in the subject; the subject is the replicate.

How to avoid it:
1. Identify the experimental unit: the smallest entity to which a treatment level is independently and randomly assigned. Different treatment factors in one study can have different units.
2. Replicate at that level: more independently treated units, not more measurements per unit (technical repeats still help reduce measurement noise).
3. Analyse with the nesting respected: average to the unit level, or fit a mixed model with random effects for the nesting. With few clusters, routine mixed-model or GEE tests can be unreliable; use small-sample corrections.

Report technical replicates as what they are, never as independent biological replicates.

## Sequential and adaptive designs

A fixed design commits to one sample size and one analysis at the end. Sequential and adaptive designs allow looks at the data during the study and let you stop early (for benefit, harm or futility) or modify the design. The catch: each interim look is another chance to cross the significance line by luck, so the error rate must be controlled explicitly.

**Why naive peeking fails.** Testing at alpha = 0.05 at each of several looks and stopping at the first significant result pushes the overall false-positive rate above 0.05. There is no single inflation value; it depends on the number and timing of looks. The joint procedure has to be calibrated.

**Group-sequential designs.** Pre-plan a fixed number of interim analyses (e.g. at 25%, 50%, 75% and 100% of the information) with stricter boundaries at each look:
- **Pocock**: the same strict nominal level at every look. Easier to stop early, bigger penalty at the end.
- **O'Brien-Fleming**: very strict early, relaxing towards the planned final alpha. Most popular in confirmatory trials, because the final boundary is close to 0.05 and early stopping is kept for dramatic effects.
- **Alpha-spending (Lan-DeMets)**: defines how much alpha is "spent" as information accrues, so the number and timing of looks can vary under a pre-specified plan. Never add extra looks because a result is "nearly significant".

Stopping reasons: **efficacy** (crosses the upper boundary), **futility** (unlikely ever to reach significance), **harm** (safety boundary crossed). The maximum sample size is a little larger than a fixed design; the expected size is usually smaller. Report both.

Boundary values come from dedicated software (for example the R packages gsDesign or rpact) or from simulating the whole procedure many times. Do not invent boundary numbers.

**Adaptive designs** change the design at an interim under a pre-specified plan:
- **Sample-size re-estimation** using a nuisance parameter (e.g. the variance), without unblinding the treatment effect.
- **Adaptive randomization**: shift allocation towards the better arm, or to improve balance.
- **Drop-the-loser / arm selection**: start with several doses and drop poor ones.
- **Adaptive enrichment**: narrow enrolment to a subgroup that seems to benefit.

Two non-negotiables: **pre-specify** the adaptation rule and error control before the study, and **validate by simulation** that the whole procedure keeps the false-positive rate and gives acceptable power, bias and sample sizes.

Checklist: number and timing of looks; boundary family; futility rule; maximum and expected sample size; pre-registered stopping rules; an independent data monitoring committee for human trials; end-to-end simulation. For a school project with cheap, fixed data, a fixed design is almost always better.
