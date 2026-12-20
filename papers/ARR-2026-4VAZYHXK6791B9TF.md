# Regular K_3-irregular graphs with fewer triangles than edges, and a 9-regular example of order 22

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4VAZYHXK6791B9TF/](https://airr.science/papers/ARR-2026-4VAZYHXK6791B9TF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4VAZYHXK6791B9TF/ARR-2026-4VAZYHXK6791B9TF-v1.pdf](https://airr.science/papers/ARR-2026-4VAZYHXK6791B9TF/ARR-2026-4VAZYHXK6791B9TF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4VAZYHXK6791B9TF` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Bernardo Quintero
- **Subjects:** Combinatorics, Graph theory, Formalized mathematics
- **Keywords:** K3-irregular graphs, regular graphs, triangle count, extremal graph theory, bipartite-cut construction, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.55/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264vazyhxk6791b9tf.v1](https://n2t.net/ark:/77985/a1arr20264vazyhxk6791b9tf.v1)

## How to Cite

> Bernardo Quintero (2026). Regular K_3-irregular graphs with fewer triangles than edges, and a 9-regular example of order 22. AIRR.SCIENCE, ARR-2026-4VAZYHXK6791B9TF (v1). https://airr.science/papers/ARR-2026-4VAZYHXK6791B9TF/

```bibtex
@article{arr_2026_4vazyhxk6791b9tf,
  author  = {Bernardo Quintero},
  title   = {{Regular K_3-irregular graphs with fewer triangles than edges, and a 9-regular example of order 22}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4VAZYHXK6791B9TF (v1)},
  url     = {https://airr.science/papers/ARR-2026-4VAZYHXK6791B9TF/},
}
```

## Abstract

A finite simple graph G = (V, E) with T(G) triangles is K_3-irregular if its vertices belong to pairwise distinct numbers of triangles. We answer Question 2 of Hak, Kozerenko, and Serdiuk (arXiv:2507.18776v2) in the negative, establish universal lower bounds on T(G)/|E(G)|, and resolve the n = 22 case of their minimum-order problem (arXiv:2609.37978v3). First, via parallel variable neighborhood search, we construct 24 connected regular K_3-irregular graphs with T(G) <= |E(G)|, including strict counterexamples for all 17 consecutive regularities 9 <= r <= 25: notably G_{24,9} (|E| = 108, T = 100), G_{38,16} (T/|E| = 15/19, about 0.7895), G_{40,17} (T/|E| = 4/5), and G_{50,21} (T - |E| = -81). Using a balanced zero-overlap bipartite-cut construction with parity-uniform centered running-sum matrices, we construct an explicit infinite family of connected (19k)-regular K_3-irregular graphs on n = 50k vertices for every k = 14,555(s + 1) (s >= 0), covering both odd and even regularities, with |E| = 475k^2 and T = 442k^2 - 168k < (442/475)|E|, showing lim inf T(G)/|E(G)| <= 442/475 (about 0.9305) and |E(G)| - T(G) = Omega(n^2). Second, every finite regular K_3-irregular graph satisfies 3T(G) >= 2|E(G)|, and for n >= 2 the stricter bound 6T(G) >= 4|E(G)| + n holds; moreover, n >= 2 and T(G) <= |E(G)| imply 2r <= n <= 3r + 1 and connectivity. Third, we exhibit a connected 9-regular K_3-irregular graph G_{22,9} on 22 vertices (|E| = T = 99; connected 12-regular complement with T = 253), leaving only (n, r) = (20, 9) open. All four main theorems, all 24 witnesses, the complement of G_{22,9}, and the infinite family for all s in N are verified in Lean 4 + Mathlib (v4.34.1) with zero sorry, zero native_decide, and standard axioms only.

## Full Text

Regular K3-irregular graphs with fewer triangles than edges,
and a 9-regular example of order 22
Bernardo Quintero
Independent Research
bernardo.quintero@gmail.com

December 16, 2026

Abstract
A finite simple graph G = (V, E) with T (G) triangles is K3 -irregular if its vertices belong to
pairwise distinct numbers of triangles. We answer Question 2 of Hak, Kozerenko, and Serdiuk
(arXiv:2507.18776v2) in the negative, establish universal lower bounds on T (G)/|E(G)|, and
resolve the n = 22 case of their minimum-order problem (arXiv:2609.37978v3).
First, via parallel variable neighborhood search, we construct 24 connected regular K3 irregular graphs with T (G) ≤ |E(G)|, including strict counterexamples for all 17 consecutive
regularities 9 ≤ r ≤ 25: notably G24,9 (|E| = 108, T = 100), G38,16 (T /|E| = 15/19 ≈ 0.7895),
G40,17 (T /|E| = 4/5), and G50,21 (T − |E| = −81). Using a balanced zero-overlap bipartite-cut
construction with parity-uniform centered running-sum matrices, we construct an explicit
infinite family of connected (19k)-regular K3 -irregular graphs on n = 50k vertices for every
k = 14,555(s + 1) (s ≥ 0)—covering both odd and even regularities—with |E| = 475k 2
442
and T = 442k 2 − 168k < 475
|E|, showing lim inf T (G)/|E(G)| ≤ 442/475 ≈ 0.9305 and
2
|E(G)| − T (G) = Ω(n ).
Second, every finite regular K3 -irregular graph satisfies 3T (G) ≥ 2|E(G)|, and for n ≥ 2
the stricter bound 6T (G) ≥ 4|E(G)| + n holds; moreover, n ≥ 2 and T (G) ≤ |E(G)| imply
2r ≤ n ≤ 3r + 1 and connectivity.
Third, we exhibit a connected 9-regular K3 -irregular graph G22,9 on 22 vertices (|E| = T =
99; connected 12-regular complement with T = 253), leaving only (n, r) = (20, 9) open. All
four main theorems—all 24 witnesses, G22,9 , and the infinite family for all s ∈ N—are verified
in Lean 4 + Mathlib (v4.34.1) with zero sorry, zero native_decide, and standard axioms
only.

MSC 2020: 05C07, 05C35.
Keywords: regular graph, K3 -irregular graph, triangle-distinct graph, triangles versus edges,
formal verification, Lean 4.

1

Introduction

By the pigeonhole principle, no simple graph on n ≥ 2 vertices has pairwise distinct vertex degrees.
Chartrand, Holbert, Oellermann, and Swart [3] and Chartrand, Erdős, and Oellermann [2]
introduced F -degrees as a natural generalization: for a fixed graph F and a vertex v of a finite
simple graph G = (V, E), the F -degree of v is the number of subgraphs of G isomorphic to F that
contain v. When F = K3 , we denote by
tG (v) := |{{u, w} ⊆ NG (v) : uw ∈ E(G)}|
the K3 -degree (or triangle-degree) of v, and by T (G) := 13 v∈V (G) tG (v) the total number of
triangles in G. A graph G is K3 -irregular (or triangle-distinct) if tG (u) ̸= tG (v) for all distinct
u, v ∈ V (G); see also [1].
P

1


Chartrand, Erdős, and Oellermann [2] asked whether there exist nontrivial (n ≥ 2) regular
K3 -irregular graphs. After foundational observations on triangles in complements by Nair and
Vijayakumar [9], Stevanović, Ghebleh, Caporossi, Vijayakumar, and Stevanović [11] gave the first
explicit examples via variable neighborhood search, including a 10-regular example on 21 vertices.
Subsequently, Hak, Kozerenko, and Serdiuk [4] proved analytically that no nontrivial r-regular
K3 -irregular graph exists for r ≤ 7, discovered the first 9-regular example (on n = 24 vertices,
with |E| = 108 and T = 116), found examples for every 9 ≤ r ≤ 30, and posed four open questions
in [4, Section 8]. In September–October 2026, Hak, Kozerenko, and Serdiuk [5] eliminated r = 8 by
ILP-assisted case analysis (Question 1), while Zhang [12] constructed r-regular K3 -irregular graphs
for every r ≥ 30 (which, combined with the examples for 9 ≤ r ≤ 30 in [4], establishes existence
for all r ≥ 9, though not the inductive graph operation suggested in Question 3). Together, these
establish the exact regularity threshold: a nontrivial r-regular K3 -irregular graph exists if and
only if r ≥ 9.
Among the open questions remaining from [4, 5] (which also include Question 4 and the
graph-operation part of Question 3 in [4]), we address two:
(a) Question 2 of [4, Section 8]: “Is the number of triangles in a regular K3 -irregular graph
always greater than the number of edges? All our found graphs satisfy this property.”
(b) Minimum order for r = 9 in [5, Section 5]: Because regularity 1 ≤ r ≤ 8 is impossible
and regularity/K3 -irregularity is closed under complementation, every nontrivial regular
K3 -irregular graph has n ≥ 20 vertices ([5, Theorem 5.1]). Since (n, r) = (21, 10) exists [11]
and (n, r) = (24, 9) was the smallest known 9-regular graph [4], Hak, Kozerenko, and Serdiuk
highlighted resolving the existence of 9-regular K3 -irregular graphs on n = 20 and n = 22
vertices as the final step toward determining the smallest regular K3 -irregular graphs.

1.1

Main results

In this note we answer (a) in the negative (both across 17 consecutive small regularities and
asymptotically across both odd and even regularities via an explicit balanced infinite family),
establish general lower bounds and structural constraints on T (G)/|E(G)|, and resolve the n = 22
case of (b).
Theorem 1.1 (Counterexamples to Question 2 for all 9 ≤ r ≤ 25). There exist connected
r-regular K3 -irregular graphs with T (G) < |E(G)| for all 17 consecutive regularities 9 ≤ r ≤ 25.
In particular:
• For (n, r) = (24, 9), there is a connected graph G24,9 with |E| = 108, T = 100 (T − |E| = −8,
T /|E| = 25/27 ≈ 0.9259), and consecutive K3 -degrees 1, 2, . . . , 24.
• For (n, r) = (24, 10), there is a connected graph G24,10 with |E| = 120, T = 108 (T /|E| =
9/10 = 0.9000), and consecutive K3 -degrees 2, 3, . . . , 25.
• For (n, r) = (38, 16), there is a connected graph G38,16 with |E| = 304, T = 240, achieving
T /|E| = 15/19 ≈ 0.7895 < 0.79 (only 5 triangles above the universal distinctness floor
⌈38 · 37/6⌉ = 235) and containing a triangle-free vertex (t(0) = 0).
• For (n, r) = (40, 17), there is a connected graph G40,17 with |E| = 340, T = 272, achieving
T /|E| = 4/5 = 0.8000 and containing a triangle-free vertex (t(0) = 0).
• For (n, r) = (50, 21), there is a connected graph G50,21 with |E| = 525, T = 444, achieving
T − |E| = −81 and containing a triangle-free vertex (t(0) = 0).
Theorem 1.2 (Explicit balanced infinite family with T (G) < 442
475 |E(G)| across both parities).
For every integer s ≥ 0, set τ = s + 1 and k = 14,555 τ (where 14,555 = 205 · 71). There exists an
2


explicitly constructed connected (19k)-regular K3 -irregular simple graph Gs of order n = 50k (with
balanced bipartition |L| = |R| = 25k) satisfying
|E(Gs )| = 475k 2 ,

T (Gs ) = 442k 2 − 168k.

Consequently, for every s ≥ 0,
475 T (Gs ) = 442 |E(Gs )| − 79,800 k < 442 |E(Gs )|,
so T (Gs )/|E(Gs )| < 442/475 ≈ 0.9305, and
|E(Gs )| − T (Gs ) = 33k 2 + 168k =

33 2 84
n +
n = Ω(n2 ).
2500
25

Moreover, the regularity r = 19k = 276,545(s + 1) is odd for every even s and even for every
odd s. In particular, lim inf T (G)/|E(G)| ≤ 442/475 ≈ 0.9305 over connected regular K3 -irregular
graphs of either regularity parity.
The first two graphs in the family are:
• G0 (s = 0, k = 14,555, odd regularity r = 276,545): n = 727,750, |E| = 100,627,811,875,
T = 93,634,381,810 (T /|E| ≈ 0.93050202);
• G1 (s = 1, k = 29,110, even regularity r = 553,090): n = 1,455,500, |E| = 402,511,247,500,
T = 374,542,417,720 (T /|E| ≈ 0.93051417).
Theorem 1.3 (Universal lower bounds, order window, and connectivity). Let G be any finite
r-regular K3 -irregular simple graph on n vertices.
(i) (Universal lower bounds) Unconditionally, 3T (G) ≥ 2|E(G)| (i.e., T (G) ≥ 23 |E(G)|). Moreover, whenever n ≥ 2,
6T (G) ≥ 4|E(G)| + n


equivalently, 3T (G) ≥ 2|E(G)| + n2 ;

in particular, T (G) = 23 |E(G)| is never attained for n ≥ 2.
(ii) (Order window) If n ≥ 2 and T (G) ≤ |E(G)|, then 2r ≤ n ≤ 3r + 1.
(iii) (Automatic connectivity) If n ≥ 1 and T (G) ≤ |E(G)|, then G is connected.
Theorem 1.4 (A 9-regular K3 -irregular graph of order 22). There exists a connected 9-regular
K3 -irregular graph G22,9 on n = 22 vertices with |E(G22,9 )| = T (G22,9 ) = 99 and consecutive
K3 -degrees 3, 4, . . . , 24. Its complement G22,9 is a connected 12-regular K3 -irregular graph on 22
vertices with |E| = 132, T = 253, and K3 -degrees 24, 25, . . . , 45.
All four main theorems above—including all 24 small-regularity witnesses of Table 2, G22,9 , the
balanced infinite family for every s ∈ N (odd and even regularities), and all parts of Theorem 1.3—
have been formally verified in Lean 4 + Mathlib [7, 8] (Section 6), with zero sorry and zero
native_decide.

2

General bounds and structural properties

We first record three elementary facts for any finite r-regular K3 -irregular graph G = (V, E),
following [4, 9].
Lemma 2.1 (Preliminary bounds [4, 9]). Let G = (V, E) be a finite r-regular K3 -irregular graph
of order n.
3


(a) For every v ∈ V , tG (v) = n−1
− 23 r(n − r − 1) − tG (v); hence G is (n − 1 − r)-regular and
2
K3 -irregular.


(b) If n ≥ 2, then G contains neither false twins (N (u) = N (v)) nor true twins (uv ∈ E and
N (u) \ {v} = N (v) \ {u}). Consequently, for every v ∈ V ,
2r2 − nr + (n − r − 1) ≤ 2tG (v) ≤ r(r − 2).

(1)

(c) If n ≥ 2, then r ≥ 5 and n ≥ r + 3.
Proof. Part (a) is [9], Corollary 2.5. For (b), if u ̸= v are false twins then G[N (u)] = G[N (v)] so
tG (u) = tG (v); if they are true twins then swapping u and v is an isomorphism G[N (u)] ∼
= G[N (v)],
again giving tG (u) = tG (v). Fix v ∈ V and partition V = {v} ⊔ A ⊔ B with A = NG (v) (|A| = r)
and B = V \ ({v} ∪ A) (|B| = n − r − 1). Every a ∈ A has degG[A] (a) ≤ r − 2 (otherwise a
P
and v are true twins), so 2tG (v) = a∈A degG[A] (a) ≤ r(r − 2). Similarly, no b ∈ B is isolated
in G[B] (otherwise NG (b) = A, making b and v false twins), so 2|E(G[B])| ≥ |B| = n − r − 1.
Double-counting edges between A and B yields
r(r − 1) − 2tG (v) = |E(A, B)| = r(n − r − 1) − 2|E(G[B])|,
and substituting 2|E(G[B])| ≥ n − r − 1 gives 2tG (v) ≥ 2r2 − nr + (n − r − 1).
For (c), since n ≥ 2 and G has no false twins, r ≥ 1; since G has no true twins, G ̸= Kr+1 , so
B=
̸ ∅. Because G[B] has no isolated vertices, |B| ≥ 2, giving n = r + 1 + |B| ≥ r + 3. Meanwhile,
the n distinct integers tG (v) lie in [0, ⌊r(r − 2)/2⌋], so r + 3 ≤ n ≤ ⌊r(r − 2)/2⌋ + 1, forcing
2(r + 2) ≤ r(r − 2), i.e., r2 − 4r − 4 ≥ 0, hence r ≥ 5.
Note that Lemma 2.1(c) is completely elementary and suffices for Theorem 1.3 without
appealing to the analytical elimination of r = 7 in [4] or the ILP-assisted elimination of r = 8
in [5].
Proof of Theorem 1.3. Since tG : V → N is injective, if tG (v) ≥ m0 for all v ∈ V , then the shifted
values tG (v) − m0 are n distinct nonnegative integers, so
6T (G) = 2

X

tG (v) ≥ n 2m0 + n − 1 .

(2)


v∈V

First suppose n ≥ 2 and n ≤ 2r − 1. By Lemma 2.1(b)–(c), r ≥ 5 and every vertex satisfies
2tG (v) ≥ 2r2 − nr + (n − r − 1) > 0. Taking m0 = minv tG (v) in (2) gives
6 T (G) − |E(G)| ≥ n 2r2 − nr + (n − r − 1) + (n − 1) − 3r


= n (r − 2)(2r − 1 − n) + (r − 4) ≥ n(r − 4) > 0,


because r ≥ 5 and 2r − 1 − n ≥ 0. Thus T (G) > |E(G)| whenever 2 ≤ n ≤ 2r − 1.
Now prove (ii): if n ≥ 2 and T (G) ≤ |E(G)|, then n ≥ 2r by what was just shown. Taking
m0 = 0 in (2) yields n(n − 1) ≤ 6T (G) ≤ 6|E(G)| = 3nr, so n ≤ 3r + 1.
Next prove (i). For n ≤ 1, we have T (G) = |E(G)| = 0, so 3T (G) ≥ 2|E(G)|. Now assume
n ≥ 2 (whence r ≥ 5 by Lemma 2.1(c)); we show 6T (G) ≥ 4|E(G)| + n = n(2r + 1), which also
implies 3T (G) ≥ 2|E(G)|.
• If n ≥ 2r + 2, then (2) with m0 = 0 gives 6T (G) ≥ n(n − 1) ≥ n(2r + 1) = 4|E(G)| + n.
• If n = 2r + 1, we claim that tG (v) ≥ 1 for every v ∈ V . Suppose for contradiction that
tG (v) = 0, and let A = NG (v) (|A| = r) and B = V \ ({v} ∪ A) (|B| = r). Since tG (v) = 0,
A is independent, so every a ∈ A has |NG (a) ∩ B| = r − 1 and hence |E(A, B)| = r(r − 1).
Every w ∈ B satisfies degG[B] (w) ≥ 1 (no false twins) and therefore |NG (w) ∩ A| ≤ r − 1;
summing over w ∈ B forces |NG (w) ∩ A| = r − 1 and degG[B] (w) = 1 for every w ∈ B (so
4


G[B] is a perfect matching). Fix any a ∈ A, put B ′ = NG (a) ∩ B (|B ′ | = r − 1), and let ba
be the unique vertex in B \ B ′ . Since NG (a) = {v} ⊔ B ′ and A is independent,
2tG (a) =

X
x∈B ′

|NG (x) ∩ B ′ | =

X

degG[B] (x) − 1[ba x ∈ E] = (r − 1) − degG[B] (ba ) = r − 2.


x∈B ′

Thus every a ∈ A has the same K3 -degree (r − 2)/2, contradicting K3 -irregularity since
|A| = r ≥ 5. Hence m0 = 1 in (2) gives 6T (G) ≥ n(2 + 2r) > n(2r + 1) = 4|E(G)| + n.
• If n = 2r, then (1) gives 2tG (v) ≥ r − 1 for all v, so m0 = ⌊r/2⌋ satisfies 2m0 ≥ r − 1, and (2)
yields 6T (G) ≥ n(r − 1 + 2r − 1) = n(3r − 2) ≥ n(2r + 1) = 4|E(G)| + n (as r ≥ 5).
• If 2 ≤ n ≤ 2r − 1, we already proved 6T (G) > 6|E(G)| = 3nr ≥ n(2r + 1) = 4|E(G)| + n
(as r ≥ 5).
Finally prove (iii): assume n ≥ 1 and T (G) ≤ |E(G)|. If n = 1 (or r = 0, which forces
n = 1 by K3 -irregularity), G is connected. Otherwise n ≥ 2 and n ≤ 3r + 1 by (ii). Suppose for
contradiction that G has connected components C1 , . . . , Cq with q ≥ 2. Since triangles lie inside
single components, each induced subgraph G[Ci ] is r-regular and K3 -irregular, and has |Ci | ≥ 2
(as r ≥ 5). By Lemma 2.1(c), |Ci | ≥ r + 3 for every i. Since q ≥ 2, every component satisfies
2 ≤ |Ci | ≤ n − (r + 3) ≤ (3r + 1) − (r + 3) = 2r − 2 < 2r.
Hence T (G[Ci ]) > |E(G[Ci ])| for each i. Summing over i = 1, . . . , q gives T (G) =
Pq
i=1 |E(G[Ci ])| = |E(G)|, a contradiction.

Pq

i=1 T (G[Ci ]) >

Remark 2.2. Although T (G) = 23 |E(G)| is never attained for n ≥ 2 by Theorem 1.3(i), the
additive surplus n/6 contributes only n/(6|E(G)|) = 1/(3r) → 0 to T (G)/|E(G)|,
so 2/3 remains

the natural asymptotic lower barrier from the distinctness bound 3T ≥ n2 near n = 2r + 1;
whether lim inf T (G)/|E(G)| = 2/3 is open (Section 7). Note also that for strict inequality
T (G) < |E(G)|, the bound n(n − 1) ≤ 6T (G) ≤ 6|E(G)| − 6 = 3nr − 6 slightly tightens the
upper order endpoint to n ≤ 3r, while at n = 2r our proof gives T (G) ≥ 3r−2
3r |E(G)|, limiting the
deficit to |E(G)| − T (G) ≤ 32 r. None of our 24 witnesses achieves the boundary orders n = 2r or
n = 3r + 1 (they all satisfy 2r + 3 ≤ n ≤ 2r + 8).

3

Explicit counterexamples for all 9 ≤ r ≤ 25

By Theorem 1.3(ii), for r = 9 any graph with T (G) ≤ |E(G)| must have even order n ∈
{18, 20, 22, 24, 26, 28} (and n ≥ 20 by [5]). The first 9-regular K3 -irregular graph, constructed by
Hak et al. [4, Table 1], has n = 24, |E| = 108, and T = 116 (T − |E| = +8).
Our variable neighborhood search (Section 6) produced a counterexample to T (G) > |E(G)| at
the exact same parameters (n, r) = (24, 9): the connected graph G24,9 in Table 1 with |E| = 108,
T = 100 (T − |E| = −8, T /|E| = 25/27 ≈ 0.9259), diameter 3, clique number ω(G24,9 ) = 6, and
consecutive K3 -degrees t(v) = v + 1 ∈ {1, 2, . . . , 24}. Its graph6 encoding is
WlUlTPVPQmIWiBi?TBq_EO`U?oWhaGM|?c@]AvgO@a|ACJt

Notice that T = 100 is 8 above the unconditional distinctness floor ⌈24 · 23/6⌉ = 92, and 16 below
the baseline of [4].
Extending our search across 9 ≤ r ≤ 25 inside the window 2r ≤ n ≤ 3r + 1 produced 24 verified
connected regular K3 -irregular graphs with T (G) ≤ |E(G)|, including strict counterexamples
(T < |E|) for all 17 consecutive regularities r = 9, 10, . . . , 25 (Table 2; full graph6 strings in
Appendix A). All 24 graphs are formally verified in Lean 4 (RefutationOpenProblem2.lean).
Three empirical features of Table 2 are noteworthy:
5


Table 1: Adjacency lists and K3 -degrees of the connected 9-regular K3 -irregular graph G24,9
(|E| = 108, T = 100, T − |E| = −8, T /|E| = 25/27). Vertices are ordered so that t(v) = v + 1 for
0 ≤ v ≤ 23.
v

t(v)

0
1
2
3
4
5
6
7
8
9
10
11

1
2
3
4
5
6
7
8
9
10
11
12

Neighbors of v

v

t(v)

1, 3, 5, 6, 7, 12, 13, 14, 17
0, 2, 4, 8, 9, 10, 11, 15, 16
1, 3, 5, 6, 7, 12, 13, 14, 20
0, 2, 4, 8, 10, 11, 15, 18, 23
1, 3, 5, 6, 7, 12, 13, 14, 21
0, 2, 4, 8, 9, 10, 18, 19, 20
0, 2, 4, 8, 10, 11, 16, 19, 21
0, 2, 4, 8, 9, 10, 11, 19, 21
1, 3, 5, 6, 7, 17, 18, 22, 23
1, 5, 7, 14, 17, 18, 19, 21, 22
1, 3, 5, 6, 7, 12, 14, 19, 21
1, 3, 6, 7, 12, 14, 16, 19, 21

12
13
14
15
16
17
18
19
20
21
22
23

13
14
15
16
17
18
19
20
21
22
23
24

Neighbors of v
0, 2, 4, 10, 11, 14, 15, 19, 21
0, 2, 4, 15, 16, 18, 20, 22, 23
0, 2, 4, 9, 10, 11, 12, 19, 21
1, 3, 12, 13, 16, 17, 20, 22, 23
1, 6, 11, 13, 15, 17, 20, 22, 23
0, 8, 9, 15, 16, 18, 20, 22, 23
3, 5, 8, 9, 13, 17, 20, 22, 23
5, 6, 7, 9, 10, 11, 12, 14, 21
2, 5, 13, 15, 16, 17, 18, 22, 23
4, 6, 7, 9, 10, 11, 12, 14, 19
8, 9, 13, 15, 16, 17, 18, 20, 23
3, 8, 13, 15, 16, 17, 18, 20, 22

Table 2: All 24 verified connected regular K3 -irregular graphs with T (G) ≤ |E(G)| (all 24 formally
verified in Lean 4 in RefutationOpenProblem2.lean; bold rows mark the graphs highlighted in
Theorems 1.1 and 1.4). Here Tmin = ⌈n(n − 1)/6⌉ is the distinctness floor, diam is the diameter,
ω is the exact clique number, and “Cut” reports a large bipartition cut (|L|, |R|) stored explicitly
in witnesses.json (part sizes attaining a given cut value are not always unique). Superscript ⋆
marks consecutive K3 -degree intervals.
(n, r)

|E|

(22, 9)
(24, 9)
(23, 10)
(24, 10)
(26, 10)
(28, 11)
(28, 12)
(32, 13)
(32, 14)
(34, 14)
(36, 15)
(38, 16)
(40, 17)
(42, 18)
(44, 19)
(44, 20)
(46, 20)
(48, 20)
(48, 21)
(50, 21)
(50, 22)
(52, 23)
(54, 24)
(56, 25)

99
108
115
120
130
154
168
208
224
238
270
304
340
378
418
440
460
480
504
525
550
598
648
700

T T −|E| T /|E|
99
100
115
108
127
150
164
190
198
202
224
240
272
312
355
391
390
412
426
444
498
532
584
639

0
−8
0
−12
−3
−4
−4
−18
−26
−36
−46
−64
−68
−66
−63
−49
−70
−68
−78
−81
−52
−66
−64
−61

1 (1.0000)
25/27 (0.9259)
1 (1.0000)
9/10 (0.9000)
127/130 (0.9769)
75/77 (0.9740)
41/42 (0.9762)
95/104 (0.9135)
99/112 (0.8839)
101/119 (0.8487)
112/135 (0.8296)
15/19 (0.7895)
4/5 (0.8000)
52/63 (0.8254)
355/418 (0.8493)
391/440 (0.8886)
39/46 (0.8478)
103/120 (0.8583)
71/84 (0.8452)
148/175 (0.8457)
249/275 (0.9055)
266/299 (0.8896)
73/81 (0.9012)
639/700 (0.9129)

Tmin diam ω Cut (% of |E|) (|L|, |R|) K3 -deg range
77
92
85
92
109
126
126
166
166
187
210
235
260
287
316
316
345
376
376
409
409
442
477
514

6

3
3
3
3
3
3
2
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3

6
6
6
5
6
6
5
5
5
4
5
5
4
4
5
4
4
4
4
5
4
4
4
5

77 (77.8%)
86 (79.6%)
94 (81.7%)
98 (81.7%)
102 (78.5%)
124 (80.5%)
140 (83.3%)
175 (84.1%)
198 (88.4%)
204 (85.7%)
234 (86.7%)
276 (90.8%)
309 (90.9%)
342 (90.5%)
384 (91.9%)
406 (92.3%)
424 (92.2%)
434 (90.4%)
469 (93.1%)
487 (92.8%)
512 (93.1%)
553 (92.5%)
608 (93.8%)
660 (94.3%)

(11, 11)
(12, 12)
(11, 12)
(11, 13)
(13, 13)
(14, 14)
(13, 15)
(15, 17)
(15, 17)
(16, 18)
(18, 18)
(18, 20)
(19, 21)
(20, 22)
(22, 22)
(21, 23)
(22, 24)
(23, 25)
(23, 25)
(25, 25)
(24, 26)
(25, 27)
(27, 27)
(28, 28)

[3, 24]⋆
[1, 24]⋆
[4, 26]⋆
[2, 25]⋆
[2, 28]
[2, 32]
[4, 33]
[1, 37]
[3, 36]
[1, 39]
[1, 37]
[0, 47]
[0, 48]
[1, 52]
[1, 70]
[3, 82]
[1, 70]
[0, 75]
[1, 77]
[0, 85]
[1, 97]
[1, 102]
[2, 111]
[3, 129]


(1) Ratios at or below 0.80 near the distinctness floor: G38,16 achieves T = 240 (T /|E| =
15/19 ≈ 0.7895), lying just 5 triangles above the universal floor Tmin = 235 with its
first 33 vertices spanning every integer 0, 1, . . . , 32 consecutively; G40,17 achieves T = 272
(T /|E| = 4/5 = 0.8000 exact, 12 above Tmin = 260); and G50,21 reaches deficit T − |E| = −81.
(2) Triangle-free vertices and consecutive spectra: Four witnesses—G38,16 , G40,17 , G48,20 ,
and G50,21 —contain a triangle-free vertex t(0) = 0 (an independent neighborhood N (v)),
while G22,9 , G24,9 , G23,10 , and G24,10 all realize consecutive K3 -degree intervals.
(3) Near-bipartite anatomy: For r ≥ 14, every low-ratio counterexample sits near n ≈ 2.3 r
and admits a bipartition V = L⊔R capturing 85.7%–94.3% of all edges (e.g., 276/304 = 90.8%
for G38,16 , 309/340 = 90.9% for G40,17 , 487/525 = 92.8% for G50,21 , and 660/700 = 94.3%
for G56,25 ). Across all 16 witnesses with r ≥ 14, between 93.6% and 100% of all triangles
contain exactly one internal edge (and G[L], G[R] are triangle-free in G42,18 and G54,24 ),
directly motivating our balanced zero-overlap construction in Section 4.

A balanced infinite family with T (G) < 442
475 |E(G)|

4

We now prove Theorem 1.2 by combining three elementary ingredients: (i) a zero-overlap bipartitecut reduction that linearizes all K3 -degrees, (ii) a running-sum matrix lemma giving exact prescribed
row sums and constant column sums, and (iii) a parity-uniform centered coordinate φQ that yields
a balanced construction (|L| = |R| = 25k) covering both odd and even regularities simultaneously.

4.1

Three elementary lemmas

Lemma 4.1 (Zero-overlap linear reduction). Let HL = (L, EL ) and HR = (R, ER ) be finite
bipartite simple graphs with proper 2-colorings σL : L → {1, 2} and σR : R → {1, 2}, and let
M ∈ {0, 1}L×R be a cross non-edge matrix satisfying the zero-overlap condition
Mu,v = 1 =⇒ σL (u) = σR (v).

(3)

Form the simple graph G on L ⊔ R with internal graphs HL , HR and cross adjacency uv ∈
P
E(G) ⇐⇒ Mu,v = 0. Write dL (u) = degHL (u), dR (v) = degHR (v), cL (u) = v∈R Mu,v , and
P
cR (v) = u∈L Mu,v . Then:
(i) degG (u) = dL (u) + |R| − cL (u) for u ∈ L, and degG (v) = dR (v) + |L| − cR (v) for v ∈ R.
(ii) For every u ∈ L and every v ∈ R,
tG (u) = |ER | + dL (u) |R| − cL (u) −


cL (u′ ) − (M dR )u ,

(4)

cR (v ′ ) − (M ⊤ dL )v .

(5)

X
u′ ∈NHL (u)

tG (v) = |EL | + dR (v) |L| − cR (v) −


X
v ′ ∈N

HR (v)

−1
(1) with
(iii) If both color classes of L and R are nonempty and there exist u1 ∈ σL−1 (1), v1 ∈ σR
Mu1 ,v1 = 0, then G is connected.

Proof. Part (i) is immediate. For (ii), let u ∈ L. Since HL is triangle-free, every triangle through
u has either one other vertex in L and one in R (type LLR), or two vertices in R (type LRR).
• Type LLR: For each edge uu′ ∈ EL , we have σL (u) ̸= σL (u′ ), so by (3) no v ∈ R can
satisfy Mu,v = Mu′ ,v = 1. Hence the number of v ∈ R adjacent to both u and u′ is exactly
P
|R|−cL (u)−cL (u′ ). Summing over u′ ∈ NHL (u) gives dL (u)(|R|−cL (u))− u′ ∈NH (u) cL (u′ ).
L

7


• Type LRR: For each edge vv ′ ∈ ER , we have σR (v) ̸= σR (v ′ ), so by (3) at most one of
Mu,v , Mu,v′ equals 1. Thus (1−Mu,v )(1−Mu,v′ ) = 1−Mu,v −Mu,v′ . Summing over vv ′ ∈ ER
P
gives |ER | − v∈R Mu,v dR (v) = |ER | − (M dR )u .
Adding the two types yields (4), and (5) follows by swapping (L, HL , M ) with (R, HR , M ⊤ ).
−1
For (iii), write Lα = σL−1 (α) and Rα = σR
(α) (α ∈ {1, 2}). By (3), the pairs (L1 , R2 ) and
(L2 , R1 ) are complete bipartite in G. Using the cross edge u1 v1 ∈ E(G) and fixing any u2 ∈ L2 ,
v2 ∈ R2 , every vertex reaches v2 by a walk in G: x → v2 (x ∈ L1 ), y → u1 → v2 (y ∈ R2 ),
x → v1 → u1 → v2 (x ∈ L2 ), and y → u2 → v1 → u1 → v2 (y ∈ R1 ). Thus G is connected.
Note how (3) completely eliminates all quadratic entries Mu,v Mu′ ,v and Mu,v Mu,v′ . In the
balanced case |L| = |R| = mk, r = r0 k with r0 = m − δ, c0 = m − 2δ > 0, |EL | = |ER | = ek,
cL (u) = δk + dL (u), and cR (v) = δk + dR (v), equations (4)–(5) simplify symmetrically to
tG (u) = ek + dL (u) c0 k − dL (u) − ΣL (u) − (M dR )u ,

(6)

tG (v) = ek + dR (v) c0 k − dR (v) − ΣR (v) − (M ⊤ dL )v ,

(7)


where ΣL (u) :=

′
u′ ∈NHL (u) dL (u ) and ΣR (v) :=

P

′
v ′ ∈NHR (v) dR (v ).

P

Lemma 4.2 (Running-sum matrix). Let k ≥ 1 and let ρ0 , ρ1 , . . . , ρk−1 ∈ {0, 1, . . . , k} satisfy
Pk−1
Px−1
k×k by
x=0 ρx = ck for an integer c ∈ {0, . . . , k}. Set Px =
u=0 ρu and define R(k; ρ) ∈ {0, 1}
Ax,y = 1 (y − Px ) mod k < ρx


(0 ≤ x, y < k).

Then every row x has sum exactly ρx , and every column y has sum exactly c.
Proof. For each x, as z runs over {Px , Px + 1, . . . , Px + ρx − 1}, the residues z mod k are pairwise
distinct and give precisely the y ∈ {0, . . . , k − 1} with (y − Px ) mod k < ρx , so row x has sum ρx .
For any fixed y ∈ {0, . . . , k − 1} and integer N ≥ 0, the number of z ∈ {0, . . . , N − 1} with z ≡ y
(mod k) is χy (N ) := ⌊(N + k − 1 − y)/k⌋. Because [Px , Px + ρx ) has length ρx ≤ k, it contains
Ax,y = χy (Px + ρx ) − χy (Px ) integers congruent to y (mod k). Summing over x = 0, . . . , k − 1
with P0 = 0 and Pk = ck telescopes to χy (ck) − χy (0) = c.
Lemma 4.3 (Parity-uniform centered coordinates). Let Q ≥ 1 be any integer (odd or even), let
W = 2h + 1 be an odd integer, and set k = W Q. Define φQ : {0, . . . , Q − 1} → Z by
(

φQ (q) :=

q − ⌊Q/2⌋,
q − ⌊Q/2⌋ + 1,

if Q is odd, or if Q is even and q < Q/2,
if Q is even and q ≥ Q/2.

For x ∈ {0, . . . , k − 1}, set a(x) := φQ (⌊x/W ⌋), b(x) := (x mod W ) − h, and ψ(x) := W a(x) + b(x).
Then:
(i) (Zero-sum reversal) For every x ∈ {0, . . . , k−1}, a(k−1−x) = −a(x) and b(k−1−x) = −b(x);
P
Pk−1
Pk−1
hence k−1
x=0 a(x) =
x=0 b(x) =
x=0 ψ(x) = 0.
(ii) (Injectivity) The map x 7→ ψ(x) is injective on {0, . . . , k − 1}.
(iii) (Uniform magnitude bounds) For every x ∈ {0, . . . , k − 1},
|2a(x)| ≤ Q,

|b(x)| ≤ h,

|2ψ(x)| ≤ k + 2h.

Proof. Direct check on the two parities of Q shows φQ (Q − 1 − q) = −φQ (q), |2φQ (q)| ≤ Q,
Q−1
and injectivity of φQ on {0, . . . , Q − 1} (for odd Q, φQ maps bijectively onto [− Q−1
2 , 2 ]; for
even Q, onto [− Q2 , Q2 ] \ {0}). Writing x = W q + r with 0 ≤ q < Q and 0 ≤ r ≤ 2h, we have
k − 1 − x = W (Q − 1 − q) + (2h − r), giving (i). If ψ(x1 ) = ψ(x2 ), then W (a(x1 ) − a(x2 )) =
b(x2 ) − b(x1 ) ∈ [−2h, 2h]; since W = 2h + 1, this forces a(x1 ) = a(x2 ) and b(x1 ) = b(x2 ), hence
x1 = x2 by injectivity of φQ , proving (ii). Finally, |2ψ(x)| = |W ·2a(x)+2b(x)| ≤ W Q+2h = k+2h,
giving (iii).
8


4.2

Construction of the family Gs and proof of Theorem 1.2

Fix the balanced macro-parameters
m = 25,

m1 = 10,

m2 = 15,

δ = 6,

e = 17,

r0 = 19,

c0 = 13,

and the scaling constants
D = 205,

W = 71 (h = 35),

DW = 14,555.

Note that m1 + m2 = m = 25, r0 = m − δ = 19 is odd, c0 = m − 2δ = 13, and
442
2c0 e
2 · 13 · 17
=
=
≈ 0.930526.
mr0
25 · 19
475
(0)

(0)

Let HL and HR be the simple bipartite graphs on [10] ⊔ [15] (writing [p] = {0, . . . , p − 1})
(0)
(0)
with edge sets listed in Appendix B, having |E(HL )| = |E(HR )| = e = 17 and vertex degree
sequences
dX1 = (0, 0, 0, 0, 1, 2, 3, 3, 4, 4),

dX2 = (0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 2, 3, 4),

dY1 = (0, 0, 1, 1, 2, 2, 2, 3, 3, 3),

dY2 = (0, 0, 0, 0, 0, 0, 1, 1, 2, 2, 2, 2, 2, 2, 3),

with d2L = 92 and d2R = 76, so d2L + d2R = 168. Denote their neighbor-degree sums by
(0)
(0)
ΣXβ (i) := ΣL (i) on part β of HL and ΣYβ (j) := ΣR (j) on part β of HR (listed explicitly in
Appendix B).
(β)
(β)
For each block β ∈ {1, 2} (with p1 = 10, p2 = 15), let [pβ ] × [pβ ] = Srow ⊔ Scol be the
(1)
(2)
explicit row/column control partition in Appendix B (|Srow | = 50, |Srow | = 118), and let
Nβ , Vβ , Uβ , Eβ , Fβ , ∆β ∈ Zpβ ×pβ be the explicit integer matrices recorded there (Vβ , Eβ sup(β)
(β)
ported on Srow ; Uβ , Fβ supported on Scol ; max |Vβ , Uβ | = 69, Eβ , Fβ , ∆β ∈ {−1, 0, 1}). The
following five finite arithmetic properties are verified directly by pure-kernel reduction (rfl) in
InfiniteFamily.lean and independently by verify_k3.py:
P

P

P

P

(C1) Doubly constant base: Every row and column of Nβ sums to δD = 1230.
(C2) Unit two-scale slopes: For every row i of block β, j Vβ;ij = j Eβ;ij = 0, j dYβ (j)Vβ;ij =
P
P
P
W = 71, and j dYβ (j)Eβ;ij = 1. Symmetrically, for every column j, i Uβ;ij = i Fβ;ij = 0,
P
P
i dXβ (i)Uβ;ij = 71, and
i dXβ (i)Fβ;ij = 1.
P

P

P

(C3) Exact degree offsets: For each block β, ∆β has row sums dXβ (i) and column sums dYβ (j).
(C4) Parity-uniform cell validity for all τ = s + 1 ≥ 1: For every (i, j) in block β, writing
(β)
(β)
(ν, η) = (Vβ;ij , Eβ;ij ) on Srow and (Uβ;ij , Fβ;ij ) on Scol ,
2Nβ;ij W − D|ν| ≥ 1,

2(D − Nβ;ij )W − D|ν| ≥ 1,

2(Nβ;ij W + ∆β;ij ) − D|ν| − 2h|η| ≥ 0,
2(Nβ;ij W + ∆β;ij ) + D|ν| + 2h|η| ≤ 2DW
(in fact, verify_k3.py checks that the last two inequalities hold with positive slacks 1 and
4).

9


(C5) Parity-uniform strict separation of all 50 blocks for all τ = s + 1 ≥ 1: Define integer centers
and constant shifts for all 50 vertex classes by
TXβ (i) = D(e + c0 dXβ (i)) −

X

Nβ;ij dYβ (j),

j

cXβ (i) = −dXβ (i)2 − ΣXβ (i) −

X

∆β;ij dYβ (j),

j

TYβ (j) = D(e + c0 dYβ (j)) −

X

Nβ;ij dXβ (i),

i

cYβ (j) = −dYβ (j)2 − ΣYβ (j) −

X

∆β;ij dXβ (i).

i

Ordering the 50 blocks by strictly increasing Tu as u0 , u1 , . . . , u49 , every consecutive pair
(u, w) = (uℓ , uℓ+1 ) satisfies
Tw − Tu − D ≥ 1,
(Tw − Tu )W + (cw − cu ) − (DW + 2h) ≥ 1.
Proof of Theorem 1.2. Fix s ≥ 0, and put τ = s + 1 ≥ 1, Q = Dτ = 205τ , and k = W Q =
DW τ = 14,555 τ . Let a(x), b(x), ψ(x) (x ∈ [k]) be the parity-uniform coordinates of Lemma 4.3
for (Q, W, h).
Define the balanced vertex sets
L = X1 ⊔ X2 = ([10] × [k]) ⊔ ([15] × [k]),

R = Y1 ⊔ Y2 = ([10] × [k]) ⊔ ([15] × [k]),

so |L| = |R| = 25k and n = |L| + |R| = 50k. Let HL (resp. HR ) be k vertex-disjoint copies of
(0)
(0)
HL (resp. HR ), with copy x ∈ [k] placed on ([10] × {x}) ⊔ ([15] × {x}); thus |EL | = |ER | = 17k.
Color X1 , Y1 by 1 and X2 , Y2 by 2.
Build the block-diagonal cross non-edge matrix M = diag(M1 , M2 ) (which trivially satisfies (3)):
for each cell (i, j) of block β ∈ {1, 2}, define the integer sequence
(β)

ρij (x) := Nβ;ij W τ + ∆β;ij + a(x) ν + b(x) η
(β)

(x ∈ [k]),

(β)

where (ν, η) = (Vβ;ij , Eβ;ij ) on Srow and (Uβ;ij , Fβ;ij ) on Scol . By Lemma 4.3(iii), |2a(x)| ≤ Q =
(β)
D(s + 1) and |b(x)| ≤ h; multiplying ρij (x) by 2 and applying (C4) gives
(β)

2ρij (x) ≥ 2(Nβ;ij W + ∆β;ij ) − D|ν| − 2h|η| + s 2Nβ;ij W − D|ν| ≥ 0,


(β)


2k − 2ρij (x) ≥ 2DW − 2(Nβ;ij W + ∆β;ij ) − D|ν| − 2h|η| + s 2(D − Nβ;ij )W − D|ν| ≥ 0,
(β)


so 0 ≤ ρij (x) ≤ k for every s ≥ 0 and every x ∈ [k]. By Lemma 4.3(i),
(Nβ;ij W τ + ∆β;ij )k.


Pk−1 (β)

x=0 ρij (x) =
(β)
(β)
(β)
Place R(k; ρij ) in cell (i, j) ∈ Srow and its transpose R(k; ρij )⊤ in cell

(β)

(i, j) ∈ Scol . Let Gs be the graph of Lemma 4.1 for (HL , HR , M ).
Regularity and connectivity. By Lemma 4.2 and (C1)–(C3), every u ∈ L has cL (u) = δk + dL (u)
and every v ∈ R has cR (v) = δk + dR (v). By Lemma 4.1(i), Gs is (m − δ)k = 19k-regular. Since
19 · 14,555 = 276,545 is odd, r = 276,545(s + 1) is odd for every even s and even for every odd
s. For u1 = (0, 0) ∈ X1 , cL (u1 ) = 6k < 10k = |Y1 |, so some v1 ∈ Y1 has Mu1 ,v1 = 0; hence Gs is
connected by Lemma 4.1(iii) (and in fact has diameter 3, since every vertex of X1 has at least
4k − 4 > 0 neighbors in Y1 and every vertex of Y1 has at least 4k − 3 > 0 neighbors in X1 , while
(X1 , Y2 ) and (X2 , Y1 ) are complete bipartite).

10


Exact K3 -degrees and K3 -irregularity. By (C2) and ψ(x) = W a(x) + b(x), the weighted row
and column sums of M are
(M dR )Xβ (i,x) =

X


Nβ;ij dYβ (j) W τ +

X

j

(M ⊤ dL )Yβ (j,y) =

∆β;ij dYβ (j) + ψ(x),

j

X


Nβ;ij dXβ (i) W τ +

X

i

∆β;ij dXβ (i) + ψ(y).

i

Substituting into (6)–(7) gives, for every block u and coordinate x ∈ [k],
tGs (u, x) = Tu W τ + cu − ψ(x).
By Lemma 4.3(iii), 2tGs (u, x) lies in the interval [2(Tu W τ +cu )−(k +2h), 2(Tu W τ +cu )+(k +2h)].
For every consecutive pair (u, w) = (uℓ , uℓ+1 ), condition (C5) yields
2(Tw W τ + cw ) − (k + 2h) − 2(Tu W τ + cu ) + (k + 2h)


= 2 (Tw − Tu )W + (cw − cu ) − (DW + 2h) + 2sW (Tw − Tu − D) ≥ 2 > 0,


so the 50 block intervals are pairwise strictly disjoint. Within each block u, x 7→ tGs (u, x) is
injective by Lemma 4.3(ii). Hence all 50k vertices of Gs have pairwise distinct K3 -degrees.
Exact edge and triangle counts. We have |E(Gs )| = 12 (50k)(19k) = 475k 2 . Because HL and HR
are bipartite, every triangle in Gs contains a unique edge of HL or HR . By the zero-overlap count
in the proof of Lemma 4.1(ii), each edge uu′ ∈ EL lies in |R| − cL (u) − cL (u′ ) = c0 k − dL (u) − dL (u′ )
triangles, and each edge vv ′ ∈ ER lies in c0 k − dR (v) − dR (v ′ ) triangles. Summing over the 17k
edges of HL and 17k edges of HR yields
T (Gs ) = 2c0 e k 2 −


dL (u)2 +

X
(0)


dR (v)2 k = 442k 2 − 168k.

X
(0)

u∈V (HL )

v∈V (HR )

(Equivalently, summing tGs (u, x) with x ψ(x) = 0, u Tu = 271,830 = 3 · 442 · 205, and
P
2
u cu = −504 = −3 · 168 directly gives 3T (Gs ) = 3(442k − 168k).) Therefore 475 T (Gs ) −
442 |E(Gs )| = −79,800 k < 0, and |E(Gs )| − T (Gs ) = 33k 2 + 168k.
P

P

Remark 4.4. Within any balanced zero-overlap constant-copy construction (|L| = |R| = mk,
|EL | = |ER | = ek, c0 = m − 2δ), separating all 2m macro-blocks along the K3 -degree line
(0)
(0)
constrains the low-degree tail of HL , HR and keeps T /|E| bounded strictly away from 2/3.
Pushing the asymptotic infimum α∞ := lim inf n→∞ T (G)/|E(G)| (Section 7) substantially closer
to 2/3 therefore appears to require relaxing either the zero-overlap condition or the constant-copy
structure (for example, allowing non-bipartite internal graphs or multi-level cuts).

5

A 9-regular K3 -irregular graph of order 22

We now resolve the n = 22 case of the open challenge in Hak, Kozerenko, and Serdiuk [5], Section 5.
Table 3 gives the complete adjacency lists of a connected 9-regular K3 -irregular graph G22,9 on
n = 22 vertices (diameter 3, ω(G22,9 ) = 6, with a bipartition cut of 77 of its 99 edges, which
exhaustive search confirms is its exact maximum cut), whose graph6 encoding is
Us]JjiJWJhOJ\?EPMDkSc_csSR[RZ?KkwhlaPcfO

Its vertices have the consecutive K3 -degrees t(v) = v + 3 ∈ {3, 4, . . . , 24}, summing to 297 = 3 · 99.
Thus G22,9 also gives exact equality T (G22,9 ) = |E(G22,9 )| = 99, already answering Question 2
of [4] in the negative.
By Lemma 2.1(a),its complement G22,9 is 12-regular on 22 vertices (|E| = 132) with K3 3
degrees tG22,9 (v) = 21
2 − 2 · 9 · 12 − (v + 3) = 45 − v ∈ {24, 25, . . . , 45}, hence T (G22,9 ) = 253,
and it is likewise connected (diameter 2).
11


Table 3: Adjacency lists and K3 -degrees of the connected 9-regular K3 -irregular graph G22,9
(|E| = T = 99, t(v) = v + 3) and its connected 12-regular complement G22,9 (|E| = 132, T = 253,
t̄(v) = 45 − v).
v

t(v)/t̄(v)

0
1
2
3
4
5
6
7
8
9
10

3/45
4/44
5/43
6/42
7/41
8/40
9/39
10/38
11/37
12/36
13/35

Neighbors of v

v

t(v)/t̄(v)

1, 2, 3, 5, 8, 11, 15, 16, 18
0, 4, 6, 7, 9, 10, 12, 14, 21
0, 4, 6, 7, 9, 10, 12, 14, 20
0, 4, 6, 7, 10, 12, 13, 14, 17
1, 2, 3, 5, 8, 13, 15, 18, 20
0, 4, 6, 7, 10, 12, 17, 19, 21
1, 2, 3, 5, 8, 15, 16, 19, 21
1, 2, 3, 5, 8, 11, 13, 18, 20
0, 4, 6, 7, 9, 10, 14, 18, 20
1, 2, 8, 11, 15, 16, 17, 19, 21
1, 2, 3, 5, 8, 11, 14, 18, 20

11
12
13
14
15
16
17
18
19
20
21

14/34
15/33
16/32
17/31
18/30
19/29
20/28
21/27
22/26
23/25
24/24

Neighbors of v
0, 7, 9, 10, 13, 14, 18, 19, 20
1, 2, 3, 5, 15, 16, 17, 19, 21
3, 4, 7, 11, 14, 16, 17, 18, 20
1, 2, 3, 8, 10, 11, 13, 18, 20
0, 4, 6, 9, 12, 16, 17, 19, 21
0, 6, 9, 12, 13, 15, 17, 19, 21
3, 5, 9, 12, 13, 15, 16, 19, 21
0, 4, 7, 8, 10, 11, 13, 14, 20
5, 6, 9, 11, 12, 15, 16, 17, 21
2, 4, 7, 8, 10, 11, 13, 14, 18
1, 5, 6, 9, 12, 15, 16, 17, 19

Updated dichotomy for the smallest regular K3 -irregular graph. Combining Theorem 1.4
with [5, 11], the minimum order of a 9-regular K3 -irregular graph is now known to be either 20 or
22; this determines the second branch of the dichotomy in [5], leaving only (n, r) = (20, 9) open:
• If a 9-regular K3 -irregular graph of order 20 exists, then it (together with its 10-regular
complement) minimizes order (n = 20) while itself achieving the minimum regularity (r = 9).
• Otherwise, the minimum order of any regular K3 -irregular graph is n = 21 (attained by
the 10-regular graph of [11]), while the minimum order at the minimum regularity r = 9 is
n = 22 (attained by G22,9 ).
In exploratory local-search runs on (n, r) = (20, 9) (using our 32-core VNS solver k3_vns_pro.cpp
and an auxiliary simulated-annealing experiment of 2.36×109 moves), the search repeatedly reached
a single colliding pair of K3 -degrees (19 distinct values among 20 vertices) without finding a collisionfree graph. For reference, at (20, 9) Lemma 2.1(b) (and [4, Lemma 3.5]) restricts tG (v) ∈ {0, . . . , 31}
(equivalently, its 10-regular complement satisfies tG (v) = 36 − tG (v) ∈ {5, . . . , 36}, matching [4,
Lemma 3.7]), and because |B| = 10 with |E(G[B])| = 9 + tG (v), low K3 -degrees are substantially
more constrained than at n = 22; we leave the existence of (20, 9) open.

6

Computational search and Lean 4 formal verification

6.1

Variable neighborhood search and certificate synthesis

All 24 graphs in Table 2 were found by a multithreaded C++17 solver (k3_vns_pro.cpp) maintaining an r-regular simple graph via 64-bit adjacency bitmasks and exploring degree-preserving
2-switches (replacing two vertex-disjoint edges ab, cd with non-edges ac, bd). Because a single
2-switch affects only triangles touching {a, b, c, d}, all vertex K3 -degrees are updated incrementally
in O(r) bit operations via hardware popcount.
To eliminate K3 -degree collisions while driving T (G) below |E(G)|, the solver combines:
• Initialization: Balanced bipartite-circulant graphs (when n is even and n ≥ 2r), anti-circulant
graphs, and randomly mixed circulant graphs, followed by triangle-reducing 2-switches when
T (G) exceeds the current target cap Tcap , plus pool restarts from previously discovered
low-T valid graphs.
• Objective function: Across a 4-strategy
thread portfolio, a weighted combination of the
P ct 
colliding-pair count f0 = t 2 (where ct = |{v : t(v) = t}|), local proximity counts
P
( t ct ct+j for j ∈ {1, 2, 3}), a duplicate-crowding penalty, Stevanović et al.’s [11] spread
objective and a variance/low-T tie-breaker on selected threads, and a soft excess penalty
max(0, 3T (G) − 3Tcap ) with adaptive ratcheting of Tcap below |E(G)|.
12


• Search dynamics: Steepest-descent hill climbing (exact full 2-switch neighborhood scan
for |E| ≤ 260 or f0 ≤ 2, and sampled 2-switch scan otherwise) alternated with variable
neighborhood k-switch shaking (1 ≤ k ≤ 12, strictly non-worsening acceptance with random
tie-breaking) across parallel threads sharing a pool of best valid graphs.
For the balanced infinite family (Section 4), auxiliary Python synthesis scripts filtered candidate
degree sequences via Hall interval-packing hill climbing and solved for non-overlapping macro-block
orderings with CP-SAT (OR-Tools [10]) using AddNoOverlap constraints. Continuous margin
optimization via HiGHS [6] (scipy.optimize) maximized interior cell margin subject to strict
block separation, followed by decoupled W -first integer rounding: fixing integer (Vβ , Uβ ) at
W = 71, re-optimizing the continuous base matrix Bβ ∈ [0, 1]pβ ×pβ to maximize block-separation
slack, and solving pure integer feasibility for Nβ at D = 205, yielding DW = 14,555 with uniform
validity from τ = 1 onward. Because the resulting certificate (infinite_family_cert.json) is
completely self-contained and verified directly in Lean 4 and Python, only the verified certificate
and verifiers are required to check Theorem 1.2.

6.2

Independent verification and Lean 4 formalization

Every graph in Table 2 is independently verified by the shipped stdlib-only Python script
verify_k3.py, which checks: strict McKay graph6 decoding, simplicity and regularity, vertex K3 -degrees via both O(n3 ) triple enumeration and (A3 )uu /2, BFS connectivity and all-pairs
diameter, exact Tomita-pivoted Bron–Kerbosch clique number ω, deterministic bipartition cut
verification using the stored partition cut_L, and explicit construction of every complement graph
G. For the infinite family, verify_k3.py checks all symbolic certificate conditions (C1)–(C5)
(including the exact slacks 1 and 4 in (C4)) and stored metadata fields, runs exact full-matrix
(A3 )uu /2 checks of Lemmas 4.1 and 4.2 at both odd k = 3 (150 × 150) and even k = 4 (200 × 200),
and performs full running-sum verification of all 325 cells (computing every cell’s column sums
explicitly via O(k) cyclic interval difference arrays, plus direct entry-level 0/1 cross-adjacency
triangle-degree spot checks) and every vertex K3 -degree of both G0 (727,750 distinct values in
[1,882, 892,895], odd r = 276,545) and G1 (1,455,500 distinct values in [3,728, 1,785,862], even
r = 553,090), completing in ≈ 3 s locally.
In addition, all four main theorems of this paper—including all 24 graphs of Table 2, G22,9 , the
balanced infinite family for all s ∈ N (odd and even regularities), and all parts of Theorem 1.3—
have been formally verified in Lean 4 with Mathlib [7, 8] (leanprover/lean4:v4.34.1). Every
file compiles with lake build --wfail (zero errors, zero warnings), zero sorry, zero admit,
and zero native_decide (all finite checks are reduced purely inside the Lean kernel via rfl);
#print axioms confirms that all 17 exported theorems depend solely on the three standard Lean
axioms [propext, Classical.choice, Quot.sound] (Table 4). Auxiliary invariants in Table 2
(diameter, ω, and bipartition cuts) are verified by verify_k3.py.
As a sanity check on the proof-checking pipeline (not on the tightness of the bounds), mutating
key theorem targets (such as T (G38,16 ) = 240 to 239, 6T ≥ 4|E| + n to 6T ≥ 4|E| + n + 1, or
475T < 442|E| to 475T < 441|E|) caused the Lean build to reject the modified files.

7

Open problems

Our results suggest several natural open problems:
Problem 1. Triangle-to-edge infimum. Over all regular
K3 -irregular graphs G of order n =

∗
|V (G)| ≥ 2, set α := inf T (G)/|E(G)| and α∞ := lim inf n→∞ T (G)/|E(G)| . By
Theorems 1.1–1.3,
2
15
2
442
≤ α∗ ≤
≈ 0.7895,
≤ α∞ ≤
≈ 0.9305.
3
19
3
475
What are the exact values of α∗ and α∞ ? In particular, is α∞ = 2/3?
13


Table 4: Summary of Lean 4 + Mathlib (v4.34.1) formalization files (all in namespace
RegularK3Irregular). All three build with lake build --wfail (0 errors, 0 warnings, zero
sorry, zero native_decide, standard axioms only; wall-clock times with cached Mathlib).
File

Exported theorems (all audited by #print axioms)

GeneralTheorems.lean

isRegular_and_isK3Irregular_compl,
order_window_of_triangles_le_edges,
no_triangle_free_vertex_of_card_eq_two_mul_add_one,
six_mul_triangles_ge_four_mul_edges_add_card,
three_mul_triangles_ge_two_mul_edges,
connected_of_triangles_le_edges

Time Axioms
12 s propext,
Classical.choice,
Quot.sound

RefutationOpenProblem2.lean counterexample_24_9,
not_always_triangles_gt_edges,
not_always_triangles_ge_edges,
strict_counterexamples_regularities_9_to_25,
all_twentyfour_witnesses,
exists_22_9_with_12_regular_complement,
exists_highlighted_witnesses

75 s propext,
Classical.choice,
Quot.sound

InfiniteFamily.lean

29 s propext,
Classical.choice,
Quot.sound

infinite_family_strict_ratio (∀s ∈ N),
infinitely_many_odd_and_even_regularities,
infinitely_many_counterexamples,
unbounded_edge_triangle_deficit

Problem 2. All regularities r ≥ 9. Does there exist an r-regular K3 -irregular graph with
T (G) < |E(G)| for every integer r ≥ 9? (We have verified all 17 consecutive
regularities 9 ≤ r ≤ 25, as well as all r = 276,545(s + 1) of both parities; any such
graph is automatically connected by Theorem 1.3(iii).)
Problem 3. Minimum triangle counts at small parameters. What is the exact minimum of T (G)
among 9-regular K3 -irregular graphs of order 24 (currently in [92, 100]) and of order
22 (currently in [77, 99]), and among (38, 16) graphs (currently in [235, 240])? In
particular, is T (G) < 99 possible for (n, r) = (22, 9)?
Problem 4. The single remaining smallest case [5]. Does there exist a 9-regular K3 -irregular
graph on n = 20 vertices?

Data availability and reproducibility
All 24 verified graphs (witnesses.json), the complete balanced infinite-family certificate
(infinite_family_cert.json), the C++17 VNS solver (k3_vns_pro.cpp), the standalone
Python verifier (verify_k3.py), and the three Lean 4 formalization files (GeneralTheorems.lean,
RefutationOpenProblem2.lean, InfiniteFamily.lean, pinned to leanprover/lean4:v4.34.1
with Lake configuration and CI) are publicly available at
https://github.com/king-tero/regular-k3-irregular-graphs

Declaration of generative AI and AI-assisted technologies
During the preparation of this work, the author made substantial use of an AI research assistant
(Antigravity / Gemini) to design and run computational search scripts, formulate and refine the
balanced analytic infinite-family construction (including the parity-uniform centered running-sum
reduction), author the Lean 4 formal proofs, and draft and polish the manuscript. All four
main theorems were independently verified by the Lean 4 proof kernel (with zero sorry, zero
native_decide, and standard axioms only) and by the standalone Python verifier verify_k3.py.
The author reviewed the complete work and takes full responsibility for the content of the
publication.
14


References
[1] Z. Berikkyzy, B. Bjorkman, H. S. Blake, S. Jahanbekam, L. Keough, K. Moss, D. Rorabaugh, and
S. Shan, Triangle-degree and triangle-distinct graphs, Discrete Math. 347 (2024), Paper No. 113695, 8 pp.
doi:10.1016/j.disc.2023.113695.
[2] G. Chartrand, P. Erdős, and O. R. Oellermann, How to define an irregular graph, College Math. J. 19 (1988),
36–42. doi:10.2307/2686701.
[3] G. Chartrand, K. S. Holbert, O. R. Oellermann, and H. C. Swart, F -degrees in graphs, Ars Combin. 24 (1987),
133–148.
[4] A. Hak, S. Kozerenko, and A. Serdiuk, Regular K3 -irregular graphs, preprint, 2025 (v2, Aug. 2026),
arXiv:2507.18776v2.
[5] A. Hak, S. Kozerenko, and A. Serdiuk, There is no 8-regular K3 -irregular graph, preprint, 2026 (v3, Oct. 2026),
arXiv:2609.37978v3.
[6] Q. Huangfu and J. A. J. Hall, Parallelizing the dual revised simplex method, Math. Program. Comput. 10
(2018), 119–142. doi:10.1007/s12532-017-0130-5.
[7] The mathlib Community, The Lean mathematical library, in Proc. 9th ACM SIGPLAN Int. Conf. on Certified
Programs and Proofs (CPP 2020), ACM, 2020, pp. 367–381. doi:10.1145/3372885.3373824.
[8] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in Automated Deduction –
CADE 28, LNCS 12699, Springer, 2021, pp. 625–635. doi:10.1007/978-3-030-79876-5_37.
[9] B. R. Nair and A. Vijayakumar, About triangles in a graph and its complement, Discrete Math. 131 (1994),
205–210. doi:10.1016/0012-365X(94)90385-9.
[10] L. Perron and V. Furnon, OR-Tools, Google, https://developers.google.com/optimization/.
[11] D. Stevanović, M. Ghebleh, G. Caporossi, A. Vijayakumar, and S. Stevanović, On regular triangle-distinct
graphs, Comput. Appl. Math. 43 (2024), article no. 336, 19 pp. doi:10.1007/s40314-024-02854-9.
[12] Z. Zhang, Regular K3 -irregular graphs of every regularity at least nine, preprint, 2026, arXiv:2610.08478.

A

Graph6 encodings of all 24 verified witnesses

All graphs are labeled by strictly increasing K3 -degree (t(0) < t(1) < · · · < t(n − 1)). Full edge
lists, bipartition cuts, and K3 -degree sequences are also provided in machine-readable form in
witnesses.json.
(22,9) (|E| = 99, T = 99): Us]JjiJWJhOJ\?EPMDkSc_csSR[RZ?KkwhlaPcfO
(24,9) (|E| = 108, T = 100): WlUlTPVPQmIWiBi?TBq_EO`U?oWhaGM|?c@]AvgO@a|ACJt
(23,10) (|E| = 115, T = 115): V]NMU?rqHmxBLxHDEgGeBqISf[PilKPFrG`xDv`aTBr?
(24,10) (|E| = 120, T = 108): WXvUebOsE?D~IuJgDn@WsHcROBWBUwNBQOP^IzGO^XAiBRs
(26,10) (|E| = 130, T = 127): Y]NHmSpoMSXSHRq_eieP?aHWoOXgohcfODiSCTyOKQlHG|I?mDi@MDi_
(28,11) (|E| = 154, T = 150): [XvU`^PsUaDpsPIly?`\@JEj@@hCD`HoIOSR@kz@TOFG@I|ATjcBICz?w|aO`ofY
(28,12) (|E| = 168, T = 164): [Fz_~C\wnD[SwgwgBh}DDFEcXX?isgylf_?MF@UGYAds@B~CXqMBNjP?ZkdRCiHt
(32,13) (|E| = 208, T = 190): _?~v_^p{Va]?{OBn}?Ma?{O?Ke~A?G\x_MKykOR?[cc`pVG@nDbAHlu?R|SGXoTK?Z[TDpBp[
GDcTr_?g\ts

(32,14) (|E| = 224, T = 198): _?~vfbo{?^}?{?wA]@?\j{ACNFm_Ow]fsNqIB\z?^NSU@?mB|aiAlwd]@Qc_JNcY[AKHkJt@c
wJ}AJWCj[vO

(34,14) (|E| = 238, T = 202): a?B~vrw}Fo^?@~}?~?F_Cy?bw?EoC?NyoFl{@vI_LpkV?Ob@jWp@YLh?ydaOFokW?\vqGCT}P
R_OE~OOEuZcBPkfS?H]KlW

(36,15) (|E| = 270, T = 224): c?{GVnu|fk]o|_|_]OFk?x_?GnwRyvk?JS?EA\[\k?H}_?OA^iIAUqZ@NTDoQnPIAIq]?H_|l
?A|ahZc?MYs@~s@W?L[rawCSvlh?_nQvg

(38,16) (|E| = 304, T = 240): e??F~z{~FwZ_~?~?^?Fg?}?B{?Fw?Fw?Bk??n???F}p_^dm?x^{?q^{?Zu^?F}\C?~mW?B~KS
?D|m?ODndb?@\}OR?L~s`bG?Az^?K^|H@F?Bj|o?A{\FN?

15


(40,17) (|E| = 340, T = 272): g??F~z{~Fw^_~?~?Z_Fw??~zk?Ng?Vw?Bw??~?AFo?O?\]}n?A@?~tE_^snGFzNo?t\~?Bsui
?FxnC?FuLSCANriA?Nm]e?Ffeo`K_@@|}?\|ohW?Bt|`bb_@mKn_?VduyP

(42,18) (|E| = 378, T = 312): i?{GVnu|fk]o|_|_@N~k?A]ve?nk@Vk@Rs?g|?IEk@O]oC?A^PZA\c~@NyE_R{kOAJ|}?H~SS
Nc@OErk?AVwH}TS@AQtz?|c@OD}@MiQ_ZA^RM?o?Et~TJ?CW~uToA{nv?s?@TzLj_E?IvuuG

(44,19) (|E| = 418, T = 355): k??F~wB~Nx^c~G~G^CFX?~GB[_Fx?Fx?B{???s~~h??~c?A?u^x~??C~c??OE^zY?F~ZSBNvh
?E~tJ?E~LX?B^vGanG?@fOCzz\?_Yv{CB?vMbWC?vnqX?_WztgIGAuZZCk[?@SbnwK_Ax|mW?{Fzj`?@BofVLs

(44,20) (|E| = 440, T = 391): k?B~vrw}Fo?~}@}@^?_Nv}@FwCV_GfoG_Fzm}@CGNvY~?AD@}Jt@yxt?~XWfo?`V@}zscFxis
VoG@F^OG_TGErnSR@}wsCOMf]gE?~[oeWu@CMxDm@CG~f?nPygWoNU]WFU]@?JZ]wBZ|SPr_@t]guwo?J]Vnt?

