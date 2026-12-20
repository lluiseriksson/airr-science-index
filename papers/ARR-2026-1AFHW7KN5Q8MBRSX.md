# A 14-Vertex Fano Biplane Disproof of Teschner's Bondage-Number Conjecture, Girth-Driven Bondage Phase Transition, and Minimum-Order Bipartite Uniqueness

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1AFHW7KN5Q8MBRSX/](https://airr.science/papers/ARR-2026-1AFHW7KN5Q8MBRSX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1AFHW7KN5Q8MBRSX/ARR-2026-1AFHW7KN5Q8MBRSX-v1.pdf](https://airr.science/papers/ARR-2026-1AFHW7KN5Q8MBRSX/ARR-2026-1AFHW7KN5Q8MBRSX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1AFHW7KN5Q8MBRSX` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Graph Theory
- **Keywords:** Bondage number, Teschner conjecture, Fano biplane, Heawood graph, Domination number, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.80/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261afhw7kn5q8mbrsx.v1](https://n2t.net/ark:/77985/a1arr20261afhw7kn5q8mbrsx.v1)

## How to Cite

> Lluis Eriksson (2026). A 14-Vertex Fano Biplane Disproof of Teschner's Bondage-Number Conjecture, Girth-Driven Bondage Phase Transition, and Minimum-Order Bipartite Uniqueness. AIRR.SCIENCE, ARR-2026-1AFHW7KN5Q8MBRSX (v1). https://airr.science/papers/ARR-2026-1AFHW7KN5Q8MBRSX/

```bibtex
@article{arr_2026_1afhw7kn5q8mbrsx,
  author  = {Lluis Eriksson},
  title   = {{A 14-Vertex Fano Biplane Disproof of Teschner's Bondage-Number Conjecture, Girth-Driven Bondage Phase Transition, and Minimum-Order Bipartite Uniqueness}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1AFHW7KN5Q8MBRSX (v1)},
  url     = {https://airr.science/papers/ARR-2026-1AFHW7KN5Q8MBRSX/},
}
```

## Abstract

The bondage number b(G) of a nonempty finite simple graph G is the minimum number of edges whose deletion strictly increases the domination number γ(G). Following the refutation of Fink--Jacobson--Kinch--Roberts's Δ(G)+1 conjecture, Ulrich Teschner conjectured in 1995 that every graph satisfies b(G) ≤ 3/2Δ(G). In September 2026, Yavari (arXiv:2609.04257) disproved Teschner's conjecture via an 18-vertex cubic bipartite graph with Δ=3, γ=6, and b=5 = 5/3Δ. We establish four structural and extremal theorems that sharpen this refutation to exact minimum order, world-record ratio, and degree-5 validity, backed by an unconditional zero-import Lean~4.36.0 kernel proof: Sharp girth-4 vs.\ girth- ≥ 6 phase transition (Theorem~ For every 3-regular bipartite graph H on v+v vertices (v ≥ 7) and its bipartite complement G_H:= K_(v,v) ∖ E(H) (degree Δ = v-3), we prove γ(G_H)=4 unconditionally, b(G_H) ≤ Δ + 2 whenever H contains a 4-cycle (sharp at v=8 even with a single C₄), and exact vertex-deletion bondage b(G_H-x)=3 (hence b(G_H) ≤ Δ + 3) whenever H is C₄-free. Furthermore, any cut E' of size ≤ v-1 destroying all 4-dominating sets of a C₄-free G_H must satisfy 3 ≤ M_A, M_B ≤ v-4 and max(M_A, M_B) ≥ v-11 (for v ≥ 13). 14-vertex Fano biplane disproof and Lean~4.36.0 certification (Theorem~ The incidence graph G₇:= K_(7,7) ∖ Heawood of the Fano biplane (n=14, |E|=28, Δ=4, γ=4) satisfies \[ b(G_7) = 7 = 2\Delta(G_7) - 1 = \frac{7}{4}\Delta(G_7) > 6 = \frac{3}{2}\Delta(G_7), \] simultaneously beating Yavari's record in order (14 < 18), domination number (4 < 6), integer excess (+1 vs.\ +0.5), and ratio (1.75 > 1.667), while attaining Hartnell--Rall's universal upper bound 2Δ-1. We certify γ(G₇)=4 and b(G₇)=7 end-to-end inside Lean~4.36.0 with zero external imports and zero sorry. First degree-5 counterexample and exact Δ+3 rigidity (Theorem~ The 16-vertex graph G₈:= K_(8,8) ∖ BipCirc(8;{0,1,3}) (Δ=5, γ=4) satisfies b(G₈) = 8 = 8/5Δ > 7.5, giving the first counterexample at Δ=5, while a single-swap C₄ perturbation yields exact b=7=Δ+2. Exact MaxSAT/CEGAR certifies b(G_H) = Δ+3 across v ∈ {7,8,9,10,11} (including the Pappus complement). Minimum order n=14 and bipartite uniqueness (Theorem~ Combining a universal γ ≤ 2 barrier (b(G) ≤ Δ+1), an analytic Hartnell--Rall distance-2 elimination of all unbalanced bipartitions and all Δ ∉ {3,4,5} on n ≤ 14, and an exhaustive pure-stdlib classification of all 66 surviving unlabeled bipartite graphs, we prove that no bipartite graph on n ≤ 13 vertices violates Teschner's bound and that G₇ is the unique minimum-order bipartite counterexample.

## Full Text

AIRR.SCIENCE · ARR-2026-1AFHW7KN5Q8MBRSX v1 [math.CO] 2026-12-06

A 14-Vertex Fano Biplane Disproof of Teschner’s
Bondage-Number Conjecture, Girth-Driven Bondage
Phase Transition, and Minimum-Order Bipartite
Uniqueness
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026
Abstract
The bondage number b(G) of a nonempty finite simple graph G is the minimum number of
edges whose deletion strictly increases the domination number γ(G). Following the refutation
of Fink–Jacobson–Kinch–Roberts’s ∆(G) + 1 conjecture, Ulrich Teschner conjectured in 1995
that every graph satisfies b(G) ≤ 32 ∆(G). In September 2026, Yavari (arXiv:2609.04257)
disproved Teschner’s conjecture via an 18-vertex cubic bipartite graph with ∆ = 3, γ = 6,
and b = 5 = 35 ∆.
We establish four structural and extremal theorems that sharpen this refutation to exact
minimum order, world-record ratio, and degree-5 validity, backed by an unconditional zeroimport Lean 4.36.0 kernel proof:
1. Sharp girth-4 vs. girth-≥ 6 phase transition (Theorem 2.2): For every 3-regular
bipartite graph H on v + v vertices (v ≥ 7) and its bipartite complement GH :=
Kv,v \ E(H) (degree ∆ = v − 3), we prove γ(GH ) = 4 unconditionally, b(GH ) ≤ ∆ + 2
whenever H contains a 4-cycle (sharp at v = 8 even with a single C4 ), and exact
vertex-deletion bondage b(GH − x) = 3 (hence b(GH ) ≤ ∆ + 3) whenever H is C4 -free.
Furthermore, any cut E ′ of size ≤ v − 1 destroying all 4-dominating sets of a C4 -free
GH must satisfy 3 ≤ MA , MB ≤ v − 4 and max(MA , MB ) ≥ v − 11 (for v ≥ 13).
2. 14-vertex Fano biplane disproof and Lean 4.36.0 certification (Theorem 3.1):
The incidence graph G7 := K7,7 \ Heawood of the Fano biplane (n = 14, |E| = 28, ∆ = 4,
γ = 4) satisfies
b(G7 ) = 7 = 2∆(G7 ) − 1 =

3
7
∆(G7 ) > 6 = ∆(G7 ),
4
2

simultaneously beating Yavari’s record in order (14 < 18), domination number (4 < 6),
integer excess (+1 vs. +0.5), and ratio (1.75 > 1.667), while attaining Hartnell–Rall’s
universal upper bound 2∆ − 1. We certify γ(G7 ) = 4 and b(G7 ) = 7 end-to-end inside
Lean 4.36.0 with zero external imports and zero sorry.
3. First degree-5 counterexample and exact ∆ + 3 rigidity (Theorem 4.1): The
16-vertex graph G8 := K8,8 \ BipCirc(8; {0, 1, 3}) (∆ = 5, γ = 4) satisfies b(G8 ) = 8 =
8
5 ∆ > 7.5, giving the first counterexample at ∆ = 5, while a single-swap C4 perturbation
yields exact b = 7 = ∆ + 2. Exact MaxSAT/CEGAR certifies b(GH ) = ∆ + 3 across
v ∈ {7, 8, 9, 10, 11} (including the Pappus complement).
4. Minimum order n = 14 and bipartite uniqueness (Theorem 5.2): Combining a
universal γ ≤ 2 barrier (b(G) ≤ ∆ + 1), an analytic Hartnell–Rall distance-2 elimination
of all unbalanced bipartitions and all ∆ ∈
/ {3, 4, 5} on n ≤ 14, and an exhaustive
pure-stdlib classification of all 66 surviving unlabeled bipartite graphs, we prove that no
bipartite graph on n ≤ 13 vertices violates Teschner’s bound and that G7 is the unique
minimum-order bipartite counterexample.

1


1

Introduction and Main Results

Let G = (V, E) be a finite simple graph with maximum degree ∆(G) and minimum degree δ(G).
A subset D ⊆ V is a dominating set if every vertex in V \ D has at least one neighbor in D, and
the domination number γ(G) is the minimum cardinality of a dominating set. Introduced by
Fink, Jacobson, Kinch, and Roberts [1], the bondage number b(G) of a nonempty graph G is the
minimum cardinality of an edge subset E ′ ⊆ E(G) such that γ(G − E ′ ) > γ(G).
Fink et al. [1] originally conjectured that b(G) ≤ ∆(G) + 1 for every nonempty graph G.
Teschner [3] and Hartnell–Rall [2] independently disproved this conjecture by proving that the
Cartesian product Km □Km (m ≥ 3) satisfies b(Km □Km ) = 3(m − 1) = 32 ∆(Km □Km ). On the
upper-bound side, Hartnell and Rall [2] proved the universal distance-2 inequality
b(G) ≤ deg(u) + deg(v) − 1

for all u, v ∈ V (G) with 1 ≤ dG (u, v) ≤ 2,

(1)

which immediately yields b(G) ≤ 2∆(G) − 1 for every graph G with at least one edge. Bridging
∆ + 1 and 2∆ − 1, Teschner [4, 5] proposed the following conjecture, highlighted as a central open
problem in Xu’s comprehensive survey [6]:
Conjecture 1.1 (Teschner, 1995). Every nonempty finite simple graph G satisfies b(G) ≤ 32 ∆(G).
For more than three decades, Conjecture 1.1 resisted all attempts at proof or refutation. In
September 2026, Yavari [7] broke the deadlock by constructing a connected cubic bipartite graph
on 18 vertices with ∆ = 3, γ = 6, and b = 5 = 35 ∆ > 4.5, thereby disproving Conjecture 1.1.
Yavari’s breakthrough immediately raises four foundational questions:
1. What is the structural mechanism driving b(G) > 23 ∆(G), and why does it fail or succeed
on dense regular bipartite graphs?
2. Can the ratio b(G)/∆(G) exceed 53 , and can a counterexample simultaneously attain
Hartnell–Rall’s universal ceiling b(G) = 2∆(G) − 1?
3. Do counterexamples exist at higher maximum degrees (∆ ≥ 4)?
4. What is the minimum order of a counterexample to Teschner’s conjecture, and is the
minimum-order graph unique?
We resolve all four questions for bipartite graphs through the bipartite-complement construction GH := Kv,v \ E(H), where H is a 3-regular bipartite graph on A ⊔ B (|A| = |B| = v ≥ 7).
Table 1 compares Yavari’s cubic counterexample with our 14-vertex Fano biplane graph G7 and
16-vertex degree-5 graph G8 .
Table 1: Comparison of known counterexamples to Teschner’s conjecture b(G) ≤ 32 ∆(G).
n

|E|

∆

γ

b(G)

Yavari [7]
18
G7 = K7,7 \ Heawood
14
G8 = K8,8 \ BipCirc(8; {0, 1, 3}) 16

27
28
40

3
4
5

6
4
4

5
7
8

Graph G

b(G)/∆

Remarks

5/3 ≈ 1.667
First disproof (∆ = 3)
7/4 = 1.750 Unique min. bip.; 2∆−1; Lean 4
8/5 = 1.600
First ∆ = 5 disproof

Overview of main results. Section 2 proves Theorem 2.2: for any 3-regular bipartite graph
H on v + v vertices (v ≥ 7), GH = Kv,v \ E(H) has γ(GH ) = 4 and exhibits a sharp girth phase
transition between b(GH ) ≤ ∆ + 2 (when g(H) = 4) and b(GH − x) = 3, b(GH ) ≤ ∆ + 3 (when
g(H) ≥ 6), together with universal star-survival, saturation, and quadratic convexity lower-bound
barriers. Section 3 proves Theorem 3.1 (b(G7 ) = 7 = 2∆−1) and details its end-to-end zero-import
Lean 4.36.0 kernel certification. Section 4 establishes Theorem 4.1 (b(G8 ) = 8, sharpness of
2


b ≤ ∆ + 2 via a single-C4 witness, and exact b(GH ) = ∆ + 3 across v ∈ {7, 8, 9, 10, 11}). Section 5
proves Theorem 5.2: n = 14 is the exact minimum order among all bipartite graphs and G7 is
the unique bipartite counterexample of order 14. Section 6 presents a 38-vertex ∆ = 10 Paley
candidate with ∆ + b(G − x) = 16 > 15 and three concrete open problems.

2

Bipartite-Complement Domination and the Sharp Girth Dichotomy

Throughout this section, let H be a 3-regular bipartite graph with bipartition A ⊔ B, |A| = |B| =
v ≥ 7, and define its bipartite complement
GH := Kv,v \ E(H),
so GH is (v − 3)-regular on n = 2v vertices with ∆(GH ) = v − 3 ≥ 4. For any edge deletion
set E ′ ⊆ E(GH ) and any vertex x ∈ A ⊔ B, let M (x) := NH (x) ⊔ NE ′ (x) denote the set of
non-neighbors of x in the opposite part of GH − E ′ , and set dA (a) := degE ′ (a), dB (b) := degE ′ (b),
MA := maxa∈A dA (a), and MB := maxb∈B dB (b).
Lemma 2.1 (Non-neighborhood domination criterion). A subset D = DA ⊔ DB (DA ⊆ A,
DB ⊆ B) dominates GH − E ′ if and only if
\

M (a) ⊆ DB

\

and

a∈DA

M (b) ⊆ DA ,

(2)

b∈DB

with the convention that an empty intersection equals the entire opposite part (B or A, respectively).
Proof. A vertex b ∈ B \ DB fails to be dominated by D in GH − E ′ if and only if ab ∈
/ E(GH − E ′ )
T
for every a ∈ DA , which is equivalent to b ∈ a∈DA M (a). By symmetry between A and B, the
second inclusion characterizes domination of A \ DA .
Theorem 2.2 (Universal domination and sharp girth-4 vs. girth-≥ 6 phase transition). Let H
be any 3-regular bipartite graph on A ⊔ B with |A| = |B| = v ≥ 7, and let GH = Kv,v \ E(H)
(∆ = v − 3 ≥ 4).
(a) Universal domination number: γ(GH ) = 4.
(b) Sharp girth-4 ceiling: If H contains a 4-cycle (g(H) = 4), then
3
b(GH ) ≤ ∆(GH ) + 2 = v − 1 ≤ ∆(GH ).
2
In particular, no C4 -containing cubic bipartite graph H on v ≥ 7 yields a Teschner counterexample GH .
(c) Girth-≥ 6 exact vertex-deletion law: If H is C4 -free (g(H) ≥ 6), then GH is 4domination-vertex-critical (γ(GH − x) = 3 for all x ∈ V ) and satisfies
b(GH − x) = 3

for every x ∈ V (GH ),

hence b(GH ) ≤ ∆(GH ) + 3 = v.

(d) Universal lower-bound barriers for C4 -free H: Suppose H is C4 -free and E ′ ⊆ E(GH )
has |E ′ | ≤ v − 1 and γ(GH − E ′ ) > 4. Then:
(i) Star-survival barrier: MA ≥ 3 and MB ≥ 3;
(ii) Saturation barrier: MA ≤ v − 4 and MB ≤ v − 4;
(iii) Quadratic convexity barrier: if v ≥ 13, then max(MA , MB ) ≥ v − 11.
3


Proof. Proof of (a). Let D = DA ⊔ DB have |D| = 3. If (|DA |, |DB |) = (3, 0), then A \ DA ̸= ∅
(as v ≥ 7 > 3) is undominated. If (|DA |, |DB |) = (2, 1) with DB = {b}, then by Lemma 2.1 we
require NH (b) ⊆ DA , contradicting |NH (b)| = 3 > 2 = |DA |. By symmetry, (1, 2) and (0, 3) also
fail, so γ(GH ) ≥ 4.
For γ(GH ) ≤ 4: if H is C4 -free, fix any a ∈ A and set S(a) := {a} ∪ NH (a) (|S(a)| = 4). Since
H is C4 -free, every a′ ∈ A \ {a} satisfies |NH (a′ ) ∩ NH (a)| ≤ 1, so a′ has at least 2 neighbors
in NH (a) within GH ; meanwhile a dominates B \ NH (a), so S(a) dominates GH . If instead
H contains a 4-cycle a1 b1 a2 b2 a1 , then at most 3 · 2 − 1 = 5 vertices a′ ∈ A \ {a1 } share an
H-neighbor with a1 (since a2 shares at least two H-neighbors with a1 ). Because v − 1 ≥ 6 > 5,
there exists a3 ∈ A with NH (a1 ) ∩ NH (a3 ) = ∅. Symmetrically, there exist b3 , b4 ∈ B with
NH (b3 ) ∩ NH (b4 ) = ∅. By Lemma 2.1, {a1 , a3 , b3 , b4 } dominates GH . Hence γ(GH ) = 4.
Proof of (b). Suppose H contains a 4-cycle a1 − b1 − a2 − b2 − a1 . Since H is 3-regular, b1 has a
unique third H-neighbor u1 ∈ A \ {a1 , a2 }, so NH (b1 ) = {a1 , a2 , u1 }. Consider the vertex-deleted
graph GH − u1 on A′ ⊔ B, where A′ = A \ {u1 } (|A′ | = v − 1 ≥ 6). Let D = DA ⊔ DB be any
3-element dominating set of GH − u1 . Exactly as in (a), (3, 0), (0, 3), and (1, 2) are impossible
(since |A′ | ≥ 6, |B| ≥ 7, and every a ∈ A′ still has |NH (a)| = 3 > 2). Thus (|DA |, |DB |) = (2, 1),
say DB = {b}. For b to dominate A′ \ DA , we must have NH (b) \ {u1 } ⊆ DA , which forces
|NH (b) \ {u1 }| ≤ 2, hence u1 ∈ NH (b) (i.e., b ∈ NH (u1 )) and DA = NH (b) \ {u1 }. Therefore the
only candidate 3-element dominating sets of GH − u1 are the three triples
Du1 (b) := {b} ∪ (NH (b) \ {u1 }),

b ∈ NH (u1 ) = {b1 , b′ , b′′ }.

(3)

However, for b = b1 we have Du1 (b1 ) = {b1 , a1 , a2 }. Because b2 ∈ B \ {b1 } is H-adjacent to
both a1 and a2 , b2 has no edges to {a1 , a2 } in GH − u1 and is undominated by Du1 (b1 ). Hence
GH − u1 has at most two 3-element dominating sets, namely Du1 (b′ ) and Du1 (b′′ ). For each
b ∈ {b′ , b′′ } such that Du1 (b) dominates GH − u1 , choose any vertex xb ∈ A′ \ NH (b) (which
exists as |A′ \ NH (b)| = v − 3 ≥ 4) and delete the single edge eb = xb b ∈ E(GH − u1 ), leaving xb
undominated by Du1 (b). Deleting all ∆ = v − 3 edges incident to u1 together with these ≤ 2 edges
produces E ′ with |E ′ | ≤ ∆ + 2. In GH − E ′ , u1 is isolated (so must belong to every dominating
set) and GH − u1 − (E ′ \ E(u1 )) has no 3-dominating set; hence γ(GH − E ′ ) ≥ 5 > 4. Finally,
∆ + 2 ≤ 23 ∆ holds for all ∆ ≥ 4.
Proof of (c). Assume H is C4 -free and fix any x ∈ V (GH ); by symmetry let x ∈ A with
NH (x) = {b1 , b2 , b3 }. By the argument of (b), the only candidate 3-element dominating sets
of GH − x are the three triples Dx (bi ) = {bi , ui , vi } where NH (bi ) \ {x} = {ui , vi } (i = 1, 2, 3).
Because H is C4 -free, the three pairs {u1 , v1 }, {u2 , v2 }, {u3 , v3 } are pairwise disjoint, and for
each i, NH (ui ) ∩ NH (vi ) = {bi }, so every b ∈ B \ {bi } is adjacent in GH − x to at least one of
ui , vi . Thus all three triples Dx (b1 ), Dx (b2 ), Dx (b3 ) dominate GH − x, proving γ(GH − x) = 3.
To prove b(GH − x) ≥ 3, suppose for contradiction that a 2-edge set F ⊆ E(GH − x) destroys
all three triples Dx (b1 ), Dx (b2 ), Dx (b3 ). For each i ∈ {1, 2, 3}, Dx (bi ) fails to dominate GH − x − F
if and only if either:
(I) F contains an edge (a′ , bi ) with a′ ∈ A \ ({x} ∪ {ui , vi }) (leaving a′ undominated);
(II) F contains the unique GH -edge between {ui , vi } and some b′ ∈ (NH (ui ) ∪ NH (vi )) \ {bi }
(note that b′ ∈
/ {b1 , b2 , b3 } since NH (bj ) = {x, uj , vj } is disjoint from {ui , vi } for j ̸= i); or
(III) F = {(ui , b′ ), (vi , b′ )} for some b′ ∈ B \ ({bi } ∪ NH (ui ) ∪ NH (vi )).
If some triple, say Dx (b3 ), is killed via (III), then both edges of F have A-endpoints in {u3 , v3 }
(disjoint from {u1 , v1 } and {u2 , v2 }) and share the same B-endpoint b′ . Thus F cannot kill Dx (b1 )
or Dx (b2 ) via (II) or (III), so it must kill both via (I), forcing b′ = b1 and b′ = b2 , impossible.
Otherwise, all three triples are killed via single edges of types (I) or (II). Since |F | = 2 < 3, some
single edge e = (a, b) ∈ F must kill two distinct triples Dx (bi ) and Dx (bj ). Yet every type-(I) edge
4


for Dx (bi ) has b = bi , whereas every type-(II) edge for Dx (bi ) has a ∈ {ui , vi } and b ∈
/ {b1 , b2 , b3 };
since bi ̸= bj and {ui , vi } ∩ {uj , vj } = ∅, the sets of single-edge killers of Dx (b1 ), Dx (b2 ), Dx (b3 )
are pairwise disjoint, a contradiction. Hence b(GH − x) ≥ 3. Deleting one type-(I) edge (ai , bi )
for each i = 1, 2, 3 destroys all three triples, so b(GH − x) = 3, and combining those 3 edges with
the ∆ edges at x gives b(GH ) ≤ ∆ + 3 = v.
Proof of (d). Let H be C4 -free and E ′ ⊆ E(GH ) satisfy |E ′ | ≤ v − 1 and γ(GH − E ′ ) > 4.
(i) Star-survival barrier: Suppose for contradiction that MA ≤ 2, and partition A = A0 ⊔A1 ⊔A2
where Ak := {a ∈ A : dA (a) = k}. Since |A0 |+|A1 |+|A2 | = v and |A1 |+2|A2 | = |E ′ | ≤ v−1,
subtracting yields
|A0 | = v − |E ′ | + |A2 | ≥ 1 + |A2 |.
For each a ∈ A0 , consider the A-star S(a) = {a} ∪ NH (a) of size 4. Because dA (a) = 0, a
still dominates every b ∈ B \ NH (a) in GH − E ′ . For S(a) to fail to dominate GH − E ′ ,
some vertex a′ ∈ A \ {a} must lose all of its GH -edges to NH (a). Because H is C4 -free,
|NH (a′ ) ∩ NH (a)| ≤ 1, so a′ has at least 2 edges in GH to NH (a). Since dA (a′ ) ≤ MA ≤ 2,
we must have a′ ∈ A2 and NE ′ (a′ ) ⊆ NH (a) with |NE ′ (a′ )| = 2. Because H is C4 -free, the
2-element set NE ′ (a′ ) ⊆ B has at most one common H-neighbor in A, so each a′ ∈ A2 can
kill at most one star S(a) (a ∈ A0 ). Hence at most |A2 | stars among {S(a) : a ∈ A0 } are
killed, contradicting |A0 | ≥ 1 + |A2 |. Thus MA ≥ 3, and by A ↔ B symmetry MB ≥ 3.
(ii) Saturation barrier: If MA = v − 3 = ∆, pick x ∈ A with dA (x) = v − 3. Then E ′′ :=
E ′ \ E(x) ⊆ E(GH − x) has |E ′′ | ≤ (v − 1) − (v − 3) = 2 < 3 = b(GH − x) by (c). Thus
GH − x − E ′′ retains a 3-dominating set D3 , and D3 ∪ {x} is a 4-dominating set of GH − E ′ ,
contradiction. Symmetrically MB ≤ v − 4.
(iii) Quadratic convexity
barrier: Assume v ≥ 13 and max(MA , MB ) ≤ v − 12. Call an unordered

pair {a1 , a2 } ∈ A2 bad if M (a1 ) ∩ M (a2 ) ̸= ∅. Every bad pair is witnessed by at least one
b ∈ B belonging to M (a1 ) ∩ M (a2 ), and each b ∈ B has |M (b)| = 3 + dB (b), so the number
of bad pairs in A is at most
X
b∈B

Using
gives

3 + dB (b)
2

b∈B dB (b)

P

2

b∈B

=

2 ≤M

3 + dB (b)
2

!

X

!

X
b∈B

B

5
1
1X
5
3 + dB (b) + dB (b)2 = 3v + |E ′ | +
dB (b)2 .
2
2
2
2 b∈B


′
′
b∈B dB (b) = MB |E |, |E | ≤ v − 1, and MB ≤ v − 12, doubling

P

v
≤ 6v + 5(v − 1) + (v − 12)(v − 1) = v − 2v + 7 < v(v − 1) = 2
2

!

2

for all v ≥ 8 (and v ≥ 13 ensures v − 12 ≥ 1). Hence there exists a good pair {a1 , a2 } ⊂ A
with M (a1 ) ∩ M (a2 ) = ∅. By the identical calculation with MA ≤ v − 12, there exists a
good pair {b1 , b2 } ⊂ B with M (b1 ) ∩ M (b2 ) = ∅. By Lemma 2.1, {a1 , a2 , b1 , b2 } dominates
GH − E ′ , contradiction.

3

The 14-Vertex Fano Biplane Disproof and Lean 4.36.0 Certification

Let H7 be the Heawood graph (the incidence graph of the Fano plane P G(2, 2)) realized on A = Z7
and B = Z7 via the Singer difference set S = {0, 1, 3} ⊂ Z7 : a ∈ A is adjacent in H7 to b ∈ B
iff (b − a) mod 7 ∈ {0, 1, 3}. Because every nonzero residue in Z7 has a unique representation as
s1 − s2 (s1 , s2 ∈ S), H7 is 3-regular and C4 -free (girth 6). Its bipartite complement
G7 := K7,7 \ E(H7 )
5


is the incidence graph of the Fano biplane (the unique symmetric 2-(7, 4, 2) design): a ∈ A is
adjacent to b ∈ B iff (b − a) mod 7 ∈ {2, 4, 5, 6}. Thus G7 is 4-regular, bipartite, n = 14, |E| = 28,
and 2-arc-transitive with | Aut(G7 )| = 336 (PGL(3, 2) ⋊ Z2 ).
Theorem 3.1 (14-vertex Fano biplane disproof of Teschner’s conjecture). The 14-vertex Fano
biplane incidence graph G7 satisfies γ(G7 ) = 4 and
7
3
b(G7 ) = 7 = 2∆(G7 ) − 1 = ∆(G7 ) > 6 = ∆(G7 ).
4
2
Consequently, Conjecture 1.1 fails already at order 14, degree 4, and domination number 4, with
Hartnell–Rall’s universal ceiling 2∆ − 1 attained with equality.
Proof. By Theorem 2.2(a,c), γ(G7 ) = 4 and b(G7 ) ≤ ∆ + 3 = 7. Explicitly, deleting the 7-edge
set
(7)
Ecut := {(0, 2), (0, 4), (0, 5), (0, 6), (1, 0), (2, 1), (4, 3)} ⊂ E(G7 )
(4)
isolates a = 0 and kills each of the three triples D0 (0B ) = {0B , 4A , 6A }, D0 (1B ) = {1B , 1A , 5A },
and D0 (3B ) = {3B , 2A , 3A } of G7 − 0A , leaving no4-dominating set (verified exhaustively over
all 98 size-4 dominating sets of G7 and over all 17
4 = 2,380 nondecreasing 4-tuples of V (G7 ) in
Lean 4.36.0).
For the lower bound b(G7 ) ≥ 7, let E ′ ⊆ E(G7 ) be any edge set with |E ′ | ≤ 6. By
Theorem 2.2(d)(i) and (d)(ii), if MA ≤ 2 then an A-star dominates G7 − E ′ , while if MA = 4
then b(G7 − x) = 3 leaves a surviving triple plus x. The only remaining case is MA = 3: some
vertex a∗ ∈ A has dA (a∗ ) = 3, hence a unique surviving edge (a∗ , b∗ ) ∈ E(G7 ) \ E ′ .
Consider the explicit automorphisms of G7 preserving A and B:
• cyclic translations τk (a) = (a + k) mod 7, τk (b) = (b + k) mod 7 (k ∈ Z7 );
• the order-3 stabilizer map µ(a) = 2a mod 7, µ(b) = (2b + 1) mod 7, fixing a = 0 and cycling
NG7 (0) via (2 5 4)(6);
• the involution π fixing a = 0 with πA = (1 5)(2 3) and πB = (2 6)(4 5), swapping b = 6 ↔ 2.
Composing τ−a∗ with an element of {id, µ, µ2 , π} maps (a∗ , b∗ ) to (0, 2) while preserving G7 . Thus,
without loss of generality, a∗ = 0, the surviving edge is (0, 2), the three deleted edges at a = 0
′ \ E ′ (0) form
are fixed as E ′ (0) = {(0, 4), (0, 5), (0, 6)}, and the remaining deleted edges E ′′ := E
24
a subset of size at most 3 among the 24 edges of G7 − 0. There are exactly 3 = 2,024 such

3-edge subsets (and 26
3 = 2,600 nondecreasing index triples 0 ≤ i ≤ j ≤ k < 24, covering all
nonempty subsets of size at most 3). Exhaustive verification confirms that for every such triple
E ′′ , G7 − (E ′ (0) ∪ E ′′ ) retains a 4-dominating set. Hence b(G7 ) = 7.
End-to-end Lean 4.36.0 kernel certification. The entire proof of Theorem 3.1—including
G7 ’s construction, γ(G7 ) = 4, the explicit 7-edge cut (4), the pigeonhole star-survival proof for
MA ≤ 2, the vertex-deletion triple proof for MA = 4, the
explicit PGL(3, 2) automorphisms τk , µ, π,
26
and the exhaustive kernel decide certification of all 3 = 2,600 nondecreasing triples for MA = 3—
is formalized in the standalone file OV86FanoBiplaneBondage.lean (zero external imports, zero
sorry, zero native_decide). Compiled under Lean 4.36.0 with -DwarningAsError=true, it
exits with code 0 and 0 warnings; #print axioms OV86.bondage_G7_eq_7 reports only the three
standard Lean axioms [propext, Classical.choice, Quot.sound]. The arithmetic barriers
of Theorems 2.2(b,d), 4.1, and 5.2 are likewise kernel-certified in the same file.

6


4

First Degree-5 Counterexample, Sharpness of the Girth-4 Ceiling, and ∆ + 3 Rigidity

For any integer v ≥ 7, define the bipartite circulant Hv := BipCirc(v; {0, 1, 3}) on A = Zv , B = Zv
with edges (a, (a + s) mod v) for s ∈ {0, 1, 3}. The six nonzero differences {±1, ±2, ±3} mod v
are pairwise distinct for every v ≥ 7, so Hv is 3-regular and C4 -free for every v ≥ 7. Write
Gv := Kv,v \ E(Hv ) (∆(Gv ) = v − 3).
Theorem 4.1 (Degree-5 counterexample, girth-4 sharpness, and exact ∆ + 3 rigidity).
(a) First degree-5 disproof of Teschner’s conjecture: The 16-vertex, 5-regular bipartite
graph G8 = K8,8 \ BipCirc(8; {0, 1, 3}) satisfies γ(G8 ) = 4 and
8
3
b(G8 ) = 8 = ∆(G8 ) + 3 = ∆(G8 ) > 7.5 = ∆(G8 ).
5
2
(b) Sharpness of the girth-4 ceiling: A single 2-edge switch replacing (0, 3) and (7, 2)
with (0, 2) and (7, 3) in H8 = BipCirc(8; {0, 1, 3}) produces a 3-regular bipartite graph H8′
containing exactly one 4-cycle (0 − 1 − 1 − 2 − 0); its complement GH8′ (n = 16, ∆ = 5,
γ = 4) satisfies
b(GH8′ ) = 7 = ∆(GH8′ ) + 2,
proving that Theorem 2.2(b) is sharp even under a single 4-cycle.
(c) Exact ∆ + 3 rigidity across v ∈ {7, 8, 9, 10, 11}: Every graph in the C4 -free family
{G7 , G8 , K9,9 \ Pappus, G9 , G10 , G11 } satisfies exact b(GH ) = ∆(GH ) + 3 = v.
Proof and computational certification. (a) By Theorem 2.2(a,c), γ(G8 ) = 4 and b(G8 ) ≤ 8, attained by the explicit 8-edge cut {(0, 2), (0, 4), (0, 5), (0, 6), (0, 7), (1, 0), (2, 1), (4, 3)}. For the
lower bound b(G8 ) ≥ 8, Theorem 2.2(d)(i,ii) implies that any cut E ′ with |E ′ | ≤ 7 must satisfy MA ∈ {3, 4} and MB ∈ {3, 4}. By Z
-transitivity of A in G8 , without loss of generality
8
dA (0) ∈ {3, 4}. For dA (0) = 4, there are 54 = 5 choices of E ′ (0) leaving budget ≤ 3; for dA (0) = 3,

there are 53 = 10 choices of E ′ (0), and fixing a vertex b∗ ∈ B attaining dB (b∗ ) ≥ 3 forces at
least 2 or 3 additional edges at b∗ , yielding 560 sub-branches with residual budget ≤ 2. Across
all 5 + 560 = 565 exact orbit branches, our pure-stdlib zero-float branch-and-bound verifier
verify_ov86.py certifies that no 7-edge cut destroys all 176 size-4 dominating sets of G8 . This
is independently confirmed by PySAT RC2 MaxSAT/CEGAR (verify_ov86_sat.py).
(b) In H8′ , the unique 4-cycle is a1 = 0, b1 = 1, a2 = 1, b2 = 2, and the third H8′ -neighbor of
b1 = 1 is u1 = 6. Deleting u1 = 6 leaves exactly 2 size-3 dominating sets in GH8′ − 6, yielding
the explicit 7-edge cut {(6, 0), (6, 2), (6, 3), (6, 4), (6, 5), (1, 6), (1, 7)}. Conversely, exact branchand-bound in verify_ov86.py certifies that no 6-edge cut destroys all 4-dominating sets of GH8′ ,
proving b(GH8′ ) = 7 = ∆ + 2.
(c) Each of the six graphs is C4 -free and vertex-transitive on A (for K9,9 \ Pappus, the LCF
[5, 7, −7, 7, −7, −5]3 representation has cyclic Z3 rotation by 6 plus dihedral reflections acting
transitively on the 9 even vertices A), so by Theorem 2.2(c,d) we have b(GH ) ≤ v and any cut of
size ≤ v − 1 must satisfy dA (0) ≥ 3 up to automorphism. Exact MaxSAT/CEGAR via PySAT RC2
(verify_ov86_sat.py) with the symmetry-breaking cardinality constraint dA (0) ≥ 3 certifies
exact b(GH ) = v = ∆ + 3 for all six graphs (Table 2).

5

Exact Minimum Order n = 14 and Bipartite Uniqueness

We now prove that no bipartite graph on n ≤ 13 vertices violates Conjecture 1.1, and that G7 is
the unique bipartite counterexample of minimum order n = 14. We begin with two elementary
universal barriers.
7


Table 2: Exact bondage numbers for the C4 -free family GH = Kv,v \ E(H) (v = 7..11) and the
single-C4 sharpness witness GH8′ .
v

Graph

n

G7 (Fano biplane)
7 14
G8 (BipCirc(8; {0, 1, 3}))
8 16
GH8′ (single-C4 swap)
8 16
K9,9 \ Pappus
9 18
G9 (BipCirc(9; {0, 1, 3}))
9 18
G10 (BipCirc(10; {0, 1, 3})) 10 20
G11 (BipCirc(11; {0, 1, 3})) 11 22

∆ C4 (H) γ b(G)
4
5
5
6
6
7
8

0
0
1
0
0
0
0

4
4
4
4
4
4
4

b−∆ Certification

6.0
7.5
7.5
9.0
9.0
10.5
12.0

+3
+3
+2
+3
+3
+3
+3

Lean 4.36 + stdlib + RC2
Stdlib (565 br.) + RC2
Stdlib (sharp Thm. 2.2(b))
Exact PySAT RC2 CEGAR
Exact PySAT RC2 CEGAR
Exact PySAT RC2 CEGAR
Exact PySAT RC2 CEGAR

b(GH )

b(G)/∆
2.00

7
8
7
9
9
10
11

3
∆
2

Yavari
(18, 3, 5)

Teschner 32 ∆

Hartnell–Rall 2 − 1/∆

11

G7 (Fano, n=14, b=7)

1.75

10

G8 (n=16, b=8)

9

Teschner 3/2

1.50

g (H

8
GH ′ (b=7)

7

8

GH : 1 + 3/∆

1.25
3

4

)≥

5

6

7

8

6

6:

b=

∆

+

3
b≤

∆

+

2

4:
)=
H
g(
GH ′ (1 C4 , sharp)
8

13 graphs (≤ 6)

∆

7

8

9

v
10

11

(b) Girth-4 vs. girth-≥ 6 phase jump

(a) Bondage ratio b(G)/∆(G)

Figure 1: (a) Bondage ratio b(G)/∆(G) comparing Yavari’s cubic counterexample, our 14-vertex
Fano biplane graph G7 attaining Hartnell–Rall’s universal ceiling 2 − 1/∆, our ∆ = 5 disproof
G8 , and the C4 -free family GH . (b) The sharp phase jump from b(GH ) ≤ ∆ + 2 (g(H) = 4) to
b(GH ) = ∆ + 3 (g(H) ≥ 6), which crosses Teschner’s 32 ∆ threshold at v = 7 and v = 8.

8


Lemma 5.1 (Universal γ ≤ 2 barrier). Every finite simple graph G (bipartite or not) with γ(G) ≤ 2
satisfies b(G) ≤ ∆(G) + 1. In particular, no graph with γ(G) ≤ 2 violates Conjecture 1.1.
Proof. If γ(G) = 1 and G has k ≥ 1 universal vertices (each of degree n − 1 = ∆(G)), deleting a
maximum matching of ⌊k/2⌋ edges among the universal vertices plus (if k is odd) one incident
edge of the remaining universal vertex yields b(G) = ⌈k/2⌉ ≤ ⌈(∆ + 1)/2⌉ ≤ ∆(G) for ∆ ≥ 1 [1].
Assume γ(G) = 2. If G is not 2-vertex-critical, pick x ∈ V (G) with γ(G − x) ≥ 2; deleting all
deg(x) ≤ ∆(G) edges incident to x isolates x and gives γ(G − E(x)) = 1 + γ(G − x) ≥ 3 > γ(G),
so b(G) ≤ ∆(G). If G is 2-vertex-critical, then for every x ∈ V (G) we have γ(G − x) = 1,
meaning some vertex y = ϕ(x) ̸= x dominates V (G) \ {x} (and is non-adjacent to x, else {y}
dominates G). Thus x is the unique non-neighbor of y; symmetrically, applying criticality to y
gives ϕ(y) = x, so ϕ is a fixed-point-free involution and the complement G is a perfect matching,
forcing G ∼
= K2r − M (r ≥ 2, ∆ = 2r − 2). Deleting all 2r − 2 edges at a vertex x plus a single edge
incident to its unique non-neighbor y yields b(G) ≤ ∆(G) + 1 (indeed b(K2r − M ) = 2r − 1 = ∆ + 1
for r ≥ 2). Finally, for ∆ = 0 there are no edges, for ∆ = 1 we have b(G) = 1 ≤ 3/2, and for
∆ ≥ 2 we have ∆ + 1 ≤ 32 ∆.
For completeness, we recall the 4-line proof of Hartnell–Rall’s distance-2 bound (1) needed
below: if uv ∈ E(G) then γ(G − {u, v}) ≥ γ(G) − 1 (else adding u gives a (γ − 1)-dominating set
of G), so deleting all deg(u) + deg(v) − 1 edges incident to {u, v} raises γ; if dG (u, v) = 2 with
common neighbor w, deleting all deg(u) + deg(v) − 1 edges incident to {u, v} except uw forces
any dominating set D to contain v and either u or w, in which case (D \ {u, v}) ∪ {w} or D \ {v}
dominates G with size |D| − 1, so |D| ≥ γ(G) + 1.
Theorem 5.2 (Minimum order n = 14 and uniqueness of G7 among all bipartite graphs). Let
G be any finite simple bipartite graph on n ≤ 14 vertices. Then b(G) ≤ 23 ∆(G), with the unique
exception G ∼
= G7 = K7,7 \ Heawood (n = 14, ∆ = 4, b = 7).
Proof. Suppose G is a bipartite counterexample on n ≤ 14 vertices with b(G) ≥ breq (∆) :=
⌊ 32 ∆⌋ + 1. For any disjoint union G = G1 ⊔ G2 , b(G) = min{b(Gi ) : E(Gi ) ̸= ∅} while
∆(G) = max(∆(G1 ), ∆(G2 )), so a minimum-order counterexample must be connected (with no
isolated vertices); we nonetheless certify disconnected graphs in our finite buckets below as well.
Let A ⊔ B be the bipartition of G with |A| = a ≤ b = |B| and a + b = n ≤ 14, so a ≤ 7. By
Lemma 5.1, γ(G) ≥ 3 and ∆ ≥ 2.
Step 1: Analytic elimination of all unbalanced bipartitions and all ∆ ∈
/ {3, 4, 5}. Since G is
connected, every vertex u has a neighbor v (with deg(v) ≤ ∆), so (1) implies
∆
δ(G) ≥ breq (∆) + 1 − ∆ =
+ 2.
2


(5)

We check each possible value of ∆ ≤ b:
• ∆ = 2: (5) gives δ ≥ 3 > ∆, impossible.
• ∆ = 3: (5) gives δ ≥ 3, so G is 3-regular, forcing a = b ∈ {3, 4, 5, 6, 7}. For a = b = 3 (K3,3 )
and a = b = 4 (Q3 = K4,4 − M ), γ(G) = 2, excluded by Lemma 5.1. This leaves only (5, 5),
(6, 6), and (7, 7) at ∆ = 3.
• ∆ = 4: (5) gives δ ≥ 4, so G is 4-regular, forcing a = b ∈ {4, 5, 6, 7}. For a = b = 4 (K4,4 )
and a = b = 5 (K5,5 − M ), γ(G) = 2. This leaves only (6, 6) and (7, 7) at ∆ = 4.
• ∆ = 5: breq (5) = 8, so (5) gives δ ≥ 4 and (1) forbids any two degree-4 vertices at distance
≤ 2 (as 4 + 4 − 1 = 7 < 8). Since a ≤ 7, any two degree-4 vertices in B share at least

9


4 + 4 − a ≥ 1 common neighbor in A (distance 2), so B contains at most one vertex of
degree 4. Consequently,
5b − 1 ≤

X
v∈B

deg(v) = |E(G)| =

X

deg(u) ≤ 5a =⇒ 5(b − a) ≤ 1 =⇒ a = b ∈ {5, 6, 7}.

u∈A

Moreover, by symmetry, A also contains at most one degree-4 vertex, and parity of |E|
forces either 0 or 1 degree-4 vertex on each side (non-adjacent in G if 1 each). For a = b = 5,
∼ K5,5 − e, both of which have γ(G) = 2. For a = b = 6, the
this forces G ∼
= K5,5 or G =
bipartite complement H = K6,6 \ G has degree sequence (16 ) or (2, 15 ) on each side, so H
contains at least three isolated K2 edges; any isolated edge uv of H forms a 2-dominating
set {u, v} of G (since NH (u) = {v} and NH (v) = {u}), giving γ(G) = 2. This leaves only
(7, 7) at ∆ = 5 with degree sequences (57 ) or (4, 56 ) on both sides.
• ∆ = 6: breq (6) = 10, so (5) gives δ ≥ 5 and (1) forbids two degree-5 vertices at distance
≤ 2 (5 + 5 − 1 = 9 < 10). Because a ≤ 7 < 5 + 5, B has at most one degree-5 vertex, so
6b − 1 ≤ |E| ≤ 6a =⇒ a = b ∈ {6, 7}. At a = b = 6, every vertex has degree 5 or 6 and at
most one per side has degree 5, so G is K6,6 or K6,6 − e, giving γ(G) = 2. At a = b = 7, the
bipartite complement H = K7,7 \ G has degrees (17 ) or (2, 16 ) on each side, hence contains
at least four isolated K2 edges, each forming a 2-dominating set of G, so γ(G) = 2.
• ∆ = 7: breq (7) = 11, so (5) gives δ ≥ 5, and (1) requires deg(u) + deg(v) ≥ 12 for
1 ≤ d(u, v) ≤ 2 (forbidding any degree-5 vertex from lying at distance ≤ 2 from any vertex
of degree 5 or 6). Since a ≥ δ ≥ 5, b ≥ ∆ = 7, and a + b ≤ 14, we have a ∈ {5, 6, 7}. If
a = 5, every v ∈ B has deg(v) = 5 and any two B-vertices are at distance 2, contradicting
5 + 5 − 1 = 9 < 11. If a = 6, every v ∈ B has deg(v) ∈ {5, 6}; since 5 + 6 > 6, no B-vertex
can have degree 5, so every v ∈ B has degree 6 = a, forcing G = K6,b (γ = 2, contradiction).
If a = b = 7, having a degree-7 vertex on both sides gives γ = 2; otherwise, without loss of
generality, every v ∈ B has deg(v) ≤ 6 while some u∗ ∈ A has deg(u∗ ) = 7 (adjacent to all
of B). Then every two B-vertices share u∗ (distance 2), forbidding any degree-5 vertex in B.
Hence every v ∈ B has degree 6, so |E| = 42; since deg(u∗ ) = 7, the remaining six vertices
of A have degree sum 35, forcing some u ∈ A with deg(u) ≤ 5 adjacent to a degree-6 vertex
in B, contradicting 5 + 6 − 1 = 10 < 11.
• ∆ ≥ 8: a ≥ δ ≥ ⌊∆/2⌋ + 2 ≥ 6 and b ≥ ∆ ≥ 8 with a + b ≤ 14 forces (a, b) = (6, 8) and
∆ = 8. Then breq (8) = 13 forces δ ≥ 6 = a, so every v ∈ B has degree 6, yielding G = K6,8
(γ = 2, contradiction).
Step 2: Complete exhaustive classification of the 6 surviving buckets. All remaining bipartite
candidates on n ≤ 14 lie in the six balanced buckets listed in Table 3. Using canonical bipartiteisomorphism enumeration (identifying graphs up to A-permutations, B-permutations, and A ↔ B
swap), verify_ov86.py exhaustively generates all 66 unlabeled bipartite graphs across these six
buckets (including all 22 non-regular (7, 7) ∆ = 5 graphs with degree sequence (4, 56 ), of which 12
satisfy the distance-2 non-adjacency condition, as well as the disconnected graphs in (6, 6) ∆ = 3
and (7, 7) ∆ = 3). For every single graph among the 65 graphs other than G7 , verify_ov86.py
exhibits and directly verifies an explicit edge cut of size at most ⌊ 32 ∆⌋ that raises γ(G). In the
bucket (7, 7) ∆ = 4, all 13 cubic bipartite complements containing a 4-cycle satisfy b ≤ 6 (both
analytically by Theorem 2.2(b) and via explicit verified cuts), leaving G7 = K7,7 \ Heawood as
the unique counterexample on n ≤ 14.

10


Table 3: Exhaustive certification of all 66 surviving unlabeled bipartite graphs on n ≤ 14
(Theorem 5.2). Every non-counterexample has an explicitly verified cut of size ≤ ⌊ 32 ∆⌋.
Bucket (a, b), ∆ Graphs Non-VC C4 -free H

†

6

Cap ⌊ 32 ∆⌋ Max cut (non-CE) Counterexamples

(5, 5), ∆ = 3
(6, 6), ∆ = 3
(6, 6), ∆ = 4
(7, 7), ∆ = 3
(7, 7), ∆ = 4
(7, 7), ∆ = 5

2
6
4
14
14
26†

2
3
3
14
6
25

1
0
2
1
1
10

4
4
6
4
6
7

3
4
6
3
6
7

0
0
0
0
1 (G7 , b = 7)
0

Total (n ≤ 14)

66

53

15

—

—

1 (unique G7 )

Comprises all 4 regular 5-regular graphs plus all 22 graphs with degree sequence (4, 56 ) on both sides (12
distance-2-valid).

Higher-Degree Paley Candidate, Reproducibility, and Open
Problems

A ∆ = 10 Paley candidate. Because b(GH ) ≤ ∆ + 3 falls back below 32 ∆ for ∆ ≥ 6 (where
∆ + 3 ≤ 32 ∆), constructing higher-degree counterexamples requires families with larger domination
number γ ≥ 6 and vertex-deletion bondage b(G − x) > 12 ∆. As a concrete structural probe,
let PaleyNQR0 (19) be the 38-vertex, 10-regular bipartite circulant on Z19 ⊔ Z19 defined by the
shift set {0} ∪ NQR(19) (size 10). Our pure-stdlib verifier certifies γ(PaleyNQR0 (19)) = 6 and
γ(G − 0) = 5 (hence 6-vertex-critical by vertex-transitivity), while PySAT RC2 CEGAR certifies
exact b(PaleyNQR0 (19) − 0) = 6, yielding an explicit 16-edge cut with
3
b(PaleyNQR0 (19)) ≤ ∆ + b(G − 0) = 10 + 6 = 16 > 15 = ∆.
2
We emphasize that this establishes only the upper bound b ≤ 16 (consistent with b = 16,
which would give a ∆ = 10 counterexample), while determining the exact lower bound on
b(PaleyNQR0 (19)) remains open.
Open problems.
Open Problem 6.1 (All-v rigidity of C4 -free cubic complements). Theorem 2.2(d) narrows
any hypothetical cut of size ≤ v − 1 in a C4 -free GH (v ≥ 13) to the window v − 11 ≤
max(MA , MB ) ≤ v − 4, while Theorem 4.1(c) certifies b(GH ) = ∆ + 3 = v for v ∈ {7, 8, 9, 10, 11}.
Does b(GH ) = ∆(GH ) + 3 hold for every C4 -free 3-regular bipartite graph H on v ≥ 7 vertices?
Open Problem 6.2 (Unrestricted minimum order including non-bipartite graphs). Theorem 5.2
proves that n = 14 is the exact minimum order among all bipartite graphs. Does there exist any
non-bipartite counterexample to Conjecture 1.1 on n ≤ 13 vertices? (By Lemma 5.1, any such
graph must satisfy γ(G) ≥ 3 and (1).)
Open Problem 6.3 (Asymptotic extremal bondage ratio). Determine the asymptotic extremal
constant


b(G)
3
∗
c := lim sup max
∈ ,2 ,
2
∆→∞ ∆(G)=∆ ∆(G)
and in particular whether b(G) > 32 ∆(G) occurs for arbitrarily large ∆ (e.g., via PaleyNQR0 (q) or
bipartite complements of generalized polygons).

11


Reproducibility and verification summary. All results in this paper are independently
verified across three artifact layers:
1. Lean 4.36.0 kernel proof (lean/OV86FanoBiplaneBondage.lean): 0 imports, 0 warnings
under -DwarningAsError=true, 0 sorry, certifying OV86.bondage_G7_eq_7 and the arithmetic
barriers of Theorems 2.2–5.2 using only the standard axioms propext, Classical.choice,
and Quot.sound (audit log in data/lean_axioms_audit.txt).
2. Pure-stdlib zero-float Python suite (src/verify_ov86.py, tests/test_ov86.py):
Self-audited AST with zero float literals, zero float() calls, and zero true-division operators (AST=(0,0,0)), deterministically reproducing G7 , G8 , GH8′ , all 66 bipartite graphs
on n ≤ 14, the v ∈ {9, 10, 11} upper bounds, and PaleyNQR0 (19) domination parameters (data/ov86_results.json, deterministic SHA256_16 = ea0f66518596e496; pytest
-W error: 6/6 passed including live 66-graph classification).
3. Companion exact MaxSAT/CEGAR suite (src/verify_ov86_sat.py): PySAT
RC2 certification of b(GH ) = ∆ + 3 across all six C4 -free graphs in Table 2 and exact
b(PaleyNQR0 (19) − 0) = 6 with explicit 16-edge cut (data/ov86_sat_results.json).

References
[1] J. F. Fink, M. S. Jacobson, L. F. Kinch, and J. Roberts, The bondage number of a graph,
Discrete Mathematics 86 (1990), no. 1–3, 47–57.
[2] B. L. Hartnell and D. F. Rall, Bounds on the bondage number of a graph, Discrete Mathematics
128 (1994), no. 1–3, 173–177.
[3] U. Teschner, A counterexample to a conjecture on the bondage number of a graph, Discrete
Mathematics 122 (1993), no. 1–3, 393–395.
[4] U. Teschner, A new upper bound for the bondage number of graphs with small domination
number, Australasian Journal of Combinatorics 12 (1995), 27–36.
[5] U. Teschner, New results about the bondage number of a graph, Discrete Mathematics 171
(1997), no. 1–3, 249–259.
[6] J.-M. Xu, On bondage numbers of graphs: a survey with some comments, International Journal
of Combinatorics 2013 (2013), Article ID 595210, 34 pp.
[7] Y. Yavari, A counterexample to Teschner’s bondage-number conjecture, arXiv preprint
arXiv:2609.04257 [math.CO], September 2026.

12
