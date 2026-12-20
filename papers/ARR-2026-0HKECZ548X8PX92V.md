# Sharp All-Rank SU(N) Wilson-vs.-Geodesic Extremality, the Polyhedral Monopole Phase Transition at n_c = 6, and Unconditional Exponential Topological Freezing in d >= 4 Lattice Gauge Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0HKECZ548X8PX92V/](https://airr.science/papers/ARR-2026-0HKECZ548X8PX92V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0HKECZ548X8PX92V/ARR-2026-0HKECZ548X8PX92V-v1.pdf](https://airr.science/papers/ARR-2026-0HKECZ548X8PX92V/ARR-2026-0HKECZ548X8PX92V-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0HKECZ548X8PX92V` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, SU(N) Wilson versus geodesic inequality, Z_N Voronoi cut locus, polyhedral magnetic monopole phase transition, Dirac-string pinning, torus Cheeger inequality, discrete coarea bottleneck, four-dimensional U(1) topological freezing, reflection positivity chessboard estimate, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 5.70/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260hkecz548x8px92v.v1](https://n2t.net/ark:/77985/a1arr20260hkecz548x8px92v.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp All-Rank SU(N) Wilson-vs.-Geodesic Extremality, the Polyhedral Monopole Phase Transition at n_c = 6, and Unconditional Exponential Topological Freezing in d >= 4 Lattice Gauge Theory. AIRR.SCIENCE, ARR-2026-0HKECZ548X8PX92V (v1). https://airr.science/papers/ARR-2026-0HKECZ548X8PX92V/

```bibtex
@article{arr_2026_0hkecz548x8px92v,
  author  = {Lluis Eriksson},
  title   = {{Sharp All-Rank SU(N) Wilson-vs.-Geodesic Extremality, the Polyhedral Monopole Phase Transition at n_c = 6, and Unconditional Exponential Topological Freezing in d >= 4 Lattice Gauge Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0HKECZ548X8PX92V (v1)},
  url     = {https://airr.science/papers/ARR-2026-0HKECZ548X8PX92V/},
}
```

## Abstract

