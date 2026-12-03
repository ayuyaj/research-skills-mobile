# Colab toolkit

Open a new notebook at colab.research.google.com. Run `%pip -q install rdkit` in the first cell (the PyPI package is called `rdkit`; `rdkit-pypi` is an old name). The original was tested with RDKit 2026.03.6; print the version you get, because canonical SMILES and some numbers can change between releases.

## Cell 1: setup and a reader that keeps source IDs

```python
import math, csv
import pandas as pd
from rdkit import Chem, rdBase, DataStructs
from rdkit.Chem import Descriptors, Lipinski, MACCSkeys, rdFingerprintGenerator, Draw
print("RDKit", rdBase.rdkitVersion)

def molecule_smiles(mol):
    """Canonical isomeric SMILES; keeps enhanced stereo groups as CXSMILES when present."""
    if mol.GetStereoGroups():
        return Chem.MolToCXSmiles(mol, Chem.SmilesWriteParams(),
                                  flags=Chem.CXSmilesFields.CX_ENHANCEDSTEREO)
    return Chem.MolToSmiles(mol, canonical=True, isomericSmiles=True)

def read_records(lines=None, sdf_path=None):
    """Yield (one-based record number, name, mol). Invalid records are reported, not silently dropped.
    SMILES lines: 'SMILES optional_name', no header; blank and '#' lines are skipped but still counted."""
    if lines is not None:
        for i, line in enumerate(lines, 1):
            fields = line.strip().split(maxsplit=1)
            if not fields or fields[0].startswith("#"):
                continue
            p = Chem.SmilesParserParams(); p.parseName = True
            mol = Chem.MolFromSmiles(line.strip(), p)
            if mol is None or mol.GetNumAtoms() == 0:
                print(f"[FAIL] invalid molecule at record {i}: {line.strip()}")
                continue
            yield i, (mol.GetProp("_Name") if mol.HasProp("_Name") else f"Mol_{i}"), mol
    elif sdf_path is not None:
        with Chem.SDMolSupplier(sdf_path) as supplier:
            for i, mol in enumerate(supplier, 1):
                if mol is None or mol.GetNumAtoms() == 0:
                    print(f"[FAIL] invalid molecule at record {i}")
                    continue
                yield i, (mol.GetProp("_Name") if mol.HasProp("_Name") else f"Mol_{i}"), mol

# Example input: paste your own lines here, or upload a file and use Path(...).read_text().splitlines()
smiles_lines = """CC(=O)Oc1ccccc1C(=O)O aspirin
CC(C)Cc1ccc(cc1)C(C)C(=O)O ibuprofen
CN1C=NC2=C1C(=O)N(C(=O)N2C)C caffeine
NNC(=O)c1ccncc1 isoniazid
not_a_smiles broken_example""".splitlines()
records = list(read_records(lines=smiles_lines))
print(len(records), "valid molecules")
```

Do not call `list()` directly on a fresh `SmilesMolSupplier`: in the tested release it could return an empty list. Iterate instead, or parse lines as above.

## Cell 2: property calculator (the original's molecular properties script)

