# Ready-to-run training code for Google Colab

Each script is adapted from the original skill's production training scripts, shortened for a single Colab notebook. How to run, from a phone browser:

1. Open a new Colab notebook. Menu: Runtime → Change runtime type → GPU (usually a T4).
2. First cell: install the extra packages named at the top of the script with pip (Colab already has `torch`, `torchvision`, `transformers` and `datasets`; upgrading `transformers` is recommended because D-FINE, RT-DETR v2 and SAM2 need a recent version).
3. Second cell: paste the script, edit the CONFIG block, run.
4. Copy the printed log (especially the first lines and the final metrics) back into the chat.

Colab sessions are temporary: files disappear when the session ends. To keep the model, either save `OUTPUT_DIR` to Google Drive (mount it from the Files panel) or, if the student has a free Hugging Face account, log in with `huggingface_hub.notebook_login()` and set `PUSH = True` with a `HUB_ID` like `"their-username/model-name"`.

## A. Image classification

Extra packages: `timm` (for `timm/` models).

```python
import numpy as np, torch
from datasets import load_dataset
from torchvision.transforms import (CenterCrop, Compose, Normalize, RandomHorizontalFlip,
                                    RandomResizedCrop, Resize, ToTensor)
from transformers import (AutoImageProcessor, AutoModelForImageClassification,
                          DefaultDataCollator, Trainer, TrainingArguments)

# ---- CONFIG ----
MODEL = "timm/mobilenetv3_small_100.lamb_in1k"   # fast start; later resnet50 / DINOv3 ViT
DATASET = "ethz/food101"                         # check the exact ID on the dataset page
IMAGE_COL, LABEL_COL = "image", "label"
MAX_TRAIN = 3000          # None = all; small number = quick test run
EPOCHS, BATCH, LR = 5, 32, 5e-5
OUTPUT_DIR, PUSH, HUB_ID = "classifier", False, None

ds = load_dataset(DATASET)
feat = ds["train"].features[LABEL_COL]
if hasattr(feat, "names"):
    names = feat.names
else:
    names = sorted({str(x) for x in ds["train"][LABEL_COL]})
id2label = dict(enumerate(names)); label2id = {v: k for k, v in id2label.items()}
if isinstance(ds["train"][0][LABEL_COL], str):
    ds = ds.map(lambda ex: {LABEL_COL: label2id[ex[LABEL_COL]]})
ds["train"] = ds["train"].shuffle(seed=42)
if "validation" not in ds:
    split = ds["train"].train_test_split(test_size=0.15, seed=42)
    ds["train"], ds["validation"] = split["train"], split["test"]
if MAX_TRAIN:
    ds["train"] = ds["train"].select(range(min(MAX_TRAIN, len(ds["train"]))))
    ds["validation"] = ds["validation"].select(range(min(MAX_TRAIN // 5, len(ds["validation"]))))
print(f"classes={len(names)} train={len(ds['train'])} val={len(ds['validation'])}")

processor = AutoImageProcessor.from_pretrained(MODEL)
def _get(s, k):
    try:
        return s[k]
    except Exception:
        return getattr(s, k, None)
size = getattr(processor, "size", None)       # timm processors may have none: use 224
se = _get(size, "shortest_edge") if size is not None else None
h, w = (_get(size, "height"), _get(size, "width")) if size is not None else (None, None)
img_size = se or ((h, w) if h and w else 224)
mean = getattr(processor, "image_mean", None) or [0.485, 0.456, 0.406]
std = getattr(processor, "image_std", None) or [0.229, 0.224, 0.225]
norm = Normalize(mean=mean, std=std)
resize = int(img_size / 0.875) if isinstance(img_size, int) else tuple(int(s / 0.875) for s in img_size)
train_tf = Compose([RandomResizedCrop(img_size), RandomHorizontalFlip(), ToTensor(), norm])
val_tf = Compose([Resize(resize), CenterCrop(img_size), ToTensor(), norm])

def prep(tf):
    return lambda b: {"pixel_values": [tf(im.convert("RGB")) for im in b[IMAGE_COL]],
                      "labels": b[LABEL_COL]}
ds["train"].set_transform(prep(train_tf))
ds["validation"].set_transform(prep(val_tf))

model = AutoModelForImageClassification.from_pretrained(
    MODEL, num_labels=len(names), id2label=id2label, label2id=label2id,
    ignore_mismatched_sizes=True)   # new classifier head for your classes

def compute_metrics(p):
    return {"accuracy": float((np.argmax(p.predictions, axis=1) == p.label_ids).mean())}

args = TrainingArguments(
    output_dir=OUTPUT_DIR, num_train_epochs=EPOCHS, learning_rate=LR,
    per_device_train_batch_size=BATCH, per_device_eval_batch_size=BATCH,
    eval_strategy="epoch", save_strategy="epoch", save_total_limit=2,
    load_best_model_at_end=True, metric_for_best_model="eval_accuracy", greater_is_better=True,
    remove_unused_columns=False,            # keep the image column for pixel_values
    fp16=torch.cuda.is_available(), dataloader_num_workers=2, report_to="none",
    push_to_hub=PUSH, hub_model_id=HUB_ID)

trainer = Trainer(model=model, args=args, train_dataset=ds["train"], eval_dataset=ds["validation"],
                  processing_class=processor, data_collator=DefaultDataCollator(),
                  compute_metrics=compute_metrics)
trainer.train()
print(trainer.evaluate())
trainer.save_model(OUTPUT_DIR)
if PUSH:
    trainer.push_to_hub(finetuned_from=MODEL, dataset=DATASET, tags=["image-classification"])
```

