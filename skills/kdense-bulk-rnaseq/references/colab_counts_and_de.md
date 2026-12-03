# Colab cells: checks, counts matrix and differential expression

These cells run in Google Colab (open colab.research.google.com in the phone's browser, add a code cell, paste, run). pandas, NumPy and Matplotlib are preinstalled. Upload files with the Files panel (folder icon) or mount Google Drive. Cells 1, 2, 4 and 5 were tested on small synthetic inputs; the PyDESeq2 cell follows the original's checked API but was not run for this version.

Never upload identifiable patient data or data you are not allowed to share to a cloud notebook; ask your supervisor first.

## Cell 1: samplesheet and metadata checks

Paste your samplesheet and metadata as text between the triple quotes. File-existence checks are not possible here; check paths on the machine that will run the pipeline.

```python
import csv, io
import pandas as pd

VALID_STRANDEDNESS = {"auto", "forward", "reverse", "unstranded"}

def _no_duplicate_headers(text):
    header = next(csv.reader(io.StringIO(text.lstrip("﻿").strip().splitlines()[0])))
    labels = [h.strip() for h in header]
    if len(labels) != len(set(labels)):
        raise ValueError("duplicate column labels in header; fix the file instead of letting pandas rename them")

def check_samplesheet(text, nfcore=True):
    """text: the samplesheet CSV pasted as a string. Returns (errors, warnings, table)."""
    errors, warnings = [], []
    _no_duplicate_headers(text)
    df = pd.read_csv(io.StringIO(text.strip()), dtype=str, keep_default_na=False)
    df.columns = [c.strip() for c in df.columns]
    df = df.apply(lambda col: col.str.strip())
    if not {"sample", "fastq_1"}.issubset(df.columns):
        return ["samplesheet must have at least 'sample' and 'fastq_1' columns"], warnings, df
    if df.empty:
        errors.append("samplesheet has no sample rows")
    if nfcore and list(df.columns[:4]) != ["sample", "fastq_1", "fastq_2", "strandedness"]:
        errors.append("nf-core requires the first four columns: sample,fastq_1,fastq_2,strandedness")
    has_r2, has_strand = "fastq_2" in df.columns, "strandedness" in df.columns
    if not has_strand:
        warnings.append("no 'strandedness' column; nf-core/rnaseq requires one (use 'auto')")
    seen = {}
    for i, row in df.iterrows():
        ln, sample, r1 = i + 2, row["sample"], row["fastq_1"]
        r2 = row["fastq_2"] if has_r2 else ""
        if not sample: errors.append(f"row {ln}: empty 'sample'")
        if not r1: errors.append(f"row {ln}: empty 'fastq_1'")
        if r1 and r2 and r1 == r2: errors.append(f"row {ln} ({sample}): fastq_1 and fastq_2 are the same file")
        for fp in (r1, r2):
            if fp:
                seen[fp] = seen.get(fp, 0) + 1
                if nfcore and not fp.endswith((".fastq.gz", ".fq.gz")):
                    errors.append(f"row {ln}: nf-core FASTQ must end in .fastq.gz or .fq.gz: {fp}")
        if has_strand:
            s = row["strandedness"]
            if s and s.lower() not in VALID_STRANDEDNESS:
                errors.append(f"row {ln} ({sample}): strandedness '{s}' not in {sorted(VALID_STRANDEDNESS)}")
            elif nfcore and s not in VALID_STRANDEDNESS:
                errors.append(f"row {ln}: nf-core strandedness must be non-empty and lowercase")
    for fp, n in seen.items():
        if n > 1:
            errors.append(f"FASTQ appears {n} times (each file must be unique across both mates): {fp}")
    if has_strand:
        for sample, grp in df.groupby("sample"):
            if grp["strandedness"].str.lower().nunique() > 1:
                errors.append(f"sample '{sample}' has inconsistent strandedness across lanes")
    norm = df["sample"].str.replace(" ", "_", regex=False)
    if df.assign(norm=norm).groupby("norm")["sample"].nunique().gt(1).any():
        errors.append("sample IDs collide after nf-core replaces spaces with underscores")
    if has_r2:
        for sample, grp in df.groupby("sample"):
            if len({"paired" if v else "single" for v in grp["fastq_2"]}) > 1:
                errors.append(f"sample '{sample}' mixes paired-end and single-end rows")
        dup = df["sample"][df["sample"].duplicated()].unique()
        if len(dup):
            warnings.append(f"samples on several rows (will be merged as lanes of one sample): {list(dup)}")
    return errors, warnings, df

def check_metadata(text, sheet=None, condition_col="condition", min_rep=3):
    """text: metadata CSV (first column = sample ID). Returns (errors, warnings)."""
    errors, warnings = [], []
    _no_duplicate_headers(text)
    meta = pd.read_csv(io.StringIO(text.strip()), dtype=str, keep_default_na=False, index_col=0)
    meta.index = meta.index.astype(str).str.strip()
    meta.columns = meta.columns.str.strip()
    meta = meta.apply(lambda col: col.str.strip())
    if meta.index.has_duplicates or (meta.index == "").any():
        return ["metadata sample IDs must be non-empty and unique; repeated rows are not biological replicates"], warnings
    if condition_col not in meta.columns:
        return [f"metadata has no '{condition_col}' column (columns: {list(meta.columns)})"], warnings
    if sheet is not None:
        s_ids, m_ids = set(sheet["sample"].unique()), set(meta.index)
        if s_ids - m_ids: errors.append(f"samples in samplesheet but missing from metadata: {sorted(s_ids - m_ids)}")
        if m_ids - s_ids: warnings.append(f"samples in metadata but not in samplesheet: {sorted(m_ids - s_ids)}")
        meta = meta.loc[meta.index.isin(s_ids)]
    groups = meta[condition_col].replace("", pd.NA).dropna()
    if groups.empty:
        return errors + [f"'{condition_col}' is empty for all samples"], warnings
    if len(groups) != len(meta) or groups.eq("CHANGE_ME").any():
        errors.append(f"'{condition_col}' has missing or CHANGE_ME values")
    if groups.nunique() < 2:
        errors.append(f"'{condition_col}' needs at least two groups for a comparison")
    sizes = groups.value_counts()
    print("group sizes:", sizes.to_dict())
    for level, n in sizes.items():
        if n < 2:
            errors.append(f"group '{level}' has {n} replicate(s); at least 2 biological replicates per group are required")
        elif n < min_rep:
            warnings.append(f"group '{level}' has {n} replicate(s); {min_rep} or more recommended")
    if "batch" in meta.columns and meta["batch"].replace("", pd.NA).notna().any():
        ct = pd.crosstab(meta[condition_col], meta["batch"])
        if ct.shape[0] > 1 and ct.shape[1] > 1 and (ct > 0).sum(axis=0).eq(1).all():
            warnings.append(f"'batch' looks fully confounded with '{condition_col}' (each batch holds one condition): "
                            "the batch effect cannot be separated from the biology")
        print(ct)
    return errors, warnings

def report(errors, warnings):
    for w in warnings: print("  WARN ", w)
    for e in errors: print("  ERROR", e)
    print("FAILED" if errors else "PASSED", f"- {len(errors)} error(s), {len(warnings)} warning(s)")

sheet_text = """sample,fastq_1,fastq_2,strandedness
CONTROL_REP1,/data/ctrl1_R1.fastq.gz,/data/ctrl1_R2.fastq.gz,auto
CONTROL_REP2,/data/ctrl2_R1.fastq.gz,/data/ctrl2_R2.fastq.gz,auto
TREATED_REP1,/data/trt1_R1.fastq.gz,/data/trt1_R2.fastq.gz,auto
TREATED_REP2,/data/trt2_R1.fastq.gz,/data/trt2_R2.fastq.gz,auto
"""
metadata_text = """sample,condition,batch
CONTROL_REP1,control,day1
CONTROL_REP2,control,day2
TREATED_REP1,treated,day1
TREATED_REP2,treated,day2
"""
errors, warnings, sheet = check_samplesheet(sheet_text, nfcore=True)
report(errors, warnings)
report(*check_metadata(metadata_text, sheet, condition_col="condition", min_rep=3))
```

Errors must be fixed before spending compute; warnings need a decision (for example, two replicates per group can be fitted but give fragile results).

## Cell 2: build the counts matrix

Use one builder, matching how the counts were made, for every sample in the comparison.

```python
import hashlib, json
import numpy as np
from pathlib import Path

STAR_STRAND_COL = {"unstranded": 1, "forward": 2, "reverse": 3}   # zero-based column after the gene ID

def clean_sample_name(name):
    name = Path(str(name)).name
    for suf in (".ReadsPerGene.out.tab", ".Aligned.sortedByCoord.out.bam", ".Aligned.out.bam", ".bam", ".sf"):
        if name.endswith(suf):
            name = name[: -len(suf)]
    return name.rstrip(".")

def validate_counts(counts, estimated=False):
    """Reject ambiguous labels and bad values before any integer conversion."""
    if counts.empty:
        raise ValueError("counts matrix is empty")
    for label, values in (("gene", counts.index), ("sample", counts.columns)):
        if values.has_duplicates or values.isna().any() or any(not str(v).strip() for v in values):
            raise ValueError(f"empty or duplicate {label} IDs in counts matrix")
    numeric = counts.apply(pd.to_numeric, errors="raise")
    v = numeric.to_numpy(dtype=float)
    if not np.isfinite(v).all() or (v < 0).any():
        raise ValueError("counts must be finite and non-negative")
    if (v >= 2**63).any():
        raise ValueError("counts exceed the int64 range")
    if not estimated and (v != np.floor(v)).any():
        raise ValueError("fractional counts need an explicit estimated-count workflow; refusing to truncate")
    return numeric.round().astype("int64")

def sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1 << 20), b""):
            h.update(chunk)
    return h.hexdigest()

def from_star(folder, strandedness):
    """folder holds <sample>.ReadsPerGene.out.tab files; strandedness must be verified first."""
    col = STAR_STRAND_COL[strandedness]
    tabs = sorted(Path(folder).glob("*ReadsPerGene.out.tab"))
    if not tabs:
        raise FileNotFoundError(f"no *ReadsPerGene.out.tab under {folder}")
    series, genes = {}, None
    for tab in tabs:
        df = pd.read_csv(tab, sep="\t", header=None, dtype={0: str}, keep_default_na=False)
        if df.shape[1] != 4 or df.iloc[:4, 0].tolist() != ["N_unmapped", "N_multimapping", "N_noFeature", "N_ambiguous"]:
            raise ValueError(f"not a STAR GeneCounts table: {tab}")
        df = df.iloc[4:]
        sample = clean_sample_name(tab.name)
        if sample in series:
            raise ValueError(f"duplicate sample ID after cleaning file names: {sample}")
        s = pd.Series(df[col].values, index=df[0].values)
        validate_counts(s.to_frame(sample))
        if genes is not None and set(s.index) != genes:
            raise ValueError("STAR gene sets differ; check the annotation instead of filling missing genes with zero")
        genes, series[sample] = set(s.index), s
    counts = validate_counts(pd.DataFrame(series))
    counts.index.name = "gene_id"
    counts.attrs["provenance"] = {"source": "star", "strandedness": strandedness, "rounding": "none",
                                  "inputs": [{"path": str(t), "sha256": sha256(t)} for t in tabs]}
    return counts

def from_featurecounts(path):
    """path: the combined featureCounts output (one column per BAM)."""
    text = Path(path).read_text(encoding="utf-8-sig")
    first = next(line for line in text.splitlines() if line.strip() and not line.startswith("#"))
    if len(first.split("\t")) != len(set(h.strip() for h in first.split("\t"))):
        raise ValueError("duplicate column labels in featureCounts header")
    df = pd.read_csv(path, sep="\t", comment="#", dtype={"Geneid": str}, keep_default_na=False)
    meta_cols = ["Geneid", "Chr", "Start", "End", "Strand", "Length"]
    if not set(meta_cols).issubset(df.columns):
        raise ValueError("featureCounts file is missing its annotation columns")
    sample_cols = [c for c in df.columns if c not in meta_cols]
    if not sample_cols:
        raise ValueError("no sample columns found")
    counts = df.set_index("Geneid")[sample_cols]
    counts.columns = [clean_sample_name(c) for c in counts.columns]
    counts = validate_counts(counts)
    counts.index.name = "gene_id"
    counts.attrs["provenance"] = {"source": "featurecounts", "rounding": "none",
                                  "inputs": [{"path": str(path), "sha256": sha256(path)}]}
    return counts

def from_nfcore_length_scaled(path):
    """nf-core/rnaseq salmon.merged.gene_counts_length_scaled.tsv (full-length assays only)."""
    df = pd.read_csv(path, sep="\t")
    df = df.drop(columns=[c for c in ["gene_name"] if c in df.columns]).set_index("gene_id")
    counts = validate_counts(df, estimated=True)        # estimated counts: rounded once to integers
    counts.attrs["provenance"] = {"source": "nf-core salmon length_scaled_tpm", "rounding": "nearest integer",
                                  "inputs": [{"path": str(path), "sha256": sha256(path)}]}
    return counts

def write_outputs(counts, out="counts"):
    prov = dict(counts.attrs.get("provenance", {"source": "unspecified"}))
    counts = validate_counts(counts)
    if (counts.sum(axis=0) <= 0).any():
        raise ValueError("a sample has zero total counts; resolve it before differential expression")
    n_before = counts.shape[0]
    counts = counts[counts.sum(axis=1) > 0]                # all-zero genes carry no information
    Path(out).mkdir(parents=True, exist_ok=True)
    counts.to_csv(f"{out}/counts.csv")
    pd.DataFrame({"condition": ["CHANGE_ME"] * counts.shape[1], "batch": [""] * counts.shape[1]},
                 index=pd.Index(counts.columns, name="sample")).to_csv(f"{out}/metadata_template.csv")
    prov.update({"orientation": "genes_by_samples", "samples": list(counts.columns),
                 "all_zero_genes_removed": n_before - counts.shape[0], "pandas_version": pd.__version__})
    Path(f"{out}/counts_provenance.json").write_text(json.dumps(prov, indent=2) + "\n", encoding="utf-8")
    print(f"genes: {counts.shape[0]} (dropped {n_before - counts.shape[0]} all-zero), samples: {counts.shape[1]}")
    return counts

# Choose ONE of these, then write the outputs:
# counts = from_star("star", strandedness="reverse")          # strandedness verified first (see the table in upstream_recipes.md)
# counts = from_featurecounts("counts/featurecounts.txt")
# counts = from_nfcore_length_scaled("results/star_salmon/salmon.merged.gene_counts_length_scaled.tsv")
# counts = write_outputs(counts, "counts")
```

It writes `counts/counts.csv` (genes x samples, integers), `counts/metadata_template.csv` (fill in `condition` and `batch`, save as `metadata.csv`) and `counts/counts_provenance.json` (input SHA-256 hashes, import mode, sample order). Keep quantifier logs, tool versions and the reference release with them; the provenance file cannot recover what the input files do not record.

## Cell 3: Salmon `quant.sf` files to gene counts (pytximport)

For per-sample Salmon output made outside nf-core. Full-length assays only (not 3′ tag counting).

```python
%pip -q install "pytximport==0.13.0"
from pytximport import tximport
from pathlib import Path

sf_files = sorted(Path("quant").glob("*/quant.sf"))            # quant/<sample>/quant.sf
samples = [f.parent.name for f in sf_files]
assert len(samples) == len(set(samples)), "duplicate sample names"
mapping = pd.read_csv("tx2gene.tsv", sep=None, engine="python", dtype=str, keep_default_na=False)
mapping = mapping[["transcript_id", "gene_id"]]
assert not mapping.eq("").any().any() and not mapping["transcript_id"].duplicated().any()

reference_ids = None
for f in sf_files:                                             # same transcripts, same order, all mapped
    q = pd.read_csv(f, sep="\t", dtype={"Name": str}, keep_default_na=False)
    assert {"Name", "Length", "EffectiveLength", "TPM", "NumReads"} <= set(q.columns), f
    assert not q["Name"].duplicated().any() and q["NumReads"].sum() > 0, f
    assert reference_ids is None or q["Name"].equals(reference_ids), "transcript IDs or order differ between samples"
    reference_ids = q["Name"]
    missing = set(q["Name"]) - set(mapping["transcript_id"])
    assert not missing, f"tx2gene is missing {len(missing)} transcripts, e.g. {sorted(missing)[:5]}"

txi = tximport([str(f) for f in sf_files], data_type="salmon", transcript_gene_map=mapping,
               counts_from_abundance="length_scaled_tpm", ignore_transcript_version=False,
               ignore_after_bar=False, output_type="anndata", return_data=True)
counts = txi.to_df().T                                          # genes x samples
counts.columns = samples
counts.index.name = "gene_id"
counts = validate_counts(counts, estimated=True)               # rounded once to integers
counts.attrs["provenance"] = {"source": "salmon", "counts_from_abundance": "length_scaled_tpm",
                              "assay": "full_length_bulk", "rounding": "nearest integer",
                              "inputs": [{"path": str(f), "sha256": sha256(f)} for f in sf_files]}
counts = write_outputs(counts, "counts")
```

Build `tx2gene.tsv` from the exact GTF used for the Salmon index (`from pytximport.utils import create_transcript_gene_map_from_annotation`, then `create_transcript_gene_map_from_annotation("annotation.gtf", source_field="transcript_id", target_field="gene_id").to_csv("tx2gene.tsv", sep="\t", index=False)`). If transcript versions (`.1`, `.2`) appear in one file but not the other from the same release, inspect the mismatch first; stripping versions must not create duplicate IDs and does not fix a mismatched annotation.

## Cell 4: is the design estimable?

```python
def check_design(metadata, terms):
    """terms: list of metadata columns in the design, e.g. ["batch", "condition"]."""
    X = pd.get_dummies(metadata[terms].astype(str), drop_first=True, dtype=float)
    X.insert(0, "intercept", 1.0)
    rank = np.linalg.matrix_rank(X.to_numpy())
    resid_df = len(metadata) - X.shape[1]
    print(f"design columns: {list(X.columns)}")
    print(f"rank {rank} of {X.shape[1]} columns; residual degrees of freedom {resid_df}")
    ok = rank == X.shape[1] and resid_df > 0
    print("OK: full rank with positive residual degrees of freedom" if ok else
          "PROBLEM: not estimable (confounded or too few samples); change the design, do not drop the batch and claim a clean effect")
    return ok

metadata = pd.read_csv("counts/metadata.csv", index_col=0)
check_design(metadata, ["batch", "condition"])   # list the columns in your design formula
```

A crosstab is only a first look; this checks the whole encoded design matrix. Rank below the number of columns means a factor is confounded with another (for example batch identical to condition), and the effect cannot be separated. Zero residual degrees of freedom means too few samples for the design.

## Cell 5: quick PCA (quality look before trusting any test)

```python
def pca_quicklook(counts_genes_by_samples, metadata, color_by="condition", top=500):
    """log2 counts-per-million + 1 on the most variable genes; a quick QC view, not a substitute for VST."""
    import matplotlib.pyplot as plt
    c = counts_genes_by_samples
    cpm = c / c.sum(axis=0) * 1e6
    logc = np.log2(cpm + 1)
    keep = logc.var(axis=1).sort_values(ascending=False).index[:top]
    X = logc.loc[keep].T
    X = X - X.mean(axis=0)
    U, S, Vt = np.linalg.svd(X.to_numpy(), full_matrices=False)
    var = S**2 / (S**2).sum()
    pcs = pd.DataFrame(U[:, :2] * S[:2], index=X.index, columns=["PC1", "PC2"])
    meta = metadata.loc[pcs.index]
    fig, ax = plt.subplots(figsize=(4.5, 3.5))
    markers = "osD^v<>p*"
    for k, (level, idx) in enumerate(meta.groupby(color_by).groups.items()):
        ax.scatter(pcs.loc[idx, "PC1"], pcs.loc[idx, "PC2"], label=str(level), marker=markers[k % len(markers)])
    for s in pcs.index:
        ax.annotate(s, pcs.loc[s], fontsize=7)
    ax.set_xlabel(f"PC1 ({var[0]:.0%})"); ax.set_ylabel(f"PC2 ({var[1]:.0%})"); ax.legend(title=color_by)
    plt.tight_layout(); plt.show()
    return pcs

counts = pd.read_csv("counts/counts.csv", index_col=0)
pcs = pca_quicklook(counts, metadata, color_by="condition")
```

Do replicates cluster together? Does PC1 separate the condition or a batch? Does one sample sit far from its group (possible swap or failed library)? Colour by `batch` as well. This uses log counts per million for a quick view; PyDESeq2's variance-stabilized values are better for final figures.

## Cell 6: PyDESeq2 with an explicit contrast

```python
%pip -q install "pydeseq2==0.5.4"
import pandas as pd
from pydeseq2.dds import DeseqDataSet
from pydeseq2.ds import DeseqStats

counts = pd.read_csv("counts/counts.csv", index_col=0).T       # PyDESeq2 wants samples x genes: transpose exactly once
metadata = pd.read_csv("counts/metadata.csv", index_col=0)
assert counts.index.is_unique and counts.columns.is_unique and metadata.index.is_unique
assert set(metadata.index) == set(counts.index)
metadata = metadata.loc[counts.index]                          # align by sample ID, never by row position
assert metadata["condition"].notna().all()
assert not metadata["condition"].isin(["", "CHANGE_ME"]).any()

# Include batch only when recorded, non-missing and estimable (Cell 4), e.g. design="~batch + condition".
dds = DeseqDataSet(counts=counts, metadata=metadata, design="~condition", n_cpus=1)
dds.deseq2()
stats = DeseqStats(dds, contrast=["condition", "treated", "control"], alpha=0.05, n_cpus=1)
stats.summary()
res = stats.results_df
res.to_csv("deseq2_results.csv")
print((res["padj"] < 0.05).sum(), "genes with padj < 0.05")
```

A positive log2 fold change means treated / control. For paired samples consider `~subject + condition`.

## Cell 7: p-value histogram

```python
import matplotlib.pyplot as plt
p = res["pvalue"].dropna()
plt.figure(figsize=(4, 3))
plt.hist(p, bins=20, range=(0, 1), edgecolor="black")
plt.xlabel("p-value"); plt.ylabel("genes"); plt.tight_layout(); plt.show()
```

With a calibrated test, null genes give a flat histogram; real signal adds a peak near zero. Low-count genes and filtering can change the shape. A peak near one or a U-shape calls for checking counts, outliers, filtering and covariates, not for tuning the model or dropping samples until the histogram looks nicer.
