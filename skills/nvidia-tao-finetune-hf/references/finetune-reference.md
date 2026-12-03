# Fine-tuning reference (fallback safety net)

Use this only when live sources (model card, Hugging Face task docs) are silent, ambiguous or unavailable. Live documentation always wins for a specific model and the current library API. When you fall back to this file, say so in the plan ("fallback: no live source for <slot>").

## Contents

- Research ladder
- Task detection: model type to task and AutoModel class
- Models to reject
- Dataset columns by task
- Hardware sizing
- Error playbook
- Known compatibility issues
- Dataset suggestions by task
- Expected-results sanity ranges

---

## Research ladder

Walk in order; stop once every slot below is filled.

1. **Model card usage example** (always): `https://huggingface.co/<model_id>` (raw: `/raw/main/README.md`). Take the literal `from transformers import ...` block: exact AutoModel/processor classes, `trust_remote_code`, dtype, attention implementation, quantisation needs.
2. **Hugging Face example script for the task**: `github.com/huggingface/transformers/tree/main/examples/pytorch/<task>` (image-classification, object-detection, semantic-segmentation, instance-segmentation, contrastive-image-text). Freshest API patterns: training loop, collator, transforms, `compute_metrics`.
3. **Author's fine-tuning script or notebook** linked from the model card: method details (custom collator, LoRA targets, loss masking, learning rate, warm-up, preprocessing).
4. **Hugging Face task guide** (always, as a cross-check): `huggingface.co/docs/transformers/tasks/<task>` (image_classification, object_detection, semantic_segmentation, monocular_depth_estimation, image_text_to_text). Use it for *why* and gotchas such as `remove_unused_columns=False`.
5. **The paper** (only if hyperparameters are still unclear): `huggingface.co/papers/<arxiv_id>` or arXiv.
6. **GitHub search** (last resort): "huggingface <model_type> fine-tune train.py"; cross-check anything found.

Slots to fill: AutoModel/processor class (1) · train and eval transforms (2 or 3) · collator (2 or 3) · `compute_metrics` (2, 3 or 4) · hyperparameter hints (card, 3 or 5).

Conflicts: for **API calls** (imports, class names, argument shapes) prefer the higher rung (newer sources track the installed library). For **method details** (collator logic, LoRA targets, loss masking, augmentation) prefer the author's script. Note any discrepancy in a code comment with the source URL.

For VLM/LLM training methods the primary docs are TRL's `sft_trainer`, `dpo_trainer`, `grpo_trainer` pages and PEFT's quicktour (`huggingface.co/docs/trl/...`, `huggingface.co/docs/peft/quicktour`).

---

## Task detection

Read `model_type` and `architectures` from the model's `config.json` (or the model card).

| model_type | Task | AutoModel class | Processor |
|---|---|---|---|
| vit, swin, convnext, deit, beit, efficientnet, mobilenet_v1/v2, resnet, dinov2 | image-classification | `AutoModelForImageClassification` | `AutoImageProcessor` |
| detr, conditional_detr, yolos, deta, rt_detr, dfine | object-detection | `AutoModelForObjectDetection` | `AutoImageProcessor` |
| segformer, upernet, mask2former, maskformer (beit with seg head) | semantic-segmentation | `AutoModelForSemanticSegmentation` | `AutoImageProcessor` |
| mask2former (instance) | instance-segmentation | `AutoModelForInstanceSegmentation` | `AutoImageProcessor` |
| glpn, dpt, depth_anything | depth-estimation | `AutoModelForDepthEstimation` | `AutoImageProcessor` |
| llava, paligemma, gemma3, idefics, qwen2_vl, mllama, pixtral, internvl | image-text-to-text (VLM) | `AutoModelForImageTextToText` | `AutoProcessor` |
| llama, mistral, qwen2, gemma, phi | text-generation (LLM) | `AutoModelForCausalLM` | `AutoTokenizer` |

