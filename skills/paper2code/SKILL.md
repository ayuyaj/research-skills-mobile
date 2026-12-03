---
name: paper2code
description: Turns a machine-learning research paper (an arXiv link or ID, an attached PDF, or pasted sections) into a minimal, citation-anchored Python implementation with a reproduction-notes file and a step-by-step walkthrough notebook for Google Colab. Every line of code points to a paper section, equation or table, and every detail the paper does not state is flagged as UNSPECIFIED with alternatives instead of being guessed silently. Use when someone says "implement this paper", "turn this paper into code", "how would I code this method", or shares an arXiv paper and asks for an implementation. Modes - minimal (default), full, educational; frameworks - PyTorch (default), JAX, NumPy.
license: MIT
---

# paper2code: from a paper to honest, cited code

Reads an ML paper, works out its single core contribution, audits every implementation detail as SPECIFIED, PARTIALLY_SPECIFIED or UNSPECIFIED, and only then writes code. The code is small, mirrors the paper's order and notation, cites the paper on every class and choice, and comes with `REPRODUCTION_NOTES.md` (what the paper said vs what was chosen) and a walkthrough notebook that runs on a CPU in Google Colab.

The most important rule: **never invent an implementation detail and present it as the paper's.** A confident guess that looks right wastes days of a researcher's time. Flag it instead.

## What to give me

1. **The paper**, in one of these forms (ask for it if missing):
   - an arXiv link or ID (e.g. `https://arxiv.org/abs/2006.11239` or `2006.11239v2`);
   - the PDF attached to the chat;
   - the text of the key sections pasted in (abstract, method, experiments, appendix with hyperparameters).
2. **Mode** (optional, default `minimal`):
   - `minimal`: the core contribution only; training loop only if the contribution is a training method; data loading as a skeleton.
   - `full`: also a full training loop, data pipeline with preprocessing, evaluation pipeline and simple checkpointing.
   - `educational`: like minimal, plus extra comments explaining ML ideas, a longer walkthrough with background cells, and a `PAPER_GUIDE.md` that walks through the paper section by section. **Suggest this mode to a student who is learning.**
3. **Framework** (optional): `pytorch` (default), `jax` or `numpy`.
4. **Your goal** (optional but useful): understanding the method, a school project, or trying to reproduce a result.

Ask for missing items one at a time. Do not ask about mode or framework if the student is happy with the defaults.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (mode, framework, what to do when the paper is unclear). Explain terms the first time they appear (for example: "hyperparameter = a setting chosen before training, like the learning rate"; "ablation = an experiment that removes one part to see if it matters").

Run the five stages **in order, one at a time; do not skip or merge them.** After stages 2 and 3, show the student the result briefly and ask if they want to change the scope before code is written. Details for every stage are in [references/pipeline.md](references/pipeline.md); the guardrails in [references/guardrails.md](references/guardrails.md) apply at every stage.

### Stage 1: Get and read the paper

1. **Get the text.**
   - If the student attached a PDF or pasted text, use that.
   - If they gave only an arXiv ID and web search or fetch is available, open the abstract page (`arxiv.org/abs/ID`), the HTML version (`arxiv.org/html/ID` or `ar5iv.labs.arxiv.org/html/ID`) or the PDF. Normalise the ID first (strip the URL, keep any `v2`-style version).
   - If neither works, ask the student to attach the PDF or paste the sections. **Never implement a paper from its title or from memory.**
2. **Check the text is usable**: title, abstract, section headings, equations and references are present; the Method section is readable; the text is not garbled (lots of odd symbols at the start usually means a bad PDF extraction). If the Method section is missing or garbled, stop and ask for it.
3. **Extract the structure**: sections and subsections, Algorithm boxes, numbered equations, tables (especially hyperparameter tables), figure captions and footnotes.
4. **Hunt the appendix on purpose**: hyperparameters, training details, architecture tables and ablations are usually hidden there. If the appendix is missing from what you have, say so and ask for it.
5. **Look for official code**: links in the paper ("code is available at..."), the arXiv page, or a search if available. Only count it after checking it really is the authors' code for this paper. Note its framework; do not read it in detail yet.

### Stage 2: Identify the contribution

