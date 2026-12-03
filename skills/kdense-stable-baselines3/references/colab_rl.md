# Colab cells for Stable Baselines3

Open a new notebook at colab.research.google.com and run the cells in order. The original was checked with SB3 2.9.0, Gymnasium 1.3.0 and PyTorch on CPU; print your versions, because names and defaults change.

## Cell 0: install and versions

```python
%pip -q install "stable-baselines3[extra]"
```

```python
import numpy as np, gymnasium as gym, stable_baselines3, torch
from pathlib import Path
print("SB3", stable_baselines3.__version__, "| Gymnasium", gym.__version__, "| torch", torch.__version__)
```

## Cell 1: the smallest example

```python
from stable_baselines3 import PPO
env = gym.make("CartPole-v1")
model = PPO("MlpPolicy", env, verbose=1, device="cpu", seed=0)
model.learn(total_timesteps=10_000)          # a lower bound; may run slightly longer
model.save("ppo_cartpole")
model = PPO.load("ppo_cartpole", env=env, device="cpu")   # class method: keep the returned model
env.close()
```

## Cell 2: training pipeline (the original's training script)

Separate evaluation environment with its own seed, best-model saving with matching normalization statistics, periodic checkpoints.

```python
from stable_baselines3.common.callbacks import BaseCallback, CheckpointCallback, EvalCallback
from stable_baselines3.common.env_util import make_vec_env
from stable_baselines3.common.vec_env import DummyVecEnv, VecNormalize

class SaveBestNormalization(BaseCallback):
    """Called on each new best model: saves the normalization statistics from the same step."""
    def __init__(self, path):
        super().__init__()
        self.path = Path(path)
    def _on_step(self):
        normalizer = self.model.get_vec_normalize_env()
        if normalizer is not None:
            normalizer.save(str(self.path))
        return True

def train_agent(env_id="CartPole-v1", algorithm=PPO, policy="MlpPolicy", n_envs=4,
                total_timesteps=100_000, eval_freq=10_000, save_freq=10_000,
                log_dir="./logs/", save_path="./models/", *, seed=0, eval_seed=10_000,
                n_eval_episodes=10, normalize=False, vec_env_cls=DummyVecEnv,
                algorithm_kwargs=None, tensorboard=True, device="cpu",
                save_replay_buffer=False, env_kwargs=None):
    """Frequencies are in total transitions. Use a fresh save_path for each run."""
    for name, value in (("n_envs", n_envs), ("total_timesteps", total_timesteps), ("eval_freq", eval_freq),
                        ("save_freq", save_freq), ("n_eval_episodes", n_eval_episodes)):
        if not isinstance(value, int) or isinstance(value, bool) or value <= 0:
            raise ValueError(f"{name} must be a positive integer")
    log_dir, save_path = Path(log_dir), Path(save_path)
    log_dir.mkdir(parents=True, exist_ok=True); save_path.mkdir(parents=True, exist_ok=True)
    best_path = save_path / "best_model"
    env = eval_env = None
    try:
        env = make_vec_env(env_id, n_envs=n_envs, seed=seed, vec_env_cls=vec_env_cls, env_kwargs=env_kwargs)
        eval_env = make_vec_env(env_id, n_envs=1, seed=eval_seed, env_kwargs=env_kwargs)
        params = dict(verbose=1, tensorboard_log=str(log_dir) if tensorboard else None, seed=seed, device=device)
        params.update(algorithm_kwargs or {})
        if normalize:
            gamma = params.get("gamma", 0.99)
            env = VecNormalize(env, gamma=gamma)
            eval_env = VecNormalize(eval_env, training=False, norm_reward=False, gamma=gamma)
        evaluation = EvalCallback(eval_env, best_model_save_path=str(best_path), log_path=str(log_dir / "eval"),
                                  eval_freq=max(eval_freq // n_envs, 1), n_eval_episodes=n_eval_episodes,
                                  deterministic=True,
                                  callback_on_new_best=SaveBestNormalization(best_path / "vecnormalize.pkl"))
        checkpoint = CheckpointCallback(save_freq=max(save_freq // n_envs, 1), save_path=str(save_path),
                                        name_prefix="rl_model", save_replay_buffer=save_replay_buffer,
                                        save_vecnormalize=normalize)
        model = algorithm(policy, env, **params)
        model.learn(total_timesteps=total_timesteps, callback=[evaluation, checkpoint],
                    tb_log_name=f"{algorithm.__name__}_{env_id}")
        model.save(str(save_path / "final_model"))
        if normalize:
            env.save(str(save_path / "final_model_vecnormalize.pkl"))
        if save_replay_buffer and getattr(model, "replay_buffer", None) is not None:
            model.save_replay_buffer(str(save_path / "final_model_replay_buffer.pkl"))
        print("Actual transitions:", model.num_timesteps)
        if (best_path / "best_model.zip").exists():
            print("Best validation model:", best_path / "best_model.zip")
        return model
    finally:
        if eval_env is not None: eval_env.close()
        if env is not None: env.close()

model = train_agent("CartPole-v1", total_timesteps=50_000, save_path="./models/cartpole_seed0", seed=0)
```

