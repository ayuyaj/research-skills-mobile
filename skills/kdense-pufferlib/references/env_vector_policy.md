# Environments, vectorization and policies

Policy and PufferLib code here is source-reviewed and illustrative, not an executed test.

## The Gymnasium contract

```python
def reset(self, *, seed=None, options=None):
    super().reset(seed=seed)
    return observation, info

def step(self, action):
    return observation, reward, terminated, truncated, info
```

- `observation` is inside `observation_space` after reset and every step, with the documented shape and dtype.
- `action` is inside `action_space`.
- `reward` is a finite number for ordinary single-agent tasks.
- `terminated`: the task reached a terminal state. `truncated`: an outside limit (usually time) ended the episode.
- `info` is a dictionary; never hide the only end-of-episode signal in it.
- Call `reset()` after either flag. Seed through `reset(seed=...)`; seed the action space separately when sampled actions must be reproducible. Always call `close()`.
- Both flags can be true at once in Gymnasium (a terminal state exactly at the time limit). The synthetic test environment makes them mutually exclusive; that is not a general rule.
- Do not merge the flags during learning: a time-limit truncation may still bootstrap from the value of the last state; a true terminal does not.

## Autoreset and final observations

- Gymnasium 1.3's own vector environments default to `NEXT_STEP` autoreset: the step after an episode ends is a reset-only call that ignores that slot's action, and it must be left out of learning transitions.
- `SAME_STEP` returns the reset observation; the terminal observation is in `infos["final_obs"]` with the `_final_obs` mask. `DISABLED` needs an explicit boolean `reset_mask`.
- Record `metadata["autoreset_mode"]`, wrapper compatibility and the resolved version. Bootstrap truncations from the final pre-reset observation, never from the next episode; terminals stop bootstrapping.
- PufferLib 3.0 pins Gymnasium 0.29.1 or lower, and its own Serial and worker machinery resets an already-finished adapter on the next send. That is not Gymnasium 1.3's contract: do not plug in a current Gymnasium vectorizer or expect a `final_obs` key. Inspect returned arrays and exclude reset-only transitions. Native PufferEnv implementations do their own autoresets.

## 3.0.0 native `PufferEnv` contract

Set these attributes **before** `super().__init__(buf)`:

```python
import gymnasium
import numpy as np
import pufferlib

class ReviewedEnv(pufferlib.PufferEnv):
    def __init__(self, buf=None, seed=0):
        self.single_observation_space = gymnasium.spaces.Box(low=-1.0, high=1.0, shape=(4,), dtype=np.float32)
        self.single_action_space = gymnasium.spaces.Discrete(3)
        self.num_agents = 2
        super().__init__(buf)

    def reset(self, seed=None):
        # update self.observations in place
        return self.observations, []

    def step(self, actions):
        # update every buffer in place
        return self.observations, self.rewards, self.terminals, self.truncations, []
```

- The base accepts a Box observation space and Discrete, MultiDiscrete or Box action spaces, and allocates or attaches `observations`, `actions`, `rewards`, `terminals`, `truncations` and `masks`.
- `infos` is a list of dictionaries. Buffers have agent rows even with one agent.
- Native environments reset themselves: clear rewards, terminals, truncations, masks and partly written observations every step. Never leave the previous step's values.

**Shape checklist** (A = `num_agents`, S = single observation shape): observations `(A, *S)`; rewards, terminals, truncations, masks `(A,)`; actions: the joint shape derived from the single action space and A. Check the actual allocated action shape rather than assuming `(A,)`, especially for MultiDiscrete and Box.

## 3.0.0 Gymnasium and PettingZoo adapters

