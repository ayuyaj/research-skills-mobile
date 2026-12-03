# Experimental design, QC gates and counts rules

The statistics downstream are only as good as the design and the QC gates. Decide design **before** sequencing; apply QC **before, during, and after** quantification. This is what makes a bulk RNA-seq result defensible.

## Experimental design

### Replication
- Use **biological** replicates (independent samples), not technical (same library re-sequenced). Technical replicates measure machine noise, not biological variability, and don't license generalization.
- **≥3 per group is a planning starting point**, not a power guarantee; choose sample size from expected dispersion, effect sizes and the intended contrast. Two per group can be fitted but give fragile inference. The samplesheet check (Colab Cell 1) uses a conservative policy of at least two per group and recommends three; this is not a universal DESeq2 mathematical requirement.
- Once adequate depth is reached, biological replication often adds more power than deeper sequencing. Evaluate the tradeoff for the assay and target genes.

### Depth, length, layout
- ~20–30M mapped reads/sample is a rough planning example for many mammalian gene-level studies, not a QC cutoff. Push higher (50M+) for lowly expressed genes, novel transcripts, or isoform-level work.
- Paired-end and longer reads help mapping/isoforms but aren't required for gene-level DE; single-end is fine if that's what you have.
- Keep layout, read length, kit, and depth **consistent across all samples** in a comparison.

### Avoid confounding (the design killer)
- A **batch** is anything technical that varies across samples: processing day, sequencing lane/flowcell, kit lot, operator, RNA extraction round.
- If a batch is perfectly aligned with your condition (all treated processed Monday, all controls Tuesday), the biological effect is **mathematically unrecoverable**. No analysis fixes this.
- Defenses: **randomize** sample-to-batch assignment, and **balance** so every batch contains every condition. Record all batch variables in the metadata.

