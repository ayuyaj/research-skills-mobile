# DAG-based confounder adjustment-set selection

Pre-specify the adjustment set from a **causal DAG** (directed acyclic graph: a diagram of arrows showing what causes what), not from a Table-1 `p<0.05` screen. A p-value screen adjusts for mediators and colliders (which *introduce* bias) and misses confounders that happen to be balanced by chance. This is the most common confounding-completeness error reviewers reject.

## The backdoor criterion (what a sufficient set must do)

A set **Z** identifies the causal effect of exposure X on outcome Y if:
1. **Z blocks every backdoor path** (every path from X to Y that starts with an arrow into X), and
2. **Z contains no descendant of X** (adjusting for something X causes is over-adjustment / collider stratification).

Three roles drive every decision:
- **Confounder (common cause)**: has a path into X *and* an X-free path to Y. **Adjust.**
- **Mediator**: lies on a directed `X → … → Y` path. **Do not adjust** (it is part of the effect you want).
- **Collider**: a node with two arrows into it (`A → C ← B`). **Do not adjust**, nor its descendants: conditioning on a collider *opens* a non-causal path (M-bias).

Because `X → Y` makes every ancestor of X also an ancestor of Y, "common cause" is **not** simply "ancestor of both". A node that affects Y *only through* X (instrument-like `A → X → Y`) is not a confounder; omitting it is not bias. A confounder needs a path to Y that does **not** pass through X.

## Step 1: Draw the DAG, then check the proposed covariates (in the chat)

Ask the student to list every arrow as `parent → child`, name the exposure and outcome, and list the covariates they plan to adjust for. Draw the DAG back as a Mermaid `flowchart LR` so they can confirm it. Then apply this check, which uses only directed reachability (following arrows). Show the working for each step.

1. **desc(X)**: every node reachable from X by following arrows forward.
2. **anc(X)**: every node from which X can be reached by following arrows forward.
3. **anc(Y)**: every node from which Y can be reached.
4. **Mediators** = desc(X) ∩ anc(Y), excluding X and Y.
5. **anc(Y) without X**: nodes that reach Y by a directed path that does **not** pass through X.
6. **Common causes** (open-backdoor confounders) = anc(X) ∩ [anc(Y) without X], minus X, Y and desc(X).
7. **Check each proposed covariate Z**, in this order:
   - Not in the DAG → `NODE_NOT_IN_DAG` (Minor).
   - In Mediators → `MEDIATOR_ADJUSTMENT` (Major): adjusting removes part of the causal effect.
   - Else in desc(X) → `DESCENDANT_ADJUSTMENT` (Major): over-adjustment.
   - Else not a common cause, has 2 or more parents, and is neither an ancestor of X nor of Y → `COLLIDER_ADJUSTMENT` (Major): can open a non-causal path (M-bias).
8. **Trusted blockers**: adjusted nodes that have at most one parent outside the adjustment set. (An adjusted node with two or more unadjusted parents is *not* trusted, because conditioning on it can join its parents.)
9. **Check each common cause C that is not adjusted**: delete the trusted blockers from the graph. If C can still reach X by a directed path, **and** can still reach Y by a directed path that avoids X, flag `CONFOUNDER_OMITTED` (Major): a backdoor path is left open.
10. **Candidate sufficient set** = all common causes from step 6. This is a valid backdoor set but **not necessarily minimal**.

Limits of this check: it uses reachability only, not full d-separation. It catches the four common errors but never certifies that a set is sufficient (a set that conditions on a descendant of a collider can still be insufficient), and it can conservatively flag a set that is in fact sufficient. Always confirm the final set with dagitty (Step 2).

### Worked test cases (expected results)

| DAG (arrows) | Adjust for | Expected |
|---|---|---|
| C→X, C→Y, X→Y (classic confounding) | C | clean |
| same | nothing | `CONFOUNDER_OMITTED` (C) |
| X→M, M→Y, X→Y (mediation) | M | `MEDIATOR_ADJUSTMENT` (M) |
| Z1→X, Z1→C, Z2→C, Z2→Y, X→Y (M-bias) | C | `COLLIDER_ADJUSTMENT` (C), and no `CONFOUNDER_OMITTED` |
| A→X, X→Y (instrument-like) | nothing | clean (A is not a confounder) |
| C→X, C→D, D→Y, X→Y (measured proxy) | D | clean: {D} blocks X←C→D→Y |
| same | nothing | `CONFOUNDER_OMITTED` (C) |
| C→X, C→D, U→D, U→Y, D→Y, X→Y (butterfly) | D | `CONFOUNDER_OMITTED` (C): adjusting D alone opens X←C→D←U→Y |

Example: DAG age→statin, age→CVD, statin→LDL, LDL→CVD, statin→CVD; adjust {age, LDL} → `MEDIATOR_ADJUSTMENT` for LDL (on statin→LDL→CVD). Candidate set: {age}.

## Step 2: Derive the minimal sufficient set with dagitty

For the **minimal** adjustment set, and to verify sufficiency by d-separation, use the validated `dagitty` package rather than hand-reasoning. Give the student this R code to run in a free browser notebook (Google Colab can run R: choose Runtime → Change runtime type → R), or paste the DAG string into the free dagitty.net web tool:

```r
install.packages("dagitty")   # once per session in Colab
library(dagitty)
g <- dagitty('dag {
  age -> statin; age -> CVD
  statin -> LDL; LDL -> CVD
  statin -> CVD
}')
exposures(g) <- "statin"; outcomes(g) <- "CVD"
adjustmentSets(g, type = "minimal")     # the minimal sufficient set(s)
adjustmentSets(g, type = "canonical")   # the all-common-causes set
isAdjustmentSet(g, c("age"))            # is the proposed set sufficient?
impliedConditionalIndependencies(g)     # testable implications (falsification)
```

`ggdag::ggdag_adjustment_set(g)` draws the DAG with the set highlighted for a supplement figure. Report the DAG (or its dagitty string) in the supplement so reviewers can audit the assumptions.

## Step 3: Report

- State the adjustment set **and its DAG-based justification** in Methods (not "covariates with p<0.05").
- Pre-specify it before looking at outcome associations.
- Plan an **extended-adjustment sensitivity** model: if a measured covariate turns out imbalanced by exposure but sits outside the adjustment set, show the primary estimate is robust to adding it.
- For unmeasured confounding that remains, report an **E-value** (how strong an unmeasured confounder would have to be to explain away the result).

## References (cite the originals)

- Greenland S, Pearl J, Robins JM. Causal diagrams for epidemiologic research. *Epidemiology* 1999.
- Textor J, van der Zander B, Gilthorpe MS, et al. Robust causal inference using directed acyclic graphs: the R package 'dagitty'. *Int J Epidemiol* 2016.
- VanderWeele TJ. Principles of confounder selection. *Eur J Epidemiol* 2019.
