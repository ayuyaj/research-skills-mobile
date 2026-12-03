# Compiler errors and repair

Lean reports an error where elaboration (type checking) gave up, which is often a few lines *after* the real mistake. Read 5-10 lines above the reported line, especially the most recent `have`, `let`, `obtain` or rewrite.

## Quick table

| Message (start) | Usual cause | Fix |
|---|---|---|
| `type mismatch ... has type ℕ but is expected to have type ℝ` | missing cast | write `(n : ℝ)` (or `↑n`); use `push_cast`, `Nat.cast_add`, `exact_mod_cast`, `norm_cast` to move casts |
| `type mismatch` (close but not equal) | term is almost right | `convert h using 1` (or 2, 3), `refine` with `?_`, a `have` with the exact type, `rw` to align, swap components `⟨h.2, h.1⟩` |
| `unknown identifier 'foo'` | wrong lemma name (renamed, never existed), namespace not opened, or a local variable removed by `subst`/`rintro ... rfl` | search (`exact?`, `#check`, search sites); `open Filter Topology` or full name `Filter.Tendsto`; re-check the goal state for the variable |
| `unknown constant` / `unknown identifier` for a tactic (`ring`, `linarith`) | tactic not imported | `import Mathlib` at the top |
| `failed to synthesize` (an instance such as `Fintype α`, `DecidableEq α`, `IsProbabilityMeasure μ`, `Fact (1 < p)`) | Lean cannot find a type-class instance | add it as a hypothesis in brackets `[Fintype α]`; supply it with evidence `have : Fact (1 < p) := ⟨hp⟩`; `classical` at the start of the proof for decidability |
| `typeclass instance problem is stuck` | an argument is still unknown (`?m`) | give the types: `(x : ℝ)`, `(f := f)`, `(μ := μ)` |
| `unsolved goals` | proof ends with goals left | read the goals listed; add the missing step; try the automation cascade |
| `no goals to be solved` | an earlier tactic already finished | delete the extra tactic(s) |
| `linarith failed` | a nonlinear fact or a needed hypothesis is missing | give it facts: `linarith [sq_nonneg (a - b), h1]`; or `nlinarith`; or `positivity` first |
| `omega could not prove the goal` | non-linear terms, real numbers, or casts | omega works on ℕ/ℤ linear arithmetic only; for `Fin` and casts try a direct lemma |
| `simp made no progress` | nothing to rewrite | different lemmas (`simp?` elsewhere, `rw`), `unfold f` or `simp only [f]`, or `ext x` first |
| `motive is not type correct` (from `rw`) | rewriting inside a dependent term | `simp only [h]`, `subst`, or `conv` / restructure |
| `did not find instance of the pattern` (from `rw`) | the left side does not appear literally | check the goal: casts, parentheses, `a * b` vs `b * a`; use `rw [mul_comm]` or `simp only`, `conv_lhs => rw [h]` |
| `unexpected token ...; expected command` inside a proof | a `/-! ... -/` comment or bad indentation ended the proof | use `--` comments; indent proof lines consistently (2 spaces) |
| `unexpected token 'omit'` at a docstring | `omit [...] in` placed after the docstring | order: `omit ... in`, then the docstring, then the theorem |
| `invalid 'import' command` | something placed before `import` lines | imports must come first |
| `numerals are data in Lean, but the expected type is a proposition` | a number given where a proof was expected | pass a proof (e.g. `tendsto_const_nhds`), check the argument order with `#check @lemma` |
| `fail to show termination` | recursion Lean cannot see decreasing | `termination_by n` (a decreasing measure), with `decreasing_by` proof if needed |
| `(deterministic) timeout` / `maximum heartbeats` | `simp` or instance search too big | `simp only [...]` instead of `simp [*]`; split the proof into `have` steps; supply instances; as a last resort `set_option maxHeartbeats 400000 in` before the theorem |
| `maximum recursion depth has been reached` | deep elaboration or a big `decide` | restructure, `norm_num` instead of `decide`, or `set_option maxRecDepth 2000 in` |
| `declaration uses 'sorry'` (warning) | a sorry remains | not an error, but the proof is not finished |
| `application type mismatch` | an argument of the wrong type, or arguments in the wrong order | `#check @lemma` to see the argument list; name arguments `(h := h)` |
| `binder ... doesn't match` / `simp` fails though terms look equal | different bound-variable names or unreduced lambdas | `set F := fun ω ↦ ... with hF`, work with `F`, then `simpa [hF]` |
| `invalid field 'foo'` | dot notation on the wrong type (`h.foo` where `h` is not the type you think) | `#check h`; use the full name `Lemma.foo h` |
| `Type u` vs `Type` universe mismatch at an argument | a definition annotated `: Type` (universe 0) | write `Type _` or `Type u` |

