# Checks and calculators

Step-by-step procedures for the numerical checks. If a code or analysis tool is available, use it; otherwise work it out step by step and show the working. The Python snippets can be pasted into a free browser notebook such as Google Colab. Always use one consistent unit system.

## 1. Grid Convergence Index (GCI): mesh independence

Method from Roache and ASME V&V 20, with the Celik procedure for unequal refinement ratios. It turns a mesh study into an uncertainty band on the QoI.

**Set-up**
1. Pick a QoI that converges: a global or local scalar such as deflection, reaction, a stress read at a smooth location, first natural frequency, total heat flow. Never a singular peak.
2. Make three meshes refined systematically (the same refinement everywhere, ideally the same element type), with refinement ratio r = h_coarse / h_fine of at least 1.3. In 3D, halving h multiplies the element count by about 8.
3. Representative element size h: in 3D, h = (total volume / number of elements)^(1/3); for uniform refinement, h = (1/N)^(1/d) with d the number of dimensions. Label grids finest first: h1 < h2 < h3, with QoI values f1, f2, f3.

**Working**
1. r21 = h2/h1, r32 = h3/h2. e21 = f2 − f1, e32 = f3 − f2. If e21 = 0 stop: the QoI did not change (already mesh-independent, or the meshes are duplicates).
2. Convergence ratio R = e21 / e32 (infinite if e32 = 0). 0 < R < 1 converging; R ≤ 0 oscillating; R ≥ 1 diverging.
3. Observed order p.
   - Equal ratios (r21 = r32 = r): p = |ln(e32/e21)| / ln r.
   - Unequal ratios: s = sign(e32/e21). Start with p = |ln|e32/e21|| / ln r21. Repeat: q = ln((r21^p − s)/(r32^p − s)); p_new = |ln|e32/e21| + q| / ln r21; set p = (p_new + p)/2 (damping). Stop when p changes by less than 1e-10; if not settled after 200 rounds, or the logarithm's argument becomes zero or negative, mark "order iteration not converged".
   - p should be near the formal order of the elements (about 2 for many quadratic schemes). A very different p means the meshes are not in the asymptotic range (too coarse, oscillating, or contaminated by a singularity).
4. Richardson extrapolation (best estimate of the zero-mesh-size value): f_exact = (r21^p · f1 − f2) / (r21^p − 1), the same as f1 + (f1 − f2)/(r21^p − 1).
5. Relative changes: ε21 = |e21 / f1|, ε32 = |e32 / f2|.
6. GCI_fine = Fs · ε21 / (r21^p − 1). GCI_coarse = Fs · ε32 / (r32^p − 1). Safety factor Fs = 1.25 with three grids and an observed p; Fs = 3.0 for a two-grid estimate with an assumed p. Report as percentages. The GCI is roughly a 95% confidence band.
7. Asymptotic ratio = GCI_coarse / (r21^p · GCI_fine). Near 1 means the GCI band is meaningful. Off 1 on coarse grids usually means "add a finer grid", not that the study failed.
8. QoI change on the fine pair = 100 · ε21 %.

**Verdict (apply in this order)**

| Condition | Verdict |
|---|---|
| R ≤ 0 | **REJECT**: oscillating refinement; the QoI swings either side of the limit. GCI invalid; add a finer grid or fix the model. |
| R ≥ 1 | **REJECT**: diverging; the change grows as the mesh refines. Do not report a GCI; fix the model or add grids. |
| p ≤ 0, or a GCI not finite and positive | **REJECT**: not in the asymptotic range; GCI not meaningful. |
| Order iteration did not converge | **MARGINAL**: treat p and the GCI with caution. |
| GCI_fine ≤ 3% and QoI change ≤ 2% and asymptotic ratio 0.9–1.1 | **PASS**: converging, p > 0, small fine-grid GCI, in the asymptotic range. |
| GCI_fine ≤ 3% and QoI change ≤ 2% but asymptotic ratio outside 0.9–1.1 | **MARGINAL**: small GCI but not shown asymptotic; add a grid to confirm. |
| Otherwise | **FAIL**: refine further; QoI not yet mesh-independent. |

