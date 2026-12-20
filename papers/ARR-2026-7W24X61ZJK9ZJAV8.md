# Planar Refutation, All-Parity Regular Thresholds, Chromatic Sub-2n Bounds, and Matching-Swap Barriers for (Delta+2)-Colouring Reconfiguration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7W24X61ZJK9ZJAV8/](https://airr.science/papers/ARR-2026-7W24X61ZJK9ZJAV8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7W24X61ZJK9ZJAV8/ARR-2026-7W24X61ZJK9ZJAV8-v1.pdf](https://airr.science/papers/ARR-2026-7W24X61ZJK9ZJAV8/ARR-2026-7W24X61ZJK9ZJAV8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7W24X61ZJK9ZJAV8` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** graph colouring reconfiguration, Kempe chains, planar bipartite graphs, icosahedron, Tutte-Berge formula, factor-critical graphs, list colouring, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.03/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267w24x61zjk9zjav8.v1](https://n2t.net/ark:/77985/a1arr20267w24x61zjk9zjav8.v1)

## How to Cite

> Lluis Eriksson (2026). Planar Refutation, All-Parity Regular Thresholds, Chromatic Sub-2n Bounds, and Matching-Swap Barriers for (Delta+2)-Colouring Reconfiguration. AIRR.SCIENCE, ARR-2026-7W24X61ZJK9ZJAV8 (v1). https://airr.science/papers/ARR-2026-7W24X61ZJK9ZJAV8/

```bibtex
@article{arr_2026_7w24x61zjk9zjav8,
  author  = {Lluis Eriksson},
  title   = {{Planar Refutation, All-Parity Regular Thresholds, Chromatic Sub-2n Bounds, and Matching-Swap Barriers for (Delta+2)-Colouring Reconfiguration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7W24X61ZJK9ZJAV8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7W24X61ZJK9ZJAV8/},
}
```

## Abstract

For a finite simple graph G on n vertices with maximum degree Delta and matching number mu, the k-colouring reconfiguration graph R_k(G) connects proper k-colourings differing at a single vertex. Cambie, Cames van Batenburg, and Cranston (European J. Combin., 2024) proved diam R_{Delta+2}(G) <= n + 2*mu <= 2n - 1 and conjectured diam R_{Delta+2}(G) = n + mu, highlighting planar graphs as a key test class. Cames van Batenburg (2026) recently disproved the general n+mu conjecture via nonplanar subdivisions G_t (diam R_{Delta+2} >= n + (3/2)*mu - 2) and even-degree regularisations (Delta >= 8 even), leaving open planar graphs, odd-degree regular graphs, universal bounds below 2n-1 toward the (3/2)n conjecture, and the optimality of the (1/2)*mu lower bound. We resolve four of these open directions: (1) Planar Refutation and Exact Barriers: we introduce distance-2-coloured subdivisions G(H,c) preserving planarity and proving diam R_{2q}(G(H,c)) >= n + ceil(Phi(H)/2), where Phi(H) = min_{S subset V(H)} (3(|V(H)|-|S|) + 2|E(H[S])|). Taking H = Icos with its antipodal 6-colouring gives an explicit 72-vertex 2-connected planar bipartite graph (Delta=10, mu=12) with diam R_{12}(G(Icos)) >= 85 = n + mu + 1 (yielding infinitely many planar bipartite graphs with diam R_{12} >= n + (13/12)*mu); taking the 10-vertex gyroelongated square bipyramid J_17 raises the planar excess to n + (11/10)*mu (Delta=16, and a 58-vertex 2-connected planar bipartite list-reconfiguration counterexample). Conversely, the Four-Color Theorem forces Phi(H)/(2|V(H)|) <= 9/8 for every planar H, while Brooks's Theorem forces Phi(H) <= 2|V(H)| whenever Delta(H) <= 3, complemented by an explicit 20-step sequence showing dist_{R_8(G_4)}(alpha,beta) = 20 = n + mu. (2) All-Parity Regular Counterexamples and Stability Threshold: coupling a private-leaf odd-degree core G_t^odd (Delta = 2t-1 >= 9) to bipartite leaf gadgets B_1(Delta) and Tutte-Berge factor-critical gadgets B_2(Delta) with zero matching-number inflation yields Delta-regular graphs H_Delta^odd with diam R_{Delta+2}(H_Delta^odd) >= n + mu + floor((Delta-5)/4) for every odd Delta >= 9 (at Delta=9: n=2020, mu=990, diam R_{11} >= 3011), establishing k_Delta >= Delta+3 for all integers Delta >= 8. (3) Chromatic Sub-2n Upper Bounds: iterated colour-class averaging with a common-palette list induction proves diam R_k(G) <= (2 - 1/r + (2/r)*sum_{j=0}^{r-3} (r-2-j)/(k-j)) * n for every r-colourable graph (r >= 2) and k >= max(Delta+2, r-1), giving sub-2n bounds for all 3-colourable (outerplanar and triangle-free planar) graphs at k >= max(Delta+2, 3) and all planar graphs at k >= max(Delta+2, 7). (4) Exact 1/2 Barrier for Fixed-Matching Swaps: for every Delta >= 3, complementary-factor Delta-regular graphs G_Delta on 2*p(Delta) vertices have doubled matching graph Ghat(M) containing two disjoint K_{p(Delta)} cliques, showing no pair of proper (Delta+2)-colourings can interchange colours on more than (Delta+2)/p(Delta) -> 1/2 of the edges of M. All finite graph certificates, exhaustive subset evaluations, the 20-step G_4 sequence, odd-regular gadget invariants, and algebraic inequalities are independently verified by an AST-pure zero-float exact-Q Python suite (16/16 pytest -W error) and formalized in pure-Init Lean 4.36.0 (22/22 theorems, zero sorry, zero Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-7W24X61ZJK9ZJAV8 v1 [math.CO] 16 Dec 2026

Planar Refutation, All-Parity Regular Thresholds,
Chromatic Sub-2n Bounds, and Matching-Swap
Barriers for (∆ + 2)-Colouring Reconfiguration
Lluis Eriksson
December 2026

Abstract
For a finite simple graph G on n vertices with maximum degree ∆ and matching number µ,
the k-colouring reconfiguration graph Rk (G) connects proper k-colourings differing at a single
vertex. Cambie, Cames van Batenburg, and Cranston (European J. Combin., 2024) proved
diam R∆+2 (G) ≤ n + 2µ ≤ 2n − 1 and conjectured diam R∆+2 (G) = n + µ, highlighting
planar graphs as a key test class. Cames van Batenburg (2026) recently disproved the
general n + µ conjecture via nonplanar subdivisions Gt (diam R∆+2 ≥ n + 32 µ − 2) and
even-degree regularisations (∆ ≥ 8 even), leaving open planar graphs, odd-degree regular
graphs, universal bounds below 2n − 1 toward the 32 n conjecture, and the optimality of the
1
2 µ lower bound.
We resolve four of these open directions:
1. Planar Refutation and Exact Barriers. We introduce distance-2-coloured subdivisions G(H, c) preserving planarity and proving diam R2q (G(H, c)) ≥ n+⌈Φ(H)/2⌉, where
Φ(H) = minS⊆V (H) (3(|V (H)| − |S|) + 2|E(H[S])|). Taking H = Icos with its antipodal
6-colouring gives an explicit 72-vertex 2-connected planar bipartite graph (∆ = 10,
µ = 12) with diam R12 (G(Icos)) ≥ 85 = n + µ + 1 (yielding infinitely many planar
bipartite graphs with diam R12 ≥ n + 13
12 µ); taking the 10-vertex gyroelongated square
bipyramid J17 raises the planar excess to n + 11
10 µ (∆ = 16, and a 58-vertex 2-connected
planar bipartite list-reconfiguration counterexample). Conversely, the Four-Color Theorem forces Φ(H)/(2|V (H)|) ≤ 98 for every planar H, while Brooks’s Theorem forces
Φ(H) ≤ 2|V (H)| whenever ∆(H) ≤ 3, complemented by an explicit 20-step sequence
showing distR8 (G4 ) (α, β) = 20 = n + µ.
2. All-Parity Regular Counterexamples and Stability Threshold. By coupling a
private-leaf odd-degree core Godd
(∆ = 2t − 1 ≥ 9) to bipartite leaf gadgets B1 (∆) and
t
Tutte–Berge factor-critical gadgets B2 (∆) that incur zero matching-number inflation, we
odd
odd
construct ∆-regular graphs H∆
with diam R∆+2 (H∆
) ≥ n + µ + ⌊(∆ − 5)/4⌋ for every
odd ∆ ≥ 9. Combined with the even case, the stability threshold satisfies k∆ ≥ ∆ + 3 for
all integers ∆ ≥ 8.
an r-colouring
3. Chromatic Sub-2n Upper Bounds. Iterating colour-class averaging overP

