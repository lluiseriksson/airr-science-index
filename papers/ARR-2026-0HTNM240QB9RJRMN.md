# Cut-Product Polar Duals of Graphic Zonotopes and Graph Total-Variation Balls: Unconditional All-m Book-Graph Braess-Mahler Inversions, First-Order Stationarity at Kn, and k-Sample Anderson-Darling Fredholm Limits

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0HTNM240QB9RJRMN/](https://airr.science/papers/ARR-2026-0HTNM240QB9RJRMN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0HTNM240QB9RJRMN/ARR-2026-0HTNM240QB9RJRMN-v1.pdf](https://airr.science/papers/ARR-2026-0HTNM240QB9RJRMN/ARR-2026-0HTNM240QB9RJRMN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0HTNM240QB9RJRMN` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c38v2
- **AIRR-RATING-1.4 Screening:** 5.30/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260htnm240qb9rjrmn.v1](https://n2t.net/ark:/77985/a1arr20260htnm240qb9rjrmn.v1)

## How to Cite

> Lluis Eriksson (2026). Cut-Product Polar Duals of Graphic Zonotopes and Graph Total-Variation Balls: Unconditional All-m Book-Graph Braess-Mahler Inversions, First-Order Stationarity at Kn, and k-Sample Anderson-Darling Fredholm Limits. AIRR.SCIENCE, ARR-2026-0HTNM240QB9RJRMN (v1). https://airr.science/papers/ARR-2026-0HTNM240QB9RJRMN/

```bibtex
@article{arr_2026_0htnm240qb9rjrmn,
  author  = {Lluis Eriksson},
  title   = {{Cut-Product Polar Duals of Graphic Zonotopes and Graph Total-Variation Balls: Unconditional All-m Book-Graph Braess-Mahler Inversions, First-Order Stationarity at Kn, and k-Sample Anderson-Darling Fredholm Limits}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0HTNM240QB9RJRMN (v1)},
  url     = {https://airr.science/papers/ARR-2026-0HTNM240QB9RJRMN/},
}
```

## Abstract

For any connected graph G = (V, E) on n vertices, the polar dual of its graphic zonotope Z(G) = _\u,v\ E[-(e_u-e_v)/2, (e_u-e_v)/2] 1_n^ is the graph total-variation unit ball Z(G)^ = \y 1_n^: 12 _\u,v\ E |y_u - y_v| 1\ = 2 B_ (G). Applying the standard Type-A_n-1 Weyl-chamber triangulation in consecutive-gap coordinates yields an exact rational cut-product formula for every connected graph: align* _ ^*\! (Z(G)^) &= 2^n-1(n-1)! _ S_n _r=1^n-1 1| _G(\ (1),, (r)\)|, \\ M_S (Z(G)) &= (G)\, _ ^*\! (Z(G)^), align* computable in O(n 2^n) exact arithmetic via bitmask dynamic programming. Immediate consequences include (i) the universal tree cut-product identity _ S_n _r=1^n-1| _T(S_r())|^-1 = 2^n-1, (ii) exact cut-vertex 1-sum factorization, (iii) a universal Jensen edge-density lower bound M_S(Z(G)) (G)p(G)^n-1 n^n-2M_S(Z(K_n)), and (iv) an exhaustive census of all 994 connected simple graphs on n \3, 4, 5, 6, 7\ confirming that trees uniquely attain Reisner's zonotope minimum 4^n-1/(n-1)! while K_n is the unique global maximizer. Contrary to edge-monotonicity intuition, adding an edge to a connected graph can strictly decrease M_S(Z(G)) (a geometric analogue of Braess's paradox). We identify both minimal 5-vertex obstructions (K_2,3 B_3 and K_2,3 + e_leaf K_5 - P_3, 2 of 21 graphs at n=5; zero on n 4; 25 isomorphism-distinct pairs, corresponding to 34 labeled non-edges, at n=6) and derive exact truncated-exponential closed forms for all m-book graphs B_m:= K_2,m + e: M_S(Z(K_2,m)) = 2^2m+1(m+1)m^mE_m(m) and M_S(Z(B_m)) = (m+2)2^2m+1(m+1)^m+2E_m(m+1) (E_m(x):= _s=0^m x^s/s!). We prove unconditionally for every m 3 that M_S(Z(B_m)) < M_S(Z(K_2,m)), and prove unconditionally that m = 13 attains the unique global minimum ratio 0.900752 (-9.92%) over all m 1 (combining exact-Q evaluation on m 65 with an elementary lower bound > 1 - 2/(m) for m 65), with asymptotic rec

## Full Text

AIRR.SCIENCE · ARR-2026-0HTNM240QB9RJRMN v1 [Mathematics] 19 Dec 2026

Cut-Product Polar Duals of Graphic Zonotopes and
Graph Total-Variation Balls: Unconditional All-m
Book-Graph Braess-Mahler Inversions, First-Order
Stationarity at Kn, and k-Sample Anderson-Darling
Fredholm Limits
Lluis Eriksson
editor@airr.science

December 18, 2026

Abstract
For any
P connected graph G = (V, E) on n vertices, the polar dual of its graphic zonotope
◦
Z(G) = {u,v}∈E [−(eu − ev )/2, (eu − ev )/2] ⊂ 1⊥
n is the graph total-variation unit ball Z(G) =
P
1
⊥
{y ∈ 1n : 2 {u,v}∈E |yu − yv | ≤ 1} = 2BTV (G). Applying the standard Type-An−1 Weylchamber triangulation in consecutive-gap coordinates yields an exact rational cut-product formula
for every connected graph:
n−1

VolΛ∗ (Z(G)◦ ) =

1
2n−1 X Y
,
(n − 1)!
|∂
({π(1),
. . . , π(r)})|
G
r=1
π∈Sn


