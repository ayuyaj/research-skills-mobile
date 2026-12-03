# Workflow 8: inter-coder reliability, and exports for qualitative software

---

## Workflow 8: Inter-coder reliability

### Step 1: Reliability sample
- At least 10–20% of the data.
- Stratified by code frequency, so rare codes are included.
- If there are fewer than 100 segments, both coders code everything.

### Step 2: Train the second coder
Provide:
- the codebook with definitions, inclusion and exclusion criteria and examples (Workflow 0);
- 5–10 practice segments with the correct codes and explanations;
- a calibration session: code 10 segments together and discuss disagreements.

### Step 3: Independent double coding
Both coders code the reliability sample separately, with no discussion while coding. The student pastes both coders' codes as a table: Segment ID | Coder 1 | Coder 2 (| Coder 3 …).

### Step 4: Calculate agreement

If a code or analysis tool is available, use it for the arithmetic and show the main intermediate numbers. Otherwise work through the steps below and show the working.

**Percent agreement**
po = (number of segments where the coders gave the same code) ÷ (number of segments).

**Cohen's kappa** (2 coders, categories without order)
1. Count, for each code *k*, how many segments coder 1 gave it (n1k) and coder 2 gave it (n2k). N = number of segments.
2. Expected chance agreement: pe = Σ_k (n1k/N) × (n2k/N).
3. κ = (po − pe) / (1 − pe).

Worked example (10 segments, codes A and B):

| Segment | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---------|---|---|---|---|---|---|---|---|---|----|
| Coder 1 | A | A | A | A | A | A | B | B | B | B |
| Coder 2 | A | A | A | A | A | B | B | B | B | A |

- Agreements: segments 1–5 and 7–9 → 8, so po = 8/10 = 0.80.
- Coder 1: A = 6, B = 4. Coder 2: A = 6, B = 4.
- pe = (6/10)(6/10) + (4/10)(4/10) = 0.36 + 0.16 = 0.52.
- κ = (0.80 − 0.52) / (1 − 0.52) = 0.28 / 0.48 = 0.58 (moderate).

**Weighted kappa** (2 coders, ordered categories such as low/medium/high) gives partial credit for near-misses (squared weights are common). Compute it with a code tool or in Google Colab; by hand it is long.

**Scott's pi** is like kappa but uses the coders' pooled proportions for pe: pe = Σ_k ((n1k + n2k) / 2N)².

**Krippendorff's alpha, nominal** (any number of coders, missing codes allowed; preferred for more than 2 coders)
1. Use only segments coded by at least 2 coders. For a segment with m_u codes, every ordered pair of codes from **different** coders adds 1/(m_u − 1) to the cell o(c, k) of a coincidence matrix (c = first code, k = second).
2. n_c = the row total for code c; n = Σ_c n_c (the number of pairable codes).
3. α = 1 − (n − 1) × Σ_{c≠k} o(c, k) ÷ Σ_{c≠k} n_c × n_k.

Same worked example: each segment has m_u = 2, so each contributes 1 to (code1, code2) and 1 to (code2, code1).
- o(A, A) = 2 × 5 = 10; o(B, B) = 2 × 3 = 6; o(A, B) = 2; o(B, A) = 2.
- n_A = 10 + 2 = 12; n_B = 2 + 6 = 8; n = 20.
- Σ_{c≠k} o = 4; Σ_{c≠k} n_c n_k = 12×8 + 8×12 = 192.
- α = 1 − 19 × 4 / 192 = 1 − 0.396 = 0.60.

Ordinal, interval and ratio versions of alpha use other distance weights; compute them with a code tool or in Colab.

**Fleiss' kappa** (more than 2 coders, categories) and **Gwet's AC1** (robust when one code is very common or very rare, which can make kappa misleadingly low): compute with a code tool, a spreadsheet template or a Colab notebook. Claude can write the Colab code on request.

**Metric selection guide**

| Situation | Statistic |
|-----------|-----------|
| 2 coders, categories | Cohen's kappa |
| More than 2 coders, categories | Fleiss' kappa |
| Any number of coders, any level, missing data | Krippendorff's alpha |
| Very uneven code frequencies | Gwet's AC1 |
| LLM vs. human (2 coders) | Cohen's kappa + per-code F1 |