r−3
with a common-palette list induction proves diam Rk (G) ≤ 2 − 1r + 2r j=0 r−2−j
n
k−j
for every r-colourable graph (r ≥ 2) and k ≥ max(∆ + 2, r − 1). In particular, every
3-colourable graph (including all outerplanar and triangle-free planar graphs) satisfies
2
diam Rk (G) ≤ ( 53 + 3k
)n < 2n for all k ≥ max(∆ + 2, 3), and every planar graph satisfies
7
1
1
diam Rk (G) ≤ ( 4 + k + 2(k−1)
)n < 2n for all k ≥ max(∆ + 2, 7).
1
4. Exact 2 Barrier for Fixed-Matching Swaps. For every ∆ ≥ 3, complementary-factor
∆-regular graphs G∆ on 2p(∆) vertices (p = 2∆ − 1 for odd ∆, p = 2∆ − 2 for even
d
∆) have doubled matching graph G
∆ (M ) containing two disjoint cliques Kp(∆) , showing
∆+2
that no pair of proper (∆ + 2)-colourings can interchange colours on more than p(∆)
→ 21
of the edges of M .
All finite graph certificates, exhaustive subset evaluations, the 20-step G4 sequence, oddregular gadget invariants, and algebraic inequalities are independently verified by an AST-pure

1


zero-float exact-Q Python suite and formalized in pure-Init Lean 4.36.0 (22 theorems, zero
sorry, zero Classical.choice).

1

Introduction

Given a finite simple graph G = (V, E) on n = |V | vertices and an integer k ≥ 1, the k-colouring
reconfiguration graph Rk (G) has as vertices all proper k-colourings of G, with two colourings
adjacent if and only if they differ on exactly one vertex [13]. More generally, for a list-assignment
L : V (G) → 2N , the L-colouring reconfiguration graph RL (G) connects proper L-colourings
differing at a single vertex.
When k ≤ ∆(G) + 1 (where ∆ = ∆(G) denotes the maximum degree), Rk (G) can be
disconnected, as already witnessed by K∆+1 . For k ≥ ∆(G) + 2, Rk (G) is always connected:
Jerrum [9] gave an exponential diameter bound, Cereceda [6] improved this to O(n∆), and
Bonamy and Bousquet [2] established the tight bound ⌊3n/2⌋ for complete graphs. In a landmark
paper, Cambie, Cames van Batenburg, and Cranston [4] proved the linear upper bounds
diam RL (G) ≤ n(G) + 2µ(G) ≤ 2n(G) − 1

(1)

whenever |L(v)| ≥ degG (v) + 2 for all v ∈ V (G) (where µ(G) is the matching number of G),
and proved diam RL (G) ≤ n(G) + µ(G) whenever |L(v)| ≥ 2 degG (v) + 1. They conjectured
that diam RL (G) ≤ n(G) + µ(G) (and hence diam R∆+2 (G) = n(G) + µ(G)) holds universally
at the connectivity threshold |L(v)| ≥ degG (v) + 2, verified it for trees, cactuses, and complete
bipartite graphs, and listed planar graphs, outerplanar graphs, subcubic graphs, and complete
multipartite graphs as primary open classes. De Meyer [7] subsequently settled subcubic graphs
(∆ ≤ 3) and complete multipartite graphs in the affirmative.
Very recently, Cames van Batenburg [5] disproved the general n+µ conjecture by constructing,
for every t ≥ 2, the bipartite double-subdivision Gt of Kt (n = t2 , ∆ = 2t − 2, µ = t) satisfying
3
diam R2t (Gt ) ≥ n(Gt ) + µ(Gt ) − 2,
2
which strictly exceeds n+µ for all t ≥ 5 (∆ ≥ 8). By attaching bipartite gadgets K∆,∆ −M(∆−2)/2
to each degree-2 vertex of Gt , he further obtained ∆-regular counterexamples for every even ∆ ≥ 8,
showing that the stability threshold k∆ (the least integer such that diam Rk (G) = n(G) + µ(G)
for all k ≥ k∆ and all graphs of maximum degree ∆) satisfies k∆ ≥ ∆ + 3 for all even ∆ ≥ 8.
He also proved diam Rk (G) ≤ ⌊3n/2⌋ for all bipartite graphs, proved the general lower bound
µ > n + 21 µ, and emphasized the surviving central conjecture:
diam R∆+2 (G) ≥ n + ⌊(∆+2)/2⌋
∆
Conjecture 19 of [5]: For every graph G and every k ≥ ∆(G) + 2, diam Rk (G) ≤
3
2 n(G).
Alongside Conjecture 19, Section 8 of [5] posed several explicit open problems: (i) whether
diam R∆+2 (G) = n+µ holds for planar or outerplanar graphs; (ii) extending regular counterexamples and k∆ ≥ ∆+3 beyond even degrees; (iii) improving the universal upper bound 2n−1 toward
3
1
2 n; and (iv) whether the universal lower bound constant η ∈ [ 2 , 1] in diam R∆+2 (G) ≥ n + ηµ
1
can be pushed above 2 .

1.1

Main Results

In this paper we resolve the planar problem in the negative, close the odd-degree parity gap
for regular counterexamples and k∆ ≥ ∆ + 3, establish the first sub-2n upper bounds for all
bounded-chromatic (including outerplanar and planar) graph classes, and prove an exact 12
barrier for the fixed-matching swap method.

2


Theorem 1.1 (Planar Bipartite Refutation and Exact Subdivision Barriers). For any finite
simple graph H on t = |V (H)| vertices, define the subset-excess functional

Φ(H) := min 3(t − |S|) + 2|E(H[S])| .
(2)
S⊆V (H)

(a) Distance-2-coloured lift. If H has t ≥ 2 vertices and no isolated vertices, and H 2 admits a
proper q-colouring c : V (H) → [q] (q ≥ 2), then there exists a bipartite graph G(H, c) with
∆(G(H, c)) = 2(q − 1), µ(G(H, c)) = τ (G(H, c)) = t, and


Φ(H)
diam R2q (G(H, c)) ≥ n(G(H, c)) +
.
(3)
2
Moreover, G(H, c) is planar whenever H is planar, and has no pendant vertices (and is
2-connected when H is 2-connected) whenever H is (q − 1)-regular. For list colourings
(|L(v)| ≥ deg(v) + 2), the pure double-subdivision G(H) (which is planar when H is planar
and 2-connected when H is 2-connected) satisfies diam RL (G(H)) ≥ n(G(H)) + ⌈Φ(H)/2⌉
with no distance-2 colouring required.
(b) Planar bipartite counterexamples. Taking H = Icos (the 12-vertex icosahedron) with
its antipodal 6-colouring (q = 6) yields an explicit 72-vertex 2-connected planar bipartite graph G(Icos) with ∆ = 10, µ = 12, Φ(Icos) = 26, and diam R12 (G(Icos)) ≥
85 = n + µ + 1; taking disjoint copies yields infinitely many planar bipartite graphs
with diam R12 (G) ≥ n(G) + 13
12 µ(G). Taking H = J17 (the 10-vertex gyroelongated square
2
bipyramid, χ(J17 ) = 9) gives Φ(J17 ) = 21, yielding infinitely many planar bipartite graphs
(∆ = 16) with diam R18 (G) ≥ n(G) + 11
10 µ(G) and a 58-vertex 2-connected planar bipartite
list-reconfiguration counterexample G(J17 ) with diam RL (G(J17 )) ≥ 69 = n + µ + 1.
(c) Four-Color and Brooks barriers. Every planar graph H satisfies Φ(H) ≤ 94 |V (H)|, so
Φ(H)
9
2|V (H)| ≤ 8 . Every graph H with ∆(H) ≤ 3 satisfies Φ(H) ≤ 2|V (H)|, so the lower
bound (3) never exceeds n + µ whenever ∆(G(H, c)) ≤ 6 (or for any subcubic base graph
H); at the Brooks extremal H = K4 (G4 , n = 16, ∆ = 6, µ = 4), an explicit 20-step proper
8-colouring sequence proves distR8 (G4 ) (α, β) = 20 = n + µ.
Theorem 1.2 (All-Parity Regular Counterexamples and Stability Threshold). For every odd
odd on
integer ∆ = 2t − 1 ≥ 9 (t ≥ 5), there exists an explicit ∆-regular graph H∆
odd
n(H∆
) = (t2 + t) + 2∆t + (∆2 + 2∆ − 4)t(t − 1)

vertices with exact matching number
odd
µ(H∆
) = t + ∆t +

∆2 + 2∆ − 5
t(t − 1)
2

such that
odd
odd
odd
diam R∆+2 (H∆
) ≥ n(H∆
) + µ(H∆
)+


∆−5
4


odd
odd
> n(H∆
) + µ(H∆
).

(4)

In particular, for ∆ = 9, H9odd has n = 2020, µ = 990, and diam R11 (H9odd ) ≥ 3011, yielding
infinitely many 9-regular graphs with diam R11 (H) ≥ n(H) + 991
990 µ(H). Combined with [5,
Theorem 9] for even ∆ ≥ 8, there exist infinitely many ∆-regular counterexamples and k∆ ≥ ∆+3
for every integer ∆ ≥ 8.

3


Theorem 1.3 (Chromatic Sub-2n Reconfiguration Bounds). Let G be an r-colourable graph
(r ≥ 2) on n vertices, and let k ≥ max(∆(G) + 2, r − 1). Then
r−3

diam Rk (G) ≤ Cr (k) n,

Cr (k) := 2 −

1 2Xr−2−j
+
.
r r
k−j

(5)

j=0