Fallback on `architectures`: `...ForImageClassification`, `...ForObjectDetection`, `...ForSemanticSegmentation`, `...ForDepthEstimation`, `...ForImageTextToText` / `...ForConditionalGeneration` (VLM), `...ForCausalLM` (LLM).

Ambiguous cases: **BEiT** can be classification or segmentation (check `architectures[0]`). **Mask2Former** can be semantic, instance or panoptic (check the config or ask). **CLIP** is encoder-only with no classification head: reject unless a fine-tuned variant has one. **PaliGemma** uses `ForConditionalGeneration` but is a VLM.

## Models to reject (out of scope for this workflow)

Audio (wav2vec2, hubert, whisper, encodec, seamless_m4t, bark, musicgen); text-only encoders (bert, roberta, albert, electra, deberta); older text-only LLMs without image support (gpt2, gpt_neo, gpt_neox, bloom, opt); seq2seq text (t5, bart, pegasus, mbart); document AI (layoutlm v1–v3); clip. Also reject when the config won't load, the task can't be determined, no recipe source exists, or the dataset can't be matched to the task. Say why, and point the student to the relevant Hugging Face task guide instead.

---

## Dataset columns by task

Verify columns **before** writing the collator (print the dataset and `features`).

| Task | Required columns |
|---|---|
| image-classification | `image` + `label` (or `labels`), integer or ClassLabel |
| object-detection | `image` + `objects` with `bbox` and `category_id` (or `category`/`label`); same number of boxes and categories |
| semantic-segmentation | `image` + `annotation` / `segmentation` / `mask` (greyscale, same size as the image, pixel values = class indices) |
| depth-estimation | `image` + `depth_map` (or `depth`) |
| VLM (image-text-to-text) | `image` + `messages` (chat), or `question` + `answers` (VQA), or `caption`/`text` |
| LLM SFT | `messages`, or `text`, or `prompt` + `completion`; DPO also needs `prompt`, `chosen`, `rejected` |

A simple rename fixes a mismatch → do it in the data-preparation cell. If the data needs restructuring → stop and ask the student.

Gotchas: detection boxes may be `xywh` (COCO) or `xyxy`; DETR-family processors expect `xywh` (convert `[x1, y1, x2 - x1, y2 - y1]`). Segmentation masks must be class indices, not RGB colours; 255 usually means "unlabelled" (`ignore_index=255`). For `lmms-lab/VQAv2`, `answers` is a list; use `answers[0]` for training and the full list for VQA scoring. After `load_from_disk`, re-cast images: `ds.cast_column("image", datasets.Image())`.

Sample sizes: for a quick validation run use about 1,000 training and 200 evaluation examples. On a 24 GB GPU: small models (under 1B parameters) 50K–100K examples; 1–3B models 10K–50K.

---

## Hardware sizing

16-bit weights take about 2 bytes per parameter; a full fine-tune adds optimizer state of roughly 3–4× the weights; LoRA adds almost nothing.

| Model size | GPU needed (16-bit) |
|---|---|
| up to 3B | 24 GB (A10, L4) |
| 7–13B | 80 GB (A100-80, H100) |
| 30B+ | several 80 GB GPUs, or LoRA on one 80 GB |
| 70B+ | 8 × 80 GB, or LoRA |

Decision rule: if parameters × 2 bytes is more than 60% of the GPU memory, recommend LoRA. If a full fine-tune won't fit and the student didn't ask for LoRA, ask before switching.

**Free Google Colab** usually gives a T4 GPU with about 15 GB usable memory (check with `!nvidia-smi`; availability varies). The T4 does not support bf16, so use `fp16=True` there. Small vision models (YOLOS-tiny, SegFormer-B0, ConvNeXt-tiny, ViT-base) fine-tune comfortably. Models of 1–3B parameters need LoRA, small batches and gradient checkpointing, and may still run out of memory. 7B+ models are beyond the free tier; suggest a smaller model.

