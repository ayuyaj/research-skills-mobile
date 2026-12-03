# Profiling code (for a code tool or Google Colab)

Use this when the dataset is too big to profile by hand. In Google Colab (free, opens in a phone browser): create a new notebook, upload the data file with the folder icon on the left, paste the code into a cell, change `DATA` to the file name, and press run. Copy the printed markdown back into the chat.

The code follows the role and NEEDS DICTIONARY rules in SKILL.md exactly. It only reads the file and prints; it never changes the data or sends it anywhere.

```python
import re
import pandas as pd

DATA = "data.csv"      # change to your file name (.csv, .tsv, .xlsx, .parquet, .dta, .sas7bdat)
MAX_LEVELS = 20        # categorical cut-off
TOP_LEVELS, EXAMPLES, MIN_ROWS_FOR_UNIQUE_ID = 15, 3, 50

def read_table(p):
    s = p.lower()
    if s.endswith(".tsv"): return pd.read_csv(p, sep="\t")
    if s.endswith((".xlsx", ".xls")): return pd.read_excel(p)
    if s.endswith((".parquet", ".pq")): return pd.read_parquet(p)
    if s.endswith(".dta"): return pd.read_stata(p)
    if s.endswith(".sas7bdat"): return pd.read_sas(p)
    return pd.read_csv(p)

def looks_like_date(x):
    if pd.api.types.is_datetime64_any_dtype(x): return True
    if pd.api.types.is_numeric_dtype(x) or pd.api.types.is_bool_dtype(x): return False
    s = x.dropna().astype(str).head(50)
    if s.empty: return False
    return pd.to_datetime(s, errors="coerce", format="mixed").notna().mean() > 0.8

def integer_valued(x):
    if pd.api.types.is_integer_dtype(x): return True
    nn = x.dropna()
    if nn.empty or not pd.api.types.is_numeric_dtype(x): return False
    return bool((nn.astype(float) % 1 == 0).all())

def infer_role(x, n_rows, n_unique, name):
    n = name.lower()
    id_name = n == "id" or any(t in n for t in ("_id", "id_", "uid", "mrn", "subject", "patient", "record", "accession"))
    if looks_like_date(x): return "date"
    if n_unique == 2: return "binary"
    if pd.api.types.is_numeric_dtype(x):
        intlike = integer_valued(x)
        if id_name and intlike and n_unique > MAX_LEVELS: return "id"
        if intlike and n_unique <= MAX_LEVELS: return "categorical"
        return "continuous"
    if id_name and n_unique > MAX_LEVELS: return "id"
    if n_unique == n_rows and n_rows >= MIN_ROWS_FOR_UNIQUE_ID: return "id"
    if n_unique <= MAX_LEVELS: return "categorical"
    return "text"

NUM = re.compile(r"^[+-]?\d+(\.\d+)?$")
def is_num(v): return pd.api.types.is_number(v) or bool(NUM.match(str(v).strip()))

def coded(x, allow_mixed=True, numeric_is_code=True):
    vals = x.dropna().unique().tolist()
    if not vals: return False
    if allow_mixed and any(is_num(v) for v in vals): return True
    for v in vals:
        if not numeric_is_code and is_num(v): return False
        if pd.api.types.is_number(v): continue
        s = str(v).strip()
        if len(s) <= 3 or s.isdigit() or s.upper() in ("Y", "N", "T", "F", "M", "U", "NA"): continue
        return False
    return True

df = read_table(DATA)
n_rows = len(df)
rows, flagged = [], []
for col in df.columns:
    x = df[col]; nn = x.dropna(); n_unique = int(nn.nunique())
    role = infer_role(x, n_rows, n_unique, str(col))
    miss = round(100 * x.isna().sum() / n_rows, 2) if n_rows else 0.0
    need, note, summ = False, "", ", ".join(map(str, nn.head(EXAMPLES).tolist()))
    if role == "continuous" and not nn.empty:
        d = nn.astype(float)
        summ = f"median {d.median():g} [{d.quantile(.25):g}–{d.quantile(.75):g}], range {d.min():g}–{d.max():g}, mean {d.mean():.4g}, SD {d.std():.4g}"
        note = "[NEEDS DICTIONARY] confirm units and measurement method"
    elif role in ("categorical", "binary"):
        vc = nn.value_counts().head(TOP_LEVELS)
        summ = ", ".join(f"{v}={c}" for v, c in list(vc.items())[:6]) + (", …" if len(vc) > 6 else "")
        if coded(nn):
            need = True; note = "[NEEDS DICTIONARY] level codes are uninterpretable without the data dictionary; do not guess"
    elif role == "date":
        d = pd.to_datetime(nn, errors="coerce"); summ = f"{d.min()} → {d.max()}"
        note = "[NEEDS DICTIONARY] confirm event / measurement / enrolment date"
    elif role == "text" and coded(nn, allow_mixed=False, numeric_is_code=False):
        need = True; note = "[NEEDS DICTIONARY] values are bare codes; do not guess"
    elif role == "id":
        note = "identifier candidate: exclude from analysis variables"
    if need: flagged.append(col)
    rows.append(f"| `{col}` | {role} | {x.dtype} | {miss} | {n_unique} | {summ.replace('|', '/')} | {'⚠️ YES' if need else ''} | {note} |")

print(f"# Codebook: {DATA}\n\n- Rows: {n_rows}\n- Columns: {df.shape[1]}\n- Columns needing a data dictionary: **{len(flagged)}**\n")
print("| Variable | Role | Type | Missing % | Unique | Summary | Needs dictionary | Notes |")
print("|---|---|---|---|---|---|---|---|")
print("\n".join(rows))
if flagged:
    print("\n## Columns requiring dictionary lookup\n")
    for c in flagged: print(f"- `{c}`: fill level meanings and units from the official data dictionary, and cite it.")
```

Reading Excel needs `openpyxl` and Parquet needs `pyarrow`; both are already available in Colab.
