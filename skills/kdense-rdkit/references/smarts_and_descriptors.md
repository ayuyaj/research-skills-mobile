# SMARTS patterns and descriptor definitions

## SMARTS: limits first

These motif queries were tested with RDKit 2026.03.6. A match is a shared subgraph, not molecular identity, a pKa prediction, toxicity evidence, or evidence that a reaction will happen. Choose the charge, tautomer and stereo policy before matching, and validate each pattern on positives **and near negatives** from your own data. SMARTS and SMILES are different languages even when a string is legal in both.

## Functional groups (neutral forms)

| Motif | SMARTS | Should match | Near miss (should not) |
|---|---|---|---|
| Alcohol on saturated C | `[OX2H1][CX4]` | `CCO` | `CC(=O)O` |
| Primary alcohol (not methanol) | `[CX4H2][OX2H1]` | `CCO` | `CC(O)C` |
| Secondary alcohol | `[CX4H1][OX2H1]` | `CC(O)C` | `CCO` |
| Tertiary alcohol | `[CX4H0]([OX2H1])([#6])([#6])[#6]` | `CC(C)(C)O` | `CC(O)C` |
| Phenol | `c[OX2H1]` | `Oc1ccccc1` | `COc1ccccc1` |
| Aldehyde (C substituent) | `[#6][CX3H1]=O` | `CC=O` | `CC(=O)C` |
| Ketone | `[#6][CX3](=O)[#6]` | `CC(=O)C` | `CC(=O)O` |
| Carbonyl | `[CX3]=O` | `CC=O` | `CCO` |
| Carboxylic acid | `[CX3](=O)[OX2H1]` | `CC(=O)O` | `CC(=O)[O-]` |
| Carboxylate | `[CX3](=O)[O-]` | `CC(=O)[O-]` | `CC(=O)O` |
| Ester | `[CX3](=O)[OX2H0][#6]` | `CC(=O)OC` | `CC(=O)O` |
| Amide | `[CX3](=O)[NX3]` | `CC(=O)N` | `CCN` |
| Neutral amine | `[NX3;$(N-[#6]);!$(N-C=O);!$(N-S(=O)=O);!$(N-P=O);!$(N=*)]` | `CCN` | `CC(=O)N` |
| Primary amine | `[NX3H2;!$(N-C=O);!$(N-S(=O)=O);!$(N-P=O)]` | `CN` | `CNC` |
| Ether (not ester O) | `[#6][OX2H0;!$(O-C=O)][#6]` | `COC` | `CC(=O)OC` |
| Alkyl halide | `[CX4][F,Cl,Br,I]` | `CCCl` | `Clc1ccccc1` |
| Aryl halide | `c[F,Cl,Br,I]` | `Clc1ccccc1` | `CCCl` |
| Nitrile | `C#N` | `CC#N` | `CCN` |
| Nitro | `[N+](=O)[O-]` | `C[N+](=O)[O-]` | `CN` |
| Thiol | `[#6][SX2H1]` | `CCS` | `CSC` |
| Sulfide | `[#6][SX2H0][#6]` | `CSC` | `CS(=O)C` |
| Sulfoxide | `[#6][SX3](=O)[#6]` | `CS(=O)C` | `CS(=O)(=O)C` |
| Sulfone | `[#6][SX4](=O)(=O)[#6]` | `CS(=O)(=O)C` | `CS(=O)C` |

The ester motif can also match an anhydride; the amine motif needs more exclusions for unusual N-N or N-O compounds; ammonium, alkoxides and aromatic `[nH]` need separate rules. The filter cell's library uses a subset of these; its names describe motifs, not non-overlapping chemical classes.

## Rings and scaffolds

