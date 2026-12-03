# Training, plan checks, evaluation and checkpoints

PufferLib training commands here are illustrative and were not executed. Label them with their version whenever you give them to a student.

## 3.0.0 training

**Command line** (entry point `puffer = pufferlib.pufferl:main`): modes `train`, `eval`, `sweep`, `autotune`, `profile`, `export`, each followed by the environment name. Values come from merged INI sections; overrides are section-qualified:

```text
puffer train puffer_breakout --train.device cpu --train.total-timesteps 100000 --vec.backend Serial --vec.num-envs 2
```

Options are generated from the merged INI files, so check `puffer train ENV_NAME --help` in the exact locked environment.

**Python API** (low-level; prefer the command line):

```python
from pufferlib import pufferl

args = pufferl.load_config("puffer_breakout")
vecenv = pufferl.load_env("puffer_breakout", args)
policy = pufferl.load_policy(args, vecenv)
train_config = dict(args["train"], env="puffer_breakout")   # env name is needed for checkpoint naming
trainer = pufferl.PuffeRL(train_config, vecenv, policy)
try:
    while trainer.epoch < trainer.total_epochs:
        trainer.evaluate()   # collects training rollouts (not held-out evaluation)
        trainer.train()
finally:
    trainer.close()
```

Public methods include `evaluate`, `train`, `mean_and_log`, `save_checkpoint`, `print_dashboard`, `close`. These signatures come from the published 3.0.0 archive; the moving `3.0` branch differs (including `load_policy` and the loggers).

**Configuration checks.**

- Make rollout and batch relationships explicit; do not rely on `auto` in a published experiment. Record `batch_size`; it must be at least the minibatch and give enough horizon segments for every agent.
- Record the environment, vector, policy, recurrent and train sections word for word.
- Seed Python, NumPy and Torch **before building the policy**. The 3.0 trainer reads `[train] seed` for the vector reset but leaves Python, NumPy and Torch seeding commented out, so the config seed alone does not seed the initial weights.
- Record `torch_deterministic`, precision, compile settings, optimizer, horizon, minibatch and total timesteps.
- Keep evaluation seeds, instances and metrics separate from training.
- Command-line booleans are parsed with Python `bool(string)`, so the text `False` is true. Set false values in the INI file or the Python argument mapping, then inspect the resolved config.
- The plan's `horizon` maps to `--train.bptt-horizon` in 3.0 and `--train.horizon` in 4.0.

**Known 3.0 learner limitations.** The archive allocates a truncation tensor but never fills it during rollouts (a TODO notes truncation and masks are not handled in the learner). Preserving adapter flags therefore does not prove correct time-limit targets or exclusion of inactive PettingZoo slots. Audit or fix the learner and run a short analytic test with known terminal, truncation and mask cases before drawing scientific conclusions. `evaluate()` collects training rollouts and the stock `puffer eval` is a rendering loop, not a bounded multi-episode evaluator.

## 4.0 training (historical)

```text
puffer train breakout
puffer eval breakout --load-model-path checkpoints/.../weights.bin
puffer sweep breakout
puffer match breakout --load-model-path trusted-a.bin --load-enemy-model-path trusted-b.bin
```

Modes: `train`, `eval`, `sweep`, `paretosweep`, `match`. Native training is the default; `--slowly` selects the Torch fallback. Configuration example:

```ini
[vec]
total_agents = 4096
num_buffers = 2
num_threads = 16

[train]
total_timesteps = 10_000_000
minibatch_size = 8192
horizon = 64

[torch]
network = MinGRU
encoder = DefaultEncoder
decoder = DefaultDecoder
```

4.0 checks that `minibatch_size` is divisible by `horizon` and does not exceed `horizon * total_agents`. Do a small CPU or local build and contract test before CUDA training.

## 5.0 training

`./puffer train` after `./build.sh ENV --cu` (see versions_and_safety.md). Configuration: `[vec] total_agents`, `num_buffers`, `num_threads`; `[policy] hidden_size`, `num_layers`; `[train] horizon`, `minibatch_size`, `total_timesteps`. The trainer is a PPO variant (PPO: a standard method that improves the policy in small, clipped steps). Record `[base] async` (overlapping acting and learning by one epoch), `reset_every_horizon`, `cudagraphs`, seed, policy architecture, GAE or V-trace settings, replay ratio, reward transformation and precision. Defaults run asynchronously, carry recurrent state across horizons and reset it on terminal signals; default precision is bf16 (`--float` is a build-time comparison). Compare synchronous versus asynchronous, or precisions, only on the same workload and evaluation protocol.

## Plan check rules

A plan has exactly these sections. Unknown or missing keys are errors.

