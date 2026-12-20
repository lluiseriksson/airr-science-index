# Slow mixing of the Balanced Up Down walk

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-34BRD46CGN92KS8H/](https://airr.science/papers/ARR-2026-34BRD46CGN92KS8H/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-34BRD46CGN92KS8H/ARR-2026-34BRD46CGN92KS8H-v1.pdf](https://airr.science/papers/ARR-2026-34BRD46CGN92KS8H/ARR-2026-34BRD46CGN92KS8H-v1.pdf)
- **AIRR Identifier:** `ARR-2026-34BRD46CGN92KS8H` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave100v2
- **AIRR-RATING-1.4 Screening:** 7.55/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202634brd46cgn92ks8h.v1](https://n2t.net/ark:/77985/a1arr202634brd46cgn92ks8h.v1)

## How to Cite

> Lluis Eriksson (2026). Slow mixing of the Balanced Up Down walk. AIRR.SCIENCE, ARR-2026-34BRD46CGN92KS8H (v1). https://airr.science/papers/ARR-2026-34BRD46CGN92KS8H/

```bibtex
@article{arr_2026_34brd46cgn92ks8h,
  author  = {Lluis Eriksson},
  title   = {{Slow mixing of the Balanced Up Down walk}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-34BRD46CGN92KS8H (v1)},
  url     = {https://airr.science/papers/ARR-2026-34BRD46CGN92KS8H/},
}
```

## Abstract

1pt. A walk on spanning trees that admit a balanced cut can take exponential time to mix even when any two states are only linearly many moves apart. We construct simple grid graphs with two districts and compute the exponential rate for every population tolerance. The graphs are unions of strips of unit squares of width two. They are outerplanar and so have treewidth at most two. We make no claim for rectangular grids. The same lower rate holds for every sampler on these trees with uniform stationary law that changes a sublinear number of edges per step. The proof compares mixing to a weighted graph of partitions. Each edge weight counts spanning forests in the common refinement and can be found by determinants.

## Full Text

AIRR.SCIENCE · ARR-2026-34BRD46CGN92KS8H v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

MARKOV CHAINS

Slow mixing of the Balanced Up Down walk
Lluis Eriksson

18 December 2026, second version

Abstract. A walk on spanning trees that admit a balanced cut can take exponential time to
mix even when any two states are only linearly many moves apart. We construct simple grid
graphs with two districts and compute the exponential rate for every population tolerance.
The graphs are unions of strips of unit squares of width two. They are outerplanar and so have
treewidth at most two. We make no claim for rectangular grids. The same lower rate holds
for every sampler on these trees with uniform stationary law that changes a sublinear number
of edges per step. The proof compares mixing to a weighted graph of partitions. Each edge
weight counts spanning forests in the common refinement and can be found by determinants.

1 An ergodic walk with exponential mixing time
Problem 1.6 of the AIM problem list on sampling connected balanced graph partitions is
attributed to Gregory Herschlag and carries the workshop heading #34 [1]. It considers the
up and down walk on spanning trees restricted to trees that are splittable into k parts, and
asks: “Is this Markov chain ergodic, and if so, does it mix rapidly?” Akitaya and coauthors
[2] named this chain the Balanced Up Down (BUD) walk. Their Theorem 4.2 reads: “For any
n, a, b ∈ N such that a + b = n, if G is a simple grid graph with n vertices, then the BUD walk
is irreducible on B2a,b ( G ) and has diameter O(n).” Their Lemma 4.14 shows that irreducibility
can fail on other induced grid graphs. No mixing time bound is proved in [2]. Its Section 1.4
states that such bounds are not yet available and reports empirical evidence only.
We answer the mixing question negatively inside the class of that theorem. Our graphs
are simple grid graphs, there are two districts, and at exact balance the state space is B2a,b ( G )
with a = b = n/2. Section 2 checks, against the wording of [2], that the chain and the class
of graphs are the same. For positive tolerance [2] has no irreducibility theorem covering our
graphs, and we prove ergodicity directly. All proofs below are self contained apart from one
cited eigenvalue bound for matroid basis walks, whose statement is quoted in Section 4.
Give every vertex population one. On a graph with n = 2h vertices, accept a spanning tree if
deleting some edge leaves two sizes in [h − b, h + b], where 0 ≤ b < h is an integer. From an
accepted tree add a uniformly chosen missing edge. Delete a uniformly chosen edge of the
resulting cycle among those giving an accepted tree, including the option to undo the addition.
This is the walk of [2, Definition 2.2] with k = 2, unit populations and their tolerance parameter
ε = 2b, as verified
√in Section 2. We use the worst starting state and total variation threshold
1/4. Set λ = 2 + 3 and x+ = max( x, 0).
Theorem 1. For every pair of positive integers L, M, the induced grid GL,M in Section 2 has n =

6L + 12M + 16 vertices. For every b as above the walk is ergodic, has diameter O(n) and satisfies
log tmix = min{ L, (2M + 2 − b)+ } log λ + O(log n).
The same estimate holds for the relaxation time. The errors are uniform.
For example, set L = 2M + 2. Then n = 12L + 4. At exact balance the limit of n−1 log tmix
1


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

√
is log(2 + 3)/12. Each unit of permitted imbalance subtracts one unit from the exponent
until b = L, where polynomial mixing holds. More generally, along any sequence in this family
mixing is polynomial precisely when the displayed minimum is O(log n).
For this illustration take L = 2M at exact balance, slightly below the
choice L = 2M + 2 that optimizes the rate in the previous paragraph. Then the two districts
must run side by side down at least one of three narrow strips, by the first part of Lemma 5
with t > 2L. Almost all rungs there are missing from the tree. For L = 2M + 2 a label can avoid
a full strip, but only by separating at least 2L − 2 rungs on two strips, which costs as much
as the passage between strips. A single move can redraw both districts, yet changing strips
requires extra missing rungs. We measure this loss by tracking edges separated by either of
two partitions. This also gives a polynomial time comparison for arbitrary fixed numbers of
districts on plane graphs with a simple outer boundary containing all vertices.

Why the walk is slow.

2 Three arms with a fork at each end
Start with the four vertices of a unit square. Attach strips of L pairs of vertices facing left, right
and up. Each strip continues into a new unit square, called a fork. At the left fork attach two
strips of M pairs facing left and down, at the right fork attach them facing right and down, and
at the upper fork attach them facing left and right. Call the three strips from the center to the
forks the necks and the six outer strips the twigs.
An attachment starts one lattice step beyond its supporting side. Each pair is a translate
of that side and consecutive pairs are one step apart. The two columns of the fork start one
step beyond the last neck pair, in the direction of travel. Include all grid edges between the
specified vertices. We call the edge within any strip pair a rung.
Explicitly, with 1 ≤ i ≤ L, 1 ≤ m ≤ M and j ∈ {0, 1}, the vertex set consists of the following
lattice points. The central square is {0, 1}2 . The necks are (−i, j), (1 + i, j) and ( j, 1 + i ). The
forks are the points with first coordinate − L − 1 or − L − 2 and second coordinate j, their
mirror images with first coordinate L + 2 or L + 3, and the points ( j, L + 2), ( j, L + 3). The
left twigs are (− L − 2 − m, j) and (− L − 1 − j, −m). The right twigs are ( L + 3 + m, j) and
( L + 2 + j, −m). The upper twigs are (−m, L + 2 + j) and (1 + m, L + 2 + j).

twig

fork

neck

Figure 1. The graph G5,3 . Dark squares mark the four junctions. The fifteen highlighted rungs belong to
the three necks.

The nine strips are disjoint and the four squares account for sixteen further vertices. For
L, M ≥ 1 no unintended edges occur. Indeed the two downward twigs lie outside the horizontal
span of both horizontal necks, and the upper twigs lie L + 1 ≥ 2 steps above the top row of the
2


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

horizontal arms. At a corner of a junction the first pairs on consecutive sides are diagonally
separated. The graph is built by adjoining unit cells along exposed edges, each cell adding two
new vertices. Its perimeter is a simple cycle through every vertex, with all remaining edges
inside. Every edge of the graph is a side of one of its unit cells, and no lattice point lies strictly
inside the perimeter. It is thus a simple grid graph in the sense of [2, Definition 4.1], quoted at
the end of this section.
Number the perimeter v0 , v1 , . . . , vn−1 in cyclic order, starting at v0 = (0, 0) and proceeding
first to v1 = (−1, 0). An interval [s, s + q) means {vs , . . . , vs+q−1 } with indices modulo n.
The three arms are not isomorphic. At the left and right forks the two twigs meet at a right
angle, while the upper fork carries two opposite twigs. No argument below uses a symmetry
between arms. We only use that each arm occupies a block of consecutive perimeter vertices
with the structure described in Section 6.
In any connected bipartition each side is an interval of the perimeter.
Otherwise four vertices alternate between the two sides, and paths connecting the two pairs
would intersect by planarity. Conversely, cutting the perimeter at any two edges gives
connected sides. We retain all such partitions meeting the size bounds. There are at most (n2 ) of
them.
Interval partitions.

For a fixed partition the trees that realize it are connected by exchanges within each side
and exchanges of the link between sides. In particular one can reach a perimeter path missing
either cut edge in at most n − 1 moves, by inserting target edges and deleting unwanted cycle
edges. Any two such perimeter paths differ by at most one exchange. This proves the diameter
assertion even with slack in the balance constraint. The walk can stay put at every state, and
the perimeter paths alone already supply n distinct accepted trees.
We compare with the wording of [2], version 1 of 12
February 2026. Definition 2.1 there accepts a spanning tree T when some k − 1 of its edges can
be removed so that every component has population in the range


ε p( G )
ε
p( G )
− ,
+
,
k
2
k
2

Agreement with the cited definitions.

and writes Bkε ( G ) for the set of such trees. Definition 2.2 gives the step from T ∈ Bkε ( G ) in two
parts: “Add to T a uniform random edge from E( G ) \ E( T ), which creates a unique cycle C”
and then “Remove an edge from C, uniformly at random from the set of edges whose removal
would yield a tree T ′ ∈ Bkε ( G ).” The text after that definition notes that the newly added
edge may be the one removed. With unit populations, k = 2 and p( G ) = n = 2h, the range
is [h − ε/2, h + ε/2]. Sizes are integers, so for ε = 2b this is exactly our acceptance rule, and
our walk is their walk on B22b ( G ). For b = 0 the state space is B2h,h ( G ) in the notation of their
Theorem 4.2. Proposition 2.3 there states: “The uniform distribution on Bkε ( G ) is a stationary
distribution for the BUD walk.” We reprove this in Section 4.
Definition 4.1 there reads: “A subgraph G of the infinite square lattice Z2 is called a simple
grid graph if G is comprised of all the vertices and edges that are on and interior to a simple
closed loop α in Z2 .” For GL,M take α to be the perimeter. It is a simple closed lattice loop
through all n vertices. The region it bounds is the union of the n/2 − 1 unit cells, so it contains
no further lattice point, and the lattice edges inside it are exactly the remaining edges of GL,M .
That the perimeter is a single cycle through all vertices and that every edge lies on a unit cell is
also checked by machine for every graph used in Section 9. Quotations are verbatim. Where
the sources hyphenate a compound term we paraphrase instead of quoting.

3


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

3 Counting transitions by contraction
Let G be any connected simple graph on n vertices with at least one cycle. Fix a nonempty
family P of r allowed partitions into k nonempty connected sets. For P ∈ P , the fiber Ω P
consists of trees inducing a tree on each part. Equivalently, the tree can realize P by deleting
S
k − 1 links. Write Ω = P Ω P . A tree has unit weight regardless of how many partitions it
realizes. Use the same addition and deletion rule with membership in Ω as the acceptance test.
This chain with an arbitrary family P is our own generalization and does not appear in [2].
When P consists of all partitions into k connected parts within a population tolerance, Ω is the
set Bkε ( G ) and the chain is the BUD walk for k districts. Theorem 1 only uses k = 2.
Write τ for the spanning tree count, with τ = 1 on a singleton. Quotients discard loops and
keep parallel edges distinct. The internal trees and the tree connecting the parts can be chosen
independently, giving
w P = |Ω P | = τ ( G/P) ∏ τ ( G [ A]).
(1)
A∈ P

The same decomposition into a spanning tree of each district and a spanning tree of the quotient
is used at exact balance in the paragraph before [2, Lemma 3.3] and in its proof. To compare
two different partitions P, Q, let C be the collection of connected components induced by the
nonempty intersections A ∩ B, A ∈ P, B ∈ Q. A contact is a pair ( T, U ) ∈ Ω P × ΩQ with
| T \ U | ≤ 1. Equality of the trees is allowed.
Lemma 2. A contact exists precisely when the quotient G/C has a contact for the induced partitions.

A contact requires |C| ≤ 2k. When there is one, put cPQ = ∏C∈C τ ( G [C ]). When there is none, put
cPQ = 0. There are at least cPQ contacts with distinct first coordinates and distinct second coordinates,
and at most n12k cPQ contacts in all.
Proof. Prescribe a spanning tree inside each C. Force their edges one at a time into both

members of a contact. For an edge a still to be forced, the two paths between its endpoints are
internal to the respective parts. If only one tree lacks a, add it there and delete the unique edge
of that tree absent from the other. The result is a common tree. If both lack a and their paths
share an edge outside the already forced forest, add a and remove that shared edge in both
trees.
There is one more case. The common path edges might all be forced, even when the paths
have some edges in common. Neither path can consist entirely of forced edges, since these
would form a cycle with a in the prescribed forest. If one path lay entirely in the other tree it
would also be the other path, by uniqueness. Thus each path contains the unique edge of its
own tree absent from the other tree. Replace those two edges by a. The trees now coincide. In
every case the deleted edges were internal to the respective parts, and no forced edge was lost.
We may now contract the prescribed forest. Conversely, lift any quotient contact using the
same internal trees on both sides. Varying these trees gives the claimed collection of distinct
pairs.
For the upper bound keep only the common edges internal to both partitions. The resulting
forest has at least n − 2 − 2(k − 1) = n − 2k edges and lies inside the members of C . This proves
the size restriction. Extend this forest to a spanning tree in each member. From the extension
we can recover both trees by recording three sets of at most 2k edges each, namely the extension
edges to discard and the edges to restore in each tree. Each set has at most (| E( G )| + 1)2k ≤ n4k
possible encodings by padding an ordered list. This proves the bound.

4


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

Recall that cPQ = 0 in the absence of a contact. Form a graph on P
with an edge of weight cPQ whenever that weight is positive. Each fiber is connected under
exchanges by (1), so this graph is connected exactly when the walk is irreducible. A positive
holding probability ensures aperiodicity. These statements also cover overlapping fibers. For
fixed k the test in Lemma 2 takes polynomial time per pair, since we can enumerate quotient
trees on at most 2k vertices. The counts in the weights are Laplacian cofactors.
From contacts to paths.

For a connected partition graph define

B = max {1} ∪

d( P, Q) = max min ce ,
γ:P→ Q e∈γ


min(w P , wQ )
: P ̸= Q
d( P, Q)


.

(2)

Paths need only be simple. The quantity d is the largest threshold at which the pair stays
connected when weaker edges are discarded.
Theorem 3. If |Ω| ≥ 2 and the partition graph is connected, the relaxation time of the walk satisfies

B
4r2 n12k

≤ trel ≤ 20n4 r3 B.

Also tmix ≥ B/(16r2 n12k ) and tmix = O(n2 trel ). Hence for fixed k and polynomially many listed
partitions one can determine both times within polynomial factors in polynomial time.
The weights w P can sum to more than |Ω|. A Markov chain on labels
obtained by choosing a cut of the current tree could have a different stationary law. We work
throughout on Ω itself. The partition graph will only supply paths for the upper estimate and
cuts for the lower one.

The role of overlap.

For a plane graph with a simple outer boundary containing all vertices,
the listing requirement is automatic for fixed k whenever admissibility can be checked in
polynomial time. Read the part names along the boundary, starting at any vertex and
suppressing consecutive repetitions. The word has no alternating subsequence A, B, A, B
with distinct names, by the path intersection argument in Section 2. Its length is at most 2k − 1.
Finding the labels.

Indeed, split at occurrences of the first letter. The nonempty intervening and final words
have disjoint alphabets by the forbidden alternation. If the letter occurs j times there are at
least j − 1 such words. Induction bounds the length by j + 2(k − 1) − ( j − 1). Enumerating
the words and their run lengths therefore suffices. Together with contraction, this decides
ergodicity and, in the ergodic case, gives the bounds above without listing individual trees.

4 Proof of the comparison theorem
Let K denote the transition matrix and N = |Ω|. Each tree is contained in the same s =
| E( G )| − n + 1 sets D obtained by adding one edge. Given D the next tree is uniform among
its m D accepted subtrees. Thus
K ( T, U ) =

1
1
,
∑
s D ⊃ T ∪U m D

where the sum runs over all such augmented sets. This proves symmetry and positive
semidefiniteness by a sum of rank one matrices. In particular the stationary law is uniform, as
also seen in [2, Proposition 2.3]. Every exchange within Ω has probability at least n−3 . For real

5


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

f on Ω write E for the sum of ( f ( T ) − f (U ))2 over unordered neighboring pairs. The Dirichlet
form satisfies
1
E
E( f, f ) =
∑ K(T, U )( f (T ) − f (U ))2 ≥ Nn3 .
2N T,U
Thus trel , the reciprocal of the spectral gap, is the supremum of Var( f )/E ( f , f ) over nonconstant
f for uniform variance.
Write a P for the mean on Ω P and VP for the sum of squared deviations from
that mean. We have
VP ≤ nE.
(3)
Upper bound.

Indeed, by (1) the fiber is the set of bases of a direct sum of graphic matroids of total rank n − 1.
The disjoint ground sets are the internal edges of the individual parts and the remaining edges
viewed in the quotient. The quotient is a multigraph, and graphic matroids of multigraphs and
direct sums of matroids are matroids.
The input from [3] is the following. For a probability distribution µ on subsets of a finite set,
the chain Mµ of [3, Section 1] moves from τ in the support by dropping a uniformly random
element i ∈ τ and then choosing a set σ ⊃ τ \ {i } in the support with probability proportional
to µ(σ). Theorem 1.1 of [3], in version 3, assumes that µ is homogeneous of degree d and
strongly log concave, lets X (k ) be the collection of subsets of size k contained in some element
of the support, and concludes that for every 0 ≤ k ≤ d − 1 the transition matrix “Pµ has at
most | X (k)| ≤ (nk) eigenvalues of value > 1 − k+d 1 . In particular, Mµ has spectral gap at least
1/d” before turning to mixing times. In this quotation k and τ are the symbols of [3] and are
unrelated to our number of districts and tree count. Section 1.1 of [3] records that the uniform
distribution on the bases of any matroid of rank r is homogeneous of degree r and strongly log
concave, a result of Anari, Oveis Gharan and Vinzant building on Adiprasito, Huh and Katz.
We use only the case k = 0 for the uniform distribution µ on Ω P , where d = n − 1 and
| X (0)| = 1. The chain Mµ is reversible with respect to µ, so its eigenvalues are real. All of them
except the single eigenvalue one are at most 1 − 1/(n − 1). By the variational characterization
of the second eigenvalue,
1
VP
≤ ( n − 1) ·
Mµ ( T, U ) ( f ( T ) − f (U ))2 .
wP
2w P T,U∑
∈Ω
P

A pair T ̸= U with Mµ ( T, U ) > 0 satisfies | T \ U | = 1 and U ∈ Ω, so it is a neighboring pair of
our walk. Each such unordered pair appears twice in the sum with Mµ ( T, U ) ≤ 1. Hence the
right side is at most (n − 1) E/w P , which gives (3). For singleton fibers (3) is immediate.
Sum the elementary bound on ( a P − aQ )2 obtained by inserting f ( T ), f (U ) between the
means over the distinct pairs of Lemma 2. Each endpoint on a given side occurs at most once.
An unordered edge occurs at most twice. Hence
cPQ ( a P − aQ )2 ≤ 3(VP + 2E + VQ ) ≤ 9nE.
Choose R maximizing w R . A path from P to R in (2) has length at most r and each edge has
weight at least w P /B. Cauchy’s inequality applied to the telescoping differences along this
path gives
w P ( a P − a R )2 ≤ w P r ∑ ( aU − aV )2 ≤ 9nr2 BE.
UV ∈γ

Consequently

N Var( f ) ≤ ∑ ∑ ( f ( T ) − a R )2 ≤ (rn + 9nr3 B) E.
P T ∈Ω P

6


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

This implies
the claimed upper bound. The spectral theorem gives total variation at time u at
√
most N exp(−u/trel )/2 from any start, by contraction on mean zero functions and Cauchy’s
inequality. Since N ≤ 2|E(G)| , the mixing bound follows.
Write A = n12k . We may take B > 2r2 A, since otherwise the lower bounds
follow from trel , tmix ≥ 1. Choose a maximizing pair P, Q, let w = min(w P , wQ ) and d =
d( P, Q) = w/B. In the graph keeping only weights strictly greater than d, take the component
of P. Let S be the union of its fibers. Then |S| ≥ w. Also |ΩQ ∩ S| ≤ rAd by counting contacts
with equal trees. It follows that |Sc | ≥ w/2. For a transition across the cut choose a label in the
component for the first tree. Every label for the second tree is outside it. Thus the two labels
have contact weight at most d. Thus the stationary flow satisfies
Lower bound.

F=

r2 Ad
1
K
(
T,
U
)
≤
.
∑
N T ∈S,U
N
∈
/S

(4)

The indicator of S has variance |S||Sc |/N 2 ≥ w/(4N ) and Dirichlet form F. This gives
trel ≥ w/(4NF ).
For mixing, start from stationarity conditioned on the smaller side of the cut. In u steps the
probability of exit is at most uF divided by the stationary mass of that side, by a union bound
in stationarity. Stationary flows in the two directions agree. For u < w/(16NF ) the probability
of exit is less than 1/4. The distance from stationarity exceeds 1/4, so some single start also
has this property. This proves Theorem 3.
□

5 From tree counts to separated rungs
On our grid every pair of labels P, Q has a contact. Indeed, let the perimeter path T omit one of
the two perimeter edges cut by P and let U omit one of those cut by Q. Then T ∈ Ω P , U ∈ ΩQ
and | T \ U | ≤ 1. Consequently cPQ equals the product ∏C∈C τ ( G [C ]) of Lemma 2 for every
pair of labels, and the partition graph is complete. Set R = 3L + 6M. Write D ( P) for the set
of strip rungs with endpoints in different parts, s( P) = | D ( P)| and s( P, Q) = | D ( P) ∪ D ( Q)|.
The fork and central squares supply no rungs to R.
Lemma 4. Uniformly in the dimensions, tolerance and labels,

logλ w P = R − s( P) + O(log n),
logλ cPQ = R − s( P, Q) + O(log n).
Proof. A ladder on j pairs has tree count u j and count v j of spanning forests with two

components separating the last pair. Starting from (u1 , v1 ) = (1, 1), adjoining a pair gives
u j+1 = 3u j + v j ,

v j+1 = 2u j + v j .

From a tree take two of the three new edges for a tree, or just one of the two rails for a separating
forest. From a separating forest take all three edges or both rails, respectively. No other old
component could reach the new pair. Eliminating v j gives u j+2 + u j = 4u j+1 with u1 = 1 and
u2 = 4. Consequently
λ j − λ− j
√ .
uj =
2 3
Color vertices by their part, or by the ordered pair of their parts when using two partitions.
Delete all edges joining different colors. The product of the tree counts of the resulting
7


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

components is precisely the quantity needed, with the extra link factor τ ( G/P) in (1) bounded
between one and | E( G )|.
The color changes at most four times along the perimeter. Cut each strip between consecutive
pairs whenever either rail changes color. Each of the resulting bounded number of pieces is
either a whole ladder or two paths of different colors. Isolate the sixteen junction vertices.
This removes only a bounded number of edges from the graph of like colors. The product of
tree counts before these removals lies between the product after them and a polynomial times
that product. Indeed, restoring an edge between components preserves the product. Within a
component the number of new trees is at most n times the old count, by extending the forest
left after deleting that edge and recording the extension edge. This argument works even when
two disconnected portions of the perimeter with the same color can be joined by an interior
edge. The total length of whole ladders is exactly R less the number of separated rungs. The
formula for u j proves the lemma.

6 The geometry of allowed cuts
In cyclic order each arm forms a block of 2a vertices, where
a = L + 2M + 2,

h = 3a + 2,

t = ( a − b)+ .

Between the blocks are three groups of central vertices of sizes 1, 1, 2. Each block starts with L
vertices along one rail, visits the fork and both twigs in 4M + 4 vertices, then returns along the
other rail. Call this middle portion the crown.
If t = 0, a whole arm together with all central vertices in the two adjacent groups has size
2a + 2 or 2a + 3, in the allowed range. It separates no rung. A route through this label from P
to Q uses union sizes at most max(s( P), s( Q)). Thus (2) and Lemma 4 give polynomial mixing.
In this range both cuts of some other label may occur in one arm.
Suppose henceforth that t > 0. Both parts have size at least 2a + 2 + t, so both occur outside
each fixed arm. Within an arm at most one perimeter cut can occur, as two would enclose a
part of size at most 2a. The two vertices of the jth neck pair occupy places j and 2a + 1 − j
within the block. The intervals between the endpoints are nested. Hence the pairs separated by
that cut form a prefix starting at the central square. Let pi denote its length on arm i and e the
total count of separated twig rungs. For a position p = ( p1 , p2 , p3 , e) put | p| = ∑i pi + e = s( P).
For two positions define
3

J ( p, q) = ∑ max( pi , qi ),

C ( p, q) = J ( p, q) + e p + eq .

i =1

Then J ( p, q) ≤ s( P, Q) ≤ C ( p, q). The upper estimate allows double counting even if separated
twig rungs coincide.
Lemma 5. The positions of the allowed labels have the following properties.

1. Either some pi = L, or at most two neck lengths are nonzero and ∑i pi ≥ t − 2.
2. For every i there is an anchor with just neck i full, both other lengths zero, and e ≤ 3.
3. If t ≤ 2L, for each pair of distinct arms i, j there is an integer t − 1 ≤ u ≤ t such that all positions
pi = x,

p j = y,

x + y = u,

with other entries zero occur. Call this sequence a bridge.
8

0 ≤ x, y ≤ L


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

Proof. Without a full neck every crown has one color, since any cut inside it would separate

all pairs on the neck. Two crowns have the same color. Their two arms contain at most ∑i pi
vertices of the other color, one per separated pair. Even counting the whole remaining arm and
all four central vertices for that color gives 2a + 2 + t ≤ 2a + 4 + ∑i pi . There are only two cuts.
To make an anchor on arm i, take a whole neighboring arm and both adjacent central groups,
containing c = 2 or 3 central vertices. Continue into arm i by a + 2 − c vertices to make size h.
After the first rail this uses 2M + 2 or 2M + 1 vertices of the crown. In either traversal direction
that crown is a word consisting of four fork vertices interleaved with two intact twig blocks
of size 2M each. The cut is within three vertices of a gap between the twig blocks, so at most
three twig pairs are split.
For a bridge take the third arm and both adjacent central groups. Extend into arms i, j by x, y
vertices along their rails. The required sum to attain h − b is u = a + 2 − b − c = t + 2 − c. This
lies in the claimed range, and each extension separates just its prefix of neck rungs.
rail on arm j

rail on arm i

L−x

x

whole arm and center groups

y

L−y

Figure 2. Part of the perimeter in order. The shaded interval between the two cuts has size
2a + c + x + y. Transferring one vertex between its ends preserves the size.

In Figure 1, a = 13 and h = 41. At exact balance the two largest partial prefixes
could together separate only eight rungs, fewer than t − 2 = 11. A full neck is unavoidable.
At tolerance b = 5 the bridge around the upper arm uses c = 2 and u = 8. One can move
through the three prefix pairs (5, 3), (4, 4), (3, 5). Consecutive pairs separate nine distinct rungs
in union. Switching between two full necks directly would separate at least ten. The next
lemma quantifies this difference for arbitrary dimensions.
Example.

7 The cost of switching arms
Put z = min( L, t), H = min(2L, t) and ∆ = H − z. Every position satisfies | p| ≥ z − 2 by
Lemma 5. We now estimate a minimum over paths of the maximum union size along the path.
Positions with the same entries may represent different labels.
Lemma 6. Any two labels of positions p, q have a route along which each union size is at most

max(| p|, |q|) + ∆ + 8.
If t > L, two anchors on distinct arms have sizes at most L + 3, yet every path between them has some
union size at least H − 2.
Proof. Choose one reference label per arm. When t > L use its anchor. When t ≤ L take the

end of any incident bridge with its entire sum on that arm. Thus the reference has only that
neck possibly nonzero, of length at most z, with at most three separated twig rungs.
The three references can reach each other with C at most H + 6. If t > 2L jump directly.
Otherwise use the bridge between the two arms, entering and leaving where the respective
length is min( L, u). Each such length is at least z − 1. Thus either connecting step costs at most
u + 1 + 3. Along the bridge successive positions have cost u + 1. For coincident positions the
same bounds allow a change of label.
9


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

From a label with a full neck go directly to its corresponding reference at cost at most | p| + 3.
Otherwise write its two possibly nonzero lengths as a1 , a2 < L, padding with zeros. Then
t ≤ a1 + a2 + 2 ≤ 2L. Take the bridge for those arms. There exist x, y on it with
max( a1 , x ) + max( a2 , y) ≤ a1 + a2 + 2.
Indeed if u ≤ a1 + a2 decrease the lengths to total u. Otherwise increase them to total u,
possible since u ≤ 2L. Enter here at cost at most | p| + 2 and proceed to a reference. Since
H + 6 ≤ | p| + ∆ + 8, joining the routes proves the first assertion.
For the converse, a path of union sizes strictly below H − 2 has a full neck at every position
by part one of Lemma 5. Consecutive positions must have the same unique full neck, since
two distinct full necks give J ≥ 2L. This cannot join the indicated anchors.
For clarity put m( P, Q) = minγ:P→Q maxUV ∈γ s(U, V ). By Lemma 4, logλ d( P, Q) = R −
m( P, Q) + O(log n). The errors remain uniform after taking extrema. Consequently
logλ

min(w P , wQ )
= m( P, Q) − max(| p|, |q|) + O(log n).
d( P, Q)

The difference is at most ∆ + 8 for every pair and at least ∆ − 5 for the two anchors when
t > L. Hence logλ B = ∆ + O(log n), using B ≥ 1 for ∆ = 0. Since ∆ = min( L, (2M + 2 − b)+ ),
Theorem 3 proves Theorem 1.

8 How far can a local sampler improve the rate?
The calculation also bounds chains with different proposal mechanisms. For two trees a change
of j edges means j deletions and j insertions.
Theorem 7. On any growing sequence of these grids with any allowed tolerances, let a Markov chain

on Ω have uniform stationary law and change at most j = o (n) edges in each step. Even without
reversibility,
log tmix ≥ ∆ log λ − o (n),
∆ = min( L, (2M + 2 − b)+ ).
Here a chain that fails to mix has infinite mixing time.
Proof. It suffices to treat t > L and H > 2. Consider the graph joining two labels when their
union size is strictly below H − 2. Take the component of one anchor and let S be the union of
its fibers. Another anchor lies outside this component by Lemma 6. Both anchor fibers have at
least λ R− L /nO(1) trees.

For a pair of labels on opposite sides, the number of pairs of realizing trees within j changes
is bounded above by
 !3
j +2 
| E( G )|
cPQ ∑
.
i
i =0
Indeed their common forest internal to both partitions has at least n − 1 − j − 2 edges. Extend in
the cell components as in Lemma 2, recording at most j + 2 edges in each of the three lists, now
as unordered sets. The parenthesis is exp(o (n)) by | E( G )| = O(n) and the elementary binomial
bound (mi) ≤ (em/i )i for i > 0. Summing over the polynomially many pairs, Lemma 4 bounds
the total by D = λ R− H exp(o (n)).
The count includes identical trees, so it bounds both the overlap of the second anchor fiber
with S and N times the stationary flow out of S. Write W for the smaller anchor mass. If
10


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

W > 2D, both sides have at least W/2 trees. The exit argument after (4) gives tmix ≥ W/(16D ).
That inequality also holds trivially for W ≤ 2D, proving the result.
As L + (2M + 2) = (n − 4)/6, the largest exponent in this
construction at b/n → β has limiting ratio ∆/n = (1/12 − β/2)+ . For 0 ≤ β < 1/6 choose L
within bounded rounding error of (n − 4)/12 − b/2, respecting parity. Thus an exponential
obstruction persists for any fixed relative deviation b/h below one third. This optimization
concerns the displayed family.
Optimizing the example.

The counting argument used only stationarity and a bound on
the number of replaced edges. In particular, changing the proposal probabilities, allowing
simultaneous exchanges, or choosing a direction of circulation cannot improve the linear term
in the logarithm under these assumptions. The argument even permits a stationary law π with
maxT π ( T )/ minT π ( T ) = exp(o (n)). Indeed, if W > 2D, divide the flow bound D maxT π ( T )
by the smaller stationary mass, at least (W/2) minT π ( T ). The extra factor contributes only
o (n) to the logarithm. When W ≤ 2D the same conclusion is trivial. This covers weights
proportional to the number of admissible cut edges of a tree, which is between one and n − 1.
Scope of the obstruction.

9 Checks, artifacts and scope
Nothing in this section is used in the proofs of Theorems 1, 3 and 7. It records finite
computations that test them, with enough detail to repeat each one. The bundle accompanying
this paper contains the Python files exact.py, contacts.py, verify.py and test_barrier.py,
the record certificate.json, and the Lean files Barrier.lean and Audit.lean. The Python
code uses integers and exact rationals only. Running python verify.py recomputes the record
and Appendix A and compares them with the stored files. The tests also compare the two
tables of this section with the record. Running pytest repeats the cross checks described below.
Exact values of B.

For the following examples the exact comparison parameter comes from
Laplacian cofactors and (2). Since every pair of labels has a contact, all capacities are products
of tree counts of cells. For k = 2 the factor τ ( G/P) in (1) is the number of edges between the
two sides. For b > 0 the fibers in (1) can overlap.
L

M

b

n

Labels

∆

B

1
1
3
4
6
8
12
16

1
1
1
2
3
4
6
8

0
1
0
0
0
0
0
0

34
34
46
64
88
112
160
208

17
51
23
32
44
56
80
104

1
1
3
4
6
8
12
16

1358/13
91
3258/7
20056/3
781581/7
379176056/209
1317254518872/2911
4350159222226136/40545

The labels are the intervals [s, s + q) of the perimeter numbering of Section 2 with h − b ≤ q ≤ h.
For q = h only 0 ≤ s < h is listed, as an interval and its complement give the same partition.
This explains the label counts h + nb.
Each entry is certified as follows. Let P0 be a heaviest label. For labels P, Q we have

11


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

d( P, Q) ≥ min(d( P, P0 ), d( Q, P0 )) by joining paths at P0 , so


wQ
min(w P , wQ )
wP
wP
≤ max
,
,
B = max 1, max
.
d( P, Q)
d( P, P0 ) d( Q, P0 )
P̸= P0 d ( P, P0 )
Appendix A lists, for every row, the label P0 , a label P attaining the maximum, the three factors
of w P in (1), a path from P to P0 with its step capacities, and the cells and tree counts of the
weakest step, whose capacity we call d. The path proves d( P, P0 ) ≥ d. The appendix also lists a
set S of labels containing P0 but not P such that no step leaving S has capacity above d. This
proves d( P, P0 ) ≤ d, hence w P /d( P, P0 ) = w P /d exactly. That no other label has a larger ratio
is a finite statement about at most 104 labels and 5356 capacities. The bundle confirms it by two
different algorithms. One finds widest paths into P0 . The other treats all pairs in (2) directly,
merging components in decreasing order of capacity. The tree counts are likewise computed
twice, by rational Schur complements and by fraction free integer elimination of a Laplacian
minor.
The denominators are explained by the ladder numbers of Lemma 4. For instance, in the last
row the four cells of the weakest step have tree counts u8 = 10864, u29 = 405452 , u9 = 40545
and one large factor. The entry B measures the loss in passing between fibers. Its polynomial
factors matter at these sizes, so the table is a reproducibility check and gives no estimate of the
leading prefactor in the mixing time.
Module contacts.py tests the existence statement and the lower
bound of Lemma 2 on all small graphs under the following protocol. The upper bound n12k cPQ
is not tested. For each n ∈ {2, 3, 4, 5} take all labeled simple graphs on n vertices and keep
the connected ones. For each graph and each k with 2 ≤ k ≤ n − 1, list every partition into k
connected parts and test every unordered pair of distinct partitions once. The values k = 1 and
k = n are omitted because each admits a single partition and so no pair.
Contacts on small graphs.

k=2

n

Graphs

Pairs

2
3
4
5

1
4
38
728

0
6
489
75740

6
276
20000

Total

771

76235

20282

k=3

k=4

No contact

213
45510

10230

0
0
0
260

45723

10230

260

All 260 pairs without a contact have n = 5 and k = 2. For every pair the code lists all contacts
by brute force over pairs of spanning trees and checks four things: the fiber sizes agree with (1),
a contact exists exactly when one exists containing a fixed spanning forest of the cells in both
trees, a contact forces |C| ≤ 2k, and the number of contacts is at least cPQ times the number
containing that fixed forest.
Function grid_check in exact.py tests Lemma 5 for 1 ≤ L ≤ 9,
1 ≤ M ≤ 5 and the six tolerances b ∈ {0, 1, 2M + 1, 2M + 2, L + 2M + 3, h − 1}, which are
distinct in every case. These are 270 parameter choices. Each uses all h + nb labels, in total
289530 interval partitions with 75531 distinct vectors of separated rung counts on the nine
strips. For each choice the code checks the prefix property when t > 0, the three parts of
Lemma 5, and that the least number of separated rungs lies between z − 2 and z + 3. It also
verifies for each graph that the perimeter is a single cycle through all vertices and that every
edge lies on a unit cell.
Geometry of the grids.

12


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

File Barrier.lean is checked by Lean 4.36.0 using only the core library that ships
with the compiler. No Mathlib or other package is involved. It contains 33 theorems and no
unproved placeholder, and Audit.lean reports that they depend on no axioms beyond the
three standard ones propext, Quot.sound and Classical.choice. The SHA256 digest of the
file is
Lean.

8c973de33bb25482829313daa9baa67102ad6da399fd9f883aa52a7d4a6ee323

The file is about natural numbers only. A position is a quadruple ( p1 , p2 , p3 , e). The structure
Barrier.Geometry takes the three parts of Lemma 5 as hypotheses on an arbitrary set of
admissible positions. Under these hypotheses the following are proved.
Theorem in namespace Barrier

Statement

routing
obstruction
height_difference
first_column, transfer
ladder_norm
neck_budget, bridge_budget
geometry_model

first assertion of Lemma 6, with cost C
second assertion of Lemma 6, cost J, one pair of arms
∆ = min( L, (2M + 2 − b)+ ) for t = ( a − b)+
u1 = 1 and u j+2 + u j = 4u j+1
(u j + v j )2 = 1 + 3u2j
the size inequalities in the proof of Lemma 5
the hypotheses are consistent for all L ≥ 1 and t

The remaining theorems are auxiliary steps. Theorem obstruction treats the anchors of the
first two arms, which is all that the proofs of Theorems 1 and 7 use. The scope is narrow and
should be read literally. The Lean file contains no graph, no spanning tree and no Markov
chain. It does not prove that the grid satisfies the hypotheses, which is Lemma 5, nor that
J ≤ s( P, Q) ≤ C. The model in geometry_model is abstract and says nothing about the grid.
Lemmas 2 and 4, Theorems 3 and 7, and the cited eigenvalue bound are not formalized.
The results of this paper are therefore not formally verified. Lean confirms only the integer
arithmetic of the routing argument, conditional on Lemma 5.
The question and the chain are due to [1] and [2] as described in Sections 1 and
2. We claim no priority for the chain, its stationary law, or irreducibility at exact balance. Gold
[4] studies a different process, the ReCom transition. Theorem 8 there constructs partitions into
three districts of planar square grid graphs containing a long ladder, from which the expected
number of steps for ReCom to leave the partition is exponential. That paper notes that ReCom
is therefore not rapidly mixing from such a start. The walk here always stays among splittable
trees and never rejects a whole proposal. The cost comes from the additional rungs that must be
absent when passing between different ways of splitting. Our lower bounds concern relaxation
or mixing after conditioning on acceptance. They give no slow mixing assertion for rectangular
grids.
Related work.

A Certificates for the table of Section 9
Notation is as in Section 9. Vertices are numbered along the perimeter from v0 = (0, 0) and
v1 = (−1, 0), and [s, s + q) denotes the side {vs , . . . , vs+q−1 } of a label, with indices modulo n.
The three factors of a weight are the number of edges between the two sides, the tree count
of the listed side and the tree count of its complement. The same data, together with the full
list of members of each cut S, are in certificate.json. This appendix is typeset by verify.py
from that record.
13


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

( L, M, b) = (1, 1, 0), n = 34. Heaviest label P0 = [0, 17) with w P0 = 5 · 3104 · 3104. Extremal label P =
[6, 23) with w P = 7 · 776 · 832, that is w P = 4519424. Path: [6, 23), [5, 22), [0, 17), with step capacities
43264, 49664. Weakest step: [6, 23) to [5, 22). Its cells and their tree counts are
{v0 , . . . , v4 } ∪ {v23 , . . . , v33 } with 208, {v5 } with 1, {v6 , . . . , v21 } with 208, {v22 } with 1. The product is
d = 43264. Cut: S has 9 of the 17 labels, namely those of size 17 with first index 0 to 2, 4 to 5, 12 to 13, 15
to 16. The largest capacity leaving S is 43264. Hence B = w P /d = 1358/13.
( L, M, b) = (1, 1, 1), n = 34. Heaviest label P0 = [0, 17) with w P0 = 5 · 3104 · 3104. Extremal label P =
[6, 22) with w P = 7 · 208 · 3104, that is w P = 4519424. Path: [6, 22), [0, 17), with step capacities 49664.
Weakest step: [6, 22) to [0, 17). Its cells and their tree counts are {v0 , . . . , v5 } with 4, {v6 , . . . , v16 } with 4,
{v17 , . . . , v21 } with 4, {v22 , . . . , v33 } with 776. The product is d = 49664. Cut: S has 15 of the 51 labels,
namely those of size 16 with first index 0 to 2, 16 to 20, 32 to 33 and those of size 17 with first index 0 to
2, 15 to 16. The largest capacity leaving S is 49664. Hence B = w P /d = 91.
( L, M, b) = (3, 1, 0), n = 46. Heaviest label P0 = [0, 23) with w P0 = 7 · 43232 · 43232. Extremal label
P = [7, 30) with w P = 9 · 11584 · 10808, that is w P = 1126798848. Path: [7, 30), [4, 27), [0, 23), with step
capacities 2420992, 9683968. Weakest step: [7, 30) to [4, 27). Its cells and their tree counts are
{v0 , . . . , v3 } ∪ {v30 , . . . , v45 } with 10808, {v4 , . . . , v6 } with 1, {v7 , . . . , v26 } with 224, {v27 , . . . , v29 } with
1. The product is d = 2420992. Cut: S has 9 of the 23 labels, namely those of size 23 with first index 0 to
4, 19 to 22. The largest capacity leaving S is 2420992. Hence B = w P /d = 3258/7.
( L, M, b) = (4, 2, 0), n = 64. Heaviest label P0 = [0, 32) with w P0 = 8 · 8420625 · 8420625. Extremal
label P = [10, 42) with w P = 10 · 2256300 · 2245500, that is w P = 50665216500000. Path: [10, 42), [0, 32),
with step capacities 7578562500. Weakest step: [10, 42) to [0, 32). Its cells and their tree counts are
{v0 , . . . , v9 } with 4, {v10 , . . . , v31 } with 225, {v32 , . . . , v41 } with 15, {v42 , . . . , v63 } with 561375. The
product is d = 7578562500. Cut: S has 11 of the 32 labels, namely those of size 32 with first index 0 to 5,
27 to 31. The largest capacity leaving S is 7578562500. Hence B = w P /d = 20056/3.
( L, M, b) = (6, 3, 0), n = 88. Heaviest label P0 = [0, 44) with w P0 = 10 · 6098265600 · 6098265600.
Extremal label P = [14, 58) with w P = 12 · 1634025344 · 1633464000, that is w P = 32029458894139392000.
Path: [14, 58), [0, 44), with step capacities 286862413824000. Weakest step: [14, 58) to [0, 44). Its cells and
their tree counts are {v0 , . . . , v13 } with 15, {v14 , . . . , v43 } with 3136, {v44 , . . . , v57 } with 56, {v58 , . . . , v87 }
with 108897600. The product is d = 286862413824000. Cut: S has 15 of the 44 labels, namely those of
size 44 with first index 0 to 7, 37 to 43. The largest capacity leaving S is 286862413824000. Hence
B = w P /d = 781581/7.
( L, M, b) = (8, 4, 0), n = 112. Heaviest label P0 = [0, 56) with w P0 = 12 · 4415226513599 ·
4415226513599. Extremal label P = [18, 74) with w P = 14 · 1183056378724 · 1183027199816, that is
w P = 19594230249248352867606976. Path: [18, 74), [0, 56), with step capacities 10800244523069003464.
Weakest step: [18, 74) to [0, 56). Its cells and their tree counts are {v0 , . . . , v17 } with 56, {v18 , . . . , v55 }
with 43681, {v56 , . . . , v73 } with 209, {v74 , . . . , v111 } with 21125485711. The product is
d = 10800244523069003464. Cut: S has 19 of the 56 labels, namely those of size 56 with first index 0 to 9,
47 to 55. The largest capacity leaving S is 10800244523069003464. Hence B = w P /d = 379176056/209.
( L, M, b) = (12, 6, 0), n = 160. Heaviest label P0 = [0, 80) with w P0 = 16 · 2314350598529907585 ·
2314350598529907585. Extremal label P = [26, 106) with w P = 18 · 620128373878574284 ·
620128295037213300, that is w P = 6922064721555356957701583911249989600. Path: [26, 106), [0, 80),
with step capacities 15297066827831219349820812300. Weakest step: [26, 106) to [0, 80). Its cells and
their tree counts are {v0 , . . . , v25 } with 780, {v26 , . . . , v79 } with 8473921, {v80 , . . . , v105 } with 2911,
{v106 , . . . , v159 } with 795036275688735. The product is d = 15297066827831219349820812300. Cut: S has
27 of the 80 labels, namely those of size 80 with first index 0 to 13, 67 to 79. The largest capacity leaving
S is 15297066827831219349820812300. Hence B = w P /d = 1317254518872/2911.
( L, M, b) = (16, 8, 0), n = 208. Heaviest label P0 = [0, 104) with w P0 = 20 ·
1213122420507880393059375 · 1213122420507880393059375. Extremal label P = [34, 138) with w P = 22 ·
325055172895175402165700 · 325055172682146074490000, that is
w P = 2324539037846653947093564566650264589505846000000. Path: [34, 138), [0, 104), with step
capacities 21665513944398155554127474658776250000. Weakest step: [34, 138) to [0, 104). Its cells and
14


Slow mixing of the Balanced Up Down walk

Lluis Eriksson

their tree counts are {v0 , . . . , v33 } with 10864, {v34 , . . . , v103 } with 1643897025, {v104 , . . . , v137 } with
40545, {v138 , . . . , v207 } with 29920395129063519375. The product is
d = 21665513944398155554127474658776250000. Cut: S has 35 of the 104 labels, namely those of size 104
with first index 0 to 17, 87 to 103. The largest capacity leaving S is
21665513944398155554127474658776250000. Hence B = w P /d = 4350159222226136/40545.

References
[1] G. Herschlag. Problem 1.6, listed under the heading #34, Cycle walk variant on splittable trees. In
the AIM Problem List Mathematical foundations of sampling connected balanced graph partitions, Section
1, Markov Chains. American Institute of Mathematics. aimpl.org/connectedbalanced/1, retrieved
18 December 2026.
[2] H. A. Akitaya, S. Cannon, G. Herschlag, G. Schoenbach, K. Tapp and J. Tucker Foltz. The Balanced
Up Down Walk. arXiv 2602.11993, version 1, 12 February 2026. We cite Definitions 2.1, 2.2 and 4.1,
Proposition 2.3, Lemmas 3.3 and 4.14, Theorem 4.2 and Section 1.4.
[3] N. Anari, K. Liu, S. Oveis Gharan and C. Vinzant. Log Concave Polynomials II. High Dimensional Walks
and an FPRAS for Counting Bases of a Matroid. arXiv 1811.01816, version 3. We cite Theorem 1.1 and
Section 1.1.
[4] M. Gold. Adversarial Configurations for the ReCom Transition Function. arXiv 2606.01333, version 1, 31
May 2026. We cite Theorem 8.

15
