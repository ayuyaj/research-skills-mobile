# Notice

This skill is adapted from **bulk-rnaseq** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/bulk-rnaseq

Source path `skills/bulk-rnaseq` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: MIT (declared in the skill's frontmatter and in the repository's LICENSE.md, Copyright (c) 2025 K-Dense Inc.). The full text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Rewrote SKILL.md for a secondary school student using the Claude app on a phone: plain-language explanations, a "What to give me" section, the samplesheet, counts and QC rules written out as checklists, and a record template.
- Rewrote `validate_samplesheet.py` as a Colab cell that checks pasted samplesheet and metadata text with the same rules (local FASTQ existence checks dropped), and `build_counts_matrix.py` as Colab functions for STAR, featureCounts and nf-core length-scaled counts plus a Salmon/pytximport cell, keeping the strandedness column choice, integer and duplicate checks, all-zero gene removal, metadata template and provenance record with SHA-256 hashes.
- Added Colab cells for a design-matrix rank and residual degrees-of-freedom check, a quick PCA, and a p-value histogram; kept the original PyDESeq2 handoff with an explicit contrast.
- Kept the nf-core and standalone STAR, Salmon, fastp, Trim Galore, featureCounts and MultiQC recipes as reference material for running on a computer or cluster, with the strandedness table; replaced the conda install line with a list of pinned tools.
- Merged the four reference files into three, removed cross-skill hand-offs to scripts in other skills, web links and the citation request.
