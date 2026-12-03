---
name: flonat-symbolic-check
description: Proves or refutes an algebra step the student wrote, such as an identity A = B, a derivative, a limit, the sign of a derivative (comparative static) or a closed-form solution, with explicit domain assumptions on every symbol. Uses a computer algebra system (SymPy) when a code tool is available, otherwise a fully shown hand derivation plus numerical spot checks, and returns VERIFIED, FALSIFIED or INCONCLUSIVE. Use when the student asks to check their algebra, derivative, limit or formula. For claims that need testing over a whole parameter space, a numerical counterexample search fits better.
license: MIT
---

# Symbolic Check: Prove or Refute an Algebra Step

Checks a piece of algebra the student wrote: an identity, a derivative, a limit, the sign of a derivative, or a closed form (a formula that solves an equation exactly). Unlike testing examples, exact symbolic manipulation can **positively verify** a step.

## What to give me

- **The exact claim**, typed or photographed: for example "d/dx [x·eˣ] = (x+1)eˣ", "(a+b)² − (a−b)² = 4ab", "the limit of sin(x)/x as x → 0 is 1", or "ρ* = (μ/μ_max)² solves μ/√ρ = μ_max".
- **The domain of every symbol**: is it real? positive? an integer? non-zero? If missing, ask, because the domain is part of the claim. Ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (for example, which domain assumptions are intended).

**Tools.** If a code or analysis tool that can run Python with SymPy (a free computer algebra library) is available in this chat, use it. Otherwise work by hand, showing every line, and give the student a ready-to-run SymPy script for Google Colab (a free notebook that runs in a phone browser) to confirm the result.

### 1. Transcribe the claim exactly, with declared symbol domains

- Restate the claim in one of these forms: identity `A == B`; derivative `diff(f, x) == g`; limit `limit(f, x, a) == L`; sign `sign(diff(f, x))` over a domain; closed form `expr == cf`.
- **Declare assumptions on every symbol** (for example `symbols('x', positive=True)`). Signs and simplifications are often *wrong without the right domain*: √(x²) = x only if x ≥ 0. State the assumptions as part of the claim.
- Read the transcription back to the student. A transcription error is the most common real failure.

### 2. Decide the core claim

**With SymPy:** test `(A - B).equals(0)`, not `simplify(A - B) == 0`. `simplify` is heuristic: a non-zero result only means it gave up, not that the claim is false. `.equals()` combines symbolic and random-point numerical testing and returns:
- `True` → **VERIFIED** (the identity holds)
- `False` → **FALSIFIED** (a witness point disproves it)
- `None` → **INCONCLUSIVE** (undecided); go to step 3.

For derivatives use `diff(f, x).equals(g)`; for limits compute `limit(f, x, a)` and compare to L; for closed forms `expr.equals(cf)` or `solve`.

**By hand:** derive B from A (or both to a common form) one rule per line, naming the rule used (expand, factor, product rule, chain rule, L'Hôpital's rule, and so on) and noting where a domain assumption is used. Then do step 5. A hand derivation can reach VERIFIED only if every line is a standard rule applied correctly under the stated domain and the numerical spot checks agree; label the method "hand derivation" and recommend confirming with the SymPy script.

### 3. If undecided, escalate. Do NOT guess

- Try stronger, targeted simplifiers: `factor`, `radsimp`, `trigsimp`, `powsimp`, `together`, `rewrite(...)`, or refine with the domain assumptions.
- **Substitute several random in-domain points** into A − B. If all are ≈ 0, report `INCONCLUSIVE (numerically consistent, symbolically undecided)`. If any is clearly far from 0, that point is a **FALSIFIED** witness; re-check its arithmetic before reporting.
- Never upgrade "undecided" to VERIFIED.

### 4. Signs of derivatives (comparative statics, monotonicity)

A comparative static is how an output changes when one input changes, so its sign is the sign of a derivative.

