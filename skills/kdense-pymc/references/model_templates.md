# Colab templates for PyMC

Open a new Google Colab notebook in the phone's browser and run the cells in order. Colab often has PyMC and ArviZ already; if `import pymc` fails, run a cell containing `%pip -q install pymc arviz` first, then restart the runtime. Short runs test that code works; real conclusions need full runs that pass the diagnostics.

## Cell 1: imports and version switch

```python
import numpy as np, pandas as pd
import pymc as pm, arviz as az
import matplotlib.pyplot as plt
print("PyMC", pm.__version__, "| ArviZ", az.__version__)
AZ1 = int(az.__version__.split(".")[0]) >= 1          # ArviZ 1.x changed several names
CI = {"ci_prob": 0.95} if AZ1 else {"hdi_prob": 0.95}

def ppc_plot(idata, group="posterior"):
    if AZ1:
        return az.plot_ppc_dist(idata, group=group + "_predictive" if group == "prior" else "posterior_predictive", num_samples=30)
    return az.plot_ppc(idata, group=group, num_pp_samples=30)
```

## Cell 2: diagnostic checker (same rules as the original helper)

```python
def check_diagnostics(idata, var_names=None, ess_threshold=400, rhat_threshold=1.01,
                      max_treedepth=None, bfmi_threshold=0.3):
    issues = []
    n_chains = idata.posterior.sizes["chain"]
    if n_chains < 2:
        issues.append("insufficient_chains (need >= 2, prefer 4)")
    s = az.summary(idata, var_names=var_names, kind="diagnostics")
    cols = [c for c in ["r_hat", "ess_bulk", "ess_tail"] if c in s]
    if s[cols].isna().any().any():
        issues.append("nonfinite_diagnostics (NaN is a failure, not a pass)")
    if (s["r_hat"] > rhat_threshold).any():
        issues.append(f"convergence: r_hat > {rhat_threshold} for {list(s.index[s['r_hat'] > rhat_threshold])}")
    low = s[(s["ess_bulk"] < ess_threshold) | (s["ess_tail"] < ess_threshold)]
    if len(low):
        issues.append(f"low_ess (< {ess_threshold}) for {list(low.index)}")
    st = getattr(idata, "sample_stats", None)
    if st is None or "diverging" not in st:
        issues.append("divergence statistics unavailable (unknown, not zero)")
    else:
        n_div = int(st["diverging"].sum())
        if n_div:
            issues.append(f"divergences: {n_div}")
        if "reached_max_treedepth" in st and bool(st["reached_max_treedepth"].any()):
            issues.append("max_treedepth reached")
        elif max_treedepth is not None and "tree_depth" in st and bool((st["tree_depth"] >= max_treedepth).any()):
            issues.append("max_treedepth reached")
        try:
            bfmi = np.asarray(az.bfmi(idata))
            if not np.isfinite(bfmi).all():
                issues.append("nonfinite_bfmi")
            elif (bfmi < bfmi_threshold).any():
                issues.append(f"low_bfmi (< {bfmi_threshold}): {bfmi.round(2)}")
        except Exception as e:
            issues.append(f"bfmi unavailable: {e}")
    print(s.round(3))
    print("ISSUES:" if issues else "No screening issues (this does not prove convergence).")
    for i in issues:
        print(" -", i)
    return issues
```

## Cell 3: linear regression (full workflow)

```python
rng = np.random.default_rng(7)
x = np.linspace(-1, 1, 30)                       # replace with your predictor
y = 0.5 + 1.2 * x + rng.normal(0, 0.3, len(x))   # replace with your outcome

x_mean, x_sd = x.mean(), x.std()                 # scaling fitted on training data only
xs = (x - x_mean) / x_sd

with pm.Model(coords={"obs_id": np.arange(len(y))}) as model:
    x_data = pm.Data("x", xs, dims="obs_id")
    alpha = pm.Normal("alpha", 0, sigma=1)        # choose prior scales in the units of y
    beta = pm.Normal("beta", 0, sigma=1)
    sigma = pm.HalfNormal("sigma", sigma=1)
    mu = pm.Deterministic("mu", alpha + beta * x_data, dims="obs_id")
    pm.Normal("y_obs", mu, sigma=sigma, observed=y, shape=x_data.shape[0], dims="obs_id")
    prior = pm.sample_prior_predictive(random_seed=7)

ppc_plot(prior, group="prior"); plt.show()        # STOP and judge: are these plausible data?

with model:
    idata = pm.sample(draws=1000, tune=1000, chains=4, cores=1, nuts_sampler="pymc",
                      target_accept=0.9, random_seed=7)
    pm.compute_log_likelihood(idata)
    pm.sample_posterior_predictive(idata, extend_inferencedata=True, random_seed=8)

check_diagnostics(idata, var_names=["alpha", "beta", "sigma"])
print(az.summary(idata, var_names=["alpha", "beta", "sigma"], **CI))
az.plot_trace(idata, var_names=["alpha", "beta", "sigma"]); plt.show()
ppc_plot(idata); plt.show()

# Coefficients on the original x scale: beta_orig = beta / x_sd ; alpha_orig = alpha - beta * x_mean / x_sd
post = idata.posterior
beta_orig = post["beta"] / x_sd
print("slope per original unit:", float(beta_orig.mean()), az.hdi(beta_orig, **({"prob": 0.95} if AZ1 else {"hdi_prob": 0.95})))

# Predictions for new x values (mu = mean, y_obs = new observations incl. noise)
x_new = np.array([-0.5, 0.0, 0.5, 1.5])
with model:
    pm.set_data({"x": (x_new - x_mean) / x_sd}, coords={"obs_id": np.arange(len(x_new))})
    pred = pm.sample_posterior_predictive(idata, var_names=["mu", "y_obs"], predictions=True, random_seed=9)
    pm.set_data({"x": xs}, coords={"obs_id": np.arange(len(y))})   # restore training data
print(pred.predictions["y_obs"].mean(("chain", "draw")).values)
```

