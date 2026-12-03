# Notice

This skill is adapted from **Surveying Literature** by chgagne — https://github.com/chgagne/claude-skills-research/tree/HEAD/surveying-literature
Source path `surveying-literature` at commit `dcec1ae0c9184adc04ce040013b90f78364f527a`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; web search is optional, and without it the student runs the eight queries in a browser and pastes results back.
- The title-lookup script (Crossref/arXiv confirmation with FOUND / NOT FOUND and [M]/[S]/[M+S] tags) replaced by an in-chat confirmation step with the same tags and a no-fabrication rule.
- The optional citation-graph sweep script's grading (THREAT / RELATED / BACKGROUND), ranking (grade first, then closeness, discovery paths, citations per year, recency, imputed unknown counts) and report format kept as in-chat rules; field-map clustering by shared references and chronological ordering kept as a procedure.
- `reference/reading-a-gap-report.md` adapted; `reference/running-the-script.md`, engine details, file paths, cost figures and benchmark protocol details removed (the key measured findings kept in one paragraph).
- Removed cross-references to companion skills. Plain-language explanations for secondary school students.
