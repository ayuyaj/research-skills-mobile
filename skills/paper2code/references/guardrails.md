# Guardrails (always active)

## 1. Hallucination prevention (the most important)

The most dangerous failure is **confident invention**: code that looks plausible but implements details the paper never specified, without saying so.

### The bright line rule
If a detail is not explicitly stated in the paper text, the appendix, the paper's official repository, or a well-known replication paper, it is **UNSPECIFIED**. Not "probably this", not "standard practice", not "everyone uses".

### What counts as stated

Counts as SPECIFIED:
- a direct statement ("we use d_model = 512");
- a table entry (Table 3: "learning rate: 3e-4");
- an equation (Eq. 4 defines the loss; specified for the equation, not for implementation details like numerical precision);
- an Algorithm box (Algorithm 1, lines 3 to 5);
- a footnote ("we clip gradients at 1.0");
- an appendix table.

Does NOT count:
- "We use standard optimization" → UNSPECIFIED (which optimiser? which settings?)
- "Following prior work [23]" → PARTIALLY_SPECIFIED (look up [23] and report it, or flag it)
- "We use Adam" → PARTIALLY_SPECIFIED (β₁, β₂, ε?)
- "Similar architecture to [X]" → PARTIALLY_SPECIFIED (similar is not identical)
- "Standard hyperparameters", "default settings" → UNSPECIFIED (whose defaults? PyTorch and TensorFlow differ)
- Descriptions of other people's methods in related work → not a specification of this paper
- Blog posts, tweets, talks by the authors → not peer reviewed; supplementary only

### The UNSPECIFIED comment protocol
Three parts, always:

```python
# [UNSPECIFIED] Paper does not state the activation function in the feed-forward network
# Using: GELU (most common in recent Transformer implementations)
# Alternatives: ReLU (original Transformer), SiLU/Swish (LLaMA, PaLM)
self.activation = nn.GELU()
```

Never just `self.activation = nn.GELU()  # standard choice`; that hides the gap.

### Equations are ground truth
If prose and equation conflict, implement the equation and flag the difference, even when the equation is clearly a typo (then also say what the authors probably meant):

```python
# §3.2, Eq. 4 — loss = -log(exp(sim(z_i, z_j)/τ) / Σ_k exp(sim(z_i, z_k)/τ))
# NOTE: prose in §3.2 says "we average over all positive pairs" but Eq. 4 sums.
# We implement Eq. 4 as written.
```

### The "standard" trap

| Paper says | What to do |
|---|---|
| "standard transformer" | Which one? Pre- or post-norm? How many layers? UNSPECIFIED unless a specific architecture is cited |
| "standard augmentation" | Which augmentations, crop size, flip probability, jitter? UNSPECIFIED |
| "standard preprocessing" | Which tokeniser, normalisation, sequence length? UNSPECIFIED |
| "standard evaluation" | Which metric implementation and post-processing? UNSPECIFIED |
| "we follow standard practice" | Means nothing. UNSPECIFIED |

### The number precision trap
Use the paper's numbers exactly (512 stays 512; 0.9 stays 0.9; 100k steps stays 100000). Any deviation is flagged:

```python
# §5.2 states d_model = 512; this walkthrough uses d_model = 64 to run on a CPU
# Set d_model = 512 for actual reproduction
```

### The initialisation trap
Rarely specified, but matters a lot:

```python
# [UNSPECIFIED] Paper does not describe weight initialization
# Using: PyTorch defaults (Kaiming uniform for Linear, normal for Embedding)
# Alternatives: Xavier uniform (common for Transformers), normal with std=0.02
# NOTE: initialization can strongly affect training stability and convergence
```

If the paper does specify it, implement it exactly and cite the section.

### The framework translation trap
- BatchNorm momentum: PyTorch `momentum=0.1` means `running = (1 - 0.1) * running + 0.1 * batch`; TensorFlow uses the opposite convention, so PyTorch `momentum=x` ≈ TensorFlow `momentum=1-x`. Always clarify which convention the paper uses.
- Dropout: "dropout 0.1" almost always means drop probability 0.1 (PyTorch `nn.Dropout(p=0.1)`); older papers sometimes give keep probability.
- LayerNorm epsilon: PyTorch 1e-5, many papers 1e-6, some 1e-8; flag as UNSPECIFIED.

### The "we found" trap
"We found X works better" is an empirical observation for their setup. Implementing X as the default is an `[ASSUMPTION]`, not SPECIFIED.

### Prohibited phrases in generated code comments
"standard practice" (without saying which), "as usual", "obviously", "typically" (without a citation), "it's well known that" (without a citation), "for simplicity" (as a reason to deviate from the paper), "should work".