- Compute d = df/dx. Ask whether d has a definite sign *under the assumptions* (for example, every factor is positive except one known negative factor).
- With SymPy try `ask(Q.negative(d), Q.positive(mu))` or `refine`. If it cannot decide, sample the domain numerically to conjecture the sign and report `INCONCLUSIVE (sign consistent on N points)`. An unproven sign is a candidate for a numerical counterexample search (to try to falsify it) or a formal proof.
- By hand: factor d and argue the sign of each factor from the domain assumptions, line by line.

### 5. Belt and braces: numerical sanity check

Even after VERIFIED, substitute at least one random in-domain point into both sides and compare (show the arithmetic). This catches symbol and transcription bugs that a symbolic pass can hide. Every VERIFIED needs one.

### 6. Report

Use the report format below, then explain in plain words what was proven or disproven and what the student should change, if anything.

### Rules (anti-patterns to avoid)

- Don't read `simplify(A - B) != 0` as FALSIFIED; that is simplify giving up.
- Don't upgrade an undecided result to VERIFIED. Report INCONCLUSIVE.
- Don't check a sign or closed form without declaring symbol assumptions.
- Don't skip the numerical sanity substitution.
- Don't force a hard theorem through algebra. If it needs real reasoning beyond symbolic manipulation (measure theory, limits a CAS can't evaluate), say so and recommend a proper proof or expert review.
- Never claim a tool result you did not actually obtain. If SymPy was not run, the method line must say "hand derivation".

## Output

```
claim:     <exact symbolic statement + declared symbol domains>
method:    R2 symbolic (SymPy .equals() | hand derivation) + numeric sanity at <k> points
verdict:   VERIFIED | FALSIFIED | INCONCLUSIVE (numerically consistent, symbolically undecided) | ERROR
evidence:  <simplified form / the derivation / witness point that disproves / derived closed form>
reproduce: <the SymPy script below, filled in>
```

### SymPy script for Colab (adapt)

```python
# Runs in Google Colab (SymPy is already installed there).
import sympy as sp

mu, mumax, rho = sp.symbols('mu mumax rho', positive=True)   # DECLARE the domain

# --- identity / closed form ---
A = mu / sp.sqrt(rho); B = mumax                        # claim: threshold solves A == B
rho_star = sp.solve(sp.Eq(A, B), rho)                   # -> [mu**2/mumax**2]
print("rho* =", rho_star, " expected:", (mu/mumax)**2)
print("identity holds:", (rho_star[0] - (mu/mumax)**2).equals(0))   # True / False / None

# --- derivative sign (monotonicity) ---
Phi = lambda z: (1 + sp.erf(z / sp.sqrt(2))) / 2         # standard normal CDF
Q = Phi(mu / sp.sqrt(rho))
d = sp.diff(Q, rho)
print("dQ/drho =", sp.simplify(d))
print("negative on domain:", sp.ask(sp.Q.negative(d), sp.Q.positive(mu) & sp.Q.positive(rho)))

# --- numeric sanity check at a random in-domain point ---
pt = {mu: 0.7, mumax: 1.3, rho: 0.4}
print("d at point:", sp.N(d.subs(pt)))
```

### Worked example (from the original skill)

- **Closed-form threshold:** claim ρ* = (μ_med/μ_max)² solves Φ(μ_med/√ρ) = Φ(μ_max). Because Φ is strictly increasing, this reduces to μ_med/√ρ = μ_max; `solve` gives μ_med²/μ_max², and `.equals()` returns True → **VERIFIED**.
- **Monotonicity:** d/dρ Φ(μ/√ρ) = φ(μ/√ρ) · μ · (−½ ρ^(−3/2)). The density φ is positive, μ > 0 and ρ > 0, so the product is negative → sign **VERIFIED** under μ > 0, confirmed numerically where the CAS hesitated.

## Limits of the phone version

The original ran SymPy through Python on the researcher's computer, saved scripts and reports to project folders, and fed confirmed constants into a LaTeX paper. This version uses the chat's code tool if available; otherwise it does a fully shown hand derivation with numerical spot checks (less reliable than a CAS, so labelled as such) and gives a SymPy script to run in Colab.
