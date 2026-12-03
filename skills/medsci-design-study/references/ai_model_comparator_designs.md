# Comparator designs for medical AI model studies

Three design-time decisions for studies of imaging or AI models. Read the part that matches the study. None of these controls can be added after the data are collected. Published examples are cited by DOI as the original skill's authors gave them; open them to check before citing.

---

## A. A model built by combining, adapting or fine-tuning existing models

Read when the model is built from existing models (nnU-Net, TotalSegmentator, SAM / MedSAM, a pretrained backbone). Skip for a model trained from scratch.

**The failure the reviewer expects.** "Our combined model achieved Dice 0.90", with no breakdown. (Dice, or DSC, measures overlap between a predicted outline and the true outline: 1 = perfect.) The reviewer cannot tell whether the combination did anything; maybe the best single component alone scores 0.89. The accepted pattern **isolates what the combination adds**.

**Design the ablation ladder** (an ablation removes one part to see what it contributes). Register these baselines before data collection, each on the **same test set**, with a **patient-level** split and a **paired confidence interval** on the difference:

- **Un-adapted, off-the-shelf base**: the foundation model without your fine-tuning, or the pretrained backbone without your head. Proves the adaptation helps. *(PCaSAM, npj Digital Medicine 2025, 10.1038/s41746-025-01756-2.)*
- **Best single component**: if you combine A + B, beat the better of A alone and B alone. Proves the combination helps. *(Embed-MedSAM, npj DM 2025, 10.1038/s41746-025-01881-y; VIBESegmentator, Eur Radiol 2025, 10.1007/s00330-025-12035-9.)*
- **Direct-train vs transfer**: compare fine-tuning a pretrained model with training the same architecture from scratch on your data. Isolates the pretrained component's contribution. *(Medulloblastoma nnU-Net, Radiology: AI 2024.)*
- **Nested incremental value** for clinical + radiomics + deep-learning combinations (clinical → +radiomics → +DL → integrated): same discipline; see Phase 3 "incremental value" in SKILL.md.

**Ground the gain in the clinical deliverable.** A small Dice or AUC gain matters only when tied to what clinicians use: a downstream clinical metric (e.g. PI-RADS AUC on the external set) or a volume-agreement statistic such as ICC, Bland–Altman or Lin's concordance *(CRLM tumour volume, Eur Radiol Exp 2023, 10.1186/s41747-023-00383-4; orbital lymphoma volumetry, Neuroradiology 2024, 10.1007/s00234-024-03429-5)*.

**Leakage trap specific to reused models.** The base model may have been developed on data that overlaps your test set, so a "validation" number is closer to a training score. Pin the base-model version and check its training data against your external set.

**Reproducibility is part of the design.** Decide up front to release weights and code and to pin the base-model version. Note the licence of the base weights (many medical foundation models are non-commercial only).

---

## B. Comparing several models head-to-head

Read when the contribution is comparing several models or architectures on the same task. Skip for a single-model study (its ablation is part A).

**The failure the reviewer expects.** "Our model beat ResNet, DenseNet and a transformer", with baseline numbers copied from elsewhere, only the home model tuned, one accuracy per cell and no paired test: a "we win" leaderboard. *(Negative example: Sci Rep 2024, 10.1038/s41598-024-63094-9.)* When CNN vs Transformer vs Mamba segmentation was re-run under matched conditions with a well-tuned baseline, most claimed wins disappeared *(nnU-Net Revisited, arXiv:2404.09556)*.

**Design the comparison to be fair** (decide before running anything):
- **One dataset, one frozen patient-level split, one preprocessing pipeline, pushed through every model.** No model gets cleaner data or its own augmentation. *(Liver MRI, Sci Rep 2025, 10.1038/s41598-025-07084-5; mandibular canal CBCT, Int Dental J 2026, 10.1016/j.identj.2026.109427.)*
- **A strong, self-configuring reference baseline**, not a weak U-Net. A weak baseline manufactures "novel method" wins. *(Tooth CBCT, Head & Face Med 2025, 10.1186/s13005-025-00555-0.)*
- **Match the training, tuning and compute budget across models, or disclose the gap openly.** This is the biggest fairness threat: the new model may simply have been tuned harder or trained longer.
- **Report variance across several training runs (seeds)**, not a single run, so the ranking is shown to be stable rather than luck.
- **Pre-specify the primary metric and the primary comparison** (proposed vs the strong baseline). Picking the metric you happen to win on afterwards is cherry-picking.

**Commit to a paired test, not a side-by-side table.** Run all models on the same cases so the difference can be tested: Friedman + pairwise Wilcoxon signed-rank + Bonferroni for per-case Dice; repeated-measures ANOVA + post-hoc tests; DeLong + Benjamini–Hochberg for paired AUC differences *(spondylitis MRI, Eur J Med Res 2025, 10.1186/s40001-025-03731-9)*. Respect the pairing and correct for multiple comparisons.

**Rank honestly.** Rank on the paired difference and its CI, not on whether two separate CIs overlap (overlap proves nothing either way). Models the test does not separate are left unranked. For many models across datasets, use pairwise Wilcoxon signed-rank (or sign) tests with Holm correction rather than Nemenyi's mean-rank test, whose verdict for A vs B depends on which other models are in the pool (Benavoli, Corani & Mangili, JMLR 2016). Show per-structure or per-class results, including where the winner still fails. An implausibly narrow CI on a small test set is a red flag.

---

## C. Claiming a segmentation model is clinically usable

Read when the claim is clinical usability, not benchmark accuracy.

**The failure the reviewer expects.** "Mean DSC 0.87 across 40 organs, therefore ready for clinical use." One average says nothing about the cases that fail. In a 16-institution evaluation of one automated contouring and planning system, physician-rated "use as is" rates ranged from 89% (head and neck normal-tissue contours) to 40% (head and neck target volumes) and 44% (post-mastectomy breast plans), with the same software *(JCO Glob Oncol 2024, 10.1200/GO.23.00376)*.

**Design the usability question** before running anything:
- **Pre-specify a failure taxonomy**: boundary drift (right structure, wrong edge), missed structure, hallucinated structure (output where none exists), and catastrophic or anatomically impossible contours. A taxonomy assigned after seeing the errors is a description, not a measurement.
- **Define the acceptability endpoint, the judge and the adjudication rule**: the scale, who applies it, how many raters per case, how disagreements are resolved. A structured scale (unusable / major edits / minor edits / stylistic only / use as is) gives a reproducible rate. Unstructured satisfaction comments do not *(contrast: Front Oncol 2023, 10.3389/fonc.2023.1137803)*.
- **Report the tail, not only the centre**: per-case distribution, worst-case percentile and count of catastrophic failures alongside the mean (e.g. "4 of 777 structures fell below DSC 0.5").
- **Measure edit effort as its own endpoint**: editing time on the same cases vs contouring from scratch, per structure and per site. A pooled 46% time saving hid structures with no saving and centres where editing took longer than contouring *(npj Digit Med 2025, 10.1038/s41746-025-01624-z)*.
- **Stratify failures** by what predicts them (structure size, contrast phase, pathology, scanner or site), decided up front.

**Two traps.**
- "Use as is" and "acceptable after minor edits" are different endpoints with very different rates (44% → 91% breast; 40% → 93% head and neck targets). Name which one the headline rests on.
- A high whole-volume overlap can hide errors on the slices that matter. Design a per-case (and where relevant per-slice) read so such cases are visible.
