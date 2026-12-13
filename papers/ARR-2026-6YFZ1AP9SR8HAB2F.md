# Exact All-SU(N) Determinant-Constrained Plaquette Action Floors, Non-Abelian 3-Simplex and 3-Octahedron Bianchi-Star Peierls Coercivity (17/7 vs. 9/5), and Fernandez-Procacci Clique-Cover Large-Field Polymer Thresholds on Four-Dimensional D4 vs. Z4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6YFZ1AP9SR8HAB2F/](https://airr.science/papers/ARR-2026-6YFZ1AP9SR8HAB2F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6YFZ1AP9SR8HAB2F/ARR-2026-6YFZ1AP9SR8HAB2F-v1.pdf](https://airr.science/papers/ARR-2026-6YFZ1AP9SR8HAB2F/ARR-2026-6YFZ1AP9SR8HAB2F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6YFZ1AP9SR8HAB2F` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, SU(N) lattice gauge theory, Peierls bound, large-field stability, Bianchi identity, Kotecky-Preiss, Fernandez-Procacci, D4 root lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266yfz1ap9sr8hab2f.v1](https://n2t.net/ark:/77985/a1arr20266yfz1ap9sr8hab2f.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Determinant-Constrained Plaquette Action Floors, Non-Abelian 3-Simplex and 3-Octahedron Bianchi-Star Peierls Coercivity (17/7 vs. 9/5), and Fernandez-Procacci Clique-Cover Large-Field Polymer Thresholds on Four-Dimensional D4 vs. Z4. AIRR.SCIENCE, ARR-2026-6YFZ1AP9SR8HAB2F (v1). https://airr.science/papers/ARR-2026-6YFZ1AP9SR8HAB2F/

```bibtex
@article{arr_2026_6yfz1ap9sr8hab2f,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Determinant-Constrained Plaquette Action Floors, Non-Abelian 3-Simplex and 3-Octahedron Bianchi-Star Peierls Coercivity (17/7 vs. 9/5), and Fernandez-Procacci Clique-Cover Large-Field Polymer Thresholds on Four-Dimensional D4 vs. Z4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6YFZ1AP9SR8HAB2F (v1)},
  url     = {https://airr.science/papers/ARR-2026-6YFZ1AP9SR8HAB2F/},
}
```

## Abstract

We establish three self-contained, non-Abelian, all-SU(N) (N >= 2) large-field stability theorems for four-dimensional lattice Yang-Mills theory, comparing the four-dimensional root lattice D4 against hypercubic Z4. First, we determine the exact determinant-constrained single-plaquette Wilson action floor E_min^{SU(N)}(delta) = delta^2/2 + (N-1)(1 - cos(2 arcsin(delta/2)/(N-1))) over all U in SU(N) with ||U - I_N||_op >= delta in (0, 2], proving global strict convexity (d^2 E_min/d delta^2 >= N/(N-1)), the exact sharp quadratic lower bound E_min^{SU(N)}(delta) >= (N/(2(N-1))) delta^2 (strict for N >= 3; 2x the naive U(N) bound for SU(2) and 1.50x-2.00x for SU(3)), and an exact uniqueness dichotomy with a 1-parameter flat degeneracy uniquely at (N, delta) = (3, 2). Second, we prove that every elementary triangle p_0 in 4D D4 is simultaneously bounded by 3 regular tetrahedra (9 complementary triangles) and 3 regular octahedra (21 complementary triangles) whose 30 complementary faces are 100% pairwise disjoint, verify explicit 3-lasso and 7-lasso non-Abelian Bianchi identities identically in the free group on directed edges, and apply Jensen's inequality to E_min^{SU(N)} to obtain exact nonlinear multi-plaquette Peierls floors elevating the 4D Bianchi-star multiplier from 9/5 = 1.80 (Z4 4-cube star, 21 squares) to 2.00 (D4 3-tetrahedron star, 10 triangles) and 17/7 ~= 2.429 (D4 3+3 star, 31 triangles; 85/63 ~= 1.349x Z4). Third, we construct the exact star-overlap conflict graphs and disjoint clique covers for abstract hard-core large-field defect gases and 4D Balaban b=2 blocks, certifying Kotecky-Preiss, Dobrushin, and Fernandez-Procacci clique-cover convergence thresholds in 32-digit outward-rounded interval arithmetic: despite its smaller raw multiplier (2 vs 17/7), the compact D4 3-tetrahedron star cuts the conflict degree nearly threefold (Delta = 54 vs 160 on Z4 and 354 on D4 3+3), reducing the certified critical coupling beta_LF^FP universally for all N >= 2 and delta in (0, 2] (by 26.5% vs Z4 and 12.7% vs D4 3+3 at SU(3), delta = 1/2, and by 30.2% [1.433x] at block level under singleton-clique FP vs Moore B_2(Z4), while reporting both raw-beta and continuum-matched g_0^2 normalizations). All 24 table rows pass zero-float certification, 4/4 tests, and five literally zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-6YFZ1AP9SR8HAB2F v1 [Mathematical Physics] 5 Dec 2026

EXACT ALL-SU(N ) DETERMINANT-CONSTRAINED PLAQUETTE ACTION
FLOORS, NON-ABELIAN 3-SIMPLEX AND 3-OCTAHEDRON BIANCHI-STAR
9
PEIERLS COERCIVITY ( 17
7 VS. 5 ), AND FERNÁNDEZ–PROCACCI
CLIQUE-COVER LARGE-FIELD POLYMER THRESHOLDS ON
FOUR-DIMENSIONAL D4 VS. Z4
LLUIS ERIKSSON
Abstract. We establish three self-contained, non-Abelian, all-SU(N ) (N ≥ 2) large-field Peierls
and polymer-convergence theorems for four-dimensional lattice Yang–Mills theory, comparing the
root lattice D4 against hypercubic Z4 . First, we determine the exact determinant-constrained single
2
SU(N )
plaquette Wilson action floor Emin (δ) = δ2 + (N − 1) 1 − cos 2 arcsin(δ/2)
over all U ∈ SU(N )
N −1
SU(N ) ′′

with ∥U − IN ∥op ≥ δ ∈ (0, 2], proving global strict convexity (Emin

) (δ) ≥ NN−1 , the sharp global

