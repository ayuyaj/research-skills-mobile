# Colab Sketches

Short starting points for Google Colab (colab.research.google.com), which runs in a phone or computer browser with nothing installed. Choose Runtime, Change runtime type, GPU when available; GPT-2 small also runs on CPU. Each sketch uses GPT-2 small so it fits free Colab; Claude adapts the model name, prompts, layers and metric to the student's study and reminds them that library APIs change between versions (paste any error back).

Always: fix random seeds, keep a list of every prompt used, run the control, and paste the printed results back for interpretation. Never present the toy prompts here as findings.

## 0. Setup cell

```python
!pip install -q transformer_lens
import torch
from transformer_lens import HookedTransformer, utils
torch.set_grad_enabled(False)
device = "cuda" if torch.cuda.is_available() else "cpu"
model = HookedTransformer.from_pretrained("gpt2-small", device=device)
```

## 1. Logit lens (vocabulary projection, residual stream)

Where does the answer first become readable?

```python
prompt = "The Eiffel Tower is located in the city of"
answer = " Paris"
tokens = model.to_tokens(prompt)
ans_id = model.to_single_token(answer)
_, cache = model.run_with_cache(tokens)

for layer in range(model.cfg.n_layers):
    resid = cache["resid_post", layer]                 # [batch, pos, d_model]
    logits = model.unembed(model.ln_final(resid))      # project through final norm + W_U
    probs = logits[0, -1].softmax(-1)
    rank = (probs > probs[ans_id]).sum().item()
    top = model.to_string(probs.argmax())
    print(f"layer {layer:2d}  p(answer)={probs[ans_id]:.3f}  rank={rank:5d}  top={top!r}")
```

Interpretation: the layer where the rank drops sharply is a candidate; early-layer noise is expected with the plain logit lens.

## 2. Activation patching (causal attribution) on indirect object identification

```python
clean = "When Mary and John went to the store, John gave a drink to"
corrupt = "When Mary and John went to the store, Mary gave a drink to"
right, wrong = model.to_single_token(" Mary"), model.to_single_token(" John")
clean_toks, corrupt_toks = model.to_tokens(clean), model.to_tokens(corrupt)
assert clean_toks.shape == corrupt_toks.shape, "prompts must have equal token length"

def logit_diff(logits):
    return (logits[0, -1, right] - logits[0, -1, wrong]).item()

clean_logits, clean_cache = model.run_with_cache(clean_toks)
corrupt_logits = model(corrupt_toks)
clean_ld, corrupt_ld = logit_diff(clean_logits), logit_diff(corrupt_logits)
print("clean", clean_ld, "corrupted", corrupt_ld)

n_layers, n_pos = model.cfg.n_layers, clean_toks.shape[1]
effect = torch.zeros(n_layers, n_pos)
for layer in range(n_layers):
    name = utils.get_act_name("resid_pre", layer)
    for pos in range(n_pos):
        def hook(act, hook, pos=pos):
            act[:, pos, :] = clean_cache[name][:, pos, :]   # denoising: clean into corrupted
            return act
        patched = model.run_with_hooks(corrupt_toks, fwd_hooks=[(name, hook)])
        effect[layer, pos] = (logit_diff(patched) - corrupt_ld) / (clean_ld - corrupt_ld)

import matplotlib.pyplot as plt
plt.imshow(effect, cmap="RdBu_r", vmin=-1, vmax=1, aspect="auto")
plt.yticks(range(n_layers)); plt.xticks(range(n_pos), model.to_str_tokens(clean_toks), rotation=90)
plt.colorbar(label="normalized effect"); plt.ylabel("layer"); plt.show()
```

Extend to many prompt pairs (different names and places) and average; patch `attn_out` or `mlp_out` instead of `resid_pre` to separate sublayers; add a control by patching from an unrelated prompt.

## 3. Gradient × input token saliency (gradient detection)

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("gpt2")
lm = AutoModelForCausalLM.from_pretrained("gpt2").eval()
with torch.enable_grad():
    ids = tok("The Eiffel Tower is located in the city of", return_tensors="pt").input_ids
    emb = lm.get_input_embeddings()(ids).detach().requires_grad_(True)
    out = lm(inputs_embeds=emb)
    target = out.logits[0, -1, tok.encode(" Paris")[0]]
    target.backward()
score = (emb.grad * emb).sum(-1)[0]          # gradient x input per token
for t, s in zip(tok.convert_ids_to_tokens(ids[0]), score.tolist()):
    print(f"{t!r:>12} {s:+.3f}")
```

Treat the ranking as a screen; confirm top tokens or layers with patching.

## 4. Linear probe across layers (probing)

```python
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
import numpy as np

