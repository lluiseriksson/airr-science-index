# Area-Law Confinement and Absence of High-Temperature Deconfinement at Arbitrarily Large Fundamental Coupling in 4D SU(N) Anti-Adjoint Lattice Gauge Theory on Z^4 and D_4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3SGM2WTF428FR9F1/](https://airr.science/papers/ARR-2026-3SGM2WTF428FR9F1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3SGM2WTF428FR9F1/ARR-2026-3SGM2WTF428FR9F1-v1.pdf](https://airr.science/papers/ARR-2026-3SGM2WTF428FR9F1/ARR-2026-3SGM2WTF428FR9F1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3SGM2WTF428FR9F1` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** SU(N) lattice gauge theory, Bhanot-Creutz anti-adjoint action, Wilson-loop area law, Polyakov-loop correlator, adaptive-exponent chessboard estimate, site-reflection positivity, D4 root lattice, symplectic constant-flux ground state, center-Fourier contour resummation, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 5.55/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263sgm2wtf428fr9f1.v1](https://n2t.net/ark:/77985/a1arr20263sgm2wtf428fr9f1.v1)

## How to Cite

> Lluis Eriksson (2026). Area-Law Confinement and Absence of High-Temperature Deconfinement at Arbitrarily Large Fundamental Coupling in 4D SU(N) Anti-Adjoint Lattice Gauge Theory on Z^4 and D_4. AIRR.SCIENCE, ARR-2026-3SGM2WTF428FR9F1 (v1). https://airr.science/papers/ARR-2026-3SGM2WTF428FR9F1/

```bibtex
@article{arr_2026_3sgm2wtf428fr9f1,
  author  = {Lluis Eriksson},
  title   = {{Area-Law Confinement and Absence of High-Temperature Deconfinement at Arbitrarily Large Fundamental Coupling in 4D SU(N) Anti-Adjoint Lattice Gauge Theory on Z^4 and D_4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3SGM2WTF428FR9F1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3SGM2WTF428FR9F1/},
}
```

## Abstract

We prove a volume-uniform Wilson-loop area law and the absence of finite-temperature deconfinement at arbitrarily high lattice temperature (down to L_t = 4) and arbitrarily large fundamental coupling beta_F -> +inf in four-dimensional SU(N) lattice gauge theory with an anti-adjoint Bhanot-Creutz interaction S(U) = sum_P (beta_F Re((1/N) Tr V_P) - gamma |(1/N) Tr V_P|^2) for every gauge rank N >= 2 on both the hypercubic torus Z^4_L (L in 4N) and the body-centered hypercubic root torus D_{4,L} = D_4/(2L Z^4) (L in 2N N). For any target per-plaquette decay rate sigma_pl >= ln 2, we derive an explicit closed-form parabolic-logarithmic confinement wedge gamma >= D_Lambda(N, sigma_pl) * beta_F_tilde^2 * ln(B_Lambda(N, sigma_pl) * beta_F_tilde^2) inside which rectangular Wilson loops of sides 1 <= R, T <= L/2 obey |(1/N) <Tr W_{R x T}>| <= (Delta_0/(2 Delta)) exp(-A_unit * sigma_pl * R * T), with A_unit(Z^4) = 1, A_unit(D_4) = 4, and Delta_0/(2 Delta) in {3/20, 4/21}. On finite-temperature tori Z^3_L x Z_{L_t} (L, L_t in 4N), the exact same L_t-independent wedge enforces exponential decay of two-point Polyakov-loop correlators, vanishing Polyakov long-range order, and a linear lower bound on the modulus-regularized static quark-antiquark free energy. The proof combines global periodic traceless ground states (2-periodic alternating 1-form on Z^4_L and 12 symplectic unit-flux 2-forms on D_{4,L}) with an explicit Lipschitz-2 SU(k) -> S^{2k-1} section giving the all-N Haar-ball floor (theta/(6N))^{N^2-1}; an exact Z_N center-Fourier connected-contour resummation identity; unconditional site-reflection positivity with exact orthogonal reflection-grid orbit decompositions (K(Z^4) = 24 transverse-parity orbits, K(D_4) = 32 omitted-vertex parity-invariant orbits) paired with an adaptive-exponent chessboard estimate (p = 2mK, m = ceil(Delta A_Z) = Theta(ln gamma)); and an exact Z/NZ barycentric quarter-square homology chain map proving |S_1| >= 4RT on D_{4,L}. We also establish a sharp phase-diagram contrast against the complementary linear sector 0 <= 2*gamma < beta_F, where an exact Peierls gap enforces exponential concentration at the perturbative vacuum (<|u_P|^2> -> 1 vs -> 0). All 21 core algebraic, geometric, and site-RP orbit theorems are verified in standalone Lean 4.36.0 (0 sorry, 0 Classical.choice), and 56 operating points are certified to 50 digits by an AST-audited zero-float interval certifier (9/9 pytest).

## Full Text

Area-Law Confinement and Absence of
High-Temperature Deconfinement at Arbitrarily Large
Fundamental Coupling in 4D SU(N ) Anti-Adjoint
Lattice Gauge Theory on Z4 and D4
Lluís Eriksson
Independent Researcher, Östersund, Sweden
AIRR.SCIENCE Archive Record ARR-2026-3SGM2WTF428FR9F1 (v1)

December 9, 2026

Abstract
We prove a volume-uniform Wilson-loop area law and the absence of finite-temperature deconfinement at arbitrarily high temperature and arbitrarily large fundamental coupling βF → +∞
in four-dimensional SU(N ) lattice gauge theory with an anti-adjoint Bhanot–Creutz interaction,
!


2
X
1
1
Tr VP − γ
Tr VP
,
βF > 0, γ > 0,
SβF ,−γ (U ) =
βF Re
N
N
P ∈P(ΛL )

for every gauge rank N ≥ 2 on both the hypercubic torus Z4L (L ∈ 4N) and the body-centered
hypercubic root torus D4,L = D4 /(2LZ4 ) (L ∈ 2N N). Specifically, for any target per-plaquette
decay rate σpl ≥ ln 2, we derive an explicit closed-form parabolic–logarithmic confinement wedge

γ ≥ DΛ (N, σpl ) β̃F2 ln BΛ (N, σpl ) β̃F2 ,
β̃F := max(βF , 1),

with DΛ (N, σpl ) = Θ N 4 e2σpl (σpl + ln N ) , inside which rectangular Wilson loops of sides
1 ≤ R, T ≤ L/2 satisfy the uniform area law


1
Tr WR×T
N


≤
ΛL


∆0 (Λ)
exp − Aunit (Λ) σpl RT ,
2∆(Λ)

where Aunit (Z4 ) = 1, Aunit (D4 ) = 4, and ∆0 /(2∆) ∈ {3/20, 4/21} < 1. On finite-temperature
tori Z3L × ZLt (L, Lt ∈ 4N), the exact same Lt -independent wedge enforces exponential de3
cay of the two-point Polyakov-loop correlator ⟨( N1 Tr P⃗0 )( N1 Tr P⃗x )∗ ⟩ ≤ 20
exp(−σpl Lt ∥⃗x∥∞ ),
vanishing Polyakov long-range order, and a linear lower bound on the modulus-defined static
quark–antiquark free energy for every fixed Lt ∈ 4N (down to the highest lattice temperature
Lt = 4) and arbitrarily large βF .
The proof introduces four self-contained ingredients: (i) global periodic traceless ground
states (Tr VP = 0 on every plaquette) constructed via a 2-periodic alternating gauge field on Z4L
and the 12 self-dual/anti-self-dual symplectic 2-forms on D4,L , paired with an explicit Lipschitz-2
local section of SU(k) → S 2k−1 yielding the universal Haar-ball volume floor µSU(N ) (Bθ (U0 )) ≥
2
(θ/(6N ))N −1 ; (ii) an exact ZN center-Fourier connected-contour resummation identity valid at
arbitrary coupling; (iii) unconditional site-reflection positivity with exact orthogonal reflectiongrid orbit decompositions (K(Z4 ) = 24 transverse-parity orbits on Z4L and K(D4 ) = 32
omitted-vertex parity-invariant orbits on D4,L ) combined with an adaptive-exponent chessboard
estimate (p = 2mK, m = ⌈∆AZ ⌉ = Θ(ln γ)) defeating the polynomial-in-γ partition-function
entropy blowup; and (iv) an exact Z/N Z barycentric quarter-square homology chain map
proving minimal contour area |S1 | ≥ 4RT on D4,L . We also establish a sharp phase-diagram
dichotomy against the complementary linear sector 0 ≤ 2γ < βF , where an exact Borgs–Seiler
Peierls gap enforces exponential concentration at the perturbative vacuum (⟨| N1 Tr VP |2 ⟩ → 1),

1


in contrast to traceless concentration (⟨| N1 Tr VP |2 ⟩ → 0) in the anti-adjoint confinement wedge.
All 21 core algebraic, geometric, and orbit-combinatorial theorems are formally verified in
standalone Lean 4.36.0 with zero sorry and zero Classical.choice, and 56 explicit wedge
points are certified to 50 decimal digits by an AST-audited zero-float interval verifier.

1

Introduction and Main Results

1.1

Motivation and Context

Establishing quark confinement—an area-law decay of Wilson loop expectations in the thermodynamic limit—in four-dimensional non-Abelian SU(N ) lattice gauge theory [13, 9, 10, 6] remains
one of the central open challenges of mathematical physics. For the standard Wilson action
P
SW (U ) = βF P Re( N1 Tr VP ), Osterwalder and Seiler [9] proved a strict area law via strongcoupling cluster expansions for sufficiently small βF < β0 (N ), while Borgs and Seiler [4] proved that
at nonzero temperature (fixed temporal extent Lt ) the theory undergoes deconfinement (spontaneous breaking of ZN center symmetry) once βF is sufficiently large. Whether confinement persists
in four dimensions at arbitrarily large fundamental coupling βF → +∞ for the pure Wilson action
(γ = 0) is intimately tied to the continuum Yang–Mills mass gap problem.
A natural question, first explored in the early lattice gauge literature on variant actions [2,
1, 8, 11, 12], is how the confinement mechanism responds when the fundamental Wilson action
is deformed by an adjoint plaquette term. In the Bhanot–Creutz mixed fundamental–adjoint
action [2],
SβF ,−γ (U ) =

X

sβF ,−γ (VP ),

sβF ,−γ (V ) := βF Re u(V ) − γ|u(V )|2 ,

(1)

P ∈P(ΛL )
BC > 0 represents a negative
where u(V ) := N1 Tr V ∈ C satisfies |u(V )| ≤ 1, the parameter γ = −βA

(anti-adjoint) coupling in the standard Bhanot–Creutz convention SBC =
BC
βA
| Tr VP |2 ) with βF
N2

