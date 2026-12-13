# Exact Adjoint-Curvature Rigidity, Physical-Space Reflection-Positivity Dichotomy, and Non-Perturbative Bulk Transition Brackets for 4D SU(N) Bhanot-Creutz Lattice Gauge Theory on D4 and Z4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3CCKMJ43D99DATBP/](https://airr.science/papers/ARR-2026-3CCKMJ43D99DATBP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3CCKMJ43D99DATBP/ARR-2026-3CCKMJ43D99DATBP-v1.pdf](https://airr.science/papers/ARR-2026-3CCKMJ43D99DATBP/ARR-2026-3CCKMJ43D99DATBP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3CCKMJ43D99DATBP` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Bhanot-Creutz lattice gauge theory, Bakry-Emery logarithmic Sobolev inequality, D4 root lattice, reflection positivity, Theta-graph gauge-invariant state, t Hooft center vortex positivity, Schur-Weyl RSK moment bound, Weyl-Selberg integral, large-N bulk transition, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 6.80/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263cckmj43d99datbp.v1](https://n2t.net/ark:/77985/a1arr20263cckmj43d99datbp.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Adjoint-Curvature Rigidity, Physical-Space Reflection-Positivity Dichotomy, and Non-Perturbative Bulk Transition Brackets for 4D SU(N) Bhanot-Creutz Lattice Gauge Theory on D4 and Z4. AIRR.SCIENCE, ARR-2026-3CCKMJ43D99DATBP (v1). https://airr.science/papers/ARR-2026-3CCKMJ43D99DATBP/

```bibtex
@article{arr_2026_3cckmj43d99datbp,
  author  = {Lluis Eriksson},
  title   = {{Exact Adjoint-Curvature Rigidity, Physical-Space Reflection-Positivity Dichotomy, and Non-Perturbative Bulk Transition Brackets for 4D SU(N) Bhanot-Creutz Lattice Gauge Theory on D4 and Z4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3CCKMJ43D99DATBP (v1)},
  url     = {https://airr.science/papers/ARR-2026-3CCKMJ43D99DATBP/},
}
```

## Abstract

We establish three non-perturbative, O(1)-coupling, all-rank (N >= 2) theorems for four-dimensional SU(N) lattice gauge theory with the mixed fundamental-adjoint Bhanot-Creutz action on Z^4 and D_4. First, for any plaquette perimeter m >= 1 (m=3 on D_4, m=4 on Z^4), the exact multi-link geodesic Hessian Hess_{SU(N)^m}(U_FA(U_1...U_m))--including the quadratic commutator sum_{a<b}[X_a,X_b]--block-diagonalizes into a Cartan block and N(N-1)/2 Toeplitz-rank-one root blocks bounded uniformly in m >= 1 by the continuum L^2([0,1]) integral-operator envelope mu_min^(inf)(lambda,kappa). Adding an adjoint coupling beta_A in R strictly improves the global Bakry-Emery curvature floor over pure Wilson if and only if N in {2,3}: for SU(2), r*=1/(8 sqrt 2) gives an exact universal sqrt 2 gain across all m >= 1; for SU(3), two 1D Cartan slices establish the analytical ceiling <= 1.185030x at r*=s*/27 (20s^3-68s^2+109s-128=0), while 2D Taylor-concave-corner interval branch-and-bound certifies a matching gain >= 1.18363x across all m >= 1; whereas for every N >= 4, a 2D unit-polygon closure obstruction enforces exact rigidity (1.000x, zero gain for every beta_A in R and m >= 1). Since n_pl*m = 6*4 = 8*3 = 24 on both Z^4 and D_4, this sharpens the sufficient Bakry-Emery LSI, Poincare, and concentration threshold beta_F < N^2/(48|lambda_tilde_min|). Second, on 4D Z^4, whenever c_adj(beta_F,beta_A) < 0 (all beta_A < 0 at beta_F=0, and an open half-line beta_A < beta_A^crit(beta_F,N) <= 0), a local 7-link gauge-invariant Theta-graph state contracted with su(N) structure constants f^{abc} has exact norm 4N^2/(N^2-1), proving strictly negative eigenvalues of the physical transfer matrix T_{Z^4} and strict periodic-torus link-RP violation for every N >= 2; on 4D D_4/(2L Z^4), orthogonal pure-site reflections cross 0/96 triangles and preserve exact site-RP, T_2 >= 0, unit-ratio 8L^4 chessboard orbits, and unconditional 't Hooft center-vortex positivity F_vortex(z) >= 0 (via an exact hyperplane coboundary delta eta) across all (beta_F,beta_A) in R^2. Third, for 4D pure adjoint (PSU(N)) gauge theory S_adj = c sum_P |Tr V_P|^2, exact U(1) decoupling, Schur-Weyl/RSK bounds int e^{alpha|Tr V|^2} dV <= (1-alpha)^{-1}, E(K_4)=T_1 u T_2 peeling on Z^4, and W(B_4)-averaged 11-of-32 non-highest-root peeling on D_4 prove uniform-in-N O(1) free-energy ceilings f_{Z^4}(c;N) <= 3 ln(1-2c)^{-1} (c < 1/2) and f_{D_4}(c;N) <= 11 ln(1-32c/11)^{-1} (c < 11/32); matched with finite-N Weyl-Selberg spectral-ball lower bounds, this unconditionally proves non-analyticity of the large-N scaled free energy inside c*_{Z^4} in [1/2, 1.6213] and c*_{D_4} in [11/32, 1.1976] (sharpened rigorously at finite N to 0.9420 and 0.7122 via Gross-Witten-Wadia axial Jensen bounds). Core proofs are formalized in 11/11 zero-sorry, zero-Classical.choice Lean 4.36.0 theorems, certified by an AST-audited zero-float interval certifier, and checked by 6/6 live pytest suites.

## Full Text

Exact Adjoint-Curvature Rigidity, Physical-Space
Reflection-Positivity Dichotomy, and Non-Perturbative
Bulk Transition Brackets for 4D SU(N ) Bhanot–Creutz
Lattice Gauge Theory on D4 and Z4
Lluís Eriksson
December 2026
Abstract
We establish three non-perturbative, O(1)-coupling, all-rank (N ≥ 2) theorems for fourdimensional SU(N ) lattice gauge theory with the mixed fundamental–adjoint Bhanot–Creutz
action on the hypercubic lattice Z4 and the root lattice D4 :
1. Exact Multi-Link Plaquette Hessian and Unique SU(2)/SU(3) Adjoint-Curvature Rigidity.
For any plaquette perimeter m ≥ 1 (m = 3 on D4 , m = 4 on Z4 ), the exact multilink geodesic Hessian HessSU(N )m (UFA (U1 · · · Um ))—including the quadratic commutator

P
N
e e
a<b [Xa , Xb ]—block-diagonalizes into a Cartan sector and 2 Toeplitz–rank-one root
blocks whose minimum eigenvalue is uniformly bounded for all m ≥ 1 by the continuum
(∞)
L2 ([0, 1]) integral-operator envelope µmin (λ, κ). Using this spectral law, we prove that
adding an adjoint coupling βA ∈ R strictly improves the global Bakry–Émery curvature
floor over the pure Wilson action if√ and only if N ∈ {2, 3}: for√SU(2), the unique
optimal ratio r∗ = βA /(2βF ) = 1/(8 2) yields an exact universal 2 expansion for all
m ≥ 1; for SU(3), evaluating two 1D Cartan slices establishes the exact analytical ceiling
≤ 1.185030× at r∗ = s∗ /27 (where s∗ is the unique real root of 20s3 −68s2 +109s−128 = 0),
while global 2D interval branch-and-bound certifies a matching gain ≥ 1.18363× across
all m ≥ 1; whereas for every N ≥ 4, a 2D unit-polygon closure obstruction enforces exact
rigidity (1.000×, zero gain for every βA ∈ R and every m ≥ 1). Because npl m = 6 · 4 =
8 · 3 = 24 on both Z4 and D4 , this immediately sharpens the sufficient Bakry–Émery
logarithmic Sobolev, Poincaré, and concentration threshold βF < N 2 /(48|λ̃min |).
2. Arbitrary-Sign Reflection-Positivity and Physical-Space Θ-Graph Ghost Dichotomy. On
4D Z4 , whenever the single-plaquette adjoint Peter–Weyl coefficient obeys cadj (βF , βA ) <
0 (proved unconditionally for all N ≥ 2 and all βA < 0 at βF = 0, and certified across
crit
an explicit open region βA < βA
(βF , N ) < 0), contracting seven adjoint link matrices
along a local Θ-graph with the su(N ) structure constants f abc produces a local gaugeinvariant state ΦΘ ∈ Hphys of exact norm ∥ΦΘ ∥22 = 4N 2 /(N 2 − 1) that yields both a
strictly negative eigenvalue of the single-step physical transfer matrix TZ4 and a strictly
negative periodic-torus link-reflected expectation ⟨Θlink (Fcollar )Fcollar ⟩ < 0 on every finite
torus (Z/LZ)3 × (Z/2Lt Z) (L, Lt ≥ 2). By contrast, on 4D D4 /(2LZ4 ), half-integer
link reflections fail to preserve D4 , while all four orthogonal pure-site reflection families
have 0/96 crossing triangles, preserving exact site-reflection positivity, positive two-step
transfer matrix T2 ⪰ 0, unit-ratio 8L4 chessboard orbits, and ’t Hooft center-vortex
positivity Fvortex (z) ≥ 0 unconditionally for every real inversion-invariant class function,
including the entire βA < 0 half-plane.
Bulk Transition Brackets. For
3. Non-Perturbative All-N Free-Energy Sandwich and Large-N
P
the 4D pure adjoint (PSU(N )) action Sadj (U ) = c P | Tr VP |2 (c = βA /N 2 ), combining
R
2
exact U(1) decoupling, the Schur–Weyl/RSK bound SU(N ) eα| Tr V | dV ≤ (1 − α)−1 , the
edge-disjoint spanning-tree decomposition E(K4 ) = T1 ⊔ T2 on Z4 , and a W (B4 )-averaged
11-of-32 non-highest-root peelable triangle family on D4 proves uniform-in-N O(1) ceilings
adj
−1
−1
fZadj
(c < 21 ) and fD
(c; N ) ≤ 11 ln(1 − 32
(c < 11
4 (c; N ) ≤ 3 ln(1 − 2c)
11 c)
32 ), forcing
4

1


limN →∞ N −2 fΛadj (c; N ) = 0 and ⟨N −2 | Tr VP |2 ⟩ = O(N −2 ). Matching these with an
elementary finite-N Weyl–Selberg spectral-ball lower bound proves N −2 fΛadj (c; N ) > 0
for all c > cWS
up (Λ; N ), unconditionally establishing non-analyticity of the large-N scaled
free energy inside c∗Z4 ∈ [ 12 , 1.6213] and c∗D4 ∈ [ 11
32 , 1.1976] (sharpened to 0.9420 and 0.7122
under Gross–Witten–Wadia axial Jensen bounds).
All core combinatorial, algebraic, and universal N ≥ 4 proofs are additionally formalized in
zero-sorry, zero-Classical.choice Lean 4.36.0 (11/11 theorems), and all numerical bounds
are certified by an AST-audited zero-float interval certifier.

1

Introduction

The mixed fundamental–adjoint lattice gauge action introduced by Bhanot and Creutz [4, 3],
SFA (U ) =

X
P ∈P(Λ)


βF
βA
|Tr VP |2 ,
Re Tr VP +
N
N2


