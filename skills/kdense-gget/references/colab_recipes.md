# Colab recipes

Open a new notebook at colab.research.google.com in the phone's browser. These cells contact public databases, so results depend on the services being up; an error means "try again later or use the website", never "no result". The recipes are illustrative and were checked against gget 0.30.8 signatures, not run here.

## Cell 0: install and record versions

```python
import platform, sys
print("Python", platform.python_version())
# gget 0.30.8 needs Python 3.12+. If Colab runs 3.12 or newer, pin it for reproducibility:
#   %pip -q install "gget==0.30.8"
# otherwise let pip choose the newest compatible release:
#   %pip -q install gget
```

Run the matching `%pip` line in its own cell (remove the `#`), then:

```python
import gget, datetime
import pandas as pd
from pathlib import Path
print("gget", gget.__version__, "| date", datetime.date.today())
```

To use your own files (gene lists, FASTA): `from google.colab import files; files.upload()`. To save results: `df.to_csv("name.csv")` and download from the Files panel.

## Cell 1: one-gene profile (the original's gene analysis script)

```python
SYMBOL = "TP53"                 # exact gene symbol
SPECIES = "homo_sapiens"        # or "mus_musculus"
PREFIX = SYMBOL.lower()

# 1. Search, then require exactly one exact symbol match
hits = gget.search([SYMBOL], species=SPECIES)
if hits is None or hits.empty:
    raise RuntimeError("Search returned nothing or failed: not proof the gene does not exist")
exact = hits.loc[hits["gene_name"].eq(SYMBOL)].drop_duplicates("ensembl_id")
if len(exact) != 1:
    print(hits[["ensembl_id", "gene_name", "ensembl_description"]].head(20))
    raise ValueError(f"Expected one exact match for {SYMBOL}, found {len(exact)}; choose explicitly")
gene_id = exact["ensembl_id"].iloc[0]
print("Ensembl ID:", gene_id, "|", exact["ensembl_description"].iloc[0])

# 2. Annotation (index = query ID; keep it)
info = gget.info([gene_id], pdb=True)
if info is None or info.empty:
    raise RuntimeError("No annotation returned: service failure, not a missing gene")
info.to_csv(f"{PREFIX}_info.csv", index_label="query_ensembl_id")
for col in ["uniprot_id", "pdb_id", "primary_gene_name", "ensembl_gene_name"]:
    if col in info.columns:
        print(col, ":", info[col].iloc[0])

# 3. Sequences: nucleotide is GENOMIC (with introns), not the CDS
def fasta_text(lines):
    return "\n".join(lines) + "\n"
nuc = gget.seq([gene_id])
prot = gget.seq([gene_id], translate=True)
if not nuc or not prot:
    raise RuntimeError("Sequence retrieval failed; no empty files written")
Path(f"{PREFIX}_nucleotide.fasta").write_text(fasta_text(nuc))
Path(f"{PREFIX}_protein.fasta").write_text(fasta_text(prot))

archs_species = {"homo_sapiens": "human", "human": "human",
                 "mus_musculus": "mouse", "mouse": "mouse"}.get(SPECIES)

# 4. Tissue expression (human or mouse only)
try:
    if archs_species is None:
        raise ValueError("ARCHS4 tissue mode supports only human and mouse")
    tissue = gget.archs4(SYMBOL, which="tissue", species=archs_species)
    print(tissue.nlargest(5, "median")[["id", "median"]])
except Exception as e:
    print("Tissue expression unavailable:", e)

# 5. Co-expressed genes (human data only)
try:
    if archs_species != "human":
        raise ValueError("ARCHS4 correlation uses human data")
    corr = gget.archs4(SYMBOL, which="correlation")
    print(corr.head(10)[["gene_symbol", "pearson_correlation"]])
except Exception as e:
    print("Correlation unavailable:", e)

# 6-7. Disease and drug associations (human Ensembl IDs only; first 10 rows, not complete)
try:
    if archs_species != "human":
        raise ValueError("Open Targets needs a human Ensembl gene ID")
    dis = gget.opentargets(gene_id, resource="diseases", limit=10)
    print(dis.head(5)[["disease.name", "score"]])
    drugs = gget.opentargets(gene_id, resource="drugs", limit=10)
    print(f"{len(drugs)} drug rows" if len(drugs) else "No drug rows in this slice")
except Exception as e:
    print("Open Targets unavailable:", e)
```

Remind the student: association scores are not causal probabilities, and a listed drug is not a treatment recommendation.

## Cell 2: enrichment (the original's enrichment pipeline)

```python
selected = [g.strip() for g in Path("selected_genes.txt").read_text().splitlines() if g.strip()]
tested = [g.strip() for g in Path("tested_genes.txt").read_text().splitlines() if g.strip()]   # or None
SPECIES = "human"   # human, mouse, fly, yeast, worm, fish

if not selected:
    raise ValueError("Gene list must not be empty")
if tested is not None:
    if SPECIES not in {"human", "mouse"}:
        raise ValueError("Custom backgrounds are supported only for human and mouse")
    missing = set(selected) - set(tested)
    if missing:
        raise ValueError(f"{len(missing)} selected genes are not in the tested background, e.g. {sorted(missing)[:5]}")

if SPECIES in {"human", "mouse"}:
    libraries = {"pathway": "KEGG_2021_Human", "ontology": "GO_Biological_Process_2021",
                 "transcription": "ChEA_2016", "diseases_drugs": "GWAS_Catalog_2019",
                 "celltypes": "PanglaoDB_Augmented_2021"}
else:
    libraries = {"library_1": "FULL_SPECIES_SPECIFIC_LIBRARY_NAME"}   # must be set; check it exists in Enrichr

results = {}
for key, lib in libraries.items():
    try:
        res = gget.enrichr(selected, database=lib, species=SPECIES, background_list=tested, plot=False)
    except Exception as e:
        print(lib, "error:", e); continue
    if res is None or len(res) == 0:
        print(lib, ": no rows returned; significance has NOT been assessed"); continue
    res.to_csv(f"enrichment_{key}.csv", index=False)
    results[key] = res
    print(f"\n{lib}: top terms")
    print(res.head(5)[["path_name", "adj_p_val", "overlapping_genes"]])

summary = pd.DataFrame([{"Library": libraries[k], "Rows": len(r), "Top term": r.iloc[0]["path_name"],
                         "Top adjusted p": r.iloc[0]["adj_p_val"],
                         "Terms with adj p < 0.05": int((r["adj_p_val"] < 0.05).sum())}
                        for k, r in results.items()])
print(summary.to_string(index=False))
print("Submitted genes:", len(selected), "| background:", len(tested) if tested else "Enrichr default")
```

