# Scaling to several GPUs (for understanding)

Free Colab gives at most one GPU, so these settings cannot be run there. They matter when a student reads someone else's code or later uses a university cluster. The original validated only a two-process CPU check; GPU, FSDP, DeepSpeed and multi-node examples are illustrations.

## Choosing a strategy from measurements

- **DDP** (distributed data parallel): every GPU holds a full copy of the model, gradients and optimizer state and processes a different slice of each batch. Use it when one copy plus activations fits on a GPU.
- **FSDP** (fully sharded data parallel): splits (shards) model parameters, gradients and optimizer state across GPUs, adding communication. Use it when measured memory is the problem.
- **DeepSpeed** ZeRO: stage 1 shards optimizer state, stage 2 also gradients, stage 3 also parameters; optional CPU or NVMe offloading. Lightning's DeepSpeed strategy requires CUDA.

There is no fixed parameter-count cut-off; precision, optimizer, sequence length, activations, batch size and interconnect decide. Run on one device first, then scale.

```python
from datetime import timedelta
from lightning.pytorch.strategies import DDPStrategy
trainer = L.Trainer(accelerator="gpu", devices=4,
                    strategy=DDPStrategy(find_unused_parameters=False, gradient_as_bucket_view=True,
                                         timeout=timedelta(minutes=30)),
                    precision="16-mixed", accumulate_grad_batches=4, sync_batchnorm=True)
```

- `find_unused_parameters=False` only when every parameter gets a gradient each step.
- Set the timeout through `DDPStrategy(timeout=...)`.
- `ddp_spawn` needs picklable objects and a `if __name__ == "__main__":` guard; it is not a fix for configuration bugs.
- **Effective batch size** = per-device batch x number of devices x accumulation steps (for full accumulation windows). Scaling the learning rate linearly with it is a hypothesis to test, not a rule.

## Sampling and metrics across devices

- Lightning adds a `DistributedSampler` for ordinary datasets; iterable datasets are not split automatically. Custom splitting needs `use_distributed_sampler=False` and your own per-rank and per-worker logic.
- The sampler can **repeat samples** to make equal shares, also in validation and test. For published metrics, evaluate on one device (`Trainer(accelerator="cpu", devices=1)` or one GPU) or a verified non-duplicating evaluator.
- Use `sync_dist=True` for tensor means and TorchMetrics objects for non-linear metrics. Every rank must call `trainer.save_checkpoint` (sharded strategies need all ranks); ordinary file writes go on rank zero.

## FSDP example

```python
import torch.nn as nn
from lightning.pytorch.strategies import FSDPStrategy
trainer = L.Trainer(accelerator="gpu", devices=4, precision="bf16-mixed",
                    strategy=FSDPStrategy(auto_wrap_policy={nn.TransformerEncoderLayer},
                                          activation_checkpointing_policy={nn.TransformerEncoderLayer},
                                          sharding_strategy="FULL_SHARD", cpu_offload=False,
                                          state_dict_type="sharded"))
```

The policy layer classes must exist in the model. Let Trainer precision configure mixed precision (FSDP's own `mixed_precision` expects a PyTorch `MixedPrecision` object, not `True`). FULL_SHARD reshards after forward and backward; SHARD_GRAD_OP keeps parameters gathered between forward and backward; HYBRID_SHARD shards within node groups. A sharded checkpoint is a folder; resume it with a Trainer using the same strategy (`load_from_checkpoint` cannot read it). Build large models in `configure_model()`.

## DeepSpeed example

```python
from lightning.pytorch.strategies import DeepSpeedStrategy
trainer = L.Trainer(accelerator="gpu", devices=4, precision="16-mixed", accumulate_grad_batches=4,
                    strategy=DeepSpeedStrategy(stage=3, offload_optimizer=True, offload_parameters=True))
```

String shortcuts: `deepspeed_stage_1`, `_2`, `_3`, `_2_offload`, `_3_offload`, `deepspeed_stage_3_offload_nvme`. Many DeepSpeed operations compile on first use and need a compiler toolchain. In JSON configs use real numbers ("auto" values are a Hugging Face convention). A consolidated FP32 weights file is for loading the model, not for resuming optimizer state.

## Clusters and multiple machines

`num_nodes` does not reserve machines. Every node needs the same code, packages, data and checkpoint access. On a SLURM cluster, a job script requests nodes, tasks per node and GPUs per node, then launches the training script with `srun`; the script builds `Trainer(accelerator="gpu", devices=4, num_nodes=2, strategy="ddp")`. Without SLURM, set MASTER_ADDR, MASTER_PORT and NODE_RANK consistently or use `torchrun` with the right node ranks. A time-limited job should use `max_time` slightly below the allocation plus `save_last=True` checkpoints so it can resume.
