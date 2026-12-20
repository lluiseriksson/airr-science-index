# The inverse Wiener problem for balanced binary trees

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1CSKR78NXW8ZF9YY/](https://airr.science/papers/ARR-2026-1CSKR78NXW8ZF9YY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1CSKR78NXW8ZF9YY/ARR-2026-1CSKR78NXW8ZF9YY-v1.pdf](https://airr.science/papers/ARR-2026-1CSKR78NXW8ZF9YY/ARR-2026-1CSKR78NXW8ZF9YY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1CSKR78NXW8ZF9YY` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave213
- **AIRR-RATING-1.4 Screening:** 7.75/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261cskr78nxw8zf9yy.v1](https://n2t.net/ark:/77985/a1arr20261cskr78nxw8zf9yy.v1)

## How to Cite

> Lluis Eriksson (2026). The inverse Wiener problem for balanced binary trees. AIRR.SCIENCE, ARR-2026-1CSKR78NXW8ZF9YY (v1). https://airr.science/papers/ARR-2026-1CSKR78NXW8ZF9YY/

```bibtex
@article{arr_2026_1cskr78nxw8zf9yy,
  author  = {Lluis Eriksson},
  title   = {{The inverse Wiener problem for balanced binary trees}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1CSKR78NXW8ZF9YY (v1)},
  url     = {https://airr.science/papers/ARR-2026-1CSKR78NXW8ZF9YY/},
}
```

## Abstract

Which integers are sums of pairwise distances in a binary tree whose levels are full except possibly the last two? We prove Bereg and Wang's conjecture. Exactly 1598 positive integers are missing and the largest is 8863. A representation of any larger integer w uses O((w)²) distinct rooted subtrees. The proof pairs the external path length with a sum of squared differences of subtree sizes. A finite collection of intervals in these statistics reproduces itself under joining. We also determine the leading exponential rate of the number of unlabelled representations for each w. With only one variable level, the set of indices has lower density 3/5 and upper density 9/10. We compute the first correction to the count in each height range. A Lean proof checks existence for every w>8863.

## Full Text

AIRR.SCIENCE · ARR-2026-1CSKR78NXW8ZF9YY v1 [Mathematics] 20 Dec 2026

The inverse Wiener problem
for balanced binary trees
Lluis Eriksson

Abstract
Which integers are sums of pairwise distances in a binary tree whose levels are
full except possibly the last two? We prove Bereg and Wang’s conjecture. Exactly
1598 positive integers are missing and the largest is 8863. A representation of any
larger integer w uses O((log w)2 ) distinct rooted subtrees. The proof pairs the external
path length with a sum of squared differences of subtree sizes. A finite collection of
intervals in these statistics reproduces itself under joining. We also determine the leading
exponential rate of the number of unlabelled representations for each w. With only
one variable level, the set of indices has lower density 3/5 and upper density 9/10. We
compute the first correction to the count in each height range. A Lean proof checks
existence for every w > 8863.

1

Two variable levels suffice

The Wiener index W (T ) is the sum of graph distances over unordered pairs of distinct
vertices. A binary tree is rooted, each vertex having zero, one or two children. Write Fk
for the trees of height H in which every vertex of depth less than H − k has two children.
Depth starts at zero and height counts edges. Put Wk = {W (T ) : T ∈ Fk }. We disregard
the order of the children.
Bereg and Wang introduced these classes [3, 4] and found every integer from 8864 through
30224 in W2 by computation [3, pp. 852, 858]. The following result settles their Conjecture
11, including the proposed threshold.
Theorem 1. There are exactly 1598 positive integers outside W2 . The largest is 8863. For
each w > 8863 one can construct a tree in F2 of index w using O((log w)2 ) records. Each
record joins two earlier trees under a new root, allowing an empty child. The construction
takes polynomial time in the bit length of w with this output convention.
up to an additive error
pTheorem 6 gives the logarithm of the number of representations
p
o( w/ log w). In particular that logarithm has order w/ log w for every sufficiently large
w. Theorem 9 quantifies the failure of cofiniteness for F1 , answering the question of [3,
p. 857]. Thus two is the least possible number of variable levels.
Relation to earlier work. The inverse problem for unrestricted trees and its history are
surveyed in [5, Section 3]. Wagner, Wang and Yu [7, Theorem 1.1] obtained cofiniteness
even for caterpillars of maximum degree three. This already suffices for binary trees without
a balance constraint, by rooting at a leaf. The trees here have logarithmic height and
W (T ) = n2 log2 n + O(n2 ) at order n. Wagner [6] enumerated highly balanced trees by
order. We use the same unordered pair recursion and show how to impose an exact distance
sum at the leading exponential rate. For the one level problem, the extrema at fixed order
and their monotonicity were studied in [3, Section 6]. The gaps within the extremal intervals
require additional control.
1


Idea of the proof. For a tree of fixed size we vary two integers S, E such that increasing
S by one moves the target by about the order of the tree, and varying E fills the intervening
values of one parity. Both statistics have simple addition laws. The ends of the intervals for
S are chosen so that rounding a size into two halves introduces no error at all. The cost of
this rounding in E is at most one.

2

Coordinates and a finite certificate

Put an external leaf in each empty child position, including the empty root for an empty
tree. Call these leaves slots. Let r be their number and S their total depth. At a vertex let
a, c count the slots below the two children. Define
E=

X

(a − c)2 ,

P (r, S) = (r + 1)S − 3r(r − 1).

vertices

The number of vertices is r − 1. If the two child triples are (a, x, i) and (c, y, j), the new
triple is

(r, S, E) = a + c, x + y + a + c, i + j + (a − c)2 .
(1)
On the completed tree, S and E are the Sackin index and the quadratic Colless index [1].
For a related expression of the latter via the total cophenetic index see [2, Proposition 4.1].
We use their joint attainable values. The empty tree has triple (1, 0, 0).
Lemma 2. For every tree,
W = P (r, S) − E,

E≡S

W ≡ rS

(mod 2),

(mod 2).

Proof. The total depth of the vertices is D = S − 2(r − 1) by induction. With child orders
n1 , n2 and depth sums D1 , D2 , the additional distances beyond the two internal Wiener
indices sum to
(D1 + n1 )(1 + n2 ) + (D2 + n2 )(1 + n1 ).
This counts pairs with the root and pairs across the root. Substitution of n1 = a−1, n2 = c−1
and the formulas for depth proves the identity by (1), starting at the empty tree. The
congruences follow since (a − c)2 ≡ a + c (mod 2).
Let Bh consist of trees whose slots have depths in {h − 1, h, h + 1}. For h ≥ 2 these trees
have full vertex levels through depth h − 2. Conversely, any nonempty tree in F2 lies in
S
Bmax(2,H) . Thus F2 = h≥2 Bh . Overlap of the classes is harmless.
For b > 0 put z+ = max(z, 0) and define
fb (r) = r − 61b + (r − 57b)+ − (r − 64b)+ + (r − 71b)+ + (r − 94b)+ ,

(2)

L(h, b, r) = hr + fb (r).
The induction propagates the following property, denoted by T (h, b).
48b ≤ r ≤ 96b,
2r − 2 ≤ E ≤ 4r + 2,

L(h, b, r) ≤ S ≤ L(h, b, r) + 5b,

E≡S

(mod 2)

=⇒

(r, S, E) occurs in Bh .

(3)

All variables here are integers. To explain the constants, for h = 6 the minimum possible S
is 6r + max(r − 64, 2r − 128). Indeed the slots of a tree with minimum total depth differ in
depth by at most one, as seen by replacing a deepest sibling pair by one slot and expanding a
shallowest slot. The excess of our lower endpoint above this minimum at 48, 57, 64, 71, 94, 96
is respectively 3, 3, 10, 3, 3, 5. Linear interpolation gives (2). This leaves enough variation in
E even near r = 64, where the minimum itself is attained by a perfect tree.
2


Lemma 3 (Finite certificate). Property T (6, 1) holds. Every integer from 8864 through
853058 occurs in F2 . Exactly 1598 integers in [1, 8863] are missing, including 8863.
Proof. Here are full replication instructions. Store a table Dh of triples for Bh . Start with
D0 = {(1, 0, 0), (2, 2, 0)}. Form Dh+1 from all pairs of elements of Dh by (1), allowing
repetition. At h + 1 = 1 also insert the empty tree. Retain one copy of each triple. This is
exhaustive by the two children rule. Write Dh [r, S] for the set of last coordinates. A run is a
maximal interval with step two in that set, written [l, u]2 . Table 1 gives intermediate checks.
Table 1: Exact state counts before any truncation. A row is one pair (r, S).
h

0

1

2

3

4

5

6

Rows
Triples
Runs

2
2
2

4
4
4

9
10
9

25
53
36

81
794
254

289
18621
1724

1089
372820
10274

At h = 6 the following test succeeds for all 294 rows. For each integer r from 48 through
96, and each j = 0, . . . , 5, test that the row with S = L(6, 1, r) + j contains a run with
l ≤ 2r − 2,

u ≥ 4r + 2.

This is slightly stronger than (3) when S is odd. Figure 1 shows the choice of rows.
S − Smin
15
10
5
0

r
48

56

64

72

80

88

96

Figure 1: Path lengths passing the energy test at h = 6, measured above the minimum at
each slot count. The dark bars select the six consecutive values used in the induction. Pale
bars show the other available values.
For the exclusion calculation form A = {P (r, S) − E : (r, S, E) ∈ Dh , 2 ≤ h ≤ 6}. The
checks are
|A| = 48367,

|A ∩ [1, 8863]| = 7265,

8863 ∈
/ A,

min{j > 8863 : j ∈
/ A} = 31489.

For h ≥ 7, a perfect tree with 63 vertices is already present as an isometric subtree. Its
Wiener index is 12864. This proves that the exclusions persist.
For a short check of the last exception, odd W requires odd r. Within any Bh with h ≥ 2,
one can prune a deepest vertex until the first h − 1 levels alone remain, or fill vacancies up
to height h. Both extrema of W therefore increase strictly with r. The relevant ranges are
(h, r)
min W
max W

(5, 53) (5, 55) (6, 51) (6, 53) (6, 55) (6, 57)
8153
8933
7352
8078
8828
9618
8412
9162
8081
8913
9768 10643

Smaller h give at most 2304. For the two surviving columns at h = 6, testing E =
P (r, S) − 8863 against the extreme energies of each row leaves only (53, 321, 203) and
3


(55, 329, 651). Applying the same test to the two child rows leaves only the following choices,
up to exchange.
(a, x)

(c, y)

Required i + j

(25, 124)
(16, 64)

(28, 144)
(39, 210)

194
122

Obstruction
Both rows contain only multiples of 18.
i = 0, j ∈ [22, 116] ∪ [126, 148].

To verify the positive interval beyond 31488, keep the exact runs for 2 ≤ h ≤ 6. At
each of heights 7, 8 construct a smaller table as follows. Keep slot counts r ≤ 392 and use
only a = ⌊r/2⌋, c = r − a. In each child row take a longest run, preferring the least lower
endpoint. For every pair of such rows insert
[l1 + l2 + (a − c)2 , u1 + u2 + (a − c)2 ]2

at (r, x + y + r).

For each output row keep just a longest inserted run with the same tie rule. The tables have
4161 and 13917 rows. The sum of two progressions of step two fills the indicated progression,
so this procedure only discards witnesses.
Finally, from all seven tables take the runs at odd r. Project each to [P (r, S)−u, P (r, S)−
l]2 . For p = 0, 1, set z = 8864 + p. While z ≤ 853058 + p, take a projected progression
containing z with greatest upper endpoint v, and set z ← v + 2. The even pass takes 287
steps and stops at 853066. The odd pass takes 286 and stops at 853441. No step encounters
an empty choice. This proves the claimed coverage. Section 6 describes the proof terms for
these finite tests.

3

From one scale to every larger integer

Lemma 4. If T (h, b) holds, then T (h + 1, 2b) holds.
Proof. Let r, S, E satisfy the new bounds and put a = ⌊r/2⌋, c = ⌈r/2⌉. Both are in
[48b, 96b]. Since no integer lies strictly between them,
(r − 2t)+ = (a − t)+ + (c − t)+

(t ∈ Z).

In particular L(h + 1, 2b, r) = L(h, b, a) + L(h, b, c) + r. Thus S − r = x + y for admissible
child path lengths. One choice is
x = min{L(h, b, a) + 5b, S − r − L(h, b, c)}.
It remains to express v = E − (a − c)2 as a sum of two energies with prescribed parities x, y.
The parity is correct since v ≡ S − r (mod 2). Put ϵx = x mod 2, and likewise for y. The
sum of
[2a − 2 + ϵx , 4a + 2 − ϵx ]2 ,
[2c − 2 + ϵy , 4c + 2 − ϵy ]2
reaches from 2r − 4 + ϵx + ϵy to 4r + 4 − ϵx − ϵy . The upper endpoint suffices. At the lower
end v ≥ 2r − 3, and if v = 2r − 3 then ϵx + ϵy = 1. This proves the lemma by (1).
Fix h = 6 + k, b = 2k . Lemmas 3 and 4 give T (h, b) for every k ≥ 0. For odd r in the
allowed range write L = L(h, b, r) and put
Ar = P (r, L + 1) − 4r,

Br = P (r, L + 5b − 1) − 2r.

Every integer w ∈ [Ar , Br ] occurs. Indeed take


t = min L + 5b,


w + 3r(r − 1) + 4r + 2
r+1
4


,

S = t − ((t − w) mod 2).


Then t ≥ L + 1, and E = P (r, S) − w has parity S and is at most 4r + 2. If the floor
determines t, the loss in P due to rounding is less than 2(r + 1), giving E > 2r. Otherwise
S ≥ L + 5b − 1 gives E ≥ 2r directly.
Lemma 5. For k ≥ 3, the intervals [Ar , Br ] overlap from each odd r to the next, including
the change of scale after r = 96b − 1.
Proof. Here h ≥ 9, b ≥ h − 1 and −r ≤ fb (r) ≤ r − 5b by (2). Write L′ for the next lower
path length at r + 2. Within the scale the slopes of fb are between one and three. Across
the scale boundary,
fb (96b − 1) = 69b − 3,

f2b (96b + 1) = −26b + 1.

Hence L′ ≤ L + 2h + 5 + b in both cases. With v = L + 5b − 1 we get L′ + 1 ≤ v + 11 − 2h,
as 4b ≥ 4h − 4. Consequently
Ar+2 − Br ≤ (r + 3)(v + 11 − 2h) − 3(r + 2)(r + 1) − 4(r + 2) − Br


= 2 v − (h + 1)r − r + 19 − 6h < 0.
Both endpoints increase. Indeed each path length argument in P increases by at least
2h, even at a scale change, and is at least (h − 1)r. Thus the increase in P is at least
2(h − 1)r + 2h(r + 3) − 12r − 6 > 8.
Proof of Theorem 1. At h = 9, b = 8, r = 385, the interval begins at 853058. Lemma 5 and
the finite certificate now cover every larger integer since Ar tends to infinity. The exclusion
part is in Lemma 3.
For the compressed construction find the first scale whose last right endpoint suffices,
then the first odd r on it with Br ≥ w, by binary search. The preceding formulas give S, E.
At every split in Lemma 4, choose x as displayed and take
i = min{4a + 2 − ϵx , v − (2c − 2 + ϵy )},

j = v − i.

At h = 6 use the finite witnesses. Repeated requests for a triple on the same level use the
same record.
At depth d of this recursion there are at most two slot counts, by repeated halving. At
most one occurrence has a path length strictly inside its interval, since the split saturates
one child and an endpoint forces both children to endpoints. There are thus at most five
pairs of slot count and path length. Each pair admits two energy endpoints, giving at most
ten distinct triples at endpoints. If Nd counts distinct triples at depth d, each parent triple
gives at most one child strictly inside its energy progression, so Nd+1 ≤ Nd + 10. The depth
is O(log w) and the finite library is fixed. This proves the record bound. The integers used
have O(log w) bits, giving polynomial bit complexity. For instance, the supplied construction
at w = 1018 has 200940394 vertices and 514 nonempty records.

4

How many trees realize a given integer?

We now count rooted isomorphism classes, with unordered children. Write R(w) for the
number of such classes in F2 of index w. The natural size variable z = z(w) > 1 is the
solution of z 2 log2 z = w. We use natural logarithms for counts.
For Bh , let m = 2h−2 , the number of vertices on the last compulsory level. Denote by
pm (t) its counting polynomial in the slot count. The unordered pair recursion of [6] gives
p1 (t) = t2 + t3 + 2t4 + 2t5 + 2t6 + t7 + t8 ,
5

p2m (t) =

pm (t)2 + pm (t2 )
.
2

(4)


Indeed, for m = 1 the children have four possible types with slot counts 1, 2, 3, 4. For general
m, all counts from 2m to 8m occur, with unique extremes.
For a fixed power of two M , let JM (x), 2 ≤ x ≤ 8, be the maximum Shannon entropy
divided by M of a probability distribution on the individual trees counted by pM , subject
to mean slot count M x. Define
J(x) = lim JM (x),
M →∞

Φ(y) =

J(2y−j )
.
j∈Z: 2≤2y−j ≤8 2y−j
max

Limits in M, m throughout this section are along powers of two. The function Φ is periodic
of period one.
Theorem 6. The limit defining J exists and 0 ≤ JM − J ≤ (log 2)/M uniformly. The
function Φ is continuous and bounded away from zero. As w tends to infinity through the
integers,
log R(w) = z Φ(log2 z) + o(z).
The same formula holds for unrooted isomorphism classes admitting at least one such rooting.
The main point is the lower bound. Counting by order alone allows a polynomial number
of different indices to share the count unevenly. We reserve a small subtree to make the
index exact, and then let its relative size tend to zero.
Lemma 7. If r/m → x ∈ [2, 8] with 2m ≤ r ≤ 8m, then
1
log[tr ]pm (t) −→ J(x).
m
Proof. Fix M , and put q = m/M . The q subtrees in the complete top part can be assigned
in order. Forgetting the order costs a factor at most 2q−1 , since there are q − 1 internal
vertices above them. Thus the coefficient lies between 21−q [tr ]pM (t)q and [tr ]pM (t)q .
The logarithm of this latter coefficient divided by m tends to JM (x). Here are details
for the exact sum constraint. The alphabet has fixed finite size. Each frequency vector
has multinomial count with logarithm q times its entropy plus OM (log(q + 1)), and there
are polynomially many vectors. Entropy is continuous on the simplex. The maximum
at prescribed mean is continuous by compactness and by mixing with an extreme letter
to perturb the mean. For the lower bound, take an optimizer at mean r/q, round its
multiplicities to integers summing to q with bounded errors, then correct the bounded total
discrepancy one unit at a time. Every intermediate letter size exists, and a change toward
the target is always possible until the sum is correct. The entropy cost tends to zero.
It follows that the lower and upper limits lie in [JM (x) − (log 2)/M, JM (x)] for every
M . This proves existence, independence of the sequence and the uniform error estimate for
JM . In particular J is continuous, concave and zero at both endpoints. It is positive in the
interior since J1 (5) = log 10 by the uniform law. Extending J(x)/x by zero outside [2, 8]
proves continuity of the locally finite maximum defining Φ. Each phase has a representative
in [3, 6], so the minimum is positive.
We will need a wider range of energies in part of the interval of slot counts.
Lemma 8. Let h = 6 + k, b = 2k , k ≥ 1. For 78b ≤ r ≤ 82b and L(h, b, r) ≤ S ≤
L(h, b, r) + 5b, all energies
2r ≤ E ≤ 4r + 16b2 ,

E≡S

occur in Bh .
6

(mod 2)


Proof. Split the slot count as a = ⌊r/2⌋ − j, c = ⌈r/2⌉ + j for 0 ≤ j ≤ 2b. Each child lies
between 71b/2 and 94b/2. On this interval fb/2 is affine and the two lower path lengths still
sum to L(h, b, r) − r. Thus the split of S works as before. By T (h − 1, b/2) the child energy
sum includes all values of parity S − r from 2r − 2 to 4r + 2. After adding (a − c)2 the
parity is S. Consecutive shifts differ by at most 16b + 4, less than 2r. The first shift is at
most one and the last is at least 16b2 .
Proof of Theorem 6. Uniformly in Bh ,
S = hr + O(r),

E = O(r2 ),

W = r2 log2 r + O(r2 ).

(5)

Indeed, a vertex at depth i has at most 2h+1−i slots below it and the counts at that depth
sum to at most r. Summing the resulting bounds on squares proves the energy bound.
Now r/z → 1 for every representation and only boundedly many values of h are possible.
There are O(z) choices of r. In bounding R(w) from above we can therefore keep just the
largest order coefficient at a cost O(log z) in the logarithm. Along any subsequence with
r/m → x this gives an upper bound J(x)/x + o(1) after division by z, by Lemma 7. Since
z/m − r/m → 0 and m is dyadic, this is at most Φ(log2 z) + o(1), using the continuous
extension by zero.
For the other direction choose m attaining the maximum for z, and pass to a subsequence
on which z/m → x. Positivity at every phase and the zero endpoint values force 2 < x < 8.
Fix a sufficiently large power of two q. In the complete top part of the tree consider the q
subtrees with parameter m′ = m/q. Set
y=

qx − 5
∈ (2, 8).
q−1

For q − 1 positions independently choose trees with r0 slots, where r0 is a nearest integer to
ym′ . Require them all to have one common pair S0 , E0 of maximum multiplicity at this
order. There are only polynomially many pairs by (5). Thus for each position we still have
exp m′ (J(y) + o(1))


choices, by Lemma 7.
Use the remaining position to realize w. Write m′ = 16b, and let h′ = 2 + log2 m′ . Vary
its slot count a from 78b to 82b, taking just the parity making r = (q − 1)r0 + a odd. The
whole tree has
S = C(a) + S∗ ,

C(a) = (q − 1)S0 + r log2 q,

E = K(a) + E∗ ,

where the starred coordinates belong to this last subtree. Here K(a) is the fixed energy
of the other subtrees plus the upper vertex contributions. It is independent of the choices
within the prescribed triples. A step of two in a changes K(a) by Oq (m), since only ancestors
of the last subtree change their squared differences.
Put s0 = C(a) + L(h′ , b, a). Lemma 8 yields every integer between
P (r, s0 + 1) − K(a) − 4a − 16b2

and P (r, s0 + 5b − 1) − K(a) − 2a.

(6)

In fact, for each fixed target parity use the path lengths of that parity. They start no later
than s0 + 1 and end no earlier than s0 + 5b − 1. The attainable index has that parity by
Lemma 2. Consecutive shifts of 2(r + 1) are absorbed by the available energy width 2a + 16b2
for large m with q fixed.
The intervals in (6) have length Ωq (m2 ), whereas moving one step changes either endpoint
by Oq (m log m) by (2). They therefore overlap. At the two ends of the progression
7


r/m → x ∓ 1/(8q), respectively. Both endpoints in (6) equal r2 log2 r + Oq (m2 ). Since
w = z 2 log2 z, the union contains w for large m. All the independent choices survive, up to
a factor at most 2q−1 for the upper symmetries.
Consequently lim inf(log R(w))/z ≥ (1 − 1/q)J(y)/x on this subsequence. Letting q grow
proves the lower bound by continuity. The subsequence argument applies to every sequence
of indices. Forgetting the root costs a further factor at most the order, uniformly O(z).

5

What fails with one variable level?

Start with N = 2h slots at depth h and expand a subset of t of them, once each. This gives
exactly the part of F1 with N ≤ r ≤ 2N . We have
r = N + t,

S = hr + 2t,

W ≡ hr

(mod 2).

Let Qh = (h − 3)N 2 + (h + 3)N be the index of the perfect tree with N slots. These trees
bound a block of possible values [Qh , Qh+1 ]. Its endpoints are attained and no other block
enters its interior, by insertion or removal of a deepest vertex. For even h the whole block
misses all odd numbers. In particular there are arbitrarily long intervals without an odd
index. The parity of the order alone does not determine the parity of the index for even
orders. This matters for the interval predictions of [3, Section 6.3].
Theorem 9. Write Dh = Qh+1 − Qh , and set d = 1 for even h, d = 2 for odd h. Then
|W1 ∩ [Qh , Qh+1 )| =

√
d
4
Dh − d3/2 (1 + 2 2) hN 3/2 + O(N 3/2 ).
2
3

The limit points of |W1 ∩ [1, X]|/X form [3/5, 9/10].
√
The correction comes from orders within O( N ) of the perfect trees. To obtain its
coefficient one needs to fill intervals of a single parity almost as long as the extremal range.
We give the construction in detail.

5.1

Moving the marked slots

Mark the t expanded positions among the N original slots. At each original vertex the
difference in slot counts equals the difference in mark counts. New vertices contribute zero
to E. Complementing all marks preserves E, so use u = min(t, N − t) marks. If zv is the
2 + 2z 2
2
mark count under v, expanding each square as 2zleft
right − zv gives
E=

h
X

X

zv2 + u − u2 .

i=1 depth(v)=i

Each inner sum is at most min(u2 , 2h−i u). Summing first a constant bound and then a
geometric progression yields
0 ≤ E ≤ u2 (h − log2 u) + O(u2 )

(u ≥ 1).

(7)

All attainable energies have parity S.
Lemma 10. For large h the following intervals of step two, in the required parity, occur
among the energies.
1. For 100h ≤ u ≤ δN , with δ = 2−14 , there is an interval starting at most O(hu) and
reaching at least Ju2 , where J = h − 10 − ⌈log2 u⌉.
8


2. For δN ≤ u ≤ N/2, there is an interval starting at most O(N ) and reaching at least
20hN .
Proof. A useful ordering of the cells at any fixed depth alternates between the two halves,
and uses the same rule within each half. Every initial segment gives counts differing by at
most one between siblings at every split above the cells. This follows by restriction to the
two halves.
Sparse marks. Use cells of 210 consecutive slots, each cell a complete subtree. Inside a
cell a single mark contributes 10. For two marks let their common path from the cell root
have length i, 0 ≤ i ≤ 9. The squared differences sum to
4i + 2(9 − i) = 18 + 2i.
Thus every pair can vary its contribution by 18, in steps of two, without any change above
the cell.
For 0 ≤ j ≤ J, concentrate all marks in one fixed subtree at depth j, along a nested
sequence of left children. Within this subtree fill cells in the alternating order, two marks
at a time with a possible last singleton. There are enough cells even at j = J. The first
j splits contribute ju2 . Below these splits each difference above the cells has magnitude
at most three, and at most hu splits are occupied. At j = 0 the minimum energy of this
arrangement is O(hu).
To connect the arrangements at j and j + 1, begin with the two child lists at depth j + 1.
Each is already filled in its own alternating order. Transfer marks singly from the right
list to the left list until the right is empty, always removing the last mark and inserting at
the first free place. For j < J the left list has sufficient capacity. At the end we have the
specified arrangement at j + 1. At every step at most two singletons occur. The available
interval has width at least 18(u − 2)/2.
The minimum of that interval changes in one transfer by at most 4u + 4 + 14h + 20.
Indeed, the split at depth j changes its difference by two. On the two paths below it the old
differences have magnitude at most three and change by at most one, costing at most seven
per vertex. A cell changes its minimum by at most ten. The width exceeds this bound when
u ≥ 100h and h is large. All progressions have the same parity, so the union connects the
first minimum to at least Ju2 .
18
Dense marks. Take cells
√ of fixed size C = 2 . Split the marks at the root as ⌊u/2⌋ −
j, ⌈u/2⌉ + j for 0 ≤ j ≤ ⌈ 5hN ⌉. Distribute marks within each half by cycling through its
alternating cell order, one mark per cell on each pass. Counts above cells within either half
differ by at most one between siblings. Since the cell averages lie between Cδ − o(1) and
C/2 + o(1), each cell contains between 2 and C − 2 marks for large h.
For each possible cell count, put two of its marks in the first complete group of four
positions, and freeze the others outside the group. Within the four positions the contribution
is either 2 or 4. Thus every split yields an interval of width
j = 0 its lower
√ 2N/C. At
2
endpoint is O(N ). One step changes that endpoint by O( hN + h + C ), from the root,
the two paths and the two changed cells, respectively. This is o(N/C). The last root
contribution is at least 20hN , proving the claim.

5.2

Counting the gaps

Proof of Theorem 9. Put Mr = P (r, hr + 2(r − N )). The progression of step two from the
least to the greatest attained W for r will be called Ir . Both endpoints increase strictly
with r, by adding and removing marks. For consecutive slot counts of a given parity of W ,
the step is d, and
Mr+d − Mr = 2dhr + O(N )
(8)
9


uniformly. For even h this gives one sequence of intervals for even indices. For odd h we use
two sequences, one for each parity.
√
Fix K = 12. Near an end, where 0 ≤ u ≤ K N + 2, the endpoints of Ir are
Mr − 12 hu2 + O(N ),

Mr + O(N ).

(9)

Moreover, a single attained progression reaches within O(N ) of both endpoints. Indeed for
u ≥ 100h use (7) and Lemma 10, noting that hu = O(N ) and
√
u2 | log2 (u/ N )| = OK (N ).
For u < 100h the entire width is√O(h3 ) = O(N ), so a singleton suffices. This includes u = 0.
In the central range u ≥ K N , every r supplies a progression reaching from at most
Mr − 20hN to at least Mr − O(N ). For the sparse part of this assertion, the lower bound
2 ≥ 20hN follows since x2 (h − 11 − log x) is increasing up to δN and exceeds 20hN at
Ju√
2
K N for large h. To see the required O(N ) bound on the initial energy, at j = 0 there are
fewer than N splits above the cells and each squared difference is at most nine. The dense
part follows directly from the lemma.
By (8) these central progressions overlap within each parity. For the first and last central
orders take the full progressions supplied by the lemma, which also satisfy the endpoint
3/2
estimates (9). Thus
√ replacing the attained sets by all of the Ir changes the count by O(N ).
Indeed only O( N ) boundary orders can each cost O(N ), and the union of central intervals
loses at most O(N ) at its two ends per parity.
It remains to sum gaps between consecutive Ir in each sequence. End effects at Qh , Qh+1
cost O(hN ) by (8) and (9) at u = 0, 1. Within√the boundary region write c = 1 on the left
and c = 2 on the right, so that r = cN + O( N ). By (8) and (9) the number of missed
indices of the given parity between Ir and Ir+d is
u2
h dcN −
4

!

+ O(N ).
+

Here√replacing u by the distance to the end at the next order changes the estimate by
O(h N ) = O(N ). The factor 1/2 for counting one parity is already included. Summed
over the sequences, the distances u occur once per
√ integer at√each end, up to O(1) endpoint
terms. The main summand vanishes beyond 2 dcN < K N . Replacing its sum by an
integral costs O(hN ) by monotonicity. The correction at that end is therefore
hN

3/2

Z 2√dc
0

x2
dc −
4

!

4
dx + O(N 3/2 ) = (dc)3/2 hN 3/2 + O(N 3/2 ).
3

Subtracting both corrections from the allowed parity count proves the formula.
Finally Qh+1 /Qh → 4. For ah = |W1 ∩ [1, Qh ]|/Qh the formula gives ah+1 = ah /4 +
3d/8 + o(1). Iterating twice is a contraction, yielding limits 9/10 for even h and 3/5 for odd
h. The deficit relative to the allowed parities in any initial portion of a block is at most the
deficit in the whole block, hence o(Qh ) uniformly. At X/Qh → t ∈ [1, 4] the limiting density
is therefore d/2 + (lim ah − d/2)/t along the corresponding parity of h. This gives exactly
the stated interval.

6

Verification and scope

The finite calculation uses only integers. For a fixed (r, S) one may store the sum of 2E
over attainable energies. For a join, shift the second mask by each occupied position of
10


the first and combine by bitwise union, then shift by (a − c)2 . This gives Table 1 without
enumerating tree shapes.
A second computation stores ordinary vertex triples (n, D, W ) using the pair partition
in Lemma 2. It retains all states through h = 5, then the 38282 states with r ≤ 57 at h = 6.
The minimum at r = 57 exceeds 8863, so the truncation is sufficient. After conversion the
two sets of triples coincide throughout that range. The full list of missing integers is in
checks/coverage.json.
Formal statement. The declaration BW.beregWang in Balanced.lean proves, for each
integer w > 8863, the existence of an integer h ≥ 2 and a binary tree with slot depths in
the indicated band and recursive pair sum w. The predicate for the depth band subtracts
one from h at each descent and tests −1 ≤ h ≤ 1 at an empty slot. The pair sum is defined
directly by the vertex recursion. The proof of Lemma 2 in this model includes the identity
with P − E.
The generated module Balanced.Data contains proof terms for the positive interval and
for T (6, 1). Each row is justified by child rows and unions of progressions of the same parity.
The Lean kernel checks these terms independently of how the rows were selected. The
induction, the choice of path length, overlap and unbounded coverage are also proved in
Lean using only Init. Interpreting the recursion as graph distance uses the pair partition on
paper. The negative certificate, the size of the compressed output, and Theorems 6 and 9
are outside the formal claim.

References
[1] K. Bartoszek, T. M. Coronado, A. Mir and F. Rosselló. Squaring within the Colless
index yields a better balance index. Mathematical Biosciences 331 (2021), 108503. doi
10.1016/j.mbs.2020.108503.
[2] D. J. Bauman and N. A. Rosenberg. Basis statistics for phylogenetic tree shape. Tree
balance formulas beyond expectations. arXiv 2610.40894 (2026).
[3] S. Bereg and H. Wang. Wiener indices of balanced binary trees. In Computational
Science, ICCS 2005, Lecture Notes in Computer Science 3515, 851 to 859, Springer,
2005. doi 10.1007/11428848_109.
[4] S. Bereg and H. Wang. Wiener indices of balanced binary trees. Discrete Applied
Mathematics 155 (2007), 457 to 467. doi 10.1016/j.dam.2006.08.003.
[5] M. Knor, R. Škrekovski and A. Tepeh. Mathematical aspects of Wiener index. Ars
Mathematica Contemporanea 11 (2016), 327 to 352.
[6] S. Wagner. Enumeration of highly balanced trees. Ars Combinatoria 114 (2014), 15 to
32.
[7] S. G. Wagner, H. Wang and G. Yu. Molecular graphs and the inverse Wiener index
problem. Discrete Applied Mathematics 157 (2009), 1544 to 1554. doi
10.1016/j.dam.2008.06.008.

11
