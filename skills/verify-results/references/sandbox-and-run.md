# Setting Up a Clean Run

A reproduction only means something if it runs from a **pinned, isolated environment** (one where every package version is fixed and nothing else is installed), not the student's everyday setup where leftover packages, cached model files and environment settings quietly make things work. Claude builds the recipe; **the student runs it**.

## Why a clean environment

Reproduction failures cluster around environment drift: an unpinned package that silently upgraded, a model file cached somewhere outside the project, a setting in the student's profile, a random seed never fixed, a data file present on their computer but missing from the project. A clean environment exposes exactly these.

## Strongest isolation the project supports (best first)

1. **Container** (Dockerfile, Apptainer/Singularity): pins the operating system too.
2. **Conda/mamba environment** from `environment.yml`.
3. **Fresh virtual environment** with `requirements.txt` (ideally with hashes).
4. **Lockfile install** (poetry, pip-sync, uv) when a lockfile exists.

If the project has no dependency spec at all, that is itself a finding: the environment can't be pinned.

## Recipe to give the student (they run it)

On a computer, in a terminal:

```sh
# 1. fresh, isolated environment (never the main/system Python)
python3 -m venv .repro-env && . .repro-env/bin/activate
# then install from the project's dependency spec, e.g. the requirements file

# 2. fix randomness the project exposes
export PYTHONHASHSEED=0
# plus the project's own seed flags, deterministic GPU settings, etc.

# 3. run the project's OWN tests first: a concrete pass/fail gate
pytest -q            # or the project's documented test command

# 4. run the documented reproduce command, saving metrics to a file
#    (use the exact command from the README, writing e.g. run.json)
```

### Google Colab version (works from a phone browser)

1. Open a new notebook at colab.research.google.com and choose **Runtime → Disconnect and delete runtime** so it starts clean.
2. Upload the project or clone it in a cell, then install exactly the pinned versions from the requirements file in a cell (`%pip` followed by the requirements file option).
3. Set seeds in the first code cell (Python `random`, NumPy, and the ML library's own seed function).
4. Run the project's tests in a cell (`!pytest -q`).
5. Run the reproduce command and print the metrics, or save them to a JSON file and print it.
6. Paste the printed metrics back into the chat.

Colab's preinstalled packages are not pinned to the project's versions; note this as a limitation when comparing.

## Run the project's own tests before comparing any numbers

The test suite gives an external, measurable result (pass or fail). If tests fail, stop and report; comparing numbers from a broken build is meaningless.

## Randomness: agreement within tolerance, not exact equality

GPU nondeterminism, data shuffling and package version changes make bit-identical outputs rare, and badge programmes ask only for agreement within a tolerance that doesn't change the claims.

- Fix every seed the project exposes; note any it doesn't.
- Set the tolerance to the metric's natural scale.
- A small, explained gap is a **match**. A gap that would change a ranking, a significance claim or a headline number is a **mismatch** to reconcile.

## The boundary

- The student runs heavy, long or credentialed work (training, multi-hour evaluations, anything needing their data, GPU or passwords).
- Never install into the main environment; only a fresh, disposable one, and only when the student asks.
- Nothing destructive or networked without asking: no deleting files, overwriting checkpoints, unrequested downloads or pushes.
- Never claim a run happened that didn't. If Claude only wrote the recipe, say so, and report unrun steps as *unverified*.

## When a mismatch appears: reconcile, don't smooth over

Usual causes; show the student every one that fits rather than silently picking one:

- **Stale table:** the paper number predates a code change. Update the table or re-run; note which is canonical.
- **Different split, seed or config:** e.g. the run used the validation set where the paper used the test set. Align the config.
- **Selective reporting:** the paper's number is the best of several runs. Report mean ± standard deviation.
- **A real bug** in the code or the metric. The most important one to catch before reviewers do.

Decide with the student which number is correct; never overwrite a paper claim or invent a reconciliation.