### Design formulas (hand to PyDESeq2)
- A conventional additive design is: `~batch + condition`.
- Continuous covariate: `~age + condition` (ensure it's numeric).
- Interaction (does the treatment effect differ by genotype?): `~genotype + condition + genotype:condition`.
- The design matrix must be **full rank** with positive residual degrees of freedom. A crosstab is an initial diagnostic, not proof of estimability; check the complete encoded matrix including subjects, interactions and covariates. Do not discard a confounded batch and then claim an isolated treatment effect. Set reference levels and an explicit contrast: column order alone does not specify the scientific comparison.

## QC gates

The ranges below are investigation triggers, not universal pass/fail limits. Interpret them
against organism, library protocol, RNA integrity, reference and study-wide distributions.

### Raw-read QC (FastQC / MultiQC)
- **Per-base quality** — bulk of bases ≥ Q30; some drop at read ends is normal (trimming/soft-clipping handles it).
- **Adapter content** — flagged adapters → trim (nf-core does this automatically).
- **Over-represented sequences** — adapters, rRNA, or highly expressed transcripts. Persistent rRNA suggests poor depletion.
- **GC content** — a bimodal/odd distribution can indicate contamination.
- **Sequence duplication** — high duplication is *expected* in RNA-seq (highly expressed genes); see below.

### Alignment / quantification QC
- **STAR uniquely-mapped %** — typically >70–80% for a good library/reference. Low → wrong/old reference, contamination, or degraded RNA.
- **Salmon mapping rate** (`logs/salmon_quant.log`) — usually >70%. Low → investigate reference mismatch, contamination, read quality and library type. Decoys improve assignment specificity and can reduce transcript mapping; their absence is not a simple explanation for a low rate.
- **featureCounts assigned %** — low "assigned" with high "unassigned_NoFeatures" often means **wrong strandedness** (`-s`).
- **rRNA fraction** — high rRNA wastes reads; note it, and consider nf-core's `--remove_ribo_rna` option.
- Verify **strandedness** matches across tools (see upstream_recipes.md).

### Don't deduplicate for standard DE
PCR/optical duplicates look alarming but in RNA-seq mostly reflect genuine high expression. Standard gene-level DE (DESeq2) does **not** remove duplicates. Only consider dedup with UMIs (use the UMI, not coordinate dedup).

### Post-quantification QC (before trusting DE)
Always do this on the counts, ideally on variance-stabilized/log values:
- **PCA** — do biological replicates cluster? Does the main axis separate your condition, or a batch? A technical batch dominating PC1 warrants checking design and data quality; include it only when estimable and scientifically justified. An obvious outlier may be a swap/failure.
- **Sample-distance heatmap / hierarchical clustering** — confirms grouping and exposes mislabeled or swapped samples.
- If a batch clearly structures the data, add it to the design (`~batch + condition`); if it's unknown, consider surrogate-variable / RUV approaches (beyond this skill; note it as a limitation).

### After DE: p-value histogram
- Under a calibrated continuous null, null p-values are uniform; real signal may add a peak near zero. Discrete low-count tests and filtering can change the appearance, so interpret the histogram with model diagnostics.
- A peak near one or a U-shape is not by itself proof of a broken design. Inspect count distributions, outliers, filtering and covariates. Do not tune the model or exclude samples simply to obtain the desired histogram or more discoveries.

## Quick gate checklist

```
[ ] >=3 biological replicates per group
[ ] batch recorded and NOT confounded with condition
[ ] raw FastQC reviewed; adapters trimmed
[ ] mapping/assignment rate acceptable; strandedness verified
[ ] PCA + sample-distance heatmap inspected; outliers/swaps resolved
[ ] design full-rank, residual degrees of freedom positive, contrast explicit
[ ] p-value histogram sane after DE
[ ] versions pinned (pipeline -r, tools, genome+annotation release)
```

## Counts assembly and handoff to differential expression and enrichment

The counts builder writes `counts.csv` (genes × samples, integer counts),
`metadata_template.csv` (fill in biological design, then save as `metadata.csv`),
and `counts_provenance.json` (input SHA-256 hashes, sample order, import settings).
Keep quantifier logs, tool versions, reference/annotation release and hashes alongside
these files; the sidecar cannot recover provenance absent from the quantification files.

### Choose the count model before import

- Full-length Salmon: aggregate transcripts with `counts_from_abundance="length_scaled_tpm"`,
  then round once for PyDESeq2. No additional transcript-length offset is applied.
- Alternative R workflow: raw estimated counts plus effective lengths through
  `tximport` → `DESeqDataSetFromTximport`. That function also handles bias-corrected
  counts without adding a second length correction. Neither route is universally superior.
- **3′ tagged/counting assays:** do not length-correct; use original counts with an
  assay-appropriate workflow. The Salmon route here targets full-length bulk data.
- Never submit TPM, FPKM, log counts, VST values, or batch-corrected expression to the
  negative-binomial count model. Library-size normalization is performed by the DE engine.

PyDESeq2 0.5.4 requires non-negative integer counts and has no tximport
average-transcript-length-offset input. Rounding an appropriate estimated-count
matrix is an import step, not a way to turn arbitrary normalized expression into counts.

### Salmon → gene counts (pytximport 0.13.0)

The preferred transcript-to-gene map comes from the exact GTF used to build the
quantification reference. This offline example replaces platform-specific awk syntax:

```python
from pytximport.utils import create_transcript_gene_map_from_annotation

mapping = create_transcript_gene_map_from_annotation(
    "annotation.gtf", source_field="transcript_id", target_field="gene_id",
)
mapping.to_csv("tx2gene.tsv", sep="\t", index=False)
```

A live `create_transcript_gene_map(species="human")` query is not a substitute for
matching the reference release. The helper supports human/mouse and an Ensembl
archive `host`, but no live BioMart query was exercised in this review.

For illustration, the underlying import API is:

```python
from pytximport import tximport

txi = tximport(
    ["quant/s1/quant.sf", "quant/s2/quant.sf"],
    data_type="salmon",
    transcript_gene_map="tx2gene.tsv",
    counts_from_abundance="length_scaled_tpm",
    ignore_transcript_version=False,
    ignore_after_bar=False,
    output_type="anndata",
    return_data=True,
)
counts = txi.to_df().T.round().astype("int64")  # genes × samples
```

The counts builder in colab_counts_and_de.md (Cells 2 and 3) first aggregates transcript counts, abundances and effective lengths
to genes, then applies gene-level length scaling, then rounds once. Scaling individual
transcripts before aggregation is a different calculation.

It requires unique transcript IDs and the same transcript IDs/order across quant files,
checks every quantified transcript has a map entry, and rejects ambiguous mappings.
If the same release puts transcript versions in the FASTA but not the GTF identifiers,
inspect the mismatch and strip versions explicitly: remove only terminal `.N` suffixes, in both the
quant names and the map (`ignore_transcript_version=True` in pytximport plus
`mapping["transcript_id"].str.replace(r"\.\d+$", "", regex=True)`), then confirm no two IDs collide.
Stripping versions does not fix a mismatched annotation.
For GENCODE bar-delimited names, build the Salmon index with `--gencode`.

On nf-core 3.27.0, preserve `*.merged.tx2gene_augmented.tsv`, the mapping actually
used for import. Self-mapped orphan transcripts remain transcript identifiers and
need review before interpreting rows as genes. The counts builder deliberately stops
on missing mappings instead of silently dropping or self-mapping them.

### STAR and featureCounts

STAR `ReadsPerGene.out.tab` starts with four summary rows, then gene ID and three
count columns. The builder requires a verified strandedness: `unstranded`, `forward`,
or `reverse` selects zero-based column 1, 2, or 3. Gene sets must agree across samples;
a missing row is not evidence for zero expression. Do not mix annotations or silently
merge duplicate sample names after filename cleanup.

featureCounts starts with a command comment followed by `Geneid, Chr, Start, End,
Strand, Length` and one column per BAM. The builder accepts non-negative integer
counts, rejects duplicate sample/gene IDs, and rejects fractional output from
`--fraction` instead of truncating it. Preserve whether paired reads were counted
as fragments (`-p --countReadPairs`). Neither importer infers experimental design.

Raw duplicate column labels are rejected before pandas can rename them, including
Salmon tables, transcript maps, featureCounts, samplesheets and metadata. Resolve
the ambiguity in the source instead of choosing one renamed column.

All-zero genes are removed during export. Samples with no counts stop the export.

### Orientation, metadata, design and contrast

PyDESeq2 consumes **samples × genes**. Transpose exactly once and reorder metadata
by sample ID, never by its incidental row position:

```python
import pandas as pd
from pydeseq2.dds import DeseqDataSet
from pydeseq2.ds import DeseqStats

counts = pd.read_csv("counts.csv", index_col=0).T
metadata = pd.read_csv("metadata.csv", index_col=0)
assert counts.index.is_unique and counts.columns.is_unique and metadata.index.is_unique
assert set(metadata.index) == set(counts.index)
metadata = metadata.loc[counts.index]
assert metadata["condition"].notna().all()
assert not metadata["condition"].isin(["", "CHANGE_ME"]).any()

# Include batch only when recorded, non-missing and estimable.
dds = DeseqDataSet(counts=counts, metadata=metadata, design="~condition", n_cpus=1)
dds.deseq2()
stats = DeseqStats(dds, contrast=["condition", "treated", "control"], alpha=0.05, n_cpus=1)
stats.summary()
stats.results_df.to_csv("deseq2_results.csv")
```

The positive log2 fold change above means **treated / control**. For paired samples,
consider `~subject + condition`; for a measured crossed batch, `~batch + condition`.
Check full matrix rank and positive residual degrees of freedom before fitting.
Interactions change the meaning of main effects; use explicit simple effects or a
proper numeric contrast, . Technical lanes are not replicates.

The current Python APIs and an explicit contrast were exercised on small synthetic
data; the example paths and biological labels must be replaced for a real study.

### DE → enrichment

- Preranked GSEA uses all eligible tested genes with finite signed Wald statistics,
  not only significant genes. Resolve duplicate mapped identifiers before ranking;
  record any policy for one-to-many or many-to-one mappings and tied scores.
- ORA uses a prespecified hit rule (for example `padj < 0.05`), separate up/down lists
  when relevant, and the tested, detectable, mapped gene universe as background.
- Use IDs accepted by the chosen organism/library release. Many GMT/Enrichr libraries
  use symbols; g:Profiler also accepts Ensembl IDs. Do not force human capitalization
  onto another species. Retain Ensembl IDs through DE and map only enrichment inputs.


