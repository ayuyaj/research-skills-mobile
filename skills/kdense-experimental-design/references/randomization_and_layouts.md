# Randomization, blocking and generating layouts

Randomization handles the unknown confounders; blocking and stratification handle the known ones; controls and blinding handle systematic biases. A schedule must be **reproducible** (seeded or recorded) and followed exactly. "I randomized somehow" is neither checkable nor repeatable.

## Methods and when each is right

| Method | What it does | Use when |
|---|---|---|
| Simple | Independent random assignment per unit (like a coin flip each) | Large n; some imbalance is acceptable |
| Permuted block | Within each block, arms appear in a fixed ratio; order shuffled | You need balance as units arrive one by one |
| Stratified block | Separate permuted blocks within each level of a known important factor | A known factor (site, sex, class, starting level) must be balanced |
| Cluster | Whole groups (classes, clinics) assigned to arms | The treatment is delivered to a group |
| Minimization | Each new unit goes to whichever arm keeps several factors most balanced | Many important factors and small n (specialist) |

- **Simple randomization with small n** is like flipping a few coins: 12 vs 8 instead of 10 vs 10 is easy, and subgroups are worse.
- **Block size** must be a multiple of the ratio total (1:1: sizes 2, 4, 6; 2:1: sizes 3, 6, 9). Smaller blocks balance more tightly but are easier to guess in an unblinded study (if you know the block size you can predict the last assignment). Varying block sizes helps when predictability matters.
- **Stratify on a few factors only**: too many strata leave each one too small to balance. For many factors and small n, use minimization.
- **Stratify versus adjust**: stratify or block at design time when the factor is known before assignment. Adjust for a pre-specified **baseline** factor at analysis time (ANCOVA, regression), including continuous ones. Often do both. Do not adjust for something measured after assignment; the treatment may have changed it.

## Blocking

A block is a group of units expected to be similar. Randomize treatments within each block. Block on anything you can identify beforehand that you expect to affect the response but is not of interest:
- **Time**: day, week, session, processing batch.
- **Space**: plate, plate position or edge, shelf, field plot, window side.
- **Material**: reagent bottle or lot, seed packet, animal litter, donor.
- **People and instruments**: who measures, which machine or sensor.

If you suspect a factor matters but cannot block it, randomize across it and record it.

## Batch effects and plate layout

- Never let batch line up with condition. If all cases are in batch 1 and all controls in batch 2, nothing can separate condition from batch.
- Spread each condition across every batch and across positions within a plate or tray.
- Outer wells or edge positions differ (evaporation, temperature). Do not load all controls into edge columns; randomize positions or include replicates on edge and interior.
- Include an anchor or reference sample in every batch to estimate batch shifts.
- Build the block, plate and position columns first; then randomize only within the permitted groups. A whole-table shuffle is wrong for split-plot or other restricted designs.

## Documentation

Record (ideally before starting): the randomization method, the seed or physical method, block sizes, stratification factors, software and version if code was used, the schedule itself and the planned analysis (with block, stratum and cluster terms). Keep the seed and future assignments away from whoever enrols participants.

## Generating a layout without code

Use these when no code tool is available and the student does not want to use Colab. Claude can describe the procedure and check the result, but a list Claude writes out "at random" is not a true random draw; label it as illustrative only.

**Permuted blocks (e.g. 2 arms, 1:1, block size 4, 20 units):**
1. Number units 1 to 20 in the order they will be enrolled or set up.
2. For each block of 4, put 2 slips marked T and 2 marked C in a cup, shake, draw one at a time and write the arm next to the next unit number.
3. Repeat for each block. A final partial block may be unbalanced; that is expected.

**Stratified:** do the permuted-block procedure separately for each stratum (e.g. each class, each site).

**Cluster:** write each cluster name on a slip; draw half for treatment (or use blocks of clusters).

**Randomized complete block:** within each block, list the treatments, shuffle slips to decide their order or positions.

**Run order for a design matrix:** number the runs, then draw numbered slips (or roll dice, or use a random number app) to set the order; keep block membership.

Afterwards apply the layout checks in SKILL.md: every ID once, counts per arm per block and per stratum, nuisance factors not aligned with arms.

## Ready-to-run Python (Google Colab)

Google Colab runs in a phone browser with nothing to install; numpy, pandas and scipy are already available there. Paste the block into a cell and run it. Change the seed for a real study and record it.

