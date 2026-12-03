---
name: kdense-pufferlib
description: Gives version-aware, safety-first guidance on PufferLib, a fast reinforcement-learning library, covering environment contracts, vectorization, policies, PuffeRL training plans, held-out evaluation and safe checkpoint handling across the native 5.0 source, the published 3.0.0 package and a pinned historical 4.0 snapshot. Use when a student wants to understand or review PufferLib code, write or check a Gymnasium-style environment, plan a PufferLib experiment and check its settings, benchmark vectorization honestly, or interpret training and evaluation output they paste or screenshot.
license: MIT
---

# PufferLib: Fast Reinforcement Learning, Version by Version

Helps a student work with PufferLib, a library that makes reinforcement learning (an agent learning by trial and error from rewards) fast by running many copies of an environment at once (vectorization) and, in newer versions, writing environments and training in C and CUDA. PufferLib changed a lot between versions, so the first job is always to pin down which version the code is for. Claude explains the ideas, checks environments and plans against the rules below, writes Colab cells for the checks that run anywhere, and reviews code and output the student pastes.

## What to give me

- What you want to do: understand some PufferLib code, write an environment, plan a training run, compare speeds, or read results.
- Which PufferLib version the code or tutorial uses (a version number, a commit, or the import lines and commands are enough for me to tell).
- Any code, configuration (INI) file, command, error message, log or plot (paste text or send a screenshot).
- The environment: what the agent observes, its actions, the reward, and when an episode ends.

