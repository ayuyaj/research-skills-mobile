---
name: kdense-stable-baselines3
description: Helps train, evaluate and debug single-agent reinforcement learning agents with Stable Baselines3 (PPO, A2C, SAC, TD3, DDPG, DQN, HER, RecurrentPPO, MaskablePPO) and Gymnasium environments in Google Colab, including choosing an algorithm, writing and checking a custom environment, vectorized environments, callbacks for evaluation and checkpoints, observation normalization, and honest reporting of rewards. Use when a student wants to teach an agent a task by trial and error, build their own environment, understand or fix SB3 code, or interpret training curves and evaluation numbers they paste or screenshot.
license: MIT
---

# Reinforcement Learning with Stable Baselines3

Helps a student train an agent that learns by trial and error: it observes a state, picks an action, receives a reward, and improves its policy (its rule for choosing actions) to collect more reward over time. Stable Baselines3 (SB3) provides tested versions of the standard algorithms; Gymnasium provides environments such as CartPole and a standard way to write new ones. Claude explains the ideas, writes complete Colab cells, debugs errors, and helps judge whether results are real.

## What to give me

- The task: what the agent observes, what actions it can take (a few choices, or continuous values like a force), what reward it gets, and when an episode ends. Or name a standard environment (e.g. CartPole-v1, Pendulum-v1, LunarLander).
- Any code, error messages, training logs or plots (paste text or send a screenshot).
- How much compute: Colab CPU is enough for small tasks; say if you need to stay within a short session.

Ask for missing details one at a time, starting with the action type (discrete choices or continuous values), because that decides which algorithms are possible.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the reward design, the algorithm, the training budget, what counts as success). Code runs in Google Colab (free, in the phone's browser): `%pip -q install "stable-baselines3[extra]"`. If a code tool is available in this chat it may be used for small checks, but do not claim training results unless they were actually produced. Never invent rewards, learning curves or "expected scores"; benchmark numbers must come from a cited source with the same environment version and settings.

### Workflow

1. **Define the problem**: observation space, action space, reward, termination (task ends naturally: goal reached or failure) and truncation (cut off by a time limit). The observation must contain what the agent needs to decide (e.g. if the goal moves randomly, the goal's position must be observed).
2. **Choose the algorithm** (table below; details in [references/algorithms_envs_callbacks.md](references/algorithms_envs_callbacks.md)).
3. **Create or adapt the environment** (template in [references/colab_rl.md](references/colab_rl.md)) and **always run `check_env(env)`**. It checks the API only, not whether the reward makes sense, the task is learnable, or the observation is sufficient.
4. **Set up training** with separate training and evaluation environments, seeds, an EvalCallback (saves the best model) and a CheckpointCallback.
5. **Train**, starting with a short smoke run; a short run proves the code works, not that the policy is good.
6. **Evaluate** on a separate environment with new seeds, whole episodes and the original reward units.
7. **Iterate**: change one thing at a time and compare across several independently trained seeds.

| Situation | First choice | Notes |
|---|---|---|
| Starting out, any action type | PPO | Stable, easy to tune; needs many environment steps |
| Discrete actions | PPO, A2C or DQN | DQN works only with discrete actions |
| Continuous actions (Box) | SAC (or TD3, PPO) | SAC and TD3 are continuous-only; use TD3 instead of DDPG |
| Several discrete choices at once (MultiDiscrete, MultiBinary) | PPO or A2C | |
| Expensive simulation, need sample efficiency | SAC, TD3, DQN (off-policy) | They reuse past data from a replay buffer |
| Goal reached or not (sparse reward), goal-conditioned | SAC or TD3 with HER | Needs Dict observations with observation, achieved_goal, desired_goal |
| Agent cannot see everything it needs (partial observability) | RecurrentPPO (sb3-contrib) | Uses an LSTM memory |
| Some actions invalid in some states | MaskablePPO (sb3-contrib) | Needs its own evaluator |
| Quick prototyping | A2C | Less stable |

### Rules that prevent wrong conclusions

- **Normalization**: when training uses `VecNormalize`, save its statistics with the model (they are not saved inside the model), load the statistics from the *same* checkpoint for evaluation, and set `training=False` and `norm_reward=False` so evaluation does not update them and rewards are in original units. EvalCallback's best model does not save matching statistics by itself; the training cell adds a callback that does.
- **Evaluation**: during training, evaluation is validation (it selects the best checkpoint); report a final test on fresh seeds after selection. Report number of episodes, seeds, reward units, wrappers, and deterministic or random action choice. The standard deviation across episodes is not a confidence interval across training runs: train several seeds (e.g. 3 to 5) and report their spread.
- **Timesteps**: `total_timesteps` is a lower bound; vector environments count transitions from all copies. Callback frequencies count calls (one call per vector step), so for an interval of N transitions use `max(N // n_envs, 1)`.
- **PPO rollout**: each update uses `n_envs x n_steps` transitions; choose `batch_size` that divides it.
- **Saving and loading**: `model = PPO.load(path, env=env)` is a class method that returns a new model. The replay buffer is saved separately (`save_replay_buffer`). Resume with `learn(..., reset_num_timesteps=False)`. Load only trusted files: SB3 and VecNormalize files contain serialized Python objects.
- **Images**: use `np.uint8` values 0 to 255 in channel-first order (channels, height, width); SB3 divides by 255 itself. Already-normalized float images need `policy_kwargs={"normalize_images": False}`.
- **Spaces**: Discrete and MultiDiscrete must start at 0; Tuple observations are not supported (use Dict or a flat Box); use `np.float32` for continuous observations, a Python float for reward, Python bools for the flags.
- **Randomness in environments**: use `self.np_random` (seeded by `super().reset(seed=seed)`), never global random generators.
- **Policy type**: `"MlpPolicy"` for vectors, `"CnnPolicy"` for images, `"MultiInputPolicy"` for Dict observations. On small vector tasks, `device="cpu"` is often faster than a GPU.

### Diagnosing a pasted training run

Look at `ep_rew_mean` (average episode reward), `ep_len_mean`, and for PPO `approx_kl`, `clip_fraction`, `entropy_loss`, `explained_variance`. Flat reward from the start: check the reward signal, the observation, exploration and learning rate. Reward rises then collapses: learning rate too high or unstable updates. NaN: check the environment for infinite values (`VecCheckNan`). Training slower with SubprocVecEnv than DummyVecEnv: the environment is too cheap for multiprocessing.

## Output

For code: complete Colab cells (install, environment, check, training with callbacks, evaluation, optional video).

For results:

```markdown
## Experiment record
Environment (ID and version, wrappers, time limit) | Algorithm and key hyperparameters | Policy type
Training budget (actual transitions) | Training seeds | Evaluation seeds | Normalization used and file paired
## Results
Per training seed: final-test mean episode reward (original units), n episodes, deterministic?
Across seeds: mean and spread
## Interpretation and next step
```

## Limits of the phone version

The original's local scripts (training pipeline, evaluator with video, custom environment template) become Colab cells with the same checks. Human-mode rendering windows do not work in Colab, so watching an agent uses recorded video; MuJoCo, Atari and long training budgets may exceed free Colab sessions.
