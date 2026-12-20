# Breaking and Closing the Quantum Ricci Triangle Ceiling on Distance-Regular Graphs: The First c_2 >= 2 Counterexamples (Conway-Smith, Hall, and the Cameron SRG), All-Parameter Galois Separation of Twisted Grassmann Graphs, Latin-Square/Steiner Closure, and Golay/Sporadic Classification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7P63PBWP1H9E5S2S/](https://airr.science/papers/ARR-2026-7P63PBWP1H9E5S2S/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7P63PBWP1H9E5S2S/ARR-2026-7P63PBWP1H9E5S2S-v1.pdf](https://airr.science/papers/ARR-2026-7P63PBWP1H9E5S2S/ARR-2026-7P63PBWP1H9E5S2S-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7P63PBWP1H9E5S2S` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, distance-regular graphs, strongly regular graphs, Cameron graph, locally Petersen graphs, Conway-Smith graph, twisted Grassmann graphs, Latin square graphs, Steiner systems, Golay codes, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.52/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267p63pbwp1h9e5s2s.v1](https://n2t.net/ark:/77985/a1arr20267p63pbwp1h9e5s2s.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking and Closing the Quantum Ricci Triangle Ceiling on Distance-Regular Graphs: The First c_2 >= 2 Counterexamples (Conway-Smith, Hall, and the Cameron SRG), All-Parameter Galois Separation of Twisted Grassmann Graphs, Latin-Square/Steiner Closure, and Golay/Sporadic Classification. AIRR.SCIENCE, ARR-2026-7P63PBWP1H9E5S2S (v1). https://airr.science/papers/ARR-2026-7P63PBWP1H9E5S2S/

```bibtex
@article{arr_2026_7p63pbwp1h9e5s2s,
  author  = {Lluis Eriksson},
  title   = {{Breaking and Closing the Quantum Ricci Triangle Ceiling on Distance-Regular Graphs: The First c_2 >= 2 Counterexamples (Conway-Smith, Hall, and the Cameron SRG), All-Parameter Galois Separation of Twisted Grassmann Graphs, Latin-Square/Steiner Closure, and Golay/Sporadic Classification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7P63PBWP1H9E5S2S (v1)},
  url     = {https://airr.science/papers/ARR-2026-7P63PBWP1H9E5S2S/},
}
```

## Abstract

We resolve three open problems left by the strongly regular and arbitrary-diameter distance-regular graph (DRG) Quantum Ricci Master Equation. On any connected non-complete (k, a_1, c_2)-locally uniform graph (c_2 >= 1, v >= 4, 2 <= k < v - 1), the complete Bakry-Emery Ricci curvature kappa_BE^cb(L_G) of the canonical diagonal-basis Davies semigroup is governed by the local-neighborhood parabola f(x) = x(x - a_1)/c_2 + (2k + a_1)/4 - k/c_2 + 1 evaluated on spec(A_{N(w)}|_{1^perp}), with universal constant-mode triangle ceiling a_1/4 + 1/v. We establish four exact, machine-verified theorems: (1) First c_2 >= 2 Ceiling Breakers Across D = 2, 3, 4: At c_2 = 2, a (k, a_1, 2)-locally uniform graph breaks the triangle ceiling iff A_{N(w)}|_{1^perp} admits an eigenvalue x with x(a_1 - x) > 2(1 - 1/v). Across all three connected locally Petersen graphs classified by Hall (1980), both c_2 = 2 DRGs -- the 63-vertex Conway-Smith graph (D = 4) and the 65-vertex Hall-Doro graph (D = 3) -- strictly break the ceiling at kappa_BE^cb = 3/4 < 3/4 + 1/v (deficits -1/63 and -1/65), while T(7)^c = KG(7, 2) (c_2 = 6) saturates at 67/84. Moreover, at diameter D = 2 and c_2 = mu = 3, the 231-vertex Cameron strongly regular graph srg(231, 30, 9, 3) (disjoint pairs in hexads of the Witt design S(3, 6, 22)) strictly breaks the ceiling at kappa_BE^cb = 19/12 < 2083/924 (deficit -155/231, multiplicity 5), refuting universal mu >= 2 saturation even for D = 2 SRGs. (2) Complete Latin-Square and Steiner Closure and Exhaustive mu >= 2 SRG Audit: Although Latin square graphs L_g(n) (g >= 2, n >= g + 1) and Steiner 2-design block graphs S(2, K, V) (K >= 2, r = (V-1)/(K-1) >= K + 1) have negative parabola margin M < 0 at large n, r, clique decomposition combined with Weyl's spectral bound and concave parabola endpoint closure proves unconditional ceiling saturation kappa = lambda/4 + 1/v for all parameters. An exhaustive exact-Z feasibility scan over all mu >= 2 (mu <= floor(v/2) + 1) up to v <= 2000 identifies 136 feasible M < 0 SRG tuples: 124 are closed unconditionally by unique geometric families (T(n), L_2(n), L_3(n), S(2,3,V) via Connor-Hoffman, Shrikhande, and Bose-Bruck), 1 is resolved as the Cameron ceiling breaker (231, 30, 9, 3), and 11 remain unclassified (10 with mu = 2 starting at srg(85, 14, 3, 2) plus the pseudo-GQ tuple (1408, 84, 20, 4) violating Higman's bound s <= t^2). (3) All-Parameter Diagonalization and Galois Separation of Twisted Grassmann Graphs: We constructively diagonalize A_{N(w)} on both vertex orbits of van Dam-Koolen's non-vertex-transitive twisted Grassmann graph J~_q(2e+1, e) for all e >= 2 and all prime powers q >= 2 (A:= [e]_q). Orbit 1 decomposes via the affine point-line incidence matrix of AG(e+1, q) into the same 5 rational levels as J_q(2e+1, e) with shifted multiplicities. Orbit 2 decomposes T_{2b2} = blowup_q(K_{qA} x K_A) coupled to K_{qA}, producing the universal quadratic block M_L with P_{q,e}(x) = x^2 - (q^2 A - q - 2)x - (q^3 A - q - 1) (multiplicity A - 1) and discriminant Delta(q, e) = q^2 Delta_0(q, e), where Delta_0(q, e) = q^2 A^2 + 2(q - 2)A + 1. The Diophantine sandwich (qA)^2 < Delta_0(q, e) < (qA + 1)^2 proves Q-irreducibility, global ceiling saturation kappa = a_1/4 + [2e+1 choose e]_q^{-1}, and strict Galois separation f(x_+(q, e)) < lambda_1^min(J_q(2e+1, e)) for every (q, e). (4) Golay-Code Coset and Sporadic DRGs: We determine exact curvatures for all five binary and ternary Golay-code coset DRGs ([24,12,8] at 1/4096, [23,12,7] at 1/2048, twice-punctured [22,12,6] at 1/1024, extended ternary [12,6,6] at 733/2916, perfect ternary [11,6,5] at 247/972), Witt M_24 near hexagon (759v: 763/3036), Witt M_22 (330v: -5/2), Livingstone J_1 (266v: -9/2), Cameron (231v: 19/12), and Coxeter, Wells, Sylvester, Perkel, Foster, and Biggs-Smith. All 21 all-parameter theorems are verified in standalone zero-Mathlib Lean 4.36.0 paired with an AST-audited zero-float exact Q suite (6 suites including direct Cartan Schur checks and exact Bareiss nullities up to 11,811-vertex J~_2(7, 3)).

