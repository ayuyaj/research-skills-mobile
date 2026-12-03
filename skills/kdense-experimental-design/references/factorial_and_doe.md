# Factorial designs and design of experiments (DOE)

When several factors might affect a response, changing **one factor at a time (OFAT)** wastes runs and cannot see **interactions** (when the effect of A depends on the level of B; common in real systems). Factorial designs vary factors together, so each effect is estimated from all the data.

Coding: each two-level factor is written as -1 (low) and +1 (high). To convert back to real units: `real = mid + coded x half`, where `mid = (low + high) / 2` and `half = (high - low) / 2`.

## Full factorial (2^k)

Runs every combination of k factors at two levels. Estimates all k main effects and all 2^k - k - 1 interactions.

- Runs = 2^k: 8 for 3 factors, 16 for 4, 32 for 5. Practical up to about 5 factors.
- With one run per combination, the model with every effect is **saturated**: no degrees of freedom are left to estimate error. Replicate independently, or decide in advance which higher-order interactions to assume are zero, before claiming significance.
- For factors with more than two levels (e.g. catalyst A, B, C), list every combination: runs = product of the level counts, which grows fast.
- **Centre points** (all factors at their midpoint) give a cheap check for curvature: if the centre response differs from the average of the corners, a straight-line model is not enough and a response-surface design is needed. Centre points check overall curvature; they cannot tell which factor curves.

2^3 example in coded units (A = temperature 20/60 C, B = concentration 1/10 mM, C = pH 6/8):

| Std order | A | B | C |
|---|---|---|---|
| 1 | -1 | -1 | -1 |
| 2 | +1 | -1 | -1 |
| 3 | -1 | +1 | -1 |
| 4 | +1 | +1 | -1 |
| 5 | -1 | -1 | +1 |
| 6 | +1 | -1 | +1 |
| 7 | -1 | +1 | +1 |
| 8 | +1 | +1 | +1 |

Run them in a random order, not this standard order. Main effect of A = (mean of runs with A = +1) - (mean of runs with A = -1). Interaction AB: multiply the A and B columns to get a +/- column and compute the same difference.

## Fractional factorial (2^(k-p))

When k is large, most high-order interactions are small (the **sparsity-of-effects** principle). A fractional factorial runs a chosen fraction (1/2, 1/4...) of the full design.

- Build it by writing a full factorial in some of the factors and defining the others with **generators**. Example: 4 factors in 8 runs: write the 2^3 for A, B, C, then set D = A x B x C (generator "a b c abc"; defining relation I = ABCD; resolution IV).
- The price is **aliasing**: some effects become indistinguishable. With I = ABCD: A is aliased with BCD, AB with CD, AC with BD, AD with BC. Multiply an effect by the defining word (letters squared cancel) to find its alias.

## Resolution and aliasing

| Resolution | What is mixed up | Interpretation |
|---|---|---|
| III | main effects with 2-factor interactions | Screening only; a "significant" main effect might be an interaction |
| IV | main effects clear of 2-factor interactions, but 2-factor interactions mixed with each other | Main effects are fine if 3-factor interactions are negligible |
| V | main effects and 2-factor interactions clear of each other | Separation assumes 3-factor and higher are negligible |

Resolution = length of the shortest word in the defining relation. Always state it and list the aliases before interpreting. Concluding "factor C has no effect" is unsafe if C is aliased with a real interaction that cancels it. If in doubt, pick a higher-resolution generator (more runs) or add a **fold-over** (rerun the design with signs flipped) to de-alias.

## Screening designs (Plackett-Burman)

To find the vital few out of many factors (5, 10, 20+), estimate main effects only, as cheaply as possible.
- **Plackett-Burman**: runs = the next multiple of 4 above k (e.g. 12 runs for up to 11 factors). Resolution III: 2-factor interactions are partly mixed into main effects. Use for triage, then study the few important factors with a full or higher-resolution factorial.
- The 12-run design: take the row `+ + - + + + - - - + -`, make 11 rows by shifting it one place to the right each time (cyclically), then add a final row of all minus signs. Assign one column per factor; unused columns can estimate noise.
- Some software only supports run counts like 8, 12, 16, 20, 24, 32, 40...; check what the chosen tool can build before budgeting.

Screen first, optimize later. Do not try to learn interactions and find the optimum in one cheap design.

## Response-surface designs

Two-level designs fit only flat (linear plus interaction) models; they cannot find a best setting in the middle of the range. To fit a curve (quadratic) and optimize, use:

- **Central composite design (CCD)**: a 2^k factorial + centre points + axial ("star") points at distance alpha from the centre along each axis. The axial points add the levels needed for curvature.
  - **Circumscribed** (classic): axial points sit **outside** the low/high box, so actual settings exceed the stated range. For a rotatable design, alpha = (2^k)^(1/4): 1.414 for 2 factors, 1.682 for 3.
  - **Inscribed**: the whole design is shrunk so axial points sit at the stated limits; corners move inside.
  - **Faced**: alpha = 1, axial points on the faces of the box; three levels per factor.
  - If the stated range is a hard physical or safety limit, use inscribed or faced. Never clip out-of-range runs.
- **Box-Behnken** (3 or more factors): for each pair of factors, a 2^2 at +/-1 with all other factors at 0, plus centre points. It avoids the all-low or all-high corners, useful when those are unsafe or impossible. It is not always smaller: for 5 factors it has 40 non-centre runs, more than a half-fraction CCD with 26.
- One centre run gives no pure-error estimate. Plan several independent centre runs (e.g. 3 to 6) and check that the quadratic model can be fitted (enough distinct runs: a full quadratic in k factors has (k + 1)(k + 2)/2 terms).
- If a CCD is run in separate blocks (factorial block, axial block), keep a block column and randomize only within each block.

Typical workflow: screen, then factorial (find the important factors and the rough region), then response surface (model curvature, locate the optimum), often moving the region between steps (path of steepest ascent).

## Space-filling designs (computer experiments)

For simulations, where even coverage of a many-dimensional input space matters:
- **Latin hypercube**: split each factor's range into n equal bins and sample each bin exactly once, arranging points to spread out ("maximin"). Good coverage with few points; the usual input design for building a surrogate model. It is not by itself a sensitivity-analysis design. Random simulations may still need repeated seeds.

## Choosing a design

| Goal | Factors | Design |
|---|---|---|
| Screen many factors | 5 to 20+ | Plackett-Burman or resolution III fraction |
| Main effects plus some interactions, few runs | 4 to 8 | Resolution IV or V fraction |
| All effects and interactions | 2 to 5 | Full 2^k factorial |
| Several categorical levels | few | Full factorial with level lists |
| Find the best setting (curvature) | 2 to 5 | Central composite or Box-Behnken |
| Cover a simulation's input space | any | Latin hypercube |

For physical experiments, randomize run order within the allowed blocks so factors do not line up with drift (warm-up, reagent ageing, tiredness).