Report as "QoI = value, GCI_fine = x% over 3 grids (r, p, asymptotic ratio)". A few percent is usually fine for engineering; tighter for safety-critical work. The same procedure works for time-step studies (use the time step as h).

**Worked example (check any calculation against it)**

| Grid | h | QoI |
|---|---|---|
| fine | 1.0 | 305.20 |
| medium | 2.0 | 306.10 |
| coarse | 4.0 | 308.50 |

e21 = 0.90, e32 = 2.40, R = 0.375 (converging). Equal ratio r = 2, so p = ln(2.40/0.90)/ln 2 = ln 2.6667 / 0.6931 = 1.415, and r^p = 2.6667. f_exact = (2.6667 × 305.20 − 306.10)/1.6667 = 304.66. ε21 = 0.002949, GCI_fine = 1.25 × 0.002949 / 1.6667 = 0.221%. ε32 = 0.007841, GCI_coarse = 0.588%. Asymptotic ratio = 0.588 / (2.6667 × 0.221) = 0.997. QoI change = 0.295%. Verdict: **PASS**.

**Pragmatic version** (when a full GCI is too much): at least three meshes, plot QoI against number of nodes (or 1/h), refine until the QoI changes by less than the tolerance between the two finest meshes (commonly below 2–5%). A flat tail on that plot is the visual proof. Always say which mesh was used. This supports ENGINEERING, not SIGNOFF.

```python
import math

def gci(h1, f1, h2, f2, h3, f3, Fs=1.25):
    assert 0 < h1 < h2 < h3, "need h1 < h2 < h3 (finest first)"
    r21, r32 = h2 / h1, h3 / h2
    e21, e32 = f2 - f1, f3 - f2
    assert e21 != 0, "f1 == f2: already mesh-independent or duplicate grids"
    R = math.inf if e32 == 0 else e21 / e32
    a = abs(e32 / e21)
    s = math.copysign(1.0, e32 / e21)
    if a == 0:
        p, converged = 0.0, True
    else:
        p, converged = abs(math.log(a)) / math.log(r21), False
        for _ in range(200):
            try:
                q = math.log((r21**p - s) / (r32**p - s))
            except (ValueError, ZeroDivisionError):
                break
            p_new = 0.5 * (abs(math.log(a) + q) / math.log(r21) + p)
            if abs(p_new - p) < 1e-10:
                p, converged = p_new, True
                break
            p = p_new
    rp, rp32 = r21**p, r32**p
    f_exact = (rp * f1 - f2) / (rp - 1) if rp != 1 else math.nan
    eps21, eps32 = abs(e21 / f1), abs(e32 / f2)
    g_fine = Fs * eps21 / (rp - 1) if rp > 1 else math.nan
    g_coarse = Fs * eps32 / (rp32 - 1) if rp32 > 1 else math.nan
    asym = g_coarse / (rp * g_fine) if g_fine == g_fine and g_fine > 0 else math.nan
    valid = 0 < R < 1 and p > 0 and g_fine > 0 and g_coarse > 0
    if R <= 0:
        verdict = "REJECT - oscillatory refinement"
    elif R >= 1:
        verdict = "REJECT - diverging under refinement"
    elif not valid:
        verdict = "REJECT - not in the asymptotic range"
    elif not converged:
        verdict = "MARGINAL - order iteration did not converge"
    elif g_fine * 100 <= 3 and eps21 * 100 <= 2:
        verdict = "PASS" if 0.9 <= asym <= 1.1 else "MARGINAL - asymptotic ratio off 1.0; add a grid"
    else:
        verdict = "FAIL - refine further"
    print(f"r21={r21:.3f} r32={r32:.3f} R={R:.3f} p={p:.3f} f_exact={f_exact:.5g}")
    print(f"GCI_fine={100*g_fine:.3f}% GCI_coarse={100*g_coarse:.3f}% asym={asym:.4f} "
          f"change={100*eps21:.3f}%  verdict: {verdict}")

gci(1.0, 305.20, 2.0, 306.10, 4.0, 308.50)
```