BC
βF
P ( N Re Tr VP +

P

BC . Notice two decisive structural properties of the
= βFBC and γ = −βA
2
anti-adjoint term −γ|u(VP )| :

1. It is strictly invariant under the global ZN center symmetry VP 7→ ζVP (ζ ∈ ZN ), whereas
the fundamental term βF Re u(VP ) couples explicitly to the center phase.
2. For large γ > 0, it penalizes nonzero plaquette traces and drives typical plaquettes toward
the codimension-2 traceless locus Tr VP = 0, where the fundamental coupling βF Re u(VP )
becomes weak even when βF ≫ 1 is arbitrarily large.
Turning this heuristic intuition into a rigorous, volume-uniform confinement proof for all N ≥ 2
at arbitrarily large βF → +∞ faces two serious mathematical obstacles:
• Entropy blowup in standard chessboard estimates. Controlling the probability of nontraceless ("bad") plaquettes |uP | > ε/βF requires Fröhlich–Israel–Lieb–Simon (FILS) reflectionpositivity chessboard estimation [7, 3]. However, at large γ, the partition function ZΛL carries
1
2
a Gaussian localization penalty ∼ γ − 2 (N −1)|E| around the traceless manifold. In a naive
1
2
−1/|P|
chessboard bound, this injects a per-plaquette prefactor ZΛL
∼ γ 2 rΛ (N −1) that diverges
as γ → ∞, overpowering the small contour weight ε ≪ 1.
• Global compatibility of traceless ground states and reflection positivity on non-hypercubic 4D
geometries. To obtain a uniform partition-function lower bound without boundary defects, one
must construct an exact periodic gauge configuration U (0) ∈ SU(N )E on the finite 4D torus
for which every plaquette simultaneously satisfies Tr VP (U (0) ) = 0, while also keeping the
torus geometry compatible with reflection positivity and exact Z/N Z minimal-area homology.
This is especially subtle on Celmaster’s body-centered hypercubic root lattice D4 [5], where
plaquettes are equilateral triangles rather than squares.
2


In this work, we overcome both obstacles completely and constructively, yielding an elementary,
fully self-contained proof of area-law confinement and absence of high-temperature deconfinement
throughout an explicit unbounded wedge of the (βF , γ)-plane for all N ≥ 2 on both Z4 and D4 .

1.2

Lattice Geometries and Conventions

We consider two four-dimensional periodic lattice geometries ΛL = (V, E, P) with normalized Haar
Q
product measure dU = e∈E dUe on SU(N )E (N ≥ 2):
1. Hypercubic torus Z4L := (Z/LZ)4 with side length L ∈ 4N, and its finite-temperature
anisotropic counterpart Z4L,Lt := (Z/LZ)3 × (Z/Lt Z) with L, Lt ∈ 4N (divisibility by 4 ensures
that opposite-parity site reflections avoid orbit plaquettes on both antipodal hyperplanes; see
Proposition 4.1). Elementary plaquettes are unit squares (LP = 4).
2. Body-centered hypercubic (D4 ) root torus D4,L := D4 /(2LZ4 ) with L ∈ 2N N, where
D4 = {x ∈ Z4 : x0 + x1 + x2 + x3 ≡ 0 (mod 2)}. Nearest-neighbor edges correspond to the 24
minimal roots Φ(D4 ) = {permutations of (±1, ±1, 0, 0)} of squared Euclidean length 2, and
elementary plaquettes are equilateral triangles {x, x + r1 , x + r2 } with r1 , r2 ∈ Φ(D4 ) and
r1 · r2 = 1 (so r1 − r2 ∈ Φ(D4 ) and LP = 3).
Table 1: Exact combinatorial and geometric parameters of the 4D periodic tori Z4L (L ∈ 4N) and
D4,L = D4 /(2LZ4 ) (L ∈ 2N N). Here rΛ = |E|/|P|, LP is the plaquette perimeter, ∆0 is the number
of plaquettes incident to an edge, ∆ is the maximum edge-adjacency degree in the plaquette graph
GP , K is the number of site-reflection orbits of plaquettes, and Aunit is the minimal plaquette
count per unit (R, T ) rectangle.
Lattice ΛL

|V |

|E|

|P|

rΛ = |E|/|P|

LP

∆0

∆

K

Aunit

Z4L
D4,L

L4
8L4

4L4
96L4

6L4
256L4

2/3
3/8

4
3

6
8

20
21

24
32

1
4

Table 1 records the exact parameters of both lattices (all verified in Section 4 and formalized in
Lean 4.36.0). For an oriented closed loop γ of edges on ΛL , its Wilson loop is the ordered product
Q
Z4 be the coordinate rectangle [0, R] × [0, T ] × {0} × {0}
Wγ (U ) := e∈γ Ue ∈ SU(N ). On Z4L , let γR,T
D4
(1 ≤ R, T ≤ L/2). On D4,L , let γR,T
be the diagonal rectangle in the (x0 , x1 , 0, 0)-plane spanned
by R steps of the root u+ = (1, 1, 0, 0) and T steps of the orthogonal root u− = (1, −1, 0, 0)
(1 ≤ R, T ≤ L/2), whose Euclidean 2D area is 2RT . The partition function and Gibbs expectation
are
Z
Z
Y
Y
1
F (U )
w(VP ) dU, (2)
ZΛL (βF , −γ) :=
w(VP ) dU,
⟨F ⟩ΛL :=
ZΛL SU(N )E
SU(N )E P ∈P
P ∈P
where w(V ) := exp βF Re u(V ) − γ|u(V )|2 > 0.


1.3

Main Theorems

For Λ ∈ {Z4 , D4 }, N ≥ 2, and any target per-plaquette decay parameter σpl ≥ ln 2, define the
explicit positive constants
1
,
9∆(Λ)(N − 1)eσpl
2∆(Λ) + 1 ∆(Λ) rΛ 2
+
(N − 1),
κm (Λ, N ) :=
7
2

ln 1/ε(Λ, N, σpl )
DΛ (N, σpl ) := 8K(Λ) κm (Λ, N )
,
ε(Λ, N, σpl )2

ε(Λ, N, σpl ) :=

BΛ (N, σpl ) := 18N 2 LP (Λ)2 DΛ (N, σpl ).
3

(3)
(4)
(5)
(6)


Theorem 1.1 (Unbounded Parabolic–Logarithmic Area-Law Confinement on Z4 and D4 ). Let
Λ ∈ {Z4 , D4 }, N ≥ 2, βF > 0, and σpl ≥ ln 2. Set β̃F := max(βF , 1). Whenever the anti-adjoint
coupling satisfies

γ ≥ DΛ (N, σpl ) β̃F2 ln BΛ (N, σpl ) β̃F2 ,
(7)
the rectangular Wilson loop expectation on every periodic torus ΛL (L ∈ 4N for Z4L ; L ∈ 2N N for
D4,L ) obeys the volume-uniform area law


1
Tr Wγ Λ
R,T
N


∆0 (Λ)
exp − Aunit (Λ) σpl RT
2∆(Λ)


≤
ΛL

∀ 1 ≤ R, T ≤

L
,
2

(8)

4

∆0 (Z )
∆0 (D4 )
3
4
4
where 2∆(Z
4 ) = 20 , Aunit (Z ) = 1, 2∆(D ) = 21 , and Aunit (D4 ) = 4. Consequently, the lower
4
infinite-volume lattice string tension

1
−
ln
RT

σ Λ (βF , −γ) := lim inf lim inf
R,T →∞ L→∞


1
Tr Wγ Λ
R,T
N

!


ΛL

satisfies σ Λ (βF , −γ) ≥ Aunit (Λ) σpl > 0 for arbitrarily large βF > 0, and diverges to +∞ as
γ/(βF2 ln βF ) → +∞ at fixed N .
Remark 1.2 (Sharper implicit threshold). Condition (7) is a fully explicit closed-form sufficient
condition obtained via the logarithmic bootstrap (Lemma 5.3). As proved in Section 5, the
area law (8) already holds whenever γ ≥ max(1, βF2 ) satisfies the sharper implicit inequality
γ ≥ 2pε−2 ln 1/(εe2ε ) βF2 with m = ⌈∆AZ (Λ, N, γ)⌉ and p = 2mK, which improves the prefactor
by roughly a factor of 2 (see Table 2).
Theorem 1.3 (Absence of Finite-Temperature Deconfinement for All Lt ∈ 4N). Let N ≥ 2,
βF > 0, σpl ≥ ln 2, and let Z4L,Lt = (Z/LZ)3 × (Z/Lt Z) with arbitrary spatial and temporal extents
Q t −1
L, Lt ∈ 4N. For each spatial site ⃗x ∈ (Z/LZ)3 , let P⃗x := L
t=0 U(⃗
x,t),3̂ ∈ SU(N ) denote the
temporal Polyakov loop, and write z ∗ for the complex conjugate of z ∈ C. Whenever γ satisfies the
Lt -independent wedge condition (7) for Λ = Z4 (with K(Z4 ) = 24), the two-point Polyakov-loop
correlator satisfies


1
Tr P⃗0
N


∗
1
Tr P⃗x
N


≤
Z4L,L

t


3
exp − σpl Lt ∥⃗x∥∞
20

(1 ≤ ∥⃗x∥∞ ≤ L/2),

(9)

where ∥⃗x∥∞ := maxi∈{0,1,2} min(|xi |, L − |xi |).
Corollary 1.4 (Vanishing Polyakov Long-Range Order and Linear Static Quark–Antiquark Free
Energy). Under the hypotheses of Theorem 1.3:
1. Linear free-energy lower bound. Defining the modulus-regularized finite-volume static quark–
antiquark free energy Fqq̄ (⃗x; L, Lt ) := − L1t ln ⟨u(P⃗0 )u(P⃗x )∗ ⟩Z4
∈ (−∞, +∞] (which avoids
L,Lt

assuming positivity of the correlator at arbitrary non-reflection-symmetric separations ⃗x),
taking − L1t ln of (9) yields
1
20
Fqq̄ (⃗x; L, Lt ) ≥ σpl ∥⃗x∥∞ +
ln
Lt
3


> σpl ∥⃗x∥∞

∀ 1 ≤ ∥⃗x∥∞ ≤

L
.
2

2. Absence of ZN Polyakov long-range order. The volume-averaged Polyakov-loop order parameter
obeys
*

1
L3

X

1
Tr P⃗x
N
3

⃗
x∈(Z/LZ)

2+

1
≤ 3
L

Z4L,L
t

∞
3 X
1+
(26R2 ) e−σpl Lt R
20 R=1

and lim sup∥⃗x∥∞ →∞ lim supL→∞ ⟨u(P⃗0 )u(P⃗x )∗ ⟩Z4

L,Lt

Lt = 4) and arbitrarily large βF > 0.
4

!

−→ 0

(L → ∞),