2
SU(N )
quadratic floor Emin (δ) ≥ 2(NN−1) δ 2 (2× the naive U(N ) bound δ2

for SU(2) and 1.50×–2.00×
for SU(3)), and a uniqueness dichotomy with a 1-parameter flat family uniquely at (N, δ) = (3, 2).
Second, we prove that every elementary triangle p0 in 4D D4 is simultaneously bounded by 3 regular
tetrahedra (9 complementary triangles) and 3 regular octahedra (21 complementary triangles) whose
30 complementary faces are 100% pairwise disjoint; verifying explicit 3-lasso and 7-lasso non-Abelian
Bianchi identities identically in the free group on directed edges and applying Jensen’s inequality to
SU(N )
Emin yields exact nonlinear multi-plaquette Peierls floors elevating the 4D Bianchi-star multiplier
from 95 = 1.80 (Z4 4-cube star, 21 squares) to 2 (D4 3-tetrahedron star, 10 triangles) and 17
≈ 2.429
7
85
(D4 3+3 star, 31 triangles; 63
≈ 1.349× Z4 ). Third, constructing exact star-overlap conflict graphs
and disjoint clique covers for hard-core large-field defect gases and 4D Balaban b = 2 blocks, we
certify Kotecký–Preiss, Dobrushin, and Fernández–Procacci thresholds in 32-digit outward-rounded
interval arithmetic: despite its smaller raw multiplier (2 vs. 17
), the compact D4 3-tetrahedron star
7
cuts the conflict degree nearly threefold (∆ = 54 vs. 160 on Z4 and 354 on D4 3+3), lowering the
FP
by 26.5% relative to Z4 and 12.5% relative to D4 3+3 (with both
certified critical coupling βLF
fixed-β and continuum-matched g02 normalizations reported explicitly). All 24 rows pass zero-float
certification, 4/4 tests, and five zero-axiom Lean 4.36.0 theorems.

1. Introduction
In Balaban’s multiscale renormalization-group (RG) construction of four-dimensional nonAbelian lattice gauge theories [1, 2, 3, 5], controlling the functional integral at each RG scale splits
into a small-field region (governed by covariant fluctuation-operator coercivity [8] and axial-toLandau gauge fixing inside the first Gribov horizon [7]) and a complementary large-field region
where at least one elementary plaquette holonomy Up ∈ SU(N ) deviates from the identity by
∥Up − IN ∥op ≥ δ. Suppressing large-field configurations requires two sharp, fully non-Abelian
inputs:
(1) a tight lower bound on the Wilson lattice action [11] SW (U ) := Re Tr(IN − U ) enforced
by the defect ∥Up0 − IN ∥op ≥ δ together with the non-Abelian lattice Bianchi identities on
surrounding 3-cells; and
(2) a tight cluster-expansion convergence criterion (Kotecký–Preiss [10], Dobrushin [6], or
Fernández–Procacci [9]) balancing that Peierls action penalty against the combinatorial
conflict degree ∆ of overlapping defect stars or Balaban blocks.
Date: December 5, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1


2

LLUIS ERIKSSON

