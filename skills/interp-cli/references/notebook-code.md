# Notebook code (run elsewhere, e.g. Google Colab)

Paste these cells into a notebook in order. They use the TransformerLens library. Each analysis prints a compact table the student can copy back into the chat. Replace the example prompts with the student's own.

## Cell 1: setup

First install TransformerLens in the notebook, following the installation step in its documentation (in Colab this is one package-install line at the top of the notebook). Then:

```python
import torch, requests
from transformer_lens import HookedTransformer
try:
    from transformer_lens.utilities import get_act_name   # newer versions
except ImportError:
    from transformer_lens.utils import get_act_name       # older versions

device = "cuda" if torch.cuda.is_available() else "cpu"   # avoid "mps": may be silently wrong
torch.set_grad_enabled(False)
model = HookedTransformer.from_pretrained("gpt2", device=device)
model.eval()

def check_single_token(tok):
    ids = model.to_tokens(tok, prepend_bos=False)[0]
    print(repr(tok), "->", [model.to_string(i) for i in ids], "(OK)" if len(ids) == 1 else "(NOT a single token)")
```

## Cell 2: your experiment

```python
CLEAN   = "When John and Mary went to the store, John gave a drink to"
ANSWER  = " Mary"     # note the leading space
OTHER   = " John"
CORRUPT = "When John and Mary went to the store, Mary gave a drink to"   # minimal pair

for t in (ANSWER, OTHER):
    check_single_token(t)
print("token lengths:", model.to_tokens(CLEAN).shape[1], model.to_tokens(CORRUPT).shape[1], "(must match)")
```

## Cell 3: logit lens

```python
def logit_lens(prompt, target=None, top_k=5):
    tokens = model.to_tokens(prompt)
    _, cache = model.run_with_cache(tokens)
    accum, labels = cache.accumulated_resid(layer=-1, incl_mid=False, pos_slice=-1,
                                            apply_ln=True, return_labels=True)
    probs = (accum @ model.W_U + model.b_U).softmax(-1)[:, 0, :]
    tid = model.to_single_token(target) if target else None
    print("layer | top token | p(top) | target rank | p(target)")
    for i, row in enumerate(probs):
        p, idx = row.max(-1)
        rank = int((row > row[tid]).sum()) if tid is not None else "-"
        pt = f"{float(row[tid]):.3f}" if tid is not None else "-"
        print(f"{i:5d} | {model.to_string(idx.item())!r:12} | {float(p):.3f} | {rank} | {pt}")
    top = torch.topk(probs[-1], top_k)
    print("final top-k:", [(model.to_string(i.item()), round(float(v), 3)) for v, i in zip(top.values, top.indices)])

logit_lens(CLEAN, target=ANSWER)
```

## Cell 4: direct logit attribution (correlational)

```python
def dla(prompt, answer, other=None, top_k=10):
    tokens = model.to_tokens(prompt)
    _, cache = model.run_with_cache(tokens)
    d = model.tokens_to_residual_directions(model.to_single_token(answer))
    if other:
        d = d - model.tokens_to_residual_directions(model.to_single_token(other))
    heads, hlabels = cache.stack_head_results(layer=-1, pos_slice=-1, return_labels=True)
    heads = cache.apply_ln_to_stack(heads, layer=-1, pos_slice=-1)
    head_attr = heads[:, 0, :] @ d
    resid, rlabels = cache.decompose_resid(layer=-1, pos_slice=-1, return_labels=True, mode="mlp")
    resid = cache.apply_ln_to_stack(resid, layer=-1, pos_slice=-1)
    mlp_attr = resid[:, 0, :] @ d
    comps = [(l, "head", float(v)) for l, v in zip(hlabels, head_attr)]
    comps += [(l, "mlp", float(v)) for l, v in zip(rlabels, mlp_attr) if "mlp" in l]
    comps.sort(key=lambda c: abs(c[2]), reverse=True)
    print("metric: logit(%r)%s" % (answer, f" - logit({other!r})" if other else ""))
    print("total (heads + MLPs):", round(float(head_attr.sum() + mlp_attr.sum()), 3))
    for name, kind, v in comps[:top_k]:
        print(f"{name:8} {kind:5} {v:+.3f}")

dla(CLEAN, ANSWER, OTHER)
```

