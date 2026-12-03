---
name: kdense-bulk-rnaseq
description: Guides a bulk RNA-seq study from design to a gene-level counts matrix ready for differential expression, covering biological replication, batch and confounding, samplesheet checks, nf-core/rnaseq or standalone STAR, Salmon and featureCounts runs, strandedness, quality-control gates, validated count assembly with provenance, and a PyDESeq2 handoff with an explicit contrast. Use when a student plans an RNA-seq experiment, needs to understand or check a pipeline run, has STAR, Salmon, featureCounts or nf-core output to turn into counts, or wants QC reports, PCA plots or DESeq2 results they paste or screenshot interpreted; not for single-cell data.
license: MIT
---

# Bulk RNA-seq: from Design to a Counts Matrix

Helps a student work with bulk RNA-seq, where each sample is a piece of tissue or a culture and sequencing measures how many reads come from each gene. The aim is a result that is reproducible (versions and settings recorded), quality-gated (QC inspected and acted on) and statistically sound (real replicates, a design that matches the biology, counts handled correctly, false discovery rate controlled). Claude plans and checks designs and samplesheets, explains pipeline steps and QC reports, writes Colab cells that assemble and check counts and run PyDESeq2, and interprets the output.

## What to give me

- The question and design: what is compared (e.g. treated versus control), how many independent biological samples per group, and how samples were processed (days, lanes, kits, operators).
- What you have: a plan only, FASTQ files and a samplesheet, pipeline output (nf-core results, STAR `ReadsPerGene.out.tab`, Salmon `quant.sf`, a featureCounts table), or a counts matrix.
- Library details if known: kit, single- or paired-end, read length, stranded or not, organism and reference release.
- Any QC report (MultiQC, FastQC), logs, plots or error messages (paste text or send screenshots).

Ask for missing details one at a time, starting with the number of biological replicates per group and how batches line up with groups, because no analysis can rescue a confounded design.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the comparison, the design formula, thresholds, which samples to keep and why). Never invent counts, QC values, gene lists or p-values; work only from what the student pastes. If a code or analysis tool is available in this chat, use it for small tables the student pastes; otherwise give Colab cells from [references/colab_counts_and_de.md](references/colab_counts_and_de.md) and read back the output. Read processing (trimming, alignment, quantification) needs a computer, cluster or web platform; [references/upstream_recipes.md](references/upstream_recipes.md) has the recipes to take there.

The pipeline: raw FASTQ and samplesheet → FastQC and MultiQC → trimming (fastp or Trim Galore) → alignment and quantification (STAR and/or Salmon) → gene-level counts matrix → differential expression (PyDESeq2) → pathway enrichment → figures.

### Stage-by-stage

1. **Design and samplesheet.** At least 3 biological replicates per group as a planning start (not a power guarantee; 2 can be fitted but are fragile; technical lanes or re-sequencing are not replicates). Record every batch variable; randomize and balance so each batch contains every condition. Check the samplesheet and metadata against the rules below (Cell 1).
2. **Raw-read QC.** FastQC per file, MultiQC overall: per-base quality, adapter content, over-represented sequences, GC content, duplication.
3. **Trimming.** Remove adapters (fastp or Trim Galore); aggressive quality trimming is usually unnecessary. Re-run FastQC.
4. **Align and quantify.** Path A, nf-core/rnaseq (preferred: one audited, citable pipeline; default `--aligner star_salmon`; pin with `-r 3.27.0`), or Path B, standalone STAR, Salmon or featureCounts. Use one quantification route, tool version, reference and parameter set for every sample. Determine strandedness (wrong settings can silently discard most assigned reads).
5. **Build the counts matrix** (Cells 2 and 3) under the counts rules below.
6. **Differential expression** (Cells 4 to 7): check the design is estimable, look at PCA, fit PyDESeq2 with an explicit contrast, inspect the p-value histogram.
7. **Enrichment.** GSEA ranks all tested genes by the Wald statistic; over-representation uses a prespecified hit list (e.g. padj below 0.05, up and down separately) against the tested, detectable, mapped genes as background. Match gene IDs to the gene-set library release.
8. **Figures.** Volcano, MA plot, sample-distance heatmap, PCA, enrichment dot plot, plus the MultiQC report for the QC story.

### Samplesheet rules (nf-core format)