```python
def calculate_properties(mol):
    if mol is None or mol.GetNumAtoms() == 0:
        return None
    p = {
        "SMILES": molecule_smiles(mol),
        "RDKit_Version": rdBase.rdkitVersion,
        "Formula": Chem.rdMolDescriptors.CalcMolFormula(mol),
        "MW": Descriptors.MolWt(mol),              # average MW incl. implicit H (g/mol)
        "ExactMW": Descriptors.ExactMolWt(mol),    # monoisotopic mass (Da), not an ion m/z
        "LogP": Descriptors.MolLogP(mol),          # Wildman-Crippen estimate
        "MR": Descriptors.MolMR(mol),
        "TPSA": Descriptors.TPSA(mol),             # square angstrom, excludes S and P by default
        "LabuteASA": Descriptors.LabuteASA(mol),
        "HBD": Descriptors.NumHDonors(mol),
        "HBA": Descriptors.NumHAcceptors(mol),
        "Heavy_Atoms": Descriptors.HeavyAtomCount(mol),
        "Heteroatoms": Descriptors.NumHeteroatoms(mol),
        "Valence_Electrons": Descriptors.NumValenceElectrons(mol),
        "Rings": Descriptors.RingCount(mol),
        "Aromatic_Rings": Descriptors.NumAromaticRings(mol),
        "Saturated_Rings": Descriptors.NumSaturatedRings(mol),
        "Aliphatic_Rings": Descriptors.NumAliphaticRings(mol),
        "Aromatic_Heterocycles": Descriptors.NumAromaticHeterocycles(mol),
        "Rotatable_Bonds": Descriptors.NumRotatableBonds(mol),
        "Fraction_Csp3": Lipinski.FractionCSP3(mol),
        "BertzCT": Descriptors.BertzCT(mol),
        "QED": Descriptors.qed(mol),
    }
    p["Lipinski_Pass"] = p["MW"] <= 500 and p["LogP"] <= 5 and p["HBD"] <= 5 and p["HBA"] <= 10
    p["Lipinski_Violations"] = sum([p["MW"] > 500, p["LogP"] > 5, p["HBD"] > 5, p["HBA"] > 10])
    p["Lead_like"] = 250 <= p["MW"] <= 350 and p["LogP"] <= 3.5 and p["Rotatable_Bonds"] <= 7
    return p

rows = []
for idx, name, mol in records:
    props = calculate_properties(mol)
    props.update({"Index": idx, "Name": name})
    rows.append(props)
if not rows:
    raise ValueError("No valid, nonempty molecules in input")
props_df = pd.DataFrame(rows).set_index(["Index", "Name"])
print(props_df[["MW", "LogP", "TPSA", "HBD", "HBA", "Rotatable_Bonds", "QED",
                "Lipinski_Violations", "Lipinski_Pass", "Lead_like"]].round(2).to_string())
props_df.to_csv("properties.csv")
```

The rule checks and QED are descriptive heuristics, not predictions of activity, safety, solubility or oral absorption. (The violation count is an added convenience column; the original reported pass or fail.)

## Cell 3: similarity search (the original's similarity script)

```python
METHODS = {"morgan": "Morgan (ECFP-like)", "rdkit": "RDKit topological", "maccs": "MACCS keys",
           "atompair": "Atom pair", "torsion": "Topological torsion"}

def fingerprint(mol, method="morgan", radius=2, n_bits=2048, include_chirality=False):
    if mol is None or mol.GetNumAtoms() == 0:
        return None
    if radius < 0 or n_bits <= 0:
        raise ValueError("radius must be nonnegative and n_bits positive")
    if include_chirality and method in {"rdkit", "maccs"}:
        raise ValueError(f"{method} does not support include_chirality")
    if method == "morgan":
        return rdFingerprintGenerator.GetMorganGenerator(radius=radius, fpSize=n_bits,
                                                         includeChirality=include_chirality).GetFingerprint(mol)
    if method == "rdkit":
        return rdFingerprintGenerator.GetRDKitFPGenerator(maxPath=7, fpSize=n_bits).GetFingerprint(mol)
    if method == "maccs":
        return MACCSkeys.GenMACCSKeys(mol)            # always 167 positions; n_bits ignored
    if method == "atompair":
        return rdFingerprintGenerator.GetAtomPairGenerator(fpSize=n_bits,
                                                           includeChirality=include_chirality).GetFingerprint(mol)
    if method == "torsion":
        return rdFingerprintGenerator.GetTopologicalTorsionGenerator(fpSize=n_bits,
                                                                     includeChirality=include_chirality).GetFingerprint(mol)
    raise ValueError(f"Unknown method {method}")

def similarity_search(query_smiles, records, method="morgan", threshold=0.7, radius=2,
                      n_bits=2048, metric="tanimoto", include_chirality=False):
    if not math.isfinite(threshold) or not 0 <= threshold <= 1:
        raise ValueError("threshold must be between 0 and 1")
    q = Chem.MolFromSmiles(query_smiles)
    if q is None or q.GetNumAtoms() == 0:
        raise ValueError("Invalid query molecule (one query molecule only)")
    sim = {"tanimoto": DataStructs.TanimotoSimilarity, "dice": DataStructs.DiceSimilarity,
           "cosine": DataStructs.CosineSimilarity}[metric]
    qfp = fingerprint(q, method, radius, n_bits, include_chirality)
    hits = []
    for idx, name, mol in records:
        fp = fingerprint(mol, method, radius, n_bits, include_chirality)
        s = sim(qfp, fp)
        if s >= threshold:
            hits.append({"Index": idx, "Name": name, "SMILES": molecule_smiles(mol), "Similarity": round(s, 4)})
    hits = sorted(hits, key=lambda h: h["Similarity"], reverse=True)
    for rank, h in enumerate(hits, 1):
        h["Rank"] = rank
    return pd.DataFrame(hits)

hits = similarity_search("CC(C)Cc1ccc(cc1)C(C)C(=O)O", records, method="morgan", threshold=0.3)
print("Settings: Morgan radius 2, 2048 bits, chirality off, Tanimoto, threshold 0.3, RDKit", rdBase.rdkitVersion)
print(hits.to_string(index=False) if len(hits) else "No hits above threshold")
```