Continuous example with normalization: `train_agent("Pendulum-v1", algorithm=SAC, normalize=True, n_envs=1, total_timesteps=20_000, save_path="./models/pendulum_seed0")` after `from stable_baselines3 import SAC`. Use `DummyVecEnv` in notebooks; `SubprocVecEnv` belongs in a script file with an `if __name__ == "__main__":` guard and only helps when each environment step is expensive.

TensorBoard in Colab: `%load_ext tensorboard` then `%tensorboard --logdir ./logs`.

## Cell 3: evaluation (the original's evaluator)

```python
from stable_baselines3.common.evaluation import evaluate_policy
from stable_baselines3.common.vec_env import VecVideoRecorder

def evaluate_agent(model_path, env_id="CartPole-v1", n_eval_episodes=10, deterministic=True,
                   record_video=False, video_folder="./videos/", vec_normalize_path=None, *,
                   algorithm=PPO, seed=20_000, device="cpu", video_length=1000, env_kwargs=None):
    """Mean and episode SD of whole-episode returns in original units, on fresh seeds."""
    if not isinstance(n_eval_episodes, int) or n_eval_episodes <= 0:
        raise ValueError("n_eval_episodes must be a positive integer")
    if algorithm.__name__ == "MaskablePPO":
        raise ValueError("MaskablePPO needs sb3_contrib.common.maskable.evaluation.evaluate_policy")
    if vec_normalize_path is not None and not Path(vec_normalize_path).is_file():
        raise FileNotFoundError(vec_normalize_path)          # never evaluate without the requested statistics
    kwargs = dict(env_kwargs or {})
    kwargs["render_mode"] = "rgb_array" if record_video else None
    env = make_vec_env(env_id, n_envs=1, seed=seed, env_kwargs=kwargs)
    try:
        if vec_normalize_path is not None:
            env = VecNormalize.load(str(vec_normalize_path), env)
            env.training = False          # freeze statistics
            env.norm_reward = False       # report original rewards
        model = algorithm.load(model_path, env=env, device=device)
        if record_video:
            env = VecVideoRecorder(env, video_folder, record_video_trigger=lambda step: step == 0,
                                   video_length=video_length, name_prefix="evaluation")
        mean, std = evaluate_policy(model, env, n_eval_episodes=n_eval_episodes, deterministic=deterministic)
        print(f"Mean reward: {mean:.2f} +/- {std:.2f} (SD across episodes, not a confidence interval)")
        return float(mean), float(std)
    finally:
        env.close()                       # also flushes the video

def compare_models(model_paths, env_id="CartPole-v1", n_eval_episodes=10, *, normalization_paths=None, **kw):
    """Same evaluation seed for every checkpoint; normalization_paths maps each model to ITS statistics."""
    return {p: dict(zip(("mean", "std"), evaluate_agent(p, env_id, n_eval_episodes,
                    vec_normalize_path=None if normalization_paths is None else normalization_paths[p], **kw)))
            for p in model_paths}

evaluate_agent("./models/cartpole_seed0/best_model/best_model.zip")
```

## Cell 4: watch the agent (video)

```python
%pip -q install moviepy
```

```python
evaluate_agent("./models/cartpole_seed0/best_model/best_model.zip", record_video=True, video_length=500)
from IPython.display import Video
import glob
Video(sorted(glob.glob("videos/*.mp4"))[-1], embed=True)
```

Video needs the environment's rendering dependency and an encoder; human-mode windows do not work in Colab.

## Cell 5: custom environment template (grid world)

