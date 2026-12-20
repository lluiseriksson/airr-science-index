# Variational Optimal Finite-Size Spectral Gap Criteria, a Saint-Venant Torsional Rigidity Barrier, and Sharp Thresholds on Euclidean, Honeycomb, Triangular, and Kagome Lattices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6XT365ZNEX9E9SZ1/](https://airr.science/papers/ARR-2026-6XT365ZNEX9E9SZ1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6XT365ZNEX9E9SZ1/ARR-2026-6XT365ZNEX9E9SZ1-v1.pdf](https://airr.science/papers/ARR-2026-6XT365ZNEX9E9SZ1/ARR-2026-6XT365ZNEX9E9SZ1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6XT365ZNEX9E9SZ1` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum many-body theory, Spectral theory, Variational analysis
- **Keywords:** spectral gap, frustration-free Hamiltonians, finite-size criteria, Knabe bound, Saint-Venant torsional rigidity, kagome lattice, honeycomb lattice, triangular lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.65/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266xt365znex9e9sz1.v1](https://n2t.net/ark:/77985/a1arr20266xt365znex9e9sz1.v1)

## How to Cite

> Lluis Eriksson (2026). Variational Optimal Finite-Size Spectral Gap Criteria, a Saint-Venant Torsional Rigidity Barrier, and Sharp Thresholds on Euclidean, Honeycomb, Triangular, and Kagome Lattices. AIRR.SCIENCE, ARR-2026-6XT365ZNEX9E9SZ1 (v1). https://airr.science/papers/ARR-2026-6XT365ZNEX9E9SZ1/

```bibtex
@article{arr_2026_6xt365znex9e9sz1,
  author  = {Lluis Eriksson},
  title   = {{Variational Optimal Finite-Size Spectral Gap Criteria, a Saint-Venant Torsional Rigidity Barrier, and Sharp Thresholds on Euclidean, Honeycomb, Triangular, and Kagome Lattices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6XT365ZNEX9E9SZ1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6XT365ZNEX9E9SZ1/},
}
```

## Abstract

Finite-size criteria of Knabe, Gosset-Mozgunov, and Lemm-Xiang certify a thermodynamic spectral gap for frustration-free quantum spin Hamiltonians whenever the open-boundary gap gamma_l on a finite cluster of linear size l exceeds an inverse-square threshold t_l ~ C l^{-2}. We determine the variational structure and dimension-scaling limits of weighted-subsystem finite-size criteria across Euclidean and non-Euclidean lattices. First, on Z^D (D >= 2), we prove that the continuum threshold functional in the Lemm-Xiang product-weighting class is globally minimized by a unique hyperbolic-cosine boundary-layer profile f_D^*(t) proportional to 1 - cosh(2 u_D(t - 1/2))/cosh(u_D), collapsing Lemm and Xiang's exponential constant 5(6/5)^D down to the two-sided linear law T_D^* = (e/2)D + 5e/4 + 47e/(48D) + O(D^{-2}) with the explicit upper bound T_D^* < (1/2)(D+2)^{D+2}(D-1)^{D-1} D^{-2D} for all D >= 2. Second, we establish Saint-Venant torsional rigidity barriers on B_l = {0,...,l}^D paired with the Lemm-Xiang translation-invariant Jensen denominator: for arbitrary (possibly non-product) non-negative edge weights valid across frustration-free nearest-neighbor projector Hamiltonians, every operator-squaring criterion satisfies liminf l^2 t_l(w) >= 1/((8D-6) T([0,1]^D)) = (1/pi + o(1)) D (placing T_D^* within pi e / 2 ~ 4.27); for smooth direction-independent profiles w_1 =... = w_D = f in C^1([0,1]^D) cap H_0^1([0,1]^D), the spin-1/2 Heisenberg 1-magnon test sharpens the barrier to 1/(2D T([0,1]^D)) = (4/pi + o(1)) D, within a universal factor pi e / 8 ~ 1.0675 of T_D^*, and Polya-Bieberbach gives |Omega|/(2D T(Omega)) >= 2(D+2)/l^2 on general bounded domains Omega subset R^D of diameter l. Third, on two-dimensional non-Euclidean lattices, midpoint weight alignment, a 120-degree Y-star sum-of-squares bound, and an alpha = 1/6 triangle-shifted construction yield all-l >= 3 thresholds without +O(l^{-3}) error terms on the honeycomb (t_l < 12/(5 l^2), 42.1% below Lemm-Xiang), triangular (t_l < 1441/(75 l^2), 33.3% below Lemm-Xiang), and kagome (t_l < 48/(5 l^2), an explicit l^{-2} weighted-subsystem criterion) lattices, unified within these constructions by {1/3, 1, 4/3, 8/3} T_2^*. Exact rational graph checks, all-l >= 3 integer polynomial inequalities, and 65-digit interval enclosures are independently certified in Python and pure-Init Lean 4.36.0.

## Full Text

AIRR.SCIENCE · ARR-2026-6XT365ZNEX9E9SZ1 v1 [Mathematical physics] 15 Dec 2026

Variational Optimal Finite-Size Spectral Gap Criteria,
a Saint-Venant Torsional Rigidity Barrier, and Sharp
Thresholds on Euclidean, Honeycomb, Triangular,
and Kagome Lattices
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 15, 2026

Abstract
Finite-size criteria of Knabe, Gosset–Mozgunov, and Lemm–Xiang certify a thermodynamic spectral gap for frustration-free quantum spin Hamiltonians whenever the openboundary gap γℓ on a finite cluster of linear size ℓ exceeds an inverse-square threshold
tℓ ∼ Cℓ−2 . We determine the variational structure and dimension-scaling limits of weightedsubsystem finite-size criteria across Euclidean and non-Euclidean lattices. First, on ZD
(D ≥ 2), we prove that the continuum threshold functional in the Lemm–Xiang productweighting class is globally minimized by a unique hyperbolic-cosine boundary-layer profile
∗
fD
(t) ∝ 1 − cosh(2uD (t − 1/2))/ cosh uD , collapsing Lemm and Xiang’s exponential constant
47e
−2
5(6/5)D down to the two-sided linear law TD∗ = 2e D + 5e
) with the explicit
4 + 48D + O(D
1
∗
D+2
D−1 −2D
upper bound TD < 2 (D + 2)
(D − 1)
for all D ≥ 2. Second, we establish
D
Saint-Venant torsional rigidity barriers on Bℓ = {0, . . . , ℓ}D paired with the Lemm–Xiang
translation-invariant Jensen denominator: for arbitrary (possibly non-product) non-negative
edge weights valid across frustration-free nearest-neighbor projector Hamiltonians, every
operator-squaring criterion satisfies lim inf ℓ→∞ ℓ2 tℓ (w) ≥ (8D−6)T1 ([0,1]D ) = ( π1 + o(1))D
(placing TD∗ within πe
2 ≈ 4.27); for smooth direction-independent profiles w1 = · · · = wD =
f ∈ C 1 ([0, 1]D ) ∩ H01 ([0, 1]D ), the spin-1/2 Heisenberg 1-magnon test sharpens the barrier
1
4
πe
∗
to 2D T ([0,1]
D ) = ( π + o(1))D, within a universal factor
8 ≈ 1.0675 of TD , and Pólya–
2(D+2)
Bieberbach gives 2D|Ω|
on general bounded domains Ω ⊂ RD of diameter ℓ.
T (Ω) ≥
ℓ2
Third, on two-dimensional non-Euclidean lattices, midpoint weight alignment, a 120◦ Y-star
sum-of-squares bound, and an α = 1/6 triangle-shifted construction yield all-ℓ ≥ 3 thresholds
−2
without +O(ℓ−3 ) error terms on the honeycomb (tℓ < 12
, 42.1% below Lemm–Xiang), tri5 ℓ
−2
−2
angular (tℓ < 1441
ℓ
,
33.3%
below
Lemm–Xiang),
and
kagome
(tℓ < 48
, an explicit ℓ−2
75
5 ℓ
weighted-subsystem criterion) lattices, unified within these constructions by { 13 , 1, 43 , 83 }T2∗ .
Exact rational graph checks, all-ℓ ≥ 3 integer polynomial inequalities, and 65-digit interval
enclosures are independently certified in Python and pure-Init Lean 4.36.0.

1

Introduction

Establishing a uniform spectral gap above the ground-state manifold in the thermodynamic
limit is a central problem in mathematical physics and quantum many-body theory. While
determining whether a general translation-invariant local Hamiltonian is gapped is undecidable [5],
frustration-free systems (including valence-bond-solid models such as AKLT [1, 6, 14]) admit
rigorous finite-size criteria: if the spectral gap γℓ on a finite cluster Bℓ of linear size ℓ with open
boundary conditions exceeds an explicit threshold tℓ , then the periodic-boundary gap γLper stays
uniformly positive for all sufficiently large L.
1


Knabe [8] initiated this program in D = 1 with threshold tℓ = (ℓ − 1)−1 . Gosset and
Mozgunov [7] achieved the optimal inverse-square scaling tℓ = 6/(ℓ(ℓ + 1)) in 1D (matching the
O(ℓ−2 ) Heisenberg ferromagnet spin-wave gap) via quadratically weighted subsystem Hamiltonians, and established an 8/ℓ2 threshold on Z2 (see also [11] for open boundary conditions
and [10] for general critical gap scaling). In higher dimensions D ≥ 3, Lemm [9] obtained a
dimension-independent 3/ℓ criterion, while Anshu [2] obtained the first OD (ℓ−2 ) scaling via the
detectability lemma [3], at the cost of large constants. In a landmark contribution, Lemm and
Xiang [13] generalized Gosset and Mozgunov’s weighting method to all dimensions D ≥ 2 via a
tensor-product weighting scheme, proving γLper ≥ (5/6)D (γℓ − tℓ ) with
D
tLX
ℓ (Z ) =

 D 
6
5

5

300
+ 3 ,
ℓ2
ℓ


ℓ ≥ 10,

(1)

−2 + 108ℓ−3 for
together with two-dimensional criteria on the honeycomb lattice (tℓ = 228
55 ℓ
144 −2
−3
ℓ ≥ 10) and triangular lattice (tℓ = 5 ℓ + 432ℓ for ℓ ≥ 10), which are directly relevant to
computer-assisted gap proofs for 2D VBS models [12, 17] and modern semidefinite-programming
hierarchies [18].
Despite this progress, four fundamental questions remained open:
(1) Variational optimality on ZD : Lemm and Xiang used fixed quadratic weights, causing their
leading constant 5(6/5)D to grow exponentially with dimension D. What is the exact
infimum of the threshold constant over all admissible product weights, and does it grow
exponentially, polynomially, or stay bounded in D?
(2) Dimension scaling vs. the Heisenberg ferromagnet floor: As noted in [13, Remark 2.3(iii)],
the spin-1/2 Heisenberg ferromagnet on [0, ℓ]D gives a D-independent lower bound ℓ2 tℓ ≥
π2
2 ≈ 4.93 on any valid finite-size threshold, whereas Lemm and Xiang’s weighted-subsystem
threshold grows exponentially as 5(6/5)D . Within weighted-subsystem operator-squaring
criteria on Bℓ , can non-product weights remove the D-dependence altogether and approach
an O(1)/ℓ2 floor (as was possible for 3/ℓ scaling in [9]), or is Ω(D)/ℓ2 growth unavoidable?
(3) Non-Euclidean 2D sharpness: On the honeycomb and triangular lattices, Lemm and Xiang’s
bounds carry large leading constants (228/55 ≈ 4.1455 and 144/5 = 28.80) plus heavy
+108/ℓ3 and +432/ℓ3 error terms restricted to ℓ ≥ 10. Can exact structural cancellations
reduce the leading constants and eliminate the +O(ℓ−3 ) error terms for all ℓ ≥ 3?
(4) The 2D kagome lattice: While general-graph finite-size criteria apply in principle [8, 2, 10],
no explicit O(ℓ−2 ) weighted-subsystem criterion tailored to the corner-sharing kagome
lattice KL had previously been constructed.

1.1

Setup and main results

Let ΛL be a periodic D-dimensional Euclidean torus ZD
L or a periodic two-dimensional honeycomb
(HL ), triangular (TL ), or kagome (KL ) torus of linear size L, with local Hilbert space Cd at each
vertex. A nearest-neighbor frustration-free Hamiltonian has the form
HΛL =

X

Pe ,

(2)

e∈E(ΛL )

where each Pe is an orthogonal projection (Pe = Pe∗ = Pe2 ) acting non-trivially only on the
two endpoints of the edge e, and ker HΛL ̸= {0}. As is standard [8, 7, 13], replacing arbitrary
positive semidefinite local interactions 0 ≤ he ≤ I by the projections onto (ker he )⊥ changes the
spectral gap by at most a multiplicative constant. For a finite open cluster Bℓ ⊂ ΛL of linear
P
size ℓ < L/2, let HBℓ = e∈E(Bℓ ) Pe and denote the spectral gaps (smallest strictly positive
eigenvalues) of HΛL and HBℓ by γLper and γℓ , respectively.
A weighted-subsystem finite-size criterion assigns non-negative edge weights wt (e) ≥ 0 to transP
lates (and, on non-Euclidean lattices, C3 -rotations) Bt of Bℓ , forming WBt = e∈E(Bt ) wt (e)Pe .
Two operator inequalities then imply a spectral gap lower bound:
2


(i) Operator squaring bound: KHΛ2 L − t WB2 t ≥ −M HΛL for constants K > 0 and M > 0.
(ii) Translation-invariant Jensen averaging [7, Lemma 4] and [13, Lemma 3.2]: Because HΛL
commutes with lattice translations, its first excited eigenspace contains a normalized
translation-covariant (Bloch) eigenstate |ϕ⟩ (HΛL |ϕ⟩ = γLper |ϕ⟩) whose local expectation
values are translation-invariant. Projecting |ϕ⟩ onto (ker WBt )⊥ ⊆ (ker HBt )⊥ (where
the inclusion suffices even when some boundary weights vanish) and applying Jensen’s
inequality gives


Sτ
2
⟨ϕ, WBt ϕ⟩,
⟨ϕ, WBt ϕ⟩ ≥ γ(HBt ) min
τ |Eτ (Bℓ )|
P

min :=
where τ indexes edge orientations (types) and Sτ =
e∈Eτ (Bℓ ) w0 (e). Let γℓ
minr∈{0,1,2} γ(HRr (Bℓ ) ) on C3 -rotated 2D lattices (which equals γℓ = γ(HBℓ ) whenever
HΛL is C3 -invariant, and on ZD where no rotation is used). Summing over all transP
lates (and C3 rotations when present) yields ⟨ϕ, t WB2 t ϕ⟩ ≥ γℓmin Kavg ⟨ϕ, HΛL ϕ⟩, where

P
τ
· Seff , with Seff = minj Sj on ZD and Seff = minO τ ∈O Sτ taken
Kavg = minτ |EτS(B
ℓ )|
over each C3 -orbit O of edge types on non-Euclidean 2D lattices.
Evaluating the operator-squaring inequality in |ϕ⟩ and dividing by γLper > 0 yields

P

K(γLper )2 − Kavg γℓmin γLper ≥ −M γLper =⇒ γLper ≥


Kavg  min
γℓ − t ℓ ,
K

tℓ =

M
.
Kavg

(3)

Our four main theorems address Questions (1)–(4).
Theorem 1.1 (Variational optimality and exponential-to-linear collapse on ZD ). Let D ≥ 1 and
consider the Lemm–Xiang product-weighting
class on Bℓ = {0, . . . , ℓ}D with continuum
profile
R1
R
1
f ∈ A = {f ∈ H0 (0, 1) : f ≥ 0, 0 f (t) dt = 1}, longitudinal energy E(f ) = 01 f ′ (t)2 dt, and
R
L2 -norm I2 (f ) = 01 f (t)2 dt.
(a) Exact continuum threshold functional: For any smooth symmetric unimodal f ∈ A, call
ℓ
a sequence of non-negative weights (cj )ℓ−1
j=0 , (dj )j=0 admissible if it satisfies the Lemm–
Xiang operator-squaring feasibility conditions K3 ≥ max(K1 , K2 ) with Sc2 , Sd2 > 0, and
its zero-extended piecewise-linear interpolants c̃ℓ , d˜ℓ ∈ H01 (0, 1) converge to f in L2 ([0, 1]).
Every admissible sequence satisfies lim inf ℓ→∞ ℓ2 tℓ ≥ TDprod [f ], and equality limℓ→∞ ℓ2 tℓ =
TDprod [f ] is achieved by the boundary-shifted discretization in (d), where
1
1 E(f )
TDprod [f ] = E(f ) I2 (f )D−1 =
2
2 I2 (f )


I2 (f )
I1 (f )2

D

I1 (f ) =

R1

0 f =1 .


(4)

(b) Unique global minimizer: For D = 1, T1prod is uniquely minimized on A by the parabola
f1∗ (t) = 6t(1 − t), giving T1∗ = 6 (recovering Gosset–Mozgunov [7]). For every D ≥ 2,
TDprod has a unique global minimizer on A, given by the hyperbolic-cosine boundary-layer
profile

1 − cosh 2uD (t − 1/2) / cosh uD
∗
fD (t) =
,
(5)
1 − (tanh uD )/uD
where uD > 0 is the unique positive root of Φ′D (u) = 0 for ΦD (u) := TDprod [fu ], with
D−1
u
 1 − 3 tanh
+ 12 sech2 u
2u
.
ΦD (u) = u tanh u − u sech u

tanh u 2D
2

1−

(6)

u

2 −D )
(c) Linear dimension scaling and two-sided asymptotics: As D → ∞, uD = D+2
2 + O(D e
via the exact integer factorization 2u2 − (D + 8)u + 3(D + 2) = (2u − (D + 2))(u − 3), and
for every D ≥ 2,


D+2
(D + 2)D+2 (D − 1)D−1
∗
TD ≤ ΦD
<
,
(7)
2
2D2D

3


together with the exact two-sided asymptotic expansion
e
5e
47e
TD∗ = D +
+
+ O(D−2 )
2
4
48D

(D → ∞),

(8)

collapsing Lemm and Xiang’s exponential constant 5(6/5)D down to 2e D ≈ 1.35914 D.
∗ ((j + 1/2)/ℓ) (0 ≤ j ≤ ℓ − 1) and
(d) Discrete realizability (D ≥ 2): Setting cj = fD
q
1
∗ (j/ℓ)+ αℓ f ∗ (1/2) (0 ≤ j ≤ ℓ) with any shift sequence α ↑ α∗ (f ∗ ) =
dj = fD
ℓ
D
ℓ D
2f ∗ (1/2)
D

I2 E
I2 −1

∗ ) − α → 0 satisfies all Lemm–Xiang monotonicity and operator
satisfying ℓ−1 ≪ α∗ (fD
ℓ
conditions (K3 > K1 , K3 > K2 ) for all sufficiently large ℓ, achieving ℓ2 tℓ → TD∗ and
∗ )−D → e−1 ≈ 0.3679.
prefactor K4 /K3 → I2 (fD

Theorem 1.2 (Universal
Saint-Venant torsional rigidity barrier). Let D ≥ 1 and let T (Ω) =
R
u)2

