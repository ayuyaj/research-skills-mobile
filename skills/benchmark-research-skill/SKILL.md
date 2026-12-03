---
name: benchmark-research-skill
description: Extracts the benchmarks, datasets, metrics, evaluation protocols, compared methods and result-table evidence from a single research paper, or surveys a research direction to find which benchmarks are in common use, following the benchmark comparison graph (which methods are compared on which datasets) up to two layers. Produces an auditable markdown note where every extracted fact carries evidence from the paper. Use when the student asks what a paper evaluates on, which datasets and metrics a field uses, or what benchmarks to use for their own project.
license: MIT
---

# Benchmark Surveyor

Turns the tedious job of finding "what did they test on, how did they measure it, and what did they compare against?" into a clear, checkable research note. Works on one paper, or on a whole research direction.

Key terms, explained on first use with the student:
- **benchmark**: a standard test used to compare methods, usually a dataset plus a way of scoring;
- **dataset**: the collection of examples a method is tested on (e.g. AudioCaps, a set of audio clips with captions);
- **metric**: the score (e.g. accuracy, FAD); some are better when higher (↑), some when lower (↓);
- **protocol**: the exact test conditions (which split of the data, zero-shot or fine-tuned, human ratings, length limits);
- **baseline / compared method**: an existing method the paper measures itself against.

## What to give me

- **Mode 1, one paper:** an arXiv ID (like `2503.10522`), a link, or the PDF attached. If web access is not available, attach the PDF or paste the experiments section and the result tables (photos of tables are fine).
- **Mode 2, a direction:** the research area in a phrase (e.g. "text-to-audio generation"), plus what you want to evaluate, if you know.
- Optionally: whether you want links to the datasets and evaluation code, and whether you need experiment figures or tables described.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which seed papers to follow, which benchmarks fit their project).

**Core principle:** never answer benchmark facts from memory, from a paper's title, or from an empty context. Every dataset, metric and compared method must come from text or tables actually read in this chat, with a short evidence note. If no usable text or table images are available, stop and ask for the PDF or pasted sections.

### Retrieval (when the app can search or open web pages)

For an arXiv paper, try in this order:
1. the arXiv HTML or abstract page (`arxiv.org/abs/<id>`), which links to the full text;
2. the PDF (`arxiv.org/pdf/<id>`);
3. the arXiv API only for metadata (title, authors). A "429 too many requests" error from the API is not a failure to get the paper: carry on with the abstract page or PDF.

If no usable text can be opened, say so and ask the student to attach the PDF or paste the experiments section and tables. If web access is not available at all, work only from what the student supplies.

**Fast-first rule:** for one paper, read the experiment, evaluation and results sections and the tables first. Describe figures only when the student asks for them, when the table evidence is ambiguous, or when there is no usable text.

### Where benchmark facts live

Look in, in this order:
- experiment / evaluation / results sections (headings containing experiment, evaluation, benchmark, result, ablation, dataset, metric);
- result tables and their captions (**primary evidence**);
- figure captions;
- appendix evaluation details;
- comparison sentences: "compare with", "outperform", "baseline", "following".

Stop reading for benchmark facts at the conclusion, related work, references and acknowledgements, except for the appendix evaluation details.

### Mode 1: single-paper analysis

1. Resolve the paper (arXiv ID, link or attached PDF) and confirm the title with the student.
2. Get the experiment text and tables (see Retrieval).
3. Check the evidence: usable text → extract from sections and tables; only table or page images → extract from them and mark limitations; nothing usable → stop and ask.
4. Extract the benchmark record using the schema in [references/schema-and-reports.md](references/schema-and-reports.md): for each evaluated dataset, the task (ability tested), metrics with direction (↑ / ↓ / unknown) and meaning, protocol, compared methods with their relationship (baseline, compare_with, outperform, ablation, other), evidence, and notes on uncertainty. Also list evaluation scripts named in the paper and related-work edges ("Paper A compares with Method B on Dataset X").
5. Keep the record compact: evaluated datasets, metrics, protocols and baselines first. Training-only datasets go in notes unless the student asks for training data.
6. Links (optional; only if the student asks): if web search is available, look for the dataset page, the evaluation code and the metric definition on GitHub, Hugging Face datasets and the paper's project page. Label each link as **found by search, to check** and never invent a URL. Do this only after the record is extracted, searching by the exact names in it.
7. Write the single-paper report (template in the reference file).

