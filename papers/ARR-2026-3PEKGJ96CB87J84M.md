# The largest Kemeny constant of a connected graph (Aldous and Fill 6.13)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3PEKGJ96CB87J84M/](https://airr.science/papers/ARR-2026-3PEKGJ96CB87J84M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3PEKGJ96CB87J84M/ARR-2026-3PEKGJ96CB87J84M-v1.pdf](https://airr.science/papers/ARR-2026-3PEKGJ96CB87J84M/ARR-2026-3PEKGJ96CB87J84M-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3PEKGJ96CB87J84M` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave203
- **AIRR-RATING-1.4 Screening:** 8.39/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263pekgj96cb87j84m.v1](https://n2t.net/ark:/77985/a1arr20263pekgj96cb87j84m.v1)

## How to Cite

> Lluis Eriksson (2026). The largest Kemeny constant of a connected graph (Aldous and Fill 6.13). AIRR.SCIENCE, ARR-2026-3PEKGJ96CB87J84M (v1). https://airr.science/papers/ARR-2026-3PEKGJ96CB87J84M/

```bibtex
@article{arr_2026_3pekgj96cb87j84m,
  author  = {Lluis Eriksson},
  title   = {{The largest Kemeny constant of a connected graph (Aldous and Fill 6.13)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3PEKGJ96CB87J84M (v1)},
  url     = {https://airr.science/papers/ARR-2026-3PEKGJ96CB87J84M/},
}
```

## Abstract

19 December 2026 center quotation For simple random walk on a connected graph of order n, the largest mean time to a stationary target is asymptotic to n^3/54. This proves the average hitting time conjecture in Open Problem 6.13 of Aldous and Fill. For all sufficiently large n we determine the unique maximizer and the unique graph in second place. The maximizer consists of two cliques of order nearest to n/3 joined by a path. When 3 divides n, deleting one clique edge incident to the path gives second place. The argument bounds a weighted sum of resistances by cuts of a smaller tree. We also characterize the graphs within o(n^2) of the maximum and obtain the sharp threshold 1/36 for the path structure at scale n^2. quotation

## Full Text

AIRR.SCIENCE · ARR-2026-3PEKGJ96CB87J84M v1 [Mathematics] 19 Dec 2026

The largest Kemeny constant
of a connected graph
Lluis Eriksson
19 December 2026
For simple random walk on a connected graph of order n, the largest mean time to
a stationary target is asymptotic to n3 /54. This proves the average hitting time
conjecture in Open Problem 6.13 of Aldous and Fill. For all sufficiently large n
we determine the unique maximizer and the unique graph in second place. The
maximizer consists of two cliques of order nearest to n/3 joined by a path. When 3
divides n, deleting one clique edge incident to the path gives second place. The
argument bounds a weighted sum of resistances by cuts of a smaller tree. We
also characterize the graphs within o(n2 ) of the maximum and obtain the sharp
threshold 1/36 for the path structure at scale n2 .

1 The extremal graphs
Let G be a finite connected simple undirected graph on n ≥ 2 vertices. Write dx for the
∑
degree of x, W = x dx and πx = dx /W . Let Ty be the first visit to y, counting time
zero. We study
∑
K(G) =
πx πy Ex Ty ,
Mn = max K(G).
|V (G)|=n

x,y

∑

The random target lemma [1, Corollary 2.14] says that y πy Ex Ty is independent of x.
Thus K is Kemeny’s constant in the convention of zero diagonal hitting times.
Let Bn (a, b) join disjoint cliques of orders a, b by a path of n + 1 − a − b edges, with
all internal vertices new. Call the two attachment vertices the roots. Write Bn◦ (a, b) for
the graph obtained by deleting a clique edge at the first root.
Theorem 1. For every n ≥ 2 we have Mn ≤ n3 /54 + 6n5/2 , and Mn ∼ n3 /54. For all
sufficiently large n = 3k + r, 0 ≤ r ≤ 2, the two largest distinct values are attained as
follows, uniquely up to isomorphism. The gap is first minus second.
r

First

0
Bn (k, k)
1
Bn (k, k)
2 Bn (k + 1, k + 1)

Second

Gap

Bn◦ (k, k)
Bn (k, k + 1)
Bn (k, k)

k/2 + O(1/k)
k/2 − 2/3 + O(1/k)
1/3 + O(1/k)

√
Why thirds appear. Suppose the s vertices of degree at least n carry almost all the
degree mass. After clustering them we will have about n − s edges in a tree of distances,
with each edge contributing at most s2 /8 to the mean. The product (n − s)s2 /8 peaks at
s = 2n/3. Near equality for a largest cut then requires two dense sets of order n/3 each.
The rest of the proof determines how these sets can be joined.

1


Lluis Eriksson

Random walks on graphs

2 Stability and prior work
A graph may approach the maximum in leading order while spending some of its vertices
on branches. At the next scale these branches disappear. In the following statement n
tends to infinity along any sequence.
Theorem 2. The condition Mn − K(G) = o(n2 ) holds exactly for sequences which
√
eventually have the following description. Start with Bn (k+i, k+j), where |i|+|j| = o( n),
and delete m = o(n) edges within the cliques. Put
H = 1 + |i| + |j| +

√

m,

Ar = 3(i2 + j 2 ) + (1 − 2r)(i + j) + 2m.

(1)

In this range Mn − K(G) = kAr /4 + O(H 3 ). In particular a deficit of O(n) forces bounded
offsets and boundedly many deletions.
six bridges

Figure 1. In B17 (6, 6) the path uses five new vertices. The highlighted clique edge is
one of the edges counted at a root in the deletion calculation.

There is also a sharp threshold for the path structure. By a dense end we mean an
induced connected subgraph whose minimum internal degree is at least cn for some fixed
c > 0 along the sequence.
Theorem 3. If lim sup(Mn −K(G))/n2 < 1/36, then eventually G consists of two disjoint
dense ends joined by a single path of bridges. All other vertices are internal to that path.
The constant 1/36 is best possible.
The conjecture. Aldous and Fill [1, pp. 113 and 216] call K the average hitting time
τ0 . After the upper bound (2/27 + o(1))n3 in their equation (6.19), Open Problem 6.13
asks for the asymptotics of the maxima of both τ0 and the relaxation time τ2 . Aksoy,
Chung, Tait and Tobin [2, Theorem 4] proved the assertion for τ2 . In spectral terms τ2 is
the largest reciprocal of a positive normalized Laplacian eigenvalue, whereas τ0 sums all
such reciprocals [3, Section 1]. A bound on the largest term alone leaves the contribution
of the rest undetermined.
The construction. Breen and coauthors [3, Theorem 3.1] computed the leading term
for cliques joined by parallel paths, including n3 /54 for one path with equal limiting thirds.
Faught, Kempton and Knudson [4, Theorem 3.4 and Corollary 3.6] gave a separation
formula and evaluated the balanced choice for 3 | n. Our main task is to bound arbitrary
graphs and force the structure. We derive the barbell formula again to track the effects
of missing edges and integer rounding.

2


Lluis Eriksson

Random walks on graphs

3 Resistances and weighted cuts
All edges have unit resistance. Write R(x, y) for effective resistance. Pairing the two
directions of hitting and using the commute identity [1, Corollary 3.11] gives
K(G) = FR (d),

FD (w) = ∑

∑
1
wx wy D(x, y).
x wx {x,y}

(2)

Here D is symmetric with zero diagonal and the pairs are unordered and distinct. We use
nonnegative masses and set FD (0) = 0. By the minimum energy principle [1, Proposition
3.39], sending a unit flow along a shortest path shows R ≤ distG . Concatenating flows
on disjoint edge sets adds their energies. In a chain of pieces joined at single vertices
the resistances in series add exactly, since a unit flow must carry one unit through each
intervening piece.
Two comparisons. For 0 ≤ D ≤ L and w′ = w + u with u ≥ 0,
FD (w′ ) ≤ FD (w) + L

∑

ux .

(3)

Indeed, use the larger denominator throughout and bound the numerator from pairs
∑
∑
involving new mass by L( ux )( wx′ ). Also, increasing every distance by at most e
∑
increases the functional by at most e wx /2.
For a tree distance, separating a pair contributes one unit for each tree edge on its
path. Hence FD is the sum over edges of
f (x, y) =

xy
,
x+y

where x, y are the masses on the two sides. Take f (0, 0) = 0. Increasing x by u ≥ 0
increases this term by uy 2 /((x + y)(x + y + u)) for x + y > 0. Thus the tree functional is
increasing in each mass in the weak sense.
Lemma 1. If 0 ≤ x ≤ a2 , 0 ≤ y ≤ b2 and a, b ≥ 0, then
f (x, y) ≤ f (a2 , b2 ) ≤ (a + b)2 /8.
For a + b > 0, equality throughout requires a = b and (x, y) = (a2 , b2 ).
Proof. Use monotonicity and the identity
(a + b)2 (a2 + b2 ) − 8a2 b2 = (a − b)2 (a2 + 4ab + b2 ).
At a positive maximum both masses are positive, so each increase is strict.

3


Lluis Eriksson

Random walks on graphs

4 A bound for every order
√
Take S = {v : dv ≥ n} and put s = |S|. Keep the mass wv = dG[S] (v) on S and zero
∑
elsewhere. Every removed edge has a low degree endpoint, so (dv − wv ) ≤ 2n3/2 . By
(3) the resulting error in an upper bound is at most 2n5/2 .
Clustering. Join two members of S in an auxiliary graph when their distance in G is at
most two. Let its components be S1 , . . . , Sc . In each component choose a maximal set of
representatives at pairwise distance greater than two in G, of size hi . All representatives
√
∑
together have disjoint closed neighborhoods. Thus c ≤ hi ≤ n. Each member of Si is
within two of a representative. Projecting the auxiliary edges to these representatives
shows that the representatives are connected by steps of length at most six. Consequently
∑
i

diamG (Si ) ≤

∑(

)
√
4 + 6(hi − 1) ≤ 6 n.

i

Here distances are ambient. We may identify each Si to one vertex in the graph, even if
its induced graph is disconnected. Take any spanning tree on the resulting graph and
pull its distances back to the original vertices, obtaining D.
Lifting. A tree path lifts to selected original edges and walks between their ends in
each cluster visited, including the initial and final clusters. Each cluster on the tree path
√
needs at most one such walk. Thus R(x, y) ≤ D(x, y) + 6 n on S, also for a pair in one
cluster. The joining walks may overlap or leave a cluster. We only use their lengths to
∑
bound graph distance. Since wv ≤ n2 , we have
K(G) ≤ FD (w) + 5n5/2 .

(4)

Counting cuts. There are l = n − s + c − 1 tree edges. A cut with a and b high degree
vertices on its two sides has retained masses bounded by a2 and b2 , since each retained
edge lies inside a cluster. Lemma 1 gives
FD (w) ≤ ls2 /8 ≤ (s + l)3 /54 ≤ (n +

√

n)3 /54.

(5)

The middle step uses 4(s + l)3 − 27ls2 = (s − 2l)2 (4s + l). This proves the claimed finite
√
upper bound since (n + n)3 ≤ n3 + 7n5/2 . If S is empty use w = 0.
For the other direction take Bn (k, k) with k = ⌊n/3⌋ for n ≥ 6. Every pair across the
two ends has resistance at least n + 1 − 2k and each end has mass k(k − 1) + 1, while
W ∼ 2k 2 . These pairs alone give (1 + o(1))n3 /54. This proves the conjectured limit.

4


Lluis Eriksson

Random walks on graphs

5 What near equality forces
Suppose from now on that K(G) = (1 + o(1))n3 /54. We first locate two large dense sets
and control the resistance of every pair within each. The estimates hold along any such
sequence of graphs.
Lemma 2. Fix any 0 < ϵ ≤ 1/10000. There are disjoint sets U, V with
|U |, |V | = (1/3 + o(1))n,

distG (U, V ) = (1/3 + o(1))n.

Together the two induced graphs lack o(n2 ) edges from completeness. Each is connected
with minimum internal degree at least ϵn/2 and internal resistance diameter O(1/n).
Every outside vertex has fewer than ϵn neighbors in each set.
Proof. By (4) and (5), ls2 /8 ∼ n3 /54 and s + l ∼ n. The factored slack in (5) gives
s ∼ 2n/3 and l ∼ n/3. Choose a tree edge with largest contribution. Its contribution lies
between FD (w)/l and s2 /8, so it is (1 + o(1))s2 /8.
Let the two parts of S at that edge have sizes a, b and retained masses x, y. Apply
Lemma 1 after dividing the sizes by s and the masses by s2 . The feasible region with
normalized sizes summing to one is compact, and the extension of f at the origin
is continuous since f ≤ min(x, y). Uniqueness in that lemma forces a, b ∼ n/3 and
x, y ∼ n2 /9. Each mass is twice the number of edges in its part. Thus both parts have
o(n2 ) missing edges.
In each part discard each vertex having more than a tenth of the part as nonneighbors
there. This discards o(n) vertices. Call the remaining sets U0 , V0 . Any two distinct
vertices in either have at least n/5 common neighbors there for large n. Splitting a unit
flow equally over the resulting paths of length two gives resistance at most 10/n within
the induced graph. Both sets have graph diameter at most two.
The two sets each have original mass (1 + o(1))n2 /9 and the remaining mass is o(n2 ),
by the discarded vertex count and the original low degree bound. With L0 = distG (U0 , V0 )
the cross resistances are at most L0 + 4. Hence (2) gives
(1 + o(1))n3 /54 ≤ (1 + o(1))n2 (L0 + 4)/18 + o(n3 ).
Pairs within a set contribute only O(n2 ) even using the diameter bound of two. Pairs
meeting the remaining mass contribute o(n3 ) by (3). A shortest path uses L0 − 1 vertices
outside the sets. Thus L0 ∼ n/3.
Enlarge each set once by adjoining every outside vertex with at least ϵn/2 neighbors
in that original set. The distance bound makes these additions disjoint. The outside
mass bound limits their number to o(n). The distance changes by at most two. Thus
the enlarged sets U, V have the required sizes, distance and missing edge count. An
unabsorbed vertex has fewer than ϵn neighbors in either.
Each original vertex has at least n/5 neighbors in its original set for large n, while
each added vertex has at least ϵn/2. This supplies dense ends.

5


Lluis Eriksson

Random walks on graphs

An added vertex sends one unit equally along its edges to the original set at energy
at most 2/(ϵn). From this distribution send the flow to any prescribed original vertex
by averaging the flows just constructed, at energy at most 10/n by convexity. To join
two added vertices use a common original destination and subtract the two flows. The
inequality (a − b)2 ≤ 2a2 + 2b2 keeps the energy O(1/n).

6 The connecting path
Suppose Mn − K(G) ≤ αn2 eventually for some fixed 0 ≤ α < 1/36. This implies the
leading asymptotic used in Lemma 2. Choose ϵ there small enough that α + 5ϵ < 1/36.
Let a = |U |, b = |V | and take a shortest path between the sets, of length L. Let
h = n − a − b − L + 1 = o(n) count vertices outside both sets and the path. Set
X = 2|E(G[U ])| and Y = 2|E(G[V ])|. For z ≥ 1 put
Pz (X, Y ) =

z−1
∑

f (X + 1 + 2i, Y + 2z − 1 − 2i).

(6)

i=0

This is the path functional with endpoint masses X + 1, Y + 1 and internal masses two.
The arguments in each term are the two masses separated by one path edge.
Lemma 3. Under these hypotheses, eventually h = 0 and all L path edges are bridges.
Thus G consists exactly of two induced end graphs joined by this one path.
Proof. Keep the degrees contributed by internal end edges and the chosen path only. The
path is induced. Only the first internal vertex can have other neighbors in U , and only
the last can have other neighbors in V . An outside vertex off the path has at most three
neighbors on it, since skipping a segment of length at least three would shorten the path.
By Lemma 2 the total mass removed is at most
(

)

2 2ϵn + 2ϵnh + 3h + h2 /2 ≤ 5ϵn(h + 1)

(7)

eventually. By (3) the price of removing this mass is at most 5ϵn2 (h + 1) in an upper
bound.
Map each end to its path endpoint. For vertices with retained mass the resistance is
at most the distance of their images plus O(1/n), by the internal flows of Lemma 2. Thus
K(G) ≤ PL (X, Y ) + 5ϵn2 (h + 1) + O(n).

(8)

On the other hand a barbell using all h spare vertices on the path is available. Completing
the ends increases the endpoint masses. Monotonicity of the tree functional yields
Mn ≥ K(Bn (a, b)) ≥ PL+h (X, Y ).

6


Lluis Eriksson

Random walks on graphs

Inserting a new internal vertex never lowers any old cut contribution. Indeed, subdivide
the last edge and match its old cut to the first of the new edges. All matched cuts gain
two units on their right. The added cut contributes at least f (X, Y ) ∼ n2 /18. If h ≥ 1
along a subsequence, the gain is at least hn2 /20 eventually. This contradicts (8) and
the hypothesis, since 5ϵ(h + 1) ≤ 10ϵh and 1/20 − 10ϵ > α. We conclude that h = 0
eventually.
A second attachment. If the first internal vertex has two neighbors in U , send half a
unit through each of the two attachment edges. From any prescribed source in U one
can first reach this equal split at energy O(1/n) by convexity. The two edges cost 1/2 in
total, saving 1/2 on the previous bound for every pair across the two ends. A second
attachment at V works in the same way. Using the same retained masses as before, the
saving in (8) is at least
1 (X + 1)(Y + 1)
∼ n2 /36.
2 X + Y + 2L
The internal flow errors are still O(n) in the functional. With h = 0 this saving exceeds
the possible error 5ϵn2 + O(n) by more than αn2 , again a contradiction. Shortest path
minimality excludes every other extra edge outside the ends.
Proof of Theorem 3 and sharpness. The two lemmas give the structural assertion
by taking α strictly between the stated limit superior and 1/36. For sharpness take a
maximizing graph at each large order. The lemmas apply to it. Add one edge from the
first internal path vertex to a second vertex in U . That path vertex now has degree three,
which precludes any such representation for large n. It cannot be internal to a path of
bridges or belong to a dense end.
To calculate the loss, first use the old masses on both graphs. Across U, V the old
resistance is L + O(1/n) and the new one is L − 1/2 + O(1/n), uniformly. The upper
estimate is the split flow above. For the lower estimate every unit flow must cross the
two attachment edges with total current one and then the L − 1 remaining bridges. The
energy on the first two edges is at least 1/2. The loss on the cross pairs is therefore
(1/36 + o(1))n2 .
Within the ends the old contributions total O(n) and resistances can only decrease
by the flow principle. For pairs involving an internal path vertex the resistance drops
by at most 1 + O(1/n), since all path edges except the first remain bridges. Such pairs
involve path mass O(n) and contribute O(n) to the loss. Finally, adding two units of
degree mass changes the functional by O(n) by (3) and the denominator change, which
costs at most 2FR (d)/(W + 2) = O(n). This proves sharpness.
□

7


Lluis Eriksson

Random walks on graphs

7 Separating the two ends
For the rest of the proof consider a graph formed by joining connected ends of orders a, b
with one path of L = n + 1 − a − b edges. Write p, q for the numbers of missing edges in
the ends, m = p + q, and
X = a(a − 1) − 2p,

Y = b(b − 1) − 2q,

W = X + Y + 2L.

For each end C, let wC be the original degrees on that end with the entire degree mass
∑
of the exterior added at the root. Thus wxC = W . Write RC for internal resistance and
JC = FRC (wC ).
Lemma 4. For these graphs we have the exact identities
K(G) = PL (X, Y ) + JU + JV ,
)
L(
3(X − Y )2 + 4(L2 − 1) .
12PL (X, Y ) = 3LW −
W

(9)
(10)

For a complete end of order a the term JU is
C(a, W ) = 2(a − 1)2 /a − (a − 1)3 /W.

(11)

In particular (9) to (11), with the sizes in Theorem 1, give Mn exactly for all sufficiently
large n.
Proof. Each bridge contributes its cut term. Within an end, any pair having one exterior
vertex uses just the resistance to the root, and a pair outside uses none of that end.
This gives (9). Each summand in (6) is W/4 minus the squared difference of the two
masses divided by 4W . The differences are X − Y + 2(2i + 1 − L). The centered numbers
2i + 1 − L sum to zero and their squares sum to L(L2 − 1)/3. This proves (10).
Within a clique the resistance of each distinct pair is 2/a, since the Laplacian on
vectors of sum zero is aI. Write u = a − 1. There are u ordinary weights u and one
weight W − u2 . Twice the sum of pair products is 2u2 (W − u2 ) + u3 (u − 1) = 2u2 W − au3 .
Division by aW proves (11).
The relevant range. For graphs given by Lemma 3, put i = a − k and j = b − k. We
know H = o(k) by Lemma 2. Also 0 ≤ JU + JV = O(k), since each internal resistance is
O(1/k) and W = O(k 2 ). We next show how to improve these estimates without assuming
bounded offsets in advance.

8


Lluis Eriksson

Random walks on graphs

8 Locating the integer sizes
For H = o(k) use the following quantities, which keep the two effects of a missing edge
separate. The sum of the missing counts affects W and their difference affects the mass
imbalance.
s = i + j,
2

2

u = i + j − 3s + 2r + 2 − 2m,

δ = i − j,

d = r + 1 − s,

v = δ(s − 1) − 2(p − q),

L = k + d.

Then W = 2k 2 + 2sk + u and X − Y = 2δk + v. Put
P = 3δ 2 + 1,

Q = 3δv + 2d,

R0 = 3v 2 + 4(d2 − 1).

The bracket in (10) equals 4P k 2 + 4Qk + R0 . With Z = Q + (d − s)P , polynomial division
gives
(k + d)(4P k 2 + 4Qk + R0 ) − W (2P k + 2Z)
= (R0 + 4dQ − 4sZ − 2uP )k + dR0 − 2uZ.
The right side is O(kH 4 + H 5 ), since u, v, P = O(H 2 ), Q, Z = O(H 3 ) and R0 = O(H 4 ).
As W ∼ 2k 2 , substitution in (10) yields
12PL (X, Y ) = 6k 3 + 6(r + 1)k 2
+ (6r + 4 − 3Ar )k + 3du − 2Z + O(H 4 /k).

(12)

Indeed 3u + 6ds − 2P = 6r + 4 − 3Ar . In particular the discarded terms after the linear
one are O(H 3 ), uniformly for H = o(k).
Confinement. Suppose Mn − K(G) = o(n2 ) and apply Lemma 3, say with α = 1/100.
Compare to Bn (k, k), for which Ar = 0. By (12) and the end bound on the preceding
page,
Mn − K(G) ≥ kAr /4 − O(k + H 3 ).
(13)
For example 3i2 + (1 − 2r)i ≥ 2i2 − 9/4, and H 2 ≤ 4(1 + i2 + j 2 + m). Thus Ar ≥ H 2 /2 − 7.
Since H = o(k) the cubic error is o(kH 2 ). Thus H 2 = o(k), and if the deficit is O(k)
then H = O(1). In particular every maximizer has bounded offsets and boundedly many
missing edges. The bounds here are uniform by taking a contradicting sequence if they
fail.

9


Lluis Eriksson

Random walks on graphs

9 What a deleted edge costs
For H 2 = o(k), let t count the missing edges incident to a root, summed over the ends.
We claim
JU + JV = 3k + 3s/2 − 5 + t/2 + O(H 4 /k).
(14)
To see this consider the end of size a. Let F be the graph of its missing edges with
Laplacian LF . With ex denoting a coordinate vector, put zxy = ex − ey . On the space of
vectors of sum zero the end Laplacian is aI − LF . Its inverse gives the voltage drop for a
∑
T
unit injection at x and withdrawal at y. Since LF = xy∈E(F ) zxy zxy
has norm at most
2p = o(k), the geometric series gives, uniformly for distinct x, y,
RU (x, y) =

T
LF zxy
2 zxy
+
+ O(p2 /k 3 ).
a
a2

The remainder contributes O(p2 /k) to JU .
The first term. Write w = wU . Against the weights of (11) at the same W , the
ordinary vertices lose total mass at most 2p, transferred to the root. The term 2/a
∑
contributes (W 2 − wx2 )/(aW ), hence C(a, W ) + O(p/k) since the change in the sum of
squares is at most 8pW .
The second term. Each missing edge xy contributes exactly
W (wx + wy ) − (wx − wy )2
W a2

(15)

to this term. This follows by summing wi wj (zijT zxy )2 over unordered pairs. If neither
endpoint is the root, (15) is O(1/k). The root weight is W − (a − 1)2 + O(p) = k 2 + O(kH)
and ordinary weights are O(k). Hence a root edge contributes 1/2 + O(H/k). Summing
errors gives O(H 4 /k) for the two ends.
Finally 2(a − 1)2 /a = 2a − 4 + 2/a and
(a − 1)3 + (b − 1)3
2k 3 + 3(s − 2)k 2 + O(kH 2 )
=
= k + s/2 − 3 + O(H 2 /k).
W
2k 2 + 2sk + u
Combining these evaluations proves (14).

10


Lluis Eriksson

Random walks on graphs

10 Breaking the ties
By (12) and (14), for H 2 = o(k) we obtain
12K(G) = 6k 3 + 6(r + 1)k 2 + (6r + 40 − 3Ar )k
+ C∗ + O(H 4 /k),

C∗ = 3du − 2Z + 18s − 60 + 6t.

(16)

This formula holds for all the graphs described in Theorem 2, since m = o(k) ensures
connected ends by the norm bound. The integer Ar is nonnegative. Indeed its contribution
from one offset i is 3i2 + (1 − 2r)i, equal respectively to i(3i + 1), i(3i − 1) and 3i(i − 1).
For a maximizer, boundedness from (13) and comparison with i = j = m = 0 imply
Ar = 0 eventually. Its constant term is bounded. Subtracting (16) from the maximum
now gives the deficit in Theorem 2 since C∗ = O(H 3 ). This proves both directions, as
kH 2 = o(k 2 ) in the stated range.
Second place. In each residue class the two graphs in Theorem 1 have distinct values
within O(k) of the maximum by (16) and the table below. Any competitor for either
place has bounded H by (13). Thus only finitely many offsets and counts matter, with
a uniform O(1/k) remainder. For r = 0, 1 we need Ar ≤ 2, and for r = 2 only Ar = 0
matters. The three factorizations above give exactly the following list up to reflection.
The last column follows by substitution in (16).
r

(i, j)

(m, t)

Ar

C∗

0

(0, 0)
(0, 0)
(−1, 0)
(0, 0)

(0, 0)
(1, 1)
(0, 0)
(1, 0)

0
2
2
2

−60
−60
−62
−66

1

(0, 0)
(0, 1)
(0, 0)
(0, 0)

(0, 0)
(0, 0)
(1, 1)
(1, 0)

0
2
2
2

−48
−40
−54
−60

2

(1, 1)
(0, 0)
(0, 1)

(0, 0)
(0, 0)
(0, 0)

0
0
0

−20
−24
−34

Each row determines a single isomorphism class. For one deletion the ends have equal
size, so only root incidence matters. Reading the first two rows in each group and dividing
the difference in (16) by twelve proves Theorem 1.

11


Lluis Eriksson

Random walks on graphs

11 Exact calculations and scope
The argument is asymptotic in the structural steps. It gives no numerical starting order
for the two rankings. No finite computation is needed for these theorems.
An exact second value. In the case 3 | n the value in second place can also be
evaluated without a matrix inverse. For one deleted edge xy in an end of size a ≥ 3, the
inverse on the space of vectors of sum zero is
a−1 I +

T
zxy zxy
,
a(a − 2)

T
as is seen by multiplication using zxy
zxy = 2. Thus use the actual weights after deletion
and replace (11) for that end by

W 2 − wi2 W (wx + wy ) − (wx − wy )2
JU =
+
.
aW
W a(a − 2)
∑

Here X and W must also reflect the deletion.
Independent calculations. The accompanying integer and rational checks compare
the resistance and block formulas with direct hitting equations on 45 graphs. They
verify the cut bounds on all 27,475 connected labeled graphs of orders two through six.
For 12 ≤ n ≤ 90 the two predicted places hold among the 247,754 candidates in total
obtained from a, b ≥ 4 with at most one deletion, taking reflection into account. For each
r, |i|, |j| ≤ 2 and each end intact or missing one edge at or away from its root, the check
clears (16) by W a(a − 2)b(b − 2). The residual polynomial has degree at most nine before
cancellation. Interpolation at k = 6, . . . , 15 gives degree at most five in all 675 families.
Formal scope. The Lean 4.36.0 file Target.lean uses only Init. In particular
∑
∑
compressed_bound proves 27 x,y wx wy D(x, y) ≤ (s + l)3 x wx for the sum D of l
cut indicators under the side capacity hypotheses of Lemma 1. The pair sum here
is ordered. Other results cover the bridge sum, polynomial identities and the integer
comparisons. Graph reduction, electrical arguments, limit estimates and the resulting
extremal theorems are proved in the text.

References
[1] D. Aldous and J. A. Fill. Reversible Markov Chains and Random Walks on Graphs. Unfinished
monograph, 2002, recompiled 2014. Open Problem 6.13, p. 216.
[2] S. G. Aksoy, F. Chung, M. Tait and J. Tobin. The maximum relaxation time of a random
walk. Advances in Applied Mathematics 101 (2018), 1 to 14.
[3] J. Breen, S. Butler, N. Day, C. DeArmond, K. Lorenzen, H. Qian and J. Riesen. Computing
Kemeny’s constant for barbell type graphs. Electronic Journal of Linear Algebra 35 (2019),
583 to 598.
[4] N. Faught, M. Kempton and A. Knudson. A 1 separation formula for the graph Kemeny
constant and Braess edges. arXiv 2108.01061v1 (2021).

12