Things to report: full library names (with year), background used, number of genes submitted and mapped, adjusted p-values. Library years are fixed snapshots, not the newest annotations. A list chosen by co-expression needs a background of genes that were eligible for that selection.

## Cell 3: small batch of sequences: BLAST then alignment

```python
import re
records, name, seq = [], None, []
for line in Path("sequences.fasta").read_text().splitlines():
    if line.startswith(">"):
        if name: records.append((name, "".join(seq)))
        name, seq = line[1:].strip(), []
    elif line.strip():
        seq.append(line.strip())
if name: records.append((name, "".join(seq)))
print(len(records), "sequences")      # keep this small: remote BLAST is not for big batches

used = set()
for name, s in records:
    try:
        hits = gget.blast(s, limit=10)          # program and database inferred; set database="swissprot" etc. if needed
    except Exception as e:
        print(name, "BLAST error:", e); continue
    stem = re.sub(r"[^A-Za-z0-9_.-]", "_", name).strip(".")[:100] or "sequence"
    out, k = stem, 2
    while out in used:
        out, k = f"{stem}_{k}", k + 1
    used.add(out)
    hits.to_csv(f"{out}_blast.csv", index=False)
    if len(hits):
        top = hits.iloc[0]
        print(name, "| top hit:", top["Description"], "| max score:", top["Max Score"], "| query cover:", top["Query Coverage"])

if len(records) > 1:
    gget.muscle("sequences.fasta", out="alignment.afa")   # returns None; may fail if the binary is incompatible
```

When reading hits, look at E-value, identity and coverage together. Structure prediction is not part of this recipe.

## Cell 4: orthologs, alignment and a structure

```python
orth = gget.bgee("ENSG00000169174", type="orthologs")    # human PCSK9 (example)
print(orth[["gene_id", "gene_name", "species"]])
mouse = orth.loc[orth["species"].eq("musculus")]
if len(mouse) != 1:
    raise ValueError("Choose the intended mouse ortholog explicitly")
h = gget.seq("ENSG00000169174", translate=True)
m = gget.seq(mouse.iloc[0]["gene_id"], translate=True)
if not h or not m:
    raise RuntimeError("Sequence retrieval failed")
Path("orthologs.fasta").write_text("\n".join(h + m) + "\n")   # flat list of lines, not nested lists
gget.muscle("orthologs.fasta", out="orthologs.afa")

smap = gget.g2p("TP53", uniprot_id="P04637", resource="map")
if smap is not None:
    print(smap[["UniProt Isoform", "PDB Ids List"]])
structure = gget.pdb("1TUP", resource="mmcif")
if structure is not None:
    Path("1TUP.cif").write_text(structure)
```

Check one-to-many orthology, chain sequence, residue numbering, coverage, method and resolution before comparing.

## Cell 5: applying a coding variant (tested in the original)

```python
cds = "ATCGCTAAGCT"
assert cds[3] == "G"                 # c.4 is 1-based, so index 3
mutated = gget.mutate(cds, "c.4G>T", verbose=False)
assert mutated == ["ATCTCTAAGCT"]
```

For real variants, first get the exact transcript-version CDS and confirm the reference base and reading frame. Genomic sequences, UTRs, introns, minus-strand coordinates and other isoforms cannot be swapped in.

## Cell 6: scoped single-cell look (optional, heavy)

Needs `gget.setup("cellxgene")` and Python 3.12 or 3.13. Pick a dated Census release and one dataset first.

```python
census_version = "2025-11-08"                        # confirm it is available
dataset_id = "REPLACE_WITH_SELECTED_DATASET_UUID"
meta = gget.cellxgene(dataset_id=dataset_id, species="homo_sapiens", census_version=census_version,
                      meta_only=True, column_names=["dataset_id", "donor_id", "cell_type", "is_primary_data"])
print("cells selected:", len(meta))                  # rows are cells; gene filter ignored here
adata = gget.cellxgene(gene=["ACE2", "TMPRSS2"], dataset_id=dataset_id,
                       species="homo_sapiens", census_version=census_version)
for sym in ["ACE2", "TMPRSS2"]:
    sel = adata[:, adata.var["feature_name"].eq(sym).to_numpy()]    # var names may be Ensembl IDs
    if sel.n_vars == 1 and sel.n_obs:
        print(sym, "fraction of cells with nonzero raw count:", float((sel.X > 0).sum() / sel.n_obs))
```

Do not apply whole-transcriptome quality filters (e.g. minimum 200 genes per cell) or normalization to a two-gene download; that removes every cell or distorts values. Account for assay, dataset, donor, duplicate primary data and batch before comparing.

## Cell 7: reference files

Python returns links only: `gget.ref("homo_sapiens", which=["gtf", "cdna"], release=110)`. Download the listed files from the links into a dedicated folder, record checksums, and do not mix that release with unrecorded current annotations.
