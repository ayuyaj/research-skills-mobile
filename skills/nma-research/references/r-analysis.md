# M5 statistics: R script and how to read the output

The student runs this in a free browser-based R environment, with nothing installed on the phone:
- **Google Colab:** open a new notebook, then Runtime → Change runtime type → R. Upload `extraction.csv` with the Files panel on the left.
- **Posit Cloud** (free tier): create an RStudio project and upload the file.

Run the script section by section and paste the printed output back into the chat. Package installation runs inside the cloud session, not on the phone. The Bayesian package (multinma) can take a long time to install; if it fails, report the frequentist results and mark the dual-paradigm check as not done.

Before running: the extraction table must pass the validation checklist and the pre-statistics check, and the student must set the settings block.

```r
## ---- 0. Setup (once per session) ----
install.packages(c("netmeta", "dplyr", "readr", "jsonlite", "igraph"))
library(netmeta); library(dplyr); library(readr); library(jsonlite); library(igraph)
set.seed(20260722)
print(R.version.string); print(packageVersion("netmeta"))

## ---- Settings (edit these) ----
REF          <- "Placebo"   # reference treatment, spelled exactly as in the data
SM_CONT      <- "SMD"       # continuous outcomes only: "SMD" (different scales) or "MD" (same scale)
LOWER_BETTER <- TRUE        # TRUE if smaller outcome values are better (e.g. deaths); FALSE if larger is better (e.g. response)

df <- read_csv("extraction.csv", na = c("NA", ""), show_col_types = FALSE)
stopifnot(length(unique(df$outcome_type)) == 1)
is_bin <- df$outcome_type[1] == "binary"
sm <- if (is_bin) "OR" else SM_CONT
small_values <- if (LOWER_BETTER) "desirable" else "undesirable"

## ---- 1. Pairwise data, connectivity, network plot ----
if (is_bin) {
  pw <- pairwise(treat = treatment, event = r, n = n_total, studlab = study_id, data = df, sm = "OR")
} else {
  pw <- pairwise(treat = treatment, mean = mean, sd = sd, n = n, studlab = study_id, data = df, sm = sm)
}
edges <- unique(data.frame(t1 = pw$treat1, t2 = pw$treat2))
comp  <- components(graph_from_data_frame(edges, directed = FALSE))
cat("connected:", comp$no == 1, "| sub-networks:", comp$no, "\n")
print(split(names(comp$membership), comp$membership))
## If connected is FALSE: STOP here and go back to Gate 3 (no pooling across sub-networks).

## ---- 2. Transitivity material (for Gate 3) ----
em <- bind_rows(lapply(seq_len(nrow(df)), function(i) {
  s <- df$effect_modifiers[i]
  j <- if (is.na(s) || !nzchar(s)) list() else tryCatch(fromJSON(s), error = function(e) list())
  as.data.frame(c(list(.row = i), j), stringsAsFactors = FALSE)
}))
num_cols <- setdiff(names(em)[sapply(em, is.numeric)], ".row")
d <- df %>% mutate(.row = row_number()) %>% left_join(em, by = ".row")
cmp <- df %>% group_by(study_id) %>%
  summarise(comparison = paste(sort(unique(treatment)), collapse = " vs "), .groups = "drop")
d <- left_join(d, cmp, by = "study_id")
if (length(num_cols) == 0) cat("No numeric effect modifiers extracted.\n")
for (v in num_cols) {
  for (g in c("treatment", "comparison")) {
    tab <- d %>% group_by(.data[[g]]) %>%
      summarise(n = sum(!is.na(.data[[v]])), mean = round(mean(.data[[v]], na.rm = TRUE), 3),
                sd = round(sd(.data[[v]], na.rm = TRUE), 3), .groups = "drop")
    cat("\n== Modifier:", v, "by", g, "==\n"); print(as.data.frame(tab))
  }
  cm <- d %>% group_by(comparison) %>% summarise(m = mean(.data[[v]], na.rm = TRUE), .groups = "drop")
  osd <- sd(d[[v]], na.rm = TRUE); rng <- diff(range(cm$m, na.rm = TRUE))
  if (sum(!is.na(cm$m)) >= 2 && !is.na(osd) && osd > 0 && rng > 0.5 * osd)
    cat("FLAG:", v, "- comparison means differ by", round(rng, 2), "> 0.5 x overall SD", round(osd, 2), "\n")
}
## Paste this output for Gate 3 BEFORE running section 3.

## ---- 3. Frequentist NMA (netmeta, random effects) ----
fit <- netmeta(TE, seTE, treat1, treat2, studlab, data = pw, sm = sm,
               common = FALSE, random = TRUE, reference.group = REF)
cat("treatments:", length(fit$trts), "| studies:", fit$k, "| designs:", length(fit$designs), "\n")
png("network_plot.png", width = 2000, height = 2000, res = 300)
netgraph(fit, plastic = FALSE, thickness = "number.of.studies", number.of.studies = TRUE)
dev.off()
netgraph(fit, plastic = FALSE, thickness = "number.of.studies", number.of.studies = TRUE)

trts <- fit$trts
league <- expand.grid(trt1 = trts, trt2 = trts, stringsAsFactors = FALSE) %>%
  filter(match(trt1, trts) < match(trt2, trts))
get_m <- function(M) mapply(function(a, b) M[a, b], league$trt1, league$trt2)
league$TE <- get_m(fit$TE.random); league$lower <- get_m(fit$lower.random); league$upper <- get_m(fit$upper.random)
if (is_bin) { league$OR <- exp(league$TE); league$OR_lower <- exp(league$lower); league$OR_upper <- exp(league$upper) }
cat("\n== League table (trt1 vs trt2; log scale for binary) ==\n"); print(league, digits = 3)

rk <- netrank(fit, small.values = small_values)
ps <- data.frame(treatment = names(rk$Pscore.random), pscore = as.numeric(rk$Pscore.random)) %>%
  arrange(desc(pscore))
cat("\n== P-scores ==\n"); print(ps, digits = 3)

cat("\n== Node-splitting (local inconsistency) ==\n"); print(netsplit(fit), show = "both", digits = 3)
cat("\n== Design-by-treatment interaction (global inconsistency) ==\n"); print(decomp.design(fit))
cat(sprintf("\nfrequentist tau2: %.4f | I2: %.3f | Q: %.2f (df=%d, p=%.4f)\n",
            fit$tau^2, fit$I2, fit$Q, fit$df.Q, fit$pval.Q))

## ---- 4. Comparison-adjusted funnel plot + Egger test ----
ord <- ps$treatment
png("funnel.png", width = 1600, height = 1400, res = 200)
funnel(fit, order = ord, pch = 19, col = "#2C7FB8", method.bias = "Egger", digits.pval = 3)
dev.off()
funnel(fit, order = ord, pch = 19, col = "#2C7FB8", method.bias = "Egger", digits.pval = 3)
cat("studies:", fit$k, if (fit$k < 10) "- under 10 studies: Egger test has low power, for reference only\n" else "\n")

## ---- 5. Bayesian NMA (multinma, random effects) ----
install.packages("multinma")   # may take a long time
library(multinma); options(mc.cores = 2)
if (is_bin) {
  net <- set_agd_arm(df, study = study_id, trt = treatment, r = r, n = n_total, trt_ref = REF)
  lik <- "binomial"; link <- "logit"
} else {
  if (SM_CONT == "MD") {
    df_b <- df %>% mutate(y_eff = mean, se_eff = sd / sqrt(n))
  } else {  # SMD: within-study pooled SD + Hedges' J, so both paradigms use the same scale
    df_b <- df %>% group_by(study_id) %>%
      mutate(sd_pool = sqrt(sum((n - 1) * sd^2) / sum(n - 1)),
             Jc = 1 - 3 / (4 * (sum(n) - n_distinct(treatment)) - 1),
             y_eff = Jc * mean / sd_pool, se_eff = Jc * (sd / sqrt(n)) / sd_pool) %>% ungroup()
  }
  net <- set_agd_arm(df_b, study = study_id, trt = treatment, y = y_eff, se = se_eff, trt_ref = REF)
  lik <- "normal"; link <- "identity"
}
fitb <- nma(net, trt_effects = "random", likelihood = lik, link = link,
            prior_het = half_normal(1), chains = 4, iter = 4000, warmup = 2000,
            control = list(adapt_delta = 0.95), seed = 20260722, refresh = 0)

re <- relative_effects(fitb, all_contrasts = TRUE); print(re)
rb <- as.data.frame(posterior_ranks(fitb, lower_better = LOWER_BETTER))
K <- nrow(rb)
sc <- data.frame(treatment = rb$.trt, sucra = (K - rb$mean) / (K - 1), mean_rank = rb$mean) %>% arrange(desc(sucra))
cat("\n== SUCRA ==\n"); print(sc, digits = 3)
print(posterior_rank_probs(fitb, lower_better = LOWER_BETTER))
ss <- rstan::summary(fitb$stanfit)$summary
cat(sprintf("\nmax Rhat: %.4f | min n_eff: %.0f | divergent transitions: %d\n",
            max(ss[, "Rhat"], na.rm = TRUE), min(ss[, "n_eff"], na.rm = TRUE),
            rstan::get_num_divergent(fitb$stanfit)))
print(summary(fitb, pars = "tau"))   # Bayesian tau; tau2 = tau^2

## ---- 6. Dual-paradigm consistency check ----
redf <- as.data.frame(re)
fq <- league %>% mutate(key = paste(pmin(trt1, trt2), pmax(trt1, trt2), sep = "||"),
                        est = ifelse(trt1 < trt2, TE, -TE))
by <- data.frame(trt1 = redf$.trtb, trt2 = redf$.trta, med = redf[["50%"]]) %>%
  mutate(key = paste(pmin(trt1, trt2), pmax(trt1, trt2), sep = "||"),
         est = ifelse(trt1 < trt2, med, -med))
m <- merge(fq[, c("key", "est")], by[, c("key", "est")], by = "key", suffixes = c("_f", "_b"))
m$abs_diff <- abs(m$est_f - m$est_b)
flag <- if (is_bin) m$abs_diff > 0.2 * pi / sqrt(3) | exp(m$abs_diff) > 1.5 else m$abs_diff > 0.2
top3_f <- head(ps$treatment, 3); top3_b <- head(sc$treatment, 3)
cat("\nFrequentist top 3:", paste(top3_f, collapse = " > "),
    "\nBayesian top 3:   ", paste(top3_b, collapse = " > "),
    "\nTop-3 reversal:", !identical(top3_f, top3_b),
    "\nEffect discordance:", any(flag), "(", sum(flag), "of", nrow(m), "comparisons )",
    "\nMax |difference|:", round(max(m$abs_diff), 3), "\n")
print(head(m[order(-m$abs_diff), ], 10), digits = 3)
print(sessionInfo())
```