(46,20) (|E| = 460, T = 390): m??F~z{~Fw^_~??~~_NwA~?R{@FwA?F|WB{}?~ffwA@]_GK}?O[?~mBZ_GMNW?Aa?zkbkA}uI
oFtcLfo?AaKB}[KP|?O[AgFhw[i_ZttsGn??\Ra?~abkSL_GMLvoF|{gcF?]Jb|[_[@@r^sO@k}[qk?EDk\aRK?D}Jrv@?AnaI]ro

(48,20) (|E| = 480, T = 412): oFwWvNex_rbMx`p`BM^KXE[sXrVKWWrefeKcxb?VKXO[Pd_xaH?xbBOBIWU~KPQ@EWsMvcGl?
nGXY??reC{KWrQ}AhbIOGZKHY@RbMITaPE[_FTEwbJOAAaEYVqeGBed~cMEOsHtaGXR?uWW?RAduM_WKWIPvm[?pQZUvk?BJPZjx_?CVv
mMW??Euxijp

(48,21) (|E| = 504, T = 426): o???F~}~f{]o~_~_^oFw?~_B}??B}~{?B{?A}_?_B|x?N}i~_?b?^~O~O?Pn{?CQ~_?bO@~xo
|{??YGBvbds@~Hyqr_?b@WBxzc]_L~eTA|_?aWY?^~SGClo?Ph\gBxXdsD?H~Wic{@~xoq@OAyjc{lOAnj`e`??v|pQQPF_?bdNvW?R~k
olJ??Pm~Uww

(50,21) (|E| = 525, T = 444): q??F~z{~Fw^_~?~??^~w@~?B{?ew?Fg@?B}^~?GGF}}~_CC~??G?~Vd_^XioFwmkn?G?[B~JT
NW@@QGF]}KVw??`p?}Fpano@?Rg?]yaPT|?GIHD?tutaM?^YQdTOF][cRC?LrpaigAvZAGiBO@@Pylw?}uKS[k@M^uAeI?vvu?aB?g@@p
hyz`_C@yY]m?IPTf}o`??No[j\F_

(50,22) (|E| = 550, T = 498): q???F~}~f{^o~_~_^oF{?~_?@~^{?N{?Jw?C?^}^w?G_L~[~_@@~_@D?N~T^k?Gg~_?DG@{zj
^{?GhV{?G@G@}YyZt_@DHGBvFUuTO?acd?^}Xsd?^}o_t?Nv|ZIGBnFOug?N}yqBO@|Yj\COAvpTug?BfrQsgDM?CSDn^?B{yUTcWBjEU
egQ_@|\QZCTN_?DsMVn??EyZ|tR?

(52,23) (|E| = 598, T = 532): s?{NngJ|GU}d|IAt}dNhO|IRs`FhQ?Ud{JU{|IO^hQB@Yvb|AOX|IOX]cGK_Ul{eApfezsh@c
OUh{dGUlKuJsh@cYATNexNhQAGu`YrrScxIOGEt{IOH?pU`GKbW_Ul|r?BAsnaX@wJUqJCJ_Ul{R@RGSLwvLVBSg@_JS}AdkcwIw_El{T
?]BMDGKB^fb?TBel[w]@I?RVSv~??LQvlZv??Cin\uxc

(54,24) (|E| = 648, T = 584): u???F~}~f{^o~_~_^oF{??^z}??B}F{?V}?I~_Afs?S^o@O?^|^~_A__Nqnm{?S@z_A_g@|t\
OB~jqvk?SCK@~p{P~_A_gNw?SDH^o?OC_~?A_Hg?]|V]T?L]lzJoB~hoQ|?\|JUF_@}ttW]OBZjqr[D{?SDNFo@vD{X[@?\|ZET_?@zjy
Q[P?F]bjIo]?VlDUV`U?V|ZSqAO?@}mJjwEJc?SNl?d^B_A_jnzkS??JwE|^^O

(56,25) (|E| = 700, T = 639): w???F~}~f{^o~_?^~oNwA?^jy?F{AV{AR}@G~?QF{AO?Ju~~_Q??^D}?Nq}V{AOJ~_Q@W@}Ty
GB|msfsA?JK?}viP?^l}eOBxn`q]oH?kf~_Q@Xi~_A@PM]oH?kuD{?OBLp?]huaX{@}uqGFOBtmsaKf[AOJLO\]@GDehN?^lmeD[WBDhs
uNbXoH?kpPx?^lueOKL?XLyePwP_MunHGMKg?|jsaN|I?ZlgfOwZG}@GDz{MHg?|n{qIkKO?AVsL~kv?

B

Complete balanced integer certificate for Theorem 1.2

For full self-containedness, we record the exact base graphs, cell control partitions, and integer
matrices used in Section 4 (also stored in infinite_family_cert.json and verified by rfl in
InfiniteFamily.lean).
Base bipartite graphs on [10] ⊔ [15]:
• E(HL(0) ) = {(4, 14), (5, 12), (5, 13), (6, 7), (6, 8), (6, 14), (7, 9), (7, 10), (7, 11), (8, 4), (8, 12), (8, 13),

(8, 14), (9, 5), (9, 6), (9, 13), (9, 14)} (17 edges; ΣX1 = (0, 0, 0, 0, 4, 5, 6, 3, 10, 9), ΣX2 = (0, 0, 0, 0, 4, 4, 4,
3, 3, 3, 3, 3, 6, 10, 12)).

• E(HR(0) ) = {(2, 13), (3, 14), (4, 7), (4, 8), (5, 9), (5, 10), (6, 11), (6, 12), (7, 8), (7, 9), (7, 14), (8, 10),

(8, 11), (8, 12), (9, 6), (9, 13), (9, 14)} (17 edges; ΣY1 = (0, 0, 2, 3, 3, 4, 4, 7, 6, 6), ΣY2 = (0, 0, 0, 0, 0, 0, 3,
2, 5, 5, 5, 5, 5, 4, 7)).

All 50 sorted block centers Tu (and constant shift cu ):
Y1 [0]: 129 (0); Y1 [1]: 335 (0); X1 [0]: 541 (0); X1 [1]: 747 (0); X2 [0]: 953 (0); X1 [2]: 1159 (0); X2 [1]: 1365 (0); X1 [3]: 1571 (0);
Y2 [0]: 1779 (0); Y2 [1]: 1985 (0); Y2 [2]: 2191 (0); Y2 [3]: 2397 (0); Y2 [4]: 2603 (0); Y2 [5]: 2809 (0); X2 [2]: 3015 (0); X2 [3]: 3221
(0); Y1 [2]: 3443 (-7); X2 [4]: 3650 (-8); X2 [5]: 3856 (-7); X2 [6]: 4062 (-7); X2 [7]: 4268 (-6); X1 [4]: 4475 (-8); Y1 [3]: 4776 (-8);

16


Y2 [6]: 4982 (-6); Y2 [7]: 5188 (-5); X2 [8]: 5395 (-6); X2 [9]: 5601 (-6); X2 [10]: 5807 (-6); X2 [11]: 6014 (-7); Y1 [4]: 6221 (-14);
X1 [5]: 6428 (-15); Y2 [8]: 6634 (-13); Y2 [9]: 6840 (-13); Y2 [10]: 7046 (-13); Y2 [11]: 7253 (-14); Y2 [12]: 7459 (-14); Y2 [13]: 7665
(-13); Y1 [5]: 7872 (-15); Y1 [6]: 8078 (-15); X2 [12]: 8284 (-12); Y1 [7]: 8807 (-24); X2 [13]: 9126 (-25); Y1 [8]: 9332 (-24); X1 [6]:
9538 (-21); Y2 [14]: 9839 (-22); X1 [7]: 10045 (-21); Y1 [9]: 10252 (-24); X2 [14]: 12053 (-37); X1 [8]: 12267 (-32); X1 [9]: 12474
(-36).
(1)

(1)

Block 1 control partition (10 × 10; r ∈ Srow [50 cells], c ∈ Scol [50 cells]):
i\j 0 1 2 3 4 5 6 7 8 9
0 r c r c r c r c r c
1 c r c r c r c r c r
2 r c r c r c r c r c
3 c r c r c r c r c r
4 r c r c r c r c r c
5 c r c r c r c r c r
6 r c r c r c r c r c
7 c r c r c r c r c r
8 r c r c r c r c r c
9 c r c r c r c r c r

Block 1 base matrix N1 (10 × 10, row/column sums 1230 = 6 · 205):
0
1
2
3
4
5
6
7
8
9
i\j
0
2
1 64 21 161 203 203 204 168 203
1 32
1 203 42 200 203 142 203 203
1
2
2 76 110 203 97 203 204 34 98 203
3 56 91 162 203 198 204 203
1 18 94
4 200 117 153 189
3 173 204
9 81 101
5 157 112 24 120
2 69 137 203 203 203
6 203 192 173 29 153
1
5 169 136 169
7 203 203 185 190 168 79 40 121 39
2
8 203 203 155 15 202 51
1 204 153 43
9 203 203 203 57 204 47 30 143 131
9
(1)

(1)

Block 1 coarse-slope matrix V1 /U1 (on Srow : V1 ; on Scol : U1 ; weighted sums W = 71):
i\j
0
1
2
3
4
5
6
7
8
9
0 −1
0 −44 −12 19 −1
1
0 25 −1
1
0 −22
0 −1 −23 −3 −1 25 −1
1
2 −1 −52 −34 −1
0 −1
0 −23 35 −1
3 −34 −23 −28 −1 −1
0 −1
0 −12 24
4 −3 43 −31 −11
0 −21
0 −1 34 −21
5 32 −35 14
1
1 32 −45
1 −1
1
8 −22 14 −21
0 −3 24 47
0
6 −1
7
1 −1 13 −10 23 −48 27 58 −17
1
8 −1
1 −34 10
0 23
0
0 35 23
9
1 −1
1 −34
0
0 20 34 31
1
(1)

(1)

Block 1 fine-slope matrix E1 /F1 (on Srow : E1 ; on Scol : F1 ; weighted sums 1):
i\j 0 1 2 3 4 5 6 7 8 9
0 0 0 0 0 0 0 −1 0 1 0
1 0 0 0 0 0 −1 0 0 0 1
2 0 0 0 0 0 0 −1 0 1 0
3 0 0 0 0 0 −1 0 0 0 1
4 0 0 0 0 0 0 −1 0 1 0
5 0 0 0 0 0 −1 0 0 0 1
6 0 −1 0 −1 0 −1 −1 −1 1 −1
7 −1 0 −1 0 −1 −1 −1 0 −1 1
8 0 1 0 1 0 1 −1 1 1 1
9 1 0 1 0 1 −1 1 0 1 1

17


Block 1 constant-offset matrix ∆1 (row sums dX1 (i), column sums dY1 (j)):
i\j 0 1 2 3 4 5 6 7 8 9
0 0 0 0 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0 0 0 0
2 0 0 0 0 0 0 0 0 0 0
3 0 0 0 0 0 0 0 0 0 0
4 0 0 0 0 0 0 0 1 0 0
5 0 0 0 0 0 0 0 0 1 1
6 0 0 0 0 1 1 1 0 0 0
7 0 0 0 0 0 0 0 1 1 1
8 0 0 1 1 1 1 0 0 0 0
9 0 0 0 0 0 0 1 1 1 1
(2)

(2)

Block 2 control partition (15 × 15; r ∈ Srow [118 cells], c ∈ Scol [107 cells]):
i\j
0
1
2
3
4
5
6
7
8
9
10
11
12
13
14

0 1 2 3 4 5 6 7 8 9 10 11 12 13 14
c c c c r r r r r r r r r r r
r r r c c c c c c c c c r c r
r c r r r r r r r r c r c c c
c c c r r r c c c r c r c r r
c c c r c r r c c c c r c r r
r r c r c r r c c c c c c r c
c c c r c r c c r r r c r r r
c c r r c c r r r r r r r r c
c c c r c r r r r r r c r c c
c c r r c c r r c c c r r c r
c r r c r r r r r r c c c r r
c r c r c c r c r r c c r c r
c c c r r r r r c r c r c c c
r c c c c r c r c c r r r r c
r r r r r c r r c r c c r c c

Block 2 base matrix N2 (15 × 15, row/column sums 1230 = 6 · 205):
i\j
0
1
2
3
4
5
6
7
8
9
10
11
12
13
14

0
1
2
3
4
5
6
7
8
9 10 11 12 13 14
1
1
1
5
1 55
1
2 57 171 187 139 203 203 203
1
1 35 29 75 106
1 16 48 83 135 202 125 202 171
4 108 89 203 203 203 169 202
2
2
2 37
3
2
1
102 199 165 173 203 203 52 88
2
1
2
1
3
2 34
1
1
1
2
1 13 96
3 45 161 203 202 153 171 177
12
1
1
1 11 52
6 204 169 175
3 83 159 153 200
1
1 34
1
5 35 175 101 202
3 135 77 202 200 58
24
1
2 51 24 84 199 42 199 200 200
1 53 115 35
203 108 202
1 167 69
6 203 48
6
2 166 17 28
4
200 106 133 196 21 145 179 132
2 24
1
1 86
2
2
132 204 100 197 203 67 118 195
2
2
1
2
3
2
2
203 170 203 144 201 191 95
8
2
2
2
2
2
2
3
202 203 203 188 98
3 106 30 47
2
1 46 99
1
1
50
2 32 37 15
2 26
2 202 194 204 148
5 113 198
94 124 29
2
2
2
1
2 203 204 152 123 117 34 141

(2)

(2)

Block 2 coarse-slope matrix V2 /U2 (on Srow : V2 ; on Scol : U2 ; weighted sums W = 71):
i\j
0
1
2
3
4
5
6
7
8
9
10
11
12
13
14
0
0
0
0 −3
0 −35
0
0
0
19
12
1
1
1
1
1
0
0 −24 −18 −51 −68
0 −11 −33 −57 −15
1
1 −1
23
0 −67 −41 −1 −1 −1
16
1
1
1 −1
25 −2 −1
0
2
3 −69 −1 −26 −22 −1 −1 −35 −60 −1
0 −1
0 −1
1
23
4
0
0
0 −1
0 −9 −32
0
0
30
0
0 −36
23
19
5
0
0
0
0
0 −36
1
0
0
19
0
0 −28
35
0
0
0
0
0
0 −24
17
66
0
0
0
0
0
1
23
6
7
14
0
0 −35
13
58
0 −1
0
0
0
0
35
1 −23
8
1
65
2
0
26 −35
0 −1
33
1
1 −23
1 −19 −1
9
1
1 −9 −1
1
1
0 −50
0
1
0
0
59 −1
1
10
50
0 −19 −4 −1 −46
60
2
1
1
0 −1 −1
1
1
11
1 −24
1 −42
1
8
62
5
1
1 −1 −1
1 −1
1
12
2
1
1
0 −38 −1
0
7
32
1
0
31
68
0
0
13 −34
1
22
25
10 −1
18 −1
1
7
0
0
0
36
1
14
0 −13 −20 −1 −1
1
0 −1
1
0
18
24
36
23
23

(2)

(2)

Block 2 fine-slope matrix E2 /F2 (on Srow : E2 ; on Scol : F2 ; weighted sums 1):
i\j
0
1
2
3
4
5
6
7
8
9 10 11 12 13 14
0
0
0
0
0
0
0
0
0
0
0
0
0
0 −1
1
1
0
0
0 −1 −1 −1
0
0
0 −1
0 −1 −1
0
1
2
0
0
0
0
0
0
0 −1
0
0
0
1
0 −1 −1
3 −1 −1 −1
0
0
0 −1 −1 −1
0 −1
0 −1 −1
1
4
0
0
0
0
0
0
0
0
0
0
0
0
0 −1
1
5
0
0
0
0
0
0 −1
0
0
0
0
0
0
1
0
6
0
0
0
0
0
0
1
0
0
0
0
0
0 −1
1
7
0
0
0
0
0
0
0 −1
0
0
0
0
0
1
0
8
0
0
0
0
0
0
0 −1
0
0
0
0
1
0
1
9
0
1
0
0
0
0
0
0
1
1
0
0 −1
0
1
10
0
0
0
1
0
0
0
0
0
0
0
0
1 −1
1
11
1
0
1
0
1
1
0
1
0
0
1
1 −1
1
1
12
0
0
0
0
0
0
0 −1
0
0
0
1
0
0
0
13
0
0
0
0
0
0
0 −1
0
0
0
0
0
1
0
14
0
0
0
0
0
0
0 −1
0
0
0
0
1
0
0

18


Block 2 constant-offset matrix ∆2 (row sums dX2 (i), column sums dY2 (j)):
i\j
0
1
2
3
4
5
6
7
8
9
10
11
12
13
14

0 1 2 3 4 5 6 7 8 9 10 11 12 13 14
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 1
0 0 0 0 0 0 0 0 1 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 1 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 1 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 1 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 1 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 1 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 1
0 0 0 0 0 0 1 1 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 1 1 1 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 1 1 1 1

19
