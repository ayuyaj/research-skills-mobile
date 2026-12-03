---
name: kdense-experimental-design
description: Designs experiments and studies before any data is collected, choosing a design, randomizing, blocking and laying out treatment combinations so the results can be interpreted. Use when a student is planning an investigation, asks how to assign subjects or samples to groups, mentions controls, randomization, blocking, factorial designs, testing several factors, crossover or repeated measures, group (cluster) randomization, plate or batch layouts, replicates versus pseudoreplication, or interim looks at the data. Also for informal requests like "how should I set up this experiment" or "how do I avoid confounding". Not for analysing data already collected.
license: MIT
---

# Experimental Design

Helps plan an experiment before any data is collected: who or what gets which treatment, what is kept the same, what is varied, and in what pattern, so the results can actually answer the question. No analysis can rescue a confounded or pseudoreplicated design afterwards, so this is about getting the structure right first.

## What to give me

- The research question, in a sentence or two (pasted or typed).
- What you will measure (the response, e.g. plant height, reaction time, test score).
- What you will change on purpose (the factors or treatments) and their levels (e.g. 3 light levels).
- What gets the treatment (the units: plants, pots, students, classes, petri dishes) and how many you can afford.
- Anything that might get in the way: different days, batches, people, positions, equipment.

If something is missing, ask for it one question at a time, starting with the unit and the response.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which design, how many units, which nuisance factors to block on).

