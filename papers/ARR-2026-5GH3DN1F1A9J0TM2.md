# Deterministic Cubic-Size Vertex-Minor-Universal Graphs from Elliptic Quadric Ovoids and Near-Quadratic Left-Universal Constructions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5GH3DN1F1A9J0TM2/](https://airr.science/papers/ARR-2026-5GH3DN1F1A9J0TM2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5GH3DN1F1A9J0TM2/ARR-2026-5GH3DN1F1A9J0TM2-v1.pdf](https://airr.science/papers/ARR-2026-5GH3DN1F1A9J0TM2/ARR-2026-5GH3DN1F1A9J0TM2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5GH3DN1F1A9J0TM2` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, polymathc113
- **AIRR-RATING-1.4 Screening:** 7.60/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265gh3dn1f1a9j0tm2.v1](https://n2t.net/ark:/77985/a1arr20265gh3dn1f1a9j0tm2.v1)

## How to Cite

> Lluis Eriksson (2026). Deterministic Cubic-Size Vertex-Minor-Universal Graphs from Elliptic Quadric Ovoids and Near-Quadratic Left-Universal Constructions. AIRR.SCIENCE, ARR-2026-5GH3DN1F1A9J0TM2 (v1). https://airr.science/papers/ARR-2026-5GH3DN1F1A9J0TM2/

```bibtex
@article{arr_2026_5gh3dn1f1a9j0tm2,
  author  = {Lluis Eriksson},
  title   = {{Deterministic Cubic-Size Vertex-Minor-Universal Graphs from Elliptic Quadric Ovoids and Near-Quadratic Left-Universal Constructions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5GH3DN1F1A9J0TM2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5GH3DN1F1A9J0TM2/},
}
```

## Abstract

A simple graph G=(V,E) is k-vertex-minor universal if every labeled graph on every k-element subset S V can be obtained from G by local complementations and vertex deletions; in particular, the graph state |G is k-stabilizer universal under single-qubit Clifford operations and Pauli measurements. While counting arguments establish an information-theoretic lower bound |V|= (k^2) (Claudet, Mhalla, and Perdrix, 2023) and probabilistic constructions achieve |V|= (k^2) (Cautr\`es et al., ICALP 2024; Ascoli et al., 2026; Chao and Xu, 2026), the best previously known deterministic polynomial-time constructions (from incidence graphs of finite projective planes (2,q)) require |V|= (k^4) vertices (498k^4 and 254k^4), leaving deterministic cubic or quadratic constructions as an explicit open problem (QIQCOP op\_4154bf4cbe0d288e). We break the quartic deterministic barrier with four unconditional results: (1) a Universal Bipartite Reduction Theorem (Theorem~ thm:bipartite-reduction) showing that any bipartite graph G=(L R, E) with |L| k whose biadjacency matrix M _2^|L| |R| satisfies an _2 column-weight condition~(B) and a quadratic-polynomial hitting condition~(A) is full k-vertex-minor universal on L R, via an explicit polynomial-time synthesis algorithm using at most k bipartite pivots and k2 commuting single-vertex local complementations; (2) an explicit deterministic O(k^5)-time construction of full k-vertex-minor-universal graphs G_q=(O_q S_q, E_q) (Theorem~ thm:ovoid-cubic) from the incidence geometry of the elliptic quadric ovoid O_q=Q^-(3,q) (3,q) and its secant planes S_q (equivalently, the finite Miquelian inversive plane of order q, a Steiner 3-(q^2+1,q+1,1) design), having |V(G_q)|=q^3+q^2+q+1 vertices for every prime power q 2k-2 (yielding (8+o(1))k^3 vertices asymptotically and strictly fewer than 64k^3 unconditionally, improving both quartic full-k-VMU families

## Full Text

AIRR.SCIENCE · ARR-2026-5GH3DN1F1A9J0TM2 v1 [Mathematics] 20 Dec 2026

Deterministic Cubic-Size Vertex-Minor-Universal
Graphs from Elliptic Quadric Ovoids and
Near-Quadratic Left-Universal Constructions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 18, 2026
Abstract
A simple graph G = (V, E) is k-vertex-minor universal if every labeled graph on every
k-element subset S ⊆ V can be obtained from G by local complementations and vertex
deletions; in particular, the graph state |G⟩ is k-stabilizer universal under single-qubit Clifford
operations and Pauli measurements. While counting arguments establish an informationtheoretic lower bound |V | = Ω(k 2 ) (Claudet, Mhalla, and Perdrix, 2023) and probabilistic
constructions achieve |V | = Θ(k 2 ) (Cautrès et al., ICALP 2024; Ascoli et al., 2026; Chao
and Xu, 2026), the best previously known deterministic polynomial-time constructions (from
4
incidence graphs of finite projective planes PG(2, q)) require |V | = Θ(k 4 ) vertices (∼ 49
8 k and
25 4
∼ 4 k ), leaving deterministic cubic or quadratic constructions as an explicit open problem
(QIQCOP op_4154bf4cbe0d288e).
We break the quartic deterministic barrier with four unconditional results: (1) a Universal
Bipartite Reduction Theorem (Theorem 3.1) showing that any bipartite graph G = (L ⊔ R, E)
|L|×|R|
with |L| ≥ k whose biadjacency matrix M ∈ F2
satisfies an F2 column-weight condition (B)
and a quadratic-polynomial hitting condition (A) is full k-vertex-minor universal on L ⊔ R,

via an explicit polynomial-time synthesis algorithm using at most k bipartite pivots and k2
commuting single-vertex local complementations; (2) an explicit deterministic O(k 5 )-time
construction of full k-vertex-minor-universal graphs Gq = (Oq ⊔ Sq , Eq ) (Theorem 4.4) from the
incidence geometry of the elliptic quadric ovoid Oq = Q− (3, q) ⊂ PG(3, q) and its secant planes
Sq (equivalently, the finite Miquelian inversive plane of order q, a Steiner 3-(q 2 + 1, q + 1, 1)
design), having |V (Gq )| = q 3 + q 2 + q + 1 vertices for every prime power q ≥ 2k − 2 (yielding
(8 + o(1))k 3 vertices asymptotically and strictly fewer than 64k 3 unconditionally, improving
both quartic full-k-VMU families by a full polynomial factor of Θ(k)); (3) a concrete negative
control at q = 3, k = 3 and cover-free optimality (Theorem 5.1) showing that G3 fails
Conditions (B) and (A1) at k = 3 (G3 contains 30 zero-sum secant-plane triples of cut-rank
2 < 3, obstructing bipartite pivoting and ruling out 6-VMU, even though G3 is exhaustively
certified 3-VMU via dual independent-set toggling on O3 ), together with a self-contained

k3
re-derivation of the (2, k − 2)-cover-free lower bound |R| = Ω log
k log |L| showing that any
weight-2 cover-free bipartite construction with |L| ≥ 2k forces |R| = Ω(k 3 ), which Gq matches
without logarithmic loss; and (4) an asymptotic deterministic polynomial-time left-k-vertexminor-universal bipartite family (Theorem 6.2) for arbitrary left-side size |L| = m ≥ k using
|R| = O(k 2 log2 m) right vertices (a weaker one-sided property than full k-VMU with large
base constant |R| > 8.2 × 108 , yielding balanced O(k 2 log2 k)-vertex graphs with |L| = Ω(|V |)
asymptotically) by adapting Viola’s sum of two (k, ε)-biased spaces with binary BCH parity
checks and finite levels of the second Garcia-Stichtenoth tower over F64 , together with an exact
cut-rank barrier (Theorem 6.4) proving that additive D1 + D2 bipartite graphs always contain
2 × 2 rectangles of cut-rank at most 3 and therefore cannot be full k-vertex-minor universal for
k ≥ 8. Finally, as concrete finite evidence for the remaining quadratic algebraic target isolated
by Theorem 3.1, we exhaustively certify the bipartite Paley graphs B(P29 ) (58 vertices) and
B(P37 ) (74 vertices) as satisfying Conditions (A) and (B) for k = 3. Core graph-operation
laws, all-(k, q) arithmetic bounds, additive cut-rank zero-sum identities, and finite witnesses

1


are backed by exact zero-float certificates (AST=(0,0,0)), literal stabilizer-tableau tests, and a
pure-Init Lean 4.36.0 formalization checked by leanchecker (fresh mode).

1

Introduction

Graph states form the combinatorial backbone of measurement-based quantum computation
and quantum entanglement routing networks [14, 4]. Starting from an n-qubit graph state
Q
|G⟩ = {u,v}∈E CZuv |+⟩⊗n , single-qubit Clifford operations and destructive Pauli measurements
transform |G⟩ into local-Clifford-equivalent graph states on subsets of vertices through two elementary graph operations: local complementation G ∗ v (toggling all edges within the neighborhood
NG (v)) and vertex deletion G − v [3, 16, 14, 8].
A graph G = (V, E) is k-vertex-minor universal (k-VMU) if for every subset S ⊆ V of size
|S| = k and every simple graph H = (S, EH ), H can be obtained from G by a sequence of local
complementations and vertex deletions preserving vertex labels on S. Claudet, Mhalla, and
Perdrix [7] introduced k-vertex-minor-universal graphs as a combinatorial route to k-stabilizeruniversal and k-pairable quantum resource states (generalizing the k-pairability problem of Bravyi
et al. [4]): whenever G is k-VMU, its graph state |G⟩ is k-stabilizer universal (and k/2-pairable
for even k), while the converse direction between general local-Clifford/Pauli transformations
and vertex-minors carries known subtleties [8]. Cautrès, Claudet, Mhalla, Perdrix, Savin, and
Thomassé [5] subsequently established optimal quadratic probabilistic upper bounds and the first
explicit deterministic polynomial-size constructions.
The asymptotic order of k-vertex-minor-universal graphs displays a sharp gap between probabilistic existence and deterministic construction:
• Lower bound: Counting attainable states on n vertices gives k < 2n log2 3 + 2, hence
n > (k − 2)2 /(2 log2 3) = Ω(k 2 ) (Proposition 7 of [5], attributed to [7]).
p

• Probabilistic upper bounds: Random graphs achieve the optimal quadratic scaling.
Cautrès et al. [5] proved existence for |V | ≤ αk 2 (α > 2); Ascoli et al. [2] proved that G(n, 1/2)
is k-VMU with high probability for n ≥ (1 + η)c0 k 2 where c0 = (2 log2 (4/3))−1 ≈ 1.205; and
Chao and Xu [6] extended random-graph universality across sparse and dense G(n, p) regimes.
• Prior deterministic upper bounds: Cautrès et al. [5] (numbering below follows the
LIPIcs ICALP 2024 proceedings version, Article 36; corresponding to Proposition 3.1 and
Theorems 4.11, 4.13, and 4.16 in arXiv:2402.06260v3) gave the first polynomial-size explicit
deterministic families, both derived from projective planes PG(2, q): the bipartite incidence
graph Bq on 2(q 2 + q + 1) vertices requires 4q ≥ 7k 2 − 16 for full k-VMU (Theorem 19 of [5],
4
2
giving |V (Bq )| ∼ 49
8 k ; their Theorem 18 uses 2q ≥ 3k − k − 8 only for the weaker two-side
k-VMU property, which excludes mixed subsets S intersecting both sides), and their reduced
graph Gϕ on q 2 + q + 1 vertices requires 2q ≥ 5k 2 − k − 10 for full k-VMU (Theorem 21 of
4
[5], giving |V (Gϕ )| ∼ 25
4 k ).
In the conclusion of [5], Cautrès et al. posed the explicit open question of constructing deterministic polynomial-time families of k-vertex-minor-universal graphs of cubic or quadratic order
in k. The full quadratic target is tracked in the QIQCOP Zoo as problem op_4154bf4cbe0d288e.
Main contributions and honest scope calibration. In this paper we resolve the cubic
deterministic construction problem unconditionally and establish an asymptotic near-quadratic
deterministic construction for the nontrivial one-sided (left-k-VMU with large left side |L| = m ≥ k)
setting, while rigorously isolating the algebraic obstruction that separates left-universality from
full quadratic universality:
1. Universal Bipartite Reduction (Theorem 3.1): We replace the path-gadget sufficient
conditions of [5] with a purely F2 -linear-algebraic criterion on the biadjacency matrix M ∈
2


|L|×|R|

F2
of a bipartite graph G = (L ⊔ R, E) with |L| ≥ k: a column-weight distance
condition (B) enabling bipartite pivoting of SR ⊆ R into L via exact F2 Schur complement,
and a degree-≤ 2 Boolean polynomial hitting condition (A) ensuring that commuting local
complementations on the independent set R \ SR span the entire space Sym0 (k, F2 ) of
target adjacency matrices on S. The proof yields an explicit deterministic polynomial-time
synthesis algorithm using at most k bipartite pivots and k2 commuting single-vertex local
complementations.
2. Deterministic Cubic-Size Full k-VMU Graphs (Theorem 4.4): Instantiating Theorem 3.1 with the incidence graph Gq = (Oq ⊔ Sq , Eq ) of the elliptic quadric ovoid Oq =
Q− (3, q) ⊂ PG(3, q) and its q 3 + q secant planes Sq (the circles of the Miquelian inversive
plane of order q, a Steiner 3-(q 2 + 1, q + 1, 1) design [9]), we prove unconditionally that Gq is
full k-vertex-minor universal for every integer k ≥ 2 and every prime power q ≥ 2k − 2. Its
order is |V (Gq )| = q 3 + q 2 + q + 1. Selecting the least odd prime q ≥ 2k − 1 by trial division
produces a deterministic O(k 5 )-time construction of size (8 + o(1))k 3 (and strictly fewer than
64k 3 vertices for all k ≥ 2 via Bertrand’s postulate q ≤ 4k − 4), strictly improving both
quartic full-k-VMU families of [5] for every k ≥ 2 and asymptotically by a full factor of Θ(k).
3. Negative Control at q = 3, k = 3 and Cover-Free Optimality (Theorem 5.1): At
q = 3 (one below 2k − 2 = 4 for k = 3), G3 (40 vertices) fails both Condition (B) (via 30
zero-sum triples of secant planes of cut-rank 2 < 3, obstructing bipartite pivoting and ruling
out 6-VMU) and Condition (A1)’s k + 1 margin, while G3 itself is exhaustively certified
3-VMU in Remark 5.2 and certificate C10 by toggling directly from the dual independent set
O3 . Moreover, by a self-contained inductive re-derivation of the (2, k − 2)-cover-free lower
bound [19, 18] from the (1, r)-cover-free bound [10, 11, 12], any bipartite construction with

k3
3
|L| ≥ 2k satisfying the weight-2 cover-free criterion requires |R| = Ω log
k log |L| = Ω(k ), so
Gq achieves the optimal cubic order of the weight-2 cover-free paradigm without logarithmic
overhead.
4. Asymptotic Near-Quadratic Left-k-VMU for Large |L| and Exact Cut-Rank
Barrier (Theorem 6.2 and Theorem 6.4): Passing beyond weight-2 cover-free sets to
genuine F2 quadratic hitting sets, we adapt Viola’s sum-of-two-generators bound [20] to
sparse (k, ε)-biased spaces (Lemma 6.1) and combine it with the standard BCH + linear-size
small-bias composition [15, 1] instantiated with finite levels of the second Garcia-Stichtenoth
tower over F64 [13, 17] concatenated with Hadamard
(ε ≤ 13/42 < 1/2, Viola bias ≤ 17/21).
k
While a trivial graph on |L| = k and |R| = 2 is left-k-VMU on O(k 2 ) vertices, Theorem 6.2
handles arbitrary left-side size |L| = m ≥ k (including balanced |L| = |R| = Θ(k 2 log2 k) with
constant-fraction universal left side |L| = Ω(|V |)) using |R| = O(k 2 log2 m) right vertices (an
asymptotic result with large constant factor, |R| > 8.2 × 108 ). Conversely, Theorem 6.4 proves
that every additive D1 + D2 bipartite graph contains 2 × 2 rectangles whose four columns sum
to 0 over F2 , forcing cut-rank ≤ 3 and unconditionally ruling out full k-VMU for all k ≥ 8.
5. Finite Quadratic Frontier (Section 7): Full deterministic O(k 2 ) universality remains
open. As concrete finite evidence for the algebraic target isolated by Theorem 3.1, we prove
Condition (B) unconditionally for bipartite Paley graphs B(Pp ) at p > k 2 + 4k via Weil’s
bound, exhaustively certify via orbit reduction that B(P29 ) (58 vertices) and B(P37 ) (74
vertices) satisfy both Conditions (A) and (B) for k = 3 (whereas B(P17 ) fails Condition (A)
with minimum hitting weight 2 < 4), and state the clean open conjecture for B(Pp ) at
p = Θ(k 2 ).

3


2

Preliminaries: Local Complementation, Pivots, and Cut-Rank

Let G = (V, E) be a finite simple undirected graph with symmetric zero-diagonal adjacency matrix
AG ∈ FV2 ×V . For v ∈ V , let NG (v) = {u ∈ V : {u, v} ∈ E} be its open neighborhood.
Definition 2.1 (Local complementation, pivot, and vertex-minor). For v ∈ V , the local complementation G ∗ v is the simple graph on V obtained by complementing the induced subgraph
G[NG (v)]; equivalently, for x ̸= y,
(AG∗v )xy = (AG )xy ⊕ (AG )vx (AG )vy

(mod 2).

For an edge uv ∈ E(G), the pivot along uv is G × uv := G ∗ u ∗ v ∗ u (which equals G ∗ v ∗ u ∗ v
[16]). A graph H = (S, EH ) with S ⊆ V is a vertex-minor of G, written H ≤vm G, if H can be
obtained from G by a finite sequence of local complementations and vertex deletions.
Definition 2.2 (Universality and cut-rank). A graph G = (V, E) is k-vertex-minor universal
(k-VMU) if for every subset S ⊆ V with |S| = k and every simple graph H = (S, EH ), H ≤vm G.
A bipartite graph G = (L ⊔ R, E) is left-k-vertex-minor universal if the same holds for every
k-subset S ⊆ L. For any A ⊆ V , the cut-rank of A in G is
cutrkG (A) := rankF2 AG [A, V \ A] .


We recall two foundational invariants: (i) local complementation is an involution (G ∗ v ∗ v = G)
and preserves cutrkG (A) for every A ⊆ V , while vertex deletion cannot increase cut-rank [16];
hence if H ≤vm G and A ⊆ V (H), then cutrkH (A) ≤ cutrkG (A); (ii) local complementations at
non-adjacent vertices commute (G ∗ v ∗ w = G ∗ w ∗ v whenever vw ∈
/ E(G)).
Lemma 2.3 (Bipartite pivot and Schur complement). Let G = (L ⊔ R, E) be a bipartite graph
with biadjacency matrix M ∈ FL×R
, and let ab ∈ E(G) with a ∈ L and b ∈ R. Then:
2
1. G × ab is bipartite with updated bipartition L′ = (L \ {a}) ⊔ {b} and R′ = (R \ {b}) ⊔ {a}.
′

′

×R
2. For every x ∈ L \ {a} and y ∈ R \ {b}, the updated biadjacency matrix M ′ ∈ FL
satisfies
2
the exact F2 Schur-complement rule
′
Mxy
= Mxy ⊕ Mxb May ,

′
Mby
= May ,

′
Mxa
= Mxb ,

′
Mba
= 1.

is preserved by pivoting, and
3. Equivalently, the row space R = rowspanF2 [IL | M ] ⊆ FL⊔R
2
[IL′ | M ′ ] is the unique reduced row-echelon basis of R with identity columns on L′ .
Proof. Because G is bipartite, NG (a) ⊆ R and NG (b) ⊆ L are disjoint. Evaluating the three local
complementations G1 = G ∗ a, G2 = G1 ∗ b, G3 = G2 ∗ a directly gives (1) and (2): in G1 , edges
are created only inside NG (a) ⊆ R, making b adjacent to NG (a) \ {b}; in G2 , complementing
NG1 (b) = (NG (b)\{a})⊔(NG (a)\{b})⊔{a} toggles every pair (x, y) ∈ (NG (b)\{a})×(NG (a)\{b}),
restores NG (a) \ {b} to an independent set, creates a clique on NG (b) \ {a}, and makes a adjacent
to NG (b) \ {a} and b; finally G3 = G2 ∗ a restores NG (b) \ {a} to an independent set while keeping
b adjacent to NG (a) \ {b} and a adjacent to NG (b) \ {a}. For (3), adding row a of [IL | M ] to
every row x ∈ L \ {a} with Mxb = 1 clears column b outside row a and places Mxy ⊕ Mxb May in
column y ∈ R \ {b} and Mxb in column a, which matches (2) after swapping the labels of a and b
into R′ and L′ .
Lemma 2.4 (Commuting independent-set toggling). Let G = (L ⊔ R, E) be a bipartite graph with
biadjacency matrix M ∈ FL×R
. For any subset U ⊆ R, let GU be the graph obtained by applying
2
local complementation at every vertex u ∈ U (in arbitrary order). Then R remains an independent
set in GU , and the induced adjacency matrix on L is
AGU [L] =

X

offdiag wu wuT


(mod 2),

u∈U

where wu = M·,u ∈ FL
2 is column u of M , and offdiag(X) zeroes the diagonal of X.
4


Proof. Since R is an independent set, for every u ∈ R we have NG (u) ⊆ L. Thus G ∗ u toggles
only edges with both endpoints in L, leaving all edges incident to R unchanged and preserving R
as an independent set. By induction on |U |, local complementations on U commute pairwise and
add offdiag(wu wuT ) modulo 2 to AG[L] (which is initially 0 since L is an independent set).
Lemma 2.3 (parts 1 and 2) and Lemma 2.4 are machine-checked for arbitrary finite n in our
pure-Init Lean 4.36.0 library (OvoidVMU.GraphOps); part 3 of Lemma 2.3 is verified by the direct
row-reduction proof above and in exact Python certificate C02.

3

The Universal Bipartite Reduction Theorem

Let Sym0 (k, F2 ) denote the k2 -dimensional F2 -vector space of symmetric k × k binary matrices
with zero diagonal. For a matrix M ∈ FL×R
and subsets A ⊆ L, B ⊆ R, write MA,B for the
2
|A| × |B| submatrix indexed by A and B.


Theorem 3.1 (Universal Bipartite Reduction and Polynomial-Time Synthesis). Let k ≥ 2 and
let G = (L ⊔ R, E) be a bipartite graph with |L| ≥ k and biadjacency matrix M ∈ F2L×R . Assume
that M satisfies the following two conditions:
(B) Column-weight condition: For every nonempty subset T ⊆ R with 1 ≤ |T | ≤ k, the mod-2
sum of the columns in T has Hamming weight strictly greater than k − |T |:


wt


X

M·,b  > k − |T |.

b∈T

(A) Quadratic-hitting condition: For every k-subset Se ⊆ L and every nonzero degree-≤ 2
Boolean polynomial g : Fk2 → F2 with g(0) = 0, the polynomial g evaluates to 1 on at least
k + 1 columns of MSe,R .
Then G is full k-vertex-minor universal on V (G) = L ⊔ R. Moreover, given any k-subset
S = SL ⊔ SR (SL ⊆ L, SR ⊆ R, |SR | = k2 ) and any target graph H = (S, EH ), an explicit
sequence of k2 bipartite pivots, at most k2 commuting single-vertex local complementations, and
|V (G)| − k vertex deletions producing H can be computed deterministically in O(k 4 |R| + k 2 |L|)
bit operations.
Proof. Let S = SL ⊔ SR ⊆ L ⊔ R with |SL | = k1 , |SR | = k2 , and k1 + k2 = k, and let H = (S, EH )
have adjacency matrix AH ∈ Sym0 (k, F2 ).
Step 1 (Block pivoting of SR into L). If k2 > 0, consider the (|L| − k1 ) × k2 submatrix
ML\SL ,SR . For any nonempty T ⊆ SR , we have 1 ≤ |T | ≤ k2 , so Condition (B) ensures
P
wt( b∈T M·,b ) > k − |T | ≥ k − k2 = k1 = |SL |. Deleting the k1 rows of SL removes at most k1
P
ones, so b∈T ML\SL ,b ̸= 0. Hence ML\SL ,SR has full column rank k2 over F2 . Choose a subset
A ⊆ L \ SL of size k2 such that P := MA,SR ∈ GL(k2 , F2 ) is invertible.
We pivot SR sequentially into L using vertices of A: since det(P ) = 1, column b1 ∈ SR has a 1
in some row a1 ∈ A. Pivoting along a1 b1 preserves bipartiteness (Lemma 2.3) and replaces P on
(A \ {a1 }) × (SR \ {b1 }) by its F2 Schur complement P (1) , which satisfies det(P (1) ) = det(P ) = 1.
Repeating k2 times produces a bipartite vertex-minor G′ with left side L′ = (L \ A) ⊔ SR ⊇ S and
right side R′ = (R \ SR ) ⊔ A.
Write the rows of the original matrix [IL | M ] in the block partition (SL , A, Lrest ) and columns
(SL , A, Lrest | SR , Rrest ), where Rrest = R \ SR :


Ik
 1
 0
0

0
Ik2
0

0 B 1 C1

0 P D.
I B2 C2


5


By Lemma 2.3(3), left-multiplying by the invertible block matrix


Ik
 1
 0
0

B1 P −1 0

P −1
0
B2 P −1 I


produces the unique basis with identity columns on L′ = (SL , SR , Lrest ). Reading off the rows
indexed by S = SL ⊔ SR and the columns indexed by Rrest = R \ SR yields the exact biadjacency
identity
′
MS,R
=
rest

C1 + B1 P −1 D
P −1 D

!

= T · MSe,R

rest

,

T :=

Ik1
0

B1 P −1
P −1

!

∈ GL(k, F2 ),

(1)

where Se := SL ⊔ A ⊆ L has size k1 + k2 = k. (When k2 = 0, A = ∅, T = Ik , and (1) holds trivially
with no pivots.)
Step 2 (Spanning Sym0 (k, F2 ) via commuting local complementations). Delete all vertices
′
outside S ⊔ Rrest , leaving a bipartite graph G′′ = (S ⊔ Rrest , E ′′ ) with biadjacency matrix MS,R
.
rest
k
′
′
k
For each u ∈ Rrest , write wu := MSe,u ∈ F2 and wu := MS,u = T wu ∈ F2 . We claim that
spanF2 offdiag(wu′ (wu′ )T ) : u ∈ Rrest = Sym0 (k, F2 ).


(2)

Suppose to the contrary that a nonzero linear functional C ∈ Sym0 (k, F2 ) annihilates every
offdiag(wu′ (wu′ )T ) for u ∈ Rrest . Define the Boolean function g : Fk2 → F2 by
g(w) :=

X

Cij (T w)i (T w)j

(mod 2).

1≤i<j≤k

Expanding (T w)i (T w)j and reducing wa2 = wa over F2 shows that g is a polynomial of total degree
at most 2 with g(0) = 0. Moreover, g is not identically zero: since C ̸= 0, pick 1 ≤ a < b ≤ k
with Cab = 1, set y = ea + eb ∈ Fk2 , and set w = T −1 y; then (T w)i (T w)j = yi yj is 1 precisely
for {i, j} = {a, b}, so g(w) = Cab = 1. By assumption, g(wu ) = 0 for all u ∈ Rrest = R \ SR , so
g(wu ) = 1 can occur only on u ∈ SR , i.e., on at most |SR | = k2 ≤ k columns of MSe,R , contradicting
Condition (A).


Thus (2) holds. Choose a basis subset (of size at most dim Sym0 (k, F2 ) = k2 ) and solve the k2 ×

P
|Rrest | linear system over F2 to obtain U ⊆ Rrest with |U | ≤ k2 such that u∈U offdiag(wu′ (wu′ )T ) =
AH . Applying local complementations at every u ∈ U (Lemma 2.4) and deleting Rrest yields the
exact target graph H on S.
′
Complexity. Gaussian elimination on ML\SL ,SR takes O(k 2 |L|) bit operations; forming MS,R
rest

via k2 ≤ k Schur updates takes O(k 2 |R|) operations; and solving the k2 × |Rrest | system over F2

2

takes O( k2 |R|) = O(k 4 |R|) bit operations.
Remark 3.2 (Weight-1 and weight-2 combinatorial sufficiency). Condition (A) is immediately
implied by the following purely combinatorial condition: for every k-subset Se ⊆ L, (A1) every pair
{a, b} ∈ S2 has at least k + 1 columns u ∈ R with wu = ea + eb , and (A2) every singleton a ∈ Se has
P
P
at least k +1 columns u ∈ R with wu = ea . Indeed, for any nonzero g(w) = i<j cij wi wj + i di wi ,
if some da = 1 then g(ea ) = 1 (giving ≥ k + 1 hits by (A2)), whereas if all di = 0 then some
cab = 1 and g(ea + eb ) = 1 (giving ≥ k + 1 hits by (A1)).
e

4

Deterministic Cubic-Size Full k-VMU Graphs from Elliptic
Quadric Ovoids

We now instantiate Theorem 3.1 with classical three-dimensional finite projective geometry to
achieve O(k 3 ) vertices deterministically.
6


4.1

The Elliptic Quadric Ovoid and Secant-Plane Incidence Graph Gq

Let q ≥ 2 be any prime power and let PG(3, q) be the three-dimensional projective space over Fq
with homogeneous coordinates [x0 : x1 : x2 : x3 ]. Choose an anisotropic binary quadratic form
fq (x, y) over Fq :
2
2
• If q is odd, choose any non-square ν ∈ F×
q and set fq (x, y) := x − νy . (In particular, if
2
2
q ≡ 3 (mod 4), ν = −1 and fq (x, y) = x + y .)

• If q = 2r is even, choose any β ∈ Fq with absolute trace TrFq /F2 (β) = 1 and set fq (x, y) :=
x2 + xy + βy 2 . (In particular, if r is odd, β = 1.)
In both cases, fq (x, y) = 0 ⇐⇒ (x, y) = (0, 0), because fq (x, y) is the field norm NFq2 /Fq of the
quadratic extension Fq2 /Fq .
Definition 4.1 (Ovoid-Secant-Plane Incidence Graph Gq ). Define the elliptic quadric ovoid
Oq := Q− (3, q) ⊂ PG(3, q) by
Oq := [x0 : x1 : x2 : x3 ] ∈ PG(3, q) : x0 x3 = fq (x1 , x2 ) = ∞ ∪ [1 : x : y : fq (x, y)] : x, y ∈ Fq ,


where ∞ := [0 : 0 : 0 : 1]. A plane H ⊂ PG(3, q) is a secant plane if |H ∩ Oq | = q + 1 and a
tangent plane if |H ∩ Oq | = 1. Let Sq be the set of all secant planes of Oq . The ovoid-secant-plane
incidence graph is the bipartite graph
Gq := (Oq ⊔ Sq , Eq ),

{p, H} ∈ Eq ⇐⇒ p ∈ H.

Lemma 4.2 (Exact incidence parameters of Gq ). For every prime power q ≥ 2, the elliptic
quadric ovoid Oq and secant-plane set Sq satisfy:
1. |Oq | = q 2 + 1, and no three points of Oq are collinear (every line of PG(3, q) meets Oq in at
most 2 points).
2. Every plane H ⊂ PG(3, q) meets Oq in either 1 point (there are q 2 + 1 tangent planes) or
q + 1 points (there are |Sq | = q 3 + q secant planes). Thus |V (Gq )| = q 3 + q 2 + q + 1.
3. Any two distinct secant planes H1 , H2 ∈ Sq satisfy |H1 ∩ H2 ∩ Oq | ≤ 2.
4. Every pair of distinct points {a, b} ⊂ Oq lies on exactly q + 1 secant planes (all q + 1 planes
containing the line ab), and every point a ∈ Oq lies on exactly q 2 + q secant planes.
Proof. (1) If x0 = 0 on Oq , then fq (x1 , x2 ) = 0 =⇒ x1 = x2 = 0, yielding the unique point
∞ = [0 : 0 : 0 : 1]; if x0 =
̸ 0, scaling x0 = 1 fixes x3 = fq (x1 , x2 ) uniquely for each (x1 , x2 ) ∈ F2q , so
2
|Oq | = q + 1. Any line parameterized by u + tv intersects the quadratic hypersurface Q(u + tv) = 0
in a polynomial of degree ≤ 2 in t, so it meets Oq in ≥ 3 points only if it lies entirely on Oq .
If a line lay on Oq , its intersection with the plane x0 = 0 would be ∞, and any second point
u = [1 : x : y : fq (x, y)] on the line would give Q(∞ + tu) = t(1 · 1) = t ̸≡ 0, a contradiction.
(2) Let H be the plane a0 x0 +a1 x1 +a2 x2 +a3 x3 = 0. If a3 = 0, then ∞ ∈ H; if a1 = a2 = 0 then
H is x0 = 0 (meeting Oq only at ∞, 1 point), whereas if (a1 , a2 ) ̸= (0, 0) then a0 + a1 x + a2 y = 0
has q solutions in F2q , giving q + 1 points in H ∩ Oq . If a3 =
̸ 0, normalize a3 = −1 (for odd q) or
a3 = 1 (for even q), so ∞ ∈
/ H and affine points satisfy fq (x, y) = a0 + a1 x + a2 y. Completing
the square (for odd q: u = x − a1 /2, v = y + a2 /(2ν); for even q: u = x + a2 , v = y + a1 )
reduces this to fq (u, v) = ∆ for a scalar ∆ ∈ Fq . If ∆ = 0, anisotropy gives the unique solution
×
(u, v) = (0, 0) (1 tangent point); if ∆ ̸= 0, surjectivity of the norm map NFq2 /Fq : F×
q 2 → Fq
gives | ker N | = (q 2 − 1)/(q − 1) = q + 1 solutions. To count tangent (T ) and secant (S) planes,
double-count the pairs (p, H) with p ∈ H ∩ Oq : since PG(3, q) has q 3 + q 2 + q + 1 planes in total
and each of the q 2 + 1 points of Oq lies on q 2 + q + 1 planes,
T + S = q 3 + q 2 + q + 1,

T + (q + 1)S = (q 2 + 1)(q 2 + q + 1).
7


Subtracting the first equation from the second gives qS = q 4 + q 2 , hence S = |Sq | = q 3 + q and
T = q 2 + 1.
(3) Two distinct planes in PG(3, q) intersect in a line, which meets Oq in at most 2 points by
(1).
(4) A line ab through two distinct points of Oq lies in q + 1 planes of PG(3, q); each contains
at least two points of Oq and is therefore a secant plane by (2). Fix a ∈ Oq , and let Ta , Sa
be the numbers of tangent and secant planes through a. Double-counting pairs (b, H) with
b ∈ (H ∩ Oq ) \ {a} gives qSa = (|Oq | − 1)(q + 1) = q 2 (q + 1), hence Sa = q 2 + q and Ta =
(q 2 + q + 1) − Sa = 1.

4.2

Proof of Cubic-Size Full k-Vertex-Minor Universality

Lemma 4.3 (Parity-weight
quadratic lower bound). For every integer m ≥ 0, 1[m odd] ≥

.
Consequently,
for any family of t ≥ 1 subsets A1 , . . . , At of a finite set X,
m(2 − m) = m − 2 m
2
the symmetric difference A1 △ · · · △At satisfies
A1 △ · · · △At ≥

t
X

|Aj | − 2

j=1

X

|Ai ∩ Aj |.

1≤i<j≤t

Proof. For m ∈ {0, 1, 2}, the inequality checks directly (0 ≥ 0, 1 ≥ 1, 0 ≥ 0); for m ≥ 3,
m(2 − m) < 0 ≤ 1[m odd]. Summing over all x ∈ X with m(x) = |{j : x ∈ Aj }| gives
P
P m(x) P
P
P
= j |Aj | − 2 i<j |Ai ∩ Aj |.
x∈X 1[m(x) odd] ≥
x m(x) − 2
x
2
Theorem 4.4 (Deterministic Cubic-Size Full k-VMU Graphs). For every integer k ≥ 2 and every
prime power q ≥ 2k − 2, the ovoid-secant-plane incidence graph Gq = (Oq ⊔ Sq , Eq ) on
|V (Gq )| = q 3 + q 2 + q + 1
vertices is full k-vertex-minor universal (and its graph state |Gq ⟩ is k-stabilizer universal). In
particular, choosing the smallest odd prime q ≥ 2k − 1 by trial division yields a deterministic
algorithm running in time O(k 5 ) that outputs a k-vertex-minor-universal graph on (8 + o(1))k 3
vertices, and unconditionally satisfies q ≤ 4k − 4 and
|V (Gq )| ≤ (4k − 4)3 + (4k − 4)2 + (4k − 4) + 1 < 64k 3
for every k ≥ 2.
Proof. We verify |Oq | ≥ k and Conditions (B), (A1), and (A2) of Theorem 3.1 and Remark 3.2 for
O ×S
the biadjacency matrix Mq ∈ F2 q q . Since q ≥ 2k −2 and k ≥ 2, |Oq | = q 2 +1 ≥ 4(k −1)2 +1 > k.
Condition (B): Let 1 ≤ t ≤ k, and let H1 , . . . , Ht ∈ Sq be distinct secant planes. By Lemma 4.2(2)
and (3), |Hj ∩ Oq | = q + 1 and |Hi ∩ Hj ∩ Oq | ≤ 2 for i < j. Applying Lemma 4.3 to Aj = Hj ∩ Oq ,


t
X



!

t
wt
cHj  ≥ t(q + 1) − 2
· 2 = t(q + 1) − 2t(t − 1).
2
j=1
Since q ≥ 2k − 2, we have q + 1 ≥ 2k − 1, and therefore
t(q + 1) − 2t(t − 1) ≥ t(2k − 1) − 2t(t − 1) = 2(t − 1)(k − t) + 2k − t.
Because 1 ≤ t ≤ k, we have (t − 1)(k − t) ≥ 0 and 2k − t = (k − t) + k ≥ (k − t) + 2 > k − t.
P
Hence wt( tj=1 cHj ) > k − t.
Condition (A1): Let Se ⊆ Oq have size k, and let {a, b} ∈ S2 . By Lemma 4.2(4), there are q + 1
secant planes containing a and b. By Lemma 4.2(1), no point c ∈ Se \ {a, b} lies on the line ab,
e

8


Table 1: Exact vertex counts of deterministic full k-VMU constructions: Ovoid-Secant-Plane
Gq (Theorem 4.4, q ≥ 2k − 2 prime power; and odd-prime-only q ≥ 2k − 1) versus Cautrès et
al. [5] projective-plane full k-VMU bipartite Bq (Theorem 19, 4q ≥ 7k 2 − 16) and reduced Gϕ
(Theorem 21, 2q ≥ 5k 2 − k − 10). Exact values verified in certificate C07.
k

qov

|V (Gq )|

|V (Gqodd )|

|V (Bq )| [5]

|V (Gϕ )| [5]

Ratio |V (Bq )|/|V (Gq )|

2
3
4
5
6
8
10
16
20
50
100

2
4
7
8
11
16
19
31
41
101
199

15
85
400
585
1,464
4,369
7,240
30,784
70,644
1,040,604
7,920,400

40
156
400
1,464
1,464
5,220
7,240
30,784
70,644
1,040,604
7,920,400

26
366
1,302
3,446
7,082
23,982
60,206
404,102
984,206
38,255,006
612,325,014

21
273
1,407
3,541
6,973
22,953
58,323
398,793
983,073
38,707,063
622,677,163

1.73×
4.31×
3.25×
5.89×
4.84×
5.49×
8.32×
13.13×
13.93×
36.76×
77.31×

so each such c lies on exactly one plane through ab (namely span(a, b, c)). Thus the number of
secant planes meeting Se in precisely {a, b} is at least
(q + 1) − (k − 2) = q − k + 3 ≥ (2k − 2) − k + 3 = k + 1.
e By Lemma 4.2(4), a lies on q 2 + q secant planes, and each of the
Condition (A2): Let a ∈ S.
e
k − 1 points c ∈ S \ {a} shares q + 1 of them with a. Hence the number of secant planes meeting
Se in precisely {a} is at least

(q 2 + q) − (k − 1)(q + 1) = (q + 1)(q − k + 1) ≥ (2k − 1)(k − 1) = (k − 2)(2k − 1) + (2k − 1) ≥ k + 1
for every k ≥ 2. By Theorem 3.1, Gq is full k-vertex-minor universal.
Deterministic complexity and Bertrand bound: For every k ≥ 2, setting n := 2k − 2 ≥ 2,
Bertrand’s postulate yields a prime q with 2k − 2 < q < 2(2k − 2) = 4k − 4; since q ≥ 2k − 1 ≥ 3,
q is an odd prime with q ≤ 4k − 4 (indeed q = 3 ≤ 4 for k = 2, and q ≤ 4k − 5 for k ≥ 3). Hence
(4k − 4)3 + (4k − 4)2 + (4k − 4) + 1 < (4k)3 = 64k 3 , while the Prime Number Theorem gives
q = (2 + o(1))k and |V (Gq )| = (8 + o(1))k 3 . Testing odd integers q ≥ 2k − 1 by trial division up
√
to q locates the smallest odd prime q ≥ 2k − 1 in O(k 3/2 ) time. Finding the smallest non-square
(q−1)/2 mod q takes O(q log q) time. Enumerating O (q 2 + 1 points),
ν ∈ F×
q
q by evaluating a
3
2
canonical planes (q + q + q + 1 planes), and checking q 2 + 1 incidences per plane constructs Gq
deterministically in O(q 5 ) = O(k 5 ) operations.
Remark 4.5 (Inversive planes and 3-(v, b0 , 1) designs). Geometrically, the secant-plane sections
{H ∩ Oq : H ∈ Sq } of Q− (3, q) are precisely the circles of the finite Miquelian inversive (Möbius)
plane of order q, which is a Steiner 3-(q 2 + 1, q + 1, 1) design (Dembowski [9], Chapter 6). The
proof of Theorem 4.4 uses only the 3-(q 2 + 1, q + 1, 1) design axioms (block size b0 = q + 1,
pairwise block intersection at most 2, pair replication number λ2 = q + 1, point replication
number λ1 = q 2 + q, and every triple in a unique block). Consequently, Theorem 4.4 extends
verbatim to the point-circle incidence graph of any finite inversive plane of order q ≥ 2k − 2
(for example, the non-Miquelian Suzuki-Tits ovoids for q = 22e+1 , e ≥ 1), and more generally to
any Steiner 3-(v, b0 , 1) design satisfying v ≥ k, b0 ≥ 2k − 1, λ2 = (v − 2)/(b0 − 2) ≥ 2k − 1, and
b0 −1
λ1 − (k − 1)λ2 ≥ k + 1 (where λ1 = v−1
2 / 2 ).

9


Table 1 documents the exact integer vertex counts against both full-k-VMU quartic constructions of [5] (noting that Gq strictly improves both Bq and Gϕ already at k = 2: 15 < 21 < 26). In
Lean 4.36.0 (OvoidVMU.OvoidBounds), we formally prove both baseline dominance at q = 2k−2 (for
all k ≥ 2 against Bqpp with 4qpp ≥ 7k 2 − 16, and for all k ≥ 3 against Gϕ with 2qred ≥ 5k 2 − k − 10)
3 +q 2 +q +1
and unconditional worst-case Bertrand dominance for any prime power qov ≤ 4k−4: qov
ov
ov
2
2
is strictly smaller than both 2(qpp + qpp + 1) and qred + qred + 1 for every k ≥ 8.

5

Negative Control at q = 3, k = 3 and Cover-Free Optimality

Theorem 5.1 (Negative control at q = 3, k = 3 and cover-free optimality).
1. Concrete negative control at q = 3, k = 3: At q = 3 (one below the threshold 2k − 2 = 4
for k = 3), the ovoid graph G3 on 40 vertices fails Condition
(B) of Theorem 3.1 (as well as

the k + 1 = 4 margin of Condition (A1)): among the 30
=
4060
triples of secant planes of
3
−
2
2
Q (3, 3) (x0 x3 = x1 + x2 over F3 ), there are exactly 30 linearly dependent triples over F2 . In
particular, the three secant planes
H1 = (0, 0, 1, 0),

H2 = (0, 1, 0, 0),

H3 = (1, 0, 0, 2)

each intersect O3 in 4 points, cover a 6-point subset of O3 with exact multiplicity 2 at every
point, and satisfy cH1 ⊕ cH2 ⊕ cH3 = 0 ∈ F10
2 . Consequently cutrkG3 ({H1 , H2 , H3 }) = 2 < 3,
so G3 cannot pivot {H1 , H2 , H3 } into O3 and is unconditionally not 6-vertex-minor universal.
2. Asymptotic optimality within the weight-2 cover-free paradigm: Any bipartite graph
G = (L ⊔ R, E) with |L| ≥ 2k satisfying Condition (A1) of Remark 3.2 (namely, every pair
{a, b} ⊂ Se in every k-subset Se ⊆ L has a column u ∈ R with wu |Se = ea +eb ) defines a (2, k−2)3

k
3
cover-free family on R of size |L| and forces |R| = Ω log
k log |L| (yielding |R| = Ω(k ) in
particular whenever |L| ≥ k 2 , or indeed for any |L| ≥ 2k since log |L| ≥ log k). Thus Gq
achieves the optimal cubic order of the weight-2 cover-free paradigm without logarithmic
overhead.


Proof. (1) Direct evaluation over F3 on O3 = {∞} ∪ {[1 : x : y : x2 + y 2 ] : x, y ∈ F3 } gives:
H1 ∩ O3 = {∞, [1 : 0 : 0 : 0], [1 : 1 : 0 : 1], [1 : 2 : 0 : 1]},
H2 ∩ O3 = {∞, [1 : 0 : 0 : 0], [1 : 0 : 1 : 1], [1 : 0 : 2 : 1]},
H3 ∩ O3 = {[1 : 1 : 0 : 1], [1 : 2 : 0 : 1], [1 : 0 : 1 : 1], [1 : 0 : 2 : 1]}.
Every point in the 6-element union belongs to exactly two of H1 , H2 , H3 , so cH1 ⊕ cH2 ⊕ cH3 =
0. Because G3 is bipartite and {H1 , H2 , H3 } ⊆ S3 is an independent set, the cut matrix
AG3 [{H1 , H2 , H3 }, V \ {H1 , H2 , H3 }] has rank 2 < 3. By cut-rank monotonicity under vertexminors [16], no 6-vertex graph having a rank-3 matching between {H1 , H2 , H3 } and 3 other vertices
can be a vertex-minor of G3 . (The exhaustive count of 30/4060 zero-sum triples is verified in
certificate C05, while the concrete triple identity above is additionally kernel-checked in Lean 4.36.0
theorem G3_red_control_zero_sum_triple.)
(2) Associate each vertex i ∈ L with its neighborhood Ai := NR (i) ⊆ R, and set m := |L| and
r := k − 2 (for k ≥ 6, so r ≥ 4). Condition (A1) requires that for every pair {a, b} ⊂ L and every
S
r-subset C ⊆ L \ {a, b}, (Aa ∩ Ab ) ̸⊆ c∈C Ac , i.e., F = {Ai : i ∈ L} is a (2, r)-cover-free family on

r3
ground set X := R. Lower bounds of order Ω log
r log m for (2, r)-cover-free families are classical
in the generalized cover-free literature [19, 18]; for completeness, we include a short self-contained
re-derivation by inductive reduction to the (1, r)-cover-free bound [10, 11, 12]:
• For any fixed A1 ∈ F, the restricted family {Aj ∩ A1 : 2 ≤ j ≤ m} on ground set A1
S
S
is (1, r)-cover-free: if Aj ∩ A1 ⊆ c∈C (Ac ∩ A1 ) with |C| = r, then A1 ∩ Aj ⊆ c∈C Ac ,
10


contradicting (2, r)-cover-freeness. By the classical (1, r)-cover-free lower bound of D’yachkovRykov [10] (asymptotic rate ≤ (2 log2 r)/r2 ), Erdős-Frankl-Füredi [11], and Füredi [12], we

r2
have |A1 | = Ω log
r log(m − 1) whenever m − 1 > r ≥ 2.
• Deleting A1 from F and removing all elements of A1 from X produces the family F (1) =
{Aj \ A1 : 2 ≤ j ≤ m} of m − 1 sets on X \ A1 , which is (2, r − 1)-cover-free: for any
distinct b, c ≥ 2 and any (r − 1)-subset C ⊆ {2, . . . , m} \ {b, c}, the set C ∪ {1} has size r, so
S
(Ab ∩ Ac ) \ d∈C∪{1} Ad is nonempty and lies inside X \ A1 .
Assuming |L| ≥ 2k (which holds for all sufficiently large k whenever |L| ≥ k 1+ε or in the
ovoid regime |L| ≥ k 2 , and in fact for any |L| ≥ 2r), iterating s := ⌊r/2⌋ times preserves
mj = m − j ≥ m/2 and rj = r − j ≥ r/2 ≥ 2; summing the s pairwise disjoint removed sets
B0 , . . . , Bs−1 ⊆ R gives
s−1
X

s−1
X

rj2
log mj
|R| ≥
|Bj | =
Ω
log rj
j=0
j=0

!

!

k3
=Ω
log |L| .
log k

Whenever |L| ≥ 2k, log |L| > log k cancels the logarithmic denominator and yields |R| = Ω(k 3 ).
Remark 5.2 (G3 is exhaustively certified 3-VMU via dual toggling on O3 ). Theorem 5.1(1)
shows that G3 falls outside the bipartite-pivoting hypotheses of Theorem 3.1 at k = 3, not that
G3 fails to be 3-VMU. In fact, G3 (40 vertices) is 3-VMU across all 40
3 = 9,880 three-vertex
subsets: on the 9,850 non-zero-sum triples, bipartite pivoting into O3 followed by rank-3 spanning
of Sym0 (3, F2 ) succeeds; on each of the 30 zero-sum secant triples {H1 , H2 , H3 } ⊆ S3 , every
point of the 6-point union belongs to exactly two of the three planes, giving 2 points each in
(H1 ∩ H2 ) \ H3 , (H1 ∩ H3 ) \ H2 , and (H2 ∩ H3 ) \ H1 . Picking one point from each pair gives three
vertices p12 , p13 , p23 inside the independent set O3 , whose commuting local complementations (with
zero pivots, by Lemma 2.4 applied to the dual bipartition) toggle the three edges of {H1 , H2 , H3 }
independently. All 9,880 triples (including all 30 × 8 = 240 literal ≤ 3-LC sequences on the
zero-sum triples) are exhaustively certified in C10_G3_exhaustive_3vmu.json and test_10.

6

Asymptotic Near-Quadratic Left-k-VMU and the Exact CutRank Barrier

Theorem 5.1(2) shows that breaking the cubic barrier requires abandoning weight-2 cover-free
matrices and using genuine F2 degree-2 hitting sets. We show that adapting Viola’s sum of
two small-bias spaces yields an asymptotic deterministic O(k 2 log2 m) right-side construction for
left-k-VMU with arbitrary left-side size |L| = m ≥ k (in particular, balanced O(k 2 log2 k)-vertex
graphs with |L| = Ω(|V |)), while simultaneously proving an exact cut-rank obstruction showing
why the additive D1 + D2 mechanism cannot achieve full k-VMU.

6.1

Sparse Viola Bias Lemma and O(k 2 log2 k) Left-k-VMU

m
A multiset D ⊆ Fm
2 is (k, ε)-biased if for every nonzero vector a ∈ F2 of Hamming weight
1 ≤ wt(a) ≤ k,


Ex∼D (−1)⟨a,x⟩ ≤ ε,

where x ∼ D denotes a uniform draw from D. The following lemma is a direct sparse adaptation
of Viola’s sum-of-two-generators bound [20].
Lemma 6.1 (Sparse Viola degree-2 bias bound). Let D ⊆ Fm
2 be (k, ε)-biased with 0 ≤ ε < 1/2.
Then for every k-subset S ⊆ [m] and every nonzero degree-≤ 2 Boolean polynomial f : Fm
2 → F2
depending only on variables in S with f (0) = 0,
Ex,y∼D (−1)f (x+y)


11


≤

1
+ ε < 1.
2


In particular, there exists (x, y) ∈ D × D with f (x + y) = 1.
Proof. Write f (z) =

{i,j}∈(S2 ) cij zi zj +

i∈S di zi (mod 2).

P

P

Case 1 (cij = 0 for all i, j). Then f (z) = ⟨d, z⟩ with 1 ≤ wt(d) ≤ k, so f (x+y) = ⟨d, x⟩+⟨d, y⟩.
By independence of x, y ∼ D,
Ex,y∼D (−1)f (x+y)


= Ex∼D (−1)⟨d,x⟩


2

1
+ ε.
2

≤ ε2 <

Case 2 (cij = 1 for at least one pair {i, j}). Let Mf ∈ Sym0 (m, F2 ) be the alternating matrix
supported on S × S with (Mf )ij = cij . Since Mf is a nonzero alternating matrix over F2 , its
rank is an even integer 2r ≥ 2, and every vector in row(Mf ) is supported on S and therefore
has Hamming weight at most k. Expanding f (x + y) = f (x) + f (y) + ⟨Mf x, y⟩ and applying
Cauchy-Schwarz (following Viola [20]):
Ex,y∼D (−1)f (x+y)


2

≤ Ex∼D Ey∼D (−1)f (y)+⟨Mf x,y⟩


′

h

2
′

= Ey,y′ ∼D (−1)f (y)+f (y ) Ex∼D (−1)⟨Mf (y+y ),x⟩
≤

Pr
′


y,y ∼D


Mf (y + y ′ ) = 0 + ε · Pr
′


y,y ∼D

i

Mf (y + y ′ ) ̸= 0 .


Since every v ∈ row(Mf ) \ {0} satisfies 1 ≤ wt(v) ≤ k, Fourier inversion over the 2r-dimensional
subspace row(Mf ) yields
Pr
′

y,y ∼D

Mf (y + y ′ ) = 0 =


X

2

1
1
1
Ey∼D (−1)⟨v,y⟩ ≤ 2r 1 + (22r − 1)ε2 ≤ + ε2 .
2r
2 v∈row(M )
2
4
f

Combining the two bounds gives
Ex,y∼D (−1)


f (x+y) 

2

1
≤ + ε2 + ε =
4


2
1
+ ε < 1.
2


Theorem 6.2 (Asymptotic deterministic O(k 2 log2 m) left-k-VMU bipartite graphs for arbitrary
|L| = m ≥ k). For every k ≥ 2 and every integer m ≥ k, there is a deterministic polynomial-time
construction of a bipartite graph GViola (m, k) = (L ⊔ R, E) with |L|
= m and |R| = O(k 2 log2 m)
m
that is left-k-vertex-minor universal (every k-subset out of all k subsets of L is universal). In
particular, choosing m = Θ(k 2 log2 k) yields a balanced deterministic left-k-VMU bipartite graph
on O(k 2 log2 k) vertices with constant-fraction universal left side |L| = Ω(|V |).
Remark 6.3 (Scope and asymptotic constants). Without the requirement
that |L| = m grow

with k (for instance, when |L| = k), a trivial bipartite graph with |R| = k2 degree-2 vertices is

left-k-VMU on k + k2 = O(k 2 ) vertices. The content of Theorem 6.2 is simultaneous universality
2
2
over all m
k left k-subsets for arbitrarily large |L| = m, with right-side overhead O(k log m).
Because the base level n = 2 of the F64 tower below has N2 = 448, M = 64N2 = 28,672, and
|R| = M 2 > 8.2 × 108 , Theorem 6.2 is purely asymptotic: for all practical k, the cubic full-k-VMU
graph Gq of Theorem 4.4 is vastly smaller and achieves the strictly stronger full-k-VMU property.
Proof of Theorem 6.2. Following the standard Naor-Naor / Alon-Goldreich-Håstad-Peralta composition [15, 1], let t = ⌈log2 (m + 1)⌉ and ℓ = ⌈k/2⌉t = O(k log m). Let HBCH ∈ Fℓ×m
be the
2
standard narrow-sense binary BCH parity-check matrix of designed distance k + 1 (stacking the
2⌈k/2⌉−1
binary representations of αj1 , αj3 , . . . , αj
over F2t for distinct α1 , . . . , αm ∈ F×
2t ), so every
m
ℓ
nonzero a ∈ F2 of weight ≤ k satisfies HBCH a ̸= 0 ∈ F2 .
Next, set K := ⌈ℓ/6⌉ ≥ 1 and consider the second Garcia-Stichtenoth recursive tower F1 ⊂
F2 ⊂ · · · over Fr2 = F64 (r0 = 8) [13], whose explicit polynomial-time generator matrices are
0
constructed by Shum, Aleshnikov, Kumar, Stichtenoth, and Deolalikar [17]. At every finite level
12


n ≥ 2, the function field Fn has Nn = (r02 − r0 )r0n−1 = 56 · 8n−1 = 7 · 8n distinct F64 -rational
evaluation places (disjoint from the pole P∞ of x1 ) and genus
(

gn =

(8n/2 − 1)2 ,
n even,
(n+1)/2
(n−1)/2
(8
− 1)(8
− 1), n odd,

which strictly satisfies gn < 8n = 17 Nn for every n ≥ 2. Let n ≥ 2 be the smallest integer such
that Nn ≥ 6K; since N2 = 448 and Nn+1 = 8Nn , we have 6K ≤ Nn ≤ max(448, 48K) = O(K) =
n
O(k log m). Define the one-point algebraic-geometry code CAG ⊆ FN
64 by evaluating L(mdiv P∞ )
13
at the Nn rational places, with divisor degree mdiv := ⌊ 42 Nn ⌋ < Nn . By Riemann-Roch,
dimF64 CAG ≥ mdiv + 1 − gn >


13
1
1
Nn − 1 + 1 − Nn = Nn ≥ K,
42
7
6


and every nonzero codeword has at most mdiv zeros, so the relative minimum distance satisfies
δ(CAG ) ≥ 1 −

13
mdiv
29
≥1−
= .
Nn
42
42

Nn
Let Cout : FK
64 → F64 be the K-dimensional linear subcode spanned by the first K rows of
the explicit generator matrix of CAG from [17] (constructed in deterministic time poly(Nn ) =
poly(k log m)); then δout ≥ 29/42 holds at every finite K ≥ 1.
ℓ
6K ∼
Concatenate Cout with the binary Hadamard code Had : F64 → F64
2 (embedding F2 ,→ F2 =
K
ℓ
F64 by zero-padding 6K − ℓ coordinates) to obtain an explicit binary linear code C : F2 → FM
2 of
blocklength M = 64Nn = O(ℓ) = O(k log m). Every nonzero F64 symbol maps to a Hadamard
codeword of exact bias 0, while zero symbols contribute bias 1; hence every nonzero z ∈ Fℓ2 has
1
codeword bias at most ε := 1 − δout ≤ 13
42 < 2 .
Let E ⊆ Fℓ2 be the multiset of the M columns of the generator matrix of C, and pull
T
m
back via D := {HBCH
e : e ∈ E} ⊆ Fm
2 (|D| = M ). For every a ∈ F2 with 1 ≤ wt(a) ≤ k,
z = HBCH a ̸= 0, so |Ex∼D [(−1)⟨a,x⟩ ]| = |Ee∼E [(−1)⟨z,e⟩ ]| ≤ 13/42. Defining GViola (m, k) with
R = D × D (|R| = M 2 = O(k 2 log2 m)) and column (x, y) equal to x ⊕ y ∈ Fm
2 , Lemma 6.1
17
yields bias ≤ 12 + 13
=
<
1
on
every
nonzero
homogeneous
quadratic
form
f
supported on
42
21
T
any k-subset S ⊆ L. Hence {offdiag(wu wu ) : u ∈ R} spans Sym0 (k, F2 ), and Lemma 2.4 gives
left-k-vertex-minor universality.

6.2

Exact Cut-Rank Barrier for Additive D1 + D2 Graphs

Theorem 6.4 (Cut-rank barrier for additive bipartite graphs). Let G = (L ⊔ R, E) be any
bipartite graph with R = D1 × D2 (|D1 |, |D2 | ≥ 2) whose column indexed by (x, y) ∈ D1 × D2
is x ⊕ y ∈ FL
2 . Then for every 2 × 2 rectangle T = {(x1 , y1 ), (x1 , y2 ), (x2 , y1 ), (x2 , y2 )} ⊆ R with
x1 =
̸ x2 and y1 ̸= y2 , the four columns sum to 0 over F2 and cutrkG (T ) ≤ 3. Consequently, G is
not k-vertex-minor universal for any k ≥ 8.
Proof. In every coordinate i ∈ L,
(x1 )i ⊕ (y1 )i ⊕ (x1 )i ⊕ (y2 )i ⊕ (x2 )i ⊕ (y1 )i ⊕ (x2 )i ⊕ (y2 )i = 0

(mod 2)

(formalized for all m in OvoidVMU.additive_rectangle_zero_sum). Since T ⊆ R is an independent set, AG [T, V \ T ] is supported on T × L and has rank at most 3. For any k ≥ 8, pick a
k-subset S ⊇ T and a target graph H on S containing a 4-edge matching between T and S \ T ;
then cutrkH (T ) = 4 > 3 ≥ cutrkG (T ), contradicting cut-rank monotonicity under vertex-minors
[16].

13


7

Finite Quadratic Frontier: Bipartite Paley Evidence and Open
Target

Theorem 3.1 reduces the remaining deterministic O(k 2 ) problem (QIQCOP op_4154bf4cbe0d288e)
×N
to exhibiting a single explicit deterministic matrix M ∈ FN
with N = O(k 2 ) that simultaneously
2
satisfies Conditions (A) and (B). A natural candidate is the bipartite Paley graph B(Pp ) for primes
p ≡ 1 (mod 4), with |L| = |R| = p (total 2p vertices) and biadjacency matrix Mij = 1[i−j ∈ QRp ].
(Note that for small fixed k = 3, graphs outside the bipartite-pivoting framework such as G3 on
40 vertices are already 3-VMU; the purpose of the finite certifications below is concrete evidence
that Paley matrices satisfy Condition (A) at p = Θ(k 2 ).)
Proposition 7.1 (Weil bound for Condition (B) and exact finite certifications).
1. For every prime p ≡ 1 (mod 4) and integer k ≥ 2 with p > k 2 + 4k (more generally, whenever
√
p − (k − 1) p > 3k), the bipartite Paley matrix M satisfies Condition (B) of Theorem 3.1
unconditionally by Weil’s character-sum bound.
2. By exhaustive orbit-reduced verification over all pairs (i1 , i2 ) with 0 < i1 < i2 < p and all 63
nonzero degree-≤ 2 Boolean polynomials g(w0 , w1 , w2 ) with g(0) = 0 (certificate C08), B(P29 )
(58 vertices, minimum hitting weight 4) and B(P37 ) (74 vertices, minimum hitting weight 6)
satisfy both Conditions (A) and (B) and are therefore certified full 3-vertex-minor universal by
Theorem 3.1, whereas B(P17 ) (34 vertices) fails Condition (A) with minimum hitting weight
2 < 4.
Proof. For (1), let T ⊆ Fp have size 1 ≤ t ≤ k and let χ be the Legendre
̸ j,
P symbol on Fp . For i =
M

Mij = (1 + χ(i − j))/2, so (−1)Mij = −χ(i − j). Hence for i ∈
/ T , (−1) j∈T ij = (−1)t χ( j∈T (i −
P
Q
j)), while the t terms with i ∈ T vanish in the full character sum i∈Fp χ( j∈T (i − j)) because
χ(0) = 0. Separating i ∈ T and i ∈
/ T gives

X

P

(−1)

Mij
j∈T

=

X

P

(−1)

Mij
j∈T

+ (−1)

t

i∈T

i∈Fp

X

χ

i∈Fp

by Weil’s theorem [21] applied to the square-free polynomial

Q



Y

√
(i − j) ≤ t + (t − 1) p

j∈T
j∈T (X − j) of degree t ≥ 1. Thus

Q

√
√
P
X
p − (t − 1) p − t
p − (k − 1) p − k
1
Mij 
j∈T


≥
wt
M·,j =
p−
(−1)
≥
,
2
2
2
j∈T
i∈F








X

p

√
which strictly exceeds k (and hence k − k2 ) whenever p − (k − 1) p > 3k. Moreover, p > k 2 + 4k
√
implies p − (k − 1) p > 3k for all k ≥ 2: the function x 7→ x2 − (k − 1)x is strictly increasing on
√
√
√
√
((k − 1)/2, ∞), so for p > k 2 + 4k we have p − (k − 1) p > (k 2 + 4k) − (k − 1) k 2 + 4k > 3k,
because (k 2 + k)2 − (k − 1)2 (k 2 + 4k) = 8k 2 − 4k > 0. For (2), because Mij = 1[i − j ∈ QRp ] is
circulant, translating any 3-subset {i0 , i1 , i2 } ⊂ Fp by −i0 permutes the columns cyclically and
preserves
the multiset of column evaluations of every Boolean polynomial g; hence checking all
p−1
orbit representatives {0, i1 , i2 } exhaustively certifies Condition (A) on all p3 triples, as
2
verified in C08_paley_exact_small_witnesses.json (and checked by literal synthesis in our test
suite).
Conjecture 7.2 (Quadratic Paley Condition (A) frontier). There exists an absolute constant
C > 0 such that for every k ≥ 2 and every prime p ≡ 1 (mod 4) with p ≥ Ck 2 , the bipartite
Paley matrix Mij = 1[i − j ∈ QRp ] satisfies Condition (A) of Theorem 3.1. By Theorem 3.1
and Proposition 7.1(1), this would immediately resolve QIQCOP op_4154bf4cbe0d288e with
deterministic size 2p = O(k 2 ).

14


8

Four-Layer Exact Verification and Formalization Scope

All computational claims and formalized lemmas in this paper are backed by a four-layer deterministic verification suite, with exact boundaries between Lean-checked theorems, prose proofs,
and Python certificates documented explicitly below:
1. Zero-float exact certificates (C01 through C10): The script verify_zero_float.py
acts as a deterministic certificate generator and self-check audited with AST=(0,0,0) (zero
float literals, zero float/complex calls, zero floating-point library imports; reproducibility is
independently confirmed by sha256sum -c SHA256SUMS after regeneration). It generates and
self-checks ten SHA-256-sealed certificates: exact ovoid geometry for q ∈ {2, 3, 4, 5, 7} (C01);
exact Schur-complement block-pivot algebra (C02); exhaustive 210/210 literal synthesis on
G2 (C03); sampled literal synthesis across all split types on G4 , G5 , G7 (C04); negative red
controls including 30/4060 zero-sum secant triples in G3 and additive cut-rank ≤ 3 (C05);
elementary rational consistency checks on the Viola bias constants and cited second-GS-tower
formulas (n = 2, . . . , 10; genus and rational-place counts cited from [13, 17]) plus an exhaustive
m = 15, k = 3 concrete left-3-VMU witness built from the 5 × 15 parity-check matrix of
the shortened extended Hamming [15, 10, 4] code and the [31, 5, 16] Simplex space (where
D is linear so D + D = D ∪ {0}, verifying the BCH pullback and spanning pipeline rather
than non-linear sum expansion) (C06); Table 1 exact counts against both full-k-VMU and
two-side baselines of [5] (C07); exhaustive orbit-reduced Paley B(P29 ), B(P37 ) certifications

plus the B(P17 ) boundary (C08); exhaustive 3-VMU certification of G4 across all 85
3 = 98,770
three-vertex subsets by literal bipartite pivoting followed by exact F2 rank-3 spanning of
Sym0 (3, F2 ), which implies all 790,160 labeled 3-vertex targets via Lemma 2.4 (C09); and
exhaustive 3-VMU certification of G3 (Remark 5.2) across all 40
3 = 9,880 triples, using
literal bipartite pivoting plus rank-3 spanning on the 9,850 non-zero-sum triples and literal
≤ 3-step commuting local complementations on O3 for all 30 × 8 = 240 labeled targets on the
30 zero-sum secant triples (C10).
2. Constructive synthesis and stabilizer-tableau tests: The suite test_suite.py passes
10/10 tests under pytest -v -W error, covering exhaustive certifications on G2 (210/210
cases), G3 (9,880/9,880 triples), and G4 (98,770/98,770 triples), sampled literal synthesis on
G4 , G5 , G7 and binary extension field G8 (585 vertices, k = 5), unsigned binary symplectic
stabilizer-tableau [IN | AG ] verification (tracking the binary symplectic subspace up to Pauli
signs) of local-Clifford graph-state equivalence on G2 and G4 , and negative red controls.
3. Pure-Init Lean 4.36.0 formalization (exact scope): The zero-Mathlib library OvoidVMU
compiles with zero warnings under lake build --wfail (0 sorry, 0 custom axioms), contains
31 theorem declarations in total (25 top-level audited theorems in AuditAxioms.lean, all
strictly within {propext, Quot.sound} with 0 Classical.choice, plus 6 internal auxiliary
lemmas), and is independently re-checked by leanchecker in fresh mode. Its exact coverage
is:
• GraphOps.lean (6 audited theorems): involution and non-adjacent commutativity of local
complementation, exact bipartite pivot adjacency formula, preservation of bipartiteness,
exact F2 Schur-complement rule (Lemma 2.3(1,2)), and commuting independent-set XOR
toggling (Lemma 2.4) for arbitrary finite n.
• OvoidBounds.lean (15 audited theorems): the scalar parity inequality 1[m odd] ≥ m(2 −
m) (scalar core of Lemma 4.3); pure integer arithmetic side-conditions used in Theorem 4.4
(Condition (B) weight bound, q + 1 > (k − 2) + k2 for k2 ≤ k, and singleton count); all-k
cubic-beats-quartic arithmetic dominance against full-k-VMU Bqpp (4qpp ≥ 7k 2 − 16) and
Gϕ (2qred ≥ 5k 2 − k − 10) both at baseline q = 2k − 2 (k ≥ 2, k ≥ 3) and for any Bertrand
prime power qov ≤ 4k − 4 (k ≥ 8 for both); quadric-membership and distinctness checks
for the hardcoded finite Q− (3, 2) and Q− (3, 3) tables; kernel-checked exhaustive 2-VMU of
15


G2 (210/210 cases via literal pivots and local complementations); and the single concrete
G3 zero-sum secant triple witness.
• ViolaAndObstruction.lean (4 audited theorems): elementary integer arithmetic helper
lemmas for the Viola bias identity and cited F64 bias constants, plus the all-m additive
rectangle zero-sum identity (core of Theorem 6.4).
No projective geometry is formalized in Lean beyond the finite q = 2, 3 tables. The overarching
linear-algebraic, geometric, and coding-theoretic theorems (Lemma 2.3(3), Theorem 3.1,
Lemma 4.2, Theorem 4.4, Theorem 5.1(2), Lemma 6.1, Theorem 6.2, and Proposition 7.1)
are proved mathematically in prose above and cross-checked on finite instances by Layers 1
and 2, rather than formalized in Lean.
4. Reproducible build and SHA-256 manifest: Every source file, certificate, Lean module,
and compiled PDF is sealed in SHA256SUMS.

References
[1] N. Alon, O. Goldreich, J. Håstad, and R. Peralta, Simple constructions of almost k-wise
independent random variables, Random Structures Algorithms 3 (1992), no. 3, 289-304.
[2] R. Ascoli, B. Frederickson, S. Frederickson, C. McFarland, and L. Post, Almost all graphs are
vertex-minor universal, arXiv:2602.09049 (2026).
[3] A. Bouchet, Graphic presentations of isotropic systems, J. Combin. Theory Ser. B 45 (1988),
58-76.
[4] S. Bravyi, A. Sharma, M. Szegedy, and R. de Wolf, Generating k EPR-pairs from an n-party
resource state, Quantum 8 (2024), 1348.
[5] M. Cautrès, N. Claudet, M. Mhalla, S. Perdrix, V. Savin, and S. Thomassé, Vertex-minor
universal graphs for generating entangled quantum subsystems, in Proc. 51st ICALP (2024),
LIPIcs 297, Article 36, doi:10.4230/LIPIcs.ICALP.2024.36; arXiv:2402.06260.
[6] T.-W. Chao and Z. Xu, Vertex-minor universality of a random graph, arXiv:2603.13600v3
(2026).
[7] N. Claudet, M. Mhalla, and S. Perdrix, Small k-pairable states, arXiv:2309.09956 (2023).
[8] A. Dahlberg and S. Wehner, Transforming graph states using single-qubit operations, Phil.
Trans. R. Soc. A 376 (2018), 20170325.
[9] P. Dembowski, Finite Geometries, Ergebnisse der Mathematik und ihrer Grenzgebiete 44,
Springer-Verlag, Berlin (1968).
[10] A. G. D’yachkov and V. V. Rykov, Bounds on the length of disjunctive codes, Problemy
Peredachi Informatsii 18 (1982), no. 3, 7-13.
[11] P. Erdős, P. Frankl, and Z. Füredi, Families of finite sets in which no set is covered by the
union of r others, Israel J. Math. 51 (1985), 79-89.
[12] Z. Füredi, On r-cover-free families, J. Combin. Theory Ser. A 73 (1996), no. 1, 172-173.
[13] A. Garcia and H. Stichtenoth, On the asymptotic behaviour of some towers of function fields
over finite fields, J. Number Theory 61 (1996), no. 2, 248-273.
[14] M. Hein, W. Dür, J. Eisert, R. Raussendorf, M. Van den Nest, and H.-J. Briegel, Entanglement
in graph states and its applications, in Quantum Computers, Algorithms and Chaos, IOS
Press (2006), pp. 115-218.
16


[15] J. Naor and M. Naor, Small-bias probability spaces: efficient constructions and applications,
SIAM J. Comput. 22 (1993), no. 4, 838-856.
[16] S. Oum, Rank-width and vertex-minors, J. Combin. Theory Ser. B 95 (2005), 79-100.
[17] K. W. Shum, I. Aleshnikov, P. V. Kumar, H. Stichtenoth, and V. Deolalikar, A low-complexity
algorithm for the construction of algebraic-geometric codes better than the Gilbert-Varshamov
bound, IEEE Trans. Inform. Theory 47 (2001), no. 6, 2225-2241.
[18] D. R. Stinson and R. Wei, Generalized cover-free families, Discrete Math. 279 (2004), no. 1-3,
463-477.
[19] D. R. Stinson, R. Wei, and L. Zhu, Some new bounds for cover-free families, J. Combin.
Theory Ser. A 90 (2000), no. 1, 224-234.
[20] E. Viola, The sum of d small-bias generators fools polynomials of degree d, Comput. Complexity 18 (2009), 209-217.
[21] A. Weil, Sur les courbes algébriques et les variétés qui s’en déduisent, Actualités Sci. Ind.
1041, Hermann, Paris (1948).

17
