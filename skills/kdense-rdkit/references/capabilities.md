# The twelve capability areas

Fragments with undefined names (`mol1`, file paths, atom indices) are templates; the self-contained, checked cells are in colab_toolkit.md.

## 1. Reading and writing molecules

```python
from rdkit import Chem
mol = Chem.MolFromSmiles("Cc1ccccc1")          # returns a Mol or None
mol = Chem.MolFromMolFile("file.mol")
mol = Chem.MolFromMolBlock(block_text)
mol = Chem.MolFromInchi("InChI=1S/C6H6/c1-2-4-6-5-3-1/h1-6H")
Chem.MolToSmiles(mol); Chem.MolToMolBlock(mol); Chem.MolToInchi(mol)
```

Files: `Chem.SDMolSupplier("x.sdf")` (iterate and skip `None`), `Chem.SmilesMolSupplier("x.smi", titleLine=False)` (iterate; do not wrap a fresh supplier in `list()`), `Chem.ForwardSDMolSupplier(open_file)` for large or gzipped files, `Chem.SDWriter("out.sdf")` then `.write(mol)` and `.close()`. Multithreaded suppliers are experimental and can reorder records; capture `GetLastRecordId()` each time. Many parse failures return `None`, but missing files, wrong argument types and some sanitization errors raise exceptions. An empty SMILES gives a zero-atom molecule; reject it. Molecules are sanitized on import. Share molecules as SMILES or SDF; for a trusted local cache, `mol.ToBinary()` (base64 in JSON) avoids pickle.

## 2. Sanitization and validation

Sanitization checks supported valences and assigns properties such as aromaticity; it is not a plausibility, stability or synthesis check.

```python
mol = Chem.MolFromSmiles("C1=CC=CC=C1", sanitize=False)
for problem in Chem.DetectChemistryProblems(mol):
    print(problem.GetType(), problem.Message())
Chem.SanitizeMol(mol)                                    # full
Chem.SanitizeMol(mol, sanitizeOps=Chem.SANITIZE_ALL ^ Chem.SANITIZE_PROPERTIES)   # partial
```

Typical problems: an atom with too many bonds (valence error), an aromatic ring that cannot be kekulized, radicals not specified.

## 3. Structure, rings, stereo, fragments

```python
for atom in mol.GetAtoms(): print(atom.GetSymbol(), atom.GetIdx(), atom.GetDegree())
for bond in mol.GetBonds(): print(bond.GetBeginAtomIdx(), bond.GetEndAtomIdx(), bond.GetBondType())
ri = mol.GetRingInfo(); ri.NumRings(); ri.AtomRings()
mol.GetAtomWithIdx(0).IsInRingSize(6)
Chem.GetSymmSSSR(mol)          # symmetrized ring set: can contain more rings than the minimal set
Chem.FindMolChiralCenters(mol, includeUnassigned=True, useLegacyImplementation=False)
mol.GetBondWithIdx(0).GetStereo()      # STEREONONE, STEREOE, STEREOZ ...
Chem.GetMolFrags(mol, asMols=True)     # disconnected pieces (e.g. salt and counter-ion)
from rdkit.Chem.Scaffolds import MurckoScaffold
MurckoScaffold.GetScaffoldForMol(mol)  # ring systems plus linkers; not a ring-system count
```

`AssignStereochemistryFrom3D(mol)` reads stereo from coordinates and may overwrite tags. Specified stereo, unspecified stereo and a racemic mixture mean different things; `useChirality=True` cannot recover stereo missing from the source. Plain isomeric SMILES drops enhanced stereo groups (e.g. "relative configuration known"); use CXSMILES or SDF to keep them.

## 4. Descriptors

`Descriptors.MolWt`, `ExactMolWt`, `MolLogP`, `TPSA`, `NumHDonors`, `NumHAcceptors`, `NumRotatableBonds`, `NumAromaticRings`, `qed`; all at once with `Descriptors.CalcMolDescriptors(mol)` (a dictionary of 200+ values); names in `[d[0] for d in Descriptors._descList]`. Definitions and cautions are in smarts_and_descriptors.md.

For machine learning: reject invalid rows but keep their IDs and a failure mask; check for missing or infinite values (`CalcMolDescriptors(mol, missingVal=float("nan"))`); keep feature names and order; fit scaling on training data only; split by scaffold, series or time rather than at random when the goal is predicting new chemistry; choose relevant descriptors rather than all of them; record protonation, salt and tautomer policy and the RDKit version.

