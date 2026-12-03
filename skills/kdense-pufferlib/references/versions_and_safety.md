# Versions, installation, provenance and safety

Reviewed 2026-10-01. Installation and native training commands here are illustrative: they were source-reviewed, not executed. Never present them as tested.

## Compatibility matrix (3.0.0 versus historical 4.0)

| Need | Published `pufferlib==3.0.0` | Historical 4.0 source |
|---|---|---|
| Gymnasium instance adaptation | `pufferlib.emulation.GymnasiumPufferEnv` | Removed |
| PettingZoo Parallel adaptation | `pufferlib.emulation.PettingZooPufferEnv` | Removed |
| Python vector backends | `pufferlib.vector` | Removed |
| Native Python `PufferEnv` | Supported | Replaced by the C/Ocean interface |
| Trainer | `pufferlib.pufferl.PuffeRL` | Native backend, or `pufferlib.torch_pufferl.PuffeRL` |
| External logging | W&B; Neptune historical (shut down) | W&B in the historical command line |
| Main configuration | merged INI sections | a different INI schema |
| Checkpoints | Torch state dict plus trainer state | native `.bin`; Torch fallback state dict |

Pin one profile. Do not import from a moving branch or blend examples from different columns. The 4.0 snapshot still contains some stale 3.0-style examples even though those modules are gone; prefer the real implementation over copied examples.

## Native 5.0 (current source)

Pinned review commit `6ffa5b10dbbbe4d1e8288367c7d9d3acd3bad4a2`. This is a source profile, not a PyPI package.

- Pin the commit and record compiler, platform, build flags, source diff, environment config, dependencies and asset hashes. `build.sh` can download Raylib 5.5 archives and, for some environments, Box2D from a moving "latest" link; these downloads are not checksum-locked. The official installer is a convenience, not a lock file.
- CUDA training needs NVIDIA hardware and a CUDA development toolchain (`nvcc`, cuBLAS, cuSOLVER, cuRAND, NCCL, NVML). The trainer is C/CUDA, not a pip-installed Torch trainer.
- `--cpu` builds a standalone evaluation and play program. **There is no CPU training mode.**
- The build script has Linux and macOS paths (the Linux Raylib archive is amd64). Native Windows and Linux ARM are not established; WSL needs separate validation.
- `--debug` adds address and undefined-behaviour sanitizers on the Linux CPU path only; do not assume they run everywhere.
- GPU-only environments (e.g. `robot_arm`) reject CPU or web builds. `--cu` selects a CUDA environment implementation; an ordinary CPU environment can still be used by the CUDA trainer.

Illustrative commands from the repository root:

```text
./build.sh breakout --cpu --debug      # CPU smoke build
./breakout --headless                  # runs 1024 steps with no checkpoint: an untrained smoke test
./build.sh breakout --cu               # CUDA build
./puffer train --base.seed=42 --train.total_timesteps=100000
./puffer eval checkpoints/breakout/RUN/EXACT.bin --headless --base.eval_episodes=10
```

`RUN/EXACT.bin` is a placeholder. The environment is compiled into the binary, so `./puffer train` takes no environment name. The parser supports `train`, `eval`, `match`, `sweep`, `--headless` and `--section.key=value` overrides with underscores exactly as in the INI keys. There is no `--slowly`, `--wandb` or `--neptune`. With `--base.eval_episodes=N` the run continues until the environment's `log.n` reaches N; impose an outside time cap, because what `log.n` counts depends on the environment.

## Published 3.0.0

PyPI has only the source archive `pufferlib-3.0.0.tar.gz`, sha256 `7df3a3e3f5f894d78d2a1f5374097890aec01473183e748abefe4f3faa10eaa9`, Requires-Python 3.9 or later.

- Its metadata requires NumPy below 2.0, Gym 0.23 or lower, Gymnasium 0.29.1 or lower, PettingZoo 1.24.1 or lower, plus Shimmy, Torch, Neptune, W&B and others without a full lock. Newer Gymnasium or NumPy are not valid substitutes.
- It declares no CUDA version or minimum Torch; never claim a supported CUDA matrix.
- Its setup supports Linux and macOS and rejects other systems. The build compiles native code and may fetch build assets, so build in a sandbox with no credentials or sensitive folders.

A reproducible project (illustrative, on a computer, after reviewing the source archive):

```text
uv venv --python 3.11
uv add --exact --no-sync "pufferlib==3.0.0"
uv lock
uv sync --frozen
```

Commit `pyproject.toml` and `uv.lock`, confirm the lock records the hash above, and review every resolved dependency. A resolver that succeeds is not a security review. Never use an unpinned install.

## Pinned 4.0 source

Pin the commit, not the branch: `pufferlib @ git+https://github.com/PufferAI/PufferLib.git@25647630e1b15330bb3153a5a0d3ff8d234c3acf` (added with `uv add --no-sync`, then `uv lock`). It declares Python 3.10 or later and Torch 2.9 or later. The historical container used Ubuntu 24.04, Python 3.12, CUDA 13.0.2 with cuDNN and the cu130 Torch index, but pinned neither the exact Torch wheel nor all system packages: a reference, not a lock. A uv lock does not lock compilers, CUDA, NCCL, cuDNN, Raylib or system libraries. Never pipe a remote install script straight into a shell; download, inspect, pin, verify and run in a sandbox.

