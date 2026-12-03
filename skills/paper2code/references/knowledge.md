# Knowledge base: components, recipes, losses and translation mistakes

Use this to choose reasonable defaults and spot traps. It never turns an UNSPECIFIED item into a SPECIFIED one: if the paper does not state it, it is still flagged.

## Transformer components

### Multi-head attention

```python
class MultiHeadAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, dropout: float = 0.0, bias: bool = True):
        super().__init__()
        assert d_model % n_heads == 0, "d_model must be divisible by n_heads"
        self.d_model, self.n_heads = d_model, n_heads
        self.d_k = d_model // n_heads  # head dimension
        self.W_q = nn.Linear(d_model, d_model, bias=bias)
        self.W_k = nn.Linear(d_model, d_model, bias=bias)
        self.W_v = nn.Linear(d_model, d_model, bias=bias)
        self.W_o = nn.Linear(d_model, d_model, bias=bias)
        self.dropout = nn.Dropout(dropout)

    def forward(self, query: torch.Tensor, key: torch.Tensor, value: torch.Tensor,
                mask: Optional[torch.Tensor] = None) -> torch.Tensor:
        b = query.size(0)
        # (batch, seq, d_model) -> (batch, n_heads, seq, d_k)
        q = self.W_q(query).view(b, -1, self.n_heads, self.d_k).transpose(1, 2)
        k = self.W_k(key).view(b, -1, self.n_heads, self.d_k).transpose(1, 2)
        v = self.W_v(value).view(b, -1, self.n_heads, self.d_k).transpose(1, 2)
        scores = torch.matmul(q, k.transpose(-2, -1)) / math.sqrt(self.d_k)  # (batch, n_heads, seq_q, seq_k)
        if mask is not None:
            scores = scores.masked_fill(mask == 0, float('-inf'))
        attn = self.dropout(F.softmax(scores, dim=-1))  # (batch, n_heads, seq_q, seq_k)
        context = torch.matmul(attn, v)  # (batch, n_heads, seq_q, d_k)
        context = context.transpose(1, 2).contiguous().view(b, -1, self.d_model)  # (batch, seq_q, d_model)
        return self.W_o(context)
```

Common mistakes:
1. Scaling by √d_model instead of √d_k (d_k = d_model / n_heads). The single most common mistake.
2. Mask convention: additive (−inf or −1e9 before softmax) vs multiplicative (0/1 after softmax); papers rarely say. Additive with −inf is cleaner (−1e9 can leak attention in float16).
3. Forgetting `.contiguous()` before `.view()` after a transpose (crashes).
4. Causal mask shape `(1, 1, seq, seq)`, lower-triangular = allowed; the upper triangle is masked.

```python
def create_causal_mask(seq_len: int, device: torch.device) -> torch.Tensor:
    mask = torch.tril(torch.ones(seq_len, seq_len, device=device, dtype=torch.bool))
    return mask.unsqueeze(0).unsqueeze(0)  # (1, 1, seq_len, seq_len); True = attend
```

### Positional encodings

Sinusoidal (Vaswani et al. 2017): PE(pos, 2i) = sin(pos / 10000^(2i/d_model)), PE(pos, 2i+1) = cos(...).

```python
class SinusoidalPositionalEncoding(nn.Module):
    def __init__(self, d_model: int, max_len: int = 5000, dropout: float = 0.0):
        super().__init__()
        self.dropout = nn.Dropout(dropout)
        pe = torch.zeros(max_len, d_model)
        position = torch.arange(0, max_len).unsqueeze(1).float()  # (max_len, 1)
        div_term = torch.exp(torch.arange(0, d_model, 2).float() * (-math.log(10000.0) / d_model))
        pe[:, 0::2] = torch.sin(position * div_term)
        pe[:, 1::2] = torch.cos(position * div_term)
        self.register_buffer('pe', pe.unsqueeze(0))  # (1, max_len, d_model)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.dropout(x + self.pe[:, :x.size(1)])  # (batch, seq_len, d_model)
```

Mistakes: `arange(0, d_model)` instead of step 2 for `div_term`; positions not starting at 0; not using `register_buffer`.

Learned positional embeddings: `nn.Embedding(max_len, d_model)` indexed by `torch.arange(seq_len)` and added to the token embeddings.