## Cell 5: activation patching (causal)

```python
def logit_diff(logits, a, b):
    return (logits[0, -1, model.to_single_token(a)] - logits[0, -1, model.to_single_token(b)]).item()

def patch_resid(clean, corrupt, a, b, top=8):
    ct, xt = model.to_tokens(clean), model.to_tokens(corrupt)
    assert ct.shape == xt.shape, "clean and corrupt must have equal token length"
    cl, cache = model.run_with_cache(ct)
    xl = model(xt)
    c_ld, x_ld = logit_diff(cl, a, b), logit_diff(xl, a, b)
    denom = (c_ld - x_ld) or 1e-9
    print(f"clean logit-diff {c_ld:+.2f}, corrupt {x_ld:+.2f}")
    toks = model.to_str_tokens(ct)
    sites = []
    for layer in range(model.cfg.n_layers):
        name = get_act_name("resid_pre", layer)
        for pos in range(ct.shape[1]):
            def hook(r, hook, p=pos):
                r[:, p, :] = cache[hook.name][:, p, :]
                return r
            ld = logit_diff(model.run_with_hooks(xt, fwd_hooks=[(name, hook)]), a, b)
            sites.append((layer, pos, toks[pos], (ld - x_ld) / denom))
    sites.sort(key=lambda s: abs(s[3]), reverse=True)
    for layer, pos, tok, r in sites[:top]:
        print(f"layer {layer:2d} pos {pos:2d} {tok!r:10} recovery {r:+.2f}")

def patch_heads(clean, corrupt, a, b, top=10):
    ct, xt = model.to_tokens(clean), model.to_tokens(corrupt)
    cl, cache = model.run_with_cache(ct)
    xl = model(xt)
    c_ld, x_ld = logit_diff(cl, a, b), logit_diff(xl, a, b)
    denom = (c_ld - x_ld) or 1e-9
    res = []
    for layer in range(model.cfg.n_layers):
        name = get_act_name("z", layer)
        for h in range(model.cfg.n_heads):
            def hook(z, hook, hd=h):
                z[:, :, hd, :] = cache[hook.name][:, :, hd, :]
                return z
            ld = logit_diff(model.run_with_hooks(xt, fwd_hooks=[(name, hook)]), a, b)
            res.append((f"L{layer}H{h}", (ld - x_ld) / denom))
    res.sort(key=lambda r: abs(r[1]), reverse=True)
    for name, r in res[:top]:
        print(f"{name:7} recovery {r:+.2f}")

patch_resid(CLEAN, CORRUPT, ANSWER, OTHER)
patch_heads(CLEAN, CORRUPT, ANSWER, OTHER)
```

Recovery = (patched − corrupt) / (clean − corrupt). These loops run hundreds of forward passes; expect minutes on CPU.

## Cell 6: attention and induction heads

```python
def attention(prompt, layer, head, top_k=5):
    tokens = model.to_tokens(prompt)
    _, cache = model.run_with_cache(tokens)
    last = cache["pattern", layer][0, head][-1]
    toks = model.to_str_tokens(tokens)
    top = torch.topk(last, min(top_k, last.numel()))
    for w, i in zip(top.values, top.indices):
        print(f"{toks[-1]!r} -> {toks[i]!r} (pos {int(i)}): {float(w):.3f}")

def induction_scores(seq_len=50, seed=0, top_k=10):
    torch.manual_seed(seed)
    bos = torch.tensor([[model.tokenizer.bos_token_id]])
    rand = torch.randint(0, model.cfg.d_vocab, (1, seq_len))
    tokens = torch.cat([bos, rand, rand], dim=1).to(model.cfg.device)
    _, cache = model.run_with_cache(tokens)
    scores = []
    for layer in range(model.cfg.n_layers):
        pat = cache["pattern", layer][0]
        for h in range(model.cfg.n_heads):
            scores.append((f"L{layer}H{h}", float(pat[h].diagonal(offset=1 - seq_len).mean())))
    scores.sort(key=lambda s: s[1], reverse=True)
    for name, s in scores[:top_k]:
        print(f"{name:7} induction score {s:.3f}")

attention(CLEAN, 9, 9)
induction_scores()
```