(1)

is a canonical laboratory for non-perturbative four-dimensional SU(N ) Yang–Mills theory [21,
15, 16]. Its phase diagram interpolates between the standard Wilson theory (βA = 0) and the
pure center-blind PSU(N ) = SU(N )/ZN adjoint theory (βF = 0) [13, 14], exhibits a famous bulk
phase transition at large positive βA , and has been widely used in negative-βA attempts to smooth
lattice artifacts or test universality [4, 19].
Despite four decades of Monte Carlo and mean-field studies, three fundamental mathematical
questions about (1) across all N ≥ 2 and on non-hypercubic 4D geometries such as Celmaster’s
body-centered hypercubic (D4 ) root lattice [6] have remained unaddressed rigorously:
• Bakry–Émery curvature rectification across rank N and plaquette perimeter m: Bakry–Émery
curvature-dimension criteria and logarithmic Sobolev inequalities (LSI) have been used to
establish volume-uniform ergodicity, Langevin spectral gaps, and large-N factorization for
high-temperature lattice Yang–Mills models [1, 22, 12, 2, 7, 18]. Can a mixed adjoint term
βA =
̸ 0 improve this sufficient pointwise Bakry–Émery curvature floor over pure Wilson
P
ea, X
e b ] around an
(βA = 0), and how does the exact multi-link geodesic commutator a<b [X
m-link plaquette enter?
• Physical-space positivity for negative adjoint coupling βA < 0: While βA < 0 is known heuristically to threaten positivity of the hypercubic transfer kernel, does the full gauge-invariant
single-step transfer matrix TZ4 on Hphys = L2 (SU(N )E(Λs ) /G) strictly lose positivity for
every N ≥ 2 on every finite spatial torus, and how does the 4D D4 lattice avoid link-reflection
obstructions altogether?
• Rigorous non-perturbative proof of the 4D large-N adjoint bulk transition: Can one rigorously
prove, directly from finite-N Haar measure and elementary lattice combinatorics without
relying on uncontrolled saddle-point approximations, that the infinite-volume free energy
density of 4D SU(N ) pure adjoint gauge theory (βF = 0) undergoes a non-analytic bulk
transition as N → ∞ on both Z4 and D4 ?
This paper addresses all three questions with explicit, non-perturbative proofs, uncovering an
exact structural dichotomy in each setting:
1. A sharp N ∈ {2, 3} vs. N ≥ 4 Bakry–Émery rigidity threshold (Theorem 3.1 and
Corollary 3.2): among all SU(N ) (N ≥ 2), the pointwise Bakry–Émery curvature floor admits
√
∗
strict adjoint rectification if and only if N ∈ {2, 3}, with exact optimum rSU(2)
= 1/(8 2)
√
∗
(exact gain 2) and certified SU(3) gain ∈ [1.18363×, 1.18503×] at rSU(3)
= s∗ /27 valid
simultaneously for all plaquette perimeters m ≥ 1 via a variational L2 ([0, 1]) Toeplitz–rankone spectral envelope, whereas every N ≥ 4 hits an exact unit-polygon rigidity barrier.
2


2. A universal Z4 vs. D4 reflection-positivity dichotomy in βA < 0 (Theorem 4.1): on
Z4 , a local 7-link gauge-invariant Θ-graph observable built from the su(N ) Lie structure
constants f abc proves strict negativity of TZ4 on Hphys and strict failure of periodic-torus
link-reflection positivity for every N ≥ 2 whenever cadj (βF , βA ) < 0; on D4 , pure orthogonal
site reflections cross 0/96 triangles and preserve reflection positivity, T2 ⪰ 0, unit-ratio
8L4 chessboard orbits, and ’t Hooft center-vortex positivity across the entire (βF , βA ) ∈ R2
plane.
3. An all-N free-energy sandwich proving large-N non-analyticity (Theorem 5.3):
exact spanning-tree peeling on Z4 (E(K4 ) = T1 ⊔ T2 ) and 11-of-32 non-highest-root peeling
on D4 , combined with Schur–Weyl/RSK and elementary finite-N Weyl–Selberg bounds,
rigorously bracket the non-analyticity of the large-N scaled free energy inside c∗Z4 ∈ [ 12 , 1.6213]
1
11
and c∗D4 ∈ [ 11
32 , 1.1976] (and inside [ 2 , 0.9420] and [ 32 , 0.7122] when invoking the large-N
Gross–Witten–Wadia rate function [11, 20]).
The proofs of all theorems are completely self-contained within this paper. Every combinatorial, algebraic, and universal N ≥ 4 lemma is additionally checked in Mathlib-free Lean 4.36.0
(lean/Core.lean, 11/11 theorems, 0 sorryAx, 0 Classical.choice), and all numerical intervals in Tables 1–3 are independently certified by an AST-audited zero-float mpmath.iv script
(src/certify_ym246.py) and verified against live matrix tests (tests/test_ym246.py).

2

Geometric Setup and Exact Multi-Link Plaquette Hessian

2.1

Bi-invariant geometry of SU(N ) and lattice ensembles

Fix N ≥ 2. Let su(N ) = {X ∈ MN (C) : X ∗ = −X, Tr X = 0} equipped with the bi-invariant
Frobenius inner product
⟨X, Y ⟩F = Tr(X ∗ Y ) = − Tr(XY ),

∥X∥2F = ⟨X, X⟩F .

(2)

On any compact Lie group with bi-invariant metric, the Ricci tensor is Ric(X, Y ) = − 14 B(X, Y ),
where B(X, Y ) = Tr(adX ◦ adY ) is the Killing form. For su(N ), B(X, Y ) = 2N Tr(XY ) =
−2N ⟨X, Y ⟩F , so the bi-invariant Ricci curvature of (SU(N ), ⟨·, ·⟩F ) is identically
RicSU(N ) (X, Y ) =

N
⟨X, Y ⟩F .
2

(3)

We verify (3) directly at N = 2: the orthonormal basis ea = √i2 σa (a = 1, 2, 3) satisfies [e1 , e2 ] =
√
− 2 e3 , giving sectional curvature K(e1 , e2 ) = 14 ∥[e1 , e2 ]∥2F = 12 and Ric(e1 , e1 ) = K(e1 , e2 ) +
K(e1 , e3 ) = 1 = N/2.
We consider two four-dimensional regular lattices Λ on periodic tori modulo 2LZ4 (L ≥ 2):
• Hypercubic lattice Z4 /(2LZ4 ): |V | = 16L4 sites, |E| = 64L4 undirected links (4 per site),
|P| = 96L4 elementary square plaquettes (6 per site, perimeter m = 4), with npl = 6
plaquettes incident to each link.
• Root lattice D4 /(2LZ4 ): vertices x ∈ (Z/2LZ)4 with 3µ=0 xµ ≡ 0 (mod 2) (|V | = 8L4 sites).
Nearest neighbors differ by one of the 24 roots Φ(D4 ) = {±eµ ± eν : 0 ≤ µ < ν ≤ 3} of
squared Euclidean length 2, giving |E| = 96L4 undirected links (12 per site) and |P| = 256L4
elementary equilateral triangular plaquettes (32 per site, 96 incident to each vertex, perimeter
m = 3), with npl = 8 triangles incident to each link.
P

Notice the remarkable geometric coincidence between link-plaquette incidence and perimeter in
4D:
npl · m = 6 · 4 = 24 = 8 · 3
on both Z4 and D4 .
(4)
3


On SU(N )E(Λ) , the Bhanot–Creutz Gibbs measure is




X
Y
1
dµΛ;βF ,βA (U ) =
exp−
UFA (VP )
dUe ,
ZΛ (βF , βA )
P ∈P(Λ)
e∈E(Λ)

(5)

εa
where VP = m
a=1 Uea is the oriented holonomy around P , dUe is normalized Haar measure on
SU(N ), and the single-plaquette potential is

Q

UFA (V ) = −

βF
βA
|Tr V |2 .
Re Tr V −
N
N2

(6)

For βF > 0, we define the dimensionless adjoint-to-fundamental ratio
βA
.
N βF

r :=

2.2

(7)

Exact multi-link geodesic Hessian and Toeplitz–rank-one block decomposition

For an m-link plaquette holonomy V = U1 U2 · · · Um ∈ SU(N ), consider an arbitrary tangent
perturbation Ua (t) = Ua etXa (Xa ∈ su(N ), a = 1, . . . , m). Because UFA is a class function
and ⟨·, ·⟩F is Ad-invariant, we may conjugate V to a diagonal matrix V = diag(eiϕ1 , . . . , eiϕN )
P
( N
j=1 ϕj ≡ 0 (mod 2π)) and transport each tangent vector isometrically to the right of V via
e
Xa := Ad(Ua+1 ···Um )−1 (Xa ) ∈ su(N ), so that
V (t) = V etX1 etX2 · · · etXm .
e

e

(8)

e

Expanding the product of exponentials to second order in t gives





X
t2  2
ea, X
e b ] + O(t3 ) ,
V (t) = V IN + tS1 +
S1 +
[X
2
1≤a<b≤m
2

S1 :=

m
X

ea.
X

(9)

a=1

ea, X
e b ]: unlike a scalar
Notice the crucial non-Abelian quadratic commutator term t2 a<b [X
m
product of m angles, the multi-link plaquette Hessian on SU(N ) is not merely H1 ⊗ 1m 1Tm .
P

Proposition 2.1 (Multi-Link Plaquette Hessian Decomposition). Let V = diag(eiϕ1 , . . . , eiϕN ) ∈
P
iϕj , and set
SU(N ) with Tr V = N
j=1 e
α(V ) := −

βF
2βA
− 2 Tr(V ∗ ),
N
N

(10)

where Tr(V ∗ ) = (Tr V )∗ is the complex conjugate of Tr V . Equip su(N ) with the orthonormal
basis consisting of root pairs Ajk = √12 (Ejk − Ekj ), Bjk = √i2 (Ejk + Ekj ) (1 ≤ j < k ≤ N ) and
an orthonormal Cartan basis {C1 , . . . , CN −1 } of purely
imaginary traceless diagonal matrices.

Then the geodesic Hessian HessSU(N )m UFA (U1 · · · Um ) in the isometrically transported coordinates
e1, . . . , X
e m ) ∈ su(N )m decomposes as an orthogonal direct sum of:
(X
1. Cartan block (m(N − 1) × m(N − 1)): MC (V ) ⊗ (1m 1Tm ), where the (N − 1) × (N − 1)
symmetric matrix MC (V ) has entries
(MC (V ))pq = Re Tr α(V )V Cp Cq −


2βA 
∗
Re
(Tr(V
C
))
Tr(V
C
)
,
p
q
N2

(11)

with exact eigenvalues m · λ1 (MC ), . . . , m · λN −1 (MC ) and 0 (multiplicity (m − 1)(N − 1)).

4


2.

N
2 root blocks (2m × 2m each, indexed by 1 ≤ j < k ≤ N ):
(j,k)

Hroot (V ; m) = λjk (V ) (1m 1Tm ⊗ I2 ) +

κjk (V )
(Tm ⊗ J2 ),
2

(12)

whereTm ∈ Rm×m is the skew-symmetric Toeplitz sign matrix (Tm )ab = sgn(b − a), J2 =
0 1
−1 0 , and

1 
λjk (V ) = − Re α(V )(eiϕj + eiϕk ) ,
2


(13)

κjk (V ) = Re i α(V )(eiϕj − eiϕk ) .

(14)

Proof. Differentiating UFA (V (t)) twice at t = 0 using (9) yields the exact quadratic form

X

d2
2
ea, X
eb]
U
(V
(t))
=
Re
Tr
α(V
)V
S
+
[
X
FA
1
dt2 t=0
a<b

(15)

2βA
− 2 |Tr(V S1 )|2 .
N

Since V is diagonal, Tr(V Ajk ) = Tr(V Bjk ) = 0, so the rank-two term | Tr(V S1 )|2 acts solely on
the Cartan subspace. Likewise, for any basis elements X, Y , the anticommutator XY + Y X has
diagonal entries only when X, Y lie in the same root pair {Ajk , Bjk } or both lie in the Cartan
2 = − 1 (E + E ) and A B + B A
subalgebra, with A2jk = Bjk
jj
kk
jk jk
jk jk = 0. This gives the single-link
2
Hessian H1 : it equals MC (V ) on Cartan and λjk (V )I2 on span(Ajk , Bjk ), with (13).
For the skew-symmetric bilinear form K(X, Y ) := Re Tr(α(V )V [X, Y ]), note that [X, Y ]
has nonzero diagonal entries only when X and Y belong to the same root pair (j, k): indeed,
Cartan matrices commute ([Cp , Cq ] = 0), [Cp , Ajk ] and [Cp , Bjk ] are purely off-diagonal, and for
(j, k) ̸= (j ′ , k ′ ) the commutator of root matrices has zero diagonal. Within the (j, k) root pair,
[Ajk , Bjk ] = i(Ejj − Ekk ), whence K(Ajk , Bjk ) = −K(Bjk , Ajk ) = κjk (V ) as in (14). Writing
P
1P
1P
T
T
T
T
a<b Xa KXb = 2
a<b Xa KXb − 2
a>b Xa KXb (since K = −K) gives block (a, b) equal to
1
H1 + 2 sgn(b − a)K, which is precisely (11)–(12).

2.3

Exact continuum L2 ([0, 1]) spectral envelope for all m ≥ 1
(j,k)

In (12), diagonalizing J2 over C (spec(J2 ) = {±i}) shows that Hroot is unitarily equivalent to
two copies (with ±κjk , which are isospectral under index reversal a 7→ m + 1 − a) of the m × m
Hermitian Toeplitz–rank-one matrix
Mm (λ, κ) := λ 1m 1Tm +

iκ
Tm .
2

(16)

|κ|
π
m
A naive Weyl triangle bound on (16) would subtract |κ|
2 ∥Tm ∥op = 2 cot 2m ∼ π |κ| directly
from m min(0, λ), severely overestimating the commutator penalty. The following elementary
variational embedding gives the exact, sharp uniform-in-m lower bound.


Lemma 2.2 (Variational L2 ([0, 1]) Envelope for Toeplitz–Rank-One Root Blocks). For every
integer m ≥ 1 and all λ, κ ∈ R,


min(0, λ),


1
(∞)
λmin Mm (λ, κ) ≥ µmin (λ, κ) :=

m

(∞)

|κ|
,
2 atan2(|κ|/2, λ) − 2π

κ = 0,
κ ̸= 0,

(17)

where atan2(y, x) ∈ (0, π) for y > 0. Moreover, µmin R(λ, κ) is the exact minimum
eigenvalue of the

1
iκ
compact self-adjoint integral operator (Kλ,κ f )(x) = 0 λ + 2 sgn(y − x) f (y) dy on L2 ([0, 1]), is
concave in (λ, κ), non-decreasing in λ, and non-increasing in |κ|.
5


Proof. Define the linear isometry (up to m−1/2 ) Jm : Cm → L2 ([0, 1]) sending v = (v1 , . . . , vm )
P
1
2
2
to the piecewise-constant step function fv (x) = m
a=1 va 1[(a−1)/m, a/m) (x). Then ∥fv ∥L2 = m ∥v∥2 .
2
Since sgn(y −x) is antisymmetric, its integral over every diagonal square [(a−1)/m, a/m] vanishes
identically, while on off-diagonal squares [(a − 1)/m, a/m] × [(b − 1)/m, b/m] (a =
̸ b) it equals
−2
m sgn(b − a). Hence
⟨fv , Kλ,κ fv ⟩L2
m−2 v ∗ Mm (λ, κ)v
1 v ∗ Mm (λ, κ)v
=
=
.
m
∥fv ∥2L2
m−1 ∥v∥22
∥v∥22
1
By the Rayleigh–Ritz principle, m
λmin (Mm (λ, κ)) ≥ λmin (Kλ,κ ).
It remains to compute λmin (Kλ,κ ). If κ = 0, Kλ,0 is rank-one with spectrum {λ, 0}. Assume
κ > 0 (the Rcase κ < R0 is identical
by f (x) 7→ f (1 − x)). Any nonzero eigenvalue µ ∈ R satisfies
Rx 
1
f
f
−
µf (x) = λ 01 f + iκ
,
so
f ∈ C ∞ ([0, 1]) and differentiating yields µf ′ (x) = −iκf (x),
0
x
2
hence f (x) = e−i(κ/µ)x up to normalization. Substituting f (x) = e−iωx (ω := κ/µ ̸= 0) at x = 0
gives


λ − iκ/2
iκ 1 − e−iω
⇐⇒ e−iω =
= e−2i atan2(κ/2, λ) .
µ = λ+
2
iω
λ + iκ/2

Thus the exact nonzero eigenvalues are µn = κ/ 2 atan2(κ/2, λ) + 2πn for n ∈ Z. Since
2 atan2(κ/2, λ) ∈ (0, 2π), the most negative eigenvalue occurs at n = −1, yielding (17). Because
(∞)
Kλ,κ is affine in (λ, κ), its minimum eigenvalue µmin (λ, κ) is concave in (λ, κ); monotonicity in λ
∗
follows from λ11 ⪰ 0 in Loewner order, and monotonicity in |κ| follows from concavity and the
(∞)
(∞)
evenness identity µmin (λ, −κ) = µmin (λ, κ).


3

Theorem 1: Unique SU(2)/SU(3) Adjoint-Curvature Rectification Dichotomy and 4D Bakry–Émery LSI

For fixed N ≥ 2, plaquette perimeter m ≥ 1, and βF > 0, define the normalized worst-case
multi-link plaquette Hessian floor
λ̃min (N, m; r) :=


N
inf λmin HessSU(N )m UFA (U1 · · · Um ) ,
mβF V ∈SU(N )

r=

βA
.
N βF

(18)

For the pure Wilson action (r = 0, α(V ) = − N1 ), we have λ̃min (N, m; 0) = −1 for every N ≥ 2
P
and every m ≥ 1. Indeed, on the Cartan subspace N (MC )pq = N
j=1 cos ϕj (−Cp,j Cq,j ) ⪰ −IN −1
(since cos ϕj ≥ −1 and {Cp } is orthonormal), while on any root pair (j, k) writing ϕ̄ =

ϕj +ϕk
and
2

|ϕj −ϕk |
∈ [0, π] gives N λjk = cos ϕ̄ cos δ and 12 N |κjk | = | cos ϕ̄| sin δ, so atan2(|κjk |/2, λjk ) = δ
2
(∞)
sin(π−δ)
δ
if cos ϕ̄ > 0 and π − δ if cos ϕ̄ < 0; Lemma 2.2 then yields N µmin = − cos ϕ̄ sin
≥ −1
π−δ ≥ − π−δ
sin δ
(for cos ϕ̄ > 0) and −| cos ϕ̄| δ ≥ −1 (for cos ϕ̄ < 0), with equality −1 attained whenever two

δ=

eigenvalues equal −1. We now state and prove our first main theorem.

Theorem 3.1 (Exact N ∈ {2, 3} vs. N ≥ 4 Adjoint-Curvature Rigidity Dichotomy). For every
integer N ≥ 2 and every plaquette perimeter m ≥ 1 (including m = 3 on D4 and m = 4 on Z4 ):
√
1. SU(2) exact 2 rectification (universal in m ≥ 1):
1
sup λ̃min (2, m; r) = − √ ≈ −0.7071067812,
2
r∈R
1
1
∗
∗ = √
uniquely attained at rSU(2)
= 8√
(i.e. βA
β ), an exact universal
2
4 2 F
over pure Wilson for every m ≥ 1.

6

(19)
√

2 improvement


2. SU(3) exact cubic rectification (universal in m ≥ 1): Let s∗ ∈ (2.24, 2.25) be the
unique real root of the strictly increasing cubic
P (s) = 20s3 − 68s2 + 109s − 128 = 0,

(20)

∗
∗ = 3r ∗
and set rSU(3)
:= s∗ /27 ≈ 0.0830500790 (βA
SU(3) βF ≈ 0.2491502369 βF ), with associated two-branch Cartan floor

λ̃∗3

:=

∗
−4rSU(3)
−

∗
(1 + 2rSU(3)
)2
∗
32rSU(3)

≈ −0.8438605677.

(21)

∗
Analytically, λ̃min (3, m; r) ≤ λ̃∗3 for every r ∈ R and m ≥ 1; conversely, at r = rSU(3)
,
certified 2D Taylor–concave-corner interval branch-and-bound over the full maximal torus
[−π, π]2 establishes both the global Cartan lower bound ≥ −0.844858 and the strict continuum
(∞)
∗
root margin 3µmin (ϕ1 , ϕ2 ; rSU(3)
) ≥ −0.840817 > λ̃∗3 +0.00304, yielding a certified rectification
gain ≥ 1.1836× (exact algebraic value 1/|λ̃∗3 | ≈ 1.185030×) simultaneously for every m ≥ 1.

3. Exact rigidity for all N ≥ 4 (zero gain for every βA ∈ R and every m ≥ 1): For
every N ≥ 4, every r ∈ R, and every m ≥ 1,
λ̃min (N, m; r) ≤ −1 = λ̃min (N, m; 0).

(22)

In particular, SU(2) and SU(3) are the unique special unitary groups admitting adjoint
Bakry–Émery curvature rectification.
Proof. Without loss of generality set βF = 1 and βA = N r.
Proof of (3) (N ≥ 4, exact 2D unit-polygon closure obstruction). For every N ≥ 4, define the
explicit diagonal matrix VN ∈ SU(N ) by

VN :=




diag
−1,
−1,
1,
1,
i,
−i,
.
.
.
,
i,
−i
,


|
{z
}



N ≥ 4 even,



diag −1, −1, eiπ/3 , e−iπ/3 , 1, i, −i, . . . , i, −i ,



{z
}
|


N ≥ 5 odd.

(N −4)/2 pairs

(23)

(N −5)/2 pairs

Direct inspection verifies det VN = 1 (since (−1)(−1) = 1, i(−i) = 1, and eiπ/3 e−iπ/3 = 1) and
Tr VN = 0 (since −1 − 1 + 1 + 1 = 0 for even N , and −1 − 1 + 2 cos(π/3) + 1 = −2 + 1 + 1 = 0
for odd N , with every (i, −i) pair contributing 0). Because Tr VN = 0, the coefficient (10) equals
α(VN ) = − N1 , completely independent of r. On the (1, 2) root sector where ϕ1 = ϕ2 = π,
equations (13)–(14) yield λ12 (VN ) = − 21 Re (− N1 )(−2) = − N1 and κ12 (VN ) = 0. Taking the
e1 = · · · = X
e m = A12 (norm squared m) in Proposition 2.1 gives
uniform multi-link test vector X
Rayleigh quotient mλ12 (VN ) = −m/N , whence λ̃min (N, m; r) ≤ −1 for all r ∈ R and all m ≥ 1.
Geometrically, a traceless V ∈ SU(N ) with ϕ1 = ϕ2 = π exists if and only if the remaining N − 2
unit phases can sum to +2, i.e. N − 2 ≥ 2 ⇐⇒ N ≥ 4.
Proof of (1) (SU(2)). Every V ∈ SU(2) is conjugate to diag(eiϕ , e−iϕ ) with ϕ ∈ [0, π],
Tr V = 2 cos ϕ, and α(V ) = − 12 − 2r cos ϕ. The single Cartan vector C1 = √i2 diag(1, −1) gives
√
dϕ/dt = 1/ 2, so UFA (ϕ) = − cos ϕ − 2r cos2 ϕ has normalized Cartan eigenvalue
2λC (ϕ; r) = cos ϕ + 4r cos(2ϕ) = 8rx2 + x − 4r,

x := cos ϕ ∈ [−1, 1].

For r ≤ 0, x = −1 gives 2λC (π; r) = −1 + 4r ≤ −1. For r > 0, completing the square gives the
exact identity
32r(8rx2 + x − 4r) = (16rx + 1)2 − (128r2 + 1).
(24)

7


1
For 0 < r ≤ 16
, the minimum over x ∈ [−1, 1] is at x = −1 (value −1 + 4r ≤ − 34 < − √12 ). For
1
1
r ≥ 16
, x∗ = − 16r
∈ [−1, 0] is attained and yields

min 2λC (ϕ; r) = −

ϕ∈[0,π]

1
128r2 + 1
= −4r −
.
32r
32r
2

1
By the identity (128r2 + 1)2 − 512r2 = (128r2 − 1)2 ≥ 0, we have 4r + 32r
≥ 21 with unique
1
1
∗
∗
equality at rSU(2) = 8√2 , where minϕ 2λC (ϕ; rSU(2) ) = − √2 . For the unique root pair (1, 2),
equations (13)–(14) give

λ12 (ϕ; r) =

1
(cos ϕ + 4r cos2 ϕ),
2

κ12 (ϕ; r) = (1 + 4r cos ϕ) sin ϕ.

∗
At r = rSU(2)
, rigorous 1D interval enclosure over 2048 subintervals of [0, π] (Table 1) certifies
(∞)

2µmin (λ12 (ϕ), κ12 (ϕ)) ≥ −0.681743 > − √12 +0.02536. By Lemma 2.2, the multi-link root minimum
exceeds the Cartan floor − √12 for every m ≥ 1, proving (19).
Proof of (2) (SU(3)). We evaluate the Cartan block 3MC (V ) on two explicit 1D slices of the
SU(3) maximal torus:
• Antipodal slice (ϕ, −ϕ, 0) along C1 = √i2 diag(1, −1, 0): here Tr V = 1 + 2 cos ϕ, UFA (ϕ) =
′′ (ϕ) = 8rx2 + (1 + 2r)x − 4r
− 13 (1 + 2 cos ϕ) − 3r (1 + 2 cos ϕ)2 , and 3λC1 (ϕ; r) = 32 UFA
(x = cos ϕ ∈ [−1, 1]). Completing the square gives

32r 8rx2 + (1 + 2r)x − 4r


= (16rx + 1 + 2r)2 − 128r2 + (1 + 2r)2 .


1
Thus for r ≤ 0 the value at x = −1 is −1 + 2r ≤ −1; for 0 < r ≤ 14
the minimum is
6
1
1+2r
∗
−1 + 2r ≤ − 7 < λ̃3 ; and for r ≥ 14 the interior minimum xA = − 16r ∈ [−1, 0] yields

fA (r) := −4r −

(1 + 2r)2
,
32r

1 √1
1
√1
which is strictly increasing on [ 14
≈
, 132 ] (since fA′ (r) = −4 − 18 + 32r
2 > 0 for r <
2 33
0.08704).

• Symmetric slice (ϕ, ϕ, −2ϕ) along C2 = √i6 diag(1, 1, −2): here Re Tr V = 2 cos ϕ + cos(2ϕ)
√
and | Tr V |2 = |2eiϕ + e−2iϕ |2 = 5 + 4 cos(3ϕ). Since dϕ/dt = 1/ 6,
3λC2 (ϕ; r) =

1

1 ′′
1
2
4
2
UFA (ϕ) = cos ϕ+ cos(2ϕ)+6r cos(3ϕ) = 24rx3 + x2 + −18r x− .
2
3
3
3
3
3
√

2

1
For r > 54
, its unique local minimum on [−1, 1] lies at xB (r) = −4+ 16−216r+11664r
, giving
216r
a strictly decreasing function fB (r) := 3λC2 (xB (r); r) (since ∂r (3λC2 ) = 6 cos(3ϕ) < 0 at
xB ≈ 0.27).

Rationalizing fB (r) = fA (r) eliminates the square root and factors into −6561r(18r+1)2 P (27r) = 0
with P (s) = 20s3 − 68s2 + 109s − 128. Because 60P ′ (s) = (60s − 68)2 + 1916 > 0 for all
s ∈ R, P is strictly increasing and has a unique real root s∗ ∈ (2.24, 2.25) (since P (2.24) =
13
−0.24832 < 0 < 16
= 0.8125 = P (2.25)). Hence supr min(fA (r), fB (r)) = λ̃∗3 is achieved
∗
∗
uniquely at rSU(3) = s /27, proving λ̃min (3, m; r) ≤ λ̃∗3 analytically for all r ∈ R and all m ≥ 1.
∗
Conversely, at r = rSU(3)
, by permutation and conjugation symmetry every point of [−π, π]2
maps into {ϕ1 ≤ ϕ2 , ϕ1 + ϕ2 ≥ 0}. On any box of half-widths (ha , hb ) with H := ha + hb ,
let D = u∂ϕ1 + v∂ϕ2 (|u| + |v| = 1). Since ϕ3 = −(ϕ1 + ϕ2 ), each phase Vj = eiϕj obeys
|DVj | ≤ 1, |D2 Vj | ≤ 1, and | Tr V | ≤ 3, |D Tr V | ≤ 2, |D2 Tr V | ≤ 2; thus c3 (V ) := 3α(V ) =
−1 − 2r Tr(V ∗ ) obeys |c3 | ≤ 1 + 6r and |Dc3 |, |D2 c3 | ≤ 4r. By the product rule D2 (f g) =
8


(D2 f )g + 2(Df )(Dg) + f (D2 g), we obtain |D2 Re(c3 Vj )| ≤ 4r + 8r + (1 + 6r) = 1 + 18r, whence
|D2 (3λjk )| ≤ 1 + 18r and |D2 (3κjk )| ≤ 2 + 36r. Similarly, expanding the exact trigonometric
identities |t1 |2 = 2 − 2 cos(ϕ1 − ϕ2 ), |t2 |2 = 6 + 2 cos(ϕ1 − ϕ2 ) − 4 cos(2ϕ1 + ϕ2 ) − 4 cos(ϕ1 + 2ϕ2 ),
and Re(t∗1 t2 ) = −2 cos(2ϕ1 + ϕ2 ) + 2 cos(ϕ1 + 2ϕ2 ) yields |D2 |t1 |2 | ≤ 2, |D2 |t2 |2 | ≤ 34, and
1+34r
2
√ ,
|D2 Re(t∗1 t2 )| ≤ 16, giving |D2 (3MC )11 | ≤ 1 + 20r, |D2 (3MC )22 | ≤ 1 + 88
3 r, |D (3MC )12 | ≤
3
2
2
2
and ∥D2 (3MC )∥F ≤ M2,C (r) := (1 + 20r)2 + (1 + 88
3 r) + 3 (1 + 34r)

1/2

. Because λmin (3MC )
(∞)
and µmin (λ, κ) are concave in their affine arguments (Lemma 2.2), the minimum of each first-order


Taylor linearization over [−ha , ha ] × [−hb , hb ] is attained at one of the four corners (±ha , ±hb ),
minus the quadratic remainder 12 M2 H 2 . Evaluating this Taylor–concave-corner interval branch(∞)

and-bound over 1,333 root boxes and 3,465 Cartan boxes (Table 1) certifies 3µmin ≥ −0.840817 >
λ̃∗3 + 0.00304 and 3λmin (MC ) ≥ −0.844858 globally on [−π, π]2 .
Corollary 3.2 (Exact Expanded 4D Bakry–Émery LSI, Poincaré, and Concentration Domain). Let
Λ be any finite periodic 4D lattice of type Z4 /(2LZ4 ) or D4 /(2LZ4 ). For βF > 0 and βA = N rβF ,
the Bakry–Émery Ricci–Hessian lower bound on SU(N )E(Λ) satisfies


RicSU(N )E(Λ) + Hess


X

UFA (VP ) ⪰ κBE I,

κBE :=

P ∈P(Λ)

βF
N
+ 24
λ̃min (N, m; r). (25)
2
N

N2
—the Gibbs measure µΛ;βF ,βA satisfies
min (N,m;r)|
2 R
the volume-uniform logarithmic Sobolev inequality Entµ (f 2 ) ≤ κBE
|∇f |2 dµ, the Poincaré /
Langevin spectral gap ≥ κBE , Talagrand’s T2 transport inequality, and sub-Gaussian concentration
√
of Lipschitz observables.
On both Z4 and D4 , the optimal Bakry–Émery threshold expands by 2
√
1
for SU(2) (βF < 122 ≈ 0.11785 vs. 12
), by at least 1.18363× (and at most 1.18503×) for SU(3)
2
(certified βF < 0.22193, ceiling 0.22219, vs. 0.18750), and is strictly rigid at N48 for every N ≥ 4.

Whenever κBE > 0—equivalently, βF < 48|λ̃

Proof. For any tangent vector X = (Xe )e∈E(Λ) , summing the exact multi-link Hessian lower bound
P
2
F
HessSU(N )m (UFA )(VP )[X|P , X|P ] ≥ mβ
e∈P ∥Xe ∥F over all P ∈ P(Λ) counts each
N λ̃min (N, m; r)
link npl times. By (4), npl m = 24 on both Z4 and D4 ; adding RicSU(N ) = N2 I from (3) yields (25).
The LSI, Poincaré, T2 , and concentration inequalities follow directly from the Bakry–Émery
criterion [1, 2].
Remark 3.3 (Scope of Bakry–Émery rectification). Corollary 3.2 optimizes the sufficient pointwise
Bakry–Émery Ricci–Hessian lower bound (25) (the standard mechanism yielding volume-uniform
LSI and Langevin ergodicity in lattice Yang–Mills theory [22, 12, 7, 18]), rather than an intrinsic
phase boundary of the Gibbs measure. Theorem 3.1 shows that this pointwise curvature bound
admits strict adjoint rectification if and only if N ∈ {2, 3}.

4

Theorem 2: Arbitrary-Sign Reflection-Positivity and PhysicalSpace Θ-Graph Ghost Dichotomy

We now turn to the negative-βA half-plane and contrast the transfer-matrix and reflection-positivity
structures of 4D Z4 and 4D D4 .
Let Λs = (Z/LZ)3 (L ≥ 2) be a spatial 3-torus with edge set E(Λs ) and gauge group
G = SU(N )Λs , and let Hphys = L2 (SU(N )E(Λs ) /G) be the physical Hilbert space of gaugeinvariant spatial functionals. On Z4 , Osterwalder–Seiler link reflection across the hyperplane
1/2
1/2
t = 12 yields the self-adjoint single-step
transfer matrix TZ4 = Msp Ktime Msp on Hphys , where

P
N
Msp (U ) = exp − P ⊂Λs UFA (VP ) > 0 is the spatial Boltzmann weight and Ktime = e∈E(Λs ) KP
acts on each spatial link by convolution with the single-plaquette kernel
βF
βA
k(V ) = exp
Re Tr V + 2 | Tr V |2
N
N


9


=

X
λ

cλ (βF , βA ) χλ (V ),

(26)


Table 1: Certified Bakry–Émery adjoint-curvature rectification dichotomy (Theorem 3.1 and
Corollary 3.2) valid uniformly for all m ≥ 1 (m = 3 on D4 , m = 4 on Z4 ). All entries are certified
in artifacts/ym246_certified.json.
Optimal r∗

N

∗
βA
/βF

N λ̃∗min /m

Gain vs. Wilson
√
1
1
√ ≈ 0.088388348
2
2 ≈ 1.414214×
0.176776695 − √2 ≈ −0.70710678
8 2
∗
†
3 s /27 ≈ 0.083050079 0.249150237 [−0.84486, −0.84386] [1.1836, 1.1850]×†
4
0 (rigid)
0
−1
1.000000×
5
0 (rigid)
0
−1
1.000000×
6
0 (rigid)
0
−1
1.000000×
≥4
0 (rigid)
0
−1
1.000000×

∗
4D βF,BE
(vs. N 2 /48)

0.117851 (vs. 0.083333)
≥ 0.22193† (vs. 0.18750)
0.333333 (vs. 0.333333)
0.520833 (vs. 0.520833)
0.750000 (vs. 0.750000)
N 2 /48 (vs. N 2 /48)

†

For SU(3), λ̃∗3 = −0.8438605677 . . . (gain 1.185030×) is the exact analytical two-branch upper ceiling
∗
(conjectured exact optimum; Open Problem 1); global 2D Taylor–concave-corner B&B at rSU(3)
certifies
(∞)

3λmin (MC ) ≥ −0.844858 (certified gain ≥ 1.18363×, βF,BE ≥ 0.22193) and continuum root margin 3µmin − λ̃∗3 ≥
+0.0030439 (for SU(2), the certified continuum root margin is +0.0253638).

with c0 =

2
SU(N ) k(V ) dV > 0 and adjoint coefficient cadj (βF , βA ) = SU(N ) k(V )(| Tr V | − 1) dV .

R

R

Theorem 4.1 (Physical-Space Θ-Graph Breakdown on Z4 vs. Unconditional Site-RP on D4 ).
Fix any integer N ≥ 2.
1. Exact Z4 physical-space breakdown for βA < 0: At βF = 0, cadj (0, βA ) < 0 strictly
for every βA < 0; more generally, for every βF ≥ 0 there exists a nonempty open half-line
1
crit (β , N ) ≤ 0 (quantified via p = µ
2
βA < βA
F
N
SU(N ) (| Tr V | ≤ 2 ) > 0 and explicitly certified
in Table 2 for N = 2, 3) on which cadj (βF , βA ) < 0. Whenever cadj (βF , βA ) < 0, there exists
an explicit local 7-link gauge-invariant Θ-graph observable ΦΘ ∈ Hphys with exact norm
∥ΦΘ ∥2L2 (Hphys ) =

4N 2
> 4
N2 − 1

(27)

such that:
(a) On every finite spatial torus Λs = (Z/LZ)3 (L ≥ 2), the gauge-invariant state ΨΘ :=
−1/2
Msp ΦΘ ∈ Hphys has strictly negative transfer-matrix Rayleigh quotient:
⟨ΨΘ , TZ4 ΨΘ ⟩Hphys =

4N 2
N2 − 1


cadj (βF , βA )
N2 − 1

7

c0 (βF , βA )

|E(Λs )|−7

< 0.

(28)

Hence TZ4 has strictly negative eigenvalues on the gauge-invariant physical Hilbert space
Hphys .
(b) On every 4D periodic torus Λs × (Z/2Lt Z) (L, Lt ≥ 2), the gauge-invariant two-slice
collar observable
Fcollar (U ) := ΦΘ (U |t=1 ) Msp (U |t=1 )−1 Wslab(1,2) (U )−1
supported in the positive half-space {1, . . . , Lt } strictly violates link-reflection positivity:
Θlink (Fcollar ) Fcollar per, 2Lt
Zopen, 2Lt −2
4N 2
=
· 2
Zper, 2Lt
N −1


cadj
N2 − 1

7

c0

|E(Λs )|−7

< 0.

(29)

2. Unconditional arbitrary-sign site-RP and center-vortex positivity on 4D D4 : On
the periodic root lattice D4 /(2LZ4 ) (L ≥ 2), half-integer link reflections xk 7→ 2m + 1 − xk
P
do not preserve D4 (they reverse 3µ=0 xµ mod 2), whereas all four orthogonal pure-site
reflection families Θk,m : xk 7→ 2m − xk (k ∈ {0, 1, 2, 3}, m ∈ Z) preserve D4 and cross 0/96
10


elementary triangles at every vertex (while diagonal reflections xi ↔ xj cross 8/96 triangles).
Consequently, for every real inversion-invariant class function f (V ) = f (V ∗ )—including
the entire Bhanot–Creutz plane (βF , βA ) ∈ R2 and arbitrary negative higher-representation
couplings—the D4 Gibbs measure satisfies:
(a) Exact pure site-reflection positivity ⟨Θk,m (F ) F ⟩D4 ≥ 0 for all half-space observables F ,
and positive-semidefinite step-two transfer matrix T2 ⪰ 0 on Hphys ;
(b) Exact unit-ratio FILS chessboard orbits of size (2L)3 L = 8L4 = |V (D4 /(2LZ4 ))| for
every elementary triangle (one triangle per D4 site, compared with 4L4 /(16L4 ) = 1/4
plaquette per site under pure site reflections on Z4 /(2LZ4 ));
ZD4 (z) ≤ ZD4 (1), so that the vortex free
(c) Unconditional ’t Hooft center-vortex positivity

energy Fvortex (z) := − ln ZD4 (z)/ZD4 (1) ≥ 0 for every center twist z ∈ ZN and every
(βF , βA ) ∈ R2 .
βA

2

Proof. Proof of (1). At βF = 0, we have cadj (0, βA ) = SU(N ) e N 2 | Tr V | (| Tr V |2 − 1) dV . By
R
Schur orthogonality of the fundamental character, SU(N ) | Tr V |2 dV = 1, hence cadj (0, βA ) equals
R

βA

2

the Haar covariance CovHaar e N 2 | Tr V | , | Tr V |2 . Since | Tr V |2 is non-constant on SU(N ) and


βA

x 7→ e N 2 x is strictly decreasing for βA < 0, Chebyshev’s covariance inequality Cov(g(X), X) =
1
2 E[(g(X) − g(Y ))(X − Y )] < 0 proves cadj (0, βA ) < 0 for all N ≥ 2 and all βA < 0. For any βF > 0
and βA < 0, split SU(N ) into A := {| Tr V |2 ≤ 21 }, M := { 12 < | Tr V |2 ≤ 1} (where the integrand
is ≤ 0), and B := {| Tr V |2 > 1}. Since every SU(N ) (N ≥ 2) contains a traceless element (e.g.
diag(e2πij/N ) for odd N and diag(eiπ(2j+1)/N ) for even N ), the open set {| Tr V |2 < 12 } has strictly
positive Haar measure pN := µSU(N ) (A) > 0. On A, | Tr V |2 − 1 ≤ − 12 , βNF Re Tr V ≥ −βF , and
βA
βA
βA
βF
βA
2
2
2
| Tr V |2 ≥ 2N
2 ; on B, | Tr V | − 1 ≤ N − 1, N Re Tr V ≤ βF , and N 2 | Tr V | ≤ N 2 . Hence
N2
cadj (βF , βA ) ≤ −

βA
pN −βF βA2
e
e 2N + (N 2 − 1) eβF e N 2 < 0
2

2

for every βA < −2N 2 2βF + ln 2(NpN−1) , giving an explicit quantitative negative-cadj domain for
every βF ≥ 0 and N ≥ 2.
Now fix two adjacent spatial plaquettes P1 , P2 ⊂ Λs sharing a single edge e7 between vertices
u and v. Removing e7 leaves two edge-disjoint 3-link paths γ1 = (e1 , e2 , e3 ) and γ2 = (e4 , e5 , e6 )
dadj
from u to v, forming a 7-edge Θ-graph. Let {T a }a=1
(dadj = N 2 − 1) be an orthonormal basis
of su(N ) under (2), with real orthogonal adjoint matrices Rab (U ) := ⟨T a , U T b U ∗ ⟩F and totally
antisymmetric structure constants f abc := ⟨T a , [T b , T c ]⟩F . Define


dadj

ΦΘ (U ) :=

X

f a1 a2 a3 f b1 b2 b3 Ra1 b1 (W1 ) Ra2 b2 (W2 ) Ra3 b3 (W3 ),

(30)

a1 ,a2 ,a3 ,b1 ,b2 ,b3 =1

where W1 = Ue1 Ue2 Ue3 , W2 = Ue4 Ue5 Ue6 , and W3 = Ue7 . Under a local gauge transformation
Ux→y 7→ gx Ux→y gy∗ , we have R(Wi ) 7→ R(gu )R(Wi )R(gv )T ; because the Killing–Cartan 3-form
P
f abc = Tr((T a )∗ [T b , T c ]) is Ad-invariant, f a1 a2 a3 Ra1 c1 (gu )Ra2 c2 (gu )Ra3 c3 (gu ) = f c1 c2 c3 , so ΦΘ ∈
Hphys is strictly gauge-invariant and real-valued.
To compute ∥ΦΘ ∥22 , note that (W1 , W2 , W3 ) are three independent
Haar-distributed SU(N )
R
1
matrices (the 7 edges are distinct). By Schur orthogonality Rab (W )Ra′ b′ (W ) dW = dadj
δaa′ δbb′ ,


∥ΦΘ ∥22 =

dadj

2

1  X
(f abc )2  .

d3adj

a,b,c=1

From the Killing form B(T a , T d ) = −2N δ ad = − b,c f abc f dbc , we have a,b,c (f abc )2 = 2N dadj =
2N (N 2 − 1), yielding (27).R Next, by Peter–Weyl orthogonality on the irreducible adjoint reprec
sentation, (KP Rab )(U ) = k(U W ∗ )Rab (W ) dW = dadj
Rab (U ), while (KP 1)(U ) = c0 . Because
adj
P

11

P


R(W1 ) = R(Ue1 )R(Ue2 )R(Ue3 ) is a multilinear product across 3 distinct links (and R(W2 ) across
N
3 links, R(W3 ) across 1 link), Ktime = e∈E(Λs ) KP acts diagonally on ΦΘ with exact eigenvalue
|E(Λ )|−7

−1/2

(cadj /dadj )7 c0 s
. Setting ΨΘ = Msp ΦΘ ∈ Hphys gives ⟨ΨΘ , TZ4 ΨΘ ⟩ = ⟨ΦΘ , Ktime ΦΘ ⟩,
proving (28).
For (29), on Λs × (Z/2Lt Z) (Lt ≥ 2) the link reflection Θlink reflects time t 7→ 1 − t (mod 2Lt )
across t = 12 (and t = Lt + 12 ). The gauge-invariant observable Fcollar (U ) (where Wslab(1,2) > 0 is the
product of all timelike plaquette Boltzmann weights between t = 1 and t = 2) is supported strictly in
the positive half-space {1, . . . , Lt }, while Θlink (Fcollar ) is supported in {−Lt + 1, . . . , 0} and cancels
Msp (U |t=0 )Wslab(−1,0) (U ). Thus slices {0, 1} decouple completely from the remaining 2Lt − 2
slices, factoring the numerator into Zopen,2Lt −2 > 0 times the single-slab integral ⟨ΦΘ , Ktime ΦΘ ⟩,
proving (29).
P
Proof of (2). On D4 , if 3µ=0 xµ ≡ 0 (mod 2), then (2m + 1 − x0 ) + x1 + x2 + x3 ≡ 1 (mod 2)
(breaking D4 ), whereas (2m − x0 ) + x1 + x2 + x3 ≡ 0 (mod 2) (preserving D4 ). Every root
r ∈ Φ(D4 ) has coordinates in {−1, 0, 1}, and every elementary triangle (0, r1 , r2 ) (r1 · r2 = 1)
satisfies |r1,µ − r2,µ | ≤ 1, so it cannot have both r1,µ = +1 and r2,µ = −1. Thus 0/96 triangles
at the origin cross xk = 0 (whereas 8/96 cross x0 = x1 , e.g. r1 = (1, 0, 1, 0) and r2 = (0, 1, 1, 0)).
Because no triangle crosses any site hyperplane Hk,m = {xk = m}, for any real class function
f (V ) = f (V ∗ ) the Boltzmann weight factors as eS+ eS− with Θk,m (S+ ) = S− , immediately
giving site-RP ⟨Θk,m (F )F ⟩ ≥ 0 and T2 = T ∗ T ⪰ 0 on Hphys [15, 10]. Under the four sitereflection families Θk,m , an elementary triangle T0 spanning unit intervals in three coordinates
(say x0 , x1 , x2 ∈ [0, 1]) and fixed at an even fourth coordinate (x3 = 0) maps to distinct translates
spanning every unit cube [m0 , m0 + 1] × [m1 , m1 + 1] × [m2 , m2 + 1] (mj ∈ Z/2LZ) on every
even x3 -slice (L slices), generating an orbit Orbsite (T0 ) of size (2L)3 L = 8L4 = |V (D4 /(2LZ4 ))|.
Applying the Fröhlich–Israel–Lieb–Simon (FILS) chessboard inequality [10] iteratively across the
four orthogonal site-reflection families yields, for any single-triangle observable A(VT0 ) ≥ 0,
DY
T ∈S

A(VT )

E
D4

≤

D

Y

A(VT )

T ∈Orbsite (T0 )

E|S|/(8L4 )
D4

(S ⊆ Orbsite (T0 )).

(By contrast, a (0, 1)-plaquette on Z4 /(2LZ4 ) has pure site-reflection orbit size (2L)2 L2 = 4L4 =
1
4
4
4 |V (Z /(2LZ ))|.)
Finally, we prove ’t Hooft center-vortex positivity ZD4 (z) ≤ ZD4 (1) for every z ∈ ZN and
every real inversion-invariant class function f (V ) = f (V ∗ ) by an explicit topological coboundary
construction on D4 /(2LZ4 ). Define the antisymmetric Z-valued 1-cochain η supported solely
on links lying inside the reflection hyperplane H0,0 = {x0 = 0} by setting η(u → v) := +1 if
u0 = v0 = 0 and (u1 , v1 ) = (0, 1), η(u → v) := −1 if u0 = v0 = 0 and (u1 , v1 ) = (1, 0), and
η(u → v) := 0 otherwise. Its coboundary (δη)(u, v, w) := η(u, v) + η(v, w) + η(w, u) vanishes
identically on every triangle lying entirely inside H0,0 (any closed triangle in H0,0 crosses x1 : 0 → 1
and 1 → 0 equally often) and is supported exclusively on triangles in the two adjacent slabs
x0 ∈ {0, 1} and x0 ∈ {2L − 1, 0}. Define the half-space 2-cochain
(δη)(u, v, w), if u0 , v0 , w0 ∈ {0, 1},
0,
otherwise.

(

ω+ (u, v, w) :=

We verify three exact properties: (i) Closedness (Bianchi compatibility): on every elementary
3D tetrahedron K4 = {p0 , p1 , p2 , p3 } of D4 /(2LZ4 ), either all four vertices lie in {0, 1} (where
ω+ = δη so dω+ = δ 2 η = 0), or at least one vertex has x0 ∈
/ {0, 1}, in which case at most
one triangular face lies in {0, 1} and that face lies entirely in H0,0 or H0,1 (where ω+ = 0), so
dω+ = 0 on every tetrahedron; (ii) Topological nontriviality: consider the closed triangulated
(x0 , x1 )-torus S with vertices p(x0 , x1 ) := (x0 , x1 , (x0 + x1 ) mod 2, 0) (x0 , x1 ∈ Z/2LZ), where
each unit square splits into two positively oriented D4 triangles (px0 ,x1 , px0 +1,x1 , px0 +1,x1 +1 ) and
(px0 ,x1 , px0 +1,x1 +1 , px0 ,x1 +1 ). Only the single square (x0 , x1 ) = (0, 0) lies in {0, 1} and contains
12


crit (β , N ) and strictly negative 7-link Θ-graph
Table 2: Certified Z4 link-RP breakdown curves βA
F

2
cadj 7
eigenvalue prefactors N4N
for
SU(2)
(trapezoid
+ exact C 2 remainder) and SU(3) (exact
2 −1 N 2 −1
discrete Fourier orthogonality + degree-20 Taylor remainder).

N

βF

crit
Certified βA
(βF , N ) Witness βA Certified cadj at witness Θ-graph prefactor < 0

2
2
2
2
2

0
1/2
1
3/2
2

0 (exact)
[−0.12305, −0.12011]
[−0.45118, −0.44531]
[−0.90528, −0.90234]
[−1.42969, −1.41796]

−1/2
−1/2
−1
−3/2
−2

[−0.104277, −0.104179]
[−0.082474, −0.082365]
[−0.113162, −0.113024]
[−0.120680, −0.120508]
[−0.117973, −0.117760]

[−3.27, −3.24] × 10−10
[−6.33, −6.27] × 10−11
[−5.80, −5.74] × 10−10
[−9.10, −9.00] × 10−10
[−7.76, −7.65] × 10−10

3
3
3

0
0
1/2

0 (exact)
0 (exact)
<0

−1
−2
−2

−0.089850787157
−0.1479553720
−0.144866434

−1.014462 × 10−13
−3.33041 × 10−12
−2.87314 × 10−12

an edge with u0 = v0 = 0 and {u1 , v1 } = {0, 1}, namely the edge d → a from d = (0, 1, 1, 0) to
a = (0, 0, 0, 0) inside (a, c, d); hence ω+ (a, b, c) = 0, ω+ (a, c, d) = η(d, a) = −1, and every other
triangle on S has ω+ = 0, giving exact total flux −1 ̸= 0 for every L ≥ 2 (a genuine ’t Hooft center
twist z ∈ ZN ); (iii) Exact doubled-reflection coboundary identity: under θ := Θ0,0 : x0 7→ −x0
(mod 2L), every oriented triangle (u, v, w) in D4 /(2LZ4 ) satisfies
ω+ (u, v, w) + ω+ (θu, θv, θw) = (δη)(u, v, w).
Now split the triangles of D4 /(2LZ4 ) into T0 (inside x0 = 0), TL (inside x0 = L), T+ (inside 0 ≤
x0 ≤ L with a vertex in {1, . . . , L−1}), and T− = θ(T+ ). Because ω+ = 0 on T0 ∪TL , the boundary

P
1/2
1/2
weights M0 , ML > 0 are untwisted; setting W+ (z) := M0 ML exp T ∈T+ f (z ω+ (T ) VT ) and
R
defining the positive-semidefinite site-RP bilinear form ⟨F, G⟩RP := F (U ) G(θU ) dU (positive by
integrating interior links of T+ and T− conditioned on boundary links on H0,0 ∪ H0,L ), we obtain
⟨W+ (1), W+ (1)⟩RP = ZD4 (1), ⟨W+ (z), W+ (1)⟩RP = ZD4 (z), and—because f is real-valued—
⟨W+ (z), W+ (z)⟩RP =

Z

!

exp

X

f z

(δη)(T )

VT


dU = ZD4 (1),

T

where the last equality follows from the Haar-preserving change of variables Uxy 7→ z −η(x,y) Uxy
(valid in SU(N ) since z N = 1). Cauchy–Schwarz for ⟨·, ·⟩RP immediately gives ZD4 (z) ≤
ZD4 (1)1/2 ZD4 (1)1/2 = ZD4 (1), proving Fvortex (z) ≥ 0 unconditionally across all (βF , βA ) ∈ R2 .
Remark 4.2 (Honest comparison with Z4 site-RP). Pure site-reflection positivity also holds on
Z4 for βA < 0, ensuring TZ24 ⪰ 0. The sharp structural distinction established by Theorem 4.1
is twofold: (i) on Z4 , the canonical single-step transfer matrix TZ4 develops strictly negative
crit (β , N ), and pure
physical eigenvalues on Hphys (oscillating (−1)t ghost modes) across βA < βA
F
site reflections generate only a 1/4-density plaquette orbit; (ii) on D4 , half-integer link reflections
do not exist as lattice symmetries, while pure site reflections natively generate a full unit-ratio
8L4 chessboard orbit and preserve unconditional center-vortex positivity for all (βF , βA ) ∈ R2 .

5

Theorem 3: Exact All-N Free-Energy Sandwich and Rigorous
Large-N Bulk Transition Brackets

Set βF = 0 and βA = cN 2 (c ≥ 0), so the 4D pure adjoint (PSU(N )) action is
Sadj (U ) = c

X

| Tr VP |2 ,

1
ln ZΛadj
(c; N ),
L
L→∞ |V (ΛL )|

fΛadj (c; N ) := lim

P ∈P(Λ)

13

(31)


where ΛL is the 4D lattice Z4 or D4 in a box of side L (open and periodic boundary conditions
yield the same thermodynamic limit fΛadj (c; N ) at fixed N , because boundary plaquettes number
O(L3 ) and change ln Z by at most O(L3 cN 2 )). We now prove a non-asymptotic all-N free-energy
sandwich that establishes the 4D large-N bulk phase transition directly from elementary finite-N
Haar integration.
Lemma 5.1 (Exact U(1) Decoupling and All-N Schur–Weyl/RSK Ceiling). For every finite
lattice Λ, every N ≥ 2, and every c ∈ R, the pure adjoint partition function on SU(N ) equals that
adj,SU(N )
adj,U(N )
on U(N ) identically: ZΛ
(c; N ) = ZΛ
(c; N ). Moreover, for every N ≥ 2 and every
0 ≤ α < 1, the single-plaquette adjoint integral satisfies
adj
Z1pl
(α; N )

:=

Z

α| Tr V |2

e
SU(N )

dV =

Z

2

eα| Tr V | dV ≤

U(N )

1
.
1−α

(32)

Proof. The surjective homomorphism U(1) × SU(N ) → U(N ), (eiθ , V ) 7→ eiθ V , is an N -to-1 covering pushing forward product Haar measure to Haar measure on U(N ). Because | Tr(eiθP VP )|2 =
adj,U(N )
| Tr VP |2 is invariant under all U(1) link phases, integrating out the U(1) phases gives ZΛ
=
adj,SU(N )
ZΛ
identically.
Expanding the exponential by monotone convergence,
Z

2

U(N )

eα| Tr V | dV =

Z
∞
X
αk

k!
k=0

| Tr V |2k dV.

U(N )

By Schur–Weyl duality on (CN )⊗k , the character (Tr V )k decomposes into irreducible U(N )
P
characters as (Tr V )k = λ⊢k, ℓ(λ)≤N f λ sλ (V ), where f λ is the dimension of the Sk -irrep indexed
by λ [8]. By Schur orthogonality of sλ on U(N ) and the Robinson–Schensted–Knuth (RSK)
P
identity λ⊢k (f λ )2 = k!,
Z
U(N )

| Tr V |2k dV =

X

(f λ )2 ≤

λ⊢k
ℓ(λ)≤N

adj
Substituting into the power series gives Z1pl
(α; N ) ≤
0 ≤ α < 1.

X

(f λ )2 = k!.

λ⊢k

P∞

k=0 α

k = (1 − α)−1 for all N ≥ 2 and

Lemma 5.2 (Finite-N Weyl–Selberg Eigenvalue-Ball Haar Volume Bound). For every N ≥ 2
and every θ ∈ (0, π), let Bθ := {U ∈ U(N ) : max1≤j≤N |ϕj (U )| ≤ θ} be the operator-norm spectral
ball around IN . Then:
1. For any U1 , . . . , Um ∈ Bθ with mθ ≤ π2 , their product satisfies U1 · · · Um ∈ Bmθ and hence
N −2 | Tr(U1 · · · Um )|2 ≥ cos2 (mθ).
2. The Haar measure of Bθ satisfies the exact non-asymptotic lower bound


θN (sin θ)N (N −1) 2N
ln µU(N ) (Bθ ) ≥ LWS (N, θ) := ln
(2π)N N !

2 N −1

Y (j!)2 (j + 1)!

j=0

(N + j)!


,

(33)

with exact large-N limit limN →∞ N −2 LWS (N, θ) = ln( 21 sin θ).
Proof. For (1), write Ua = eXa with Xa ∈ u(N ) and ∥Xa ∥op = maxj |ϕj (Ua )| ≤ θ. Along
the real-analytic path γ(t) = W etX (t ∈ [0, 1]) in U(N ), Rellich’s theorem yields analytic
eigenbranches eiϕj (t) with orthonormal eigenvectors vj (t) satisfying γ(t)vj (t) = eiϕj (t) vj (t). Differentiating and taking inner product with γ(t)vj (t) gives iϕ̇j (t) = ⟨vj (t), γ(t)−1 γ̇(t)vj (t)⟩ =
⟨vj (t), Xvj (t)⟩, so |ϕ̇j (t)| ≤ ∥X∥op . Inducting over m factors yields maxj |ϕj (U1 · · · Um )| ≤ mθ,
whence N1 Re Tr(U1 · · · Um ) ≥ cos(mθ) ≥ 0 and N −2 | Tr(U1 · · · Um )|2 ≥ cos2 (mθ).
14


For (2), Weyl’s integration formula on U(N ) and the substitution ϕj = θtj (tj ∈ [−1, 1]) give
µU(N ) (Bθ ) =

θN
(2π)N N !

Z


Y

[−1,1]N 1≤j<k≤N

2 sin

θ|tj − tk |
2

2

dt1 · · · dtN .

θ|t −t |

θ|t −t |

Since j2 k ∈ [0, θ] and u 7→ sinu u is decreasing on (0, π], we have 2 sin j2 k ≥ (sin θ)|tj − tk |
pointwise on [−1, 1]N . Evaluating the remaining integral by Selberg’s exact formula [17, 9],
Z

Y

[−1,1]N 1≤j<k≤N

|tj − tk |2 dt1 · · · dtN = 2N

2

NY
−1

(j!)2 (j + 1)!
,
(N + j)!
j=0

−1
1 2
3 2
establishes (33). Applying Stirling’s formula N
j=0 ln(j!) = 2 N ln N − 4 N + O(N ln N ) and
P2N −1
9
3 2
2
2
j=N ln(j!) = 2 N ln N + (2 ln 2 − 4 )N + O(N ln N ) cancels both the N ln N terms and the
− 94 N 2 constants identically, leaving ln sin θ + ln 2 − 2 ln 2 = ln( 21 sin θ).

P

Theorem 5.3 (All-N Free-Energy Sandwich and Rigorous 4D Large-N Bulk Transition Brackets).
For every integer N ≥ 2:
1. Uniform-in-N disordered free-energy ceilings:
1
0 ≤
≤ 3 ln
1 − 2c
!
1
adj
0 ≤ fD4 (c; N ) ≤ 11 ln
1 − 32
11 c


fZadj
4 (c; N )


h

(34)

∀ c ∈ 0, 12 ,


h

(35)

∀ c ∈ 0, 11
32 .

11
Consequently, on [0, 21 ) for Z4 and [0, 32
) for D4 , the scaled free energy vanishes identically
adj
−2
in the large-N limit, limN →∞ N fΛ (c; N ) = 0, and by convexity the average plaquette
satisfies ⟨N −2 | Tr VP |2 ⟩Λ (c; N ) = O(N −2 ).

2. Non-asymptotic finite-N ordered lower bounds: For every N ≥ 2 and every c > 0,

fZadj
3
4 (c; N )
≥ sup
c 3 cos2 (2θ) + 3 cos2 (4θ) + 2 LWS (N, θ) ,
2
N
N
θ∈(0,π/8)

(36)

adj
fD
(c; N )
12
4
≥ sup
32c cos2 (3θ) + 2 LWS (N, θ) .
2
N
N
θ∈(0,π/6)

(37)


In particular, N −2 fΛadj (c; N ) > 0 strictly for all c > cWS
up (Λ; N ) listed in Table 3, with exact
WS
4
WS
large-N thresholds cup (Z ; ∞) ≤ 1.621289 and cup (D4 ; ∞) ≤ 1.197563.
(∞)

3. Rigorous non-analyticity of the large-N scaled free energy: Both f Λ (c) :=
(∞)

lim inf N →∞ N −2 fΛadj (c; N ) and f Λ (c) := lim supN →∞ N −2 fΛadj (c; N ) vanish identically
on [0, clow (Λ)) and are strictly positive for all c > cWS
up (Λ; ∞). Consequently, no real-analytic
(∞)

function on [0, cWS
up (Λ; ∞) + ε] can coincide with f Λ
limit must exhibit non-analyticity at a point
c∗Z4


∈

1
, 1.621289 ,
2


c∗D4

(∞)

or f Λ , and any subsequential large-N


∈

11
, 1.197563 .
32


(38)

Invoking the established large-N Gross–Witten–Wadia single-link rate function IGWW (m) =
1
1
1
4 − 2 ln(2(1 − m)) (m ∈ [ 2 , 1)) [11, 20] inside axial-gauge Jensen’s inequality sharpens the
upper endpoints to c∗Z4 ∈ [ 12 , 0.941911] and c∗D4 ∈ [ 11
32 , 0.712161].
15


Proof. Proof of (34) (Z4 spanning-tree peeling). On an open 4D box ΛL = {0, . . . , L − 1}4 , the
six plaquette orientations E(K4 ) partition into two edge-disjoint spanning trees of K4 :
T1 = {(0, 1), (1, 2), (2, 3)},
Applying Cauchy–Schwarz to ZΛadj
(c; N ) =
L
ZΛadj
(c; N ) ≤
L

Z

R

T2 = {(0, 2), (0, 3), (1, 3)}.

exp(cST1 ) exp(cST2 ) dU gives

e2cST1 (U ) dU

1/2 Z

e2cST2 (U ) dU

1/2

.

To evaluate e2cST1 (U ) dU exactly, integrate out link variables sequentially in reverse tree order:
(i) links in direction 3 appear only in (2, 3)-plaquettes; sweeping x2 = L − 1, L − 2, . . . , 1 peels every
adj
(2, 3)-plaquette one by one by Haar translation invariance, integrating each to Z1pl
(2c; N ); (ii) with
(2, 3) integrated out, links in direction 2 appear only in (1, 2)-plaquettes; sweeping x1 = L − 1, . . . , 1
adj
integrates every (1, 2)-plaquette to Z1pl
(2c; N ); (iii) finally, sweeping x0 = L − 1, . . . , 1 integrates
R

adj
every (0, 1)-plaquette to Z1pl
(2c; N ). Exactly the same sequential peeling applies to T2 (peeling
direction 1 via (1, 3), direction 3 via (0, 3), and direction 2 via (0, 2)). Each tree contains
3L4 + O(L3 ) plaquettes, so by Lemma 5.1 for 0 ≤ 2c < 1,


1
1
adj
(c; N ) ≤ 3 + O(L−1 ) ln Z1pl
ln ZΛadj
(2c; N ) ≤ 3 + O(L−1 ) ln
.
4
L
L
1 − 2c


Letting L → ∞ yields (34). The lower bound fΛadj ≥ 0 is immediate from Sadj ≥ 0. Convexity
f adj (c1 ;N )

2
−2 | Tr V |2 ⟩ ≤ Z4
of c 7→ fZadj
= O(N −2 ) for any
4 (c; N ) with derivative 6⟨| Tr VP | ⟩ yields ⟨N
P
6N 2 (c1 −c)

c < c1 < 12 .
Proof of (35) (D4 11-of-32 non-highest-root peeling). Equip D4 with the generic linear weight
w = (1000, 100, 10, 1), selecting the 12 positive roots Φ+ (D4 ) = {r ∈ Φ(D4 ) : w · r > 0}. Exactly 11
of the 12 positive roots—every d ∈ Φ+ (D4 ) except the unique highest root θ = (1, 1, 0, 0)—admit
r1 , r2 ∈ Φ+ (D4 ) with r2 = r1 +d (explicitly verified in Core.lean). Choosing one such triangle class
td = {0, r1 , r1 + d} for each of these 11 roots yields an 11-class family F0 out of the 32 translation
classes of D4 triangles. For every translated triangle x + td = {x, x + r1 , x + r1 + d} in an open D4
box ΛL , its designated edge epeel = {x+r1 , x+r1 +d} (of direction d) has strictly larger w-midpoint
than its other two edges {x, x + r1 } and {x, x + r1 + d} (since w · r1 > 0 and w · d > 0), and distinct
classes td ∈ F0 peel distinct link directions d. Ordering all triangles in F0 (ΛL ) by decreasing
w-midpoint of epeel , when a triangle T is reached, epeel (T ) cannot appear in any remaining triangle
T ′ (for if epeel (T ) were a non-peeled edge of T ′ , then w(mid(epeel (T ′ ))) > w(mid(epeel (T ))), so T ′
was already peeled!). Hence all triangles in F0 (ΛL ) integrate out sequentially and independently
adj
by Haar invariance to Z1pl
(α; N )|F0 (ΛL )| .
Now let G = W (B4 ) be the hyperoctahedral Weyl group of all 384 = 24 · 4! signed coordinate
permutations (which preserves D4 and contains W (D4 ) as an index-2 subgroup). Because W (B4 )
acts transitively on the 32 translation classes of D4 triangles, each of the 32 classes belongs to
exactly 384 · 11/32 = 132 images g · F0 (g ∈ W (B4 )). Thus
1 X 32
c
c
| Tr VT | =
384 g∈G 11
T ∈T (Λ )
X


2

L


X

| Tr VT |2 .

T ∈g·F0 (ΛL )

32
Applying Hölder’s inequality with uniform weights 1/384 and Lemma 5.1 for 0 ≤ 11
c < 1 yields


1
1
ln ZΛadj
(c; N ) ≤ 11 + O(L−1 ) ln
,
32
L
|V (ΛL )|
1 − 11
c
!

proving (35) as L → ∞.
16


Table 3: Certified all-N disordered ceilings clow (Λ) and finite-N Weyl–Selberg ordered lower-bound
4
thresholds cWS
up (Λ; N ) on 4D Z and 4D D4 (Theorem 5.3), together with exact rational witness
angles θ and large-N GWW-Jensen refinements.
N

clow (Z4 )

4
cWS
up (Z ; N )

Witness θZ4

clow (D4 )

cWS
up (D4 ; N )

Witness θD4

2
3
4
5
10
50
200
∞ (WS)
∞ (GWW)

1/2 = 0.50000
1/2 = 0.50000
1/2 = 0.50000
1/2 = 0.50000
1/2 = 0.50000
1/2 = 0.50000
1/2 = 0.50000
1/2 = 0.50000
1/2 = 0.50000

1.712268
1.668238
1.650279
1.641110
1.627194
1.621592
1.621306
1.621289
0.941911

653/5000
663/5000
667/5000
669/5000
84/625
337/2500
337/2500
337/2500
m = 9363/104

11/32 = 0.34375
11/32 = 0.34375
11/32 = 0.34375
11/32 = 0.34375
11/32 = 0.34375
11/32 = 0.34375
11/32 = 0.34375
11/32 = 0.34375
11/32 = 0.34375

1.265615
1.232670
1.219236
1.212378
1.201973
1.197788
1.197575
1.197563
0.712161

339/2500
687/5000
691/5000
347/2500
697/5000
349/2500
349/2500
349/2500
m = 9403/104

Proof of (36)–(37) and (38). By Lemma 5.1 we work on U(N ). On Z4 , fixing axial gauge
U0 = IN on an open box ΛL leaves 3 + O(L−1 ) spatial links per site, 3 timelike plaquettes
per site (each a product of 2 spatial links), and 3 spacelike plaquettes per site (each a product
of 4 spatial links). Restricting every spatial link to the spectral ball Bθ (θ ∈ (0, π/8)) and
applying Lemma 5.2 gives N −2 | Tr VP |2 ≥ cos2 (2θ) on timelike plaquettes and ≥ cos2 (4θ) on
spacelike plaquettes, with Haar volume µU(N ) (Bθ )3|V | , yielding (36). On D4 , restricting all 12
links per site to Bθ (θ ∈ (0, π/6)) gives N −2 | Tr VT |2 ≥ cos2 (3θ) on all 32 triangles per site,
yielding (37). Since a real-analytic function vanishing identically on [0, clow (Λ)) must vanish
everywhere, strict positivity for c > cWS
up (Λ; ∞) proves non-analyticity inside (38). Finally, to
derive the sharpened large-N upper brackets 0.941911 and 0.712161 rigorously at finite N without
limit interchange, let dνh,N (U ) = Z1 (h, N )−1 ehN Re Tr U dU (h > 1) on U(N ). By conjugation
invariance and Schur’s lemma, Eνh,N [U ] = mN (h)IN identically at every finite N ≥ 2, where
⊗k
mN (h) := N1 Eνh,N [Re Tr U ] = N12 ∂h ln Z1 (h, N ). For k independent links U1 , . . . , Uk ∼ νh,N
,
−2
2
−1
2
independence and Jensen’s inequality give E[N | Tr(U1 · · · Uk )| ] ≥ |N E[Tr(U1 · · · Uk )]| =
mN (h)2k at every finite N . By the Gibbs variational principle ln Z ≥ Eν [S] − DKL (ν∥Haar) with
exact single-link relative entropy DKL (νh,N ∥Haar) = hN 2 mN (h) − ln Z1 (h, N ), we obtain for every
finite N ≥ 2 and every fixed h > 1:

fZadj
ln Z1 (h, N ) 
4 (c; N )
4
8
−
3
hm
(h)
−
≥
3c
m
(h)
+
m
(h)
,
N
N
N
N2
N2
adj

fD
(c; N )
ln Z1 (h, N ) 
6
4
≥
32c
m
(h)
−
12
hm
(h)
−
,
N
N
N2
N2

in axial gauge on Z4 and with 12 independent links per site on D4 . Fixing a single h > 1
1
(namely h = 2(1−m
with m∗ = 0.9363 on Z4 and 0.9403 on D4 ) and letting N → ∞, the
∗)
Gross–Witten–Wadia theorem [11, 20] gives limN →∞ N −2 ln Z1 (h, N ) = h − 34 − 12 ln h (convex
1
and differentiable on (1, ∞)), so by Griffiths’s lemma limN →∞ mN (h) = 1 − 2h
= m∗ and
(∞)

hmN (h) − N −2 ln Z1 (h, N ) → IGWW (m∗ ) = 14 − 21 ln(2(1 − m∗ )), rigorously yielding f Z4 (c) > 0
(∞)

for c > 0.941911 and f D4 (c) > 0 for c > 0.712161.

6

Formal Verification, Reproducibility, and Open Problems

Every discrete, algebraic, and numerical component of Theorems 3.1–5.3 is independently machinechecked:
• Lean 4.36.0 (lean/Core.lean): 11/11 standalone Init-only theorems compile under
lean -DwarningAsError=true with 0 sorryAx and 0 Classical.choice (strictly within
17


{propext, Quot.sound}, with two theorems depending on zero axioms). They formalize: D4
24-root / 96-triangle zero-crossing (0/96 vs. 8/96 diagonal) and parity obstruction; the 11-of+
12 non-highest-root peelability
√ of Φ (D4 ) and 6 · 4 = 8 · 3 = 24; the exact SU(2) completingthe-square and AM–GM 2 identities; the exact SU(3) antipodal square and cubic strict
monotonicity 60P ′ (s) = (60s − 68)2 + 1916 > 0 plus bracket P (2.24) < 0 < P (2.25);
the universal inductive all-(N ≥ 4) traceless two-minus-one witness tracelessTwoM1; the
K4 = T1 ⊔ T2 decomposition and strict balancedness 2 rank(S) > |S| across all 62 nonempty
proper subsets of E(K4 ); and the Θ-graph norm identity 4N 2 = 4(N 2 − 1) + 4.
• Zero-float interval certification (src/certify_ym246.py): Passes an internal and
external Python AST audit enforcing zero floating-point literals, zero float calls, and
zero floating-point math imports (master_sha256: 2e95dd5542de6d55fde1a67ad2ce2f55
f17c17a05fe2c68a0135a3ed69e77611).
• Independent live test suite (tests/test_ym246.py): 6/6 pytest suites pass, including
finite-difference checks of HessSU(N )m for N = 2, 3, 4 and m = 3, 4, live gauge-invariance and
Casimir-norm verification of ΦΘ on random SU(2) and SU(3) links, exact 384-element W (B4 )
orbit uniformity (132 covers per class across all 32 classes), exhaustive verification of the
D4 /(4Z4 ) ’t Hooft center-vortex coboundary δη across all 4,096 triangles and 3,072 tetrahedra
(0 Bianchi defects, exact flux −1), and independent SciPy cross-checks of Tables 1–3.
Open problems. Three natural problems emerge directly from our results: (1) Prove analytically
(without 2D branch-and-bound) that the two 1D Cartan slices of Theorem 3.1(2) attain the global
∗
minimum of 3MC (V ) on SU(3) at rSU(3)
= s∗ /27. (2) Determine whether higher-representation
center-invariant terms such as Re Tr(V 2 ) break the N ≥ 4 Bakry–Émery rigidity barrier of
Theorem 3.1(3) (note that V42 = I4 removes the Tr V4 = 0 vanishing). (3) Upgrade the nonanalyticity proof of Theorem 5.3(3) to a rigorous proof of first-order latent heat discontinuity
∆⟨N −2 | Tr VP |2 ⟩ > 0 at c∗Z4 and c∗D4 for sufficiently large N by combining the K4 strictly-balanced
subgraph deficit 2 rank(S) > |S| with Biskup–Chayes chessboard estimates [5] beyond independentplaquette peeling.

References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX 1983/84, volume 1123 of Lecture Notes in Mathematics, pages 177–206. Springer,
1985.
[2] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov
Diffusion Operators, volume 348 of Grundlehren der mathematischen Wissenschaften. Springer,
2014.
[3] Gyan Bhanot. SU(3) lattice gauge theory in 4 dimensions with a modified Wilson action.
Physics Letters B, 108(4–5):337–340, 1982.
[4] Gyan Bhanot and Michael Creutz. Variant actions and phase structure in lattice gauge theory.
Physical Review D, 24(12):3212–3217, 1981.
[5] Marek Biskup and Lincoln Chayes. Rigorous analysis of discontinuous phase transitions via
mean-field bounds. Communications in Mathematical Physics, 238(1–2):53–93, 2003.
[6] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review
D, 26(10):2955–2963, 1982.

18


[7] Sourav Chatterjee. Yang–Mills for probabilists. In Probability and Analysis in Interacting
Physical Systems, volume 283 of Springer Proceedings in Mathematics & Statistics, pages
1–16. Springer, 2019.
[8] Persi Diaconis and Mehrdad Shahshahani. On the eigenvalues of random matrices. Journal
of Applied Probability, 31A:49–62, 1994.
[9] Peter J. Forrester and S. Ole Warnaar. The importance of the Selberg integral. Bulletin of
the American Mathematical Society, 45(4):489–534, 2008.
[10] Jürg Fröhlich, Robert Israel, Elliott H. Lieb, and Barry Simon. Phase transitions and reflection
positivity. I. General theory and long range lattice models. Communications in Mathematical
Physics, 62(1):1–34, 1978.
[11] David J. Gross and Edward Witten. Possible third-order phase transition in the large-N
lattice gauge theory. Physical Review D, 21(2):446–453, 1980.
[12] Alice Guionnet and Bogusław Zegarliński. Lectures on logarithmic Sobolev inequalities. In
Séminaire de Probabilités XXXVI, volume 1801 of Lecture Notes in Mathematics, pages 1–134.
Springer, 2003.
[13] Ian G. Halliday and Adam Schwimmer. The phase structure of SU(n)/Zn lattice gauge
theories. Physics Letters B, 101(5):327–331, 1981.
[14] Yuri M. Makeenko and Mikhail I. Polikarpov. Phase diagram of mixed lattice gauge theory
from the viewpoint of large N . Nuclear Physics B, 205(3):386–400, 1982.
[15] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[16] Erhard Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and
Statistical Mechanics, volume 159 of Lecture Notes in Physics. Springer, Berlin, 1982.
[17] Atle Selberg. Bemerkninger om et multipelt integral. Norsk Matematisk Tidsskrift, 26:71–78,
1944.
[18] Hao Shen, Rongchan Zhu, and Xiangchan Zhu. Large N factorization for Yang–Mills measures
on the lattice. Communications in Mathematical Physics, 394:953–1009, 2022.
[19] E. T. Tomboulis. Permanent confinement in four-dimensional non-Abelian lattice gauge
theory. Physical Review Letters, 50(12):885–888, 1983.
[20] Spenta R. Wadia. N = ∞ phase transition in a class of exactly soluble model lattice gauge
theories. Physics Letters B, 93(4):403–410, 1980.
[21] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
[22] Bogusław Zegarliński. Dobrushin uniqueness theorem and logarithmic Sobolev inequalities.
Journal of Functional Analysis, 105(1):77–111, 1992.

19