## B. Object detection

Extra packages: `albumentations`, `torchmetrics`, `pycocotools`. Set `BOX_FORMAT` from the dataset check ("xywh" for COCO, "xyxy" for Pascal VOC).

```python
import math, numpy as np, torch, albumentations as A
from functools import partial
from datasets import load_dataset
from transformers import AutoImageProcessor, AutoModelForObjectDetection, Trainer, TrainingArguments
from transformers.image_transforms import center_to_corners_format
from torchmetrics.detection.mean_ap import MeanAveragePrecision

# ---- CONFIG ----
MODEL = "ustc-community/dfine-small-coco"   # best starting point
DATASET = "cppe-5"
BOX_FORMAT = "xywh"
SIZE = 640                                  # 480 = faster, 800 = more accurate
MAX_TRAIN = None
EPOCHS, BATCH, LR = 30, 8, 5e-5
OUTPUT_DIR, PUSH, HUB_ID = "detector", False, None

ds = load_dataset(DATASET)
if "validation" not in ds:
    split = ds["train"].train_test_split(test_size=0.15, seed=42)
    ds["train"], ds["validation"] = split["train"], split["test"]

# category names (ClassLabel, or discovered from the data)
names = None
try:
    obj = ds["train"].features["objects"]
    cat = obj["category"].feature if isinstance(obj, dict) else obj.feature["category"]
    names = getattr(cat, "names", None)
except (AttributeError, KeyError, TypeError):
    pass
if names is None:
    seen = {c for ex in ds["train"] for c in ex["objects"]["category"]}
    names = sorted(seen) if all(isinstance(c, str) for c in seen) else [f"class_{i}" for i in range(max(seen) + 1)]
id2label = dict(enumerate(names)); label2id = {v: k for k, v in id2label.items()}
if isinstance(ds["train"][0]["objects"]["category"][0], str):
    def remap(ex):
        ex["objects"]["category"] = [label2id[c] for c in ex["objects"]["category"]]
        return ex
    ds = ds.map(remap)

def sanitize(ex):
    """Convert to xywh, clip to the image, drop invalid or tiny boxes."""
    W, H = ex["image"].size
    o = ex["objects"]; n = len(o["bbox"]); keep, boxes = [], []
    for i, b in enumerate(o["bbox"]):
        if len(b) != 4 or not all(math.isfinite(float(v)) for v in b):
            continue
        x, y, c, d = map(float, b)
        w, h = (c - x, d - y) if BOX_FORMAT == "xyxy" else (c, d)
        if w <= 0 or h <= 0:
            continue
        x, y = max(0.0, x), max(0.0, y)
        if x >= W or y >= H:
            continue
        w, h = min(w, W - x), min(h, H - y)
        if w * h < 1:
            continue
        keep.append(i); boxes.append([x, y, w, h])
    new = {k: ([v[j] for j in keep] if isinstance(v, list) and len(v) == n else v) for k, v in o.items()}
    new["bbox"] = boxes; new["area"] = [b[2] * b[3] for b in boxes]
    ex["objects"] = new
    return ex

for s in ("train", "validation"):
    before = len(ds[s])
    ds[s] = ds[s].map(sanitize).filter(lambda ex: len(ex["objects"]["bbox"]) > 0)
    print(f"{s}: kept {len(ds[s])} of {before} images with valid boxes")
if MAX_TRAIN:
    ds["train"] = ds["train"].select(range(min(MAX_TRAIN, len(ds["train"]))))

processor = AutoImageProcessor.from_pretrained(
    MODEL, do_resize=True, size={"max_height": SIZE, "max_width": SIZE},
    do_pad=True, pad_size={"height": SIZE, "width": SIZE})

train_aug = A.Compose([
    A.Compose([A.SmallestMaxSize(max_size=SIZE, p=1.0),
               A.RandomSizedBBoxSafeCrop(height=SIZE, width=SIZE, p=1.0)], p=0.2),
    A.OneOf([A.Blur(blur_limit=7, p=0.5), A.MotionBlur(blur_limit=7, p=0.5),
             A.Defocus(radius=(1, 5), alias_blur=(0.1, 0.25), p=0.1)], p=0.1),
    A.Perspective(p=0.1), A.HorizontalFlip(p=0.5),
    A.RandomBrightnessContrast(p=0.5), A.HueSaturationValue(p=0.1),
], bbox_params=A.BboxParams(format="coco", label_fields=["category"], clip=True, min_area=25))
val_aug = A.Compose([A.NoOp()], bbox_params=A.BboxParams(format="coco", label_fields=["category"], clip=True))

def transform(batch, aug):
    images, anns = [], []
    ids = batch["image_id"] if "image_id" in batch else range(len(batch["image"]))
    for iid, img, o in zip(ids, batch["image"], batch["objects"]):
        out = aug(image=np.array(img.convert("RGB")), bboxes=o["bbox"], category=o["category"])
        images.append(out["image"])
        anns.append({"image_id": iid, "annotations": [
            {"image_id": iid, "category_id": c, "iscrowd": 0, "area": b[2] * b[3], "bbox": list(b)}
            for c, b in zip(out["category"], out["bboxes"])]})
    res = processor(images=images, annotations=anns, return_tensors="pt")
    res.pop("pixel_mask", None)
    return res

ds["train"] = ds["train"].with_transform(partial(transform, aug=train_aug))
ds["validation"] = ds["validation"].with_transform(partial(transform, aug=val_aug))

def collate(batch):
    return {"pixel_values": torch.stack([x["pixel_values"] for x in batch]),
            "labels": [x["labels"] for x in batch]}

@torch.no_grad()
def compute_metrics(ev, threshold=0.0):
    from transformers.utils import ModelOutput
    preds, targets = ev.predictions, ev.label_ids
    sizes, tgt, prd = [], [], []
    for batch in targets:
        sizes.append(torch.tensor(np.array([x["orig_size"] for x in batch])))
        for t in batch:
            h, w = t["orig_size"]
            boxes = center_to_corners_format(torch.tensor(t["boxes"])) * torch.tensor([[w, h, w, h]])
            tgt.append({"boxes": boxes, "labels": torch.tensor(t["class_labels"])})
    for batch, ts in zip(preds, sizes):
        out = ModelOutput(logits=torch.tensor(batch[1]), pred_boxes=torch.tensor(batch[2]))
        prd.extend(processor.post_process_object_detection(out, threshold=threshold, target_sizes=ts))
    m = MeanAveragePrecision(box_format="xyxy", class_metrics=True)
    m.update(prd, tgt)
    r = m.compute()
    classes, mp, mr = r.pop("classes"), r.pop("map_per_class"), r.pop("mar_100_per_class")
    if classes.dim() == 0:                      # single-class datasets return scalars
        classes, mp, mr = classes.unsqueeze(0), mp.unsqueeze(0), mr.unsqueeze(0)
    for c, a, b in zip(classes, mp, mr):
        r[f"map_{id2label[c.item()]}"], r[f"mar_100_{id2label[c.item()]}"] = a, b
    return {k: round(v.item(), 4) for k, v in r.items()}

model = AutoModelForObjectDetection.from_pretrained(
    MODEL, id2label=id2label, label2id=label2id, ignore_mismatched_sizes=True)

args = TrainingArguments(
    output_dir=OUTPUT_DIR, num_train_epochs=EPOCHS, learning_rate=LR,
    per_device_train_batch_size=BATCH, per_device_eval_batch_size=BATCH,
    eval_strategy="epoch", save_strategy="epoch", save_total_limit=2,
    load_best_model_at_end=True, metric_for_best_model="eval_map", greater_is_better=True,
    remove_unused_columns=False,      # keep the image column
    eval_do_concat_batches=False,     # images have different numbers of boxes
    fp16=torch.cuda.is_available(), dataloader_num_workers=2, report_to="none",
    push_to_hub=PUSH, hub_model_id=HUB_ID)

trainer = Trainer(model=model, args=args, train_dataset=ds["train"], eval_dataset=ds["validation"],
                  processing_class=processor, data_collator=collate, compute_metrics=compute_metrics)
trainer.train()
print(trainer.evaluate())
trainer.save_model(OUTPUT_DIR)
if PUSH:
    trainer.push_to_hub(finetuned_from=MODEL, dataset=DATASET, tags=["object-detection"])
```

