# Dataset checks and time/cost estimates

## 1. Dataset format checklist

Validate the format **before** any GPU time: format mismatch is the number one cause of failed training runs. Ask the student to paste the dataset's column list and 2–3 example rows (from the dataset page's preview, or from `print(ds["train"].features)` and `print(ds["train"][0])` in Colab). Then report each task as **READY** or **NEEDS FORMATTING**, with the mapping code when needed.

### Image classification
- An image column: `image` (also accept `img`, `picture`, `photo`).
- A label column: `label` (also `labels`, `class`, `fine_label`). Integer IDs, strings, or `ClassLabel` with names. Strings are remapped to integer IDs.
- Report: number of classes and their names; whether a validation split exists (if not, split off 15% of train).
- Check class balance if the counts are visible: a class with very few images will be learned poorly.

### Object detection
- An image column, and an annotation column `objects` with sub-fields `bbox` and `category` (optionally `area`; `image_id` is generated if missing).
- Separate `bbox` and `category` columns must be combined into `objects` (mapping code below).
- **Bounding box format** (each box must be 4 numbers):
  - `[x_min, y_min, width, height]` = **xywh (COCO)**; `[x_min, y_min, x_max, y_max]` = **xyxy (Pascal VOC)**; `[x_center, y_center, w, h]` in 0–1 = **YOLO (normalised)**.
  - Detection rule: if the third value is less than the first, or the fourth less than the second, it cannot be xyxy, so it is xywh. If all four are between 0 and 1, it is normalised. Otherwise it is ambiguous: use the image size. If x + w would overshoot the image width by more than 5% while x_max alone fits, it is xyxy; if x_max overshoots but x + w fits, it is xywh. If still ambiguous, ask the student or check the dataset card.
- **Box sanity**: drop boxes that are not 4 numbers, contain NaN/infinity, have zero or negative width/height, start outside the image, or have area under 1 pixel; clip boxes to the image; drop images left with no boxes, and report how many were dropped. Warn if coordinates exceed 1.5 times the image size.
- Report: box format, number of classes (and names), average/min/max objects per image.
- Categories may be integers or strings; strings are remapped to integer IDs.

### SAM / SAM2 segmentation
- An image column; a **mask** column (`mask`, also `segmentation`, `alpha`, `matte`) holding a binary ground-truth mask.
- A **prompt**: a `prompt` column holding JSON like `{"bbox": [x0, y0, x1, y1]}` or `{"point": [x, y]}`, or a dedicated `bbox` column, or a `point` column (`[x, y]` or `[[x, y], ...]`).
- Prompt boxes must be **xyxy in absolute pixels**. Check each example box: 4 finite numbers, x1 > x0 and y1 > y0.

### Mapping code: separate columns into `objects`

```python
def to_objects(example):
    boxes = example["bbox"]          # list of boxes for this image
    cats = example["category"]       # list of class ids or names
    example["objects"] = {
        "bbox": boxes,
        "category": cats,
        "area": [b[2] * b[3] for b in boxes],   # if boxes are xywh
    }
    return example

ds = ds.map(to_objects)
```

## 2. Time and cost estimate

The original ships a calculator built from empirical calibration. Use it as worked arithmetic (show the steps), and call the result an estimate.

```
steps per epoch   = images / batch_size
model factor      = (params_in_millions / 30) ^ 0.6
image factor      = (image_size / 640) ^ 2
batch factor      = (batch_size / 8) ^ 0.7
seconds per step  = 0.8 × model factor × image factor × batch factor
training seconds  = steps per epoch × epochs × seconds per step × hardware multiplier
total seconds     = training seconds × 1.10 (evaluation) + 300 (loading and saving)
cost              = total hours × price per hour
recommended time limit = total hours × 1.3 (30% buffer)
```

Hardware multipliers (A10G = 1.0): T4 2.0 · L4 1.2 · A10G 1.0 · L40S 0.7 · A100 0.5 · 4×L4 0.5 · 2×A10G 0.6 · 4×A10G 0.4 · 4×L40S 0.25 · 4×A100 0.2. A free Colab GPU is usually a T4: use 2.0.

Hugging Face Jobs prices used by the original (per hour, may have changed): t4-small 0.40, t4-medium 0.60, l4x1 0.80, a10g-small 1.00, a10g-large 1.50, l40sx1 1.80, a100-large 2.50, l4x4 3.80, a10g-largex2 3.00, a10g-largex4 5.00, l40sx4 8.30, a100x4 10.00 (US dollars). Colab's free tier costs nothing but has session limits.

Model sizes (millions of parameters): D-FINE small 10.4, large 31.4, xlarge 63.5; RT-DETR v2 r18vd 20.2, r50vd 43.0, r101vd 76.0; DETR ResNet-50 41.3, ResNet-101 60.2; YOLOS tiny 6.5, small 30.7; MobileNetV3 small 2.5; MobileViT-S 5.6; ResNet-50 25.6; ViT-Base 86.6; SAM ViT-B 93.7, ViT-L 312.3, ViT-H 641.1; SAM2.1 hiera tiny 38.9, small 46.0, base-plus 80.8, large 224.4. Unknown model: assume 30.

Warnings to give:
- Estimate over 6 hours: reduce epochs or image size, do a 10% test run first, or use faster hardware (on Colab free, sessions disconnect: save checkpoints to Google Drive).
- Model over 50M parameters on a T4: if out of memory, reduce batch size (4, then 2), reduce image size (480), or use a bigger GPU.

**Worked example.** D-FINE small (10.4M), 1,000 images, 30 epochs, 640 px, batch 8, T4:
- steps/epoch = 1000 / 8 = 125; total steps = 3,750
- model factor = (10.4/30)^0.6 = 0.530; image and batch factors = 1
- seconds/step = 0.8 × 0.530 = 0.424; × T4 multiplier 2.0 = 0.847
- training = 3,750 × 0.847 = 3,178 s; total = 3,178 × 1.1 + 300 = 3,795 s ≈ 1.05 h
- cost on t4-small ≈ 1.05 × 0.40 ≈ 0.42 dollars; recommended limit ≈ 1.4 h

Rough time-limit guide for object detection: quick test (100–200 images, 5–10 epochs) 1 h; development (500–1K images, 15–20 epochs) 2–3 h; production (1K–5K images, 30 epochs) 4–6 h; large (5K+ images) 6–12 h. Add 30% for loading, preprocessing and saving.

## 3. Reliability principles (from production failures)

1. **Verify before use.** Never assume a dataset or model name exists; check the exact ID on its page. Typos and renamed datasets fail jobs immediately.
2. **Reliability over speed.** Default to proven settings: `optim="adamw_torch"`, `fp16=True` on T4/A10G, modest `dataloader_num_workers` (2 on Colab). Leave `torch_compile` off (it failed fatally on T4 and was misdiagnosed as a dataset problem for hours); mention it only as an optional speed-up on H100-class GPUs.
3. **Self-contained scripts.** Keep every import and dependency; do not "simplify" by removing parts.
4. **Clear error context.** Log dataset sizes, class counts and the config at the start, so a failure can be diagnosed from the log.
5. **Test the happy path first** on a known-good dataset or a small subset before the full run.