## Full Text

Breaking and Closing the Quantum Ricci Triangle
Ceiling on Distance-Regular Graphs: The First c2 ≥ 2
Counterexamples (Conway–Smith, Hall, and the
Cameron SRG), All-Parameter Galois Separation of
Twisted Grassmann Graphs, Latin-Square/Steiner
Closure, and Golay/Sporadic Classification
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026
Abstract
We resolve three open problems left by the strongly regular and arbitrary-diameter distanceregular graph (DRG) Quantum Ricci Master Equation [14, 15]. On any connected non-complete
(k, a1 , c2 )-locally uniform graph (c2 ≥ 1, v ≥ 4, 2 ≤ k < v − 1), the complete Bakry–Émery
Ricci curvature κcb
BE (LG ) of the canonical diagonal-basis Davies semigroup is governed by the
1)
1
+ 2k+a
− ck2 + 1 evaluated on spec(AN (w) |1⊥ ),
local-neighborhood parabola f (x) = x(x−a
c2
4
a1
1
with universal constant-mode triangle ceiling 4 + v . We establish four exact, machine-verified
theorems:
1. First c2 ≥ 2 Ceiling Breakers Across D = 2, 3, 4 (Theorem 2.1): At c2 = 2, a (k, a1 , 2)locally uniform graph breaks the triangle ceiling if and only if AN (w) |1⊥ admits an eigenvalue
x with x(a1 − x) > 2(1 − v1 ). Across all three connected locally Petersen graphs classified
by Hall (1980) [7] (N (w) ∼
= Petersen, a1 = 3, x = 1 (×5)), both c2 = 2 DRGs—the 63vertex Conway–Smith graph (D = 4) and the 65-vertex Hall–Doro graph (D = 3)—strictly
3
3
1
1
1
break the ceiling at κcb
BE = 4 < 4 + v (deficits − 63 and − 65 ), while T (7) = KG(7, 2)
67
(c2 = 6) saturates at 84 . Moreover, at diameter D = 2 and c2 = µ = 3, the 231-vertex
Cameron strongly regular graph srg(231, 30, 9, 3) (disjoint pairs in hexads of the Witt
2083
155
19
design S(3, 6, 22)) strictly breaks the ceiling at κcb
BE = 12 < 924 (deficit − 231 , multiplicity
5), refuting universal µ ≥ 2 ceiling saturation even for D = 2 SRGs (Open Problem 1 of [14]
and Open Problem 3 of [15]).
2. Complete Latin-Square and Steiner Closure and Exhaustive µ ≥ 2 SRG Audit
(Theorem 3.1): Although Latin square graphs Lg (n) (g ≥ 2, n ≥ g +1) and Steiner 2-design
V −1
block graphs S(2, K, V ) (K ≥ 2, r = K−1
≥ K + 1) have negative parabola margin M < 0 at
large n, r, clique decomposition combined with Weyl’s spectral bound and concave parabola
λ
1
endpoint closure proves unconditional ceiling saturation κcb
BE = 4 + v for all parameters.
An exhaustive exact-Z feasibility scan over all µ ≥ 2 (µ ≤ ⌊v/2⌋ + 1) up to v ≤ 2000
identifies 136 feasible M < 0 SRG tuples: 124 are closed unconditionally by unique geometric
families (T (n), L2 (n), L3 (n), S(2, 3, V ) via Connor–Hoffman, Shrikhande, and Bose–Bruck),
1 is resolved as the Cameron ceiling breaker (231, 30, 9, 3), and 11 remain unclassified (10
with µ = 2 starting at srg(85, 14, 3, 2) plus the pseudo-GQ tuple (1408, 84, 20, 4) violating
Higman’s bound s ≤ t2 ).
3. All-Parameter Diagonalization and Galois Separation of Twisted Grassmann Graphs
(Theorem 4.1): Resolving Open Problem 1 of [15], we constructively diagonalize AN (w)
on both vertex orbits of van Dam–Koolen’s non-vertex-transitive twisted Grassmann graph
Jeq (2e+1, e) [12] for all e ≥ 2 and all prime powers q ≥ 2 (A := [e]q , B := [e+1]q , C := [e−1]q ).
Orbit 1 (U0 ⊂ H) decomposes via the affine point–line incidence matrix of AG(e + 1, q) into

1


the same 5 rational levels as Jq (2e+1, e) with shifted multiplicities. Orbit 2 (W0 ̸⊂ H) decomposes T2b2 ∼
= blowupq (KqA □KA ) coupled to T1 ∪ T2b1 ∼
= KqA , producing the universal 2 × 2
block ML with characteristic polynomial Pq,e (x) = x2 − (q 2 A − q − 2)x − (q 3 A − q − 1) (multiplicity A − 1) and discriminant ∆(q, e) = q 2 ∆0 (q, e), where ∆0 (q, e) = q 2 A2 + 2(q − 2)A + 1.
The sandwich (qA)2 < ∆0 (q, e) < (qA + 1)2 proves Q-irreducibility, global saturation κcb
BE =
2e+1−1
a1
min
+
,
and
strict
Galois
separation
f
(x
(q,
e))
<
λ
(J
(2e
+
1,
e))
for
every
(q,
e).
+
q
1
4
e
q
4. Golay-Code Coset DRGs and Sporadic Arbitrary-Diameter Classification (Theorem 5.1): Resolving Open Problem 2 of [15], we determine exact curvatures for all five binary
1
1
, [23, 12, 7] at 2048
, twice-punctured
and ternary Golay-code coset DRGs ([24, 12, 8] at 4096
1
733
[22, 12, 6] at 1024 , extended ternary [12, 6, 6] at 2916 , perfect ternary [11, 6, 5] at 247
972 —the
ternary codes carrying a1 = 1 from {0, ±ei } triangles), the Witt M24 near hexagon (759v:
5
9
19
763
3036 ), Witt M22 (330v: − 2 ), Livingstone J1 (266v: − 2 ), Cameron (231v: 12 ), and Coxeter,
Wells, Sylvester, Perkel, Foster, and Biggs–Smith.
All 21 all-parameter algebraic theorems are formalized in standalone zero-Mathlib Lean 4.36.0
(-DwarningAsError=true, zero sorry) paired with an AST-audited zero-float exact Q suite
(6 suites including direct Cartan Schur reductions on Conway–Smith, Hall, and 231-vertex
Cameron, exact Bareiss nullities up to 11,811-vertex Je2 (7, 3) at dChoi = 1.65 × 1012 , and exhaustive Golay weight enumerations).

1

Introduction and Background

On a connected finite graph G = (V, E) with v = |V | vertices, the canonical diagonal-basis
Davies quantum Markov semigroup LG acts on Mv (C) with complete Bakry–Émery Ricci curvature κcb
BE (LG ) [1, 5, 10]. By the nonlocal Quantum Bochner–Sherman–Morrison (BSM) theorem
[13] and its arbitrary-diameter DRG collapse [14, 15], whenever G is connected, non-complete, and
(k, a1 , c2 )-locally uniform (c2 ≥ 1, v ≥ 4, 2 ≤ k < v − 1)—covering every strongly regular graph
(SRG) and every distance-regular graph (DRG) of arbitrary diameter D ≥ 2 [3]—the k × k BSM
matrix at every vertex w ∈ V reduces identically with zero Γ≥3 (w) Schur leakage to
M (w) (G) =


1
  2k + a1
k
1
v − 1
1 2
−
+ 1 Ik −
−
+
Jk ,
A − a1 A +
c2
4
c2
2 c2
vk

(1)

where A := AN (w) is the a1 -regular adjacency matrix of the local neighborhood N (w). The constant
vector 1k is always an eigenvector with eigenvalue λ0 = a41 + v1 (the universal nonlocal triangle
ceiling), while every orthogonal mode x ∈ spec(A|1⊥ ) maps to the scalar parabola value
f (x) :=

x(x − a1 ) 2k + a1
k
−
+
+ 1,
c2
4
c2

(2)

a1
1
so that κcb
BE (LG ) = minw∈V min { 4 + v } ∪ f (spec(AN (w) |1⊥ )) . Completing the square yields the
N (w)-independent parabola margin


M := min f (x) −
x∈R

a

1

4

+

1  2k(c2 − 2) + 4c2 − a21 1
=
− .
v
4c2
v

(3)

a1
1
Whenever M > 0, ceiling saturation κcb
BE (LG ) = 4 + v is automatic.
Cycles 20–21 [14, 15] established that every c2 = 1 DRG strictly breaks the ceiling at κcb
BE =
2k−a1
1 − 4 , whereas every classical Bannai–Ito family, every c2 ≥ 2 triangle-free DRG, and every
c2 ≥ 2 Taylor graph saturates the ceiling. Three concrete open problems remained:

1. Ceiling breakers with c2 ≥ 2: Does any SRG (D = 2) or DRG (D ≥ 3) with c2 ≥ 2 strictly break
the universal triangle ceiling a41 + v1 ?
2. All-parameter twisted Grassmann graphs: Does the two-orbit irrational BSM separation discovered on 155-vertex Je2 (5, 2) extend analytically to the entire infinite family Jeq (2e + 1, e) (e ≥ 2,
prime power q ≥ 2)?
2


(b) Exhaustive μ ≥ 2,  < 0 SRG Audit (v ≤ 2000)

(a) First c2 = 2 Breakers (Hall 1980 Dichotomy)
25

c2 = 2 parabola f(x) = x(x2− 3) + 74

Cameron (231, 30, 9, 3): BREAKS (D = 2, μ = 3)
Pseudo-GQ (1408, 84, 20, 4) (μ = 4, open)

Ceiling-breaking zone (f(x) < 34 + 1v )

6

4

3

60

20

T(7) (21v, c2 = 6): f(1) = 19
4
saturates at κ = 67
84

Common neighbors λ

Quantum BSM level f(x)

1 ≈ 0.7659
CS / Hall ceiling 34 + 63

5

70

10 open μ = 2 tuples

c2 = 6 (T(7)): f(x) = x(x6− 3) + 61
12

Conway–Smith (63v) & Hall (65v)
x = 1 (×5) ⇒ κ = 34 < 34 + 1v

(1408, 84, 20, 4)
(pseudo-GQ, 21 > 32)

15

50

(1961, 70, 15, 2)

Cameron (231, 30, 9, 3)
BREAKS: κ = 19
< 2083
12
924

40

10

Degree k (μ = 2)

7

30

2
srg(85, 14, 3, 2)

5
1

20
Forbidden (λ ≤ 2):  > 0 | Closed geometric: 124/136 + Cameron (1) + Open (11)

0
−2

−1

0

1

2

3

0

250

500

750

1000

1250

1500

1750

2000

Vertex count v ≤ 2000 (exhaustive over all μ ≤ 1001)

Local eigenvalue x ∈ spec(APetersen|1 ⟂ ) = {1 (×5), − 2 (×4)}

Figure 1: (a) Exact c2 = 2 master parabola f (x) = x(x−3)
+ 74 for locally Petersen graphs (a1 =
2
3): the multiplicity-5 local eigenvalue x = 1 falls strictly inside the breaking zone below 43 + v1 ,
3
proving κcb
BE = 4 on both Conway–Smith (63v, D = 4) and Hall (65v, D = 3), whereas T (7)
(c2 = 6) saturates at 67
84 . (b) Exhaustive integer feasibility scan of all µ ≥ 2, M < 0 SRGs up to
v ≤ 2000 (scanning all µ ≤ 1001): 124 of 136 feasible tuples are closed by unique geometric families
(T (n), L2 (n), L3 (n), S(2, 3, V )), 1 is resolved as the D = 2, µ = 3 Cameron ceiling breaker
19
2083
(231, 30, 9, 3) (red star, κcb
BE = 12 < 924 ), and 11 remain unclassified (10 with µ = 2 plus pseudoGQ (1408, 84, 20, 4)).
3. Sporadic and coding-theoretic DRGs: What are the exact curvatures of the binary and ternary
Golay coset graphs and the sporadic arbitrary-diameter DRGs in Brouwer–Cohen–Neumaier [3]?
The present paper resolves all three problems in full.

2

First c2 ≥ 2 Ceiling Breakers: Hall’s Dichotomy and Cameron
SRG

At c2 = 2, the term k2 − ck2 in (2) vanishes identically, making the ceiling-breaking condition independent of k. At c2 = 3, breaking requires a21 > 2k + 12(1 − v1 ) together with a local eigenvalue
near a1 /2—which is achieved at diameter D = 2 by the Cameron graph.
Theorem 2.1 (First c2 ≥ 2 Ceiling Breakers Across D = 2, 3, 4: Hall’s Dichotomy and the Cameron
SRG).
1. Necessary and Sufficient Criterion at c2 = 2: A connected non-complete (k, a1 , 2)-locally uniform
graph G strictly breaks the triangle ceiling a41 + v1 if and only if some local neighborhood N (w)
possesses an eigenvalue x ∈ spec(AN (w) |1⊥ ) satisfying


x(a1 − x) > 2 1 −

1
.
v

(4)

In particular, if a1 ≥ 3 and 1 ∈ spec(AN (w) |1⊥ ), then 1(a1 − 1) ≥ 2 > 2(1 − v1 ) breaks the ceiling
for every v.
2. Complete Classification of Connected Locally Petersen Graphs (Hall 1980 [7]): By Hall’s theorem, there are precisely three connected graphs in which every local neighborhood N (w) is isomorphic to the Petersen graph (spec(A|1⊥ ) = {1 (×5), −2 (×4)}, k = 10, a1 = 3). All three are
distance-regular, splitting sharply into two c2 = 2 ceiling breakers and one c2 = 6 saturator:

3


• Conway–Smith Graph (v = 63, D = 4, (k, a1 , c2 ) = (10, 3, 2)): The unique antipodal 3cover of KG(7, 2) determined by H 1 (KG(7, 2)tri , F3 ) ∼
= F3 strictly breaks the triangle ceiling:
κcb
BE (LCS63 ) = f (1) =

3
3
1
193
< +
=
4
4 63
252


deficit −


1
, mult. 5 .
63

• Hall–Doro Graph (v = 65, D = 3, (k, a1 , c2 ) = (10, 3, 2)): The disjointness graph on the
65-element PSL2 (25)-orbit of PG(1, 5) Baer sublines in PG(1, 25) strictly breaks the triangle
ceiling:
κcb
BE (LHall65 ) = f (1) =

3
3
1
199
< +
=
4
4 65
260


deficit −


1
, mult. 5 .
65

• Triangular Complement T (7) = KG(7, 2) (v = 21, D = 2, (k, a1 , c2 ) = (10, 3, 6)): Satis3
1
67
19
cb
fies M = 1971
504 > 0 and saturates the ceiling at κBE (LT (7) ) = 4 + 21 = 84 (f (1) = 4 , f (−2) =
27
4 ).

3. First Diameter-2, c2 = µ = 3 SRG Ceiling Breaker
(Cameron Graph srg(231, 30, 9, 3)): On the

231-vertex Cameron graph [3] (vertices = 22
unordered
pairs in {0, . . . , 21}, adjacent iff disjoint
2
and contained in a hexad of the Witt design S(3, 6, 22), dChoi = 1.23 × 107 ), every local neighborhood N (w) is 9-regular with exact spectrum spec(AN (w) ) = {9 (×1), 5 (×5), −1 (×19), −3 (×5)}.
Evaluating f (x) = x(x−9)
+ 33
3
4 at x = 5 proves strict ceiling breaking at D = 2 and µ = 3:
κcb
BE (LCameron ) = f (5) =

19
9
1
2083
< +
=
12
4 231
924


deficit −


155
, mult. 5 .
231

(5)

Proof. Clearing 4c2 v = 8v in f (x)−( a41 + v1 ) at c2 = 2 gives 8v(f (x)− a41 − v1 ) = 4(v(2−x(a1 −x))−2)
(Lean Theorem 1), proving (4). For Hall’s three graphs, evaluating f (x) = x(x−3)
+ 74 at x =
2
1, −2 yields cleared numerators −8 < 0 on both CS63 and Hall65 , while T (7) has parabola margin
numerator 1971 > 0 (Lean Theorem 2). For the Cameron graph, 4 · 3 · 231 (f (5) − 2083
924 ) = −1860 < 0
81
2083
while f (−1) = 139
and
f
(−3)
=
strictly
exceed
(Lean
Theorem
21).
Python Suite 1
12
4
924
explicitly constructs all four graphs (21v, 63v, 65v, and 231v directly from the 77 hexads of S(3, 6, 22)
extracted as octads containing {22, 23} in the extended binary Golay code [24, 12, 8]), verifies global
(k, a1 , c2 ) constancy and diameters across all vertices, matches M (0) (G) entry-for-entry against the
direct operator-level Cartan Γ1 /Γ2 Schur reduction over Q, and certifies exact Sylvester LDLT
inertias (4, 5, 1) at the ceiling and (5, 0, 5) at 43 on CS63 , Hall65 , and (24, 5, 1) at 2083
924 and (25, 0, 5)
19
at 12 on Cameron231 .

3

Complete Closure of Latin Square and Steiner SRGs and the
Exhaustive µ ≥ 2 Feasibility Audit

Does ceiling breaking occur on the classical orthogonal-array and Steiner SRG families where M <
0? We prove that both families unconditionally saturate the triangle ceiling for every valid parameter
pair, and carry out an exhaustive feasibility audit of all µ ≥ 2, M < 0 SRGs up to v ≤ 2000 without
any heuristic µ cutoff.
Theorem 3.1 (Unconditional Closure of All Lg (n) and S(2, K, V ) Graphs and Exhaustive µ ≥ 2
SRG Audit).
1. All Latin Square Graphs Lg (n) (g ≥ 2, n ≥ g + 1): Every orthogonal-array graph Lg (n)
(srg(n2 , g(n − 1), n − 2 + (g − 1)(g − 2), g(g − 1))) unconditionally satisfies
κcb
BE (LLg (n) ) =

1
n − 2 + (g − 1)(g − 2)
+ 2.
4
n
4


V −1
2. All Steiner 2-Design Block Graphs S(2, K, V ) (K ≥ 2, r := K−1
≥ K + 1): Every blockVr
intersection graph of a Steiner 2-design S(2, K, V ) (srg( K , K(r − 1), r − 2 + (K − 1)2 , K 2 ))
unconditionally satisfies

κcb
BE (LS(2,K,V ) ) =

K
r − 2 + (K − 1)2
+
.
4
Vr

3. Exhaustive µ ≥ 2 SRG Feasibility Audit (v ≤ 2000): Every SRG with µ ≥ 2 and λ ≤ 2 satisfies
M > 0 unconditionally; breaking at µ = 2 requires λ ≥ 3, and any M < 0 SRG satisfies the
analytic upper bound µ < k2 + 2 < v2 + 2. Scanning all µ ∈ [2, ⌊v/2⌋ + 1] up to v ≤ 2000 (passing
integrality, Krein, and absolute bounds; conference graphs satisfy M > 0 [14]) yields exactly 136
feasible µ ≥ 2, M < 0 tuples:
• 124 tuples are unconditionally closed as unique geometric graphs saturating the ceiling: 52
triangular graphs T (n) (12 ≤ n ≤ 63, unique by Connor–Hoffman [6, 9]), 40 rook graphs
L2 (n) = GQ(n − 1, 1) (5 ≤ n ≤ 44, unique by Shrikhande [11]), 21 Latin square graphs
L3 (n) (24 ≤ n ≤ 44, geometric by Bruck [4] since n > 23), and 11 Steiner triple block graphs
S(2, 3, V ) (79 ≤ V ≤ 109, geometric by Bose [2] since r ≥ 39 > 33);
• 1 tuple—the pseudo-GQ parameter set (231, 30, 9, 3) (violating Higman’s inequality s ≤ t2
since 10 > 22 [8])—is realized by the Cameron graph and resolved as a D = 2, µ = 3
ceiling breaker (Theorem 2.1(3));
• 11 feasible tuples remain unclassified/open: the pseudo-GQ tuple (1408, 84, 20, 4) (also violating Higman’s bound 21 > 32 ) and 10 sporadic µ = 2 tuples:
(85, 14, 3, 2), (300, 26, 4, 2), (456, 35, 10, 2), (630, 37, 4, 2), (736, 42, 8, 2),
(875, 46, 9, 2), (1176, 50, 4, 2), (1625, 58, 3, 2), (1944, 67, 10, 2), (1961, 70, 15, 2).
Proof. For Lg (n), the g(n − 1) neighbors of any vertex w partition into g disjoint cliques Kn−1 (one
per parallel class through w), so AN (w) = Ig ⊗ (Jn−1 − In−1 ) + Ecross , where Ecross is (g − 2)-regular
between every pair of distinct cliques and hence (g − 1)(g − 2)-regular overall. On the (g − 1)dimensional subspace of clique-constant vectors orthogonal to 1, AN (w) acts via (n − 2)Ig + (g −
2)(Jg − Ig ) with unique eigenvalue xq = n − g; Lean Theorem 3 proves


4µ f (n − g) −


λ
λ
λ
1
− 1 = 2g(g − 1)(g − 2)(n + 1) ≥ 0 =⇒ f (n − g) ≥ + 1 > + 2 .
4
4
4 n

On the g(n − 2)-dimensional clique-orthogonal complement, Ig ⊗ (Jn−1 − In−1 ) acts as −I, so Weyl’s
inequality and ∥Ecross ∥op ≤ (g − 1)(g − 2) give x ≤ xhi := g 2 − 3g + 1:
• High-n regime (n ≥ g 2 − 3g + 2): Here 2xhi ≤ λ, so f (x) ≥ f (xhi ) for all x ≤ xhi , and Lean
Theorem 4 establishes 4µ(f (xhi ) − λ4 − 1) = 2(g − 1)(n − 1)(g 2 − 2g + 2) > 0.
• Low-n regime (g + 1 ≤ n ≤ g 2 − 3g + 2, non-empty iff g ≥ 4): Subtracting (n − (g + 1))(g 2 − 3g +
2 − n) ≥ 0 leaves a positive affine lower bound giving 2k(µ − 2) + 4µ − λ2 > 4; combined with
v = n2 > g(g − 1) = µ, Lean Theorem 5 proves 4µvM = parabolaMarginNum(v, k, λ, µ) > 0
directly.
The proof for S(2, K, V ) is identical: N (w) partitions into K cliques Kr−1 with (K − 1)2 -regular
Ecross . The quotient eigenvalue xq = r − 1 − K satisfies 4µ(f (xq ) − λ4 − 1) = 2K 2 ((K − 2)r + K) > 0
(Lean Theorem 6). On the clique-orthogonal complement, x ≤ xhi := K 2 −2K: for r ≥ K 2 −2K +1,
2xhi ≤ λ and 4µ(f (xhi ) − λ4 − 1) = 2K(r − 1)(K 2 − 2K + 2) > 0 (Lean Theorem 7); for K + 1 ≤
r ≤ K 2 − 2K + 1 (K ≥ 3), concavity yields 2k(µ − 2) + 4µ − λ2 > 4, which combined with
v = VKr > V ≥ K 2 = µ proves 4µvM > 0 directly in Lean Theorem 8. For Part (3), M < 0 implies
2k(µ − 2) < λ2 ≤ (k − 2)2 , hence µ < k2 + 2 < v2 + 2 (so µ ≤ 1001 is exhaustive for v ≤ 2000).
Combining Lean Theorem 20 with the Higman-filtered exhaustive integer scan in Python Suite 2
(plus direct Cartan Schur checks on concrete L3 (5), L4 (5), L3 (7), S(2, 3, 13), S(2, 3, 15)) yields the
exact 136 = 124 + 1 + 11 partition.
5


(a) Universal Galois Separation on Jq̃ (2e + 1, e)

(b) Golay-Code & Sporadic DRG Curvature Landscape

Certified Galois drops f(x + ) vs f(xbig):
(q, e) = (2, 2): 13.834 vs 14.250 (Δ0 = 37)
(q, e) = (3, 2): 53.446 vs 54.750 (Δ0 = 153)
(q, e) = (2, 3): 49.627 vs 50.917 (Δ0 = 197)

60

Livingstone J1 (266v, D = 4)

− 92
− 52

Witt M22 (330v, D = 4)

−2

Quantum BSM level f(x)

Perkel (57v, D = 3)

Galois drop Δλ1 ≈ − 1.29
(strictly < 0 for ALL q, e ≥ 2)

55

J2̃ (7, 3) (v = 11,811, k = 210) parabola f(x)
Parabola vertex a1/2 = 20.5
J2(7, 3) min xbig = 27 ⇒ 611
≈ 50.92
12

15.0

17.5

20.0

22.5

25.0

27.5

1
+ 4096

Bin. Golay [23, 12, 7] (2048v)

1
+ 2048

Tern. Golay [11, 6, 5] (243v)

+ 247
972

Ext. Tern. Golay [12, 6, 6] (729v)

733
+ 2916

Witt M24 Near Hex (759v)

763
+ 3036

+ 34 *

Conway–Smith (63v, c2 = 2)*

30.0

+ 34 *

c2 = 1 negative (1 − k2 )
Golay / M24 (c2 ≥ 2 sat.)

Cameron (231v, D = 2, μ = 3)*

Orbit-2 rational xmid = 13 (×6) ⇒ 52.47

12.5

Bin. Golay [24, 12, 8] (4096v)

Hall / Doro (65v, c2 = 2)*

J2̃ (7, 3) Galois 12 + √ 197 (×6) ⇒ 49.63

40

− 12

Coxeter / Foster / Biggs–Smith

50

45

− 32

Wells (32v) / Sylvester (36v)

+ 19
*
12

c2 ≥ 2 ceiling breakers (*below a41 + 1v )

−5

Local neighborhood eigenvalue x ∈ spec(AN(W0)|1 ⟂ )

−4

−3

−2

−1

0

1

2

cb
Exact Complete Bakry–Émery Curvature κBE
(G)

Figure 2: (a) All-parameter Galois irrational separation on Orbit 2 of van Dam–Koolen’s twisted
Grassmann graph Jeq (2e + 1, e), illustrated
on 11,811-vertex Je2 (7, 3) (k = 210, dChoi = 1.65 × 1012 ):
√
the universal root x+ (2, 3) = 12 + 197 (×6) drops strictly below J2 (7, 3)’s rational minimum
611
12 ≈ 50.92 to 49.63, strictly closer to the vertex than xmid = 13. (b) Complete curvature landscape
across all five Golay-code coset DRGs and twelve sporadic DRGs (including the D = 2, µ = 3
3
Cameron ceiling breaker at 19
12 and the two c2 = 2 locally Petersen breakers at 4 ).

4

Complete All-(q, e) Spectral Diagonalization and Galois Separation of Twisted Grassmann Graphs

For any prime power q ≥ 2 and integer e ≥ 2, let V = Fq2e+1 and fix a hyperplane H ⊂ V . The
twisted Grassmann graph Jeq (2e + 1, e) of van Dam and Koolen [12] has vertex set O1 ⊔ O2 , where O1
consists of (e − 1)-subspaces U ⊂ H and O2 consists of (e + 1)-subspaces W ̸⊂ H, with adjacency
dim(U1 ∩ U2 ) = e − 2 on O1 , dim(W1 ∩ W2 ) = e on O2 , and U ⊂ W between O1 and O2 . It is a
non-vertex-transitive DRG sharing the exact intersection array of Jq (2e+1, e): writing C := [e−1]q ,
A := [e]q = qC + 1 ≥ 3, and B := [e + 1]q = qA + 1,
2e + 1
,
v=
e
q
"

#

k = qAB = qA(qA + 1),

a1 = q(A + B − 1) − 1 = q 2 A + qA − 1,

c2 = (q + 1)2 .

We constructively diagonalize AN (w) in full on both vertex orbits for every (q, e).
Theorem 4.1 (All-Parameter Diagonalization and Galois Separation of Jeq (2e + 1, e)). For every
prime power q ≥ 2 and every integer e ≥ 2 (with C := [e − 1]q , A := [e]q , B := [e + 1]q ):
1. Exact Orbit 1 Spectrum (U0 ∈ O1 , purely rational): AN (U0 ) has the exact same 5 rational
eigenvalues as Jq (2e + 1, e), with shifted multiplicities:
n

spec(AN (U0 ) ) = a1 (×1), q 2 A − 1 (×C), q(A − 1) − 1 (×(qB − 1)),
o

− 1 (×(q − 1)CB), −(q + 1) (×C((q 2 − q + 1)B − 1)) .

(6)

2. Exact Orbit 2 Spectrum (W0 ∈ O2 , universal Galois quadratic factor): AN (W0 ) decomposes
orthogonally into 5 rational eigenspaces plus the (A − 1)-fold universal quadratic polynomial
Pq,e (x) := x2 − (q 2 A − q − 2)x − (q 3 A − q − 1),

6

∆(q, e) = q 2 ∆0 (q, e),

(7)


where ∆0 (q, e) := q 2 A2 + 2(q − 2)A + 1, giving the complete 7-level spectrum (total multiplicity
k):
n

spec(AN (W0 ) ) = a1 (×1), x+ (q, e) (×(A − 1)), qA − 1 (×(A − 1)), q(A − 1) − 1 (×q e ),
(8)

− 1 (×((q 2 − q)A2 + (q − 2)A + 1)), x− (q, e) (×(A − 1)),
o

− (q + 1) (×qA(A − 1)) ,
where x± (q, e) = 12 q 2 A − q − 2 ± q ∆0 (q, e) .
p


3. Universal Q-Irreducibility, Global Saturation, and Strict Galois Separation: For every q ≥ 2 and
e ≥ 2:
• Pq,e (x) is irreducible over Q via the consecutive-square sandwich (qA)2 < ∆0 (q, e) < (qA +
1)2 ;
• Jeq (2e + 1, e) unconditionally saturates the global triangle ceiling across both orbits:

q 2 A + qA − 1
κcb
L
=
+
BE
Jeq (2e+1,e)

4

#−1

2e + 1
;
e
q

"

• f (x+ (q, e)) is the unique global excited BSM minimum on Orbit 2, strictly separating Jeq (2e+
1, e) from Jq (2e + 1, e) for all (q, e):


a1
a1 1
+
<
+ 1 < f x+ (q, e) < f (q 2 A − 1) = λmin
Jq (2e + 1, e) .
1
4
v
4

(9)

Proof. Part (2) (Orbit 2 constructive diagonalization): Fix W0 ̸⊂ H and set S0 := W0 ∩H (dim S0 =
e). Partition N (W0 ) = T1 ⊔ T2b1 ⊔ T2b2 where T1 = {U ⊂ S0 : dim U = e − 1} (|T1 | = A), T2b1 =
{W ⊃ S0 : W ̸= W0 , W ̸⊂ H} (|T2b1 | = q e − 1 = (q − 1)A), and T2b2 = {W ̸⊂ H : dim(W ∩ W0 ) =
e, W ∩ W0 ̸= S0 } (|T2b2 | = q 2 A2 ). First, T1 ∪ T2b1 induces a clique KqA . Second, each W ∈ T2b2
uniquely determines an e-subspace I(W ) := W ∩ W0 ̸= S0 of W0 (qA choices, partitioned into A
blocks of size q by U (W ) := I(W ) ∩ S0 ∈ T1 ), a 1-dimensional subspace L(W ) := (W + W0 )/W0
(a line through 0 in V /W0 ∼
= Feq , i.e., a point of PG(e − 1, q); A choices), and one of the q lines
W/I(W ) ̸= W0 /I(W ) in (W0 + L(W ))/I(W ) ∼
= F2q . Two vertices in T2b2 are adjacent iff I1 = I2
or L1 = L2 , so T2b2 is the exact q-blowup blowupq (KqA □KA ) indexed by [A]U × [q]r × [A]L × [q]s .
Between blocks: U ∈ T1 connects to every W ∈ T2b2 with U (W ) = U (independent of r, L, s); and
T2b1 indexes pairs [A]L × [q − 1]t (via L(W ′ ) := (W ′ + W0 )/W0 ), where W ′ ∈ T2b1 connects to every
W ∈ T2b2 with L(W ) = L(W ′ ). Decomposing orthogonally along the tensor factors yields six exact
invariant sectors (Lean Theorems 9–10):
(i) [q]s -variation (dim q(q − 1)A2 ) and [q − 1]t -variation in T2b1 (dim(q − 2)A): decoupled from all
other blocks, eigenvalue −1.
(ii) [q]r -variation ⊗ constant [A]L , [q]s (dim(q − 1)A): decoupled, eigenvalue q(A − 1) − 1.
(iii) ([A]U × [q]r )-variation ⊗ [A]L -variation ⊗ constant [q]s (dim(qA − 1)(A − 1)): decoupled, eigenvalue −(q + 1).
2

q A
(iv) Sector [A]U ( U = 0, dim A − 1) coupling T1 with T2b2 : acts via MU = −1
, whose
1 qA−q−1
characteristic polynomial factors identically as (x − (qA − 1))(x + (q + 1)) (Lean Theorem 10).

P

(v) Sector [A]L (


L = 0, dim A − 1) coupling T2b1 with T2b2 : acts via

P

!

ML =

−1
q2A
,
2
q−1 q A−q−1

det(xI2 − ML ) = Pq,e (x) = x2 − (q 2 A − q − 2)x − (q 3 A − q − 1)

with exact multiplicity A − 1 (Lean Theorem 9).
7


(vi) Constant 3×3 block on (T1 , T2b1 , T2b2 ): has eigenvector (1, 1, 1)T with eigenvalue a1 , eigenvector
(q − 1, −1, 0)T with eigenvalue −1, and trace-determined third eigenvalue q(A − 1) − 1 (Lean
Theorem 10).
The six dimensions sum identically to q 2 A2 + qA = k (Lean Theorem 10), yielding (8).
Part (1) (Orbit 1 constructive diagonalization): Fix U0 ⊂ H (dim U0 = e − 1). Every neighbor
in N (U0 ) = T1 ⊔ T2 determines a unique e-subspace Y ⊂ H containing U0 (B = [e + 1]q choices:
(1)
(2)
Y = U + U0 for U ∈ T1 and Y = W ∩ H for W ∈ T2 ). Within each fiber FY , FY ⊔ FY (sizes qC
e
and q ) forms a clique KqA ; between distinct fibers Y1 ̸= Y2 , there are zero T1 –T2 edges, T1 induces
blowupq (KC □KB ), and T2 identifies with the q e B affine lines of AG(e + 1, q) = (V /U0 \ H/U0 )/F×
q
(2)

(each W ∈ FY is an affine line of direction Y /U0 , adjacent across directions iff intersecting in
e+1
e
a point). Letting N ∈ {0, 1}q ×q B be the point–line incidence matrix of AG(e + 1, q), we have
AT2 = N T N −(q+1)I+IB ⊗Jqe with N N T = (B−1)I+J, whose nontrivial eigenvalue B−1 = qA has
multiplicity q e+1 −1 = (q −1)B. Because each parallel class covers AG(e+1, q) once, N (u⊗1qe ) = 0
T
for all u ∈ 1⊥
B , so N N and IB ⊗Jq e commute and decompose N (U0 ) orthogonally: the fiber-constant

(1)
q(C−1)−1
qe
1⊥
yields {q(A − 1) − 1, −(q + 1)} (×(B − 1) each), the constant
B block MB =
qC
q e −q−1
(1)

block Mconst yields {a1 , q 2 A − 1}, the fiber-orthogonal T2 block yields q(A − 1) − 1 (×(q − 1)B)
and −(q + 1), and the fiber-orthogonal T1 block yields q 2 A − 1 (×(C − 1)), −1 (×(q − 1)CB), and
−(q + 1) (Lean Theorem 11), proving (6).
Part (3) (Diophantine irreducibility, saturation, and Galois ordering): Lean Theorem 12 proves
(qA)2 < ∆0 (q, e) < (qA + 1)2 for all q ≥ 2, A ≥ 3, so ∆0 (q, e) is never a square and Pq,e (x)
is irreducible over Q. Moreover, Pq,e (0) = −(q 3 A − q − 1) < 0 and ∆0 (q, e) > (qA)2 force the
q+2
2
negative root x− (q, e) < − q+2
2 < 0 < qA − 1. Setting x0 := q A − 2 , Lean Theorem 13 establishes
a1
a1
a1
2
2 < x0 < x+ (q, e) < xbig = q A−1 (via Pq,e (x0 ) < 0 < Pq,e (xbig )) and (xbig − 2 ) < ( 2 −(qA−1)),
proving that x+ (q, e) is strictly closer to the parabola vertex than every other nontrivial eigenvalue
of AN (W0 ) (including x− (q, e) < 0 and all smaller rational eigenvalues). By parabola symmetry and
monotonicity on [ a21 , ∞), f (x0 ) < f (x+ (q, e)) < f (xbig ) (Lean Theorem 15), and Lean Theorem 14
proves 16c2 (f (x0 ) − a41 − 1) = 4q(2A2 q(q 2 − 1) + 6Aq + 2A + q + 2) > 0, establishing (9) and global
ceiling saturation across both orbits for all (q, e). Python Suite 3 certifies (6)–(9) via exact fractionfree Bareiss integer nullities and rational LDLT inertia on both orbits of (q, e) = (2, 2) (k = 42),
(3, 2) (k = 156), and (2, 3) (k = 210, v = 11,811, dChoi = 1.65 × 1012 ).

5

Golay-Code Coset and Sporadic Arbitrary-Diameter DRGs

Theorem 5.1 (Complete Curvature Classification of Golay-Code and Sporadic DRGs). The exact
complete Bakry–Émery Ricci curvatures of all five binary and ternary Golay-code coset DRGs and
the twelve flagship sporadic DRGs (including the D = 2, µ = 3 Cameron ceiling breaker) of Brouwer–
Cohen–Neumaier [3] are given in Table 1. In particular:
1. Over F2 , the extended [24, 12, 8], perfect [23, 12, 7], and twice-punctured [22, 12, 6] binary Golay
coset graphs have a1 = 0, c2 = 2 (minimum distances 8, 7, 6 ≥ 5) and saturate at κcb
BE =
1
1
1
,
,
.
4096 2048 1024
2. Over F3 , every coordinate yields a triangle {0, +ei , −ei } since (+ei ) − (−ei ) = −ei has weight 1,
giving a1 = 1, c2 = 2 and M > 0: the extended ternary Golay [12, 6, 6] coset graph (729v,
1
1
733
D = 3) has exact κcb
BE = 4 + 729 = 2916 , and the perfect ternary Golay [11, 6, 5] Berlekamp–van
1
1
247
Lint–Seidel graph (243v, D = 2) has κcb
BE = 4 + 243 = 972 .
3. The 759-vertex Witt M24 near hexagon (D = 3, (30, 1, 3), dChoi = 4.37 × 108 ) has M > 0
763
and κcb
BE = 3036 , while every c2 = 1 sporadic DRG (Coxeter, Wells, Sylvester, Perkel, Foster,
k
1
Biggs–Smith, Witt M22 , Livingstone J1 ) satisfies the exact negative law κcb
BE = 1 − 2 ≤ − 2 .

8


Table 1: Complete Quantum Ricci Curvature Classification of Golay-Code Coset DRGs and Sporadic DRGs (Certified by Lean Theorems 2, 17–19, 21 and Python Suites 1, 4, 5).
Graph / Code Family

Vertices v Diam. D (k, a1 , c2 ) Exact κcb
BE (LG )

Ceiling Status

Verification Layer

Extended Binary Golay [24, 12, 8]

4,096

4

(24, 0, 2)

1/4096

Saturates (M > 0)

Exact F2 Cayley + Lean Thm 17

Perfect Binary Golay [23, 12, 7]

2,048

3

(23, 0, 2)

1/2048

Saturates (M > 0)

Exact F2 weights + Lean Thm 17
Exact F2 weights + Lean Thm 17

Twice-Punctured Binary Golay [22, 12, 6]

1,024

3

(22, 0, 2)

1/1024

Saturates (M > 0)

Extended Ternary Golay [12, 6, 6]

729

3

(24, 1, 2)

733/2916

Saturates (M > 0)

Exact F3 Cayley + Lean Thm 17

Perfect Ternary Golay [11, 6, 5]

243

2

(22, 1, 2)

247/972

Saturates (M > 0)

Exact F3 weights + Lean Thm 17
Lean Thm 18 + Suite 5

Witt M24 Near Hexagon

759

3

(30, 1, 3)

763/3036

Saturates (M > 0)

Cameron Graph (M22 )

231

2

(30, 9, 3)

19/12

) Cartan Schur + Lean Thm 21
BREAKS (− 155
231

Conway–Smith (3 · S7 )

63

4

(10, 3, 2)

3/4

1
BREAKS (− 63
)

Cartan Schur + Lean Thm 2

Hall–Doro (PSL2 (25))

65

3

(10, 3, 2)

3/4

1
BREAKS (− 65
)

Cartan Schur + Lean Thm 2

Coxeter Graph

28

4

(3, 0, 1)

−1/2

Breaks (c2 = 1)

Cartan Schur + Lean Thm 19

Foster Graph

90

8

(3, 0, 1)

−1/2

Breaks (c2 = 1)

Lean Thm 19 + Suite 5

Biggs–Smith Graph

102

7

(3, 0, 1)

−1/2

Breaks (c2 = 1)

Lean Thm 19 + Suite 5

Wells (Armanios–Wells) Graph

32

4

(5, 0, 1)

−3/2

Breaks (c2 = 1)

Cartan Schur + Lean Thm 19

Sylvester Graph

36

3

(5, 0, 1)

−3/2

Breaks (c2 = 1)

Cartan Schur + Lean Thm 19

Perkel Graph

57

3

(6, 0, 1)

−2

Breaks (c2 = 1)

Lean Thm 19 + Suite 5

Witt M22 Graph

330

4

(7, 0, 1)

−5/2

Breaks (c2 = 1)

Lean Thm 18 + Suite 5

Livingstone Graph (J1 )

266

4

(11, 0, 1)

−9/2

Breaks (c2 = 1)

Lean Thm 18 + Suite 5

Proof. Python Suite 4 explicitly builds the generator matrices of [24, 12, 8] over F2 and [12, 6, 6] /
[11, 6, 5] over F3 , exhaustively enumerates all 4,096 binary and 729 ternary codewords to confirm
exact weight enumerators (dmin ≥ 5 for all five codes), and directly verifies (a1 , c2 ) = (0, 2) on
the [24, 12, 8] syndrome Cayley graph and (1, 2) on the [12, 6, 6] syndrome Cayley graph (while
[23, 12, 7], [22, 12, 6], and [11, 6, 5] follow from dmin ≥ 5), paired with Lean Theorem 17. Suite 5
explicitly constructs Coxeter (28v), Wells (32v), and Sylvester (36v) with direct Cartan Schur
matches over Q, while Lean Theorems 18–19 certify the remaining sporadic parameter margins and
c2 = 1 evaluations.

6

Dual Machine Verification Architecture and Open Problems

All results are dual-verified with zero floating-point arithmetic in the public MIT repository (GitHub
Actions CI green):
https://github.com/lluiseriksson/drg-ceiling-breakers-twisted-grassmann-ricci
1. Layer 1 — Standalone Zero-Mathlib Lean 4.36.0: The standalone module
lean/DrgCeilingBreakersTwistedGrassmann.lean

formalizes 21 substantive all-parameter theorems (-DwarningAsError=true, Init-only, zero
sorry, zero custom axioms, zero native_decide).
2. Layer 2 — AST-Audited Zero-Float Exact Q Suite: The pure standard-library script
verify/verify_zero_float.py

(fractions.Fraction, fraction-free Bareiss integer nullity, Bunch–Kaufman LDLT inertia,
Gauss–Jordan inverse), runtime AST-audited (ZERO_FLOAT_AST_CLEAN), certifies all 6 suites
with deterministic digest
master_sha256 = d6614c43b668bf34e187d1e8bf7b49b6c4b48ed242f0616decf0ff062a712370.

Open Problems.
1. Higher-µ SRG Ceiling Breakers and the 11 Open v ≤ 2000 Tuples: Having established the first
D = 2, µ = 3 SRG ceiling breaker via the Cameron graph srg(231, 30, 9, 3), does any SRG with
µ ≥ 4 (such as the open pseudo-GQ parameter set (1408, 84, 20, 4)) or any of the 10 sporadic
µ = 2 tuples up to v ≤ 2000 both exist and break the triangle ceiling?
9


Table 2: Exact theorem-to-artifact verification boundary for ARR-2026-7P63PBWP1H9E5S2S v1.
Paper Result

Layer 1 (Lean 4.36.0, 21 Thms)

Layer 2 (Exact Q Python, 6 Suites)

Thm 2.1 (c2 ≥ 2 breakers)

Thms 1–2, 21 (Hall’s 3 + Cameron)

Suite 1 (21v, 63v, 65v, 231v + Cartan)

Hall [7] & S(3, 6, 22)

Suite 2 (5 graphs + full µ ≤ 1001 scan)

Clique + Weyl + Bose–Bruck

Thm 3.1 (Lg (n), Steiner, SRG) Thms 3–8, 20 (quotient/Weyl/concavity)

Analytic Component

Thm 4.1 (all-(q, e) Jeq )

Thms 9–16 (blocks, Diophantine, ordering) Suite 3 (Bareiss+LDLT (2, 2), (3, 2), (2, 3)) AG(e + 1, q) + T2b2 tensor blocks

Thm 5.1 (Golay & Sporadic)

Thms 17–19 (5 Golay + 8 sporadic)

Suites 4–5 (exact F2 /F3 codes + Cartan)

BCN [3] Ch. 11 & 13 arrays

2. Infinite Families of c2 ≥ 2 Ceiling Breakers: Do there exist infinite families of c2 ≥ 2 DRGs
(e.g., antipodal covers or pseudo-geometric SRGs with a1 ≥ 3) breaking the triangle ceiling for
arbitrarily large v?
3. Complete Classification of Non-Vertex-Transitive DRGs: Beyond van Dam–Koolen’s Jeq (2e +
1, e), do other non-vertex-transitive DRGs (e.g., twisted dual polar or Munemasa–Koolen constructions) exhibit analogous Galois-conjugate BSM orbit splitting?

References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123 (1985), 177–206.
[2] R. C. Bose, Strongly regular graphs, partial geometries and partially balanced designs, Pacific
J. Math. 13 (1963), 389–419.
[3] A. E. Brouwer, A. M. Cohen, and A. Neumaier, Distance-Regular Graphs, Ergebnisse der
Mathematik und ihrer Grenzgebiete, Vol. 18, Springer, Berlin, 1989.
[4] R. H. Bruck, Finite nets II: Uniqueness and imbedding, Pacific J. Math. 13 (1963), 421–457.
[5] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[6] W. S. Connor, The uniqueness of the triangular association scheme, Ann. Math. Statist. 29
(1958), 262–266.
[7] J. I. Hall, Locally Petersen graphs, J. Graph Theory 4 (1980), 173–187.
[8] D. G. Higman, Finite permutation groups of rank 3, Math. Z. 86 (1964), 145–156.
[9] A. J. Hoffman, On the uniqueness of the triangular association scheme, Ann. Math. Statist.
31 (1960), 492–497.
[10] H. Li, M. Junge, and C. Rouzé, Complete modified logarithmic Sobolev inequalities for quantum
Markov semigroups, J. Funct. Anal. 283 (2022), 109551.
[11] S. S. Shrikhande, The uniqueness of the L2 association scheme, Ann. Math. Statist. 30 (1959),
781–798.
[12] E. R. van Dam and J. H. Koolen, A new family of distance-regular graphs with unbounded
diameter, Invent. Math. 162 (2005), 189–193.
[13] L. Eriksson, The Nonlocal Quantum Bochner–Sherman–Morrison Formula for Davies Graphs,
Exponential Hypercube Curvature, and Coherent Healing, AIRR ARR-2026-598NVGA40Z8Z980X
(2026).
[14] L. Eriksson, The Universal Strongly Regular Graph Quantum Ricci Master Equation, AIRR
ARR-2026-2F5ZQCTWKZ803TTQ (2026).

10


[15] L. Eriksson, The Arbitrary-Diameter Distance-Regular Graph Quantum Ricci Master Equation: Complete Classification Across All Classical Bannai–Ito Association Schemes, AIRR
ARR-2026-75DC6J4B258428GV (2026).

11
