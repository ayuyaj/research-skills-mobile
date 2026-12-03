# Counterexamples and axiom checks

## The prime directive

A claim is **REFUTED** only when Lean accepts a proof of its negation that contains no `sorry`, and `#print axioms` on that proof shows only `propext`, `Classical.choice`, `Quot.sound` (plus `Lean.ofReduceBool` and related compiler-trust axioms only if the student explicitly chose `native_decide`). A witness found by hand, by `#eval`, by a search script or on the web is a *hypothesis* until then.

Results:
- **REFUTED**: certified as above.
- **WITNESS FOUND BUT UNCERTIFIED**: a candidate looks right, but Lean has not accepted the certificate yet, or a non-standard axiom appeared.
- **INCONCLUSIVE**: nothing found in the ranges searched (say which ranges and methods). This is not evidence that the claim is true.

Safety: never edit `theorem T : P := by sorry` into `theorem T : ¬ P`. Add new declarations next to it (`T_counterexample`, and optionally `T_salvaged`).

## Shape normalization

Strip the leading binders and classify the body; peel mixed quantifiers one layer at a time.

| # | Shape | What a disproof shows | First methods |
|---|---|---|---|
| 1 | `∀ x : α, P x` | `∃ x, ¬ P x` | decide cascade → known facts → enumerate |
| 2 | `∀ x, P x → Q x` | `∃ x, P x ∧ ¬ Q x` | decide cascade → known facts → enumerate |
| 3 | `∃ x : α, P x` | `∀ x, ¬ P x` | `decide` (needs α finite and P decidable) |
| 4 | `P ∧ Q` | `¬ P ∨ ¬ Q` | disprove the easier conjunct |
| 5 | `P ∨ Q` | `¬ P ∧ ¬ Q` | disprove both |
| 6 | `a = b`, `a ≤ b` | `a ≠ b`, `¬ (a ≤ b)` | `norm_num`, `omega`, `decide` |
| 7 | decidable fact `P` | `¬ P` | `decide` |

**Target profile** (write it down before searching): shape; free variables and their types; whether the domain is finite (and its size); whether the statement is decidable (ask the student to run `#check (inferInstance : Decidable (∀ x : Fin 8, P x))`; "failed to synthesize Decidable" means no); the candidate grid (e.g. "Fin 8 × Fin 8 = 64 cases", "n from 0 to 63").

## Methods (cheap first)

| Method | When | How the student runs it |
|---|---|---|
| **decide cascade** | finite or concrete | `by decide`, then `norm_num`, `omega`, `simp`, `rfl` |
| **known counterexample** | famous false claims | look it up (web search if available in this chat, citing the source; otherwise say it is from memory) and verify in Lean |
| **mining hypotheses** | hypotheses that look too weak | try degenerate cases: 0, 1, empty set, constant function, x = y, negative numbers, n = 2 |
| **enumerate** | ℕ, ℤ, small finite types | `#eval (List.range 100).filter (fun n ↦ decide (¬ P n))` (P must be computable) |
| **random testing** | quick sanity check | `plausible` tactic (mathlib) on the goal: it reports a counterexample if it finds one |
| **tactic probes** | nearly-concrete goals | `norm_num`, `simp`, `positivity` on the specialized statement |
| **external computation** | larger searches | if a code tool is available in this chat, a short script; otherwise give the student a Python snippet to run in a free notebook; show the code first |

Report each try as (method, settings, outcome) so later attempts do not repeat it, and widen the search each round (larger range, other method).

## Certificate templates

Shape 1 (witness `w0`):

```lean
theorem T_counterexample : ∃ w : α, ¬ P w := by
  refine ⟨w0, ?_⟩
  decide            -- or: norm_num / omega

theorem T_negated : ¬ ∀ x : α, P x := not_forall.mpr T_counterexample
```

Shape 2:

```lean
theorem T_counterexample : ∃ w, P w ∧ ¬ Q w := by
  refine ⟨w0, ?_, ?_⟩
  · decide          -- P w0
  · decide          -- ¬ Q w0
```

Then derive the negation of the original:

