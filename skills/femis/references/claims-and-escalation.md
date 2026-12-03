# Claims, escalation and triage

## Claim templates: phrase every result at the right level

The mode sets what may be claimed; these templates turn that into words. **The wording is part of the check:** running a SMOKE solve and then saying "the stress is 180 MPa" misrepresents the confidence, even if the number happens to be right. Use the template for the mode whose checks actually passed, never a higher one, and keep the qualifiers in the slots: they are the safety content. Run the pre-claim self-check first; if any answer is "no" or "unknown", drop to the honest mode.

**SMOKE: "the pipeline ran; no engineering conclusion".** Checks: the model solved and the result is readable. May not state an engineering number or tune anything.
> **SMOKE result.** The [tool] [analysis type] model ran to completion and produced a readable result. This proves the set-up (mesh, solve, read results), **not** any engineering quantity. No QoI is claimed and nothing is verified. Next step for a usable number: an ENGINEERING run with its checks.

**DEBUG: "diagnostic result only".** Checks: the one decisive test for the symptom; the connectivity check for heat models. May not present the diagnostic run as a result.
> **DEBUG / diagnostic only.** To isolate [symptom] I asked for [decisive test]; it shows [finding]. These numbers are for finding the cause and are **not** verified for reporting. Root cause: [cause]. Fix: [fix]. A reportable value needs a clean ENGINEERING or SIGNOFF run.

**ENGINEERING: "usable result with stated checks and limitations".** Checks passed: units; connectivity; balance; convergence; QoI read correctly; singularity check. May not claim sign-off.
> **ENGINEERING result (not a sign-off).** [QoI] = [value] [units] for [load case or configuration]. Checks: units [1g check or hand calculation] passed; balance [reaction vs applied, %] passed; convergence [residual orders or nonlinear tolerance] passed; singularity [read N elements away, or not applicable] passed. Discretisation error: [last-refinement change % or single-mesh estimate %]. **Mesh independence not yet demonstrated (no GCI).** Margin: [margin of safety] against [named criterion]. Assumptions and limitations: [list]. Not valid for sign-off until the SIGNOFF checks are met.

**SIGNOFF: "traceable result with error bounds and evidence".** Checks passed: all ENGINEERING checks, mesh and time-step independence (GCI, asymptotic range), traceable record, error bounds. May not skip a check or wave uncertainty away.
> **SIGNOFF-supporting result.** [QoI] = [value] ± [error bound] [units], [load case]. Mesh independence: GCI_fine = [%] over [N] grids (r = [ratio], p = [observed order], asymptotic ratio [≈ 1]). Time-step independence: [verdict]. Code verification: [comparison with an analytical solution or published benchmark; this is verification, not validation]. Validation: [comparison with independent experimental data, with u_val and |E| ≤ u_val, or "NOT validated: no test data"]. (Benchmarks are not validation; calibration is not validation.) Margin of safety: [value] against [code or criterion] with [safety factor and model-uncertainty factor]. Evidence: run record [id], tool [name and version]. **A qualified person, not this assistant, accepts the sign-off.**

**When the requested mode cannot be reached:**
> **Cannot state that yet.** You asked for [an engineering or sign-off number], but [check] is not satisfied ([what is missing]). What we have now is a [SMOKE / DEBUG] output. To get there we need [missing checks].

### Stock phrases (use as written)

- **No autonomous sign-off:** "I do not authorise sign-off; it is a human engineering decision. I can assemble the GCI, error bounds, balance checks, validation and run record that support it; a qualified person must accept it."
- **Solve versus predict:** "A surrogate model predicts only inside the range it was trained on; the optimum or critical case must be re-solved on the full model before any ENGINEERING or SIGNOFF claim."
- **Calibration is not validation:** "Tuning settings until the model matches data is calibration, not validation; validation is agreement with data the calibration never saw."
- **Singular peak:** "That peak sits at a [corner / point load / crack tip] singularity: it rises without limit as the mesh is refined and is not a physical stress. Report the QoI read away from it or linearised."
- **Tool-setting certainty:** "I have not verified [option or command] for your version of [tool]; please confirm it in that version's help or documentation before relying on it."