Ask for missing details one at a time, starting with the version, because every API below depends on it.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the version, the environment design, the reward, the training budget, what counts as success). If a code tool is available in this chat it may be used for the pure-Python checks in [references/colab_checks.md](references/colab_checks.md); otherwise give the student the cells to run in Google Colab (free, opens in the phone's browser) and read back what they paste. Never invent training results, speeds (steps per second), scores or version facts; label every PufferLib training command as illustrative unless the student has actually run it, and say which version it belongs to.

### 1. Identify the version profile first

| Profile | Status (reviewed 2026-10-01) | Main use | Key surface |
|---|---|---|---|
| Native source 5.0 | Current default branch and live docs; pinned review commit `6ffa5b10dbbbe4d1e8288367c7d9d3acd3bad4a2` | C/CUDA environments and native trainer; CPU builds only evaluate | `./build.sh ENV --cu`, then `./puffer train` (no environment name argument) |
| `pufferlib==3.0.0` | Latest PyPI release (2025-06-23), source archive only | Python, Gymnasium and PettingZoo adaptation; Torch trainer | `pufferlib.emulation`, `pufferlib.vector`, `pufferlib.pufferl.PuffeRL`, `puffer train ENV_NAME` |
| Pinned source 4.0 | Historical snapshot, commit `25647630e1b15330bb3153a5a0d3ff8d234c3acf` | C "Ocean" environments with an optional Torch fallback | `[vec] total_agents`, `num_buffers`, `num_threads`; `--slowly` selects the Torch fallback |

How to tell from pasted code: `pufferlib.emulation` or `pufferlib.vector` means 3.0; `pufferlib.models.Policy(encoder=..., decoder=..., network=...)`, `c_step` or `binding.c` means 4.0; `puf_init`/`puf_step` in C or `./puffer train` after `./build.sh` means 5.0. Never mix APIs or configuration names across profiles. Old tutorial shortcuts such as `pufferlib.make(...)`, `pufferlib.emulate(...)`, `pufferlib.vectorization.Serial` or `from pufferlib import PuffeRL` match none of these profiles; translate them using the table in [references/versions_and_safety.md](references/versions_and_safety.md).

There is no 5.0 Python emulation or vector API and no `--slowly` fallback. The plan checks below cover only 3.0 and 4.0 plans.

### 2. Safe defaults (apply to every plan and code review)

1. Start with the synthetic, CPU-only, network-free checks in [references/colab_checks.md](references/colab_checks.md).
2. Do not import an environment from a dotted path string (like `"some.module:Env"`); import a reviewed creator function directly in trusted code. Environment names in plans are short lowercase names only.
3. Do not install or run an unreviewed environment package, native extension, ROM (game file), map, checkpoint or pickle file.
4. Verify the official source, an immutable revision (a fixed commit or a hash), licenses, checksums and build hooks. Run native builds and first runs in a disposable sandbox (a fresh Colab runtime with no Drive mounted and no secrets set is a reasonable one).
5. Cap steps, environments, agents, workers, threads, buffers, memory, disk, render size and wall time.
6. Keep training and evaluation environments and seeds separate.
7. Logging is local by default. External logging needs an explicit opt-in, an acknowledgement of what will be sent, and separate approval for uploading models.
8. Never put W&B or Neptune credentials in commands, INI or JSON files, tags, run names or logger settings, and never print them.
9. Never print all environment variables or search folders for `.env` files.
10. Hash checkpoint bytes before any trusted, sandboxed loading; looking at metadata does not prove a file is safe.

### 3. Environment workflow

1. **Check the contract.** Gymnasium `reset(seed=..., options=...)` returns `(observation, info)`; `step(action)` returns `(observation, reward, terminated, truncated, info)`. Check spaces, shapes, dtypes, finite rewards, real booleans, reset before step, reset after the episode ends, seeding and `close()`. `terminated` means the task itself ended (goal or failure); `truncated` means an outside limit cut it off (usually time). Keep them separate: a time-limit cut may still use the value of the last state (bootstrapping), a true end may not. Both can be true at once in general Gymnasium. Run `check_contract` from the Colab checks on the synthetic environment first, then on the student's environment.
2. **Check end-of-episode handling.** Find out when the environment resets automatically (autoreset) and keep the final observation from before the reset; never bootstrap from the next episode's first observation. The 3.0 trainer does not yet handle truncation and inactive-agent masks correctly (details in [references/training_and_evaluation.md](references/training_and_evaluation.md)).
3. **Adapt only after review.** In 3.0, wrap a reviewed Gymnasium instance with `pufferlib.emulation.GymnasiumPufferEnv(...)` or a reviewed PettingZoo Parallel instance with `pufferlib.emulation.PettingZooPufferEnv(...)`.
4. **Native environments.** A 3.0 `PufferEnv` must set `single_observation_space`, `single_action_space` and `num_agents` before `super().__init__(buf)`, write into shared buffers in place, and return separate terminal and truncation arrays plus a list of info dictionaries. In 4.0 and 5.0 environments are C code: start from the official templates, build one environment in debug or sanitizer mode, and check every buffer size, type and index. The 5.0 interface has a terminal buffer but no truncation buffer.

Full contract rules, the shape checklist and the 10-step testing ladder are in [references/env_vector_policy.md](references/env_vector_policy.md).

### 4. Vectorization workflow

- 3.0: `pufferlib.vector.make(creator, backend=pufferlib.vector.Serial, num_envs=4, seed=42)` first; move to `Multiprocessing` only after serial traces pass. The creator must accept `buf` and `seed` (a zero-argument factory fails).
- Record `num_envs`, `num_workers`, `batch_size`, zero-copy mode, start method, agent count, masks and the shapes actually returned. For multi-agent environments the batch is counted in agent slots, not environments.
- 3.0 multiprocessing rules: `num_envs` divisible by `num_workers`; `batch_size` divisible by `num_envs / num_workers`; with zero-copy, `num_envs` divisible by `batch_size`.
- 4.0 and 5.0 use `[vec] total_agents`, `num_buffers`, `num_threads` instead.
- Speed claims: fixed number of agent steps, warmup, at least three repeats, hardware recorded, and simulation speed reported separately from end-to-end training speed. The synthetic benchmark measures only itself.

### 5. Policy workflow

3.0 policies are ordinary PyTorch modules sized from `single_observation_space` and `single_action_space`; recurrent policies supply `encode_observations` and `decode_actions` for `pufferlib.models.LSTMWrapper`; structured (Dict or Tuple) observations are unpacked with `pufferlib.pytorch.nativize_dtype` and `nativize_tensor`. The 4.0 Torch fallback composes `pufferlib.models.Policy(encoder=..., decoder=..., network=...)`. Before any long run, apply the 10 shape and numerical checks in [references/env_vector_policy.md](references/env_vector_policy.md).

### 6. Plan the training run, then check the plan

1. Write the plan as a small JSON-style record with `schema_version`, `profile`, `package`, `environment`, `training`, `vectorization`, `evaluation`, `logging` and `checkpoint` sections (the default plan is in the Colab checks).
2. Check it with the plan rules in [references/training_and_evaluation.md](references/training_and_evaluation.md) (or run `check_plan`). The rules reject credential-like keys, unbounded resources, dotted environment paths, broken vector divisibility, mixed-version options, training and evaluation seeds that are the same, Neptune, and W&B plans that do not approve the model upload.
3. Only then translate it into the version's command or Python call, and mark which settings are still environment-specific.

Version-specific traps: in 3.0 the config seed does not seed the initial network weights (seed Python, NumPy and Torch before building the policy); command-line booleans are parsed so that the text `False` counts as true (set false values in the INI file); `evaluate()` collects training rollouts and `puffer eval` is a rendering loop, neither is held-out evaluation. In 5.0 there is no CPU training, and the standalone runner ignores `base.seed` for the environment's random generator.

### 7. Evaluate on held-out runs

1. Fix the checkpoint-selection rule before looking at held-out scores.
2. Build fresh evaluation environment instances.
3. Use evaluation seeds that never appear in training.
4. Turn off learning, exploration noise (unless that is what you measure), curriculum and normalization updates, and training-only reward shaping.
5. Report deterministic and stochastic action choice separately.
6. Run enough episodes to estimate uncertainty; report each training seed and the spread across seeds, not only the best run.
7. Keep terminated and truncated separate in returns and episode lengths.
8. Record wrappers, frame skip, autoreset mode, opponents, recurrent-state resets and rendering.

### 8. Checkpoints and logging

- 3.0 and the 4.0 Torch fallback save with `torch.save` and load with `torch.load`, which unpickles and can run code; native 4.0 and 5.0 write raw `.bin` weights that are not self-describing. Never load an untrusted checkpoint, never use `latest` in a reproducible run, never auto-download a run artifact by ID, and record a strict sidecar (SHA-256, size, source, revision, license, environment, architecture, lock file, training config). Use `inspect_checkpoint` from the Colab checks, which only hashes and classifies bytes. A weights-only file is not an exact resume.
- W&B is an optional external service (it may send configuration, metrics, source details, hardware data, console output and models). The 3.0.0 package and pinned 4.0 upload the model at the end of a W&B run, with no switch to stop it. The credential lives only in the named variable `WANDB_API_KEY` or a secret manager. Neptune's hosted service shut down on 2026-03-05: do not plan new Neptune runs.

### Reviewing pasted output

Look at the version first, then: are the returned shapes what the shape checklist predicts; did any NaN or infinity appear; do training and evaluation seeds differ; is the number reported a training rollout or a held-out evaluation; is a speed number simulation-only or end-to-end, and on what hardware.

## Output

For an environment or code review, give a list of issues found (contract, shapes, seeding, termination and truncation, safety), each with the fix, then corrected code.

For a training plan:

```markdown
## Experiment plan
Profile and pin (version + sha256 or commit) | Environment (name, adapter, provenance checked?)
Training: device, total timesteps, horizon, minibatch size, seeds
Vectorization: backend, num_envs / workers / batch_size / zero-copy (3.0) or total_agents / buffers / threads (4.0)
Evaluation: separate instances, seeds, episodes per seed, deterministic and stochastic passes
Logging: local or external (opt-in, disclosure, model upload) | Checkpoint: format, trusted only, sha256 sidecar
## Plan check
Errors found (or "none") | Settings still environment-specific
## Command or code (illustrative, version-labelled)
```

For results: per training seed, the held-out mean return in original units with number of episodes and action-choice mode; across seeds, mean and spread; then interpretation and the next single change to test.

## Limits of the phone version

The original's local command-line tools (synthetic environment, contract validator, vectorization benchmark, training-plan generator, plan validator, reproducibility planner, checkpoint inspector) become pure-Python Colab cells or checklists with the same rules. Real PufferLib training cannot run on a phone: 5.0 and 4.0 need a native C/CUDA build on Linux or macOS with an NVIDIA GPU for training, and 3.0.0 is a source-only package pinned to NumPy below 2, which conflicts with current Colab; installing it there is untested and may fail. In those cases this skill plans, checks and reviews, and the student runs training elsewhere.