```python
import gymnasium
import pufferlib.emulation
import pufferlib.vector

def make_env(buf=None, seed=0):          # the vectorizer passes buf and seed
    raw = gymnasium.make("CartPole-v1")
    return pufferlib.emulation.GymnasiumPufferEnv(raw, buf=buf, seed=seed)

vecenv = pufferlib.vector.make(make_env, backend=pufferlib.vector.Serial, num_envs=2, seed=42)
try:
    observations, infos = vecenv.reset(seed=42)
    vecenv.action_space.seed(43)
    actions = vecenv.action_space.sample()
    observations, rewards, terminals, truncations, infos = vecenv.step(actions)
finally:
    vecenv.close()
```

- Pass either an environment instance or an `env_creator` callable, not both. A zero-argument factory fails.
- The Gymnasium adapter flattens structured spaces to arrays, checks the first observation and action against the original spaces, returns separate terminal and truncation values, and requires reset before step and after the episode ends.
- The PettingZoo adapter (`PettingZooPufferEnv(reviewed_parallel_env)`) targets the Parallel API, uses `possible_agents` as the fixed slot set, pads missing agents and exposes masks. It takes single spaces from the first possible agent, so agents with different spaces need an explicit reviewed transformation. It does not convert turn-based (AEC) environments; convert with PettingZoo's own utilities only when turn order allows, then test action order, dead agents, masks and the termination and truncation dictionaries.

**Structured spaces** (Box, Discrete, MultiDiscrete, Tuple, Dict) are packed into one NumPy dtype: a byte layout, not feature engineering. Check deterministic Dict key order, leaf shapes and dtypes, finite values, lossless action reconstruction, unflattening in the policy, and padding and masks for changing populations.

## Native C environments

**4.0 Ocean contract.** Start from the official `ocean/squared` (single-agent) or `ocean/target` (multi-agent) templates. A binding defines compile-time metadata (`OBS_SIZE`, `NUM_ATNS`, `ACT_SIZES`, `OBS_TENSOR_T`, `Env`), then includes `vecenv.h`. The environment struct holds pointers for observations, actions, rewards and terminals, plus `num_agents` and a log struct; it implements `c_reset`, `c_step`, `c_render`, `c_close`, and `binding.c` supplies `my_init` and `my_log`. `c_step` may reset right after marking a terminal; record that when reading terminal observations.

**5.0 contract** (authoritative files `ocean/minimal/minimal.h` and `src/pufferenv.h` at the pinned commit): the template defines `obs_t`, `OBS_SIZE`, `NUM_ATNS`, `ACT_SIZES`, `struct Env` and `struct Log`, and implements `puf_init(Env*, Dict* kwargs)`, `puf_reset`, `puf_step`, `puf_render`, `puf_close` and `puf_log(Log*, Dict* out)`. Each agent holds observation, action, reward and terminal pointers, an optional action mask and a policy index; logs are floats with `n` last. `OBS_SIZE` is per agent; actions can have several branches. CPU implementations step one `Env`; GPU implementations step a device batch with extra hooks. Porting from 4.0 needs more than renaming functions. There is **no truncation buffer**: define how time limits, terminal transitions, immediate reset, final observations and recurrent-state reset are represented, and check the learner's targets. In the Minimal example `log.n` counts logged events, not necessarily episodes.

**Rules for C environments (both versions).**

1. Treat the environment and every linked library as native code.
2. Verify repository, commit, license, asset rights and checksums before building.
3. Build only the chosen environment, in a disposable container or virtual machine.
4. Start with the debug or address-sanitizer build.
5. Match the observation size, tensor dtype, action branch count and sizes to what the code actually writes. A mismatch can corrupt memory instead of raising a friendly error.
6. Bounds-check every index and allocation; use checked arithmetic for sizes.
7. Write every output element each step; reset reward and terminal buffers before early returns.
8. Use an environment-owned random generator seeded per instance, never global random state.
9. Free only memory the environment owns, never the framework's buffers.
10. Fuzz reset, step and action boundaries before optimizing.

## Testing ladder