## C. SAM / SAM2 segmentation (box prompts)

Extra packages: `monai` (for the DiceCE loss). Only the mask decoder is trained; the image and prompt encoders stay frozen.

```python
import json, numpy as np, torch, torch.nn.functional as F, monai
from torch.utils.data import Dataset
from datasets import load_dataset
from transformers import Sam2Model, Sam2Processor, Trainer, TrainingArguments

# ---- CONFIG ----
MODEL = "facebook/sam2.1-hiera-small"     # SAM v1 models need SamModel / SamProcessor instead
DATASET = "merve/MicroMat-mini"
IMAGE_COL, MASK_COL, PROMPT_COL = "image", "mask", "prompt"   # prompt = JSON {"bbox": [x0,y0,x1,y1]}
EPOCHS, BATCH, LR = 30, 4, 1e-5
OUTPUT_DIR = "sam2-finetuned"

ds = load_dataset(DATASET)
split = ds["train"].train_test_split(test_size=0.1, seed=42)
train_ds, val_ds = split["train"], split["test"]
processor = Sam2Processor.from_pretrained(MODEL)

class SAMDataset(Dataset):
    def __init__(self, d): self.d = d
    def __len__(self): return len(self.d)
    def __getitem__(self, i):
        item = self.d[i]; img = item[IMAGE_COL]
        p = item[PROMPT_COL]; p = json.loads(p) if isinstance(p, str) else p
        box = p.get("bbox") or p.get("box")
        inputs = processor(img, input_boxes=[[box]], return_tensors="pt")
        m = np.array(item[MASK_COL]); m = m[:, :, 0] if m.ndim == 3 else m
        inputs["labels"] = (m > 0).astype(np.float32)
        inputs["original_image_size"] = torch.tensor(img.size[::-1])
        return inputs

def collate(batch):
    labels = torch.cat([F.interpolate(torch.as_tensor(x["labels"])[None, None].float(),
                                      size=(256, 256), mode="nearest") for x in batch]).long()
    return {"pixel_values": torch.cat([x["pixel_values"] for x in batch]),
            "original_sizes": torch.stack([x["original_sizes"] for x in batch]),
            "input_boxes": torch.cat([x["input_boxes"] for x in batch]),
            "labels": labels,
            "original_image_size": torch.stack([x["original_image_size"] for x in batch]),
            "multimask_output": False}

model = Sam2Model.from_pretrained(MODEL)
for name, prm in model.named_parameters():
    if name.startswith("vision_encoder") or name.startswith("prompt_encoder"):
        prm.requires_grad_(False)

seg_loss = monai.losses.DiceCELoss(sigmoid=True, squared_pred=True, reduction="mean")
def compute_loss(outputs, labels, num_items_in_batch=None):
    return seg_loss(outputs.pred_masks.squeeze(1), labels.float())

args = TrainingArguments(
    output_dir=OUTPUT_DIR, num_train_epochs=EPOCHS, per_device_train_batch_size=BATCH,
    learning_rate=LR, weight_decay=0, logging_steps=1, save_strategy="epoch", save_total_limit=2,
    remove_unused_columns=False,      # keep input_boxes / original_sizes
    dataloader_pin_memory=False,      # avoids pin_memory issues with the custom collator
    report_to="none")
trainer = Trainer(model=model, args=args, train_dataset=SAMDataset(train_ds),
                  data_collator=collate, compute_loss_func=compute_loss)
trainer.train()
trainer.save_model(OUTPUT_DIR)
processor.save_pretrained(OUTPUT_DIR)
```

For point prompts, pass `input_points=[[point_list]]` to the processor instead of `input_boxes`, and collate `input_points` (and `input_labels` if present) instead of `input_boxes`.

To compare before and after training on one validation image: run the processor with the box, call the model under `torch.no_grad()`, then `processor.post_process_masks(outputs.pred_masks.cpu(), inputs["original_sizes"])[0]`, threshold at 0, and overlay the mask on the image.

These scripts were not run as part of this skill; tell the student to report any error so it can be fixed together.