RoPE (Su et al. 2021): applied to Q and K of each head after projection and before the dot product, **not** added to the embeddings.

```python
class RotaryPositionalEmbedding(nn.Module):
    def __init__(self, d_head: int, max_len: int = 8192, base: float = 10000.0):
        super().__init__()
        self.register_buffer('inv_freq', 1.0 / (base ** (torch.arange(0, d_head, 2).float() / d_head)))

    def forward(self, x: torch.Tensor, seq_len: int) -> Tuple[torch.Tensor, torch.Tensor]:
        t = torch.arange(seq_len, device=x.device).float()
        freqs = torch.outer(t, self.inv_freq)  # (seq_len, d_head/2)
        emb = torch.cat([freqs, freqs], dim=-1)  # (seq_len, d_head)
        return emb.cos(), emb.sin()

def apply_rotary_emb(x: torch.Tensor, cos: torch.Tensor, sin: torch.Tensor) -> torch.Tensor:
    # x: (batch, n_heads, seq_len, d_head)
    h = x.shape[-1] // 2
    x1, x2 = x[..., :h], x[..., h:]
    return torch.cat([x1 * cos[..., :h] - x2 * sin[..., :h],
                      x2 * cos[..., h:] + x1 * sin[..., h:]], dim=-1)
```

ALiBi (Press et al. 2022): no positional embedding; a linear bias added to the attention scores, slope for head i = 2^(−8i/n_heads):

```python
def get_alibi_slopes(n_heads: int) -> torch.Tensor:
    ratio = 2 ** (-8 / n_heads)
    return torch.tensor([ratio ** i for i in range(1, n_heads + 1)])  # (n_heads,)

def apply_alibi(scores: torch.Tensor, slopes: torch.Tensor) -> torch.Tensor:
    # scores: (batch, n_heads, seq_q, seq_k)
    sq, sk = scores.size(-2), scores.size(-1)
    pos = torch.arange(sk, device=scores.device).unsqueeze(0) - torch.arange(sq, device=scores.device).unsqueeze(1)
    bias = slopes.view(-1, 1, 1) * pos.unsqueeze(0)  # (n_heads, seq_q, seq_k)
    return scores + bias.unsqueeze(0)
```

### Normalisation: pre-norm vs post-norm (matters enormously)

```python
x = self.norm(x + self.sublayer(x))   # post-norm (original Transformer)
x = x + self.sublayer(self.norm(x))   # pre-norm (GPT-2 and most modern models)
```

Post-norm needs warmup and careful initialisation; pre-norm is more stable at depth; they are not interchangeable. Many papers draw post-norm in figures but train pre-norm: always check.

RMSNorm (Zhang & Sennrich 2019; LLaMA, T5): no centring, no bias.

```python
class RMSNorm(nn.Module):
    def __init__(self, d_model: int, eps: float = 1e-6):
        super().__init__()
        self.weight = nn.Parameter(torch.ones(d_model))
        self.eps = eps
    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return x / torch.sqrt(torch.mean(x ** 2, dim=-1, keepdim=True) + self.eps) * self.weight
```

### Feed-forward

Standard: FFN(x) = W₂ · act(W₁x + b₁) + b₂, `(batch, seq, d_model) -> (batch, seq, d_ff) -> (batch, seq, d_model)`, with the activation configurable (relu, gelu, silu).

SwiGLU (Shazeer 2020; LLaMA, PaLM): three weight matrices, which changes the parameter count:

```python
class SwiGLU(nn.Module):
    def __init__(self, d_model: int, d_ff: int):
        super().__init__()
        self.w1 = nn.Linear(d_model, d_ff, bias=False)
        self.w2 = nn.Linear(d_ff, d_model, bias=False)
        self.w3 = nn.Linear(d_model, d_ff, bias=False)
    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.w2(F.silu(self.w1(x)) * self.w3(x))
```

### Embeddings and weight tying
Vaswani et al. §3.4 multiply embeddings by √d_model. Weight tying (Press & Wolf 2017): the output projection reuses the embedding matrix, `F.linear(x, token_emb.weight)`. Many papers tie weights without saying so: if your parameter count is higher than the paper's, tying may be missing.

### Transformer blocks