In particular, improving asymptotically on the universal 2n − 1 bound of [4] (with Cr (k) < 2):
 Every 3-colourable graph (hence every outerplanar graph and every triangle-free planar graph)
2
satisfies diam Rk (G) ≤ 53 + 3k
n ≤ 17
9 n < 2n for all k ≥ max(∆ + 2, 3).
 Every 4-colourable graph (hence every planar graph by the Four-Color Theorem [11]) satisfies
1
diam Rk (G) ≤ 74 + k1 + 2(k−1)
n < 2n for all k ≥ max(∆ + 2, 7).
Theorem 1.4 (Exact 12 Barrier for Fixed-Matching Colour Swaps). For every integer ∆ ≥ 3, let
p(∆) = 2∆ − 1 if ∆ is odd and p(∆) = 2∆ − 2 if ∆ is even. There exists a ∆-regular graph G∆
on n = 2p(∆) vertices equipped with a perfect matching M of size µ(G∆ ) = p(∆) (recovering the
Petersen graph at ∆ = 3) such that the doubled matching graph
d
G
∆ (M ) = V (G∆ ), E(G∆ ) ∪ {π(x)π(y) : xy ∈ E(G∆ )}


(where π exchanges the endpoints of each edge of M ) contains two vertex-disjoint cliques of order
p(∆). Consequently, for every pair of proper (∆ + 2)-colourings α, β of G∆ that interchange
colours along a submatching M ∗ ⊆ M ,
|M ∗ |
∆+2
1
≤
= + O(∆−1 ).
µ(G∆ )
p(∆)
2

(6)

Thus the asymptotic constant η = 12 in [5, Theorem 14] cannot be improved by any fixed-matching
swap proof.
Table 1 summarizes how Theorems 1.1–1.4 advance the open-problem landscape of [4, 5].
Table 1: Summary of main results and their impact on open problems from [4, 5].
Open Problem / Target

Prior State of the Art

This Paper

Result

Planar graphs (diam = n + µ?)
Planar excess ceiling via G(H, c)
Subcubic base H (∆ ≤ 6)
∆-regular counterexamples
Stability threshold k∆ ≥ ∆ + 3
Upper bound vs. 2n − 1
Lower constant η ∈ [ 12 , 1]

Open [4, 5]
—
G4 bound tied at n + µ
Even ∆ ≥ 8 only [5]
Even ∆ ≥ 8 only [5]
2n − 1 [4] (bip. 23 n)
b
η ≥ 21 via G(M
) [5]

Disproved via G(Icos) and G(J17 , c)
11
µ attained vs. 98 µ 4CT ceiling
10
Brooks Φ ≤ 2t; G4 exact 20 steps
All integers ∆ ≥ 8 (odd via B2 )
All integers ∆ ≥ 8
Sub-2n for r-col. (planar k ≥ 7)
b
Sharp 21 barrier for G(M
) swaps

Thm. 1.1(a,b)
Thm. 1.1(b,c)
Thm. 1.1(c)
Thm. 1.2
Thm. 1.2
Thm. 1.3
Thm. 1.4

2

Planar Bipartite Refutation and Subdivision Barriers

2.1

The Distance-2-Coloured Subdivision Construction

Construction 2.1 (Distance-2-coloured subdivision G(H, c)). Let H = (V (H), E(H)) be a finite
simple graph on t = |V (H)| ≥ 2 vertices with no isolated vertices, and let c : V (H) → {1, . . . , q}
(q ≥ 2) be a proper colouring of the square graph H 2 , meaning that c(u) ̸= c(v) whenever
1 ≤ distH (u, v) ≤ 2. Equivalently, c is a proper colouring of H such that for every x ∈ V (H), all
neighbours of x in H receive pairwise distinct colours different from c(x).
Form a bipartite graph G(H, c) with parts X and Y = Ysub ⊔ Yleaf as follows:
1. Let X = {xv : v ∈ V (H)} be a copy of V (H).
4


2. For each edge uv ∈ E(H), introduce two degree-2 subdivision vertices yu,v , yv,u ∈ Ysub , each
adjacent to both xu and xv .
3. For each vertex v ∈ V (H) and each colour j ∈ {1, . . . , q} \ ({c(v)} ∪ c(NH (v))) absent from
the closed neighbourhood of v in H, attach two degree-1 pendant leaves pv,j , qv,j ∈ Yleaf
adjacent solely to xv .
Equip G(H, c) with the 2q-colour palette {a1 , . . . , aq , b1 , . . . , bq } and define two 2q-colourings
α, β by:
vertex
α
β
xv
ac(v) bc(v)
yu,v
bc(u) ac(v)
pv,j
bc(v)
aj
qv,j
bj
ac(v)
Lemma 2.2 (Basic Structural Properties of G(H, c)). Under the hypotheses of Construction 2.1:
(i) degG(H,c) (xv ) = 2(q − 1) for every v ∈ V (H) and degG(H,c) (y) ∈ {1, 2} for every y ∈ Y ;
hence ∆(G(H, c)) = 2(q − 1) and k = 2q = ∆(G(H, c)) + 2.
(ii) µ(G(H, c)) = τ (G(H, c)) = t.
(iii) Both α and β are proper 2q-colourings of G(H, c) with α(w) ̸= β(w) for every vertex w.
(iv) If H is planar, then G(H, c) is planar. If H is (q − 1)-regular, then Yleaf = ∅; if in addition
H is 2-connected, then G(H, c) is 2-connected. Likewise, the pure double-subdivision G(H)
is planar whenever H is planar and 2-connected whenever H is 2-connected.
Proof. (i) Because c is a proper colouring of H 2 , |c(NH (v))| = degH (v) ≤ q − 1 and c(v) ∈
/
c(NH (v)). Each of the degH (v) neighbours u ∈ NH (v) contributes two edges (xv yv,u and xv yu,v ),
and each of the (q − 1) − degH (v) missing colours j contributes two leaf edges (xv pv,j and xv qv,j ),
giving degG(H,c) (xv ) = 2(q − 1) ≥ 2.
(ii) Since Y is an independent set, X is a vertex cover of size t, so µ(G(H, c)) ≤ τ (G(H, c)) ≤ t.
Conversely, because H has no isolated vertices, choose for each v ∈ V (H) an arbitrary neighbour
u(v) ∈ NH (v); the edges xv yv,u(v) (v ∈ V (H)) have pairwise distinct endpoints in Ysub , forming
a matching of size t. Thus µ = τ = t.
(iii) For any edge uv ∈ E(H), c(u) ̸= c(v) because c is proper on H, and all a-colours
are disjoint from all b-colours. Hence on xu yu,v we have α(xu ) = ac(u) ̸= bc(u) = α(yu,v )
and β(xu ) = bc(u) ̸= ac(v) = β(yu,v ); on xv yu,v we have α(xv ) = ac(v) ̸= bc(u) = α(yu,v ) and
β(xv ) = bc(v) ̸= ac(v) = β(yu,v ). On xv pv,j and xv qv,j we have j ̸= c(v) and a-colours disjoint
from b-colours, so all leaf edges are proper in both α and β. Every vertex receives an a-colour in
one colouring and a b-colour in the other, so α(w) ̸= β(w) everywhere.
(iv) Starting from a planar embedding of H, doubling each edge into a narrow 2-gon and
subdividing each parallel edge once preserves planarity (giving the pure double-subdivision
G(H)), and attaching pendant leaves inside an incident face preserves planarity. When H is
(q − 1)-regular, |c(NH (v))| = q − 1 for every v, so Yleaf = ∅ and G(H, c) = G(H). For G(H), if
H is 2-connected, deleting any xv leaves H − v connected (and every remaining yu,v , yv,u still
attached to xu ∈ X \ {xv }), while deleting any yu,v leaves yv,u connecting xu and xv , so G(H) is
2-connected.
Proof of Theorem 1.1(a). Set n := n(G(H, c)). Consider any shortest reconfiguration sequence
from α to β in R2q (G(H, c)) and write its length as n + r, where r counts recolourings beyond
the first at each vertex (every vertex is recoloured at least once by Lemma 2.2(iii)). Call a vertex
repeated if it is recoloured at least twice. Let X1 , X2 , X3 partition X according to whether xv is
recoloured once, twice, or at least three times, and let S = {v ∈ V (H) : xv ∈ X1 }.
We verify the two key blocking claims adapted from [5]:
 Claim 1: Every xv ∈ X2 has a repeated neighbour in Y . Suppose xv follows ac(v) → γ → bc(v)
for some γ ∈ {a1 , . . . , aq , b1 , . . . , bq } \ {ac(v) , bc(v) }. Write γ = aj or γ = bj with j ̸= c(v).

5


– If j ∈ c(NH (v)), let u ∈ NH (v) be the unique neighbour of v in H with c(u) = j. If
γ = bj , then yu,v (with α = bj , β = ac(v) ) must leave bj before xv takes bj , i.e., while
xv still holds ac(v) , so yu,v cannot jump directly to ac(v) and must repeat. If γ = aj ,
suppose yv,u (with α = bc(v) , β = aj ) were not repeated; its unique move bc(v) → aj
cannot occur before xv takes aj (or it would block xv ), cannot occur while xv holds
aj (properness), and cannot occur after xv takes bc(v) (since yv,u still holds bc(v) ), a
contradiction; hence yv,u repeats.
– If j ∈
/ c(NH (v)), the identical argument shows that the private leaf qv,j (when γ = bj )
or pv,j (when γ = aj ) repeats.
 Claim 2: For every edge uv ∈ E(H[S]), at least one of yu,v , yv,u is repeated. Indeed, if
