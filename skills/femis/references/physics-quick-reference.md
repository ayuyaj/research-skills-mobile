# Physics quick reference

Condensed practice rules by topic. Starting points only: confirm by convergence and by the student's own tool documentation.

## Element choice

- **Order:** quadratic elements (with mid-side nodes) for stress and curved shapes, especially tetrahedra. Avoid linear tetrahedra (TET4) for stress: they are constant-strain, too stiff and converge slowly; use them only as filler far from the QoI. Linear elements suit explicit and large-deformation runs.
- **Through the thickness in bending:** modern quadratic solids handle mild bending with about one element through the thickness as a start; linear elements need several (at least 4); accuracy-critical bending wants at least 2 quadratic.
- **Shell, solid or beam:** shells if thickness/length is about 1/10–1/20 or less; solids for 3D or through-thickness stress; beams for slender members. Shell and beam **offsets** create real moments: set the mid-surface offset explicitly and check the thickness appears in the right place. Shells can under-predict local stress; they are not automatically conservative.
- **2D idealisations:** plane stress (thin, free out of plane), plane strain (long, constrained out of plane) or axisymmetric (rotationally symmetric). The wrong one gives large stiffness errors.
- **Locking and hourglassing:**
  - Shear locking: fully integrated linear quads or hexes in bending are too stiff (about 34% in the standard bending test). Fix with reduced integration, incompatible modes or quadratic elements.
  - Volumetric locking: fully integrated elements with nearly incompressible materials (rubber, plastic flow) are too stiff. Fix with B-bar, selective reduced integration, mixed u-P or enhanced strain.
  - Hourglassing: reduced-integration linear elements without control are too soft (about 32%) and show zigzag "hourglass" shapes. Turn on hourglass control, keep hourglass energy below about 5–10% of internal energy, refine or use quadratic.
- Defaults: quadratic, fully integrated; reduced integration with hourglass control for large or explicit models; mixed formulations for incompressible materials.

## Mesh quality

Check the **worst** elements, not the average, and where they are. A negative Jacobian (an inside-out element) is fatal. A few bad elements far from the QoI rarely matter; bad elements in the QoI region always matter.

| Metric | Ideal | Acceptable | Reject (structural) |
|---|---|---|---|
| Jacobian ratio | 1 | 1–10 for 90% or more of elements | above about 30–40; any negative is fatal |
| Skewness (0–1 scale) | 0 | up to 0.5 excellent, up to 0.75 fine | above about 0.9 (CFD: reject above 0.95) |
| Orthogonal quality | 1 | above 0.2; above 0.7 good | below about 0.1–0.15 |
| Aspect ratio | 1 | below 5 ideal; up to about 20 in low-gradient regions | above about 20–30 in stress regions (tets about 16) |
| Max corner angle | 90° quad / 60° tri | below about 155° | near 180° |

Some tools report skewness on a different (unnormalised) scale; check which scale before comparing. High aspect ratio is fine only when the long side lies along low gradients (boundary layers, thin walls). Growth rate between neighbouring elements at most about 1.2–1.5; never place a size transition in a high-gradient region. CFD is much stricter on orthogonality, skewness and growth rate than structural work. Mid-side nodes placed badly on curved edges ruin the Jacobian even if corners look fine.

Starting sizes: at least about 12 elements around a hole or fillet; at least 5 quadratic elements through a wall where stress is linearised.

## Singularities versus stress concentrations

