# Maximum distance energy at fixed order and size

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2TV7M7DDPF880TST/](https://airr.science/papers/ARR-2026-2TV7M7DDPF880TST/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2TV7M7DDPF880TST/ARR-2026-2TV7M7DDPF880TST-v1.pdf](https://airr.science/papers/ARR-2026-2TV7M7DDPF880TST/ARR-2026-2TV7M7DDPF880TST-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2TV7M7DDPF880TST` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave198
- **AIRR-RATING-1.4 Screening:** 7.23/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262tv7m7ddpf880tst.v1](https://n2t.net/ark:/77985/a1arr20262tv7m7ddpf880tst.v1)

## How to Cite

> Lluis Eriksson (2026). Maximum distance energy at fixed order and size. AIRR.SCIENCE, ARR-2026-2TV7M7DDPF880TST (v1). https://airr.science/papers/ARR-2026-2TV7M7DDPF880TST/

```bibtex
@article{arr_2026_2tv7m7ddpf880tst,
  author  = {Lluis Eriksson},
  title   = {{Maximum distance energy at fixed order and size}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2TV7M7DDPF880TST (v1)},
  url     = {https://airr.science/papers/ARR-2026-2TV7M7DDPF880TST/},
}
```

## Abstract

Caporossi, Chasset and Furtula conjectured that a path attached to a clique maximizes distance energy over a specified range of graph sizes. We disprove this at 18 vertices and 108 edges, then give counterexamples for every size in an explicit interval of quadratic width. We determine the sharp asymptotic maximum when the number of missing edges grows faster than the order and slower than its square. As the limiting ratio of missing edges to n³/2 passes 2 2/3, the optimal fraction spent on a long path jumps from zero to three quarters. If the ratio diverges, the proposed graph has the correct leading energy. We determine the leading constant in its loss and prove stability for the allocation of missing edges.

## Full Text

AIRR.SCIENCE · ARR-2026-2TV7M7DDPF880TST v1 [Mathematics] 18 Dec 2026

Maximum distance energy
at fixed order and size
Lluis Eriksson
Abstract
Caporossi, Chasset and Furtula conjectured that a path attached to a clique maximizes
distance energy over a specified range of graph sizes. We disprove this at 18 vertices and
108 edges, then give counterexamples for every size in an explicit interval of quadratic
width. We determine the sharp asymptotic maximum when the number of missing edges
grows faster than the order and slower than its square. As the limiting ratio of missing
√
edges to n3/2 passes 2 2/3, the optimal fraction spent on a long path jumps from zero to
three quarters. If the ratio diverges, the proposed graph has the correct leading energy.
We determine the leading constant in its loss and prove stability for the allocation of
missing edges.

1 A counterexample in the experimental range
Let D(G) be the matrix of shortest path distances in a finite simple connected graph. Its
distance energy E(G) is the sum of the absolute values of the eigenvalues of D(G), with
multiplicity. For order n and size m put
( )

q=

n
− m,
2

M (n, q) =

max

|V (G)|=n, |E(G)|=m

E(G).

The path complete graph PK consists of a clique and a disjoint path with one endpoint joined
to a nonempty subset of the clique. The parameters n, m specify it up to isomorphism, as
detailed in Section 3.
Caporossi, Chasset and Furtula [1, Section 3, Conjecture 4] proposed this structure for
(
)
the maximum when m ≤ n−2
2 . We use the explicit extremal reading of Stevanović and Ilić
[2, Conjecture 32] and Aouchiche and Hansen [3, Conjecture 8.12]. The latter ask whether
(
)
M (n, q) = E(PK) for n ≤ m ≤ n−2
2 . The original report describes a heuristic search at
orders 12 through 30.
Theorem 1. At (n, m) = (18, 108) the complete tripartite graph satisfies
E(K6,6,6 ) = 60 >

2608068
≥ E(PK).
44264

Here PK is a clique of order 15 with a path of three new vertices attached by a single edge.
( )
(16)
Indeed 3 · 62 = 15
2 + 3 = 108 and 2 = 120. Two positive eigenvalues below the largest one
contribute eight to the sum of absolute values for the tripartite graph. This illustrates why a
graph with a smaller distance spectral radius can win. The multipartite energy formula is
known [4]. We use it here to compare graphs at a common size.


Lluis Eriksson

Maximum distance energy at fixed order and size

2 Two proofs of the strict comparison
For a matrix X, let ∥X∥∗ be the sum of its singular values. For a real symmetric matrix this
is the sum of the absolute values of its eigenvalues. For a symmetric matrix of trace zero it is
twice the sum of the positive eigenvalues.
A short spectral proof. The distance matrix of K6,6,6 is J + diag(J6 , J6 , J6 ) − 2I, with J
denoting a matrix of ones. Its spectrum consists of 22, two copies of 4 and fifteen copies of
−2, giving energy 60. For PK, order the vertices as the fourteen ordinary clique vertices, the
attachment vertex and the three path vertices. The space of contrasts on the first group gives
thirteen copies of the eigenvalue −1. On vectors constant on that group the matrix acts by
⎛

13
⎜
⎜14
⎜
⎜
Q = ⎜28
⎜
⎜42
⎝
56

1
0
1
2
3

2
1
0
1
2

3
2
1
0
1

⎞

4
⎟
3⎟
⎟
⎟
2⎟ .
⎟
1⎟
⎠
0

The characteristic polynomial of Q is
P (X) = X 5 − 13X 4 − 440X 3 − 1284X 2 − 1108X − 292.
There is one sign variation, and P (29) = −526932, P (30) = 700868. Thus E(PK) < 60. We
give the stronger rational bound of Theorem 1 next.
An integer certificate. Index the vertices from 0 to 17 in the order above. Put D = D(PK)
and take a column p with fourteen entries 8 followed by 7, 10, 13, 17. Then
s = 1T p = 159,

u = Dp = (238, . . . , 238, 199, 278, 377, 502)T ,

h = pT u = 44264.

For each of the fourteen ordinary clique vertices use its singleton indicator a. Also use the
indicators of final segments starting at 14, 15, 16, 17. Give the first fifteen indicators weight
ba = 1 and the last three weight 2. A pair of different clique vertices is separated by two unit
cuts. Each step out along the path adds a cut of weight two. Consequently
2Dij =

∑

ba (ai − aj )2 .

a

Set w = su − h1 and za = sa − (pT a)1. The cut identity gives
hs2 D = s2 uuT − wwT − h

∑

ba za zaT .

(1)

a

Indeed, multiplying the expression for D on either side by sI − 1pT and its transpose kills
the terms depending on just one index. Expanding yields (1). Its two positive semidefinite
parts have the same trace since tr D = 0. Hence ∥D∥∗ ≤ 2uT u/h = 2608068/44264, proving
Theorem 1.

2


Lluis Eriksson

Maximum distance energy at fixed order and size

3 The sharp asymptotic problem
Write

( )

f (j) =

(

n
n−j
−
2
2

)

− j = nj −

j(j + 3)
.
2

This counts missing edges for a clique on n − j vertices with a path of j new vertices joined
by one edge, and f (0) = 0. For 1 ≤ q ≤ f (n − 2) define k by
f (k − 1) < q ≤ f (k),

1 ≤ k ≤ n − 2.

(2)

Indeed f (j) − f (j − 1) = n − j − 1. The path of PK has k vertices and its first vertex has
p = f (k) − q + 1 neighbors in the clique of size n − k. Thus 1 ≤ p < n − k. If a representation
joins that vertex to the entire clique, absorb it into the clique first. The conjectured upper
endpoint for m corresponds to q = 2n − 3 = f (2) + 2.
Theorem 2. Whenever 3 ≤ k ≤ n/200, one has M (n, q) > E(PK). In particular this holds
throughout 2n − 3 ≤ q ≤ f (⌊n/200⌋) for n ≥ 600.
The following theorem describes how large the optimum actually is. All limits are along
integer sequences with n → ∞. Write a ≪ b here to mean a = o(b).
Theorem 3. Suppose n ≪ q ≪ n2 , so k ∼ q/n, 1 ≪ k ≪ n.
√
1. If k/ n → c ∈ [0, ∞), then
√
M (n, q)
2c
√
−→ max Fc (x),
Fc (x) = 2(1 − x) + √ x3/2 ,
(3)
0≤x≤1
3
n k
E(PK)
√ −→ Fc (1).
(4)
n k
√
Below c∗ = 2 2/3 the only maximizer is zero. At c∗ the maximizers are 0, 3/4. Above
c∗ the only maximizer is
√
1 + 1 − 2/(3c2 )
x+ (c) =
.
2
√
2. If k/ n → ∞, then

2 √
M (n, q) ∼ E(PK) ∼ √ n k 3/2 ,
3

1 √
M (n, q) − E(PK) ∼ √ n n/k.
6

(5)

√
For n ≪ q ≪ n3/2 the maximum is therefore asymptotic to 2nq, and E(PK) = o(M ).
Above the transition, the smaller scale in (5) requires a comparison that retains the full
contribution of the path. Section 12 treats the complementary case q/n → d ≥ 2 with finite
d.

3


Lluis Eriksson

Maximum distance energy at fixed order and size

4 How to improve the proposed graph
√
We use ∥X∥∗ ≤ rank X ∥X∥F , from Cauchy and Schwarz on the singular values. A
rectangular block X and its transpose in opposite corners with zeros elsewhere have combined
trace norm 2∥X∥∗ , by singular value decomposition. In particular ∥uv T ∥∗ = ∥u∥2 ∥v∥2 .
A comparison matrix. For j < n and a nondecreasing list of positive integers y = (y1 , . . . , yj )
starting at 1 and increasing in steps of zero or one, set
(

L(y) =

)

J −I
1y T
,
y1T (|yi − yl |)i,l

b(y) = ∥L(y)∥∗ ,

bj = b(1, . . . , j).

The first block has order n − j. We allow the empty list, giving b0 = 2(n − 1). Each L(y) has
just one positive eigenvalue. In fact, place the first group at 0 and the others at yi . On a
vector v of sum zero the line distance form is
⎞2

⎛

−2

∑

∑
⎝

a≥1

vn−j+i ⎠

i:yi ≥a

by summing the cuts between consecutive integers. Adding J − I in the first block contributes
at most the square of the first group’s sum, absorbed by the term at a = 1. The all ones
vector gives a positive value. Thus b(y) = 2ρ(L(y)), where ρ is the largest eigenvalue. Since
L(y) ≤ L(1, . . . , j) entrywise, b(y) ≤ bj .
For PK only the cross block changes from the matrix defining bk . The clique vertices
missed by the connector gain one unit of distance to each path vertex. Moving one vertex
from the first group into position 1 and raising the old path positions by one likewise increases
only the distances between the remaining first group and the old path. Hence
√
|E(PK) − bk | ≤ 2 nk,

√

0 ≤ bj+1 − bj ≤ 2 nj

(j + 1 < n).

(6)

Proof of Theorem 2. Take j = k − 2 and start with the graph counted by f (j). Keep its
attachment vertex universal in the clique. Among the remaining n − k + 1 vertices delete
r = q − f (j) edges. Here n − k < r ≤ 2(n − k) − 1. Use g = ⌊(n − k − 1)/4⌋ disjoint triangles
of missing edges and put the other r − 3g deletions on the unused a = n − k + 1 − 3g vertices.
This is possible since 3g ≤ r, a ≥ (n − k)/4 and a − 1 ≥ 16.
The resulting distance matrix dominates L(1, . . . , j) entrywise. Moreover the vectors
constant on each of the g triples, zero elsewhere and of sum zero form a space of dimension
g −1 with eigenvalue 1. Within each triple the distance row sum is 4 and to each other triple it
is 3. These contrasts are separate from the Perron eigenvalue. By trace zero and (6) the gain
√
over PK is at least 2(g − 1) − 6 nk > 0, since 2(g − 1) > 9n/20 and 36nk ≤ 36n2 /200.

4


Lluis Eriksson

Maximum distance energy at fixed order and size

5 Where the missing edges go
We state a structural version of Theorem 3. It also explains the two terms in Fc . For a graph
G in that theorem, partition the vertices as follows.
C = {v : deg(v) > n/2},

U = {v : d(v, C) = 1},

B = C ∪ U,

T = V (G) \ B.

Write ℓ = |U |, j = |T |, and let r count missing pairs inside C. Write A for their adjacency
matrix on C. Each vertex outside C misses at least n/2−1 neighbors. Thus j+ℓ = O(k) = o(n)
and C is nonempty for large n. Sort T in order of increasing distance from B, writing
yi = d(vi , B). Define
W =

j
∑

(i − yi ).

i=1

The list has no skipped levels, so the summands are nonnegative and nondecreasing. In
particular W = 0 if there is just one vertex at each level.
√
Theorem 4. In Theorem 3 consider graphs of energy M (n, q) − o(S), where S = n k in
√
part 1 and S = n n/k in part 2.
1. In part 1 every limit point x of j/k maximizes Fc . Along a subsequence tending to x,
r/(nk) → 1 − x,

ℓ = o(k),

W = o(k 2 ).

2. In part 2 one has
k − j ∼ n/(6k),

r ∼ n2 /(6k),

ℓ = o(n/k),

W = o(n).

In both cases the singular values of A satisfy
|C| (
∑

σi (A) −

√

)2

2r/|C|

= o(r).

(7)

i=1

Interpretation. When j > 0, the deepest vertex yields a geodesic with yj vertices in T . If
s = j − yj , the last deficit is s and each step increases the deficit by at most one. Thus
s(s + 1) ≤ 2W . At the critical scale with x > 0 all but o(k) vertices of T lie on a single such
√
geodesic. In part 2 the exceptional count is o( n). These estimates distinguish the number
of vertices outside B from the length of the longest path there.
Proof strategy. A tail contributes mainly through its distances to the large set B. Missing
pairs inside C contribute through many singular values, with the largest possible sum governed
by their sum of squares. Section 6 realizes both contributions simultaneously. Sections 7 and
8 show why a more complicated tail cannot improve the answer.

5


Lluis Eriksson

Maximum distance energy at fixed order and size

6 Realizing both contributions
The familiar connection between projective incidence and large ordinary graph energy appears,
for example, in van Dam, Haemers and Koolen [5]. Nikiforov [6] studies regularity and changes
of order for that energy. We need a simple graph with a prescribed edge count and no regularity
requirement. A tensor product makes the component size negligible even at mean degree
proportional to the square root of the order.
√
Lemma 5. Let N → ∞ and let the integer r satisfy d = 2r/N → ∞, d = O( N ). Some
√
simple graph on N vertices with exactly r edges has adjacency matrix A with ∥A∥∗ ∼ N d.
Proof. On the projective points of dimension l over the field of prime order p, let Hl (p) record
whether two representing vectors have zero dot product. Retain the diagonal. There are
v = 1 + p + · · · + pl points, each row has D = 1 + p + · · · + pl−1 ones, and two distinct rows
have D − pl−1 common ones. Indeed one or two independent linear equations cut out vector
subspaces of codimension one or two, and each point has p − 1 representatives. Thus
Hl (p)2 = pl−1 I + (D − pl−1 )J,

√
∥Hl (p)∥∗ = D + (v − 1)p(l−1)/2 ∼ v D

for fixed l ≥ 2 and growing p.
By the prime number theorem take primes a ∼ d1/4 , p ∼ d/a2 . The matrix H3 (a) ⊗ H2 (p)
has row sum D′ ∼ d and order v ′ ∼ a3 p2 ∼ d2 /a = o(N ). Its trace norm is asymptotic
√
to v ′ d by multiplication of singular values. Use ⌊N/v ′ ⌋ disjoint copies, padding by zeros.
Clear the diagonal and then add or delete edges to reach r. The original number of ones was
(1 + o(1))N d, and only o(N d) entries change, since d → ∞. The trace norm cost is at most
√
√
√
N o( N d) = o(N d).
Lemma 6. Let 0 ≤ j = o(n), r = q − f (j), n ≪ r = O(n3/2 ). Then
√
M (n, q) ≥ bj + (1 − o(1)) 2nr.
Proof. Delete the edges of Lemma 5 from the clique in the graph for f (j), reserving one
universal clique vertex as the attachment. Thus N = n − j − 1. Extend A by zeros. Up to a
√
cross block change of trace norm at most 2 nj the distance matrix is L(1, . . . , j) + A. Let
P project onto the space of clique contrasts. Then A − P AP has rank at most two since
only the constant direction within the clique is removed. It has Frobenius norm at most
∥A∥F , since A 7→ P AP is an orthogonal projection. The comparison matrix acts as −I on
√
this space. Replacing A by P AP therefore gives a trace norm at least bj + ∥A∥∗ − 2N − 2 r
√
by the triangle inequality on that space. All losses are o( nr).

6


Lluis Eriksson

Maximum distance energy at fixed order and size

7 Distances outside the dense core
Use the partition in Section 5. All distances below are measured in the full graph. Any two
vertices of C have a common neighbor, so C has diameter at most two in this metric, and B
has diameter at most four. The block on C is exactly J − I + A. The following estimates
retain the cost of each extra vertex at a repeated level.
Lemma 7. With R = r + nℓ/4, one has, for all sufficiently large n,
R ≤ q − f (j) + O(W ),

(8)

(

√
√
E(G) ≤ b(y) + ∥A∥∗ + O ℓ n + nj + W +

Here ∥A∥∗ ≤

√

)

W n
.
max(1, j)

(9)

√
√
2|C|r, and ℓ n = o(1) nR uniformly, with zero contribution if R = 0.

√

Runs of repeated levels. Separate the levels of T at every level containing just one vertex.
Each maximal consecutive run of levels with at least two vertices forms a set I. Write vI for
its number of vertices and tI for the number strictly above it, meaning farther from B. A
repetition is a vertex after the first at its level. It increases the deficit by one from its position
to the end of the list. At least vI /2 vertices in I are repetitions. Their contribution to W is
at least vI2 /8 + vI tI /2, counting their remaining positions in the run and after it. Hence
∑

vI (vI + tI ) ≤ 8W.

(10)

I

1

2

3

4

5

6

7

8

9

10

B

The shaded runs have (vI , tI ) = (7, 7) and (2, 3). A singleton level separates all earlier levels from all
later ones.

Counting missing pairs. An edge changes level by at most one. Edges inside T between
( )
singleton levels number at most j. A run accounts for at most v2I + 2vI further edges
including its boundaries. Thus T spans at most j + O(W ) edges. No edge joins T to C, and
at most jℓ join it to U . Among the pairs touching T at least f (j) − O(W ) − jℓ are missing.
Each vertex of U misses at least |C| − n/2 vertices of C, so adding the missing pairs in B
gives (8) since |C| − n/2 − j ≥ n/4 eventually.

7


Lluis Eriksson

Maximum distance energy at fixed order and size

8 Trace norm cost of repeated levels
We finish Lemma 7 by bounding the difference between D(G) and L(y), apart from A
extended by zeros. In the block on B this difference is bounded entrywise by 4 and supported
√
on rows or columns of U . Its rank is at most 2ℓ, so the trace norm cost is O(ℓ n). The
estimate on A follows from ∥A∥2F = 2r, and the last assertion of the lemma follows from
ℓ = o(n) and R ≥ nℓ/4.
Between the two sets. For vi ∈ T and b ∈ B the residual d(vi , b) − yi lies in [0, 4]. If the
first singleton level consists of z, every path from a vertex at a later level to B passes through
z. A shortest descent to B shows that the distance to z is exactly the level difference. Thus
√
all residual rows from this singleton onwards coincide and cost O( nj). The e earlier vertices
form an initial run if e > 0. If no singleton occurs take e = j. The initial residual block costs
√
O(e n) by its rank, and ej ≤ 8W by (10). This gives the last term of (9) for j > 0. The
empty block costs zero.
Within the outer set. For a pair in distinct levels with earlier vertex a singleton, the
distance equals the level difference by the same descent argument. It remains to treat pairs
in the same run and pairs from a run to later levels. Fix a run of size v = vI , with t = tI
vertices after it.
If t > 0, the next level is a singleton z. For u in the run and w at or beyond z,
d(u, w) − (yw − yu ) = d(u, z) − (yz − yu ),
where subscripts now designate vertices. This quantity is at most 2v + 4. Indeed both vertices
can descend to the preceding singleton, or to B for an initial run. In the latter case the two
descent endpoints are at distance at most four. Subtracting the level difference gives the
√
bound. The residual block has identical columns and costs at most (2v + 4) vt = O(v 2 + vt).
The internal distance block costs O(v 2 ) in trace norm. To see this, choose for each vertex
one neighbor one level nearer to B. These choices form descending chains reaching the
preceding singleton or B. Take a reference row of distances to the run from that singleton or
from one fixed vertex of B. Its entries are at most v + 4, so repeating it on all v rows costs
at most v(v + 4). For each vertex add its row minus its parent’s row on the rows of all its
descendants, including itself. For the first level use the reference as parent. The additions
telescope. Each is a matrix of rank at most one with entries bounded in absolute value
by 5, so costs at most 5v. The same argument for the level distance block uses successive
differences of at most one. This proves the claimed order also for their difference.
Summing over runs by (10), including transposed blocks, gives O(W ). The triangle
inequality now proves (9).
□

8


Lluis Eriksson

Maximum distance energy at fixed order and size

9 The transition at finite scale
First record two estimates valid on both sides of the transition. Write z = (1, . . . , j)T . For
any list as in Section 4,
b(y) = 2 n − j ∥y∥2 + O(n + j 2 ),
√

∥z∥22 − ∥y∥22 ≥

j
∑

i(i − yi ) ≥ (j + 1)W/2.

(11)
(12)

i=1

Indeed the cross block gives the displayed main term. The first diagonal block has trace norm
at most 2n. Each level cut contributes two rectangular blocks of ones to the second diagonal
block with total trace norm at most j, and there are at most j cuts. The last inequality
follows by averaging the products of the nondecreasing sequences i and i − yi , or by summing
their pairwise difference products.
√
√
Assume now k/ n → c < ∞, and put S = n k. We have W = O(k 2 ) and j = O(k), so
(8) implies
0 ≤ R ≤ n(k − j) + O(k 2 + n).
√
Pass to a subsequence with j/k → x, necessarily in [0, 1]. The error of (9) is O(k n + k 2 ) =
∑
o(S). Equations (11) and (9), with i≤j i2 = j 3 /3 + O(j 2 ), now give
lim sup

√
E(G)
2c
≤ √ x3/2 + 2(1 − x) = Fc (x).
S
3

For PK use (6) and (11) to obtain the asserted limit. For any fixed x < 1 in this interval take
j = ⌊xk⌋, so q − f (j) ∼ nk(1 − x). Lemma 6 attains Fc (x) in the limit. The largest value
thus gives the limit for M/S by continuity and subsequence compactness.
Optimizing the fraction. The derivative is negative near both endpoints. For c > 0 it is
positive exactly when 6c2 x(1 − x) > 1, so the only possible interior maximum is the larger
√
root x+ (c) when the roots are distinct. At that root put u = 1 − x. Substitution gives
Fc (x)
(1 − u)(1 − 2u)
√ −1=
.
3u
2
√
As c grows on this branch, u decreases from 1/ 2 to zero. Equality with Fc (0) occurs at
u = 1/2, giving the transition stated in Theorem 3.
Equality in the limit. For a sequence as in Theorem 4 the two contributions must separately
attain their bounds. Thus x is a maximizer, r/(nk) → 1 − x > 0, and ℓ = o(k) by the bound
on R. If x = 0 then W ≤ j 2 = o(k 2 ). Otherwise c > 0, so (12) and attainment in (11) force
√
W = o(k 2 ). Finally ∥A∥∗ ∼ 2|C|r, equivalent to (7) by expansion. This proves part 1 of
both theorems.

9


Lluis Eriksson

Maximum distance energy at fixed order and size

10 Resolving a smaller difference
Suppose henceforth that
H=

√

√

n ≪ k ≪ n, and put

n k 3/2 ,

√

S = n n/k,

S/H = n/k 2 = o(1).

The coarse estimates already localize an optimizer. Indeed j ≤ k + o(k) as in Section 9,
√
√
∥A∥∗ = O(n k) = o(H), and the errors in (9) and (11) are O(n + k n + k 2 ) = o(H).
√
Equations (6) and (11) give E(PK) ∼ 2H/ 3. This is also the leading maximum since yi ≤ i.
Thus for every graph sequence of energy at least E(PK) − o(S) we have
j ∼ k,

W = o(k 2 )

(13)

by (12). For a smaller error we need to estimate the increments of the energy without
subtracting two leading approximations.
√
Lemma 8. For j ∼ k one has bj+1 − bj ∼ 3nk. Under (13), there is an absolute η > 0
such that eventually
√
bj − b(y) ≥ η n/k W.
(14)
Proof. The matrix with only the cross blocks of L(z) has simple top eigenvalue λ =
and unit eigenvector
(
)
1
1
z
√
v=√
,
.
n − j ∥z∥2
2

√

n − j∥z∥2

Its remaining eigenvalues are nonpositive. For L(z) the omitted blocks have operator norm
O(n + j 2 ) = o(λ). The same comparison applies to L(y), since ∥z − y∥22 ≤ jW = o(j 3 ) and
the tail block has entries at most j. It also applies to the matrix for bj+1 in the labeling
√
of (6), by the same rank two change of norm O( nj). Consequently all three positive unit
Perron vectors equal v + o(1) in Euclidean norm. Indeed their Rayleigh quotients on the
cross blocks are at least λ − o(λ) and at most λ times the squared overlap with v.
The change for bj+1 is one on the rectangle from the remaining clique to the old tail and its
transpose, zero elsewhere. Testing before and after the change bounds the energy increment
between the two corresponding values of four times the product of the coordinate sums on
those sets. Each product equals
√

j
n
i
√ i=1
(1 + o(1))
∼
∑
j
2
i2

∑

√

3nj
.
4

i=1

√
√
Here Euclidean errors of o(1) give sum errors of o( n) and o( j) respectively.
For (14), test the entrywise nonnegative change from L(y) to L(z) on the Perron vector
√
√
of L(y). Its first block sum is asymptotic to n/2. Since j − yj ≤ 2W = o(j), on the
last half we have yi ≥ j/3. There the eigenvector equation gives each coordinate at least
√
√
(j/3) n/3/(2λ), hence at least a constant times 1/ j. The last half, including the middle
index, carries at least half the total deficit by monotonicity. Keeping only the cross block
increase gives (14).

10


Lluis Eriksson

Maximum distance energy at fixed order and size

11 The sharp excess over the path complete graph
Keep the assumptions and notation of Section 10. Write D0 = k − j, D+ = max(D0 , 0). We
work with sequences satisfying E(G) ≥ E(PK) − o(S), so (13) holds. Since q ≤ f (k), (8) gives
(

R≤ n−

k+j+3
D0 + O(W ).
2
)

(15)

In particular R ≤ nD+ + O(W ) and max(−D0 , 0) = O(W/n).
√
√
An upper estimate retaining the deficit. In (9), the terms O(W +W n/j) are o(1) n/k W ,
√
while nj = o(S). Apply Lemma 8 and sum increments between j and k. Their equivalent
is uniform over this interval, since any index chosen there is asymptotic to k. For j > k the
√
√
possible increase over bk is O( nk W/n) = o(1) n/k W . Consequently
√
√
√
√
E(G) − bk ≤ −( 3 + o(1)) nk D+ − η2 n/k W + ∥A∥∗ + O(ℓ n) + o(S).

(16)

√
√
The two terms involving the core are at most ( 2 + o(1)) nR, hence at most
√
√
√
( 2 + o(1))n D+ + O( nW ).
For any fixed K, completing a square gives
√
√
√
K nW ≤ (η/4) n/k W + (K 2 /η) nk.

The last term is o(S). Put δ = kD+ /n. Since E(PK) = bk + o(S) by (6), division by S gives
√
√
√
E(G) − E(PK)
ηW
≤ ( 2 + o(1)) δ − ( 3 + o(1))δ −
+ o(1).
S
4n

(17)

√
Our lower assumption forces δ = O(1). The first two terms have limiting upper bound 1/ 6,
attained only at δ = 1/6, since
√
√
√
1 − ( 6δ − 1)2
√
2δ − 3 δ =
.
6
Matching the gain. Take h = ⌊n/(6k)⌋, j = k − h. Then h → ∞, h = o(k) and
q − f (j) ∼ nh ∼ n2 /(6k), since 0 ≤ f (k) − q < n. This meets Lemma 6. Its lower bound
exceeds bk by at least
√
√
√
(1 + o(1))n 2h − (1 + o(1)) 3nk h = (1/ 6 + o(1))S.
This proves (5). For near maximizers, (17) forces δ → 1/6 and W = o(n). Now (15) yields
√
R ≤ (1 + o(1))n2 /(6k). Equality to leading order in (16) requires ∥A∥∗ ∼ S/ 3, since
√
ℓ n = o(S). Therefore r ∼ n2 /(6k), ℓ = o(n/k) and (7) follows as before. This completes
Theorem 4.

11


Lluis Eriksson

Maximum distance energy at fixed order and size

12 A linear number of missing edges
When q is only of order n, dropping the identity matrix in the core would lose a leading term.
A different limit holds. For real d > 0 define
Ψ(d) = sup
H

∥A(H) − I∥∗
,
|V (H)|

|E(H)| ≤ d|V (H)|,

over nonempty finite simple graphs, allowing disconnected graphs and isolated vertices. Here
A(H) denotes ordinary adjacency.
Theorem 9. If q/n → d ≥ 2 with d finite, then
M (n, q)
→ 1 + Ψ(d),
n
For t =

√

1 + 2d one has

E(PK)
→ 2.
n

11
1
≤ Ψ(d) ≤ t −
.
5
2t(1 + 3t2 )2

√
Proof. The Frobenius bound gives Ψ(d) ≤ 1 + 2d and K5 gives 11/5 for d ≥ 2. The function
is concave. Indeed vertex proportions in disjoint unions can approach any desired mixture
of two finite graphs, rounding toward the smaller edge density to respect the constraint.
Applying this to graphs arbitrarily close to the two suprema proves concavity, hence continuity
on (0, ∞).
For q = O(n) all but O(1) vertices have degree above n/2, so the diameter is bounded by
connectivity and the diameter bound within C. With H = G and X = A(H) − I we have
√
√
E(G) = ∥J + X∥∗ + O( n) = n + ∥X∥∗ + O( n).
Indeed the discrepancy from J + X is bounded and confined to a bounded number of rows
√
and columns. Projecting X onto both sides of 1⊥ costs O(∥X∥F ) = O( n) by the rank
two argument of Lemma 6, and then the norms add. This gives the upper limit. For the
reverse, fix 0 < d′ < d and a graph feasible for Ψ(d′ ). Pack copies in the complement leaving
√
⌈2 q + 1⌉ + 1 or slightly more vertices unused. Put all remaining missing edges among these,
keeping one isolated there. This ensures connectivity of G and omits only o(n) vertices from
the copies. Take the supremum and let d′ ↑ d. For PK, k = O(1), so (6) gives its limit.
To prove strict loss in the Frobenius bound, let H be feasible of order N , P = |X| = (X 2 )1/2 ,
and ei = ∥(P − tI)ei ∥2 for coordinate vectors ei . Call i good if ei < 1/(3t). Between good
indices every entry of P 2 − t2 I has modulus at most 2/3 + 1/(9t2 ) < 1 by expanding column
inner products. Each good vertex therefore has degree at least four. Off the diagonal the
entries are integers, hence zero. Two good vertices have exactly twice their adjacency entry
as their number of common neighbors. Four good neighbors of one good vertex would thus
form a clique, giving each edge at least three common neighbors, a contradiction. Every good
vertex consequently has a bad neighbor. Writing di for degrees, we obtain
N≤

∑

(1 + di ) ≤

i bad

∑

(t + ei )2 ≤ (1 + 3t2 )2

i bad

∑

e2i ≤ (1 + 3t2 )2 2t(N t − ∥X∥∗ ).

i

The last step uses tr X 2 ≤ N t2 . This proves the claimed bound.

12


Lluis Eriksson

Maximum distance energy at fixed order and size

13 The finite certificate and its scope
The following formula connects the integer argument to the spectral definition. For any
symmetric matrix D with integer entries,
⟨D, Y ⟩
,
b
Y,b

∥D∥∗ = sup

|xT Y x| ≤ b xT x

for all integer columns x.

(18)

Here ⟨D, Y ⟩ = i,j Dij Yij , Y is an integer matrix of the same size and b is a positive integer.
No symmetry assumption on Y is needed. By scaling and continuity the quadratic test
extends to real vectors. Summing it in an orthonormal eigenbasis of D gives the upper bound.
For the reverse, take the symmetric matrix that acts by the sign of each eigenvalue. Its
pairing with D is ∥D∥∗ . Multiply by 1 − ϵ for 0 < ϵ < 1 and approximate by symmetric
rational matrices within Frobenius distance ϵ/2. They still have operator norm below one.
Clearing denominators and letting ϵ tend to zero proves (18).
∑

The file Separation.lean uses only Init in Lean 4.36.0. It defines adjacency by distance
one and proves the given arrays realize shortest walk lengths. For PK it checks (1) entry by
entry and proves the bound against every integer test in (18). For the tripartite graph it
verifies the test
Y = diag(J6 , J6 , J6 ) − 3I,
b = 3.
Indeed Y T Y = 9I and ⟨D(K6,6,6 ), Y ⟩ = 180. The theorem Separation.counterexample
packages the metrics, edge counts and a uniform strict gap of at least 47772/44264 in the
rational formulation. The file also proves the two scalar estimates on deletion capacity and
gain in Theorem 2.
The spectral identification (18), recognition of the named graphs, the structural and
asymptotic arguments and the graph construction of Theorem 2 are mathematical proofs in
this paper. An independent integer computation builds both graphs from edges and verifies
their full characteristic polynomials. No numerical eigenvalue approximation is needed.
Remaining problem. Our results leave the exact finite maximum undetermined in general,
including at the witness parameters. Theorem 9 reduces the sharp linear coefficient to a
supremum over finite graphs. Its explicit evaluation for d ≥ 2 remains open here.
Acknowledgment. OpenAI Codex assisted with the mathematical analysis, verification code
and preparation of the manuscript.

References
[1] G. Caporossi, E. Chasset and B. Furtula. Some conjectures and properties on distance energy.
Les Cahiers du GERAD G 2009 64, October 2009, p. 6.
[2] D. Stevanović and A. Ilić. Spectral properties of distance matrix of graphs. In I. Gutman and B.
Furtula, editors, Distance in Molecular Graphs, Theory, University of Kragujevac, 2012, pp. 139
to 176.
[3] M. Aouchiche and P. Hansen. Distance spectra of graphs, a survey. Linear Algebra and its
Applications 458 (2014), 301 to 386. See also Les Cahiers du GERAD G 2013 81, p. 51.
[4] D. Stevanović, M. Milošević, P. Híc and M. Pokorný. Proof of a conjecture on distance energy
of complete multipartite graphs. MATCH Communications in Mathematical and in Computer
Chemistry 70 (2013), 157 to 162.
[5] E. R. van Dam, W. H. Haemers and J. H. Koolen. Regular graphs with maximal energy per vertex.
Journal of Combinatorial Theory, Series B 107 (2014), 123 to 131.
[6] V. Nikiforov. Remarks on the energy of regular graphs. arXiv 1604.04275, version 3, 2016.

13
