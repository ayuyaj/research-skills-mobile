# Workflows 6–7: LLM-assisted coding and mixed methods

---

## Workflow 6: LLM-assisted coding with human validation

This follows the Lin and Zhang (2025) risk framework and good practice for using large language models (LLMs) to label social science data. LLM coding **complements** human interpretation; it does not replace it. Here the LLM is Claude, coding segments pasted into the chat.

**Anonymisation check:** only anonymised data (Step 0 in SKILL.md) may be coded. If it has not been done, stop and do it first.

### Step 1: Task design
- **Task type:** classification (one label or several labels per segment), extraction, or rating.
- **Codebook:** from Workflow 0, or build one first.
- **Annotation guidelines:** detailed instructions with decision rules, edge cases and at least 5 worked examples from the data.
- **Model:** Claude in the Claude app. Note the model name shown in the app for the report. Temperature (randomness) cannot be set in the app, so consistency is checked by re-coding a sample (Step 6).

### Step 2: Prompt templates

Zero-shot:
```
You are a qualitative research coder. Apply the following codebook to the text segment below.

CODEBOOK:
{codebook_text}

SEGMENT:
{segment_text}

Respond in JSON format:
{"code": "<code_name>", "confidence": <0.0-1.0>, "reasoning": "<brief explanation>"}
```

Few-shot:
```
You are a qualitative research coder. Apply the following codebook to classify text segments.

CODEBOOK:
{codebook_text}

EXAMPLES:
Segment: "{example_1_text}"
Classification: {"code": "{example_1_code}", "confidence": 0.95, "reasoning": "{example_1_reasoning}"}

Segment: "{example_2_text}"
Classification: {"code": "{example_2_code}", "confidence": 0.80, "reasoning": "{example_2_reasoning}"}

Segment: "{example_3_text}"
Classification: {"code": "{example_3_code}", "confidence": 0.70, "reasoning": "{example_3_reasoning}"}

NOW CLASSIFY:
Segment: "{target_text}"
Classification:
```

Chain-of-thought:
```
You are a qualitative research coder. Classify the following text segment using the codebook.

CODEBOOK:
{codebook_text}

SEGMENT:
{segment_text}

Think step by step:
1. What is the main topic or action in this segment?
2. Which codebook categories could apply?
3. For each candidate code, check inclusion and exclusion criteria.
4. Select the best-fitting code(s).

Respond in JSON:
{"reasoning_steps": ["step1", "step2", ...], "code": "<code_name>", "confidence": <0.0-1.0>}
```

In the chat, Claude applies the chosen template to each pasted segment and returns a table: Segment ID | Code | Confidence | Reasoning. Unparseable or unclear cases are labelled `UNCLEAR` rather than forced into a code.

### Step 3: Pilot on a gold standard
1. The student (and ideally a second human coder) codes a **gold-standard** sample first, **without seeing Claude's codes**.
2. Claude codes the same segments.
3. Compare: Cohen's kappa (LLM vs. human), overall accuracy (share of matching codes), per-code agreement (precision, recall and F1 for each code; see `reliability-and-export.md`), and a disagreement table: Segment | Human code | LLM code | Confidence | Reasoning.
4. Revise the prompt or codebook and repeat until **kappa is above 0.70** with the human coders. Record every prompt version with its kappa.

### Step 4: Production coding and confidence
- Code the rest of the data in batches with the best prompt version.
- **Calibration table** (needs gold-standard segments): group segments by confidence band (0.0–0.1, 0.1–0.2, … 0.9–1.0) and compute the share coded correctly in each band. If high confidence doesn't mean higher accuracy, don't rely on confidence.
- Set a confidence threshold (start at 0.7, adjust from the calibration table). Segments below it go to human review.

### Step 5: Human validation protocol
Stratified validation sample:
- a random 10% of the data (at least 100 segments);
- all low-confidence segments;
- rare codes oversampled to at least 20 segments per code;
- in total 10–20% of the data, or 100 segments per code, whichever is larger.
With a small school dataset these numbers may exceed the data; then validate all of it.

Adjudication:
1. A human codes the validation sample blind to the LLM codes.
2. Compute agreement: kappa and per-code F1.
3. For disagreements, a third person reviews both codes and the reasoning.
4. The final code is the adjudicated decision.

### Step 6: Bias and quality audit
Check for known LLM coding biases:
- **Positional bias:** does the LLM favour codes listed earlier in the codebook? (Re-run a sample with the codebook order reversed.)
- **Verbosity bias:** does it give more codes to longer segments? (Compare codes per segment for short vs. long segments.)
- **Anchoring:** does the order of few-shot examples change the code distribution? (Re-run with examples shuffled.)
- **Majority-class bias:** does it over-assign the most frequent codes? (Compare distributions, below.)
- **Prompt sensitivity:** run 3 prompt variants (codebook order, example choice, instruction wording) on the same sample and compare.

**Distribution check (chi-square goodness of fit).** Compare the LLM's code counts with what the human code proportions would predict:
1. For each code *c*: observed O_c = number of segments the LLM gave code *c*; expected E_c = (human share of code *c*) × (total LLM-coded segments).
2. χ² = Σ (O_c − E_c)² / E_c, with degrees of freedom = number of codes − 1. Merge codes with E_c below 5 into an "other" group first; a code the humans never used cannot be tested this way and is reported separately.
3. Compare χ² with the 5% critical value: df 1: 3.84, 2: 5.99, 3: 7.81, 4: 9.49, 5: 11.07, 6: 12.59, 7: 14.07, 8: 15.51, 9: 16.92, 10: 18.31. If χ² is larger, warn that the LLM's code distribution differs from the human one.
Use a code tool if available; otherwise show each term of the sum.

