---
name: kdense-gget
description: Guides quick lookups in public genomics and protein databases (Ensembl, UniProt, NCBI BLAST, UCSC BLAT, RCSB PDB, ARCHS4, Enrichr, Bgee, Open Targets, cBioPortal, CELLxGENE, NCBI Virus) using the gget toolkit in Google Colab or the databases' own websites in a phone browser. Covers finding a gene's identifiers and sequences, BLAST and alignment, structures, expression, gene-set enrichment, disease and drug associations and viral sequences, with the checks needed to avoid wrong IDs, wrong sequences and overclaimed results. Use when a student wants to look up or compare genes or proteins, plan a small bioinformatics query, or interpret database output they paste or screenshot.
license: BSD-2-Clause
---

# Gene and Protein Database Lookups (gget)

Helps a student answer biology questions with public databases: what a gene is and where it is expressed, what its protein sequence and structure look like, which sequences resemble a mystery sequence, which pathways a list of genes points to, and which diseases or drugs are linked to a gene. The gget toolkit queries more than 20 of these databases from one Python package; it runs in Google Colab. Every lookup can also be done by hand on the database's website. Claude plans the query, writes the code or the click path, and checks the results the student brings back.

## What to give me

- The question in one sentence (e.g. "Which tissues express ACE2?", "What is this DNA sequence?", "Are my 40 genes enriched in a pathway?").
- The gene names, IDs or sequences, and the species (human, mouse, fly...).
- How you will run it: Google Colab (free, in the phone browser) or the database websites directly.
- Any output you already have: paste tables or FASTA text, or send screenshots.

Ask for missing details one at a time, starting with the species, because gene names and databases differ between species.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which gene record, which database or library, which background list, which hits to trust). Claude cannot query these databases from the chat unless a web or code tool is available in this conversation; if one is, it may be used, and results must be labelled with the source and date. Never invent identifiers, sequences, BLAST hits, scores, p-values or database contents. Facts recalled from memory (e.g. a well-known gene ID) must be marked "to verify" and checked against the database.

### Workflow

1. **Frame the query.** Name the question, species, genome assembly if positions matter (e.g. human GRCh38 / hg38), and which module or website answers it (table below; details in [references/modules_and_websites.md](references/modules_and_websites.md)).
2. **Resolve identity exactly.** Gene search matches names, descriptions and synonyms, so "TP53" can return other genes first. Keep only rows whose gene name exactly equals the symbol; if there is not exactly one, stop and ask the student to choose. Never take the first search hit. Symbols are case-sensitive in some resources (human PAX7, mouse Pax7).
3. **Choose the right sequence.** A gene's nucleotide sequence from Ensembl is genomic (with introns), not the coding sequence (CDS). Protein isoforms are separate records. Before using a mutation written as `c.` position (e.g. c.4G>T, 1-based along the CDS), get the exact transcript version's CDS and confirm the reference base.
4. **Run the lookup** in Colab (code in [references/colab_recipes.md](references/colab_recipes.md)) or on the website. Record inputs, species, assembly, database release, date, software version and any warnings.
5. **Separate failure from absence.** An error, timeout, empty table or missing optional package is "unknown", not "no result". Services change and sometimes break; say so instead of concluding that a gene, mutation or enrichment does not exist.
6. **Check limits.** Most results are capped (`limit`, first page only, default page sizes). Filters in Open Targets are applied after the limit. Never describe a capped result as complete.
7. **Interpret cautiously** with the checks below, then write the query record (Output).

| Question | gget module | Website |
|---|---|---|
| Find a gene and its IDs | `search`, `info` | Ensembl, NCBI Gene, UniProt |
| Get DNA or protein sequence | `seq` | Ensembl gene or transcript page, UniProt entry |
| Reference genome files | `ref` | Ensembl downloads (FTP) |
| What is this sequence? | `blast` | NCBI BLAST |
| Where is it in the genome? | `blat` | UCSC BLAT |
| Align several sequences | `muscle` | EMBL-EBI MUSCLE or Clustal Omega |
| Protein structure | `pdb`, `g2p` | RCSB PDB, Broad G2P portal |
| Predicted structure | (`alphafold` wrapper is deprecated) | AlphaFold Protein Structure Database |
| Short protein motifs | `elm` | ELM (elm.eu.org) |
| Tissue expression, co-expressed genes | `archs4`, `bgee` | ARCHS4, Bgee |
| Single-cell expression | `cellxgene` | CZ CELLxGENE Discover |
| Pathway / ontology enrichment | `enrichr` | Enrichr |
| Orthologs in other species | `bgee` | Bgee, Ensembl Compara |
| Disease and drug links | `opentargets` | Open Targets Platform |
| Cancer mutations | `cbio`, `cosmic` | cBioPortal, COSMIC (account and licence) |
| Viral sequences | `virus` | NCBI Virus |
| Mouse cell-type specificity | `8cube` | 8cubeDB |
| Apply a mutation to a sequence | `mutate` | By hand or Colab |

### Interpretation checks

- **BLAST**: look at E-value, percent identity and query coverage together, not just the top description. Never pull a PDB ID out of free-text hit descriptions. A short or low-complexity query can give misleading hits. Remote BLAST is for a few sequences; large batches belong to local tools.
- **BLAT and positions**: confirm assembly, strand and coordinates before mapping variants.
- **Structures**: check chain, residue numbering and coverage, ligands, experimental method and resolution. A predicted structure's confidence score is not experimental validation.
- **Expression**: ARCHS4 correlations are human-only; correlation is not causation. ARCHS4 bulk values and single-cell counts are different measurements; do not compare their sizes. In CELLxGENE metadata, rows are cells, not datasets.
- **Enrichment**: give a background list of the genes that were actually tested or eligible (human and mouse only); the selected genes must be part of it. Record the full library name with its year (e.g. GO_Biological_Process_2021), not a shortcut. Use adjusted p-values and report how many genes mapped. Enrichr returns rows whether or not they are significant; an empty result is not proof of no enrichment. Other species need full species-specific library names and no custom background. Submitting a gene list uploads it to a public service.
- **Open Targets**: the association score is not a causal probability; an associated drug is not a treatment recommendation; clinical stage is text (e.g. PHASE2, APPROVAL). Do not call a target "validated" from these queries.
- **Cancer data**: record study, sample counts (denominators), assembly and mutation definitions. COSMIC requires an account and a licence for commercial use; never put passwords or keys in a notebook or chat.
- **Mutations**: applying a variant to a sequence says nothing about frequency, pathogenicity or function.
- **Viral downloads**: always use restrictive filters (host, completeness, length, dates); never download everything.

## Output

```markdown
## Query record
Question | Species and assembly | Inputs (exact IDs) | Tool or website | Database release / date | gget version (if used)
Limits applied (limit, page, filters) | Warnings or failures

## Results
Table of the key rows (with the columns that matter, e.g. gene_name, ensembl_id; E-value, identity, coverage; path_name, adj_p_val, overlapping genes)

## What this shows / does not show
Plain-language reading, with the checks above
Next step
```

For code requests, give complete Colab cells. For a website route, give numbered taps and what to copy back into the chat.

## Limits of the phone version

The original ran gget locally from a command line with three helper scripts (single-gene profile, enrichment pipeline, batch BLAST and alignment). Here those become Colab cells with the same checks or website click paths. Local aligners (DIAMOND, local MUSCLE binaries), large single-cell or viral downloads, COSMIC downloads and the deprecated AlphaFold and GPT wrappers are not covered.