A similarity of 1.0 does not prove two records are the same compound.

## Cell 4: substructure filter (the original's filter script)

```python
LIBRARIES = {
    "functional-groups": {
        "alcohol": "[OX2H1][CX4]", "aldehyde": "[CX3H1](=O)[#6]", "ketone": "[#6][CX3](=O)[#6]",
        "carboxylic_acid": "C(=O)[OH]", "ester": "[CX3](=O)[OX2H0][#6]", "amide": "C(=O)N",
        "amine": "[NX3;$(N-[#6]);!$(N-C=O);!$(N-S(=O)=O);!$(N-P=O);!$(N=*)]",
        "ether": "[#6][OX2H0;!$(O-C=O)][#6]", "nitrile": "C#N", "nitro": "[N+](=O)[O-]",
        "halide": "[CX4][F,Cl,Br,I]", "thiol": "[#6][SX2H1]", "sulfide": "[#6][SX2H0][#6]"},
    "rings": {
        "benzene": "c1ccccc1", "pyridine": "n1ccccc1", "pyrrole": "n1cccc1", "furan": "o1cccc1",
        "thiophene": "s1cccc1", "imidazole": "n1cncc1", "indole": "c1ccc2[nH]ccc2c1",
        "naphthalene": "c1ccc2ccccc2c1"},
    "illustrative-alerts": {          # only five hand-picked motifs: NOT the PAINS catalogue
        "rhodanine": "O=C1CSC(=S)N1", "catechol": "c1ccc(O)c(O)c1", "quinone": "O=C1C=CC(=O)C=C1",
        "michael_acceptor": "C=CC(=O)", "alkyl_halide": "[C][I,Br]"},
    "privileged": {
        "biphenyl": "c1ccccc1-c2ccccc2", "piperazine": "N1CCNCC1", "piperidine": "N1CCCCC1",
        "morpholine": "N1CCOCC1"},
}

def compile_pattern(text):
    q = Chem.MolFromSmarts(text)
    if q is None or q.GetNumAtoms() == 0:
        q = Chem.MolFromSmiles(text)                 # fall back to SMILES
    if q is None or q.GetNumAtoms() == 0:
        raise ValueError(f"Invalid pattern: {text}")  # stop: never skip a requested pattern
    return q

def filter_molecules(records, include=None, exclude=None, match_all=False, use_chirality=False):
    include = [(n, compile_pattern(s)) for n, s in (include or {}).items()]
    exclude = [(n, compile_pattern(s)) for n, s in (exclude or {}).items()]
    out = []
    for idx, name, mol in records:
        ex = [n for n, q in exclude if mol.HasSubstructMatch(q, useChirality=use_chirality)]
        if ex:
            out.append({"Index": idx, "Name": name, "SMILES": molecule_smiles(mol), "Status": "excluded", "Matches": ", ".join(ex)}); continue
        inc = [n for n, q in include if mol.HasSubstructMatch(q, useChirality=use_chirality)]
        passed = (len(inc) == len(include)) if match_all else (len(inc) > 0 or not include)
        out.append({"Index": idx, "Name": name, "SMILES": molecule_smiles(mol),
                    "Status": "included" if passed else "no_match", "Matches": ", ".join(inc)})
    df = pd.DataFrame(out)
    print(f"Total {len(df)} | passed {(df.Status == 'included').sum()} | excluded {(df.Status == 'excluded').sum()} | no match {(df.Status == 'no_match').sum()}")
    return df

result = filter_molecules(records, include={"carboxylic_acid": LIBRARIES["functional-groups"]["carboxylic_acid"]})
print(result.to_string(index=False))
```

