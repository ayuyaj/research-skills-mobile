# Colab notebook template: image classification

A scaffold for the most common first project (fine-tuning an image classifier). Structure, smoke test, logging and evaluation can be copied. The **ML-specific parts** (transforms, model-loading options, collator, metrics, hyperparameters) must be checked against the live model card and the Hugging Face image-classification guide before use; replace them wherever the live sources differ, and note the source URL in a comment.

All settings live in one `CFG` dictionary at the top. Never scatter hard-coded values through later cells.

Runtime: in Colab choose **Runtime → Change runtime type → GPU**. Colab already includes `torch`, `torchvision`, `transformers` and `datasets`; this template needs nothing else. (For LoRA or LLM work, the first cell must run `!pip install -q peft trl`.)

```python
# Cell 1 — check the GPU (paste the output back into the chat)
!nvidia-smi
```

```python
# Cell 2 — settings (the only place to change values)
CFG = dict(
    model_id="google/vit-base-patch16-224",
    dataset_id="beans",
    n_train=1000, n_eval=200,          # small first run; raise later
    epochs=3, lr=5e-5, batch=16, grad_accum=1,
    warmup_ratio=0.1, weight_decay=0.01, scheduler="cosine",
    gradient_checkpointing=False,
    seed=42, output_dir="out",
    push_to_hub=False, hub_repo=None,   # e.g. "your-username/vit-beans-finetuned"
)
# Sources used (fill in): model card URL, HF task guide URL
```

```python
# Cell 3 — load data and CHECK COLUMNS before anything else
import numpy as np, torch
from datasets import load_dataset

ds = load_dataset(CFG["dataset_id"])
print(ds)                                  # splits and row counts
print(ds["train"].features)                # column names and types
label_col = "label" if "label" in ds["train"].column_names else "labels"
names = ds["train"].features[label_col].names
id2label = {i: n for i, n in enumerate(names)}
label2id = {n: i for i, n in id2label.items()}
eval_split = "validation" if "validation" in ds else "test"
train_ds = ds["train"].shuffle(seed=CFG["seed"]).select(range(min(CFG["n_train"], len(ds["train"]))))
eval_ds = ds[eval_split].shuffle(seed=CFG["seed"]).select(range(min(CFG["n_eval"], len(ds[eval_split]))))
print("classes:", names, "| train:", len(train_ds), "| eval:", len(eval_ds))
```

```python
# Cell 4 — transforms: augmentation for training, deterministic for evaluation
# [check live] HF image-classification guide; augmentation matters a lot on small data
from transformers import AutoImageProcessor
from torchvision.transforms import (CenterCrop, Compose, Normalize, RandomHorizontalFlip,
                                    RandomResizedCrop, Resize, ToTensor)

processor = AutoImageProcessor.from_pretrained(CFG["model_id"])
size = processor.size.get("shortest_edge") or processor.size["height"]
normalize = Normalize(mean=processor.image_mean, std=processor.image_std)
train_tf = Compose([RandomResizedCrop(size), RandomHorizontalFlip(), ToTensor(), normalize])
eval_tf = Compose([Resize(size), CenterCrop(size), ToTensor(), normalize])

def with_transform(tf):
    def apply(batch):
        batch["pixel_values"] = [tf(img.convert("RGB")) for img in batch["image"]]
        return batch
    return apply

train_ds.set_transform(with_transform(train_tf))
eval_ds.set_transform(with_transform(eval_tf))

def collate(examples):
    return {"pixel_values": torch.stack([e["pixel_values"] for e in examples]),
            "labels": torch.tensor([e[label_col] for e in examples])}
```

```python
# Cell 5 — model, metrics, training arguments
# [check live] model card for loading options (trust_remote_code, attention implementation)
from transformers import AutoModelForImageClassification, TrainingArguments, Trainer

def load_model():
    # Load in float32; mixed precision is handled by fp16/bf16 below.
    return AutoModelForImageClassification.from_pretrained(
        CFG["model_id"], num_labels=len(names), id2label=id2label, label2id=label2id,
        ignore_mismatched_sizes=True)       # new head for the new label set

def compute_metrics(p):
    preds = np.argmax(p.predictions, axis=-1)
    return {"accuracy": float((preds == p.label_ids).mean())}

gpu = torch.cuda.is_available()
bf16_ok = gpu and torch.cuda.is_bf16_supported()     # the T4 is not, so it uses fp16

def make_args(**override):
    args = dict(
        output_dir=CFG["output_dir"], seed=CFG["seed"],
        per_device_train_batch_size=CFG["batch"], per_device_eval_batch_size=CFG["batch"],
        gradient_accumulation_steps=CFG["grad_accum"],
        gradient_checkpointing=CFG["gradient_checkpointing"],
        learning_rate=CFG["lr"], num_train_epochs=CFG["epochs"],
        warmup_ratio=CFG["warmup_ratio"], weight_decay=CFG["weight_decay"],
        lr_scheduler_type=CFG["scheduler"],
        eval_strategy="epoch", save_strategy="epoch",    # older versions: evaluation_strategy
        load_best_model_at_end=True, metric_for_best_model="accuracy",
        save_total_limit=1, remove_unused_columns=False,
        logging_strategy="steps", logging_steps=10, logging_first_step=True,
        disable_tqdm=True,                                # so the loss is visible in the log
        report_to="none", bf16=bf16_ok, fp16=gpu and not bf16_ok,
    )
    args.update(override)
    return TrainingArguments(**args)

def make_trainer(model, args):
    return Trainer(model=model, args=args, train_dataset=train_ds, eval_dataset=eval_ds,
                   data_collator=collate, compute_metrics=compute_metrics)
```

