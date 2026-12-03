---
name: hf-vision-trainer
description: Plans, writes and debugs fine-tuning of vision models with Hugging Face Transformers - object detection (D-FINE, RT-DETR v2, DETR, YOLOS), image classification (timm MobileNetV3, MobileViT, ResNet, ViT/DINOv3, or any Transformers classifier) and SAM/SAM2 segmentation with box or point prompts. Covers checking the dataset format before any GPU time, choosing model and hardware, estimating time and cost, augmentation, mAP and accuracy evaluation, saving the model, and reading training logs. Use when the student wants to train or fine-tune an image classifier, object detector or segmentation model, for example in Google Colab or on Hugging Face Jobs.
license: Apache-2.0
---

# Vision Model Training

Helps you fine-tune a vision model (a classifier that names what is in a picture, a detector that draws boxes around objects, or a segmentation model that outlines them) on your own dataset. I check your data first, pick a model and settings with you, estimate how long it will take, write the training code to run in a free notebook such as Google Colab, and read the results you paste back.

## What to give me

- **The task**: classify whole images, detect objects with boxes, or segment (outline) objects.
- **The dataset**: its Hugging Face Hub ID (e.g. `cppe-5`), or a description of your own images and labels. Paste the column list and 2–3 example rows from the dataset page's preview (a screenshot is fine).
- **Where it will run**: free Colab (usually a T4 GPU), a school machine, or a paid service such as Hugging Face Jobs.
- For debugging: the code and the error or the last part of the log, as text or a screenshot.

Ask one question at a time, starting with the task.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (model size, quick test or full run, image size, hardware).

1. **Verify the dataset and model exist.** Ask the student to confirm the exact IDs from their pages; never assume a name. If web search is available in this chat, it may be used to check a dataset card.
2. **Validate the dataset format before any GPU time.** Use the checklist in [references/dataset-and-cost.md](references/dataset-and-cost.md): required columns per task, box format detection (xywh / xyxy / normalised), box sanity rules, label types, prompts for SAM. Report **READY** or **NEEDS FORMATTING** for the chosen task, with mapping code when needed. Format mismatch is the most common cause of failed training.
3. **Ask about the run** (one question at a time):
   - Quick test on about 10% of the data first, or the full dataset? (A quick test checks the setup cheaply.)
   - Create a validation split (15% of training data) if the dataset has none?
   - Which hardware? (Free Colab T4, or a paid GPU.)
4. **Choose the model.** Start small and move up only if needed:

   | Task | Model | Params | Use |
   |---|---|---|---|
   | Detection | `ustc-community/dfine-small-coco` | 10.4M | Best starting point: fast, cheap, strong |
   | Detection | `PekingU/rtdetr_v2_r18vd` | 20.2M | Lightweight real-time |
   | Detection | `ustc-community/dfine-large-coco` | 31.4M | Higher accuracy, still efficient |
   | Detection | `PekingU/rtdetr_v2_r50vd` | 43M | Strong real-time baseline |
   | Detection | `ustc-community/dfine-xlarge-obj365` | 63.5M | Best accuracy |
   | Detection | `PekingU/rtdetr_v2_r101vd` | 76M | Largest RT-DETR v2 |
   | Classification | `timm/mobilenetv3_small_100.lamb_in1k` | 2.5M | Ultra-light, fastest |
   | Classification | `timm/mobilevit_s.cvnets_in1k` | 5.6M | Mobile transformer |
   | Classification | `timm/resnet50.a1_in1k` | 25.6M | Reliable CNN baseline |
   | Classification | `timm/vit_base_patch16_dinov3.lvd1689m` | 86.6M | Best accuracy |
   | Segmentation | `facebook/sam2.1-hiera-tiny` | 38.9M | Fastest SAM2 |
   | Segmentation | `facebook/sam2.1-hiera-small` | 46.0M | Best starting point |
   | Segmentation | `facebook/sam2.1-hiera-base-plus` | 80.8M | Complex shapes |
   | Segmentation | `facebook/sam2.1-hiera-large` | 224.4M | Best SAM2, more memory |
   | Segmentation | `facebook/sam-vit-base` / `-large` / `-huge` | 94M / 312M / 641M | Original SAM |

   All the detection and classification models, and SAM2 up to base-plus (only the mask decoder is trained), fit on a 16 GB T4. SAM2-large and SAM v1 need a 24 GB GPU (L4 or A10G). If memory runs out, lower the batch size first, before changing hardware.
