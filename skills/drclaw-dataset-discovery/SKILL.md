---
name: drclaw-dataset-discovery
description: Finds machine-learning datasets for a research task across Hugging Face Hub, OpenML, GitHub and research papers, then merges duplicates and ranks them with a transparent 0–100 relevance score. Use when the student asks to find datasets for a task, what datasets exist for a topic, or where to get training data, and when they want details or a preview of one dataset.
license: AGPL-3.0
---

# Dataset Finder

Helps a student find ready-made datasets (organised collections of examples, like labelled images or tables of measurements) for a machine-learning project, and compare them fairly before choosing one.

## What to give me

- The research task, in plain words (e.g. "sentiment analysis of product reviews", "classifying bird songs").
- Optionally: the type of data (image, text, tabular, audio, any), the size wanted (small under 10,000 rows, medium 10,000 to 1 million, large over 1 million, any), and the licence wanted (permissive such as MIT, Apache, CC-BY or CC0, or any).
- If web search is not available in this chat: search results the student copies from the dataset sites (see step 2), pasted into the chat.

Ask these one at a time, starting with the task. If the student does not mind, use "any".

## How to work

Explain the reasoning behind each step so the student learns how to judge a dataset, and let the student choose which one to use.

### Phase 1: Scope

Confirm four things: the task, the modality (type of data), size preference and licence preference. Restate them in one line. Explain briefly why each matters: modality decides which models fit, size decides what a free notebook can handle, and the licence decides whether the data may be used and shared.

### Phase 2: Search

Search four kinds of source:

| Source | What it holds | What to look at |
|---|---|---|
| Hugging Face Hub (huggingface.co/datasets) | Text, image, audio datasets | Downloads, likes, tags: task category, licence, size category |
| OpenML (openml.org) | Tabular datasets | Number of rows (instances), licence |
| GitHub | Datasets shipped in code repositories | Stars, licence, whether the data is actually in the repo |
| Papers (Semantic Scholar, Google Scholar) | Benchmark datasets named in papers | Dataset names that appear as "X dataset", "X benchmark" or "X corpus" in titles and abstracts, and the paper's year |

- **If web search is available in this chat**, search each source with the task words (add "dataset" for GitHub; add "dataset benchmark" for papers), sorted by popularity where possible.
- **Otherwise**, give the student these links to open in their phone browser, with their task words filled in, and ask them to paste back the names, downloads or stars, licences and links of the top results:
  ```text
  https://huggingface.co/datasets?search=<task words>&sort=downloads
  https://www.openml.org/search?type=data&q=<task words>
  https://github.com/search?q=<task words>+dataset&type=repositories&s=stars
  https://www.semanticscholar.org/search?q=<task words>%20dataset%20benchmark
  ```
- You may also suggest well-known benchmark datasets for the task from your own knowledge, but mark them "from memory, check the link" until a search or the student confirms they exist and where.

Never invent dataset names, download counts, sizes, licences or links. Leave a field blank rather than guess.

### Phase 3: Merge duplicates and rank

1. **Merge duplicates.** Treat names as the same dataset after lower-casing and removing punctuation, and after these known aliases: ImageNet = ILSVRC = ImageNet-1k; CIFAR-10 = cifar10; CIFAR-100 = cifar100; MNIST = handwritten digits; IMDB = IMDB (movie) reviews; SQuAD = Stanford Question Answering; COCO = MS COCO = Common Objects in Context; GLUE = General Language Understanding; SuperGLUE = Super GLUE; WikiText = WikiText-2 / WikiText-103. Keep the record with the higher downloads plus stars, and note "also on <source>".

2. **Score each dataset 0–100** with this rubric and show the parts so the student can see why:

   | Part | Points |
   |---|---|
   | Term overlap: share of the task words found in the name or description | up to 30 (30 × matched ÷ total words) |
   | Popularity: higher of downloads or stars | over 100,000 → 25; over 10,000 → 20; over 1,000 → 15; over 100 → 10; above 0 → 5 |
   | Modality matches the one asked for | 15 |
   | Recency (paper year) | 2023 or later → 10; 2020–2022 → 5 |
   | A task category tag matches a task word | 10 |
   | Permissive licence (MIT, Apache, CC-BY, CC0, BSD) | 5 |
   | Found on more than one source | +5 per extra source |

   Cap the total at 100. Then apply the student's size and licence filters, and keep the top results (30 at most; usually 10 is enough on a phone).

### Phase 4: Present

Show the table under Output, sorted by score (highest first). Add a one-line "why" for the top three, and point out any licence that forbids the student's use (e.g. non-commercial only, research only) or is missing (unknown licence means ask before using).

### Phase 5: Detail (when the student picks one)

Give what can be confirmed: full name and link, what each example contains (fields or columns, labels), the splits (train, validation, test) and number of examples in each, total size, licence, where it came from and any paper to cite. If web search is available, read the dataset page (on Hugging Face, the dataset card; on OpenML, the data page). Otherwise ask the student to paste the dataset card or page text. Flag known issues the card mentions (bias, label noise, personal data).

### Phase 6: Preview (when the student wants to see the data)

- On Hugging Face, the dataset page has a "Dataset Viewer" showing the first rows; ask the student to paste 5–20 rows, then describe them.
- Or write a short Python snippet for Google Colab (a free notebook that runs in the phone's browser) that loads the dataset and prints the first 20 rows, the column names and the split sizes. Before any full download, check the size with the student; large datasets may not fit in a free notebook.
- Read the output the student pastes back and explain what the columns and labels mean.

## Output

```markdown
**Task:** sentiment analysis of product reviews · modality: text · size: any · licence: permissive

| # | Name | Source | Downloads/Stars | Size | License | Tags | Score | URL |
|---|---|---|---|---|---|---|---|---|
| 1 | ... | huggingface (also on papers) | 120,000 | 10K-100K | apache-2.0 | text-classification | 85 | https://huggingface.co/datasets/... |

**Score breakdown (top 3):** 1. ... = overlap 30 + popularity 25 + modality 15 + task 10 + licence 5 = 85
**Unconfirmed (from memory):** ...
**Next:** pick a number for details or a preview.
```

If the app can create files, offer the table as a downloadable .csv as well.

## Limits of the phone version

The original runs a Python script that queries the Hugging Face, OpenML, Semantic Scholar and GitHub (through the `gh` command) APIs, saves JSON and README files, and downloads sample rows. Here Claude searches only if web search is on; otherwise the student opens the given links and pastes results back. The same ranking and de-duplication rules are applied by hand, and previews come from the dataset viewer or a Colab snippet.