## Reading the output

| Output | What to check | Action |
|---|---|---|
| connected | TRUE | FALSE → stop, Gate 3 (no pooling across sub-networks) |
| Transitivity FLAG lines | Which modifiers differ across comparisons | Discuss at Gate 3 with the worksheet |
| League table | Effect of trt1 vs trt2 with 95% CI (binary: exponentiate for OR) | Only these numbers go into the manuscript |
| P-scores / SUCRA | Ranking from 0 to 1 | Always report with uncertainty; sparse nodes (1–2 studies) are unreliable |
| I², tau² | I² over 50% or large tau² | Heterogeneity: look for clinical sources |
| Node-splitting | p under 0.05 for a comparison | Direct and indirect disagree: check that comparison's modifiers |
| Design-by-treatment | between-designs p under 0.05 | Global inconsistency |
| Egger p (funnel legend) | p under 0.10 suggests small-study effects | Under 10 studies: low power, reference only |
| Rhat | all ≤ 1.01 | Higher: not converged; increase iterations |
| n_eff | ≥ 400 | Lower: increase iterations |
| Divergent transitions | 0 | Above 0: raise `adapt_delta` to 0.99 and add iterations; treat sparse-node results with caution |
| Dual-paradigm check | Top-3 reversal FALSE and discordance FALSE | Any TRUE → discordance report, back to Gate 3 (check priors, likelihood, inconsistency, sparse arms) |

Dual-paradigm thresholds: top-3 ranking changes (different set or different order); continuous: point estimate difference above 0.2 (on the SMD scale; for MD agree a clinically meaningful threshold at Gate 3); binary: log OR difference above 0.363 (≈ 0.2 SMD) or OR ratio above 1.5. In a validation on a large antidepressant dataset the two paradigms agreed on the top 3, but the Bayesian model showed 91 divergent transitions driven by a treatment with only one study: diagnostics matter even when the results look similar.

Never write a number in the manuscript that does not appear in the pasted output.
