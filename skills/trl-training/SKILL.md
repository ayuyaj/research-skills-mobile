---
name: trl-training
description: Helps plan, write and debug code for post-training language models with the TRL library (Transformers Reinforcement Learning), covering SFT, DPO, GRPO, KTO, on-policy distillation and reward-model training, through the Python API or the trl command line. Use when the student wants to fine-tune a small chat model, prepare a dataset in the right format, choose a training method, or understand an error or log from a TRL run they did elsewhere (for example in Google Colab).
license: Apache-2.0
---

# Post-Training Language Models with TRL

Helps you choose a training method for a language model, put your data in the right shape, and write a short, correct TRL script you can run in a free notebook such as Google Colab. It also reads the errors and logs you paste back.

## What to give me

- What you want the model to do differently (e.g. "answer like a friendly tutor", "prefer short answers", "solve maths problems with a checkable answer").
- What data you have, or could make: paste 2–3 example rows, or describe the columns.
- Optionally: the model you want to start from, and where you will run it (Colab free GPU, a school computer, a cloud account).
- For debugging: the code and the full error message or the last part of the training log, pasted as text or as a screenshot.

Ask for missing pieces one at a time, starting with the goal.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (method, model size, data).

1. **Pin down the goal and data.** Restate the goal in one sentence. Look at the example rows the student gave.
2. **Choose the trainer.** In TRL each method pairs a `*Trainer` class with a `*Config` dataclass. The configs extend `transformers.TrainingArguments`, so every argument from that class (learning rate, batch size, epochs, logging, saving) works in any trainer config. Match the data to the trainer:

   | Trainer | What it teaches | Dataset type it needs |
   |---|---|---|
   | `SFTTrainer` (supervised fine-tuning: copy good examples) | imitate example answers | language modeling (`messages` or `text`) or prompt-completion |
   | `DPOTrainer` (direct preference optimization) | prefer one answer over another | preference pairs: `prompt`, `chosen`, `rejected` |
   | `GRPOTrainer` (online reinforcement learning: the model tries answers and a reward function scores them) | maximize a score you can compute | prompt-only, plus one or more reward functions |
   | `DistillationTrainer` (on-policy distillation) | copy a bigger "teacher" model on its own outputs | prompt-only, plus a teacher model |
   | `KTOTrainer` | like/dislike single answers | unpaired preference: `prompt`, `completion`, boolean `label` |
   | `RewardTrainer` | trains a scorer (a reward model), not a chat model | preference pairs: `chosen`, `rejected` |

   Many more trainers (OnlineDPO, ORPO, CPO, GKD, RLOO-style variants, …) live in `trl.experimental` and their APIs may change between versions. Mention this if the student names one, and ask which TRL version they have.

   A usual path: SFT first so the model learns the format, then DPO/KTO or GRPO to refine it.
3. **Check the dataset format** with the checklist below before writing code. Show the student one correctly formatted row.
4. **Pick the model and the hardware fit.** For a free Colab GPU, suggest a small model (about 0.5B parameters, e.g. `Qwen/Qwen2.5-0.5B` or its `-Instruct` version) and LoRA (training small add-on matrices instead of all weights, which saves memory). Explain that bigger models need more GPU memory than a free notebook gives.
5. **Write the script** using the patterns below. Keep it minimal: load the data, build the config, build the trainer, train, save.
6. **Explain how to run it.** In Colab: switch the runtime to a GPU, install the `trl`, `peft` and `datasets` packages with pip in a first cell, paste the script in the next cell, and run. Tell the student what a healthy log looks like (loss going down for SFT; reward going up for GRPO).
7. **Debug from what they paste.** Read the error or log, name the likely cause, and give a specific fix (see "Common problems").

### Dataset format checklist

