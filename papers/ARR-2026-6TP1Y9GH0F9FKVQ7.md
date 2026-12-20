# Gauge-Invariant O'Neill Curvature, Covariant Green's Function Bounds, and Non-Abelian Bakry-Emery Thresholds Beyond 1/(8d) for Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6TP1Y9GH0F9FKVQ7/](https://airr.science/papers/ARR-2026-6TP1Y9GH0F9FKVQ7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6TP1Y9GH0F9FKVQ7/ARR-2026-6TP1Y9GH0F9FKVQ7-v1.pdf](https://airr.science/papers/ARR-2026-6TP1Y9GH0F9FKVQ7/ARR-2026-6TP1Y9GH0F9FKVQ7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6TP1Y9GH0F9FKVQ7` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, m4paper25
- **AIRR-RATING-1.4 Screening:** 6.54/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266tp1y9gh0f9fkvq7.v1](https://n2t.net/ark:/77985/a1arr20266tp1y9gh0f9fkvq7.v1)

## How to Cite

> Lluis Eriksson (2026). Gauge-Invariant O'Neill Curvature, Covariant Green's Function Bounds, and Non-Abelian Bakry-Emery Thresholds Beyond 1/(8d) for Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-6TP1Y9GH0F9FKVQ7 (v1). https://airr.science/papers/ARR-2026-6TP1Y9GH0F9FKVQ7/

```bibtex
@article{arr_2026_6tp1y9gh0f9fkvq7,
  author  = {Lluis Eriksson},
  title   = {{Gauge-Invariant O'Neill Curvature, Covariant Green's Function Bounds, and Non-Abelian Bakry-Emery Thresholds Beyond 1/(8d) for Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6TP1Y9GH0F9FKVQ7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6TP1Y9GH0F9FKVQ7/},
}
```

## Abstract

On d-dimensional hypercubic lattices (d 2), the direct link-space Bakry-\'Emery curvature criterion on G^E^+ hits an exact horizontal ceiling at | _tH| = 1/(8d) for (N) Wilson lattice Yang-Mills theory: beyond 1/(8d), a uniform -flux checkerboard mode drives _G I + (V_,) strictly negative. We prove that for gauge-invariant observables, this link-space ceiling is exceeded rigorously without gauge fixing, without Gribov ambiguities, and without orbit-space singularities at reducible connections. First (Theorem~1), working directly on the smooth product manifold G^E^+, we prove that the vertical-Hessian blocks in the Bochner identity for any G-invariant observable u produce a purely non-Abelian, block-diagonal-in-edges O'Neill curvature operator Q(U) = _e Q_e(U) satisfying the per-edge bound _e' \| _e' _e u\|_HS^2 _e u, Q_e(U) _e u _HS _ (A_e _0,U^+ A_e^*) _G \| _e u\|_HS^2. Because Q(U) is block-diagonal over edges, it commutes identically with exponential spatial weights D_, transferring the curvature gain directly into weighted-L^2 correlation decay. Second (Theorem~2), within a two-parameter 1-step variational ansatz we prove the asymptotically optimal universal lower bound c_1^*(d) = 4d(2d+1)/(8d^3 - 4d^2 - 1) on _ (A_e _0,U^+ A_e^*) across all connections U on periodic tori (N_ 5) and free-boundary boxes (N_ 4) (with an explicit symmetric bound c_1^sym(d) = (2d+1)/(d(2d-1)) on N_ = 4 tori and explicit O(|V|^-1) finite-size factors), matched to O(d^-4) (97.50% in 2D, 99.40% in 3D, 99.77% in 4D) by the explicit (2) adjoint -flux Harper-Hofstadter integral g_ (d), and we prove 2D logarithmic divergence 2 L + O(1) at U I versus asymptotic adjoint-flux quenching of _ (Q_e). Third (Theorem~3), combining Theorems~1 and~2 with a complete self-contained proof of the divergence-corrected 4d Wilson Hessian bound (Lemma~2.2 and Appendix~A, which already improves the all-

## Full Text

AIRR.SCIENCE · ARR-2026-6TP1Y9GH0F9FKVQ7 v1 [Mathematics] 18 Dec 2026

Gauge-Invariant O’Neill Curvature, Covariant Green’s
Function Bounds, and Non-Abelian Bakry-Émery
Thresholds Beyond 1/(8d) for Lattice Yang-Mills Theory
Lluis Eriksson
December 2026

Abstract
On d-dimensional hypercubic lattices (d ≥ 2), the direct link-space Bakry-Émery curvature
+
criterion on GE hits an exact horizontal ceiling at |βtH | = 1/(8d) for SU(N ) Wilson lattice YangMills theory: beyond 1/(8d), a uniform π-flux checkerboard mode drives RicG ·I + Hess(VΛ,β )
strictly negative. We prove that for gauge-invariant observables, this link-space ceiling is exceeded
rigorously without gauge fixing, without Gribov ambiguities, and without orbit-space singularities
at reducible connections. First (Theorem 1), working directly on the smooth product manifold
+
GE , we prove that the vertical-Hessian blocks in the Bochner identity for any G-invariant
observable
O’Neill curvature operator
Lu produce a purely non-Abelian, block-diagonal-in-edges
P
Q(U ) = e Qe (U ) satisfying the per-edge bound e′ ∥∇e′ ∇e u∥2HS ≥ ⟨∇e u, Qe (U )∇e u⟩HS ≥
∗
2
λmin (Ae ∆+
0,U Ae )ρG ∥∇e u∥HS . Because Q(U ) is block-diagonal over edges, it commutes identically
with exponential spatial weights Dη , transferring the curvature gain directly into weighted-L2
correlation decay. Second (Theorem 2), within a two-parameter 1-step variational ansatz we
prove the asymptotically optimal universal lower bound c∗1 (d) = 4d(2d + 1)/(8d3 − 4d2 − 1)
∗
on λmin (Ae ∆+
0,U Ae ) across all connections U on periodic tori (NΛ ≥ 5) and free-boundary
boxes (Nµ ≥ 4) (with an explicit symmetric bound csym
1 (d) = (2d + 1)/(d(2d − 1)) on NΛ = 4
tori and explicit O(|V |−1 ) finite-size factors), matched to O(d−4 ) (97.50% in 2D, 99.40% in
3D, 99.77% in 4D) by the explicit SU(2) adjoint π-flux Harper-Hofstadter integral gπ (d), and
we prove 2D logarithmic divergence π2 ln L + O(1) at U ≡ I versus asymptotic adjoint-flux
quenching of λmin (Qe ). Third (Theorem 3), combining Theorems 1 and 2 with a complete
self-contained proof of the divergence-corrected 4d Wilson Hessian bound (Lemma 2.2 and
Appendix A, which already improves the all-observable link-space threshold of Shen-Zhu-Zhu
2023 from 1/(16(d − 1)) to 1/(8d) for d ≥ 3), we establish volume-uniform gauge-invariant
log-Sobolev, Poincaré, Herbst concentration, and explicit exponential correlation decay strictly
beyond 1/(8d): |βtH | < (1 + c∗1 (d))/(8d) for SU(N ) (87/752 in 2D, 263/4296 in 3D, 197/4768 in
4D), plus SO(N ≥ 3) and Sp(N ≥ 1). Fourth (Theorem 4), we derive the exact L-link single-loop
(L)
SU(2) quotient curvature law KVV (α) = L cot2 α + (L − 1) (reproducing the Weyl-denominator
curvature L/ sin2 α and its singular α = 0 drop) and extend our gauge-invariant Bakry-Émery
thresholds and RV = 3 exponential correlation decay to 4D pure-gauge O(a2 )-improved actions
(Symanzik, Iwasaki, and DBW2). All finite algebraic, variational, and matrix certificates are
archived in an exact zero-float Python verifier, a pure-Init Lean 4.36.0 development (20 audited
theorems), and a 15-test numerical Lie-group suite.

1

Introduction and Main Results

Let Λ = (V, E + ) be a finite connected d-dimensional hypercubic lattice (d ≥ 2), specifically a
Q
periodic torus ΛNΛ = (Z/NΛ Z)d (NΛ ≥ 3), a free-boundary box dµ=1 {0, . . . , Nµ − 1}, or the
unit d-cube Qd = {0, 1}d , with plaquette set P(Λ). For a compact connected matrix Lie group
G ⊂ U(MG ) endowed with the bi-invariant Hilbert-Schmidt inner product ⟨X, Y ⟩HS = Re Tr(X † Y )
on its Lie algebra g ⊂ u(MG ) and Ricci curvature RicG = ρG I [8], the Wilson lattice Yang-Mills

1


+

measure [6] on MΛ = GE (Λ) is

1
dµΛ,β (U ) =
exp −VΛ,β (U )
ZΛ,β

Y

dUe ,

e∈E + (Λ)

VΛ,β (U ) = −MG βtH

X

Re Tr(UP ), (1)

P ∈P(Λ)

where dUe is normalized Haar measure on G, MG = N for SU(N ) and SO(N ), MG = 2N for
Sp(N ) = U(2N ) ∩ Sp(2N, C), and we adopt the unified Wilson coupling notation βW := MG N βtH
(βW = N 2 βtH for SU(N ); note that for Sp(N ) this gives 2N 2 βtH , and conventions vary across
the lattice literature). The gauge group G = GV (Λ) acts isometrically on MΛ by (g · U )(x→y) =
gx U(x→y) gy−1 , leaving both the product Haar measure and the action VΛ,β invariant.
In their stochastic quantization program building on Chatterjee [25], Shen, Zhu, and Zhu [26]
(and its Yang-Mills-Higgs extension [27]) verified the Bakry-Émery curvature-dimension criterion [16,
+
24] directly on link space GE (Λ) for all smooth observables (gauge-invariant or not). Under the
action normalization (1) (matching [26, Section 2 and Theorem 1.1] with βSZZ = βtH ), their
P
plaquette-wise Hessian estimate ∥ Hess( P Re Tr UP )∥op ≤ 8(d − 1) yields volume-uniform logSobolev and Poincaré inequalities, exponential ergodicity, and exponential decay of correlations
for |βtH | < 1/(16(d − 1)) (SU(N )) and (N − 2)/(32(d − 1)N ) (SO(N )). Subtracting the positive
(0) (0)
semidefinite gauge-orbit Laplacian dU (dU )∗ ⪰ 0 and reducing each loop to twisted circulant
blocks (proved in full in Lemma 2.2 and Appendix A) sharpens the global Wilson Hessian operator
norm to 4d (attained with equality on even periodic tori ΛNΛ and holding as an upper bound on
all tori NΛ ≥ 3 and free-boundary boxes), expanding the all-observable link-space Bakry-Émery
threshold to |βtH | < 1/(8d) (SU(N )), (N − 2)/(16dN ) (SO(N )), and (N + 1)/(16dN ) (Sp(N )).
However, on every even-NΛ torus and on Zd , the 4d Hessian ceiling is exact on horizontal vectors
at a uniform π-flux connection U (π) : for any |βtH | > 1/(8d), the link-space Bakry-Émery tensor
(0)
RicG ·I + Hess(VΛ,β ) has a strictly negative eigenvalue on ker(dU (π) )∗ .
Meanwhile, every physical observable of lattice gauge theory (Wilson loops, Polyakov loops,
plaquette densities, glueball correlators) is gauge-invariant. On the regular stratum of the quotient
space MΛ /G, O’Neill’s submersion formula [3] increases sectional and Ricci curvature relative to
the total space [14], but passing directly to MΛ /G encounters two classical obstructions: the gauge
action is not free (producing curvature singularities at reducible connections such as U ≡ I), and
global gauge fixing suffers from Gribov ambiguities [12] or nonlocal spanning-tree interactions.
The central insight of this paper is that one never needs to pass to the singular quotient MΛ /G
+
or fix a gauge. Staying entirely on the smooth compact product manifold GE (Λ) , the Bochner
identity Γ2 (u, u) = ∥ Hess u∥2HS + ⟨∇u, (RicG ·I + Hess V )∇u⟩ for any smooth G-invariant observable
u retains non-negative vertical-Hessian blocks (HessHV u and HessVV u) that depend only on the
first derivative ∇u through the covariant derivative of the gauge Killing fields. Projecting each
edge’s Hessian row onto the vertical subspace yields a purely non-Abelian curvature operator
L
Q(U ) = e∈E + Qe (U ) that is well-defined everywhere (including at U ≡ I), uniformly strictly
positive on all hypercubic lattices with |V | ≥ 3 (while vanishing on a degenerate single-edge graph
K2 at U = I), and block-diagonal over edges, so that it commutes identically with exponential
spatial weights Dη = diag(eη distE (e,A) Ig ) in the classical weighted-L2 Bochner-Witten method of
Helffer, Sjöstrand, Bodineau, and Ledoux [18, 19, 20, 22].
Summary of Main Theorems.
1. Theorem 1 (Singularity-Free Gauge-Invariant Bochner-O’Neill Identity and PerEdge Commutation). For every compact connected G with RicG = ρG I, every connected
+
graph Λ, every U ∈ GE (Λ) , and every smooth G-invariant observable u, we prove both
the exact unweighted identity Γ2 (u, u) = ∥ΠH (Hess u)ΠH ∥2HS + ⟨∇u, (RicG ·I + KO′ Neill (U ) +
Hess V )∇u⟩ (KO′ Neill = 2KHV + KVV = ΠH QΠH + KHV ) and the exact per-edge lower bound
P
+
2
∗
2
e′ ∥∇e′ ∇e u∥HS ≥ ⟨∇e u, Qe (U )∇e u⟩HS ≥ λmin (Ae ∆0,U Ae )ρG ∥∇e u∥HS , where Q(U ) commutes
identically with arbitrary spatial weights Dη , vanishes identically for Abelian U(1), and admits
a universal lower bound proportional to ρG (hence O(N ) in the ’t Hooft limit) for every compact
simple G (and Qe (U ) ⪰ λmin (Ge (U )) RicG for every compact semisimple G).
2


2. Theorem 2 (Universal Variational Green’s Function Bounds, O(d−4 )-Tight Adjoint π∗
Flux Sandwich, and 2D Quenching). We prove universal lower bounds on λmin (Ae ∆+
0,U Ae )
+

2
across all connections U ∈ GE : the 0-step bound 2d−1
(1 − 2/|V |)2 on all simple graphs of max
degree ≤ 2d (|V | ≥ 3), the optimal bound within a two-parameter 1-step variational ansatz
c∗1 (d)(1 − Sd /|V |)2 with c∗1 (d) = 4d(2d + 1)/(8d3 − 4d2 − 1) and Sd = (8d2 + 1)/(d(2d + 1))
on all periodic tori NΛ ≥ 5 and free-boundary boxes Nµ ≥ 4, and the matching symmetric
sym
sym
sym
2d+1
8d
2
bound csym
= 2d+1
) on NΛ = 4 periodic tori. For
1 (d)(1 − Sd /|V |) (c1 (d) = d(2d−1) , Sd

SU(2), the explicit staggered adjoint π-flux connection Ueadj-π = (iσ3 )(1−sµ (x))/2 attains the
2d+1
4 P
2
2n
exact Harper-Hofstadter Bloch integral [2, 7] gπ (d) = d(2d−1)
+ 2d−1
n≥1 Wd (2n)/(2d − d) ,
sandwiching inf U λmin (Qe (U ))/ρSU(2) to within O(d−4 ) (97.50% in 2D, 99.40% in 3D, 99.77%
in 4D). At U ≡ I in 2D, Qe (I) = ( π2 ln L + O(1))ρG Ig → +∞, whereas adjoint π-flux opens
√
a spectral gap 4 − 2 2 in the E1 ⊕ E2 (π-flux) sectors of ∆0,U and asymptotically quenches
8
K(1/3) ≈ 0.8729 (modulus
λmin (Qe )/ρSU(2) (attained on E3 as L → ∞) to gπ (2) = − 12 + 3π
k = 1/3).
3. Theorem 3 (Breaking the 1/(8d) Link-Space Ceiling for Gauge-Invariant Observables). Combining Theorems 1 and 2 with the divergence-corrected 4d Wilson Hessian bound
(Lemma 2.2(a)) establishes volume-uniform gauge-invariant LSI, Poincaré spectral gap, Herbst
concentration, and explicit exponential decay of truncated gauge-invariant correlations (RV = 2)
on periodic tori (NΛ ≥ 5; and NΛ = 4 with csym
1 ), free-boundary boxes (Nµ ≥ 4), and all infinitevolume weak limits µ∞ (for local smooth G-invariant observables) for |βtH | < (1 + c∗1 (d))/(8d)
(SU(N )), (1 + c∗1 (d))(N − 2)/(16dN ) (SO(N ≥ 3)), and (1 + c∗1 (d))(N + 1)/(16dN ) (Sp(N ≥ 1)).
The O’Neill factor 1 + c∗1 (d) beats the 1/(8d) link-space ceiling by 1.8511× in 2D, 1.4693× in
3D, and 1.3221× in 4D (SU(3) βW < 0.37185); multiplied by the divergence-corrected Hessian
tightening 2(d−1)
over 8(d − 1), the resulting gauge-invariant threshold reaches 1.9590× (3D)
d
and 1.9832× (4D) the all-observable threshold of [26].
4. Theorem 4 (Exact Single-Loop Quotient Law and 4D O(a2 )-Improved Actions). For
a single L-link Wilson loop CL with G = SU(2) and holonomy eigenvalues e±iα (α ∈ (0, π)), we
(L)
(L)
prove the exact closed-form identity KVV (α) = L cot2 α+(L−1) (RicSU(2) +KVV (α) = L/ sin2 α,
reproducing the Weyl-denominator quotient curvature and yielding exact gauge-invariant LSI
I3 at
up to |βtH | < 1/2 on Q2 ), together with its discontinuous singular drop to (L−1)(L−2)
3L
α ∈ {0, π}. For 4D pure-gauge O(a2 )-improved actions (Symanzik [17], Iwasaki [15], and QCDTARO DBW2 [21]), combining Lemma 2.2(b) with the 4D O’Neill factor 1 + c∗1 (4) = 197/149
yields gauge-invariant Bakry-Émery thresholds (RV = 3) exceeding 2× the direct per-loop
link-space baseline Mnaive across all three canonical actions (2.0037×, 2.0157×, 2.0215×).
Literature Context and Explicit Scope Notice. Classical cluster expansions [11] establish
strong-coupling mass gaps and area laws with thresholds shrinking as N → ∞ in ’t Hooft scaling,
whereas 2025 area-law advances by Cao, Nissim, and Sheffield [28, 29] analyze large-N U(N )
master loop equations [28] or dynamical Durhuus-Fröhlich [13] criteria for Wilson’s area law on
center-nontrivial groups [29], without improving the Bakry-Émery LSI or Poincaré curvature on
+
GE . Together with the divergence-corrected 4d link-space Hessian bound (Lemma 2.2(a) and
Appendix A, which already expands the all-observable link-space Bakry-Émery threshold of [26]
from 1/(16(d − 1)) to 1/(8d) for all d ≥ 3), our theorems extend volume-uniform Bakry-Émery
functional inequalities and explicit exponential correlation decay for gauge-invariant observables
strictly beyond 1/(8d) across SU(N ), SO(N ≥ 3), Sp(N ≥ 1), and O(a2 )-improved actions.
Scope notice: All theorems in this paper are rigorous finite-spacing (a > 0) strong-coupling
lattice Yang-Mills results uniform in the lattice volume |Λ|. They do not construct a continuum
four-dimensional Yang-Mills quantum field theory and do not resolve the continuum Yang-Mills
mass-gap problem. Moreover, as discussed in Remark 5.1, our periodic-torus and free-boundary
theorems pass to every infinite-volume weak limit µ∞ of periodic/free states, without claiming full
3


DLR uniqueness across arbitrary non-gauge-invariant fixed external boundary conditions beyond
1/(8d).

2

Covariant Gauge Geometry and Self-Contained Hessian Preliminaries

Let G ⊂ U(MG ) be a compact connected Lie group whose Lie algebra g ⊂ u(MG ) consists of
anti-Hermitian matrices equipped with the bi-invariant inner product ⟨X, Y ⟩HS = Re Tr(X † Y ) =
− Re Tr(XY ). Under Milnor’s theorem [8], RicG (X, Y ) = − 14 Trg (adX ◦ adY ) = ρG ⟨X, Y ⟩HS with
exact constants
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

ρU(1) = 0.

(2)
+
+
E
E
∼
We identify TU MΛ = TU
via right trivialization: X ∈ g
corresponds to the
= g
geodesic curve γX (t) = (etXe Ue )e∈E + . For each ϕ ∈ gV , the infinitesimal gauge transformation
+
g(t) = (etϕx )x∈V generates the smooth Killing vector field Y ϕ on GE whose right-trivialized
component on each directed edge e = (u → v) ∈ E + is
+
GE

(0)

Y ϕ (U ) e = dU ϕ e := ϕu − Ad(Ue )ϕv .


(0)

(3)


+

Its Hilbert-Schmidt adjoint (dU )∗ : gE → gV defines the covariant scalar Laplacian ∆0,U :=
(0)
(0)
(0)
(dU )∗ dU : gV → gV and the orthogonal splitting TU MΛ = HU ⊕ VU , where VU := im dU is the
(0)
vertical (gauge-orbit) space and HU := ker(dU )∗ is the horizontal space. Define also the covariant
+
midpoint operator AU : gV → gE with edge component Ae : gV → g given by
Ae (ϕ) := AU ϕ e := ϕu + Ad(Ue )ϕv


e = (u → v) ∈ E + .

(4)


Lemma 2.1 (Covariant Derivative of Gauge Killing Fields). Let ∇ denote the Levi-Civita connection
+
+
of the bi-invariant product metric on GE . For every U ∈ GE , every ϕ ∈ gV , and every tangent
+
vector Z ∈ gE ,
∇Z Y ϕ e = −


1
1
Ze , Ae (ϕ) = − Ze , ϕu + Ad(Ue )ϕv
2
2

∀e = (u → v) ∈ E + .

(5)

In particular, (∇Z Y ϕ )e depends only on Ze (zero coupling across distinct edges e′ ̸= e), and the
edgewise map Ze 7→ (∇Z Y ϕ )e is skew-symmetric with respect to ⟨·, ·⟩HS .
+

Proof. Because GE is a Riemannian product manifold, ∇ acts independently on each factor G.
d
On a single factor G with bi-invariant metric, the right-invariant vector fields AR (g) = dt
etA g
t=0

satisfy [AR , B R ] = −[A, B]R and ∇AR B R = 12 [AR , B R ] = − 12 [A, B]R [8]. Hence for any smooth
right-trivialized vector field W (g) on G, differentiating along the geodesic g(t) = etZ g gives
d
(∇Z W )(g) = dt
W (etZ g) − 21 [Z, W (g)]. Applying this to W (Ue ) = ϕu − Ad(Ue )ϕv yields
t=0

 1

d
ϕu − etZe Ad(Ue )ϕv e−tZe − Ze , ϕu − Ad(Ue )ϕv
dt t=0
2

 1

= − Ze , Ad(Ue )ϕv − Ze , ϕu − Ad(Ue )ϕv ,
2

which simplifies to (5). By ad-invariance of the bi-invariant inner product, ⟨−[Ze , Ae (ϕ)], Xe ⟩HS =
⟨Ze , [Xe , Ae (ϕ)]⟩HS , confirming skew-symmetry.
To keep the paper self-contained, we record the exact divergence-corrected Hessian bounds for
Wilson and O(a2 )-improved actions used in Theorems 3 and 4:
4


Lemma 2.2 (Self-Contained Divergence-Corrected Wilson and O(a2 )-Improved Hessian Bounds).
Let d ≥ 2 and let Λ be a periodic torus ΛNΛ (NΛ ≥ 3) or a free-boundary box in Zd . For every
+
closed G ⊂ U(MG ), every U ∈ GE (Λ) , and both signs ϵ ∈ {−1, +1}:
(a) For the Wilson plaquette action SW (U ) =
(0)

P ∈P(Λ) Re Tr UP ,

P

(0)

Hess ϵSW (U ) − dU (dU )∗ ⪰ −4d · I,


Hess(SW )(U ) op ≤ 4d.

(6)

(b) For the plaquette-plus-rectangle action Simp (U ) = c0 P Re Tr UP + c1 R Re Tr UR (c0 , c1 ∈ R,
P
with R over unoriented 1 × 2 rectangles), setting γ := |c0 | + 2|c1 | and
P

(

Mimp (d; c0 , c1 ) :=

P

4d |c0 | + (20d − 12)|c1 |,
4(d − 1)|c0 | + 28(d − 1)|c1 |,

if |c0 | ≥ 2(d − 2)|c1 |,
if |c0 | ≤ 2(d − 2)|c1 |,

(7)

one has
(0)

(0)

Hess ϵSimp (U ) − γdU (dU )∗ ⪰ −Mimp (d; c0 , c1 )I,


Hess(Simp )(U ) op ≤ Mimp (d; c0 , c1 ).

Proof. The complete self-contained proof (deriving the exact loop-Hessian expansion, cornerorientation sign bookkeeping, L × L twisted circulant block reduction and spectrum for L = 4 and
L = 6, and global vertex-corner counting) is given in Appendix A. The L = 6 polynomial positivity
identity is additionally kernel-certified over Z[x] in Lean 4.36.0, and both the circulant spectrum
and global lattice inequalities are cross-checked numerically in Layer 3.

3

Singularity-Free Gauge-Invariant Bochner-O’Neill Identity and
Per-Edge Commutation

We now derive our main geometric identity directly on the smooth compact product manifold
+
GE (Λ) , bypassing quotient singularities completely.
Theorem 1 (Singularity-Free Gauge-Invariant Bochner-O’Neill Identity and Per-Edge Commutation). Let G ⊂ U(MG ) be a compact connected Lie group with bi-invariant Hilbert-Schmidt metric
+
and RicG = ρG I, let Λ = (V, E + ) be any finite connected graph, and let VΛ ∈ C ∞ (GE )G be any
P
smooth gauge-invariant potential with reversible Langevin generator L = e∈E + (∆e − ⟨∇e VΛ , ∇e ·⟩).
+
(0)
For every connection U ∈ GE (including singular reducible strata where ker dU ̸= {0}), let ∆+
0,U
(0)

(0)

be the Moore-Penrose pseudoinverse of ∆0,U = (dU )∗ dU , and define for each edge e ∈ E + the
positive semidefinite covariant midpoint Green’s operator Ge (U ) : g → g and O’Neill edge-curvature
operator Qe (U ) : g → g by
∗
Ge (U ) := Ae ∆+
0,U Ae ,

Xe , Qe (U )Xe HS :=


1
Trg (− ad2Xe ) Ge (U )
4

(Xe ∈ g).

+

(8)
+

Set Q(U ) := e∈E + Qe (U ) on gE . Then for every smooth G-invariant observable u ∈ C ∞ (GE )G
(0)
(which automatically satisfies ∇u(U ) ∈ HU = ker(dU )∗ ):
L

(a) Exact Unweighted Bochner-O’Neill Identity. The Bakry-Émery Γ2 -operator Γ2 (u, u) :=
1
2
2 L(|∇u| ) − ⟨∇u, ∇Lu⟩ satisfies the exact pointwise decomposition
2

Γ2 (u, u)(U ) = ΠH (Hess u)ΠH HS + ∇u, RicG ·I + KO′ Neill (U ) + Hess VΛ (U ) ∇u HS , (9)


where KO′ Neill (U ) := 2KHV (U ) + KVV (U ) = ΠH Q(U )ΠH + KHV (U ) ⪰ ΠH Q(U )ΠH ⪰ 0 on HU ,
with KHV , KVV ⪰ 0 given by the vertical-Hessian norms 2∥ΠH (Hess u)ΠV ∥2HS = ⟨∇u, 2KHV ∇u⟩
and ∥ΠV (Hess u)ΠV ∥2HS = ⟨∇u, KVV ∇u⟩.
5


(b) Per-Edge Weighted Bochner Inequality and Spatial-Weight Commutation. For every
individual edge e ∈ E + ,
2

∇e′ ∇e u(U ) HS ≥ ∇e u(U ), Qe (U )∇e u(U ) HS .

X

(10)

e′ ∈E +

Moreover, because Q(U ) = e∈E + Qe (U ) is block-diagonal over edges, for every diagonal
edge-weight operator Dη = diag(we Ig ) (we > 0) one has the exact commutation
L

Dη Q(U )Dη−1 = Q(U ).

(11)

(c) Universal Milnor-Casimir Lower Bound and Abelian/Non-Abelian Dichotomy. For
+
every U ∈ GE and every edge e ∈ E + ,
Qe (U ) ⪰ λmin Ge (U ) · RicG = λmin Ge (U ) · ρG Ig .


(12)


In particular, Qe (U ) ≡ 0 and KO′ Neill (U ) ≡ 0 identically for Abelian G = U(1) (or any torus),
whereas for every compact simple G (including SU(N ≥ 2), SO(N ≥ 3), Sp(N ≥ 1), and
G2 , F4 , E6 , E7 , E8 ) the universal lower bound (12) scales proportionally to ρG (hence O(N )
in the ’t Hooft limit), while for any compact semisimple G with RicG ⪰ ρmin I one still has
Qe (U ) ⪰ λmin (Ge (U )) RicG ⪰ λmin (Ge (U )) ρmin Ig .
(0)

+

(0)

Proof. Fix U ∈ GE and let r := rank(dU ). By singular value decomposition of dU , choose
(0)
(0)
an orthonormal basis {vα }rα=1 of VU = im dU together with preimages ϕ(α) ∈ (ker dU )⊥ ⊂ gV
P
(0)
V
satisfying dU ϕ(α) = vα . Then rα=1 ϕ(α) ⊗ ϕ(α) = ∆+
0,U as operators on g .
+

+

Because u ∈ C ∞ (GE )G is invariant under every gauge flow, Y ϕ (u) ≡ 0 identically on GE for
every ϕ ∈ gV . Hence ∇u(U ) ∈ HU = VU⊥ , and differentiating Y ϕ (u) ≡ 0 along any tangent vector
+
Z ∈ TU GE yields
Hess u(Z, Y ϕ ) = Z Y ϕ (u) − ∇Z Y ϕ (u) = − ∇Z Y ϕ , ∇u HS .


+


(13)

+

For each α ∈ {1, . . . , r}, let Mα : gE → gE denote the block-diagonal skew-symmetric operator
(α)
(Mα Z)e := (∇Z Y ϕ )e = − 12 [Ze , Ae (ϕ(α) )] of Lemma 2.1.
+
Part (a). On the smooth compact manifold GE , the standard Bochner identity gives Γ2 (u, u) =
+
∥ Hess u∥2HS + ⟨∇u, (RicG ·I + Hess VΛ )∇u⟩. Splitting ∥ Hess u∥2HS along TU GE = HU ⊕ VU and
using symmetry of Hess u gives
∥ Hess u∥2HS = ∥ΠH (Hess u)ΠH ∥2HS + 2∥ΠH (Hess u)ΠV ∥2HS + ∥ΠV (Hess u)ΠV ∥2HS .
By (13), for any orthonormal bases {hi } of HU and {vα } of VU ,
∥ΠH (Hess u)ΠV ∥2HS =
∥ΠV (Hess u)ΠV ∥2HS =

r X
X

r
X

α=1 i
r X
r
X

α=1
r
X

⟨Mα hi , ∇u⟩2 =
⟨Mα vβ , ∇u⟩2 =

α=1 β=1

∥ΠH MαT ∇u∥2 =: ⟨∇u, KHV (U )∇u⟩,
∥ΠV MαT ∇u∥2 =: ⟨∇u, KVV (U )∇u⟩.

α=1

Since ΠH + ΠV = I, adding KHV + KVV removes the projections:
⟨X, (KHV + KVV )X⟩ =

r
X

∥MαT X∥2HS =

α=1

r
X
X
1X
2
[Xe , Ae (ϕ(α) )] HS =
⟨Xe , Qe (U )Xe ⟩HS ,
4 α=1
+
+
e∈E

e∈E

∗
2
where the last equality uses rα=1 Ae (ϕ(α) ) ⊗ Ae (ϕ(α) ) = Ae ∆+
0,U Ae = Ge (U ) and ∥[Xe , W ]∥HS =
2
⟨W, (− adXe )W ⟩HS . Hence 2KHV + KVV = ΠH Q(U )ΠH + KHV ⪰ ΠH Q(U )ΠH , proving (9).

P

6


g
Part (b). Fix a single edge e ∈ E + and an orthonormal basis {Ee,a }dim
a=1 of the e-th tangent
+
+
factor g ⊂ gE . Because {vα }rα=1 is an orthonormal system in TU GE , Bessel’s inequality yields

X

∥∇e′ ∇e u∥2HS =

e′ ∈E +

dim
Xg

∥ Hess u(Ee,a , ·)∥2HS ≥

a=1

dim
r
Xg X

2

Hess u(Ee,a , vα ) .

a=1 α=1

By (13) and Lemma 2.1, since Ee,a is supported exclusively on edge e,
Hess u(Ee,a , vα ) =

1
1
[Ee,a , Ae (ϕ(α) )], ∇e u HS = Ee,a , [Ae (ϕ(α) ), ∇e u] HS .
2
2

Summing the squares over a = 1, . . . , dim g and α = 1, . . . , r gives 14 rα=1 ∥[∇e u, Ae (ϕ(α) )]∥2HS =
⟨∇e u, Qe (U )∇e u⟩HS , proving (10). Equation (11) is immediate because Q(U ) and Dη are both
block-diagonal over edges e ∈ E + and Dη acts as a scalar we Ig on each block.
Part (c). Because adXe is skew-symmetric on (g, ⟨·, ·⟩HS ), the operator P := − ad2Xe =
(adXe )∗ adXe ⪰ 0 is symmetric positive semidefinite. Since Ge (U ) ⪰ λmin (Ge (U ))Ig , we have
P


1
Trg P 1/2 Ge (U )P 1/2
4
1
≥ λmin (Ge (U )) · Trg (− ad2Xe ) = λmin (Ge (U )) · RicG (Xe , Xe ),
4

⟨Xe , Qe (U )Xe ⟩HS =

by Milnor’s formula [8]. When G is Abelian, adXe ≡ 0, so Qe (U ) ≡ 0 and KO′ Neill (U ) ≡ 0.

4

Universal Variational Bounds on Ge (U ), Adjoint π-Flux Tightness, and 2D Quenching

Theorem 1 reduces the entire non-Abelian gauge-orbit curvature boost to bounding the scalar-like
∗
E + (Λ) .
minimal eigenvalue λmin (Ge (U )) = λmin (Ae ∆+
0,U Ae ) uniformly over all connections U ∈ G
Theorem 2 (Universal Covariant Green’s Function Bounds, O(d−4 )-Tight Adjoint π-Flux Sandwich,
and 2D Quenching). Let d ≥ 2 and let G ⊂ U(MG ) be a compact connected Lie group.
(a) Universal 0-Step Bound (All Simple Graphs of Max Degree ≤ 2d). On every connected
finite simple graph Λ = (V, E + ) with |V | ≥ 3 and maximum vertex degree ≤ 2d (including
+
every torus ΛNΛ with NΛ ≥ 3, every free-boundary box, and Qd ), for every U ∈ GE (Λ) and
every edge e ∈ E + (Λ),

2 2
2 
λmin Ge (U ) ≥
1−
(14)
2d − 1
|V |
2
(and on Qd , which is d-regular, λmin (Ge (U )) ≥ d−1
(1 − 21−d )2 ).

(b) Asymptotically Optimal 1-Step Variational Bounds (Tori NΛ ≥ 5, Boxes Nµ ≥ 4,
and NΛ = 4 Tori). Define
c∗1 (d) :=

4d(2d + 1)
,
8d3 − 4d2 − 1

Sd :=

8d2 + 1
,
d(2d + 1)

csym
1 (d) :=

2d + 1
,
d(2d − 1)

Sdsym :=

8d
. (15)
2d + 1

On every periodic torus ΛNΛ with NΛ ≥ 5 and every free-boundary box dµ=1 {0, . . . , Nµ − 1}
+
with Nµ ≥ 4 (for all µ = 1, . . . , d), for every connection U ∈ GE (Λ) and every edge e ∈ E + (Λ),
the asymptotically optimal bound within the two-parameter (α, β) 1-step worst-case-energy
ansatz (minimizing Ed (α, β) as |V | → ∞) is
Q


λmin Ge (U ) ≥ c∗1 (d) 1 −


7

Sd 2
,
|V |

(16)


with 1 − Sd /|V | > 0 strictly for all d ≥ 2 and |V | ≥ 4d . On an NΛ = 4 periodic torus Λ4 ,
where the two collinear neighbors of e share a wrap-around edge closing a length-4 Polyakov
cycle, the same 1-step ansatz yields the symmetric bound


λmin Ge (U ) ≥ csym
1 (d) 1 −


Sdsym 2
,
|V |

(17)

with 1 − Sdsym /4d > 0 strictly for all d ≥ 2.
(c) O(d−4 )-Tight Upper Bound via Adjoint π-Flux and Harper-Hofstadter Walk Series.
For G = SU(2) (and SO(3)) on even-NΛ tori ΛNΛ (NΛ ≥P4), define the staggered adjoint π-flux
adj-π
connection U(x,µ)
:= (iσ3 )(1−sµ (x))/2 with sµ (x) := (−1)

λmin Qe (U adj-π )
lim
= gπ (d) :=
NΛ →∞
ρSU(2)


ν<µ

xν

[2, 7]. Then as NΛ → ∞,

d + cos2 k1
dd k
P
d
2
(2π)d
[−π,π]d d2 −
µ=1 cos kµ

Z

∞
1
4 X
Wd (2n)
,
=− +
d 2d − 1 n=0 (2d2 − d)2n

(18)

d

d u
−n · #{closed 2n-step walks on Zd } (with
where Wd (2n) := [−π,π]d ( dµ=1 cos uµ )2n (2π)
d = 4
Wd (0) = 1, Wd (2) = d/2). Thus the optimal 1-step lower bound c∗1 (d) satisfies the universal
5-step strict hierarchy

R

P

2d + 1
2d + 1
2
1
2
<
< c∗1 (d) <
+
< gπ (d) <
,
3
2d − 1
d(2d − 1)
d(2d − 1) d(2d − 1)
d−1

(19)

with matching O(d−4 ) sandwich gap gπ (d) − c∗1 (d) = 8d14 + O(d−5 ) (97.50% tight in 2D, 99.40%
in 3D, 99.77% in 4D; Table 1).
(d) Two-Dimensional Logarithmic Divergence vs. Adjoint-Flux Quenching. At U ≡ I
(and at every center-valued connection, including center π-flux U (π) ), on (Z/LZ)2 the gaugeorbit curvature operator satisfies Qe (I) = gfree (2, L)ρG Ig with gfree (2, L) = π2 ln L+O(1) → +∞
(whereas for d ≥ 3, gfree (d, L) → 4GZd (0) − 1/d < ∞). In contrast,
√ the non-Abelian adjoint
π-flux U adj-π opens the Harper-Hofstadter spectral gap 2d − 2 d in the E1 ⊕ E2 (π-flux)
sectors of ∆0,U (while leaving the E3 sector free and gapless) and asymptotically quenches
λmin (Qe )/ρSU(2) (attained on E3 for large L, whereas the E1 , E2 eigenvalues diverge as π1 ln L;
at L = 4 finite-size effects give gfree = 29/48 < 11/12) in 2D to the finite elliptic constant
R π/2
8
gπ (2) = − 21 + 3π
K(1/3) ∈ [0.872880, 0.872881], where K(k) := 0 (1 − k 2 sin2 θ)−1/2 dθ
denotes the complete elliptic integral of the first kind in the modulus convention k = 1/3
(parameter m = k 2 = 1/9).
Proof. Fix an edge e = (u → v) ∈ E + and a unit vector ξ ∈ g (∥ξ∥HS = 1). Let we := A∗e (ξ) ∈ gV ,
which equals ξ at u, Ad(Ue−1 )ξ at v, and 0 elsewhere. For any trial field ψ ∈ gV with ∆0,U ψ ̸= 0,
(0) ⊥
write ψ̃ := Π(ker d(0) )⊥ ψ. Since ∆0,U ψ̃ = ∆0,U ψ and ∆+
0,U is positive definite on (ker dU ) , CauchyU

Schwarz yields the exact variational lower bound

ξ, Ge (U )ξ HS = w̃e , ∆+
0,U w̃e HS ≥

⟨we , ψ⟩HS − ⟨we , Πker d(0) ψ⟩HS

2

U

⟨ψ, ∆0,U ψ⟩HS

,

(20)

whenever the numerator is non-negative.
(0)
(0)
Isometric Kernel-Projection Lemma. Let η ∈ ker dU with ∥η∥HS = 1. Because dU η = 0,
−1
ηy = Ad(U(x→y)
)ηx across every edge (x → y), and since Λ is connected, ∥ηx ∥2HS = 1/|V | is constant
(0)

across all x ∈ V . Hence the vertex evaluation map evu : ker dU → g, evu (η) := |V | ηu , is a linear
isometry into g. For any tree-transported trial field ψ defined by parallel transport of scalar weights
8

p


(0)

cx ≥ 0 along paths from u (ψx = cx Ad(Uγ−1
)ξ), every η ∈ ker dU satisfies ⟨ψx , ηx ⟩ = cx ⟨ξ, ηu ⟩, so
u→x
P
−1/2
⟨ψ, η⟩ = ( x cx )|V |
⟨ξ, evu (η)⟩ and ⟨we , η⟩ = 2|V |−1/2 ⟨ξ, evu (η)⟩. Summing over an orthonormal
(0)
basis {ηa } of ker dU and using that evu is an isometry yields
⟨we , Πker d(0) ψ⟩HS =
U

2

P

x cx

|V |

X
a

⟨ξ, evu (ηa )⟩

2

≤

2

P

x cx

|V |

.

(21)

Part (a). Take the 0-step trial field ψ = we (cu = cv = 1, cx = 0 otherwise). Then ⟨we , ψ⟩ = 2,
2
2
x cx = 2, and the edge e itself contributes ∥ψu − Ad(Ue )ψv ∥ = ∥ξ − ξ∥ = 0 to ⟨ψ, ∆0,U ψ⟩, while
each of the at most 2d − 1 other edges incident to u and at most 2d − 1 other edges incident to
v contributes 1, giving ⟨ψ, ∆0,U ψ⟩ ≤ 2(2d − 1). Substituting into (20) and (21) yields (14) (and
2(d − 1) on Qd ).
Part (b). Assume first that Λ = ΛNΛ with NΛ ≥ 5, where every edge e = (u → v) along
axis µ has 4d distinct vertices in its 1-step neighborhood {u, v} ∪ N (u) ∪ N (v): the 2 collinear
neighbors u − eµ , v + eµ (which are non-adjacent because v + eµ − (u − eµ ) = 3eµ ̸≡ ±eµ (mod NΛ )
for NΛ ≥ 5) and the 2(d − 1) orthogonal plaquette pairs (u + seν , v + seν ) (ν ̸= µ, s ∈ {+, −}),
with no additional edges among these 4d vertices since 2 ̸≡ ±1 (mod NΛ ). Define the anisotropic
1-step parallel-transported trial field ψ by ψu = ξ, ψv = Ad(Ue−1 )ξ, weight β ∈ [0, 1] on the 2
−1
collinear neighbors (ψu′ = β Ad(Uuu
′ )ξ), and weight α ∈ [0, 1] on the 4(d − 1) orthogonal neighbors
P
−1
−1
(ψu′ = α Ad(Uuu′ )ξ, ψv′ = α Ad(Uvv′ ) Ad(Ue−1 )ξ). Then ⟨we , ψ⟩ = 2 and x cx = 2 + 2β + 4(d − 1)α.
For the Dirichlet energy ⟨ψ, ∆0,U ψ⟩:
P

• Edge e contributes 0.
• Each of the 2 collinear neighbors has 1 edge to {u, v} (energy (1 − β)2 ) and 2d − 1 edges to
vertices outside supp ψ (energy (2d − 1)β 2 ).
• Each of the 2(d − 1) orthogonal pairs (u′ , v ′ ) has 2 edges to {u, v} (energy 2(1 − α)2 ), 1
plaquette-closing edge (u′ → v ′ ) whose worst-case energy over arbitrary holonomy UP is
∥αξ − α Ad(UP )ξ∥2 ≤ 4α2 , and 2(2d − 2) edges to vertices outside supp ψ (energy 4(d − 1)α2 ),
totaling 2(1 − α)2 + 4dα2 per pair.
Summing gives ⟨ψ, ∆0,U ψ⟩ ≤ Ed (α, β) := 2(1 − β)2 + 2(2d − 1)β 2 + 2(d − 1)[2(1 − α)2 + 4dα2 ]. By
the exact complete-the-square identity (kernel-checked in Lean 4.36.0 for all d ≥ 2),
Ed (α, β) −


8d3 − 4d2 − 1
1 2
1 2
+ 4(d − 1)(2d + 1) α −
≥ 0.
= 4d β −
d(2d + 1)
2d
2d + 1

(22)

Setting the unique minimizer β ∗ = 1/(2d) and α∗ = 1/(2d + 1) within this two-parameter ansatz
P
gives Ed (α∗ , β ∗ ) = 4/c∗1 (d) and x cx = 2 + 1/d + 4(d − 1)/(2d + 1) = Sd , proving (16) on ΛNΛ
Q
(NΛ ≥ 5). On any free-boundary box µ {0, . . . , Nµ − 1} with Nµ ≥ 4, no wrap-around edges exist,
so restricting the same 1-step formula to the vertices present in the box creates no shortcuts and only
P
deletes non-negative terms from both ⟨ψ, ∆0,U ψ⟩ ≤ Ed (α∗ , β ∗ ) and x cx ≤ Sd ; hence (16) holds
verbatim at every interior and boundary edge (with Sd < 4d verified for all d ≥ 2 in Lean 4.36.0).
Finally, on an NΛ = 4 periodic torus Λ4 , the collinear neighbors u−eµ ≡ u+3eµ and v +eµ = u+2eµ
are connected by one wrap-around edge closing a length-4 Polyakov cycle of arbitrary holonomy;
this replaces two outside edges (energy 2β 2 ) by one cycle-closing edge of worst-case energy 4β 2 ,
giving 2(1 − β)2 + 4dβ 2 for the collinear pair as well. All 2d − 1 pairs then have identical worst-case
1
2
energy, yielding Edsym (α) = (2d − 1)[2(1 − α)2 + 4dα2 ] = 4d(2d−1)
2d+1 + 2(2d − 1)(2d + 1)(α − 2d+1 )
sym
sym
(kernel-checked in Lean 4.36.0), minimized at α = β = 1/(2d + 1) with 4/Ed = c1 (d) and
P
sym
< 4 < 4d , proving (17).
x cx = 2 + (4d − 2)/(2d + 1) = Sd
+
Part (c). At U = U adj-π ∈ SU(2)E , Ad(iσ3 ) = diag(−1, −1, +1) on su(2) = span{E1 , E2 , E3 }.
Thus ∆0,U splits into the free scalar Laplacian ∆0 on E3 and two identical copies of the staggered
P
Z2 π-flux Laplacian ∆π = 2dI − Tπ on E1 , E2 , where Tπ = dµ=1 Dµ , Dµ := Sµ + Sµ−1 , and
9


the π-flux magnetic translation operators satisfy Sµ Sν = −Sν Sµ for all µ =
̸ ν. Consequently
Dµ Dν + Dν Dµ = 0 (µ ̸= ν), so
Tπ2 =

d
X

Dµ2 =

µ=1

d
X

2 + Sµ2 + Sµ−2 .


µ=1

Because Sµ2 commutes with every Sν , Tπ2 is simultaneously diagonalized in Fourier space with
√
√
P
eigenvalues 4 dµ=1 cos2 kµ ≤ 4d, proving spec(∆π ) ⊂ [2d−2 d, 2d+2 d], which is strictly bounded
2
2 −1 and using ⟨δ , D f (T 2 )δ ⟩ =
away from 0 for all d ≥ 2. Writing ∆−1
0
1
π = (2d + Tπ )(4d − Tπ )
π e1
1
2
2
⟨δ
,
D
f
(T
)δ
⟩
gives,
on
e
=
(0
→
e
),
1
1
π 0
1
2 0
−1
(Ge1 )11 = (Ge1 )22 = 2⟨δ0 , ∆−1
π δ0 ⟩ + 2⟨δ0 , ∆π δe1 ⟩

−−−−−→

4d + 4 cos2 k1
dd k
= gπ (d).
P
d
2
(2π)d
[−π,π]d 4d2 − 4
µ=1 cos kµ

Z

NΛ →∞

By coordinate symmetry (cos2 k1 7→ d1
yields

1+cos(2kµ )
2
2
, substituting uµ = 2kµ
µ cos kµ ) and cos kµ =
2

P

∞
1
dd u
1
1
4 X
Wd (2n)
gπ (d) = − + 4d
=− +
,
Pd
d
2 − d)2n
2
d
d
(2π)
d
2d
−
1
(2d
[−π,π] 2d − d −
µ=1 cos uµ
n=0

Z

since odd powers vanish by parity and | µ cos uµ | ≤ d < 2d2 − d. Because | dµ=1 cos uµ | < d
almost everywhere on [−π, π]d , one has Wd (0) = 1 and Wd (2n) < d2n strictly for every n ≥ 1,
giving the strict upper bound
P

P

∞
1
1
4 X
1
4(2d − 1)
1
2d − 1
1
gπ (d) < − +
=− +
=− +
=
.
d 2d − 1 n=0 (2d − 1)2n
d (2d − 1)2 − 1
d d(d − 1)
d−1

On su(2), Qe = 12 (Tr(Ge )I − Ge ) (as − ad2X = 2(∥X∥2 I − X ⊗ X)), so Qe (U adj-π ) = diag( 12 (gπ +
gfree ), 21 (gπ + gfree ), gπ )ρSU(2) . We verify gfree (d) > gπ (d) strictly for all d ≥ 2: for d = 2,
P∞
−(m+1) Am and
gfree (2, L) → +∞ while gπ (2) < 1; for d ≥ 3, expanding ∆−1
m=0 (2d)
free
free =
P
∞
−1
−(m+1)
m
∆π = m=0 (2d)
Tπ as sums over lattice walks from 0 to 0 and from 0 to e1 (where edge
(0 → e1 ) has sign s1 (0) = +1), every walk contributes +1 in the free series and ±1 in the π-flux series
(the walk-level Kato-Simon diamagnetic inequality [5, 10]), while the 2(d − 1) three-step U-shaped
walks from 0 to e1 around plaquettes containing e1 and the 8 d2 four-step plaquette loops from 0
32(d)
to 0 carry sign −1 in Tπ versus +1 in Afree , yielding gfree (d) − gπ (d) ≥ 8(d−1)
+ (2d)25 > 0. Hence
(2d)4
the minimal eigenvalue on E3 converges to gπ (d)ρSU(2) . The remaining inequalities in (19) and the
4
2d+1
O(d−4 ) gap gπ (d) − c∗1 (d) = 8d14 + O(d−5 ) follow from the n = 0, 1 terms (− d1 + 2d−1
= d(2d−1)
and
Wd (2) = d/2) and the rational sub-hierarchy kernel-checked in Lean 4.36.0.
Part (d). At U ≡ I (or any center-valued connection, where Ad(Ue ) ≡ I), Ge (I) = gfree (d, L)Ig
P
P
with gfree (d, L) = L−d k̸=0 (1 + cos k1 )/( dµ=1 (1 − cos kµ )). By coordinate symmetry (cos k1 7→
1 Pd
µ=1 cos kµ ),
d
gfree (d, L) =

1 X
1
1 
1
1 
2
−
1
−
=
4G
(0)
−
1
−
,
d
P
(Z/LZ)
Ld k̸=0 dµ=1 (1 − cos kµ ) d
Ld
d
Ld

where G(Z/LZ)d (0) := L−d k̸=0 (2 dµ=1 (1 − cos kµ ))−1 is the zero-mean discrete-torus Green’s
1
function at the origin. In d = 2, the classical asymptotic G(Z/LZ)2 (0) = 2π
ln L + O(1) [9, 23] yields
2
gfree (2, L) = π ln L+O(1) → +∞, whereas for d ≥ 3 it converges to 4GZd (0)− d1 < ∞ (where GZ3 (0)
P

P

2

du dv/(2π)
is the Watson-Joyce lattice Green’s integral [1, 4]). At d = 2, gπ (2) = − 12 + 8 6−cos
u−cos v =
8
1
− 2 + 3π K(1/3), enclosed via the 13-term walk series (18) (n = 0 to 12) to [0.872880, 0.872881].

R

10


Table 1: Exact rational hierarchy of universal covariant Green’s function lower bounds vs. the
Harper-Hofstadter adjoint π-flux upper bound gπ (d) (Theorem 2) for d = 2 to 6.
d

2
0-step 2d−1

2d+1
1-step sym d(2d−1)

1-step opt c∗1 (d)

c∗1 /gπ

π-flux gπ (d)

1
Tail UB d−1

2 2/3 = 0.666667
5/6 = 0.833333
40/47 = 0.851064 [0.872880, 0.872881] 97.50%
3 2/5 = 0.400000 7/15 = 0.466667
84/179 = 0.469274 [0.472090, 0.472091] 99.40%
4 2/7 = 0.285714 9/28 = 0.321429
48/149 = 0.322148 [0.322896, 0.322897] 99.77%
5 2/9 = 0.222222 11/45 = 0.244444 220/899 = 0.244716 [0.244994, 0.244995] 99.89%
6 2/11 = 0.181818 13/66 = 0.196970 312/1583 = 0.197094 [0.197220, 0.197221] 99.94%

5

1
1/2
1/3
1/4
1/5

Breaking the 1/(8d) Link-Space Bakry-Émery Ceiling for GaugeInvariant Observables

We now combine Theorems 1 and 2 with Lemma 2.2(a) to establish volume-uniform functional
inequalities and explicit exponential decay of truncated correlations for all smooth gauge-invariant
observables strictly beyond the sharp 1/(8d) link-space Bakry-Émery ceiling.
Theorem 3 (Non-Abelian Gauge-Invariant Bakry-Émery Regimes Beyond 1/(8d) for Wilson
Lattice Yang-Mills). Let d ≥ 2 and let G ∈ {SU(N ≥ 2), SO(N ≥ 3), Sp(N ≥ 1)} with ρG given
by (2) and c∗1 (d), Sd given by (15). Let Λ be a periodic torus ΛNΛ (NΛ ≥ 5) or a free-boundary box
Qd
∗
∗
2
µ=1 {0, . . . , Nµ − 1} (Nµ ≥ 4), and set c1 (d, |V |) := c1 (d)(1 − Sd /|V |) . Define the asymptotic
gauge-invariant Bakry-Émery threshold

∗
βinv
(d, G) := 1 + c∗1 (d)

 ρG

4dMG

=

 3
8d + 4d2 + 4d − 1



,


8d(8d3 − 4d2 − 1)



 (8d3 + 4d2 + 4d − 1)(N − 2)

G = SU(N ≥ 2),
,


16dN (8d3 − 4d2 − 1)





(8d3 + 4d2 + 4d − 1)(N + 1)


,

3
2

16dN (8d − 4d − 1)

G = SO(N ≥ 3),

(23)

G = Sp(N ≥ 1),

which strictly exceeds the divergence-corrected link-space ceiling ρG /(4dMG ) by the O’Neill factor
1 + c∗1 (d). Comparing against the all-observable threshold ρG /(8(d − 1)MG ) of Shen, Zhu, and
+
Zhu [26] (which applies to all smooth functions on GE , whereas the present theorem restricts
to G-invariant observables), the combined ratio factors into the Hessian tightening 2(d−1)
times
d
∗ (d, G), for all sufficiently large
1 + c∗1 (d), equaling 2 − d(8d38d−2
(Table
2).
Whenever
|β
|
<
β
tH
inv
−4d2 −1)
|V | one has
κinv (|V |) := 1+c∗1 (d, |V |) ρG −4dMG |βtH | > 0 −−−−→ κinv := 1+c∗1 (d) ρG −4dMG |βtH | > 0, (24)


|V |→∞

and the Wilson measure µΛ,β (1) satisfies all four inequalities uniformly for all smooth G-invariant
+
observables F, F1 , F2 ∈ C ∞ (GE (Λ) )G :
(a) Gauge-Invariant Logarithmic Sobolev Inequality: EntµΛ,β (F 2 ) ≤ κinv2(|V |)
(b) Gauge-Invariant Poincaré Spectral Gap: VarµΛ,β (F ) ≤ κinv1(|V |)

R

R

|∇F |2 dµΛ,β .

|∇F |2 dµΛ,β .

(c) Gauge-Invariant Herbst Concentration: For every r ≥ 0,
 κ (|V |) r 2 
inv

µΛ,β F − EµΛ,β F ≥ r ≤ exp −


2∥F ∥2Lip

.

(d) Explicit Exponential Decay of Truncated Gauge-Invariant Correlations: For βtH ̸= 0,

11


setting Boff := 6(d − 1)MG |βtH | and ηinv (|V |) := 12 arccosh 1 + κinv (|V |)/(2Boff ) > 0,


CovµΛ,β (F1 , F2 ) ≤


2
exp −ηinv (|V |) distE (supp F1 , supp F2 )
κinv (|V |)
× ∥∇F1 ∥L2 (µΛ,β ) ∥∇F2 ∥L2 (µΛ,β ) ,

(25)

where distE is graph distance on the line graph of Λ (at βtH = 0, µΛ,0 is product Haar measure
and Cov(F1 , F2 ) = 0 for disjoint supports).
(e) Infinite-Volume Weak-Limit Inheritance. Every infinite-volume subsequential weak limit
µ∞ of periodic-torus or free-boundary measures µΛ,β as Λ ↑ Zd inherits properties (a) to (d)
for all smooth local G-invariant observables F, F1 , F2 with asymptotic constants κinv > 0 and
ηinv = 12 arccosh(1 + κinv /(2Boff )) > 0.
On the fixed-volume NΛ = 4 periodic torus Λ4 , properties (a) to (d) hold identically whenever |βtH | <
(4)
sym d 2  ρG
sym
sym d 2
1 + csym
1 (d)(1 − Sd /4 ) 4dMG , with curvature constant κinv := (1 + c1 (d)(1 − Sd /4 ) )ρG −
4dMG |βtH | > 0.
Proof. Let (Pt )t≥0 be the reversible Langevin semigroup on the compact connected smooth manifold
P
+
GE (Λ) with generator L = e (∆e − ⟨∇e VΛ,β , ∇e ·⟩). Because the product bi-invariant metric and
VΛ,β are G-invariant, L commutes with the gauge action, so Pt preserves the closed subalgebra
+
C ∞ (GE (Λ) )G of smooth G-invariant observables. By standard elliptic regularity on compact
+
manifolds, Pt u is smooth on (0, ∞) × GE (Λ) with uniformly bounded spatial derivatives on
compact time intervals, and ergodicity of the positive-density measure µΛ,β yields Pt u → EµΛ,β [u]
smoothly as t → ∞.
+
Combining Theorem 1(a,c), Theorem 2(b), and Lemma 2.2(a), for every u ∈ C ∞ (GE (Λ) )G and
+
every U ∈ GE (Λ) we have
Γ2 (u, u)(U ) ≥ ∇u, RicG ·I + Q(U ) + Hess VΛ,β (U ) ∇u HS ≥ κinv (|V |) |∇u(U )|2 .


(26)

+

For part (a), let g ∈ C ∞ (GE (Λ) )G be strictly positive and set gt := Pt gR > 0 and ψt := log gt ; both
+
gt and ψt belong to C ∞ (GE (Λ) )G for all t ≥ 0. Differentiating
I(t) := gt log gt dµΛ,β twice along
R
the Bakry-Émery interpolation [16, 24] gives I ′ (t) = − gt |∇ψt |2 dµΛ,β and
′′

I (t) = 2

Z

gt Γ2 (ψt , ψt ) dµΛ,β ≥ 2κinv (|V |)

Z

gt |∇ψt |2 dµΛ,β = −2κinv (|V |)I ′ (t),

+

where (26) applies pointwise everywhere on GE (Λ) (including reducible strata) because ψt is
R
2
G-invariant. Integrating t ∈ [0, ∞) gives EntµΛ,β (g) ≤ 2κinv1(|V |) |∇g|
g dµΛ,β , and substituting

g = F 2 + ε (ε ↓ 0) proves
(a). Part (b) Rfollows identically by linearizing R(a) around F = 1 + δ F̃
d R
(or directly from dt |∇Pt F |2 dµ = −2 Γ2 (Pt F, Pt F ) dµ ≤ −2κinv (|V |) |∇Pt F |2 dµ). Part (c)
follows by the standard Herbst argument [24, Chapter 5] applied to the G-invariant functions
+
eλF/2 ∈ C ∞ (GE (Λ) )G (λ ∈ R).
+
+
For part (d), let F1 , F2 ∈ C ∞ (GE (Λ) )G , set ut := Pt F1 ∈ C ∞ (GE (Λ) )G , and define diagonal
weights we := exp(η distE (e, supp F1 )) and Dη := diag(we Ig ) with η = ηinv (|V |). Following the
weighted-L2 Bochner-Witten method [18, 19, 20, 22], differentiating 12 ∥∇e ut ∥2HS independently
along
each product factor e ∈ E + , multiplying by we2 , summing over e, integrating against µΛ,β (so
R
P
L(·) dµΛ,β = 0), and invoking our per-edge bound (10) (instead of discarding − e′ ∥∇e′ ∇e ut ∥2HS )
yields
Z
Z

1d
∥Dη ∇ut ∥2HS dµΛ,β ≤ −
Dη ∇ut , Dη HΛinv (U )Dη−1 Dη ∇ut dµΛ,β ,
2 dt
where HΛinv (U ) := RicG ·I + Q(U ) + Hess(VΛ,β )(U ). Crucially, although v := Dη ∇ut is no longer
horizontal (v ∈
/ HU ), the uniform coercivity HΛinv (U ) ⪰ κinv (|V |)I holds on the full tangent space
L
+
+
gE : by Theorem 1(c) and Theorem 2(b), Q(U ) = e Qe (U ) ⪰ c∗1 (d, |V |)ρG I on all of gE , while
12


+

the operator-norm bound ∥ Hess(VΛ,β )(U )∥op ≤ 4dMG |βtH | of Lemma 2.2(a) holds on all of gE .
By the exact commutation (11), Dη Q(U )Dη−1 = Q(U ) introduces zero off-diagonal weight distortion.
Only the off-diagonal plaquette Hessian blocks He,e′ = Hesse,e′ (VΛ,β ) (e =
̸ e′ ) are conjugated by Dη :
two links sharing a plaquette lie at line-graph distance distE (e, e′ ) ≤ RV = 2 (opposite plaquette
edges have distance 2), each link lies in at most 2(d − 1) plaquettes with 3 other links each, and each
P
off-diagonal plaquette block obeys ∥HP ;e,e′ ∥op ≤ 1, giving e′ ̸=e ∥He,e′ ∥op ≤ 6(d−1)MG |βtH | = Boff .
Writing v := Dη ∇ut , symmetrizing Dη HΛinv Dη−1 , and applying Cauchy-Schwarz and Schur’s test
gives
v, (Dη HΛinv Dη−1 )v ≥ κinv (|V |)∥v∥2 − cosh(2η) − 1 Boff ∥v∥2 =


κinv (|V |)
∥v∥2 ,
2

by our choice of η = ηinv (|V |). Grönwall’s inequality gives ∥Dη ∇P
F ∥ 2 ≤ e−κinv (|V |)t/2 ∥∇F1 ∥L2
R ∞t 1 L
(since we = 1 on supp F1 ), and substituting into CovµΛ,β (F1 , F2 ) = 0 ⟨∇F2 , ∇Pt F1 ⟩L2 dt yields (25).
+
d
Finally, for part (e), since GE (Z ) is compact (Tychonoff’s theorem), any sequence of periodictorus or free-boundary measures µΛk ,β has weak subsequential limits µ∞ , and every smooth local
G-invariant observable F, F1 , F2 depends on finitely many links so (a) to (d) pass directly to µ∞
with constants κinv and ηinv .
Remark 5.1 (Boundary Conditions and Full DLR Uniqueness Beyond 1/(8d)). For a finite box ΛR
with an arbitrary fixed non-gauge-invariant external boundary configuration Uext , the residual gauge
symmetry preserving Uext is the Dirichlet subgroup G0 (ΛR ) = {g ∈ GV (ΛR ) : g|∂ΛR = I}, which
acts trivially on edges with both endpoints in ∂ΛR . Consequently, Qe (U ) vanishes on boundaryonly links under fixed Uext , whereas on periodic tori and free-boundary boxes all vertices remain
gauge-active. Theorem 3(e) therefore establishes volume-uniform gauge-invariant LSI, Poincaré,
Herbst concentration, and exponential correlation decay on all periodic-torus and free-boundary
Gibbs states and all their infinite-volume weak limits µ∞ , without claiming full DLR uniqueness
across arbitrary fixed non-gauge-invariant external boundary conditions above 1/(8d).

∗ (d, G) (Theorem 3) compared against
Table 2: Exact gauge-invariant Bakry-Émery thresholds βinv
the divergence-corrected link-space ceiling 1/(8d) and the all-observable threshold of Shen, Zhu,
+
∗ covers G-invariant
and Zhu [26] (SZZ23; covering all smooth observables on GE , whereas βinv
observables). Decimals use round-half-up (4 digits for ratios, 5 digits for couplings).

d SZZ23 SU(N )

Link 1/(8d)

∗
Ours SU(N ) βinv

vs. Link vs. SZZ23 SU(3) βW

2 1/16 = 0.06250 1/16 = 0.06250
87/752 = 0.11569
1.8511×
3 1/32 = 0.03125 1/24 = 0.04167 263/4296 = 0.06122 1.4693×
4 1/48 = 0.02083 1/32 = 0.03125 197/4768 = 0.04132 1.3221×
5 1/64 = 0.01563 1/40 = 0.02500 1119/35960 = 0.03112 1.2447×
6 1/80 = 0.01250 1/48 = 0.02083 1895/75984 = 0.02494 1.1971×

6

1.8511×
1.9590×
1.9832×
1.9915×
1.9952×

1.04122
0.55098
0.37185
0.28006
0.22446

SO(4) / Sp(2)
0.02892 / 0.08677
0.01530 / 0.04591
0.01033 / 0.03099
0.00778 / 0.02334
0.00623 / 0.01870

Exact Single-Loop Quotient Law and 4D O(a2 )-Improved Actions

Theorem 4 (Exact Single-Loop Quotient Curvature Law and 4D O(a2 )-Improved Actions).
(a) Exact L-Link Single-Loop SU(2) Quotient Curvature Law. Consider an isolated oriented
L-link simple cycle CL (L ≥ 3) with G = SU(2) (ρSU(2) = 1) and loop holonomy W = U1 · · · UL
having eigenvalues e±iα (α ∈ [0, π]).
(i) For every regular holonomy α ∈ (0, π), dim HU = 1, KHV (U ) = 0, and the vertical-Hessian
(L)
curvature operator KVV (U ) acts on HU as the exact scalar
(L)

KVV (α) = L cot2 α + (L − 1),
13

(L)

RicSU(2) +KVV (α) =

L
≥ L,
sin2 α

(27)


reproducing identically the exact Weyl-denominator curvature −2(log sin α)′′ of the reduced
2
conjugacy-class
pmeasure sin α dα on the convex interval (0, π) in the horizontal quotient
metric ds = 2/L dα. In particular, for a single plaquette Q2 (L = 4) with action
2
4βtH cos α dα, whose
−2βtH Re Tr UP , the reduced measure on√(0, π) is proportional
√ to sin α e ′′
effective potential Veff (s) = −2 log sin( 2 s) − 4βtH cos( 2 s) satisfies Veff (s) = sin42 α +
8βtH cos α ≥ 4(1 − 2|βtH |), yielding exact gauge-invariant LSI and Poincaré inequalities up
to |βtH | < 1/2 (4× the link-space ceiling 1/8).
(ii) At the singular reducible stratum α ∈ {0, π} (W = ±I2 ), dim HU jumps from 1 to 3,
(L)
KHV (U ) = 0, and KVV drops discontinuously from +∞ to the exact finite scalar
(L)

(L)

KVV (0) = KVV (π) =

(L − 1)(L − 2)
I3
3L

(28)

(yielding 12 I3 on Q2 at L = 4 and 10
9 I3 on a 1 × 2 rectangle at L = 6). On an isolated cycle
CL , every smooth G-invariant class function u satisfies ∇u = 0 identically at W = ±I2 ,
so the singular drop (28) is not tested by ∇u on CL itself, while it governs the pointwise
operator spectrum of Qe (U ) on su(2) (and enters multi-loop lattices where a single plaquette
can satisfy UP = ±I2 without forcing ∇e u = 0).
(b) Pure-Gauge O(a2 )-Improved Actions in 4D. Consider the improved measure dµimp
Λ,β (U ) ∝
Q
exp(MG βtH Simp (U )) e dUe on a periodic torus ΛNΛ (NΛ ≥ 5) or free-boundary box (Nµ ≥ 4),
with Mimp (d; c0 , c1 ) as in (7). Whenever
∗
|βtH | < βimp,inv
(d, G; c0 , c1 ) := 1 + c∗1 (d)


ρG
,
MG · Mimp (d; c0 , c1 )

(29)

for all sufficiently large |V | (and on every infinite-volume weak limit µ∞ for local smooth
G-invariant observables), all four conclusions of Theorem 3 hold for all smooth G-invariant
observables with κimp,inv (|V |) = (1 + c∗1 (d, |V |))ρG − MG |βtH |Mimp > 0, interaction radius
RV = 3 (opposite short edges of a 1 × 2 rectangle lie at line-graph distance 3), Boff =
(6(d−1)|c0 |+30(d−1)|c1 |)MG |βtH |, and decay rate ηimp,inv = 13 arccosh(1+κimp,inv /(2Boff )) > 0
sym d 2
∗
(and on the fixed torus Λ4 , with csym
1 (d)(1 − Sd /4 ) in place of c1 (d, |V |)). Defining the selfdefined direct per-loop link-space Hessian baseline Mnaive (d; c0 , c1 ) := 8(d − 1)|c0 | + 36(d − 1)|c1 |
(without divergence cancellation or O’Neill curvature; not a published threshold in the literature),
in 4D the threshold (29) combines the divergence-corrected Hessian gain Mnaive /Mimp with
the O’Neill factor 1 + c∗1 (4) = 197/149 = 1.3221× to exceed 2× the direct per-loop baseline
ρG /(MG Mnaive ) across all three canonical actions: 2.0037× for tree-level Symanzik [17],
2.0157× for Iwasaki [15], and 2.0215× for canonical QCD-TARO DBW2 [21] (Table 3).
Proof. Part (a). By gauge invariance on CL , conjugate U to the uniform gauge U0 = · · · =
α
UL−1 = exp( L
iσ3 ), so W = exp(αiσ3 ). In the HS-orthonormal basis {E1 , E2 , E3 } of su(2) with
√
E3 = iσ3 / 2, Ad(Uk ) fixes E3 and rotates the (E1 , E2 )-plane (identified with C) by angle 2α/L per
(0)
(0)
link. For α ∈ (0, π), e2iα ̸= 1, so dU |CL is invertible (real rank 2L), while dU |E L is the untwisted
3
cycle difference (rank L−1), giving dim VU = 3L−1 and dim HU = 1, spanned by the unit horizontal
vector X0 = L−1/2 (E3 , . . . , E3 ). Since any skew-symmetric 1 × 1 matrix vanishes, KHV = 0, so by
(L)
Theorem 1(a) and cyclic symmetry, KVV (α) = ⟨X0 , Q(U )X0 ⟩ = ⟨E3 , Qe0 (U )E3 ⟩ = g⊥ (α), where
(0)
g⊥ (α) is the diagonal entry of Ge0 on E1 (and E2 ). Diagonalizing dU |CL in the L-point Fourier
basis ψm (j) = L−1/2 e2πijm/L (m = 0, . . . , L − 1) gives eigenvalues |1 − eiωm |2 = 4 sin2 (ωm /2) for
∆0,U and |Ae0 ψm |2 = L4 cos2 (ωm /2) with ωm := 2α+2πm
, hence
L
g⊥ (α) =

 α + πm 
X
1 L−1
cot2
.
L m=0
L

Differentiating the classical partial-fraction identity L−1
m=0 cot(x + πm/L) = L cot(Lx) with rePL−1
2
2
2
spect to x yields m=0 csc (x + πm/L) = L csc (Lx), and subtracting L from both sides gives
P

14


2
2
2
m=0 cot (x + πm/L) = L cot (Lx) + L(L − 1).

Evaluating at x = α/L and dividing by L
proves (27) (with algebraic polynomial certificates at L = 3, 4 kernel-checked in Lean 4.36.0).
On Q2 (L = 4), every smooth G-invariant function reduces to a smooth even function of α on
the convex interval (0, π) with reduced measure
proportional to sin2 α e4βtH cos α dα; changing α
p
along X0 has horizontal arc length ds = 2/L dα = √12 dα, so the effective potential Veff (s) =
√
√
4
′′ (s) =
−2 log sin( 2 s)−4βtH cos( 2 s) is strictly κ-convex with Veff
+8βtH cos α ≥ 4(1−2|βtH |),
sin2 α
yielding exact one-dimensional Bakry-Émery LSI and Poincaré inequalities [24] up to |βtH | < 1/2. At
P
(0)
(L−1)(L−2)
2
α ∈ {0, π}, Ad(Uk ) ≡ I, so the m = 0 mode drops into ker dU and L−1
m=1 cot (πm/L) =
3
PL−1
(obtained by taking x → 0 in m=1 cot2 (x + πm/L) = L2 cot2 (Lx) − cot2 x + L(L − 1) via cot2 u =
u−2 − 23 + O(u2 )), proving (28). Moreover, since every smooth class function u(W ) = ũ(α(W )) is
conjugation-invariant, its differential at the central elements W = ±I2 is an Ad(SU(2))-invariant
linear functional on su(2) and therefore vanishes identically (∇u = 0).
Part (b). Identical to Theorem 3, substituting Lemma 2.2(b) in place of (6) and noting
that opposite short edges of a 1 × 2 rectangle lie at line-graph distance RV = 3 with Boff ≤
(6(d − 1)|c0 | + 30(d − 1)|c1 |)MG |βtH |. The 4D ratios relative to Mnaive are derived directly from
the closed-form definitions of Mnaive and Mimp in Layer 1 and Lean 4.36.0.
PL−1

Table 3: Exact 4D pure-gauge O(a2 )-improved Bakry-Émery thresholds (Theorem 4(b)), comparing
∗
βimp,inv
against both the divergence-corrected link-space bound ρG /(MG Mimp ) (1.3221× O’Neill
factor) and the self-defined direct per-loop link-space baseline ρG /(MG Mnaive ).
Action

(c0 , c1 )

Wilson [6]
(1, 0)
Symanzik [17]
(5/3, −1/12)
Iwasaki [15]
(3.648, −0.331)
DBW2 [21]
(12.2704, −1.4088)
Pure 1 × 2
(0, 1)

7

∗
Link SU(N ) Gauge-Inv. SU(N ) βimp,inv

0.03125
0.01546
0.00618
0.00171
0.00595

197/4768 = 0.04132
591/28906 = 0.02045
24625/3012631 = 0.00817
123125/54408244 = 0.00226
197/25032 = 0.00787

SU(3) βW vs. Link vs. Naive
0.37185
0.18401
0.07357
0.02037
0.07083

1.3221×
1.3221×
1.3221×
1.3221×
1.3221×

1.9832×
2.0037×
2.0157×
2.0215×
1.6999×

Four-Layer Verification Architecture and Concordance

We separate what is proved analytically on paper from what is certified mechanically across four
explicitly delimited layers:
1. Layer 1 (Exact Zero-Float Rational Verifier, scripts/verify_zero_float.py): Pure
fractions.Fraction and int script audited by Python’s ast module (AST_AUDIT=(0, 0, 0),
confirming zero float literals, float() calls, or float-returning imports, paired with runtime
Fraction type checks) and replaying certs/exact_q_cert.json byte-identically (--check).
Independently verifies: (i) the 1-step variational energies at the optimal parameters (both
anisotropic c∗1 (d) and NΛ = 4 symmetric csym
1 (d); combinatorial neighbor accounting is verified
independently in Layer 3) and the 13-term exact rational closed-walk series Wd (2n) (n = 0 to
12) with rigorous tail enclosures [gπlo (d), gπhi (d)] and rounded midpoint tightness percentages
for d = 2 to 6; (ii) exact rational Gaussian elimination and Moore-Penrose pseudoinverse
∗
2
computation of Ae ∆+
0,U Ae on Q2 (1/2), Q3 (5/8), Q4 (29/48), (Z/4Z) (free 29/48, π-flux
11/12), and (Z/4Z)3 (free 887/1920, π-flux 107/224), plus the d = 4 L = 4 Bloch sum
(4723/14560); (iii) exact rational verification of the L = 4 cotangent identity and singular
α = 0 values; and (iv) deterministic exact-rational generation (with consistent round-half-up
decimals) of Tables 1, 2, and 3.
2. Layer 2 (Pure-Init Lean 4.36.0 Certificates, lean/M4Paper25.lean): Self-contained
Lean 4.36.0 development (leanprover/lean4:v4.36.0, 20 explicitly audited theorems: 7
reflection-ring infrastructure lemmas and 13 substantive paper-facing algebraic, variational,
15


and first-principles matrix theorems; zero Mathlib, zero sorry, zero Classical.choice, zero
native_decide, and zero Lean.ofReduceBool), built with lake build --wfail, audited
via lean/AuditAxioms.lean (strictly {propext, Quot.sound}, {propext}, or zero axioms),
and rechecked via lake env leanchecker --fresh M4Paper25. All universally quantified
polynomial theorems in Lean quantify over Int (transferring to R[x] by the elementary fact
that a polynomial vanishing on Z vanishes identically). Lean certifies the 1-step variational
complete-the-square identities (both anisotropic and NΛ = 4 symmetric), the 4-step rational
sub-hierarchy (excluding the transcendental integral gπ (d), which is bounded analytically in
Theorem 2(c) and rationally enclosed in Layer 1), the elementary kernel-loss positivity Sd < 4d ,
the
√ SZZ23 ratio identity, the L = 4 and reduced L = 3 cotangent polynomial identities (with the
3 conjugate-pair reduction for L = 3 verified symbolically in Layer 3), the Lemma 2.2 L = 6
rectangle polynomial identity, first-principles Q2 , Q3 , and (Z/4Z)2 free/π-flux Moore-Penrose
Green’s matrices (including explicit symmetry GT = G and both-sided projection identities
∆G = G∆ = c(I − J/n) uniquely identifying ∆+ ), and 4D improved-action ratios derived
from symbolic definitions, while the Riemannian Killing-field calculus, Bochner-semigroup
interpolation, Harper-Hofstadter Fourier diagonalization, and Milnor Ricci constants are proved
analytically in Sections 2 to 6 and Appendix A.
3. Layer 3 (Independent Numerical and Symbolic Evidence Suite, tests/test_all.py):
15-test pytest -v -W error suite providing independent numerical and SymPy validation
across live matrix Lie groups (U(1), SU(2), SU(3), SO(4), and 10-dimensional Sp(2) ⊂ U(4)):
direct verification of the Bochner-O’Neill vertical-Hessian identities, per-edge weighted Bochner
inequality and spatial-weight commutation Dη QDη−1 = Q on Q3 , Abelian U(1) vanishing, 1-step
lower bounds on (Z/4Z)2 , (Z/5Z)2 , and free boxes {0, 1, 2, 3}2 , 2D logarithmic divergence and
adjoint π-flux quenching (both exact L = 4 matrix check and large-L Bloch convergence up
to L = 64 toward gπ (2)), live demonstration on (Z/4Z)2 at U (π) and βtH = 0.085 > 1/16
where link-space Bakry-Émery fails (−0.36 < 0) while gauge-invariant Bakry-Émery succeeds
(+0.244 > 0 via QH , +0.647 > 0 via KO′ Neill ), single-loop cotangent law for L = 3 to 6,
Appendix A circulant spectrum on U(4) and global divergence-corrected Wilson and O(a2 )improved lattice Hessian bounds on (Z/4Z)2 and on the 3D free-boundary box {0, 1, 2}3
(covering both branches
√ of Mimp ), and SymPy verification of all core algebraic identities
(including the L = 3 3 conjugate reduction).
4. Layer 4 (Cryptographic Integrity): SHA-256 manifest (SHA256SUMS) covering all repository
files and the compiled PDF.

A

Complete Self-Contained Proof of Lemma 2.2

We prove Lemma 2.2 from first principles in four steps: (1) exact second-order loop-Hessian
expansion, (2) explicit corner-orientation sign bookkeeping for the covariant divergence term,
(3) exact decoupling and diagonalization of the corner-corrected L-link loop Hessian into L × L
Hermitian twisted circulant blocks for L = 4 and L = 6, and (4) global vertex-and-corner counting
on periodic tori and free-boundary boxes.
Step 1: Exact Hessian of a Simple Oriented L-Link Loop. Let C = (es11 , . . . , esLL ) (L ≥ 4)
be a simple oriented closed loop of distinct edges em ∈ E + (Λ) with signs sm ∈ {+1, −1}, traversing
s

e 1

s

s

e L

e 2

1
2
L
vertices x0 −−
→ x1 −−
→ · · · −−
→ xL = x0 with directed link variables Vm := Uesmm ∈ G ⊂ U(MG )
+
and holonomy W := UC = V1 V2 · · · VL . Along the geodesic Ue (t) = etXe Ue (X ∈ gE ), one has
Vm (t) = etXem Vm , where the directed left-tangent at vertex xm−1 is

Xem ,
sm = +1,
−1
− Ad(Uem )Xem , sm = −1,

(
e m :=
X

16

e m ∥HS = ∥Xe ∥HS .
∥X
m


Table 4: Verification concordance mapping Lemma 2.2 and Theorems 1 to 4 to their Lean 4.36.0
pure-Init certificates (13 substantive paper-facing theorems backed by 7 reflection-ring lemmas)
and analytic / Layer 1 / Layer 3 verification.
Result

Lean 4.36.0 Certificates (Pure-Init)

Analytic Proofs and Layers 1 / 3 Checks

Lemma 2.2

lemma22_rectangle_L6_
polynomial_identity

Theorem 1

(Pure Riemannian/Lie-algebraic theorem;
analytic proof in Sec. 3)

Theorem 2

one_step_variational_complete_square,
one_step_torus_L4_symmetric_
complete_square,
midpoint_green_hierarchy_all_d,
kernel_projection_constant_
and_positivity_all_d,
q2_first_principles_
laplacian_and_green,
q3_first_principles_
laplacian_and_green,
t2_L4_pi_flux_first_principles_exact,
t2_L4_free_first_principles_exact
gauge_inv_exceeds_link_space_
and_szz23_ratio_all_d

Complete self-contained proof in Appendix A;
Lean certifies the L = 6 polynomial identity
over Z[x]; Layer 3 checks L = 4, 6 circulant
spectra on U(4) and global Wilson/improved
bounds on (Z/4Z)2 and {0, 1, 2}3 (both
branches of Mimp ).
Sec. 3 proves Killing derivative,
Bochner-O’Neill splitting, per-edge Bessel
bound, and weight commutation; Layer 3
verifies live on Q3 for
SU(2), SU(3), SO(4), Sp(2), U(1).
Lean proves both anisotropic and NΛ = 4
symmetric complete-the-square optimality, the
4-step rational sub-hierarchy (excluding
transcendental gπ ), Sd < 4d , and
first-principles Q2 , Q3 , and (Z/4Z)2 Green’s
matrices; Layer 1 checks 13-term Wd (2n)
enclosures and (Z/4Z)3 ; Layer 3 checks 2D
2
ln L, (Z/5Z)2 , and boxes.
π

Theorem 3

Theorem 4

single_loop_L4_cotangent_
algebraic_identity,
single_loop_L3_cotangent_
algebraic_identity,
improved_4d_breaks_2x_naive_from_defs

17

Lean proves all-d strict expansion over 1/(8d)
and exact SZZ23 ratio identity; Sec. 5 proves
gauge-invariant LSI, Poincaré, Herbst, and
weighted-L2 decay; Layer 3 tests
βtH = 0.085 > 1/16 at U (π) on (Z/4Z)2 .
Lean proves the L = 4 and reduced L = 3 √
cotangent identities over Z (with the L = 3 3
reduction verified symbolically in Layer 3) and
4D ratios relative to mNaive; Sec. 6 proves
all-L DFT law; Layer 3 tests L = 3 to 6 and
α = 0 drop.


Defining the prefix products Pm−1 := V1 · · · Vm−1 (P0 = I, PL = W ) and basepoint-transported
e m P −1 ∈ g (∥Ym ∥HS = ∥Xe ∥HS ) yields W (t) = etY1 etY2 · · · etYL W . Differtangents Ym := Pm−1 X
m
m−1
entiating twice at t = 0 gives, for ϵ ∈ {−1, +1},
L
h X

Hess ϵ Re Tr UC [X, X] = ϵ Re Tr


m=1

Ym2 + 2

X


i

(30)

Yj Yk W .

1≤j<k≤L

Step 2: Orientation-Sign Bookkeeping for the Corner Divergence Term. For each vertex
x ∈ V and signed coordinate direction ±µ (µ ∈ {1, . . . , d}), define the outgoing directed tangent
from x along ±µ (whenever that incident edge exists in Λ) by
(x)

(x)

−1
Z−µ := − Ad U(x−e
X(x−eµ →x) .
µ →x)

Z+µ := X(x→x+eµ ) ,
(0)

(x)


(x)

(0)

(x)

(x)

From (3), ⟨X, dU ϕ⟩HS = x∈V ⟨ µ (Z+µ +Z−µ ), ϕx ⟩HS , so ((dU )∗ X)x = µ (Z+µ +Z−µ ) (summing
over incident directions at x). At the m-th vertex xm of C (m = 1, . . . , L, with xL = x0 and
e m+1 = P −1 Ym+1 Pm , while the outgoing tangent
VL+1 = V1 ), the outgoing tangent along Vm+1 is X
m
−1
−1
−1
e m = −P Ym Pm for both orientations sm ∈ {+1, −1} (for
backwards along Vm is − Ad(Vm )X
m
e m ; for sm = −1, Vm = U −1 and
sm = +1, Vm = Uem and − Ad(Ue−1
)Xem = − Ad(Vm−1 )X
em
m
P

P

P

(x )

(x )

e m ). Hence the cross-term −2⟨Z m , Z m ⟩HS
Xem = − Ad(Uem )(− Ad(Ue−1
)Xem ) = − Ad(Vm−1 )X
out
in
m
(0)

arising from −∥((dU )∗ X)xm ∥2HS at vertex xm equals +2⟨Ym , Ym+1 ⟩HS for 1 ≤ m ≤ L − 1 and
+2⟨W −1 YL W, Y1 ⟩HS at m = L. Summing over all L vertices of C gives the corner divergence form
CCdiv [X, X] := 2

L−1
X

⟨Ym , Ym+1 ⟩HS + 2⟨W −1 YL W, Y1 ⟩HS .

(31)

m=1

Step 3: Exact Decoupling into L × L Twisted Circulant Blocks and Spectrum for
e C,ϵ [Y, Y ] := Hess(ϵ Re Tr UC )[X, X]+
L = 4, 6. Consider the corner-corrected loop quadratic form H
div
CC [X, X] extended to all skew-Hermitian L-tuples Y = (Y1 , . . . , YL ) ∈ u(MG )L (since g ⊂ u(MG )
with the same Hilbert-Schmidt norm, any lower bound on u(MG )L restricts directly to gL ). Choose
a unitary eigenbasis of W ∈ U(MG ) in which W = diag(eiθ1 , . . . , eiθMG ), and write Ym = (ym;a,b )
P
P PL
2
2
with ym;b,a = −ym;a,b and ym;a,a = irm;a (rm;a ∈ R). Then L
m=1 ∥Ym ∥HS =
a
m=1 rm;a +
P
PL
P
e C,ϵ [Y, Y ] completely
2 a<b m=1 |ym;a,b |2 , and Tr(Yj Yk W ) = − a,b yj;a,b yk;a,b eiθa decouples H
into independent L-dimensional sectors indexed by 1 ≤ a ≤ b ≤ MG :
• Cartan sectors (a = b): setting ϕ := θa , ψ := 0, the vector r = (r1;a , . . . , rL;a ) ∈ RL contributes
rT H (L,ϵ) (θa , 0)r.
• Root sectors (1 ≤ a < b ≤ MG ): setting zm := ym;a,b ∈ C, ϕ := (θa + θb )/2, and ψ :=
(θa − θb )/2, one has eiθa + e−iθb = 2 cos ϕ eiψ , cos θa + cos θb = 2 cos ϕ cos ψ, and (W −1 YL W )a,b =
e−2iψ zL . Combining (a, b) and (b, a) gives 2z † H (L,ϵ) (ϕ, ψ)z (matching the norm 2∥z∥2 ), where
H (L,ϵ) (ϕ, ψ) ∈ CL×L is the Hermitian matrix (indexed 0 ≤ j, k ≤ L − 1)



−ϵ cos ϕ cos ψ,

(L,ϵ)
Hj,k (ϕ, ψ) := −ϵ cos ϕ e−iψ + δk,j+1 + δj,0 δk,L−1 e−2iψ ,


−ϵ cos ϕ e+iψ + δ
+2iψ ,
j,k+1 + δj,L−1 δk,0 e

j = k,
j < k,
j > k.

(32)

For each m ∈ {0, . . . , L − 1}, set αm := (ψ − πm)/L (so e2iαm L = e2iψ and eiψ = (−1)m eiLαm )
(m)
and define the orthogonal basis vectors v (m) ∈ CL by vk := e2iαm k . Let S be the twisted-shift
(m)
part of (32) and A := H (L,ϵ) − S. Direct evaluation gives (Sv (m) )j = (e2iαm + e−2iαm )vj =
(m)

2 cos(2αm )vj

for every j = 0, . . . , L − 1 (including j = 0 and j = L − 1 because e−2iψ e2iαm (L−1) =

18


(m)

e−2iαm ). For A, factoring out vj and substituting s = L − (j − k) in the k < j sum (using
eiψ e−2iαm (j−k) = e−iψ e2iαm s ) merges the two sums into a single j-independent geometric sum:
(Av (m) )j

L−1
X

−ϵ cos ϕ vj

s=1

= cos ψ + e−iψ
(m)

e2iαm s = cos ψ +

sin ψ
sin(Lαm )
sin(ψ − αm )
=
= (−1)m
sin αm
tan αm
tan αm

whenever sin αm ̸= 0 (and its smooth limit (−1)m L cos(Lαm )/ cos αm when sin αm = 0). Hence
H (L,ϵ) (ϕ, ψ) has exact eigenvalues
m
λ(L,ϵ)
m (ϕ, ψ) = 2 cos(2αm ) − ϵ(−1) cos ϕ ·

sin(Lαm )
tan αm

(m = 0, . . . , L − 1).

(33)

We now bound (33) from below for L = 4 and L = 6:
• Plaquettes (L = 4): Set c := −ϵ cos ϕ ∈ [−1, 1], t := cos(ψ/2), and s := sin(ψ/2). For
m = 0, 2, α0 = ψ/4 and α2 = ψ/4 − π/2, so 2 cos(2α0,2 ) = ±2t and sin(4α0,2 )/ tan α0,2 =
sin ψ/ tan(α0,2 ) = 2t(t ± 1) (using sin ψ = 2ts and cot(ψ/4) = (1 + t)/s, tan(ψ/4) = (1 − t)/s);
(4,ϵ)
thus 2 + λ0,2 = 2 ± 2t + 2ct(t ± 1) = 2(1 ± t)(1 ± ct) ≥ 0. Similarly for m = 1, 3, α1,3 = (ψ ∓ π)/4
(4,ϵ)

e P,ϵ ⪰ −2IP .
gives 2 cos(2α1,3 ) = ±2s and 2 + λ1,3 = 2(1 ± s)(1 ∓ cs) ≥ 0. Hence H

• 1×2 rectangles (L = 6): Because |ϵ(−1)m cos ϕ| ≤ 1, cos(2α) = 1−2 sin2 α, and sin(6α)/ tan α =
cos α · U5 (cos α) where U5 (u) = u(32u4 − 32u2 + 6) is the odd degree-5 Chebyshev polynomial
of the second kind, setting x := sin2 αm ∈ [0, 1] and y := 1 − x = cos2 αm ∈ [0, 1] gives
4 + λ(6,ϵ)
m (ϕ, ψ) ≥ (6 − 4x) −

√

√
y |U5 ( y)| = (6 − 4x) − 2y|16y 2 − 16y + 3|.

Since 6 − 4x ≥ 2 > 0 on [0, 1], non-negativity is equivalent to (6 − 4x)2 − 4y 2 (16y 2 − 16y + 3)2 ≥ 0,
which follows immediately from the exact polynomial identity (certified for all x ∈ Z in
Lean 4.36.0, hence identically in R[x])
(6 − 4x)2 − 4y 2 (16y 2 − 16y + 3)2 = 4x(16y 2 + 1) 6y 4 + 3xy 3 + 5x2 y 2 + 9x3 y + x4 ≥ 0.


e R,ϵ ⪰ −4IR for all m, ϕ, ψ, ϵ.
Hence H

Step 4: Global Vertex-and-Corner Counting on Tori and Free-Boundary Boxes. At
(0)
every vertex x ∈ V (Λ), expanding −∥((dU )∗ X)x ∥2HS yields
(0)

2

− ((dU )∗ X)x HS = −

X

(x)

(x)

∥Z+µ ∥2 + ∥Z−µ ∥2 − 2


µ

X
µ

(x)

(x)

⟨Z+µ , Z−µ ⟩ − 2

X

(x)

(x)
⟨Zsµ
, Ztν ⟩,

µ<ν, s,t∈{±}

with sums restricted to edges present in Λ. Every orthogonal corner (x, sµ, tν) present in Λ belongs
to exactly 1 plaquette P and at most 2 unoriented 1 × 2 rectangles R (exactly 2 on a torus NΛ ≥ 3
and at interior box corners, and ≤ 2 at box boundaries). Every collinear pair (x, +µ, −µ) belongs
to at most 2(d − 1) unoriented 1 × 2 rectangles having x as a straight mid-vertex (exactly 2(d − 1)
on a torus NΛ ≥ 3).
e P,ϵ ⪰ −2IP over all P ∈ P(Λ) cancels every orthogonal corner
• Part (a) (Wilson): Summing H
P
(0)
(x)
(x)
cross-term identically against −∥(dU )∗ X∥2 , leaving the collinear sum − x,µ ∥Z+µ + Z−µ ∥2HS ≥
P
(x) 2
(x) 2
2
x,µ (∥Z+µ ∥ + ∥Z−µ ∥ ) ≥ −4
e ∥Xe ∥HS . Since each link lies in at most 2(d − 1) plaquettes,
(0) (0) ∗
(0) (0)
Hess(ϵSW ) − dU (dU ) ⪰ (−2 · 2(d − 1) − 4)I = −4dI. Dropping −dU (dU )∗ ⪯ 0 for both
(π)
ϵ = ±1 yields ∥ Hess(SW )∥op ≤ 4d. On an even
P periodic torus ΛNΛ at uniform π-flux U , the
x
checkerboard horizontal vector X(x,µ) = (−1) ν̸=µ ν E attains −4d with equality.

−2

P

19


• Part (b) (O(a2 )-Improved): Write Simp = P |c0 |(sgn c0 Re Tr UP ) + R |c1 |(sgn c1 Re Tr UR )
e P,ϵ sgn c ⪰ −2|c0 |IP
and set γ := |c0 | + 2|c1 |. On a periodic torus ΛNΛ (NΛ ≥ 3), summing |c0 |H
0
e R,ϵ sgn c ⪰ −4|c1 |IR cancels every orthogonal corner identically (|c0 | + 2|c1 | = γ),
and |c1 |H
1
absorbs 2(d − 1)|c1 | of each collinear cross-term via the 2(d − 1) rectangles sharing each
P
(x)
(x)
straight mid-vertex, and leaves the collinear residual −2(|c0 | − 2(d − 2)|c1 |) x,µ ⟨Z+µ , Z−µ ⟩HS ≥
P
−2||c0 | − 2(d − 2)|c1 || e ∥Xe ∥2HS . Since each link lies in 2(d − 1) plaquettes and 6(d − 1)
P
unoriented 1 × 2 rectangles, summing with the diagonal term −2γ e ∥Xe ∥2HS yields
P

P

4(d − 1)|c0 | + 24(d − 1)|c1 | + 2γ + 2 |c0 | − 2(d − 2)|c1 | = Mimp (d; c0 , c1 ).
On a free-boundary box Λ ⊂ Zd , embed Λ into Zd and consider the set Rmiss of unoriented
1 × 2 rectangles R ⊂ Zd that are not contained in Λ yet share at least one edge with E + (Λ).
By Cartesian-product structure, every orthogonal corner (x, sµ, tν) with both edges in E + (Λ)
still belongs to its 1 plaquette in Λ, so the plaquette corner terms cancel identically. For the
rectangle terms, write the boundary defect at each vertex x ∈ V (Λ) as a sum over R ∈ Rmiss
whose two edges incident to x both lie in E + (Λ): each such pair (e1 , e2 ) forms either one of the
4 orthogonal corners of R or one of the 2 straight mid-vertices of R. At each orthogonal corner
(x)
(x)
of R present in Λ, omitting R leaves an unmatched cross-term −2|c1 |⟨Z1 , Z2 ⟩HS , which we
split equally between e1 and e2 via Cauchy-Schwarz as −|c1 |∥Xe1 ∥2HS − |c1 |∥Xe2 ∥2HS . At each
straight mid-vertex (x, +µ, −µ) of R present in Λ (where m ≤ 2(d − 1) rectangles in Λ share
that mid-vertex, so 2(d − 1) − m missing rectangles R ∈ Rmiss contain it), the triangle inequality
bounds the extra collinear coefficient by |γ − m|c1 || − |γ − 2(d − 1)|c1 || ≤ (2(d − 1) − m)|c1 |,
charging at most −|c1 |∥Xe1 ∥2HS − |c1 |∥Xe2 ∥2HS equally to the two collinear edges per missing
rectangle R. Summing over all vertices of a fixed R ∈ Rmiss , each edge e ∈ E + (Λ) ∩ R has at
most 2 endpoints in R and therefore absorbs at most 2|c1 |∥Xe ∥2HS in extra vertex-cross-term
e R . Hence
charges, which is strictly dominated by the 4|c1 |∥Xe ∥2HS saved on edge e by omitting H
the lower bound −Mimp (d; c0 , c1 )I holds identically on free-boundary boxes as well. Dropping
(0) (0)
−γdU (dU )∗ ⪯ 0 for ϵ = ±1 completes both parts.

References
[1] G. N. Watson, Three triple integrals, Quart. J. Math. Oxford 10 (1939), 266-276.
[2] P. G. Harper, Single band motion of conduction electrons in a uniform magnetic field, Proc.
Phys. Soc. A 68 (1955), 874-878.
[3] B. O’Neill, The fundamental equations of a submersion, Michigan Math. J. 13 (1966), 459-469.
[4] G. S. Joyce, Lattice Green function for the simple cubic lattice, J. Phys. A 5 (1972), L65-L68.
[5] T. Kato, Schrödinger operators with singular potentials, Israel J. Math. 13 (1972), 135-148.
[6] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445-2459.
[7] D. R. Hofstadter, Energy levels and wave functions of Bloch electrons in rational and irrational
magnetic fields, Phys. Rev. B 14 (1976), 2239-2249.
[8] J. Milnor, Curvatures of left invariant metrics on Lie groups, Adv. Math. 21 (1976), 293-329.
[9] F. Spitzer, Principles of Random Walk, 2nd ed., Graduate Texts in Mathematics 34, Springer,
New York (1976).
[10] B. Simon, An abstract Kato’s inequality for generators of positivity preserving semigroups,
Indiana Univ. Math. J. 26 (1977), 1067-1073.
[11] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440-471.
20


[12] I. M. Singer, Some remarks on the Gribov ambiguity, Commun. Math. Phys. 60 (1978), 7-12.
[13] B. Durhuus and J. Fröhlich, A connection between ν-dimensional Yang-Mills theory and
(ν − 1)-dimensional, nonlinear σ-models, Commun. Math. Phys. 75 (1980), 103-151.
[14] O. Babelon and C. M. Viallet, The Riemannian geometry of the configuration space of gauge
theories, Commun. Math. Phys. 81 (1981), 515-525.
[15] Y. Iwasaki, Renormalization group analysis of lattice theories and improved lattice action. II:
four-dimensional non-abelian SU(N ) gauge model, University of Tsukuba Report UTHEP-118
(1983); arXiv:1111.7054.
[16] D. Bakry and M. Émery, Diffusions hypercontractives, in Séminaire de Probabilités XIX,
Lecture Notes in Math. 1123, Springer, Berlin (1985), 177-206.
[17] M. Lüscher and P. Weisz, On-shell improved lattice gauge theories, Commun. Math. Phys. 97
(1985), 59-77 (Erratum: 98 (1985), 433).
[18] B. Helffer and J. Sjöstrand, On the correlation for Kac-like models in the convex case, J. Stat.
Phys. 74 (1994), 349-409.
[19] B. Helffer, Remarks on decay of correlations and Witten Laplacians III: application to logarithmic Sobolev inequalities, Ann. Inst. H. Poincaré Probab. Statist. 35 (1999), 483-508.
[20] T. Bodineau and B. Helffer, The log-Sobolev inequality for unbounded spin systems, J. Funct.
Anal. 166 (1999), 168-178.
[21] P. de Forcrand et al. (QCD-TARO Collaboration), Renormalization group flow of SU(3) lattice
gauge theory: numerical studies in a two coupling space, Nucl. Phys. B 577 (2000), 263-278;
arXiv:hep-lat/9911033.
[22] M. Ledoux, Logarithmic Sobolev inequalities for unbounded spin systems revisited, in Séminaire
de Probabilités XXXV, Lecture Notes in Math. 1755, Springer, Berlin (2001), 167-194.
[23] G. F. Lawler and V. Limic, Random Walk: A Modern Introduction, Cambridge Studies in
Advanced Mathematics 123, Cambridge University Press, Cambridge (2010).
[24] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften 348, Springer, Cham (2014).
[25] S. Chatterjee, Rigorous solution of strongly coupled SO(N ) lattice gauge theory in the large N
limit, Commun. Math. Phys. 366 (2019), 203-268; arXiv:1502.07719.
[26] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang-Mills at strong
coupling, Commun. Math. Phys. 400 (2023), 805-851; arXiv:2204.12737.
[27] H. Shen, R. Zhu, and X. Zhu, Langevin dynamics of lattice Yang-Mills-Higgs and applications,
preprint (2024), arXiv:2401.13299.
[28] S. Cao, R. Nissim, and S. Sheffield, Expanded regimes of area law for lattice Yang-Mills theories,
preprint (2025), arXiv:2505.16585.
[29] S. Cao, R. Nissim, and S. Sheffield, Dynamical approach to area law for lattice Yang-Mills,
preprint (2025), arXiv:2509.04688.

21
