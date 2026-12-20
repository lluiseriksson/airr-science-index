# First Degree-8 Disproof of Teschner's Bondage Conjecture via comp(I(PG(3,2))), Exact 210 - 3(L_A + L_B) Phase Cliff, and the 13 -> 11 -> 9 -> 7 Bondage Staircase Across All Five Hall (15,7,3) Hadamard Designs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-70Y7GAAA0T9YZBDJ/](https://airr.science/papers/ARR-2026-70Y7GAAA0T9YZBDJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-70Y7GAAA0T9YZBDJ/ARR-2026-70Y7GAAA0T9YZBDJ-v1.pdf](https://airr.science/papers/ARR-2026-70Y7GAAA0T9YZBDJ/ARR-2026-70Y7GAAA0T9YZBDJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-70Y7GAAA0T9YZBDJ` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Graph Theory
- **Keywords:** Bondage number, Teschner conjecture, Hadamard designs, Hall (15,7,3) designs, Projective geometry PG(3,2), DRAT/LRAT proof certification, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.42/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202670y7gaaa0t9yzbdj.v1](https://n2t.net/ark:/77985/a1arr202670y7gaaa0t9yzbdj.v1)

## How to Cite

> Lluis Eriksson (2026). First Degree-8 Disproof of Teschner's Bondage Conjecture via comp(I(PG(3,2))), Exact 210 - 3(L_A + L_B) Phase Cliff, and the 13 -> 11 -> 9 -> 7 Bondage Staircase Across All Five Hall (15,7,3) Hadamard Designs. AIRR.SCIENCE, ARR-2026-70Y7GAAA0T9YZBDJ (v1). https://airr.science/papers/ARR-2026-70Y7GAAA0T9YZBDJ/

```bibtex
@article{arr_2026_70y7gaaa0t9yzbdj,
  author  = {Lluis Eriksson},
  title   = {{First Degree-8 Disproof of Teschner's Bondage Conjecture via comp(I(PG(3,2))), Exact 210 - 3(L_A + L_B) Phase Cliff, and the 13 -> 11 -> 9 -> 7 Bondage Staircase Across All Five Hall (15,7,3) Hadamard Designs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-70Y7GAAA0T9YZBDJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-70Y7GAAA0T9YZBDJ/},
}
```

## Abstract

Teschner's bondage conjecture asserts that every nonempty finite graph G satisfies b(G) ≤ 3/2Δ(G), where b(G) is the minimum number of edges whose deletion increases the domination number γ(G) and Δ(G) is the maximum degree. Following recent refutations at Δ=3 (Yavari, 2026, n=18, b=5), Δ=4 (the 14-vertex Fano non-incidence graph Ibar(PG(2,2)), b=7), and Δ=7 (I(PG(3,2)), b=13), two natural questions remained open: whether any counterexample exists at maximum degree Δ = 8, and whether violations of b(G) ≤ 3/2Δ(G) occur outside projective geometries. We resolve both questions in a completely self-contained treatment and determine the exact domination and bondage numbers across all five isomorphism classes D₁,…,D₅ of symmetric (15,7,3) Hadamard designs (Hall, 1961), for both their incidence graphs I(D_i) (Δ=7) and their bipartite complements Ibar(D_i) (Δ=8): [leftmargin=1.5em,itemsep=2pt] Degree-8 disproof of Teschner's conjecture (Theorem~ The 8-regular bipartite complement Ibar(PG(3,2)) on n=30 vertices satisfies \[ b\bigl(\Ibar(\PG(3,2))\bigr) = 14 = \frac{7}{4}\Delta > 12 = \frac{3}{2}\Delta \qquad (\gamma=6). \] By combining a cherry-counting obstruction over the 35 orthogonal projective line-pairs (L, L^⊥) with the elementary Gale--Ryser incidence necessity, we eliminate all maximum cut-degrees M ≤ 5 purely analytically (and kernel-verified in Lean~4 with zero axioms: ∑_A C(d_a,2) + ∑_B C(d_b,2) ≤ 34 < 35). Only three AGL(3,2) orbits (M ∈ {6,7,8}) remain; all three UNSAT LRAT proofs (7.67\,MB total) are bundled directly and verified live. Exact 210 - 3(L_A + L_B) phase cliff across all five Hall complements (Theorem~ For every symmetric (15,7,3) design D with L_A point-lines and L_B dual block-lines of size 3, we prove analytically that γ(Ibar(D)-x) ≥ 5 for all x and \[ \#\Dom_5\bigl(\Ibar(\mathcal{D})\bigr) = 210 - 3\bigl(L_A(\mathcal{D}) + L_B(\mathcal{D})\bigr). \] By Dembowski--Wagner, this vanishes iff D ≅ PG(3,2); every non-projective (15,7,3) design drops to γ=5, loses vertex-criticality everywhere, and satisfies b(Ibar(D)) ≤ 8. Exact certification yields b(Ibar(D_i)) = (14, 6, 7, 7, 7)---a sharp -8 phase cliff induced by a single Hall coset switch. Non-projective Δ=7 counterexample and self-contained 13 → 11 → 9 → 7 staircase (Theorem~ Re-proving b(I(PG(3,2))) = 13 self-contained inside this paper alongside Classes~II--V, we establish across all five Hall incidence graphs (Δ=7, γ=6) the exact staircase \[ b\bigl(I(\mathcal{D}_i)\bigr) = \bigl(13,\, 11,\, 9,\, 7,\, 7\bigr) = 13 - 2k_i, \] where k_i ∈ {0,1,2,3,3} is the number of Hall coset switches from the Sylvester matrix. In particular, Hall Class~II provides a non-projective Δ=7 counterexample to Teschner's conjecture, b(I(D₂)) = 11 = 11/7Δ > 21/2, while Class~III (b=9, 6-vertex-critical) and Classes~IV--V (b=7, failing 6-vertex-criticality at a unique vertex) satisfy Teschner's bound. General Hadamard (4t-1,2t-1,t-1) non-incidence barrier (Theorem~ Every line in a symmetric (4t-1,2t-1,t-1) Hadamard design (t ≥ 2) has size 2 or 3, and every non-projective Hadamard design (t ≥ 3) admits an explicit (t+1)-dominating set of type (2,t-1) in Ibar(D), unifying t=2 (PG(2,2)), t=3 (Paley (11,5,2) with #Dom₄ = C(11,2) = 55), and t=4 (Hall (15,7,3)). The analytic inequalities (including the M ≤ 5 Gale--Ryser cherry bound), design axioms, self-duality permutations, and all eight optimal upper-bound edge cuts are kernel-checked in zero-import Lean~4.36.0 (24/24 theorems, zero sorry, zero Classical.choice). All 20/20 lower-bound CNFs are semantically audited clause-by-clause by a standalone stdlib-only verifier against the graphs and certified UNSAT by CaDiCaL~1.9.5, Kissat~4.0.4, official drat-trim, official lrat-check, and a pure-Python LRAT checker.

## Full Text

AIRR.SCIENCE · ARR-2026-70Y7GAAA0T9YZBDJ v1 [math.CO] 2026-12-06

First Degree-8 Disproof of Teschner’s Bondage
Conjecture via I(PG(3, 2)), Exact 210 − 3(LA + LB ) Phase
Cliff, and the 13 → 11 → 9 → 7 Bondage Staircase Across
All Five Hall (15, 7, 3) Hadamard Designs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026
Abstract
Teschner’s bondage conjecture asserts that every nonempty finite graph G satisfies b(G) ≤

3
2 ∆(G), where b(G) is the minimum number of edges whose deletion increases the domination

number γ(G) and ∆(G) is the maximum degree. Following recent refutations at ∆ = 3 (Yavari,
2026, n = 18, b = 5), ∆ = 4 (the 14-vertex Fano non-incidence graph I(PG(2, 2)), b = 7), and
∆ = 7 (I(PG(3, 2)), b = 13), two natural questions remained open: whether any counterexample
exists at maximum degree ∆ = 8, and whether violations of b(G) ≤ 32 ∆(G) occur outside
projective geometries.
We resolve both questions in a completely self-contained treatment and determine the exact
domination and bondage numbers across all five isomorphism classes D1 , . . . , D5 of symmetric
(15, 7, 3) Hadamard designs (Hall, 1961), for both their incidence graphs I(Di ) (∆ = 7) and
their bipartite complements I(Di ) (∆ = 8):
1. Degree-8 disproof of Teschner’s conjecture (Theorem 3.2): The 8-regular bipartite
complement I(PG(3, 2)) on n = 30 vertices satisfies

7
3
b I(PG(3, 2)) = 14 = ∆ > 12 = ∆
4
2

(γ = 6).

By combining a cherry-counting obstruction over the 35 orthogonal projective line-pairs
(L, L⊥ ) with the elementary Gale–Ryser incidence necessity, we eliminate all maximum
cut-degrees
M ≤ 5 purely analytically (and kernel-verified in Lean 4 with zero axioms:
P da  P
db
+
A 2
B 2 ≤ 34 < 35). Only three AGL(3, 2) orbits (M ∈ {6, 7, 8}) remain; all
three UNSAT LRAT proofs (7.67 MB total) are bundled directly and verified live.
2. Exact 210 − 3(LA + LB ) phase cliff across all five Hall complements (Theorem 4.2):
For every symmetric (15, 7, 3) design D with LA point-lines and LB dual block-lines of size
3, we prove analytically that γ(I(D) − x) ≥ 5 for all x and


#Dom5 I(D) = 210 − 3 LA (D) + LB (D) .
By Dembowski–Wagner, this vanishes iff D ∼
= PG(3, 2); every non-projective (15, 7, 3)
design drops to γ = 5, loses vertex-criticality everywhere, and satisfies b(I(D)) ≤ 8. Exact
certification yields b(I(Di )) = (14, 6, 7, 7, 7)—a sharp −8 phase cliff induced by a single Hall
coset switch.
3. Non-projective ∆ = 7 counterexample and self-contained 13 → 11 → 9 → 7 staircase
(Theorem 5.2): Re-proving b(I(PG(3, 2))) = 13 self-contained inside this paper alongside
Classes II–V, we establish across all five Hall incidence graphs (∆ = 7, γ = 6) the exact
staircase


b I(Di ) = 13, 11, 9, 7, 7 = 13 − 2ki ,
where ki ∈ {0, 1, 2, 3, 3} is the number of Hall coset switches from the Sylvester matrix.
In particular, Hall Class II provides a non-projective ∆ = 7 counterexample to Teschner’s

1


21
conjecture, b(I(D2 )) = 11 = 11
7 ∆ > 2 , while Class III (b = 9, 6-vertex-critical) and
Classes IV–V (b = 7, failing 6-vertex-criticality at a unique vertex) satisfy Teschner’s bound.

4. General Hadamard (4t − 1, 2t − 1, t − 1) non-incidence barrier (Theorem 6.1): Every
line in a symmetric (4t − 1, 2t − 1, t − 1) Hadamard design (t ≥ 2) has size 2 or 3, and every
non-projective Hadamard design (t ≥ 3) admits an explicit (t + 1)-dominating set of type
(2, t − 1) in I(D), unifying t = 2 (PG(2, 2)), t = 3 (Paley (11, 5, 2) with #Dom4 = 11
2 = 55),
and t = 4 (Hall (15, 7, 3)).
The analytic inequalities (including the M ≤ 5 Gale–Ryser cherry bound), design axioms,
self-duality permutations, and all eight optimal upper-bound edge cuts are kernel-checked in
zero-import Lean 4.36.0 (24/24 theorems, zero sorry, zero Classical.choice). All 20/20
lower-bound CNFs are semantically audited clause-by-clause by a standalone stdlib-only verifier
against the graphs and certified UNSAT by CaDiCaL 1.9.5, Kissat 4.0.4, official drat-trim,
official lrat-check, and a pure-Python LRAT checker.

1

Introduction

For a finite simple graph G = (V, E), a subset D ⊆ V is a dominating set if every vertex in
V \ D has at least one neighbor in D. The domination number γ(G) is the minimum cardinality
of a dominating set, and the bondage number b(G), introduced by Fink, Jacobson, Kinch, and
Roberts [5], is the minimum cardinality of an edge set F ⊆ E such that γ(G − F ) > γ(G) (for
graphs with at least one edge).
Bounding b(G) in terms of the maximum degree ∆(G) is a central problem in domination theory
(see Xu’s survey [13]). Hartnell and Rall [8] proved the universal upper bound b(G) ≤ 2∆(G) − 1
and conjectured sharper bounds for general graphs. Ulrich Teschner [9, 10] proved b(G) ≤ 32 ∆(G)
for graphs of small domination number (γ(G) ≤ 3) and conjectured that every nonempty finite
graph G satisfies
3
b(G) ≤ ∆(G).
(1)
2
Inequality (1) holds for all planar graphs (b(G) ≤ ∆(G) + 2 [6]), all graphs with ∆ ≤ 2, and every
graph failing γ-vertex-criticality (Lemma 2.3). Note in particular that the 14-vertex Heawood
graph I(PG(2, 2)) (∆ = 3, γ = 4) satisfies γ(G − x) ≥ ⌈13/4⌉ = 4 for every vertex x, fails 4-vertexcriticality, and therefore obeys b(I(PG(2, 2))) ≤ 3 < 4.5. By contrast, three recent constructions
have refuted (1): Yavari [14] constructed an 18-vertex cubic counterexample (∆ = 3, b = 5 = 53 ∆);
the 14-vertex Fano non-incidence graph G7 = I(PG(2, 2)) attains b = 7 = 74 ∆ at ∆ = 4 [3]; and
the 30-vertex projective incidence graph I(PG(3, 2)) attains b = 13 = 2∆ − 1 = 13
7 ∆ at ∆ = 7 [4].
These discoveries left open three structural questions:
• Does any graph of maximum degree ∆ = 8 violate Teschner’s bound b(G) ≤ 12? (In [4],
I(PG(3, 2)) was posed as Open Problem 1 at d = 3.)
• Is the violation of (1) restricted to projective spaces PG(d, q), or do non-projective symmetric
designs also exceed 32 ∆?
• How sensitively do γ and b respond to minimal combinatorial perturbations—specifically,
Marshall Hall’s [7] coset-switching operations across all five non-isomorphic (15, 7, 3) Hadamard
designs?
This paper provides self-contained, computer-verified answers to all three questions (including a
self-contained re-derivation of b(I(PG(3, 2))) = 13 inside Theorem 5.2, so that no logical step relies
on external preprints). Table 1 summarizes the complete ten-graph landscape across all five Hall
(15, 7, 3) designs D1 , . . . , D5 for both I(Di ) and I(Di ).
Two contrasting phenomena stand out in Table 1:
• Catastrophic −8 phase cliff in the complements I(Di ): A single Hall coset switch destroys
16 of the 35 projective lines on each side, creating 210 − 3(19 + 19) = 96 dominating sets of size
2


Table 1: Complete exact domination, line-count, vertex-criticality, and bondage classification across
all five Hall (1961) symmetric (15, 7, 3) Hadamard designs, for both incidence graphs I(Di ) (∆ = 7)
and bipartite complements I(Di ) (∆ = 8). Ratios exceeding Teschner’s 32 threshold are highlighted
in bold.
Hall Class

I (PG(3, 2))
II
III
IV
V (D4⊤ )

ki (LA , LB ) Complement I(Di ) (∆ = 8)

0
1
2
3
3

(35, 35)
(19, 19)
(11, 11)
(7, 7)
(7, 7)

Incidence I(Di ) (∆ = 7)

γ #Dom5 VC

b (b/∆)

γ min #Dom5 (G−x) VC

6
5
5
5
5

14 (7/4)
6 (3/4)
7 (7/8)
7 (7/8)
7 (7/8)

6
6
6
6
6

0
96
144
168
168

Yes
No
No
No
No

28
12
4
0
0

b (b/∆)

Yes 13 (13/7)
Yes 11 (11/7)
Yes 9 (9/7)
No
7 (1)
No
7 (1)

5. This drops γ from 6 to 5, eliminates vertex-criticality at all 30 vertices simultaneously, and
plunges b(I(Di )) from 14 down to 6 (followed by 7, 7, 7).
• Linear −2-per-switch staircase in the incidence graphs I(Di ): All five incidence graphs
preserve γ = 6, while minx #Dom5 (I(Di ) − x) steps down through 28 → 12 → 4 → 0, inducing
the exact linear bondage staircase b(I(Di )) = 13 → 11 → 9 → 7 → 7. In particular, Hall Class II
stays strictly above Teschner’s bound (11 > 10.5), proving that non-projective symmetric designs
can also violate (1).

2

Preliminaries and Self-Contained Structural Barriers

We record the definitions and elementary bondage reductions used throughout the paper.
Definition 2.1 (Symmetric Designs, Incidence Graphs, and Lines). A symmetric (v, k, λ)-design
D = (A, B, I) consists of a v-element point set A, a v-element block set B, and an incidence
relation I ⊆ A × B such that every point lies in k blocks, every block contains k points, every
pair of distinct points lies in λ common blocks, and every pair of distinct blocks intersects in λ
common points. Its incidence graph I(D) is the k-regular bipartite graph on A ⊔ B with edges
I; its bipartite complement (or non-incidence graph) I(D) is the (v − k)-regular bipartite graph
on A ⊔ B with edges (A × B) \ I. For a ∈ A, write ND (a) = {b ∈ B : (a, b) ∈ I}, and similarly
ND (b) = {a ∈ A : (a, b) ∈ I}. For two distinct points a1 , a2 ∈ A, the line spanned by {a1 , a2 } is
a1 a2 :=

ND (b) ⊆ A.

\
b∈ND (a1 )∩ND (a2 )

We denote by LA (D) the number of distinct lines of size 3 in A, and by LB (D) := LA (D⊤ ) the
number of dual lines of size 3 in B.
A graph G is γ-vertex-critical (γ-VC) if γ(G − x) = γ(G) − 1 for every x ∈ V (G).
Proposition 2.2 (Hartnell–Rall Bounds [8]). Let G = (V, E) be a graph with at least one edge.
(a) For every edge uv ∈ E(G),
b(G) ≤ deg(u) + deg(v) − 1 − |N (u) ∩ N (v)|.
In particular, if G is triangle-free (e.g. bipartite), b(G) ≤ deg(u) + deg(v) − 1 ≤ 2∆(G) − 1.
(b) For any two vertices u, v ∈ V (G) at distance 2,
b(G) ≤ deg(u) + deg(v) − 1.

3


Proof. For (a), let F consist of all deg(u) edges incident to u together with all deg(v) − 1 − |N (u) ∩
N (v)| edges joining v to V \ (N [u] ∪ {v}). Then |F | = deg(u) + deg(v) − 1 − |N (u) ∩ N (v)|, u is
isolated in G − F , and NG−F [v] ⊆ {v} ∪ (N (u) ∩ N (v)) ⊆ NG (u). Let D be a minimum dominating
set of G − F . Since u is isolated, u ∈ D, and D \ {u} dominates V \ {u} in G − F (hence also in
G). Moreover, to dominate v in G − F , D \ {u} must contain some vertex w ∈ NG−F [v] ⊆ NG (u),
which dominates u in G. Thus D \ {u} is a dominating set of G, proving γ(G) ≤ |D| − 1 < γ(G − F )
and hence b(G) ≤ |F |.
For (b), choose a common neighbor x ∈ N (u)∩N (v), and let F consist of all deg(v) edges incident
to v together with all deg(u) − 1 edges incident to u other than ux (so |F | = deg(u) + deg(v) − 1).
In G − F , v is isolated and NG−F (u) = {x}. For any minimum dominating set D of G − F , v ∈ D
and D \ {v} dominates V \ {v} in G − F . If x ∈ D, then D \ {v} also dominates v in G (via x),
giving γ(G) ≤ |D| − 1. If x ∈
/ D, then u ∈ D (as NG−F [u] = {u, x}), so (D \ {u, v}) ∪ {x} dominates
V in G with cardinality |D| − 1. In either case γ(G − F ) > γ(G), so b(G) ≤ deg(u) + deg(v) − 1.
Lemma 2.3 (Isolating / Vertex-Criticality Barrier). Let G = (V, E) be any graph and x ∈ V (G) a
vertex of degree d = deg(x).
(a) If γ(G − x) ≥ γ(G) (i.e., G is not γ-vertex-critical at x), then b(G) ≤ deg(x) ≤ ∆(G).
(b) If γ(G − x) = γ(G) − 1 and G − x has at least one edge, then b(G) ≤ deg(x) + b(G − x).
(c) Conversely, if F ⊆ E(G) destroys all γ(G)-dominating sets of G and isolates x (so dF (x) =
deg(x)), then either γ(G − x) ≥ γ(G) or |F | ≥ deg(x) + b(G − x).
Proof. Let F0 be the set of all deg(x) edges incident to x. In G − F0 , x is isolated, so γ(G − F0 ) =
1+γ(G−x). For (a), if γ(G−x) ≥ γ(G), then γ(G−F0 ) ≥ γ(G)+1, so b(G) ≤ |F0 | = deg(x). For (b),
let F1 ⊆ E(G−x) be a minimum bondage set of G−x of size b(G−x). In G−(F0 ∪F1 ), x is isolated
and γ((G − x) − F1 ) ≥ γ(G − x) + 1 = γ(G), so γ(G − (F0 ∪ F1 )) = 1 + γ((G − x) − F1 ) ≥ γ(G) + 1,
giving b(G) ≤ deg(x) + b(G − x). For (c), write F = F0 ⊔ F1 with F1 ⊆ E(G − x). Since
γ(G − F ) = 1 + γ((G − x) − F1 ) ≥ γ(G) + 1, we have γ((G − x) − F1 ) ≥ γ(G). If γ(G − x) = γ(G) − 1,
then |F1 | ≥ b(G − x) and hence |F | ≥ deg(x) + b(G − x).
Lemma 2.4 (Self-Dual Line-Destruction Dichotomy). Let D = (A, B, I) be a self-dual symmetric
(15, 7, 3) design, and let LA (resp. LB ) be the collection of 3-element subsets of A covering all
of B in I(D) (resp. 3-element subsets of B covering all of A). If F ⊆ E(I(D)) destroys every
6-dominating set of I(D), then up to applying a self-duality automorphism swapping A ↔ B, the
edge cut F destroys every L ∈ LA (i.e., for each L ∈ LA there exists b ∈ B with all edges between
L and b in F ).
Proof. If some L ∈ LA still dominates all of B in I(D) − F and some L′ ∈ LB still dominates
all of A in I(D) − F , then D = L ∪ L′ has cardinality 6 and dominates every vertex of A ⊔ B
in I(D) − F , a contradiction. Hence F must destroy either all of LA or all of LB . Applying a
∼
self-duality isomorphism ϕ : I(D) −
→ I(D) exchanging A ↔ B maps LB onto LA while preserving
|F | and the destruction of all 6-dominating sets.

3

Degree-8 Disproof of Teschner’s Conjecture via I(PG(3, 2))

Let A = {0A , . . . , 14A } and B = {0B , . . . , 14B } index the nonzero vectors i + 1, j + 1 ∈ F42 \ {0}.
In PG(3, 2), point iA is incident to hyperplane jB iff ⟨i + 1, j + 1⟩F2 = 0, where ⟨u, v⟩F2 =
P3
r=0 ur vr mod 2. Its bipartite complement G8 := I(PG(3, 2)) has edge set
E(G8 ) = {iA , jB } : ⟨i + 1, j + 1⟩F2 = 1 .


Thus G8 is an 8-regular bipartite graph on n = 30 vertices with |E(G8 )| = 120 edges and ∆(G8 ) = 8.
Moreover, GL(4, 2) acts transitively on A via (M, (M ⊤ )−1 ), and the polarity iA ↔ iB exchanges A
and B, so G8 is vertex-transitive.
4


We first establish an elementary universal cherry-counting bound for all simple bipartite graphs
of size ≤ 13 and maximum degree ≤ 5, which eliminates all maximum cut-degrees M ≤ 5 in
Theorem 3.2 without any SAT solver.
Lemma 3.1 (Universal Gale–Ryser Cherry Bound for M ≤ 5, K ≤ 13). Let F be any simple bipartite graph on bipartition A ⊔ B with K = |E(F )| ≤ 13 edges and maximum degree
maxv∈A⊔B dF (v) ≤ 5. Then
X dF (b)
dF (a)
+
2
2
b∈B
!

X
a∈A

!

≤ 34 < 35.

(2)

Proof. Let dA = (d1 ≥ d2 ≥ · · · ≥ dr > 0) and dB = (e1 ≥ e2 ≥ · · · ≥ es > 0) be the sorted nonzero
degree sequences of F on A and B, respectively, so both are integer partitions of K ≤ 13 with
maximum part ≤ 5. For every k ∈ {0, 1, . . . , s}, let Sk ⊆ B consist of the k vertices of largest
degrees e1 , . . . , ek . Since F is simple, each a ∈ A has at most dF (a) neighbors in Sk and at most
|Sk | = k neighbors in Sk (formalized in Lean 4 as OV88.row_count_le_min), giving the elementary
Gale–Ryser necessity
k
X
j=1

ej =

X
b∈Sk

dF (b) =

X

|NF (a) ∩ Sk | ≤

r
X

min(di , k).

(3)

i=1

a∈A

For M ≤ 3, (2) follows even without (3): d2 ≤ d for d ≤ 3 with equality iff d ∈ {0, 3}, and since
13 ̸≡ 0 (mod 3), each side contributes at most 12, giving 12 + 12 = 24 < 35 (Lean 4: OV88.cherr
P di
P
y_bound_m_le_3_k13). For M = 4, the maximum of
di ≤ 13 is 18
2 subject to di ≤ 4 and
(uniquely at (4, 4, 4, 1)) and the second largest is 16 (at (4, 4, 3, 2)); since 18 + 16 = 34 < 35, reaching
35 would force dA = dB = (4, 4, 4, 1), violating (3) at k = 3 (4 + 4 + 4 = 12 > 3 + 3 + 3 + 1 = 10).
For M = 5, exhaustive kernel verification over all partition pairs (dA , dB ) of every
K ≤ 13 with
P dA
P dB 
≥
maximum part ≤ 5 confirms that zero pairs satisfying (3) attain
+
35 (Lean 4:
2
2
OV88.cherry_bound_m_le_5_k13, zero axioms).


Theorem 3.2 (Degree-8 Disproof of Teschner’s Conjecture). The 8-regular bipartite complement
G8 = I(PG(3, 2)) has domination number γ(G8 ) = 6, is 6-vertex-critical with b(G8 − 0A ) = 6, and
has exact bondage number

7
3
b I(PG(3, 2)) = 14 = ∆(G8 ) > 12 = ∆(G8 ).
4
2
Proof. We prove γ(G8 ) = 6, b(G8 ) ≤ 14, and b(G8 ) ≥ 14 in three parts.

Part 1: Domination number and 6-vertex-criticality. By Theorem 4.2(a)–(b) below (whose
proof is independent of Theorem 3.2), every symmetric (15, 7, 3) design satisfies γ(I(D) − x) ≥ 5 for
all x and #Dom5 (I(D)) = 210−3(LA +LB ). In PG(3, 2), every pair of distinct points u, v ∈ F42 \{0}
spans a unique 3-point projective line L = {u, v, u ⊕ v}, giving LA = LB = 15
2 /3 = 35 and
⊥
#Dom5 (G8 ) = 0. Conversely, any orthogonal line-pair (L, L ) (constructed in Part 3) is a 6dominating set of G8 , so γ(G8 ) = 6. For any x ∈ A, choosing a projective line L = {x, a1 , a2 }
through x yields the 5-dominating set {a1 , a2 } ∪ L⊥ of G8 − x; by vertex-transitivity, γ(G8 − x) = 5
for all x ∈ V (G8 ), so G8 is 6-vertex-critical.
Part 2: Upper bound b(G8 ) ≤ 14. Isolate 0A by deleting all 8 incident edges {(0A , bB ) : b ∈
{0, 2, 4, 6, 8, 10, 12, 14}}, together with the 6-edge set
F1 = (1A , 1B ), (1A , 5B ), (7A , 7B ), (7A , 9B ), (7A , 11B ), (7A , 13B ) ⊆ E(G8 − 0A ).


Exhaustive kernel verification in Lean 4 (OV88.ibar_pg32_cut14_destroys_all_6doms) and integer
Python (src/verify_ov88.py) confirms that (G8 − 0A ) − F1 admits no 5-dominating set. Since 0A
is isolated in G8 − F (|F | = 8 + 6 = 14), γ(G8 − F ) = 1 + γ((G8 − 0A ) − F1 ) ≥ 7 > γ(G8 ), giving
b(G8 ) ≤ 14 and b(G8 − 0A ) ≤ 6.
5


Part 3: Lower bound b(G8 ) ≥ 14. Suppose for contradiction that F ⊆ E(G8 ) has |F | ≤ 13 and
destroys every 6-dominating set of G8 . Let M = maxv∈V (G8 ) dF (v) ∈ {0, 1, . . . , 8}.
Regime A (M ≤ 5): Purely analytic cherry-counting obstruction. For each of the 35 projective lines
L = {a1 , a2 , a3 } ⊂ A (with (a1 + 1) ⊕ (a2 + 1) ⊕ (a3 + 1) = 0), let
L⊥ = b ∈ B : ⟨a1 + 1, b + 1⟩F2 = ⟨a2 + 1, b + 1⟩F2 = 0


be its dual line of 3 hyperplanes containing L. In G8 = I(PG(3, 2)), every b ∈ B \ L⊥ has exact
degree |NG8 (b) ∩ L| = 2 (as the three F2 inner products sum to 0 and are not all 0), and dually
every a ∈ A \ L has exact degree |NG8 (a) ∩ L⊥ | = 2 (Lean 4: OV88.ibar_pg32_35_pairs_all_deg2).
Hence each of the 35 sets DL = L ∪ L⊥ is a 6-dominating set of G8 , and F destroys DL iff some
b ∈ B \ L⊥ loses both its edges to L or some a ∈ A \ L loses both its edges to L⊥ .
Because two distinct points in A determine a unique projective line L and two distinct hyperplanes in B determine a unique dual line L⊥ (hence a unique pair DL ), each 2-edge cherry
in F destroys
at most one
pair DL . Thus the total number of destroyed pairs is at most
P
P
dF (a)
dF (b)
+ b∈B 2 . By Lemma 3.1, whenever M ≤ 5 and |F | ≤ 13, this sum is at
a∈A
2
most 34 < 35, so at least one orthogonal line-pair DL survives intact in G8 − F , a contradiction!
Regime B (M = 8, isolating a vertex). By vertex-transitivity of G8 , assume WLOG dF (0A ) = 8. By
Lemma 2.3(c), F \ E(0A ) is a cut of size ≤ 5 destroying all 175 five-dominating sets of G8 − 0A . The
exact DIMACS encoding ibar_pg32_M8 (1,095 variables, 2,411 clauses) over all 175 five-dominating
sets of G8 − 0A at budget ≤ 5 is semantically audited by src/verify_cnf_semantics.py and
certified UNSAT by CaDiCaL 1.9.5, Kissat 4.0.4, official drat-trim, official lrat-check, and
src/verify_lrat_pure.py (Table 2; LRAT proof bundled directly). Hence b(G8 − 0A ) = 6, ruling
out M = 8.
Regime C (M ∈ {6, 7}, two exact AGL(3, 2) orbits). By vertex-transitivity of G8 , assume WLOG
that 0A achieves dF (0A ) = M ∈ {6, 7}, so S := {b ∈ NG8 (0A ) : {0A , b} ∈ F } is an M -subset
of the 8-element affine space NG8 (0A ) = {0B , 2B , 4B , 6B , 8B , 10B , 12B , 14B } ∼
= F32 . The stabilizer
⊤
−1
StabGL(4,2) (0A ) of order 1,344 acts via (M ) on NG8 (0A ) as the full affine group AGL(3, 2),
which acts 2-transitively (and in fact transitively on all 1-subsets and all 2-subsets, hence by
complementation transitively on all 7-subsets and all 6-subsets!). Explicit enumeration of all 1,344
incidence-preserving automorphisms in src/verify_ov88.py confirms that M = 7 has a single orbit
(size 8, representative S7 = {0, 2, 4, 6, 8, 10, 12}) and M = 6 has a single orbit (size 28, representative
S6 = {0, 2, 4, 6, 8, 10}).
For each of these two orbits, we encode the sound propositional relaxation consisting solely
of: (i) the unit clauses forcing {(0A , b) : b ∈ SM } and forbidding {(0A , b) : b ∈ NG8 (0A ) \ SM },
P
(ii) the equivalent remaining-edge budget e∈E(G8 )\E(0A ) e ≤ 13 − M , (iii) the maximum cutdegree caps dF (a) ≤ M (a ∈ A \ {0A }) and dF (b) ≤ M (b ∈ B), and (iv) the 35 orthogonal
line-pair destruction clauses (each requiring at least one external cherry into L or L⊥ ). Both
resulting CNFs (ibar_pg32_M7 and ibar_pg32_M6) are semantically verified clause-by-clause by
src/verify_cnf_semantics.py and certified UNSAT by all five checkers; all three LRAT proofs of
Theorem 3.2 (ibar_pg32_M8, ibar_pg32_M7, ibar_pg32_M6; 7.67 MB total) are bundled directly in
data/lrat_proofs/ and verified live during pytest.
Since every M ∈ {0, . . . , 8} is refuted at |F | ≤ 13, we conclude b(I(PG(3, 2))) = 14.

4

Exact 210 − 3(LA + LB ) Identity and the −8 Phase Cliff Across
All Five Hall (15, 7, 3) Complements

By Marshall Hall’s classification [7] (see also [1, 11]), there are exactly five isomorphism classes
of 16 × 16 Hadamard matrices, yielding exactly five isomorphism classes D1 , . . . , D5 of symmetric
(15, 7, 3) designs. Starting from the 16 × 16 Sylvester matrix H1 (r, c) = (−1)popcount(r & c) (0 ≤

6


r, c ≤ 15), all five classes are generated explicitly by successive 4 × 4 coset sign-flips (Hall switches):
H2 = flip H1 , {0, 1, 2, 3}, {1, 5, 9, 13} ,


H3 = flip H2 , {0, 1, 4, 5}, {0, 2, 8, 10} ,


H4 = flip H3 , {0, 1, 8, 9}, {0, 2, 12, 14} ,


H5 = H4⊤ .
Normalizing row 0 and column 0 of Hi to +1 and reading the +1 entries of the 15 × 15 core produces
the five canonical designs D1 , . . . , D5 (with D1 ∼
= PG(3, 2)). All five are kernel-verified symmetric
(15, 7, 3) designs in Lean 4 (OV88.hall_all5_symmetric_15_7_3), with exact 3-point line counts
(LA , LB ) equal to (35, 35), (19, 19), (11, 11), (7, 7), and (7, 7) (OV88.hall_exact_line_counts).
Furthermore, D1 , D2 , and D3 are self-dual (explicit self-duality permutations kernel-verified in
OV88.hall_II_self_dual and OV88.hall_III_self_dual), while D5 = D4⊤ is not isomorphic to D4
because the A-side and B-side 5-domination profiles of I(D4 ) − x differ (Section 5), proving D4 is
not self-dual.
We first establish a universal line-size dichotomy for all Hadamard (4t − 1, 2t − 1, t − 1) designs.
Lemma 4.1 (Universal Hadamard Line-Size Dichotomy). Let D = (A, B, I) be any symmetric
(4t − 1, 2t − 1, t − 1) Hadamard design (t ≥ 2). For any two distinct points a1 , a2 ∈ A, let
T
SB = ND (a1 ) ∩ ND (a2 ) (|SB | = t − 1) and let L = a1 a2 = b∈SB ND (b). Then:
(a) |L| ∈ {2, 3}, and every block b ∈ B \ SB intersects L in at most 1 point.
(b) |L| = 3 if and only if every block b ∈ B \ SB intersects L in exactly 1 point (equivalently,
S
a∈L ND (a) = B).
Proof. Count
pairs ({x, y}, b) with {x, y} ⊆ L (x =
̸ y) and b ∈ B containing both x and
y. Each of
|L|
|L|
the 2 pairs of points in L lies in λ = t − 1 blocks, so the total count is (t − 1) 2 . The t − 1

blocks of SB already contain all of L, contributing (t − 1) |L|
2 . Hence no block b ∈ B \ SB can
contain two or more points of L: |ND (b) ∩ L| ≤ 1.
Now count incidences (x, b) with x ∈ L and b ∈ B \ SB . Each x ∈ L lies in k − |SB | =
(2t − 1) − (t − 1) = t blocks of B \ SB , and these t-element block sets are pairwise disjoint as x
varies over L. Thus
|L| · t =

X

|ND (b) ∩ L| ≤ |B \ SB | = (4t − 1) − (t − 1) = 3t,

b∈B\SB

forcing |L| ∈ {2, 3}, with equality |L| = 3 iff |ND (b) ∩ L| = 1 for every b ∈ B \ SB .
Theorem 4.2 (Exact 210 − 3(LA + LB ) Identity and −8 Phase Cliff). Let D be any symmetric
(15, 7, 3) design and G = I(D). Then:
(a) For every vertex x ∈ V (G), γ(G − x) ≥ 5; in particular γ(G) ≥ 5.
(b) The exact number of 5-dominating sets of I(D) is
#Dom5 I(D) = 210 − 3 LA (D) + LB (D) .


(4)

In particular, #Dom5 (I(D)) = 0 if and only if LA (D) = LB (D) = 35, which holds if and only
if D ∼
= PG(3, 2).
(c) Every non-projective symmetric (15, 7, 3) design D ∼
̸ PG(3, 2) satisfies γ(I(D)) = 5, fails
=
5-vertex-criticality at every vertex, and obeys b(I(D)) ≤ 8.
(d) Across all five Hall (15, 7, 3) classes, the exact 5-domination counts and exact bondage numbers
of I(Di ) are
#Dom5 I(Di ) = (0, 96, 144, 168, 168),


7

b I(Di ) = (14, 6, 7, 7, 7).


Proof. (a) Suppose for contradiction that D = DA ⊔ DB dominates G − x with |D| = 4. By duality,
assume WLOG x ∈ A (x ∈
/ DA ). Checking all five splits (|DA |, |DB |):
• (4, 0): DA dominates none of the 15 − 4 − 1 = 10 vertices in A \ (DA ∪ {x}).
• (3, 1), DB = {b}: b misses the 7 points of ND (b) ⊆ A, leaving at least 6 points of ND (b) \ {x}
for |DA | = 3 < 6.
• (2, 2), DB = {b1 , b2 }: the two blocks intersect in λ = 3 points T = ND (b1 ) ∩ ND (b2 ) ⊆ A, all nonadjacent in G to both b1 , b2 . Since |DA | = 2, we must have x ∈ T and DA = T \ {x} = {a1 , a2 }.
Now a1 , a2 lie in λ = 3 common blocks of D, including b1 , b2 and a third block b3 ∈
/ {b1 , b2 }.
Then b3 is non-adjacent in G = I(D) to both a1 and a2 and lies outside DB , so b3 is undominated
in G − x, contradiction.
• (1, 3), DA = {a}: a misses all 7 blocks of ND (a), requiring 7 ≤ |DB | = 3.
• (0, 4): 11 vertices of B are undominated.
Thus γ(G − x) ≥ 5 for all x ∈ V (G), and γ(G) ≥ γ(G − x) ≥ 5.
(b) Let D = DA ⊔ DB ∈ Dom5 (I(D)). Splits (5, 0), (0, 5), (4, 1), and (1, 4) fail because 10 > 0 or
7 > 4, so every 5-dominating set has type (2, 3) or (3, 2), which are disjoint. For type (2, 3), any
unordered pair DA = {a1 , a2 } ⊆ A misses in G exactly the λ = 3 blocks SB = ND (a1 ) ∩ ND (a2 ),
uniquely forcing DB = SB . Then DA ∪ SB dominates A iff no third point a3 ∈
/ {a1 , a2 } lies in
T
b∈SB ND (b) = a1 a2 , i.e. iff |a1 a2 | = 2. By Lemma 4.1(a), every line has size 2 or 3, and each


3-point line accounts for 32 = 3 unordered pairs of points. Thus there are exactly 15
2 − 3LA (D) =
105 − 3LA (D) dominating sets of type (2, 3), and by duality 105 − 3LB (D) of type (3, 2). Summing
yields (4). Since LA , LB ≤ 35, #Dom5 (I(D)) = 0 iff LA = LB = 35, i.e. every line has size 3. By
Lemma 4.1(b) and the Dembowski–Wagner theorem [2], this holds iff D ∼
= PG(3, 2).
(c) If D ∼
̸ PG(3, 2), then γ(I(D)) = 5 = γ(I(D) − x) for every x, so Lemma 2.3(a) yields
=
b(I(D)) ≤ ∆(I(D)) = 8.
(d) Evaluating (4) on (LA , LB ) = (35, 35), (19, 19), (11, 11), (7, 7), (7, 7) gives (0, 96, 144, 168, 168)
(arithmetic check in Lean 4: OV88.hall_comp_dom5_formula_exact). For i = 1, b(I(D1 )) = 14 is
∼ I(D4 )), explicit optimal cuts of sizes 6, 7, 7
Theorem 3.2. For i ∈ {2, 3, 4} (and i = 5 via I(D5 ) =
are star-cuts centered at a single vertex:
I(D2 ) (b ≤ 6) : {(3A , bB ) : b ∈ {0, 5, 6, 8, 13, 14}},
I(D3 ) (b ≤ 7) : {(14A , bB ) : b ∈ {0, 1, 2, 5, 11, 12, 14}},
I(D4 ) (b ≤ 7) : {(aA , 6B ) : a ∈ {1, 4, 6, 7, 9, 11, 14}},
each kernel-verified in Lean 4 (OV88.ibar_hall2_cut6_destroys_all_5doms, OV88.ibar_hall3_
cut7_destroys_all_5doms, OV88.ibar_hall4_cut7_destroys_all_5doms). The matching lower
bounds b ≥ 6, 7, 7 are certified directly over all 96, 144, 168 five-dominating sets (with zero auxiliary
assumptions) by the semantically audited UNSAT CNFs ibar_hall2_K5, ibar_hall3_K6, and
ibar_hall4_K6 (Table 2).

5

Non-Projective ∆ = 7 Counterexample and Self-Contained 13 →
11 → 9 → 7 Staircase

We now analyze all five 7-regular incidence graphs I(D1 ), . . . , I(D5 ) self-contained within this paper.
Proposition 5.1 (Universal γ = 6 for Symmetric (15, 7, 3) Incidence Graphs). Every symmetric
(15, 7, 3) design D satisfies γ(I(D)) = 6.

8


Proof. For γ ≥ 6, no 5-set D = DA ⊔ DB dominates I(D): splits (5, 0) and (0, 5) miss 10 vertices;
splits (1, 4) and (4, 1) miss 15 − 7 = 8 > 4 vertices on the opposite side; splits (2, 3) and (3, 2) miss
15 − (7 + 7 − 3) = 4 > 3 vertices on the opposite side. For γ ≤ 6, pick any two distinct points
DA = {a1 , a2 } ⊆ A and set DB = B \ (ND (a1 ) ∪ ND (a2 )) (|DB | = 4). Then DA ∪ DB dominates
B, and any a ∈ A \ {a1 , a2 } shares at most 3 + 3 = 6 < 7 = k blocks with ND (a1 ) ∪ ND (a2 ), so a
lies in at least one block of DB .
Theorem 5.2 (Non-Projective ∆ = 7 Counterexample and Self-Contained Bondage Staircase).
Across all five Hall (15, 7, 3) incidence graphs I(D1 ), . . . , I(D5 ) (∆ = 7, γ = 6):
(a) The exact bondage numbers follow the linear staircase b(I(Di )) = 13 − 2ki :
b I(D1 ) = 13,


b I(D2 ) = 11,


b I(D3 ) = 9,


b I(D4 ) = b I(D5 ) = 7.


(b) In particular, Hall Class II gives a non-projective ∆ = 7 counterexample to Teschner’s
conjecture:

11
21
3
b I(D2 ) = 11 = ∆ >
= ∆.
7
2
2
(c) The graphs I(D1 ), I(D2 ), and I(D3 ) are 6-vertex-critical with minx #Dom5 (I(Di ) − x) =
(28, 12, 4) and b(I(Di )) = ∆ + minx b(I(Di ) − x) = 7 + (6, 4, 2), whereas I(D4 ) (resp. I(D5 ))
fails 6-vertex-criticality at the unique vertex 0A (resp. 0B ) and attains the isolating bound
b(I(Di )) = ∆ = 7 of Lemma 2.3(a).
Proof. Since I(D5 ) ∼
= I(D4 ) via transpose, it suffices to certify i ∈ {1, 2, 3, 4}.
Upper bounds (all four kernel-verified in Lean 4). In each of I(D1 ), . . . , I(D4 ), vertex 0A
has degree 7 with neighborhood {1B , 3B , 5B , 7B , 9B , 11B , 13B }. Isolating 0A (7 edges) together with
the sub-cuts
I(D1 ) (7 + 6 = 13) : {(3A , 1B ), (4A , 1B ), (7A , 1B ), (8A , 1B ), (11A , 1B ), (12A , 1B )},
I(D2 ) (7 + 4 = 11) : {(1A , 3B ), (2A , 3B ), (9A , 9B ), (10A , 13B )},
I(D3 ) (7 + 2 = 9) : {(5A , 11B ), (6A , 3B )},
I(D4 ) (7 + 0 = 7) :

∅,

leaves zero surviving 5-dominating sets in I(Di ) − 0A , as kernel-verified by OV88.inc_pg32_cut1
3_destroys_all_6doms, OV88.inc_hall2_cut11_destroys_all_6doms, OV88.inc_hall3_cut9_destro
ys_all_6doms, and OV88.inc_hall4_cut7_non_vc_at_0A. By Lemma 2.3, b(I(Di )) ≤ 13, 11, 9, 7 for
i = 1, 2, 3, 4.

Exact vertex-criticality profiles. Exhaustive zero-float enumeration in src/verify_ov88.py
computes #Dom5 (I(Di ) − x) for all 30 vertices x ∈ A ⊔ B:
• I(D1 ): {2815 } on A and {2815 } on B (vertex-transitive, 6-VC);
• I(D2 ): {123 , 2812 } on A and {123 , 2812 } on B (all 30 vertices 6-VC, min = 12 at 0A );
• I(D3 ): {41 , 206 , 288 } on A and {41 , 206 , 288 } on B (all 30 vertices 6-VC, min = 4 at 0A );
• I(D4 ): {01 , 2414 } on A (unique zero at 0A ) and {167 , 288 } on B (all 15 vertices of B are 6-VC).
Because the A-side and B-side profiles of I(D4 ) are distinct multisets, D4 is not self-dual, confirming
D4 ∼
̸ D4⊤ = D5 .
=

9


Lower bounds (semantically audited CNFs and official LRAT certification).
• I(D1 ) = I(PG(3, 2)), b ≥ 13 (self-contained inside this paper; see also [4]):
(i) Isolating branch (maxv dF (v) = 7): By vertex-transitivity of I(PG(3, 2)), assume WLOG
dF (0A ) = 7. The exact CNF inc_pg32_iso_K5 over all 28 five-dominating sets of I(PG(3, 2))−
0A at budget ≤ 5 is UNSAT (Table 2), proving b(I(PG(3, 2)) − 0A ) = 6 and ruling out all
isolating cuts of size ≤ 12.
(ii) Non-isolating branch (maxv dF (v) ≤ 6): By Lemma 2.4 (using self-duality of PG(3, 2)),
assume WLOG F destroys all 35 lines L ∈ LA . Let MA = maxa∈A dF (a) ∈
{1, . . . , 6} (since 12 > 0, MA ≥ 1). By GL(4, 2)-transitivity on A, assume WLOG
dF (0A ) = MA . The stabilizer StabGL(4,2) (0A ) acts on the 7-element neighborhood
∼ PG(2, 2) as GL(3, 2) (order 168), partitioning the
NI (0A ) = {1B , 3B , 5B , 7B , 9B , 11B , 13B } =
MA -subsets of NI (0A ) for 1 ≤ MA ≤ 6 into exactly 8 orbits: one each for MA ∈ {1, 2, 5, 6},
two for MA = 3 (a Fano dual line {1, 3, 5} vs. a triangle {1, 3, 7}), and two for MA = 4 (their
complements {7, 9, 11, 13} and {1, 3, 5, 7}). All 8 sound relaxation CNFs (inc_pg32_MA1–
inc_pg32_MA6, combining the 35 line clauses with CEGAR-discovered genuine 6-dominating
sets) are semantically audited by src/verify_cnf_semantics.py and certified UNSAT
(Table 2; 7/8 LRAT proofs bundled directly).
• I(D2 ) at K = 10 and I(D3 ) at K = 8: For each i ∈ {2, 3} with budget K ∈ {10, 8}:
(i) Isolating branch (maxv dF (v) = 7): Since D2 and D3 are self-dual (Lean 4: OV88.hall_II_s
elf_dual, OV88.hall_III_self_dual), assume WLOG some a0 ∈ A is isolated. The exact
disjunction CNF inc_hall2_iso_K10 (resp. inc_hall3_iso_K8) uses 15 selector variables
W
s0 , . . . , s14 ( sa0 , forcing all 7 edges at a0 and destruction of all 5-dominating sets of
I(Di ) − a0 ) at budget |F | ≤ K. Both are semantically audited and LRAT-certified UNSAT
(both LRAT proofs bundled directly!), proving b(I(D2 ) − v) ≥ 4 and b(I(D3 ) − v) ≥ 2 for
all 30 vertices v ∈ A ⊔ B.
(ii) Non-isolating branch (maxv dF (v) ≤ 6): By (i) and Lemma 2.4, dF (v) ≤ 6 for all v and
WLOG F destroys every L ∈ LA . Combining these with 75 (resp. 52) verified 6-dominating
sets gives the semantically audited UNSAT CNFs inc_hall2_K10 and inc_hall3_K8 (Table 2).
• I(D4 ), b ≥ 7: The pure CEGAR CNF inc_hall4_K6 (36 verified 6-dominating sets, budget ≤ 6,
zero auxiliary assumptions) is semantically audited and LRAT-certified UNSAT (Table 2).

6

General Hadamard (4t − 1, 2t − 1, t − 1) Non-Incidence Domination
Barrier

The line-destruction mechanism of Theorem 4.2 extends directly to all Hadamard designs.
Theorem 6.1 (General Hadamard Non-Incidence Barrier). Let D = (A, B, I) be any symmetric
(4t − 1, 2t − 1, t − 1) Hadamard design with t ≥ 2, and let G = I(D) (which is 2t-regular on 8t − 2
vertices).
(a) For any two distinct points a1 , a2 ∈ A with common blocks SB = ND (a1 )∩ND (a2 ) (|SB | = t−1),
the (t + 1)-element set D = {a1 , a2 } ∪ SB is a dominating set of I(D) if and only if the line
a1 a2 has size 2.
(b) Every non-projective Hadamard (4t − 1, 2t − 1, t − 1) design (t ≥ 3) admits at least one
(t + 1)-dominating set of type (2, t − 1) in I(D), and hence satisfies γ(I(D)) ≤ t + 1.
(c) Concrete boundary regimes (proved analytically below):
10


• t = 2 (PG(2, 2), (7, 3, 1)):
γ(I(PG(2, 2))) = 4 = t + 2.

every line has size 3, no (2, 1) set dominates, and

• t = 3 (unique Paley biplane (11, 5, 2)): every line has size 2; since t − 1 = 2, the type-(2, 2)
sets generated from A-pairsand B-pairs coincide bijectively, giving γ(I(Paley11 )) = 4 = t+1,
#Dom4 (I(Paley11 )) = 11
2 = 55, and γ(I(Paley11 ) − x) = 4 for every x (non-VC, hence
b ≤ 6).
• t = 4 (Hall (15, 7, 3) designs): since 2 ̸= t − 1 = 3, types (2, 3) and (3, 2) are disjoint,
recovering Theorem 4.2: #Dom5 (I(D)) = 210 − 3(LA + LB ).
Proof. For (a), in I(D) every vertex has degree 2t, and two distinct points a1 , a2 ∈ A miss
exactly (4t − 1) − (2t + 2t − t) = t − 1 blocks (Lean 4: OV88.hadamard_comp_pair_miss), namely
SB = ND (a1 )∩ND (a2 ). Thus D = {a1 , a2 }∪SB always dominates all of B. A vertex a ∈ A\{a1 , a2 }
is missed by SB in I(D) iff a is incident in D to every b ∈ SB , i.e. iff a ∈ a1 a2 \ {a1 , a2 }. Hence D
dominates A iff |a1 a2 | = 2.
For (b), by Lemma 4.1, every line has size 2 or 3, and all lines have size 3 iff every line
meets every block, which by Dembowski–Wagner [2] holds iff D ∼
= PG(d − 1, 2) (4t − 1 = 2d − 1).
Thus every non-projective Hadamard design (t ≥ 3) has at least one line of size 2, producing a
(t + 1)-dominating set via (a).
For (c):
• At t = 2, G = I(PG(2, 2)) is 4-regular on 7 + 7 vertices. No 3-set D = DA ⊔ DB dominates G:
types (3, 0), (0, 3) leave 4 vertices uncovered on their own side, while type (2, 1) with DB = {b}
leaves NPG(2,2) (b) (3 points of A) missed by b, exceeding |DA | = 2 (and type (1, 2) is dual).
Conversely, any pair of points plus two non-common blocks (e.g. choosing any point-line pair)
yields a 4-set dominating G, so γ = 4.
• At t = 3, Paley11 is the unique (11, 5, 2) biplane. For any x ∈ A, no 3-set D = DA ⊔ DB
dominates G − x: types (3, 0) and (0, 3) miss 7 or 8 vertices on their own side; type (2, 1) with
DB = {b} leaves at least |ND (b) \ {x}| ≥ 4 > 2 = |DA | points of A \ {x} missed; type (1, 2)
with DA = {a} leaves |ND (a)| = 5 > 2 = |DB | blocks missed. Hence γ(G − x) ≥ 4 for every
x, and γ(G) ≥ 4. For |D| = 4, types (4, 0), (0, 4), (3, 1), (1, 3) fail because 7 > 0 or 5 > 3, so
every 4-dominating set has type (2, 2). For any pair DA = {a1 , a2 }, DB is uniquely forced to
be SB = ND (a1 ) ∩ ND (a2 ) (|SB | = λ = 2), and since two distinct blocks of a biplane meet
in exactly
λ = 2 points, a1 a2 = {a1 , a2 } has size 2. Thus DA 7→ DA ∪ SB is a bijection from

the 11
=
55
point-pairs onto Dom4 (G) (independently cross-checked in src/verify_ov88.py),
2
giving γ(G) = γ(G − x) = 4 and #Dom4 (G) = 55.
• At t = 4, Theorem 4.2(b) gives #Dom5 (I(D)) = 210 − 3(LA + LB ).

7

Verification Artifacts, Semantic Auditing, and Scope

All computational and formal components of this paper are organized across four auditable layers
in the accompanying artifact bundle:
1. Zero-import Lean 4.36.0 kernel file (lean/OV88Delta8PG32AndHall15Bondage.lean): Compiles under lean -DwarningAsError=true with zero imports, zero sorry, zero native_decide,
and zero Classical.choice. All 24/24 theorems are audited via #print axioms (data/lea
n_axioms_audit.txt), depending at most on propext and Quot.sound. These kernel-check:
the elementary M ≤ 3 and Gale–Ryser M ≤ 5 cherry bounds (OV88.cherry_bound_m_le_3_k13,
OV88.row_count_le_min, zero-axiom OV88.cherry_bound_m_le_5_k13), the 35 orthogonal linepairs (OV88.ibar_pg32_35_pairs_all_deg2), all five Hall (15, 7, 3) designs and line counts,

11


self-duality of Hall II and Hall III, arithmetic evaluation of 210 − 3(LA + LB ), all 8 optimal upper-bound edge cuts (including OV88.inc_pg32_cut13_destroys_all_6doms), and the
Hadamard/Teschner inequalities.
2. Pure-stdlib integer Python verifier (src/verify_ov88.py, tests/test_ov88.py): Selfaudited AST (0,0,0) (zero float literals, zero float() calls, zero true-division /), verifying
all 1,344 matrices of StabGL(4,2) (0A ), all five Hall designs, all exact domination counts, all 10
optimal cuts, every core dominating set in data/ov88_cegar_cores.json, and Paley (11, 5, 2).
3. Standalone independent CNF-to-graph semantic auditor (src/verify_cnf_semantics.p
y): Pure stdlib, AST (0,0,0), with zero imports from pysat or any solver. Parses every one
of the 20/20 compressed DIMACS CNFs in data/lrat_proofs/ directly from disk, checks full
64-character SHA-256 hashes against data/ov88_lrat_manifest.json, assigns every sequentialP
counter auxiliary variable an explicit threshold predicate P (s) = ( t≤i xt ≥ ℓ) and checks every
P
counter clause is a tautology under xt ≤ bound, checks every Tseitin AND-gate, unit, and
selector clause, and checks every kill clause against an independently verified dominating set (or
verified 3-point line under Lemma 2.4).
4. Dual-solver SAT + official drat-trim/lrat-check + pure-Python LRAT pipeline
(src/verify_ov88_sat.py, src/verify_lrat_pure.py): Portable CLI/env/PATH resolution (zero
hardcoded system paths). All 20/20 UNSAT formulas (Table 2) are certified by CaDiCaL 1.9.5,
Kissat 4.0.4, official drat-trim [12], official lrat-check, and stdlib-only src/verify_lrat_
pure.py.
Remark 7.1 (Explicit Verification Scope and Bundled Proofs). The Lean 4 file kernel-checks all
analytic cherry bounds (M ≤ 5), the 35 orthogonal pairs, all five Hall designs, self-duality of Hall II
and Hall III, and all eight optimal upper-bound cuts, whereas the 20 finite SAT/UNSAT lower bounds
(Table 2) are certified outside Lean by the semantic-auditor + dual-solver + drat-trim/lrat-check
+ pure-Python LRAT pipeline. All 20 compressed CNFs (182 KB total) and 13 compressed LRAT
proofs (16.7 MB total, marked with ∗ in Table 2)—including all three (3/3) LRAT proofs required
for Theorem 3.2 (ibar_pg32_M8, ibar_pg32_M7, ibar_pg32_M6), both isolating-branch proofs for
Hall II and Hall III, and 7/9 proofs for I(PG(3, 2))—are bundled directly in data/lrat_proofs/ and
verified live by pytest with zero external solver dependencies. The remaining 7 larger LRAT proofs
(76.8 MB compressed total) are regenerated from the bundled CNFs via src/verify_ov88_sat.py
against the full 64-character SHA-256 digests in data/ov88_lrat_manifest.json.

8

Open Problems

Our results suggest three concrete directions in extremal bondage and design theory:
Open Problem 8.1 (Higher-Degree Projective Complements I(PG(d, 2))). We have
γ(I(PG(2, 2))) = 4 (b = 7 = 74 ∆ at ∆ = 4 [3]) and b(I(PG(3, 2))) = 14 = 74 ∆ at ∆ = 8 (Theorem 3.2). Determine b(I(PG(4, 2))) (n = 62, ∆ = 16). Does lim inf d→∞ b(I(PG(d, 2)))/2d = 2?
Open Problem 8.2 (Degree-10 Paley Non-Incidence Graph I(Paley(19, 9, 4))). At t = 5, the
Paley (19, 9, 4) Hadamard design yields a 10-regular vertex-transitive bipartite complement G10 =
I(Paley(19, 9, 4)) on n = 38 vertices. Determine γ(G10 ), whether G10 is γ-vertex-critical, and
whether b(G10 ) > 15 = 32 ∆, which would provide a non-projective degree-10 counterexample to
Teschner’s conjecture.
Open Problem 8.3 (Bondage Staircase Across Higher-Order Hadamard Designs). At t = 4,
switching a single Hall coset reduces b(I(D)) by 2 per switch (13 → 11 → 9 → 7). For t = 8
(v = 31, ∆ = 15), coset switching from PG(4, 2) generates thousands of non-isomorphic Hadamard
(31, 15, 7) designs. Does a single coset switch from PG(4, 2) yield a non-projective ∆ = 15 Teschner
counterexample, and what is the supremum of b(I(D))/∆ over non-projective symmetric designs?
12


Table 2: Provenance manifest (data/ov88_lrat_manifest.json) for all 20/20 UNSAT proofs.
Full 64-character SHA-256 digests are recorded in the JSON manifest; 16-character prefixes are
displayed for width. Entries marked ∗ (13/20, including all 3/3 proofs of Theorem 3.2) have both
.cnf.xz and .lrat.xz bundled directly.
Proof Tag

Vars Clauses DRAT lines LRAT lines lrat.xz (B) CNF SHA-256 (16) LRAT SHA-256 (16)

ibar_pg32_M8∗
ibar_pg32_M7∗
ibar_pg32_M6∗

1,095
1,596
2,043

2,411
3,124
3,871

21,253
64,766
138,731

9,018
28,733
67,050

513,832 c883b8d5656cf97a
1,976,636 51fd87bd4f28440b
5,182,548 09da33ed7e3bf12e

07f6fa233cada6da
5ba72eb35e83d4d0
be02b33be334420a

ibar_hall2_K5∗
ibar_hall3_K6
ibar_hall4_K6

1,175
1,524
1,644

2,412
3,204
3,492

61,600
288,928
245,262

32,100
144,735
123,465

2,296,196 e366b70e033f611f
10,064,868 cf7cfbf9603bb6a4
8,469,892 9a28149067f97421

87fb420ba3539f1f
5fea04c1bfe20b01
c7fce426ad8dc0da

inc_pg32_iso_K5
843
inc_pg32_MA6∗
1,342
inc_pg32_MA5∗
1,575
inc_pg32_MA4_comp∗
1,724
inc_pg32_MA4_line∗
1,812
inc_pg32_MA3_line∗
1,947
inc_pg32_MA3_nonline∗ 1,952
inc_pg32_MA2
1,984
inc_pg32_MA1∗
1,789

1,634
2,735
3,159
3,517
3,720
4,065
4,087
4,211
3,800

303,484
3,649
7,164
37,505
28,683
49,999
81,699
190,960
4,426

158,287
770
2,908
17,374
11,390
21,607
33,603
94,291
1,245

8,030,908
33,528
171,584
858,336
496,636
1,013,520
1,838,208
5,786,440
24,884

5915b41403027cc0
c40111c5edd16ead
ac2ad50c34940575
a99b45ef67b0b1b6
75b7ae469d327bdd
0b0061ecdedb704d
a51302b1e4724dce
bafe731c9231a879
921b5f7486814ce9

f4f3f805876528f8
b115f6d9de63c346
2e11615775a7639f
40f28c44f0fb4d63
76b77ec0800fb7fd
ac2a19d336d2bdae
117bc591af7c346f
f487f473f426c9ff
ab2dfa547da7a13f

inc_hall2_iso_K10∗
inc_hall3_iso_K8∗
inc_hall2_K10
inc_hall3_K8
inc_hall4_K6

4,839
4,399
3,788
3,013
2,120

90,295
2,368
1,122,408
135,474
258,228

45,742
764
498,703
62,917
139,919

3,021,900
63,924
30,861,956
4,274,024
8,487,676

feefcb2f6901dd16
b3fc1f35ad8c28f0
f593327485823e89
8de774e86b8c2886
a3070fb7d1b8ce35

5de2f966a13070a8
37f78a2a55ba9cd4
8404080aaed09312
70b5e27c8ed95dbc
7a573cf0f73bec4b

2,072
1,874
1,776
1,439
1,051

References
[1] V. N. Bhat and S. S. Shrikhande, Non-isomorphic solutions of some balanced incomplete block
designs. I, J. Combin. Theory 9 (1970), 174–191.
[2] P. Dembowski and A. Wagner, Some characterizations of finite projective spaces, Arch. Math.
11 (1960), 465–469.
[3] L. Eriksson, A 14-Vertex Fano Biplane Disproof of Teschner’s Bondage-Number Conjecture, Girth-Driven Bondage Phase Transition, and Minimum-Order Bipartite Uniqueness,
AIRR.SCIENCE preprint ARR-2026-1AFHW7KN5Q8MBRSX v1, December 2026.
[4] L. Eriksson, Attaining the Universal 2∆ − 1 Bondage Bound at ∆ = 7 via PG(3, 2), AllDimension Projective Dichotomies, Global Minimum Order n = 14, and All-v ≥ 17 Cubic
Rigidity, AIRR.SCIENCE preprint ARR-2026-4HYGPESHWV8R8BX4 v1, December 2026.
[5] J. F. Fink, M. S. Jacobson, L. F. Kinch, and J. Roberts, The bondage number of a graph,
Discrete Math. 86 (1990), 47–57.
[6] M. Fischermann, D. Rautenbach, and L. Volkmann, Remarks on the bondage number of planar
graphs, Discrete Math. 260 (2003), 57–67.
[7] M. Hall, Jr., Hadamard matrices of order 16, Jet Propulsion Laboratory Research Summary
No. 36-10, Vol. 1 (1961), 21–26.
[8] B. L. Hartnell and D. F. Rall, Bounds on the bondage number of a graph, Discrete Math. 128
(1994), 173–177.
[9] U. Teschner, A new upper bound for the bondage number of graphs with small domination
number, Australas. J. Combin. 12 (1995), 27–36.
[10] U. Teschner, New results about the bondage number of a graph, Discrete Math. 171 (1997),
249–259.
13


[11] V. D. Tonchev, Combinatorial Configurations: Designs, Codes, Graphs, Pitman Monographs
and Surveys in Pure and Applied Mathematics, Vol. 40, Longman, 1988.
[12] N. Wetzler, M. J. H. Heule, and W. A. Hunt Jr., DRAT-trim: Efficient checking and trimming
using expressive clausal proofs, in: SAT 2014, LNCS 8561, Springer (2014), 422–429.
[13] J.-M. Xu, On bondage numbers of graphs: a survey with some comments, Int. J. Combin. 2013
(2013), Art. ID 595210, 34 pp.
[14] Y. Yavari, A counterexample to Teschner’s bondage-number conjecture, arXiv preprint
arXiv:2609.04257 [math.CO], September 2026.

14
