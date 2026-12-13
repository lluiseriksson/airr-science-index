# Exact Osterwalder-Seiler Reflection Positivity on 4D D4 and Doubly-Curved Gauge-Covariant Two-Step Karcher Renormalization with U-Varying Tree Transporters

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-73D425HND38APBST/](https://airr.science/papers/ARR-2026-73D425HND38APBST/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-73D425HND38APBST/ARR-2026-73D425HND38APBST-v1.pdf](https://airr.science/papers/ARR-2026-73D425HND38APBST/ARR-2026-73D425HND38APBST-v1.pdf)
- **AIRR Identifier:** `ARR-2026-73D425HND38APBST` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, Osterwalder-Seiler reflection positivity, D4 root lattice, FILS chessboard estimate, gauge-covariant Karcher blocking, combinatorial Bochner-Weitzenbock, Mercator-Stirling bounds, Combes-Thomas decay, Neumann-Gramian finite-range decomposition, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 4.30/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202673d425hnd38apbst.v1](https://n2t.net/ark:/77985/a1arr202673d425hnd38apbst.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Osterwalder-Seiler Reflection Positivity on 4D D4 and Doubly-Curved Gauge-Covariant Two-Step Karcher Renormalization with U-Varying Tree Transporters. AIRR.SCIENCE, ARR-2026-73D425HND38APBST (v1). https://airr.science/papers/ARR-2026-73D425HND38APBST/

```bibtex
@article{arr_2026_73d425hnd38apbst,
  author  = {Lluis Eriksson},
  title   = {{Exact Osterwalder-Seiler Reflection Positivity on 4D D4 and Doubly-Curved Gauge-Covariant Two-Step Karcher Renormalization with U-Varying Tree Transporters}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-73D425HND38APBST (v1)},
  url     = {https://airr.science/papers/ARR-2026-73D425HND38APBST/},
}
```

## Abstract

We construct a self-contained, strictly gauge-covariant two-step (b=2 -> b=4) curved-background Karcher-mean renormalization group (RG) blocking framework for four-dimensional SU(N) (N in {2,3}) lattice Yang-Mills theory at zero bare mass (m^2=0) simultaneously on Z^4 and the D4 root lattice, unified with volume-uniform Osterwalder-Seiler large-field Peierls suppression on both lattices. First, a universal coordinate-span lemma proves that none of the 96 origin-incident elementary triangles of D4 strictly crosses any orthogonal site hyperplane H_{k,m}={x_k=m}, yielding pure site-reflection Osterwalder-Seiler positivity on D4/(2L Z^4) with zero temporal gauge fixing and unit-ratio FILS chessboard orbit cardinality (2L)^3 L = 8L^4 = |V(D4/(2L Z^4))|, giving volume-uniform Peierls exponents E_OS >= 1.17e34 (Z^4) and >= 1.87e47 (D4). Second, dynamical U-varying spanning-tree transporters (K_p <= 8 on Z^4, K_p <= 6 on D4 vor_16) preserve exact nonlinear gauge covariance while 8 exclusive inter-block links per coarse link yield a universal curved Gramian lower bound >= (1/sqrt(2)-delta Q_1)^2 I and a purely local Euler-Lagrange multiplier bound, paired with an exact 48-diamond/18-four-pyramid combinatorial curved Bochner-Weitzenbock inequality on D4 (H_flat^{D4} >= (1/(5*sqrt(2)))(-Delta_{D4})), zero-cross-term spectral floors via 12 exact scaled-integer LDL^T factorizations (256x256), explicit Mercator-Stirling multi-exponential bounds sharpened via Bottcher-Wenzel, Sylvester polar-factor perturbation bounds, and equilibrated energy-orthogonality saddle-point bounds with periodic axis-by-axis l^infty Combes-Thomas decay. Third, monotone Loewner PSD Neumann-Gramian truncation S_{M_*} <= G_{cov,K}^{-1} certifies strictly finite-range quantum PSD coarse covariances in polar coisometry coordinates with error <= 2.66e-4 < 1e-3 and 8/8 bottleneck elimination across 24 zero-float 35-digit interval rows, backed by 7 standalone Lean 4.36.0 theorems (0 sorry, 0 Classical.choice) and 7/7 independent tests.

## Full Text

Exact Osterwalder–Seiler Reflection Positivity on 4D D4 and
Doubly-Curved Gauge-Covariant Two-Step Karcher Renormalization
with U -Varying Tree Transporters
Lluı́s Eriksson
December 8, 2026
Abstract
We construct a self-contained, strictly gauge-covariant two-step (b = 2 → b = 4) curved-background
Karcher-mean renormalization group (RG) blocking framework for four-dimensional SU(N ) (N ∈ {2, 3})
lattice Yang–Mills theory at zero bare mass (m2 = 0) simultaneously on the hypercubic lattice Z4 and
the root lattice D4 , unified with volume-uniform Osterwalder–Seiler large-field Peierls suppression on both
lattices. First, we prove a universal coordinate-span lemma showing that none of the 96 elementary triangles
incident to the origin of D4 (nor any of their translates) strictly crosses any orthogonal site hyperplane
Hk,m = {xk = m}. On every even-side periodic torus D4 /(2LZ4 ) (L ≥ 1), pure site reflections Θk,m preserve
D4 parity, yield exact zero-crossing Osterwalder–Seiler reflection positivity for the triangular Wilson action
(with zero temporal gauge fixing), and generate a Fröhlich–Israel–Lieb–Simon (FILS) chessboard orbit of
exact cardinality (2L)3 L = 8L4 = |V (D4 /(2LZ4 ))| (unit orbit-loss ratio; by contrast, Z4 /(2LZ4 ) achieves
unit orbit ratio (2L)4 via combined site and temporal-gauge link reflections). Combined with Macdonald’s
Haar-ball volume formula, this establishes volume-uniform large-field suppression P(EP ) ≤ exp(−EOS ) with
EOS ≥ 1.17 × 1034 (Z4 ) and EOS ≥ 1.87 × 1047 (D4 ). Second, replacing fixed-background transporters by
dynamical U -varying spanning-tree transporters (Kp ≤ 8 on Z4 ; Kp ≤ 6 on the 16-site Voronoi cell vor16 of D4 ),
h
cov
∗
we establish exact nonlinear gauge covariance Qcov
1,K (U )X,r = hX Q1,K (U )X,r hX+2r , a universal curved Gramian
lower bound Gcov,K (U0 ) ⪰ ( √12 − δQ1 )2 I from 8 exclusive inter-block links per coarse link (yielding a purely
local Euler–Lagrange bound on λLag with no global Gramian inversion), an exact combinatorial curved Bochner–
D4
1
Weitzenböck inequality on D4 via the 48-diamond and 18-four-pyramid decomposition (Hflat
≥ 5√
(−∆D4 )),
2
zero-cross-term covariant spectral floors fl1,cov,K , fl2,cov,K2 > 0 certified via 12 exact scaled-integer LDLT
fiber-Laplacian factorizations (256 × 256), explicit Mercator–Stirling multi-exponential derivative bounds, and
equilibrated energy-orthogonality saddle-point bounds with axis-by-axis ℓ∞ Combes–Thomas decay. Third,
we give a complete self-contained proof and closed-form Appendix specification of the covariant one-loop
determinant Hessian, complex Kotecký–Preiss (bC = 1) polymer analyticity, and monotone positive-semidefinite
Neumann–Gramian truncation SM∗ ⪯ G−1
cov,K , certifying strictly finite-range quantum PSD coarse covariances
with error ≤ 2.66 × 10−4 < 10−3 and 8/8 curvature-bottleneck elimination across 24 zero-float 35-digit interval
rows, backed by 7 standalone Lean 4.36.0 theorems (0 sorry, 0 Classical.choice) and 7/7 independent tests.

1

Introduction, Lattice Conventions, and Self-Contained Scope

In Balaban’s renormalization group program for four-dimensional SU(N ) lattice Yang–Mills theory [16, 1, 2, 3, 4, 10],
each RG step averages fine gauge links U ∈ SU(N )E into coarse block links V ∈ SU(N )E1 while maintaining strict
locality, exact gauge covariance, and positive-definite quadratic fluctuation operators at zero bare mass (m2 = 0).
Passing from hypercubic Z4 to the more isotropic 4D root lattice D4 [8] and upgrading linear or fixed-transporter
blocking to nonlinear Riemannian Karcher-mean blocking [12] creates two core analytical obstructions:
(i) Osterwalder–Seiler reflection positivity
on D4 : Elementary plaquettes of the triangular D4 Wilson action
√
are equilateral triangles of side 2 rather than coordinate squares. Proving exact reflection positivity [15]
and chessboard large-field bounds [11] requires reflection hyperplanes with zero straddling triangles, parity
invariance on finite tori, orientation-reversal invariance of the large-field event, and full orbit coverage.
(ii) Exact nonlinear gauge covariance with U -varying tree transporters: Averaging two-step link paths using frozen
background transporters TX (U0 ) breaks nonlinear gauge covariance away from U0 . Making the spanning-tree
1


transporters TX (U ) depend dynamically on U restores exact nonlinear covariance, but couples neighboring
coarse links, destroys block-diagonality of the Gramian Gcov = Qcov Q∗cov , turns each Karcher input into a
Kp -factor non-commuting word (Kp ≤ 8 on Z4 , Kp ≤ 6 on D4 ), and prohibits direct inversion of Gcov in
strictly finite-range decompositions [7].
This paper resolves both obstructions within a completely self-contained analytical and certified framework
for two consecutive RG steps (b = 2 → b = 4) at m2 = 0 on Z4 and D4 . Every inequality, derivative constant,
saddle-point estimate, polymer budget, and finite-range truncation bound entering Tables 1–3 is derived and
explicitly defined in Sections 2–4 and Appendix A from published literature alone; no theorem or constant is
imported from unrefereed preprints.
Conventions and normalizations. Fix N ∈ {2, 3} (dG := N 2 − 1). The Lie algebra su(N ) = {X ∈
∗
∗
CN ×N : X
p = −X, tr X = 0} carries the Frobenius inner product ⟨X, Y ⟩F := tr(X Y ) = − tr(XY ), norm
∥X∥F = ⟨X, X⟩F , and operator norm ∥X∥op . For V ∈ SU(N ) with eigenphases ϕ1 , . . . , ϕN ∈ (−π, π], write
θ(V ) := ∥(1/i) ln V ∥op = maxk |ϕk |.
 Hypercubic Z4 : Periodic even-side torus Λ = Z4 /(2LZ4 ) (L ≥ 1), 4 positive links/site (eµ , µ ∈ {0, 1, 2, 3}),
Z4
6 square plaquettes/site (npl = 6 per link, mpl = 4). The Wilson action is g0−2 SW
(U ) with
X
4
4
Z4
SW
(U ) := cZW
Re tr(I − VP ),
cZW := 2.
P

√
Writing fine fluctuations as Ue = U0,e exp(g0 ue / 2), the flat gauge-fixed Hessian at U0 = I with Landau term
1
∗
2
Z4
∗
∗
4
2 ∥d0 u∥2 is Hflat = d1 d1 + d0 d0 = −∆Z .
P3
 Root lattice D4 : Even-side periodic torus Λ = D4 /(2LZ4 ) (L ≥ 1), where D4 = {x ∈ Z4 : k=0 xk ≡ 0
(mod 2)} has |V (Λ)| = (2L)4 /2 = 8L4 , 24 minimal roots ΦD4 = {v ∈ Z4 : ∥v∥22 = 2}, 12 positive roots
Φ+
D4 (first nonzero coordinate positive), 12 links/site, 96 undirected elementary triangles {x, x + r1 , x + r2 }
(r1 , r2 , r2 − r1 ∈ ΦD4 ) incident to each site (32 triangles/site, npl = 8 triangles/link, mpl = 3). The triangular
D4
Wilson action is g0−2 SW
(U ) with
X
√
D4
4
4
SW
(U ) := cD
Re tr(I − VT ),
cD
W
W := 3 2,
T
1
whose continuum-normalized flat gauge-fixed Hessian (with scalar weight csc := 3√
) is
2


1
D4
Hflat
= √ 9 d∗1 d1 + d0 d∗0 .
3 2
A small-field background U0 satisfies θ(VP (U0 )) ≤ θmax for every elementary plaquette/triangle P .

2

Pillar 1: Exact Osterwalder–Seiler Reflection Positivity and FILS
Chessboard Peierls Bounds on 4D D4 and Z4

Lemma 2.1 (Universal zero-crossing coordinate-span lemma). For any integers a, b ∈ Z satisfying |a| ≤ 1,
|b| ≤ 1, and |b − a| ≤ 1, one has max(0, a, b) − min(0, a, b) ≤ 1. Consequently, for every site x ∈ D4 , every
elementary triangle T = {x, x + r1 , x + r2 } (r1 , r2 , r2 − r1 ∈ ΦD4 ), and every orthogonal coordinate hyperplane
Hk,m := {y ∈ R4 : yk = m} (k ∈ {0, 1, 2, 3}, m ∈ Z), all three vertices of T lie either in {yk ≥ m} or in {yk ≤ m}.
No elementary triangle of D4 strictly crosses Hk,m .
Proof. If max(0, a, b) − min(0, a, b) ≥ 2, then a, b ∈ {−1, 0, 1} forces {a, b} = {−1, 1}, contradicting |b − a| ≤ 1.
Every root in ΦD4 has coordinates in {−1, 0, 1}, so for each k ∈ {0, 1, 2, 3} the increments (0, (r1 )k , (r2 )k ) satisfy
the hypotheses; hence maxv∈T vk − minv∈T vk ≤ 1, ruling out any pair v, w ∈ T with vk < m < wk . (Exhaustively
verified across all 96 origin-incident triangles in Lean 4.36.0, Theorem d4 roots and zero crossing triangles.)

2


Lemma 2.2 (Macdonald Haar-ball lower bound and small-field action budget). Let BF (ρ) := {eX ∈ SU(N ) :
X ∈ su(N ), ∥X∥F ≤ ρ} for 0 < ρ < π/2, and let µHaar be normalized Haar measure on SU(N ). Then:
d G d
1
ρ G , with cHaar (2) = 3√12 π and cHaar (3) = 384√
.
(a) µHaar (BF (ρ)) ≥ cHaar (N ) sinρ ρ
3π
√
D4
Z4
(b) On the product ball BF (g0 )E , the Wilson action satisfies g0−2 SW
(U ) ≤ 96 |V | and g0−2 SW
(U ) ≤ 432 2 |V |.
(c) For any V ∈ SU(N ) with θ(V ) ≥ θmax ∈ (0, π], Re tr(I − V ) ≥ 1 − cos θmax = 2 sin2 (θmax /2).
Proof. (a) In the Frobenius metric ∥X∥2F = tr(X ∗ X) on su(N ), Macdonald’s formula [14] gives VolF (SU(N )) =
√
√
√
QN −1
N (2π)(N −1)(N +2)/2 / k=1 k!, so VolF (SU(2)) = 4 2π 2 and VolF (SU(3)) = 16 3π 5 . The Euclidean unit ball
in RdG has volume ω3 = 4π/3 (N = 2) and ω8 = π 4 /24 (N = 3), giving cHaar (N ) = ωdG /VolF (SU(N )) as
2
Q
stated. The Jacobian of exp : su(N ) → SU(N ) at X is α>0 sin(α(X)/2)
, where the dG − (N − 1) roots satisfy
α(X)/2
|α(X)/2| ≤ ∥X∥op ≤ ∥X∥F ≤ ρ < π/2; since t 7→ sin t/t is decreasing on [0, π/2] and sin ρ/ρ ≤ 1, the Jacobian
is at least (sin ρ/ρ)dG . (b) For a loop VP = eX1 · · · eXmpl with ∥Xj ∥F ≤ g0 , the bi-invariant geodesic triangle
PN
PN
inequality on SU(N ) gives distF (I, VP ) ≤ mpl g0 , whence Re tr(I − VP ) = k=1 (1 − cos ϕk ) ≤ 12 k=1 ϕ2k =
1 2 2
1
2
and the plaquette/triangle count per site (6 on Z4 , 32 on D4 ) yields
2 distF (I, VP ) ≤ 2 mpl g0 .√Multiplying by cW √
9
2 · 6 · 8|V | = 96|V | and 3 2 · 32 · 2 |V | = 432 2|V |. (c) Every eigenvalue eiϕk satisfies 1 − cos ϕk ≥ 0, and the
maximizing phase satisfies |ϕk0 | = θ(V ) ≥ θmax , so Re tr(I − V ) ≥ 1 − cos ϕk0 ≥ 1 − cos θmax .
Theorem 2.3 (Exact Osterwalder–Seiler reflection positivity and volume-uniform FILS chessboard Peierls bound
on D4 and Z4 ). Let L ≥ 2 and Λ be either Z4 /(2LZ4 ) or D4 /(2LZ4 ) (for L = 1, reflections act identically on rootQ
−2
labeled links (x, r)), with Wilson Gibbs measure dµΛ (U ) = ZΛ−1 e−g0 SW (U ) e∈E dµHaar (Ue ). For each coordinate
k ∈ {0, 1, 2, 3} and integer m ∈ {0, 1, . . . , 2L − 1}, the site reflectionPΘk,m (x)j := xj (j ̸= k), Θk,m (x)k := 2m − xk
(mod 2L) is a well-defined involution of Λ (preserving D4 parity j xj ≡ 0 (mod 2)). Under the induced gauge
reflection (Θ∗k,m U )(x,y) := U(Θk,m x,Θk,m y) :
(a) Zero-crossing site-reflection positivity on D4 (and site+link positivity on Z4 ): For every k, m on
both D4 /(2LZ4 ) and Z4 /(2LZ4 ), splitting any plaquette/triangle lying wholly inside the boundary hyperplanes
Hk,m or Hk,m+L equally ( 12 + 12 ) between S+ and S− , the Wilson action splits as SW (U ) = S+ (U ) + S− (U )
with S− (U ) = S+ (Θ∗k,m U ) and zero cross-plane plaquette/triangle terms; hence ⟨F Θk,m F ⟩Λ ≥ 0 for every
F+ -measurable observable F . On Z4 /(2LZ4 ), the half-integer link reflections Θk,m+1/2 (x)k := 2m + 1 − xk
(mod 2L) are additionally Osterwalder–Seiler reflection positive [15, Thm. 2.1].
(b) Exact unit-ratio FILS chessboard orbit and Peierls suppression: Fix any elementary plaquette/triangle P0 and the orientation-reversal-invariant large-field event EP0 := {θ(VP0 (U )) > θmax }.
 On D4 /(2LZ4 ), pure site reflections Θk,m alone (zero link crossings, zero temporal gauge fixing) generate
an orbit O(T0 ) of exact cardinality (2L)3 L = 8L4 = |V (D4 /(2LZ4 ))| (unit orbit ratio 1).
 On Z4 /(2LZ4 ), site reflections along the 2 plaquette-plane (span-1) axes combined with Osterwalder–Seiler
link reflections Θk,m+1/2 along the 2 orthogonal (span-0) axes generate an orbit O(P0 ) of exact cardinality
(2L)4 = |V (Z4 /(2LZ4 ))| (unit orbit ratio 1). (By contrast, pure site reflections alone on Z4 generate only
even translations along the two span-0 axes, giving orbit size (2L)2 L2 = 4L4 and orbit ratio 4.)

Consequently, uniformly in L ≥ 1,


 sin g dG
2cW sin2 (θmax /2)
0
dG
PΛ (EP0 ) ≤ exp(−EOS ),
EOS :=
− Asf + nlnk ln cHaar (N )
g0
,
g02
g0
√
√
where (cW , Asf , nlnk ) = (2, 96, 4) on Z4 and (3 2, 432 2, 12) on D4 .

(1)

Proof. (a) Since 2m − xk ≡ xk (mod 2) and 2L is even, Θk,m maps D4 /(2LZ4 ) bijectively onto itself and
reverses the two half-tori Λ+ = {0 ≤ xk ≤ L} and Λ− = {L ≤ xk ≤ 2L} (after translating m to 0). By
Lemma 2.1 (and trivially on Z4 ), every elementary triangle/plaquette lies entirely in Λ+ or entirely in Λ− .
Moreover, reversing loop orientation maps VP 7→ VP∗ , leaving Re tr(I − VP∗ ) = Re tr(I − VP ) strictly invariant.
−2
−2
−2
Thus e−g0 SW = e−g0 S+ e−g0 S− with S− = Θk,m S+ , and Osterwalder–Seiler site-reflection positivity [15] holds
4
identically on D4 /(2LZ ) and Z4 /(2LZ4 ). On Z4 /(2LZ4 ), half-integer link reflections Θk,m+1/2 cut only links
3


Table 1: Certified simultaneous volume-uniform Osterwalder–Seiler / FILS chessboard Peierls suppression
(Theorem 2.3) across all 8 regimes on Z4 (site+link reflections) and 4D D4 (pure zero-crossing site reflections),
35-digit zero-float certification.
Row
1
2
3
4
5
6
7
8

Regime (Λ, G, θmax )

cov
gfull,K
(lb)

Action barrier (lb)

Z4 , SU(2), 10−6

9.21×10−24

1.17×1034

9.15×10−24
9.18×10−24
9.11×10−24
9.07×10−24
3.36×10−32
3.36×10−32
3.35×10−32

1.19×1034
4.74×1034
4.81×1034
1.09×1035
1.87×1047
1.87×1047
7.52×1047

Z4 , SU(3), 10−6
Z4 , SU(2), 2×10−6
Z4 , SU(3), 2×10−6
Z4 , SU(3), 3×10−6
D4 , SU(2), 10−8
D4 , SU(3), 10−8
D4 , SU(3), 2×10−8

Entropy Aent (ub)

EOS (lb)

Orbit ratio

742.9
1824.2
742.9
1824.3
1824.4
3250.9
7659.8
7660.0

1.17×1034

1 (site+link)
1 (site+link)
1 (site+link)
1 (site+link)
1 (site+link)
1 (pure site)
1 (pure site)
1 (pure site)

1.19×1034
4.74×1034
4.81×1034
1.09×1035
1.87×1047
1.87×1047
7.52×1047

parallel to ek , which can be gauge-fixed to I on the reflection cut (preserving all plaquettes strictly inside Λ±
∗
and rendering cross-plane plaquettes reflection-symmetric Re tr(I − U+ U−
)), yielding link-reflection positivity [15,
Thm. 2.1].
(b) The event EP0 is invariant under orientation reversal because θ(VP∗0 ) = θ(VP0 ). On D4 /(2LZ4 ), every
origin-incident triangle T0 = {0, r1 , r2 } has coordinate spans a permutation of (1, 1, 1, 0) (verified exhaustively in
Lean 4.36.0). Along each of the 3 span-1 axes, iterating site reflections Θk,m tiles all 2L unit-thickness slabs; along
the single span-0 axis k0 , site reflections across integer hyperplanes m generate all even shifts xk0 7→ xk0 + 2n
(mod 2L),
P which already exhaust all L parity-compatible sites with fixed coordinates on the other three axes
(since j xj ≡ 0 (mod 2)). Thus pure site reflections tile |O(T0 )| = (2L)3 L = 8L4 = |V (D4 /(2LZ4 ))| distinct
reflected copies of T0 (for odd L ≥ 3 along the span-0 axis, boundary indicator duplication 12EP = 1EP closes the
FILS chessboard chain; verified in Lean 4.36.0, Theorem d4 site reflection parity and chessboard orbit).
On Z4 /(2LZ4 ), a square plaquette P0 in the (µ, ν)-plane has span 1 along µ, ν (tiled to 2L × 2L by site reflections)
and span 0 along the two orthogonal axes ρ, σ; alternating site reflections Θρ,m and link reflections Θρ,m+1/2
generates unit translations xρ 7→ xρ + 1 (mod 2L), tiling all (2L)4 = |V (Z4 /(2LZ4 ))| distinct copies. Applying
the FILS chessboard estimate [11] in both cases gives
T

PΛ (EP0 ) ≤ 

e−g0 SW (U ) dU

1/|V (Λ)|

ZΛ



−2

R
P ∈O(P ) EP
0

.

In the numerator, every P ∈ O(P0 ) contributes at least 2g0−2 cW sin2 (θmax /2) by Lemma 2.2(c), while all
remaining plaquettes contribute ≥ 0, bounding the numerator by exp −2|V (Λ)| cW sin2 (θmax /2)/g02 . In the
denominator, restricting the integral to BF (g0 )E (|E| = nlnk |V (Λ)|) and applying Lemma 2.2(a)–(b) yields
ZΛ ≥ exp(−Asf |V (Λ)|) µHaar (BF (g0 ))nlnk |V (Λ)| . Taking the |V (Λ)|-th root gives (1).

3

Pillar 2: Gauge-Covariant Two-Step Karcher Blocking, Combinatorial D4 Bochner–Weitzenböck, and Saddle-Point Decay

3.1

Covariant Spanning-Tree Words, Universal Gram Lower Bound, and Local
Euler–Lagrange

Partition Λ into 16-site blocks B(X) = X + B(0) (X ∈ 2Z4 with B(0) = {0, 1}4 on Z4 ; X ∈ 2D4 with the 16-site
minimum-norm Voronoi cell B(0) = vor16 ⊂ D4 of D4 /2D4 on D4 ). Inside B(0) fix a rooted spanning tree T0 (15
edges) and translate it to TX = X + T0 :
 On Z4 , T0 is the balanced cyclic tree on {0, 1}4 whose 8 start sites {r ∈ {0, 1}4 : rµ = 0} have depths
[0, 1, 1, 1, 2, 2, 2, 3], giving word lengths Kp = 2 + 2d(xp ) ∈ {2, 4, 6, 8} (Kmax = 8, mean 5).
 On D4 , T0 is the breadth-first spanning tree of vor16 rooted at 0, with exact depth histogram {0 : 1, 1 : 12, 2 :
3}, giving Kp = 2 + 2d(xp ) ∈ {2, 4, 6} (Kmax = 6).

4


8
For each coarse link b = (X, r) (r = eµ on Z4 ; r ∈ Φ+
D4 on D4 ), let {xp }p=1 ⊂ B(0) be the 8 two-step fiber base
offsets partitioning the 16 sites of B(0) into 8 pairs (xp , xp + r) (in the fiber coset partition of D4 /2D4 for D4 ).
Define the 8 dynamical U -varying covariant words

Pb,p (U ) := TX (U ; X → X + xp ) U(X+xp ,r) U(X+xp +r,r) TX+2r (U ; X + 2r → X + 2r + xp )∗ ,

(2)

where TX (U ; X → X + xp ) is the ordered product of fine link matrices Ue±1 along the unique path in TX . The
nonlinear covariant Karcher blocking map Vb = Qcov
1,K (U )b ∈ SU(N ) is the unique solution in the Karcher ball
B(Pb,1 (U ), rK ) of the Riemannian center-of-mass equation [12]
8

Fb (U, Vb ) :=


1X
ln Vb∗ Pb,p (U ) = 0.
8 p=1

(3)

Proposition 3.1 (Exact nonlinear gauge covariance, universal Gram lower bound, and local Euler–Lagrange
multiplier bound). Let U0 be a small-field background on Z4 or D4 satisfying the Karcher contraction conditions
of Lemma 3.3 below, with Karcher Jacobian Jb := ∂ξb Fb (U0 , V0,b ) (∥Jb − I∥op ≤ ϵJ,1 ), logarithm differentials
cov,lin
∗
Ψb,p := d ln(V0,b
Pb,p (U0 )) (∥Ψb,p −I∥op ≤ ηψ,1 < 1), and linearization error ∥dQcov
(U0 )∥op ≤ δQ1,op .
1,K (U0 )−Q1
(a) Exact nonlinear covariance: For every gauge transformation h ∈ SU(N )V , Pb,p (U h ) = hX Pb,p (U )h∗X+2r ,
h
cov
∗
and hence Qcov
1,K (U )X,r = hX Q1,K (U )X,r hX+2r identically.
(b) Universal curved Gramian lower bound: For every coarse link b = (X, r) on both Z4 and D4 , the 8
second-half inter-block links Eexcl (b) := {(X + xp + r, r) : p = 1, . . . , 8} are strictly inter-block and disjoint
from all intra-block spanning trees TY and from Eexcl (b′ ) for all b′ =
̸ b. Writing Qnorm
= 2 Qraw
(so each link
1
1
1
1
1
∗
in Eexcl (b) carries weight 2 · 8 = 4 ), we have Qexcl (U0 )Qexcl (U0 ) = 2 I, hence
cov
∗
Gcov,K (U0 ) := dQcov
1,K (U0 ) dQ1,K (U0 ) ⪰ λG,1 I,

λG,1 :=

2
√1 − δQ1,op .
2

(c) Purely local Euler–Lagrange √
bound (with exact d ln factor Ψb,p ): Working in the rescaled fluctuation
coordinates Ue = U0,e exp(g0 ue / 2) (so the effective action per plaquette carries wP := cW /2, i.e. wP = 1
cov,raw
on Z4 and wP = √32 on D4 , and the second variation of ⟨λraw
(U )⟩ carries the matching factor 12 ),
Lag , Q1,K
eff
at any constrained critical point U0 = arg minQcov
SW (U ) with Euler–Lagrange equation dSW
(U0 ) +
1,K (U )=V
cov,raw
∗ raw
(dQ1,K (U0 )) λLag = 0, restricting to any exclusive link e ∈ Eexcl (b) (appearing in the single path p = p(e)
∗
∗ −1
eff
of b) gives the exact local identity λraw
AdWe (dSW
(U0 )e ), and hence
Lag,b = −8 Jb (Ψb,p )
∥λraw
Lag,b ∥F ≤

2(1 + ϵJ,1 )
µLag ,
1 − ηψ,1

√
µLag := 4 wP npl N sin θmax ,

√
√ √
giving µLag = 24 N sin θmax on Z4 (wP = 1, npl = 6) and µLag = 48 2 N sin θmax on D4 (wP = √32 , npl =
8), with zero global Gramian inversion.
Proof. (a) In (2), adjacent factors cancel internal h∗y hy = I along TX , across (X + xp , r) and (X + xp + r, r), and
∗
along TX+2r
, leaving hX Pb,p (U )h∗X+2r . Conjugating (3) by hX (·)h∗X preserves the Karcher root uniquely. (b) On
4
Z , (r + eµ , µ) with rµ = 0 has endpoints r + eµ ∈ B(0) and r + 2eµ ∈
/ B(0), so it cannot belong to any intra-block
tree TY . On D4 , for each r ∈ Φ+
and
all
8
pairs
(x
,
x
+
r),
the
coset representative of xp + r shifted by +r
p
p
D4
exits vor16 (verified exhaustively across all 12 × 8 = 96 links in build exact geometry()). Since the 8 exclusive
links of b carry orthogonal adjoint transports 14 AdWb,p in Qcov,lin
(U0 ) and appear in no other coarse link, splitting
1
cov,lin
cov,lin ∗
8
Qcov,lin
=
Q
+
Q
with
disjoint
columns
gives
Q
(Q
) = Qexcl Q∗excl + Qrest Q∗rest ⪰ 16
I = 12 I,
excl
rest
1
1
1
cov,lin
√1 − δQ1,op . (c)
so σmin (Q1
) ≥ √12 . Weyl’s singular-value perturbation inequality yields σmin (dQcov
1,K ) ≥
2
Differentiating (3) with respect to the single link ue (e ∈ Eexcl (b)) yields ∂ue Fb (U0 , V0,b ) = 18 Ψb,p AdWe , so
by the implicit function theorem ∂ue Qcov,raw
(U0 )b = Jb−1 81 Ψb,p AdWe . Taking the e-component of dSW (U0 ) +
1,K
∗
−1 ∗ raw
1
raw ∗ raw
∗
(dQ1 ) λLag = 0 gives 8 AdWe Ψb,p (Jb ) λLag,b = −dSW (U0 )e . Since AdWe is orthogonal, ∥Jb∗ ∥op ≤ 1 + ϵJ,1 ,
√
∥(Ψ∗b,p )−1 ∥op ≤ (1 − ηψ,1 )−1 , and each plaquette/triangle contributes ∥(VP − VP∗ )/2∥F = ∥ Im VP ∥F ≤ N sin θmax ,
√
we get ∥dSW (U0 )e ∥F ≤ wP npl N sin θmax and the exact bound.
5


3.2

Exact Combinatorial Curved Bochner–Weitzenböck on 4D D4 and Zero-CrossTerm Spectral Floors

Theorem 3.2 (Curved D4 Bochner–Weitzenböck and covariant spectral
floors). (a) Exact 48-diamond and

18-four-pyramid D4 Bochner–Weitzenböck: On D4 , the 12
=
66
unordered pairs {r, s} ⊂ Φ+
D4 partition
2
into 16 pairs with r · s = −1, 32 pairs with r · s = +1 (forming 48 two-triangle diamonds, hitting every
elementary triangle 3 times with weight 2 · 3 = 6), and 18 orthogonal pairs with r · s = 0, each admitting exactly
4 pyramid apexes a ∈ ΦD4 with r − a, s − a, and r + s − a ∈ ΦD4 (forming 18 four-pyramids, hitting each
elementary triangle 9 times with weight 9). Summing the square-curl Dsq u(x; r, s) := ∇r u(x, s) − ∇s u(x, r)
over all 66 pairs gives ∥Dsq u∥22 ≤ 15∥d1 u∥22 , so at U0 = I:
√
D4
∗
−∆D4 = Dsq
Dsq + d0 d∗0 ⪯ 15 d∗1 d1 + d0 d∗0 ⪯ 5 2 Hflat
.
In a curved background U0 with θ(VT (U0 )) ≤ θmax , for any Young parameter δY > 0 (we take δY = 10−2 ),
⟨u, (−∆U0 )u⟩ ≤ cBW ⟨u, HU0 u⟩ + µBW ∥u∥22 ,
(4)
√

with (cBW , µBW ) = sec θmax , 12 sin θmax + 12 sec θmax λZ (θmax ) on Z4 and 5 2(1 + δY ) sec θmax , 224θmax +
√

40(1+δY−1 ) sin2 θmax +24 2 cBW λZ (θmax ) on D4 , where λZ (θ) := 1−cos θ + 12 θ sin θ (full curved commutator
and Young-residual derivation in Appendix A).
(b) Zero-cross-term Book Proof of covariant spectral floors: Let Gfib,1 (r) (16 sites) and Gfib,2 (r) (256
sites) be the step-1 and step-2 fiber graphs induced by the 2-step and 4-step
√ link averages along direction
r. Their Fiedler eigenvalues satisfy λ2 (Gfib,1 ) = 2, λ2 (Gfib,2 ) = 2 − 2 on Z4 , and λ2 (Gfib,1 ) ≥ 217
100 ,
T
λ2 (Gfib,2 ) ≥ 17
across
all
12
positive
roots
of
D
(certified
by
12
exact
scaled-integer
LDL
factorizations
4
25
cov
at scale S = 296 ). Splitting any u ∈ Vj,K
via fiber Poincaré plus the gauge-covariant tube identity (explicit
lap
formulas for Ctot,j , εtot,j in Appendix A) gives
lap
∥u∥22 ≤ Ctot,j
⟨u, (−∆U0 )u⟩ + εtot,j ∥u∥22

cov
on Vj,K

(j = 1, 2),

lap
and hence bare floors flbare
j,cov := (1 − εtot,j )/(Ctot,j cBW ) > 0 and curved second-fundamental-form floors
bare
bare
cov
cov
fl1,cov,K := fl1,cov − δkII,1 > 0, fl2,cov,K2 := fl2,cov − δkII,1
> 0 (Table 2).

Proof. (a) Direct verification over the 66 unordered pairs in Φ+
D4 (formally checked in Lean 4.36.0, Theorem d4 combinatorial bochner weitzenbock explicit) establishes the (16, 32, 18) count and that every orthogonal pair has 4 pyramid apexes. On each diamond {r, s} (r · s = ±1), the square curl Dsq u(x; r, s) is the sum of
two adjacent triangle curls, giving |Dsq |2 ≤ 2(|d1 u|2T1 + |d1 u|2T2 ); summing over all 48 diamonds hits each of the 32
triangles/site exactly 48 · 2/32 = 3 times (weight 2 · 3 = 6). On each orthogonal pair {r, s} (r · s = 0), averaging over
P16
1
the 4 pyramid apexes writes Dsq u(x; r, s) as 14 times a sum of 16 triangle curls, giving |Dsq |2 ≤ 16
· 16 i=1 |d1 u|2Ti ;
2
2
summing over 18 pairs hits each triangle 18 · 16/32 = 9 times (weight 9). Hence
sq u∥2 ≤ 15∥d1 u∥2 , and since
√ ∥D
D4
D
1
∗
∗
∗
∗
4
Hflat = 3√2 (9d1 d1 + d0 d0 ) with 3 · 15 = 5 · 9, we obtain 15d1 d1 + d0 d0 ⪯ 5 2Hflat . The curved commutator
count 224θmax , parallel-transport mismatch 40(1 + δY−1 ) sin2 θmax , and the second-order Wilson Hessian expansion
⟨u, HW,U0 u⟩ ≥ cos θmax ⟨u, wP d∗1,U0 d1,U0 u⟩ − (2wP npl λZ (θmax ) + ccomm sin θmax )∥u∥22 (absorbing the O(sin θmax )
plaquette/triangle commutator into µBW ) are detailed in Appendix A, yielding (4).
(b) For any fiber EX,r and transported link variables vℓ := AdP0 (X→ℓ) uℓ , the graph Poincaré inequality gives
∥u∥2EX,r − ∥(Qfix,lin
(U0 )u)X,r ∥2F =
1

X

∥vℓ − v̄∥2F ≤

ℓ∈EX,r

1
λ2 (Gfib,1 )

X
{ℓ,ℓ′ }∈E(G

∥vℓ − vℓ′ ∥2F .
fib,1 )

For adjacent ℓ, ℓ′ = ℓ + s, vℓ − vℓ′ = AdP0 (X→ℓ) [(uℓ − AdU0 (ℓ,ℓ′ ) uℓ′ ) + (AdU0 (ℓ,ℓ′ ) − AdP0 (X→ℓ)∗ P0 (X→ℓ′ ) )uℓ′ ] splits
into the exact covariant gradient ∇U0 ,s u plus a closed-loop holonomy of area ≤ Afib,1 plaquettes/triangles (norm
Y
≤ 2Afib,1 θmax ∥uℓ′ ∥F ). Applying Young’s inequality with δY yields ∥u∥22 − ∥Qfix,lin
u∥22 ≤ λ21+δ
1
(Gfib,1 ) ⟨u, (−∆U0 )u⟩ +
εfib,1 ∥u∥22 . Meanwhile, for u ∈ ker dQcov
), Qfix,lin
u = −∆1,U0 u − δQcov
1
1,K (U0P
1,K u, where ∆1,U0 is the tree-difference
2
operator with exact tree matrix M (maxj t Mj,t = 74 on Z4 , 23
on
D4 ; exact strip multiplicity 1 on both
16
T
lattices; ∥M ∥op ≤ 2 on Z4 and ≤ 68
on
D
via
exact
LDL
).
Factoring
parallel transport along each 2-step
4
25
6


line decomposes every tree-edge difference into 2 covariant first differences ∇U0 ,r u plus a rectangular tube
holonomy of area ≤ Atube,1 (6 plaquettes on Z4 , 8 triangles on D4 ). At Step 2, the coarse-plaquette angle satisfies
(1)
(1)
θmax ≤ 4θmax + mpl R1 by the 4-tile fine subdivision and bi-invariant Finsler triangle inequality on SU(N ) strictly
(1)
below the cut locus (4θmax + mpl R1 < 10−4 ≪ π across all 8 regimes), enabling the Step-2 Banach Karcher
contraction (Lemma 3.3) and the composed step-2 fiber/tree inequality (explicitly assembled in Appendix A).
Substituting (4) yields flbare
j,cov .
Lemma 3.3 (Two-step Banach Karcher contraction and self-contained rectangular polar-factor gap). Suppose
(j)
(j−1)
at step j ∈ {1, 2} the 8 words Pb,p (U0 ) lie within geodesic radius R0 = r0,mult θmax of Pb,1 (U0 ) with mean
(j)
(j)
(j)
(j)
(j)
(j−1)
(j)
(j)
(j)
(j)
distance M0 = m0,mult θmax , and R1 > M0 satisfies eR0 +R1 < 2, rK := − ln(2 − eR0 +R1 ), M0 +
(j)

(j)

(j)

(j)

z2

(j)

(rK − R0 − R1 ) ≤ R1 , 2rK < π, and ηLip,j := ηψ,j + (1 + ηψ,j )ηϕ,j < 21 (where ηJ,j = 12(1−(zjj /2π)2 ) ,
(j)

(j)
2R1

−1
− 1). Then (3) has a unique solution V0,b with dist(V0,b , Pb,1 ) ≤
(j)
2R1
(j)
cov,lin
R1 , ∥Jb − I∥op ≤ ηJ,j , ∥dQcov
∥op ≤ δQj,op := δQj Qub,j (with the explicit upper bound Qub,j :=
j,K − Qj
(j−1)
−1/2
cov
1 + 2∥M ∥op + 2∥M ∥F (2r0,mult θmax ) ≥ ∥Qcov,lin
∥op ), and the polar coisometries Uj,K
:= Gj
dQcov
j,K satisfy
j
cov cov
cov cov
∥U2,K U1,K − U2 U1 ∥op ≤ δU,12 := δU,1 + δU,2 , where

ηψ,j = 12 zj + ηJ,j , zj = 2rK , ηϕ,j = e

δU,j :=

Qub,j + (1 + δQj )Qub,j
+
2
σmin,j
2 σmin,j
1

!
δQj,op .

Proof. Existence, uniqueness, and the Jacobian/linearization bounds follow from the Banach fixed-point theorem
(j)
for Φ(ξ) = ξ − Fb (U0 , Pb,1 eξ ) on ∥ξ∥op ≤ R1 , using ∥ ln(eA eB )∥op ≤ − ln(2 − e∥A∥+∥B∥ ) and |z/(1 − e−z ) −
1| ≤ |z|/2 + |z|2 /(12(1 − |z|2 /4π 2 )). For the rectangular polar-factor perturbation bound on A, B ∈ Cm×n
−1/2
−1/2
(m ≤ n) with σmin (A), σmin (B) ≥ σ > 0, GA := AA∗ , GB := BB ∗ , and UA := GA A, UB := GB B: write
−1/2
−1/2
1/2
1/2
1/2
1/2
UA −UB = GA (A−B)+GA (GB −GA )UB . Set X := GA −GB = X ∗ , which solves the Sylvester identity
1/2
1/2
GA X + XGB = GA − GB = (A − B)A∗ + B(A − B)∗ . Choosing a unit eigenvector v of X with Xv = ±∥X∥op v
1/2
1/2
1/2
1/2
gives 2σ∥X∥op ≤ ⟨v, (GA + GB )v⟩∥X∥op = |⟨v, (GA X + XGB )v⟩| ≤ ∥GA − GB ∥op ≤ (∥A∥op + ∥B∥op )∥A −
−1/2
∥A∥op +∥B∥op 
B∥op . Since ∥UB ∥op = 1 and ∥GA ∥op ≤ σ −1 , we obtain ∥UA − UB ∥op ≤ σ1 +
∥A − B∥op . Applying
2σ 2
this at j = 1, 2 and the triangle inequality for coisometries (∥Uj ∥op = 1) gives δU,12 .

3.3

Explicit Mercator–Stirling Multi-Exponential Derivative Bounds

cov
Theorem 3.4 (Mercator–Stirling multi-exponential derivative bounds and exact δkII,1
). Let U0 = eX0 ∈ SU(N )
satisfy ∥X0 ∥op ≤ r < 1 (hence ∥U0 − I∥op = 2 sin(r/2) ≤ r), let A1 , . . . , AK , C ∈ su(N ), and set SF :=
PK
tA1
· · · etAK U0 e−sC and f (t, s) := ln M (t, s). Then:
a=1 ∥Aa ∥F , WF := ∥C∥F . Define M (t, s) := e

(a) Multinomial product-derivative bound: For all integers k, ℓ ≥ 0 with k+ℓ ≥ 1, ∥∂tk ∂sℓ M (0, 0)∥F ≤ SFk WFℓ .
(b) Exact Mercator–Stirling bounds (n = 2, 3, 4): For all n ≥ 1, the n-th directional derivative ∂tn f (0, 0)
satisfies


n
X
(j − 1)! S(n, j)  n
∂tn f (0, 0) F ≤ 
SF ,
(5)
(1 − r)j
j=1
where S(n, j) are the Stirling numbers of the second kind. Explicitly:
cexact
(r) :=
3

1
3
2
+
+
,
1 − r (1 − r)2
(1 − r)3

cexact
(r) :=
4

1
7
12
6
+
+
+
.
1 − r (1 − r)2
(1 − r)3
(1 − r)4

Moreover, separating
the k = 1, 2 Mercator terms around U0 = I + A0 and applying
√
P Böttcher–Wenzel [5]
(∥[A, B]∥F ≤ 2∥A∥F ∥B∥F ) to the exact matrix commutator W ′′ (0) − W ′ (0)2 = 1≤a<b≤K [Aa , Ab ] yields
the sharper bound
1 X
∥ftt (0, 0)∥F ≤ √
2∥Aa ∥F ∥Ab ∥F + c̃2 (r) r SF2 ≤ c2,eff (r) SF2 ,
2 a<b
7

(6)


2

√1 + c̃2 (r) r, and identically ∥fts (0, 0)∥F ≤ c2,eff (r) SF WF .
where c̃2 (r) := 5−4r+r
(1−r)2 and c2,eff (r) :=
2

(c) Exact per-link word weights and second-fundamental-form shift: Define the exact rational lattice
P
P
(−1)
invariants Wmax := maxe∈E 18 b,p:e∈word(b,p) Kb,p and Wmax := maxe∈E 18 b,p:e∈word(b,p) (Kb,p − 1). Ex(−1)

87
73 237
4
haustive exact arithmetic gives (Wmax , Wmax ) = ( 53
4 , 8 ) on Z and ( 2 , 8 ) on D4 . Consequently, for all
cov
u ∈ V1,K ,
2 cov,raw
λraw
(U0 )[u, u]
Lag , D Q1,K

cov
≤ δkII,1
∥u∥22 ,

2(1 + ϵJ,1 )
cov
δkII,1
:=
(1 − ϵJ,1 )(1 − ηψ,1 )

(−1)

Wmax
√
+ c̃2 (rK,1 ) rK,1 Wmax
2

(7)

!
µLag .


QK P
P
(−s)n n 
tma ma
U0
and applying unitary invariance
Proof. (a) Expanding M (t, s) = a=1
ma ≥0 ma ! Aa
n≥0 n! C
∥U0 ∥op = 1 and submultiplicativity ∥XY ∥F ≤ ∥X∥F ∥Y ∥F gives
X
k!
mK
ℓ
k
ℓ
1
∂tk ∂sℓ M (0, 0) F ≤
∥A1 ∥m
F · · · ∥AK ∥F ∥C∥F = SF WF .
m1 ! · · · mK !
m1 +···+mK =k

k−1
P∞
(b) Since ∥U0 − I∥op ≤ r < 1, the Mercator series f (t, 0) = k=1 (−1)k (M (t, 0) − I)k converges absolutely near
t = 0. Differentiating (M (t, 0) − I)k n times at t = 0 distributes the n derivatives across
 j ∈ {1, . . . , min(n, k)}
distinct factors out of k, leaving k − j undifferentiated factors A0 := U0 − I. There are kj choices of the j positions
and j! S(n, j) ordered partitions of {1, . . . , n} into j non-empty blocks; each resulting product has Frobenius norm
Qj
|Bi |
k−j n
bounded by ∥A0 ∥k−j
SF by part (a) and ∥A0 Y ∥F ≤ ∥A0 ∥op ∥Y ∥F . Multiplying by 1/k and
op
i=1 SF  = r

P∞ k−1 k−j
j! k
summing over k ≥ j using k j = (j − 1)! k−1
= (1 − r)−j immediately yields (5). For
j−1 andP k=j j−1 r
P
P
n = 2, write M (t, 0) = W (t)U0 (W (0) = I, W ′ (0) = a Aa , W ′′ (0) = a A2a + 2 a<b Aa Ab ) and U0 = I + A0 .
The k = 1 and k = 2 terms not explicitly carrying an external A0 factor combine into

M ′′ (0) − M ′ (0)2 = W ′′ (0)U0 − W ′ (0)U0 W ′ (0)U0 = W ′′ (0) − W ′ (0)2 U0 − W ′ (0)A0 W ′ (0)U0 .
P
′′
′
2
Because
PW (0) − W (0) = a<b [Aa , Ab ] identically and ∥U0 ∥op = 1,2 Böttcher–Wenzel [5] bounds the first term
1
by √2 a<b 2∥Aa ∥F ∥Ab ∥F , while the second term has norm ≤ rSF . The remaining terms with at least one

r
explicit A0 factor contribute k ≥ 2 for j = 1 ( 1−r
) and k ≥ 3 for j = 2 ( r(2−r)
(1−r)2 ), giving total A0 -remainder
2

1
2−r
4−4r+r
2
2
2
(1 + 1−r
+ (1−r)
2 )rSF =
(1−r)2 rSF ≤ c̃2 (r)rSF . For the mixed derivative fts (0, 0), expanding U0 = I + A0 in the
1
k = 1, 2 combination Mts − 2 (Mt Ms + Ms Mt ) = −W ′ U0 C + 12 (W ′ U02 C + U0 CW ′ U0 ) cancels −W ′ A0 C + W ′ A0 C
identically and yields the exact 4-term remainder

1
1
1
Mts − (Mt Ms + Ms Mt ) = [C, W ′ ] + W ′ A20 C + A0 CW ′ + CW ′ A0 + A0 CW ′ A0 ,
2
2
2
whose first term has norm ≤ √12 SF WF by [5] and whose A0 -remainder has norm ≤ 12 (r2 + r + r + r2 )SF WF =
r
(1 + r)rSF WF . Adding the k ≥ 2, j = 1 ( 1−r
) and k ≥ 3, j = 2 ( r(2−r)
(1−r)2 ) terms gives total A0 -coefficient 1 + r +
2
1
2−r
4−3r−r 2 +r 3
≤ 5−4r+r
1−r + (1−r)2 =
(1−r)2
(1−r)2 = c̃2 (r) for all r ∈ [0, 1), proving (6) for both ftt and fts . (c) Differentiating
P8
2 cov,raw
2
∗
(3) twice at fixed Vb (u ∈ ker dQcov
(U0 )b [u, u] = −Jb−1 18 p=1 DU
Pb,p (U0 ))[u, u].
ln(V0,b
1,K (U0 )) gives D Q1,K
P
PKb,p
2
In (6), AM–GM gives 2 a<b ∥uea ∥F ∥ueb ∥F ≤ (Kb,p − 1) a=1 ∥uea ∥F while Cauchy–Schwarz gives SF2 ≤
PKb,p
Kb,p a=1
∥uea ∥2F . Summing over all b and p, interchanging the order of summation to each fine link e ∈ E, and
inserting Proposition 3.1(c) and ∥Jb−1 ∥op ≤ (1 − ϵJ,1 )−1 yields (7).

3.4

Equilibrated Energy-Orthogonality Saddle-Point Bounds and Axis-by-Axis ℓ∞
Combes–Thomas Decay

Let H := HU0 ,II be the KII -shifted quadratic form on ℓ2 (E) satisfying ⟨u, Hu⟩ ≥ fl1,cov,K ∥u∥22 on ker Q (Q :=
2
dQcov
1,K (U0 )), ∥H∥op ≤ ΛH , and H ⪰ −µneg I on all of ℓ (E). For any equilibration scalar α > 0, consider the
self-adjoint Kuhn–Tucker saddle-point operator [6]


H αQ∗
Ccov,K α−1 Acov
MKT (α) :=
on ℓ2 (E) ⊕ ℓ2 (E1 ),
MKT (α)−1 =
.
(8)
αQ
0
α−1 A∗cov −α−2 S
8


Theorem 3.5 (Energy-orthogonality saddle-point norm and axis-by-axis ℓ∞ Combes–Thomas decay). Set
fl1 := fl1,cov,K > 0, λG := λG,1 > 0, and sf := 1 + µneg /fl1 . Then:
(a) Variational energy-orthogonality block bounds: The four blocks of MKT (α)−1 satisfy


1
1
(ΛH + µneg )sf
2
2
∥Ccov,K ∥op ≤
,
∥Acov ∥op ≤ LA :=
1+
,
fl1
λG
fl1


ΛH
∥S∥op ≤ BS := max
, µneg L2A .
λG
q
22
22 2
Hence ∥MKT (α)−1 ∥op ≤ BKT (α) := b11 +b
+
( b11 −b
) + b212 , where b11 := fl−1
1 , b12 := LA /α, and
2
2
2
b22 := BS /α .
(b) Axis-by-axis ℓ∞ Combes–Thomas decay: For every coordinate axis k ∈ {0, 1, 2, 3}, fixing any reference

block Y , the 1-Lipschitz periodic coordinate distance ϕk,Y (X) := min |(X − Y )k /2|, L − |(X − Y )k /2| on
the block torus (Z/LZ)4 changes by at most 1 across every plaquette/triangle interaction in H and every
coarse link in Q on both Z4 and D4 (using the canonical minimum-norm vor16 coset representatives in
{−2, −1, 0, 1, 2}4 without wrap-around
jump). Therefore, √
with local-term weight
WKT (α) := 2WH + α∥Q∥op
√
√
cov
cov
(WH = 40 + 2δkII,1
+ (12 + 6 2) sin θmax on Z4 ; WH = 44 2 + 2δkII,1
+ 12 6 sin θmax on D4 ) and decay rate

γKT := ln 1 +

1
2 BKT (α) WKT (α)


> 0,

the α-invariant fluctuation covariance Ccov,K obeys ∥(Ccov,K )X,Y ∥op ≤ 2BKT (α) e−γKT ∥(X−Y )/2∥∞ , and its
volume-uniform ℓ1 → ℓ∞ block norm satisfies
∥Ccov,K ∥ℓ1 →ℓ∞ ≤ 2BKT (α) σ4,∞ (γKT ),

σ4,∞ (γ) := 1 +

16 q
64 q(1 + 4q + q 2 )
+
4
(1 − q)
(1 − q)2

(q := e−γ ). (9)

Proof. (a) Since Ccov,K = Pker Q (Pker Q HPker Q )−1 Pker Q , ∥Ccov,K ∥op ≤ fl−1
1 . For the harmonic lift u = Acov h
solving Hu + Q∗ ϕ = 0, Qu = h, decompose orthogonally u = u0 + v with u0 := Q∗ G−1 h ∈ (ker Q)⊥ (∥u0 ∥22 ≤
2
∗
λ−1
G ∥h∥2 ) and v ∈ ker Q (v ⊥ u0 ). Testing Hu + Q ϕ = 0 against v gives ⟨v, Hv⟩ = −⟨v, Hu0 ⟩. Set H0 :=
H + µneg I ⪰ 0. Because ⟨v, u0 ⟩ = 0, ⟨v, Hu0 ⟩ = ⟨v, H0 u0 ⟩, so Cauchy–Schwarz for H0 ⪰ 0 gives
q
q
p
p
⟨v, Hv⟩ = −⟨v, H0 u0 ⟩ ≤ ⟨v, H0 v⟩ ⟨u0 , H0 u0 ⟩ ≤ sf ⟨v, Hv⟩ (ΛH + µneg )∥u0 ∥22 ,
since ⟨v, H0 v⟩ = ⟨v, Hv⟩ + µneg ∥v∥22 ≤ sf ⟨v, Hv⟩. Squaring and dividing by fl1 ⟨v, Hv⟩ yields ∥v∥22 ≤ fl−1
1 (ΛH +
µneg )sf ∥u0 ∥22 , and Pythagoras ∥u∥22 = ∥u0 ∥22 + ∥v∥22 proves ∥Acov ∥2op ≤ L2A . For the self-adjoint Schur block S,
H
⟨h, Sh⟩ = ⟨Qu, −ϕ⟩ = ⟨u, Hu⟩. From above, ⟨u, Hu⟩ = ⟨u0 , Hu0 ⟩ − ⟨v, Hv⟩ ≤ ΛλG
∥h∥22 ; from below, ⟨u, Hu⟩ =
2
2
2
⟨u, H0 u⟩ − µneg ∥u∥2 ≥ −µneg LA ∥h∥2 . Thus ∥S∥op ≤ BS . The 2 × 2 block-norm bound gives BKT (α).
(b) For any local operator A supported within diameter ≤ 1 in coordinate ϕk,Y and diagonal weight D = eγϕk,Y ,
factoring dmin yields DAD−1 − A = ((D/dmin ) − I)A(D/dmin )−1 + A((D/dmin )−1 − I), so ∥DAD−1 − A∥op ≤
2(eγ − 1)∥A∥op . Decomposing
H into its local plaquette/triangle terms and site stars (6 · 4 + 2 · 8 = 40 on
√
cov
Z4 ; 8 · √92 + 2 · √82 = 44 2 on D4 , plus curvature and δkII,1
shifts) and assigning weight eγϕk,Y (X) to coarse
link (X, r) (so eγϕk,Y (αQ)e−γϕk,Y − αQ shifts by |ϕk,Y (X ′ ) − ϕk,Y (X)| ≤ 1) gives ∥eγϕk,Y MKT (α)e−γϕk,Y −
MKT (α)∥op ≤ (eγ − 1)WKT (α) ≤ (2BKT (α))−1 at γ = γKT . The Combes–Thomas Neumann series [9] gives
∥(Ccov,K )X,Y ∥op ≤ 2BKT (α)e−γKT ϕk,Y (X) for every k ∈ {0, 1, 2, 3}, hence for maxk ϕk,Y (X). Summing over Z4
using the exact cubic-shell identity (2m + 1)4 − (2m − 1)4 = 64m3 + 16m (formally verified in Lean 4.36.0,
2
P
) P
q
Theorem mercator stirling and 4d linf shell) and m≥1 m3 q m = q(1+4q+q
, m≥1 mq m = (1−q)
2 yields
(1−q)4
(9).

9


Table 2: Certified doubly-curved gauge-covariant Karcher blocking invariants (Propositions 3.1–3.5) across all 8
regimes (with equilibration αKT = 5 on Z4 yielding BKT ≤ 5.38, γKT ≥ 8.85 × 10−4 ; αKT = 10 on D4 yielding
BKT ≤ 25.4, γKT ≥ 1.04 × 10−4 ).
Row
1
2
3
4
5
6
7
8

Regime (Λ, G, θmax ) λG,1 (lb)
Z4 , SU(2), 10−6
Z4 , SU(3), 10−6
Z4 , SU(2), 2×10−6
Z4 , SU(3), 2×10−6
Z4 , SU(3), 3×10−6
D4 , SU(2), 10−8
D4 , SU(3), 10−8
D4 , SU(3), 2×10−8

ΛG,1 (ub)

δU,12 (ub)

fl1,cov,K (lb)

fl2,cov,K2 (lb)

cov
Ccurv,ℓ
1 (ub)

25.01
25.01
25.01
25.01
25.01
41.48
41.48
41.48

0.01048
0.01048
0.02102
0.02102
0.03161
0.00030
0.00030
0.00059

0.246990
0.246873
0.246455
0.246221
0.245568
0.041518
0.041509
0.041460

0.005164
0.005047
0.004580
0.004345
0.003611
0.000517
0.000508
0.000458

7.89×1019
7.92×1019
8.01×1019
8.06×1019
8.21×1019
1.30×1026
1.30×1026
1.32×1026

0.49993
0.49993
0.49986
0.49986
0.49979
0.49999
0.49999
0.49999

4

Pillar 3: Self-Contained Covariant One-Loop Determinant, Complex
Kotecký–Preiss Polymers, and Strictly Finite-Range Monotone
PSD Neumann–Gramian FRD

4.1

Covariant One-Loop Determinant Hessian and Complex Kotecký–Preiss Analyticity

For a coarse configuration V and its constrained minimizer U ∗ (V ) = arg minQcov
SW (U ), differentiating
1,K (U )=V
∗
Qcov
(U
(V
))
=
V
and
the
Euler–Lagrange
equation
twice
with
respect
to
V
yields
the
minimizer-curvature
bound
1,K
cov
cov
cov
∥∂V2 U ∗ ∥ℓ1 →ℓ∞ ≤ Ccurv,ℓ
+ Krat
µLag + 1)L2A , where M2cov :=
1 := ∥Ccov,K ∥ℓ1 →ℓ∞ (2ΛH M2
cov
cov
and Krat := 2M2 /(1 − δQ1 ).

c2,eff (rK,1 )Kmax mmax /8
1−ϵJ,1

Proposition 4.1 (Self-contained
√ covariant one-loop determinant Hessian and complex KP polymer analytc

(r

)

K

m

cexact (r

/8

)K 3/2 m

/8

max
K,1
cov
max
icity). Let K1,1
:= 2,eff K,11−ϵJ,1max max , M3cov := 3
, κcov
:= M3cov /(1 − δQ1 ), and
3
1−ϵJ,1
cov
exact
κ4 := c4 (rK,1 )(Kmax mmax /8)Kmax /(1 − δQ1 ), with all intermediate structural constants explicitly specified in Appendix A.

(a) Direct derivative bounds on log det (no heuristic cancellation): Along any unit direction w in
gh
cov ) − ln det(−∆
U ∗ (V ), the one-loop effective potential W1−loop (U ) = 12 ln det(HU,II |V1,K
U ) + ln | det JK (U )| +
1
−1
′′
−1
′ 2
M − (M M ) ) second-variation bound
2 ln det Gcov,K (U ) + ln JHaar (U ) obeys the direct tr(M
p
2
cov
∥DU
W1−loop (U0 )∥op ≤ N C1−loop,K
,
∥DU W1−loop (U0 )∥∞ ≤ N dG Gcov
1−loop,∞ ,
where all determinant-derivative constants (Appendix A, equations (11)–(12)) follow directly from Theorem 3.4(b) with zero leading-order cancellation assumptions, and the fixed exponential-chart Haar Jacobian
1
contributes + 12
.
(b) Complex Kotecký–Preiss (bC = 1) convergence on the small-field Gaussian measure:
p On the Gaussian fluctuation measure dµCcov,K with covariance Ccov,K ⪯ fl−1
ucert dG /fl1,cov,K
1,cov,K I, truncating at r⊥ =
1
and analytically continuing U 7→ U (ζ) into | Im ζ| ≤ ρ̃0 = 20
via the complexified Mercator–Stirling continuity
bootstrap guarantees the Kotecký–Preiss criterion [13]

ea∗ +1 dcov ζtot ≤ a∗ 1 − 4ea∗ +1 (dcov − 1)ζtot
cov
for all 0 < g0 ≤ gKP,K
(with every term of ζtot defined explicitly in Appendix A, equations (13)–(14)),
yielding fine polymer Hessian norm ≤ Cpol,fine := 2a∗ /ρ̃20 and coarse polymer Hessian norm ≤ Cpol,coarse :=
Cpol,fine L2A ≤ fl2,cov,K2 /8.

Proof. (a) For each coarse link b, Cauchy–Schwarz over the 8 words of length ≤ Kmax and
q per-link multiplicity
P8
P8
Kmax mmax
1
2
2 1
≤ mmax = 4 inside supp(b) yields 8 p=1 SF,p ≤
∥u|supp(b) ∥2 , 8 p=1 SF,p ≤ Kmax8mmax ∥u|supp(b) ∥2 ,
8
10


P8
K 3/2 m
3
≤ max8 max ∥u|supp(b) ∥32 . Applying Theorem 3.4(b) and ∥Jb−1 ∥op ≤ (1 − ϵJ,1 )−1 gives the
and 18 p=1 SF,p
cov
2
3
exact operator bounds M2cov , K1,1
, M3cov on DU
Qb , DU Jb , DU
Qb , and cexact
(rK,1 )(Kmax mmax /8)/(1 − ϵJ,1 ) on
3
2

d
2
−1
DU
Jb . Inserting these directly into dt
M ′′ − (M −1 M ′ )2 ) for each of the four determinant
2 ln det M (t) = tr(M
2
sinh(ad(X)/2)
d
1
factors plus the elementary dt2 ln det ad(X)/2 X=0 = − 12 tr(ad(Ẋ)2 ) Haar term yields (11)–(12). (b) With
1−ucert dG /2
σ 2 = fl−1
)
by Chernoff’s
1,cov,K , the Gaussian large-field tail per link satisfies P(∥ue ∥F > r⊥ ) ≤ (ucert e
2
bound on χdG . On the small-field event ∥ue ∥F ≤ r⊥ , the exact Taylor and determinant remainders (13)–(14)
bound the cluster activity by ζtot ; outward-rounded interval bisection verifies the Kotecký–Preiss condition at
cov
bC = 1 for g0 ≤ gKP,K
, and Cauchy’s estimate on |ζ| ≤ ρ̃0 gives Cpol,fine = 2a∗ /ρ̃20 .

4.2

Strictly Finite-Range Monotone PSD Neumann–Gramian FRD

Because U -varying trees couple neighboring blocks, Gcov,K (U0 ) = QQ∗ is banded (range 1 in blocks) rather than
block-diagonal, so G−1
cov,K is dense. We overcome this with a strictly finite-range, monotone positive-semidefinite
Neumann truncation.
Theorem 4.2 (Strictly finite-range monotone PSD Neumann–Gramian FRD and 8/8 bottleneck elimination).
2
Let ΛG := ΛG,1 = (1 + δQ1 )∥Qcov,lin
∥op , qG := 1 − λG,1 /ΛG,1 ∈ (0, 1), and for any integer M ≥ 1 define the
1
strictly finite-range polynomial
n
M −1 
1 X
Gcov,K
SM :=
I−
.
(10)
ΛG n=0
ΛG
(a) Monotone Loewner PSD preservation: Because 0 ⪯ I − Gcov,K /ΛG ⪯ qG I, we have
0 ⪯ G−1
cov,K − SM ⪯

M
qG
I,
λG,1

Pker Q ⪯ PM := I − Q∗ SM Q ⪯ I.

(b) Strictly finite-range quantum PSD coarse covariance (in polar coisometry coordinates): Express−1/2
cov
ing the coarse fluctuation field in polar coisometry coordinates w := U1,K
u∗ = Gcov,K v (so ∥u∗ ∥2 ≥ ∥w∥2
and ∥u0 ∥2 = ∥w∥2 identically, making the fine-field floor fl2,cov,K2 and the lift bound L2A strictly conservative
without any Λ−1
G,1 loss), truncating the Neumann fluctuation covariance at degree K∗ (contraction factor
qA := 1 − fl1,cov,K /ΛH ), the Gramian inverse at SM∗ (contraction qG ), the one-loop trace at degree L∗ , and
polymer clusters at diameter Rc,∗ produces a strictly finite-range, strictly positive-definite coarse effective
tr
cov
Hessian Heff
⪰ flQ,tr I > 0 on V2,K
(with all five error budgets Eop,tot specified in Appendix A, equations (15)–
(16), and verified numerically in 35-digit interval arithmetic). Across all 8 regimes of Table 3, the chain-rule
cov
cov
cov
cov
coupling threshold gchain,K
and one-loop threshold g1−loop,K
both strictly exceed gfull,K
:= gKP,K
(8/8 complete
1
curvature-bottleneck elimination), and with flQ,K := 2 fl2,cov,K2 ,
−1
tr −1
(Heff
) − Heff
≤
op

Eop,tot
≤ 2.66 × 10−4 < 10−3 .
flQ,K flQ,tr

Proof. (a) Since λG,1 IP
⪯ Gcov,K ⪯ ΛG I, the self-adjoint operator RG :=P
I − Gcov,K /ΛG satisfies 0 ⪯ RG ⪯ qG I.
∞
∞
−1
−1
−1
n
n
M −1
Hence G−1
=
Λ
R
,
so
the
remainder
G
−
S
=
Λ
M
cov,K
G
cov,K
G
n=0 G
n=M RG = RG Gcov,K is self-adjoint,
−1
M
positive semidefinite, and bounded in operator norm by qG
/λG,1 . Conjugating 0 ⪯ G−1
cov,K − SM ⪯ Gcov,K
−1
∗
∗
by Q and Q yields 0 ⪯ PM − Pker Q = Q (Gcov,K − SM )Q ⪯ I − Pker Q , hence Pker Q ⪯ PM ⪯ I. (b)
Replacing G−1
cov,K by SM∗ replaces Pker Q by the strictly finite-range PSD operator PM∗ (block range ≤ 2M∗ ),
M∗
introducing operator error at most Eop,gram = ΛH (ΛG /λG,1 )sSchur qG
in the coarse Schur complement (where
sSchur := (1 + µneg /fl1 )(1 + µneg /ΛH )). Combining the five explicit
error
budgets (15)–(16) into Eop,tot gives

−1
tr
tr −1
Heff
⪰ flQ,tr I := fl2,cov,K2 − (Q1−loop,norm + Cpol,coarse + Eop,tot ) I ≻ 0. The resolvent identity (Heff
) − Heff
=
−1
tr −1
tr
(Heff ) (Heff − Heff )Heff then bounds the covariance error by Eop,tot /(flQ,K flQ,tr ). All 24 certified rows are verified
in 35-digit outward-rounded interval arithmetic in src/certify ym245.py (Tables 1–3).

11


Table 3: Certified multi-exponential Mercator–Stirling bounds, strictly finite-range monotone PSD Neumann–
cov
Gramian FRD degrees (K∗ , M∗ , L∗ , Rc,∗ ), total covariance error (< 10−3 ), 8/8 bottleneck elimination (gfull,K
<
cov
gchain,K ), and simultaneous OS–Peierls exponent EOS .
cov /M cov K /M /L /R
Row Regime (Λ, G, θmax ) M2cov /K1,1
∗
∗
∗
c,∗ Cov. err. (ub)
3

1
2
3
4
5
6
7
8

5

Z4 , SU(2), 10−6
Z4 , SU(3), 10−6
Z4 , SU(2), 2×10−6
Z4 , SU(3), 2×10−6
Z4 , SU(3), 3×10−6
D4 , SU(2), 10−8
D4 , SU(3), 10−8
D4 , SU(3), 2×10−8

2.829/1.415/67.89
2.829/1.415/67.89
2.829/1.415/67.89
2.829/1.415/67.89
2.829/1.415/67.89
2.122/1.225/44.10
2.122/1.225/44.10
2.122/1.225/44.10

1496/1346/1/9
1499/1348/1/9
1515/1358/1/9
1523/1363/1/9
1551/1382/1/9
43778/2774/1/7
43841/2777/1/7
44203/2794/1/7

2.25×10−4
2.29×10−4
2.36×10−4
2.42×10−4
2.66×10−4
2.50×10−4
2.52×10−4
2.66×10−4

cov
gfull,K
(lb)

cov
gchain,K
(lb)

EOS (lb)

9.21×10−24
9.15×10−24
9.18×10−24
9.11×10−24
9.07×10−24
3.36×10−32
3.36×10−32
3.35×10−32

9.51×10−22
9.05×10−22
7.37×10−22
6.59×10−22
4.47×10−22
3.35×10−26
3.23×10−26
2.60×10−26

1.17×1034
1.19×1034
4.74×1034
4.81×1034
1.09×1035
1.87×1047
1.87×1047
7.52×1047

Verification Architecture, Scope Boundaries, and Open Frontier

Machine-checked and numerical verification.
suite deposited alongside this manuscript:

All results are backed by a three-tier reproducible verification

(1) Standalone Lean 4.36.0 (lean/Core.lean): 7 standalone theorems compiling cleanly under lean
-DwarningAsError=true with zero external dependencies, zero sorry, and zero Classical.choice (axiom audit strictly within {propext, Quot.sound}, with two theorems depending on zero axioms). They
formalize Lemma 2.1, exhaustive 24-root / 96-triangle zero-crossing verification, D4 site-reflection parity and
exact (2L)3 L = 8L4 FILS orbit cardinality for all L ∈ N, explicit computation over all 66 positive-root pairs
of the 48-diamond and 18-four-pyramid Bochner–Weitzenböck decomposition (4 apexes each, weight ratio
15),√exact word-weight invariants (53/4, 87/8) and (73/2, 237/8), Peierls small-field action budgets (96 and
432 2), and the universal 4D ℓ∞ shell identity (2m + 1)4 − (2m − 1)4 = 64m3 + 16m for all m ∈ Z.
(2) Zero-float 35-digit interval certifier (src/certify ym245.py): AST-audited zero-float mpmath.iv (35
decimal digits) plus exact scaled-integer (S = 296 ) outward-rounded LDLT factorizations for all 12 step-1
(16 × 16) and 12 step-2 (256 × 256) D4 fiber Laplacians and tree-matrix norms, implementing every closed-form
formula in Sections 2–4 and Appendix A and producing artifacts/ym245 certified.json (24/24 rows).
(3) Independent test suite (tests/test ym245.py): 7/7 passing tests covering AST zero-float auditing,
exhaustive D4 /(2LZ4 ) (L = 2, 4) reflection positivity and chessboard orbits, live SU(3) nonlinear gauge
covariance and Gcov ⪰ 12 I, live SU(3) curved D4 Bochner–Weitzenböck and independent eigvalsh fiber
gaps, live SU(3) Mercator–Stirling multi-exponential bounds (Kp = 6, 8) and Neumann–Gramian Loewner
monotonicity, Macdonald Haar constants and D4 small-field action bounds, and independent float64
recomputation of all 24 certified rows.
Candid scope boundaries and open problems.
boundaries of our theorems:

To prevent any overstatement of scope, we record the exact

 Two RG steps and weak-coupling regime: Theorems 3.2–4.2 apply to two consecutive RG steps (b = 2 → b = 4)
at extreme weak coupling (g0 ≤ 9.21 × 10−24 on Z4 with θmax ≤ 3 × 10−6 , and g0 ≤ 3.36 × 10−32 on D4
with θmax ≤ 2 × 10−8 ). In this regime, the Peierls exponents (EOS ∼ 1034 –1047 ) reflect deep Gaussian
concentration, and the large Neumann degrees (K∗ ≈ 1.5 × 103 –4.4 × 104 ) and ℓ1 → ℓ∞ curvature constants
(1019 –1026 ) are too weak to feed an iterated k-step RG induction without sharper multiscale resummation.
By contrast, Theorem 2.3, Proposition 3.1(a)–(b), Theorem 3.2(a), Theorem 3.4(a)–(b), Theorem 3.5(a), and
Theorem 4.2(a) are structural identities holding unconditionally in their stated domains.
 Small-field Gaussian measure in Pillar 3: Proposition 4.1(b) controls the small-field polymer expansion with
respect to the Gaussian fluctuation measure dµCcov,K restricted to ∥ue ∥F ≤ r⊥ ; integrating the complementary
large-field region into the RG step via Balaban’s R-operation [4] remains open.
 Formalization scope: lean/Core.lean formalizes the exact combinatorial, lattice-reflection, root-system, and
algebraic shell identities; the continuous Lie-group, Mercator–Stirling, Combes–Thomas, and Kotecký–Preiss
analysis is proved in Sections 2–4 and Appendix A, and numerically certified at 35-digit interval precision.

12


A

Closed-Form Specification of All Certified Analytic Constants

For complete self-contained checkability of Tables 1–3 from this manuscript alone, we record every curved Bochner–
Weitzenböck count, step-1/step-2 floor constant, one-loop determinant bound, complex KP polymer budget, and
FRD error term implemented in src/certify ym245.py.
A.1. Curved D4 Bochner–Weitzenböck constants (224 and 40). In a curved background U0 on D4
with θ(VT (U0 )) ≤Pθmax , integrating by parts the covariant Laplacian ⟨u, (−∆U0 )u⟩ = ⟨Dsq,U0 u, Dsq,U0 u⟩ +
⟨d∗0,U0 u, d∗0,U0 u⟩ + x,r<s ⟨u, [∇U0 ,r , ∇U0 ,s ]u⟩ produces two curvature terms (noting that for V ∈ SU(N ) with
eigenphases |ϕj | ≤ θ, AdV has eigenphases |ϕj − ϕk | ≤ 2θ, so ∥ AdV −I∥op = 2 sin(maxj,k |ϕj − ϕk |/2) ≤
min(2θ, 2 sin θ) for θ ∈ [0, π/2]):
+
(i) Covariant commutators (224θmax ): Fix a link direction r ∈ Φ+
D4 . There are 8 directions s ∈ ΦD4 \ {r} with
r·s = ±1 (each forming 2 adjacent diamonds incident to the link, giving 16 diamonds with 2-triangle loop angle
≤ 2θmax , adjoint factor 2, and symmetric cross-term factor 2, i.e. 16 · 8 = 128), and 3 orthogonal directions
s ∈ Φ+
D4 with r · s = 0 (each forming 2 incident squares bounded by a 4-triangle pyramid of loop angle
≤ 4θmax , adjoint factor 2, and factor 2, i.e. 6 · 16 = 96). Summing gives (128 + 96)θmax ∥u∥22 = 224θmax ∥u∥22 .

(ii) Diamond/pyramid parallel-transport residuals (40(1 + δY−1 ) sin2 θmax ): Expressing the curved square curl
Dsq,U0 u(x; r, s) in terms of elementary triangle curls d1,U0 u shifts link transports across one triangle holonomy
VT (∥ AdVT −I∥op ≤ 2 sin θmax , squared ≤ 4 sin2 θmax ). On each link direction r, the 32 positive-dot diamonds
(r · s = +1) contribute at most 4 residual hits/link and the 18 orthogonal four-pyramids (r · s = 0)
contribute 3 · 2 = 6 residual hits/link; applying Young’s inequality (a + b)2 ≤ (1 + δY )a2 + (1 + δY−1 )b2 yields
(4 + 6) · 4(1 + δY−1 ) sin2 θmax = 40(1 + δY−1 ) sin2 θmax ∥u∥22 .
1
A.2. Step-1 and Step-2 zero-cross-term spectral floor constants. With δY = 100
, let Afib,1 = 6 (Z4 ) /
4
4
12 (D4 ), Afib,2 = 24 (Z ) / 48 (D4 ), fiber graph max degrees dfib,1
12 (D4 ), dfib,2 = 8 (Z4 ) / 24 (D4 ),
p = 4 (Z4 ) /p
4
tree tube areas Atube,1 = 6 (Z ) / 8 (D4 ), tree norms ∥M ∥F = 13/2 (Z ) / 81/8 (D4 ), ∥M ∥op ≤ 2 (Z4 ) / 68
25
4
(D4 ), maxj ∥Mj ∥22 = 74 (Z4 ) / 23
16 (D4 ), Karcher ball multipliers (r0,mult , m0,mult ) = (6, 3) (Z ) / (8, 5) (D4 ), and
step-2 multiplicity cT 2 = 8 (Z4 ) / 16 (D4 ). Then:

lap
Ctree,1
:= 2 max ∥Mj ∥22 ,

1 + δY−1
dfib,j (2Afib,j θmax )2 (j = 1, 2),
λ2 (Gfib,j )
q
r

2
lap
lap
Ctree,2
:= ∥Q2cov,lin ∥op Ctree,1
+ cT 2 max ∥Mj ∥22 ,

Rtube,1 := ∥M ∥F (2Atube,1 θmax ) + δQ1,op ,

(1)
Rtube,2 := ∥Q2cov,lin ∥op ∥M ∥F (2Atube,1 θmax ) + ∥M ∥F (2Atube,1 θmax
)

lap
Cfib,j
:=

1 + δY
,
λ2 (Gfib,j )

εfib,j :=

j

j

cov,lin
+ δQ2,op ∥Qcov
∥op δQ1,op ,
1,K ∥op + ∥Q2
lap
lap
lap
Ctot,j
:= Cfib,j
+ (1 + δY )Ctree,j
,

lap
2
εtot,j := εfib,j + (1 + δY−1 )Rtube,j
+ Ctot,j
µBW

(j = 1, 2).

(j−1)

cov,lin
Here ∥Qcov,lin
∥op ≤ 1 + 2∥M ∥op + 2∥M ∥F (2r0,mult θmax ) and ∥Qcov
∥op .
j,K ∥op ≤ (1 + δQj )∥Qj
j

A.3. One-loop determinant
Hessian and chain-rule constants. On Z4 , set λgh
sc = 2−16 sin θmax , Λgh = 16,
√
Λg = 16 + (12 + 6 2) sin θmax , µneg,0 = 12λZ + 6√
sin θmax , and√(α1 , α2 ,√
rsc , rg , dblk , nown ) = (12,√48, 112, 3200, 4, 64).
217
√
On D4 , set λgh
sc = 300 2 − 24 sin θmax , Λgh = 8 2, Λg = 44 2 + 12 6 sin θmax , µneg,0 = 24 2λZ + 56 sin θmax ,
cov
cov
and (α1 , α2 , rsc , rg , dblk , nown ) = (96, 384, 320, 16704, 12, 192), with ΛH := Λg + δkII,1
and µneg := µneg,0 + δkII,1
.
gh 2
gh
2
2
Define st,sc := 4/(λsc ) , sk,sc := 4/λsc , st,g := LA , sk,g := ∥Ccov,K ∥ℓ1 →ℓ∞ , b1,gh,0 := 2csc , b2,gh,0 := 2csc , and
p
2
√
b1,gh,0 + 2Λgh st,sc ,
b2,gh
b1,gh
Cgh := gh + gh ,
λsc
(λsc )2

b1,gh :=

√
cov
L1,λ := Krat
Λg + 12 κcov
3 µLag st,g ,

p
b2,gh := b2,gh,0 + 4 b1,gh,0 st,sc + 2Λgh (sk,sc + 2st,sc ),
√
√ 2
√
b1,g :=
α1 + 2Λg st,g , b2,g := α2 + 4 α1 st,g + 2Λg (sk,g + 2st,g ),
√
√
c m2 n
2 cov √
2 cov
cov W pl pl
√
L2,λ := Krat
+
κ3
st,g Λg +
κ4 µLag (sk,g + 2st,g ),
8 2

13

2

16


√
p
with b1,g,II := ( b1,g + 12 L1,λ )2 , b2,g,II := b2,g + 2 N L2,λ , ωψ := (1 − ηψ,1 )−1 , ωJ := (1 − ϵJ,1 )−1 , βJ,1 :=
M cov /σ
mmax /8
cov
M2cov /σmin,1 , βJ,2 := M3cov /σmin,1 , βK,1 := K1,1
, βK,2 := cexact
(rK,1 ) Kmax
, γL,1 := 21−δQmin,1
, and
3
1−ϵJ,1
1
γL,2 :=

2
M3cov /σmin,1 +2γL,1
. Then
1−δQ1


2
1
ΛH
1  ΛH
2
+
+ dblk
(γL,2 + γL,1
)+
γL,1
2
12
fl1
2 fl1

2
2
+ ωψ βJ,2 + (ωψ βJ,1 ) + ωJ βK,2 + (ωJ βK,1 ) ,
(11)
r
p
p


4rsc b1,gh
4rg b1,g,II
dblk dG ΛH
+
+
γL,1 + ωψ βJ,1 + ωJ βK,1 .
(12)
Gcov
1−loop,∞ :=
gh
2fl
N
fl1
1
λsc
√
√
1
cov
cov
Setting Cchain,1−loop := N dG Gcov
1−loop,∞ Ccurv,ℓ1 , Cchain,pol := ( nown a∗ /ρ̃0 ) Ccurv,ℓ1 , flQ,K := 2 fl2,cov,K2 , and

9
fl2Q,K , 18 fl2,cov,K2 gives the one-loop and chain-rule coupling thresholds
budch := min 50000
s
fl2,cov,K2
2 budch
cov
cov
g1−loop,K :=
.
,
gchain,K
:= q
cov
2
4N C1−loop,K LA
C2
+ 4C
bud + C
1
cov
C1−loop,K
:= Cgh +

b2,g,II
b1,g,II
+
fl1
fl21

chain,pol

A.4. Complex Kotecký–Preiss polymer activity budget (ζtot ).

chain,1−loop

ch

chain,pol

(0)

Set acap
:= min a∗ ,
∗

ρ̃20 fl2,cov,K2 
with
20L2A

(0)

1
a∗ = 10−10 (Z4 ) / 10−14 (D4 ), bC = 1, ρ̃0 = 20
, and lattice neighborhood counts (npl,b , zlat , nlnk,sl , dcov , dgh,1 ) =
√
(96, 8, 688, 179, 33), (csl , ℓtree ) = (1248, 3) on Z4 and (512, 24, 2416, 1357, 169), (8448 2, 2) on D4 . With ew :=
cap
cap
ea∗ +1 , define ζcap := acap
and lf cap := acap
∗ / ew dcov + 4ew (dcov − 1)a∗
∗ /(10ew dcov ). Choose ucert ≥ 2 by
interval bisection so that
!
r
ln nlnk,sl + d2G (ln ucert + 1 − ucert )
ucert dG
≤ lf cap ,
r⊥ :=
.
(13)
termlf := exp
dcov
fl1
√
√
√
√
1
For trial coupling g > 0 with gr⊥ ≤ 50
, set tζ := g ρ̃0 / 2, dad := e 2gρ̃0 − 1, dpl := empl gρ̃0 / 2 − 1, w1 := 2 2g ρ̃0 ,
√
√
√
wsc := 2 2g ρ̃0 , dw1 := ew1 − 1, dwsc := ewsc − 1, etree := e 2ℓtree gρ̃0 , ∆µLag := (1 − δQ1 )−1 (2cW npl N etree dpl +
µLag (etree − 1)), and µLag,c := (1 − δQ1 )−1 µLag + ∆µLag . In the complexified continuity bootstrap, set ξmax :=
(Kmax + 1)tζ , reff,ζ := erK,1 +Kmax tζ +ξmax − 1, qζ := (1 + reff,ζ )/(1 − reff,ζ ), δJζ := (qζ + qζ2 )(Kmax tζ + ξmax ), and
√
δL,ζ := δJζ /(1−ηψ,1 −δJζ ). With r̂ := ew1 r⊥ , t̂sl := Kmax (1+δL,ζ )gr̂/ 2, rsl := erK,1 +t̂sl −1, qsl := (1+rsl )/(1−rsl ),
2
c3,sl := (2−rsl ) (1−rsl )−2 +6(1−rsl )−3 +6(1−rsl )−4 , and εQ,sl := (qsl +qsl
)t̂sl , define the quadratic complex-shift
2
perturbations (d∗ := 2dad + dad )
2
∆QW := 14 cW m2pl npl,b dpl r⊥
,

2
∆Qgf := 12 csc · 16zlat d∗ r⊥
,

cov
2
∆QLag := 81 Krat
∆µLag nown r⊥
,

cov
Λζ := ΛH + 12 cW m2pl npl,b dpl + 16csc zlat d∗ + 14 Krat
∆µLag nown ,
2
2
2
∆Qfib := 12 Λζ (2δL,ζ + δL,ζ
)nlnk,sl r⊥
,
∆Qframe := 12 ΛH (2dw1 + d2w1 )nlnk,sl r⊥
,


√
√
√

∆MFP := e2wsc csc zlat 2(1 + dad )2 ψϕ ( 2gr̂) + (1 + ψϕ ( 2gr̂)) e 2g(r̂+ρ̃0 ) − 1 + Λgh (2dwsc + d2wsc ),
2

x
where ψϕ (x) := 12 x + 12(1−(x/2π)
2 ) . Then the seven local polymer action terms on the block-cluster polymer
system (polymers are connected unions of b = 2 blocks with standard overlap incompatibility) are:
√
√
√
(mpl gr̂/ 2)3 empl gr̂/ 2
VW := cW npl,b
,
Vsl := csl gr̂3 (1 + 2gr̂),
2
6g
3/2

1
Kmax mmax
nown N (gr̂)2
c3,sl
µLag,c nown gr̂3 ,
HHaar :=
,
HQ := 2dblk dG − ln(1 − εQ,sl ) ,
6
8
12
∆Qtot := e2w1 (∆QW + ∆Qgf + ∆QLag + ∆Qfib ) + ∆Qframe ,
15dG ∆bself 
∆MFP 
2∆MFP
Uself :=
∆bself :=
,
Tcov := 64 dgh,1
,
gh
1 − ∆bself
Λgh
λsc

VLag :=

and the total Kotecký–Preiss activity bound is


ζtot := eVW +Vsl +VLag +∆Qtot +HHaar +HQ +Uself − 1 + termlf + Tcov exp
14

15dG
4032dgh,1


≤ ζcap .

(14)


cov
A.5. Strictly finite-range FRD truncation budgets (Eop,tot ). At gfull := gKP,K
, define Q1−loop,fine :=
2
cov
2
2
gfull N C1−loop,K , Q1−loop,norm := Q1−loop,fine LA , Qch,norm := gfull Cchain,1−loop + gfull Cchain,pol , qA := 1 − fl1 /ΛH ,
qG := 1 − λG,1 /ΛG,1 , qgh := 1 − λgh
sc /Λgh , q1−loop := max(qA , qgh ), and sSchur := (1 + µneg /fl1 )(1 + µneg /ΛH ). The
five strictly finite-range truncation errors at degrees (K∗ , M∗ , L∗ , Rc,∗ ) are
K∗
Eop,cl := ΛH sSchur qA
,

Eop,gram := ΛH

√
ΛH
Eop,lift := 2(Q1−loop,fine + Cpol,fine ) sSchur p
q K∗ ,
fl1 fl2,cov,K2 A

ΛG,1
M∗
sSchur qG
,
λG,1

L∗
Eop,1l := 2 q1−loop
Q1−loop,norm ,

(15)

Eop,pol := e−(Rc,∗ +1) Cpol,coarse ,

Eop,tot := Eop,cl + Eop,lift + Eop,gram + Eop,1l + Eop,pol + Qch,norm ,

(16)

yielding flQ,tr := fl2,cov,K2 − (Q1−loop,norm + Cpol,coarse + Eop,tot ) > 0 and covariance error Eop,tot /(flQ,K flQ,tr ) ≤
2.66 × 10−4 < 10−3 .

References
[1] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge theories. I. Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics,
98(1):17–51, 1985.
[3] Tadeusz Balaban. Renormalization group approach to lattice gauge field theories. I. Generation of effective actions in a small field approximation and a coupling constant renormalization in four dimensions.
Communications in Mathematical Physics, 109(2):249–301, 1987.
[4] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds for the R
operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[5] Albrecht Böttcher and David Wenzel. The Frobenius norm and the commutator. Linear Algebra and its
Applications, 429(8–9):1864–1885, 2008.
[6] Franco Brezzi. On the existence, uniqueness and approximation of saddle-point problems arising from
Lagrangian multipliers. Revue Française d’Automatique, Informatique, Recherche Opérationnelle. Analyse
Numérique, 8(R2):129–151, 1974.
[7] David C. Brydges, Giambattista Guadagni, and Pronob K. Mitter. Finite range decomposition of Gaussian
processes. Journal of Statistical Physics, 115(1–2):415–449, 2004.
[8] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review D, 26(10):2955–
2958, 1982.
[9] Jean-Michel Combes and Lawrence Thomas. Asymptotic behaviour of eigenfunctions for multiparticle
Schrödinger operators. Communications in Mathematical Physics, 34(4):251–270, 1973.
[10] Jonathan Dimock. The renormalization group according to Balaban – I. Small fields. Reviews in Mathematical
Physics, 25(7):1330010, 2013.
[11] Jürg Fröhlich, Robert Israel, Elliott H. Lieb, and Barry Simon. Phase transitions and reflection positivity. I.
General theory and long range lattice models. Communications in Mathematical Physics, 62(1):1–34, 1978.
[12] Hermann Karcher. Riemannian center of mass and mollifier smoothing. Communications on Pure and Applied
Mathematics, 30(5):509–541, 1977.
[13] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in
Mathematical Physics, 103(3):491–498, 1986.
[14] Ian G. Macdonald. The volume of a compact Lie group. Inventiones Mathematicae, 56(2):93–95, 1980.

15


[15] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics, 110(2):440–471,
1978.
[16] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

16
