# Polynomial stability in dense hosts and the cost of internal stars

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2NTFR4XHEX82CSBA/](https://airr.science/papers/ARR-2026-2NTFR4XHEX82CSBA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2NTFR4XHEX82CSBA/ARR-2026-2NTFR4XHEX82CSBA-v1.pdf](https://airr.science/papers/ARR-2026-2NTFR4XHEX82CSBA/ARR-2026-2NTFR4XHEX82CSBA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2NTFR4XHEX82CSBA` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, astraw244
- **AIRR-RATING-1.4 Screening:** 7.70/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262ntfr4xhex82csba.v1](https://n2t.net/ark:/77985/a1arr20262ntfr4xhex82csba.v1)

## How to Cite

> Lluis Eriksson (2026). Polynomial stability in dense hosts and the cost of internal stars. AIRR.SCIENCE, ARR-2026-2NTFR4XHEX82CSBA (v1). https://airr.science/papers/ARR-2026-2NTFR4XHEX82CSBA/

```bibtex
@article{arr_2026_2ntfr4xhex82csba,
  author  = {Lluis Eriksson},
  title   = {{Polynomial stability in dense hosts and the cost of internal stars}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2NTFR4XHEX82CSBA (v1)},
  url     = {https://airr.science/papers/ARR-2026-2NTFR4XHEX82CSBA/},
}
```

## Abstract

Alon and Shikhelman asked whether a polynomial saving is possible in the number of edge deletions needed to make a copy maximizer multipartite. We prove a bound of order (n,H), the extremal number of the decomposition family of the forbidden graph H. It holds for every complete multipartite graph being counted, with a host density threshold independent of the order of H. We also control missing host edges and the cost of a deficit in the objective. For cliques the deletion bound is sharp in every admissible host. For balanced blowups using all available parts, a higher degree moment governs the excess over the best host cut. In particular, for C_4 and forbidden K_3,3,3 the excess has order n^10/3, while every maximizer requires order n^5/3 deletions.

## Full Text

AIRR.SCIENCE · ARR-2026-2NTFR4XHEX82CSBA v1 [Mathematics] 20 Dec 2026

Polynomial stability in dense hosts
and the cost of internal stars
Lluis Eriksson
Private manuscript

19 December 2026

Abstract
Alon and Shikhelman asked whether a polynomial saving is possible in the number of
edge deletions needed to make a copy maximizer multipartite. We prove a bound of order
biex(n, H), the extremal number of the decomposition family of the forbidden graph H. It
holds for every complete multipartite graph being counted, with a host density threshold
independent of the order of H. We also control missing host edges and the cost of a deficit in
the objective. For cliques the deletion bound is sharp in every admissible host. For balanced
blowups using all available parts, a higher degree moment governs the excess over the best
host cut. In particular, for C4 and forbidden K3,3,3 the excess has order n10/3 , while every
maximizer requires order n5/3 deletions.

1

The conjecture and the bounds

All graphs are finite, simple and undirected. Fix a complete m partite graph T on s vertices
with nonempty parts, and a graph H with χ(H) = r + 1, where 2 ≤ m ≤ r. Write N (X) for
the number of injective maps from V (T ) into V (X) preserving edges. Extra edges are allowed.
Dividing by | Aut(T )| gives the usual number of copies. Regard subgraphs of a host G on n
vertices as spanning by adding isolated vertices. For a partition π into r labelled parts, possibly
empty, let Gπ consist of all edges of G joining distinct parts. Set
P (G) = max N (Gπ ),
π

E(G) = max{N (X) : X ⊆ G, H ̸⊆ X}.

Always E(G) ≥ P (G). The distance from X to the nearest r partite graph by deletions is
dr (X) = minπ |E(X) \ E(Xπ )|, where E(X) is the edge set and e(X) its size.
Alon and Shikhelman [1, Proposition 1.4 and Section 6] considered a clique Km , or its
balanced blowup Km (t) with m = r. They proved that every maximizer in a sufficiently dense
host has dr (X) = o(n2 ) and proposed O(n2−δ(H) ) with δ(H) > 0. This proposal appears
immediately after Proposition 1.4 in the 2017 preprint. It is the conjecture we address.
For every proper coloring of H with r + 1 colors, retain any two color classes and the edges
between them. Delete isolated vertices. The resulting graphs form D(H). Each has an edge
since colors cannot be merged. Ignoring isolates does not change avoidance on at least |V (H)|
vertices. Let a = σ(H) be the smallest possible size of a class in these colorings. Define
B = biex(n, H) = ex(n, D(H)),

X

Sj (F ) =

dF (x)j ,

x∈V (F )

Uj = max Sj (F )
F

(j ≥ 1),

where F runs over graphs of order n avoiding every member of D(H). Thus U1 = 2B. All
implicit constants may depend on T, r, H.
Theorem 1. There is ε = ε(T, r) > 0 such that for every fixed H as above, all sufficiently
large n and every G with δ(G) ≥ (1 − ε)n, the following holds. If X ⊆ G avoids H and
∆ = E(G) − N (X) ≤ εns , then some π satisfies
|E(X) △ E(Gπ )| = O(B + ∆/ns−2 ).

(1)

In particular every maximizer needs at most O(n2−1/a ) deletions. When B = 0 every maximizer
is a full host cut.
1


Polynomial stability in dense hosts

Lluis Eriksson

The second result separates the cost of deleting edges from the change in the objective.
Define
(
1
m < r,
q=
min{|C| : C is a part of T } m = r.
Theorem 2. Under the hypotheses of Theorem 1, the same partition satisfies
N (X) + c |E(Gπ ) \ E(X)| ns−2 ≤ N (Gπ ) + CUq ns−q−1 ,

(2)

where c > 0 depends only on T, r. If q = 1 or a ≥ 2, then
E(G) − P (G) = Θ(Uq ns−q−1 ).

(3)

For q = 1 every maximizer satisfies dr (X) = Θ(B). An order comparison with zero means
equality to zero.
For example, the following family attains the polynomial exponent even when q > 1. Write
Ka,b,...,b for the graph with one part of size a and r parts of size b.
Corollary 3. Let H = Ka,b,...,b with a ≥ 2 and b ≥ max{a, (a − 1)! + 1}. In every host of
Theorem 1,
E(G) − P (G) = Θ(ns−min{q/a,1} ).
If q < a, every maximizer satisfies dr (X) = Θ(n2−1/a ).
Relation to earlier work. Allen [2, Lemma 7 and Corollary 8] bounds the number of edges
in many cliques via their common neighborhoods. His minimum degree theorem concerns
the forbidden subgraph itself. Here only the host has a minimum degree hypothesis. For the
complete host, Ma and Qiu [3] obtained the clique excess of order Bnm−2 , and Gerbner [4,
Theorem 3] studied more general counted graphs. We discuss the lower bound in part (ii)(b) of
that theorem in Section 6. Gerbner and Hama Karim [5, Theorem 1.1] proved weak stability for
complete multipartite graphs. We adapt their symmetrization argument and give the details to
keep the dependence on the host explicit.
Our proof selects a partition by giving a smaller weight to missing pairs than to internal
edges. It then charges a small class of internal edges to missing host edges. The remaining
graph has all its degree moments controlled by those of graphs avoiding D(H). The number of
internal edges in a forest forced by an improper coloring of T selects the moment that enters
the answer.

2

Selecting the partition

Let P∗ = P (Kn ). An edge change affects at most Lns−2 embeddings, where L = s2 . The
following small constants also specify one possible host threshold. Their sizes are deliberately
conservative. Put
p = (2r)−s ,

g = (u/4)s ,

u = p/(4rs),

β = g/(4s).

For large n, P∗ ≥ pns by placing the m classes of T in distinct parts of a balanced cut.
Lemma 4. If N ((Kn )π ) ≥ P∗ − gns /2, every part has size at least βn.
Proof. There must be at least m parts of size at least un. Otherwise every embedding meets
their complement, giving at most sruns = pns /4 embeddings. Suppose a part of size below βn
remains. Empty it into one of the m large parts, and split the original vertices of that large
2


Polynomial stability in dense hosts

Lluis Eriksson

part into halves, one half occupying the vacated part. Put the displaced small part vertices
on either side. At most sβns embeddings are lost, since all old edges away from the displaced
vertices survive. Place one class of T on the first half, one vertex of a second class on the other
half, and the remaining vertices of the other m − 1 classes in their own distinct large parts.
These embeddings all use a new edge. There are at least (un/4)s of them for large n. The net
gain exceeds gns /2, a contradiction.
Define
D = (2/β)s−2 ,

τ = β/8,

z = min{g/(16L), λη/2},

τ
,
16LD

α=

ρ = z/(8D),

λ = α/4,

η = α2 /64,

ε = min{β/(4(r + s)), τ /2, ρ/(4(L + 1))}.

For a graph X and a partition π, let I count internal edges of X, and A count all crossing pairs
absent from X. Choose a partition minimizing
J(X) = min(I + λA).
π

A single edge change moves J by at most one. For x in part i let d(x) be its internal degree
and dj (x) its degree into part j. Moving x to j increases A by at most n, so
dj (x) ≥ d(x) − λn

(j ̸= i).

(4)

Lemma 5. Suppose J(X) ≤ 2zn2 and N (X) ≥ P∗ − gns /4. Every minimizing partition has
A ≤ ηn2 and all its parts have size at least βn.
Proof. The first bound follows from λA ≤ 2zn2 . The complete cut has at least N (X) − LIns−2
embeddings. Since 2Lz ≤ g/8, Lemma 4 applies.

3

An inequality for a nearby cut

Assume the hypotheses of Lemma 5 and fix a minimizing partition. Let X ⊆ G with δ(G) ≥
(1 − ε)n. Count the missing host edges by
M = |E(Gπ ) \ E(X)| ≤ A.
Each of these M edges destroys at least ns−2 /D embeddings in Gπ , with disjoint lists of
destroyed embeddings. Indeed, orient each edge once and send a fixed ordered edge of T to
it. Assign distinct parts to the classes of T accordingly. For every remaining vertex there are
at least βn − sεn − s ≥ βn/2 choices for large n. The images of the fixed edge distinguish the
lists. Thus
N (Xπ ) + M ns−2 /D ≤ N (Gπ ).
(5)
Let m(x) count absent crossing pairs of X incident to x. Call x high if d(x) ≥ αn. Set
Z = {x : d(x) < αn, m(x) ≥ τ n}.
Each vertex of Z is incident to at least τ n/2 missing host edges. Consequently the number Y
of internal edges meeting Z satisfies
Y ≤ αn|Z| ≤ 4αM/τ = M/(4LD).
Let W be the graph of internal edges avoiding Z, on all n vertices.

3

(6)


Polynomial stability in dense hosts

Lluis Eriksson

Edges in many cliques. Call an internal edge rich if its ends have at least αn/2 common
neighbors in each other part. Write R for the graph of all rich edges, including any that meet
Z. Two vertices outside Z that are not high and form an internal edge have at least (β − 2τ )n
common neighbors per other part. Their edge is rich. For a high vertex x, (4) gives at least
3αn/4 neighbors per other part. All internal neighbors y with m(y) ≤ αn/4 therefore give rich
P
edges. At most 8A/(αn) ≤ αn/8 vertices violate this test, since y m(y) = 2A. In particular
dR (x) ≥ d(x)/2 at every high vertex.

(7)

For a rich edge choose one common neighbor uniformly and independently in each other part. By
a union bound the probability of missing a required crossing edge is at most 4A/(αn)2 ≤ 1/16,
since each absent pair has probability at most 4/(αn)2 of being selected. There are at least
(15/16)(αn/2)r−1 transversal cliques in its common neighborhood, also when r = 2.
Lemma 6. If X avoids H, then for every fixed integer j ≥ 1,
Sj (W ) = O(Sj (R)) = O(Uj ).
If X avoids Kr+1 , both R and W have no edges.
Proof. Write ℓ = |V (H)|. We adapt the counting step of Allen [2, Lemma 7 and Corollary
8], reserving extra vertices to restore isolates. For a fixed rich edge in part i, take the r − 1
candidate sets above and add the whole of part i as a final set. Each set has size at least
αn/2. The same union bound gives at least (15/16)(αn/2)r transversal r cliques. We require
no adjacency from the final set to the fixed edge.
Choose a uniform vertex of X for each of r slots and require membership in the designated
sets and all edges between slots. Success has probability at least θ = (15/16)(α/2)r . Replace
one slot by ℓ independent draws with the same set restriction and requirements to other slots.
Conditional on the other draws, a success probability p′ becomes (p′ )ℓ . Convexity raises the
unconditional lower bound to the power ℓ. Repeat for each slot. Repetitions have probability
r
O(1/n). Thus for large n at least a fraction ξ = θℓ /2 of all ordered rℓ tuples give injective
copies of Kr (ℓ) of the required form.
Index columns by all ordered rℓ tuples. For a valid injective copy, write Q for its first r − 1
groups and P for its last group. Let RQ,P consist of the edges of R with both ends adjacent to
all of Q, on the original vertex set. For invalid tuples use the empty graph. Validity here only
requires all edges between groups and distinct vertices. Every column avoids D(H). Indeed all
vertices of a forbidden member would be adjacent to all of Q, since the member has no isolates.
Restore any discarded isolates using vertices of P outside the member. There are enough even
if the member meets P , since the two retained classes together have size at most ℓ. Now the
other r − 1 classes fit into Q, giving H.
Each rich edge appears in a fraction at least ξ of the columns. For a uniform column F ,
convexity at each vertex gives
ξ j Sj (R) ≤

X

(EdF (x))j ≤ ESj (F ) ≤ Uj .

x

Let h count the high vertices. By (7), h(αn/2)j ≤ Sj (R). Also dW (x) ≤ 2dR (x) + h since a
nonhigh vertex can have a nonrich edge in W only to a high vertex. It follows that
Sj (W ) ≤ 4j Sj (R) + n(2h)j ≤ (4j + (4/α)j )Sj (R).
Here nhj ≤ hnj . A rich edge gives a Kr+1 directly, proving the last assertion as well.

4

(8)


Polynomial stability in dense hosts

Lluis Eriksson

How many internal edges must a copy use?
An improper map from V (T ) to r colors makes at least one edge monochromatic.
monochromatic graph retains exactly those edges.

Its

Lemma 7. Every improper map has a monochromatic graph containing a forest with q edges.
There is a map whose monochromatic graph consists of a star with q leaves and isolated vertices.
Proof. For m < r give the ends of one edge a fresh common color in an otherwise proper coloring
by classes. For m = r move one vertex of another class to the color of a smallest class. These
give the stars. The lower bound is immediate for q = 1. Suppose m = r and q ≥ 2. Call a color
mixed if it meets at least two classes of T . If there are k ≥ 1 mixed colors with w vertices in
total, their induced graphs are connected separately, giving a forest of w − k edges. At most
r − k original classes meet a pure color, so w ≥ kq. For k ≥ 2 we have k(q − 1) ≥ q. For k = 1
the mixed color holds an entire class and at least one vertex outside it.
Fix an improper assignment of T to the parts of π, and choose a forest from Lemma 7. Count
embeddings in which all internal edges lie in W . Choose a forest vertex whose image x has
largest W degree among the images of the forest vertices. Root its tree there, and each other
tree arbitrarily. Expose children after their parents. Each of the q child images has at most
dW (x) choices. The other roots and vertices outside the forest have at most ns−q−1 choices
together. Summing over assignments, roots and x, we obtain an upper bound
Fq = srs Sq (W )ns−q−1 .
Embeddings using one of the Y excluded edges contribute at most LY ns−2 . Combining this
with (5) and (6) gives
N (X) + M ns−2 /(2D) ≤ N (Gπ ) + Fq ,

I ≤ S1 (W )/2 + M/(4LD).

(9)

The bounds on part sizes, A and (4) suffice for this argument. They also hold with Fq replaced
by F1 by keeping just one forest edge.

4

Reaching the local regime

We supply a proof for the complete host first, following the strategy of [5]. The weighted
minimum J lets us reuse (9) without assumptions about balance of the optimal part sizes.
Lemma 8. If Y avoids Kr+1 and N (Y ) ≥ P∗ − ρns , then J(Y ) ≤ zn2 for all sufficiently large
n.
Proof. We detail the symmetrization walk. Cloning a vertex v onto a nonadjacent vertex u
means replacing the neighborhood of u by that of v. This preserves exclusion of Kr+1 . The
sum of the two embedding counts obtained by cloning in opposite directions is at least twice
the original count. Indeed embeddings using neither or just one of u, v give equality in the sum,
pairing the two choices for a single image. For embeddings using both, their preimages are in
the same class of T and have identical neighbors in T . Every old embedding thus survives each
operation.
Partition into classes of vertices with identical open neighborhoods. They are independent
and between any two classes all or no edges are present. If distinct classes have no edges between
them, choose a cloning direction with nondecreasing count. Continue moving vertices one by
one from the same source class into the same target class. The successive counts form a convex
sequence, by the preceding inequality applied to one vertex of each type at an intermediate step.
The reverse step restores the preceding graph up to relabelling. Thus counts never decrease. A
5


Polynomial stability in dense hosts

Lluis Eriksson

completed merger reduces the number of classes since no other class splits. The process ends at
a complete multipartite graph with at most r parts.
Each step changes J by at most n. At any stage with J ≤ 2zn2 , Lemma 5 applies, as ρ ≤ g/4.
Use (9) in host Kn . Here M = A and W is empty by Lemma 6. Hence
A ≤ 2Dρn2 ,

J ≤ (1/(4LD) + λ)A ≤ 2A ≤ zn2 /2.

The last graph has J = 0. Walking backwards, n ≤ zn2 ensures that every preceding graph has
J ≤ 2zn2 if its successor has J ≤ zn2 . This proves the claim.
Proof of Theorem 1 and the upper bound in Theorem 2. The host lacks at most εn2 edges, so
restricting a best complete cut to G gives
N (X) ≥ P (G) − ∆ ≥ P∗ − (L + 1)εns ≥ P∗ − ρns /4.
By the graph removal consequence in [1, Lemma 2.5], deleting o(n2 ) edges of X gives a graph
Y avoiding Kr+1 . For clarity, a positive density of Kr+1 would give Kr+1 (|V (H)|) by the slot
argument in Lemma 6, hence H. The ordinary graph removal lemma therefore applies. This is
the only use of removal. For sufficiently large n the cost is at most ρns /2 embeddings and at
most zn2 in J. Lemma 8 gives J(X) ≤ 2zn2 . No tolerance in the choice of ε depends on H.
Now Lemmas 5 and 6 and (9) prove (2) with c = 1/(2D). Using N (Gπ ) ≤ E(G) and the
version with F1 gives M = O(B + ∆/ns−2 ) and the same bound on I. The edit cost is precisely
I + M.
Finally some member of D(H) is contained in Ka,ℓ , with ℓ = |V (H)|. In any graph avoiding
that member, every a vertices have fewer than ℓ common neighbors. Thus
X d(x)
x

a

!

!

n
≤ (ℓ − 1)
,
a

Ua = O(na ).

(10)

The second estimate follows by separating degrees below 2a. The power mean inequality gives
2B = U1 = O(n2−1/a ).

5

Matching constructions and sharpness

Choose a partition attaining P (G). Its complete cut has at least P∗ − Lεns embeddings, so all
parts have size at least βn by Lemma 4. Fix one such part V .
Lemma 9. If q = 1 or a ≥ 2, a bipartite graph avoiding D(H) can be placed in G[V ] with at
least c′ Uq labelled stars with q leaves, for some c′ > 0 independent of n and G.
Proof. Take a graph attaining Uq . If q = 1 the number of labelled stars equals U1 . For q ≥ 2 and
a ≥ 2, a star on n vertices avoids D(H). Otherwise all edges between the two retained classes
in some coloring meet a single vertex. Giving that vertex one color and the remaining vertices
of the pair the other color yields a singleton class, contrary to a ≥ 2. Hence Uq ≥ (n − 1)q .
Degrees below 2q contribute only O(n) to Sq , and larger degrees give at least (d/2)q ordered
choices of distinct leaves. In either case we have Ω(Uq ) labelled stars.
Retain only edges crossing a uniform random bipartition. Each fixed star survives with
probability 2−q . Next take a uniform subset of |V | vertices and map it by a uniform bijection to V .
Each surviving star has probability bounded below of lying in the subset since |V | ≥ βn. Given
inclusion, the probability of losing any edge to a host nonedge is at most qεn/(|V | − 1) ≤ 1/2
for large n. Take an outcome at least as good as the expectation and keep only host edges.

6


Polynomial stability in dense hosts

Lluis Eriksson

Proof of the lower assertions of Theorem 2. Add the graph of Lemma 9 to the chosen host cut.
If an embedding of H appeared, splitting V along the bipartition would give a proper coloring
of H with r + 1 colors. All colors are used, so the two classes in V yield a forbidden member of
D(H) there.
Use the map of Lemma 7, with the star assigned to V . For each fixed labelled star, greedily
embed the other s − q − 1 vertices into their assigned parts. All remaining required edges cross,
so each step has at least βn/2 choices as in (5). Different images of the prescribed labelled star
produce disjoint sets of new embeddings. This proves (3). When q = 1, deleting dr (X) edges
of a maximizer leaves at most P (G) embeddings, and costs at most Ldr (X)ns−2 . The lower
bound follows.
Proof of Corollary 3. For the indicated complete multipartite H, avoiding D(H) is equivalent
to avoiding Ka,b . Indeed proper colorings with r + 1 colors are unique up to permutation, and
Kb,b contains Ka,b . The norm graph bound of Alon, Rónyai and Szabó [6, Corollary 6] gives
B = Ω(n2−1/a ) in precisely the range needed here. For 1 ≤ j ≤ a, power means applied first to
a graph attaining B and then using (10) give
Uj = Θ(n1+j−j/a ).
For j ≥ a we have Uj ≤ nj−a Ua = O(nj ), matched by a star. The excess follows from Theorem 2.
For the deletion claim a small distinction between partitions matters. The selected partition
minimizes J, whereas dr minimizes internal edges alone. First, for the selected partition of any
maximizer, (9) and the excess force Sq (W ) = Ω(n1+q−q/a ) when q < a. Also Sa (W ) = O(na )
by Lemma 6. For 1 < q < a, Hölder gives
Sq (W )a−1 ≤ S1 (W )a−q Sa (W )q−1 .
It follows that I ≥ S1 (W )/2 = Ω(n2−1/a ). For q = 1 this already follows from Theorem 2.
Now let π ′ minimize I alone. The bound just proved on I for the selected cut does not by
itself give a lower bound for π ′ . Instead, I ′ ≤ I = o(n2 ) and
N ((Kn )π′ ) ≥ N (X) − LI ′ ns−2 ≥ P∗ − gns /2,
so its parts also have size at least βn. We claim that π ′ agrees with π up to relabelling and o(n)
vertices. In each row of the matrix of intersections of π with π ′ , choose a largest cell, of size at
least βn/r. These cells occupy distinct columns. Indeed two cells in different rows of the same
column, one of size at least βn/r and the other of size v, contribute at least v(β/r − ε)n − M
internal edges of X for π ′ . Here we used all host edges across the rows, less the M = o(n2 )
missing ones. As ε ≤ β/(4r), this forces v = o(n). The same reasoning bounds every unchosen
cell. Thus A′ ≤ A + o(n2 ). In fact A ≤ M + εn2 , and ε < η/2, so A′ ≤ ηn2 for large n. Moving
a vertex cannot improve I ′ , giving (4) even with zero penalty. These size, missing pair and
move bounds are all the partition properties used in Section 3. Applying that section and the
moment argument again gives dr (X) = I ′ = Ω(n2−1/a ).

7


Polynomial stability in dense hosts

6

Lluis Eriksson

Four cycles and the choice of baseline

Let T = C4 and H = K3,3,3 . Now q = 2 and a = 3. The complete bipartite cut with sides x, y
has 2x(x − 1)y(y − 1) labelled embeddings. Its maximum at fixed x + y is attained at balance,
since x(x − 1)y(y − 1) = xy(xy − x − y + 1). Corollary 3 therefore gives
⌊n/2⌋
E(Kn ) = 8
2

!

!

⌈n/2⌉
+ Θ(n10/3 ).
2

There is a direct check on the exponent. Each cycle using internal edges has two consecutive
internal edges, or a disjoint pair of internal edges. In W the first type costs O(nS2 (W )) and
the second costs O(e(W )2 ). Both are O(n10/3 ) by the moment bounds. The remaining cycles
are covered by the charge in (6).
This example distinguishes two readings of Gerbner [4, Theorem 3(ii)(b), pp. 3 and 6]. In his
notation the counted graph is H and the forbidden graph is F . The weak stability assumption
holds here by Lemma 8 with arbitrarily small target distance and the removal argument. More
explicitly, on the symmetrization walk one can replace z by any smaller positive number and ρ by
the corresponding z/(8D). Then J = o(n2 ) for a sequence with deficit o(n4 ), and I + A ≤ J/λ.
Also
biex(n, C4 ) = O(n3/2 ) = o(biex(n, K3,3,3 )),
by (10) applied to the two classes of C4 and the norm graph bound. Thus the hypothesis of
(ii)(b) holds. The scale biex(n, K3,3,3 )n2 = Θ(n11/3 ) cannot be a lower bound up to a positive
constant for the excess over the best complete bipartite graph. In particular the proposed
planting argument on page 6 cannot give that many new cycles in a balanced cut. Membership
of an edge in a copy of K2,2 gives no free choice of its two other vertices. The statement in (i)
allows some complete multipartite graph. An existential comparison allowing a suboptimal
baseline would be different, and is not contradicted by this calculation.

Why a degree power need not give a lower bound
Keep T = C4 and let H consist of two triangles sharing precisely one vertex. This illustrates
the excluded case q > 1, a = 1. The complete host equality is discussed in [4, after Theorem 3].
Missing host edges can matter even at the scale of a single cycle.
Proposition 10. For this H, E(G) − P (G) is either 0 or 8 in sufficiently large hosts of
Theorem 1. It is 8 exactly when some best bipartite host cut admits an internal host edge in
each part such that the crossing edges between the two pairs of ends form a perfect matching.
Proof. The two retained colors give either two edges meeting at the shared vertex or two disjoint
edges. Both occur, so B = 1 and U2 = 2. By (2) a maximizer has M = O(1/n) and hence
contains every host edge across the selected cut. Two internal edges in the same part yield the
forbidden graph. If they meet, complete them to triangles using distinct common neighbors
across the cut. If disjoint, use one common neighbor for all four ends. These choices exist since
β > 4ε.
Suppose there is one edge on each side. If an endpoint sees both ends of the other edge,
use that triangle and complete its own edge with a fresh common neighbor. Thus the crossing
edges on these four ends form a matching. Conversely, under this matching condition triangles
on opposite internal edges are disjoint, while triangles on the same edge share two vertices.
Every new four cycle needs both internal edges and a perfect matching between them, giving at
most one unlabelled cycle. Since the cut count and P (G) are multiples of eight, positive excess
requires a best cut and this perfect matching. Adding the two edges to any such cut realizes
the excess.

8


Polynomial stability in dense hosts

Lluis Eriksson

Both values occur. A complete host gives zero. For large even n remove a Hamilton cycle
from Kn . A cut with side sizes x, y ≥ 2 misses two disjoint crossing edges, since its boundary
on the cycle has even positive size and can be a star only if one side is a singleton. Removing
just those two edges leaves
x
2

!

!

y
− 2(x − 1)(y − 1) + 1 = (xy − 8)(xy − n + 1)/4 + 1
2

unlabelled four cycles. This upper bound increases with xy for large n. Two consecutive halves
attain it at balance. The ends of each half are adjacent in the host, with exactly a matching
across the four ends. Thus this host gives eight additional labelled embeddings.

A finite check of the star contribution
For these examples only, count unlabelled cycles. In a balanced complete bipartite graph with
sides of size v, insert a bipartite graph L avoiding K3,3 in one side. The construction in Section 5
excludes K3,3,3 . Exactly
!
X
dL (x)
v
+ #C4 (L)
2
x∈V (L)
cycles are gained. Each new cycle either lies in L or uses one vertex outside L and a path with
two edges inside it. The deletion cost is exactly e(L). Indeed splitting the treated side with
smaller piece of size y saves at most y(v − y) internal edges, and costs at least yv formerly
crossing edges, whatever the split of the other side.
For each odd prime p below use the least positive nonsquare t modulo p. On each side of L
take triples (x, y, a) in F2p × F×
p , joining (x, y, a) on the left to (u, w, b) on the right when
(x + u)2 − t(y + w)2 = ab.
This bipartite version of the norm construction has v = 2p2 (p − 1) and degree p2 − 1. The
verification code tests every triple on the left for at most two common neighbors. It also
recomputes the gains by counting opposite pairs in the full graph.
p

2v

e(L)

Paths in L

Cycles in L

Cycles gained

3
5
7

72
400
1176

144
2400
14112

1008
55200
663264

648
66000
1136016

36936
11106000
391135248

Here paths have length two and cycles have length four.
constructions. No assertion of finite optimality is needed.

9

These are counts for explicit


Polynomial stability in dense hosts

Appendix

Lluis Eriksson

Verification and scope

The results give orders of magnitude and leave the optimal host density and a full description
of the excess for q > 1, a = 1 open. In that range the degree power may count repeated leaves
without providing a single injective star. No numerical inference is used in the proofs.
Exact arithmetic. The accompanying Lean 4 file uses only Init. Its main finite inequality is
DenseHost.local_inequality. Here is the relation to the convexity argument in Lemma 6.
Let the columns be indexed by a nonempty list of length b. For a fixed vertex let d be its degree
P
in R and vi its degree in column i. Choose a positive integer k ≥ 1/ξ. Thus bd ≤ k i vi . For
every integer j ≥ 1,
2kdj−1 vi ≤ dj + (2kvi )j .
Compare 2kvi with d to see this term by term. Summing and subtracting bdj shows bdj ≤
P
(2k)j i vij . Exchanging the two finite sums proves the transfer with factor (2k)j . Lean combines
this with (8), using an integer at least 2/α for the inverse high degree threshold, and the counting
hypotheses of (9). The power is written as a natural successor in the code.
The formal statements also cover the numerical forest bound, the backward induction on
a walk, the charge, the conversion to edits, and arithmetic in the examples. They take the
combinatorial premises as inputs. The graph constructions, estimates establishing these premises,
removal, asymptotics and the norm graph theorem belong to the written argument.
Finite checks. The integer verifier examines 140135 assignments up to renaming colors, over
complete multipartite shapes on at most eight vertices with 2 ≤ m ≤ r ≤ 5. It constructs
spanning forests and finds a star attaining the predicted minimum in every case. It also checks
cloning in both directions on every nonadjacent pair in every labelled graph on six vertices for
five counted graphs, including C4 and K2,2,2 . A separate count via opposite pairs verifies the
table on the previous page. These checks serve as tests of the arguments. AI assistance was
used in developing and checking the manuscript and code.

References
[1] N. Alon and C. Shikhelman. H free subgraphs of dense graphs maximizing the number of cliques
and their blowups. Discrete Mathematics 342 (2019), 988 to 996. arXiv:1706.05642v1 (2017).
[2] P. Allen. Dense H free graphs are almost (χ(H) − 1) partite. arXiv:0907.3815v2 (2009).
[3] J. Ma and Y. Qiu. Some sharp results on the generalized Turán numbers. arXiv:1802.01091.
[4] D. Gerbner. Some exact results for nondegenerate generalized Turán problems. Electronic Journal of
Combinatorics 30 (2023), P4.39. doi:10.37236/11574.
[5] D. Gerbner and H. Hama Karim. Stability from graph symmetrization arguments in generalized
Turán problems. arXiv:2303.17718v2 (2026).
[6] N. Alon, L. Rónyai and T. Szabó. Norm graphs, variations and applications. Journal of Combinatorial
Theory B 76 (1999), 280 to 290. doi:10.1006/jctb.1999.1906.

10
