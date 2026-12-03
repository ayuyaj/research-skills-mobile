---
name: kdense-rdkit
description: Guides cheminformatics work with the RDKit library in Google Colab, covering reading SMILES and SDF structures, checking and standardizing molecules, calculating descriptors such as molecular weight, logP, TPSA and hydrogen-bond counts, drug-likeness rules, fingerprints and Tanimoto similarity, SMARTS substructure searches, reactions, 2D drawings and 3D conformers. Use when a student wants to analyse or compare molecules, filter a list of compounds, write or debug RDKit code, understand SMILES or SMARTS, or interpret descriptor, similarity or substructure results without overclaiming what they mean.
license: BSD-3-Clause
---

# RDKit Cheminformatics

Helps a student work with molecules as data: turn a structure written as text (SMILES, e.g. `CCO` for ethanol) into a molecule object, calculate its properties, compare it with other molecules, search for chemical groups, and draw it. RDKit is a free Python library; it runs in Google Colab from a phone browser. Claude explains the chemistry and the code, writes complete notebook cells, and interprets the numbers the student pastes back.

## What to give me

- The molecules: SMILES strings, names (Claude can suggest a SMILES but it must be checked against PubChem or another database), or a file (SMILES list or SDF).
- The goal: properties of one molecule, a drug-likeness check, "which of these are most similar to X?", "which contain a carboxylic acid?", a picture, a 3D shape, or debugging code.
- Any output or error you already have (paste text or send a screenshot).

Ask for missing details one at a time, starting with the exact structures, because a wrong SMILES gives confident but wrong results.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the structures and their charge or salt form, the fingerprint type and similarity threshold, the patterns to search, the cut-offs). Code runs in Google Colab (free, nothing installed on the phone); if a code tool is available in this chat it may be used, but do not claim RDKit results unless they were actually computed. Never invent descriptor values, similarity scores or match results; small molecules can be reasoned about by hand (counting atoms, spotting groups), but label that as hand reasoning. Teach SMILES and SMARTS notation as it comes up.

### Workflow

1. **Get valid structures.** Parse each SMILES and reject `None` (parse failure) and empty molecules (an empty string gives a zero-atom molecule). Keep each record's original line or record number and name, so results can be traced back even after invalid rows are dropped. Use `DetectChemistryProblems` to explain failures (e.g. a carbon with five bonds, an aromatic ring that cannot be drawn with alternating bonds). Sanitization checks valence and aromaticity; it is not proof that a molecule is stable, real or makeable.
2. **Decide the identity policy before comparing.** Canonical isomeric SMILES records one molecular graph for one RDKit version. It does not merge tautomers, choose a protonation state for a pH, remove salts or fill in missing stereochemistry. Salt stripping (keep the largest fragment), neutralizing charges and tautomer choice are separate, deliberate choices; record each one and keep the original structure. `Cleanup` does not remove salts.
3. **Calculate** descriptors, fingerprints or matches (Colab cells in [references/colab_toolkit.md](references/colab_toolkit.md)). Record the RDKit version, fingerprint settings and any cut-offs.
4. **Check** results with the rules below before interpreting.
5. **Report** using the Output format, including what the numbers do not show.

### Checks and rules

- **Similarity is not identity.** Tanimoto 1.0 can occur for different molecules (fingerprint collisions; enantiomers often collide even with chirality turned on). Identity needs a canonical-SMILES or InChI comparison under a stated policy.
- **Record the fingerprint**: family (Morgan radius 2 is ECFP4-like), length (e.g. 2048 bits), chirality on or off, bits or counts, RDKit version. Fingerprints from different settings are not comparable. MACCS keys always have 167 positions (166 keys plus unused bit 0).
- **Thresholds are choices.** A 0.7 Tanimoto cut-off is a common default, not a law; values depend on the fingerprint type.
- **SMARTS matching**: anything not specified in the query matches anything; `C` means aliphatic carbon and `c` aromatic carbon (`[#6]` is both); stereo is ignored unless `useChirality=True`; a ring pattern also matches fused or substituted rings. Test every pattern on a positive example and a near negative ("near miss") molecule. Invalid patterns must stop the run, not be skipped silently. `GetSubstructMatches` stops at 1000 matches by default.
- **Descriptors are estimates.** MolLogP is the Wildman-Crippen estimate, not measured logP or pH-dependent logD. TPSA excludes S and P by default. H-bond donor and acceptor counts follow RDKit's rules, not "count N and O". Molecular weight includes implicit hydrogens. Adding explicit hydrogens can change some 2D descriptors.
- **Rules of thumb are heuristics.** Lipinski's rule of five (MW at most 500, logP at most 5, donors at most 5, acceptors at most 10), lead-likeness (MW 250 to 350, logP at most 3.5, rotatable bonds at most 7) and QED describe typical oral drugs; they are not evidence of safety, potency, absorption or synthesizability.
- **Structural alerts and PAINS**: use RDKit's real PAINS catalogue (`FilterCatalog`), not a handful of hand-picked motifs, and record the catalogue. "No alert" is not "safe"; an alert is not proof of toxicity or assay interference.
- **3D conformers**: add hydrogens first; check that embedding succeeded (a conformer ID of -1 or an empty list means failure); check force-field parameters exist (`MMFFHasAllMoleculeParams`); report only converged conformers. Force-field energies (kcal/mol) are local estimates, not free energies, populations or binding strengths; RMSD (angstrom) depends on atom mapping and hydrogens.
- **Reactions**: products come out unsanitized and can repeat; a reaction SMARTS is a graph edit and predicts nothing about reagents, yield, selectivity or feasibility.
- **Never load pickle files from untrusted sources**; exchange molecules as SMILES or SDF.

Details for all twelve capability areas (I/O, sanitization, rings and stereo, descriptors, fingerprints and clustering, SMARTS, reactions, 2D and 3D coordinates, drawing, modification, hashes and standardization, pharmacophore features) are in [references/capabilities.md](references/capabilities.md). The tested SMARTS pattern library and descriptor definitions are in [references/smarts_and_descriptors.md](references/smarts_and_descriptors.md).

## Output

```markdown
## Molecules
| ID / name | Input SMILES | Canonical SMILES | Parsed? | Policy applied (salt, charge, tautomer) |

## Results
Properties table (MW, LogP, TPSA, HBD, HBA, rotatable bonds, rings, QED, rule checks)
or similarity hits (rank, ID, SMILES, similarity; fingerprint settings; threshold)
or substructure matches (ID, status included / excluded / no match, which patterns)

## Interpretation
What the numbers suggest, what they cannot show, next check
RDKit version and settings
```

For code requests, give complete Colab cells with comments. For drawings, give the cell that displays the image.

## Limits of the phone version

The original ran three command-line scripts (property calculator, similarity search, substructure filter) and a shared file reader locally. Here they are Colab cells with the same checks (source IDs kept, invalid inputs rejected, threshold range, chirality limits, invalid patterns stop the run). Installation options, multithreaded file readers, performance tuning and the full API listing are condensed.
