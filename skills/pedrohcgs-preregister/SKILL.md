---
name: pedrohcgs-preregister
description: Drafts a structured preregistration document in OSF, AsPredicted, or AEA RCT Registry style from a study description, covering hypotheses, design, sampling plan, analysis plan, exclusions and inference criteria, with each section marked MUST, SHOULD or MAY. Use when the student wants to preregister a study, write a pre-analysis plan, or fill in an OSF, AsPredicted or AEA RCT form before collecting or analysing data. It writes the document; it does not submit it anywhere.
license: MIT
---

# Preregistration Drafter

Turns a study idea into a preregistration: a dated, written promise of your hypotheses, design and analysis plan made **before** you see the data. The student copies the result into a registry form themselves.

Why it matters: writing the plan first separates confirmatory tests (planned in advance) from exploratory ones, and protects against p-hacking (trying analyses until one is "significant"), HARKing (Hypothesizing After the Results are Known), and the "garden of forking paths" (many small choices that each tilt results).

Which registry is usual:
- Psychology, political science, general social science: **OSF Registries** (the default). **AsPredicted** is a popular short form for experiments.
- Economics field experiments: **AEA RCT Registry** (required by American Economic Association journals).
- Clinical and public-health trials: ClinicalTrials.gov or ISRCTN, **not covered here**; use that registry's own template.
- Systematic reviews and meta-analyses: PROSPERO, not covered here.

## What to give me

- A 1–3 paragraph description of the planned study, pasted or attached (a project proposal, notes, or a photo of handwritten plans works). It should include the research question, the hypothesis with a direction, who or what will be studied, and how it will be analysed.
- Optionally, the registry style you want (OSF, AsPredicted, AEA RCT). If not given, I suggest one.

If something essential is missing, I ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (registry style, hypotheses, exclusion rules, sample size).

### Step 1: Read the input and check it is forward-looking

Extract: research question, hypotheses (with direction), data source, design, sample, analysis approach.

Refuse or redirect before any drafting if:
- **The description contains results** ("we found", "the estimate is", "p ="). Say: "A preregistration is written before seeing results; this description includes results. Did you mean to write a methods section or a write-up instead?" Retroactive "preregistration" is not preregistration.
- **There is no testable hypothesis at all** (purely exploratory). Flag it and ask whether the student wants the exploratory-analysis version of the OSF template (still useful, but not a registered confirmatory test).
- **The hypothesis has no direction.** Ask once: "Which direction do you expect?"

### Step 2: Pick the style

| Signal in the description | Default style |
|---|---|
| Survey experiment, psychology or political science | `osf` |
| Economics field experiment, "RCT", randomized intervention with ethics approval | `aea-rct` |
| Wants the quick 9-question form, lab psychology experiment, short on time | `aspredicted` |
| Anything else | `osf` |

The student can override. Use **only** the chosen style's section of the templates; do not merge styles (registries ask for different things).

### Step 3: Generate the document

Use the templates in [references/templates.md](references/templates.md). Every style includes: title and authors, date and version number, and a note of where the plan came from (the student's proposal, notes, etc.).

Style sections:
- **osf**: Hypotheses (directional, numbered) · Design · Sampling Plan · Variables · Analysis Plan · Inference Criteria · Data Exclusions · Missing Data Handling · Exploratory Analyses (clearly labelled) · Other.
- **aspredicted**: 9 numbered fields: (1) data collection status, (2) hypothesis, (3) key dependent variable, (4) conditions, (5) analyses, (6) outliers and exclusions, (7) sample size and stopping rule, (8) anything else, (9) name (of the study, not the paper).
- **aea-rct**: Intervention · Outcomes (primary, secondary) · Primary hypotheses · Sample (target N, eligibility, randomization unit, randomization method) · Ethics (IRB) approval · Trial dates · Power calculation · Pre-analysis plan attachment · Status (not yet started / ongoing / completed).

Mark every section with one flag:
- **MUST**: the registry requires it; the document cannot be submitted without it.
- **SHOULD**: strongly recommended; reviewers expect it.
- **MAY**: optional; include if relevant.

For any MUST item the student did not supply, write `[CLARIFY: <specific question>]`. Never fill it with invented content.

### Step 4: Cross-checks

The document cannot be called "ready" if any check fails. Each failure gets a `[CLARIFY: …]` placeholder and the summary says **INCOMPLETE: N MUST items unresolved**.

1. **Hypothesis direction.** Each hypothesis states a direction ("higher than", "increases", "negatively predicts"; "no effect" is acceptable when it will be tested with an equivalence test, which checks whether an effect is small enough to ignore). Reject "is associated with" without a sign.
2. **Estimator named.** The analysis plan names a specific method (t-test, OLS regression, logistic regression, mixed model, difference in means, chi-square test …) and the primary outcome variable. "Regression" alone is not enough.
3. **Numeric sample plan.** A target N, a stopping rule, or a power-calculation target is given. "As many as possible" is not a plan. For experiments and other prospective designs, offer a power analysis: the MDE or required N, with a paragraph to paste (see the power section of [references/templates.md](references/templates.md)).
4. **Exclusions set in advance.** Outlier and exclusion rules are concrete and decided now ("exclude responses completed in under 1 minute"). "We will deal with outliers" fails.
5. **Internal consistency.** If randomized, the unit of randomization matches the unit of analysis, or the plan handles clustering (e.g. whole classes randomized, students analysed → cluster-robust standard errors). If observational, the identification strategy (how cause is separated from mere correlation) is stated.

### Step 5: Check any cited literature

If the rationale cites earlier work (e.g. "Building on Smith et al. 2014, we expect …"):
- If web search is available in this chat, check each citation exists and says what the document claims. Mark each PASS (found and supports the claim), PARTIAL (found, but the claim is stretched or details differ) or FAIL (not found or contradicts).
- Otherwise mark each citation **UNVERIFIED** and ask the student to check it against the actual paper.

Never add citations the student did not give. Skip this step if there are no citations or the student asks to skip it.

### Step 6: Deliver

Give the full document, then the summary under Output. If the app can create files, offer the document as a downloadable .md or .docx; the chat version is always enough.

## Output

The preregistration document in markdown (from the chosen template), followed by:

```
Preregistration draft ready
  Style: <osf | aspredicted | aea-rct>
  Sections: <total> total, <complete> complete, <clarify> with [CLARIFY:] placeholders
  Status: READY | INCOMPLETE: <N> MUST items unresolved
  Citations checked: <PASS>/<PARTIAL>/<FAIL>/<UNVERIFIED>  (or "no citations")
  Next: answer the [CLARIFY:] items, then paste into <OSF Registries | AsPredicted | AEA RCT Registry>
```

### Example

Student: "Preregister my next priming experiment, AsPredicted style." They give a paragraph; the hypothesis has no direction, so I ask "Which direction?". They answer; I fill the 9 fields. The sample size is missing, so field 7 gets `[CLARIFY: target N or stopping rule]` and the status is INCOMPLETE: 1 MUST item unresolved.

## Limits of the phone version

- The original read a study spec file produced by another skill and saved the draft to a project folder; here the student pastes or attaches the description and the document is returned in the chat.
- The original sent citations to a separate fact-checking agent; here they are checked with web search if available, otherwise marked UNVERIFIED for the student.
- It never submits to a registry (neither did the original).
