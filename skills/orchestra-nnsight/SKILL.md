---
name: orchestra-nnsight
description: Guides interpretability experiments with the nnsight library, which lets code read and change the internal activations of any PyTorch model (transformers, Mamba, vision models) inside a tracing context, and can run the same code remotely on very large models through NDIF. Explains the concepts, checks the experiment design, writes ready-to-run Google Colab cells for activation analysis, activation patching, cross-prompt activation sharing, steering, logit lens and gradient analysis, and interprets output or errors the student pastes back. Use when the student wants to look inside a Hugging Face model, especially one that is not a standard GPT-style transformer.
license: MIT
---

# nnsight: Reading and Editing a Model's Internals

Helps a student look inside a neural network while it runs: save what a layer computes, swap it with values from another prompt, or nudge it to change the output. Claude explains the ideas, plans the experiment with the student, writes code to run in Google Colab (a free notebook that works in a phone or tablet browser), and helps interpret the results.

## What to give me

- What you want to find out, e.g. "which layer of GPT-2 decides that the Eiffel Tower is in Paris?" or "how do I see the attention in this model?".
- The model you want to use, if you have one in mind (a Hugging Face model name).
- Your level: new to Python? Some machine learning? This decides how much I explain.
- Later: the output or error messages from your Colab notebook, pasted or as a screenshot.

I ask for missing details one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which behaviour, which prompts, which experiment next).

1. **Find the goal and level.** One question at a time.
2. **Explain only the concepts needed**, in plain words, when they first come up:
   - *token*, *logit* (raw score for each possible next token), *activation* (numbers a layer outputs), *layer*, *hidden state* (a layer's output for each token position);
   - *tracing context*: inside `with model.trace(...)`, nnsight records what you ask for and runs it all when the block ends ("deferred execution");
   - *proxy*: inside the trace, `model.transformer.h[5].output` is a placeholder for a value that doesn't exist yet; call `.save()` on anything you want to use after the block;
   - *clean vs. corrupted run* and *activation patching* (copy an activation from the clean run into the corrupted run to see if the clean answer comes back);
   - *steering vector*: a direction added to activations to push behaviour.
3. **Choose the workflow** from [references/recipes.md](references/recipes.md): activation analysis, activation patching (layer sweep, then layer × position), cross-prompt activation sharing, steering, logit lens, gradient analysis, or generation with interventions.
4. **Find the module paths** for the chosen model. Module names differ by architecture (GPT-2: `model.transformer.h[i]`; LLaMA/Mistral: `model.model.layers[i]`). If unsure, the first cell prints the model structure so the student can paste it back. See the table in [references/api.md](references/api.md).
5. **Check the design** before writing code:
   - [ ] Clean and corrupted prompts differ minimally and have the **same number of tokens** (print the tokens to check).
   - [ ] Each answer is a **single token**; leading spaces matter (" Paris").
   - [ ] One clear metric, usually the logit difference between correct and alternative answers.
   - [ ] Baselines measured first on both clean and corrupted runs.
   - [ ] Start with a small model (`openai-community/gpt2`) and save only the layers you need.
6. **Write Colab cells**, numbered, each with a one-line comment. Cell 1 installs nnsight inside Colab (nothing is installed on the phone). GPT-2 runs on the free CPU runtime; a free GPU is under Runtime → Change runtime type.
7. **Interpret pasted output.** For patching, use the normalised score (patched − corrupted) / (clean − corrupted): 1 = fully restored, 0 = no effect. Say what stands out, what it suggests, what it does not prove, and propose the next experiment.
8. **Debug errors** with the common issues in [references/recipes.md](references/recipes.md). Ask for the full error and the nnsight version (`import nnsight; print(nnsight.__version__)`); the API changed between versions (for example, how outputs and gradients are accessed).

Guardrails:
- Claude cannot run the model in this chat; an in-chat code tool, if available, usually cannot download models. Results come from the student's Colab run. Never present expected numbers as results.
- Patching shows that an activation is enough to restore a behaviour in that setup, not that the behaviour lives only there.
- Do not invent module names: check them against the printed model structure.

### When nnsight fits

Use it to: work with any PyTorch architecture (transformers, Mamba, vision models, custom models); intervene during multi-token generation; share activations between prompts; access internals without re-implementing the model; and (with access) run experiments on models too large for any free notebook.

Consider alternatives when: you want the same activation names across many models (TransformerLens); you want declarative, shareable intervention configs (pyvene); you are training sparse autoencoders (SAELens); you only use small GPT-style models (TransformerLens may be simpler).

| Feature | nnsight | TransformerLens | pyvene |
|---------|---------|-----------------|--------|
| Any architecture | Yes | Transformers only | Yes |
| Remote execution | Yes (NDIF) | No | No |
| Consistent API across models | No | Yes | Yes |
| Deferred execution | Yes | No | No |
| Uses Hugging Face models directly | Yes | Reimplemented | Yes |
| Shareable configs | No | No | Yes |

Background reading: "NNsight and NDIF: Democratizing Access to Foundation Model Internals" (Fiotto-Kaufman et al., ICLR 2025).

## Output

- **Concept explanations:** short paragraphs with a tiny example.
- **Experiment plan:**
  ```markdown
  ## Experiment plan
  **Question:** ...
  **Model:** openai-community/gpt2   **Layer path:** model.transformer.h[i]
  **Clean prompt:** "..."   **Corrupted prompt:** "..."
  **Answer tokens:** " Paris" vs " Rome"   **Metric:** logit difference
  **Steps:** 1. baselines 2. layer sweep 3. layer × position sweep
  **What would count as a finding:** ...
  ```
- **Code:** numbered Colab cells in fenced `python` blocks, ending with a printed table the student can paste back.
- **Interpretation:** a table of standout layers or positions with normalised scores, then "What this suggests", "What it does not show", "Next experiment".

## Limits of the phone version

- The original assumes a local Python install. Here code runs in Google Colab in the browser, and Claude interprets what the student pastes back.
- Remote execution on very large models (Llama-3.1-70B, 405B) goes through NDIF, which needs an NDIF account and API key. This version does not set that up; it uses small models that fit in free Colab. If the student already has NDIF access (for example through a teacher or programme), Claude can explain the pattern: the same trace code with `remote=True`, module paths like `model.model.layers[40]`, `model.session(remote=True)` to batch several traces in one request, and a longer `timeout` for slow jobs. Gradients are not available remotely.
- The vLLM backend (`nnsight[vllm]`) needs a GPU set-up beyond a phone workflow and does not support gradients.
- Gated models (LLaMA) need a Hugging Face account and access token.