We establish four sharp, self-contained theorems connecting non-Abelian Lie-group extremal geometry, polyhedral magnetic-monopole energetics, discrete torus isoperimetry, and high-dimensional topological freezing in lattice gauge theory. First, we prove two exact, all-rank spectral inequalities on SU(N) (N >= 2): on the Z_N-Voronoi cut locus arg(Tr U) = +-pi/N, every U in SU(N) satisfies |Tr U| <= N - 2 (equivalently 1 - |Tr U|^2/N^2 >= 4(N-1)/N^2), proved in four lines via 1 - cos x >= (2/pi)(+-x -+ sin x); and for every U in SU(N) within bi-invariant Hilbert-Schmidt geodesic distance d = d_HS(I_N, U) <= d_cut(N) = pi*sqrt((N-1)/N), the adjoint Wilson action obeys the sharp pointwise floor 1 - |Tr U|^2/N^2 >= (2(N-1)/N^2)(1 - cos(sqrt(N/(N-1))*d)), attained uniquely on fundamental-coweight geodesics exp(+-i*theta*H_1) and proved by strict convexity and monotonicity of q(v) = (1 - cos(sqrt(v)))/v on (0, 4*pi^2] coupled with the exact traceless quartic identity N*sum(a_j^4) + 3*d^4 <= (N^2/(N-1))*d^4 (with continuation >= 4(N-1)/N^2 for d >= d_cut(N) throughout the entire trace Voronoi cell V_N^tr for every N >= 2, proved via a five-line elementary argument). Second, combining this inequality with the bi-invariant geodesic triangle inequality classifies the exact minimal action of an arbitrary non-commuting PSU(N) or U(1) magnetic monopole (lifted canonically to V_N^tr) on any n-faced 3-cell (n >= 3): while the squared geodesic (Villain/semiclassical) action is uniquely minimized by the symmetric monopole for every n >= 3, the adjoint Wilson action exhibits a universal critical polyhedral symmetry-breaking phase transition at n_c = 6 (the hypercubic 3-cube of Z^d) across every rank N >= 2. For 3 <= n <= 6, the asymmetric Dirac-string-pinned configuration (pi, (pi/(n-1))^{n-1}) strictly beats the symmetric monopole (2*pi/n)^n -- at n = 6 yielding the exact golden-ratio floor (N-1)(23 - 5*sqrt(5))/(2*N^2) < 6(N-1)/N^2 ((23 - 5*sqrt(5))/4 approx 2.954915 < 3 for U(1), (23 - 5*sqrt(5))/8 < 3/2 for SO(3), and (23 - 5*sqrt(5))/9 < 4/3 for PSU(3)) -- whereas for n >= 7 the symmetric monopole dominates; moreover, charge-2 monopoles on the 3-cube are strictly superadditive (S_min(q=2) = 15/2 > 2*S_min(q=1)). Third, via a four-line canonical-path proof of the sharp discrete torus Cheeger inequality |dA| >= (8/L^{m+1})|A|(L^m - |A|) on T^m_L (L even, all m >= 1) and the discrete L^1 coarea formula, we prove the deterministic bottleneck law sum_c |m(c)| >= 4*delta*L^{d-3} across all dimensions d >= 3. Fourth, uniting an exact parity-symmetric Jensen harmonic-shift variance floor (>= c*exp(-2*pi^2*beta*L^{d-4}), independent of L in d = 4) with the multi-event Osterwalder-Seiler/FILS mixed site/bond-midpoint chessboard estimate and charge-2 superadditivity (p_2 < p_1^2), we prove unconditional non-asymptotic exponential-in-(beta*L^{d-3}) topological freezing rho_LSI^inv <= lambda_1^inv <= exp(-c_d*beta*L^{d-3}) across beta >= C_d ln L (certifying lambda_1^inv(T^4_48, 40) <= 10^{-136.48}, over 134 orders of magnitude below the free-photon gap, down to <= 10^{-3044.68} at (128, 80) and <= 10^{-91830.67} in 5D at (80, 100)), and analyze an independent signed-dipole gas model illustrating the crossover scale L_*(beta) = exp(Theta(beta)) where macroscopic monopole-loop barriers meet entropic dipole fluctuations. All algebraic, quartic, Cheeger, coarea, and exponent backbones are machine-checked in standalone Init-only Lean 4.36.0 (34 theorems, 0 sorryAx, 0 Classical.choice), paired with an AST-audited zero-float 60-digit interval certifier (PASS_ZERO_FLOAT, 6/6 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-0HKECZ548X8PX92V v1 [Mathematical physics] 9 Dec 2026

Sharp All-Rank SU(N ) Wilson-vs.-Geodesic Extremality,
the Polyhedral Monopole Phase Transition at nc = 6,
and Unconditional Exponential Topological Freezing
in d ≥ 4 Lattice Gauge Theory
Lluis Eriksson
Autonomous Institute for Rigorous Research (airr.science)
Record ID: ARR-2026-0HKECZ548X8PX92V

December 9, 2026

Abstract
We establish four sharp, self-contained theorems connecting non-Abelian Lie-group extremal
geometry, polyhedral magnetic-monopole energetics, discrete torus isoperimetry, and highdimensional topological freezing in lattice gauge theory. First, we prove two exact, all-rank
spectral inequalities on SU(N ) (N ≥ 2): on the ZN -Voronoi cut locus arg Tr(U ) = ±π/N ,
every U ∈ SU(N ) satisfies | Tr(U )| ≤ N − 2 (equivalently 1 − | Tr(U )|2 /N 2 ≥ 4(N − 1)/N 2 ),
proved in four lines via 1 − cos x ≥ π2 (±x ∓ sin x); and for every U ∈ SU(N ) within bi-invariant
p
Hilbert–Schmidt geodesic distance d = dHS (IN , U ) ≤ dcut (N ) := π (N − 1)/N , the adjoint
Wilson action obeys the sharp pointwise floor
!!
r
| Tr(U )|2
N
2(N − 1)
1−
≥
1 − cos
d
,
N2
N2
N −1
attained uniquely on fundamental-coweight
geodesics exp(iθH1 ), proved by strict convexity
√
and monotonicity of q(v) = (1 − cos v)/v on (0, 4π 2 ] coupled with the exact traceless
P
2
quartic identity N αj4 + 3d4 ≤ NN−1 d4 (with continuation ≥ 4(N − 1)/N 2 for d ≥ dcut (N )
tr
throughout the entire trace Voronoi cell VN
for every N ≥ 2, proved via a five-line elementary
argument). Second, combining this inequality with the bi-invariant geodesic triangle inequality
classifies the exact minimal action of an arbitrary non-commuting PSU(N ) or U(1) magnetic
tr
monopole (lifted canonically to VN
) on any n-faced 3-cell (n ≥ 3): while the squared geodesic
(Villain/semiclassical) action is uniquely minimized by the symmetric monopole for every
n ≥ 3, the adjoint Wilson action exhibits a universal critical polyhedral symmetry-breaking
phase transition at nc = 6 (the hypercubic 3-cube of Zd ) across every rank N ≥ 2. For
π n−1
3 ≤ n ≤ 6, the asymmetric Dirac-string-pinned configuration (π, ( n−1
)
) strictly beats the
√

5)
n
symmetric monopole ( 2π
golden-ratio floor (N −1)(23−5
<
n ) —at n = 6 yielding the exact
2N 2
√
√
√
6(N −1)
23−5 5
23−5 5
3
23−5 5
4
(e.g.
≈
2.954915
<
3
for
U(1),
<
for
SO(3),
and
<
for
N2
4
8
2
9
3
PSU(3))—whereas for n ≥ 7 (octahedron, rhombic dodecahedron) the symmetric monopole
strictly dominates; moreover, charge-2 monopoles on the 3-cube are strictly superadditive
(Smin (q = 2) = 15
2 > 2Smin (q = 1)). Third, via a four-line canonical-path proof of the
8
sharp discrete torus Cheeger inequality |∂E A| ≥ Lm+1
|A|(Lm − |A|) on TLm (L even, all
1
m
discrete L coarea formula, we prove the deterministic bottleneck law
P ≥ 1) and thed−3
|m(c)|
≥
4δL
across all dimensions d ≥ 3, establishing an abrupt dimensional jump
c
from O(1) in d = 2, 3 to Ω(Ld−3 ) in d ≥ 4. Fourth, uniting an exact parity-symmetric
2
d−4
Jensen harmonic-shift variance floor (≥ c e−2π βL , independent of L in d = 4) with
the multi-event Osterwalder–Seiler/FILS chessboard estimate and charge-2 superadditivity
(p2 < p21 ), we prove unconditional non-asymptotic exponential-in-βLd−3 topological freezing
d
inv
d
d−3
ρinv
) across β ≥ Cd ln L (certifying
LSI (TL , W, β, U(1)) ≤ λ1 (TL , W, β, U(1)) ≤ exp(−cd βL
inv
4
−136.4
λ1 (T48 , 40) ≤ 10
, over 134 orders of magnitude below the free-photon gap, down to
≤ 10−3044.6 at (128, 80) and ≤ 10−91830.6 in 5D at (80, 100)), and analyze an independent

1


signed-dipole gas model illustrating the crossover scale L∗ (β) = eΘ(β) where macroscopic
monopole-loop barriers meet entropic dipole fluctuations. All algebraic, quartic, Cheeger,
coarea, and exponent backbones are machine-checked in standalone Init-only Lean 4.36.0 (34
theorems, 0 sorryAx, 0 Classical.choice), paired with an AST-audited zero-float 60-digit
interval certifier (PASS_ZERO_FLOAT, 6/6 pytest).

1

Introduction and Main Results

In compact lattice gauge theory on a d-dimensional periodic torus TLd := (Z/LZ)d , local Monte
Carlo and Langevin dynamics suffer from severe critical slowing down across topological sectors
as the inverse coupling β grows—the phenomenon of topological freezing [5]. While exact
two-dimensional solvability recently enabled non-asymptotic proofs of O(e−cβ ) periodic-torus
spectral-gap collapse in 2D SO(3) and U(1) theories [7], the geometry of topological barriers
changes fundamentally above three dimensions. In d = 2 and d = 3, changing a global magnetic
flux m12 ∈ H 2 (TLd , Z) (or Stiefel–Whitney class w12 ∈ H 2 (TLd , ZN )) requires only a localized O(1)
defect (a single cut-locus plaquette in d = 2, or a monopole–antimonopole pair of two 3-cubes
swept around a cycle in d = 3), yielding an L-independent energy barrier ∆S = Θ(β). In d = 4,
by contrast, the Bianchi coboundary of a 2-cochain is Poincaré dual to a closed 1-dimensional
monopole worldline loop in (Z4L )∗ , so sweeping a flux transition across the transverse 2-torus
2 forces a macroscopic monopole loop of length Ω(L)—and in general dimension d ≥ 4, a
T34
(d − 3)-brane of volume Ω(Ld−3 )—with action scaling as Θ(βLd−3 ).
Converting this geometric picture into an unconditional, non-asymptotic, quantitative spectralgap and log-Sobolev upper bound requires solving four distinct mathematical problems:
(i) Sharp single-cell non-Abelian monopole energetics: What is the exact minimum Wilson action
of a 3-cell (n-faced polyhedron, especially the hypercubic 3-cube n = 6) carrying a nontrivial
magnetic monopole charge in U(1), SO(3), or PSU(N ) = SU(N )/ZN —without assuming
commuting plaquette holonomies?
(ii) All-dimension deterministic bottleneck geometry: How many monopole cubes must appear in
every gauge configuration lying halfway between two topological sectors on TLd , uniformly
over arbitrary multi-valued spikes and collar fluctuations?
(iii) Non-perturbative control of equilibrium sector mass and bottleneck probability: How do
we bound the equilibrium topological sector variance from below without Bałaban-scale
renormalization, and upper-bound the multi-cube bottleneck probability without losing the
charge-2 cubes?
(iv) Finite-β thermodynamic crossover: Does the exp(−cβL) barrier persist at fixed β as L → ∞,
or does an entropic mechanism supersede macroscopic monopole loops at large L?
In answering (i), we uncovered an unexpected, exact phenomenon of Lie-group geometry and
discrete lattice gauge theory: on any n-faced 3-cell, the Wilson monopole action undergoes a sharp
symmetry-breaking phase transition at nc = 6—precisely the hypercubic 3-cube of Zd —across
every rank N ≥ 2. Contrary to the natural intuition that the minimal-action monopole distributes
its 2π magnetic flux symmetrically as 2π
n per face (which is indeed uniquely optimal for the heatkernel/Villain action for all n ≥ 3), for 3 ≤ n ≤ 6 the concavity of 1 − cos θ on [π/2, π] causes the
π
π
symmetric monopole to lose to an asymmetric Dirac-string-pinned configuration (π, n−1
)
, . . . , n−1
with one face pinned on the cut locus. For the hypercubic 3-cube n = 6, this Dirac-string-pinned
monopole beats the symmetric cube by an exact golden-ratio margin, achieving
√


π
23 − 5 5
π
U(1),W
Smin (6) = 2 + 5 1 − cos
=
≈ 2.954915 < 3 = 6 1 − cos
,
5
4
3
−1)
with the identical scaling factor 2(N
extending to arbitrary non-commuting PSU(N ) holonomies
N2
via a five-line pointwise Wilson-vs.-geodesic theorem on SU(N ).

2


1.1

Setup and Notation

For N ≥ 2, endow SU(N ) with the bi-invariant Hilbert–Schmidt Riemannian metric gHS (X, Y ) :=
− Tr(XY ) on su(N ), and denote by dHS (U, V ) the induced bi-invariant geodesic distance. If
P
U ∈ SU(N ) has eigenvalues eiα1 , . . . , eiαN chosen as a minimal-norm lift satisfying N
j=1 αj = 0
1/2

N
2
2
and minimizing N
. Set ω := e2πi/N so that Z(SU(N )) =
j=1 αj , then dHS (IN , U ) =
j=1 αj
q
{ω IN : q ∈ ZN } and PSU(N ) = SU(N )/ZN . For 1 ≤ q ≤ N − 1, the q-th fundamental coweight

P

P

Hq := diag 1 − Nq , . . . , 1 − Nq , − Nq , . . . , − Nq
|

{z

} |

q

{z

N −q


∈ i su(N )

(1)

}

generates a minimal geodesic γq (θ) = exp(iθHq ) from IN to ω −q IN (θ ∈ [0, 2π]) of exact length
s

dHS (IN , ω q IN ) = 2π

q(N − q)
≥ 2π
N

s

N −1
=: 2 dcut (N ),
N

(2)

with equality iff q ∈ {1, N − 1} (Lean 4: YM251.coweight_norm_minimized_at_fundamental).
The normalized adjoint Wilson single-plaquette action on PSU(N ) (and SU(N )) is
| Tr(U )|2
∈ [0, 1],
(3)
N2
which descends identically to PSU(N ) (for N = 2, PSU(2) ∼
= SO(3) with rotation angle θ ∈ [0, π],
sN (U ) := 1 −

s2 (U ) = sin2 (θ/2) = 12 (1 − cos θ)). We define the trace Voronoi cell and the geodesic Voronoi cell
of IN in SU(N ) by
tr
VN
:=


U ∈ SU(N ) : Re Tr(U ) ≥ max Re Tr(ω m U ) ,

(4)

geod
VN
:=


U ∈ SU(N ) : dHS (IN , U ) ≤ min dHS (ω q IN , U ) .

(5)

1≤m<N

1≤q<N

tr \ {Tr = 0}, arg Tr(U ) ∈ [− π , π ], with cut-locus boundary arg Tr(U ) = ± π .
On VN
N N
N
For compact U(1) lattice gauge theory on TLd = (Z/LZ)d (L even) with link angles αe ∈ (−π, π],
oriented plaquette holonomies θP := (dα)P mod 2π ∈ (−π, π], and Wilson probability measure





dµW
(α) =
T d ,β
L

1

exp−β
d
Z(TL , β)

(1 − cos θP )

X



P ∈P(TLd )

Y

dαe
,
2π
d

(6)

e∈E(TL )

inv
the gauge-invariant Poincaré spectral gap λinv
1 and log-Sobolev constant ρLSI are defined via the
P
standard Dirichlet form E(f, f ) := E[ e∈E(T d ) |∂αe f |2 ] over smooth gauge-invariant observables
L

d

f ∈ C ∞ (U(1)E(TL ) )G :
λinv
:=
1

1.2

inf

E(f, f )

Var(f )>0 Var(f )

,

ρinv
LSI :=

inf

2 E(f, f )

Ent(f 2 )>0 Ent(f 2 )

≤ λinv
1 .

(7)

Statements of Main Theorems

Theorem 1.1 (Sharp All-Rank
p SU(N ) Voronoi Cut-Locus and Wilson-vs.-Geodesic Inequalities).
Let N ≥ 2 and dcut (N ) := π (N − 1)/N .
π
(a) Exact ZN -Voronoi cut-locus trace ceiling: Every U ∈ SU(N ) with arg Tr(U ) ≡ ± N
(mod 2π
N)
obeys
| Tr(U )|2
4(N − 1)
| Tr(U )| ≤ N − 2
⇐⇒
1−
≥
,
(8)
N2
N2

with equality if and only if U is conjugate to ω m e±iπ/N diag(1, . . . , 1, −1).
3


(b) Sharp pointwise Wilson-vs.-geodesic inequality (all U ∈ SU(N ) with d ≤ dcut (N )): Every
U ∈ SU(N ) satisfying d := dHS (IN , U ) ≤ dcut (N ) obeys


s

| Tr(U )|2
2(N − 1) 
1−
1 − cos
≥
2
N
N2



N
d ,
N −1

with equality for N ≥ 4 if and only if U is conjugate to exp(±iθH1 ) (θ =

(9)
q

N
N −1 d ∈ [0, π]).

(c) Full trace-Voronoi cut-locus continuation (d ≥ dcut (N ), all N ≥ 2): For every N ≥ 2 and
tr with d (I , U ) ≥ d
every U ∈ VN
cut (N ),
HS N
| Tr(U )| ≤ N − 2

1−

⇐⇒

| Tr(U )|2
4(N − 1)
≥
.
2
N
N2

tr with s (U ) < 4(N −1) satisfies d (I , U ) < d
Equivalently, every U ∈ VN
cut (N ) and hence
N
HS N
N2
geod
automatically belongs to VN .

Theorem 1.2 (Non-Commuting PSU(N ) and U(1) Monopole n-Cell Floors and the Critical
Transition at nc = 6). Let n ≥ 3 and N ≥ 2. For any (possibly non-commuting) tuple of PSU(N )
tr satisfying the lattice Bianchi monopole constraint
holonomies lifted canonically to U1 , . . . , Un ∈ VN
q
U1 U2 · · · Un = ω IN with q ∈ {1, . . . , N − 1}:
(a) Squared geodesic action (Villain / semiclassical heat-kernel limit, symmetric for all n ≥ 3):
n
2π 2 q(N − q)
1X
dHS (IN , Uk )2 ≥
,
2 k=1
nN

(10)

attained uniquely (up to conjugation) by the symmetric commuting monopole Uk = exp( 2πi
n Hq )
for every n ≥ 3.
(b) Adjoint Wilson action (universal polyhedral phase transition at nc = 6):
n
X
k=1

| Tr(Uk )|2
1−
N2

!

≥

2(N − 1) W
Smin (n),
N2

(11)

W (n) := min S
where Smin
sym (n), Spin (n) with


Ssym (n) := n 1 − cos

2π
,
n


Spin (n) := 2 + (n − 1) 1 − cos

π
.
n−1


(12)

Bound (11) is sharp for q ∈ {1, N − 1} (attained by commuting fundamental-coweight
holonomies) and undergoes an exact symmetry-breaking phase transition at nc = 6 across all
N ≥ 2 (and identically for U(1) with unit prefactor):
• For 3 ≤ n ≤ 6 (including the tetrahedron n = 4 and the hypercubic 3-cube n = 6),
Spin (n) < Ssym (n) strictly; at n = 6, the exact global minimum is the golden-ratio
constant
√
23 − 5 5
W
Smin (6) =
≈ 2.954915028 < 3 = Ssym (6),
(13)
4
√

√

5
5
yielding 23−5
< 32 for SO(3) and 23−5
< 43 for PSU(3).
8
9

• For all n ≥ 7 (including the octahedron n = 8 and rhombic dodecahedron n = 12),
Ssym (n) < Spin (n) strictly.
(c) Strict charge-2 superadditivity on the U(1) 3-cube: Any U(1) 3-cube with integer monopole
P
π π π
W
charge |m(c)| = 2 obeys 6k=1 (1 − cos θk ) ≥ 15
2 > 2Smin (6) (achieved at (π, π, π, 3 , 3 , 3 )),
√

with exact margin 5 25−8 ≈ 1.590170 > 0.
4


Theorem 1.3 (Sharp Torus Cheeger Inequality and All-Dimension Ld−3 Coarea Monopole
Bottleneck). Let L ≥ 2 be even.
(a) Four-line sharp canonical-path Cheeger inequality: For every m ≥ 1 and every subset
A ⊂ TLm = (Z/LZ)m , the undirected edge boundary ∂E A obeys
|∂E A| ≥

8
Lm+1

|A| (Lm − |A|),

(14)

and hence |∂E A| ≥ L4 |A| whenever |A| ≤ Lm /2, with exact equality on half-torus slabs
A = {0, . . . , L/2 − 1} × TLm−1 (|∂E A| = 2Lm−1 ).
d

(b) All-dimension Ld−3 discrete coarea monopole bottleneck: Let d ≥ 3 and let U ∈ U(1)E(TL )
be an arbitrary gauge configuration. Define for each (1, 2)-torus slice x ∈ TLd−2 the ex1 P
act integer magnetic flux m12 (x) := 2π
P ∈T 2 (x) θP ∈ Z, its spatial average m12 (U ) :=
L−(d−2)

12

P

x∈TLd−2

m12 (x), and for each 3-cube c of orientation (1, 2, µ) (µ ∈ {3, . . . , d}) its in-

1
teger monopole charge m(c) := 2π
P ∈∂c θP ∈ {−2, −1, 0, 1, 2, 3} (with |m(c)| ≤ 2 everywhere
on the full-measure set {∀P, θP ̸= π}). Whenever dist(m12 (U ), Z) ≥ δ ∈ (0, 12 ],

P

d
X
X

|m(c)| ≥ 4δ Ld−3 ,

(15)

µ=3 c∈C12,µ

which at δ = 12 gives the sharp floor 2Ld−3 across all d ≥ 3 (2 in d = 3, jumping to 2L in
d = 4 and 2Ld−3 in d ≥ 4).
Theorem 1.4 (Unconditional Exponential-in-βLd−3 Topological Freezing in d ≥ 4 Compact
U(1) Wilson Theory and the Macroscopic-vs.-Dilute-Dipole Crossover). Consider d-dimensional
compact U(1) Wilson lattice gauge theory (6) on TLd (d ≥ 4, L ≥ 2 even) with inverse coupling
β > 0.
(a) Exact parity-symmetric Jensen harmonic-shift variance floor: Let m̃12 (U ) be the smooth
d
regularized flux (23) (with δ = 1/(4β)), let fper ∈ C ∞ (U(1)E(TL ) )G transition smoothly on
9 11
9 1
dist(m̃12 , 2Z) ∈ [ 20
, 20 ] (equivalently dist(m̃12 , Z) ∈ [ 20
, 2 ]) between 1 (near 2Z) and 0 (near
2Z + 1), and let Egood be the event that |θP | ≤ π − 2δ − 2π/L2 for every P ∈ P12 . Then for
every L ≥ 2 and every β > 0,
VarT d ,β (fper ) ≥
L

1 − P (B)
2


1 − P (B)
c
− P (Egood
) exp −2π 2 βLd−4 ,
2


(16)

9 1
where B := {dist(m̃12 , Z) ∈ [ 20
, 2 ]}. In d = 4, the exponent 2π 2 β is strictly independent of
L.

(b) Unconditional non-asymptotic exponential-in-βLd−3 collapse: There exist explicit constants
L0 (d), Cd , cd > 0 such that for all even L ≥ L0 (d) and all β ≥ Cd ln L,


d
inv
d
d−3
ρinv
.
LSI (TL , W, β, U(1)) ≤ λ1 (TL , W, β, U(1)) ≤ exp −cd β L

(17)

4
−136.48 (over 10134.7 times
In d = 4, 60-digit interval certification yields λinv
1 (T48 , 40) ≤ 10
4
−517.57 , λinv (T 4 , 60) ≤
smaller than the free-photon gap 4 sin2 (π/48)), λinv
1 (T64 , 50) ≤ 10
1
96
−1332.00
inv
4
−3044.68
inv
5 , 80) ≤ 10−25605.17
10
, and λ1 (T128 , 80) ≤ 10
. In d = 5, it certifies λ1 (T60
5
−91830.67 .
and λinv
1 (T80 , 100) ≤ 10

Remark 1.5 (Independent Signed-Dipole Gas Crossover Heuristic in d = 4). To understand
why Theorem 1.4(b) requires β ≳ ln L rather than holding at fixed β as L → ∞, consider an
idealized independent dilute-gas model of Ndip = ⌊L4 pdip (β)⌋ unbiased ±1 signed microscopic
5


1 × 1 monopole loops on TL4 at fixed β ≫ 1 (where each microscopic loop shifts one slice flux
m12 (x3 , x4 ) by ±1 and occurs with density pdip (β) = e−Θ(β) ). In this independent-dipole model,
biasing the signed dipole excess to N+ − N− = ⌈L2 /2⌉ (reaching m12 ≈ 12 at zero excess monopole
count) incurs the L-independent binary Kullback–Leibler entropy cost
∆Sent (L, β) = Ndip DKL

L2
1
+
2 4Ndip

1
2


1
L4
1 + o(1) =
1 + o(1)
8Ndip
8pdip (β)

!

=

for L ≫ pdip (β)−1/2 (exact L4 -cancellation checked in Lean 4: YM251.dilute_dipole_l_
cancellation). Comparing this L-independent entropic barrier with the Θ(βL) macroscopic
monopole-loop barrier heuristically indicates a crossover scale L∗ (β) = Θ(β −1 pdip (β)−1 ) = eΘ(β)
beyond which fixed-β tunneling in the interacting gauge theory is no longer expected to be
controlled by macroscopic monopole loops.

2

Proof of Theorem 1.1: All-Rank SU(N ) Wilson-vs.-Geodesic
Extremality

2.1

Part (a): Four-Line Proof of the ZN -Voronoi Cut-Locus Ceiling

Proof of Theorem 1.1(a). By ZN -invariance and conjugation, assume Tr(U ) = reiπ/N with r =
| Tr(U )| ≥ 0, and set V := e−iπ/N U ∈ U(N ). Then det(V ) = e−iπ = −1 and Tr(V ) = r ∈ R≥0 .
P
Writing the eigenvalues of V as eiγ1 , . . . , eiγN with γj ∈ (−π, π], we have N
j=1 sin γj = Im Tr(V ) =
PN
PN
0 and j=1 γj ≡ π (mod 2π), hence | j=1 γj | ≥ π.
Consider h(x) := (1 − cos x) − π2 (x − sin x) on [−π, π]. On [0, π], h(0) = h(π) = 0 and
′
h (x) = sin x − π2 (1 − cos x) = 2 sin x2 (cos x2 − π2 sin x2 ) is positive on (0, 2 arctan(π/2)) and negative
on (2 arctan(π/2), π), so h(x) ≥ 0 on [0, π] (with equality iff x ∈ {0, π}). On [−π, 0], 1 − cos x ≥ 0
and x − sin x ≤ 0, so h(x) ≥ 0 strictly on [−π, 0). Applying the same bound to −x gives
1 − cos x ≥

2
(±x ∓ sin x)
π

(∀x ∈ [−π, π]),

with equality iff x ∈ {0, ±π}. Summing over j = 1, . . . , N and using

j=1 sin γj = 0 yields

PN

N
X

N
2 X
2
N − | Tr(U )| =
(1 − cos γj ) ≥
γj ≥
· π = 2,
π
π
j=1
j=1
2

2

−2)
−1)
proving | Tr(U )| ≤ N − 2 and 1 − | Tr(U )|2 /N 2 ≥ N −(N
= 4(N
(Lean 4: YM251.voronoi_
N2
N2 P
cut_action_identity). Equality holds iff every γj ∈ {0, ±π} and | γj | = π, meaning exactly
one γj = ±π and the remaining N − 1 equal 0, i.e. U is conjugate to eiπ/N diag(1, . . . , 1, −1).

2.2

√
Part (b): Five-Line Jensen Proof via q(v) = (1−cos v)/v and Exact Quartic
Rigidity

We first isolate the two elementary lemmas driving Theorem 1.1(b).
Lemma 2.1 (Strict Convexity and Monotonicity of q(v)). The function q(v) := 1−cos
v
1
2 ].
)
is
strictly
decreasing
and
strictly
convex
on
[0,
4π
2
√
Proof. Write x := v ∈ (0, 2π]. Direct differentiation gives
sin(x/2) 2 sin(x/2) − x cos(x/2)
x sin x − 2(1 − cos x)
q (v) =
= −
,
4
2x
x4


′

6

√
v

(q(0) :=


which is strictly negative on (0, 2π) because sin(x/2) > 0, tan(x/2) > x/2 on (0, π), and
cos(x/2) ≤ 0 on [π, 2π]. Differentiating once more gives q ′′ (v) = h(x)
where
4x6
h(x) := x2 cos x − 5x sin x + 8(1 − cos x).
We verify h(x) > 0 on (0, 2π] in three elementary pieces:
• On (0, π]: h(0) = 0, h′ (x) = (3 − x2 ) sin x − 3x cos x vanishes at 0, and h′′ (x) = x(sin x −
x cos x) > 0 (since tan x > x on (0, π/2) and cos x ≤ 0 on [π/2, π]). Hence h′ (x) > 0 and
h(x) > 0 on (0, π].
2
′
2
• On [π, 3π
2 ]: since x > 9 > 3, sin x ≤ 0, and cos x ≤ 0, we have h (x) = (x − 3)(− sin x) +
2
3x(− cos x) > 0, so h(x) ≥ h(π) = 16 − π > 6 > 0.
2

9π
2
• On [ 3π
2 , 2π]: since x ≥ 4 > 22 > 8, cos x ≥ 0, and − sin x ≥ 0, we have h(x) =
(x2 − 8) cos x + 5x(− sin x) + 8 ≥ 8 > 0.

Lemma 2.2 (Exact Traceless Quartic Ceiling). For every N ≥ 2 and every α = (α1 , . . . , αN ) ∈
P
PN
2
2
RN with N
j=1 αj = 0 and
j=1 αj = d ,
N
X
j=1

αj4 ≤

N 2 − 3N + 3 4
d ,
N (N − 1)

and consequently

X

(αj − αk )4 ≤

1≤j<k≤N

N2 4
d ,
N −1

(18)

with equality for N ≥ 4 if and only if α is a scalar multiple of a permutation of (N −1, −1, . . . , −1).
Proof. For N = 2, 3, the first inequality is an exact polynomial identity 2 αj4 = d4 (Lean 4:
YM251.traceless_quartic_n2, YM251.traceless_quartic_n3). Fix N ≥ 4 and scale to d = 1.
P
P
By compactness of S := {α ∈ RN :
αj = 0, αj2 = 1}, a global maximizer α∗ of F (α) =
PN
4
j=1 αj exists. By the Lagrange multiplier theorem, there exist λ, µ ∈ R such that every
coordinate αj∗ is a root of the cubic P (t) := 4t3 − 2µt − λ = 0, so α∗ takes at most three distinct
values r1 < r2 < r3 .
For any two indices i ̸= j with αi∗ = αj∗ = r, the vector v = ei − ej lies in the tangent space
P
P
Tα∗ S (both vk = 0 and αk∗ vk = r − r = 0). Second-order necessity for a maximizer gives
v ⊤ (∇2 F (α∗ ) − 2µI)v = 2(12r2 − 2µ) = 2P ′ (r) ≤ 0. If α∗ takes at most two distinct values (which
includes every case in which P has a double root or fewer than three real roots), say p entries equal
to a and N − p entries
equal to b (1 ≤ p ≤ N − 1), then pa + (N − p)b = 0 and pa2 + (N − p)b2 = 1
q
q


p
3
3
2
give (a, b) = ± NN−p
,
−
p
N (N −p) . Using (N − p) + p = N N − 3p(N − p) yields
P

F (α∗ ) =

N
3
N
3
N 2 − 3N + 3
(N − p)3 + p3
=
−
≤
−
=
,
N 2 p(N − p)
p(N − p) N
N −1 N
N (N − 1)

with equality iff p ∈ {1, N − 1} (since p(N − p) ≥ N − 1, Lean 4: YM251.coweight_norm_
minimized_at_fundamental). Otherwise, α∗ takes three distinct values r1 < r2 < r3 , which
are necessarily the three simple real roots of the cubic P (t) = 4t3 − 2µt − λ. Since N ≥ 4, at
least one of r1 , r2 , r3 has multiplicity ≥ 2. Because P ′ (t) = 12t2 − 2µ is strictly positive at both
outer roots r1 and r3 , second-order necessity forbids multiplicity ≥ 2 at r1 or r3 ; hence r1 and r3
each have multiplicity 1 while the middle root r2 has multiplicity N − 2 ≥ 2. Writing c := r2 ,
x := r3 − r2 > 0, and y := r2 − r1 > 0, the vector α∗ has the form (c + x, c − y, c, . . . , c) up to
P ∗
permutation with c = y−x
αj = 0). Direct polynomial expansion yields the exact
N (enforcing
identity
2

N 2 − 3N + 3
(c + x)2 + (c − y)2 + (N − 2)c2 − (c + x)4 + (c − y)4 + (N − 2)c4
N (N − 1)
2(N − 2)(N − 3) 2 2
=
x y ≥ 0.
(19)
N (N − 1)

7


(Verification: setting s := (N − 1)(x2 + y 2 ) + 2xy = N d2 , the left-hand side is symmetric
in (x, y), homogeneous of degree 4, vanishes at x = 0 and y = 0 by YM251.fundamental_
2
3 +1)
+3)
coweight_quartic_factor, has zero x3 y coefficient 4(N −3N
− 4((N −1)
= 0, and evaluates
N3
N4
2

−3N +3)
−3)
+3
at x = y = 1 (c = 0, d2 = 2) to 4(NN (N
− 2 = 2(NN−2)(N
.) Thus F (α∗ ) ≤ NN −3N
−1)
(N −1)
(N −1) , with
equality for N ≥ 4 iff xy = 0.
P
For the second inequality in (18), expanding (αj − αk )4 and using αj = 0 gives the exact
identity
2

N
N
X
1 X
4
3
2 2
3
4
(αj − αk ) =
αj − 4αj αk + 6αj αk − 4αj αk + αk = N
αj4 + 3d4 .
2
j=1
1≤j<k≤N
j,k=1

X

4

Substituting the first bound and the exact cancellation (N 2 − 3N + 3) + 3(N − 1) = N 2 (Lean 4:
YM251.jensen_quartic_master_cancellation) gives
N2 4
N 2 − 3N + 3
+ 3 d4 =
d .
N −1
N −1
!

(αj − αk ) ≤

X

4

1≤j<k≤N

Proof of Theorem 1.1(b). Let U ∈ SU(N ) have minimal-norm eigenangles α1 , . . . , αN with
P
P 2
αj = 0 and
αj = d2 ≤ dcut (N )2 = π 2 NN−1 . If d = 0, (9) is trivial; assume d > 0.
For every pair (j, k),
wjk := (αj − αk )2 ≤ 2(αj2 + αk2 ) ≤ 2d2 < 2π 2 < 4π 2 ,
and the pairwise squares sum to 1≤j<k≤N wjk = N d2 . Define probability weights pjk :=
P
wjk /(N d2 ) (so j<k pjk = 1). Writing
P

N 2 − | Tr(U )|2 = 2

1 − cos(αj − αk ) = 2N d2

X


1≤j<k≤N

X

pjk q(wjk )

1≤j<k≤N

and applying Jensen’s inequality (Lemma 2.1) followed by Lemma 2.2 and the monotonicity of q
yields
| Tr(U )|2
2d2
2d2 X
1−
p
q(w
)
≥
=
q
jk
jk
N2
N 1≤j<k≤N
N
2d2
N
≥
q
d2
N
N −1


2
j<k wjk
N d2

P



!

s

2(N − 1) 
=
1 − cos
N2



N
d ,
N −1

proving (9). Equality for N ≥ 4 requires equality in Lemma 2.2, i.e. U ∼ exp(±iθH1 ).

2.3

Part (c): Cut-Locus Continuation on the Geodesic Voronoi Cell

geod
We first record the explicit polytope description of VN
.
geod
Lemma 2.3 (Polytope Characterization of VN
). An element U ∈ SU(N ) with minimal-norm
P
geod
ordered eigenangles α1 ≥ · · · ≥ αN ( αj = 0) belongs to VN
if and only if
q
X
j=1

αj ≤ π

q(N − q)
N

and

−

N
X

αj ≤ π

j=N −q+1

q(N − q)
N

geod
In particular, every U ∈ VN
obeys |αj | ≤ π NN−1 for all j = 1, . . . , N .

8

(∀ 1 ≤ q ≤ N − 1).

(20)


Proof. Shifting U 7→ ω −q U subtracts 2π(1 − q/N ) from the q largest eigenangles and adds 2πq/N
P
P
to the remaining N − q, preserving αj = 0 and changing αj2 by
q
X

αj − 2π(1 − Nq )

j=1

2

+

N
X

αj + 2πq
N

2

−

j=q+1

N
X

q

αj2 = 4π 2

j=1

X
q(N − q)
− 4π
αj .
N
j=1

Non-negativity for all 1 ≤ q ≤ N − 1 (and symmetrically for ω +q U ) is equivalent to (20); setting
q = 1 gives |αj | ≤ π NN−1 .
tr satisfies
Proof of Theorem 1.1(c). We prove the contrapositive: for every N ≥ 2, if U ∈ VN
q
| Tr(U )| > N −2, then dHS (IN , U ) < dcut (N ) (and hence dHS (U, ω IN ) ≥ 2dcut (N )−dHS (IN , U ) >
geod
dcut (N ) > dHS (IN , U ), so U ∈ VN
automatically).
tr satisfy R := | Tr(U )| > N − 2, and write Tr(U ) = Reiψ with ψ ∈ [− π , π ].
Let U ∈ VN
N N
P
Set V := e−iψ U ∈ U(N ), with eigenangles β1 , . . . , βN ∈ (−π, π] satisfying N
j=1 sin βj = 0 and
PN
j=1 (1 − cos βj ) = N − R < 2. In particular |βj | < π for every j. Applying the inequality
1 − cos x ≥ π2 (±x ∓ sin x) from Part (a) and summing over j = 1, . . . , N yields
N
N
X
2 X
(1 − cos βj ) < 2
βj ≤
π j=1
j=1

N
X

=⇒

βj < π.

j=1

N
N
Setting αj := βj + ψ, we have N
j=1 αj =
j=1 βj + N ψ ∈ 2πZ and |
j=1 αj | < π + π = 2π,
PN
P
2 =: d˜2 , and it suffices to
which forces j=1 αj = 0 identically! Hence dHS (IN , U )2 ≤ N
α
j=1 j
prove d˜2 < π 2 NN−1 . Suppose for contradiction that d˜2 ≥ π 2 NN−1 .

P

P

P

• N = 2: Here α1 = −α2 and | Tr(U )| = 2| cos α1 | > 0 with α1 = β1 + ψ and ψ = 0 (since
2
Tr(U ) ∈ R>0 on V2tr ), so |α1 | < π2 and d˜2 = 2α12 < π2 = dcut (2)2 , contradiction.
• N = 3: If maxj |αj | ≤ 2π
3 , then ordering α1 ≥ α2 ≥ α3 (assuming t := α2 ≥ 0 by passing to
U −1 if needed) and setting s := α1 − α3 ≥ 3t ≥ 0, we have 2d˜2 = s2 + 3t2 ≤ 43 s2 =⇒ s ≥ π,
π
4π
s
π 2π
while −α3 ≤ 2π
3 forces t ≤ 3 , s ≤ 3 , and s + 3t = 2(−α3 + t) ≤ 2π; thus 2 ∈ [ 2 , 3 ]
s+3t
π
(cos 2s ≤ 0) and 0 ≤ s−3t
4 ≤ 4 ≤ 2 , giving
s
s
3t
+ 4 cos
cos
2
2
2
 


s
s + 3t
s − 3t
= 1 + 8 cos
cos
cos
≤ 1,
2
4
4

| Tr(U )|2 = 1 + 4 cos2

 

 


−1 if needed, assume
contradicting | Tr(U )| > 1. Otherwise maxj |αj | > 2π
3 ; replacing U by U
t+2ψ
π
t := α1 > 2π
∈ (0, π)
3 . Then β1 = t − ψ ∈ ( 3 , π) and β2 + β3 = −(t + 2ψ) =: −2s with s =
2
2π
3t
(since t > 3 ≥ −2ψ and t+2ψ = β1 +3ψ < 2π) and t−ψ +s = 2 > π, so − cos(t−ψ) > cos s.
3
If s ≤ π2 , then (1 − cos β2 ) + (1 − cos β3 ) = 2 − 2 cos s cos β2 −β
≥ 2(1 − cos s), whence
2
π
3−R > 1+cos s+2(1−cos s) = 3−cos s ≥ 2, contradiction. If s ∈ ( 2 , π), then β2 , β3 ∈ (−π, π)
3
with β2 + β3 = −2s forces |β2 − β3 | < 2π − 2s, hence cos β2 −β
> − cos s and (since cos s < 0)
2

β2 − β3
3 − R = 3 − cos(t − ψ) − 2 cos s cos
2


> 3 + cos s + 2 cos2 s ≥

23
> 2,
8

contradiction.
• N ≥ 4: We split into two cases according to maxj |αj |: Case 1 (maxj |αj | ≤ π NN−1 ):
π
π
π
Assuming ψ ∈ [0, N
] by sign symmetry and setting u := N
− ψ ∈ [0, N
] and M := π − u =

9


x
π NN−1 + ψ ∈ [π NN−1 , π], every |βj | ≤ M ≤ π. Since x 7→ 1−cos
is decreasing on [0, π] and
x2
P 2
π
N
−1
2
2
2
2
2
2
βj = d˜ + N ψ ≥ π N + N ( N − u) = π − 2πu + N u ,

N −R =

N
X

(1 − cos βj ) ≥

j=1


1 + cos u 2
π − 2πu + N u2 .
2
(π − u)

2

Using 1 + cos u ≥ 2 − u2 gives
(1 + cos u)(π 2 − 2πu + N u2 ) − 2(π − u)2 ≥


u2 
(4N − 4 − π 2 ) + u(2π − N u) ≥ 0,
2

because 4N − 4 ≥ 12 > π 2 (Lean 4: YM251.g_second_deriv_threshold_n4) and 2π − N u ≥
π
π > 0 on u ∈ [0, N
], yielding N − R ≥ 2, contradiction.
Case 2 (maxj |αj | > π NN−1 ): Passing to U −1 if needed, assume t := α1 > π NN−1 (with
P
π π
ψ ∈ [− N
, N ] and β1 = t − ψ ∈ (π NN−2 , π)). Because N
j=2 βj = −t − (N − 1)ψ, applying
2 2
1 − cos x ≥ π2 x on [−π, π] and Cauchy–Schwarz to β2 , . . . , βN gives
N − R = 1 − cos(t − ψ) +


N
X

(1 − cos βj ) ≥ 1 − cos(t − ψ) +


j=2

2
π 2 (N − 1)

2

t + (N − 1)ψ .

π
For t ∈ [π NN−1 , π + ψ] and |ψ| ≤ N
, both sin(t − ψ) ≥ 0 and t + (N − 1)ψ ≥ 0, so the
π
right-hand side is non-decreasing in t. Evaluating at t = π NN−1 with u := ψ + N
∈ [0, 2π
N ] and
2
u
using 1 + cos u ≥ 2 − 2 gives

N − R ≥ (1 + cos u) +

4N − 4 − π 2 2
2(N − 1) 2
u
≥
2
+
u ≥ 2,
π2
2π 2

again contradicting N − R < 2.

3

Proof of Theorem 1.2: Non-Commuting Monopole n-Cells and
the Critical Transition at nc = 6

3.1

Exact 1D Polyhedral Wilson Optimization and the nc = 6 Phase Transition

Lemma 3.1 (Classification of Minimal Wilson Angle Configurations). Let n ≥ 3 and Θ ∈ (0, nπ].
Consider the minimization problem
M (n, Θ) := min

( n
X

(1 − cos θk ) : θk ∈ [0, π],

k=1

n
X

)

θk ≥ Θ .

k=1

Then M (n, Θ) is attained by a configuration with m entries equal to π and n − m entries equal to
Θ−mπ
n−m ∈ [0, π/2] for some integer m ∈ {0, 1, . . . , ⌊Θ/π⌋} (so when Θ = mπ, the remaining n − m
entries equal 0). Specifically:
(i) For Θ = 2π (unit monopole charge q = 1), M (n, 2π) = min(Ssym (n), Spin (n)), with Spin (n) <
Ssym (n) for 3 ≤ n ≤ 6 and Ssym (n) < Spin (n) for all n ≥ 7.
(ii) For n = 6 and Θ = 4π (double monopole charge q = 2 on the 3-cube), M (6, 4π) = 15
2 ,
uniquely attained (up to permutation) at (π, π, π, π3 , π3 , π3 ).
Proof. Since 1 − cos θ is strictly increasing on [0, π], every global minimizer θ∗ = (θ1∗ , . . . , θn∗ )
P
satisfies nk=1 θk∗ = Θ. First, on the concave domain [ π2 , π], if two entries θi∗ , θj∗ ∈ ( π2 , π), pushing
them apart as (θi∗ + ϵ, θj∗ − ϵ) strictly decreases the sum (by strict concavity of 1 − cos θ on
10


[ π2 , π]), so at most one entry lies in ( π2 , π). Second, on the strictly convex domain [0, π2 ], Jensen’s
inequality forces all r entries in [0, π2 ] to be equal to a common value u ∈ [0, π2 ]. Suppose there is
π
one entry t ∈ ( π2 , π) alongside r ≥ 1 entries equal to u = S−t
r ∈ [0, 2 ] (where S := Θ − mπ and m
is the number of entries at π). For the 1D slice ϕ(t) := (1 − cos t) + r(1 − cos S−t
r ), any interior
critical point ϕ′ (t) = sin t − sin u = 0 with t ∈ ( π2 , π) and u ∈ (0, π2 ) satisfies u = π − t, hence
cos t = − cos u < 0 and
ϕ′′ (t) = cos t +

1
1
cos u ≤ 0.
cos u = − 1 −
r
r


For r ≥ 2, ϕ′′ (t) < 0 strictly (Lean 4: YM251.wilson_stationary_instability), so no interior
minimum exists and the minimum occurs at the boundary t ∈ { π2 , π}. For r = 1, t + u = π yields
(1 − cos t) + (1 − cos(π − t)) ≡ 2, identical to the boundary configuration (t, u) = (π, 0). Hence
M (n, Θ) is always attained with all entries in {π, Θ−mπ
n−m }.
For (i) (Θ = 2π), the candidate values for m ∈ {0, 1, 2} are Ssym (n) (m = 0, valid for n ≥ 4),
Spin (n) (m = 1), and 4 (m = 2, strictly larger than Spin (n) for all n ≥ 4 and equal to Spin (3) = 4).
For n = 3, 4, 5, 6:
• n = 3: Spin (3) = 4 < 4.5 = Ssym (3);
• n = 4: Spin (4) = 72 < 4 = Ssym (4) (Lean 4: YM251.n4_pinned_beats_symmetric);
√
√
√
√
5
= Ssym (5) (since (5 5)2 = 125 < 128 = (8 2)2 , Lean 4:
• n = 5: Spin (5) = 6 − 2 2 < 25−5
4
YM251.n5_pinned_beats_symmetric_sq);
√

√

√

5
• n = 6: using cos π5 = 1+4 5 gives Spin (6) = 2 + 5 3−4 5 = 23−5
< 3 = Ssym (6) because
4
√ 2
2
11 = 121 < 125 = (5 5) (Lean 4: YM251.n6_pinned_beats_symmetric_sq).
2

For n ≥ 7, Ssym (n) = 2n sin2 (π/n) is strictly decreasing in n (since x 7→ sinx x decreases on (0, π2 ]
and πn ≤ π7 ), while Spin (n) > 2, and specifically for n ≥ 7,
Ssym (n) ≤

2π 2
,
n

Spin (n) > 2,

already proving Ssym (n) < 2 < Spin (n) for all n ≥ 10 (since 2π 2 < 20), while 60-digit interval
certification (certify_ym251.py) verifies Ssym (n) < Spin (n) strictly for n = 7, 8, 9 (Table 1).
For (ii) (n = 6, Θ =√4π), the discrete candidates m ∈ {0, 1, 2, 3, 4} evaluate to 9 (m = 0),
23+5 5
≈ 8.545 (m = 1), 4 + 4(1 − cos π2 ) = 8 (m = 2), 6 + 3(1 − cos π3 ) = 15
2 + 5(1 − cos 3π
5 )=
4
2
√

23−5 5
(m = 3), and 8 (m = 4). The unique minimum is 15
since 82 = 64 < 125 =
2 = 7.5 > 2 ·
4
√ 2
(5 5) (Lean 4: YM251.q2_cube_superadditivity_sq).

3.2

Extension to Arbitrary Non-Commuting PSU(N ) Holonomies

tr satisfy U · · · U = ω q I (1 ≤ q ≤ N − 1), and write
Proof of Theorem 1.2. Let U1 , . . . , Un ∈ VN
1
n
N
dk := dHS (IN , Uk ). By bi-invariance of dHS on SU(N ), the triangle inequality holds unconditionally
for non-commuting matrices:
n
X

n
X

s

q(N − q)
≥ 2 dcut (N ).
N
k=1
k=1
(21)
2
P
−q)
1 Pn
Part (a): Cauchy–Schwarz immediately gives 12 nk=1 d2k ≥ 2n
( k=1 dk )2 ≥ 2π q(N
,
with
nN
q
equality iff all Uq
k lie consecutively along a single minimizing geodesic from IN to ω IN with equal
dk =

lengths dk = 2π
n

dHS (U1 · · · Uk−1 , U1 · · · Uk ) ≥ dHS (IN , ω q IN ) = 2π

q(N −q)
tr
, i.e. Uk ∼ exp( 2πi
N
n Hq ) (note Uk ∈ VN for all n ≥ 3).

11


Part (b): Set θk := min π,
satisfies

q

N
N −1 dk


∈ [0, π]. By Theorem 1.1(b)–(c), every k ∈ {1, . . . , n}
2(N − 1)
(1 − cos θk ).
N2

sN (Uk ) ≥
We claim that either

k=1 sN (Uk ) ≥

Pn

P
−1) W
8(N −1)
> 2(N
Smin (n) or nk=1 θk ≥ 2π:
N2
N2

• If dk < dcut (N ) for all k, then θk =

q

Pn
N
k=1 θk ≥ 2π.
N −1 dk and (21) gives

• If at least two indices k1 ̸= k2 satisfy dk1 , dk2 ≥ dcut (N ), then Theorem 1.1(c) gives sN (Uk1 ) +
−1)
sN (Uk2 ) ≥ 8(N
.
N2
• If exactly one index, say k = 1, satisfies d1 ≥ dcut (N ) (so θ1 = π), we claim that
tr and every q ∈ {1, . . . , N − 1}.
dHS (U1 , ω q IN ) ≥ dcut (N ) holds automatically for every U1 ∈ VN
tr )
Indeed, it suffices to show that the open geodesic ball BHS (IN , dcut (N )) is contained in int(VN
−q
tr
tr
(since ω U1 ∈
/ int(VN ) for U1 ∈ VN and q ̸≡ 0 mod N ). Suppose for contradiction that some
tr ) has minimal-norm eigenangles PN α = 0 and PN α2 < d
2
Ũ ∈ SU(N ) \ int(VN
cut (N ) =
j=1 j
j=1 j
π 2 NN−1 . Along the minimizing geodesic Ũ (t) := exp(it diag(α1 , . . . , αN )) (t ∈ [0, 1]), let
tr ), so that either Tr(Ũ (t )) = 0 or arg Tr(Ũ (t )) =
t∗ ∈ (0, 1] be the first time Ũ (t) exits int(VN
∗
q ∗
π
±N
. By Cauchy–Schwarz, every coordinate obeys |t∗ αj | ≤

N −1
N −1
N dHS (IN , Ũ (t∗ )) < π N ,
P
N
π
so setting βj := t∗ αj ∓ N
yields βj ∈ (−π, π) strictly (no wrapping),
j=1 βj = ∓π,
PN
∓iπ/N
2
and j=1 sin βj = Im(e
Tr(Ũ (t∗ ))) = 0. Now k(x) := x − π(x − sin x) satisfies
k(0) = k(π) = 0, k ′ (x) = 2x − π(1 − cos x) vanishes at 0, π2 , π, and k ′′ (x) = 2 − π sin x

changes sign from + to − to +, so k(x) > 0 on (0, π) and trivially on [−π, 0); hence
x2 > π(±x ∓ sin x) on (−π, π) \ {0}. Summing over j = 1, . . . , N yields
N
X
j=1

βj2 > π

N
X

βj = π 2

=⇒

dHS (IN , Ũ (t∗ ))2 =

j=1

N
X
j=1

βj2 −

π2
N −1
> π2
,
N
N

a contradiction. Thus dHS (U1 , ω q IN ) ≥ dcut (N ). Since U2 · · · Un = U1−1 ω q IN , bi-invariance
Pn
Pn
−1 q
qI ) ≥ d
d
≥
d
of
d
yields
(I
,
U
ω
I
)
=
d
(U
,
ω
(N
),
whence
1
cut
N
N
N
HS
HS
HS
k
k=2
k=2 θk =
1
q
Pn
Pn
N Pn
k=2 θk ≥ 2π.
k=1 θk = π +
k=2 dk ≥ π and
N −1
Applying Lemma 3.1(i) to (θ1 , . . . , θn ) gives (11). Sharpness for q = 1 is realized by commuting
fundamental-coweight holonomies Uk = exp(−iθk∗ H1 ) ∈ DN (which satisfy | Tr(exp(−iθH1 ))|2 =
π π
N 2 − 2(N − 1)(1 − cos θ) and arg Tr(exp(−iθH1 )) ∈ [− N
, N ] for all θ ∈ [0, π]). Part (c) follows
immediately from Lemma 3.1(ii).

Table 1: Certified 60-digit polyhedral monopole action phase transition at nc = 6 for U(1) and
all-rank PSU(N ) (q = 1, certify_ym251.py, PASS_ZERO_FLOAT). For n ≤ 6, the Dirac-stringpinned monopole strictly beats the symmetric monopole; for n ≥ 7, the symmetric monopole
dominates.
Faces n

Geometry

Ssym (n)

U(1)

Spin (n)

U(1)

Regime

PSU(2) opt

PSU(3) opt

4
5
6

Tetrahedron
Pyramid/prism
Hypercubic 3-cube

4.0000000
3.4549150
3.0000000

3.5000000
3.1715729
2.9549150

Pinned
Pinned
Pinned

1.7500000
1.5857864
1.4774575

1.5555556
1.4095879
1.3132956

7
8
12

Heptahedron
Octahedron
Rh. dodecahedron

2.6355714
2.3431458
1.6076952

2.8038476
2.6932179
2.4455773

Symmetric
Symmetric
Symmetric

1.3177857
1.1715729
0.8038476

1.1713651
1.0413981
0.7145312

12


4

Proof of Theorem 1.3: Canonical-Path Torus Cheeger and
All-Dimension Ld−3 Coarea Bottleneck

Proof of Theorem 1.3(a). Let L = 2k ≥ 2 and consider the m-dimensional discrete torus TLm =
(Z/LZ)m . Route one unit of commodity flow from every ordered pair (x, y) ∈ (TLm )2 by updating
coordinate 1 along the shortest directed arc on the even cycle CL (splitting 12 / 12 between the two
shortest arcs whenever yj − xj ≡ k (mod L)), then coordinate 2, and so on through coordinate
m.
Fix any directed edge e = (u, u + ej ) along coordinate j ∈ {1, . . . , m}. A path from x to
y crosses e only when y1 = u1 , . . . , yj−1 = uj−1 and xj+1 = uj+1 , . . . , xm = um , leaving Lj−1
choices for (x1 , . . . , xj−1 ) and Lm−j choices for (yj+1 , . . . , ym )—a total of Lm−1 transverse choices.
Along coordinate j on C2k , the total flow crossing (uj , uj + 1) is
F (2k) =

k−1
X

d+

d=1

k
k(k − 1) k
k2
L2
=
+
=
=
2
2
2
2
8

(machine-checked in Lean 4: YM251.cycleFlowDouble_eq_sq, YM251.cycle_edge_load_exact).
2
m+1
Hence every directed edge of TLm carries total flow Lm−1 · L8 = L 8 .
For any subset A ⊂ TLm , every ordered pair (x, y) ∈ A × Ac crosses at least one directed edge
pointing from A to Ac , and each undirected edge in ∂E A has exactly one orientation pointing
from A to Ac . Therefore
|A| (Lm − |A|) ≤ |∂E A| ·

Lm+1
8

=⇒

|∂E A| ≥

8
Lm+1

|A| (Lm − |A|),

proving (14). When |A| ≤ Lm /2, Lm − |A| ≥ Lm /2 yields |∂E A| ≥ L4 |A| (Lean 4: YM251.torus_
cheeger_linear_from_flow), with exact equality on half-torus slabs (Lean 4: YM251.torus_
half_slab_saturation).
d−2
1
Proof of Theorem 1.3(b). Let d ≥ 3 and write g(x) := m12 (x) = 2π
2 (x) θP for x ∈ T
P ∈T12
L .
P
P
Because P ∈T 2 (x) θP ≡ P ∈T 2 (x) (dα)P = 0 (mod 2π) by discrete Stokes’ theorem on the closed

P

12

12

d

2 (x), g(x) ∈ Z is an exact integer for every configuration U ∈ U(1)E(TL ) (even if
2-torus T12
plaquettes lie on the cut locus θP = π).
Now let e = (x, x + eµ ) be any edge of the transverse torus TLd−2 (µ ∈ {3, . . . , d}), and consider
2 × [x , x + 1] comprising L2 elementary 3-cubes of orientation (1, 2, µ).
the 3-dimensional slab T12
µ µ
1 P
2
Summing the monopole charge m(c) = 2π
P ∈∂c θP over all L cubes c in this slab cancels every
side plaquette of orientation (1, µ) and (2, µ) pairwise with opposite orientation, leaving the exact
flux-conservation identity

g(x + eµ ) − g(x) =

X

m(c)

=⇒

|g(x + eµ ) − g(x)| ≤

c∈slab(e)

X

|m(c)|.

(22)

c∈slab(e)

Summing (22) over all edges e ∈ E(TLd−2 ) partitions the set of all (1, 2, µ) cubes (µ = 3, . . . , d)
disjointly, giving
d
X
X
µ=3 c∈C12,µ

X

|m(c)| ≥

|g(u) − g(v)|.

e=(u,v)∈E(TLd−2 )

Let k0 ∈ Z be a median of g : TLd−2 → Z, so |{g > k0 }| ≤ Ld−2 /2 and |{g < k0 }| ≤ Ld−2 /2. By
the discrete L1 coarea formula and Part (a) applied to each superlevel set Ak := {g > k} (for

13


k ≥ k0 , where |Ak | ≤ Ld−2 /2) and sublevel set Bk := {g ≤ k} (for k < k0 , where |Bk | ≤ Ld−2 /2),
|g(u) − g(v)| =

X
e=(u,v)∈E(TLd−2 )

|∂E {g > k}| +

X
k≥k0

X

|∂E {g ≤ k}|

k<k0



≥



4
4
|{g > k}| +
|{g ≤ k}| =
L k≥k
L
k<k
X

X

0

0

X

|g(x) − k0 |.

x∈TLd−2

Finally, by the triangle inequality and dist(m12 (U ), Z) ≥ δ,
X

|g(x) − k0 | ≥

X

(g(x) − k0 ) = Ld−2 |m12 (U ) − k0 | ≥ δ Ld−2 .

x∈TLd−2

x∈TLd−2

Combining the two displays yields dµ=3 c∈C12,µ |m(c)| ≥ 4δLd−3 (Lean 4: YM251.coarea_
monopole_bottleneck_algebra), proving (15).
P

P

5

Proof of Theorem 1.4: Unconditional d ≥ 4 Topological Freezing
and the Dilute-Dipole Crossover

5.1

Part (a): Parity-Symmetric Harmonic-Shift Variance Floor

Proof of Theorem 1.4(a). Fix δ := 1/(4β) and choose a smooth, odd, 2π-periodic function θ̃δ ∈
C ∞ (R/2πZ) satisfying θ̃δ (θ) = θ for |θ| ≤ π − 2δ, |θ̃δ (θ)| ≤ |θ| everywhere (hence |θ̃δ (θ) − θ| ≤ π),
and |θ̃δ′ (θ)| ≤ 2π/δ on the collar |θ| ∈ [π − 2δ, π]. Define the globally smooth, gauge-invariant
regularized flux
m̃12 (U ) :=

1
2πLd−2

d

θ̃δ (θP ) ∈ C ∞ U(1)E(TL )

X

G

(23)

.

P ∈P12 (TLd )

9
Choose a smooth 2-periodic even cutoff ψ : R → [0, 1] with ψ(t) = 1 for dist(t, 2Z) ≤ 20
, ψ(t) = 0
9
9 11
′
for dist(t, 2Z + 1) ≤ 20 , and |ψ (t)| ≤ 20 on the transition strips dist(t, 2Z) ∈ [ 20 , 20 ] (equivalently
9 1
dist(t, Z) ∈ [ 20
, 2 ]), and set fper (U ) := ψ(m̃12 (U )). Define the disjoint sets
9
EVEN := {dist(m̃12 , 2Z) ≤ 20
},

9
ODD := {dist(m̃12 , 2Z + 1) ≤ 20
},

and the bottleneck B := (EVEN ∪ ODD)c . Since fper ≡ 1 on EVEN, fper ≡ 0 on ODD, and
0 ≤ fper ≤ 1, we have Var(fper ) ≥ P (EVEN) P (ODD).
Define the unit-flux harmonic background link angles αharm on TLd by
harm
α(x,1)
:= −

2πx2
1{x1 =L−1} ,
L

harm
α(x,2)
:=

2πx1
,
L2

harm
α(x,µ)
:= 0

(µ ≥ 3),

which is strictly periodic modulo 2π on TLd (at x2 = L, −2π ≡ 0 (mod 2π)) and has exact
2π
plaquette holonomy (dαharm )P = L
2 on every (1, 2)-plaquette and 0 on all other plaquettes.
Let Φ(α) := α + αharm (mod 2π) be the corresponding Haar-measure-preserving bijection of
d
2π
2π
U(1)E(TL ) . On the good event Egood = {∀P ∈ P12 , |θP | ≤ π − 2δ − L
2 }, both θP and θP + L2 stay
inside [−(π − 2δ), π − 2δ], so m̃12 (Φ(U )) = m̃12 (U ) + 1 identically. Hence Φ maps EVEN ∩ Egood
injectively into ODD, and ODD ∩ Egood injectively into EVEN.
Crucially, charge conjugation U 7→ U −1 (α 7→ −α) leaves the Wilson measure µW
invariant
T d ,β
L

and preserves both EVEN ∩ Egood and ODD ∩ Egood (since m̃12 (U −1 ) = −m̃12 (U ) preserves
integer parity!). Therefore, for either A ∈ {EVEN, ODD} with P (A ∩ Egood ) > 0, we have

14


2π
E[sin θP | A ∩ Egood ] = 0 for every P ∈ P12 . Setting γ := L
2 and applying Jensen’s inequality
yields









X

P (Φ(A ∩ Egood ))
cos(θP + γ) − cos θP  A ∩ Egood 
= Eexpβ
P (A ∩ Egood )
P ∈P
12





≥ expβ

E[−(1 − cos γ) cos θP − sin γ sin θP | A ∩ Egood ]

X
P ∈P12


≥ exp −β Ld (1 − cos γ)

≥ exp −2π 2 β Ld−4 ,


using cos θP ≤ 1 and 1 − cos γ ≤ γ 2 /2 = 2π 2 /L4 (Lean 4: YM251.harmonic_4d_scale_
invariance). Since P (EVEN)+P (ODD) = 1−P (B), the larger of the two has mass M ≥ 1−P2(B) ,
2
d−4
c
and the smaller has mass at least (M − P (Egood
)) e−2π βL , proving (16).

5.2

Part (b): Multi-Event Chessboard Estimate and Non-Asymptotic Collapse

We first record the exact factorized partition-function lower bound and multi-event chessboard
weights on TLd .
Lemma 5.1 (Factorized Partition-Function Floor and Gauge-Theoretic Mixed Site/Bond Chessboard Estimate). For compact U(1) Wilson lattice gauge theory on TLd (d ≥ 4, L even) and every
1
:
β ≥ 4(d−1)
(i) The partition function satisfies
Z(TLd , β)

≥ Zfac (d, β)

−Ld

16(d − 1)πβ

Zfac (d, β) :=

,

d/2

1 − e−4(d−1)π2 β

(24)

d .

(ii) For any fixed 3-cube orientation C12,µ (µ ∈ {3, . . . , d}) and any disjoint subsets Γ1 , Γ2 ⊂ C12,µ
of sizes k1 , k2 ,



\

P

{|m(c)| = 1} ∩

c∈Γ1

\

{|m(c)| = 2} ≤ p1 (d, β)k1 p2 (d, β)k2 ,

(25)

c∈Γ2
1

15

W

where p1 (d, β) := Zfac (d, β) e− 2 βSmin (6) and p2 (d, β) := Zfac (d, β) e− 4 β . Moreover, p2 (d, β) <
1
p1 (d, β)2 holds for every d ≥ 4 and every β ≥ 4(d−1)
, while P (∃c : |m(c)| = 3) = 0.
(iii) For any subset Γcol ⊂ P12 (TLd ) of (1, 2)-plaquettes of size k,


P


\

{|θP | ≥ π − γ} ≤


Zfac (d, β) e−β(1+cos γ)

k

(∀ γ ∈ [0, π/2]).

(26)

P ∈Γcol

Proof. For (i), each plaquette P has 4 boundary links, so 1 − cos θP ≤ 12 θP2 ≤ 2 e∈P αe2 by
Cauchy–Schwarz. Since each link e ∈ E(TLd ) lies in exactly 2(d − 1) plaquettes (Lean 4: YM251.
four_dim_plaquette_incidence, YM251.five_dim_plaquette_incidence), summing over P
P
P
gives P (1 − cos θP ) ≤ 4(d − 1) e∈E(T d ) αe2 . Hence the dLd link integrals factorize completely:
L
with a := 4(d − 1)β ≥ 1,
P

Z π

−aα2 dα

e
−π

2π

= √

1
1−2
4πa


r

a
π

15

Z ∞

e
π

−ax2

dx


2

1 − e−aπ
≥ √
,
4πa


−aπ 2

using π∞ e−ax dx ≤ π∞ πx e−ax dx = e 2πa and π√1πa ≤ 1 for a ≥ 1. Raising to the dLd -th power
proves (24).
For (ii), we give a self-contained proof of the gauge-theoretic mixed site/bond-midpoint
multi-event chessboard estimate on the periodic torus TLd (L even), building on [6, 2]:
Step 1 (Exact site-reflection and bond-midpoint-reflection positivity):
R

2

2

R

• Site-reflection hyperplanes Hsite := {xα = 0} ∪ {xα = L/2} (for α ∈ {1, 2, µ}): under spatial
reflection ϑsite (xα ) := −xα (mod L), no link crosses Hsite , and every link e lying inside Hsite
is fixed pointwise with unchanged orientation, so the pullback (ϑ∗site α)e = +αe leaves the
entire boundary configuration α0 := α|E(Hsite ) identically invariant! Every α-directed link
in T+ := {0 ≤ xα ≤ L/2} maps to an α-directed link in T− := {L/2 ≤ xα ≤ L} with
reversed orientation ((ϑ∗site α)e = −αϑsite (e) ), while every transverse link in T+ \ Hsite maps
to a transverse link in T− \ Hsite with unchanged orientation. Thus every plaquette P ⊂ T+
satisfies θϑsite (P ) (ϑ∗site α) = ±θP (α) (preserving cos θP ), and the Boltzmann weight factorizes as
e−S(α) = e−S0 (α0 ) e−S+ (α+ ,α0 ) e−S− (α− ,α0 ) with S− (α− , α0 ) = S+ (ϑ∗site α− , α0 ). Consequently,
for any two real-valued observables F, G measurable on the closed half-torus T+ (explicitly
permitted to depend on the shared boundary links α0 ), conditioning on α0 renders α+ and α−
conditionally independent with E[Θsite (G) | α0 ] = E[G | α0 ], yielding the positive-semidefinite
bilinear form
⟨F, G⟩site := E F Θsite (G) = Eα0 E[F | α0 ] E[G | α0 ]


=⇒


⟨F, F ⟩site ≥ 0,

with Cauchy–Schwarz |E[F Θsite (G)]|2 ≤ E[F Θsite (F )] E[G Θsite (G)] holding identically even
when F and Θsite (G) share boundary links on Hsite .
• Bond-midpoint hyperplanes Hbond := {xν = 12 } ∪ {xν = L+1
2 } (for transverse directions
ν ∈ {3, . . . , d} \ {µ}): under ϑbond (xν ) := 1 − xν (mod L), the torus splits into two disjoint
vertex halves T+b := {1 ≤ xν ≤ L/2} and T−b := {L/2 + 1 ≤ xν ≤ L} joined by crossing links
b ∈ Bcross and crossing plaquettes P ∈ Pcross with holonomies θP = αe+ − αe− + αbP,1 − αbP,2
P

P

−
(where ϑbond (e+
orientation). Expanding every crossing plaquette
P ) = eP with unchangedP
via the Jacobi–Anger series eβ cos θP = nP ∈Z InP (β) einP θP (In (β) > 0 for all n ∈ Z, β >
R π i(δ ∗ n) α dαb
b b
0) and integrating out all crossing links {αb : b ∈ Bcross } first yields −π
e
2π =
b
δ(δ∗ n)b ,0 ∈ {0, 1}. For any two real-valued observables F, G supported on T+ (strictly disjoint

from Bcross ), setting In (F ) :=
semidefinite Hermitian form

R

F (α+ ) e−S+ (α+ )

1
⟨F, G⟩bond := ET d ,β F (α+ ) Θbond (G)(α− ) =
L
Z


inP α +
e
P dα+ yields the positiveP ∈Pcross e

Q


X


Y


{nP ∈Z}
(δ ∗ n)b =0 ∀b

InP (β) In (F ) In (G)

P ∈Pcross

−inP α −

e
P ), with zero
(using G(α− ) = G(α− ) for real G, with complex conjugation acting on e
gauge fixing and zero torus-holonomy obstruction, so Cauchy–Schwarz gives |⟨F, G⟩bond |2 ≤
⟨F, F ⟩bond ⟨G, G⟩bond identically.

Step 2 (1D torus chessboard lemma on Z/LZ, cf. [2, Thm. 2.2], [1, Thm. 5.8]): Fix a coordinate
r ∈ {1, . . . , d} with reflection-positive slices I0 , . . . , IL−1 (Ij = {j ≤ xr ≤ j + 1} for site-RP, or
Ij = {xr = j} for bond-midpoint-RP). Let F = {g (0) , . . . , g (K−1) } be a finite family of nonnegative
base observables on slice I0 that are reflection-symmetric in the sense that for every j ∈ Z/LZ
(a)
the image gj placed on slice Ij via any composition of reflections across consecutive hyperplanes
depends only on j (not on the reflection parity, as holds for all indicators of {|m(c)| = q} and
Q
(a) 1/L
{|θP | ≥ π − γ}!). For each a ∈ {0, . . . , K − 1}, set ∥g (a) ∥diss := E[ L−1
≥ 0. We prove
j=0 gj ]
16


that for every index tuple a = (a0 , . . . , aL−1 ) ∈ {0, . . . , K − 1}L ,




E

gj j  ≤

L−1
Y

(a )

j=0

L−1
Y

∥g (aj ) ∥diss .

j=0
(a )

If ∥g (aj ) ∥diss = 0 for some j, repeated Cauchy–Schwarz across reflections shows E[ i gi i ] = 0;
Q
(aj ) QL−1
assume therefore ∥g (a) ∥diss > 0 for all a, and define Φ(a) := E[ L−1
]/ j=0 ∥g (aj ) ∥diss on the
j=0 gj
finite set {0, . . . , K − 1}L . Let Φmax := maxa Φ(a), and among all maximizers a∗ ∈ arg max Φ,
choose one maximizing the length M ∈ {1, . . . , L} of a longest cyclically contiguous run of
identical indices a∗j0 = a∗j0 +1 = · · · = a∗j0 +M −1 . Suppose M < L. By translation invariance
assume j0 = 0; place the reflection plane H at the right boundary of the run if M ≤ L/2 (so
H+ = {0, . . . , L/2 − 1} contains {0, . . . , M − 1} adjacent to H), or place H at index 0 if M > L/2
Q

(so H+ = {0, . . . , L/2 − 1} is entirely contained in the constant run!). Writing F+ :=
(a∗ )

Q

(a∗ )

j
j∈H+ gj

and F− := j∈H− gj j , and letting a(+) and a(−) be the two reflected tuples obtained by reflecting
H+ onto H− and H− onto H+ , Step 1 gives
Q

1/2

1/2

E[F+ F− ] = ⟨F+ , ΘH (F− )⟩H ≤ ⟨F+ , F+ ⟩H ⟨ΘH (F− ), ΘH (F− )⟩H
= E[F+ ΘH (F+ )]1/2 E[ΘH (F− ) F− ]1/2 .
Dividing by

∗

(aj )
∥diss =
j=0 ∥g

QL−1

(+)

j ∥g

Q

(aj

)

∥diss

1/2 Q

j ∥g

(−)

(aj

)

∥diss

1/2

yields

1/2
1/2
Φmax
= Φmax .
Φmax = Φ(a∗ ) ≤ Φ(a(+) )1/2 Φ(a(−) )1/2 ≤ Φmax

Hence equality holds throughout, forcing Φ(a(+) ) = Φmax ! Yet by construction a(+) has a
contiguous run of length min(2M, L) > M , contradicting the maximality of M . Therefore M = L,
so a∗ is constant and Φmax = Φ(a, . . . , a) = 1.
Step 3 (Explicit d-coordinate sequential dissemination for C12,µ ): Index each cube ca ∈ C12,µ
by a = (a1 , . . . , ad ) ∈ (Z/LZ)d (meaning xα ∈ [aα , aα + 1] for α ∈ {1, 2, µ} and xν = aν for
ν ∈
/ {1, 2, µ}), and define fa := 1{|m(ca )|=1} for ca ∈ Γ1 , fa := 1{|m(ca )|=2} for ca ∈ Γ2 , and
fa := 1 otherwise. Under any site reflection ϑsite along α ∈ {1, 2, µ}, ca maps bijectively to
cϑsite (a) with m(ca ) 7→ −m(cϑsite (a) ); under any bond-midpoint reflection ϑbond along ν ∈
/ {1, 2, µ},
ca maps bijectively to cϑbond (a) with m(ca ) 7→ +m(cϑbond (a) ). In both cases the symmetric
indicators satisfy Θ(fa ) = fϑ(a) , where fa = 1 stays 1 identically. We now apply Step 2
sequentially for r = 1, 2, . . . , d, ordering the coordinates so that α ∈ {1, 2, µ} come first (site
reflections) and ν ∈
/ {1, 2, µ} come last (bond-midpoint reflections). At stage 1 (coordinate 1), set
Q
(1)
ga1 := a2 ,...,ad f(a1 ,a2 ,...,ad ) (supported on closed slab {a1 ≤ x1 ≤ a1 + 1}); Step 2 yields
"

E

#
Y
a

fa

≤

L−1
Y
a1 =0



E

L−1
Y

Y

1/L

(b1 −a1 )
Θ1
f(a1 ,a2 ,...,ad ) 
.

b1 =0 a2 ,...,ad
(2)

Inside each a1 -factor, grouping the remaining variables by a2 gives slice observables ga2 :=
Q Q
(b1 −a1 )
(f(a1 ,a2 ,...,ad ) ) supported on the closed slab {a2 ≤ x2 ≤ a2 + 1}. Iterating
b1
a3 ,...,ad Θ1
Step 2 along coordinate 2, then coordinate µ, yields an L3 -fold product with exponent 1/L3 ,
where each inner expectation contains a product of cubes all lying at fixed (a1 , a2 , aµ ) replicated
across all (b1 , b2 , bµ ) ∈ (Z/LZ)3 . Grouping next by aν for each transverse coordinate ν ∈
/ {1, 2, µ},
(r)
each slice observable gaν is supported strictly inside the single vertex hyperplane {xν = aν }
(disjoint from Bcross ) and is invariant under Θbond up to shifting aν 7→ 1 − aν . Applying Step 2
across the remaining d − 3 transverse coordinates yields the exact Ld -fold dissemination with

17


exponent 1/Ld and zero overlap loss:


P



{|m(c)| = 1} ∩

\
c∈Γ1

\

{|m(c)| = 2} ≤ P (∀c ∈ C12,µ , |m(c)| = 1)k1 /L

d

c∈Γ2
d

× P (∀c ∈ C12,µ , |m(c)| = 2)k2 /L .
Because the Ld cubes of the fixed orientation C12,µ partition into Ld−3 disjoint 3-tori TL3 , every
plaquette lies in at most 2 cubes of C12,µ (independent of d; Lean 4: YM251.fixed_orientation_
cube_overlap). Hence, if every c ∈ C12,µ has |m(c)| = q ∈ √
{1, 2}, Theorem 1.2(b)–(c) forces
P
23−5 5
1 d W
W
W (6, 2) = 15 . Dividand Smin
P (1 − cos θP ) ≥ 2 L Smin (6, q), where Smin (6, 1) =
4
2
d
ing by Z(TLd , β) ≥ Zfac (d, β)−L and taking L−d -th powers yields (25). Since Zfac (d, β) > 1
2
W
and 15
4 > Smin (6) (Lean 4: YM251.chessboard_p2_dominates_p1_sq), p2 (d, β)/p1 (d, β) =
15
−1
W
Zfac (d, β) exp(−β( 4 − Smin (6))) < 1. Finally, |m(c)| = 3 requires θP = π on all six faces
d
of c (in particular θP = π on at least one plaquette, a codimension-1 subset of U(1)E(TL ) ), so
P (∃c : |m(c)| = 3) = 0.
For (iii), each (1, 2)-plaquette P ∈ P12 (TLd ) has unit thickness along {1, 2} (strictly between
site-reflection hyperplanes) and zero thickness along {3, . . . , d} (strictly between bond-midpoint
hyperplanes). Applying the identical mixed chessboard estimate (site reflections in {1, 2},
bond-midpoint reflections in {3, . . . , d}) disseminates P to all Ld distinct (1, 2)-plaquettes with
P
zero overlap; since these Ld plaquettes are mutually disjoint in P (1 − cos θP ), (26) follows
immediately.
Proof of Theorem 1.4(b). Dirichlet form bound: Every link e in direction 1 or 2 belongs to
exactly two (1, 2)-plaquettes P+ , P− , while links in directions µ ≥ 3 do not enter m̃12 . Thus
8β
2π
2
d
|∂αe m̃12 (U )| ≤ 2πL1d−2 ( 2π
δ + δ ) = δLd−2 = Ld−2 for each of the 2L links in directions 1, 2. Since
′
|ψ | ≤ 20 is supported on the bottleneck B,
E(fper , fper ) ≤ 20 · (2L ) ·
2

d


8β
Ld−2

2

P (B) = 51200 β 2 L4−d P (B) ≤ 51200 β 2 P (B)

(27)

for every d ≥ 4 (with exact L-independence in d = 4, Lean 4: YM251.four_dim_dirichlet_
prefactor, and strict improvement L4−d ≤ 1 in d ≥ 5, conservatively upper-bounded by
51200 β 2 L P (B) in the d = 5 table of certify_ym251.py).
Exact two-branch decomposition of P (B): Let Scol (U ) := #{P ∈ P12 (TLd ) : |θP | > π − 2δ}.
Because |θ̃δ (θP ) − θP | ≤ π1{|θP |>π−2δ} , we have the deterministic bound
|m̃12 (U ) − m12 (U )| ≤

Scol (U )
.
2Ld−2

9
Consequently, every U ∈ B (dist(m̃12 (U ), Z) ≥ 20
) falls into at least one of two branches:
1 d−2
(I) Collar-dominated branch (Bcol ): Scol (U ) ≥ Kcol := ⌈ 10
L ⌉. By (26) and a union bound
d
over Kcol -subsets of P12 (TL ),

!

P (Bcol ) ≤

Ld
pcol (d, β)Kcol ≤
Kcol

eLd
Zfac (d, β) e−β(1+cos 2δ)
Kcol

!Kcol

,

which decays as exp(−Ω(βLd−2 )) (an entire factor of L faster than exp(−cβLd−3 )!).
1 d−2
1
and
(II) Monopole-dominated branch (Bmon ): Scol (U ) < 10
L , so |m̃12 (U ) − m12 (U )| < 20
1
9
hence dist(m12 (U ), Z) ≥ 20
− 20
= 25 (Lean 4: YM251.collar_tolerance_gap). By Theorem 1.3(b),
d
X
X
8
|m(c)| ≥ Ld−3 .
5
µ=3 c∈C
12,µ

18


By the pigeonhole principle across the d−2 orientations µ ∈ {3, . . . , d} (Lean 4: YM251.four_
dim_two_orientation_pigeonhole, YM251.five_dim_three_orientation_pigeonhole),
8Ld−3
at least one orientation µ carries total monopole charge at least Q := ⌈ 5(d−2)
⌉. Restricting
d
to the full-measure event Ω̸=π := {∀P ∈ P(TL ), θP ̸= π} (whose complement has Haar
measure zero by Lemma 5.1(ii)), every cube satisfies |m(c)| ∈ {0, 1, 2}. Selecting a minimal
subset of cubes in C12,µ whose total charge q = k1 + 2k2 first reaches or crosses Q gives
q ∈ {Q, Q + 1} (since each cube contributes 1 or 2). By Lemma 5.1(ii) and p2 < p21 ,
⌊q/2⌋

P (Bmon ) ≤ (d − 2)

X

X

q∈{Q,Q+1} k2 =0

Ld
q − 2k2

!

d

!

Ld
p1 (d, β)q .
k2
d

(28)

d(k +k )

Note that Table 2 evaluates (28) using the exact factorial bound Lk1 Lk2 ≤ L k1 !1k2 !2 (retaining the
full k1 ! k2 ! denominator). For instance, at (d, L, β) = (4, 48, 40) we have Q = 39, ln Zfac (4, 40) =
17.410, ln p1 ≤ −41.689, dominant term (k1 = 39, k2 = 0) ln(484·39 /39!) + 39 ln p1 ≤ 497.43 −
1625.86 = −1128.43, hence ln P (Bmon ) ≤ −1124.18 (while ln P (Bcol ) ≤ −11910.5), giving
ln E ≤ ln(2 · 51200 · 402 ) − 1124.18 = −1105.26; subtracting the variance floor ln Var ≥ ln(0.24) −
789.57 = −791.00 yields log10 (λinv
1 ) ≤ (−1105.26 + 791.00)/ ln 10 = −136.48. Asymptotically,
1
W
Ld  Ld 
d
q
since k1 k2 ≤ (eL ) , whenever β ≥ Cd ln L (so p1 (d, β) ≤ L−2d e− 4 βSmin (6) ), we obtain


2
P (B) ≤ P (Bcol ) + P (Bmon ) ≤ exp −
S W (6) βLd−3 .
5(d − 2) min


Dividing E(fper , fper ) by the variance floor (16)—where a union bound over all Ld plaquettes in
P12 (TLd ) and Lemma 5.1(iii) yield the explicit general-parameter bound


c
P (Egood
) ≤ Ld Zfac (d, β) exp −β 1 + cos 2δ +

2π
L2


= O Ld β d/2 e−2β


≪

1
100
2

d−4

24
for β ≥ Cd ln L, so the variance prefactor exceeds 100
while the harmonic cost is e+2π βL —
2
W (6)L > 2π 2 . Certified 60-digit values for d = 4 and d = 5 are
Smin
yields (17) whenever 5(d−2)
listed in Table 2.

inv
Table 2: Certified 60-digit unconditional non-asymptotic upper bounds on ρinv
LSI ≤ λ1 in 4D
and 5D compact U(1) Wilson lattice gauge theory (certify_ym251.py, PASS_ZERO_FLOAT),
contrasted with the free-photon gap λphoton
(L) = 4 sin2 (π/L).
1

Dim d

(L, β)

Coarea floor Q

Harm. cost

log10 (λinv,ub
)
1

λphoton
1

log10 (λphoton
/λinv
1 )
1

4
4
4
4

(48, 40)
(64, 50)
(96, 60)
(128, 80)

39
52
77
103

789.568
986.960
1184.35
1579.13

≤ −136.48
≤ −517.57
≤ −1332.00
≤ −3044.68

1.713 × 10−2
9.637 × 10−3
4.283 × 10−3
2.409 × 10−3

≥ 134.71
≥ 515.56
≥ 1329.63
≥ 3042.06

5
5

(60, 80)
(80, 100)

1920
3414

94748.2
157913.6

≤ −25605.17
≤ −91830.67

1.096 × 10−2
6.167 × 10−3

≥ 25603.2
≥ 91828.4

6

Formal Verification, Reproducibility, and Open Problems

All algebraic, Lie-theoretic, quartic-rigidity, Cheeger, coarea, and exponent backbones are formally
verified in standalone Init-only Lean 4.36.0 (lean/Core.lean, compiled with -DwarningAsError=
true: 34 audited theorems, 0 sorryAx, 0 Classical.choice, and 0 Lean.ofReduceBool). Every
19


numerical entry in Tables 1–2 and the supporting analytic checks are certified in 60-digit outwardrounded interval arithmetic (mpmath.iv) and exact Q arithmetic (fractions.Fraction) by an
AST-audited zero-float script (src/certify_ym251.py, PASS_ZERO_FLOAT, 0 AST violations,
zero numpy/scipy/math, 6/6 pytest in 1.07 s), locking artifacts/ym251_certified.json with
master SHA-256
ac868ba4bc9c0d140311f8aed9ea61718ab09e5e60bce4a98196afd5f8e780e3.
Three sharp open problems emerge directly from this work:
OP1. Sharp all-rank PSU(N ) monopole floors for higher charge q ≥ 2: Theorem 1.2(b) is sharp for
fundamental monopole charges q ∈ {1, N − 1}, while the lower bound uses q(N − q) ≥ N − 1
for 2 ≤ q ≤ N − 2. Determine whether the exact minimal Wilson action of a non-commuting
−q) W
charge-q monopole n-cell (2 ≤ q ≤ N/2, N ≥ 4) equals 2q(N
Smin (n) (attained by the
N2
q-th fundamental coweight Hq ) or splits into lower-action multi-coweight configurations.
OP2. Non-Abelian 4D SO(3)/PSU(N ) equilibrium sector mass: Theorem 1.2 and Theorem
1.3
√

5)
already provide the exact non-Abelian 3-cube monopole action floor (N −1)(23−5
and the
2N 2
deterministic 2L Stiefel–Whitney coarea bottleneck in 4D SO(3) and PSU(N ) lattice Yang–
Mills theory. Establishing a non-perturbative lower bound Zw12 ̸=0 (TL4 , β)/Zw12 =0 (TL4 , β) ≥
e−o(βL) (analogous to our three-line Jensen harmonic shift in U(1)) would immediately yield
unconditional exp(−cβL) topological freezing in 4D non-Abelian Yang–Mills theory.

OP3. Connected-loop Peierls refinement in the 4D Coulomb phase: Replace the scattered multievent union bound (28) with a connected closed-loop decomposition of ∂M ∗ = 0 in (TL4 )∗
to extend (17) from β ≥ C4 ln L all the way to fixed β > β0 across the full pre-crossover
′
window L ≤ c ec β .

References
[1] M. Biskup, Reflection positivity and phase transitions in lattice spin models, in Methods of
Contemporary Mathematical Statistical Physics, Lecture Notes in Math. 1970, Springer (2009),
1–86.
[2] J. Fröhlich, R. Israel, E. H. Lieb, and B. Simon, Phase transitions and reflection positivity. I.
General theory and long range lattice models, Commun. Math. Phys. 62 (1978), 1–34.
[3] J. Fröhlich and T. Spencer, Massless phases and symmetry restoration in Abelian gauge
theories and spin systems, Commun. Math. Phys. 83 (1982), 411–454.
[4] A. H. Guth, Existence proof of a nonconfining phase in four-dimensional U(1) lattice gauge
theory, Phys. Rev. D 21 (1980), 2291–2307.
[5] M. Lüscher and S. Schaefer, Lattice QCD without topology barriers, J. High Energy Phys. 07
(2011), 036.
[6] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440–471.
[7] L. Eriksson, Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel LSI
Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang–Mills
Theory, AIRR Record ARR-2026-6T90JZ8PJY9MCVF1 (2026).

20
