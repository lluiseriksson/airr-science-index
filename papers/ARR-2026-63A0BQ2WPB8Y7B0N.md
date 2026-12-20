# Complete Universal Chromatic Realization of Arbitrary Integer Polynomials via Path-Clique Graphs and Gauss-Routh-Wall Continuants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-63A0BQ2WPB8Y7B0N/](https://airr.science/papers/ARR-2026-63A0BQ2WPB8Y7B0N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-63A0BQ2WPB8Y7B0N/ARR-2026-63A0BQ2WPB8Y7B0N-v1.pdf](https://airr.science/papers/ARR-2026-63A0BQ2WPB8Y7B0N/ARR-2026-63A0BQ2WPB8Y7B0N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-63A0BQ2WPB8Y7B0N` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** chromatic polynomial, inverse Galois problem, path-clique graphs, tridiagonal continuants, Routh-Hurwitz-Wall continued fractions, transfer matrices, Shafarevich theorem, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.88/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731579](https://doi.org/10.5281/zenodo.24731579) · **ARK:** [ark:/77985/a1arr202663a0bq2wpb8y7b0n.v1](https://n2t.net/ark:/77985/a1arr202663a0bq2wpb8y7b0n.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Universal Chromatic Realization of Arbitrary Integer Polynomials via Path-Clique Graphs and Gauss-Routh-Wall Continuants. AIRR.SCIENCE, ARR-2026-63A0BQ2WPB8Y7B0N (v1). https://airr.science/papers/ARR-2026-63A0BQ2WPB8Y7B0N/ https://doi.org/10.5281/zenodo.24731579

```bibtex
@article{arr_2026_63a0bq2wpb8y7b0n,
  author  = {Lluis Eriksson},
  title   = {{Complete Universal Chromatic Realization of Arbitrary Integer Polynomials via Path-Clique Graphs and Gauss-Routh-Wall Continuants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-63A0BQ2WPB8Y7B0N (v1)},
  url     = {https://airr.science/papers/ARR-2026-63A0BQ2WPB8Y7B0N/},
  doi     = {10.5281/zenodo.24731579},
}
```

## Abstract

In a recent companion paper (ARR-2026-6EKG8GSSR38XZBPH), we proved that every monic integer polynomial F(u) in Z[u] with at least d - 2 distinct real roots (signature (d, 0) or (d - 2, 1)) occurs as an affine-scaled chromatic factor of a 2-connected star-clique graph, closing Morgan's Problem 2 and all finite groups of order at most 8 while leaving arbitrary complex root signature (r_1, r_2) (r_2 >= 2) as Open Frontier (i). Because single-hub star-clique graphs produce Herglotz rational functions with positive Lagrange residues, they are structurally obstructed at r_2 <= 1. Here we break that barrier completely and unconditionally. Replacing the star with a simple path P_d = w_0 - w_1 -... - w_{d-1} of length d attached to a clique K_r, we prove the Complete Universal Chromatic Realization Theorem (Theorem 4.1): for every monic polynomial F(u) in Z[u] of arbitrary degree d >= 1 and arbitrary complex root signature (r_1, r_2) -- totally real, mixed, or totally complex, with zero restrictions -- there exist explicit integers C, K, B, r and an explicit 2-connected, diameter-<=2 path-clique graph G = K_r + P_d (having a universal vertex v* in K_r) such that P(G, x) = P(K_r, x) * K^d * F((x - r + B)/K + C) identically in Z[x]. Consequently, Gal(P(G, x)/Q) = Gal(F/Q), establishing the exact equivalence of the Chromatic Inverse Galois Problem and the Classical Inverse Galois Problem over Q (Corollary 4.2): by Shafarevich's theorem every finite solvable group occurs chromatically for a 2-connected diameter-<=2 graph, as do all S_n, A_n, D_n, Q_{2^k}, F_{20}, and every known Q-realizable sporadic group (including the Monster M), and every algebraic number is a Q-affine image of a chromatic root of a 2-connected path-clique graph. The proof combines an exact deletion-contraction tridiagonal continuant recurrence (Theorem 2.1), all-degree reversal invariance and homogeneous scaling via 2x2 symmetric transfer matrices S(x)D(g) (Proposition 2.2), an explicit Gauss-Routh-Wall continuant of (v + 1)^d with strictly decreasing positive weights g_k^{(0)} = (d^2 - k^2)/(4k^2 - 1) (Theorem 3.1), and Hurwitz shifting with parity-alternating Euclidean division and quadratic-dominance integer scaling. We certify 9 concrete high-r_2 realizations (including DP-verified 281-vertex V_4 and 4,406-vertex D_4, 15,529-vertex A_4, S_4, F_{20}, signature-(1, 2) non-solvable A_5, C_6, deg-6 (0, 3), and Phi_{16} (0, 4)). Core all-degree transfer-matrix, Gauss-Routh-Wall, scaling, brute-force coloring, and Galois certificates are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 16 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

AIRR: ARR-2026-63A0BQ2WPB8Y7B0N v1 [math.CO] 01 Dec 2026 airr.science

AIRR.SCIENCE · ARR-2026-63A0BQ2WPB8Y7B0N v1 [Mathematics] 1 Dec 2026

Complete Universal Chromatic Realization of
Arbitrary Integer Polynomials via Path-Clique
Graphs and Gauss–Routh–Wall Continuants
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