| Section | Keys | Rules |
|---|---|---|
| top level | `schema_version`, `profile`, plus the seven sections | `schema_version` = 1; `profile` is `pypi-3.0.0` or `source-4.0` (5.0 has no plan schema) |
| any level | | any key that looks like api_key, token, secret, password, credential, private_key or authorization is rejected |
| `package` (3.0) | `name`, `version`, `sha256` | name `pufferlib`; version `3.0.0`; sha256 equals the published archive hash |
| `package` (4.0) | `name`, `version`, `commit` | version `4.0.0-source`; commit is 40 lowercase hex characters |
| `environment` | `adapter`, `name`, `provenance_verified` | name is a short lowercase name (letters, digits, `_`, `-`, at most 64, no dots); adapter is `synthetic`, `gymnasium`, `pettingzoo` or `native-ocean`; `synthetic` name and adapter only go together; `provenance_verified` must be true; 4.0 cannot use the gymnasium or pettingzoo adapters |
| `training` | `device`, `horizon`, `minibatch_size`, `seed`, `total_timesteps` | device `cpu` or `cuda`; seed 0 to 2^32-1; timesteps 1 to 1,000,000,000; horizon 1 to 65,536; minibatch 1 to 16,777,216 and divisible by horizon |
| `vectorization` (3.0) | `backend`, `batch_size`, `num_envs`, `num_workers`, `start_method`, `zero_copy` | backend `serial`, `multiprocessing` or `native`; num_envs and batch_size 1 to 65,536; workers 1 to 256; start method `spawn` or `forkserver`; num_envs divisible by workers; batch_size not above num_envs; batch_size divisible by num_envs/workers; with zero_copy, num_envs divisible by batch_size; native backend needs num_envs = 1 |
| `vectorization` (4.0) | `backend`, `num_buffers`, `num_threads`, `start_method`, `total_agents` | backend `native` or `torch`; total_agents 1 to 65,536; buffers 1 to 256; threads 1 to 256; start method `spawn`; total_agents divisible by buffers; minibatch not above total_agents x horizon |
| `evaluation` | `deterministic`, `episodes`, `seed`, `separate` | booleans are real booleans; episodes 1 to 10,000; `separate` true; evaluation seed differs from training seed |
| `logging` | `backend`, `disclosure_ack`, `external_opt_in`, `upload_checkpoints` | backend `none`, `wandb` or `neptune`; Neptune rejected (service closed 2026-03-05); with `none` all flags false; external needs opt-in and disclosure true; W&B also needs `upload_checkpoints` true (the model is uploaded at close) |
| `checkpoint` | `format`, `trusted_only` | format `state_dict`, `native-bin` or `opaque`; `trusted_only` true |

Integers must be real integers (not booleans or text). After the plan passes, the translated command is still partial: rollout size, zero-copy and start-method selection, and native build and device choice remain environment-specific. A synthetic environment has no upstream training command at all.

## Reproducibility plan

- Training seeds: `base, base+1, ...` for each replicate (1 to 32 replicates); evaluation seeds: `base + 1,000,000 + i`. Check the two lists do not overlap.
- Evaluation: checkpoint chosen without evaluation feedback; separate environment instances; learning disabled; a deterministic and a stochastic pass; episodes per seed stated; per-seed and aggregate results.
- Environment record: source and immutable revision; license and asset or ROM rights; environment and wrapper configuration; observation and action spaces and dtypes; termination, truncation, autoreset and frame-skip meaning.
- Provenance: dependency lock, source commit, the code diff, checkpoint SHA-256.
- Benchmarking (3 to 20 repeats): fixed workload; median, 10th and 90th percentiles; CPU model and cores; GPU, driver, CUDA and precision; operating system and library versions; backend, start method, workers, environments, buffers and batch size; warmup, repeats, wall time, agent steps and reset count. Do not compare speeds across changed workloads or hardware.
- Record the limits of determinism.

## Held-out evaluation

Training rollouts are not evaluation. For every reported result:

1. Freeze one checkpoint-selection rule before looking at held-out scores.
2. Build fresh evaluation environment instances.
3. Use evaluation seeds disjoint from training seeds.
4. Disable optimizer updates, exploration noise (unless measuring it), curriculum updates, normalization-statistics updates and training-only reward shaping.
5. Report deterministic and stochastic action choice separately.
6. Run enough episodes for uncertainty; report per-seed results and intervals across seeds, not only the best run.
7. Keep terminated and truncated separate in return and length accounting.
8. Record wrappers, frame skip, autoreset mode, opponent pool, policy-state reset and rendering.

5.0 specifics: build the matching environment with `--cpu` and pass an explicit model path with `--headless --base.eval_episodes=N`; keep the matching INI and policy dimensions. The standalone runner does not use `base.seed` for the environment's random generator, so changing that flag does not give independent evaluation seeds; implement and test explicit seed wiring first. Report held-out instances, completed episodes or events, action-sampling protocol, recurrent resets and per-seed uncertainty separately from training metrics.

## Checkpoints

- 3.0 saves the policy `state_dict` with `torch.save` plus a separate trainer state (optimizer state, global step, epoch, run ID); loading calls `torch.load`, which unpickles and can run code. The 4.0 native backend and 5.0 write `.bin` files; the 4.0 Torch fallback uses `torch.save`/`torch.load`.
- `.bin` files are raw weights, not self-describing: the trainer reads as many bytes as the current architecture expects, so a size match cannot prove the architecture or action order matches.
- Never load an untrusted checkpoint, even "just to inspect" it. If it must be inspected, use a disposable sandbox with no credentials, network, host folders or sensitive data; even inspection tools may run model code.
- Record a strict sidecar: SHA-256, size, source URL, immutable revision, license, environment, policy architecture, package lock and training config.
- Do not use `latest` (it picks a file by timestamps); resolve and record the exact path and hash. Do not auto-download run artifacts by ID.
- Save weights, architecture config, environment revision, lock, seed and checksum separately; do not serialize arbitrary policy objects.
- Test restore and evaluation in a disposable environment before a long resume. A model-only checkpoint is not an exact resume: optimizer, scheduler, normalizer, random-generator, environment and recurrent state can matter.
