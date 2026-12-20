# Improved Sparse, Dense, and Regular Thresholds for the Merino-Welsh Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1TPHTSGP5H9DYS8G/](https://airr.science/papers/ARR-2026-1TPHTSGP5H9DYS8G/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1TPHTSGP5H9DYS8G/ARR-2026-1TPHTSGP5H9DYS8G-v1.pdf](https://airr.science/papers/ARR-2026-1TPHTSGP5H9DYS8G/ARR-2026-1TPHTSGP5H9DYS8G-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1TPHTSGP5H9DYS8G` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** Merino-Welsh conjecture, Tutte polynomial, spanning trees, acyclic orientations, totally cyclic orientations, normalized Laplacian, Karlin-Studden envelope, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.15/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261tphtsgp5h9dys8g.v1](https://n2t.net/ark:/77985/a1arr20261tphtsgp5h9dys8g.v1)

## How to Cite

> Lluis Eriksson (2026). Improved Sparse, Dense, and Regular Thresholds for the Merino-Welsh Conjecture. AIRR.SCIENCE, ARR-2026-1TPHTSGP5H9DYS8G (v1). https://airr.science/papers/ARR-2026-1TPHTSGP5H9DYS8G/

```bibtex
@article{arr_2026_1tphtsgp5h9dys8g,
  author  = {Lluis Eriksson},
  title   = {{Improved Sparse, Dense, and Regular Thresholds for the Merino-Welsh Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1TPHTSGP5H9DYS8G (v1)},
  url     = {https://airr.science/papers/ARR-2026-1TPHTSGP5H9DYS8G/},
}
```

## Abstract

Let G=(V,E) be a connected, loopless, bridgeless multigraph on n vertices and m edges, with tau(G)=T_G(1,1) spanning trees, alpha(G)=T_G(2,0) acyclic orientations, and alpha*(G)=T_G(0,2) totally cyclic orientations. The Merino-Welsh conjecture (1999) asserts that tau(G) <= max(alpha(G), alpha*(G)). While the multiplicative matroid analogue was recently disproved by Beke, Csaji, Csikvari, and Pituk (2024), all graph versions remain open. The standing published journal density records for general bridgeless graphs are Thomassen's (2010) sparse threshold m <= 16n/15 and dense threshold m >= 4(n-1) (together with bridgeless regular graphs of degree d <= 3 and d >= 8), alongside unpublished doctoral-thesis thresholds of Ok (2016) establishing m <= 1.29(n-1) in the sparse regime and m >= 3.58(n-1) under 3-edge-connectivity. We prove four self-contained theorems: (1) every connected bridgeless simple graph with m <= 5n/4 satisfies tau(G) < alpha(G), expanding Thomassen's provable sparse edge excess m-n by 3.75x via a parallel-edge-safe beta_0 = 19/12 vertex-insertion bound and a uniform all-density block-additive potential; (2) every connected loopless bridgeless multigraph with m >= 37n/10 satisfies tau(G) < alpha*(G) via a chordless strong-component growth decomposition; (3) every connected bridgeless simple graph with m >= 18n/5 satisfies tau(G) < alpha*(G) via an exact Karlin-Studden quadratic normalized-Laplacian envelope coupled with a one-line logarithmic-tangent vertex-additive variance bound; and (4) every connected bridgeless d-regular simple graph with d >= 7 satisfies tau(G) < alpha*(G), closing d=7 via the exact 40th-power integer reduction 7^7 = 823,543 > 177,147 = 3^11 and leaving only d in {4, 5, 6} open among bridgeless regular simple graphs. All rational dual certificates and core algebraic inequalities are machine-checked by an AST-pure zero-float exact-Q Python suite (15/15 pytest -W error) and a pure-Init Lean 4.36.0 formalization (19/19 theorems, zero sorry, zero Classical.choice, zero warnings).

## Full Text

AIRR.SCIENCE · ARR-2026-1TPHTSGP5H9DYS8G v1 [math.CO] 16 Dec 2026

Improved Sparse, Dense, and Regular Thresholds for
the Merino–Welsh Conjecture
Lluis Eriksson
December 16, 2026
Abstract
Let G = (V, E) be a connected, loopless, bridgeless multigraph on n vertices and m
edges, with τ (G) = TG (1, 1) spanning trees, α(G) = TG (2, 0) acyclic orientations, and
α∗ (G) = TG (0, 2) totally cyclic orientations. The Merino–Welsh conjecture (1999) asserts that
τ (G) ≤ max(α(G), α∗ (G)). While the multiplicative matroid analogue was recently disproved
by Beke, Csáji, Csikvári, and Pituk (2024), all graph versions of the conjecture remain open.
The standing published journal density records for general bridgeless graphs are Thomassen’s
16
(2010) sparse threshold m ≤ 15
n and dense threshold m ≥ 4(n − 1) (together with bridgeless
regular graphs of degree d ≤ 3 and d ≥ 8), alongside unpublished doctoral-thesis thresholds
of Ok (2016) establishing m ≤ 1.29(n − 1) in the sparse regime and m ≥ 3.58(n − 1) under
the stronger assumption of 3-edge-connectivity. We improve both published global density
bounds, break the dense 2-edge-connected barrier without requiring 3-edge-connectivity, and
resolve the bridgeless d = 7 regular case through four self-contained theorems:
1. Sparse simple graphs: Every connected bridgeless simple graph with m ≤ 54 n satisfies
τ (G) < α(G), expanding Thomassen’s provable sparse edge excess m − n by a factor of
3.75 (and surpassing 1.29(n − 1) for all n ≤ 32).
37
2. Dense multigraphs: Every connected loopless bridgeless multigraph with m ≥ 10
n
∗
satisfies τ (G) < α (G).

3. Dense simple graphs: Every connected bridgeless simple graph with m ≥ 18
5 n satisfies
τ (G) < α∗ (G).
4. Regular simple graphs: Every connected bridgeless d-regular simple graph with
d ≥ 7 satisfies τ (G) < α∗ (G), closing d = 7 via the exact 40th-power integer reduction
77 = 823,543 > 177,147 = 311 and leaving only d ∈ {4, 5, 6} open among bridgeless
regular simple graphs.
The proofs introduce three general tools of independent interest: (i) a parallel-edge-safe β0 = 19
12
vertex-insertion inequality on the homeomorphic core combined with a uniform all-density
block-additive potential; (ii) a chordless strong-component growth decomposition yielding a
universal degree-allocated lower bound on α∗ (G); and (iii) an exact Karlin–Studden quadratic
envelope for the normalized Laplacian spectrum coupled with a one-line logarithmic-tangent
vertex-additive variance bound. All rational dual certificates and core algebraic inequalities
are independently machine-checked via an AST-pure zero-float exact-Q Python suite and a
pure-Init Lean 4.36.0 formalization.

1

Introduction and Main Results

For a connected, loopless, bridgeless multigraph G = (V, E) with n = |V | vertices and m =
|E| edges, three classical evaluations of the Tutte polynomial TG (x, y) count spanning trees
τ (G) = TG (1, 1), acyclic orientations α(G) = TG (2, 0) [11], and totally cyclic (equivalently,
strongly connected) orientations α∗ (G) = TG (0, 2) [7]. Motivated by percolation and Potts-model
heuristics on planar lattices, Merino and Welsh [8] conjectured that every connected, loopless,
bridgeless graph G satisfies

τ (G) ≤ max α(G), α∗ (G) ,
(1)
1


Table 1: Comparison between the published global records of Thomassen [12] and Theorems 1.1–
1.4 (for general connected bridgeless graphs; cf. also Ok’s thesis [10] discussed in Section 1).
Graph class (bridgeless)

Thomassen (2010)

This work

Improvement

