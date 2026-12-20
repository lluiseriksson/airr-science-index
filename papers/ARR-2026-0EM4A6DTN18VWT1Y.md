# How many slim triangles force congestion?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0EM4A6DTN18VWT1Y/](https://airr.science/papers/ARR-2026-0EM4A6DTN18VWT1Y/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0EM4A6DTN18VWT1Y/ARR-2026-0EM4A6DTN18VWT1Y-v1.pdf](https://airr.science/papers/ARR-2026-0EM4A6DTN18VWT1Y/ARR-2026-0EM4A6DTN18VWT1Y-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0EM4A6DTN18VWT1Y` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave133
- **AIRR-RATING-1.4 Screening:** 7.45/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260em4a6dtn18vwt1y.v1](https://n2t.net/ark:/77985/a1arr20260em4a6dtn18vwt1y.v1)

## How to Cite

> Lluis Eriksson (2026). How many slim triangles force congestion?. AIRR.SCIENCE, ARR-2026-0EM4A6DTN18VWT1Y (v1). https://airr.science/papers/ARR-2026-0EM4A6DTN18VWT1Y/

```bibtex
@article{arr_2026_0em4a6dtn18vwt1y,
  author  = {Lluis Eriksson},
  title   = {{How many slim triangles force congestion?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0EM4A6DTN18VWT1Y (v1)},
  url     = {https://airr.science/papers/ARR-2026-0EM4A6DTN18VWT1Y/},
}
```

## Abstract

Sample three independent vertices and route each pair along a shortest path. If a fraction p of the resulting triangles are δ slim, a ball of radius 5δ meets at least max{p2 /4, p−1/2} of the traffic. We use the path metric on the edges. The bound has no dependence on diameter, volume growth or degree. It holds even if one of the three vertices is fixed. In this rooted version the quadratic coefficient is optimal and the exact limiting minimum for 3/4 ≤ p ≤ 1 is p − 1/2. We also determine the asymptotic guarantee for a growing number of balls at small p for exact tripods. For three random vertices the exponent two is optimal even for uniform traffic on graphs of maximum degree three.

## Full Text

AIRR.SCIENCE · ARR-2026-0EM4A6DTN18VWT1Y v1 [Mathematics] 17 Dec 2026

METRIC GEOMETRY

/

NETWORKS

How many slim triangles force congestion?
Lluis Eriksson
Abstract. Sample three independent vertices and route each pair along a shortest path. If a
fraction p of the resulting triangles are δ slim, a ball of radius 5δ meets at least max{p2 /4, p−1/2}
of the traffic. We use the path metric on the edges. The bound has no dependence on diameter,
volume growth or degree. It holds even if one of the three vertices is fixed. In this rooted
version the quadratic coefficient is optimal and the exact limiting minimum for 3/4 ≤ p ≤ 1 is
p − 1/2. We also determine the asymptotic guarantee for a growing number of balls at small
p for exact tripods. For three random vertices the exponent two is optimal even for uniform
traffic on graphs of maximum degree three.

1 The congestion question
Problem 1.45 of the AIM workshop on the geometry of large networks [1], attributed to Krioukov
and Jonckheere, asks for precise negative curvature conditions forcing congestion. We consider
the statistical condition introduced by Li and Tucci [2]. Can a positive proportion of slim
triangles force a bounded ball to see a positive proportion of traffic, even as the diameter tends
to infinity?
For uniform traffic, the bound in [2, Theorem 3.2] has scale p2 n2 /(D2 M 3 ) for the busiest
vertex, with D the diameter and M the largest ball size at scale δ. For fixed degree and fixed δ,
the factor D2 leaves the question open. At the other end, Chepoi, Dragan and Vaxès [3] proved
a half traffic theorem under uniform thinness, including interception of all geodesics. Their
uniform hypothesis also supports much finer geometric conclusions.
We obtain a positive answer for each p > 0. The key is to follow the two paths out of a
common root until a ball of radius δ can no longer meet much of their distribution. A second
ball of twice that radius controls the cost of discarding pairs. This retains information about
where paths separate, which a count of triangle centers alone can miss.
Two constructions illustrate the role of the sampling rule. A line with private routes for
distant pairs gives the sharp constant at a fixed root. For three independent vertices we replace
the lines of a finite affine plane by cycles. Each line receives a small fraction of the traffic, yet
every collinear triple fitting on a short arc gives a tripod.
The distinction between prescribed and existential routing is essential. Even when almost
every triple admits a tripod, uniform splitting among shortest paths can send a vanishing
fraction through every bounded ball.

1


Lluis Eriksson

Slim triangles and congestion

2 Routing and the bounds
Work in a finite connected graph with positive edge lengths, including the interiors of its edges
in the metric. A route is a continuous rectifiable path, identified with its image when testing
intersections. Balls are closed. Take a probability measure µ on a finite set of terminals. Draw
X, Y independently from µ. Choose a geodesic P between them using a prescribed distribution
for that pair, invariant under reversing the pair and the path. Count both endpoints and use
the singleton for a repeated terminal. Define
⎧
⎨

k
[

⎩

j=1

Ck (R) = max P P ∩
z1 ,...,zk

⎫
⎬

B(zj , R) ̸= ∅ .
⎭

Thus traffic is measured by probability, and a route meeting several balls counts once. In
particular C1 measures the load of the busiest ball.
Take a root w and geodesics A from w to X and A′ from w to Y . Choose them independently,
conditional on their terminals, and independently of P . They may follow another routing rule.
A triangle is δ slim if each side lies within distance δ of the union of the other two. For the
rooted result it suffices to require this of A and A′ alone. Write p for any lower bound on the
probability of success.
Theorem 1. With R = 5δ we have
C1 (R) ≥ max{p2 /4, p − 21 }.

(1)

For δ = 0 we also have, for every positive integer k,
Ck (R) ≥ Lk (p) :=

⎧
⎨kp2 /4

kp ≤ 2,

⎩p − 1/k

kp ≥ 2.

(2)

For positive δ an arbitrarily small relative loss in the second bound suffices at radius Oε (δ log(2k)),
as specified in Section 5.
The same bounds hold with three independent terminals and p the probability of a slim
triangle using the prescribed routing rule on all sides. Indeed, condition on the first terminal
and use a root with conditional probability at least the average. The law of P stays the same.
Discrete convention. For a simple unweighted graph one may test only vertices of the three
paths and take integer δ. Then use vertex centers and R = 5δ + 1. At δ = 0 a clique has every
vertex triangle slim and vanishing maximum vertex load. For the edge metric version on a unit
graph with integer δ, a center in an edge can be replaced by an endpoint within distance 1/2.
Since distances from vertices to routes with vertex endpoints are integers, the bound then holds
at vertex radius 5δ.

2


Lluis Eriksson

Slim triangles and congestion

3 A farthest ball
We give a formulation that includes ties and partial traffic. Let I be a finite probability space
of arms with law ν. An arm Ai starts at w and ends at xi . One can take i to record both a
terminal and a route to it. Two indices are independent. For a pair (i, j) let Fij ∈ [0, 1] be the
fraction declared good. For each point z let Hij (z) ∈ [0, Fij ] be the good fraction captured by
the ball there. Both matrices are symmetric. The only condition on uncaptured mass is
Hij (z) < Fij

=⇒

there exists a route P from xi to xj missing B(z, R)
such that Ai ⊆ Nδ (Aj ∪ P ).

(3)

Here Nδ is the closed neighborhood. For Theorem 1 these fractions are conditional probabilities
given the indices. There are finitely many geodesics between terminals. For a set of centers we
credit at least the largest individual captured fraction in each cell. Write G = EF ≥ p.
Selection. Restrict to an active subset S ⊆ I without changing the weights. Fix 0 < s ≤ ν(S).
Among points on active arms at which the ball of radius δ meets at least mass s of active arms,
maximize d(w, z). The root is eligible and compactness gives a maximizer. In fact eligibility is
a finite union of closed conditions. Write t = d(w, z) and put
D = {i ∈ S : d(z, Ai ) ≤ δ},

E = {i ∈ S : d(z, Ai ) ≤ 2δ},

h = ν(D),

m = ν(E).

Here d(z, Ai ) is distance to the image of the arm. In the discrete convention use arm vertices
throughout. In either case s ≤ h ≤ m. Set Wij = Fij − Hij (z).
i∈E\D
w

i∈D

z

i∈S\E
The two neighborhoods sort arms by their closest approach to z.

Lemma 2. Every i ∈ E satisfies

j∈S νj Wij < s. Also Wij = 0 whenever i ∈ D and j ∈ S \ E.

P

Proof. For the second assertion take a point of Ai within δ of z. If there is a witness in (3),
this point must be within δ of Aj , as the route avoids the ball. This puts j in E.

3


Lluis Eriksson

Slim triangles and congestion

4 Counting missed traffic
For the first assertion take i ∈ E and a ∈ Ai with d(z, a) ≤ 2δ. Its depth d(w, a) lies between
t − 2δ and t + 2δ. If any Wij > 0, then d(z, xi ) > R, so the arm runs past depth t. Indeed,
otherwise d(a, xi ) ≤ 2δ and d(z, xi ) ≤ 4δ.
Choose b on this arm at depth t + ε, for ε > 0 small. Then
d(z, b) ≤ d(z, a) + |d(w, a) − t − ε| ≤ 4δ + ε.
Choose one witness per positive cell of this row. Compactness and finiteness allow ε so small
that every witness stays farther than δ from b. Thus every such Aj meets B(b, δ). The defining
maximality of t makes their total mass less than s. In the vertex convention use ε = 1, since
the endpoint has integer depth greater than t and R = 5δ + 1. This proves the lemma.
□
The linear estimate. Start with all arms and s = 1/2. Inside E the missed row mass is at
most 1/2. Outside E it is at most 1 − h ≤ 1/2 by symmetry and the second assertion. Averaging
proves C1 (R) ≥ G − 1/2.
The quadratic estimate. Delete E after crediting to z the captured good fraction on pairs
in S 2 with at least one endpoint in E. Count the missed fraction there by taking first the
rows in E, then the pairs pointing back from outside. The second term can use only E \ D on
reversal. The total loss is at most
sm + s(m − h) ≤ 2sm − s2 .
Missed entries

D

E\D

S\E

D
E\D
S\E

first
first
zero

first
first
second

zero
first
retained

(4)

The saving s2 pays for one selected ball. Retain the same s at every step. Stop when the
remaining mass u is less than s, losing at most u2 . If ℓ balls received credits a1 , . . . , aℓ , then
ℓs ≤ 1,

ℓ
X

aj ≥ G − 2s(1 − u) + ℓs2 − u2 ≥ p − 2s + ℓs2 .

(5)

j=1

The cells credited at different steps are disjoint, even if the balls overlap. For p > 0 take s = p/2.
Some ball receives at least p2 /4.

4


Lluis Eriksson

Slim triangles and congestion

5 Several balls
First suppose δ = 0. Now E = D. There is no second charge in (4), so the total missed
fraction is at most s(1 − u) + u2 ≤ s. Assume p > 0, as all conclusions are trivial otherwise.
Use s = min{p/2, 1/k}. If ℓ ≤ k, take every selected ball. The captured fraction is at least
p − s ≥ Lk (p). If ℓ > k, then s = p/2 and the k largest credits sum to at least ks2 by (5). This
proves (2).
Theorem 3. For 0 < ε < 1, take an integer J ≥ 2 such that (1 + ε/2)J−1 > k + 1. Then
(

Ck (2J + 1)δ

)

≥ (1 − ε)Lk (p).

In the vertex convention increase the radius by one.
Proof. Keep the farthest point rule at radius δ and the same threshold s. Let Ej denote the
active arms meeting B(z, jδ) and mj = ν(Ej ). Use the enlarged capture radius in the definition
of W . The outward argument for Lemma 2 now works for every i ∈ EJ . Indeed d(z, a) ≤ Jδ, so
the point just beyond depth t is within 2Jδ of z up to the small displacement. Also no missed
mass goes from Ej−1 to the complement of Ej for 2 ≤ j ≤ J.
There is some j ∈ {2, . . . , J} with
mj − mj−1 ≤ (ε/2)(mj + 1/k).
Otherwise mj + 1/k grows by a factor greater than 1 + ε/2 at each step from j = 1 to J,
contradicting mJ ≤ 1. Delete this Ej . The two charges sum to at most smj + s(mj − mj−1 ).
In particular (4) and (5) still hold since mj−1 ≥ s. This settles ℓ > k just as above.
For ℓ ≤ k, the second charges sum to at most (ε/2)s(1 − u + ℓ/k) ≤ εs. The first charges
together with the remainder cost at most s. We obtain p − s − εs, which is at least (1 − ε)Lk (p)
because s ≤ p − s and Lk (p) ≤ p − s.
□
Why the thin layer matters. The selection rule imposes a lower bound on the mass
removed at a step. A step may remove much more. In particular a branching point can collect
every remaining arm, leaving fewer than k credits to average. In that case the estimate on the
total second charge is the part of the proof that permits the full budget of k balls to be used
efficiently.

5


Lluis Eriksson

Slim triangles and congestion

6 Consequences for networks
Uniform pairs. For an unweighted graph on n vertices with uniform demand, let MR be the
largest number of vertices in a capture ball. Take vertex centers as in Section 2. If L is the
maximum load at a vertex in units of unordered distinct pairs, counting endpoints, then
2L + 1 ≥

n2
max{p2 /4, p − 1/2}.
MR

Indeed each vertex receives one diagonal unit under the ordered convention, and summing over
the ball can only overcount a route. If only distinct triples were tested, multiply their success
probability by (1 − 1/n)(1 − 2/n) before applying the theorem. For fixed maximum degree and
fixed δ, each fixed positive proportion therefore forces quadratic vertex load. The result holds
for arbitrary diameters.
Interception of every geodesic. Suppose for a fraction p of terminal triples every choice of
geodesics makes a slim triangle. Fix a root with at least this fraction and one arm per terminal.
Use Fij = 1 for successful triples and zero elsewhere. Credit a successful pair only when every
geodesic between its ends meets the ball. A single avoiding geodesic supplies (3). Consequently
the one ball bounds hold for compulsory interception. With several balls one can even count
only pairs for which some single ball in the collection meets every geodesic of the pair.
Imperfect routes. In the edge metric the same proofs allow arms of length at most their
endpoint distance plus a, at an additive cost a in the capture radius. Parametrize by length. At
parameter v the depth belongs to [v − a, v], by applying the endpoint bound to the remaining
path. For a point at distance at most jδ from z, its parameter lies in [t − jδ, t + jδ + a]. If
the endpoint has depth at most t, it is within 2jδ + a of z. Otherwise a point of depth t + η,
for small η > 0, has parameter in [t + η, t + η + a]. Its distance to z is at most 2jδ + a + η,
as required in the outward argument. Complementary routes need only satisfy the witness
condition. This extension uses finite path families.
Finding the centers. For explicit lists of arms in a unit graph and the vertex convention,
compute distances, scan the active arm vertices, and retain a deepest eligible one. Each deletion
removes at least one index. Computing the credits and sorting them also takes polynomial time
in the explicit input size. A list of all shortest paths can itself be exponentially large.

6


Lluis Eriksson

Slim triangles and congestion

7 Sharpness with a fixed root
We determine the small p coefficient and the entire interval 3/4 ≤ p ≤ 1. All examples in this
section use unique routes on the specified terminals and test the full condition on all three sides.
Take a line of length one rooted at its left end. At positions i/n, 1 ≤ i ≤ n, attach disjoint
spokes of length two leading to terminals. Give the terminals equal mass. For each pair of
positions farther apart than h, 0 < h ≤ 1, join their terminals by a private path of length 4 + h.
private path

root
short pair

backbone

A root path uses the backbone and a spoke, with length at most three. Between distinct
terminals the route through the backbone has length 4 + |i − j|/n. A private path wins exactly
when present. Any route continuing beyond a private path to a third terminal is longer than
five. A triangle with the root is a tripod precisely for pairs within h, including the diagonal.
Otherwise the private path has an uncovered interior. Thus by counting grid points in a band,
pn = 2h − h2 + O(1/n).
A point off the backbone carries at most 2/n of all traffic. A backbone point z carries, up to
O(1/n), twice the area of
{(x, y) : 0 ≤ x ≤ z ≤ y ≤ 1, y − x ≤ h}.
These errors are uniform in z, h, since the boundaries consist of a bounded number of segments
of bounded length. For fixed gap v = y − x, the admissible interval of x has length min{v, 1 −
v, z, 1 − z}. The midpoint maximizes every slice. Integrating gives
C1 (0) =

⎧
⎨h2 + O(1/n)

h ≤ 1/2,

⎩2h − h2 − 1/2 + O(1/n)

h ≥ 1/2.

Uniform demand in degree three. Round h down to a multiple of 1/n and multiply lengths
by n. At each terminal add a binary tree of depth b = ⌈log2 n⌉ by a single edge. Move the
private paths to distinct leaves, shortening each by 2b + 2 to keep distances unchanged. Indeed
two private crossings alone cost at least 8n − 4b − 4 > 5n for large n, while a single crossing
must use its two access paths when joining its designated terminals. Other terminal pairs would
require an additional spoke traversal. Attach an identical tree of size n6 and maximum degree
three at each terminal by its third edge, using a leaf. The earlier O(n3 ) vertices then have
negligible mass. Uniform endpoints in these trees induce uniform terminals, and a point in one
tree carries at most 2/n. Thus the limiting estimates persist.

7


Lluis Eriksson

Slim triangles and congestion

8 The cost of covering a band
For h ≥ 1/2 the last display gives pn − 1/2 + O(1/n) and realizes every limiting density from
3/4 to one. For a prescribed lower bound p < 1 one may first take 2h − h2 slightly above p,
then let it decrease to p. At p = 1 take h = 1. For h → 0 and nh2 → ∞ we get C1 (0)/p2n → 1/4.
Thus even allowing the ball to capture traffic from failed triangles leaves the rooted constant
optimal. Multiplying all lengths by an arbitrarily large common factor gives the same limits for
any fixed test and capture radii. Indeed a small ball then meets at most one junction and the
private path midpoints remain far from the arms.
Proposition 4. As p → 0, the infimum of Ck (0) under the rooted hypothesis with success
probability at least p is (1 + o(1))Lk (p), uniformly in k ≥ 1.
Proof. Write p0 = 2h − h2 . For fixed p, k choose p0 > p and pass to the limit in the band
examples. We may then decrease p0 to p. The union bound gives the upper estimate kh2 in
the limit. For a second bound, insert k cuts on the backbone, with gaps of lengths g1 , . . . , gk+1
summing to one. Off the backbone the contribution of k points is at most 2k/n, so extra cuts
may be inserted freely for the upper bound. Short pairs inside individual gaps escape all the
cuts. Their limiting mass is at least
X

(

)

fh (gj ) ≥ (k + 1)fh 1/(k + 1) ,

fh (x) = x2 − (x − h)2+ .

j

This follows by integrating the band on a square and using convexity. The grid error is
O((k + 1)/n) uniformly over the cuts, including endpoints on cuts. If kp ≤ 2, use kh2 at p0 = p
and 4h2 /p2 = (1 − h/2)−2 . If kp ≥ 2, then h ≥ p/2 ≥ 1/k. The second bound gives at most
p − 1/(k + 1), differing from Lk (p) by 1/(k(k + 1)). Since Lk (p) ≥ 1/k in this range, the relative
error is at most 1/(k + 1) ≤ p/2. Apply Theorem 1 for the lower bound.
□
For example, to intercept a fixed fraction α of the guaranteed mass p, the leading number of
balls is 4α/p for 0 < α ≤ 1/2 and 1/((1 − α)p) for 1/2 ≤ α < 1. These follow by inverting the
two increasing branches at fixed relative slack and rounding to integers.

8


Lluis Eriksson

Slim triangles and congestion

9 Three random vertices
The preceding example gives special status to one root. For three independent terminals one
must distribute the traffic from all possible roots at once. The following construction separates
the two questions.
Theorem 5. There are finite simple connected graphs of maximum degree three with uniform
demand on all vertices in which the probability p of a metric zero slim triangle tends to zero and
C1 (0)
4
−→ .
p2
9
This holds for any choice of geodesic routing, including uniform splitting. Consequently no
smaller exponent than two is possible. The best unrooted quadratic coefficient lies between 1/4
and 4/9.
The incidence calculation. Take an odd prime q and the q 2 points of the affine plane over
Fq as labels. Its q(q + 1) lines are the graphs y = ax + b and the vertical lines x = b. Every
two distinct labels determine exactly one line. On each line place its q labels at the vertices
of a separate unit cycle in cyclic order of the free coordinate. We arrange below that between
distinct labels the route goes to their common line and follows the shorter arc. The rest of the
route lies in trees attached to the cycle.
For three different collinear labels the triangle is a tripod precisely when all three positions
fit inside an arc of length d = (q − 1)/2. Otherwise the three shorter arcs partition the cycle, so
an interior point of any one is absent from both others. A fitting triple has a unique clockwise
( )
first position after the gap longer than d. Thus exactly q d2 unordered triples fit on each line.
For three noncollinear labels the arcs belong to three different cycles and the test fails. The
probability contribution for independent uniform labels is therefore
6q(q + 1)q d2
3(q + 1)(q − 1)(q − 3)
Pq =
=
.
q6
4q 4
( )

(6)

For an individual cycle vertex, the number of ordered pairs of distinct labels whose arc uses
that vertex, including its ends, is
Tq = 2

d
X

(j + 1) =

j=1

(q − 1)(q + 5)
.
4

(7)

Indeed, for each direction there are j + 1 possible starts of an arc of length j containing a
specified vertex. Such a vertex gets Tq /q 4 of the total traffic just from distinct labels.
A sharp point for the linear estimate. On the odd cycle alone with uniform vertex
( )
demand, the same count gives slimness probability 6 d2 /q 2 + O(1/q) → 3/4. The error allows
repeated vertices. Its maximum point load is (Tq + 1)/q 2 → 1/4. Thus even with three random
vertices the second term of (1) can be tight at a density strictly below one.

9


Lluis Eriksson

Slim triangles and congestion

10 Implementing the incidence calculation
Make q 2 terminal copies of each label. Give each copy its own binary tree with q + 1 designated
leaves at common depth ⌈log2 (q + 1)⌉, one per incident line. At each cycle vertex attach by
one edge a binary tree with q 2 designated leaves at depth ⌈log2 (q 2 )⌉, one per copy of that label.
Take full binary trees and leave surplus leaves unused. Join corresponding leaves of the two
kinds of trees by a separate path of 10q unit edges. Call these paths connectors. Use the root
of each copy tree as a terminal. All degrees are at most three.
Why the arcs govern shortest paths. Removing connector interiors leaves the copy trees
and the decorated cycles as separate components. A simple route between different copies uses
a positive even number of connectors. Two suffice, since each pair of labels lies on a line. The
candidate length is at most
20q + 2⌈log2 (q + 1)⌉ + 2⌈log2 (q 2 )⌉ + 2 + d < 40q
for q ≥ 3. Thus a shortest path uses exactly two. For distinct labels the line is forced and the
odd cycle gives a unique shorter arc. In a collinear triple the two arms from each terminal to
that cycle coincide up to the cycle. This justifies the tripod test in Section 9.
For different copies of the same label, each possible common line offers a route through
its tree at that label. Within that tree the unique path between the leaves wins over any
excursion to the cycle. Repetitions among three independent labels have probability at most
3/q 2 . Consequently p = Pq + O(1/q 2 ) for uniform copies.
Off the cycles a copy tree or connector sees at most 2/q 4 traffic, since its particular copy
must be an endpoint. A tree at an incidence sees at most 2q/q 4 since one endpoint has its label
and the other lies on its line. An edge interior sees no more traffic than an endpoint. Thus the
maximum load is Tq /q 4 + O(1/q 3 ) as q grows.
Uniform vertices. Attach a further identical binary tree with between q 6 and 3q 6 vertices
by a single edge at each copy root. Each copy accounts for O(q 2 ) earlier vertices on average,
including connectors and its share of the decorated cycles. A uniform vertex is therefore in these
new trees except with probability O(1/q 4 ). Inside them the copy is uniform. A path between
trees must use the corresponding roots. A new tree itself sees at most 2/q 4 of conditional traffic.
In particular
3
1
p=
+ O(1/q 2 ),
C1 (0) = 2 + O(1/q 3 ).
4q
4q
□

This proves Theorem 5.

10


Lluis Eriksson

Slim triangles and congestion

11 Path choice and the converse
The incidence example shows why testing at a typical root matters for sharpness. Two further
examples isolate the role of the routing law. They also have degree at most three and uniform
vertex demand.
Proposition 6. A fraction tending to one of all triples can admit a simultaneous choice of
geodesics forming a tripod while under uniform splitting the maximum load of any fixed radius
ball tends to zero. Conversely, a single vertex can carry asymptotically at least half the traffic
while the probability of a slim triangle tends to zero at every fixed scale.
Construction. Take a full binary tree of height b with n = 2b leaves. Place a terminal at
the end of a new stem of length n from each leaf. The tree distances Dij for i ̸= j lie between
2n + 2 and 2n + 2b. Attach by one edge to each terminal a binary tree of depth 2b with ports
for n private links to each other terminal. For each unordered pair use matching distinct ports.
A private link of total length Lij between terminals consists of two access paths of length 2b + 1
and a fresh path of length Lij − 4b − 2 joining the ports. Use large b.
Set Lij = Dij for all pairs. Between terminals there are precisely n + 1 shortest paths per
distinct pair. To check this, two private crossings alone cost at least 4n − 8b − 4, and a private
crossing combined with traversal between different terminals through the first tree costs at least
4n − 4b − 2. Both exceed 2n + 2b. The only remaining possibilities are the original tree route
or a single private connection. Tree routes always form tripods. Under uniform splitting the
original tree interiors see at most 1/(n + 1) of traffic, and other vertices see at most 2/n since
they require a specified endpoint.
Now provide private links only within the two halves below the first root, setting Lij = 2n.
The same length comparison forces cross pairs through that root and pairs within a half onto
private connections. Every triple of distinct terminals has a pair within a half. A midpoint of
its private crossing is at distance at least n − 2b − 1 from the other sides, since that crossing
has no internal exits. Cross pairs have probability 1/2.
In both versions attach an identical binary tree of size between n6 and 3n6 at each terminal
by a single edge. Its three incident edges now lead to the stem, the port tree and the new
tree. The earlier graph has O(n4 ) vertices. As in Section 10, uniform vertices in distinct new
trees give the asserted limits. A fixed radius ball has bounded size in degree three, so the first
example also has vanishing ball load.
□

11


Lluis Eriksson

Slim triangles and congestion

12 Checks and scope
Finite proof. The accompanying Lean proof treats the vertex convention with arbitrary
integer δ, arbitrary finite lists of arms and symmetric integer matrices. With N list entries and
0 ≤ H ≤ F ≤ B entrywise, denote the ordered sums of F and H(z) by g and hz . It proves each
of the following inequalities for some center, possibly different in the two cases.
g 2 ≤ 4BN 2 hz ,

2g ≤ 2hz + BN 2 .

The only geometric data beyond distances and unit speed rooted paths are the avoiding witnesses
in (3). List repetitions and a common entry denominator suffice for rational probabilities. The
proof of the quadratic inequality uses the integer threshold 1 + ⌊g/(2BN )⌋ when g > 0. Real
lengths, the probability interpretation, multiple balls and the extremal families are proved in
the text.
A finite example of the second charge. Take five columns of height 18 from a common
root with horizontal edges between adjacent columns at levels 1 through 9. Continue only the
link between columns four and five through level 18. Give the five tips equal mass. At vertex
slimness one, with threshold 3/5, select column two at level 9. Independent uniform routing
gives the following ordered masses.
Good

Inner

Deleted

Credited

Missed on deletion

Second charge

13/25

3/5

4/5

6/25

6/25

1/25

In particular the outer ring can contribute genuine loss. The checks also enumerate the 772
connected labeled graphs on one through five vertices, testing all 3807 roots with independent
uniform routing and the metric zero test. These are consistency checks on the proof.
Remaining questions. The best coefficient for three independent terminals and the smallest
sufficient capture radius remain open here. The bounds above give a sufficient statistical
condition for congestion in the sense of [1].

References
[1] D. Krioukov and E. Jonckheere. Problem 1.45 in Geometry of large networks. American Institute of
Mathematics, Palo Alto, 2011.
[2] S. Li and G. H. Tucci. Traffic congestion in expanders and (p, δ) hyperbolic spaces. Internet
Mathematics 11 (2015), 134 to 142.
[3] V. Chepoi, F. F. Dragan and Y. Vaxès. Core congestion is inherent in hyperbolic networks. arXiv
1605.03059, 2016.

12
