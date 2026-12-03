---
name: flonat-numerical-check
description: Stress-tests a mathematical claim the student wrote but has not proven (monotonicity, a threshold, an inequality, a comparative static, a closed form or a limit) by hunting for counterexamples across its parameter space, and reports FALSIFIED or INCONCLUSIVE, never VERIFIED. Use when the student asks whether a conjecture really holds, wants a counterexample, or wants to check "is this always true" before claiming it. For an algebraic proof of an identity or derivative, a symbolic check fits better.
license: MIT
---

# Numerical Check: Try to Break a Math Claim

Tries hard to break a mathematical claim by testing it on many cases. One genuine counterexample (a case where the claim fails) kills the claim. A large clean sweep is **evidence, never proof**.

## What to give me

- **The claim**, in words or symbols. For example: "f(x) = x/(1+x) is increasing for x > 0", "n² + n + 41 is prime for every whole number n", or "Q(ρ) decreases as ρ rises".
- **The domain**: which variables, which ranges, and any side conditions (for example "mean above ½").
- Optionally, how the quantity is computed (a formula, a short procedure, or code), if it is not a simple formula.

If the domain is missing, ask for it before testing. Ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (domain, tolerance, how hard to search).

**Where the sweep runs.** If a code or analysis tool is available in this chat, use it to run the sweep (Python with NumPy, fixed random seed). Otherwise do a smaller sweep by hand, showing the working, and give the student a ready-to-run script for Google Colab (a free notebook that runs in a phone browser) so they can run thousands of cases and paste the output back.

### 1. Turn the claim into a test that must hold everywhere

Restate the claim as a condition P(x) that must hold for **every** x in a domain D. Make the failure condition explicit and numerical.

- "Q(ρ) is decreasing in ρ" → P := the largest step up, max over i of (Q(ρᵢ₊₁) − Q(ρᵢ)), is ≤ tol on a ρ-grid.
- "Threshold ρ* separates help from hurt" → P := (Q < p_max) exactly when (ρ > ρ*).
- Write the domain D precisely: which parameters, which ranges, which side conditions.

Show the student this restatement and confirm it matches what they meant.

### 2. Sample the domain so it represents the TRUE object

This step fools people. If the claim is about a continuous object or a large-n limit (what happens with very many items), a tiny discrete example is NOT that object. It carries small-sample artifacts (ties, lumps, odd/even effects, staircase jumps) that create *fake* violations.

- For large-n or continuous claims, represent each random instance with **dense sampling** (hundreds of points), so the computed quantity approximates the limit.
- Generate instances from **varied shapes** (uniform, skewed, bimodal i.e. two humps, heavy-tailed i.e. with extreme values) so the search is adversarial, not cherry-picked.
- For claims about whole numbers, test systematically (all n up to some bound) and also try "suspicious" values (multiples of constants in the formula, values that make a term vanish).

### 3. Evaluate on an INTERIOR grid, smoothly, with a noise-aware tolerance

- Grid the parameter on the **interior** (for example ρ from 0.02 to 0.98, not 0 to 1). Endpoints breed boundary artifacts.
- Prefer a **smooth** evaluation (for example finding a crossing point with a root-finder) over counting with on/off indicators, which jitter and create false steps.
- Set the violation **tolerance about ten times above the numerical noise floor**. Measure the floor first on a case you believe holds. Too tight gives false alarms; too loose misses real breaks.

### 4. Sweep, count, keep the worst case, with a fixed seed

- Run thousands of random instances when a code tool is available; fix the random seed so the run can be repeated.
- Count genuine violations and **keep the worst counterexample** (the instance and how big the violation is).
- By hand: test a planned set of cases (typical, extreme-but-interior, and adversarial ones), show the arithmetic for each, and report the exact number tested.

### 5. Diagnose a surprise BEFORE trusting it

If you find violations (or a suspiciously high or low rate), do not report the raw number yet. Check it is not an artifact:

- Re-evaluate the worst case on a finer grid. Is the "violation" a real interior feature, or a jump at an endpoint or a small-n tie?
- Re-run with **denser sampling** and with **odd versus even n**. An artifact shrinks as you approach the continuous limit; a real effect stays.
- Re-compute the worst counterexample exactly (by hand or with exact fractions) before calling the claim FALSIFIED.
- Only once it survives these checks is it real. Tell the student what surprised you and how you diagnosed it.

### 6. Characterise the violations: find the cause, not just a rate

A bare "X% violate" is weak. Break the results down by instance features (shape, skew, gap between groups, bimodality) and report what drives the failures. Example: "non-monotonicity is a **bimodal** phenomenon: 18% of bimodal instances versus about 0% of unimodal ones." This turns a number into a finding.