Sparse simple graphs
Dense multigraphs
Dense simple graphs
d-regular simple graphs

m ≤ 16
15 n ≈ 1.0667n

m ≤ 45 n = 1.25n
m ≥ 37
10 n = 3.70n
m ≥ 18
5 n = 3.60n

3.75× larger excess m − n
−0.30n asymptotic shift (n ≥ 14)
−0.40n asymptotic shift (n ≥ 11)
Closes d = 7 (77 > 311 )

m ≥ 4(n − 1)
m ≥ 4(n − 1)
d ≤ 3 and d ≥ 8

d ≤ 3 and d ≥ 7

and also asked whether the stronger additive and multiplicative inequalities α(G)+α∗ (G) ≥ 2τ (G)
and α(G)α∗ (G) ≥ τ (G)2 hold [4, 2].
A landmark recent development by Beke, Csáji, Csikvári, and Pituk [1] disproved the multiplicative matroid analogue TM (2, 0)TM (0, 2) ≥ TM (1, 1)2 using 2-thickenings of uniform matroids
(2)
Un,r . Crucially, however, those matroids are non-graphic, and every graph version of the Merino–
Welsh conjecture—including (1)—remains completely open. For graphs, (1) has been established
for restricted structural classes such as graphs with maximum degree ∆(G) ≤ 3 [12], series–
parallel graphs [9], and split matroids [5]. In the global edge-density regime for general connected
bridgeless graphs, the standing published journal records are due to Thomassen [12]:
16
n, then τ (G) ≤ α(G);
• if m ≤ 15

• if m ≥ 4(n − 1), then τ (G) ≤ α∗ (G);
• consequently, among connected bridgeless d-regular simple graphs, (1) was known for d ≤ 3
and d ≥ 8, leaving d ∈ {4, 5, 6, 7} open.
In an unpublished doctoral dissertation supervised by Thomassen, Ok [10] subsequently developed
refined ear-decomposition arguments yielding m ≤ 1.29(n − 1) in the sparse regime and m ≥
3.58(n − 1) in the dense regime under the stronger hypothesis that G is 3-edge-connected. Notably,
neither Thomassen [12] nor Ok [10] lowers the dense threshold below 4(n − 1) for general 2edge-connected (bridgeless) graphs, nor resolves bridgeless 7-regular simple graphs (which have
m = 3.5n < 3.58(n − 1) for all n ≥ 45 and need not be 3-edge-connected).
In this paper we improve both of Thomassen’s published density thresholds, break the 4(n − 1)
barrier for all bridgeless (2-edge-connected) multigraphs and simple graphs, and close the bridgeless
d = 7 regular simple graph class.
Theorem 1.1 (Sparse simple graphs). Every connected bridgeless simple graph G on n ≥ 3
vertices with m ≤ 45 n edges satisfies τ (G) < α(G).
Theorem 1.2 (Dense multigraphs). Every connected, loopless, bridgeless multigraph G on n ≥ 2
37
vertices with m ≥ 10
n edges satisfies τ (G) < α∗ (G).
Theorem 1.3 (Dense simple graphs). Every connected bridgeless simple graph G on n ≥ 3
∗
vertices with m ≥ 18
5 n edges satisfies τ (G) < α (G).
Theorem 1.4 (Regular simple graphs). Every connected bridgeless d-regular simple graph G
with d ≥ 7 satisfies τ (G) < α∗ (G).
Table 1 and Figure 1 summarize the quantitative advance. On the sparse side, a key technical
obstacle in extending 2-connected estimates to arbitrary connected bridgeless graphs is that a
sparse graph G with m ≤ 45 n can contain a dense 2-connected block (such as K5 glued at a
cut-vertex to a long cycle C25 ). We overcome this completely via a uniform all-density blockadditive potential (Proposition 2.4): every2-connected simple block B of arbitrary density satisfies
ln(τ (B)/α(B)) ≤ 2 m(B) − 54 (n(B) − 1) − cB with cB = 52 (and strict inequality) whenever B
is not a cycle. On the dense side, Thomassen’s 4(n − 1) bound used an inductive ear argument
2


(a) Global Edge-Density Phase Map for τ(G) ≤ max(α, α * )
16
15

(b) Resolution of Bridgeless d-Regular Simple Graphs (d ≥ 7)

4

Exponential base per vertex

Thomassen
(2010)

Open gap (width 2.933)

37
10

This Work
(Multigraph)

Dense Thm. 1.2 (m ≥ 37
n)
10
5
4

18
5

This Work
(Simple)

Upper bound base for τ(G)1/n (Lemma 4.1)

14

Open gap (width 2.350)

Lower bound base for α * (G)1/n (Prop. 3.2)

12
New: d = 7 closed!
(77 > 311)

10
8
6

Previously
known (d ≥ 8)

4
2

1.0

1.5

2.0

2.5

3.0

3.5

4.0

4.5

Edge density m/n
Proved τ ≤ α (sparse, simple)

Open: d ∈ {4, 5, 6}

4

5

6

7

8

9

Regularity degree d (bridgeless simple d-regular graphs)

Remaining open density window

Proved τ ≤ α * (dense)

Figure 1: (a) Global edge-density phase map (m/n) for the Merino–Welsh conjecture on general
connected bridgeless graphs, comparing Thomassen [12] against Theorems 1.1–1.3. (b) Per-vertex
exponential base comparison for connected bridgeless d-regular simple graphs, showing the newly
closed d = 7 threshold (Theorem 1.4) and the remaining open trio d ∈ {4, 5, 6}.
discarding quadratic excess; we replace it by an induced strong-component growth decomposition
(Proposition 3.2) that captures every edge with zero leftovers and allocates the excess m−2n+ℓ0 to
individual vertices with exact concavity weights w(D) = ln(2 − 22−D )/(D − 2). For simple graphs,
P
we further extract spectral savings from the normalized Laplacian variance σ 2 = n2 uv∈E Du1Dv
via an exact Karlin–Studden quadratic envelope [6] (Lemma 4.1) and a bounded-below logarithmictangent inequality (Lemma 4.2) whose proof takes one line from ez ≥ 1 + z and reduces the
entire infinite-degree optimization over D ∈ Z≥2 to a single three-variable linear program with an
explicit rational dual certificate.

2

Sparse Simple Graphs: Proof of Theorem 1.1

Throughout this section, let B = (V (B), E(B)) be a 2-connected simple graph on nB ≥ 3 vertices
and mB ≥ nB edges, with cyclomatic number ν = mB −nB +1 ≥ 1. When ν = 1, B is a cycle CnB .
When ν ≥ 2, suppressing all vertices of degree 2 produces a connected, loopless, 2-edge-connected
multigraph H—the homeomorphic core of B—with minimum degree δ(H) ≥ 3, N = |V (H)| ≥ 2
vertices, and M = |E(H)| = N + ν − 1 edges. Each edge e ∈ E(H) corresponds to an internally
P
vertex-disjoint path of length ℓe ≥ 1 in B, so e∈E(H) ℓe = mB . Because B is 2-connected, H
has no loops; because B is simple, among any set of parallel edges in H at most one edge has
ℓe = 1, and all others satisfy ℓe ≥ 2. Moreover, by handshaking 2M = 2(N + ν − 1) ≥ 3N , hence
N ≤ 2ν − 2.
Lemma 2.1 (Spanning-tree factorization and weighted-Laplacian AM-GM). For any 2-connected
simple graph B with ν ≥ 2 and homeomorphic core H on N ≥ 2 vertices,






N −1

X 1
1  2

τ (B) = 
ℓe  τw (H) ≤
N
N
−
1
ℓ
e
e∈E(H)
e∈E(H)
Y

where τw (H) =

P Q
T

Y

ℓe ,

(2)

e∈E(H)