### Step 7: Reporting template

```
LLM-ASSISTED CODING REPORT
===========================
Model: [model name shown in the Claude app], coded in chat; temperature not user-settable
Prompt version: [v3, final after 3 iterations]
Codebook: [N codes, M hierarchical levels]

GOLD STANDARD VALIDATION:
- Gold standard size: [N] segments, coded by [M] human coders
- LLM-human agreement: Cohen's kappa = [X.XX], overall accuracy = [X.X%]
- Per-code F1 scores: [table]

PRODUCTION CODING:
- Total segments coded: [N]
- Confidence threshold: [X.X]
- Segments above threshold (auto-accepted): [N] ([X%])
- Segments below threshold (human-reviewed): [N] ([X%])

HUMAN VALIDATION:
- Validation sample: [N] segments ([X%] of corpus)
- Sampling strategy: [random + low-confidence + rare-code oversampling]
- Validation agreement: kappa = [X.XX]
- Adjudication: [N] disagreements resolved by [method]

BIAS CHECKS:
- Positional bias: [detected / not detected]
- Distributional comparison: chi-square = [X.XX], df = [n], above/below 5% critical value
- Prompt sensitivity: [results of 3-variant test]

TRANSPARENCY:
- Human-coded: [X%] of final dataset
- LLM-coded (validated): [X%] of final dataset
- LLM-coded (unvalidated, high-confidence): [X%] of final dataset
- Human time saved: [estimate]
- All prompt versions archived in: [where the student keeps them]

LIMITATIONS:
- [LLM cannot capture embodied or contextual cues available to fieldworkers]
- [Possible systematic bias in ambiguous cases]
- [Reproducibility depends on model version and availability]
```

---

## Workflow 7: Mixed-methods integration

### 7a. Choose the design
- **Sequential explanatory** (QUANT → qual): numbers find patterns; interviews explain how they happen.
- **Sequential exploratory** (qual → QUANT): qualitative findings generate hypotheses; a survey or data analysis tests them.
- **Concurrent / convergent:** both collected at the same time; results compared for agreement or disagreement.
- **Embedded:** one method nested in the other (e.g. interviews inside an experiment).

### 7b. Choosing cases for qualitative follow-up
When qualitative work follows a regression (a model predicting an outcome from several variables):
- **Typical cases:** close to the regression line (small residuals, e.g. within 0.5 standard deviations): confirm the mechanism.
- **Deviant cases:** large residuals (more than 2 standard deviations): discover factors the model missed.
- **Extreme cases:** highest and lowest on the outcome: understand the ceiling and floor.
- **Diverse cases:** spread across the range of X and Y: maximise variation.

A residual is the actual value minus the value the model predicted. If the student pastes the regression output with residuals (or the data), Claude can pick the cases; if a code tool is available it can compute them; otherwise Claude can write a short Python cell for Google Colab that fits the model and lists typical and deviant cases.

### 7c. Joint display

| Quantitative finding | Qualitative theme | Convergence? | Interpretation |
|---|---|---|---|
| X positively predicts Y (β = 0.3) | Participants describe X as enabling Y | Convergent | Mechanism confirmed |
| No effect of Z on Y (β ≈ 0, p = 0.8) | Participants rarely mention Z | Convergent | Z is irrelevant |
| W negatively predicts Y (β = −0.2) | Participants describe W as beneficial | Divergent | Possible measurement issue or context dependence |

(The rows show the format; fill them only with the student's actual results.)

### 7d. From qualitative constructs to variables (qual first)
1. Extract constructs from the interviews or observations.
2. Map each construct to survey items or existing variables.
3. Record the translation:

| Qualitative construct | Source quotes (segment IDs) | Survey item / variable | Measurement notes |
|---|---|---|---|

### 7e. Turning codes into variables
- **Binary:** code present or absent in a document → 1 / 0.
- **Ordinal:** intensity of a code (none / low / medium / high) → 0 / 1 / 2 / 3.
- **Count:** number of times a code appears per document.
Produce a document-by-code table (one row per document, one column per code, 0 where absent).

### 7f. Typology
1. Develop types from the qualitative analysis (e.g. 3–4 ideal types from the themes).
2. Define each type by a set of quantitative indicators.
3. Assign cases to types by explicit rules (or cluster analysis or latent class analysis with software).
4. Test the typology with numbers (e.g. does type predict an outcome?).

### 7g. Reporting mixed-methods results
- Quantitative results first for sequential explanatory designs; qualitative first for sequential exploratory.
- Put the joint display in the Results.
- Discuss convergence and divergence explicitly in the Discussion.
- Word budget: about 40% to the dominant method, 40% to the secondary method, 20% to integration.

### 7h. Integration write-up (Creswell and Plano Clark)
- **Convergent:** present quantitative and qualitative findings separately, then merge them in a joint display.
- **Explanatory sequential:** quantitative results first, then the qualitative findings that explain mechanisms.
- **Exploratory sequential:** qualitative themes first, then the quantitative test of how far they generalise.