| Motif | SMARTS | Motif | SMARTS |
|---|---|---|---|
| Benzene | `c1ccccc1` | Naphthalene | `c1ccc2ccccc2c1` |
| Cyclohexane | `C1CCCCC1` | Indole (N-H) | `c1ccc2[nH]ccc2c1` |
| Pyridine | `n1ccccc1` | Benzimidazole (N-H) | `c1ccc2[nH]cnc2c1` |
| Pyrrole (N may be substituted) | `n1cccc1` | Biphenyl | `c1ccccc1-c2ccccc2` |
| Furan | `o1cccc1` | Piperazine | `N1CCNCC1` |
| Thiophene | `s1cccc1` | Piperidine | `N1CCCCC1` |
| Imidazole | `n1cncc1` | Morpholine | `N1CCOCC1` |
| Pyrimidine | `n1cnccc1` | Thiazole | `n1ccsc1` |
| Oxazole | `n1ccoc1` | | |

A ring pattern also matches fused or substituted versions; it is not a scaffold identity test (use Murcko scaffolds for that). `[r6]` = atom whose smallest ring has 6 atoms; `[r{12-}]` = smallest ring at least 12 (not every large cycle in fused or bridged systems); `[R]` = any ring atom; `[R2]` depends on the perceived ring set; `[R]~[R]` also matches inside one ring; `[*]@[*]` is a ring bond; `[R]!@[R]` is a non-ring bond between ring atoms (as in biphenyl). A ring count is not a count of ring systems.

## Atom and bond primitives

| Query | Meaning |
|---|---|
| `[*]` | Any atom, including explicit H |
| `[!#1]` | Any non-hydrogen atom |
| `[#6]` | Carbon, aromatic or aliphatic |
| `[!#6;!#1]` | Neither carbon nor hydrogen |
| `[a]` / `[A]` | Aromatic / aliphatic atom |
| `[D2]` | Exactly two explicit neighbours |
| `[X4]` | Total connections four, including H |
| `[H1]` | One attached hydrogen (not the element H) |
| `[#1]` | An explicit hydrogen atom |
| `[^2]` | sp2 hybridization (RDKit extension) |
| `[CX3]` | Aliphatic C with three connections; not a general sp2 test |
| `[+1]` / `[-1]` | Exactly that formal charge |
| `C-C`, `C=C`, `C#C` | Single, double, triple bond |
| `c:c` | Aromatic bond |
| `[*]~[*]` | Any bond |

`[!C]` also matches aromatic carbon (it means "not aliphatic carbon"); use atomic numbers to exclude an element. In a bond, `@` means ring membership; on an atom it is stereo. Leaving out a bond usually allows single or aromatic.

## Stereo queries

Stereo matching is off by default. `@`/`@@` describe local neighbour order, not R/S labels. A lone `[C@]` is not a test for "any chiral atom"; use stereo perception instead.

```python
query = Chem.MolFromSmarts("C[C@H](O)F")
same, opposite = Chem.MolFromSmiles("C[C@H](O)F"), Chem.MolFromSmiles("C[C@@H](O)F")
assert same.HasSubstructMatch(query, useChirality=True)
assert not opposite.HasSubstructMatch(query, useChirality=True)
assert opposite.HasSubstructMatch(query)          # stereo ignored by default
trans, cis = Chem.MolFromSmarts("C/C=C/C"), Chem.MolFromSmiles(r"C/C=C\C")
assert not cis.HasSubstructMatch(trans, useChirality=True)
```

## Pharmacophore features and alerts

For donors and acceptors use the feature factory (`BaseFeatures.fdef`); `[O,N]` is not an acceptor definition (protonated amines and amide N are counterexamples). Acyl chloride `C(=O)Cl`, epoxide `C1OC1`, catechol `Oc1ccccc1O`, rhodanine `O=C1CSC(=S)N1` and Michael acceptor `C=CC(=O)` are illustrative alerts; presence does not establish toxicity or assay interference. Use the real PAINS catalogue for PAINS and record its version and each hit description.

## Compile first, fail on invalid input