```python
# Post-norm
x = self.norm1(x + self.dropout1(self.attn(x, x, x, mask)))
x = self.norm2(x + self.dropout2(self.ff(x)))
# Pre-norm (the residual adds the un-normalised input)
h = self.norm1(x)
x = x + self.dropout1(self.attn(h, h, h, mask))
x = x + self.dropout2(self.ff(self.norm2(x)))
```

## Training recipes

### Optimisers
- Adam (Kingma & Ba 2014) defaults β₁=0.9, β₂=0.999, ε=1e-8 (PyTorch matches). Transformers often β₂=0.98, some NLP 0.95; ε 1e-6 (BERT), 1e-9 (Vaswani). "We use Adam" does not mean defaults.
- AdamW (Loshchilov & Hutter 2019) is not Adam + L2: `torch.optim.Adam(..., weight_decay=0.01)` is L2 (wrong if the paper says AdamW or decoupled decay); use `torch.optim.AdamW`.
- Weight decay is usually not applied to biases and norm parameters; if the paper does not say, do it and tag `[ASSUMPTION]`:

```python
no_decay = ['bias', 'LayerNorm.weight', 'LayerNorm.bias']
param_groups = [
    {'params': [p for n, p in model.named_parameters() if not any(nd in n for nd in no_decay)],
     'weight_decay': config.weight_decay},
    {'params': [p for n, p in model.named_parameters() if any(nd in n for nd in no_decay)],
     'weight_decay': 0.0},
]
optimizer = torch.optim.AdamW(param_groups, lr=config.lr)
```

- SGD with momentum (vision): momentum 0.9, weight decay 1e-4 common; Nesterov often unstated.

### Learning-rate schedules (all per-step `LambdaLR`)

```python
def warmup_constant(step):            # linear warmup then constant
    return step / warmup_steps if step < warmup_steps else 1.0

def warmup_linear(step):              # linear warmup then linear decay
    if step < warmup_steps: return step / warmup_steps
    return max(0.0, (total_steps - step) / (total_steps - warmup_steps))

def warmup_cosine(step, min_lr_ratio=0.0):   # very common
    if step < warmup_steps: return step / warmup_steps
    progress = (step - warmup_steps) / (total_steps - warmup_steps)
    return min_lr_ratio + (1 - min_lr_ratio) * 0.5 * (1 + math.cos(math.pi * progress))

def transformer_schedule(step):       # Vaswani et al.: lr = d_model^-0.5 * min(step^-0.5, step * warmup^-1.5)
    step = max(step, 1)
    return d_model ** -0.5 * min(step ** -0.5, step * warmup_steps ** -1.5)
```