- Columns, in order: `sample,fastq_1,fastq_2,strandedness`; `fastq_2` empty for single-end.
- No empty `sample` or `fastq_1`; `fastq_1` and `fastq_2` never the same file; every FASTQ file appears only once across all rows and both mates; for nf-core, files end in `.fastq.gz` or `.fq.gz`.
- `strandedness` is `auto`, `forward`, `reverse` or `unstranded`, lowercase (`auto` is recommended; TruSeq stranded mRNA is usually `reverse`).
- Rows sharing a `sample` are merged as lanes of one sample: they must agree on strandedness and must not mix paired- and single-end. Sample IDs must not collide once spaces become underscores.
- Metadata: unique, non-empty sample IDs; every samplesheet sample present; a `condition` column with no blanks or `CHANGE_ME`; at least two groups; at least 2 replicates per group (3 or more recommended); warn when each batch holds only one condition (fully confounded).

### Counts rules

- DESeq2 needs raw or length-scaled **counts**, never TPM, FPKM, log values, VST values or batch-corrected expression.
- Salmon (full-length assays): aggregate transcripts to genes with `counts_from_abundance="length_scaled_tpm"`, then round once to integers; no second length correction. nf-core already does this: use `salmon.merged.gene_counts_length_scaled.tsv` (not `gene_tpm.tsv`). 3′ tag assays: no length correction.
- The transcript-to-gene map comes from the exact GTF used for the index; every quantified transcript must map, IDs must be unique and identical in order across samples; never silently drop or self-map transcripts. Keep nf-core's `tx2gene_augmented.tsv`.
- STAR `ReadsPerGene.out.tab`: 4 summary rows, then gene ID and three count columns; choose the column from the verified strandedness (unstranded col 2, forward col 3, reverse col 4, counting the gene ID as col 1); gene sets must match across samples (a missing row is not a zero).
- featureCounts: integer counts only (reject `--fraction` output rather than truncating); record whether pairs were counted as fragments.
- Reject duplicate gene or sample IDs and duplicate column labels; remove all-zero genes; stop if any sample has zero counts.
- Keep a provenance record: input file hashes, import mode, rounding, sample order, tool versions, reference and annotation release.

### QC gates (investigation triggers, not universal cut-offs)

Interpret against organism, protocol, RNA integrity, reference and the study-wide distribution. STAR uniquely mapped below about 70 to 80%, or Salmon mapping rate below about 70%: check reference, contamination, read quality, library type. Low featureCounts "assigned" with high "unassigned_NoFeatures": suspect strandedness. High rRNA: note it. High duplication is expected in RNA-seq: do not deduplicate for standard DE (only with UMIs). After quantification: replicates should cluster in PCA and the sample-distance heatmap; investigate outliers and possible swaps; if a known batch structures the data, model it (`~batch + condition`) when estimable. Details: [references/design_qc_and_counts.md](references/design_qc_and_counts.md).

### Common pitfalls

1. Too few biological replicates (lanes are not replicates).
2. Batch confounded with condition: the effect is unrecoverable.
3. Wrong strandedness setting.
4. TPM or FPKM fed to DESeq2.
5. Fractional counts truncated, or length-scaled counts used for 3′ assays.
6. Gene-ID mismatch between results and the enrichment library; ambiguous mappings collapsed silently.
7. Skipping PCA and sample-distance checks.
8. Mixing aligners, versions or references across samples.
9. Unpinned versions ("latest" pipeline or genome).

## Output

For a plan or review, a checklist the student can tick:

```markdown
## RNA-seq record
Question and contrast (e.g. treated vs control; positive log2FC = treated/control)
Samples: n per group (biological) | Batches and how they cross conditions | Layout, read length, strandedness, kit
Reference: genome + annotation release | Route: nf-core 3.27.0 star_salmon / STAR / Salmon / featureCounts (one for all)
Counts: file used, length-scaled or raw, rounding, provenance kept
## QC gates
[ ] >=3 biological replicates per group      [ ] batch recorded and not confounded
[ ] FastQC reviewed; adapters trimmed         [ ] mapping/assignment rate acceptable; strandedness verified
[ ] PCA + distance heatmap inspected          [ ] design full rank, residual df > 0, contrast explicit
[ ] p-value histogram reviewed                [ ] versions pinned (pipeline, tools, genome, annotation)
## Findings and next step
```

For code: the Colab cells with the student's file names filled in. For results: number of genes tested and significant at the chosen FDR, direction convention, QC observations, and what remains uncertain.

## Limits of the phone version

The original's local scripts (samplesheet validator, counts-matrix builder) become Colab cells with the same checks, except that FASTQ file existence cannot be checked from a notebook. Read processing (nf-core/rnaseq via Nextflow and containers, STAR, Salmon, fastp, featureCounts, MultiQC) cannot run on a phone and mostly exceeds free Colab; those recipes are kept for running on a computer, cluster or web platform, and this skill plans, checks and interprets that work.
