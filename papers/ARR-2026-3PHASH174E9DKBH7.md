# The cost of strong connectivity in Wiener maximizing orientations

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3PHASH174E9DKBH7/](https://airr.science/papers/ARR-2026-3PHASH174E9DKBH7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3PHASH174E9DKBH7/ARR-2026-3PHASH174E9DKBH7-v1.pdf](https://airr.science/papers/ARR-2026-3PHASH174E9DKBH7/ARR-2026-3PHASH174E9DKBH7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3PHASH174E9DKBH7` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave211
- **AIRR-RATING-1.4 Screening:** 7.75/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263phash174e9dkbh7.v1](https://n2t.net/ark:/77985/a1arr20263phash174e9dkbh7.v1)

## How to Cite

> Lluis Eriksson (2026). The cost of strong connectivity in Wiener maximizing orientations. AIRR.SCIENCE, ARR-2026-3PHASH174E9DKBH7 (v1). https://airr.science/papers/ARR-2026-3PHASH174E9DKBH7/

```bibtex
@article{arr_2026_3phash174e9dkbh7,
  author  = {Lluis Eriksson},
  title   = {{The cost of strong connectivity in Wiener maximizing orientations}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3PHASH174E9DKBH7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3PHASH174E9DKBH7/},
}
```

## Abstract

Knor, Škrekovski and Tepeh conjectured that every biconnected chordal graph admits a strongly connected orientation of maximum Wiener index. Our counterexamples have treewidth two. For every sufficiently large order n, the cost of imposing strong connectivity can exceed n^3/23400. In a family with two length parameters we determine both leading terms. Their ratio reaches 9/8. For a range of finite parameters we identify every maximizer and determine the second largest distinct score. In every maximizer, a single vertex is a source or a sink and the remainder is strongly connected. The proof counts how far a path needs to travel along a chain of triangles before it can use a common neighbor.

## Full Text

AIRR.SCIENCE · ARR-2026-3PHASH174E9DKBH7 v1 [Mathematics] 20 Dec 2026

The cost of strong connectivity in
Wiener maximizing orientations
Lluis Eriksson
Abstract
Knor, Škrekovski and Tepeh conjectured that every biconnected chordal graph admits
a strongly connected orientation of maximum Wiener index. Our counterexamples
have treewidth two. For every sufficiently large order n, the cost of imposing strong
connectivity can exceed n3 /23400. In a family with two length parameters we determine
both leading terms. Their ratio reaches 9/8. For a range of finite parameters we identify
every maximizer and determine the second largest distinct score. In every maximizer, a
single vertex is a source or a sink and the remainder is strongly connected. The proof
counts how far a path needs to travel along a chain of triangles before it can use a
common neighbor.

1 The conjecture
All graphs are finite and simple. An orientation D gives each edge one direction. Put d(x, y)
equal to the length of a shortest directed path from x to y, with value zero if none exists.
We write
W (D) =

∑

d(x, y),

(x,y)∈V 2

U(G) = max W (D),
D

S(G) = max W (D).
D strong

Strong means that every vertex reaches every other vertex. The last maximum is used only
when such an orientation exists. Paths below always certify actual reachability before a
distance is bounded by concatenation.
Knor, Škrekovski and Tepeh exhibited graphs on which the two maxima differ [2]. Their
examples with three parallel paths have long induced cycles. They conjectured equality on all
biconnected chordal graphs [1, Conjecture 8.5] and listed the problem again in [3, Conjecture
4.5]. A graph is chordal if every cycle of length at least four has a chord. Biconnected means
connected with at least three vertices and no cut vertex.
Theorem 1. There is a biconnected chordal graph on 7290 vertices with
U(G) ≥ 2 721 420 000 > 2 713 281 300 ≥ S(G).
For every n ≥ 66 564 there is such a graph of order n with U(G) − S(G) ≥ n3 /23400. Both
graphs have treewidth two.
The exponent is best possible since each of the n(n − 1) terms is at most n − 1. The
numerical constant here is a uniform lower bound.

1


Lluis Eriksson

Strong connectivity and the Wiener index

2 A chain with two identical ends
Fix integers L ≥ 1, p ≥ 2, m ≥ 1. Start with a path c0 , . . . , cL and a hub h joined to every
ci . Add a vertex ei on each link ci ci+1 , adjacent to both ends of that link. Adding a vertex
on an edge always retains the edge. We call ci h the spokes.
At each of c = c0 , cL do the following with fresh vertices. Add u on hc, then v on cu.
Add a path
z0 = v, z1 , . . . , zp−1 , zp = u
and join v to each internal vertex. The edge uv remains. Finally add m vertices on uv,
called terminals. Write X, Y for the sets of terminals at the left and right ends. These
instructions specify every edge of GL,p,m . In particular h sees u and does not see v.
h
u

u

X

Y
c0

c1

c2

c3

c4

v

v
e0

e1

e2

e3

Figure 1. The chain for L = 4. Each orange vertex stands for a set of terminals. The extra path
and its chords on each uv are shown in Figure 2.

Starting at hc0 , build the chain in increasing order and build each extra path backwards
from u on successive edges incident with v. Every addition is on an existing edge. The first
triangle is biconnected and every further addition preserves biconnectivity. The last added
vertex of any long cycle has two adjacent neighbors on that cycle, proving chordality. This
construction gives a tree decomposition with bags of size three. Start with the first triangle.
Attach each later triangle as a leaf to a bag containing its older edge. The bags containing
any one vertex stay connected. A triangle requires width at least two, since its three vertex
subtrees pairwise intersect and so share a node by the median property of trees. There are
b = 2L + 2p + 4

n = 2m + b,

nonterminals,

|E| = 2n − 3.

Why the terminals matter. A directed path from one terminal to another can be forced
to traverse the whole extra path just to leave the first end, then pay the same cost again to
enter the second. There are m2 pairs in each direction. Making the hub a sink allows both
directions to use the full chain.

2


Lluis Eriksson

Strong connectivity and the Wiener index

3 Three competing orientations
Use the following orientation at a standard end. For all its terminals t, direct
u → t → v,

u → v,

u → c → v,

u → h.

Direct the extra path from v to u and all its remaining chords towards v. A terminal can
leave for c or h in p + 2 steps and can be reached from c in p + 2 steps. The only exit from
v starts the long path, and the only entrance to u finishes it.
z2

z3

z1

z4

v

u
t
h

c

Figure 2. A standard end with p = 5 and the spoke directed into h.

Orientation D. Use two standard ends. Make h a sink. On each link direct ci → ci+1 →
ei → ci . Deleting h leaves a strong digraph. Going right costs L steps along the chain and
going left costs 2L.
Orientation A. In D reverse just cL → h. The result is strong. The trip to the right can
use u → h → cL . Going left still costs 2L on the chain since the only exit from h is to cL .
Orientation B. Point all spokes away from h, reverse the link triangles of D and keep the
standard right end. On the left point h → u, u → c0 , v → c0 , u → v and u → t → v. Direct
the extra path from u to v and its chords into v. Every vertex reaches h and is reached
from it. The only entrance to h is now from the right u. Even a trip between distinct left
terminals must travel right for 2L steps, pass through the right end and return through h.

3


Lluis Eriksson

Strong connectivity and the Wiener index

4 Counting links used by paths
Let x, x′ be distinct terminals in X and y, y ′ distinct terminals in Y whenever those pairs
occur. The distances just described are

D
A
B

d(x, x′ )

d(y, y ′ )

d(x, y)

d(y, x)

p+2
p+2
p + 2L + 6

p+2
p+2
p+2

2p + 4 + L
2p + 5
p + 2L + 4

2p + 4 + 2L
2p + 4 + 2L
p+4

For example, in B the successive costs from x to c0 , then to cL , to h, and to x′ are
2, 2L, p + 2, 2. Each of these passages is forced. The first two columns of the table have
multiplicity m(m − 1) and the last two have multiplicity m2 .
Now fix any orientation. Call the vertices u, v, z1 , . . . , zp−1 and the terminals at one end
its interior. An end is active if u and v are mutually reachable inside its interior. Write
k ∈ {0, 1, 2} for the number of active ends. At an active end either direction between u, v
costs at most p locally. A simple route uses the edge, a terminal, or only the extra path and
its chords. At an inactive end the only possible local direction between u, v is that of the
edge.
Lemma 2. Count a link traversal whenever a walk goes between successive ci directly or
via ei . If a walk between distinct terminals uses at most j such traversals, their directed
distance is at most
kp + 8 + 2j.
In particular every reachable terminal pair has distance at most kp + 8 + 2L.
Proof. Erase closed subwalks. Traversals through ei on the resulting simple path count
against the original budget, since ei has only two neighbors and can be passed in just one
direction. Shorten any passage inside an inactive interior between u, v to the edge. This
leaves at most two internal vertices there. Indeed an internal terminal or an internal path
vertex would require a passage between u, v. In an active interior there are at most p + 1
internal vertices. An internal terminal uses both u, v and excludes all extra path vertices, so
in that case three suffice. Here internal always excludes the two ends of the directed path.
The spine vertices ci , ei occur in at most two runs. Indeed, after deleting the hub a
simple path can only leave the spine at an end and cannot return through that same end. A
run with s traversals uses at most 2s + 1 vertices. Adding at most one hub vertex and one
to turn the count of internal vertices into length gives (kp + 4) + (2j + 2) + 1 + 1. A simple
path traverses each link at most once.

4


Lluis Eriksson

Strong connectivity and the Wiener index

5 The four access bounds
For a terminal at each end there are two possible trips involving the hub, one to it and one
from it. We bound their link counts whenever the trips exist. In the following lemma the
four bounds are fixed by the orientation and apply to all terminals at their respective ends.
Lemma 3. There are nonnegative integers a, b′ , c, d′ with sum at most L + 1. The following
table gives upper bounds on the number of link traversals needed for each reachable trip.

To h
From h

Left

Right

a
c

b′
d′

Proof. Suppose a spoke points into the hub. Take the first such spoke seen from each end.
Use its index distance from that end as the bound for reaching h. A simple route from a
terminal to h either stays local, stops earlier or visits this spoke before it can travel further.
In the last case follow the spoke immediately. For travel from h apply the same argument
with all arcs reversed.
If both spoke directions occur, record the directions in order as a binary word of length
L + 1. From the left, one bound is zero and the other is the length of the initial constant
run. At the right we obtain the final run. The two runs are disjoint, giving the assertion.
For example, on the word 0010111, with 1 indicating a spoke into h, the four bounds are
2, 0, 0, 3 in the order of the lemma.
Suppose now that all spokes point away from h. Both bounds for trips from h are zero.
Say an end is available if its c can reach h using only that end and h. If an end is available,
a terminal there which reaches h can do so with zero traversals. Indeed, on a simple route
that would use the chain we can switch at c to the local route. If neither end is available,
no route to h can use a link, since its last exit from the spine would certify availability. If
exactly one end is available, allow L traversals from the other end. This gives sum at most
L. Reversal handles the last case.
A consequence. If two opposite trips between terminals at different ends can both be
routed via h, concatenate the corresponding paths. Their combined link count is at most
(a + d′ ) + (b′ + c) ≤ L + 1. Two trips each returning to their own end via h, one on each
side, have the same bound since (a + c) + (b′ + d′ ) is the same sum. Lemma 2 applies to the
walks even if they repeat vertices.

5


Lluis Eriksson

Strong connectivity and the Wiener index

6 Bounding the terminal contribution
Let wX , wY be the largest directed distances within the two terminal sets, including the
zero diagonal. For x ∈ X, y ∈ Y set
T = wX + wY ,

R = d(x, y) + d(y, x).

We first bound T for any orientation. A terminal with one arc each way will be called a
through vertex.
Lemma 4. The following bounds hold.
k
0
1
2
T at most 2L + 18 2p + 2L + 10 2p + 4
Proof. A reachable pair at the same end involving a source or sink has distance at most
two, by using a shared neighbor. For two through vertices an active end costs at most p + 2.
If just one end is active, bound the other by p + 8 + 2L from Lemma 2.
At an inactive end all through vertices are parallel, say u → t → v, interchanging the
names for this argument if necessary. A return from v to u avoiding h must go through
the sole attachment c. Since a simple return cannot leave c along the spine and revisit it,
this costs just two edges. In detail the extra path vertices and terminals have no external
neighbors besides u, v, and the local return is unavailable. Thus a within distance exceeding
four requires a route via h.
When k = 0, if both maxima exceed four, use the two return trips of Lemma 3 and
apply Lemma 2 twice. Their sum is at most 16 + 2(L + 1). Otherwise Lemma 2 gives
T ≤ 4 + 8 + 2L.
Proposition 5. Write
C = max{6p + 2L + 22, 4p + 4L + 28, 4L + 36},
A0 = 6p + 3L + 12.
In a strong orientation T + R ≤ C. In any orientation T + R ≤ max{C, A0 }. More precisely,
the only case needing A0 is when x, y belong to a common strong component excluding h.
Proof. If at most one direction is reachable, R ≤ kp + 8 + 2L. If x, y, h lie in a common
strong component, routing both ways via h gives
R ≤ 2kp + 16 + 2(L + 1) = 2kp + 2L + 18.
This also bounds the first case. Adding Lemma 4 gives C.

6


Lluis Eriksson

Strong connectivity and the Wiener index

Suppose x, y communicate but their component excludes h. Both are through vertices.
Every path between them stays in that component, hence avoids h. At an inactive end any
two through vertices can replace one another in this component. Thus the within maximum
at that end is at most four by the return argument of Lemma 4. In particular T ≤ 2p + 4.
Deleting h exposes the chain. For each link, paths must exist both ways between its two
ends. One direction uses its edge and the reverse must use ei , so each triangle is cyclically
oriented. The combined cost across the spine is exactly 3L. At either end a terminal needs
at most p + 2 steps to reach the attachment, and at most p + 2 to come back, whenever
those trips exist locally. At an inactive end both costs are at most two, since a through
vertex points in the direction of the edge and there is no local return. Hence
R ≤ 2kp + 8 + 3L,

T + R ≤ A0 .

This proves the proposition.

7 A finite separation
Each terminal pair from opposite sides contributes both directions to R. The within sum
is at most m(m − 1)T . Therefore the terminal contribution is at most m2 C in a strong
orientation. The corresponding bound in general is m2 max{C, A0 }.
A simple directed path contains at most one internal terminal from each end, as such a
terminal uses both neighbors. Allowing also two terminal endpoints, every distance is at
most b + 3. The entire sum involving nonterminals is therefore at most
E = (4m + b)b(b + 3).
Orientation D and Proposition 5 give the two bounds
U(GL,p,m ) ≥ m2 A0 − 2m(p + 2),

S(GL,p,m ) ≤ m2 C + E.

(1)

For L = 20, p = 23 and m = 3600 we have b = 90, A0 = 210 and C = 200. The two
sides of (1) give the first assertion of Theorem 1. One may discard every term involving a
nonterminal in D and still win by 8 138 700.
The inequality uses an upper bound for every strong orientation. It does not require
either a search for the strongest competitor or a proof that D is optimal at this order.

7


Lluis Eriksson

Strong connectivity and the Wiener index

8 Sharp leading terms for both maxima
The two length parameters play different roles. As p grows, a long local route becomes more
valuable than a forced return through the opposite end.
Theorem 6. Define
F = max{6p + 3L, 4p + 4L},

H = max{6p + 2L, 4p + 4L}.

For V = U(GL,p,m ) take J = F , and for V = S(GL,p,m ) take J = H. In either case
−2m(p + L + 4) ≤ V − m2 J ≤ 36m2 + E.
In particular as L + p → ∞ and (L + p)/m → 0, both leading terms are sharp, uniformly in
the relative lengths.
Proof. Proposition 5 and the preceding count prove the upper estimates. Use D and B for
the unrestricted lower bound and A and B for the strong lower bound. The four entries in
their rows sum to 6p + 3L + 12, 6p + 2L + 13 and 4p + 4L + 16 for D, A and B respectively.
The correction for the diagonal is at most 2m(p + L + 4). Finally E/(m2 (L + p)) tends to
zero under the stated assumptions.
Thus B supplies a maximal leading term up to p = L/2 in the unrestricted problem and
up to p = L in the strong problem. Comparing the linear functions gives 8F ≤ 9H, with
equality exactly at p = L. In particular the ratio U/S tends to 9/8 along this diagonal under
the hypotheses of Theorem 6. This ratio assertion is confined to this family and regime.
A cubic loss at every large order. Given n ≥ 66 564, write n = 129(4t + 4) + q with
0 ≤ q < 516, so t ≥ 128. Set p = L = t, b = 4t + 4, m = 64b. Add q more terminals on
the left. Apply Proposition 5 in the full orientation to the original sets of m terminals,
using all terminals to determine activity. The path proofs use no equality of set sizes. Each
additional terminal in D is parallel to an existing one and creates no shortcut.
With E ′ = (4m + b + q)(b + q)(b + 3) the gap is at least
(t − 16)m2 − 2m(t + 2) − E ′ .
Since q ≤ b, E ′ ≤ 516b2 (b + 3) ≤ 3tm2 /5. Also 2(t + 2) ≤ m and 2t/5 − 17 ≥ t/4. The
gap is at least tm2 /4. Now n ≤ 3m and n ≤ 650t give the claimed n3 /23400, completing
Theorem 1.

8


Lluis Eriksson

Strong connectivity and the Wiener index

9 All maximizing orientations for large terminal sets
Theorem 7. Suppose p ≥ L ≥ 25 and m ≥ 6(b + 3)2 . The maximizing orientations are
precisely D with any subset of the L link triangles reversed, together with the global reversals
of these orientations. There are 2L+1 on the labeled graph.
Proof. Here C < A0 . If every opposite pair has T + R < A0 , integrality bounds the whole
index by m2 (A0 − 1) + E. This is too small since
E + 2m(p + 2) ≤ 5mb(b + 3) + 2mb < m2 .
Consequently some opposite pair attains T + R = A0 in every maximizer. The last case of
Proposition 5 applies. It forces k = 2, cyclic link triangles and equality in all four terminal
to attachment costs. In particular these four distances are p + 2.
Consider one of the chosen through terminals t, and name its neighbors temporarily
a∗ , b∗ with a∗ → t → b∗ . From t to c the route cannot use h. If b∗ → c held, the cost would
be two. Thus c → b∗ . Likewise a∗ → c. It follows that
d(b∗ , a∗ ) = p.
Indeed a shorter local route would shorten the trip from t to c, and every route between
vertices of this component avoids h. The edge points from a∗ to b∗ , and no terminal can
be oriented in the opposite direction since p > 2. A shortest local return therefore uses
the extra path. Once the edge uv is excluded, the only path of length p using all internal
vertices goes along the displayed order or its reverse. This follows by deleting v, which
leaves a path on z1 , . . . , zp in the extra path graph. All chords must point backwards along
the return to avoid shortcuts.
In particular the component contains both end pairs u, v, all extra path vertices and the
entire spine. Every neighbor of h belongs to this component. Hence h is a source or sink,
as arcs both ways would put it in the same component. Reverse the entire orientation if
needed to make h a sink, renaming a∗ , b∗ accordingly.
A remaining terminal which is a source or sink can be changed to a∗ → t′ → b∗ without
shortening any other pair. A passage through it can always be replaced by the edge a∗ b∗ .
In the source case the distances out of t′ cannot decrease, because its set of exits shrinks
and it still reaches both neighbors. It also gains positive incoming distances. The sink case
is dual. Thus all terminals in a maximizer are parallel through vertices at their own end.

9


Lluis Eriksson

Strong connectivity and the Wiener index

It remains to distinguish the two possible choices of a∗ at each end. Delete h. The graph
is a sequence of strong subgraphs meeting at single cut vertices, with the entire end including
c treated as one subgraph and each link triangle as another. Reversing any one of these
subgraphs preserves the sum of distances in the graph without h. Indeed for an unordered
pair the sum of its two directed distances adds along the unique sequence of subgraphs
joining the vertices. Reversal interchanges the two contributions from the reversed subgraph.
No shortest path makes an excursion returning to a cut vertex.
Now restore the sink h. Every ci is one step from it and every ei is two steps away. At a
standard end, where a∗ = u, and at the reversed end, where a∗ = v, the distances to h are
as follows. In reversing the end we keep the arcs incident with h fixed.
Vertex

Standard end

Reversed end

u
v
zj , 1 ≤ j < p
each terminal

1
p+1
p−j+1
p+2

1
2
j+2
2

For the third row the standard route follows the remaining path to u. After reversal one must
walk to v and can then use v → u → h. The advantage p − 1 in the second row cancels the
deficit over the internal path vertices. The terminals give a strict gain mp for the standard
orientation. Both ends are therefore standard. All the indicated triangle choices and global
reversals have equal value, and a maximizer exists. This proves the classification.
Corollary 8. Under the hypotheses of Theorem 7 the second largest distinct score is
U(GL,p,m ) − mp. Up to global reversal its orientations are exactly those with one reversed
end, the hub a sink and arbitrary cyclic link triangles.
Proof. Such orientations attain the stated value by the table. Since
E + 2m(p + 2) + mp ≤ 5mb(b + 3) + 3mb < m2 ,
the argument forcing one opposite pair to attain T + R = A0 still applies to every orientation
within mp of the maximum. Thus all structure through the normalization of the hub follows
as before.
If a terminal is a source or sink, change all such terminals to the prevailing through
direction at their own ends. No ordered distance decreases under the zero convention, as
proved above. For each of the m − 1 pairs of that terminal with another at the same end,
the sum in the two directions started at most two and is now 2(p + 2). The gain is at least
2(p + 1)(m − 1) > mp, a contradiction. So the only possible loss comes from the choice of
ends, and each reversed end costs exactly mp.

10


Lluis Eriksson

Strong connectivity and the Wiener index

10 The exact value in the classified range
The score of D can be computed without constructing a distance matrix. The following
formula holds for all parameters. Under the hypotheses of Theorem 7 it equals U(GL,p,m ).
Put a = m + p + 1, N = 2a + 2L + 1 and r = m + 1. Thus a counts one interior, N counts
all vertices except h, and r counts the terminals at one end together with their attachment
c. Define
(
)
p(p + 1)(p + 2)
B =1+
+ (p + 2) r(p + 1) + r(r − 1) .
3
With si = a + 2i + 1 and ti = N − si − 1, the three contributions are
(

)

Wends = 2 B + (p + 2)(a + m)(N − a − 1) ,
Wchain = 3

L−1
∑

(si ti + si + ti ),

i=0

Whub = 3L + 1 + (p + 1)(p + 2) + 2m(p + 2).
Proposition 9. W (D) = Wends + Wchain + Whub .
Proof. Work first in the strong graph without h and add round trip lengths along its blocks
as in Theorem 7. In a single end block the round trip for zi , zj with i < j has length j + 1
except for j = 1, when it is three. The forward distance is j − i. For j ≥ 2 the reverse path
must return to v and can do so in one step. From z1 it takes two steps to reach v. Summing
gives 1 + p(p + 1)(p + 2)/3.
The r remaining vertices are parallel passages from u to v. Each has round trip length
p + 2 with each zi , and 2(p + 2) with each other passage. This gives B. Each vertex outside
the block projects to c for the purpose of counting that block. The sum of round trip lengths
from c to the interior is (p + 2)(p + 1 + 2m). This proves the first formula.
On link triangle i the three projection classes have sizes si , ti , 1. Each pair from different
classes contributes three in that block. Finally the distances to the sink from ci , ei sum to
3L + 1. The table on the previous page gives the remaining terms.
For the example in Theorem 1 the three contributions are respectively 1 975 947 202,
797 153 460 and 180 661. This calculation concerns the score of the displayed orientation.
Theorem 7 has a larger threshold for m.

11


Lluis Eriksson

Strong connectivity and the Wiener index

11 Exact checks
The argument above does not use a computational search. The following calculations provide
ways to check the construction, including the conventions at unreachable pairs.
The finite example. For (L, p, m) = (20, 23, 3600) a breadth first search from every vertex
of D gives 7289 unreachable ordered pairs of distinct vertices, all starting at h. The sum of
the finite distances is 2 773 281 323. An independent calculation uses two representatives
from each terminal set. It computes distances by the Floyd and Warshall recurrence and
weights the four terminal columns as on page 4. Every other terminal has the same neighbors
with the same directions, and a path passing through one can use the edge uv instead. Thus
retaining two representatives suffices even for distances between distinct terminals in one
set.
Small orientations. For (L, p, m) = (1, 2, 2) the graph has 14 vertices and 25 edges. A
strong orientation must have one arc each way at every vertex of degree two. These seven
vertices are independent. There are 25 − 7 = 18 binary choices before fixing the direction of
hc0 by global reversal. Checking the resulting 131 072 cases and restoring both directions
gives the following counts. The last column counts maximizers within the indicated row.
k

Strong orientations

Largest W

Attaining

0
1
2

414
11 592
81 144

696
808
780

4
12
18

Formal scope. The accompanying Lean development proves the binary spoke inequality
including missing directions, the resulting bounds and conditional separation given path
data, summation over the terminal pairs, the numerical separation and the cubic estimate
from their stated hypotheses. It also evaluates the three block contributions. The graph
constructions, path reductions and characterization of equality are proved in the text.

References
[1] M. Knor, R. Škrekovski and A. Tepeh. Mathematical aspects of Wiener index. Ars Mathematica
Contemporanea 11 (2016), 327 to 352. Conjecture 8.5, numbered 57 in the linked preprint.
[2] M. Knor, R. Škrekovski and A. Tepeh. Orientations of graphs with maximum Wiener index.
Discrete Applied Mathematics 211 (2016), 121 to 129.
[3] M. Knor, R. Škrekovski and A. Tepeh. Selected topics on Wiener index. Ars Mathematica
Contemporanea 24 (2024), P4.07. Conjecture 4.5, numbered 18 in the linked preprint.

12
