# A reading guide to gravitational collapse

[Repository index](README.md) · [中文导读](RELATIVITY.zh-CN.md) · [Research profile](https://github.com/studynumber)

## What can the initial slice tell us?

In spherical symmetry the ratio $2m/r$ compares the Hawking mass inside a sphere to its area radius. A sphere can start far from the trapping threshold and reach it later. What has to travel inward for that to happen? Can two initial geometries agree everywhere and still lead to different outcomes? And if the curvature diverges at the center, which distant observers can see signals sent just before the divergence?

The papers approach these questions from three directions. Explicit examples test which initial measurements are informative. Inequalities turn finer measurements into criteria for trapping. A separate pair of computer-assisted arguments studies light rays and perturbations near a discretely self-similar solution.

**How to use this guide.** The order below follows the questions. The file numbers stay fixed so that a paper is easy to find. The arXiv paper is a preprint. The other papers are research manuscripts for independent review. Some were developed or written with AI assistance. Their attributions and precise assumptions appear in the individual texts.

| If you want to understand… | Suggested order |
| --- | --- |
| Why small initial compactness can coexist with collapse | [Preprint](#a-starting-example) → [GR-08](GR-08-compactness.pdf) → [GR-04](GR-04-fixed-density.pdf) → [GR-03](GR-03-identical-geometry.pdf) |
| Which measurements can predict trapping | [GR-08](GR-08-compactness.pdf) → [GR-09](GR-09-two-streams.pdf) → [GR-10](GR-10-variance.pdf) → [GR-13](GR-13-dual-inequality.pdf) → [GR-12](GR-12-moments.pdf) → [GR-11](GR-11-center.pdf) |
| Why large total mass need not force collapse | [GR-07](GR-07-large-mass.pdf) → [GR-06](GR-06-infinite-adm.pdf) |
| How to distinguish curvature blow-up, visibility and instability | [Preprint](#a-starting-example) → [GR-05](GR-05-curvature-blowup.pdf) → [GR-01](GR-01-smooth-collapse.pdf) → [GR-02](GR-02-trapped-spheres.pdf) |

For a short first visit, read the [preprint's main statements](https://arxiv.org/pdf/2611.14315v3#page=3), then the four pages of [GR-08](GR-08-compactness.pdf). The region of spacetime controlled by the second paper explains why the two conclusions can hold together.

## A starting example

### [A Construction of Cauchy Data for Trapped Surface Formation in the Massive Einstein–Klein–Gordon System](https://arxiv.org/abs/2611.14315)

Xueyi Yu · [arXiv:2611.14315v3](https://arxiv.org/pdf/2611.14315v3) · Preprint

**Question.** Does a uniform upper bound on initial compactness prevent trapped surfaces from forming later?

Fix the field mass $\mu>0$ and the area radius $r_0>0$ of the initial ball. For any $0<\delta<1/2$, the construction gives smooth, spherically symmetric, asymptotically flat data with

$$
\sup_{\Sigma}\frac{2m}{r}<\delta .
$$

The initial slice contains no closed weakly outer trapped surface. A strictly trapped sphere forms in the future domain of dependence of the contracting Friedmann–Lemaître–Robertson–Walker (FLRW) ball. The exterior initially agrees with Schwarzschild sufficiently far out. With sufficiently negative initial spatial curvature, the spacetime scalar curvature along the central comoving geodesic tends to negative infinity in finite proper time.

**Read first.** Theorems 1.1 and 1.2 separate the trapping argument from the curvature conclusion. Corollary 1.3 gives the small-compactness statement. Figure 1 shows why the exterior evolution is unnecessary for this particular conclusion. Return to Proposition 4.5 for the effect of changing the initial slice.

## What the geometry leaves undetermined

### [GR-04 · Gravitational collapse at fixed initial density](GR-04-fixed-density.pdf)

**Question.** If the density profile is fixed, can a change in the initial velocity profile influence trapping in a specified region?

The paper develops a test based on two integrals of a signed characteristic derivative. It uses a linear calculation to identify a contracted scale, then estimates the nonlinear geometry through a strict crossing. The examples have very fine structure. Small initial inward speeds are compatible with fast energy transport later.

**Read first.** Start with Theorem 1 in §1. Work through the two integrals in §§2–3 and use §4 to see how a signed mean and a variance enter the same comparison.

### [GR-03 · Trapping and completeness with identical initial geometry](GR-03-identical-geometry.pdf)

**Question.** How much freedom remains after fixing both fundamental forms, the energy density and the energy current pointwise?

The construction compares scalar data with precisely these quantities in common. One development contains a strictly future trapped sphere. The other is future causally geodesically complete. The scalar data differ, so the comparison respects Cauchy uniqueness. The examples allow arbitrarily small initial compactness at fixed $\mu L=30$.

**Read first.** Compare data sets I and III in Theorem U. Then read Theorem T to identify where the completeness argument is used. Follow the mass levels to distinguish small initial speeds from long-term control of transport.

### [GR-05 · Local stability of curvature blow-up for glued Einstein–Klein–Gordon collapse data](GR-05-curvature-blowup.pdf)

**Question.** When perturbations break spherical symmetry, can curvature blow-up itself persist?

The argument assumes a nonvanishing scalar momentum and a strict causal margin in the contracting interior. It rescales a late homogeneous slice to a fixed region, estimates the additional source terms from a quadratic potential, and applies a local singularity-stability argument. The causal margin determines where the comparison is valid.

**Read first.** Check the hypotheses of Theorem 1.1 and compare Corollaries 1.2 and 1.3. Section 2 explains the homogeneous asymptotics needed before introducing the perturbation.

## Large data and future completeness

### [GR-07 · Future-complete Einstein–Klein–Gordon spacetimes with large mass and radial variation](GR-07-large-mass.pdf)

**Question.** Can finite ADM mass and radial variation both exceed prescribed bounds while all future causal geodesics remain complete?

This short construction places widely separated shells on an expanding slice. Their variations add linearly while their contributions to a squared Sobolev norm add quadratically. The proof also has to account for geodesics staying outside the hyperboloidal future.

**Read first.** Theorem 1 states the target. Compare the shell estimates in §2 with the stability hypotheses in §3, then follow the geodesics to the end of the paper.

### [GR-06 · Infinite ADM energy and radial variation in the spherical Einstein–Klein–Gordon system](GR-06-infinite-adm.pdf)

**Question.** Can the large finite quantities of GR-07 actually diverge on a single initial slice?

The manuscript constructs a weakly asymptotically Euclidean end on which the ADM surface integrals diverge to positive infinity. The proper matter energy and two radial variations diverge as well. It establishes future causal geodesic completeness and local decay for the constructed data. Compact truncations give a separate sequence with finite ADM masses. The choice of asymptotic class matters.

**Read first.** Read the first section for the three statements about divergence, truncation and local focusing. Sections 2–3 explain why an auxiliary expanding slice still supports a small weighted energy estimate.

## Criteria for trapping

### [GR-08 · An initial compactness threshold for trapping outside the first light cone from the centre](GR-08-compactness.pdf)

**Question.** How much trapping can one rule out using the initial geometry of an annulus alone?

For an ordinary polar slice, the bound $(1-1/\sqrt{2})/2$ on initial compactness yields $2m/r\leq 1/2$ in the annulus's direct future domain of dependence. This restriction on the region is essential. Reflected signals from the center may enter at later times.

**Read first.** Identify the domain in §1, follow the ingoing comparison in §2, and compare the equality case in §4 with the preprint's interior construction.

### [GR-09 · A sharp two-stream comparison for trapping in massive scalar collapse](GR-09-two-streams.pdf)

**Question.** How much incoming energy suffices when energy also moves outwards?

The paper compares the geometry on an annulus with a system of ordinary differential equations. Initial mass, cumulative incoming energy and slice tilt provide the inputs. The comparison gives one-sided criteria and relates a critical compactness to the ratio of the outer and inner radii.

**Read first.** Read Theorems 1 and 2 together. Check the exact equations in §2 before returning to the threshold curve. Keep track of the terms bounded in passing from the field equations to the comparison system.

### [GR-10 · A variance law for arbitrary weak spherical scalar data](GR-10-variance.pdf)

**Question.** Which feature of a weak incoming field survives averaging over many different scales?

The paper integrates the variance of a signed derivative of $r\phi$ over nested intervals with logarithmic weight. While the central lapse stays above a fixed positive lower bound, this quantity controls its square. Under the paper's normalization, early strict trapping for weak data requires a maximum accumulated variance of at least $1/8-o(1)$. The sufficient test also uses incoming energy.

**Read first.** Theorem 1 gives the variance law. Theorem 2 adds the energy condition. The estimate in §5 explains the uniformity in the number of active scales.

### [GR-13 · A dual inequality for trapping from general spherical initial data](GR-13-dual-inequality.pdf)

**Question.** Can trapping be forced by comparing the energy that must arrive on a ray with the most energy it can carry while its expansion remains nonnegative?

The paper turns that comparison into a sufficient inequality on the initial data. The choice of test functions lets coherent transport and fluctuations enter the same calculation.

**Read first.** Start with the test in Theorem 1 and the capacity bound of Proposition 4. Then read §4 for the additional restriction supplied by the angular equation.

### [GR-12 · A finite moment test for spherical massive scalar data](GR-12-moments.pdf)

**Question.** What finite measurements preserve the sign of a trapping criterion on an annulus?

A regularized functional remains defined even for inputs whose development breaks down. With fixed macroscopic bounds and a prescribed nonzero margin, a signed moment and a quadratic moment on finitely many cells suffice to recover the sign. The examples also show why a finite list of such readings need not determine the global outcome.

**Read first.** Theorem 1 specifies exactly what the sign predicts. Sections 3–5 explain the regularization, the uniform estimates and the approximation by cell moments.

### [GR-11 · A trapping test through the center for massive scalar fields](GR-11-center.pdf)

**Question.** Can a finite test still detect a strictly trapped sphere after the field has crossed a regular center?

The paper reconstructs an earlier region, then compares the expansion on an incoming ray with an integral obtained by another substitution. For every strict formation event in a smooth development, some finite test succeeds. The argument supplies no uniform bound on the time to formation or the cost of the search.

**Read first.** Read Theorem 1 and the forecast inequality in §4. Return to §§2–3 to see which parts of the initial profiles the test uses.

## Visibility and instability in the massless system

These two papers use a massless real scalar field. They take the [Reiterer–Trubowitz solution](https://arxiv.org/abs/1203.3766) as the starting point for a discretely self-similar interior. Read the geometric implications and the finite numerical checks separately.

### [GR-01 · A naked singularity from smooth Cauchy data in spherical Einstein–scalar collapse](GR-01-smooth-collapse.pdf)

**Question.** Can a local self-similar core be completed to smooth, complete, asymptotically flat Cauchy data so that light from arbitrarily late central events reaches a common future null infinity?

The manuscript reduces exterior continuation to inequalities on a spacelike section. It combines a computer-assisted enclosure on a finite strip with a radius barrier and focusing estimates. The argument tracks the outgoing rays in a common maximal development and identifies a finite upper endpoint of normalized Bondi time.

**Read first.** Read Theorem 1.1 and Corollary 1.2, then §§4–5 for the barrier and completion. Sections 6–8 address visibility. Return to §§2–3, §9 and the appendices to audit the numerical inputs.

### [GR-02 · Trapped spheres near a discretely self-similar scalar field](GR-02-trapped-spheres.pdf)

**Question.** Near such data, can one change the future while preserving the ADM mass and all initial data outside a prescribed ball?

Under the stated enclosure and arithmetic hypotheses, a single sequence of smooth perturbations converges in each fixed finite weighted $C^k$ norm. The perturbed developments contain strictly trapped spheres at shrinking radii. For perturbations of the specified visible background, Corollary 33 gives $2m/r>1.064$ on a sphere in each perturbed spacetime.

**Read first.** Theorem 1 treats a class of completions. Compare Corollary 2 with Corollary 33 in Appendix AD, then read §§3, 6 and 7 for the growing mode, the final sphere and its causal past. Then audit the computational assumptions separately.

---

[Return to the paper index](README.md) · [Computational topology](https://github.com/studynumber/computational-topology)