```python
# Cell 6 — SMOKE TEST: one step on real data. Paste the printed log back.
smoke = make_trainer(load_model(), make_args(max_steps=1, eval_strategy="no",
                                             save_strategy="no", load_best_model_at_end=False))
smoke.train()
print(smoke.state.log_history)
# PASS only if: no exception, loss is finite and not 0.0, grad_norm > 0.
```

```python
# Cell 7 — baseline (before fine-tuning) on the evaluation set
baseline = make_trainer(load_model(), make_args()).evaluate()
print("baseline:", baseline)    # a brand-new head should be near chance: 1 / number of classes
```

```python
# Cell 8 — full training, then evaluation
trainer = make_trainer(load_model(), make_args())
trainer.train()
final = trainer.evaluate()
print("fine-tuned:", final)
print("accuracy: baseline %.3f -> fine-tuned %.3f" % (baseline["eval_accuracy"], final["eval_accuracy"]))
```

```python
# Cell 9 — five inference samples from the evaluation set
model = trainer.model.eval()
raw = ds[eval_split].shuffle(seed=CFG["seed"]).select(range(5))
for ex in raw:
    x = eval_tf(ex["image"].convert("RGB")).unsqueeze(0).to(model.device)
    with torch.no_grad():
        pred = model(pixel_values=x).logits.argmax(-1).item()
    print("true:", id2label[ex[label_col]], "| predicted:", id2label[pred])
```

```python
# Cell 10 — optional: save to the Hugging Face Hub (only if CFG["push_to_hub"])
# Log in with YOUR token in the box Colab shows. Never paste a token into the chat.
from huggingface_hub import notebook_login
notebook_login()
trainer.model.push_to_hub(CFG["hub_repo"])     # weights + config
processor.push_to_hub(CFG["hub_repo"])         # preprocessing settings
# Then add a model card (README) on the Hub page: base model, dataset,
# baseline vs fine-tuned metric, settings, and a usage snippet.
```

## Adapting to other tasks

Tell the student these parts change, and fetch the live guide for each:

- **Object detection** (`huggingface.co/docs/transformers/tasks/object_detection`): processor receives COCO-style annotations; collator pads images to the batch maximum and builds `pixel_mask`, labels stay a list of dicts; `remove_unused_columns=False`, `dataloader_pin_memory=False`; `metric_for_best_model="eval_loss"` and compute mAP@0.5:0.95 (e.g. `torchmetrics` MeanAveragePrecision) after training.
- **Semantic segmentation**: masks as class indices, `ignore_index=255`, primary metric mean IoU.
- **Depth estimation**: labels are depth maps; metrics AbsRel (primary), RMSE, δ < 1.25.
- **VLM or LLM (SFT, DPO, GRPO)**: TRL trainers (`SFTTrainer`, `DPOTrainer`, `GRPOTrainer`) with PEFT LoRA; follow the TRL docs and the model card for chat-template formatting and collator; see the compatibility list in the [fine-tuning reference](finetune-reference.md). For LoRA VLMs, optionally merge the adapter into the base model before saving.

## Run record (fill in after the run)

```markdown
# Run: <model_short_name>
- Model: <model_id> | Task: <task> | Method: <full / LoRA / SFT / DPO / GRPO>
- Dataset: <dataset_id> (train <n>, eval <n>, split used for eval: <name>)
- Hardware: <GPU name, memory> | Precision: <fp16 / bf16 / fp32>
- Settings: epochs <n>, lr <x>, batch <n> x accum <n>, scheduler <name>, seed <n>
- Smoke test: loss <x>, grad_norm <x> (PASS/FAIL)
- Primary metric: baseline <x> -> fine-tuned <x>
- Research sources: <URLs> | Fallbacks used: <slots, or none>
- Hub repo: <URL or "not pushed">
```