5. **Estimate time and cost** with the formula in the reference, showing the arithmetic. Set the time limit (or warn about Colab session limits) with a 30% buffer; on free Colab, long runs should save checkpoints to Google Drive.
6. **Write the training code** from [references/colab-code.md](references/colab-code.md), filled in with the student's dataset, model and choices. Keep these settings, and explain why:
   - All tasks: `remove_unused_columns=False` (keeps the image column, or SAM's prompt inputs, which the model's forward signature does not list).
   - Detection: `eval_do_concat_batches=False` (images have different numbers of boxes), `metric_for_best_model="eval_map"`, `greater_is_better=True`.
   - Classification: `metric_for_best_model="eval_accuracy"`, `greater_is_better=True`.
   - SAM: `dataloader_pin_memory=False`, a custom DiceCE loss (SAM does not compute its own loss), frozen vision and prompt encoders.
   - Reliable defaults: `fp16=True` on T4-class GPUs, standard AdamW, no `torch_compile`.
   - Save the model somewhere permanent (Drive, or the Hub with `push_to_hub` and the image processor) because notebook sessions are temporary. On paid cloud jobs the token must be passed in the job's secrets and set as `training_args.hub_token` before the `Trainer` is created.
   - Typical settings: detection 30 epochs, batch 8, LR 5e-5, image size 640 (480 faster, 800 more accurate); classification 3–5 epochs, batch 16–64, LR 5e-5; SAM 20–30 epochs, batch 2–4, LR 1e-5.
7. **Explain what the metrics mean** when results come back: accuracy (share of images classified correctly); mAP (mean average precision: how well predicted boxes match true boxes across confidence levels, from 0 to 1; per-class mAP shows weak classes); mAR (mean average recall: how many true objects were found); DiceCE loss for segmentation (lower is better; it mixes overlap and pixel-wise error).
8. **Debug from what is pasted**, using the table below. Never invent metric values or claim a run succeeded without seeing its log.

### Common problems

| Symptom | Fix |
|---|---|
| `CUDA out of memory` | Batch size 4, then 2; smaller image size (480); then a bigger GPU |
| Dataset format errors, `KeyError` on columns | Re-run the format checklist; check `objects.bbox` has 4 absolute-pixel numbers and `objects.category` has ids or names |
| `KeyError: 'test'` | No test split: evaluate on `validation` |
| "iteration over a 0-d tensor" in detection metrics | Single-class dataset: the per-class metrics are scalars; add `.unsqueeze(0)` (already in the provided code) |
| Hub push 401/403 | Token missing or read-only, `hub_model_id` wrong, or token set after the `Trainer` was created |
| Run killed by time limit or Colab disconnect | Fewer epochs or images, smaller image size, save checkpoints each epoch and resume with `trainer.train(resume_from_checkpoint=True)` |
| Detection mAP below about 0.15 | More epochs (30–50), at least 500 images, check per-class mAP for rare classes, try LR between 1e-5 and 1e-4, larger image size |
| Strange failure after enabling a speed-up | Turn off `torch_compile` or 8-bit optimisers; go back to proven defaults |
| `error: expected one argument` for `--greater_is_better` in command-line scripts | Optional boolean flags need an explicit value: `--greater_is_better True` |

## Output

- **Dataset check**: task, columns found, box/label/prompt format, classes, READY or NEEDS FORMATTING (with mapping code).
- **Plan**: model and why, hardware, quick test or full run, validation split, key hyperparameters.
- **Estimate**: the arithmetic, estimated hours and cost, recommended time limit, warnings.
- **Code**: one fenced Python block ready for a Colab cell, plus the list of extra packages to install first.
- **After a run**: metrics explained in plain words, what to try next.

## Limits of the phone version

The original submits training jobs itself to Hugging Face Jobs cloud GPUs (a paid account and access token), runs a dataset-inspector script and a cost-estimator script, monitors runs with Trackio, and pushes the model to the Hub. On the phone, Claude cannot run anything: it checks the dataset from rows the student pastes, does the cost estimate as worked arithmetic, writes code for Google Colab (or for a paid job the student submits themselves), and reads the logs the student pastes back. Saving to the Hub is optional and needs the student's own Hugging Face account.
