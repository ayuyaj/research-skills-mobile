# Pipeline details (stages 1 to 5)

## Stage 1: Paper acquisition

### Getting the text
- Normalise the ID: `https://arxiv.org/abs/2106.09685` → `2106.09685`; keep versions (`2106.09685v2`). Later versions often contain corrections; the abstract page lists the version history.
- Preferred sources, in order: the student's attached PDF or pasted text; the arXiv HTML version (`arxiv.org/html/ID`) or ar5iv (`ar5iv.labs.arxiv.org/html/ID`), which keep equations readable; the PDF (`arxiv.org/pdf/ID`).
- Garbled check: if the first few hundred characters are mostly odd symbols or broken words, the extraction failed; try another source or ask the student to paste the text.
- Verify: title, abstract, section headings, equations and a reference list are all present. The **Method section must be readable**; if it is not, stop and ask for it.

### What to extract
- Sections and subsections with their numbers (needed for `§` citations).
- Algorithm boxes (Algorithm 1, 2, ...) word for word.
- Numbered equations (keep the numbers).
- Tables, especially hyperparameter and results tables, with captions and footnotes.
- Figure captions (they sometimes state architecture details that the text does not).
- Footnotes (authors hide caveats there).
- **Appendices**, hunted on purpose: hyperparameters, prompts, training details, architecture tables, ablations. If the paper refers to "the appendix" or "supplementary material" and you do not have it, say so.
- Metadata: title, authors, year, arXiv ID, venue if any.

### Official code
- Look for "code is available at", GitHub links in the abstract, footnotes or the arXiv page, and (if search is available) the authors' repository.
- Verify it: it must be the authors' code for this paper, not an unrelated or empty repository. Note the framework (PyTorch, JAX, TensorFlow) and rough structure.
- Items resolved from it are tagged `[FROM_OFFICIAL_CODE]` with a link to the exact file and line.

### Fallbacks
If no source works, ask the student to attach the PDF or paste at least the abstract, method, experiments and appendix. Never continue from memory of the paper.

### Quality checklist
- [ ] Title and abstract confirmed
- [ ] Method section readable
- [ ] Equations readable (or the student has pasted them)
- [ ] Algorithm boxes found or confirmed absent
- [ ] Appendix found or confirmed absent
- [ ] Official code searched for and, if found, verified

## Stage 2: Contribution identification

### Questions to answer
- What is the ONE thing this paper does that did not exist before?
- How would you explain it in 10 seconds to an ML engineer?
- What would be missing if the paper did not exist?

### Paper types and what "implementing it" means

| Type | Examples | Implement | Priority sections | Secondary |
|---|---|---|---|---|
| (a) New architecture | Transformer, ResNet, ViT, U-Net | layer definitions, forward pass, how components connect | architecture section and figure, Algorithm boxes | training procedure (use standard), dataset preprocessing |
| (b) New training method or loss | DDPM, SimCLR, RLHF, DPO | training loop, loss, optimisation procedure | objective/loss equations, training Algorithm box | model architecture (usually borrowed) |
| (c) New inference technique | beam search variants, nucleus sampling, classifier-free guidance | the inference algorithm (maybe no training at all) | inference/generation section, sampling procedures | training, architecture |
| (d) New dataset or benchmark | ImageNet, GLUE, MMLU | evaluation framework, metrics, data loading | dataset description, evaluation method, metric definitions | baselines (reference only) |
| (e) Theory with experiments | Lottery Ticket Hypothesis, scaling laws | the experimental setup and measurements | experimental setup, what is measured and how | proofs (understand, do not implement) |
| (f) System or engineering | Megatron-LM, FlashAttention, vLLM | the system design, if it can be expressed | system design, implementation details, benchmarks | often not reproducible minimally; say so |

### Common mistakes at this stage
1. Trying to implement everything (a loss-function paper does not need the backbone reimplemented).
2. Misidentifying the contribution: go by what the authors claim, not by what takes up most pages.
3. Ignoring how paper type changes scope (a training-method paper must include the training loop; an architecture paper does not).
4. Skipping the Algorithm box.
5. Ignoring official code that already settles ambiguities.

### Contribution statement template

