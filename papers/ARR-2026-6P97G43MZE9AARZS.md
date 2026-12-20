# Extremal Ky Fan k-Norms of Connected Graphs and Trees: Problems 3.34 and 3.35 of Nikiforov

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6P97G43MZE9AARZS/](https://airr.science/papers/ARR-2026-6P97G43MZE9AARZS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6P97G43MZE9AARZS/ARR-2026-6P97G43MZE9AARZS-v1.pdf](https://airr.science/papers/ARR-2026-6P97G43MZE9AARZS/ARR-2026-6P97G43MZE9AARZS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6P97G43MZE9AARZS` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem69
- **AIRR-RATING-1.4 Screening:** 7.68/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266p97g43mze9aarzs.v1](https://n2t.net/ark:/77985/a1arr20266p97g43mze9aarzs.v1)

## How to Cite

> Lluis Eriksson (2026). Extremal Ky Fan k-Norms of Connected Graphs and Trees: Problems 3.34 and 3.35 of Nikiforov. AIRR.SCIENCE, ARR-2026-6P97G43MZE9AARZS (v1). https://airr.science/papers/ARR-2026-6P97G43MZE9AARZS/

```bibtex
@article{arr_2026_6p97g43mze9aarzs,
  author  = {Lluis Eriksson},
  title   = {{Extremal Ky Fan k-Norms of Connected Graphs and Trees: Problems 3.34 and 3.35 of Nikiforov}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6P97G43MZE9AARZS (v1)},
  url     = {https://airr.science/papers/ARR-2026-6P97G43MZE9AARZS/},
}
```

## Abstract

Let G be a simple graph of order n with adjacency singular values _1(G) _n(G), and for an integer k 1 let Gk = _i=1^ (k,n) _i(G) denote its Ky Fan k-norm. In his survey Beyond graph energy: norms of graphs and matrices (Linear Algebra Appl.\ 506, 2016, Section~3.4), Nikiforov posed two open problems: Problem~3.34 asks whether the path P_n minimizes Gk among all connected graphs of sufficiently large order n for every k 2, and Problem~3.35 asks how large Tk can be among trees T of sufficiently large order n for every k 2. We resolve Problem~3.34 affirmatively for every k 2 with an explicit threshold N_0(k): for every connected graph G of order n N_0(k), Gk P_nk with equality if and only if G P_n. We also classify all connected graphs of order n N_0(k) with Gk < 2k, and establish a quadratic lower bound on the required order from stars: S_k^2-1k < P_k^2-1k for every k 4 (and S_73 < P_73), while S_nk 2k > P_nk for all n k^2 + 1; at n = k^2, S_k^2k < P_k^2k holds precisely for k 14. For Problem~3.35, we establish sharp leading-order asymptotics, a second-order parity phase transition, a matching-number rank-collapse theorem for all k 2, exact global maximizers for k \2, 4\, and an exact rank-4 reduction for k = 3. Setting c_k = 2k for even k and c_k = 2k - 1 for odd k, every bipartite graph G with m edges satisfies Gk c_k m, and among trees equality holds precisely for S_n (k=2), uniquely for the double star D(2,2) on n=6 vertices (k=3), and never for k 4. For every even k = 2r 4, we prove a matching two-sided deficit bound 2k(n-1) - _|T|=n T2r = _r(n^-3/2) via a vertex-cover spectral variance floor and balanced subdivided-path trees Q_n,2r, obtaining the exact second-order limit 12 r^3/2(r-1) along r (n-1). In sharp contrast, for every odd k = 2r+1 3, the deficit is O_r(n^-3/2) uniformly for all large n but drops to O_r(n^-7/2) along (4r+1) (n-1) via subdivided star-of-s

## Full Text

AIRR.SCIENCE · ARR-2026-6P97G43MZE9AARZS v1 [Mathematics] 19 Dec 2026

EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES:
PROBLEMS 3.34 AND 3.35 OF NIKIFOROV
LLUIS ERIKSSON
Abstract. Let G be a simple graph of order n with adjacency singular values σ1 (G) ≥ · · · ≥ σn (G),
P
and for an integer k ≥ 1 let ∥G∥[k] = min(k,n)
σi (G) denote its Ky Fan k-norm. In his survey
i=1
Beyond graph energy: norms of graphs and matrices (Linear Algebra Appl. 506, 2016, Section 3.4),
Nikiforov posed two open problems: Problem 3.34 asks whether the path Pn minimizes ∥G∥[k]
among all connected graphs of sufficiently large order n for every k ≥ 2, and Problem 3.35 asks how
large ∥T ∥[k] can be among trees T of sufficiently large order n for every k ≥ 2.
We resolve Problem 3.34 affirmatively for every k ≥ 2 with an explicit threshold N0 (k): for every
connected graph G of order n ≥ N0 (k), ∥G∥[k] ≥ ∥Pn ∥[k] with equality if and only if G ∼
= Pn . We
also classify all connected graphs of order n ≥ N0 (k) with ∥G∥[k] < 2k, and establish a quadratic
lower bound on the required order from stars: ∥Sk2 −1 ∥[k] < ∥Pk2 −1 ∥[k] for every k ≥ 4 (and
∥S7 ∥[3] < ∥P7 ∥[3] ), while ∥Sn ∥[k] ≥ 2k > ∥Pn ∥[k] for all n ≥ k2 + 1; at n = k2 , ∥Sk2 ∥[k] < ∥Pk2 ∥[k]
holds precisely for k ≥ 14.
For Problem 3.35, we establish sharp leading-order asymptotics, a second-order parity phase
transition, a matching-number rank-collapse theorem for all k ≥ 2, exact global maximizers for
k ∈ {2, 4}, and an exact rank-4 reduction for k = 3. Setting ck = 2k for even k and ck = 2k − 1 for
√
odd k, every bipartite graph G with m edges satisfies ∥G∥[k] ≤ ck m, and among trees equality
holds precisely for Sn (k = 2), uniquely for the double star D(2, 2) on n = 6 vertices (k = 3),
and
= 2r ≥ 4, we prove a matching two-sided deficit bound
p never for k ≥ 4. For every even k−3/2
2k(n − 1) − max|T |=n ∥T ∥[2r] = Θr (n
) via a vertex-cover spectral variance floor and balanced
subdivided-path trees Qn,2r , obtaining the exact second-order limit 12 r3/2 (r − 1) along r | (n − 1).
In sharp contrast, for every odd k = 2r + 1 ≥ 3, the deficit is Or (n−3/2 ) uniformly for all large n but
drops to Or (n−7/2 ) along (4r + 1) | (n − 1) via subdivided star-of-stars trees Wn,2r+1 . Finally, we
prove that for n ≥ Ntree (k) every maximizing tree has exact matching number ⌈k/2⌉, rank 2⌈k/2⌉,
and diameter at most 2⌈k/2⌉, and give completely computer-free proofs of unique global optimality
of S(2; ⌈(n − 3)/2⌉, ⌊(n − 3)/2⌋) for k = 4 (n ≥ 5) and rank-4 rigidity for k = 3 (n ≥ 6).

1. Introduction
Let G be a finite simple undirected graph of order n = |V (G)| with adjacency matrix A(G), real
eigenvalues λ1 (G) ≥ λ2 (G) ≥ · · · ≥ λn (G), and singular values σ1 (G) ≥ σ2 (G) ≥ · · · ≥ σn (G) ≥ 0,
obtained by ordering |λ1 (G)|, . . . , |λn (G)| nonincreasingly. For any integer k ≥ 1, the Ky Fan
k-norm of G is defined by
min(k,n)
X
∥G∥[k] :=
σi (G).
i=1

This family interpolates between the spectral radius ∥G∥[1] = λ1 (G) and the graph energy ∥G∥[n] =
P
E(G) = ni=1 |λi (G)|, systematically studied by Nikiforov [10].
In Section 3.4 of [10] (see also the preprint version arXiv:1510.02850, Section 3.4), Nikiforov
posed two extremal problems for the Ky Fan k-norm of connected graphs and trees:
Problem 3.34 ([10], Section 3.4). Let k ≥ 2 and let G be a connected graph of
sufficiently large order n. Is it true that ∥G∥[k] ≥ ∥Pn ∥[k] , where Pn is the path of
order n?
Date: December 2026.
1


2

LLUIS ERIKSSON

Problem 3.35 ([10], Section 3.4). Let k ≥ 2 and let T be a tree of sufficiently
large order n. How large can ∥T ∥[k] be?
1.1. Background and Related Work. At k = 1, it is classical that Pn uniquely minimizes√λ1 (G)
among all connected graphs of order n, while the star Sn uniquely maximizes λ1 (T ) = n − 1
among all trees of order n. At the opposite extreme k = n, the star Sn uniquely p
minimizes the√graph
energy E(G) among all connected graphs of every order n ≥ 2, since E(G) ≥ 2 |E(G)| ≥ 2 n − 1
with equality if and only if G is a complete bipartite graph of size n − 1, i.e., G ∼
= Sn . Problem 3.34
captures the transition between these two regimes: for fixed k ≥ 2, does the path Pn regain
minimality once n is large enough relative to k?
Related spectral quantities have been studied extensively. Mohar [9] introduced the
√sum of the k
Pk
1
largest (signed) adjacency eigenvalues Sk (G) = i=1 λi (G) and proved Sk (G) ≤ 2 ( k + 1)n. For
the Laplacian matrix L(G), Haemers, Mohammadian, and Tayfeh-Rezaie [5] studied Brouwer’s
conjecture on the sum of the k largest Laplacian eigenvalues, and Fritscher, Hoppen, Rocha, and
Trevisan [3] established sharp upper bounds for trees. Following Nikiforov’s survey [10], several
authors examined Ky Fan norms of Laplacian and Aα -matrices on trees and unicyclic graphs, as well
as bounds for Sk (G) on connected graphs. However, for non-bipartite graphs ∥G∥[k] couples both
positive and negative ends of the adjacency spectrum rather than Sk (G) alone, and for bipartite
graphs ∥T ∥[2r+1] = 2Sr (T ) + λr+1 (T ) introduces a parity asymmetry absent from Sk (T ). To the
best of our knowledge, both adjacency Problems 3.34 and 3.35 have remained open for general
k ≥ 2.
1.2. Notation and Graph Families. Throughout this paper, subscripts denote vertex counts
unless stated otherwise:
• Pn (n ≥ 1) is the path on n vertices; Cn (n ≥ 3) is the cycle on n vertices; Sn = K1,n−1
(n ≥ 2) is the star on n vertices.
• For positive integers a, b, c, T (a, b, c) denotes the spider with one vertex of degree 3 and
three pendant paths of edge lengths a, b, c (order a + b + c + 1).
e n (n ≥ 5) is the n-vertex tree obtained from a spine
• Dn := T (1, 1, n − 3) (n ≥ 4) and D
e 5 = K1,4
v1 . . . vn−4 (n − 4 ≥ 1) by attaching two leaves to v1 and two leaves to vn−4 (so D
e 6 = D(2, 2)).
and D
• The exceptional trees are E6 := T (1, 2, 2), E7 := T (1, 2, 3), E8 := T (1, 2, 4), and the
e6 := T (2, 2, 2) (7 vertices), E
e7 := T (1, 3, 3) (8 vertices), and
affine exceptional trees are E
e8 := T (1, 2, 5) (9 vertices).
E
• For a, b ≥ 1, the double star D(a, b) is the tree of order a + b + 2 obtained from an edge uv
by attaching a leaves to u and b leaves to v.
• For m ≥P
1 and a1 , . . . , am ≥ 1, the double-level star S(m; a1 , . . . , am ) is the tree of order
1+m+ m
j=1 aj formed by joining a central hub v0 to m centers c1 , . . . , cm and attaching
aj leaves to each cj . In particular, S(2; a, b) is the subdivided double star of order a + b + 3.
• ν(T ), ∆(G), and diam(G) denote the matching number, maximum degree, and diameter.
1.3. Main Results. For every integer k ≥ 2, define the path quadratic deficit constant

r(r + 1)(2r + 1)


k
if k = 2r,

X
3
AP (k) :=
⌈i/2⌉2 =
2


i=1
 (r + 1)(2r + 4r + 3) if k = 2r + 1,
3
and set
 p 
 p

Mk := AP (k) − 1, LA (k) := π Mk , LB (k) := π 152 Mk ,


N0 (k) := max 3k 2 + 24, (4k 2 )LA (k)+1 , 2 · 7LB (k) .

(1)

(2)
(3)


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

3

Theorem 1.1 (Affirmative resolution of Nikiforov Problem 3.34). Let k ≥ 2 be an integer, and let
N0 (k) be defined by (3).
(a) (Minimality and uniqueness.) For every connected graph G of order n ≥ N0 (k),
∥G∥[k] ≥ ∥Pn ∥[k] ,
with equality if and only if G ∼
= Pn .
(b) (Classification of connected graphs with ∥G∥[k] < 2k.) For every connected graph G of order
n ≥ N0 (k), the inequality ∥G∥[k] < 2k holds if and only if:
• k = 2 and n is even: G ∈ {Pn , Dn };
• k = 2 and n is odd: G ∈ {Pn , Dn , Cn };
e n }.
• k ≥ 3: G ∈ {Pn , Cn , Dn , D
2
(c) (Quadratic lower bound from stars.) For every
√ k ≥ 4 at order n = k − 1, and for2 k = 3 at
order n = 7, the star Sn satisfies ∥Sn ∥[k] = 2 n − 1 < ∥Pn ∥[k] (at k = 3 and n = k − 1 = 8,
√
one already has ∥S8 ∥[3] = 2 7 > ∥P8 ∥[3] ). Conversely, for every k ≥ 2 and every n ≥ k 2 + 1,
∥Sn ∥[k] ≥ 2k > ∥Pn ∥[k] . At the boundary n = k 2 , ∥Sk2 ∥[k] < ∥Pk2 ∥[k] holds for all k ≥ 14
and fails for 2 ≤ k ≤ 13.
Note that the explicit threshold N0 (k) in (3) grows rapidly with k (already N0 (2) = 2 · 739 and
log N0 (k) = Θ(k 3/2 log k)), whereas part (c) shows only that the true minimal order Nmin (k) for
Pn -minimality satisfies Nmin (k) ≥ k 2 + 1 for k ≥ 14. Determining the sharp order of growth of
Nmin (k) between Ω(k 2 ) and N0 (k) remains open.
Our next two theorems address Problem 3.35. For k ≥ 2, define the parity-split constant
(
2k
if k is even,
ck :=
2k − 1 if k is odd.
Theorem 1.2 (Sharp asymptotics, equality classification, and second-order parity dichotomy for
Problem 3.35). Let k ≥ 2 be an integer.
(a) (Upper bound.) Every bipartite graph G with m ≥ 1 edges satisfies
√
∥G∥[k] ≤ ck m.
√
√
For even k, this is the elementary Frobenius bound ∥G∥[k] ≤ k∥A(G)∥F = 2km valid for
all graphs; for odd k, bipartiteness strictly sharpens
the constant to 2k − 1. In particular,
p
every tree T of order n ≥ 2 satisfies ∥T ∥[k] ≤ ck (n − 1).
(b) (Exact equality classification for trees.) Among all trees T of order n ≥ 2, equality ∥T ∥[k] =
p
ck (n − 1) holds:
• for k = 2 and every n ≥ 2, if and only if T ∼
= Sn ;
√
• for k = 3, if and only if n = 6 and T ∼
= D(2, 2) (where ∥D(2, 2)∥[3] = 5 = 5 · 5);
p
• for k ≥ 4, never (strict inequality ∥T ∥[k] < ck (n − 1) holds for every tree T of every
order n ≥ 2).
(c) (Even k = 2r ≥ 4: matching Θr (n−3/2 ) deficit and exact second-order limit.) For every
r ≥ 2 and n ≥ 6r + 1, the balanced subdivided-path tree Qn,2r (defined in Section 4.2) satisfies
p
r3/2 (9r − 8)
0 < 2k(n − 1) − ∥Qn,2r ∥[2r] ≤
.
8(n − 1)3/2
Conversely, for every tree T of order n ≥ Ntree (2r) (defined in Theorem 1.3),
p
2r3/2 (r − 1)
,
2k(n − 1) − ∥T ∥[2r] ≥ √
( r + 1)2 (n − 1)3/2


4

LLUIS ERIKSSON

and asymptotically
lim inf (n − 1)3/2
n→∞

p
 r3/2 (r − 1)
2k(n − 1) − max ∥T ∥[2r] ≥
,
2
|T |=n

with exact equality along the progression r | (n − 1) (attained by Qn,2r ).
(d) (Odd k = 2r + 1 ≥ 3: uniform Or (n−3/2 ) bound and Or (n−7/2 ) convergence along (4r +
1) | (n − 1).) For every r ≥ 1 and n ≥ (4r + 1) max(2, r) + 1, the double-level star
∗
Tn,2r+1
= S(r + 1; a, . . . , a, b) with t = (n − 1)/(4r + 1), a = ⌊4t⌋ − 1, b = n − 2 − r − ra
satisfies
p
(4r + 1)3/2 (r2 + r)
∗
.
0 < (2k − 1)(n − 1) − ∥Tn,2r+1
∥[2r+1] <
4(n − 1)3/2
Moreover, whenever n = (4r + 1)t + 1 with integer t ≥ r + 1, the subdivided star-of-stars
Wn,2r+1 (defined in Section 4.2) satisfies
p
r2 (4r + 1)7/2
0 < (2k − 1)(n − 1) − ∥Wn,2r+1 ∥[2r+1] <
,
48(n − 1)7/2
2

7/2

(4r+1)
with exact leading term 5r
(1 + Or (n−1 )).
288(n−1)7/2

In particular, for every integer k ≥ 2, limn→∞ n−1/2 max|T |=n ∥T ∥[k] =

√

ck .

Theorem 1.3 (Matching-number rigidity and exact results for k = 3, 4). Let k ≥ 2 be an integer
m
m
.
and set m := ⌈k/2⌉, γm := 2m+1
(a) (Rank-collapse rigidity for all k ≥ 2.) For every tree T of order n with matching number
ν(T ) ≥ m + 1,
p
λm+1 (T )2 > γm
and
∥T ∥[k] < ck (n − 1 − γm ).
Setting C2 := 0, nbase (2) := 2, C2r := r3/2 (9r − 8)/8 and nbase (2r) := 6r + 1 for r ≥ 2, and
C2r+1 := (4r + 1)3/2 (r2 + r)/4 and nbase (2r + 1) := (4r + 1) max(2, r) + 1 for r ≥ 1, define


2Ck
Ntree (k) := 1 + max nbase (k) − 1, √
+1 .
ck γm
Then every tree T ∗ of order n ≥ Ntree (k) maximizing ∥T ∥[k] has exact matching number
ν(T ∗ ) = ⌈k/2⌉, exact adjacency rank rank(A(T ∗ )) = 2⌈k/2⌉, and diameter diam(T ∗ ) ≤
2⌈k/2⌉.
(b) (Unique global maximizer for k = 4 across all n ≥ 5.) For every integer n ≥ 5, the balanced
subdivided double star
 l n − 3 m j n − 3 k
S 2;
,
2
2
is the unique global maximizer of ∥T ∥[4] among all trees of order n (at n = 4, P4 = D(1, 1)
is the unique maximizer).
(c) (Exact rank-4 rigidity for k = 3 across all n ≥ 6.) For every integer n ≥ 6, every tree T ∗ of
order n maximizing ∥T ∥[3] satisfies ν(T ∗ ) = 2 (hence rank(A(T ∗ )) = 4) and belongs to the
family
{D(a, n − 2 − a) : 1 ≤ a ≤ n − 3} ∪ {S(2; a, n − 3 − a) : 1 ≤ a ≤ n − 4}.
The proofs of Theorems 1.2 and 1.3 are entirely self-contained and computer-free (every finite
rational inequality in Theorem 1.3(b) and (c) is checked explicitly in the text and independently
verified in Lean 4). The proof of Theorem 1.1 relies on the classical spectral gap λ1 (G) ≥ τ0 =
λ1 (T (1, 2, 6)) > 305/152 of Brouwer and Neumaier [2]; for completeness, Section 2 and Appendix A
also provide a self-contained exact-Q re-verification of this gap.


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

5

2. The Spectral Gap Above 2
For any connected graph G, its adjacency matrix A(G) is nonnegative and irreducible. By the
Perron-Frobenius theorem [7], λ1 (G) is simple with a strictly positive eigenvector y > 0, and proper
subgraph containment H ⊊ G implies λ1 (H) < λ1 (G). Moreover, if x > 0 satisfies A(G)x ≥ αx
coordinatewise with strict inequality in at least one coordinate, then λ1 (G) y ⊤ x = y ⊤ A(G)x > α y ⊤ x,
whence λ1 (G) > α.
Lemma 2.1 (Collatz-Wielandt bound for unicyclic pendant graphs). Let Cr + e (r ≥ 3) be the
graph obtained by attaching a single pendant edge to a vertex of Cr . Then
q
√
303
3/2
λ1 (Cr + e) > ϕ = 2 + 5 >
,
151
√
where ϕ = (1 + 5)/2 is the golden ratio. Moreover, ϕ3/2 is sharp as r → ∞, being the spectral
radius of the bi-infinite path with one pendant edge (the positive root of ρ4 − 4ρ2 − 1 = 0).
Proof. Label the cycle vertices 0, 1, . . . , r − 1 modulo√r, and let u be the pendant leaf √
adjacent to
0. Set α := ϕ3/2 . Since ϕ2 = ϕ + 1 and ϕ + ϕ−1 = 5,√we have ϕ3 = 2ϕ + 1 = 2 + 5 (solving
α4 −4α2 −1 = 0) and (ϕ1/2 +ϕ−1/2 )2 = ϕ+2+ϕ−1 = 2+ 5 = α2 , so ϕ1/2 +ϕ−1/2 = α. Define x > 0
on V (Cr + e) by x(u) := ϕ−3/2 and x(j) := ϕ−d(j)/2 for 0 ≤ j ≤ r − 1, where d(j) := min(j, r − j).
Evaluating Ax coordinatewise:
• At u: (Ax)(u) = x(0) = 1 = αx(u).
• At 0: (Ax)(0) = ϕ−3/2 + 2ϕ−1/2 = ϕ−1/2 (2 + ϕ−1 ) = ϕ−1/2 ϕ2 = αx(0).
• At 1 ≤ d(j) ≤ ⌊r/2⌋ − 1: (Ax)(j) = ϕ−(d(j)−1)/2 + ϕ−(d(j)+1)/2 = ϕ−d(j)/2 (ϕ1/2 + ϕ−1/2 ) =
αx(j).
• At an antipodal vertex j with d(j) = ⌊r/2⌋: if r = 2m (m ≥ 2), (Ax)(m) = 2ϕ−(m−1)/2 =
ϕ−m/2 (2ϕ1/2 ) > αx(m); if r = 2m + 1 (m ≥ 1), (Ax)(m) = ϕ−m/2 (ϕ1/2 + 1) > αx(m).
p
p
√
√
Thus λ1 (Cr + e) > α = 2 + 5. Squaring twice shows 2 + 5 > 303/151 ⇐⇒ (3032 − 2 ·
1512 )2 < 5 · 1514 , which is the exact integer inequality 2,135,086,849 < 2,599,428,005.
□
The following quantitative spectral gap is classical: Smith [11] classified all connected graphs with
λ1 (G) ≤ 2, Hoffman [6] studied limit points of spectral
above 2, and Brouwer and Neumaier [2]
p radii
√
classified all connected graphs with 2 < λ1 (G) < 2 + 5, showing that the minimum spectral
radius above 2 is attained uniquely by T (1, 2, 6) (the hyperbolic Coxeter diagram E10 , whose spectral
radius τ0 = Λ1/2 + Λ−1/2 is determined by Lehmer’s Salem number Λ ≈ 1.17628; see also McKee
and Smyth [8]). We record this result in the exact rational form required for Theorem 1.1 and
summarize our self-contained exact-Q re-verification.
Proposition 2.2 (Classical spectral gap above 2 [11, 2]). Let G be a finite connected simple graph.
Then either:
(1) λ1 (G) ≤ 2, in which case G is a Smith graph:
e n (n ≥ 5), E6 , E7 , E8 , E
e6 , E
e7 , E
e8 ;
Pn (n ≥ 1), Cn (n ≥ 3), Dn (n ≥ 4), D
or
(2) λ1 (G) ≥ τ0 := λ1 (T (1, 2, 6)), where τ0 is the unique root greater than 2 of
p10 (x) = x10 − 9x8 + 27x6 − 31x4 + 12x2 − 1,
satisfying p10 (2) = −1 and the exact rational bracket
1
305
303
1
2+
=
< τ0 <
=2+
.
152
152
151
151


6

LLUIS ERIKSSON

Self-contained verification sketch. The spectra of the infinite Smith families are standard [1]:
n
o
jπ
spec(Pn ) = 2 cos
:1≤j≤n ,
(4)
n+1
n
o
2jπ
spec(Cn ) = 2 cos
:0≤j ≤n−1 ,
(5)
n
o
n
(2j − 1)π
: 1 ≤ j ≤ n − 1 ∪ {0} (n ≥ 4),
(6)
spec(Dn ) = 2 cos
2(n − 1)
n
o
e n ) = 2 cos (j − 1)π : 1 ≤ j ≤ n − 2 ∪ {0, 0} (n ≥ 5).
spec(D
(7)
n−3
Any connected non-Smith graph G properly contains an affine Smith graph H ∈ A := {Cr (r ≥
e r (r ≥ 5), E
e6 , E
e7 , E
e8 }: if G has a cycle it properly contains Cr ; otherwise G is a tree, and
3), D
e 5 ), two vertices of degree 3 (D
e r , r ≥ 6), or a unique vertex of degree
inspecting ∆(G) ≥ 4 (D
e
e
e
3 (T (a, b, c) containing E6 , E7 , or E8 ) exhausts all non-Smith trees. Hence G contains a 1-edge
connected extension H + e (chord or pendant edge) of some H ∈ A:
• If H = Cr (r ≥ 3): a pendant edge gives λ1 > 303/151 by Lemma 2.1, and a chord splits Cr
into a smaller cycle with an incident edge of the other, again containing some Cℓ + e′ .
e r with r ≥ 15 (spine length m = r − 4 ≥ 11; this cutoff keeps the finite base list
• If H = D
compact while ensuring spider containment): a chord leaves at least two of the four leaves
e 5 + e′ ;
outside the resulting cycle, producing Cℓ + e′ ; a pendant edge at a hub produces D
a pendant edge at an interior spine vertex vj (2 ≤ j ≤ m − 1) forms a spider with arms
(1, j, m − j + 1) summing to m + 2 with max(j, m − j + 1) ≥ 6, containing T (1, 2, 6); a
pendant edge at a leaf forms a spider with arms (1, 2, m) containing T (1, 2, 6).
e6 , E
e7 , E
e8 and D
e 5, . . . , D
e 14 ) admit 543 labelled 1• The remaining 13 finite base graphs (E
edge extensions. Exact integer Faddeev-LeVerrier characteristic polynomials and rational
Sturm chains in verify zero float.py (summarized per base graph in Appendix A) confirm
λ1 > 305/152 for all 543 extensions, with T (1, 2, 6) the unique extension in (305/152, 303/151].
The sign evaluations p10 (2) = −1, p10 (305/152) < 0, and p10 (303/151) > 0 are independently
proved in Lean 4.
□
3. Proof of Theorem 1.1: Resolution of Nikiforov Problem 3.34
Throughout this section we fix an integer k ≥ 2, recall that for all θ ∈ R,
2 − θ2 ≤ 2 cos θ ≤ 2 − θ2 +
and set BP (k) :=

θ4
,
12

(8)

Pk

4
i=1 ⌈i/2⌉ .

Lemma 3.1 (Comparison of Smith graphs of order n). Let k ≥ 2.
e n ∥[k] > ∥Pn ∥[k] .
(a) For every n ≥ 2k + 2, ∥Dn ∥[k] > ∥Pn ∥[k] and ∥D
(b) For every n ≥ 3k 2 + 24, ∥Cn ∥[k] > ∥Pn ∥[k] .
e n are
Proof. (a) By (4), (6), and (7), when n ≥ 2k + 2 the top k singular values of Pn , Dn , and D
σi (Pn ) = 2 cos

jπ
,
n+1

σi (Dn ) = 2 cos

(2j − 1)π
,
2(n − 1)

e n ) = 2 cos (j − 1)π ,
σi (D
n−3

where j = ⌈i/2⌉ ∈ {1, . . . , ⌈k/2⌉}. Since 4j ≤ 2k + 2 < n + 1, every angle lies in [0, π/4) ⊂ [0, π/2]
and satisfies (2j − 1)(n + 1) < 2j(n − 1) and (j − 1)(n + 1) < j(n − 3) (formalized in Lean 4). Strict
e n ) > σi (Pn ) for all 1 ≤ i ≤ k.
monotonicity of cos on [0, π/2] yields σi (Dn ) > σi (Pn ) and σi (D


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

7

(b) Let n ≥ 3k 2 + 24. By (5), the k smallest singular-value angles θi (Cn ) ∈ [0, π/2] have the form
αi (C)π/n, where
α(Codd ) = (0, 1, 1, 2, 2, 3, 3, . . . )

and α(Ceven ) = (0, 0, 2, 2, 2, 2, 4, 4, 4, 4, . . . )

for odd and even n respectively (in both parities every entry is at most (k + 1)/2 < n/2). Set
P
AC (k) := ki=1 αi (C)2 . Direct summation gives:
• For odd n: AP (k) − ACodd (k) = ⌈k/2⌉2 ≥ k 2 /4 > k 2 /8.
• For even n: writing k = 4q + 2 + ρ with q ≥ 0 and ρ ∈ {0, 1, 2, 3},
(
2(q + 1)(2q + 1) if ρ ∈ {0, 1, 2},
AP (k) − ACeven (k) =
4q 2 + 10q + 7
if ρ = 3.
If ρ ∈ {0, 1, 2}, then k ≤ 4(q + 1), so 2(q + 1)(2q + 1) − k 2 /8 ≥ 2q(q + 1) ≥ 0. If ρ = 3, then
8(4q 2 + 10q + 7) − (4q + 5)2 = 16q 2 + 40q + 31 > 0.
Hence AP (k) − AC (k) ≥ k 2 /8 and AC (k) < AP (k) in both parities. Moreover, from (1), AP (k) <
k(k + 2)2 /12 for all k ≥ 2 (for k = 2r, k(k + 1)(k + 2)/12 < k(k + 2)2 /12; for k = 2r + 1,
k(k + 2)2 − 12AP (k) = 4r2 + 2r − 3 > 0), and BP (k) ≤ k(k + 1)4 /16. Applying (8) and (1 + 1/n)2 ≤
1 + 3/n gives


 3
π2
π2
∥Cn ∥[k] − ∥Pn ∥[k] ≥
AP (k) − AC (k) − AC (k) −
BP (k) .
(n + 1)2
n
12(n + 1)2
For n ≥ 3k 2 + 24 and every k ≥ 2:
3
k(k + 2)2
k2
(1) AC (k) <
<
, since 6k(k 2 + 8) − 5(k + 2)2 = 6k 3 − 5k 2 + 28k − 20 > 0.
n
12(k 2 + 8)
10
(2) Using π 2 < 10 and n + 1 ≥ 3k 2 + 25 > 2(k + 1)2 (as 3k 2 + 25 − 2(k + 1)2 = (k − 2)2 + 19 > 0),
10
k(k + 1)4
5k
k2
π2
B
(k)
<
·
=
<
P
12(n + 1)2
48(k + 1)4
16
384
40
because 200 < 384k.
π2
k2
k2
k2
Summing the two error bounds gives n3 AC (k) + 12(n+1)
2 BP (k) < 10 + 40 = 8 ≤ AP (k) − AC (k),
so ∥Cn ∥[k] > ∥Pn ∥[k] .
□
Proof of Theorem 1.1. We first show that every connected graph G of order n ≥ N0 (k) with λ1 (G) >
2 satisfies ∥G∥[k] > 2k.
Suppose to the contrary that G is connected of order n ≥ N0 (k) with λ1 (G) > 2 and ∥G∥[k] ≤ 2k.
By Proposition 2.2, λ1 (G) ≥ 2 + δ with δ ≥ 1/152.√Moreover, ∆ := ∆(G) ≥ 3 (else G ∈ {Pn , Cn },
contradicting λ1 (G) > 2), and K1,∆ ⊆ G implies ∆ ≤ λ1 (G) ≤ ∥G∥[k] ≤ 2k, so ∆ ≤ 4k 2 . Let
D := diam(G) ≥ 1. The Moore bound for connected graphs of maximum degree ∆ ≥ 3 gives
n≤1+∆

D−1
X

(∆ − 1)j = 1 + ∆

j=0

(∆ − 1)D − 1
.
∆−2

• Subcase A: λ1 (G) ≥ 3 (so δ ≥ 1). Since ∆ ≥ 3 gives ∆/(∆ − 2) ≤ ∆ and 1 − ∆/(∆ − 2) < 0,
D
D+1 ≤ (4k 2 )D+1 . Since n ≥ (4k 2 )LA (k)+1 , we obtain D ≥
we have n < ∆(∆
√ − 1) < ∆
LA (k) + 1 > π Mk .
1
• Subcase B: 2 + 152
≤ λ1 (G) < 3 (so δ ≥ 1/152). Here ∆ ≤ λ1 (G)2 < 9, so 3 ≤ ∆ ≤ 8. By
monotonicity of the Moore bound in ∆,
7D − 1
4
1
= · 7D − < 2 · 7D .
6
3
3
√
L
(k)
B
Since n ≥ 2 · 7
, we obtain D ≥ LB (k) + 1 > π 152 Mk .
n≤1+8


8

LLUIS ERIKSSON

Set p := ⌈k/2⌉ and q := ⌊k/2⌋ (p + q = k, 2p ≤ k + 1). Note that 9Mk ≥ (k + 1)2 for every
k ≥ 2: for k = 2r (r ≥ 1), 9M2r − (2r + 1)2 = (r − 1)(6r2 + 11r + 10)
√ ≥ 0, and
√ for k = 2r + 1
(r ≥ 1), 9M2r+1 − (2r + 2)2 = 6r3 + 14r2 + 13r − 4 > 0. Thus D > π Mk > 3 Mk ≥ k + 1 ≥ 2p.
Let Q ∼
= PD+1 be an induced shortest path between two vertices at distance D in G. By Cauchy’s
interlacing theorem [7],
jπ
jπ
λj (G) ≥ 2 cos
> 0 (1 ≤ j ≤ p),
−λn+1−j (G) ≥ 2 cos
> 0 (1 ≤ j ≤ q),
D+2
D+2
where the k indices {1, . . . , p} ∪ {n + 1 − q, . . . , n} are pairwise distinct since k ≤ 2p < D + 1 ≤ n.
By (8),
∥G∥[k] ≥ λ1 (G) +

p
X

λj (G) +

j=2
p
X

≥ (2 + δ) +

j=2

q
X

|λn+1−j (G)|

j=1
q

X
jπ
jπ
π 2 Mk
.
2 cos
+
2 cos
≥ 2k + δ −
D+2
D+2
(D + 2)2
j=1

In Subcase A, π 2 Mk /(D + 2)2 < 1 ≤ δ; in Subcase B, π 2 Mk /(D + 2)2 < 1/152 ≤ δ. In both subcases
∥G∥[k] > 2k, a contradiction.
Proof of (a) and (b). Since n ≥ N0 (k) ≥ 36 > 9, the exceptional Smith graphs are excluded.
Every connected G of order n ≥ N0 (k) with ∥G∥[k] ≤ 2k satisfies λ1 (G) ≤ 2 and thus lies
e n }. Lemma 3.1 then gives (a), and inspecting the top k singular values of
in {Pn , Cn , Dn , D
e
e n ∥[2] = 4 for all n, ∥Cn ∥[2] = 4 for even n, and ∥Cn ∥[2] = 2+2 cos(π/n) < 4
Pn , Dn , Dn , Cn (noting ∥D
for odd n) gives (b).
√
Proof of (c). Since ∥Sn ∥[k] = 2 n − 1, for n ≥ k 2 + 1 we have ∥Sn ∥[k] ≥ 2k > ∥Pn ∥[k] . For
k ≥ 4 and n = k 2 − 1, (2k − 2/k)2 = 4k 2 − 8 + 4/k 2 > 4(k 2 − 2) gives ∥Sn ∥[k] < 2k − 2/k,
while (8), π 2 < 10, and AP (k) < k(k + 2)2 /12 yield ∥Pn ∥[k] > 2k − 10AP (k)/k 4 > 2k − 2/k,
because 5AP (k) < 5k(k√+ 2)2 /12 < k 3 ⇐⇒ 7k 2 − 20k − 20 > 0 holds for all k ≥ 4. At k = 3
and n = 8, ∥S8 ∥[3] = 2 7 ≈ 5.29150 > 5.29086 ≈ ∥P8 ∥[3] ; at k = 3 and n = 7, AP (3) = 6 gives
∥P7 ∥[3] > 6 − 60/64 = 81/16, and (81/16)2 = 6561/256 > 24 = ∥S7 ∥2[3] .
Finally, at n = k 2 , (2k − 1/k)2 > 4(k 2 − 1) gives ∥Sk2 ∥[k] < 2k − 1/k, whereas ∥Pk2 ∥[k] ≥
2k − π 2 AP (k)/(k 2 + 1)2 . For k ≥ 21, using π 2 < 10 and AP (k) < k(k + 2)2 /12, the inequality
10AP (k)/(k 2 + 1)2 < 1/k follows from 5k 2 (k + 2)2 < 6(k 2 + 1)2 , which follows from 5(k + 2)2 <
6k 2 ⇐⇒ k 2 − 20k − 20 > 0 (formalized in Lean 4 as star at k sq analytic). For 14 ≤ k ≤ 20,
using π 2 < 987/100, the exact rational inequality 987 kAP (k) < 100(k 2 + 1)2 is certified in
verify zero float.py, giving ∥Sk2 ∥[k] < ∥Pk2 ∥[k] for all k ≥ 14. Direct 55-digit evaluation in
hp check.py confirms ∥Sk2 ∥[k] > ∥Pk2 ∥[k] for every 2 ≤ k ≤ 13.
□
4. Proof of Theorem 1.2: Asymptotics and Second-Order Parity Dichotomy
4.1. Rank-Matching Identity, Upper Bound, and Equality Classification. For any tree T
of order n, every elementary subgraph is a disjoint union of edges, so Sachs’ coefficient theorem [4]
gives
ν(T )
X
det(xI − A(T )) =
(−1)j mj (T ) xn−2j ,
(9)
j=0

where mj (T ) is the number of j-edge matchings of T . Because mν(T ) (T ) ≥ 1 and mj (T ) = 0 for
j > ν(T ), the multiplicity of 0 as an eigenvalue of A(T ) is n − 2ν(T ), hence
rank(A(T )) = 2ν(T ).

(10)


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

9

Lemma 4.1 (Classification of trees with ν(T ) = 2). A tree T of order n ≥ 4 satisfies ν(T ) = 2 if
and only if T ∼
= D(a, b) with a + b = n − 2 (a, b ≥ 1) or T ∼
= S(2; a, b) with a + b = n − 3 (a, b ≥ 1).
Proof. Every D(a, b) and S(2; a, b) clearly has ν = 2. Conversely, let T be a tree with ν(T ) = 2,
and let P = v0 v1 . . . vd be a longest path in T . Its endpoints v0 and vd must be leaves (any neighbor
outside P would lengthen P , and any neighbor on P other than v1 or vd−1 would create a cycle). If
d ≤ 2, then T is a star and ν(T ) ≤ 1; if d ≥ 5, then {v0 v1 , v2 v3 , v4 v5 } is a 3-matching, impossible.
Hence d ∈ {3, 4}. Moreover, any vertex w ∈
/ V (P ) attached to v1 or vd−1 must be a leaf (otherwise
a 2-edge path from v1 or vd−1 would replace v0 or vd and lengthen P ).
• If d = 3, every vertex outside P attaches to v1 or v2 as a leaf, so T ∼
= D(a, b) (a, b ≥ 1).
• If d = 4, vertex v2 cannot have any neighbor w ∈
/ {v1 , v3 }, since {v0 v1 , v3 v4 , v2 w} would
form a 3-matching. Thus deg(v2 ) = 2, every vertex outside P is a leaf at v1 or v3 , and
T ∼
□
= S(2; a, b) (a, b ≥ 1).
Proof of Theorem 1.2(a) and (b). (a) Let G be a bipartite graph of order n with m ≥ 1 edges.
By spectral symmetry, λn+1−j (G) = −λj (G) and (if n = 2t + 1 is odd) λt+1 (G) = 0. Define
P⌊n/2⌋
xj := λj (G) ≥ 0 for 1 ≤ j ≤ ⌊n/2⌋ and xj := 0 for j > ⌊n/2⌋, so j=1 x2j = 21 tr(A(G)2 ) = m.
• If k = 2r (r ≥ 1), Cauchy-Schwarz gives (recovering the general Frobenius bound ∥G∥[k] ≤
√
k∥A∥F )

2
r
r
X
X
2


∥G∥[2r] = 2
xj
≤ 4r
x2j ≤ 4rm = 2k m.
(11)
j=1

j=1

• If k = 2r + 1 (r ≥ 1), Cauchy-Schwarz with weights (2, . . . , 2, 1) gives the strictly sharper
bipartite bound

2


r
r
X
X
∥G∥2[2r+1] = 2
xj + xr+1  ≤ (4r + 1) 
x2j + x2r+1  ≤ (2k − 1)m.
(12)
j=1

j=1

(Both exact Lagrange sum-of-squares identities are formalized in Lean 4.) For a tree T , m = n − 1.
P⌈k/2⌉
(b) For a tree T of order n ≥ 2, equality in (11) or (12) holds if and only if: (i) j=1 x2j = n − 1,
i.e., ν(T ) ≤ ⌈k/2⌉ by (10), and (ii) (x1 , . . . , x⌈k/2⌉ ) is a positive scalar multiple of (1, . . . , 1) (even k)
or (2, . . . , 2, 1) (odd k).
• k = 2: Condition (i) is ν(T ) = 1, i.e., T ∼
= Sn .
• k ≥ 4: Condition (ii) forces x1 = x2 > 0. If n ≤ 3, then x2 is the padded zero (x2 = 0),
giving x1 = 0, impossible since n ≥ 2 implies λ1 (T ) ≥ 1. If n ≥ 4, then x1 = λ1 (T ) and
x2 = λ2 (T ), contradicting Perron-Frobenius simplicity λ1 (T ) > λ2 (T ).
• k = 3: Conditions (i) and (ii) force ν(T ) = 2 and λ1 (T ) = 2λ2 (T ) > 0. By Lemma 4.1,
T is D(a, b) or S(2; a, b) (a, b ≥ 1). Writing u = λ21 , v = λ22 , u = 4v is equivalent to
4(u + v)2 = 25uv:
– For D(a, b): u + v = a + b + 1 and uv = ab, so 4(a + b + 1)2 = 25ab. Thus a + b + 1 = 5t
(t ≥ 1), ab = 4t2 , and (a − b)2 = 9t2 − 10t + 1. Setting s := |a − b| ≥ 0 gives
(9t − 5 − 3s)(9t − 5 + 3s) = 16, forcing t ∈ {1, 2}; t = 2 yields s2 = 17 (impossible), while
4
2
2
2
∼
t = 1 yields s = 0, i.e., a =
√ b = 2, n = 6, T = D(2, 2) (where x −5x +4 = (x −4)(x −1)
gives ∥D(2, 2)∥[3] = 5 = 25).
– For S(2; a, b): u+v = a+b+2 and uv = ab+a+b, so a+b+2 = 5t (t ≥ 1), ab = 4t2 −5t+2,
and (a − b)2 = 9t2 − 4. Setting s := |a − b| ≥ 0 gives (3t − s)(3t + s) = 4, which has no
integer solutions with t ≥ 1, s ≥ 0.
(Both Diophantine proofs are formalized in Lean 4.)
□


10

LLUIS ERIKSSON

4.2. Spectral Variance Floor and Second-Order Parity Dichotomy. We first prove the
universal spectral variance floor that establishes the matching lower bound in Theorem 1.2(c).
Lemma 4.2 (Vertex-cover spectral variance floor). Let T be a tree of order n with matching number
ν(T ) = m ≥ 2, and let µ1 ≥ · · · ≥ µm > 0 be its positive squared adjacency eigenvalues with mean
µ̄ := (n − 1)/m. If n ≥ 2m + 1, then
m
X
(µj − µ̄)2 ≥ 2(m − 1).
j=1

P
2
Proof. We first compute tr(A(T )4 ) = 2 m
j=1 µj by counting closed walks v0 v1 v2 v3 v0 of length 4 in
T
T has no 3-cycles orP4-cycles, every such walk satisfies v0 = v2 or v1 = v3 . There are
P. Because
2 walks with v = v ,
2
d
2|E(T )| = 2(n − 1) walks with
0
2
v
v∈V (T )
v∈V (T ) dv walks with v1 = v3 , and
P
4
both v0 = v2 and v1 = v3 . By inclusion-exclusion, tr(A(T ) ) = 2 v∈V (T ) d2v − 2(n − 1), so
m
m
X
X
X
(n − 1)2
(n − 1)2
2
(µj − µ̄) =
µ2j −
=
d2v − (n − 1) −
.
m
m
j=1

j=1

v∈V (T )

Since T is bipartite, König’s theorem yields a vertex cover U ⊆ V (T ) of size |U | = ν(T ) = m,
so I := V (T ) \ UPis an independent set of size
Pn − m. Let eU := |E(T [U ])| ≥ 0. Counting edge
incidences gives u∈U du = (n − 1) + eU and w∈I dw = (n − 1) − eU , whence
X
X
(dw − 1) =
dw − |I| = (n − 1 − eU ) − (n − m) = m − 1 − eU .
w∈I

w∈I

Since T is connected, every w ∈ I has integer degree dw ≥ 1, so dw (dw − 1) ≥ 2(dw − 1) holds for
every w ∈ I. Therefore,
X
X
X
d2w =
dw +
dw (dw − 1) ≥ (n − 1 − eU ) + 2(m − 1 − eU ) = (n − 1) + 2(m − 1) − 3eU .
w∈I

w∈I

w∈I

By Cauchy-Schwarz on U ,
X
u∈U

d2u ≥

1
m

!2
X
u∈U

du

=

(n − 1)2 2eU (n − 1) e2U
+
+
.
m
m
m

Adding the two inequalities and subtracting (n − 1) + (n − 1)2 /m gives


m
X
e2
2(n − 1)
(µj − µ̄)2 ≥ 2(m − 1) + eU
− 3 + U ≥ 2(m − 1),
m
m
j=1

because n ≥ 2m + 1 implies 2(n − 1)/m ≥ 4 > 3.
Next, we recall the exact identity valid for all µ > 0 and c > 0:
√
c−µ
(µ − c)2
√
√ .
c− µ= √ + √ √
2 c
2 c ( µ + c)2

□

(13)

We now define the three explicit bipartite tree families whose nonzero squared adjacency eigenvalues
are the eigenvalues of an m×m positive definite Gram matrix M = BB ⊤ (where B is the biadjacency
matrix with rows indexed by m centers c1 , . . . , cm ):
(1) Balanced subdivided-path tree Qn,2r (r ≥ 2, n ≥ 6r + 1): connect r centers c1 , . . . , cr linearly
via r − 1 degree-2 subdivision vertices w1 , . . . , wr−1 (c1 w1 c2 . . . wr−1 cr ). Write n − 1 = rd + q
with 0 ≤ q < r (so d ≥ 6), choose target degrees d1 , . . . , dr ∈ {d, d + 1} summing to n − 1
(q equal to d + 1, r − q equal to d), and attach a1 = d1 − 1, ar = dr − 1, and aj = dj − 2
P
(2 ≤ j ≤ r−1) leaves to cj . The total order is (2r−1)+ rj=1 dj −2(r−1) = n, and M = BB ⊤


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

11

is the r × r tridiagonal matrix with diagonal entries d1 , . . . , dr and sub-/super-diagonal
entries 1.
∗
(2) Double-level star Tn,2r+1
= S(r + 1; a, . . . , a, b) (r ≥ 1, n ≥ (4r + 1) max(2, r) + 1): with t =
(n−1)/(4r+1), a = ⌊4t⌋−1, b = n−2−r−ra, its Gram matrix is M = diag(a, . . . , a, b)+Jr+1 .
(3) Subdivided star-of-stars Wn,2r+1 (r ≥ 1, n = (4r + 1)t + 1 with integer t ≥ r + 1): join
a central vertex cr+1 (bearing b = t − r ≥ 1 leaves) via r degree-2 subdivision vertices
w1 , . . . , wr to r satellite centers c1 , . . . , cr (each bearing a = 4t − 1 ≥ 3 leaves). The total
order is (2r + 1) + (t − r) + r(4t − 1) = (4r + 1)t + 1 = n, and M = BB ⊤ has Mjj = a + 1 = 4t
(1 ≤ j ≤ r), Mr+1,r+1 = b + r = t, Mj,r+1 = Mr+1,j = 1 (1 ≤ j ≤ r), and all other
off-diagonal entries 0.
Proof of Theorem 1.2(c) and (d). Proof of (c): Even k = 2r ≥ 4. For Qn,2r (n ≥ 6r + 1), let
µ̄ = (n − 1)/r ≥ 6. The Frobenius variance of the tridiagonal matrix M is exact:
r
X
 q(r − q)
r
9r − 8
(µj − µ̄)2 = tr (M − µ̄Ir )2 =
+ 2(r − 1) ≤ 2(r − 1) + =
.
r
4
4
j=1

Summing (13) with c = µ̄ over j = 1, . . . , r cancels the linear terms and gives
r
p
1 X (µj − µ̄)2
√
2k(n − 1) − ∥Qn,2r ∥[2r] = √
.
√
µ̄
( µj + µ̄)2

(14)

j=1

By Gershgorin’s circle theorem, every eigenvalue
of M satisfies µj ≥ d−2 = µ̄−q/r−2 > µ̄−3 ≥ µ̄/2
√
√ 2
√
2
(as µ̄ ≥ 6). Hence ( µj + µ̄) > (1/ 2 + 1) µ̄ > 2µ̄, yielding
r3/2 (9r − 8)
1
9r − 8
=
·
.
4
2µ̄3/2
8(n − 1)3/2
P
Moreover, when r | (n − 1) (q = 0), we have rj=1 (µj − µ̄)2 = 2(r − 1) and |µj − µ̄| ≤ 2 (by
p
√
√
Gershgorin), so ( µj + µ̄)2 = (4 + Or (n−1 ))µ̄, giving 2k(n − 1) − ∥Qn,2r ∥[2r] = 12 r3/2 (r − 1)(n −
1)−3/2 (1 + Or (n−1 )).
Conversely, let T be any tree of order n ≥ Ntree (2r) (note that the proof of Theorem 1.3(a) uses
only the upper bound on the deficit of Qn,2r just p
established, so there is nopcircularity). If ν(T ) ̸= r,
then as shown in the proof of Theorem 1.3(a), 2k(n − 1) − ∥T ∥[2r] > 2k(n − 1) − ∥Qn,2r ∥[2r]
already
exceeds the claimed lower bound. If ν(T ) = r, since n ≥ 6r + 1 > √
2r + 1, Lemma 4.2 gives
Pr
2 ≥ 2(r − 1). Using µ ≤ n − 1 = r µ̄ in (14) gives (√µ + µ̄)2 ≤ (√r + 1)2 µ̄ and
(µ
−
µ̄)
j
j
j=1 j
hence
p
2(r − 1)
2r3/2 (r − 1)
2k(n − 1) − ∥T ∥[2r] ≥ √
=
.
√
( r + 1)2 µ̄3/2
( r + 1)2 (n − 1)3/2
Finally,
for any sequence of maximizers Tn∗ of order n ≥ Ntree (2r), we have ν(Tn∗ ) = r and
p
√
√
√
2k(n − 1) − ∥Tn∗ ∥[2r] = Or (n−3/2 ). From (14) and ( µj + µ̄)2 ≤ ( r + 1)2 µ̄, we obtain
Pr
√ 2
√
2
−1
j=1 (µj − µ̄) = Or (1), so µj /µ̄ = 1 + Or (n ) for every 1 ≤ j ≤ r. Substituting ( µj + µ̄) =
(4 + Or (n−1 ))µ̄ and Lemma 4.2 back into (14) gives
p

 r3/2 (r − 1)
1 − Or (n−1 ) ,
(n − 1)3/2
2k(n − 1) − ∥Tn∗ ∥[2r] ≥
2
proving the lim inf bound and exact equality along r | (n − 1).
p
2k(n − 1) − ∥Qn,2r ∥[2r] ≤

∗
Proof of (d): Odd k = 2r + 1 ≥ 3. First, for Tn,2r+1
= S(r + 1; a, . . . , a, b) with t = (n − 1)/(4r + 1) ≥
max(2, r), δ = 4t − ⌊4t⌋ ∈ [0, 1), a = 4t − 1 − δ ≥ 7, and b = t − 1 + rδ ≥ 1, the matrix


12

LLUIS ERIKSSON

M = diag(a, . . . , a, b)+Jr+1 has eigenvalue a with multiplicity r −1 (on {v : vr+1 = 0,
and restricts on span(r−1/2 (1, . . . , 1, 0)⊤ , (0, . . . , 0, 1)⊤ ) to

√ 
a√
+r
r
M2 =
.
r b+1

Pr

j=1 vj = 0}),

Its eigenvalues µ1 > µr+1 satisfy det(M2 − aI2 ) = r(b − a) < 0 (since b − a = −3t + (r + 1)δ <
−2t + 1 < 0), so µ1 > µ2 = · · · = µr = a > µr+1 > 0. Setting η := µ1 − (a + r) = (b + 1) − µr+1 > 0
and ∆0 := (a + r) − (b + 1) = 3t + r − 1 − (r + 1)δ > 3t − 2 ≥ 2t, the characteristic equation gives
η(∆0 + η) = r, so 0 < η < r/(2t) ≤ 1/2. Applying (13) with target c = 4t to√µ1 , . . . , µr (weight 2)
and c = t to µr+1 (weight 1), the linear terms sum to ((4r + 1)t − tr(M ))/(2 t) = 0, leaving
p
∗
(2k − 1)(n − 1) − ∥Tn,2r+1
∥[2r+1]
"
#
(µ1 − 4t)2
1
(a − 4t)2
(µr+1 − t)2
√
√
√
= √
+ (r − 1) √
+ √
.
√
2 t ( µ1 + 2 t)2
( a + 2 t)2 ( µr+1 + t)2
Using t ≥ 2, δ ∈ [0, 1), and η ∈ (0, 1/2): (1) µ1 − 4t = r −√
1 − δ + η ∈ (−1,
√ r − 1/2), so
√
(µ1 − 4t)2 < r2 , and µ1 > a > 4t − 2 ≥ 3t =⇒ ( µ1 + 2 t)2 > (7 + 4 3)t > 13t; (2)
√
√
(a − 4t)2 = (1 + δ)2 < 4 and ( a + 2 t)2 > 13t; (3) µr+1
− t = rδ − η ∈ (−1/2, r), so (µr+1 − t)2 < r2 ,
√ 2 7+4√3
√
3
and µr+1 > t − 1/2 ≥ 4 t =⇒ ( µr+1 + t) > 4 t > 13
4 t. Combining these yields
 2

p
1
r + 4(r − 1) 4r2
5r2 + 4r − 4
∗
(2k − 1)(n − 1) − ∥Tn,2r+1 ∥[2r+1] < √
=
+
13t
13t
26 t3/2
2 t
<

r2 + r
(4r + 1)3/2 (r2 + r)
=
,
4 t3/2
4(n − 1)3/2

since 2(5r2 + 4r − 4) < 13(r2 + r) ⇐⇒ 0 < 3r2 + 5r + 8 (formalized in Lean 4).
Second, for Wn,2r+1 with n = (4r + 1)t + 1 and integer t ≥ P
r + 1, its Gram matrix M has
eigenvalue 4t with exact multiplicity r − 1 (on {v : vr+1 = 0, rj=1 vj = 0}) and restricts on
√ 
the complementary 2-dimensional subspace to √4tr tr , whose eigenvalues are µ1 = 4t + η and
µr+1 = t − η with η > 0 solving η(3t + η) = r. Thus 0 < η < r/(3t) ≤ r/(3(r + 1)) < 1/3, and since
t ≥ 2, µr+1 > t − 1/3 > 34 t. Applying (13) with targets 4t (weight 2) and t (weight 1) cancels the
linear terms identically and the r − 1 exact eigenvalues µ2 = · · · = µr = 4t contribute zero, giving


p
η2
1
1
√
√
√
(2k − 1)(n − 1) − ∥Wn,2r+1 ∥[2r+1] =
+ √
.
√
2 t ( 4t + η + 2 t)2 ( t − η + t)2
√
√
√
√
Since ( 4t + η + 2 t)2 > 16t, ( t − η + t)2 > 13
4 t, and η < r/(3t), we obtain


p
r2
1
4
77r2
r2 (4r + 1)7/2
(2k − 1)(n − 1) − ∥Wn,2r+1 ∥[2r+1] <
+
=
<
18 t5/2 16t 13t
3744 t7/2
48(n − 1)7/2
r
(as 77 · 48 = 3696 < 3744, formalized in Lean 4). As t → ∞, η = 3t
(1 + Or (t−1 )) gives the exact
2

2

2

7/2

(4r+1)
1
1
leading term 18tr5/2 ( 16t
+ 4t
) = 2885rt7/2 = 5r
.
288(n−1)7/2

□

5. Proof of Theorem 1.3: Rank-Collapse Rigidity and Exact Results for k = 3, 4
Proof of Theorem 1.3(a). Let m = ⌈k/2⌉ and let T be any tree of order n with ν(T ) ≥ m + 1. Let
M be a matching of size m + 1 in T , and let F := T [V (M )] be the induced forest on 2(m + 1) vertices.
A forest has at most one perfect matching (each leaf must match its unique neighbor; removing
that edge and inducting determines M uniquely), so (9) yields | det(A(F ))| = mm+1 (F ) = 1.


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

Letting ±β1 , . . . , ±βm+1 (β1 ≥ · · · ≥ βm+1 > 0) be the eigenvalues of F , we have
Pm+1 2
2
2
2
j=1 βj = |E(F )| ≤ 2m + 1. Since βm+1 > 0, AM-GM on β1 , . . . , βm yields

m

m
m
m
Y
X
1
1
2m
+
1
2
2
=
βj ≤ 
βj  <
.
2
m
m
βm+1
j=1

13

Qm+1
j=1

βj2 = 1 and

j=1

2
By Cauchy interlacing for the induced subgraph F ⊆ T , λm+1 (T )2 ≥ βm+1
> γm . Hence
Pm
2
j=1 λj (T ) < n − 1 − γm , and (11) and (12) give
p
∥T ∥[k] < ck (n − 1 − γm )
√
p
p
ck γm
ck γm
p
= ck (n − 1) − p
< ck (n − 1) − √
.
(15)
2 n−1
ck (n − 1) + ck (n − 1 − γm )

If ν(T ) ≤ m − 1 (possible only for k ≥ 3), then λm (T ) = 0 by (10), so
∥T ∥[k] = 2

m−1
X
j=1

√
p
p
p
λj (T ) ≤ 4(m − 1)(n − 1) ≤ (ck − 1)(n − 1) < ck (n − 1) −

n−1
√ .
2 ck

m
Observe that for every m ≥ 1, 2m+1
< 21 , so γm < 2−m ≤ 12 , whence ck γm < ck /2. For k = 2r (r ≥ 2),
ck /2 = 2r < 6r = nbase (2r) − 1; for k = 2r + 1 (r ≥ 1), ck /2 = (4r + 1)/2 < (4r + 1) max(2, r) =
n√base (2r +
1) − 1. Thus for every n ≥ Ntree (k) (with k ≥ 3) we have both n − 1 > ck γm (so
√
√
ck γm
n−1
3/2 < √c γ /(2 n − 1). Comparing with
√
√
√2Ck
k m
2 ck > 2 n−1 ) and n − 1 > ck γm , whence Ck /(n − 1)
∗
the witnesses Qn,2r and Tn,2r+1
in Theorem 1.2(c)-(d) shows that every maximizer T ∗ satisfies
∗
ν(T ) = m = ⌈k/2⌉ (for k = 2, Sn is unique by Theorem 1.2(b)). Thus rank(A(T ∗ )) = 2m by (10),
and since P2m+2 has a matching of size m + 1, diam(T ∗ ) ≤ 2m = 2⌈k/2⌉.
□

To give a completely computer-free proof of Theorem 1.3(b), we sharpen γ2 = 4/25 = 0.16 to
19/100 = 0.19 by inspecting the four 6-vertex forests that admit a perfect matching.
Lemma 5.1 (Sharp λ23 lower bound for trees with ν(T ) ≥ 3). Every tree T with ν(T ) ≥ 3 satisfies
λ3 (T )2 > 19/100.
Proof. Let M = {e1 , e2 , e3 } be a 3-matching in T and let F := T [V (M )] be the induced 6vertex forest. Contracting each matching edge ei to a vertex produces a 3-vertex forest H with
|E(H)| ∈ {0, 1, 2}:
• |E(H)| = 0: F ∼
= 3K2 , with β3 (F )2 = 1 > 19/100.
√
• √
|E(H)| = 1: F ∼
= P4 ∪ K2 , with β3 (F )2 = (3 − 5)/2 > 19/100 (since 3 − 38/100 = 2.62 >
5).
• |E(H)| = 2: H ∼
= P3 , so F is a 6-vertex tree whose middle matching edge e2 = uv connects
to e1 and e3 . If e1 and e3 attach to the same endpoint of e2 , then F ∼
= E6 = T (1, 2, 2)
with√characteristic polynomial x6 − 5x4 + 5x2 − 1 = (x2 − 1)(x4 − 4x2 + 1) and β3 (E6 )2 =
2 − 3 > 19/100 (since (1.81)2 = 3.2761 > 3). If e1 and e3 attach to opposite endpoints of
e2 , then F ∼
= P6 with squared-eigenvalue cubic q(y) := y 3 − 5y 2 + 6y − 1. Evaluating q at
rational points gives
33641
1
181
1
q(19/100) = −
< 0, q(1/5) =
> 0, q(39/25) = −
< 0, q(13/4) =
> 0,
6
10
125
15625
64
(16)
so the three roots of q lie strictly in (19/100, 1/5), (1/5, 39/25), and (39/25, 13/4). In
particular, β3 (P6 )2 > 19/100.
By Cauchy interlacing, λ3 (T )2 ≥ β3 (F )2 > 19/100.
□


14

LLUIS ERIKSSON

√
Proof of Theorem 1.3(b). At n = 4, the only trees are S4 (∥S4 ∥[4] = 2 3) and P4 = D(1, 1)
√
(∥P4 ∥[4] = 2 5). Now let n ≥ 5, and set a0 := ⌈(n − 3)/2⌉, b0 := ⌊(n − 3)/2⌋, and Tn∗ := S(2; a0 , b0 ).
p
√
Among trees with ν(T ) ≤ 2: if ν(T ) = 1, then ∥Sn ∥[4] = 2 n − 1 < 2 n − 1 + 2λ1 (Tn∗ )λ2 (Tn∗ ) =
q
p
∥Tn∗ ∥[4] . If ν(T ) = 2, then λ21 + λ22 = n − 1 is fixed, so maximizing ∥T ∥[4] = 2 n − 1 + 2 m2 (T ) is
strictly equivalent to maximizing m2 (T ). By Lemma 4.1, m2 (D(a, n − 2 − a)) ≤ ⌊(n − 2)2 /4⌋, while
m2 (S(2; a, n − 3 − a)) ≤ ⌊(n − 3)2 /4⌋ + (n − 3) with unique maximum at Tn∗ . Checking both parities
of n − 3 ≥ 2 yields ⌊(n − 2)2 /4⌋ < ⌊(n − 3)2 /4⌋ + (n − 3) for every n ≥ 5 (formalized in Lean 4 as
s2 beats double star k4). Thus Tn∗ uniquely maximizes ∥T ∥[4] over all trees with ν(T ) ≤ 2.
It remains to eliminate trees with ν(T ) ≥ 3 for every n ≥ 5:
• n = 5: No 5-vertex tree can contain a 3-matching, so ν(T ) ≤ 2 automatically.
• n = 6: A 6-vertex tree with ν(T ) = 3 has a perfect matching, so by the classification
in Lemma 5.1 √
the only two such trees are E6 and P6 . Meanwhile T6∗ = S(2; 2, 1) has
∗
2
∥T6 ∥[4] = 20+8 5 > (123/20)2 (since (1232 −20·400)2 = 71292 = 50,822,641 < 51,200,000 =
320 · 4002 ). For E6 , λ1 (E6 ) < 2 and λ2 (E6 ) = 1 give ∥E6 ∥[4] < 6 < 123/20 < ∥T6∗ ∥[4] .
p
p
For P6 , (16) gives λ1 (P6 ) < 13/4 < 1803/1000 and λ2 (P6 ) < 39/25 < 5/4, whence
∥P6 ∥[4] < 2(1803/1000 + 5/4) = 3053/500 = 6.106 < 123/20 < ∥T6∗ ∥[4] .
• n ≥ 7: By Lemma 5.1, every tree T with ν(T ) ≥ 3 satisfies ∥T ∥2[4] < 8(n − 1 − 19/100) =
p
8(n − 1) − 38/25. Meanwhile ∥Tn∗ ∥2[4] = 4(n − 1 + 2 m2 (Tn∗ )), where
(
(n − 1)2 − 4 if n is odd,
4m2 (Tn∗ ) = 4a0 b0 + 4(n − 3) =
(n − 1)2 − 5 if n is even.
Thus ∥Tn∗ ∥2[4] > 8(n − 1) − 38/25 is equivalent to 4m2 (Tn∗ ) > (n − 1 − 19/50)2 . At n = 7
(odd), 4m2 (T7∗ ) = 32 > (281/50)2 (80000 > 78961). For every n ≥ 8, 4m2 (Tn∗ ) ≥ (n − 1)2 − 5,
12861
and the difference (n − 1)2 − 5 − (n − 1 − 19/50)2 = 19
25 (n − 1) − 2500 is strictly increasing in
n and equals 439/2500 > 0 at n = 8 (equivalently 44 > (331/50)2 ⇐⇒ 110000 > 109561).
The Lean 4 theorem k4 computer free certificates independently proves every rational inequality above.
□
Proof of Theorem 1.3(c). Let n ≥ 6 and s := n − 1 ≥ 5. Any tree with ν(T ) = 1 satisfies
∥Sn ∥2[3] = 4s < 5s − 4/5, and any tree with ν(T ) ≥ 3 satisfies ∥T ∥2[3] < 5s − 4/5 by part (a) with
γ2 = 4/25. By Lemma 4.1, it suffices to exhibit for every n ≥ 6 a double star D(a, n − 2 − a)
(1 ≤ a ≤ n − 3) with ∥D(a, n − 2 − a)∥2[3] > 5s − 4/5.
For T = D(a, b) with a + b = n − 2 and p := ab, the squared eigenvalues u = λ21 > v = λ22 > 0
satisfy u + v = s, uv = p, and the exact identities (formalized in Lean 4)
5s − (2λ1 + λ2 )2 = (λ1 − 2λ2 )2 =

(u − 4v)2
,
(λ1 + 2λ2 )2

(u − 4v)(4u − v) = 4s2 − 25p.

4 2
Analytic regime n ≥ 12 (s ≥ 11). The quadratic x(n − 2 − x) = 25
s has scaled discriminant
2
2
2
25(n − 2) − 16(np− 1) = 9n − 68n
 + 84 = (n − 6)(9n − 14) > 0, giving the smaller root
a∗ := 12 n − 2 − 51 (n − 6)(9n − 14) . Since (n − 6)(9n − 14) < 9s2 , we have 0 < n − 2 − 2a∗ < 53 s
∗
∗
and 2a∗ > (n − 2) − 53 (n − 1) = 2n−7
≥ 17
5
5 , so a > 1.7. Choosing an integer a closest to a gives
3
1
7
∗
∗
|a − a | ≤ 1/2, a ≥ 2, and b = n − 2 − a ≥ 2. Since s ≥ 11 > 5, |n − 2 − a − a | ≤ 5 s + 2 ≤ 10
s,
and hence
35
|4s2 − 25p| = 25 |a − a∗ | · |n − 2 − a − a∗ | ≤ s.
4
4 2
7
4 2
7
7
1 2
3 2
Consequently, 25
s − 20
s ≤ p ≤ 25
s + 20
s. Because s ≥ 11 > 35/4, we have 20
s < 25
s < 50
s , so
1 2
1 2
10 s < p < 5 s . This yields two sharp lower bounds:


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

15

√
√
(1) (λ1 + 2λ2 )2 = s + 3v + 4 p > (1 + 4/ 10)s > 94 s (as 256 > 250);
√
p
√
√
(2) u − v = s2 − 4p > s/ 5, so 4u − v = 32 s + 25 (u − v) > ( 32 + 25 )s > 52 s (as 5 > 2).
Therefore, for every n ≥ 12,
5s − ∥D(a, b)∥2[3] =

(4s2 − 25p)2
(35/4)2 s2
49
49
4
<
=
≤
<
2
2
2
2
(4u − v) (λ1 + 2λ2 )
(5/2) s · (9/4)s
9s
99
5

(since 49 · 5 = 245 < 396 = 4 · 99).
Small orders 6 ≤ n ≤ 11. At n = 6, D(2, 2) achieves ∥D(2, 2)∥2[3] = 25 > 25 − 4/5. For 7 ≤ n ≤ 11,
p
√
expanding (2λ1 + λ2 )2 = 52 s + 32 s2 − 4p + 4 p shows that ∥D(a, b)∥2[3] > 5s − 4/5 is algebraically
equivalent (with R := 52 s − 45 > 0 and Q := R2 − 94 s2 − 7p) to Q < 0 or 144 p(s2 − 4p) > Q2 . Scaling
by 100 (Q100 := 100Q = (25s − 8)2 − 225s2 − 700p), Table 1 records five explicit witnesses certifying
1,440,000 p(s2 − 4p) > Q2100 (all verified in Lean 4 as k3 computer free certificates).
□
Table 1. Explicit double-star witnesses for Theorem 1.3(c) on 7 ≤ n ≤ 11.
n

D(a, b)

Q100

Q2100

1,440,000 p(s2 − 4p)

7
8
9
10
11

D(1, 4)
6
4
9,264
D(1, 5)
7
5 13,364
D(1, 6)
8
6 18,264
D(2, 6)
9 12 20,464
D(2, 7) 10 14 26,264

85,821,696
178,596,496
333,573,696
418,775,296
689,797,696

115,200,000
208,800,000
345,600,000
570,240,000
887,040,000

s

p

Remark 5.2 (Competition within rank-4 trees at k = 3). Unlike k = 4, where S(2; a0 , b0 ) strictly beats
every double
p star for all n ≥ 5, for k = 3 both rank-4 families D(a, n − 2 − a) and S(2; a, n − 3 − a)
achieve 5(n − 1) − O(n−3/2 ) (and Wn,3 = S(2; 4t − 1, t − 1) achieves O(n−7/2 ) along n ≡ 1
(mod 5)). Over the computed range 6 ≤ n ≤ 17, the global maximizer switches between both
families: D(a, n − 2 − a) wins for n ∈ {6, 7, 8, 9, 12, 13, 14} (uniquely D(2, 2) at n = 6), while
S(2; a, n − 3 − a) wins for n ∈ {10, 11, 15, 16, 17} (for example, at n = 10, S(2; 1, 6) attains m2 = 13
4
versus the ideal 25
· 92 = 12.96, beating every D(a, 8 − a), which attains only m2 ∈ {7, 12, 15, 16}).
6. Verification Scope and Companion Repository
All proofs of Theorems 1.2 and 1.3 are computer-free; Theorem 1.1 depends only on the classical
Brouwer-Neumaier spectral gap (Proposition 2.2), for which we also supply a self-contained exact-Q
re-verification. To ensure full transparency between formal proofs and Python computations, Table 2
delineates the exact scope of each verification layer in the public MIT-licensed companion repository:
https://github.com/lluiseriksson/nikiforov-kyfan-connected-trees.
In particular, the Lean 4.36.0 development (Init-only, zero external dependencies, axioms strictly
within {propext, Quot.sound}) formally verifies 17 algebraic, Diophantine, and rational-bracket
theorems, while characteristic polynomials, Sturm chains for the 543 finite Smith extensions,
and exhaustive small-order cross-checks are implemented in exact integer/rational Python via
verify/verify zero float.py (under an AST zero-float policy) rather than in Lean 4.
Appendix A. Human-Readable Summary of the 543 Finite Smith 1-Edge Extensions
Table 3 summarizes the exact-Q verification in Proposition 2.2 across all 13 finite base affine Smith
e6 , E
e7 , E
e8 and D
e 5, . . . , D
e 14 ). For each base graph H of order v, the total number of labelled
graphs (E


1-edge extensions (pendant leaves plus chords) is v + v2 − (v − 1) = v2 + 1; summing over all 13 base

P
v
graphs gives 22 + 29 + 37 + 14
v=5 ( 2 + 1) = 88 + 455 = 543. Every extension is certified over Q by


16

LLUIS ERIKSSON

Table 2. Exact verification scope of each layer in the companion repository.
Layer

Artifact

Scope

Formal proof (Lean 4.36.0)

lean/NikiforovKyFan.lean
lean/AuditAxioms.lean
verify/verify zero float.py
AST (0, 0, 0)
verify/hp check.py
(mpmath + networkx)
tests/test nikiforov kyfan.py
(pytest -W error)

17 constructive theorems (Cauchy-Schwarz,
Diophantine k = 3, p10 , P6 & k = 3, 4 brackets)
543 Smith extensions (Appendix A), k ≤ 100
bounds, n = k2 (14 ≤ k ≤ 20), cross-checks
mpmath τ0 , ϕ3/2 , n = k2 (k ≤ 13),
exhaustive trees 5 ≤ n ≤ 12
AST gate, constant sync with main.tex,
adversarial negative controls

Exact Q (zero float)
High precision (55 digits)
Test suite & controls

Faddeev-LeVerrier characteristic polynomials and Sturm chains in verify/verify zero float.py
e8 + leaf attaining the unique global
to satisfy λ1 (H + e) > 305/152 ≈ 2.006579, with T (1, 2, 6) = E
minimum τ0 ≈ 2.006594 (the only extension below 303/151 ≈ 2.006623).
Table 3. Minimum spectral radius among all 1-edge extensions of each of the 13
finite base affine Smith graphs.
Base graph H

Order v

Extensions

mine λ1 (H + e)

e6 = T (2, 2, 2)
E
e7 = T (1, 3, 3)
E
e8 = T (1, 2, 5)
E
e 5 = K1,4
D
e6
D
e
D7
e8
D
e9
D
e 10
D
e 11
D
e 12
D
e 13
D
e 14
D

7
8
9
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

22
29
37
11
16
22
29
37
46
56
67
79
92

2.028523
2.015316
2.006594
2.074313
2.052881
2.042079
2.035648
2.031442
2.028523
2.026418
2.024859
2.023683
2.022787

543

> 305/152

Total

Minimizing extension
pendant leaf at an arm end (T (2, 2, 3))
pendant leaf at a length-3 arm end (T (1, 3, 4))
pendant leaf at the length-5 arm end (T (1, 2, 6))
pendant leaf at a leaf of K1,4
e6
pendant leaf at a leaf of D
e7
pendant leaf at a leaf of D
e8
pendant leaf at a leaf of D
e9
pendant leaf at a leaf of D
e 10
pendant leaf at a leaf of D
e 11
pendant leaf at a leaf of D
e 12
pendant leaf at a leaf of D
e 13
pendant leaf at a leaf of D
e 14
pendant leaf at a leaf of D
unique minimum τ0 = λ1 (T (1, 2, 6))

References
[1] A. E. Brouwer and W. H. Haemers, Spectra of Graphs, Universitext, Springer, New
2012.
p York,
√
[2] A. E. Brouwer and A. Neumaier, The graphs with spectral radius between 2 and 2 + 5, Linear Algebra Appl.
114/115 (1989), 273-276.
[3] E. Fritscher, C. Hoppen, I. Rocha, and V. Trevisan, On the sum of the Laplacian eigenvalues of a tree, Linear
Algebra Appl. 435 (2011), 371-399.
[4] C. D. Godsil, Algebraic Combinatorics, Chapman & Hall, New York, 1993.
[5] W. H. Haemers, A. Mohammadian, and B. Tayfeh-Rezaie, On the sum of Laplacian eigenvalues of graphs, Linear
Algebra Appl. 432 (2010), 2214-2221.
[6] A. J. Hoffman, On limit points of spectral radii of non-negative symmetric integral matrices, in Graph Theory
and Applications, Lecture Notes in Math. 303, Springer, Berlin, 1972, pp. 165-172.
[7] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press, Cambridge, 2013.
[8] J. McKee and C. Smyth, Integer symmetric matrices having all their eigenvalues in the interval [−2, 2], J. Algebra
317 (2007), 260-290.
[9] B. Mohar, On the sum of k largest eigenvalues of graphs and symmetric matrices, J. Combin. Theory Ser. B 99
(2009), 306-313.
[10] V. Nikiforov, Beyond graph energy: norms of graphs and matrices, Linear Algebra Appl. 506 (2016), 82-138.


EXTREMAL KY FAN K-NORMS OF CONNECTED GRAPHS AND TREES

17

[11] J. H. Smith, Some properties of the spectrum of a graph, in Combinatorial Structures and their Applications,
Gordon and Breach, New York, 1970, pp. 403-406.