## Old shortcuts and what replaces them

| Historical pattern | Current guidance |
|---|---|
| `pufferlib.make("name", ...)` | 3.0: import a reviewed creator and use `pufferlib.vector.make`; 4.0: build and configure a named native environment |
| `pufferlib.emulate(...)` | 3.0: create `GymnasiumPufferEnv` or `PettingZooPufferEnv` explicitly |
| `pufferlib.vectorization.Serial` | `pufferlib.vector.Serial` |
| `from pufferlib import PuffeRL` | `pufferlib.pufferl.PuffeRL` (3.0); `torch_pufferl` (4.0 fallback) |
| native `observation_space` / `action_space` | 3.0 native class needs `single_observation_space` / `single_action_space` before `super()` |
| returning `(obs, reward, done, info)` | separate termination and truncation values |
| multi-agent dictionaries with `dones["__all__"]` | 3.0 vector buffers or a reviewed PettingZoo Parallel adapter |
| dotted `entry_point` registration strings | import a reviewed callable directly |
| top-level `WandbLogger` / `NeptuneLogger` | 3.0 logger classes live in `pufferlib.pufferl`; prefer the command line and a sanitized config |
| assuming Atari, Procgen or NetHack names exist everywhere | check the chosen version's config and source; install the separately reviewed environment |

## Migrating 3.0 to 4.0 (a redesign, not an upgrade)

1. Keep the 3.0 lock, source hash, config, checkpoint hashes and baseline evaluation before changing anything.
2. List every use of `emulation`, `vector`, `PufferEnv`, third-party environments, policy wrappers, INI keys, logger flags and Torch checkpoints.
3. Decide whether to stay on 3.0.0 or port to a 4.0 C environment (4.0 has no Python emulation or vector modules). For a new native port, use 5.0.
4. Port the environment logic to the reviewed C template contract.
5. Recreate the configuration with 4.0 `[vec]`, `[policy]`, `[torch]` and `[train]` keys; do not rename old keys mechanically.
6. Rebuild the policy around 4.0 encoder, decoder and network modules or the native backend.
7. Treat old `.pt` and new `.bin` files as incompatible unless an official, tested converter exists. Do not improvise binary conversion.
8. Re-run contract, same-seed trace, speed and held-out learning baselines; explain behaviour changes rather than comparing headline speed alone.

## Third-party environments and native code

Environment extras can pull old Gym versions, native libraries, renderers, emulators, datasets, opponent models and ROM tools. A name in an optional extra or in the Ocean list is not a security, quality or license approval. Before install, import or build:

1. Identify the official repository and an immutable revision.
2. Read build and install hooks and every network download.
3. Check licenses for code and assets (datasets, media, ROMs, maps, opponent models) separately.
4. Verify hashes or attestations; write down any missing provenance.
5. Use a disposable sandbox without credentials, home-folder mounts, or network once required files are staged.
6. Cap processes, threads, memory, disk, render resolution, agents and steps.
7. Do not run bundled native extensions, ROMs, checkpoints or pickle files until separately trusted.

For Atari and similar systems the student must supply legally obtained game files. Never download ROM sets or accept a ROM license automatically on the student's behalf.

## Logging and credentials

- Local logging is the default. W&B may transmit configuration, metrics, source metadata, hardware data, console output and any uploaded models, with privacy, retention, access and cost implications. Native 5.0 uses local logs (viewed with its Constellation tool) and needs no online service.
- The 3.0.0 package calls the model upload unconditionally when a W&B run closes (no `--no-model-upload` option); the pinned 4.0 W&B path also uploads its model. So: use local logging, or approve the model upload explicitly; metrics-only use needs a reviewed custom logger.
- Credentials: W&B reads the named variable `WANDB_API_KEY` (or an approved secret manager; in Colab, the Secrets panel). Neptune used `NEPTUNE_API_TOKEN`, but its hosted service closed on 2026-03-05.
- Never pass a secret as a command argument, INI or JSON value, logger config, tag, run name, or chat message. Never print its value or dump all environment variables. Checking that one named variable exists is acceptable; reading or logging its value is not.
- Sanitize configuration before logging: drop keys containing token, secret, password, credential, authorization, private key or API key.
- Keep checkpoint and source upload off unless separately approved; review project visibility, retention, data location, access controls and cost.

## Integration acceptance test (per environment and profile)

1. Create one instance without network or GPU.
2. Validate spaces and the reset return.
3. Step a fixed action trace until both the ordinary and the episode-end paths run.
4. Verify terminated and truncated meaning and final-observation behaviour.
5. Close and confirm no child processes or resources remain.
6. Run 3.0 Serial or one 4.0 local native instance.
7. Compare a same-seed trace.
8. Scale to two workers or threads with small caps.
9. Run the policy shape and finite-value checks.
10. Run held-out evaluation with logging still disabled.

Only then consider GPU training, external logging or more parallelism.
