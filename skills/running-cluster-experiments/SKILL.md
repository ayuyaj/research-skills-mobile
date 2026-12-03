---
name: running-cluster-experiments
description: Plans and reviews multi-job experiment campaigns on Slurm or other shared computing clusters (and other time-limited environments such as notebook sessions) - building a cost model to size walltime per stratum, shaping jobs and arrays, ordering pre-flight checks, staging submissions, making results survive a kill - and diagnoses runs that hit their time limit, produced nothing, silently ran the wrong configuration, or got the wrong number of GPUs. Use when the student is preparing, budgeting, submitting or resuming cluster jobs, or pastes job scripts, logs or scheduler output to be checked.
license: MIT
---

# Running Cluster Experiments

Helps you plan, check and debug batches of experiments on a shared computing cluster (a group of computers where you queue "jobs" with a time limit), so your time allocation buys results instead of crashes and empty files.

**Core principle: a scheduler will kill your job at an arbitrary point, and a cluster will give you less than you asked for. Design for both.** The expensive failures are rarely "the code crashed". They are: the job ran perfectly and wrote nothing; the job ran a different experiment than its name says; the allocation was used up before the first useful step.

The same rules apply to any time-limited environment, such as a free notebook session that disconnects after a few hours.

## What to give me

One of these, pasted as text or as a screenshot:
- **A plan**: what experiments (the grid of datasets × models × seeds, etc.), what cluster or environment, and any timings you have measured.
- **A job script** (the `sbatch` file) and the code's entry point, to review before submitting.
- **Scheduler output or logs** from a run that went wrong (`sacct`, `squeue`, the job's `.out`/`.err` file).

Ask for missing information one item at a time, starting with what the experiment measures.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (what to measure, how much margin, whether to adapt or abort). Real cases behind each rule are in [references/cost-model-and-incidents.md](references/cost-model-and-incidents.md); use them to explain why a rule matters. Never invent timings, queue times or results for the student's cluster: say which numbers must be measured.

### 1. Never compute on a login node

The login node is the shared computer you connect to first. Fine there: `squeue`, `ls`, `sacct`, disk-usage checks, editing, `sbatch`, file transfer. **Not fine**: anything that loops over data, parses a large file, trains, plots, or runs for more than a few seconds, including "just this once" and work already started. Interactive compute is a normal request:

```bash
salloc --account=<alloc> --cpus-per-task=4 --mem=16G --time=1:00:00   # shell on a compute node
srun --jobid=<id> --pty bash                                          # shell inside a running job
```

Asking for less gets compute faster than not asking. If interactive scheduling is slow, use `sbatch`, not the login node.

### 2. Build a cost model before choosing a walltime

Walltime is the time limit you request; the job is killed when it runs out. **Measure the cost per unit (per generation, per epoch, per item) at the real configuration, on the machine that will run it, then multiply.** Not on a smaller model, a shorter run, a different cluster, or an old estimate.

Check the student's plan against these rules and do the arithmetic with them (show it; if a code or analysis tool is available, it may be used for larger tables):
- Measure on the cluster you will submit to. A rate from another machine is an estimate, not a calibration. Two agreeing measurements on other machines are not a trend line.
- This bites hardest for CPU-bound work. GPU work transfers better, but its CPU-side parts (data loading, start-up) do not.
- **Time the most expensive unit**, not a convenient one. If unknown, time one per stratum (a stratum is a group expected to cost about the same: per dataset, model or problem size).
- Add margin for variance **within** a stratum too (different seeds on the same dataset can differ a lot).
- **Watch the trend, not the mean.** If cost per unit rises during a run, the early mean underestimates. Correct for it.
- The underestimate grows with the extrapolation distance. If cost depends on accumulated state, a short calibration is biased.
- Margin calculated against an untrusted measurement is not margin.
- **Set the walltime per stratum, not globally.** A job array shares one `--time`, so submit one array per stratum. Raising every task's time to protect one slow stratum makes everything queue worse.
- **Record the measured rate next to the `--time` line**, with the configuration and the unit measured: "4.6 h/cell on dataset X, 11 h on dataset Y", not "4.6 h/cell".
- Round `--time` down into the cluster's partition time bucket, but never below the measured cost.

**Fixing a walltime after submitting:** `scontrol update JobId=<id> TimeLimit=<new>` on a pending job is accepted but does not move it to a different partition; past the cap it waits forever, shown only as `(Priority)`. Cancel and resubmit instead. Check the caps first with `sinfo -h -o "%P %l" | sort -u`.

### 3. One resource class per job

Do not put parts with different needs (e.g. CPU-only arithmetic and GPU model inference) in one job. Split them: each part gets the right hardware and a fitting walltime, short jobs start sooner, and a killed short job loses less.
- First check that splitting is scientifically neutral: no shared state (random seeds set per part, nothing carried between arms). If state is shared, say so and keep them together.
- **Splitting a job must also split its output path.** Parts that ran one after another now run at the same time; writing to one file becomes a silent lost-update race. One output per part; merge at analysis.

### 4. Adapt or abort: decide by what changes

When the cluster gives less than requested, the question is not how much less, but **whether the shortfall changes what is measured.**
- **Changes only cost** (time, batch size, parallel width, node count) → adapt, and record the adaptation next to the result.
- **Changes what is measured** (a capability the experiment's definition depends on is missing, ignored or silently replaced) → **abort before the expensive part starts, and never run the reduced version under the original name.**

Test question: *if this run completes, will its output file still deserve the name I am about to give it?* If not, abort.

**Pre-flight gates**, in this order (cheapest and most fatal first), all before any model load, server start or data staging:

| Gate | Check | Why it must abort |
|---|---|---|
| Semantic capability | The feature the experiment's meaning depends on is actually active (e.g. constrained decoding really on, not silently ignored) | Otherwise the run completes and measures something else under its own name |
| Parallel width vs devices | Devices allocated equal the width requested (`nvidia-smi -L \| wc -l` vs your parallel setting) | Width 2 on 1 device wastes the whole job |
| Devices on one node | `--nodes=1` was actually set | A device count can be met across nodes; most in-job parallelism cannot span them |
| Environment | Import every module the entry point needs (`python -c "import numpy, sklearn, mypkg"`) | About 1 s here vs discovering it after a long model load |
| Inputs present | Caches and datasets exist and are readable | Offline modes cannot create a missing cache; the job dies late |
| Walltime cap | Requested time ≤ this cluster's maximum | Otherwise unsubmittable; needs checkpointing |
| Output collisions | This task's output paths are unique | See step 7 |

- **Every wait-for-a-service loop needs a timeout**, and the timeout is a gate. An unbounded "wait until healthy" turns a bad node into a full-allocation loss.
- **A polling check that can match the poller never ends.** `pgrep -f` matches full command lines, including the polling shell's own:

  ```sh
  until ! pgrep -qf "myjob input.dat"; do sleep 5; done   # never exits: the loop matches itself
  ```

  Poll on something that cannot describe the poller:

  ```sh
  kill -0 "$PID" 2>/dev/null                 # a PID captured at launch
  squeue -h -j "$JOBID" | grep -q .          # the scheduler's own record
  test -e "$OUTDIR/DONE"                     # a sentinel file the job writes
  ```

  Better: don't poll for completion that is already reported (`--dependency=afterok:$JOBID`, notify-on-exit). Give any poll interval a reason.
- **One failed task in an otherwise healthy array is usually the node, not the code.** Check `sacct -j <id> -X -o JobID,State,NodeList` and `scontrol show node <host> | grep -E 'State|Reason'`; resubmit that index alone.
- Resolve all configuration before anything expensive: a config error should appear in one second, not after a model load.
- Gate only on what the entry points actually use. A gate that causes false aborts is worse than none.

### 5. Results must survive a kill

**The flush unit (how often results are written to disk) must be strictly smaller than the smallest unit of work a walltime can kill.** Anything finished must be on disk before the next thing starts.
- Flush after every unit, not every batch of units.
- Re-check this whenever the job's shape changes: "per row" is a relationship between the code and the submission, not a property of the code.
- Prefer append-only output for many items; whole-file rewrites do not survive a kill.
- Ask directly: **if this dies at 90%, what is on disk?** If "nothing", fix that before submitting.

### 6. Stage the campaign

**Never submit the full array first.** Submit one cheap task that uses the same machinery, and **write down the stage-2 trigger before stage 1 runs** (afterwards you will rationalise whatever you see). A trigger is a checklist with exact commands and a stated meaning for failure, for example:

> Submit the remaining N only if: all smoke tasks COMPLETED; the log shows the derived config line; and both output files exist, each with exactly one record and the expected fields. If only one file exists, the identifier is not reaching the code and the real array would overwrite itself: fix that first.

Design the smoke test to exercise the property you are unsure about, at minimum scale (a collision test needs two array tasks). Staging pays even when the predicted risk does not happen.

**Stage 1 checks the pipeline; it is not a preview of the result.** Do not read a scientific direction from it, not as a hint, not hedged. The bias is structural: you stage on the cheapest unit, which is the least representative. Report stage 1 as "the pipeline works", never "early results suggest".

### 7. Derive identifiers, never hand-write them

If N concurrent tasks each need a unique output path, compute it from the array index:

```bash
# Map SLURM_ARRAY_TASK_ID -> one cell + a unique tag; abort on out-of-range.
if ! ASSIGN="$(python3 grid_task.py --index "$SLURM_ARRAY_TASK_ID" --prefix "$PREFIX")"; then
  echo "ABORT: refused array index ${SLURM_ARRAY_TASK_ID}" >&2; exit 1
fi
eval "$ASSIGN"
echo "[grid] task ${SLURM_ARRAY_TASK_ID} -> ${TAG}"     # makes the mapping auditable in the log
```

- Out-of-range must raise an error, never wrap around (modular arithmetic maps an oversized `--array` back onto cell 0's tag).
- `eval "$(cmd)"` throws away `cmd`'s exit status: capture and test it, or a refused index runs the whole grid under one tag.
- Echo the resolved mapping so each log can be traced to its task.
- Put the index arithmetic in a small tested function, not inline in the batch script. Offer to write `grid_task.py` for the student's grid if they need it.

### 8. Verify tracked state; do not trust notes

Notes record what was submitted, and nobody goes back when it lands. At the start of each session, ask the student to run and paste:

```bash
sacct -X -S <YYYY-MM-DD> -o JobID%16,JobName%20,State,Elapsed,ExitCode
sacct -j <arrayid> -X -n -o State | sort | uniq -c    # array state histogram
```

Then confirm the artifacts, not just the exit code: record count, expected fields, the metric they think they measured. `COMPLETED` means the script exited 0, not that it did what was meant.

### Red flags: stop and check

- About to run a loop, a parse or a plot over ssh → that is a login node.
- Setting `--time` from a number not measured at this configuration, or carrying one unit's cost to unmeasured units, or a rate from another machine.
- Two measurements agree and are treated as confirmation.
- A wait loop with no timeout; a `pgrep -f`/`ps | grep` poll that matches itself.
- About to submit more than 2 tasks of untested machinery.
- Cannot answer "if this dies at 90%, what is on disk?"
- About to hand-write a third unique output tag.
- A required capability is missing and continuing is being considered → abort; a wrong result is worse than no result.
- A stage-1 number described as a finding; "early results suggest" about less than the full grid.
- Progress reported from a status file not re-verified this session; a job called successful because it exited 0.

## Output

Choose the format that fits the request:

- **Campaign plan**: a table of strata with measured rate (and where measured), projected time, margin, `--time` per array; the gate list; flush unit; staging plan with the stage-2 trigger written out; output-path scheme.
- **Script review**: numbered findings, each with the rule it breaks, why it matters, and a corrected snippet; then a pass/fail line for each pre-flight gate.
- **Failure diagnosis**: what the pasted output shows (quote the lines), the most likely cause, how to confirm it (exact command to run and paste back), the fix, and whether the existing results can be trusted under their names.

## Limits of the phone version

The original assumes Claude can log in to the cluster and run `salloc`, `sbatch`, `sacct` and the jobs directly, and relies on a companion skill for cluster-specific details (accounts, partitions, GPU names, quotas, monitoring hooks). Here Claude cannot reach any cluster: it plans, does the cost arithmetic, writes and reviews job scripts, and reads output the student runs and pastes back. Cluster-specific details must come from the student's cluster documentation.
