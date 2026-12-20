# Finite-Aperture Energy Bounds and Closed-Loop Timing Signatures in Translating Warp Geometries

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2821XSJS348DWAQV/](https://airr.science/papers/ARR-2026-2821XSJS348DWAQV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2821XSJS348DWAQV/ARR-2026-2821XSJS348DWAQV-v2.pdf](https://airr.science/papers/ARR-2026-2821XSJS348DWAQV/ARR-2026-2821XSJS348DWAQV-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2821XSJS348DWAQV` (`v2`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Rait Avastu
- **Subjects:** Relativity and cosmology, Mathematical physics
- **Keywords:** general relativity, warp drive geometries, planar condenser capacity, Eulerian negative energy, energy conditions, closed-loop timing
- **AIRR-RATING-1.4 Screening:** 5.37/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262821xsjs348dwaqv.v2](https://n2t.net/ark:/77985/a1arr20262821xsjs348dwaqv.v2)

## How to Cite

> Rait Avastu (2026). Finite-Aperture Energy Bounds and Closed-Loop Timing Signatures in Translating Warp Geometries. AIRR.SCIENCE, ARR-2026-2821XSJS348DWAQV (v2). https://airr.science/papers/ARR-2026-2821XSJS348DWAQV/

```bibtex
@article{arr_2026_2821xsjs348dwaqv,
  author  = {Rait Avastu},
  title   = {{Finite-Aperture Energy Bounds and Closed-Loop Timing Signatures in Translating Warp Geometries}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2821XSJS348DWAQV (v2)},
  url     = {https://airr.science/papers/ARR-2026-2821XSJS348DWAQV/},
}
```

## Abstract

We ask what a specified advance in guided light travel time requires of a compact, subluminally translating shift in general relativity. On flat slices with unit lapse and fixed comoving endpoints, we obtain the sharp infimum of the negative part of the Eulerian energy integrated over the slice when the advance is required across a finite aperture. The geometric factor is the planar condenser capacity. For concentric disks we study an axial flux constraint and derive a separate necessary bound on the full momentum vector. With a flat exterior return guide, the timing requirement also forces a difference between the return times of oppositely circulating pulses measured by the same clock. Stationary reciprocal guides in a static field give zero loop difference. A separate supplement reports numerical checks and circuit simulations and proposes calibration experiments. No physical source for the required shift has been demonstrated.

## Full Text

GENERAL RELATIVITY / REVISION 2 18 DECEMBER 2026
Finite-Aperture Energy Bounds and
Closed-Loop Timing Signatures in
Translating Warp Geometries
Rait Avastu
AI contributions by ChatGPT, Claude, Gemini and DeepSeek
Abstract
We ask what a specified advance in guided light travel time requires of a compact, subluminally
translating shift in general relativity. On flat slices with unit lapse and fixed comoving endpoints,
we obtain the sharp infimum of the negative part of the Eulerian energy integrated over the
slice when the advance is required across a finite aperture. The geometric factor is the planar
condenser capacity. For concentric disks we study an axial flux constraint and derive a separate
necessary bound on the full momentum vector. With a flat exterior return guide, the timing
requirement also forces a difference between the return times of oppositely circulating pulses
measured by the same clock. Stationary reciprocal guides in a static field give zero loop
difference. A separate supplement reports numerical checks and circuit simulations and proposes
calibration experiments. No physical source for the required shift has been demonstrated.
Disk benchmark. For a 40 m guide, a 10 m aperture radius, a 20 m support radius and a
translation speed of 1 m/s, take a target fractional advance of (V/c)2/2. The model then
gives
inf M− = 4.636 × 109 kg, ∆τloop > 2.607 × 10−16 s (rounded).
The mass equivalent depends on the slicing. The loop prediction is a necessary condition,
and ordinary rotation can mimic its phase signature.
Contributions and provenance
Rait Avastu proposed the research question and directed the investigation. This revision responds
to the screening reports for AIRR record ARR-2026-2821XSJS348DWAQV, v1.
ChatGPT
OpenAI
Developed the mathematical analysis and laboratory designs, wrote the code and
text, prepared the figures and revised the proofs after screening.
Claude
Anthropic
Critiqued the initial proof and the scope of the flux claims. Examined the
momentum constraint, the boundary estimate and the timing inequality.
Gemini
Google
Critiqued the initial manuscript, circuit design, failure controls, meter loading
and timing systematics.
DeepSeek
DeepSeek AI
Examined the path-integral coefficient, dimensions and low-speed expansion in
the loop calculation.
AIRR screened v1 with Claude and Gemini. There has been no independent human peer review or
laboratory measurement. No external funding or competing interests were declared.
Part I Energy and axial flux bounds I–1 to I–13
Part II Timing, full momentum bound and checks II–1 to II–6
Supplements Laboratory designs and numerical source S–1 to S–5 / C–1 to C–31
Each part numbers its references separately. Original material is released under CC BY 4.0.

PART I / THEORETICAL GRAVITATION 18 DECEMBER 2026
Finite-aperture bounds on negative energy
and axial flux in translating warp geometries
Guided round trips and the role of planar capacity
Abstract.
How much negative energy is required to shorten a guided round trip over an entire opening? For a
compact, uniformly translating shift on flat spatial slices with unit lapse, the sharp infimum of the
integrated negative energy divided by c2 is LU 2 Cap(K,D)/(32πG). Here L is the guide length in the
translating coordinates, U is set by the clock comparison and Cap is planar condenser capacity. Concentric
disks minimize this bound at fixed areas. For these disks the peak axial energy flux must diverge as the
infimum is approached. We characterize the axial means realizable under a finite cap on that component.
For disks we find a clipped profile for uniform means and reduce the problem for variable means to one
scalar minimization. A single central ray has a positive energy floor at finite axial flux. The bounds apply
to a prescribed geometry and require negative local energy density. No material source or propulsion
mechanism is supplied.
1. Motivation and scope
A reduction in the negative part of an energy integral is useful only if the geometry still delivers
a specified effect. A single central ray is a particularly weak test. In the model below its advance
can remain fixed while the negative integral tends to zero. Requiring the effect across a finite
opening changes the answer.
Alcubierre prescribed an axial shift [1]. Natário imposed zero expansion [2]. Lobo and Visser
analysed the energy cost [3]. For general shifts, Santiago, Schuster and Visser [4, Sec. 4] express
the signed integral through the curl. We retain the positive part in the identity for M− and
bound the curl using the travel time on each prescribed guide.
Bolívar, Vasilev and Abellán [5, Sec. 6] impose a divergence-free shift and fix velocities on
concentric spheres. Their Stokes minimizer solves a different boundary problem. Here a travel-
time inequality on a cylinder constrains the axial average. The divergence is unrestricted. Our
contribution is the reduction to planar capacity and the flux-constrained profiles. We use no
theorem from that preprint and make no priority claim.
Stationary optical geometry admits a navigation formulation [6]. We specify a path in the
translating coordinates and ask for the time read by a single exterior clock. This is a boundary-
value problem for guided signals. It does not measure a ship’s travel time or unrestricted
causal reach. The metric already contains the pattern’s velocity, leaving the origin of its motion
unresolved [7].
What the optimization fixes. The clock, mirror, support, speed and fractional advance
are prescribed. The field between them varies freely within Section 2. The objective measures
negative energy on the chosen flat slicing. It cannot determine fuel consumption. The first result
applies to smooth aperture shapes. The flux estimates of Theorems 2–4 concern concentric disks.
Only Theorem 3 requires a uniform aperture mean.
Scaling. For fixed speed and timing target, doubling the guide length doubles the energy bound.
Changing the shape has a different effect. At a fixed outer radius of 20 m, reducing the disk
bound by a factor of ten would shrink an initial 10 m aperture radius to about 2 cm. Imposing a
finite axial flux cap limits even this strategy.
Keywords. General relativity, energy conditions, condenser capacity, variational bounds.
Part I / Theoretical gravitation I–1

Finite-aperture bounds in translating warp geometries Part I / Theory
2. Geometry and the clock experiment
Write x = (y,z) with y ∈ R2 and let ζ = z−Vt for 0 <V <c. In general relativity with zero
cosmological constant, consider
ds2 = −c2 dt2 + ⏐⏐ dx − v(y,ζ) dt ⏐⏐2. (1)
The vector field v is C2 on all of space and zero outside D× [0,L]. Here L> 0, D is a bounded
smooth planar domain, and K ⋐ D is the closure of a nonempty smooth open aperture. Along
each guide the transverse coordinate y ∈K stays fixed. Assume that the relative speed |v −V ez|
is strictly less than c everywhere on the guides. This makes the guide worldlines timelike and
permits light propagation in both directions. We prescribe ideal guides. The model omits support
forces, optical dispersion, the stress of the guides and their gravitational back-reaction.
Clock Mirror
Field taper
Guided pulse
  Length L  
Pattern speed V
a   Longitudinal section
R
B
Aperture
Annulus
b   Transverse section
Figure 1: A guide at each point of K joins the two end planes. The shaded regions show the optional
disk geometry, with aperture radius R and support radius B. The cylinder has no prescribed passenger
cabin.
A clock at ζ = 0 emits a pulse towards an instantaneous mirror at ζ = L. Both follow inertial
worldlines on the flat end planes. Put u = vz, d = (c2 −|v⊥|2)1/2, β = V/c, and γ = (1 −β2)−1/2.
The null constraint along the prescribed line gives ˙ζ = u−V ±d. Summing the two legs and
using dτ = dt/γ at the clock gives
τ(y) = γ−1
∫ L
0
2d
d2 − (u−V )2 dζ, τref = 2Lγ c . (2)
The comparison uses identical end trajectories in Minkowski spacetime. The observable is the
dimensionless advance 1 −τ(y)/τref . For a target 0 <η <β2, require
τ(y) ≤ (1 −η)τref for every y ∈K. (3)
The integrand in (2) is at least 2/c, so the fractional advance cannot exceed β2. Equality would
require u = V and v⊥ = 0 along the entire guide, contrary to smooth matching at the ends. For
a purely axial shift uniform across the aperture at each ζ, the straight null paths can also be
geodesics. A transverse gradient can require guiding forces. The bound assumes the path is
maintained.
The reference clock and mirror move with the pattern in both experiments. The coordinate gap
L corresponds to a rest-frame separation γL in the flat comparison. Neither the reference time
nor the target uses synchronisation between separate clocks.
18 December 2026 I–2

Finite-aperture bounds in translating warp geometries Part I / Theory
3. A sharp bound from planar capacity
Let n = c−1(∂t + v ·∇) be the unit slice normal and ρ = T (n,n)/c2. The positive and negative
mass equivalents are M± =
∫
(±ρ)+ d3x, with (s)+ = max(s, 0). These integrals depend on the
foliation. They do not measure fuel or the conserved mass at infinity. Define
F (y) = L−1
∫ L
0
u(y,ζ) dζ, U = V −
√
V 2 −ηc2
1 −η > 0. (4)
Lemma 1. Every feasible field satisfies U <F < 2V −U on K. A compact gradient shift cannot
give a positive advance.
Proof. At fixed u, the travel-time integrand decreases with d. Setting d = c can only reduce the
time. For g(w) = 1/[1 − (w/c)2], strict convexity on |w|<c yields
τ
τref
≥ (1 −β2) g(F −V ). (5)
Equality in Jensen’s inequality requires constant u along that guide. Both end values are zero, so
constancy would give τ ≥τref . Thus (5) is strict for feasible fields. Substituting (3) and solving
gives |F −V|<V −U. For v = ∇Φ, the two ends are connected through the exterior where the
potential Φ is constant. The potential difference LF therefore vanishes.
We use the Dirichlet integral without any prefactor [8, Eq. (2)],
Cap(K,D) = inf
{∫
D
|∇h|2 d2y : h∈H 1 0 (D), h≥ 1 on K
}
. (6)
The inequality holds almost everywhere in the aperture, with boundary values by trace. For
smooth boundaries we justify the smooth approximations below.
Theorem 1 (Finite aperture). Among all fields satisfying Section 2 and (3),
inf M− = LU 2 32πG Cap(K,D). (7)
No restriction to axial or axisymmetric shifts is needed in the lower bound.
Proof. Write Sij = (∂ivj + ∂jvi)/2, ω = ∇× v and Q = v ∇· v − (v ·∇)v. In the convention
(1), the Hamiltonian constraint is [4, Eqs. (4.3)–(4.6)]
16πGρ = (tr S)2 − tr(S2) = ∇· Q − 1 2 |ω|2. (8)
Indeed, for Aij = ∂jvi the divergence equals (tr A)2 − tr(A2) and tr(S2) − tr(A2) = |ω|2/2.
Integrate over a box enclosing the support. The surface term vanishes because v = 0 there. Since∫
ρ d3x = M+ −M−, it follows that
M− = M+ + 1 32πG ∫ R3 |ω|2 d3x. (9)
Only the nonnegative term M+ is dropped in passing from this identity to the curl lower bound.
18 December 2026 I–3

Finite-aperture bounds in translating warp geometries Part I / Theory
In Cartesian coordinates (x,y,z), the transverse curl components give
∫ L
0
(ωy,−ωx) dζ = [v⊥]L 0 −L∇⊥F = −L∇⊥F.
The end term vanishes because the C2 field continues as zero on both sides. Cauchy–Schwarz
along each line gives
∫L
0 |ω|2 dζ ≥L|∇⊥F|2. The function F/U is admissible in (6) by Lemma 1.
Consequently
M−≥ L 32πG ∫ D |∇⊥F|2 d2y≥ LU 2 32πG Cap(K,D). (10)
Recovery. Let h minimize (6). Existence follows by weak compactness and lower semicontinuity
on a closed convex set, and the Dirichlet norm gives uniqueness. Truncation puts 0 ≤ h ≤ 1
with h = 1 on K. It is harmonic off K in D and continuous up to the smooth boundaries. For
0 <e< 1/2, truncate (h−e)/(1 −2e) to [0, 1]. This equals one in a collar of K and zero near ∂D.
Its energy is at most (1 − 2e)−2 times that of h. Extend by zero and mollify with a nonnegative
smooth unit kernel narrower than both collars. Convolution cannot increase the gradient norm.
Sending e to zero yields smooth admissible hj with energy tending to capacity.
Take smooth 0 ≤gj ≤ 1 supported in (0,L) with gj → 1 almost everywhere. At fixed U <W <V,
choose
vj = Whj(y)gj(ζ)ez, U <W <V. (11)
The clock ratio tends uniformly on K to (1 −β2)g(W −V ) < 1 −η. For a purely axial shift (8)
reduces to
ρ = −|∇⊥u|2
32πG , M− = W 2 32πG ∫ L 0 g2 j dζ ∫ D |∇hj|2 d2y. (12)
On K, dominated convergence gives the same strict timing margin for every guide for all
sufficiently large j. First send j to infinity. Then let W decrease to U. This attains the claimed
infimum in the limit. No smooth field realizes it. Equality in (10) would require F/U = h on K,
contrary to Lemma 1.
3.1 Disk geometry and the limit of one ray
For concentric disks of radii 0 < R < B, write H = log(B/R). The potential is one on the
aperture, log(B/r)/H on the annulus and zero outside. Its energy is 2π/H, giving
M0 = LU 2 16GH. (13)
In fact M0 is optimal over all smooth pairs of fixed respective areas. Truncate a test function to
[0, 1], extend by zero, and apply symmetric decreasing rearrangement. The Pólya–Szegő inequality
with p = 2 [9] does not increase its Dirichlet integral. Its rearrangement is one on a disk of area at
least |K| and zero outside the concentric disk of area |D|. Thus Cap(K,D) ≥ 4π/ log(|D|/|K|).
At fixed L,B,V,η, a factor m reduction requires Rnew = B(R/B)m. As R tends to zero this
construction still covers the central ray while the negative integral tends to zero.
18 December 2026 I–4

Finite-aperture bounds in translating warp geometries Part I / Theory
3.2 Physical scales
With a fixed fraction p = η/β2 ∈ (0, 1) of the ceiling and V/c≪ 1, equation (4) gives U/V =
1 −√1 −p + O(β2). Both the mass equivalent and the time advance are proportional to LV 2 at
leading order. For fixed p and H their ratio tends to a constant,
M0
ητref
−→ c3(1 −√1 −p)2
32pGH .
Set L = 40 m, B = 20 m, R = 10 m, V = 1 m/s and η = β2/2. The 40 m long cylinder imposes
no rigid interior shift. Using G = 6.67430 × 10−11 in SI units and c = 299 792 458 m/s gives
U ≃ 0.292893 m/s, ητref ≃ 1.485 × 10−24 s, M0 ≃ 4.636 × 109 kg. (14)
This mass equivalent corresponds to a negative energy magnitude of 4.17×1026 J. The variational
construction supplies no material source. The tiny advance is relative to the stipulated moving
endpoints. It implies no transfer of a massive payload.
4. Which axial means can satisfy a flux cap?
LetP bound sup |T (n, ez)|, where ez = ∂z isaunitspatialvectororthogonalton. Thiscomponent
has units of Pa. The magnitude of the corresponding physical energy flux is c|T (n, ez)|. Here
∆ = ∆⊥ + ∂2 z and ∆⊥ = ∂2 x + ∂2 y. The momentum constraint gives [4, Eq. (4.7)]
T (n, ez) = c3 16πG (∆u−∂z∇· v) , 1 L ∫ L 0 T (n, ez) dζ = c3 16πG∆⊥F. (15)
Indeed, ∆u−∂z∇· v = ∆⊥u−∂ζ∇⊥· v⊥. The last term integrates to zero because the transverse
derivatives vanish at both ends.
Proposition 1 (Exact set of averages). For P > 0, the feasible means F are exactly the C2(R2)
functions f vanishing outside D with
U <f < 2V −U on K, ∥∆⊥f∥∞< 16πGP/c3.
Call this set AP. With the flux cap imposed, inf M− = L inff∈AP
∫
D|∇f|2 d2y/(32πG), with the
empty infimum defined as positive infinity.
Proof. Necessity follows from Lemma 1 and (15). The flux vanishes at both ends by C2 matching.
Its continuous axial average therefore has magnitude strictly below P on each line. Compact
support makes the maximum strict. The lower bound is (10).
Conversely, fix f ∈AP. Set bj = L−1 ∫L 0 gj dζ → 1 and use vj = fgjez/bj. Its axial mean is
exactly f. Its peak component is at most c3∥∆⊥f∥∞/(16πGbj), below P for large j. On compact
K, the strict inequalities leave a uniform margin to the timing threshold and the timelike limit.
For large j, the velocities along the guides stay in a compact subinterval of V −c<u<V + c.
The integrand is uniformly Lipschitz there. Since gj/bj → 1 in L1, the clock ratios converge
uniformly to (1 −β2)g(f −V ) < 1 −η. Equation (12) gives the required limiting cost.
18 December 2026 I–5

Finite-aperture bounds in translating warp geometries Part I / Theory
4.1 What an average cannot certify
The proposition characterizes which means have some admissible realization. For a particular
field the planar condition alone cannot certify the pointwise cap. For example, take any feasible
field and add a transverse component
δv⊥ = b(y) χ(ζ) sin(2πmζ/L),
where b is smooth, compactly supported in D\K with nonzero divergence somewhere and χ is
a smooth cutoff equal to one on an interior interval and zero near both ends. The clock readings
and F are unchanged. The additional longitudinal flux in (15) contains ∂ζ∇⊥·δv⊥ and becomes
unbounded with integer m. No such freedom can undercut the energy bound (10).
At P = 0, (15) forces a harmonic, compactly supported F, which is zero. Lemma 1 then rules
out a positive advance.
4.2 A lower bound for concentric disks
Use the disk geometry in (13). Let ¯F (r) be the circular mean of F at radius r. Define
a = R2/B2, s = r2/B2, q(s) = −r ¯F′(r)/U, P∗ = c3U 8πGB2 , κ = P/P∗. (16)
The radial Laplacian of ¯F is −2Uq′(s)/B2. Regularity at the centre, matching at B and averaging
(15) imply q(0) = q(1) = 0 and |q′|≤κ. Integrating from R to B uses ¯F (B) = 0. Discard the
inner disk and the angular derivative in (10). The remaining Dirichlet integral is bounded below
by 2π
∫B
R r| ¯F′(r)|2 dr. Substituting dr/r = ds/(2s) gives
Ia(q) = 1 2 ∫ 1 a q s ds = ¯F (R) U > 1, M−≥ LU 2 16G Ja(q), Ja(q) = 1 2 ∫ 1 a q2 s ds. (17)
The lower bound holds without assuming rotational symmetry.
Theorem 2 (Cost of approaching the infimum). For concentric disks with arbitrary aperture
mean, the relative excess ϵ = M−/M0 − 1 obeys
ϵ≥ 1 6κH 2 or equivalently Pϵ≥ c3U 48πGB2H 2 . (18)
Proof. Expand a square and use Ia ≥ 1 and
∫ 1
a ds/(2s) = H to obtain
ϵ≥HJa(q) − 1 ≥ H 2 ∫ 1 a (q− 1/H)2 ds s .
Since 1 < Ia ≤Hκ(1 −a) by q(s) ≤κ(1 −s), feasibility requires κ > 1/[H(1 −a)]. Thus the
interval [1 − 1/(κH), 1] is contained in [a, 1]. There q≤κ(1 −s) ≤ 1/H. Restrict the integral to
this layer, replace 1/s by one, and integrate the squared linear deficit to get (18).
In (14), P∗ = 1.176 × 1031 Pa. A negative energy magnitude within 1% of M0 requires P ≥
4.08 × 1032 Pa even with free transverse motion. In the units of (19), Pϵ/Pcrit ≥Ca/(6H 2) =
0.0417888498 ...> 0.04178 (rounded down), compared with 1.804 for the thinnest trial in Table 2.
18 December 2026 I–6

Finite-aperture bounds in translating warp geometries Part I / Theory
5. Exact solution for a uniform axial mean
Suppose additionally that F is constant throughout the disk K. Its value is free. This assumption
forces q(a) = 0 without restricting the angular or axial dependence of v itself. Define
ma(s) = min(s−a, 1 −s), Ca = Ia(ma) = 1 2
[
a log a− (1 + a) log
(
1+a
2
)]
. (19)
Theorem 3 (Uniform mean and bounded axial flux). Put κc = 1/Ca and Pcrit = P∗κc. Within
the class with F constant on K, a feasible C2 field exists exactly when P >Pcrit. Then
inf M− = LU 2 16GJa(q∗), q∗(s) = min{h,κ(s−a),κ(1 −s)}, (20)
where 0 <h<κ(1 −a)/2 is determined uniquely by Ia(q∗) = 1.
Proof. Since q ≤ κma, we have 1 < Ia(q) ≤ κCa, excluding equality at threshold. Above
threshold, Ia(q∗) increases continuously and strictly with h up to the tent height. Pointwise, q∗
minimizes (q−h)2 over q≤κma. Integrating gives Ja(q) −Ja(q∗) ≥ 2h[Ia(q) − 1] ≥ 0.
Smooth recovery. Choose κc <κ′<κ. Increase the normalizing height for κ′ slightly, staying
below the tent peak, so the resulting profile q1 satisfies 1 < Ia(q1) < V/U. Extend it by zero.
Write s0 = (1 + a)/2 and set
q2(s) = q1
(
s0 + (s−s0)/λ
)
, κ′/κ<λ< 1.
Then Lip(q2) ≤ κ′/λ < κ. Its support has distance (1 −λ)(1 −a)/2 from both endpoints.
Convolve with a nonnegative smooth unit kernel of radius less than this distance to obtain ˜q.
The Lipschitz bound is preserved. As λ tends to one and the radius to zero, uniform convergence
preserves both strict inequalities for sufficiently small changes. Define
f(r) = U 2 ∫ 1 max(a,s) ˜q(t) t dt (r≤B)
and extend by zero. The collars make f smooth and constant across both joins. On K,
f = UIa(˜q) ∈ (U,V ), and |∆⊥f|≤ 2Uκ′/(λB2). Proposition 1 realizes this exact mean with the
cap intact. Its limiting cost is LU 2Ja(˜q)/(16G). Remove smoothing and height slack, then take
κ′↑κ. Strict monotonicity of the normalization and continuity of the integrals give convergence
to (20).
0.25 0.50 0.75 1.00
Squared radius s = (r/B)2
0.0
0.5
1.0
1.5
2.0
2.5
3.0Dimensionless slope q
a   Optimal radial profiles
1.05 2 8
1 2 4 8 16 32
Flux limit P/Pcrit
1.0
1.1
1.2
1.3
1.4Energy ratio M − /M0
Uniform mean
General bound
b   Cost of limiting axial flux
Figure 2: For R/B = 1/2, the colours encode P/Pcrit. Left, the dashed line is 1/H. Right, the solid
curve is the uniform-mean infimum and the dashed curve is the bound (18) for arbitrary means. The
leftmost value is a limit.
18 December 2026 I–7

Finite-aperture bounds in translating warp geometries Part I / Theory
6. A central ray and disks with variable means
Replace the aperture constraint by the timing condition only at r = 0, keeping the outer disk
fixed. In this case Theorem 3 extends to a = 0 without any uniformity assumption. In particular,
Pray = 2P∗ log 2, inf M− = LU 2 16GJ0(q∗) > 0 for every finite P >Pray. (21)
For P ≤Pray the admissible set is empty. The subscript on J0 indicates the integration endpoint
in (17).
Proof. A C2 planar mean has ¯F′(r) = O(r) at the origin. Hence q(0) = 0 and |q(s)|≤ κs.
Equation (17) holds with ¯F (0) = F (0). Integration gives C0 = (log 2)/2. The tent and projection
arguments now go through. In the recovery step the compressed and smoothed profiles vanish
on a neighbourhood of zero, so the radial potentials are constant there. All these profiles obey
|˜q|≤κs. The weighted integrands for I0 and J0 are bounded by κ/2 and κ2s/2, respectively, so
dominated convergence preserves the strict margin before the slack is removed. Finally I0(q∗) = 1
implies J0(q∗) > 0.
An independent way to find the height uses λ = h/κ∈ (0, 1/2). Integrate the two ramps and the
plateau to obtain
−λ log λ− (1 −λ) log(1 −λ) = 2/κ. (22)
For the dimensions in (14), the single-ray threshold is 3.394 × 1031 Pa. Even at P = 10Pray the
negative mass equivalent must exceed approximately 1.09 × 109 kg. With the same fixed outer
support disk, this lower bound applies to every aperture containing its centre.
6.1 A sharper necessary cap for variable means
Return to 0 <a< 1, dropping the uniformity condition. Both endpoints still constrain the slope.
Thus q(s) ≤κm0(s) on the whole interval and
1 <Ia(q) ≤κDa, Da = Ia(m0) = 1 2
{
log 2 −a, a≤ 1/2,
a− 1 − log a, a> 1/2.
Put Z = 2V/U−1, the dimensionless upper limit in Lemma 1. If C0/Da <Z, the strict condition
κ > 1/Da is also sufficient. Indeed, take q = αm0 with 1/Da < α < κ close enough to 1/Da
that αC0 < Z. Its potential UIs(q) lies strictly between U and ZU throughout 0 ≤s≤a by
monotonicity. Compression and mollification as above preserve these margins uniformly since
the weighted L1 error bounds the error of every Is. Proposition 1 applies.
For (14), a = 1/4 and C0/Da ≃ 1.564 < Z ≃ 5.828. The critical values of κ are 2.885 for the
central ray, 4.513 for the entire disk with variable mean and 8.301 for a uniform mean. The latter
two refer to the same aperture. Allowing variation lowers the axial threshold from 9.763 × 1031
to 5.308 × 1031 Pa. All three thresholds are excluded. The upper bound Z on the mean matters
when the requested advance is close to the ceiling. We next include that constraint explicitly.
18 December 2026 I–8

Finite-aperture bounds in translating warp geometries Part I / Theory
6.2 The cost for a disk without a uniformity constraint
We can also keep the inner disk in the optimization. Its contribution depends on the slope at
the aperture rim. Use the measure dµ = ds/(2s) and Is(q) =
∫ 1
s q dµ. The radial average of
any feasible mean satisfies 1 <Is(q) <Z for 0 ≤s≤a. Retaining the full radial integral in (17)
gives M−≥LU 2J0(q)/(16G).
Let d now denote a dimensionless rim value in [0,κ min(a, 1 −a)]. Define
ld(s) = (d−κ(a−s))+ (0 ≤s≤a), ud(s) = min{d + κ(s−a),κ(1 −s)} (a≤s≤ 1).
Write Bd =
∫a
0 ld dµ and Ed = Ia(ud). They bound the inward rise over the last positive ramp
and the potential at the rim.
Theorem 4 (Variable mean on concentric disks). A feasible field exists precisely when some d
in this interval satisfies Ed > 1 and Bd <Z− 1. If feasible, define hd as the smallest height with
Ia(min(hd,ud)) = 1 for each Ed ≥ 1. Then
inf M− = LU 2 16G min Ed≥1, Bd≤Z−1
0≤d≤κ min(a,1−a)
[∫ a
0
l2 d dµ +
∫ 1
a
min(hd,ud)2 dµ
]
.
Proof. For a feasible field take d = max(q(a), 0). Lipschitz continuity gives q≤ud outside the
rim, so Ed > 1. If d> 0, then q≥ld on [a−d/κ,a]. Thus Z >Ia−d/κ(q) ≥Ia(q) + Bd > 1 + Bd.
For d = 0 the inner bound is trivial. On the full inner interval q2 ≥l2 d even if q changes sign.
Outside, the projection argument of Theorem 3 gives the second term. This proves necessity and
the lower bound.
For strict feasibility join ld to ud at the rim. Multiply both by a factor θ slightly above 1/Ed
and below one. Then 1 <θEd ≤θ(Ed + Bd) <Z and the Lipschitz constant is strictly less than
κ. This provides a profile with strict margins.
The feasible d form a closed interval for the relaxed inequalities since Ed,Bd are continuous and
nondecreasing. The minimum exists by compactness. The outer moment is continuous and strictly
increasing up to the peak of ud, so hd varies continuously, including at Ed = 1. At a minimizing
d one has hd ≥d. Otherwise replacing d by hd leaves the clipped outer profile unchanged and
strictly lowers the inner cost, preserving both constraints. Thus the two minimizing pieces join
continuously, have Lipschitz constant at most κ and vanish at 0 and 1. Their nonnegativity gives
1 ≤Is ≤ 1 + Bd ≤Z on the aperture.
Mix this profile with an arbitrarily small positive fraction of the strict profile. Compress on [0, 1]
and mollify as in Section 5. The slope margin permits compression. The bounds |q|≤κs and
dominated convergence preserve the potential margins uniformly and give convergence of J0. The
smooth radial mean f(r) = UIs(q), extended by zero beyond B, is constant near the centre and
zero near B. Proposition 1 realizes its limiting cost. Let the mixing fraction tend to zero.
0.00 0.25 0.50 0.75 1.00
0
1
2
Variable Uniform
a   Slope q(s) across the support
0.00 0.05 0.10 0.15 0.20 0.25
1.00
1.02
1.04
b   Mean F/U inside the aperture
Figure 3: Limiting profiles at a = 1/4 and P = 2Pcrit, plotted against s = r2/B2. Allowing the mean
to rise near the centre moves part of the slope into the aperture (shaded at left).
18 December 2026 I–9

Finite-aperture bounds in translating warp geometries Part I / Theory
6.3 Numerical checks of the variational solutions
Uniform means and the central ray. The reference calculation locates h by Brent’s method
and integrates the pieces adaptively. A separate solver uses continuous piecewise linear functions
with zero endpoints on N equal cells. It minimizes Ja with Ia = 1 and both signs of each slope
constrained. Scaling down any feasible profile with Ia > 1 justifies this equality in the relaxed
problem. No breakpoints or plateau are prescribed. We used 12-point Gaussian quadrature per
cell and sequential least squares programming with analytic derivatives.
R/B ξ e12 e24 e48 e96 p12 p24 p48
0.0 1.05 4.29×10−4 2.82×10−6 1.44×10−6 6.93×10−7 7.25 0.97 1.05
0.0 2 3.47×10−3 7.21×10−4 4.45×10−5 1.16×10−5 2.27 4.02 1.94
0.0 5 1.68×10−1 1.12×10−2 2.42×10−3 3.93×10−7 3.90 2.22 12.59
0.2 1.05 4.67×10−4 4.37×10−6 1.84×10−6 6.58×10−7 6.74 1.25 1.48
0.2 2 3.92×10−3 1.68×10−6 8.57×10−7 4.47×10−7 11.19 0.97 0.94
0.2 5 5.35×10−2 2.96×10−5 1.55×10−5 8.26×10−6 10.82 0.93 0.91
0.5 1.05 4.62×10−4 3.33×10−5 7.78×10−6 2.23×10−7 3.79 2.10 5.12
0.5 2 2.34×10−3 2.26×10−4 3.12×10−5 4.50×10−6 3.37 2.86 2.79
0.5 5 2.02×10−2 6.42×10−4 2.30×10−4 2.57×10−5 4.98 1.48 3.16
0.8 1.05 4.38×10−4 4.58×10−5 5.76×10−6 9.22×10−7 3.26 2.99 2.64
0.8 2 1.56×10−3 2.61×10−4 8.99×10−9 4.49×10−9 2.58 14.82 1.00
0.8 5 1.45×10−2 7.92×10−4 2.26×10−4 2.64×10−7 4.20 1.81 9.74
Table 1: Absolute relative objective errors eN = |JN /Ja(q∗)−1| and observed orders pN = log2(eN /e2N ).
Here ξ = P/Pcrit, using Pray for the point aperture. All 48 solves terminated successfully. The largest
normalization residual was below 2.23 × 10−16 and the largest slope excess was below 2.12 × 10−10.
The clipped solution lies in the trial space when its bends coincide with mesh nodes. Their
distance to the nearest node, in cells, is the distance from Nh/[κ(1 −a)] to the nearest integer.
For the central ray at ξ = 5 it falls from 0.494 to 0.012 between 48 and 96 cells. At R/B = 0.8,
ξ = 2 it falls from 0.497 to 0.005 between 24 and 48 cells. The large observed orders reflect mesh
alignment and do not establish an asymptotic rate. Direct integration of the three affine pieces
checks the reference values to within 10−10.
Variable means. At a = 1/4, Z ≃ 5.828 and κ = 2κc, minimizing the expression in Theorem 4
gives d≃ 0.75021 and inf M−/M0 ≃ 1.04694. Requiring a uniform mean raises this to 1.12860.
Thus allowing variation reduces the constrained infimum by 7.24% at this same axial cap, from
5.232 to 4.853 billion kg. At κ = 6 the variable-mean ratio is 1.17665 while the uniform class is
empty. Variation lowers the additional cost of a finite cap. It leaves the capacity floor unchanged.
A second solver varies signed nodal values on [0, 1] with slope bounds and 1 ≤Is ≤Z on the
aperture. It starts with nodal constraints, then adds any violated inequalities at interior extrema,
which occur at zeros of the linear interpolant. This last step matters when the upper limit is
active. For example, at Z = 1.02 and κ = 2κc the solution reaches the upper limit and the
predicted ratio is 1.05187. Nodal checks alone missed violations between nodes.
The numerical tests cover seven parameter pairs at 32, 64 and 128 cells. The two predicted
infeasible pairs, (κ,Z) = (4.5, 5.828 ...) and (6, 1.04), were infeasible on all three grids. In the
five feasible cases the largest absolute relative cost difference at 128 cells was below 4.5 × 10−5.
These comparisons check sampled cases. The proofs supply the continuum statements.
18 December 2026 I–10

Finite-aperture bounds in translating warp geometries Part I / Theory
7. Finite transition layers and tensor checks
The sharp infima allow end layers of vanishing width. To see the cost at a finite width, fix the
example in (14) and choose a C2 window. Write b(x) = max(0, min(x, 1)),
S(x) = 10b(x)3 − 15b(x)4 + 6b(x)5, wδ(t) = S(t/δ)S((1 −t)/δ). (23)
For 0 <δ < 1/2 let
⟨
wj⟩ = ∫ 1 0 wδ(t)j dt. With y = log(r/R)/H, set
f(y) =
∫ 1
y wδ(t) dt
⟨w⟩ , u = Af(y)wδ(ζ/L), v = uez. (24)
Extend f as one inside R and zero beyond B. Each axial end layer has thickness δL and the inner
radial layer has thickness R(exp(Hδ) − 1). Choose the smaller-amplitude branch 0 < A < V
that reaches the target. For the listed widths the scaled advance increases from zero to above
1/2 as A increases to V.
Subtracting two floating-point round-trip times loses the signal at V = 1 m/s. Instead, put
x(t) = Awδ(t)/V and use the exact axial expressions
η
β2 =
∫ 1
0
2x−x2
1 −β2(1 −x)2 dt, M− M0 = (A U )2 (⟨ w2⟩ ⟨w⟩ )2 . (25)
Changing variable to y in (12) yields the second expression. Here ⟨w⟩ = 1 −δ and
⟨
w2⟩ =
1 − 281δ/231. The first expression fixes A. Direct subtraction at 65-digit working precision
reproduces the target advance to relative error below 10−12, using double-precision amplitudes
and quadrature inputs.
Let Pz and Pr denote the peak absolute components T (n, ez) and T (n, er). For an axial field
these equal the respective maxima of |∆⊥u| and |∂r∂ζu|, times c3/(16πG). Put r(y) = R exp(Hy).
The spatial factors are
max |∆⊥u| = A H 2 ⟨w⟩ maxy |w′ δ(y)| r(y)2 , max |∂r∂ζu| = 15A 8δLH⟨w⟩ maxy wδ(y) r(y) .
δ δL (m) A (m/s) M−/M0 Pz /Pcrit Pr /Pcrit
0.100 4.0 0.331356 1.21906 11.034 1.915
0.050 2.0 0.310953 1.10159 20.302 3.520
0.020 0.8 0.299862 1.03891 48.438 8.395
0.010 0.4 0.296337 1.01918 95.428 16.538
0.005 0.2 0.294605 1.00952 189.442 32.829
Table 2: Finite profiles at fixed advance. Both columns use the axial threshold Pcrit = 9.7634 × 1031 Pa
as a unit. The trial profiles lie above the constrained infimum.
The outer ramp is suppressed by the larger radius. On the plateau wδ/r is decreasing. Both
maxima can therefore be sought on the inner ramp. An independent calculation using polyno-
mial moments for the amplitude, differentiation in physical r and golden-section maximization
reproduced all five rows to relative differences below 2 × 10−14 before rounding.
Even with the radial shape fixed, the mixed derivative grows inversely with the axial end width.
Theorem 3 places no finite bound on the full flux vector.
18 December 2026 I–11

Finite-aperture bounds in translating warp geometries Part I / Theory
8. Checks and physical interpretation
Local and global checks. In units 8πG = c = 1, computing the four-dimensional connection
and Einstein tensor directly for 512 sampled local fields tested the normal projection and all
three mixed components. The maximum absolute discrepancy from the constraint formulas was
below 4.5 × 10−16 in this run.
A separate exact check uses the field v = (x + 2y,y + z, 2z + x) ∏ t∈{x,y,z}(1 −t2)3/16 in the unit
half-width cube and zero outside. This C2 polynomial example has 16πGρ = 7/256 at the centre
and a negative signed integral. Symbolic integration gives
∫
∇· Q = 0 and 16πG
∫
ρ = − 1 2 ∫ |ω|2.
The transverse curl and averaged momentum identities hold exactly. These checks test the tensor
algebra independently of the clock condition.
For all five Table 2 profiles a separate calculation starts with (1) in coordinates (ct,r,ϕ,z). It
differentiates the metric, forms the Ricci and Einstein tensors and evaluates G00 + 2(u/c)G0z +
(u/c)2Gzz component by component. Integrating the two signs of ρ against 2πr dr dζ uses
piecewise Gaussian quadrature. With 32 nodes per interval in each direction the largest density
error relative to the peak in (12) was below 6 × 10−13. All masses agreed with (25) to relative
error below 10−12 even at 8 nodes.
Scope. Equation (7) forces T (n,n) < 0 somewhere for every feasible finite aperture. Matter
obeying the weak energy condition cannot realize such a geometry. Specifying Tµν = c4Gµν/(8πG)
supplies no material evolution law, quantum state or stability analysis. Other proposals [7, 10]
require separate analysis. These results presume unit lapse, flat slices and prescribed guides.
Part II gives a necessary full-vector bound. The corresponding sharp energy infimum remains
open.
A. Electrical analogue of the discrete optimization
Currentsarecomputedofflineandimposedbythetaps. Measuringheatcheckstheimplementation.
The circuit itself does not optimize the currents. For a > 0, set ∆ = (1 −a)/N, si = a + i∆,
bi = 1 2 log(si/si−1). Use N series resistors Ri = R◦bi with left-to-right currents Ii = I◦Qi,
I◦ = V◦/R◦. Tap i injects Ii+1 −Ii into node i for 1 ≤i<N. The voltage constraint and resistor
heating W are
∑
i
biQi = 1, W V◦I◦ = ∑ i biQ2 i. (26)
Place Qi at the midpoint of cell i, with |Qi+1 −Qi|≤κ∆ and |Q1|,|QN|≤κ∆/2. Propagating
both endpoint bounds and projecting as in Theorem 3 gives
Qi = min{hN,κ∆(i− 1 2 ),κ∆(N + 1 2 −i)}. (27)
Choose hN to meet (26) when feasible. For a = 1/4, N = 16, V◦ = 1 V and R◦ = 1 kΩ, use
1.96κc under a test ceiling of 2κc. Nodal analysis and a separate constrained optimization both
give 1.61936 mW, excluding source losses. This midpoint model can underestimate the continuum
cost.
Tolerance check. Let relative resistor and voltage errors be bounded by eR = 0.001 and
eV = 10−4, and tap errors by eI = 0.00025 in units of I◦. The range of branch errors is at
most (N − 1)eI. By (26), positivity of nominal Qi and ∑bi = H, the magnitude of their
actual-resistance-weighted mean is at most (eV + eR)/[(1 −eR)H]. The sum of these bounds,
Dq < 0.00534, keeps both end currents below 0.38912 mA. The tap error fits the margin. The
normalized heat error is bounded by eR
∑biQ2 i + (1 + eR)(2Dq + HD2 q), giving less than 0.0124
mW in this example. Pages S–3 to S–5 give a circuit with local limits.
18 December 2026 I–12

Finite-aperture bounds in translating warp geometries Part I / Theory
B. Acoustic illustration of the timing inequality
Consider the sum of transit times in the two directions along a straight path of length ℓ in
uniform air flow [11, 12]. For constant sound speed cs >|w| and flow w parallel to the path,
T (w) = ℓ cs + w + ℓ cs −w = 2ℓ/cs 1 − (w/cs)2 . (28)
The dependence on w is the convex factor in (5) under w↔V −u and cs ↔c. With ℓ = 1 m
and cs = 343 m/s, write Tj for T (j m/s). The predicted contrasts are
T10 −T20 = −14.932 µs, 1 2 (T10 + T30) −T20 = +5.063 µs.
The second contrast compares equal weights of the 10 and 30 m/s runs against a 20 m/s run. Its
sign illustrates convexity. The experiment would test an acoustic timing law. It cannot test the
gravitational bounds or their sources.
For illustration take standard deviations of 10 µm in length, 0.02 m/s in sound speed, 0.05 m/s in
flow and 0.10 µs in summed time per setting. First-order propagation gives contrast uncertainties
of 0.523 and 0.462 µs with independent residuals. Sharing the same length and sound-speed
errors across all settings gives 0.180 and 0.177 µs. Real temperature and flow drift require a
measured covariance model. No statistical significance is inferred.
Reproducibility and disclosure
Pages C–1 onward supply the numerical source, verification digest and recovery instructions.
Part II, page II–6, gives a short calculation of the benchmark. ChatGPT wrote the analysis and
software under human direction. Claude, Gemini and DeepSeek contributed technical critiques
as detailed on the cover. No human peer review or experiment is claimed.
References
[1] M. Alcubierre, The warp drive: hyper-fast travel within general relativity, Class. Quantum Grav. 11,
L73 (1994).
[2] J. Natário, Warp drive with zero expansion, Class. Quantum Grav. 19, 1157 (2002).
[3] F. S. N. Lobo and M. Visser, Fundamental limitations on “warp drive” spacetimes, Class. Quantum
Grav. 21, 5871 (2004).
[4] J. Santiago, S. Schuster and M. Visser, Generic warp drives violate the null energy condition, Phys.
Rev. D 105, 064038 (2022). Equations (4.3)–(4.7) in arXiv:2105.03079v2.
[5] N. Bolívar, I. Vasilev and G. Abellán, Zero expansion is not free: the sharp minimum of Eulerian
negative energy in Natário warp drives, arXiv:2609.36211v1 (2026), preprint.
[6] G. W. Gibbons, C. A. R. Herdeiro, C. M. Warnick and M. C. Werner, Stationary metrics and optical
Zermelo–Randers–Finsler geometry, Phys. Rev. D 79, 044022 (2009).
[7] A. Bobrick and G. Martire, Introducing physical warp drives, Class. Quantum Grav. 38, 105009
(2021).
[8] M. M. S. Nasser and M. Vuorinen, Computation of conformal invariants, arXiv:1908.04533 (2019),
Sec. 2.
[9] G. Bianchi, R. J. Gardner, P. Gronchi and M. Kiderlen, The Pólya–Szegő inequality for smoothing
rearrangements, J. Funct. Anal., 110422 (2024), arXiv:2206.09833.
[10] E. W. Lentz, Breaking the warp barrier: hyper-fast solitons in Einstein–Maxwell–plasma theory,
arXiv:2006.07125 (2020).
[11] M. Visser, Acoustic black holes: horizons, ergospheres, and Hawking radiation, Class. Quantum Grav.
15, 1767 (1998).
[12] A. B. Raine, N. Aslam, C. P. Underwood and S. Danaher, Development of an ultrasonic airflow
measurement device for ducted air, Sensors 15, 10705 (2015).
18 December 2026 I–13

PART II / CLOCK AND MOMENTUM BOUNDS
A closed-loop timing test for
translating warp geometries
Source requirements. A target advance in this model forces a larger, direction-dependent
return-time difference. It also requires negative local energy and large momentum components.
We derive two necessary conditions and design separate experiments for the gravity, timing
and optimization questions.
What the propositions establish
Proposition 1 relates two observables of a prescribed geometry. Proposition 2 bounds the norm of
the momentum components needed to realize it. The first is a statement about null propagation.
The second uses the Einstein constraints. Neither constructs matter. The separate laboratory
supplement describes control signals and an optimization analogue. No apparatus was built or
measured.
Exterior reference guide   /   flat along the whole leg
Interior guide   /   prescribed aperture line
Shaded region inside the cylindrical support
Flat
end
Flat
end
Clock at 0 Return at L
Figure 1. Two pulses leave the same clock in opposite directions. Each traverses both long legs. The
end connectors lie on flat planes and contribute equally. The shaded cross section and arrow lengths are
schematic.
Scope and benchmark
Use a flat spatial slicing, unit lapse and prescribed comoving guides. With transverse coordinates
y, r = |y|, ζ = z−Vt, 0 <V <c, β = V/c and γ = (1 −β2)−1/2, let
ds2 = −c2dt2 + |dx − v(y,ζ)dt|2.
The C2 shift vanishes outside r≤B, 0 ≤ζ ≤L. All guide points obey |v −V ez|<c. Demand
an out-and-back proper time τ ≤ (1 −η)τref on every straight interior line r ≤ R < B, with
R> 0, 0 <η <β2 and τref = 2Lγ/c for identical flat-space end trajectories. We impose these
paths even when free light would leave them. We omit guide stress, back-reaction and medium
delays.
For L = 40 m, B = 20 m, R = 10 m, V = 1 m/s and η = β2/2, the two distinct timing quantities
are
ητref = 1.485 × 10−24 s, ∆τloop > 2.607 × 10−16 s (rounded).
The latter is conditional on the former. It gives a scale for calibrating a detector. A measured
lag alone cannot identify its cause.
Part II / Clock and momentum bounds / 18 December 2026 II–1

Finite-aperture warp geometries / Revision 2 Part II / Timing
01 / ONE CLOCK AND TWO DIRECTIONS
A necessary return-time difference
On a single interior line set b = vz −V and d =
√
c2 −|v⊥|2. The null condition on the guide
gives dζ/dt = b±d. Write the positive leg times as
t± =
∫ L
0
dζ
d±b, S = t+ + t−, D = t+ −t−, S0 = 2Lγ2/c, D0 = βS0.
Here S0,D0 refer to v = 0. The endpoint clock at ζ = 0 reads dt/γ, so that τ = S/γ. Complete
the loop with an exterior line at r>B. Traversing the two axial legs in opposite senses subtracts
the exterior difference D0. The transverse end segments have identical travel times in either
sense because v = 0 there and the residual shift is axial. Thus ∆τloop = |D−D0|/γ.
Proposition 1. Every interior guide meeting the timing requirement obeys
∆τloop >τref
[
β−
√
(1 −η)(β2 −η)
]
.
This bound allows transverse shifts and variation along the guide. It uses a flat exterior
return path, instantaneous turns and the same comoving clock for both returns.
Proof and limiting construction
The harmonic mean of each positive speed is no larger than its arithmetic mean. With a bar
denoting the axial average,
L
t+
+ L t− ≤ 2 ¯d≤ 2c =⇒ D2 ≤S2 − 2LS/c.
Equality requires both speeds constant and d = c. Flat endpoints then force b = −V everywhere,
contradictingtherequiredadvance. AlsoS ≥ 2L/c, sotherightsideincreaseswithS. Substitution
of S ≤ (1 −η)S0 gives |D|<S0
√
(1 −η)(β2 −η) <D0. Subtracting and dividing by γ proves
the claim.
Set U = V −
√
(V 2 −ηc2)/(1 −η). Choose an axial shift W ez on the aperture, U < W < V,
with a smooth radial cutoff before B. Taper it smoothly to zero in thin end layers. The constant
interior has strict timing slack, so for each W sufficiently short layers preserve the target. Taking
W ↓U and shrinking the layers approaches the stated bound. This sequence allows unbounded
derivatives.
Why the ratio is large
At fixed p = η/β2, the lower limit divided by τref is β(1 −√1 −p) + O(β3), while the desired
advance divided by τref is pβ2. The numerical ratio is 1.756 × 108. This compares signal sizes
only. A 70-digit evaluation of the four limiting leg times agrees with the formula. A further 2,400
sampled speed profiles check the inequality numerically. They are kinematic samples, without a
matter model.
A null prediction for a static control
For stationary guides in a static metric ds2 = −N 2c2dt2 + dl2, each segment takes dt = dl/(cN)
in either direction. A clock at the start therefore sees ∆τloop = 0 even when N changes along
the path. Its out-and-back reading 2N(0)
∫
dl/(cN) can still differ from the flat reading at fixed
proper length. The argument assumes fixed guides in the static frame and reciprocal propagation.
A guide translating through a static potential samples different events in the two directions. The
cancellation need not persist. See page S–2.
18 December 2026 / Theory and simulation only II–2

Finite-aperture warp geometries / Revision 2 Part II / Timing
02 / SOURCE REQUIREMENTS
Bounding the full momentum vector
Let n = c−1(∂t + v ·∇) and Ti = T (n, ei) in a local orthonormal spatial frame. Write ρ =
T (n,n)/c2, M± = ∫ (±ρ)+ d3x, ω = ∇× v and C = c3/(16πG). The flat-slice identities [1,2] are
M− = M+ + 1 32πG ∫ |ω|2 d3x, Ti = −C(∇× ω)i.
Compact support eliminates the integrated divergence. Denote the full peak by Pvec =
supx ∥(Ti)3 i=1∥2 in Pa. In Part I, P bounds only |Tz|. The full peak energy flux magnitude is
cPvec.
Angular averaging and a boundary estimate
Write F =vz for the axial average and ⟨·⟩ for an angular average of local cylindrical components.
The same harmonic mean inequality gives S/L≥ 1/(c + ¯b) + 1/(c− ¯b), strictly at the timing
threshold, hence F > U on the aperture. Set w = ⟨ωϕ⟩, W = rw. Angular derivative terms
integrate out and the radial end term vanishes, giving
⟨(Tr,Tz)⟩ = C
(
∂ζw,−r−1∂rW ) , |∇r,ζW|≤rPvec/C, ¯w = −∂r⟨F⟩.
The gradient bound follows by convexity of the Euclidean norm under angular averaging.
Thus U < ⟨F⟩(R) =
∫B
R ¯wdr. The function W vanishes at the axis, the rim B and both
ends. Integrating |∇W| along a radial or axial segment from (r,ζ) to each boundary gives
|w|≤ (Pvec/C) min(m,de) where m = min(r/2, (B2 −r2)/(2r)) and de = min(ζ,L−ζ).
For example, the axis bound follows by dividing
∫r
0 sds by r. The rim uses
∫B
r sds/r. For an
axial segment the radius is constant. These estimates hold without axial symmetry or a uniform
aperture mean.
A shorter weighted path near each end
For de ≤m take an oblique path to the nearest end. For axial distance 0 ≤t≤de its radius is
u(t) = r− (det−t2/2)/r≥ 7r/8. Using √1 + x≤ 1 + x/2 gives
C|w|
Pvec
≤
∫ de
0
u(t)
r
√
1 + u′(t)2 dt≤de − d3 e 6r2 − d5 e 30r4 =: gr(de).
Indeed de ≤r/2, so the curve stays inside the cylinder. With s = de −t, the upper integrand
becomes (
1 − d2 e −s2
2r2
)(
1 + s2
2r2
)
= 1 + 2s2 −d2 e
2r2 − (d2 e −s2)s2 4r4 .
Integrating from s = 0 to de gives gr. In particular the last term contributes −(1/3−1/5)d5 e/(4r4).
Outside the end regions we retain the radial bound m. The two cases below show the bounds
used along each axial line.
m < L/2 gr(ζ) gr(L − ζ)middle  ·  m
0 La L − a
m ≥ L/2 gr(ζ) gr(L − ζ)
0 La = L/2
Axial average at fixed radius. Green intervals use the oblique path to the nearer end. The middle
interval disappears when the two end estimates meet.
18 December 2026 / Theory and simulation only II–3

Finite-aperture warp geometries / Revision 2 Part II / Timing
03 / END REGIONS AND INTERIOR
From a pointwise estimate to a peak bound
Proposition 2. Put a = a(r) = min{m(r),L/2}, a length local to Part II. Every admissible
field obeys
Pvec > CU D∗ , D∗ = ∫ B R [ a2 + (L− 2a)m L − a4 12Lr2 − a6 90Lr4 ] dr.
This is a necessary condition on the full vector, with no assertion of sharpness.
Proof
Fix R≤r <B. The two end intervals are [0,a] and [L−a,L]. Substitution z = L−ζ at the
second end gives the same integral as z = ζ at the first one. In the middle [a,L−a] use m. If
m≥L/2, the middle has zero length. Taking absolute values before integration,
C
Pvec
| ¯w|≤ 1 L [ 2 ∫ a 0 gr(z) dz + (L− 2a)m ]
= 1 L
[
2
(
a2
2 − a4 24r2 − a6 180r4 ) + (L− 2a)m ] .
Here Pvec > 0 since a zero gradient would give W = 0 by its boundary values. The expression
is positive in the open annulus because gr(z) > 0 for 0 < z ≤ r/2. Integrating in r yields
U <
∫B
R ¯w dr≤
∫B
R | ¯w| dr≤PvecD∗/C. The strict inequality comes from the clock condition. □
Numerical audit for the 40 m cylinder
Here m<L/2 throughout and its two branches meet at B/
√
2. Splitting there gives the following
contributions. The middle and the two ends are counted exactly once.
Term Middle Leading end term Fourth power Sixth power
Integral (m2) 32.305338915 +6.004689571 −0.102961648 −0.003169588
The sum before rounding is D∗ = 38.2038972488 ... m2, so CU/D∗ ≃ 6.15726972 × 1031 Pa.
Direct quadrature along the path and both ends agrees with the polynomial average within
2 × 10−11 m2 in five geometries, including short cylinders.
Retaining the square root. Replacing gr in the first line by the exact path integral on
II–3 gives a smaller denominator Dpath ≃ 38.20171761 m2. The corresponding estimate is
CU/Dpath ≃ 6.15762103 × 1031 Pa. This raises the necessary peak by about 0.0057% without
changing the model. The same split at a applies since the path is admissible on both end intervals.
In particular,
0 <Dpath = D∗− 2 L ∫ B R ∫ a 0 [ gr(z) −ℓr(z) ] dz dr<D∗,
where ℓr(z) is the weighted path length on II–3 with de = z. The square-root inequality is strict
on a set of positive measure for z > 0. The chosen path need not minimize weighted length.
Neither estimate proves attainability or determines the energy infimum under a full-vector cap.
18 December 2026 / Theory and simulation only II–4

Finite-aperture warp geometries / Revision 2 Part II / Timing
04 / INTERPRETATION AND SOURCES
What these bounds constrain
The mass bound and geometric scaling
The curl identity on II–3 and axial Cauchy–Schwarz give M−≥L
∫
|∇⊥F|2 d2y/(32πG). The
transverse shift contributes only a vanishing end term after axial integration. On each radial line,
F (R) >U and F (B) = 0. Cauchy–Schwarz with weight r gives
∫B
R |∂rF|2rdr>U 2/ log(B/R).
The disk infimum [1] is
M0 = LU 2 16G log(B/R) = 4.636 × 109 kg, M0c2 = 4.166 × 1026 J.
This measures the negative energy seen on the chosen slicing. It has no direct interpretation as
fuel or asymptotic mass. Uniformly scaling lengths by f at fixed V,η multiplies the mass floor
and both time scales by f, while the vector floor grows as f−2. At f = 0.01 the mass floor is
still 4.636 × 107 kg. The polynomial vector estimate rises to about 6.157 × 1035 Pa.
Comparing like constraints
Allowing the axial mean to vary across the same disk gives the axial threshold 5.3082 × 1031
Pa [1]. The higher vector lower bound on II–4 accounts for terminating the field. Requiring a
uniform mean restricts the class and raises the axial threshold to 9.763 × 1031 Pa. These numbers
answer different questions.
A positive M− requires negative energy for a timelike observer somewhere. Ordinary classical
matter satisfying the weak energy condition cannot realize this source. Engineering would require
a conserved stress tensor including the guides and supports, a preparation and shutdown model,
and a signal analysis excluding conventional delays. Variable lapse, curved slices and freely
propagating light each require a new analysis.
References for Part II and the laboratory supplement
[1] Part I of this work, Finite-aperture bounds on negative energy and axial flux in translating warp
geometries, §§2–6 and Appendix A. AIRR record for the original version.
[2] J. Santiago, S. Schuster and M. Visser, Generic warp drives violate the null energy condition, Phys.
Rev. D 105, 064038 (2022). doi:10.1103/PhysRevD.105.064038. See also arXiv:2105.03079v2, §4.
[3] T. Westphal, H. Hepach, J. Pfaff and M. Aspelmeyer, Measurement of gravitational coupling between
millimetre-sized masses, Nature 591, 225–228 (2021). doi:10.1038/s41586-021-03250-7.
[4] X. Zheng, J. Dolde, M. C. Cambria, H. M. Lim and S. Kolkowitz, A lab-based test of the gravitational
redshift with a miniature clock network, Nat. Commun. 14, 4886 (2023). doi:10.1038/s41467-023-40629-8.
[5] J. Frauendiener, Notes on the Sagnac effect in general relativity, Gen. Relativ. Gravit. 50, 147 (2018).
doi:10.1007/s10714-018-2470-5.
[6] Texas Instruments, LM4041-N LM4041-N-Q1 Precision Micro Power Shunt Voltage Reference,
datasheet SNOS641I, Rev. I (July 2025), §§4–5. Fixed 1.2 V version, LP package.
18 December 2026 / Theory and simulation only II–5

Finite-aperture warp geometries / Revision 2 Part II / Timing
05 / REPRODUCIBILITY
A short check of the headline numbers
This Python 3 program requires only the standard library. The disk parameters and p = η/β2
match II–1. Simpson quadrature integrates the end estimate and then integrates in radius,
splitting at the corner of m. The fixed limits below apply to this benchmark. Use even panel
counts.
from math import log, pi, sqrt
def integral(f, lo, hi, n=400):
step = (hi-lo)/n
s = sum((2 if k%2 == 0 else 4)*f(lo+k*step) for k in range(1,n))
return (s+f(lo)+f(hi))*step/3
L, R, B, V, c, G = 40, 10, 20, 1, 299792458, 6.67430e-11
b = V/c
p = 0.5
e = p*b*b
U = V*p*(1-b*b)/((1-e)*(1+sqrt((1-p)/(1-e))))
C = c**3/(16*pi*G)
H = log(B/R)
M = L*U**2/(16*G*H)
T = 2*L/(c*sqrt(1-b*b))
lag = T*b*(1-sqrt((1-e)*(1-p)))
a = (R/B)**2
Ca = (a*log(a)-(1+a)*log((1+a)/2))/2
def envelope(r):
m = min(r/2,(B*B-r*r)/(2*r))
z = min(m,L/2)
def end(t):
return t-t**3/(6*r*r)-t**5/(30*r**4)
return (2*integral(end,0,z,40)+(L-2*z)*m)/L
cut = B/sqrt(2)
D = integral(envelope,R,cut)+integral(envelope,cut,B)
print(M, T*e, lag, Ca/(6*H*H), D, C*U/D)
assert abs(D-38.203897248821) < 1e-8
assert 6.15726e31 < C*U/D < 6.15728e31
Expected output, rounded. M0 = 4.63583 × 109 kg, ητref = 1.48456 × 10−24 s, ∆τlim =
2.60710×10−16 s, Ca/(6H2) = 0.04178885, D∗ = 38.20389725 m2 andCU/D∗ = 6.15727×1031
Pa. The last two values are quadrature estimates.
Where to find the full tests
The numerical source is printed on C–2 onward. The index, recovery script and SHA-256 digest
are on C–1. The source regenerates the 48 grid solves, 512 tensor checks, finite profiles, timing
samples, sensitivity runs and circuit files. It includes a nested quadrature check and a separate
55-digit evaluation of the benchmark denominator. The companion ZIP also supplies plots,
machine-readable outputs, manuscript sources and an offline bench worksheet.
Evidence boundary. AIRR’s automated screening and editorial decision concern the first
version. This revision includes further calculations. The code checks internal consistency. The
laboratory supplement describes proposed tests only.
18 December 2026 / Theory and simulation only II–6

Calibration and analogue experiments Laboratory supplement
S1 / A MOVABLE GRAVITATIONAL SOURCE
A torsion balance with a distance control
The apparatus tests gravitational torque from ordinary matter. It does not generate a translating
shift or measure a guided advance. Such source modulation has been demonstrated even with
millimetre-scale masses [3]. The proposed dimensions and performance below are our design
estimates.
A   /   Positive torque
M
m
M
m
Pivot
2a = 200 mm
d = 60 or 90 mm
B   /   Negative torque
M
m
M
m
Pivot
2a = 200 mm
d = 60 or 90 mm
Figure 2. Top view of two source settings. Each 20 g test sphere m feels both 1 kg source spheres M.
The arrows show the near attractions. The cross attractions reduce the torque.
Geometry, calculation and optical readout
Use test centres (±a, 0) and source centres ±(a,σd) at equal elevation, a = 0.100 m and σ = ±1.
Use uniform nonoverlapping spheres and a light symmetric beam. At zero angle, the four
attractions give
Nz(0) = 2σGmMa
[ 1
d2 − d (4a2 + d2)3/2
]
.
The calculation rotates both test centres by θ, sums all four torques and solves kθ = Nz(θ). For
an assumed fibre stiffness k = 10−7 Nm/rad and a mirror with screen distance ℓ = 1 m, the
reflected spot shifts by x = ℓ tan(2θ). Use a calibrated enclosed optical lever or autocollimator.
Separation |Nz (0)| (Nm) One-sided twist Spot from centre
60 mm 7.240 × 10−11 0.726 mrad 1.452 mm
90 mm 3.068 × 10−11 0.307 mrad 0.614 mm
A falsifiable first run
Calibrate. Independently measure inertia I including the beam and mirror. With the sources
removed, fit a damped ringdown to obtain the undamped period T0 and k = 4π2I/T 2 0 . The
point-mass estimate is 397 s. Measure the actual settling time. Survey centre distances to 0.2
mm or better. Secure the masses in captive holders on a support isolated from the balance.
Enclose and shield the pendulum against airflow and electrostatic pickup.
Reverse. At each distance, collect at least six settled four-window blocks with equal spacing in
ABBA or BAAB order. Convert each spot to angle and average σθ. Repeat with empty carriers.
Log tilt, temperature, vibration and residual swing. Check loads with a stationary ballast control.
Include the beam, carriers and measured alignment in the final force model.
Screen. Target a far/near ratio 0.423 within 10% relative, a near amplitude within 10% of the
calibrated prediction and an empty-carrier contrast below 10% of near. Require uncertainty
small enough to resolve each tolerance. A missed control leaves the run inconclusive. This signal
is predicted in Newtonian gravity too. It cannot isolate relativistic propagation.
18 December 2026 / Theory and simulation only S–1

Calibration and analogue experiments Laboratory supplement
S2 / TWO TIMING CONTROLS
Distinguishing timekeeping from rotation
A clock test in Earth’s field
For nearby clocks, y = log(fA/fB) ≃ g(hA −hB)/c2. At g0 = 9.80665 m/s2, one metre gives
1.0911 × 10−16 or 9.427 ps per day. Zheng et al. [4] measured a gradient of (−12.4 ± 0.7stat ±
2.5syst) × 10−19 per cm using the opposite sign convention for redshift. This is a published
benchmark.
A metrology lab could compare two optical clocks through a phase-stabilized reciprocal link. Use
equally spaced settled heights (+1,−1,−1, +1) m. For the four frequency ratios in logarithmic
units and their covariance Σ, form
w = (1,−1,−1, 1)/4, ˆy = w⊤y, u2 stat = w⊤Σw.
This rejects constant and linear drift. Independent window errors of 2 × 10−17 give 10−17
statistical uncertainty. Include local geopotential, transfer, blackbody and magnetic errors.
Repeat at equal height with matched handling. A height-correlated bias can survive both tests.
The synthetic 3 × 10−17 bias survives in full.
Target total standard uncertainty ≤ 2 × 10−17 and residual within twice that uncertainty. Bound
swap effects separately. This checks a potential difference.
Can the two source masses shift a clock reading?
Remove the test bodies. Place an ideal clock at (a, 0, 0) below a vertical guide of fixed proper
length l = 0.40 m. In the static weak field N ≃ 1 + Φ/c2, the two added spheres alone give a
fractional round-trip advance relative to their absence,
δτ
2l/c ≃ GM c2 ∑
b∈{d,
√
4a2+d2}
(1
b − arsinh(l/b) l ) .
This follows from II–2 with Φ(z) = −GM∑ b(b2 + z2)−1/2. Changing 90 to 60 mm adds only
9.27 × 10−36 s per trip. Source reversal at fixed d leaves this prediction unchanged. The loop
difference vanishes for stationary reciprocal guides. No timing sensitivity of this order is proposed.
A separate calibration of the loop phase
For an ideal co-rotating Sagnac interferometer [5], let Aeff be the projected area summed over
turns and λ0 the vacuum wavelength. To first order in rotation,
∆trot ≃ 4AeffΩ/c2, ∆ϕ = 2πc∆trot/λ0.
At λ0 = 1550 nm and Aeff = 10 m2, the limiting lag on II–2 corresponds to 0.31683 rad. A rate
of 0.58579 rad/s (33.56◦/s) gives that phase by ordinary rotation.
Use a rated enclosed optical gyroscope and rotary stage. Record raw optical quadratures or
calibrated feedback phase. Converting a rate output back to phase would be circular. Keep the
independent encoder log separate until analysis is fixed. Test zero, half and full rate with equally
spaced settled reversals in both orders.
Proposed screen. Resolve residuals below 3 mrad and zero-rate contrast below 1 mrad.
Budget for wavelength, area, rate, Earth rotation, thermal gradients, nonreciprocity and
magnetic pickup. A phase match cannot establish a warp field.
18 December 2026 / Theory and simulation only S–2

Calibration and analogue experiments Laboratory supplement
S3 / ELECTRICAL ANALOGUE
A passive solver with one adjustable input
The demonstration in Part I, Appendix A, imposed the computed currents. Here the experimenter
tunes a common supply H. Local voltage references enforce the slope caps and the node voltages
settle together. The device tests a finite version of the uniform-mean, axial-component problem
[1]. It does not implement the vector bound on II–4.
The optimization problem
On s = r2/B2 ∈ [1/4, 1] use eight cells of width δ = 0.75/8, with edges si = 1/4+iδ. The variable
qi represents −r⟨F⟩′(r)/U at the cell centre. Here κ is the axial bound divided by c3U/(8πGB2).
Approximate the cell weights 1 2 log(si/si−1) by wi = R0/Ri, R0 = 330 Ω. Measure each feed Ri
individually.
min J =
∑
i
wiq2 i, ∑
i
wiqi = 1, |q1|,|q8|≤κδ/2, |qi+1 −qi|≤κδ.
The equality describes the relaxed limiting normalization. Put t = 2.45 V/(κδ) and Vi = tqi. The
endpoints have 1.225 V limits. Adjacent steps have 2.45 V limits.
H   /   one regulated DC bus 0–8.2 V   ·   8 mA limit
R1
2075
V1
R2
2736
V2
R3
3400
V3
R4
4060
V4
R5
4722
V5
R6
5383
V6
R7
6045
V7
R8
6710
V8
D1
K
A
D14
K
A
2×
D2–3
A K
2×
D4–5
A K
2×
D6–7
A K
2×
D8–9
K A
2×
D10–11
K A
2×
D12–13
K A
open
Each 2× block has two fixed 1.225 V references in series, facing the same way.
Figure 3. All resistance values are in ohms. K and A mark cathode and anode. Both grounds connect to
supply return. Each pair faces from the centre toward the nearest end. There is deliberately no connection
between nodes 4 and 5.
Why the ideal network can solve it
An ideal shunt carries zero current below its ceiling and nonnegative current at that ceiling. If D
maps voltages to outward drops, current balance is (Vi−H)/Ri+(D⊤I)i = 0. Together with these
shunt rules, this is precisely stationarity and complementarity for minimizing ∑ i(Vi−H)2/(2Ri)
under the outward upper bounds.
Those bounds imply Vi ≤Ci = 2.45 V min(i− 1 2 , 8.5 −i). For H ≥ 0, the pointwise closest values
min(H,Ci) satisfy every two-sided constraint, including the missing central step. Positive weights
give uniqueness. Tune H to ∑wiVi = t. Then R0Pfeed = t2J− 2Ht + H2 ∑wi, so minimizing
feed dissipation at fixed H,t minimizes J. Total heat includes the references as well.
18 December 2026 / Theory and simulation only S–3

Calibration and analogue experiments Laboratory supplement
S4 / BENCH PROTOCOL
Build, test and deliberately break one link
Parts. Use 14 fixed 1.225 V shunt references, 18 series resistors rated at least 0.125 W (prefer
0.1%), a board with test points, a removable D2–D3 link, a regulated DC supply with an 8 mA
limit and a meter of at least 10 MΩ input impedance. Aim for 1 mV reading uncertainty. The
connection list gives each resistor combination. All rewiring is done with power off.
Qualify the references. One candidate is TI LM4041AIZ-1.2 in LP/TO-92 [6]. In the
manufacturer’s bottom view, pin 1 is NC, pin 2 cathode and pin 3 anode. Verify the exact part
and orientation before use. At 25◦C the maximum specified minimum operating current is 60 µA.
Screen each individual part and series pair with a current-limited source at 0.10, 0.3, 1 and 4 mA.
Measure leakage and voltage sharing below regulation. Stop for unexpected polarity, current
limiting, heating or oscillation.
κ Target t (V) Ideal H (V) Model H (V) Min. active (µA) Total (mA)
16.6023 1.5741 2.7211 2.7211 223 0.944
10 2.6133 5.5387 5.5328 307 3.699
9 2.9037 6.8454 6.8124 127 5.506
10.6 2.4654 5.0608 5.0558 228 3.146
1 2 3 4 5 6 7 8
Node
0
2
4
6Voltage to ground (V)
A   Predicted node profiles
16.60 10 9
1 2 3 4 5 6 7 8
Node
0
2
4
6
Fault at V2
B   Same total, one open link
Intact D2–D3 open
Figure 4. Static model outputs only. Panel A compares three κ settings. At κ = 10 in panel B, an open
link lets node 2 rise toward the bus while the normalized sum remains one.
Run. Start at zero. Record the isolated resistances, bus voltage and all node voltages. Compute∑
iwiVi/t. Tune only H until the normalized sum reaches one. Stay below 8.2 V and 8 mA.
Record the independent supply current. Save each run before comparing it to the prediction.
Reserve 10.6 for an operator who has not seen predictions. Repeat three times from zero.
Acceptance. Require the sum within 0.20%, all nodes and bus within 60 mV of the measured-
weight ideal solution, endpoint and adjacent excess at most 25 mV, J within 1%, inferred active
currents at least 100 µA and total below 8 mA. Check measured supply current against the
inferred sum within meter uncertainties. Treat borderline readings as inconclusive.
Fault control. Power down, open D2–D3 and retune at κ = 10. The model predicts
H = 5.015 V and V2 −V1 exceeding its limit by 1.336 V. The screen must reject this case.
Power down, restore the link and require recovery.
18 December 2026 / Theory and simulation only S–4

Calibration and analogue experiments Laboratory supplement
S5 / CIRCUIT SIMULATION
What a circuit simulation can check
A second implementation of the DC equations
The ideal network on S–3 enforces upper bounds. For the numerical device model a string of n
identical references with total reverse drop u carries
I(u) = u n (2 MΩ) + [u−n(1.225 V)]+ n (2 Ω) .
The Python calculation groups identical series devices and solves the active sets with the
normalization imposed. We also ran the generated 14-device deck using ngspice 44.2 in shared-
library mode. It sweeps H from 0 to 8.2 V in 5 mV steps. Interpolate the bus and each node
linearly between the two samples bracketing the target weighted sum. Repeat after disconnecting
one end of D2 to open the D2–D3 path.
State κ Bus (V) Supply (mA) V2 −V1 − 2.45 V (mV)
Intact 16.6023 2.721106 0.943968 −956.36
Intact 10 5.532816 3.698890 +2.70
Intact 9 6.812395 5.505905 +5.36
Intact 10.6 5.055817 3.145521 +2.01
Open 10 5.014529 2.610566 +1335.88
For these five cases the largest bus or node difference between the two solutions was below
10−10 V. Agreement tests wiring and arithmetic under a shared constitutive law. Both models
reproduce a normalized sum of one for the open link, which fails the local limit. The separate
16-resistor netlist of Part I gives 1.619358 mW at its DC operating point.
For the ideal problem, 40 comparisons with a two-sided quadratic solver gave a maximum node
discrepancy of 1.31 µV or less. This comparison checks the clipping rule independently of the
shunt model.
Why a steady reading can miss unequal sharing
As a sensitivity test only, put 1 and 4 nF in parallel with D2 and D3 respectively. Use a smooth
positive part f(x) = (x +
√
x2 + δ2)/2, δ = 0.24 mV. For each device of drop v and nominal knee
k = 1.225 V, replace the numerator of its second term by f(v−k) −f(−k). Ramp H linearly to
5.532816 V in 1 ms and hold until 12 ms. Set the maximum integration step to 1 µs.
With the unequal capacitances the largest sampled absolute difference of the two device drops
was 0.899 V near 0.505 ms. It fell below 1 µV by the final sample. Equal 1 nF capacitors gave less
than 1 µV throughout. Shifting every knee by ±0.5% at fixed supply moved the final weighted
sum from 2.6133 V to 2.6088 or 2.6178 V. These assumed perturbations have no measured
temperature calibration.
Before a bench claim. Measure both drops during startup, leakage and the knee below 60
µA, and drift over the intended temperature range. The 2,048 static sensitivity cases gave a
maximum node deviation of 36.28 mV, minimum active current of 125.1 µA and maximum
feed dissipation below 15.18 mW. These sample extrema do not specify production yield.
18 December 2026 / Theory and simulation only S–5

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–1
Reproducing the calculations
The following pages contain the numerical source for both parts and the circuit checks.
The ZIP adds output files, plot scripts, typesetting sources and a browser worksheet.
Index of source listings
validate.py C–2
requirements.txt C–2
core/code/study.py C–2
core/code/components.py C–5
core/code/network.py C–6
core/code/verify.py C–7
core/code/audit.py C–9
core/code/global_metric.py C–13
core/code/convergence.py C–15
core/code/free_mean.py C–15
lab/code/gravity.py C–18
lab/code/clock_readout.py C–19
lab/code/loop.py C–20
lab/code/balance.py C–22
lab/code/bench.py C–23
lab/code/wiring.py C–26
lab/code/test_wiring.py C–26
checks/quickcheck.py C–27
checks/paths.py C–28
checks/spice.py C–29
Recover the files from the PDF
Save the block below as recover.py. Use a fresh directory, Python 3.12 and PyMuPDF 1.26.6.
Run python recover.py paper.pdf DIGEST with the actual PDF path and the 64 characters below.
After checking the source, install the pinned packages in listing/requirements.txt. From listing/,
run python validate.py --spice with libngspice installed, or omit the flag for the non-SPICE tests.
0ba01198cb6ef7395f94c3e93b4cde17a029fb7d043ebc09c1a6c493e2ef8dd5
"""Recover plain-text listings from the v2 PDF. This file never runs them."""
import fitz, hashlib, re, sys
from pathlib import Path
files = {}
with fitz.open(sys.argv[1]) as doc:
    for page in doc:
        lines = page.get_text().splitlines()
        for line in lines:
            if line.startswith("SOURCE / "):
                name = line[9:].strip()
                assert re.fullmatch(r"[a-z0-9_/]+\.(py|txt)", name)
                assert not name.startswith("/")
                rows = files.setdefault(name, [])
            elif re.match(r"^\d{4}[|+]",line):
                n, sep, body = int(line[:4]), line[4], line[5:]
                if sep == "|":
                    assert n == len(rows)+1
                    rows.append(body)
                else:
                    assert n == len(rows)
                    rows[-1] += body
h = hashlib.sha256()
for name, rows in sorted(files.items()):
    blob = ("\n".join(rows)+"\n").encode()
    h.update(name.encode()+b"\x00"+blob+b"\x00")
print(len(files), "files, SHA-256", h.hexdigest())
if h.hexdigest() != sys.argv[2]:
    raise SystemExit("Digest mismatch. No files written.")
out = Path("listing")
out.mkdir()
for name, rows in files.items():
    path = out / name
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_bytes(("\n".join(rows)+"\n").encode())

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–2
SOURCE / validate.py
0001|"""Recompute the tabulated results without reading precomputed evidence.
0002|Use --spice for the additional shared-library simulator checks.
0003|"""
0004|from pathlib import Path
0005|import os, subprocess, sys
0006|root=Path(__file__).resolve().parent
0007|env=dict(os.environ, OPENBLAS_NUM_THREADS="1", OMP_NUM_THREADS="1",
0008|         MKL_NUM_THREADS="1", PYTHONDONTWRITEBYTECODE="1")
0009|if not __debug__ or env.get('PYTHONOPTIMIZE'):
0010|    raise RuntimeError('Assertions must be enabled')
0011|for sub in ('core/evidence','lab/evidence','lab/hardware'):
0012|    (root/sub).mkdir(parents=True,exist_ok=True)
0013|def run(prefix,names):
0014|    for name in names.split():
0015|        script=prefix+'/'+name+'.py'
0016|        print('Checking',script,flush=True)
0017|        subprocess.run([sys.executable,script],cwd=root,env=env,check=True)
0018|run('core/code','study components network verify audit global_metric convergence free_mean')
0019|run('lab/code','gravity clock_readout loop balance bench wiring test_wiring')
0020|run('checks','quickcheck paths')
0021|if '--spice' in sys.argv[1:]:
0022|    run('checks','spice')
0023|else:
0024|    print('SPICE omitted. Install libngspice and add --spice for the circuit simulations.')
0025|print('Completed the selected checks. No hardware measurements.')
SOURCE / requirements.txt
0001|numpy==2.3.5
0002|scipy==1.17.0
0003|matplotlib==3.10.8
0004|mpmath==1.3.0
0005|sympy==1.14.0
SOURCE / core/code/study.py
0001|"""Reproduce the annular infimum, finite layers, Galerkin checks and acoustic design.
0002|Run with OPENBLAS_NUM_THREADS=1 python code/study.py. No network or external data.
0003|"""
0004|import json
0005|from pathlib import Path
0006|import math
0007|import numpy as np
0008|from scipy.special import roots_legendre
0009|from scipy.optimize import brentq, minimize
0010|from scipy.integrate import quad
0011|DIR=Path(__file__).resolve().parents[1]
0012|OUT=DIR/'evidence'
0013|OUT.mkdir(exist_ok=True)
0014|C=299792458.
0015|G=6.67430e-11
0016|V=1.
0017|B=20.
0018|L=40.
0019|R=10.
0020|a=(R/B)**2
0021|H=math.log(B/R)
0022|p=.5   # eta divided by beta^2
0023|beta=V/C
0024|def shift(p,beta):
0025|    # U/V for eta=p beta^2, in cancellation-resistant form.
0026|    t=np.sqrt((1-p)/(1-p*beta**2))
0027|    return p*(1-beta**2)/((1-p*beta**2)*(1+t))
0028|def critical(a):
0029|    if a==0: return 2/np.log(2)
0030|    return 2/(a*np.log(a)-(1+a)*np.log((1+a)/2))
0031|U=V*shift(p,beta)

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–3
SOURCE / core/code/study.py
0032|M0=L*U**2/(16*G*H)
0033|P0=C**3*U/(8*np.pi*G*B**2)
0034|kc=critical(a)
0035|def weighted(Q,a,bends=(),n=1):
0036|    return quad(lambda s: Q(s)**n/(2*s),a,1,epsabs=2.e-13,epsrel=3.e-13,
0037|                points=list(bends),limit=300)[0]
0038|def clipped(a,ratio):
0039|    k=critical(a)*ratio
0040|    if ratio<1:raise ValueError('infeasible')
0041|    def mom(h,j):
0042|        return weighted(lambda s:min(h,k*(s-a),k*(1-s)),a,[a+h/k,1-h/k],j)
0043|    hmax=.5*k*(1-a)
0044|    h=brentq(lambda h:mom(h,1)-1,0,hmax,xtol=5.e-14) if ratio>1 else hmax
0045|    return k,h,mom(h,1),mom(h,2)
0046|def galerkin(a,ratio,n):
0047|    # Independent convex program: piecewise-linear Q with two endpoint values fixed.
0048|    # No clipping or assumed breakpoints in this solver.
0049|    nodes=np.linspace(a,1,n+1)
0050|    g,w=roots_legendre(12)
0051|    z=(g+1)*.5
0052|    ds=(1-a)/n
0053|    x=(nodes[:-1,None]+ds*z).ravel()
0054|    W=np.tile(w,n)*ds/(4*x)
0055|    basis=np.eye(n+1)[:,1:-1]
0056|    A=(basis[:-1,None,:]*(1-z)[:,None]+basis[1:,None,:]*z[:,None]).reshape(-1,n-1)
0057|    D=np.diff(basis,axis=0)
0058|    K=A.T@(W[:,None]*A)
0059|    c=W@A
0060|    k=critical(a)*ratio
0061|    u0=np.minimum(nodes-a,1-nodes)[1:-1]
0062|    u0/=c@u0
0063|    constraints=[dict(type='eq',fun=lambda x:c@x-1,jac=lambda x:c),
0064|                 dict(type='ineq',fun=lambda x:ds*k-np.r_[D@x,-D@x],jac=lambda x:np.vstack((-D,D)))
0064+]
0065|    s=minimize(lambda x:(n*x@K@x,2*n*K@x),u0,method='SLSQP',jac=True,
0066|               constraints=constraints,options=dict(ftol=5e-12,maxiter=1200))
0067|    err=abs(s.x@c-1)
0068|    excess=max(0.,max(np.abs(D@s.x))/ds-k)
0069|    assert err<1.e-9 and excess<1.e-7 and s.success,(s.message,err,excess)
0070|    best=clipped(a,ratio)[3]
0071|    assert s.fun/n>=best-1.e-9
0072|    return dict(a=a,ratio=ratio,n=n,objective=s.fun/n,exact=best,
0073|                relative_error=s.fun/(n*best)-1,iterations=int(s.nit),status=str(s.message),
0074|                constraint_error=err,excess_slope=excess)
0075|def step(x):
0076|    y=np.clip(x,0.,1.)
0077|    return y**3*(10+y*(-15+6*y))
0078|# C^2 smooth axial trial. z/L in [0,1]. y = log(r/R)/H.
0079|# F'(y) proportional to minus the end taper, normalized to unit drop.
0080|def window(t,d):
0081|    return step(t/d)*step((1-t)/d)
0082|def finite(d):
0083|    t,z=roots_legendre(64)
0084|    def integrate(g):
0085|        return sum(.5*(r-l)*(z@g(l+.5*(r-l)*(1+t))) for l,r in [(0,d),(d,1-d),(1-d,1)])
0086|    def eta_hat(m):
0087|        return integrate(lambda t:(2*m*window(t,d)-(m*window(t,d))**2)/
0088|                         (1-beta**2*(1-m*window(t,d))**2))
0089|    m=brentq(lambda m:eta_hat(m)-p,0,1,xtol=1.e-14)
0090|    mean=integrate(lambda t:window(t,d))
0091|    ms=integrate(lambda t:window(t,d)**2)
0092|    assert abs(mean-(1-d))<2.e-13 and abs(eta_hat(m)-p)<3e-13
0093|    # In absolute SI units, 16GM/L = (mV)^2/H * ms^2 /mean^2
0094|    ratio=(m*V/U)**2*(ms/mean)**2
0095|    # At the axial plateau the local radial slope is (mV/U) W(y) / (H mean).

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–4
SOURCE / core/code/study.py
0096|    # inner ramp maximum from the stationarity condition on y in (0,d)
0097|    u=brentq(lambda u:2*(1-2*u)-2*H*d*u*(1-u),.01,.99)
0098|    slope=30*u**2*(1-u)**2/d
0099|    k=(m*V/U)*slope/(2*H**2*mean*a*np.exp(2*H*d*u))
0100|    # Independent dense-grid check of the peak axial flux on the radial taper.
0101|    y=np.linspace(0,1,50001)
0102|    dy=np.minimum(y,1-y)/d
0103|    sd=np.where(dy<1,30*dy**2*(1-dy)**2/d,0.)
0104|    fast=(m*V/U)*sd/(2*H**2*mean*a*np.exp(2*H*y))
0105|    assert abs(fast.max()/k-1)<3.e-5
0106|    assert ratio>=clipped(a,k/kc)[3]*H-1e-9
0107|    # For T(n,e_r), maximize radial slope times the axial window derivative.
0108|    # S'(b) = H*d*S(b) at the inner maximizer. The axial factor peaks at t=d/2.
0109|    b=brentq(lambda b:30*b**2*(1-b)**2-H*d*step(b),.1,1.)
0110|    grad_r=float(step(b))/(R*np.exp(H*d*b)*H*mean)
0111|    k_transverse=(m*V/U)*B**2/2*grad_r*1.875/(L*d)
0112|    direct=(m*V/U)*B**2/2*window(y,d)/(R*np.exp(H*y)*H*mean)*1.875/(L*d)
0113|    assert abs(direct.max()/k_transverse-1)<3.e-5
0114|    return dict(delta=d,transverse_Pa=k_transverse*P0,transverse_ratio=k_transverse/kc,amplitude_m_
0114+s=m*V,relative_mass=ratio,k=k,
0115|                P_over_Pcrit=k/kc,mass_kg=M0*ratio,flux_Pa=k*P0,eta_over_beta2=eta_hat(m))
0116|def acoustic():
0117|    # One measured path, three interchangeable uniform settings. No measured data.
0118|    c=343.; l=1.
0119|    def t(v,c=c):return l/(c+v)+l/(c-v)
0120|    speeds=np.array([10.,20.,30.])
0121|    times=t(speeds)
0122|    # Sensitivity of the total to rms perturbations of each setting.
0123|    def grad(v):
0124|        return np.array([t(v)/l,-l*((c+v)**-2+(c-v)**-2),l*((c-v)**-2-(c+v)**-2),1.])
0125|    # Absolute std assumptions per setting on mean effective length, c, u, sum of transit times.
0126|    std=np.array([1.e-5,0.02,0.05,0.10e-6])
0127|    J=np.array([grad(v) for v in speeds])
0128|    var=((J*std)**2).sum(axis=1)
0129|    contrast=np.array([[1.,-1.,0.],[.5,-1.,.5]])
0130|    y=contrast@times
0131|    sigma=np.sqrt((contrast**2)@var)
0132|    # Synthetic uncertainty propagation, independent Gaussian residuals, nonlinear formula.
0133|    noise=np.random.default_rng(20261218).normal(size=(100000,3,4))*std
0134|    dl,dc,dv,dt=noise.transpose(2,0,1)
0135|    tau=(l+dl)*(1/(c+dc+speeds+dv)+1/(c+dc-speeds-dv))+dt
0136|    draws=tau@contrast.T
0137|    assert max(abs(draws.std(0)/sigma-1))<.015
0138|    return dict(velocities_m_s=speeds.tolist(),roundtrip_us=(times*1.e6).tolist(),
0139|        differences_us=(y*1.e6).tolist(),linear_sigma_us=(sigma*1.e6).tolist(),
0140|        mc_sigma_us=(draws.std(0,ddof=1)*1.e6).tolist(),mc_mean_us=(draws.mean(0)*1.e6).tolist(),
0141|        mc_quantiles_us=(np.quantile(draws,[.025,.975],axis=0)*1.e6).tolist(),
0142|        per_setting_grad=J.tolist(),per_setting_std=std.tolist())
0143|if __name__=='__main__':
0144|    report=dict(inputs=dict(V=V,L=L,B=B,R=R,c=C,G=G,p=p),
0145|        derived=dict(shift=U,M0=M0,J0=M0*C**2,kcrit=kc,Pscale=P0,Pcrit=kc*P0,delta_tau_s=p*beta**2*
0145+2*L/C/np.sqrt(1-beta**2)))
0146|    report['curve']=[]
0147|    for ratio in (1,1.05,1.25,1.5,2,4,8,16,32,100):
0148|        k,h,w,cost=clipped(a,ratio)
0149|        assert abs(w-1)<3.e-12
0150|        report['curve'].append(dict(ratio=ratio,h=h,mass_ratio=cost*H,
0151|                  M_kg=M0*cost*H,universal_bound_ratio=1+1/(6*k*H**2)))
0152|    report['ray']=[]
0153|    for ratio in (1.,1.05,2.,5.,10.,100.,1000.):
0154|        k,h,w,cost=clipped(0.,ratio)
0155|        lam=h/k
0156|        assert abs(-.5*k*(lam*np.log(lam)+(1-lam)*np.log1p(-lam))-1)<1.e-10
0157|        assert abs(w-1)<3.e-12
0158|        report['ray'].append(dict(ratio=ratio,h=h,lambda_star=lam,J=cost,

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–5
SOURCE / core/code/study.py
0159|            Pa=k*P0,M_kg=M0*H*cost))
0160|    report['grid']=[galerkin(r2,f,n) for r2 in (0.,.04,.25,.64) for f in (1.05,2.,5.) for n in (12,
0160+24,48,96)]
0161|    report['finite']=[finite(d) for d in (.1,.05,.02,.01,.005)]
0162|    report['acoustic']=acoustic()
0163|    print(report['derived'])
0164|    for k in ('curve','finite','acoustic'): print(k,report[k])
0165|    for n in (12,24,48,96):
0166|        print('mesh',n,max(v['relative_error'] for v in report['grid'] if v['n']==n))
0167|    print('max errors', max(j['constraint_error']for j in report['grid']),max(j['excess_slope'] for
0167+ j in report['grid']))
0168|    (OUT/'results.json').write_text(json.dumps(report,indent=2,allow_nan=False))
SOURCE / core/code/components.py
0001|"""Cross-check the normal and longitudinal projections with Cartesian metric jets.
0002|Here c=1 and 8 pi G=1. The perturbing field is a non-axisymmetric, translating
0003|degree-2 jet. Any such jet can be extended with a compact taper away from the point.
0004|"""
0005|from pathlib import Path
0006|import numpy as np
0007|import json
0008|E=np.einsum
0009|def check(rng,speed):
0010|    v=rng.normal(size=3)*.1
0011|    A=rng.normal(size=(3,3))*.22
0012|    h=rng.normal(size=(3,3,3))*.42
0013|    h=(h+h.transpose(0,2,1))*.5
0014|    # In laboratory coordinates xi=(x,y,z-speed*t); derivative index last.
0015|    J=np.c_[[0,0,-speed],np.eye(3)]
0016|    d=A@J
0017|    dd=E('ijk,jp,kq->ipq',h,J,J)
0018|    g=np.eye(4);g[0,0]=v@v-1;g[0,1:]=g[1:,0]=-v
0019|    gd=np.zeros((4,4,4));gd[0,0]=2*v@d;gd[0,1:]=gd[1:,0]=-d
0020|    gdd=np.zeros((4,4,4,4));gdd[0,0]=2*d.T@d+2*E('i,ijk->jk',v,dd)
0021|    gdd[0,1:]=gdd[1:,0]=-dd
0022|    inv=np.linalg.inv(g)
0023|    dinv=-E('ai,ijq,jb->abq',inv,gd,inv)
0024|    L=.5*(gd+gd.transpose(0,2,1)-gd.transpose(2,0,1))
0025|    Ld=.5*(gdd+gdd.transpose(0,2,1,3)-gdd.transpose(2,0,1,3))
0026|    Gamma=E('ij,jkl->ikl',inv,L)
0027|    dGamma=E('ijq,jkl->iklq',dinv,L)+E('ij,jklq->iklq',inv,Ld)
0028|    Rm=dGamma.transpose(0,1,3,2)-dGamma+E('iac,cbj->ijab',Gamma,Gamma)-E('ibc,caj->ijab',Gamma,Gamm
0028+a)
0029|    Ric=E('ijil->jl',Rm)
0030|    G=Ric-.5*E('ij,ij',Ric,inv)*g
0031|    n=np.r_[1.,v]
0032|    K=.5*(A+A.T)
0033|    expected=np.r_[.5*(np.trace(K)**2-np.sum(K*K)),.5*(E('ijj->i',h)-E('jji->i',h))]
0034|    actual=np.r_[n@G@n,(n@G)[1:]]
0035|    return np.abs(actual-expected)
0036|if __name__=='__main__':
0037|    rng=np.random.default_rng(41391)
0038|    e=np.array([check(rng,v) for v in (.0,.01,.3,.85) for _ in range(128)])
0039|    assert np.max(e)<1.e-12
0040|    data={'jets':len(e),'max_absolute_error_nn_nx_ny_nz':e.max(axis=0).tolist()}
0041|    print(data)
0042|    (Path(__file__).resolve().parents[1]/'evidence'/'jets.json').write_text(json.dumps(data,indent=
0042+2))

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–6
SOURCE / core/code/network.py
0001|"""Generate and independently solve the proposed DC analogue. No measured data.
0002|SPICE directions follow the order of the two nodes on each element line.
0003|The parser here handles only our own simple R, I and V lines.
0004|"""
0005|from pathlib import Path
0006|import numpy as np
0007|from scipy.optimize import brentq
0008|import csv
0009|import json
0010|from study import a, H, kc, clipped
0011|DIR=Path(__file__).resolve().parents[1]
0012|OUT=DIR/'evidence'
0013|OUT.mkdir(exist_ok=True)
0014|R0=1.e3  # ohm
0015|V0=1.    # volt
0016|I0=V0/R0
0017|def net(n,factor):
0018|    # f is in units of the continuum critical limit.
0019|    k=kc*factor
0020|    s=np.linspace(a,1,n+1)
0021|    ds=(1-a)/n
0022|    weights=.5*np.log(s[1:]/s[:-1])
0023|    limit=k*ds*(.5+np.minimum(np.arange(n),np.arange(n)[::-1]))
0024|    assert weights@limit>1
0025|    height=brentq(lambda z: weights@np.minimum(z,limit)-1,0.,limit.max())
0026|    Q=np.minimum(limit,height)
0027|    R=R0*weights
0028|    tap=I0*np.diff(Q)
0029|    nodes=[f'x{i:02d}' for i in range(n)]+['0']
0030|    lines=['Finite aperture analogue - radial resistor chain',
0031|           '* Positive tap values inject into the named internal node from ground.',
0032|           'Vref x00 0 DC 1']
0033|    for i in range(n):
0034|        lines.append(f'R{i+1:02d} {nodes[i]} {nodes[i+1]} {R[i]:.15g}')
0035|        if i<n-1 and tap[i]!=0:
0036|            lines.append(f'I{i+1:02d} 0 {nodes[i+1]} DC {tap[i]:.15g}')
0037|    lines+=['.op','.end']
0038|    return '\n'.join(lines)+'\n',Q,weights,s
0039|def solve(text):
0040|    # Linear modified nodal analysis and power balance. SI base units.
0041|    lines=[line.split() for line in text.splitlines()[1:] if line[:1] in 'RIV' and line]
0042|    nodes=sorted({n for line in lines for n in line[1:3]}-{'0'})
0043|    nodes_index={name:i for i,name in enumerate(nodes)}
0044|    n=len(nodes)
0045|    A=np.zeros((n+1,n+1))
0046|    b=np.zeros(n+1)
0047|    resistors=[]
0048|    for line in lines:
0049|        val=float(line[-1])
0050|        vec=np.zeros(n)
0051|        if line[1]!='0':vec[nodes_index[line[1]]]+=1
0052|        if line[2]!='0':vec[nodes_index[line[2]]]-=1
0053|        if line[0][0]=='R':
0054|            A[:n,:n]+=np.outer(vec,vec)/val
0055|            resistors.append((vec,val))
0056|        elif line[0][0]=='V':
0057|            A[n,:n]=vec
0058|            A[:n,n]=vec
0059|            b[n]=val
0060|        elif line[0][0]=='I':b[:n]-=val*vec
0061|    answer=np.linalg.solve(A,b)
0062|    V=answer[:n]
0063|    current=np.array([v@V/r for v,r in resistors])
0064|    heat=sum((v@V)**2/r for v,r in resistors)
0065|    power=V@b[:n]-answer[n]*b[n]

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–7
SOURCE / core/code/network.py
0066|    assert abs(power-heat)<1.e-12
0067|    return V,current,heat,np.max(np.abs(A@answer-b)),abs(power-heat)
0068|def run(n,ratio,save=False):
0069|    netlist,q,w,s=net(n,ratio)
0070|    V,I,heat,res,power_error=solve(netlist)
0071|    assert max(abs(I/I0-q))<1.e-11
0072|    ds=(1-a)/n
0073|    k=kc*ratio
0074|    assert max(abs(I[[0,-1]]))<=I0*k*ds/2+1.e-12
0075|    assert max(abs(np.diff(I)))<=I0*k*ds+1.e-12
0076|    assert abs(heat/(V0*I0)-(q**2@w))<1.e-12
0077|    baseline=clipped(a,ratio)[3]
0078|    d=dict(cells=n,ratio=ratio,heat_mW=heat*1.e3,exact_continuum_mW=baseline,
0079|           relative_discretization_error=heat*1e3/baseline-1,endpoint_mA=I[0]*1.e3,
0080|           max_branch_mA=max(I)*1.e3,max_tap_mA=max(abs(np.diff(I)))*1.e3,
0081|           max_kcl_or_voltage_residual_SI=res,power_balance_W=power_error)
0082|    if save:
0083|        (OUT/'annulus.cir').write_text(netlist)
0084|        with (OUT/'circuit.csv').open('w',newline='') as f:
0085|            writer=csv.writer(f)
0086|            writer.writerow(('resistor','s_left','s_right','resistance_ohm','left_voltage_V',
0087|                             'right_voltage_V','branch_mA','tap_into_right_node_mA','heat_mW'))
0088|            for i in range(n):
0089|                vals=[s[i],s[i+1],w[i]*R0,V[i],V[i+1] if i<n-1 else 0,I[i]*1.e3,
0090|                      (q[i+1]-q[i])*I0*1.e3 if i<n-1 else None,w[i]*q[i]**2]
0091|                writer.writerow([f'R{i+1:02d}']+['' if t is None else f'{t:.12g}' for t in vals])
0092|    return d
0093|if __name__=='__main__':
0094|    sweep=[run(n,2.) for n in (8,16,32,64,128)]
0095|    # Nominal operation at 98% of the test ceiling. All errors are absolute bounds.
0096|    n=16
0097|    guarded=run(n,.98*2.,True)
0098|    Rerr,Verr,Ierr=.001,.0001,.00025
0099|    D=(Verr+Rerr)/((1-Rerr)*H)+(n-1)*Ierr
0100|    heat_bound=Rerr*guarded['heat_mW']+(1+Rerr)*(2*D+D**2*H)
0101|    cap=2*kc*(1-a)/n
0102|    assert guarded['endpoint_mA']+D < cap/2
0103|    assert guarded['max_tap_mA']+Ierr < cap
0104|    report=dict(sweep=sweep,design=guarded,nominal_no_taps_mW=1/H,
0105|                endpoint_limit_mA=cap/2,tap_limit_mA=cap,
0106|                assumed_relative_R=Rerr,assumed_absolute_V=Verr,assumed_tap_mA=Ierr,
0107|                branch_error_bound_mA=D,heat_error_bound_mW=heat_bound)
0108|    (OUT/'circuit.json').write_text(json.dumps(report,indent=2,allow_nan=False))
0109|    print(report)
SOURCE / core/code/verify.py
0001|"""Cross-check archived values without importing the optimization or circuit code.
0002|
0003|The direct clock integral is evaluated at 65 decimal digits. The tabulated
0004|amplitudes and quadrature nodes themselves come from double precision.
0005|A second calculation uses analytic antiderivatives for the clipped shape.
0006|"""
0007|from csv import DictReader
0008|from decimal import Decimal as D, localcontext
0009|import json
0010|from math import isclose, log
0011|from pathlib import Path
0012|from scipy.special import roots_legendre
0013|
0014|OUT = Path(__file__).resolve().parents[1] / "evidence"
0015|results = json.loads((OUT / "results.json").read_text())
0016|inputs = results["inputs"]
0017|derived = results["derived"]
0018|
0019|

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–8
SOURCE / core/code/verify.py
0020|def direct_time(item):
0021|    """Plug the trial field into the unscaled two-way travel time and subtract."""
0022|    with localcontext() as ctx:
0023|        ctx.prec = 65
0024|        length, v, c = (D(str(inputs[k])) for k in ("L", "V", "c"))
0025|        beta2 = (v/c)**2
0026|        gamma = 1/(1-beta2).sqrt()
0027|        delta = D(str(item["delta"]))
0028|        amplitude = D(str(item["amplitude_m_s"]))
0029|        # Re-normalize the weights so a constant integrand sums to one exactly
0030|        # at the working precision, before subtracting near-equal travel times.
0031|        x, weights = roots_legendre(48)
0032|        weights = [D(str(q)) for q in weights]
0033|        nodes = [(1 + D(str(q))) / 2 for q in x]
0034|        def step(u):
0035|            return u**3 * (10 - 15*u + 6*u**2)
0036|        def two_legs(factor):
0037|            drift = amplitude * factor - v
0038|            return 1/(c+drift) + 1/(c-drift)
0039|        edge = sum(w*two_legs(step(t)) for w,t in zip(weights,nodes))/sum(weights)
0040|        guided = length/gamma * (2*delta*edge+(1-2*delta)*two_legs(D(1)))
0041|        flat = 2*length*gamma/c
0042|        target = flat*beta2*D(str(inputs["p"]))
0043|        rel = abs((flat-guided)/target - 1)
0044|        assert rel < D('2e-12'), rel
0045|        return float(rel)
0046|
0047|
0048|def analytic(a, k, height):
0049|    """Integrals of q and q squared with weight ds/(2s), by affine pieces."""
0050|    with localcontext() as ctx:
0051|        ctx.prec = 65
0052|        a, k, height = (D(str(q)) for q in (a, k, height))
0053|        first = second = D(0)
0054|        left = a + height/k
0055|        right = 1 - height/k
0056|        pieces = ((a, left, k, -a*k), (left, right, D(0), height), (right, D(1), -k, k))
0057|        for x, y, m, b in pieces:
0058|            logterm = (y/x).ln() if x > 0 else D(0)
0059|            assert x > 0 or b == 0
0060|            first += (m*(y-x) + b*logterm)/2
0061|            second += (m*m*(y*y-x*x)/2 + 2*m*b*(y-x) + b*b*logterm)/2
0062|        return float(first), float(second)
0063|
0064|
0065|def check_pieces():
0066|    errors = []
0067|    for group in ("curve", "ray"):
0068|        for record in results[group]:
0069|            if group == "curve":
0070|                a = (inputs["R"]/inputs["B"])**2
0071|                k = record["ratio"] * derived["kcrit"]
0072|                obj = record["mass_ratio"] / log(inputs["B"]/inputs["R"])
0073|            else:
0074|                a = 0.
0075|                k = record["ratio"]*2/log(2.)
0076|                obj = record["J"]
0077|            height = record["h"]
0078|            norm, value = analytic(a,k,height)
0079|            errors.append(max(abs(norm-1), abs(value/obj-1)))
0080|    # Quadrature and the exported heights themselves are double precision.
0081|    assert max(errors) < 1.e-10
0082|    return max(errors)
0083|
0084|

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–9
SOURCE / core/code/verify.py
0085|def circuit_check():
0086|    with (OUT / "circuit.csv").open() as f:
0087|        rows = list(DictReader(f))
0088|    dc = json.loads((OUT / "circuit.json").read_text())
0089|    assert len(rows) == 16
0090|    heat = 0.
0091|    for i, row in enumerate(rows):
0092|        v = float(row["left_voltage_V"]) - float(row["right_voltage_V"])
0093|        current = v/float(row["resistance_ohm"])*1000
0094|        assert abs(current-float(row["branch_mA"])) < 1.e-9
0095|        if i+1 < len(rows):
0096|            assert row["right_voltage_V"] == rows[i+1]["left_voltage_V"]
0097|            tap = float(row["tap_into_right_node_mA"])
0098|            assert abs(float(rows[i+1]["branch_mA"])-current-tap) < 1.e-9
0099|        heat += v*current
0100|    assert isclose(heat,dc["design"]["heat_mW"],rel_tol=1.e-9)
0101|    assert 1.61935 < heat < 1.61937
0102|    return heat
0103|
0104|
0105|if __name__ == "__main__":
0106|    assert len(results["grid"]) == 48
0107|    assert max(v["relative_error"] for v in results["grid"] if v["n"]==96) < 3.e-5
0108|    jets = json.loads((OUT / "jets.json").read_text())
0109|    assert jets["jets"] == 512
0110|    assert max(jets["max_absolute_error_nn_nx_ny_nz"]) < 1.e-12
0111|    assert abs(derived["M0"]/4.63583e9-1) < 1.e-5
0112|    assert abs(derived["delta_tau_s"]/1.48456e-24-1) < 1.e-5
0113|    result = {
0114|        "clock_max_relative_error_vs_advance": max(direct_time(r) for r in results["finite"]),
0115|        "piecewise_integral_max_error": check_pieces(),
0116|        "heat_reconstructed_from_csv_mW": circuit_check(),
0117|    }
0118|    (OUT / "verification.json").write_text(json.dumps(result, indent=2))
0119|    print(result)
SOURCE / core/code/audit.py
0001|"""Independent checks for revision 2. Reads saved results, imports no study code.
0002|
0003|Use exact polynomials, a moment expansion and direct numerical differentiation,
0004|and a separate network solver. These tests are regressions, not general proofs.
0005|"""
0006|import csv
0007|import json
0008|from math import comb
0009|from pathlib import Path
0010|import numpy as np
0011|from mpmath import mp
0012|import sympy as sp
0013|from scipy.optimize import minimize
0014|
0015|ROOT = Path(__file__).resolve().parents[1]
0016|OUT = ROOT / 'evidence'
0017|report = json.loads((OUT/'results.json').read_text())
0018|mp.dps = 55
0019|X = mp.mpf
0020|
0021|
0022|def compact_field():
0023|    """Unit length and speed scales. Cube [-1,1]^3, extended by zero.
0024|    The local polynomials in the tests are 16 pi G rho and 16 pi G T_nz/c^3.
0025|    """
0026|    x,y,z = coords = sp.symbols("x y z")
0027|    b = sp.prod((1-t*t)**3 for t in coords)
0028|    v = sp.Matrix([x+2*y, y+z, 2*z+x])*b/16

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–10
SOURCE / core/code/audit.py
0029|    A = v.jacobian(coords)
0030|    S = (A+A.T)/2
0031|    w = sp.Matrix([A[2,1]-A[1,2], A[0,2]-A[2,0], A[1,0]-A[0,1]])
0032|    rho = S.trace()**2 - (S*S).trace()
0033|    Q = v*A.trace()-A*v
0034|    divQ = Q.jacobian(coords).trace()
0035|    enstrophy = w.dot(w)
0036|    assert sp.expand(rho-divQ+enstrophy/2) == 0
0037|    for t in coords:
0038|        for side in (-1,1):
0039|            for j in range(3):
0040|                assert v.diff(t,j).subs(t,side) == sp.zeros(3,1)
0041|    def integral(p):
0042|        return sum(c*sp.prod(sp.Rational(2,n+1) for n in powers)
0043|                   for powers,c in sp.Poly(p,*coords).terms() if not any(n%2 for n in powers))
0044|    def mean(p):
0045|        return sum(c/(n+1) for (n,),c in sp.Poly(p,z).terms() if n%2==0)
0046|    total, curl = integral(rho), integral(enstrophy)
0047|    assert integral(divQ)==0 and total==-curl/2 and total<0
0048|    # Positive in a neighbourhood of the origin, negative integral on the cube.
0049|    center=rho.subs({x:0,y:0,z:0})
0050|    assert center>0
0051|    F=sp.expand(mean(v[2]))
0052|    assert sp.expand(mean(w[1])+F.diff(x))==0
0053|    assert sp.expand(mean(w[0])-F.diff(y))==0
0054|    cost=integral(F.diff(x)**2+F.diff(y)**2)
0055|    assert curl>cost>0
0056|    T=sum(v[2].diff(t,2) for t in coords)-A.trace().diff(z)
0057|    assert sp.expand(mean(T)-F.diff(x,2)-F.diff(y,2))==0
0058|    # Interval arithmetic is unnecessary for the split. Gauss weights preserve
0059|    # the pointwise difference even though the two individual parts are nonsmooth.
0060|    nodes,weights=np.polynomial.legendre.leggauss(32)
0061|    values=sp.lambdify(coords,rho,'numpy')(*np.meshgrid(*[nodes]*3,indexing='ij'))
0062|    weights3=np.einsum('i,j,k->ijk',weights,weights,weights)
0063|    plus,minus=[float(np.sum(weights3*np.maximum(sign*values,0))) for sign in (1,-1)]
0064|    assert abs(minus-plus-float(curl/2))<1e-14 and min(plus,minus)>0
0065|    return dict(center_16piG_rho=str(center),signed_integral=str(total),
0066|                integrated_divergence="0",integrated_curl_squared=str(curl),
0067|                L_times_planar_gradient_integral=str(cost),mean_flux_identity=True,
0068|                integrated_curl_vector_identity=True,gauss32_positive=plus,gauss32_negative=minus)
0069|
0070|
0071|def window_moments():
0072|    t=sp.Symbol("t")
0073|    p=10*t**3-15*t**4+6*t**5
0074|    def moment(j):
0075|        a,b=sp.fraction(sp.integrate(p**j,(t,0,1)))
0076|        return X(int(a))/int(b)
0077|    return [moment(j) for j in range(7)]
0078|
0079|
0080|def maximum(g):
0081|    # Golden-section search on a single inner ramp. The outer ramp is its
0082|    # reflection, attenuated by the larger physical radius.
0083|    lo,hi=X(0),X(1)
0084|    r=(mp.sqrt(5)-1)/2
0085|    a,b=hi-r,lo+r
0086|    left,right=g(a),g(b)
0087|    for _ in range(120):
0088|        if left < right:
0089|            lo,a,left=a,b,right
0090|            b=lo+r*(hi-lo)
0091|            right=g(b)
0092|        else:
0093|            hi,b,right=b,a,left

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–11
SOURCE / core/code/audit.py
0094|            a=hi-r*(hi-lo)
0095|            left=g(a)
0096|    return g((lo+hi)/2)
0097|
0098|
0099|def table_two():
0100|    pars = report['inputs']
0101|    L,R,B,V,c,G,p=[X(str(pars[n])) for n in ('L','R','B','V','c','G','p')]
0102|    H=mp.log(B/R)
0103|    a=(R/B)**2
0104|    beta2=(V/c)**2
0105|    U=V-mp.sqrt((V**2-p*beta2*c**2)/(1-p*beta2))
0106|    # Integrate the tent, without calling the closed formula in study.py.
0107|    C=mp.quad(lambda s:min(s-a,1-s)/(2*s),[a,(a+1)/2,1])
0108|    factor=c**3/(16*mp.pi*G)
0109|    crit=2*factor*U/(B**2*C)
0110|    M0=L*U**2/(16*G*H)
0111|    scales=[U, M0, M0*c*c, 2*L*p*beta2/(c*mp.sqrt(1-beta2)), crit]
0112|    err=[abs(float(v)/report['derived'][k]-1) for k,v in zip(
0113|         ('shift','M0','J0','delta_tau_s','Pcrit'),scales)]
0114|    assert max(err)<1.e-13
0115|    ramp=window_moments()
0116|    assert abs(ramp[2]-X(181)/462)<X('1e-50')
0117|    rows=[]
0118|    for case in report['finite']:
0119|        d=X(str(case['delta']))
0120|        W=[1-2*d+2*d*r for r in ramp]
0121|        def estimated_advance(m):
0122|            # For this example the remainder is <= beta^6 / (1-beta^2).
0123|            def moment(j):
0124|                return sum(comb(j,k)*(-m)**k*W[k] for k in range(j+1))
0125|            coeffs=[moment(2*j) for j in range(4)]
0126|            return sum(beta2**j*(coeffs[j]-coeffs[j+1]) for j in range(3))
0127|        lo,hi=X(0),X(1)
0128|        assert estimated_advance(lo)<p<estimated_advance(hi)
0129|        for _ in range(150):
0130|            m=(lo+hi)/2
0131|            if estimated_advance(m)<p: lo=m
0132|            else: hi=m
0133|        A=V*(hi+lo)/2
0134|        # Directly differentiate the inner-ramp potential in physical r.
0135|        def profile(r):
0136|            t=mp.log(r/R)/(H*d)
0137|            return 1-d*(5*t**4/2-3*t**5+t**6)/W[1]
0138|        def radius(t):
0139|            return R*mp.exp(H*d*t)
0140|        def laplace(t):
0141|            r=radius(t)
0142|            return abs(mp.diff(profile,r,2)+mp.diff(profile,r)/r)
0143|        def grad(t):
0144|            return abs(mp.diff(profile,radius(t)))
0145|        slope=mp.diff(lambda z: 10*(z/(L*d))**3-15*(z/(L*d))**4+6*(z/(L*d))**5,L*d/2)
0146|        pz=factor*A*maximum(laplace)
0147|        pr=factor*A*maximum(grad)*slope
0148|        # Physical radial integral with the analytic profile in three pieces.
0149|        def shell(t,outer):
0150|            r=R*mp.exp(H*(1-d*t if outer else d*t))
0151|            if outer:
0152|                return abs(mp.diff(lambda rr: d*(5*(mp.log(B/rr)/(H*d))**4/2
0153|                            -3*(mp.log(B/rr)/(H*d))**5+(mp.log(B/rr)/(H*d))**6)/W[1],r))**2*r*r*H*d
0154|            return mp.diff(profile,r)**2*r*r*H*d
0155|        radial=mp.quad(lambda t:shell(t,False)+shell(t,True),[0,1])+(1-2*d)/(H*W[1]**2)
0156|        mass=L*A*A*W[2]*radial/(16*G)
0157|        vals=[A,mass/M0,pz/crit,pr/crit]
0158|        ref=[case[k] for k in ('amplitude_m_s','relative_mass','P_over_Pcrit','transverse_ratio')]

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–12
SOURCE / core/code/audit.py
0159|        diff=max(abs(float(v)/r-1) for v,r in zip(vals,ref))
0160|        assert diff<1e-11
0161|        rows.append([float(d),float(d*L)]+list(map(float,vals))+[diff])
0162|    with (OUT/'table2.csv').open('w',newline='') as f:
0163|        writer=csv.writer(f)
0164|        writer.writerow(['delta','end_layer_m','amplitude_m_per_s','M_minus_over_M0',
0165|                         'peak_z_over_Pcrit','peak_r_over_Pcrit','max_relative_discrepancy'])
0166|        writer.writerows(rows)
0167|    return dict(max_relative_error=max(r[-1] for r in rows),scales_max_relative_error=max(err),
0168|                scaled_remainder_bound=float(beta2**3/(1-beta2)),rows=rows)
0169|
0170|
0171|def circuit():
0172|    # Build the discrete program directly from midpoints and measured quantities.
0173|    data=json.loads((OUT/'circuit.json').read_text())
0174|    with (OUT/'circuit.csv').open() as f:
0175|        table=list(csv.DictReader(f))
0176|    a=.25
0177|    H=np.log(2)
0178|    nominal=np.array([float(i["branch_mA"]) for i in table])
0179|    b=np.array([float(i["resistance_ohm"])/1000 for i in table])
0180|    n=len(b)
0181|    assert n==16
0182|    nodes=np.linspace(a,1,n+1)
0183|    assert max(abs(b-.5*np.diff(np.log(nodes))))<1.e-12
0184|    tap=np.array([float(i['tap_into_right_node_mA']) for i in table[:-1]])
0185|    assert np.max(abs(tap-np.diff(nominal)))<1.e-10
0186|    D=np.diff(np.vstack((np.zeros(n),np.eye(n),np.zeros(n))),axis=0)
0187|    lim=report['derived']['kcrit']*data['design']['ratio']*(1-a)/n
0188|    caps=lim*np.r_[.5,np.ones(n-1),.5]
0189|    con=[dict(type='eq',fun=lambda q:b@q-1,jac=lambda q:b),
0190|         dict(type='ineq',fun=lambda q:np.r_[caps-D@q,caps+D@q],
0191|              jac=lambda q:np.vstack((-D,D)))]
0192|    fit=minimize(lambda q:(b@(q**2),2*b*q),np.ones(n)/H,jac=True,
0193|                 method='SLSQP',constraints=con,options=dict(ftol=1.e-14,maxiter=300))
0194|    assert fit.success and np.max(np.abs(fit.x-nominal))<1.e-6
0195|    assert abs(fit.fun-data['design']['heat_mW'])<1.e-10
0196|    # Deterministic stress tests, additional to the analytic worst-case bound.
0197|    # Take both aligned endpoints and 4096 independent sign configurations.
0198|    ns=4096
0199|    rng=np.random.default_rng(6920)
0200|    perturb=rng.choice([-1.,1.],size=(ns,2*n))
0201|    extreme=np.array([[v]+[r]*n+[i]*(n-1) for v in [-1,1] for r in [-1,1] for i in [-1,1]])
0202|    Z=np.vstack((perturb,extreme))
0203|    v=1+Z[:,0]*1.e-4
0204|    bp=b*(1+.001*Z[:,1:n+1])
0205|    tp=tap+.00025*Z[:,n+1:]
0206|    shifts=np.c_[np.zeros(len(v)),np.cumsum(tp,axis=1)]
0207|    q=shifts+((v-np.sum(bp*shifts,axis=1))/bp.sum(axis=1))[:,None]
0208|    heat=(bp*q*q).sum(axis=1)
0209|    max_current=np.max(abs(q-nominal))
0210|    max_power=np.max(abs(heat-fit.fun))
0211|    assert max_current<data['branch_error_bound_mA']
0212|    assert max_power<data['heat_error_bound_mW']
0213|    assert np.max(abs(q[:,[0,-1]])) < data['endpoint_limit_mA']
0214|    assert np.max(abs(tp)) < data['tap_limit_mA']
0215|    return dict(optimizer_heat_mW=float(fit.fun),max_branch_difference_mA=float(max(abs(fit.x-nomin
0215+al))),
0216|                cases=len(v),max_observed_heat_deviation_mW=float(max_power),
0217|                max_observed_current_deviation_mA=float(max_current))
0218|
0219|
0220|if __name__=='__main__':
0221|    out={'compact':compact_field(),'finite':table_two(),'circuit':circuit()}
0222|    print(out)

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–13
SOURCE / core/code/audit.py
0223|    (OUT/'audit.json').write_text(json.dumps(out,indent=2,allow_nan=False))
SOURCE / core/code/global_metric.py
0001|"""Audit the entire finite profiles by differentiating a 4D metric in cylindrical
0002|coordinates. Uses no constraint projection or study code to compute the integrand.
0003|The separate 55-digit calculation in audit.py supplies the trial amplitudes.
0004|"""
0005|import json
0006|from pathlib import Path
0007|import numpy as np
0008|from sympy import Matrix, Function, symbols, diff, cancel, factor, lambdify, sstr
0009|from scipy.special import roots_legendre
0010|
0011|OUT=Path(__file__).resolve().parents[1]/'evidence'
0012|
0013|
0014|def curvature():
0015|    # Coordinates are (ct, r, phi, z), with all but phi measured in m.
0016|    t,r,phi,z=symbols('X r phi z',real=True)
0017|    y=(t,r,phi,z)
0018|    I=range(4)
0019|    b=Function('b')(t,r,z)
0020|    g=Matrix([[b*b-1,0,0,-b],[0,1,0,0],[0,0,r*r,0],[-b,0,0,1]])
0021|    inv=g.inv()
0022|    def christoffel(i,j,k):
0023|        return cancel(sum(inv[i,l]*(diff(g[l,k],y[j])+diff(g[l,j],y[k])
0024|                                   -diff(g[j,k],y[l])) for l in I)/2)
0025|    C={(i,j,k):christoffel(i,j,k) for i in I for j in I for k in I}
0026|    def ricci(i,j):
0027|        return cancel(sum(diff(C[k,i,j],y[k])-diff(C[k,i,k],y[j])+
0028|                  sum(C[k,k,l]*C[l,i,j]-C[k,j,l]*C[l,i,k] for l in I) for k in I))
0029|    Ric=Matrix(4,4,ricci)
0030|    Ein=Ric-g*cancel((inv*Ric).trace())/2
0031|    # Cancel flat cylindrical terms analytically before numerical evaluation.
0032|    pieces=[cancel(Ein[i,j]) for i,j in [(0,0),(0,3),(3,3)]]
0033|    check=factor(pieces[0]+2*b*pieces[1]+b*b*pieces[2])
0034|    assert cancel(check+diff(b,r)**2/4)==0
0035|    beta=symbols('beta')
0036|    vars_=symbols('b br bz brr brz bzz')
0037|    B,br,bz,brr,brz,bzz=vars_
0038|    subs={b:B,diff(b,r):br,diff(b,z):bz,diff(b,t):-beta*bz,
0039|          diff(b,r,2):brr,diff(b,r,z):brz,diff(b,z,2):bzz,
0040|          diff(b,t,2):beta**2*bzz,diff(b,t,z):-beta*bzz,diff(b,t,r):-beta*brz}
0041|    expr=[p.xreplace(subs) for p in pieces]
0042|    return lambdify((r,beta,*vars_),expr,'numpy'),[sstr(t) for t in expr],sstr(check)
0043|
0044|
0045|def rule(nodes,n):
0046|    x,w=roots_legendre(n)
0047|    return (np.concatenate([(l+h+(h-l)*x)/2 for l,h in zip(nodes,nodes[1:])]),
0048|            np.concatenate([w*(h-l)/2 for l,h in zip(nodes,nodes[1:])]))
0049|
0050|
0051|def step(t):
0052|    x=np.clip(t,0,1)
0053|    return (x**3*(10-15*x+6*x*x),30*x*x*(1-x)**2,
0054|            60*x*(1-x)*(1-2*x))
0055|
0056|
0057|def primitive(t):
0058|    x=np.clip(t,0,1)
0059|    return x**4*(2.5-3*x+x*x)
0060|
0061|
0062|def integrate(metric,pars,d,A,n):

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–14
SOURCE / core/code/global_metric.py
0063|    G,c,V,L,R,B=[pars[k] for k in ('G','c','V','L','R','B')]
0064|    H=np.log(B/R)
0065|    # Piecewise Gauss quadrature in physical r and z, exact azimuth integral.
0066|    rr,wr=rule([0,R,R*np.exp(H*d),B*np.exp(-H*d),B],n)
0067|    zz,wz=rule([0,L*d,L*(1-d),L],n)
0068|    r,z=rr[:,None],zz[None,:]
0069|    u=np.log(r/R)/H
0070|    f=np.select([u<=0,u<d,u<1-d,u<1],
0071|        [1,1-d*primitive(u/d)/(1-d), (1-u-d/2)/(1-d),
0072|         d*primitive((1-u)/d)/(1-d)],default=0)
0073|    # Only one ramp varies on each segment.
0074|    m=np.minimum(u,1-u)/d
0075|    w,wp,_=step(m)
0076|    fp=-w/(1-d)
0077|    fpp=-np.where(u<.5,1.,-1.)*wp/(d*(1-d))
0078|    fr=fp/(H*r)
0079|    frr=(fpp/H-fp)/(H*r*r)
0080|    wz0,wz1,wz2=step(np.minimum(z,L-z)/(L*d))
0081|    wz1=wz1*np.where(z<L/2,1.,-1.)/(L*d)
0082|    wz2=wz2/(L*d)**2
0083|    b=A*f*wz0/c
0084|    components=metric(r,V/c,b,A*fr*wz0/c,A*f*wz1/c,A*frr*wz0/c,
0085|                      A*fr*wz1/c,A*f*wz2/c)
0086|    g00,g03,g33=components
0087|    rho=c*c*(g00+2*b*g03+b*b*g33)/(8*np.pi*G)
0088|    dv=2*np.pi*r*wr[:,None]*wz[None,:]
0089|    m_minus=np.sum(dv*np.maximum(-rho,0))
0090|    m_plus=np.sum(dv*np.maximum(rho,0))
0091|    axial=-((A*fr*wz0)**2)/(32*np.pi*G)
0092|    scaled_err=np.max(abs(rho-axial))/np.max(abs(axial))
0093|    return float(m_minus),float(m_plus),float(scaled_err)
0094|
0095|
0096|if __name__=='__main__':
0097|    data=json.loads((OUT/'results.json').read_text())
0098|    rows=json.loads((OUT/'audit.json').read_text())['finite']['rows']
0099|    metric,expr,check=curvature()
0100|    result={'order':['G00','G0z','Gzz'],'expressions':expr,'normal_contraction':check,'tests':[]}
0101|    for ref, row in zip(data['finite'],rows,strict=True):
0102|        d,_,A=row[:3]
0103|        assert d==ref['delta']
0104|        for n in (8,16,32):
0105|            m,mp,err=integrate(metric,data['inputs'],d,A,n)
0106|            rel=abs(m/ref['mass_kg']-1)
0107|            result['tests'].append(dict(delta=d,quadrature_order=n,mass_kg=m,
0108|                positive_mass_kg=mp,max_density_error_over_peak=err,
0109|                relative_mass_error=rel))
0110|            if n==32:
0111|                assert rel<1.e-10 and err<1.e-11 and mp/m<1.e-12
0112|    for n in (8,16,32):
0113|        sub=[row for row in result['tests'] if row['quadrature_order']==n]
0114|        print(n,max(r['relative_mass_error'] for r in sub),
0115|              max(r['max_density_error_over_peak'] for r in sub))
0116|    print(expr,check)
0117|    (OUT/'global-metric.json').write_text(json.dumps(result,indent=2,allow_nan=False))

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–15
SOURCE / core/code/convergence.py
0001|"""Report each variational grid sequence and propagate two calibration models."""
0002|import csv
0003|import json
0004|from pathlib import Path
0005|import numpy as np
0006|from study import clipped
0007|
0008|OUT = Path(__file__).resolve().parents[1] / "evidence"
0009|report = json.loads((OUT / 'results.json').read_text())
0010|ns = (12,24,48,96)
0011|grid = {(v['a'],v['ratio'],v['n']):v for v in report['grid']}
0012|assert len(grid)==len(report['grid'])==48
0013|lines=[]
0014|def sc(value):
0015|    m,e=f"{value:.2e}".split("e")
0016|    return "$"+m+r"\!\times\!10^{"+str(int(e))+"}$"
0017|with (OUT/'convergence.csv').open('w',newline='') as f:
0018|    w=csv.writer(f)
0019|    w.writerow(['R_over_B','cap_ratio'] + [f'error{n}' for n in ns] +
0020|               [f'order{n}_{2*n}' for n in ns[:-1]] + [f'knot_distance{n}' for n in ns])
0021|    for a in (0.,.04,.25,.64):
0022|        for ratio in (1.05,2.,5.):
0023|            k,h,_,cost=clipped(a,ratio)
0024|            rows=[grid[a,ratio,n] for n in ns]
0025|            assert all(abs(v['exact']/cost-1)<1e-12 for v in rows)
0026|            errs=np.abs([v['relative_error'] for v in rows])
0027|            rates=np.log2(errs[:-1]/errs[1:])
0028|            t=np.array(ns)*h/(k*(1-a))
0029|            dist=abs(t-np.rint(t))
0030|            w.writerow([np.sqrt(a),ratio,*errs,*rates,*dist])
0031|            cells=[f'{np.sqrt(a):.1f}',f'{ratio:g}',*(sc(v) for v in errs),
0032|                   *('$'+f'{v:.2f}'+'$' for v in rates)]
0033|            lines.append(' & '.join(cells)+chr(92)*2)
0034|        lines.append(r'\addlinespace[3pt]')
0035|(OUT/'grid-rows.tex').write_text('\n'.join(lines[:-1])+'\n')
0036|
0037|ac=report['acoustic']
0038|D=np.array([[1.,-1.,0.],[.5,-1.,.5]])
0039|# Columns: length, speed of sound, flow speed, combined timing residual.
0040|scaled=np.array(ac['per_setting_grad'])*np.array(ac['per_setting_std'])[None,:]*1.e6
0041|independent=np.sqrt((D**2)@np.sum(scaled**2,axis=1))
0042|shared=np.sqrt(np.sum((D@scaled[:,:2])**2,axis=1)+(D**2)@np.sum(scaled[:,2:]**2,axis=1))
0043|np.testing.assert_allclose(independent,ac['linear_sigma_us'],rtol=1.e-12)
0044|scenarios=dict(contrast_weights=D.tolist(),independent_sd_us=independent.tolist(),
0045|               common_length_sound_speed_sd_us=shared.tolist(),input_sd_si=ac['per_setting_std'])
0046|(OUT/'covariance.json').write_text(json.dumps(scenarios, indent=2, allow_nan=False))
0047|print(scenarios)
SOURCE / core/code/free_mean.py
0001|"""Disk with variable aperture mean. Compare scalar minimization with signed
0002|piecewise-linear programs on the full radial interval. No assumed ramps, signs
0003|or prescribed contact points enter the second calculation.
0004|"""
0005|import json
0006|from pathlib import Path
0007|import math
0008|import numpy as np
0009|from scipy.special import roots_legendre
0010|from scipy.optimize import brentq, minimize_scalar, minimize, linprog
0011|from scipy.integrate import quad
0012|
0013|OUT=Path(__file__).resolve().parents[1]/'evidence'
0014|data=json.loads((OUT/'results.json').read_text())
0015|p=data['inputs']
0016|a=(p['R']/p['B'])**2

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–16
SOURCE / core/code/free_mean.py
0017|H=math.log(p['B']/p['R'])
0018|kc=data['derived']['kcrit']
0019|M=2*p['V']/data['derived']['shift']-1
0020|Pstar=data['derived']['Pscale']
0021|
0022|def piece(l,r,u,v,j):
0023|    # Integral of the jth power of a straight segment against ds/(2s).
0024|    if r<=l: return 0.
0025|    slope=(v-u)/(r-l)
0026|    z=u-slope*l
0027|    if l==0:
0028|        assert u==0
0029|        return v**j/(2*j)
0030|    # Near a zero length segment avoid precision loss from subtracting powers.
0031|    if r-l < .0001*l:
0032|        return quad(lambda x:(u+(v-u)*x)**j/(l+x*(r-l)),0,1)[0]*(r-l)/2
0033|    log=math.log1p((r-l)/l)
0034|    if j==1: return (z*log+v-u)/2
0035|    return (z*z*log+(v-u)*(z+(u+v)/2))/2
0036|
0037|def scalar(k,upper):
0038|    dmax=k*min(a,1-a)
0039|    def inner(d,j=1):
0040|        return piece(max(0.,a-d/k),a,0.,d,j)
0041|    def top(d):
0042|        return (d+k*(1-a))/2
0043|    def outer(d,h,j=1):
0044|        y=min(h,d)
0045|        s=a+(h-y)/k
0046|        t=1-h/k
0047|        return piece(a,s,y,h,j)+piece(s,t,h,h,j)+piece(t,1,h,0.,j)
0048|    def excess(d):
0049|        return outer(d,top(d))-1
0050|    if inner(dmax)>upper-1:
0051|        dmax=brentq(lambda d:inner(d)-(upper-1),0,dmax,xtol=1.e-14)
0052|    if excess(dmax)<=0:
0053|        return dict(feasible=False)
0054|    dmin=0. if excess(0)>=0 else brentq(excess,0,dmax,xtol=1.e-14)
0055|    def height(d):
0056|        if abs(excess(d))<1.e-14: return top(d)
0057|        return brentq(lambda h:outer(d,h)-1.,0,top(d),xtol=1.e-14)
0058|    def value(d):
0059|        return inner(d,2)+outer(d,height(d),2)
0060|    sol=minimize_scalar(value, bounds=(dmin,dmax),method='bounded',options={'xatol':1.e-13})
0061|    assert sol.success
0062|    d=min([sol.x,dmin,dmax],key=value)
0063|    h=height(d)
0064|    assert h>=d-1.e-8 and abs(outer(d,h)-1)<1.e-11 and inner(d)<=upper-1+1.e-10
0065|    def q(s):
0066|        return max(0.,d+k*(s-a)) if s<a else min(h,d+k*(s-a),k*(1-s))
0067|    def moment(l,r,j):
0068|        bends=[x for x in (a-d/k,a,a+(h-d)/k,1-h/k) if l<x<r]
0069|        return quad(lambda s:q(s)**j/(2*s),l,r,points=bends,epsabs=1.e-12)[0]
0070|    assert abs(moment(a,1,1)-1)<1.e-10 and abs(moment(0,1,2)-value(d))<1.e-10
0071|    assert abs(moment(0,a,1)-inner(d))<1.e-10
0072|    return dict(feasible=True,d=d,h=h,centre_over_U=1+inner(d),M_over_M0=H*value(d))
0073|
0074|def grid(k,upper,N):
0075|    # Uniform mesh including the aperture rim. Start with nodal constraints on the weighted
0076|    # primitive and add off-grid constraints at violated interior extrema.
0077|    na=round(a*N)
0078|    assert abs(na/N-a)<1.e-12
0079|    t,w=roots_legendre(12)
0080|    z=(1+t)/2
0081|    nodes=np.linspace(0.,1.,N+1)

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–17
SOURCE / core/code/free_mean.py
0082|    basis=np.eye(N+1)[:,1:-1]
0083|    slope=np.diff(basis,axis=0)
0084|    interp=basis[:-1,None,:]*(1-z)[None,:,None]+basis[1:,None,:]*z[None,:,None]
0085|    W=w[None,:]/(4*N*(nodes[:-1,None]+z[None,:]/N))
0086|    K=np.einsum('ij,ijk,ijl->kl',W,interp,interp,optimize=True)
0087|    cells=np.einsum('ij,ijk->ik',W,interp)
0088|    primitive=np.cumsum(cells[::-1,:],axis=0)[::-1,:][:na+1,:]
0089|    A=np.vstack([slope,-slope,primitive,-primitive])
0090|    b=np.r_[np.full(2*N,k/N),np.full(na+1,upper),-np.ones(na+1)]
0091|    # Find any starting point via linear feasibility, with both signs allowed.
0092|    start=linprog(np.zeros(N-1),A_ub=A,b_ub=b,bounds=(None,None),method='highs')
0093|    if not start.success:
0094|        assert start.status==2
0095|        return dict(N=N,feasible=False)
0096|    x=start.x
0097|    for attempt in range(25):
0098|        opt=minimize(lambda x:(x@K@x,2*K@x),x,jac=True,method='SLSQP',
0099|                     constraints=[dict(type='ineq',fun=lambda x:b-A@x,jac=lambda x:-A)],
0100|                     options={'ftol':1.e-12,'maxiter':1600})
0101|        x=opt.x
0102|        violation=max(0.,float(np.max(A@x-b)))
0103|        assert opt.success and violation<1.e-7,(k,upper,N,opt.message,violation)
0104|        # A piecewise linear q can change sign once per cell. The primitive
0105|        # can only have interior extrema at such zeroes. Re-solve with any
0106|        # violating location imposed as an additional fixed linear constraint.
0107|        q=basis@x
0108|        cuts=[]
0109|        for i in range(1,na):
0110|            if q[i]*q[i+1]>=0: continue
0111|            left,right=nodes[i:i+2]
0112|            s=left+(right-left)*q[i]/(q[i]-q[i+1])
0113|            rightwt=N*((right-s)-left*math.log(right/s))/2
0114|            leftwt=math.log(right/s)/2-rightwt
0115|            row=primitive[i+1]+leftwt*basis[i]+rightwt*basis[i+1]
0116|            val=row@x
0117|            violation=max(violation,val-upper,1-val)
0118|            if val>upper+2.e-9 or val<1-2.e-9: cuts.append(row)
0119|        if attempt==0:
0120|            initial=dict(cost_over_M0=H*opt.fun,peak_violation=float(violation))
0121|        if not cuts: break
0122|        A=np.vstack([A,np.array(cuts),-np.array(cuts)])
0123|        b=np.r_[b,np.full(len(cuts),upper),-np.ones(len(cuts))]
0124|    else: raise ArithmeticError("Unresolved interior extremum")
0125|    return dict(N=N,feasible=True,M_over_M0=H*opt.fun,violation=violation,
0126|                iterations=opt.nit,d=x[na-1],centre_over_U=primitive[0]@x,
0127|                rounds=attempt+1,nodes_only=initial)
0128|
0129|if __name__=='__main__':
0130|    D=(math.log(2)-a)/2 if a<=.5 else (a-1-math.log(a))/2
0131|    C0=math.log(2)/2
0132|    assert C0/D<M
0133|    out=dict(a=a,upper=M,D=D,kappa_free=1/D,kappa_uniform=kc,
0134|             kappa_ray=1/C0,P_free= Pstar/D,P_uniform=Pstar*kc,P_ray=Pstar/C0,
0135|             P_eps_bound_over_Pcrit=1/(6*kc*H**2),cases=[])
0136|    for k,upper in [(4.5,M),(6.,M),(kc,M),(2*kc,M),(5*kc,M),(6.,1.04),(2*kc,1.02)]:
0137|        sol=scalar(k,upper)
0138|        checks=[grid(k,upper,n) for n in (32,64,128)]
0139|        assert all(g['feasible']==sol['feasible'] for g in checks)
0140|        if sol['feasible']:
0141|            for g in checks:
0142|                g['rel_error']=g['M_over_M0']/sol['M_over_M0']-1
0143|            assert abs(checks[-1]['rel_error'])<4.5e-5
0144|        print('k, ceiling, scalar, errors',k,upper,sol,[g.get('rel_error') for g in checks],flush=T
0144+rue)
0145|        out['cases'].append(dict(kappa=k,upper=upper,scalar=sol,grid=checks))

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–18
SOURCE / core/code/free_mean.py
0146|    (OUT/'free-mean.json').write_text(json.dumps(out,indent=2,allow_nan=False))
SOURCE / lab/code/gravity.py
0001|"""Reproduce the two independent calculations for the laboratory note.
0002|No device measurements. A component in Pa equals energy flux divided by c.
0003|"""
0004|from pathlib import Path
0005|import math, json, csv
0006|from scipy.integrate import quad
0007|import numpy as np
0008|from scipy.special import roots_legendre
0009|
0010|OUT=Path(__file__).resolve().parents[1]/'evidence'
0011|OUT.mkdir(exist_ok=True)
0012|c,G=299792458.,6.67430e-11
0013|C=c**3/(16*math.pi*G)
0014|g0=9.80665
0015|V,L,B,R,p=1.,40.,20.,10.,.5
0016|beta2=(V/c)**2
0017|eta=p*beta2
0018|U=V*p*(1-beta2)/((1-eta)*(1+math.sqrt((1-p)/(1-eta))))
0019|M0=L*U*U/(16*G*math.log(B/R))
0020|advance=eta*2*L/(c*math.sqrt(1-beta2))
0021|
0022|def integrate(f):
0023|    return quad(f,R,B,points=[B/math.sqrt(2)],epsabs=1e-12,epsrel=1e-12)[0]
0024|
0025|def envelope(r):
0026|    return min(r/2,(B*B-r*r)/(2*r))
0027|
0028|def average(r,j):
0029|    m=envelope(r)
0030|    if j=='axial': return m
0031|    d=min(L/2,m)
0032|    base=(d*d+(L-2*d)*m)/L
0033|    if j=='rectangular': return base
0034|    if j=='line': return base-d**4/(16*L*r*r)
0035|    if j=='parabola':return base-d**4/(12*L*r*r)-d**6/(90*L*r**4)
0036|    raise ValueError(j)
0037|
0038|def pathcheck():
0039|    # Dimensionless depth u=d/r, t=lambda*d. Directly integrate trial path.
0040|    s,w=roots_legendre(64)
0041|    t=(s+1)/2;w=w/2
0042|    for u in np.linspace(.001,.5,200):
0043|        y=1-u*u*(t-t*t/2)
0044|        slope=u*(1-t)
0045|        exact=w@(y*np.sqrt(1+slope**2))
0046|        approx=w@(y*(1+slope**2/2))
0047|        assert abs(approx-(1-u*u/6-u**4/30))<1e-14 and exact<=approx+2e-15
0048|    # Second computation, independent of the closed axial average.
0049|    def direct(r):
0050|        m=envelope(r);d=min(L/2,m)
0051|        def poly(z):
0052|            rho=1-(z/r)**2*(t-t*t/2)
0053|            return z*(w@(rho*(1+((1-t)*z/r)**2/2)))
0054|        return 2/L*(quad(poly,0,d)[0]+m*(L/2-d))
0055|    assert abs(integrate(direct)-integrate(lambda r:average(r,'parabola')))<1e-11
0056|
0057|def abba(values):
0058|    return float(np.array([1.,-1.,-1.,1.])@values)/4
0059|
0060|def clocks():
0061|    s=g0/c**2
0062|    expected=[s,-s,-s,s]

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–19
SOURCE / lab/code/gravity.py
0063|    obs=np.array(expected)+3e-16+np.arange(4)*2e-17
0064|    null=obs-expected
0065|    bias=3e-17
0066|    assert abs(abba(obs)-s)<1e-30 and abs(abba(null))<1e-30
0067|    assert abs(abba(obs+np.sign(expected)*bias)-s-bias)<1e-30
0068|    secday=86400
0069|    with (OUT/'example-clock-synthetic.csv').open('w',newline='') as f:
0070|        writer=csv.writer(f)
0071|        writer.writerow(['block','phase','dz_m','y_log_A_over_B','standard_error','origin'])
0072|        for name,data in [('height',obs),('sham',null),('biased',obs+np.sign(expected)*bias)]:
0073|            for j,(sign,val) in enumerate(zip([1,-1,-1,1],data)):
0074|                writer.writerow([name,j+1,0 if name=='sham' else sign,format(val,'.16g'),2e-17,'SYN
0074+THETIC'])
0075|    return dict(frac_per_m=s,seconds_per_day_per_m=s*secday,
0076|                observed_synthetic=abba(obs),sham_synthetic=abba(null),
0077|                biased_synthetic=abba(obs+np.sign(expected)*bias),
0078|                publication_check_zheng_2023=dict(measured_per_cm=-12.4e-19,standard_stat=.7e-19,
0079|                standard_syst=2.5e-19,predicted_per_cm=-10.9e-19,
0080|                standardized_abs_difference=1.5/math.hypot(.7,2.5)))
0081|
0082|if __name__=='__main__':
0083|    pathcheck()
0084|    bounds={}
0085|    for kind in ['axial','rectangular','line','parabola']:
0086|        D=integrate(lambda r:average(r,kind))
0087|        bounds[kind]={'D_m2':D,'necessary_strict_floor_Pa':C*U/D}
0088|    assert abs(bounds['axial']['necessary_strict_floor_Pa']/5.308207069770047e31-1)<1e-12
0089|    panel=dict(U_m_s=U,M0_kg=M0,energy_magnitude_J=M0*c*c,delta_t_s=advance,
0090|               C=C,bounds=bounds,clocks=clocks())
0091|    with (OUT/'scale.csv').open('w',newline='') as out:
0092|        wr=csv.writer(out)
0093|        wr.writerow(['length_scale','L_m','R_m','B_m','fixed_eta_timing_s','fixed_eta_M0_kg','fixed
0093+_eta_full_flux_floor_Pa'])
0094|        for factor in [1,.1,.01,.001]:
0095|            wr.writerow([factor,L*factor,R*factor,B*factor,advance*factor,M0*factor,
0096|                         bounds['parabola']['necessary_strict_floor_Pa']/factor**2])
0097|    (OUT/'gravity.json').write_text(json.dumps(panel,indent=2,allow_nan=False)+'\n')
0098|    print(json.dumps(panel,indent=2))
SOURCE / lab/code/clock_readout.py
0001|"""One equally spaced, settled ABBA block per identifier. Reads signed
0002|log(f_A/f_B) ratios, reports the height-odd contrast and statistical noise.
0003|The uncertainty is conditional upon independent equal-duration phase means.
0004|"""
0005|import csv,json,sys,math
0006|from pathlib import Path
0007|import numpy as np
0008|from gravity import OUT,g0,c
0009|
0010|def analyze(path):
0011|    blocks={}
0012|    for row in csv.DictReader(Path(path).open()):
0013|        blocks.setdefault(row['block'],[]).append(row)
0014|    if not blocks:raise ValueError('No measurements')
0015|    result=[]
0016|    w=np.array([1.,-1.,-1.,1.])/4
0017|    for name,rows in blocks.items():
0018|        rows=sorted(rows,key=lambda r:int(r['phase']))
0019|        assert [int(r['phase']) for r in rows]==[1,2,3,4], 'Need four phases with indices 1 to 4'
0020|        dz,y,err=[np.array([float(r[k]) for r in rows]) for k in ('dz_m','y_log_A_over_B','standard
0020+_error')]
0021|        assert np.isfinite([dz,y,err]).all() and (err>0).all() and len(set(r['origin'] for r in row
0021+s))==1
0022|        assert np.all(dz==0.) or (dz[0]>0 and np.allclose(dz,w*4*dz[0],rtol=0,atol=.0005)), 'Check 
0022+height sequence'

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–20
SOURCE / lab/code/clock_readout.py
0023|        obs=float(w@y)
0024|        unc=float(np.linalg.norm(w*err))
0025|        pred=float(g0*(w@dz)/c**2)
0026|        result.append(dict(block=name,origin=rows[0]['origin'],signed_contrast=obs,
0027|                      noise_only=unc,reference_g0_prediction=pred,residual=obs-pred))
0028|    return result
0029|
0030|if __name__=='__main__':
0031|    data=analyze(sys.argv[1] if len(sys.argv)>1 else OUT/'example-clock-synthetic.csv')
0032|    print(json.dumps(data,indent=2))
0033|    if len(sys.argv)==1:
0034|        assert abs(data[0]['residual'])<1e-30 and abs(data[1]['residual'])<1e-30
0035|        assert math.isclose(data[2]['residual'],3.e-17,rel_tol=1.e-10)
0036|        (OUT/'example-clock-output.json').write_text(json.dumps(data,indent=2)+'\n')
SOURCE / lab/code/loop.py
0001|"""One-clock comparison and a distinct instrument calibration.
0002|A zero or reversed signal during a calibration is not a measurement of a shift.
0003|"""
0004|from pathlib import Path
0005|import math, json, csv, sys
0006|import numpy as np
0007|from decimal import Decimal as D, localcontext
0008|from gravity import c, V, L, eta, U, beta2, advance, OUT
0009|wave=1.55e-6
0010|area=10.
0011|beta=V/c
0012|ref=2*L/c/math.sqrt(1-beta2)
0013|# Rationalized to cover very small eta.
0014|lag=ref*(eta*(1+beta2-eta))/(beta+math.sqrt((1-eta)*(beta2-eta)))
0015|rate=lag*c*c/(4*area)
0016|gain=8*math.pi*area/(wave*c)
0017|phase=gain*rate
0018|def exact_limit():
0019|    with localcontext() as ctx:
0020|        ctx.prec=70
0021|        b=D(1)/D(299792458)
0022|        eps=b*b/2
0023|        g=1/(1-b*b).sqrt()
0024|        # Constant interior u=U gives the limit, not a C2 compact field.
0025|        u=1-((1-eps*D(299792458)**2)/(1-eps)).sqrt()
0026|        A,B=[D(40)/(D(299792458)+s*(u-1)) for s in (1,-1)]
0027|        a0,b0=[D(40)/(D(299792458)-s) for s in (1,-1)]
0028|        direct=(a0-b0-(A-B))/g
0029|        assert abs(direct/D(str(lag))-1)<D('1e-14')
0030|        assert abs(1-(A+B)/(a0+b0)-eps)<D('1e-63')
0031|        return str(direct)
0032|def test_inequality():
0033|    rng=np.random.default_rng(970)
0034|    gaps=[]
0035|    for b in [.05,.4,.85,.98]:
0036|        for _ in range(600):
0037|            # c=L=1. Each segment has a timelike comoving shift vector.
0038|            vel=rng.uniform(-.90,.90,25)*b
0039|            vtrans=rng.uniform(-.24,.24,25)*b
0040|            vel[[0,-1]]=-b;vtrans[[0,-1]]=0
0041|            d=np.sqrt(1-vtrans*vtrans)
0042|            A=np.mean(1/(d+vel));B=np.mean(1/(d-vel));s0=2/(1-b*b)
0043|            e=1-(A+B)/s0
0044|            assert 0<e<b*b
0045|            observed=abs(b-(A-B)/s0)
0046|            required=b-math.sqrt((1-e)*(b*b-e))
0047|            gaps.append(observed-required)
0048|    assert min(gaps)>0
0049|    return dict(cases=len(gaps),minimum_dimensionless_slack=float(min(gaps)))

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–21
SOURCE / lab/code/loop.py
0050|def write_synthetic():
0051|    # Keep phase data and independent encoder truth in separate files.
0052|    rng=np.random.default_rng(5677)
0053|    values=[];encoder=[]
0054|    for i,frac in enumerate([0.,.5,1.],1):
0055|        for j,sign in enumerate([1,-1,-1,1],1):
0056|            t=(i-1)*4+j
0057|            phi=phase*frac*sign+.003+.0004*t+rng.normal(0,.0003)
0058|            values.append([i,j,t,phi,'SYNTHETIC'])
0059|            encoder.append([i,j,sign*frac*rate,'SYNTHETIC'])
0060|    for filename,columns,series in [('loop-phase-synthetic.csv',['block','phase','time_index','phi_
0060+rad','origin'],values),
0061|                        ('loop-encoder-synthetic.csv',['block','phase','encoder_rad_s','origin'],en
0061+coder)]:
0062|        with (OUT/filename).open('w',newline='') as f:
0063|            w=csv.writer(f);w.writerow(columns);w.writerows(series)
0064|def analyze(phasefile,encoderfile):
0065|    def keyed(file):
0066|        seq=list(csv.DictReader(Path(file).open()))
0067|        d={(r['block'],int(r['phase'])):r for r in seq}
0068|        if len(seq)!=len(d) or not seq: raise ValueError('Phase labels must be unique within each b
0068+lock')
0069|        return d
0070|    phase_data=keyed(phasefile); truth=keyed(encoderfile)
0071|    if phase_data.keys()!=truth.keys():raise ValueError('Mismatched block and phase identifiers')
0072|    rows=[]
0073|    for b in sorted({k[0] for k in phase_data}):
0074|        keys=sorted(k for k in phase_data if k[0]==b)
0075|        if [k[1] for k in keys]!=[1,2,3,4]:raise ValueError('Require a full ABBA block')
0076|        times=[float(phase_data[k]['time_index']) for k in keys]
0077|        if not (np.all(np.diff(times)>0) and np.allclose(np.diff(times),times[1]-times[0],rtol=1.e-
0077+6,atol=0.)):
0078|            raise ValueError('Require equally spaced settled windows')
0079|        w=np.array([.25,-.25,-.25,.25])
0080|        obs=float(w@[float(phase_data[k]['phi_rad']) for k in keys])
0081|        speed=float(w@[float(truth[k]['encoder_rad_s']) for k in keys])
0082|        assert all(math.isfinite(x) for x in [obs,speed])
0083|        expected=gain*speed
0084|        rows.append(dict(block=b,origin=sorted(set([phase_data[k]['origin'] for k in keys]+[truth[k
0084+]['origin'] for k in keys])),
0085|          phase_contrast_rad=obs,signed_rate_rad_s=speed,expected_rad=expected,
0086|          residual_rad=obs-expected,lag_equivalent_s=obs*wave/(2*math.pi*c)))
0087|    return rows
0088|if __name__=='__main__':
0089|    if len(sys.argv)==3:
0090|        print(json.dumps(analyze(*sys.argv[1:]),indent=2))
0091|    elif len(sys.argv)==1:
0092|        write_synthetic()
0093|        result=dict(conditional_L_s=lag,limiting_direct_70_digit_s=exact_limit(),ratio=lag/advance,
0094|          optical_phase_rad=phase,area_m2=area,lambda_m=wave,rate_rad_s=rate,rate_deg_s=math.degree
0094+s(rate),
0095|          gain_s=gain,sample_checks=test_inequality(),
0096|          synthetic_only=analyze(OUT/'loop-phase-synthetic.csv',OUT/'loop-encoder-synthetic.csv'))
0097|        print(json.dumps(result,indent=2))
0098|        (OUT/'loop.json').write_text(json.dumps(result,indent=2,allow_nan=False)+'\n')
0099|    else: raise SystemExit('Pass the phase and encoder CSV paths, or neither.')

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–22
SOURCE / lab/code/balance.py
0001|"""Static Cavendish control. Ideal uniform non-overlapping spheres. No measurements.
0002|Input CSV must contain four settled, equally spaced window means per block.
0003|Angles are zero-subtracted using a separately calibrated optical lever.
0004|"""
0005|import csv,math,json,sys
0006|from pathlib import Path
0007|import numpy as np
0008|from scipy.optimize import brentq
0009|from gravity import OUT,G,c
0010|# Design assumptions only. Replace with measured values for the local instrument.
0011|m,M,a,k,lever=.020,1.,.10,1.e-7,1.
0012|def torque(theta,d,side=1.,mass=M):
0013|    # Vertical component of the sum of all four r x F terms.
0014|    total=0.
0015|    for i in [-1,1]:
0016|        x=i*a*math.cos(theta);y=i*a*math.sin(theta)
0017|        for j in [-1,1]:
0018|            dx=j*a-x;dy=j*side*d-y
0019|            total+=G*m*mass*(x*dy-y*dx)/math.hypot(dx,dy)**3
0020|    return total
0021|
0022|def solve(d,side=1.,mass=M):
0023|    assert d>=.05 and mass>=0
0024|    f=lambda t:k*t-torque(t,d,side,mass)
0025|    angle=brentq(f,-.01,.01,xtol=1.e-16)
0026|    slope=(f(angle+1.e-8)-f(angle-1.e-8))/2.e-8
0027|    assert slope>0 and abs(f(angle))<1.e-19
0028|    return angle
0029|
0030|def design(d):
0031|    tau=2*G*m*M*a*(1/d**2-d/(4*a*a+d*d)**1.5)
0032|    assert math.isclose(torque(0,d),tau,rel_tol=1.e-14)
0033|    ang=solve(d)
0034|    assert math.isclose(solve(d,-1.),-ang,rel_tol=1.e-11)
0035|    assert math.isclose(solve(d,1.,0),0,abs_tol=1.e-16)
0036|    return dict(d_m=d,zero_angle_torque_Nm=tau,one_side_rad=ang,
0037|         one_side_spot_mm=1e3*lever*math.tan(2*ang),
0038|         local_log_slope=(solve(d+.00001)-solve(d-.00001))*d/(ang*.00002))
0039|def source_timing(d,length=.4):
0040|    # First-order static, weak gravity. Test spheres removed. Fixed proper path length.
0041|    # Reference clock at (a,0,0), guide rises along +z. Contributions from both sources.
0042|    from scipy.integrate import quad
0043|    radii=[d,math.hypot(2*a,d)]
0044|    frac=G*M/c**2*sum(1/b-math.asinh(length/b)/length for b in radii)
0045|    # Integrate the lapse difference directly and reverse the integration direction.
0046|    def diff(s):
0047|        return G*M/c**2*sum(1/b-1/math.hypot(b,s) for b in radii)
0048|    fwd=quad(diff,0,length,epsabs=1.e-43,epsrel=2.e-13)[0]/length
0049|    rev=quad(lambda z:diff(length-z),0,length,epsabs=1.e-43,epsrel=2.e-13)[0]/length
0050|    assert abs(frac-fwd)<abs(frac)*1.e-12 and abs(fwd-rev)<abs(frac)*1.e-12
0051|    return dict(d_m=d,length_m=length,fractional_advance=frac,advance_s=2*length/c*frac)
0052|
0053|def examples():
0054|    header=['origin','block','phase','time_s','d_m','side','mass_kg_each','spot_mm']
0055|    rows=[]
0056|    for label,d,mass in [('near',.060,1.),('far',.090,1.),('empty',.060,0.),('sham_bias',.060,0.)]:
0057|        for j,s in enumerate([1,-1,-1,1]):
0058|            theta=solve(d,s,mass)+.00003+j*2e-6
0059|            if label=='sham_bias':theta+=s*.00015
0060|            rows.append(['SYNTHETIC',label,j+1,j*7200,d,s,mass,1000*lever*math.tan(2*theta)])
0061|    file=OUT/'balance-synthetic.csv'
0062|    with file.open('w',newline='') as f:
0063|        out=csv.writer(f);out.writerow(header);out.writerows(rows)
0064|    return file
0065|

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–23
SOURCE / lab/code/balance.py
0066|def read(file):
0067|    blocks={}
0068|    with Path(file).open() as f:
0069|        for row in csv.DictReader(f):blocks.setdefault(row['block'],[]).append(row)
0070|    if not blocks:raise ValueError("Empty file")
0071|    results=[]
0072|    for label,rows in blocks.items():
0073|        rows=sorted(rows,key=lambda x:int(x['phase']))
0074|        assert [int(r['phase']) for r in rows]==[1,2,3,4]
0075|        assert len({r['origin'] for r in rows})==1
0076|        t,d,s,mass,x=[np.array([float(r[key]) for r in rows]) for key in ('time_s','d_m','side','ma
0076+ss_kg_each','spot_mm')]
0077|        assert np.isfinite([t,d,s,mass,x]).all() and (np.diff(t)>0).all() and np.allclose(np.diff(t
0077+),t[1]-t[0],rtol=.0001)
0078|        assert np.array_equal(s,[1,-1,-1,1]) or np.array_equal(s,[-1,1,1,-1])
0079|        assert len(set(mass))==1 and len(set(d))==1
0080|        pred=solve(d[0],1.,mass[0]);obs=float(s@np.arctan(x/(lever*1000))/8)
0081|        results.append(dict(origin=rows[0]['origin'],block=label,predicted_rad=pred,
0082|                observed_contrast_rad=obs,residual_rad=obs-pred))
0083|    return results
0084|
0085|if __name__=='__main__':
0086|    if len(sys.argv)==2:
0087|        print(json.dumps(read(sys.argv[1]),indent=2))
0088|    elif len(sys.argv)==1:
0089|        near,far=map(design,[.06,.09])
0090|        ratio=far['one_side_rad']/near['one_side_rad']
0091|        field=G*M*(1/.06-1/.09 + 1/math.hypot(2*a,.06)-1/math.hypot(2*a,.09))/c**2
0092|        tests=read(examples())
0093|        assert all(abs(t['residual_rad'])<1.e-14 for t in tests[:3])
0094|        assert abs(tests[3]['residual_rad'])>.1*near['one_side_rad']
0095|        tn,tf=source_timing(.060),source_timing(.090)
0096|        out=dict(static_clock_check=dict(near=tn,far=tf,near_minus_far_s=tn['advance_s']-tf['advanc
0096+e_s'],
0097|                    near_minus_far_fraction=tn['fractional_advance']-tf['fractional_advance']),
0098|           assumption='two spherical sources and two test spheres in an ideal static balance',
0099|           near=near,far=far,far_to_near=ratio,point_mass_period_s=2*math.pi*math.sqrt(2*m*a*a/k),
0100|           fractional_potential_change_at_fixed_x_a_y_0=field,synthetic_only=tests)
0101|        print(json.dumps(out,indent=2))
0102|        (OUT/'balance.json').write_text(json.dumps(out,indent=2)+'\n')
0103|    else:raise SystemExit('Pass a CSV path, or none for synthetic checks.')
SOURCE / lab/code/bench.py
0001|"""Feed bus and local shunt experiment. Python 3, numpy, scipy.
0002|Tests compare three approaches:
0003|* an imposed electrical circuit solved by nonlinear nodal current balance
0004|* an independent constrained solve with all two-sided adjacent differences
0005|* the clipped expression for the ideal solution.
0006|The shunt model is an illustrative, static, piecewise-linear surrogate only.
0007|"""
0008|import numpy as np
0009|from pathlib import Path
0010|from scipy.optimize import minimize, brentq
0011|import csv, json
0012|from itertools import product
0013|ROOT=Path(__file__).resolve().parents[1]
0014|OUT=ROOT/'evidence'
0015|OUT.mkdir(exist_ok=True)
0016|parts=[[2000,75],[2700,36],[3300,100],[3900,160],[4700,22],[5100,270,13],[5600,430,15],[6200,510]]
0017|R=np.array(list(map(sum,parts)),float)
0018|R0=330.
0019|ds=.75/8
0020|b=.5*np.diff(np.log(np.linspace(.25,1,9)))
0021|kcrit=2/(.25*np.log(.25)-1.25*np.log(.625))
0022|kappas=[2*kcrit,10.,9.,10.6]

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–24
SOURCE / lab/code/bench.py
0023|target=lambda k: 2.45/(k*ds)
0024|# Node order 1..8. Row i is the voltage on its outward shunt.
0025|D=np.eye(8)
0026|for i in [1,2,3,4,5,6]:D[i,i-1 if i<=3 else i+1]=-1
0027|count=np.array([1.,2.,2.,2.,2.,2.,2.,1.])
0028|cap=1.225*count
0029|limits=np.linalg.solve(D,cap)
0030|K=np.diff(np.eye(8),axis=0)
0031|stops=8.2
0032|def ideal(k,weights):
0033|    t=target(k)
0034|    if weights@np.minimum(limits,stops)<t:raise ValueError("unreachable from this supply")
0035|    h=brentq(lambda x:weights@np.minimum(limits,x)-t,0,stops)
0036|    return h,np.minimum(limits,h)
0037|
0038|def independent(k,w):
0039|    # No prescribed saturation, signs, monotonicity or midpoint symmetry.
0040|    t=target(k)
0041|    A=np.vstack([np.eye(8)[0],K,np.eye(8)[-1]])
0042|    lim=np.r_[1.225,np.full(7,2.45),1.225]
0043|    z=minimize(lambda x:(w@(x*x),2*w*x),np.ones(8)*t/w.sum(),jac=True,method="SLSQP",
0044|               constraints=[dict(type='eq',fun=lambda x:w@x-t,jac=lambda x:w),
0045|                    dict(type='ineq',fun=lambda x:np.r_[lim-A@x,lim+A@x],jac=lambda x:np.vstack([-A
0045+,A]))],
0046|               options=dict(ftol=5.e-13,maxiter=1000))
0047|    assert z.success and abs(w@z.x-t)<1.e-10 and max(abs(A@z.x)-lim)<1.e-8
0048|    return z.x
0049|
0050|def dc(k,r=R,knees=cap,rd=2.,off=2.e6,broken=None,meter=None):
0051|    """Solve idealized non-ideal local KCL with all active sets, no clipped profile.
0052|    A shunt string at drop u carries u/(n*off)+max(u-knee,0)/(n*rd).
0053|    The sum target fixes H as a further unknown. Set broken to a zero-based edge
0054|    to open a link, meter to a node to add 10 Mohm from that node to ground.
0055|    This is a linear complementarity calculation in the intended operating region.
0056|    """
0057|    t=target(k)
0058|    g=1/r
0059|    w=R0*g
0060|    gload=np.zeros(8)
0061|    if meter is not None:gload[meter]=1.e-7
0062|    connect=np.ones(8)
0063|    if broken is not None: connect[broken]=0.
0064|    # Start with all shunts open to dynamic conduction. Iterate active sets.
0065|    # Exhaustion below handles any cycling.
0066|    def trial(active):
0067|        act=connect*active/(rd*count)
0068|        leak=connect/(off*count)
0069|        A=np.diag(g+gload)+D.T@np.diag(act+leak)@D
0070|        lhs=np.zeros((9,9));lhs[:8,:8]=A;lhs[:8,-1]=-g;lhs[-1,:8]=w
0071|        z=np.linalg.solve(lhs,np.r_[D.T@(act*knees),t])
0072|        h=float(z[-1]);v=z[:8];u=D@v
0073|        new=(u>knees)*connect
0074|        cur=u*leak+np.maximum(u-knees,0)/(rd*count)*connect
0075|        residual=(h-v)*g-gload*v-D.T@cur
0076|        return new,h,v,cur,residual
0077|    state=np.zeros(8)
0078|    seen=set()
0079|    for _ in range(32):
0080|        seen.add(tuple(state))
0081|        nxt,h,v,cur,res=trial(state)
0082|        if tuple(nxt)==tuple(state):break
0083|        if tuple(nxt) in seen:
0084|            for a in product([0.,1.],repeat=8):
0085|                nxt,h,v,cur,res=trial(np.array(a))
0086|                if tuple(nxt)==a:break

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–25
SOURCE / lab/code/bench.py
0087|            else:raise ValueError('active set failed')
0088|            break
0089|        state=nxt
0090|    assert max(abs(res))<1e-10 and abs(w@v-t)<1e-10
0091|    assert np.min(D@v)>-.015, "reverse current outside surrogate"
0092|    return h,v,cur,float(max(abs(res)))
0093|
0094|def metrics(h,v,w,k):
0095|    t=target(k);q=v/t
0096|    return dict(S=float(w@q),J=float(w@(q*q)),heat_mW=float(1e3*w@((h-v)**2)/R0))
0097|def write(path,rows):
0098|    with path.open('w',newline='') as f:
0099|        out=csv.DictWriter(f,fieldnames=rows[0].keys());out.writeheader();out.writerows(rows)
0100|if __name__=='__main__':
0101|    tests=[];trials=[]
0102|    for i,k in enumerate(kappas):
0103|        t=target(k)
0104|        w=R0/R
0105|        h0,v0=ideal(k,w); exact_h,exact_v=ideal(k,b)
0106|        opt=independent(k,w);opt0=independent(k,b)
0107|        gap=float(max(max(abs(opt-v0)),max(abs(opt0-exact_v))))
0108|        assert gap<5e-6
0109|        h,v,cur,res=dc(k)
0110|        active=np.linalg.solve(D.T,(h0-v0)/R)>1.e-8
0111|        Imin=float(min(cur[active])*1e6)
0112|        assert Imin>100 and max(cur)<.008 and 0<h<stops and max(abs(v-v0))<.035
0113|        tests.append(dict(kappa=k,target_V=t,ideal_H_V=h0,ideal_nodes_V=v0.tolist(),
0114|          exact_log_weights_H_V=exact_h,ideal_J=metrics(h0,v0,w,k)['J'],
0115|          log_weights_J=metrics(exact_h,exact_v,b,k)['J'],qp_max_error_V=gap,
0116|          model_H_V=h,model_nodes_V=v.tolist(),model_edge_current_mA=(1000*cur).tolist(),
0117|          model_total_current_mA=1000*float(sum((h-v)/R)),model_min_active_uA=Imin,
0118|          model_J=metrics(h,v,w,k)['J'],model_heat_mW=metrics(h,v,w,k)['heat_mW'],
0119|          peak_error_mV=1000*float(max(abs(v-v0))),kcl_error_A=res))
0120|        for j in range(8):
0121|            trials.append(dict(kappa=k,target_V=t,node=j+1,series_ohm='+'.join(map(str,parts[j])),
0122|              R_ohm=R[j],ideal_V=v0[j],model_V=v[j],model_feed_mA=1000*(h-v[j])/R[j],
0123|              model_outward_mA=cur[j]*1000))
0124|    control=dc(10.,broken=1)
0125|    assert control[1][1]-control[1][0]>2.5
0126|    # Compare clipping against independent two-sided QPs on perturbed weights.
0127|    rng=np.random.default_rng(59122)
0128|    errs=[]
0129|    for _ in range(32):
0130|        w=R0/R*rng.uniform(.98,1.02,8)
0131|        k=rng.choice(kappas[:2])
0132|        errs.append(float(max(abs(ideal(k,w)[1]-independent(k,w)))))
0133|    assert max(errs)<1e-5
0134|    # Measured-weight stress study. Draws are sensitivity cases, not probabilities.
0135|    stress=[]
0136|    for k in kappas:
0137|        rows=[]
0138|        for i in range(512):
0139|            r=R*rng.uniform(.999,1.001,8)
0140|            knees=cap+np.array([sum(rng.uniform(-.0012,.0012,int(n))) for n in count])
0141|            rd=rng.uniform(.75,2.,8)
0142|            off=10**rng.uniform(6.,8.,8)
0143|            h,v,cur,_=dc(k,r,knees,rd,off,meter=i%8)
0144|            h0,v0=ideal(k,R0/r)
0145|            active=np.linalg.solve(D.T,(h0-v0)/r)>1.e-8
0146|            rows.append([max(abs(v-v0))*1e3,min(cur[active])*1e6,max(cur)*1e3,max((h-v)**2/r)*1e3,h
0146+])
0147|        x=np.array(rows)
0148|        stress.append(dict(kappa=k,n=len(rows),max_node_diff_mV=float(max(x[:,0])),min_active_uA=fl
0148+oat(min(x[:,1])),

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–26
SOURCE / lab/code/bench.py
0149|                        max_single_shunt_mA=float(max(x[:,2])),max_feed_mW=float(max(x[:,3])),max_b
0149+us_V=float(max(x[:,4]))))
0150|    out=dict(illustration_only=True,cases=tests,extra_QP_max_error_V=max(errs),stress=stress,
0151|        open_link_control_at_10=dict(H=control[0],nodes_V=control[1].tolist(),
0152|            violation_V=float(control[1][1]-control[1][0]-2.45)))
0153|    (OUT/'bench.json').write_text(json.dumps(out,indent=2,allow_nan=False)+'\n')
0154|    write(OUT/'node-predictions.csv',trials)
0155|    for row in tests:print([row[i] for i in ['kappa','target_V','ideal_H_V','model_H_V','model_min_
0155+active_uA','model_total_current_mA','peak_error_mV','model_J']])
0156|    print(stress)
0157|    print(max(errs),out['open_link_control_at_10'])
SOURCE / lab/code/wiring.py
0001|"""Generate wiring and a behavioral netlist, not a manufacturer's device model."""
0002|from bench import *
0003|hw=ROOT/'hardware';hw.mkdir(exist_ok=True)
0004|links=[(1,0),(2,1),(3,2),(4,3),(5,6),(6,7),(7,8),(8,0)]
0005|rows=[]
0006|spice=['* Eight node passive projection. Illustrative shunts only.','* No negative supplies. Run th
0006+e DC sweep and read sumscaled versus h.',
0007|       'Vbus h 0 DC 0','.subckt REF k a','Rleak k a 2meg','Breg k a I={max(V(k,a)-1.225,0)/2}', '.e
0007+nds REF']
0008|def name(n):
0009|    return '0' if n==0 else 'n'+str(n)
0010|for j,items in enumerate(parts,1):
0011|    rows.append(dict(part='R'+str(j),kind='series resistance (ohms)',start='h',finish=name(j),value
0011+=' + '.join(map(str,items))))
0012|    spice.append(f'R{j} h n{j} {sum(items)}')
0013|n=0
0014|for j,k in links:
0015|    nodes=[name(j)]+([f'p{j}'] if k else [])+[name(k)]
0016|    for start,finish in zip(nodes,nodes[1:]):
0017|        n+=1
0018|        rows.append(dict(part='D'+str(n),kind='LM4041-N fixed, start K, finish A',start=start,finis
0018+h=finish,value='1.225 V'))
0019|        spice.append(f'X{n} {start} {finish} REF')
0020|assert n==14
0021|write(hw/'connections.csv',rows)
0022|spice+=['Bsum sumscaled 0 V={'+'+'.join(f'330*V(n{i+1})/{int(r)}' for i,r in enumerate(R))+'}',
0023|        '.dc Vbus 0 8.2 0.005','.print dc v(h) v(sumscaled) v(n1) v(n2) v(n3) v(n4) v(n5) v(n6) v(n
0023+7) v(n8)','.end']
0024|(hw/'projection.cir').write_text('\n'.join(spice)+'\n')
0025|with (hw/'bench-log.csv').open('w',newline='') as f:
0026|    csv.writer(f).writerow(['run','origin','board','operator','kappa','h_V']+[f'R{i}_ohm' for i in 
0026+range(1,9)]+[f'V{i}_V' for i in range(1,9)]+['current_mA','temperature_C','notes'])
SOURCE / lab/code/test_wiring.py
0001|"""Reconstruct the physical junctions from the wiring list, with one device per row.
0002|Solve the 14 individual shunts and the supply normalization as one DC system.
0003|Cross-check this wiring against the behavioral netlist and reduced model.
0004|"""
0005|from pathlib import Path
0006|import numpy as np
0007|import csv,json
0008|root=Path(__file__).resolve().parents[1]
0009|parts=list(csv.DictReader((root/'hardware/connections.csv').open()))
0010|nets=(root/'hardware/projection.cir').read_text().splitlines()
0011|resistors=[r for r in parts if r['part'].startswith('R')]
0012|shunts=[r for r in parts if r['part'].startswith('D')]
0013|assert len(resistors)==8 and len(shunts)==14
0014|names=['n'+str(j) for j in range(1,9)]+['p'+str(j) for j in range(2,8)]
0015|assert len(set(r['part'] for r in parts))==22
0016|res=np.zeros(8)
0017|for j,r in enumerate(resistors):
0018|    res[j]=sum(float(v) for v in r['value'].split('+'))

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–27
SOURCE / lab/code/test_wiring.py
0019|    assert r['start']=='h' and r['finish']==names[j]
0020|    assert f"R{j+1} h {names[j]} {int(res[j])}" in nets
0021|A=np.zeros((14,14))
0022|for j,r in enumerate(shunts):
0023|    x,y=r['start'],r['finish']
0024|    assert f"X{j+1} {x} {y} REF" in nets
0025|    A[j,names.index(x)]=1
0026|    if y!='0':A[j,names.index(y)]=-1
0027|assert np.linalg.matrix_rank(A)==14
0028|
0029|def solve(k,broken=False):
0030|    # The midpoint of a fully disconnected string floats. Open one end only.
0031|    connected=np.ones(14)
0032|    if broken:connected[1]=0.
0033|    B=np.diag(np.r_[1/res,np.zeros(6)])
0034|    active=np.zeros(14)
0035|    for it in range(45):
0036|        ge=connected*(1/2e6+active/2)
0037|        J=B+A.T@np.diag(ge)@A
0038|        big=np.zeros((15,15));big[:14,:14]=J;big[:8,14]=-1/res;big[14,:8]=330/res
0039|        rhs=np.r_[A.T@(connected*active*1.225/2),2.45/(.09375*k)]
0040|        z=np.linalg.solve(big,rhs)
0041|        u=A@z[:14]
0042|        update=(u>1.225)*connected
0043|        if np.array_equal(update,active):break
0044|        active=update
0045|    else: raise ValueError('failed to settle')
0046|    I=connected*(u/2e6+np.maximum(0,u-1.225)/2)
0047|    feed=(z[14]-z[:8])/res
0048|    err=max(abs(np.r_[feed,np.zeros(6)]-A.T@I))
0049|    assert err<1.e-10
0050|    assert abs(z[14]*feed.sum()-u@I-np.dot(feed**2,res))<1.e-10
0051|    return np.r_[z[:8],z[14]],float(err)
0052|if __name__=='__main__':
0053|    data=json.loads((root/'evidence/bench.json').read_text())
0054|    diffs=[];errs=[]
0055|    for row in data['cases']:
0056|        v,e=solve(row['kappa'])
0057|        diffs.append(float(max(abs(v-np.r_[row['model_nodes_V'],row['model_H_V']]))));errs.append(e
0057+)
0058|    v,e=solve(10,True)
0059|    row=data['open_link_control_at_10']
0060|    diffs.append(float(max(abs(v-np.r_[row['nodes_V'],row['H']]))));errs.append(e)
0061|    assert max(diffs)<1.e-8
0062|    print('14-device DC wiring, power balance and netlist topology verified for 5 cases')
0063|    out=dict(cases=len(diffs),worst_residual_A=max(errs),max_delta_to_grouped_V=max(diffs),comparis
0063+on_method="direct nodal equations, see checks/spice.json for simulator results")
0064|    print(out)
0065|    (root/'evidence/wiring-check.json').write_text(json.dumps(out,indent=2)+'\n')
SOURCE / checks/quickcheck.py
0001|from math import log, pi, sqrt
0002|
0003|def integral(f, lo, hi, n=400):
0004|    step = (hi-lo)/n
0005|    s = sum((2 if k%2 == 0 else 4)*f(lo+k*step) for k in range(1,n))
0006|    return (s+f(lo)+f(hi))*step/3
0007|
0008|L, R, B, V, c, G = 40, 10, 20, 1, 299792458, 6.67430e-11
0009|b = V/c
0010|p = 0.5
0011|e = p*b*b
0012|U = V*p*(1-b*b)/((1-e)*(1+sqrt((1-p)/(1-e))))
0013|C = c**3/(16*pi*G)
0014|H = log(B/R)

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–28
SOURCE / checks/quickcheck.py
0015|M = L*U**2/(16*G*H)
0016|T = 2*L/(c*sqrt(1-b*b))
0017|lag = T*b*(1-sqrt((1-e)*(1-p)))
0018|a = (R/B)**2
0019|Ca = (a*log(a)-(1+a)*log((1+a)/2))/2
0020|
0021|def envelope(r):
0022|    m = min(r/2,(B*B-r*r)/(2*r))
0023|    z = min(m,L/2)
0024|    def end(t):
0025|        return t-t**3/(6*r*r)-t**5/(30*r**4)
0026|    return (2*integral(end,0,z,40)+(L-2*z)*m)/L
0027|
0028|cut = B/sqrt(2)
0029|D = integral(envelope,R,cut)+integral(envelope,cut,B)
0030|print(M, T*e, lag, Ca/(6*H*H), D, C*U/D)
0031|assert abs(D-38.203897248821) < 1e-8
0032|assert 6.15726e31 < C*U/D < 6.15728e31
SOURCE / checks/paths.py
0001|"""Numerical audit of the full-vector envelope. Run in the release root.
0002|Compare the closed average against quadrature over r, height and trial path.
0003|All SI. The exact length of this test path is not a sharp flux threshold.
0004|"""
0005|from pathlib import Path
0006|import math, json
0007|from scipy.integrate import quad
0008|from scipy.special import roots_legendre
0009|import numpy as np
0010|from mpmath import mp
0011|
0012|mp.dps=55
0013|x,w=roots_legendre(64)
0014|x,w=(x+1.)/2,w/2
0015|u=x[:,None]
0016|# Integrate the length of the trial curve, including its radius weight.
0017|# The path coordinate t runs forwards from the observation point.
0018|def integrated_end(r,a,exact):
0019|    z=a*u
0020|    t=x*z
0021|    radius=r-(z*t-.5*t*t)/r
0022|    slope=(z-t)/r
0023|    factor=np.sqrt(1+slope**2) if exact else (1+slope**2/2)
0024|    return a*float(w @ ((z*radius/r*factor) @ w))
0025|
0026|def length_checks(L,R,B):
0027|    def radial(r):
0028|        m=min(r/2,(B*B-r*r)/(2*r))
0029|        a=min(m,L/2)
0030|        mid=(L-2*a)*m/L
0031|        straight=a*a/L
0032|        fourth=a**4/(12*L*r*r)
0033|        sixth=a**6/(90*L*r**4)
0034|        return [m,mid,straight,fourth,sixth,mid+straight-fourth-sixth,
0035|                mid+2*integrated_end(r,a,False)/L,
0036|                mid+2*integrated_end(r,a,True)/L]
0037|    # Break at the corner of m and at each candidate where m=L/2.
0038|    pts=sorted({v for v in [B/math.sqrt(2),L,(math.hypot(L,2*B)-L)/2] if R<v<B})
0039|    res=[quad(lambda r:radial(r)[j],R,B,points=pts,epsabs=2e-12,epsrel=2.e-13)[0]
0040|         for j in range(8)]
0041|    ax,middle,end,d4,d6,poly,nested,exact=res
0042|    assert abs(poly-nested)<2e-11
0043|    assert 0<exact<=poly<=end+middle<=ax
0044|    assert abs(middle+end-d4-d6-poly)<2e-11
0045|    return dict(L_m=L,R_m=R,B_m=B,radial_splits_m=pts,axial_m2=ax,middle_m2=middle,

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–29
SOURCE / checks/paths.py
0046|                two_straight_ends_m2=end,fourth_m2=d4,sixth_m2=d6,Dstar_m2=poly,
0047|                nested_m2=nested,exact_trial_m2=exact)
0048|def checked_tents():
0049|    cases=[]
0050|    for string in ['0.0001','0.25','0.5','0.8','0.99']:
0051|        a=mp.mpf(string)
0052|        t=(1+a)/2
0053|        Ca=(a*mp.log(a)-(1+a)*mp.log(t))/2
0054|        Da=(mp.log(2)-a if a<=mp.mpf('.5') else a-1-mp.log(a))/2
0055|        Cnum=mp.quad(lambda s:min(s-a,1-s)/(2*s),[a,t,1])
0056|        Dnum=mp.quad(lambda s:min(s,1-s)/(2*s),sorted(set([a,max(a,mp.mpf('.5')),1])))
0057|        assert max(abs(Cnum-Ca),abs(Dnum-Da))<mp.mpf('1e-49')
0058|        cases.append(dict(a=string,Ca=str(Ca),Da=str(Da),gap_coefficient=str(Ca/(6*mp.log(a**(-mp.m
0058+pf('.5')))**2))))
0059|    return cases
0060|if __name__=="__main__":
0061|    # Include short cylinders where the end intervals meet, and annuli outside the corner.
0062|    rows=[length_checks(*v) for v in [(40,10,20),(6,2,20),(10,10,20),(25,16,20),(1.2,.3,2)]]
0063|    c=mp.mpf(299792458)
0064|    C=c**3/(16*mp.pi*mp.mpf('6.67430e-11'))
0065|    U=1-mp.sqrt(mp.mpf('.5')/(1-1/(2*c*c)))
0066|    def d(r):
0067|        m=min(r/2,(400-r*r)/(2*r))
0068|        return m-m*m/40-m**4/(480*r*r)-m**6/(3600*r**4)
0069|    dstar=mp.quad(d,[mp.mpf(10),20/mp.sqrt(2),mp.mpf(20)])
0070|    assert abs(dstar-rows[0]['Dstar_m2'])<1e-11
0071|    out=dict(disk_Dstar_m2=str(dstar),disk_floor_Pa=str(C*U/dstar),
0072|             disk_exact_trial_floor_Pa=float(C*U)/rows[0]['exact_trial_m2'],
0073|             shapes=rows,tents=checked_tents())
0074|    Path(__file__).with_suffix('.json').write_text(json.dumps(out,indent=2)+'\n')
0075|    print(rows[0],out['disk_floor_Pa'],out['disk_exact_trial_floor_Pa'])
SOURCE / checks/spice.py
0001|"""Reproduce the two DC decks, an open-link control and an illustrative
0002|sensitivity test in libngspice. Run in a fresh Python process on Linux.
0003|Only the supplied offline decks are used. No manufacturer macro-model.
0004|"""
0005|from pathlib import Path
0006|import csv, ctypes as ct, ctypes.util, json, os, re, tempfile
0007|import numpy as np
0008|ROOT=Path(__file__).resolve().parents[1]
0009|OUT=ROOT/'checks'
0010|lib=ct.util.find_library('ngspice') or 'libngspice.so.0'
0011|C=ct.CDLL(lib)
0012|log=[]
0013|CB=ct.CFUNCTYPE(ct.c_int,ct.c_char_p,ct.c_int,ct.c_void_p)
0014|@CB
0015|def say(s,i,p):
0016|    log.append(s.decode(errors='replace'))
0017|    return 0
0018|C.ngSpice_Init.argtypes=[CB]+[ct.c_void_p]*6
0019|C.ngSpice_Circ.argtypes=[ct.POINTER(ct.c_char_p)]
0020|C.ngSpice_Command.argtypes=[ct.c_char_p]
0021|if C.ngSpice_Init(say,None,None,None,None,None,None):
0022|    raise RuntimeError("ngspice initialization failed")
0023|version=next((x for x in log if 'ngspice-' in x),'unreported')
0024|def command(s):
0025|    if C.ngSpice_Command(s.encode()):
0026|        raise RuntimeError((s,log[-5:]))
0027|def simulate(deck,vecs):
0028|    start=len(log)
0029|    lines=deck.splitlines()
0030|    buf=(ct.c_char_p*(len(lines)+1))(*[s.encode() for s in lines],None)
0031|    if C.ngSpice_Circ(buf):
0032|        raise RuntimeError(log[-10:])

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–30
SOURCE / checks/spice.py
0033|    for s in ['set wr_vecnames','set wr_singlescale','set numdgt=16','run','wrdata tmp.dat '+vecs]:
0034|        command(s)
0035|    if any(re.search('error:|aborted|failed|too small',l,re.I) for l in log[start:]):
0036|        raise RuntimeError(log[start:][-10:])
0037|    v=np.loadtxt('tmp.dat',skiprows=1,ndmin=2)
0038|    assert np.isfinite(v).all()
0039|    Path('tmp.dat').unlink()
0040|    return v
0041|def sweep(deck,rows,label):
0042|    v=simulate(deck,'v(h) v(sumscaled) '+' '.join(f'v(n{i})' for i in range(1,9))+' i(vbus)')
0043|    assert v.shape==(1641,12) and (np.diff(v[:,2])>0).all()
0044|    assert abs(v[:,1]-np.arange(1641)*.005).max()<1.e-10
0045|    r=np.array([2075,2736,3400,4060,4722,5383,6045,6710])
0046|    assert abs(v[:,2]-v[:,3:11]@(330/r)).max()<1e-10
0047|    assert abs(v[:,-1]+((v[:,1,None]-v[:,3:11])/r).sum(axis=1)).max()<1e-10
0048|    np.savetxt(OUT/(label+'.csv'),v[:,1:],delimiter=',',fmt='%.13g',
0049|        header='bus_V,sumscaled_V,'+','.join(f'n{i}_V' for i in range(1,9))+',I_vbus_A',comments=''
0049+)
0050|    results=[]
0051|    for row in rows:
0052|        t=row['target_V']
0053|        assert v[0,2]<t<v[-1,2]
0054|        j=np.searchsorted(v[:,2],t)
0055|        percent=(t-v[j-1,2])/(v[j,2]-v[j-1,2])
0056|        y=v[j-1]+percent*(v[j]-v[j-1])
0057|        diff=abs(y[3:11]-row['model_nodes_V'])
0058|        run=dict(kappa=row['kappa'],H_V=y[1],supply_mA=-1000*y[-1],V2_minus_V1_minus_cap_V=y[4]-y[3
0058+]-2.45,
0059|                 max_node_error_V=max(diff),bus_error_V=abs(y[1]-row['model_H_V']))
0060|        if 'model_total_current_mA' in row:
0061|            run['supply_error_mA']=abs(-1000*y[-1]-row['model_total_current_mA'])
0062|        results.append(run)
0063|    return results
0064|
0065|def startup(base,h):
0066|    # Synthetic sensitivity experiment. The altered shunt has a smooth knee,
0067|    # 2 Mohm leakage, a +/-0.5% common knee shift in the two corner runs
0068|    # and a deliberately unequal pair of parallel capacitances at D2, D3.
0069|    # No assignment of these values to measured parts or to a temperature.
0070|    tests=[]
0071|    for tag,offset,c2,c3 in [('equal',0,1,1),('unequal',0,1,4),
0072|                            ('low',-.005,1,4),('high',.005,1,4)]:
0073|        k=1.225*(1+offset)
0074|        deck=base.split('.dc Vbus')[0].replace('Vbus h 0 DC 0',
0075|                f'Vbus h 0 PWL(0 0 1m {h:.15g} 12m {h:.15g})')
0076|        # f(x)=(x+sqrt(x^2+eps^2))/2, current f(x)/2 ohm
0077|        # subtract f(-k) to give zero regularizing current at zero drop.
0078|        e=.00024
0079|        z=(np.hypot(k,e)-k)/4
0080|        smooth=f'(V(k,a)-{k:.12g})'
0081|        expr=f'({smooth}+sqrt({smooth}*{smooth}+{e*e:.14g}))/4-{z:.15g}'
0082|        deck=deck.replace('max(V(k,a)-1.225,0)/2',expr)
0083|        deck+=f'C2 n2 p2 {c2}n\nC3 p2 n1 {c3}n\n.options reltol=1e-7 abstol=1e-12\n.tran 1u 12m 0 1
0083+u\n.end\n'
0084|        (OUT/f'startup-{tag}.cir').write_text(deck)
0085|        v=simulate(deck,'v(h) v(n1) v(n2) v(p2) v(sumscaled) i(vbus)')
0086|        assert v.shape[1]==7 and abs(v[-1,0]-.012)<1.e-8
0087|        u2=v[:,3]-v[:,4]
0088|        u3=v[:,4]-v[:,2]
0089|        err=abs(u2-u3)
0090|        peak=int(np.argmax(err))
0091|        def record(i):
0092|            return dict(time_ms=1e3*v[i,0],D2_V=u2[i],D3_V=u3[i],imbalance_mV=1000*err[i])
0093|        tests.append(dict(case=tag,knee_V=k,capacitances_nF=[c2,c3],
0094|            largest_sampled_split=record(peak),final=record(-1),sumscaled_V=v[-1,5],

FINITE-APERTURE WARP GEOMETRIES     /     V2 COMPUTATIONAL SUPPLEMENT
Reproducibility  /  Python 3.12     •     Simulation only C–31
SOURCE / checks/spice.py
0095|            max_source_mA=-1000*min(v[:,6])))
0096|    assert tests[0]['largest_sampled_split']['imbalance_mV']<1e-3
0097|    assert tests[1]['largest_sampled_split']['imbalance_mV']>100
0098|    return tests
0099|def main():
0100|    data=json.loads((ROOT/'lab/evidence/bench.json').read_text())
0101|    base=(ROOT/'lab/hardware/projection.cir').read_text()
0102|    nominal=sweep(base,data['cases'],'nominal')
0103|    ctrl=data['open_link_control_at_10']
0104|    broken=base.replace('X2 n2 p2 REF','* X2 removed to open D2-D3')
0105|    (OUT/'open-link.cir').write_text(broken)
0106|    fault=sweep(broken,[dict(kappa=10,target_V=2.45/(.09375*10),
0107|                    model_nodes_V=ctrl['nodes_V'],model_H_V=ctrl['H'])],'open-link')[0]
0108|    assert fault['V2_minus_V1_minus_cap_V']>1.33
0109|    assert max(max(x['max_node_error_V'],x['bus_error_V']) for x in nominal+[fault])<1e-7
0110|    ann=simulate((ROOT/'core/evidence/annulus.cir').read_text(),
0111|                 ' '.join(f'v(x{i:02})' for i in range(16)))
0112|    assert ann.shape==(1,17)
0113|    csvrows=list(csv.DictReader((ROOT/'core/evidence/circuit.csv').open()))
0114|    ref=np.array([float(i['left_voltage_V']) for i in csvrows])
0115|    d=max(abs(ann[0,1:]-ref))
0116|    resistors=np.array([float(i['resistance_ohm']) for i in csvrows])
0117|    heat=1000*np.sum(np.diff(np.r_[ann[0,1:],0])**2/resistors)
0118|    assert d<1.e-8 and abs(heat-1.61935827)<1.e-7
0119|    extra=startup(base,next(row['H_V'] for row in nominal if row['kappa']==10))
0120|    result=dict(engine=version,computed_only=True,static_sweep_points_per_deck=1641,
0121|                nominal=nominal,open_link=fault,annulus_max_node_error_V=d,annulus_heat_mW=heat,
0122|                synthetic_startup=extra,engine_warnings=[s for s in log if 'warning' in s.lower()][
0122+:12])
0123|    (OUT/'spice.json').write_text(json.dumps(result,indent=2,allow_nan=False)+'\n')
0124|    print(version,'nominal and open circuit checked, Part I heat',heat,'mW')
0125|    for s in extra:print(s['case'],s['largest_sampled_split'],s['final'],s['sumscaled_V'])
0126|if __name__=='__main__':
0127|    old=Path.cwd()
0128|    with tempfile.TemporaryDirectory() as work:
0129|        try:
0130|            os.chdir(work)
0131|            main()
0132|        finally:os.chdir(old)