1. Synthetic contract check.
2. One environment, one seed, serial, tens of steps.
3. Boundary actions and deliberately invalid actions.
4. Termination and time-limit truncation tests.
5. Same-seed trace comparison.
6. Different-seed diversity check.
7. Structured-space round trip.
8. Multi-agent join and leave, and mask tests.
9. Serial versus vectorized trace equivalence where ordering allows.
10. A bounded speed benchmark, only after correctness passes.

## Vectorization (3.0.0)

Signature: `pufferlib.vector.make(env_creator_or_creators, env_args=None, env_kwargs=None, backend=pufferlib.PufferEnv, num_envs=1, seed=0, **kwargs)`.

```python
serial = pufferlib.vector.make(reviewed_env_creator, backend=pufferlib.vector.Serial, num_envs=4, seed=42)
parallel = pufferlib.vector.make(reviewed_env_creator, backend=pufferlib.vector.Multiprocessing,
                                 num_envs=16, num_workers=4, batch_size=8, zero_copy=True, seed=42)
```

Never pass a dotted import string as the creator. Building an environment runs package code.

**Backends.** `PufferEnv` (default native backend) requires `num_envs=1` because one native environment manages many agents. `Serial` runs copies in the calling process: use it for contract debugging and deterministic comparisons. `Multiprocessing` uses worker processes and shared arrays, with synchronous `reset`/`step` and asynchronous `async_reset`/`send`/`recv`. `Ray` is optional, needs its pinned extra, and is not a safe local default.

**Shape semantics.** Do not assume `num_envs` equals the returned batch length. A single environment advertises `num_agents`, `single_observation_space`, `single_action_space`; a fixed-population serial batch is normally `num_envs * num_agents` rows; `vecenv.agents_per_batch` is the number of rows per receive. Synchronous calls return `(observations, rewards, terminals, truncations, infos)`; asynchronous `recv()` also returns `agent_ids` and `masks`. Flattened structured data must keep its dtype and be unflattened in the policy (do not cast byte views to float first). Use masks to exclude padded or inactive slots from loss and metrics. Emulated 3.0 environments reset on the send after a finished transition, using no action for that slot.

**Multiprocessing rules** (checked by the 3.0 source):

1. `num_envs` divisible by `num_workers`.
2. `batch_size` defaults to `num_envs`.
3. `batch_size` divisible by `num_envs / num_workers`.
4. With zero-copy, `num_envs` divisible by `batch_size`.
5. Using more workers than physical cores is rejected unless `overwork=True`; do not bypass this for headline numbers.

Always `close()` in `finally`; keep creators top-level and picklable; guard process creation with `if __name__ == "__main__":`.

**Start methods.** The 3.0 API has no `start_method` argument, so the platform default applies. If needed, call `mp.set_start_method("spawn")` once inside the main guard before building workers. Prefer `spawn` when CUDA, threads or non-fork-safe native libraries may be initialized; `forkserver` is fine when available and tested. Never use `force=True` inside a library. Record the method used; never compare runs that silently used different methods.

**Seeding.** Pass one integer seed to `vector.make` (it derives per-environment seeds); `reset(seed=base)` offsets seeds similarly. Seed action sampling separately. A fixed seed does not guarantee bit-identical GPU training or third-party simulators. Recreate workers and environments for independent replicates; adjacent episodes of one run are not independent seeds.

**4.0 and 5.0.** `[vec] total_agents`, `num_buffers`, `num_threads`. Environments are grouped into buffers, OpenMP threads run inside buffers, and rollout workers coordinate transfers (pinned memory and CUDA streams on GPU). 4.0 requires `total_agents` divisible by `num_buffers`, uses spawn for multi-GPU, and its default trainer is native (`--slowly` for Torch). In 5.0 the GPU environment path requires `num_buffers == 1`. Record resolved overrides rather than copying `default.ini`.

## Benchmark methodology