Note: 1.5 is outside the observed x range; predictions there are extrapolation and carry no protection against misspecification.

## Cell 4: hierarchical (multilevel) model with existing- and new-group predictions

```python
rng = np.random.default_rng(42)
n_groups, n_per = 6, 12
group_names = [f"group_{i}" for i in range(n_groups)]
groups = np.repeat(np.arange(n_groups), n_per)          # integer group index per row
x = rng.normal(size=len(groups))
y = rng.normal(1, .6, n_groups)[groups] + rng.normal(1.5, .3, n_groups)[groups] * x + rng.normal(0, .5, len(x))

with pm.Model(coords={"groups": group_names, "obs": np.arange(len(y))}) as hmodel:
    x_d = pm.Data("X_data", x, dims="obs")
    g_d = pm.Data("groups_data", groups, dims="obs")
    mu_alpha = pm.Normal("mu_alpha", 0, sigma=5); sigma_alpha = pm.HalfNormal("sigma_alpha", 2)
    mu_beta = pm.Normal("mu_beta", 0, sigma=2);   sigma_beta = pm.HalfNormal("sigma_beta", 1)
    a_off = pm.Normal("alpha_offset", 0, 1, dims="groups")   # non-centred: helps weakly informed groups
    b_off = pm.Normal("beta_offset", 0, 1, dims="groups")
    alpha = pm.Deterministic("alpha", mu_alpha + sigma_alpha * a_off, dims="groups")
    beta = pm.Deterministic("beta", mu_beta + sigma_beta * b_off, dims="groups")
    sigma = pm.HalfNormal("sigma", 1)
    pm.Normal("y_obs", alpha[g_d] + beta[g_d] * x_d, sigma=sigma, observed=y, shape=x_d.shape[0], dims="obs")
    hidata = pm.sample(1000, tune=1000, chains=4, cores=1, nuts_sampler="pymc", target_accept=0.95, random_seed=42)
    pm.compute_log_likelihood(hidata)
    pm.sample_posterior_predictive(hidata, extend_inferencedata=True, random_seed=43)

check_diagnostics(hidata, var_names=["mu_alpha", "sigma_alpha", "mu_beta", "sigma_beta", "sigma"])
print("Six groups only weakly constrain the group scales: check prior sensitivity.")

def predict_new_group(idata, x_new, seed=42):
    """One unseen group: draw its effects once per posterior draw, reuse for all its rows, then add noise."""
    r = np.random.default_rng(seed); p = idata.posterior
    a = p["mu_alpha"].values + p["sigma_alpha"].values * r.normal(size=p["mu_alpha"].shape)
    b = p["mu_beta"].values + p["sigma_beta"].values * r.normal(size=p["mu_beta"].shape)
    mean = a[..., None] + b[..., None] * np.asarray(x_new)
    return mean, mean + p["sigma"].values[..., None] * r.normal(size=mean.shape)

mean_new, y_new = predict_new_group(hidata, [-1.0, 0.0, 1.0])
print("new-group 95% intervals:", np.percentile(y_new.reshape(-1, 3), [2.5, 97.5], axis=0).round(2))
```

This model assumes independent group intercepts and slopes; for correlated effects use an `LKJCholeskyCov` prior. If divergences appear, compare centred and non-centred versions; non-centring is not always better (strongly informed groups may prefer centred).

## Other likelihoods (fragments)

```python
# Binary outcome (logistic); check priors on the probability scale
pm.Bernoulli("y", logit_p=alpha + pm.math.dot(X, beta), observed=y_obs)
# Counts; use NegativeBinomial("y", mu=..., alpha=...) if overdispersed (variance = mu + mu^2/alpha)
pm.Poisson("y", mu=pm.math.exp(alpha + pm.math.dot(X, beta)), observed=y_obs)
# Robust continuous outcome
pm.StudentT("y", nu=nu, mu=mu, sigma=sigma, observed=y_obs)
# AR time series (independent Normal coefficients do not enforce stationarity)
pm.AR("y", rho=rho, sigma=sigma, init_dist=pm.Normal.dist(0, sigma), observed=y_obs)
```

Wide Normal priors (e.g. sigma = 10) on log or logit coefficients imply extreme rates or probabilities; run a prior predictive check.

## Model comparison

```python
models = {"linear": idata_linear, "robust": idata_robust}   # same y, same rows, both with log_likelihood
for name, d in models.items():
    loo = az.loo(d, var_name="y_obs", pointwise=True)
    print(name, "ELPD", round(float(loo.elpd if AZ1 else loo.elpd_loo), 1),
          "| Pareto-k above good_k:", int((np.asarray(loo.pareto_k) > getattr(loo, "good_k", 0.7)).sum()))
print(az.compare(models, var_name="y_obs"))   # elpd_diff 0 = best; weight = stacking weight, not model probability
```

Model averaging for predictions: pick a model at random with probability equal to its weight, then take a full predictive draw from that model; repeat. Do not average paired draws across models.

## Variational inference (fast approximation)

```python
with model:
    approx = pm.fit(n=10000, method="advi", random_seed=42)
    vi_draws = approx.sample(1000, random_seed=43)
# Compare key quantities with the MCMC result; ADVI can underestimate uncertainty and miss modes.
```

## Saving

```python
idata.to_netcdf("posterior.nc")   # draws and data only; keep the model code, priors, seeds and versions alongside
```