### 7. Report

Use the report format below. If the claim survived, suggest the next rung: an algebraic (symbolic) check or a formal proof. If it failed, help the student restate the claim so it matches the evidence (for example, restrict the domain to the cases that never failed, and test that restated claim again).

### Rules (anti-patterns to avoid)

- Don't test a continuous or large-n claim with tiny discrete instances; ties and lumps fabricate violations. (In the original worked example, a small-n sweep showed 29% violations; dense sampling showed the real 6%.)
- Don't evaluate at exact parameter endpoints.
- Don't set the tolerance near the noise floor, or absurdly loose.
- Don't trust the first surprising number; diagnose artifact versus real first.
- Don't report a bare violation rate; characterise what drives it.
- Never claim VERIFIED. A numerical check can only FALSIFY or SUPPORT. Say "no counterexample in N draws".
- Never invent sweep results. If the sweep was not run, say so; if it was run by hand, give the exact N.

## Output

A verification report in a code block:

```
claim:     <the exact statement tested, with its domain>
method:    R1 numerical falsification (N=<trials>, nsamp=<density>, grid=<interior range>, tol=<t>, seed=<s>; run by <code tool | hand | student's Colab run>)
verdict:   FALSIFIED | INCONCLUSIVE (supported: no counterexample in N) | INCONCLUSIVE | ERROR
evidence:  <worst counterexample instance + violation size>  OR  <"no counterexample"; sweep parameters>
mechanism: <what feature drives violations, if any>
reproduce: <the script below, with its seed>
```

Then a short plain-language summary: what was tested, what it means, and what to do next.

### Colab script skeleton (adapt to the claim)

```python
# Runs in Google Colab (NumPy and SciPy are already installed there).
import numpy as np
from scipy.optimize import brentq   # for smooth root-finding, if needed

SEED = 0
RNG = np.random.default_rng(SEED)
GRID = np.linspace(0.02, 0.98, 90)   # interior grid, no endpoints
TOL = 1e-4                           # ~10x above the measured noise floor

def draw_instance(rng, nsamp):
    """One random instance, from varied shapes, densely sampled."""
    shape = rng.choice(["uniform", "skewed", "bimodal", "heavy"])
    if shape == "uniform":
        x = rng.uniform(0, 1, nsamp)
    elif shape == "skewed":
        x = rng.beta(2, 5, nsamp)
    elif shape == "bimodal":
        x = np.concatenate([rng.normal(0.3, 0.05, nsamp // 2),
                            rng.normal(0.8, 0.05, nsamp - nsamp // 2)])
    else:
        x = rng.standard_t(2, nsamp)
    return shape, x

def in_domain(inst):
    return True            # TODO: the claim's side conditions

def quantity(inst, t):
    raise NotImplementedError   # TODO: the claimed object at parameter t

def sweep(n_trials=5000, nsamp=500):
    viol, worst, by_shape = 0, (-np.inf, None), {}
    for _ in range(n_trials):
        inst = draw_instance(RNG, nsamp)
        if not in_domain(inst):
            continue
        Q = np.array([quantity(inst, t) for t in GRID])
        up = np.diff(Q).max()            # violation statistic for "decreasing"
        if up > worst[0]:
            worst = (up, inst)
        if up > TOL:
            viol += 1
            by_shape[inst[0]] = by_shape.get(inst[0], 0) + 1
    return viol, worst, by_shape

viol, worst, by_shape = sweep()
print("violations:", viol, "| worst step:", worst[0], "| by shape:", by_shape)
```

### Worked example (from the original skill)

Claim: "Q₀(∞; ρ) is monotone decreasing in ρ for all competence distributions (mean above ½, dispersed)", which implied a single-threshold conjecture.

- Naive small-n sweep: **29%** violations, suspicious; the worst case was a balanced even-n group.
- Diagnosed: even-n ties plus an endpoint staircase, an **artifact**.
- Corrected (dense sampling, interior grid, smooth root-find evaluation, tol = 10⁻⁴): **6%** real violations, worst step +0.013.
- Characterised: non-monotonicity is a **bimodal** phenomenon (18% of bimodal versus 3 of 3363 unimodal instances).
- Verdict: **FALSIFIED**. The conjecture was dropped and replaced by the characterised finding.

## Limits of the phone version

The original ran seeded Python sweeps on the researcher's computer, saved the script in an `experiments/` folder and the report in a `reviews/` folder, and fed numbers into a LaTeX paper through a generated macro file. This version runs the sweep with the chat's code tool if one is available; otherwise it does a smaller hand sweep and gives a Colab script for the full run. Reports are delivered in the chat.