= 0 at every fixed Lt ∈ 4N (down to


Proof. Part (1) is immediate from (9). For Part (2), translation invariance gives ⟨| L13 ⃗x u(P⃗x )|2 ⟩ =
P
L−3 ⃗x ⟨u(P⃗0 )u(P⃗x )∗ ⟩. Separating ⃗x = ⃗0 (where |u(P⃗0 )|2 ≤ 1) and counting sites on the ℓ∞ -sphere
{⃗x : ∥⃗x∥∞ = R} (R ≥ 1) by (2R + 1)3 − (2R − 1)3 = 24R2 + 2 ≤ 26R2 , applying (9) gives the
stated convergent bound O(L−3 ) → 0.
P

Theorem 1.5 (Phase-Diagram Dichotomy: Linear-Sector Ordering vs. Traceless Confinement).
Let Λ ∈ {Z4 , D4 } and N ≥ 2.
1. Complementary linear sector (0 ≤ 2γ < βF ). For every V ∈ SU(N ), the single-plaquette
action attains its unique global maximum smax = βF − γ at V = I and satisfies the exact
Borgs–Seiler Peierls gap identity
smax − sβF ,−γ (V ) = (βF − 2γ) 1 − Re u(V ) + γ 1 − u(V )


2

≥ (βF − 2γ) 1 − Re u(V ) . (10)


Consequently, for every βF ≥ 1, every 0 ≤ 2γ < βF , every δ ∈ (0, 2], and every finite torus
ΛL (L ∈ 4N on Z4L ; L ∈ 2N on D4,L ),


PΛL 1 − Re u(VP ) ≥ δ


≤ exp K(Λ) 1 + rΛ (N 2 − 1) ln(6N LP

p


βF ) − (βF − 2γ)δ . (11)


In particular, along any ray γ = αβF with 0 ≤ α < 12 , as βF → +∞ uniformly in L,
plaquettes concentrate exponentially at the perturbative vacuum: ⟨Re u(VP )⟩ΛL → 1 and
⟨|u(VP )|2 ⟩ΛL → 1.
2. Traceless concentration in the parabolic–logarithmic wedge. Conversely, whenever (7) holds
with σpl ≥ ln 2 and βF ≥ 1, on every ΛL (L ∈ 4N on Z4L ; L ∈ 2N N on D4,L ) the bad-plaquette
probability satisfies


PΛL |u(VP )| >

ε(Λ, N, σpl )
βF


≤


p

e3/80 ε(Λ, N, σpl )


<

1
8∆(Λ)(N − 1)eσpl

4∆(Λ)K(Λ)

,

(12)
uniformly in L, where p = 2mK ≥ 4∆K (4∆K = 1920 on Z4 and 2688 on D4 ). In particular,
⟨|u(VP )|2 ⟩ΛL ≤ (ε/βF )2 + (e3/80 ε)p , which vanishes as σpl → +∞ (i.e., γ/(βF2 ln βF ) → +∞).
Remark 1.6 (Scope, Continuum Physics, and Reflection Positivity). Two clarifications place Theorems 1.1–1.5 accurately within constructive lattice gauge theory. First, our confinement wedge (7)
lies in the strongly anti-adjoint regime γ ≳ N 4 e2σpl βF2 ln βF , where typical plaquettes concentrate
near the traceless locus Tr VP = 0 rather than the perturbative identity vacuum VP = I relevant to
the asymptotic-freedom continuum limit of pure Wilson Yang–Mills theory (γ = 0). Our results
therefore establish a constructive strong-anti-adjoint confinement mechanism and a rigorous largeβF phase-diagram dichotomy (0 ≤ 2γ < βF identity-ordered vs. γ ≳ βF2 ln βF traceless-confining),
rather than a statement about the γ = 0 continuum limit. Second, our chessboard arguments
use exclusively site-reflection positivity (reflection across hyperplanes of lattice sites cutting zero
plaquettes), which holds unconditionally for every real inversion-invariant plaquette action on
both Z4L and D4,L (Proposition 4.1). On Z4L , link-reflection positivity (which would give K = 6
orbits and a positive single-step physical transfer matrix) can fail at negative adjoint coupling
βA = −γ < 0, which is precisely why pure site reflections split Z4L into K(Z4 ) = 24 transverse-parity
orbits requiring L, Lt ∈ 4N. On D4,L , all lattice reflections are pure site reflections, yielding
K(D4 ) = 32 orbits and a positive semi-definite two-step transfer matrix T2 ⪰ 0 throughout the
entire (βF , γ)-plane.

5


2

Global Traceless Ground States and All-N Haar-Ball Lower
Bound

2.1

Explicit Traceless Ground States on Z4L and D4,L

Proposition 2.1 (Diagonal Traceless Element of SU(N )). For every integer N ≥ 2, the diagonal
matrix

N −1
DN := diag eiπ(2k−(N −1))/N
(13)
k=0

−1
2N = I
N
N −1 I ).
satisfies DN ∈ SU(N ), Tr(DN ) = Tr(DN
) = 0, and DN
N (moreover DN = (−1)
N

Proof. Each diagonal entry has unit modulus, so DN is unitary. The sum of exponents is
iπ PN −1
− (N − 1)) = 0, giving det DN = 1. Factoring out e−iπ(N −1)/N gives Tr DN =
k=0 (2k P
N
−1 2πik/N
−1
e−iπ(N −1)/N N
= 0, and Tr(DN
) = Tr DN = 0. Finally, (eiπ(2k−(N −1))/N )N =
k=0 e
iπ(2k−(N
−1))
N
−1
2N
e
= (−1)
, whence DN = IN .
Proposition 2.2 (Global Periodic Traceless Configurations on Z4L , Z4L,Lt , and D4,L ). For every
integer N ≥ 2:
1. Hypercubic tori (Z4L with L ∈ 2N, and Z4L,Lt with L, Lt ∈ 2N). Define the 2-periodic integer
P
1-form Aµ (x) := µ−1
ν=0 (xν mod 2) for µ ∈ {0, 1, 2, 3} (with empty sum A0 (x) = 0) and set
Aµ (x)
(0)
U(x,x+eµ ) := DN
. Then U (0) is strictly periodic on Z4L (and on Z4L,Lt ), and every plaquette
(−1)xν

P = (x; ν, µ) (0 ≤ ν < µ ≤ 3) has holonomy VP (U (0) ) = DN
Tr VP (U (0) ) = 0.

−1
∈ {DN , DN
}, hence

2. Root torus (D4,L = D4 /(2LZ4 ) with L ∈ 2N N). Let B := e0 ∧ e1 + e2 ∧ e3 be the standard
symplectic skew-symmetric bilinear form on Z4 ,
xT By := (x0 y1 − x1 y0 ) + (x2 y3 − x3 y2 ),
(0)

T

x Br for every site x ∈ D and root r ∈ Φ(D ). Then U (0) satisfies
and define U(x,x+r) := DN
4
4
(0)

(0)

exact edge antisymmetry U(x+r,x) = (U(x,x+r) )−1 , is strictly periodic modulo 2LZ4 , and every
elementary triangle T = (x, x + r1 , x + r2 ) (r1 , r2 ∈ Φ(D4 ), r1 · r2 = 1) has holonomy
rT Br2

VT (U (0) ) = DN1

−1
∈ {DN , DN
}, hence Tr VT (U (0) ) = 0.

Proof. (1) Since xν mod 2 depends only on the parity of xν , Aµ (x) is 2-periodic in every coordinate,
hence strictly periodic on Z4L and Z4L,Lt whenever L, Lt are even. Because DN is Abelian (powers
of a single matrix), the plaquette holonomy around (x, x + eν , x + eν + eµ , x + eµ ) with ν < µ has
exponent
Fνµ (x) = Aν (x) + Aµ (x + eν ) − Aν (x + eµ ) − Aµ (x)
= (xν + 1) mod 2 − (xν mod 2) = (−1)xν ∈ {−1, +1}.


(2) Skew-symmetry uT Bv = −v T Bu implies rT Br = 0, so (x + r)T B(−r) = −xT Br, giving exact
link antisymmetry. Under a torus translation x 7→ x + 2Leµ , the exponent shifts by 2L(eTµ Br) ∈
2L(eT Br)

2LZ ⊆ 2N Z (since N | L and eTµ Br ∈ {−1, 0, 1}), so DN µ
= IN by Proposition 2.1, establishing
4
strict periodicity on D4 /(2LZ ). Around any triangle (x, x + r1 , x + r2 ), the total exponent is
xT Br1 + (x + r1 )T B(r2 − r1 ) + (x + r2 )T B(−r2 ) = r1T Br2 − r1T Br1 − r2T Br2 = r1T Br2 ,
independent of x. Now write r1 , r2 ∈ Φ(D4 ) with r1 · r2 = 1. Every root has exactly two nonzero
coordinates in {±1}; since r1 · r2 = 1, r1 and r2 share exactly one nonzero coordinate index
i ∈ {0, 1, 2, 3} (with the same sign) and have disjoint second nonzero indices j, k ∈ {0, 1, 2, 3} \ {i}
(j =
̸ k). Pair the indices into the two symplectic blocks {0, 1} and {2, 3}. Exactly two of the
6


three distinct indices {i, j, k} lie in one block and the third lies in the other block. Writing the
matrix entry Bab , the only pair among {i, j} × {i, k} with Bab ̸= 0 is the unique pair of distinct
indices in the same symplectic block, whose entries contribute ±1. Hence r1T Br2 ∈ {−1, +1} for
all 96 origin triangles! (In fact, exhaustive check over {−1, 0, 1}6 formalized in Lean 4.36.0 shows
there are exactly 12 such unit-flux forms: the 12 self-dual and anti-self-dual symplectic 2-forms
±ea ∧ eb ± ec ∧ ed .)

2.2

Explicit Lipschitz-2 Local Section of SU(k) → S 2k−1 and Haar-Ball Volume

2k−1
Lemma 2.3 (Explicit Local Section of SU(k) → S 2k−1 ). For every k ≥ 2, let S+
:= {v =
2k−1
T
k−1
2
2
(v1 , w) ∈ C × C
: |v1 | + ∥w∥2 = 1, Re(v1 ) > 0}. For v ∈ S+ , set r := |v1 | ∈ (0, 1],
α := v1 /r ∈ U(1), u := α−1 v = (r, w̃)T , and define

!

H(u) :=

r
−w̃∗
,
1
w̃w̃∗
w̃ Ik−1 − 1+r

Dk (α) := diag(α, ᾱ, 1, . . . , 1),

Rk (v) := H(u)Dk (α).

(14)
2k−1
Then Rk : S+
→ SU(k) is smooth, satisfies Rk (v)e1 = v, and obeys the operator-norm Lipschitz
bound
2k−1
∥Rk (v) − Ik ∥op ≤ 2∥v − e1 ∥2
∀ v ∈ S+
.
(15)
Proof. Using r2 + ∥w̃∥22 = 1 (so ∥w̃∥22 /(1 + r) = 1 − r), direct block multiplication verifies
H(u)∗ H(u) = Ik : the (1, 1) entry is r2 + ∥w̃∥22 = 1; the (1, 2) block is (−r + 1 − (1 − r))w̃∗ = 0; and
2
∗
the (2, 2) block is Ik−1 + (1 − 1+r
+ 1−r
1+r )w̃ w̃ = Ik−1 . If w̃ = 0, then r = 1 and H(u) = Ik . If w̃ ̸= 0,
√
let s := ∥w̃∥2 = 1 − r2 > 0 and ŵ := w̃/s. On the 2-dimensional subspace span{e1 , (0, ŵ)T },
H(u) acts as the real rotation ( rs −s
r ) of determinant 1, while on its orthogonal complement it acts
as Ik−2 . Hence H(u) ∈ SU(k) and
∥H(u) − Ik ∥op =

r − 1 −s
s
r−1

!

=

q

q

(1 − r)2 + s2 =

2(1 − r) = ∥u − e1 ∥2 .

op

Since Dk (α) ∈ SU(k) (valid for all k ≥ 2), Rk (v) = H(u)Dk (α) ∈ SU(k), and Rk (v)e1 =
H(u)(αe1 ) = αu = v. By unitary invariance of ∥ · ∥op ,
∥Rk (v) − Ik ∥op ≤ ∥H(u)(Dk (α) − Ik )∥op + ∥H(u) − Ik ∥op = |α − 1| + ∥u − e1 ∥2 .
Finally, ∥v − e1 ∥22 = 2(1 − Re v1 ) = 2(1 − r Re α). Because r ∈ (0, 1] and Re α = Re(v1 )/r ∈ (0, 1],
we have both r Re α ≤ Re α and r Re α ≤ r, whence
|α − 1| =

q

2(1 − Re α) ≤ ∥v − e1 ∥2

and

∥u − e1 ∥2 =

q

2(1 − r) ≤ ∥v − e1 ∥2 .

Adding the two inequalities yields (15).
Proposition 2.4 (All-N Haar-Ball Volume Lower Bound). For every integer N ≥ 2, every
U0 ∈ SU(N ), and every θ ∈ (0, 1], the normalized Haar measure µSU(N ) satisfies


µSU(N ) U ∈ SU(N ) : ∥U − U0 ∥op ≤ θ


≥

θ
6N

N 2 −1

.

(16)

Proof. By left-invariance of µSU(N ) and unitary invariance of ∥ · ∥op , set U0 = IN . Iterating the
πk
principal fibration SU(k − 1) ,→ SU(k) −→
S 2k−1 (πk (U ) = U e1 ) from k = N down to k = 2, the
map


Φ(vN , . . . , v2 ) := RN (vN ) diag 1, RN −1 (vN −1 ) · · · diag IN −2 , R2 (v2 )
2k−1
is a diffeomorphism from N
onto an open subset of SU(N ) whose complement has Haar
k=2 S+
measure zero. By SU(k)-invariance of the uniform surface measure σ2k−1 on S 2k−1 and leftinvariance of µSU(k−1) on the fibers, the pullback of µSU(N ) under Φ equals the product probability
Q
measure N
k=2 dσ2k−1 (vk ).

Q

7


Set δ := 2(Nθ−1) ∈ (0, 12 ]. Whenever ∥vk − e1 ∥2 ≤ δ for all k ∈ {2, . . . , N }, we have Re(vk,1 ) =
2k−1
1 − 12 ∥vk − e1 ∥22 ≥ 87 > 0 (so vk ∈ S+
), and telescoping unitary factors with Lemma 2.3 gives

∥Φ(vN , . . . , v2 ) − IN ∥op ≤

N
X

N
X

∥Rk (vk ) − Ik ∥op ≤

k=2

2∥vk − e1 ∥2 ≤ 2(N − 1)δ = θ.

k=2
(k)

(k)

Hence µSU(N ) (Bθ (IN )) ≥ N
= {v ∈ S 2k−1 : ∥v − e1 ∥2 ≤ δ} is the
k=2 σ2k−1 (Cδ ), where Cδ
geodesic
cap of angular radius ϕδ = 2 arcsin(δ/2) ∈ [δ, π/2). With d = 2k − 1 ≥ 3, using
Rπ
d−1 φ dφ ≤ π and Jordan’s inequality sin φ ≥ 2 φ on [0, π/2],
sin
0
π
Q

(k)
σd (Cδ )

=

R ϕδ

sind−1 φ dφ
R0π
d−1 φ dφ
0 sin

1
≥
π

 d−1 d
2
ϕδ
≥

π

d

1
π(2k − 1)

2
π

 2k−2 

θ
2(N − 1)

2k−1

.

θ 2k−1
Comparing factor-by-factor against ( 6N
)
, since N3N
−1 > 3 for all N ≥ 2,
(k)

σ2k−1 (Cδ )
1
≥
2k−1
(θ/(6N ))
π(2k − 1)

2
π

 2k−2 

3N
N −1

2k−1

3
>
π(2k − 1)

6
π

 2k−2

.

We verify 3(6/π)2k−2 > π(2k − 1) for all k ≥ 2 by a two-line induction using π < 355
113 : at k = 2,
2
2
3
3
3(6/π) = 108/π > 3π because 108 · 113 = 155,832,876 > 134,216,625 = 3 · 355 ; for the inductive
step k → k + 1, the left-hand side multiplies by (6/π)2 > 3 (since 36 · 1132 = 459,684 > 378,075 =
3 · 3552 ), while the right-hand side multiplies by 2k+1
2k−1 < 3 (since 3(2k − 1) = 6k − 3 > 2k + 1 for
P
2
k ≥ 2). Multiplying over k = 2, . . . , N and using N
k=2 (2k − 1) = N − 1 yields (16).
Theorem 2.5 (Uniform Partition-Function Lower Bound). Let ΛL be Z4L (L ∈ 2N), Z4L,Lt (L, Lt ∈
2N), or D4,L (L ∈ 2N N). For every N ≥ 2 and all βF > 0, γ ≥ max(1, βF2 ),
−1/|P|

ZΛL (βF , −γ)

√ 
AZ (Λ, N, γ) := 2 + rΛ (N 2 − 1) ln 6N LP γ .
(17)

≤ exp AZ (Λ, N, γ) ,


Proof. Let U (0) ∈ SU(N )E be the global periodic traceless ground state of Proposition 2.2, and set
√
θ := (LP γ)−1 ∈ (0, 31 ]. Restrict the partition-function integral (2) to the product ball Nθ (U (0) ) :=
(0)

{U ∈ SU(N )E : ∥Ue − Ue ∥op ≤ θ ∀e ∈ E}. Since ∥A−1 − B −1 ∥op = ∥A − B∥op for unitary A, B,
telescoping along the LP edges of any plaquette P yields ∥VP (U ) − VP (U (0) )∥op ≤ LP θ = γ −1/2 .
Using Tr VP (U (0) ) = 0 and | N1 Tr X| ≤ ∥X∥op , we obtain |u(VP (U ))| ≤ γ −1/2 for every P ∈ P and
every U ∈ Nθ (U (0) ). Because γ ≥ βF2 ,
βF
sβF ,−γ (VP (U )) = βF Re u(VP (U )) − γ|u(VP (U ))|2 ≥ − √ − 1 ≥ −2.
γ
Integrating over Nθ (U (0) ) and applying Proposition 2.4 independently to each of the |E| links gives
−2|P|

ZΛL (βF , −γ) ≥ e

1
√
6N LP γ

!(N 2 −1)|E|

.

Raising both sides to the power −1/|P| with rΛ = |E|/|P| yields (17).

3

Exact ZN Center-Fourier Connected-Contour Resummation

Identify the center of SU(N ) with ZN = {ω k : k = 0, . . . , N − 1} (ω = e2πi/N ). For each
q ∈ Z/N Z, define the q-th center-Fourier component of the single-plaquette Boltzmann weight
w(V ) = exp(βF Re u(V ) − γ|u(V )|2 ) by
wq (V ) :=

1 X −q
ζ w(ζV ).
N ζ∈Z
N

8

(18)


−1
Finite Fourier inversion yields N
q=0 wq (V ) = w(V ) and the exact equivariance law wq (ζV ) =
ζ q wq (V ) for all ζ ∈ ZN . Moreover, w0 (V ) > 0 is ZN -invariant and wq (V ) = w−q (V ) = wq (V −1 ).
Let Ck (ΛL ; Z/N Z) (k = 0, 1, 2) be the cellular chain groups of ΛL with boundary operators ∂2 :
P
C2 → C1 and ∂1 : C1 → C0 satisfying ∂1 ◦ ∂2 = 0. For any 2-chain q = P ∈P qP P ∈ C2 (ΛL ; Z/N Z),
write supp(q) := {P ∈ P : qP ̸≡ 0 (mod N )}. We view P as the vertex set of the plaquette
adjacency graph GP , in which two distinct plaquettes are adjacent if and only if they share at least
S
one edge e ∈ E. For a subset S ⊆ P, let E(S) := P ∈S E(P ) denote its set of edges and define its
external plaquette boundary

P

∂ext S :=

P ∈ P \ S : E(P ) ∩ E(S) ̸= ∅ .


Lemma 3.1 (Homological Connectivity of the γ-Incident Component). Let γ ∈ C1 (ΛL ; Z/N Z) be
either:
(a) a simple closed oriented loop on ΛL (every edge in E(γ) has coefficient +1 along the cyclic
orientation), or
(b) a pair of disjoint opposing temporal Polyakov loops γ = P⃗0 − P⃗x (⃗x ̸= ⃗0) on Z4L,Lt .
For every q ∈ C2 (ΛL ; Z/N Z) satisfying ∂2 q ≡ −γ (mod N ), there exists a unique connected
component S1 of supp(q) in GP intersecting E(γ). Moreover, E(γ) ⊆ E(S1 ), the restriction
q1 := q|S1 satisfies ∂2 q1 ≡ −γ (mod N ), and the complementary 2-chain qrem := q − q1 is supported
in P \ (S1 ∪ ∂ext S1 ) and satisfies ∂2 qrem ≡ 0 (mod N ).
Proof. Decompose supp(q) = S1 ⊔· · ·⊔Sr into connected components in GP , and write q = rj=1 q (j)
with supp(q (j) ) = Sj . Because distinct components share no edges, the edge sets E(S1 ), . . . , E(Sr )
are pairwise disjoint; consequently, the supports supp(∂2 q (j) ) ⊆ E(Sj ) are pairwise disjoint. Since
Pr
(j) = ∂ q ≡ −γ (mod N ), no component can have (∂ q (j) )(e) ̸≡ 0 on an edge e ∈
/ E(γ).
2
2
j=1 ∂2 q
(j)
Thus, setting Aj := E(γ) ∩ E(Sj ), we obtain ∂2 q ≡ −γ|Aj (mod N ) for every j. Applying ∂1
and using ∂1 ◦ ∂2 = 0 yields
P

∂1 (γ|Aj ) ≡ 0

(mod N )

(19)

∀ j ∈ {1, . . . , r}.

In case (a), γ is a single connected 2-regular cycle with coefficient +1 on every edge. If ∅ =
̸ Aj ⊊ E(γ),
connectedness of γ supplies a vertex v incident to one edge in Aj and one edge in E(γ) \ Aj , whence
(∂1 (γ|Aj ))(v) ≡ ±1 ̸≡ 0 (mod N ), contradicting (19). Therefore exactly one component S1 has
A1 = E(γ), while all other components have Aj = ∅.
In case (b), applying the same vertex argument separately to the two disjoint simple loops P⃗0
and −P⃗x shows that each Aj must be one of ∅, E(P⃗0 ), E(P⃗x ), or E(P⃗0 )∪E(P⃗x ). Could Aj = E(P⃗0 )?
That would imply ∂2 q (j) ≡ −P⃗0 (mod N ). However, summing edge coefficients across the fixed
time-slice hyperplane t = 0 → 1 defines a homomorphism τ : C1 (Z4L,Lt ; Z/N Z) → Z/N Z that
vanishes identically on every elementary plaquette boundary (τ ◦∂2 = 0) yet satisfies τ (P⃗0 ) ≡ +1 ̸≡ 0
(mod N ). Thus Aj = E(P⃗0 ) (and likewise Aj = E(P⃗x )) is impossible, forcing a unique component
S1 with A1 = E(γ). Finally, by definition of connected components in GP , no plaquette of ∂ext S1
belongs to supp(q), so supp(qrem ) ⊆ P \ (S1 ∪ ∂ext S1 ) and ∂2 qrem = ∂2 q − ∂2 q1 ≡ 0 (mod N ).
Let C(γ) denote the set of all pairs (S1 , q1 ) where S1 ⊆ P is connected in GP , E(γ) ⊆ E(S1 ),
and q1 : S1 → {1, . . . , N − 1} satisfies ∂2 q1 ≡ −γ (mod N ).
Theorem 3.2 (Exact Center-Fourier Connected-Contour Resummation Identity). Let γ be as in
Lemma 3.1(a) with Fγ (U ) := N1 Tr Wγ (U ), or as in Lemma 3.1(b) with
Fγ (U ) :=


1
Tr P⃗0 (U )
N


1
Tr P⃗x (U ) .
N


Then for all βF , γ ∈ R and every finite torus ΛL ,
*

⟨Fγ ⟩ΛL =

X
(S1 ,q1 )∈C(γ)



Fγ (U ) 

Y wq1,P (VP )

P ∈S1

9

w(VP )



+

Y

P ∈∂ext

w0 (VP ) 
w(VP )
S
1

.
ΛL

(20)


Proof. For any center 1-cochain z = (ze )e∈E ∈ ZE
N , the map Ue 7→ ze Ue preserves Haar measure
Q
ϵ(P,e)
dU , sends VP 7→ zP VP (where zP = e∈∂P ze
), and transforms Fγ (zU ) = zγ Fγ (U ) (where
Q
γ(e)
zγ = e∈E ze ). Averaging the numerator of (2) over z ∈ ZE
N and expanding w(zP VP ) =
PN −1 qP
qP =0 zP wqP (VP ) gives


ZΛL ⟨Fγ ⟩ΛL =

Z
SU(N )E

Fγ (U )

 1
 |E|

X

N

q∈C2 (ΛL ;Z/N Z)


X

zγ

z∈ZE
N

zPqP 

Y

 Y

P ∈P

wqP (VP ) dU.

P ∈P

The inner z-average equals 1 if ∂2 q ≡ −γ (mod N ) and 0 otherwise. By Lemma 3.1, every surviving
q decomposes uniquely as (S1 , q1 ) ∈ C(γ) together with qP = 0 for P ∈ ∂ext S1 and a free 2-cycle
qrem supported in Prem (S1 ) := P \ (S1 ∪ ∂ext S1 ) satisfying ∂2 qrem ≡ 0 (mod N ). Resumming over
all such qrem via the inverse orthogonality identity
X

wqP (VP ) =

Y

qrem :Prem (S1 )→Z/N Z P ∈Prem (S1 )
∂2 qrem ≡0

Y
1 X
w(zP VP )
N |E|
E P ∈P
(S )
z∈ZN

rem

1

gives, for each fixed (S1 , q1 ) ∈ C(γ), the contribution
1 X
N |E|
E

z∈ZN


Z
SU(N )E

Fγ (U ) 



wq1,P (VP ) 

Y

P ∈S1



w0 (VP ) 

Y

P ∈∂ext S1


Y

w(zP VP ) dU.

P ∈Prem (S1 )

In the z-th integral, apply the Haar-preserving substitution Ue 7→ ze−1 Ue . Then w(zP VP ) 7→ w(VP ),
w0 (VP ) 7→ w0 (zP−1 VP ) = w0 (VP ), and


Fγ (U )

Y
P ∈S1

wq1,P (VP ) 7−→ zγ−1


Y

−q
zP 1,P  Fγ (U )

P ∈S1

Y
P ∈S1

wq1,P (VP ) = Fγ (U )

Y

wq1,P (VP ),

P ∈S1

q

because ∂2 q1 ≡ −γ (mod N ) implies zγ P ∈S1 zP1,P = 1. Every term in the average over z ∈ ZE
N
Q
is therefore identical. Multiplying and dividing by P ∈S1 ∪∂ext S1 w(VP ) > 0 and dividing by ZΛL
yields (20).
Q

4

Site-Reflection Positivity and Adaptive-Exponent Chessboard
Estimation

4.1

Site-Reflection Positivity and Exact Orbit Grids on Z4L and D4,L

Proposition 4.1 (Unconditional Site-Reflection Positivity and Reflection-Symmetric Orbits).
For every real βF , γ ∈ R, the Gibbs measure (2) on Z4L (L ∈ 4N), Z4L,Lt (L, Lt ∈ 4N), and
D4,L = D4 /(2LZ4 ) (L ∈ 2N) satisfies exact site-reflection positivity with respect to every coordinate
hyperplane Hµ,c := {x : xµ ≡ c or c + Mµ /2 (mod Mµ )} (µ ∈ {0, 1, 2, 3}, c ∈ Z, where Mµ = L on
Z4L , Mµ ∈ {L, Lt } on Z4L,Lt , and Mµ = 2L on D4,L ). Moreover, the plaquette set P partitions into
K(Λ) equal-sized reflection-symmetric 4D orthogonal grids O1 , . . . , OK on which every generating
site reflection acts without fixing any orbit plaquette:
1. On Z4L (resp. Z4L,Lt ) with L, Lt ∈ 4N: K = 24 orbits (one for each of the 6 coordinate
planes µ < ν and each of the 4 transverse coordinate parity classes (pρ1 , pρ2 ) ∈ {0, 1}2 for
{ρ1 , ρ2 } = {0, 1, 2, 3} \ {µ, ν}), each an exact 4D orthogonal reflection-symmetric grid of
even dimensions L × L × (L/2) × (L/2) (resp. Mµ × Mν × (Mρ1 /2) × (Mρ2 /2)) and size
|Oα | = |P|/24.

10


2. On D4,L with L ∈ 2N: K = 32 orbits (indexed by (ρ, p0 , σ) where ρ ∈ {0, 1, 2, 3} is the constant
P
coordinate, p0 ∈ {0, 1} its parity, and σ ∈ {0, 1}3 with i σi ≡ p0 (mod 2) is the parity triple
of the omitted tetrahedral vertex), each an exact 4D orthogonal reflection-symmetric grid of
even dimensions (2L) × (2L) × (2L) × L and size |Oα | = 8L4 = |P|/32.
Proof. For any coordinate µ ∈ {0, 1, 2, 3} and integer c, the site reflection ϑµ,c (x)µ := (2c −
xµ ) mod Mµ (fixing the other three coordinates) preserves coordinate parities because (2c−xµ ) ≡ xµ
(mod 2), and therefore maps D4,L onto itself. Since every edge of Z4L and every root r ∈ Φ(D4 )
satisfies |rµ | ∈ {0, 1}, no edge and no plaquette crosses either fixed hyperplane xµ ≡ c or xµ ≡
c + Mµ /2 (mod Mµ ). Partition P = P + ⊔ P − ⊔ P 0 , where P 0 consists of plaquettes lying entirely
inside Hµ,c , P + consists of plaquettes in the closed half-torus Λ+
in Hµ,c , and P − =
L not contained
P
P
ϑµ,c (P + ). Writing S + (U + ) := P ∈P + sβF ,−γ (VP ) and S 0 (U 0 ) := P ∈P 0 sβF ,−γ (VP ), we have
SβF ,−γ (U ) = S + (U + ) + S + (ϑµ,c U + ) + S 0 (U 0 ) (using sβF ,−γ (V −1 ) = sβF ,−γ (V )). Conditioning on
Q
the link variables U 0 = (Ue )e∈E(Hµ,c ) lying inside Hµ,c , noting that exp(S 0 (U 0 )) = P ∈P 0 w(VP ) > 0
depends only on U 0 , yields
⟨F · Θµ,c (F )⟩ΛL =

1
ZΛL

Z

0

SU(N )E(Hµ,c )

0

eS (U )

2

Z

+

+

F (U + ) eS (U ) dU + dU 0 ≥ 0
E(Λ+ )\E(Hµ,c )

SU(N )

L

for every observable F supported on Λ+
L (where Θµ,c (F )(U ) := F (ϑµ,c U )). This holds unconditionally for all βF , γ ∈ R.
(1) Exact K = 24 site-reflection orbit grids on Z4L and Z4L,Lt . Fix a plaquette plane (µ, ν)
(0 ≤ µ < ν ≤ 3) and let {ρ1 , ρ2 } = {0, 1, 2, 3}\{µ, ν} be the two transverse coordinates. Every (µ, ν)plaquette has the form [aµ , aµ + 1] × [aν , aν + 1] in the (µ, ν)-plane and sits at fixed integer transverse
coordinates (xρ1 , xρ2 ). Because site reflections preserve parity, the transverse parity pair (pρ1 , pρ2 ) :=
(xρ1 mod 2, xρ2 mod 2) ∈ {0, 1}2 is strictly invariant under all coordinate site reflections, splitting
each plane into 4 orbits and the full plaquette set into K = 6 · 4 = 24 disjoint orbits. Parameterize
the orbit Oµ,ν;pρ1 ,pρ2 by (aµ , aν , nρ1 , nρ2 ) ∈ (Z/Mµ Z) × (Z/Mν Z) × (Z/(Mρ1 /2)Z) × (Z/(Mρ2 /2)Z),
where xρi = pρi + 2nρi :
• For each in-plane direction α ∈ {µ, ν}, the site reflection ϑα,c (c ∈ Z/Mα Z) swaps the adjacent
intervals [c−1, c] ↔ [c, c+1] via aα 7→ (2c−1−aα ) mod Mα without fixing any orbit plaquette,
generating the full dihedral reflection group on the even ring Z/Mα Z.
• For each transverse direction ρ ∈ {ρ1 , ρ2 }, choose the reflecting hyperplane xρ = c with
opposite parity c = pρ + 2j + 1 (j ∈ Z/(Mρ /2)Z). Because Mρ ∈ 4N, Mρ /2 is even, so the
antipodal hyperplane xρ = c + Mρ /2 satisfies (pρ + 2j + 1 + Mρ /2) ≡ pρ + 1 (mod 2) and
also has opposite parity to pρ (verified in Lean 4.36.0). Thus no plaquette of the orbit lies
inside Hρ,c , and ϑρ,c acts on the Mρ /2 orbit layers as the exact fixed-point-free reflection
nρ 7→ (2j + 1 − nρ ) mod (Mρ /2) on an even ring of length Mρ /2.
Hence each of the 24 orbits is an exact 4D orthogonal reflection-symmetric grid of even dimensions
and size |Oα | = Mµ Mν (Mρ1 /2)(Mρ2 /2) = |P|/24.
(2) Exact K = 32 omitted-vertex orbit grids on D4,L . Inspect any elementary triangle T =
{x, x + r1 , x + r2 } of D4,L (r1 , r2 ∈ Φ(D4 ), r1 · r2 = 1). Because r1 and r2 share one nonzero
coordinate index and have two distinct remaining nonzero indices, there is a unique constant
coordinate ρ ∈ {0, 1, 2, 3} on which all three vertices agree: xρ = aρ = p0 + 2nρ with parity
p0 := aρ mod 2 ∈ {0, 1} and layer index nρ ∈ Z/LZ. In each of the three remaining coordinates
i ∈ {0, 1, 2, 3}\{ρ}, the three vertices span a unique adjacent unit interval [ai , ai +1] (ai ∈ Z/(2L)Z),
Q
so T lies inside the unique unit 3-cube Q(a; nρ ) := i̸=ρ [ai , ai + 1] × {p0 + 2nρ }.
P
Inside Q(a; nρ ), the D4 parity condition 3k=0 vk ≡ 0 (mod 2) selects exactly 23 /2 = 4 corners
forming a regular tetrahedron, and the triangle T is uniquely specified by its omitted fourth vertex
vopp (T ) ∈ Q(a; nρ ) ∩ D4,L . Define the omitted-vertex parity triple
σ(T ) := vopp (T )i mod 2 i̸=ρ ∈ {0, 1}3 ,


which satisfies

X
i̸=ρ

11

σ(T )i ≡ p0

(mod 2).


There are exactly 4 choices of ρ, 2 choices of p0 , and 23 /2 = 4 valid parity triples σ for each p0 ,
giving 4 · 2 · 4 = 32 orbit labels (ρ, p0 , σ). Now verify the two bijective reflection properties:
• Exact bijection onto (Z/2LZ)3 × (Z/LZ) per label. Inside any fixed unit 3-cube Q(a; nρ ), the
two endpoints ai and ai + 1 have opposite parities in each coordinate i ̸= ρ. Therefore, for
P
ci ≡ p0 (mod 2), there exists a unique corner
every valid parity triple σ = (ci )i̸=ρ with
3
offset (ϵi )i̸=ρ ∈ {0, 1} satisfying (ai + ϵi ) ≡ ci (mod 2) (namely ϵi = (ci − ai ) mod 2; also
exhaustively verified across all 64 parity configurations in Lean 4.36.0). This unique corner
vopp ∈ Q(a; nρ ) ∩ D4,L uniquely determines a triangle Tρ,p0 ,σ (a; nρ ) in Q(a; nρ ), establishing
∼
a bijection (Z/2LZ)3 × (Z/LZ) −
→ Oρ,p0 ,σ of size (2L)3 L = 8L4 .
• Strict label invariance and orthogonal grid reflections. Because (2c − v) ≡ v (mod 2) for all
c, v ∈ Z, every coordinate site reflection ϑµ,c maps the omitted vertex vopp (T ) to vopp (ϑµ,c (T ))
while preserving (ρ, p0 , σ) identically (zero mixing between the 4 tetrahedral face orbits!).
Moreover, for each i ̸= ρ, ϑi,c maps the unit interval [ai , ai + 1] to [2c − 1 − ai , 2c − ai ], acting
as the exact fixed-point-free reflection ai 7→ (2c − 1 − ai ) mod 2L on the even ring Z/(2L)Z;
and for µ = ρ with opposite-parity hyperplane c = p0 + 2j + 1, since L is even the antipodal
hyperplane c + L also has parity p0 + 1 (mod 2), so no triangle of Oρ,p0 ,σ lies in Hρ,c and ϑρ,c
acts as the exact fixed-point-free reflection nρ 7→ (2j + 1 − nρ ) mod L on the even ring Z/LZ.
Thus all K = 32 orbits are exact 4D orthogonal reflection-symmetric grids of even dimensions
(2L)3 × L = 8L4 , partitioning all 32 · 8L4 = 256L4 = |P(D4,L )| triangles.

4.2

Pointwise Good/Bad Plaquette Bounds and Adaptive-Exponent Chessboard

Define the real, non-negative, inversion-invariant single-plaquette envelope observables
ψ1 (V ) :=

|wq (V )|
,
1≤q≤N −1 w(V )
max

ψ0 (V ) :=

w0 (V )
.
w(V )

(21)

Since wq (V −1 ) = wq (V ) and w(V −1 ) = w(V ), both ψ1 and ψ0 satisfy ψj (V −1 ) = ψj (V ) and are
therefore invariant under orientation reversal induced by site reflections.
Lemma 4.2 (Pointwise Plaquette Bounds and Bad-Plaquette Suppression). Let βF > 0, γ > 0,
ε ∈ (0, 1), and p ∈ N (p ≥ 1).
β2 

1. Parabolic ceiling. For every V ∈ SU(N ), w(V ) ≤ exp 4γF .
2. Good region G := {V ∈ SU(N ) : βF |u(V )| ≤ ε}. For every V ∈ G,
ψ1 (V ) ≤ εe2ε ,

ψ0 (V ) ≤ e2ε .

3. Bad region B := SU(N ) \ G = {V : |u(V )| > ε/βF }. Whenever the two sufficient conditions
2(2p − 1) 2
βF ,
ε

2p ln 1/(εe2ε ) 2
γ ≥
βF
ε2

(22)

γ ≥

hold simultaneously, every V ∈ B satisfies ψj (V )p w(V )
Consequently, uniformly over all V ∈ SU(N ),
sup

V ∈SU(N )

ψ1 (V )p w(V )

1/p

β2
F

≤ e 4pγ εe2ε ,

sup

V ∈SU(N )

12

1/p

(23)
≤ εe2ε < e2ε for both j ∈ {0, 1}.

ψ0 (V )p w(V )

1/p

β2
F

≤ e 4pγ e2ε .

(24)


Proof. (1) Write u(V ) = r + is (r, s ∈ R). Completing the square gives
4γ βF r − γ(r2 + s2 ) = βF2 − (βF − 2γr)2 − (2γs)2 ≤ βF2 ,


so w(V ) ≤ exp(βF2 /(4γ)).
(2) On G, we have |βF Re(ζu)| ≤ βF |u| ≤ ε for every ζ ∈ ZN . For q ∈ {1, . . . , N − 1},
P
−q = 0 and the elementary inequality |ex − 1| ≤ |x|e|x| (x ∈ R) give
ζ∈ZN ζ
|wq (V )| = e−γ|u|

2


1 X −q βF Re(ζu)
2
ζ
e
− 1 ≤ e−γ|u| εeε .
N ζ∈Z
N

2

2

2

Meanwhile w(V ) = e−γ|u| eβF Re u ≥ e−γ|u| e−ε , so ψ1 (V ) ≤ εe2ε . Similarly, w0 (V ) ≤ e−γ|u| eε gives
ψ0 (V ) ≤ e2ε .
2
(3) On B, set t := |u(V )| > ε/βF . For every q ∈ {0, . . . , N − 1}, |wq (V )| ≤ w0 (V ) ≤ eβF t−γt
2
while w(V ) ≥ e−βF t−γt , hence
w0 (V )p
≤
ψj (V ) w(V ) ≤
w(V )p−1

2

eβF t−γt

p


2
=
exp
(2p
−
1)β
t
−
γt

F
2 p−1

p

e−βF t−γt

(j ∈ {0, 1}).

Notice that the quadratic anti-adjoint exponent −γt2 survives with coefficient −1 independent of p.
Under Condition (22), γ2 t ≥ γ2 βεF ≥ (2p − 1)βF , and therefore
γt2 − (2p − 1)βF t = t 21 γt + 21 γt − (2p − 1)βF


≥

γε2
γ 2
t ≥
.
2
2βF2

(Equivalently, with E = ε and T = βF t ≥ E, γE 2 ≤ 2γT 2 − 2(2p − 1)βF2 T , verified in Lean 4.36.0.)
Raising to the power 1/p and applying Condition (23) yields
ψj (V ) w(V )
p

1/p

γε2
≤ exp −
2pβF2

β2
F

!

≤ εe2ε ≤ e 4pγ εe2ε .

Combining this with parts (1) and (2) on G proves (24).
We now present the core technical device of this paper: the adaptive-exponent chessboard
estimate.
Theorem 4.3 (Adaptive-Exponent Chessboard Estimate). Let ΛL be Z4L (L ∈ 4N), Z4L,Lt (L, Lt ∈
4N), or D4,L (L ∈ 2N N), with parameters (K, ∆, rΛ , LP ) from Table 1 (K(Z4 ) = 24, K(D4 ) = 32).
1
Let N ≥ 2, βF > 0, γ ≥ max(1, βF2 ), and ε ∈ (0, 16∆
]. Define the adaptive exponent parameters
m := ∆ AZ (Λ, N, γ) ,


p := 2mK,

(25)

√
where AZ (Λ, N, γ) = 2 + rΛ (N 2 − 1) ln(6N LP γ). Whenever γ satisfies (22)–(23) for this (p, ε),
every connected plaquette set S1 ⊆ P obeys
*



ψ1 (VP ) 

Y

P ∈S1

+

ψ0 (VP )

Y

P ∈∂ext S1

≤ ρ1 ρ∆
0

|S1 |

,

(26)

ΛL

where
AZ
KβF2
ρ1 := exp
+
2m
4pγ

!

εe2ε ≤ e3/80 ε,

AZ
KβF2
ρ0 := exp
+
2m
4pγ

13

!

e2ε ,

3/4
ρ∆
.
0 ≤ e

(27)


Proof. Because S1 and ∂ext S1 are disjoint, define for each P ∈ P the non-negative inversion-invariant
observable



ψ1 (VP ), P ∈ S1 ,
FP (VP ) := ψ0 (VP ), P ∈ ∂ext S1 ,


1,
P ∈
/ S1 ∪ ∂ext S1 .
Partition P = K
α=1 Oα into the K equal-sized reflection-symmetric orbits of Proposition 4.1
(|Oα | = |P|/K). Applying generalized Hölder’s inequality across the K orbits, followed by Jensen’s
inequality ⟨X⟩ ≤ ⟨X 2m ⟩1/(2m) for X ≥ 0 (which raises the exponent to p = 2mK), yields
F

*

K
Y

+

FP (VP )

Y

≤

P ∈P

FP (VP )

Y

K

≤

P ∈Oα

α=1

ΛL

+1/K

*

K
Y

FP (VP )

Y

p

P ∈Oα

α=1

ΛL

+1/p

*

(28)

.
ΛL

Q
Within each single orbit Oα , Proposition 4.1 identifies Oα ∼
= 3d=0 (Z/(2Md )Z) as a 4D orthogonal
grid of even dimensions 2Md (2Md ∈ {L, L/2, Lt , Lt /2} on Z4L /Z4L,Lt ; 2Md ∈ {2L, L} on D4,L ).
−
Every generating site reflection ϑµ,c partitions ΛL into two closed half-tori Λ+
L and ΛL meeting
along Hµ,c such that no plaquette of Oα lies inside Hµ,c ; crucially, even when an orbit plaquette
p
P ⊂ Λ+
L shares boundary links lying inside Hµ,c , the observable FP (VP ) is still supported on
+
the closed half-torus ΛL and is real, non-negative, and inversion-invariant (ψj (V −1 ) = ψj (V )), so
Θµ,c (FP (VP )p ) = FP (Vϑ−1
)p = FP (Vϑµ,c (P ) )p . Hence the site-reflection inner product (G1 , G2 ) 7→
µ,c (P )

⟨G1 Θµ,c (G2 )⟩ΛL is positive semi-definite on all observables supported on Λ+
L , yielding the Cauchy–
Schwarz reflection-doubling inequality ⟨G+ Θµ,c (G− )⟩ ≤ ⟨G+ Θµ,c (G+ )⟩1/2 ⟨G− Θµ,c (G− )⟩1/2 for
every splitting across a pair of antipodal reflecting hyperplanes separating the even ring Z/(2Md )Z
into two Md -element halves. By the standard Fröhlich–Israel–Lieb–Simon finite-ring chessboard
iteration [7, 3] applied sequentially along each of the four even-length grid axes d = 0, 1, 2, 3 (using
the maximizer-dissemination step over all Md reflection splits of Z/(2Md )Z),
*

+

FP (VP )

Y

p

P ∈Oα

+1/|Oα |

*

≤
ΛL

FP (VQ )

Y

Y

P ∈Oα

Q∈Oα

p

(29)

.
ΛL

For P ∈
/ S1 ∪ ∂ext S1 , FP ≡ 1 contributes a factor of 1. For P ∈ S1 (j = 1) or P ∈ ∂ext S1 (j = 0),
the disseminated expectation is
*

Dα,j (p) :=

+
Y

ψj (VQ )

Q∈Oα

p
ΛL

1
=
ZΛ L

Y

SU(N )E






Z


ψj (VQ ) w(VQ ) 
p

Q∈Oα

Y

w(VQ ) dU.

Q∈P\Oα
2

βF /(4γ)
Bounding each of the K−1
), bounding
K |P| factors outside Oα by Lemma 4.2(1) (w(VRQ ) ≤ e
each of the |P|/K factors inside Oα by Lemma 4.2(3) ((24)), and using SU(N )E 1 dU = 1 gives

Dα,j (p) ≤

ZΛ−1
exp
L

β2
K −1
|P| F
K
4γ

!

βF2
exp
4pγ

!p|P|/K

!
j 2ε

ε e

.

1
Now raise Dα,j (p) to the exponent p|O1 α | = 2m|P|
(since p = 2mK and |Oα | = |P|/K!). Applying
−1/|P|

Theorem 2.5 (ZΛL

≤ eAZ ) gives

Dα,j (p)


1
2m|P|

≤

1
−1/|P|  2m
ZΛL
· exp

AZ
KβF2
≤ exp
+
2m
4pγ

14

(K − 1)βF2
β2
+ F
4(2mK)γ
4pγ

!

εj e2ε = ρj .

!

· εj e2ε


Substituting into (28)–(29) yields
*


Y



ψ1 (VP ) 

P ∈S1

+
Y

ψ0 (VP )

P ∈∂ext S1

|S | |∂

S |

≤ ρ1 1 ρ0 ext 1 .
ΛL

Since ρ0 > 1 and every plaquette in S1 has at most ∆ neighbors in GP , we have |∂ext S1 | ≤ ∆|S1 |
|S | |∂ S |
|S1 | , proving (26).
and hence ρ1 1 ρ0 ext 1 ≤ (ρ1 ρ∆
0 )
Finally, verify the numerical ceilings in (27): by (25), m ≥ ∆AZ , AZ ≥ 2, and p = 2mK ≥ 4∆K.
Since γ ≥ βF2 ,
AZ
KβF2
1
1
9
5
+
≤
+
=
<
.
2m
4pγ
2∆ 16∆
16∆
8∆
1
With ∆ ≥ 20 and ε ≤ 16∆
, we obtain

5
5
1
ρ1
= e3/80 ,
≤ exp
+ 2ε ≤ exp
+
ε
8∆
160 160


5
5 1
∆
ρ0 ≤ exp
= e3/4 .
+ 2∆ε ≤ exp
+
8
8 8


5


Minimal Areas over Z/N Z, Contour Enumeration, and Proofs
of Theorems 1.1 and 1.3

Lemma 5.1 (Exact Z/N Z Minimal-Area Lower Bounds). Let (S1 , q1 ) ∈ C(γ) (so ∂2 q1 ≡ −γ
(mod N ) in C1 (ΛL ; Z/N Z)).
4

Z , 1 ≤ R, T ≤ L/2): |S | ≥ RT .
1. Hypercubic Wilson loop (Z4L , γ = γR,T
1
D4
2. D4 diagonal Wilson loop (D4,L , γ = γR,T
, 1 ≤ R, T ≤ L/2): |S1 | ≥ 4RT .

3. Polyakov-loop pair (Z4L,Lt , γ = P⃗0 − P⃗x , 1 ≤ ∥⃗x∥∞ ≤ L/2): |S1 | ≥ Lt ∥⃗x∥∞ .
Proof. (1) Project Z4L onto the 2-torus T2L := (Z/LZ)2 via π01 (x0 , x1 , x2 , x3 ) = (x0 , x1 ). Every
(0, 1)-plaquette projects bijectively onto a square of T2L , while all other plaquettes degenerate to
edges or vertices and vanish in C2 (T2L ; Z/N Z). The pushforward chain map (π01 )∗ satisfies
∂2 (π01 )∗ q1 + 1RR,T


4

Z
≡ −(π01 )∗ γR,T
+ ∂2 1RR,T = 0

(mod N ),

where RR,T = [0, R] × [0, T ] ⊂ T2L . Because T2L is a connected orientable closed 2-manifold,
its 2-cycles Z2 (T2L ; Z/N Z) consist exclusively of constant multiples k1T2 (k ∈ Z/N Z). Thus
L
(π01 )∗ q1 ≡ (k − 1)1RR,T + k1T2 \RR,T (mod N ). If k ≡ 0, | supp((π01 )∗ q1 )| = RT ; if k ̸≡ 0,
L
| supp((π01 )∗ q1 )| ≥ L2 − RT . Since 2R ≤ L and 2T ≤ L imply 4RT ≤ L2 , we have L2 − RT ≥ RT ,
whence |S1 | ≥ | supp((π01 )∗ q1 )| ≥ RT .
(2) On D4,L = D4 /(2LZ4 ), project onto the continuous 2-torus T22L := (R/2LZ)2 via the
coordinate map π01 (x0 , x1 , x2 , x3 ) = (x0 , x1 ) mod 2L. Subdivide every unit square [a, a+1]×[b, b+1]
of T22L into 4 congruent quarter-square triangles of area 14 by inserting its center (a + 12 , b + 12 ) and
both diagonals; denote this triangulation of T22L (having 16L2 quarter-squares) by Q2L .
We check that every elementary triangle T = (x, x + r1 , x + r2 ) of D4,L projects into a single
unit square of T22L : indeed, r1 and r2 cannot have opposite signs +1 and −1 in the same coordinate
µ ∈ {0, 1} while maintaining r1 · r2 = 1, because each root has only one other nonzero coordinate,
limiting r1 · r2 ≤ −1 + 1 = 0. Therefore max{0, r1,µ , r2,µ } − min{0, r1,µ , r2,µ } ≤ 1 for both µ ∈ {0, 1}
(also verified exhaustively across all 96 origin triangles in Lean 4.36.0). Consequently, the image
π01 (T ) is either degenerate (area 0) or one of the 4 half-square right triangles of a single unit square
(area 21 ), which is the exact union of two adjacent quarter-squares of Q2L .
15


Hence π01 induces a strict cellular chain map (π01 )∗ : C• (D4,L ; Z/N Z) → C• (Q2L ; Z/N Z)
sending each triangle of D4,L to a signed sum of at most 2 quarter-squares of Q2L , and sending
D4
the diagonal rectangle γR,T
(whose edges are unit-square diagonals (±1, ±1)) to ∂2 1RD4 , where
R,T

D4
2
4
RD
R,T := {su+ + tu− : 0 ≤ s ≤ R, 0 ≤ t ≤ T } ⊂ T2L . Notice that RR,T embeds injectively into
T22L : if (s1 − s2 ) + (t1 − t2 ) ∈ 2LZ and (s1 − s2 ) − (t1 − t2 ) ∈ 2LZ, adding and subtracting yields
s1 − s2 ∈ LZ and t1 − t2 ∈ LZ, impossible for |s1 − s2 | < R ≤ L/2 and |t1 − t2 | < T ≤ L/2. Its
4
Euclidean area is 2RT , so RD
R,T is an exact subcomplex of Q2L comprising 2RT /(1/4) = 8RT
quarter-squares. By the same constant-2-cycle argument on the triangulated 2-torus Q2L ,

2|S1 | ≥

supp (π01 )∗ q1


≥ min 8RT, 16L2 − 8RT


= 8RT,

since 2R ≤ L, 2T ≤ L =⇒ 8RT ≤ 2L2 < 14L2 ≤ 16L2 − 8RT . Dividing by 2 yields |S1 | ≥ 4RT .
(3) Pick a spatial coordinate i ∈ {0, 1, 2} achieving R := min(|xi |, L − |xi |) = ∥⃗x∥∞ ∈ [1, L/2],
and project Z4L,Lt onto the 2-torus T2L,Lt := (Z/LZ) × (Z/Lt Z) via πi,3 (x0 , x1 , x2 , t) = (xi , t). The
two loops P⃗0 and −P⃗x map to the two disjoint meridian circles {0} × ZLt and {xi } × ZLt , which
partition T2L,Lt into two cylinders of areas RLt and (L − R)Lt . The constant-2-cycle argument on
T2L,Lt gives |S1 | ≥ min(RLt , (L − R)Lt ) = RLt = Lt ∥⃗x∥∞ .
Lemma 5.2 (DFS Rooted Connected-Subgraph Bound). In any graph G of maximum degree at
most ∆, the number of connected induced vertex subsets S ⊆ V (G) of size |S| = n ≥ 1 containing a
specified root vertex v0 is at most (4∆)n−1 .
Proof. Pick a spanning tree T of S rooted at v0 . A depth-first search (DFS) traversal of T starting
and ending at v0 executes 2(n − 1) steps: n − 1 forward steps to newly discovered vertices and n − 1
deterministic
backward steps to parents. The binary pattern of forward vs. backward steps has at
2n−2
most n−1 ≤ 4n−1 possibilities, and each of the n − 1 forward steps chooses among at most ∆
neighbors of the current vertex. Since the DFS walk uniquely determines S, the count is at most
(4∆)n−1 .
Lemma 5.3 (Logarithmic Bootstrap). For every real A ≥ e2 and every x ≥ 2A ln A, we have
x ≥ A ln x.
f (x) := x − A ln x has derivative f ′ (x) = 1 − A/x > 0,
Proof. For x ≥ 2A ln A > A, the function

A
2
′
so f (x) ≥ f (2A ln A) = A ln 2 ln
A . On [e , ∞), g(A) := A − 2 ln A satisfies g (A) = 1 − 2/A > 0
2
2
and g(e ) = e − 4 > 0, whence A > 2 ln A and f (x) > 0.
Proof of Theorems 1.1 and 1.3. Let Λ ∈ {Z4 , D4 }, N ≥ 2, βF > 0, σpl ≥ ln 2, and set β̃F :=
−1
max(βF , 1) and ε := ε(Λ, N, σpl ) = 9∆(N − 1)eσpl
. Since N ≥ 2 and eσpl ≥ 2, we have
1
1
ε ≤ 18∆ < 16∆ .
Step 1: Verification that (7) implies (22)–(23) and γ ≥ max(1, βF2 ). Assume γ satisfies (7).
Since DΛ (N, σpl ) > 108 and BΛ (N, σpl ) > 1010 > e2 (as ∆ ≥ 20, K ≥ 6, ε−1 ≥ 360), we trivially
have γ ≥ β̃F2 = max(1, βF2 ). Set x := 36N 2 L2P γ. Because N ≥ 2, LP ≥ 3, and γ ≥ 1, we have
x ≥ 36 · 4 · 9 = 1296 > e7 (e7 ≈ 1096.63), so ln x > 7. Consequently,
AZ (Λ, N, γ) = 2 +

rΛ 2
(N − 1) ln x,
2

and therefore m = ⌈∆AZ ⌉ and p = 2Km obey
m ≤ (2∆ + 1) +

∆rΛ 2
(N − 1) ln x ≤
2


2∆ + 1 ∆rΛ 2
+
(N − 1) ln x = κm (Λ, N ) ln x,
7
2


so p ≤ 2Kκm (Λ, N ) ln x. Now set A := BΛ (N, σpl ) β̃F2 ≥ BΛ > e2 . Multiplying (7) by 36N 2 L2P and
using (6) gives x ≥ 2A ln A. By Lemma 5.3, x ≥ A ln x, i.e.,
γ =

x
BΛ β̃F2
ln(1/ε) 2
2p ln(1/ε) 2
≥
ln x = 4Kκm (Λ, N )
β̃F ln x ≥
βF .
2
2
2
2
2
ε
ε2
36N LP
36N LP
16


1
Since ln(1/(εe2ε )) = ln(1/ε) − 2ε < ln(1/ε), Condition (23) holds. Moreover, because ε ≤ 360
, we
2 ln(1/ε)
2(2p−1)
4
have
> ε > pε , so Condition (22) follows automatically from (23).
ε2
Λ (Theorem 1.1) or
Step 2: Contour resummation and geometric-series bound. Let γ be either γR,T
4
P⃗0 −P⃗x on ZL,Lt (Theorem 1.3), with minimal area Amin = Aunit (Λ)RT (resp. Amin = Lt ∥⃗x∥∞ ) from
Lemma 5.1. Taking absolute values in Theorem 3.2, using |Fγ (U )| ≤ 1, and applying Theorem 4.3
to every (S1 , q1 ) ∈ C(γ) yields

X

|⟨Fγ ⟩ΛL | ≤

ρ1 ρ∆
0

|S1 |

.

(S1 ,q1 )∈C(γ)

Fix a single edge e0 ∈ E(γ). Since E(γ) ⊆ E(S1 ), the set S1 contains at least one of the ∆0 (Λ)
plaquettes incident to e0 . By Lemma 5.2, the number of connected sets S1 of size n containing a
fixed root plaquette is at most (4∆)n−1 , and each such S1 admits at most (N − 1)n assignments
q1 : S1 → {1, . . . , N − 1}. Using Lemma 5.1 (|S1 | ≥ Amin ),
|⟨Fγ ⟩ΛL | ≤

∞
X

∆0 (Λ) (4∆)n−1 (N − 1)n ρ1 ρ∆
0

n

=

n=Amin

∞
∆0 (Λ) X
rn ,
4∆(Λ) n=A

(30)

min

where the geometric ratio is r := 4∆(N − 1)ρ1 ρ∆
0 . By (27) and (3),
r ≤ 4e3/80 e3/4 ∆(N − 1) ε = 4e63/80 ∆(N − 1) ε < 9∆(N − 1) ε = e−σpl ,
using 4e63/80 ≈ 8.79158 < 9. Since σpl ≥ ln 2, we have r ≤ 12 and (1 − r)−1 ≤ 2, so summing (30)
gives

∆0 (Λ)
∆0 (Λ)
rAmin ≤
exp − σpl Amin ,
|⟨Fγ ⟩ΛL | ≤
4∆(Λ)(1 − r)
2∆(Λ)
establishing both (8) and (9). Because σpl ≥ ln 2 is arbitrary and DΛ (N, σpl ) = Θ(N 4 e2σpl (σpl +
ln N )), fixing N and sending γ/(βF2 ln βF ) → +∞ allows σpl → +∞, driving σΛ (βF , −γ) → +∞.

6

Complementary Linear Sector and Phase-Diagram Dichotomy

Proof of Theorem 1.5. Part 1 (Linear sector 0 ≤ 2γ < βF ). Write u(V ) = r + is (r, s ∈ R,
r2 + s2 ≤ 1). Direct algebraic expansion yields the exact identity
(βF − γ) − βF r − γ(r2 + s2 ) = βF (1 − r) − γ(1 − r2 − s2 )


= (βF − 2γ)(1 − r) + γ (1 − r)2 + s2 ,


which is (10) (formalized in integer form in Lean 4.36.0). Since βF − 2γ > 0 and γ ≥ 0, the
right-hand side vanishes if and only if r = 1 and s = 0, i.e., V = IN , establishing the unique global
maximum smax = βF − γ.
To lower-bound e−smax |P| ZΛL (βF , −γ), integrate
over the product ball Nθ (I) around the trivial
√
identity configuration U (0) ≡ I with θ := (LP βF )−1 ∈ (0, 13 ] (βF ≥ 1). For U ∈ Nθ (I), telescoping
−1/2

gives ∥VP − I∥op ≤ LP θ = βF
1 − Re u(VP ) =

. Using the exact unitary Hilbert–Schmidt identity


1
1
1
1
Tr (VP − I)∗ (VP − I) =
∥VP − I∥2HS ≤ ∥VP − I∥2op ≤
,
2N
2N
2
2βF
−1/2

together with |1 − u(VP )| = | N1 Tr(I − VP )| ≤ ∥VP − I∥op ≤ βF
smax − sβF ,−γ (VP ) ≤

and 2γ < βF , we obtain from (10)

γ
1
βF − 2γ
+
=
< 1.
2βF
βF
2

Hence Proposition 2.4 gives
e

−smax |P|

ZΛL (βF , −γ) ≥ e

−|P|

17


1

√
6N LP βF

(N 2 −1)|E|

.

(31)


Now fix a plaquette P ∈ Oα and apply the single-orbit FILS chessboard estimate (Proposition 4.1)
to the real, non-negative, inversion-invariant indicator 1E (VP ) := 1{1−Re u(VP )≥δ} :
+1/|Oα |

*

PΛL 1 − Re u(VP ) ≥ δ


1E (VQ )

Y

≤

Q∈Oα

ΛL

1/|Oα |



1
= 
ZΛ L

Z

1E (VQ )es(VQ )

Y

SU(N )E Q∈O

Y

es(VQ ) dU 

.

Q∈O
/ α

α

By (10), on every Q ∈ Oα where 1E (VQ ) = 1 we have s(VQ ) − smax ≤ −(βF − 2γ)δ, while on every
Q∈
/ Oα we have s(VQ ) − smax ≤ 0. Combining this with (31) and |P|/|Oα | = K(Λ) immediately
yields (11). Along any ray γ = αβF (0 ≤ α < 12 ), the right-hand side of (11) decays exponentially
as βF → +∞ for every fixed δ > 0, forcing ⟨Re u(VP )⟩ΛL → 1 and ⟨|u(VP )|2 ⟩ΛL → 1 uniformly in
L.
Part 2 (Traceless concentration in the confinement wedge). Fix P ∈ Oα and let 1B (V ) :=
1{|u(V )|>ε/βF } with ε = ε(Λ, N, σpl ), m = ⌈∆AZ ⌉, and p = 2mK ≥ 4∆K. Applying the single-orbit
FILS chessboard estimate (Proposition 4.1) directly to the real, non-negative, inversion-invariant
indicator 1B yields


PΛL (VP ∈ B) ≤ 

1
ZΛL

Y

SU(N )E



1B (VQ ) w(VQ ) 

Q∈Oα

1/|Oα |






Z

w(VQ ) dU 

Y

.

Q∈P\Oα

For every V ∈ B (with t = |u(V )| > ε/βF ), since 2p − 1 ≥ 1 and Re u(V ) ≤ t, Lemma 4.2(3) gives
2

p

2

w(V ) ≤ eβF t−γt ≤ e(2p−1)βF t−γt ≤ εe2ε .
2

βF /(4γ)
Bounding each of the K−1
), applying
K |P| plaquettes outside Oα by Lemma 4.2(1) (w(VQ ) ≤ e
−1/|P|

Theorem 2.5 (ZΛL

≤ eAZ ), and using |P|/|Oα | = K yields

PΛL (VP ∈ B) ≤ e

KAZ

"

=

β2
exp (K − 1) F
4γ

!

AZ
(K − 1)βF2
+
exp
2m
4pγ

εe2ε

2mK

!

#p
2ε

εe

p

≤ e3/80 ε .

−1

Since 8e3/80 < 8.31 < 9, we have e3/80 ε < 8∆(N − 1)eσpl
< 1 and p ≥ 4∆K, establishing (12).
Finally, splitting SU(N ) = G ⊔ B and using |u(V )| ≤ 1 gives ⟨|u(VP )|2 ⟩ΛL ≤ (ε/βF )2 + PΛL (VP ∈
B) ≤ (ε/βF )2 + (e3/80 ε)p .

7

Formal Lean 4.36.0 Verification and Zero-Float Interval Certification

To eliminate algebraic, combinatorial, and numerical slips, every discrete theorem and explicit
constant in this paper is independently machine-verified via two complementary layers in the
companion repository:
1. Standalone Lean 4.36.0 Kernel (lean/Core.lean, -DwarningAsError=true). All 21
core algebraic, combinatorial, geometric, and site-RP orbit theorems compile with zero
external imports (Init-only, zero Mathlib), zero sorry, and zero Classical.choice (every
theorem depends exclusively on [], [propext], or [propext, Quot.sound]):

18


• D4 root and symplectic geometry (7 theorems): |Φ(D4 )| = 24 and 96 origin triangles;
unit symplectic flux (r1T Br2 )2 = 1 on all 96 triangles; exact skew-symmetry and basesite-independent triangle circulation; exact count of 12 unit-flux forms in {−1, 0, 1}6 ;
projected area 2Area2 (π01 (T )) ∈ {0, 1}; unit-square containment of all 96 projected
triangles for the quarter-square chain map Q2L ; and 8 triangles per edge yielding
∆D4 = 21 and ∆Z4 = 20.
• Z4 alternating flux, Haar induction, and analytic inequalities (7 theorems): 2-periodic
P
unit-flux identity Fνµ (x)2 = 1 on all 6 coordinate planes for all x ∈ Z4 ; N
j=2 (2j − 1) =
355
2
N − 1; rational π < 113 Haar-ball induction inequalities; exact completion-of-squares
parabolic ceiling; denominator-free bad-plaquette dominance; and exact Borgs–Seiler
linear-sector gap reduction.
• Torus minimal areas and site-RP orbit grids (7 theorems): 2RT ≤ L2 on Z4L ; 16RT ≤
16L2 on D4,L ; RLt ≤ (L − R)Lt on Z4L,Lt ; D4,L grid accounting 32(2L)3 L = |P|,
8|E| = 3|P|, and odd antipodal reflection parity for even L; Z4L (L = 4m) K = 24 orbit
accounting 24L2 (L/2)2 = 6L4 and opposite-parity antipodal hyperplane preservation;
(2c − x) mod 2 = x mod 2 parity invariance of site reflections; and exhaustive 64/64
verification of the unique omitted-vertex corner bijection inside every unit 3-cube of D4 .
2. AST-Audited Zero-Float Interval Certifier (src/certify_ym247.py, 50 decimal
digits). Using outward-rounded mpmath.iv interval arithmetic at 50-digit precision with an
embedded Python AST verifier enforcing zero IEEE-754 floating-point literals or float() calls
(PASS_ZERO_FLOAT, 0 violations), the certifier independently verifies all elementary inequalities
(3(6/π)2 > 3π, (6/π)2 > 3, 4e63/80 < 9, e2 /4 > 1, e7 < 1296), certifies 56 explicit confinementwedge operating points across N ∈ {2, 3, 4, 5, 6, 8, 10} and βF ∈ {1, 10, 100, 1000} on both Z4
(K = 24) and D4 (K = 32) at target σpl = 1, and certifies 36 linear-sector concentration bounds
(master SHA-256 3a4ae3c8f43010b9...e2d42797). Additionally, tests/test_ym247.py
passes 9/9 independent tests, including exact spanning-tree enumeration of Theorem 3.2 on a
2-cube complex for Z2 and Z3 (matching to < 10−13 ), direct verification of the 24 equal-size
site-RP orbits on Z44 , explicit verification of the 32 omitted-vertex (ρ, p0 , σ) orbit bijections
and reflection equivariance on D4 /(4Z4 ), and direct norm verification of Lemma 2.3.
Remark 7.1 (Hand-checkable verification of Table 2). Every entry of Tables 2 and 3 is directly
reproducible from (3)–(6) and (11) without external code. For example, at (Λ = Z4 , N = 2, βF =
1, σpl = 1) with (∆, K, rZ4 , LP ) = (20, 24, 32 , 4):
ε = (9 · 20 · 1 · e)−1 ≈ 2.04377 × 10−3 ,
181 ln(1/ε)
·
≈ 7.36061 × 109 ,
7
ε2
BZ4 (2, 1) = 18 · 4 · 16 · DZ4 (2, 1) ≈ 8.47942 × 1012 ,

κm =

41 20
181
+
·3 =
≈ 25.8571,
7
3
7

DZ4 (2, 1) = 8 · 24 ·

giving γboot = ⌈DZ4 (2, 1) ln BZ4 (2, 1)⌉ = 219,115,513,972 ≈ 2.191 × 1011 . At this γboot , AZ =
√
2 + 2 ln(48 γboot ) ≈ 35.875, m = ⌈20AZ ⌉ = 718, p = 2 · 718 · 24 = 34,464, and direct evaluation
of (27) yields r ≤ 0.30097 and σZ4 ≥ − ln(0.30097) ≈ 1.2007 > 1.

8

Open Problems and Discussion

Theorems 1.1–1.5 establish an explicit, all-N parabolic–logarithmic confinement wedge extending
to βF → +∞ in 4D SU(N ) anti-adjoint lattice gauge theory on both Z4 and D4 , together with a
sharp contrast against the identity-ordered linear sector 0 ≤ 2γ < βF . Three natural open problems
emerge:

19


Table 2: Representative 50-digit zero-float certified confinement-wedge thresholds and guaranteed
lattice string tensions at target σpl = 1 (σZ4 > 1 with K(Z4 ) = 24; σD4 > 4 with K(D4 ) = 32) from
artifacts/ym247_certified.json. Here γboot is the closed-form bootstrap threshold (7), γtight is
the sharper directly certified implicit threshold, (m, p) are the adaptive-exponent parameters (25),
rmax is the certified upper bound on the contour geometric ratio r, and σΛ,min = Aunit (− ln rmax ) is
the certified lower bound on the lattice string tension.
Λ

N

βF

γtight

γboot

m

p

rmax

σΛ,min

Z4
Z4
Z4
Z4
Z4
Z4
Z4
Z4

2
2
2
2
3
3
4
10

1
10
100
1000
10
1000
100
1000

1.008 × 1011
1.145 × 1013
1.280 × 1015
1.415 × 1017
1.428 × 1014
1.749 × 1018
7.365 × 1016
6.130 × 1020

2.191 × 1011
2.530 × 1013
2.869 × 1015
3.208 × 1017
2.811 × 1014
3.501 × 1018
1.409 × 1017
1.139 × 1021

718
813
907
1,002
2,271
2,774
4,902
39,275

34,464
39,024
43,536
48,096
109,008
133,152
235,296
1,885,200

0.30097
0.30099
0.30112
0.30102
0.28849
0.28849
0.28441
0.27904

1.2007
1.2006
1.2002
1.2005
1.2431
1.2431
1.2573
1.2764

D4
D4
D4
D4
D4
D4
D4
D4

2
2
2
2
3
3
4
10

1
10
100
1000
10
1000
100
1000

9.046 × 1010
1.024 × 1013
1.143 × 1015
1.260 × 1017
1.245 × 1014
1.525 × 1018
6.385 × 1016
5.292 × 1020

2.213 × 1011
2.562 × 1013
2.910 × 1015
3.259 × 1017
2.601 × 1014
3.251 × 1018
1.265 × 1017
9.884 × 1020

436
492
548
604
1,339
1,637
2,874
22,936

27,904
31,488
35,072
38,656
85,696
104,768
183,936
1,467,904

0.30048
0.30055
0.30054
0.30050
0.28813
0.28806
0.28401
0.27870

4.8095
4.8086
4.8087
4.8093
4.9774
4.9784
5.0350
5.1104

Table 3: Certified linear-sector plaquette concentration bounds (11) at βF = 2.5 × 105 , δ = 1/10,
and γ = αβF (α ∈ {0, 41 , 25 }), using K(Z4 ) = 24 (L ∈ 4N) and K(D4 ) = 32 (L ∈ 2N).
Λ

N

α=0

α = 1/4

α = 2/5

Z4
Z4
Z4
D4
D4
D4

2
3
4
2
3
4

≤ 2.05 × 10−10637
≤ 1.86 × 10−10264
≤ 3.63 × 10−9724
≤ 5.32 × 10−10691
≤ 8.84 × 10−10419
≤ 4.68 × 10−10024

≤ 9.83 × 10−5209
≤ 8.89 × 10−4836
≤ 1.74 × 10−4295
≤ 2.55 × 10−5262
≤ 4.24 × 10−4990
≤ 2.25 × 10−4595

≤ 1.59 × 10−1951
≤ 1.44 × 10−1578
≤ 2.81 × 10−1038
≤ 4.12 × 10−2005
≤ 6.86 × 10−1733
≤ 3.63 × 10−1338

20


1. Scaling of the true confinement boundary in the intermediate corridor 12 βF < γ ≪
βF2 ln βF . For 2γ > βF , the classical single-plaquette potential βF r − γ(r2 + s2 ) maximizes
along the interior circle Re u = β2γF , Im u = 0, whereas our adaptive-exponent chessboard
proof requires γ ≳ βF2 ln βF to enforce |uP | ≤ ε/βF (i.e., βF |uP | ≪ 1). Does permanent
confinement (and absence of finite-temperature deconfinement) already set in along a linear
wedge γ ≥ c∗ (N )βF with c∗ (N ) > 21 , or does the phase boundary scale superlinearly in βF ?
2. Exponential clustering and mass gap inside the confinement wedge. Theorems 1.1
and 1.3 prove area-law decay of Wilson loops and exponential decay of center-charged
Polyakov-loop correlators, which control the ZN -charged (confining) sector. Establishing
an exponential decay rate (mass gap) for center-neutral connected plaquette–plaquette
correlations ⟨|u(VP )|2 ; |u(VQ )|2 ⟩ΛL inside the anti-adjoint wedge—for instance via Dobrushin
uniqueness or a polymer expansion around the degenerate traceless manifold—remains an
attractive constructive challenge.
3. Removing the N | L torus periodicity restriction on D4,L . On Z4L , the 2-periodic
alternating ground state of Proposition 2.2(1) eliminates all N -divisibility conditions on L. On
D4,L , our symplectic constant-flux ground state requires N | L to maintain exact periodicity
xT Br modulo 2LZ4 . Does there exist a 4-periodic (possibly non-Abelian) global traceless
of DN
configuration on D4 /(4Z4 ) for all N ≥ 2 that eliminates the N | L condition on D4,L as well?

References
[1] Gyan Bhanot. SU(3) lattice gauge theory in 4 dimensions with a modified Wilson action.
Physics Letters B, 108(4–5):337–340, 1982.
[2] Gyan Bhanot and Michael Creutz. Variant actions and phase structure in lattice gauge theory.
Physical Review D, 24(12):3212–3217, 1981.
[3] Marek Biskup. Reflection positivity and phase transitions in lattice spin models. Methods of
Contemporary Mathematical Statistical Physics, 1970:1–86, 2009.
[4] Christian Borgs and Erhard Seiler. Lattice Yang–Mills theory at nonzero temperature and the
confinement problem. Communications in Mathematical Physics, 91(3):329–380, 1983.
[5] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review
D, 26(10):2955–2958, 1982.
[6] Sourav Chatterjee. Yang–Mills for probabilists. Probability and Analysis in Interacting Physical
Systems, 283:1–16, 2019.
[7] Jürg Fröhlich, Robert Israel, Elliott H. Lieb, and Barry Simon. Phase transitions and reflection
positivity. I. General theory and long range lattice models. Communications in Mathematical
Physics, 62(1):1–34, 1978.
[8] I. G. Halliday and A. Schwimmer. The phase structure of SU(n)/Zn lattice gauge theories.
Physics Letters B, 101(5):327–331, 1981.
[9] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[10] Erhard Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and
Statistical Mechanics, volume 159 of Lecture Notes in Physics. Springer-Verlag, Berlin, 1982.
[11] E. T. Tomboulis. Permanent confinement in four-dimensional non-Abelian lattice gauge theory.
Physical Review Letters, 50(12):885–888, 1983.
21


[12] E. T. Tomboulis. Long-range order in gauge theories. Modern Physics Letters A, 24(34):2717–
2730, 2009.
[13] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

22