In this paper we derive sharp, exact, all-SU(N ) (N ≥ 2) solutions to both problems and compare
the four-dimensional root lattice D4 [4] against the standard hypercubic lattice Z4 :
• Exact SU(N ) Determinant-Constrained Plaquette Floor (Theorem 2.1): We deSU(N )
termine the exact global minimum Emin (δ) of SW (U ) subject to U ∈ SU(N ) and ∥U −
SU(N )
IN ∥op ≥ δ ∈ (0, 2], prove its global strict convexity (Emin )′′ (δ) ≥ NN−1 in three lines,
deduce the sharp global quadratic lower bound 2(NN−1) δ 2 , and classify all global minimizers
(revealing a 1-parameter flat degeneracy uniquely at (N, δ) = (3, 2)).
• Exact D4 3+3 Tetrahedron–Octahedron Non-Abelian Bianchi Star (Theorem 3.1): We prove that every elementary triangle p0 in 4D D4 sits simultaneously in
3 regular 3-simplices (9 complementary triangles) and 3 regular 3-octahedra (21 complementary triangles) with 30 pairwise disjoint complementary faces. Proving exact 3-lasso
and 7-lasso non-Abelian Bianchi identities identically in the free group on directed lattice
SU(N )
edges and applying Jensen’s inequality to the strictly convex function Emin yields exact
nonlinear multi-plaquette Peierls floors raising the 4D Bianchi-star multiplier from 59 (Z4
85
4
4-cube star) to 2 (D4 3-tetrahedron star) and 17
7 (D4 3+3 star; 63 ≈ 1.349× Z ).
• Exact Conflict Graphs, Clique-Cover Fernández–Procacci Thresholds, and
Action–Entropy Trade-Off (Theorem 4.1): Computing exact star-overlap conflict
graphs and disjoint clique covers for all three 4D stars (as well as 4D Balaban b = 2 blocks),
we prove that despite its smaller raw multiplier (2 vs. 17
7 ), the compact D4 3-tetrahedron
4
star (| Star | = 10, ∆ = 54) beats both Z (| Star | = 21, ∆ = 160) and D4 3+3 (| Star | = 31,
FP , cutting β FP by 26.5% vs. Z4 and
∆ = 354) in certified large-field critical coupling βLF
LF
12.5% vs. D4 3+3.
Remark 1.1 (Epistemic Scope). Theorems 2.1 and 3.1 are exact, deterministic, non-perturbative
inequalities holding for every gauge group SU(N ) (N ≥ 2), every defect threshold δ ∈ (0, 2], and
every lattice gauge configuration U . Theorem 4.1 certifies exact cluster-expansion convergence
thresholds for the abstract hard-core polymer gas on the star-overlap incompatibility graph Gstar
and on the 4D Balaban b = 2 block-adjacency graph under single-star Peierls activity bounds
β SU(N )
Estar (δ)). We explicitly separate fixed-β comparisons from continuum-matched
|z(γ)| ≤ exp(− N
bare-coupling comparisons (βD4 = 12 βZ4 at unit spacing [8]) in Section 5. We make no claims
regarding full multi-scale Balaban large-field entropy integrals over connected multi-block polymers,
RG iteration across scales, or the continuum Yang–Mills mass gap.
2. Exact All-SU(N ) Determinant-Constrained Plaquette Action Floor
P
For U ∈ SU(N ) (N ≥ 2), denote its eigenvalues by eiθ1 , . . . , eiθN with θj ∈ (−π, π] and N
j=1 θj ∈
2πZ. The single-plaquette Wilson action and spectral defect norm are
SW (U ) := Re Tr(IN − U ) =

N
X
j=1

(1 − cos θj ),

∥U − IN ∥op = max |eiθj − 1| = max 2 sin(θj /2) .
1≤j≤N

1≤j≤N

In U(N ), constraining a single eigenvalue to satisfy |eiθ1 − 1| ≥ δ ∈ (0, 2] yields the naive floor
2
SW (U ) ≥ 1 − cos θ∗ = δ2 (where θ∗ := 2 arcsin(δ/2) ∈ (0, π]), attained by diag(eiθ∗ , 1, . . . , 1) ∈
/
SU(N ). Enforcing det U = 1 strictly elevates this floor for every N ≥ 2 and every δ ∈ (0, 2].
Theorem 2.1 (Exact All-SU(N ) Determinant-Constrained Plaquette Action Floor). For every
integer N ≥ 2 and every δ ∈ (0, 2], set θ∗ := 2 arcsin(δ/2) ∈ (0, π] and define


2 arcsin(δ/2)
δ2
SU(N )
Emin (δ) :=
+ (N − 1) 1 − cos
.
(1)
2
N −1
Then:


ALL-SU(N) PEIERLS FLOORS AND 3+3 BIANCHI STARS ON 4D D4 VS Z4

(1) Exact global minimum:

SU(N )
min SW (U ) : U ∈ SU(N ), ∥U − IN ∥op ≥ δ = Emin (δ).

3

(2)

For (N, δ) ̸= (3, 2), the global minimum is attained uniquely (up to unitary conjugation and
U 7→ U † ) by

U∗ = diag eiθ∗ , e−iθ∗ /(N −1) , . . . , e−iθ∗ /(N −1) ∈ SU(N ).
Uniquely at (N, δ) = (3, 2), the minimizers form an exact 1-parameter flat family Uϕ =
diag(−1, eiϕ , −e−iϕ ) (ϕ ∈ [−π, π]) on which SW (Uϕ ) ≡ 4 = 2 · (δ 2 /2).
SU(N )
(2) Global strict convexity and sharp quadratic floor: On δ ∈ (0, 2), Emin is smooth
and satisfies
d2 SU(N )
N
Emin (δ) ≥
> 0,
2
dδ
N −1

SU(N )

Emin

(δ) ≥

N
δ2,
2(N − 1)

(3)

SU(2)

with equality identically for N = 2 (Emin (δ) ≡ δ 2 ) and strict inequality for every N ≥ 3
and every δ ∈ (0, 2].
Proof. Part (1). By unitary invariance and conjugation (U 7→ U † , preserving det U = 1, SW (U ),
and ∥U − IN ∥op ), we may P
assume θ1 ∈ [θ∗ , π]. Fix θ1 ∈ [θ∗ , π], set m := N − 1 ≥ 1, and
minimize FP
(ϕ1 , . . . , ϕm ) := m
i=1 (1 − cos ϕi ) over the compact torus Tm (θ1 ) := {(ϕ1 , . . . , ϕm ) ∈
ϕ
≡
−θ
(mod
2π)}. If m = 1 (N = 2), then ϕ1 ≡ −θ1 (mod 2π) is unique and
[−π, π]m : m
i
1
i=1
SW (U ) = 2(1 − cos θ1 ).
Now suppose m ≥ 2 and let ϕ∗ ∈ Tm (θ1 ) be a global minimizer. For any distinct pair i ̸= j, let
s := ϕ∗i + ϕ∗j . Holding s (mod 2π) fixed, the exact identity

s

s
cos ϕi −
(1 − cos ϕi ) + 1 − cos(s − ϕi ) = 2 − 2 cos
2
2
shows that whenever cos(s/2) ̸= 0, replacing (ϕ∗i , ϕ∗j ) by the equal pair (ϕ̃, ϕ̃) where ϕ̃ = 2s if
if cos(s/2) < 0 preserves ϕ̃ + ϕ̃ ≡ s (mod 2π) and strictly decreases the
cos(s/2) > 0 and ϕ̃ = s+2π
2
sum to 2 − 2| cos(s/2)| unless already ϕ∗i ≡ ϕ∗j ≡ ϕ̃ (mod 2π). Two cases remain:
• Case A: No pair satisfies ϕ∗i + ϕ∗j ≡ π (mod 2π). Then ϕ∗1 ≡ · · · ≡ ϕ∗m ≡ ϕ (mod 2π) with
+2πk
mϕ ≡ −θ1 (mod 2π), so ϕ = −θ1m
for some k ∈ Z. Minimizing 1 − cos ϕ selects the
representative closest to 0: for θ1 ∈ (0, π) this is uniquely k = 0 (ϕ = −θ1 /m), while at the
endpoint θ1 = π (δ = 2) k = 0 (ϕ = −π/m) and k = 1 (ϕ = +π/m) tie and correspond to
U∗ and U∗† (equivalent under U 7→ U † ), giving F (ϕ∗ ) = m(1 − cos(θ1 /m)).
• Case B: Some pair satisfies ϕ∗i +ϕ∗j ≡ π (mod 2π), contributing (1−cos ϕ∗i )+(1−cos ϕ∗j ) = 2.
If m = 2 (N = 3), then θ1 ≡ −(ϕ∗1 + ϕ∗2 ) ≡ π (mod 2π), forcing θ1 = π and SW = 2 + 2 = 4;
for δ < 2 this is strictly suboptimal since Eeq (θ∗ , 3) < 4, while at δ = 2 every (ϕ1 , π − ϕ1 )
SU(3)
attains SW = 4 = Emin (2). If m ≥ 3 (N ≥ 4), then F (ϕ∗ ) ≥ 2, whereas the Case-A
candidate achieves


θ1
π
π2
π2
π2
m 1 − cos
≤ m 1 − cos
<m·
=
≤
< 2,
m
m
2m2
2m
6
so Case B is strictly suboptimal for all m ≥ 3.
Finally, Eeq (θ1 , N ) := (1 − cos θ1 ) + (N − 1)(1 − cos(θ1 /(N − 1))) has derivative sin θ1 + sin(θ1 /(N −
1)) > 0 on (0, π), so minimizing over θ1 ∈ [θ∗ , π] uniquely selects θ1 = θ∗ = 2 arcsin(δ/2), proving (2)
and the exact uniqueness dichotomy.
2
SU(2)
Part (2). For N = 2, Emin (δ) = δ2 + (1 − cos θ∗ ) = δ 2 , giving equality in (3). For N ≥ 3, write
1
θ(δ) = 2 arcsin(δ/2) ∈ (0, π) and gN (θ) := (N − 1)(1 − cos(θ/(N − 1))). Since dθ
dδ = cos(θ/2) > 1 and


4

LLUIS ERIKSSON

Table 1. Outward-rounded 32-digit mpmath.iv certification of Theorem 2.1 across
2
N ∈ {2, 3, 4, 8, 16} and δ ∈ { 12 , 1, 2}: naive U(N ) floor δ2 , sharp quadratic floor

SU(N )
N
2
(δ), boost ratio over
2(N −1) δ , exact determinant-constrained SU(N ) floor Emin
N
U(N ), and exact global convexity floor N −1 .
2

Row

Group

δ

U(N ) δ2

Quad. LB 2(NN−1) δ 2

1
2
3
4
5
6
7
8

SU(2)
SU(2)
SU(3)
SU(3)
SU(3)
SU(4)
SU(8)
SU(16)

1/2
1
1/2
1
2
1
1
1

1/8
1/2
1/8
1/2
2
1/2
1/2
1/2

1/4
1
3/16
3/4
3
2/3
4/7
8/15

d2 θ
= 2 sin(θ/2)
> 0, while 0 < N θ−1 ≤ 2θ < π2
dδ 2
cos3 (θ/2)

SU(N )

Emin

(δ)

0.25000000
1.00000000
0.18850833
0.76794919
4.00000000
0.68092214
0.57818422
0.53653925

Ratio vs. U(N )

′′
inf Emin

2.00000×
2.00000×
1.50807×
1.53590×
2.00000×
1.36184×
1.15637×
1.07308×

2
2
3/2
3/2
3/2
4/3
8/7
16/15

implies cos N θ−1 ≥ cos 2θ > 0 and sin N θ−1 > 0, the

chain rule gives
d2 SU(N )
cos(θ/(N − 1))
sin(θ/(N − 1)) sin(θ/2)
1
N
Emin (δ) = 1 +
+
>1+
=
.
2
2
3
dδ
(N − 1) cos (θ/2)
2 cos (θ/2)
N −1
N −1
SU(N )

′ (0) = 0) yields E
Integrating twice from δ = 0 (where Emin (0) = Emin
min
(extending by continuity to δ = 2).

(δ) > 2(NN−1) δ 2 on (0, 2]
□

3. Non-Abelian 3-Simplex and 3-Octahedron Bianchi-Star Peierls Coercivity on 4D
D4 vs. Z4
P
Recall that four-dimensional D4 = {x ∈ Z4 : 3µ=0 xµ ≡ 0 (mod 2)} has 24 nearest-neighbor
root vectors Φ(D4 ) = {±eµ ± eν : 0 ≤ µ < ν ≤ 3} (∥r∥22 = 2) and 24 next-nearest-neighbor
vectors Φ4 (D4 ) = {±2eµ } ∪ {(±1, ±1, ±1, ±1)} (∥a∥22 = 4) [4]. An elementary plaquette of D4
is an equilateral triangle p0 = (u, v, w) whose three edge differences lie in Φ(D4 ) (equivalently,
(v − u) · (w − u) = 1). By W (F4 )-transitivity on triangles, take p0 = (0, r1 , r2 ) with r1 = (1, 1, 0, 0)
and r2 = (1, 0, 1, 0).
Theorem 3.1 (Exact D4 3+3 Tetrahedron–Octahedron Non-Abelian Bianchi-Star Peierls Floors).
Let U be any SU(N ) (N ≥ 2) lattice gauge field on 4D D4 or Z4 , and suppose an elementary
plaquette p0 satisfies ∥Up0 − IN ∥op ≥ δ ∈ (0, 2].
(1) Exact D4 3+3 pairwise-disjoint 3-cell decomposition: On 4D D4 , the triangle p0 =
(0, r1 , r2 ) belongs simultaneously to:
• exactly 3 regular 3-simplices (tetrahedra) Tv = (0, r1 , r2 , v) with v ∈ {(1, 0, 0, −1),
(1, 0, 0, 1), (0, 1, 1, 0)}, contributing 3 × 3 = 9 complementary triangular faces; and
• exactly 3 regular 3-octahedra (cross-polytopes) Oa with antipodal pairs (0, a), (r1 , b),
(r2 , c) (b = a − r1 , c = a − r2 ) for a ∈ {(1, 1, 1, −1), (1, 1, 1, 1), (2, 0, 0, 0)}, contributing
3 × 7 = 21 complementary triangular faces.
All 9+21 = 30 complementary faces are pairwise distinct and disjoint from {p0 }, forming the
compact 3-tetrahedron star Startet (p0 ) (| Startet | = 10) inside the full 3+3 star Star3+3 (p0 )
(| Star3+3 | = 31). On 4D Z4 , a square p0 belongs to 4 3-cubes with 4 × 5 = 20 pairwise
disjoint complementary squares, forming Starcube (p0 ) (| Starcube | = 21).
(2) Exact non-Abelian free-group Bianchi lasso identities: For every Tv (3 faces), every
Oa (7 faces), and every Z4 3-cube (5 faces), Up0 equals identically an explicit ordered product


ALL-SU(N) PEIERLS FLOORS AND 3+3 BIANCHI STARS ON 4D D4 VS Z4

5

eq = Wj Uq±1 W −1 (KC ∈ {4, 8, 6}) whose edge
of KC − 1 parallel-transported conjugates U
j
j
j
word reduces identically to ∂p0 in the free group on directed edges.
(3) Exact all-SU(N ) nonlinear multi-plaquette Peierls floors:
 
X
9
N
SU(N )
SU(N )
SU(N ) δ
≥
δ2,
(4)
SW (Up ) ≥ EZ4
(δ) := Emin (δ) + 20 Emin
5
5 2(N − 1)
p∈Starcube (p0 )
 
X
N
SU(N )
SU(N )
SU(N ) δ
≥2
SW (Up ) ≥ ED4 ,tet (δ) := Emin (δ) + 9 Emin
δ2,
(5)
3
2(N − 1)
p∈Startet (p0 )
 
 
X
SU(N )
SU(N )
SU(N ) δ
SU(N ) δ
SW (Up ) ≥ ED4 ,3+3 (δ) := Emin (δ) + 9 Emin
+ 21 Emin
3
7
p∈Star3+3 (p0 )

≥

N
17
δ2.
7 2(N − 1)

(6)

In particular, Star3+3 (p0 ) elevates the asymptotic 4D Bianchi-star Peierls multiplier from
9
17
85
4
5 = 1.80 on Z to 7 ≈ 2.429 on D4 (exact ratio 63 ≈ 1.3492×).
Proof. Part (1). A fourth vertex v ∈ D4 forms a regular tetrahedron with (0,P
r1 , r2 ) iff v ∈ Φ(D4 )
and v · r1 = v · r2 = 1, i.e. v0 + v1 = 1 and v0 + v2 = 1. Since |vµ | ≤ 1 and
vµ2 = 2: if v0 = 1,
then v1 = v2 = 0 and v3 = ±1, giving (1, 0, 0, ±1); if v0 = 0, then v1 = v2 = 1 and v3 = 0,
giving (0, 1, 1, 0); v0 = −1 is impossible. Because these three vertices are distinct, their 3 × 3 = 9
complementary triangular faces (each containing v) are pairwise disjoint.
For a regular 3-octahedron with antipodal pairs (0, a), (r1 , b), (r2 , c), edge adjacency to 0, r1 , r2
forces a ∈ Φ4 (D4 ), a − r1 ∈ Φ(D4 ), a − r2 ∈ Φ(D4 ), hence a · r1 = a · r2 = 2, i.e. a0 + a1 = 2
and a0 + a2 = 2. Checking Φ4 (D4 ) yields exactly three solutions: a = (2, 0, 0, 0) (with b =
(1, −1, 0, 0), c = (1, 0, −1, 0)) and a = (1, 1, 1, ±1) (with b = (0, 0, 1, ±1), c = (0, 1, 0, ±1)). Direct
verification confirms all 12 non-antipodal differences of {0, r1 , r2 , a, b, c} belong to Φ(D4 ). Moreover,
for each octahedron, none of its three new vertices {a, b, c} coincides with any tetrahedral apex
v ∈ {(1, 0, 0, ±1), (0, 1, 1, 0)} or with the new vertices {a′ , b′ , c′ } of either other octahedron (the
3 + 9 = 12 external vertices across all 6 three-cells are mutually distinct!), so every complementary
face contains at least one vertex unique to its 3-cell. Hence all 9 + 21 = 30 complementary triangles
are 100% pairwise disjoint. On Z4 , the 4 three-cubes along ±e2 , ±e3 similarly have 4 × 5 = 20
disjoint complementary squares.
−1 and a closed face holonomy by
Part (2). Denote directed link transport by Ux,y = Uy,x
U[x1 ,...,xr ] := Ux1 ,x2 · · · Uxr ,x1 . On each tetrahedron Tv = (0, r1 , r2 , v), the 3-lasso identity

U[0,r1 ,r2 ] = U[0,r1 ,v] U0,v U[v,r1 ,r2 ] Uv,0 U[0,v,r2 ]
cancels every internal edge identically in the free group on directed edges. On each octahedron
Oa with antipodal pairs (0, a), (r1 , b), (r2 , c), writing Wx,y := U0,x Ux,y for parallel transport along
0 → x → y, the 7-lasso product


−1
−1
U[0,r1 ,r2 ] = U[0,r1 ,c] U0,c U[c,r1 ,a] Uc,0 Wc,a U[a,r1 ,r2 ] Wc,a
Wc,a U[a,r2 ,b] Wc,a

× U0,c U[c,a,b] Uc,0 U[0,c,b] U[0,b,r2 ]
visits all 7 complementary faces once and telescopes edge-by-edge in the free group directly to
U0,r1 Ur1 ,r2 Ur2 ,0 = U[0,r1 ,r2 ] . Likewise, on each Z4 3-cube shifted by s ∈ {±e2 , ±e3 } (writing x′ :=
x + s), the 5-lasso product


U[0,e0 ,e01 ,e1 ] = U[0,e0 ,e′0 ,0′ ] W0′ ,e′0 U[e′0 ,e0 ,e01 ,e′01 ] W0−1
U0,0′ U[0′ ,e′0 ,e′01 ,e′1 ] U0′ ,0
′ ,e′
0

−1
′
′
′
× W0′ ,e1 U[e1 ,e01 ,e01 ,e1 ] W0′ ,e′ U[0,0′ ,e′1 ,e1 ]
1

reduces identically in the free group to U[0,e0 ,e01 ,e1 ] .


6

LLUIS ERIKSSON

Table 2. Outward-rounded 32-digit mpmath.iv certification of Theorem 3.1 across
4D Z4 4-cube, D4 3-tetrahedron, and D4 3+3 tet+oct Bianchi stars for SU(2), SU(3),
and SU(8) at δ ∈ { 12 , 1}: star size | Star |, asymptotic multiplier M , quadratic floor
SU(N )

M 2(NN−1) δ 2 , exact nonlinear floor Estar
4-cube.

(δ), and certified nonlinear gain over Z4

Row

4D Bianchi Star

| Star |

Mult. M

Group

δ

Quad. LB

1
2
3
4
5
6
7
8

Z4 4-cube
D4 3-tetrahedron
D4 3+3 tet+oct
Z4 4-cube
D4 3-tetrahedron
D4 3+3 tet+oct
D4 3+3 tet+oct
D4 3+3 tet+oct

21
10
31
21
10
31
31
31

9/5
2
17/7
9/5
2
17/7
17/7
17/7

SU(2)
SU(2)
SU(2)
SU(3)
SU(3)
SU(3)
SU(3)
SU(8)

1/2
1/2
1/2
1/2
1/2
1/2
1
1

0.450000
0.500000
0.607143
0.337500
0.375000
0.455357
1.821429
1.387755

SU(N )

Exact Estar

(δ) (Gain vs. Z4 )

0.45000000 (1.0000×)
0.50000000 (1.1111×)
0.60714286 (1.3492×)
0.33853962 (1.0000×)
0.37611721 (1.1110×)
0.45648290 (1.3484×)
1.84127543 (1.3455×)
1.39521949 (1.3474×)

Part (3). By unitary invariance (∥W U W −1 − IN ∥op = ∥U − IN ∥op ) and the telescoping subadditivity ∥AB − IN ∥op ≤ ∥A − IN ∥op + ∥B − IN ∥op on SU(N ), every KC -face 3-cell C in Part (2)
enforces
X
δ ≤ ∥Up0 − IN ∥op ≤
∥Uq − IN ∥op .
q∈∂C\{p0 }
SU(N )
Because Emin is non-decreasing and strictly convex on [0, 2] (Theorem 2.1(2)), Theorem 2.1(1)

and Jensen’s inequality yield
X
X
SW (Uq ) ≥
q∈∂C\{p0 }


SU(N )
SU(N )
Emin ∥Uq − IN ∥op ≥ (KC − 1) Emin

q∈∂C\{p0 }


δ
KC − 1


.

SU(N )

Summing SW (Up0 ) ≥ Emin (δ) with the pairwise-disjoint 3-cells of Starcube (p0 ) (4 cubes, KC −
1 = 5), Startet (p0 ) (3 tetrahedra, KC − 1 = 3), and Star3+3 (p0 ) (3 tetrahedra + 3 octahedra,
SU(N )
KC − 1 ∈ {3, 7}) proves (4)–(6), and substituting Emin (x) ≥ 2(NN−1) x2 yields the multipliers
□
1 + 54 = 59 , 1 + 33 = 2, and 1 + 33 + 37 = 17
7 .
4. Conflict Graphs, Fernández–Procacci Clique-Cover Thresholds, and the
Compact-Star Dominance Theorem
Consider an abstract hard-core polymer gas on a countable vertex-transitive incompatibility
graph G = (V, ̸⊥) of conflict degree ∆ := |N (γ)| (where N (γ) := {γ ′ ̸= γ : γ ′ ̸⊥ γ} and closed
neighborhood Γ(γ) := {γ} ∪ N (γ) has size ∆ + 1), with uniform activity bound |z(γ)| ≤ e−α . Recall
the three classic sufficient conditions for absolute convergence of the cluster expansion (Mayer series
for ln Ξ):
• Kotecký–Preiss [10]: ∃a > 0 with (∆ + 1)e−α ea ≤ a, optimal at a = 1:
α ≥ αKP (∆) := 1 + ln(∆ + 1).
1
• Dobrushin [6]: ∃µ > 0 with e−α (1 + µ)∆+1 ≤ µ, optimal at µ = ∆
:


1
α ≥ αDob (∆) := ln(∆ + 1) + ∆ ln 1 +
.
∆

P |I|
• Fernández–Procacci [9]: ∃µ > 0 with e−α ΞΓ(γ) (µ) ≤ µ, where ΞΓ(γ) (µ) :=
Iµ
(summed over independent sets I ⊆ Γ(γ)) is the independent-set polynomial of Γ(γ).


ALL-SU(N) PEIERLS FLOORS AND 3+3 BIANCHI STARS ON 4D D4 VS Z4

7

For each 4D Bianchi-star type in Theorem 3.1, define the star-overlap conflict graph Gstar on
elementary plaquettes P by p ̸⊥ p′ ⇐⇒ Star(p) ∩ Star(p′ ) ̸= ∅. Because the relation q ∈ Star(p) is
symmetric (q ∈ Star(p) ⇐⇒ p ∈ Star(q), as both express that p = q or p, q share a 3-cell of the star
family), every plaquette q ∈ Star(p0 ) induces a clique Cq := {p′ ̸= p0 : q ∈ Star(p′ )} = Star(q)\{p0 }
inside N (p0 ), since any two p′1 , p′2 ∈ Cq satisfy q ∈ Star(p′1 )∩Star(p′2 ) and are mutually incompatible!
Theorem 4.1 (Exact Conflict Degrees, Clique-Cover Fernández–Procacci Thresholds, and Compact-Star Dominance).
(1) Clique-cover Fernández–ProcacciPcriterion: If N (γ) is partitioned into c disjoint
cliques C1 , . . . , Cc of sizes s1 , . . . , sc ( ci=1 si = ∆), then for every µ > 0,
c
Y
ΞΓ(γ) (µ) ≤ µ + (1 + si µ),

(7)

i=1

and the cluster expansion converges absolutely whenever
!
c
1Y
α ≥ αFP (s1 , . . . , sc ; µ) := ln 1 +
(1 + si µ) .
µ

(8)

i=1

(2) Exact 4D star-overlap conflict graphs and block coordination numbers:
• Z4 4-cube star (| Star | = 21): exact conflict degree ∆ = 160, covered by 21 disjoint
cliques of sizes (20, 13, 11, 11, 8, 7, 10, 8, 7, 4, 4, 10, 9, 7, 5, 5, 4, 5, 4, 4, 4), yielding αFP ≤
.
6.047183 < αDob = 6.078292 < αKP = 6.081404 at µ = 664
105
• D4 3-tetrahedron star (| Star | = 10): exact conflict degree ∆ = 54 (2.96× smaller
than Z4 ), covered by 10 disjoint cliques of sizes (9, 6, 6, 5, 5, 4, 4, 6, 5, 4), yielding αFP ≤
4.940961 < αDob = 4.998187 < αKP = 5.007333 at µ = 2072
.
105
• D4 3+3 tet+oct star (| Star | = 31): exact conflict degree ∆ = 354, covered (under p0 first lexicographic vertex-sorted greedy ordering of q ∈ Star(p0 )) by 31 disjoint cliques
of sizes (30, 23, 15, 21, 9, 14, 9, 14, 14, 17, 4, 4, 10, 10, 6, 6, 15, 13, 15, 12, 13, 12, 7, 15,
11, 11, 6, 6, 6, 4, 2), yielding αFP ≤ 6.849609 < αDob = 6.870708 < αKP = 6.872118 at
µ = 295
.
105
• 4D Balaban b = 2 blocks (16 sites/block): defining the Voronoi-coset block B2 (D4 ) ⊂
D4 /2D4 by selecting the unique lexicographically smallest representative of minimum squared Euclidean norm in each coset (scanning [−2, 2]4 ∩ D4 in ascending coordinate-tuple order; norm-squared histogram [0, 212 , 43 ]), B2 (D4 ) has exact
link/triangle/tetrahedron adjacency degree ∆blk (D4 ) = 24, versus ∆plaq (Z4 ) = 32 and
Moore 3-cube adjacency ∆Moore (Z4 ) = 80 (3.33× larger) on B2 (Z4 ). Applying (8)
with c = ∆ singleton cliques (si = 1) strictly sharpens Dobrushin: αFP ≤ 4.172460 <
) and αFP ≤ 5.380368 < αDob = 5.388251
αDob = 4.198604 for ∆ = 24 (at µ = 4352
105
1267
for ∆ = 80 (at µ = 105 ).
(3) Universal compact-star dominance in large-field critical coupling: For the Wilson
β P
β SU(N )
action S = N
(δ))
p SW (Up ), the single-star Peierls activity bound |z(p)| ≤ exp(− N Estar
SU(N )

FP := N α /E
satisfies (8) whenever β ≥ βLF
(δ). Uniformly across every N ≥ 2 and
FP star
every δ ∈ (0, 2], the compact D4 3-tetrahedron star strictly beats both Z4 4-cube (by at least
FP by 26.5%, factor 1.360×)
1.223× globally; at the benchmark SU(3), δ = 21 , lowering βLF
and D4 3+3 (by at least 1.141× globally; −12.5% at SU(3), δ = 21 ). At the b = 2 block level
(combining ∆blk (D4 ) = 24 with the D4 3-tet floor vs. Moore B2 (Z4 ), ∆ = 80, with the Z4
FP by 30.2% (factor 1.433×).
4-cube floor at SU(3), δ = 21 ), D4 lowers βLF

Proof. Part (1). Since γ is incompatible with every vertex in N (γ), any independent set I ⊆ Γ(γ) =
{γ} ∪ N (γ) is either I = {γ} (weight µ) or an independent set I ⊆ N (γ) (including I = ∅, weight


8

LLUIS ERIKSSON

Table 3. Outward-rounded 32-digit mpmath.iv certification of Theorem 4.1: exact
conflict degrees ∆, disjoint clique counts c, Kotecký–Preiss αKP , Dobrushin αDob ,
and Fernández–Procacci clique-cover αFP thresholds (8), critical large-field Wilson
FP = N α /E SU(N ) (δ), and fixed-β reduction factor vs. Z4 (Rows 1–6:
couplings βLF
FP star
star-overlap gases; Rows 7–8: b = 2 Balaban block gases using c = ∆ singleton
cliques in (8), with Z4 4-cube floor in Row 7 and D4 3-tet floor in Row 8).
Row Polymer Gas
1
2
3
4
5
6
7
8

Z4 4-cube star
D4 3-tet star
D4 3+3 star
D4 3-tet star
D4 3-tet star
D4 3-tet star
B2 (Z4 ) Moore blk
B2 (D4 ) Voronoi blk

∆

c

αhi
KP

αhi
Dob

αhi
FP

Group

δ

SU(3)
SU(3)
SU(3)
SU(2)
SU(4)
SU(8)
SU(3)
SU(3)

1/2 160 21 6.081404 6.078292 6.047183
1/2 54 10 5.007333 4.998187 4.940961
1/2 354 31 6.872118 6.870708 6.849609
1/2 54 10 5.007333 4.998187 4.940961
1/2 54 10 5.007333 4.998187 4.940961
1
54 10 5.007333 4.998187 4.940961
1/2 80 80 5.394449 5.388251 5.380368
1/2 24 24 4.218876 4.198604 4.172460

FP,hi
βLF
(Gain vs. Z4 )

53.5877 (1.0000×)
39.4103 (1.3597×)
45.0156 (1.1904×)
19.7638 (1.3599×)
59.1348 (1.3598×)
34.3638 (1.3595×)
47.6786 (1.0000×)
33.2805 (1.4326×)

1). Because C1 , . . . , Cc partition N (γ) into cliques, every independent set I ⊆ N (γ) contains at
Q
P
most one element from each Ci , so I⊆N (γ) indep. µ|I| ≤ ci=1 (1 + si µ), establishing (7). Requiring
Q
e−α (µ + ci=1 (1 + si µ)) ≤ µ rearranges identically
S to (8).
Part (2)–(3). Exact integer enumeration of q∈Star(p0 ) Star(q) \ {p0 } and p0 -first lexicographic
vertex-sorted greedy partitioning over the symmetric cliques Cq = Star(q) \ {p0 } (q ∈ Star(p0 ))
yields the exact degrees ∆ ∈ {160, 54, 354} and printed clique-size tuples. Selecting the unique
lexicographically smallest shortest-norm representative in each coset of D4 /2D4 (scanning
[−2, 2]4 ∩ D4 in ascending tuple order) eliminates Voronoi-boundary tie-breaking ambiguities
and gives ∆blk (D4 ) = 24, versus 32 (plaquette-adjacent) and 34 − 1 = 80 (Moore 3-cube-adjacent)
for B2 (Z4 ) = {0, 1}4 .
To prove universal compact-star dominance across all N ≥ 2 and δ ∈ (0, 2], define hN (x) :=
SU(N )
Emin (x)/x2 on (0, 2]. Writing ϕ = arcsin(x/2) ∈ (0, π/2] and c := N 1−1 ∈ (0, 1], we have hN (x) =

1
N −1 sin(cϕ) 2
d
. Since u cot u is decreasing on (0, π/2], dϕ
ln sin(cϕ)
2 + 2
sin ϕ
sin ϕ = c cot(cϕ) − cot ϕ ≥ 0, so
hN (x) is nondecreasing on (0, 2]. Consequently, for every N ≥ 2 and δ ∈ (0, 2]:
• hN ( 3δ ) ≥ hN ( 5δ ) implies ED4 ,tet (δ) = δ 2 [hN (δ) + hN ( 3δ )] > δ 2 [hN (δ) + 54 hN ( 5δ )] = EZ4 (δ), so
FP (Z4 )
βLF
FP
βLF (D4 ,tet)

4

FP (Z )
> ααFP
(tet) > 1.223;

E

(δ)

3
≤ 17
• hN ( 7δ ) ≤ hN ( 3δ ) ≤ hN (δ) implies 37 hN ( 7δ ) ≤ 14
[hN (δ) + hN ( 3δ )], whence EDD4 ,3+3
14 <
,tet (δ)
β FP (3+3)

4

(3+3)
, giving βLF
1.2143 < 1.3863 < ααFP
FP (tet) > 1.141.
FP (tet)
LF

FP = N α /E SU(N ) (δ) at the printed exact rational witnesses µ in 32-digit
Evaluating (8) and βLF
FP star

outward-rounded mpmath.iv arithmetic certifies every entry of Table 3 and Figure 1.

□

5. Continuum Normalization Trade-Off and Independent Reproducibility
Our three theorems complete a self-contained large-field counterpart to small-field covariant
Hessian bounds [8] and Gribov-horizon Landau-gauge control [7] on four-dimensional D4 vs. Z4 .
Two structural insights stand out:
(1) Action–entropy optimality of compact 3-cell stars. While adding the 3 face-disjoint regular
octahedra around a D4 triangle boosts the raw Bianchi-star Peierls floor by +21.4% (from 2
to 17
7 ), it inflates the star-overlap conflict degree by 6.56× (∆ = 54 → 354), so the compact


ALL-SU(N) PEIERLS FLOORS AND 3+3 BIANCHI STARS ON 4D D4 VS Z4
FP (SU(3), δ = 1 )
βLF
2

Bianchi Multiplier M

(a) 4D Bianchi Multipliers
2.5
2.0

(b) Critical Coupling (Lower Wins)

17
7 ≈ 2.43
9
5 = 1.80

9

55

2.00

−26.5%
vs. Z4

53.6
45.0

40

1.0

47.7

−30.2%
blk

39.4
33.3

20
4D Star
Z4 4-cube
(∆ = 160)

D4 3-tet
(∆ = 54)

D4 3+3
(∆ = 354)

Gas
Z4 st.

3+3

3-tet

B2 (Z4 ) B2 (D4 )

Figure 1. Exact 4D D4 vs. Z4 Peierls action–entropy trade-off (Tables 2–3). (a)
The 3+3 tetrahedron–octahedron star on D4 maximizes raw non-Abelian Bianchi9
4
star Peierls action (M = 17
7 ≈ 2.43 vs. 5 = 1.80 on Z ), at the cost of conflict degree
∆ = 354. (b) Under Fernández–Procacci clique-cover cluster-expansion convergence
(SU(3), δ = 12 ), the compact D4 3-tetrahedron star (∆ = 54, M = 2) minimizes the
FP (39.41 vs. 45.02 for D 3+3 and 53.59 for Z4 ), while B (D )
critical coupling βLF
4
2
4
Voronoi blocks (∆ = 24) lower the block-level threshold to 33.28 (−30.2% vs. Moore
B2 (Z4 )).
3-tetrahedron star achieves the sharpest critical coupling (39.41 vs. 45.02 for D4 3+3 and
53.59 for Z4 at SU(3), δ = 12 ).
(2) Fixed-β vs. continuum-matched g02 normalization. Table 3 compares lattices at equal Wilson
coupling β and equal plaquette cutoff δ, where D4 beats Z4 by 1.360× (star level) and 1.426×
(block level). By contrast, matching identical continuum bare coupling g02 at unit lattice
D4 = 2S Z4 [8]; at equal continuum g 2 and equal raw
spacing requires βD4 = 12 βZ4 because Sraw
raw
0
cutoff δ, this factor-2 action normalization outweighs the fixed-β ratio (1.360/2 = 0.680 at
star level, 1.433/2 = 0.716 at block
level), whereas scaling δ by the D4 vs. Z4 unit-volume
√
triangle-to-square area ratio ( 2√32 ≈ 0.612) affects both sides nonlinearly and remains a
crucial target for multi-scale large-field renormalization.
Independent Reproducibility. All 24 rows of Tables 1–3 are generated deterministically
by the standalone zero-float script code/certify ym218.py (0 float literals, 0 float() calls, 0
numpy/scipy/math imports, AST-audited at runtime) using exact integer/Fraction lattice construction, exact free-group non-Abelian Bianchi lasso reduction, and 32-digit outward-rounded
mpmath.iv interval certification, verified by 4/4 tests in tests/test ym218.py. All core integer, cleared-denominator Bianchi-star, conflict-graph clique-sum, and block-coordination identities
are independently machine-checked in lean/Core.lean under Lean 4.36.0 (-DwarningAsError
=true, 0 sorry) via five literally zero-axiom theorems: d4 bianchi star face counts,
bianchi star multiplier hierarchy, star conflict clique identities, sun determinant
floor identities, and balaban block coordination and rows (each verified via #print axioms
to depend on zero axioms).
References
[1] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics,
98:17–51, 1985.
[2] Tadeusz Balaban. Large field renormalization I: The basic step of the R operation. Communications in Mathematical Physics, 122:175–202, 1989.
[3] Tadeusz Balaban. Large field renormalization II: Localization, exponentiation, and bounds for the R operation.
Communications in Mathematical Physics, 122:355–392, 1989.


10

LLUIS ERIKSSON

[4] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer-Verlag, New York, 3rd
edition, 1999.
[5] Jonathan Dimock. The renormalization group according to Balaban – I. Small fields. Reviews in Mathematical
Physics, 25(7):1330010, 2013.
[6] Roland L. Dobrushin. Estimates of semi-invariants for the Ising model at low temperatures. American Mathematical Society Translations, Series 2, 177:59–81, 1996.
[7] Lluis Eriksson. Exact commutator-difference signless-Laplacian Gribov-horizon radii, spanning-tree plaquette
tiling, and geodesic-convex all-SU(N ) discrete Landau gauge on four-dimensional D4 vs. Z4 Balaban blocks.
AIRR, 2026. ARR-2026-7AY14R954B9DVAC2.
[8] Lluis Eriksson. Sharp all-SU(N ) Bochner–Zeeman–Toeplitz covariant Hessian bounds, exact D4 vs. Z4
curvature suppression, and conditional all-scale geometric tower envelopes. AIRR, 2026. ARR-20267CGHWPRQN19V3RX7.
[9] Roberto Fernández and Aldo Procacci. Cluster expansion for abstract polymer models: new bounds from an old
approach. Communications in Mathematical Physics, 274:123–140, 2007.
[10] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103:491–498, 1986.
[11] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