## 5. Fingerprints, similarity, clustering

```python
from rdkit.Chem import rdFingerprintGenerator, MACCSkeys
from rdkit import DataStructs
morgan = rdFingerprintGenerator.GetMorganGenerator(radius=2, fpSize=2048)   # ECFP4-like
fp = morgan.GetFingerprint(mol); counts = morgan.GetCountFingerprint(mol)
rdk = rdFingerprintGenerator.GetRDKitFPGenerator(minPath=1, maxPath=7, fpSize=2048)
maccs = MACCSkeys.GenMACCSKeys(mol)                       # 167 positions
ap = rdFingerprintGenerator.GetAtomPairGenerator().GetFingerprint(mol)
tt = rdFingerprintGenerator.GetTopologicalTorsionGenerator().GetFingerprint(mol)
DataStructs.TanimotoSimilarity(fp1, fp2); DataStructs.DiceSimilarity(fp1, fp2); DataStructs.CosineSimilarity(fp1, fp2)
DataStructs.BulkTanimotoSimilarity(fp1, [fp2, fp3])
```

Tanimoto = shared on-bits / bits on in either. Avalon fingerprints (`rdkit.Avalon.pyAvalonTools.GetAvalonFP`) exist in most builds. Save `generator.GetInfoString()` where available to record settings. Folded fingerprints collide: in RDKit 2026.03.6, `C[C@H](F)Cl` and `C[C@@H](F)Cl` gave identical 2048-bit atom-pair fingerprints even with chirality on, while sparse count fingerprints differed. Longer fingerprints change collisions but never make a fingerprint an identity key.

Butina clustering (groups molecules whose distance 1 - Tanimoto is below a cut-off):

```python
from rdkit.ML.Cluster import Butina
fps = [morgan.GetFingerprint(m) for m in mols]
dists = []
for i in range(1, len(fps)):
    sims = DataStructs.BulkTanimotoSimilarity(fps[i], fps[:i])
    dists.extend(1 - s for s in sims)
clusters = Butina.ClusterData(dists, len(fps), distThresh=0.3, isDistData=True)   # tuples of indices; first = centroid
```

## 6. Substructure search with SMARTS

```python
query = Chem.MolFromSmarts("[#6]1:[#6]:[#6]:[#6]:[#6]:[#6]:1")
mol.HasSubstructMatch(query); mol.GetSubstructMatches(query); mol.GetSubstructMatch(query)
```

Rules: unspecified properties match anything; H count, explicit H, aromaticity and charge are matched only if written in the query; a charged query atom will not match a neutral atom; an aromatic query atom will not match an aliphatic one unless the query is generic; stereo is ignored unless `useChirality=True`. Returned atom indices refer to this molecule's atom order, which may differ after reparsing or editing. Pattern library in smarts_and_descriptors.md.

## 7. Reactions

```python
from rdkit.Chem import AllChem
rxn = AllChem.ReactionFromSmarts("[C:1]=[O:2]>>[C:1][O:2]")    # mapped atoms keep identity
for product_set in rxn.RunReactants((mol1,)):
    for product in product_set:
        Chem.SanitizeMol(product)
fp = AllChem.CreateDifferenceFingerprintForReaction(rxn)
```

Products are unsanitized and may repeat across matches; `maxProducts` defaults to 1000 and hitting it means truncation. Dummy atoms in products take the matched reactant atoms; "any" bonds inherit bond order. Test stereo handling on representative stereoisomers. A reaction template predicts nothing about reagents, yield, feasibility, selectivity or balance.

## 8. 2D and 3D coordinates

```python
depiction = Chem.Mol(mol); AllChem.Compute2DCoords(depiction)     # clears conformers, so use a copy
template = Chem.MolFromSmiles("c1ccccc1"); AllChem.Compute2DCoords(template)
AllChem.GenerateDepictionMatching2DStructure(mol, template)       # align drawing to a template
```