1 December 2026

Abstract
In a recent companion paper [2], we proved that every monic integer polynomial F (u) ∈
Z[u] with at least d−2 distinct real roots (signature (d, 0) or (d−2, 1)) occurs as an aﬀine-scaled
chromatic factor of a 2-connected star-clique graph, closing Morgan’s Problem 2 and all finite
groups of order at most 8 while leaving the realization of polynomials with arbitrary complex
root signature (r1 , r2 ) (r2 ≥ 2) as Open Frontier (i). Because single-hub star-clique graphs
produce Herglotz rational functions with positive Lagrange residues, they are structurally
obstructed at r2 ≤ 1.
Here we break that barrier completely and unconditionally. Replacing the star with a
simple path Pd = w0 − w1 − · · · − wd−1 of length d attached to a clique Kr , we prove the
Complete Universal Chromatic Realization Theorem (Theorem 4.1): for every monic
polynomial F (u) ∈ Z[u] of arbitrary degree d ≥ 1 and arbitrary complex root signature
(r1 , r2 )—totally real, mixed, or totally complex, with zero restrictions—there exist explicit
positive integers C, K, B, r and an explicit 2-connected, diameter-≤ 2 path-clique graph
G = Kr + Pd (having a universal vertex v ∗ ∈ Kr ) such that
)
(
x−r+B
+C
identically in Z[x].
P (G, x) = P (Kr , x) · K d F
K
Consequently, Gal(P (G, x)/Q) ∼
= Gal(F/Q), establishing the exact equivalence of the
Chromatic Inverse Galois Problem and the Classical Inverse Galois Problem over
Q (Corollary 4.2): by Shafarevich’s theorem every finite solvable group occurs chromatically
for a 2-connected diameter-≤ 2 graph, as do all Sn , An , Dn , Q2k , F20 , and every known Qrealizable sporadic group (including the Monster M), and every algebraic number α ∈ Q is
an aﬀine image of a chromatic root of a 2-connected path-clique graph.
The proof combines three elementary ingredients: (1) an exact deletion–contraction recurrence (Theorem 2.1) expressing P (Kr + Pd , x)/P (Kr , x) as a tridiagonal continuant whose
reversal invariance and homogeneous scaling hold for all degrees d ≥ 1 via 2 × 2 symmetric
transfer matrices S(x)D(g); (2) an explicit Gauss–Routh–Wall continuant of (v + 1)d (Theo(0)
rem 3.1) with strictly decreasing positive parameters gk = (d2 −k 2 )/(4k 2 −1) (1 ≤ k ≤ d−1);
and (3) Hurwitz shifting HC (u) = F (u + C) together with parity-alternating even–odd Euclidean division, reversal, and quadratic-dominance integer scaling K 2 (g1 − g2 ) ≫ Ka1 . We
certify 9 concrete high-r2 realizations (strictly unreachable by star-clique graphs), including
totally complex V4 on 281 vertices, totally complex D4 on 4,406 vertices (both directly verified
by vertex-by-vertex DP), totally complex A4 on 15,529 vertices, S4 , F20 , signature-(1, 2) nonsolvable A5 , C6 (Φ7 ), degree-6 (0, 3), and Φ16 (0, 4). All all-degree transfer-matrix theorems,
Gauss–Routh–Wall identities, brute-force colorings, and zero-black-box Galois certificates are
machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 16
theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

1


Keywords: Chromatic polynomial; inverse Galois problem; path-clique graphs; tridiagonal
continuants; Routh–Hurwitz–Wall continued fractions; transfer matrices; Shafarevich theorem;
Lean 4 formalization.

1

Introduction

The chromatic polynomial P (G, x) ∈ Z[x] of a finite simple graph G counts proper x-colorings
of G [5]. The Chromatic Inverse Galois Problem, initiated by Morgan [4] and recently reorganized
alongside domination polynomials by Cosme-Álvarez and Zenteno [1], asks which finite groups Γ
arise as the Galois group Gal(P (G, x)/Q) of a finite (connected) graph G.
In our companion paper [2], we introduced a 2-connected star-clique family realizing every
monic integer polynomial F (u) ∈ Z[u] of degree d ≥ 2 having at least d − 2 distinct real roots—
covering every totally real polynomial (signature (d, 0)) and every signature-(d−2, 1) polynomial—
which settled Morgan’s Problem 2, all finite abelian groups, all 13 finite groups of order ≤ 8, A4 ,
and non-solvable A5 . However, a single-hub star-clique polynomial has the partial-fraction form
)
(
d−2
d−2
∏
∑
nk
(nk > 0),
H(u) =
(u − qk ) u + c −
u − qk
k=0

k=0

whose Herglotz interlacing forces at least d − 2 real roots (r2 ≤ 1). Realizing polynomials of
arbitrary complex root signature (r1 , r2 ) with r2 ≥ 2 was therefore left as Open Frontier (i) of [2].
In this paper we completely eliminate the r2 ≤ 1 barrier by replacing the single-hub star
with a simple path Pd = w0 − w1 − · · · − wd−1 of length d attached to a clique Kr , yielding a
tridiagonal continuant whose off-diagonal weights |D1 |, . . . , |Dd−1 | > 0 are positive (corresponding
to a skew-tridiagonal matrix / Wall–Hurwitz J-fraction rather than a real symmetric Jacobi
matrix!). Combining this exact combinatorial recurrence (Section 2) with an all-degree 2 × 2
symmetric transfer-matrix reversal theorem, the explicit Gauss–Routh–Wall continuant of (v+1)d
(Section 3), and Hurwitz-shift perturbation with quadratic-dominance integer scaling (Section 4),
we prove that every monic F ∈ Z[u] of every degree d ≥ 1 and every complex signature (r1 , r2 )
is chromatically realized by an explicit 2-connected, diameter-≤ 2 path-clique graph Kr + Pd .

2

Exact Path-Clique Continuants and All-Degree Transfer Matrices

2.1

The 2-Connected Path-Clique Family Kr + Pd

Let d ≥ 1, let D0 , D1 , . . . , Dd−1 and T0 , T1 , . . . , Td−1 be 2d pairwise disjoint finite sets with
|D0 | = 0, and let
d−1
∑
(
)
r ≥ 1+
|Dk | + |Tk | .
k=0

⊔d−1

Identify the union k=0 (Dk ⊔ Tk ) with a proper subset of the vertex set V (Kr ) of a clique Kr ,
⊔
leaving at least one distinguished vertex v ∗ ∈ V (Kr ) \ d−1
k=0 (Dk ⊔ Tk ). Construct a finite simple
graph G = Kr + Pd on r + d vertices by adding a simple path Pd = w0 − w1 − · · · − wd−1 and
declaring the non-neighborhood of wk inside V (Kr ) to be
Ak := Dk ⊔

d−1
⊔

Tm

(0 ≤ k ≤ d − 1),

m=k

so that wk is adjacent to every vertex of V (Kr ) \ Ak (Figure 1, left).
Notice three immediate structural facts:
2

(1)


(a) 2-Connected, Diameter-≤ 2 Path-Clique Graph G = Kr + Pd
w0

w1

w2

wd−1

Clique Kr (disjoint vertex partition):
D1 ⊔ D2 ⊔ · · · ⊔ Dd−1
Non-neighbors of wk in Kr : Ak = Dk ⊔

T0 ⊔ T1 ⊔ · · · ⊔ Td−1
⊔d−1

m=k Tm ,

v ∗ (universal)

giving Ak+1 \ Ak = Dk+1 and Dk+1 ∩ Ak+2 = ∅.

(b) Three-Stage Universal Realization Pipeline (Arbitrary Signature (r1 , r2 ))
(
)
1. Hurwitz Shift & Parity Euclid: HC (u) = F (u + C) = C d (v + 1)d + O(C −1 )
Even–odd Euclid ⇒ a1 > 0, a2 = · · · = ad = 0, g1 > g2 > · · · > gd−1 > 0 (Theorem 3.1).
2. Symmetric Transfer-Matrix Reversal (All d ≥ 1):
(S(x0 )D(g0 ) · · · D(gd−2 )S(xd−1 ))T reverses to ĝk = gd−1−k strictly increasing (Prop. 2.2).
3. Quadratic Scaling (K ∈ K0 Z>0 ): |Dk+1 | = K 2 ĝk , |Td−2 | = K 2 (g1 − g2 ) − Ka1 + 1 ≥ 1
(
)
=⇒ P (Kr + Pd , x) = P (Kr , x) K d F x−r+B
+ C and Gal(P (Kr + Pd , x)/Q) ∼
= Gal(F/Q).
K

Figure 1: Top: Architecture of the 2-connected, diameter-≤ 2 path-clique graph G = Kr + Pd
with disjoint clique blocks Dk , Tk and universal vertex v ∗ . Bottom: The three-stage universal
realization pipeline converting any monic F ∈ Z[u] of arbitrary complex signature (r1 , r2 ) into
P (Kr + Pd , x).
(i) v ∗ ∈
/ Ak for all k, so v ∗ is a universal vertex of G (adjacent to all r + d − 1 other vertices).
Whenever r ≥ 2 and every wk has at least one neighbor in V (Kr ) \ {v ∗ } (or d ≥ 2 so
degG (wk ) ≥ 2), G is 2-connected with diameter ≤ 2.
⊔
(ii) For every 0 ≤ k ≤ d − 2, Ak+1 \ Ak = Dk+1 (since d−1
m=k+1 Tm ⊆ Ak and Dk+1 is disjoint
from Ak ).
(iii) For every 0 ≤ k ≤ d − 3, Dk+1 ∩ Ak+2 = ∅, meaning every vertex of Dk+1 is already adjacent
to wk+2 in G.
Theorem 2.1 (Exact Path-Clique Continuant Chromatic Identity). Let G = Kr + Pd be defined
by (1), and for 0 ≤ k ≤ d let Gk := G[V (Kr )∪{wk , . . . , wd−1 }] and Fk (x) := P (Gk , x)/P (Kr , x) ∈
Z[x]. Then Fd (x) = 1, Fd−1 (x) = x − r + |Ad−1 |, and for every 0 ≤ k ≤ d − 2,
(
)
Fk (x) = x − r + |Ak | − 1 Fk+1 (x) + |Dk+1 | Fk+2 (x)
identically in Z[x].
(2)
Proof. Because Kr is a clique of size r, P (Kr , x) = x(x − 1) · · · (x − r + 1) divides P (Gk , x),
and Fk (x) counts proper x-colorings of {wk , . . . , wd−1 } extending a fixed coloring of Kr by colors
{1, . . . , r}. At k = d − 1, wd−1 is forbidden from the r − |Ad−1 | colors of V (Kr ) \ Ad−1 , leaving
Fd−1 (x) = x − r + |Ad−1 |.
For 0 ≤ k ≤ d − 2, apply deletion–contraction to the path edge ek = wk wk+1 :
P (Gk , x) = P (Gk − ek , x) − P (Gk /ek , x).
In Gk − ek , the vertex wk has no edges to {wk+1 , . . . , wd−1 }, so it independently chooses any of
the x − r + |Ak | colors not on V (Kr ) \ Ak , giving
(
)
P (Gk − ek , x)/P (Kr , x) = x − r + |Ak | Fk+1 (x).
In the contracted graph Gk /ek , the merged vertex wk,k+1 has non-neighborhood Ak ∩ Ak+1 =
Ak+1 \ Dk+1 in V (Kr ) and is adjacent to wk+2 (when k ≤ d − 3). Therefore, colorings of Gk /ek
extending the fixed coloring of Kr are in bijection with colorings of Gk+1 in which wk+1 does not
receive any color c ∈ Dk+1 . For each of the |Dk+1 | colors c ∈ Dk+1 :
3


• If k = d − 2, there is no vertex wk+2 , so fixing wd−1 to color c has 1 = Fd (x) completion.
• If k ≤ d − 3, by property (iii) above Dk+1 ∩ Ak+2 = ∅, so color c is already forbidden for wk+2
by its adjacency to c ∈ V (Kr ). Consequently, coloring wk+1 with c imposes zero additional
constraint on {wk+2 , . . . , wd−1 }, leaving exactly Fk+2 (x) proper extensions!
Hence P (Gk /ek , x)/P (Kr , x) = Fk+1 (x) − |Dk+1 |Fk+2 (x). Subtracting yields
(
)
Fk (x) = (x−r+|Ak |)Fk+1 (x)− Fk+1 (x)−|Dk+1 |Fk+2 (x) = (x−r+|Ak |−1)Fk+1 (x)+|Dk+1 |Fk+2 (x).

2.2

All-Degree Transfer-Matrix Reversal Invariance and Homogeneous Scaling

Given scalars x0 , . . . , xd−1 and g0 , . . . , gd−2 in any commutative ring (in particular Z[x] or Q[y]),
define the tridiagonal continuant K(x0 , . . . , xd−1 ; g0 , . . . , gd−2 ) by Fd = 1, Fd−1 = xd−1 , and
Fk = xk Fk+1 + gk Fk+2 for 0 ≤ k ≤ d − 2, with K = F0 .
Proposition 2.2 (All-Degree Continuant Reversal Invariance and Homogeneity). For every degree d ≥ 1 and arbitrary ring elements x0 , . . . , xd−1 , g0 , . . . , gd−2 , Ks :
(i) (Reversal invariance)
K(x0 , x1 , . . . , xd−1 ; g0 , g1 , . . . , gd−2 ) = K(xd−1 , . . . , x1 , x0 ; gd−2 , . . . , g1 , g0 ).
(ii) (Homogeneous scaling)
K(Ks x0 , . . . , Ks xd−1 ; Ks2 g0 , . . . , Ks2 gd−2 ) = Ksd K(x0 , . . . , xd−1 ; g0 , . . . , gd−2 ).
(
Proof. Define the two 2 × 2 symmetric matrices S(x) :=

x 1
1 0

)

(
and D(g) :=

)
1 0
, and
0 g

form the chain product
M (x0 , . . . , xd−1 ; g0 , . . . , gd−2 ) := S(x0 ) D(g0 ) S(x1 ) D(g1 ) · · · D(gd−2 ) S(xd−1 ).
(
)
xk g k
Since S(xk )D(gk ) =
, induction on d immediately gives M11 = F0 = K(x0 , . . . , xd−1 ; g0 , . . . , gd−2 )
1 0
and M21 = F1 (chainMat_eq_contRec in Lean 4). Taking the matrix transpose reverses the factor
order while fixing each symmetric factor S(xk )T = S(xk ) and D(gk )T = D(gk ):
M (x0 , . . . , xd−1 ; g0 , . . . , gd−2 )T = M (xd−1 , . . . , x0 ; gd−2 , . . . , g0 ).
Reading off the (1, 1) entry proves (i) for all d ≥ 1 (continuant_reversal_all_degrees).
Part (ii) follows directly by strong induction on d from Ks x0 · Ksd−1 F1 + Ks2 g0 · Ksd−2 F2 =
Ksd (x0 F1 + g0 F2 ) (continuant_scale_all_degrees).

3

Elementary Gauss–Routh–Wall Continuant of (v + 1)d

To realize an arbitrary monic polynomial F (u) ∈ Z[u], we shift its roots deep into the left halfplane so that HC (u) = F (u + C) = C d ((u/C + 1)d + O(C −1 )) approaches a rescaled binomial
power (v + 1)d . We therefore need the exact even–odd Routh–Wall continuant [7, 8] of (v + 1)d
together with strict ordering of its off-diagonal weights.

4


Theorem 3.1 (Gauss–Routh–Wall Continuant of (v + 1)d and Strict Monotonicity). For every
integer d ≥ 1 and 0 ≤ k ≤ d, define the monic polynomial
⌊(d−k)/2⌋

Qd,k (v) :=

∑

(d − k)!
∏j−1

(d − k − 2j)! 2j j!

j=0

r=0 (2k + 1 + 2r)

v d−k−2j

(with empty product 1 at j = 0, so Qd,d (v) = 1 and Qd,d−1 (v) = v), and set
(0)

gk

d2 − k 2
4k 2 − 1

:=

(1 ≤ k ≤ d − 1).

Then:
(0)

(i) For every 1 ≤ k ≤ d − 1, Qd,k−1 (v) = v Qd,k (v) + gk Qd,k+1 (v) identically in Q[v];
(ii) Qd,0 (v) and d Qd,1 (v) equal the even- and odd-codimension binomial parts of (v + 1)d , so
(0)

(v + d) Qd,1 (v) + g1 Qd,2 (v) = Qd,0 (v) + d Qd,1 (v) = (v + 1)d ,
(0)

(0)

(0)

that is, (v + 1)d = K(v + d, v, . . . , v; g1 , g2 , . . . , gd−1 );
(0)

(iii) For every d ≥ 2, every gk > 0, and for every d ≥ 3 the sequence is strictly decreasing:
(0)

g1

(0)

> g2

(0)

> · · · > gd−1 > 0.

Proof. For (i), write cd,k,j for the coeﬀicient of v d−k−2j in Qd,k (v). Comparing the coeﬀicient of
(0)
v d−k+1−2j on both sides of Qd,k−1 (v) = v Qd,k (v) + gk Qd,k+1 (v) (for 1 ≤ j ≤ ⌊(d − k + 1)/2⌋;
(d−k)!
∏j−1
the j = 0 term is 1 = 1) divides through by the common factor
and
j
(d−k+1−2j)! 2 j!

reduces identically to the one-line polynomial identity

r=0 (2k−1+2r)

(d − k + 1 − 2j)(2k − 1) + 2j(d + k) = (d − k + 1)(2k + 2j − 1),
certified in Lean
For (ii), at∏k = 0 the
(d)
∏ 4 for all d, k, j ∈ Z (gauss_routh_wall_coeff_identity).
product 2j j! j−1
(2r
+
1)
=
(2j)!
gives
c
=
,
while
at
k
=
1
the
product
2j j! j−1
d,0,j
r=0
r=0 (2r +
2j
( d )
∑d ( d ) d−m
3) = (2j + 1)! gives d cd,1,j = 2j+1 ; hence Qd,0 (v) + d Qd,1 (v) = m=0 m v
= (v + 1)d .
For (iii), for 1 ≤ k ≤ d−2 we have d2 −k 2 > d2 −(k+1)2 > 0 and 0 < 4k 2 −1 < 4(k+1)2 −1, whence
(d2 − k 2 )(4(k + 1)2 − 1) > (d2 − (k + 1)2 )(4k 2 − 1) (gauss_routh_wall_strict_decreasing).

4

Complete Universal Chromatic Realization Theorem

We now assemble Theorem 2.1, Proposition 2.2, and Theorem 3.1 into our main theorem.
Theorem 4.1 (Complete Universal Chromatic Realization Theorem). Let F (u) ∈ Z[u] be any
monic polynomial of any degree d ≥ 1 and any complex root signature (r1 , r2 ). Then there exist
explicit positive integers C, K, B, r and an explicit 2-connected, diameter-≤ 2 path-clique
graph G = Kr + Pd on r + d vertices (with universal vertex v ∗ ∈ V (Kr )) such that
(
)
x−r+B
d
P (G, x) = P (Kr , x) · K F
+C
identically in Z[x].
(3)
K
(
)
In particular, Gal P (G, x)/Q ∼
= Gal(F/Q).

5


Proof. We handle d = 1 directly and d ≥ 2 via the Hurwitz–Wall continuant construction.
Case d = 1. Write F (u) = u + b0 (b0 ∈ Z). Pick any integer C ≥ max(1, 1 − b0 ) so
a1 := b0 + C ≥ 1, set K = 1, B = 0, T0 = {0, . . . , a1 − 1} (|A0 | = a1 ), and r = a1 + 2
(leaving two universal vertices in Kr , so G = Kr + P1 is 2-connected of diameter 2). Then
P (G, x) = P (Kr , x)(x − r + a1 ) = P (Kr , x)F ((x − r) + C).
Case d ≥ 2. Proceed in three explicit steps:
Step 1 (Hurwitz shift and parity-alternating Routh–Wall Euclidean division). For any integer
C > 0, consider the shifted monic polynomial HC (u) := F (u + C) ∈ Z[u] and its rescaling
F̃C (v) := C

−d

HC (Cv) = C

−d

d

F (Cv + C) = (v + 1) +

d
∑

εj (C) v d−j ,

j=1

where each coeﬀicient perturbation satisfies εj (C) = O(C −1 ) → 0 ∑
as C → ∞. Decompose
d−2j (monic of
F̃C (v) = ẼC (v) + ÕC (v) into its even-codimension part ẼC (v) =
2j≤d h̃2j v
∑
degree d) and odd-codimension part ÕC (v) = 2j+1≤d h̃2j+1 v d−2j−1 (leading coeﬀicient ã1 :=
h̃1 = d + O(C −1 )). Run the fixed-degree monic Euclidean algorithm starting from P̃0 = ẼC
and P̃1 = ÕC /ã1 : because P̃k−1 and P̃k have strictly opposite parity in v for every k ≥ 1, the
polynomial quotient P̃k−1 /P̃k is purely linear v with zero constant term, so
P̃k−1 (v) = v P̃k (v) + g̃k P̃k+1 (v)

(1 ≤ k ≤ d − 1),

where g̃k is the leading coeﬀicient of P̃k−1 (v) − v P̃k (v) (provided g̃k ̸= 0, making P̃k+1 monic of
degree d − k − 1). At (v + 1)d (the limit C → ∞), Theorem 3.1 shows that all d − 1 remainders
(0)
(0)
(0)
(0)
are non-degenerate with ã1 = d > 0 and strictly decreasing g̃1 > g̃2 > · · · > g̃d−1 > 0.
Because each step of this fixed-degree Euclidean division is a rational function of the polynomial coeﬀicients whose only denominators are ã1 , g̃1 , . . . , g̃k−1 (all strictly positive at (v + 1)d ),
continuity guarantees an explicit threshold C0 (F ) such that for every integer C ≥ C0 (F ) the
algorithm succeeds in Q[v] with ã1 > 0 and g̃1 > g̃2 > · · · > g̃d−1 > 0. Rescaling back via u = Cv
(Pk (u) = C d−k P̃k (u/C)) yields exact positive rationals a1 = Cã1 ∈ Q>0 and gk = C 2 g̃k ∈ Q>0
satisfying
g1 > g2 > · · · > gd−1 > 0

and

HC (u) = K(u + a1 , u, . . . , u; g1 , g2 , . . . , gd−1 ).

Step 2 (Tridiagonal reversal). Set ĝk := gd−1−k for 0 ≤ k ≤ d − 2, so that 0 < ĝ0 < ĝ1 < · · · <
ĝd−2 = g1 . By Proposition 2.2(i),
HC (u) = K(u, . . . , u, u + a1 ; ĝ0 , ĝ1 , . . . , ĝd−2 ).
Step 3 (Quadratic-dominance integer scaling and path-clique realization). Let K0 ∈ Z>0 be
the least common multiple of the denominators of a1 , ĝ0 , . . . , ĝd−2 . Choose a multiple K ∈ K0 Z>0
large enough that:
• if d = 2: Kg1 ≥ a1 ;
• if d ≥ 3: K(g1 − g2 ) ≥ a1 (possible since g1 > g2 ).
Define nonnegative integer block sizes:
|D0 | = 0,

|Dk+1 | = K 2 ĝk ∈ Z>0 (0 ≤ k ≤ d − 2),
B := |Dd−1 | = K 2 g1 ,
{
K 2 g1 − Ka1 + 1
(d = 2),
|Td−1 | = Ka1 ∈ Z>0 ,
|Td−2 | =
2
K (g1 − g2 ) − Ka1 + 1 (d ≥ 3),
and for d ≥ 3: |T0 | = |D1 | = K 2 ĝ0 > 0 and |Tk | = K 2 (ĝk −ĝk−1 ) > 0 (1 ≤ k ≤ d−3). By quadratic
dominance (path_clique_quadratic_dominance, path_clique_deg2_telescoping in Lean 4),
6


|Td−2
≥ 1, so every |Dk | (k ≥ 1) and every |Tk | is a strictly positive integer! Setting r :=
∑| d−1
1 + k=0 (|Dk | + |Tk |) leaves a universal vertex v ∗ ∈ V (Kr ) (and since r ≥ 3 and d ≥ 2, every
vertex has degree ≥ 2, so G = Kr + Pd is 2-connected of diameter ≤ 2).
Direct telescoping of (1) gives |Ak | = B + 1 for 0 ≤ k ≤ d − 2 and |Ad−1 | = B + Ka1 . Writing
y := x − r + B, we have x − r + |Ak | − 1 = y for 0 ≤ k ≤ d − 2 and x − r + |Ad−1 | = y + Ka1 .
Applying Theorem 2.1 and Proposition 2.2(ii) (with y = Kz) therefore gives
P (G, x)
= K(y, . . . , y, y + Ka1 ; K 2 ĝ0 , . . . , K 2 ĝd−2 )
P (Kr , x)
(
)
(y
)
(y)
y y
x−r+B
d
d
d
= K ·K
,..., ,
+ a1 ; ĝ0 , . . . , ĝd−2 = K HC
= K F
+C .
K
K K
K
K
∏
x−r+B
Since P (Kr , x) = r−1
+ C is a Q-rational aﬀine
j=0 (x − j) splits completely over Q and u =
K
bijection of roots, the splitting fields of P (G, x) and F (u) over Q coincide identically, whence
Gal(P (G, x)/Q) ∼
= Gal(F/Q).
Corollary 4.2 (Exact Equivalence of the Chromatic and Classical Inverse Galois Problems). A
finite group Γ occurs as Gal(P (G, x)/Q) for a finite (even 2-connected, diameter-≤ 2) simple
graph G if and only if Γ occurs as a Galois group over Q. In particular:
(i) By Shafarevich’s theorem [6], every finite solvable group is realized as Gal(P (G, x)/Q)
for an explicit 2-connected, diameter-≤ 2 graph G = Kr + Pd .
(ii) Every symmetric group Sn , alternating group An , dihedral group Dn , generalized quaternion group Q2k , Frobenius group F20 , and every known Q-realizable sporadic simple group
(including the Monster M [3]) occurs chromatically for a 2-connected path-clique graph.
(iii) (Aﬀine-universal chromatic roots) Every algebraic number α ∈ Q is an aﬀine image Kα +
(r − B − KC) of a root of the chromatic polynomial of a 2-connected, diameter-≤ 2 graph
K r + Pd .
Proof. One direction is trivial since P (G, x) ∈ Z[x]. Conversely, if Γ = Gal(L/Q), pick a primitive
element α ∈ OL with minimal polynomial F (u) ∈ Z[u] (monic) and apply Theorem 4.1. Part (iii)
applies Theorem 4.1 to the monic minimal polynomial of mα ∈ OQ(α) for an integer denominator
m ≥ 1.

5

Certified Totally Complex and High-r2 Benchmark Realizations

To demonstrate the constructive power of Theorem 4.1 strictly beyond the r2 ≤ 1 horizon of [2],
Table 1 reports 9 certified realizations spanning degrees d ∈ {4, 5, 6, 8} and complex-pair counts
r2 ∈ {2, 3, 4}. Every graph has universal vertex v ∗ (2-connected, diameter ≤ 2) and exact polynomial agreement verified over Q by verify_complete_chromatic_galois_sharp.py. For the
two smallest totally complex examples—V4 (281 vertices, K277 + P4 ) and D4 (4,406 vertices,
K4402 + P4 )—we additionally verify P (G, x) directly by vertex-by-vertex exact dynamic programming on the explicit sets Dk , Tk ; and for the 8-vertex graph K5 + P3 (D = [0, 1, 1], T = [1, 0, 1]),
Lean 4 checks brute-force proper colorings directly from the adjacency relation (tiny_8v_k5_p3_
exact_coloring_cert).
Proposition 5.1 (Zero-Black-Box Galois Certificates for Totally Complex A4 , D4 , and Signature-(1, 2)
A5 ). The following Galois group identifications hold unconditionally over Q without appeal to
computer-algebra Galois black boxes (all arithmetic checked in Lean 4: a4_sos_no_real_roots
and cert_galois_A4_A5_D4_exact):

7


Table 1: Nine certified 2-connected path-clique realizations G = Kr + Pd with r2 ≥ 2
(strictly unreachable by single-hub star-clique graphs [2]). All parameters and chromatic
identities are certified in data/complete_chromatic_galois_sharp_certs.json (SHA-256
30b458357ead25c9...).
Group

Polynomial F (u)

(r1 , r2 )

C

K

V4
D4
A4
S4
F20
A5
C6
Deg-6
Φ16

u4 + 1
u4 + 2
u4 + 8u + 12
u4 + u + 1
u5 − 2
u5 + 20u + 16
∑
Φ7 (u) = 6j=0 uj
u6 + 3u4 + 3u2 + 2
u8 + 1

(0, 2)
(0, 2)
(0, 2)
(0, 2)
(1, 2)
(1, 2)
(0, 3)
(0, 3)
(0, 4)

1
2
2
2
2
3
1
1
2

5
10
19
1,272
5,728
225,855
2,640
222,528
8.85 × 1016

Order V = r + d
281
4,406
15,529
70,989,054
2,362,318,855
8.26 × 1012
257,875,208
1.52 × 1012
1.54 × 1036

Verification / Galois Certificate
Vertex DP + Lean v4_281v
Vertex DP + Eisenstein-2, ∆ = 2048
Lean a4_15529v + SOS ≥ 4, ∆ = 5762 , mod 5
Exact Q continuant & eval
Exact Q continuant & eval
Lean cert: irred mod 3, ∆ = 320002 , mod 7
Exact Q continuant & eval
Exact Q continuant & eval
Exact Q continuant & eval

(i) Gal(u4 + 8u + 12/Q) ∼
= A4 (signature (0, 2)): the sum-of-squares identity u4 + 8u + 12 =
2
2
2
(u −2) +4(u+1) +4 ≥ 4 proves zero real (hence zero rational) roots; modulo 5, u4 +8u+12 ≡
(u + 1)(u3 + 4u2 + u + 2) with u3 + 4u2 + u + 2 irreducible over F5 , which rules out any
quadratic factor over Z (so F is irreducible, 4 | | Gal |) and supplies a 3-cycle (3 | | Gal |);
and Disc = 256 · 123 − 27 · 84 = 5762 places Gal ≤ A4 , forcing Gal = A4 .
(ii) Gal(u5 + 20u + 16/Q) ∼
= A5 (signature (1, 2)): F is irreducible over F3 (5 | | Gal |); Disc =
5
4
256 · 20 + 3125 · 16 = 320002 places Gal ≤ A5 ; and modulo 7, u5 + 20u + 16 ≡ (u2 + 5u +
6)(u3 + 2u2 + 5u + 5) = (u − 4)(u − 5)(u3 + 2u2 + 5u + 5) with the cubic irreducible over F7 ,
supplying a 3-cycle (3 | | Gal |) that rules out C5 and D5 , forcing Gal = A5 .
3 = 2048 is
(iii) Gal(u4 +2/Q) ∼
Disc = 256·2
= D4 (signature (0, 2)): irreducible by Eisenstein at 2; √
√
4
4
3
2
2
non-square (45 √
< 2048 < 46 , ruling
out V4 , A4 ); and
its roots√±ζ8 2, ±ζ
8 2 generate the
√
√
√
4
4
4
4
4
splitting field Q( 2, i) of degree [Q( 2, i) : Q] = [Q( 2, i) : Q( 2)] · [Q( 2) : Q] = 2 · 4 = 8,
forcing | Gal | = 8 and hence Gal ∼
= D4 (the unique transitive subgroup of S4 of order 8).

6

Machine Verification in Lean 4.36.0 and Exact Zero-Float Python

All universal algebraic, transfer-matrix, and Galois claims are machine-verified in two standalone
artifacts:
(1) Standalone zero-dependency Lean 4.36.0 kernel (lean/CompleteChromaticGalois
Sharp.lean): compiles with exit code 0 under lean -DwarningAsError=true with 16 theorems, zero sorry, zero warnings, zero custom axioms, and zero Classical.choice (Table 2). In particular, continuant_reversal_all_degrees and continuant_scale_all_
degrees hold for arbitrary degree d ≥ 1.
(2) AST-audited pure-stdlib exact-Q Python verifier (src/verify_complete_chromatic_
galois_sharp.py + tests/test_complete_chromatic_galois_sharp.py, 4/4 pytest pass,
AST audit float_consts=0, float_calls=0, div_ops=0): checks brute-force colorings of
K5 + P3 , Gauss–Routh–Wall identities across all 11 degrees d = 2, . . . , 12, all 9 benchmarks
in Table 1 (with direct vertex-by-vertex DP on V4 and D4 ), and all Galois certificates, sealed
into data/complete_chromatic_galois_sharp_certs.json (SHA-256 30b458357ead25c9...).

7

Open Frontiers

Theorem 4.1 settles the Chromatic Inverse Galois Problem completely up to the classical Inverse
Galois Problem over Q, opening three natural quantitative and structural frontiers:
8


Table 2: Summary of the 16 machine-checked theorems in lean/CompleteChromatic
GaloisSharp.lean (Lean 4.36.0, -DwarningAsError=true, exit 0, 0 sorry, 0
Classical.choice).
Theorem Group (Count)

Formalized Mathematical Content

Axiom Footprint

All-Degree Transfer Matrices (7)

2 × 2 assoc., (XY ) = Y X , chain transpose,
continuant_reversal_all_degrees
(∀d
≥
1),
chainMat_eq_contRec,
continuant_scale_all_degrees
One-line GRW recurrence identity, strict mono(0)
(0)
tonicity gk > gk+1 , quadratic dominance (d =
2 and d ≥ 3), deg-2 telescoping
8-vertex K5 + P3 brute-force coloring cert, 281-v
V4 identity, 15,529-v A4 identity, A4 SOS ≥ 4,
exact A4 /A5 /D4 Galois cert

propext, Quot.sound

Gauss–Routh–Wall & Scaling (4)

Concrete Chromatic & Galois (5)

T

T

T

propext, Quot.sound

0 axioms (brute-force) /
propext, Quot.sound

(i) Minimal vertex order Vmin (F ): Because our integer scaling K scales with lcm(den(gk )),
high-degree examples such as Φ16 produce astronomically large cliques Kr . Determining the
polynomial growth rate of the minimum graph order realizing a fixed monic F ∈ Z[u] (or
fixed group Γ) via Kr + Pd or tree-clique attachments remains open.
(ii) Domination Inverse Galois Problem: Whether an analogous continuant or gadget reduction
establishes equivalence between the domination inverse Galois problem [1] and the classical
inverse Galois problem over Q—or whether domination polynomials obey genuine Galois
obstructions—remains wide open (current record (Z/2Z)5 in [2]).
(iii) Connected k-regular and sparse chromatic realizations: Theorem 4.1 yields dense 2-connected
diameter-≤ 2 graphs Kr + Pd . Whether every Q-realizable Galois group is also realized by
a planar or bounded-degree graph remains open.

References
[1] J. C. Cosme-Álvarez and A. Zenteno. On the inverse Galois problem for domination polynomials. arXiv preprint arXiv:2611.37797v1, 2026. November 27, 2026.
[2] Lluis Eriksson. Universal star-clique chromatic Galois realization: Closing Morgan’s Problem 2, all finite abelian groups, Z/7Z, Z/8Z, Q8 , A4 , non-solvable A5 , and a domination
lift to (Z/2Z)5 . AIRR preprint ARR-2026-6EKG8GSSR38XZBPH (v1), https://airr.science/
papers/ARR-2026-6EKG8GSSR38XZBPH/, 2026. December 1, 2026.
[3] Gunter Malle and B. Heinrich Matzat. Inverse Galois Theory. Springer Monographs in
Mathematics. Springer-Verlag, Berlin, 1999.
[4] Kerri Morgan. Galois groups of chromatic polynomials. LMS Journal of Computation and
Mathematics, 15:281–307, 2012.
[5] Ronald C. Read. An introduction to chromatic polynomials. Journal of Combinatorial Theory,
4(1):52–71, 1968.
[6] I. R. Shafarevich. Construction of fields of algebraic numbers with given solvable Galois group.
Izvestiya Akademii Nauk SSSR, Seriya Matematicheskaya, 18:525–578, 1954.
[7] H. S. Wall. Polynomials whose zeros have negative real parts. American Mathematical Monthly,
52(6):308–322, 1945.
[8] H. S. Wall. Analytic Theory of Continued Fractions. D. Van Nostrand Company, New York,
1948.
9
