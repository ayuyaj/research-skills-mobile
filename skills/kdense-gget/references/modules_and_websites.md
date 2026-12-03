# Modules, parameters, websites and data-source limits

Written for gget 0.30.8 (needs Python 3.12 or newer). Python argument names usually match the long command-line options without dashes (e.g. `--census_version` becomes `census_version=...`). In Colab, `help(gget.info)` or `inspect.signature(gget.info)` shows the exact arguments of the installed version. Databases change their structure over time, so a pinned gget version does not freeze the data; record the date and release.

Website routes are given by site name; search the name in the phone's browser.

## 1. Reference and gene information

**ref** (Ensembl reference files). `gget.ref("homo_sapiens", which=["gtf", "cdna"], release=110)` returns links and metadata (types: gtf, cdna, dna, cds, cdrna, pep). Python cannot download; the command-line `-d` flag downloads. Options: list vertebrate species, list invertebrate species, FTP links only. Bacteria are not supported. Choose an explicit release; `info` and `seq` always use current data and do not follow that release. Website: Ensembl > Downloads (FTP site).

**search** (gene search). `gget.search(["gaba", "gamma-aminobutyric"], species="homo_sapiens", andor="or", id_type="gene", limit=...)`. Returns `ensembl_id`, `gene_name`, `ensembl_description`, `ext_ref_description`, `biotype`, `synonym`, `url`. Matches names, descriptions and synonyms by substring; `limit=1` is not an exact match; `limit` caps results locally. Always filter to an exact `gene_name` and require one unique row. Website: type the symbol in the Ensembl search box, choose the species, open the result whose name matches exactly.

**info** (gene and transcript details from Ensembl, UniProt and NCBI). `gget.info(["ENSG00000034713"], pdb=True)`. Up to about 1000 IDs per call. Returns a table indexed by the query ID with columns such as `uniprot_id`, `ncbi_gene_id`, `primary_gene_name`, `ensembl_gene_name`, synonyms, protein names, descriptions, biotype, canonical transcript, and `pdb_id` (may be a list). Keep the index when saving (`to_csv(..., index_label="query_ensembl_id")`). Versioned IDs are resolved against current data. Note: in the original's review (September 2026) the Ensembl REST service behind `info` and `seq` returned errors; that is a service failure, not a missing gene. Website: Ensembl gene page, NCBI Gene, UniProt entry.

**seq** (sequences). `gget.seq(["ENSG..."], translate=True, isoforms=True)`. Python returns a list of alternating FASTA header and sequence lines, or None on failure. Nucleotide output for a gene ID is genomic, not CDS; protein isoforms are separate records; the isoform list is not guaranteed complete. Website: Ensembl transcript page > Exons or cDNA/CDS export; UniProt entry > Sequence (FASTA download).

## 2. Sequence analysis and alignment

**blast** (NCBI BLAST, a remote search job). `gget.blast(seq, database="swissprot", limit=10, expect=10.0)`. Programs blastn, blastp, blastx, tblastn, tblastx (auto-detected). Databases: nucleotide nt, refseq_rna, pdbnt; protein nr, swissprot, pdbaa, refseq_protein. Options: low-complexity filter, MegaBLAST off (blastn). `limit` is the number of hits, default 50. Respect NCBI's usage rules; use local tools for big batches. Website: NCBI BLAST, choose the program (blastp for protein, blastn for DNA), paste the sequence, pick the database.

**blat** (UCSC). `gget.blat("ATCG...", assembly="human")` (human = hg38, mouse = mm39, and others). Returns genome, query size, positions, matches, mismatches, alignment percentage. UCSC may throttle requests. Website: UCSC Genome Browser > Tools > BLAT.

**muscle** (multiple alignment, Muscle5). `gget.muscle("seqs.fasta", out="aligned.afa")` writes the file and returns None; `super5=True` for large sets. Needs a working local binary (it failed on one test machine). Website: EMBL-EBI MUSCLE or Clustal Omega.

**diamond** (fast local protein alignment). `gget.diamond(query, reference="ref.fasta", sensitivity="very-sensitive", threads=4, translated=False)`. A reference is always required. Needs a local binary; mainly for larger work.

## 3. Structures and proteins

**pdb** (RCSB Protein Data Bank). `gget.pdb("1TUP", resource="mmcif")` returns structure text; resources also include `entry`, `pubmed`, `assembly` and entity types (with an `identifier`). The default PDB format can silently fall back to mmCIF, so ask for mmCIF explicitly and save with the matching extension. Website: RCSB PDB entry page (3D view with Mol*).

**g2p** (Broad Genomics 2 Proteins: residue annotations, isoform and structure maps). `gget.g2p("TP53", uniprot_id="P04637", resource="map")`; `resource` is `features`, `map` or `alignment` (alignment needs the canonical UniProt ID and an alternative isoform). `residues=[175, 248, 273]` filters positions after download. Give the gene and UniProt pair: gene-only lookup picks the first reviewed human match. Returns a table or None on network failure. The public API does not include ClinVar or gnomAD variant overlays; per-residue scores need their own calibration and do not establish pathogenicity.

**elm** (eukaryotic linear motifs; needs `gget.setup("elm")`, a database download). Returns two tables: motifs found in orthologs and motifs matched directly by pattern in the input. A short motif match alone does not show function. Website: ELM.

**alphafold**: the gget wrapper is deprecated and unmaintained (multi-gigabyte setup). For existing predicted structures use the AlphaFold Protein Structure Database website; more recycles never guarantee accuracy.

## 4. Expression and disease

