# Algorithms, environments, vectorized environments and callbacks

Targets SB3 and SB3-Contrib 2.9.0. Hyperparameters below are task-dependent starting points, not guarantees.

## Algorithms

| Algorithm | Type | Action space | Sample efficiency | Speed | Use |
|---|---|---|---|---|---|
| PPO | On-policy | Box, Discrete, MultiDiscrete, MultiBinary | Medium | Fast | General purpose, stable |
| A2C | On-policy | Same as PPO | Low | Very fast | Prototyping |
| SAC | Off-policy | Continuous | High | Medium | Continuous control |
| TD3 | Off-policy | Continuous | High | Medium | Continuous, deterministic policy |
| DDPG | Off-policy | Continuous | High | Medium | Legacy; use TD3 |
| DQN | Off-policy | Discrete | Medium | Medium | Discrete actions, Atari |
| HER | Replay strategy | As the base algorithm | Task-dependent | Task-dependent | Goal-conditioned, sparse rewards |
| RecurrentPPO | On-policy (contrib) | As PPO | Medium | Slow | Partial observability |

On-policy algorithms learn only from data collected by the current policy; off-policy algorithms keep a replay buffer of past transitions and reuse them.

Starting hyperparameters:
- **PPO**: `n_steps` 2048 to 4096 (continuous) or 128 to 256 (Atari); `learning_rate` 3e-4; `n_epochs` 10 (continuous) or 4 (Atari); `batch_size` 64; `gamma` 0.99 (0.995 to 0.999 for long episodes).
- **A2C**: `n_steps` 5 to 256; `learning_rate` 7e-4; `gamma` 0.99.
- **SAC**: `learning_rate` 3e-4; `buffer_size` 1M; `learning_starts` 10000; `batch_size` 256; `tau` 0.005; `train_freq` 1 with `gradient_steps=-1` as one update-to-data ratio to evaluate. Automatic entropy tuning; good exploration.
- **TD3**: `learning_rate` 1e-3; `buffer_size` 1M; `learning_starts` 10000; `batch_size` 256; `policy_delay` 2.
- **DQN**: `learning_rate` 1e-4; `buffer_size` 100K to 1M; `learning_starts` 50000 for Atari; `batch_size` 32; `exploration_fraction` 0.1; `exploration_final_eps` 0.05. Can overestimate values.
- **HER**: environment returns Dict observations with `observation`, `achieved_goal`, `desired_goal` and a vectorized `compute_reward(achieved_goal, desired_goal, info)` that matches `step()` and works for one goal or a batch (`axis=-1`). Set `learning_starts` beyond the first full episode. Pass the environment when loading, even for inference. Never add `compute_reward` to a non-goal environment (SB3 uses it to detect goal environments). Example: `SAC("MultiInputPolicy", env, replay_buffer_class=HerReplayBuffer, replay_buffer_kwargs=dict(n_sampled_goal=4, goal_selection_strategy="future"))` (or "episode", "final").
- **RecurrentPPO**: `from sb3_contrib import RecurrentPPO`, policies `MlpLstmPolicy`, `CnnLstmPolicy`, `MultiInputLstmPolicy`.

Decision path: (1) action space: continuous gives PPO, SAC or TD3; discrete gives PPO, A2C or DQN; MultiDiscrete or MultiBinary gives PPO or A2C. (2) Expensive simulation: off-policy. Cheap simulation: on-policy. (3) Need fast wall-clock time: PPO or A2C with vector environments. (4) Goal-conditioned sparse reward: HER with SAC or TD3. (5) Partially observable: RecurrentPPO.

SB3-Contrib (separate package `sb3-contrib`): MaskablePPO (invalid-action masking), CrossQ (continuous, sample-efficient), QR-DQN (distributional DQN), RecurrentPPO, TQC (distributional critics). There is no released MaskableDQN.

**MaskablePPO**: `True` marks a valid action; use the contrib `MaskableEvalCallback` and contrib `evaluate_policy` (core evaluators supply no masks); with SubprocVecEnv implement `action_masks()` inside the environment; `check_env` samples actions without masks, so the environment must respond sensibly to invalid ones.

Common pitfalls: DQN with continuous actions; assuming more parallel environments always helps; changing `n_envs` without checking `n_envs x n_steps` and `batch_size`; replay buffers too large for memory; untuned learning rate; mixing normalized and original rewards in reports; wrong policy type.

Reporting benchmarks: give exact environment version (current MuJoCo IDs are v5, e.g. HalfCheetah-v5; v4 scores are not comparable), wrappers, action repeat, reward clipping, training budget and independent training seeds. Use RL Baselines3 Zoo's versioned configurations and real evaluation files instead of unsourced "expected reward" numbers.

## Custom environments

Inherit from `gymnasium.Env`:
- `__init__`: call `super().__init__()`, define `self.action_space` and `self.observation_space`.
- `reset(seed=None, options=None)`: call `super().reset(seed=seed)`, return `(observation, info)`; info is a dict (may be empty).
- `step(action)`: return `(observation, reward, terminated, truncated, info)`.
- Optional `render()` and `close()`; `metadata = {"render_modes": [...], "render_fps": ...}`.

Spaces: `Discrete(n)`; `Box(low, high, shape, dtype=np.float32)` (images: `Box(0, 255, (3, 84, 84), np.uint8)` channel-first); `MultiDiscrete([3, 4])`; `MultiBinary(5)`; `Dict({...})`. Tuple is not supported by SB3 policies.