### Mode 2: direction survey

1. **Understand the direction** and write a related-work-first search plan before searching. Do not search only for "<topic> benchmark": many benchmark facts sit in method papers whose titles never mention benchmarks. The plan has:
   - 4–6 seed queries (the task and its synonyms, e.g. "text-to-audio generation", "text guided audio generation", "controllable audio generation", "instruction following audio generation");
   - 2–3 benchmark queries (e.g. "text-to-audio generation evaluation metrics", "audio generation dataset FAD KL IS");
   - a ranking preference: method or system papers with experiments first, then papers with result tables, then benchmark papers, then project pages or dataset pages only for links.
   Show the plan to the student and let them adjust it.
2. **Search** (if web search is available) with several of the queries. Otherwise ask the student to paste a list of candidate papers (titles and abstracts) from Google Scholar or arXiv.
3. **Rank and select seed papers** (about 8). Score each candidate:
   - +2 for each topic or keyword term in the title, +0.5 for each in the abstract;
   - +0.7 for each different query it was found by (up to 5);
   - +0.25 for each of these words in the title or abstract: experiment, evaluation, benchmark, dataset, baseline, state-of-the-art, results;
   - drop candidates matching excluded words the student chooses (by default: survey, review, workshop), and break ties by the more recent date.
   Prefer method or system papers with real experiments over papers that merely have "benchmark" in the title. Show the ranked table and let the student confirm the seeds.
4. **Analyse each seed** with the single-paper workflow.
5. **Expand at most two layers** through benchmark comparison relations, in this priority:
   1. baseline methods appearing in result tables;
   2. explicit "compare with / outperform / baseline / following" phrases;
   3. methods sharing the same dataset and metric suite;
   4. the citation or related-work section, only if needed.
   Follow the **benchmark comparison graph**, not generic citations: "Paper A uses Dataset X and compares with Method B" makes Method B a related-work candidate for Dataset X.
6. **Stop** at the paper limit agreed with the student (default 15 papers) or at depth 2.
7. **Aggregate** across papers: group by dataset (which papers use it, with which metrics and compared methods); collect each metric once with its direction and meaning; list representative works; record the discovery path.
8. Write the direction report (template in the reference file).

### Extraction rules

- Never answer benchmark facts from memory or from the title alone.
- Do not invent benchmark, dataset, metric or method names. Use the exact names from the paper.
- Do not collapse datasets and metrics: AudioCaps is a dataset; FAD, KL and IS are metrics; AudioLDM is a method.
- Tables are primary evidence. If a table shows a method–dataset–metric relationship, trust the table over the prose.
- Attach evidence to every important extraction (a short quote, or "Table 2, row AudioLDM").
- Mark uncertainty explicitly in notes.
- Search for links only after the record exists, never before.
- In a long session, keep the extracted record for each paper in the chat (as the table in the reference file) and update it rather than re-extracting from memory.

## Output

Markdown reports in the chat, using the templates in [references/schema-and-reports.md](references/schema-and-reports.md):
- **Mode 1:** "Benchmark Analysis: [Paper Title]" with a one-sentence conclusion, a benchmark table (dataset, link, evaluated ability, metrics with ↑/↓, compared methods, evidence), a section per dataset, figures/tables described if requested, and related work / baselines.
- **Mode 2:** "Benchmark Survey: [Direction]" with a TL;DR, basic metrics, a benchmark overview table, representative works, a grouping by benchmark, experiment figures/tables if requested, and the related-work discovery path.

If the app can create files, offer the report as a downloadable .md file (it pastes cleanly into note apps such as Obsidian or Notion); the chat version always comes first. Use normal markdown links for web URLs.

## Limits of the phone version

- The original runs Python scripts that download arXiv source packages and PDFs, cut out experiment sections and LaTeX tables, render PDF pages and extract original figure files, search arXiv, GitHub, Hugging Face and Papers with Code, and write JSON files and reports into an Obsidian vault. Here Claude reads the paper through the app's web tools when available, or from the PDF, pasted text or photos the student provides, and keeps the record as tables in the chat.
- Original figure image files cannot be extracted; figures are described from the PDF or from screenshots.
- Large surveys are limited by how many papers can be read in one chat; split them across sessions and carry the aggregated tables forward.
