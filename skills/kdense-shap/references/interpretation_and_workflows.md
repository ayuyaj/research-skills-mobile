# Interpretation, theory and workflows

## The additive explanation

For one output and one row x:

```text
f_explained(x) = base_value + sum over features i of phi_i(x)
```

`f_explained` is the exact output chosen (prediction, probability, log-odds, loss); `base_value` is the expected output under the explainer's reference game (the average over the background); `phi_i` is feature i's attribution. In code: `explanation.base_values + explanation.values.sum(axis=1)`. The equation only means something when the units are known: a raw margin, probability, log loss and logit are different quantities.

## Shapley values as a game

Treat features as players and v(S) as the value of a coalition S of features. Feature i's Shapley value averages its marginal contribution over all orderings:

```text
phi_i = sum over S not containing i of  |S|! (|F| - |S| - 1)! / |F|!  x  [ v(S with i) - v(S) ]
```

The hard part in machine learning is defining v(S), because a model needs all inputs. The masker and background decide how hidden features are filled in.

Small worked example to teach the idea (two features, A and B): v(none) = 10, v(A) = 16, v(B) = 12, v(A,B) = 20. Order A then B: A adds 6, B adds 4. Order B then A: B adds 2, A adds 8. Averages: phi_A = 7, phi_B = 3; 10 + 7 + 3 = 20, the full prediction.