1. Pin source or package, Python, dependencies, compiler and environment revision.
2. Record CPU model and core layout, GPU, driver and CUDA, operating system, precision, backend, start method, environment count, agent count, workers or threads, buffers and batch size.
3. State whether timing includes construction, reset, policy inference, host-device transfer, learning, rendering, logging and checkpoint saving.
4. Warm up separately; time a fixed number of agent steps, not only wall time.
5. Run at least three independent repeats; report all samples, the median and spread, plus failures and memory.
6. Before comparing backends, confirm equivalent observations, actions, reset behaviour, frame skip and policy workload.
7. Report simulation speed and end-to-end training speed separately.

Published PufferLib speed figures (the 2024 compatibility paper on an i9-14900K/RTX 4090 desktop and i7-10750H/RTX 3070 laptop, and the 2025 PufferLib 2.0 paper) apply only to their own hardware and workloads; they are not expected values for 3.0 or 4.0.

## Policies

**3.0.0.** Policies are `torch.nn.Module` objects with an encoder sized from `single_observation_space.shape`, an action head sized from `single_action_space`, and a one-value critic head. The official example defines `forward_eval(observations, state=None)` for rollouts (a method name, not Python's `eval()`), and `forward` uses the same contract. For discrete actions the first output is the action logits, the second the value; keep the leading agent-batch dimension.

- Recurrent: `pufferlib.models.LSTMWrapper` needs a base policy with `encode_observations(observations, state=None)` and `decode_actions(hidden)`. It uses an `LSTMCell` during rollouts and an `LSTM` over time-batched data during training; do not reshape recurrent state by hand without checking the batch and time convention. Verify hidden-state reset on real terminations and truncations.
- Structured observations: `native_dtype = pufferlib.pytorch.nativize_dtype(env.emulated)` in setup, `structured = pufferlib.pytorch.nativize_tensor(observations, native_dtype)` in the forward pass. Keep the flattened dtype; making a new float tensor first can destroy the packed layout.
- Action spaces: Discrete (one logits tensor), MultiDiscrete (one per branch), Box (a Normal distribution). Test clipping and scaling against the real `Box.low`, `Box.high`, shape and dtype; `tanh` is not a general substitute for an affine map to arbitrary bounds.
- Useful symbols: `pufferlib.pytorch.layer_init`, `nativize_dtype`, `nativize_tensor`, `pufferlib.models.Default`, `LSTMWrapper`, `Convolutional`, `ProcgenResnet`. Check the exact source before copying signatures.

**4.0 Torch fallback.** `pufferlib.models.Policy(encoder=encoder, decoder=decoder, network=network)` with `initial_state(batch_size, device)`, `forward_eval(x, state)` for rollouts and `forward(x)` for time-batched training. Built-ins include `DefaultEncoder`, `DefaultDecoder`, `MLP`, `MinGRU`, `LSTM`, `GRU`, `NatureEncoder`, `ImpalaEncoder`, chosen in INI (`[torch] network = MinGRU`, `encoder = DefaultEncoder`, `decoder = DefaultDecoder`; `[policy] hidden_size = 128`, `num_layers = 4`). This API does not apply to 5.0.

**Shape and numerical checks before a long job.**

1. Reset the reviewed environment; record observation shape, dtype and range.
2. Run one inference under `torch.no_grad()`.
3. Discrete actions: logits shape `(agent_batch, action_space.n)`.
4. One scalar value per active agent.
5. MultiDiscrete: branch count and each branch width.
6. Recurrent: state batch matches active agent rows; masks reset state at episode boundaries.
7. No NaN or infinity in observations, logits, values, losses or gradients.
8. Inactive or padded multi-agent rows do not contribute to the loss.
9. One backward pass gives finite, non-missing gradients.
10. Compare eager and compiled outputs before turning on compilation.

`torch.compile` and reduced precision can change speed and numbers; record PyTorch, CUDA, compiler mode, precision and determinism settings. Fixed seeds alone do not prove determinism.