Exclusion patterns are checked first. Before trusting a pattern, test it on one molecule that should match and one near miss (see smarts_and_descriptors.md).

## Cell 5: real PAINS catalogue

```python
from rdkit.Chem import FilterCatalog
params = FilterCatalog.FilterCatalogParams()
params.AddCatalog(FilterCatalog.FilterCatalogParams.FilterCatalogs.PAINS)
catalog = FilterCatalog.FilterCatalog(params)
for idx, name, mol in records:
    alerts = [e.GetDescription() for e in catalog.GetMatches(mol)]
    print(idx, name, alerts or "no PAINS alert (not an all-clear)")
```

## Cell 6: identity and deliberate standardization (tested in the original)

```python
from rdkit.Chem.MolStandardize import rdMolStandardize as standardize

def canonical(smiles):
    mol = Chem.MolFromSmiles(smiles)
    if mol is None or mol.GetNumAtoms() == 0:
        raise ValueError("Invalid or empty molecule")
    return Chem.MolToSmiles(mol, canonical=True, isomericSmiles=True)

assert canonical("OCC") == canonical("CCO")                  # same graph, different writing
assert canonical("C[C@H](O)F") != canonical("C[C@@H](O)F")   # enantiomers differ
assert canonical("CC(=O)O") != canonical("CC(=O)[O-]")       # charge state differs
assert canonical("CC=O") != canonical("C=CO")                # tautomers are not merged
original = Chem.MolFromSmiles("CC(=O)[O-].[Na+]")
cleaned = standardize.Cleanup(original)
assert len(Chem.GetMolFrags(cleaned)) == 2                    # Cleanup does NOT strip salts
parent = standardize.FragmentParent(cleaned)                  # policy 1: keep the parent fragment
neutral = standardize.Uncharger().uncharge(parent)            # policy 2: neutralize
assert Chem.MolToSmiles(neutral) == "CC(=O)O"
print("All identity checks passed")
```

Each policy can erase real differences (salt form, isotope labels, stereo). `Uncharger` cannot neutralize every ion (e.g. quaternary ammonium). A canonical tautomer is a rule-based representative, not the form that dominates in water.

## Cell 7: drawing

```python
mols = [m for _, _, m in records]
legends = [n for _, n, _ in records]
Draw.MolsToGridImage(mols, molsPerRow=3, subImgSize=(250, 250), legends=legends)   # last line of a cell displays it

acid = Chem.MolFromSmarts("C(=O)[OH]")
m = records[0][2]
Draw.MolToImage(m, size=(350, 350), highlightAtoms=m.GetSubstructMatch(acid))
```

## Cell 8: 3D conformers

```python
from rdkit.Chem import AllChem
mol3d = Chem.AddHs(Chem.MolFromSmiles("CCCO"))
params = AllChem.ETKDGv3(); params.randomSeed = 42; params.numThreads = 1; params.trackFailures = True
conf_ids = list(AllChem.EmbedMultipleConfs(mol3d, numConfs=5, params=params))
if not conf_ids:
    raise RuntimeError(f"Embedding failed: {params.GetFailureCounts()}")
if not AllChem.MMFFHasAllMoleculeParams(mol3d):
    raise ValueError("MMFF parameters unavailable for this chemistry")
results = AllChem.MMFFOptimizeMoleculeConfs(mol3d, numThreads=1, maxIters=500)
energies = {cid: e for cid, (status, e) in zip(conf_ids, results) if status == 0}   # 0 = converged
if not energies:
    raise RuntimeError("No converged MMFF conformer")
best = min(energies, key=energies.get)
print("lowest-energy converged conformer:", best, round(energies[best], 2), "kcal/mol")
```

Conformer IDs are labels, not list positions. Do not switch force fields and compare energies. For a single conformer, `AllChem.EmbedMolecule` returns -1 on failure; never optimize a failed embedding.
