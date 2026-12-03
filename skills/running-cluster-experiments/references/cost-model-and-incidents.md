# Cost model measurements and the incidents behind the rules

Real cases reported by the original authors. Use them to explain why a rule exists; do not present them as the student's own numbers.

## Interactive allocations: queue times

Short interactive requests usually start within seconds to minutes. Measured example: a 1-hour CPU job and a 30-minute GPU job on a busy cluster both began within about 2 minutes, while an 8-hour job on the same cluster waited 13 hours. Asking for less gets you compute faster than not asking at all.

## Three ways budgets die

Each later one survives a calibration careful enough to defeat the earlier ones.

1. **Across scale.** A walltime was set from a careful 7B-parameter model calibration (about 37 s per generation). The same code at 32B cost about 170 s per generation: the job needed 9 h and asked for 8. The arithmetic was right; the model changed underneath it.
2. **Across units: measuring a unit instead of the worst one.** A campaign of 12 cells over 4 datasets was calibrated on one cell: 136 s/generation, trend-corrected, projected 4.6 h, walltime 8 h. That was correct for its dataset (its three cells finished in 4:18, 4:38, 4:55). Another dataset ran at 385 s/generation and was killed at generation 74 of 100, needing about 11 h. It wrote nothing and cost 16 GPU-hours. Inside that slow dataset, one seed finished in 7:01 while another projected 10.7 h: even the dataset was not the right unit of cost.
3. **Across machines: two agreeing anchors prove nothing about a third.** A single-threaded CPU workload measured 179 ms/unit on a laptop and, separately, 179 ms/unit on cluster A. On cluster B it ran at 459 ms/unit, 2.6 times both. Per-core speed differs between clusters, and CPU-only work has no GPU to hide behind.

## Margin against an untrusted anchor

In the same campaign, the walltime looked like about 10 times the projection. Measured against what the tasks actually did, the real headroom was 1.5 times: the slowest task used 68% of its budget. It survived because it was sized generously on principle, not because the projection was good.

## Trend and extrapolation distance

- Per-generation cost rose from 140 s to 204 s during one run; the mean of the first 7 generations underestimated the 100-generation mean by a factor of 1.20.
- Same code, cell and machine, cost per unit at three run lengths: 459 ms at 100 units, 564 ms at 1,000, 678 ms at 10,000. Budgeting the longest run from the shortest run's rate underestimates by 1.48 times; from the middle run's rate, by 1.20 times. When cost depends on accumulated state, a short calibration is biased, and the bias grows with how far you extrapolate.

## Incidents

**A CPU arm holding two H100 GPUs.** Three experimental arms ran in one GPU job. One arm needed no GPU (0.18 s/generation of pure CPU arithmetic) but held two H100s while it ran. The two language-model arms needed about 4.2 h and 4.8 h, so no single walltime fitted all three. Split apart, the CPU arm finished in 10 minutes on a CPU node, and each GPU arm became an independent short job.

**A wait-for-service loop cut loose by its timeout.** A job's server hung during multi-GPU start-up (one process logged its start, the other never arrived). A 10-minute health check ended it, costing 10 minutes instead of the full 8-hour allocation. Staff drained the node an hour later for a hardware fault.

**The poll that matched itself.** A `pgrep -f` loop waited a whole day for a process that had finished within the hour, because the pattern matched the loop's own command line. No CPU use and no output, which is why nobody noticed.

**A flush granularity that stopped being fine.** Results were written "after every row", where a row was one twelfth of a job: correct. A later experiment ran one row per job, so the same code now wrote once, at the very end. The job was killed at about 90% of its last unit and wrote nothing, including 4.8 GPU-hours of a completed arm that existed only in memory.

**Staging paid for itself on an unpredicted flaw.** Stage 1 was run to de-risk one thing, which turned out fine, and exposed an unrelated flaw that would have wasted about 190 GPU-hours across every task in the array.

**A direction read off stage 1, then reversed.** A 12-cell campaign was staged on one cell, which produced a striking number, written up the same night as evidence against the registered hypothesis, labelled "one cell, do not generalise". The full campaign reversed the direction. The staged cell was the only one of twelve that ever reached the outcome being measured: sampling the easiest unit is a sample of the tail, not a small sample of the campaign.

**Status notes that recorded submissions, not outcomes.** An array marked PENDING in a status file had completed three sessions earlier, while later sessions were already analysing its results. A list of known defects was twice wrong about its own contents.