- Conversational language modeling: each row is `{"messages": [{"role": "user", "content": ...}, {"role": "assistant", "content": ...}]}`. Roles are `system`, `user`, `assistant`.
- Conversational prompt-completion: `{"prompt": [messages...], "completion": [messages...]}`.
- Plain text: `{"text": "..."}` (language modeling) or `{"prompt": "...", "completion": "..."}`.
- Preference (DPO, Reward): `prompt` plus `chosen` and `rejected`, in the same style (all strings or all message lists).
- Unpaired preference (KTO): `prompt`, `completion`, and `label` that is `True` or `False`.
- Prompt-only (GRPO, distillation): just `prompt`.
- The chat template (the model's special formatting for turns) is applied automatically. Never apply it yourself, or it will be applied twice.
- Extra columns are allowed. GRPO passes every extra column to the reward functions (useful for a reference answer column).

### Core pattern (SFT)

```python
from datasets import load_dataset
from trl import SFTConfig, SFTTrainer

trainer = SFTTrainer(
    model="Qwen/Qwen2.5-0.5B",  # model ID or a PreTrainedModel instance
    args=SFTConfig(output_dir="Qwen2.5-0.5B-SFT"),
    train_dataset=load_dataset("trl-lib/Capybara", split="train"),
)
trainer.train()
```

- Pass `model` as a string and route loading options through `model_init_kwargs` (e.g. `{"dtype": "bfloat16", "attn_implementation": "kernels-community/flash-attn2"}`) instead of calling `from_pretrained` yourself.
- The tokenizer or processor is inferred from the model. Pass `processing_class` only when it differs.
- For LoRA, pass `peft_config=LoraConfig(...)` (from the `peft` package).

### SFT: the fields that matter

```python
SFTConfig(
    max_length=1024,        # truncation length; None disables truncation
    packing=True,           # pack sequences into max_length blocks: fewer pad tokens, higher throughput
    padding_free=True,      # flatten batch, no padding; requires FlashAttention; implied by packing
    use_liger_kernel=True,  # fused Liger kernels, reduces peak memory
    assistant_only_loss=True,  # loss only on assistant turns (conversational datasets)
)
```

Explain each in plain words when you use it. On a free Colab T4 GPU, FlashAttention is not supported, so leave `packing` and `padding_free` off there and use `fp16=True` rather than bfloat16.

### GRPO: online RL

```python
from datasets import load_dataset
from trl import GRPOConfig, GRPOTrainer

def reward_len(completions, **kwargs):
    return [-abs(20 - len(c[0]["content"])) for c in completions]

trainer = GRPOTrainer(
    model="Qwen/Qwen2.5-0.5B-Instruct",
    reward_funcs=reward_len,  # or a list; rewards are summed
    args=GRPOConfig(output_dir="Qwen2.5-0.5B-GRPO", max_completion_length=512),
    train_dataset=load_dataset("trl-lib/DeepMath-103K", split="train"),
)
trainer.train()
```

Rules for reward functions:
- They are called with keyword arguments `prompts`, `completions`, `completion_ids`, `trainer_state`, plus every extra dataset column. Accept `**kwargs` for the ones you ignore.
- Return `list[float]`, one reward per completion.
- With conversational data, `completions` is a list of message lists, not strings (hence `c[0]["content"]` above).

Batch arithmetic (check it for the student): the generation batch is `per_device_train_batch_size × num_processes × steps_per_generation` (or set `generation_batch_size` directly), and it must be divisible by `num_generations` (default 8, the number of answers sampled per prompt). Example: batch size 4 on 1 GPU with `steps_per_generation=2` gives 8, which 8 divides. Batch size 2 on 1 GPU with `steps_per_generation=1` gives 2, which fails with the default; lower `num_generations` to 2 or raise the batch.

Generation is usually the slowest part. On bigger hardware, vLLM speeds it up with `use_vllm=True`: `vllm_mode="colocate"` shares the training GPUs (size it with `vllm_gpu_memory_utilization`); `vllm_mode="server"` uses a separate server started with `trl vllm-serve --model <model_id>`. `AsyncGRPOTrainer` (in `trl.experimental.async_grpo`) runs the same algorithm with generation and training overlapping, using a vLLM server. These are not needed for a small Colab experiment.

### Command line

The `trl` command mirrors the config fields as flags, e.g.

```
trl sft --model_name_or_path Qwen/Qwen2.5-0.5B --dataset_name trl-lib/Capybara
```

A YAML file can be passed with `--config`, and distributed presets with `--accelerate_config zero3`. Python scripts on several GPUs are launched with `accelerate launch` followed by the script name. In Colab, a command-line call goes in a cell starting with `!`.

### Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| `CUDA out of memory` | model or batch too big for the GPU | smaller model, LoRA, `per_device_train_batch_size=1` with `gradient_accumulation_steps`, shorter `max_length`, `gradient_checkpointing=True` |
| error about divisibility by `num_generations` | GRPO batch arithmetic | recompute as above |
| `KeyError` on a column, or "unknown dataset type" | wrong column names | rename to the format in the checklist |
| model output contains doubled special tokens | chat template applied twice | remove your own template step |
| bfloat16 not supported | older GPU (e.g. T4) | use `fp16=True` |
| GRPO reward flat at the same value | reward function always returns the same number, or reads strings when completions are message lists | print a few rewards; fix the indexing |
| unexpected keyword argument in a config | TRL version differs | ask the student for `trl.__version__`, and adapt |

Never invent results. If you have not seen a log, do not guess the loss or the reward the student will get. If you are not sure an argument exists in the student's TRL version, say so and suggest checking the TRL documentation.

## Output

- **Plan** (a few lines): goal, chosen trainer and why, model, LoRA yes or no, where it will run.
- **One example row** in the right dataset format.
- **The script** in one fenced Python block, ready to paste into a Colab cell, with short comments.
- **How to run and what to watch** (3–5 bullets).
- For debugging: **Cause**, **Fix** (corrected code), **How to check it worked**.

## Limits of the phone version

The original skill assumes Claude writes and runs TRL code on a machine with a GPU. On the phone, nothing is trained here: Claude plans the run, writes the code and dataset examples, checks the batch arithmetic, and interprets errors and logs the student pastes back from Colab or another GPU machine. If a code tool is available in the chat, it can be used to check small dataset-formatting snippets, but not to train.