3D: add hydrogens (`Chem.AddHs`; it does not choose protonation for a pH), embed with ETKDGv3 and a seed, check success, check force-field parameters, optimize with MMFF (`MMFFHasAllMoleculeParams`) or UFF (`UFFHasAllMoleculeParams`), keep converged results (status 0 = converged, 1 = iteration limit, -1 = MMFF setup failed). `AllChem.GetConformerRMS(mol, id1, id2)` aligns and changes coordinates; use a copy. `AllChem.ConstrainedEmbed(mol, core)` fixes part of the molecule to a core with 3D coordinates. Tiny organic examples say nothing about organometallics, unusual valences, macrocycles or proteins.

## 9. Drawing

```python
from rdkit.Chem import Draw
Draw.MolToImage(mol, size=(300, 300)); Draw.MolToFile(mol, "molecule.png")
Draw.MolsToGridImage(mols, molsPerRow=3, subImgSize=(200, 200), legends=names)
Draw.MolToImage(mol, highlightAtoms=match, highlightAtomColors={i: (1, 0, 0) for i in match})
from rdkit.Chem.Draw import rdMolDraw2D
d = rdMolDraw2D.MolDraw2DCairo(300, 300); o = d.drawOptions()
o.addAtomIndices = True; o.addStereoAnnotation = True; o.bondLineWidth = 2
d.DrawMolecule(mol); d.FinishDrawing(); open("m.png", "wb").write(d.GetDrawingText())
from rdkit.Chem.Draw import IPythonConsole   # notebooks: molecules display automatically
```

Show what a Morgan bit means: create `rdFingerprintGenerator.AdditionalOutput()`, call `AllocateBitInfoMap()`, pass it as `additionalOutput=` when fingerprinting, then `Draw.DrawMorganBit(mol, bit_id, ao.GetBitInfoMap())`. Old drawing functions (`MolToImageFile`, `MolToMPL`, `MolToQPixmap`) were removed; similarity maps now need an `rdMolDraw2D` drawer.

## 10. Modification

`Chem.AddHs`, `Chem.RemoveHs`, `Chem.Kekulize`, `Chem.SetAromaticity`, `Chem.ReplaceSubstructs(mol, query, replacement)[0]`, `rdMolStandardize.Uncharger().uncharge(mol)` (removes charges by adding or removing H where possible).

## 11. Hashes and standardization

```python
from rdkit.Chem import rdMolHash
rdMolHash.MolHash(mol, rdMolHash.HashFunction.MurckoScaffold)
rdMolHash.MolHash(mol, rdMolHash.HashFunction.CanonicalSmiles)
rdMolHash.MolHash(mol, rdMolHash.HashFunction.Regioisomer)    # not a general stereo remover
Chem.MolToRandomSmilesVect(mol, numSmiles=10, randomSeed=42) # data augmentation
```

Use `rdkit.Chem.MolStandardize.rdMolStandardize` (the older Python MolStandardize was removed). Cleanup keeps disconnected salts; FragmentParent, Uncharger, Reionize (rule-based charge placement, not pKa) and tautomer canonicalization are separate policies. `TautomerEnumerator().Enumerate(mol)` returns a result whose `status` must be `Completed` before treating the list as complete; default tautomer rules may remove stereo at affected atoms.

## 12. Pharmacophore features

```python
import os
from rdkit import RDConfig
from rdkit.Chem import ChemicalFeatures
factory = ChemicalFeatures.BuildFeatureFactory(os.path.join(RDConfig.RDDataDir, "BaseFeatures.fdef"))
for f in factory.GetFeaturesForMol(mol):
    print(f.GetFamily(), f.GetType(), f.GetAtomIds())
```

Graph features are not proof of binding; feature positions need 3D coordinates.

## Version notes

Pin the RDKit version when identifiers or numbers are stored in a dataset or model. 2026.03 changed canonical handling of double-bond stereo, so some stereo SMILES differ from older releases. A rerun that succeeds does not prove features are identical across versions.

## Thread safety

Use separate molecule and query objects per worker; never share a supplier between threads. Python threads rarely speed RDKit up; prefer functions with a `numThreads` argument or separate processes.

## What the original's testing did and did not cover

It ran the three scripts and shared reader on known positive and negative functional groups, invalid exclusions, record identity, empty inputs, fingerprint sizes and thresholds, enantiomers, stereo, isotope, charge and tautomer identity, standardization distinctions, valence failures, converged conformers, force-field coverage, reactions and drawing, plus smoke tests of 72 descriptors and many I/O formats. It did not claim performance or concurrency testing, cross-platform binary checks, experimental validation, pH or tautomer population prediction, or predictive model validation.
