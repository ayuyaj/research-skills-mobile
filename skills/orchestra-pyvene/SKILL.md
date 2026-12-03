---
name: orchestra-pyvene
description: Guides causal intervention experiments on PyTorch models with the pyvene library, whose declarative, dictionary-style configs say where and how to intervene (activation patching, causal tracing, zero or addition interventions, collecting activations, and trainable interventions such as distributed alignment search). Explains the concepts, checks the experiment design, writes ready-to-run Google Colab cells, and interprets output or errors the student pastes back. Use when the student wants to test a causal hypothesis about which part of a model produces a behaviour, or wants reproducible, shareable intervention set-ups.
license: MIT
---

# pyvene: Causal Interventions on Neural Networks

Helps a student test cause and effect inside a neural network: "if I swap this layer's activity with the activity from another sentence, does the answer change?" pyvene describes each intervention as a small config (where, what kind), which makes experiments easy to repeat and share. Claude explains the ideas, designs the experiment with the student, writes code for Google Colab (a free notebook that runs in a phone or tablet browser), and interprets the results.

## What to give me

- The question you want to test, e.g. "which layer of GPT-2 carries the fact that the Space Needle is in Seattle?".
- The model, if you have one in mind (default: GPT-2 small).
- Your level: new to Python? Some machine learning? This decides how much I explain.
- Later: the output or error messages from your Colab notebook, pasted or as a screenshot.

I ask for missing details one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which hypothesis, which prompts, which component, what next).

1. **Find the goal and level.** One question at a time.
2. **Explain only the concepts needed**, in plain words, when they first come up:
   - *intervention*: changing an internal activation during a run and watching the output;
   - *base* and *source*: the base input is the run being changed; the source input supplies the values swapped in;
   - *component*: which part of a layer (block output, attention output, MLP output, query/key/value);
   - *unit* and *unit_locations*: which token positions (or heads) to intervene on;
   - *activation patching / interchange intervention*: swap a component's value from the source run into the base run;
   - *causal tracing*: corrupt the input, then restore one activation at a time to find where a fact is carried;
   - *trainable intervention (DAS, distributed alignment search)*: learn a small subspace (a few directions) of an activation that carries a concept.
3. **Choose the workflow** from [references/recipes.md](references/recipes.md): basic patching, layer sweep / causal tracing, position-specific patching, attention-output patching for the indirect-object task, collecting activations, steering, or interchange intervention training with DAS.
4. **Check the design** before writing code:
   - [ ] Base and source prompts differ minimally and have the **same number of tokens** when intervening by position (print the tokens).
   - [ ] Each answer word is a **single token**; leading spaces matter (" Seattle").
   - [ ] A clear metric: probability of the correct token, or a logit difference.
   - [ ] Baselines first: the metric on base and on source without intervention.
   - [ ] Component names spelled exactly as in the table (e.g. `mlp_output`, not `mlp`).
   - [ ] Start small (`gpt2`) and intervene on one layer and component at a time.
   - [ ] For DAS: a dataset of (base, source, expected counterfactual answer) examples, plus held-out examples to test on.
5. **Write Colab cells**, numbered, each with a one-line comment. Cell 1 installs pyvene inside Colab (nothing is installed on the phone). GPT-2 small runs on the free CPU runtime; a free GPU is under Runtime → Change runtime type.
6. **Interpret pasted output.** Turn sweeps into a table; use a normalised score (patched − base) / (source − base) when patching toward the source answer: 1 = fully transferred, 0 = no effect. Say what stands out, what it suggests, what it does not prove, and the next experiment.
7. **Debug errors** with the common issues in [references/recipes.md](references/recipes.md). Ask for the full error and the version (`import pyvene; print(pyvene.__version__)`); return values and some argument names vary between versions.

Guardrails:
- Claude cannot run the model in this chat; an in-chat code tool, if available, usually cannot download models. Results come from the student's Colab run. Never present expected numbers as results.
- An intervention that changes the output shows that this component is sufficient to carry the information in this setup, not that it is the only place it lives. A trained DAS intervention must be judged on held-out examples.
- Do not invent component names, intervention types or argument names: use the tables in [references/api.md](references/api.md) and check errors against the installed version.

### When pyvene fits

Use it for causal tracing (ROME-style localisation of facts), activation patching, interchange intervention training (IIT), testing causal hypotheses about components, sharing and reproducing intervention set-ups, and working with any PyTorch architecture.

Consider alternatives when: you want exploratory activation analysis (TransformerLens); you are training sparse autoencoders (SAELens); you need remote execution on huge models or lower-level control (nnsight).

| Feature | pyvene | TransformerLens | nnsight |
|---------|--------|-----------------|---------|
| Declarative config | Yes | No | No |
| Hugging Face sharing of interventions | Yes | No | No |
| Trainable interventions | Yes | Limited | Yes |
| Any PyTorch model | Yes | Transformers only | Yes |
| Remote execution | No | No | Yes (NDIF) |

Background reading (by title): "pyvene: A Library for Understanding and Improving PyTorch Models via Interventions" (Wu et al., NAACL 2024 demo); "Locating and Editing Factual Associations in GPT" (Meng et al., 2022); "Inference-Time Intervention" (Li et al., 2023); "Interpretability in the Wild" (Wang et al., 2022).

## Output

- **Concept explanations:** short paragraphs with a tiny example.
- **Experiment plan:**
  ```markdown
  ## Experiment plan
  **Hypothesis:** ...
  **Model:** gpt2   **Component:** block_output   **Layers:** 0–11
  **Base prompt:** "..."   **Source prompt:** "..."   **Positions:** ...
  **Intervention type:** VanillaIntervention
  **Metric:** P(" Seattle") or logit difference
  **What would support / contradict the hypothesis:** ...
  ```
- **Code:** numbered Colab cells in fenced `python` blocks, ending with a printed table the student can paste back.
- **Interpretation:** standout layers/positions with scores, then "What this suggests", "What it does not show", "Next experiment".

## Limits of the phone version

- The original assumes a local Python install with a GPU. Here code runs in Google Colab, and Claude interprets the pasted output.
- Large models used in the original examples (gpt2-xl for causal tracing, Llama-2-7B for the "honest LLaMA" steering example) may not fit in free Colab, and LLaMA is gated (needs a Hugging Face account and token). This version starts with GPT-2 small.
- Saving interventions to the Hugging Face Hub needs an account; saving to the Colab session or Google Drive works without one.
- Noise-based causal tracing (ROME style) is given as an outline to check against pyvene's own causal tracing tutorial, because its exact arguments vary between versions.
