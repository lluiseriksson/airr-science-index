# Extremal Wiener ratios of iterated line graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1HHMPRFC178B58JG/](https://airr.science/papers/ARR-2026-1HHMPRFC178B58JG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1HHMPRFC178B58JG/ARR-2026-1HHMPRFC178B58JG-v1.pdf](https://airr.science/papers/ARR-2026-1HHMPRFC178B58JG/ARR-2026-1HHMPRFC178B58JG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1HHMPRFC178B58JG` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave210
- **AIRR-RATING-1.4 Screening:** 7.60/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261hhmprfc178b58jg.v1](https://n2t.net/ark:/77985/a1arr20261hhmprfc178b58jg.v1)

## How to Cite

> Lluis Eriksson (2026). Extremal Wiener ratios of iterated line graphs. AIRR.SCIENCE, ARR-2026-1HHMPRFC178B58JG (v1). https://airr.science/papers/ARR-2026-1HHMPRFC178B58JG/

```bibtex
@article{arr_2026_1hhmprfc178b58jg,
  author  = {Lluis Eriksson},
  title   = {{Extremal Wiener ratios of iterated line graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1HHMPRFC178B58JG (v1)},
  url     = {https://airr.science/papers/ARR-2026-1HHMPRFC178B58JG/},
}
```

## Abstract

. How much can the sum of distances in a graph change when its edges become vertices, repeatedly? We prove that the complete graph uniquely maximizes the ratio of the resulting sum to the original sum at every positive iteration. For iterations at least three, the path uniquely minimizes the ratio. This settles the remaining assertions of a conjecture of Hriňáková, Knor and Škrekovski. The main lower estimate is sharp. If a connected graph on n vertices contains a cycle and is not itself a cycle, its third iterate gains more than 41n^2/84 in total distance. We determine every minimizer of this gain for n 200. Each consists of a cycle with a single path attached. The path occupies asymptotically 8/21 of the order.

## Full Text

AIRR.SCIENCE · ARR-2026-1HHMPRFC178B58JG v1 [Mathematics] 20 Dec 2026

Extremal Wiener ratios of iterated line graphs
Lluis Eriksson
Abstract. How much can the sum of distances in a graph change when its edges become
vertices, repeatedly? We prove that the complete graph uniquely maximizes the ratio of the
resulting sum to the original sum at every positive iteration. For iterations at least three, the
path uniquely minimizes the ratio. This settles the remaining assertions of a conjecture of
Hriňáková, Knor and Škrekovski. The main lower estimate is sharp. If a connected graph on n
vertices contains a cycle and is not itself a cycle, its third iterate gains more than 41n2 /84
in total distance. We determine every minimizer of this gain for n ≥ 200. Each consists of a
cycle with a single path attached. The path occupies asymptotically 8/21 of the order.

1 The conjecture
All graphs are finite, simple and connected unless an iterate is empty. Let L(G) have the edges
of G as vertices, with incidence as adjacency. Write L0 (G) = G, and set
W (G) =

∑

dG (x, y),

Wk (G) = W (Lk (G)),

Rk (G) =

{x,y}⊆V (G)

Wk (G)
.
W (G)

The sum runs over unordered pairs of distinct vertices. The empty graph has index zero and
stays empty. We take ratios only for n = |V (G)| ≥ 2.
Dobrynin and Mel’nikov [1] proposed studying the extremes of this ratio. Knor, Škrekovski
and Tepeh [5, Conjecture 7.13, p. 338] recorded the prediction of Hriňáková, Knor and
Škrekovski in 2016. For each k ≥ 2 and large n, the predicted extremes were the complete
graph above and the path below. The proposers subsequently proved the tree minimum for
k ≥ 3 [3, Corollary 1.11]. At k = 2 the proposed minimum is false even for trees [2].
Theorem 1. Let G have order n ≥ 2. For every k ≥ 1, Rk (G) ≤ Rk (Kn ), with equality
precisely for Kn . For every k ≥ 3, putting b = max{n − k, 0}, we have
Rk (G) ≥ Rk (Pn ) =

b3 − b
,
n3 − n

with equality precisely for Pn . If n ≥ 7 and k ≥ 2, deleting one edge from Kn gives the unique
second largest ratio up to isomorphism.

1


Lluis Eriksson

Extremal Wiener ratios

2 Where the lower bound comes from
Write F (c, j) for a cycle of length c ≥ 3 with a path of j ≥ 1 edges attached at one end. Put
∆(G) = W3 (G) − W (G). The following theorem measures the separation between graphs with
a cycle and trees in the lower bound argument.
Theorem 2. If G contains a cycle but is not a cycle, then
∆(G) >

41 2
n .
84

(1)

The constant is best possible. For n ≥ 200 the minimizers of ∆ in this class are exactly the
graphs F (n − j, j) for j nearest to (8n + 12)/21 among integers of the same parity as n. There
are two choices precisely when n ≡ 9 (mod 42). The minimum is
41n2 + 186n + 1872 + minj≡n (2) (21j − 8n − 12)2
.
84
In fact, for any sequence of such graphs with n → ∞, ∆(G)/n2 → 41/84 if and only if
eventually they have the form F (n − j, j) with j/n → 8/21.
By convexity of k 7→ Wk (G), proved by Knor, Potočnik and Škrekovski [4, Theorem 1.2],
the average of its first k successive increments is nondecreasing. Thus for k ≥ 3 in Theorem 2,
Wk (G) − W (G) ≥

k
41k 2
∆(G) >
n .
3
252

(2)

In particular the only graphs containing a cycle that preserve their index at any such iteration
are cycles. This is the cyclic equality question recorded in [5, Conjecture 7.26, p. 341].
Proof of the minimum in Theorem 1 given Theorem 2. A cycle preserves its index.
Equation (2) handles every other graph containing a cycle. The path has ratio strictly below
one since W (Pn ) = (n3 − n)/6 and each iteration removes one vertex until the path disappears.
For trees at k = 3, strictness away from the path follows from Theorems 1.8, 1.9 and 1.10 of
[3]. For k ≥ 4, Theorem 1.6 there gives ratio greater than one away from paths and the claw.
The claw has ratio 1/3 while the path of order four has ratio zero. This proves the assertion.□
Why three iterations matter. A vertex of L3 (G) corresponds to two incident edges in
L(G), so it has a distinguished centre in L(G). Branches give multiple copies of some centres.
They pay for the loss of centres at the tips of long paths. We first prove the upper bound,
which uses a different feature of iteration.

2


Lluis Eriksson

Extremal Wiener ratios

3 Comparison with a dense graph
For distinct edges e, f of a graph B we use the elementary identity
dL(B) (e, f ) = 1 +

min dB (u, v).

(3)

u∈e, v∈f

A shortest path between the endpoint sets gives the upper estimate. In the reverse direction,
the successive shared endpoints along an edge chain give a walk after consecutive repetitions
are removed.
Let G be a connected spanning subgraph of B. Each iterate of G embeds naturally in
the corresponding iterate of B, by sending an edge to the same pair of endpoints. Given
x ∈ Lk (B), take both endpoints and repeat this operation on the resulting sets. Write Si (x)
for the set obtained in Li (B), with Sk (x) = {x}. Put S(x) = S0 (x). For vertices coming from
G all these sets agree in the two graphs. For k ≥ 1 each bottom set contains an edge of B.
Lemma 3. For each vertex x of Lk (B), k ≥ 1, choose a probability distribution wx supported
on S(x). Assume that whenever S(x) and S(y) are disjoint, every vertex of positive weight for
x is adjacent in B to every vertex of positive weight for y. If

x wx (u) ≤ A at every vertex u

∑

of B, then
Wk (G) ≤ Wk (B) + A2 W (G) − W (B) .
(

)

(4)

Consequently, if A2 W (B) < Wk (B), every proper connected spanning subgraph has strictly
smaller ratio than B.
Proof. For distinct x, y in the smaller iterate, apply (3) until the first intersection of their sets,
descending from level k. Each disjoint level adds one and takes a minimum over the next
two sets. An intersection at level i gives distance k − i in both graphs. With no intersection
the distance in G at the top is k + minu∈S(x),v∈S(y) dG (u, v), and in B it is k + 1. Therefore,
writing E(u, v) = dG (u, v) − dB (u, v) ≥ 0, we have
dLk (G) (x, y) − dLk (B) (x, y) ≤

∑

wx (u)wy (v)E(u, v).

u,v

Indeed, in the disjoint case all sampled pairs have dB (u, v) = 1. Sum over ordered pairs,
allowing equal entries. Bound the host distances and the right side by extending both sums to
every vertex of Lk (B). Interchanging sums bounds the latter by A2

∑

u,v E(u, v). Divide by two.

A proper subgraph increases W strictly, proving the last assertion by cross multiplication.

3


Lluis Eriksson

Extremal Wiener ratios

4 The first two maxima
Complete host. Take B = Kn . Use equal weights on the distinct members of each S(x).
The permutation group on the original vertices preserves this rule and acts transitively on
the original vertices. Hence every load is M/n, where M = |V (Lk (Kn ))|. For n ≥ 4 we have
M > n at every positive iteration. Indeed L(Kn ) has

(n)
2

vertices and degree 2(n − 2), and a

regular graph of degree d ≥ 2 produces a regular graph of degree 2d − 2 with at least as many
vertices. Thus

(

Wk (Kn ) ≥

M
2

)

(

>

M
n

)2 ( )

n
.
2

Lemma 3 proves the maximum, including uniqueness. For n = 2 there is only one graph.
For n = 3 the triangle preserves its index and the path strictly decreases it. At k = 1 the
maximum recovers the result of Sedlar and Škrekovski reported in [6, Theorem 73].
The comparison also measures the deficit. If G lacks t edges and n ≥ 4, then
(
)
t
Rk (Kn ) − Rk (G) ≥ Rk (Kn ) − M 2 /n2 (n)
.
2 +t

This follows from (4) and W (G) ≥ n2 + t.
( )

One missing edge. Let B be Kn with edge uv deleted, n ≥ 7. Each bottom set contains a
vertex outside {u, v}, since it contains an edge. Use uniform weights on these outside vertices
within the set. They form part of a clique and satisfy the adjacency condition of the lemma.
Symmetry gives A = M/(n − 2) with M = |V (Lk (B))|.
Write Dk for the maximum degree of the iterate. In any graph of order M at most M Dk /2
pairs are adjacent. Therefore
2Wk (B)
Dk + 2
≥2−
.
2
M
M
At k = 2 we have M = (n − 2)(n2 − n − 4)/2, by summing

(d(v))
2

in B, and D2 ≤ 4n − 10.

Thereafter M at least doubles at each step since the minimum degree is at least four, while
Dk + 2 at most doubles. Thus for k ≥ 2,
2−

Dk + 2
8
34
44
n(n − 1) + 2
≥2− 2
≥
>
≥
.
M
n −n−4
19
25
(n − 2)2

The final fraction equals 2W (B)/(n − 2)2 and decreases for n ≥ 7. Every noncomplete graph
is a spanning subgraph of a copy of B. Lemma 3 now gives the second maximum.

4

□


Lluis Eriksson

Extremal Wiener ratios

5 The cost of passing to edges
We turn to Theorem 2. Throughout the lower bound proof G contains a cycle and is not a
cycle. Put H = L(G) and m = |E(G)| ≥ n. Write dv for degrees in G, b for the number of
leaves and
s=

∑

max{dv − 2, 0},

s − b = 2(m − n).

v

Thus s ≥ 1 and b ≤ s. Each leaf determines a path back to the first vertex of degree at least
three, with all internal vertices of degree two. Call this a tail. Distinct tails have disjoint edges.
Among them write the lengths at least two as t1 + 1, . . . , tp + 1. Use the notation
L=

∑

ti ,

Q=

∑

i

t2i ,

E = W (G) − W (H).

i

Here L without an argument denotes a number. We have p ≤ b, L ≤ m and L2 ≤ pQ.
Lemma 4. We have 2E ≤ m2 − Q. If s = 2 and p > 0, then E ≤ m2 /4. If s = p = 3, then
E ≤ m2 /3.
Proof. Choose a spanning tree and add one further edge. Orient the unique cycle cyclically,
and every remaining edge of this spanning subgraph towards the cycle. Assign each vertex
its outgoing edge. The assignment is injective. For distinct assigned edges, (3) shows that
distance decreases by at most one. Two vertices on the same tail, excluding the branch at
its base, preserve their distance exactly. All these edges are bridges. Unassigned edges only
increase the sum, so
( )

E≤

(

∑ ti + 1
n
−
2
2
i

)

≤ (m2 − Q)/2.

In either special case the identity s − b = 2(m − n) forces b = s and m = n. There is one
cycle, of length c. Let B = m − c count the vertices off it. Cycle pairs preserve distance. Each
vertex off the cycle loses exactly ⌊c/2⌋ in its sum to the cycle. Indeed, for a vertex at depth i
attached at root z, its edge in H has distance i + minv∈f dG (z, v) to each cycle edge f by (3).
The sum of the minima is ⌊c2 /4⌋ − ⌊c/2⌋.
Partition the B vertices into b chains by assigning each to a descendant leaf, allowing the
vertex itself. Pairs in one chain preserve distance. By the sum of squares inequality at most
(1 − 1/b)B 2 /2 pairs are across chains. Hence
E ≤ 12 cB + (1 − 1/b)B 2 = 21 (mB − B 2 /b) ≤ 21 (1 − 1/b)m2 ,
(

)

where the quadratic is nondecreasing on 0 ≤ B ≤ m for b ≥ 2.

5


Lluis Eriksson

Extremal Wiener ratios

6 Centres and the third iterate
A vertex of L2 (H) = L3 (G) is a path of two edges in H, specified without an orientation.
Project the path to its middle vertex in H. Adjacent paths share an edge, so their centres
coincide or are adjacent. Consequently projection never increases distance. The number of
vertices above e = uv in H is
(

)

dH (e)
,
2

dH (e) = du + dv − 2.

We use the usual centre representation as in [4, Section 2].
Lemma 5. One can choose m distinct vertices of L3 (G) whose projected sum of distances in
H is exactly W (H) − mL + Q. At least D = 4s + p further vertices remain.
Proof. The only empty fibres are at the last edges of the p long tails. Choose one vertex from
each nonempty fibre. For a missing edge at a tip choose a second vertex over the first edge
of the same tail, numbering edges from the branch. This is possible since the first edge has
degree at least three in H. Call the m chosen vertices labels.
one label moves t steps
e0

e1

e2

e3

e4

A tail in H for t = 4. The first edge receives two labels and the last receives none.

Regard this as moving one point of H from et to e0 on each tail. Distances from that point
to the m − 1 − t outside points drop by t. Its sum to the other points on the tail falls from
t(t + 1)/2 to (t − 1)t/2. This gives t(m − t) in total, even if other tails have already been
processed. Summing yields the claimed projected sum.
For dH (e) = 2 + r, r ≥ 0, the first choice leaves r(r + 3)/2 ≥ 2r spare vertices. Summing
positive r counts the contribution dv (dv − 2) of each branch vertex and subtracts one for each
leaf adjacent to a branch. Leaves at the long tips have negative r on their edges and contribute
nothing to this sum. Hence the sum of positive r is at least 3s − (b − p). After the p second
choices at least 6s − 2b + p ≥ D remain.

6


Lluis Eriksson

Extremal Wiener ratios

7 How far the spare vertices must be
Fix D of the remaining vertices and call them spares. Define
U = E + mL − Q,

a = s + 2,

C = D (p + 1)2 + a(p + D) .
(

)

By Lemma 5, the label pairs alone contribute at least W (G) − U . We give two lower bounds
for the contribution from the spares.
Lemma 6. With ∆ = ∆(G),
2a(∆ + U ) ≥ Dm2 + D(s − 2p)m + C,

(5)

2(∆ + U ) ≥ D(Q − L + 2p + 2) + D(D − 1).

(6)

Proof. Every positive distance sphere in H around a vertex e has size at most a. To see this in
G, explore from the two ends of e, in layers of increasing distance from that pair. The first list
of edges, apart from e, has size 2 +

v∈e (dv − 2). At each new vertex one incoming edge has

∑

been used. Charging the remaining edges at this vertex increases the list size by at most dv − 2
compared to its incoming edge. More explicitly, the next sphere consists of edges whose nearer
endpoint is in the new layer. Its size is at most the sum of dv − 1 over that layer, which has at
most as many vertices as the previous sphere has edges. Each positive excess is charged once.
For a spare over e, the original label over e and the p additional labels each cost at least one.
The other N = m − p − 1 original labels project to distinct centres different from e. Packing at
most a at each positive distance costs at least N 2 /(2a) + N/2. Indeed, if N = ak + r, 0 ≤ r < a,
the first k full layers and r places in the next cost exactly this bound plus r(a − r)/(2a). Thus
each spare contributes at least
T =p+1+
to the labels. Adding

(D )
2

(m − p − 1)2 m − p − 1
+
2a
2

for the spare pairs gives (5) after expansion.

Alternatively, on a tail e0 , . . . , et a spare can project only to e0 or outside the tail. The
internal fibres have one member each and the tip has none. Its distances to the original labels
over e0 , . . . , et−1 are at least 0, 1, . . . , t − 1, respectively. We can still count one for the original
label at its own centre, since any overlap is at a zero term. Counting also the p additional
labels gives at least p + 1 + (Q − L)/2 per spare. This proves (6).

7


Lluis Eriksson

Extremal Wiener ratios

8 At least two units of branching
Lemma 7. If s ≥ 2, then ∆ > m2 /2.
Proof. We first give the estimate used except at four pairs (s, p). Subtract am2 + 2aU from
the right side of (5). Whenever U ≤ hm2 , the result gives
2a(∆ − m2 /2) ≥ Am2 + D(s − 2p)m + C,

A = D − a(1 + 2h).

(7)

It suffices that A ≥ p/4. Indeed s − 2p ≥ −p, so the right side is then at least
p(m/2 − D)2 + C − pD2 > 0,
since C ≥ aD2 and a > p.
For p = 0 take h = 1/2 by Lemma 4, giving A = 2s − 4. For (s, p) = (2, 1) take h = 1/2
again, since E ≤ m2 /4 and mL − L2 ≤ m2 /4. Here A = 1. For p > 0, set x = L/m ∈ [0, 1].
Lemma 4 and Q ≥ L2 /p give the general bound
U
1
3x2
≤
+
x
−
.
m2
2
2p
The maximum occurs at x = min{p/3, 1}. This gives the following choices and their coefficients.
Range

h

A

1≤p≤3

1/2 + p/6

4s + p − (s + 2)(2 + p/3)

p≥4

3/2 − 3/(2p)

p − 8 + 3(s + 2)/p

For p = 1, 2 and s ≥ 3 the first row gives at least 4/3, 2/3, respectively. For p = 3 and s ≥ 4 it
gives at least one. For p ≥ 4 and s ≥ p + 1, the second row gives
4p(A − p/4) ≥ 3p2 − 20p + 36 > 0.
For s = p ≥ 6 the corresponding polynomial is 3p2 − 20p + 24, positive at six and increasing
thereafter. Only s = p ∈ {2, 3, 4, 5} remain.

8


Lluis Eriksson

Extremal Wiener ratios

The four remaining pairs. In these cases D = 5p and the linear coefficient in (7) is −5p2 .
For p = 2, 3 use the better estimates for E in Lemma 4. They give, respectively,
U
1
x2
≤ +x− ,
2
m
4
2

U
1
x2
≤ +x− .
2
m
3
3

Both expressions are nondecreasing on the unit interval. The table lists the coefficient bounds
from (7) for four ranges. For the last two rows use the general bound from the preceding page.
p

Range

h

A

D(s − 2p)

C

2

x ≤ 3/4

23/32

1/4

−20

570

3

x ≤ 4/5

23/25

4/5

−45

1590

4

all

9/8

1/2

−80

3380

5

all

6/5

6/5

−125

6150

In every row A > 0 and 4AC > (5p2 )2 . Hence each quadratic is strictly positive.
For the other two ranges, long tails themselves force a large sum to the labels. Substitution
of Q ≥ L2 /p and L ≤ m into (6) gives
2(∆ − m2 /2) ≥ 5L2 − 5pm + 5p(7p + 1) − m2 − 2U.
When p = 2 and x > 3/4, use U ≤ 3m2 /4. When p = 3 and x > 4/5, use U ≤ m2 . The
resulting lower bounds are, respectively,
5 2
m − 10m + 150,
16

1 2
m − 15m + 330.
5

Both have negative discriminant and positive leading coefficient. This completes the proof of
Lemma 7.
Reduction to a single path. Since m ≥ n, the lemma excludes the entire range s ≥ 2 from
any sequence approaching 41/84 in (1). If s = 1, the degree identity forces one leaf, one vertex
of degree three and exactly one cycle. The branch must lie on that cycle, hence G = F (c, j).
In this last case we will compute the gain without inequalities.

9


Lluis Eriksson

Extremal Wiener ratios

9 A cycle with one attached path
Put n = c + j, r = c mod 2, and write ∆ = ∆(F (c, j)). We claim that
2∆ = 2c2 + 3c + 3r + 30
2

2

4∆ = 21j + (2r − 16n − 24)j + 5n + 18n + r + 96

(j = 1),

(8)

(j ≥ 2).

(9)

The third iterate can be counted as the edges of the second. In L(G) the first path edge sees
two consecutive cycle vertices. In L2 (G) their mutual edge becomes z0 of a new cycle, with
neighbours z−1 and z1 . Two new vertices u, v are joined to each other and respectively to
z−1 , z0 and z0 , z1 . If j ≥ 2, there is also a path w1 , . . . , wj−1 with w1 adjacent to both u and
v. These are all the incidences.
z−1

z0

Y

X

u

P

Z

w1

w2

w3

v
z1
The second iterate for j = 4. The arc at left represents the rest of the cycle.

Distances along the cycle. The old cycle in L2 (G) stays isometric since we can send all
new vertices to z0 without increasing distances. For a cycle edge e let hi (e) be the distance
from zi to its nearer endpoint. Writing T = ⌊c2 /4⌋, define
H=

∑

h0 (e) = T − ⌊c/2⌋,

e

J=

∑

min{h0 (e), h−1 (e)} = H − ⌊(c − 1)/2⌋,

e

V =

∑

min{h0 (e), h−1 (e), h1 (e)} = H − c + 2.

e

For the first sum list the edges in the two directions around the cycle starting at z0 . The
values begin at zero in each direction and increase by one until the lists meet. Including z−1
decreases the value by one on the ⌊(c − 1)/2⌋ edges strictly closer to that neighbour. Including
both neighbours decreases every positive value by one. These counts apply also to c = 3.

10


Lluis Eriksson

Extremal Wiener ratios

10 Counting the third iterate
Call the edges z0 u, z−1 u, uv, uw1 respectively X, Y, Z, P and use primes for their reflections,
with Z fixed. The P edges exist only for j ≥ 2. For j ≥ 2 also write b = j − 2 and qi = wi wi+1
for 1 ≤ i ≤ b. The table gives the sum of distances in L3 (G) from each indicated edge to all
cycle edges.
Edges

Number

Sum per edge

X, X ′ , Y, Y ′

4

c+H

Z

1

2c + V

P, P ′

2

2c + J

qi

1 for each i

(i + 2)c + V

Indeed, for X, Y the endpoint on the cycle is always a nearest endpoint to any cycle edge.
From u the distance to a cycle edge is 1 + min{h0 , h−1 }, and from v the reflected formula
holds. From wi it is i + 1 + min{h0 , h−1 , h1 }. In the row for P , w1 cannot improve on u since
the minimum over three consecutive vertices differs from the minimum over the first two by at
most one. Now apply (3).
Among X, X ′ , Y, Y ′ , Z there are seven incident pairs. Including P, P ′ raises this to fourteen.
Every disjoint pair in each list has adjacent endpoints, so the two internal sums are 13 and 28.
Edge qi has distance i + 1 to the first five and i to both P edges. Thus its sum to the seven
equals 7i + 5. The qi themselves form an isometric path.
Write f (x) = (x3 − x)/6 and B = 4(c + H) + 2c + V . The contribution from cycle pairs is
W (Cc ) in both graphs. Omitting that common term leaves jT + cj(j + 1)/2 + f (j) in G. In
the third iterate it leaves B + 13 for j = 1, and otherwise
B + 2(2c + J) + b(2c + V ) + 28 + 5b +

(c + 7)b(b + 1)
+ f (b).
2

Subtracting and using 4T = c2 − r gives (8) and (9). In particular the first case exceeds n2 /2
in gain, and the second has the useful form
84∆ = 41n2 + 186n + 1872 + (21j − 8n − 12)2 + r(42j + 21).

11

(10)


Lluis Eriksson

Extremal Wiener ratios

11 The sharp constant and the minimizing orders
Proof of Theorem 2. Lemma 7 and (8) give ∆ > n2 /2 outside the family in (10). Within that
family all terms after 41n2 in (10) are nonnegative, with a strictly positive linear term. This
proves (1). It also proves the assertion about sequences. Indeed convergence to 41/84 forces
eventual membership in this family, then forces (21j − 8n − 12)/n → 0. Conversely the latter
condition suffices since the parity term is at most 42n + 21.
For n ≥ 200 choose j nearest to (8n + 12)/21 with j ≡ n modulo two. This gives
2 ≤ j ≤ n − 3, an even cycle and square term at most 441. Since n2 − 186n − 2313 > 0 for
n ≥ 200, this example has ∆ < n2 /2. Thus every minimizer satisfies (10). For an odd cycle
with j ≥ 11, the parity term alone exceeds 441. With 2 ≤ j ≤ 10 the square term does so.
The even cycles therefore give exactly the asserted rule.
A tie occurs precisely when (8n + 12)/21 is an integer of parity opposite to n. Integrality
requires n ≡ 9 (mod 21) and makes the quotient even. This leaves n ≡ 9 (mod 42). In
particular one can approach 41/84 along the minimizing orders, proving sharpness.
Two examples. At order 200 the optimal path has length 76 and the cycle has length 124.
The gain is 19992, just below 2002 /2. At order 219 the optimal lengths are 83 and 85. Both
give ∆ = 23922. The threshold 200 is sufficient. No optimality of this threshold is claimed.
Scope of the ratio result. Theorem 1 proves the maximum assertion of [3, Conjecture 1.5]
and the minimum assertion for k ≥ 3. For the remaining assertion, Ghebleh and Kanso [2]
give counterexamples for all sufficiently large orders. Their example at order 22 consists of
three paths of length seven with a common end. Its second ratio is 1071/1428 = 3/4, strictly
smaller than R2 (P22 ) = 190/253. The identity of the true second iteration minimizers remains
outside the present results.

12


Lluis Eriksson

Extremal Wiener ratios

12 Verification and sources
The proofs above do not require enumeration. As a check on distance conventions, we
constructed all connected graphs through order seven starting at one vertex. Each step adds
a vertex with any nonempty neighbourhood and removes isomorphic copies. This exhausts
the next order since a leaf of a spanning tree can be deleted without losing connectivity. For
each graph we built the first three iterates and summed shortest distances using breadth first
search.
n

Graphs

W (Kn )

W1 (Kn )

W2 (Kn )

W3 (Kn )

2

1

1

0

0

0

3

2

3

3

3

3

4

6

6

18

96

1122

5

21

10

60

720

24615

6

112

15

150

3210

215520

7

853

21

315

10605

1161930

We also checked (8) and (9) directly for 3 ≤ c ≤ 17 and 1 ≤ j ≤ 20, and the label and
spare estimates on sixteen further graphs with two to five long tails. The supplementary Lean
file verifies the weighted sum comparison from the pairwise estimate, the scalar inequalities of
Lemma 7 from the stated graph bounds, and the polynomial reductions and parity analysis
for one tail. The graph arguments and the cited theorems are used in the written proof. The
formal verification is partial.

References
[1] A. A. Dobrynin and L. S. Mel’nikov. Wiener index of line graphs. In I. Gutman and B. Furtula,
editors, Distance in Molecular Graphs, Theory, University of Kragujevac (2012), 85 to 121.
[2] M. Ghebleh and A. Kanso. On the second order Wiener ratios of iterated line graphs. arXiv
2401.12370 (2024), Section 3 and Theorem 3.
[3] K. Hriňáková, M. Knor and R. Škrekovski. On a conjecture about the ratio of Wiener index in
iterated line graphs. Art Discrete Appl. Math. 1 (2018), P1.09.
[4] M. Knor, P. Potočnik and R. Škrekovski. The Wiener index in iterated line graphs. Discrete Appl.
Math. 160 (2012), 2234 to 2245.
[5] M. Knor, R. Škrekovski and A. Tepeh. Mathematical aspects of Wiener index. Ars Math. Contemp.
11 (2016), 327 to 352.
[6] M. Knor, R. Škrekovski and A. Tepeh. Selected topics on Wiener index. arXiv 2303.11405 (2023),
Theorem 73 and Conjecture 75.

13
