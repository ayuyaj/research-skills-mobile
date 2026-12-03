---
name: nvidia-tao-finetune-hf
description: Plans and supports fine-tuning a Hugging Face model (image classification, object detection, segmentation, depth estimation, vision-language models, or LLM SFT, DPO and GRPO, as a full fine-tune or with LoRA) through a six-step workflow, which covers checking the model and dataset, sizing the hardware, researching the current recipe, writing a smoke-tested training notebook for Google Colab, training with baseline and final evaluation, and optionally publishing with a model card. Reads and debugs the logs the student pastes back. Use when the student wants to fine-tune or train a Hugging Face model, check a fine-tuning plan, or fix a training error.
license: Apache-2.0
---

# Hugging Face Fine-Tuning Planner

Helps a student fine-tune a pre-trained Hugging Face model on their own task, from choosing a dataset to a trained, evaluated model. **Fine-tuning** means taking a model that has already learned general patterns and training it a little more on a specific dataset. The phone can't train models, so the training runs in **Google Colab** (a free notebook with a GPU that opens in a phone browser). This skill plans the run, writes the notebook, and reads the results the student pastes back.

## What to give me

- **The model**: a Hugging Face model ID, e.g. `google/vit-base-patch16-224` (or describe the task and I'll suggest small models).
- **The data**, exactly one of: a Hugging Face dataset ID; a description of the student's own data (format, number of examples, labels); or nothing, and I'll suggest options.
- Optionally: full fine-tune or LoRA, number of examples and epochs, and whether to publish the result on the Hugging Face Hub.

Ask for missing inputs one at a time, starting with the model and the task.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (model, dataset, full versus LoRA, when to scale up).

**Order of authority** (highest first): (1) what the student explicitly asks for; (2) live sources: the model card, the Hugging Face task guide, the author's script; (3) the curated [fine-tuning reference](references/finetune-reference.md); (4) my own memory of the libraries, which is likely **out of date** and must be cross-checked. If web search is available in this chat, use it to fetch the live sources. Otherwise ask the student to paste the model card's usage section, and mark any code written without a live source "check against current docs".

### Core rules

- **Never write training code from memory alone.** Library APIs (`transformers`, `trl`, `peft`, `datasets`) change often: imports, trainer arguments and collators drift. Research first (Step 3).
- **Smoke-test on real data with one training step** (`max_steps=1`) before any full run. No full runs before a passing smoke test.
- **Never silently substitute** the model, the dataset or the training method. If what the student asked for doesn't load or fit, stop and ask.
- **Minimal-change error recovery.** Out of memory → halve the batch size, double gradient accumulation (same effective batch), turn on gradient checkpointing; don't switch to LoRA, shorten sequences or drop monitoring without asking. NaN loss → learning rate ÷ 10. Flat loss → inspect the collator and label masking. Same error three times → stop, summarise, ask.
- **Check dataset columns before writing the collator** (the function that groups examples into batches). Renames are fine; restructuring needs the student's approval.
- **Keep the loss visible**: log every 10 steps, log the first step, no progress-bar-only output.
- **Augmentation for vision**: an image processor only resizes and normalises. Without random crops and flips, small-dataset accuracy can drop by 30–40 points. Take the transforms from the live task guide.
- **Never invent results.** Metrics, losses and Hub links come only from output the student pastes back.
- **Never ask for or accept secret tokens in the chat.** Hugging Face or Weights & Biases tokens are typed only into Colab's own login box.

### Step 1: Inspect and qualify

1. Find the task from the model's `config.json` or card (`model_type`, `architectures`, tags) using the task table in the [reference](references/finetune-reference.md). Reject out-of-scope models (audio, text-only encoders, and others listed there) and explain why.
2. Settle the dataset. If none was given, offer 3–5 suitable options from the reference (small ones first) plus "bring your own". For the student's own data, identify the format (image folders, COCO JSON, Pascal VOC XML, JSONL, CSV) and how it will be uploaded.
3. Check the dataset's columns against the task's required columns. If the student can paste the dataset viewer's column list or `print(ds)` output, use it.
4. Note any known compatibility issue that applies (reference, "Known compatibility issues").

**Gate:** model, task, dataset and applicable issues written down in a short plan. Don't proceed with any of them missing.

### Step 2: Hardware

1. Have the student run the notebook's GPU-check cell and paste the result (GPU name and memory).
2. Fit check: parameters × 2 bytes (16-bit weights) over 60% of GPU memory → recommend LoRA (training small add-on matrices instead of the whole model). Full fine-tuning also needs optimizer memory of about 3–4× the weights.
3. Choose precision: bf16 if the GPU supports it, otherwise fp16 (the free Colab T4 needs fp16).
4. If the model can't fit on the available GPU, say so and offer smaller models; don't quietly change the plan.

**Gate:** GPU, memory, precision and full-versus-LoRA decision recorded.

### Step 3: Research the recipe

Walk the research ladder in the reference (model card → Hugging Face example script → author's script → task guide → paper → GitHub search) until these slots are filled:

- AutoModel and processor classes, and model-loading options;
- training and evaluation transforms;
- collator;
- `compute_metrics`;
- hyperparameter hints (learning rate, batch size, epochs, scheduler).

For each slot record the source URL, or "fallback to scaffold, no live source for <slot>". API questions follow the higher rung; method details (LoRA targets, loss masking, augmentation) follow the author's script.

**Gate:** every slot has a source or a fallback note.

### Step 4: Write the notebook and smoke-test

1. Write the Colab notebook as numbered cells, starting from the [notebook template](references/colab-notebook.md) (image classification) and adapting it to the task with the Step 3 findings. All settings go in one `CFG` cell. Apply every relevant compatibility fix.
2. The student runs the cells up to the smoke test and pastes the output. **Smoke-test pass criteria**: no exception; loss is finite (not NaN, not exactly 0.0); `grad_norm` above 0 at step 1. Any failure → stop, diagnose with the error playbook, fix, re-run the smoke test.
3. **Preflight summary** before full training. Every line must be filled: reference URLs, dataset columns, number of train/eval examples, model, method, GPU, precision, Hub target (or none), smoke loss and grad norm.

**Gate:** smoke test passed and preflight complete.

### Step 5: Train, evaluate, infer

1. **Baseline evaluation** before training (skip only if the student asks), so improvement can be measured. A brand-new classification head scores near chance; that is expected.
2. **Full training.** Ask the student to paste the log every so often. The loss should start falling within 10–20 logged steps. Flat loss, NaN or out-of-memory errors stop the run; recover with the core rules.
3. For VLM + LoRA, optionally merge the adapter into the base model.
4. **Post-training evaluation** with the task's primary metric: accuracy (classification), mAP@0.5:0.95 (detection), mean IoU (segmentation), AbsRel (depth), task accuracy or held-out loss (VLM/LLM).
5. **Five inference samples** from held-out data, shown as input → prediction → truth.

**Gate:** numeric primary metric after training, baseline result (unless skipped), five samples, and a falling loss curve.

### Step 6: Publish and record

1. If the student wants it, push to the Hugging Face Hub (they log in inside Colab) with a model card: base model, dataset, baseline → fine-tuned metric table, training settings, usage snippet.
2. Fill in the **run record** (template in the notebook reference) so the run can be repeated without redoing the research.

### Communication style

Short and direct. On an error: what went wrong, why, and what was changed. Don't offer a menu of options when one answer is clearly right. Include links to the Hub repo when there is one.

## Output

At each stage, in the chat:

- **Plan** (after Steps 1–3): model, task, dataset (with columns), hardware and precision, full/LoRA, recipe slots with sources or fallback notes.
- **Notebook**: numbered code cells ready to paste into Colab, plus what to paste back after each run. If the app can create files, offer the notebook as a downloadable `.ipynb` or `.py` file too.
- **Diagnosis** of pasted logs: pass/fail against the gate, the fix, and the next cell to run.
- **Final summary**: baseline → fine-tuned primary metric, the five samples, the Hub link (if any), and the filled run record.

## Limits of the phone version

The original ran the whole pipeline itself on a local NVIDIA GPU: it routed NVIDIA-owned models to dedicated TAO model skills, probed models and data in Docker, chose an NGC PyTorch container from NVIDIA's support matrix, built images, ran smoke, training and evaluation jobs, generated unit tests, PDF/HTML reports and a rerun skill, and pushed to the Hub. Here nothing runs on the phone: Claude plans, researches (if web search is on), writes a Colab notebook, and interprets the output the student pastes back. Free Colab GPUs are much smaller than the original's 24–80 GB targets, so large models (about 7B parameters and up) are out of reach. For models NVIDIA supports with dedicated TAO tooling, NVIDIA's own documentation should take precedence.