**Axioms** (classic Shapley): efficiency (values sum to the payoff difference), symmetry (interchangeable players get equal credit), dummy (a player that never contributes gets zero), additivity (values for combined games add). SHAP paper properties: local accuracy (the explanation reconstructs the output), missingness, consistency (if a feature's contribution grows in every coalition, its attribution does not fall). These are mathematical allocation properties. They do not mean ethical or legal fairness, causal correctness, robustness to data shift, truth of the model, or stability under another background or masker. Do not call SHAP values "fair" except in this narrow axiom sense.

## The game is part of the result

- **Marginal / interventional**: v(S) = average over background of f(x_S, X_rest). Clear reference population, keeps the dummy property for direct model use, easy to apply. But it can evaluate unrealistic combinations and depends on the background; "interventional" in the setting name does not make the result a causal effect.
- **Conditional**: v(S) = E[f(X) given X_S = x_S]. Stays closer to real data, uses dependence. But conditional distributions must be estimated, unused features can get credit, dependence can be mistaken for causation, and estimates are unstable in sparse regions.
- **Partitioned**: only coalitions compatible with a hierarchy; gives Owen values. Respects groups and reduces arbitrary competition between related features, but the hierarchy is an assumption.

There is no single "the SHAP value" without naming the game.

## Baseline

The base value is the reference-game expectation. It is not automatically the overall target mean, the model intercept, the class prevalence, a "neutral" person, or a decision threshold. Different backgrounds can change base values, signs of local attributions, global rankings and cohort comparisons. Treat background sensitivity as part of the analysis, not just a runtime setting.

## Output scale

SHAP values are in the additive scale chosen: target units for regression, log-odds for a binary tree margin, probability, per-row log loss, or a transformed output. A force plot's `link="logit"` changes labels only. For probability-scale additivity with supported trees, set `TreeExplainer(model_output="probability", feature_perturbation="interventional", data=...)`. Never compare mean absolute SHAP across models or outputs on different scales. If a regression target was log-transformed, the values are in log-target units unless the explained function reverses the transform; either label units accurately, explain the back-transformed prediction with a model-agnostic explainer, or show both and explain why they differ.

## Local and global

Local: phi_i(x) for one row. Global mean absolute attribution: the average of |phi_i(x)| over rows. It discards direction, depends on which rows were evaluated, is not predictive performance and is not a causal effect size. Mean signed attribution can cancel out opposite effects; look at the distribution (beeswarm) before summarizing.

## Exact versus approximate

Tree SHAP is exact for the selected tree game; Linear SHAP is closed form; ExactExplainer enumerates (small inputs); PermutationExplainer averages forward and reverse orderings; KernelExplainer estimates by weighted regression; DeepExplainer uses DeepLIFT-style rules over background samples; GradientExplainer uses expected gradients; PartitionExplainer uses a hierarchy. "Exact" always means exact for a specified output, background, masker and game.

## Interactions

Tree SHAP can split attribution into a symmetric matrix per row: diagonal = main effects, off-diagonal = pairwise interaction shares, each row sums to that feature's ordinary SHAP value, the whole matrix sums to the prediction minus baseline. An interaction value describes non-additivity in the fitted model, not a biological, physical or causal interaction. Vertical spread in a scatter plot is only a clue; compute or test interactions before naming them.

## Correlation and credit sharing

When two features carry similar information, several allocations are defensible: marginal values stress direct functional use, conditional values share credit through dependence, grouped values credit the coalition. Instability across folds, seeds, backgrounds or equally good models shows the individual attribution is not uniquely supported; report grouped results or sensitivity instead of one convenient ranking.

## Not causal, not fairness, not recourse

- **Not causal**: a positive attribution does not mean that increasing the feature would increase the real outcome. Confounding, mediation, reverse causation, selection bias and redundancy can all mislead. Use causal language only when the model and estimand are explicitly causal, identification assumptions are stated and supported by how data were collected, and SHAP is part of that causal analysis.
- **Not a fairness certificate**: SHAP can help investigate whether a model directly uses a protected feature, whether proxies have large or uneven attributions, how explanations differ across groups, and which features drive errors. It cannot establish demographic parity, equalized odds, calibration by group, absence of proxy discrimination, individual fairness or valid recourse.
- **Not recourse**: a waterfall shows how this output is allocated against this reference. It does not say which feature can feasibly change, what would happen after a change, whether other features would change too, or what the minimal safe action is. Those need counterfactual or recourse methods with causal and feasibility constraints.

## Uncertainty and stability

Standard plots show point estimates. Variation comes from the model's training sample and seed, hyperparameters, background sample, evaluation cohort, approximation seed and budget, conditional estimation, and preprocessing or grouping. Useful checks: refit the model (bootstrap or cross-validation), resample the background, repeat approximation seeds, compare rankings and signed distributions, report intervals or rank stability, and keep model uncertainty separate from explainer approximation uncertainty.

## Other importance measures

| Method | What it measures | Caveats |
|---|---|---|
| Permutation importance | Drop in a performance metric after shuffling a feature | Global, metric-dependent, distorted by correlated features, no per-row decomposition |
| Split / gain importance (trees) | How often or how usefully trees split on a feature | Fast, can favour high-cardinality features, not local |
| Linear coefficients | Change per unit on the model's scale | Depend on scaling; ignore how far a row is from the reference |
| Partial dependence | Average prediction while varying one feature | Average response only, can use unrealistic combinations |

Agreement between methods is reassuring but not proof; disagreement should prompt an assumptions review.

## Interpretation checklist

- [ ] Model output and units named.
- [ ] Background and masking meaning defined.
- [ ] Rows or cohort and their selection rule stated.
- [ ] Additivity verified where applicable.
- [ ] Exact or approximate stated.
- [ ] Correlation and grouping sensitivity checked.
- [ ] Local and global claims kept separate.
- [ ] No causal, fairness or recourse claims without separate evidence.
- [ ] Model performance and uncertainty reported.

## Workflows

**1. Reproducible tabular audit.** Freeze the context (data split, model and preprocessing versions, package versions, feature order, output method, index, name and units, background rule, explainer and masker, evaluation rows). Do not interpret until held-out performance is acceptable for the population. Build the background from training or reference data; explain held-out rows; select the output and check additivity (for raw-margin models compare with the margin, not `predict_proba`); go from global (bar, beeswarm, top-feature scatter) to local (waterfall for rows chosen by a stated rule: high error, near the threshold, a representative quantile, or a case chosen in advance); write the record with performance table, global distribution, local explanations with selection rules, background and masking sensitivity, additivity error and non-causal and non-fairness caveats.

**2. Regression.** Check `base_values + values.sum(axis=1)` against `predict`. Mind transformed targets (see Output scale).

**3. Binary classification.** scikit-learn trees usually give one output per class; XGBoost or LightGBM raw output usually one margin; a `predict_proba` function two columns. If only one positive-class output exists, do not try to slice a second class. Threshold-focused analysis: take, say, the 25 rows whose probability is closest to the decision threshold and plot a heatmap; this is a legitimate rule chosen in advance and still not recourse.

**4. Multiclass / multi-output.** For each output: validate against the matching model output, make its own global summary, keep units explicit, and report class prevalence and performance. Never select with `explanation[class_index]`, assume the old list format, average signed values across classes, or compare classes explained with different backgrounds. For many outputs explain only those chosen in advance or the top-ranked ones, and verify which were selected.

**5. Pipelines and feature names.** Choose transformed-space or raw-space explanation (see explainers_and_maskers.md).

**6. Errors and loss.** Explaining predictions is not explaining errors. Compare cohorts of correctly and incorrectly predicted rows (with group sizes); different magnitudes do not by themselves identify the cause of error. To decompose a loss, explain a function that returns each row's clipped negative log likelihood for its true class, separately for each true-label group (labels are not players in the game), and check reconstruction. Do not assume `TreeExplainer(model_output="log_loss")` matches scikit-learn's cross-entropy for every classifier; test it numerically. A high loss attribution does not prove a label error.

**7. Cohorts and fairness.** Use `explanation.cohorts(labels)` with one shared background and, for every cohort, also compute size, outcome prevalence, score distribution, performance, calibration, error rates at the operating threshold, missingness and feature distributions. SHAP adds descriptive model-use evidence; it does not replace a fairness framework.

**8. Model comparison.** Same rows, same output and units, same background and masker, aligned features, each model validated separately. Compare rank correlation of importance, signed distributions, local agreement on identical rows, stability across refits, performance and calibration. Agreement is not truth: equally good models can split credit differently between correlated features.

**9. Feature engineering.** Use SHAP to generate ideas, then test them: fit a baseline on a training fold, inspect scatter plots and interaction candidates, propose a transformation based on domain knowledge, build it inside cross-validation, and compare metrics and calibration on untouched data. Never engineer features by repeatedly looking at the final test set.

**10. Time series.** Use time-ordered validation, build lag features from past data only, take the background from an allowed historical window, explain one fixed forecast horizon, keep time order in plots, and compare seasonal regimes separately. Lag features are highly dependent: compare independent with grouped maskers and report instability. For sequence models define the "feature" unit: one time point, one channel, one cell, or a window.

**11. Text, images and sequences.** Use domain maskers (text tokenizer, image inpaint or blur), limit outputs, and state which score is explained (logits, one-versus-rest log-odds, probabilities). Image overlays show attribution under a region-masking game; they are not object detection, and they change with resizing, cropping, normalization and masker: test several maskers, nearby images, budgets and class choices. For DNA or protein models define the unit (base, one-hot channel, k-mer, motif, window); independent one-hot masking can create invalid bases; the background (genomic, shuffled, GC-matched, experimental controls) defines the question. Text and image plots can reproduce private content; redact before sharing.

**12. Stability.** Repeat across model refits or folds, background samples, approximation seeds or budgets, plausible maskers and cohorts. A background-resampling loop (10 seeds, 100 rows each) gives an interval for mean absolute SHAP that reflects background sampling for a fixed model only, not total uncertainty. Code is in colab_code.md.

Production services and attribution monitoring (versioning everything together, capping budgets, monitoring attribution distributions over time) were part of the original and apply mainly to deployed systems: keep model and reference fixed when checking for drift, monitor distributions rather than only means, and set alert thresholds from historical variability. Never return a truncated list of contributions without first checking the full reconstruction.

## Review checklist

- [ ] Explained output and units explicit.
- [ ] Background from a defensible reference population.
- [ ] Masker matches the feature structure.
- [ ] Multi-output results sliced correctly.
- [ ] Additivity checked against the correct model output.
- [ ] Local rows and cohorts chosen by documented rules.
- [ ] Correlation and background sensitivity evaluated.
- [ ] Performance reported alongside explanations.
- [ ] Fairness, causal and recourse claims kept separate.
- [ ] Versions and feature lists recorded.
- [ ] No untrusted model or explainer file loaded.

## Sources named by the original

- Lundberg and Lee (2017), "A Unified Approach to Interpreting Model Predictions", NeurIPS.
- Lundberg et al. (2020), "From local explanations to global understanding with explainable AI for trees", Nature Machine Intelligence.
- Janzing, Minorics and Bloebaum (2020), "Feature relevance quantification in explainable AI: A causal problem", AISTATS.
- SHAP documentation (shap.readthedocs.io): introduction notebook; "Be careful when interpreting predictive models in search of causal insights"; "Explaining quantitative measures of fairness".