## Cell 7: SAE features (public Neuronpedia API, needs internet in the notebook)

```python
def sae_features(text, model_id="gpt2-small", source_set="res-jb", n=10):
    body = {"modelId": model_id, "sourceSet": source_set, "text": text,
            "selectedLayers": [], "sortIndexes": [], "ignoreBos": True,
            "densityThreshold": -1, "numResults": n}
    try:
        r = requests.post("https://www.neuronpedia.org/api/search-all", json=body, timeout=30)
        r.raise_for_status()
    except requests.RequestException as e:
        print("request failed:", e); return
    data = r.json(); toks = data.get("tokens", [])
    for f in data.get("result", []):
        exps = (f.get("neuron") or {}).get("explanations") or []
        peak = f.get("maxValueIndex")
        tok = toks[peak] if peak is not None and peak < len(toks) else None
        print(f"layer {f['layer']} feature {f['index']} peak {tok!r} act {float(f.get('maxValue', 0)):.2f}: "
              f"{exps[0]['description'] if exps else '(no explanation)'}")

sae_features(CLEAN)
```

## Cell 8: activation steering

```python
def mean_resid(prompts, layer):
    name = get_act_name("resid_post", layer)
    vecs = []
    for p in prompts:
        _, cache = model.run_with_cache(model.to_tokens(p), names_filter=name)
        vecs.append(cache[name][0, -1, :])
    return torch.stack(vecs).mean(0)

def steer(prompt, pos, neg, layer=6, coeff=8.0, n=30):
    vec = mean_resid(pos, layer) - mean_resid(neg, layer)
    name = get_act_name("resid_post", layer)
    def add(resid, hook):
        return resid + coeff * vec
    toks = model.to_tokens(prompt)
    base = model.generate(toks, max_new_tokens=n, do_sample=False, verbose=False)
    with model.hooks(fwd_hooks=[(name, add)]):
        steered = model.generate(toks, max_new_tokens=n, do_sample=False, verbose=False)
    print("BASELINE:", model.to_string(base[0]))
    print("STEERED: ", model.to_string(steered[0]))

steer("I think that this movie is", pos=["I love this", "This is wonderful"], neg=["I hate this", "This is terrible"])
```

## Sanity checks (run once to confirm the setup)

These reproduce published GPT-2 small results that the original tool's tests pinned. If they fail, fix the setup before trusting anything else.

| Check | Pass condition | Source |
| --- | --- | --- |
| Logit lens on the IOI prompt | Final top token is " Mary"; its rank is 0 at the last layer and above 100 at layer 0 | Wang et al. 2022 |
| DLA on IOI (answer " Mary", other " John") | Strongest positive head is L9H9; at least 3 of {L9H9, L9H6, L10H0, L10H10} among the top 6 positive; total attribution above 1.0 | Wang et al. 2022 |
| Induction scores (seq_len 50) | At least 3 of {L5H1, L5H5, L6H9, L7H2, L7H10} in the top 5; top score above 0.5 | Olsson et al. 2022 |
| Residual patching on the IOI minimal pair | clean logit-diff > 0 > corrupt logit-diff; a site at the swapped " John" token has recovery above 0.5 | Machinery check |
| Unequal-length minimal pair | Patching refuses to run (the length assertion fails) | Machinery check |