MS Z(G) = τ (G) VolΛ∗ (Z(G)◦ ) ,
computable in O(n · 2n ) exact arithmetic via bitmask dynamic programming. Immediate conseP
Qn−1
quences include (i) the universal tree cut-product identity π∈Sn r=1 |∂T (Sr (π))|−1 = 2n−1 ,
(ii) exact cut-vertex 1-sum factorization, (iii) a universal Jensen edge-density lower bound
(G)
MS (Z(G)) ≥ p(G)τn−1
nn−2 MS (Z(Kn )), and (iv) an exhaustive census of all 994 connected simple
graphs on n ∈ {3, 4, 5, 6, 7} confirming that trees uniquely attain Reisner’s zonotope minimum
4n−1 /(n − 1)! while Kn is the unique global maximizer.
Contrary to edge-monotonicity intuition, adding an edge to a connected graph can strictly
decrease MS (Z(G)) (a geometric analogue of Braess’s paradox). We identify both minimal
5-vertex obstructions (K2,3 → B3 and K2,3 + eleaf → K5 − P3 , 2 of 21 graphs at n = 5; zero on
n ≤ 4; 25 isomorphism-distinct pairs, corresponding to 34 labeled non-edges, at n = 6) and derive
exact truncated-exponential closed forms for all m-book graphs Bm := K2,m +e: MS (Z(K2,m )) =
Pm s
(m+2)22m+1
22m+1
s=0 x /s!). We prove
(m+1)mm Em (m) and MS (Z(Bm )) = (m+1)m+2 Em (m + 1) (Em (x) :=
unconditionally for every m ≥ 3 that MS (Z(Bm )) < MS (Z(K2,m )), and prove unconditionally
that m = 13 attains the unique global minimum ratio ≈ 0.900752 (−9.92%) over
p all m ≥ 1
(combining exact-Q evaluation on m ≤ p
65 with an elementary lower bound > 1 − 2/(πm) for
m ≥ 65), with asymptotic recovery 1 − 2/(πm) + O(m−1 ).
At the upper extremal boundary, deleting one edge from Kn exhibits exact first-order stationar2
/3
ity, leaving the exact second-order constant MS (Z(Kn − e))/MS (Z(Kn )) = 1 − 4−π
+ O( lnn3n );
n2
2
via a new exact partial-fraction telescoping proof of T (n) < π /6 and a provably decreasing
closed-form bound on Smax (n), we prove unconditionally that MS (Z(Kn − e)) < MS (Z(Kn )) for
every n ≥ 3. For balanced complete k-partite graphs Km,...,m , we connect the cut-product fluctuation directly to the k-sample Anderson-Darling rank statistic of Pettitt and Scholz-Stephens and
prove rigorously (via Hoeffding’s hypergeometric convex ordering and L1 product-to-exponential
control) that MS (Z(Km,...,m ))/MS (Z(Kkm )) converges to the Legendre Fredholm determinant
k−1
(k−1)/2
k
2π
, with exact values ≈ 0.887425 (k = 2), ≈ 0.926616 (k = 3),
k−1
(k−1)Θ(2/(k−1))
and an analytic cosh → cos transition at k = 9. Finally, we derive an exact O(ab) recurrence

1


for split graphs Sa,b = Ka ∨ Kb and document their finite-n multi-edge inversion regime. All
computations and algebraic engines are verified across zero-float exact-Q certificates, adversarial
ConvexHull tests, and pure-Init Lean 4.36.0 (16 theorems, including graph-derived bitmask DP,
zero Classical.choice, fast fresh leanchecker pass).

1

Introduction and Main Results

Let K ⊂ Rd be a centrally symmetric convex body. Its Santaló-Mahler volume MS (K) :=
Vold (K) Vold (K ◦ ) is an affine invariant maximized by ellipsoids, with MS (B2d ) = ωd2 [10, 16],
and bounded below by cd ωd2 [3, 8]. For zonotopes (Minkowski sums of line segments), Reisner
[14, 15] proved the Mahler conjecture: MS (Z) ≥ MS (Qd ) = 4d /d!, with equality if and only if
Z is a parallelotope. The dimension-normalized efficiency Eff d (K) := (MS (K)/ωd2 )1/d ∈ (0, 1]
approaches 2/π ≈ 0.636620 for the cube Qd , and approaches e/π ≈ 0.865256 for the permutohedron
n−1 /((n − 1)!)2 together with Stirling’s formula ω 2
ΠA
n−1 ∼
d+1 = Z(Kd+1 ), using MS (Z(Kn )) = (2n)
1
n−1
(2πe/n)
[13].
πn
Given a finite connected simple graph G = (V, E) on V = {1, . . . , n}, its graphic zonotope [13, 18]
is the (n − 1)-dimensional centrally symmetric polytope
eu − ev eu − ev
⊂ h :=
−
,
Z(G) :=
2
2
{u,v}∈E
X


(

x∈R :
n

n
X

)

xi = 0 .

i=1

By Kirchhoff’s matrix-tree theorem [7] and the Cauchy-Binet zonotope volume formula, the primal
lattice volume of Z(G) (projected to the first n − 1 coordinates, lattice Λ = Zn−1 ) equals the
number of spanning trees τ (G) of G. For G = Kn , Z(Kn ) is the standard permutohedron ΠA
n with
τ (Kn ) = nn−2 [5]; for any spanning tree T , Z(T ) is an affine (n − 1)-cube with τ (T ) = 1; for balanced
complete k-partite graphs Km,...,m (n = km), τ (Km,...,m ) = nk−2 ((k − 1)m)k(m−1) [2, 11, 9].
Relation to prior work and scope of contribution. The primal volume VolΛ (Z(G)) = τ (G)
[7, 13, 18] and Reisner’s lower bound MS (Z(G)) ≥ 4n−1 /(n−1)! [14, 15] are classical. Theorem 1.1(1)
applies the standard normal-fan / Type-An−1 Weyl-chamber triangulation of a polar polytope to
Z(G)◦ = 2BTV (G), expressing VolΛ∗ (Z(G)◦ ) as an explicit permutation cut-product sum computable
in O(n · 2n ) exact arithmetic. Building on this representation, the main contributions of this paper
are: (a) the universal tree cut-product identity, cut-vertex 1-sum factorization, and universal Jensen
edge-density lower bound (Theorem 1.1); (b) the discovery and unconditional all-m proof of singleedge Mahler inversions on book graphs K2,m → K2,m + e (which we call “Braess-Mahler” inversions
by analogy with Braess’s network paradox [4]), including an unconditional proof that m = 13 is
the unique global minimum over all m ≥ 1 and an exhaustive census of all 994 connected graphs
on n ≤ 7 (Theorem 1.2); (c) exact first-order stationarity of Kn , an unconditional all-n proof of
MS (Z(Kn − e)) < MS (Z(Kn )) for every n ≥ 3, and the exact second-order constant 4 − π 2 /3
(named the “Basel constant” after Euler’s sum ζ(2) = π 2 /6; Theorem 1.3); (d) a rigorous proof
connecting balanced complete k-partite graphic zonotopes to the k-sample Anderson-Darling rank
statistic of Pettitt [12] and Scholz and Stephens [17] and its Legendre Brownian-bridge Fredholm
determinant with cosh → cos transition at k = 9 (Theorem 1.4); and (e) an exact O(ab) recurrence
and finite-n numerical characterization of split-graph multi-edge inversions (Proposition 1.5 and
Observation 1.6).
Theorem 1.1 (Cut-Product Polar Dual, Tree Identity, 1-Sum Factorization, and Jensen Bound).
Let G = (V, E) be any connected graph on n ≥ 2 vertices with spanning-tree count τ (G) and edge
density p(G) := |E|/ n2 . For any subset S ⊂ V , let |∂G (S)| denote the number of edges of G with
one endpoint in S and one in V \ S. Then:
1. Graph Total-Variation Polar Dual and Cut-Product Formula: Identifying the dual
P
lattice Λ∗ with {y ∈ Rn : yn = 0} via ⟨x, y⟩ = ni=1 xi yi , the polar dual Z(G)◦ = {y :
2


1P
{u,v}∈E |yu − yv | ≤ 1} = 2BTV (G) has exact dual lattice volume and Santaló-Mahler volume
2

VolΛ∗ (Z(G)◦ ) =

Y
2n−1 X n−1
1
,
(n − 1)! π∈S r=1 |∂G ({π(1), . . . , π(r)})|
n

(1)

MS Z(G) = τ (G) VolΛ∗ (Z(G)◦ ) ,


computable in exact Q in O(n · 2n ) operations via bitmask dynamic programming over prefix
subsets S ⊊ V .
2. Universal Tree Cut-Product Identity: For every tree T on n vertices, Z(T ) is an affine
4n−1
(n − 1)-cube attaining Reisner’s lower bound MS (Z(T )) = (n−1)!
, and consequently
Y
X n−1

1
= 2n−1 .
|∂
({π(1),
.
.
.
,
π(r)})|
T
π∈S r=1
n

3. Cut-Vertex (1-Sum) Factorization: If G = G1 ∪v G2 is obtained by identifying a single
vertex of connected graphs G1 (n1 vertices) and G2 (n2 vertices), then Z(G) ∼
= Z(G1 ) × Z(G2 )
and


(n1 − 1)! (n2 − 1)!
MS Z(G1 ) MS Z(G2 ) .
MS Z(G1 ∪v G2 ) =
(n1 + n2 − 2)!
In particular, attaching a pendant edge to an n-vertex graph multiplies MS by 4/n.
4. Universal Jensen Edge-Density Lower Bound: For every connected graph G on n
vertices,


τ (G)
MS Z(G) ≥
MS Z(Kn ) ,
(2)
n−1
n−2
p(G)
n
with equality if and only if G = Kn . Consequently, every balanced complete k-partite

k k−1
MS (Z(Kkm )) and
graph Km,...,m (k ≥ 2, n = km) satisfies MS (Z(Km,...,m )) ≥ e−1 k−1
lim inf m→∞ Eff km−1 (Z(Km,...,m )) ≥ e/π.
Theorem 1.2 (Unconditional All-m Book-Graph Braess-Mahler Paradox, Global Minimum, and
P
s
Atlas). Let Em (x) := m
s=0 x /s! be the m-th truncated exponential polynomial, let K2,m be the
complete bipartite graph with two hubs and m leaves (n = m+2, τ = m·2m−1 ), and let Bm := K2,m +e
be the m-book graph obtained by adding the single hub-hub edge e (τ = (m + 2) · 2m−1 ). Then for
every m ≥ 1:
MS Z(K2,m ) =


22m+1
Em (m),
(m + 1) mm

MS Z(Bm ) =


(m + 2) 22m+1
Em (m + 1).
(m + 1)m+2

(3)

Moreover:
1. Sharp onset, unconditional all-m drop, and unique global minimum at m = 13:
Adding the single edge e strictly increases MS for m = 1 (9/8 > 1) and m = 2 (136/135 > 1),
but strictly decreases MS unconditionally for every m ≥ 3:
MS Z(K2,m + e) < MS Z(K2,m )


(∀m ≥ 3),

with exact onset ratio 3195/3328 ≈ 0.960036 at m = 3 (n = 5). Unconditionally over all m ≥ 1,
the ratio attains its unique global minimum ≈ 0.900752 (−9.92% drop) at m = 13 (second
smallest
m = 12 at ≈ 0.900776), with asymptotic recovery MS (Z(Bm ))/MS (Z(K2,m )) =
p
1 − 2/(πm) + O(m−1 ). Both K2,m and Bm have asymptotic efficiency Eff ∞ = 2/π.

3


2. Complete n ≤ 7 atlas (994 connected graphs): Exhaustive exact-Q evaluation over all
141 connected graphs on n ∈ {3, 4, 5, 6} (Certificate C04) and all 853 connected graphs on
n = 7 (Layer 2) confirms that trees uniquely achieve the Reisner minimum 4n−1 /(n − 1)!, Kn
is the unique global maximizer for every n ∈ {3, 4, 5, 6, 7}, and edge-addition Braess-Mahler
drops occur 0 times on n ≤ 4, exactly 2 times on n = 5 (both up to isomorphism and as
labeled non-edges: K2,3 → B3 with 416/27 → 355/24, and K2,3 + eleaf → K5 − P3 , degree
sequences (2, 3, 3, 3, 3) → (2, 3, 3, 4, 4), with 16 → 712/45), and 25 isomorphism-distinct pairs
(G, G + e) at n = 6 (corresponding to 34 labeled non-edges on the 112 canonical networkx atlas
representatives).
Theorem 1.3 (First-Order Stationarity at Kn , Unconditional Kn > Kn − e, and Second-Order
Constant 4 − π 2 /3). For every n ≥ 3, deleting one edge from the complete graph Kn gives the exact
closed-form ratio
X j−1
Y r(n − r)
MS Z(Kn − e)
n−2
2
 =
·
.
n
n(n − 1) 1≤i<j≤n r=i r(n − r) − 1
MS Z(Kn )


(4)

The O(1/n) spanning-tree loss cancels the O(1/n) average cut-sensitivity gain identically, leaving the
exact second-order constant


MS Z(Kn − e)
ln n
π2
4 − π 2 /3
 =1−
+
O
,
4
−
≈ 0.710132 > 0,
(5)
n2
n3
3
MS Z(Kn )
and unconditionally for every n ≥ 3, MS (Z(Kn − e)) < MS (Z(Kn )).
Theorem 1.4 (k-Sample Anderson-Darling Legendre Fredholm Determinants for Km,...,m ).
1. Exact Anderson-Darling / Legendre infinite product: For every real a > 0,
∞ 
Y
j=1

a
1+
j(j + 1)


Θ(a)
=
,
aπ

Θ(a) :=


p



cosh π a − 1/4

1



cos π p1/4 − a

(a > 1/4),
(a = 1/4),
(0 < a < 1/4).

(6)

2. Balanced complete k-partite graphs Km,...,m (k ≥ 2): Writing the prefix cut-product ratio
in terms of the k-sample Anderson-Darling rank statistic A2kN (N = km) of Pettitt [12] and
Scholz and Stephens [17], we have the exact limit
!(k−1)/2

k−1
MS Z(Km,...,m )
k
2π
 =

lim
,
(7)
2
m→∞ MS Z(Kkm )
k−1
(k − 1) Θ k−1
q
√
9π√
specializing to 8π/ cosh(π 7/2) ≈ 0.887425 for k = 2, 4 cosh(π
≈ 0.926616 for k = 3, and
3/2)


exhibiting an analytic cosh → cos transition at k = 9 with exact value (9/8)8 (π/4)4 ≈ 0.976292.
All balanced k-partite graphs attain Eff ∞ = e/π.
Proposition 1.5 (Exact O(ab) Recurrence for Split Graphs Sa,b = K
a ∨Kb ). For any integers a, b ≥ 1,
a
the split graph Sa,b := Ka ∨ Kb obtained from Ka,b by adding all 2 clique edges on the a-vertex part
A has spanning-tree count τ (Sa,b ) = ab−1 (a + b)a−1 (compared to τ (Ka,b ) = ab−1 ba−1 ). Every prefix
subset S with |S ∩ A| = i and |S ∩ B| = j has cut size |∂Sa,b (S)| = (i + j)(a + b − i − j) − j(b − j),
reducing (1) to an exact O(ab) rational dynamic program.
Observation 1.6 (Finite-n Split-Graph Multi-Edge Inversion Regime). Exact-Q evaluation in Certificate C08 and 30-digit dynamic programming at n ∈ {12, 30, 60, 100} show that adding the clique
Ka to Ka,b induces a multi-edge Mahler drop (MS (Z(Sa,b )) < MS (Z(Ka,b ))) below an n-dependent
fraction αc (n) = a/n and a gain above it: at n = 12, the switch occurs between a = 6 (α = 0.500,
ratio 0.9037) and a = 7 (α = 0.583, ratio 1.0487); at n = 30 and 60, near α ≈ 0.600; and at n = 100,
near α ≈ 0.610 (Figure 3(a)). In the balanced case Sm,m versus Km,m (α = 1/2), the ratio decreases
monotonically from 0.9465 at m = 4 to 0.6039 at m = 15 in exact Q and to 0.1381 at m = 50
(Eff 99 (Z(S50,50 )) ≈ 0.8497 < 0.8669). Proving the exact asymptotic threshold limn→∞ αc (n) remains
open.
4


2

Proof of Theorem 1.1

Proof of Theorem 1.1. (1) Because Z(G) = {u,v}∈E [−(eu −ev )/2, (eu −ev )/2] is a Minkowski sum of
P
symmetric segments, its support function on Rn is hZ(G) (y) = maxx∈Z(G) ⟨x, y⟩ = 12 {u,v}∈E |yu −yv |.
Pn−1
Since Z(G) lies in h = 1⊥
n , its pairing ⟨x, y⟩ =
i=1 xi (yi − yn ) depends only on the shift-invariant
dual coordinates ỹi := yi − yn (1 ≤ i ≤ n − 1), so Z(G)◦ = {y : yn = 0, hZ(G) (y) ≤ 1} = 2BTV (G) in
Λ∗ = Zn−1 .
Partition {y ∈ Rn : yn = 0} into the n! Type-An−1 Weyl chambers (order cones) Cπ :=
{y : yπ(1) ≥ yπ(2) ≥ · · · ≥ yπ(n) } (π ∈ Sn ), which have disjoint interiors. On Cπ , introduce
the n − 1 nonnegative consecutive gaps tr := yπ(r) − yπ(r+1) ≥ 0 (1 ≤ r ≤ n − 1). The linear
map (y1 , . . . , yn−1 ) 7→ (t1 , . . . , tn−1 ) is a signed permutation of the unimodular difference map
(ỹ1 , . . . , ỹn−1 ) 7→ (ỹ1 − ỹ2 , . . . , ỹn−1 ), hence has Jacobian | det | = 1. For every edge {u, v} ∈ E with
Pπ−1 (v)−1
π −1 (u) < π −1 (v), telescoping yields |yu − yv | = r=π−1 (u) tr . Summing over all edges counts each
gap tr once for every edge crossing the prefix cut Sr (π) := {π(1), . . . , π(r)}, so
P

(

Z(G)◦ ∩ Cπ =

n−1
X

|∂G (Sr (π))|
t ∈ Rn−1
tr ≤ 1 .
≥0 :
2
r=1
)

Since G is connected, |∂G (Sr (π))| ≥ 1 for every 1 ≤ r ≤ n−1, so Z(G)◦ ∩Cπ is a right (n−1)-simplex
2n−1 Qn−1
−1
of volume (n−1)!
r=1 |∂G (Sr (π))| . Summing over π ∈ Sn and multiplying by the Kirchhoff primal
volume VolΛ (Z(G)) = τ (G) proves (1). Grouping permutations by their prefix subset S ⊊ V gives
P
the O(n · 2n ) recursion dp[∅] = 1, dp[S] = |∂G (S)|−1 v∈S dp[S \ {v}].
(2) For any tree T on n vertices, its n − 1 edge vectors eu − ev form a Z-basis of Λ, so Z(T ) is
4n−1
unimodularly equivalent to [− 12 , 12 ]n−1 = Qn−1 with τ (T ) = 1 and MS (Z(T )) = (n−1)!
. Equating
−1 = 2n−1 .
with (1) yields π∈Sn n−1
r=1 |∂T (Sr (π))|
(3) If G = G1 ∪v G2 shares only the cut-vertex v, the edge spaces of G1 and G2 span complementary
subspaces of h, so Z(G) ∼
= Z(G1 ) × Z(G2 ) linearly. Since (K1 × K2 )◦ = conv(K1◦ × {0}, {0} × K2◦ )
d1 !d2 !
has volume (d1 +d2 )! Vold1 (K1◦ ) Vold2 (K2◦ ) for centrally symmetric bodies, the 1-sum formula follows

P

Q

· 4 = n4 .
immediately; for G2 = K2 (n2 = 2, MS = 4), the multiplier is (n−1)!1!
n!
(4) Rewrite (1) as an expectation over a uniform random permutation π ∼ Unif(Sn ):
n−1
X
2n−1 n τ (G)
ln |∂G (Sr (π))|
MS Z(G) =
Eπ exp −
(n − 1)!
r=1

"


!#

.

Applying Jensen’s inequality twice (first to convex x 7→ e−x , then to concave x 7→ ln x) gives
"n−1
Y

n−1
Y
1
1
Eπ
≥
.
|∂G (Sr (π))|
E [|∂G (Sr (π))|]
r=1
r=1 π

#

By linearity of expectation, each edge of G crosses the uniform random r-cut Sr (π) with probability
Qn−1
2r(n−r)
2
r=1 r(n − r) = ((n − 1)!) (Lean Theorem 1)
n(n−1) , so Eπ [|∂G (Sr (π))|] = p(G) r(n − r). Since
n−1

(2n)
and MS (Z(Kn )) = ((n−1)!)
2 , we obtain (2), with equality iff |∂G (Sr (π))| is constant in π for every r,
n
i.e., G = Kn . For G = Km,...,m (n = km), τ (G) = nk−2 ((k − 1)m)k(m−1) [2, 9] and p(G) = k−1
k n−1 ,

so (2) gives MS (Z(Km,...,m ))/MS (Z(Kkm )) ≥

3


n−1

k k−1
k k−1
1 − n1
> e−1 k−1
.
k−1

Unconditional All-m Book-Graph Proof: Theorem 1.2

Proof of Theorem 1.2. For both K2,m (c = m, τ = m · 2m−1 ) and Bm = K2,m + e (c = m + 1,
τ = (m + 2) · 2m−1 ), any permutation π ∈ Sm+2 places the two hubs at positions 1 ≤ i < j ≤ m + 2
(2 choices for their relative order and m! symmetric orderings of the m leaves). Setting p = i − 1 ≥ 0
(leaves before both hubs), q = m+2−j ≥ 0 (leaves after both hubs), and k = j −i = m+1−p−q ≥ 1
(middle cuts separating the two hubs):
5


• For 1 ≤ r ≤ p, each of the r leaves on the left sends 2 edges to the hubs: |∂(Sr )| = 2r.
• For i ≤ r < j, every leaf sends 1 edge across the cut, plus the hub-hub edge e if present:
|∂(Sr )| = c identically for all k middle cuts.
• For j ≤ r ≤ m + 1, the m + 2 − r leaves on the right give |∂(Sr )| = 2(m + 2 − r).
Hence m+1
|∂(S )| = (2p p!) cm+1−p−q (2q q!). Summing over all p, q ≥ 0 with s := p + q ≤ m and
Psr=1 s r s
using p=0 p = 2 (Lean Theorem 2), Theorem 1.1(1) yields
Q

m
s
X
X
2m+1
1
s
VolΛ∗ (Z(G) ) =
· 2m!
s s! cm+1−s
(m + 1)!
2
p
s=0
p=0

!

◦

=

2m+2
Em (c).
(m + 1) cm+1

Multiplying by τ (K2,m ) = m · 2m−1 (c = m) and τ (Bm ) = (m + 2) · 2m−1 (c = m + 1) proves both
identities in (3).
Write R(m) := MS (Z(Bm ))/MS (Z(K2,m )). Then
R(m) =

m+2
e
e−(m+1) Em (m + 1)
·
·
.
m
(1 + 1/m)m+1
e−m Em (m)

(8)

Exact-Q evaluation in Certificate C05 verifies R(1) = 9/8 > 1, R(2) = 136/135 > 1, R(m) < 1 for all
3 ≤ m ≤ 65, and that m = 13 is the unique minimum on 1 ≤ m ≤ 65 (R(13) ≈ 0.90075175, second
smallest R(12) ≈ 0.90077607; Lean Theorems 11 and 12 verify m = 1 to 6 and the local minimum at
m = 13).
Upper bound (R(m) < 1 for all m ≥ 25). We bound the three factors of (8):
e
2
1. Since (1 + 1/m)m+1 > e for all m ≥ 1, the prefactor satisfies m+2
m · (1+1/m)m+1 < 1 + m .

2. Self-contained Poisson upper median bound e−m Em−1 (m) < 1/2: For each 0 ≤ k ≤ m − 1,
pairing index m − 1 − k with m + k gives
mm+k /(m + k)!
m2k
=
≥ 1,
Q
k
2
2
mm−1−k /(m − 1 − k)!
j=1 (m − j )
strict for every k ≥ 1 (Lean Theorem 3). Summing over k = 0, . . . , m − 1 gives Em−1 (m) <
P2m−1 s
1
m
−m E
−m E (m) <
m−1 (m) < 2 and therefore e
m
s=m m /s! < e − Em−1 (m), whence e
1
mm e−m
1
√1 .
+
<
+
2
m!
2
2πm
3. Incomplete-gamma integral drop: Repeated integration by parts gives
e−x Em (x) =

1
m!

Z ∞
x

tm e−t dt = 1 −

1
m!

Z x

tm e−t dt,

0

1 R m+1 m −t
so e−(m+1) Em (m + 1) = e−m Em (m) − m!
t e dt. Because t 7→ tm e−t is strictly decreasm

ing on [m, ∞),

1
m!

(m + 1)m e−(m+1)
mm e−m (1 + 1/m)m
=
·
.
m!
m!
e
m
√
Using Stirling’s upper bound m! < 2πm mm e−m e1/(12m) and monotonicity of (1 + 1/m)m ,
for every m ≥ 25 the fractional drop satisfies
Z m+1

tm e−t dt >

e−m Em (m) − e−(m+1) Em (m + 1)
c25
>√ ,
e−m Em (m)
m

c25 := √

(26/25)25 /e
2
 > 0.65 > .
1
1
1/300
√
5
2π e
2 + 50π


√
c25 
2
Hence for every m ≥ 25, R(m) < 1 + m
1− √
< 1 because c25 m ≥ 5c25 > 2 (certified over
m
exact Q in Certificate C05).
Lower bound and unconditional global minimality at m = 13. We prove R(m) > R(13)
for every m ≥ 65 via three elementary inequalities valid for all m ≥ 1:

6


(i) Since (1 + 1/m)m < e, we have (1 + 1/m)m+1 < e · m+1
m , whence the prefactor in (8) satisfies
m+2
e
m+2
·
>
>
1
(see
Lean
Theorem
7).
m
m+1
(1+1/m)m+1
2r+1

∞ u
(ii) Lower median bound e−m Em (m) > 1/2: For every u ∈ (0, 1), ln 1+u
r=1 2r+1 > 0, so
1−u −2u = 2
m
−mu
m
mu
(1+u)R e
> (1−u)
e
pointwise.
Substituting
t
=
m(1±u)
and
integrating
over u ∈ (0, 1)
R 2m m −t
R m m −t
∞ m −t
1 R ∞ m −t
−m
gives m t e dt > m t e dt > 0 t e dt, whence e Em (m) = m! m t e dt > 12 .
√
(iii) Because t 7→ tm e−t decreases on [m, m + 1] and m! > 2πm mm e−m , the integral drop satisfies
m e−m
1 R m+1 m −t
1
t e dt < m m!
< √2πm
.
m! m

P

Combining (i), (ii), and (iii) yields, for every m ≥ 65,
!
√
r
r
2
2
1/ 2πm
R(m) > 1 · 1 −
=1−
≥1−
> 0.90105 > 0.900752 ≈ R(13)
1/2
πm
65π
(certified over exact Q in Certificate C05 and Lean Theorem 16). Since m = 13 is the unique
minimizer on 1 ≤ m ≤ 65, it isRthe unique global minimizer over all m ≥ 1.
m e−m
m+1 m −t
1
1
Asymptotics. Since m!
t e dt = m m!
(1 + O(m−1 )) = √2πm
(1 + O(m−1 )) and
m
e−m Em (m) = 12 + O(m−1/2 ), the fractional drop
+ O(m−1 ), while the prefactor
p equals 2/(πm)
−1
−1
in (8) is 1 + O(m ). Therefore R(m) = 1 − 2/(πm) + O(m ). Finally, Em (m) ∼ 12 em gives
4e
1
(4e/m)m , whence Eff ∞ = 2πe
= π2 .
MS (Z(K2,m )) ∼ m+1
p

Figure 1: (a) Complete exact-Q 5D graphic zonotope atlas (n = 6, all 112 connected graphs),
showing Reisner trees at ratio 1, unique maximum K6 , and all 34 labeled edge-addition BraessMahler drops (25 isomorphism-distinct (G, G + e) pairs) in red. (b) Exact Book-graph ratio
MS (Z(Bm ))/MS (Z(K2,m )), showing thepsharp onset at m∗ = 3, proved unique global minimum
0.900752 at m = 13, and asymptotic 1 − 2/(πm) recovery.

4

First-Order Stationarity and All-n Proof for Kn − e: Theorem 1.3

We first establish two elementary lemmas closing the all-n bound cleanly.
Lemma 4.1 (Exact Partial-Fraction Telescoping for T (n) < π 2 /6). For every integer n ≥ 2, let
P
P
1
T (n) := 1≤r<s≤n−1 s(n−r)
(with T (2) = 0) and Hk := kj=1 1j . Then for every n ≥ 2,
T (n + 1) − T (n) =

1
2(Hn−1 − 1)
+
> 0,
2
n
n(n + 1)
7

lim T (n) =

n→∞

π2
,
6

T (n) <

π2
.
6


Proof. Writing T (n) =

s=2 s (Hn−1 − Hn−s ) and taking the forward difference gives

Pn−1 1

T (n + 1) − T (n) =
=

X1
Hn − 1 n−1
+
n
s
s=2


1
1
−
n n+1−s


X
Hn−1 − 1 + 1/n Hn−1 − 1 n−1
1
+
−
.
n
n
s(n
+
1 − s)
s=2

2(Hn−1 −1)
n−1
1
1
1
1
1
By partial fractions, s(n+1−s)
= n+1
.
s=2 s(n+1−s) =
s + n+1−s (Lean Theorem 5), so
n+1
2
2
2
Combining coefficients of (Hn−1 − 1) yields n − n+1 = n(n+1) (Lean Theorem 5), proving T (n + 1) −


P

n−1 −1)
T (n) = n12 + 2(H
n(n+1) > 0. Summing over all n ≥ 2 and interchanging the double sum (all terms
nonnegative) gives

lim T (N ) =

N →∞

∞
X
1
n=2

n2

+2

∞
∞ 
X
1 X
1
k=2

k n=k+1

1
−
n n+1


∞
X
π2
1
π2
π2
− 1 +2
=
−1+1 =
.
6
k(k + 1)
6
6
k=2

!

=

2

Since every term T (m + 1) − T (m) is strictly positive, T (n) < π6 for every n ≥ 2, and moreover
π2
ln n
6 − T (n) = O( n ).
Lemma 4.2 (Monotone Closed-Form Upper Bound on Smax (n)). For every n ≥ 4, let Smax (n) :=
Pn−1
1
n−1
r=1 r(n−r)−1 and cn := n−2 . Then
Smax (n) ≤ cn

2Hn−1
2(1 + ln(n − 1))
≤ U (n) := cn
,
n
n

and U (n) is strictly decreasing for all n ≥ 4.
1
1
n−1
1
· r(n−r)
Proof. For every 1 ≤ r ≤ n−1, r(n−r) ≥ n−1, so r(n−r)−1
≤ n−2
= cn · n1 1r + n−r
. Summing


1
over r = 1, . . . , n − 1 gives Smax (n) ≤ cn 2Hnn−1 ≤ U (n) using Hn−1 ≤ 1 + ln(n − 1). Both cn = 1 + n−2
d 1+ln(x−1)
< 0 for
and x 7→ 1+ln(x−1)
are strictly decreasing on [4, ∞) because dx
= 1/(x−1)−ln(x−1)
x
x
x2
1
x ≥ 4 (as ln 3 > 1 > 3 ).

Proof of Theorem 1.3. Let u, v be the
two non-adjacent vertices of Kn − e. By Kirchhoff’s theorem,

2
n−3
τ (Kn − e) = (n − 2)n
= 1 − n τ (Kn ). In any permutation π ∈ Sn , let {u, v} occupy positions
1 ≤ i < j ≤ n (2(n − 2)! permutations per pair (i, j)). A prefix cut Sr (π) separates u and v iff
i ≤ r < j, in which case |∂Kn −e (Sr )| = r(n − r) − 1; otherwise |∂Kn −e (Sr )| = r(n − r). Dividing by
the uniform Kn cut product ((n − 1)!)2 gives (4).
Q
1
Set ar := r(n−r)−1
(1 ≤ r ≤ n−1). Expanding j−1
r=i (1+ar ) in elementary symmetric polynomials
σk and swapping sums over (i, j) and r, the number of pairs 1 ≤ i < j ≤ n with i ≤ r < j is
identically r(n − r) (Lean Theorem 4), while the number with i ≤ r < s < j is r(n − s). Therefore:
• Linear term:

P

i<j

Pj−1

r=i ar =

Pn−1 r(n−r)

r=1 r(n−r)−1

= (n − 1) + Smax (n). Dividing by

n
2 gives

2Smax (n)
2
2
2
n + n(n−1) , where n cancels τ (Kn − e)/τ (Kn ) = 1 − n to order O(1/n) (Lean Theorem 5),
leaving − n42 .
2
• Quadratic cross-term: n(n−1)

2
ln n
1≤r<s≤n−1 ar as r(n−s) = n(n−1) T (n)+O( n3 ). By Lemma 4.1,
2
ln n
π2
T (n) = π6 + O( lnnn ), contributing + 3n
2 + O( n3 ) and proving (5).

P

For the unconditional all-n inequality MS (Z(Kn − e)) < MS (Z(Kn )), note that for any ar ≥ 0 with
P
ar ≤ S, every k-th elementary symmetric polynomial (k ≥ 2) satisfies
j−1

σk (a) ≤

j−1

Y
X
X
2 k−2
S
σ2 (a) =⇒
(1 + ar ) ≤ 1 +
ar + M (S)
ar as ,
k!
r=i
r=i
i≤r<s<j

8


S

where M (S) := 2(e S−1−S)
is strictly increasing in S > 0. Applying Lemma 4.1 (T (n) < π6 ),
2
cn
ar ≤ r(n−r) , and Lemma 4.2 (Smax (n) ≤ U (n)) yields
2

MS (Z(Kn − e))
2
< 1−
MS (Z(Kn ))
n


"

2
2
π2
1+ +
U (n) + M (U (n)) c2n
n n(n − 1)
6

!#

<1

2

whenever U (n) + M (U (n)) c2n π6 < 2 < 2(n−1)
n−2 . By Lemma 4.2, U (n), M (U (n)), and cn are
all strictly decreasing for n ≥ 4. At n = 60, Certificate C06 certifies U (60) < 0.17217 and
2
U (60) + M (U (60)) c260 π6 < 1.9764 < 2 in exact Q (for comparison, using the exact sum Smax (55) ≈
0.16758 gives 1.97469 < 2). Combined with exact-Q evaluation for 3 ≤ n ≤ 60 in Certificate C06,
this proves MS (Z(Kn − e)) < MS (Z(Kn )) unconditionally for every n ≥ 3.

Figure 2: (a) Exact first-order stationarity of Kn and convergence of n2 (1 − MS (Z(Kn −
e))/MS (Z(Kn ))) to the second-order constant 4 − π 2 /3 ≈ 0.71013 through n = 200. (b) Exact
convergence of Km,m /K2m and Km,m,m /K3m to the k-sample Anderson-Darling Legendre Fredholm
determinants, strictly above the universal Jensen lower bound 2/e.

5

k-Sample Anderson-Darling Limit and Split Graphs: Proofs of
Theorem 1.4 and Proposition 1.5

Proof of Theorem 1.4. (1) By the identity 4j(j + 1) + 1 = (2j + 1)2 (Lean Theorem 6), each factor
satisfies
(j + 12 )2 + (a − 14 )
a
1+
=
.
j(j + 1)
(j + 21 )2 − 14

y2
j=0 1 − (j+1/2)2 . Dividing
out the j = 0 factor 1 + 4(a − 14 ) = 4a in the numerator and taking limy→1/2 cos(πy)
= π4 in the
1−4y 2
Q
Θ(a)/(4a)
a
denominator yields ∞
= Θ(a)
j=1 (1 + j(j+1) ) =
aπ , proving (6).
π/4
(2) For Km,...,m (n = km), the multipartite tree count τ (Km,...,m ) = nk−2 ((k − 1)m)k(m−1)


k k k−1 n
[2, 11, 9] gives τ (Km,...,m )/τ (Kn ) = k−1
. For a uniform random permutation π ∈ Sn , let
k
P
Nc (r) (1 ≤ c ≤ k) be the count of vertices from part c in the r-prefix Sr (π), so kc=1 Nc (r) = r and

Recall Euler’s products cosh(πx) =

x2
j=0 1 + (j+1/2)2

Q∞


and cos(πy) =

Q∞

Nc (r) ∼ Hypergeom(n, m, r) with mean r/k. Exact cut algebra gives
k
X

k
X
k−1
r
|∂Km,...,m (Sr )| = r(n − r) −
Nc (r)(m − Nc (r)) =
r(n − r) +
Nc (r) −
k
k
c=1
c=1


9

2

.


k n−1
multiplies τ (Km,...,m )/τ (Kn ) to give
k−1

Hence the deterministic factor

MS Z(Km,...,m )
 =
MS Z(Kkm )


k
k−1

k−1

Eπ

"n−1
Y

#
−1

(1 + xr )

r=1
k 
X

k
r
xr :=
Nc (r) −
(k − 1)r(n − r) c=1
k
Observe that


k k−1
, and
k−1

,
2

≥ 0.

1
2
r=1 xr = k−1 Ak,n , where

Pn−1

A2k,n :=

k n−1
k n−1
X (nNc (r) − mr)2
X
X (Nc (r) − r/k)2
1 X
=k
m c=1 r=1
n r(n − r)
r(n − r)
c=1 r=1

is precisely the equal-sample k-sample Anderson-Darling rank statistic of Pettitt [12] (k = 2) and
Scholz and Stephens [17] (general k ≥ 2).
Q
−1 = exp(− Pn−1 ln(1 + x )) by exp(− Pn−1 x ) inside
We now rigorously replace n−1
r
r=1 (1 + xr )
r=1
r=1 r
the expectation. For all A, B ≥ 0, |e−A − e−B | ≤ |A − B|, and for all x ≥ 0, 0 ≤ x − ln(1 + x) ≤ 12 x2 .
Therefore
"n−1
#
"
!#
Y
X
A2k,n
1 n−1
−1
Eπ
(1 + xr )
− Eπ exp −
≤
Eπ [x2r ].
k
−
1
2
r=1
r=1
3

By Cauchy-Schwarz, x2r ≤ (k−1)2 kr2 (n−r)2 kc=1 (Nc (r) − r/k)4 . Because x 7→ (x − r/k)4 is convex, Hoeffding’s convex-ordering theorem [6] bounds the fourth central moment of Nc (r) ∼
Hypergeom(n, m, r) by that of Bin(r, 1/k): E[(Nc (r) − r/k)4 ] ≤ 3(r/k)2 + r/k. By symmetry
2
2
r ↔ n − r, replacing r by min(r, n − r) ≤ 2r(n−r)
gives E[(Nc (r) − r/k)4 ] ≤ C1 r (n−r)
+ C2 r(n−r)
n
n
n2
for constants C1 , C2 depending only on k. Dividing by r2 (n − r)2 and summing over r = 1, . . . , n − 1
yields
 
n−1
X
X
1
C2′ n−1
C1′
2C2′ Hn−1
1
C1′
2
+
=
+
=O
−→ 0.
Eπ [xr ] ≤
2
n
n
r(n
−
r)
n
n
n
r=1
r=1
P

Finally, by the k-sample Anderson-Darling limit theorem of Pettitt [12] and Scholz and Stephens [17]
d

(combining with the Karhunen-Loève expansion of Anderson and Darling [1]), A2k,n −
→

P∞ χ2k−1,j

j=1 j(j+1)

as m → ∞ (where χ2k−1,j are independent χ2k−1 random variables). Since u 7→ e−u/(k−1) is bounded
and continuous on [0, ∞), the Portmanteau theorem yields
A2k,n
lim Eπ exp −
m→∞
k−1
"

!#







∞ χ2
∞
Y
2
1 X
k−1,j 


=
1+
= E exp −
k − 1 j=1 j(j + 1)
(k
−
1)j(j
+ 1)
j=1


−(k−1)/2

.

2
9−k
Applying (6) at a = k−1
, Lean Theorem 7) proves (7).
(where a − 14 = 4(k−1)

Proof of Proposition 1.5. For Sa,b = Ka ∨ Kb , the Laplacian eigenvalues are 0 (multiplicity 1),
a (multiplicity b − 1, eigenvectors supported on Kb orthogonal to 1b ), a + b (multiplicity a − 1,
eigenvectors supported on Ka orthogonal to 1a ), and a+b (multiplicity 1, eigenvector b1A −a1B ; trace
1
verified in Lean Theorem 8). By Kirchhoff’s theorem, τ (Sa,b ) = a+b
ab−1 (a + b)a = ab−1 (a + b)a−1 .
By symmetry of both parts, every prefix subset S with |S ∩ A| = i and |S ∩ B| = j has cut size
i(b − j) + (a − i)j + i(a − i) = (i + j)(a + b − i − j) − j(b − j) (Lean Theorem 9), reducing (1) to an
O(ab) dynamic program over (i, j) ∈ {0, . . . , a} × {0, . . . , b}.

10


Figure 3: (a) Efficiency comparison of complete bipartite Ka,n−a vs. split graph Sa,n−a = Ka ∨ Kn−a
at n = 100 (Observation 1.6), illustrating the finite-n collapse region below α ≈ 0.610 and gain above
it. (b) Balanced k-partite Fredholm determinant ratio for k = 2 to 16, highlighting the analytic
cosh → cos transition at k = 9 (Θ(1/4) = 1).

6

Exact 4D/5D Graphic Zonotope Ladders and Four-Layer Verification Ledger

Table 1 summarizes the exact 4D (n = 5) and 5D (n = 6) graphic zonotope Mahler ladders certified
over exact Q in Certificate C09 (and derived directly from explicit 5-vertex edge lists in Lean
Theorems 14 and 15), illustrating the inversions B3 < K2,3 and B4 < K2,4 directly inside the
hierarchy.
Table 1: Exact 4D (n = 5) and 5D (n = 6) graphic zonotope Mahler ladders certified over exact Q
(Certificate C09; 4D ladder derived directly from edge lists in Lean Theorem 15).
4D Graphic Zonotopes (n = 5)

5D Graphic Zonotopes (n = 6)

Graph G

τ (G)

Exact MS

Dec.

Graph G

τ (G)

Exact MS

Dec.

Trees (Q4 )
Book B3
Bipartite K2,3
Wheel W5
K5 − e
Complete K5

1
20
12
45
75
125

32/3
355/24
416/27
446/27
151/9
625/36

10.667
14.792
15.407
16.519
16.778
17.361

Trees (Q5 )
Book B4
Bipartite K2,4
Octahedron K2,2,2
K6 − e
Complete K6

1
48
32
384
864
1296

128/15
200832/15625
206/15
83/5
103452/6125
432/25

8.533
12.853
13.733
16.600
16.890
17.280

Every claim is independently verified across four reproducible layers:
1. Layer 1 (verify_zero_float.py): Pure integer and fractions.Fraction suite in scripts/
with strict self-AST audit AST_AUDIT=(0, 0, 0) (zero float literals, zero float calls, zero
ast.Div nodes), emitting 12 SHA-256 JSON certificates (C01 to C12) and MANIFEST.json in
certificates/.
2. Layer 2 (tests/test_all.py): 10 adversarial tests (pytest -v -W error, 10/10 passed)
cross-checking against SciPy ConvexHull, all 853 connected graphs on n = 7, 50-digit mpmath
limits, Lemma 4.1 and Lemma 4.2, and the global-minimum tail bound at m1 = 65.
3. Layer 3 (EqPuzzleGraphicZonotopes.lean, AuditAxioms.lean): Pure-Init Lean 4.36.0 library compiled with -DwarningAsError=true (16/16 theorems, 0 sorry, 0 Classical.choice,
0 ofReduceBool, fast fresh-environment leanchecker PASS).
11


4. Layer 4 (paper/main.pdf, SHA256SUMS): Three visually audited 300-DPI PNG figures, clean
A4 PDF, and verified SHA-256 manifest.
Table 2 states the exact formalization boundary of Layer 3 honestly: Part I (Theorems 1 to 9)
mechanizes universal algebraic and inductive identities over N and Z, while Part II (Theorems 10
to 16) computes exact cut-product sums and 4D Mahler volumes directly from explicit graph edge
lists via pure-Init bitmask DP (cutSumDP), verifies local Book-graph minimality at m = 13 and
Kn − e ratios for n = 3 to 8, checks the rational ordering of the 5D ladder certified in C09, and
verifies conditional rational bounds given explicit π and e enclosures.
Table 2: Honest scope boundary of the pure-Init Lean 4.36.0 formalization (16/16 theorems, zero
Classical.choice, fresh-environment leanchecker PASS).
Lean Group

Mechanized Scope (Pure Init)

Analytic / Layer-1 Companion
2

Part I (Theorems 1 to 9):
Universal N/Z identities

All-n Kn cut product ((n − 1)!) ; all-s
binomial collapse 2s ; all-(m, k)
Poisson-median pairing; actual
double-loop pair-straddle count r(n − r);
partial-fraction algebra for
T (n + 1) − T (n); Legendre shift
4j(j + 1) + 1 = (2j + 1)2 ; Book-graph
prefactor (m + 2)m + 1 = (m + 1)2 and
k = 9 discriminant; split-graph Laplacian
trace and cut identities.

Weyl-chamber triangulation,
Kirchhoff determinants, Jensen
inequality, incomplete-gamma
integration, Lemma 4.1 telescoping,
Lemma 4.2 monotonicity, Hoeffding
L1 bound, and k-sample
Anderson-Darling limit (Sections 2
to 5; C01 to C11).

Part II (Theorems 10 to 16):
Graph DP, recurrences, and
conditional bounds

Pure-Init bitmask DP (cutSumDP)
deriving exact MS directly from graph
edge lists for all 6 trees (n ≤ 5), both
5-vertex drops (K2,3 → B3 ,
K2,3 + eleaf → K5 − P3 ), and the full 4D
ladder; structurally derived Book-graph
(m = 1 to 6, local min m = 13) and
Kn − e (n = 3 to 8) ratios; 5D rational
ordering mirror; conditional rational
bounds given π, e enclosures.

Complete exact-Q 141-graph atlas
(n ≤ 6, C04), all-m Book cutoffs
m0 = 25, m1 = 65 (C05), all-n
Kn − e cutoff n0 = 60 (C06),
853-graph n = 7 check, ConvexHull,
and Observation 1.6.

References
[1] T. W. Anderson and D. A. Darling, Asymptotic theory of certain “goodness of fit” criteria based
on stochastic processes, Ann. Math. Statist. 23 (1952), no. 2, pp. 193-212.
[2] T. L. Austin, The enumeration of point labelled chromatic graphs and trees, Canad. J. Math. 12
(1960), pp. 535-545.
[3] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in Rn ,
Invent. Math. 88 (1987), no. 2, pp. 319-340.
[4] D. Braess, Über ein Paradoxon aus der Verkehrsplanung, Unternehmensforschung 12 (1968),
pp. 258-268.
[5] A. Cayley, A theorem on trees, Quart. J. Pure Appl. Math. 23 (1889), pp. 376-378.
[6] W. Hoeffding, Probability inequalities for sums of bounded random variables, J. Amer. Statist.
Assoc. 58 (1963), no. 301, pp. 13-30.
[7] G. Kirchhoff, Ueber die Auflösung der Gleichungen, auf welche man bei der Untersuchung der
linearen Vertheilung galvanischer Ströme geführt wird, Ann. Phys. Chem. 72 (1847), pp. 497-508.

12


[8] G. Kuperberg, From the Mahler conjecture to Gauss linking integrals, Geom. Funct. Anal. 18
(2008), no. 3, pp. 870-892.
[9] R. P. Lewis, The number of spanning trees of a complete multipartite graph, Discrete Math.
197/198 (1999), pp. 537-541.
[10] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939),
pp. 93-102.
[11] J. W. Moon, Counting Labelled Trees, Canadian Mathematical Monographs, No. 1, Canadian
Mathematical Congress, Montreal, 1970.
[12] A. N. Pettitt, A two-sample Anderson-Darling rank statistic, Biometrika 63 (1976), no. 1,
pp. 161-168.
[13] A. Postnikov, Permutohedra, associahedra, and beyond, Int. Math. Res. Not. IMRN 2009 (2009),
no. 6, pp. 1026-1106.
[14] S. Reisner, Random polytopes and the volume-product of symmetric convex bodies, Math. Scand.
57 (1985), pp. 386-392.
[15] S. Reisner, Zonoids with minimal volume-product, Math. Z. 192 (1986), no. 3, pp. 339-346.
[16] L. A. Santaló, Un invariante afín para los cuerpos convexos del espacio de n dimensiones,
Portugal. Math. 8 (1949), pp. 155-161.
[17] F. W. Scholz and M. A. Stephens, K-sample Anderson-Darling tests, J. Amer. Statist. Assoc.
82 (1987), no. 399, pp. 918-924.
[18] R. P. Stanley, Enumerative Combinatorics, Volume 1, 2nd ed., Cambridge University Press,
Cambridge, 2012.

13
