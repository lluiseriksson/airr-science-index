# Tuza's Conjecture for K4-Free Graphs with Maximum Average Degree Below 67/7 via Matching-Subtracted Star Reducibility

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0A6X7NTV5C944BBB/](https://airr.science/papers/ARR-2026-0A6X7NTV5C944BBB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0A6X7NTV5C944BBB/ARR-2026-0A6X7NTV5C944BBB-v1.pdf](https://airr.science/papers/ARR-2026-0A6X7NTV5C944BBB/ARR-2026-0A6X7NTV5C944BBB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0A6X7NTV5C944BBB` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Graph Theory, Extremal Combinatorics
- **Keywords:** Tuza's conjecture, K4-free graphs, maximum average degree, star reducibility, Hall's marriage theorem, discharging method, treewidth, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260a6x7ntv5c944bbb.v1](https://n2t.net/ark:/77985/a1arr20260a6x7ntv5c944bbb.v1)

## How to Cite

> Lluis Eriksson (2026). Tuza's Conjecture for K4-Free Graphs with Maximum Average Degree Below 67/7 via Matching-Subtracted Star Reducibility. AIRR.SCIENCE, ARR-2026-0A6X7NTV5C944BBB (v1). https://airr.science/papers/ARR-2026-0A6X7NTV5C944BBB/

```bibtex
@article{arr_2026_0a6x7ntv5c944bbb,
  author  = {Lluis Eriksson},
  title   = {{Tuza's Conjecture for K4-Free Graphs with Maximum Average Degree Below 67/7 via Matching-Subtracted Star Reducibility}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0A6X7NTV5C944BBB (v1)},
  url     = {https://airr.science/papers/ARR-2026-0A6X7NTV5C944BBB/},
}
```

## Abstract

Tuza's Conjecture (1981) asserts that in every finite graph G, the minimum number tau(G) of edges intersecting all triangles is at most twice the maximum number nu(G) of pairwise edge-disjoint triangles. For sparse graphs of arbitrary maximum degree, the classical benchmarks are Puleo's bound mad(G) < 7 (2015) and Botler-Fernandes-Gutierrez's treewidth bound tw(G) <= 6 (2021) for general graphs. We introduce matching-subtracted star reducibility, a local reduction criterion on the link graph H_v = G[N(v)] of a vertex v: if H_v admits a nonempty matching M and a vertex set C subseteq V(H_v) with |C| <= |M| covering all edges of E(H_v) \ M incident to V(M), then deleting Y = M union {vx: x in C} strictly reduces an edge-minimal counterexample in any edge-hereditary graph class. Combining this criterion with Hall's Marriage Theorem forces Strict Hall Independent-Set Expansion: |N_{H_v}(I)| > |I| for every nonempty independent set I subseteq V(H_v). For general graphs this immediately gives delta(G) >= 5 and leaves only three surviving links at d=5 ({W_4, K_5-e, K_5}) and four at d=6 ({K_{2,2,2}, K_6-2e, K_6-e, K_6}). Specializing to K_4-free graphs (triangle-free links), we prove: (1) every triangle-free link on d <= 8 vertices with delta >= 1 is star-reducible (proved computer-free via R(3,3)=6 and the 2K_2/P_4/C_4 decomposition at d=8), yielding delta(G) >= 9, 8-degeneracy, tw(G) <= 8, and mad(G) < 9; (2) by R(3,4)=9, out of all 170 non-isomorphic triangle-free strict-Hall links on 9 vertices, 166 are star-reducible and exactly four survive: B_9 = C_5[1,2,2,2,2] and three subgraphs obtained by deleting 1 or 2 edges from the opposite K_{2,2} block (and the Petersen graph is likewise non-star-reducible at d=10); (3) across all 132 automorphism orbits (4,106 labeled configurations) of adjacent 9-9 link pairs, 131 orbits (4,090 labeled) admit an exact two-vertex rim-covered reduction, leaving only the unique twisted singleton-glued cluster B_9 bowtie B_9 and forcing Delta(G[V_9]) <= 1; (4) for every vertex u of degree d >= 10, combining Strict Hall Expansion with direct star reducibility on the induced matching of N(u) cap V_9 yields |N(u) cap V_9| <= floor(3(d-1)/4), whence exact discharging with theta = 1/14 establishes Tuza's Conjecture for every K_4-free graph with mad(G) < 67/7 approx 9.5714 (including all 9-regular K_4-free graphs and graphs of arbitrarily large maximum degree). Core graph-theoretic theorems, Hall's Marriage Theorem, Ramsey R(3,3)=6 and R(3,4)=9, the neighbor cap, exact integer discharging, and finite link certificates are formally verified in Lean 4.36.0 (Init-only, -DwarningAsError=true, 0 sorry, 0 native_decide) and cross-checked by an AST-audited zero-float pure-stdlib Python verifier (C01-C09) and 37 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-0A6X7NTV5C944BBB v1 [Combinatorics] 8 Dec 2026

Tuza’s Conjecture for K4-Free Graphs with Maximum
Average Degree Below 67/7 via Matching-Subtracted
Star Reducibility
Lluı́s Eriksson
December 8, 2026
Abstract
Tuza’s Conjecture (1981) asserts that in every finite graph G, the minimum number τ (G)
of edges intersecting all triangles is at most twice the maximum number ν(G) of pairwise edgedisjoint triangles. For sparse graphs of arbitrary maximum degree, the classical benchmarks
are Puleo’s bound mad(G) < 7 (2015) and Botler–Fernandes–Gutiérrez’s treewidth bound
tw(G) ≤ 6 (2021) for general graphs.
We introduce matching-subtracted star reducibility, an elementary local reduction criterion
on the link graph Hv := G[N (v)] of a vertex v: if Hv admits a nonempty matching M and a
vertex set C ⊆ V (Hv ) with |C| ≤ |M | covering all edges of E(Hv )\M incident to V (M ), then
deleting Y := M ∪ {vx : x ∈ C} strictly reduces an edge-minimal counterexample in any edgehereditary graph class. Combining this criterion with Hall’s Marriage Theorem forces every
link graph in a minimal counterexample to satisfy Strict Hall Independent-Set Expansion:
|NHv (I)| > |I| for every nonempty independent set I ⊆ V (Hv ). For general graphs (allowing
K4 ), this immediately forces δ(G) ≥ 5 and leaves only three non-star-reducible links at d = 5
({W4 , K5 − e, K5 }) and four at d = 6 ({K2,2,2 , K6 − 2e, K6 − e, K6 }).
Specializing to K4 -free graphs (where every link Hv is triangle-free), we prove four main
theorems:
1. Minimum Degree and Treewidth Barrier (Theorem 1.2). Every triangle-free
link on d ≤ 8 vertices with δ(H) ≥ 1 is star-reducible (proved self-containedly by hand
via Ramsey’s R(3, 3) = 6 and the 2K2 /P4 /C4 decomposition at d = 8). Hence every
K4 -free edge-minimal counterexample has δ(G) ≥ 9, proving Tuza’s Conjecture for all
8-degenerate K4 -free graphs, all K4 -free graphs of treewidth tw(G) ≤ 8, and all K4 -free
graphs with mad(G) < 9.
2. Exact Classification at d = 9 and Sharpness (Theorem 1.3). By Ramsey’s
theorem R(3, 4) = 9, every triangle-free strict-Hall graph on 9 vertices satisfies α(H) = 4.
Exhaustive classification of all 170 non-isomorphic triangle-free strict-Hall graphs on 9
vertices shows that 166 are star-reducible and exactly four are non-star-reducible: the
balanced blow-up B9 := C5 [1, 2, 2, 2, 2] (16 edges) and its three subgraphs obtained by
deleting 1 or 2 edges from the opposite K2,2 block. At d = 10, the Petersen graph is
likewise triangle-free, strict-Hall, and non-star-reducible.
3. Two-Vertex Cluster Reducibility and Degree-9 Isolation (Theorem 1.4). Across
all 132 automorphism-inequivalent adjacent 9-9 link configurations (4,106 labeled configurations), 131 orbits (4,090 labeled configurations) admit an exact two-vertex rim-covered
reduction; the unique surviving orbit B9 ▷◁ B9 glues two copies of B9 along their unique
singleton parts via a twisted bijection. Consequently, the degree-9 subgraph G[V9 ] of any
K4 -free edge-minimal counterexample satisfies ∆(G[V9 ]) ≤ 1.
4. Star-Expansion Neighbor Cap and mad(G) < 67/7 (Theorems 1.5–1.6). For
every vertex u of degree d ≥ 10 in a K4 -free edge-minimal counterexample, combining
Strict Hall Expansion with direct star reducibility on the induced matching of N (u) ∩ V9
yields |N (u) ∩ V9 | ≤ ⌊3(d − 1)/4⌋. Exact discharging with transfer θ = 1/14 proves
τ (G) ≤ 2ν(G) for every K4 -free graph G with mad(G) < 67
7 ≈ 9.5714 (including every
9-regular K4 -free graph and K4 -free graphs of arbitrarily large maximum degree ∆(G)).

1


All core graph-theoretic theorems, Hall’s Marriage Theorem, Ramsey R(3, 3) = 6 and
R(3, 4) = 9, the neighbor cap, exact integer discharging, and the finite link/pair certificates
are formally verified in Lean 4.36.0 (Init-only, zero sorry, zero native decide) and crosschecked by an independent AST-audited zero-float exact-Q Python verifier, with all source
code and certificates archived in our public companion repository.

1

Introduction

For a finite simple graph G = (V, E), let ν(G) denote the maximum number of pairwise edgedisjoint triangles in G (the triangle packing number ), and let τ (G) denote the minimum number
of edges whose removal leaves G triangle-free (the triangle transversal number ). Since every
triangle requires at least one edge of a transversal and deleting all three edges of a maximum
packing hits every triangle, one trivially has ν(G) ≤ τ (G) ≤ 3ν(G). In 1981, Tuza conjectured
that the upper factor can be tightened to 2:
Tuza’s Conjecture (1981 [8]). For every finite simple graph G, τ (G) ≤ 2ν(G).
Equality holds for disjoint unions of copies of K4 (ν = 1, τ = 2) and K5 (ν = 2, τ = 4). Despite
sustained effort over more than four decades, the conjecture remains open in general—and remains
open even when restricted to K4 -free graphs. Haxell [5] established the first nontrivial universal
66
ν(G) ≈ 2.8696ν(G), and Krivelevich [6] proved the fractional relaxations
constant τ (G) ≤ 23
∗
τ (G) ≤ 2ν (G) and τ ∗ (G) ≤ 2ν(G) as well as Tuza’s Conjecture for graphs containing no K3,3 subdivision. (Recent 2026 preprints have also explored improvements to the universal constant
and bounded-degree regimes; our proofs and verification artifacts are completely self-contained
and independent of all unrefereed preprints.)
A central line of research investigates sparsity thresholds—measured by the maximum average
degree
2|E(H)|
mad(G) := max
,
H⊆G |V (H)|
V (H)̸=∅

degeneracy, or treewidth tw(G)—below which Tuza’s Conjecture holds unconditionally for graphs
of arbitrarily large maximum degree ∆(G). Tuza [8] proved the conjecture for planar graphs (a
topological subclass that satisfies mad(G) < 6, though Tuza’s proof used planarity rather than
average degree alone). Puleo [7] established the first general maximum average degree threshold
mad(G) < 7, while Botler, Fernandes, and Gutiérrez [1] proved the conjecture for all graphs of
treewidth tw(G) ≤ 6 (and triangulations). In general graphs, the K4 -clique obstructions W4 ,
K5 , and K6 already appear at degrees 5 and 6 (Proposition 2.4). When K4 is excluded, however,
no maximum average degree bound above 7 or treewidth bound above 6 had been established
prior to this work.

1.1

Main Results and Proof Architecture

Our point of departure is a five-line local reduction criterion on the link graph Hv := G[N (v)] of
a vertex v (Section 2). By subtracting a matching M ⊆ E(Hv ) from the residual link edges that
must be covered by spokes {vx : x ∈ C}, we obtain a general reducibility engine valid in every
edge-hereditary class:
Theorem 1.1 (Matching-Subtracted Star Reducibility & Strict Hall Expansion). Let G be a finite
simple graph that is an edge-minimal counterexample to Tuza’s Conjecture in an edge-hereditary
class C. For every vertex v ∈ V (G) with d(v) ≥ 1, its link Hv := G[N (v)] satisfies:
(i) δ(Hv ) ≥ 1 (every edge of G lies in a triangle);

2


(ii) Hv is not star-reducible: there is no nonempty matching M ⊆ E(Hv ) and vertex subset
C ⊆ V (Hv ) with |C| ≤ |M | such that every edge uw ∈ E(Hv ) \ M with {u, w} ∩ V (M ) ̸= ∅
satisfies {u, w} ∩ C ̸= ∅;
(iii) ( Strict Hall Independent-Set Expansion) For every nonempty independent set I ⊆ V (Hv ),
|NHv (I)| > |I|. In particular, δ(Hv ) ≥ 2 and α(Hv ) ≤ ⌊(d(v) − 1)/2⌋.
When G is K4 -free, every link graph Hv is triangle-free, so the neighborhood NHv (u) of every
u ∈ V (Hv ) is independent, forcing ∆(Hv ) ≤ α(Hv ) ≤ ⌊(d(v) − 1)/2⌋. Combined with Ramsey’s
numbers R(3, 3) = 6 and R(3, 4) = 9, this yields our first main theorem (Section 3):
Theorem 1.2 (Minimum Degree δ ≥ 9, 8-Degeneracy, and Treewidth ≤ 8). Every triangle-free
graph H on d ≤ 8 vertices with δ(H) ≥ 1 is star-reducible. Consequently, every edge-minimal
counterexample G to Tuza’s Conjecture in any edge-hereditary subclass C of K4 -free graphs (with
no isolated vertices) satisfies δ(G) ≥ 9, and Tuza’s Conjecture holds for every K4 -free graph that
is 8-degenerate, has treewidth tw(G) ≤ 8, or satisfies mad(G) < 9.
The threshold d ≤ 8 is sharp for single-vertex star reducibility. At d = 9, Ramsey’s R(3, 4) = 9
forces α(H) = 4 for every triangle-free strict-Hall graph on 9 vertices, allowing a complete
classification (Section 4):
Theorem 1.3 (Exact d = 9 Classification and Sharpness at d = 9, 10). Let B9 := C5 [1, 2, 2, 2, 2]
be the 9-vertex, 16-edge balanced blow-up of C5 with parts P0 = {0}, P1 = {1, 2}, P2 = {3, 4},
P3 = {5, 6}, P4 = {7, 8}. Out of all 170 non-isomorphic triangle-free strict-Hall graphs on 9
vertices, 166 are star-reducible and exactly four are non-star-reducible:
B9 := { B9 , B9 − e, B9 − 2K2 , B9 − P3 },
obtained from B9 by deleting 0, 1, or 2 edges from the opposite K2,2 block E(P2 , P3 ) (with
16, 15, 14, 14 edges respectively). At d = 10, the Petersen graph is likewise triangle-free, strictHall, and non-star-reducible.
Because only four rigid links survive at d = 9, we classify all adjacent pairs of degree-9
vertices vw ∈ E(G) via an exact two-vertex rim-covered cluster reduction (Section 5):
Theorem 1.4 (Adjacent 9-9 Reducibility and Isolation of V9 ). Across all 132 automorphisminequivalent adjacent 9-9 cluster configurations formed by pairs (Hv , Hw ) ∈ B9 × B9 (4,106 labeled
configurations in total), 131 orbits (4,090 labeled configurations) are two-vertex reducible. The
unique surviving orbit (16 labeled configurations), denoted B9 ▷◁ B9 , occurs when Hv ∼
= Hw ∼
= B9 ,
w occupies the unique singleton part P0 of Hv , v occupies the unique singleton part P0′ of Hw ,
and the common-neighborhood bijection splits P1 across P1′ and P4′ .
Consequently, in every edge-minimal counterexample G to Tuza’s Conjecture in any edgehereditary subclass C of K4 -free graphs, the subgraph G[V9 ] induced by the set V9 := {v ∈ V (G) :
dG (v) = 9} has maximum degree ∆(G[V9 ]) ≤ 1 (a disjoint union of isolated vertices and isolated
edges).
Feeding ∆(G[V9 ]) ≤ 1 back into Theorem 1.1 inside the link Hu of any vertex u of degree
d ≥ 10 gives an exact neighbor cap that tightens discharging from 85/9 ≈ 9.4444 to 67/7 ≈ 9.5714
(Section 6):
Theorem 1.5 (Star-Expansion Degree-9 Neighbor Cap). Let H be any non-star-reducible graph
on d vertices with δ(H) ≥ 1, and let S ⊆ V (H) be any vertex subset such that H[S] has maximum
degree at most 1. Then


3(d − 1)
|S| ≤
.
4
In particular, every vertex u of degree d ≥ 10 in a K4 -free edge-minimal counterexample to
Tuza’s Conjecture has at most ⌊3(d − 1)/4⌋ neighbors of degree 9 (and at most 6 when d = 10).
3


Table 1: Sparsity and structural thresholds for Tuza’s Conjecture (τ (G) ≤ 2ν(G)) across graph
classes. Results for general graphs and for K4 -free graphs are listed separately; tw(G) ≤ k
implies k-degeneracy (hence δ(H) ≤ k in every subgraph H), which is distinct from mad(G) < k.
Reference

Graph Class Established Condition

Max Degree ∆

Tuza (1990) [8]
Krivelevich (1995) [6]
Puleo (2015) [7]
Botler–Fernandes–Gutiérrez (2021) [1]

Planar
General
General
General

Planar (implies mad < 6)
No K3,3 -subdivision
mad(G) < 7
tw(G) ≤ 6

Arbitrary
Arbitrary
Arbitrary
Arbitrary

This work (Thm. 1.2)
This work (Thm. 1.6)

K4 -free
K4 -free

δ ≥ 9, 8-deg., tw(G) ≤ 8, mad < 9
Arbitrary
mad(G) < 67/7 ≈ 9.5714 (∆ ≤ 9 incl.) Arbitrary

Theorem 1.6 (Main Discharging Theorem: mad(G) < 67/7). Every K4 -free finite simple graph
G with mad(G) < 67
7 ≈ 9.5714 satisfies Tuza’s Conjecture τ (G) ≤ 2ν(G). In particular, Tuza’s
Conjecture holds for every K4 -free graph with mad(G) ≤ 9 and for every 9-regular K4 -free graph
(as well as K4 -free graphs of arbitrarily large maximum degree ∆(G) satisfying mad(G) < 67/7).

2

The Local Reduction Engine and Strict Hall Expansion

All reductions in this paper derive from a single universal packing–transversal inequality. Let
T (G) denote the set of triangles of G.
Lemma 2.1 (Master Packing–Transversal Reduction). Let G = (V, E) be a finite simple graph.
Suppose T ⊆ T (G) is a nonempty family of pairwise edge-disjoint triangles (|T | = k ≥ 1) and
Y ⊆ E(G) is an edge subset with |Y | ≤ 2k such that every triangle T ′ ∈ T (G) sharing at least
one edge with some T ∈ T satisfies E(T ′ ) ∩ Y ̸= ∅. Set G′ := G − Y . Then:
(i) ν(G′ ) + k ≤ ν(G),
(ii) τ (G) ≤ |Y | + τ (G′ ),
(iii) |E(G′ )| < |E(G)|, and
(iv) if τ (G′ ) ≤ 2ν(G′ ), then τ (G) ≤ 2ν(G).
Proof. (i) Let P ′ be a maximum edge-disjoint triangle packing in G′ , so |P ′ | = ν(G′ ). Every
T ′ ∈ P ′ is a triangle of G disjoint from Y ; by hypothesis, T ′ cannot share an edge with any T ∈ T .
Thus P ′ ∪ T is an edge-disjoint triangle packing in G of size ν(G′ ) + k, giving ν(G′ ) + k ≤ ν(G).
(ii) Let Y ′ be a minimum triangle transversal of G′ , so |Y ′ | = τ (G′ ). Every triangle of G either
meets Y or survives in G′ and hence meets Y ′ . Thus Y ∪ Y ′ is a triangle transversal of G, so
τ (G) ≤ |Y | + |Y ′ | = |Y | + τ (G′ ). (iii) Since T ̸= ∅, pick T0 ∈ T . Because T0 shares edges with
itself, E(T0 ) ∩ Y ̸= ∅, so Y deletes at least one edge of G. (iv) Combining (i) and (ii) with
|Y | ≤ 2k gives τ (G) ≤ |Y | + τ (G′ ) ≤ 2k + 2ν(G′ ) ≤ 2ν(G).
Lemma 2.2 (Triangle-Free Edge Removal). If an edge e ∈ E(G) belongs to no triangle of G,
then ν(G − e) = ν(G), τ (G − e) = τ (G), and |E(G − e)| < |E(G)|.
Proof. G and G − e have the identical set of triangles T (G) = T (G − e), and any minimum
transversal Y of G remains a transversal of G − e after dropping e (if e ∈ Y ).
Definition 2.3 (Star-Reducible Link). A finite simple graph H is star-reducible if there exist
a nonempty matching M ⊆ E(H) (|M | = k ≥ 1) and a vertex subset C ⊆ V (H) with |C| ≤ k
such that every edge uw ∈ E(H) \ M with {u, w} ∩ V (M ) ̸= ∅ satisfies u ∈ C or w ∈ C.
Proof of Theorem 1.1. Let G be an edge-minimal counterexample to Tuza’s Conjecture in an
edge-hereditary class C, and let v ∈ V (G) with d(v) ≥ 1.
4


(i) If u ∈ N (v) were isolated in Hv = G[N (v)], then edge vu would lie in no triangle of G,
contradicting edge-minimality by Lemma 2.2. Hence δ(Hv ) ≥ 1.
(ii) Suppose toward a contradiction that Hv is star-reducible with matching M ⊆ E(Hv ) (|M | =
k ≥ 1) and vertex cover C ⊆ N (v) (|C| ≤ k). Define

TM := {v, u, w} : uw ∈ M ,
Y := M ∪ { vx : x ∈ C }.
Because M is a matching, the k triangles in TM are pairwise edge-disjoint (sharing only
vertex v), and |Y | = |M | + |C| ≤ 2k. Let T ′ ∈ T (G) be any triangle sharing an edge e with
some T = {v, u, w} ∈ TM :
 If e = uw (base edge), then e ∈ M ⊆ Y , so E(T ′ ) ∩ Y ̸= ∅.
 If e = vu (or symmetrically e = vw), then T ′ = {v, u, z} for some z ∈ N (v) with
uz ∈ E(Hv ). If uz ∈ M , then uz ∈ E(T ′ ) ∩ Y . Otherwise uz ∈ E(Hv ) \ M has endpoint
u ∈ V (M ), so by the star-reducibility cover condition either u ∈ C (giving vu ∈ Y ) or
z ∈ C (giving vz ∈ Y ).

Thus E(T ′ ) ∩ Y ̸= ∅ in every case. Since C is edge-hereditary, G − Y ∈ C satisfies τ (G − Y ) ≤
2ν(G − Y ) by edge-minimality, so Lemma 2.1 yields τ (G) ≤ 2ν(G), a contradiction.
(iii) Suppose toward a contradiction that H := Hv contains a nonempty independent set I ⊆ V (H)
with |NH (I)| ≤ |I|. Choose such a nonempty independent set I of minimum cardinality.
Since δ(H) ≥ 1 and I =
̸ ∅, the neighborhood A := NH (I) is nonempty (|A| ≥ 1). We verify
Hall’s condition from A into I: for every nonempty subset S ⊆ A, let NI (S) := NH (S) ∩ I.
If |NI (S)| < |S|, set I ′ := I \ NI (S). Then I ′ is independent, every neighbor of I ′ in H lies
in A \ S, and
|I ′ | = |I| − |NI (S)| > |I| − |S| ≥ |A| − |S| = |A \ S| ≥ |NH (I ′ )|.
In particular, |I ′ | > |NH (I ′ )| ≥ 0 forces I ′ =
̸ ∅; moreover S ⊆ NH (I) and S ̸= ∅ force
NI (S) ̸= ∅, so |I ′ | < |I|. This contradicts the minimality of |I|.
Therefore |NI (S)| ≥ |S| for all S ⊆ A. By Hall’s Marriage Theorem [3, 4], there exists a
matching M in H saturating A into I, so |M | = |A| ≥ 1 and V (M ) ⊆ A ∪ I. Setting C := A
gives |C| = |M |. Every edge of H incident to I has its other endpoint in NH (I) = C (since
I is independent), and every edge incident to A = C already meets C. Thus (M, C) is a
star-reducibility witness for H, contradicting (ii).
Finally, applying |NH (I)| > |I| to singletons I = {u} gives δ(H) ≥ 2; since I and NH (I) are
disjoint, |I| + (|I| + 1) ≤ d(v), so α(H) ≤ ⌊(d(v) − 1)/2⌋.
Before restricting to K4 -free graphs, we record what Theorem 1.1 already implies for general
graphs (allowing K4 -cliques), which clarifies precisely why K4 -freeness separates the sparse-link
regime from dense clique blocks:
Proposition 2.4 (General-Graph Star-Reducibility for d ≤ 6). Without any K4 -free restriction:
(i) Every graph H on d ≤ 4 vertices with δ(H) ≥ 1 is star-reducible. (For d ≤ 2, Strict Hall
fails; for d = 3, α ≤ 1 forces H = K3 , reduced by M = {(0, 1)}, C = {2}; for d = 4, α ≤ 1
forces H = K4 , reduced by M = {(0, 1), (2, 3)}, C = {0, 2}.) Hence every edge-minimal
counterexample to Tuza’s Conjecture in all finite graphs satisfies δ(G) ≥ 5.
(ii) Among all 34 non-isomorphic graphs on d = 5 vertices, exactly 3 are strict-Hall and nonstar-reducible: W4 = K5 − 2K2 (8 edges), K5 − e (9 edges), and K5 (10 edges). Among all
156 non-isomorphic graphs on d = 6 vertices, exactly 4 are strict-Hall and non-star-reducible:
the octahedron K2,2,2 (12 edges), K6 − 2K2 (13 edges), K6 − e (14 edges), and K6 (15 edges).
Every one of these 7 links contains triangles (hence corresponds to multiple K4 -cliques in
G).
5


Our second reduction lemma lifts Lemma 2.1 to an adjacent pair of vertices in a K4 -free
graph, completely independent of edges outside N [v] ∪ N [w]:
Lemma 2.5 (Two-Vertex Rim-Covered Cluster Reducibility). Let G be a K4 -free finite simple
graph and vw ∈ E(G) be an adjacent pair. Partition N (v) ∪ N (w) into the pairwise disjoint sets
C := N (v) ∩ N (w),

A := N (v) \ ({w} ∪ C),

B := N (w) \ ({v} ∪ C),

and let Hvw be the subgraph of G on {v, w} ∪ C ∪ A ∪ B consisting of vw, all spoke edges
{vx : x ∈ C ∪ A} ∪ {wy : y ∈ C ∪ B}, and all rim edges E(Hv ) ∪ E(Hw ). Call an edge
e ∈ E(Hvw ) a spoke edge if e is incident to v or w, and a rim edge otherwise.
Suppose Hvw admits a nonempty edge-disjoint triangle packing T (|T | = k ≥ 1) and an edge
set Y ⊆ E(Hvw ) with |Y | ≤ 2k such that:
(a) every rim edge of every triangle T ∈ T belongs to Y ;
(b) every triangle T ′ ⊆ Hvw containing v or w that shares a spoke edge with some T ∈ T
satisfies E(T ′ ) ∩ Y ̸= ∅.
Then G is not an edge-minimal counterexample to Tuza’s Conjecture in any edge-hereditary
subclass C of K4 -free graphs.
Proof. Notice first that V (Hvw ) = {v} ⊔ {w} ⊔ C ⊔ A ⊔ B is a pairwise disjoint union inside V (G)
by definition, so Hvw embeds injectively as a subgraph of G; moreover E(G[C]) = ∅ because G
is K4 -free. Let T ′ ∈ T (G) be any triangle of G sharing an edge e with some T ∈ T . If e is a
rim edge, then e ∈ Y by (a), so E(T ′ ) ∩ Y =
̸ ∅ regardless of edges outside Hvw (including any
edges between A and B). If e is a spoke edge, then T ′ contains v or w, so all three vertices of T ′
lie in N [v] or N [w] and all three edges of T ′ lie in Hvw ; hence E(T ′ ) ∩ Y ̸= ∅ by (b). Lemma 2.1
completes the proof.

3

Computer-Free Proof for d ≤ 8 and Minimum Degree δ ≥ 9

In a K4 -free graph G, every link Hv = G[N (v)] is triangle-free. Hence for every u ∈ V (Hv ), the
neighborhood NHv (u) is independent, so Theorem 1.1(iii) yields the two-sided degree squeeze


d(v) − 1
.
(1)
2 ≤ δ(Hv ) ≤ ∆(Hv ) ≤ α(Hv ) ≤
2
We first record the elementary Ramsey bounds R(3, 3) = 6 and R(3, 4) = 9 [2] (also formally
proved in Lean 4 inside StarExpansionCap.lean):
 R(3, 3) = 6: In any triangle-free 6-vertex graph H, pick v0 . If d(v0 ) ≥ 3, then N (v0 ) is an
independent 3-set. Otherwise |V \ N [v0 ]| ≥ 3; any three vertices in V \ N [v0 ] cannot form a
triangle, so two are non-adjacent and together with v0 form an independent 3-set.
 R(3, 4) = 9: In any triangle-free 9-vertex graph H, if ∆(H) ≥ 4 then N (v) contains an
independent 4-set. Otherwise ∆(H) ≤ 3; by handshaking, 9 · 3 = 27 is odd, so some v0 has
d(v0 ) ≤ 2. Then |V \ N [v0 ]| ≥ 6, which by R(3, 3) = 6 contains an independent 3-set I ′ ,
yielding the independent 4-set {v0 } ∪ I ′ .

The proof of Theorem 1.2 below is completely computer-free and directly checkable from
Table 2 (in addition to being independently machine-verified in Lean 4).
Proof of Theorem 1.2. Suppose H is a triangle-free, non-star-reducible graph on d ≤ 8 vertices
with δ(H) ≥ 1. Then H satisfies Strict Hall Expansion and (1). We analyze each d ≤ 8:
 d ≤ 4: By (1), 2 ≤ ⌊(d − 1)/2⌋ ≤ 1, impossible.

6


(a) C5 (d = 5): Star-Reducible

(b) Wagner V8 (d = 8): Star-Reducible
0

0
7

4

1

1
6

2

5
3

3

2
4

M = {(0, 1), (2, 3)} (red), C = {1, 4} (gold), |C| = |M| = 2

M = 4 diagonals (red), V8 − M = C8 bipartite, C = {0, 2, 4, 6}

(c) B9 = C5[1, 2, 2, 2, 2] (d = 9): Non-Star-Reducible

(d) Petersen Graph (d = 10): Non-Star-Reducible
0

0

7

5

2
4

8

1
9

1

6

8
5

7

4
6

3

3

Singleton P0 = {0} (red); deleting 0, 1, 2 dashed edges yields all 4 d = 9 links

2

3-regular, triangle-free, Strict-Hall, τvc(E(V(M)) ∖ M) ≥ |M| + 1

Figure 1: Star-reducibility across triangle-free links. (a) C5 (d = 5) reduces via M =
{(0, 1), (2, 3)} and C = {1, 4}. (b) Wagner’s Möbius ladder V8 (d = 8) reduces via its four main
diagonals M , leaving the bipartite cycle C8 covered by its four even vertices. (c) At the sharp
threshold d = 9, B9 = C5 [1, 2, 2, 2, 2] is non-star-reducible; deleting 0, 1, or 2 edges from the
dashed K2,2 block P2 × P3 produces all four non-star-reducible d = 9 links. (d) At d = 10, the
Petersen graph is likewise non-star-reducible.
 d = 5: By (1), 2 ≤ δ(H) ≤ ∆(H) ≤ 2, so H is 2-regular and triangle-free on 5 vertices,
forcing H ∼
= C5 . Taking M = {(0, 1), (2, 3)} and C = {1, 4} covers all remaining edges
{(1, 2), (3, 4), (4, 0)} with |C| = |M | = 2 (Figure 1a).
 d = 6: By (1), α(H) ≤ ⌊5/2⌋ = 2, contradicting R(3, 3) = 6.
 d = 7: By (1), 2 ≤ δ(H) ≤ ∆(H) ≤ α(H) ≤ 3. If ∆(H) = 2, then H is 2-regular and trianglefree on 7 vertices, forcing H ∼
= C7 , which is star-reducible via M = {(0, 1), (2, 3), (4, 5)}
and C = {1, 3, 6}. Otherwise ∆(H) = 3; pick v0 of degree 3, set I := N (v0 ) = {1, 2, 3}
(independent) and R := V (H)\({v0 }∪I) = {4, 5, 6}. Since α(H) ≤ 3, H[R] cannot be edgeless
(else {v0 } ∪ R is an independent 4-set) and cannot be a triangle, so H[R] ∈ {K2 ∪ K1 , P3 }.
Every u ∈ I has 1 or 2 neighbors in R, forming an independent set of H[R], and every r ∈ R
has 2 ≤ dR (r) + |NI (r)| ≤ 3.

(a) H[R] ∼
= P3 (edges 45, 56): The nonempty independent subsets of R are {4}, {5}, {6},
{4, 6}. Since dR (5) = 2, we have |NI (5)| ≤ 1. If |NI (5)| = 0, then NR (I) ⊆ {4, 6}, giving
|NH (I)| = |{v0 } ∪ NR (I)| ≤ 3 = |I| and violating Strict Hall. Thus |NI (5)| = 1; by
symmetry set NI (5) = {1} (so NR (1) = {5}). Vertices 2, 3 ∈ I must each attach into
7


{4, 6}, and since dR (4) = dR (6) = 1, both 4 and 6 require at least one neighbor in {2, 3}.
Up to permuting {2, 3} and {4, 6}, the pair (NR (2), NR (3)) is ({4}, {6}) (m = 8: L7,3 ),
({4}, {4, 6}) (m = 9: L7,4 ), or ({4, 6}, {4, 6}) (m = 10: L7,6 ).
(b) H[R] ∼
= K2 ∪ K1 (edge 45, isolated 6): The nonempty independent subsets of R are
{4}, {5}, {6}, {4, 6}, {5, 6}. Since dR (6) = 0, we have |NI (6)| ∈ {2, 3}, and both 4, 5
need 1 or 2 neighbors in I with NI (4) ∩ NI (5) = ∅. If |NI (6)| = 3, then up to symmetry
(|NI (4)|, |NI (5)|) is (1, 1) (m = 9: L7,5 ) or (2, 1) (m = 10: L7,6 ). If |NI (6)| = 2 (say
NI (6) = {1, 2}), then 3 ∈ I sees one of {4, 5} (say 4); vertex 5 needs at least one neighbor
in {1, 2} (say 1), leaving NR (2) ∈ {{6}, {4, 6}, {5, 6}}, which yield L7,2 (m = 8), L7,4
(m = 9), and L7,5 (m = 9), respectively.
Thus the only triangle-free strict-Hall graphs on 7 vertices are the 6 graphs L7,1 , . . . , L7,6 in
Table 2, every one of which has an explicit star-reducibility witness (M, C) listed there!
 d = 8: By (1), 2 ≤ δ(H) ≤ ∆(H) ≤ α(H) ≤ 3. If ∆(H) = 2, then H is 2-regular and
triangle-free on 8 vertices (C8 or C4 ∪ C4 ), giving α(H) = 4 > 3, impossible. Thus ∆(H) = 3.
Pick v0 of degree 3, set I := N (v0 ) = {1, 2, 3} and R := V (H) \ ({v0 } ∪ I) = {4, 5, 6, 7}.
Because α(H) ≤ 3, H[R] is triangle-free with α(H[R]) ≤ 2 (else {v0 } plus an independent
3-set in R gives α(H) ≥ 4). The only triangle-free 4-vertex graphs with α ≤ 2 are C4 , P4 ,
and 2K2 :

(a) H[R] ∼
= C4P(4 − 5 − 6 − 7 − 4): Every r ∈ R has dR (r) = 2, so |NI (r)| ≤ 1, hence
e(I, R) := u∈I |NR (u)| ≤ 4. Moreover, for each opposite independent pair {4, 6} and
{5, 7}, at most one vertex of I can be non-adjacent to both (else α(H) ≥ 4), forcing
|NI (4) ∪ NI (6)| ≥ 2 and |NI (5) ∪ NI (7)| ≥ 2. Since |NI (r)| ≤ 1 for every r ∈ R, we must
have |NI (r)| = 1 for all r ∈ R, so e(I, R) = 4. With |I| = 3, one vertex of I (say 1) has
|NR (1)| = 2, and because NR (1) is independent in C4 , NR (1) must be an opposite pair
(say {4, 6}). Then NI (4) = NI (6) = {1}, so |NI (4) ∪ NI (6)| = 1 < 2 and {2, 3, 4, 6} is an
independent 4-set, contradiction. Hence H[R] ∼
= C4 yields no graph with α(H) ≤ 3.
∼
(b) H[R] = P4 (4 − 5 − 6 − 7): Here dR (4) = dR (7) = 1 (so |NI (4)|, |NI (7)| ∈ {1, 2}) and
dR (5) = dR (6) = 2 (so |NI (5)|, |NI (6)| ≤ 1). The independent pairs in R are {4, 6},
{5, 7}, and {4, 7}; each must satisfy |NI (a) ∪ NI (b)| ≥ 2 (else α(H) ≥ 4), and every u ∈ I
with |NR (u)| = 2 must attach to one of these three pairs. Since e(I, R) ≤ 6:
– If e(I, R) = 6: each u ∈ I has |NR (u)| = 2. Because |NI (5)|, |NI (6)| ≤ 1 and
|NI (4)|, |NI (7)| ≤ 2, the unique degree-valid realization sets (NR (1), NR (2), NR (3)) =
({4, 6}, {5, 7}, {4, 7}), which is the 3-regular Wagner Möbius ladder V8 (m = 12).
– If e(I, R) = 5: we must realize one vertex of I with |NR (u)| = 1 and two with
|NR (u)| = 2 while respecting all degree and independent-pair bounds. Removing a
single edge incident to 5 or 6 from V8 (e.g., dropping (1, 6) to give ({4}, {5, 7}, {4, 7}))
satisfies all constraints and yields uniquely V8 − e (m = 11).
– If e(I, R) = 4: two vertices of I have |NR (u)| = 1 and one has |NR (u)| = 2. Combining
|NH (I)| ≥ 4 (so |NR (I)| ≥ 3) with |NI (a) ∪ NI (b)| ≥ 2 for each independent pair
{4, 6}, {5, 7}, {4, 7} forces (up to reversing the path 4-5-6-7) (NR (1), NR (2), NR (3)) =
({4, 7}, {4}, {5}), which yields V8 − 2e (m = 10). (For e(I, R) = 3, three total
incidences into R cannot simultaneously satisfy |NI (4) ∪ NI (6)| ≥ 2 and |NI (5) ∪
NI (7)| ≥ 2.)
(c) H[R] ∼
= 2K2 (edges 45, 67): Every r ∈ R has dR (r) = 1, so |NI (r)| ∈ {1, 2} and
4 ≤ e(I, R) ≤ 6. Moreover, each of the four independent cross-pairs {a, b} ∈ {4, 5}×{6, 7}
requires |NI (a) ∪ NI (b)| ≥ 2. Viewing NR (u) (|NR (u)| = 2) as edges in the K2,2 between
{4, 5} and {6, 7}:
– If e(I, R) = 6: three edges in K2,2 with degree ∈ {1, 2} at all 4 vertices form a path
8


Table 2: Complete catalog of all 10 non-isomorphic triangle-free Strict-Hall links on d ≤ 8 vertices
(1 at d = 5, 0 at d = 6, 6 at d = 7, 3 at d = 8), each with an explicit minimal star-reducibility
witness (M, C) satisfying |C| = |M |.
Link

d m Edges

Star-Reducibility Witness (M ; C)

C5
L7,1 = C7
L7,2
L7,3
L7,4
L7,5
L7,6
V8
V8 − e
V8 − 2e

5
7
7
7
7
7
7
8
8
8

M = {(01), (23)}; C = {1, 4}
M = {(01), (23), (45)}; C = {1, 3, 6}
M = {(25), (36)}; C = {2, 5}
M = {(06), (12)}; C = {0, 3}
M = {(01), (23), (45)}; C = {1, 3, 6}
M = {(01), (23), (45)}; C = {0, 2, 6}
M = {(01), (25), (36)}; C = {0, 2, 4}
M = {(04), (15), (26), (37)}; C = {0, 2, 4, 6}
M = {(01), (26), (37)}; C = {0, 4, 5}
M = {(01), (26), (47)}; C = {0, 3, 5}

5
7
8
8
9
9
10
12
11
10

(01)(12)(23)(34)(40)
(01)(12)(23)(34)(45)(56)(60)
(01)(04)(12)(23)(25)(36)(45)(56)
(01)(05)(06)(12)(23)(34)(36)(45)
(01)(03)(06)(12)(14)(23)(35)(45)(46)
(01)(03)(04)(12)(23)(24)(36)(45)(56)
(01)(05)(06)(12)(14)(23)(25)(34)(36)(45)
C8 ∪ {(04), (15), (26), (37)}
(01)(02)(03)(14)(15)(24)(26)(35)(37)(47)(56)
(01)(02)(04)(13)(15)(23)(26)(37)(47)(56)

P4 in K2,2 (say {4, 6}, {4, 7}, {5, 7}), which has m = 3 + 2 + 6 = 11 edges and is
isomorphic to V8 − e (in fact R is the 2K2 opposite a degree-3 vertex of V8 − e)!
– If e(I, R) = 5: two vertices of I have degree 2 into R and one has degree 1; to satisfy
|NI (a) ∪ NI (b)| ≥ 2 for all four cross-pairs with all |NI (r)| ≥ 1, the two K2,2 edges
must be disjoint (say {4, 6} and {5, 7}) and the third vertex connects to one endpoint
(say {4}), giving m = 3 + 2 + 5 = 10 edges, isomorphic to V8 − 2e!
– If e(I, R) = 4: |NI (r)| = 1 for all r ∈ R; then one vertex of I connects to a cross-pair
{4, 6}, so |NI (4) ∪ NI (6)| = 1 < 2, giving an independent 4-set!
Hence the only triangle-free strict-Hall graphs on 8 vertices are the three classical (3, 4)Ramsey graphs {V8 , V8 − e, V8 − 2e}, all three of which are star-reducible (Table 2). Notably,
for Wagner’s Möbius ladder V8 = C8 + {(0, 4), (1, 5), (2, 6), (3, 7)}, taking M to be the four
main diagonals leaves V8 − M = C8 bipartite, so its four even vertices {0, 2, 4, 6} form a cover
of size 4 = |M | (Figure 1b).
Therefore no vertex of degree 1 ≤ d(v) ≤ 8 can appear in a K4 -free edge-minimal counterexample
G (isolated vertices are deleted without changing ν or τ ). Hence δ(G) ≥ 9. Since every nonempty
subgraph of an 8-degenerate graph—and in particular every graph of treewidth ≤ 8, or with
mad(G) < 9—contains a vertex of degree at most 8, Tuza’s Conjecture holds for all such K4 -free
graphs by induction on |V (G)| + |E(G)|.

4

Exact Classification at d = 9 and Sharpness Obstructions

Proof of Theorem 1.3. Let H be any triangle-free graph on 9 vertices satisfying Strict Hall
Expansion (in particular, every non-star-reducible triangle-free graph on 9 vertices with δ(H) ≥ 1
satisfies Strict Hall Expansion by Theorem 1.1(iii)). By (1), 2 ≤ δ(H) ≤ ∆(H) ≤ α(H) ≤ 4. On
the other hand, by Ramsey’s theorem R(3, 4) = 9, every triangle-free graph on 9 vertices has
α(H) ≥ 4. Hence α(H) = 4 holds for all triangle-free strict-Hall graphs on 9 vertices, so every
such graph contains an independent set I of size 4.
Set K := V (H) \ I, so |K| = 5. Then H[K] is triangle-free and nonempty (if E(H[K]) = ∅,
then K would be an independent 5-set, contradicting α(H) = 4). Out of the 210 − 1 = 1,023
nonempty labeled graphs on 5 vertices, exactly 387 are triangle-free, partitioning into exactly
13 isomorphism classes (exhaustively certified in Lean 4 and in Python certificate C05). Up to
isomorphism of H, we may identify K = {0, 1, 2, 3, 4} with one of these 13 canonical graphs and
label I = {5, 6, 7, 8}.
For each x ∈ I, its neighborhood NH (x) ⊆ K must be an independent set in H[K] of
cardinality 2 ≤ |NH (x)| ≤ 4. Moreover, Strict Hall Expansion on I forces |NH (I)| > |I| = 4,

9


S
whence x∈I NH (x) = K, and every vertex u ∈ K must satisfy 2 ≤ dK (u) + |{x ∈ I : u ∈
NH (x)}| ≤ 4. Ordering I so that the four neighborhoods are lexicographically non-decreasing
yields exactly 14,442 candidate tuples across all 13 canonical K5 graphs, of which exactly 4,011
satisfy the union and degree constraints.
We classify all 4,011 valid configurations by explicit certificate verification (Section 7 and
companion repository):
 692 configurations fail Strict Hall Expansion (certified by an explicit independent set S with
|N (S)| ≤ |S|);
 3,308 configurations are star-reducible (certified by an explicit matching M and cover C with
|C| ≤ |M |);
 the remaining 11 configurations (representing 4 isomorphism classes) are each explicitly
isomorphic to one of the four graphs in B9 = {B9 , B9 − e, B9 − 2K2 , B9 − P3 }.

Deduplicating the 3,319 strict-Hall configurations up to isomorphism yields all 170 non-isomorphic
triangle-free strict-Hall links on 9 vertices (166 star-reducible and 4 non-star-reducible).
To confirm sharpness, exhaustive matching enumeration (verified in both Lean 4 kernel and
pure-stdlib Python certificate C06) certifies that every H ∈ B9 , as well as the Petersen graph
on d = 10 vertices (Figure 1c–d), is triangle-free, satisfies Strict Hall Expansion, and satisfies
τvc (EH (V (M )) \ M ) ≥ |M | + 1 for every nonempty matching M ⊆ E(H).
Remark 4.1 (Structure of B9 ). In canonical coordinates P0 = {0}, P1 = {1, 2}, P2 = {3, 4},
P3 = {5, 6}, P4 = {7, 8}, the base 12-edge graph B9base contains all edges between (P0 , P1 ),
(P0 , P4 ), (P1 , P2 ), and (P3 , P4 ). The four graphs of B9 add to B9base the following subsets of
P2 × P3 = {(3, 5), (3, 6), (4, 5), (4, 6)}:
Graph

m Edges added in P2 × P3 Deg. seq. |Aut| Vertex 0 orbit

B9 = C5 [1, 2, 2, 2, 2]
B9 − e
B9 − 2K2
B9 − P3

16 {(3, 5), (3, 6), (4, 5), (4, 6)}
(34 , 45 )
15
{(3, 5), (3, 6), (4, 5)}
(36 , 43 )
14
{(3, 5), (4, 6)}
(38 , 41 )
14
{(3, 5), (3, 6)}
(21 , 36 , 42 )

32
8
16
16

Unique singleton {0}
{0}
Unique deg-4 {0}
{0}

Deleting any 3 edges from P2 × P3 immediately restores star-reducibility (or breaks Strict Hall).
Thus B9 is a tight hereditary island inside B9 .

5

Two-Vertex 9-9 Reducibility and Isolation of V9

Proof of Theorem 1.4. Let G be a K4 -free edge-minimal counterexample to Tuza’s Conjecture,
and let vw ∈ E(G) be an edge with dG (v) = dG (w) = 9. By Theorems 1.1 and 1.3, there exist
∼
∼
graph isomorphisms φv : Hv −
→ Li and φw : Hw −
→ Lj for some Li , Lj ∈ B9 (by symmetry of
the edge vw, assume 0 ≤ i ≤ j ≤ 3). Let pw := φv (w) ∈ V (Li ) and pv := φw (v) ∈ V (Lj ).
Because NHv (w) = NG (v) ∩ NG (w) = NHw (v), the degrees match:
s := dLi (pw ) = |NG (v) ∩ NG (w)| = dLj (pv ) ∈ {2, 3, 4}.
∼

→ NLi (pw ), uniquely determining the
Moreover, φv ◦ φ−1
w restricts to a bijection π : NLj (pv ) −
∼
2-vertex cluster Hvw = H(i, j, pw , pv , π) of Lemma 2.5 on 2 + s + (8 − s) + (8 − s) = 18 − s
vertices.
Enumerating all 10 unordered pairs 0 ≤ i ≤ j ≤ 3, all degree-matching endpoint pairs
(pw , pv ) ∈ {0, . . . , 8}2 , and all s! permutations π gives exactly 4,106 labeled cluster configurations,
partitioning under Aut(Li ) × Aut(Lj ) into exactly 132 automorphism orbits (Table 3).
For 131 of the 132 orbits, we exhibit an explicit two-vertex rim-covered reduction witness
(T , Y ) satisfying hypotheses (a)–(b) of Lemma 2.5 with |T | ≥ 1 and |Y | ≤ 2|T | (representative
10


(a) Unique Surviving 9-9 Cluster B9 ⋈ B9
A ≅ K2, 2
a0

a1

C = N(v) ∩ N(w)

c0

c1

(b) Star-Expansion Cap Inside Hu (d ≥ 10)

B ≅ K2, 2

S = N(u) ∩ V9 (induced max degree ≤ 1, |S| = 2m + i)

b0

b1
Matching M (m edges; dark ∈ I) Isolated (i vertices ⊆ I)

v

w

a2

c2

b2

C = V(Hu) ∖ S (|C| = d − |S|)

a3

c3

Covers all E(Hu) ∖ M touching V(M) ⇒ |C| ≥ m + 1
b3

(|S| − m ≤ d −2 1 ) + (|S| + m ≤ d − 1) ⟹ |N9(u)| ≤ ⌊ 3(d4− 1) ⌋
1 of 132 orbits (16/4,106 raw); twisted {c0, c1} ↔ {c0, c2} forces Δ(G[V9]) ≤ 1

Figure 2: (a) The unique surviving adjacent 9-9 cluster B9 ▷◁ B9 (14 vertices, 41 edges):
v and w occupy the unique singleton parts P0 , P0′ of each other’s B9 link, with the twisted
common-neighborhood bijection splitting P1 = {c0 , c1 } across P1′ = {c0 , c2 } and P4′ = {c1 , c3 }.
(b) Inside the link Hu of any vertex u of degree d ≥ 10, the subset S = N (u) ∩ V9 induces a
matching M (m edges) plus i isolated vertices; adding Strict Hall on I (|S| − m ≤ (d − 1)/2) to
non-star-reducibility on (M, V (Hu ) \ S) (|S| + m ≤ d − 1) yields |N9 (u)| ≤ ⌊3(d − 1)/4⌋.
witnesses for all 10 unordered link pairs are displayed explicitly in Appendix A, and all 131
orbit witnesses are archived in our companion repository and independently verified without
floating point in Lean 4 and Python certificate C07). Transporting these 131 orbit witnesses
across Aut(Li ) × Aut(Lj ) independently certifies 4,090 of the 4,106 labeled configurations.
The only surviving orbit consists of 16 labeled configurations, all with i = j = 0 (L0 = B9 ),
pw = pv = 0 (the unique singleton part P0 = {0} of B9 ), and the 16 twisted bijections π of
the 4-element common neighborhood C = P1 ∪ P4 that map P1′ to one vertex of P1 and one
vertex of P4 (whereas the 8 untwisted bijections preserving {P1 , P4 } reduce via the explicit
|T | = 7, |Y | = 14 witness in Table 5). On this unique 14-vertex, 41-edge cluster B9 ▷◁ B9
(Figure 2a), exact MILP optimization confirms max(2|T | − |Y |) = −1, proving sharpness of
two-vertex reducibility.
Finally, suppose v ∈ V9 had two distinct neighbors w1 , w2 ∈ V9 . By the classification above,
∼
both w1 and w2 must map under φv : Hv −
→ B9 to the unique singleton vertex 0 ∈ V (B9 ),
contradicting injectivity of φv . Thus every v ∈ V9 has at most one neighbor in V9 , i.e.,
∆(G[V9 ]) ≤ 1.

6

The Star-Expansion Neighbor Cap and Discharging to 67/7

Proof of Theorem 1.5. Let H be a non-star-reducible graph on d vertices with δ(H) ≥ 1, and
let S ⊆ V (H) satisfy ∆(H[S]) ≤ 1. Then H[S] is the disjoint union of a matching M of size
m := |M | ≥ 0 and i ≥ 0 isolated vertices, so |S| = 2m + i (Figure 2b).
Bound 1 (Strict Hall on an independent set). Choosing one endpoint from each edge of
M together with all i isolated vertices of H[S] produces an independent set I ⊆ S ⊆ V (H) of
cardinality |I| = m + i = |S| − m. By Theorem 1.1(iii) (trivially if I = ∅),
|S| − m = |I| ≤

11

d−1
.
2

(2)


Table 3: Complete census of two-vertex rim-covered reducibility across all 10 unordered pairs of
B9 links (132 automorphism orbits; 4,106 raw labeled configurations).
Hv

Hw

B9
B9
B9
B9
B9 − e
B9 − e
B9 − e
B9 − 2K2
B9 − 2K2
B9 − P3

B9
B9 − e
B9 − 2K2
B 9 − P3
B9 − e
B9 − 2K2
B 9 − P3
B9 − 2K2
B 9 − P3
B 9 − P3

Orbits Red.

Orbits Surv.

Raw Red.

Raw Surv.

10
15
8
9
27
14
16
10
10
12

1
0
0
0
0
0
0
0
0
0

680
504
312
384
432
360
360
408
336
314

16
0
0
0
0
0
0
0
0
0

131 / 132

1

4,090 / 4,106

16

Total

(a) Exact Discharging Lower Bound (θ = 1/14)
Threshold 67
≈ 9.5714
7

Guaranteed final charge c * (d)

17

(b) mad(G) Thresholds by Graph Class

Planar (Tuza 1990)
[planar subclass]

1)
Final charge c * (d) (θ = 14

planar (< 6)

16
General (Puleo 2015)
[all graphs]

15
14

< 7 (general)

K4-free 1-vtx
(This work, Thm. 1.2)

13
12

< 9 (K4-free)

K4-free 2-vtx
(Naive θ = 1/18)

< 85/9 ≈ 9.44

K4-free Full
(This work, Thm. 1.6)

< 67/7 ≈ 9.57

11
Tight pinch: c * (9) = c * (10) = 67
7

10

9

10

11

12

13

14

15

16

17

18

0

Vertex degree d(v)

2

4

6

8

10

12

Maximum Average Degree Bound mad(G)
Separately, treewidth: tw ≤ 6 for general graphs (BFG 2021) vs. tw ≤ 8 for K4-free graphs (Thm. 1.2).

Figure 3: (a) Final vertex charge c∗ (d) at transfer θ = 1/14: both d = 9 and d = 10 meet tightly
at 67/7 ≈ 9.5714, while every d ≥ 11 maintains a strict positive surplus. (b) Sparsity thresholds
mad(G) across graph classes (explicitly separating planar, general, and K4 -free results).
Bound 2 (Direct Star Reducibility on M ). Suppose m ≥ 1. Because M is the entire edge
set of H[S], every edge xy ∈ E(H) \ M that has at least one endpoint in V (M ) ⊆ S must have
its other endpoint outside S, i.e., in C := V (H) \ S. Hence C covers all edges of E(H) \ M
incident to V (M ). Since H is not star-reducible and M is nonempty, we must have |C| ≥ |M | + 1,
that is,
d − |S| ≥ m + 1 ⇐⇒ |S| + m ≤ d − 1.
(3)
Combining the bounds. If m ≥ 1, adding (2) and (3) eliminates m and yields
2|S| ≤

d−1
3(d − 1)
+ (d − 1) =
=⇒ 4|S| ≤ 3(d − 1).
2
2

If m = 0, then (2) alone gives 2|S| ≤ d − 1, so 4|S| ≤ 2(d − 1) ≤ 3(d − 1). Taking integer floors
gives |S| ≤ ⌊3(d − 1)/4⌋.
For any vertex u of degree d ≥ 10 in a K4 -free edge-minimal counterexample G, setting
H := Hu and S := NG (u) ∩ V9 (which satisfies ∆(Hu [S]) ≤ ∆(G[V9 ]) ≤ 1 by Theorem 1.4) gives
|NG (u) ∩ V9 | ≤ ⌊3(d − 1)/4⌋; in particular, at d = 10 this yields |NG (u) ∩ V9 | ≤ ⌊27/4⌋ = 6.

12


Proof of Theorem 1.6. Suppose for contradiction that there exists a K4 -free graph G with
mad(G) < 67/7 violating Tuza’s Conjecture, and choose G minimizing |V (G)| + |E(G)|. Because
both K4 -freeness and mad(G) < 67/7 are hereditary under deleting vertices and edges, G is a
nonempty K4 -free edge-minimal counterexample with no isolated vertices, so Theorems 1.2, 1.4,
and 1.5 apply:
(1) dG (v) ≥ 9 for every v ∈ V (G);
(2) every v ∈ V9 has at most 1 neighbor in V9 , hence at least 8 neighbors in V≥10 := V (G) \ V9 ;
(3) every u ∈ V≥10 of degree d = dG (u) ≥ 10 has d9 (u) := |NG (u) ∩ V9 | ≤ ⌊3(d − 1)/4⌋.
Assign each vertex v ∈ V (G) initial charge ch0 (v) := dG (v). Apply the single discharging
rule:
1
Every vertex u ∈ V≥10 sends charge θ := 14
along each edge incident to a neighbor
v ∈ V9 .

Since
charge is only
P
P transferred across edges between V≥10 and V9 , total charge is conserved:
(v)
=
ch
1
v∈V
v∈V dG (v) = 2|E(G)|. We bound the final charge ch1 (v) of every vertex
(Figure 3a):
1
 If dG (v) = 9, then v sends 0 and receives 14
from at least 8 neighbors in V≥10 , so

ch1 (v) ≥ 9 + 8 ·

1
4
67
= 9+ =
.
14
7
7

 If dG (u) = 10, then d9 (u) ≤ ⌊27/4⌋ = 6, so

ch1 (u) ≥ 10 − 6 ·

1
3
67
= 10 − =
.
14
7
7

 If d = dG (u) ≥ 11, then d9 (u) ≤ 3(d−1)
, so
4

ch1 (u) ≥ d −

53d + 3
586
536
67
3(d − 1)
=
≥
>
=
.
56
56
56
56
7

Summing over all n = |V (G)| ≥ 1 vertices yields
2|E(G)|
1 X
67
=
ch1 (v) ≥
,
|V (G)|
n
7
v∈V (G)

contradicting mad(G) < 67/7.

7

Formal Verification in Lean 4.36.0 and Independent Zero-Float
Audit

All Lean 4.36.0 proofs, certificate tables, the AST-audited pure-stdlib Python verifier (verify zero float.py),
the complete 131-orbit witness database (JSON file tuza k4free witnesses.json), and the
37-test adversarial pytest suite are publicly archived at https://github.com/lluiseriksson/
tuza-k4free-mad-67-7.
1. Substantive Lean 4.36.0 Formalization (Init-only, -DwarningAsError=true, zero
sorry, zero native decide). Every abstract theorem is formalized for arbitrary finite simple
graphs SGraph n on Fin n using constructive definitions of ν(G) and τ (G) with complete
universal optimality proofs (Table 4). All built modules are audited by AuditAxioms.lean,
confirming strictly clean standard axioms with zero sorryAx, zero Lean.ofReduceBool, and
zero Lean.trustCompiler.
13


Table 4: Summary of the Lean 4.36.0 formalization (Init-only, zero sorry, zero native decide)
and independent zero-float Python verification.
Artifact / Module

Scope

Verified Content & Axiom Status

Constructive ν(G), τ (G) specs; Master Reduction
(Lem. 2.1); Triangle-Free Edge Removal (Lem. 2.2); Star
Reducibility (Thm. 1.1); Two-Vertex Cluster Reducibility (Lem. 2.5). Axioms: standard only.
StarExpansionCap.lean General graphs
Link lifting; Halmos–Vaughan Hall’s Marriage Theorem; Strict Hall Expansion (Thm. 1.1(iii)); Ramsey
R(3, 3) = 6 & R(3, 4) = 9; Neighbor P
Cap 4|S| ≤
3(d − 1) (Thm. 1.5); Integer Discharging 7 d(v) ≥ 67n
(Thm. 1.6). Axioms: standard only.
LinkCertsD7, D8a/b, D9* Kernel certs
Pure kernel (by decide, axiom [propext] only) verification of all 48 d = 7 configs, all 390 d = 8 configs, and
12/13 canonical d = 9 blocks (k = 1 . . . 12).
verify zero float.py
Full finite census AST-audited zero-float pure-stdlib verification (C01–C09)
of 100% of d ≤ 9 (all 13 blocks, 4,011 configs), sharpness
of B9 & Petersen, all 131 orbit witnesses and 4,090/4,106
raw 9-9 pairs, plus 37/37 pytest.
Basic.lean

General graphs

2. Independent AST-Audited Zero-Float Exact-Q Verifier and Adversarial Test
Suite. The pure-stdlib Python verifier (verify zero float.py) self-audits its own AST
for zero floating-point literals, zero true divisions, and zero numerical library imports, and
independently reproduces certificates C01–C09 covering 100% of the finite classifications (all
d ≤ 6, d = 7, d = 8, all 13 K5 blocks and 4,011 d = 9 configs, sharpness of B9 and Petersen,
all 131 orbit witnesses and 4,090/4,106 raw 9-9 configurations, exact-Q discharging to 67/7,
and 120 adversarial random K4 -free stress tests with 0 counterexamples), accompanied by a
37-test adversarial pytest suite (37/37 passing).

8

Concluding Remarks and Open Frontier

Our proof pinpoints three concrete avenues for further progress on Tuza’s Conjecture:
1. Eliminating the Unique Survivor B9 ▷◁ B9 . If a 3-vertex cluster reduction eliminates
the single surviving 9-9 pair B9 ▷◁ B9 , then V9 becomes an independent set (∆(G[V9 ]) = 0).
In that event, every v ∈ V9 has 9 neighbors in V≥10 , and every u ∈ V≥10 has N (u) ∩ V9
independent in Hu , so |N (u) ∩ V9 | ≤ ⌊(d(u) − 1)/2⌋ by Theorem 1.1(iii) (in particular,
1
9
≤ 4 when d = 10). Discharging with transfer θ = 13
then yields 9 + 13
= 126
13 at d = 9,
126
25d+1
4
d−1
276
126
10 − 13 = 13 at d = 10, and d − 26 = 26 ≥ 26 > 13 for all d ≥ 11, immediately
upgrading Theorem 1.6 to mad(G) < 126
13 ≈ 9.6923.
2. Classification at d = 10. Extending Theorem 1.3 to d = 10 (where the Petersen graph
already survives single-vertex star reducibility) would open the door to breaking mad(G) < 10
via two-vertex 9-10 and 10-10 reductions.
3. General Graphs with K4 -Cliques. By Proposition 2.4, only three general links survive
star reducibility at d = 5 and four at d = 6. Combining matching-subtracted star reducibility
with Puleo-style K4 -block reductions is a natural route toward raising the general mad(G) < 7
barrier.

14


A

Representative Two-Vertex 9-9 Reduction Witnesses

To make the two-vertex rim-covered reductions of Theorem 1.4 directly checkable from the
manuscript, Table 5 lists an explicit verified witness (T , Y ) for one representative orbit in
each of the 10 unordered pairs (Li , Lj ) ∈ B9 × B9 (including the untwisted singleton gluing
(B9 , B9 ) with pw = pv = 0 and π = (0, 1, 2, 3), contrasting directly with the unique twisted
survivor B9 ▷◁ B9 ). Vertex labels follow the canonical cluster indexing of Lemma 2.5: 0 = v,
1 = w, {2, . . . , 2 + s − 1} = C = N (v) ∩ N (w) ordered by sorted labels of NLi (pw ), followed by
A = N (v) \ N [w] and B = N (w) \ N [v] in increasing canonical B9 label order. Every witness
satisfies |T | ≥ 1, |Y | = 2|T |, pairwise edge-disjointness of T , rim-edge inclusion in Y , and
spoke-triangle blocking in Hvw .
Table 5: Explicit two-vertex rim-covered reduction witnesses (T , Y ) across all 10 unordered pairs
of B9 links (representative orbit per pair; all 131 orbit witnesses are archived in the companion
repository).
Pair

|T |, |Y | Triangle Packing T

(pw , pv )

π

(B9 , B9 )

(0, 0)

(0, 1, 2, 3)

7, 14

(0, 1, 3), (0, 2, 7), (0, 5, 8), (0, 6, 9),
(1, 2, 10), (1, 4, 12), (1, 11, 13)

(B9 , B9 −e)

(3, 0)

(0, 1, 2, 3)

6, 12

(B9 , B9 −2K2 )

(0, 0)

(0, 1, 2, 3)

7, 14

(0, 1, 4), (0, 5, 8), (0, 6, 9), (1, 2, 10),
(1, 3, 11), (1, 5, 13)
(0, 1, 5), (0, 2, 7), (0, 4, 8), (0, 6, 9),
(1, 3, 10), (1, 4, 12), (1, 11, 13)

(B9 , B9 −P3 )

(1, 1)

(0, 1, 2)

5, 10

(B9 −e, B9 −e)

(3, 3)

(0, 3, 2, 1)

6, 12

(B9 −e, B9 −2K2 )

(4, 3)

(0, 1, 2)

6, 12

(B9 −e, B9 −P3 )

(4, 1)

(0, 1, 2)

5, 10

(B9 −2K2 , B9 −2K2 )

(0, 0)

(0, 1, 2, 3)

7, 14

(B9 −2K2 , B9 −P3 )

(3, 1)

(0, 1, 2)

6, 12

(B9 −P3 , B9 −P3 )

(5, 1)

(1, 2, 0)

5, 10

(0, 1, 2), (0, 3, 5), (0, 6, 9), (0, 7, 8),
(1, 4, 10)
(0, 1, 4), (0, 3, 7), (0, 5, 9), (0, 6, 8),
(1, 3, 13), (1, 10, 12)
(0, 1, 2), (0, 3, 5), (0, 4, 6), (1, 3, 10),
(1, 4, 13), (1, 11, 12)
(0, 1, 2), (0, 4, 9), (0, 5, 8), (0, 6, 7),
(1, 4, 10)
(0, 1, 3), (0, 2, 6), (0, 4, 9), (0, 5, 8),
(1, 2, 10), (1, 4, 12), (1, 5, 13)
(0, 1, 3), (0, 2, 6), (0, 4, 8), (0, 7, 9),
(1, 2, 14), (1, 4, 10)
(0, 1, 3), (0, 4, 9), (0, 5, 6), (0, 7, 8),
(1, 2, 10)

Edge Cut Y
(0, 2), (0, 3), (0, 8), (0, 9), (1, 4), (1, 5),
(1, 10), (1, 11), (2, 7), (2, 10), (4, 12), (5, 8),
(6, 9), (11, 13)
(0, 4), (0, 5), (0, 6), (1, 2), (1, 3), (1, 12),
(1, 13), (2, 10), (3, 11), (5, 8), (5, 13), (6, 9)
(0, 2), (0, 3), (0, 8), (0, 9), (1, 4), (1, 5),
(1, 10), (1, 11), (2, 7), (3, 10), (4, 8), (4, 12),
(6, 9), (11, 13)
(0, 2), (0, 4), (0, 6), (0, 7), (1, 2), (1, 3), (3, 5),
(4, 10), (6, 9), (7, 8)
(0, 2), (0, 4), (0, 5), (0, 6), (1, 3), (1, 4),
(1, 10), (3, 7), (3, 13), (5, 9), (6, 8), (10, 12)
(0, 4), (0, 5), (0, 6), (1, 2), (1, 3), (1, 13),
(1, 14), (3, 5), (3, 10), (4, 6), (4, 13), (11, 12)
(0, 4), (0, 5), (0, 6), (0, 7), (1, 2), (1, 3), (4, 9),
(4, 10), (5, 8), (6, 7)
(0, 4), (0, 5), (0, 6), (0, 7), (1, 2), (1, 3),
(1, 12), (1, 13), (2, 6), (2, 10), (4, 9), (4, 12),
(5, 8), (5, 13)
(0, 4), (0, 5), (0, 6), (0, 7), (1, 2), (1, 3),
(1, 14), (2, 6), (2, 14), (4, 8), (4, 10), (7, 9)
(0, 2), (0, 3), (0, 5), (0, 8), (1, 3), (1, 4),
(2, 10), (4, 9), (5, 6), (7, 8)

References
[1] F. Botler, C. G. Fernandes, and J. Gutiérrez, On Tuza’s conjecture for triangulations and
graphs with small treewidth, Discrete Mathematics 344 (2021), 112281.
[2] R. E. Greenwood and A. M. Gleason, Combinatorial relations and chromatic graphs, Canadian
Journal of Mathematics 7 (1955), 1–7.
[3] P. Hall, On representatives of subsets, Journal of the London Mathematical Society 10 (1935),
26–30.
[4] P. R. Halmos and H. E. Vaughan, The marriage problem, American Journal of Mathematics
72 (1950), 214–215.
[5] P. E. Haxell, Packing and covering triangles in graphs, Discrete Mathematics 195 (1999),
251–254.
[6] M. Krivelevich, On a conjecture of Tuza about packing and covering of triangles, Discrete
Mathematics 142 (1995), 281–286.
[7] G. J. Puleo, Tuza’s conjecture for graphs with maximum average degree less than 7, European
Journal of Combinatorics 49 (2015), 134–152.
[8] Zs. Tuza, A conjecture on triangles of graphs, Graphs and Combinatorics 6 (1990), 373–380.
15
