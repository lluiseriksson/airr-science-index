# Average eccentricity and remoteness in connected graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0Y38DVA6AG9HK82T/](https://airr.science/papers/ARR-2026-0Y38DVA6AG9HK82T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0Y38DVA6AG9HK82T/ARR-2026-0Y38DVA6AG9HK82T-v1.pdf](https://airr.science/papers/ARR-2026-0Y38DVA6AG9HK82T/ARR-2026-0Y38DVA6AG9HK82T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0Y38DVA6AG9HK82T` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave187
- **AIRR-RATING-1.4 Screening:** 7.25/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260y38dva6ag9hk82t.v1](https://n2t.net/ark:/77985/a1arr20260y38dva6ag9hk82t.v1)

## How to Cite

> Lluis Eriksson (2026). Average eccentricity and remoteness in connected graphs. AIRR.SCIENCE, ARR-2026-0Y38DVA6AG9HK82T (v1). https://airr.science/papers/ARR-2026-0Y38DVA6AG9HK82T/

```bibtex
@article{arr_2026_0y38dva6ag9hk82t,
  author  = {Lluis Eriksson},
  title   = {{Average eccentricity and remoteness in connected graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0Y38DVA6AG9HK82T (v1)},
  url     = {https://airr.science/papers/ARR-2026-0Y38DVA6AG9HK82T/},
}
```

## Abstract

We prove the two numerical bounds of Conjecture 3 of Aouchiche and Hansen and correct the equality statement for odd order. The path uniquely maximizes average eccentricity minus remoteness at odd order. At even order the cycle is the unique maximizer and the path is the unique graph attaining the second largest value. We give a quantitative bound in terms of diameter and determine exactly when it is sharp. The extremizers for that bound are paths with equal cliques in place of their endpoints. We also solve the problem with an arbitrary nonnegative weight on remoteness at even order.

## Full Text

AIRR.SCIENCE · ARR-2026-0Y38DVA6AG9HK82T v1 [Mathematics] 18 Dec 2026

EXTREMAL GRAPH THEORY

Average eccentricity and remoteness
in connected graphs
Lluis Eriksson
Abstract. We prove the two numerical bounds of Conjecture 3 of Aouchiche and Hansen
and correct the equality statement for odd order. The path uniquely maximizes average
eccentricity minus remoteness at odd order. At even order the cycle is the unique
maximizer and the path is the unique graph attaining the second largest value. We give a
quantitative bound in terms of diameter and determine exactly when it is sharp. The
extremizers for that bound are paths with equal cliques in place of their endpoints. We
also solve the problem with an arbitrary nonnegative weight on remoteness at even order.

1 The conjecture
Let G be a finite simple connected graph on n ≥ 3 vertices. Write d for graph distance,
P
e(x) = maxy d(x, y) for eccentricity and T (x) = y d(x, y) for transmission. Put
D = max e(x),
x

R = max T (x),
x

e=

1X
e(x),
n x

ρ=

R
,
n−1

F = e − ρ.

Thus ρ is remoteness. Let εj be 0 for even j and 1 for odd j.
Theorem 1. Every graph other than a cycle satisfies
F (G) ≤ F (Pn ) =

n−2
εn
−
,
4
4n

with equality precisely for the path. For odd n the path also uniquely maximizes F over
all graphs. For even n the unique maximum is
F (Cn ) =

n(n − 2)
.
4(n − 1)

Aouchiche and Hansen [1, p. 101] proposed these parity bounds but specified the cycle
for equality in both. The printed odd expression (3n + 1)(n − 1)/(4n) − n/2 equals the
path value above. An odd cycle gives only (n − 3)/4. For instance P5 gives 7/10 and C5
gives 1/2. Sedlar [4, Theorem 4.2] already proved maximality of the path among trees
and computed its value. This also exposes the odd equality issue. The question here is
the bound for all connected graphs and the complete classification. For background see
[3, p. 2] and [2, Section 3].

1


Lluis Eriksson

Average eccentricity and remoteness

2 Counting vertices away from a diameter path
Fix a shortest path P = (p0 , . . . , pD ) with endpoints a, b at distance D. Subpaths are
shortest paths. We call a vertex peripheral if its eccentricity is D.
Lemma 2. For each 0 ≤ i ≤ D,
e(pi ) ≤ max{i, D − i, n − D}.
Proof. Suppose q = d(x, pi ) > max{i, D − i}. Then x lies outside P . In a tree of shortest
paths from x, follow the routes to a and b until they first hit P , say at pr and ps . We
have r < i < s. Indeed if r ≥ i, then q ≤ d(x, pr ) + r − i = d(x, a) − i ≤ D − i. The
argument for s is symmetric.
The two initial routes have a common part of length h followed by branches of lengths
α, β to pr , ps . Put L = α + β. Since P is shortest, s − r ≤ L. The union of the two initial
routes contains h + L − 1 vertices outside P , including x. Consequently
q ≤ h + min{α + i − r, β + s − i}
≤ h + (L + s − r)/2 ≤ h + L ≤ n − D.

(1)

This proves the claim.
x
h
β

α
a

pr

pi

ps

b

Figure 1. Each segment denotes a path. The common part may have length zero.

Two integer deficits.

Define
E=

X

(D − e(x)),

Q = 2R − nD.

x

Both are nonnegative. For any diametral pair a, b,
Q ≥ T (a) + T (b) − nD =

X(

)

d(a, x) + d(x, b) − D ≥ 0.

(2)

x

In particular
F =

D(n − 2) E
Q
− −
.
2(n − 1)
n
2(n − 1)

(3)

At fixed diameter an extra unit of E costs at least as much as an extra unit of Q. This
lets us count a vertex even when we do not know which of the two quantities it increases.

2


Lluis Eriksson

Average eccentricity and remoteness

3 A bound for long diameters
Theorem 3. Suppose 2D > n. Write
m = n − D,

k = min{2D − n, ⌊D/2⌋},

z = D − 2k.

Then
(

4n F (Pn ) − F (G)

)

≥ m2 − z 2 − εn .

(4)

When m ≥ 2 the right side is at least 2(m − 1).
Proof. By Lemma 2, each pi contributes at least min{i, D − i, k} to E. Hence, counting
by levels,
E ≥ B :=

k
X

(D + 1 − 2j) = k(D − k).

j=1

In particular every internal vertex of every diameter path is nonperipheral.
Each of the m − 1 vertices x outside P supplies one further unit to E + Q. Indeed, if
d(a, x) + d(x, b) > D, use its summand in (2). Otherwise a shortest path from a to b goes
through x, so D − e(x) ≥ 1. Thus
E ≥ B,

E + Q ≥ B + m − 1.

(5)

The strict inequality 2D > n matters in the second case. On an even cycle, for instance,
the internal vertices of both shortest paths between opposite vertices have eccentricity D.
On Pn the eccentricities are max{i, n − 1 − i}. Transmission is a sum of absolute
differences in the path index, hence convex and maximal at an endpoint, giving ρ = n/2.
P
2
This gives the stated path value since n−1
i=0 min{i, n − 1 − i} = ⌊(n − 1) /4⌋. Substitution
in (3) and 4B = D2 − z 2 give the identity
h

(n − 1) 4n F (Pn ) − F (G) − (m2 − z 2 − εn )
(

)

i

= 2(n − 2)(E − B) + 2n(E + Q − B − m + 1).

(6)

Both terms are nonnegative by (5).
Finally, z = max{εD , 2m − D}. If m ≥ 2, then D > m gives 0 ≤ z ≤ m − 1, proving
the last claim.
Consequence. If m = 1, the diameter path spans the graph and any extra edge would
shorten it. If m > 1, the score falls strictly below the path value. More quantitatively, if
√
F (G) ≥ F (Pn ) − η and 3D ≥ 2n, then m ≤ 4nη + 2 since z ≤ 1. Section 5 determines
every equality case of (4).

3


Lluis Eriksson

Average eccentricity and remoteness

4 The two shorter diameter regimes
Below half the order. If 2D < n, (3) gives F ≤ (n − 2)/4, strictly for even n. For odd
n we claim E + Q ≥ 1. Otherwise every vertex has an antipode at distance D, and (2)
forces d(a, x) + d(x, b) = D for every diametral pair a, b and every x. Taking x to be any
antipode of a shows x = b. The unique antipodes pair up the vertices, impossible for odd
n. The loss in (3) is therefore at least 1/(2(n − 1)) > 1/(4n), as required.
Lemma 4. If n = 2D and G is not a cycle, then E + Q/2 ≥ D − 1.
Proof. First suppose there is a spanning cycle. Number it cyclically starting at zero, with
a chord from 0 to s, 2 ≤ s ≤ D. For each 0 ≤ j < ⌊D/2⌋, the opposite vertices −j, D − j
have a route via the chord of length
j + 1 + |D − j − s| = max{D + 1 − s, 2j + 1 + s − D} < D.
All other vertices were already closer than D to each of the two. These disjoint pairs give
E ≥ 2⌊D/2⌋ ≥ D − 1.
Now suppose there is no spanning cycle. If all internal vertices of P are nonperipheral
then E ≥ D − 1. Otherwise choose an internal pi and an x with d(x, pi ) = D. Since
n − D = D, every inequality in (1) is tight, so
L = s − r,

h + L = D.

The two branches and the segment pr , . . . , ps form a cycle of length 2L. Together with P
and the stem to x they cover the graph. We have h > 0, since otherwise the cycle spans.
The two shortest routes from x give d(a, x) + d(x, b) = D + 2h, so Q ≥ 2h.
Only pi can be peripheral among the internal vertices of P . Indeed, for r ≤ j ≤ s an
internal pj sees the cycle within L and the stem except its tip within L + h − 1. Only the
vertex opposite the branch point on that cycle can be at distance L + h from the tip, so
this vertex must be pi . For 0 < j < r, the cycle is within r − j + L = s − j < D and the
stem within d(a, x) − j < D. The other side is symmetric. Vertices of P itself are always
closer than D to internal vertices. Hence E ≥ D − 2, which suffices.
Completion of Theorem 1. At n = 2D the cycle has E = Q = 0. Every other graph loses
at least (D − 1)/n by Lemma 4 and (3). This exceeds F (Cn ) − F (Pn ) = (n − 2)/(4(n − 1)).
The other diameters were settled above. For odd n, direct summation gives F (Cn ) =
(n − 3)/4.

4


Lluis Eriksson

Average eccentricity and remoteness

5 Sharpness at fixed diameter
Let H(D, s) be obtained from a path of length D ≥ 2 by replacing each endpoint with a
clique of s vertices. Each new vertex joins the former neighbor of its endpoint. The two
cliques have no edges between them. The order is D + 2s − 1.

Figure 2. In H(8, 3) each end triangle joins one vertex of the central path.

Theorem 5. For 2D > n, equality in (4) holds precisely when
2D − n ≥ ⌊D/2⌋,

m is odd,

(

)

G ≃ H D, (m + 1)/2 .

For these parameters the unique maximizer at fixed diameter has value
F (Pn ) − (m2 − εD − εn )/(4n).
Proof. Equality in (6) requires E = B and Q = m − 1. All vertices outside P are therefore
peripheral. The internal vertices of P are exactly the nonperipheral vertices. This holds
for every diameter path, so all such paths have the same internal vertices. They induce a
path, fixing their order up to reversal.
For D = 2 only P3 occurs here, and it gives equality. For D ≥ 3 each peripheral vertex
starts some diameter path. Hence it joins precisely one end of the internal path and no
other internal vertex. This splits the peripheral set into two nonempty classes. For D ≥ 4
no edge can cross between classes, since its endpoints would then be within two steps
of the opposite internal end instead of D − 1. All pairs across classes are therefore at
distance D, as they must traverse the entire internal path. For D = 3, n ≤ 5 leaves at
most three peripheral vertices. One class is a singleton, and every vertex of the other
class needs an antipode there, since vertices in one class are within two steps of each
other. This gives the same conclusion.
For any pair a, b across classes, the m − 1 other peripheral vertices each contribute
at least one in (2), with equality exactly when adjacent to the chosen endpoint in their
own class. Hence both classes are cliques and T (a) = T (b) = R. Their size difference
times D − 1 is, up to sign, the transmission difference. Thus they have equal size. Now
E = ⌊D2 /4⌋, forcing k = ⌊D/2⌋ since k(D − k) increases strictly up to that index.
Conversely, in the stated graph the two endpoint transmissions coincide and are
maximal. Indeed, along a diameter path each summand of T is an absolute distance to a
path index, or the distance to an end clique vertex outside the path, given by max{1, i}
or max{1, D − i}. All are convex in i. Every vertex lies on such a path and all endpoints
have equal transmission. Thus Q = m − 1 by summing the two rows, and E = B by the
path eccentricities. Equation (6) gives equality.

5


Lluis Eriksson

Average eccentricity and remoteness

6 Varying the weight on remoteness
The separation of the cycle from the rest of the graphs determines an entire family of
sharp bounds. Put Fλ = e − λρ and c = (n − 1)/n. For even n write Mn for the complete
graph with a perfect matching deleted.
Corollary 6. For odd n the path uniquely maximizes Fλ for 0 ≤ λ ≤ 1. For even n all
maximizers are given below.
Weight

Maximizers

Maximum

0≤λ<c

Pn

(3n − 2)/4 − λn/2

λ=c

Pn , Cn

n/4

c < λ < 2c

Cn

n/2 − λn2 /(4(n − 1))

λ = 2c

all graphs with E = Q = 0

0

2c < λ < n − 1

Mn

2 − λn/(n − 1)

λ=n−1

Mn , Kn

2−n

λ>n−1

Kn

1−λ

Proof. Always ρ ≤ n/2. Indeed, the jth smallest distance from a vertex to the other
vertices is at most j since no distance level is skipped. Summation proves the assertion.
For λ ≤ 1 write Fλ = F + (1 − λ)ρ. Theorem 1 and ρ(Pn ) = n/2 leave only the cycle to
compare at even order. The two affine functions meet at λ = c.
For larger weights use
(

Fλ = D 1 −

λ
2c

)

−

E
λQ
−
.
n
2(n − 1)

At 2c the cycle attains zero and precisely the stated graphs tie. Between 1 and 2c linear
interpolation gives strict preference for the cycle over every other graph, using uniqueness
at 1.
For λ > 2c the coefficient of D is negative. Among graphs other than Kn we have D ≥ 2,
and Mn has D = 2 and E = Q = 0. Conversely these three conditions force every vertex
to have a nonneighbor and transmission at most n, hence exactly one nonneighbor. So Mn
is the unique maximizer in that class. Comparing with Kn gives the last transition.
The zero value.
The condition E = Q = 0 says equivalently that each vertex a has
an opposite b with d(a, x) + d(x, b) = D for all x. Necessity follows from (2). Conversely
these opposite pairs are unique and partition the vertices. Summing distances to the pairs
gives T (x) = nD/2 for every x.

6


Lluis Eriksson

Average eccentricity and remoteness

7 Formal verification
The proofs above are independent of computation. The companion Lean development
proves the two numerical bounds and necessary equality conditions for all orders. We
give its precise model and the alternate count used for Lemma 2.
Metric model. The type Data contains a complete list of distinct vertices, a symmetric
integer metric, the maximum distance from each vertex, the diameter and a common upper
bound R on transmissions. For any x with d(a, x) + d(x, b) = d(a, b) it requires a segment
from a to b through x, indexed isometrically by the integers from 0 to d(a, b). Graph
distances have this property by concatenating shortest paths. The segment function has
arbitrary values outside the indicated range. The numerical results apply in particular
with R = maxx T (x).
A second proof of Lemma 2. Keep the notation q = d(x, pi ) > max{i, D − i}. Take
independent shortest paths f, g from x to a, b of lengths A, B, indexed from x. A point
f (j) lies outside P whenever
2j + i < A + q.
For if f (j) = pu , then u = A − j. If u ≥ i then q ≤ A − i, impossible. If u < i then
q ≤ j + i − u = 2j + i − A, also impossible. The corresponding test for g(j) replaces i, A
with D − i, B.
Set
⌊

l=

A+q−i+1
,
2
⌋

⌊

b0 =

A+B−D
+ 1,
2
⌋

u0 = max{0, q − 1 − l}.

Take f (j) for 0 ≤ j < l and g(j) for b0 ≤ j < b0 + u0 . The first range is valid by q ≤ A + i.
For the second, 2l ≥ A + q − i and 2b0 ≤ A + B − D + 2 give 2j < B + q + i − D whenever
that range is nonempty. This also gives j ≤ B since q ≤ B + D − i. A common vertex
would have the same index j on both paths and D ≤ A + B − 2j, contradicting j ≥ b0 .
Thus at least q − 1 vertices lie off P . This is the count in packing.
Degree at equality. In the equality case at even order the code also uses E = Q = 0.
Every vertex pi of a diameter path then has a unique antipode. For 0 < i < D that
antipode lies off the path, at distance D −i from a by (2) applied to the new pair. Together
with the path these vertices exhaust the 2D places, leaving exactly two at distance one
from a. Every vertex can serve as a.
Scope. Theorems odd_bound and even_bound use the positive scale 4n(n−1). Equality
forces a spanning isometric segment by odd_shape, or exactly two neighbors at distance
one per vertex by even_shape. A connected simple graph of degree two is a cycle.
Theorem stability proves (4) for any admissible k. The bridge from graphs to the
metric model, attainment, the stronger Lemma 4, the classification in Theorem 5 and the
weighted corollary are paper arguments.

7


Lluis Eriksson

Average eccentricity and remoteness

8 Exact checks and reproducibility
P

For an independent check let S = x e(x). The integer score used in enumeration is
4((n − 1)S − nR), with scale 4n(n − 1). The table reports the two largest distinct scores.
Each top score occurs in exactly one isomorphism class.
Order

Graphs

Scale

First

Second

Interval incidences

3

2

24

4

0

9

4

6

48

32

24

43

5

21

80

56

44

227

6

112

120

144

120

1695

7

853

168

204

172

17363

8

11117

224

384

336

292674

The generator starts from one vertex and adds a vertex with every nonempty set of
neighbors. Deleting a leaf of a spanning tree shows that every connected graph occurs.
Starting with degrees, the code refines vertex colors by multisets of neighbor colors, then
minimizes the adjacency string over permutations within final color classes. If a class
induces a clique or an independent set with identical external neighborhoods, every order
there gives the same string. Equal strings exhibit an isomorphism.
Distances are computed in successive layers. An interval incidence is an unordered
diametral pair a, b and a vertex v satisfying d(a, v) + d(v, b) = D. At all 312011 incidences
the check tests Lemma 2 at index d(a, v). It also checks (5), (6), the classification in
Theorem 5 in its range and Lemma 4 in its range. In particular at order eight, H(5, 2)
already gives equality in (4) without being a path.
The exact ledger is certificate.json. The Lean file Remoteness.lean uses only
Init in Lean 4.36.0. The companion Audit.lean lists the dependencies of all 48 theorems.
Neither the enumeration nor any external graph result is a premise of the proofs.

References
[1] M. Aouchiche and P. Hansen. Proximity and remoteness in graphs. Results and conjectures.
Networks 58 (2011), 95 to 102. doi 10.1002/net.20450.
[2] M. Aouchiche and B. A. Rather. Proximity and remoteness in graphs. A survey. Discrete
Applied Mathematics 353 (2024), 94 to 120. arXiv 2310.12777v2.
[3] P. Dankelmann, S. Mafunda and S. Mallu. Proximity, remoteness and maximum degree in
graphs. Discrete Mathematics and Theoretical Computer Science 24 (2022), issue 2, article 10.
arXiv 2201.09269v3.
[4] J. Sedlar. Remoteness, proximity and few other distance invariants in graphs. Filomat 27
(2013), 1425 to 1435. doi 10.2298/FIL1308425S.

8
