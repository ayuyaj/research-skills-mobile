# Workflow details: distributions, data handling, sampling and reporting

## Choosing distributions

**Likelihood (how the data are generated)**
- Continuous outcome: Normal; Student-t for robustness to outliers. Scale the noise prior to the outcome's units.
- Counts: Poisson when variance is about equal to the mean; NegativeBinomial for overdispersion (variance = mu + mu^2/alpha). Check what actually produces zeros before adding zero-inflation or a hurdle; many zeros alone do not justify it. In zero-inflated models `psi` is the weight on the ordinary count part, not the probability of a structural zero.
- Binary: Bernoulli with `logit_p`; check that priors give plausible probabilities, especially if one predictor perfectly separates the outcomes.
- Censored data (values recorded at a limit) use `pm.Censored`; truncated data (values outside limits never recorded) use `pm.Truncated`. They are different.

**Priors**
| Parameter type | Common choices | Notes |
|---|---|---|
| Unbounded (means, coefficients) | Normal, StudentT | Scale in real units; Normal(0, 10) is not automatically weak |
| Scales / SDs | HalfNormal, Exponential, Gamma, HalfStudentT | HalfNormal's sigma is the underlying Normal scale, not its SD |
| Probabilities | Beta, Uniform(0, 1) | |
| Positive multiplicative | LogNormal, Gamma | Gamma `beta` is a rate; InverseGamma `beta` is a scale |
| Covariance / correlation | LKJCholeskyCov (or LKJCorr for correlations only) | eta = 1 is uniform over correlation matrices |

Use `dims` with `coords` for readable named dimensions (they label axes; they do not align arithmetic automatically), or `shape` for vectors. Prefer keyword arguments.

## Data handling

**Scaling**: estimate means and SDs inside the training data, keep them, and apply the same values to new data. Do not blindly standardize binary or categorical codes or exposure offsets. Standardizing does not remove collinearity. Back-transform: for `x_scaled = (x - x_mean) / x_scale`, `beta_original = beta_scaled / x_scale` and `alpha_original = alpha_scaled - sum(beta_scaled x x_mean / x_scale)` (outcome unchanged). Scaling the outcome too changes the meaning of prior scales.

**Data containers**: `pm.Data` can change values and length (not the number of dimensions). Tie the likelihood's length to the predictor's shape, supply new coordinates when a dimension changes length, and update all containers that share a dimension in one `pm.set_data` call. Restore the training data before recomputing training likelihoods.

**Missing predictors**: `pm.Data` rejects NaN. Model missing values explicitly (e.g. give them their own prior and assemble the full array with `pytensor.tensor.set_subtensor`). A simple independent Normal imputation is only an illustration; real predictors may need joint models or missing-not-at-random mechanisms. NaNs in `observed` can trigger automatic imputation; inspect the resulting variables before LOO. Missing outcomes are not extra observations.

**Hierarchical models**: check group IDs map to the same integer positions in training and prediction. Existing groups use their own posteriors; new groups integrate over the population distribution. Reuse one sampled new-group effect across all rows of that group, then add observation noise separately. Using only population means omits between-group uncertainty.

**Mixtures**: swapping component labels can leave the likelihood unchanged (label switching), so raw component means and R-hat can mislead; use justified ordering constraints or label-invariant quantities.

## Sampling settings

- `draws` is per chain; `tune` (warm-up) is extra and discarded. Choose counts from diagnostics and the precision needed, not as acceptance criteria.
- Set `chains` and `cores` explicitly (on Colab, `cores=1` avoids multiprocessing problems).
- `nuts_sampler="pymc"` forces the built-in sampler; alternatives (nutpie, numpyro, blackjax) need extra packages and fully continuous models.
- A seed allows replay in the same environment; it does not guarantee identical results across versions. Record versions.
- Higher `target_accept` (e.g. 0.9 to 0.99) reduces integration error but cannot fix an unidentifiable model.
- Non-centred parameterization often helps weakly informed hierarchical effects; centred can be better when groups have lots of data. Never "non-centre" by putting parameter-dependent transformed data in `observed` (that drops the Jacobian).
- QR decomposition can reduce predictor correlation but changes what the priors mean unless transformed consistently.
- Discrete latent variables: marginalize when possible; otherwise compound steps (NUTS for continuous, a Gibbs-type or Metropolis step for discrete). HMC diagnostics may then be missing.
- Sequential Monte Carlo (`pm.sample_smc`) can handle difficult multimodal targets; its marginal-likelihood estimate needs proper priors and repeated runs.

## Diagnostics in more depth

- R-hat needs several independent chains; values near 1 (at most 1.01) are a screen, not proof. Chains can agree and still miss a mode.
- ESS in `az.summary` is pooled across chains. 400 is a screening floor; rare-event probabilities need far more.
- Divergences: look at where they occur (pair plots), posterior correlations and scale priors. Their absence does not prove good exploration.
- Energy plot: the marginal and transition energy distributions should overlap; BFMI below about 0.3 merits investigation.
- Prior predictive checks test what the assumptions imply; posterior predictive checks reveal misfit. Neither proves identifiability or generalization. A `Potential` term is ignored by forward sampling, so custom likelihoods need a generative version for meaningful predictive checks.

## Held-out scoring

- PSIS-LOO approximates leaving out one observation. If the real goal is predicting new groups or future periods, use grouped or time-block cross-validation instead.
- For K-fold: split by the independent unit; fit scaling only on training folds; set both predictor and outcome containers to the held-out fold (the outcome must be a `pm.Data` container), compute the held-out log-likelihood without overwriting the training one, then restore.
- Combine draws with log-mean-exp: `log p(y_i) = logsumexp(log_lik_i over draws) - log(number of draws)`, then sum over held-out units. Never average or sum log-likelihoods over draws. For a held-out group, first sum within the group for each draw, then log-mean-exp.

## Reporting

State the likelihood and parameterization, priors with units, scaling, missing-data and dependence handling, chains, tuning and draws, sampler and package versions, seeds, interval type and probability (do not call an equal-tailed interval an HDI), diagnostic results including failed checks, prior sensitivity, posterior predictive discrepancies, and how model comparison was done. Keep the model code with any saved posterior file; the file holds draws, not the model.