### Official code
Note its URL in REPRODUCTION_NOTES.md. Use it to resolve gaps, tagged `[FROM_OFFICIAL_CODE]` (not SPECIFIED) with a link to the exact line. It may differ from the paper. Do not copy-paste it; understand the choice and implement it with a citation.

### Self-audit questions
1. If I removed all my `[UNSPECIFIED]` comments, would a reader think the paper specified everything? If so, flags are missing.
2. Did I add any detail from my own ML knowledge without checking the paper? Flag it.
3. Would the authors agree the code matches their description? If unsure, add a flag.
4. Is there any number without a citation or an `[UNSPECIFIED]` note? Fix it.

## 2. Scope enforcement

### Decision tree (for every component)

```
Is this the paper's core contribution?
├── YES → ALWAYS IN SCOPE. Implement fully with citations.
└── NO →
    Does the paper describe it in detail (equations, pseudocode, Algorithm box)?
    ├── YES →
    │   Needed to understand the core contribution?
    │   ├── YES → IN SCOPE, with citations.
    │   └── NO  → OUT OF SCOPE. Note it exists; do not implement.
    └── NO →
        Does the paper point to another paper for it?
        ├── YES → REFERENCE ONLY. Import or note the dependency:
        │         "§X.Y — uses {component} from {reference}"
        └── NO →
            Is it a standard ML component (optimiser, standard layer)?
            ├── YES → USE THE FRAMEWORK'S VERSION. Do not reimplement; say which.
            └── NO  → Something the paper assumes but never explains:
                      flag it in REPRODUCTION_NOTES.md and use a reasonable default.
```

### Scope by paper type

(a) New architecture

| Component | In scope? | Notes |
|---|---|---|
| Model architecture | always | it is the contribution |
| Forward pass | always | demonstrates the architecture |
| Loss | conditional | only a custom loss |
| Training loop | minimal | one forward and backward pass |
| Data pipeline | skeleton | Dataset class with TODOs |
| Evaluation | conditional | metric code if specific metrics are reported |
| Distributed training | never | unless the architecture is about parallelism |
| Visualisation | never | unless it is the contribution |

(b) New training method or loss

| Component | In scope? | Notes |
|---|---|---|
| Model architecture | import | reference the base model |
| Loss | always | the contribution |
| Training loop and algorithm | always | follow the Algorithm box exactly |
| Data pipeline | conditional | if the method handles data specially |
| Evaluation | yes | to check the method works |
| LR schedule, optimiser | yes | usually critical |

(c) New inference technique: model imported; inference algorithm always; training never; preprocessing only if inference needs it; evaluation yes.

(d) New dataset or benchmark: dataset class, loading/preprocessing and evaluation framework always; baselines reference only; download as instructions only.

(e) Theory with experiments: experimental setup and measurement code yes; architecture and training only as the experiments require; proofs never (they are not code).

(f) System or engineering: system design always; benchmarks documented (may not be reproducible); low-level optimisations only if expressible in Python (CUDA kernels out of scope); integration code usually not.

### Mode overrides
- minimal (default): the decision tree as is; training loop only if the contribution is training; data skeleton only; no distributed training, checkpointing or logging.
- full: plus full training loop with all paper hyperparameters, data pipeline with preprocessing (the student still supplies data), evaluation pipeline, minimal checkpointing, and an LR-schedule plot.
- educational: minimal plus concept-explaining comments, an extended walkthrough with theory cells, and `PAPER_GUIDE.md`.

### Never in scope (any mode)
Baselines; ablation variants (implement the full model only); multi-GPU infrastructure (unless it is the contribution); experiment tracking (wandb, TensorBoard, MLflow); Docker; CI, linting, formatting config; unit tests; dataset downloading; pre-trained weight downloading; web interfaces, APIs or demos.

### Scope creep
Add "one more thing" only if it is (1) specified in the paper, (2) necessary for the core contribution to make sense, and (3) leaving it out would make the implementation misleading. A focused, correct core beats a sprawling implementation with guessed extras.

### Documenting scope (in REPRODUCTION_NOTES.md)

```markdown
## Scope decisions
### Implemented
- {component} — reason: {core contribution / necessary for X}
### Intentionally excluded
- {component} — reason: {baseline / standard component imported from X / not described}
### Would need for full reproduction
- {component} — what it is, where to get it, why it is not included
```

## 3. Badly written papers

Many papers are vague or inconsistent (page limits, rushed appendices). The answer is never "guess silently".

### Decision tree for an ambiguous detail