```python
def matches(smiles, smarts, use_chirality=False):
    query = Chem.MolFromSmarts(smarts)
    if query is None or query.GetNumAtoms() == 0:
        raise ValueError("Invalid or empty SMARTS")
    mol = Chem.MolFromSmiles(smiles)
    if mol is None or mol.GetNumAtoms() == 0:
        raise ValueError("Invalid or empty SMILES")
    return mol.HasSubstructMatch(query, useChirality=use_chirality)
assert matches("CC(=O)C", "[#6][CX3](=O)[#6]")
assert not matches("CC(=O)O", "[#6][CX3](=O)[#6]")
```

`GetSubstructMatches` uses `uniquify=True` and `maxMatches=1000` by default; reaching the cap is not a complete list.

## Descriptor definitions (from `rdkit.Chem.Descriptors` unless noted)

| Name | Meaning and caution |
|---|---|
| MolWt | Average molecular weight (g/mol) including implicit H |
| ExactMolWt | Monoisotopic mass (Da), honours isotopes; not an ion m/z |
| HeavyAtomMolWt | Average MW ignoring hydrogens |
| MolLogP | Wildman-Crippen logP estimate; not measured logP or logD at a pH |
| MolMR | Wildman-Crippen molar refractivity |
| TPSA | Topological polar surface area (square angstrom); S and P excluded unless `rdMolDescriptors.CalcTPSA(mol, includeSandP=True)` |
| LabuteASA | Labute approximate surface area |
| NumHDonors / NumHAcceptors | Counts under RDKit's SMARTS rules (donors include eligible N, O, S); not simply N and O counts |
| NOCount / NHOHCount | Number of N and O atoms / number of N-H and O-H bonds |
| HeavyAtomCount, NumHeteroatoms, NumValenceElectrons, NumRadicalElectrons | Atom and electron counts |
| RingCount, NumAromaticRings, NumSaturatedRings, NumAliphaticRings | Ring counts; also carbocycle and heterocycle variants (e.g. NumAromaticHeterocycles) |
| NumRotatableBonds | Rotatable bond count (flexibility) |
| NumAromaticAtoms | Aromatic atom count |
| FractionCSP3 | Fraction of carbons that are sp3 |
| BertzCT, Ipc | Complexity indices |
| Kappa1-3, Chi0-4 (n, v variants), HallKierAlpha, BalabanJ | Shape and connectivity indices |
| Max/Min(Abs)EStateIndex, Max/Min(Abs)PartialCharge | Electronic (E-state, Gasteiger charges) |
| FpDensityMorgan1-3 | Fingerprint density |
| PEOE_VSA1-14, SMR_VSA1-10, SlogP_VSA1-12, EState_VSA1-11, VSA_EState1-10 | Surface area binned by charge, refractivity, logP or E-state |
| BCUT2D_* | Eigenvalue descriptors weighted by mass, charge, logP or MR |
| AUTOCORR2D, MQNs | Autocorrelation and molecular quantum numbers (in rdMolDescriptors) |
| qed | Quantitative estimate of drug-likeness (0 to 1) |

Categories: physicochemical (MolWt, MolLogP, MolMR, TPSA), topological (BertzCT, BalabanJ, Kappa), electronic (charges, E-state), shape (Kappa, BCUT), connectivity (Chi), fingerprint density, atom counts, drug-likeness (QED, Lipinski), flexibility (rotatable bonds, HallKierAlpha), surface area (VSA families).

Common screens: drug-likeness (MW, LogP, HBD, HBA, TPSA, rotatable bonds, aromatic rings, QED), lead-likeness (MW 250 to 350, LogP at most 3.5, rotatable bonds at most 7), diversity or complexity (BertzCT, ring count, rotatable bonds, FractionCSP3, aromatic rings). All are descriptive heuristics.

Tips: calculate in bulk; reject `None` and zero-atom molecules and check for non-finite values; keep feature names and order; fit transformations on training data only; check values are in expected ranges; 3D descriptors need 3D coordinates; adding explicit H indiscriminately changes graph descriptors.

## Website alternative

PubChem compound pages list computed properties (molecular weight, XLogP3, TPSA, H-bond donor and acceptor counts, rotatable bonds). They come from different algorithms (e.g. XLogP3 is not Crippen logP), so do not mix them with RDKit values in one table without saying so.