−1
e∈T ℓe sums over all spanning trees T of H.

Proof. A spanning tree of B is uniquely determined by choosing a spanning tree T of H (retaining
all ℓe edges along every path e ∈ T ) and deleting one of the ℓe edges from each non-tree path
P Q
Q
e ∈
/ T . Hence τ (B) = T e∈T
/ ℓe = ( e∈E(H) ℓe ) τw (H). Let Lw be the N × N weighted
Laplacian of the connected loopless multigraph H with edge weights we = ℓ−1
> 0, and
e
3


let 0 = µ1 < µ2 ≤ · · · ≤ µN be its eigenvalues. By the weighted Matrix-Tree Theorem,
Q
PN
P
−1
τw (H) = N1 N
i=2 µi , while
i=2 µi = tr(Lw ) = 2
e∈E(H) ℓe . Applying AM-GM to µ2 , . . . , µN
yields (2).
Lemma 2.2 (Exact acyclic path-expansion identity). For any 2-connected simple graph B with
ν ≥ 2 and homeomorphic core H,
α(B) =

X

α(H[S])

S⊆E(H)

2ℓe − 2 ,

Y

(3)


e∈E(H)\S

where H[S] = (V (H), S) is the spanning submultigraph of H with edge set S.
Proof. An orientation of a path e ∈ E(H) of length ℓe is either non-monotone (2ℓe − 2 choices,
containing an internal source or sink) or monotone (2 choices, directed end-to-end). No directed
cycle in B can traverse a non-monotone path. Grouping orientations of B by the subset S ⊆ E(H)
of monotone paths, an orientation is acyclic on B if and only if the induced orientation on the
multigraph H[S] is acyclic (note that two parallel edges in S must be oriented identically to avoid
a directed cycle, matching the definition of acyclic orientations in the multigraph H[S]).
Proposition 2.3 (Parallel-edge-safe β0 = 19
12 vertex-insertion bound). Let B be a 2-connected
simple graph with ν ≥ 2 and homeomorphic core H on N ≥ 3 vertices. Partition V (H) = V≥4 ⊔V=3
where V≥4 = {v ∈ V (H) : DH (v) ≥ 4} and V=3 = {v ∈ V (H) : DH (v) = 3}, and set
Ein = E(H[V≥4 ]) and Eout = E(H) \ Ein . Then with β0 = 19
12 ,


α(B) ≥ 


Y

2ℓe − 1  


e∈Ein



2ℓe − 2 + β0  ,

Y


(4)

e∈Eout

and the edge count |Ein | satisfies
|Ein | ≤ min N + ν − 1, 2(2ν − 2 − N ) .

(5)


Proof. First, let n4 = |V≥4 | and s4 = v∈V≥4 DH (v). Then s4 + 3(N − n4 ) = 2M = 2(N + ν − 1),
so s4 = (2ν − 2 − N ) + 3n4 . Since s4 ≥ 4n4 , we obtain n4 ≤ 2ν − 2 − N , whence 2|Ein | ≤ s4 ≤
4(2ν − 2 − N ), establishing (5).
To prove (4), order V (H) = (v1 , . . . , vN ) with all vertices of V≥4 first and all vertices of
V=3 last, and define ae = 2ℓe − 2 ≥ 0 for e ∈ E(H). Let Hr = H[{v1 , . . . , vr }] and Fr =
P
Q
S⊆E(Hr ) α(Hr [S]) e∈E(Hr )\S ae , so F1 = 1 and FN = α(B) by Lemma 2.2. At step r ≥
2, let Er = {e1 , . . . , ek } be the back-edges connecting vr to {v1 , . . . , vr−1 }. Fix any subset
S ′ ⊆ E(Hr−1 ) and any acyclic orientation σ of Hr−1 [S ′ ]. For each subset T ⊆ Er , let c(σ, T )
denote the number of orientations of T that extend σ acyclically to Hr [S ′ ∪ T ]. We bound
P
Q
W (σ) := T ⊆Er c(σ, T ) e∈Er \T ae from below uniformly over σ.
Case 1: vr ∈ V≥4 . Every back-edge in Er belongs to Ein . For every T ⊆ Er , orienting
all edges of T into vr makes vr a sink and creates no directed cycle, so c(σ, T ) ≥ 1. Hence
P
Q
Q
Q
ℓe
W (σ) ≥ T ⊆Er e∈T
/ ae =
e∈Er (ae + 1) =
e∈Er (2 − 1).
Case 2: vr ∈ V=3 . Every back-edge in Er belongs to Eout , and k ≤ DH (vr ) = 3. Because B is
2-connected and N ≥ 3, vr cannot have all 3 of its incident edges to the same vertex u (otherwise
u would be a cut-vertex of B). Thus Er falls into one of three subcases:
P

• Subcase A (k ∈ {0, 1, 2, 3} back-edges to distinct earlier vertices u1 , . . . , uk ): Order u1 , . . . , uk
compatibly with a topological ordering of σ. For any T ⊆ Er of size j = |T |, choosing any cut
position p ∈ {0, 1, . . . , j} and orienting the first p edges of T into vr and the remaining j − p
edges out of vr extends σ acyclically, giving c(σ, T ) ≥ j + 1. Since j + 1 ≥ β0j = (19/12)j for
j ∈ {0, 1, 2, 3} (at j = 3, 4 · 123 = 6912 > 6859 = 193 ), we have
W (σ) ≥

X
T ⊆Er

(|T | + 1)

Y

ae ≥

X
T ⊆Er

e∈T
/

4

|T | Y

β0

e∈T
/

ae =

k
Y

(aei + β0 ).

i=1


• Subcase B1 (k = 2 parallel back-edges {e1 , e2 } to a single earlier vertex u): Since B is simple,
at most one of ℓe1 , ℓe2 equals 1, so without loss of generality ℓe1 ≥ 2, hence a1 := ae1 ≥ 2 and
a2 := ae2 ≥ 0. In Hr [S ′ ∪ T ], c(σ, ∅) = 1, c(σ, {e1 }) = c(σ, {e2 }) = 2, and c(σ, {e1 , e2 }) = 2
(both parallel edges oriented identically). Writing a1 = 2 + x with x ≥ 0,
144 a1 a2 + 2a1 + 2a2 + 2 − (12a1 + 19)(12a2 + 19) = 60x + 60a2 + 47 > 0,


so W (σ) ≥ (a1 + β0 )(a2 + β0 ).
• Subcase B2 (k = 3 with parallel back-edges {e1 , e2 } to u and e3 to w ̸= u): Again by simplicity
of B, assume a1 ≥ 2 and a2 , a3 ≥ 0. Because σ is acyclic, there cannot be directed paths
both from u to w and from w to u; without loss of generality, there is no directed path
from w to u in σ. Counting cycle-free orientations of each T ⊆ {e1 , e2 , e3 }: c(σ, ∅) = 1,
c(σ, {ei }) = 2 (i = 1, 2, 3), c(σ, {e1 , e2 }) = 2; for T = {e1 , e3 } or {e2 , e3 }, only w → vr → u
can close a cycle, leaving c(σ, T ) ≥ 3; and for T = {e1 , e2 , e3 }, e1 , e2 must share direction and
only (w → vr , vr → u) can close a cycle, leaving c(σ, T ) ≥ 3. Therefore
W (σ) ≥ a1 a2 (a3 + 2) + (a1 + a2 )(2a3 + 3) + (2a3 + 3).
Setting a1 = 2 + x (x ≥ 0) and clearing 123 = 1728 gives the exact polynomial identity
1728 a1 a2 (a3 + 2) + (a1 + a2 )(2a3 + 3) + (2a3 + 3) − (12a1 + 19)(12a2 + 19)(12a3 + 19)