```markdown
# Contribution Analysis

## Paper
{title} ({year})
{authors}
arXiv: {id}

## One-sentence summary
{what this paper does in one sentence}

## Paper type
{(a)-(f) with justification}

## Core contribution to implement
{one paragraph describing exactly what will be implemented, with section references}

## Algorithm specification
{whether an Algorithm box exists and which one is the primary specification}

## Official code
{URL or "None found"}; {framework}; {what the repository covers}

## Implementation scope
### Will implement:
- {item — section reference}
### Will reference (not reimplement):
- {item — what it is, where to get it}
### Out of scope:
- {item — why}

## Key sections for implementation
1. {Section X.Y — what it specifies}
2. {Appendix A — what it specifies}
```

## Stage 3: Ambiguity audit

Mindset: **assume nothing, verify everything.** "Standard according to whom?" "Following which detail of which prior work?" "Is it obvious because it is stated, or because I am assuming it?"

### Architecture checklist

| Item | What to look for | Common hiding spots |
|---|---|---|
| Layer count / depth | "N layers", "L = 6" | Table 1, first paragraph of experiments |
| Hidden dimension | "d_model = 512" | architecture figure caption, appendix config table |
| Attention heads | "h = 8" | same as hidden dimension |
| Head dimension | often d_model/h but not always stated | sometimes only implicit |
| Feed-forward inner dimension | "d_ff = 2048", "4x expansion" | appendix |
| Activation functions | ReLU, GELU, SiLU | often unstated; do NOT assume ReLU |
| Normalisation type | LayerNorm, BatchNorm, RMSNorm | usually stated |
| Normalisation placement | pre-norm vs post-norm | critical for Transformers; figure and text often disagree |
| Normalisation epsilon | almost never stated | 1e-5 (PyTorch), 1e-6 (common), 1e-8 (rare) |
| Initialisation | Xavier, Kaiming, custom | appendix or not at all |
| Dropout rate | "dropout = 0.1" | appendix; may differ per layer |
| Dropout placement | after attention? FFN? embeddings? | rarely precise |
| Residual connections | pattern matters | check with pre/post-norm |
| Bias terms | do linear layers have bias? | almost never stated |
| Weight tying | embedding and output projection share weights? | mentioned in passing |
| Vocabulary size | NLP models | dataset section |
| Maximum sequence length | sequence models | experiments, preprocessing |

### Training checklist

| Item | What to look for | Common hiding spots |
|---|---|---|
| Optimiser | Adam, SGD, AdamW | method or experiments |
| Learning rate | peak/base value | experiments, appendix |
| Adam betas | β₁, β₂ | appendix if anywhere |
| Adam epsilon | ε | almost never stated |
| Weight decay | value, and which parameters | appendix; often not on biases and norms |
| LR schedule | warmup type, decay type | appendix, experiments |
| Warmup steps | how many | often unstated even when warmup is mentioned |
| Total steps / epochs | training length | experiments |
| Batch size | total or per-GPU? | often ambiguous |
| Gradient accumulation | micro-batches | appendix or unstated |
| Gradient clipping | max norm | appendix or unstated |
| Mixed precision | FP16, BF16, FP32 | appendix, systems section |
| Random seed | reproducibility | appendix or unstated |
| Hardware | number and type of GPUs/TPUs | experiments or appendix |
| EMA | used? decay rate? | common in diffusion models, appendix |

### Data checklist

| Item | What to look for | Common hiding spots |
|---|---|---|
| Dataset name and version | exact identifier | experiments |
| Preprocessing | tokenisation, normalisation, resizing | appendix, experiments |
| Data augmentation | crop, flip, colour jitter... | appendix |
| Train/val/test split | standard or custom | verify |
| Sequence length / image size | input dimensions | may differ from model maximum |
| Tokeniser | BPE, WordPiece, SentencePiece, which one | dataset section, appendix |

### Evaluation checklist

| Item | What to look for | Common hiding spots |
|---|---|---|
| Metrics | accuracy, BLEU, FID... | experiments |
| Metric details | which BLEU, tokeniser, smoothing | appendix or an external package |
| Evaluation frequency | every N steps / epoch | appendix |
| Test-time augmentation | averaging over crops/flips | experiments, appendix |
| Reported numbers | main results table | record them for later comparison |

### How to search
Method section → experiments ("Implementation details", "Training details") → appendix (the most common hiding spot) → figure captions → footnotes → table captions → search for the term itself ("learning rate", "dropout", "optimizer").