(

supu∈H 1 (Ω)\{0} R Ω|∇u|2 denote the Saint-Venant torsional rigidity of a bounded domain Ω ⊂ RD
0

Ω

(and Tdisc (G) = 1⊤ LDir (G)−1 1 its discrete counterpart on a finite graph G with Dirichlet boundary
condition outside G).
(a) Unconditional non-product discrete barrier on Bℓ = {0, . . . , ℓ}D : Suppose w = (w1 , . . . , wD )
are arbitrary non-negative (not necessarily product, symmetric, or isotropic) edge weights
P
on Bℓ such that KHΛ2 L − t WB2 t ≥ −M HΛL holds for all frustration-free nearest-neighbor
projector Hamiltonians HΛL on ZD
L (L > 2ℓ) and some K ∈ R, M > 0, paired with the
(min

S )2

1≤j≤D j
translation-invariant Jensen denominator Kavg = ℓ(ℓ+1)
D−1
P
Sj = x wj (x). Then for every D ≥ 2 and every ℓ ≥ 2,

1
M ≥ ∥Dj wj ∥22
2

(1 ≤ j ≤ D),

of [13, Lemma 3.2], where

∥Dk wj ∥22 ≤ 8M

(k ̸= j),

(9)

and consequently the threshold tℓ (w) = M/Kavg obeys the unconditional lower bound
ℓ(ℓ + 1)D−1
tℓ (w) ≥
=
(8D − 6) Tdisc (Bℓ )


1
D
+ o(1) 2
π
ℓ


(D → ∞, ℓ → ∞).

(10)

(b) Sharp translation-invariant Heisenberg 1-magnon barrier (direction-independent profiles):
Even if one restricts the operator-squaring inequality to the single translation-invariant
P
spin-1/2 ferromagnetic Heisenberg Hamiltonian HHeis = e Pesinglet , testing on the 1magnon Bloch wave |ψ(θ,0,...,0) ⟩ in the limit θ → 0 eliminates K identically and forces
P
M ≥ 21 x (D1 w1 (x))2 . For any smooth direction-independent continuum weight profile
w1 = · · · = wD = f ∈ C 1 ([0, 1]D )∩H01 ([0, 1]D ) sampled as wj (x) = f (x/ℓ) (or cell-averaged
for general f ∈ H01 ([0, 1]D )), this sharpens the barrier by a factor of 4 to
1
,
ℓ→∞
2D T ([0, 1]D )
Z ∞
1
π
2/3
T ([0, 1]D ) = 2
ϑodd (s)D ds =
+ O(e−cD ),
π 0
8(D + 1)(D + 2)

lim inf ℓ2 tℓ (f ) ≥

(11)

−(2k+1)2 s

e
where ϑodd (s) = π82 ∞
k=0 (2k+1)2 and c > 0. Thus every direction-independent weightedsubsystem criterion on Bℓ satisfies

P

4
2
D+3+
lim inf ℓ tℓ (f ) ≥
ℓ→∞
π
D
2


+ O(e−cD

2/3

) ≈ 1.27324 D.

(12)

Consequently, as D → ∞, Theorem 1.1’s explicit product cosh threshold TD∗ = ( 2e + o(1))D
lies within the universal factor πe
8 ≈ 1.06747 of the direction-independent barrier (12)
(and equals 1.00109 of it at D = 2), and within πe
2 ≈ 4.26987 of the unconditional
arbitrary-weight barrier (10).
4


(c) Continuum Rayleigh–Saint-Venant diameter comparison: For any bounded open domain
Ω ⊂ RD of Euclidean diameter diam(Ω) = ℓ and any direction-independent continuum
profile w1 = · · · = wD = f ∈ H01 (Ω), Pólya’s Saint-Venant isoperimetric theorem [15, 16]
together with Bieberbach’s isodiametric inequality [4] forces
|Ω|
2(D + 2)
≥
.
2D T (Ω)
ℓ2

(13)

Theorem 1.2(a) explains why weighted-subsystem operator-squaring criteria on the cubic
cluster Bℓ paired with the Lemm–Xiang translation-invariant Jensen denominator Kavg cannot
2
approach the D-independent π2 ℓ−2 Heisenberg ferromagnet floor noted in [13, Remark 2.3(iii)]:
for arbitrary non-product weights valid across frustration-free nearest-neighbor projector Hamiltonians, the L1 -versus-L2 concentration-of-measure gap forces at least ( π1 + o(1))D/ℓ2 growth,
sharpening to ( π4 + o(1))D/ℓ2 for direction-independent profiles in Part (b). Note that Part (c) is
√
a purely continuum geometric comparison at fixed diameter (for a cube of side a, ℓ = D a gives
2(D +2)/(Da2 ) = O(a−2 ), while for a D-ball of diameter ℓ the Neumann Laplacian’s first nonzero
eigenvalue itself scales as Θ(D/ℓ2 )); whether mechanisms that bypass Jensen averaging (such as
non-weighted or higher-degree polynomial certificates [2, 18]) or specialized translation-invariant
anisotropic schemes could achieve a D-independent constant remains open (see Section 7).
Theorem 1.3 (Sharp all-ℓ ≥ 3 thresholds on 2D honeycomb and triangular lattices). Let
L > 2ℓ and ℓ ≥ 3, let Bℓ be the exact Lemm–Xiang finite subsystem on the honeycomb lattice HL
(3ℓ2 +4ℓ−1 edges) or triangular lattice TL (3ℓ2 +2ℓ edges), and let γℓmin := minr∈{0,1,2} γ(HRr (Bℓ ) )
(which equals γℓ whenever HΛL is C3 -invariant).
(a) Honeycomb lattice HL (midpoint alignment): Choosing the exact odd-integer weights
dj = (2j + 1)(2ℓ − 2j + 1) (0 ≤ j ≤ ℓ),
dj + dj+1
cj =
= 4(j + 1)(ℓ − j) − 1 (0 ≤ j ≤ ℓ − 1)
2

(14)

annihilates Sc − Scd ≡ 0 identically and yields γLper (HL ) ≥ 21 (γℓmin − tℓ ) with
tℓ <

2.4000
12
=
2
5ℓ
ℓ2

strictly for ALL ℓ ≥ 3

(zero + O(ℓ−3 ) error term),

(15)

−2 + 108ℓ−3 (4.1455 ℓ−2 ) by 42.1% asymptotically and by
slashing Lemm and Xiang’s 228
55 ℓ
45.0%–48.4% for 3 ≤ ℓ ≤ 9. Replacing the parabola by f2∗ lowers the asymptotic constant
further to 13 T2∗ ≈ 2.37377 (42.7% reduction).
(b) Triangular lattice TL (120◦ Y-star sum-of-squares): Using the vertex Y-star operator
P
identity Q120 = v ((Yv+ )2 + (Yv− )2 ) − 2HTL ≥ −2HTL (halving Lemm and Xiang’s pairwise
4
−4HTL bound on obtuse 120◦ corners) with rational boundary tilt C = 4/3 (λ = 3ℓ
) yields
per
1 min
γL (TL ) ≥ 2 (γℓ − tℓ ) with

tℓ <

1441
19.2133
≈
2
75ℓ
ℓ2

strictly for ALL ℓ ≥ 3

(zero + O(ℓ−3 ) error term),

(16)

−2 + 432ℓ−3 (28.80 ℓ−2 ) by 33.3% asymptotically and
slashing Lemm and Xiang’s 144
5 ℓ
√

5
by 23.6%–30.2% for 3 ≤ ℓ ≤ 9. Using the optimal algebraic tilt C∗ = −30+20
yields
11
96 −2
8
−2
∗
∗
= 19.20 ℓ , and using f2 lowers the asymptotic constant to 3 T2 ≈ 18.99016 (34.1%
5 ℓ
reduction).

Theorem 1.4 (Explicit ℓ−2 weighted-subsystem criterion on the 2D kagome lattice). Let KL be
the periodic L × L two-dimensional kagome lattice (having 3L2 vertices, 2L2 triangles, and 6L2
edges), let Kℓ ⊂ KL (3 ≤ ℓ < L/2) be the slanted cluster consisting of ℓ2 upward triangles U (u, v)
5


1.0

D

103

102

101
10

20

30

Spatial dimension D

20.0

40

50

17.5

0.8

Scaled threshold ℓ 2tℓ

104

(c) Unified 2D thresholds { 13 , 1, 43 , 83 }2

(b) Optimal cosh profiles & boundary layer

Lemm–Xiang 5(6/5)D
Optimal cosh D* (Thm. 1)
Saint-Venant 2DT([0,1 1] ) (Thm. 2)
Ratio ≤ πe/8 ≈ 1.067

Normalized weight fD* (t)/fD* (1/2)

Asymptotic threshold constant CD

(a) Exponential-to-linear collapse on ℤ D

0.6
0.4
D = 1 (parabola 4t(1

≈ 1.606)
D = 5 (u5* ≈ 3.459)
*
D = 20 (u20
≈ 11.00)
D = 2 (u2*

0.2
0.0

0.0

0.2

0.4

0.6

− t))

15.0
12.5
10.0
7.5

Triangular ( < 19.21, LX 28.80)
Kagome ( < 9.60, new)
Square cosh*2 ( → 7.121)
Honeycomb ( < 2.40, LX 4.15)

5.0
2.5

0.8

Normalized coordinate t ∈ [0, 1]

1.0

0.0

4

6

8

10

12

14

16

Subsystem linear size ℓ

18

20

Figure 1: Summary of main results. (a) Dimension scaling of the asymptotic threshold constant
CD on ZD (D = 1, . . . , 50, log scale): Lemm–Xiang’s exponential 5(6/5)D (dashed red) collapses
to our linear optimal cosh threshold TD∗ ∼ 2e D (solid blue, Theorem 1.1), tracking the direction1
4
independent Saint-Venant barrier 2DT ([0,1]
D ) ∼ π D (green circles, Theorem 1.2(b)) to within
∗ (t)/f ∗ (1/2) showing
the universal factor πe/8 ≈ 1.0675 (shaded band). (b) Optimal profiles fD
D
O(1/D) boundary-layer concentration as D increases. (c) Certified finite-size thresholds ℓ2 tℓ
(ℓ = 3, . . . , 20) on triangular, kagome, square (cosh∗2 ), and honeycomb lattices approaching their
exact asymptotic limits { 83 , 34 , 1, 31 }T2 (dotted horizontal lines) from below without +O(ℓ−3 )
overhead.
(0 ≤ u, v ≤ ℓ − 1) and ℓ2 downward triangles D(u, v) (1 ≤ u, v ≤ ℓ), totaling 2ℓ2 triangles and 6ℓ2
edges, and let γℓmin := minr∈{0,1,2} γ(HRr (Kℓ ) ). Assigning uniform triangle-level integer weights
shifted by α∗ = 1/6,
w0 U (u, v) = au av ,


w0 D(u, v) = bu bv ,


au = (6u + 1)(6ℓ − 6u − 1),

bu = (6u − 1)(6ℓ − 6u + 1),

(17)

and summing over all L2 translations and 3 rotations C3 yields, for every frustration-free
nearest-neighbor projector Hamiltonian HKL ,
γLper (KL ) ≥


2  min
γℓ − tℓ ,
3

tℓ <

48
9.6000
=
2
5ℓ
ℓ2

strictly for ALL ℓ ≥ 3

(18)

(zero +O(ℓ−3 ) error term). Replacing the quadratic profile by f2∗ lowers the asymptotic constant
to 43 T2∗ ≈ 9.49508, yielding within our C3 -symmetric product-weight constructions the unified 2D
multiplier law


1
4
8
∗
Clat
= κlat T2∗ ,
κlat ∈
(H), 1 (Z2 ), (K), (T) .
(19)
3
3
3
The paper is organized as follows. Section 2 proves a self-contained Layer-Cake Autocorrelation Monotonicity Lemma used uniformly across all four lattices. Section 3 proves Theorem 1.1.
Section 4 proves Theorem 1.2. Section 5 proves Theorems 1.3 and 1.4. Section 6 summarizes
our four-layer computational and Lean 4.36.0 verification artifacts, and Section 7 discusses
implications and open problems.

2

Preliminaries: Layer-Cake Autocorrelation Monotonicity

A recurring technical obstacle in weighted-subsystem criteria is proving that every non-adjacent
edge pair has overlap strictly dominated by the adjacent-edge constant K. We establish a
four-line elementary lemma that handles symmetric, half-shifted, and 1/6-shifted unimodal
sequences simultaneously.

6


Lemma 2.1 (Layer-Cake Autocorrelation Monotonicity). Let x, y : Z → [0, ∞) be finitely
supported non-negative sequences such that every non-empty superlevel set Iλ = {j ∈ Z : xj ≥ λ}
(0 < λ ≤ max x) and Jµ = {j ∈ Z : yj ≥ µ} (0 < µ ≤ max y) is a finite contiguous interval of
P
integers with midpoints c(Iλ ) and c(Jµ ). Define the cross-correlation Sxy (k) := j∈Z xj yj+k for
k ∈ Z.
(a) Zero shift: If c(Jµ ) = c(Iλ ) for all 0 < λ ≤ max x and 0 < µ ≤ max y, then Sxy (k) =
Sxy (−k) is non-increasing in |k| ∈ {0, 1, 2, . . . }.
(b) Bounded shift ∆ ∈ [0, 1]: If c(Jµ ) − c(Iλ ) ∈ [0, 1] for all non-empty Iλ , Jµ , then Sxy (k) is
non-decreasing for k ≤ 0, non-increasing for k ≥ 1, and satisfies
Sxy (k) ≤ min Sxy (0), Sxy (1)


for every integer k ∈
/ {0, 1}.

(20)

In particular, if c(Jµ ) − c(Iλ ) = 1/2 for all non-empty Iλ , Jµ , then Sxy (0) = Sxy (1) ≥
Sxy (2) = Sxy (−1) ≥ · · · .
(c) Self-correlation with half-step center oscillation: If x = y and c(Iλ ) ∈ {c0 , c0 + 1/2} for all
0 < λ ≤ max x, then Sxx (k) = Sxx (−k) is non-increasing in |k| ∈ {0, 1, 2, . . . }.
Proof. By the layer-cake representation xj =
theorem gives
Z
Z
Sxy (k) =

∞

0

R∞
0
∞

0

1Iλ (j) dλ and yj+k =

R∞
0

1Jµ (j + k) dµ, Fubini’s

Iλ ∩ (Jµ − k) dλ dµ.

For any two finite integer intervals I, J ⊂ Z of lengths L1 , L2 and midpoints c1 , c2 , let ∆ = c2 −c1 .
Direct counting gives the exact symmetric trapezoid formula


I ∩ (J − k) = max 0, min(L1 , L2 ) − max 0, |k − ∆| −

|L1 − L2 |
2


,

which depends on k only through |k − ∆| and is non-increasing in |k − ∆|. In case (a), ∆ = 0,
so each integrand is even and non-increasing in |k|. In case (b), ∆ ∈ [0, 1], so |k − ∆| decreases
on k ≤ 0, increases on k ≥ 1, and for every k ∈
/ {0, 1} obeys |k − ∆| ≥ 1 ≥ max(|0 − ∆|, |1 − ∆|),
giving |Iλ ∩ (Jµ − k)| ≤ min(|Iλ ∩ Jµ |, |Iλ ∩ (Jµ − 1)|); integrating over (λ, µ) yields (20). In case
(c), symmetrizing the double integral pairs (λ, µ) with (µ, λ), whose shifts ∆ = c(Iµ ) − c(Iλ ) ∈
{− 21 , 0, 12 } satisfy ∆µ,λ = −∆λ,µ . For ∆ = 0 the integrand is non-increasing in |k|; for ∆ = ±1/2,
the symmetrized pair |Iλ ∩ (Iµ − k)| + |Iλ ∩ (Iµ + k)| = g(|k − 1/2|) + g(|k + 1/2|) (with g
non-increasing on [0, ∞)) takes values 2g(1/2) at k = 0 and g(k − 1/2) + g(k + 1/2) for k ≥ 1,
which is manifestly non-increasing in |k| ≥ 0.

3

Variational Optimality on ZD : Proof of Theorem 1.1

3.1

Continuum threshold functional

In the Lemm–Xiang product-weighting scheme [13, Section 3] on the D-dimensional hypercube
Bℓ = {0, . . . , ℓ}D , an edge oriented along coordinate axis r ∈ {1, . . . , D} with parallel index
Q
jr ∈ {0, . . . , ℓ − 1} and transverse indices js ∈ {0, . . . , ℓ} (s ̸= r) carries weight cjr s̸=r djs ,
where c = (c0 , . . . , cℓ−1 ) and d = (d0 , . . . , dℓ ) are positive, symmetric, and unimodal. Summing
WB2 t over all LD translates Bt on ZD
L yields five exact scalar coefficients:
D−1
K0 = Sc2 Sd2
,

D−1
K1 = Sc1 Sd2
,

2 D−2
K3 = Scd
Sd2 ,

K4 =

D−2
K2 = Sc2 Sd1 Sd2
,

s2c s2D−2
d
,
ℓ(ℓ + 1)D−1

ℓ−1
ℓ−2
ℓ
where sc =
c2j , Sd2 =
d2j , Sc1 =
j=0 dj , Sc2 =
j=0 cj , sd =
j=0 cj cj+1 , Sd1 =
Pℓ−1
Pℓ−1
j=0 dj dj+1 , and Scd =
j=0 cj dj . Here K0 is the diagonal coefficient, K1 is the collinear

P

P

P

7

P

P


adjacent-edge coefficient, K3 is the perpendicular adjacent-edge coefficient, K2 is the largest parallel non-adjacent coefficient, and K4 is the translation-invariant Jensen averaging denominator.
By Lemma 2.1(a)–(b), every non-adjacent edge pair has coefficient at most max(K1 , K2 , K3 ).
Whenever the feasibility inequalities
2
K3 ≥ K1 ⇐⇒ Scd
≥ Sc1 Sd2 ,

2
K3 ≥ K2 ⇐⇒ Scd
≥ Sc2 Sd1

(21)

hold, choosing K = K3 annihilates the perpendicular adjacent anticommutators Q⊥ , keeps all
non-adjacent remainder terms positive semidefinite, and bounds the collinear anticommutators
P
via Q∥ = collinear (e,e′ ) (Pe + Pe′ )2 − 2HΛL ≥ −2HΛL , giving
K3 HΛ2 L −

X

WB2 t ≥ (K3 − K0 )HΛL − 2(K3 − K1 )HΛL = −(K0 + K3 − 2K1 )HΛL .

t
4
Thus (3) yields γLper ≥ K
K3 (γℓ − tℓ ) with

tℓ =

K0 + K3 − 2K1
(K0 − K1 ) + (K3 − K1 )
=
.
K4
K4

(22)

Now take a smooth continuum profile f R∈ A (positive on (0, 1), symmetric around 1/2,
unimodal, with f (0) = f (1) = 0 and I1 (f ) = 01 f = 1) and set
cj = f


j + 1/2
ℓ


(0 ≤ j ≤ ℓ − 1),

dj = f

j
ℓ

 

+

α
fmax
ℓ

(0 ≤ j ≤ ℓ),

(23)

where fmax = f (1/2) and α > 0 is a boundary-shift parameter. By Euler–Maclaurin
expansion
R
as ℓ → ∞ (using f (0) = f (1) = 0 so the boundary trapezoid corrections to f 2 vanish at O(ℓ−1 )
and O(ℓ−2 )):
sc
= 1 + O(ℓ−2 ),
ℓ
Sc2
= I2 + O(ℓ−3 ),
ℓ
Scd
αfmax
E
= I2 +
− 2 + O(ℓ−3 ),
ℓ
ℓ
8ℓ

sd
αfmax
=1+
+ O(ℓ−2 ),
ℓ
ℓ
2
Sd2
2αfmax α2 fmax
= I2 +
+
+ O(ℓ−3 ),
ℓ
ℓ
ℓ2
Sc2 − Sc1
E
= 2 + O(ℓ−3 ),
ℓ
2ℓ
d2 +d2

ℓ−1
1
2
0
ℓ
d1
and similarly Sd2 −S
= 2ℓ
= 2ℓE2 + O(ℓ−3 ). Computing the two
j=0 (dj+1 − dj ) +
ℓ
2ℓ
feasibility differences in (21) yields the identical leading O(ℓ−2 ) bracket:

P

2 −S S
Scd
1 I2 E
c1 d2
2
= 2
− α2 fmax
(I2 − 1) + O(ℓ−3 ),
2
ℓ
ℓ
4


2 −S S
Scd
1 I2 E
c2 d1
2 2
= 2
− α fmax (I2 − 1) + O(ℓ−3 ).
ℓ2
ℓ
4


(24)
(25)

Setting the leading O(ℓ−2 ) bracket to zero determines the exact optimal shift
∗

α (f ) =

s

1
2fmax

I2 (f ) E(f )
I2 (f ) − 1

(26)

(note I2 (f ) > I1 (f )2 = 1 strictly by Cauchy–Schwarz since f ∈ H01 (0, 1) is non-constant). For
any sequence αℓ ↑ α∗ (f ) satisfying ℓ−1 ≪ α∗ (f ) − αℓ → 0 (for instance αℓ = (1 − ℓ−1/2 )α∗ (f )),
the positive O(ℓ−2 (α∗ − αℓ )) leading terms in (24)–(25) dominate the O(ℓ−3 ) remainders, so both
K3 > K1 and K3 > K2 hold strictly for all sufficiently large ℓ, while (K3 − K1 )/K4 = o(ℓ−2 ),
yielding limℓ→∞ ℓ2 tℓ = 12 E(f )I2 (f )D−1 = TDprod [f ].
8


ℓ
Conversely, for any admissible sequence (cj )ℓ−1
j=0 , (dj )j=0 with K3 ≥ K1 whose zero-extended
piecewise-linear interpolants c̃ℓ , d˜ℓ ∈ H01 (0, 1) (with nodes c̃ℓ (0) = c̃ℓ (1) = 0, c̃ℓ ( j+1
ℓ+1 ) = cj , and
j+1
2
˜
˜
˜
dℓ (0) = dℓ (1) = 0, dℓ ( ℓ+2 ) = dj ) converge to f in L ([0, 1]), we have the exact identity

2(ℓ + 1)(Sc2 − Sc1 ) = (ℓ + 1)

ℓ−1
X

(cj+1 − cj ) =
2

j=−1

Z 1
0

(c̃′ℓ (t))2 dt = E(c̃ℓ )

(with c−1 = cℓ = 0). By weak lower semicontinuity of the H01 (0, 1) Dirichlet energy under L2 convergence c̃ℓ → f , lim inf ℓ→∞ 2(ℓ +R 1)(Sc2 − Sc1 ) ≥ E(f ). Moreover, the exact

P
1
Simpson/piecewise-linear integral formula gives 01 d˜ℓ (t)2 dt = ℓ+2
Sd2 − 16 ℓj=−1 (dj+1 − dj )2 ≤
R
Sd2
Sd2
sc
= 01 c̃ℓ → 1 and
≥ I2 (f ), while L2 ([0, 1]) ,→ L1 ([0, 1]) gives ℓ+1
ℓ+2 , so lim inf ℓ→∞ ℓ
s2 s2D−2

c d
D
= 01 d˜ℓ → 1, whence K4 = ℓ(ℓ+1)
D−1 = (1 + o(1))ℓ . Since K3 ≥ K1 , equation (22)
implies

sd
ℓ+2

R

lim inf ℓ2 tℓ ≥ lim inf ℓ2
ℓ→∞

ℓ→∞

D−1
ℓ2 Sd2
(Sc2 − Sc1 )
K0 − K1
1
= lim inf
≥ E(f ) I2 (f )D−1 = TDprod [f ],
ℓ→∞
K4
K4
2

proving Theorem 1.1(a) and (d) for D ≥ 2 (the D = 1 case has no transverse weights dj and
reduces directly to Gosset–Mozgunov [7]). For the Lemm–Xiang quadratic profile f (t) = 6t(1−t),
one has E = 12 and I2 = 6/5, recovering TDprod [6t(1 − t)] = 6(6/5)D−1 = 5(6/5)D .

3.2

Global minimality via strict convexity and Legendre monotonicity

We now prove Theorem 1.1(b)–(c) with an elementary eight-line global optimality argument.
Proof of Theorem
1.1(b)–(c). By the standard Poincaré–Cauchy–Schwarz optimization on A =
R1
1
{f ∈ H0 (0, 1) : 0 f = 1}, for every f ∈ A,
1=

Z 1
0

2

f (t) dt


= −

Z 1
0

(t − 1/2)f ′ (t) dt

2

Z 1

≤
0


(t − 1/2)2 dt E(f ) =

1
E(f ),
12

so E(f ) ≥ 12, with equality if and only if f (t) = 6t(1 − t). This immediately settles D = 1,
where T1prod [f ] = 12 E(f ) ≥ 6.
Now let D ≥ 2. Since I2 (f ) > 1 for every f ∈ A, split A into two regimes according to the
2
L -norm µ = I2 (f ) > 1:
(i) Regime µ ≥ 6/5: Since E(f ) ≥ 12, every f ∈ A with I2 (f ) ≥ 6/5 satisfies TDprod [f ] ≥
6(6/5)D−1 = 5(6/5)D , with equality only at f1∗ (t) = 6t(1 − t). We will shortly see that the
hyperbolic-cosine family achieves values strictly below 5(6/5)D for every D ≥ 2.
(ii) Regime 1 < µ < 6/5: For any fixed κ > 0, consider the strictly convex quadratic functional
Jκ [f ] := E(f ) + κ I2 (f ) =
2

Z 1
0

f ′ (t)2 + κ2 f (t)2 dt


on the affine hyperplane A0 = {f ∈ H01 (0, 1) : 01 f = 1}. Its Euler–Lagrange equation
is −f ′′ + κ2 f = const with f (0) = f (1) = 0, whose unique solution in A0 is the strictly
positive profile

1 − cosh κ(t − 1/2) / cosh(κ/2)
fκ (t) =
∈ A.
(27)
1 − κ2 tanh(κ/2)
R

Setting u := κ/2 > 0, exact integration gives the unnormalized integrals of gu (t) =
1 − cosh(2u(t − 1/2))/ cosh u:
I1 (gu ) = 1 −


tanh u
3 tanh u 1
, I2 (gu ) = 1 −
+ sech2 u, E(gu ) = 2u tanh u − u sech2 u .
u
2u
2

9


Hence µ(u) := I2 (f2u ) = I2 (gu )/I1 (gu )2 satisfies limu↓0 µ(u) = 6/5 and limu→∞ µ(u) = 1.
Moreover, because fκ uniquely minimizes Jκ over A0 , standard Legendre duality implies
that κ 7→ I2 (fκ ) is strictly decreasing: indeed, for 0 < κ1 < κ2 , adding Jκ1 [fκ1 ] < Jκ1 [fκ2 ]
and Jκ2 [fκ2 ] < Jκ2 [fκ1 ] yields (κ22 − κ21 )(I2 (fκ2 ) − I2 (fκ1 )) < 0. Therefore u 7→ µ(u) is a
continuous bijection from (0, ∞) onto (1, 6/5).
For any f ∈ A with I2 (f ) ∈ (1, 6/5), let u > 0 be the unique parameter such that I2 (f2u ) = I2 (f ).
By the strict minimality of f2u for J2u ,
E(f ) + 4u2 I2 (f ) ≥ E(f2u ) + 4u2 I2 (f2u ) =⇒ E(f ) ≥ E(f2u ),
with equality if and only if f = f2u . Multiplying by 12 I2 (f )D−1 = 21 I2 (f2u )D−1 proves
TDprod [f ] ≥ TDprod [f2u ] = ΦD (u),

(28)

with equality if and only if f = f2u . Thus minimizing TDprod over the infinite-dimensional space
A reduces globally and without loss of generality to minimizing the explicit one-variable analytic
function ΦD (u) in (6) over u ∈ (0, ∞).

1 4
1 2
Near u ↓ 0, Taylor expansion gives µ(u) = 65 1 − 105
u + O(u4 ) and E(f2u ) = 12 1 + 525
u +


D−1 2
D
D
6
4
O(u ) , whence ΦD (u) = 5(6/5) 1 − 105 u + O(u ) < 5(6/5) for every D ≥ 2 and small
u > 0, proving that the global minimum lies strictly in (0, ∞) and strictly beats Lemm and
Xiang’s 5(6/5)D for all D ≥ 2. As u → ∞, tanh u = 1 + O(e−2u ) and sech2 u = O(e−2u ), so
3 D−1
ΦD (u) ∼ u(1 − 2u
)
(1 − u1 )−2D → ∞.
Global uniqueness of uD for all D ≥ 2: Because f2u is the stationary minimizer of E(f ) +
d
2
4u I2 (f ) on the fixed affine hyperplane A0 , the envelope theorem gives du
E(f2u ) + 4u2 µ′ (u) = 0.
1
D−1
factors cleanly as
Consequently, the logarithmic derivative of ΦD (u) = 2 E(f2u )µ(u)

Φ′D (u)
µ′ (u) 
e
=
D − 1 − G(2u)
,
ΦD (u)
µ(u)

e
G(v)
:=

4u2 I2 (gu )
v cosh v + 2v − 3 sinh v
=
. (29)
E(gu ) u=v/2
sinh v − v

′′ + 4u2 f
Moreover, µ′ (u) < 0 strictly for every u > 0: differentiating −f2u
with respect
2u = C(u)
R
to u, multiplying by h := ∂u f2u ̸≡ 0 (which satisfies h(0) = h(1) = 0 and 01 h = 0), and

R
integrating by parts yields 4u µ′ (u) = − 01 (h′ )2 + 4u2 h2 dt < 0. Since µ′ (u) < 0 for all u > 0,
e
e
limv↓0 G(v)
= 0, and limv→∞ G(v)
= +∞, uniqueness of the critical point uD > 0 (and strict
e ′ (v) > 0 for
unimodality of ΦD on (0, ∞)) for every D ≥ 2 follows immediately once we show G
all v > 0. Differentiating (29) directly and expanding each hyperbolic term in its Maclaurin
series gives

e ′ (v) =
(sinh v − v)2 G

∞
X
4n − 4n2 2n+1
1
sinh(2v) − (v 2 + 1) sinh v + v cosh v − v =
v
> 0 (30)
2
(2n + 1)!
n=3

for every v > 0, because the coefficient 4n − 2n(2n + 1) − 1 + (2n + 1) = 4n − 4n2 vanishes
identically for n ∈ {1, 2} and satisfies 4n − 4n2 > 0 for all n ≥ 3 (n = 3: 64 − 36 = 28 > 0, and
inductively 4n+1 > 4(4n2 ) ≥ 4(n + 1)2 ; the integer inequality 4n2 < 4n for all n ≥ 3 is verified
in Lean 4, theorem1_maclaurin_positivity). Thus Φ′D (u) < 0 on (0, uD ) and Φ′D (u) > 0 on
e
(uD , ∞) for every D ≥ 2, where uD = vD /2 is the unique positive root of G(2u
D ) = D − 1. In
D+2
2
−v
2
−D
e
addition, G(v)
= v − 3 + O(v e ) yields uD = 2 + O(D e ) directly as D → ∞.
To establish the closed-form bound (7) and two-sided asymptotics (8), observe that replacing
tanh u ≤ 1 and dropping exponentially small terms yields the algebraic proxy
ΨD (u) := u

3
1 − 2u

D−1

2D
1 − u1

10

,

3
u> .
2


Logarithmic differentiation of ΨD produces the quadratic numerator
2u − (D + 2) (u − 3)
1
3(D − 1)
2D
2u2 − (D + 8)u + 3(D + 2)
Ψ′D (u)
= +
−
=
=
,
ΨD (u)
u u(2u − 3) u(u − 1)
u(2u − 3)(u − 1)
u(2u − 3)(u − 1)
(31)
whose integer factorization (verified in Lean 4, theorem1_large_u_factorization) identifies
u = D+2
as the unique local minimizer of ΨD on (3, ∞) for all D > 4 (and serves as a
2
convenient trial point for D = 2, 3, 4; note that at D = 2 the algebraic bound Ψ2 (2) = 8 exceeds
Lemm–Xiang’s 7.2, whereas Φ2 (2) ≈ 7.1382 < 7.2 already improves on it).
D+2
D+2
Moreover, we claim that ΦD ( D+2
2 ) < ΨD ( 2 ) strictly for every D ≥ 2. Let u =
2 ,
2
2e−2u
3
D−1
δ = 1 − tanh u = 1+e−2u ∈ (0, 1), and s = sech u = δ(2 − δ). Setting a = 1 − 2u = D+2 and
D
b = 1 − u1 = D+2
, we have


3 tanh u s
3δ + us
,
1−
+ =a 1+
2u
2
D−1


tanh u
2δ
1−
.
=b 1+
u
D


For D ≥ 3 (u ≥ 5/2), us = uδ(2 − δ) and tanh u − us = 1 − (1 + 2u − uδ)δ ≤ e−(1+2u−uδ)δ .
Applying 1 + x ≤ ex to the numerator factor gives

3δ+us D−1

1 + D−1
ΦD (u)
= (tanh u − us)
2D
ΨD (u)
1 + 2δ


≤ e(2−uδ+uδ)δ 1 +

D

2δ
D

−2D


= e2δ 1 +

2δ
D

−2D

.

2δ
2δ
Since u ≥ 5/2 implies δ < 2e−5 < 0.014 and thus 2δ
D < 0.01, we have ln(1 + D ) > 0.99 · D ,
2D > e3.96δ > e2δ , proving Φ ( D+2 ) < Ψ ( D+2 ) strictly for all D ≥ 3. For
whence (1 + 2δ
D
D
D)
2
2
D = 2 (u = 2), direct evaluation gives Φ2 (2) = 7.1382367 · · · < 8 = Ψ2 (2).
Evaluating ΨD at u = D+2
2 yields the exact algebraic upper bound (7):

TD∗ ≤ ΦD


D+2
2


< ΨD


D+2
2


D−1

D−1

(D + 2)D+2 (D − 1)D−1
D + 2 D+2
=
=
.

2D
2
2D2D
D
D+2

2 −D ) lies strictly
For the matching lower asymptotic bound as D → ∞, since uD = D+2
2 + O(D e
D+2
in (3, ∞) for all D ≥ 6 (where ΨD attains its minimum on (3, ∞) at 2 by (31)), evaluating
the exact ratio ΦD (uD )/ΨD (uD ) with δD = 1 − tanh uD = O(e−D ) and sD = sech2 uD = O(e−D )
gives


D+2
∗
−D 
TD = ΦD (uD ) = ΨD (uD ) 1 + O(De ) ≥ ΨD
1 + O(De−D ) .
2
2
2
1
5
7
−3
Expanding ln D
ΨD ( D+2
2 ) = (D + 2) ln(1 + D ) + (D − 1) ln(1 − D ) = 1 + 2D − 6D2 + O(D ) and
D+2
e
5e
47e
7
1 5 2
47
−2
exponentiating yields ΨD ( 2 ) = 2 D + 4 + 48D + O(D ) (since − 6 + 2 ( 2 ) = 24 ), establishing
the two-sided expansion (8).


As verified in Layer 2 (Section A.2 of hp_certify.py), at finite size ℓ = 400 the explicit
discrete cosh weights (23) strictly beat Lemm and Xiang’s asymptotic limit 5(6/5)D already
at finite ℓ = 400: ℓ2 t400 = 7.1462 < 7.20 (D = 2), 8.3325 < 8.64 (D = 3), 9.5383 < 10.368
(D = 4), 17.2260 < 30.959 (D = 10), and 30.4187 < 191.69 (D = 20). (Note that at D = 10, 20,
ℓ2 t400 approaches TD∗ from below because the finite-ℓ denominator ℓ(ℓ + 1)D−1 exceeds ℓD by
(1 + ℓ−1 )D−1 ; TD∗ is the ℓ → ∞ continuum limit rather than a finite-ℓ lower bound.)

4

Saint-Venant Torsional Rigidity Barriers: Proof of Theorem 1.2

We now show that linear Ω(D)/ℓ2 growth on Bℓ is an intrinsic consequence of pairing operatorsquaring bounds with the Lemm–Xiang translation-invariant Jensen denominator Kavg , rather
than an artifact of product weights.
11


Table 1: Certified 65-digit interval enclosures (Layer 2, mpmath.iv) for Theorem 1.1 and
Theorem 1.2(b) on ZD . All printed digits for u∗D , TD∗ , and the Saint-Venant barrier (D ≤ 20)
are enclosed by outward-rounded intervals (width < 10−32 for TD∗ ; per-row certified half-width
≤ 0.0033 shown for D ≤ 20). Entries marked “(asymp.)” at D = 50, 100 evaluate the asymptotic
formula (12).

4.1

D

u∗D

TD∗ (Thm. 1.1)

Alg. bound (7)

LX 5(6/5)D

Gain vs. LX

1
SV barrier 2DT ([0,1]
D)

2
3
4
5
6
8
10
20
50
100

1.606115
2.320423
2.914189
3.458901
3.980563
4.995884
5.999188
11.00000
26.00000
51.00000

7.121311
8.292726
9.506118
10.75315
12.02622
14.62639
17.27098
30.71762
71.40874
139.339

8.000000
8.573388
9.610840
10.79434
12.04273
14.62906
17.27140
30.71762
71.40874
139.339

7.2000
8.6400
10.368
12.442
14.930
21.499
30.959
191.69
45 502
4.14 × 108

1.011×
1.042×
1.091×
1.157×
1.241×
1.470×
1.793×
6.240×
637.2×
2.97 × 106 ×

7.1134 ± 0.0005
8.2635 ± 0.0006
9.4412 ± 0.0007
10.6397 ± 0.0008
–
–
16.8032 ± 0.0015
29.4107 ± 0.0033
67.5 (asymp.)
131.2 (asymp.)

Proof of Theorem 1.2(a): Unconditional arbitrary non-product barrier

Let w1 , . . . , wD : ZD → [0, ∞) be arbitrary non-negative edge weights supported on the edges of
Bℓ = {0, . . . , ℓ}D , where wj (x) denotes the weight of the edge (x, x + ej ) (extended by 0 outside
Bℓ ). Suppose the operator-squaring inequality
KHΛ2 L −

X

(32)

WB2 t ≥ −M HΛL

t∈ZD
L

holds for all frustration-free nearest-neighbor projector Hamiltonians HΛL =
P
(L > 2ℓ) with some K ∈ R and M > 0. Expanding t WB2 t gives
X
t∈ZD
L

WB2 t =

X

K0 (e)Pe +

e

X

P

D
e Pe on ZL

W (e, e′ )Pe Pe′ ,

e̸=e′

where K0 (e) = x wj (x)2 =: K0,j for an axis-j edge, and W (e, e′ ) depends only on the relative
displacement e′ − e.
P

Step 1: Longitudinal discrete gradient bound (eliminating K). Fix an axis j ∈
{1, . . . , D} and consider two test frustration-free projector Hamiltonians on ZD
L:
(i) Single active edge: Set Pe0 = |ϕ⟩⟨ϕ| on one axis-j edge e0 , and Pe = 0 on all e =
̸ e0 . Then
P
H = Pe0 , H 2 = Pe0 , and t WB2 t = K0,j Pe0 . Testing (32) on |ϕ⟩ yields
K − K0,j ≥ −M ⇐⇒ M ≥ K0,j − K.

(33)

(ii) Two collinear adjacent edges: Pick two collinear adjacent axis-j edges e0 = (0, ej ) and e1 =
(ej , 2ej ) sharing the site ej , and set Pe = 0 on all other edges. With local√dimension d = 3
at the shared site ej , fix two unit vectors |v0 ⟩ = (1, 0, 0)⊤ and |v1 ⟩ = (c, 1 − c2 , 0)⊤ with
overlap c ∈ (0, 1), and set Pe0 = I ⊗|v0 ⟩⟨v0 | and Pe1 = |v1 ⟩⟨v1 |⊗I (both acting non-trivially
only on the shared vertex ej , with frustration-free ground state |0⟩⊗(0, 0, 1)⊤ ⊗|0⟩). On the
√0 ⟩−|v1 ⟩ at site ej , we have H|u− ⟩ = (1−c)|u− ⟩,
normalized antisymmetric eigenstate |u− ⟩ = |v

2(1−c)
2
2
H |u− ⟩ = (1 − c) |u− ⟩, and (Pe0 Pe1 + Pe1 Pe0 )|u− ⟩ = (H 2 − H)|u− ⟩ = −c(1 − c)|u− ⟩.

Substituting into (32) and dividing by 1 − c > 0 gives

K(1 − c) − K0,j − c K∥,j ≥ −M ⇐⇒ M ≥ K0,j − c K∥,j − (1 − c)K,


12


where K∥,j =
yields

x wj (x)wj (x + ej ).

P

M ≥ K0,j − K∥,j =

Taking the limit c ↑ 1 eliminates K identically and

2
1 X
1
wj (x + ej ) − wj (x) = ∥Dj wj ∥22
2
2
D

(34)

x∈Z

(an integer specialization of the c = 1 − 1/q ↑ 1 elimination step, namely K∥ − K ≤
q(M − (K0 − K∥ )) for all q ≥ 1 =⇒ K0 − K∥ ≤ M , is verified in Lean 4 as theorem2_
rank1_test_limit).
Step 2: Transverse discrete gradient bound via corner parallelogram. Fix two distinct
axes j ̸= k and consider two perpendicular edges sharing a vertex: ej = (0, ej ) and e+
k = (0, ek )
−
(the (0, 0) corner), and similarly ej = (0, ej ) and ek = (ej , ej + ek ) (the (1, 0) corner). Applying
the same rank-1 two-edge projection test to (ej , e+
|u− ⟩ = 1−c
k ) gives ⟨u− |Pej |u− ⟩ = ⟨u− |Pe+
2
k
even when K0,j ̸= K0,k ; dividing by 1 − c > 0 and sending c ↑ 1 yields
X
2
K0,j + K0,k
(0)
(0)
− K⊥,jk ≤ M =⇒
wj (x) − wk (x) = K0,j + K0,k − 2K⊥,jk ≤ 2M,
2
D
x∈Z

and applying it to (ej , e−
k ) gives
2

wj (x) − wk (x + ej )

X

(1)

= K0,j + K0,k − 2K⊥,jk ≤ 2M.

x∈ZD

By the pointwise algebraic parallelogram identity (formally verified in Lean 4, theorem2_corner_
parallelogram and theorem2_transverse_gradient_bound),
h

2

2 wj (x) − wk (x)

2 i

+ wj (x) − wk (x + ej )
2

= wk (x + ej ) − wk (x)

2

+ 2wj (x) − wk (x) − wk (x + ej ) ,

summing over x ∈ ZD and dropping the non-negative second square yields
∥Dj wk ∥22 =

2

wk (x + ej ) − wk (x)

X

≤ 2(2M + 2M ) = 8M

(j ̸= k).

(35)

x∈ZD

Step 3: Discrete Saint-Venant variational inequality. Fix any axis k ∈ {1, . . . , D}.
Summing (34) (for j = k, factor 2) and (35) (for the D − 1 axes j ̸= k, factor 8 each) yields the
full D-dimensional discrete Dirichlet energy bound for wk :
⟨wk , LDir (Bℓ,k )wk ⟩ = ∥Dk wk ∥22 +

X

∥Dj wk ∥22 ≤ 2 + 8(D − 1) M = (8D − 6)M,


j̸=k

where Bℓ,k is the ℓ × (ℓ + 1)D−1 grid of axis-k edges in Bℓ with zero Dirichlet boundary condition
outside Bℓ,k . By the Cauchy–Schwarz inequality for the positive definite discrete Dirichlet
Laplacian LDir (Bℓ,k ),
!2
X

wk (x)

= ⟨1, wk ⟩2 ≤ ⟨1, L−1
Dir 1⟩ ⟨wk , LDir wk ⟩ ≤ Tdisc (Bℓ,k ) (8D − 6)M.

x
S2

Choosing the axis k ∈ {1, . . . , D} attaining min1≤j≤D Sj so that Kavg = ℓ(ℓ+1)kD−1 , and noting
that Bℓ,k ⊂ Bℓ implies Tdisc (Bℓ,k ) ≤ Tdisc (Bℓ ) by domain monotonicity of the discrete Dirichlet
inverse Laplacian, yields (10):
tℓ (w) =

M
ℓ(ℓ + 1)D−1
ℓ(ℓ + 1)D−1
≥
≥
.
Kavg
(8D − 6) Tdisc (Bℓ,k )
(8D − 6) Tdisc (Bℓ )

π
As ℓ → ∞, ℓ−(D+2) Tdisc (Bℓ,k ) → T ([0, 1]D ) = 8D
2 (1 + o(1)) (derived in Part (b) below), so
1
1
= ( π + o(1))D, proving Theorem 1.2(a).
(8D−6)T ([0,1]D )

13


4.2

Proof of Theorem 1.2(b)–(c): Sharp Heisenberg 1-magnon and Pólya–
Bieberbach barriers

Part (b): Translation-invariant spin-1/2 Heisenberg 1-magnon test. Consider the
P
translation-invariant spin-1/2 ferromagnetic Heisenberg Hamiltonian HHeis = e∈E(ZD ) Pe on
L

1
ZD
σx · ⃗σy ) projects onto the two-site singlet. Restricting to the 1L , where P(x,y) = 4 (I − ⃗
1
magnon sector (states with one flipped spin |x⟩, x ∈ ZD
L ), P(x,y) = 2 (|x⟩ − |y⟩)(⟨x| − ⟨y|).
P
Let |ψθ ⟩ = L−D/2 x∈ZD eiθx1 |x⟩ be the 1-magnon plane wave with wavevector (θ, 0, . . . , 0)
L
(θ = 2π/L). Every non-axis-1 bond annihilates |ψθ ⟩, while HHeis |ψθ ⟩ = (1 − cos θ)|ψθ ⟩. For any
translate Bt , the coordinate amplitude of WBt |ψθ ⟩ at site y = t + z is

i
eiθ(t1 +z1 ) h
iθ
−iθ
w
(z)(1
−
e
)
+
w
(z
−
e
)(1
−
e
)
.
1
1
1
2LD/2

⟨t + z|WBt |ψθ ⟩ =

Summing ∥WBt |ψθ ⟩∥2 over all LD translates t ∈ ZD
L yields the exact Bloch identity
D

ψθ

X

E

WB2 t ψθ =

t

=

1 X
2
w1 (z)(1 − eiθ ) + w1 (z − e1 )(1 − e−iθ )
4
D
z∈Z
2
θ X

4

w1 (z) − w1 (z − e1 )

2

+ O(θ4 ).

z∈ZD
2

2 |ψ ⟩ = (1 − cos θ)2 = O(θ 4 ).
Meanwhile ⟨ψθ |HHeis |ψθ ⟩ = 1 − cos θ = θ2 + O(θ4 ) and ⟨ψθ |HHeis
θ
Substituting into (32), dividing by 1−cos θ, and sending L → ∞ (θ → 0) eliminates K completely
and forces
2
1
1 X
w1 (z) − w1 (z − e1 ) = ∥D1 w1 ∥22 .
M≥
2
2
D
z∈Z

Repeating the same Bloch-wave test along each coordinate axis j ∈ {1, . . . , D} yields M ≥
1
2
2 ∥Dj wj ∥2 for every j. Now suppose the edge weights arise from a smooth direction-independent
continuum profile w1 = · · · = wD = f ∈ C 1 ([0, 1]D ) ∩ H01 ([0, 1]D ) sampled as wj (x) = f (x/ℓ) (or,
for general f ∈ H01 ([0, 1]D ), via cell averages on [0, 1]D ). Since ∥Dj wj ∥22 = (ℓD−2 +o(ℓD−2 ))∥∂j f ∥22 ,
R
D−2
2
averaging M ≥ 21 ∥Dj wj ∥22 over j = 1, . . . , D gives M ≥ 1+o(1)
[0,1]D |∇f | without requiring
2D ℓ
R
any coordinate symmetry of the domain, while Kavg = (1 + o(1))ℓD ( [0,1]D f )2 . Consequently,
1 R
2
1
2D [0,1]D |∇f |
lim inf ℓ tℓ (f ) ≥ R
.
2 ≥
ℓ→∞
2D T ([0, 1]D )
f
D
[0,1]
2

To compute T ([0, 1]D ) explicitly, expand 1 in the Dirichlet eigenbasis of −∆Dir on [0, 1]D , given
Q
P
2
by ϕm (x) = 2D/2 D
π2 D
r=1 sin(mr πxr ) with eigenvalues
r=1 mr ; nonzero Rinner products occur
Q
8
−1 = ∞ e−sλ ds yields the
only for odd mr = 2kr + 1 with ⟨1, ϕm ⟩2 = D
r=1 π 2 (2kr +1)2 . Using λ
0
exact Mellin–theta representation
QD

T ([0, 1]

D

8
Z
1 ∞
r=1 π 2 (2kr +1)2
)=
= 2
ϑodd (s)D ds,
PD
2
2
π
π
(2k
+
1)
0
r
r=1
k1 ,...,kD ≥0

(36)

X

2

e−(2k+1) s
. Differentiating gives ϑ′odd (s) = − π42 (θ3 (e−s ) − θ3 (e−4s )). By
(2k+1)2
p

P
−π 2 m2 /s ,
Jacobi’s modular transformation θ3 (e−s ) = π/s 1 + 2 ∞
m=1 e

where ϑodd (s) = π82

P∞

k=0

θ3 (e−s ) − θ3 (e−4s ) =

1
2

r

π
+
s

r

∞

π X
1
2 2
2
2
e−π m /s − e−π (2m−1) /(4s) <
s m=1
2

14

r

π
s


strictly for all s > 0, whence integrating from 0 to s yields
ϑodd (s) = 1 −

4 √
π 3/2

s + R(s),

2

0 < R(s) = O s3/2 e−π /(4s)


(s ↓ 0).
−1/3

Splitting (36) at s0 = D−2/3 : on [s0 , 1], monotonicity gives ϑodd (s) ≤ ϑodd (s0 ) ≤ e−c1 D
(for
R∞
2/3
D
3/2
−s
−c
D
1
any c1 < 4/π
and large D), while on [1, ∞), ϑodd (s) ≤ e , so s0 ϑodd (s) ds = O(e
).
2

2/3

On [0, s0 ], 0 < R(s) ≤ C0 e−(π /4)D
and ϑodd (s) ≤ 1, so the mean-value bound 0 ≤
2
2/3
D
D
(a+R) −a ≤ DR shows that dropping R(s) alters the integral by at most O(D1/3 e−(π /4)D ).
3/2
2/3
Extending the leading integral from [0, s0 ] to [0, π 3 /16] (with tail O(e−(4/π )D )) and substi3
3
4 √
tuting t = π3/2
s (s = π16 t2 , ds = π8 t dt) yields
T ([0, 1]D ) =

π
8

Z 1
0

t(1 − t)D dt + O(e−cD

2/3

)=

π
2/3
+ O(e−cD )
8(D + 1)(D + 2)

√
2
4
π 7/3
D s at the saddle s∗ = 4D
for any 0 < c < 4/π 3/2 (balancing π4s against π3/2
2/3 yields
−1/3
2/3
−1/3
the sharp stretched-exponential decay rate exp(−3π
D ), 3π
≈ 2.0484). Inverting
∗
gives (12). Comparing with Theorem 1.1’s two-sided asymptotic TD = ( 2e + o(1))D yields the
e/2
universal asymptotic ratio 4/π
= πe
8 ≈ 1.067467 relative to the direction-independent barrier (12)
πe
(and 2 ≈ 4.26987 relative to the unconditional arbitrary-weight barrier (10)). At D = 1,
T ([0, 1]) = 1/12, so the barrier equals 6, matching Gosset–Mozgunov [7] identically; at D = 2,
T ([0, 1]2 ) = 0.035145 . . . , so the barrier is 7.1134 versus T2∗ = 7.1213 (a gap of just 0.11%).
Part (c): General bounded domain Ω ⊂ RD . For any bounded open domain Ω ⊂ RD
of Euclidean diameter ℓ, let Ω∗ be the Euclidean ball of radius R∗ having the same volume
|Ω∗ | = |Ω|. By Pólya’s Saint-Venant isoperimetric inequality [15, 16], T (Ω) ≤ T (Ω∗ ). The torsion
2 −|x|2
potential of the D-ball of radius R∗ is u(x) = R∗2D
(satisfying −∆u = 1 with u|∂Ω∗ = 0),
giving exact torsional rigidity
∗

T (Ω ) =

R∗2 − |x|2
R∗2
dx =
|Ω∗ |.
2D
D(D + 2)
Ω∗

Z

By Bieberbach’s isodiametric inequality [4], |Ω∗ | = |Ω| ≤ |Bℓ/2 |, hence R∗ ≤ ℓ/2. Therefore
|Ω|
|Ω∗ |
D+2
2(D + 2)
≥
=
≥
,
2D T (Ω)
2D T (Ω∗ )
2R∗2
ℓ2
proving (13) and completing Theorem 1.2.
Remark 4.1 (Exact finite-ℓ discrete torsion). In D = 1, the discrete Dirichlet torsion potential
on {0, . . . , ℓ − 1} is uj = 12 (j + 1)(ℓ − j), yielding Tdisc ({0, . . . , ℓ − 1}) = ℓ(ℓ+1)(ℓ+2)
(formally
12
proved by induction for all ℓ ∈ N in Lean 4, theorem2_1d_discrete_torsion) and hence the
ℓ
6
exact 1D discrete barrier 2Tdisc
= (ℓ+1)(ℓ+2)
, matching Gosset–Mozgunov’s 6/(ℓ(ℓ + 1)) up to
the boundary shift ℓ ↔ ℓ + 1. Layer 1 also computes Tdisc ({0, . . . , m − 1}D ) exactly over Q for
D = 1, 2, 3 (Tdisc ([0..3]2 ) = 58/3, Tdisc ([0..2]3 ) = 743/51).

5

Sharp 2D Non-Euclidean Thresholds: Proofs of Theorems 1.3
and 1.4

5.1

Honeycomb lattice HL : Proof of Theorem 1.3(a)

Following [13, Section 4], represent the bipartite honeycomb lattice HL with unit cells (u, v) ∈ Z2L
containing sublattice vertices B(u, v) and A(u, v), and three edge types: type 0 connecting
15


(B(u, v), A(u, v)), type 1 connecting (B(u, v), A(u+1, v)), and type 2 connecting (B(u, v), A(u, v+
1)). The 120◦ rotation R acts on edges as R(t, u, v) = (t + 1 mod 3, −u − v, u). On the exact
Lemm–Xiang cluster Bℓ of 3ℓ2 + 4ℓ − 1 edges, assign weights in W0 :
• Type 0: w0 (0, u, v) = du dv for 0 ≤ u, v ≤ ℓ, (u, v) ∈
/ {(0, 0), (ℓ, ℓ)} (ℓ2 + 2ℓ − 1 edges).
• Type 1: w0 (1, u, v) = cu dv for 0 ≤ u ≤ ℓ − 1, 0 ≤ v ≤ ℓ (ℓ(ℓ + 1) edges).
• Type 2: w0 (2, u, v) = du cv for 0 ≤ u ≤ ℓ, 0 ≤ v ≤ ℓ − 1 (ℓ(ℓ + 1) edges).
Summing WB2 t over all L2 translations and all 3 rotations W0 , W1 = R(W0 ), W2 = R2 (W0 ) yields
uniform diagonal coefficient K0 and uniform adjacent-edge coefficient K1 :
K0 = 2Sd Sc + Sd2 − 2d40 ,

2
K1 = 2Sd Scd + Scd
− 2c0 d30 ,

(37)

P
Pℓ−1
2
where Sd = j=0 d2j , Sc = ℓ−1
j=0 cj , and Scd =
j=0 cj dj . Indeed, for the adjacent pair
P
Pℓ
d c d2 −d0 c0 d20 = Scd Sd −c0 d30 ,
((0, 0, 0), (1, 0, 0)) sharing B(0, 0), copy W0 contributes ℓ−1
Pℓ Pℓ−1 2u=0 v=02 u u v
3
Pℓ

copy W1 rotates ((2, u, v), (0, u, v)) giving
2 .
W2 rotates ((1, u, v), (2, u, v)) giving Scd

u=0

v=0 du cv dv − d0 c0 d0 = Sd Scd − c0 d0 , and copy

Midpoint weight alignment. In [13], choosing cj and dj independently left a nonzero O(ℓ8 )
d +d
gap 2Sd (Sc −Scd ) inside K0 −K1 . Instead, set cj := j 2 j+1 for any symmetric sequence d0 , . . . , dℓ
P
Pℓ−1
(dj = dℓ−j ). Because cℓ−1−j = cj , reversing the sum gives ℓ−1
j=0 cj dj+1 =
j=0 cj dj = Scd ,
whence


ℓ−1
X
dj + dj+1
Scd + Scd
Sc =
cj
=
= Scd
identically.
(38)
2
2
j=0
Substituting Scd = Sc into (37) cancels the entire 2Sd Sc cross term:
K0 − K1 = Sd2 − Sc2 + 2d30 (c0 − d0 ).

(39)

P
d20 +d2ℓ
dj +dj+1
2
, Sd − Sc = 14 ℓ−1
=
j=0 (dj+1 − dj ) +
2
2
E(f )
1
−2
−4
4ℓ +O(ℓ ), so K0 −K1 = (Sd +Sc )(Sd −Sc )+O(ℓ ) ∼ 2 I2 (f )E(f ). Meanwhile the translationinvariant Jensen averaging constant is K3 = K2 (2sd sc + s2d − 2d20 ) with K2 = min(B1 , B2 ), where
P
s2 −2d20
sd sc
B1 := ℓ(ℓ+1)
and B2 := ℓ2d+2ℓ−1
, which asymptotically equals 3I1 (f )4 ℓ2 . In K1 HH2 L − t WB2 t ,

Notice that for dj = f (j/ℓ) and cj =

the diagonal coefficient is K1 − K0 and all adjacent-edge anticommutators Qadj carry coefficient
K1 − K1 = 0, cancelling completely. Hence
K1 HH2 L −

X

WB2 t = −(K0 − K1 )HHL + Rnonadj ≥ −(K0 − K1 )HHL

t

provided every non-adjacent pair has coefficient ≤ K1 . Thus
ℓ2 t ℓ = ℓ2

1
I2 (f )E(f )
1
K0 − K1
−→ 2
= T2prod [f ],
4
K3
3I1 (f )
3

12
1 ∗
∗
yielding 31 · 36
5 = 5 = 2.40 for the parabola and 3 T2 ≈ 2.37377 for f2 .

General-ℓ geometric classification of non-adjacent overlaps. Since R(t, u, v) = (t +
1 mod 3, −u − v, u) and R−1 (t, u, v) = R2 (t, u, v) = (t + 2 mod 3, v, −u − v), any pair of edges
e1 = (t1 , u1 , v1 ) and e2 = (t2 , u2 , v2 ) with displacement (du, dv) = (u2 − u1 , v2 − v1 ) maps
under (I, R−1 , R−2 ) to three pairs in W0 with displacements (a, b) = (du, dv) in W0 , (b, c) =
(dv, −du − dv) in W1 , and (c, a) = (−du − dv, du) in W2 , satisfying a + b + c = 0. Dropping
the non-positive corner subtractions (since d0 > 0) upper-bounds every non-adjacent overlap
by the sum of three 1D-factorized autocorrelations. For the explicit odd-integer weights (14),
dj = (2j + 1)(2ℓ − 2j + 1) and cj = 4(j + 1)(ℓ − j) − 1 are symmetric, unimodal, and satisfy
2cj = dj + dj+1 , so Lemma 2.1(a)–(b) reduces all non-adjacent pairs for arbitrary ℓ ≥ 3 to four
exhaustive classes:
16


• Same edge type (t1 = t2 , (du, dv) ̸= (0, 0); by C3 symmetry t1 = t2 = 0, giving types 0, 2, 1
in W0 , W1 , W2 and overlap ≤ Sdd (a)Sdd (b)+Sdd (b)Scc (c)+Scc (c)Sdd (a)): since a+b+c = 0
and (a, b, c) ̸= (0, 0, 0), at most one coordinate vanishes. When c = −du − dv =
̸ 0, checking
a = 0, b = 0, and a, b, c ̸= 0 yields overlap ≤ Sd Sc1 + Sd1 Sc + Sd Sd1 =: Rsame in all three
subcases.
• Same edge type with c = −du − dv = 0 (so |a| = |b| ≥ 1): the three terms directly give
2 + 2S S =: R
overlap ≤ Sd1
same,3 .
d1 c
• Distinct edge types (by C3 and reversal symmetry (t1 , t2 ) = (0, 1), giving types (0, 1),
(2, 0), (1, 2) in W0 , W1 , W2 and overlap ≤ Sdc (a)Sdd (b) + Sdd (b)Scd (c) + Scd (c)Sdc (a), where
Sdc (a) = Scd (−a) ≤ Scd = Sc and adjacent pairs are (du, dv) ∈ {(0, 0), (−1, 0)}): when
b = dv ̸= 0, Lemma 2.1 yields overlap ≤ 2Sd1 Sc + Sc2 =: Rdiff,v .
• Distinct edge types with b = dv = 0 and non-adjacency a = du ∈
/ {0, −1}: then c = −a ∈
/
2 =:
{0, 1}, so Sdc (a) = Scd (c) ≤ Scd2 by Lemma 2.1(b), giving overlap ≤ 2Sd Scd2 + Scd2
P
Rdiff,u , where Scd2 = ℓ−2
j=0 cj dj+2 .
All finite sums evaluate to exact polynomials in ℓ (proved by induction in Lean 4, module
HoneycombThreshold.lean):
3sd = 2ℓ3 + 6ℓ2 + 7ℓ + 3,

3sc = 2ℓ3 + 6ℓ2 + ℓ,

15Sd = 8ℓ5 + 40ℓ4 + 80ℓ3 + 80ℓ2 + 47ℓ + 15, 15Sc = 15Scd = 8ℓ5 + 40ℓ4 + 60ℓ3 + 20ℓ2 + 7ℓ.
Shifting ℓ = m + 3 (m ≥ 0) produces strictly positive integer polynomials for ALL ℓ ≥ 3
(formally verified in Lean 4, Section 6): (i) Rsame , Rsame,3 , Rdiff,v , Rdiff,u < K1 , (ii) B1 > B2 so
s2 −2d2

12
0
K2 = ℓ2d+2ℓ−1
, (iii) K3 /K1 > 1/2, and (iv) 5ℓ2 (K0 − K1 ) < 12K3 , i.e., tℓ < 5ℓ
2 for all ℓ ≥ 3.

5.2

Triangular lattice TL : Proof of Theorem 1.3(b)

On the periodic triangular lattice TL (vertices (u, v) ∈ Z2L , three edge types: type 0 ((u, v), (u +
1, v)), type 1 ((u, v), (u, v + 1)), type 2 ((u + 1, v), (u, v + 1))), use the exact Lemm–Xiang cluster
Bℓ (3ℓ2 + 2ℓ edges) with weights w0 (0, u, v) = cu dv , w0 (1, u, v) = du cv , w0 (2, u, v) = cu cv [13,
Section 5]. Summing WB2 t over all L2 translations and 3 rotations yields four distinct edge-pair
coefficients, classified by the exact geometric angle between adjacent edges:
K0 = 2Sd Sc + Sc2
2
K60 = 2Sc Scd + Scd

(diagonal),
(60◦ acute),

2
K180 = 2Sd Sc1 + Sc1

(180◦ collinear),

2
K120 = 2Sc1 Scd + Scd

(120◦ obtuse).

(Notice that the acute 60◦ pairs share a triangle and carry K60 > K120 whenever Sc > Sc1 .)
Under the vertex C3 -rotation (u, v) 7→ (−u − v, u), canonical edges transform as R(t, u, v) =
(t + 2 mod 3, −u − v − 1, u) and R−1 (t, u, v) = (t + 1 mod 3, v, −u − v − 1). Because the
constant shift (−1, 0) cancels in every pairwise edge difference (du, dv) = (u2 − u1 , v2 − v1 ),
the preimages in W0 under (I, R−1 , R−2 ) carry relative displacements (a, b) = (du, dv) in W0 ,
(b, c) = (dv, −du − dv) in W1 , and (c, a) = (−du − dv, du) in W2 (a + b + c = 0), with edge types
shifted cyclically by (0, +1, +2) mod 3. Hence for every ℓ ≥ 3:
• Distinct types (by C3 symmetry (t1 , t2 ) = (0, 1), giving types (0, 1), (1, 2), (2, 0) in
2 +2S S =
W0 , W1 , W2 ): the exact overlap is Scd (a)Sdc (b)+Sdc (b)Scc (c)+Scc (c)Scd (a) ≤ Scd
c cd
K60 term-by-term by Lemma 2.1(a)–(b).
• Same type, non-adjacent (by C3 symmetry t1 = t2 = 0, giving types 0, 1, 2 in W0 , W1 , W2
and exact overlap Scc (a)Sdd (b) + Sdd (b)Scc (c) + Scc (c)Scc (a), with collinear adjacent pair
(du, dv) = (±1, 0)): since a + b + c = 0 and (a, b, c) ̸= (0, 0, 0), at most one coordinate
2 ≤K
vanishes. Collinear non-adjacent pairs (b = 0, |a| = |c| ≥ 2) give ≤ 2Sd Sc2 + Sc2
180 ;
parallel/diagonal pairs (a = 0 or c = 0, attained at (du, dv) ∈ {(0, ±1), (±1, ∓1)}) give
2 ≤R
≤ Rpar := Sd1 Sc +Sd1 Sc1 +Sc Sc1 ; and generic pairs (a, b, c ̸= 0) give ≤ 2Sd1 Sc1 +Sc1
par
(as Sc1 ≤ Sc ).
17


Thus, whenever K60 ≥ max(K180 , K120 , Rpar ), choosing K = K60 cancels the 60◦ anticommutators Q60 and ensures that all non-adjacent remainder terms are positive semidefinite:
K60 HT2L −

X

WB2 t ≥ (K60 − K0 )HTL + (K60 − K180 )Q180 + (K60 − K120 )Q120 .

(40)

t

Vertex 120◦ Y-star sum-of-squares bound. For the collinear 180◦ pairs, grouping into
edge pairs along each of the 3 lattice lines gives Q180 ≥ −2HTL . For the obtuse 120◦ pairs,
Lemm and Xiang [13] bounded each of the 4 adjacent 120◦ bonds per edge pairwise via
Pe Pe′ +Pe′ Pe ≥ −(Pe +Pe′ ), yielding Q120 ≥ −4HTL . However, the 6 edges incident at any vertex
v ∈ TL in cyclic order e1 , . . . , e6 decompose into two disjoint 120◦ Y-stars Yv+ = Pe1 + Pe3 + Pe5
and Yv− = Pe2 + Pe4 + Pe6 . Applying the elementary non-commutative 3-projection identity
(verified in Lean 4, three_projection_sos_identity) to each Y-star gives
(Yv+ )2 + (Yv− )2 −

6
X

Pe r =

r=1

X

(Per Pes + Pes Per ).

1≤r<s≤6
∠(er ,es )=120◦

Summing over all vertices v ∈ TL (each edge has 2 endpoints) yields the exact global operator
identity

X
Q120 =
(Yv+ )2 + (Yv− )2 − 2HTL ≥ −2HTL ,
(41)
v∈TL

cutting the obtuse-corner penalty in half identically. Substituting Q180 ≥ −2HTL and Q120 ≥
−2HTL into (40) yields
K60 HT2L −

X

WB2 t ≥ −MT HTL ,

MT := K0 + 3K60 − 2K180 − 2K120 .

(42)

t

In the continuum limit with cj = f ((j + 1/2)/ℓ) and additive boundary shift dj = f (j/ℓ) +
α
ℓ fmax , Euler–Maclaurin expansion gives:
Sc
= I2 + O(ℓ−3 ),
ℓ
2
Sd
2αfmax α2 fmax
= I2 +
+
+ O(ℓ−3 ),
2
ℓ
ℓ
ℓ

Sc1
E
= I2 − 2 + O(ℓ−3 ),
ℓ
2ℓ
Scd
αfmax
E
= I2 +
− 2 + O(ℓ−3 ).
ℓ
ℓ
8ℓ

2 − S 2 ) cancel identically, leaving at
The O(ℓ−1 ) terms in K60 − K180 = 2(Sc Scd − Sd Sc1 ) + (Scd
c1
−2
O(ℓ ):
i
K60 − K180
1 h3
2 2
=
I
E
−
α
f
(2I
−
1)
+ O(ℓ−3 ).
2
2
max
ℓ2
ℓ2 2
Meanwhile, rewriting MT = (K0 − K180 ) + (K60 − K180 ) + 2(K60 − K120 ) with K0 − K180 ∼ 2I2 E
and K60 − K120 = 2Scd (Sc − Sc1 ) ∼ I2 E gives

 i
MT
1h
−3
=
4I
E
+
K
−
K
2
60
180 ℓ0 + O(ℓ ).
ℓ2
ℓ2
E
Because K180 −Rpar = 2(Sd −Sd1 )Sc1 −(Sd1 +Sc1 )(Sc −Sc1 ) = O(ℓ−1 ) (as Sd −Sd1 = 2ℓ
+O(ℓ−2 )
E
and Sc − Sc1 = 2ℓ
+ O(ℓ−2 ) cancel at O(1)), both K60 − K180 and K60 − Rpar share the
2 (2I − 1). Choosing any shift sequence α ↑
exact same O(1) leading bracket 32 I2 E − α2 fmax
2
ℓ

q

3I2 E
1
−1 ≪ α∗ (f ) − α → 0 therefore guarantees K
αT∗ (f ) = fmax
60 > max(K180 , Rpar )
ℓ
T
2(2I2 −1) with ℓ
simultaneously for all sufficiently large ℓ and yields the exact optimal continuum constant

ℓ2 tℓ = ℓ2

MT
4I2 (f )E(f )
8
−→
= T2prod [f ],
K5
3I1 (f )4
3
18


2

sd sc sc
where K5 = K4 (2sd sc + s2c ) with K4 = min( ℓ(ℓ+1)
, ℓ2 ) ∼ I1 (f )2 , so K5 ∼ 3I1 (f )4 ℓ2 . For the
8 36
96
parabola f (t) = 6t(1 − t), this yields 3 · 5 = 5 = 19.20 (and 83 T2∗ ≈ 18.99016 for f2∗ ).
For an explicit all-ℓ ≥ 3 rational realization directly matching the Lemm–Xiang convexcombination weights, set λ = C/ℓ in

cj = ℓ + (ℓ − 1)j − j 2

(0 ≤ j ≤ ℓ − 1),

dj = (1 − λ)(ℓ + 1 + ℓj − j 2 ) + λ

(ℓ + 2)2
4

(0 ≤ j ≤ ℓ).

2

Direct polynomial summation gives leading term (K60 − K180 ) = − 11C +60C−100
ℓ8 + O(ℓ7 ) and
14400
111
9
33 2
96
2
limℓ→∞ ℓ MT /K5 = 5 − 5 C − 100 C , which achieves 5 = 19.20 at the optimal algebraic tilt
√

5
C∗ = −30+20
≈ 1.3383 and 1441
11
75 ≈ 19.2133 at the rational tilt C = 4/3. Clearing the common
factor 12ℓ at C = 4/3 yields exact integer polynomials in (ℓ, j), and shifting ℓ = m + 3 certifies
strictly for ALL ℓ ≥ 3 (formally proved in Lean 4, KagomeAndTriangular.lean, and independently
11 + · · · > 0 and
in Layer 1): Rpar < K180 < K60 (specifically (12ℓ)4 (K180 − Rpar ) = 2496
5 ℓ
12
2 2
2
(12ℓ)4 (K60 − Rpar ) = 16
25 ℓ + · · · > 0), K60 > K120 , K4 = sc /ℓ , K5 /K60 > 1/2, and 75ℓ MT <
1441
1441K5 , i.e., tℓ < 75ℓ2 for all ℓ ≥ 3.

5.3

Kagome lattice KL : Proof of Theorem 1.4

Represent the periodic L × L kagome lattice KL with unit cells (u, v) ∈ Z2L containing
three sublattice sites (0, u, v), (1, u, v), (2, u, v). Each unit cell contains one upward triangle U (u, v) on {(0, u, v), (1, u, v), (2, u, v)} (edge types 0, 1, 2) and one downward triangle D(u, v)
on {(0, u, v), (1, u − 1, v), (2, u, v − 1)} (edge types 3, 4, 5). The 120◦ rotation R acts on vertices
by R(k, u, v) = (k + 1 mod 3, −u − v, u) and preserves the partition into upward and downward
triangles.
On the slanted cluster Kℓ (3 ≤ ℓ < L/2) consisting of all upward triangles U (u, v) (0 ≤
u, v ≤ ℓ − 1) and all downward triangles D(u, v) (1 ≤ u, v ≤ ℓ), assign the triangle-level integer
weights (17):
au = (6u + 1)(6ℓ − 6u − 1)

(0 ≤ u ≤ ℓ − 1),

bu = (6u − 1)(6ℓ − 6u + 1) = aℓ−u

(1 ≤ u ≤ ℓ),

so every edge of U (u, v) has weight au av and every edge of D(u, v) has weight bu bv in W0 . Notice
that au = 36(u + 1/6)(ℓ − u − 1/6) and bu = 36(u − 1/6)(ℓ − u + 1/6) evaluate the same symmetric
parabola f (t) = 36t(ℓ − t) at 1/6-shifted dual triangle centers.
Under R(k, u, v) = (k + 1 mod 3, −u − v, u), upward triangles transform as R(U (u, v)) =
U (−u − v, u), R−1 (U (u, v)) = U (v, −u − v), while downward triangles transform as R(D(u, v)) =
D(1 − u − v, u), R−1 (D(u, v)) = D(v, 1 − u − v). Consequently, summing WB2 t over all L2
translations and 3 rotations W0 , W1 = R(W0 ), W2 = R2 (W0 ) produces exact closed-form
P
Pℓ−1
2
overlaps for every ℓ ≥ 3 in terms of the four 1D sums S0 = ℓ−1
au bu , S2/3 =
u=0 au , S1/3 =
Pℓ−1
Pℓ−2
Pℓ−1
Pℓ u=1
3
u=1 bu = 6ℓ − ℓ):
u=0 au bu+1 , and S1 =
u=0 au au+1 (with total weight sa =
u=0 au =
(i) Diagonal and intra-triangle adjacent pairs: Because bu = aℓ−u and every edge within
a triangle shares the same weight, all 6 edge types have identical diagonal coefficient
K0 = 3S02 , and every pair of adjacent edges belonging to the same triangle has identical
coefficient Ktri = K0 = 3S02 .
(ii) Opposite-parity (U, D) pairs and cross-triangle adjacent pairs: For any U (u1 , v1 ) and
D(u2 , v2 ) with displacement (du, dv) = (u2 − u1 , v2 − v1 ), their preimages in W0 under
(I, R−1 , R−2 ) carry displacements (k1 , k2 ) = (du, dv) in W0 , (k2 , k3 ) = (dv, 1 − du − dv)
in W1 , and (k3 , k1 ) = (1 − du − dv, du) in W2 , where k1 + k2 + k3 = 1 identically, giving
exact overlap Sab (k1 )Sab (k2 ) + Sab (k2 )Sab (k3 ) + Sab (k3 )Sab (k1 ). Upward triangle U (0, 0)
shares its three vertices with the three downward triangles D(0, 0), D(1, 0), and D(0, 1),
for which (k1 , k2 , k3 ) is a permutation of (0, 0, 1), so every cross-triangle adjacent edge pair
(both 180◦ and 120◦ ) has identical overlap coefficient
2
Kcross = S1/3
+ 2S1/3 S2/3 .

19


(iii) Non-adjacent pairs: Every non-adjacent edge pair belongs either to an adjacent (U, D)
triangle pair (overlap identically equal to Kcross ), to a non-adjacent (U, D) triangle pair
with (k1 , k2 , k3 ) ∈
/ {(1, 0, 0), (0, 1, 0), (0, 0, 1)}, or to a same-parity pair (U –U or D–D) with
(du, dv) ̸= (0, 0).
ℓ
• For au , every superlevel set has integer midpoint in { ℓ−1
2 , 2 }, and by bu = aℓ−u ,
ℓ ℓ+1
every superlevel set of bu has midpoint in { 2 , 2 }. Thus c(Jµ ) − c(Iλ ) ∈ [0, 1]
identically. By Lemma 2.1(b), Sab (k) ≤ min(S1/3 , S2/3 ) = S2/3 for all k ∈
/ {0, 1}.
Since k1 +k2 +k3 = 1, any non-adjacent (U, D) triple has at most one coordinate equal
to 0 (if two were 0, the third would be 1, which is adjacent), so at most one factor
2 + 2S
equals S1/3 and the other two are ≤ S2/3 , giving overlap ≤ S2/3
1/3 S2/3 < Kcross .
• For same-parity pairs (U (u1 , v1 ), U (u2 , v2 ) or D(u1 , v1 ), D(u2 , v2 ) with (du, dv) ̸=
(0, 0)), the constant +1 in the D-rotation cancels in pairwise differences, so the
preimage displacements in W0 under (I, R−1 , R−2 ) are (a, b) = (du, dv), (b, c) =
(dv, −du−dv), and (c, a) = (−du−dv, du) with a+b+c = 0. At least two of a, b, c are
nonzero; by Lemma 2.1(c), Saa (k) ≤ S1 for all |k| ≥ 1, giving exact overlap ≤ 2S0 S1 +
S12 < Kcross for all ℓ ≥ 3 (verified in Lean 4, kagome_same_parity_lt_Kcross).
Choosing K = Kcross cancels all cross-triangle adjacent anticommutators and ensures that
every non-adjacent remainder term is positive semidefinite:
Kcross HK2 L −

X

WB2 t ≥ −(K0 − Kcross )HKL − (K0 − Kcross )Qtri ,

(43)

t

where Qtri = ∆ e̸=e′ ∈∆ Pe Pe′ sums over all intra-triangle pairs. For each triangle ∆ =
2 ≤ 3S ; by our 3{e1 , e2 , e3 }, let S∆ = Pe1 + Pe2 + Pe3 . Since 0 ≤ S∆ ≤ 3I, we have S∆
∆
2 − S ≤ 2S . Summing over
projection identity (three_projection_sos_identity), Q∆ = S∆
∆
∆
all triangles ∆ (every edge of KL lies in a unique triangle) yields the exact operator upper bound
P P

Qtri ≤ 2HKL .

(44)

Since K0 > Kcross (via S0 > S1/3 > S2/3 ), substituting (44) into (43) gives
Kcross HK2 L −

X

WB2 t ≥ −3(K0 − Kcross )HKL .

t

Finally, every edge type in W0 has identical weight sum s2a over ℓ2 edges, and the 6 edge types
decompose into two 3-edge C3 -orbits (upward and downward triangles), so the translation2
4
a
5
invariant Jensen averaging denominator is K5 = sℓ2a · 3s2a = 3s
, yielding γLper (KL ) ≥ KK
(γℓmin −
ℓ2
cross
cross )
tℓ ) with tℓ = 3(K0 −K
.
K5
For any continuum profile f ∈ A evaluated at u ± 1/6, Euler–Maclaurin expansion gives
E
−2
S0 − S1/3 ∼ 18ℓ
and S0 − S2/3 ∼ 2E
9ℓ (the 1/6 shift equalizes the O(ℓ ) step variance across 1/3
and 2/3: (1/3)2 /2 = 1/18 and (2/3)2 /2 = 2/9), whence

2
K0 −Kcross = 3S02 −S1/3
−2S1/3 S2/3 ∼ 2S0 2(S0 −S1/3 )+(S0 −S2/3 ) ∼ 2I2


Therefore
ℓ2 tℓ = ℓ2


2
2
2
+
E = I2 E.
18 9
3


3(K0 − Kcross )
2I2 (f )E(f )
4
−→
= T2prod [f ],
4
K5
3I1 (f )
3

48
4 ∗
∗
giving 43 · 36
5 = 5 = 9.60 for the parabola and 3 T2 ≈ 9.49508 for f2 . Using the exact closed-form
polynomials (proved by induction in Lean 4, KagomeAndTriangular.lean),

sa = 6ℓ3 − ℓ,

5S0 = 216ℓ5 − 91ℓ,

5S1/3 = 216ℓ5 − 120ℓ3 + 180ℓ2 − 271ℓ − 5,

5S2/3 = 216ℓ5 − 480ℓ3 + 389ℓ,

shifting ℓ = m + 3 proves strictly for ALL ℓ ≥ 3 that S0 > S1/3 > S2/3 , K5 /Kcross > 2/3, and
48
5ℓ2 · 3(K0 − Kcross ) < 48K5 , i.e., tℓ < 5ℓ
2 for all ℓ ≥ 3.
20


Table 2: Certified finite-size thresholds tℓ (with scaled ℓ2 tℓ in parentheses) on 2D honeycomb,
triangular, and kagome lattices for 3 ≤ ℓ ≤ 10 (Layer 1 exact Q and Layer 2 65-digit mpmath.iv),
compared against Lemm–Xiang [13, Tables 3–4] (which report numerical table values for ℓ ≤ 9
and switch to their analytical bound with +O(ℓ−3 ) overhead at ℓ = 10, explaining the jump in
the ℓ = 10 LX row).
Honeycomb HL

Kagome KL

ℓ

LX [13]

Thm. 1.3(a)

LX [13]

Thm. 1.3(b)

Thm. 1.4 (new)

3
4
5
6
7
8
9
10

0.246 (2.212)
0.161 (2.576)
0.113 (2.824)
0.084 (3.003)
0.065 (3.140)
0.051 (3.247)
0.042 (3.333)
0.1495 (14.95)

0.1270 (1.143)
0.0848 (1.356)
0.0607 (1.517)
0.0455 (1.639)
0.0354 (1.734)
0.0283 (1.809)
0.0231 (1.870)
0.0192 (1.920)

1.318 (11.86)
0.872 (13.95)
0.628 (15.70)
0.476 (17.11)
0.373 (18.26)
0.301 (19.21)
0.248 (20.01)
0.7200 (72.00)

1.0069 (9.062)
0.6538 (10.46)
0.4607 (11.52)
0.3429 (12.35)
0.2656 (13.01)
0.2119 (13.56)
0.1731 (14.02)
0.1441 (14.41)

0.9016 (8.114)
0.5295 (8.472)
0.3475 (8.687)
0.2453 (8.832)
0.1824 (8.937)
0.1409 (9.017)
0.1121 (9.080)
0.0913 (9.131)

4.1455/ℓ2
–

< 2.4000/ℓ2
2.3738/ℓ2

28.800/ℓ2
–

< 19.213/ℓ2
18.990/ℓ2

< 9.6000/ℓ2
9.4951/ℓ2

∞ (poly)
∞ (cosh∗2 )

6

Triangular TL

Four-Layer Computational and Formal Verification

All computational and formal verification artifacts are publicly available under the MIT License
at https://github.com/lluiseriksson/variational-finite-size-spectral-gaps and execute in continuous integration across four independent layers:
Layer 1: Zero-float exact Q/Z certifier (src/verify_zero_float.py, audited to AST =
(0, 0, 0) float literals, float() calls, and floating-point imports; executes under python
-O): builds the full finite honeycomb (ℓ = 3, 4, 5, 6, 8), kagome (ℓ = 3, 4, 5, 6), and
triangular (ℓ = 3, 4, 5, 6) cluster graphs over Fraction, verifies uniformity of K0 , Kadj ,
exact graph-to-formula locks, and non-adjacent dominance; certifies all shifted-positive
polynomials over Q[x]; solves LDir u = 1 exactly over Q for Tdisc in D = 1, 2, 3; and
checks the Theorem 1.2 barrier algebra.
Layer 2: 65-digit pure outward-rounded mpmath.iv interval certifier (src/hp_certify.py, under python -O): encloses the roots u∗D of Φ′D (u) = 0 by certified sign change, proves
D
TD∗ < ΨD ( D+2
2 ) < 5(6/5) for D ∈ {2, . . . , 100}, certifies finite-ℓ = 400 discrete cosh
D
realizations on Z , encloses T ([0, 1]D ) via Hermite–Hadamard convexity bounds with
all series and integral tails bounded strictly inside mpmath.iv, and certifies Table 2.
Pointwise mpmath.mp asymptotics are stored in an explicitly separated Section B.
Layer 3: Independent test suite (tests/test_suite.py, pytest -W error): enforces bit-exact
JSON reproducibility, verifies cross-layer agreement between every Layer 1 exact
rational tℓ and Layer 2 interval enclosure, constructs explicit finite periodic 1D and
2D Heisenberg 1-magnon Hamiltonian matrices verifying Theorem 1.2(b), and tests
the 120◦ Y-star SOS (41) and kagome triangle bound (44) on random Hilbert-space
projections.
Layer 4: Pure-Init Lean 4.36.0 formalization (lean/, zero Mathlib, -DwarningAsError=true,
zero sorry, zero native_decide, strict constructive axiom whitelist propext and
Quot.sound, with zero Classical.choice): builds a constructive univariate/bivariate
Int polynomial reflection engine (PolyRing.lean) and proves all 27 universally
quantified theorems summarized in Table 3.

21


Table 3: Honest scope audit of the pure-Init Lean 4.36.0 formalization (lean/, 27/27 theorems
axiom-clean under propext and Quot.sound). Analytic continuum limits, translation-invariant
Jensen averaging, and Pólya–Bieberbach symmetrization are proved analytically in Sections 3–5
and certified numerically in Layer 2.
Lean module

Key universally quantified theorems Formally certified scope

HoneycombThreshold.lean

cWeight_midpoint, honeycomb_
midpoint_identity,
honeycomb_bound_lt_12_over_
5l2, honeycomb_prefactor_ge_
half, honeycomb_K2_branch,
honeycomb_rem_same3_lt_K1,
honeycomb_remainders_lt_K1

Exact inductive closed forms of all 8
finite sums from dj , cj ; Sc = Scd for
12
1
all ℓ ∈ N; tℓ < 5ℓ
2 , K3 /K1 ≥ 2 , and
all 4 Layer-Cake remainder bounds
(including du + dv = 0) strictly < K1
for all ℓ ≥ 3.

KagomeAndTriangular.lean

kagome_S0_gt_S13,
kagome_S13_gt_S23, kagome_
same_parity_lt_Kcross,
kagome_prefactor_ge_two_
thirds, kagome_bound_lt_48_
over_5l2,
triangular_K60_gt_K180,
triangular_K60_gt_K120,
triangular_nonadj_R_par_lt_
K180, triangular_nonadj_R_
par_lt_K60, triangular_
prefactor_ge_half,
triangular_bound_lt_1441_
over_75l2

Exact inductive closed forms of all
kagome (α = 1/6) and triangular
(C = 4/3) finite sums; all feasibility,
non-adjacent Rpar < K180 < K60 ,
prefactor, and threshold bounds
T
48
1441
tK
ℓ < 5ℓ2 and tℓ < 75ℓ2 for all ℓ ≥ 3.

EuclideanAndBarrierAlgebra.lean

theorem1_maclaurin_
positivity, theorem1_large_
u_factorization,
theorem2_rank1_test_limit,
theorem2_corner_
parallelogram, theorem2_
transverse_gradient_bound,
theorem2_1d_discrete_
torsion, three_projection_
sos_identity

Integer step 4n2 < 4n (∀n ≥ 3);
integer factorization
(2u − (D + 2))(u − 3); integer
specialization of the q → ∞
elimination step
(K∥ − K ≤ q(M − K0 + K∥ ) =⇒
K0 − K∥ ≤ M ) and transverse corner
bound; exact 1D discrete torsion
Tdisc (ℓ) = ℓ(ℓ+1)(ℓ+2)
; abstract
12
3-projection identity (0 axioms).

7

Discussion and Open Problems

Our results reveal a clean geometric picture of weighted-subsystem finite-size criteria for
frustration-free quantum spin systems:
(1) Why Ω(D) is unavoidable in weighted-subsystem criteria on Bℓ : On the hypercube [0, 1]D ,
the spin-1/2 Heisenberg ferromagnet has an open-boundary (Neumann) spectral gap
γℓ ∼ π 2 /(2ℓ2 ), which is independent of D. By contrast, the weighted-subsystem method on
Bℓ forces the weight profile to vanish on the boundary ∂[0, 1]D so that boundary anticommutators stay controlled, and simultaneously uses the translation-invariant Jensen averaging
denominator Kavg [13, Lemma 3.2], which trades L2 weight energy against (L1 )2 . In high
dimension D, a Dirichlet function cannot stay flat near ∂[0, 1]D without concentrating its
gradient in an O(1/D) boundary layer (Figure 1(b)), forcing the Rayleigh–Saint-Venant
ratio E(f )/I1 (f )2 to grow linearly as Θ(D). Theorem 1.2(a) proves an unconditional
( π1 + o(1))D/ℓ2 floor for arbitrary non-product weights valid across frustration-free nearest∗
neighbor projector Hamiltonians (within πe
2 ≈ 4.27 of TD ), while Theorem 1.2(b) sharpens
4
2
this to ( π + o(1))D/ℓ for smooth direction-independent profiles (within πe
8 ≈ 1.0675 of
∗
TD ).
(2) Unified 2D hierarchy and practical impact: The multiplier law (19) shows that across
22


our C3 -symmetric product-weight constructions on the four canonical 2D lattices (honeycomb, square, kagome, triangular), the asymptotic threshold is governed by the same
2D variational constant T2∗ = 7.12131 . . . multiplied by a purely combinatorial coordination/anticommutator factor κlat ∈ { 13 , 1, 43 , 83 }. For small finite clusters (ℓ = 3, 4, 5)
accessible to exact diagonalization or DMRG (as used in AKLT gap proofs [12, 17]), eliminating the +O(ℓ−3 ) overhead cuts the required local gap nearly in half on the honeycomb
lattice (0.1270 vs. 0.246 at ℓ = 3) and provides an explicit ℓ−2 weighted-subsystem criterion
for kagome spin models.
(3) Open problems: (a) Can non-weighted methods (such as an optimized detectability lemma [2]
or multi-degree SOS/SDP hierarchies [18]), alternative cluster geometries, or specialized
translation-invariant anisotropic schemes bypass the Saint-Venant Ω(D)/ℓ2 barrier and
achieve a dimension-independent constant C/ℓ2 on ZD ? (b) On the honeycomb, triangular,
and kagome lattices, can non-product 2D weight profiles close the remaining gap between
our thresholds (2.374, 18.990, 9.495) and the Heisenberg ferromagnet spin-wave benchmarks
(≈ 0.9, ≈ 5.3 [13]), and what is the sharp 2D non-Euclidean barrier? (c) Extending our
Y-star and triangle-shifted constructions to 3D pyrochlore and hyperkagome lattices is a
natural next step.

References
[1] Ian Affleck, Tom Kennedy, Elliott H. Lieb, and Hal Tasaki. Valence bond ground states in
isotropic quantum antiferromagnets. Communications in Mathematical Physics, 115(3):477–
528, 1988.
[2] Anurag Anshu. Improved local spectral gap thresholds for lattices of finite dimension.
Physical Review B, 101(16):165104, 2020.
[3] Anurag Anshu, Itai Arad, and Thomas Vidick. Simple proof of the detectability lemma
and spectral gap amplification. Physical Review B, 93(20):205142, 2016.
[4] Ludwig Bieberbach. Über eine Extremaleigenschaft des Kreises. Jahresbericht der Deutschen
Mathematiker-Vereinigung, 24:247–250, 1915.
[5] Toby S. Cubitt, David Perez-Garcia, and Michael M. Wolf. Undecidability of the spectral
gap. Nature, 528(7581):207–211, 2015.
[6] Mark Fannes, Bruno Nachtergaele, and Reinhard F. Werner. Finitely correlated states on
quantum spin chains. Communications in Mathematical Physics, 144(3):443–490, 1992.
[7] David Gosset and Evgeny Mozgunov. Local gap threshold for frustration-free spin systems.
Journal of Mathematical Physics, 57(9):091901, 2016.
[8] Stefan Knabe. Energy gaps and elementary excitations for certain VBS-quantum antiferromagnets. Journal of Statistical Physics, 52(3–4):627–638, 1988.
[9] Marius Lemm. Finite-size criteria for spectral gaps in D-dimensional quantum spin systems.
In Analytic Trends in Mathematical Physics, volume 741 of Contemporary Mathematics,
pages 283–298. American Mathematical Society, 2020.
[10] Marius Lemm and Angelo Lucia. On the critical finite-size gap scaling for frustration-free
Hamiltonians. Reviews in Mathematical Physics, 37(7):2550015, 2025.
[11] Marius Lemm and Evgeny Mozgunov. Spectral gaps of frustration-free spin systems with
boundary. Journal of Mathematical Physics, 60(5):051901, 2019.
23


[12] Marius Lemm, Anders W. Sandvik, and Ling Wang. Existence of a spectral gap in the
Affleck–Kennedy–Lieb–Tasaki model on the hexagonal lattice. Physical Review Letters,
124(17):177204, 2020.
[13] Marius Lemm and Tianyu Xiang. Quantitatively improved finite-size criteria for spectral
gaps. Journal of Physics A: Mathematical and Theoretical, 55(29):295203, 2022.
[14] Bruno Nachtergaele. The spectral gap for some spin chains with discrete symmetry breaking.
Communications in Mathematical Physics, 175(3):565–606, 1996.
[15] George Pólya. Torsional rigidity, principal frequency, electrostatic capacity and symmetrization. Quarterly of Applied Mathematics, 6(3):267–277, 1948.
[16] George Pólya and Gábor Szegő. Isoperimetric Inequalities in Mathematical Physics, volume 27 of Annals of Mathematics Studies. Princeton University Press, 1951.
[17] Nicholas Pomata and Tzu-Chieh Wei. Demonstrating the Affleck–Kennedy–Lieb–Tasaki
spectral gap on 2D degree-3 lattices. Physical Review Letters, 124(17):177203, 2020.
[18] Kshiti Sneh Rai, Ilya Kull, Patrick Emonts, Jordi Tura, Norbert Schuch, and Flavio Baccari.
A hierarchy of spectral gap certificates for frustration-free spin systems. Quantum, 10:2065,
2026.

24