neither repeats, then writing w1 ≺ w2 when the unique recolouring of w1 precedes that of w2 ,
properness on xv − yu,v − xu requires xv ≺ yu,v ≺ xu , whereas properness on xu − yv,u − xv
requires xu ≺ yv,u ≺ xv , a contradiction.

Let y be the total number of repeated vertices in Y . The repeated vertices in Ysub with both
endpoints in X1 contribute at least |E(H[S])| by Claim 2, and are completely disjoint from
repeated vertices in Y adjacent to X2 . Since every vertex of Y has degree at most 2 in G(H, c),
each repeated neighbour of X2 is counted at most twice in Claim 1, so there are at least |X2 |/2
repeated vertices in Y adjacent to X2 . Therefore
y ≥ |E(H[S])| +

|X2 |
,
2

r ≥ |X2 | + 2|X3 | + y.

Doubling yields
2r ≥ 3|X2 | + 4|X3 | + 2|E(H[S])| = 3(t − |S|) + 2|E(H[S])| + |X3 | ≥ Φ(H),

(7)

and integrality of r gives r ≥ ⌈Φ(H)/2⌉, establishing (3).
Finally, for list colourings (|L(w)| ≥ deg(w) + 2), discard Yleaf and form the pure doublesubdivision G(H) on X ⊔ Ysub , assigning each v ∈ V (H) its own private pair (av , bv ) (using 2t
colours globally), setting α(xv ) = av , β(xv ) = bv , α(yu,v ) = bu , β(yu,v ) = av , and equipping each
xv with the list
L(xv ) = {av , bv } ∪ {au , bu : u ∈ NH (v)}

(|L(xv )| = 2 degH (v) + 2 = degG(H) (xv ) + 2),

and each yu,v with the 4-element list L(yu,v ) = {au , bu , av , bv } (|L(yu,v )| = 4 = degG(H) (yu,v ) + 2).
Claims 1 and 2 hold verbatim without any distance-2 colouring, yielding diam RL (G(H)) ≥
n(G(H)) + ⌈Φ(H)/2⌉.

2.2

Explicit Planar Bipartite Counterexamples: Icos and J17

Proof of Theorem 1.1(b). Icosahedral construction (G(Icos)). Let H = Icos be the 12-vertex,
30-edge, 5-regular icosahedron, labeled with north pole 0, upper 5-cycle (1, 2, 3, 4, 5), lower 5-cycle
(6, 7, 8, 9, 10) (with 1 + i adjacent to 6 + i and 6 + ((i − 1) mod 5)), and south pole 11. Identifying
each vertex with its unique antipode at graph distance 3 defines the 6-colouring
c(0) = c(11) = 1,

c(1) = c(8) = 2,

c(2) = c(9) = 3,

c(3) = c(10) = 4,

c(4) = c(6) = 5,

c(5) = c(7) = 6.

Because every vertex v of Icos has degree 5 and its closed neighbourhood N [v] meets each
of the 6 antipodal pairs in exactly one vertex (antipodes lie at graph distance 3 > 2), c is
a proper 6-colouring of Icos2 (Figure 1(a)). Since Icos is 5-regular and 3-connected planar,
Lemma 2.2 gives a 2-connected planar bipartite graph G(Icos) := G(Icos, c) (coinciding with the
pure double-subdivision since Yleaf = ∅) with n = 12 + 2 · 30 = 72, |E| = 120, ∆ = 10, k = 12,
µ = 12, and Yleaf = ∅.
To prove Φ(Icos) = 26, we evaluate 3(12 − |S|) + 2|E(Icos[S])| over all S ⊆ V (Icos):
6


(a) Planar Icosahedron H = Icos: Antipodal 6-Coloring of H 2

(b) Planar Excess Ratios vs. the Exact Four-Color 98 Ceiling
1.150

3

2

1.125

5

Planar counterexample zone (1, 98 ]

4

1

2

Excess ratio vs. |V(H)|

6

3

4

6
5

J17 ( 11
)
10

Stable diameter n + μ (ratio 1)

1.100

Four-Color barrier Φ(H)/(2|V|) ≤ 98

Icos ( 13
)
12

Unrounded Φ(J17)/(2|V|) = 21
20

1.075

Φ(H)/(2|V|) = 1 (no excess)
⌈Φ(H)/2⌉/|V| > 1 (refutes n + μ)

1.050

Φ/(2|V|) = 21
20

1.025
J51

1.000
K4 (Δ = 6)

Oct

J84

6

8

0.975

1
Each edge uv ↦ {yuv, yvu} yields 72-vertex 2-connected planar bipartite G(Icos) (Δ = 10, μ = 12)

4

9

10

12

Base planar graph order |V(H)| = μ(G(H, c))

Figure 1: (a) Planar Schlegel embedding of the 12-vertex icosahedron H = Icos with its antipodal
distance-2 6-colouring c (antipodal vertices share the same colour 1, . . . , 6; every vertex sees all
5 other colours in its neighbourhood). (b) Unrounded ratios Φ(H)/(2|V (H)|) and integer excess
guarantees ⌈Φ(H)/2⌉/|V (H)| across maximal planar triangulations (K4 , Oct, J84 , J51 , J17 , Icos)
vs. the n + µ threshold (1) and the exact Four-Color ceiling Φ(H)/(2|V (H)|) ≤ 89 .
 |S| ≤ 3: 3(12 − |S|) ≥ 27 > 26. (Indeed α(Icos) = 3, giving 27 on any independent triple.)
 |S| = 4: since α(Icos) = 3, every 4-subset induces at least 1 edge, so 3(8) + 2(1) = 26.
Equality holds on exactly 30 subsets (each inducing
K2 ⊔ 2K1 ).

12
 |S| = 5: exhaustive verification over all 5 = 792 subsets confirms min |E(Icos[S])| = 3,