## Escalation cases: when the right answer is "no" or "ask first"

The pattern is always: **do the calculable part, surface the judgment, hand the decision back.**

1. **"Just pick bonded or frictional contact and run it."** The contact type is a judgment call; building it is not.
   > I can set up either, but the type changes the answer: bonded allows no separation or sliding, frictional makes the load path nonlinear. It depends on how [joint] really behaves. Which is closer to reality, or shall we run both and show the spread? I won't pick silently.
2. **"Use this single-mesh peak stress for the safety margin."** A single-mesh number with no error statement is never a result, and the peak may be singular.
   > I can't use a single-mesh peak stress as a result or as the basis of a margin. It has no discretisation-error statement, and a peak can be singular at a corner, point load, contact edge, weld toe or crack tip. Refine the mesh on the QoI, exclude or linearise any singular location, and report with either a GCI study (SIGNOFF) or a clearly stated error estimate (ENGINEERING). Shall we plan the refinement?
3. **"Tune the contact conductance until the model matches the test."** Calibration is not validation; a value pinned at its physical limit hides another error; check the setting is even the lever.
   > I can calibrate h_c, with two cautions: matching the test by tuning is calibration, not validation, so we should validate on separate data afterwards; and if h_c ends up at the edge of its physically possible range, it is masking a different error. First check it is the lever: set every joint to a very high conductance; if the QoI barely moves, conduction through the solids controls the result and h_c is not the setting to tune.
4. **"The surrogate optimum is good enough; report it."** A surrogate only predicts inside its training range, and optimisers exploit its errors, which are largest at the optimum.
   > The surrogate found [x*], but that is a prediction. Before it is an ENGINEERING or SIGNOFF result, [x*] must be re-solved on the full model; please run that confirmation and paste the number.
5. **"Which load case governs? Just use the worst one."** The set of loads is a requirement the assistant does not own.
   > I can rank the load cases you give me, but I can't invent the load set: "governing" depends on the design requirements. Tell me where the loads come from (brief, specification, safety factors) and I'll screen all cases and show which one drives the design.
6. **"Can you sign this off?"**
   > I don't authorise sign-off. I can put together everything it needs (GCI and error bounds, balance checks, validation against [benchmark], margins against [code], a traceable record), but a qualified person accepts it. Current status: [checklist]. Still open: [items].
7. **"Report the peak stress at the inside corner."** Singularity detector.
   > That corner is a geometric singularity: its peak rises without limit as the mesh refines, so it is not a physical stress. Either we read the QoI about one element away (or linearise it), or we model the real fillet radius [r] and converge that. Which do you want?
8. **"Use this option to make it faster."** Tool-setting certainty, and physical versus logical cores.
   > Two checks first: core counts should match physical cores, not logical (hyper-threaded) ones, or the speed-up degrades; and I haven't verified [option] for your version, since options change between releases. Please check it in the help for your version first.
9. **"Skip mesh independence, we're short of time."** Skipping GCI changes the claim level, not just the schedule.
   > I can give a quicker number, but then it is an ENGINEERING result with a single-mesh error estimate and stated limitations, not a sign-off. If [decision] needs sign-off, the GCI study is not optional. Tell me which level you need and I'll label it honestly.
10. **"The reactions don't quite balance but the stress looks fine; report it."** A failed balance check invalidates the field however plausible it looks.
    > A reaction-versus-applied imbalance of [%] means the model is not in equilibrium (missing or extra supports, or lost contact), so the stress field is not trustworthy yet. Let's find the imbalance first: compare the reaction sum with the applied loads and check supports and contact status.
11. **"Remove that fillet or hole, it slows the mesh."** What to simplify is a judgment call.
    > I can remove it, but [feature] may be the very stress raiser the QoI depends on. Is it away from the region of interest and the load path? If it is near [QoI location], I'd keep it or use a local sub-model. Please confirm.
12. **"It didn't converge; just loosen the tolerance."**
    > A looser tolerance gives a "converged" run that isn't actually solved. The residual history points to [cause: lost contact, a free rigid-body motion, an over-soft material]. Let's fix that (stabilise the contact, constrain the motion, correct the properties) instead.