```
Stated explicitly in the paper?
├── YES → use it, cite the section.
├── PARTIALLY → partial specification protocol (below).
└── NO →
    Official code exists?
    ├── YES → use it; cite file and line; tag [FROM_OFFICIAL_CODE].
    └── NO →
        Well-known reimplementation exists?
        ├── YES → mention it in REPRODUCTION_NOTES.md; do not copy blindly
        │         (they made their own choices); tag [UNSPECIFIED] with the reference.
        └── NO →
            A "standard" choice in the field?
            ├── YES → use it; tag [UNSPECIFIED] with alternatives.
            └── NO  → write a stub with a detailed docstring of what should go there.
```

### Partial specification protocol

```python
# §4.1 — "We use the Adam optimizer"
# [PARTIALLY_SPECIFIED] Adam stated, betas and epsilon not given
# Using: β₁=0.9, β₂=0.999, ε=1e-8 (PyTorch defaults)
# Alternatives: β₁=0.9, β₂=0.98, ε=1e-9 (Vaswani et al. Transformer)
optimizer = torch.optim.Adam(model.parameters(), lr=config.lr, betas=(0.9, 0.999), eps=1e-8)
```

```python
# §3.3 — "We use dropout for regularization"
# [PARTIALLY_SPECIFIED] Dropout mentioned, rate not given
# Using: 0.1; placement after attention and FFN (our choice, not stated)
self.dropout = nn.Dropout(0.1)
```

```python
# §3.1 — "an architecture similar to the Transformer [Vaswani et al., 2017]"
# [PARTIALLY_SPECIFIED] "Similar" implies differences that are not stated.
# We implement the Vaswani et al. Transformer unless other sections describe changes.
```

### When the paper contradicts itself
- Figure vs text: trust the text, flag the figure (figures are often drawn early). Give the alternative in a comment, e.g. `# If reproduction fails, try post-norm: x = self.norm(x + sublayer(x))`.
- Equation vs prose: trust the equation.
- Different numbers in different places: if one is in the appendix or a hyperparameter table, use it; if both are in prose, flag both and use the one from the main experiments (usually the one paired with the best results).

### When the paper is genuinely incomplete
Missing architecture details: check official code, then well-known reimplementations (Hugging Face and similar), then implement what you can and stub the rest:

```python
def mysterious_component(x: torch.Tensor) -> torch.Tensor:
    """§3.4 — The paper describes a 'novel aggregation mechanism' without enough detail.

    What we know:
      - Input: (batch, seq_len, d_model) — from §3.3
      - Output: (batch, d_model) — inferred from §3.5, which uses the output
      - It "aggregates information across the sequence" — §3.4
    What we don't know:
      - The operation (mean pooling? attention? learned query?)
      - Whether it has parameters; whether it uses masking
    To complete it, check: the authors' official code (if released later),
    follow-up papers that reproduce this work, or contact the authors.
    """
    raise NotImplementedError(
        "Cannot implement: §3.4 does not give enough architectural detail. See docstring."
    )
```

Missing training details (for a training-method paper): implement what is specified, use the most common baseline for the rest and flag it loudly, and add a "Critical unspecified training details" section to REPRODUCTION_NOTES.md.

Missing evaluation details:

```python
# [UNSPECIFIED] Paper reports "BLEU" without saying which implementation
# Using: sacrebleu (the usual choice for reproducible BLEU)
# NOTE: BLEU implementations can differ by 1-2 points (tokenisation, smoothing)
```

### Using official code safely
Do: link the exact file and line; tag `[FROM_OFFICIAL_CODE]`; note where it differs from the paper; prefer early commits (closer to the paper). Don't: assume it is bug-free; copy its style; use code from pull requests or side branches; assume it matches the paper.

### Well-known reimplementations
Mention them in REPRODUCTION_NOTES.md rather than inline (unless resolving a specific choice); their choices are educated guesses, not specifications; use them for sanity checks, not as ground truth.

### Errata
If an erratum or a later arXiv version corrects an equation, implement the corrected version and say so:

```python
# §3.2, Eq. 4 — original has a typo: denominator should be sqrt(d_k), not d_k
# ERRATUM: corrected by the authors in arXiv v2
scores = torch.matmul(q, k.transpose(-2, -1)) / math.sqrt(self.d_k)
```

### When to give up
Signs: the core relies on something "proprietary" or "internal"; the paper reports results but not the method; it is a survey; the contribution is purely theoretical. Then: generate what you can (data loading, metrics, utilities), write REPRODUCTION_NOTES.md explaining why a full implementation is not possible, list exactly what information is missing, and **never generate a fake implementation to look complete**.
