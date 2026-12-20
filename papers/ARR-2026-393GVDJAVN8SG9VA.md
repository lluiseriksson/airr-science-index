# Minimum graph energy at fixed order and size

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-393GVDJAVN8SG9VA/](https://airr.science/papers/ARR-2026-393GVDJAVN8SG9VA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-393GVDJAVN8SG9VA/ARR-2026-393GVDJAVN8SG9VA-v1.pdf](https://airr.science/papers/ARR-2026-393GVDJAVN8SG9VA/ARR-2026-393GVDJAVN8SG9VA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-393GVDJAVN8SG9VA` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave191
- **AIRR-RATING-1.4 Screening:** 8.10/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026393gvdjavn8sg9va.v1](https://n2t.net/ark:/77985/a1arr2026393gvdjavn8sg9va.v1)

## How to Cite

> Lluis Eriksson (2026). Minimum graph energy at fixed order and size. AIRR.SCIENCE, ARR-2026-393GVDJAVN8SG9VA (v1). https://airr.science/papers/ARR-2026-393GVDJAVN8SG9VA/

```bibtex
@article{arr_2026_393gvdjavn8sg9va,
  author  = {Lluis Eriksson},
  title   = {{Minimum graph energy at fixed order and size}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-393GVDJAVN8SG9VA (v1)},
  url     = {https://airr.science/papers/ARR-2026-393GVDJAVN8SG9VA/},
}
```

## Abstract

We determine the unique connected graph of minimum adjacency energy on n 6 vertices with n 1 m 2n 4 edges. The two graph families S and B proposed by Caporossi, Cvetković, Gutman and Hansen suffice, but their proposed transition fails even at infinitely many odd orders. The first size at which B wins is asymptotic to 1.45737 times the order. The proof combines a spectral inequality involving the third and fourth characteristic coefficients with a bound on the number of triangles created by moving edges. A descent rules out ties.

## Full Text

AIRR.SCIENCE · ARR-2026-393GVDJAVN8SG9VA v1 [Mathematics] 18 Dec 2026

SPECTRAL GRAPH THEORY

Minimum graph energy at fixed order and size
Lluis Eriksson
Abstract. We determine the unique connected graph of minimum adjacency energy on
n ≥ 6 vertices with n − 1 ≤ m ≤ 2n − 4 edges. The two graph families S and B proposed by
Caporossi, Cvetković, Gutman and Hansen suffice, but their proposed transition fails even
at infinitely many odd orders. The first size at which B wins is asymptotic to 1.45737 . . .
times the order. The proof combines a spectral inequality involving the third and fourth
characteristic coefficients with a bound on the number of triangles created by moving edges.
A descent rules out ties.

1 The minimizer
Let A be the adjacency matrix of a finite simple undirected graph G and let E(G) = i |λi |,
where the λi are its eigenvalues. Throughout, G is connected, with order n and size m as
in the abstract. Put r = m − n + 1. To form S, start with a star and add r edges among
its leaves, all incident to one chosen leaf. For r ≥ 1, the bipartite graph B has two vertices
in one part and n − 2 in the other. These two vertices have degrees n − 2 and r + 1.
P

S

B

The two candidates at n = 9, m = 11. The edge between the upper vertices in S becomes one more
edge to the lower part in B.

Theorem 1. For r = 0 the star uniquely minimizes E. For 1 ≤ r ≤ n − 3, set
d = r(n − 2 − r),

f = (r + 1)(n − 3 − r),

p

b = m + 2 f,

k = f − d = n − 3 − 2r.

The unique minimizer up to isomorphism is S if kb > r2 and B if kb < r2 . Equality is
p
impossible. The minimum energy is 2 min{y, b}, where y is the unique root on [m, ∞) of
y (y − m)2 − 4d = 4r2 .
(

)

For r ≥ 1 the unique minimizers within the nonbipartite and bipartite classes are S and B,
respectively.

1


Lluis Eriksson

Minimum graph energy at fixed order and size

2 Where the conjectured cutoff fails
Caporossi, Cvetković, Gutman and Hansen [1] proposed the two graph families above.
We address the conjecture as recorded by Li, Zhang and Wang [3, Conjecture 1] and Ma,
Bai and Ji [5, Conjecture 1.1]. The proposal selects S up to m = n + [(n − 7)/2] and B
thereafter. There is a rounding issue at even orders. Lemma 1.9 of [5], attributed there to
Zhang and Kan [8], asserts the strict comparison in favor of S for m ≤ 3n/2 − 3. This is the
ceiling interpretation, made explicit in the preprint [4]. At odd orders both interpretations
coincide.
An odd order example. Take n = 29 and m = 40. Here r = 12, d = 180, f = 182, k = 2.
Both versions choose S. Yet
√
kb = 80 + 4 182 < 136 < 144 = r2 .
Thus E(B) < E(S). The entire comparison uses two quartics. With their common factor
λ25 suppressed, the characteristic polynomials are
λ4 − 40λ2 − 24λ + 180,

λ4 − 40λ2 + 182.

We derive these polynomials and the comparison in Sections 3, 5 and 6. The example
contradicts the first range of Lemma 1.9 in [5]. It lies outside the tetracyclic result of that
paper. In fact, the same reversal holds for n = 2r + 5 and m = 3r + 4 for every r ≥ 12.
An even order example. At (n, m) = (16, 21) one has (r, d, f, k) = (6, 48, 49, 1). Now
b = 35 < 36 = r2 and B wins at the very endpoint of the first range of that lemma. Both
candidates in each example are also quasi trees in the sense that deletion of one vertex
gives a tree. Delete the leaf supporting the extra edges in S, or the upper vertex of smaller
degree in B. Hence restricting to this class cannot restore that comparison.
Prior work. Li, Zhang and Wang [3, Theorem 1 and Corollary 1] proved the bipartite
minimum and its value. Zhang and Kan [8] studied small excess and quasi trees. Ma, Bai
and Ji [5, Theorems 1.6 to 1.8] revisited the bicyclic and tricyclic cases and treated the
tetracyclic case. We give a uniform argument for all r, including a proof of the known
bipartite result. The remaining substantive comparison is with arbitrary nonbipartite
graphs, which may contain disjoint odd cycles.
Why the answer changes.
The difference k of the fourth coefficients favors S when
positive. But S also has r triangles. Their contribution to the comparison is r2 /b, of order
n near the proposed cutoff. This changes the leading constant. Section 8 computes the
resulting transition and the first failures.

2


Lluis Eriksson

Minimum graph energy at fixed order and size

3 A spectral inequality
Let T count triangles, C count unoriented cycles of length four, and M count unordered
pairs of disjoint edges. Cycles may have chords. Put
D = M − 2C,

x = (E(G)/2)2 ,

FD,T (X) = X (X − m)2 − 4D − 4T 2 .
(

)

The first terms of det(λI − A) are
λn − mλn−2 − 2T λn−3 + Dλn−4 .
Indeed a transposition contributes once per edge, a cycle of length three or four contributes
twice with negative sign, and two disjoint transpositions contribute once with positive sign.
Lemma 2. One has x ≥ m and FD,T (x) ≥ 0. The latter inequality is an equality precisely
when there are at most two eigenvalues of each strict sign, counted with multiplicity.
Proof. List the positive eigenvalues and, separately, the absolute values of the negative
√
eigenvalues. Their common sum is s = x since the trace vanishes. Denote the elementary
symmetric sums of degrees two, three and four by p, u, a in the first list and q, v, c in the
second. Multiplying the two characteristic factors gives
m = s2 − p − q,

2T = s(q − p) + u − v,

D = pq − s(u + v) + a + c.

In particular x ≥ m. In s2 (p + q)2 − (2T )2 , the terms free of u, v combine to 4s2 pq.
Subtracting 4s2 D and collecting the remaining terms gives
FD,T (x) = s2 (su − 4a) + (sv − 4c)
(

)

+ (s3 − u − v)(u + v) + 4uv
+ 2s (s2 − q + p)u + (s2 + q − p)v .
(

)

For either list, jej ≤ sej−1 by counting products with distinct indices in the expansion on
the right. Thus 4a ≤ su, 4c ≤ sv, and 3(u + v) ≤ s(p + q) ≤ s3 . All terms are nonnegative.
The coefficients of u, v in the last line are strictly positive since s2 − p − q = m > 0. Hence
equality requires u = v = 0, which also suffices.
Comparing with a root.
one has

If z ≥ m and FD,T (z) ≥ 0, then (z − m)2 ≥ 4D. For w > z

FD,T (w) − FD,T (z) = (w − z) (z − m)2 − 4D + w(w + z − 2m) > 0.
(

)

Consequently any root on [m, ∞) is unique and is a lower bound for every z in this interval
with nonnegative value. Strict positivity gives a strict bound.

3


Lluis Eriksson

Minimum graph energy at fixed order and size

4 Two counting arguments
The first bound is due to Hibi, Mori and Ohsugi [2, Proposition 1.1 and Theorem 1.2]. We
give a linear algebra proof to cover both cases.
Lemma 3. One has C ≤ r+1
for bipartite graphs and C ≤ 2r for nonbipartite graphs.
2
(

)

( )

Proof. Let U be the kernel over R of the unsigned vertex by edge incidence matrix. The
left kernel consists of vertex labels summing to zero on every edge. By connectivity its
dimension is one in the bipartite case and zero otherwise. Thus dim U is r or r − 1,
respectively.
For each quadrangle Q, let vQ alternate 1, −1 on its four edges and vanish elsewhere. It
T lie in a space of dimension dim U (dim U +1)/2,
belongs to U . The symmetric matrices vQ vQ
by choosing an orthonormal basis starting with one for U .
They are linearly independent. In a vanishing combination, inspect the entry for two
disjoint edges. It sums the coefficients of cycles containing those edges, since the signs
alternate around each cycle and agree on opposite edges. There are at most two such
cycles. If there are two, their union is a complete graph on those four vertices. For that
set of vertices the three disjoint edge pairs give the three pairwise sums of the three cycle
coefficients. Their vanishing forces all three coefficients to vanish. In the single cycle case
its coefficient vanishes directly.
Lemma 4. Write W = M − r(n − 3). For every connected graph in our range,
W ≥ n − 1 − ∆(G),

T + W ≥ r.

If W = 0 and T = r, then G is S.
Proof. Choose a vertex u of maximum degree. Until it is universal choose a neighbor v
with a neighbor at distance two from u, possible by connectivity. Let A and B ′ be the
exclusive neighbors of u and v, respectively, excluding u, v. Write a = |A| ≥ b′ = |B ′ | > 0.
Replace every edge from v to B ′ by one from u to the same vertex. The edge uv preserves
connectivity and u remains of maximum degree.
deg i
′
Since M = m
i
2 −
2 , the decrease in M is ab . Indeed the degree difference before
the move is a − b′ and b′ edges move. The increase in T is exactly the number of edges
from A to B ′ , at most ab′ . Triangles using two moved neighbors or one moved and one
common neighbor transfer from v to u. Triangles on uv stay unchanged. Only the edges
from A to B ′ give new triangles.

( )

P (

)

4


Lluis Eriksson

Minimum graph energy at fixed order and size

At termination the graph consists of a universal vertex over a graph H with r edges.
Its pair count is r(n − 3) + L, where L is the number of disjoint edge pairs in H. Indeed
each edge of H avoids n − 3 edges at the universal vertex. Its triangle count is r + T (H).
P
Summing the changes proves both bounds since b′ = n − 1 − ∆(G) and ab′ ≥ b′ .
More precisely, W = L + ab′ and T + W ≥ r + T (H) + L, where each summand uses
the two set sizes at that step.
P

If W = 0 there were no moves, and all edges of H meet pairwise. Such a family has a
common endpoint unless it is a triangle. In fact an edge missing the intersection of two
meeting edges must join their other endpoints, and no fourth edge can meet all three. The
condition T = r excludes the triangle. For r = 0 the graph is already the star.

5 The nonbipartite minimum
Assume r ≥ 1. In S, the r extra edges give T = r, M = r(n − 3) and C = 2r ,
with one quadrangle per pair of extra edges. Thus D = d. Removing the two centers
leaves an independent set. The quadratic form of the adjacency matrix vanishes on a
subspace of codimension two, so each strict sign occurs at most twice. Indeed a larger
definite subspace would intersect the vanishing subspace nontrivially. Lemma 2 yields
Fd,r (y) = 0 for y = (E(S)/2)2 . The rank is at most four, so the characteristic polynomial
is λn−4 (λ4 − mλ2 − 2rλ + d).
( )

Proposition 5. For any nonbipartite G let h = 2r − C. Then
( )

Fd,r (x)
≥ (x − 2r)W + 2xh + 2r(T + W − r) + (T − r)2 .
4

(1)

In particular E(G) ≥ E(S), with equality only at S.
Proof. Substituting D = d + W + 2h shows that the difference between the two sides of
(1) is precisely FD,T (x)/4. Apply Lemma 2. All terms on the right are nonnegative by
Lemmas 3 and 4, since x ≥ m and m − 2r = n − 1 − r ≥ 2.
The root comparison of Section 3 now gives x ≥ y. Equality forces W = 0 and T = r,
so Lemma 4 gives G ∼
= S.
The triangle term matters even for fixed r. A universal vertex over a triangle and
n − 4 isolates has the same M and C as S for r = 3, but four triangles instead of three.
Inequality (1) distinguishes these graphs.
Stability under edge replacement.
Count the deletion of one edge and insertion of
another as a single replacement. Let ρ(G, S) be the fewest replacements needed to obtain
a copy of S on the same vertex set.
Corollary 6. For nonbipartite G,
4 min{x − 2r, 2r} ρ(G, S) ≤ Fd,r (x).

5


Lluis Eriksson

Minimum graph energy at fixed order and size

Proof. The construction in Lemma 4 uses
b′ ≤ W − L replacements. In H choose a
vertex of maximum degree j. Replacing r − j edges suffices to make them all incident to it
since r ≤ n − 3. If j ≥ 3, each edge avoiding this vertex misses at least one incident edge,
( )
so L ≥ r − j. If j = 1 the same inequality follows from L = 2r . For j = 2 each edge meets
at most two others, giving 2L ≥ r(r − 3) ≥ 2(r − 2) for r ≥ 4. For r ≤ 3 the only exception
is a triangle, by the pairwise intersection argument. It costs one replacement and satisfies
T + W − r ≥ T (H) = 1. Thus ρ(G, S) ≤ W + (T + W − r), and (1) applies.
P

6 The bipartite minimum and comparison
If r = 0 then G is a tree, C = T = 0 and D = M . Lemma 2 gives x ≥ m with equality only
if M = 0, forcing a star. The star attains m for x, since it has rank two and tr(A2 ) = 2m.
Suppose G is bipartite and r ≥ 1. We reprove the result of [3]. Let the part sizes be
a, b′ with a, b′ ≥ 2. In each part choose a vertex of largest degree in that part. We can
make the first chosen vertex adjacent to the entire opposite part while strictly increasing
P (deg i)
at every step. Indeed, while a neighbor is missing take the first four vertices
i
2
u, v, w, z on a shortest path from the chosen vertex u to a missing neighbor. Replace wz
by uz. Connectivity is preserved and the increase is deg u − deg w + 1 > 0. Degrees in
the other part are unchanged. Repeat from the other chosen vertex. The first remains
adjacent to all vertices opposite it.
Remove these two vertices. The residual graph J has r edges, and each remaining degree
before removal is one more than its residual value. Thus each remaining vertex contributes
(deg i)
( )
J
+ degJ i to the sum before removal. The first terms sum to at most 2r because
2
distinct edges meet in at most one vertex. Adding in the two removed vertices gives
!
X degG i
≤
i

2

!

!

a
b′
r
+
+ 2r +
2
2
2

!

!

≤

!

n−2
r
+ 1 + 2r +
.
2
2

The last inequality has slack (a − 2)(b′ − 2). Equality throughout requires one part of size
( )
two and no moves, hence the graph is B. Subtraction from m
2 gives M ≥ (r + 1)(n − 3),
with equality at B.

6


Lluis Eriksson

Minimum graph energy at fixed order and size

By Lemma 3, the bipartite graph satisfies
D = M − 2C ≥ (r + 1)(n − 3) − r(r + 1) = f.
In B all r+1
pairs of common neighbors yield quadrangles, so D = f there. As for S, the
2
two upper vertices meet all edges, so Lemma 2 gives equality at B. Consequently
(

)

x ≥ m + 2 f = b = (E(B)/2)2 ,
p

with equality only at B. Its characteristic polynomial is λn−4 (λ4 − mλ2 + f ).
The sign test.

It remains to compare b with y. Since (b − m)2 = 4f ,
Fd,r (b) = 4(kb − r2 ).

The root comparison in Section 3 shows that this has the sign of b − y. An integer test
follows. If k ≤ 0, choose B. For k > 0 put z = r2 − km. Choose B precisely when z > 0
and z 2 > 4k 2 f . The test on z must precede squaring.

7 Excluding a tie
We give the number theoretic detail since near equality can be hard to resolve from
numerical spectra.
Lemma 7. There is no rational X > 3 for which X(X + 1)(X − 3) is a rational square.
Proof. Suppose such an X = P/Q exists in lowest positive terms. Then P Q(P +Q)(P −3Q)
is a square. The factor Q is coprime to all the others, so is a square. Any prime dividing
P divides neither Q nor P + Q, and can divide P − 3Q only if it is 3. Hence P is a square
or three times a square. In the second case replace X by
X′ =

3(X + 1)
> 3.
X −3

Indeed X ′ = 3X(X + 1)2 /[X(X + 1)(X − 3)] is a square, and X ′ (X ′ + 1)(X ′ − 3) equals
the original product times 144/(X − 3)4 . In either case we now have a square U > 3 with
(U + 1)(U − 3) a square. Its reduced numerator is at most 3(P + Q).
The quadratic t2 − (U − 1)t + 1 = 0 has positive rational roots since its discriminant is
(U +1)(U −3) and U > 3. Write one root as i/j in lowest terms. Then U = (i2 +ij +j 2 )/(ij)
is reduced. Thus i, j are both squares, say i = A2 , j = B 2 , and the numerator is a square
Z 2 = A4 + A2 B 2 + B 4 ,

gcd(A, B) = 1.

7


Lluis Eriksson

Minimum graph energy at fixed order and size

This quartic impossibility is classical [7, Theorem 2.3]. Here is a descent using the
reduction just given. Choose such a pair with A ≥ B > 0 and A least. If A ≤ 4, the
possible values of the right side for coprime pairs are
3, 21, 91, 133, 273, 481,
none squares. Hence A ≥ 5. Form
X=

2A2 + B 2 + 2Z
> 3,
B2

X 2 − (4A2 /B 2 + 2)X − 3 = 0.

It follows that X(X + 1)(X − 3) = (2AX/B)2 . Since Z < 2A2 , the reduced numerator
and denominator satisfy P < 7A2 and Q ≤ A2 . The preceding reduction produces a new
coprime solution with A1 ≥ B1 and
A41 ≤ A41 + A21 B12 + B14 ≤ 3(P + Q) < 24A2 < A4 .
This contradicts minimality.
Completion of Theorem 1. A tie requires k > 0. Substitute n = 2r + k + 3 in r2 = kb.
Then m = 3r + k + 2, f = (r + 1)(r + k), and r > k since b > r. Squaring and expanding
gives
0 = (r2 − km)2 − 4k 2 f
= (r2 − 2rk − 2k)2 − k(2r + k)(r − k)(r + k).
Set X = 2r/k + 1 > 3. We obtain
X(X + 1)(X − 3) =

2(r2 − 2rk − 2k)
k2

!2

,

contrary to Lemma 7. The sign test therefore settles every pair.

8 The position of the transition
At fixed n, B wins for all k ≤ 0. For 0 < r < (n − 3)/2 the function
kb
n−1 1
= (n − 3 − 2r)
+ +2
2
r
r2
r

r

r+1 n−3−r
r2
r2

!

is strictly decreasing, since all the factors and summands on the right are positive and
strictly decreasing. It runs from infinity to zero. Hence the first winning integer r for B
is the ceiling of its unique real crossing of one. Lemma 7 ensures the crossing is never
integral.

8


Lluis Eriksson

Minimum graph energy at fixed order and size

Corollary 8. Let mn be the first size at which B wins. Then
mn = (1 + α)n + O(1),

q

(1 − 2α)(1 + α + 2 α(1 − α)) = α2 ,

where 457373/106 < α < 457374/106 .
Proof. Substitute r = an in kb/r2 . Uniformly on compact subintervals of (0, 1/2) the result
is
q
(
)
g(a) + O(1/n),
g(a) = (1 − 2a) a−2 + a−1 + 2 (1 − a)/a3 .
This follows by dividing inside the radical by n2 before expanding, since its limiting
argument is bounded away from zero there. The function g decreases from infinity to zero
with strictly negative derivative. To verify the bracket let N = 106 , A = N a, K = N − 2A
and Z = A2 − K(N + A). At both endpoints Z > 0. The integer Z 2 − 4K 2 A(N − A)
equals −72733738123133975 on the left and 899430780125184400 on the right, so g crosses
one between them. Thus for large n the real crossing in a lies in this same interval and
differs from α by O(1/n) by the mean value theorem. Rounding r proves the assertion.
First failures.
For positive k, the product kb increases with k at fixed r since b =
p
3r + k + 2 + 2 (r + 1)(r + k). At the even ceiling endpoint k = 1 it equals 5r + 5, less
than r2 exactly for integers r ≥ 6. At the odd endpoint k = 2 we have
q

10r + 12 < 6r + 8 + 4 (r + 1)(r + 2) < 10r + 14
by comparing the square root with r + 1 and r + 3/2. This gives kb < r2 exactly for r ≥ 12.
Hence (16, 21) is the first ceiling failure and (29, 40) is the first odd failure. Every odd
order from 29 onward gives an example. The literal floor already selects B incorrectly at
n = 6, m = 6, where k = 1 and r = 1.
Order n

14

16

27

29

50

100

200

1000

First m for B

19

21

38

40

71

144

290

1456

Ceiling prediction

19

22

38

41

73

148

298

1498

How many choices change. At each order both proposed cutoffs give a first size 3n/2 +
O(1). The number of incorrect choices for either convention is therefore (1/2 − α)n + O(1).
Even away from the rounding boundary there is an interval of sizes of length proportional
to the order in which E(S) > E(B) despite the prediction that S minimizes energy.

9


Lluis Eriksson

Minimum graph energy at fixed order and size

9 Independent checks and proof scope
The preceding arguments require no enumeration. We tested the classification against
adjacency matrices of all connected graphs in the stated size range through order nine. We
used geng in nauty 2.8.9 [6], with one representative per isomorphism class.
Order

6

7

8

9

Total

Graphs

60

350

2817

29913

33140

Sizes

4

5

6

7

22

For each matrix we computed all characteristic coefficients by Newton identities from
integer traces. For a real rooted polynomial p, the sign changes in the descending coefficients
of p(t + u), ignoring zeros, count the roots strictly above u. Indeed Descartes’ bounds for
positive and negative roots sum to at most the degree after removing zero roots, so both
bounds are exact. Bisection with multiplicities then bounds the sum of positive eigenvalues,
half the energy. A grid of mesh 2−12 separated every minimum from its competitors, both
overall and within each nonempty class. The same calculation at mesh 2−36 checks the
examples in Section 2. Separately, the integer test found 41956 disagreements at odd orders
from 7 through 1999.
Formal scope. The accompanying Lean 4.36.0 code proves the spectral inequality from
two nonnegative lists of equal sum and the displayed coefficient identities as hypotheses. It
verifies the scalar transfer argument, the comparison with the candidate roots, the integer
sign test, and the odd counterexample family given the root equations. It also checks the
triangle change on lists of edges. Only Init is imported. The matrix interpretation, graph
constructions, counting and equality classifications, edit bound, descent and asymptotic
argument are mathematical proofs in this paper.

References
[1] G. Caporossi, D. Cvetković, I. Gutman and P. Hansen. Variable neighborhood search for
extremal graphs. 2. Finding graphs with extremal energy. J. Chem. Inf. Comput. Sci. 39 (1999),
984 to 996.
[2] T. Hibi, A. Mori and H. Ohsugi. The number of 4 cycles and the cyclomatic number of a finite
simple graph. arXiv 1801.06169v3 (2022).
[3] X. Li, J. Zhang and L. Wang. On bipartite graphs with minimal energy. Discrete Appl. Math.
157 (2009), 869 to 873.
[4] H. Ma and Y. Bai. On the minimal energy of tetracyclic graphs. arXiv 1408.1283 (2014).
[5] H. Ma, Y. Bai and S. Ji. On the minimal energy of tetracyclic graphs. MATCH Commun. Math.
Comput. Chem. 77 (2017), 129 to 139.
[6] B. D. McKay and A. Piperno. Practical graph isomorphism, II. J. Symbolic Comput. 60 (2014),
94 to 112.
[7] K. Zelator. A note on the Diophantine equation x2 + y 6 = z e , e ≥ 4. Canad. Math. Bull. 55
(2012), 435 to 440.
[8] J. Zhang and H. Kan. On the minimal energy of graphs. Linear Algebra Appl. 453 (2014), 141
to 153.

10