The Transformer schedule computes the LR itself (set the optimiser's base LR to 1.0). "Following Vaswani et al. for the learning rate" means this formula.

### Batch size semantics
"Batch size 256" can be per-GPU, global, or effective after gradient accumulation. Clues: "per-GPU"/"micro-batch" vs "total"/"effective"; number of GPUs; accumulation steps. If unclear, PARTIALLY_SPECIFIED. Linear scaling rule (Goyal et al. 2017) for SGD: lr × B′/B; for Adam often lr × √(B′/B). Flag any change of batch size from the paper.

### Gradient clipping
`clip_grad_norm_(model.parameters(), max_norm=1.0)` after `backward()` and before `step()`. Common values 1.0, 0.5 (some NLP), 5.0 (some RL). "Gradient clipping" without a value is UNSPECIFIED. `clip_grad_value_` clips each element and is different.

### Mixed precision
FP16 needs loss scaling (`torch.amp.GradScaler`); BF16 does not. Softmax, norms and losses are kept in FP32 by autocast. "Mixed precision" without FP16/BF16 is PARTIALLY_SPECIFIED.

### EMA of weights
`shadow = decay * shadow + (1 - decay) * param` after each step; evaluate with the shadow weights. Common decays: 0.9999 (DDPM, DDIM), 0.999 (some GANs), 0.99. "EMA" without a decay is UNSPECIFIED.

### Typical recipes by domain (guidelines, not specifications)
- GPT-style language models: AdamW β=(0.9, 0.95), ε=1e-8, weight decay 0.1 (not biases/norms), warmup + cosine, clip 1.0, batch often given in tokens.
- ViT-style: AdamW β=(0.9, 0.999), weight decay 0.05 to 0.3, warmup 5 to 10 epochs + cosine, RandAugment/Mixup/CutMix/random erasing, label smoothing 0.1.
- DDPM-style diffusion: Adam, constant LR 1e-4 or 2e-4, often no warmup, EMA 0.9999, clipping sometimes.
- SimCLR-style contrastive: SGD momentum 0.9 or LARS, 10-epoch warmup + cosine, weight decay 1e-6, very large batches (4096+), temperature 0.1 or 0.5.

## Loss functions

### Cross-entropy
`nn.CrossEntropyLoss` takes **logits** and class indices (not probabilities, not one-hot); it applies log-softmax internally. Passing softmax outputs is a double softmax.

Label smoothing comes in two variants. Uniform over all C classes (Szegedy et al. 2016's q′ = (1−ε)·one-hot + ε/C, and PyTorch's `nn.CrossEntropyLoss(label_smoothing=ε)`): the correct class gets 1−ε+ε/C, every class ε/C. Some papers instead spread ε over the incorrect classes only (correct class exactly 1−ε, others ε/(C−1)). The difference is negligible for large vocabularies and noticeable for ~10 classes, so check which formula the paper writes. The uniform version written out:

```python
def label_smoothed_cross_entropy(logits: torch.Tensor, targets: torch.Tensor, smoothing: float = 0.1) -> torch.Tensor:
    log_probs = F.log_softmax(logits, dim=-1)                                     # (batch, C)
    nll = -log_probs.gather(dim=-1, index=targets.unsqueeze(-1)).squeeze(-1)      # (batch,)
    smooth = -log_probs.mean(dim=-1)                                              # uniform over all classes
    return ((1.0 - smoothing) * nll + smoothing * smooth).mean()
```

If the paper's formula spreads ε over the incorrect classes only, implement that formula and cite it.

### Contrastive: NT-Xent / InfoNCE (SimCLR)

```python
def nt_xent_loss(z_i: torch.Tensor, z_j: torch.Tensor, temperature: float = 0.5) -> torch.Tensor:
    n = z_i.size(0)
    z = torch.cat([F.normalize(z_i, dim=-1), F.normalize(z_j, dim=-1)], dim=0)  # (2n, d)
    sim = z @ z.T / temperature                                                  # (2n, 2n)
    sim = sim.masked_fill(torch.eye(2 * n, dtype=torch.bool, device=z.device), float('-inf'))
    labels = torch.cat([torch.arange(n, 2 * n), torch.arange(0, n)]).to(z.device)
    return F.cross_entropy(sim, labels)
```

Temperature matters a lot (SimCLR τ=0.5 in the paper; CLIP learns τ, initialised to 0.07). Forgetting to normalise makes the similarity unbounded and training unstable.

Triplet loss: `relu(d(a, p) − d(a, n) + margin).mean()` with `F.pairwise_distance`.

### Diffusion (DDPM, Ho et al. 2020, L_simple, Eq. 14)
x_t = √ᾱ_t · x₀ + √(1−ᾱ_t) · ε; the model predicts ε; loss = MSE(ε_θ(x_t, t), ε).

```python
def linear_noise_schedule(timesteps: int, beta_start: float = 1e-4, beta_end: float = 0.02) -> dict:
    betas = torch.linspace(beta_start, beta_end, timesteps)
    alphas = 1.0 - betas
    alphas_cumprod = torch.cumprod(alphas, dim=0)
    return {'betas': betas, 'alphas': alphas, 'alphas_cumprod': alphas_cumprod,
            'sqrt_alphas_cumprod': torch.sqrt(alphas_cumprod),
            'sqrt_one_minus_alphas_cumprod': torch.sqrt(1.0 - alphas_cumprod)}

def ddpm_loss(model: nn.Module, x_0: torch.Tensor, sched: dict) -> torch.Tensor:
    t = torch.randint(0, len(sched['betas']), (x_0.size(0),), device=x_0.device)
    noise = torch.randn_like(x_0)
    a = sched['alphas_cumprod'].to(x_0.device)[t].view(-1, 1, 1, 1)   # (batch, 1, 1, 1)
    x_t = torch.sqrt(a) * x_0 + torch.sqrt(1 - a) * noise
    return F.mse_loss(model(x_t, t), noise)
```

Mistakes: `t` shape for broadcasting; DDPM uses T=1000, β from 1e-4 to 0.02; the simplified loss predicts noise, not x₀; check √(1−ᾱ) at the boundaries.

### VAE ELBO
Loss = reconstruction + β·KL, with KL(N(μ,σ²)‖N(0,1)) = −0.5 Σ(1 + log σ² − μ² − σ²). Traps: BCE (images in [0,1]) vs MSE, often unstated; `sum` vs `mean` reduction changes the balance of the two terms; β=1 is the standard VAE (flag if unstated); KL must come out positive.

### Numerical stability
- `torch.logsumexp(x, dim=-1)`, never `log(sum(exp(x)))`.
- A hand-written softmax subtracts the max first (`F.softmax` already does).
- Epsilon in denominators (`x / (x.norm(dim=-1, keepdim=True) + 1e-8)`), matching the paper if stated.
- Work in log space (`log_softmax`) rather than `log(probs.clamp(min=1e-8))`.

## Paper-to-code translation mistakes (code runs, but implements something else)

### Notation
- BatchNorm momentum: PyTorch `momentum=x` ≈ TensorFlow `momentum=1−x`. Momentum given without a framework convention is PARTIALLY_SPECIFIED; check the official code's framework.
- Dropout: drop vs keep probability (Srivastava et al. 2014 use keep probability; most post-2018 papers use drop).
- "Same" padding: `padding = kernel_size // 2` or `padding='same'`; even kernels need asymmetric padding (`F.pad`).
- Image layout: PyTorch NCHW vs TensorFlow NHWC; every conv, pool, norm and reshape must account for it when porting.

### Activations
- GELU exact (`nn.GELU()`) vs tanh approximation (`nn.GELU(approximate='tanh')`, used in GPT-2 and BERT).
- Swish with trainable β vs SiLU (β=1); "Swish" without β → use SiLU and flag.
- Leaky ReLU slope: 0.01 default, GANs often 0.2.

### Initialisation
- Xavier uniform vs normal differ; "Xavier" alone is ambiguous.
- Kaiming `mode='fan_in'` (PyTorch default) vs `fan_out`.
- PyTorch defaults: Linear and Conv Kaiming uniform (fan_in); Embedding N(0,1); LayerNorm/BatchNorm weight 1, bias 0.

### Shapes
- `view()` needs contiguous memory (after `transpose`/`permute` use `.contiguous()` or `reshape()`).
- einsum: `'bij,bjk->bik'` = batched matmul; `'bhqd,bhkd->bhqk'` = attention scores; prefer `@` for standard cases (faster).

### Losses
- Logits vs probabilities (see above).
- MSE reduction: PyTorch `mean` averages over all elements; check whether the paper's equation has 1/N or Σ.
- KL direction: KL(P‖Q) ≠ KL(Q‖P) (mode-covering vs mode-seeking). `nn.KLDivLoss(reduction='batchmean')(log_probs_pred, probs_target)` computes KL(target‖pred) and needs **log**-probabilities as input.

### Training loop
- `optimizer.zero_grad()` before the forward pass (or `set_to_none=True`).
- Per-step schedulers (warmup schedules) call `scheduler.step()` every step; per-epoch ones (StepLR, ReduceLROnPlateau) every epoch.
- Gradient accumulation: divide the loss by the number of accumulation steps, step the optimiser every k micro-batches.

### Evaluation
- BLEU: sacreBLEU (reproducible) vs NLTK (needs pre-tokenised input) vs the deprecated torchtext version; differences of 1 to 2 points.
- FID: must use the same Inception v3 weights (TF weights by default; PyTorch ports differ slightly); sample count matters; the `clean-fid` package is the recommended implementation.
- Top-k accuracy:

```python
def topk_accuracy(output: torch.Tensor, target: torch.Tensor, k: int = 5) -> float:
    _, pred = output.topk(k, dim=-1)                       # (batch, k)
    return pred.eq(target.unsqueeze(-1)).any(dim=-1).float().mean().item()
```

### Miscellaneous
- `model.eval()` before evaluation (turns off dropout, uses BatchNorm running stats); `model.train()` for training. Forgetting it is a classic cause of poor evaluation numbers.
- `torch.no_grad()` or `torch.inference_mode()` for evaluation.
- Seeds when the paper averages over several runs: `torch.manual_seed`, `torch.cuda.manual_seed_all`, `np.random.seed`, `random.seed`, plus `torch.backends.cudnn.deterministic = True` and `benchmark = False` (slower).