Small, fast models to suggest: classification `google/vit-base-patch16-224` (86M), `facebook/convnext-tiny-224` (28M), `microsoft/swin-tiny-patch4-window7-224` (28M); detection `hustvl/yolos-tiny` (6.5M), `ustc-community/dfine-small-coco` (10.4M), `facebook/detr-resnet-50`; segmentation `nvidia/segformer-b0-finetuned-ade-512-512` (3.7M).

---

## Error playbook

Apply the minimal fix that keeps the student's original request intact.

| Symptom | Fix |
|---|---|
| CUDA out of memory (OOM), including at step 0 | Halve `per_device_train_batch_size`, double `gradient_accumulation_steps` (same effective batch), enable `gradient_checkpointing=True`. Still OOM → smaller model or bigger GPU (ask). |
| Loss is NaN | Learning rate ÷ 10, set `max_grad_norm=1.0`. |
| Loss flat from the start | Check label masking and the collator; check the learning rate. |
| Model barely learns, loss near random | Don't load weights in bfloat16 for a full fine-tune; load in float32 and let `bf16=True`/`fp16=True` handle mixed precision. |
| Loss is exactly 0.0 | All labels masked (VLM/LLM collator bug); inspect one batch. |
| CV accuracy far below published results (e.g. 57% where 94% is expected) | Missing augmentation: add `RandomResizedCrop` + `RandomHorizontalFlip`. |
| `ImportError: cannot import name 'main' from 'evaluate'` | A file called `evaluate.py` shadows the HF `evaluate` library; rename it (e.g. `run_eval.py`). |
| Import or API error (unexpected keyword, missing class) | The API moved: re-fetch the relevant doc page. |
| `TypeError ... enable_gqa` at step 0 | PyTorch 2.5.0 attention bug with grouped-query attention; set `attn_implementation="eager"`. |
| `TypeError: Missing **kwargs ... @check_model_inputs` (Idefics3, LLaVA, Mllama) | transformers ≥ 4.51 regression; pin `transformers==4.49.0 tokenizers==0.21.0` or follow the model card. |
| TRL ≥ 1.0 breaking API on import | Pin `trl>=0.18.0,<1.0.0`, or adapt to the current TRL docs. |
| `ValueError ... CVE-2025-32434` from `torch.load` | Newer transformers refuse `.bin` checkpoints on older PyTorch; upgrade PyTorch, or pin `transformers==4.49.0` if the model ships only `pytorch_model.bin`. |
| `numpy.core.multiarray failed to import` | NumPy 2 binary break; pin `numpy<2`. |
| Albumentations `y_max <= y_min for bbox` | Degenerate boxes: `filter_invalid_bboxes=True`, `min_area=1` in `A.BboxParams`. |
| Detection: `'list' object has no attribute 'logits'` in `compute_metrics` | Drop the in-trainer metric, use `metric_for_best_model="eval_loss"`, compute mAP after training. |
| PEFT + gradient checkpointing: `element 0 ... does not require grad` | Call `model.enable_input_require_grads()` after `get_peft_model(...)`. |
| Idefics3/SmolVLM vision tower attention error | Load with `attn_implementation="eager"`. |
| Labels saved as `LABEL_0`, `LABEL_1` | Pass `id2label`/`label2id` built from the dataset's class names to `from_pretrained`. |
| Images come back as dicts after `load_from_disk` | `ds.cast_column("image", datasets.Image())`. |
| LoRA reports 5–10% trainable parameters (expected 0.1–1%) | Target regex too broad; for VLMs use `".*language_model.*\\.(q_proj|k_proj|v_proj|o_proj|gate_proj|up_proj|down_proj)"`. |
| `DataLoader worker ... Bus error` | Shared memory too small: set `dataloader_num_workers=0` (in Docker: `--shm-size=16g`). |
| Step 0 hangs for minutes | Streaming dataset: prepare and save the data first. |
| Downloads stall at 0 bytes | Set environment variable `HF_HUB_DISABLE_XET=1` before loading. |
| Same error three times in a row | Stop, summarise, ask the student. Do not loop. |

