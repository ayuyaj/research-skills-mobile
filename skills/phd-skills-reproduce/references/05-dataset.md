# Stage 5: Dataset

The dataset is the hardest part of most reproductions. Public datasets are usually fine; private datasets need a substitution decision that is documented honestly.

## Public dataset path

### 1. Try the Hugging Face Hub first

Many datasets are on the Hugging Face Hub, where loading is one line and handles caching and versions:

```python
from datasets import load_dataset
ds = load_dataset("<org>/<name>", split="train")
```

If web search is available, use it to look for the dataset on the Hub; otherwise ask the student to search huggingface.co/datasets in their browser and share the exact page. Never invent a dataset ID.

### 2. Otherwise, the official source

- The paper's data section usually gives the official download location.
- The repository README often has download instructions.
- Large files can be downloaded in Colab with `wget` or `curl`; check the Colab disk limit first.

### 3. Check the download

Ask the student to run and paste, for example:

```bash
!ls -la data/<dataset>/ | head
!du -sh data/<dataset>/*
!find data/<dataset>/train -type f -name "*.jpg" | wc -l
```

Does the sample count match the paper's reported training size? If not, the download is likely incomplete or a different version. Resolve it before stage 6.

### 4. Match the split conventions

Papers sometimes use non-standard splits:
- "train" may mean train + validation combined,
- "val" may be the held-out set the paper reports as "test",
- some papers split the official validation set further.

Write the convention down in `dataset.md`:

```markdown
# Dataset

**Source**: Hugging Face `<org>/<name>` v1.2.0 (commit <hash>)
**Train**: 1,281,167 samples (matches paper Table 1)
**Val**: 50,000 samples (the paper calls this the "test set")
**Splits used**:
- training: "train" split as-is
- evaluation: "validation" split, not subdivided
```

Fill it only with the student's real counts.

## Private dataset path (substitution)

If the paper used a private, gated or self-collected dataset:

### 1. Try for legitimate access first

- It may be gated on Hugging Face (a free agreement sometimes gives access).
- Email the corresponding author (this often works; Claude can draft a short, polite request).
- It may be available through a school or university license.

### 2. Substitute with care

If access is impossible, pick a structurally similar public dataset:
- **same task type** (classification → classification, not classification → detection),
- **same modality** (images at similar resolution, text of similar length),
- **similar scale** (not a 10-class, 1,000-image set for a 1,000-class, 1-million-image one),
- prefer datasets the paper itself cites in its related work, since the authors treat them as comparable.

### 3. Document the substitution

Substitution is a real scientific compromise and must be visible. Write `dataset_substitution.md`:

```markdown
# Dataset substitution

**Original dataset (paper)**: <name> (not publicly available)
**Substitute**: <public dataset and link>

**Justification**:
- Task: both are <task type>
- Modality: both are <modality>
- Scale: substitute has <X>k samples vs the paper's <Y>k (within an order of magnitude)
- Cited in the paper's related work as comparable: <yes/no>

**Bias caveats**:
- the substitute has <property> that the original did not
- its class distribution is <skewed/balanced> differently
- it may favour or disadvantage methods that <sensitivity>

**Expected impact on the reproduction**:
- absolute numbers will differ from the paper's
- relative comparisons within our reproduction (method A vs B) are still meaningful
- claims that depend on the original dataset's specific properties cannot be checked
```

`results.md` in stage 7 must refer to this file.

## Avoid duplicate copies

For large datasets, link to one shared copy (a symbolic link on a lab machine, or a single Google Drive folder) rather than copying it into every project.

## Success criteria

- The dataset can be read from `train.py` at the configured path.
- Sample counts checked against the paper (or the substitution documented).
- Splits written down in `dataset.md`.
- If substituted, `dataset_substitution.md` is honest about the compromise.