**archs4**. Correlation: `gget.archs4("ACE2", which="correlation", gene_count=100)` returns `gene_symbol`, `pearson_correlation`; human only, whatever the species argument. Tissue: `gget.archs4("ACE2", which="tissue", species="human")` returns `id` (hierarchical tissue label), `min`, `q1`, `median`, `q3`, `max`; human or mouse. Website: ARCHS4.

**cellxgene** (CZ CELLxGENE Census single-cell data; needs `gget.setup("cellxgene")`, Python 3.12 or 3.13). Gene names are case-sensitive. Filters: tissue, cell_type, species (human, mouse and some primates in newer releases), disease, development_stage, sex, assay, dataset_id, donor_id, suspension_type. Pin a dated `census_version`. Returns an AnnData object with raw counts; `meta_only=True` returns a table of **cells** and ignores the gene filter. A small gene set can still select millions of cells; scope by dataset first. Website: CELLxGENE Discover > Gene Expression.

**enrichr**. `gget.enrichr(genes, database="GO_Biological_Process_2021", species="human", background_list=tested, plot=False)`. Shortcuts (human and mouse only): pathway = KEGG_2021_Human, transcription = ChEA_2016, ontology = GO_Biological_Process_2021, diseases_drugs = GWAS_Catalog_2019, celltypes = PanglaoDB_Augmented_2021, kinase_interactions = KEA_2015. Fly, yeast, worm and fish need full species-specific library names and cannot take a custom background. Ensembl IDs need `ensembl=True` (and `ensembl_bkg=True` for the background). Returns `rank`, `path_name`, `p_val`, `z_score`, `combined_score`, `overlapping_genes`, `adj_p_val`, `database`. No automatic significance cut-off. Website: Enrichr (paste the list, then open each library tab; the website's background option differs, so state which was used).

**bgee**. `gget.bgee("ENSG00000169194", type="orthologs")` (one gene) or `type="expression"` (several IDs from one species). Expression calls describe presence and confidence, not a differential-expression experiment. Website: Bgee.

**opentargets** (human Ensembl gene IDs). `gget.opentargets(gene_id, resource="diseases", limit=10)`; resources: diseases, drugs, tractability, pharmacogenetics, expression, depmap, interactions. Columns are dot-separated: diseases `disease.id`, `disease.name`, `score`; drugs `drug.name`, `drug.drugType`, `drug.maximumClinicalStage`; expression `median/min/q1/q3/max/unit`, `tissueBiosample.*`, `datasourceId`; interactions `intA`, `targetB.id`, `targetB.approvedSymbol`, `score`. Filters (Python dict, exact match, AND logic) are applied locally after `limit`; expression fetches one page (up to 3000 rows); other resources use the server's default page; `limit=None` is still not a complete export. Columns that are entirely empty are dropped and single-item lists can collapse; inspect columns before joining. Website: Open Targets Platform (target page > associated diseases, known drugs).

**cbio** (cBioPortal; needs `gget.setup("cbio")`). `gget.cbio_search(["breast"])` finds study IDs (an empty result with an error message is not "no studies"); `gget.cbio_plot(["msk_impact_2017"], ["EGFR", "TP53"], stratification="tissue", variation_type="mutation_occurrences")` downloads study data and draws a heatmap. Record study IDs and sample denominators. Website: cBioPortal (query genes across selected studies, OncoPrint tab).

**cosmic**: searches a downloaded COSMIC table; downloading needs a COSMIC account, and commercial use needs a licence. Use the interactive prompt for credentials; never type passwords into a notebook cell, command or chat. A missing file is not a zero-mutation result. Website: COSMIC (free registration for academic use).

## 5. Viruses and mouse specificity

**virus** (NCBI Virus). `gget.virus("Zika virus", host="human", nuc_completeness="complete", min_seq_length=..., outfolder="zika_data")`. Accessions with `is_accession=True`; faster cached paths for SARS-CoV-2 and influenza A. Writes FASTA, CSV, JSONL and a command summary; keep the summary. Resume interrupted runs with the baseline and merge options. Never use the download-all option without strict filters (it can try to fetch every virus). Website: NCBI Virus.

**8cube** (mouse single-nucleus specificity and expression). `from gget import specificity, psi_block, gene_expression`; each takes a list of genes (not a bare string); block and expression also need `analysis_level` and `analysis_type` (e.g. "Kidney", "Sex:Celltype"). Website: 8cubeDB.

## 6. Other tools

**mutate**: applies mutations such as `c.4G>T` (1-based CDS position) to a supplied sequence: `gget.mutate("ATCGCTAAGCT", "c.4G>T")` gives `["ATCTCTAAGCT"]` (checked in the original). Check the reference base first. It does not judge functional impact.

**gpt**: deprecated wrapper for an old text-generation interface; not used.

**setup**: `gget.setup("elm" | "cellxgene" | "cbio")` installs or downloads optional parts.

## Data-source contracts in brief

- A public database answer depends on species, assembly, release and date; record all four.
- Ensembl REST errors (seen in the original's review) are transport failures, not missing biology.
- UniProt lookups prefer reviewed entries and do not page through all results.
- BLAST is a queued job; `limit` controls hits shown, not database completeness.
- Enrichr, BLAST and other web services receive whatever you submit; do not submit private or patient data.
- Most public queries need no key. COSMIC downloads need an account; an NCBI API key only raises rate limits.
- Cite gget (Luebbert and Pachter, 2023, Bioinformatics, doi 10.1093/bioinformatics/btac836) and each database used.