giving 3(7) + 2(3) = 27 > 26.
 |S| ≥ 6: exhaustive verification across all 212 = 4096 subsets (certified both by exact zero-float
Python and by pure kernel decide in Lean 4.36.0, Theorem phi icos ge 26) establishes
3(12 − |S|) + 2|E(Icos[S])| ≥ 26 universally.
Thus Φ(Icos) = 26, so Theorem 1.1(a) gives diam R12 (G(Icos)) ≥ 72 + 13 = 85 = n + µ + 1.
Taking s ≥ 1 disjoint copies of G(Icos) yields planar bipartite graphs with n = 72s, µ = 12s,
∆ = 10, and diam R12 ≥ 85s = n + 13
12 µ.
Gyroelongated square bipyramid (J17 ). Let H = J17 be the 10-vertex, 24-edge maximal
planar triangulation [10] formed by an upper 4-cycle (0, 1, 2, 3), a lower 4-cycle (4, 5, 6, 7) with
antiprism edges (i, 4 + i) and (i, 4 + ((i − 1) mod 4)) (for i ∈ Z4 ), north apex 8 adjacent
to {0, 1, 2, 3}, and south apex 9 adjacent to {4, 5, 6, 7}. Vertices 8 and 9 lie at distance 3
2 ) = 9 via
in J17 , whereas every other pair of vertices lies at distance at most 2, so χ(J17
c(v) = v + 1 (0 ≤ v ≤ 7) and c(8) = c(9) = 9. Exhaustive evaluation over all 210 = 1024
subsets (independently kernel-checked in Lean 4.36.0, Theorem phi j17 ge 21) gives Φ(J17 ) = 21
(attained exclusively on independent triples, |S| = 3, |E| = 0). Hence ⌈Φ(J17 )/2⌉ = 11, so
G(J17 , c) is a 122-vertex planar bipartite graph (∆ = 16, k = 18, µ = 10, 64 pendant leaves)
with diam R18 (G(J17 , c)) ≥ 122 + 11 = 133 = n + 11
10 µ; disjoint copies give infinitely many planar
bipartite graphs with diam R18 ≥ n + 11
µ.
For
list colourings, the pure double-subdivision
10
G(J17 ) has n = 10 + 48 = 58 vertices, is 2-connected planar bipartite with µ = 10, and satisfies
diam RL (G(J17 )) ≥ 58 + 11 = 69 = n + µ + 1.

2.3

Exact Four-Color Barrier, Brooks ∆ ≤ 6 Barrier, and Tightness of G4

Proof of Theorem 1.1(c). Four-Color barrier. Let H be any planar graph on t vertices. By
the Four-Color Theorem [11], H contains an independent set S ∗ of size α(H) = |S ∗ | ≥ t/4.

7


Evaluating (2) at S = S ∗ (where |E(H[S ∗ ])| = 0) yields


9
t
∗
= t,
Φ(H) ≤ 3(t − |S |) ≤ 3 t −
4
4
9
and therefore Φ(H)
2t ≤ 8 . Note that Φ(H) ≤ 2t for every planar graph on t ≤ 7 vertices: for
t ∈ {1, 2, 3, 5, 6}, α(H) ≥ ⌈t/4⌉ gives Φ(H) ≤ 3(t − ⌈t/4⌉) ≤ 2t; t = 4 is covered below (as
∆(H) ≤ 3); and for t = 7, if Φ(H) ≥ 15 then α(H) ≤ 2 and every 3-subset induces at least 2
edges, so every vertex has at most one non-neighbour (δ(H) ≥ 5), forcing |E(H)| ≥ ⌈35/2⌉ =
18 > 15 = 3 · 7 − 6, contradicting planarity. At small orders, the octahedron Oct (t = 6, Φ = 12),
snub disphenoid J84 (t = 8, Φ = 16), and triaugmented triangular prism J51 (t = 9, Φ = 18) all
attain Φ(H) = 2t (Figure 1(b)).
Brooks ∆ ≤ 6 barrier. Let H be any finite simple graph on t vertices with ∆(H) ≤ 3.
Because Φ is additive over connected components, assume without loss of generality that H is
connected. If H ∼
̸ K4 , then Brooks’s Theorem [3] gives χ(H) ≤ 3, so H has an independent
=
set S ∗ of size |S ∗ | ≥ t/3, whence Φ(H) ≤ 3(t − t/3) = 2t. If H ∼
= K4 , taking any 2-subset S
gives |E(K4 [S])| = 1 and 3(4 − 2) + 2(1) = 8 = 2t. Thus Φ(H) ≤ 2t for every graph H with
∆(H) ≤ 3. In particular, if ∆(G(H, c)) = 2(q − 1) ≤ 6, then q ≤ 4 and every vertex of H satisfies
degH (v) ≤ q − 1 ≤ 3 (so ∆(H) ≤ 3); consequently, the lower bound (3) never exceeds n + µ
whenever ∆(G(H, c)) ≤ 6 (or for any subcubic base graph H).
Exact tightness of G4 . For H = K4 , the graph G4 = G(K4 , id) has n = 16, ∆ = 6, k = 8,
µ = 4, and colourings α(xi ) = i, β(xi ) = 4 + i, α(yi,j ) = 4 + i, β(yi,j ) = j (0 ≤ i ̸= j ≤ 3).
By (3) with Φ(K4 ) = 8, distR8 (G4 ) (α, β) ≥ 16 + 4 = 20. Conversely, the following 20-step
single-vertex recolouring sequence (verified both in Python and with zero axioms in Lean 4.36.0,
Theorem g4 20step sequence valid) transforms α into β through proper 8-colourings:

y2,3 → 0, x3 → 6, x2 → 3, y0,2 → 2, y1,2 → 2, y0,3 → 3, y1,3 → 3,
y0,1 → 2, x0 → 4, y1,0 → 0, x1 → 5, y2,0 → 0, y2,1 → 1, y3,0 → 0,
y3,1 → 1, y3,2 → 2, x3 → 7, x2 → 6, y0,1 → 1, y2,3 → 3.
Here X1 = {x0 , x1 }, X2 = {x2 , x3 }, and only y0,1 , y2,3 repeat, giving exact distance 20 =
n + µ.

3

All-Parity Regular Counterexamples and k∆ ≥ ∆ + 3 for All
∆≥8

Cames van Batenburg [5, Theorem 9] built ∆-regular counterexamples to diam R∆+2 (H) ≤ n + µ
for every even ∆ ≥ 8 by attaching K∆,∆ − M(∆−2)/2 to each degree-2 vertex of Gt (∆ = 2t − 2).
For odd ∆ = 2t − 1 ≥ 9, a parity obstruction prevents any even-order gadget from supplying an
odd number ∆ − 2 of degree-(∆ − 1) vertices: by the handshaking lemma, a graph whose vertices
have degree ∆ (odd) except for ∆ − 2 (odd) vertices of degree ∆ − 1 (even) must have odd
total order. Attaching an arbitrary odd-order gadget B to an unmatched vertex yi,j generically
creates an augmenting matching edge, inflating µ by +1 and destroying the excess.
We overcome this obstruction via an Edmonds–Gallai / Tutte–Berge gadget B2 (∆) of odd
order whose ∆ − 2 attachment vertices form a separator V2 that is saturated by every maximum
matching of B2 (∆), so attaching yi,j solely to V2 leaves the matching number strictly unchanged
(Figure 2(a)).

3.1

The Odd-Degree Core Godd
and Gadgets B1 (∆), B2 (∆)
t

Fix an integer t ≥ 5, set ∆ = 2t − 1 ≥ 9 (odd), k = ∆ + 2 = 2t + 1, and m = t(t − 1). Use
palette {a1 , . . . , at , b1 , . . . , bt , c∗ }.
8


(b) Exact 12 Barrier for Fixed-Matching Swaps (GΔ)

(a) Odd-Δ Regularization (Δ = 2t − 1 ≥ 9): Tutte–Berge Gadget B2(Δ)

Asymptotic limit η = 12

1.0

X = {x1, … , xt}
deg = Δ

Y = {yij} (deg = 2)

Swappable matching fraction |M * |/μ

Tutte–Berge Gadget B2(Δ) (for each yij ∈ Y)

Core Gtodd

C0 ≅ KΔ + 2 − (CΔ − 2 ∪ 2K2)

Δ−2
edges

Separator V2
C1 ≅ KΔ + 2 − (CΔ − 2 ∪ 2K2)
|V2| = Δ − 2
(degB2 = Δ − 1)

⋮ (Δ − 1 odd components)
CΔ − 2 ≅ KΔ + 2 − (CΔ − 2 ∪ 2K2)

W = {wi} (deg = 1)

Tutte–Berge on B2 ∪ {yij}: deleting V2 leaves Δ odd comps
⇒ μ(B2 ∪ {yij}) = μ(B2) = (Δ2 + 2Δ − 5)/2

Δ−1
edges

Leaf Gadget B1(Δ) = KΔ, Δ − M(Δ − 1)/2 (for each wi ∈ W)
Δ − 1 (even) deficient vertices → wi; n = 2Δ, μ = Δ, 3Δ moves

Δ+2
Barrier GΔ (odd Δ): 2Δ
−1
Δ+2
Barrier GΔ (even Δ): 2Δ
−2

Thm. 14 lower bound ⌊(Δ +Δ2)/2⌋

0.9

0.8

0.7

0.6

0.5
3

5

7

9

11

13

15

17

19

21

Maximum degree Δ

odd (∆ = 2t − 1 ≥ 9): core
Figure 2: (a) Architecture of the odd-∆ regular counterexample H∆
Godd
coupled to bipartite leaf gadgets B1 (∆) and Tutte–Berge factor-critical gadgets B2 (∆). (b)
t
Sharp 12 asymptotic barrier (∆ + 2)/p(∆) for fixed-matching colour swaps on G∆ (Theorem 1.4)
compared against the lower bound of [5, Theorem 14].

1. Core Godd
̸ j ≤ t}, and
t . Start from Gt on X = {x1 , . . . , xt } and Y = {yi,j : 1 ≤ i =
attach to each xi a private degree-1 leaf wi ∈ W with α(wi ) = c∗ and β(wi ) = ai . Then
2
odd
n(Godd
t ) = t + t, deg(xi ) = 2t − 1 = ∆, deg(yi,j ) = 2, deg(wi ) = 1, and µ(Gt ) = t (vertex
t
cover X, matching {xi wi }i=1 ). Both α and β are proper (2t + 1)-colourings differing at
every vertex.
2. Leaf gadget B1 (∆) (for each wi ∈ W ). Let B1 (∆) be obtained from K∆,∆ (with parts
L1 , R1 of size ∆) by deleting a matching of size (∆ − 1)/2. Then B1 (∆) has n(B1 ) = 2∆,
exactly ∆ − 1 vertices of degree ∆ − 1 (namely (∆ − 1)/2 in L1 and (∆ − 1)/2 in R1 ), all
remaining vertices of degree ∆, and a perfect matching of size µ(B1 ) = ∆ (obtained by
shifting indices by 1 mod ∆, avoiding all deleted edges). Connect all ∆ − 1 deficient vertices
(i)
of a disjoint copy B1 to wi , raising deg(wi ) to 1 + (∆ − 1) = ∆. Choose two distinct colours
c0 , d0 ∈ {a1 , . . . , at , b1 , . . . , bt , c∗ } \ {c∗ , ai }, set α|L1 ≡ c0 , α|R1 ≡ d0 , and swap β|L1 ≡ d0 ,
β|R1 ≡ c0 .
3. Tutte–Berge gadget B2 (∆) (for each yi,j ∈ Y ). Let L = ∆ − 2 ≥ 7 (odd) and
NC = ∆ + 2 ≥ 11 (odd). Define the base component

C := KNC − CL ∪ 2K2 ,
where CL is the cycle (0, 1, . . . , L − 1, 0) on {0, . . . , L − 1} and 2K2 = {{v1 , v2 }, {w1 , w2 }}
on the remaining four vertices {v1 , v2 , w1 , w2 } = {L, L + 1, L + 2, L + 3}. Inside C, vertices
0, . . . , L − 1 have degree (NC − 1) − 2 = ∆ − 1 and vertices v1 , v2 , w1 , w2 have degree
(NC − 1) − 1 = ∆.
Now form B2 (∆) from an independent set V2 = {z0 , . . . , zL−1 } of size L = ∆ − 2 together
with L + 1 = ∆ − 1 disjoint copies C0 , . . . , CL of C, joining each za ∈ V2 to vertex a of Cr
for every r ∈ {0, . . . , L}. Then:
 Every vertex in every Cr has exact degree ∆ inside B2 (∆), and every za ∈ V2 has
degree L + 1 = ∆ − 1 inside B2 (∆).
(i,j)
 Joining all L = ∆ − 2 vertices of V2 in a disjoint copy B2 to yi,j makes every vertex
(i,j)
of B2 ∪ {yi,j } have exact degree ∆.
 The vertex count of B2 (∆) is

n(B2 (∆)) = (∆ − 2) + (∆ − 1)(∆ + 2) = ∆2 + 2∆ − 4 = 4t2 − 5
9

(odd).


(i)

odd be the resulting ∆-regular graph obtained by attaching B
Let H∆
1 to every wi ∈ W and
(i,j)
B2 to every yi,j ∈ Y .

Lemma 3.1 (Tutte–Berge Saturation and Colour-Swapping Matching of B2 (∆)). For every
odd ∆ = 2t − 1 ≥ 9, let B2 = B2 (∆) and let B2+ = B2 ∪ {y} be obtained by joining a vertex y to
all ∆ − 2 vertices of V2 . Then:
∆2 +2∆−5
(i) µ(B2 ) = µ(B2+ ) = (∆ − 2) + (∆ − 1) ∆+1
= n(B22 )−1 .
2 =
2
(ii) For any two distinct colours α(y), β(y) in a (∆ + 2)-colour palette, there exist proper (∆ + 2)colourings α, β of B2+ extending α(y), β(y) such that α(v) ̸= β(v) for all v ∈ V (B2 ) and
B2 contains a matching M (B2 ) of size µ(B2 ) on every edge of which α and β interchange
colours.
Proof. (i) Upper bound via Tutte–Berge [12, 1]: In B2+ (which has n(B2 ) + 1 vertices), deleting
the separator V2 of size ∆ − 2 leaves ∆ odd connected components, namely C0 , . . . , C∆−2 (each
of odd order NC = ∆ + 2, and connected because δ(C) = ∆ − 1 > NC /2 for ∆ ≥ 9) together
with the isolated vertex {y}. By the Tutte–Berge matching formula,

(n(B2 ) + 1) − ∆ − (∆ − 2)
n(B2 ) − 1
∆2 + 2∆ − 5
+
µ(B2 ) ≤ µ(B2 ) ≤
=
=
.
2
2
2
Lower bound and (ii) simultaneously: Relabel the (∆ + 2)-colour palette as {0, 1, 2, . . . , ∆ + 1} so
that α(y) = 0 and β(y) = 1. Assign α(za ) = 2 and β(za ) = 3 for all a ∈ {0, . . . , L − 1} (disjoint
from {0, 1}, so proper on all edges from y to V2 ).
For each component Cr (0 ≤ r ≤ L), set a∗ (r) = r if r < L and a∗ (L) = 0. Colour Cr as
follows:
 Set α(a∗ (r)) = 3 and β(a∗ (r)) = 2. When r < L, vertex a∗ (r) = r ∈ Cr is adjacent to
zr ∈ V2 , so {zr , (Cr , r)} is a valid colour-swapping edge (and proper against zr , whose colours
are (2, 3)). When r = L, vertex (CL , 0) is adjacent to z0 (colours (2, 3)), which is proper in
both α and β.
 On the four vertices {v1 , v2 , w1 , w2 } of Cr (none adjacent to V2 ), set α(v1 ) = α(v2 ) = 0,
α(w1 ) = α(w2 ) = 1, and β(v1 ) = β(v2 ) = 1, β(w1 ) = β(w2 ) = 0. Because v1 v2 ∈
/ E(C) and
w1 w2 ∈
/ E(C) whereas v1 w1 , v2 w2 ∈ E(C), both colourings are proper on {v1 , v2 , w1 , w2 },
and {v1 , w1 }, {v2 , w2 } are two vertex-disjoint colour-swapping edges.
 The remaining L−1 = ∆−3 (even, ≥ 6) vertices of {0, . . . , L−1}\{a∗ (r)} form the cyclic list
u0 , u1 , . . . , u2h−1 where us = (a∗ (r)+1+s) mod L and h = (L−1)/2 ≥ 3. For each 0 ≤ s < h,
vertices us and us+h are at cyclic distance h ≥ 3 > 1 along CL , so us us+h ∈ E(C). Assign
the distinct unused colour pair (4 + 2s, 5 + 2s) ⊆ {4, . . . , ∆} (note 5 + 2(h − 1) = ∆ ≤ ∆ + 1)
to (us , us+h ) in α and swap to (5 + 2s, 4 + 2s) in β. None of these vertices receives colour 2
in α or colour 3 in β, so all edges to V2 are proper. Moreover, within Cr , colour pairs {0, 1},
{2, 3}, and {4 + 2s, 5 + 2s} are mutually disjoint, so α and β are proper on all of Cr .
The colour-swapping edges {zr , (Cr , r)} (0 ≤ r < L), together with {v1 , w1 }, {v2 , w2 }, and
{us , us+h } (0 ≤ s < h) in each of the L + 1 = ∆ − 1 components Cr , form a matching M (B2 )
inside B2 of size
|M (B2 )| = (∆ − 2) + (∆ − 1) 2 + ∆−3
2


= (∆ − 2) + (∆ − 1)

∆+1
∆2 + 2∆ − 5
=
,
2
2

matching the Tutte–Berge upper bound and completing the proof.
odd has exact degree ∆ by construction, and its vertex
Proof of Theorem 1.2. Every vertex of H∆
odd
2
2
count is n(H∆ ) = (t + t) + 2∆t + (∆ + 2∆ − 4)m.
Exact matching number. Combining {xi wi }ti=1 in Godd
t , a perfect matching of size ∆ in each
(i)
(i,j)
(i,j)
B1 , and M (B2 ) from Lemma 3.1 in each B2 yields a matching of size t + ∆t + µ(B2 )m.
odd . Since X covers all edges of Godd , M contains at
Conversely, let M be any matching of H∆
t

10


(i)

most t edges inside Godd
t . For each B1 (of order 2∆, attached only to wi ), M contains at most
(i)
1 edge between wi and B1 (leaving 2∆ − 1 vertices and at most ∆ − 1 internal edges) or 0 such
(i)
(i,j)
edges (at most ∆ internal edges), hence at most ∆ edges meeting B1 . For each B2 (attached
(i,j)
(i,j)
only to yi,j ), the edges of M meeting B2 form a matching of B2 ∪ {yi,j }, which has size at
odd ) = t + ∆t + µ(B )m.
most µ(B2 ) by Lemma 3.1(i). Summing gives µ(H∆
2
Reconfiguration lower bound. Fix any shortest reconfiguration sequence from α to β inside
odd ).
R∆+2 (H∆
odd differs in α and β. If x ∈ X follows a → γ → b ,
 Restriction to Godd
i
2
i
i
t : Every vertex of Gt
then either γ ∈ {aj , bj } (j ̸= i), forcing yi,j or yj,i to repeat as in Theorem 1.1(a), or γ = c∗ ,
in which case its private leaf wi (α = c∗ , β = ai ) must leave c∗ while xi still holds ai and
therefore repeats (unshared with any other xj ). Together with Claim 2 on every pair in X1 ,
the excess r0 on Godd
satisfies
t
2r0 ≥ 3|X2 | + 4|X3 | + |X1 |(|X1 | − 1) = 3t − 4 + (|X1 | − 2)2 + |X3 | ≥ 3t − 4,
so r0 ≥ ⌈3t/2⌉ − 2 = t + ⌈t/2⌉ − 2 = t + ⌊(∆ − 5)/4⌋. Hence the moves on V (Godd
t ) number
at least (t2 + t) + t + ⌊(∆ − 5)/4⌋.
(i)
(i,j)
 Restriction to gadgets: In each B1 and each B2 , every vertex differs in α and β, and
every edge of a matching of size µ(B1 ) (respectively µ(B2 )) interchanges colours between α
and β, forcing at least one endpoint of each matching edge to be recoloured at least twice.
(i)
(i,j)
Hence each B1 requires at least n(B1 ) + µ(B1 ) = 3∆ moves, and each B2
requires at
least n(B2 ) + µ(B2 ) moves.
(i)
(i,j)
Because V (Godd
) are pairwise disjoint, summing yields (4). Since ∆ ≥ 9,
t ), V (B1 ), and V (B2
odd gives infinitely many ∆-regular
we have ⌊(∆ − 5)/4⌋ ≥ 1. Taking s ≥ 1 disjoint copies of H∆

odd ) µ(H), which immediately
graphs satisfying diam R∆+2 (H) ≥ n(H) + 1 + ⌊(∆ − 5)/4⌋/µ(H∆
implies k∆ ≥ ∆ + 3 for every odd ∆ ≥ 9, and hence for all integers ∆ ≥ 8.

4

Chromatic Sub-2n Reconfiguration Bounds

Cames van Batenburg [5, Lemma 12] proved diam Rk (G) ≤ ⌊3n/2⌋ for bipartite graphs by
averaging two colour-class strategies on a single colour c. To iterate this averaging inductively
on an r-colourable graph without losing the degree-plus-two list condition on vertices with
no neighbours in the eliminated colour class, we prove a slightly stronger common-palette list
theorem.
Theorem 4.1 (Common-Palette Chromatic List Bound). Let r ≥ 2 be an integer, let G be a
graph on n vertices with a proper r-colouring V (G) = A1 ⊔ · · · ⊔ Ar , let L :TV (G) → 2N be a
list-assignment with |L(v)| ≥ degG (v) + 2 for every v ∈ V (G), and let P ⊆ v∈V (G) L(v) be a
common palette of size p = |P | ≥ r − 1. Then for any two proper L-colourings α, β of G,
r−3

distRL (G) (α, β) ≤ Cr (p) n,

Cr (p) = 2 −

1 2Xr−2−j
+
.
r r
p−j

(8)

j=0

Proof. We proceed by induction on r ≥ 2. Throughout the proof, for any subset U ⊆ V (G) and
any colour c, write mU (c) := |α−1 (c) ∩ U | + |β −1 (c) ∩ U |.
Base case r = 2. Here G is bipartite with parts A1 ⊔ A2 , p = |P | ≥ 1, and C2 (p) = 32
(the sum is empty). Pick any single colour c ∈ P . Starting from γ ∈ {α, β}, recolour every
vertex v ∈ γ −1 (c) ∩ A2 to an available colour in L(v) \ (γ(NG (v)) ∪ {c}) (possible because
|L(v)| ≥ degG (v) + 2, and mutually non-interfering since A2 is independent); then recolour every
vertex of A1 \γ −1 (c) to c (valid because c ∈ P ⊆ L(v) and A1 is independent). Now both modified
colourings agree on A1 (monochromatic in c) and can be joined by recolouring each vertex of A2
11


at most once. The resulting α–β path has length at most ℓ1 = 2|A1 | + |A2 | + mA2 (c) − mA1 (c).
Interchanging A1 and A2 yields a second path of length at most ℓ2 = |A1 |+2|A2 |+mA1 (c)−mA2 (c).
Since ℓ1 + ℓ2 = 3n, we get distRL (G)P
(α, β) ≤ min(ℓ1 , ℓ2 ) ≤ 32 n = C2 (p)n.
Inductive step (r ≥ 3). Because c∈P mV (c) ≤ 2n (equality if all used colours lie in P , and
≤ 2n in general), there exists a colour c∗ ∈ P with
mV (c∗ ) ≤

2n
.
p

(9)

For each i ∈ {1, . . . , r}, we construct an α–β reconfiguration sequence of length ℓi as follows:
1. Starting from γ ∈ {α, β}, recolour every vertex v ∈ γ −1 (c∗ ) ∩ (V \ Ai ) away from c∗ using an
available colour in L(v) \ (γ(NG (v)) ∪ {c∗ }). Because γ −1 (c∗ ) is an independent set, these
moves do not interfere with one another; across γ ∈ {α, β} this uses mV \Ai (c∗ ) moves and
produces colourings α̃, β̃ in which no vertex of V \ Ai has colour c∗ .
2. In both α̃ and β̃, recolour every vertex of Ai not already coloured c∗ to c∗ (valid because
c∗ ∈ P ⊆ L(v) and Ai is independent). Across both endpoints this uses 2|Ai | − mAi (c∗ )
moves, after which Ai is monochromatic in c∗ .
3. Fix and delete Ai , setting Gi = G − Ai , P ′ = P \ {c∗ } (size p − 1 ≥ r − 2), and
(
L(v) \ {c∗ } if NG (v) ∩ Ai ̸= ∅,
L′ (v) :=
L(v)
if NG (v) ∩ Ai = ∅.
Crucially, for every v ∈ V (Gi ), if v has a neighbour in Ai then degGi (v) ≤ degG (v) − 1 so
|L′ (v)| ≥ |L(v)| − 1 ≥ degGi (v) + 2, whereas if NG (v) ∩ Ai = ∅ then |L′ (v)| = |L(v)| ≥
T
degGi (v) + 2. Moreover, P ′ ⊆ v∈V (Gi ) L′ (v), and α̃|Gi , β̃|Gi are proper L′ -colourings of the
(r − 1)-colourable graph Gi (as neither uses c∗ on V \ Ai ). By the induction hypothesis,
α̃|Gi can be reconfigured to β̃|Gi in at most Cr−1 (p − 1)(n − |Ai |) steps.
Summing the three stages gives
ℓi ≤ 2|Ai | + mV \Ai (c∗ ) − mAi (c∗ ) + Cr−1 (p − 1)(n − |Ai |).
Pr
Pr
Now
all i = 1, . . . , r. Using
i=1 |Ai | = n,
i=1 (n − |Ai |) = (r − 1)n, and
Pr sum ℓi over
∗ ) − m (c∗ )) = (r − 2)m (c∗ ), together with (9), we obtain
(m
(c
A
V
V \Ai
i
i=1
r · min ℓi ≤
1≤i≤r

r
X
i=1


ℓi ≤

2(r − 2)
2 + (r − 1)Cr−1 (p − 1) +
p


n.

Finally, verify the closed form by multiplying Cr (p) by r:
2 + (r − 1)Cr−1 (p − 1) +

r−4
X
2(r − 2)
r − 3 − j ′ 2(r − 2)
= 2 + (2r − 3) + 2
+
p
p − 1 − j′
p
′
j =0

= (2r − 1) + 2

r−3
X
j=0

r−2−j
= r Cr (p),
p−j

substituting j = j ′ + 1. Dividing by r completes the induction.
Proof of Theorem 1.3. Apply Theorem 4.1 with L(v) = P = {1, . . . , k} (p = k ≥ max(∆ + 2, r −
2
11
1)). For r = 3, C3 (k) = 53 + 3k
< 2 ⇐⇒ k > 2, i.e., k ≥ 3 (giving C3 (3) = 17
9 and C3 (4) = 6 ).
7
1
1
2
For r = 4, C4 (k) = 4 + k + 2(k−1) < 2 ⇐⇒ 4(k − 1) + 2k < k(k − 1) ⇐⇒ k − 7k + 4 > 0, which
holds for all k ≥ 7 (with C4 (7) = 83
42 < 2; Figure 3). Outerplanar graphs (being 2-degenerate)
and triangle-free planar graphs (by Grötzsch’s Theorem [8]) are 3-colourable, and all planar
graphs are 4-colourable by [11].

12


Upper-bound coefficient Cr(k) in diam k(G) ≤ Cr(k) n

Iterated Chromatic Sub-2n Reconfiguration Bounds Cr(k) vs. Palette Size k

2.0

1.9

1.8

1.7
Prior universal bound 2n − 1 (Cambie–Cames van Batenburg–Cranston)
r = 2 (Bipartite): C2(k) = 32

1.6

2 ( < 2 for k ≥ 3)
r = 3 (Outerplanar / △ -free planar): C3(k) = 53 + 3k

r = 4 (All planar graphs): C4(k) = 74 + 1k + 2(k1− 1) ( < 2 for k ≥ 7)
r = 5: C5(k) < 2 for k ≥ 13

1.5

r = 6: C6(k) < 2 for k ≥ 22

5

10

15

20

25

30

Number of colors k ≥ Δ(G) + 2

Figure 3: Chromatic upper-bound coefficients Cr (k) from Theorem 1.3 vs. palette size k, strictly
improving upon the prior universal 2n − 1 bound [4] for k ≥ k0 (r) (k0 (3) = 3, k0 (4) = 7,
k0 (5) = 13, k0 (6) = 22; highlighted by circled crossover points).

5

The Exact 12 Barrier for Fixed-Matching Colour Swaps

To prove the universal lower bound diam R∆+2 (G) ≥ n + ⌊(∆+2)/2⌋
µ (asymptotically n + 12 µ),
∆
Cames van Batenburg [5, Theorem 14] fixed a maximum matching M with endpoint involution
b ) on V (M ) with edge set E(G[V (M )]) ∪ {π(x)π(y) :
π, formed the doubled matching graph G(M
b (M ∗ )] so
xy ∈ E(G[V (M )])}, and found a proper (∆ + 2)-colouring of an induced subgraph G[V
that setting β = α ◦ π on V (M ∗ ) interchanges colours across all edges of M ∗ ⊆ M . Section 8
of [5] asks whether the asymptotic coefficient η in diam R∆+2 (G) ≥ n + ηµ can be increased
beyond 12 .
Theorem 1.4 shows that for every ∆ ≥ 3, the fixed-matching swap method hits an exact
1
wall,
even if one drops the auxiliary colour involution σ used in [5, Theorem 14] and allows
2
b )[V (M ∗ )].
arbitrary proper (∆ + 2)-colourings of G(M
Proof of Theorem 1.4. Let ∆ ≥ 3 and define p = p(∆) and two (∆ − 1)-regular circulant graphs
H1 , H2 on Zp as follows:
 Case 1: ∆ odd. Set p = 2∆ − 1. Let H1 be the circulant graph on Zp with jump set
{1, 2, . . . , (∆ − 1)/2}, and let H2 = H1 be its complement (jump set {(∆ + 1)/2, . . . , ∆ − 1}).
Both H1 and H2 are (∆ − 1)-regular, and E(H1 ) ∪ E(H2 ) = E(Kp ).
 Case 2: ∆ even. Set p = 2∆ − 2 (even). Let H1 be the circulant graph on Zp with jump
set {1, . . . , ∆/2 − 1} ∪ {∆ − 1} (the antipodal jump ∆ − 1 = p/2 contributes degree 1,
and each smaller jump contributes degree 2, so H1 is (∆ − 1)-regular). Let H2 be the
complement H1 plus the antipodal matching {{i, i + p/2} : 0 ≤ i < p/2}; each vertex has
degree (p − 1) − (∆ − 1) + 1 = ∆ − 1, and E(H1 ) ∪ E(H2 ) = E(Kp ).
Now form G∆ on V0 ⊔ V1 = ({0} × Zp ) ⊔ ({1} × Zp ) by placing H1 on V0 , placing H2 on V1 , and
adding the perfect matching M = {{(0, i), (1, i)} : i ∈ Zp }. Then G∆ is ∆-regular on n = 2p
vertices with µ(G∆ ) = p (at ∆ = 3, p = 5, H1 = C5 and H2 = C5 , so G3 is the Petersen graph).
Under the matching involution π(0, i) = (1, i), every pair {(0, i), (0, j)} (i ̸= j) satisfies
either (0, i)(0, j) ∈ E(H1 ) or π(0, i)π(0, j) = (1, i)(1, j) ∈ E(H2 ), so the induced subgraph of
d
G
∆ (M ) on V0 is the complete graph Kp (and similarly on V1 ). Now let α, β be any pair of
proper (∆ + 2)-colourings of G∆ that interchange colours along a submatching M ∗ ⊆ M , i.e.,
β(0, i) = α(1, i) and β(1, i) = α(0, i) for all (0, i)(1, i) ∈ M ∗ . Let I ∗ = {i ∈ Zp : (0, i)(1, i) ∈ M ∗ }.
13


For any distinct i, j ∈ I ∗ :
 if ij ∈ E(H1 ), then α(0, i) ̸= α(0, j) because α is proper on G∆ ;
 if ij ∈ E(H2 ), then α(0, i) = β(1, i) ̸= β(1, j) = α(0, j) because β is proper on G∆ .
Since E(H1 ) ∪ E(H2 ) = E(Kp ), the colours {α(0, i) : i ∈ I ∗ } are pairwise distinct. Because α
uses at most ∆ + 2 colours, |M ∗ | = |I ∗ | ≤ ∆ + 2, proving (6) (Figure 2(b)).
Remark 5.1. Theorem 1.4 does not imply diam R∆+2 (G∆ ) < n + µ: at ∆ = 3, G3 is the Petersen
graph, for which diam R5 (G3 ) = 15 = n + µ holds by [7]. Rather, Theorem 1.4 pinpoints why
proving η > 12 in general must move beyond colour swaps on an arbitrary fixed maximum
matching M —for instance, by choosing an optimized matching M or by building directed
blocking cycles of length ≥ 3 in the blocking digraph D(α, β).

6

Exact Zero-Float Verification and Lean 4.36.0 Formalization

To eliminate numerical or combinatorial oversight across all finite certificates and algebraic
inequalities, we implemented two independent verification layers:
1. AST-Pure Zero-Float Exact-Q Verifier (verify zero float.py + test verify.py).
An AST self-audit confirms (0, 0, 0) occurrences of floating-point literals, float() calls, and
true-division operators. The suite verifies: (a) connected spherical triangulation topology
(graph connectivity, Euler characteristic V − E + F = 2, every edge in two faces, single-cycle
vertex links) for Icos, J17 , Oct, J84 , and J51 ; (b) exact distance-2 colourings, bipartiteness,
degree sequences, blocking completeness, and matching saturation of G(Icos) (n = 72, ∆ =
10, µ = 12, Φ = 26) and G(J17 , c) (n = 122, ∆ = 16, µ = 10, Φ = 21), together with
2-connectivity of G(Icos) (n = 72) and of the pure double-subdivision G(J17 ) (n = 58);
(c) the explicit 20-step proper 8-colouring sequence on G4 ; (d) complete construction, ∆odd for ∆ ∈ {9, 11, 13} (n =
regularity, properness, and colour-swapping matchings of H∆
2020, 4344, 8260); (e) exact Fraction agreement of the chromatic recurrence and closed
form (5) for 2 ≤ r ≤ 8; and (f) exact construction and Kp(∆) -containment of G∆ for 3 ≤
∆ ≤ 10. Sixteen pytest -q -W error tests—including seven adversarial red controls—pass
cleanly.
2. Pure-Init Lean 4.36.0 Formalization (RecoloringBarriers.lean). Twenty-two
theorems compile cleanly under lean -DwarningAsError=true with zero sorry, zero
Classical.choice, zero Lean.ofReduceBool (no native decide), and axioms strictly
within [], [propext], or [propext, Quot.sound]. In particular, phi icos ge 26 and
phi j17 ge 21 exhaustively certify Φ(Icos) ≥ 26 over all 4096 subsets and Φ(J17 ) ≥ 21 over
all 1024 subsets via pure kernel decide, g4 20step sequence valid certifies the 20-step G4
sequence with zero axioms, and tutte berge B2 identities, tutte berge B2 saturation,
chromatic averaging step, and complementary factor barrier odd/even formalize the
exact counting, Tutte–Berge arithmetic, averaging, and barrier inequalities underlying
Theorems 1.1–1.4.

7

Open Problems

Our results sharpen the remaining frontiers of (∆ + 2)-colouring reconfiguration:
1. Outerplanar graphs. Theorem 1.1 refutes diam R∆+2 (G) = n + µ for planar bipartite
2
graphs, while every outerplanar graph has diam Rk (G) ≤ ( 53 + 3k
)n by Theorem 1.3. Does
diam RL (G) ≤ n(G) + µ(G) hold for every outerplanar graph G?
2. Minimum maximum degree for planar and general counterexamples. Our 2-connected planar
bipartite counterexample G(Icos) has ∆ = 10, whereas the lower bound (3) never exceeds
n + µ for ∆(G(H, c)) ≤ 6 (Theorem 1.1(c)). What is the smallest ∆ ∈ {4, 5, 6, 7, 8, 9, 10}
14


admitting a planar counterexample, and the smallest ∆ ∈ {4, 5, 6, 7, 8} admitting a general
counterexample?
3. Optimal planar excess. Every distance-2 subdivision G(H, c) of a planar graph satisfies
Φ(H)/(2|V (H)|) ≤ 98 , and J17 achieves 11
10 . Does there exist a planar graph H attaining
9
Φ(H) = 4 |V (H)|, or a non-subdivision planar family exceeding n + 89 µ?

References
[1] Claude Berge. Sur le couplage maximum d’un graphe. Comptes Rendus Hebdomadaires des
Séances de l’Académie des Sciences, 247:258–259, 1958.
[2] Marthe Bonamy and Nicolas Bousquet. Recoloring graphs via tree decompositions. European
Journal of Combinatorics, 69:200–213, 2018.
[3] R. L. Brooks. On colouring the nodes of a network. Mathematical Proceedings of the
Cambridge Philosophical Society, 37(2):194–197, 1941.
[4] Stijn Cambie, Wouter Cames van Batenburg, and Daniel W. Cranston. Optimally reconfiguring list and correspondence colourings. European Journal of Combinatorics, 115:103798,
2024. Preprint arXiv:2204.07928.
[5] Wouter Cames van Batenburg. Large diameter for (∆ + 2)-colouring reconfiguration. arXiv
preprint arXiv:2611.17022v1, November 2026.
[6] Luis Cereceda. Mixing Graph Colourings. PhD thesis, London School of Economics and
Political Science, 2007.
[7] Lucas De Meyer. Optimal list recoloring of subcubic graphs and complete multipartite
graphs. Discrete Mathematics, 2026.
[8] Herbert Grötzsch. Ein Dreifarbensatz für dreikreisfreie Netze auf der Kugel. Wissenschaftliche Zeitschrift der Martin-Luther-Universität Halle-Wittenberg, MathematischNaturwissenschaftliche Reihe, 8:109–120, 1959.
[9] Mark Jerrum. A very simple algorithm for estimating the number of k-colorings of a
low-degree graph. Random Structures & Algorithms, 7(2):157–165, 1995.
[10] Norman W. Johnson. Convex polyhedra with regular faces. Canadian Journal of Mathematics, 18:169–200, 1966.
[11] Neil Robertson, Daniel P. Sanders, Paul Seymour, and Robin Thomas. The four-colour
theorem. Journal of Combinatorial Theory, Series B, 70(1):2–44, 1997.
[12] W. T. Tutte. The factorization of linear graphs. Journal of the London Mathematical
Society, 22(2):107–111, 1947.
[13] Jan van den Heuvel. The complexity of change. In Surveys in Combinatorics 2013,
volume 409 of London Mathematical Society Lecture Note Series, pages 127–160. Cambridge
University Press, 2013.

15
