# The missing Wiener indices of connected graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-784T546VPS8QYSNX/](https://airr.science/papers/ARR-2026-784T546VPS8QYSNX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-784T546VPS8QYSNX/ARR-2026-784T546VPS8QYSNX-v1.pdf](https://airr.science/papers/ARR-2026-784T546VPS8QYSNX/ARR-2026-784T546VPS8QYSNX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-784T546VPS8QYSNX` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave255
- **AIRR-RATING-1.4 Screening:** 7.79/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026784t546vps8qysnx.v1](https://n2t.net/ark:/77985/a1arr2026784t546vps8qysnx.v1)

## How to Cite

> Lluis Eriksson (2026). The missing Wiener indices of connected graphs. AIRR.SCIENCE, ARR-2026-784T546VPS8QYSNX (v1). https://airr.science/papers/ARR-2026-784T546VPS8QYSNX/

```bibtex
@article{arr_2026_784t546vps8qysnx,
  author  = {Lluis Eriksson},
  title   = {{The missing Wiener indices of connected graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-784T546VPS8QYSNX (v1)},
  url     = {https://airr.science/papers/ARR-2026-784T546VPS8QYSNX/},
}
```

## Abstract

Krnc and Škrekovski conjectured that connected graphs on n vertices miss only linearly many integers between the minimum and maximum Wiener indices. We prove that they miss 23 n^3/2+ 45 n^5/4+ 3245n^9/8+O(n^17/16). The longest interval of consecutive indices ends at distance n^3/2+ 43 n^5/4+ 43 n^9/8+O(n^17/16) from the maximum. Both expansions continue to any fixed number of terms. The proof reduces graphs near the path to two rooted graphs. Near the largest correction to a path, the first two layers at one end admit just four local configurations. Their contributions explain the successive square roots in both expansions.

## Full Text

AIRR.SCIENCE · ARR-2026-784T546VPS8QYSNX v1 [Mathematics] 20 Dec 2026

The missing Wiener indices
of connected graphs
Lluis Eriksson
Abstract
Krnc and Škrekovski conjectured that connected graphs on n vertices miss only
linearly many integers between the minimum and maximum Wiener indices. We prove
9/8
that they miss 23 n3/2 + 45 n5/4 + 32
+O(n17/16 ). The longest interval of consecutive
45 n
indices ends at distance n3/2 + 43 n5/4 + 43 n9/8 + O(n17/16 ) from the maximum. Both
expansions continue to any fixed number of terms. The proof reduces graphs near
the path to two rooted graphs. Near the largest correction to a path, the first two
layers at one end admit just four local configurations. Their contributions explain
the successive square roots in both expansions.

1

The inverse interval problem

Let Wn consist of the sums W (G) = {u,v} dG (u, v) over unordered pairs of distinct
vertices, as G varies over finite simple connected graphs of order n. Write
∑

( )

bn =

n
,
2

(

Pn =

)

n+1
,
3

H(n) = Pn − bn + 1 − |Wn |.

The complete graph and the path give the two extremes. We call D = Pn − W (G) the
deficit. Let M (n) be the largest missing integer deficit in [0, Pn − bn ], with value zero if
none is missing. All intervals of values in this paper are intersected with Z.
Theorem 1. Put αj = 1 + 2−j . For every fixed integer r ≥ 1,
H(n) =
M (n) =

r
∑
j=1
r
∑

aj nαj + Or (nαr+1 ),
b′j nαj + Or (nαr+1 ).

j=1

Here a1 = 2/3, a2 = 4/5, aj+1 = 2aj /(1 + αj ) for j ≥ 2, while b′1 = 1 and b′j = 4/3 for
all j ≥ 2. For large n the unique longest interval in Wn is [bn , Pn − M (n) − 1].
Why the scale is n3/2 .
When a graph has almost the distance sum of a path, we
will find a bridge at its centre. Relative to the bridge, every repeated distance at an end
contributes a positive integer to a parameter q. The deficit lies between nq − q 2 − 2q and
nq. Successive ranges have right endpoints n apart and can first meet when q is about
√
n. Summing their gaps explains the leading term. To go further we must understand
which positions inside a range can be filled.

1


Missing Wiener indices

2

Lluis Eriksson

Two statistics of a rooted graph

Krnc and Škrekovski [1, Theorem 12 and Corollary 13] proved the estimate n3 /6 + O(n2 )
for both cardinalities, that of the set and that of its longest interval. Their Conjecture
14 on page 78 predicts a linear number of omissions, or a remainder of order n after the
terms n3 /6 − n2 /2 in |Wn |. See also Knor, Škrekovski and Tepeh [2, Conjecture 3.4].
Since Pn − bn + 1 = n3 /6 − n2 /2 + n/3 + 1, even the first term for H contradicts this
prediction. Section 3 gives explicit gaps that already disprove the conjecture. Sedlar [3]
addresses the distinct tree conjectures, where parity matters.
For a connected graph X on m vertices rooted at o set
( )

T =

∑

dX (o, v),

q=

v

m
− T,
2

e = mq − Pm + W (X).

(1)

A new leaf at the root, made the new root, preserves q, e. Indeed T increases by m and
W by T + m, using the old value of T . Trim such initial edges until the root has degree
at least two or only one vertex remains.
Joining two ends. Join the roots of X, Y by an edge. With m = |X|, l = |Y |, the
cross term is lTX + mTY + ml. Comparing with paths rooted at their endpoints gives
D = n(qX + qY ) − (eX + eY ),

n = m + l.

(2)

The same formula holds with any number of extra internal vertices on the joining path,
with n now the full order, by the leaf observation.
Reading the layers. Order the root distances as 0 = d0 ≤ · · · ≤ dm−1 . Every step is
zero or one. Record s = m − i for every i ≥ 1 with di = di−1 , obtaining a set S of distinct
positive integers. Then
q=

∑
s∈S

s,

e=

∑

s2 + W (X) −

∑
i<j

s∈S

(dj − di ) ≥

∑

s2 .

(3)

s∈S

Indeed i − di counts the repeats so far. The difference between e and the last two terms on
∑
the right is i (2m − 2i − 1)(i − di ) by comparison with the path. Each repeat contributes
the sum of the first s odd numbers. The inequality is the triangle inequality.

2


Missing Wiener indices

3

Lluis Eriksson

A bridge at the centre

The following reduction applies to the full class of connected graphs. The explicit constants
will also give a family of forbidden intervals.
Lemma 2. If n ≥ 16384 and D < n2 /16, then G has a bridge separating parts of sizes
⌊n/2⌋ and ⌈n/2⌉.
Proof. Take any spanning tree T0 . Write f (j) = j(n − j) and F (t) = tj=1 f (j). Root the
tree at a centroid, so that each branch has size at most a = ⌊n/2⌋. Such a vertex exists
by minimizing the sum of distances, since a move into a component of size t changes this
sum by n − 2t. Each edge contributes f (j) to W (T0 ) where j is its descendant count
including the child.
A branch of size t contributes at most F (t) including its incoming edge. This follows
by induction, since f is increasing up to a and moving a unit from a smaller positive
part to a larger one increases the sum of the F values, subject to the cap a. Thus, with
b = n − 1 − a, the total is at most F (a) + F (b) = Pn , attained by the path. This also
proves the general path bound used throughout.
If the centroid has at least three branches, the same transfers with three positive parts
retained give at most F (a) + F (b − 1) + F (1). Likewise branching inside a subtree of
size t at its top costs at least f (t − 1) − f (1) = (t − 2)(n − t) relative to F (t), by the
split t − 2, 1 below the top. This loss persists on summing up the tree. The first loss is
f (b) − f (1) and the second is at least n2 /16 for n/4 ≤ t ≤ a. Both are impossible since
W (G) ≤ W (T0 ). Thus there are two branches of sizes a, b and they are unbranched while
their remaining size is at least n/4.
Cut the edge to the branch of size a. If an extra edge crosses this cut, its tree path has
length h ≥ 2. For h ≥ n/8 take the first and last ⌊h/8⌋ + 1 vertices along this path. Every
pair across these sets has tree distance at least 3h/4 and distance at most h/4 + 1 via the
extra edge. Each saves at least h/2 − 1. The saving is at least (n/64)2 (n/64) ≥ n2 /16.
For h < n/8 both ends lie on the unbranched central path, with at least n/4 vertices on
the outward side of each end, counting the end itself. Indeed at most h vertices have been
passed in either branch. All pairs across these sides save at least one. Again the loss is
impossible.
∑

3


Missing Wiener indices

Lluis Eriksson

The possible corrections. Let E(q) be the set of all eX + eY for two rooted graphs
with qX + qY = q. A singleton is allowed, and E(0) = {0}. Put
U (q) = q 2 + 2q,

L(q) = 32 q 3/2 ,

h(q) = U (q) + 1 − |E(q)|.

If qX > 0, its trimmed graph has d1 = d2 = 1 and order s + 2, where s = max SX ≤ qX .
For an empty set put s = 0. The path bound in (1) gives eX ≤ (s + 2)qX . Writing s now
for the largest part at either end gives
e ∈ E(q)

=⇒

√
L(q) − O( q) ≤ e ≤ (s + 2)q ≤ U (q).

(4)

For the lower bound the two sets in (3) use each part at most twice. For any positive
integer t,
e ≥ tq − 2

t−1
∑

j(t − j) = tq − (t3 − t)/3.

j=1

√

Take t = ⌊ q⌋ for q ≥ 1. The upper endpoint U (q) is attained by a path of order q + 2
rooted one step from an end, paired with a singleton.
Proposition 3. For n ≥ 16384 and 0 ≤ D < n2 /16, the integer D is realized precisely
when
D = nq − e,
0 ≤ q ≤ n/8, e ∈ E(q).
(5)
√
In particular, with p = ⌊ n⌋ − 1,
H(n) ≥ pn −

(p + 1)(p + 2)(2p + 3)
+ 1.
6

Proof. Apply Lemma 2 and (2). Before trimming, e ≤ ⌈n/2⌉q by the path bound. The
resulting D ≥ ⌊n/2⌋q gives q < n2 /(8(n − 1)). In particular q + 2 ≤ n/2. Then (4) gives
e ≤ nq/2, so q < n/8. Conversely the two trimmed orders sum to at most q + 4, and we
may extend the joining path as needed.
For 1 ≤ i ≤ p no integer strictly between n(i − 1) and ni − U (i) is realized. Indeed
nq − U (q) increases up to n/8, and np < n2 /16. These disjoint intervals omit n − (i + 1)2
integers each. Summation gives the bound.
For example, at n = 106 the displayed bound is 665166501. At n = r2 with r ≥ 128 it
gives at least r3 /2 omissions. Thus the contradiction to a linear bound does not require
the asymptotic analysis below.

4


Missing Wiener indices

4

Lluis Eriksson

Filling intervals with caterpillars

We first need long intervals in E(q) with no restriction on the total order. Later we use a
size bound to reach the rest of the graph spectrum.
Prescribed cuts.
For a nonempty finite set P of distinct positive integers use
m = max P + 2 vertices. Start with the descending list m − 1, . . . , 1 of path cut sizes.
Skip a + 1 for each a ∈ P . To realize the retained list, start at a root with m vertices
remaining. If v vertices remain and the next retained size is u, attach v − u − 1 leaves
and continue into a child of size u. The last retained size is one. Thus every skipped cut
contributes an extra leaf edge of size one. For a rooted tree the distance sum T in (1) is
the sum of child sizes and W is the sum of cut contributions. Replacing a + 1 by one
reduces T by a and W by ma − U (a). Consequently
q=

∑

a,

e=

a∈P

∑

U (a).

(6)

a∈P

For P = ∅ use a singleton. Among leaves with a common parent we can add any subset
of edges. Only the distances between the newly adjacent pairs change, by one each. This
is Observation 6 of [1]. Here T stays fixed, so e decreases one unit at a time.

o

8

7

6

3

1

A tree with P = {1, 3, 4, 8}. The labels give the retained sizes.
The two dotted edges may be added independently.

Consecutive small parts.
For k > 0 take the least t with t+1
≥ k and omit
2
(t+1)
b = 2 − k from 1, . . . , t, doing nothing if b = 0. Then 0 ≤ b < t. The correction before
adding edges is
√
V (k) = 2k + t(t + 1)(2t + 1)/6 − b2 = (2 2/3)k 3/2 + O(k).
(

)

The available decrease is k when b = 0. Otherwise the two leaf groups have sizes b and √
t−b,
2
giving at least t /4 − t/2 ≥ k/3 available edges for large k. Also V (k) − V (k − 1) = O( k),
( )
since the change in the sum of squares is 2b + 1, including the transition from k − 1 = 2t .

5


Missing Wiener indices

Lluis Eriksson

Lemma 4. For some constants c > 0 and C > 0, all sufficiently large q satisfy
[L(q) + Cq, cq 2 ] ⊆ E(q).

(7)

The two orders in this construction sum to at most q/32 + 4. Moreover for a constant C0 ,
[L(q) + Cq, U (q) − C0 q 3/2 ] ⊆ E(q).

(8)

√
Proof. At a single end of parameter p take a part s between ⌊2 p⌋ + 3 and ⌊p/32⌋
and use the small parts above for k = p − s. They are separated from s by at least
one unused part for large p, preserving the two leaf groups. The intervals ending at
U (s) + V (p − s) have length at least (p − s)/3. Successive right endpoints differ by at
√
most
therefore overlap. The first ends at
√ 2s +3/23 + O( p) < (p − s − 1)/3. The intervals
2
(2 2/3)p + O(p) and the last reaches at least p /2048. The order is at most p/32 + 2.
Use this construction at both ends with parameters ⌊q/2⌋, ⌈q/2⌉. Sums of integer
intervals are full intervals, and the lower coefficient becomes 2/3. This proves (7), for
instance with c = 1/8192.
√
For (8) let η = c/2 and use a single part s at one end and the preceding single end
√
construction with p = q − s at the
√ other. Let s run from ⌊ηq⌋ to q − ⌈K q⌉ for fixed
sufficiently large K. With J = 2 2/3, the available intervals contain
U (s) + [Jp3/2 + C1 p, p2 /2048].
The first lower endpoint is below cq 2 and above L(q) + Cq. Each width exceeds p2 /4096
for large q, and the next lower endpoint increases by at most 2q + 3 since p decreases.
The upper endpoint at each step exceeds the preceding lower endpoint as well, since p − 1
still has quadratic upper term dominating Jp3/2 + C1 p. Taking K large proves overlap.
The last interval reaches U (q) − O(q 3/2 ).
In particular h(q) = O(q 3/2 ). The argument below determines the missing part at the
upper end with enough precision to iterate this estimate.

6


Missing Wiener indices

5

Lluis Eriksson

Four configurations near the upper endpoint

Write B(s) = s2 + s and put
A(s) = {U (s), B(s), U (s − 1) + 3, U (s − 1) + 2}.
The following identity is the reason that the corrections for smaller parameters reappear
at every scale.
Lemma 5. For q = s + k with s > 2k + 4, the values from pairs of ends whose largest
recorded part in (3) is s form exactly
A(s) + E(k).
In particular for each fixed R > 0, all e ∈ E(q) with e ≥ U (q) − Rq 3/2 come from these
√
sets with 0 ≤ k ≤ R q, for sufficiently large q.
Proof. Trim the end containing s. It has order s + 2 and at least two neighbours x, y of
the root o. A third neighbour would give another part s − 1. There must be a second
layer and it has only one vertex z, since two would give another part s − 2. Label the
neighbours so that xz is present. Apart from ox, oy, xz only xy and yz are possible among
these four vertices. The rest meets them through z.
x
o

z

Z

Only the dotted edges are optional.
The root of Z is z.

y
Let Z contain z and the remaining vertices, of total order s − 1. Without optional
edges the new T is TZ + 2s and the new W is W (Z) + 3TZ + 6s − 2 by summing from
o, x, y. Thus (qZ , eZ ) gains (s, U (s)). The edge xy alone saves one on the pair x, y and
one from y to each vertex of Z. The edge yz alone saves two from y to each vertex of Z.
Together they save 2(s − 1) + 1. None changes T . This gives the four stated shifts.
Conversely trim either end in a realization of E(k), extend its order to s − 1 by initial
edges, and use it as Z. Its trimmed order was at most k + 2. All other parts sum to k, so
s is largest. Finally (4) gives (q − s)q ≤ U (q) − e, proving the last assertion.

7


Missing Wiener indices

6

Lluis Eriksson

Where consecutive values stop

Let z(q) be the distance down from U (q) to the smallest missing correction in [q 2 /2, U (q)].
For large q such a correction exists. Indeed U (q) − 1 is absent by Lemma 5, since the last
assertion forces k = 0 by (4). By (8), 0 ≤ z(q) = O(q 3/2 ). For all sufficiently large q we
therefore have
[L(q) + Cq, U (q) − z(q) − 1] ⊆ E(q),

U (q) − z(q) ∈
/ E(q).

(9)

We will use the same comparison twice. The first use concerns E(q) itself, the second the
set of deficits of graphs.
Lemma 6. Suppose z(k) = P (k) + O(k β ) where 1 < β ≤ 3/2 and P is a fixed finite
linear combination of powers with exponents in (1, 3/2], possibly zero. For real x large put
√
√
√
P ( x) + L( x)
√
R(x) = x +
,
δ(x) = x(β−1)/2 .
2 x
√
For each fixed A > 1 there is K such that, for positive integers k ≤ A x in the range of
z and j ∈ {−1, 0, 1}, the expression
F = U (k) − z(k) − L(k + j) − x
√
√
is greater than 10(C +1)(A+1) x if k ≥ R(x)+Kδ(x). It is less than −10(C +1)(A+1) x
for k = ⌊R(x) − Kδ(x)⌋.
√
Proof. For |k − x| ≤ Dx1/4 , with any fixed D,
√
F = 2 x (k − R(x)) + OD (xβ/2 ).
√
Indeed the quadratic remainder is OD ( x), and each power at k or k + j differs from
√
√
its value at x by OD ( x) by the mean value theorem. Outside this window on the
upper side, F ≥ k 2 − x − OA (x3/4 ). Choose D large enough for positivity with the stated
margin there and to contain R(x) well inside the window. Then fix K large enough in
√
the expansion, using x δ(x) = xβ/2 and δ(x) ≤ x1/4 . For β = 3/2 the lower test may
leave this window. In that case the estimate F ≤ k 2 + 2k − x gives the assertion directly
when K is large.

8


Missing Wiener indices

Lluis Eriksson

Proposition 7. Under the hypotheses of Lemma 6,
z(q) = 2qR(q) + O(qδ(q)).

(10)

In particular for every fixed r ≥ 1,
z(q) = 2q

3/2

r
8∑
+
q αj + Or (q αr+1 ).
3 j=2

Proof. Take A > C0 + 5 large and K as in Lemma 6. For
√
⌈R(q) + Kδ(q)⌉ ≤ k ≤ ⌊A q⌋,

s = q − k,

place the interval (9) for k at both bases B(s), U (s) using Lemma 5. In increasing order
the spacings are
B(s) − U (s − 1) = s + 1,
U (s) − B(s) = s.
The residual parameter in the next interval equals k or k − 1. Consecutive intervals
overlap by the positive comparison in Lemma 6, since the spacing is at most q + 1 and the
lower endpoint costs at most L(k + j) + C(k + j) + 1 after rounding.
The lower endpoints
√
increase along this sequence since L(k) + Ck changes by O( k) while the bases increase
by order q. The first interval meets (8), as its position is U (q) − 2Aq 3/2 + OA (q). The
last reaches at least U (q) − 2qR(q) − O(qδ(q)) by expanding U (q − k). This proves the
upper bound on z.
For the other direction set k = ⌊R(q) − Kδ(q)⌋, s = q − k. We claim that
e∗ = B(s) + U (k) − z(k)

(11)

is missing. It is B(s) + q + O(q 3/4 ) and is excluded from the copy at B(s) by definition.
√
Every relevant copy has residual parameter O( q) by Lemma 5. Copies with base below
B(s) have value at most
U (s − 1) + 3 + U (k + 1) = B(s) + O(q 3/4 ).
Indeed the two lower shifts at s obey this bound, and for s′ < s the maximum U (s′ ) +
U (q − s′ ) increases with s′ in the relevant range. Copies above B(s)
√ start at U (s) or
higher. At s and s + 1 their values are at least U (s) + L(k + j) − O( k) for j = 0, −1 by
(4). These exceed e∗ by the negative comparison and U (s) − B(s) = q − k. For s′ ≥ s + 2
the bases already exceed e∗ . This proves the claim.
Thus z(q) ≥ U (q) − e∗ = 2qR(q) + O(qδ(q)). Starting with P = 0, β = 3/2, formula
√
√
√
(10) replaces P (q) by 2q 3/2 + q(P ( q) + L( q)) and β by (1 + β)/2. Iteration gives
the expansion.

9


Missing Wiener indices

7

Lluis Eriksson

Counting the missing corrections

The two extra bases U (s − 1) + 2 and U (s − 1) + 3 can fill holes of the copy at U (s − 1).
To measure this effect, define
Vq = |E(q) △ E(q + 1)| + |E(q) △ (1 + E(q))|,
where △ denotes symmetric difference. This estimate is needed even though each extra
base moves by only a constant.
Lemma 8. For every ε > 0, Vq = Oε ((q + 1)1+ε ).
Proof. Fix A > C0 + 5. Set lq = ⌈L(q) + Cq⌉ and uq = ⌊U (q) − C0 q 3/2 ⌋. For large q we
have, up to a symmetric difference of size O(q),
E(q) = [lq , uq ] ∪

q
[

[

(a + E(q − s)).

√
s=q−⌊A q⌋ a∈A(s)

(12)

In fact the right side is contained in E(q) by (8) and Lemma 5. Every element of E(q)
above uq occurs in the union by (4) and Lemma 5. Below lq the number of possible values
is O(q) by (4).
For two unions the cardinality of their symmetric difference is bounded by the sum of
those for corresponding sets, with absent sets taken as empty. Translate (12) by one, and
also compare it with the model at q + 1 matching by the same s. The central intervals
change by O(q) positions, since their endpoints move by O(q). Only a bounded number
√
of s are unmatched. Each costs O(q) since its residual parameter is O( q). Matched
shifts are identical for the comparison with q + 1, so for a fixed constant D we obtain
√
⌊A q⌋

Vq ≤ Dq + 4

∑

Vk .

k=0

This gives the assertion by strong induction. Indeed the sum of the comparison powers
(k + 1)1+ε on the right is OA,ε (q 1+ε/2 ). Take the starting point large enough to absorb
the multiplier four, then enlarge the inductive constant for the finite initial range.
By the triangle inequality for symmetric difference, bounded translations together
with a unit change of parameter also cost Oε ((q + 1)1+ε ).

10


Missing Wiener indices

Lluis Eriksson

Proposition 9. For every ε > 0 the number of missing corrections satisfies
h(q) = 2q 3/2 + 2

∑
√
0≤k≤ q

h(k) + Oε (q 1+ε ).

Proof. Count first below q 2 /2. By (4) and (8) this gives L(q) + O(q). Above it, partition
downwards from U (q) into the successive pairs of intervals
(B(s), U (s)],

(U (s − 1), B(s)],

s = q − k,

k = 0, 1, . . . .

(13)

√
We need only k ≤ q + Dq 1/4 for some fixed large D. Indeed in the upper half starting
at q 2 /2 the first omission is U (q) − 2q 3/2 + O(q 5/4 ) by Proposition 7.
√
Take first k+4 ≤ q. Up to the endpoints the first interval receives exactly B(s)+E(k).
In the second the contribution is
(

)

U (s − 1) + E(k + 1) ∪ (2 + E(k)) ∪ (3 + E(k)) .
Here too endpoint positions are left aside. To check this description, Lemma 5 restricts
√
the largest part to s′ = q − O( q). The bases at s are ordered relative to U (s − 1) by
U (s − 1) < U (s − 1) + 2 < U (s − 1) + 3 < B(s) < U (s).
Here U (k + 1) + 3 < s − 1, so each displayed contribution fits. The lower base B(s − 1)
reaches at most B(s − 1) + U (k + 1) < U (s − 1), as do the smaller shifts at s − 1. For
s′ ≤ s − 2 even U (s′ ) + U (q − s′ ) is at most U (s − 2) + U (k + 2) < U (s − 1), by monotonicity
and q ≥ (k + 4)2 . All bases at s + 1 or above exceed U (s). At the right endpoint of
each interval there can also be the start of the next copy. Including or discarding these
endpoints affects the count by O(1) per pair.
By Lemma 8 we may discard the two translated extra sets in counting the second
interval at a cost of Oε ((k + 1)1+ε ). Thus the number of holes in the pair is
s − |E(k)| + s + 1 − |E(k + 1)| + Oε ((k + 1)1+ε )
= 2(q − k 2 ) + 2h(k) + Oε ((k + 1)1+ε ).
Here |h(k + 1) − h(k)| ≤ 2k + 3 + Vk and the exact linear adjustment before replacing
h(k + 1) is −8k − 4.

11


Missing Wiener indices

Lluis Eriksson

√
There remain O(q 1/4 ) pairs with k = q + O(q 1/4 ). Each misses at most O(q 3/4 )
positions. In fact the copies at B(s) and U (s − 1) suffice for this bound, since U (k) and
U (k + 1) differ from either interval length by O(q 3/4 ), and h(k) + h(k + 1) = O(q 3/4 ).
√
Their total cost is O(q). Extending the main sum to ⌊ q⌋ costs O(q) too. Now
2

∑
√

(q − k 2 ) = 43 q 3/2 + O(q).

0≤k≤ q

Adding L(q) and summing the errors proves the recurrence.
Corollary 10. For fixed r ≥ 1,
h(q) =

r
∑

cj q αj + Or (q αr+1 ),

c1 = 2,

j=1

cj+1 =

2cj
.
1 + αj

Proof. Start with the estimate h(q) = O(q 3/2 ). For 1 < α ≤ 3/2, comparison with an
integral gives
∑
q (1+α)/2
kα =
+ O(q α/2 ).
1
+
α
√
k≤ q
For the required depth take 0 < ε < 2−r−1 in Proposition 9. Each substitution gives the
next coefficient and replaces the exponent of the error by its average with one.

8

Returning to graphs of fixed order

We need to know that all sufficiently large deficits are attained, including those outside
the range of Proposition 3. Here a short version of the argument of Krnc and Škrekovski
[1, Observation 6 and Lemma 9] suffices.
Lemma 11. For a sufficiently large fixed A and all large n, every integer deficit between
An3/2 and Pn − bn occurs.
√
Proof. For ⌊A n⌋ ≤ q ≤ 6n, (7) and its size bound allow the two ends to fit in order n.
Thus the deficits contain
[nq − cq 2 , nq − L(q) − Cq].
Take c = 1/8192. The left endpoints increase over this range, and for large A the width is
at least cq 2 /2 > n + 2, so the intervals overlap. Their union reaches 5n2 for large n.

12


Missing Wiener indices

Lluis Eriksson

√
Take now a path on n − a vertices with a = ⌈3 n⌉ extra leaves at the first vertex. Its
( )
deficit is at most n a2 < 5n2 by (6) with parts 1, . . . , a − 1 and initial edges at the other
end. As long as the path has at least two vertices, transfer the leaves one by one to its
second vertex. When all have moved, the first vertex becomes an additional leaf, so we
can repeat with a + 1 leaves and a shorter path.
At a stage with j leaves at the first vertex and a − j at the second, moving one back to
the first changes W by n − 2j − 3, by counting j + 1 vertices closer and all other vertices
except the moving one farther. The absolute change is at most n. At every stage at least
a/2 leaves have the same parent and allow at least n unit decreases of W for large n.
The resulting intervals overlap along this whole sequence, which ends at the star. Adding
edges among its leaves reaches the complete graph.
The last omission.

We show that with P, β, R, δ as in Lemma 6,
M (n) = nR(n) + O(nδ(n)).

(14)

Use a fixed A larger than the constant in Lemma 11 by at least two. For k between
√
⌈R(n) + Kδ(n)⌉ and ⌊A n⌋ the deficits contain
[nk − U (k) + z(k) + 1, nk − L(k) − Ck].
This follows from (9) and the order bound k + 4 after trimming. The interval at k meets
the one at k − 1 when both are in range, by the positive comparison for j = −1 in
Lemma 6. Indeed the right endpoints increase and the comparison places the new left
endpoint below the previous right endpoint. Thus coverage continues into Lemma 11.
This gives the upper estimate.
Take k = ⌊R(n) − Kδ(n)⌋. The deficit
D∗ = nk − U (k) + z(k)
is missing at parameter k. It lies below n2 /16 for large n. Smaller
√ parameters cannot attain
it. For k − 1 the maximum is at most n(k − 1) − L(k − 1) + O( k) by (4), strictly smaller
by the negative comparison. For k − 2 and below use D∗ = n(k − 1) + O(n3/4 ). Larger
parameters up to n/8 start at least at n(k + 1) − U (k + 1) > D∗ , since z(k) = O(k 3/2 ).
Proposition 3 now proves the omission, giving (14).

13


Missing Wiener indices

Lluis Eriksson

Taking P = 0 first and then using the expansions in Proposition 7 in (14) gives the
claimed coefficients 1, 4/3, 4/3, . . . for M (n). The interval from bn up to the first missing
value has length Pn − bn − M (n), greater than half the full range for large n. This proves
its uniqueness as the longest interval.
√
The total number of omissions. For p = ⌊ n⌋ − 1, consider deficits in (n(i − 1), ni],
1 ≤ i ≤ p. Among parameters 0 ≤ q ≤ p, only q = i can contribute to this interval, by
Proposition 3 and n − U (i) ≥ 1. It contributes all |E(i)| values. The next parameter p + 1
√
√
can reach into this region by at most O( n) positions since U (p + 1) − n = O( n), and
n(p + 2) − U (p + 2) > np for large n. Thus through np the number of holes is
p
∑
(

√
)
n − (i + 1)2 + h(i) + O( n) = 32 n3/2 +

i=1

∑
√
1≤i≤ n

h(i) + O(n).

Here we used U (i) + 1 = (i + 1)2 and h(p + 1) = O(n3/4 ). By (14), beyond np at most
√
O(n1/4 ) further intervals of length n need attention. In each, i = n + O(n1/4 ). Its
own parameter already leaves at most h(i) + max(0, n − U (i)) = O(n3/4 ) holes, using the
construction in (2). This gives
H(n) = 23 n3/2 +

∑
√

h(i) + O(n).

(15)

1≤i≤ n

Corollary 10 and integral comparison yield aj+1 = cj /(1 + αj ) for j ≥ 1. In particular
a2 = 4/5, and the recurrence gives the remaining coefficients in Theorem 1.
□
What the powers measure.
The leading contribution to H is the unused space
between consecutive ranges [ni − U (i), ni]. Within each range there are two sources of
loss. The smallest correction costs 23 i3/2 + O(i) positions. The isolated copies at the
opposite end contribute another 43 i3/2 to leading order. Each such copy has its own
internal omissions, which enter (15) through Proposition 9. The endpoint problem uses
the first gap between copies instead of their total length. This accounts for the different
coefficient sequences. All expansions concern fixed depth. No uniform error in the depth
is asserted.

14


Missing Wiener indices

9

Lluis Eriksson

Finite checks and formal scope

The proof above is independent of computation. For a finite check of the layer description,
we generated every strictly increasing list with sum q ≤ 14. A nonempty list prescribes
a trimmed order two more than its largest part, and prescribes the distance layers by
(3). In each positive layer every vertex chooses a nonempty subset of the previous layer
as neighbours. Within a layer every edge is optional. No other edges are possible, and
these choices suffice since each vertex has a descending path. Thus every trimmed end is
represented, with possible repetitions from orderings within layers. For the empty list use
one vertex.
The following counts use direct graph distances. The column N counts generated
graphs, and F counts distinct corrections for one end. For the two ends we take all sums
for complementary parameters.
q

N

F

min E(q)

|E(q)|

h(q)

1
2
4
8
10
12
14

2
6
42
994
4622
26258
82614

2
3
9
30
48
73
101

2
4
10
24
32
40
50

2
4
11
36
58
85
118

2
5
14
45
63
84
107

The full data are in certificate.json, reproduced by python verify.py check. The
36 theorems in Wiener.lean use only Init in Lean 4.36.0. They prove the numerical chord
bounds, the bridge algebra, the summation over repeated layers, the price bound for two
lists, the construction and count of a list of distinct excluded deficits given the band
constraint, the conditional cubic bound at square orders, and selected local identities and
inequalities. The graph structure, the interval coverage and the asymptotic arguments
are proved here on paper. The formal file does not prove Theorem 1.
OpenAI Codex assisted with research, proofs, drafting and verification.

References
[1] M. Krnc and R. Škrekovski. On Wiener inverse interval problem. MATCH Commun. Math.
Comput. Chem. 75 (2016), 71 to 80.
[2] M. Knor, R. Škrekovski and A. Tepeh. Mathematical aspects of Wiener index. Ars Math.
Contemp. 11 (2016), 327 to 352.
[3] J. Sedlar. On Wiener inverse interval problem of trees. Ars Math. Contemp. 15 (2018), 19 to
37.

15
