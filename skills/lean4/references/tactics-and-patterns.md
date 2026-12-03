# Tactics, phrasebook and proof templates

Examples are illustrative: lemma names and exact behaviour depend on the mathlib version, so every snippet must be run by the student before it counts as checked.

## Decision tree

```
What is the goal?
├─ I already have a term of exactly this type → exact h / assumption
├─ A lemma's conclusion matches → apply lemma / refine lemma ?_ ?_
├─ Equality
│   ├─ true by definition → rfl
│   ├─ needs rewriting → rw [h] / rw [← h]
│   ├─ algebra in a commutative ring → ring ; with division → field_simp then ring
│   ├─ concrete numbers → norm_num
│   └─ two functions / sets equal pointwise → ext x (funext x)
├─ ∀ x, P x  or  A → B → intro x / intro h
├─ ∃ x, P x → use w   (or refine ⟨w, ?_⟩)
├─ A ∧ B or A ↔ B → constructor  (or exact ⟨hA, hB⟩)
├─ A ∨ B → left / right
├─ ≤ < ≥ >
│   ├─ linear over ℕ, ℤ → omega
│   ├─ linear over ℚ, ℝ → linarith
│   ├─ nonlinear → nlinarith [sq_nonneg (a - b), ...] / positivity
│   └─ monotone step (a + c ≤ b + c from a ≤ b) → gcongr
├─ False → contradiction / exact absurd h nh / linarith / omega
├─ Use a hypothesis that is ∃, ∧ or ∨ → obtain ⟨x, hx⟩ := h / rcases h with h1 | h2
└─ Don't know → exact? / apply? / simp? / rw? / hint
```

## Tactic quick reference

| Want to... | Tactic |
|---|---|
| Close with a term | `exact t` |
| Reduce the goal with a lemma | `apply l`, `refine l ?_ h` |
| Rewrite once | `rw [l]`, `rw [← l]`, `rw [l] at h` |
| Normalize | `simp`, `simp only [l1, l2]`, `simp at h`, `simpa using h`, `norm_num`, `ring_nf` |
| Split cases | `by_cases h : P`, `rcases h with ⟨x, hx⟩ \| h'`, `obtain`, `cases`, `interval_cases n`, `fin_cases x` |
| Induction | `induction n with \| zero => ... \| succ k ih => ...`, `Nat.strong_induction_on` |
| Prove ∃ | `use w` |
| Prove ∧ / ↔ | `constructor` |
| Function / set equality | `ext x`, `funext x`, `Set.ext` |
| Same shape with different parts | `congr 1`, `gcongr`, `convert h using 2` |
| Restate the goal | `show P`, `change P` (definitional) |
| Backwards step | `suffices h : B by ...` |
| Contradiction / contrapositive | `by_contra h`, `push_neg at h`, `contrapose! h`, `exfalso` |
| Domain automation | `ring`, `field_simp`, `linarith`, `nlinarith`, `omega`, `positivity`, `norm_num`, `decide`, `continuity`, `fun_prop`, `measurability`, `aesop`, `grind` |

### simp

- `simp` uses every `@[simp]` lemma; `simp only [l1, l2]` uses just those (clearer, faster, more stable).
- `simp?` prints the `simp only [...]` call it used: commit to that in non-final positions.
- `simp [h]` uses hypothesis `h`; `simp at h` simplifies a hypothesis; `simp at *` everything; `simpa [l] using h` = simplify both goal and `h` then close with `h`.
- Do not use `simp` for a single obvious rewrite (`rw`), and never put a tactic after a `simp` that already closed the goal ("no goals" error).
- A good `@[simp]` lemma makes the right side simpler and does not loop; never tag a commutativity-like lemma `@[simp]`.

### norm_num vs simp vs linarith

`norm_num` handles concrete numbers (`2 + 2 = 4`, `(7 : ℝ) < 10`, primality of a specific number); `simp` rewrites with lemmas and hypotheses (and can eliminate a variable via `simp [h] at h2`); `linarith` combines linear inequalities with symbolic terms; `omega` does the same over ℕ and ℤ (including `-`, `/` and `%` by constants). Typical contradiction pattern: `simp [h] at h2`, then `have : (0 : ℝ) < 4 / ε := by positivity`, then `linarith`.