1. Read the abstract and introduction twice. Write **one sentence** saying what this paper does that did not exist before ("We propose...", "Our contributions are...").
2. **Classify the paper type**; this decides what gets implemented:
   - (a) new architecture: implement the model and forward pass;
   - (b) new training method or loss: implement the loss and the training loop; import the model;
   - (c) new inference or generation technique: implement the inference algorithm; no training;
   - (d) new dataset or benchmark: implement data loading, metrics and the evaluation protocol;
   - (e) theory with experiments: implement the experimental setup and the measurements;
   - (f) system or engineering paper: say honestly that the contribution is the engineering (often custom kernels or infrastructure) and may not fit a minimal implementation.
3. **Find the Algorithm box** (Algorithm 1, 2...). It is the most precise specification. If prose and the Algorithm box disagree, implement the box and flag the difference. If there is none, say the code will rely on equations and prose, which are more ambiguous.
4. Make three lists: **IMPLEMENT** (the core contribution plus anything described well enough to build), **REFERENCE** (standard parts the paper borrows: "standard Transformer encoder", pre-trained backbones, "following [X]"), **OUT OF SCOPE** (baselines, ablation variants, dataset collection, deployment tricks).
5. Write the contribution statement (template in the pipeline reference) and self-check: could someone read it and know exactly what to build? Did you check the appendix? Is anything in IMPLEMENT not actually described in enough detail?

### Stage 3: Ambiguity audit (the most important stage)

Before any code, go through the full checklist in [references/pipeline.md](references/pipeline.md) (architecture, training, data, evaluation). For each item search the method section, experiments section, **appendix**, figure captions, table captions and footnotes, then classify:

- **SPECIFIED**: stated explicitly; record the exact quote and section.
- **PARTIALLY_SPECIFIED**: mentioned but unclear ("we use Adam" with no betas; "following [X]"); record the quote and what is unclear.
- **UNSPECIFIED**: not stated anywhere; record the default you will use and the alternatives.

Rules while auditing:
- "Standard", "default settings", "as usual" and "following prior work" do not count as specified.
- If official code exists, use it to resolve UNSPECIFIED or PARTIALLY_SPECIFIED items and tag them `[FROM_OFFICIAL_CODE]` with the file and line, not SPECIFIED. Official code can have bugs or differ from the paper; if they disagree, record both.
- Contradictions: equation beats prose; text beats figure; method section beats abstract; an appendix or hyperparameter table beats prose. Flag every contradiction.

Produce the audit tables (format in the pipeline reference). Show the student a short summary: how many items are SPECIFIED / PARTIAL / UNSPECIFIED, and the biggest gaps.

### Stage 4: Write the code

Before writing, re-check scope with the decision tree in [references/guardrails.md](references/guardrails.md), and read the matching section of [references/knowledge.md](references/knowledge.md) (attention, positional encodings, normalisation, optimisers and schedules, losses, framework traps). Use the skeletons in [references/templates.md](references/templates.md).

Write the files in this order (each depends only on earlier ones):

1. `configs/base.yaml`: every hyperparameter, each with a `§` citation or an `[UNSPECIFIED]` note; no magic numbers in the code.
2. `src/utils.py`: only helpers shared by several files (masks, positional encodings).
3. `src/model.py`: a config dataclass; one class per concept the paper names; `forward()` follows the paper's order and notation (`q`, `k`, `v` if the paper writes Q, K, V).
4. `src/loss.py`: the exact equation, with its number; note numerical stability and where PyTorch's built-in differs from the paper.
5. `src/data.py`: a Dataset skeleton (expected format, preprocessing, what `__getitem__` returns, TODOs); no hard-coded paths, no automatic downloads.
6. `src/train.py`: only if in scope; for type (b) papers it follows the Algorithm box exactly; for type (a) a single forward and backward pass is enough. Always set up the optimiser and any learning-rate schedule from the config.
7. `src/evaluate.py`: functions that compute the metrics from the paper's main results table, noting which implementation is used (e.g. sacreBLEU vs NLTK BLEU give different numbers).
8. `requirements.txt`: major versions only, with a comment saying why each package is needed.
9. `REPRODUCTION_NOTES.md`: the audit turned into a reader-facing document (template in references); a main deliverable, not an afterthought.
10. `README.md`: paper, what is covered, quick start, file structure, citation.

**Mandatory in every file:**
- **Citation comments** on every class, non-trivial function and choice, using `§` for sections:
  ```python
  # §3.2, Eq. 1 — attention = softmax(QK^T / sqrt(d_k)) V
  # §5.3 — "warmup_steps = 4000"
  # [UNSPECIFIED] Paper does not state LayerNorm epsilon
  # Using: 1e-6
  # Alternatives: 1e-5 (PyTorch default), 1e-8
  # [PARTIALLY_SPECIFIED] "We use dropout" (§3.3); rate 0.1 from §4.1, placement not stated
  # [ASSUMPTION] Pre-norm, from "we found pre-norm more stable" (§4.1); Figure 1 shows post-norm
  # [FROM_OFFICIAL_CODE] Normal init, std 0.02 — github.com/author/repo/blob/main/model.py#L42
  ```
