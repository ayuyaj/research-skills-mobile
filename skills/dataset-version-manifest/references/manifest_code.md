# Manifest code (for a code tool or Google Colab)

Use this to build, verify and compare manifests. In Google Colab (free, opens in a phone browser): create a notebook, upload the data files with the folder icon on the left, paste the code into a cell and run it. Then call the functions in a new cell, as shown at the bottom. The code only reads files; it never changes the data.

It hashes each file's bytes with SHA-256, and for tables (CSV, TSV, Excel, Parquet, Stata, SAS) also records the row and column counts and one SHA-256 per column, computed from the literal cell text in row order. No timestamp is written, so the same data always gives the same manifest.

```python
import hashlib, json
from pathlib import Path
import pandas as pd

TABULAR = {".csv", ".tsv", ".parquet", ".pq", ".dta", ".sas7bdat", ".xlsx"}
TEXT_TABULAR = {".csv", ".tsv"}
SEP, ESC = "\x1e", "\x1b"   # cell separator and its escape character

def file_sha256(p):
    h = hashlib.sha256()
    with open(p, "rb") as f:
        for chunk in iter(lambda: f.read(1 << 20), b""):
            h.update(chunk)
    return h.hexdigest()

def read_str(p):
    # Every cell as its literal text, so the hash does not depend on pandas versions.
    s = p.suffix.lower()
    if s == ".csv": return pd.read_csv(p, dtype=str, keep_default_na=False)
    if s == ".tsv": return pd.read_csv(p, sep="\t", dtype=str, keep_default_na=False)
    if s in (".parquet", ".pq"): return pd.read_parquet(p).astype(str)
    if s == ".dta": return pd.read_stata(p).astype(str)
    if s == ".sas7bdat": return pd.read_sas(p).astype(str)
    if s == ".xlsx": return pd.read_excel(p, dtype=str).astype(str)

def raw_header(p):
    sep = "\t" if p.suffix.lower() == ".tsv" else ","
    h = pd.read_csv(p, sep=sep, header=None, nrows=1, dtype=str, keep_default_na=False)
    return [str(v) for v in h.iloc[0].tolist()] if len(h) else []

def column_hash(cells):
    if any(SEP in c for c in cells):   # escape only when a cell holds the separator
        cells = [c.replace(ESC, ESC + ESC).replace(SEP, ESC + SEP) for c in cells]
    return hashlib.sha256(SEP.join(cells).encode("utf-8")).hexdigest()

def entry(p, ignore_cols=()):
    e = {"sha256": file_sha256(p), "bytes": p.stat().st_size}
    if p.suffix.lower() in TABULAR:
        df = read_str(p)
        tab = {"n_rows": len(df), "n_cols": df.shape[1], "column_hashes": {}}
        ignored = []
        for c in df.columns:
            if c in ignore_cols: ignored.append(str(c)); continue
            tab["column_hashes"][str(c)] = column_hash([str(v) for v in df[c].tolist()])
        if p.suffix.lower() in TEXT_TABULAR:
            rh = raw_header(p)
            if rh != [str(c) for c in df.columns]:   # duplicate headers like a,a
                tab["header"] = rh
        elif ignored:
            tab["ignored_cols"] = sorted(ignored)
        e["tabular"] = tab
    return e

def build_manifest(paths, seed=None, provenance=None, ignore_cols=(), out="manifest.json"):
    m = {"schema_version": 1, "seed": seed, "provenance": provenance, "stamp": None,
         "files": {str(p): entry(Path(p), set(ignore_cols)) for p in sorted(paths)}}
    Path(out).write_text(json.dumps(m, indent=2, ensure_ascii=False), encoding="utf-8")
    print(f"Wrote {out} for {len(m['files'])} file(s).")
    return m

def compare(exp, act):
    drift = []
    E, A = exp.get("files", {}), act.get("files", {})
    for name in sorted(set(E) | set(A)):
        if name not in A or A[name].get("sha256") is None: drift.append(f"MISSING file: {name}"); continue
        if name not in E: drift.append(f"UNEXPECTED file: {name}"); continue
        e, a = E[name], A[name]; et, at = e.get("tabular"), a.get("tabular")
        if et and at:
            before = len(drift)
            if et["n_rows"] != at["n_rows"]: drift.append(f"ROW COUNT {name}: {et['n_rows']} -> {at['n_rows']}")
            ec, ac = set(et["column_hashes"]), set(at["column_hashes"])
            drift += [f"REMOVED column {name}:{c}" for c in sorted(ec - ac)]
            drift += [f"ADDED column {name}:{c}" for c in sorted(ac - ec)]
            drift += [f"CHANGED column {name}:{c}" for c in sorted(ec & ac)
                      if et["column_hashes"][c] != at["column_hashes"][c]]
            eh, ah = et.get("header"), at.get("header")
            if eh is not None and sorted(eh) != (sorted(ah) if ah is not None else None):
                drift.append(f"CHANGED header {name}: {eh} -> {ah}")
            if (len(drift) == before and Path(name).suffix.lower() not in TEXT_TABULAR
                    and not (et.get("ignored_cols") or at.get("ignored_cols"))
                    and e["sha256"] != a["sha256"]):
                drift.append(f"CHANGED bytes: {name} (column hashes match; labels, metadata or other sheets differ)")
        elif e.get("sha256") != a.get("sha256"):
            drift.append(f"CHANGED bytes: {name}")
    return drift

def verify(manifest="manifest.json", ignore_cols=()):
    exp = json.loads(Path(manifest).read_text(encoding="utf-8"))
    act = {"files": {n: (entry(Path(n), set(ignore_cols)) if Path(n).is_file() else {"sha256": None})
                     for n in exp["files"]}}
    drift = compare(exp, act)
    print("OK: all files match the manifest." if not drift else f"MANIFEST_DRIFT ({len(drift)}):")
    for d in drift: print("  " + d)
    return drift

def diff(old="v1.json", new="v2.json"):
    drift = compare(json.loads(Path(old).read_text(encoding="utf-8")),
                    json.loads(Path(new).read_text(encoding="utf-8")))
    print("No differences between manifests." if not drift else f"Differences ({len(drift)}):")
    for d in drift: print("  " + d)
```

Example calls (one per cell):

```python
build_manifest(["survey_2026.csv"], seed=42, provenance="Class survey export, 3 March 2026")
verify("manifest.json")
diff("manifest_v1.json", "manifest_v2.json")
```

Add `ignore_cols=["export_time"]` to skip a column that changes on every export. Download `manifest.json` from the folder panel and keep it with the project; paste its contents into the chat when you want Claude to read it.