```python
from gymnasium import spaces
from stable_baselines3.common.env_checker import check_env

class CustomEnv(gym.Env):
    """Agent moves on a grid to a random goal. Observation = [agent_row, agent_col, goal_row, goal_col]:
    the random goal must be observable, otherwise the task is partially observable."""
    metadata = {"render_modes": ["human", "rgb_array"], "render_fps": 30}

    def __init__(self, grid_size=5, render_mode=None):
        super().__init__()
        if not isinstance(grid_size, (int, np.integer)) or isinstance(grid_size, bool) or grid_size < 2:
            raise ValueError("grid_size must be an integer >= 2")
        if render_mode not in (None, *self.metadata["render_modes"]):
            raise ValueError("unsupported render_mode")
        self.grid_size, self.render_mode = grid_size, render_mode
        self.action_space = spaces.Discrete(4)                       # up, down, left, right (starts at 0)
        self.observation_space = spaces.Box(low=0, high=grid_size - 1, shape=(4,), dtype=np.float32)
        self._agent = self._goal = None

    def reset(self, seed=None, options=None):
        super().reset(seed=seed)                                     # seeds self.np_random
        self._agent = self.np_random.integers(0, self.grid_size, size=2)
        self._goal = self.np_random.integers(0, self.grid_size, size=2)
        while np.array_equal(self._agent, self._goal):
            self._goal = self.np_random.integers(0, self.grid_size, size=2)
        return self._obs(), self._info()

    def step(self, action):
        if self._agent is None:
            raise RuntimeError("reset() must be called before step()")
        action = np.asarray(action)
        if action.shape != () or not self.action_space.contains(action):
            raise ValueError("action must be one discrete value in [0, 3]")
        move = np.array([[-1, 0], [1, 0], [0, -1], [0, 1]])[int(action)]
        self._agent = np.clip(self._agent + move, 0, self.grid_size - 1)
        terminated = bool(np.array_equal(self._agent, self._goal))
        reward = 1.0 if terminated else float(-0.1 * np.linalg.norm(self._agent - self._goal))
        truncated = False                                            # the time limit is added at registration
        return self._obs(), reward, terminated, truncated, self._info()

    def _obs(self):
        return np.concatenate((self._agent, self._goal)).astype(np.float32)

    def _info(self):
        return {"agent_position": self._agent.copy(), "goal_position": self._goal.copy(),
                "distance_to_goal": float(np.linalg.norm(self._agent - self._goal))}

    def render(self):
        if self.render_mode == "human":
            grid = np.full((self.grid_size, self.grid_size), ".")
            grid[tuple(self._agent)] = "A"; grid[tuple(self._goal)] = "G"
            print("\n".join(" ".join(r) for r in grid), "\n")
        elif self.render_mode == "rgb_array":
            canvas = np.zeros((self.grid_size * 50, self.grid_size * 50, 3), dtype=np.uint8)
            for pos, colour in ((self._goal, (0, 200, 0)), (self._agent, (40, 100, 255))):
                r, c = pos * 50
                canvas[r:r + 50, c:c + 50] = colour
            return canvas

gym.register(id="CustomEnv-v0", entry_point=CustomEnv, max_episode_steps=100)   # adds a 100-step time limit

check_env(CustomEnv(), warn=True)               # API check only
env = CustomEnv(render_mode="human")           # random-action test with text rendering
obs, info = env.reset(seed=0)
for t in range(10):
    obs, reward, terminated, truncated, info = env.step(env.action_space.sample())
    print(t + 1, obs, round(reward, 3), terminated, truncated); env.render()
    if terminated or truncated: break

env = gym.make("CustomEnv-v0")                  # with the time limit (direct CustomEnv() has none)
model = PPO("MlpPolicy", env, verbose=0, device="cpu", seed=0).learn(total_timesteps=10_000)
obs, info = env.reset(seed=123)
for _ in range(100):
    action, _ = model.predict(obs, deterministic=True)
    obs, reward, terminated, truncated, info = env.step(action)
    if terminated or truncated:
        print("goal reached" if terminated else "timed out", "| last reward", round(reward, 3)); break
```

The original's earlier version observed only the agent (shape 2); checkpoints from that shape cannot be reused.

## Cell 6: several training seeds and a final test

```python
results = []
for s in [0, 1, 2]:
    train_agent("CartPole-v1", total_timesteps=50_000, save_path=f"./models/cp_seed{s}", seed=s,
                eval_seed=10_000 + s, tensorboard=False)
    mean, _ = evaluate_agent(f"./models/cp_seed{s}/best_model/best_model.zip", seed=50_000, n_eval_episodes=20)
    results.append(mean)
print("final-test means per training seed:", np.round(results, 1),
      "| mean", np.mean(results).round(1), "| SD across seeds", np.std(results, ddof=1).round(1))
```

## Cell 7: custom metrics callback and schedules

```python
from collections import deque
class EpisodeMetrics(BaseCallback):
    """Uses Monitor episode summaries from ALL environments, not just env 0."""
    def __init__(self):
        super().__init__(); self.returns = deque(maxlen=100)
    def _on_step(self):
        for done, info in zip(self.locals["dones"], self.locals["infos"]):
            if done and "episode" in info:
                self.returns.append(info["episode"]["r"])
                if "is_success" in info:
                    self.logger.record_mean("custom/success", float(info["is_success"]))
        if self.returns:
            self.logger.record("custom/mean_return_100", float(np.mean(self.returns)))
        return True                                  # False would stop training

from stable_baselines3.common.utils import LinearSchedule
env = make_vec_env("CartPole-v1", n_envs=4, seed=0)
model = PPO("MlpPolicy", env, learning_rate=LinearSchedule(3e-4, 3e-5, 1.0), device="cpu", verbose=0)
model.learn(20_000, callback=EpisodeMetrics())
env.close()
```

If `LinearSchedule` is missing in your version, pass a function of `progress_remaining` (goes from 1 to 0): `learning_rate=lambda p: p * 3e-4`.

## Using a model step by step

```python
obs = vec_env.reset()                                  # VecEnv: observations only; infos in vec_env.reset_infos
action, _states = model.predict(obs, deterministic=True)
obs, rewards, dones, infos = vec_env.step(action)      # 4 values; finished copies reset automatically
# true final observation of a finished episode: infos[i]["terminal_observation"]
# timeout vs real ending: infos[i].get("TimeLimit.truncated")
```

For RecurrentPPO, keep and pass `state` and `episode_start=dones` between calls (all True after reset).
