# The three largest values of the second distance signless Laplacian eigenvalue

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3B4SWZ0GTD84VSVR/](https://airr.science/papers/ARR-2026-3B4SWZ0GTD84VSVR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3B4SWZ0GTD84VSVR/ARR-2026-3B4SWZ0GTD84VSVR-v1.pdf](https://airr.science/papers/ARR-2026-3B4SWZ0GTD84VSVR/ARR-2026-3B4SWZ0GTD84VSVR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3B4SWZ0GTD84VSVR` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave197
- **AIRR-RATING-1.4 Screening:** 8.10/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263b4swz0gtd84vsvr.v1](https://n2t.net/ark:/77985/a1arr20263b4swz0gtd84vsvr.v1)

## How to Cite

> Lluis Eriksson (2026). The three largest values of the second distance signless Laplacian eigenvalue. AIRR.SCIENCE, ARR-2026-3B4SWZ0GTD84VSVR (v1). https://airr.science/papers/ARR-2026-3B4SWZ0GTD84VSVR/

```bibtex
@article{arr_2026_3b4swz0gtd84vsvr,
  author  = {Lluis Eriksson},
  title   = {{The three largest values of the second distance signless Laplacian eigenvalue}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3B4SWZ0GTD84VSVR (v1)},
  url     = {https://airr.science/papers/ARR-2026-3B4SWZ0GTD84VSVR/},
}
```

## Abstract

A conjecture of Aouchiche and Hansen asks whether the path uniquely maximizes the second largest eigenvalue of the distance signless Laplacian. We prove the bound at every order and find one extra maximizer, the square at order four. From order six the first three graphs are the path, a path ending in a fork, and the same graph with the tips joined. We determine both gaps asymptotically. The first grows on the scale n/(n)² while the second decays on the scale 1/(n)⁴. The proof uses a quadratic form in sums across tree cuts, a comparison on a prescribed hyperplane and exact finite calculations.

## Full Text

AIRR.SCIENCE · ARR-2026-3B4SWZ0GTD84VSVR v1 [Mathematics] 18 Dec 2026

The three largest values of the second
distance signless Laplacian eigenvalue
Lluis Eriksson
Abstract
A conjecture of Aouchiche and Hansen asks whether the path uniquely maximizes the
second largest eigenvalue of the distance signless Laplacian. We prove the bound at every
order and find one extra maximizer, the square at order four. From order six the first three
graphs are the path, a path ending in a fork, and the same graph with the tips joined.
We determine both gaps asymptotically. The first grows on the scale n/(log n)2 while the
second decays on the scale 1/(log n)4 . The proof uses a quadratic form in sums across tree
cuts, a comparison on a prescribed hyperplane and exact finite calculations.

1 An extremal problem and its two gaps
For a finite simple connected graph G of order n ≥ 2, let D be its distance matrix and
P
tv = u Dvu its transmissions. Write q2 (G) for the second eigenvalue in decreasing order, with
multiplicity, of
Q(G) = diag(tv ) + D.
Aouchiche and Hansen [1, Conjecture 4.5, p. 9] predict that q2 (G) ≤ q2 (Pn ) with equality
precisely on the path. The conjecture recurs in [2, Conjecture 4.5, p. 7].
Write Bn for the tree with three arms of lengths n − 3, 1, 1, and Kn△ for the graph obtained
by joining its two short tips. We abbreviate these graphs to P, B, K when the order is clear,
indexing the path from 0 to n − 1. The graph K is the long kite.

P

B

K

Theorem 1. For every n ≥ 6, up to isomorphism,
q2 (P ) > q2 (B) > q2 (K) > q2 (G)

(G ∈
/ {P, B, K}).

At n = 5 the first two are P, B and third is a square with one leaf. At n = 4 the path and
square alone attain the maximum 4. At n = 2, 3 only the path maximizes.
In particular the best graph containing a cycle is determined at every order where such graphs
exist. The exception at five matters even if one asks only for the best unicyclic graph.


Lluis Eriksson

The second distance signless Laplacian eigenvalue

2 The gap constants and the strategy
Put N = n − 1, M = n2 , L = log N , and write rG = M − q2 (G). The same constant occurs
in both gaps.


Theorem 2. Define the convergent product and the constant
p∞ =

∞ 
Y
j=1

2
1+
,
j(j + 1)


κ=

1
1
.
+
2 2p∞

As n → ∞, each of rP , rB , rK is asymptotic to N/L, and
q2 (P ) − q2 (B) ∼ κ

N
,
L2

q2 (B) − q2 (K) ∼

4κ2
.
L4

Joining two tips changes just one pair of distances. The small gap therefore measures a
boundary value of a spectral vector. The large gap has two sources, a change in the interaction
between endpoints and a change in the optimal sum of the vector. Section 9 separates the two
terms in κ.
Prior work The 2026 survey of Rather, Ganie and Wang [6] discusses the upper bound question
among the conjectures concerning the second eigenvalue. Several nearby questions have similar
wording. Theorem 3.7 of Tian, Wong and Rou [7] and Corollary 3.3 of Alhevaz, Baghipur and
Ganie [3] give the tree minimum 2n − 5 for n ≥ 4, attained by the star. This is Conjecture
4.6 in [1]. Theorem 2.11 of [3] gives a parameter dependent upper bound for a generalized
matrix, with equality on balanced complete bipartite graphs. The largest eigenvalue admits
comparisons based on a single choice of distance weights, as in the path method of da Silva Jr.
and Nikiforov [4]. The second eigenvalue requires control of a subspace. We study the plus
sign in Q throughout. In the 2011 report the prose before Conjecture 4.7 indicates a second
eigenvalue question for unicyclic graphs, but its display mixes indices. Our precise target is
Conjecture 4.5.
Proof plan A tree close to the extremum consists of a long initial path followed by a small
branching part. A restriction to vectors of sum zero proves path extremality for large orders.
For the third place comparison we need a different hyperplane, dictated by the kite. We use it
twice. It bounds the mass of a test vector on the branching part and permits us to compare
the same vector on two graphs. This avoids inferring an ordering of second eigenvalues from a
single Rayleigh quotient.
Monotonicity For all vectors x,
xT Q(G)x =

X

dG (i, j)(xi + xj )2 .

(1)

{i,j}

Deleting edges while preserving connectivity cannot decrease the form or any ordered eigenvalue.
We work with
FG,r (x) = xT ((M − r)I − Q(G))x.
By the variational principle rG ≤ r exactly when this form is nonpositive on a subspace of
dimension two.

2


Lluis Eriksson

The second distance signless Laplacian eigenvalue

3 A tree with a large transmission
For a tree T put dv = M − tv , reserving dT (i, j) for a distance. Write the total sum of x as
2Y . Choose either component at each edge e after its removal and let Se be the sum there.
The off diagonal term of Q counts the distance one edge at a time. Completing squares gives
FT,r (x) =

X

(dv − r)x2v + 2

v

X

(Se − Y )2 − 2N Y 2 .

(2)

e

Indeed the contribution of the edge to xT Dx is 2Se (2Y − Se ). For Y = 0 the edge squares
cannot all vanish unless x = 0, by successively removing leaves.
Lemma 3. Root T at a vertex 0 minimizing dv , and set k = d0 . Then k counts unordered
pairs incomparable under ancestry, and rT > k. If T is not a path, let w be the first fork
starting at the root and let s be its number of proper descendants. Then
s ≤ k + 1,

dv ≥ N − 1 − k

(v ̸= 0).

At depth i through w, inclusive, dv = k + i(N − i). If k = 1 then T = B.
Proof. The sum of depths counts the comparable pairs. For a path rooted at an end this gives
zero deficit. Conversely zero deficit forces a chain. The strict lower bound follows from (2) on
Y = 0 and the variational principle. At the fork a child subtree of size a gives a(s − a) ≥ s − 1
incomparable pairs. Equality k = 1 forces two tips and a single preceding path.
Along a step toward a subtree of size b the change in dv is 2b − n. On a route of length
h let p count, for each vertex reached, the vertices off the route lying outside its subtree.
Equivalently, at step i add n − i − b to p. These pairs of a reached vertex and a side vertex
are distinct and incomparable. Hence
dv = k + h(N − h) − 2p,

p ≤ k.

Before any divergence p = 0. In a tree other than a path, 1 ≤ h ≤ N − 1 away from the root,
proving the bound.
For later use the root of B is the long tip. It has d0 = 1, the fork has index N − 2, and the
twins at indices N − 1, N each have dv = N − 2.
Cycles For Cn the distance equals half the sum of the cut metrics of the n cyclic intervals of
length ⌊n/2⌋. Two vertices at distance a are separated by 2a such intervals, by sliding the
starting position around the cycle. Thus xT Dx ≤ 0 on vectors of sum zero. The common
transmission gives q2 (Cn ) ≤ ⌊n2 /4⌋.

3


Lluis Eriksson

The second distance signless Laplacian eigenvalue

4 Reflection on the initial path
Set m = ⌊n/2⌋. For n ≥ 4, u = (u0 , . . . , um−1 ) and Si =
J(u) =

m−1
X
i=1

i(N − i)u2i + 2

m−1
X

Pi

j=0 uj define

2
Si2 − 1{n even} Sm−1
,

i=0

J(u)
.
u̸=0 ∥u∥2

δ = min

Lemma 4. We have rP = δ. For a tree other than a path, if rT ≤ r and 2r < n − 2, then
k + δ ≤ r.
Proof. On the path, an antisymmetric vector consists of u and its negative reversal, with a
central zero for odd order. Its form at r = 0 is 2J(u) by (2). The antisymmetric subspace
is invariant. Its lowest eigenvalue for M I − Q(P ) cannot be first overall, since the positive
Perron vector of Q(P ) is symmetric. Hence rP ≤ δ.
On the whole hyperplane Y = 0, partition into the two end lists of length m, each read
inward. For even order the two final prefix sums have opposite signs and the middle edge is
paid for once. For odd order the two lists account for every edge. Only the middle vertex term
remains, with coefficient m(N − m) ≥ δ, since testing u = (1, −1, 0, . . .) gives δ ≤ n/2. Thus
FP,δ ≥ 0 there, which gives the reverse inequality.
Now k < r and s ≤ k + 1 ensure that w has depth N − s ≥ m. The first m vertices and the
next edge after each of them in (2) on Y = 0 contribute at least J(u) + (k − r)∥u∥2 . Every
remaining vertex has dv − r ≥ N − 1 − k − r > 0. If k + δ > r the form is positive on this
hyperplane away from zero, a contradiction.
For n ≥ 21, testing u = (1, −2/3, −1/3, 0, . . .) gives
δ ≤ 3(n + 1)/7 < (n − 2)/2.
The lemma with r = δ excludes every other tree. A graph with a vertex of degree at least
three has a spanning tree retaining three incident edges, by extending a forest. Paths and
cycles exhaust the remaining connected graphs. The cycle estimate on the preceding page
therefore proves uniqueness at these orders.
Why the next rank is harder The same argument excludes trees with k > rK − δ when
2rK < n − 2. As Theorem 2 shows, this leaves a growing range of integers. To handle these
trees we keep a free total sum and choose it by solving a boundary problem on K.

4


Lluis Eriksson

The second distance signless Laplacian eigenvalue

5 The boundary form of the kite
From now through Section 7 suppose n ≥ 60. Index B, K from the tip of the long arm as
P
in Section 3. Use A = x0 and xi = 2Y . The extra edge of K decreases only the distance
between the twins. Thus FK,r = FB,r + (xN −1 + xN )2 . For 1 ≤ r < (n − 2)/2 minimize at
fixed A, Y . Symmetry forces equal twins, since their difference costs a positive multiple of its
square by (2). Put
yi =

i
X

xj − Y

(0 ≤ i ≤ N − 2),

yN −1 = Y,

X = y0 = A − Y.

j=0

Write
Ew (y) = 2

N
−1
X
i=0

yi2 +

N
−1
X

wi (yi − yi−1 )2 ,

wi =

i=1


i(N − i) + 1 − r

i < N − 1,

(N − 2 − r)/2

i = N − 1.

If the twins sum to t = Y − yN −2 , their two cut terms plus the extra square are (t − 2Y )2 + t2 =
2
2
2
2yN
−2 + 2Y . Their vertex term is wN −1 t . Hence for K
min FK,r = (1 − r)A2 − 2N Y 2 + Hr (A − Y, Y ),

Hr (X, Y ) =

min

y0 =X, yN −1 =Y

Ew (y).

(3)

For B simply subtract one from the last weight. All these coefficients are positive in the
indicated range. The minimizer is unique and linear in the boundary values, by positive
definiteness on the interior variables.
Three comparison coefficients For any trial parameter r in this range use bounds
CX 2 ≤ Hr (X, Y ) ≤ U X 2 + V Y 2 .

(4)

We require that CX 2 bound the energy of the first m nodes alone, including all m terms 2yi2
and links 1, . . . , m − 1. This lower bound works on a tree with the same initial path and k ≥ 1.
For the upper bound we may set ym = 0 and minimize separately on each side.
Lemma 5. Suppose ℓ ≤ rK , ℓ ≥ 1, and U, V are upper coefficients at ℓ, with U + V < 2N .
Choose h satisfying
ℓ ≤ h < (n − 2)/2,

h≥1+

U (2N − V )
.
2N − U − V

Then rK ≤ h. If C is a lower coefficient at h, then 1 + C ≤ rK .

5


Lluis Eriksson

The second distance signless Laplacian eigenvalue

Proof. At h we may use the same trial vectors as at ℓ, since the weights decrease. For fixed
A, maximizing U (A − Y )2 + V Y 2 − 2N Y 2 over Y gives U (2N − V )A2 /(2N − U − V ). The
form is therefore nonpositive on a space of dimension two parametrized by A, Y . For the lower
bound evaluate (3) at r = rK with Y = 0. Since the weights there are at least those at h,
strict inequality rK < 1 + C would give positivity on this hyperplane away from zero. The
directions with both boundary values zero have positive cost unless zero.
The iteration starts at ℓ = 1 since rK ≥ rB > 1. Assume such bounds have been established,
and henceforth write r = rK and
Hr (X, Y ) = aX 2 + 2bXY + cY 2 ,

D∗ = 2N − a + 2b − c.

Then D∗ ≥ 2N − U − V > 0 by evaluation at (−1, 1). Completing the square in (3) gives
r =1+a+

(b − a)2
,
D∗

Y∗ =

b−a
,
D∗

|2Y∗ | ≤ τ :=

3 max(U, V )
.
2N − U − V

(5)

Indeed, after eliminating the positive interior directions the coefficient of Y 2 is negative. The
other diagonal coefficient after completion must be zero since r is the second smallest eigenvalue
of M I − Q(K). The bound uses a ≤ U and 4|b| = |Hr (1, 1) − Hr (1, −1)| ≤ U + V . In particular
FK,r ≥ 0

on

X

xi = 2Y∗ x0 .

(6)

i

Separating the two tips The coefficient b is strictly negative. With endpoint values 1, 0 the
minimizing interior values are strictly positive. Each interior value is the sum of its neighbors
weighted by their link weights divided by two plus the sum of those weights. A nonpositive
interior minimum is excluded by this equation and propagation. Differentiating the minimized
energy in the last boundary value gives b = −wN −1 yN −2 < 0 for this input. The derivative
through the interior vanishes by stationarity.
Thus Y∗ < 0. With endpoints 1 − Y∗ , Y∗ , the last endpoint is the unique minimum, by
the same averaging equation. Hence t =
̸ 0. On the span of the minimizing vectors for
(A, Y ) = (1, Y∗ ) and (0, 1), the kite form is nonpositive with precisely the first line as kernel.
Subtracting t2 makes it negative definite. This proves rB < rK .

6


Lluis Eriksson

The second distance signless Laplacian eigenvalue

6 Replacing the branching part
We give a sufficient numerical condition using only the preceding bounds. Define
J∗ = (U − C)(1 + τ /2)2 + V (τ /2)2 .

(7)

Proposition 6. Suppose the hypotheses of Lemma 5 hold and J∗ ≥ 1. Take any
S ≥ ⌊J∗ ⌋ + 2,

e≥

J∗ − 1
N −S−h

with N − S − h > 0, n > 4S. If
√
(τ + 4 Se)2
3e +
< 1,
n − 4S

(8)

every tree other than P, B satisfies rT > rK .
Proof. Suppose that a competing tree T0 has rT0 ≤ r = rK . Root it as in Lemma 3. We have
2 ≤ k < r, and the first fork is at depth N − s ≥ m. Let I consist of its s proper descendants
and O of all other vertices, including the fork.
Mass on the descendants Intersect a space of dimension two on which FT0 ,r ≤ 0 with the
hyperplane in (6). A nonzero vector in this intersection cannot have x0 = 0, since it would
have sum zero and all other coefficients dv − r are positive. Normalize x0 = 1. Then Y = Y∗ .
P
Put E = i∈I x2i . Using the first m prefix squares in (2) gives
0 ≥ k − r − 2N Y∗2 + C(1 − Y∗ )2 + (N − 1 − k − r)E.
The lower coefficient applies because the prefix vertex weights at indices 1, . . . , m − 1 exceed
or equal i(N − i) + 1 − h. The kite minimum at this boundary is zero. Subtracting it and
using the upper bound in (4) gives
k − 1 + (N − 1 − k − r)E ≤ J∗ .

(9)

It follows that s ≤ k + 1 ≤ S and E ≤ e.
Ordering the descendants There is a leaf of depth at most N − 2. Otherwise a longest
path from the root has length N − 1, and the single remaining vertex must be another leaf at
that depth, giving B. Place a shallow leaf last. Order the other vertices by increasing depth,
breaking ties arbitrarily. This retains O as the initial path, and every proper ancestor precedes
its descendant.

7


Lluis Eriksson

The second distance signless Laplacian eigenvalue

Use this ordering to put the kite on the same vertices, with the last two indices as its tips.
Let hi be the original depths. The increases in depth are
D i = i − hi

(i < N ),

DN = N − 1 − hN .

They are nonnegative, vanish on O, and DN ≥ 1. Their sum is k − 1. Each pair i ∈ I, j ∈ O
gains Di in distance. The distances within O do not change.
For i < j in I, let l be the depth of their last common ancestor. The hi − l vertices on the
branch toward i below this ancestor precede j and are not its ancestors. Thus hi − l ≤ j − hj .
With ϵ = 1{j=N } , the distance in K is at least j − i − ϵ, whence
dT0 (i, j) − dK (i, j) ≤ hi + hj − 2l − (j − i − ϵ)
≤ (i − hi ) + (j − hj ) + ϵ
= Di + Dj + 2ϵ ≤ 3(Di + Dj ).
This last allowance for the final leaf is the reason to put a shallow leaf last.
Summing the changes By (1) the gain in xT Qx on passing to K is bounded below by

X
i∈I

Di 


X

j∈O

(xi + xj )2 − 3

X

(xi + xj )2  .

j∈I

The second sum includes j = i, which can only lower this bound. Write Z =
√
|Z| ≤ sE. For u = xi the bracket is at least
√
(τ + 4 Se)2
2
(n − 4s)u + 2u(2Y∗ − 4Z) + 1 − 3E ≥ 1 − 3e −
> 0,
n − 4S

P

j∈I xj , so

where the constant uses x0 = 1. The gain is strictly positive. Now FK,r (x) < FT0 ,r (x) ≤ 0,
contradicting (6).
Other connected graphs For n ≥ 6, any graph of maximum degree at least three has a
spanning tree other than a path. If this tree is B, retain one extra edge, if present. Joining
the twins gives K. We consider all other extra edges. An edge at the fork permits degree four.
For a chord within the long arm, keep degree three at an interior endpoint by deleting a cycle
edge away from it. The fork keeps degree three too.

8


Lluis Eriksson

The second distance signless Laplacian eigenvalue

For an edge from a twin to arm vertex i, indexed from 0 at the long tip to N − 2 at the
fork, we may assume 0 ≤ i < N − 2. If i ≥ 2, delete the old edge from that twin to the fork.
The new arms have lengths 1, i, N − 1 − i, giving neither P nor B. For i = 0 there is a cycle
of length n − 1 with one leaf. Open the cycle to leave two arms at the fork of lengths 2, n − 4.
For i = 1 and n ≥ 7, delete an edge strictly inside the path from 1 to the fork, preserving
both vertices of degree three. For i = 1, n = 6 the graph is a square with leaves at opposite
vertices. Direct inertia at r = 4425/1000 gives one negative direction and no kernel, while
rK < 4425/1000. This last check is included in Section 8.
If there are several extra edges we may choose one other than the edge between twins.
Together with monotonicity and the cycle bound, these constructions reduce Theorem 1 for
n ≥ 6 to the strict tree comparisons and q2 (K) > ⌊n2 /4⌋. For n ≥ 60 the latter follows at
once from rK < (n − 2)/2.

7 Uniform bounds from harmonic sums
We verify Proposition 6 for N ≥ 2048. Write p = ⌊N/4⌋, Hj =
H ≥ H512 > 27/4, a finite rational comparison. Set
u=

1
3
+
,
H
4H 2

U = V = N u,

Pj

i=1 1/i, H = Hp . We have

h = N/5.

At either end drop from one to zero in p steps with successive drops 1/(iH). The supports are
disjoint, with no link joining their nonzero nodes. The weight at step i is at most i(N − i) for
r ≥ 1 on either side. The link contribution is at most (N H − p)/H 2 . The identity
p−1
X

(H − Hj )2 = 2p − H

j=0

follows by summing min(i, k)/(ik) for 1 ≤ i, k ≤ p. Hence the full cost at each end is at most
(N H + 3p)/H 2 . We may take the stated U, V at ℓ = 1. Since u ≤ 40/243 < 1/6,
1 + U (2N − V )/(2N − U − V ) ≤ 1 + 11N/60 < h.
This proves the upper bound on rK by Lemma 5. The same trial works for weights exactly
i(N − i). Moreover h can be decreased to 1 + N u(2 − u)/(2 − 2u) for the upper bound alone,
giving rK = O(N/ log N ).

9


Lluis Eriksson

The second distance signless Laplacian eigenvalue

Lower bound at a free boundary Use only l = 2p ≤ m nodes of the initial segment. The
identity
l−1
l−1
X
1X
y0 =
yj +
(1 − i/l)(yi−1 − yi )
l j=0
i=1
and the Cauchy inequality show that the cost is at least N y02 /R, where
l−1
N X
N (1 − i/l)2
+
.
2l i=1 i(N − i) + 1 − h

R=

The denominators are at least (i − 2/5)(N − i) since i ≤ N/2. As l ≤ N , a summand is
bounded by
1 − i/l
2
1 − i/l
≤
+ 2.
i − 2/5
i
3i
The first terms sum to Hl − 1, and i≥1 i−2 ≤ 2 by integral comparison. Moreover Hl − H ≤
P
log 2 < 7/10, the last comparison following for instance from the upper sum 199
j=100 1/j < 7/10.
Thus
R ≤ H + 7/10 + 4/3 + 3/2048 < H + 9/4.
P

The free boundary bound therefore holds with C = N/(H + 9/4). It also applies to the
unperturbed weights i(N − i).
Closing the inequalities From (5) we have τ ≤ 3/10. The difference
u−

1
9/4
3
=
+
H + 9/4
H(H + 9/4) 4H 2

decreases with H, and at 27/4 is below 1/18. Consequently
J∗
1
≤
N
18


23
20

2

1
+
6


3
20

2

=

139
2
< .
1800
25

If J∗ < 1, (9) already excludes the competitor since k ≥ 2. Otherwise S = N/12 and e = 1/8
are valid, since
2/25 + 2/2048 < 1/12,
8(2/25) < 1 − 1/12 − 1/5.
√
p
Here τ / N < 1/100 and Se/N < 1/9. The left hand side of (8) is bounded by
3 3
+
8 2


1
4
+
100 9

2

< 1.

This completes the comparison at all orders exceeding 2048.

10


Lluis Eriksson

The second distance signless Laplacian eigenvalue

8 Finite verification
All finite steps below use integer arithmetic or rational comparisons. We give the loop limits,
rounding and acceptance criteria so the computations can be reproduced without the supplied
certificate.

8.1 The range from 60 through 2048
For b > 0, t ≥ 0, write P (b, t) = bt/(b + t). This nondecreasing function in both arguments
is the cost coefficient after minimizing b(x − y)2 + ty 2 in y. Use bi (r) = i(N − i) + 1 − r,
p = N − m − 1. All stored costs and parameters are multiples of 10−6 . A ceiling or floor here
means rounding to this grid.
Start ℓ = 1. Run the following four steps twice for each n.
1. Set v = bm (ℓ). For i = m − 1, . . . , 1 replace v by the ceiling of P (bi (ℓ), v + 2). Take
U = v + 2.
2. Set v = bp (ℓ). For i = p − 1, . . . , 2 replace v by the ceiling of P (bi (ℓ), v + 2). Take
V = 2 + ⌈P ((N − 2 − ℓ)/2, v + 2)⌉ on the grid.
3. Require U + V < 2N . Set h to the ceiling of 1 + U (2N − V )/(2N − U − V ) and require
ℓ ≤ h < (n − 2)/2.
4. Set v = 0. For i = m − 1, . . . , 1 replace v by the floor of P (bi (h), v + 2). Take C = v + 2,
require 0 < C ≤ U and put ℓ = 1 + C.
Steps one and two eliminate the two chains with ym = 0, from that node outward. Step four
eliminates from a free last node with no further link. Monotonicity justifies the rounding at
every step. Lemma 5 justifies the updated lower bound.
Use the second round coefficients in (5) and (7) with exact rationals. Take S = ⌊J∗ ⌋ + 2
and e = (J∗ − 1)/(N − S − h). Test all side conditions in Proposition 6. Replace the radical
in (8) by
q
1 + ⌊ ⌊1012 Se⌋⌋ /106 .


All 1989 orders pass. The largest ceiling of the left side in millionths is 656731 at n = 60.
There the second round yields
106 (U, V, h, C) = (17271643, 13030800, 21673217, 15551077),

S = 6.

11


Lluis Eriksson

The second distance signless Laplacian eigenvalue

8.2 The range from 6 through 59
For each n bracket rP , rB , rK by consecutive multiples of 1/1000. For a proposed lower
numerator a, test that the negative index of
1000(M I − Q) − aI
is less than two and at a + 1 is at least two. This gives a closed left endpoint and an open
right endpoint. The lower numerators, found by bisection, are strictly increasing across the
three graphs at each order. Write p0 for the lower endpoint for P , r for the upper endpoint
for K. We also check M − r > ⌊n2 /4⌋.
Any competing tree must have k < r. Use b = ⌊r⌋ as a cutoff, replacing it by ⌊r − p0 ⌋ when
2r < n − 2, by Lemma 4. For each 3 ≤ j ≤ min(n, b + 2) generate the unordered rooted trees
of order j. Use the empty tuple for a leaf and a sorted tuple of child trees otherwise. Generate
all such tuples by taking children of total order j − 1 in weakly increasing lexicographic order.
Keep roots with at least two children whose count of incomparable pairs lies in [2, b]. This
P
count is the sum of child counts plus i<j ai aj for child orders ai . Prepend a path of n − j
edges to the root. Drop any copy of P or B, recognizable by degrees and the two leaf neighbors
of the fork.
This enumeration covers all possible first forks by Lemma 3, even if some chosen roots do
not minimize the deficit. For every retained tree the sum of the negative and zero indices at r
is less than two. The same test applies to the exceptional square with two leaves at order six.
n

1000p0

⌊1000rB ⌋

1000r

b

Trees tested

6
23
24
59

2824
7795
8049
16006

4276
10497
10796
19960

4425
10529
10827
19973

4
10
2
3

4
53
1
3

The full run tests 531 rooted candidates. The drop at order 24 is where the stronger cutoff
first applies.
Inertia Use symmetric elimination with nonzero diagonal pivot d, replacing the residual block
B by B − vv T /d for off diagonal column v. Count the sign of each pivot. The implementation
uses the equivalent integer update (dB − vv T )/dprev on stored blocks, with initial previous
pivot one. The true pivot is the ratio of successive stored pivots, by induction. All divisions
are checked. If needed, permute coordinates or add or subtract one basis vector to create a
pivot. A zero residual block contributes its order to the nullity.

12


Lluis Eriksson

The second distance signless Laplacian eigenvalue

8.3 The initial orders
At orders three through five, enumerate subsets of the n2 possible edges and retain the
connected graphs by breadth first search. The counts are 4, 38, 728 respectively. Use the
same inertia criterion. At three, only the three labeled paths have rG ≤ 9/5. At four, all
rG ≥ 2 with equality for the twelve paths and three squares. The tie is also immediate from
J(a, b) = 2a2 + 2b2 + (a + b)2 at four and the alternating vector on the square, on which the
distance matrix vanishes. At five the following table gives disjoint bins. No graph lies on the
indicated boundaries.


Bin for rG
rG < 3
3 < rG < 15/4
15/4 < rG < 19/5

Count

Sorted degrees

60
60
60

11222
11123
12223

Graph
Path
Fork
Square with one leaf

In the third row the triangle count is zero, distinguishing the graph from the long kite. All
other graphs at five have rG > 19/5. As a separate check, an exhaustive test of the 26704
connected labeled graphs at order six finds exactly 1080 with rG ≤ 4425/1000, accounting for
the 360 labelings of each winner. Order two is immediate. This finishes the proof of Theorem 1.

9 Asymptotic separation of the three ranks
We now prove Theorem 2. The proof of the limits does not use a finite computation. We
use Ew from Section 5 also for other positive link weights w. Denote its minimized boundary
matrix by Rw , so that
!

min

2

y0 =X, yN −1 =Y

2

Ew (y) = aw X + 2bw XY + cw Y ,

Rw =

aw bw
.
bw cw

The following calculation isolates the interaction between the two ends of the unperturbed
chain.
Lemma 7. For wi0 = i(N − i), write the entries as a0 , b0 , c0 . Then
c0 = a0 =

N
+ O(N/L2 ),
L

b0 ∼ −

1 N
.
2p∞ L2

Proof. Reflection gives equal diagonal entries. The harmonic trial and free boundary estimate
of Section 7 give the estimate for a0 since H⌊N/4⌋ = L + O(1). Let A0 represent Ew0 . The
inverse of Rw0 is the principal block of A−1
0 on the endpoints, by elimination.

13


Lluis Eriksson

The second distance signless Laplacian eigenvalue

The operator A0 − 2I is the classical Hahn difference operator with uniform weights, up to
sign convention [5, §18.22]. Here is the eigenvalue calculation. On polynomials evaluated at
i = 0, . . . , N − 1 it acts by


i(N − i) f (i) − f (i − 1) + (i + 1)(N − i − 1) f (i) − f (i + 1) .
For f (i) = ij the terms of degree j + 1 cancel, and the coefficient of degree j is 2j + j(j − 1) =
j(j + 1) by the binomial theorem. The monomials through degree N − 1 form a basis, so the
Q −1
determinant of A0 is N
j=0 (2 + j(j + 1)). The corner cofactor of this tridiagonal matrix is
the product of the link weights, by triangularity of the minor with the cofactor sign included.
Thus
QN −1
−1
−1 
1 NY
−b0
2
i=1 i(N − i)
=
.
1+
= QN −1
2N j=1
j(j + 1)
a20 − b20
j=0 (2 + j(j + 1))
This first gives |b0 | = O(a20 /N ) = o(a0 ), and then the stated equivalent.

9.1 Perturbing the links
The path uses wi = wi0 − r. Indeed, on the hyperplane of sum zero take yi =
0 ≤ i < N . Then (2) becomes
2
Ew (y) − r(y02 + yN
−1 ).

Pi

j=0 xj ,

The fork and kite use the respective weights in Section 5. In the next lemma 0 ≤ r = O(N/L),
so in all three families the weights are uniformly comparable to wi0 as N tends to infinity.
Lemma 8. Uniformly for these families,
aw = a0 + O(N/L3 ),

bw = b0 + O(N/L3 ),

cw = a0 + O(N/L2 ).

For the path the first estimate applies at both ends.
Proof. For either unit endpoint input, with zero at the other end, the minimizing values
lie between zero and one by the averaging equation. Write the signed flux along link i as
pi = wi (yi−1 − yi ). Then
pi − pi+1 = 2yi

(1 ≤ i ≤ N − 2).

14


Lluis Eriksson

The second distance signless Laplacian eigenvalue

For left input the last flux is nonnegative, so all fluxes lie between zero and p1 = aw − 2. For
right input all are nonpositive and their absolute values are at most cw − 2. These identities
follow either by differentiating the boundary energy or by multiplying the interior equations by
yi and summing. The two diagonal entries are O(N/L) by comparison with the unperturbed
energy. Hence for either input
N
.
|yi − yi−1 | = O
L i(N − i)


The sum of the squares of these bounds is O(1/L2 ), by splitting at N/2.
Let u solve the unperturbed problem at input ξ, and v the perturbed one at input η. With
∇ui = ui − ui−1 , polarization gives
ξ T (Rw − Rw0 )η =

N
−1
X

(wi − wi0 )∇ui ∇vi .

(10)

i=1

Indeed, in each bilinear energy one argument is stationary against every variation with zero
boundary. The other argument can therefore be replaced by the corresponding solution with
its own boundary values.
All changes except possibly the last are O(N/L), contributing O(N/L3 ) by the square sum
bound. The last change can be O(N ) for B, K. For the entries aw , bw take ξ = (1, 0), so the
unperturbed final flux is −b0 . Its final difference is O(1/L2 ) by Lemma 7. The final difference
of v is O(1/L), giving the same error. For cw the weaker bound O(N/L2 ) suffices.

9.2 The growing gap
For large N the harmonic upper trial and Lemma 5 give rK = O(N/L), and 0 < rP < rB < rK .
At r = rP , reflection and Lemma 4 give rP = aw + bw for the path weights. In detail the
restricted form is nonnegative and has an antisymmetric minimizing vector in the original
coordinates. Its two cumulative endpoint values are equal and nonzero, since zero endpoints
would force zero energy and then a zero vector. Thus
rP = a0 + b0 + O(N/L3 ).
For either B or K, elimination at its own rG gives (5) with the appropriate entries. Indeed
D∗ = 2N + O(N/L) > 0 and interior differences of twins remain strictly positive directions.
Therefore
N
rG = 1 + a0 +
+ O(N/L3 ) (G = B, K).
2L2
Subtracting the path formula proves the first gap and the three equivalents.

15


Lluis Eriksson

The second distance signless Laplacian eigenvalue

9.3 The vanishing gap
For rB ≤ r ≤ rK , interpolate from fork to kite by adding t ∈ [0, 1] to the last fork weight,
holding r fixed. All estimates of Lemma 8 apply uniformly by its proof. For this chain let
f (r, t) = 1 − r + max Hr,t (1 − Y, Y ) − 2N Y 2 ,


Y

where Hr,t denotes its minimized energy. The maximum is unique and the minimizing interior
variables are unique. They are smooth in both parameters since they solve nonsingular linear
systems. Equation (5) gives
f (rB , 0) = f (rK , 1) = 0,

Y =

1
bw − aw
∼− .
2N − aw + 2bw − cw
2L

Here and below the equivalence is uniform on the indicated rectangle. For the minimizing
chain at this optimal input, the last boundary equation is
wN −1 (Y − yN −2 ) = bw (1 − Y ) + (cw − 2)Y.
By Lemmas 7 and 8, the two terms on the right, divided by N/L2 , tend to −1/(2p∞ ) and
−1/2, respectively. Since wN −1 ∼ N/2, the final difference is asymptotic to −2κ/L2 .
When differentiating f , the derivatives through all optimized coordinates vanish by
stationarity. Hence
∂t f = (Y − yN −2 )2 ∼ 4κ2 /L4 ,
∂r f = −1 −

N
−2
X

(yi − yi−1 )2 − 12 (Y − yN −2 )2 = −1 + O(1/L2 ).

i=1

The last estimate follows from the flux bound and linearity in the bounded endpoint data.
Integrate first in t at rB , then in r at t = 1. The two changes cancel exactly, giving
rK − rB ∼ 4κ2 /L4 and completing Theorem 2.
Interpretation The same boundary calculation explains why the two comparisons require
different precision. The far endpoint changes the path value through an off diagonal entry of
size N/L2 . Joining the twins changes just one link weight by one. Its effect on the optimized
value is the square of a difference of order 1/L2 .

10 Reproducibility and formal scope
The finite verification in Section 8 is part of the proof of Theorem 1. The proof of Theorem 2
uses only the eventual ordering, which also follows from the uniform argument in Section 7.
The files below accompany the manuscript.

16


Lluis Eriksson

The second distance signless Laplacian eigenvalue

Exact arithmetic Run python verify.py with assertions enabled in the companion directory.
The only external test dependency is pytest. The files graphs.py and bounds.py implement
the two parts of Section 8. The file brackets.txt gives the three lower numerators in order
from n = 6 to 59. Every endpoint is retested by inertia. The file certificate.json records
the census, the rank brackets and candidate counts, the two rounds at each intermediate order,
the bound on the radical and the resulting loss ceiling. No eigenvalue oracle is required. The
tests include an independent elimination from the opposite end of the chain and evaluations of
the original graph forms against the chain identity.
Formal scope The module Kite.lean uses Lean 4.36.0 with only Init. Its central result
Kite.transfer is a strict quadratic comparison on two finite lists over a linearly ordered
commutative ring. The inputs include nonnegative depth gains of positive sum, the pairwise
allowance 3(Di + Dj ) on losses, and positivity of the leading coefficient and completed square
margin for the row comparison. The conclusion compares the ordered sum of losses with
twice the exterior gain. The proof sums the pair estimates, including the diagonal allowance,
and proves strictness. Related declarations prove the scalar ancestor bound, the finite sum
Cauchy inequality, and algebraic identities for cuts, twins, chain elimination and boundary
optimization.
The graph constructions, identification of the lists and their hypotheses, variational
arguments, asymptotic analysis, and finite enumeration are outside this formalization.
The module Audit.lean reports dependencies of all named theorems. They use at most
propositional extensionality, classical choice and quotient soundness. There are no admissions
or external verification axioms.

References
[1] M. Aouchiche and P. Hansen. A signless Laplacian for the distance matrix of a graph. Les Cahiers
du GERAD, report G 2011 78, December 2011.
[2] M. Aouchiche and P. Hansen. On the distance signless Laplacian of a graph. Les Cahiers du GERAD,
report G 2014 69, September 2014. Linear and Multilinear Algebra 64 (2016), 1113 to 1123.
[3] A. Alhevaz, M. Baghipur and H. A. Ganie. On the second largest eigenvalue of the generalized
distance matrix of graphs. Linear Algebra and its Applications 603 (2020), 226 to 241.
[4] C. M. da Silva Jr. and V. Nikiforov. Graph functions maximized on a path. arXiv 1412.8215, 2014.
[5] NIST Digital Library of Mathematical Functions. Section 18.22, Hahn class, recurrence relations
and differences.
[6] B. A. Rather, H. A. Ganie and J. Wang. Distance signless Laplacian spectra of graphs, a survey.
Discrete Applied Mathematics (2026), 41 to 138.
[7] F. Tian, D. Wong and J. Rou. Proof for four conjectures about the distance Laplacian and distance
signless Laplacian eigenvalues of a graph. Linear Algebra and its Applications 471 (2015), 10 to 20.

17