## Known compatibility issues (check before writing code)

- **VLM image-token truncation**: VLMs expand each image into hundreds of tokens. Never set `truncation=True` with a `max_length` shorter than the prompt in per-sample processing; let the collator pad the batch.
- **VLM variable image tiles**: Idefics2/3, SmolVLM and Mllama can return a different number of image tiles per sample; the collator must pad `pixel_values` rather than `torch.stack` them.
- **LoRA on VLMs**: exclude the vision encoder (custom layer types PEFT can't wrap); target only the language model with the regex above.
- **dtype keyword**: use the keyword the current model card shows (`torch_dtype=` in older code, `dtype=` in newer transformers); a wrong key can silently load float32.
- **Full fine-tune vs LoRA dtype**: full fine-tune loads float32 + mixed precision; LoRA may load the base in 16-bit.
- **TRL `SFTConfig`** uses `max_length`, not `max_seq_length` (silently ignored). Pre-tokenised VLM datasets need `dataset_kwargs={"skip_prepare_dataset": True}`.
- **2024+ VLMs** (PaliGemma 2, Gemma 3, LLaVA-Next, Qwen2-VL) need recent transformers; follow the model card's version.
- **Detection**: `remove_unused_columns=False`, `dataloader_pin_memory=False`, collator pads images to the batch maximum and builds a `pixel_mask`; take `labels[0]` from the processor output instead of squeezing the whole dict.

---

## Dataset suggestions by task

Offer 3–5 options plus "bring your own dataset". Check licences and gating (some datasets need "Agree and access" on their Hugging Face page first, e.g. `imagenet-1k`, Cityscapes, some medical sets).

| Task | Suggestions (HF dataset ID, train size, notes) |
|---|---|
| Image classification | `beans` (1,034; 3 classes; ideal first run), `Matthijs/snacks` (4,138; 20 classes), `eurosat` (27,000; satellite), `cifar10` (50,000; low-res), `food101` (75,750; 101 classes) |
| Object detection | `cppe-5` (1,000; 5 classes; medical PPE), `keremberke/license-plate-object-detection` (433), `detection-datasets/coco` (118K; large) |
| Semantic segmentation | `nateraw/ade20k-tiny` (50; smoke test), `segments/sidewalk-semantic` (1,000; 35 classes), `scene_parse_150` (20,210; ADE20K) |
| Depth estimation | `sayakpaul/nyu_depth_v2` (47,584; indoor) |
| VLM | `lmms-lab/VQAv2` (images embedded; preferred over `HuggingFaceM4/VQAv2`, which triggers a 13.5 GB COCO download), `lmms-lab/TextVQA`, `HuggingFaceH4/llava-instruct-mix-vsft` (TRL-ready chat format) |
| LLM SFT | `HuggingFaceH4/no_robots` (10K; hand-written), `tatsu-lab/alpaca` (52K), `HuggingFaceH4/ultrachat_200k` (207K) |
| LLM DPO | `trl-lib/ultrafeedback_binarized` (TRL-formatted), `HuggingFaceH4/ultrafeedback_binarized` |
| LLM GRPO | `openai/gsm8k` (7,473 maths problems) |

Model-specific: ImageNet-pretrained classifiers need `ignore_mismatched_sizes=True` when the number of labels changes. DETR converges slowly (often 50+ epochs); YOLOS-tiny is fastest for experiments. Match SegFormer variants to their pre-training data (ADE20K or Cityscapes).

## Expected-results sanity ranges

- Image classification on a small dataset with augmentation: should approach published results for that dataset; a fresh classification head starts near chance (1 ÷ number of classes) before training.
- VQA v2 with a small VLM, 10K training samples, 1 epoch: zero-shot about 55–65% accuracy; after LoRA SFT about 58–73%.
- Training loss should fall within the first 10–20 logged steps.

These are rough sanity checks from the original skill's experience, not promises; never report them as the student's result.