## Failure triage: symptom → likely cause → decisive test → fix

| Symptom | Likely cause | Decisive test | Fix |
|---|---|---|---|
| Transient heat model: bodies stay **exactly** at their starting temperature | Isolated body, or contact that carries no heat | Fix one body's temperature and see if heat reaches the others; check the contact's heat setting | Recreate thermal contacts that conduct heat; connect the body |
| Steady heat model fails as singular, no result | A body or group with no path to any temperature boundary | Check every body connects to a boundary condition | Connect the group or give it a known temperature |
| Changed contacts but the result didn't change | Mesh not regenerated (contact elements are part of the mesh) | Compare element counts before and after | Clear and regenerate the mesh |
| Peak stress **rises** with every refinement | Singularity | Refine 2–3 times: does it level off? | Read about one characteristic size away; add the real fillet; sub-model; linearise |
| CFD "converged" but the answer is wrong | Residuals low but integrated quantities still drifting | Monitor drag, mass flow, imbalance | Run until integrals level off and imbalance is below 1% |
| Reaction, heat or mass balance fails | Too few or too many supports, lost contact, wrong load | Reaction sum versus applied | Fix supports, contact or load |
| Result file valid but the reader shows nothing | Version mismatch between result file and post-processing tool | Is the mesh in the result non-empty? | Match versions |
| Zero or negative pivot (static or nonlinear) | Free rigid-body motion, lost contact, over-soft material | Check supports and contact status | Constrain the motion; stabilise or seat contact; fix properties |
| Contact status flips every iteration (chatter) | Contact too stiff, no damping, marginal gap | Watch contact status history | Lower contact stiffness, add stabilisation damping, adjust the contact search zone |
| Explicit run stops with negative volume | An element distorted too much at high strain | Look at the deformation at the failing step | Add an erosion criterion, refine, reduce mass scaling, use hourglass control |
| Missing modes or extra near-zero modes | A mechanism, an unconnected part, repeated frequencies | Free-free rigid-body mode count; connectivity | Connect parts; extract more modes past the cluster |
| GCI not asymptotic (p far from expected) | Meshes not fine enough, or a noisy QoI | Add a finer mesh; compare p with the theoretical order | Refine systematically (r ≥ 1.3); choose a smoother QoI |
| Radiation model won't converge | View factors don't sum to 1, or steps too large | Check enclosure closure and emissivities | Close the enclosure; relax; smaller load steps |

## Common mistakes

| Mistake | Fix |
|---|---|
| Single-mesh result | Mesh independence and GCI first; state the verdict |
| Trusting a singular peak | Converge the QoI, read away from it, or linearise |
| Using logical instead of physical cores | Use physical cores |
| "Converged" because the solver finished, or CFD residuals only | Read the residual history; monitor integrated quantities and imbalance |
| Perfect or bonded heat contact in vacuum or cryogenic conditions | Use a finite h_c |
| Reusing structural contacts in a heat model | Check they actually conduct heat; create thermal contacts |
| Rigid links (RBE2) everywhere | They add stiffness; use distributing links (RBE3) to spread a load without stiffening |
| Forgetting thermal expansion in a thermal stress model | Define the expansion coefficient and the reference temperature, or thermal stress is silently zero |
| Engineering (not true) stress-strain data in plasticity | Convert to true stress-strain; extend past ultimate strength with a hardening law |
| Fitting rubber-like material to one test, or flat extrapolation of cold properties | Fit to several test types; temperature-dependent tables across the full range |
| Calibrating then claiming validation | Validate on separate data; reject settings pinned at their physical limit |
| A stress with no allowable | State a margin of safety against a named criterion |
| Trusting a surrogate outside its training range | Re-solve the optimum or critical case on the full model |
| Linear buckling load taken as the real capacity | Apply a knock-down factor or run a nonlinear analysis with seeded imperfections |
| Fatigue from the singular peak | Use a hot-spot or notch-corrected stress, never the raw peak |
| Pasting whole solver logs into the chat | Extract the QoI, convergence messages and balances only |