**Single-mesh alternatives** (for ENGINEERING only): some tools give a recovery-based error estimate (Zienkiewicz–Zhu / SPR) from one solve. It is an estimate, not a guaranteed bound, and it is meaningless at a singularity. Raising element order on a fixed mesh (p-refinement) is another kind of convergence study.

## 2. Unit-system and density check

Solvers are unit-free. Coherent systems with reference values for structural steel (textbook orders of magnitude; check your own material data):

| System | Length | Force | Stress | Mass | Steel density | Steel E | g |
|---|---|---|---|---|---|---|---|
| SI-m | m | N | Pa | kg | 7850 | 2.00e11 | 9.81 |
| mm-t-s | mm | N | MPa | tonne | 7.85e-9 | 2.00e5 | 9810 |
| mm-kg-ms | mm | kN | GPa | kg | 7.85e-6 | 200 | 9.81e-3 |
| cgs | cm | dyn | Ba (barye) | g | 7.85 | 2.00e12 | 981 |
| in-lbf-s | in | lbf | psi | slinch | 7.34e-4 | 2.90e7 | 386.1 |

**Density check.** Compare the model's density with each system's steel value on a log scale: difference = |log10(density / reference)|. The nearest system is a match if the difference is at most 0.25 (about a factor of 1.8). Scale the reference first for materials far from steel (aluminium is about one third, plastics about one sixth).
- Nearest match is the declared system: "OK: density is consistent with the declared system."
- Nearest match is another system: "WARNING: density looks like [other] units, but the model uses [declared] (which expects steel about [value]). This is the classic silent unit corruptor: vibration, impact and transient heat results will be wrong."
- No system within 0.25: "WARNING: density matches no known steel value; check the material and units."

Example: density 7850 in a mm-t-s model → log10(7850 / 7.85e-9) = 12, nearest is SI-m → WARNING. Natural frequencies scale with 1/√density, so this error changes frequencies by a factor of a million.

Some tools have a "units" setting that is only a label and converts nothing; the student stays responsible for a coherent set.

**1g mass check.** Apply gravity of 1g only. Expected total reaction = total mass × g (total mass = sum of density × volume, in model units). Relative error = |reaction − expected| / expected. Within 1%: **OK**; otherwise **FAIL**. Example: 10 kg in SI → expected 98.1 N; reaction 98.1 N → OK; reaction 110 N → FAIL (12.1%).