### grind

SMT-style automation: congruence closure, case splits and arithmetic solvers. Use when `simp` normalizes but does not close, the goal mixes equalities, inequalities and algebra, or it is finite-domain (`Fin`, `Bool`). `grind?` suggests a call; `grind [l1, l2]` adds lemmas; `grind only [...]` restricts them; `grind (splits := 0)` stops case-splitting if it explodes. Local hypotheses are already used (passing one gives a "redundant parameter" error). Prefer `omega`, `linarith`, `nlinarith`, `simp` when one domain dominates.

### fun_prop and friends

`fun_prop` proves `Continuous`, `Differentiable`, `Measurable` for functions built from simpler ones; `fun_prop (disch := assumption)` uses hypotheses for side goals. `continuity` and `measurability` are older, slower alternatives. `positivity` proves `0 < e` or `0 ≤ e` from the shape of `e`.

### Suggestion tactics (probes only)

`exact?` (one lemma that closes the goal), `apply?` (lemmas that reduce it), `rw?` (a rewrite), `simp?` (the simp set used), `hint` (tries a list of tactics; mathlib), `try?` (newer Lean). Replace each with the explicit code it prints, then re-run. They can time out in the web editor; then try a smaller goal or a search site.

### Commands

`#check e`, `#check @lemma` (shows implicit arguments), `#print lemma`, `#print axioms thm`, `#eval e` (computable values only), `example : P := by ...` (test without naming), `set_option maxHeartbeats 400000 in` (one slow proof; use sparingly).

## Phrasebook: mathematical English to Lean

| Maths | Lean |
|---|---|
| "Observe A, because r" | `have h : A := r` (or `:= by tac`) |
| "We claim A. Proof ..." | `have h : A := by` + indented proof |
| "By definition X = Y" | `have : X = Y := rfl` |
| "Follows from h" | `exact h` / `assumption` |
| "Replace hypothesis h by f h" | `replace h := f h` |
| "By lemma A it suffices to show ..." | `apply A` |
| "It suffices to show B" | `suffices h : B by <finish using h>` then prove B |
| "By definition the goal is A'" | `change A'` |
| "Let x be arbitrary" / "Assume P" | `intro x` / `intro hP` |
| "Take x = w" | `use w` |
| "Let x with P x (from h)" | `obtain ⟨x, hx⟩ := h` |
| "Either A or B" | `rcases h with hA \| hB` |
| "Case P / case not P" | `by_cases hP : P` |
| "Suppose for contradiction not A" | `by_contra h` (then `push_neg at h`) |
| "This contradicts h" | `exact absurd h nh` / `contradiction` |
| "Contrapositive" | `contrapose! h` |
| "To show x = y show x ≤ y and y ≤ x" | `apply le_antisymm` |
| "Since X ≤ Z, suffices Z ≤ Y" | `apply h.trans` (`h.trans_lt` for <) |
| "Add the inequalities termwise" | `gcongr` (or `add_le_add h1 h2`) |
| "Goal is h up to rearranging" | `convert h using 1` then fix the leftover goals |
| "Clearly positive" | `positivity` |
| "Without loss of generality a ≤ b" | `wlog h : a ≤ b with H` |
| "Two sets are equal: pick an element" | `ext x`, then `constructor` |
| "A ⊆ B: let x ∈ A" | `intro x hx` |
| "We conjecture A" | `theorem A_conj : A := by sorry` |

Pitfall: `rintro x rfl` substitutes an equation, and may eliminate the *older* variable (`m`) rather than the new one, so later references to `m` give "unknown identifier". Use `intro x h` then `rw [h]` or `subst x` when the name matters.

## Proof templates

