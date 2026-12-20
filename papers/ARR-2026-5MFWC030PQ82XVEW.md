# The maximum product of the signless Laplacian index and proximity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5MFWC030PQ82XVEW/](https://airr.science/papers/ARR-2026-5MFWC030PQ82XVEW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5MFWC030PQ82XVEW/ARR-2026-5MFWC030PQ82XVEW-v1.pdf](https://airr.science/papers/ARR-2026-5MFWC030PQ82XVEW/ARR-2026-5MFWC030PQ82XVEW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5MFWC030PQ82XVEW` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave206
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265mfwc030pq82xvew.v1](https://n2t.net/ark:/77985/a1arr20265mfwc030pq82xvew.v1)

## How to Cite

> Lluis Eriksson (2026). The maximum product of the signless Laplacian index and proximity. AIRR.SCIENCE, ARR-2026-5MFWC030PQ82XVEW (v1). https://airr.science/papers/ARR-2026-5MFWC030PQ82XVEW/

```bibtex
@article{arr_2026_5mfwc030pq82xvew,
  author  = {Lluis Eriksson},
  title   = {{The maximum product of the signless Laplacian index and proximity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5MFWC030PQ82XVEW (v1)},
  url     = {https://airr.science/papers/ARR-2026-5MFWC030PQ82XVEW/},
}
```

## Abstract

We determine the maximum of q_1 and its unique maximizer among connected graphs of every order n 4. The complete graph wins through order nine. At orders 10,11,13,15 a path meets a clique through several edges. All other winners are kites, with an explicit integer rule for their clique size. This resolves the finite inequality left open in Hansen and Lucas's Conjecture 22 and gives the sharp replacement for the conjectured maximizers. The proof compares the loss in proximity from branching with the loss in the Perron equation from missing edges. We also obtain a stability bound with optimal exponent 1/2.

## Full Text

AIRR.SCIENCE · ARR-2026-5MFWC030PQ82XVEW v1 [Mathematics] 19 Dec 2026

The maximum product of the signless
Laplacian index and proximity
Lluis Eriksson
Abstract
We determine the maximum of q1 Π and its unique maximizer among connected graphs
of every order n ≥ 4. The complete graph wins through order nine. At orders 10, 11, 13, 15
a path meets a clique through several edges. All other winners are kites, with an explicit
integer rule for their clique size. This resolves the finite inequality left open in Hansen and
Lucas’s Conjecture 22 and gives the sharp replacement for the conjectured maximizers.
The proof compares the loss in proximity from branching with the loss in the Perron
equation from missing edges. We also obtain a stability bound with optimal exponent 1/2.

1 The extremal graphs
For a finite simple connected graph G of order n, put
q = q1 (G) = λmax (D + A),

T = T (G) = min
v

∑

dG (v, u),

u∈V (G)

Π=

T
.
n−1

Here D and A are the degree and adjacency matrices. Write M (G) = qT . Let P(n, k, j)
consist of a clique of size k and a path on n − k further vertices, with one endpoint joined to
exactly j clique vertices. We use 1 ≤ j < k < n, allowing the path to be a single vertex. Write
K(n, k) = P(n, k, 1) for the kite.
Theorem 1. Up to isomorphism, the unique maximizer Gn of qΠ is given below. Set
N = ⌊n2 /4⌋ and let xn be the least positive integer x with 3x2 + x ≥ 2N − 2.
Order

Maximizer Gn

4≤n≤9
10
11, 13, 15
12, 14 and every n ≥ 16

Kn
P(10, 6, 3)
P(n, (n + 1)/2, 2)
K(n, 1 + xn )

The exact maximum is M (Gn )/(n − 1). For the complete graph it is 2n − 2. For the other
graphs the transmission and characteristic polynomial are given in Sections 3 and 10. In
particular
n2
max qΠ = √ + O(n).
G
3 6

1


Lluis Eriksson

The signless Laplacian index and proximity

2 The conjecture and the first failure
Hansen and Lucas [2, Conjecture 22, p. 3329] proposed the upper bound 2n − 2 for qΠ through
order 13, with equality only on Kn . From order 14 they proposed the unique maximizer
K(n, ⌊n/2⌋). Nistal [3] disproved the latter assertion at orders 10a for all integers a ≥ 100,
using the competing clique size 4a. His proof explicitly sets aside the first inequality. Theorem 1
settles that inequality at every order in its range. It also shows that the second prediction
holds exactly at
14, 16, 17, 18, 19, 21, 23.
Indeed the integer rule gives this list by direct substitution through 63, and Section 4 excludes
the proposed size thereafter. The path complete graphs P are a classical family in distance
extremal problems, also called Soltés graphs [1].
79

100

79

100
79

45

5

1

0

100

Figure 1. An integer test vector on P(10, 6, 3). The three extra edges
from the path endpoint to the clique are shown in orange.

A direct certificate. In the order of the three orange vertices, the other three clique vertices,
then the path from left to right, the distance sums are
15, 15, 15, 19, 19, 19, 15, 19, 25, 33.
For the displayed vector z,
unordered edge once. Hence

∑ 2
∑
zi = 50774 and ij∈E (zi + zj )2 = 548873, counting each

15 · 548873 − 162 · 50774 = 7707 > 0.
The Rayleigh principle gives M > 162 = M (K10 ).
Strategy. An upper bound in terms of the maximum degree leaves room for a loss of almost
two in q. We locate a vertex where the Perron vector is largest. Its distance layers severely
restrict how the graph can branch. A comparison of two consecutive kites then reduces the
spectral room in proportion to the number of missing edges. The last choice of clique size is
sensitive to differences on the scale 1/n in M .

2


Lluis Eriksson

The signless Laplacian index and proximity

3 Median sums and rooted branches
Fix n and write
p(i) = min(i, n − i),

f (a) =

a
∑

p(i),

f (0) = 0,

Fd = d − 1 + f (n − d).

i=1

In a tree the minimum distance sum is the sum of p(i) over edges, where i is the size of either
component after deletion. Indeed, moving along an edge into a component of size i changes
the distance sum by n − 2i. At a minimizing vertex every outward component has size at most
n/2, and each edge contributes its outward size. Any spanning tree gives an upper bound on
T (G).
Lemma 2. In a rooted tree, a branch of a ≤ n − 1 vertices contributes at most f (a), including
its edge to the parent. Equality requires a path starting at the child. At a root of degree d ≥ 2
the total is at most Fd .
Proof. For a ≥ b ≥ 1 and a + b ≤ n − 2, moving one unit from b to a increases f (a) + f (b)
strictly, since p(a + 1) > p(b). Thus among positive parts of a fixed sum with a prescribed
number of parts, the maximum occurs when all but one are 1, provided pair sums are at most
n − 2. We can also merge two such parts strictly by allowing a zero. For the branch bound,
induct on its size, merging the child sizes of sum a − 1 and adding p(a). At the root the
transfer works for d ≥ 3. For d = 2 symmetry gives f (a) + f (n − 1 − a) = f (n − 1) = F2 .
All edges at a given vertex can be kept in a spanning tree. Consequently T (G) ≤ Fd at
any vertex of degree d ≥ 2. Useful identities are
Fd − Fd+1 = p(n − d) − 1,

Fd = N −

(d − 1)(d − 2)
2

(d ≤ n/2 + 1).

The latter follows by removing the last d − 1 summands from f (n − 1) = N . A star with one
extended branch attains this bound. The d − 1 short branches contribute one each, and a path
on n − d vertices gives the entire remaining sum.
Lemma 3. For every allowed k, j,
T (P(n, k, j)) = min{Fk , Fk+1 + k − j}.
In particular T (K(n, k)) = Fk .
Proof. Put r = n − k − 1. Among path vertices the minimum is Fk+1 + k − j. From the path
endpoint adjoining the clique, the clique distances sum to 2k − j. Replacing those vertices by
k leaves subtracts k − j at every path vertex and yields minimum Fk+1 on that path by the
edge formula. The best clique vertex has sum k − 1 + (r + 1)(r + 2)/2. For r + 1 ≤ n/2 this is
Fk . Otherwise it is at least Fk and Fk − Fk+1 = k − 1 ≥ k − j.

3


Lluis Eriksson

The signless Laplacian index and proximity

4 The degree and the spectral deficit
Suppose G is a maximizer, with maximum degree d. We may take d ≤ n − 2, since a universal
vertex gives T = n − 1, and adding any missing edge increases q strictly by the positive Perron
vector. We have d ≥ 2 by connectedness. Testing the indicator of the clique on K(n, k) gives
1
q(K(n, k)) ≥ 2k − 2 + .
k
In particular q > 2d−2 by comparison with K(n, d) and T ≤ Fd . Normalize the positive Perron
vector X to have maximum 1 at v. As q ≤ 2 deg v, necessarily deg v = d. Put H = NG [v],
R = V \ H, r = n − d − 1, and
ε = 2d − q =

∑

(1 − Xi ),

0 ≤ ε < 2.

(1)

i∼v

Since q ≤ 2d and q(K(n, d + 1)) > 2d, we have T > Fd+1 . Thus the maximizing graph must fit
into the narrow interval Fd+1 < T ≤ Fd .
Lemma 4. For n ≥ 64 one has d ≥ 11 and n ≥ 2d + 2.
Proof. Take k = ⌊2n/5⌋ + 2. The kite bound and the formula for Fk give
4n
M (G) ≥
5

(

n2 − 1 n
− (2n/5 + 1)
4
5

)

=

17n3 4n2 n
−
− = B.
125
25
5

This exceeds 5n2 , which rules out d ≤ 10 since T ≤ N . For d ≥ (n − 1)/2 use p(i) ≤ i to
obtain
2dFd ≤ P (d) = 2d2 + d(n − d)(n − d − 1).
On [(n − 1)/2, n − 1] this cubic is largest at an endpoint, since its derivative is an upward
quadratic negative at the left endpoint. At the right endpoint P = 2(n − 1)2 . At the left,
1000(B − P ) = 11n3 − 535n2 + 925n − 625 > 0.
Lemma 5. Assume d ≥ 11 and n ≥ 2d + 2. If T ≤ Fd+1 + w, with 1 ≤ w ≤ D0 = d − 1, then
ε ≤ Ed (w) :=

6w − 1
.
3(d − 1)

Proof. Write c = 1/(d + 1), A = 2d + c, B ′ = 2d − 2 + c, and F = Fd+1 . Then q(F + w) ≥
max{AF, B ′ (F + D0 )}. After division by F + w, the first bound increases with F and the
second decreases weakly. Their maximum is at least their common value at 2F = B ′ D0 . Thus
q ≥ AB ′ D0 /(B ′ D0 + 2w) and
ε ≤ −c +

2dw
2w
1
≤ −c +
+
≤ Ed (w).
2
D0 2D0
D0 + w

Here A/(B ′ D0 + 2w) ≤ d/(D02 + w) follows by cross multiplication using w ≤ D0 . We also
used 4w(D0 − w) ≤ D02 and c ≥ 5/(6D0 ).

4


Lluis Eriksson

The signless Laplacian index and proximity

5 Why only one vertex can lie at distance two
We first work with d ≥ 4 and r ≥ 2. They follow from Lemma 4 for n ≥ 64 and from Section 11
for the remaining orders. Consider a breadth first spanning tree rooted at v, and let b count
the vertices at distance two in G.
Lemma 6. If b ≥ 2 then T ≤ Fd+1 + 1. If also n ≥ 2d + 1 and T > Fd+1 , some neighbor of v
has degree at most three in G.
Proof. If all grandchildren belong to a single child, its branch has size r + 1 and divides below
that child into at least two parts. Lemma 2 and the transfer give
T ≤ d − 1 + p(r + 1) + f (r − 1) + 1 = Fd+1 + p(r + 1) − p(r).
The increment is at most 1, and is nonpositive when n ≥ 2d + 1.
Otherwise at least two branches have size at least two. Keeping this restriction, transfer
all possible units to the largest. Since f (2) = 3,
T ≤ d − 2 + f (2) + f (r) = Fd+1 + 1.
Equality requires branch sizes r, 2, 1, . . . , 1 and each branch must be a path. Thus b = 2. In
the second assertion this equality is forced in every breadth first tree. No child can be adjacent
to both grandchildren, as then we could place both under that child.
Let y start the branch of size r. If n ≥ 2d + 2, then r ≥ n/2. A minimizing tree vertex can
be chosen in this branch, since moving there from v does not increase the sum and all other
branches have size less than n/2. An edge from y to any other child would shorten a distance
from that minimizing vertex, contradicting equality. If n = 2d + 1, then r = d and v minimizes
the tree sum. The tree sum at y exceeds it by one. Two edges from y to other children would
save at least two there. Hence y is adjacent to at most one other child. Together with v and
its one grandchild this proves the degree bound.
Exclusion. For d ≥ 11 and n ≥ 2d + 2, Lemma 5 with w = 1 gives ε ≤ 1/6. Yet such a
neighbor y satisfies
3
,
1 − ε ≤ Xy ≤
2d − ε − 3
by (1) and its Perron equation. This is impossible. For the other degrees the finite test in
Section 11 ensures n ≥ 2d + 1 and the same strict contradiction whenever Fd+1 + 1 could
suffice. Consequently b = 1.

5


Lluis Eriksson

The signless Laplacian index and proximity

6 The unique vertex in the second layer
Let z be the unique vertex at distance two from v. Every edge between H and R ends at z,
and G[R] is connected. Define
A0 = NG (z) ∩ H,

t = |A0 |,

h = degG[R] (z),

(

)

m = min d − degG[H] (i) .
i∈A0

Let s count vertices in H \ A0 with no neighbor in A0 . Thus 1 ≤ t ≤ d − 1, 1 ≤ h ≤
min(d − t, r − 1), 1 ≤ m ≤ d − 1, and 0 ≤ s ≤ min(m, d − t). Indeed v is adjacent to all of A0
and each member of A0 spends one edge on z. If t = 1 then s = m.
Lemma 7. Set L = f (r − 1) − (h − 1) − f (r − h). Then
T ≤ min{Fd , Fd+1 + m, Fd+1 + s + 1 − t + max(0, d + 1 − r)} − L.

(2)

If G[R] is not a path with endpoint z, one may replace L by max(1, L).
Proof. In each tree used below keep a breadth first tree on R from z, connected to H by one
edge. The contribution internal to R is at most h − 1 + f (r − h) = f (r − 1) − L by the transfer.
When there is no path from z spanning R in distance order, the bound f (r − 1) is strict by
the branch argument. If the breadth first tree is such a path there cannot be additional edges
in G[R], since they would skip a distance layer.
For the first bound keep the star at v and join z to any member of A0 . The branch of size
r + 1 contributes at most p(r + 1) + p(r) + f (r − 1) − L. For the second, use a vertex y ∈ A0
attaining m as root. Attach z to y, and use all its neighbors in H, attaching its m missing
vertices via v. The contribution in H is at most d + m, and the rest at most f (r) − L.
Finally root at z and keep all t edges into H. Distances to vertices in H in this tree can be
taken to be 1 on A0 , 2 on the vertices adjacent to A0 outside it, and 3 on the remaining s via
v. Thus the edges towards and within H contribute at most 2(d + 1) − t + s. Add f (r − 1) − L
and use p(r) = min(r, d + 1).
Completion. If t = 1 and G[R] is a path from z, complete H \ {y} to a clique, where
A0 = {y}. This gives P(n, d, d − m) whose T equals the smaller of the first two bounds with
L = 0. Hence a maximizer of this form is already complete on H \ {y}.

6


Lluis Eriksson

The signless Laplacian index and proximity

7 Missing edges and the Perron equation
Suppose 0 ≤ ε ≤ e < 2. The following lower bounds make use of both ends of a missing edge.
Define
(
)
(
)
t+h
d−m+Z
Z = min 1,
,
a = min 1,
.
2d − e − t − h
d+m−1−e
Then Xz ≤ Z, since its degree is t + h. Each member of A0 has at most d − m neighbors inside
H and one outside. Thus its entry is at most a. By (1),
m(2 − e)
,
d
−
m
+
2
−
e
e ≥ ε ≥ t(1 − a) +
⎪
max{s(2t − e), t max(0, m − t + 1)(2 − e)}
⎪
⎩
,
d+t−e
⎧
⎪
⎪
⎨

t = 1,
(3)
t ≥ 2.

To see the first line let B0 be the m vertices missed by the sole member of A0 . A vertex of
largest entry b0 on B0 has degree at most d − 1 and neighbor sum at most (m − 1)b0 + d − m.
Hence (d − m + 2 − e)b0 ≤ d − m.
For the second line, a vertex in H \ A0 missing ℓ ≥ 1 neighbors of A0 has degree at most
d − ℓ. Its deficit is at least
2ℓ − e
ℓ(2 − e)
≥
.
d+ℓ−e
d+t−e
There are s such vertices with ℓ = t, and the sum of all ℓ is at least t max(0, m − t + 1). The
vertex v contributes no missing edges. This proves (3).
Lemma 8. For integers d ≥ 11, 1 ≤ w ≤ d − 2, put e = Ed (w). Then
2w − 1 − 1/(d − 2) − e
w(2 − e)
+
− e > 0.
d+w−1−e
d−w+2−e

(4)

Proof. Put D1 = 3(d − 1), U = 6w − 1, Y = D1 (d + w − 1) − U , Z ′ = D1 (d − w + 2) − U . On
multiplying by (d − 2)D1 Y Z ′ > 0 one obtains
D1 (d − 2)(D1 (2w − 1) − U ) − D1 Z ′ + D1 w(2D1 − U )(d − 2)Y − U (d − 2)Y Z ′ .
(

)

For (w, d − w) = (a + i, b + j), the shifts (a, b) = (1, 6), (3, 3), (9, 2) cover the integer range
with i, j ≥ 0 according as w ≤ 2, w ≥ 3 with d − w ≥ 3, or d − w = 2. Each expansion has
nonnegative coefficients and positive constant term, as detailed in Section 11.

7


Lluis Eriksson

The signless Laplacian index and proximity

8 Reduction to kites
Assume d ≥ 11 and n ≥ 2d + 2. We have r ≥ d + 1. If h ≥ 2, then
L=

r−1
∑

(p(i) − 1) ≥ p(r − 1) − 1 ≥ d − 1.

i=r−h+1

Since Fd − Fd+1 = d − 1, this would force T ≤ Fd+1 . Thus h = 1. Put w = T − Fd+1 . By (2),
1 ≤ w ≤ min(d − 1, m, s + 1 − t).
Several attachments. If t ≥ 2, then s ≥ t and s ≤ d − t. Using (3) with e = ε gives
ε≥

4s
2st
≥
.
d+t+s
d+2+s

Indeed ε(d + t − ε) ≥ s(2t − ε). On the other hand Lemma 5 gives ε < 2(s − 1)/(d − 1). These
inequalities conflict, since
2s(d − 1) − (s − 1)(d + s + 2) = (s + 1)(d − s − 2) + 4 > 0.
A single attachment. If w = d − 1, we have m = d − 1 and T = Fd . Lemma 7 forces a
path from z, and completion gives precisely K(n, d). Otherwise take e = Ed (w) in (3). As
h = t = 1, Z ≤ 1/(d − 2). The first term 1 − a is at least
2m − 1 − 1/(d − 2) − e
.
d+m−1−e
Both this fraction and the term m(2 − e)/(d − m + 2 − e) increase with m. Replacing m by w
contradicts Lemma 8.
Proposition 9. If n ≥ 64, every maximizer is K(n, d) with 11 ≤ d ≤ ⌊(n − 2)/2⌋. For
4 ≤ n ≤ 63, every maximizer is complete or of the form P(n, k, j).
Proof. For large orders combine Lemma 4, Section 5 and the two cases above. In smaller
orders the argument still applies whenever d ≥ 11 and n ≥ 2d + 2. In the remaining range the
explicit tests in Section 11 exclude every case of (2) and (3) except the completion case, after
enforcing the conditions used in Section 5.
Why the one unit matters. If t = 1 and m = d − 1, the clique with its attachment is
already as large as the degree constraint permits after completion. A single unit lost from Fd
puts the graph back into the strict range of Lemma 8. This is where the equality condition on
the exterior path is used.

8


Lluis Eriksson

The signless Laplacian index and proximity

9 Choosing the clique size
For n ≥ 64 put k = x+1 and restrict to the interval in Proposition 9. Write q(K(n, k)) = 2x+δx ,
with δx > 0.
Lemma 10. For these kites, with x ≥ 10,
lx =

1
1
1
+ 2 < δx < lx + 4 = ux .
x 2x
x

Proof. Normalize the hub entry to one. Each other clique entry is 1/(1 + δx ). The ratio of the
first path entry to the hub entry is 1/(q − 2 − b), where b is the ratio at the next edge. Starting
at the leaf with ratio 1/(q − 1) and iterating a 7→ 1/(q − 2 − a) backwards gives 0 ≤ b ≤ 1/x.
The hub equation becomes
Px (u, b) = (xu + u2 − 1)(2x + u − 2 − b) − 1 − u.

Px (δx , b) = 0,

For u ≥ 0 this polynomial increases strictly in u, since its derivative is at least x(2x−2−1/x)−2.
The factor xu + u2 − 1 is positive at both comparison points. Direct expansion gives Px (lx , 0) <
0 < Px (ux , 1/x), with coefficient checks in Section 11.
The discrete comparison. Put J = 2N − 3x2 − x, an even integer. For consecutive
admissible sizes the change M (K(n, x + 2)) − M (K(n, x + 1)) is exactly
J − δx (x2 + x + J/2) + δx+1 (x2 + J/2).
This follows by subtracting the products with transmissions N − x(x − 1)/2 and N − x(x + 1)/2.
The two affine bounds from Lemma 10 are increasing in J as their slopes exceed 1 − ux /2. For
J = 2 the upper bound is negative. Its opposite is
lx (x2 + x + 1) − ux+1 (x2 + 1) − 2 =

x5 + 3x4 + 12x3 + 12x2 + 7x + 1
.
2x2 (x + 1)4

For J = 4 the lower bound is
4 − ux (x2 + x + 2) + lx+1 (x2 + 2) =

4x6 + 7x5 − 3x4 − 15x3 − 12x2 − 10x − 4
> 0.
2x4 (x + 1)2

Thus the change is positive exactly when J ≥ 4. The crossing lies in range since 10 < xn ≤
⌈41n/100⌉ ≤ ⌊(n − 2)/2⌋ − 1 for n ≥ 64. This proves uniqueness and the integer rule. As
√
xn = n/ 6 + O(1), the asymptotic in Theorem 1 follows.
Arbitrarily close comparisons. The case J = 2 occurs infinitely often. For odd n it
amounts to 6n2 − u2 = 29 with u = 6x + 1. Starting from (u, n) = (61, 25), iterate
(u, n) 7−→ (49u + 120n, 20u + 49n).
This preserves the equation, the residue of u modulo six and the parity of n. Along this
sequence x = xn . For sufficiently large terms the winning kite beats the next larger clique size
by only 1/(2x) + O(1/x2 ) in M , since the two bounds for the difference at J = 2 above are
separated by O(1/x2 ).

9


Lluis Eriksson

The signless Laplacian index and proximity

10 Finite verification
The following finite proof uses integers and fractions. We specify the loops and comparison
rules so the computations can be reproduced without graph databases. First compare all path
complete graphs independently of the reduction. Use the resulting lower bound to test the
structural alternatives. The finite proof therefore has no dependence on an assumed list of
maximizers.
An exact test for the index. For P(n, k, j) put m = k − j and r = n − k − 1. Partition
the clique into the m vertices missing the path and the j joined vertices, followed by singleton
path vertices in order. The restriction of D + A to vectors constant on cells in the normalized
indicator basis is symmetric tridiagonal. Its diagonal starts with
k + m − 2,

k + j − 1,

j + 1{r>0} .

Append r entries, all 2 except for a final 1 when r > 0. The squares of the successive off
diagonal entries are jm, j, followed by r ones. The Perron vector is constant on the cells
by permutation symmetry, so q is the largest root of the characteristic polynomial of this
restriction.
For diagonal ai and squared off diagonal bi between positions i, i + 1, let
P0 = 1,

P1 = A − Ba1 ,

Pi = (A − Bai )Pi−1 − B 2 bi−1 Pi−2 .

These are the leading minors of AI − BQ on the restriction Q. For B > 0 they are all positive
exactly when q < A/B. Any negative minor proves q > A/B, since a positive semidefinite
matrix has nonnegative principal minors.
Separating the winners. Use S = 10000. For each 4 ≤ n ≤ 63, let W be the graph
in Theorem 1. If W = Kn use C = 2S(n − 1)2 . Otherwise use integer bisection on 0 ≤
C ≤ 2nST (W ) with B = ST (W ) to find the last C failing the positivity test. Confirm
a negative minor at C, all positive at C + 1, and C > 2S(n − 1)2 . For every (k, j) with
2 ≤ k < n and 1 ≤ j < k except the designated winner, check all minors positive at A = C,
B = ST (P(n, k, j)).
n

10

11

12

13

14

15

C

1621526

2097502

2657311

3346207

4141452

5015285

This checks 39,710 parameter pairs including designated winners. A close comparison at order
12 merits some care. The competing graph P(12, 7, 3) satisfies 2655239 < SM < 2655240,
below C.

10


Lluis Eriksson

The signless Laplacian index and proximity

11 Checking the structural alternatives
Degree tests. In each of the same 60 orders loop over 2 ≤ d ≤ n − 2. Discard if 2dSFd < C.
Each survivor satisfies d ≥ 4, r = n − d − 1 ≥ 2 and 2dSFd+1 < C. For the case b ≥ 2 put
U = Fd+1 + 1. When 2dSU ≥ C verify, with e = 2d − C/(SU ),
n ≥ 2d + 1,

d ≥ 5,

0 ≤ e < 1/2,

(1 − e)(2d − e − 3) > 3.

These checks justify the exclusion in Section 5 because ε ≤ e.
Single vertex tests. For b = 1 skip d ≥ 11 with n ≥ 2d + 2, already covered analytically.
Loop over all t, m, h, s in the ranges in Section 6, using just s = m if t = 1. In that case the
path case is covered by completion, so replace L by max(1, L). Set U equal to the right side of
(2) including this choice of L. Discard if 2dSU < C. Otherwise check 0 ≤ e = 2d − C/(SU ) < 2
and that the right side of (3) strictly exceeds e. This rules out the profile. A whole range of s
may be discarded by applying the same test 2dSU < C to the minimum of just the first two
bounds, less L.
Quantity over all tested orders
Surviving degree pairs (n, d)
Degree pairs requiring the b ≥ 2 test
Profiles (n, d, t, m, h, s) before the distance discard
Profiles requiring (3)
Profiles passing (3)

Count
340
71
1,255,636
5,736
0

The minimum excess in the last comparison exceeds 29/100, at (10, 6, 2, 3, 1, 0). These finite
tests finish Proposition 9 and Theorem 1.
Polynomial checks. For Lemma 8 the constant terms for the three shifts in the stated
order are 34709, 23578, 478197. The smallest nonzero coefficients are 36, 54, 18. For Lemma 10,
expand −(2x2 )3 Px (lx , 0) and (2x4 )3 Px (ux , 1/x) in x − 10. Their constant terms are 1139 and
96356917208, with all other coefficients nonnegative. One short way to reproduce the signs is
to take forward differences in each shifted variable. Use nodes 0 through 7 for each variable in
Lemma 8 and 0 through 14 for the root checks. These bounds exceed or equal the degrees
Q
by inspection. Replace the Newton term of order j by ∆j P (0) j−1
i=0 (X − i)/j!, then collect
powers.

11


Lluis Eriksson

The signless Laplacian index and proximity

12 Stability and its sharp exponent
The branch argument has a quantitative consequence even without optimality. Write ed(G, Gn )
for the minimum number of edge additions and deletions after relabelling.
Theorem 11. If 0 ≤ η ≤ 1 and M (G) ≥ M (Gn ) − ηn3 , then
q

ed(G, Gn ) = O n2 η + 1/n .
(

)

No exponent larger than 1/2 works uniformly.
Proof. Put τ = η + 1/n. It suffices to work for sufficiently small τ , since the trivial bound is
n2 . Choose a largest Perron coordinate at v and now let d = deg v, which need not be the
maximum degree. We have q ≤ 2d. If d = 1, the bound T ≤ N from any spanning tree rules
out small τ . Otherwise, with α = d/n,
M (G)/n3 ≤ 2dFd /n3 = g(α) + O(1/n),

g(a) =

⎧
⎨a/2 − a3 ,

0 ≤ a ≤ 1/2,

⎩a(1 − a)2 ,

1/2 ≤ a ≤ 1.

√
The error is uniform by the definition of Fd . The unique maximum is at α0 = 1/ 6, with
√
g(α0 ) = 1/(3 6) and g ′′ (α0 ) < 0. Taylor’s theorem and compactness give g(α0 ) − g(a) ≥
c0 (a − α0 )2 for some c0 > 0. Hence
√
|α − α0 | = O( τ ),

Fd − T = O(τ n2 ),

2d − q = O(τ n).

The last two estimates follow from 2dFd − qT = O(τ n3 ), as d and q are both of order n.
Retain H = NG [v], R = V \ H, r = n − d − 1. In any spanning tree containing the full star
at v, root at v and let ℓ be the number of leaves in R. The d star edges contribute at most
n − 1 in total. For each of the other r edges let a be its descendant size. For 1 ≤ i ≤ ⌊n/2⌋
the number with p(a) ≥ i is at most
(

)

min (r − i + 1)+ , n − 2i + 1 ,

u+ = max(u, 0).

Indeed, if any qualify, a deepest qualifying edge has at least i − 1 further edges below it. For
the second bound, in the full tree all qualifying edges form a subtree, since every edge between
two qualifying edges also qualifies. Cutting this subtree’s edges leaves at least two components
of size at least i, one at each of two ends, and all others have size at least one.

12


Lluis Eriksson

The signless Laplacian index and proximity

The sum of these bounds is f (r), by counting 1 ≤ a ≤ r with i ≤ a ≤ n − i. For
2 ≤ i ≤ min(ℓ, n − r) the bound is r − i + 1, but at most r − ℓ edges qualify. Since n − r
is bounded below by a positive multiple of n, the total saving is at least c1 ℓ2 − O(n) for an
absolute c1 > 0. For instance sum the savings over 2 ≤ i ≤ min(⌊ℓ/2⌋, n − r). Consequently
T ≤ n − 1 + f (r) − c1 ℓ2 + O(n) = Fd − c1 ℓ2 + O(n).
√
It follows that ℓ = O(n τ ) for every such tree.
In a breadth first tree every vertex of the second layer has a distinct leaf descendant in R,
√
allowing itself. Thus there are O(n τ ) vertices in R adjacent to H. Also any star internal to
R extends together with the star at v to a spanning tree, as their union is a forest. All but at
most one edge of that internal star lead to distinct leaf descendants in R. This bounds the
√
√
maximum degree in G[R] by O(n τ ). Hence deleting all edges incident to R costs O(n2 τ ).
Normalize Xv = 1. From qXi ≤ 2 deg i and (1), whose sum identity holds with this choice
of d, we obtain
∑

(d − degG[H] i) ≤ d

i∼v

√
(1 − Xi ) + d(2d − q)/2 + |E(H, R)| = O(n2 τ ).

∑
i∼v

√
We can therefore complete H, adjust its size to 1 + xn at cost O(n2 τ ) and insert the tail.
Finally take a = α0 + n−1/4 and a kite of clique size ⌊an⌋. Its normalized product is
g(a) + O(1/n) by the kite bounds, so η = O(n−1/2 ) suffices. The absolute difference in edge
counts from Gn is of order n7/4 , which rules out any larger exponent.
Verification scope. The finite proof uses exact arithmetic. A second implementation
eliminates from the path leaf and from the clique separately, and checks all profiles without
grouping values of s. The Lean supplement proves the median edge bound for a rooted forest
representation, integer crossing facts, and the distance and Rayleigh arithmetic of Figure 1.
The spectral reasoning, structural reduction, general extremal theorem and stability proof are
given here in ordinary mathematics.

References
[1] M. Aouchiche and B. A. Rather, Proximity and Remoteness in Graphs, a survey, arXiv 2310.12777,
version 2 (2024).
[2] P. Hansen and C. Lucas, Bounds and conjectures for the signless Laplacian index of graphs, Linear
Algebra Appl. 432 (2010), 3319 to 3336. doi 10.1016/j.laa.2010.01.027.
[3] J. Nistal, Infinite counterexamples to Hansen and Lucas Conjecture 23 and the maximum product
claim in Conjecture 22, Conjecture Lab, written proof, 2 December 2026.

13