Termination versus truncation: terminated = natural end (goal, failure); truncated = artificial end (time limit). Both may be True; SB3 records `TimeLimit.truncated = truncated and not terminated` and bootstraps value only through pure truncation using the final observation. If the task itself has a fixed horizon, include remaining time in the observation; use a TimeLimit wrapper for an external cut-off.

Validation errors and fixes: "Observation is not within bounds" (keep values in the space and use the right dtype); "Reset should return tuple" (return `(obs, info)`); "Step should return 5-tuple"; "Action is out of bounds" (check the action space); dtype mismatch (usually `np.float32`).

Troubleshooting: NaN or infinite values (assert `np.isfinite(reward)`, use `VecCheckNan`); policy does not learn (reward scale, observation normalization, meaningful reward signal, enough exploration); crashes (run `check_env`, check shared state, consistent spaces). Prefer NumPy operations to Python loops inside `step` for speed.

Registration: `gym.register(id="Name-v0", entry_point=ClassOrPath, max_episode_steps=...)`; then `gym.make("Name-v0")`.

## Vectorized environments

- `DummyVecEnv`: runs copies one after another in one process; best for light environments and debugging.
- `SubprocVecEnv`: one process per copy; helps only for expensive environments; needs a main guard in script files; "Can't pickle local object" means a resource captured by the environment cannot be sent to workers (create it inside each worker).
- `make_vec_env(env_id, n_envs, seed, vec_env_cls, env_kwargs)` also adds a Monitor wrapper for episode statistics.
- API differences from plain Gymnasium: `reset()` returns observations only (infos in `reset_infos`); `step()` returns 4 values with `dones = terminated or truncated`; copies auto-reset; final observations in `infos[i]["terminal_observation"]`. Set seeds and options with `vec_env.seed(...)` and `vec_env.set_options(...)` before the first reset; they are discarded after each reset. SB3 VecEnv is not Gymnasium's VectorEnv.
- On-policy: 4 to 16 copies is a common range; keep `n_envs x n_steps` sensible. Off-policy: 1 to 4 copies; use step-based `train_freq`; `gradient_steps=-1` matches updates to collected transitions (benchmark it).
- Wrappers: `VecNormalize` (running mean and variance of observations and rewards; save separately; freeze for evaluation), `VecFrameStack` (stack frames, e.g. 4 for Atari, to give velocity information), `VecVideoRecorder`, `VecCheckNan` (debugging), `VecTransposeImage` (HWC to CHW).
- Calling environment methods: `vec_env.env_method("name", args, indices=...)`, `get_attr`, `set_attr`; prefer an explicit setter applied at the next reset (e.g. curriculum difficulty).

## Callbacks

- `_on_step()` runs once per vector step; `n_calls` counts calls, `num_timesteps` counts transitions over all copies. EvalCallback `eval_freq` and CheckpointCallback `save_freq` count calls: use `max(interval // n_envs, 1)`. `EveryNTimesteps` and `LogEveryNTimesteps` compare total transitions.
- Hooks: `_init_callback`, `_on_training_start`, `_on_rollout_start`, `_on_rollout_end` (before the following gradient update), `_on_training_end`. Returning False from `_on_step` stops training. Attributes: `model`, `training_env`, `logger`, `n_calls`, `num_timesteps`, `locals`, `globals`, `parent`. `locals` contents depend on the algorithm and phase; inspect keys on the first call.
- **EvalCallback** (separate environment, same observation wrappers; saves `best_model.zip` and `evaluations.npz` but not normalization statistics). **CheckpointCallback** files include the transition count, e.g. `rl_model_10000_steps.zip`, `rl_model_vecnormalize_10000_steps.pkl`, `rl_model_replay_buffer_10000_steps.pkl`.
- Stopping: `StopTrainingOnRewardThreshold(reward_threshold=200)` as `callback_on_new_best`; `StopTrainingOnNoModelImprovement(max_no_improvement_evals=10, min_evals=20)` as `callback_after_eval`; `StopTrainingOnMaxEpisodes(max_episodes=1000)` counts per environment (total target is 1000 x n_envs). `ProgressBarCallback()` or `learn(progress_bar=True)` needs tqdm and rich. `log_interval` belongs to `learn()`.
- Chaining: `CallbackList([...])` or a plain list.
- `logger.record` keeps the latest value; `record_mean` averages until the next dump. Define success and its denominator explicitly; entropy is not success.
- Learning-rate schedules go through the algorithm's `learning_rate` argument so updates do not overwrite callback changes. Curricula: change difficulty through an environment setter applied at the next reset; keep an explicit schedule index; keep evaluation difficulty fixed and described.

## Saving, loading and inspection

`model.save(path)`; `Algo.load(path, env=env, device="cpu")`; `model.get_parameters()` and `model.set_parameters(params)`; `model.policy.state_dict()`. Replay buffers: `save_replay_buffer` and `load_replay_buffer`. Continue training with `learn(..., reset_num_timesteps=False)` and a live environment.

## Common issues

Memory errors: smaller `buffer_size` or fewer environments. Slow training: try vector environments (SubprocVecEnv only for expensive environments). Unstable training: other algorithm, tuned learning rate, reward scaling.