### "Following [X]" references
Note which paper X is. If X is well known (e.g. Vaswani et al. 2017), say what X specifies; if obscure, flag that the reader must look it up. Record: `[PARTIALLY_SPECIFIED] Paper says "following [X]" for {component} — X specifies {detail}, reader should verify`.

### Using official code
For each UNSPECIFIED item, look for it in the official repository's config and model files. If found, reclassify as SPECIFIED with tag `[FROM_OFFICIAL_CODE]` and record the file and line. Official code can settle activations, epsilons, dropout placement, initialisation, schedules, optimiser parameters and preprocessing. It cannot tell you whether the code matches the paper's intent, or whether a detail was chosen for the experiments or for convenience. If paper and code disagree: `Paper says X in §Y.Z, official code does W — we implement {choice} because {reason}`.

### Contradictions
1. Figure vs text: implement the text, flag the figure.
2. Abstract vs method: the method section wins.
3. Equation vs prose: the equation wins; flag it.
4. Paper vs official code: note both, state which you implement and why.

### Audit output format

```markdown
# Ambiguity Audit: {paper title}

## Architecture
| Component | Status | Paper Quote | Section | Our Choice | Alternatives |
|---|---|---|---|---|---|
| Hidden dim | SPECIFIED | "d_model = 512" | §3.1 | 512 | — |
| Activation | UNSPECIFIED | — | — | GELU | ReLU, SiLU |
| Pre/post norm | PARTIALLY_SPECIFIED | "we use layer norm" | §3.2 | Pre-norm | Post-norm (figure suggests post-norm) |

## Training
{same table}

## Data
{same table}

## Evaluation
{same table}

## Contradictions found
- {inconsistencies}

## References to check
- {"following X" references}

## Official code
- URL: {if found}
- Used to resolve: {items}
```

### Self-check
- [ ] Every checklist item classified, not just the obvious ones
- [ ] Every SPECIFIED item has an exact quote and section
- [ ] Every UNSPECIFIED item has a default and alternatives
- [ ] Appendix and footnotes checked
- [ ] Official code looked for
- [ ] "Following [X]" references flagged
- [ ] Text/figure/equation contradictions noted

## Stage 4: Code generation

### Pre-generation checklist
- [ ] Contribution statement ready (what exactly is being implemented)
- [ ] Ambiguity audit ready
- [ ] Paper type known
- [ ] Scope checked against the decision tree (guardrails reference)
- [ ] Relevant knowledge sections read, including the paper-to-code mistakes
- [ ] `[FROM_OFFICIAL_CODE]` items reviewed

### File rules
- **configs/base.yaml**: all hyperparameters, each line with `# §X.Y — "quote"`, `# [UNSPECIFIED] — ...` or `# [FROM_OFFICIAL_CODE] — ...`.
- **src/model.py**: module docstring with paper title, link, what it implements, and section references; a `ModelConfig` dataclass (defaults from the paper unless marked UNSPECIFIED); one class per conceptual component; a main model class whose docstring lists its components with sections; `forward()` mirrors the paper's order, with argument and return shapes in the docstring and shape comments on every line. Match paper notation (if the paper uses `h` for heads, `n_heads` is fine with `# h in paper notation`). No literals like `512` in code. No convenience extras (`save/load`, `from_pretrained`, parameter counters) unless they are the contribution.
- **src/loss.py**: implement the exact equation with its number; note numerical stability (log-sum-exp, epsilons); if the paper modifies a standard loss, implement only the modification and wrap the standard loss; comment where the paper's definition differs from the framework's built-in.
- **src/data.py**: a skeleton showing expected data format, preprocessing and what `__getitem__` returns (shapes and types); clear TODOs; paths from the config; no automatic downloads (instructions in the docstring).
- **src/train.py**: only if training is in scope. Type (b): the primary deliverable, following the Algorithm box exactly. Type (a): a minimal example with one forward and backward pass. Always include the optimiser with all configured hyperparameters and the LR schedule if the paper gives one.
- **src/evaluate.py**: functions taking predictions and targets and returning numbers for the metrics in the main results table; say which metric implementation is used. No data or model loading.
- **src/utils.py**: only helpers used by more than one file; not a dumping ground.
- **requirements.txt**: for example `torch>=2.0.0`, `pyyaml>=6.0`, `numpy>=1.24.0`, then paper-specific packages; pin major versions only; comment why each is needed.
- **REPRODUCTION_NOTES.md** and **README.md**: from the templates reference.