## Detailed patterns

**Casts (ℕ → ℤ → ℚ → ℝ).** Most "obvious" goals that fail involve casts. Make the type explicit on the first number, `((n : ℝ) + 1)`. Move casts with `push_cast` (pushes `↑` inward), close with `exact_mod_cast h` or `norm_cast`. Natural subtraction truncates: `(a - b : ℕ)` is 0 if `b > a`; cast to ℤ before subtracting or carry `h : b ≤ a` and use `Nat.cast_sub h`.

**Variable shadowing.** `fun a ↦ ...` inside a proof that already has `a` refers to the inner `a`; rename to `fun x ↦ ...`.

**Dot notation confusion.** If the error says "expected Filter, got Measure" (two unrelated types), you probably used `h.Something.lemma`; call the lemma with its full name instead: `Something.lemma h`.

**Instances.** In a proof, plain `have : Inst := ⟨proof⟩` registers an instance; `haveI` is not needed for proofs. `have : C := inferInstance` only helps when Lean can already find `C`. Add class assumptions to the statement (`[Fintype α]`) rather than constructing them inside. For sub-σ-algebras or several instances of the same class on one type, Lean can pick the wrong one ("synthesized: m, inferred: inst"): pass instances explicitly, name the ambient one first, and keep steps small.

**Debugging a stuck proof.** Put the cursor after each tactic and read the goal; `#check` every term involved; cut the problem into a minimal `example` with only the needed hypotheses; check whether the goal is even true with concrete values.

## Repair routine (one error at a time)

1. Copy the first error (later errors are often consequences of it).
2. Classify it with the table.
3. For an unsolved or failing goal, first try the cascade: `rfl`, `simp`, `ring`, `linarith`, `nlinarith`, `omega`, `exact?`, `apply?`, `grind`, `aesop`.
4. Otherwise apply the strategy for the error type:
   - **type mismatch**: `convert _ using N`; explicit type annotation; `refine` with `?_`; `rw` to align; an intermediate `have` with the right type.
   - **unsolved goals**: by goal shape (equality → `rfl`/`ring`/`linarith`; ∀ → `intro`; ∃ → `use`; → → `intro`); search mathlib; break down with `constructor`, `cases`, `induction`.
   - **unknown identifier**: describe the wanted fact in plain words and search (search sites, `exact?`); check ASCII vs Unicode spellings and the current mathlib name; open the namespace; check for a typo.
   - **failed to synthesize**: supply the instance with real evidence, add it to the statement, or make an existing one visible with `open scoped ...`.
   - **sorry present**: search mathlib; cascade; combine two or three lemmas; split into sub-goals.
   - **timeout / recursion**: narrow `simp`; clear unused hypotheses (`clear h`); provide instances; split the proof.
5. Change as little as possible; the student re-runs.
6. Stop rule: the same error three times, or no progress after two attempts on the same error, means change strategy (new search, restructure, helper lemma) or check whether the statement is false (try small concrete values; see the disprove reference).

## Writing a good question for the Lean community

If stuck for long, the Lean Zulip chat (#new members, #mathlib4) answers questions with a **minimal working example**: `import Mathlib`, the smallest theorem showing the problem, the exact error, and what was tried. Claude can help the student write it.