# Replace with the student's labelled sentences (at least a few hundred for a real study)
texts = ["I loved this film", "What a wonderful day", "This was terrible", "I hated the ending"]
labels = np.array([1, 1, 0, 0])

feats = {l: [] for l in range(model.cfg.n_layers)}
for t in texts:
    _, c = model.run_with_cache(model.to_tokens(t))
    for l in feats:
        feats[l].append(c["resid_post", l][0, -1].cpu().numpy())   # last-token position

idx_train, idx_test = train_test_split(np.arange(len(texts)), test_size=0.3, random_state=0, stratify=labels)
rng = np.random.default_rng(0)
for l, X in feats.items():
    X = np.array(X)
    real = LogisticRegression(max_iter=1000).fit(X[idx_train], labels[idx_train]).score(X[idx_test], labels[idx_test])
    shuffled = rng.permutation(labels)                               # control: shuffled labels
    ctrl = LogisticRegression(max_iter=1000).fit(X[idx_train], shuffled[idx_train]).score(X[idx_test], shuffled[idx_test])
    print(f"layer {l:2d}  probe acc {real:.2f}  control {ctrl:.2f}")
```

Split by sentence (as here), report the majority-class baseline, and remember: decodable is not the same as used.

## 5. Steering vector by contrastive mean difference (representation analysis)

```python
layer = 6
name = utils.get_act_name("resid_pre", layer)
pos_prompts = ["I feel so happy and grateful", "This is the best day ever"]
neg_prompts = ["I feel so sad and hopeless", "This is the worst day ever"]

def mean_last(prompts):
    acts = [model.run_with_cache(model.to_tokens(p))[1][name][0, -1] for p in prompts]
    return torch.stack(acts).mean(0)

vec = mean_last(pos_prompts) - mean_last(neg_prompts)
vec = vec / vec.norm()
scale = model.run_with_cache(model.to_tokens("I went outside"))[1][name][0].norm(dim=-1).mean()  # typical residual norm

def make_hook(alpha):
    def hook(act, hook):
        return act + alpha * scale * vec        # add to every position
    return hook

for alpha in [0, 1, 2, 4, 8]:                   # geometric sweep; also try a random vector as control
    with model.hooks(fwd_hooks=[(name, make_hook(alpha / 10))]):
        print(alpha, model.generate("I went outside and", max_new_tokens=20, verbose=False))
```

Log a target metric and a fluency metric (for example perplexity on neutral text) at each strength; pick the smallest strength that works. Real studies use many contrastive pairs and held-out test prompts.

## 6. Pre-trained SAE features (feature dictionary learning)

```python
!pip install -q sae-lens
from sae_lens import SAE
loaded = SAE.from_pretrained(release="gpt2-small-res-jb", sae_id="blocks.8.hook_resid_pre", device=device)
sae = loaded[0] if isinstance(loaded, tuple) else loaded     # older versions return a tuple

_, cache = model.run_with_cache(model.to_tokens("The Eiffel Tower is located in the city of"))
acts = cache["blocks.8.hook_resid_pre"]
f = sae.encode(acts)                                          # [batch, pos, n_features]
vals, ids = f[0, -1].topk(10)
print("top features at last token:", list(zip(ids.tolist(), [round(v, 2) for v in vals.tolist()])))
recon = sae.decode(f)
print("fraction of variance explained:",
      1 - ((recon - acts) ** 2).sum().item() / ((acts - acts.mean(1, keepdim=True)) ** 2).sum().item())
```

Look up feature IDs on Neuronpedia (gpt2-small, the same SAE release) to read their descriptions; confirm any claim by clamping the feature (encode, scale, decode) and measuring the output change.

## 7. SHAP on a tabular model (input attribution, no GPU)

```python
!pip install -q shap
import shap
from sklearn.datasets import load_diabetes
from sklearn.ensemble import RandomForestRegressor
X, y = load_diabetes(return_X_y=True, as_frame=True)
rf = RandomForestRegressor(n_estimators=200, random_state=0).fit(X, y)
explainer = shap.TreeExplainer(rf)
sv = explainer(X)
print("additivity check:", float(sv.base_values[0] + sv.values[0].sum()), "vs", float(rf.predict(X.iloc[[0]])[0]))
shap.plots.waterfall(sv[0])     # one prediction
shap.plots.beeswarm(sv)          # global view
```

Report the explained output scale and the background data; values describe the model, not real-world causes.

## Reading results back

Ask the student to paste: the printed numbers, the plot (screenshot), the exact prompts, the model and library versions (`import transformer_lens, sae_lens; print(transformer_lens.__version__)`), and any error. Then fill the result-interpretation table from the main skill file.
