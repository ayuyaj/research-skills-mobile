# Notice

This skill is adapted from **PhD Skills: Dataset Curation** by fcakyon — https://github.com/fcakyon/phd-skills/tree/HEAD/plugin/skills/dataset-curation
Source path `plugin/skills/dataset-curation` at commit `d83dd28b049703108b5a14e98261eb6f8da79ea5`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `phd-skills-dataset-curation` and rewritten for the Claude app with no installed tools: works from pasted counts or an uploaded CSV, with an optional code tool or Colab code for the calculations.
- Split-ratio list turned into a table; added a pointer to stratified group splitting code for Colab.
- Added guardrails: never invent counts, statistics, dataset names or links; do not infer protected attributes; consent for data about minors.
- Plain-language explanations of imbalance ratio, spurious correlation, leakage, stratification, chi-squared test, kappa, demographic parity, equalized odds, k-fold and datasheets for secondary school students.
