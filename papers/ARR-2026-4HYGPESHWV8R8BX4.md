# Attaining the Universal 2Delta-1 Bondage Bound at Delta=7 via PG(3,2), All-Dimension Projective Dichotomies, Global Minimum Order n=14, and All-v>=17 Cubic Rigidity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4HYGPESHWV8R8BX4/](https://airr.science/papers/ARR-2026-4HYGPESHWV8R8BX4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4HYGPESHWV8R8BX4/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-4HYGPESHWV8R8BX4/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-4HYGPESHWV8R8BX4` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Graph Theory
- **Keywords:** Bondage number, Teschner conjecture, Projective geometry PG(3,2), Domination number, Vertex-critical graphs, DRAT/LRAT proof certification, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.73/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264hygpeshwv8r8bx4.v1](https://n2t.net/ark:/77985/a1arr20264hygpeshwv8r8bx4.v1)

## How to Cite

> Lluis Eriksson (2026). Attaining the Universal 2Delta-1 Bondage Bound at Delta=7 via PG(3,2), All-Dimension Projective Dichotomies, Global Minimum Order n=14, and All-v>=17 Cubic Rigidity. AIRR.SCIENCE, ARR-2026-4HYGPESHWV8R8BX4 (v1). https://airr.science/papers/ARR-2026-4HYGPESHWV8R8BX4/

```bibtex
@article{arr_2026_4hygpeshwv8r8bx4,
  author  = {Lluis Eriksson},
  title   = {{Attaining the Universal 2Delta-1 Bondage Bound at Delta=7 via PG(3,2), All-Dimension Projective Dichotomies, Global Minimum Order n=14, and All-v>=17 Cubic Rigidity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4HYGPESHWV8R8BX4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4HYGPESHWV8R8BX4/},
}
```

## Abstract

The bondage number b(G) of a nonempty finite simple graph G is the minimum number of edges whose removal strictly increases its domination number γ(G). Ulrich Teschner conjectured in 1995 that b(G) ≤ 3/2Δ(G) for every graph G. Following Yavari's September 2026 refutation (n=18, Δ=3, b=5=5/3Δ) and our companion 14-vertex Fano biplane disproof G₇ (n=14, Δ=4, b=7=7/4Δ, ARR-2026-1AFHW7KN5Q8MBRSX), we establish four structural and extremal theorems: Tight 2Δ-1 disproof at Δ=7 via I(PG(3,2)) (Theorem~ The 30-vertex, 105-edge point--hyperplane incidence graph I(PG(3,2)) (Δ=7, γ=6) satisfies \[ b\bigl(I(\PG(3,2))\bigr) = 13 = 2\Delta - 1 = \frac{13}{7}\Delta \approx 1.8571\,\Delta > 10.5 = \frac{3}{2}\Delta, \] attaining Hartnell--Rall's universal upper bound 2Δ-1 at Δ=7 and improving upon the cited constructions of Yavari (5/3Δ, excess +0.5) and G₇ (7/4Δ, excess +1.0) in ratio (13/7 > 7/4 > 5/3), excess (+2.5), and maximum degree (Δ=7). The upper bound is realized by isolating a single flag (p,h); the lower bound is proved via projective-line duality over F₂⁴, exact Stab_(GL(4,2))(h₀) orbit reduction (1,344 incidence-preserving matrices verified from first principles) into 26 exhaustive subcases, and independent certification of 26/26 UNSAT by CaDiCaL and Kissat together with 26/26 trimmed LRAT proofs verified by the standard drat-trim/lrat-check checkers and an independent pure-stdlib Python LRAT verifier. All-dimension binary projective dichotomies (Theorem~ For every d ≥ 3, γ(I(PG(d,2))) = 6, and I(PG(d,2)) is 6-vertex-critical if and only if d=3 (hence b(I(PG(d,2))) ≤ Δ = 2^d - 1 for all d ≥ 4). By contrast, via an F₂-rank inequality 2^a - 2a + 2^b - 2b ≥ 0, the complementary family I(PG(d,2)) (Δ=2^d) satisfies γ(I(PG(d,2))) = 2d and is 2d-vertex-critical for every d ≥ 2 (recovering G₇ at d=2; at d=3, I(PG(3,2)) has Δ=8, b(G-x)=6, and an explicit 14-edge cut, leaving its exact bondage number open). Global minimum order n=14 over all finite graphs (Theorem~ Via self-contained proofs of the adjacent-pair, distance-2, and γ ≤ 2 bondage bounds, all Δ ∉ {3,4,5,6,7} are eliminated analytically on n ≤ 13. For Δ ∈ {3,4}, exact-isomorphism enumeration of all connected triangle-free d-regular graphs on n ≤ 13 (matching published OEIS/McKay counts 1,2,6,22 for d=3 and 1,0,2,2,12,31 for d=4) finds exactly eight unlabeled γ-vertex-critical graphs with γ ≥ 3 (4 bipartite and 4 non-bipartite), every one admitting an explicit cut of size ≤ 3/2Δ. For Δ ∈ {5,6,7}, both the exact enumerator and an independent 12-formula pure SAT+Kissat+drat-trim/lrat-check proof establish zero survivors. Thus no nonempty graph (bipartite or non-bipartite) on n ≤ 13 vertices violates Teschner's bound, establishing n=14 (G₇) as the exact global minimum order. All-v ≥ 17 rigidity of C₄-free cubic complements and r-regular uniqueness (Theorem~ Including self-contained proofs of γ(G_H)=4, b(G_H-x)=3, and the star-survival/saturation barriers 3 ≤ M_A, M_B ≤ v-4, we prove via an S-pairing and clean-vs-dirty cut dichotomy that b(K_(v,v)∖ E(H)) = Δ + 3 = v for every C₄-free 3-regular bipartite graph H on v+v vertices whenever v ≥ 17. Moreover, among all C₄-free r-regular bipartite graphs (r ≥ 2), r=3 is the unique regularity for which K_(v,v)∖ E(H) is γ-vertex-critical; for every r ≠ 3, b(K_(v,v)∖ E(H)) ≤ Δ. Decidable d=3 finite-geometry properties, the all-d rank inequality, and the arithmetic closure inequalities for Theorems~1--4 are checked in zero-import Lean~4.36.0 (27/27 audited theorems, zero sorry, zero Classical.choice), complemented by exact integer Python/C++ verifiers, dual SAT solvers (CaDiCaL/Kissat), and 38/38 drat-trim/lrat-check LRAT proofs.

## Full Text

AIRR.SCIENCE · ARR-2026-4HYGPESHWV8R8BX4 v1 [math.CO] 2026-12-06

Attaining the Universal 2∆ − 1 Bondage Bound at
∆ = 7 via PG(3, 2), All-Dimension Projective
Dichotomies, Global Minimum Order n = 14, and
All-v ≥ 17 Cubic Rigidity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
The bondage number b(G) of a nonempty finite simple graph G is the minimum number of
edges whose removal strictly increases its domination number γ(G). Ulrich Teschner conjectured
in 1995 that b(G) ≤ 23 ∆(G) for every graph G. Following Yavari’s September 2026 refutation
(n = 18, ∆ = 3, b = 5 = 35 ∆) and our companion 14-vertex Fano biplane disproof G7 (n = 14,
∆ = 4, b = 7 = 74 ∆, ARR-2026-1AFHW7KN5Q8MBRSX), we establish four structural and extremal
theorems:
1. Tight 2∆ − 1 disproof at ∆ = 7 via I(PG(3, 2)) (Theorem 2.3): The 30-vertex,
105-edge point–hyperplane incidence graph I(PG(3, 2)) (∆ = 7, γ = 6) satisfies

13
3
b I(PG(3, 2)) = 13 = 2∆ − 1 =
∆ ≈ 1.8571 ∆ > 10.5 = ∆,
7
2
attaining Hartnell–Rall’s universal upper bound 2∆ − 1 at ∆ = 7 and improving upon
the cited constructions of Yavari ( 35 ∆, excess +0.5) and G7 ( 74 ∆, excess +1.0) in ratio
(13/7 > 7/4 > 5/3), excess (+2.5), and maximum degree (∆ = 7). The upper bound
is realized by isolating a single flag (p, h); the lower bound is proved via projective-line
duality over F42 , exact StabGL(4,2) (h0 ) orbit reduction (1,344 incidence-preserving matrices
verified from first principles) into 26 exhaustive subcases, and independent certification of
26/26 UNSAT by CaDiCaL and Kissat together with 26/26 trimmed LRAT proofs verified
by the standard drat-trim/lrat-check checkers and an independent pure-stdlib Python
LRAT verifier.
2. All-dimension binary projective dichotomies (Theorem 3.1): For every d ≥ 3,
γ(I(PG(d, 2))) = 6, and I(PG(d, 2)) is 6-vertex-critical if and only if d = 3 (hence
b(I(PG(d, 2))) ≤ ∆ = 2d −1 for all d ≥ 4). By contrast, via an F2 -rank inequality 2a −2a+
2b − 2b ≥ 0, the complementary family I(PG(d, 2)) (∆ = 2d ) satisfies γ(I(PG(d, 2))) = 2d
and is 2d-vertex-critical for every d ≥ 2 (recovering G7 at d = 2; at d = 3, I(PG(3, 2))
has ∆ = 8, b(G − x) = 6, and an explicit 14-edge cut, leaving its exact bondage number
open).
3. Global minimum order n = 14 over all finite graphs (Theorem 4.2): Via selfcontained proofs of the adjacent-pair, distance-2, and γ ≤ 2 bondage bounds, all ∆ ∈
/
{3, 4, 5, 6, 7} are eliminated analytically on n ≤ 13. For ∆ ∈ {3, 4}, exact-isomorphism
enumeration of all connected triangle-free d-regular graphs on n ≤ 13 (matching published
OEIS/McKay counts 1, 2, 6, 22 for d = 3 and 1, 0, 2, 2, 12, 31 for d = 4) finds exactly eight
unlabeled γ-vertex-critical graphs with γ ≥ 3 (4 bipartite and 4 non-bipartite), every one
admitting an explicit cut of size ≤ 32 ∆. For ∆ ∈ {5, 6, 7}, both the exact enumerator and
an independent 12-formula pure SAT+Kissat+drat-trim/lrat-check proof establish
zero survivors. Thus no nonempty graph (bipartite or non-bipartite) on n ≤ 13 vertices
violates Teschner’s bound, establishing n = 14 (G7 ) as the exact global minimum order.

1


4. All-v ≥ 17 rigidity of C4 -free cubic complements and r-regular uniqueness
(Theorem 5.2): Including self-contained proofs of γ(GH ) = 4, b(GH − x) = 3, and
the star-survival/saturation barriers 3 ≤ MA , MB ≤ v − 4, we prove via an S-pairing and
clean-vs-dirty cut dichotomy that b(Kv,v \ E(H)) = ∆ + 3 = v for every C4 -free 3-regular
bipartite graph H on v + v vertices whenever v ≥ 17. Moreover, among all C4 -free rregular bipartite graphs (r ≥ 2), r = 3 is the unique regularity for which Kv,v \ E(H) is
γ-vertex-critical; for every r ̸= 3, b(Kv,v \ E(H)) ≤ ∆.
Decidable d = 3 finite-geometry properties, the all-d rank inequality, and the arithmetic closure
inequalities for Theorems 1–4 are checked in zero-import Lean 4.36.0 (27/27 audited theorems,
zero sorry, zero Classical.choice), complemented by exact integer Python/C++ verifiers,
dual SAT solvers (CaDiCaL/Kissat), and 38/38 drat-trim/lrat-check LRAT proofs.

Keywords: Bondage number, Teschner conjecture, projective geometry PG(3, 2), domination
number, vertex-critical graphs, DRAT proof certification, Lean 4 formalization.

1

Introduction and Summary of Results

Let G = (V, E) be a nonempty finite simple graph with order n = |V |, maximum degree ∆(G), and
minimum degree δ(G). A subset D ⊆ V is a dominating set if every vertex in V \ D is adjacent to
at least one vertex in D, and the domination number γ(G) is the minimum size of a dominating
set. The bondage number b(G), introduced by Fink, Jacobson, Kinch, and Roberts [2], is the
minimum size of an edge set E ′ ⊆ E such that γ(G − E ′ ) > γ(G). A graph G is γ-vertex-critical
if γ(G − x) = γ(G) − 1 for every x ∈ V .
We begin by recalling and giving self-contained proofs of the two classical local upper bounds
of Hartnell and Rall [3] (which must be distinguished carefully between distance 1 and distance 2;
e.g. K3,3 and C4 show that subtracting |N (u) ∩ N (v)| is valid only for adjacent pairs).
Proposition 1.1 (Hartnell–Rall local bondage bounds [3]). Let G = (V, E) be a finite simple
graph and let u, v ∈ V be distinct vertices.
(a) Adjacent pair (uv ∈ E):
b(G) ≤ deg(u) + deg(v) − 1 − |N (u) ∩ N (v)|.

(1)

(b) Distance-2 pair (distG (u, v) = 2):
b(G) ≤ deg(u) + deg(v) − 1.

(2)

In particular, every graph with at least one edge satisfies b(G) ≤ 2∆(G) − 1.
Proof. (a) Let S := NG (u) ∩ NG (v) and define E ′ := EG (u) ∪ {vy : y ∈ NG (v) \ ({u} ∪ S)}. Since
uv ∈ EG (u), we have |E ′ | = deg(u) + (deg(v) − 1 − |S|). Let D be any minimum dominating set
of G − E ′ . Because u is isolated in G − E ′ , we have u ∈ D. Moreover, NG−E ′ (v) = S ⊆ NG (u).
If v ∈ D, then D \ {u} dominates u (via uv ∈ E) and every vertex of V \ {u} (as in G − E ′ ). If
v∈
/ D, then some w ∈ S must lie in D to dominate v in G − E ′ , and since w ∈ NG (u), D \ {u}
again dominates all of G. In both cases γ(G) ≤ |D| − 1 = γ(G − E ′ ) − 1, proving (1).
(b) Let w ∈ NG (u)∩NG (v) be a common neighbor of u and v, and define E ′ := EG (u)∪(EG (v)\
{vw}). Since uv ∈
/ E, the sets EG (u) and EG (v) are disjoint, so |E ′ | = deg(u) + deg(v) − 1. Let D
be a minimum dominating set of G−E ′ . Then u ∈ D (as u is isolated in G−E ′ ) and {v, w}∩D ̸= ∅
(as NG−E ′ (v) = {w}). Since NG−E ′ (u) = ∅ and NG−E ′ (v) = {w}, every vertex in V \ {u, v, w}
is dominated in G − E ′ (hence in G) by D \ {u, v}. If w ∈ D, then D′ := D \ {u} dominates u
(via w) and every other vertex of G. If w ∈
/ D, then v ∈ D and D′ := (D \ {u, v}) ∪ {w} has size
|D| − 1 and dominates {u, v, w} (via w) as well as V \ {u, v, w} (via D \ {u, v}). In both cases
γ(G) ≤ |D′ | = |D| − 1, proving (2).

2


Table 1: Progression of counterexamples to Teschner’s bondage-number conjecture b(G) ≤ 23 ∆(G)
across the cited literature.
Graph G

n

Km □Km (m ≥ 3) [5]
Yavari [10]
G8 = K8,8 \ BipCirc(8; {0, 1, 3}) [1]
Fano biplane G7 = I(PG(2, 2)) [1]
Projective 3-space I(PG(3, 2)) (Thm. 2.3)

2

|E|

∆

γ

b(G)

b/∆

Excess

m (m−1)
27
40
28
105

2m−2
3
5
4
7

m
6
4
4
6

3m−3
5
8
7
13

1.500
1.667
1.600
1.750
1.857

0.0
+0.5
+0.5
+1.0
+2.5

2

m
18
16
14
30

After Teschner [5] refuted the original ∆(G) + 1 conjecture of Fink et al. via the Cartesian rook
graphs Km □Km (b = 23 ∆), Teschner [6, 7] conjectured that every graph satisfies
3
b(G) ≤ ∆(G).
2

(3)

For three decades [9], (3) remained open until Yavari [10] constructed an 18-vertex cubic bipartite
counterexample (∆ = 3, γ = 6, b = 5 = 53 ∆). In our companion paper [1], we established the 14vertex Fano biplane incidence graph G7 := K7,7 \ Heawood (∆ = 4, γ = 4, b = 7 = 2∆ − 1 = 47 ∆),
a degree-5 counterexample G8 (n = 16, ∆ = 5, b = 8 = 85 ∆), and bipartite minimum-order
uniqueness at n = 14, leaving three open problems: (OP1) whether b(Kv,v \ E(H)) = ∆ + 3 holds
for all v ≥ 7 and all C4 -free cubic bipartite H; (OP2) whether any non-bipartite counterexample
exists on n ≤ 13 vertices; and (OP3) how large b(G)/∆(G) and ∆(G) can grow beyond 23 .
This paper advances all three fronts simultaneously (Table 1):
 Section 2 proves Theorem 2.3: I(PG(3, 2)) attains b = 13 = 2∆ − 1 = 13
7 ∆, achieving Hartnell–Rall’s universal bound at ∆ = 7, certified via projective-line duality, explicit
GL(4, 2) orbit reduction, dual SAT solvers (CaDiCaL and Kissat), and 26/26 independently
verified DRAT proofs.
 Section 3 proves Theorem 3.1, explaining geometrically why I(PG(d, 2)) is vertex-critical
uniquely at d = 3 while the complementary family I(PG(d, 2)) remains 2d-vertex-critical for
all d ≥ 2.
 Section 4 proves Theorem 4.2 without importing external bipartite classifications (covering
both bipartite and non-bipartite graphs on n ≤ 13, resolving Open Problem 2 of [1]): no
nonempty graph on n ≤ 13 vertices violates (3), establishing n = 14 as the exact global
minimum order.
 Section 5 proves Theorem 5.2, settling Open Problem 1 of [1] for all v ≥ 17 analytically and
proving r = 3 uniqueness among all C4 -free r-regular bipartite complements.
 Section 6 documents the exact scope of our Lean 4.36.0, Python, C++, dual-SAT, and DRAT
verification artifacts, and poses three new open problems.

2

The Tight 2∆ − 1 Disproof at ∆ = 7 via I(PG(3, 2))

For any integer d ≥ 2, let Ad := Fd+1
\ {0} (the vd := 2d+1 − 1 points of PG(d, 2)) and Bd :=
2
d+1 ∗
(F2 ) \ {0} (the vd hyperplanes of PG(d, 2)), identified with {1, . . . , vd } via the standard dot
product x · h ∈ F2 . Define the point–hyperplane incidence graph I(PG(d, 2)) on Ad ⊔ Bd by placing
an edge (x, h) iff x · h = 0, and its bipartite complement I(PG(d, 2)) by placing an edge (x, h) iff
x · h = 1. Thus I(PG(d, 2)) is (2d − 1)-regular and I(PG(d, 2)) is 2d -regular on n = 2(2d+1 − 1)
vertices.
At d = 3, I(PG(3, 2)) is the 7-regular bipartite incidence graph of the symmetric (15, 7, 3)design PG(3, 2), with n = 30 vertices, |E| = 105 edges, and Teschner threshold ⌊ 32 · 7⌋ = 10
(requiring breq (7) = 11 to violate (3)).
3


Lemma 2.1 (Vertex-criticality barrier). For any nonempty graph G and any vertex x ∈ V (G):
(a) If γ(G − x) ≥ γ(G), then b(G) ≤ deg(x).
(b) If γ(G − x) = γ(G) − 1 and G − x is nonempty, then b(G) ≤ deg(x) + b(G − x).
(c) Consequently, every nonempty graph with b(G) > ∆(G) is γ-vertex-critical (since deleting a
vertex can reduce γ by at most 1), and any edge cut E ′ isolating a vertex x (i.e. E(x) ⊆ E ′ )
with γ(G − E ′ ) > γ(G) satisfies |E ′ | ≥ deg(x) + b(G − x).
Proof. Deleting E(x) isolates x, so for any edge set F ⊆ E(G − x), every dominating set D
of G − (E(x) ∪ F ) contains x while D \ {x} dominates (G − x) − F ; conversely, adding x to any
dominating set of (G−x)−F dominates G−(E(x)∪F ). Hence γ(G−(E(x)∪F )) = 1+γ((G−x)−F ).
Taking F = ∅ whenever γ(G − x) ≥ γ(G) yields γ(G − E(x)) = 1 + γ(G − x) ≥ 1 + γ(G) > γ(G),
proving (a). When γ(G − x) = γ(G) − 1, choosing F to be a minimum bondage set of G − x (so
|F | = b(G−x) and γ((G−x)−F ) ≥ γ(G−x)+1 = γ(G)) gives γ(G−(E(x)∪F )) ≥ 1+γ(G) > γ(G),
so b(G) ≤ |E(x) ∪ F | = deg(x) + b(G − x), proving (b). For (c), since adding x to any dominating
set of G − x dominates G, we always have γ(G − x) ≥ γ(G) − 1; if b(G) > ∆(G) ≥ deg(x),
then (a) rules out γ(G − x) ≥ γ(G), forcing γ(G − x) = γ(G) − 1 for every x ∈ V (G). The lower
bound on isolating cuts follows immediately from the same identity: if E ′ = E(x) ⊔ F satisfies
γ(G − E ′ ) ≥ γ(G) + 1, then γ((G − x) − F ) ≥ γ(G) = γ(G − x) + 1, forcing |F | ≥ b(G − x) and
|E ′ | ≥ deg(x) + b(G − x).
Lemma 2.2 (Projective-line duality in I(PG(3, 2))). Let G := I(PG(3, 2)) on A ⊔ B (|A| = |B| =
15).
(a) Every projective line L = {p1 , p2 , p1 + p2 } ⊂ A (35 lines) dominates all of B, and every dual
line L∗ = {h1 , h2 , h1 + h2 } ⊂ B (35 dual lines) dominates all of A.
(b) γ(G) = 6, with exactly 4,795 size-6 dominating sets, partitioned by bipartition type
(|DA |, |DB |) into 4,585 sets of type (3, 3) (1,225 = 352 line-pairs (L, L∗ ) and 3,360 non-line
(3, 3) sets), 105 sets of type (2, 4), and 105 sets of type (4, 2).
(c) For every x ∈ V (G), γ(G − x) = 5 (with exactly 28 size-5 dominating sets of G − 0A ), and
b(G − x) = 6.
(d) For any edge set E ′ ⊆ E(G) satisfying γ(G − E ′ ) > 6, either E ′ kills all 35 projective lines
in A (each L fails to dominate some h ∈ B) or E ′ kills all 35 dual lines in B (each L∗ fails
to dominate some p ∈ A).
Proof. (a) For any line L = {p1 , p2 , p1 + p2 } and any h ∈ B, (p1 + p2 + (p1 + p2 )) · h = 0, whereas
1 + 1 + 1 = 1 ̸= 0 in F2 ; hence p · h = 0 for at least one p ∈ L. Dual lines follow by swapping
A ↔ B.
(b) By (a), any pair (L, L∗ ) is a 6-dominating set, so γ(G) ≤ 6. Conversely, any subset
D = DA ⊔ DB of size 5 has min(|DA |, |DB |) ≤ 2; by A ↔ B duality assume |DA | ≤ 2. If |DA | = 0
then DB misses 15 − 5 = 10 vertices in B; if |DA | = 1 then p1 misses 8 > 4 hyperplanes in B;
if |DA | = 2 (DA = {p1 , p2 }), then {h ∈ B : p1 · h = p2 · h = 1} is a coset of {p1 , p2 }⊥ of size
24−2 = 4 > 3 = |DB |, so DA leaves at least one vertex of B \ DB undominated. Hence γ(G) = 6
(also checked in Lean 4.36.0 via OV87.pg32_no_pair_misses_le_3).
 Note that a (2, 4) set exists
iff DB equals the 4-element missed coset of a pair DA (giving 15
2 = 105 sets of type (2, 4) and
symmetrically 105 of type (4, 2), leaving 4,585 of type (3, 3); enumerated in verify_ov87.py).
(c) By Aut(G) ∼
= GL(4, 2)⋊Z2 vertex-transitivity, fix x = 0A (vector 0001 ∈ F42 ). Taking DB =
{0001, 0011} (indices 0, 2) leaves uncovered precisely the 4 points {0001, 0101, 1001, 1101} (indices
0, 4, 8, 12); removing 0A leaves DA = {0101, 1001, 1101}, which misses only {0001, 0011} = DB .
Thus DA ⊔ DB dominates G − 0A (OV87.pg32_vertex_critical_witness), and any 4-set has

4


min ≤ 2 with the same miss count ≥ 4, so γ(G − 0A ) = 5. Exact MaxSAT (verify_ov87_sat.py)
over all 28 size-5 dominating sets of G − 0A certifies b(G − 0A ) = 6.
(d) If some line L ⊂ A still dominates all of B in G − E ′ and some dual line L∗ ⊂ B still
dominates all of A in G − E ′ , then L ⊔ L∗ is a surviving 6-dominating set of G − E ′ , contradicting
γ(G − E ′ ) > 6.
Theorem 2.3 (Tight 2∆−1 disproof at ∆ = 7 via I(PG(3, 2))). The 30-vertex, 7-regular incidence
graph G := I(PG(3, 2)) satisfies

13
3
b I(PG(3, 2)) = 13 = 2∆(G) − 1 = ∆(G) > 10.5 = ∆(G).
7
2
(13)

Proof. Upper bound b(G) ≤ 13. Let Ecut consist of all 7 edges incident to point 0A (0001) together
with the 6 remaining edges incident to the adjacent hyperplane 11B (1100, since 0001 · 1100 = 0).
(13)
(13)
Deleting Ecut isolates both 0A and 11B , so any 6-dominating set of G − Ecut must contain
{0A , 11B } plus 4 remaining vertices dominating (A\{0A })⊔(B \{11B }). Exhaustive verification in
Lean 4.36.0 (OV87.pg32_flag_cut13_destroys_all_6doms) and verify_ov87.py confirms that
zero 6-dominating sets survive, giving b(G) ≤ 13 (matching Proposition 1.1(a) for an adjacent
flag).
Lower bound b(G) ≥ 13. Suppose for contradiction that E ′ ⊆ E(G) has |E ′ | ≤ 12 and γ(G −
E ′ ) > 6. Let MA := maxa∈A degE ′ (a) and MB := maxb∈B degE ′ (b).
1. Isolation exclusion: If MA = 7 or MB = 7, then by Lemma 2.1(c) and Lemma 2.2(c),
|E ′ | ≥ 7 + b(G − x) = 7 + 6 = 13, contradiction. Thus 1 ≤ MA , MB ≤ 6.
2. Projective-line duality reduction: By Lemma 2.2(d) and the A ↔ B duality automorphism
of G, we may assume without loss of generality that E ′ kills all 35 projective lines in A.
3. Exact GL(4, 2) first-vertex orbit partition (15 regimes): Partition {1, . . . , 6}2 into Regime I
(MB ≥ MA ) and Regime II (MA > MB ).
 In Regime I, by GL(4, 2)-transitivity on B, assume degE ′ (0B ) = MB , while degE ′ (a) ≤
MB for all a ∈ A and degE ′ (b) ≤ MB for all b ∈ B. The stabilizer StabGL(4,2) (0B ) (order
∼
1,344) acts on the
 N (0B ) = PG(2, 2) as GL(3, 2) (order 168, kernel order 8),
P67 points
7
partitioning all k=1 k = 126 proper nonempty subsets into exactly 8 orbits: one
orbit each for MB ∈ {1, 2, 5, 6}, two for MB = 3 (collinear Fano line vs. independent
triple), and two for MB = 4 (complement of line vs. complement of independent triple).
 In Regime II (2 ≤ MA ≤ 6, MB ≤ MA − 1), by GL(4, 2)-transitivity on A, assume
degE ′ (0A ) = MA ; the identical GL(3, 2) action on N (0A ) yields 7 exact orbits (MA ∈
{2, 3, 4, 5, 6}), with degE ′ (a) ≤ MA and degE ′ (b) ≤ MA − 1.

4. Exact 2nd-vertex stabilizer refinement (11 + 15 = 26 subcases): Eleven of the 15 base orbits
(all 7 Regime II orbits plus MB ∈ {1, 5, 6} and MB = 4 comp-line in Regime I) close
directly; notably, for A : MA = 6 (MB ≤ 5) and A : MA = 5 (MB ≤ 4), the 35 projective
lines alone are already unsatisfiable at |E ′ | ≤ 12 (0 extra dominating sets needed). For the
four remaining Regime I orbits (MB = 4 comp-indep, MB = 3 line, MB = 3 indep, and
MB = 2), we split by maxb̸=0B degE ′ (b): either degE ′ (b) ≤ MB − 1 for all b ̸= 0B , or some
b2 ∈ B \ {0B } attains degE ′ (b2 ) = MB , which reduces by StabGL(4,2) (0B , NE ′ (0B )) (orders
48, 192, 48, 64) to 3, 2, 3, 3 exact orbits of B\{0B } (sizes summing to 14 in every case; Table 2).
All 1,344 incidence-preserving matrices and the exhaustiveness of this 26-subcase partition
are independently constructed and asserted from first principles inside verify_ov87_sat.py.
5. Dual-solver SAT and standard drat-trim/lrat-check certification: For every one of the 26
exhaustive subcases, verify_ov87_sat.py encodes the exact unpruned DIMACS CNF of: (i)
the fixed 0B or 0A edges, (ii) |E ′ | ≤ 12 and all vertex degree bounds via sequential counters,
5


Table 2: Complete 26-subcase dual-solver (CaDiCaL + Kissat) and standalone DRAT-verified
certification of b(I(PG(3, 2))) ≥ 13 at budget |E ′ | ≤ 12. All 26/26 subcases return UNSAT with
verified DRAT proofs.
Subcase (Orbit / 2nd-vertex refinement)

Rep. (0-idx)

Regime II (MA > MB , fixing a = 0A , 7 base orbits):
A : MA = 6 (MB ≤ 5)
{1, 3, 5, 7, 9, 11}
A : MA = 5 (MB ≤ 4)
{1, 3, 5, 7, 9}
A : MA = 4 comp-line
{1, 3, 7, 13}
A : MA = 4 comp-indep
{1, 3, 5, 7}
A : MA = 3 line
{1, 3, 5}
A : MA = 3 indep
{1, 3, 7}
A : MA = 2 (MB ≤ 1)
{1, 3}

(max dA , max d′B )

Core

(6, 5)
(5, 4)
(4, 3)
(4, 3)
(3, 2)
(3, 2)
(2, 1)

0
0
18
36
36
36
36

Regime I (MB ≥ MA , fixing b = 0B , 4 direct orbits + 15 refined subcases):
B : MB = 6 (MA ≤ 6)
{1, 3, 5, 7, 9, 11}
(6, 6)
B : MB = 5 (MA ≤ 5)
{1, 3, 5, 7, 9}
(5, 5)
B : MB = 4 comp-line
{1, 3, 7, 13}
(4, 4)
B : MB = 1 (MA ≤ 1)
{1}
(1, 1)
B : MB = 4 comp-indep [b ̸= 0 ≤ 3]
{1, 3, 5, 7}
(4, 3)
B : MB = 4 comp-indep [b2 ∈ {1, 7, 9}=4] (6+2+6)
{1, 3, 5, 7}
(4, 4)
B : MB = 3 line [b ̸= 0 ≤ 2]
{1, 3, 5}
(3, 2)
B : MB = 3 line [b2 ∈ {1, 7}=3] (12+2)
{1, 3, 5}
(3, 3)
B : MB = 3 indep [b ̸= 0 ≤ 2]
{1, 3, 7}
(3, 2)
B : MB = 3 indep [b2 ∈ {1, 5, 13}=3] (6+6+2)
{1, 3, 7}
(3, 3)
B : MB = 2 [b ̸= 0 ≤ 1]
{1, 3}
(2, 1)
B : MB = 2 [b2 ∈ {1, 5, 7}=2] (8+4+2)
{1, 3}
(2, 2)

Vars Verdict
912 UNSAT+DRAT
1,167 UNSAT+DRAT
1,498 UNSAT+DRAT
1,690 UNSAT+DRAT
1,716 UNSAT+DRAT
1,723 UNSAT+DRAT
1,700 UNSAT+DRAT

36
1,154 UNSAT+DRAT
36
1,516 UNSAT+DRAT
36
1,668 UNSAT+DRAT
54
1,822 UNSAT+DRAT
42
1,686 UNSAT+DRAT
14, 28, 28 1481–1606 3/3 UNSAT+DRAT
28
1,646 UNSAT+DRAT
28, 28 1687–1698 2/2 UNSAT+DRAT
28
1,655 UNSAT+DRAT
28, 28, 28 1660–1684 3/3 UNSAT+DRAT
42
1,738 UNSAT+DRAT
42, 42, 28 1708–1815 3/3 UNSAT+DRAT

(iii) all 35 projective-line killing clauses, and (iv) a small explicitly verified subset of 0 to 54
valid 6-dominating sets of G (each validated independently by bitmask domination check;
adding only a subset of dominating sets is a sound relaxation of the full bondage constraints).
Every subcase is certified UNSAT by CaDiCaL 1.9.5 and independently by Kissat 4.0.4.
Each CaDiCaL DRAT proof is independently verified and trimmed to an LRAT proof by the
standard drat-trim checker [8], re-verified by official lrat-check (and by our standalone
C++ checker src/drat_verify.cpp), and archived for independent checking by our purestdlib Python LRAT verifier src/verify_lrat_pure.py (Table 2, data/ov87_sat_cert.
json, data/ov87_lrat_manifest.json).
Hence no cut of size ≤ 12 exists, proving b(I(PG(3, 2))) = 13.

3

All-Dimension Binary Projective Dichotomies

Theorem 2.3 naturally asks whether I(PG(d, 2)) or its complement I(PG(d, 2)) produces counterexamples for higher dimensions d ≥ 4. We give the exact domination and vertex-criticality
classification for all d ≥ 2.
Theorem 3.1 (All-dimension projective-space dichotomy). Let d ≥ 2 be an integer, and let
I(PG(d, 2)) (∆ = 2d − 1) and I(PG(d, 2)) (∆ = 2d ) be the incidence graph and bipartite complement of PG(d, 2) on 2(2d+1 − 1) vertices.
(a) Incidence graphs I(PG(d, 2)): For d = 2 (the Heawood graph), γ(I(PG(2, 2))) = 4 and
I(PG(2, 2)) is not vertex-critical (b ≤ 3). For every d ≥ 3,

γ I(PG(d, 2)) = 6,
and I(PG(d, 2)) is 6-vertex-critical if and only if d = 3. In particular, for every d ≥ 4,
γ(I(PG(d, 2)) − x) = 6 and hence b(I(PG(d, 2))) ≤ ∆ = 2d − 1.
(b) Complementary graphs I(PG(d, 2)): For every d ≥ 2,


γ I(PG(d, 2)) = 2d
and
γ I(PG(d, 2)) − x = 2d − 1
6

∀ x ∈ V,


so the entire infinite family I(PG(d, 2)) is 2d-vertex-critical. At d = 2 this recovers the Fano
biplane G7 (b = 7 = 74 ∆). At d = 3 (∆ = 8, γ = 6), we have b(I(PG(3, 2)) − x) = 6 and
an explicit 14-edge cut, establishing only the upper bound b(I(PG(3, 2))) ≤ 14 (relative to
Teschner’s threshold 12; no lower bound exceeding 12 is proved here).
Proof. (a) For d ≥ 3, the proof of Lemma 2.2(a)–(b) applies verbatim: any projective line L =
{p1 , p2 , p1 + p2 } dominates all of Bd , any dual line L∗ dominates all of Ad , giving γ ≤ 6; conversely,
any D = DA ⊔ DB of size 5 has min(|DA |, |DB |) ≤ 2, and any 2 points miss 2d−1 ≥ 4 > 3
hyperplanes (and 1 point misses 2d > 4), so γ(I(PG(d, 2))) = 6. Now delete a point x ∈ Ad
and suppose D = DA ⊔ DB of size 5 dominates I(PG(d, 2)) − x. If |DA | ≤ 2, then DA misses
at least 2d−1 ≥ 4 > |DB | hyperplanes in Bd (none of which was deleted). Thus |DA | ≥ 3 and
|DB | ≤ 2. Then DB misses at least 2d−1 points of Ad , which must all lie in DA ∪ {x} (of size
|DA | + 1 ≤ 4 when |DB | = 2, or 5 when |DB | = 1 where DB misses 2d ≥ 8 points). For d ≥ 4,
2d−1 ≥ 8 > 4 (OV87.pg_inc_non_vc_d_ge_4), so no 5-dominating set exists; by Lemma 2.1(a),
b(I(PG(d, 2))) ≤ ∆. At d = 3, 23−1 = 4 = 3 + 1, and Lemma 2.2(c) gives 6-vertex-criticality.
(b) Let D = DA ⊔ DB be any dominating set of I(PG(d, 2)), with rA := dim(span(DA )) and
rB := dim(span(DB )), and set a := d + 1 − rA ≥ 0 and b := d + 1 − rB ≥ 0. A hyperplane h ∈ Bd is
⊥ \ {0} (of cardinality 2a − 1 and dimension a). Since D ⊇ D ⊥ \ {0},
undominated by DA iff h ∈ DA
B
A
we have both |DB | ≥ 2a − 1 and, because increasing the F2 -rank from a to rB requires at least
⊥,
max(0, rB − a) additional vectors outside DA
|DB | ≥ (2a − 1) + max(0, rB − a),

|DA | ≥ (2b − 1) + max(0, rA − b).

Note rB − a = rA − b = d + 1 − a − b. By the elementary inequality 2t ≤ 2t for all t ∈ Z≥0 (with
equality iff t ∈ {1, 2}, proved inductively in OV87.two_mul_le_pow_two and OV87.two_mul_eq_
pow_two_iff):
 If a+b ≤ d+1, then |DA |+|DB | ≥ (2a −1)+(2b −1)+2(d+1−a−b) = 2d+(2a −2a)+(2b −2b) ≥
2d (Lean: pg_comp_rank_dom_lb).
 If a + b ≥ d + 2, then |DA | + |DB | ≥ (2a − 1) + (2b − 1) ≥ 2a + 2b − 2 ≥ 2d + 2 > 2d (Lean:
pg_comp_rank_dom_lb_high).

Thus γ(I(PG(d, 2))) ≥ 2d. Equality holds by taking a = b = 1: choose a basis {e1 , . . . , ed+1 }
with dual basis {e∗1 , . . . , e∗d+1 }; then DA = {e1 , . . . , ed } misses only e∗d+1 , and DB =
of Fd+1
2
∗
{e2 , . . . , e∗d+1 } misses only e1 ∈ DA , so |DA ⊔ DB | = 2d.
For 2d-vertex-criticality, fix x = e1 ∈ Ad by GL(d + 1, 2)-transitivity. For d = 2, DA =
{e2 , e1 + e2 } and DB = {e∗3 } dominate I(PG(2, 2)) − e1 (size 3). For d ≥ 3, exploit the second
equality case a = b = 2: let W := {e∗d , e∗d+1 , e∗d + e∗d+1 } (size 3, rank 2), and set
DB := W ∪ {e∗3 , . . . , e∗d−1 }

(|DB | = d, rank d − 1),

DA := {e2 , e1 + e2 , e3 , . . . , ed−1 }

(|DA | = d − 1, rank d − 1).

⊥ \ {0} = W ⊆ D and D ⊥ \ {0} = {e , e , e + e } = {x} ∪ {e , e + e } ⊆ {x} ∪ D , so
Then DA
1 2 1
2
2 1
2
B
A
B
DA ⊔ DB dominates I(PG(d, 2)) − x with size 2d − 1. At d = 3, verify_ov87.py and exact RC2
certify 175 size-5 dominating sets of I(PG(3, 2)) − 0A , b(I(PG(3, 2)) − 0A ) = 6, and an explicit
14-edge cut leaving 0 surviving 6-dominating sets.

4

Global Minimum Order n = 14 Over All Finite Graphs

We now give a completely self-contained proof (covering both bipartite and non-bipartite graphs)
that no graph on n ≤ 13 vertices violates Teschner’s bound, resolving Open Problem 2 of [1].
Lemma 4.1 (Component reduction, γ ≤ 2 exclusion, and analytic degree barriers). Let G be
a nonempty finite simple graph on n vertices with maximum degree ∆ and b(G) ≥ breq (∆) :=
⌊ 23 ∆⌋ + 1.
7


(a) Component reduction: If G = G1 ⊔ · · · ⊔ Gk into connected components, then b(G) =
mini:E(Gi )̸=∅ b(Gi ), so passing to a component attaining b(G) preserves b(Gi ) ≥ breq (∆) ≥
breq (∆(Gi )) with n(Gi ) ≤ n. Hence we may assume G is connected.
(b) γ-vertex-criticality and γ(G) ≥ 3: Every such graph G is γ-vertex-critical and satisfies
γ(G) ≥ 3.
(c) Minimum-degree and local pair barriers: Assuming G connected, δ(G) ≥ ⌊∆/2⌋ + 2
(forcing ∆ ≥ 3). Moreover, every pair u, v with 1 ≤ distG (u, v) ≤ 2 satisfies deg(u)+deg(v) ≥
breq (∆)+1, and every edge uv ∈ E(G) satisfies |N (u)∩N (v)| ≤ deg(u)+deg(v)−1−breq (∆).
(d) Order barrier: breq (∆) ≤ n − 2; in particular, n ≤ 13 forces ∆ ∈ {3, 4, 5, 6, 7}.
P
Proof. (a) Since γ(G − E ′ ) = ki=1 γ(Gi − (E ′ ∩ E(Gi ))), strictly increasing γ(G) requires strictly
increasing γ(Gi ) for at least one nonempty component Gi , giving b(G) = minE(Gi )̸=∅ b(Gi ).
(b) Because b(G) ≥ ⌊ 23 ∆⌋ + 1 ≥ ∆ + 1 > ∆, Lemma 2.1(c) implies that G is γ-vertex-critical. If
γ(G) = 1, deleting any vertex from a nonempty graph (n ≥ 2) cannot reduce γ to 0, contradiction.
Suppose γ(G) = 2. Then γ(G − x) = 1 for every x ∈ V (G), meaning G − x contains a vertex
yx adjacent to all of V \ {x, yx }; since γ(G) = 2, xyx ∈
/ E(G), so x is the unique non-neighbor
of yx in G (hence deg(yx ) = n − 2). In particular, if yx = yz then x = z (both being the unique
non-neighbor of yx ), so x 7→ yx is injective and hence bijective on the finite set V (G). Thus every
vertex u ∈ V (G) equals yz for some z, so every vertex has degree n − 2 = ∆ and a unique nonneighbor (i.e. yyx = x and G is 1-regular, giving G ∼
= K2m − M for some m ≥ 2). Deleting all ∆
edges incident to x plus one edge yx z (z ∈
/ {x, yx }) isolates x (forcing x ∈ D for any 2-dominating
set D = {x, w}): if w = yx then z is undominated, and if w ̸= yx then w’s unique non-neighbor
yw ∈
/ {x, w} is undominated. Hence b(G) ≤ ∆ + 1 ≤ 23 ∆ for all ∆ ≥ 2 (and b(K2 ) = 1 ≤ 32 ),
contradicting b(G) ≥ breq (∆). Thus γ(G) ≥ 3.
(c) The pair inequalities follow directly from Proposition 1.1(a)–(b). For the minimum-degree
bound, let v ∈ V have deg(v) = δ(G); since G is connected and nonempty, v has at least one
neighbor w, which satisfies deg(w) ≤ ∆. Applying (1) to the edge vw gives breq (∆) ≤ b(G) ≤
δ(G) + ∆ − 1, whence δ(G) ≥ breq (∆) − ∆ + 1 = ⌊∆/2⌋ + 2. For ∆ ≤ 2, ⌊∆/2⌋ + 2 > ∆
(OV87.global_min_order_delta_ge_3), impossible.
(d) Fix u with deg(u) = ∆, let R := V \ N [u] (|R| = n − 1 − ∆), and pick any v ∈ N (u).
By (c), the number of neighbors of v in R is
|N (v) ∩ R| = deg(v) − 1 − |N (u) ∩ N (v)| ≥ breq (∆) − ∆.
If |N (v) ∩ R| = |R|, then {u, v} dominates G, contradicting γ(G) ≥ 3. Hence n − 1 − ∆ =
|R| ≥ breq (∆) − ∆ + 1, i.e. breq (∆) ≤ n − 2. For n ≤ 13, breq (∆) ≤ 11 forces ∆ ≤ 7 (Lean:
global_min_order_delta_le_7).
Theorem 4.2 (Global minimum order n = 14 over all finite graphs). Every nonempty finite simple
graph G on n ≤ 13 vertices (bipartite or non-bipartite) satisfies Teschner’s bound b(G) ≤ 32 ∆(G).
Consequently, the 14-vertex Fano biplane G7 attains the exact global minimum order n = 14 among
all counterexamples to Teschner’s conjecture.
Proof. Suppose G is a connected counterexample on n ≤ 13 vertices. By Lemma 4.1, ∆ ∈
{3, 4, 5, 6, 7} and breq (∆) ≤ n − 2, leaving 15 strictly feasible (∆, n) buckets (and for completeness
of the OEIS triangle-free cross-check we also tabulate the two regular boundary cases (3, 6) and
(4, 8), giving 17 tabulated buckets in Table 3):
 ∆ = 3 (breq = 5, δ = 3, triangle-free by Lemma 4.1(c), n even): n ∈ {8, 10, 12} (plus
boundary n = 6).
 ∆ = 4 (breq = 7, δ = 4, triangle-free): n ∈ {9, 10, 11, 12, 13} (plus boundary n = 8).

8


 ∆ = 5 (breq = 8, δ ≥ 4, no two deg-4 vertices at dist ≤ 2, (5, 5)-edges in ≤ 1 triangle,
(4, 5)-edges triangle-free): n ∈ {10, 11, 12, 13} (4 buckets).
 ∆ = 6 (breq = 10, δ ≥ 5, no two deg-5 vertices at dist ≤ 2, (6, 6)-edges in ≤ 1 triangle,
(5, 6)-edges triangle-free): n ∈ {12, 13} (2 buckets).
 ∆ = 7 (breq = 11, δ ≥ 5, deg(u) + deg(v) ≥ 12 at dist ≤ 2): n = 13 (1 bucket).

Part I: ∆ ∈ {3, 4} (all connected triangle-free d-regular graphs on n ≤ 13, both bipartite and
non-bipartite). In src/verify_ov87_nonbip_n13.cpp, fix a root vertex 0 with N (0) = {1, . . . , d}
(lossless by relabeling); because G is triangle-free, N (1) \ {0} is a (d − 1)-subset disjoint from N [0],
which we label {d + 1, . . . , 2d − 1} (lossless by relabeling V \ N [0]); finally, permuting {2, . . . , d}
orders the bitmasks of N (2) \ {0}, . . . , N (d) \ {0} non-decreasingly (lossless because N (1) \ {0}
already has the minimum possible (d − 1)-bitmask). Deduplicating every connected leaf by exact
backtracking graph isomorphism (no 1-WL hash collision) reproduces the exact published counts
of all connected triangle-free d-regular graphs on n ≤ 13: 1, 2, 6, 22 for d = 3 (n = 6, 8, 10, 12;
OEIS A014371) and 1, 0, 2, 2, 12, 31 for d = 4 (n = 8, . . . , 13; Meringer [4] / OEIS A058275),
independently confirming completeness of the enumeration (Table 3).
Across all 79 unlabeled connected triangle-free 3- and 4-regular graphs on n ≤ 13 vertices,
exactly eight are γ-vertex-critical with γ ≥ 3 (4 bipartite and 4 non-bipartite):
1. (∆, n) = (3, 8): Möbius ladder M8 (non-bipartite, γ = 3), explicit 4-edge cut (b(M8 ) ≤ 4 < 5;
exact b = 4 via RC2).
2. (∆, n) = (3, 12): three bipartite cubic graphs (γ = 4), each admitting an explicit 4-edge cut
(b ≤ 4 < 5; exact b = 4 via RC2).
3. (∆, n) = (4, 12): one bipartite quartic graph, one twin-pair non-bipartite quartic graph
(4,a)
G12 , and Chvátal’s graph (all γ = 4), each admitting an explicit 6-edge cut (b ≤ 6 < 7;
exact b = 6 via RC2).
(4)

4. (∆, n) = (4, 13): unique non-bipartite quartic triangle-free graph G13 (γ = 4), explicit 5-edge
cut (b ≤ 5 < 7; exact b = 5 via RC2).
All eight explicit edge cuts are independently checked by bitmask exhaustion in verify_ov87.py,
proving b(G) < breq (∆) for every survivor.
Part II: ∆ ∈ {5, 6, 7} (all graphs on n ≤ 13, both bipartite and non-bipartite). We establish
zero survivors by two completely independent methods:
 Exact C++ enumeration (verify_ ov87_ nonbip_ n13. cpp ): Fix 0 of degree ∆ with N (0) =
{1, . . . , ∆} and R = V \ N [0], each ordered non-increasingly by target degree (lossless). For
∆ ∈ {5, 6}, Lemma 4.1(c) gives |N (0) ∩ N (i)| ≤ ∆ + deg(i) − 1 − breq (∆) ∈ {0, 1} (and = 0
whenever deg(i) < ∆), so G[N (0)] is a matching of some size 0 ≤ m0 ≤ ⌊c∆ /2⌋ on the c∆
degree-∆ vertices of N (0); the enumerator branches exhaustively over all matching sizes m0
(for each fixed m0 , the matching is unique up to permuting equal-degree vertices in N (0)),
and before any edges enter R, permuting equal-degree blocks of R canonically places N (1)∩R
as a prefix of each block. No leaf across all 7 buckets (728,944 valid leaves) is connected and
γ-vertex-critical with γ ≥ 3.
 Independent pure Boolean SAT + Kissat + drat-trim/lrat-check verification (src/
verify_ ov87_ n13_ sat. py ): Using only lossless vertex-0 normalization (N (0) =
{1, . . . , ∆}) and non-increasing degree ordering inside N (0) and R (zero matching or
N (1)-prefix assumptions), we encode the degree
bounds, Proposition 1.1(a)–(b), and

γ(G) ≥ 3 directly as a DIMACS CNF over n2 ≤ 78 edge variables. For ∆ = 7 (n = 12, 13),
∆ = 6 (n = 11, 12, 13), and ∆ = 5 (n = 9, 10, 11), the base CNF is directly UNSAT. For ∆ = 5
(n = 12, 13), splitting exhaustively into (γ = 3 and γ-vertex-critical: ∀x, γ(G − x) ≤ 2)

9


Table 3: Complete exact-isomorphism and dual-SAT/DRAT census of all 17 feasible (∆, n) buckets on n ≤ 13 vertices (both bipartite and non-bipartite; data/nonbip n13 census.txt and
data/ov87 n13 sat cert.json).
∆

n breq Exact conn. iso (OEIS)

3
6
3
8
3
10
3
12
4 8, 9, 10, 11
4
12
4
13
5
10, 11
5
12, 13
6
12, 13
7
13

5
5
5
5
7
7
7
8
8
10
11

All VC (γ ≥ 3) max b Outcome / Independent check

1 (1 bip, 0 non-bip)
0
2 (1 bip, 1 non-bip)
1 non-bip
6 (2 bip, 4 non-bip)
0
22 (5 bip, 17 non-bip)
3 bip
1, 0, 2, 2
0
12 (4 bip, 8 non-bip) 1 bip, 2 non-bip
31 (0 bip, 31 non-bip)
1 non-bip
0 leaves
0
3,412; 725,532 leaves
0
0 leaves
0
0 leaves
0

—
4
—
4
—
6
5
—
—
—
—

OEIS A014371 match (K3,3 , γ = 2)
OEIS A014371; M8 (4 < 5)
OEIS A014371 match
OEIS A014371; 3 bip (4, 4, 4 < 5)
OEIS A058275 match
(4,a)
OEIS A058275; bip, G12 , Chvátal (6 < 7)
(4)
OEIS A058275; G13 (5 < 7)
Base CNF UNSAT+Kissat+DRAT
(γ=3 VC) ∪ (γ≥4) UNSAT+Kissat+DRAT
Base CNF UNSAT+Kissat+DRAT
Base CNF UNSAT+Kissat+DRAT

versus (γ ≥ 4: no 3-set dominates V ) yields UNSAT on all four formulas. All 12/12 CNFs are
certified UNSAT by CaDiCaL 1.9.5 and Kissat 4.0.4, with 12/12 LRAT proofs verified by
official drat-trim/lrat-check (data/ov87_lrat_manifest.json).
Thus no nonempty counterexample to (3) exists on n ≤ 13 vertices, proving n = 14 (G7 ) is the
exact global minimum order.

5

All-v ≥ 17 Rigidity of C4 -Free Cubic Complements and rRegular Uniqueness

Finally, we resolve Open Problem 1 of [1] analytically for all v ≥ 17, and prove that r = 3 is the
unique regularity among all C4 -free r-regular bipartite complements with b(GH ) > ∆(GH ).
Lemma 5.1 (Self-contained structural barriers for C4 -free cubic bipartite complements). Let H
be any C4 -free 3-regular bipartite graph on A ⊔ B (|A| = |B| = v ≥ 7), and let GH := Kv,v \ E(H)
(∆(GH ) = v − 3). Then:
(a) γ(GH ) = 4 and γ(GH − x) = 3 for every x ∈ V (GH ).
(b) For every a∗ ∈ A, GH − a∗ has exactly three 3-dominating sets Da∗ (b∗i ) := {b∗i , ui , vi } (i =
1, 2, 3), where NH (a∗ ) = {b∗1 , b∗2 , b∗3 } and NH (b∗i ) = {a∗ , ui , vi }; moreover, b(GH − a∗ ) = 3
(and symmetrically b(GH − b∗ ) = 3), whence b(GH ) ≤ ∆(GH ) + 3 = v.
(c) Any edge set E ′ ⊆ E(GH ) with |E ′ | ≤ v−1 and γ(GH −E ′ ) > 4 satisfies 3 ≤ MA , MB ≤ v−4,
where MA := maxa∈A degE ′ (a) and MB := maxb∈B degE ′ (b).
Proof. (a) For any a ∈ A, the A-star S(a) := {a} ∪ NH (a) has size 4: a dominates B \ NH (a), and
every a′ ∈ A \ {a} satisfies |NH (a′ ) ∩ NH (a)| ≤ 1 (by C4 -freeness), so a′ has at least 2 neighbors
in NH (a) within GH . Thus γ(GH ) ≤ 4. Conversely, any 3-set D = DA ⊔ DB with |DA | = 0 or
|DB | = 0 misses v − 3 ≥ 4 vertices, while if |DA | = 1, |DB | = 2 (or symmetrically (2, 1)) the lone
vertex in DA misses 3 > 2 vertices of B. Hence γ(GH ) = 4. For GH − a∗ , taking b∗1 ∈ NH (a∗ )
with NH (b∗1 ) = {a∗ , u1 , v1 }, C4 -freeness gives NH (u1 ) ∩ NH (v1 ) = {b∗1 }, so {b∗1 , u1 , v1 } dominates
GH − a∗ ; no 2-set can dominate GH − a∗ (same miss counts ≥ 3 > 1), so γ(GH − a∗ ) = 3.
(b) Let D = DA ⊔ DB be any 3-dominating set of GH − a∗ . As in (a), (3, 0), (0, 3), and
(1, 2) fail, forcing |DA | = 2, |DB | = 1, say DB = {b}. To dominate A \ {a∗ }, we need NH (b) \
{a∗ } ⊆ DA , forcing a∗ ∈ NH (b) (so b = b∗i for some i ∈ {1, 2, 3}) and DA = {ui , vi }. Thus
Da∗ (b∗1 ), Da∗ (b∗2 ), Da∗ (b∗3 ) are the only three 3-dominating sets of GH − a∗ . Deleting one nonH-edge (xi , b∗i ) (xi ∈ A \ {a∗ , ui , vi }) for each i = 1, 2, 3 kills all three, giving b(GH − a∗ ) ≤ 3.
10


Conversely, an edge e = (x, y) ∈ E(GH − a∗ ) can kill Da∗ (b∗i ) only if either (1) y = b∗i and
x ∈
/ {a∗ , ui , vi }, or (2) x ∈ {ui , vi } and y ∈ NH ({ui , vi } \ {x}) \ {b∗i }. By C4 -freeness, the sets
{ui , vi } (i = 1, 2, 3) are pairwise disjoint, so no edge satisfies (2) for two indices; clearly no edge
satisfies (1) for two indices; and an edge satisfying (1) for b∗j and (2) for b∗i (j ̸= i) would require
b∗j ∈ NH (vi ), forming the 4-cycle a∗ − b∗i − vi − b∗j − a∗ in H, impossible. Hence the three killer edge
sets are pairwise disjoint, so b(GH − a∗ ) = 3. Lemma 2.1(b) then gives b(GH ) ≤ (v − 3) + 3 = v.
(c) If MA = v −3 = ∆, isolating a vertex x of degree v −3 requires |E ′ | ≥ (v −3)+b(GH −x) = v
by Lemma 2.1(c) and (b), contradiction; thus MA , MB ≤ v − 4. Now suppose for contradiction
that MA ≤ 2, and partition A = A0 ⊔ A1 ⊔ A2 where Ak := {a ∈ A : degE ′ (a) = k}. Subtracting
|A1 | + 2|A2 | = |E ′ | ≤ v − 1 from |A0 | + |A1 | + |A2 | = v gives
|A0 | = v − |E ′ | + |A2 | ≥ 1 + |A2 |.
For each a ∈ A0 , degE ′ (a) = 0 implies a still dominates B \ NH (a) in GH − E ′ , so the 4-set
S(a) = {a} ∪ NH (a) fails to dominate GH − E ′ only if some a′ ∈ A \ {a} loses all of its ≥ 2
GH -edges to NH (a). Because degE ′ (a′ ) ≤ MA ≤ 2, this forces a′ ∈ A2 and NE ′ (a′ ) ⊆ NH (a) with
|NE ′ (a′ )| = 2. By C4 -freeness of H, any 2-element subset NE ′ (a′ ) ⊂ B has at most one common
H-neighbor in A, so each a′ ∈ A2 can kill at most one star S(a) (a ∈ A0 ). Hence at most |A2 | stars
among {S(a) : a ∈ A0 } are killed, contradicting |A0 | ≥ 1 + |A2 |. Thus MA ≥ 3, and by A ↔ B
symmetry MB ≥ 3.
Theorem 5.2 (All-v ≥ 17 cubic rigidity and sharp r-regular uniqueness). Let H be a C4 -free
r-regular bipartite graph with bipartition A ⊔ B (|A| = |B| = v), and define GH := Kv,v \ E(H)
(so ∆(GH ) = v − r).
(a) All-v ≥ 17 rigidity (r = 3): For every integer v ≥ 17 and every C4 -free 3-regular bipartite
graph H on v + v vertices,
b(GH ) = ∆(GH ) + 3 = v.
(b) Sharp r-regular uniqueness (r ̸= 3): For r = 2 (v ≥ 6), γ(GH ) = γ(GH − x) = 3 for
every x; for every r ≥ 4 (forcing v ≥ r2 −r +1 ≥ 13 by C4 -freeness), γ(GH ) = γ(GH −x) = 4
for every x. Hence GH is γ-vertex-critical if and only if r = 3, and b(GH ) ≤ ∆(GH ) holds
unconditionally for all r ̸= 3.
Proof. (a) By Lemma 5.1(a)–(c), γ(GH ) = 4, b(GH ) ≤ v, and any edge set E ′ ⊆ E(GH ) with
|E ′ | ≤ v − 1 and γ(GH − E ′ ) > 4 satisfies 3 ≤ MA , MB ≤ v − 4. For each vertex x, let M (x) :=
NH (x) ⊔ NE ′ (x) be its non-neighbors in GH − E ′ , and set dA (a) := degE ′ (a) and dB (b) := degE ′ (b).
By A ↔ B symmetry, assume MA ≥ MB . Fix a∗ ∈ A with dA (a∗ ) = MA , let S := NGH −E ′ (a∗ ) ⊆ B
be the surviving neighbors of a∗ , and set
s := |S| = v − 3 − MA ≥ 1,

E ′′ := E ′ \ E(a∗ ),

q := |E ′′ | = |E ′ | − MA ≤ s + 2.

Recall that {a1 , a2 , b1 , b2 } dominates GH −E ′ whenever M (a1 )∩M (a2 ) = ∅ and M (b1 )∩M (b2 ) = ∅.
Case 1: Quadratic convexity closure. A pair {a1 , a2 } ⊂ A fails
1) ∩ M
 (a2 ) = ∅ only
P M (a
3+dB (b)
if witnessed by some b ∈ B with {a1 , a2 } ⊆ M (b), so at most
b∈B
2 P pairs in A are

P
P
3+dB (b)
′
2
2
bad. Since 2 b∈B
=
2
P6v + 5|E | + b∈B dB (b) , and the maximum of b∈B dB (b) over
0 ≤ dB (b) ≤ MB ≤ MA with
dB (b) ≤ v − 1 is
Q(v − 1, MA ) := tMA2 + ρ2 ≤ MA (v − 1)

(v − 1 = tMA + ρ, 0 ≤ ρ < MA ),

both a good pair {a1 , a2 } ⊂ A and (symmetrically) a good pair {b1 , b2 } ⊂ B exist whenever
6v + 5(v − 1) + Q(v − 1, MA ) < v(v − 1).

(4)

For v ≥ 19 and s ≥ 9 (MA ≤ v − 12), (4) holds via the linear bound Q(v − 1, MA ) ≤ (v − 12)(v − 1)
(OV87.all_v_ge_19_case1). For v ∈ {17, 18} and s ≥ 8, (4) holds directly via Q(v − 1, MA ) (e.g.
at v = 17, s = 8, MA = 6: 102 + 80 + (62 + 62 + 42 ) = 270 < 272; checked in OV87.v17_v18_
refined_closure).
Case 2: S-pairing closure (1 ≤ s ≤ 8 for v ≥ 19, and 1 ≤ s ≤ 7 for v ∈ {17, 18}).
11


 Good pair in A \ {a∗ }: Each b ∈ B has |M (b) \ {a∗ }| ≤ 3 + dE ′′ (b), with |M (b) \ {a∗ }| =
2+dE ′′ (b) for the three vertices b ∈ NH (a∗ ). Hence the number of bad pairs {a1 , a2 } ⊂ A\{a∗ }
satisfies
X
X |M (b) \ {a∗ }|
≤ 6(v − 3) + 6 + 5q +
dE ′′ (b)2 ≤ 6v − 12 + 5q + q 2 .
2
2
b∈B

b∈B

Since 6v − 12 + 5q + q 2 < (v − 1)(v − 2) holds for all v ≥ 19, 1 ≤ s ≤ 8 (Lean: all_v_ge_19_
case2a) and for v ∈ {17, 18}, 1 ≤ s ≤ 7 (v17_v18_refined_closure), there exists a good
pair {a1 , a2 } ⊂ A \ {a∗ } dominating all of B.
 Good pair {b1 , b2 } ⊂ B with b1 ∈ S: For any b1 ∈ S, we have a∗ ∈
/ M (b1 ), so {b1 , b2 }
dominates all of A (including a∗ ) iff no a ∈ M (b1 ) ⊆ A \ {a∗ } lies in M (b2 ). We split into
two subcases according to whether S contains a vertex incident to no edge of E ′′ :

(i) Some b1 ∈ S has dE ′′ (b1 ) = 0: Then M (b1 ) = NH (b1 ) (size 3), and each a ∈ NH (b1 )
blocks at most |M (a) \ {b1 }| = 2 + dE ′′ (a) vertices b2 ∈ B \ {b1 }. Hence at most
X
(2 + dE ′′ (a)) ≤ 6 + q
a∈NH (b1 )

vertices b2 ∈ B \ {b1 } are blocked. Since 6 + q < v − 1 for all v ≥ 19, s ≤ 8 (Lean:
all_v_ge_19_case2b_clean) and v ∈ {17, 18}, s ≤ 7 (v17_v18_refined_closure), a
good partner b2 ∈ B \ {b1 } exists.
P
(ii) Every b1 ∈ S has dE ′′ (b1 ) ≥ 1: Set qS := b1 ∈S dE ′′ (b1 ) ≥ s; since q ≤ s + 2, we have
(qS − s) + (q − qS ) = q − s ≤ 2.
′′
– If s = 1, then q ≤ 3 and
P S = {b1 }. For dE (b1 )P≤ 2, the number of blocked
′′
b2 ∈ B \ {b1 } is at most a∈NH (b1 ) (2 + dE (a)) + a∈N ′′ (b1 ) (2 + dE ′′ (a)) = 6 +
E
P
P
3dE ′′ (b1 ) + a∈NH (b1 ) dE ′′ (a) + a∈N ′′ (b1 ) (dE ′′ (a) − 1) ≤ 6 + 2dE ′′ (b1 ) + q ≤ 13. If
E
dE ′′ (b1 ) = 3 = q, all 3 edges of E ′′ hit b1 and must destroy the three 3-dominating
triples Da∗ (b∗i ) = {b∗i , ui , vi } of Lemma 5.1(b); an edge (ui , b1 ) kills Da∗ (b∗i ) only
when b1 ∈ NH (vi ), forcing NH (b1 ) = {v1 , v2 , v3 } and NE ′′ (b1 ) = {u1 , u2 , u3 }, where
each ui shares b∗i with vi , so the number of blocked b2 is at most 6 + 3 · 2 = 12 ≤ 13.
Since 13 < v − 1 for all v ≥ 15, a good b2 exists.
– If s ≥ 2, note that dB (b) ≤ 1 + (qS − s) for b ∈ S, dB (b) ≤ 1 + (q − qS ) for
b ∈ NE ′ (a∗ ), and dB (b) ≤ q − qS for b ∈ NH (a∗ ). Since MB ≥ 3 (by Lemma 5.1(c))
and (qS − s) + (q − qS ) ≤ 2, there are only two possibilities:
* qS − s = 2 and q − qS = 0: then zero edges of E ′′ hit B \ S, and some b0 ∈ S has
dE ′′ (b0 ) = 3 while every b1 ∈ S \ {b0 } (s − 1 ≥ 1 vertices) has dE ′′ (b1 ) = 1 with
unique E ′′ -neighbor a0 ∈ A \ {a∗ }. For such b1 , a vertex b2 ∈ B \ S is blocked
only if b2 ∈ NH (a) for some a ∈ NH (b1 ) ⊔ {a0 } (at most 3 · 2 + 3 = 9 vertices
in B \ S). Since 9 < v − s holds for all v ≥ 17, s ≤ 7 and v ≥ 19, s ≤ 8, a good
b2 ∈ B \ S exists.
* qS − s = 0 and q − qS = 2: then every b1 ∈ S has dE ′′ (b1 ) = 1, and both edges of
E ′′ \ S must hit the same vertex b0 ∈ NE ′ (a∗ ) (otherwise MB ≤ 2). Thus every
b2 ∈ (B \ S) \ {b0 } (size v − s − 1) has dE ′′ (b2 ) = 0, so at most 9 such vertices are
blocked by b1 , leaving at least (v − s − 1) − 9 = v − s − 10 good partners (strictly
positive whenever v − s > 10, covering all v ≥ 19, s ≤
P 8 and v ≥ 17, s ≤ 6).
In the sole boundary case (v, s) = (17, 7), we have
b1 ∈S |NH (b1 )| = 21 >
16 = |A \ {a∗ }|, so by the pigeonhole principle some a′ ∈ A \ {a∗ } has at least
two H-neighbors in S; choosing b1 ∈ NH (a′ ) ∩ S yields |NH (a′ ) ∩ (B \ S)| ≤ 1,
reducing the blocked count in (B \ S) \ {b0 } to at most 5 + 3 = 8 < 9 = v − s − 1.

12


In every case {a1 , a2 , b1 , b2 } dominates GH − E ′ , contradiction. Thus b(GH ) = v = ∆(GH ) + 3.
(b) If r = 2 and H is C4 -free, then H is a disjoint union of even cycles of length ≥ 6, so v ≥ 6.
For any x ∈ A, choosing a1 ∈ A\{x} makes {a1 }∪NH (a1 ) a 3-set disjoint from {x} that dominates
both GH and GH − x (since H is C4 -free, the two vertices of NH (a1 ) share only a1 in H), giving
γ(GH ) ≤ 3 and γ(GH − x) ≤ 3. Conversely, any 2-set D = DA ⊔ DB fails to dominate either GH
or GH − x: if |DA | = 1, |DB | = 1 then DA misses 2 > 1 vertices of B; if |DA | = 0 then DB misses
v − 2 ≥ 4 vertices of B; if |DB | = 0 then DA misses at least v − 3 ≥ 3 vertices of A \ {x}. Hence
γ(GH ) = γ(GH − x) = 3, and b(GH ) ≤ ∆(GH ) by Lemma 2.1(a).
If r ≥ 4 and H is C4 -free, then every vertex a ∈ A has r neighbors in B whose remaining r − 1
neighbors in A are pairwise distinct, forcing v ≥ 1 + r(r − 1) ≥ 13. For any x ∈ A, choosing a P4 path a2 −b1 −a1 −b2 in H disjoint from {x} (possible since v ≥ 13 and r ≥ 4, so H −x has minimum
degree ≥ r − 1 ≥ 3), C4 -freeness gives NH (a1 ) ∩ NH (a2 ) = {b1 } and NH (b1 ) ∩ NH (b2 ) = {a1 }, so
{a1 , a2 , b1 , b2 } dominates both GH and GH − x, giving γ(GH ) ≤ 4 and γ(GH − x) ≤ 4. Conversely,
let D = DA ⊔ DB be any 3-set in GH or in GH − x (x ∈ A). If |DA | = 0 or |DB | = 0, D misses at
least v − 4 ≥ 9 vertices in its own part. If |DA | = 1, |DB | = 2, the vertex of DA misses r ≥ 4 > 2
vertices of B. If |DA | = 2, |DB | = 1, the unique vertex b1 ∈ DB misses r ≥ 4 vertices of A, whereas
|DA | = 2 < 4 (in GH ) and |DA ∪ {x}| = 3 < 4 (in GH − x), leaving at least 1 vertex of A \ {x}
undominated. Hence γ(GH ) = γ(GH − x) = 4, and Lemma 2.1(a) gives b(GH ) ≤ ∆(GH ).

6

Verification Artifacts and Open Problems

To make the computational and formal components transparent and independently auditable, all
artifacts are organized across five layers with explicit scope boundaries:
1. Zero-import Lean 4.36.0 kernel file: lean/OV87PG32BondageAndGlobalMinOrder.lean
contains 27/27 theorems compiled under lean -DwarningAsError=true with zero
imports, zero sorry, zero native decide, and zero Classical.choice (axioms ⊆
{propext, Quot.sound}, every theorem audited in data/lean_axioms_audit.txt). Scope:
kernel-checks the decidable d = 3 finite-geometry properties (I(PG(3, 2)) regularity, 35 lines,
γ = 6, 6-vertex-criticality, the 13-edge flag cut, and I(PG(3, 2)) parameters), the inductive
all-d inequality 2t ≤ 2t and rank lower bound, d ≥ 4 non-criticality, and the arithmetic
closure inequalities for Theorems 4.2 and 5.2; it does not formalize the SAT reduction,
DRAT verification, or n ≤ 13 graph enumeration.
2. Pure-stdlib integer Python verifier (src/verify_ov87.py, tests/test_ov87.py): Exact integer arithmetic (AST=(0,0,0)), verifying I(PG(3, 2)) (including the 4,585+105+105 =
4,795 type split), I(PG(3, 2)), all 1,344 matrices of StabGL(4,2) (0B ), PG(4, 2) witnesses,
v ∈ [17, 100] closure, PG(2, 3) r = 4 non-criticality, and bitmask exhaustion of all 8 optimal cuts on the n ≤ 13 γ-vertex-critical survivors (data/ov87_results.json, SHA-256
prefix 423816295c1f0475).
3. Dual-solver SAT and drat-trim/lrat-check certifiers for Theorems 2.3 and 4.2
(src/verify_ov87_sat.py, src/verify_ov87_n13_sat.py, src/verify_lrat_pure.py,
src/drat_verify.cpp): Independently constructs all 1,344 matrices of StabGL(4,2) (0B ) to
verify exhaustiveness of the 26-subcase partition, certifies b(I(PG(3, 2)) − 0A ) = 6 via RC2,
validates every core 6-dominating set, and proves all 38/38 CNFs (26/26 for Theorem 2.3 plus
12/12 for ∆ ∈ {5, 6, 7}, n ≤ 13 in Theorem 4.2) UNSAT via both CaDiCaL 1.9.5 and Kissat
4.0.4. All 38/38 proofs are verified and trimmed by standard drat-trim [8], re-verified
by official lrat-check, by src/drat_verify.cpp, and by our zero-dependency pure-stdlib
Python LRAT checker src/verify_lrat_pure.py (data/ov87_lrat_manifest.json,
SHA-256 prefix 4111b46bba3942b5). All 38 compressed DIMACS CNFs and 13 compact
trimmed LRAT proofs (covering 4 subcases of Theorem 2.3 and 9 buckets of Theorem 4.2,
totaling 1.6 MB) are archived in data/lrat_proofs/ and verified live during pytest with
zero external solver dependencies.
13


4. Exact-isomorphism C++ census (src/verify_ov87_nonbip_n13.cpp): Compiled with
g++ -O3 -Wall -Wextra -Werror, enumerating all 17 tabulated (∆, n) buckets on n ≤
13 (both bipartite and non-bipartite) with exact backtracking isomorphism deduplication
matching OEIS A014371 and A058275 (data/nonbip_n13_census.txt).
Open problems.
Open Problem 6.1 (Exact bondage of complementary binary projective spaces I(PG(d, 2))). By
Theorem 3.1(b), I(PG(d, 2)) (∆ = 2d ) is 2d-vertex-critical for every d ≥ 2, attaining b = 74 ∆ at
d = 2 and satisfying b ≤ 14 vs. 32 ∆ = 12 at d = 3. Does b(I(PG(3, 2))) ∈ {13, 14} (giving a first
∆ = 8 counterexample), and does I(PG(d, 2)) satisfy b > 32 ∆ for infinitely many d → ∞?
Open Problem 6.2 (Remaining finite window 10 ≤ v ≤ 16 for C4 -free cubic bipartite rigidity).
Theorem 5.2(a) proves b(Kv,v \ E(H)) = ∆ + 3 = v unconditionally for all v ≥ 17, while [1]
verified canonical C4 -free witnesses for 7 ≤ v ≤ 11. Does b(Kv,v \ E(H)) = v hold for every C4 -free
3-regular bipartite graph H on v ∈ {10, 11, 12, 13, 14, 15, 16}?
Open Problem 6.3 (Global uniqueness at n = 14 and attainment of 2∆ − 1 for large ∆).
Theorem 4.2 establishes n = 14 as the exact global minimum order of a counterexample to (3),
and [1] proved that G7 is the unique bipartite counterexample of order 14. Does there exist any
non-bipartite counterexample on n = 14 vertices? More broadly, does there exist an infinite
sequence of graphs with ∆ → ∞ attaining b(G) = 2∆(G) − 1 (or lim sup b(G)/∆(G) = 2)?

References
[1] L. Eriksson, A 14-Vertex Fano Biplane Disproof of Teschner’s Bondage-Number Conjecture, Girth-Driven Bondage Phase Transition, and Minimum-Order Bipartite Uniqueness,
AIRR.SCIENCE preprint ARR-2026-1AFHW7KN5Q8MBRSX v1, December 6, 2026.
[2] J. F. Fink, M. S. Jacobson, L. F. Kinch, and J. Roberts, The bondage number of a graph,
Discrete Mathematics 86 (1990), no. 1–3, 47–57.
[3] B. L. Hartnell and D. F. Rall, Bounds on the bondage number of a graph, Discrete Mathematics
128 (1994), no. 1–3, 173–177.
[4] M. Meringer, Fast generation of regular graphs and construction of cages, Journal of Graph
Theory 30 (1999), no. 2, 137–146.
[5] U. Teschner, A counterexample to a conjecture on the bondage number of a graph, Discrete
Mathematics 122 (1993), no. 1–3, 393–395.
[6] U. Teschner, A new upper bound for the bondage number of graphs with small domination
number, Australasian Journal of Combinatorics 12 (1995), 27–36.
[7] U. Teschner, New results about the bondage number of a graph, Discrete Mathematics 171
(1997), no. 1–3, 249–259.
[8] N. Wetzler, M. J. H. Heule, and W. A. Hunt Jr., DRAT-trim: Efficient checking and trimming
using expressive clausal proofs, in: Theory and Applications of Satisfiability Testing – SAT
2014, LNCS 8561, Springer (2014), 422–429.
[9] J.-M. Xu, On bondage numbers of graphs: a survey with some comments, International Journal
of Combinatorics 2013 (2013), Article ID 595210, 34 pp.
[10] Y. Yavari, A counterexample to Teschner’s bondage-number conjecture, arXiv preprint
arXiv:2609.04257 [math.CO], September 2026.

14
