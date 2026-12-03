---
name: kdense-pymc
description: Helps plan, write, check and interpret Bayesian models built with the PyMC library, including regression and hierarchical (multilevel) models, MCMC sampling, prior and posterior predictive checks, convergence diagnostics and PSIS-LOO model comparison. Use when a student wants to fit a Bayesian model, choose priors, understand or debug PyMC code, or interpret ArviZ output such as R-hat, ESS, divergences or LOO tables. Code runs in Google Colab; the chat explains, reviews and interprets.
license: Apache-2.0
---

# PyMC Bayesian Modeling

Helps a student build a Bayesian model (a model that combines prior beliefs with data to give a probability distribution, the posterior, for each unknown quantity), run it with PyMC in a free browser notebook, and check whether the results can be trusted. Claude explains the choices, writes and reviews the code, and interprets the output the student pastes back.

## What to give me

- The question and the data: what is being predicted or estimated, the variables and their units, how rows are grouped (classes, sites, repeated measures), and roughly how many rows. Paste a small table or describe the columns.
- Any prior knowledge about plausible values (e.g. "plant height is usually 5 to 30 cm").
- If you already have code or output: paste the code, the `az.summary` table, warnings, or a photo or screenshot of the plots.

Ask for missing information one question at a time, starting with what one row of data represents.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the model structure, the priors, what counts as an adequate check). Code runs in Google Colab (a free notebook in the phone's browser, nothing installed on the phone); PyMC is installed in the first cell. If a code or analysis tool is available in this chat, it may be used for small calculations, but do not claim to have run PyMC unless you actually did. Never invent posterior summaries, diagnostics or LOO numbers; interpret only output the student pastes or that was really computed.

### Workflow

1. **Define the target and the predictive unit.** What quantity is to be estimated (the estimand), and what does "new data" mean: another measurement, a new person or group, or a future time period? Keep units, missing-data assumptions and grouping. Any scaling (e.g. standardizing x) is fitted on training data only; reject constant columns.
2. **Build a generative model** (a description of how the data could have been produced) with priors calibrated to real units and named dimensions. Before sampling, check that the likelihood's support matches the data (e.g. counts are non-negative whole numbers), the starting log-probability is finite, the design has full rank, and there are no symmetries (e.g. swappable mixture labels). Distribution choices are in [references/workflow_details.md](references/workflow_details.md).
3. **Prior predictive check.** Simulate data from the priors alone and look at domain-relevant summaries. Are the implied values plausible (no negative heights, no 500% probabilities)? A very wide prior is not automatically harmless.
4. **Fit** several independent chains (at least 4) with explicit seeds, forcing the PyMC sampler (`nuts_sampler="pymc"`) for reproducibility.
5. **Diagnose** with the checklist below. Fix geometry and parameterization before simply drawing more samples. A clean screen does not prove convergence.
6. **Posterior predictive check.** Simulate replicated data from the fitted model and compare with features that matter: spread, tails, zeros, group differences, time dependence. A good in-sample match is not external validation.
7. **Sensitivity and recovery.** Refit with other plausible priors; simulate data with known parameters and check the model recovers them. Weakly informed scales, correlated parameters, separated logistic data or label switching can survive good diagnostics. A proper prior can make a posterior finite without the data identifying the parameters.
8. **Predict** with the training transformation, keeping new-data predictions separate from in-sample checks. Distinguish uncertainty about the mean (`mu`) from predictions of new observations (`y_obs`, which adds noise). For a brand-new group, draw a new group effect from the population distribution once per posterior draw and reuse it for all rows of that group.

Ready-to-run templates (linear regression, hierarchical model, other likelihoods, model comparison, the diagnostic checker) are in [references/model_templates.md](references/model_templates.md).

### Diagnostic checklist (apply to pasted output)

From `az.summary` and the sampler statistics, flag:
- **Too few chains**: fewer than 2 makes R-hat meaningless; use at least 4.
- **Non-finite diagnostics**: any NaN R-hat or ESS is a failure, not a pass (also constant parameters).
- **Convergence**: rank-normalized R-hat above 1.01 for any reported parameter.
- **Low ESS** (effective sample size: how many independent draws the chains are worth): bulk or tail ESS below 400 (pooled across chains). This is a screening floor, not a precision guarantee; extreme probabilities or tail quantities need more.
- **MCSE** (Monte Carlo standard error) too large for the precision of the quantity being reported.
- **Divergences**: any divergent transitions need explanation and repair (reparameterize, e.g. non-centred hierarchical effects; better-scaled priors; higher `target_accept`). There is no acceptable non-zero quota. Missing sampler statistics mean "unknown", not "zero divergences".
- **Max tree depth**: transitions hitting the configured limit (check the recorded flag, not the largest observed depth).
- **Energy / BFMI** below about 0.3: investigate; in energy plots look for overlap of the two distributions.
- Then look at trace and rank plots (chains should mix and look alike) and pair plots for strong correlations or funnels.

Explain each flag in plain words, give its likely cause, and propose a specific fix in the code.

### Model comparison rules

- Compute the pointwise log-likelihood while the model holds the training data.
- Compare with PSIS-LOO: higher ELPD (expected log predictive density) is better for that predictive target. In ArviZ tables, `elpd_diff` is relative to the best model (0 = best).
- Only compare models fitted to identical outcomes, row order, scale and predictive unit. Transformed outcomes need the Jacobian correction.
- Check Pareto-k values against the `good_k` threshold reported by ArviZ (about 0.7 for typical sample sizes); high values need refits or K-fold validation. Switching to WAIC is not a fix.
- A difference small relative to its standard error does not identify a single best model.
- Stacking weights are predictive combination weights, not probabilities that a model is true. To average predictions, sample a model by its weight and then a draw from that model; never average paired draws.
- ELPD is not a Bayes factor and is not evidence for a causal mechanism.

### Inference choices

- Default: NUTS (the PyMC MCMC sampler). Discrete parameters: marginalize them if possible, or use compound steps.
- Variational inference (`pm.fit`, ADVI) is a fast approximation that can miss modes and underestimate uncertainty; compare with MCMC on a feasible version. R-hat or ESS on its draws says nothing about its accuracy.
- `pm.find_MAP` gives a single local peak, not uncertainty; do not use it to start NUTS.
- Version awareness: ask the student to print `pm.__version__` and `az.__version__`. ArviZ 1.x uses `ci_prob` and `plot_ppc_dist`; ArviZ 0.x uses `hdi_prob` and `plot_ppc`. PyMC 6 returns a `DataTree`; older versions return `InferenceData`. Adjust code to the installed versions.

## Output

Depending on the request:
- **Plan**: estimand, predictive unit, likelihood, priors with units and justification, checks to run.
- **Code**: a complete Colab notebook in fenced Python blocks, cell by cell, with comments.
- **Interpretation of pasted output**:

```markdown
| Parameter | Mean | 95% interval (type) | R-hat | ESS bulk / tail | Flag |
Diagnostics verdict: pass / investigate / fail, with reasons
What the posterior says in plain words (units, uncertainty)
Posterior predictive check: what matches, what does not
Next step: specific fix or check
```

- **Write-up**: likelihood, priors and units, chains, tuning and draws, sampler and versions, interval type and probability, diagnostics, sensitivity checks and predictive discrepancies. Call intervals credible intervals.

## Limits of the phone version

The original ran PyMC locally with runnable linear and hierarchical template scripts and two helper modules (diagnostic checker with plot report, model comparison and averaging). PyMC cannot run inside the chat: here the templates become Colab code, the helpers' thresholds become a checklist Claude applies to pasted output, and plots are read from screenshots the student shares.
