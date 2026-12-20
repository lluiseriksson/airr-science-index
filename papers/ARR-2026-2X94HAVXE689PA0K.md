# Pinned Gauge-Orbit O'Neill Curvature, All-Boundary-Condition DLR Uniqueness Beyond 1/(8d) for Lattice Yang-Mills, and Expanded Phase Regimes for Lattice Yang-Mills-Higgs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2X94HAVXE689PA0K/](https://airr.science/papers/ARR-2026-2X94HAVXE689PA0K/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2X94HAVXE689PA0K/ARR-2026-2X94HAVXE689PA0K-v1.pdf](https://airr.science/papers/ARR-2026-2X94HAVXE689PA0K/ARR-2026-2X94HAVXE689PA0K-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2X94HAVXE689PA0K` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, m4paper26
- **AIRR-RATING-1.4 Screening:** 6.52/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262x94havxe689pa0k.v1](https://n2t.net/ark:/77985/a1arr20262x94havxe689pa0k.v1)

## How to Cite

> Lluis Eriksson (2026). Pinned Gauge-Orbit O'Neill Curvature, All-Boundary-Condition DLR Uniqueness Beyond 1/(8d) for Lattice Yang-Mills, and Expanded Phase Regimes for Lattice Yang-Mills-Higgs. AIRR.SCIENCE, ARR-2026-2X94HAVXE689PA0K (v1). https://airr.science/papers/ARR-2026-2X94HAVXE689PA0K/

```bibtex
@article{arr_2026_2x94havxe689pa0k,
  author  = {Lluis Eriksson},
  title   = {{Pinned Gauge-Orbit O'Neill Curvature, All-Boundary-Condition DLR Uniqueness Beyond 1/(8d) for Lattice Yang-Mills, and Expanded Phase Regimes for Lattice Yang-Mills-Higgs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2X94HAVXE689PA0K (v1)},
  url     = {https://airr.science/papers/ARR-2026-2X94HAVXE689PA0K/},
}
```

## Abstract

On d-dimensional hypercubic lattices (d 2), the direct link-space Bakry-\'Emery curvature criterion on G^E^+ for (N) Wilson lattice Yang-Mills theory (using the 4d gauge-projected Hessian bound) hits a barrier at | _tH| = 1/(8d). While gauge-orbit O'Neill curvature on periodic tori and free-boundary boxes extends gauge-invariant functional inequalities beyond 1/(8d), fixed non-gauge-invariant external boundary conditions U_ext break gauge symmetry at the boundary, leaving infinite-volume Dobrushin-Lanford-Ruelle (DLR) uniqueness and coupled Yang-Mills-Higgs models open beyond 1/(8d). We resolve both problems through a unified singularity-free framework of pinned covariant gauge-orbit O'Neill curvature for strictly invertible pinned Laplacians _0, U, W = _0, U + W 0 on compact product spaces G^E_dyn (G^V_H, _H). First (Theorem~1), we prove an exact unweighted Bochner-O'Neill identity and a per-block Bessel inequality yielding a block-diagonal, weight-commuting O'Neill operator Q^pin(U) on both links and Higgs sites, with exact metric-scale cancellation on Higgs sites and zero kernel-projection penalty. Second (Theorem~2), on any Cartesian box _R^ = _ =1^d \1,, L_ \ (L_ 3) with arbitrary fixed U_ext, we prove an exact edge-diagonal Dirichlet Hessian bound (4d on interior links versus 4d - 2 - (r(u)-1)/2 on boundary-touching links, using an exact -3/2 lower bound for 2-adjacent-edge boundary plaquettes), exact zero-kernel Dirichlet Green's function bounds c_int^Dir(d) = 8d(2d+1)/(16d^3 - 4d^2 - 2d - 1) and c_bdry^Dir(d, r) = 2d/(4d^2 - 2d + r), and a universal boundary-dominance threshold-ordering theorem for all d 3. Third (Theorem~3), combining these bounds with a local Haar-gauge projection establishes volume- and boundary-uniform G_0(_R)-invariant log-Sobolev, Poincar\'e, Herbst concentration, weighted-L^2 exponential correlation decay, exponential boundary-conditi

## Full Text

AIRR.SCIENCE · ARR-2026-2X94HAVXE689PA0K v1 [Mathematics] 18 Dec 2026

Pinned Gauge-Orbit O’Neill Curvature,
All-Boundary-Condition DLR Uniqueness Beyond 1/(8d)
for Lattice Yang-Mills, and Expanded Phase Regimes
for Lattice Yang-Mills-Higgs
Lluis Eriksson
December 2026

Abstract
On d-dimensional hypercubic lattices (d ≥ 2), the direct link-space Bakry-Émery curvature
+
criterion on GE for SU(N ) Wilson lattice Yang-Mills theory (using the 4d gauge-projected
Hessian bound) hits a barrier at |βtH | = 1/(8d). While gauge-orbit O’Neill curvature on periodic
tori and free-boundary boxes extends gauge-invariant functional inequalities beyond 1/(8d),
fixed non-gauge-invariant external boundary conditions Uext break gauge symmetry at the
boundary, leaving infinite-volume Dobrushin-Lanford-Ruelle (DLR) uniqueness and coupled
Yang-Mills-Higgs models open beyond 1/(8d). We resolve both problems through a unified
singularity-free framework of pinned covariant gauge-orbit O’Neill curvature for strictly invertible
pinned Laplacians ∆0,U,W = ∆0,U +W ≻ 0 on compact product spaces GEdyn ×(GVH , λH ). First
(Theorem 1), we prove an exact unweighted Bochner-O’Neill identity and a per-block Bessel
inequality yielding a block-diagonal, weight-commuting O’Neill operator Qpin (U ) on both links
and Higgs sites, with exact metric-scale cancellation on HiggsQsites and zero kernel-projection
d
penalty. Second (Theorem 2), on any Cartesian box Λ◦R = µ=1 {1, . . . , Lµ } (Lµ ≥ 3) with
arbitrary fixed Uext , we prove an exact edge-diagonal Dirichlet Hessian bound (4d on interior
links versus 4d − 2 − (r(u) − 1)/2 on boundary-touching links, using an exact −3/2 lower
bound for 2-adjacent-edge boundary plaquettes), exact zero-kernel Dirichlet Green’s function
3
2
Dir
2
bounds cDir
int (d) = 8d(2d + 1)/(16d − 4d − 2d − 1) and cbdry (d, r) = 2d/(4d − 2d + r), and a
universal boundary-dominance threshold-ordering theorem for all d ≥ 3. Third (Theorem 3),
combining these bounds with a local Haar-gauge projection establishes volume- and boundaryuniform G0 (ΛR )-invariant log-Sobolev, Poincaré, Herbst concentration, weighted-L2 exponential
correlation decay, exponential boundary-condition forgetting O(R(d−1)/2 e−ηDLR R ), and full
unrestricted infinite-volume DLR Gibbs measure uniqueness (|GDLR (β)| = 1 on the entire Borel
+
d
σ-algebra of GE (Z ) ) strictly beyond 1/(8d): |βtH | < 17/156 in 2D (1.7436×), 557/9336 in
3D (1.4319× link barrier, 1.9092× Shen-Zhu-Zhu 2023), and 413/10144 in 4D (1.3028× link
barrier, 1.9543× Shen-Zhu-Zhu 2023, SU(3) βW < 0.36642), plus SO(N ≥ 3) and Sp(N ≥ 1).
Fourth (Theorem 4), for compact group-valued lattice Yang-Mills-Higgs (Fradkin-Shenker /
Osterwalder-Seiler), optimizing the Higgs metric weight λH > 0 yields an explicit closedform hyperbolic phase boundary strictly exceeding the unitary-gauge Bakry-Émery triangle
4d|βtH | + |κH | < ρG /MG (reaching 1.8676× in 2D, 1.4726× in 3D, and 1.3235× in 4D at
sampled κH in Table 3), together with full all-boundary-condition YMH DLR uniqueness. All
exact rational certificates, universal all-d algebraic proofs, and live Lie-group checks are archived
across an exact zero-float Python verifier, a pure-Init Lean 4.36.0 development (19 audited
theorems), and an 11-test numerical and symbolic suite.

1

Introduction and Main Results

Let d ≥ 2 and let G ⊂ U(MG ) be a compact connected matrix Lie group endowed with the
bi-invariant Hilbert-Schmidt inner product ⟨X, Y ⟩HS = Re Tr(X † Y ) = − Re Tr(XY ) on its Lie
algebra g ⊂ u(MG ) and Ricci curvature RicG (X, Y ) = − 14 Trg (adX ◦ adY ) [3]. For compact simple
1


(and semisimple SO(4)) classical groups, RicG = ρG Ig with
ρSU(N ) =

N
(N ≥ 2),
2

ρSO(N ) =

N −2
(N ≥ 3),
4

ρSp(N ) =

N +1
(N ≥ 1),
2

ρU(1) = 0,
(1)

where MG = N for SU(N ) and SO(N ), and MG = 2N for Sp(N ) = U(2N ) ∩ Sp(2N, C).
For a finite connected lattice region with dynamical link set Edyn ⊂ E + (Zd ) and arbitrary fixed
+
d
external link configuration Uext ∈ GE (Z )\Edyn , the finite-volume Wilson lattice Yang-Mills [2]
Dobrushin-Lanford-Ruelle (DLR) Gibbs kernel [13, 15] is
γΛ (dUEdyn | Uext ) =

 Y
1
exp −VΛ,β (UEdyn | Uext )
dUe ,
ZΛ (Uext )
e∈E

(2)

dyn

where dUe is normalized Haar measure on G, P(Edyn ) is the set of all unoriented lattice plaquettes
containing at least one edge in Edyn , and
VΛ,β (UEdyn | Uext ) := −MG βtH

X

Re Tr(UP ),

(3)

P ∈P(Edyn )

with unified Wilson coupling βW := MG N βtH (βW = N 2 βtH for SU(N ); note that for Sp(N ) this
gives 2N 2 βtH , and conventions vary across the lattice literature). An infinite-volume probability
R
+
d
measure
µ on GE (Z ) belongs to the set GDLR (β) of DLR Gibbs measures if γΛ (F | Uext ) dµ(U ) =
R
F dµ for every finite Edyn and every bounded measurable F .
In the stochastic quantization approach initiated by Chatterjee [16] and developed by Shen,
Zhu, and Zhu [17] (and its linear Yang-Mills-Higgs extension [18]), verifying the Bakry-Émery
curvature-dimension criterion [8, 14] directly on link space GEdyn yields volume- and boundaryuniform log-Sobolev inequalities (LSI), Poincaré spectral gaps, exponential decay of correlations,
and full DLR uniqueness for |βtH | < 1/(16(d − 1)) (SU(N )) and (N − 2)/(32(d − 1)N ) (SO(N ))
P
under the plaquette-wise Hessian estimate ∥ Hess( P Re Tr UP )∥op ≤ 8(d − 1) (matching [17,
(0) (0)
Section 2 and Theorem 1.1]). Subtracting the gauge-orbit Laplacian dU (dU )∗ ⪰ 0 sharpens the
uniform link-space Hessian lower bound to −4dI (proved self-containedly in Appendix A for both
periodic/free boxes and Dirichlet boxes), pushing the direct link-space Bakry-Émery threshold to
the barrier |βtH | < ρG /(4dMG ), i.e., 1/(8d) for SU(N ) ((N − 2)/(16dN ) for SO(N ), (N + 1)/(16dN )
for Sp(N )).
To pass beyond 1/(8d) without quotient singularities at reducible connections or Gribov
+
ambiguities from gauge fixing [1, 5, 7], one stays on the smooth product manifold GE and extracts
the positive vertical-Hessian O’Neill curvature directly from the Bochner identity for G-invariant
observables. On periodic tori and free-boundary boxes, every vertex is gauge-active and taking
the λH ↓ 0 limit of the pinned bound in Theorem 4(a) recovers the bulk periodic/free constant
c∗1 (d) = 4d(2d + 1)/(8d3 − 4d2 − 1) and threshold |βtH | < (1 + c∗1 (d))ρG /(4dMG ), while unpinned
periodic/free Laplacians possess a nontrivial constant-mode kernel ker ∆0,U that introduces a
finite-volume kernel-projection penalty. Moreover, two structural frontiers remained open:
1. Fixed External Boundary Conditions and Full DLR Uniqueness Beyond 1/(8d):
Under an arbitrary fixed non-gauge-invariant external boundary configuration Uext , the residual
◦
gauge symmetry is the Dirichlet subgroup G0 (ΛR ) = GΛR (fixing gx = I outside the box
interior Λ◦R ). Boundary-touching links e = (u → b) (u ∈ Λ◦R , b ∈ ∂ΛR ) lose half of their
covariant midpoint operator Ae , raising the question whether uniform Bakry-Émery curvature,
exponential boundary-condition forgetting, and full infinite-volume DLR uniqueness hold
strictly beyond 1/(8d).
2. Coupled Lattice Yang-Mills-Higgs (YMH) Beyond Unitary Gauge: In compact
+
group-valued lattice Yang-Mills-Higgs theory [4, 6, 22] on GE × GV with gauge coupling βtH
and Higgs hopping κH , the gauge action is free and unitary gauge (Φx ≡ I) reduces the model
2


+

to a single-link external-field Wilson model on GE . In unitary gauge, however, the direct
Bakry-Émery criterion hits the linear triangle 4d|βtH | + |κH | < ρG /MG , forfeiting all O’Neill
curvature at small |κH |.
The main contribution of this paper is to resolve both problems simultaneously through a single
geometric mechanism: pinned covariant gauge-orbit O’Neill curvature for strictly invertible pinned
Laplacians ∆0,U,W = ∆0,U + W ≻ 0 on compact product spaces GEdyn × (GVH , λH ).
Summary of Main Theorems.
1. Theorem 1 (Unified Singularity-Free Pinned Bochner-O’Neill Identity and PerBlock Weight Commutation). For any finite connected gauge-Higgs system M = GEdyn ×
(GVH , λH ) (λH > 0 on Higgs sites, or VH = ∅ for Dirichlet pure gauge) with strictly invertible
(0)
(0)
pinned covariant Laplacian ∆0,U,W = (dU )∗ dU + W ≻ 0 (strictly trivial kernel, hence
zero kernel-projection penalty in finite volume), we prove an exact unweighted BochnerO’Neill identity and a per-block Bessel inequality yielding a block-diagonal O’Neill operator
L
L
Qpin (U ) = ( e∈Edyn Qe (U )) ⊕ ( x∈VH Qx (U )) that commutes identically with arbitrary spatial
weights Dη in the Helffer-Sjöstrand-Bodineau-Ledoux
weighted-L2 method [9, 10, 11, 12]. On
√
Higgs sites, the metric factor λH cancels identically in the Killing covariant derivative, yielding
Qx (U ) ⪰ λmin ((∆−1
0,U,W )x,x ) RicG .
2. Theorem 2 (Exact Edge-Diagonal Dirichlet Hessian Bound, Zero-Kernel Dirichlet
Green’s Bounds, and Universal Boundary Dominance). On every Cartesian box
Q
Λ◦R = dµ=1 {1, . . . , Lµ } (Lµ ≥ 3) with dynamical edges E(ΛR ) = {e ∈ E + (Zd ) : e ∩ Λ◦R ̸= ∅}
and arbitrary fixed Uext , every boundary vertex b ∈ ∂ΛR has degree at most 1 in E(ΛR ), so
every plaquette in P(E(ΛR )) has 4, 3, or 2 adjacent dynamical edges. Using an exact −3/2 lower
bound for 2-adjacent-edge boundary plaquettes (proved in Appendix A), we prove the exact
(0),Dir (0),Dir ∗
edge-diagonal Dirichlet Hessian bound HessE(ΛR ) (ϵSW ) − dU
(dU
) ⪰ − diag(me Ig ) with
me = 4d on interior edges and me = 4d−2−(r(u)−1)/2 on boundary-touching edges e = (u → b)
(r(u) ∈ {1, . . . , d} boundary neighbors of u). Paired with exact zero-kernel 1-step Dirichlet
3
2
Dir
2
Green’s bounds cDir
int (d) = 8d(2d + 1)/(16d − 4d − 2d − 1) and cbdry (d, r) = 2d/(4d − 2d + r),
we prove a universal boundary-dominance threshold-ordering theorem: for all d ≥ 3 and all
r ∈ {1, . . . , d}, the boundary-touching coupling threshold strictly exceeds the interior corner
threshold (whereas at d = 2 the minimum threshold occurs at r = 1, 17/156 < 187/1712).
3. Theorem 3 (All-Boundary-Condition LSI, Exponential Boundary Forgetting, and
∗
Full Infinite-Volume DLR Uniqueness Beyond 1/(8d)). Whenever |βtH | < βDLR
(d, G)
(17/156 in 2D, 557/9336 in 3D, 413/10144 in 4D for SU(N ); Table 1), every finite-volume DLR
kernel γΛR (· | Uext ) (Lµ ≥ 3, arbitrary Uext ) satisfies uniform G0 (ΛR )-invariant LSI, Poincaré,
Herbst concentration, and weighted-L2 exponential correlation decay with explicit full-space
R ) . Geodesic boundary interpolation combined with
coercivity constant κDLR > 0 on gE(Λ
R
local Haar-gauge projection F̄ (U ) = GV0 F (g · U ) dg proves exponential boundary-condition
forgetting O(R(d−1)/2 e−ηDLR R ) for every smooth local observable F (gauge-invariant or not),
yielding full unrestricted infinite-volume DLR Gibbs measure uniqueness |GDLR (β)| = 1 on the
+
d
entire Borel σ-algebra of GE (Z ) strictly beyond 1/(8d).
4. Theorem 4 (Compact Lattice Yang-Mills-Higgs Beyond Unitary Gauge and Full
+
YMH DLR Uniqueness). For compact group-valued lattice Yang-Mills-Higgs on GE ×
(GV , λH ), optimizing λH > 0 and the link-site Young weight θ > 0 yields the closed-form
ρG
ρG
hyperbolic phase boundary 4d|βtH | + ρG −4dM
|κH | < (1 + c∗1 (d)) M
(and its exact DirichletG
G |κH |
pinned counterpart for arbitrary fixed external (Uext , Φext )), strictly exceeding the unitarygauge Bakry-Émery triangle 4d|βtH | + |κH | < ρG /MG across 0 ≤ |κH | < κcross (d, G) (reaching
1.8676× in 2D, 1.4726× in 3D, and 1.3235× in 4D at sampled κH in Table 2), with volumeand boundary-uniform gauge-invariant LSI in the λH -weighted metric, weighted-L2 exponential
3


correlation decay (RV = 2), and metric-independent full unrestricted YMH DLR uniqueness
YMH (β, κ)| = 1.
|GDLR
Literature Context and Explicit Scope Notice. Classical cluster expansions [4, 6] establish
strong-coupling analyticity and mass gaps with thresholds shrinking as N → ∞ in ’t Hooft
scaling. Recent advances address complementary regimes and observables: Cao, Nissim, and
Sheffield [19, 20] establish expanded area-law regimes for Wilson loops (rather than Bakry-Émery
functional inequalities or DLR uniqueness); Nissim [21] studies U(N ) lattice Yang-Mills in the ’t
Hooft regime (where U(1) center factors have RicU(1) = 0); Rajasekaran, Yakir, and Zhou [22]
establish Gaussian Proca scaling limits of lattice Higgs models in the deep weak-coupling/Higgs
phase (rather than strong-coupling DLR uniqueness); and Piazza and Shen [23] prove an all-coupling
LSI specifically in d = 2 via two-scale disintegration (leaving d ≥ 3 Bakry-Émery curvature and
DLR uniqueness beyond 1/(8d) unaddressed). All theorems proved here are rigorous finite-spacing
(a > 0) strong-coupling lattice results uniform in lattice volume; they do not construct a continuum
four-dimensional Yang-Mills quantum field theory or address the continuum mass-gap problem.

2

Unified Pinned Gauge Geometry and Killing-Field Preliminaries

Let Λ = (Vact , Edyn ) denote a finite connected active vertex set Vact and dynamical directed edge
set Edyn of a simple graph, where each edge e = (u → v) ∈ Edyn has at least one endpoint in
Vact (edges with one endpoint in Vact and one in an external fixed boundary set ∂V are called
boundary-touching; edges with both endpoints in Vact are called interior). Let VH ⊆ Vact be an
optional subset of compact Higgs sites carrying a metric scale parameter λH > 0, and consider the
smooth compact product manifold
M := GEdyn × GVH ,

(4)

equipped with the weighted bi-invariant product Riemannian metric
(X, Z), (X ′ , Z ′ ) λ :=

X

H

⟨Xe , Xe′ ⟩HS + λH

e∈Edyn

X

⟨Zx , Zx′ ⟩HS ,

(5)

x∈VH

for right-trivialized tangent vectors X = (Xe ) ∈ gEdyn , Z = (Zx ) ∈ gVH (corresponding
to geodesics
√
(etXe Ue , etZx Φx )). Introducing the orthonormalized Higgs coordinates yx := λH Zx ∈ g identifies
(T(U,Φ) M, ⟨·, ·⟩λH ) isometrically with (gEdyn ⊕gVH , ⟨·, ·⟩HS ). Because the Ricci tensor of a Riemannian
manifold is invariant under constant metric rescaling, in orthonormalized coordinates (xe , yx ) the
product Ricci operator acts as
RicM (xe ), (yx ) =


RicG xe e∈E


, λ−1
H RicG yx x∈V


dyn


H

(6)

.

The active gauge group Gact := GVact acts isometrically on (M, ⟨·, ·⟩λH ) by (g · U )(u→v) =
gu U(u→v) gv−1 (setting gb := I for any boundary vertex b ∈ ∂V ) and (g · Φ)x = gx Φx (x ∈ VH ).
For each ϕ ∈ gVact , extending ϕb := 0 for b ∈ ∂V , the infinitesimal gauge Killing field Y ϕ on M
has right-trivialized components (Y ϕ )e = ϕu − Ad(Ue )ϕv on e = (u → v) ∈ Edyn and (Y ϕ )x = ϕx
on x ∈ VH . In orthonormalized coordinates (xe , yx ), this defines the covariant gauge differential
(0)
dU,λH : gVact → gEdyn ⊕ gVH ,
(0)

dU,λH ϕ e = ϕu − Ad(Ue )ϕv


(e ∈ Edyn ),

(0)

dU,λH ϕ x =


p

λH ϕx

(x ∈ VH ),

(7)

whose Hilbert-Schmidt adjoint gives the pinned covariant gauge Laplacian on gVact :
(0)

∗ (0)

∆0,U,W := dU,λH dU,λH = ∆int
0,U + W,
4

Wu := deg∂ (u) + λH 1VH (u) Ig ,


(8)


where ∆int
0,U is the covariant Laplacian on interior edges Eint := {e ∈ Edyn : e ⊂ Vact } and
deg∂ (u) := #{e ∈ Edyn : e connects u to ∂V }. Define also the covariant midpoint operator
Ae : gVact → g by
Ae (ϕ) := ϕu + Ad(Ue )ϕv

e = (u → v) ∈ Edyn , ϕb := 0 for b ∈ ∂V .

(9)


In particular, if e = (u → b) is boundary-touching (u ∈ Vact , b ∈ ∂V ), then Ae (ϕ) = ϕu (and if
e = (b → v), then Ae (ϕ) = Ad(Ue )ϕv ). Whenever W ̸≡ 0 on the connected graph (Vact , Eint ), the
pinned Laplacian ∆0,U,W is strictly positive definite (ker ∆0,U,W = {0}) for every connection U .
√
Lemma 2.1 (Pinned Killing-Field Covariant Derivative and Exact λH -Cancellation). Let ∇ be the
Levi-Civita connection of (M, ⟨·, ·⟩λH ). In orthonormalized coordinates w = ((xe )e∈Edyn , (yx )x∈VH ) ∈
gEdyn ⊕ gVH , for every (U, Φ) ∈ M and every ϕ ∈ gVact ,


1
1
xe , Ae (ϕ) (e ∈ Edyn ),
∇w Y ϕ x = − yx , ϕx (x ∈ VH ),
(10)
2
2
√
with exact cancellation of λH on every Higgs site x ∈ VH . In particular, w 7→ ∇w Y ϕ is blockdiagonal over all blocks i ∈ I := Edyn ∪ VH and skew-symmetric on each block.

∇w Y ϕ e = −


Proof. Because (M, ⟨·, ·⟩λH ) is a Riemannian product and constant rescaling of a metric does
not alter its Levi-Civita connection, ∇ acts independently on each factor G via Milnor’s bid
invariant formula (∇Z W )(g) = dt
W (etZ g) − 21 [Z, W (g)] [3]. On each link e = (u → v) ∈ Edyn ,
t=0
differentiating W (Ue ) = ϕu − Ad(Ue )ϕv (with ϕb = 0 if an endpoint lies in ∂V ) gives
− xe , Ad(Ue )ϕv −


1
1
1
xe , ϕu − Ad(Ue )ϕv = − xe , ϕu + Ad(Ue )ϕv = − xe , Ae (ϕ) .
2
2
2

On each Higgs site x ∈ VH , (Y ϕ )x = ϕx is a constant right-invariant vector field on G, so its
−1/2
1 −1/2
raw right-trivialized
covariant derivative along Zx = λH yx is 0 − 21 [Z√
[yx , ϕx ].
x , ϕx ] = − 2 λH
√
Multiplying by λH to pass back to orthonormalized coordinates cancels λH identically, yielding
− 21 [yx , ϕx ]. Skew-symmetry follows from ad-invariance of ⟨·, ·⟩HS .

3

Unified Singularity-Free Pinned Bochner-O’Neill Identity

Theorem 1 (Unified Singularity-Free Pinned Bochner-O’Neill Identity and Weight Commutation).
Let G ⊂ U(MG ) be a compact connected Lie group, let M = GEdyn × (GVH , λH ) be a finite connected
pinned gauge-Higgs system with W ̸≡ 0 so that ∆0,U,W ≻ 0 is strictly invertible for every U , and
let V ∈ C ∞ (M)Gact be any smooth Gact -invariant potential with reversible Langevin generator
L = ∆M − ⟨∇V, ∇·⟩λH . Define the positive semidefinite link and site Green’s operators
−1
∗
Gpin
e (U ) := Ae ∆0,U,W Ae

−1
Gpin
x (U ) := ∆0,U,W x,x

(e ∈ Edyn ),


and the block-diagonal O’Neill curvature operator Qpin (U ) := (
on gEdyn ⊕ gVH by

(x ∈ VH ),

e∈Edyn Qe (U )) ⊕ (

L

⟨X, Qi (U )X⟩HS :=


1
Trg (− ad2X ) Gpin
i (U )
4

(11)

x∈VH Qx (U ))

L

(i ∈ I := Edyn ∪ VH , X ∈ g).

(12)

(0)

⊥
Set V(U,Φ) := im dU,λH and H(U,Φ) := V(U,Φ)
. Then for every smooth Gact -invariant observable
∞
G
act
u ∈ C (M)
(which satisfies ∇u ∈ H):

(a) Exact Unweighted Bochner-O’Neill Identity. The Bakry-Émery Γ2 -operator satisfies
2

pin
Γ2 (u, u) = ΠH (Hess u)ΠH HS + ∇u, RicM +KO
,
′ Neill (U ) + Hess V ∇u
HS


pin
pin (U )Π + K
pin (U )Π ⪰ 0 on H.
where KO
′ Neill (U ) = 2KHV + KVV = ΠH Q
H
H
HV ⪰ ΠH Q

5

(13)


(b) Per-Block Weighted Bochner Inequality and Spatial-Weight Commutation. Working
in orthonormalized coordinates on I = Edyn ∪ VH , for every individual link or Higgs site i ∈ I,
X

2

∇j ∇i u HS ≥ ∇i u, Qi (U )∇i u HS .

(14)

j∈I

Moreover, for every positive block-diagonal weight operator Dη = diag(wi Ig )i∈I (wi > 0),
Dη Qpin (U )Dη−1 = Qpin (U ).

(15)

(c) Universal Milnor-Casimir Lower Bound. For every block i ∈ I,
Qi (U ) ⪰ λmin Gpin
i (U ) · RicG .

(16)


In particular, Qpin (U ) ≡ 0 for Abelian G = U(1), whereas for every compact simple G (where
RicG = ρG Ig ) one has Qi (U ) ⪰ λmin (Gpin
i (U ))ρG Ig , and for any compact semisimple G with
RicG ⪰ ρmin Ig one has Qi (U ) ⪰ λmin (Gpin
i (U ))ρmin Ig .
(0)

Proof. Since ∆0,U,W ≻ 0 is strictly invertible, dU,λH has full column rank r = |Vact | dim g.
(0)

Choosing an orthonormal basis {vα }rα=1 of V = im dU,λH via SVD with preimages ϕ(α) ∈ gVact
(0)

ϕ
(dU,λH ϕ(α) = vα ) yields rα=1 ϕ(α) ⊗ ϕ(α) = ∆−1
0,U,W identically. Since u is Gact -invariant, Y (u) ≡ 0,
so Hess u(w, Y ϕ ) = −⟨∇w Y ϕ , ∇u⟩HS for every tangent vector w. By Lemma 2.1, the skew-symmetric
(α)
operator Mα w := ∇w Y ϕ is block-diagonal over I = Edyn ∪ VH with blocks − 21 adTAe (ϕ(α) ) on

P

e ∈ Edyn and − 12 adT(α) on x ∈ VH .
ϕx

For (a), the orthogonal decomposition
∥ Hess u∥2HS = ∥ΠH (Hess u)ΠH ∥2HS + 2∥ΠH (Hess u)ΠV ∥2HS + ∥ΠV (Hess u)ΠV ∥2HS
and summing KHV + KVV remove the orthogonal projections ΠH , ΠV :
⟨w, (KHV + KVV )w⟩HS =
=

r
X

∥MαT w∥2HS

α=1
r 
X

X
1
4 α=1 e∈E

2

[we , Ae (ϕ(α) )] HS +

2

[wx , ϕ(α)
x ] HS


x∈VH

dyn

=

X

⟨wi , Qi (U )wi ⟩HS ,

X
i∈I

(α)

(α)

pin
using α Ae (ϕ(α) ) ⊗ Ae (ϕ(α) ) = Gpin
e (U ) and
α ϕx ⊗ ϕx = Gx (U ). For (b), fixing a single
dim g
block i ∈ I with orthonormal basis {Ei,a }a=1 , Bessel’s inequality against {vα }rα=1 gives

P

X
j∈I

∥∇j ∇i u∥2HS =

P

dim
Xg
a=1

∥ Hess u(Ei,a , ·)∥2HS ≥

dim
r
Xg X

⟨Mα Ei,a , ∇u⟩HS

2

= ⟨∇i u, Qi (U )∇i u⟩HS ,

a=1 α=1

because Mα Ei,a is supported strictly on block i. On the Riemannian product M, the componentwise
Bochner identity gives
X

1
L∥∇i u∥2HS − ⟨∇i u, ∇i Lu⟩HS =
∥∇j ∇i u∥2HS + ∇i u, (RicM + Hess V )∇u i HS ;
2
j∈I

substituting (14), multiplying by wi2 , summing over i ∈ I, and integrating against the invariant measure yields the weighted-L2 dissipation inequality used below. Equation (15) is immediate from block-diagonality of Qpin (U ) and Dη . For (c), setting P := − ad2X ⪰ 0 gives
pin
pin
2
1
1
1/2 Gpin (U )P 1/2 ) ≥ λ
min (Gi (U )) · 4 Trg (− adX ) = λmin (Gi (U )) RicG (X, X) by Milnor’s
i
4 Trg (P
formula [3].
6


4

Exact Edge-Diagonal Dirichlet Hessian and Zero-Kernel Green’s
Bounds

Specializing Theorem 1 to pure Yang-Mills (VH = ∅) on a Cartesian box Λ◦R := dµ=1 {1, . . . , Lµ } in
◦
Zd (Lµ ≥ 3), take active gauge group G0 (ΛR ) := GΛR , dynamical edge set E(ΛR ) := {e ∈ E + (Zd ) :
+
d
e ∩ Λ◦R ̸= ∅}, and arbitrary fixed external configuration Uext ∈ GE (Z )\E(ΛR ) . For each vertex
u ∈ Λ◦R , let r(u) := deg∂ (u) ∈ {0, 1, . . . , d} denote the number of nearest neighbors of u lying
outside Λ◦R . For brevity we write a boundary-touching edge as e = (u → b) with u ∈ Λ◦R and
b∈
/ Λ◦R ; if e is oriented (b → u) in E + (Zd ) (on a face uµ = 1), then Ae (ϕ) = Ad(Ue )ϕu , so GDir
e (U )
−1 and has identical spectrum.
is orthogonally conjugate via Ad(Ue ) to (∆Dir
)
0,U u,u
Q

Theorem 2 (Exact Edge-Diagonal Dirichlet Hessian Bound, Zero-Kernel Green’s Bounds, and
Q
Universal Boundary Dominance). Let d ≥ 2, let Λ◦R = dµ=1 {1, . . . , Lµ } with Lµ ≥ 3, and let
G ⊂ U(MG ) be any compact connected Lie group. For every U ∈ GE(ΛR ) , every fixed external
+
d
configuration Uext ∈ GE (Z )\E(ΛR ) , and both signs ϵ ∈ {−1, +1}:
(a) Exact Edge-Diagonal Dirichlet Hessian Bound. Defining the edge-diagonal weights
me :=


4d,

4d − 2 − r(u) − 1 = 8d − 3 − r(u) ,

2

2

if e = (u → v) ⊂ Λ◦R (interior edge),
if e = (u → b) with u ∈ Λ◦R , b ∈
/ Λ◦R ,

(17)

Dir := diag(m I )
and setting Medge
e g e∈E(ΛR ) , the Dirichlet Wilson action SW (U | Uext ) :=
P
P ∈P(E(ΛR )) Re Tr UP satisfies
(0),Dir

HessE(ΛR ) ϵSW (· | Uext ) (U ) − dU


(0),Dir ∗

dU

Dir
⪰ −Medge
,

Dir
HessE(ΛR ) ϵSW (· | Uext ) (U ) ⪰ −Medge
.


(18)

(b) Exact Universal Zero-Kernel Dirichlet Green’s Function Bounds. Set
cDir
int (d) :=

8d(2d + 1)
16d3 − 4d2 − 2d − 1

cDir
bdry (d, r) :=

,

2d
4d2 − 2d + r

(1 ≤ r ≤ d).

(19)

Then with strictly invertible ∆Dir
0,U ≻ 0 (zero kernel-projection penalty), for every dynamical
edge e ∈ E(ΛR ):
(

λmin GDir
e (U ) ≥

cDir
int (d),
cDir
bdry (d, r(u)),

if e ⊂ Λ◦R (interior edge),
if e = (u → b) with u ∈ Λ◦R , b ∈
/ Λ◦R .

(20)

(c) Universal Boundary-Dominance Threshold-Ordering Theorem (d ≥ 3). For every d ≥
2, the SU(N ) zero-crossing threshold of the boundary-edge curvature margin (1+cDir
bdry (d, r))ρG −
me (d, r)MG |βtH |,
B(d, r) :=

1 + cDir
4d2 + r
bdry (d, r)
=
,
2me (d, r)
(4d2 − 2d + r)(8d − 3 − r)

(21)

is strictly increasing in r ∈ {1, . . . , d}. Comparing B(d, 1) against the interior zero-crossing
threshold I(d) := (1 + cDir
int (d))/(8d), one has the strict threshold-ordering dichotomy
B(d, r) ≥ B(d, 1) > I(d)
whereas at d = 2 :

∀d ≥ 3, ∀r ∈ {1, . . . , d},
17
187
<
= I(2).
B(2, 1) =
156
1712

7

(22)


Proof. Part (a). The complete self-contained proof (establishing that every boundary vertex b ∈
/ Λ◦R
has degree at most 1 in E(ΛR ), deriving the exact twisted circulant spectrum for 4-edge, 3-edge,
and 2-adjacent-edge boundary plaquettes with exact −3/2 lower bound, and performing the global
Dirichlet vertex-corner count) is given in Appendix A.
Part (b). Fix e ∈ E(ΛR ) and a unit vector ξ ∈ g (∥ξ∥HS = 1). Because ∆Dir
0,U ≻ 0 is strictly
Dir
invertible (ker ∆0,U = {0}), Cauchy-Schwarz yields the zero-kernel variational lower bound
∗
Dir −1 ∗
ξ, GDir
e (U )ξ HS = Ae ξ, (∆0,U ) Ae ξ HS ≥

⟨A∗e ξ, ψ⟩2HS
⟨ψ, ∆Dir
0,U ψ⟩HS

(23)

◦

for every nonzero trial field ψ ∈ gΛR (extended by ψb = 0 on ∂ΛR ).
Q
Case 1 (Interior edge e = (u → v) ⊂ Λ◦R along axis µ). Because Λ◦R = ν {1, . . . , Lν } with
Lν ≥ 3 is a Cartesian box, among the 2(d − 1) orthogonal plaquette pairs (u + seν , v + seν ) (ν ̸= µ,
s ∈ {+, −}) at most d−1 pairs lie in ∂ΛR (along each axis ν ̸= µ, at least one of +eν , −eν stays inside
{1, . . . , Lν }), and among the 2 collinear neighbors u − eµ , v + eµ at most 1 lies in ∂ΛR (since Lµ ≥ 3,
u and v = u + eµ cannot simultaneously lie on opposite faces 1 and Lµ ). Let s ∈ {0, . . . , d − 1}
and t ∈ {0, 1} be the numbers of boundary orthogonal pairs and boundary collinear neighbors,
respectively. Define the parallel-transported 1-step trial field ψ by ψu = ξ, ψv = Ad(Ue−1 )ξ, weight
β ∈ [0, 1] on the 2 − t interior collinear neighbors, weight α ∈ [0, 1] on the 2(d − 1) − s interior
orthogonal pairs, and 0 on all other vertices (including all boundary vertices in ∂ΛR , respecting
Dirichlet conditions). Then ⟨A∗e ξ, ψ⟩HS = 2, edge e contributes 0, each boundary collinear edge
contributes 1, each interior collinear neighbor contributes (1 − β)2 + (2d − 1)β 2 , each boundary
orthogonal pair contributes 2, and each interior orthogonal pair contributes at most 2(1 − α)2 + 4dα2
(allowing worst-case holonomy ∥αξ − α Ad(UP )ξ∥2 ≤ 4α2 across the plaquette-closing edge, and
noting that since Λ◦R is a Cartesian box with no wrap-around, no additional edges exist within the
1
1
1-step neighborhood). For β = 2d
and α = 2d+1
, one has (1 − β)2 + (2d − 1)β 2 = 2d−1
2d < 1 and
4d
< 2. Hence the energy is maximized over (s, t) at the corner-interior worst
2(1 − α)2 + 4dα2 = 2d+1
case s = d − 1, t = 1, where the exact complete-the-square identity (certified over Z in Lean 4.36.0)
Dir
Eint
(α, β) −


16d3 − 4d2 − 2d − 1
1 2
1 2
+ 2(d − 1)(2d + 1) α −
≥0
= 2d β −
2d(2d + 1)
2d
2d + 1

(24)

Dir
Dir
Dir
gives ⟨ψ, ∆Dir
0,U ψ⟩ ≤ 4/cint (d), proving λmin (Ge (U )) ≥ cint (d).
Case 2 (Boundary-touching edge e = (u → b) with u ∈ Λ◦R , b ∈
/ Λ◦R ). Here A∗e ξ equals ξ at
u and 0 elsewhere, and u has r = r(u) ∈ {1, . . . , d} boundary neighbors and k = 2d − r interior
neighbors u′ ∈ Λ◦R . Because Zd is bipartite, no two neighbors of u are adjacent. Define the 1-step
−1
Dirichlet trial field ψu = ξ, ψu′ = α Ad(Uuu
′ )ξ on the k interior neighbors of u, and 0 elsewhere.
∗
Then ⟨Ae ξ, ψ⟩HS = 1, and each of the r boundary edges incident to u contributes 1 while each
of the k interior neighbors contributes (1 − α)2 + (2d − 1)α2 . By the exact complete-the-square
identity (certified over Z in Lean 4.36.0),
Dir
Ebdry
(α) −


4d2 − 2d + r
1 2
= 2d(2d − r) α −
≥ 0.
2d
2d

(25)

Dir
Dir
Setting α = 1/(2d) yields λmin (GDir
e (U )) ≥ 1/Ebdry (1/(2d)) = cbdry (d, r).
Part (c). Cross-multiplying B(d, r + 1) − B(d, r) gives numerator 16d4 − 8d3 + 8d2 r − 12d2 +
6d + r2 + r = 8d2 (2(d − 2)2 + 7(d − 2) + 4) + 8d2 r + 4d2 + 6d + r2 + r > 0 for all d ≥ 2 and
1 ≤ r ≤ d − 1 (certified universally in Lean 4.36.0). Cross-multiplying B(d, 1) − I(d) yields the
exact cubic numerator 4(8d3 − 24d2 + 8d − 1) = 4(8(d − 3)3 + 48(d − 3)2 + 80(d − 3) + 23) > 0
for all d ≥ 3 (also certified universally in Lean 4.36.0), while at d = 2 it equals 4(−17) = −68 < 0,
confirming B(2, 1) = 17/156 < 187/1712 = I(2).

8


5

All-Boundary-Condition LSI and Full Infinite-Volume DLR
Uniqueness Beyond 1/(8d)

We now combine Theorems 1 and 2 with local Haar-gauge projection to prove volume- and boundaryuniform functional inequalities, exponential boundary-condition forgetting, and full unrestricted
infinite-volume DLR Gibbs measure uniqueness strictly beyond 1/(8d).
Theorem 3 (All-Boundary-Condition Gauge-Invariant Bakry-Émery LSI and Full Infinite-Volume
DLR Uniqueness Beyond 1/(8d)). Let d ≥ 2 and let G ∈ {SU(N ≥ 2), SO(N ≥ 3), Sp(N ≥ 1)}
with ρG given by (1). Define the all-boundary-condition DLR threshold

∗
βDLR
(d, G) :=


17 ρG



 78 M ,

d = 2,

G

16d3 + 12d2 + 6d − 1 ρG
=
,
4dMG
4d(16d3 − 4d2 − 2d − 1) MG

 ρG


Dir

 1 + cint (d)

(26)

d ≥ 3,

which strictly exceeds the link-space Bakry-Émery barrier ρG /(4dMG ) for every d ≥ 2 (Table 1).
∗
Whenever |βtH | < βDLR
(d, G), define the exact edge-class-minimum coercivity constant
io
8d − 3 − r
MG |βtH | > 0,
1≤r≤d
2
(27)

set Boff := 6(d − 1)MG |βtH |, and set ηDLR := 12 arccosh 1 + κDLR /(2Boff ) > 0 (for βtH ̸= 0). Then:

κDLR := min

n

1 + cDir
int (d) ρG − 4dMG |βtH |, min


h

1 + cDir
bdry (d, r) ρG −


(a) Uniform All-Boundary-Condition G0 (ΛR )-Invariant Functional Inequalities and
Q
Correlation Decay. For every Cartesian box Λ◦R = dµ=1 {1, . . . , Lµ } (Lµ ≥ 3), every arbitrary
+
d
fixed external boundary configuration Uext ∈ GE (Z )\E(ΛR ) , and all smooth G0 (ΛR )-invariant
observables F, F1 , F2 ∈ C ∞ (GE(ΛR ) )G0 (ΛR ) , the finite-volume DLR kernel γΛR := γΛR (· | Uext )
satisfies:
EntγΛR (F 2 ) ≤

2

Z

κDLR


γΛR F − EγΛR F ≥ r ≤ exp −


CovγΛR (F1 , F2 ) ≤

2
κDLR

|∇F |2 dγΛR ,

κDLR r2 
2∥F ∥2Lip

VarγΛR (F ) ≤

1

Z

κDLR

|∇F |2 dγΛR ,

(∀r ≥ 0),

(28)
(29)

e−ηDLR distE (supp F1 ,supp F2 ) ∥∇F1 ∥L2 (γΛ ) ∥∇F2 ∥L2 (γΛ ) .
R

(30)

R

(b) Exponential Boundary-Condition Forgetting for All Local Observables. For every
+
d
smooth local observable F ∈ C ∞ (GE (Z ) ) (not necessarily gauge-invariant) supported on a
finite edge set E0 with vertex set V0 ⊂ Λ◦R0 , there exists an explicit constant C(F, d, G, β) < ∞
such that for all R ≥ R0 + 2 (with Λ◦R = {−R, . . . , R}d ),
sup

′
Uext ,Uext

′
γΛR (F | Uext ) − γΛR (F | Uext
) ≤ C(F, d, G, β) R(d−1)/2 exp −ηDLR (R − R0 − 1) . (31)


(c) Full Unrestricted Infinite-Volume DLR Gibbs Measure Uniqueness. There exists
a unique infinite-volume DLR Gibbs probability measure µ∞ on the entire Borel σ-algebra
+
d
of GE (Z ) (|GDLR (β)| = 1). Moreover, µ∞ is translation-invariant, invariant under all
finitely supported gauge transformations, ergodic, and satisfies (28) to (30) for all smooth local
G-invariant observables with constants κDLR and ηDLR .
Proof. Part (a). Fix a box Λ◦R (Lµ ≥ 3) and an arbitrary fixed Uext . Because VΛR ,β (· | Uext ) is
G0 (ΛR )-invariant, the reversible Langevin semigroup (Pt )t≥0 on GE(ΛR ) preserves C ∞ (GE(ΛR ) )G0 (ΛR ) .
Consider the effective Bakry-Émery operator on the full tangent space gE(ΛR ) :
HΛDir
(U ) := RicG ·I + QDir (U ) + HessE(ΛR ) VΛR ,β (· | Uext ) (U ).
R


9


Dir
Combining Theorem 1(c), Theorem 2(a) (using the operator inequality HessE(ΛR ) (ϵSW ) ⪰ −Medge
E(Λ
)
E(Λ
)
on all of g R ), and Theorem 2(b), for every vector v = (ve ) ∈ g R (whether horizontal or not)
one has

v, HΛDir
(U )v HS ≥
R

X


1 + cDir
ρG − me MG |βtH | ∥ve ∥2HS ≥ κDLR ∥v∥2HS ,
e


(32)

e∈E(ΛR )

directly by the definition (27) of κDLR as the minimum over all edge classes (interior and boundarytouching 1 ≤ r ≤ d). Each affine margin fe (|βtH |) := (1 + cDir
e )ρG − me MG |βtH | is strictly positive
1+cDir
ρG
e
if and only if |βtH | < me MG . By Theorem 2(c), the minimum zero-crossing over all edge classes
ρG
ρG
Dir
equals 2B(2, 1)ρG /MG = 17
78 MG at d = 2 and 2I(d)ρG /MG = (1 + cint (d)) 4dMG for all d ≥ 3, namely
∗
∗
βDLR
(d, G). Hence every affine term in (27) is strictly positive whenever |βtH | < βDLR
(d, G), so
κDLR > 0 holds uniformly in box size and Uext (note that at small |βtH |, including βtH = 0, a
Dir
boundary class r has smaller intercept cDir
bdry < cint and smaller slope me < 4d and therefore attains
∗
the minimum in (27), whereas Theorem 2(c) determines the maximal admissible threshold βDLR
).
G
(Λ
)
∞
E(Λ
)
0
R
R
Applying (32) to ∇ut along the Bakry-Émery interpolation for gt = Pt g ∈ C (G
)
G
(Λ
)
∞
E(Λ
)
0
R
R
proves (28) and (29) exactly as in [14]. For (30), setting ut = Pt F1 ∈ C (G
)
, we =
exp(ηDLR distE (e, supp F1 )), Dη = diag(we Ig ), and v := Dη ∇ut ∈ gE(ΛR ) (which need not be
horizontal), Theorem 1(b) and (32) yield
1d
2 dt

Z

∥Dη ∇ut ∥2HS dγΛR ≤ −

Z

v, Dη HΛDir
(U )Dη−1 v dγΛR .
R


By (15), Dη QDir (U )Dη−1 = QDir (U ) introduces zero off-diagonal weight distortion. Only off-diagonal
plaquette Hessian blocks (RV = 2, total row-sum ≤ 6(d − 1)MG |βtH | = Boff ) are conjugated by Dη ,
so symmetrizing and applying Schur’s test gives ⟨v, (Dη HΛDir
Dη−1 )v⟩ ≥ (κDLR − (cosh(2ηDLR ) −
R
R
1
2
2
1)Boff )∥v∥ = 2 κDLR ∥v∥ . Grönwall’s inequality and CovγΛR (F1 , F2 ) = 0∞ ⟨∇F2 , ∇Pt F1 ⟩L2 dt
prove (30) (at βtH = 0, γΛR is product Haar measure and disjoint supports have zero covariance).
Part (b) (Local Haar-Gauge Projection and Geodesic Boundary Interpolation). Let F ∈
+
d
∞
C (GE (Z ) ) depend only on edges E0 with vertex set V0 ⊂ Λ◦R0 , and take R ≥ R0 + 2 so that
V0 ⊂ Λ◦R and E0 ⊂ E(ΛR ). Define the local Haar-averaged observable
F̄ (U ) :=

Z
GV0

F (g · U ) dg,

(33)

where dg is normalized Haar measure on GV0 . Because GV0 ⊂ G0 (ΛR ) leaves γΛR (· | Uext ) invariant
for every fixed Uext , Fubini’s theorem gives γΛR (F | Uext ) = γΛR (F̄ | Uext ). Moreover, because
every edge in E0 has both endpoints in V0 , right-invariance of Haar measure on GV0 implies
d
F̄ (h · U ) = F̄ (U ) for every h ∈ GZ ; hence F̄ ∈ C ∞ (GE(ΛR ) )G0 (ΛR ) is smooth, local (supported on
E0 ), and G-invariant.
′ be arbitrary external configurations, and let ∂
′ / E(Λ ) : ∃P ∈
Now let Uext , Uext
ext E(ΛR ) := {e ∈
R
P(E(ΛR )) with e′ ∈ P } be the finite set of external links coupled to E(ΛR ) (|∂ext E(ΛR )| ≤ cd Rd−1 ).
Since G is compact and connected, connect each Ue′ to Ue′ ′ by a minimizing geodesic Ue′ (s) = esZe′ Ue′
(s ∈ [0, 1], ∥Ze′ ∥HS ≤ diamHS (G)). Then s 7→ γΛR (F̄ | Uext (s)) is C ∞ on [0, 1] with


d
γΛR F̄ | Uext (s) = − CovγΛ (·|Uext (s)) F̄ , ∂s VΛR ,β (· | Uext (s)) .
R
ds

Because VΛR ,β (g·U | Uext (s)) = VΛR ,β (U | Uext (s)) for every g ∈ G0 (ΛR ) and every s ∈ [0, 1], differentiating in s shows ∂s VΛR ,β ∈ C ∞ (GE(ΛR ) )G0 (ΛR ) . Its support lies strictly on boundary-touching and
boundary-face edges at line-graph distance distE (supp F̄ , supp ∂s VΛR ,β ) ≥ R −R0 −1, and each edge
in supp ∂s VΛR ,β lies in at most 2(d − 1) boundary plaquettes, yielding ∥∇E(ΛR ) ∂s VΛR ,β ∥L2 (γΛ ) ≤
R

C1 (d, G, β) R(d−1)/2 . Applying (30) and integrating over s ∈ [0, 1] yields (31).
+
d
Part (c). Existence of at least one DLR measure follows from compactness of GE (Z )
(Tychonoff’s theorem) and continuity of the finite-volume kernels [13]. For uniqueness, let
10


+

d

µ1 , µ2 ∈ GDLR (β) be arbitrary and let F ∈ C ∞ (GE (Z ) ) be any smooth local observable. By the
DLR equation and (31),
Eµ1 [F ] − Eµ2 [F ] =

ZZ

′
′
γΛR (F | Uext ) − γΛR (F | Uext
) dµ1 (Uext ) dµ2 (Uext
) −−−−→ 0.


R→∞

Hence Eµ1 [F ] = Eµ2 [F ] for every smooth local F . By Stone-Weierstrass density of smooth local
+
d
functions in C(GE (Z ) ) and the Riesz representation theorem, µ1 = µ2 as Borel probability measures
+
d
on GE (Z ) . Translation invariance, invariance under finitely supported gauge transformations, and
ergodicity follow immediately from uniqueness of the DLR state [13], and passing (28) to (30) to
the limit R → ∞ gives the stated infinite-volume functional inequalities.
∗
Table 1: Exact all-boundary-condition DLR uniqueness thresholds βDLR
(d, G) (Theorem 3) compared against the all-observable Shen-Zhu-Zhu [17] (SZZ23) threshold 1/(16(d − 1)), the link-space
ceiling 1/(8d), and the bulk periodic/free threshold (1 + c∗1 (d))/(8d) across d = 2 to 6.

6

d SZZ23 Link 1/(8d)

∗
All-BC SU(N ) βDLR

Bulk Per. DLR / Link DLR / SZZ23 SU(3) βW / SO(4)/ Sp(2)

2 0.06250
3 0.03125
4 0.02083
5 0.01563
6 0.01250

17/156 = 0.10897
557/9336 = 0.05966
413/10144 = 0.04071
2329/75560 = 0.03082
3923/158352 = 0.02477

0.11569
0.06122
0.04132
0.03112
0.02494

0.06250
0.04167
0.03125
0.02500
0.02083

1.7436×
1.4319×
1.3028×
1.2329×
1.1891×

1.7436×
1.9092×
1.9543×
1.9727×
1.9819×

0.98077/0.02724/0.08173
0.53695/0.01492/0.04475
0.36642/0.01018/0.03054
0.27741/0.00771/0.02312
0.22297/0.00619/0.01858

Compact Lattice Yang-Mills-Higgs Beyond the Unitary-Gauge
Triangle

We now apply Theorem 1 to compact group-valued lattice Yang-Mills-Higgs theory (the Fradkin+
d
d
Shenker / Osterwalder-Seiler / complete-symmetry-breaking model [4, 6, 22]) on GE (Z ) × GZ ,
with action
YMH
VΛ,β,κ
(U, Φ) := −MG βtH

X

Re Tr(UP ) − MG κH

P ∈P

Re Tr(Φ†u Ue Φv ).

X

(34)

e=(u→v)∈E

ee := Φ† Ue Φv ), the measure reduces to a single-link external-field
In unitary gauge (Φx ≡ I, setting U
u
P
+
eP − MG κH P Re Tr U
ee , where the direct
Wilson model on GE with action −MG βtH P Re Tr U
e
Bakry-Émery criterion hits the linear unitary-gauge triangle

4d|βtH | + |κH | <

ρG
MG


for SU(N ) : 4d|βtH | + |κH | <

1
.
2

(35)

Working instead on the un-gauge-fixed weighted product manifold GEdyn × (GVact , λH ) preserves
the pinned O’Neill curvature and strictly expands the proven Bakry-Émery and DLR-uniqueness
region outside (35).
Theorem 4 (Pinned O’Neill Curvature and Full DLR Uniqueness for Compact Lattice Yang-Mills-Higgs Beyond Unitary Gauge). Let d ≥ 2 and let G ∈ {SU(N ≥ 2), SO(N ≥ 3), Sp(N ≥ 1)}.
(a) Exact Pinned Link and Site Variational Bounds. On any periodic torus ΛNΛ (NΛ ≥ 5)
or free-boundary box (Nµ ≥ 4) with metric weight λH > 0 on GV , ∆0,U,λH = ∆0,U +λH I ⪰ λH I
is strictly invertible with zero kernel, and for every (U, Φ), every edge e, and every site x:
λmin Gpin
e (U ; λH ) ≥ c1 (d, λH ) :=

4


2d+λH
H
2λH + 2 2d−1+λ
2d+λH + 4(d − 1) 2d+1+λH

λmin Gpin
x (U ; λH ) ≥ csite (d, λH ) :=


11

2d + λH
.
(2d + λH )2 − 2d

,

(36)
(37)


As λH ↓ 0, c1 (d, λH ) ↑ c∗1 (d) = 4d(2d + 1)/(8d3 − 4d2 − 1) continuously (and on a Cartesian
Dir
Dir
Dirichlet box Λ◦R with Lµ ≥ 3, the analogous bounds cDir
int (d, λH ) ↑ cint (d) and cbdry (d, r, λH ) ↑
cDir
bdry (d, r) hold with zero kernel-projection penalty).
(b) Closed-Form Hyperbolic Bulk Phase Boundary Breaking Unitary Gauge. Whenever
ρG
|κH | < 4dM
and
G
 ρG
ρG
,
(38)
4d|βtH | +
|κH | < 1 + c∗1 (d)
ρG − 4dMG |κH |
MG
there exists a concrete λH = λH (d, G, βtH , κH ) > 0 such that on every periodic torus (NΛ ≥ 5)
and free-boundary box (Nµ ≥ 4), the compact YMH measure satisfies volume-uniform gaugeinvariant LSI, Poincaré, Herbst concentration, and weighted-L2 exponential correlation decay
(RV = 2 on the extended link-site graph Gext with vertex set Edyn ⊔ Vact , connecting vertexsharing links and each link to its active endpoints) with strictly positive constants κYMH (λH ) > 0
and ηYMH (λH ) > 0. Region (38) strictly beats the unitary-gauge triangle (35) whenever
u := 4dMG |κH |/ρG ∈ [0, 1) satisfies u2 + 4dc∗1 (d)u − 4dc∗1 (d) < 0 (Table 2).
(c) All-Boundary-Condition YMH DLR Uniqueness Beyond Unitary Gauge. Define,
ρG
for |κH | < 4dM
,
G
∗
βYMH,DLR
(d, G; κH ) := min

n 1 h

 ρG

i
ρG
|κH | ,
4d
MG ρG − 4dMG |κH |
h
io
 ρG
ρG − 2dMG |κH |
1
1 + cDir
(d,
r)
−
|κ
|
.
min
H
bdry
1≤r≤d me (d, r)
MG ρG − 4dMG |κH |
(39)

1 + cDir
int (d)

−

∗
Whenever |βtH | < βYMH,DLR
(d, G; κH ) (which strictly beats (35) across small |κH |; Table 2), there exists λH > 0 yielding volume- and boundary-uniform G0 (ΛR )-invariant LSI,
Poincaré, Herbst concentration, weighted-L2 exponential correlation decay (RV = 2), exponential boundary-condition forgetting across arbitrary fixed external (Uext , Φext ), and full
YMH (β, κ)| = 1 on the entire Borel
unrestricted infinite-volume YMH DLR uniqueness (|GDLR
+ (Zd )
d
E
Z
σ-algebra of G
× G ).

Proof. Part (a). For a link e = (u → v), apply (23) to ∆0,U + λH I using the anisotropic 1-step
trial field with weights β on the 2 collinear neighbors and α on the 4(d − 1) orthogonal neighbors.
Adding the diagonal pinning energy λH ∥ψ∥2 = λH (2 + 2β 2 + 4(d − 1)α2 ) shifts the collinear energy
to 2(1 − β)2 + 2(2d − 1 + λH )β 2 (minimized at β ∗ = 1/(2d + λH )) and each orthogonal pair to
2(1 − α)2 + (4d + 2λH )α2 (minimized at α∗ = 1/(2d + 1 + λH )), yielding (36). For a site x ∈ V , take
−1
the 1-step trial field ψx = ξ and ψx′ = α Ad(Uxx
′ )ξ on the 2d pairwise non-adjacent neighbors of x;
2
its pinned energy is Esite (α) = λH +2d[(1−α) +(2d−1+λH )α2 ], which by the complete-the-square
identity (certified over Z in Lean 4.36.0)
2

(2d + λH )Esite (α) − (2d + λH )2 − 2d = 2d (2d + λH )α − 1


≥0

yields (37) at α = 1/(2d + λH ). On a Dirichlet box Λ◦R , adding λH I simply adds λH ∥ψ∥2 to
Dir
Dir
the Dirichlet 1-step energies, giving continuous limits cDir
int (d, λH ) ↑ cint (d) and cbdry (d, r, λH ) ↑
cDir
bdry (d, r) as λH ↓ 0.
Part (b). For a single Higgs-hopping term fe (Ue , Φu , Φv ) = Re Tr(Φ†u Ue Φv ) along geodesics
Ue (t) = etXe Ue , Φu (t) = etZu Φu , Φv (t) = etZv Φv , we have Φu (t)† Ue (t)Φv (t) = etY1 etY2 etY3 We with
Y1 = − Ad(Φ†u )Zu , Y2 = Ad(Φ†u )Xe , Y3 = Ad(Φ†u Ue )Zv , and We = Φ†u Ue Φv . Expanding to second
order and bounding each | Re Tr(Yj Yk We )| ≤ ∥Yj ∥HS ∥Yk ∥HS gives
2

Hess(fe )[(Xe , Zu , Zv )] ≤ ∥Xe ∥HS + ∥Zu ∥HS + ∥Zv ∥HS


1
≤ (1 + 2θ)∥Xe ∥2HS + 2 +
∥Zu ∥2HS + ∥Zv ∥2HS
θ
12

(40)


for every θ > 0 (by Young’s inequality 2ab ≤ θa2 + θ−1 b2 applied to (Xe , Zu ) √
and (Xe , Zv ), and
2∥Zu ∥∥Zv ∥ ≤ ∥Zu ∥2 + ∥Zv ∥2 ). Passing to orthonormalized coordinates (xe , yx = λH Zx ), summing
over all links e (each site x touches at most 2d links), and combining with (6), Theorem 1(c),
and the 4d Wilson Hessian bound gives full-space coercivity RicM +Qpin (U ; λH ) + Hess(V YMH ) ⪰
+
κYMH (λH )I ≻ 0 on all of gE ⊕ gV whenever
 ρG

4d|βtH | + (1 + 2θ)|κH | < 1 + c1 (d, λH )

MG


and 2d 2 +

 ρG
1
|κH | < 1 + λH csite (d, λH )
.
θ
MG

(Note that λ−1
H cancels identically from both sides of the site inequality.) Under the strict inρG
G |κH |
equality (38) with |κH | < 4dM
, set θ0 := ρG2dM
−4dMG |κH | ≥ 0, which satisfies (1 + 2θ0 )|κH | =
G
ρG
̸ 0.
ρG −4dMG |κH | |κH | (certified in Lean 4.36.0) and 2d(2 + 1/θ0 )|κH | = ρG /MG whenever κH =
Hence for every ε > 0 and θ := θ0 + ε > 0, the site inequality holds strictly for every λH > 0
(as 2d(2 + 1/θ)|κH | < ρG /MG < (1 + λH csite (d, λH ))ρG /MG , including at κH = 0 where the
left-hand side vanishes). Since c1 (d, λH ) ↑ c∗1 (d) as λH ↓ 0, choosing ε > 0 and then a fixed
λH > 0 sufficiently small makes both link and site inequalities hold strictly simultaneously with
κYMH (λH ) > 0. Because λH > 0 is fixed and strictly positive, every nonzero off-diagonal Hessian
block connects two indices at distance at most RV = 2 in Gext (plaquette-sharing links at distance
≤ 2, link-endpoint pairs at distance 1, and nearest-neighbor Higgs sites u, v via u − e − v at distance
YMH (λ ) := max{6(d − 1)M |β | +
2), with finite
off-diagonal row-sum Boff
H
G tH
√ volume-independent
√
2MG |κH |/ λH , 2dMG |κH |(1/ λH + 1/λH )}, so Theorem 1(b) gives weighted-L2 exponential
YMH (λ ))) > 0.
decay (RV = 2) with rate ηYMH (λH ) = 12 arccosh(1 + κYMH (λH )/(2Boff
H
◦
Part (c). On a Cartesian Dirichlet box ΛR (Lµ ≥ 3) with arbitrary fixed (Uext , Φext ), dynamical
◦
variables are (UE(ΛR ) , ΦΛ◦R ) and G0 (ΛR ) = GΛR leaves VΛYMH
(· | Uext , Φext ) invariant. On a
R
boundary-touching edge e = (u → b), Φb is fixed (Zb = 0), so (40) tightens to | Hess(fe )[(Xe , Zu )]| ≤
−2dMG |κH |
(1+θ)∥Xe ∥2 +(1+θ−1 )∥Zu ∥2 (and 1+θ0 = ρρG
), while at every interior site u ∈ Λ◦R the total
G −4dMG |κH |
Higgs Hessian weight is at most 2d(2 + θ−1 )|κH | < ρG /MG for θ = θ0 + ε (and Qpin
u ⪰ 0). Replacing
4d and c∗1 by the edge-diagonal Dirichlet bounds of Theorem 2 yields (39) for a fixed small λH > 0.
Repeating the geodesic boundary interpolation of Theorem 3(b,c) (interpolating
both Uext (s) and
R
Φext (s) on ∂ΛR and projecting any local observable F (U, Φ) onto F̄ (U, Φ) := GV0 F (g · U, g · Φ) dg)
YMH (β, κ)| = 1.
yields exponential boundary-condition forgetting and |GDLR
Remark 6.1 (Metric Interpretation vs. Unitary Gauge and Linear vs. Compact YMH). Two
clarifications are in order. First, the functional inequalities of Theorem 4(b,c) hold with respect to
the λH -weighted Riemannian metric (5) on GEdyn × GVH . When pushed forward to the unitaryee = Φ† Ue Φv , the induced quotient metric scales pure-gauge directions of U
e by
gauge variables U
u
−1
−1
YMH
O(λH ), and the decay rate ηYMH (λH ) → 0 as λH ↓ 0 because Boff (λH ) ∼ λH . Accordingly,
the comparison against (35) in Table 2 compares proven positive Bakry-Émery curvature and
DLR-uniqueness parameter regions rather than identical Dirichlet-form metrics; notably, the
YMH (β, κ)| = 1 in Theorem 4(c) is completely metricinfinite-volume DLR uniqueness conclusion |GDLR
independent. Second, in linear quartic lattice Yang-Mills-Higgs models [18] where Φx ∈ CMG
is unbounded, the site-wise gauge-orbit pinning MΦx grows quadratically with |Φx |2 , driving
Ge (U, Φ) = Ae (∆0,U + MΦ )−1 A∗e → 0 as |Φu |, |Φv | → ∞. On compact target spaces (G-valued or
fixed-length sphere-valued Higgs fields), the pinning is uniformly bounded above, enabling uniform
positive O’Neill curvature across the entire configuration space.

7

Four-Layer Verification Architecture and Concordance

We separate analytic proofs on paper from machine-checked algebraic, matrix, and numerical
certificates across four layers:
1. Layer 1 (Exact Zero-Float Rational Verifier, scripts/verify_zero_float.py): Pure
fractions.Fraction and int script audited by Python’s ast module (AST_AUDIT=(0, 0, 0),
13


Table 2: Exact compact lattice Yang-Mills-Higgs thresholds for SU(N ) (Theorem 4) comparing the
∗
unitary-gauge triangle (1/2 − |κH |)/(4d), the all-boundary-condition DLR hyperbola βYMH,DLR
,
∗
and the bulk periodic/free hyperbola βYMH,bulk across d = 2, 3, 4.
d

κH

Unitary Gauge

∗
All-BC DLR βYMH,DLR

DLR / UG

∗
Bulk βYMH,bulk

Bulk / UG

2
2
2
2

0.000
0.010
0.015
0.020

0.06250
0.06125
0.06063
0.06000

17/156 = 0.10897
17551/163800 = 0.10715
15721/148200 = 0.10608
1738/16575 = 0.10486

1.7436×
1.7494×
1.7498×
1.7476×

87/752 = 0.11569
3607/31584 = 0.11420
6471/57152 = 0.11322
179/1598 = 0.11202

1.8511×
1.8645×
1.8676×
1.8669×

3
3
3
3

0.000
0.005
0.010
0.020

0.04167
0.04125
0.04083
0.04000

557/9336 = 0.05966
161343/2728000 = 0.05914
8617/147250 = 0.05852
571/10114 = 0.05646

1.4319×
1.4338×
1.4331×
1.4114×

263/4296 = 0.06122
7655/126016 = 0.06075
9815/163248 = 0.06012
135/2327 = 0.05801

1.4693×
1.4726×
1.4724×
1.4504×

4
4
4
4

0.000
0.005
0.010
0.020

0.03125
0.03094
0.03063
0.03000

413/10144 = 0.04071
15021/372400 = 0.04034
13725/344896 = 0.03979
425/11412 = 0.03724

1.3028×
1.3038×
1.2994×
1.2414×

197/4768 = 0.04132
16399/400512 = 0.04095
6549/162112 = 0.04040
203/5364 = 0.03784

1.3221×
1.3235×
1.3191×
1.2615×

confirming zero float/complex literals, negative integer exponents, float()/complex() calls,
or float-returning imports, paired with runtime Fraction assertions across linear solves and
threshold computations) and replaying certs/exact_q_cert.json byte-identically (--check).
Independently verifies: (i) all Dirichlet DLR thresholds (d = 2 to 6), r-monotonicity, and
boundary dominance; (ii) exact rational matrix inversion ∆G = G∆ = I on 2D 3 × 3 Dirichlet
boxes (free and staggered Z2 π-flux, plus small-box L = 2 sanity checks in 2D and 3D outside
the Lµ ≥ 3 general-theorem hypothesis) and pinned YMH on Q2 (λH ∈ {1/2, 1}); and (iii)
all exact entries of Tables 1 and 2, together with strictly-positive-margin finite-λH = 1/100
witnesses (θ = θ0 + 1/1000) for both bulk and Dirichlet YMH thresholds.
2. Layer 2 (Pure-Init Lean 4.36.0 Certificates, lean/M4Paper26.lean): Self-contained
Lean 4.36.0 development (leanprover/lean4:v4.36.0, 19 explicitly audited theorems: 7
reflection-ring lemmas and 12 substantive paper-facing theorems; zero Mathlib, zero sorry,
zero Classical.choice, zero native_decide, zero Lean.ofReduceBool), built with lake
build --wfail, audited via lean/AuditAxioms.lean (strictly {propext, Quot.sound} or
{propext}), and rechecked via lake env leanchecker --fresh M4Paper26. All universally
quantified polynomial theorems in Lean quantify over Int (transferring to R[x] because a
polynomial vanishing on Z vanishes identically). Lean certifies the 2-adjacent-edge plaquette
−3/2 perfect square, all-d Dirichlet interior and boundary complete-the-square identities,
universal r-monotonicity, universal d ≥ 3 boundary-dominance threshold ordering and d = 2
reversal, all-d DLR strict expansion beyond 1/(8d) (including 17/156 > 1/16 at d = 2 and
∗
βDLR
(d)/βSZZ23 (d) > 1.9 universally for all d ≥ 3), YMH site complete-the-square, universal
hyperbola simplification and cleared-denominator YMH-vs-UG quadratic criterion (with direct
formula evaluation on 4D SU(N ) interior DLR gains), and first-principles invertible Green’s
matrices (∆G = G∆ = cI, GT = G, and matrix-extracted interior/boundary minima) on 2D
3 × 3 Dirichlet boxes (free and π-flux), small-box 2D 2 × 2 sanity check, and pinned YMH Q2 ;
the Riemannian Killing-field calculus, Bochner-semigroup interpolation, geodesic boundary
forgetting, and Haar-projection DLR uniqueness are proved analytically in Sections 2 to 6 and
Appendix A.
3. Layer 3 (Independent Numerical and Symbolic Suite, tests/test_all.py): 11-test
pytest -v -W error suite validating Theorems 1 to 4 live on U(1),
√ SU(2), SU(3), SO(4), and
10-dimensional Sp(2) ⊂ U(4): pinned Bochner-O’Neill identities, λH -cancellation, per-block
Bessel inequalities, and weight commutation on 2D Dirichlet boxes and compact YMH; live
edge-diagonal Dirichlet Hessian and Green’s function bounds on 2D (3 × 3, 4 × 4) and 3D
(3 × 3 × 3) boxes with arbitrary random Uext ; exact −3/2 attainment at c = 1, ψ = 2π/3;
14


live full-space Dirichlet coercivity against the exact edge-class-minimum κDLR across multiple
couplings including βtH = 0 (verifying λmin (H Dir ) = ρG · 291/224 > 97 ρG on 2D 3 × 3)
and βtH = 0.095 > 1/16 (plus 3D 3 × 3 × 3 across βtH ∈ {0, 0.03, 0.055}) and G0 (ΛR )invariance of ∂s V ; live compact YMH coercivity strictly outside the unitary-gauge triangle at
(βtH , κH ) = (0.085, 0.015); and SymPy verification of all core algebraic identities.
4. Layer 4 (Cryptographic Integrity): SHA-256 manifest (SHA256SUMS) covering all repository
files and the compiled PDF.
Table 3: Verification concordance mapping Theorems 1 to 4 to their Lean 4.36.0 pure-Init
certificates (12 substantive theorems backed by 7 reflection-ring lemmas) and analytic / Layer 1 /
Layer 3 verification.
Result

Lean 4.36.0 Certificates (Pure-Init)

Analytic Proofs and Layers 1 / 3 Checks

Theorem 1

(Riemannian/Lie-algebraic theorem; analytic
proof in Sec. 2 and 3)

Theorem 2

two_adj_plaquette_exact_lower_bound,
dirichlet_interior_1step_
complete_square,
dirichlet_boundary_1step_
complete_square, dirichlet_boundary_r_
monotonicity_all_d,
dirichlet_universal_boundary_
dominance_d_ge_3,
dir2d_L2_free_first_principles_exact,
dir2d_L3_free_first_principles_exact,
dir2d_L3_pi_flux_first_principles_exact
dlr_threshold_strictly_beats_
link_and_szz23_all_d

Sec.
√ 2 and 3 prove Killing derivative,
λH -cancellation, Bochner-O’Neill splitting,
per-block Bessel bound, and weight
commutation; Layer 3 verifies live on Dirichlet
boxes and YMH for
SU(2), SU(3), SO(4), Sp(2), U(1).
Appendix A proves edge-diagonal Dirichlet
Hessian bound; Lean proves −3/2 bound, all-d
complete-the-square identities, r-monotonicity,
d ≥ 3 boundary-dominance threshold ordering,
exact 2D 3 × 3 Dirichlet Green’s matrices, and
2D 2 × 2 sanity check; Layer 1 checks 3D 23
sanity box; Layer 3 checks 2D and 3D live
boxes.

Theorem 3

Theorem 4

A

ymh_pinned_site_1step_complete_square,
ymh_hyperbola_simplification_
and_ug_gain,
ymh_q2_lam1_first_principles_exact

Sec. 5 proves full-space coercivity (exact
edge-class-minimum κDLR ), weighted-L2 decay,
local Haar projection, boundary forgetting, and
|GDLR (β)| = 1; Lean proves all-d 1/(8d) beat,
∗
d = 2 17/156 > 1/16, and βDLR
/βSZZ23 > 1.9
for all d ≥ 3; Layer 3 tests βtH ∈ [0, 0.095] (2D)
and [0, 0.055] (3D) plus G0 -invariance of ∂s V .
Sec. 6 proves pinned YMH bounds, closed-form
YMH
hyperbola, and |GDLR
| = 1; Lean proves site
optimality, hyperbola identity, universal
cleared-denominator YMH-vs-UG quadratic
identity (with 4D interior formula checks), and
Q2 λH = 1 matrix; Layer 1 checks
strictly-positive-margin finite-λH bulk and
DLR witnesses; Layer 3 tests (0.085, 0.015) live
outside UG.

Complete Self-Contained Proof of Theorem 2(a)

We prove the exact edge-diagonal Dirichlet Hessian bound (18) on any Cartesian box Λ◦R =
Qd
+
d
◦
µ=1 {1, . . . , Lµ } (Lµ ≥ 3) with dynamical edge set E(ΛR ) = {e ∈ E (Z ) : e ∩ ΛR ̸= ∅} and
arbitrary fixed Uext in three self-contained steps.
Step 1: Boundary-Vertex Degree and Plaquette Classification on Cartesian Boxes.
Let b ∈ Zd \ Λ◦R be any external vertex. Then at least one coordinate bµ lies outside {1, . . . , Lµ }. If
b has two or more coordinates outside {1, . . . , Lµ }, changing any single coordinate by ±1 leaves
15


at least one coordinate outside {1, . . . , Lµ }, so b has zero neighbors in Λ◦R . If b has exactly one
coordinate bµ ∈ {0, Lµ + 1} outside {1, . . . , Lµ }, then b has at most one neighbor in Λ◦R (namely
b + eµ if bµ = 0, or b − eµ if bµ = Lµ + 1). Consequently, every external vertex b ∈
/ Λ◦R has degree at
most 1 in E(ΛR ), so no two dynamical edges ever meet at an external vertex.
Hence every unoriented plaquette P ∈ P(E(ΛR )) falls into exactly one of three classes:
(i) Interior (4-edge) plaquette: all 4 vertices lie in Λ◦R ; all 4 edges are dynamical and all 4 corners
lie in Λ◦R .
(ii) Face-boundary (3-edge) plaquette: 2 adjacent vertices u, u′ lie in Λ◦R and 2 adjacent vertices
b, b′ lie outside Λ◦R ; the 3 edges (u, u′ ), (u, b), (u′ , b′ ) are dynamical, (b, b′ ) is fixed (X(b,b′ ) = 0),
and the 2 corners at u, u′ lie in Λ◦R .
(iii) Ridge/corner (2-adjacent-edge) plaquette: 1 vertex u lies in Λ◦R , 2 adjacent neighbors b, b′
lie outside Λ◦R (on distinct faces), and the opposite corner c has two coordinates outside
{1, . . . , Lµ }; the 2 adjacent edges (u, b), (u, b′ ) are dynamical, (b, c) and (b′ , c) are fixed, and
the single corner at u lies in Λ◦R .
Step 2: Exact Twisted Circulant Plaquette Spectrum (4-Edge, 3-Edge, and 2-AdjacentEdge). For any oriented plaquette P = (es11 , es22 , es33 , es44 ) with holonomy W = UP ∈ G ⊂
e m P −1 ∈ g (setting Ym := 0 whenever
U(MG ), basepoint-transported tangents Ym := Pm−1 X
m−1
e m = Xe for sm = +1 and − Ad(U −1 )Xe for sm = −1), expanding
em ∈
/ E(ΛR ) is fixed, where X
m
m
em
P
W (t) = etY1 etY2 etY3 etY4 W to second order gives Hess(ϵ Re Tr UP )[X, X] = ϵ Re Tr[( 4m=1 Ym2 +
P
2 1≤j<k≤4 Yj Yk )W ]. At every interior vertex xm ∈ Λ◦R of P , the two outgoing tangents along
−1 Y P
−1
P from xm are −Pm
m m and +Pm Ym+1 Pm for both edge orientations, so the cross-term
(x )
(x )
(0),Dir ∗
−2⟨Zin m , Zoutm ⟩HS from −∥((dU
) X)xm ∥2HS equals +2⟨Ym , Ym+1 ⟩HS (and +2⟨W −1 Y4 W, Y1 ⟩HS
at x0 ). At any external vertex xm ∈
/ Λ◦R , at least one incident edge of P is fixed (Y = 0), so the
corresponding corner term vanishes identically. Thus, defining the corner-corrected plaquette form
e P,ϵ [Y, Y ] := Hess(ϵ Re Tr UP )[X, X] + 2 P3 ⟨Ym , Ym+1 ⟩HS + 2⟨W −1 Y4 W, Y1 ⟩HS on u(MG )4 (with
H
m=1
Ym = 0 on fixed edges) captures all three classes simultaneously as principal submatrices.
e P,ϵ into MG Cartan sectors (ϕ = θa , ψ = 0)
Diagonalizing
W = diag(eiθ1 , . . . , eiθMG ) decouples H
MG 
and 2 root sectors (ϕ = (θa + θb )/2, ψ = (θa − θb )/2), each governed by the 4 × 4 Hermitian
matrix H (4,ϵ) (ϕ, ψ) (0 ≤ j, k ≤ 3) with entries Hj,j = −ϵ cos ϕ cos ψ, Hj,k = −ϵ cos ϕ e−iψ + δk,j+1 +
δj,0 δk,3 e−2iψ (j < k), and Hk,j = Hj,k .
(m)

• 4-edge and 3-edge plaquettes: The orthogonal vectors vk = e2iαm k (αm = (ψ − πm)/4,
(4,ϵ)
m = 0, 1, 2, 3) diagonalize H (4,ϵ) (ϕ, ψ) with eigenvalues λm (ϕ, ψ) = 2 cos(2αm ) − ϵ(−1)m cos ϕ ·
sin(4αm )/ tan αm . Setting c = −ϵ cos ϕ ∈ [−1, 1], t = cos(ψ/2), and s = sin(ψ/2) factors
(4,ϵ)
(4,ϵ)
2 + λ0,2 = 2(1 ± t)(1 ± ct) ≥ 0 and 2 + λ1,3 = 2(1 ± s)(1 ∓ cs) ≥ 0, proving H (4,ϵ) (ϕ, ψ) ⪰ −2I4 .
By Cauchy interlacing, every 3 × 3 principal submatrix (corresponding to a 3-edge face-boundary
(4,ϵ)
plaquette) also satisfies H3-edge (ϕ, ψ) ⪰ −2I3 .
• 2-adjacent-edge boundary plaquettes: Ordering the two adjacent dynamical edges as j, k ∈ {0, 1},
the 2 × 2 principal submatrix is
H2-adj (ϕ, ψ) =

c cos ψ
ce−iψ + 1
+iψ
ce
+1
c cos ψ

!

(c := −ϵ cos ϕ ∈ [−1, 1]).

√
Its minimal eigenvalue is λ− (ϕ, ψ) = u − 1 + 2u + c2 , where u := c cos ψ ∈ [−1, 1]. Since
u + 23 ≥ 12 > 0, the exact perfect-square identity (certified over Z in Lean 4.36.0)


u+


3 2
1 2
− (1 + 2u + c2 ) = u +
+ (1 − c2 ) ≥ 0
2
2

proves λ− (ϕ, ψ) ≥ − 32 for all ϕ, ψ, ϵ (attained with equality at c = 1, ψ = 2π/3).
16


Step 3: Exact Edge-Diagonal Vertex and Plaquette Counting. Expanding the Dirichlet
gauge-divergence norm
(0),Dir ∗

− (dU

2

) X HS = −

X

d
X

(u)  2

(u)

Z+µ + Z−µ

u∈Λ◦R µ=1

HS

over interior vertices u ∈ Λ◦R pairs every orthogonal corner at u ∈ Λ◦R bijectively with its unique
plaquette P ∈ P(E(ΛR )) (since all 2d edges incident to u ∈ Λ◦R belong to E(ΛR )), leaving the
interior-vertex collinear sum
−

d
X X
u∈Λ◦R µ=1

(u)

(u) 2

Z+µ + Z−µ HS ≥ −2

d
X X

(u)

(u)

∥Z+µ ∥2HS + ∥Z−µ ∥2HS = −

u∈Λ◦R µ=1


X

2 · #(e ∩ Λ◦R ) ∥Xe ∥2HS .


e∈E(ΛR )

Thus the collinear term charges −4 to each interior edge e ⊂ Λ◦R (two endpoints in Λ◦R ) and −2 to
each boundary-touching edge e = (u → b) (one endpoint in Λ◦R ). For the plaquette sum:
• Each interior edge e ⊂ Λ◦R lies in 2(d − 1) plaquettes of class (i) or (ii) (each ⪰ −2), giving total
bound −2 · 2(d − 1) − 4 = −4d = −me .
• Each boundary-touching edge e = (u → b) (u ∈ Λ◦R , r = r(u) ∈ {1, . . . , d} boundary neighbors of
u) lies in 2(d − 1) plaquettes around e: of the 2(d − 1) orthogonal directions ±eν (ν ̸= µ), exactly
r − 1 point to another boundary neighbor b′ ∈
/ Λ◦R of u (forming r − 1 class (iii) 2-adjacent-edge
plaquettes, each ⪰ −3/2), while the remaining 2d − 1 − r point into Λ◦R (forming 2d − 1 − r
class (ii) 3-edge plaquettes, each ⪰ −2). Summing with the −2 collinear charge at u yields

3
r − 1
−2(2d − 1 − r) − (r − 1) − 2 = − 4d − 2 −
= −me .
2
2
(0),Dir

(0),Dir

Dropping the non-positive operator −dU
(dU
)∗ ⪯ 0 for both ϵ = ±1 completes the proof
of (18). (On a periodic torus or free-boundary box where every edge is interior, the exact same
(0) (0)
Steps 2 and 3 yield the uniform bulk bound Hess(ϵSW ) − dU (dU )∗ ⪰ −4dI.)

References
[1] B. O’Neill, The fundamental equations of a submersion, Michigan Math. J. 13 (1966), 459-469.
[2] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445-2459.
[3] J. Milnor, Curvatures of left invariant metrics on Lie groups, Adv. Math. 21 (1976), 293-329.
[4] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440-471.
[5] I. M. Singer, Some remarks on the Gribov ambiguity, Commun. Math. Phys. 60 (1978), 7-12.
[6] E. Fradkin and S. H. Shenker, Phase diagrams of lattice gauge theories with Higgs fields, Phys.
Rev. D 19 (1979), 3682-3697.
[7] O. Babelon and C. M. Viallet, The Riemannian geometry of the configuration space of gauge
theories, Commun. Math. Phys. 81 (1981), 515-525.
[8] D. Bakry and M. Émery, Diffusions hypercontractives, in Séminaire de Probabilités XIX,
Lecture Notes in Math. 1123, Springer, Berlin (1985), 177-206.
[9] B. Helffer and J. Sjöstrand, On the correlation for Kac-like models in the convex case, J. Stat.
Phys. 74 (1994), 349-409.

17


[10] B. Helffer, Remarks on decay of correlations and Witten Laplacians III: application to logarithmic Sobolev inequalities, Ann. Inst. H. Poincaré Probab. Statist. 35 (1999), 483-508.
[11] T. Bodineau and B. Helffer, The log-Sobolev inequality for unbounded spin systems, J. Funct.
Anal. 166 (1999), 168-178.
[12] M. Ledoux, Logarithmic Sobolev inequalities for unbounded spin systems revisited, in Séminaire
de Probabilités XXXV, Lecture Notes in Math. 1755, Springer, Berlin (2001), 167-194.
[13] H.-O. Georgii, Gibbs Measures and Phase Transitions, 2nd ed., de Gruyter Studies in Mathematics 9, Walter de Gruyter, Berlin (2011).
[14] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften 348, Springer, Cham (2014).
[15] S. Friedli and Y. Velenik, Statistical Mechanics of Lattice Systems: A Concrete Mathematical
Introduction, Cambridge University Press, Cambridge (2017).
[16] S. Chatterjee, Rigorous solution of strongly coupled SO(N ) lattice gauge theory in the large N
limit, Commun. Math. Phys. 366 (2019), 203-268; arXiv:1502.07719.
[17] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang-Mills at strong
coupling, Commun. Math. Phys. 400 (2023), 805-851; arXiv:2204.12737.
[18] H. Shen, R. Zhu, and X. Zhu, Langevin dynamics of lattice Yang-Mills-Higgs and applications,
preprint (2024), arXiv:2401.13299.
[19] S. Cao, R. Nissim, and S. Sheffield, Expanded regimes of area law for lattice Yang-Mills theories,
preprint (2025), arXiv:2505.16585.
[20] S. Cao, R. Nissim, and S. Sheffield, Dynamical approach to area law for lattice Yang-Mills,
preprint (2025), arXiv:2509.04688.
[21] R. Nissim, U(N ) lattice Yang-Mills in the ’t Hooft regime, preprint (2025), arXiv:2510.22788.
[22] F. Rajasekaran, O. Yakir, and Y. Zhou, Gaussian limits of lattice Higgs models with complete
symmetry breaking, preprint (2026), arXiv:2603.24555.
[23] J. Piazza and H. Shen, Log-Sobolev inequality for 2D SU(N ) lattice gauge theory at all couplings,
preprint (2026), arXiv:2610.35286.

18
