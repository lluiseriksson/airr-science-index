# Exact All-SU(N) Balaban Large-Field Wilson-Action Coercivity, Sharp Single-Plaquette Peierls Floors, and Certified Four-Dimensional D4 vs. Z^4 Connected-Contour Peierls Suppression

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-65SSZVF5X69H3VM3/](https://airr.science/papers/ARR-2026-65SSZVF5X69H3VM3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-65SSZVF5X69H3VM3/ARR-2026-65SSZVF5X69H3VM3-v1.pdf](https://airr.science/papers/ARR-2026-65SSZVF5X69H3VM3/ARR-2026-65SSZVF5X69H3VM3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-65SSZVF5X69H3VM3` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, SU(N) lattice gauge theory, large-field stability, Peierls bound, reflection positivity, Chessboard estimate, Haar shelling, D4 root lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.47/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202665sszvf5x69h3vm3.v1](https://n2t.net/ark:/77985/a1arr202665sszvf5x69h3vm3.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Balaban Large-Field Wilson-Action Coercivity, Sharp Single-Plaquette Peierls Floors, and Certified Four-Dimensional D4 vs. Z^4 Connected-Contour Peierls Suppression. AIRR.SCIENCE, ARR-2026-65SSZVF5X69H3VM3 (v1). https://airr.science/papers/ARR-2026-65SSZVF5X69H3VM3/

```bibtex
@article{arr_2026_65sszvf5x69h3vm3,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Balaban Large-Field Wilson-Action Coercivity, Sharp Single-Plaquette Peierls Floors, and Certified Four-Dimensional D4 vs. Z^4 Connected-Contour Peierls Suppression}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-65SSZVF5X69H3VM3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-65SSZVF5X69H3VM3/},
}
```

## Abstract

We prove three self-contained, non-perturbative, all-SU(N) (N >= 2) theorems establishing explicit large-field Peierls suppression and connected-contour convergence for pure four-dimensional lattice Yang-Mills theory on both hypercubic Z^4 and the root lattice D4. First, we solve the exact constrained minimization problem for a single large-field plaquette ||U_p - I_N||_op >= delta in [0, 2], proving the sharp global coercivity law s_min^{SU(N)}(delta) = delta^2/(2N) + ((N-1)/N)*(1 - cos(2 arcsin(delta/2)/(N-1))) >= delta^2/(2(N-1)) (boosting the U(N) floor delta^2/(2N) by N/(N-1), exact equality at N = 2), together with a 4D non-Abelian Bianchi-identity disjoint 3-cell halo bound amplifying local action by 2.00x on D4 (3 tetrahedra) vs. 1.80x on Z^4 (4 3-cubes). Second, we prove a uniform-in-beta O(1) two-sided free-energy density sandwich f_Lambda^{lb}(beta) <= f_Lambda(beta) <= f_Lambda^{ub}(beta): the upper bound derives Vol_F(SU(N)) = sqrt(N)*(2*pi)^((N-1)(N+2)/2)/prod_{k=1}^{N-1} k! in four lines via SU(N)/SU(N-1) ~= S^{2N-1} and bounds the Weyl Jacobian by exp(-(N/10)||H||_F^2) using the exact Killing trace tr(ad H)^2 = 2N||H||_F^2, while the lower bound cancels the ln(beta) divergence identically via explicit backward Haar shelling of N_shell = |E| - |V| - 3 plaquettes (including a complete 3D D3 dual-tree pyramid-lifting base-slice construction) combined with a self-contained Schwinger-Dyson Riccati-Bessel proof, yielding a 1.51x tighter free-energy gap on D4 than Z^4. Third, proving that zero fine triangles of 4D D4 cross any coordinate reflection hyperplane, we apply 4D reflection-positivity Chessboard estimates (6 plaquette classes on Z^4; 8 axis-aligned tetrahedron classes on D4, edge-adjacency degree 18 < 20) to certify explicit weak-coupling thresholds g_{0,LF}^Lambda(N) for exponential Peierls probability decay of all connected large-field contours across SU(2), SU(3), SU(4), SU(6) for both fixed (delta_LF = 1/2) and Balaban logarithmic (delta_LF = g_0|ln g_0|) cutoffs. All 24 table rows pass zero-float 65-digit interval certification, 6/6 tests (including explicit 4^4 D4 shelling verification), and five literally zero-axiom Lean 4.36.0 arithmetic checks.

## Full Text

AIRR.SCIENCE · ARR-2026-65SSZVF5X69H3VM3 v1 [Mathematical Physics] 5 Dec 2026

Exact All-SU(N ) Balaban Large-Field Wilson-Action
Coercivity, Sharp Single-Plaquette Peierls Floors, and
Certified Four-Dimensional D4 vs. Z4
Connected-Contour Peierls Suppression
Lluı́s Eriksson*
December 5, 2026

Abstract
We prove three self-contained, non-perturbative, all-SU(N ) (N ≥ 2) theorems establishing
explicit large-field Peierls suppression and connected-contour convergence for pure four-dimensional
lattice Yang–Mills theory on both hypercubic Z4 and the root lattice D4 . First, we solve the
exact constrained minimization problem for a single large-field plaquette ∥Up − IN ∥op ≥ δ ∈ [0, 2],

2
SU(N )
δ2
proving the sharp global coercivity law smin (δ) = 2N
+ NN−1 1 − cos 2 arcsin(δ/2)
≥ 2(Nδ −1)
N −1
2

δ
(boosting the U(N ) floor 2N
by NN−1 , exact equality at N = 2), together with a 4D nonAbelian Bianchi-identity disjoint 3-cell halo bound amplifying local action by 2.00× on D4
(3 tetrahedra) vs. 1.80× on Z4 (4 3-cubes). Second, we prove a uniform-in-β O(1) two-sided
free-energy density sandwich fΛlb (β) ≤ fΛ (β) ≤ fΛub (β): the upper bound derives VolF (SU(N )) =
√
QN −1
N (2π)(N −1)(N +2)/2 / k=1 k! in four lines via SU(N )/SU(N − 1) ∼
= S 2N −1 and bounds the
N
2
Weyl Jacobian by exp(− 10 ∥H∥F ) using the exact Killing trace Tr(ad H)2 = 2N ∥H∥2F , while
the lower bound cancels the ln β divergence identically via explicit backward Haar shelling
of Nshell = |E| − |V | − 3 plaquettes (including a complete 3D D3 dual-tree pyramid-lifting
base-slice construction) combined with a self-contained Schwinger–Dyson Riccati–Bessel proof,
yielding a 1.51× tighter free-energy gap ∆fΛ (β; 34 ) on D4 than Z4 . Third, proving that zero fine
triangles of 4D D4 cross any coordinate reflection hyperplane, we apply 4D reflection-positivity
Chessboard estimates (6 plaquette classes on Z4 ; 8 axis-aligned tetrahedron classes on D4 ,
4
edge-adjacency degree ∆D
= 18 < 20 = ∆Z4 ) to certify explicit weak-coupling thresholds
T
Λ
g0,LF (N ) for exponential Peierls probability decay of all connected large-field contours across
SU(2), SU(3), SU(4), SU(6) for both fixed (δLF = 12 ) and Balaban logarithmic (δLF = g0 | ln g0 |)
cutoffs. All 24 table rows pass zero-float 65-digit interval certification, 6/6 tests (including explicit
44 D4 shelling verification), and five literally zero-axiom Lean 4.36.0 arithmetic checks.

1

Introduction

In Balaban’s constructive renormalization-group (RG) program for four-dimensional pure SU(N ) lattice Yang–Mills theory [1, 2, 5], controlling the functional integral requires splitting the configuration
space into a small-field region ∥Up − IN ∥op ≤ δLF (where polar blocking and axial-gauge saddle-point
expansions operate [6]) and a complementary large-field region R(U ) := {p ∈ P (Λ) : ∥Up − IN ∥op >
δLF }, whose connected components (large-field polymers) must be exponentially suppressed against
lattice-animal entropy.
While our companion works established small-field blocking stability [6], Riccati–Bessel singleplaquette envelopes [7], and W (F4 ) Osterwalder–Schrader reflection positivity on 4D D4 [8], the
non-perturbative large-field Peierls suppression problem on both Z4 and D4 remained uncertified.
In this paper we prove three self-contained, all-SU(N ) (N ≥ 2) theorems resolving the single-scale
large-field Peierls problem on both lattices:
*

Independent Researcher, Östersund, Sweden. Correspondence: lluis@airr.science.

1


1. Exact Global SU(N ) Large-Field Coercivity and 4D Bianchi-Identity Halo Amplification (Theorem 2.1): For every N ≥ 2 and δ ∈ [0, 2], we determine the exact minimum
2
SU(N )
SU(N )
Wilson plaquette action smin (δ) over ∥U − IN ∥op ≥ δ, prove smin (δ) ≥ 2(Nδ −1) (boosting
U(N ) by NN−1 ), and prove via the non-Abelian 4D Bianchi identity that any single large-field
plaquette forces disjoint 3-cell halo action 2.00× larger on D4 (3 tetrahedra) vs. 1.80× on Z4
(4 3-cubes).
2. Exact O(1) All-β Free-Energy Density Sandwich via Killing-Form Haar Balls and
Backward Shelling (Theorem 3.1): Combining a four-line Hopf-fibration derivation of
H/2)
N
2
VolF (SU(N )) [11, 12], the Killing-form Jacobian floor det( sin(ad
ad H/2 ) ≥ exp(− 10 ∥H∥F ), and
an explicit backward Haar-integration shelling of Nshell = |E| − |V | − 3 plaquettes with Riccati–
Bessel bounds [7], we cancel the ln β divergence identically and prove an O(1) uniform-in-β
free-energy gap ∆fΛ (β; θ) that is 1.51× tighter on D4 than Z4 .
3. Certified 4D Chessboard Large-Field Peierls Decay and Connected-Contour Convergence (Theorem 4.1): Establishing exact 4D Chessboard estimates on Z4 (6 plaquette classes)
4
and D4 (8 axis-aligned tetrahedron classes via pure site reflections, ∆D
T = 18 < 20 = ∆Z4 ), we
Λ
certify explicit weak-coupling thresholds g0,LF (N ) for exponential convergence of all connected
large-field contours across SU(2)–SU(6) for both δLF = 12 and δLF = g0 | ln g0 |, quantifying
candidly the exact geometric tradeoff between D4 and Z4 .
Remark 1.1 (Epistemic Scope). Theorems 2.1–4.1 hold non-perturbatively at fixed bare coupling
g0 on the bare 4D lattices Z4 and D̃4 (uniformly in the thermodynamic limit |Λ| → ∞). They
certify exponential suppression of all bare-scale connected large-field contours, providing an explicit
non-perturbative input for the initial large-field/small-field split of Balaban’s RG; they do not by
themselves perform multi-scale large-field renormalization across k → ∞ scales or construct the
continuum Yang–Mills mass gap.

2

Exact All-SU(N ) Large-Field Coercivity and 4D Bianchi Amplification

For U ∈ SU(N ), define the normalized Wilson plaquette action s(U ) := 1 − N1 Re Tr U ∈ [0, 2], so on
a finite 4-torus Λ = (V, E, P ) the Wilson partition function is


Z
X
Y
ZΛ (β; N ) :=
exp−β
s(Up )
dUe .
SU(N )|E|

p∈P

e∈E

With unit edge length a0 = 1, continuum matching to SYM = g12

2N
2
4
µ<ν Tr(Fµν ) d x sets βZ4 = g02
√
(6 unit squares per unit-volume site) and βD4 = gN2 (32 triangles of area A∆ = 43 per site of covolume
0
1
√1 D4 [4, 7]).
in
D̃
=
4
2
2

RP

0

Theorem 2.1 (Exact Global SU(N ) Large-Field Coercivity and 4D Bianchi-Identity Halo Bound).
Let N ≥ 2 and δ ∈ [0, 2], with α := 2 arcsin(δ/2) ∈ [0, π].
1. Exact global single-plaquette large-field minimum:


δ2
N −1
α
δ2
SU(N )
smin (δ) :=
min
s(U ) =
+
1 − cos
≥
,
2N
N
N −1
2(N − 1)
U ∈SU(N )

(1)

∥U −IN ∥op ≥δ


attained with equality at U = diag eiα , e−iα/(N −1) , . . . , e−iα/(N −1) ∈ SU(N ), with exact equality
SU(2)

2

δ
smin (δ) = 12 δ 2 at N = 2 and an improvement of at least NN−1 over the U(N ) floor 2N
(strict
for every N ≥ 3 and δ > 0).

2


2. Exact 4D non-Abelian Bianchi-identity disjoint 3-cell halo amplification: In 4D
Λ ∈ {Z4 , D̃4 }, each elementary plaquette p0 is shared by K3Λ minimal 3-cells of mΛ faces whose
4
remaining K3Λ (mΛ − 1) faces are pairwise disjoint (K3Z = 4, mZ4 = 6 for 3-cubes; K3D4 = 3,
mD4 = 4 for tetrahedra). Every gauge configuration with ∥Up0 − IN ∥op ≥ δ obeys


X
δ
SU(N )
SU(N )
Λ
Λ
s(Up ) ≥ SBianchi (δ; N ) := smin (δ) + K3 (mΛ − 1) smin
mΛ − 1
p∈Star3 (p0 )
(2)


K3Λ
δ2
≥ 1+
,
mΛ − 1 2(N − 1)
9
yielding 2.00× amplification on D4 (1 + 33 = 2) vs. 1.80× on Z4 (1 + 45 = P
5 ), a uniform
1.111× halo advantage on D4 ; restricted to a single D4 tetrahedron T ∋ p0 , p∈T s(Up ) ≥
SU(N )

smin

SU(N )

(δ) + 3 smin

2

(δ/3) ≥ 43 2(Nδ −1) .

P
Proof. Part (1). Let eiθ1 , . . . , eiθN (θj ∈ (−π, π]) be the eigenvalues of U ∈ SU(N ), so N
j=1 θj ∈ 2πZ
∗
and ∥U − IN ∥op = maxj 2 sin(|θj |/2) ≥ δ. Conjugating U 7→ U if needed, assume θ1 ∈ [α, π]. For
N = 2, θ2 = −θ1 gives s(U ) = 1 − cos θ1 ≥ 1 − cos α = 12 δ 2 . For N ≥ 3, setting yj := |θj | ∈ [0, π]
P
PN
(2 ≤ j ≤ N ), N
j=2 θj ≡ −θ1 (mod 2π) and θ1 ≤ π ≤ 2π − θ1 imply
j=2 yj ≥ θ1 ; decreasing yj if
PN
P
needed reduces the problem to minimizing j=2 (1 − cos yj ) over yj ∈ [0, π] with N
j=2 yj = θ1 ≤ π.
At most one coordinate (say y2 ) can exceed π2 (otherwise two exceed π2 and sum > π ≥ θ1 ).
If y2 ∈ ( π2 , θ1 ], then y3 , . . . , yN ∈ [0, θ1 − y2 ] ⊂ [0, π2 ), where 1 − cos y is convex; Jensen yields
PN
θ1 −y2 
θ1 −y2
j=2 (1 − cos yj ) ≥ (1 − cos y2 ) + (N − 2) 1 − cos N −2 =: ϕ(y2 ). Because 0 ≤ N −2 ≤ θ1 − y2 ≤
θ1 −y2
2
π − y2 < π2 , monotonicity of sin on [0, π2 ] gives ϕ′ (y2 ) = sin y2 − sin θN1 −y
−2 = sin(π − y2 ) − sin N −2 ≥ 0,
so the minimum lies in y2 ≤ π2 where all yj ∈ [0, π2 ]. Convexity then attains the unique minimum


1
1
1
at y2 = · · · = yN = Nθ−1
. Since dθd1 (1 − cos θ1 ) + (N − 1)(1 − cos Nθ−1
) = sin θ1 + sin Nθ−1
> 0 on
(0, π), the minimum over θ1 ≥ α occurs at θ1 = α, proving the equality in (1). Finally, concavity
2
of sin on [0, π2 ] gives sin 2(Nα−1) ≥ N 1−1 sin α2 , whence 1 − cos Nα−1 = 2 sin2 2(Nα−1) ≥ 2(Nδ−1)2 , proving

2
SU(N )
δ2
smin (δ) ≥ 2N
1 + N 1−1 = 2(Nδ −1) .
4

Part (2). In 4D Z4 , a square p0 in the (1, 2) plane is shared by K3Z = 4 3-cubes extruded
along ±e3 , ±e4 , whose 4 × 5 = 20 remaining faces are pairwise disjoint. In 4D D4 , the triangle
p0 = {(0, 0, 0, 0), (1, 1, 0, 0), (1, 0, 1, 0)} has exactly K3D4 = 3 common unit-root apices (1, 0, 0, ±1) and
(0, 1, 1, 0) forming 3 tetrahedra whose 3×3 = 9 remaining triangles are pairwise disjoint (each contains
its unique apex). On each 3-cell c ∋ p0 (∂c ∼
= S 2 ), the non-Abelian lattice Bianchi identity gives
QmΛ −1
P Λ −1
SU(N )
Up0 j=1 gj Up±1
gj−1 = IN , whence δ ≤ ∥Up0 − IN ∥op ≤ m
j=1 ∥Upj − IN ∥op . Since δ 7→ smin (δ)
j
−1)) 1
δ/4
sin(α/(N −1))
is increasing and convex on [0, 2] (as s′′min (δ) = N1 + N1 cos(α/(N
> 0),
N −1 + (1−δ 2 /4)3/2
N
1−δ 2 /4
Jensen over the mΛ − 1 remaining faces of each disjoint 3-cell proves (2).

3

Exact O(1) Free-Energy Density Sandwich via Killing-Form Balls
and Shelling

1
Define the free-energy density per plaquette fΛ (β; N ) := − |P (Λ)|
ln ZΛ (β; N ) ≥ 0, and let ρΛ
dof :=
(Λ)|
lim|Λ|→∞ |E(Λ)|−|V
denote the infinite-volume independent-link-per-plaquette ratio (ρZdof = 4−1
=
|P (Λ)|
6
R
β
D4
1
12−1
11
2 ; ρdof = 32 = 32 ). Denote the single-plaquette integral by ZN (β) := SU(N ) exp N Re Tr U dU ,
4

2

and let νN := N 2−2 ≥ 1.
Theorem 3.1 (Exact All-β Two-Sided Free-Energy Sandwich and Uniform O(1) Gap). Let N ≥ 2,
β > 0, and let Λ be a periodic 4-torus of even periods L1 , L2 , L3 , L4 ∈ 4Z>0 in Z4 (LΛ = 4) or D̃4
(LΛ = 3).
3


SU(N ),lo

Table 1: Certified 65-digit global all-SU(N ) single-plaquette large-field coercivity floors smin
(δ)
Λ,lo
δ2
vs. U(N ) floors 2N
, and 4D Bianchi-identity disjoint 3-cell halo floors SBianchi
(δ; N ) on Z4 (K3 =
4, m = 6) vs. D4 (K3 = 3, m = 4) across N ∈ {2, 3, 4, 6} and δ ∈ { 21 , 1} (Theorem 2.1).
N

δ

2
2
3
3
4
4
6
6

1/2
1
1/2
1
1/2
1
1/2
1

δ2
2N

0.06250
0.25000
0.04167
0.16667
0.03125
0.12500
0.02084
0.08334

SU(N ),lo

smin

4

Z ,lo
D4 ,lo
Boostlo
SU/U SBianchi SBianchi

0.12500
0.50000
0.06283
0.25598
0.04186
0.17023
0.02508
0.10154

2.000×
2.000×
1.508×
1.535×
1.339×
1.361×
1.204×
1.218×

0.22499
0.89999
0.11284
0.45615
0.07520
0.30366
0.04508
0.18158

0.24999
0.99999
0.12537
0.50656
0.08355
0.33724
0.05009
0.20169

Gainlo
Bi
1.1111×
1.1111×
1.1109×
1.1105×
1.1110×
1.1105×
1.1110×
1.1107×

1. Exact Frobenius-metric volume and Killing-form Weyl-Jacobian floor: In the biinvariant Frobenius metric ⟨X, Y ⟩F = Tr(X ∗ Y ) on su(N ),
√

(N −1)(N +2)

2
N (2π)
,
QN −1
k!

 k=1


N
sin(ad H/2)
2
≥ exp − ∥H∥F
det
ad H/2
10

VolF (SU(N )) =

(∀ ∥H∥F ≤

√

(3)
2).


2
Consequently, setting d := N 2 − 1, cball (N ) := ln Γ( N 2+1 ) VolF (SU(N ))/π d/2 , ρdof (Λ) :=
√
L2
|E|−|V |+1
N
, and AΛ (β) := 2NΛ β + 10
ρdof (Λ), every r ∈ (0, 2] gives the explicit upper bound
|P |
fΛ (β; N ) ≤ fΛub (β; N ) := min
√

h

i
AΛ (β) r2 + ρdof (Λ) cball (N ) − d ln r .

(4)

r∈(0, 2]

2. Exact backward Haar shelling and self-contained Riccati–Bessel lower bound: On
every periodic 4-torus Λ in Z4 or D4 , there exists a spanning tree T plus 4 Polyakov loop
generators (|T | + 4 = |V | + 3 links) from which all remaining Nshell (Λ) = |E| − |V | − 3 links
admit a constructive backward Haar-integration shelling sequence closing Nshell (Λ) plaquettes.
Ric (β) :=
Combined with the self-contained Schwinger–Dyson Riccati–Bessel bound ZN (β) ≤ ZN
Γ(νN + 1)(2/β)νN IνN (β) and e−β IνN (β) < (2πβ)−1/2 , this proves

 νN

2 Γ(νN + 1)
Nshell (Λ) d
lb
√
fΛ (β; N ) ≥ fΛ (β; N ) :=
ln β − ln
.
(5)
|P (Λ)| 2
2π
3. Exact O(1) uniform-in-β free-energy gap and non-perturbative equipartition: Taking
the thermodynamic limit |Λ| → ∞ at fixed β > 0 first (where ρdof (Λ) and Nshell (Λ)/|P (Λ)|
both converge to ρΛ
dof , differing at finite volume by 4/|P (Λ)| and hence contributing a vanishing
d Λ
finite-volume remainder |P2d
(Λ)| ln β → 0), the 2 ρdof ln β terms cancel identically between (4)
and (5). Hence for every θ ∈ (0, 1), ∆fΛ (β; θ) := lim|Λ|→∞ fΛ (β; N ) − fΛ ((1 − θ)β; N ) ≤
fΛub,∞ (β; N ) − fΛlb,∞ ((1 − θ)β; N ) = ON,θ (1) uniformly as β → ∞, and concavity of fΛ implies
⟨s(Up )⟩β ≤ ∆fΛ (β; 12 )/(β/2) = ON (β −1 ).
Proof. Part (1). We prove (3) by induction on N via the principal fibration SU(N )/SU(N − 1) ∼
=
S 2N −1 (U 7→ U eN , base VolF (SU(1)) = 1). At IN , the ⟨·, ·⟩F -orthogonal complement su(N − 1)⊥ ⊂
su(N ) consists of matrices with last column (z1 , . . . , zN −1 , iϕ)T and upper-left diagonal − Niϕ
−1 IN −1 ,
PN −1
PN −1
N
2
2
2
2
whose Frobenius norm squared is 2 j=1 |zj | + N −1 ϕ compared to j=1 |zj | + ϕ on unit S 2N −1 .
p
N
Thus the Riemannian Jacobian is 2N −1 N/(N − 1), and multiplying by Vol(S 2N −1 ) = (N2π−1)! yields
4


q
(2π)N
VolF (SU(N ))/ VolF (SU(N − 1)) = NN−1 (N
−1)! ; telescoping gives (3). For the Jacobian bound, the
eigenvalues of ad H on su(N ) are µjk = λj √
− λk (j =
̸ k, where λj are the eigenvalues√of H), obeying
1
√
|µjk /2| ≤ 2 ∥H∥F ≤ 1 whenever ∥H∥F ≤ 2 (strictly inside the injectivity radius 2π). On (0, 1],
1
1
1
1 2
2 4
y (cot y − y ) = − 3 − 45 y − 945 y − . . . has all negative Taylor coefficients and is strictly decreasing,
so cot y − y1 + 25 y ≥ y(cot 1 − 1 + 25 ) > 0 (since 1 − cot 1 = 0.357907 . . . < 0.3580 < 0.4), whence
P
2
µ
ln siny y ≥ − y5 on [0, 1]. Summing via the exact Killing trace j̸=k ( 2jk )2 = N2 ∥H∥2F proves the
second inequality of (3). Fixing a maximal spanning tree T (Ue√= IN for e ∈ T ) and restricting the
remaining |E| − |V | + 1 links to Ue = eiHe with ∥He ∥F ≤ r ≤ 2 gives ∥Up − IN ∥F ≤ LΛ r, hence
L2Λ r2
1
∥Up − IN ∥2F ≤ 2N
s(Up ) = 2N
on every plaquette; integrating over the Euclidean ball BF (r) ⊂ Rd
d/2
of volume Γ((Nπ2 +1)/2) rd and dividing by VolF (SU(N )) proves (4).
Part (2). On Z4 , the standard axial spanning tree plus the 4 axial wrap links (|V | + 3 links) shells

every remaining link ek in lexicographic order across coordinate planes, each closing an elementary
square pk whose other 3 edges are already present. On D4 (Lµ ∈ 4Z>0 ), we first shell the 3D FCC
base slice n4 = 0 from |V0 | + 2 base links (where |V0 | = 12 L1 L2 L3 ): in the 2D sub-slice n3 = 0 (a
45◦ -rotated square torus of 12 L1 L2 vertices, L1 L2 edges, and 12 L1 L2 elementary squares Qu ), fix a
spanning tree T0 plus 2 independent Polyakov-wrap edges in n1 , n2 ; the remaining 12 L1 L2 − 1 edges
of n3 = 0 are dual to a spanning tree T0∗ on the squares Qu , which stand in 1-to-1 correspondence
with the vertices u = (a, b, 1, 0) of slice n3 = 1 forming square pyramids over Qu . Adding one
vertical tree edge from each apex u ∈ {n3 = 1} to a corner of Qu and peeling leaves of T0∗ inward:
at each leaf square Qu , three boundary edges are already present, so the 3 lateral triangles over
those edges shell the remaining 3 down-edges from u, and the fourth lateral triangle then shells
the missing dual-tree edge e∗ ⊂ Qu in n3 = 0; finishing at the root of T0∗ completes all edges in
n3 = 0 and all edges between n3 = 0 and n3 = 1, after which every intra-slice edge of n3 = 1 shells
via a triangle with its shared corner in n3 = 0. Sweeping n3 = 2, . . . , L3 − 1 (each vertex has 4
down-neighbors forming a completed square in n3 − 1, so 1 tree edge shells the other 3 down-edges
and all intra-slice edges) plus 1 Polyakov n3 -wrap edge shells the entire n4 = 0 slice from |V0 | + 2
base links. Next, sweeping n4 = 1, . . . , L4 − 1, each vertex w in slice n4 has 6 down-neighbors in
slice n4 − 1 forming a connected regular octahedron of intra-slice edges; hence w’s single tree edge
down shells all 5 remaining down-edges via triangles, after which every intra-slice edge in slice n4
shells via a triangle with an apex in slice n4 − 1, and adding 1 Polyakov n4 -wrap link closes the wrap
slab identically (totalling |V | + 3 base links and Nshell = |E| − |V | − 3 shelled links, independently
verified constructively on the 44 D4 torus in test ym226.py). Dropping all unshelled plaquettes
−βs(Up ) ≤ 1) and integrating backwards k = N
(e
shell , . . . , 1 (using Haar invariance at each step and
R
−β Z (β))Nshell .
1
=
1
on
the
4
Polyakov
links)
yields
Z
Λ (β) ≤ (e
N
SU(N )4
Ric (β) self-containedly, set ϕ(U ) := 1 Re Tr U and u(β) := d ln Z (β) =
To prove ZN (β) ≤ ZN
N
N
dβ
P 2 N 2 −1
N 2 −1
⟨ϕ(U )⟩β . In an orthonormal Frobenius basis {Ta }a=1 of su(N ) (Tr(Ta Tb ) = δab , a Ta = N IN ),
2
the bi-invariant Laplacian satisfies ∆ϕ = − N N−1 ϕ while |∇ϕ(U )|2 = 4N1 2 ∥U − U ∗ ∥2F − N1 | Tr(U −


P
P
1
2
2
U ∗ )|2 ≤ 4N1 2 · 4 N
sin2 θj = N1 1 − N1 N
j=1 cos θj ≤ N (1 − ϕ(U ) ) by Cauchy–Schwarz.
R j=1
R
Integrating 0 = SU(N ) ∆(eβϕ ) dU = β (∆ϕ + β|∇ϕ|2 )eβϕ dU and using ⟨ϕ2 ⟩β = u′ (β) + u(β)2
2

yields the Riccati differential inequality u′ (β) + u(β)2 + N β−1 u(β) ≤ 1 (u(0) = 0). Meanwhile,
2νN +1
d
Ric (β) = I
′
2
uRic (β) := dβ
ln ZN
uRic = 1 identically with
νN +1 (β)/IνN (β) solves uRic + uRic +
β
R


β
2
d
β N −1 e 0 (u+uRic ) (u − uRic ) ≤ 0 with value
2νN + 1 = N 2 − 1 and uRic (0) = 0. Subtracting gives dβ
Ric (β) for all N ≥ 2
0 at β = 0, whence u(β) ≤ uRic (β) and integrating from 0 proves ZN (β) ≤ ZN
s
1
and β > 0. Substituting Poisson’s integral at t = 1 − β (νN ≥ 1 > 2 ):
 νN −1/2 

Z 2β
(β/2)νN
s νN −1/2 ds
−s 2s
−β
e IνN (β) = √
e
1−
β
2β
β
π Γ(νN + 12 ) 0
Z ∞
1
1
<√
,
e−s sνN −1/2 ds = √
2πβ
2πβ Γ(νN + 21 ) 0
5


Table 2: Certified 65-digit infinite-volume two-sided free-energy density sandwich fΛlb ≤ fΛ ≤ fΛub
and uniform-in-β O(1) gap ∆fΛhi (β; 34 ) = fΛub (β) − fΛlb ( 14 β) (Theorem 3.1) across N ∈ {2, 3, 4, 6} and
11
4
β ∈ {500, 5000}. Increasing β tenfold leaves ∆fΛhi invariant to four digits, and D4 ’s lower ρD
dof = 32
and shorter perimeter L = 3 tighten ∆fΛ by 1.508×–1.510× over Z4 .
N

β

fZlb4

fZub
4

∆fZhi4

lb
fD
4

ub
fD
4

2
2
3
3
4
4
6
6

500
5000
500
5000
500
5000
500
5000

4.773
6.500
10.448
15.053
17.075
25.710
32.193
52.340

7.962
9.689
18.828
23.433
32.555
41.189
67.727
87.871

4.228
4.228
11.151
11.151
20.678
20.677
47.664
47.661

3.282
4.469
7.183
10.349
11.739
17.675
22.132
35.984

5.371
6.558
12.668
15.834
21.865
27.800
45.356
59.204

hi
∆fD
∆fZ4 /∆fD4
4

2.803
2.803
7.391
7.391
13.699
13.699
31.563
31.560

1.508×
1.508×
1.508×
1.508×
1.509×
1.509×
1.510×
1.510×

yields (5).
p
Part (3). At r∗ = ρdof d/(2AΛ (β)) = Θ(β −1/2 ), −d ln r∗ = d2 ln β + O(1), cancelling d2 ln β in (5)
Λ (β/2)
identically. Concavity fΛ′′ (β) = −|P |−1 Varβ (SΛ ) ≤ 0 gives ⟨s(Up )⟩β = fΛ′ (β) ≤ fΛ (β)−f
.
β/2

4

Certified 4D Chessboard Large-Field Peierls Connected-Contour
Suppression
4

On 4D Z4 (Lµ ∈ 2Z>0 ), P (Λ) partitions into MclZ = 6 parallel orientation classes Pµν (|P |/|Pµν | = 6),
with plaquette edge-adjacency degree ∆Z4 = 20. On 4D D̃4 (Lµ ∈ 4Z>0 ), every fine equilateral
triangle has coordinate span (1, 1, 1, 0) (or a permutation) in integer D4 coordinates: it lies strictly
inside a unit interval along three axes and inside a single hyperplane nµ = kµ along the fourth axis, so
zero fine triangles cross any coordinate reflection hyperplane nν = k. Consequently, P (D̃4 ) partitions
disjointly into axis-aligned unit-3-cube tetrahedra T (4 triangles per tetrahedron), which split into
MclD4 = 8 site-reflection equivalence classes Tµ,σ (µ ∈ {1, 2, 3, 4}, parity σ ∈ {0, 1}, |P |/|Tµ,σ | = 32).
Each edge of T belongs to 4 axis-aligned tetrahedra, so T ’s 6 edges give exact edge-adjacency degree
4
∆D
T = 6(4 − 1) = 18 < 20 = ∆Z4 .
Theorem 4.1 (Certified 4D Chessboard Large-Field Peierls Decay and Connected-Contour Convergence). Let N ≥ 2, θ ∈ (0, 1), δLF ∈ (0, 2], and consider the thermodynamic limit of periodic 4-tori
(Lµ ∈ 4Z>0 ). Define the per-cell Chessboard Peierls rates (at βZ4 = 2N
, βD4 = gN2 ):
g2
0

0

i
1h
SU(N )
Z4
hi
γPeierls (g0 , δLF ; N, θ) := θβZ4 smin (δLF ) − 6 ∆fZ4 (βZ4 ; θ) ,
6
i

1h
SU(N )
SU(N )
D4
hi
γPeierls
(g0 , δLF ; N, θ) := θβD4 smin (δLF ) + 3 smin (δLF /3) − 32 ∆fD
(β
;
θ)
.
D
4
4
8

(6)
(7)

1. Thermodynamic-limit exponential Peierls suppression: For every fixed g0 > 0, every
4
finite subset γ ⊆ P (Z4 ) of large-field plaquettes (EγZ := {∀p ∈ γ : ∥Up − IN ∥op ≥ δLF }),
and every finite subset Γ of large-field axis-aligned tetrahedra in D4 (EΓD4 := {∀T ∈ Γ :
maxp∈T ∥Up − IN ∥op ≥ δLF }),
lim sup PΛ,βZ4 EγZ
|Λ|→∞

4


Z4
≤ exp −|γ| γPeierls
,


D4
lim sup PΛ,βD4 EΓD4 ≤ exp −|Γ| γPeierls
,

(8)

|Λ|→∞

βΛ 
where at finite volume |Λ| each exponent acquires only the vanishing correction +O d|Pln(Λ)|
.
Λ
> ln(e∆Λ )
2. Certified connected large-field contour probability decay: Whenever γPeierls
4
(ln(20e) ≤ 3.9958 on Z ; ln(18e) ≤ 3.8904 on D4 ), the probability that a fixed root cell x0

6


belongs to any connected edge-adjacent large-field cluster C(x0 ) of cardinality ≥ n0 obeys the
convergent geometric Peierls tail bound

Λ

exp −n0 (γPeierls
− ln(e∆Λ ))
.
lim sup PΛ,βΛ |C(x0 )| ≥ n0 ≤
(9)
Λ
1 − exp −(γPeierls
− ln(e∆Λ ))
|Λ|→∞
In particular, both for fixed cutoff δLF = 12 and for Balaban’s vanishing logarithmic cutoff
Λ (N ) > 0 (Table 3) such that (9)
δLF = g0 | ln g0 |, there exists an explicit certified threshold g0,LF
Λ (N ).
decays exponentially in n0 for all 0 < g0 ≤ g0,LF
Proof. Part (1). On Z4 , fix any orientation class Pµν (say P12 ): iterating site-reflection positivity [13, 9, 3] across integer hyperplanes x1 , x2 ∈ Z and link-reflection
positivity
Q
Q across half-integer
hyperplanes x3 , x4 ∈ Z + 12 gives the Chessboard bound E[ p∈γa Fp ] ≤ (E[ p∈Pa Fp ])|γa |/|Pa | for
Fp := 1{∥Up −IN ∥op ≥δLF } . On D4 , fix any class Tµ,σ (say T4,0 in even slices n4 = 2m): zero triangles cross any integer hyperplane nν = k [8], and every T ∈ T4,0 lies strictly inside [k1 , k1 +
1] × [k2 , k2 + 1] × [k3 , k3 + 1] × (2m − 1, 2m + 1); iterating
across
Q pure site-reflection
Q positivity
|Γ
|/|T
a
a | for
n1 , n2 , n3 ∈ Z and odd hyperplanes n4 ∈ 2Z + 1 yields E[ T ∈Γa FT ] ≤ (E[ T ∈Ta FT ])
FT := 1{maxp∈T ∥Up −IN ∥op ≥δLF } . On each class a, Markov’s inequality with λ = θβΛ and Theorem 2.1
4

SU(N )

SU(N )

4
(sZcell = smin (δLF ); sD
cell = smin
outside class a, gives

#!1/|Ca |

"
EΛ,β

Y

Fc

c∈Ca

SU(N )

(δLF ) + 3smin

(δLF /3)), followed by s(Up ) ≥ 0 on plaquettes


|P (Λ)|
Λ
fΛ (βΛ ) − fΛ ((1 − θ)βΛ ) .
≤ exp −θβΛ scell +
|Ca |

Choosing the largest class a∗ (|γa∗ | ≥ |γ|/MclΛ ) by pigeonhole (or generalized Hölder with pa = |γ|/|γa |
using Fcpa = Fc ) and substituting Theorem 3.1 proves (8).
Part (2). Any connected graph of n vertices rooted at x0 inside a graph of maximum
degree

(∆Λ −1)n
∆Λ
n
∆Λ admits a spanning rooted tree; the exact Raney count rn (∆Λ ) = (∆Λ −2)n+2
<
(e∆
Λ)
n−1
∆−1

1
(by Stirling’s bound (∆−1)
= (∆ − 1)(1 + ∆−2
)∆−2 < e∆) bounds the number of connected
(∆−2)∆−2
Λ

large-field contours of size n containing x0 . Summing (e∆Λ )n e−nγPeierls over n ≥ n0 proves the
marginal connected-contour Peierls decay bound (9) (note that a full Kotecký–Preiss [10] polymer
cluster expansion additionally requires constructing normalized polymer activities and absorbing
2
the incompatibility neighborhood factor ∆Λ + 1). For δLF = g0 | ln g0 |, βΛ sΛ
cell = Θ(| ln g0 | ) → +∞
dominates the O(1) gap ∆fΛhi and ln(e∆Λ ) as g0 → 0+ .

5

Discussion and Machine-Verified Reproducibility

Theorems 2.1–4.1 furnish a completely non-perturbative, all-SU(N ) large-field Peierls framework
on both 4D Z4 and 4D D4 , complementing the small-field Balaban polar-blocking stability of [6].
Notably, comparing the two lattices reveals a sharp, transparent geometric tradeoff: D4 outperforms
Z4 in 4D Bianchi halo amplification (2.00× vs. 1.80×), O(1) free-energy density gap (1.51× tighter),
4
4
and connected-contour degree (∆D
T = 18 < 20 = ∆Z4 via pure site reflections), whereas Z ’s
smaller single-class Chessboard multiplicity (|P |/|Pa | = 6 vs. |P |/|Ta | = 32) and continuum-matched
coupling βZ4 = 2βD4 yield roughly 2× larger bare convergence thresholds g0,LF at fixed δLF = 12 .
All 24 rows of Tables 1–3 are certified by the standalone zero-float 65-digit mpmath.iv script
certify ym226.py (AST-audited for zero floating-point literals or calls, using 2 sin2 ( 2(Nα−1) ) to
Λ
avoid cancellation at tiny δ, and verifying strict monotonicity below g0,LF
in logarithmic mode).
Six independent pytest checks (test ym226.py) verify the zero-float AST audit, global SU(N )
coercivity (1) and exact attainment on random SU(N ) matrices, the Killing-form Jacobian floor (3)
4
and exact VolF (SU(2)), VolF (SU(3)), the D4 tetrahedron invariants (K3D4 = 3, ∆D
T = 18), the
4
explicit constructive 4 D4 backward shelling of all 1,405 = |E| − |V | − 3 links from 131 base
7


Table 3: Certified 65-digit non-perturbative 4D Balaban large-field connected-contour Peierls
Λ,lo
Λ,hi
suppression thresholds g0,LF
(N ) (and bare couplings βLF
computed directly from the 65-digit root
3
Λ
4
enclosure of g0,LF ) at θ = 4 on Z (ln(20e) ≤ 3.9958) vs. D4 (ln(18e) ≤ 3.8904) across N ∈ {2, 3, 4, 6},
for fixed cutoff δLF = 12 (rows 1–4) and Balaban logarithmic cutoff δLF = g0 | ln g0 | (rows 5–8). The
Λ
final two columns report the certified Peierls decay margin γPeierls
− ln(e∆Λ ) at half the threshold
1 Λ
coupling g0 = 2 g0,LF .
δLF

N

1/2
1/2
1/2
1/2
g0 | ln g0 |
g0 | ln g0 |
g0 | ln g0 |
g0 | ln g0 |

2
3
4
6
2
3
4
6

4

Z ,lo
g0,LF

4

Z ,hi
βLF

D4 ,lo
g0,LF

8.718 × 10−2 5.263 × 10+2 4.548 × 10−2 9.665 × 10+2
5.578 × 10−2 1.929 × 10+3 2.652 × 10−2 4.264 × 10+3
4.119 × 10−2 4.715 × 10+3 1.887 × 10−2 1.123 × 10+4
2.699 × 10−2 1.648 × 10+4 1.201 × 10−2 4.153 × 10+4
3.230 × 10−3 3.834 × 10+5 1.684 × 10−5 7.049 × 10+9
1.249 × 10−4 3.845 × 10+8 6.257 × 10−9 7.662 × 10+16
5.199 × 10−6 2.960 × 10+11 2.987 × 10−12 4.482 × 10+23
8.724 × 10−9 1.577 × 10+17 8.130 × 10−19 9.076 × 10+36

24.66
45.43
74.01
154.96
2.10
2.42
2.89
3.93

45.30
100.35
176.04
390.37
1.96
2.50
3.10
4.36

Λ,lo
g0,LF
(δLF = 12 )

hi (β; 3 )
∆fΛ
4

48

D4 ,hi
lo
βLF
Marginlo
Z4 MarginD4

∆f hi
4
Z

hi
∆fD

4

(1.51× tighter)

36

0.100

Z4 (6 classes)

D4 (8 tet. classes)

0.087

0.075

31.6

0.056
1.51×

24

0.050

0.041
0.027

0.027

1.51×

12

0.045

0.025

0.019
0.012

1.51×

SU(N )
SU(2)

SU(3)

SU(4)

SU(6)

SU(N )
SU(2)

SU(3)

SU(4)

SU(6)

Λ,lo
(b) Large-field Peierls thresholds g0,LF

(a) Uniform O(1) free-energy gap ∆fΛhi

Figure 1: Visual summary of Tables 2–3. (a) Uniform-in-β O(1) free-energy gap ∆fΛhi (β; 34 ) across
Λ,lo
SU(2)–SU(6): D4 achieves a 1.51× tighter gap than Z4 . (b) Certified weak-coupling thresholds g0,LF
(δLF = 12 ) for exponential large-field contour convergence on 4D Z4 vs. D4 , reflecting the geometric
tradeoff between D4 ’s stronger Bianchi halo / tighter ∆f / smaller contour degree (18 < 20) and
Z4 ’s smaller single-class Chessboard multiplicity (6 vs. 32) and factor-2 bare coupling.
links, and direct recomputation of all 24 certified table inequalities. Five standalone Nat arithmetic
and combinatorial checks in Core.lean compile under Lean 4.36.0 (-DwarningAsError=true) with
literally zero axioms, verifying the integer parameters and rational cross-multiplications underlying
the coercivity boost, 4D Bianchi cell amplification (2 > 95 ), degree-of-freedom and perimeter ratios
1
4 4
4
( 11
32 < 2 , 9 < 16), Chessboard partition and shelling counts (765 on 4 Z , 1,405 on 4 D4 , 18 < 20),
and fibration exponents (the Lie-group, analytic, and Chessboard proofs themselves are carried out
in the text and verified numerically in test ym226.py).

References
[1] Tadeusz Balaban. Large field renormalization. I. The basic step of the R operation. Communications in Mathematical Physics, 122(2):175–202, 1989.
[2] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds for
the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.

8


[3] Marek Biskup. Reflection positivity and phase transitions in lattice spin models. Methods of
Contemporary Mathematical Statistical Physics, 1970:1–86, 2009.
[4] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer, New
York, 3rd edition, 1999.
[5] Jonathan Dimock. The renormalization group according to Balaban – II. Large fields. Journal
of Mathematical Physics, 54(9):092301, 2013.
[6] Lluı́s Eriksson. Exact all-SU(N ) scale-matched (b = 2) Balaban polar blocking on fourdimensional D4 vs. Z4 : Sharp unitary polar-angle contraction, constructive Van Kampen
curvature envelopes, and multi-scale inductive small-field stability. AI Research Repository,
2026. ARR-2026-4HYBT2R9SQ9AJRYP.
[7] Lluı́s Eriksson. Exact all-SU(N ) Schwinger–Dyson Riccati–Bessel bounds, edge-peeling LNp
character-positivity collapse, and certified non-perturbative Osterwalder–Seiler area-law and
glueball mass-gap envelopes on four-dimensional D4 vs. Z4 . AI Research Repository, 2026.
ARR-2026-307BYMDH4J9TJVTH.
[8] Lluı́s Eriksson. Exact all-SU(N ) W (F4 ) Osterwalder–Schrader reflection-positivity dichotomy,
self-adjoint slab transfer matrix, and certified non-perturbative k-string binding, Casimirscaling, and Sine-law envelopes on four-dimensional D4 vs. Z4 . AI Research Repository, 2026.
ARR-2026-5CZBRCBAWK9MBSZ3.
[9] Jürg Fröhlich, Robert Israel, Elliott H. Lieb, and Barry Simon. Phase transitions and reflection
positivity. I. General theory and long range lattice models. Communications in Mathematical
Physics, 62(1):1–34, 1978.
[10] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[11] Ian G. Macdonald. The volume of a compact Lie group. Inventiones Mathematicae, 56(2):93–95,
1980.
[12] M. S. Marinov. Invariant volumes of compact groups. Journal of Physics A: Mathematical and
General, 13(11):3357–3366, 1980.
[13] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.

9