**Benchmarks**

| Value | Agreement |
|-------|-----------|
| above 0.80 | Excellent |
| 0.60–0.79 | Substantial |
| 0.40–0.59 | Moderate |
| 0.21–0.39 | Fair |
| below 0.20 | Poor |

- Krippendorff's alpha: α ≥ 0.667 acceptable for tentative conclusions; α ≥ 0.800 reliable.
- Fleiss' kappa: κ ≥ 0.61 substantial; κ ≥ 0.81 almost perfect.
- Minimum for a finished study: kappa above 0.60; above 0.80 preferred.

**Per-code reliability (one-vs-all)**
For each code *c*, recode both coders' columns as "c" or "not c" and compute kappa on that two-category table. List codes from highest to lowest kappa to see which ones need clearer definitions.

**Confusion matrix**
A table with coder 1's codes as rows and coder 2's codes as columns; each cell counts segments. The diagonal is agreement; the largest off-diagonal cell is the most confused pair of codes.

**Per-code precision, recall and F1** (for LLM vs. human, with the human as reference)
- precision = segments where both gave *c* ÷ segments where the LLM gave *c*;
- recall = segments where both gave *c* ÷ segments where the human gave *c*;
- F1 = 2 × precision × recall ÷ (precision + recall).

### Step 5: Resolving disagreements
1. **Consensus coding:** the coders discuss each disagreement and agree a final code.
2. **Third coder:** an independent third coder breaks ties.
3. **Negotiated agreement:** each coder explains their reasoning; the code goes to the stronger argument.
4. **Majority rule** (3 or more coders): the most common code wins.
Record: the number of disagreements, how each was resolved, and whether the codebook changed as a result.

### Step 6: Reliability report

```
INTER-CODER RELIABILITY REPORT
===============================
Date: [YYYY-MM-DD]
Corpus: [description]
Reliability sample: [N segments, X% of corpus]
Coders: [N coders, training description]

OVERALL METRICS:
- Percent agreement: [X.X%]
- Cohen's kappa: [X.XX]
- Krippendorff's alpha: [X.XX]
- Assessment: [Excellent / Substantial / Moderate / Fair / Poor]

CODE-LEVEL BREAKDOWN:
| Code | Kappa | N segments | Assessment |
|------|-------|-----------|------------|
| ... | ... | ... | ... |

DISAGREEMENT ANALYSIS:
- Total disagreements: [N] ([X%])
- Most confused code pair: [code A] ↔ [code B] ([N] times)
- Resolution method: [consensus / third coder / negotiated]
- Codebook revisions: [list changes made]

CONCLUSION:
[Acceptable / Needs revision — specific codes requiring attention]
```

---

## Exports for qualitative analysis software (CAQDAS)

CAQDAS means computer-assisted qualitative data analysis software. These programs run on a computer, not on the phone; the student copies the table below into a spreadsheet (Google Sheets works in a phone browser), saves it as CSV or Excel, and imports it later. If the app can create files, Claude can offer the CSV as a download.

**Codebook CSV**
```
code_id,code_name,parent_code,level,definition,inclusion_criteria,exclusion_criteria,example
```

**Universal coded-data CSV**
```
document_id,segment_id,text,code,coder,date,memo
```
Put any text containing commas inside double quotes.

| Program | Columns to prepare | Where to import |
|---------|--------------------|-----------------|
| NVivo | Source, Content, Code, Coder | File > Import > Dataset; map the columns to Source, Content and Node |
| ATLAS.ti | Document, Quotation, Code, Comment (as Excel) | Documents > Import Survey Data |
| Dedoose | Descriptor table + excerpt table (as Excel) | Data > Import Descriptors wizard |
| MAXQDA | Structured Excel with document groups and the code system | Import > Structured Survey Data |

Menu names vary between program versions; the student should check the program's help pages if a menu is not where expected.

An NVivo-style codebook can also be expressed as nested XML, for example:
```xml
<CodeBook>
  <Codes>
    <Code name="IDENTITY" color="#FF6B6B">
      <Description>...</Description>
      <Code name="racial-identity">
        <Description>...</Description>
      </Code>
    </Code>
  </Codes>
</CodeBook>
```