- **Concentration:** a real, finite stress raiser (hole, fillet, change of section). Refining makes the stress converge to a finite value. Converge it and report it.
- **Singularity:** the stress goes to infinity as elements shrink, so it never converges. Caused by sharp inside (re-entrant) corners, point loads or point supports, and idealised support corners (a node forced to be both free and fixed). Even a textbook cantilever has them at the clamped corners.
- **Diagnostic:** if the peak keeps rising with every refinement, it is a singularity, not a result.
- **What to do:** (1) ignore it by St Venant's principle (local disturbances stay local): read stress 1–2 elements away; displacements, reactions and stress integrals stay correct; (2) model the real fillet radius and converge that; (3) replace point loads and supports with loads spread over realistic patches; (4) stress linearisation.
- **Stress linearisation** (pressure vessels, welds): along a line through the thickness, normal to both surfaces, split stress into membrane (constant average), bending (linear part) and peak (the rest, where notch and singular peaks live, excluded from membrane and bending limits). Code allowables apply to the categorised stresses; comparing raw von Mises stress with the allowable is a top reason analyses are rejected. Use at least about 9 nodes along the line without interpolation (about 4–5 with interpolation); too few overstate membrane and bending stress.

## Joints and contact

- Types: bonded (no motion, linear); no-separation, frictionless or frictional (nonlinear). **The choice is the student's.**
- Rigid links (RBE2) add stiffness and over-stiffen; distributing links (RBE3) spread a load without adding stiffness, usually preferred for load spreading.
- Bolts: preload and torque formulas in the calculators reference; VDI 2230 is the standard method; differences in thermal expansion change preload when temperatures change.
- Welds: use hot-spot (structural) stress for fatigue, never the raw peak at the weld toe.
- Thermal contact: finite conductance, never perfect contact in vacuum or at very low temperature.

## Solver and convergence

- Use physical, not logical, cores. Small models stop speeding up beyond about 4–8 cores.
- Direct solvers for badly conditioned, nonlinear or vibration problems; iterative solvers for large, well-conditioned 3D solids. Do not loosen a tolerance to force convergence: fix the model.
- Nonlinear runs: read the residual history, never just the exit message. Newton-Raphson with line search; arc-length (Riks) for snap-through; automatic time stepping with bisection; converge both force and displacement. Zero or negative pivots mean something is singular (missing supports, lost contact, wrong properties).
- Time integration: implicit (Newmark, HHT-α) for most dynamics; explicit for impact (time step limit, mass scaling below about 5%, hourglass energy below 5–10%); backward Euler for heat.
- Iterative error must be much smaller than the discretisation error before a mesh study means anything.

## Failure types

- **Fracture:** linear elastic (K, G = K²/E′) versus elastic-plastic (J where K fails); read J from the domain integral and check it is the same on several contours; crack growth laws (Paris and others).
- **Fatigue:** stress-life with mean-stress correction (Goodman, Gerber, SWT); strain-life (Coffin-Manson, Neuber or Glinka notch rules); rainflow plus Miner; multiaxial critical-plane; vibration fatigue from a random-vibration spectrum (Dirlik). Never use a singular peak.
- **Composites:** first-ply versus progressive damage versus last-ply failure; delamination; sandwich face wrinkling; hot-wet and cold-dry knock-downs.
- **Plasticity:** shakedown versus ratcheting; limit load; code categorisation limits.
- **Buckling:** linear buckling gives an upper bound; real capacity needs imperfections and knock-down factors (NASA SP-8007) or a nonlinear analysis; a symmetric half-model misses antisymmetric buckling modes.
- **Impact and crash:** contact definitions for explicit, erosion with energy bookkeeping, hourglass control, mass scaling; the energy check plays the role of GCI.

## Vibration and acoustics

- Modal: extract to 80–90% cumulative effective mass per direction, covering about 1.5–2 × the highest excitation frequency. Free-free models should show the correct number of near-zero rigid-body modes. Prestress changes frequencies (tension raises them).
- Random vibration: Q = 1/(2ζ), Miles' equation, design to 3σ. Shock: response spectrum with Q = 10. Base excitation: large-mass method (about 1e6 × structure mass) or enforced motion.
- Acoustics: at least 6 elements per wavelength at the top frequency, a floor not a guarantee (error grows with frequency and domain size). Interior cavities with FEM, exterior radiation with BEM or absorbing layers.
- Rotating machines: Campbell diagram with gyroscopic effects; critical speeds differ from the stationary modes.

## Heat