### Code quality final check
- [ ] No magic numbers; every literal comes from the config
- [ ] Every class and non-trivial function has a `§` reference
- [ ] Every tensor operation has a shape comment
- [ ] Every UNSPECIFIED item has an `[UNSPECIFIED]` comment with Using and Alternatives
- [ ] No dead code
- [ ] No relative imports
- [ ] Type hints on all signatures
- [ ] `forward()` follows the paper's order
- [ ] Every config parameter has a citation comment
- [ ] REPRODUCTION_NOTES.md covers every ambiguity from Stage 3

### What NOT to generate
- Reimplementations of standard components the paper references but does not describe (import or note the dependency).
- Distributed training, checkpointing, experiment tracking, logging infrastructure (unless that is the contribution).
- Baselines or comparison methods.
- Downloaded or embedded datasets.
- Unit tests (the walkthrough is the verification layer).
- CLI argument parsing beyond loading a config file.
- Visualisation code (unless visualisation is the contribution).
- `if __name__ == "__main__"` blocks with complex logic.

## Stage 5: Walkthrough notebook

### Cell pattern for each component
1. Markdown: heading with section, the exact quote, and the equation.

   ```markdown
   ## Multi-Head Attention (§3.2)

   > "An attention function can be described as mapping a query and a set of key-value
   > pairs to an output..."
   > — §3.2, Attention Is All You Need

   **Equation 1:**
   $$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
   ```
2. Code: the full class or function from `src/`, written inline.
3. Sanity check:

   ```python
   config = ModelConfig(d_model=64, n_heads=4)  # toy dimensions for CPU
   attn = MultiHeadAttention(config)
   batch, seq_len = 2, 10
   x = torch.randn(batch, seq_len, config.d_model)
   output = attn(x)
   assert output.shape == (batch, seq_len, config.d_model), f"Expected (2, 10, 64), got {output.shape}"
   print(f"OK MultiHeadAttention: input {x.shape} -> output {output.shape}")
   ```

### Required sections
1. Setup and imports, with tiny sizes (`BATCH_SIZE = 2`, `SEQ_LEN = 16`, `D_MODEL = 64  # paper uses 512`) and the sentence explaining why they are small.
2. Configuration: the dataclass with citations, instantiated with toy sizes.
3. One section per component, in the paper's order (quote → code → check), then the composed model.
4. Full model: forward pass on random input, assert the output shape, print the parameter count (`sum(p.numel() for p in model.parameters())`).
5. Loss (if in scope): quote → code → loss on random predictions.
6. Training step (if in scope):

   ```python
   optimizer = torch.optim.Adam(model.parameters(), lr=1e-4)
   loss = loss_fn(output, target)
   loss.backward()
   optimizer.step()
   for name, param in model.named_parameters():
       if param.grad is None:
           print(f"WARNING no gradient for: {name}")
       else:
           print(f"OK {name}: grad norm = {param.grad.norm():.4f}")
   ```
7. Common pitfalls (markdown), specific to this paper, each with its section. Example for the Transformer: pre-norm vs post-norm; scale by √d_k not √d_model; position index off-by-one in sinusoidal encodings; label smoothing as defined in the paper vs PyTorch's built-in; the exact warmup formula.

### Rules
1. Everything runs on CPU with tiny dimensions.
2. No external data: random tensors only.
3. No training to convergence: shapes, gradients and basic numerics only.
4. Each section readable on its own (imports may be at the top).
5. Markdown cells quote the paper exactly, with section references.
6. Sanity checks are assertions, not just prints.
7. Use the paper's variable names.

### Mode differences
- minimal: as above.
- educational: a Background cell before each component (what is attention? what is a residual connection?), a "What would happen if..." cell after each check (remove the scale factor; switch to post-norm), and a Further reading cell at the end; also `PAPER_GUIDE.md` walking through the paper section by section.
- full: adds a data-loading example with mock data, a complete training loop for 3 to 5 steps, and metrics on random predictions.

### Self-check
- [ ] Every cell runs top to bottom without errors (or, if not run here, the student is asked to run it)
- [ ] All assertions pass
- [ ] Every relevant paper section is quoted
- [ ] Toy dimensions throughout
- [ ] A genuinely useful Common pitfalls section
- [ ] No external data or GPU needed