- **Shape comments** on every tensor operation: `# (batch, seq_len, d_model) -> (batch, n_heads, seq_len, d_k)`.
- Type hints on all function signatures; absolute imports; no dead code.
- Never write "standard practice", "as usual", "obviously", "typically" or "it's well known" without a citation, and never "for simplicity" to justify changing the paper. Any change to a number the paper states must be flagged (e.g. a smaller `d_model` for the walkthrough).

**Do not generate**: reimplementations of standard parts the paper only cites; distributed training, checkpointing (except in full mode), experiment tracking or logging; baselines or ablation variants; dataset or weight downloads; unit tests; CLI argument parsing beyond loading the config; visualisation (unless it is the contribution); web demos.

Finish with the code quality checklist in the pipeline reference.

### Stage 5: Walkthrough notebook (Colab)

Write the walkthrough as a sequence of Colab cells: the student opens colab.research.google.com in the phone or computer browser, creates a notebook and pastes the cells in order (PyTorch, NumPy and PyYAML are already installed there). For each component, in the paper's order:

1. **Markdown cell**: the exact paper quote with section number, and the equation in LaTeX.
2. **Code cell**: the class or function written out in full (not just imported), so it can be read without other files.
3. **Sanity-check cell**: tiny dimensions, random inputs, and `assert` statements on output shapes (not just prints), so failures are loud.

Then: setup cell (small sizes, with a line explaining "the architecture is identical, only the numbers are smaller so it runs on a CPU in seconds"); config cell; one section per component; full model forward pass with parameter count; loss on random predictions (if in scope); one training step checking that every parameter gets a gradient (if in scope); and a **Common pitfalls** markdown cell specific to this paper. Educational mode adds a Background cell before each component, a "What would happen if..." cell after each check, and a Further reading cell. Full mode adds mock-data loading, a 3 to 5 step training loop and metrics on random predictions. No GPU, no external data, no training to convergence.

If a code tool is available in this chat, run the walkthrough's sanity checks there and report the real results. Otherwise say clearly that the code has **not been run**, and ask the student to run it in Colab and paste back any errors or output; then explain each error and fix it.

## Output

1. **Stage summaries** as you go: the contribution statement (Stage 2) and a short audit summary (Stage 3), each followed by a question to the student before moving on.
2. **The project**, as one fenced code block per file, each headed by its path (for example `paper_slug/src/model.py`). The project folder name (`paper_slug`) is the paper title in lowercase with underscores. If the chat can create downloadable files, also offer them as files.
3. **The walkthrough**, as numbered Colab cells (marked Markdown or Code).
4. **Final summary**, in this format:
   ```
   paper2code complete for: {paper title}
     Project folder: {paper_slug}/
     Files generated: {list of files}
     Unspecified choices: {count} (see REPRODUCTION_NOTES.md)
     Mode: {mode} | Framework: {framework}
     Code run in this chat: yes / no (run the walkthrough in Colab)
   ```
5. **What to do next** for the student: run the walkthrough, read REPRODUCTION_NOTES.md first, and which UNSPECIFIED choices matter most if results differ from the paper.

When a paper is too vague to implement a part (a "novel module" with no details), write a stub that raises `NotImplementedError` with a docstring listing what is known, what is missing and where to look; never fake a complete implementation. When the paper cannot be implemented at all (survey, position paper, proprietary component), say so, generate only the parts you can (metrics, data loading) and list exactly what information is missing.

## Limits of the phone version

- The original skill ran helper programs that downloaded the arXiv PDF and extracted its structure automatically. Here Claude reads the paper from an attached PDF, pasted text, or web search if available; if none works, the student must supply the text.
- The original wrote the project folder and a `.ipynb` notebook to disk. Here files are given as code blocks (or downloadable files if the chat supports it) and the notebook as cells to paste into Google Colab.
- Claude cannot run the code unless the chat has a code tool; the student runs it in Colab and pastes back the output.
- Reproducing a paper's full training (GPUs, large datasets) is beyond a phone or free Colab; the walkthrough only checks shapes, gradients and basic numerics.