= 720(xa2 + xa3 + a2 a3 ) + 852x + 2292a2 + 564a3 + 29 ≥ 29 > 0,
29
achieving its exact minimum gap 1728
> 0 at (a1 , a2 , a3 ) = (2, 0, 0). Hence W (σ) ≥
β0 ).

i=1 (aei +

Q3

Multiplying the per-vertex bounds over r = 2, . . . , N yields (4).
Proposition 2.4 (Universal all-density block-additive inequality). Every 2-connected simple
graph B on nB ≥ 3 vertices and mB edges satisfies
ln

5
τ (B)
≤ 2 mB − (nB − 1) − cB ,
α(B)
4


(6)

where cB = 0 if B is a cycle (ν = 1) and cB = 25 if ν(B) ≥ 2.
Proof. Since ν = mB − nB + 1, we rewrite the right-hand excess linearly in (ν, mB ):
5
2 mB − (nB − 1)
4


5
= 2 mB − (mB − ν)
4


=

5
1
ν − mB .
2
2

We verify (6) in the three exhaustive cases ν = 1, N = 2, and N ≥ 3.
Case 1: Cycles (ν = 1, B = Cn , n ≥ 3). Here τ (Cn ) = n and α(Cn ) = 2n − 2, so the difference
between the left- and right-hand sides of (6) is gC (n) := ln 2nn−2 + n2 − 52 . Direct evaluation gives
gC (n) < 0 for 3 ≤ n ≤ 12 (e.g. gC (3) = − ln 2 − 1 < −1.69), and for every n ≥ 12,
gC (n + 1) − gC (n) = ln

n+1
2n+1 − 2 1
13
1
− ln n
+ ≤ ln
− ln 2 + < −0.11 < 0,
n
2 −2
2
12
2

so gC (n) < 0 for all n ≥ 3.
Case 2: Theta graphs (ν ≥ 2, N = 2). Here B consists of M = ν + 1 ≥ 3 internally disjoint
paths of lengths ℓ1 , . . . , ℓM ≥ 1 between two vertices, with at most one ℓi = 1 by simplicity.
Q
PM −1
Q
QM
ℓi
ℓi
Directly, τ (B) = ( M
and α(B) = 2 M
i=1 ℓi )
i=1 ℓi
i=1 (2 − 1) − i=1 (2 − 2). For k ≥ 2, set
gθ (k) := ln 2kk−1 + k2 . Exact verification on 2 ≤ k ≤ 12 yields gθ (k) ≤ Mθ := 17
25 = 0.68 (attained
4
1
near k = 4, where gθ (4) = ln 15 +2 ≈ 0.6782), and for k ≥ 12, gθ (k+1)−gθ (k) ≤ ln 13
12 −ln 2+ 2 < 0.
5


• If ℓ1 = 1 and ℓ2 , . . . , ℓM ≥ 2, then
(since 2ℓ1 − 2 = 0). Thus
τ (B)
ln
−
α(B)

P −1

ℓi

M
5
1X
(M − 1) −
ℓi
2
2 i=1

≤ 1 + M2−1 = M2+1 and α(B) = 2

!

≤ ln

ℓi
i=1 (2 − 1)

QM

M +1 5
1
− (M − 1) + + (M − 1)Mθ .
4
2
2

At M = 3 this equals −4.5 + 1.36 = −3.14 < − 52 , and increasing M by 1 adds at most
ln 54 − 52 + 0.68 < −1.59 < 0.
M
M
M
M
ℓi
ℓi
ℓi
• If all ℓi ≥ 2, then ℓ−1
i=1 (2 − 2) <
i=1 (2 − 1), so α(B) >
i=1 (2 − 1)
i ≤ 2 and
M
5
strictly. Thus the difference is strictly bounded above by ln 2 − 2 (M − 1) + M Mθ , which at
M = 3 equals ln 23 − 5 + 2.04 < −2.55 < − 52 and decreases with M by at least 52 − 0.68 − ln 43 >
1.53.

P

Q

Q

Q

Case 3: General cores (ν ≥ 2, N ≥ 3). Notice N ≤ 2ν − 2 forces ν ≥ 3. Combining Lemma 2.1
and Proposition 2.3 with the tangent inequality ln u ≤ ln u0 + u/u0 − 1 at u0 = 27
10 applied to
P
yields
u = N 2−1 e∈E(H) ℓ−1
e
ln

τ (B)
−
α(B)


5
1
ν − mB
2
2


5
≤ − ln N + (N − 1)(ln u0 − 1) − ν
2
+

X

fout (ℓe ) +

e∈Eout

X

fin (ℓe ),

e∈Ein

where for k ≥ 1,
fout (k) :=

k
k
20
+ ln k
+ ,
19
27k
2
2 − 2 + 12

fin (k) :=

20
k
k
+ ln k
+ .
27k
2 −1 2

Note fout (k) < fin (k) for all k ≥ 1. Exact rational verification on 1 ≤ k ≤ 12 shows fout (k) ≤
83
Mout := 100
(near k = 4: fout (4) ≈ 0.8253) and fin (k) ≤ Min := 67
54 = fin (1) ≈ 1.2407. For
20
1
1
k ≥ 12, both sequences strictly decrease because 27 ( k+1 − k ) < 0, both denominator ratios
k+1

−5/12
−1
1
13
1
satisfy 2 2k −1
> 2 and 2 2k −5/12
> 2, and ln k+1
k − ln 2 + 2 ≤ ln 12 − ln 2 + 2 < 0. Since
|Eout | + |Ein | = N + ν − 1 and Min > Mout , we obtain
k+1

τ (B)
5
1
ln
− ν − mB
α(B)
2
2


5
≤ − ln 3+(N −1)(ln u0 −1)− ν +(N +ν −1)Mout +|Ein |(Min −Mout ).
2

268181
1819
Since N − 1 ≥ 2 > 0 and ln u0 = ln( 27
10 ) < 270000 , we substitute ln u0 − 1 < − 270000 =: −δ0 into
(N − 1)(ln u0 − 1) before collecting terms in N and ν, together with ln 3 > 296624
270000 and (5), on the
cone 3 ≤ N ≤ 2ν − 2:

• If N ≤ ν − 1, then |Ein | ≤ N + ν − 1 and the right-hand side is at most


− ln 3 + (δ0 − Min ) + N (Min − δ0 ) + ν Min −

5
2


< −

962986 + 6819ν
5
< − .
270000
2

• If ν ≤ N ≤ 2ν − 2, then |Ein | ≤ 2(2ν − 2 − N ) and the right-hand side is at most
5
− ln 3 + (δ0 + 3Mout − 4Min ) + N (3Mout − 2Min − δ0 ) + ν 4Min − 3Mout −
,
2


481
which, since 3Mout − 2Min − δ0 = 270000
> 0 and N ≤ 2ν − 2, is strictly below − 963467+6338ν
<
270000
5
− 2 (indeed < −3.63 for all ν ≥ 3).

This completes the proof of (6).
6


Proof of Theorem 1.1. Let G be a connected bridgeless simple graph on n ≥ 3 vertices with
m ≤ 45 n edges, and let B1 , . . . , Bk be its 2-connected blocks. Because G is bridgeless, every
P
Bi is a 2-connected simple graph on ni ≥ 3 vertices with mi edges; moreover, m = ki=1 mi ,
Pk
Qk
Qk
n − 1 = i=1 (ni − 1), τ (G) = i=1 τ (Bi ), and α(G) = i=1 α(Bi ). If every block Bi is a cycle
Cni , then τ (Bi ) = ni < 2ni − 2 = α(Bi ) for all i, so τ (G) < α(G) immediately. Otherwise, at least
one block Bi0 has ν(Bi0 ) ≥ 2, hence cBi0 = 52 in Proposition 2.4. Summing (6) over i = 1, . . . , k
yields
k
k
X
X
τ (G)
τ (Bi )
5
5
ln
=
ln
≤ 2
mi − (ni − 1) −
α(G)
α(Bi )
4
2
i=1
i=1


5
5
5
= 2 m − (n − 1) − = 2 m − n
4
2
4


≤ 0,

and because the inequality in Case 2 and Case 3 of Proposition 2.4 is strict (< −2.55 < − 52 ), we
obtain ln(τ (G)/α(G)) < 0, i.e., τ (G) < α(G).

3

Strong-Component Growth and Dense Multigraphs: Proof of
Theorem 1.2

We now establish a universal degree-allocated lower bound on α∗ (G) valid for every connected,
loopless, bridgeless multigraph G. For each integer d ≥ 2, define the concave-secant weight
w(d) :=



0,

d = 2,

ln(2 − 22−d )


,
d−2

(7)

d ≥ 3.

Lemma 3.1 (Strict monotonicity of w(d)). The sequence w(d) is strictly positive and strictly
decreasing for d ≥ 3.
ln 2
Proof. For x > 0, set f (x) = ln(2 − 2−x ). Then f (0) = 0, f ′ (x) = 2x+1
> 0, and f ′′ (x) =
−1
x+1

2

2)
− 2(2x+1(ln
< 0. Because f is strictly concave with f (0) = 0, the secant slope f (x)/x is strictly
−1)2
decreasing on (0, ∞), so w(d) = f (d − 2)/(d − 2) strictly decreases on d ≥ 3.

Proposition 3.2 (Strong-component growth lower bound on α∗ (G)). Let G = (V, E) be a
connected, loopless, bridgeless multigraph on n ≥ 2 vertices and m edges, with vertex degrees
Dv ≥ 2 and girth ℓ0 ≥ 2 (ℓ0 ≥ 3 if G is simple). Then there exist integers ev (v ∈ V ) satisfying
P
0 ≤ ev ≤ Dv − 2 for every v ∈ V and v∈V ev ≥ m − 2n + ℓ0 such that
α∗ (G) ≥ 2m−n+1

Y

exp ev w(Dv ) .

(8)


v∈V

Proof. We grow a strictly increasing chain of vertex subsets V0 ⊊ V1 ⊊ · · · ⊊ Vt = V , maintaining
at each step the induced submultigraph Hj = G[Vj ] (containing all edges of G with both
endpoints in Vj ) and assigning each newly absorbed vertex v ∈ Vj \ Vj−1 an integer allocation
ev ∈ {0, . . . , Dv − 2} once and for all. Let vj = |Vj | and mj = |E(Hj )|.
Step 0 (Shortest cycle). Let C0 be a shortest cycle in G, of length ℓ0 ≥ 2, and set V0 = V (C0 )
and H0 = G[V0 ].
• If ℓ0 = 2, then V0 = {u, v} induces a parallel bundle of µ ≥ 2 edges (m0 = µ, v0 = 2). Every
orientation that is neither all-u → v nor all-v → u is strongly connected, so
α∗ (H0 ) = 2µ − 2 = 2µ−1 2 − 22−µ


= 2m0 −v0 +1 exp (µ − 2)w(µ) .


Set eu = µ − 2 ≤ Du − 2 and ev = 0. By Lemma 3.1, w(µ) ≥ w(Du ) (when µ ≥ 3, and
P
trivially 0 = 0 when µ = 2), giving α∗ (H0 ) ≥ 2m0 −v0 +1 exp(eu w(Du )) and x∈V0 ex = µ−2 =
m0 − 2v0 + ℓ0 .
7


• If ℓ0 ≥ 3, then G has no 2-cycles (so G is simple) and by minimality of ℓ0 the cycle C0
is chordless, hence H0 = C0 with m0 = v0 = ℓ0 . Setting ex = 0 for all x ∈ V0 gives
P
α∗ (H0 ) = 2 = 2m0 −v0 +1 and x∈V0 ex = 0 = m0 − 2v0 + ℓ0 .
Iterative step j → j + 1 (Vj ⊊ V ). We apply the first applicable rule:
• Rule A (Vertex absorption): Suppose there exists v ∈
/ Vj having d := |EG (v, Vj )| ≥ 2 edges to
Vj . Set Vj+1 = Vj ∪ {v}, so ∆v = 1 and ∆m = d. For any strongly connected orientation σ of
Hj , orienting the d edges between v and Vj extends σ to a strongly connected orientation of
Hj+1 if and only if at least one edge enters v and at least one leaves v (2d − 2 choices). Hence

α∗ (Hj+1 )
d
d−1
2−d 
∆(m−v)
≥
2
−
2
=
2
2
−
2
=
2
exp
(d
−
2)w(d)
.
α∗ (Hj )

Setting ev = d − 2 ∈ [0, Dv − 2] yields ∆(
Lemma 3.1.

P

ex ) = d − 2 = ∆(m − 2v), and w(d) ≥ w(Dv ) by

• Rule B (Shortest chordless ear): Otherwise every v ∈
/ Vj has at most one edge to Vj . Because
G is connected and bridgeless, there exists an ear (open or closed) P = (x0 , x1 , . . . , xs ) with
x0 , xs ∈ Vj and distinct internal vertices x1 , . . . , xs−1 ∈
/ Vj ; choose one of minimum length
s. Since Rule A did not fire, s ≥ 3, and x0 x1 and xs−1 xs are the unique edges between
{x1 , . . . , xs−1 } and Vj (no intermediate xi for 2 ≤ i ≤ s − 2 can have an edge to Vj , nor can
P have any chord xa xb with b ≥ a + 2, by minimality of s). Thus E(Hj+1 ) \ E(Hj ) consists
solely of the single end-edges x0 x1 , xs−1 xs together with parallel bundles of multiplicities
P
µi ≥ 1 between xi and xi+1 for i = 1, . . . , s − 2. Hence ∆v = s − 1, ∆m = 2 + s−2
i=1 µi , and
Ps−2
∆(m − v) = 1 + i=1 (µi − 1).
For any strongly connected orientation σ of Hj , we obtain strongly connected extensions to
Hj+1 in two disjoint ways: either orient x0 → x1 , xs−1 → xs , and pick at least one forward
edge in each bundle i (2µi − 1 choices per bundle), or orient x1 → x0 , xs → xs−1 , and pick at
least one backward edge in each bundle i. Therefore
s−2
s−2
Y
Y

α∗ (Hj+1 )
µi
∆(m−v)
1−µi 
≥
2
2
−
1
=
2
2
−
2
.
α∗ (Hj )
i=1
i=1

For each i ∈ {1, . . . , s − 2}, set exi = max(0, µi − 2), and set exs−1 = 0. The vertex x1 is
incident to the end-edge x0 x1 and bundle 1, while each xi (2 ≤ i ≤ s − 2) is incident to
bundle i − 1 and bundle i; hence Dxi ≥ µi + 1 ≥ 2 for every 1 ≤ i ≤ s − 2. When µi ∈ {1, 2},
we have exi = 0 ≤ Dxi − 2 and 2 − 21−µi ≥ 1. When µi ≥ 3, we have Dxi ≥ µi + 1 ≥ 4, so
0 < exi = µi − 2 ≤ Dxi − 3 < Dxi − 2, and 2 − 21−µi > 2 − 22−µi = exp((µi − 2)w(µi )) ≥
Ps−2
exp(exi w(Dxi )) by Lemma 3.1. Finally, since ∆m = 2 + i=1
µi and ∆v = s − 1,
∆

X

ex


=

s−2
X

max(0, µi − 2) ≥

i=1

s−2
X

(µi − 2) = ∆(m − 2v).

i=1

Since every edge of G lies in Ht = G[V ] = G, multiplying the factors across Steps 0, . . . , t gives (8)
P
and v∈V ev ≥ m − 2n + ℓ0 .
Lemma 3.3 (Normalized-Laplacian degree-product spanning-tree bound). Let G = (V, E) be a
connected loopless multigraph on n ≥ 2 vertices and m edges with vertex degrees Dv ≥ 1, and let
0 = λ1 < λ2 ≤ · · · ≤ λn ≤ 2 be the eigenvalues of the normalized Laplacian L = D−1/2 LD−1/2 [3].
Then
Q
n
Y
e Y
v∈V Dv
τ (G) =
λi <
Dv .
(9)
2m
2m v∈V
i=2
8


1/2

1/2

Proof. Let d1/2 = (D1 , . . . , Dn )⊤ , which spans ker(L) with ∥d1/2 ∥22 = v∈V Dv = 2m. Comparing the (n − 1)-st elementary symmetric polynomial (sum of (n − 1) × (n − 1) principal minors)
of L = D1/2 LD1/2 with Kirchhoff’s Matrix-Tree Theorem gives
n
Y

P

λi =

τ (G)

P

v∈V Dv

Q

v∈V Dv

i=2

2m τ (G)
= Q
,
v∈V Dv

yielding the equality in (9) (see [3]). Since G is loopless, every diagonal entry of L equals 1, so
i=2 λi = tr(L) = n. By AM-GM,

Pn

Qn

i=2 λi ≤


n
n−1

n−1

< e.

Proof of Theorem 1.2. Let G be a connected, loopless, bridgeless multigraph on n ≥ 2 vertices
P
with m ≥ 37
v∈V ev ≥ m − 2n + 2 > m − 2n > 0
10 n edges. Note that m ≥ ⌈3.7 × 2⌉ = 8, and
in Proposition 3.2. Because w(Dv ) ≥ 0, we may replace ev by rational numbers ẽv ∈ [0, ev ] ⊆
P
[0, Dv − 2] with exact sum v∈V ẽv = m − 2n without increasing the right-hand side of (8).
Combining Proposition 3.2 and Lemma 3.3 gives
ln

X

τ (G)
e
< ln
+
ln Dv − ẽv w(Dv ) − (m − n) ln 2.
∗
α (G)
4m v∈V

(10)

Introduce the explicit rational dual triple
L0 =

87
,
100

L1 =

31
,
200

L2 = −

9
.
100

We claim that for every integer D ≥ 2 and every real e ∈ [0, D − 2],
ln D − e w(D) ≤ L0 + L1 D + L2 e.

(11)

Since (11) is affine in e ∈ [0, D − 2], it suffices to check its two endpoints e = 0 and e = D − 2:
ϕ0 (D) := ln D − (L0 + L1 D) ≤ 0,
ϕ1 (D) := ln D − ln(2 − 22−D ) − L0 + L1 D + L2 (D − 2) ≤ 0


(D ≥ 3),

with ϕ1 (2) = ϕ0 (2). Exact-Q interval evaluation confirms ϕ0 (D) < −0.0082 and ϕ1 (D) < −0.0100
13
for every integer 2 ≤ D ≤ 16 (Table 2). For all real D ≥ 16, we have L1 + L2 = 200
= 0.065 >
1
16 = 0.0625, hence
ϕ′0 (D) =

1
1
31
− L1 <
−
< 0,
D
16 200

ϕ′1 (D) =

1
ln 2
1
13
− D−1
− (L1 + L2 ) <
−
< 0.
D 2
−1
16 200

Thus (11) holds strictly for every integer D ≥ 2.
P
P
Summing (11) over all v ∈ V (using
Dv = 2m and
ẽv = m − 2n) and substituting
into (10) gives
ln

τ (G)
e
< ln
+ nL0 + 2mL1 + (m − 2n)L2 − (m − n) ln 2
∗
α (G)
4m
e
= ln
+ n(L0 − 2L2 + ln 2) + m(2L1 + L2 − ln 2).
4m

22
37
Because 2L1 + L2 − ln 2 = 100
− ln 2 < −0.473 < 0 and m ≥ 37
10 n, we replace m by 10 n:


n(L0 −2L2 +ln 2)+m(2L1 +L2 −ln 2) ≤ n L0 +

37
17
27
L1 + L2 −
ln 2
5
10
10


< −0.00749 n < 0.

e
e
e
Finally, m ≥ 8 gives 4m
≤ 32
< 0.085 < 1, so ln 4m
< 0. Therefore ln(τ (G)/α∗ (G)) < 0, proving
τ (G) < α∗ (G).

9


Table 2: Certified dual slacks −ϕ0 (D) (e = 0) and −ϕ1 (D) (e = D − 2) for Theorem 1.2 with
87 31
9
(L0 , L1 , L2 ) = ( 100
, 200 , − 100
) on 2 ≤ D ≤ 16. All values are strictly positive; for D ≥ 16, both
13
1
1
slacks strictly increase with slope at least 200
− 16
= 400
.

4

D

2

3

4

5

6

7

8

9

−ϕ0 (D)
−ϕ1 (D)

0.4869
0.4869

0.2364
0.5519

0.1037
0.4833

0.0356
0.3942

0.0082
0.3096

0.0091
0.2365

0.0306
0.1759

0.0678
0.1270

D

10

11

12

13

14

15

16

−ϕ0 (D)
−ϕ1 (D)

0.1174
0.0886

0.1771
0.0593

0.2451
0.0378

0.3201
0.0230

0.4009
0.0140

0.4869
0.0100

0.5774
0.0105

Karlin–Studden Spectral Variance and Dense Simple Graphs:
Proof of Theorem 1.3

For a simple connected
√ graph G, the off-diagonal entries of the normalized Laplacian L =
−1/2
−1/2
D
LD
are −1/ Du Dv for uv ∈ E(G) and 0 otherwise, so the second spectral moment is
exact:
n
X

λ2i = tr(L2 ) = n +

i=2

2
=: n(1 + σ 2 ),
D
D
u v
uv∈E(G)
X

To convert σ 2 > 0 into a finite-n improvement over AM-GM on
Karlin–Studden [6] quadratic envelope of ln x on (0, 2].

σ 2 :=

1
2 X
.
n uv∈E(G) Du Dv

(12)

i=2 λi , we construct the exact

Qn

Lemma 4.1 (Exact Karlin–Studden quadratic envelope). Fix any t ∈ (0, 1) and set x0 = 1 − t ∈
(0, 1). Define the quadratic polynomial
qt (x) := ln x0 +

x − x0
+ Ct (x − x0 )2 ,
x0

Ct :=

0
ln 2 − ln x0 − 2−x
x0

(2 − x0 )2

.

(13)

Then Ct < 0, and qt (x) ≥ ln x for every x ∈ (0, 2] (with equality at x = x0 and x = 2).
Consequently, for every connected simple graph G on n ≥ 2 vertices with normalized Laplacian
eigenvalues 0 = λ1 < λ2 ≤ · · · ≤ λn ≤ 2,
n
X

ln λi ≤ n qt (1) − At + n Ct σ 2 ,

(14)

i=2

where At := qt (0) = ln x0 − 1 + Ct x20 .
0
Proof. Since ln x is strictly concave on (0, ∞), ln 2 < ln x0 + 2−x
x0 , so Ct < 0. Consider h(x) :=
′
qt (x) − ln x on (0, 2]. By construction h(x0 ) = h (x0 ) = 0 and h(2) = 0. Moreover, h′′′ (x) =
− x23 < 0 for all x > 0, so h′′ (x) is strictly decreasing on (0, 2] and therefore vanishes at most once.
By Rolle’s theorem, h′ (x) has a zero in (x0 , 2) in addition to x0 , so h′′ must have a unique zero
z ∈ (x0 , 2) with h′′ (x) > 0 on (0, z) and h′′ (x) < 0 on (z, 2]. Hence h′ (x) < 0 on (0, x0 ), h′ (x) > 0
on (x0 , y) for some y ∈ (z, 2), and h′ (x) < 0 on (y, 2]. Since h(x0 ) = 0 and h(2) = 0, it follows
that h(x) ≥ 0 for every x ∈ (0, 2].
Write qt (x) = At + Bt x + Ct x2 , so At + Bt + Ct = qt (1). Summing ln λi ≤ qt (λi ) over
P
i = 2, . . . , n and applying ni=2 λi = n and (12) yields

n
X

ln λi ≤ (n−1)At +Bt n+Ct n(1+σ 2 ) = n(At +Bt +Ct )−At +nCt σ 2 = n qt (1)−At +nCt σ 2 .

i=2

10


(b) Certified Dual Slack

(a) Exact Karlin-Studden Quadratic Envelope on (0, 2]
5

1.0

Intersection (2, ln 2)

0.0

−0.5
Tangent x0 = 22
25
ln(x)

−1.0

Karlin-Studden q3/25(x) (C ≈ − 0.360)
AM-GM tangent x − 1 (C = 0)

4
Dcut = 16

3

2
Dcut = 87

1

Quadratic envelope slack

−1.5
0.25

0.50

0.75

1.00

1.25

1.50

1.75

for All D ≥ 2

Thm. 1.3 Simple (c = 18
, tail D ≥ 87)
5

Minimum dual slack (strictly > 0)

Value

0.5

min

e∈{0, D−2}

Thm. 1.2 Multigraph (c = 37
, tail D ≥ 16)
10

0
2.00

20

40

Normalized Laplacian eigenvalue λ ∈ (0, 2]

60

80

100

Vertex degree D ≥ 2

Figure 2: (a) Exact Karlin–Studden quadratic envelope q3/25 (x) ≥ ln x on (0, 2] (Lemma 4.1)
versus the linear AM-GM tangent x − 1. (b) Minimum certified dual slack mine∈{0,D−2} across
all integer degrees D ≥ 2 for Theorem 1.2 (Dcut = 16) and Theorem 1.3 (Dcut = 87).
Because Ct < 0, any vertex-additive lower bound on σ 2 immediately converts (14) into a
purely degree-separable upper bound on ln τ (G). The following one-line inequality supplies a
sharp, bounded-below vertex-additive bound valid across all degrees D ≥ 2 up to ∞.
Lemma 4.2 (Logarithmic-tangent vertex-additive variance bound). Fix any a > 2 and set
1

Ha := 2

+ln(a/2)
> 0. Define, for all real d ≥ 2,
a2

ha (d) := max −Ha ,

1
2 − ln(d/a)
a2

!

.

(15)

1
Then ha (x) + ha (y) ≤ xy
for all real x, y ≥ 2. Consequently, for every connected simple graph
G = (V, E) with minimum degree δ(G) ≥ 2,

n σ2 = 2

X
1
Dv ha (Dv ).
≥ 2
Du Dv
v∈V
uv∈E
X

1

1

−ln(d/a)

(16)

−ln(2/a)

Proof. Observe that for all d ≥ 2, 2 a2
≤ 2 a2
= Ha , so −Ha ≤ ha (d) ≤ Ha . Fix
1
x, y ≥ 2. If either ha (x) = −Ha or ha (y) = −Ha , then ha (x) + ha (y) ≤ −Ha + Ha = 0 < xy
.
z
2
Otherwise, using 1 + z ≤ e with z = − ln(xy/a ),
2

1 − ln(xy/a2 )
e− ln(xy/a )
1
≤
=
.
ha (x) + ha (y) =
2
2
a
a
xy
Summing ha (Du ) + ha (Dv ) ≤ Du1Dv over all uv ∈ E gives (16).
Proof of Theorem 1.3. Let G be a connected bridgeless simple graph on n ≥ 3 vertices with
n(n−1)
n(n−1)
m ≥ 18
, so 18
forces n − 1 ≥ 36
5 n edges. Because G is simple, m ≤
2
5 n ≤
2
5 , hence
18
n ≥ 9 and m ≥ ⌈ 5 · 9⌉ = 33. As in the proof of Theorem 1.2, Proposition 3.2 provides vertex
P
allocations ẽv ∈ [0, Dv − 2] with v∈V ẽv = m − 2n.
3
Choose t = 25
(x0 = 22
25 ) in Lemma 4.1 and a = 8 in Lemma 4.2. Exact-Q interval arithmetic
evaluates the resulting constants to
Ct ∈ (−0.360130, −0.360129),

qt (1) ∈ (0.003344, 0.003345),

−At ∈ (1.40671, 1.40672),

H8 ∈ (0.029473, 0.029474).
11


Combining (9), (14), (16), and (8) (noting Ct < 0) yields
ln

X

e−At
τ (G)
≤
ln
+
v(Dv ) − ẽv w(Dv ) − (m − n) ln 2,
∗
α (G)
4m
v∈V

(17)

where v(D) := ln D + qt (1) + 2Ct D h8 (D). Introduce the explicit rational dual triple
L0 =

399
,
500

L1 =

79
,
500

L2 = −

43
.
500

We claim that for every integer D ≥ 2 and every e ∈ [0, D − 2],
v(D) − e w(D) ≤ L0 + L1 D + L2 e.

(18)

By affinity in e, it suffices to verify ψ0 (D) := v(D) − (L0 + L1 D) ≤ 0 and ψ1 (D) := v(D) − ln(2 −
22−D ) − (L0 + L1 D + L2 (D − 2)) ≤ 0 for all integers D ≥ 2 (with ψ1 (2) = ψ0 (2)).
1. Finite check (2 ≤ D ≤ 87): Rigorous exact-Q interval arithmetic verifies ψ0 (D) < −0.00408
and ψ1 (D) < −0.00202 for every integer 2 ≤ D ≤ 87 (see Figure 2(b)).
2. Infinite tail (D ≥ 87): The branch switch in (15) occurs when 12 − ln(D/8) = −( 12 +
ln 4), i.e., D = 32e ≈ 86.985 < 87. Hence h8 (D) = −H8 is constant for all real D ≥
36
87, and 2Ct Dh8 (D) = 2|Ct |H8 D. Because L1 + L2 = 500
= 0.072 and 2|Ct |H8 <
2(0.360130)(0.029474) < 0.02123, for all D ≥ 87 both derivatives are strictly negative:
1
+ 2|Ct |H8 − (L1 + L2 )
87
< 0.01150 + 0.02123 − 0.072 = −0.03927 < 0.

ψ0′ (D) < ψ1′ (D) <

Thus (18) holds for every integer D ≥ 2. Summing (18) over v ∈ V into (17) gives
ln

τ (G)
e−At
≤
ln
+ n(L0 − 2L2 + ln 2) + m(2L1 + L2 − ln 2).
α∗ (G)
4m

18
Since 2L1 + L2 − ln 2 = 115
500 − ln 2 < −0.463 < 0 and m ≥ 5 n,

36
8
13
n(L0 − 2L2 + ln 2) + m(2L1 + L2 − ln 2) ≤ n L0 + L1 + L2 −
ln 2
5
5
5


−At

< −0.00418 n < 0.

−At

e
∗
Finally, m ≥ 33 gives e4m < 4.083
132 < 0.031 < 1, so ln 4m < 0, establishing τ (G) < α (G).

5

Regular Simple Graphs: Proof of Theorem 1.4

Proof of Theorem 1.4. Let G be a connected bridgeless d-regular simple graph on n ≥ d + 1
∗
vertices (m = dn/2). If d ≥ 8, then m = d2 n ≥ 4n > 18
5 n, so τ (G) < α (G) follows immediately
from Theorem 1.3 (and indeed also from Theorem 1.2). (Note that bridgelessness is essential
for odd d: taking two copies of P3 ∪ d−1
2 K2 joined by a single bridge yields a connected simple
d-regular graph with α∗ (G) = 0 < τ (G); for even d, every connected d-regular graph is Eulerian
and automatically bridgeless.)
It remains to prove the case d = 7 (so n ≥ 8 and m = 72 n). Because G is 7-regular and
1
1
1
simple, (12) gives σ 2 = n2 · 7n
2 · 72 = 7 exactly (zero variance loss). Apply Lemma 4.1 with t = d
d+1
(x0 = d−1
d , 2 − x0 = d ). Notice the exact algebraic cancellation:
q1/d (1) +

C1/d
1
1
1
= ln x0 +
+ C1/d 2 +
d
d−1
d
d


d+1
ln 2 − ln x0 − d−1
1
d+1
d
1
1
= ln x0 +
+
· 2 =
ln 1 −
+
ln 2.
2
2
d−1
(d + 1) /d
d
d+1
d
d+1


12


Substituting this into (9) and (14) at d = 7 yields
e−A1/7
τ (G) ≤
7n
On the other hand, Proposition 3.2 supplies
for all v, hence
∗

α (G) ≥ 2 · 2

(7/2−1)n


2−2

7·

6
7

 7/8

!n

· 21/8

(19)

.

P

3
v∈V ev ≥ m − 2n + 3 > m − 2n = 2 n with Dv = 7

−5

(3n/2)/5

= 2 2

5/2


·

63 3/10
32


!n

.

(20)

Raising both exponential bases in (19) and (20) to the 40th power clears every fractional exponent:
635 5
· 2 = 240 · 75 · 335 ,
735
40
6312
α∗ -base
= 2100 · 12 = 240 · 712 · 324 .
32
40

τ -base

= 740 ·

Cancelling the common factor 240 · 75 · 324 leaves the exact integer inequality
40

α∗ -base

40

τ -base

=

77
823,543
=
> 4.648 > 1,
11
3
177,147

so α∗ -base > τ -base strictly (numerically 6.93158 > 6.67035). Finally, exact-Q evaluation at
x0 = 76 gives −A1/7 < 1.428, whence for all n ≥ 8,
e1.428
e−A1/7
≤
< 0.075 < 2.
7n
56
Comparing (19) and (20) yields τ (G) < α∗ (G) for every connected bridgeless 7-regular simple
graph.

6

Machine-Checked Verification and Open Frontier

To ensure complete arithmetic certainty for every finite rational check and polynomial identity,
all computational certificates in this paper were independently verified by two complementary
artifacts:
1. AST-pure zero-float exact-Q Python suite (verify_zero_float.py, test_verify.py):
Using strictly Python’s fractions.Fraction and arbitrary-precision integers (AST-verified
zero float literals, zero float() casts, and zero floating-point library imports), we implement
rigorous rational interval enclosures of ln(q) and exp(q) with provable remainder bounds (over
20 digits of precision) and verify every numerical inequality of Theorems 1.1–1.4, alongside
exact deletion–contraction and Kirchhoff checks on benchmark simple graphs and multigraphs
and seven adversarial red controls (all 15/15 tests passing under pytest -q -W error).
2. Pure-Init Lean 4.36.0 formalization (MerinoWelshThresholds.lean): Nineteen theorems (thirteen universally quantified over N or Z, and six ground arithmetic certificates)
with zero external imports, zero sorry, zero Classical.choice, zero Lean.ofReduceBool,
and zero warnings under -DwarningAsError=true, machine-checking: the β0 = 19
12 dominance polynomials (Subcases A, B1, B2) for all a1 ≥ 2, a2 , a3 ∈ N; the handshaking bound
|Ein | ≤ 2(2ν − 2 − N ); the universal all-(N, ν) block-additive bound for N ≥ 3 and list block
additivity; the exact absorption identities 2d − 2 = 2d−1 (2 − 22−d ) and Rule B dominance for
all d ≥ 2, µ ≥ 3; the universal all-(n, m) dual inequalities and tail cutoffs for Theorems 1.2
13


and 1.3; the logarithmic-tangent floor cancellation; and the 40th-power exact integer reduction 77 > 311 and cleared-denominator Karlin–Studden cancellation identity for Theorem 1.4.
The continuous calculus lemmas (Kirchhoff’s Matrix-Tree Theorem, Lemma 3.1, Rolle’s
theorem in Lemma 4.1, and 1 + z ≤ ez in Lemma 4.2) are proved analytically in Sections 2–4.
Remark 6.1 (Remaining open frontier). For general connected bridgeless simple graphs, the
18
published global density gap for the Merino–Welsh conjecture is now narrowed to 54 < m
n < 5
(width 2.35, down from 2.933 in [12]; cf. also [10] for m ≤ 1.29(n − 1) and the 3-edge-connected
dense threshold 3.58(n − 1)), while for general bridgeless multigraphs Theorem 1.2 settles
37
m ≥ 10
n. Among connected bridgeless d-regular simple graphs, exactly three degrees remain
open: d ∈ {4, 5, 6}. At d = 6, the bases in (19)–(20) give τ -base ≈ 5.666 versus α∗ -base ≈ 4.719,
so closing d = 6 or further narrowing the density gap will require sharper structural lower
bounds on α∗ (G) beyond greedy absorption (or sharper spectral constraints incorporating higher
normalized-Laplacian moments tr(L3 ) and tr(L4 )). Both problems remain open.

References
[1] Csongor Beke, Gergely Kál Csáji, Péter Csikvári, and Sára Pituk. The Merino–Welsh
conjecture is false for matroids. Advances in Mathematics, 458:109964, 2024.
[2] Laura E. Chávez-Lomelí, Criel Merino, Steven D. Noble, and Marcelino Ramírez-Ibáñez. Some
inequalities for the Tutte polynomial. European Journal of Combinatorics, 32(3):422–433,
2011.
[3] Fan R. K. Chung. Spectral Graph Theory, volume 92 of CBMS Regional Conference Series
in Mathematics. American Mathematical Society, Providence, RI, 1997.
[4] Raúl Conde and Criel Merino. Comparing the number of acyclic and totally cyclic orientations
with that of spanning trees of a graph. International Journal of Mathematics and Computer
Science, 4(2):79–89, 2009.
[5] Luis Ferroni and Benjamin Schröter. The Merino–Welsh conjecture for split matroids. Annals
of Combinatorics, 27:737–748, 2023.
[6] Samuel Karlin and William J. Studden. Tchebycheff Systems: With Applications in Analysis
and Statistics. Interscience Publishers, New York, 1966.
[7] Michel Las Vergnas. Convexity in oriented matroids. Journal of Combinatorial Theory,
Series B, 29(2):231–243, 1980.
[8] Criel Merino and Dominic J. A. Welsh. Forests, colorings and acyclic orientations of the
square lattice. Annals of Combinatorics, 3(2–4):417–429, 1999.
[9] Steven D. Noble and Gordon F. Royle. The Merino–Welsh conjecture holds for series–parallel
graphs. European Journal of Combinatorics, 38:24–35, 2014.
[10] Seongmin Ok. Aspects of the Tutte Polynomial. PhD thesis, Technical University of Denmark
(DTU Compute PHD-2015, No. 384), 2016.
[11] Richard P. Stanley. Acyclic orientations of graphs. Discrete Mathematics, 5(2):171–178,
1973.
[12] Carsten Thomassen. Spanning trees and orientations of graphs. Journal of Combinatorics,
1(2):101–111, 2010.

14