```python
import itertools
import numpy as np
import pandas as pd

def block_randomization(n, arms=("treatment", "control"), ratio=None, block_size=None, seed=0):
    """Permuted blocks; exact ratio at complete-block boundaries only."""
    rng = np.random.default_rng(seed)
    ratio = ratio or [1] * len(arms)
    if len(set(arms)) != len(arms) or len(arms) < 2:
        raise ValueError("need at least 2 distinct arms")
    if len(ratio) != len(arms) or any(int(r) != r or r <= 0 for r in ratio):
        raise ValueError("ratio entries must be positive whole numbers, one per arm")
    template = [a for a, r in zip(arms, ratio) for _ in range(int(r))]
    unit = len(template)
    block_size = block_size or 2 * unit
    if block_size % unit:
        raise ValueError(f"block_size must be a multiple of {unit}")
    rows, block = [], 0
    while len(rows) < n:
        b = template * (block_size // unit)
        rng.shuffle(b)
        rows += [(len(rows) + i + 1, block, a) for i, a in enumerate(b)]
        block += 1
    return pd.DataFrame(rows[:n], columns=["unit_id", "block", "arm"])

def stratified_block_randomization(strata, seed=0, **kw):
    """strata: dict {stratum: n} or list of stratum labels, one per unit (unit_id = position)."""
    if isinstance(strata, dict):
        items, start = [], 1
        for s, k in strata.items():
            items.append((s, list(range(start, start + k)))); start += k
    else:
        pos = {}
        for i, s in enumerate(strata, start=1):
            pos.setdefault(s, []).append(i)
        items = list(pos.items())
    frames = []
    for j, (s, ids) in enumerate(items):
        df = block_randomization(len(ids), seed=seed + 1 + j, **kw)
        df["unit_id"] = ids
        df.insert(1, "stratum", s)
        frames.append(df)
    return pd.concat(frames).sort_values("unit_id").reset_index(drop=True)

def cluster_randomization(clusters, seed=0, **kw):
    if len(set(clusters)) != len(clusters):
        raise ValueError("duplicate cluster IDs")
    df = block_randomization(len(clusters), seed=seed, **kw).drop(columns="unit_id")
    df.insert(0, "cluster_id", list(clusters))
    return df

def randomize_run_order(design, seed=0, within=None):
    """Shuffle run order, optionally only within a block column."""
    rng = np.random.default_rng(seed)
    d = design.copy()
    d["_r"] = rng.random(len(d))
    keys = ([within] if within else []) + ["_r"]
    d = d.sort_values(keys).drop(columns="_r").reset_index(drop=True)
    d.insert(0, "run_order", range(1, len(d) + 1))
    return d

def decode(coded, factors):
    """coded: array of -1..+1 values; factors: {name: (low, high)}."""
    out = {}
    for j, (name, (lo, hi)) in enumerate(factors.items()):
        if not lo < hi:
            raise ValueError(f"{name}: need low < high")
        out[name] = (lo + hi) / 2 + coded[:, j] * (hi - lo) / 2
    return pd.DataFrame(out)

def two_level_factorial(factors):
    coded = np.array(list(itertools.product([-1, 1], repeat=len(factors))))[:, ::-1]
    return decode(coded, factors)

def fractional_factorial(factors, generators):
    """generators e.g. {"D": ["A", "B", "C"]} for 4 factors in 8 runs (I = ABCD, resolution IV)."""
    names = list(factors)
    base = [n for n in names if n not in generators]
    coded = pd.DataFrame(np.array(list(itertools.product([-1, 1], repeat=len(base))))[:, ::-1], columns=base)
    for f, word in generators.items():
        coded[f] = np.prod([coded[c] for c in word], axis=0)
    return decode(coded[names].to_numpy(), factors)

def plackett_burman_12(factors):
    if len(factors) > 11:
        raise ValueError("12-run design handles up to 11 factors")
    row = np.array([1, 1, -1, 1, 1, 1, -1, -1, -1, 1, -1])
    m = np.array([np.roll(row, i) for i in range(11)] + [-np.ones(11)])
    return decode(m[:, :len(factors)], factors)

def central_composite(factors, n_center=4, face="circumscribed"):
    k = len(factors)
    fact = np.array(list(itertools.product([-1, 1], repeat=k)), dtype=float)
    alpha = 1.0 if face == "faced" else (2 ** k) ** 0.25
    axial = np.vstack([s * alpha * np.eye(k)[i] for i in range(k) for s in (-1, 1)])
    pts = np.vstack([fact, axial, np.zeros((n_center, k))])
    if face == "inscribed":
        pts = pts / alpha
    df = decode(pts, factors)
    df["point_type"] = ["factorial"] * len(fact) + ["axial"] * len(axial) + ["center"] * n_center
    return df

def box_behnken(factors, n_center=3):
    k = len(factors)
    if k < 3:
        raise ValueError("Box-Behnken needs at least 3 factors")
    rows = []
    for i, j in itertools.combinations(range(k), 2):
        for a, b in itertools.product([-1, 1], repeat=2):
            r = np.zeros(k); r[i], r[j] = a, b; rows.append(r)
    rows += [np.zeros(k)] * n_center
    return decode(np.array(rows), factors)

def latin_hypercube(factors, n, seed=0):
    from scipy.stats import qmc
    u = qmc.LatinHypercube(d=len(factors), seed=seed).random(n)
    return decode(u * 2 - 1, factors)

# --- examples ---
sched = block_randomization(20, seed=2024)
print(sched.groupby(["block", "arm"]).size().unstack(fill_value=0))   # balance per block
f = {"temp_C": (20, 60), "conc_mM": (1, 10), "pH": (6, 8)}
print(randomize_run_order(two_level_factorial(f), seed=2024))
ccd = central_composite({"temp_C": (20, 60), "conc_mM": (1, 10)}, face="inscribed")
print(ccd.drop(columns="point_type").agg(["min", "max"]))   # check every factor stays inside its limits
```

Notes for checking the output:
- `groupby(...).size()` shows counts per arm within each block (and per stratum if you group by `stratum`). Check the last, partial block separately.
- For a circumscribed CCD, the min and max will exceed the stated range. That is by design; use `face="inscribed"` or `"faced"` if the range is a hard limit.
- To save the table, add `sched.to_csv("allocation.csv", index=False)` and download it from Colab's file panel.