The three ideas behind almost every good design (Fisher's principles):
- **Randomization**: assign treatments by chance so that hidden differences between units (confounders: other things that could explain the result) balance out on average. This is what lets you say the treatment caused the effect.
- **Replication**: repeat the treatment on several independent units so you can see how much results vary. The most common fatal error is **pseudoreplication**: counting repeated measurements on the same unit as if they were independent replicates.
- **Blocking (local control)**: group similar units (same day, batch, shelf, class) and randomize within each group, so that nuisance variation is removed from the noise.

### Steps

1. **State the question, the unit and the response.** What is randomized? What is measured? What is one truly independent replicate? Write these down first; everything else follows.
2. **Identify the experimental unit**: the smallest thing to which a treatment level is independently and randomly assigned. Measurements below that level (cells in a dish, fish in a tank, repeated readings) describe that unit; they are not extra replicates.
3. **List nuisance factors** (day, batch, site, person, position, equipment, reagent bottle). For each, decide: block on it, stratify on it, or at least randomize across it and record it. Rule of thumb: "Block what you can, randomize what you cannot."
4. **Pick the design** with the decision tree below. Details for each design are in [references/design_types.md](references/design_types.md) and [references/factorial_and_doe.md](references/factorial_and_doe.md).
5. **Choose controls and blinding** (see below).
6. **Decide replication at the correct level.** For the number needed, a power calculation is a separate step; give a rough guide if asked, and say it is rough.
7. **Generate the layout**: the allocation schedule (who gets what) or the design matrix (which factor settings in each run). Use the procedures in [references/randomization_and_layouts.md](references/randomization_and_layouts.md). If a code or analysis tool is available in this chat, use it with a recorded seed (a number that makes the random shuffle repeatable). Otherwise, either give the student the ready-to-run Python code from that file (it runs in Google Colab in a phone browser, nothing to install on the phone) or walk them through a physical method (numbered slips from a hat, dice, a random number app). Do not present a shuffle you made up "in your head" as truly random; say it is only illustrative.
8. **Randomize run order and positions** within the design's restrictions (within blocks, within whole plots), so factors do not line up with time, warm-up or drift.
9. **Run the layout checks** (below) on the schedule or matrix.
10. **Document**: design, seed or method, block sizes, strata, the schedule itself, and the planned analysis. Pre-specify the analysis; it must include block, stratum, cluster and nesting terms.
11. **Match the analysis to the design**: blocks, strata, clusters and nesting must appear in the model (e.g. "treatment + block"; a mixed model with a random effect for each mouse; cluster-level analysis).

### Choosing a design

```
What are you trying to learn?
|
+- Compare a few set conditions (A vs B vs C)?
|   +- Units independent, maybe one known nuisance factor (day, batch, site)?
|   |     -> COMPLETELY RANDOMIZED (no nuisance) or RANDOMIZED BLOCK design
|   +- Each unit can get every condition in turn (with a washout gap)?
|   |     -> CROSSOVER / REPEATED-MEASURES (watch carry-over and correlation)
|   +- You can only assign whole groups (classes, schools, clinics)?
|         -> CLUSTER-RANDOMIZED (the group is the unit)
|
+- Screen MANY factors (5+) to find the few that matter?
|     -> FRACTIONAL FACTORIAL or PLACKETT-BURMAN screening design
|
+- Measure main effects AND interactions of a handful of factors?
|     -> FULL 2^k FACTORIAL
|
+- Find the settings that give the BEST response (curves matter)?
|     -> RESPONSE-SURFACE design: central composite or Box-Behnken
|
+- Explore a computer simulation over a continuous space?
      -> SPACE-FILLING design: Latin hypercube
```

Two hard-to-change and easy-to-change factors together (one oven temperature per batch, coatings per sample) means a **split-plot** design. Two nuisance factors at once (day and position) with equal numbers of treatments, rows and columns suggests a **Latin square**.

### Controls and blinding

Match the control to the threat being ruled out:
- **Untreated or standard control**: separates the treatment effect from time.
- **Vehicle or sham control**: separates the active ingredient from the delivery (the solvent, the handling, the injection).
- **Positive control**: something known to produce the effect, to show the method can detect one at all.
- **Concurrent, not historical**: run controls at the same time; old results bring back time confounding.

Blinding stops expectations biasing results. Single-blind: the subject does not know the group. Double-blind: neither subject nor experimenter knows. At minimum, whoever measures the outcome should not know the group. Allocation concealment (the person enrolling cannot foresee the next assignment) is separate from blinding: the seed and future schedule must not be in the hands of whoever recruits.

### The mistakes that ruin studies

These are structural; they cannot be fixed in analysis, only in design. Check every plan against all eight.

1. **Pseudoreplication.** 3 mice with 100 cells each is n = 3 (mice), not 300, for a treatment given to the mouse. One dish per treatment with 50 cells imaged is n = 1 per treatment. One tank of fish on a diet is n = 1 tank. Replicate at the level the treatment is randomized; analyse with the nesting respected (average per unit, or a mixed model).
2. **Confounding with a nuisance variable.** All treatment samples on Monday and all controls on Tuesday confounds treatment with day. Randomize across, or block on, every nuisance factor you can name.
3. **No or broken randomization.** Convenience assignment (first to arrive gets the treatment, healthiest plants go in group A) lets confounders in. Use a recorded random schedule and follow it.
4. **No proper control.** Without a concurrent control (and a vehicle or sham, and blinding where relevant) the treatment effect cannot be separated from time, placebo or handling.
5. **Batch effects mistaken for real effects.** Never let batch line up with condition; spread every condition across every batch, and include a reference sample in each batch.
6. **Edge or position effects.** Outer wells of a plate, the window side of a shelf, the end of a bench differ. Randomize or block positions; do not put all controls in one column or one spot.
7. **Aliasing ignored in fractional designs.** A low-resolution fraction mixes up main effects with interactions; know the alias structure before concluding a factor "has no effect".
8. **Optimizing without curvature.** A two-level factorial cannot find a best setting in the middle of the range; use a response-surface design.

### Layout checks (apply to every schedule or design matrix)

- **Roster**: every unit ID appears exactly once; no missing or duplicate IDs; labels are not blank.
- **Arms**: at least 2 arms, all distinct; ratio entries are positive whole numbers.
- **Block size** is a multiple of the ratio total (1:1 needs 2, 4, 6...; 2:1 needs 3, 6, 9...). Balance is exact only at complete-block boundaries; check the final, partial block of each stratum separately.
- **Stratified**: count arms within each stratum, not only overall. Too many strata leave strata too small to balance.
- **Clusters**: one row per cluster; cluster IDs unique; the cluster, not the person, gets the arm.
- **Factor ranges**: each continuous factor has exactly two finite levels with low < high. For a central composite design, list each factor's actual min and max: the default "circumscribed" version puts axial points outside the low/high range. If those are hard physical limits, use the "inscribed" or "faced" version and recheck. Never clip out-of-range runs; that breaks the design.
- **Replication for error**: a single run of every combination (or one centre point) gives no estimate of pure error. Plan independent replicate runs or several centre points.
- **Run order** is randomized only within allowed groups (blocks, whole plots, batches); keep block IDs in the table.
- **Nuisance alignment**: no condition sits entirely in one day, batch, position, person or instrument.

### Sequential and adaptive designs

Looking at results partway and stopping the first time p < 0.05 inflates false positives. If the student wants interim looks, explain group-sequential designs (Pocock, O'Brien-Fleming, alpha-spending), futility stopping and adaptive designs from [references/design_types.md](references/design_types.md), insist that rules are fixed in advance, and say the boundaries need specialist software or simulation; do not invent boundary values.

Never invent data, results, effect sizes or citations. If the student asks for a typical value (e.g. an intraclass correlation), say where it would come from and mark any number you give as an assumption to check.

## Output

```markdown
# Experimental design plan: [short title]

## Question, unit and response
- Question: ...
- Experimental unit (what gets the treatment): ...
- Response (what is measured, units, when): ...
- Independent replicate = ...; subsamples / repeated measures: ...

## Nuisance factors
| Factor | Plan (block / stratify / randomize and record) | Why |

## Design
- Type: [e.g. randomized complete block, 3 treatments x 4 blocks]
- Why this design: ...
- Controls: ...  Blinding: ...

## Layout
[allocation table or design matrix in real units, with block, run order and position columns;
 or the code / physical method that will produce it, with the seed or method recorded]

## Layout checks
- [x] / [ ] each check from the list, with a note for any that fail

## Planned analysis
[model including treatment, block/stratum/cluster terms and nesting]

## Risks and open decisions
- ...
```

If the app can create files, offer the allocation table or design matrix as a downloadable .csv as well.

## Limits of the phone version

The original generated allocation schedules and design matrices with bundled Python helpers (seeded block, stratified and cluster randomization; full, fractional, Plackett-Burman, central composite, Box-Behnken and Latin hypercube designs). Here Claude builds small layouts in the chat with a code tool if one is turned on, gives ready-to-run Python for Google Colab, or uses a physical randomization method. Interim boundary calculations still need dedicated software.