- Steady versus transient; Bi < 0.1 means lumped. Transient step limited by accuracy (Fourier number) and by the mesh: on a coarse mesh a very small step can oscillate with some schemes, so refine the mesh rather than shrinking the step. Backward Euler as default.
- Radiation is strongly nonlinear (T⁴): use absolute temperatures; solar absorptivity differs from infrared emissivity; enclosure view factors must sum to 1.
- Phase change or steep heat capacity: enthalpy method and a full nonlinear formulation.
- **Energy balance closes within 1%.**
- Spacecraft and vacuum: multilayer insulation effective emittance about 0.01–0.05 is the main uncertainty; ±10–20 K margins; correlation against thermal vacuum tests.
- Coupling to stress needs the reference temperature and expansion coefficient; the transient temperature gradient drives distortion, so validate against individual sensors, not region averages.

## Fluid flow (CFD)

- Turbulence models: k-ω SST as a general default; k-ε for free shear flows; transition models when laminar-turbulent transition matters; LES, DES or similar only when RANS is inadequate (much more costly).
- Near walls: y+ rules and first-cell estimate in the calculators reference; at least 10–15 inflation layers.
- Second-order upwind schemes; for transient runs a Courant (CFL) number target.
- Convergence: scaled residuals about 1e-3 to 1e-6, **but also monitor integrated quantities** (drag, lift, mass flow, pressure drop) and imbalances below about 1%. Residuals alone can mislead.
- Coupling: conjugate heat transfer; fluid-structure interaction one-way or two-way (watch for added-mass instability).

## Electromagnetics

- Choose by frequency: statics; low-frequency eddy currents (skin depth, at least 2 elements within it); high-frequency full-wave with edge (Nédélec) elements, since node-based elements give fake modes. FEM for closed or mixed-material regions, method of moments or BEM for open radiation, FDTD for broadband.
- Couplings: electromagnetic heating, magnetic forces on structures.

## Optimisation, surrogates and reduced models

- Topology optimisation (SIMP with penalty 3; the filter radius sets minimum member size) gives a **concept**: interpret it, redraw the geometry, and re-solve and verify that geometry.
- Design of experiments → surrogate → optimise → **re-solve the optimum on the full model**.
- Calibration (inverse identification): fit the QoI, not an aggregate; reject settings that land at the edge of their physical range.
- Surrogates (Kriging, polynomial chaos, POD, neural networks) predict only inside their training range.
- Reduced models (Craig-Bampton, Guyan, modal truncation) for large or repeated assemblies.

## Verification, validation and uncertainty

- **Verification** = solving the equations right (a maths question, checked against exact or known solutions and convergence theory). **Validation** = solving the right equations (a physics question, checked against experiments). Verify first: otherwise numerical and model errors are mixed up.
- **Calibration is not validation:** tuning to a data set and then reporting agreement with that same data set is circular. Keep calibration, validation and prediction separate.
- **Prediction** outside the validated conditions needs an explicit statement of how far it extrapolates.
- **Uncertainty quantification:** results carry error bars, not just point values. Separate aleatory (natural randomness) from epistemic (lack of knowledge) uncertainty; find the important inputs by sensitivity analysis before propagating (Monte Carlo and others).
- Code verification uses an order-of-accuracy test under refinement (manufactured solutions or benchmarks), not one benchmark match, which can pass by luck.
- Validate the specific QoI that will be reported, at the right level of the system.
- Scale the effort to the consequence of being wrong (ASME V&V 40). Credibility scales such as NASA-STD-7009 (the weakest factor governs) or Sandia PCMM score evidence factor by factor.
- Use the governing standard's margins and safety factors; do not invent them.
- Keep provenance: tool version, mesh data, material sources, support and load assumptions (NAFEMS guidance).

Top V&V mistakes: single-mesh trust; calibrate then claim validation; trusting a singular peak; no error bounds; one benchmark instead of an order test; validating the wrong quantity; skipping verification; silent extrapolation; loose iterative convergence under a mesh study; mixing up uncertainty types; effort not scaled to risk; no provenance.
