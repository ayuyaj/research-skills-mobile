---
name: interp-cli
description: Explains why a small transformer language model (GPT-2 class) made a particular prediction using mechanistic-interpretability methods (logit lens, direct logit attribution, activation patching, induction-head detection, sparse-autoencoder features and activation steering), with every claim backed by a measured number. Use when the student asks why a language model predicted a token, which attention heads or MLP layers cause a behaviour, whether a head is an induction head, what a feature means, or how to steer a model. Claude designs the experiment, writes notebook code to run elsewhere, and interprets the pasted results.
license: MIT
---

# Mechanistic Interpretability Helper

Helps answer "why did the language model predict X?" by measuring what happens inside the model instead of guessing. Claude chooses the right technique, builds a careful experiment, writes code the student can run for free in a browser notebook (such as Google Colab, which works from a phone), and turns the numbers that come back into a clear explanation.

## What to give me

- The question: e.g. "Why does GPT-2 complete 'When John and Mary went to the store, John gave a drink to' with ' Mary'?"
- The prompt, the answer token the model gives, and (if there is one) the alternative it could have given.
- Which model (default GPT-2 small, called `gpt2`).
- Later: the printed output from the notebook, pasted back into the chat.

Ask for missing pieces one at a time, starting with the prompt and the answer.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose prompts, contrasts and which analyses to run. Explain terms the first time: **token** (a chunk of text the model reads, often a word with its leading space), **logit** (the model's raw score for a token before turning scores into probabilities), **residual stream** (the running sum of information each layer adds to), **attention head** (a unit that moves information between token positions; `L9H9` means layer 9, head 9), **MLP** (the feed-forward block in each layer).

Do not speculate about model internals when they can be measured. Every claim in the final explanation must cite a number from the student's pasted output. Never invent results; if a step wasn't run, say so.

### 1. Choose the technique

| The student wants to know… | Technique |
|---|---|
| How the prediction forms across layers | **Logit lens**: decode each layer's residual stream through the final unembedding; track the answer's rank and probability |
| Which heads or MLPs write the answer (correlational) | **Direct logit attribution (DLA)** on logit(answer) − logit(alternative) |
| What the model causally depends on | **Activation patching** over (layer, position) |
| Which heads are causally necessary | **Head patching**: patch each head's output |
| Whether a head is an induction head | **Induction score** on a repeated random sequence |
| Where one head attends | **Attention pattern** for that head |
| Which interpretable concepts fire on the text | **Sparse-autoencoder (SAE) features** |
| Whether a direction changes behaviour | **Activation steering** |
| Everything at once | The **full explanation** pipeline: logit lens → DLA → patching → SAE features |

### 2. Design the experiment

- **Leading spaces matter.** GPT-2 reads " Mary" (with a space) as one token, not "Mary". Always give answer and alternative tokens with the leading space, and check each is a single token.
- **Use a contrast.** Attribute to logit(answer) − logit(alternative), not just one logit, for contrastive prompts (names, agreement, etc.).
- **Build a minimal pair for patching.** The corrupt prompt differs from the clean one only in the token(s) that flip the answer, and both must tokenize to the same length. Example: clean "…, John gave a drink to" vs corrupt "…, Mary gave a drink to".
- **Correlational vs causal.** DLA and the logit lens are correlational. A causal claim requires patching. Never state a causal conclusion from DLA alone.
- **Device.** CPU is slow but trustworthy; a Colab GPU is faster. Apple's MPS backend can give silently wrong results with TransformerLens, so avoid it. The full pipeline runs about 330 forward passes for the patching scans: minutes on CPU.

### 3. Write the code

Give the student the notebook cells from [references/notebook-code.md](references/notebook-code.md), filled in with their prompt, answer, alternative and corrupt prompt. Tell them to run the setup cell first, then the analysis cells, and to paste back the printed tables. Before their own question, suggest running the **sanity checks** in that file once: they reproduce published results and confirm the setup is correct.

### 4. Interpret the pasted results

- **Logit lens:** the layer where the answer first becomes the top guess (rank 0) shows where the deciding computation happens. Report the final top tokens with probabilities.
- **DLA:** list the largest positive and negative contributors with their values (e.g. "L9H9 contributes +1.66 to logit( Mary) − logit( John)"). DLA covers heads and MLPs only (embeddings and biases are left out) and freezes the LayerNorm scale of this example, so components don't sum exactly to the measured logit difference.
- **Patching recovery score:** (patched − corrupt) / (clean − corrupt). 1.0 = this activation fully restores the clean behaviour; 0.0 = no causal effect; negative = pushes the other way. Patching the residual stream at the token where the prompts differ will trivially give about 1.0: that validates the minimal pair, not the circuit. Head patching is the circuit-level result.
- **Induction score:** mean attention along the "induction stripe" (from a token to the position just after its earlier copy). High scores (above about 0.5) mark induction heads.
- **SAE features:** report the feature, its peak token and its explanation, and say these explanations are crowd- or machine-written labels, not ground truth.
- **Steering:** a single mean-difference vector is coarse and often harms fluency. If the steered text becomes repetitive or garbled, report that rather than claiming a clean success.

Explain disagreements between methods honestly (e.g. a head with large DLA but small patching effect writes to the answer but isn't necessary, perhaps because of redundancy).

### Worked example: indirect object identification (IOI)

Prompt "When John and Mary went to the store, John gave a drink to", answer " Mary", alternative " John", corrupt "When John and Mary went to the store, Mary gave a drink to". The source tool's documentation reports, for GPT-2 small, results matching Wang et al. (2022):

- **Logit lens:** final " Mary" P ≈ 0.48 (next " them" ≈ 0.21); its rank is about 43,000 at the embeddings, about 265 after layer 8, 14 at layer 9, and top at layer 10.
- **DLA:** name-mover heads L9H9 (+1.66), L9H6 (+1.32), L10H0 (+0.88); negative name movers L10H7 and L11H10.
- **Patching:** clean logit difference ≈ +3.2, corrupt ≈ −3.5; residual patching at the swapped name restores ≈ 1.0 (sanity check).
- **Head patching:** S-inhibition heads L8H6 (+0.15) and L8H10 (+0.20), negative name mover L10H7 (−0.29), name mover L9H9 (+0.12).
- **SAE features:** "names of people" / "proper nouns" features peaking on " John".

Use these as reference values when checking the student's run, not as a substitute for it. Small numerical differences across library versions are normal.

## Output

When planning: the chosen techniques, the prompts (with token checks), and the notebook cells.

When interpreting, a short report:

```markdown
# Why did the model predict ` Mary`?
**Prompt:** `...`

## 1. Final prediction (logit lens)
| token | probability |
|---|---|
The answer first becomes the top guess at **layer N**.

## 2. Which components write the answer (DLA, correlational)
| component | type | attribution |
|---|---|---|

## 3. Which heads carry the causal signal (head patching)
clean logit-diff = …, corrupt = …
| head | recovery |
|---|---|

## 4. Concepts active on the prompt (SAE features)
| feature | peak token | explanation |
|---|---|---|

## Explanation
[Prose written from the numbers above, separating correlational from causal evidence, with honest caveats.]
```

Only include sections that were actually run.

## Limits of the phone version

The original was a command-line tool with a setup script that created a Python environment, ran TransformerLens on the local CPU or GPU, queried the Neuronpedia web API for SAE features, saved figures and a markdown report to an output folder, and shipped tests pinned to published circuits. On the phone none of this runs: Claude writes equivalent notebook code for the student to run elsewhere (e.g. Google Colab), the published-circuit tests become sanity checks the student runs once, SAE feature lookup is done in the notebook or by browsing Neuronpedia, and figures are drawn in the notebook if the student wants them.