A hand-calculated natural frequency is the other quick unit check (for example a cantilever's first mode from a textbook formula).

## 3. y+ and first-cell height (CFD near walls)

y+ is a dimensionless distance of the first mesh point from a wall. Target ranges:
- y+ < 1: wall-resolved (resolves the thin viscous layer; low-Re k-ω SST, LES, DES).
- 1 < y+ ≤ 5: edge of wall-resolved; aim for y+ ≤ 1 for margin.
- 5 < y+ < 30: buffer layer; **avoid** with standard wall functions (neither assumption holds). "All-y+", scalable or automatic wall treatments tolerate it, but confirm what the tool uses and check afterwards.
- 30 ≤ y+ ≤ 300: wall-function range (standard or scalable wall functions, high-Re k-ε).
- y+ > 300: too coarse; wall functions degrade.

**Estimate before meshing** (turbulent flat-plate correlation, Schlichting):
1. Re_L = ρ U L / μ (U reference speed, L plate length, chord or hydraulic diameter, ρ density, μ dynamic viscosity).
2. Cf = 0.058 · Re_L^(−0.2) (valid for roughly 1e5 to 1e7; outside that, say the estimate is degraded and use a suitable correlation).
3. τ_w = 0.5 · Cf · ρ · U² (wall shear stress).
4. u_τ = √(τ_w / ρ) (friction velocity).
5. y = y+ · μ / (ρ · u_τ), the wall distance of the first node. In cell-centred codes (most finite-volume CFD) the first cell centre sits at y, so the first cell height is about 2y; in node-based codes the height is about y.

Example: air at 20 °C (ρ = 1.225 kg/m³, μ = 1.81e-5 Pa·s), U = 50 m/s, L = 1 m, target y+ = 1. Re_L = 3.38e6, Cf = 0.00287, τ_w = 4.39 Pa, u_τ = 1.89 m/s, y = 7.8 µm, cell-centred first cell height about 15.6 µm.

This is only an initial estimate. Real y+ follows local wall shear, so size for the high-shear region, then check the achieved y+ in the solved result and re-mesh if it is off. Use at least 10–15 inflation (boundary) layers.

## 4. Explicit dynamics energy check (impact, crash, drop)

From the energy histories over time (internal energy IE, hourglass or artificial energy HG, kinetic energy KE, total energy TE):
- **Hourglass ratio** = largest HG/IE over the run (skip moments where IE is essentially zero). Below 5%: good. 5–10%: acceptable (WARN). Above 10%: **FAIL** (mesh too coarse or elements deforming in fake zero-energy modes; stresses unreliable).
- **Energy balance drift** = (max TE − min TE) / initial TE. Within 5%: fine. Above 5%: **FAIL**.
- **Kinetic ratio** (only when the loading is meant to be quasi-static, that is, slow) = largest KE/IE. Below 5%: inertia negligible. 5–10%: marginal (WARN). Above 10%: **FAIL**, not quasi-static. For truly dynamic events it is informational only.
- Overall: FAIL if any FAIL, WARN if any WARN, otherwise PASS. List the reasons.

Also: stable time step Δt ≤ smallest element length / wave speed; keep added mass from mass scaling below about 5%.

## 5. Mode-shape matching: MAC and COMAC

Used to compare two sets of mode shapes (for example measured versus simulated, or two meshes). Both vectors must use the same points and directions in the same order.

- **MAC(i, j)** = |φ_iᴴ φ_j|² / ((φ_iᴴ φ_i)(φ_jᴴ φ_j)), where ᴴ means conjugate transpose (for real vectors just the dot product). Range 0–1; 1 = same shape (any scaling or sign), 0 = unrelated. It checks shape only, not frequency. If either vector is all zeros, MAC = 0.
- **MAC matrix:** pairs of matched modes should have diagonal values above about 0.9 and small off-diagonal values. **AutoMAC** (a set against itself): large off-diagonal values mean the sensor points cannot tell modes apart.
- **COMAC** (one value per measurement point k, over the matched mode pairs): COMAC(k) = |Σ conj(A_k)·B_k|² / (Σ|A_k|² · Σ|B_k|²). A low value shows **where** the two models disagree (a missing stiffener, a bad sensor). The classic amplitude-only form uses (Σ|conj(A_k)·B_k|)² on top, which ignores sign flips.
- **Sign-flip check:** a point reversed consistently in every mode still gives COMAC near 1. Sum Σ conj(A_k)·B_k over the pairs; a negative real part flags that point as reversed (for example a sensor mounted backwards).

```python
def mac(a, b):
    dot = lambda x, y: sum(complex(xi).conjugate() * yi for xi, yi in zip(x, y))
    d = dot(a, a).real * dot(b, b).real
    return 0.0 if d == 0 else abs(dot(a, b))**2 / d

print(mac([1.0, 1.0, 1.0], [1.0, 1.0, 0.95]))  # about 0.999
```

Pairing measured points to model nodes is a judgment step for the student.

## 6. Rainflow counting and Miner's rule (fatigue)

Turns a varying load or stress history into cycles, each with a range, mean and count (1 for a full cycle, 0.5 for a half cycle), following ASTM E1049.

1. **Turning points:** drop repeated equal values, keep only peaks and valleys, and always keep the first and last points.
2. **Count** with a stack. For each turning point: add it to the stack; then, while the stack has at least 3 points: X = |last − second last|, Y = |second last − third last|. If X < Y, stop and take the next point. If the stack has exactly 3 points, count Y as a **half** cycle and remove the first point. Otherwise count Y as a **full** cycle and remove the two points that formed Y (keep the last point).
3. At the end, each remaining neighbouring pair in the stack is a **half** cycle.
4. Range = high − low; mean = (high + low)/2. Check: total count = (number of turning points − 1)/2.

Worked example: turning points −2, 1, −3, 5, −1, 3, −4, 4, −2. Counts by range: 3 → 0.5; 4 → 1.5 (one full cycle and one half); 6 → 0.5; 8 → 1.0 (two halves); 9 → 0.5. Total 4.0 = (9 − 1)/2. The only full cycle has range 4 (between −1 and 3).

**Damage (Palmgren–Miner):** D = Σ n_i / N_i, where N_i is cycles to failure at range S_i from the material's S-N curve. Basquin form: N = A · S^(−m) (handbooks often write N = (S/Sf)^(1/b) with b < 0; then m = −1/b and A = Sf^(−1/b)). Zero range gives no damage; a range beyond static capacity means immediate failure. D ≥ 1 predicts failure. The S-N data and any mean-stress correction (Goodman, Gerber, Smith-Watson-Topper) must come from a named source. Never use a singular peak stress for fatigue; use a hot-spot or notch-corrected value.

```python
def rainflow(series):
    pts = []
    for x in series:
        if not pts or x != pts[-1]:
            pts.append(float(x))
    tp = [pts[0]] + [b for a, b, c in zip(pts, pts[1:], pts[2:]) if (b - a) * (c - b) < 0] + [pts[-1]] if len(pts) > 2 else pts
    cycles, st = [], []
    for p in tp:
        st.append(p)
        while len(st) >= 3:
            x, y = abs(st[-1] - st[-2]), abs(st[-2] - st[-3])
            if x < y:
                break
            if len(st) == 3:
                lo, hi = sorted(st[0:2]); cycles.append((hi - lo, (hi + lo) / 2, 0.5)); st.pop(0)
            else:
                lo, hi = sorted(st[-3:-1]); cycles.append((hi - lo, (hi + lo) / 2, 1.0)); del st[-3:-1]
    for a, b in zip(st, st[1:]):
        lo, hi = sorted((a, b)); cycles.append((hi - lo, (hi + lo) / 2, 0.5))
    return cycles  # (range, mean, count)

def miner(cycles, A, m):
    return sum(n / (A * r**(-m)) for r, _, n in cycles if r > 0)

print(rainflow([-2, 1, -3, 5, -1, 3, -4, 4, -2]))
```

## 7. Quick formulas

| Use | Formula and rule |
|---|---|
| Bolt preload | Preload Fi ≈ 0.7 × proof load; torque T = K · F · d with K ≈ 0.2 (d = nominal diameter). Preload scatter from about ±3% (ultrasonic control) to ±35% (dry torque). |
| Thermal contact | Q = h_c · A · ΔT. In vacuum the gas path disappears; h_c falls by about an order of magnitude from around 200 K to 20 K and rises with contact pressure. Never assume perfect contact in vacuum or cryogenic cases. |
| Random vibration | Q = 1/(2ζ) (ζ = damping ratio). Miles' equation: G_RMS ≈ √(π/2 · f_n · Q · ASD) (f_n natural frequency, ASD input acceleration spectral density at f_n). Design to 3σ. Shock response spectra commonly use Q = 10. |
| Modal extraction | Extract modes until cumulative effective mass reaches 80–90% in each direction and the range covers about 1.5–2 × the highest excitation frequency. |
| Acoustic mesh | At least 6 elements per wavelength at the highest frequency (a minimum, not a guarantee; confirm by convergence). |
| Lumped heat | Biot number Bi = h L / k below 0.1 means the body can be treated as one temperature. Fourier number Fo = α Δt / L² bounds transient step accuracy. |
| Electromagnetic skin depth | δ = √(2 / (ω μ σ)); put at least 2 elements within the skin depth. |
| Explicit time step | Δt ≤ L_min / c (c = wave speed in the material). |
| Validation uncertainty (ASME V&V 20) | u_val² = u_num² + u_input² + u_D²; comparison error E = simulation − experiment. If |E| ≤ u_val, model error cannot be detected at this resolution (it is not a pass/fail stamp). |
| Fracture | G = K² / E′; read J from the domain integral (check it is the same on several contours), not from the singular tip stress. |
