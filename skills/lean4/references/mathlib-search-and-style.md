# Mathlib search, style, review and golfing

## Search before proving

Workflow: say what is needed mathematically → pick keywords and the rough type → search several ways → confirm with `#check` → use it. If nothing turns up, rephrase, look for a more general version or building blocks, and only then prove it yourself.

### Ways to search (all usable from a phone)

| You know... | Use |
|---|---|
| the goal is in front of you | `exact?` (closes it), `apply?` (reduces it), `rw?` (a rewrite) |
| roughly the name | `#check name` and guesses built from naming conventions |
| the idea in words | LeanSearch or Moogle (plain-English search sites) |
| the shape of the statement | Loogle (type-pattern search site) |
| the area | the mathlib documentation site, browsing the relevant file |

**Loogle patterns** search by structure, not text. `?a`, `?b` match anything; `_` is a wildcard; `|-` marks the conclusion. Examples: `(?a -> ?b) -> List ?a -> List ?b` finds `List.map`; `Measurable ?f -> Measurable ?g -> Measurable (?g ∘ ?f)` finds `Measurable.comp`; `Real.sqrt ?x * Real.sqrt ?x` finds the square-root lemmas. A bare name like `Measure.map` is not a pattern; use LeanSearch or `#check` for names.

### Guessing names from conventions

- Implications: `conclusion_of_hypothesis` (`le_of_lt`, `continuous_of_isOpen_preimage`).
- Equivalences: `property_iff_characterization` (`injective_iff_leftInverse` style).
- Operations: `operation_property` (`add_comm`, `mul_assoc`, `integral_add`, `measure_union_le`).
- Dot names: `Structure.property` (`Continuous.add`, `Measurable.comp`, `Nat.Prime.two_le`), so `h.add h'` works when `h : Continuous f`.
- `le`/`lt` for ≤/< (`ge`/`gt` only when arguments are swapped); `pos` for `0 <`, `nonneg` for `0 ≤`, `ne_zero` for `≠ 0`.
- `_left`/`_right` variants, `'` for a close variant (`add_le_add_left`, `mul_le_mul'`).
- Case: theorems `snake_case`; types and structures `UpperCamelCase`; functions and definitions `lowerCamelCase`; an acronym inside a snake_case name becomes lowercase (`iid`).

### Before giving up

1. Try other phrasings ("sum integral" vs "integral sum").
2. Check for a more general lemma (any ordered field, any group, `ContinuousOn` vs `Continuous`).
3. Look for building blocks to combine.
4. If it is truly missing: a small helper lemma with a descriptive name, proved separately.

### Confirming a lemma

```lean
#check Nat.succ_le_of_lt        -- shows the statement
#check @Nat.succ_le_of_lt       -- shows every argument, implicit ones too
example (a b : ℕ) (h : a < b) : a + 1 ≤ b := Nat.succ_le_of_lt h   -- test before use
```

## Style (mathlib conventions)

- Lines at most 100 characters; break long statements after the parameters and indent continuation lines by 4 spaces.
- `by` at the end of the statement line, never alone on the next line; proof lines indented 2 spaces.
- `·` (typed `\.`) to focus each subgoal after `constructor`, `rcases`, `induction`.
- Prefer a term proof for one-liners: `theorem foo : P := h.trans h'` rather than `by exact ...`.
- `fun x ↦ ...` for lambdas; `=>` only in `match` and `induction ... with` arms.
- `show P by tac` for a tactic proof of a restated goal; `show P from term` only with a term.
- Avoid `;` chains; `<;>` only when the same tactic closes literally identical goals (`constructor <;> simp`).
- Implicit `{x}` for arguments inferable from others, explicit `(x)` for main data and named hypotheses; class assumptions in `[...]`.
- `--` comments inside proofs; docstrings `/-- ... -/` on each important declaration; module docstring `/-! # Title ... -/` after the imports.
- File names `UpperCamelCase.lean`.
- No references to development history ("in an earlier draft ...") and no talk of axioms once they are proved.

**Mathlib-contribution header** (only for files submitted to mathlib; not needed in the web editor): copyright block, then `module`, then `public import` lines and plain `import` lines in separate alphabetized groups, then the module docstring, then `public section`. Generated import files and linters are run on a computer with Lean installed.

## Review buckets (what mathlib reviewers ask for)

1. Surface style (the list above).
2. Naming and namespaces (conventions above; put lemmas in the namespace of their main object).
3. Documentation (docstrings, module docstring with main results).
4. File placement and import hygiene (minimal imports, right folder).
5. API and generalization (weakest assumptions, no duplicate of an existing lemma, no vacuous statements).
6. Attributes and `simp` (tag only lemmas whose right side is simpler; no loops).
7. Instances (no instance loops, no diamonds).
8. Generated files and module-system chores.
9. Metadata and process (PR description, authorship).

For a student project, buckets 1-3 and 5 matter most.

## Golfing: making a working proof cleaner

First make it compile, then make it clean. Every change is re-run.

**Always safe (directness):**

| Before | After |
|---|---|
| `by exact t` | `t` |
| `by rfl` | `rfl` |
| `fun x ↦ f x` | `f` |
| `apply f` then `exact h` | `exact f h` |
| `constructor`, `exact a`, `exact b` | `exact ⟨a, b⟩` |
| `simpa using h` with no simplification | `exact h` |
| `Eq.symm h`, `le_refl a` | `h.symm`, `le_rfl` |
| non-final `simp` | `simp only [...]` from `simp?` |

Terminal `simp` → `simp only`: ask first (some projects prefer the robust terminal `simp`).

**Test first (structural):** inline a `have` used once when its term is short (under ~40 characters); turn `intro x` + `exact ...` into `fun x ↦ ...`; replace a manual chain by one mathlib lemma.

**Only when clearly better:** `rw [h]` + `exact h'` → `rwa [h]`; short `calc` → `.trans` chain; `<;>` for identical goals.

**Do not:** inline a `let`/`have` used 3 or more times (the proof grows); introduce `;` to save lines; remove helpful names; build nested lambdas more than two deep; golf a proof still under development. Stop when most attempts fail or savings are a couple of tokens.

Known traps: an `ext x` before `simp` may be needed (removing it can break the proof); `omega` struggles with `Fin` coercions, so keep a direct lemma there.

Ordering among working candidates: (1) more direct proof shape, (2) less search for Lean to do, (3) faster and more predictable, (4) shorter.

## Refactoring (beyond golf)

- Replace hand-made arguments by mathlib lemmas (search for the step's statement).
- Extract a repeated or long sub-argument into a helper lemma with the most general hypotheses it needs; give it a descriptive name.
- Transfer facts between equal-on-a-set functions with congruence lemmas (`Set.EqOn`, `Filter.EventuallyEq`) instead of re-proving.
- Use `ext` lemmas to prove equality of structures pointwise.
- If a definition makes every proof painful, consider restating it (with the student's agreement, since that changes the theorem).
