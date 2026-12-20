# The minimum adjacency spectral gap at every order

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5AMW5MZGZH9M0VBZ/](https://airr.science/papers/ARR-2026-5AMW5MZGZH9M0VBZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5AMW5MZGZH9M0VBZ/ARR-2026-5AMW5MZGZH9M0VBZ-v1.pdf](https://airr.science/papers/ARR-2026-5AMW5MZGZH9M0VBZ/ARR-2026-5AMW5MZGZH9M0VBZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5AMW5MZGZH9M0VBZ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave201
- **AIRR-RATING-1.4 Screening:** 7.83/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265amw5mzgzh9m0vbz.v1](https://n2t.net/ark:/77985/a1arr20265amw5mzgzh9m0vbz.v1)

## How to Cite

> Lluis Eriksson (2026). The minimum adjacency spectral gap at every order. AIRR.SCIENCE, ARR-2026-5AMW5MZGZH9M0VBZ (v1). https://airr.science/papers/ARR-2026-5AMW5MZGZH9M0VBZ/

```bibtex
@article{arr_2026_5amw5mzgzh9m0vbz,
  author  = {Lluis Eriksson},
  title   = {{The minimum adjacency spectral gap at every order}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5AMW5MZGZH9M0VBZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-5AMW5MZGZH9M0VBZ/},
}
```

## Abstract

1pt. We prove Stani\'c's conjecture for all orders. Every connected simple graph minimizing the gap between its first two adjacency eigenvalues consists of two equally large cliques joined by a path. A path comparison bounds the mass of two different eigenvectors on the same side of a cut. It keeps the leading factor of two in the gap and detects a missing edge in either terminal clique. An exact computation uses rooted graphs on at most eight vertices and 153 rational intervals. We also show that as the order increases by one, the optimal clique size stays fixed or increases by one. This holds for every choice in a tie.

## Full Text

AIRR.SCIENCE · ARR-2026-5AMW5MZGZH9M0VBZ v1 [Mathematics] 19 Dec 2026

The minimum adjacency spectral gap
at every order
Lluis Eriksson
Abstract. We prove Stanić’s conjecture for all orders. Every connected simple graph
minimizing the gap between its first two adjacency eigenvalues consists of two equally
large cliques joined by a path. A path comparison bounds the mass of two different
eigenvectors on the same side of a cut. It keeps the leading factor of two in the gap
and detects a missing edge in either terminal clique. An exact computation uses rooted
graphs on at most eight vertices and 153 rational intervals. We also show that as the
order increases by one, the optimal clique size stays fixed or increases by one. This holds
for every choice in a tie.

1 The extremal problem
Write R = λ1 (G), β = λ2 (G) and g(G) = R − β, with the adjacency eigenvalues in
decreasing order, including multiplicities. Write [z]+ = max(z, 0). In DK(r, t) we join
specified vertices of two disjoint copies of Kr by a path with t internal vertices. In
particular DK(2, t) = Pt+4 .
Theorem 1. For every n ≥ 4 the smallest gap among connected simple graphs of order
n is
min g(DK(r, n − 2r)).
2≤r≤⌊n/2⌋

Every minimizer is one of the indicated graphs. For n = 2, 3 the unique minimizer is
Pn = DK(1, n − 2).

The first minimizer with cliques of size five occurs at n = 16.

Stanić [1, Conjecture 2.1] checked orders through ten. Liu, Tait and Wang [2, Theorem
1.1] proved the assertion for all sufficiently large orders. We use their edge deletion
idea but need no unspecified threshold. Cai, Chen and Zhang [3] study the analogous
problem for trees. The decisive estimate here uses the actual signed second eigenvector
together with the Perron vector of the full graph. It avoids an estimate for the third
eigenvalue.
The size rule in Theorem 7 reduces the next order to a comparison of two double
kites given any winner at the current order. Their gaps can be much smaller than the
precision of a direct numerical eigensolver. Section 2 bounds their reciprocals without
subtracting nearby eigenvalues.


Lluis Eriksson

The minimum adjacency spectral gap

2 Comparisons with a double kite
Use M = 1/g and Mr (n) = 1/g(DK(r, n − 2r)). For r ≥ 3 set
√
r − 2 + r2 − 4
, qr = 1/sr , ρr = sr + qr = r − 1 + δr ,
sr =
2

δr =

qr
.
sr + 1

In this section put s = sr , q = qr , D = 1 − q 2 and t = n − 2r.
Lemma 2. The gap decreases strictly with t for fixed r ≥ 2. For r ≥ 3 and t ≥ 1 put
(

r−1
Cr (t) = 1 +
(1 + δr + q t )2
Then

)

1 − q 2t+2
.
2D

r−1
st
1+
Cr (t)s ≤ Mr (n) ≤
+ Jr (t) ,
2D
(1 + [δr − q t ]+ )2
(

)

t

(1)

where J3 (t) = t/2, and for r ≥ 4 use Jr (1) = 2/(r − 1)2 and Jr (t) = 1/((r − 3)(r − 2))
for t ≥ 2. Also Mr (2r) ≤ r.
Proof. For r = 2 use g(Pn ) = 4 sin(3u) sin u with u = π/(2n + 2). For r ≥ 3 we recall
the path calculation in [1, 2]. For z > 2, write z = v + v −1 with 0 < v < 1. Set
F (z) = z −

r−1
,
z−r+2

h± (z) = v ±

(1 − v 2 )v t
.
1 ± v t+1

The top two roots satisfy F (R) = h+ (R), F (β) = h− (β). Indeed, normalizing the
attachment entries to 1, ±1, each other entry of the first clique is 1/(z − r + 2). The path
t+1−i
recurrence gives (v i ±v
)/(1±v t+1 ) at distance i. For t ≥ 1, h± = bT± (zI −A(Pt ))−1 b±
√
with b± = (e1 ± et )/ 2. Thus h± are nonincreasing and nonnegative on [2, ∞). Both
roots are at least r − 1, with the continuous values at two understood. Deleting the
attachments puts the remaining spectrum below r − 1, so interlacing identifies the
roots. For t = 0 use h± = ±1 on z > r − 2, obtaining roots on either side of r − 1
and R − (r − 1) ≥ 1/r since F ′ ≤ r above r − 1. Increasing t decreases h+ strictly and
increases h− strictly at fixed z > 2, also from t = 0. At two h− increases from zero for
t = 1 to a positive value. This proves monotonicity.
Return to t ≥ 1. Since F (ρr ) = q, the roots straddle ρr . Each lies within q t of it, by
(F − h± )′ ≥ 1 and D ≤ 1 − q t+1 . On the two intervals between the roots and ρr , the
derivatives are thus bounded below by 1 + (r − 1)/(1 + δr + q t )2 . For the upper bound
on F ′ use z ≥ max(r − 1, ρr − q t ). The contribution −h′± is the squared norm of the
resolvent applied to b± . It is at most t/2 by entrywise
comparison with the plus case at
√
two, where the resulting vector is constant 1/ 2. For r ≥ 4 and t ≥ 2 it is also at most
h+ (r − 1)/(r − 3) ≤ 1/((r − 2)(r − 3)) by the spectral theorem and comparison with
t = 2. For t = 1 use 2/z 2 ≤ 2/(r − 1)2 .
The sum of the two residuals at ρr is 2Dq t /(1 − q 2t+2 ). The mean value theorem now
gives (1).

2


Lluis Eriksson

The minimum adjacency spectral gap

3 Two connected sides
We argue by induction in Theorem 1. The cases n = 2, 3 are immediate. Fix a minimizing
graph of order n ≥ 4. Let x > 0 be a Perron vector and choose a β eigenvector y with
the fewest nonzero coordinates. It has both signs by orthogonality.
Lemma 3. The positive and negative supports of y are connected. They are joined by a
single bridge, or by two edges through a single zero vertex. Together with this possible
vertex they exhaust the graph.
Proof. Following [2, Lemma 4.2], write y = y+ − y− with disjoint nonnegative parts. On
T
their span the matrix of the form A − βI in that basis has every entry c = y+
Ay− ≥ 0.
Deleting an edge with endpoint product at most zero reduces the off diagonal entries by
some d ∈ [0, c], leaving a positive semidefinite form. If connectivity survived, the second
eigenvalue could only increase and the first would strictly decrease. Thus every such
edge is a bridge.
Restrict y to the separate connected components of its two signs, obtaining vectors
∑
yi extended by zero. For z = ai yi ,
z T (A − βI)z = −

∑

(ai − aj )2 yiT Ayj ≥ 0.

i<j

With three or more components one could use just two to form a nonzero z ⊥ x.
Equality would hold, giving a β eigenvector of smaller support. This avoids any
simplicity assumption on β.
A zero vertex incident with the support must meet both signs by its eigenvector
equation. The bridge condition permits only one connection between the signs, with
one neighbor on each side in the zero case. Any further zeros form trees attached there.
Deleting a zero leaf preserves the eigenvalue β and its signed eigenvector, hence the new
second eigenvalue is at least β. The gap strictly decreases. By induction the previous
order has a double kite minimizer, whose path can be lengthened to decrease its gap
again by Lemma 2. This contradicts minimality at order n.
Call the two induced sides H1 , H2 , rooted where the connection meets them. Write
hi = |Hi |, and put χ = 0 for an edge and χ = 1 for a central vertex. Then h1 +h2 +χ = n.
On one side put u = |y|. Denote by X, U the root values of x, u, and by P, V the values
of x, |y| at the external neighbor. Thus
AH x = Rx − P e,

AH u = βu + V e,

where e selects the root and x here denotes the restriction. In particular β ≤ λ1 (H) < R.
Symmetry gives the key identity
g⟨x, u⟩ = W,

W = P U + XV.

(2)

The same W > 0 occurs on both sides. For a central vertex its two neighbors have equal
U and V = 0.

3


Lluis Eriksson

The minimum adjacency spectral gap

4 The cost of the last vertices
Fix s > 1 with T = s + 1/s ≥ R. Set q = 1/s, D = 1 − q 2 . For a side of order h choose
1 ≤ j < h and put m = h − j. If some vertex is at distance at least m from the root,
choose the first m vertices of a shortest path to it. Call these the prefix and the other j
vertices the remainder. We will use a number b > 0 such that the remainder has spectral
radius at most β − b. If all vertices are closer than m, no spectral hypothesis is needed.
Lemma 4. Put a = [X − qP ]+ (U + qV )/W . In either case
D2 M ≤ as2m Bj (b) + Eh (b),
q2
+ max{jq 2 , q/b},
Bj (b) =
D

(3)
Eh (b) = hq(1 + q 2 ) +

(1 + q 2 )2
.
2b

Proof. Along a shortest path use sequences Fi , Gi satisfying Li+1 = T Li − Li−1 with
initial pairs (F−1 , F0 ) = (P, X) and (G−1 , G0 ) = (−V, U ). They bound the corresponding
coordinates from above. Indeed, each actual recurrence has an additional subtracted
nonnegative term, and an error at one step propagates with nonnegative multipliers
(si+1 − s−i−1 )/(s − s−1 ) for i ≥ 0. Explicitly,
DFi = (X − qP )si + q(P − qX)s−i ,

DGi = (U + qV )si − q(V + qU )s−i .

Since P ≤ RX ≤ T X, we have P (U + qV ) ≤ (1 + q 2 )W . Thus whenever the two terms
bound nonnegative coordinates,
D2 Fi Gl /W ≤ asi+l + q(1 + q 2 )sl−i .

(4)

If every distance is at most m − 1, the ordered distances starting with index zero
satisfy di ≤ min(i, m − 1) by connectivity. Summing (4) at equal indices gives (3), since
∑ 2di
s ≤ s2m (q 2 /D + jq 2 ).
Suppose now that the prefix exists. Let L = T I − A(Pm ), which is positive definite.
Let z stand for the prefix values of either x or u, w for its remaining values, Z for
the matching comparison sequence on the prefix and p for P or −V . Write C for
the incidence matrix across the cut, with prefix rows. The prefix is induced. Hence
Lz ≥ Cw + pe0 , while LZ = pe0 + Zm em−1 . The term Zm is nonnegative because the
path continues. The remainder equation and the spectral hypothesis give
b∥w∥2 ≤ z T Cw ≤ z T Lz − pz0 ≤ Z T LZ − pZ0 = Zm−1 Zm .
The last inequality follows by expanding the difference as 2(Z −z)T Lz +(Z −z)T L(Z −z).
The coordinate at zero of Z − z vanishes, even when p < 0. This also covers a prefix of
one vertex.
By Cauchy’s inequality the remainder contributes to ⟨x, u⟩ at most
√
Fm−1 Fm Gm−1 Gm
Fm−1 Gm + Fm Gm−1
≤
.
b
2b
Apply (4) to the two products, then sum the prefix terms with i = l from zero through
m − 1. This gives exactly (3) by (2).

4


Lluis Eriksson

The minimum adjacency spectral gap

5 Combining the two sides
Proposition 5. For choices (ji , bi ) allowed by Lemma 4, write b∗ = min(b1 , b2 ). Then
sn−j1 −j2 √
En (b∗ )
M≤
Bj1 (b1 )Bj2 (b2 ) +
.
(5)
2D
D2
√
Proof. It suffices to show a1 a2 ≤ sχ D/2. Indeed, after subtracting the common error
bound from (3), take the geometric mean of the two upper bounds if the difference
is positive. We may assume both ai > 0. In the edge case the two initial pairs are
interchanged from one side to the other. The identity
(X − qP )(V + qU ) + (P − qX)(U + qV ) = DW
gives the claim by the arithmetic and geometric mean inequality. At a central vertex
P is common, ai = Xi /P − q, and X1 + X2 = RP . Thus their average is at most
T /2 − q = sD/2.
Recognizing a clique. Fix an integer k ≥ 2 with β > k − 1, so hi ≥ k + 1. We
can always take j = k and b ≤ β − k + 1 on either side. A side is called standard for
r = k + 1 if it consists of Kr with a path from its attachment vertex to the root, possibly
of length zero. If both sides are standard for r, the graph is a double kite.
Lemma 6. Suppose R(R − k) < 2/(k + 1) and put
cr =

r−3+

√

(r + 1)2 − 8
2

,

r = k + 1.

If β > cr , every side which is not standard for r permits j = r with any 0 < b ≤ β − cr .
Proof. A noncomplete graph on r vertices has radius at most cr , the radius of Kr with
one edge removed, obtained by grouping the endpoints of that edge together. Thus
hi = r forces a clique. For hi > r use the prefix rule. In the short distance case we are
done. Otherwise the last prefix vertex has a neighbor in the remainder.
If the remainder is a clique, two or more edges from it to its complement in the full
graph are impossible. Indeed, keep just the clique and these edges. Use value one on
the clique and dv /R at each external vertex with dv contacts. Testing A − RI gives
∑
0 ≥ r(k − R) + v d2v /R, contrary to the hypothesis. Thus the only contact is from
the last prefix vertex. The side is standard since the prefix is induced. This proves the
lemma.
Why use two remainder sizes? The choice j = k can be poor when β is close to k.
The larger remainder shortens the exponential by a factor s on one side. The missing
edge keeps the new denominator positive. Only one side has to improve because the
geometric mean in (5) retains both side estimates. If R < k, the larger clique cannot
occur even on one side.

5


Lluis Eriksson

The minimum adjacency spectral gap

6 An exact cover for bounded radii
Assume n ≥ 12. We give the certificate for 7/4 ≤ R ≤ 1901/100. The lower endpoint
follows from R ≥ 2(n − 1)/n. Assume throughout that the minimizer is not a double
kite. The following instructions specify the finite inequalities including all rounding
directions.
One interval. Use a row (L, H, k, e, r, m) of the accompanying file bands.txt, where
L ≤ R ≤ H. Choose s ≥ 7/5 with s + 1/s ≥ H. Let Ki (n) denote the lower comparison
in (1), rounded down as specified below. Since M ≥ K4 (n), we have
β ≥ L − 1/K4 (n),

n ≥ 2(⌈β⌉ + 1).

Start with 12 in the first bound, improve the order bound once and use it in the
first bound again to check β > k − 1. Consequently n ≥ N = max(12, 2k + 2). Set
y = L − 1/K4 (N ), b = y − k + 1 > 0, B = Bk (b) and d = b. The unrefined rows (e = 0)
give directly
M ≤ U (n) = Bsn−2k /(2D) + En (d)/D2 .
(6)
For e = 1 we check H(H − k) < 2/(k + 1) and put b′ = y − ck+1 > 0, using an upper
bound on ck+1 . Check B ′ = q 2 Bk+1 (b′ ) < B. Lemma 6 permits this improvement on at
′
least one side. If H < k, neither side contains Kk+1 . Thus
√ in (6) replace d by min(b, b )
′
and B by B when H < k, or by an upper bound on BB ′ otherwise. This is where
recognition of an entire end, including the position of its unique attachment, enters the
proof.
Two comparisons suffice for the infinite tail. Let n0 = max(12, 2k + 8). At each
N ≤ n < n0 check U (n) < maxi Ki (n) for 3 ≤ i ≤ 6 with 2i < n. For n ≥ n0 , the affine
error in (6) grows by a factor at most 1 + 1/n ≤ s per step. Hence U (n) ≤ Asn−n0 with
A = U (n0 ). Let vi denote the rounded lower value of si , and c(i, t) the rounded lower
value of Ci (t). Use Ki (n) = c(i, n − 2i)vin−2i . Check
m ≥ n0 ,

m > 2r,

vr ≥ s,

Asm−n0 < Kr (m).

This suffices for n ≥ m since c(r, t) is nondecreasing. If m > n0 , check also, for
i = r − 1 ≥ 3,
n0 > 2i,

vi ≤ s,

Asm−1−n0 < c(i, n0 − 2i)vim−1−2i .

This suffices backwards through n0 . All comparisons contradict M ≥ Mi (n) for the
respective competitor.

6


Lluis Eriksson

The minimum adjacency spectral gap

Rounding and reproducibility. Use a grid of step 1/109 for rounding. In bands.py,
round square roots up by taking the√grid floor plus one step. Choose s as the larger
of 7/5 and the grid ceiling of (H + max(0, H 2 − 4))/2, using this upper root. Use
√
the same upper root convention in ck+1 and BB ′ . For vi take the grid floor of si . In
Ci (t) replace qi by 1/vi except in the denominator 2D, where we use 1/(vi + 10−9 ). Use
δi = 1/(vi (vi +1)) as an upper bound and round the final coefficient down. Integer square
root after multiplying the radicand by 1018 and taking its floor gives every required root
floor.
Ordinary rows
119
Individual early orders 864

Refined rows
Largest switch m

34
150

Rows meet exactly, from 7/4 to 1901/100. The first row is (7/4, 3663/1600, 2, 0, 4, 12).
The file can also be regenerated by bisecting failing intervals. Only the inequalities and
coverage matter for verification.

7 The remaining radii
Define ak by ak (ak − k + 1) = 2/k, taking the positive root. The sequence increases
since k − 1 < ak < k for k ≥ 3. We have a20 < 1901/100. Suppose ak ≤ R < ak+1 with
k ≥ 20, and now choose s + 1/s = R, s > 1. Write Sk + 1/Sk = ak , Sk > 1. In particular
k − 2 < s < k. We give elementary bounds with room for rounding.
A benchmark at the lower endpoint. For r ≥ 20 and t ≥ 1, (1) gives
2Mr (2r + t) ≥ (r − 4)str ,

2Mr (2r + t) ≥ (r − 6/r)str

(t ≥ 2).

(7)

Indeed, 1/(1 + x)2 ≥ 1 − 2x and (1 − qr2t+2 )/(1 − qr2 ) ≥ 1. Use qr < 1/(r − 2) and
δr < 1/(r − 2)2 . We claim that for n = 2r + t
2M > 53 rSrt

(r ≥ 20, t ≥ 1).

(8)

To see this, sr < Sr since ρr (ρr − r + 1) = ρr /(sr (sr + 1)) < 2/r. For the last inequality,
sr > r − 2 and ρr < r suffice. Also ar − (r − 1) < 2/(r(r − 1)). Since the derivative of
z + 1/z on z ≥ r − 2 is at least 1 − (r − 2)−2 ,
Sr /sr ≤ 1 + 3/r3 .
For t ≤ r2 the power of this ratio is at most exp(3/r) ≤ (1 − 3/r)−1 . Now use the
first bound of (7). For t > r2 , switch to clique size r + 1. We have Sr < r − 1 and
sr+1 > r − 1/(r − 1), whence
2

(sr+1 /Sr )t−2 ≥ (1 + 9/(10r))r −2 ≥ exp(4r/5) > r2 .
Here log(1 + x) ≥ x/(1 + x), and even the fourth power term of the exponential series
suffices at the last step. As Sr < r, (7) proves (8).

7


Lluis Eriksson

The minimum adjacency spectral gap

Controlling the error. We have g < 1 by comparison with the path. Since β > k − 2,
n ≥ 2k. By Lemma 2, C4 (1) > 1 and s4 > 2, so M ≥ 2n−8 and g ≤ k −6 for n ≥ 2k,
k ≥ 20. The last assertion starts at 232 > 206 and successive increments of k increase
the left side by a factor four at n = 2k. Now β > k − 1, so t = n − 2k ≥ 2. Put
b = R − k + 1 − k −6 ≥ 199/(100k 2 ) using ak − k + 1 = 2/(kak ) > 2/k 2 . All margins
used below are at least 1/k 2 . Then En (b∗ )/D2 ≤ n + 2k 2 ≤ M/k 2 , since 2n−8 ≥ k 6 2n−2k .
Thus in (5) we may omit the error and replace 1/D by 1 + 4/k 2 , as D ≥ 1 − (k − 2)−2 .
The central part of the interval. If R ≤ k − 1/k, use j1 = j2 = k and margin b.
We obtain
(

t

2M ≤ s H(s),

{

k
1
1
+ max 2 , 2
H(s) = (1 + 4/k ) 2
s −1
s s − (k − 1 + k −6 )s + 1

})

2

.

(9)
The right side is logarithmically convex in log s. For the final reciprocal this follows by
differentiating twice, since c(s2 + 1) > 4s for c = k − 1 + k −6 . The first reciprocal has
the same property by its geometric series. Sums and maxima preserve it. Thus we need
only compare at the two endpoints, at the same n.
At Sk we have H(Sk ) < 3k/5 by
101
H(Sk ) ≤
100

(

)

100k 2
1
+
.
(k − 2)2 − 1 199(k − 2)

Thus Skt H(Sk ) < 2M by (8). At the other endpoint write u + 1/u = k − 1/k, u > 1.
Then
(
)
2
11
u2 H(u) ≤ (1 + 4/k 2 ) 1 + 2 + k +
< k + 3,
k
10
using (1 − 1/k − k −6 )−1 ≤ 1 + 11/(10k).
For t ≤ 4k, sk /u ≥ 1 − (1 + 1/(k − 2))/k, so (sk /u)t ≥ exp(−9/2) > 1/100 by
log(1 − x) ≥ −x/(1 − x). Hence (7) beats ut H(u) since (k − 6/k)/100 > (k + 3)/(k − 2)2 .
For t ≥ 4k we have sk+1 − u ≥ 1/k by comparing their images under z + 1/z. Thus
(k + 1 − 6/(k + 1))(sk+1 /u)t−2 ≥ (k + 1 − 6/(k + 1))(1 + (4k − 2)/k 2 ) > k + 3.
Use (7) for r = k + 1. Both endpoint values of the right side of (9) are strictly below
2M , as required.
Near the next clique size. Suppose k − 1/k < R < ak+1 . Since k − ck+1 ≥ 2/(k + 2),
the margin b′ = R − k −6 − ck+1 exceeds 3/(4k). If the graph is not a double kite,
Lemma 6 gives j = k + 1 with margin b′ on one side, while j = k with margin b still
works on the other. In particular t ≥ 3. Using s > k − 2 in the two weights gives
Bk (b) ≤ 2/k and Bk+1 (b′ ) ≤ 2. Thus
2s
t−2
2M ≤ (1 + 4/k 2 ) √ st−2 < 35 (k + 1)Sk+1
.
k
This contradicts (8) with r = k + 1, completing the induction step for all n ≥ 12.

8


Lluis Eriksson

The minimum adjacency spectral gap

8 The small orders
It remains to supply the induction steps for 4 ≤ n ≤ 11. We give a separate exact
check, including the orders previously reported in [1]. For each order take the trial
size r in Table 1 and write G for the strict trial gap ceiling. Check the trial first.
Then R ≥ 2(n − 1)/n and β > 2(n − 1)/n − G. In Lemma 3 list all sizes h ≤ j with
h + j + χ = n and h ≥ 1 + ⌈2(n − 1)/n − G⌉. The side radii lie in [β, R), differ by less
than G, and are below h − 1 + G. A side of order l therefore has at most ⌊l(h − 1 + G)/2⌋
edges by its average degree.
Table 1: Exact small cases. Gap columns are in millionths. The final column is a lower
bound for all retained competing polynomials.
n r
106 G pairs trial pairs other polynomials lower bound
4
5
6
7
8
9
10
11

2 1010000
2 740000
2 560000
3 350000
3 190000
3 110000
4
64000
4
24000

1
3
4
18
39
95
351
919

1
2
1
2
2
2
1
2

0
1
3
12
33
87
336
888

none
1082392
682162
433545
316693
170497
64385
33943

Generate connected graphs by adding a vertex with any nonempty neighbor set. Every
connected graph admits this ordering by growing a spanning tree. At an intermediate
stage retain the maximum of the edge caps for all target sizes at least the current size.
Relabeling by degree and neighbor degrees merely permits merging identical adjacency
arrays. For orders two through eight the final edge caps are 1, 3, 6, 10, 12, 10, 8.
Root at every vertex and retain triples (P, Q, d), the characteristic polynomials
of the graph and its root deletion, together with the clique size if standard, or zero
otherwise. To compute d, peel a leaf root and reroot at its neighbor while the size
exceeds two. Test the final graph for completeness. The triple counts in increasing order
are 1, 3, 11, 58, 399, 1814, 631. Combine unordered pairs of triples of equal order and all
pairs of distinct prescribed orders. The characteristic polynomial is respectively
P1 P2 − Q1 Q2 ,

zP1 P2 − Q1 P2 − P1 Q2

for an edge or a central vertex, by expansion at the connection. The radius filters use
ceilings on the millionth grid, discarding a pair only if a ceiling exceeds h − 1 + G or
their difference in absolute value exceeds G. Both thresholds are grid points. Only
d1 = d2 = r is counted as a trial pair.
For a real rooted polynomial P , the sign variations in P (z + a), ignoring zeros, count
the roots strictly above a. Indeed Descartes’ bounds for positive and negative roots sum
to at most the degree after removing factors of z, so both are exact. Bisecting for the
first two root ceilings gives the trial and competitor bounds by adding or subtracting
one grid unit from their difference. This proves every remaining step of Theorem 1. In
particular the close contest at order ten is resolved by integers.

9


Lluis Eriksson

The minimum adjacency spectral gap

9 How the optimal clique size changes
Theorem 7. Represent a path by r = 2 for n ≥ 4. For each minimizing size r at n,
every minimizing size at n + 1 belongs to {r, r + 1}. Through order 160 the minimizing
size is unique and the first orders at which each size occurs are as follows.
r
n

2
4

3
7

4
10

5
16

6
23

7
30

8
38

9
46

10
54

11
62

r 12 13 14 15 16 17 18 19 20 21
n 71 80 89 98 107 117 126 136 146 156
Beyond this range there can be at most two minimizing sizes, necessarily consecutive. A
given pair can tie at most once.
Proof. For 12 ≤ n ≤ 160 use the lower bound of (1) for the displayed winner and
the upper bound for every competitor. For the path use M2 (n) ≤ (n + 1)2 /12 from
sin x ≥ 2x/π on [0, π/2]. Use Mr (2r) ≤ r. All 6072 comparisons are strict. For the
upper coefficient use 1/vr for q and 1/((vr + 10−9 )(vr + 10−9 + 1)) for δr . Round the
coefficient up and use vr + 10−9 for the exponential base. In both coefficient bounds one
may replace t in powers of q by min(t, 10), keeping Jr (t) unchanged. These are precisely
the rational tests of stairs.py.
For n ≥ 160, sizes below 20 lose to size 20. The same inequalities at 160 verify this
directly, and the lower comparison then grows by a factor at least v20 per step. For
4 ≤ r ≤ 19 the upper comparison grows by at most v19 + 10−9 < v20 . For r = 3 its linear
factor increases by a ratio at most 1 + 1/(n − 6) and its base is below two. The path
bound also grows more slowly. Sizes r ≥ 20 with t ≤ 3 cannot win, since their inverse
gaps are at most n4 by Lemma 2, below 2n−8 .
For r ≥ 20 and t ≥ 2 write L(x) = log sx , extending the formula to real x ≥ 20. By
(7) and (1),
log(2Mr (n)) = fn (r)+ϵn,r ,

fn (x) = (n−2x)L(x)+log x,

−7/r2 ≤ ϵn,r ≤ 2/r2 . (10)

Here L is the logarithm of the growth rate along the path. In particular the
approximate crossing of consecutive sizes has an explicit location. Define
Tr = 2r +

2L(r + 1) − log(1 + 1/r)
.
L(r + 1) − L(r)

For r ≥ 20, n ≥ 2r+4, the larger size wins this pairwise comparison if n > Tr +9(r+1)/r2 ,
and the smaller wins if n < Tr − 9(r + 1)/r2 . We justify this with the error bound below.

10


Lluis Eriksson

The minimum adjacency spectral gap

For (10), the lower error is at least log(1 − 6/r2 ). The upper error is at most
1/(r(r − 3)(r − 2)) + 1/((r − 2)2 − 1). Since x = 1 + sx + 1/(sx + 1), L′ is decreasing
and 1/x < L′ (x) < 1/(x − 2). Thus fn′′ (x) ≤ −4/x for x ≤ n/2.
Let Dn (r) = log(Mr+1 (n)/Mr (n)) whenever both sizes are in the range of (10). The
error in replacing it by fn (r + 1) − fn (r) is at most 9/r2 . Since this first difference equals
(n − Tr )(L(r + 1) − L(r)), the claim about Tr follows. Integrating the derivative bounds
gives, whenever the indicated differences are defined,
Dn (r + 1) − Dn (r) ≤ −4/(r + 2) + 18/r2 < 0,
Dn+1 (r) − Dn (r) ≥ 1/(r + 1) − 18/r2 > 0,
Dn+1 (r + 1) − Dn (r) ≤ −4/(r + 2) + 1/(r − 1) + 18/r2 < 0.
For the last line use the second difference of fn followed by L(r + 2) − L(r + 1). The
first inequality gives strict concavity on the integer range. If r wins, the second rules
out a decrease in size, using Dn (r − 1) ≥ 0 when r > 20. The third rules out a jump
past r + 1 since Dn (r) ≤ 0. These comparisons are available even at the right boundary
since a winner has t ≥ 4. The second inequality also rules out a second tie of the same
pair. In particular every size is eventually visited. Otherwise the winning sizes would be
bounded, but any fixed size eventually loses to the next by (1) and sr+1 > sr .
Scope of the computation. The certificate is finite. The graph generation and
polynomial assembly use integer arithmetic. A separate Lean kernel check verifies the
sign tests for the supplied polynomials and the inequalities in the interval cover with
independent rounding. It does not formalize enumeration completeness, the spectral
arguments, the unbounded radius estimates or the additional size rule. The last rule
leaves open whether a tie ever occurs beyond order 160.

References
[1] Z. Stanić. Graphs with small spectral gap. Electronic Journal of Linear Algebra 26 (2013),
417 to 432.
[2] L. Liu, M. Tait and Y. Wang. Connected graphs with minimum adjacency spectral gap.
arXiv 2609.37774 (2026).
[3] D. Cai, Z. Chen and X. D. Zhang. A finite threshold for the double comet conjecture. arXiv
2610.02913 (2026).

11
