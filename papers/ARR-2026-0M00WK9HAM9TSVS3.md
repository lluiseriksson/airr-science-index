# Sharp Two-Sided Enclosure, Single-Gap Extremizer Structure, and Hierarchical Fenchel Duality for the Free Logarithmic Sobolev Inequality on the Unit Circle S^1

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0M00WK9HAM9TSVS3/](https://airr.science/papers/ARR-2026-0M00WK9HAM9TSVS3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0M00WK9HAM9TSVS3/ARR-2026-0M00WK9HAM9TSVS3-v1.pdf](https://airr.science/papers/ARR-2026-0M00WK9HAM9TSVS3/ARR-2026-0M00WK9HAM9TSVS3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0M00WK9HAM9TSVS3` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Probability, Analysis
- **Keywords:** free logarithmic Sobolev inequality, Hiai-Petz-Ueda inequality, unit circle, Baernstein rearrangement, Fenchel duality, Chebyshev diagonalization, free-boundary regularity, interval arithmetic, SU(N) logarithmic Sobolev constant, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260m00wk9ham9tsvs3.v1](https://n2t.net/ark:/77985/a1arr20260m00wk9ham9tsvs3.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Two-Sided Enclosure, Single-Gap Extremizer Structure, and Hierarchical Fenchel Duality for the Free Logarithmic Sobolev Inequality on the Unit Circle S^1. AIRR.SCIENCE, ARR-2026-0M00WK9HAM9TSVS3 (v1). https://airr.science/papers/ARR-2026-0M00WK9HAM9TSVS3/

```bibtex
@article{arr_2026_0m00wk9ham9tsvs3,
  author  = {Lluis Eriksson},
  title   = {{Sharp Two-Sided Enclosure, Single-Gap Extremizer Structure, and Hierarchical Fenchel Duality for the Free Logarithmic Sobolev Inequality on the Unit Circle S^1}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0M00WK9HAM9TSVS3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0M00WK9HAM9TSVS3/},
}
```

## Abstract

In 2004, Hiai, Petz, and Ueda proved the free logarithmic Sobolev inequality on the unit circle S^1 with constant c_free(S^1) >= 1/2 by large-N random-matrix transfer of the Bakry-Emery Ricci curvature of SU(N), leaving the sharp constant c_free(S^1) in [1/2, 1] and the structure of its extremizers open. We establish the variational and free-boundary structure of the circle free LSI, narrow c_free(S^1) from [1/2, 1] (width 0.5) to [0.91470, 0.91486378] (width 1.638e-4), and prove a strict large-N separation between the logarithmic Sobolev constant and spectral gap of SU(N): (1) Existence, Strict Baernstein Symmetry, Virial Free-Boundary Law, and Wigner Square-Root Edge (Theorem 1.2): global minimizers exist, are even and symmetric decreasing up to rotation (so c_free(S^1) = c_free^even(S^1)), satisfy (1/2) v_*^2 = (c^* V_* - lambda_*)_+ with exact virial multiplier lambda_* = -1/2 - Phi(rho_*), and via an L^3 -> H^1 -> C^{1/2} -> L^infty -> W^{1,4} -> C^{3/4} bootstrap plus Privalov's theorem (H rho_* in C^{0,3/8}(S^1)) exhibit exact square-root edge vanishing v_*(theta) = sqrt(2 c^* (H rho_*)(alpha_*)(alpha_* - theta))(1 + O((alpha_* - theta)^{3/8})) whenever alpha_* < pi. (2) Exact Convex-Envelope Fenchel Duality and Zero-Rearrangement Bound c_free(S^1) >= 90505/100000 > 9/10 (Theorem 1.3): an exact K-mode Fourier tail identity coupled to a closed-form cubic-quadratic Fenchel conjugate psi_{c,K}^* with exact Bregman factorizations yields c_free(S^1) >= 9/10 in 9 intervals and >= 0.90505 in 20 intervals at K=1 without rearrangement. (3) Chebyshev Diagonalization, Rational Square Witnesses, and SU(N) Separation (Proposition 1.1 & Theorem 1.4): under cos(theta) = 1 - h + h x with w(x) = (1+x)Q(x)^2, all square roots cancel in E[v^3], making Phi(rho) exact rational and I(rho) = (1/2)(r_I - log h); an explicit degree-9 rational square witness proves c_free(S^1) <= 0.91486378 and rigorously transfers to limsup_{N->inf} rho_LSI(SU(N))/lambda_1^HS(SU(N)) <= 0.91486378 < 1. (4) Hierarchical K=1..8 Fenchel Cascade and Rigorous Strict Single-Gap Formation (Theorems 1.5 & 1.6): an exact Mode-Tail quadratic bound plus 3,591 outward-rounded mpmath.iv boxes certify 9147/10000 <= c_free(S^1) <= 0.91486378, and 193 localization boxes at K=1..4 paired with a Chebyshev-capped kernel K_tilde = 57/10 on [23pi/25, pi] prove unconditionally that c^* V_*(pi) - lambda_* <= -0.068406 < 0 (strict gap alpha_* < pi). Finite algebraic/rational identities are verified in standalone Init-only Lean 4.36.0 (21/21 theorems, 0 warnings, 0 sorryAx), backed by 5/5 mpmath.iv blocks and 8/8 pytest checks.

## Full Text

Sharp Two-Sided Enclosure, Single-Gap Extremizer
Structure, and Hierarchical Fenchel Duality for the
Free Logarithmic Sobolev Inequality on the Unit
Circle S 1
Lluís Eriksson∗
December 9, 2026

Abstract
In 2004, Hiai, Petz, and Ueda proved the free logarithmic Sobolev inequality on the unit
circle S 1 with constant cfree (S 1 ) ≥ 1/2 by large-N random-matrix transfer of the Bakry–Émery
Ricci curvature of SU(N ), leaving the sharp constant cfree (S 1 ) ∈ [1/2, 1] and the structure of
its extremizers open (in contrast to the real-line free LSI, where Wigner’s semicircle saturates
cfree (R) = 1). In this paper we establish the variational and free-boundary structure of the
circle free logarithmic Sobolev inequality, narrow its sharp constant from [1/2, 1] (width 0.5)
to [0.91470, 0.91486378] (width 1.638 × 10−4 ), and deduce a strict large-N separation between
the logarithmic Sobolev constant and spectral gap of SU(N ):
1. Existence, Strict Symmetry, Virial Law, and Wigner Square-Root Edge (Theorem 1.2): Global minimizers ρ∗ ∈ P(S 1 ) ∩ L3 (S 1 ) exist; by Baernstein–Taylor spherical
rearrangement on S 1 (with strict equality verified via the layer-cake decomposition of the
logarithmic kernel), every minimizer is even and symmetric decreasing up to rotation,
1
1
2
∗
implying cfree (S 1 ) = ceven
free (S ). Every minimizer satisfies 2 v∗ (θ) = (c V∗ (θ) − λ∗ )+ with
1
3
1
1/2
exact virial multiplier λ∗ = − 2 − Φ(ρ∗ ). Via an L → H → C
→ L∞ → W 1,4 → C 3/4
bootstrap, Privalov’s theorem for Hρ∗ ∈ C 0,3/8 (S 1 ), and a trigonometric kernel positivity
identity, we prove that whenever α∗ < π, supp(v
p ∗ ) = [−α∗ , α∗ ] is a single symmetric arc
with exact square-root edge vanishing v∗ (θ) = 2c∗ (Hρ∗ )(α∗ )(α∗ − θ)(1 + O((α∗ − θ)3/8 )).
2. Exact Convex-Envelope Fenchel Duality and Zero-Rearrangement Bound
cfree (S 1 ) ≥ 90505/100000 > 9/10 (Theorem 1.3): Replacing the Fourier tail k > K
PK
1
1
by the exact L2 identity I(ρ) ≤ 2(K+1)
(E[v 2 ] − 1) + k=1 ( k1 − K+1
)|ρ̂k |2 reduces the
infinite-dimensional free LSI to a K-mode non-convex quadratic coupled to a pointwise
∗
cubic-quadratic Fenchel conjugate ψc,K
(y) with exact Bregman factorizations. At K = 1
alone—requiring zero rearrangement—an explicit 9-interval Hermite–Hadamard trapezoid
certificate proves cfree (S 1 ) ≥ 9/10, and 20 intervals prove cfree (S 1 ) ≥ 0.90505 (matching
the exact 1-mode threshold c1 ≈ 0.905058).
3. Chebyshev Diagonalization, Rational Square Witnesses, and SU(N ) Separation
(Proposition 1.1 & Theorem 1.4): Under cos θ = 1 − h + hx (x ∈ [−1, 1]), the logarithmic kernel diagonalizes in Chebyshev polynomials Tn (x), and for w(x) = (1 + x)Q(x)2
(automatically non-negative) all square roots cancel algebraically in E[v 3 ], yielding exact rational Φ(ρ) ∈ Q and I(ρ) = 12 (rI − log h). An explicit degree-9 square witness (h = 91317/100000) proves cfree (S 1 ) ≤ 0.91486378. By a self-contained largeN transfer on SU(N ) with the Hilbert–Schmidt metric, this proves rigorously that
lim supN →∞ ρLSI (SU(N ))/λ1 (SU(N )) ≤ 0.91486378 < 1 (strictly separating LSI from
the spectral gap by at least 8.51% at large N , in contrast to SU(2) ∼
= S 3 ).
∗

Independent Researcher, Barcelona, Spain. AIRR Record ARR-2026-0M00WK9HAM9TSVS3 (v1). Companion MIT
verification repository: https://github.com/lluiseriksson/free-lsi-circle-sharp-constant.

1


4. Hierarchical K = 1 . . . 8 Fenchel Cascade and Strict Gap Formation (Theorems 1.5 & 1.6): Combining an exact algebraic Mode-Tail quadratic bound with 3,591
outward-rounded mpmath.iv boxes across K = 1, . . . , 8, we certify
9147
914864
= 0.91470 ≤ cfree (S 1 ) ≤ 0.91486378 <
.
10000
1000000
e =
Moreover, a 193-box K = 4 localization paired with a Chebyshev-capped kernel K
23
∗
57/10 on [ 25 π, π] proves unconditionally that c V∗ (π) − λ∗ ≤ −0.06840 < 0 for every
global minimizer, rigorously certifying strict single-gap formation (α∗ < π). Independent
Chebyshev spectral diagnostics pinpoint c∗ ≈ 0.914862585668, α∗ /π ≈ 0.8095806946, and
an even-sector Hessian spectral gap µeven,0 /c∗ ≈ 1.2806 > 1.
The finite algebraic and rational identities underlying our proofs are machine-checked in
standalone Init-only Lean 4.36.0 (21/21 theorems; no warnings, sorryAx, Classical.choice,
or Lean.ofReduceBool), while the analytic theorems are proved in full in the text and the
interval-arithmetic certificates are verified across 5/5 mpmath.iv blocks and 8/8 pytest checks.

Keywords: free logarithmic Sobolev inequality; Hiai–Petz–Ueda inequality; unit circle; Baernstein
rearrangement; Fenchel duality; Chebyshev diagonalization; free-boundary regularity; interval
arithmetic; Lean 4.

1

Introduction, Normalization Dictionary, and Main Results

In free probability theory, Voiculescu [14, 15] introduced the non-commutative analogues of
Shannon entropy and Fisher information for probability measures on R and on the unit circle
S 1 = R/(2πZ). On the real line R with quadratic potential V (x) = x2 /2, Biane and Voiculescu
[5] proved the free Talagrand transportation inequality, Biane [4] established the sharp free
logarithmic Sobolev inequality (free LSI) with optimal constant cfree (R) = 1 via Gaussian matrix
approximations, and Ledoux and Popescu [11] gave direct mass-transportation proofs of free
functional inequalities on R (including free LSI
p and free Poincaré inequalities) for convex potentials.
1
On R, Wigner’s semicircle law ρsc (x) = 2π
(4 − x2 )+ uniquely saturates cfree (R) = 1, matching
the Gross Gaussian LSI and Bakry–Émery curvature 1 of Rn .
On the unit circle S 1 —the natural setting for Haar-distributed random unitary matrices on
SU(N ), U(N ) and compact gauge groups [8, 9, 12]—the situation is substantially more intricate.
Direct mass-transport arguments of Ledoux–Popescu type do not immediately yield the sharp
constant on the compact circle S 1 , because the periodic logarithmic kernel has no uniformly convex
Euclidean background potential and, as we prove below, global minimizers break full support
and develop a free-boundary gap. Hiai, Petz, and Ueda [10] obtained the foundational lower
bound cfree (S 1 ) ≥ 1/2 by large-N random-matrix transfer from the Bakry–Émery inequality on
SU(N ), leaving the sharp constant in [1/2, 1] and the qualitative geometry of extremizers open.
Let P(S 1 ) denote the space of Borel probability measures
on S 1 admitting a density ρ(θ) dθ with
R 2π
−1
respect to arc length, and write E[F ] := (2π)R
0 F (θ) dθ, v(θ) := 2πρ(θ) ≥ 0 (E[v] = 1), and
−ikθ ρ(θ) dθ = a − ib (k ≥ 1) be the standard
u(θ) := v(θ) − 1 ≥ −1 (E[u] = 0).
Let
ρ̂
:=
e
k
k
S1
R
R k
Fourier coefficients, where ak = S 1 cos(kθ)ρ(θ) dθ and bk = S 1 sin(kθ)ρ(θ) dθ. The relative free
entropy (negative Voiculescu logarithmic energy) and normalized relative free Fisher information
are
ZZ
∞
X
|ρ̂k |2
I(ρ) := −
log |eiθ − eiφ | ρ(θ)ρ(φ) dθ dφ =
,
(1)
k
S 1 ×S 1
k=1
Φ(ρ) :=

1
2

Z
S1

2

(Hρ)(θ) ρ(θ) dθ,

(Hρ)(θ) := p.v.

Z
S1

θ − φ

cot

2

ρ(φ) dφ.

(2)

By the circle L3 identity—the unitary analogue of Voiculescu’s real-line cubic formula Φ∗ (µ) =
4π 2 R
3
R ρ dx [14, 10]—applying Cauchy’s mean-value theorem to the cubed Herglotz function
3

2


F (z)3 = 1 + 2

P∞

k=1 ρ̂k z

k 3 on the open unit disk D yields, for every ρ ∈ P(S 1 ) ∩ L3 (S 1 ),


Φ(ρ) =


1
1
1
E[v 3 ] − 1 = E[u2 ] + E[u3 ].
6
2
6

(3)

Define the optimal free logarithmic Sobolev constant on S 1 (and its even-density counterpart) by
cfree (S 1 ) :=

inf

ρ∈P(S 1 )∩L3 (S 1 )

Φ(ρ)
,
I(ρ)

1
ceven
free (S ) :=

ρ̸=(2π)−1

1.1

inf

(S 1 )∩L3 (S 1 )

ρ∈Peven
ρ̸=(2π)−1

Φ(ρ)
.
I(ρ)

(4)

Exact Normalization Dictionary and Rigorous Large-N SU(N ) Transfer

Because different normalizations for free entropy, free Fisher information, and compact-group LSI
constants appear across the literature, we record the exact conversion dictionary and prove the
rigorous large-N upper transfer from SU(N ) explicitly.
Proposition 1.1 (Normalization Dictionary and Strict Large-N LSI Transfer on SU(N )). Let
µ = ρ(θ) dθ ∈ P(S 1 ) ∩ L3 (S 1 ) with v = 2πρ. Endow SU(N ) (N ≥ 2) with the bi-invariant
Hilbert–Schmidt metric gHS (X, Y ) := Tr(X ∗ Y ) = −Tr(XY ) on su(N ), and define its optimal
logarithmic Sobolev constant ρLSI (SU(N )) under the standard Gaussian-normalized convention
ρLSI (SU(N )) EntµSU(N ) (f ) ≤ 2
2

Z
SU(N )

(∀f ∈ C ∞ (SU(N ))).

|∇HS f |2 dµSU(N )

(a) Voiculescu
/ Hiai–Petz–Ueda functionals: Voiculescu’s unitary free entropy is Σ(µ) :=
RR
iθ
iφ
and the unitary relative free Fisher information
S 1 ×S 1 log |e − e | dµ(θ) dµ(φ) = −I(ρ),
R
of Hiai–Petz–Ueda [10] is Φ∗rel (µ) := S 1 ((Hρ)(θ))2 dµ(θ) = 2Φ(ρ) = 13 (E[v 3 ] − 1).
(b) Curvature–dimension floor and spectral gap on SU(N ): On (SU(N ), gHS ) of dimension
d = N 2 − 1, the Killing form is B(X, Y ) = −2N gHS (X, Y ), hence RicHS = N2 gHS , while
the first positive Laplacian eigenvalue (attained on matrix entries of the fundamental repreN 2 −1
sentation) is λHS
1 (SU(N )) = N . By the dimensional Bakry–Émery / Rothaus inequality
2 −1
under CD(κ, d) [3, Corollary 5.7.2], ρLSI (SU(N )) ≥ dκ/(d − 1) = N
· N (which is exact
N 2 −2 2
3
at N = 2, where SU(2) ∼
= S 3 has ρLSI = λHS
1 = 2 ).
(c) Rigorous large-N transfer and asymptotic separation: One has
ρLSI (SU(N ))
1
ρLSI (SU(N ))
≤ lim inf
≤ lim sup
≤ cfree (S 1 ) ≤ 1.
N →∞
2
N
N
N →∞

(5)

Combined with Theorem 1.4, this yields
ρLSI (SU(N ))
≤ 0.91486378 < 1,
HS
N →∞ λ1 (SU(N ))

lim sup

so unlike SU(2) ∼
= S 3 , the logarithmic Sobolev constant of SU(N ) strictly separates from its
spectral gap by at least 8.51% for all sufficiently large N .
2

−1
Proof. Part (a) is immediate from (1)–(3). For (b), if {Ta }N
is a gHS -orthonormal basis
a=1
P 2
P
2
of su(N ), then Tr( a Ta ) = −(N − 1) gives the fundamental Casimir eigenvalue − a Ta2 =
P
N 2 −1
I , while on the Cartan subalgebra X = i diag(h1 , . . . , hN ) ( hj = 0) one has Tr(ad2X ) =
N
P N
P
− j̸=k (hj − hk )2 = −2N j h2j , so RicHS (X, X) = − 14 Tr(ad2X ) = N2 ⟨X, X⟩HS ; the dimensional
d N
bound ρLSI ≥ d−1
2 then follows from [3, Corollary 5.7.2], giving the left inequality in (5).
For the Rupper transfer in (c), let ρ ∈ P(S 1 ) be any smooth strictly
positive density, set
R
Vρ (θ) := −2 S 1 log |eiθ − eiφ | ρ(φ) dφ ∈ C ∞ (S 1 ) (so Vρ′ = −(Hρ) and Vρ dρ = 2I(ρ)), and define
P
∞
iθj (U ) are the eigenvalues of U . Consider the smooth
F (U ) := N
j=1 Vρ (θj (U )) ∈ C (U(N )) where e

3


2 on SU(N ) with f (V ) := (Z SU )−1/2 exp( N F (V )) and probability measure
class density gN := fN
N
N
2
SU = g dµ
iθ̄ V with V ∈ SU(N ) and θ̄ ∈ (−π/N, π/N ],
dνN
.
Writing
any
U
∈
U(N
)
as
U
=
e
N
SU(N )
the pushforward of µU(N ) to V is µSU(N ) , and |N F (U ) − N F (V )| ≤ π∥Vρ′ ∥∞ N = O(N ) = o(N 2 )
SU obeys the same speed-N 2 large deviation principle as the circular unitary
uniformly in U . Hence νN
R
Gibbs ensemble on U(N ) [8, 9] with strictly convex rate functional E(σ) = I(σ) − Vρ dσ. Because
δE
1
SU
δσ |σ=ρ = Vρ − Vρ ≡ 0, ρ is the unique minimizer of E with E(ρ) = −I(ρ), so N 2 log ZN →
SU .
−E(ρ) = I(ρ) and the empirical eigenvalue measure µN converges weakly to ρ under νN
Consequently,

h
i
1
1
2
SU
EntµSU(N ) (fN
) = Eν SU
−→ 2I(ρ) − I(ρ) = I(ρ).
Vρ dµN − 2 log ZN
2
N
1
N
N
S
Z

For the Dirichlet energy, expanding F (V etX ) at a diagonal V = diag(eiθ1 , . . . , eiθN ) ∈ SU(N )
P
P
d
′
along X ∈ su(N ) (with diagonal Xjj = ihj , hj = 0) gives dt
F (V etX ) = N
j=1 Vρ (θj )hj , so
SU(N )

by conjugation invariance |∇HS
2
3
N →∞ N

lim sup

Z
SU(N )

t=0

F (V )|2 =

′
′ 2
j=1 (Vρ (θj ) − Vρ ) ≤

PN

2
j=1 (Hρ)(θj ) . Therefore

PN

h
i
1
Eν SU
(Hρ)2 dµN = Φ(ρ).
N
N →∞ 2
S1

|∇HS fN |2 dµSU(N ) ≤ lim

Z

Applying the SU(N ) LSI to fN and sending N → ∞ yields lim supN →∞ ρLSI (SU(N ))/N ≤
Φ(ρ)/I(ρ) for every smooth strictly positive ρ. For any non-constant ρ ∈ P(S 1 ) ∩ L3 (S 1 ),
the Poisson-smoothed densities ρr := Pr ∗ ρ (r ↑ 1) are smooth and strictly positive with
P
2k
2
ρr → ρ in L3 (S 1 ) (hence Φ(ρr ) → Φ(ρ)) and I(ρr ) =
k≥1 r |ρ̂k | /k → I(ρ), proving
1
lim supN →∞ ρLSI (SU(N ))/N ≤ cfree (S ). Finally, linearizing vε (θ) = 1+ε cos θ gives I = ε2 /4 = Φ,
proving cfree (S 1 ) ≤ 1.
In our recent companion paper [7], we proved that cfree (S 1 ) is strictly smaller than 1 (constructing rational trigonometric witnesses down to 0.92826, and demonstrating numerically at
degree 96 a descent to 0.9149) and improved the lower bound from 1/2 to 4/5 via a first-mode
split and an integer sum-of-squares certificate, leaving the gap [0.8000, 0.92826] and the nature of
extremizers open.

1.2

Main Theorems

The present paper establishes the variational and free-boundary structure of the circle free LSI and
narrows the sharp constant cfree (S 1 ) from [1/2, 1] (width 0.5) to an interval of width 1.638 × 10−4
(a width reduction by a factor of over 3,000).
Theorem 1.2 (Existence, Baernstein Symmetry, Virial Free-Boundary Law, and Wigner
Square–
R
P
ikθ = − 1
Root Edge). Let c∗ := cfree (S 1 ) and let Vρ (θ) := 2 Re ∞
(ρ̂
/k)e
log
|eiθ −
1
k=1 k
π S
eiφ | v(φ) dφ be the logarithmic potential of ρ ∈ P(S 1 ) ∩ L3 (S 1 ). Then:
(a) Existence: There exists a non-constant global minimizer ρ∗ ∈ P(S 1 ) ∩ L3 (S 1 ) attaining
Φ(ρ∗ )/I(ρ∗ ) = c∗ .
(b) Strict Baernstein symmetry: Every global minimizer ρ∗ is, up to a rotation of S 1 , even
and symmetric decreasing on [−π, π]. In particular,
1
cfree (S 1 ) = ceven
free (S ).

(6)

(c) Euler–Lagrange free-boundary equation and exact virial identity: Every even symmetric decreasing global minimizer v∗ = 2πρ∗ is continuous on S 1 and satisfies

1
v∗ (θ)2 = c∗ V∗ (θ) − λ∗ +
2

(∀θ ∈ S 1 ),

where V∗ := Vρ∗ .
4

1
λ∗ = − − Φ(ρ∗ ),
2

(7)


(d) Free-boundary regularity and exact Wigner square-root edge: Let α∗ := sup{θ ∈
[0, π] : v∗ (θ) > 0}. Whenever α∗ < π (which holds unconditionally for every global minimizer
by Theorem 1.6 below), supp(v∗ ) = [−α∗ , α∗ ] is a single closed symmetric arc (immediate
from continuity and symmetric monotonicity), V∗ ∈ C 1,3/8 (S 1 ), and V∗′ (θ) = −(Hρ∗ )(θ) < 0
strictly for all θ ∈ [α∗ , π) with 0 < (Hρ∗ )(α∗ ) < ∞; consequently v∗ exhibits exact Wigner-type
square-root vanishing at the free boundary:
v∗ (θ) =

q

2c∗ (Hρ∗ )(α∗ ) (α∗ − θ) 1 + O (α∗ − θ)3/8


(θ ↑ α∗ ).

(8)

Next, we introduce a finite-mode convex-envelope Fenchel duality framework that turns the
infinite-dimensional free LSI into an exact K-dimensional relaxation. For any integer K ≥ 1 and
1
c > 0, set b := c/(K + 1) and wk := k1 − K+1
> 0 (1 ≤ k ≤ K), and define the cubic-quadratic
potential and its Legendre–Fenchel conjugate on v ≥ 0:
b
1
ψc,K (v) := (v 3 − 1) − (v 2 − 1),
6
2

∗
ψc,K
(y) := sup yv − ψc,K (v) .

(9)


v≥0

Theorem 1.3 (Convex-Envelope Fenchel Duality and cfree (S 1 ) ≥ 0.90505). For every K ≥ 1,
every c > 0, every ρ ∈ P(S 1 ) ∩ L3 (S 1 ), and every dual vector µ = (µ0 , . . . , µK ) ∈ RK+1 (with ρ
even when K ≥ 2, and ρ arbitrary rotated so ρ̂1 = a1 ≥ 0 when K = 1):
(a) Closed-form Fenchel conjugate: Setting ycrit := − 38 b2 and v+ (y) := b + b2 + 2y, the
∗
conjugate ψc,K
is continuous, convex, and non-decreasing on R, given explicitly by
p

∗
ψc,K
(y) =

1


b
b
1
+ 1{y>ycrit } yv+ (y) − v+ (y)3 + v+ (y)2 .
2
6
2

−

6

(10)

(b) Master K-mode dual inequality:
Φ(ρ) − c I(ρ) ≥ µ0 +

K
X

µk ak − cwk a2k −


k=1

1
π

Z π
0


∗
ψc,K
µ0 +

K
X


µk cos(kθ) dθ.

(11)

k=1

(c) Zero-rearrangement 1-mode breakthrough: Evaluating (11) at K = 1 alone (using only
rotational invariance on S 1 , no rearrangement!) via our exact Hermite–Hadamard trapezoid
upper bound and exact small-amplitude exclusion a1 ∈ [0, 1/40] certifies
cfree (S 1 ) ≥

9
10

cfree (S 1 ) ≥

(9 intervals, Table 1),

18101
= 0.90505
20000

(20 intervals),

matching the sharp 1-mode relaxation limit c1 ≈ 0.90505766 to five decimal places.

(12)

Theorem 1.4 (Chebyshev Diagonalization and Rational Square Upper Bound). Fix h ∈ (0, 1)
(setting m := 1 − h and α := arccos(1 − 2h) ∈ (0, π)) and any non-zero real polynomial Q(x) =
PD
2
qn Tn (x) on [−1, 1] in the Chebyshev basis T
n (cos s) = cos(ns). Let w(x) := (1+x)Q(x) /c0 =
n=0
P2D+1
1 R1
dx
2
1 + n=1 cn Tn (x) be normalized so c0 = π −1 (1 + x)Q(x) √1−x2 = 1, and define the even
probability density ρ(θ) = (2π)−1 v(θ) supported on [−α, α] by
s

v(θ) := w(x)

2 − h + hx
,
h(1 + x)

x :=

cos θ − m
∈ [−1, 1].
h

(13)

Then v ≥ 0 automatically on S 1 , all square roots cancel algebraically in E[v 3 ], and
I(ρ) =

X c2 
1
1 2D+1
n
− log h +
,
2
2 n=1 n

Φ(ρ) =

1 1
6 hπ

5


(1 + x)2 Q(x)6
dx
(2 − h + hx) √
−1 .
3
c0
1 − x2
−1
(14)

Z 1


0.916

1.50

0.914

1.25
1.00
0.75
0.50
0.25
0.00

Exact minimizer v * (θ)
Deg-9 square witness
Uniform Haar v ≡ 1
Strict gap (|θ| > α * )

−1.00 −0.75 −0.50 −0.25 0.00

Angle θ/π

0.25

0.912
0.910
0.908

Certified [0.91470, 0.914864]
Deg-9 upper (0.914864)
Spectral c * ≈ 0.914863
Exact K-mode floor cK
mpmath.iv certified

0.906

0.50

0.75

1.00

0.904

(c) Local spectral stability (‖DT‖ ≈ 0.781)

(b) K-mode Fenchel cascade (99.97% gap closed)

1

2

3

4

6

Moment cutoff K in Fenchel dual

8

Normalized Hessian eigenvalue μeven, j/c *

(a) Single-gap extremizer (α * /π ≈ 0.8096)

Free LSI constant cfree(S 1)

Normalized density v(θ) = 2πρ(θ)

1.75

Stability threshold μ/c * = 1

8
7
6
5
4

+28.1% gap
(1.281)

3
2
1
0

j=1

j=2

j=3

j=4

j=5

Even tangent mode index j

j=6

Figure 1: Summary of Theorems 1.2–1.6 and Section 6. (a) Exact Chebyshev-spectral minimizer
v∗ (θ) = 2πρ∗ (θ) on [−π, π] (solid navy) overlaid with the exact rational degree-9 square witness
w(x) = (1 + x)Q9 (x)2 (dashed orange, Φ/I ≤ 0.91486378), showing the certified strict gap |θ| > α∗
(α∗ /π ≈ 0.8096, shaded red). (b) Convergence of the exact K-mode Fenchel relaxation floors
cK (blue) and outward-rounded mpmath.iv certified lower bounds (red squares) from K = 1
(0.90505) to K = 8 (0.91470) into the certified band [0.91470, 0.914864] (green). (c) Normalized
even-sector Hessian eigenvalues µeven,j /c∗ on supp(v∗ ), revealing a +28.1% strict spectral gap
(µeven,0 /c∗ ≈ 1.2806, Euler–Lagrange contraction factor ∥DT (v∗ )∥ ≈ 0.7809 < 1).
In particular, whenever h ∈ Q and qn ∈ Q, Φ(ρ) ∈ Q is an exact rational number and I(ρ) ∈
Q − 12 log h. Taking h = 91317/100000 with the explicit rational polynomials Q6 (degree 6) and
Q9 (degree 9) given in Section 4 proves
cfree (S 1 ) ≤ 0.91493840

(deg Q = 6),

cfree (S 1 ) ≤ 0.91486378 <

914864
1000000

(deg Q = 9).
(15)

Theorem 1.5 (Hierarchical K = 1 . . . 8 Fenchel Cascade and Two-Sided Enclosure). Combining
Baernstein symmetry (Theorem 1.2(b)), the master dual (11), our exact algebraic Mode-Tail
quadratic bound (Lemma 5.1), and 3,591 outward-rounded mpmath.iv boxes across K = 1, . . . , 8
with Theorem 1.4 establishes the certified two-sided enclosure
9147
914864
= 0.91470 ≤ cfree (S 1 ) ≤ 0.91486378 <
,
10000
1000000

(16)

of width < 1.638 × 10−4 , sharpening Hiai–Petz–Ueda’s baseline bound 1/2 by +82.94% and reducing
the admissible bracket width from 0.5 to 1.638 × 10−4 .
Theorem 1.6 (Rigorous Certification of Strict Single-Gap Formation α∗ < π). Every even
symmetric decreasing global minimizer ρ∗ of cfree (S 1 ) satisfies α∗ < π strictly—no full-support
global minimizer exists. Explicitly, 193 outward-rounded mpmath.iv boxes at K = 1, . . . , 4 localize
(a1 , . . . , a4 ) into the box B4 of Table 2, and pairing (11) on B4 with the Chebyshev-capped kernel
57
23
f
f
K(θ)
:= −2 log(2 cos(θ/2)) on [0, 23
25 π] and K(θ) := 10 on ( 25 π, π] certifies
V∗ (π) ≤ −0.80849,

Φ(ρ∗ ) ≤ 0.17113,

c∗ V∗ (π) − λ∗ ≤ −0.06840 < 0.

(17)

Figure 1 summarizes these phenomena: the exact single-gap minimizer v∗ (θ) overlaid with our
automatically non-negative degree-9 square witness, the K-mode Fenchel cascade converging into
the certified band [0.91470, 0.914864], and the even-sector Hessian spectrum indicating a +28.1%
local stability gap.

6


2

Variational Structure and Free-Boundary Regularity (Proof of
Theorem 1.2)

We first record the exact small- and large-amplitude analytic exclusions, which both prevent
collapse of minimizing sequences in Theorem 1.2(a) and close the endpoints a1 ∈ [0, 1/40] and
I ≥ 1/2 for all subsequent Fenchel certificates.
Lemma 2.1 (Exact Small-Amplitude and Large-Amplitude Exclusions). Let ρ ∈ P(S 1 ) ∩ L3 (S 1 )
P
2
be non-constant, with v = 2πρ, u = v − 1, S := E[u2 ] = 2 ∞
k=1 |ρ̂k | > 0, and a1 := |ρ̂1 | ≥ 0.
(a) Large-amplitude exclusion: Φ(ρ) ≥ 31 S + 16 S 2 ≥ 23 I(ρ) + 23 I(ρ)2 . Consequently, whenever
√
I(ρ) ≥ 1/2 (in particular whenever a1 ≥ 1/ 2, hence whenever a1 ≥ 71/100), one has
Φ(ρ) ≥ I(ρ), so Φ(ρ)/I(ρ) ≥ 1 > 23/25.
(b) Small-amplitude exclusion: Whenever a1 ≤ 1/40 (equivalently A := 2a21 ≤ 1/800), one
has
23
I(ρ) = 0.92 I(ρ).
(18)
Φ(ρ) >
25
Proof. For (a), Cauchy–Schwarz on v ≥ 0 with E[v] = 1 gives (1+S)2 = (E[v 2 ])2 = (E[v 1/2 v 3/2 ])2 ≤
P
E[v]E[v 3 ] = E[v 3 ], so (3) yields Φ(ρ) ≥ 16 ((1+S)2 −1) = 13 S + 16 S 2 . Since S = 2 k≥1 |ρ̂k |2 ≥ 2I(ρ),
this gives Φ(ρ) ≥ 32 I(ρ)(1 + I(ρ)) ≥ I(ρ) whenever I(ρ) ≥ 1/2.
For (b), rotate S 1 so that ρ̂1 = a1 ≥ 0, and orthogonally decompose u = g1 + w, where
g1 (θ) := 2a1 cos θ satisfies A := E[g12 ] = 2a21 and w := u − g1 ⊥ {1, cos θ, sin θ} satisfies W :=
P
P
E[w2 ] = 2 k≥2 |ρ̂k |2 , with A + W = S > 0 and I(ρ) = a21 + k≥2 |ρ̂k |2 /k ≤ 12 A + 14 W . Expanding
(3) yields

1 
1
Φ(ρ) = (A + W ) + E (g1 + w)3 ,
2
6

E (g1 + w)3 = E[g13 ] + 3E[g12 w] + 3E[g1 w2 ] + E[w3 ].


Here E[g13 ] = 8a31 E[cos3 θ] = 0. Because v = 1 + g1 + w ≥ 0 pointwise on S 1 , multiplying by
w2 ≥ 0 gives w2 (1 + g1 + w) ≥ 0, hence w3 ≥ −w2 − g1 w2 pointwise and E[w3 ] ≥ −W − E[g1 w2 ].
Substituting this into the cubic expansion yields
E (g1 + w)3 ≥ 3E[g12 w] + 2E[g1 w2 ] − W.


We bound the two cross terms directly:
1. Since |g1 (θ)| = 2a1 | cos θ| ≤ 2a1 everywhere, 2E[g1 w2 ] ≥ −4a1 W .
2
2
2. Since g1 (θ)2 = 2a21 (1 + cos 2θ) and E[w] = 0, we
p have E[g1 w] = 2a1 E[w cos 2θ]. By Cauchy–
2
Schwarz with E[cos 2θ] = 1/2, |E[w cos 2θ]| ≤ W/2, whence

s

3E[g12 w] ≥ −6a21

q
√
W
3
= −3a1 2a21 W = −3a1 AW ≥ − a1 (A + W )
2
2

√
by AM–GM ( AW ≤ 12 (A + W )).
Dividing by 6 and adding 21 (A + W ) gives, unconditionally for all W ≥ 0,
Φ(ρ) ≥

1

2

−

1
a1 
11 
A+
− a1 W.
4
3 12

(19)

Subtracting c I(ρ) ≤ 2c A + 4c W for any c ≤ 23/25 and a1 ≤ 1/40 (verified in FreeLsiCircle.lean)
gives
Φ(ρ) − c I(ρ) ≥

1

2

−

1
1
23 
11
23 
27
193
−
A+
−
−
W =
A+
W > 0,
160 50
3 480 100
800
2400

since A + W > 0 for every non-constant ρ.
7


Proof of Theorem 1.2. Part (a) (Existence): From the explicit rational upper witness in Theorem 1.4 (whose proof in Section 4 is self-contained and independent of Theorem 1.2), we have
c∗ = cfree (S 1 ) < 0.915 < 23/25. Let {ρn } be a minimizing sequence in P(S 1 ) ∩ L3 (S 1 ) with
vn = 2πρn and Φ(ρn )/I(ρn ) → c∗ . For all sufficiently large n, Φ(ρn ) ≤ (23/25) I(ρn ), so Lemma 2.1
yields the uniform two-sided bounds
1
d) | ≤ 1,
< |(ρ
n 1
40

1
I(ρn ) < ,
2

E[vn3 ] = 1 + 6Φ(ρn ) ≤ 1 + 6 ·

23
< 4.
50

(20)

By reflexivity of L3 (S 1 ), passing to a subsequence we have vn ⇀ v∗ weakly in L3 (S 1 ), with v∗ ≥ 0
a.e. and E[v∗ ] = 1. Weak lower semicontinuity of the L3 -norm gives Φ(ρ∗ ) ≤ lim inf n→∞ Φ(ρn ).
Meanwhile, for every integer N ≥ 1,
∞
X

d) |2
|(ρ
1
1
42/3
n k
≤
E[vn2 ] ≤
(E[vn3 ])2/3 ≤
→ 0
k
2(N
+
1)
2(N
+
1)
2(N
+
1)
k=N +1
d) → (ρ
d) for each fixed k, it follows that I(ρ ) → I(ρ )
uniformly in n as N → ∞. Since (ρ
n k
∗ k
n
∗
d
d
strongly. By (20), |(ρ∗ )1 | = limn→∞ |(ρn )1 | ≥ 1/40 > 0, so ρ∗ is non-constant (I(ρ∗ ) > 0) and

c∗ ≤

Φ(ρ∗ )
Φ(ρn )
≤ lim inf
= c∗ .
n→∞ I(ρn )
I(ρ∗ )

Thus ρ∗ is a global minimizer.
Part (b) (Strict Baernstein symmetry): Let v∗# be the symmetric decreasing rearrangement of
v∗ on S 1 (even on [−π, π] and non-increasing on [0, π]). By equimeasurability, E[v∗# ] = E[v∗ ] = 1
and E[(v∗# )3 ] RR
= E[v∗3 ], hence Φ(ρ#
∗ ) = Φ(ρ∗ ). For the logarithmic energy, add log 2 to write
I(ρ) + log 2 = S 1 ×S 1 K+ (θ − φ) ρ(θ)ρ(φ) dθ dφ, where K+ (t) := − log | sin(t/2)| ≥ 0 is integrable,
′ (t) = − 1 cot(t/2) < 0 for all t ∈ (0, π)). Its layereven, and strictly decreasing Ron (0, π] (K+
2
cake representation K+ (t) = 0∞ 1{|t|<2 arcsin(e−s )} ds decomposes K+ into centered open arcs of
every radius r ∈ (0, π) with strictly positive density 12 cot(r/2) dr > 0. By the Riesz–Sobolev
/ Baernstein–Taylor rearrangement inequality on S 1 and its strict-equality theorem for strictly
decreasing kernels [2, 6, 1],
I(ρ#
∗ )=

ZZ
S 1 ×S 1

#
K+ (θ − φ) ρ#
∗ (θ)ρ∗ (φ) dθ dφ − log 2 ≥ I(ρ∗ ),

with strict inequality unless ρ∗ is a rotation of ρ#
∗ . Because ρ∗ minimizes Φ/I, equality must hold,
so every global minimizer is a rotation of an even symmetric decreasing density. Equation (6)
follows immediately.
Part (c) (Euler–Lagrange free-boundary equation and exact virial identity): Let v∗ = 2πρ∗
be an even symmetric decreasing global minimizer, and set Fc∗ (v) := Φ(v) − c∗ I(v) ≥ 0 with
Fc∗ (v∗ ) = 0. For any bounded measurable test function η ∈ L∞ (S 1 ) with E[η] = 0 such that
v∗ + tη ≥ 0 for small t > 0, expanding Fc∗ (v∗ + tη) yields
0 ≤

 i
h 1
d
Fc∗ (v∗ + tη) = E
v∗2 − c∗ V∗ η ,
dt t=0+
2

(21)

d
where we used dt
I(v∗ + tη)|t=0 = 2 Re k≥1 ρ̂kkη̂k = E[V∗ η]. Let S := {v∗ > 0}. On each set
Sδ := {v∗ ≥ δ} (δ > 0), taking η supported on Sδ with E[η] = 0 allows both signs of t, forcing
1 2
∗
2 v∗ − c V∗ ≡ −λ∗ a.e. on S for a constant λ∗ ∈ R. Next, for any non-negative η+ ≥ 0 supported
c
on S = {v∗ = 0} and any non-negative η− ≥ 0 supported on Sδ with E[η+ ] = E[η− ], applying
(21) to η = η+ − η− gives E[(−c∗ V∗ + λ∗ )η+ ] ≥ 0, hence λ∗ − c∗ V∗ ≥ 0 a.e. on S c . Combining the
two regions yields

1
v∗ (θ)2 = c∗ V∗ (θ) − λ∗ +
for a.e. θ ∈ S 1 .
(22)
2

P

8


To determine λ∗ , multiply (22) by v∗ and take expectations using E[v∗3 ] = 1 + 6Φ(ρ∗ ), E[V∗ v∗ ] =
2I(ρ∗ ), E[v∗ ] = 1, and c∗ I(ρ∗ ) = Φ(ρ∗ ):

1
1
1 + 6Φ(ρ∗ ) = 2c∗ I(ρ∗ ) − λ∗ = 2Φ(ρ∗ ) − λ∗ =⇒ λ∗ = − − Φ(ρ∗ ).
2
2
2 d 2
2
d) = ρ̂ /k, we have
Finally, since v∗ ∈ L3 (S 1 ) ⊂ L2 (S 1 ) and (V
∗ k
k
k≥1 k |(V∗ )k | =
k≥1 |ρ̂k | < ∞,
1
1
1/2
1
so V∗ ∈ H (S ) ,→ C (S ) by 1D Sobolev embedding. Redefining v∗ on a null set via (22) yields
a continuous representative obeying (7) everywhere on S 1 .
Part (d) (Zero-circularity bootstrap, single-arc support, and Wigner square-root edge): Assume
α∗ = sup{θ ∈ [0, π] : v∗ (θ) > 0} < π. Because v∗ is even, continuous, and non-increasing on [0, π],
we have v∗ (θ) > 0 on [0, α∗ ) and v∗ (θ) = 0 on [α∗ , π], so supp(v∗ ) = [−α∗ , α∗ ] is already a single
symmetric closed arc and c∗ V∗ (α∗ ) − λ∗ = 0.
Now execute the regularity bootstrap without circularity:

P

P

1. Since V∗ ∈ C 1/2 (S 1 ), (7) immediately gives v∗ ∈ L∞ (S 1 ), hence v∗ ∈ L4 (S 1 ).
2. Because V∗′ = −(Hρ∗ ) in the sense of distributions and the Hilbert transform H : L4 (S 1 ) →
L4 (S 1 ) is bounded by M. Riesz’s theorem, we obtain V∗ ∈ W 1,4 (S 1 ).
3. By Morrey’s 1D Sobolev embedding W 1,4 (S 1 ) ,→ C 0,3/4 (S 1 ), there exists C0 < ∞ such that
|V∗ (φ) − V∗ (α∗ )| ≤ C0 |α∗ − φ|3/4 for all φ ∈ S 1 .
√
p
√
4. Since x 7→ x+ is 1-Lipschitz and | a − b| ≤ |a − b| for all a, b ≥ 0, substituting V∗ ∈
C 0,3/4 (S 1 ) into (7) yields the global Hölder regularity v∗ ∈ C 0,3/8 (S 1 ), and in particular the
edge decay
v∗ (φ) =

q

2c∗ V∗ (φ) − V∗ (α∗ ) + ≤


2c∗ C0 |α∗ − φ|3/8

p

(φ ∈ [0, α∗ ]).

5. By Privalov’s theorem on the periodic Hilbert transform [16, Ch. III, Thm. 13.29], H maps
C 0,3/8 (S 1 ) boundedly into C 0,3/8 (S 1 ). Hence V∗′ = −(Hρ∗ ) ∈ C 0,3/8 (S 1 ) globally on S 1 , so
V∗ ∈ C 1,3/8 (S 1 ) and V∗′ is Hölder continuous at α∗ from both sides.
Now apply the exact trigonometric identity (for θ ∈ [α∗ , π) and φ ∈ [0, α∗ ))
θ − φ

cot

2

+ cot

θ + φ

2

=

sin θ
sin


θ−φ 
sin θ+φ
2
2

=

2 sin θ
> 0,
cos φ − cos θ

(23)

which holds strictly because sin θ > 0 and cos φ > cos θ on 0 ≤ φ < α∗ ≤ θ < π. Using evenness
of ρ∗ and supp(ρ∗ ) = [−α∗ , α∗ ], we obtain for every θ ∈ [α∗ , π):
(Hρ∗ )(θ) =

Z α∗
0

2 sin θ
ρ∗ (φ) dφ > 0.
cos φ − cos θ

(24)

At θ = α∗ , since cos φ − cos α∗ ≥ c1 (α∗ − φ) near α∗ while ρ∗ (φ) = O((α∗ − φ)3/8 ), the integrand
is O((α∗ − φ)−5/8 ) ∈ L1 (0, α∗ ), giving 0 < (Hρ∗ )(α∗ ) < ∞ strictly. Since V∗ ∈ C 1,3/8 (S 1 ) with
V∗′ (α∗ ) = −(Hρ∗ )(α∗ ) < 0, integrating V∗′ over [θ, α∗ ] gives
V∗ (θ) − V∗ (α∗ ) =

Z α∗
θ

(Hρ∗ )(s) ds = (Hρ∗ )(α∗ )(α∗ − θ) + O (α∗ − θ)11/8

Substituting into (7) with c∗ V∗ (α∗ ) = λ∗ proves (8).

9


(θ ↑ α∗ ).


3

Finite-Mode Convex-Envelope Fenchel Duality (Proof of Theorem 1.3)

We now establish the exact algebraic foundation of our K-mode Fenchel dual and its Hermite–
Hadamard quadrature enclosure.
Lemma 3.1 (Exact Bregman Factorizations of ψc,K ). Fix b > 0, set ψ(v) := 16 (v 3 − 1) − 2b (v 2 − 1)
p
on [0, ∞), ycrit := − 38 b2 , and v+ (y) := b + b2 + 2y for y ≥ ycrit . Then:
(a) Active branch (y > ycrit , where v0 := v+ (y) > 32 b and y = 12 v02 − bv0 ): For all v ≥ 0,
ψ(v) − yv +

1

6

−

b
1
b  1
+ yv0 − v03 + v02 = (v − v0 )2 (v + 2v0 − 3b) ≥ 0,
2
6
2
6

(25)

with equality at v = v0 .
(b) Inactive branch (y ≤ ycrit ): For all v ≥ 0,
ψ(v) − yv +

1

6

−

1
b
= v(2v − 3b)2 + (ycrit − y)v ≥ 0,
2
24

(26)

with equality at v = 0 (and also at v = 23 b when y = ycrit ).
Proof. Direct expansion verifies both identities (checked in FreeLsiCircle.lean via bregman_
active_identity and bregman_inactive_identity): on the active branch, v0 > 32 b ensures
v + 2v0 − 3b > 0 for all v ≥ 0; on the inactive branch, v ≥ 0 and ycrit − y ≥ 0 ensure both terms
are non-negative. Taking the supremum of yv − ψ(v) over v ≥ 0 yields (10) immediately. As the
∗
pointwise supremum of affine functions y 7→ yv − ψ(v) with non-negative slopes v ≥ 0, ψc,K
is
3
automatically convex and non-decreasing on R (and continuous across y = ycrit where v+ = 2 b
makes the bracket in (10) vanish).
Lemma 3.2 (Hermite–Hadamard Trapezoid-Convexity Integral Upper Bound). Let g : R →
∗ ), and let y(θ) = µ +
R be continuous, convex, and non-decreasing (in particular g = ψc,K
0
PK
on
[0,
π].
Partition
[0,
π]
into
M
≥
1
equal
subintervals
of
width
∆θ
=
π/M
with
µ
cos(kθ)
k=1 k
endpoints θj = j∆θ (0 ≤ j ≤ M ), and set
L2 (µ) :=

K
X

k 2 |µk |,

k=1

1
E2 (µ, M ) := L2 (µ)(∆θ)2 .
8

(27)

∗
Then unconditionally—even across the derivative discontinuity of ψc,K
at y = ycrit —

1
π

Z π
0

−1
X
 M
 1

1 1
g y(θ) dθ ≤
g y(θ0 ) + E2 +
g y(θj ) + E2 + g y(θM ) + E2 .
M 2
2
j=1


(28)

Proof. On each subinterval [θj , θj+1 ], |y ′′ (θ)| ≤ L2 (µ) everywhere. By the standard linearinterpolation remainder theorem, y(θ) ≤ ℓj (θ) + 12 L2 (µ)(θ − θj )(θj+1 − θ), where ℓj is the secant
line through (θj , y(θj )) and (θj+1 , y(θj+1 )). Since (θ − θj )(θj+1 − θ) ≤ 14 (∆θ)2 (exact identity
(∆θ)2 − 4t(∆θ − t) = (2t − ∆θ)2 ≥ 0), we obtain y(θ) ≤ ℓj (θ) + E2 pointwise on [θj , θj+1 ]. Because
g is non-decreasing, g(y(θ)) ≤ g(ℓj (θ) + E2 ); because θ 7→ ℓj (θ) + E2 is affine and g is convex, the
Hermite–Hadamard inequality gives
1
∆θ

Z θj+1
θj

g ℓj (θ) + E2 dθ ≤


1
g y(θj ) + E2 + g y(θj+1 ) + E2 .
2

Averaging over j = 0, . . . , M − 1 yields (28).
10


Table 1: Complete 9-interval zero-rearrangement certificate proving cfree (S 1 ) ≥ 9/10 on a1 ∈
[1/40, 71/100] via (11) (K = 1) and Lemma 3.2 in outward-rounded mpmath.iv arithmetic (min.
interval margin 4.273 × 10−5 , total runtime 0.35 s).
#

Interval [a1,lo , a1,hi ]

Decimal range

Trapezoid grid M

Verified

1
2
3
4
5
6
7
8
9

[1/40, 297/6400]
[297/6400, 217/3200]
[217/3200, 177/1600]
[177/1600, 157/800]
[157/800, 451/1600]
[451/1600, 147/400]
[147/400, 29/64]
[29/64, 431/800]
[431/800, 71/100]

[0.02500, 0.04641]
[0.04641, 0.06781]
[0.06781, 0.11063]
[0.11063, 0.19625]
[0.19625, 0.28188]
[0.28188, 0.36750]
[0.36750, 0.45313]
[0.45313, 0.53875]
[0.53875, 0.71000]

64
64
64
32
64
128
128
32
32

margin > 0
margin > 0
margin > 0
margin > 0
margin > 0
margin > 0
margin > 0
margin > 0
margin > 0

∗
Remark 3.3 (Branch-Safe Outward-Rounded Interval Evaluation Across ycrit ). Because ψc,K
is
∗
continuous and non-decreasing on R, rigorously upper-bounding ψc,K (Y ) on a compact interval
Y = [y− , y+ ] requires only evaluating at the upper endpoint y+ . Moreover, at the
p kink ycrit =
3 2
1 2
2
− 8 b the discriminant b + 2ycrit = 4 b > 0 is strictly positive, so v+ (y) = b + b2 + 2y and
p(y) := yv+ (y) − 16 v+ (y)3 + 2b v+ (y)2 are real-analytic in a neighborhood of ycrit , with p(ycrit ) = 0,
∗ (y) = ( 1 − b ) + max(0, p(y))
p(y) < 0 for y ∈ (− 21 b2 , ycrit ), and p(y) > 0 for y > ycrit . Thus ψc,K
6
2
identically for all y ≥ − 21 b2 . In certify_cycle4.py, _iv_psi_star returns the exact interval
b
b
1
1
6 − 2 whenever y+ ≤ lo(ycrit ), and otherwise evaluates 6 − 2 + max(0, p(y+ )) in outward-rounded
mpmath.iv arithmetic (clamping the lower endpoint of p(y+ ) at 0), which guarantees a rigorous
upper enclosure even when y+ straddles ycrit .

Proof of Theorem 1.3. Part (a) is Lemma 3.1. For (b), write E[v 2 ] − 1 = 2
I(ρ) =

K
X
|ρ̂k |2
k=1

k

+

∞
X

P∞

2
k=1 |ρ̂k | , whence

K 
X

|ρ̂k |2
1
1 
1
≤
−
|ρ̂k |2 +
E[v 2 ] − 1 .
k
k K +1
2(K + 1)
k=K+1
k=1

(29)

Subtracting c times (29) from (3) gives
Φ(ρ) − c I(ρ) ≥ E ψc,K (v) − c


K
X

wk |ρ̂k |2 .

(30)

k=1

When K = 1, rotating S 1 makes ρ̂1 = a1 ≥ 0 without assuming evenness; when K ≥ 2 and ρ is
P
even, |ρ̂k |2 = a2k . For any µ = (µ0 , . . . , µK ) ∈ RK+1 , set y(θ) := µ0 + K
k=1 µk cos(kθ). By Fenchel–
∗
1
Young’s inequality ψc,K (v(θ)) ≥ y(θ)v(θ) − ψc,K (y(θ)) pointwise on S , taking expectations using
E[v] = 1 and E[v cos(kθ)] = ak yields (11).
For (c), consider any ρ ∈ P(S 1 )∩L3 (S 1 ) (not assumed even) rotated so ρ̂1 = a1 ≥ 0. Lemma 2.1
closes a1 ∈ [0, 1/40] (for all c ≤ 23/25) and a1 ∈ [71/100, 1] (since a21 > 1/2). On any closed
subinterval [L, R] ⊂ [1/40, 71/100], the concave quadratic a1 7→ µ1 a1 − 2c a21 attains its minimum
at an endpoint a1 ∈ {L, R}. Partitioning [1/40, 71/100] into the 9 explicit rational intervals
listed in Table 1 (for c = 9/10), 16 intervals (for c = 181/200 = 0.9050), and 20 intervals (for
c = 18101/20000 = 0.90505), and verifying (11) via Lemma 3.2 in 18-digit outward-rounded
mpmath.iv interval arithmetic (certify_cycle4.py, Block 2), every interval achieves a strictly
positive lower margin (≥ 4.273 × 10−5 for 9/10, ≥ 6.155 × 10−6 for 0.9050, and ≥ 6.102 × 10−7 for
0.90505). This proves (12) completely without rearrangement.

11


4

Chebyshev Diagonalization and Exact Rational Upper Witnesses (Proof of Theorem 1.4)

Proof of Theorem 1.4. Fix h ∈ (0, 1), m = 1 − h, and α = arccos(1 − 2h) ∈ (0, π). Under the
bijection θ ∈ [0, α] ↔ x ∈ [−1, 1] defined by cos θ = m + hx, we have − sin θ dθ = h dx and
sin2 θ = 1 − (m + hx) 1 + m + hx = h(1 − x)(2 − h + hx),


whence the arc-length Jacobian is
dθ
=
π

s

h(1 + x)
dx
√
.
2 − h + hx π 1 − x2

(31)

Define v(θ) on [0, α] by (13) (and v(θ) = 0 on (α, π], extended evenly to [−π, π]). Because
w(x) = (1 + x)Q(x)2 /c0 ≥ 0 on [−1, 1], we have v ≥ 0 automatically everywhere, and the Jacobian
cancels cleanly in the total mass:
E[v] =

1
π

Z α
0

v(θ) dθ =

1
π

Z 1

w(x) √

−1

dx
= c−1
0 c0 = 1.
2
1−x

Next, substitute (13) and (31) into E[v 3 ]: the square roots cancel completely,
v(θ)3

dθ
2 − h + hx 3/2 h(1 + x) 1/2
dx
√
= w(x)3
π
h(1 + x)
2 − h + hx
π 1 − x2
2
6
(1 + x) Q(x)
dx
=
,
(2 − h + hx) √
3
h c0
π 1 − x2


which is a pure polynomial against the Chebyshev measure π√dx
; integrating and applying (3)
1−x2
yields the exact formula for Φ(ρ) in (14).
For I(ρ), observe that for even ρ supported on [−α, α],
− log |eiθ − eiφ | − log |eiθ − e−iφ | = − log |2(cos θ − cos φ)| = − log(2h) − log |x − y|.
1
Using the classical Chebyshev expansion − log |x − y| = log 2 + 2 ∞
n=1 n Tn (x)Tn (y) [13] and
R
1
Tm (y)Tn (y) √ dy 2 = 12 δmn (m, n ≥ 1), the logarithmic potential
Chebyshev orthogonality π1 −1

P

on [−α, α] evaluates identically to
1
V (θ(x)) =
π

Z 1
−1

1−y

2D+1
X cn
dy
Tn (x).
=
−
log
h
+
n
1 − y2
n=1

− log(2h) − log |x − y| w(y) p


Hence I(ρ) = 21 E[V · v] = 12 π1

R1

−1 V (θ(x))w(x)

√ dx
= 12
1−x2

− log h + 12

P2D+1 c2n 
n=1

n

, proving (14).

Explicit Rational Witnesses. Setting h = 91317/100000 in (14):
• Compact degree-6 square witness (Q6 ): Choose
(q0 , . . . , q6 ) =

 61109

50000

,−

23519 16693
6921
771
1433
171 
,
,−
,
,−
,
.
50000 100000
100000 25000
100000 25000

Exact rational arithmetic (certify_cycle4.py, Block 1) gives c0 = 500009483/500000000,
P
2
Φ(ρ) ≈ 0.145405327101799 ∈ Q, and rI := 12 13
n=1 cn /n ≈ 0.227014035059623 ∈ Q, yielding in
50-digit mpmath.iv arithmetic
Φ(ρ)
2Φ(ρ)
=
I(ρ)
rI − log(91317/100000)


∈ 0.9149383953736051, 0.9149383953736052 < 0.91493840.
12


• Sharp degree-9 square witness (Q9 ): Choose
 38193

470383 166933
6921
15419 
,
,
,−
,
31250
1000000 1000000
100000 500000

14327
171
333
411
821 
(q5 , . . . , q9 ) = −
.
,
,−
,
,−
1000000 25000
100000 250000
1000000
(q0 , . . . , q4 ) =

,−

Exact rational arithmetic yields c0 = 400000289293/(4 · 1011 ), Φ(ρ) ≈ 0.145398514962688 ∈ Q,
and rI ≈ 0.227025067510019 ∈ Q, giving in 50-digit mpmath.iv arithmetic


Φ(ρ)
914864
∈ 0.9148637762999896, 0.9148637762999897 < 0.91486378 <
,
I(ρ)
1000000

within 1.19 × 10−6 of the spectral optimum.

5

Hierarchical Fenchel Cascade and Strict Gap Proof (Proof of
Theorems 1.5 and 1.6)

To scale the Fenchel dual (11) from K = 1 up to K = 8 without ad-hoc box bounds or exponential
blowup, we prove a one-line algebraic bound controlling every higher Fourier mode from the
surviving box at level K.
Lemma 5.1 (Exact Algebraic Mode-Tail Bound). Let ρ ∈ Peven (S 1 ) ∩ L3 (S 1 ) satisfy Φ(ρ) ≤ c I(ρ)
for some c ∈ (0, 1), and suppose its first K ≥ 1 Fourier moments (a1 , . . . , aK ) lie in a box
Q
B= K
j=1 [Lj , Rj ]. Define
max
WK
(B) :=

K 
X
1

−

j
j=1

Then S := E[(2πρ − 1)2 ] = 2

1 
max(L2j , Rj2 ),
K +1

j=1

min

aj ∈[Lj ,Rj ]

a2j .

2
k=1 ak satisfies the quadratic inequality


3c 
max
S ≤ 6c WK
(B),
K +1

3c
hence S ≤ Smax (B, c) := 12 −(2 − K+1
)+
higher mode k ≥ K + 1 obeys

|ak | ≤

K
X

P∞

S2 + 2 −

s

min
MK
(B) := 2

q

(32)

3c 2
max (B) , and consequently every
(2 − K+1
) + 24c WK


min (B)
max 0, Smax (B, c) − MK
2


(∀k ≥ K + 1).

(33)

Proof. Combining Lemma 2.1(a) ( 13 S + 16 S 2 ≤ Φ(ρ)) with Φ(ρ) ≤ c I(ρ) and (29) (I(ρ) ≤
1
1
1 2
c
max (B) +
max
WK
2(K+1) S) yields 3 S + 6 S ≤ c WK (B) + 2(K+1) S. Multiplying by 6 gives (32).
3c
Because S ≥ 0 and 2 − K+1
> 0 for all K ≥ 1 and c < 1, S ≤ Smax (B, c). Finally, 2a2k ≤
PK
min (B) yields (33).
S − 2 j=1 a2j ≤ Smax (B, c) − MK
Proof of Theorem 1.5. By Theorem 1.2(b), it suffices to prove Φ(ρ) ≥ clo I(ρ) with clo :=
9147/10000 for every non-constant even density ρ ∈ Peven (S 1 ) ∩ L3 (S 1 ) with a1 ≥ 0 (rotating by π flips the sign of a1 while preserving evenness). Lemma 2.1 eliminates a1 ∈ [0, 1/40] and
P
2
all densities with K
k=1 ak /k > 1/2 (in particular a1 ≥ 71/100).
We execute a hierarchical 8-level cascade starting from [1/40, 71/100] at K = 1. At each
level K ∈ {1, . . . , 8}, adaptive bisection partitions the active box into rational sub-boxes B =
QK
PK
2
k=1 [Lk , Rk ]. Each pruned sub-box is eliminated either by mina∈B
k=1 ak /k > 1/2 or by an
explicit rational dual vector µ = (µ0 , . . . , µK ) ∈ QK+1 (initialized at the canonical stationary
choice µk = 2clo wk āk , for which µk ak − clo wk a2k = clo wk (ā2k − (ak − āk )2 ) has zero linear error!)
13


Table 2: Hierarchical Fenchel-dual cascade verified in outward-rounded mpmath.iv interval
arithmetic for Block 3 (clo = 9147/10000, closing at K = 8 in 3,591 boxes) and Block 4
(cup = 914864/1000000, K = 1 . . . 4 localization in 193 boxes).
Block 3 (clo = 0.91470, closes at K = 8)
Block 4 (cup = 0.914864, K = 4 loc.)
Pruned Surv. BK+1
Min. margin Pruned Surv. BK+1
Min. margin

K
1
2
3
4
5
6
7
8

7
25
36
138
278
584
1086
1437

8
10
32
63
108
116
131
0

Total

3591

0

21/50
33/100
59/200
27/100
1/4
11/50
39/200
—

4.620 × 10−6
8
9 11/25
3.625 × 10−5
−6
8.013 × 10
19
12 73/200
3.773 × 10−6
−6
33
28 63/200
1.039 × 10−5
6.216 × 10
−6
1.756 × 10
133
59
7/25
2.557 × 10−6
Certified K = 4 box B4 :
1.685 × 10−6
1.551 × 10−6
a1 ∈ [0.35450, 0.41094]
1.505 × 10−6
a2 ∈ [−0.16500, −0.10312]
1.495 × 10−6 a3 ∈ [0, 0.09125], a4 ∈ [−0.03938, 0.07875]

— ≥ 1.495 × 10−6

193

59

—

≥ 2.557 × 10−6

and trapezoid grid M ∈ {32, 64, 128, 256, 512, 1024} verified from scratch in 18-digit outwardrounded mpmath.iv interval arithmetic via (11) and Lemma 3.2. Whenever a level K < 8 leaves
surviving sub-boxes, we take their exact rational bounding box BK , compute a rational upper
bound BK+1 ∈ Q strictly exceeding the right-hand side of (33) (via mpmath.iv), and lift to
BK × [−BK+1 , BK+1 ] at level K + 1.
Table 2 records the exact certified counts across all 8 levels (certify_cycle4.py, Block 3):
at K = 8, 1,437 verified boxes eliminate the entire surviving region with zero boxes remaining,
using 3,591 total mpmath.iv boxes and strictly positive lower margins (≥ 1.495 × 10−6 ) on every
single box. Combining cfree (S 1 ) ≥ 9147/10000 with Theorem 1.4 proves (16).
Proof of Theorem 1.6. Let v∗ = 2πρ∗ be any even symmetric decreasing global minimizer. Since
c∗ ≤ cup := 914864/1000000 by Theorem 1.4, the 193-box mpmath.iv cascade of Block 4 (Table 2)
proves that (a1 , a2 , a3 , a4 ) lies inside the certified rational box B4 (a1 ∈ [0.35450, 0.41094], a2 ∈
[−0.16500, −0.10312], a3 ∈R [0, 0.09125], a4 ∈ [−0.03938, 0.07875]).
To bound V∗ (π) = π1 0π Kπ (θ)v∗ (θ) dθ from above—where Kπ (θ) := −2 log(2 cos(θ/2)) is
2
strictly increasing on [0, π) and singular at π—fix θ0 := 23
25 π (δ := π − θ0 = 25 π). On [θ0 , π], v∗ is
non-increasing while Kπ is strictly increasing, so Chebyshev’s integral association inequality yields
1
δ

Z π
θ0

Kπ (θ) v∗ (θ) dθ ≤

1 Z π

δ

θ0

Kπ (θ) dθ

 1 Z π

δ

θ0


v∗ (θ) dθ .

Substituting t = π − θ ∈ (0, δ] and using the elementary concavity bound 2 cos(θ/2) = 2 sin(t/2) ≥
2
π t, we obtain the exact elementary cap
1
δ

Z π
θ0

Kπ (θ) dθ ≤

1
δ

Z δ
0

−2 log


2t 
2δ 
4  57
dt = 2 1 − log
= 2 1 − log
< .
π
π
25
10

f
f
Define the bounded Chebyshev-capped
kernel K(θ)
:= Kπ (θ) on [0, θ0 ] and K(θ)
:= 57/10 on
1 Rπ f
(θ0 , π]. Then V∗ (π) ≤ π 0 K(θ)v∗ (θ) dθ. For η := 1/30 > 0 and any dual vector µ = (µ0 , . . . , µ4 ),
f · v∗ ] to (30) at K = 4 and applying Fenchel–Young’s inequality pointwise with
adding −ηE[K
P
f
yη (θ) := µ0 + 4k=1 µk cos(kθ) + η K(θ)
yields
f ∗ ] ≥ µ0 +
−ηV∗ (π) ≥ Φ(ρ∗ ) − cup I(ρ∗ ) − ηE[Kv

4
X

(µk ak − cup wk a2k ) −

k=1

1
π

Z π
0

ψc∗up ,4 yη (θ) dθ,


f has a jump discontinuity at θ0 = 23 π, Lemma 3.2 is not
since Φ(ρ∗ ) − cup I(ρ∗ ) ≤ 0. Because K
25
invoked here; instead we use a direct outward-rounded interval Riemann upper sum requiring

14


f Partition [0, π] into Mint = 1,000 equal subintervals Ij := [θj , θj+1 ]
zero smoothness on K.
(θj = jπ/1000, 0 ≤ j < 1000), so that θ0 = θ920 is an exact grid node. For each j, since Kπ is
f ≡ 57/10 on (θ0 , π], we have
strictly increasing on [0, θ0 ] and K


sup yη (θ) ≤ y j := hi µ0 +

θ∈Ij

4
X


fmax,j ,
µk cos(kIj ) + η K

k=1

(
fmax,j :=
K

Kπ (θj+1 ), 0 ≤ j < 920,
57/10,
920 ≤ j < 1000,

computed via outward-rounded interval arithmetic. By monotonicity of ψc∗up ,4 (Lemma 3.1 and
Remark 3.3),
Z
999

1 X
1 π ∗
ψcup ,4 yη (θ) dθ ≤
ψ ∗ (y )
π 0
1000 j=0 cup ,4 j
holds unconditionally. Evaluating this sum in 25-digit mpmath.iv arithmetic (certify_cycle4.py,
Block 4) certifies V∗ (π) ≤ −0.808495. Meanwhile, Lemma 5.1 on B4 certifies Smax (B4 , cup ) ≤
0.42364 and hence Φ(ρ∗ ) = c∗ I(ρ∗ ) ≤ cup (W4max (B4 ) + Smax /10) ≤ 0.171125. Combining with
c∗ ≥ clo = 9147/10000 and the exact virial identity λ∗ = − 12 − Φ(ρ∗ ) from Theorem 1.2(c) gives
c∗ V∗ (π) − λ∗ = c∗ V∗ (π) +

9147
1
1
+ Φ(ρ∗ ) ≤
(−0.808495) + + 0.171125 ≤ −0.068406 < 0.
2
10000
2

By (7) and continuity of V∗ , v∗ vanishes identically on a neighborhood of θ = π, proving α∗ < π
strictly.

6

Chebyshev Spectral Diagnostics and Local Hessian Stability

Independently of the rigorous interval bounds in Theorems 1.4–1.6, the Chebyshev diagonalization
of Section 4 yields a rapidly converging spectral solver for the free-boundary Euler–Lagrange
P −1
equation (7). Expanding w(x) = N
n=0 cn Tn (x) at N = 64 Gauss–Chebyshev nodes gives
−15
exponential convergence (|c63 | < 10 , ℓ∞ Euler–Lagrange residual 2.0 × 10−14 , virial residual
1.5 × 10−14 ):
c∗ ≈ 0.9148625856682336, α∗ /π ≈ 0.8095806946491277,

h∗ ≈ 0.9131697159940981,

Φ(ρ∗ ) ≈ 0.1453983644808721, I(ρ∗ ) ≈ 0.1589291842934753, V∗ (π) ≈ −0.9090724794450475,
with c∗ V∗ (π) − λ∗ ≈ −0.186278 and leading Fourier moments
(a1 , a2 , a3 , a4 , a5 , a6 ) ≈ (0.387053, −0.128589, 0.041421, 0.000653, −0.019809, 0.024426),
lying squarely inside our certified K = 4 box B4 .
To diagnose local uniqueness, expand the exact second variation of Fc∗ (v∗ + η) around v∗ for
mean-zero even perturbations η supported on S = [−α∗ , α∗ ]:
1
1
Fc∗ (v∗ + η) = ES [v∗ η 2 ] − c∗ I(η) + ES [η 3 ].
2
6

(34)

In the Chebyshev tangent basis ηn (θ(x)) = Tn (x)/ h(1 + x)/(2 − h + hx) (n ≥ 1), every ηn autoP
P
matically satisfies ES [ηn ] = 0 and I( n≥1 yn ηn ) = 14 n≥1 yn2 /n diagonally, while 12 ES [v∗ η 2 ] is rep1 R1
√ dx
resented by the smooth positive-definite Gram matrix Hpq = 2π
−1 (v∗ (x)/jac(x))Tp (x)Tq (x) 1−x2 .
Solving the generalized eigenproblem Hy = µ diag(1/(4n))y at L = 40 (converged to < 10−10
against L = 30) yields the lowest six even-sector eigenvalues
p

µeven,0...5 ≈ (1.171553, 2.444634, 3.673176, 4.897999, 6.122528, 7.347035).
15


In particular, µeven,0 /c∗ ≈ 1.280578 > 1 exhibits a massive +28.1% strict spectral gap, equivalently
a Fréchet contraction factor
∥DT (v∗ )∥ = c∗ /µeven,0 ≈ 0.7809 < 1 for the Euler–Lagrange fixedp
∗
point operator T (v) = 2(c Vv − λv )+ . While this numerical diagnostic is not used in any proof
of Theorems 1.2–1.6, it provides compelling evidence that v∗ is the globally unique minimizer up
to rotation.

7

Machine Verification, Scope, and Open Problems

All analytical theorems (Proposition 1.1, Theorem 1.2, Lemmas 2.1–5.1, and the derivations
of Theorems 1.3–1.6) are proved in full in the text; the finite interval-arithmetic certificates in
Theorems 1.3(c) and 1.4–1.6 are archived in the open-source MIT companion repository https:
//github.com/lluiseriksson/free-lsi-circle-sharp-constant across three complementary
layers:
1. Standalone Init-only Lean 4.36.0 (lean/FreeLsiCircle.lean): 21 audited theorems
compiled with lean -DwarningAsError=true (zero external dependencies, zero warnings, zero
sorryAx, zero Classical.choice, zero Lean.ofReduceBool). Its scope is the finite algebraic
and rational-arithmetic core: the active and inactive Bregman factorizations (Lemma 3.1),
canonical Fenchel square completion, unified small- and large-amplitude exclusion inequalities
(Lemma 2.1), exact virial identity, Mode-Tail quadratic equivalence (Lemma 5.1), Hermite–
Hadamard quarter bound (Lemma 3.2), Chebyshev Jacobian cancellation and D = 0 benchmark, trigonometric gap-kernel identity, rational square non-negativity, strict gap margin
check, and bracket arithmetic. The analytic/functional steps (existence, rearrangement,
Privalov regularity, Fenchel duality) are proved classically in Sections 1–5.
2. Zero-float-trust mpmath.iv certifier (certify_cycle4.py): Generates the five-block
archive cycle4_certificates.json (SHA-256 c0f5202b552c37b5987b4c97c7d070ca50217
6e9955f214107bf3d40e30ac0f8), verifying both exact rational Chebyshev square witnesses
(50-digit mpmath.iv), all K = 1 zero-rearrangement intervals (9/10, 0.9050, 0.90505), all 3,591
outward-rounded mpmath.iv boxes of the K = 1 . . . 8 cascade for cfree (S 1 ) ≥ 9147/10000, all
193 boxes plus the Chebyshev-capped kernel proof of c∗ V∗ (π) − λ∗ ≤ −0.06840 < 0, and the
N = 64 spectral/Hessian diagnostics.
3. Adversarial test suite (test_cycle4.py): 8/8 pytest -v -W error checks re-verifying
non-negativity of Q6 , Q9 , symbolic Bregman identities in SymPy, Hermite–Hadamard trapezoid
validity on 25 random potentials, and Φ/I ≥ 0.9147 on 50 random non-even circle densities.
AI Assistance Disclosure. AI-assisted mathematical exploration and Lean/Python verification
tooling (Antigravity / Gemini) were used to design the Chebyshev diagonalization, implement the
interval-arithmetic certifier, and structure exposition. Every analytic proof, interval algorithm,
and Lean theorem was audited line by line and verified deterministically.
Open Problem 7.1 (Global Uniqueness and Exact Closed-Form Characterization of cfree (S 1 )).
Glue the certified K = 8 localization region of Theorem 1.5 to a rigorous interval-certified proof of
the +28.1% even-sector Hessian spectral gap of Section 6 to establish global uniqueness of the
single-gap minimizer v∗ up to rotation on S 1 , and determine whether cfree (S 1 ) ≈ 0.914862585668
admits an algebraic or elliptic-integral closed form.
Open Problem 7.2 (Non-Class Large-N Test Functions on SU(N )). Having proved in Proposi1
tion 1.1 and Theorem 1.4 that lim supN →∞ ρLSI (SU(N ))/λHS
1 (SU(N )) ≤ cfree (S ) ≤ 0.91486378 <
1
1 via class functions, determine whether limN →∞ ρLSI (SU(N ))/λHS
1 (SU(N )) equals cfree (S ) or
drops strictly lower via non-class test functions toward the Bakry–Émery curvature floor 1/2.

16


References
[1] II Albert Baernstein. Symmetrization in Analysis, volume 36 of New Mathematical Monographs.
Cambridge University Press, 2019.
[2] II Albert Baernstein and B. A. Taylor. Spherical rearrangements, subharmonic functions,
and ∗-functions in n-space. Duke Mathematical Journal, 43(2):245–268, 1976.
[3] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov
Diffusion Operators, volume 348 of Grundlehren der mathematischen Wissenschaften. Springer,
2014.
[4] Philippe Biane. Logarithmic Sobolev inequalities, matrix models and free entropy. Acta
Mathematica Sinica, English Series, 19(3):497–506, 2003.
[5] Philippe Biane and Dan Voiculescu. A free probability analogue of the Wasserstein metric
on the trace-state space. Geometric and Functional Analysis, 11(6):1125–1138, 2001.
[6] Almut Burchard and Hichem Hajaiej. Rearrangement inequalities for functionals with
monotone integrands. Journal of Functional Analysis, 233(2):561–582, 2006.
[7] Lluís Eriksson. Complete Killing–Cartan rigidity of log-Sobolev spectral-gap equality on
compact simple Lie groups, exact asymptotics of projective spaces, and two-sided free logSobolev bounds on S 1 . AIRR Preprint ARR-2026-3KR3HH5HFS904BYJ (v1), 2026.
[8] Fumio Hiai and Dénes Petz. A large deviation theorem for the empirical eigenvalue distribution
of random unitary matrices. Annals of Probability, 28(1):481–507, 2000.
[9] Fumio Hiai and Dénes Petz. The Semicircle Law, Free Random Variables and Entropy,
volume 77 of Mathematical Surveys and Monographs. American Mathematical Society, 2000.
[10] Fumio Hiai, Dénes Petz, and Yoshimichi Ueda. Free transportation cost inequalities via
random matrix approximation. Probability Theory and Related Fields, 130(2):199–221, 2004.
[11] Michel Ledoux and Ionel Popescu. Mass transportation proofs of free functional inequalities,
and free Poincaré inequalities. Journal of Functional Analysis, 257(4):1175–1221, 2009.
[12] Elizabeth S. Meckes. The Random Matrix Theory of the Classical Compact Groups, volume
218 of Cambridge Tracts in Mathematics. Cambridge University Press, 2019.
[13] Edward B. Saff and Vilmos Totik. Logarithmic Potentials with External Fields, volume 316
of Grundlehren der mathematischen Wissenschaften. Springer, 1997.
[14] Dan Voiculescu. The analogues of entropy and of Fisher’s information measure in free
probability theory, I. Communications in Mathematical Physics, 155(1):71–92, 1993.
[15] Dan Voiculescu. The analogues of entropy and of Fisher’s information measure in free probability theory V: Noncommutative Hilbert transforms. Inventiones Mathematicae, 132(1):189–227,
1998.
[16] Antoni Zygmund. Trigonometric Series, volume I. Cambridge University Press, 3rd edition,
2002.

17
