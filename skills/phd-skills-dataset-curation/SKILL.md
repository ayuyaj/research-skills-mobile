---
name: phd-skills-dataset-curation
description: Analyses a dataset for bias, imbalance, fairness and quality before a model is trained on it - class distribution, label co-occurrence, metadata coverage, fairness metrics, leak-free stratified and grouped train/validation/test splits, annotation quality, expansion priorities and an ethics checklist. Use when the student mentions dataset bias, class imbalance, data distribution, stratified sampling, train/test splits, fairness analysis, label quality, collecting more data, or an ethical review of a dataset.
license: MIT
---

# Dataset Curation: Bias, Splits and Quality

Helps a student check a dataset before training a model on it: what is in it, where it is unbalanced or biased, how to split it without leaking information, how good the labels are, what to collect next, and whether it is ethical to use.

## What to give me

- A description of the dataset: what one example is (an image, a text, a row), what the labels are, and where the data came from.
- The data itself or a summary: paste a table of label counts, upload a CSV (a spreadsheet saved as plain text), or paste a sample of rows. For large datasets, counts per label and per source are enough to start.
- Metadata if available: source (which website, person, school, session), date, and any attributes such as gender, age or region, if relevant and collected with consent.
- What the model is for, and who could be affected by its predictions.

Ask for one thing at a time, starting with what one example and its label look like.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which biases matter, which split, what to collect). If a code or analysis tool is available in this chat, use it on the uploaded data; otherwise work from the counts step by step and show the working, or write a short Python script the student can run in Google Colab (free, works in a phone browser) and paste the results back. Never invent counts or statistics.

### Step 1: Distribution analysis

Before any curation action, understand the current state.

**Per-class distribution**
- Count examples per class, label or tag.
- Imbalance ratio = largest class count ÷ smallest class count.
- Flag severely underrepresented classes: fewer than 5% of the largest class.
- Show a bar chart of class counts sorted from largest to smallest (as a Mermaid chart, a text bar chart, or chart code for Colab).

**Co-occurrence analysis** (for data where one example can have several labels)
- Build a co-occurrence table: how often each pair of labels appears together.
- Look for spurious correlations: labels that almost always appear together for reasons unrelated to the task (for example "violence" nearly always appearing with "male"). A model may learn the shortcut instead of the real concept.
- Check for label leakage between splits (the same item or a near copy in both training and test data).

**Metadata distribution**
- Source diversity: how many sources (websites, people, films, documents) contribute, and does one dominate?
- Time coverage: are all relevant time periods represented?
- Content diversity: genre, style, domain coverage.

### Step 2: Bias assessment

For each imbalance or correlation found, answer three questions:
1. **Does it reflect the real world?** Some imbalances are genuine (rare diseases are rare).
2. **Is it harmful?** Would a model trained on this data make unfair predictions for some group?
3. **Is it fixable?** By collecting more data, resampling (drawing some examples more or less often) or reweighting (making some examples count more in training)?

**Fairness dimensions.** Where relevant, check representation by gender, race or ethnicity, age, and geography or culture. Only use such attributes if they were collected lawfully and with consent; do not guess them from names or photos.

**Bias metrics** (explain each with the student's numbers):
- **Demographic parity**: the model gives positive predictions at equal rates across groups.
- **Equalized odds**: equal true positive rate (share of real positives the model catches) and equal false positive rate (share of real negatives wrongly flagged) across groups.
- **Representation ratio**: a group's share in the data ÷ its share in the population the model will serve.

The first two need model predictions; before training, plan how they will be measured.

### Step 3: Stratified and grouped splitting

When creating train / validation / test splits:

1. **Grouping (prevents source leakage)**: keep all examples from the same source, person, session or document in one split when the goal is to generalise to new, unseen sources. Otherwise the model can "recognise" a source instead of learning the task.
2. **Stratification**: keep the label distribution similar across splits. Use stratified group splitting when grouping; use plain label or source stratification only when splitting within shared sources.
3. **Validation of the split**:
   - Label balance across splits, for example with a chi-squared test (a test of whether the label proportions differ more than chance would explain), and rare-class coverage in every split where group sizes allow.
   - Zero group or source overlap (when grouped), and no exact or near-duplicate examples across splits.

Split ratios by dataset size:

| Size | Suggested split |
|---|---|
| Large (more than 50,000) | 80/10/10 or 90/5/5 |
| Medium (5,000–50,000) | 70/15/15 or 80/10/10 |
| Small (under 5,000) | k-fold cross-validation preferred (train k times, each time holding out a different 1/k of the data) |

Offer ready-to-run split code for Colab (for example with scikit-learn's `StratifiedGroupKFold`), and the checks to run after splitting.

### Step 4: Quality assessment

For labelled datasets, assess annotation quality:
- **Inter-annotator agreement**: how often different labellers agree beyond chance. Cohen's kappa (two labellers), Fleiss' kappa (more than two) or Krippendorff's alpha (any number, handles missing labels).
- **Label noise estimate**: pick a random sample of N labels and check them by hand; report the share that were wrong.
- **Edge cases**: find ambiguous examples labellers might disagree on, and write a rule for them.
- **Consistency checks**: simple automatic rules for valid labels (no impossible label combinations, no empty labels).

### Step 5: Expansion recommendations

If the dataset needs more data:
1. **Priority classes**: which classes would benefit most from more examples.
2. **Source suggestions**: where to find more data for underrepresented classes. If web search is available, use it to find real, openly licensed datasets and give their links; otherwise suggest kinds of sources and mark them for the student to check. Never invent dataset names or links.
3. **Collection strategy**: active learning (label the examples the model is least sure about first), targeted collection, or synthetic augmentation (creating modified copies, such as flipped images).
4. **Cost estimate**: time and resources for each approach.

### Step 6: Ethical review checklist

Before using or publishing any dataset, go through each item with the student and record a note:

- [ ] **Content sensitivity**: does the data contain sensitive or upsetting material?
- [ ] **Consent**: was it collected with appropriate consent? (For data about classmates or other minors, school and parental permission usually matter.)
- [ ] **Privacy**: can individuals be identified? Is anonymisation needed?
- [ ] **Licensing**: are the sources used within their license terms?
- [ ] **Potential harms**: could the dataset or model be misused?
- [ ] **Documentation**: is there a datasheet or data card (a short document describing what the data is, how it was collected and its limits)?

## Output

1. **Distribution report**: per-class counts, imbalance ratio, co-occurrence table, metadata coverage.
2. **Bias findings**: each bias with its severity (high / medium / low) and whether it can be fixed.
3. **Split recommendation**: strategy (grouped, stratified, k-fold), ratios, and the validation results or the checks still to run.
4. **Expansion plan**: prioritised suggestions for closing the gaps.
5. **Ethics checklist**: each item ticked or flagged, with a note.

Mark clearly which numbers were computed from the student's data and which checks are still to be run.
