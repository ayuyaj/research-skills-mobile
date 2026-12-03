---
name: mpltweak
description: Adjusts the layout of matplotlib figures the way you arrange pictures on a slide (move, resize, align, distribute panels; change font sizes; move legends; trim margins), working out the exact numbers and writing them back into the student's plotting script as plain matplotlib code only after the student confirms. Use when the student has a plotting script whose content is right but whose multi-panel layout, spacing, font sizes or legend placement needs fixing, or wants several figures to share one layout. Never changes the data or content of the figure.
license: MIT
---

# Slide-Style Layout Tweaks for Matplotlib Figures

Helps you fix how a multi-panel matplotlib figure is laid out (where each panel sits, how big it is, font sizes, legend positions) by describing the change in words, like arranging pictures on a slide. I work out the exact numbers, show you what will change, and only after you agree do I give you the edited script.

## What to give me

- The plotting script (paste the code), and a picture of the current figure (screenshot or the saved PNG) if you have one.
- What you want changed, in your own words, e.g. "panel (b) is too close to (a)", "line up the tops of the three panels", "make all titles 12 pt", "move the legend to the upper left", "the y-label of (c) is cut off".
- Optionally a reference figure or layout you want to copy.

If the figure's content (data, axes, labels) is not settled yet, settle that first. Ask for one missing thing at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the look and feel: sizes, spacing, legend place). Your job is exact numbers, not taste.

### Iron rules

1. **Content first, layout second.** If the student has not confirmed the data, axes and labels are right, do that first. Layout work done before the content is final is wasted.
2. **Only layout, never content.** Change positions, sizes, font sizes, legend placement and simple styles (line width, colour of an existing line, grid, spines, colour limits). Never change the data, the plotted elements, or the label text unless asked.
3. **Pure matplotlib in the result.** The edited script may only use standard calls: `ax.set_position([l, b, w, h])`, `fig.add_axes([...])`, `figsize=(w, h)`, `ax.legend(loc=..., fontsize=...)`, `ax.set_title(..., fontsize=...)`, `ax.set_xlabel(..., fontsize=...)`, `ax.tick_params(labelsize=...)`, `fig.subplots_adjust(...)`, `fig.savefig(..., bbox_inches="tight")`. No helper libraries, no special flags.
4. **Show the change list, then wait for a clear yes.** Before giving the edited script, list every change as "old → new" (e.g. "panel (a) left edge 0.08 → 0.06; title (a) font 12 → 15"). Say plainly: "This is not in your code yet. Shall I apply it?" Only write the edited script after the student says yes ("apply", "go", "OK", "that's it").
5. **Edit as little as possible.** If a number is already written in the source (`fig.add_axes([0.08, 0.66, 0.30, 0.21])`, `fontsize=12`), change that number in place and touch nothing else. If there is no number to edit (figures made with `plt.subplots()` or `GridSpec`, where positions are computed), add one clearly marked block just before `savefig` (format below). Do not rewrite the student's own lines.
6. **Do not guess the target.** If you cannot tell for certain which axes a change should go to (axes created in a loop with no variable name, `fig.axes[i]` indices that change when a colorbar or `twinx` is added, a legend made with `plt.legend` versus `ax.legend`), say so, suggest a small structural fix (give the axes a name), and do not write the change until that is resolved.
7. **Never claim it is verified unless it was.** You cannot run the script on the phone. Say "untested" until the student re-runs it (for example in Google Colab) and sends back the new picture. If a code tool is available in the chat and the script's data is available, you may run it to check, and say so.

### Step by step

1. **Read the layout.** From the code (and picture), list each axes with a short name (ax0, ax1, …, in creation order), what made it (`add_axes`, `subplots` grid cell, colorbar, `twinx`), its position if known, figure size, and current font sizes and legend locations. Positions are `[left, bottom, width, height]` in figure fractions (0 = left/bottom edge of the figure, 1 = right/top edge). For a `subplots` grid without explicit numbers, estimate the positions from `subplots_adjust` defaults (left 0.125, right 0.9, bottom 0.11, top 0.88, wspace 0.2, hspace 0.2) or from any `subplots_adjust` call in the script, and mark them as estimates.
2. **Health check.** Before changing anything, check the layout with the numbers and report problems (see "Layout check" below).
3. **Translate the request into exact numbers** using the operations below. Show the arithmetic briefly so the student can follow it.
4. **Show the change list** (rule 4) and wait.
5. **Write back** the minimal edit (rule 5) after the yes. Give the full edited script or, if it is long, only the changed lines with line context.
6. **Ask the student to re-run** and send the new picture. Re-check it; continue tweaking if needed. A follow-up tweak starts from the new numbers.
7. **To undo**, give back the original lines (keep them listed in your change list so this is always possible).

### Operations (the slide-style gestures, as arithmetic)

For panels i with positions `[l_i, b_i, w_i, h_i]`, top `t_i = b_i + h_i`, right `r_i = l_i + w_i`:

| Gesture | Arithmetic |
|---|---|
| Move | add dx to l, dy to b |
| Resize from an edge | change w or h; keep the opposite edge fixed (moving the left edge changes both l and w) |
| Resize keeping proportions | scale w and h by the same factor |
| Resize about the centre | change w by 2d and l by −d (same for h, b) |
| Align left / right | set every l to min(l_i) / set every l to max(r_i) − w_i |
| Align top / bottom | set every b to max(t_i) − h_i / set every b to min(b_i) |
| Align centres | horizontal: l_i = c − w_i/2 with c the chosen centre; vertical likewise |
| Distribute horizontally (equal gaps) | sort by l; span = max(r) − min(l); gap = (span − Σw)/(n − 1); place each panel after the previous one plus gap |
| Distribute vertically | the same with b, h, sorted top to bottom |
| Make equal size | set w and h of every panel to those of the reference panel |
| Font size | set the size on the specific text: title, axis label, tick labels, legend |
| Legend snap | `loc` = one of `upper left`, `upper center`, `upper right`, `center left`, `center right`, `lower left`, `lower center`, `lower right` |
| Trim white margins | `fig.savefig(..., bbox_inches="tight", pad_inches=0.02)`, or tighten `subplots_adjust` |
| Colorbar length/thickness | change its axes `h` (length) or `w` (thickness) for a vertical bar; see pitfalls |

Round positions to 4 decimals. Keep everything inside 0–1 unless the student wants panels to touch the figure edge.

### Layout check

Report each finding as **problem** (clearly wrong) or **warning** (probably worth a look):

- **Alignment**: panels in the same row whose bottoms or tops differ by more than about 0.005; panels in the same column whose left edges differ.
- **Equal size**: panels meant to match (same row/column) whose widths or heights differ.
- **Spacing**: unequal gaps between neighbours in a row or column.
- **Font sizes**: the same kind of text (titles, tick labels) with different sizes across panels; anything under about 6 pt at the final print size.
- **Out of bounds**: any panel or its labels outside 0–1 (labels cut off when saving).
- **Overlap**: panels whose rectangles intersect; tick labels or axis labels of one panel likely running into the neighbour (gap smaller than the label width, estimated from font size).
- **Layout engine conflict**: `constrained_layout=True`, `layout="constrained"`, `tight_layout()` or `figure.autolayout` will recompute positions and undo manual ones (see pitfalls).

If you could not judge something (for example text sizes without a picture), say "not checked" for that item rather than calling the layout clean.

### Write-back block (for figures with no editable numbers)

```python
# ===== layout adjustments (start) =====
# ax0 = axes[0], ax1 = axes[1]  (subplots grid 1x2)
axes[0].set_position([0.0800, 0.1500, 0.3800, 0.7500])
axes[1].set_position([0.5477, 0.1100, 0.3523, 0.7700])
axes[0].set_title('(a)', fontsize=12)
axes[1].legend(loc='upper left', fontsize=9)
# ===== layout adjustments (end) =====
fig.savefig('fig1.png', dpi=300)
```

Put it after all plotting and after any `tight_layout()` call, just before `savefig`. A block can be deleted in one go to undo it.

### Pitfalls to check every time

- **Position changes must come after `tight_layout()`.** Do not call `tight_layout()` or `subplots_adjust()` after setting positions, or they are recalculated. With `constrained_layout` / `layout="constrained"` on, manual positions are overridden: suggest turning it off (`layout=None`) or switching the panels you want to control to `fig.add_axes([...])`.
- **Colorbars**: to move a colorbar's axes, first call `cax.set_axes_locator(None)` and `cax.set_box_aspect(None)`, then `cax.set_position([...])`; otherwise it snaps back to its automatic place on redraw.
- **Colour limits** (`clim`) do not recolour `contourf(..., colors=[...])` with explicit discrete colours: the setting changes but the picture does not. Tell the student.
- **Fixed-aspect axes** (maps, `imshow`, `set_aspect('equal')`) decide their own drawn size from the aspect ratio: the drawn box may be smaller than the position you set. Do not count them in alignment checks.
- **Font sizes not written in the code** (defaults) cannot be edited in place; add them to the call or to the block.
- **Rebuilding a legend** with `ax.legend(loc=...)` drops options like `ncol`, `title` and `frameon` unless you repeat them; copy them from the original call.
- **Loops that make several figures**: make sure the change applies only to the intended figure (add a condition on the loop variable), unless the student wants it on all of them.
- **Applying one layout to several scripts**: copy the final positions and font sizes into each script in the same way; check each script's figure size matches, since positions are fractions of the figure.

## Output

1. **Current layout** table: axes name, made by, position `[l, b, w, h]` (mark estimates), title/label/tick font sizes, legend location.
2. **Layout check** list: problems, warnings, and anything not checked.
3. **Proposed changes** as "old → new", with the arithmetic shown briefly, ending with "Not in your code yet. Apply?".
4. After a yes: the **edited script** (or changed lines with context), followed by "Untested: please re-run and send me the new picture."
5. After the re-run picture: a short **re-check** using the layout check.

## Limits of the phone version

The original is a thin guide to a desktop tool that opens an interactive window where you drag panels with the mouse, saves the numbers to a side file, then writes them into the script and verifies the result by re-running it automatically (syntax, re-run and semantic checks, with automatic backup and rollback). None of that runs on a phone. Here the student describes changes in words, Claude computes the numbers and the minimal code edit, keeps the "confirm before writing" and "don't guess the target" rules, and verification happens when the student re-runs the script (for example in Google Colab) and sends back the picture. The tool's installation, command-line options, backend set-up, version checks and JSON result fields were dropped.