```lean
theorem T_negated : ¬ ∀ x, P x → Q x := by
  obtain ⟨w, hp, hq⟩ := T_counterexample
  exact fun h ↦ hq (h w hp)
```

Shape 3 (finite α):

```lean
example : ¬ (∃ x : α, P x) := by decide
-- fallback when decide fails:
example : ¬ (∃ x : α, P x) := by
  rintro ⟨x, hx⟩
  fin_cases x <;> exact absurd hx (by decide)
```

Shape 4 and 5:

```lean
theorem T_counterexample (h : ¬ P) : ¬ (P ∧ Q) := fun ⟨hp, _⟩ ↦ h hp
theorem T_counterexample' (hp : ¬ P) (hq : ¬ Q) : ¬ (P ∨ Q) := fun h ↦ h.elim hp hq
```

The final artifact must be closed (apply these to actual proofs of `¬ P`, `¬ Q`).

Shape 6 and 7:

```lean
example : ¬ (2 + 2 = 5) := by norm_num
example : ¬ (10 ≤ 3) := by omega
```

Cascade order inside a slot: `decide` → (`native_decide` only with opt-in) → `norm_num` → `omega` → `simp` → `rfl`. If all fail, record a near miss and the error.

Worked example: "n² + n + 41 is prime for every natural n" (Euler's polynomial).

```lean
import Mathlib

theorem euler_counterexample : ∃ n : ℕ, ¬ Nat.Prime (n ^ 2 + n + 41) :=
  ⟨40, by norm_num⟩            -- 40² + 40 + 41 = 1681 = 41²

theorem euler_false : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) :=
  not_forall.mpr euler_counterexample

#print axioms euler_false
```

Status until the student runs it: WITNESS FOUND BUT UNCERTIFIED.

**`native_decide`** evaluates with compiled code: fast, but it adds trust in the compiler (an extra axiom such as `Lean.ofReduceBool`) and is not accepted in mathlib. Use only if the student opts in, and say so in the report.

**Salvage.** When the original is false, propose a weaker true statement (extra hypothesis, smaller range, corrected constant) as `T_salvaged`, with the student's agreement, proved separately.

## Disprove summary template

```
Target: <statement>    Shape: <1-7>    Domain: <finite size / range>
Attempts: <method, settings, outcome> per round
Witness: <value or none>    Certificate: <Lean code>
Lean result (pasted by student): <no errors / error text>
Axioms: <#print axioms output>
Result: REFUTED / WITNESS FOUND BUT UNCERTIFIED / INCONCLUSIVE
Source (if a known counterexample): <citation or "from memory, unverified">
Salvage suggestion: <weaker statement, if any>
```

## Axiom checks

Ask the student to add, below a finished theorem:

```lean
#print axioms my_theorem
```

| Output | Meaning |
|---|---|
| `'my_theorem' does not depend on any axioms` | fully constructive; fine |
| some of `propext`, `Classical.choice`, `Quot.sound` | standard mathlib foundations; fine |
| `sorryAx` | a `sorry` remains here or in a lemma it uses; not finished |
| `Lean.ofReduceBool` (and similar) | `native_decide` was used; acceptable only by explicit choice |
| any other name | a custom `axiom`; must be reported and eliminated |

Inside a `namespace`, use the full name (`#print axioms MyNamespace.my_theorem`) or put the command inside the namespace. Private declarations may not be found by name.

## Eliminating custom axioms

1. **Audit**: list every `axiom`, which theorems use it, and how often.
2. **Plan** for each: search strategy, needed lemmas, difficulty, priority (most-used first; dependencies bottom-up).
3. **Search mathlib hard**: many "axioms" are existing theorems (replace `axiom` by `theorem ... := lemma`).
4. Common outcomes: it is in mathlib; it combines 2-3 mathlib lemmas; it needs splitting into helper lemmas; it is a placeholder (turn it into `theorem ... := by sorry` and fill it with the Prove workflow); rarely, it is false (weaken it and update the theorems that use it, with the student's agreement).
5. Re-run `#print axioms` after each elimination and track the count going down.

Never add a new axiom while removing old ones, and never replace a weak axiom with a stronger one. Keeping an axiom is acceptable only with the student's explicit agreement, a written plan to remove it, and never in work meant for mathlib.