```lean
-- Structured proof with steps to fill
theorem my_theorem (n : ℕ) : conclusion := by
  -- Strategy: ...
  have h1 : step1 := by
    sorry
  have h2 : step2 := by
    sorry
  sorry  -- combine h1 and h2

-- Induction
theorem induction_example (n : ℕ) : P n := by
  induction n with
  | zero => sorry           -- base case
  | succ k ih => sorry      -- ih : P k, goal P (k + 1)

-- Strong induction
theorem strong_example (n : ℕ) : P n := by
  induction n using Nat.strong_induction_on with
  | _ n ih => sorry         -- ih : ∀ m < n, P m

-- Cases on a disjunction
theorem cases_example (h : A ∨ B) : C := by
  rcases h with hA | hB
  · sorry
  · sorry

-- Existence, then two properties
theorem exists_example : ∃ x, P x ∧ Q x := by
  refine ⟨witness, ?_, ?_⟩
  · sorry
  · sorry

-- Iff
theorem iff_example : A ↔ B := by
  constructor
  · intro hA
    sorry
  · intro hB
    sorry

-- Unique existence
theorem unique_example : ∃! x, P x := by
  refine ⟨witness, ?_, ?_⟩
  · sorry                     -- P witness
  · intro y hy
    sorry                     -- y = witness

-- if-then-else in a hypothesis
theorem ite_example (h : if P then A else B) : C := by
  by_cases hP : P
  · simp only [hP, if_true] at h
    sorry
  · simp only [hP, if_false] at h
    sorry
```

Worked example (induction with a sum; check it in the editor):

```lean
import Mathlib

open Finset in
theorem two_mul_sum_range (n : ℕ) : 2 * (∑ i ∈ range (n + 1), i) = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [sum_range_succ, mul_add, ih]
    ring
```

Tips: start with the easiest sorry; run after each fill; keep each `have` small enough that its goal is readable.

## calc chains

```lean
calc a = b := by rw [h1]
  _ ≤ c := by gcongr
  _ < d := by linarith
```

- Each step needs its own justification; relations may mix (`=`, `≤`, `<`) and Lean combines them.
- If `simp` ran before the `calc`, start the chain from the **simplified** form (e.g. `‖x‖` may already be `|x|`, `1 / m` may be `m⁻¹`), otherwise the first step does not match.
- Write type ascriptions on the first term when numbers are involved: `calc (a : ℝ) = ...`.
- `gcongr` inside a calc step proves monotone steps like `a + c ≤ b + c` or `x * y ≤ x * z` (it may ask for side goals like `0 ≤ x`).
- Typical chains: triangle inequality (`abs_add`, `norm_add_le`), bounding a sum term by term (`Finset.sum_le_sum`).

## Domain hints

- **Algebra**: `ring`, `field_simp` (needs `≠ 0` facts in context), `group`, `abel`, `linear_combination h1 - 2 * h2` for equalities that follow linearly from hypotheses.
- **Number theory**: `omega`, `decide` (small numbers), `norm_num` (primes, divisibility of numerals), `Nat.Prime`, `∣` is typed `\mid`, `Nat.ModEq` written `a ≡ b [MOD n]`, `interval_cases` for bounded variables.
- **Real analysis**: `Filter.Tendsto f Filter.atTop (nhds L)` for limits (`open Filter Topology` lets you write `Tendsto f atTop (𝓝 L)`); `Metric.tendsto_atTop` turns it into ε-N form; `fun_prop` for continuity; `deriv`, `HasDerivAt`.
- **Sets**: `ext x`, `simp [Set.mem_union, Set.mem_inter_iff]`, `Set.Subset.trans`, `intro x hx`.
- **Finite sums**: `Finset.sum_range_succ`, `Finset.sum_le_sum`, `Finset.sum_comm`, `Finset.card`.
- **Probability / measure theory**: very heavy for a phone; `measurability`, `filter_upwards [h1, h2] with x hx1 hx2` for almost-everywhere facts. Expect many type-class errors; work in tiny steps.

Typing symbols in the web editor: type a backslash abbreviation and a space, e.g. `\to` →, `\forall` ∀, `\exists` ∃, `\R` ℝ, `\N` ℕ, `\le` ≤, `\ne` ≠, `\and` ∧, `\or` ∨, `\not` ¬, `\mapsto` ↦, `\<` ⟨, `\>` ⟩, `\sum` ∑, `\in` ∈, `\subseteq` ⊆, `\l` ←, `\.` · , `\|-` ⊢. ASCII also works for many: `->`, `<=`, `fun x => ...`.
