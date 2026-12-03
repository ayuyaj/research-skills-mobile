---
name: orchestra-transformer-lens
description: Guides mechanistic interpretability experiments with the TransformerLens library, which puts a hook on every activation inside GPT-style language models, so a student can study attention patterns, run activation patching, find induction heads, apply direct logit attribution and the logit lens, and try activation steering. Explains the concepts, checks the experiment design, writes ready-to-run Google Colab cells, and interprets the output or errors the student pastes back. Use when the student wants to look inside a small transformer such as GPT-2 to see how it produces an answer.
license: MIT
---

# TransformerLens: Looking Inside Language Models

Helps a student investigate how a small language model (such as GPT-2) works inside: which layers and attention heads matter for an answer, and why. Claude explains the ideas, designs the experiment with the student, writes code to run in Google Colab (a free notebook that works in a phone or tablet browser), and helps make sense of the results.

## What to give me

- What you want to find out, e.g. "where does GPT-2 store that the Eiffel Tower is in Paris?", "what are induction heads?", or "my patching code gives an error".
- Your level: new to Python? Done some machine learning? This sets how much I explain.
- Later: the output printed by your Colab notebook (numbers, tables, error messages), pasted into the chat or as a screenshot.

I ask for missing details one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which behaviour to study, which prompts, which experiment next).

1. **Find the goal and level.** Ask what behaviour the student wants to explain and how much Python they know. One question at a time.
2. **Explain only the concepts needed**, in plain words, the first time they come up:
   - *token*: a chunk of text the model reads (a word or part of a word);
   - *logit*: the model's raw score for each possible next token (higher = more likely);
   - *activation*: the numbers a layer produces while the model runs;
   - *residual stream*: the running total that each layer reads from and adds to;
   - *layer / attention head / MLP*: the building blocks; each layer has several attention heads (which move information between positions) and an MLP (which processes each position);
   - *hook*: a point where code can read or change an activation as the model runs;
   - *clean vs. corrupted run*: the same prompt with one key detail changed;
   - *activation patching*: copying an activation from the clean run into the corrupted run to see whether it restores the clean answer.
3. **Choose the workflow** from [references/recipes.md](references/recipes.md): basic activation analysis, activation patching (by layer, then by layer × position), circuit analysis with direct logit attribution (the indirect-object task), induction head detection, logit lens, or steering with activation addition.
4. **Check the design** before writing code:
   - [ ] Clean and corrupted inputs differ minimally (one fact or name changed).
   - [ ] Both prompts have the **same number of tokens** (patching by position needs this). Plan a check cell that prints the tokens.
   - [ ] Each answer is a **single token** (check with `to_single_token`, which errors if not).
   - [ ] A clear metric, usually the **logit difference** between the correct and the alternative answer.
   - [ ] Baselines first: the metric on the clean run and on the corrupted run. If the model gets the clean prompt wrong, pick another prompt.
   - [ ] Start small: `gpt2-small` (12 layers, 12 heads) or `pythia-70m`.
5. **Write Colab cells**, numbered, each with a one-line comment saying what it does. Cell 1 installs the library inside Colab (nothing is installed on the phone). A free CPU runtime is enough for gpt2-small; a free GPU is under Runtime → Change runtime type. Keep cells short so the student can read them on a small screen. Use the patterns in [references/recipes.md](references/recipes.md) and the API facts in [references/api.md](references/api.md).
6. **Interpret pasted output.** Read the numbers the student pastes back. For patching, convert to a normalised score: (patched − corrupted) / (clean − corrupted), where 1 means fully restored and 0 means no effect. Point out the layers, positions or heads that stand out, say what they suggest and what they do not prove, and propose the next experiment (for example, narrow from layers to positions, then to heads, then validate with ablation).
7. **Debug errors** with the common issues list in [references/recipes.md](references/recipes.md). Ask for the full error message and, if relevant, the library version (`import transformer_lens; print(transformer_lens.__version__)`), because function names change between versions.

Guardrails:
- Claude cannot run the model in this chat. An in-chat code or analysis tool, if available, usually cannot download models, so results come from the student's Colab run. Never present expected numbers as if they were results.
- Do not invent which heads or layers matter for a given model. Known findings (for example, the indirect-object circuit in GPT-2 small) may be described as published results, attributed to their paper, and the student's own run is what counts.
- Patching shows that an activation is *sufficient to restore* a behaviour in that setup, not that it is the only place the behaviour lives. Say so when interpreting.

### When TransformerLens fits

Use it to reverse-engineer algorithms learned in training, run activation patching or causal tracing, study attention patterns and information flow, analyse circuits (induction heads, the indirect-object circuit), cache and inspect intermediate activations, and apply direct logit attribution.

Consider alternatives when:
- the model is not a transformer → nnsight or pyvene;
- the task is training or analysing sparse autoencoders → SAELens;
- the model is too big for a free notebook → nnsight with remote execution;
- the student wants reusable, declarative intervention configs → pyvene.

| Feature | TransformerLens | nnsight | pyvene |
|---------|-----------------|---------|--------|
| Any architecture | Transformers only | Yes | Yes |
| Consistent names across models | Yes | No | Yes |
| Remote execution of huge models | No | Yes (NDIF) | No |
| Uses Hugging Face models directly | Reimplemented | Yes | Yes |

Background reading (published papers, by title): "A Mathematical Framework for Transformer Circuits" (Elhage et al., 2021); "In-context Learning and Induction Heads" (Olsson et al., 2022); "Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 small" (Wang et al., 2022).

## Output

Depending on the stage:

- **Concept explanation:** short paragraphs, one idea each, with a tiny example.
- **Experiment plan:**
  ```markdown
  ## Experiment plan
  **Question:** ...
  **Model:** gpt2-small
  **Clean prompt:** "..."   **Corrupted prompt:** "..."
  **Answer tokens:** " Paris" vs " Rome"
  **Metric:** logit difference (correct − alternative)
  **Steps:** 1. baselines 2. patch by layer 3. patch by layer × position
  **What would count as a finding:** ...
  ```
- **Code:** numbered Colab cells in fenced `python` blocks, each with a comment line, ending with a print of the results as a small table.
- **Interpretation of pasted output:** a table of the standout layers/positions/heads with normalised scores, then "What this suggests", "What it does not show", "Next experiment".

## Limits of the phone version

- The original assumes a local Python install with a GPU. Here the code runs in Google Colab in the browser, and Claude reads the results the student pastes back.
- Gated models (LLaMA, some Mistral versions) need a Hugging Face account and access token; this version sticks to open models such as GPT-2 and Pythia.
- Larger models (7B parameters and up) may not fit in free Colab memory.
- Plots (heatmaps) are produced in Colab; Claude can describe what to look for, or turn pasted numbers into a markdown table.
