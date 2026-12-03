# Colab checks (pure Python, no PufferLib needed)

These cells run in Google Colab (open colab.research.google.com in the phone's browser, add a code cell, paste, run). They use only the Python standard library, so they work in any runtime. They rewrite the original's command-line tools as notebook functions with the same rules. They test environments and plans; they do not install, import or train PufferLib, and their results say nothing about PufferLib's speed or learning quality.

Run the cells in order; each later cell uses functions from earlier ones.

## Cell 1: synthetic environment

A tiny deterministic Gymnasium-style environment: a point moves left, stays or moves right and must reach a target. Reaching it is a true terminal (reward 1); running out of steps is a truncation (reward is minus the distance each step).

```python
import math, random

class DiscreteSpace:
    """Minimal stand-in for gymnasium.spaces.Discrete(n)."""
    def __init__(self, n):
        self.n, self.shape, self._rng = n, (), random.Random()
    def seed(self, seed=None):
        self._rng.seed(seed)
    def sample(self):
        return self._rng.randrange(self.n)
    def contains(self, x):
        return isinstance(x, int) and not isinstance(x, bool) and 0 <= x < self.n

class BoxSpace:
    """Minimal one-dimensional box of finite floats."""
    def __init__(self, low, high, size):
        self.low, self.high, self.shape = low, high, (size,)
    def contains(self, x):
        if not isinstance(x, (list, tuple)) or len(x) != self.shape[0]:
            return False
        return all(isinstance(v, (int, float)) and not isinstance(v, bool)
                   and math.isfinite(v) and self.low <= v <= self.high for v in x)

class SyntheticGymEnv:
    """Move a point left/stay/right until it reaches a target (Gymnasium five-tuple API)."""
    metadata = {"render_modes": []}
    def __init__(self, max_steps=16):
        if not 1 <= max_steps <= 10_000:
            raise ValueError("max_steps must be between 1 and 10000")
        self.max_steps = max_steps
        self.observation_space = BoxSpace(-1.0, 1.0, 4)
        self.action_space = DiscreteSpace(3)
        self._rng = random.Random()
        self._initialized = self._done = False
        self._position, self._target, self._step_count, self._last_action = 0.0, 0.75, 0, 0.0
    def _obs(self):
        return [self._position, self._target, self._step_count / self.max_steps, self._last_action]
    def reset(self, *, seed=None, options=None):
        if seed is not None:
            self._rng.seed(seed)
        if options is not None and set(options) - {"position", "target"}:
            raise ValueError("reset options may contain only position and target")
        self._position = self._rng.uniform(-0.5, 0.5)
        self._target = self._rng.choice((-0.75, 0.75))
        if options:
            self._position = float(options.get("position", self._position))
            self._target = float(options.get("target", self._target))
        if not (-1.0 <= self._position <= 1.0 and -1.0 <= self._target <= 1.0):
            raise ValueError("position and target must be within [-1, 1]")
        self._step_count, self._last_action = 0, 0.0
        self._initialized, self._done = True, False
        return self._obs(), {"seed": seed, "synthetic": True}
    def step(self, action):
        if not self._initialized:
            raise RuntimeError("reset() must be called before step()")
        if self._done:
            raise RuntimeError("reset() must be called after termination or truncation")
        if not self.action_space.contains(action):
            raise ValueError(f"action {action!r} is outside the action space")
        movement = (-0.125, 0.0, 0.125)[action]
        self._position = max(-1.0, min(1.0, self._position + movement))
        self._last_action = movement / 0.125
        self._step_count += 1
        distance = abs(self._target - self._position)
        terminated = distance <= 0.0625                      # task reached: true terminal
        truncated = self._step_count >= self.max_steps and not terminated   # time limit
        reward = 1.0 if terminated else -distance
        self._done = terminated or truncated
        return self._obs(), float(reward), terminated, truncated, {"distance": distance, "episode_step": self._step_count}
    def close(self):
        self._initialized, self._done = False, True
```

## Cell 2: contract checker

Works on the synthetic environment and on any single-agent Gymnasium environment. Give it a function with no arguments that builds a fresh environment.

```python
import numbers

def _plain(x):
    """Turn arrays / nested containers into plain Python values for comparison."""
    if hasattr(x, "tolist"):
        return x.tolist()
    if isinstance(x, dict):
        return {k: _plain(v) for k, v in x.items()}
    if isinstance(x, (list, tuple)):
        return [_plain(v) for v in x]
    return x

def _is_flag(x):
    return type(x).__name__ in ("bool", "bool_")

def _is_finite_scalar(x):
    return (isinstance(x, numbers.Real) and not _is_flag(x)
            and math.isfinite(float(x)))

def check_contract(make_env, *, seed=42, steps=64, episodes=8, trace_len=6, verbose=True):
    """Bounded single-agent Gymnasium contract test. make_env: zero-argument function you wrote."""
    if not (1 <= steps <= 10_000 and 1 <= episodes <= 100):
        raise ValueError("keep steps in 1..10000 and episodes in 1..100")
    errors = []
    def need(ok, msg):
        if not ok and msg not in errors:
            errors.append(msg)
    def check_reset(result, env):
        need(isinstance(result, tuple) and len(result) == 2, "reset() must return (observation, info)")
        if isinstance(result, tuple) and len(result) == 2:
            obs, info = result
            need(env.observation_space.contains(obs), "reset observation is outside observation_space")
            need(isinstance(info, dict), "reset info must be a dict")
    def check_step(result, env):
        need(isinstance(result, tuple) and len(result) == 5,
             "step() must return (observation, reward, terminated, truncated, info)")
        if not (isinstance(result, tuple) and len(result) == 5):
            return True, False, False
        obs, reward, terminated, truncated, info = result
        need(env.observation_space.contains(obs), "step observation is outside observation_space")
        need(_is_finite_scalar(reward), "reward must be a finite number (not bool, NaN or inf)")
        need(_is_flag(terminated), "terminated must be a bool")
        need(_is_flag(truncated), "truncated must be a bool")
        need(isinstance(info, dict), "step info must be a dict")
        return bool(terminated or truncated), bool(terminated), bool(truncated)

    env = make_env()
    need(hasattr(env, "observation_space"), "missing observation_space")
    need(hasattr(env, "action_space"), "missing action_space")
    counts = {"steps": 0, "episodes": 0, "terminated": 0, "truncated": 0, "both": 0}
    try:
        env.action_space.seed(seed + 1)          # action sampling has its own seed
        check_reset(env.reset(seed=seed), env)
        while counts["steps"] < steps and counts["episodes"] < episodes:
            action = env.action_space.sample()
            need(env.action_space.contains(action), "sampled action is not in action_space")
            done, term, trunc = check_step(env.step(action), env)
            counts["steps"] += 1
            if done:
                counts["episodes"] += 1
                counts["terminated"] += term
                counts["truncated"] += trunc
                counts["both"] += term and trunc
                check_reset(env.reset(seed=seed + counts["episodes"]), env)
    finally:
        env.close()

    # Same seed + same action trace must give the same results.
    probe = make_env()
    probe.action_space.seed(seed + 2)
    trace = [probe.action_space.sample() for _ in range(trace_len)]
    probe.close()
    a, b = make_env(), make_env()
    try:
        need(_plain(a.reset(seed=seed)) == _plain(b.reset(seed=seed)),
             "same reset seed gave different results")
        for act in trace:
            ra, rb = a.step(act), b.step(act)
            need(_plain(ra) == _plain(rb), "same seed and action trace gave different results")
            if ra[2] or ra[3]:
                break
    finally:
        a.close(); b.close()

    if counts["episodes"] == 0:
        errors.append("no episode ended within the step budget: the end-of-episode path was not tested")
    result = {"status": "passed" if not errors else "failed", "errors": errors, "observed": counts, "seed": seed}
    if verbose:
        print(result)
    return result

check_contract(lambda: SyntheticGymEnv(max_steps=16))
```

Checking a Gymnasium environment (Colab already has `gymnasium`; otherwise run `%pip -q install gymnasium` first):

```python
import gymnasium
check_contract(lambda: gymnasium.make("CartPole-v1"), steps=500, episodes=5)
```

Read the result: `status` passed or failed, the list of `errors`, and `observed` counts of steps, finished episodes, terminations, truncations and both-at-once. If no episode ended, raise `steps` or lower the time limit: the end-of-episode path must be tested. A NaN reward also breaks the same-seed comparison, because NaN never equals itself. The checker covers single-agent API rules only; it cannot tell whether the reward makes sense or the task is learnable. Gymnasium's own `gymnasium.utils.env_checker.check_env(env)` is a useful second opinion.

## Cell 3: plan checker

`default_plan(profile)` gives a small, local, CPU-only plan that never starts training; `check_plan(plan)` returns a list of errors (an empty list means the plan is accepted).

```python
import re
STABLE_SDIST_SHA256 = "7df3a3e3f5f894d78d2a1f5374097890aec01473183e748abefe4f3faa10eaa9"
SOURCE_4_COMMIT = "25647630e1b15330bb3153a5a0d3ff8d234c3acf"
MAX_STEPS, MAX_ENVS, MAX_WORKERS, MAX_EVAL_EPISODES = 1_000_000_000, 65_536, 256, 10_000
_SLUG = re.compile(r"^[a-z0-9][a-z0-9_-]{0,63}$")
_SECRET = re.compile(r"(?:^|_)(?:api_?key|token|secret|password|credential|private_?key|authorization)(?:$|_)", re.I)

def default_plan(profile="pypi-3.0.0"):
    plan = {
        "schema_version": 1, "profile": profile,
        "environment": {"adapter": "synthetic", "name": "synthetic", "provenance_verified": True},
        "training": {"device": "cpu", "horizon": 16, "minibatch_size": 256, "seed": 42, "total_timesteps": 10_000},
        "evaluation": {"deterministic": True, "episodes": 10, "seed": 1_000_042, "separate": True},
        "logging": {"backend": "none", "disclosure_ack": False, "external_opt_in": False, "upload_checkpoints": False},
        "checkpoint": {"format": "state_dict", "trusted_only": True},
    }
    if profile == "pypi-3.0.0":
        plan["package"] = {"name": "pufferlib", "version": "3.0.0", "sha256": STABLE_SDIST_SHA256}
        plan["vectorization"] = {"backend": "serial", "batch_size": 4, "num_envs": 4, "num_workers": 1,
                                 "start_method": "spawn", "zero_copy": False}
    elif profile == "source-4.0":
        plan["package"] = {"name": "pufferlib", "version": "4.0.0-source", "commit": SOURCE_4_COMMIT}
        plan["vectorization"] = {"backend": "torch", "num_buffers": 2, "num_threads": 1,
                                 "start_method": "spawn", "total_agents": 64}
    else:
        raise ValueError("profile must be pypi-3.0.0 or source-4.0")
    return plan

def _secret_paths(value, path="$"):
    found = []
    if isinstance(value, dict):
        for k, v in value.items():
            norm = re.sub(r"[^a-z0-9]+", "_", str(k).lower()).strip("_")
            if _SECRET.search(norm):
                found.append(f"{path}.{k}")
            found += _secret_paths(v, f"{path}.{k}")
    elif isinstance(value, list):
        for i, v in enumerate(value):
            found += _secret_paths(v, f"{path}[{i}]")
    return found

def check_plan(plan):
    """Return a list of schema and safety errors (empty list = plan accepted). Never starts training."""
    if not isinstance(plan, dict):
        return ["$ must be an object"]
    errors = []
    def keys(m, allowed, path):
        errors.extend(f"{path}.{k} is required" for k in sorted(allowed - m.keys()))
        errors.extend(f"{path}.{k} is not allowed" for k in sorted(m.keys() - allowed))
    def integer(v, path, lo, hi):
        if isinstance(v, bool) or not isinstance(v, int):
            errors.append(f"{path} must be an integer"); return None
        if not lo <= v <= hi:
            errors.append(f"{path} must be between {lo} and {hi}"); return None
        return v
    def boolean(v, path):
        if not isinstance(v, bool):
            errors.append(f"{path} must be boolean"); return None
        return v
    def section(name):
        v = plan.get(name)
        if not isinstance(v, dict):
            errors.append(f"$.{name} must be an object"); return {}
        return v

    errors += [f"{p} looks like a credential; never put secrets in a plan" for p in _secret_paths(plan)]
    keys(plan, {"schema_version", "profile", "package", "environment", "training",
                "vectorization", "evaluation", "logging", "checkpoint"}, "$")
    if plan.get("schema_version") != 1:
        errors.append("$.schema_version must equal 1")
    profile = plan.get("profile")
    if profile not in ("pypi-3.0.0", "source-4.0"):
        errors.append("$.profile must be pypi-3.0.0 or source-4.0 (native 5.0 has no plan schema)")
        return errors
    pkg, env, tr, vec, ev, log, ck = (section(n) for n in
        ("package", "environment", "training", "vectorization", "evaluation", "logging", "checkpoint"))

    # package: pinned and hash/commit verified
    if profile == "pypi-3.0.0":
        keys(pkg, {"name", "version", "sha256"}, "$.package")
        if pkg.get("version") != "3.0.0": errors.append("$.package.version must equal 3.0.0")
        if pkg.get("sha256") != STABLE_SDIST_SHA256: errors.append("$.package.sha256 must match the published 3.0.0 sdist")
    else:
        keys(pkg, {"name", "version", "commit"}, "$.package")
        if not (isinstance(pkg.get("commit"), str) and re.fullmatch(r"[0-9a-f]{40}", pkg["commit"])):
            errors.append("$.package.commit must be a pinned 40-character commit")
        if pkg.get("version") != "4.0.0-source": errors.append("$.package.version must equal 4.0.0-source")
    if pkg.get("name") != "pufferlib": errors.append("$.package.name must equal pufferlib")

    # environment: a plain name, never a dotted import path; provenance checked
    keys(env, {"adapter", "name", "provenance_verified"}, "$.environment")
    name = env.get("name")
    if not (isinstance(name, str) and _SLUG.fullmatch(name)):
        errors.append("$.environment.name must be a short lowercase name; dotted import paths are not accepted")
    if env.get("adapter") not in {"synthetic", "gymnasium", "pettingzoo", "native-ocean"}:
        errors.append("$.environment.adapter is not allowlisted")
    if name == "synthetic" and env.get("adapter") != "synthetic":
        errors.append("the synthetic environment must use the synthetic adapter")
    if name != "synthetic" and env.get("adapter") == "synthetic":
        errors.append("a non-synthetic environment cannot use the synthetic adapter")
    if env.get("provenance_verified") is not True:
        errors.append("$.environment.provenance_verified must be true")
    if profile == "source-4.0" and env.get("adapter") in {"gymnasium", "pettingzoo"}:
        errors.append("source-4.0 has no Gymnasium/PettingZoo emulation adapter")

    # training
    keys(tr, {"device", "horizon", "minibatch_size", "seed", "total_timesteps"}, "$.training")
    if tr.get("device") not in {"cpu", "cuda"}: errors.append("$.training.device must be cpu or cuda")
    integer(tr.get("seed"), "$.training.seed", 0, 2**32 - 1)
    integer(tr.get("total_timesteps"), "$.training.total_timesteps", 1, MAX_STEPS)
    horizon = integer(tr.get("horizon"), "$.training.horizon", 1, 65_536)
    minibatch = integer(tr.get("minibatch_size"), "$.training.minibatch_size", 1, 16_777_216)
    if horizon and minibatch and minibatch % horizon:
        errors.append("$.training.minibatch_size must be divisible by horizon")

    # vectorization
    if profile == "pypi-3.0.0":
        keys(vec, {"backend", "batch_size", "num_envs", "num_workers", "start_method", "zero_copy"}, "$.vectorization")
        backend = vec.get("backend")
        if backend not in {"serial", "multiprocessing", "native"}:
            errors.append("$.vectorization.backend is invalid for PufferLib 3.0.0")
        n = integer(vec.get("num_envs"), "$.vectorization.num_envs", 1, MAX_ENVS)
        w = integer(vec.get("num_workers"), "$.vectorization.num_workers", 1, MAX_WORKERS)
        b = integer(vec.get("batch_size"), "$.vectorization.batch_size", 1, MAX_ENVS)
        zc = boolean(vec.get("zero_copy"), "$.vectorization.zero_copy")
        if vec.get("start_method") not in {"spawn", "forkserver"}:
            errors.append("$.vectorization.start_method must be spawn or forkserver")
        if n and w and n % w: errors.append("$.vectorization.num_envs must be divisible by num_workers")
        if n and b and b > n: errors.append("$.vectorization.batch_size cannot exceed num_envs")
        if n and b and zc and n % b: errors.append("$.vectorization.num_envs must be divisible by batch_size when zero_copy is true")
        if n and w and b and n % w == 0 and b % (n // w):
            errors.append("$.vectorization.batch_size must be divisible by envs_per_worker")
        if backend == "native" and n != 1:
            errors.append("$.vectorization.num_envs must equal 1 for the stable native backend")
    else:
        keys(vec, {"backend", "num_buffers", "num_threads", "start_method", "total_agents"}, "$.vectorization")
        if vec.get("backend") not in {"native", "torch"}: errors.append("$.vectorization.backend must be native or torch")
        agents = integer(vec.get("total_agents"), "$.vectorization.total_agents", 1, MAX_ENVS)
        buffers = integer(vec.get("num_buffers"), "$.vectorization.num_buffers", 1, 256)
        integer(vec.get("num_threads"), "$.vectorization.num_threads", 1, MAX_WORKERS)
        if vec.get("start_method") != "spawn": errors.append("$.vectorization.start_method must be spawn for 4.0")
        if agents and buffers and agents % buffers: errors.append("$.vectorization.total_agents must be divisible by num_buffers")
        if agents and horizon and minibatch and minibatch > agents * horizon:
            errors.append("$.training.minibatch_size cannot exceed total_agents * horizon")

    # evaluation: separate and with different seeds
    keys(ev, {"deterministic", "episodes", "seed", "separate"}, "$.evaluation")
    boolean(ev.get("deterministic"), "$.evaluation.deterministic")
    boolean(ev.get("separate"), "$.evaluation.separate")
    integer(ev.get("episodes"), "$.evaluation.episodes", 1, MAX_EVAL_EPISODES)
    integer(ev.get("seed"), "$.evaluation.seed", 0, 2**32 - 1)
    if ev.get("separate") is not True: errors.append("$.evaluation.separate must be true")
    if ev.get("seed") == tr.get("seed"): errors.append("training and evaluation seeds must differ")

    # logging: local by default; external needs opt-in, disclosure and upload approval
    keys(log, {"backend", "disclosure_ack", "external_opt_in", "upload_checkpoints"}, "$.logging")
    lb = log.get("backend")
    if lb not in {"none", "wandb", "neptune"}:
        errors.append("$.logging.backend must be none, wandb, or neptune")
    else:
        if lb == "neptune": errors.append("Neptune hosted service shut down on 2026-03-05; use local logging")
        opt = boolean(log.get("external_opt_in"), "$.logging.external_opt_in")
        ack = boolean(log.get("disclosure_ack"), "$.logging.disclosure_ack")
        up = boolean(log.get("upload_checkpoints"), "$.logging.upload_checkpoints")
        if lb == "none" and True in (opt, ack, up):
            errors.append("external logging flags must be false when backend is none")
        if lb != "none" and not (opt is True and ack is True):
            errors.append("external logging requires external_opt_in=true and disclosure_ack=true")
        if lb == "wandb" and up is not True:
            errors.append("W&B training in 3.0/4.0 uploads the model at close; upload_checkpoints=true is required")

    # checkpoint
    keys(ck, {"format", "trusted_only"}, "$.checkpoint")
    if ck.get("format") not in {"state_dict", "native-bin", "opaque"}: errors.append("$.checkpoint.format is invalid")
    if ck.get("trusted_only") is not True: errors.append("$.checkpoint.trusted_only must be true")
    return errors

import json
plan = default_plan("pypi-3.0.0")          # or "source-4.0"
plan["vectorization"].update(backend="multiprocessing", num_envs=8, num_workers=2, batch_size=4)
print(json.dumps(plan, indent=2))
print(check_plan(plan) or "plan accepted")
```

## Cell 4: seed plan

```python
def seed_plan(base_seed=42, replicates=3, eval_episodes=100):
    if not (1 <= replicates <= 32 and 1 <= eval_episodes <= 10_000 and 0 <= base_seed <= 2**32 - 1_000_033):
        raise ValueError("replicates 1..32, eval_episodes 1..10000, base_seed in range")
    train = [base_seed + i for i in range(replicates)]
    evals = [base_seed + 1_000_000 + i for i in range(replicates)]
    assert not set(train) & set(evals), "training and evaluation seeds overlap"
    return {"train_seeds": train, "eval_seeds": evals, "episodes_per_eval_seed": eval_episodes}

seed_plan(base_seed=42, replicates=3, eval_episodes=100)
```

## Cell 5: checkpoint fingerprint

Hashes and classifies a checkpoint's bytes. It never imports Torch, unpickles, opens archive members or extracts files. A matching hash says the file is the one you expected; it does not make an untrusted file safe to load.

```python
import hashlib, os

def inspect_checkpoint(path, expected_sha256=None, max_bytes=10 * 1024**3):
    """Hash and classify a file's bytes. Never unpickles, imports torch, or opens archive members."""
    if os.path.islink(path) or not os.path.isfile(path):
        raise ValueError("give the path of one regular file (not a link or folder)")
    size = os.path.getsize(path)
    if size > max_bytes:
        raise ValueError("file larger than the cap")
    h, prefix = hashlib.sha256(), b""
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1 << 20), b""):
            if not prefix:
                prefix = chunk[:16]
            h.update(chunk)
    digest = h.hexdigest()
    if prefix.startswith(b"PK\x03\x04"):
        family = "zip container (torch.save format): may hold a pickle program; not opened"
    elif prefix.startswith(b"\x80"):
        family = f"pickle-like (protocol byte {prefix[1] if len(prefix) > 1 else '?'}): loading runs code"
    else:
        family = "opaque bytes (e.g. native .bin raw weights): cannot be validated by hashing"
    out = {"path": path, "bytes": size, "sha256": digest, "family": family}
    if expected_sha256 is not None:
        out["matches_expected"] = digest == expected_sha256.lower()
    return out

# Upload a file with the Files panel first, then:
# inspect_checkpoint("/content/model.pt", expected_sha256="paste the published sha256 here")
```

## Cell 6: synthetic vectorization benchmark

Times a fixed amount of work (agent steps) with warmup and several repeats, serially or across worker processes. In a notebook, worker processes started with `spawn` cannot find functions defined in cells, so this cell uses `fork` (fine here because nothing in it uses CUDA or threads). Real PufferLib code should follow the start-method advice in env_vector_policy.md and record the method used.

```python
import multiprocessing as mp, platform, statistics, time

def run_partition(payload):
    start, count, steps_per_env, seed, max_steps = payload
    agent_steps, checksum, resets = 0, 0.0, 0
    for offset in range(count):
        idx = start + offset
        env = SyntheticGymEnv(max_steps=max_steps)
        env.reset(seed=seed + idx)
        env_resets = 0
        for t in range(steps_per_env):
            action = (seed + 17 * idx + t) % env.action_space.n   # fixed, reproducible workload
            obs, reward, terminated, truncated, _ = env.step(action)
            checksum += reward + obs[0] * 1e-6
            agent_steps += 1
            if terminated or truncated:
                env_resets += 1; resets += 1
                env.reset(seed=seed + idx + env_resets * 1_000_003)
        env.close()
    return {"agent_steps": agent_steps, "checksum": checksum, "resets": resets}

def partitions(num_envs, workers, steps_per_env, seed, max_steps):
    base, rem = divmod(num_envs, workers)
    parts, start = [], 0
    for w in range(workers):
        c = base + int(w < rem)
        if c:
            parts.append((start, c, steps_per_env, seed, max_steps)); start += c
    return parts

def benchmark(backend="serial", num_envs=4, workers=1, steps_per_env=1000, repeats=5,
              warmup_steps=100, seed=42, max_steps=16, start_method="fork"):
    if not (3 <= repeats <= 20 and 1 <= num_envs <= 1024 and 1 <= workers <= 64 and 1 <= steps_per_env <= 100_000):
        raise ValueError("keep repeats 3..20, num_envs <= 1024, workers <= 64, steps_per_env <= 100000")
    workers = min(workers, num_envs) if backend == "multiprocessing" else 1
    parts = partitions(num_envs, workers, steps_per_env, seed, max_steps)
    warm = partitions(num_envs, workers, warmup_steps, seed, max_steps)
    times, sps, checks, pool = [], [], [], None
    try:
        if backend == "multiprocessing":
            pool = mp.get_context(start_method).Pool(processes=workers)
            if warmup_steps: pool.map(run_partition, warm)
        elif warmup_steps:
            for p in warm: run_partition(p)
        for r in range(repeats):
            adj = [(s, c, n, sd + r, m) for s, c, n, sd, m in parts]
            t0 = time.perf_counter()
            res = pool.map(run_partition, adj) if pool else [run_partition(p) for p in adj]
            dt = time.perf_counter() - t0
            steps = sum(x["agent_steps"] for x in res)
            times.append(dt); sps.append(steps / dt); checks.append(sum(x["checksum"] for x in res))
    finally:
        if pool is not None:
            pool.close(); pool.join()
    q = sorted(sps)
    pct = lambda f: q[round((len(q) - 1) * f)]
    return {"backend": backend, "start_method": start_method if pool else None, "num_envs": num_envs,
            "workers": workers, "steps_per_env": steps_per_env, "repeats": repeats,
            "sps_samples": [round(x) for x in sps], "sps_median": round(statistics.median(sps)),
            "sps_p10": round(pct(0.10)), "sps_p90": round(pct(0.90)),
            "checksum_first_repeat": round(checks[0], 6),
            "logical_cpus": os.cpu_count(), "python": platform.python_version(),
            "env_construction_inside_timing": True,
            "warning": "Synthetic harness only: not PufferLib, not training speed, not comparable across machines."}

serial = benchmark("serial", num_envs=8, steps_per_env=2000)
multi = benchmark("multiprocessing", num_envs=8, workers=2, steps_per_env=2000)
print(serial); print(multi)
```

Compare the two only because the workload is identical (same environments, steps and seeds; the checksums should be equal up to rounding). A free Colab runtime has about two CPU cores, so extra workers often do not help: this is exactly the kind of result to report honestly. The numbers describe this harness on this machine only.

## Optional and untested: trying PufferLib 3.0.0 in Colab

The published archive needs NumPy below 2 and Gymnasium 0.29.1 or lower and compiles native code, while current Colab ships NumPy 2. This was not tested and may fail; if it fails, stop and use the checks above, do not force it. Use a fresh runtime with no Drive mounted and no secrets set, so the build runs in a disposable sandbox.

```python
# 1. Download the exact source archive (nothing is run), then verify its hash before installing anything.
import hashlib, pathlib, urllib.request
url = ("https://files.pythonhosted.org/packages/7c/e1/5292f9b69c6263707b40ba04a87e6b9bcc177281d31092f77afd90c412f1/"
       "pufferlib-3.0.0.tar.gz")
f = pathlib.Path("/content/puffer_sdist/pufferlib-3.0.0.tar.gz")
f.parent.mkdir(exist_ok=True)
urllib.request.urlretrieve(url, f)
digest = hashlib.sha256(f.read_bytes()).hexdigest()
print(digest == "7df3a3e3f5f894d78d2a1f5374097890aec01473183e748abefe4f3faa10eaa9", digest)
```

Only if that prints `True`, and after reading the archive's `setup.py` for downloads and build steps (`!tar -xzf /content/puffer_sdist/pufferlib-3.0.0.tar.gz -C /content/puffer_sdist` unpacks it for reading without running it):

```python
# 2. Pin the old dependencies, then install from the verified local file. Restart the runtime afterwards.
%pip -q install "numpy<2" "gymnasium==0.29.1" "pettingzoo==1.24.1"
%pip -q install /content/puffer_sdist/pufferlib-3.0.0.tar.gz
```

Then run the 3.0 Serial example from env_vector_policy.md and record the versions Colab actually resolved (`%pip freeze`). The archive's dependency list is not fully locked, so write down that the environment is not reproducible beyond those recorded versions.
