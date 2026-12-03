# Stage 6: Smoke tests

Three gated tiers. Each is cheap, and each catches a kind of failure the next one cannot. Do not move to stage 7 until all three pass. Claude writes the test code; the student runs it (Colab is fine) and pastes the printed output. Results are judged only from that pasted output.

If any tier fails, switch to evidence-first debugging (probe → hypothesis → smoke → control → claim). Do **not** guess a cause or restart with a quick fix.

## Tier 1: Forward pass (~30 seconds)

One batch through the model, in training and evaluation mode.

```python
model = build_model_from_config("configs/repro-default.yaml")
batch = next(iter(build_dataloader(...)))

# Training mode
model.train()
out_train = model(batch)
loss_train = compute_loss(out_train, batch.label)
print(f"train loss: {loss_train.item()}")
assert torch.isfinite(loss_train), "train loss is NaN/Inf"

loss_train.backward()
total_grad = sum(p.grad.norm() for p in model.parameters() if p.grad is not None)
print(f"total grad norm: {total_grad}")
assert total_grad > 0, "no gradient flowed"

# Evaluation mode
model.eval()
with torch.no_grad():
    out_eval = model(batch)
print(f"eval output shape: {out_eval.shape}")
```

**Pass criteria**
- The training-mode loss is finite (not NaN or infinity).
- The gradient norm is above 0 (gradients flow through the network).
- The evaluation output is finite and has the expected shape.
- The initial loss is within 2× of what it should be. For example, cross-entropy over 1000 classes should start near ln(1000) ≈ 6.9. Work this out for the student's number of classes and show the working.

A wildly wrong initial loss (0.001 or 1000) points to a bug in the loss or the labels.

## Tier 2: One optimizer step (~1 minute)

Forward → backward → optimizer step → forward again. The loss on the same batch should go down.

```python
optimizer = build_optimizer(model.parameters(), config)
scheduler = build_scheduler(optimizer, config)

batch = next(iter(dataloader))

loss_before = compute_loss(model(batch), batch.label)
optimizer.zero_grad()
loss_before.backward()
optimizer.step()
scheduler.step()

loss_after = compute_loss(model(batch), batch.label)
print(f"loss: {loss_before.item()} -> {loss_after.item()}")
assert loss_after.item() < loss_before.item(), "loss did not decrease after one step"
```

**Pass criteria**
- The loss strictly decreased (allow a tiny tolerance for fp16 noise).
- No parameter became NaN or infinity.
- The optimizer has state for every parameter that received a gradient.

If the loss does not decrease, common causes:
- learning rate too low (the change is below numerical precision),
- gradients clipped to 0,
- wrong loss reduction (sum vs mean),
- model left in eval mode, or batch-norm frozen when it should not be.

## Tier 3: 20 iterations (~5 minutes)

Real training, but tiny. Watch the trend.

```python
losses = []
for step in range(20):
    batch = next(iter(dataloader))
    loss = compute_loss(model(batch), batch.label)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    scheduler.step()
    losses.append(loss.item())
    print(f"step {step}: loss = {loss.item():.4f}")

# 5-step rolling average should trend down
rolling = [sum(losses[i:i+5]) / 5 for i in range(len(losses) - 4)]
trend_down = all(rolling[i+1] <= rolling[i] * 1.05 for i in range(len(rolling) - 1))
assert trend_down, f"loss did not trend down over 20 iters: {rolling}"
```

**Pass criteria**
- The 5-step rolling average decreases (5% bumps allowed for noise).
- No NaN or infinity at any step.
- The final loss is below the initial loss by at least one decimal place.

If tier 3 fails after tiers 1–2 pass, common causes:
- learning rate too high (early spike, then NaN),
- batch size wrong (very jittery loss),
- data shuffling broken (the same batches over and over),
- batch-norm running statistics broken (evaluation suddenly differs from training).

## On failure

Do **not** restart with a different config "to see if it works"; that hides the bug. Write down the failure precisely, for example:

> "Tier 2 failing: loss does not decrease after one optimizer step. Before: 6.92. After: 6.92 (identical to 4 decimal places)."

Then probe before guessing: did `optimizer.step()` actually change any parameter? Is the learning rate non-zero at step 0?

## Output

`smoke_status.md`, filled only from pasted output:

```markdown
# Smoke status

- Tier 1 (forward): PASS: train loss 6.92 ≈ ln(1000), grad norm 142.3, eval output shape [64, 1000]
- Tier 2 (single step): PASS: loss 6.92 → 6.89
- Tier 3 (20 iterations): PASS: rolling average 6.91 → 6.34
```

Suggest the student saves the raw output of each tier as a log file next to it.

## Success criteria

All three tiers pass. Stage 7 runs only after this gate.
