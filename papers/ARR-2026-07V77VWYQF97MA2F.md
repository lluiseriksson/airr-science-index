# The signless Laplacian spread and the cost of changing a kite

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-07V77VWYQF97MA2F/](https://airr.science/papers/ARR-2026-07V77VWYQF97MA2F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-07V77VWYQF97MA2F/ARR-2026-07V77VWYQF97MA2F-v1.pdf](https://airr.science/papers/ARR-2026-07V77VWYQF97MA2F/ARR-2026-07V77VWYQF97MA2F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-07V77VWYQF97MA2F` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave254
- **AIRR-RATING-1.4 Screening:** 7.29/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202607v77vwyqf97ma2f.v1](https://n2t.net/ark:/77985/a1arr202607v77vwyqf97ma2f.v1)

## How to Cite

> Lluis Eriksson (2026). The signless Laplacian spread and the cost of changing a kite. AIRR.SCIENCE, ARR-2026-07V77VWYQF97MA2F (v1). https://airr.science/papers/ARR-2026-07V77VWYQF97MA2F/

```bibtex
@article{arr_2026_07v77vwyqf97ma2f,
  author  = {Lluis Eriksson},
  title   = {{The signless Laplacian spread and the cost of changing a kite}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-07V77VWYQF97MA2F (v1)},
  url     = {https://airr.science/papers/ARR-2026-07V77VWYQF97MA2F/},
}
```

## Abstract

Among connected graphs of order n 6, a clique with one pendant edge uniquely maximizes the difference between the largest and least signless Laplacian eigenvalues. We prove the maximum assertion of Conjecture 25 of Cvetkovi\'c, Rowlinson and Simi\'c at every order, extending the eventual result of Liu. We determine the next two places for n 7 and the exact extremum outside a ball of up to (n-1)/32 edge edits when n 129. The optimal deletions form a star, with an additional triangle solution at three edits. The same kite maximizes the spread of D+(1-)A throughout 1/2 <1. At order five two further graphs tie at the left endpoint. The proof uses integer calculations at bounded orders.

## Full Text

AIRR.SCIENCE · ARR-2026-07V77VWYQF97MA2F v1 [Mathematics] 20 Dec 2026

The signless Laplacian spread and the
cost of changing a kite
Lluis Eriksson
Abstract
Among connected graphs of order n ≥ 6, a clique with one pendant
edge uniquely maximizes the difference between the largest and least signless
Laplacian eigenvalues. We prove the maximum assertion of Conjecture 25 of
Cvetković, Rowlinson and Simić at every order, extending the eventual result
of Liu. We determine the next two places for n ≥ 7 and the exact extremum
outside a ball of up to (n − 1)/32 edge edits when n ≥ 129. The optimal
deletions form a star, with an additional triangle solution at three edits. The
same kite maximizes the spread of αD + (1 − α)A throughout 1/2 ≤ α < 1. At
order five two further graphs tie at the left endpoint. The proof uses integer
calculations at bounded orders.

1

The extremal graphs

All graphs are simple and undirected. Write Q = D + A for the sum of the degree and
adjacency matrices, and S(G) = q1 (G) − qn (G) for the spread of Q, with eigenvalues
numbered in decreasing order. Let Bn be the kite formed from Kn−1 by adjoining a
leaf. Call its neighbor the hub. Write Rn for the result of removing a clique edge that
avoids the hub. Write In for the deletion of a clique edge incident with the hub.
Theorem 1. For every connected graph G on n ≥ 5 vertices,
S(G) ≤ S(Bn ) =

√

(2n − 5)2 + 8.

For n ≥ 6 equality requires G ∼
= Bn . At n = 5 the additional maximizers are K2 ∨ K 3
and K5 with an edge removed. For n ≥ 7 the unique second graph is Rn , with
2n − 5 −

2
< S(Rn ) < 2n − 5.
n−1

For n ≥ 8 the unique third graph is In , and n2 (S(Rn ) − S(In )) → 3. At order seven
K6 with an extra vertex of√degree two is uniquely third and I7 is uniquely fourth. At
n = 6 the second value is 52, attained by K3 ∨ K 3 and by K5 with an extra vertex
joined to two clique vertices only.
Here ∨ joins every vertex of one graph to every vertex of the other. Uniqueness is
up to isomorphism. The gap at order
√ seven deserves care. The clique with an extra
vertex of degree two has spread 80 there, while S(R7 ) lies between 8.94605 and
8.94607.

1


The signless Laplacian spread

2

Lluis Eriksson

Sharp stability and variation of the matrix

Write N = n − 1 and a = n − 2. Let dist(G, Bn ) be the minimum number of edge
insertions and deletions needed to reach a copy of Bn , allowing all labellings. Write
Bn,h for the kite with h clique edges removed in a star avoiding the hub, with Bn,0 = Bn
and Bn,1 = Rn .
Theorem 2. Let N ≥ 128 and 0 ≤ h ≤ N/32 be integers. Among connected graphs
with dist(G, Bn ) ≥ h the largest spread is S(Bn,h ). The only other equality case occurs
at h = 3, when the removed edges may instead form a triangle avoiding the hub.
Uniformly in this range,
(

)

4h
h+1
+O
S(Bn ) − S(Bn,h ) =
.
N +h
N2
In particular n(S(Bn ) − S(Rn )) −→ 4.
Theorem 3. For n ≥ 5 and 1/2 ≤ α < 1, the kite maximizes the spread of Aα =
αD+(1−α)A over connected graphs of order n. It is unique except at (n, α) = (5, 1/2),
where the full list is as in Theorem 1.
Prior results. Cvetković, Rowlinson and Simić [1, Conjecture 25, p. 19] proposed
both extrema for n ≥ 6. Das [3] and Fan and Fallat [4] proved the minimum assertion.
Oliveira and coauthors [9, Conjecture 16 in the author version] proposed the displayed
upper bound of Theorem 1 with uniqueness from order five. The bound holds there
with the extra ties above. Liu [7] proved the maximum assertion for all sufficiently
large orders. The analogous conjecture of Lin, Miao and Guo [6], as stated in [8,
Conjecture 1.1], has the same exception to uniqueness. Liu, Fan, Wang and Wang [8,
Theorem 1.1] treat a broader class of linear combinations for sufficiently large orders.
Strategy. A count of missing edges and a lower bound obtained by deleting one
vertex force a leaf in every sufficiently large contender. Two scalar resolvent estimates
then compare all the possible missing edge sets. The difficulty is that touching the
hub may lower both extreme eigenvalues. In fact the two choices for a single deletion
differ only at order 1/n2 in spread. We keep the loss at the top and the benefit at
the bottom separate. For smaller orders the deletion bound can be iterated with
only three integer parameters. Finally a comparison of cubic polynomials handles the
whole interval of α approaching the degree matrix, where many graphs have the same
limiting spread.

2


The signless Laplacian spread

3

Lluis Eriksson

Two estimates from the complement

For n ≥ 2, let F = G have r edges, maximum degree D0 and degree vector f . Thus
d = δ(G) = N − D0 . Write j = r − D0 for the number of edges of F left after deleting
a vertex of maximum degree in F . Use J = 11T . The identity
Q(G) = (n − 2)I + J − Q(F )
allows us to control both ends. We use Q(H) ⪰ 0, since its quadratic form sums
(xi + xk )2 over edges ik.
Lemma 4. Put U (r, D0 ) = min{2D0 , D0 + 2r/(D0 + 1)}. Then
q1 (F ) ≤ U (r, D0 ),

qn (G) ≥ n − 2 − U (r, D0 ).

For r > 0 put
{

}

D0 (D0 + 1) + j(j + 5)
2r
b = min U (r, D0 ),
,n − 2 +
.
r
n−1
If x = q1 (G) − (n − 2) > 0, then
(n − x)(x + b) ≥ 4r.

(1)

For n ≥ 2 we always have q1 (G) ≤ 2n − 2 − 2r/(n − 1).
Proof. The final bound is that of Feng and Yu [5, Lemma 2.4] for connected graphs,
expressed in terms of missing edges. We include the argument since the sharper
versions in (1) reduce the finite work.
On the nonisolated vertices use f for the positive row scaling of Q(F ). At degree
w the scaled row sum is w + s/w, where s sums the degrees of the neighbors. It
is at most 2D0 . Adding (D0 + 1 − w) times s ≤ wD0 to w times s ≤ 2r − w gives
(D0 + 1)(w2 + s) ≤ w(D0 (D0 + 1) + 2r). This proves both claims in the first display,
also immediate for r = 0.
Suppose now that r > 0. We have ∥f ∥2 ≤ rb. Indeed the unsigned incidence
matrix C of F satisfies CC T = Q(F ) and C1 = f , giving the first bound. For the
second, the residual graph with j edges has sum of degree squares at most j(j + 1) by
counting intersecting edge pairs. Restoring the vertex adds at most D02 + D0 + 4j.
For the third bound, due to de Caen [2], take instead the incidence matrix of the
complete graph and apply it to the indicator of the r edges. The constant component
of the image has squared norm 4r2 /n. On vectors orthogonal to constants the squared
operator norm is at most n − 2 since the matrix times its transpose is (n − 2)I + J.
Thus
(
( ))
∥f ∥2 ≤ 4r2 /n + (n − 2) r − r2 / n2 = r(n − 2 + 2r/(n − 1)).

3


The signless Laplacian spread

Lluis Eriksson

When r > 0 and x > 0 the eigenvalue equation gives 1 = 1T (xI + Q(F ))−1 1. The
sum of coordinates of the eigenvector cannot vanish, by positivity of xI + Q(F ). In
the spectral resolution of Q(F ) write wi for its eigenvalues and ci for the squared
∑
∑
coordinates of 1. Then ci wi = 4r and ci wi2 = 4∥f ∥2 . Hence
n−x=

∑
i

ci w i
(4r)2
4r
≥
≥
x + wi
4rx + 4∥f ∥2
x+b

by Cauchy and Schwarz. To obtain the last claim set z = 2r/(n − 1) and use
b ≤ n − 2 + z. At x = n − z the enlarged left side of (1) equals 4r and is strictly
decreasing to its right. The cases x ≤ 0 and r = 0 follow from z ≤ n and the complete
graph spectrum, respectively.
Lemma 5 (Deletion). Let v have degree d and suppose Q(G − v) ⪰ b0 I. If 0 ≤ l ≤ b0
and (d − l)(b0 − l) ≥ l, then qn (G) ≥ l.
Proof. In the form of Q(G) − lI let x be the coordinate at v. For each neighbor with
coordinate y, combine (x+y)2 with (b0 −l)y 2 . Their sum is at least (b0 −l)x2 /(1+b0 −l)
by completing the square. The d contributions cover lx2 .

4

A leaf and a dense core

We begin the proof of Theorem 2. Suppose N ≥ 128. For a fixed prospective leaf of
degree d′ in G, the edit cost is d′ − 1 + r − (N − d′ ), since one incident edge can be
kept and the other vertices must form a clique. Thus the minimum is d − 1 + j. In
particular Bn,h has distance h. Testing on the constant vector of the clique vertices,
extended by zero, and on the leaf alone gives
S(Bn,h ) ≥ 2N − 3 + (1 − 4h)/N > 2N − 3 − 1/8.
Consider only G of distance at least h meeting this spread. Write y = qn (G). By
Lemma 4,
0 ≤ y ≤ 25/8 − 2r/N,
y ≥ N − 1 − 2D0 .
(2)
In particular D0 ≥ N/3 by combining the bounds on y. The sharper term in U now
gives
2r d − 1
d − 1 ≤ 25/8 +
≤ 25/8 + (d − 1)/10,
N D0 + 1
so d ≤ 4.

4


The signless Laplacian spread

Lluis Eriksson

Delete a vertex of degree d. The remaining graph is KN minus a graph H with
j ≤ 9N/16 + 4 edges. We have ∥Q(H)∥ ≤ j + 1 by the row sums of the incidence
matrix transpose times the incidence matrix. Indeed a column meets itself twice and
each other column at most once. For j = 0 the norm is zero. The least eigenvalue on
the remaining graph is therefore at least
b0 = N − 3 − j ≥ 7N/16 − 7 ≥ 48.
If d ≥ 2, Lemma 5 gives y ≥ 3/2, contrary to (2) since r ≥ N − 4. Thus d = 1. The
same lemma with l = 1 − 1/48 gives y ≥ 1 − 1/48. From r = N − 1 + j we get
h ≤ j,

5

2j/N ≤ 1/8 + 1/48 + 2/N < 1/5.

(3)

Comparing the missing edges

Let e be the coordinate vector of the hub in the core of order N . Set P = eeT ,
M = Q(H) and k = eT M e. Thus k counts the missing edges touching the hub. Put a
star on quantities for the proposed optimizer Bn,h , so k∗ = 0 and j∗ = h. Both the
graph under consideration and the proposed optimizer satisfy the preceding bounds.
Lemma 6. For X > 0 and z > j + 1,
TH (X) = 1T (XI + M )−1 1 ≤ N/X − 4j/[X(X + j + 1)],
T

−1

VH (z) = 1 (zI − M ) 1 ≤ N/z + 4j/[z(z − j − 1)].

(4)
(5)

Equality in either requires and suffices that every two missing edges meet. This includes
the empty set.
Proof. Both scalar functions 1/(X + w) and 1/(z − w) are strictly convex on [0, j + 1].
Bound them by the chords through the endpoints and use 1T M 1 = 4j. Equality
means that 1 has spectral support only at the endpoints. This is equivalent to
1T M 2 1 = 4j(j + 1), or a sum of degree squares of j(j + 1) in H. The pair count in
Lemma 4 gives the assertion.
To see the equality criterion directly, let di be the missing degrees and let p count
unordered pairs of disjoint missing edges. Then
(( )
∑
i

d2i = 2j + 2

)

j
− p = j(j + 1) − 2p.
2

Two incident edges force every further edge either to use their common vertex or
to complete their triangle. In the latter case no fourth edge meets all three. This
accounts for both possible shapes in the theorem.

5


The signless Laplacian spread

5.1

Lluis Eriksson

The cost at the top

Put X = q1 (G) − (N − 2). The assumed spread and the maximum row sum give
N − 2 ≤ X ≤ N + 2. For a variable s in this interval put
g = 1 + 1/(s + N − 3),

W = (sI + M )−1 ,

A0 = eT W e,

B = eT W 1.

Eliminating the leaf in the top eigenvalue equation gives (XI + M − gP )v = Jv at
s = X, where v is the core vector. Since 1 < g < 2, the left matrix is positive definite,
so 1T v ̸= 0. The inverse of W −1 − gP is W + gW eeT W/(1 − gA0 ) by multiplication.
Hence
FH (s) = 1T (sI + M − gP )−1 1 = TH (s) +

gB 2
,
1 − gA0

FH (X) = 1.

(6)

For F∗ both A0 and B are 1/s. Always A0 ≤ 1/s. Each entry of v ′ = W 1 lies between
3/(4s) and 1/s. In fact the map w 7→ (1 − M w)/s preserves the box [0, 1/s]N and
contracts in maximum norm since the row sums are at most 2j < s/4. Apply the
equation once more at its fixed point.
The hub row now gives 1 − sB ≥ 3k/(2s), whence 1/s2 − B 2 ≥ 21k/(8s3 ) using
1 + sB ≥ 7/4. Consequently, by (4) and (6),
21k
4(j − h)(s + 1)
+ 3
s(s + h + 1)(s + j + 1) 8s
3(j − h)
12k
≥
+
.
2
N
5N 3

F∗ (s) − FH (s) ≥

Here s + j + 1 ≤ 11N/10 + 3 and s ≤ N + 2. If j = h and k = 0, the first inequality
is strict unless every pair of missing edges meets.
Differentiating the inverse in (6) gives
0 < −F∗′ (s) ≤

N (1 + (N − 1)−2 )
6
≤
2
(N − 4)
5N

because I − g ′ P lies between I and (1 + (N − 1)−2 )I. As F∗ (X∗ ) = FH (X) = 1, the
mean value theorem gives
X∗ − X ≥ 5(j − h)/(2N ) + 2k/N 2 .

(7)

Compared with the star, each extra missing edge costs at least 5/(2N ) at the top. At
fixed size, a missing edge at the hub costs at least 2/N 2 . For the bottom comparison
we need a constant strictly below two in the corresponding bound.

6


The signless Laplacian spread

5.2

Lluis Eriksson

The possible gain at the bottom

For 0 ≤ l ≤ 1 let z = N − 2 − l and W ′ = (zI − M )−1 . Thus z > j + 1. Define
A′ = eT W ′ e, B ′ = eT W ′ 1, and
CH (l) = eT (zI − M + J)−1 e = A′ −

(B ′ )2
,
1 + VH (z)

DH (l) =

CH (l)
.
1 + CH (l)

The latter quantity is the same diagonal entry after adding P before inversion.
Eliminating the core at the least eigenvalue gives 1 − y = DH (y), since the core block
minus yI is positive definite and 0 ≤ y ≤ 1. The function DH is increasing in l, as
follows either by differentiation or by inverse order.
The nonnegative series for W ′ gives B ′ ≥ 1/z. Bounding w/(z −w) by w/(z −j −1)
on the spectrum gives
0 ≤ A′ − 1/z ≤

k
5k
≤
.
z(z − j − 1)
4N 2

In the star comparison A′∗ = B∗′ = 1/z. If j = h then VH (z) ≤ V∗ (z) by Lemma 6, so
the subtracted term in CH is at least that in C∗ . If j > h the possible gain from that
term is at most 1/z 2 ≤ 5(j − h)/(4N 2 ). In both cases
DH (l) − D∗ (l) ≤

5(k + j − h)
,
4N 2

since c/(1 + c) is increasing with derivative at most one for c ≥ 0. This also bounds
y∗ − y from above. Indeed if y ≤ y∗ , subtract the two leaf equations and use
D∗ (y∗ ) ≥ D∗ (y).
Comparing with (7) proves strict loss of spread whenever k + j − h > 0. When
j = h and k = 0, the top comparison is strict unless every pair meets. If all meet,
both functions in the root comparisons coincide with those of the star by Lemma 6.
The indicated roots are unique by monotonicity. The two shapes at h = 3 give
nonisomorphic graphs since the leaf is unique and the complements after removing it
have different maximum degrees. This proves the equality statement.
Size of the loss. For the star, multiplying (6) by X∗ gives exactly
X∗ = N − 4h/(X∗ + h + 1) + g/(X∗ − g),

g = 1 + 1/(X∗ + N − 3).

As X∗ = N + O(1) this is N − 4h/(N + h) + 1/N + O((1 + h)/N 2 ). The bottom
formula gives y∗ = 1 − 1/N + O(1/N 2 ) using A′∗ = B∗′ = 1/z. Comparison with h = 0
proves Theorem 2.

7


The signless Laplacian spread

6

Lluis Eriksson

Which edge should be removed?

The distinction between the two possible deletions matters already at order seven.
The diagrams show the present edges, with the pendant edge and its endpoints in
green.

B7

R7

I7

We show for n ≥ 7 that
2a − 1 − 2/(a + 1) < S(In ) < S(Rn ) < 2a − 1.

(8)

The lower bound follows from a constant test vector on the core, giving q1 ≥ 2a −
3/(a + 1) for either deletion. The least eigenvalue is below 1 − 1/(a + 1) by the
principal block on leaf and hub. Indeed with diagonal entries 1 and at most a + 1 and
coupling one, the determinant after subtracting this test value is negative.
The two quotient matrices for Rn and In are respectively
⎛

⎞

1
1
0
0
⎜
⎟
⎜1 a + 1
2
a−2⎟
⎜
⎟,
⎜0
1
a−1 a−2⎟
⎝
⎠
0
1
2
2a − 3

⎛

1
⎜
⎜1
⎜
⎜0
⎝
0

⎞

1
0
0
⎟
a
0
a−1⎟
⎟.
0 a−1 a−1⎟
⎠
1
1
2a − 2

The classes are the leaf, the hub, the remaining endpoint or endpoints of the missing
edge, and the rest. On the orthogonal complement of the class constants, differences
within each nonsingleton class have eigenvalue a − 1. Thus the extreme roots give the
spreads.
Assume a ≥ 8. Write p, q for the monic characteristic polynomials in this order.
Expansion gives q(x) − p(x) = x(x − 2a + 4) and
x
0 1 a − 3 a − 2 a − 1 a 2a
sign p(x) + −
−
+
+ − +
so the roots of p lie one each in (0, 1), (a − 3, a − 2), (a − 1, a) and (a, 2a). Moreover
p is positive at both 1 − 3/(2a) and 2a − 3/(2a). For clarity the coefficients of
(2a)4 p(c − 3/(2a)) in descending powers of a − 8 are
c
6
5
4
3
2
1
0
1 16 664 11500 106316 552836 1531388 1763121
2a 48 2024 34876 312684 1525540 3784916 3626481
This proves the upper bound in (8).

8


The signless Laplacian spread

Lluis Eriksson

Denote the extreme roots of p by l, H and those of q by v, W , in increasing order
within each pair. The test vectors above give 0 ≤ v < 1 and W ≥ 2a − 3/(a + 1).
Evaluating p at W and v gives W < H and v ≤ l. Factoring out the nearest extreme
root gives
4 − 3/(a + 1)
,
(a + 3)(a + 1)
2a − 4
l−v ≤
.
(a − 4)(a − 2)(2a − 1 − 3/(a + 1))

H −W ≥

Indeed −p(W ) = W (W − 2a + 4) and the other three factors have product at most
W (a + 3)(a + 1). For p(v) = v(2a − 4 − v) bound the distances to the other roots
from below. The first fraction exceeds the second. After cross multiplication and
clearing the factors a + 1, the difference numerator in descending powers of a − 8 has
coefficients 6, 190, 2253, 11994, 25506, 8316. This proves the strict comparison.
The same factorizations give the limit in Theorem 1. Indeed W = 2a + O(1/a),
hence −p(W ) ∼ 8a and the other three factors have product asymptotic to 2a3 .
Thus H − W ∼ 4/a2 . Since l > 1 − 3/(2a) and l − v = O(a−2 ), also v → 1 and
p(v) ∼ 2a. The three remaining distances at v have product asymptotic to 2a3 , giving
l − v ∼ 1/a2 .
For 7 ≤ n ≤ 9 the integer method in Section 7 gives the following enclosures,
scaled by 105 .
Rn
In
n
lower
upper
lower
upper
7 894605 894607 888135 888137
8 1091670 1091672 1086902 1086904
9 1290438 1290440 1286740 1286742

7

The finite part of the proof

For 7 ≤√n ≤ 128 set aside Bn , Rn and In . At order seven also set aside the graph of
spread 80. For all others it suffices to prove S(G) < s, with

s=

⎧
⎪
8880/1000,
⎪
⎪
⎪
⎪
⎪
⎨

n = 7,

⎪
⎪
1286/100,
⎪
⎪
⎪
⎪
⎩2n − 5 − 2/(n − 1),

n = 9,

1086/100,

n = 8,
10 ≤ n ≤ 128.

All these levels are below S(In ). The next calculation is part of the proof. We specify
the loops and inequalities so it can be repeated without a graph library or a numerical
eigenvalue routine.

9


The signless Laplacian spread

7.1

Lluis Eriksson

Which degree data survive?

For d = 1, . . . , n − 1 put D0 = n − 1 − d and take every integer
D0 ≤ r ≤ min{nD0 /2, (2n − 2 − s)(n − 1)/2}.
These limits follow by summing degrees and Lemma 4. Skip d = 1 with j = r −D0 ≤ 1,
precisely the three graphs set aside.
Choose the least nonnegative multiple l of 1/10000 for which, at v = s + l − (n − 2),
(n − v)(v + b) < 4r.

(9)

Use b = 0 when r = 0. Since v > n/2, the left side decreases for larger arguments.
Thus q1 (G) < s + l by (1), also immediate for r = 0 or q1 (G) ≤ n − 2. This test can
use an integer square root by comparing (2v + b − n)2 to (n + b)2 − 16r. The grid
affects only the number of cases left over.
To test qn (G) ≥ l run the following rule L(n, r, D0 , l). Here n, r, D0 always describe
the current graph and its complement, even when vertex deletion disconnects the
graph.
1. Return true if l = 0 or n − 2 − U (r, D0 ) ≥ l.
2. Set d = n − 1 − D0 . Return false if d ≤ l.
3. Set m = n − 1 and j = r − D0 . Return true exactly when
(

)

L m, j, E, l + l/(d − l)

returns true for every integer 2j/m ≤ E ≤ min(D0 , j, m − 1).
A true answer suffices by induction. At the third step delete a vertex of minimum
degree. The new complement has j edges and its maximum degree occurs in the
indicated range. The new target is exactly the sufficient child bound of Lemma 5. At
order one a positive target fails at the second step at latest. This explains termination
without any convention on graphs of order zero.
There are 684347 initial triples, of which 428962 use l > 0. Only the following
(d, j) pairs return false.
n (d, j)
7 (2, 0), (2, 1), (3, 1), (3, 2), (3, 3), (4, 1), (4, 2)
8 (4, 3)

10


The signless Laplacian spread

7.2

Lluis Eriksson

The remaining matrices

For each surviving pair take vertex zero with neighbors 1, . . . , d. From the clique
on 1, . . . , n − 1 remove each possible set of j edges. Keep the connected graphs
of minimum degree d. This covers every possibility by (relabelling.
Also run this
)
n−1
enumeration for n = 5, 6 with all 1 ≤ d < n and 0 ≤ j ≤ 2 , skipping only (1, 0).
Write St (G) = spr(D + tA) so S1 = S. The counts include repetitions. The last
column is a strict upper bound on S1 after removing the special cases below. At
orders five and six we also check the indicated strict bound on S1/2 for every retained
graph, including these cases.
n retained S1/2 S1 other graphs
5
60 15/4
574/100
6
1198 51/10
721/100
7
661
8880/1000
1270
1086/100
8
The special cases have degree lists and characteristic polynomials of Q as follows.
Exponents in a list denote repetition.
(23 , 42 )
(32 , 43 )
(2, 43 , 52 )
(33 , 53 )
(2, 54 , 62 )

(x − 3)(x − 2)2 (x2 − 7x + 4)
(x − 3)3 (x2 − 9x + 12)
(x − 4)2 (x − 3)2 (x2 − 10x + 12)
(x − 4)2 (x − 3)2 (x2 − 10x + 12)
(x − 5)2 (x − 4)3 (x2 − 12x + 16)

Each list forces the√graph√by removing
√ the universal vertices. The quadratic extreme
roots give spreads 33, 52 and 80 at the three orders respectively.
Integer root test. Use M = b′ D + A for b′ = 1, 2 and divide its spread by b′ .
For P (X) = det(XI − M ) the test λmax (M ) < w is positivity of every coefficient
of P (X + w). Indeed all the roots are real, and a monic polynomial with strictly
negative roots has positive coefficients. Use (−1)n P (−X) for −M . Bisect the integer
grid of denominator 105 from −2(n + 1) to 4(n + 1) to get a strict upper bound u on
λmax (−M ) within one step. For a desired spread bound c apply the first test with
w = b′ c − u. For the enclosures in Section 6 bisect both extremes. The accompanying
code uses the trace recurrence for the characteristic polynomial and checks the results
separately with leading principal minors.

11


The signless Laplacian spread

8

Lluis Eriksson

A comparison with three eigenvalues

We now compute the kite spread and give the comparison that will be needed close to
the degree matrix. Fix 0 < t ≤ 1. Suppose G has both a universal vertex and a leaf.
On removing the universal vertex we have a graph H ′ on a + 1 vertices with at least
one isolate. After subtracting the identity, the matrix of interest becomes
(

)

a t1T
,
t1 C

C = D(H ′ ) + tA(H ′ ).

We have 0 ⪯ C ⪯ LI, where L = (a − 1)(1 + t), by the degree bound and C =
(1 − t)D(H ′ ) + tQ(H ′ ). Set z = 1T C1/L = 2|E(H ′ )|/(a − 1). Then 0 ≤ z ≤ a, with
equality at the upper end exactly for the kite.
Lemma 7. The spread St (G) is at most that of
√
√ ⎞
a
t a+1−z t z
⎟
⎜ √
Mz = ⎜
1−z
0
0 ⎟
⎠.
⎝t a +
√
t z
0
L
⎛

For G = Bn this bound is exact. If 0 < t ≤ (a − 2)/(a − 1) and z < a, then
spr(Mz ) < spr(Ma ).
Proof. For u > L the original block matrix lies strictly below uI in quadratic form
precisely if u−a > t2 1T (uI−C)−1 1. The right side is at most t2 ((a+1−z)/u+z/(u−L))
by the scalar chord bound on [0, L]. In detail, for a convex f on this interval one has
1T f (C)1 ≤ (a + 1 − z)f (0) + zf (L)
by summing the scalar bound with the squared coordinates of 1. Thus the sufficient
upper test is exactly the one for Mz . Take u above its largest eigenvalue, which is at
least L. Likewise for u < 0 the lower test is a − u > t2 1T (C − uI)−1 1, and the same
chord argument applies below the smallest eigenvalue of Mz . For the kite the isolate
and clique constants give precisely Ma with the hub, and the remaining eigenvalues
lie in [0, L].
Write mz for the middle eigenvalue. Interlacing puts it in [0, L]. The bottom is
strictly negative from the first two coordinates, and the top is strictly above L for
z > 0. The matrix Mz has the same first two spectral moments for every z. Its monic
polynomial is
(

)

pz (x) = x(x − a)(x − L) − t2 (a + 1)x − (a + 1 − z)L .

12


The signless Laplacian spread

Lluis Eriksson

At z = a we have
pa (a − 1) = t(a − 1)(1 − t)(a − 1 − t) ≥ 0.
As 0 < a − 1 < L, this gives ma ≥ a − 1. For z < a we have pz (ma ) = t2 (a − z)L > 0,
so mz > ma since 0 < ma < L. The sign argument also covers z = 0, when L itself
may be a root. Both T = tr Mz = a + L and V = tr(Mz2 ) are independent of z. Now
spr(Mz )2 = 2V − T 2 + 2T mz − 3m2z .
Indeed the two other roots have sum T − mz and sum of squares V − m2z , which
determine their squared difference. The assumed bound on t gives T ≤ 3(a − 1). Thus
increasing the middle root from ma strictly decreases the spread.
Conclusion of Theorem 1. At t = 1 the kite polynomial in the preceding lemma
factors as
(
)
pa (x) = (x − a + 1) x2 − (2a − 1)x − 2 .
The
√ quadratic accounts for both extreme eigenvalues after the shift and gives S(Bn ) =
(2a − 1)2 + 8. At n = 5, 6 this and Section 7 give the asserted lists. At orders
seven through 128, Sections 6 and 7 put In strictly below Rn and above
√ all remaining
competitors except the kite and, at order seven, the graph of spread 80, which lies
between I7 and R7 .
At higher orders the kite and Rn come first and second by Theorem 2. Any graph
doing at least as well as In has S(G) > 2N − 3 − 2/N by (8). Apply Sections 4 and 5
with h = 0, using this lower bound in place of the comparison with Bn,0 . It exceeds
2N − 3 − 1/8, the only hypothesis needed for localization. We get a leaf and
S(Bn ) − S(G) ≥ j

(

5
5
−
.
2N
4N 2
)

But S(Bn ) ≤ 2N − 3 + 4/(2N − 3), and 5/N − 5/(2N 2 ) > 4/(2N − 3) + 2/N for
N ≥ 128. Hence j ≤ 1, giving precisely the three graphs.

9

Interpolation in the adjacency weight

Since Aα = α(D + tA) with t = (1 − α)/α, Theorem 3 concerns 0 < t ≤ 1. The
function St (G) is convex as the maximum of differences of two unit Rayleigh quotients.
Its initial value is ∆(G) − δ(G). Throughout this interval,
St (Bn ) > a − 1 + at +

1 + t2
.
a+1

(10)

Indeed, testing on the constant vector on the clique gives a top eigenvalue at least
a + at + 1/(a + 1). The principal block on the hub and leaf has smaller eigenvalue
below 1 − t2 /(a + 1), by the same determinant test as in Section 6 with coupling t.

13


The signless Laplacian spread

Lluis Eriksson

Proof of Theorem 3. Let G be a competitor distinct from the kite. For n ≥ 7 we have
S1 (G) < 2a − 1. If S0 (G) ≤ a − 1, convexity gives St (G) ≤ a − 1 + at and we are done.
Otherwise S0 (G) = a, hence G has a universal vertex and a leaf. Lemma 7 covers
t ≤ (a − 2)/(a − 1). For larger t, convexity gives St (G) ≤ a + (a − 1)t. This is smaller
than the bound in (10) since
(a + 1)(1 − t) ≤ 1 + 2/(a − 1) ≤ 3/2 < 1 + t2
using a ≥ 5 and t ≥ 3/4.
For n = 5, 6 and t ≤ 1/2 apply Lemma 7 if S0 (G) = a. Otherwise interpolate
from a − 1 to the bound at 1/2 in Section 7. At order five this gives 2 + 7t/2 and at
order six 3 + 21t/5. Both are below (10), by the respective margins (1 − t)2 /4 and
(1 − t + t2 )/5.
√
For n = 6 and 1/2 ≤ t ≤ 1, interpolate from 51/10 to 29/4 > 52 to get
St (G) ≤ (295 + 430t)/100. The margin in (10) is (25 − 30t + 20t2 )/100 > 0. At n = 5
a tangent to the kite spread at one suffices. For a = 3 each extreme root x of pa at
one is simple and has derivative (29x − 23)/44. This follows by implicit differentiation
of the cubic in Section 8. In detail, modulo x2 − 5x − 2 at t = 1 we have
∂x p3 (x) ≡ x + 14,

−∂t p3 (x) ≡ 12x − 6.

Thus 44(−∂t p3 ) ≡ (29x−23)∂x p3 . Subtracting the two derivatives gives the supporting
line
)
√ (
29
St (B5 ) ≥ 33 1 + (t − 1) .
44
√
√
At 1/2 this line is 59 33/88 > 15/4, and at one it equals 33. Convexity for G gives
strict comparison before one, and Theorem 1 gives the ties at one.
Verification. The integer programs screen.py and graphs.py implement Section 7.
The file algebra.py checks polynomial calculations. The Lean file Kite.lean proves
the quadratic form induction for a sequence of deletions with supplied terminal
bounds, the conditional exclusion test and selected algebraic comparisons. The graph
reductions, spectral arguments and finite enumeration are outside this formalization.

14


The signless Laplacian spread

Lluis Eriksson

Further questions
The first N/32 edits exhibit a simple extremal pattern. The size of this range comes
from the estimates forcing a leaf and controlling the two inverses. It would be
interesting to find the first distance at which the star construction ceases to be
optimal. Two effects may be relevant. A longer star can give a second vertex of small
degree in the core. Also, the cost of choosing a prospective leaf in a graph of minimum
degree two includes an incident deletion. At order six such a graph already attains
the second maximum.
A separate question concerns the other end of the matrix interval. At α = 1
every graph with a universal vertex and a leaf has the same maximum degree spread.
Lemma 7 separates the kite from this family for α < 1 near one. Determining the
second graph for the entire interval, or the optimal loss at fixed edit distance uniformly
in α, would quantify how these ties emerge.

References
[1] D. Cvetković, P. Rowlinson and S. K. Simić. Eigenvalue bounds for the signless
Laplacian. Publications de l’Institut Mathématique 81(95) (2007), 11 to 27.
[2] D. de Caen. An upper bound on the sum of squares of degrees in a graph. Discrete
Mathematics 185 (1998), 245 to 248.
[3] K. C. Das. Proof of conjectures involving the largest and the smallest signless
Laplacian eigenvalues of graphs. Discrete Mathematics 312 (2012), 992 to 998.
[4] Y. Z. Fan and S. Fallat. Edge bipartiteness and signless Laplacian spread of graphs.
Applicable Analysis and Discrete Mathematics 6 (2012), 31 to 45.
[5] L. Feng and G. Yu. On three conjectures involving the signless Laplacian spectral
radius of graphs. Publications de l’Institut Mathématique 85(99) (2009), 35 to 38.
[6] Z. Lin, L. Miao and S. Guo. The Aα spread of a graph. Linear Algebra and its
Applications 606 (2020), 1 to 22.
[7] L. Liu. Graph limits and spectral extremal problems for graphs. SIAM Journal on
Discrete Mathematics 38 (2024), 590 to 608. Preprint, Conjecture 1.2 and Section
4.
[8] L. Liu, Y. Z. Fan, Y. Wang and W. Wang. On the spread of graph related matrices.
Discrete Mathematics 350 (2027), article 115413. Preprint, version 2, 2025.
[9] C. S. Oliveira, L. S. de Lima, N. M. M. de Abreu and S. Kirkland. Bounds on the
Q spread of a graph. Linear Algebra and its Applications 432 (2010), 2342 to 2351.

15
