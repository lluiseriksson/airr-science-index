# Maximum Randić energy of connected graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7EWYJ0Q53V9MWBKG/](https://airr.science/papers/ARR-2026-7EWYJ0Q53V9MWBKG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7EWYJ0Q53V9MWBKG/ARR-2026-7EWYJ0Q53V9MWBKG-v1.pdf](https://airr.science/papers/ARR-2026-7EWYJ0Q53V9MWBKG/ARR-2026-7EWYJ0Q53V9MWBKG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7EWYJ0Q53V9MWBKG` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave190
- **AIRR-RATING-1.4 Screening:** 7.90/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267ewyj0q53v9mwbkg.v1](https://n2t.net/ark:/77985/a1arr20267ewyj0q53v9mwbkg.v1)

## How to Cite

> Lluis Eriksson (2026). Maximum Randić energy of connected graphs. AIRR.SCIENCE, ARR-2026-7EWYJ0Q53V9MWBKG (v1). https://airr.science/papers/ARR-2026-7EWYJ0Q53V9MWBKG/

```bibtex
@article{arr_2026_7ewyj0q53v9mwbkg,
  author  = {Lluis Eriksson},
  title   = {{Maximum Randić energy of connected graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7EWYJ0Q53V9MWBKG (v1)},
  url     = {https://airr.science/papers/ARR-2026-7EWYJ0Q53V9MWBKG/},
}
```

## Abstract

We prove the conjecture of Gutman, Furtula and Bozkurt on the maximum energy of the normalized adjacency matrix. The maximizers are suns at odd order and balanced double suns at even order, with one tie at order three. We also determine second place for every even order at least six. For even n 12, every graph with energy at least 4+(n 6)/ 2 is a double sun. The proof eliminates pendant paths in a determinant integral. A vertex of degree at least three in the remaining graph forces a definite loss through the correlations of its neighbors.

## Full Text

AIRR.SCIENCE · ARR-2026-7EWYJ0Q53V9MWBKG v1 [Mathematics] 18 Dec 2026

SPECTRAL GRAPH THEORY

Maximum Randić energy of connected graphs
Lluis Eriksson
Abstract. We prove the conjecture of Gutman, Furtula and Bozkurt on the maximum
energy of the normalized adjacency matrix. The maximizers are suns at odd order and
balanced double suns at even order, with one tie at order three. We also determine second
place for every even order at least six. For even n ≥ 12, every graph with energy at least
√
4 + (n − 6)/ 2 is a double sun. The proof eliminates pendant paths in a determinant
integral. A vertex of degree at least three in the remaining graph forces a definite loss
through the correlations of its neighbors.

1 The extremal graphs
Let G be simple, finite, undirected and connected, with adjacency matrix A, degree matrix
P
D and order n ≥ 2. Write E(G) = j |λj |, where λj are the eigenvalues of D−1/2 AD−1/2 .
This is also the sum of the absolute deviations of the normalized Laplacian eigenvalues
from one.
The sun Sp has p paths of length two issuing from one center, disjoint elsewhere. Join
the centers of Sp , Sq by one edge to obtain Dp,q . We allow S0 to be a single vertex. Call
Dp,q balanced when |p − q| ≤ 1.

Sun S4

Balanced double sun D3,2

Gutman, Furtula and Bozkurt [1] conjectured that these two constructions attain the
maximum. We use the connected graph formulation of [2, Conjecture 2], also stated in [6,
Section 1].
Theorem 1. Up to isomorphism the unique maximizer for odd n ≥ 5 is S(n−1)/2 . At
n = 3 both the sun and the triangle maximize. At every even order the balanced double sun
uniquely maximizes. For even n ≥ 6 the unique graph in second place is the double sun
with the next smallest value of |p − q|.
The maximum values follow in Section 2. At order one the zero matrix convention gives
energy zero. The exceptional tie at three follows from spectra 1, 0, −1 and 1, −1/2, −1/2.

1


Lluis Eriksson

Maximum Randić energy of connected graphs

2 A separation estimate
√
Set a = 1/ 2, δ = 3a − 2 and D(G) = na − E(G). In particular, 0.12130 < δ < 0.12133.
The main step separates the two proposed families from all other graphs.
Theorem 2. If n ≥ 5 is odd and G is not a sun, then D(G) > 0.142. If n ≥ 4 is even
and G is not a double sun, then D(G) ≥ 2δ, with the following allowances. At n = 8 the
guaranteed bound is D(G) > 0.162, and at n = 10 it is D(G) > 0.231. Outside these two
orders, equality in the even bound occurs only for the cycle on six vertices.
Values and ordering. We give the calculation to fix all constants. Put x = t2 , f = 1+x/2
and P = D−1 A. This matrix is similar to the normalized adjacency matrix. In I + itP an
arm contributes a determinant f and adds x/(2df ) to the diagonal of its center of degree
d, by eliminating the two arm vertices. Indeed their matrix has rows (1, it/2) and (it, 1),
so its inverse has first diagonal entry 1/f . For Sp with p ≥ 1 this gives f p−1 (1 + x). Thus
E(Sp ) = 2 + (n − 3)a.
For Dp,q put m = p + q, z = (p + 1)(q + 1). Since opposite signs on a bipartition
conjugate P to −P , its nonzero eigenvalues occur in opposite pairs. Each pair of magnitude
v contributes 1 + xv 2 . The two remaining rows give
det(I + itP ) = f m
=f

[(

m−2

1+

px
2(p + 1)f

)(

1+

qx
2(q + 1)f

m
x2
(1 + x) 1 + 1 −
x+
2z
4z
(

)

)

+

x
z

]

!

.

For m ≥ 2, the last two pairs have positive magnitudes whose sum of squares is 1 − m/(2z)
√
and whose product is 1/(2 z). Hence
q
√
E(Dp,q ) = (n − 6)a + 2 + 2 1 + 1/ z − m/(2z).

(1)

For m = 0, 1 the graphs are paths with energies 2, 3 respectively.
√
For m ≥ 2 we have z ≤ (m + 2)/2 ≤ m. The function u 7→ u − mu2 /2 is strictly
decreasing for u ≥ 1/m, so energy strictly increases with z. This recovers the balancing
result of Lima, Allem and Trevisan [5]. Also,
E(Dp,q ) > na − 2δ

⇐⇒

4z > m2

⇐⇒

(p − q)2 < 4(m + 1).

(2)

For fixed m, the imbalance |p − q| runs from zero or one to m in steps of two. Both leading
double suns clear the threshold since the second smallest imbalance is two or three. We
return to the two small allowances in Section 9.

2


Lluis Eriksson

Maximum Randić energy of connected graphs

3 From the graph to local determinants
The remaining graph. Take n ≥ 4, treating the path on four vertices separately as D1,0 .
Mark each leaf whose neighbor has degree two together with that neighbor. The marked
pairs are disjoint and attach to unmarked vertices. Indeed two leaves at the same vertex of
degree two would exhaust a connected graph of order three, and adjacent marked neighbors
would give the excluded path. Delete the pairs and all other original leaves simultaneously.
What remains is a nonempty connected graph H. No deletion is repeated.
For each remaining vertex record its type (k, p, ℓ), where k is its degree in H, p its
number of removed pairs and ℓ its number of other original leaves. Its original degree is
d = k + p + ℓ. If k = 1 and ℓ ≤ 1, then p ≥ 1. Otherwise the vertex itself would have been
deleted.
Energy as an integral.

With x = t2 define
1
L(F ) =
π

Z ∞
0

log F (t2 )
dt.
t2

Integration by parts gives L(1 + c2 x) = |c|. The boundary terms vanish at both ends.
Consequently E(G) = L(| det(I + itP )|2 ), with the squared modulus viewed as a function
of x. All normalized determinant factors used below are positive at finite t, are 1 + O(x)
near zero and have at most logarithmic growth of their logarithms at infinity.
Row groups. Put fi = f if pi > 0 and fi = 1 otherwise. Eliminate the deleted vertices
as in Section 2, with a single leaf adding x/di to its neighbor’s diagonal. Multiply each
remaining row by fi . The resulting matrix B has entries
Bii = Ai = fi (1 + ℓi x/di ) + pi x/(2di ),

Bij = itCi

(j ∼H i),

Ci = fi /di

(3)

P

and zeros elsewhere. We have det(I + itP ) = f i (pi −1pi >0 ) det B. For a group W of rows
P
let rW = i∈W (1 + ℓi + 21pi >0 ). In a partition into groups put FW = det(BB ∗ )[W, W ].
Then
X(
)
D(G) ≥
rW a − L(FW ) .
(4)
W

Indeed, I + itP is invertible for every real t by its spectrum. Hence B has independent
rows and so does every subset. Orthogonally projecting successive groups off the span
of preceding rows can only reduce their volumes. The product of the projected volumes
is | det B| by orthogonalization. Squaring gives the Gram determinant inequality, and
L(f ) = a accounts for the extracted powers. We call a lower bound for a summand a loss
bound. It also suffices to majorize FW pointwise. We may first apply a diagonal similarity
to B since it preserves the determinant. Section 6 uses an additional elimination at path
ends.

3


Lluis Eriksson

Maximum Randić energy of connected graphs

4 The loss at one vertex
We use rational bounds written as terminating decimals. Sections 10 and 11 give the finite
comparisons cited by letter and their integer witnesses. A single row gives F = A2 + kxC 2 .
Equivalently its loss is
(

)

(1 + ℓ)a − L b2 + kx/d2 ,

b=1+

ps + ℓx
,
d

s=

x
.
2+x

(5)

At least one direct leaf.
For fixed p, ℓ with ℓ ≥ 1, the argument of L decreases as k
increases. Its derivative times d2 is −2b(ps + ℓx) + x(1 − 2k/d) ≤ 0. At k = 0 or 1 it also
decreases with p, since b = 1 + s + [ℓx − (k + ℓ)s]/d. For k ≥ 1, ℓ ≥ 2 the worst bound is
therefore at k = 1, p = 0. There the argument factors as (1 + x)(1 + (ℓ/d)2 x), so the loss is
at least (1 + ℓ)a − 2 + 1/(1 + ℓ) > 0.45, increasing with ℓ.
If k = 0, the graph is a sun for ℓ = 0 and Dp,0 for ℓ = 1. For ℓ ≥ 3 the bound at p = 0
gives (1 + ℓ)a − 2. For ℓ = 2 we have p ≥ 1 and case S gives more than 0.30 at p = 1. This
settles the case |H| = 1. For larger H we finish the single row estimates before discarding
the case of two or more direct leaves.
For ℓ = 1 the following entries give strict lower bounds. They follow from the indicated
cases and the monotonicity just proved.
p=0

p=1

p=2

p≥3

k=1

excluded

0.090 L

0.189 M

0.250 N

k≥2

0.166 J

0.245 K

0.245 R

0.250 N

Terminal vertices without direct leaves. For k = 1, ℓ = 0 put u = 1/(p + 1). The single
row polynomial is
(
)
(1 + x) 1 + (1 − u + u2 )x + u2 x2 /4 .
The quadratic factors as (1 + v 2 x)(1 + w2 x) with v, w ≥ 0, since 1 − u + u2 ≥ u. Thus
√
√
v + w = 1 + u2 and the loss equals δ + 1 − 1 + u2 . This calculation holds also for real
p ≥ 1. The loss exceeds 0.003, 0.067, 0.090 for p = 1, 2, ≥ 3 respectively, by squaring. Write
T, U, V for p = 1, 2, 3 in this family.

4


Lluis Eriksson

Maximum Randić energy of connected graphs

5 Branch vertices and shared neighbors
The remaining single rows. Let ℓ = 0 and k ≥ 2. The type X = (2, 0, 0) has loss zero.
Type I = (2, 1, 0) has loss greater than 0.095 by I. Every other such row has loss strictly
greater than δ.
√
√
To see this put c = k/d, S = k, h2 = p/(2d). Let Q be the symmetric tridiagonal
matrix of order three with diagonal (c, 0, 0) and upper off diagonal (h, a). Then | det(1 +
itQ)|2 = f 2 (b2 + c2 x). Here 1 denotes the identity. The row loss is 3a minus the sum
of absolute eigenvalues of Q, even at p = 0. Since det Q < 0 and the trace is positive,
there is exactly one negative eigenvalue, say −y. The sum is c + 2y. The polynomial
g(z) = (z+c)(z 2 −1/2)−zh2 has y as its only positive root and g(0) < 0. Using 2h2 = 1−Sc
gives
(
)
8g(1 − c/2) = c 4(S − 1) − 2(1 + S)c + c2 .
The bracket increases with S and decreases with c on S ≥ 1, 0 ≤ c ≤ 1. For k = 2, p ≥ 2 use
(S, c) = (1.414, 0.354) as the worst bounds. For k ≥ 3 use (1.732, 0.578). Both substitutions
give positive values, so c + 2y < 2. This completes the single row estimates. In particular,
when |H| ≥ 2 every row has nonnegative loss. Hence any row with ℓ ≥ 2 suffices for
Theorem 2 on its own. We assume ℓ ≤ 1 from now on.
Common columns.
For two rows with a common neighbor the absolute value of the
Gram entry is at least xCi Cj . Indeed, writing mij for their number of common neighbors,
one has
(BB ∗ )ij = mij xCi Cj + it1i∼H j (Ci Aj − Ai Cj ).
Ignoring any imaginary part and counting just one common neighbor therefore gives an
upper bound on the pair determinant. For two X rows this gives (1 + x/4)(1 + 3x/4) and
√
loss 2a − (1 + 3)/2 > 0.048. With two shared neighbors the loss is 2a − 1. Other pair
bounds from the table are
XT > 0.076,

TT, TU > 0.200,

XI > 0.128.

Here a label in an inequality stands for the corresponding loss. For three X rows sharing a
neighbor, either two share a second neighbor or the Gram matrix has diagonal 1 + x/2 and
all other entries x/4. The imaginary parts cancel for identical types. In the latter case its
determinant is (1 + x)(1 + x/4)2 , giving exactly δ. For two X rows and one T or U , the
terminal row has just the shared neighbor and no adjacency to either X. Unless the X
pair shares a second neighbor, XXT and XXU give loss above 0.150.

5


Lluis Eriksson

Maximum Randić energy of connected graphs

6 Branching and path ends
A branch vertex has k ≥ 3. Two such vertices suffice for 2δ by single rows. Suppose there
is just one. Take any three of its neighbors. Each is X, T, U or has loss at least 0.090.
• If one has loss at least 0.090, the remaining two give at least 0.048 together. Use
single rows if either is U or has loss at least 0.090, and the shared neighbor bounds
otherwise.
• Among X, T, U , a pair T T or T U suffices, as do two U rows separately. The remaining
triples are XXX, XXT, XXU .
In every case the neighbors give at least δ. The branch row supplies strictly more than δ.
This proves Theorem 2 whenever H branches.
Eliminating a path end. Suppose H is a path. For a proper initial segment of j vertices
let Pi be the leading determinants of B on this segment. Put P0 = 1, P1 = A1 . Expansion
gives
Pi = Ai Pi−1 + xCi Ci−1 Pi−2 .
(6)
All are positive. Eliminate the first j − 1 vertices before the row bound. This extracts Pj−1
and leaves diagonal Pj /Pj−1 in row j, with just one remaining neighbor. Its squared row
norm times the squared extracted factor gives
2
F = Pj2 + xCj2 Pj−1
.

(7)

Thus the segment contributes rW a − L(F ) to a lower bound. The other rows are unchanged.
Disjoint segments from opposite ends can be used together even if their last rows are
adjacent. For a whole path use Pj2 alone. The extra elimination is essential. For example,
at x = 1 the raw Gram determinant for T X is 347/64, whereas (7) gives 338/64.
One can check (7) by reflecting the segment and joining the last vertex to its copy.
2
Expansion across this edge gives Pj2 when the edge is unused and xCj2 Pj−1
when it is used.
More generally, for two segments with boundary data (Pj , Cj Pj−1 ) = (u, v) and (u′ , v ′ ),
their joined determinant is uu′ + xvv ′ . Its square is bounded by (u2 + xv 2 )(u′2 + xv ′2 ).
The two weakest ends.
gives

Let Tp = (1, p, 0) and u = 1/(p + 1). For Tp X, expansion of (7)

9
24 + 4u 2 4 + 4u + u2 3 u2 4
1+ x+
x +
x + x .
4
16
16
16
It decreases coefficientwise with p. Hence TX, UX, VX give respective lower bounds
0.081, 0.150, 0.175 for p = 1, 2, ≥ 3. For terminals with a direct leaf, LX gives 0.190 and
MX gives 0.260, with larger p covered by N. In these labels L = (1, 1, 1) and M = (1, 2, 1).

6


Lluis Eriksson

Maximum Randić energy of connected graphs

7 Completing the path argument
All other ends. Every proper initial pair except T X, U X contributes more than 0.162.
It remains to check a second vertex distinct from X. It contributes more than 0.095 alone.
Unless the terminal is T , add at least 0.067. For T and a second vertex with a direct leaf
the latter already contributes more than 0.166. For T I use TI.
This leaves T followed by (2, p, 0) with p ≥ 2. Conjugate B by a diagonal matrix to
√
√
divide the outgoing entry of T by 3 and multiply its reverse by 3. All other entries are
unchanged. The resulting single row for T gives loss above 0.170 by scaled. The second
row now has squared norm A2 + 4xC 2 . This is precisely the single row expression for Tp/2 ,
since p/(p + 2) = (p/2)/(1 + p/2) and 2/(p + 2) = 1/(1 + p/2). Its loss is positive. This
scaling is compatible with any disjoint opposite end estimate.
Counting vertices.
Each type contributes 1 + 2p + ℓ original vertices. In particular
T, U, X, L contribute 3, 5, 1, 4 respectively. In the following cases we seek 2δ unless parity
or the exact order allows a smaller bound in Theorem 2.
At least four vertices. Use both end pairs. A pair other than T X, U X suffices with the
opposite pair since 0.162 + 0.081 > 2δ. Two U X pairs also suffice. We may assume one end
is T X and the other is T X or U X. With no vertex left, these give respectively n = 8, 10
and the stated strict allowances. An unused vertex distinct from X contributes more than
0.095 and suffices. If all unused vertices are X, extend T X to T XX for a bound above
0.155 by TXX. This suffices against U X or a second extended end. With just one unused
X and two T X ends the order is nine, and even the two pair bounds exceed 0.142.
Three vertices. If the middle is X and both terminals lack a direct leaf, the order is
odd. Two T terminals give TT via their common neighbor. Otherwise pair X with the
smaller terminal by arm count and add at least 0.067, giving more than 0.148. If both
terminals have a direct leaf they alone give more than 0.180 at odd order. With exactly
one such leaf use MX or N if possible, then LX plus 0.067 unless the other terminal is T .
That last path is LXT at order eight, giving more than 0.180.
If the middle has a direct leaf, its 0.166 suffices whenever either terminal contributes at
least 0.090. In the remaining cases with a direct leaf at the middle the ends are among
T, U , so use TT, TU or two U bounds. If the middle is neither X nor incident to a direct
leaf, either initial pair gives more than 0.162. This suffices at odd order. At even order
exactly one terminal has a direct leaf. Leave it separate to gain another 0.090.
Two vertices. With no direct leaf we have a double sun. With just one use 0.090 + 0.067
for odd order or LT if the other end is T and the first is L. A terminal M or larger alone
suffices at odd order. With two such leaves only LL needs the allowance at order eight,
where 0.180 suffices.

7


Lluis Eriksson

Maximum Randić energy of connected graphs

8 Cycles
It remains to consider H = Ch . Call a vertex marked in this section if its type differs from
X = (2, 0, 0). Every marked row contributes more than 0.095 and every marked row other
than I = (2, 1, 0) contributes strictly more than δ. Thus three marked vertices suffice, and
so do two unless at least one is I.
The auxiliary graph. Connect vertices of H two steps apart around the cycle. For odd
h this gives one cycle of length h. For even h ≥ 6 it gives two cycles of length h/2. For
h = 4 opposite vertices share two neighbors. If both are X they already give 2a − 1 > 2δ.
Apart from h = 4, for any group of X rows the Gram submatrix is f on the diagonal
and x/4 on the edges of the induced auxiliary graph, zero otherwise. This follows directly
from (3), including for triangles. An induced path of two, three or four such rows therefore
gives more than 0.048, 0.105, 0.170 respectively by Section 5 and B3, B4. An auxiliary
triangle of X rows gives δ by the same matrix as for three rows sharing a neighbor. An
auxiliary square gives (1 + x)f 2 by its adjacency eigenvalues 2, 0, 0, −2, hence 2a − 1.
Two marked vertices. Suppose one is I. If the other contributes at least δ, pair I with
an adjacent X in the auxiliary graph for XI, worth more than 0.128. Such an X exists
except possibly for h = 4 with opposite marks, when the other opposite pair suffices.
If both are I, pair each with a distinct auxiliary neighbor of type X whenever possible.
On an auxiliary cycle of length at least four this is always possible. Adjacent marks may
take their respective outside neighbors, and nonadjacent marks have two choices each.
Marks on different cycles can choose independently. For h = 4 use the same pairs when the
marks are consecutive, and the opposite X pair otherwise. For two marks on one auxiliary
triangle at h = 6, the other triangle alone adds δ to the two single bounds. For h = 3 use
the full determinant IIX.
One marked vertex.
When h = 3 the two X rows add more than 0.048. With no
direct leaf the order is odd and 0.095 + 0.048 > 0.142. With one direct leaf use JXX for
J = (2, 0, 1), or the single bound above 0.245 when p ≥ 1. At h = 4 there is an opposite X
pair. At h = 6 we have an auxiliary triangle and a pair, giving δ + 0.048 in addition to the
marked row. In all other cases an induced path of four X vertices or an intact auxiliary
square is available. Indeed, deleting the mark leaves such a path on an odd cycle, and at
even order the other cycle is intact.

8


Lluis Eriksson

Maximum Randić energy of connected graphs

9 Consequences and sharp ordering
No marked vertex. For a bare cycle, h = 3 was handled at the outset and h = 4 has an
opposite pair. At h = 5 the full determinant gives C5. At h = 6 the auxiliary triangles
give 2δ exactly, since the Gram matrix splits into these two blocks. At h = 8 an auxiliary
square suffices. For odd h ≥ 7 take disjoint induced paths on four and three consecutive
vertices in the auxiliary cycle. Edges between the groups do not matter in (4). For even
h ≥ 10 take one such path in each auxiliary cycle. The sum 0.170 + 0.105 suffices. In
all even cases outside the two allowances, only the bare six cycle can give equality. This
proves Theorem 2.
Proof of Theorem 1. At odd order n ≥ 5, the loss for the sun is δ. Theorem 2 gives a gap
of more than 1/50 to every other graph. At even order n ≥ 6, (2) and Theorem 2 put the
two best double suns strictly ahead of every other graph except possibly at orders eight
and ten.
At eight the second double sun is D3,0 , of loss δ < 0.162 by (1). At ten it is D3,1 , of loss
q
√
6a − 2 − 2 3/4 + 1/ 8 < 0.142 < 0.231.

For instance a < 0.70711 and 1.05042 < 3/4 + 0.35355. Thus the allowances do not affect
either place. The strict ordering follows from Section 2, since 4z = (m + 2)2 − (p − q)2 . At
four the path has energy three, while every other graph has energy at most 4a − 2δ < 3.
The smaller orders were checked directly.
Corollary 3. For even n = 2m + 2 ≥ 12 the graphs satisfying E(G) ≥ 4 + (n − 6)a
√
are exactly the double suns with |p − q| ≤ 2 m + 1. Equality in the energy bound holds
precisely at equality in the imbalance bound. These graphs are ordered strictly by increasing
imbalance, with the largest energy first.
√
This follows immediately from Theorem 2 and (2). There are m + O(1) such
isomorphism classes, since the nonnegative differences have the parity of m and step
two.
The first gap.
order. Then

Let gn be the gap between the largest and second largest energies at even

lim

m→∞, m even

m3 g2m+2 = 4,

lim

m→∞, m odd

m3 g2m+2 = 8.

Indeed the two products z differ by one or two respectively. Throughout the
2
intervening interval
q z =√m /4 + O(m), and the derivative of (1) with respect to z
√
is (m − z)/(2z 2 1 + 1/ z − m/(2z)) ∼ 4/m3 .

9


Lluis Eriksson

Maximum Randić energy of connected graphs

10 Checking the finite inequalities
Each line on the next page specifies a polynomial F (x) = j cj xj /c0 , the integer r in (4),
a lower bound b/1000 for the loss and a list w1 , . . . , ws . Put D0 = 100000. Direct integer
multiplication gives
P

D02s

X
j

cj xj ⪯ c0

s
Y

(D02 + wi2 x),

X

i=1

wi + 100b < 70710r,

(8)

i

where ⪯ means coefficientwise comparison. Thus L(F ) ≤ i wi /D0 and ra−L(F ) > b/1000,
since 70710/D0 < a. No root approximation is needed. To check a line, start with the
vector (1) and for each w replace the coefficient at index j by D02 times the old entry plus
w2 times the old entry at j − 1. Extend by one place each time, using zero outside the old
vector. Compare after the stated scaling.
P

Recovering the polynomials. Here are all input rules, using Ai , Ci of (3). A string of
letters is read in its listed order.
• The first nine lines are single rows A2 + kxC 2 . In order, I, L, M, N denote (2, 1, 0),
(1, 1, 1), (1, 2, 1) and (1, 3, 1). Likewise J, K, R, S denote (2, 0, 1), (2, 1, 1), (2, 2, 1)
and (0, 1, 2). The scaled line uses T with k replaced by 1/3 only in the second term.
• For XT through XI, put Hi = A2i + (ki − 1)xCi2 . Use
Y
i

Hi + x

X

Ci2

i

Y

Hj .

j̸=i

This is the determinant of a diagonal matrix plus the outer product xCC T , as in
Section 5.
• For TX through TXX use (6) and (7), whereas LT and LXT are whole paths. For
example T X has P1 = 1 + 3x/4, P2 = P1 + xf /4, and F = P22 + xP12 /4.
• For a full triangle, square the real part i Ai + x i Ai Cj Ck , where j, k are the
Q
other two vertices, and add 4x3 ( i Ci )2 . The latter comes from the two orientations.
Similarly the pentagon gives (1 + 5x/4 + 5x2 /16)2 + x5 /256, counting its five edges
and five matchings of size two.
Q

P

• For B3, B4 use B0 = 1, B1 = f and Bj = f Bj−1 − (x2 /16)Bj−2 by tridiagonal
expansion.
Why the two allowances are needed. For the paths of types T XXT and T XXU at
orders eight and ten the determinant before squaring, including extracted factors, has
respective coefficient lists (64, 144, 104, 25, 1)/64 and (192, 528, 524, 224, 37, 1)/192 by (6).
Q
They dominate j (1 + vj2 x/106 ) coefficientwise with respective lists (222, 623, 900, 1000)
P
and (182, 609, 707, 919, 1000). Thus E ≥ 2 j vj /1000 > 4 + (n − 6)a in each case. Neither
graph is a double sun.

10


Lluis Eriksson

Maximum Randić energy of connected graphs

11 Integer witnesses
The coefficients start with the constant term. Factors in (8) are specified by their numerators
w. The order of the lines follows the construction in Section 10.

Case

r

b Coefficients c

Numerators w

I

3

95 18, 28, 12, 1

91800, 77710, 33050

L

4

90 36, 76, 52, 13, 1

100000, 82594, 53585, 37659

M

4 189 64, 132, 84, 17, 1

100000, 87233, 44462, 32230

N

4 250 100, 204, 124, 21, 1

100000, 89900, 38700, 28800

J

2 166 9, 8, 1

86000, 38800

K

4 245 64, 120, 73, 16, 1

93500, 78800, 52900, 32200

R

4 245 100, 188, 109, 20, 1

95600, 83100, 44300, 28500

S

5 300 9, 24, 22, 8, 1

100100, 100000, 57800, 57800

scaled 3 170 48, 76, 31, 1

92900, 82800, 18800

XT

4

TT

6 200 256, 896, 1184, 728, 201, 18

76 64, 144, 104, 26, 1

109700, 86700, 86700, 79600, 40600

104200, 78600, 70800, 21600

TU

6 200 576, 2032, 2708, 1664, 445, 34

107000, 89800, 89800, 80700, 35000

XXT

5 150 256, 704, 672, 268, 39, 1

110400, 79500, 79500, 50000, 18000

XXU

5 150 576, 1600, 1564, 632, 87, 1

106600, 83500, 83500, 50000, 11300

XI

4 128 144, 296, 204, 52, 3

94400, 76500, 70800, 28300

TX

4

81 64, 144, 104, 25, 1

100000, 90100, 62350, 22260

UX

4 150 144, 324, 228, 49, 1

100000, 93830, 58910, 15080

VX

4 175 256, 576, 400, 81, 1

100000, 95600, 57000, 11500

TI

6 162 576, 1888, 2372, 1412, 392, 41, 1

100000, 91000, 81300, 77700, 39200, 18600

LX

5 190 144, 372, 340, 132, 21, 1

100000, 92100, 63700, 50000, 28500

MX

5 260 256, 640, 548, 188, 25, 1

100000, 94800, 60000, 41700, 26400

TXX

5 155 256, 704, 688, 280, 41, 1

100000, 93970, 76610, 50000, 17370

LT

7 250 144, 552, 841, 646, 261, 52, 4

100100, 100000, 81700, 81700, 50000, 50000

LXT

8 180 2304, 9984, 17728, 16608, 8816, 2656, 433, 34, 1 100000, 100000, 87700, 87700, 55900, 55900, 29600, 29600

IIX

7 260 1296, 4608, 6544, 4728, 1828, 364, 33, 1

JXX

4 260 144, 264, 145, 26, 1

100000, 72900, 50000, 22900

C5

5 255 256, 640, 560, 200, 25, 1

100000, 81000, 81000, 31000, 31000

B3

3 105 16, 24, 10, 1

92400, 70800, 38300

B4

4 170 256, 512, 336, 80, 5

95110, 80910, 58780, 30910

100000, 87700, 82600, 78600, 53600, 37700, 24200

Reading the table. Consider the first line. The polynomial is F = (18 + 28x + 12x2 +
x3 )/18, from a vertex of type I. The three numerators sum to 202560. Adding 9500 gives
212060 < 212130 = 3 · 70710. The coefficient of x is bounded above because
28D02 ≤ 18(918002 + 777102 + 330502 ).
The remaining comparisons use the pairwise products and the product of all three squares.
The same test applies to all 159 coefficients in the table, including the 29 constant terms.

11


Lluis Eriksson

Maximum Randić energy of connected graphs

12 Relation to earlier work and verification
Scope of the result.
The maximum question originates in [1]. Allem, Molina and
Pastine [2] give spectra for the proposed extremizers and prove bounds involving nullity.
Allem, Braga and Pastine [3] study further families. Cardoso and collaborators [4] treat
caterpillars and distinguish the assertion about trees from the more specific extremal
shapes. Theorem 1 of Lima, Allem and Trevisan [5] establishes the best balance within
double suns for n ≥ 8. Yin [6] determines the maximum within a family whose branches
consist of centers bearing paths of length two.
The key comparison here is Theorem 2. Its input is a connected graph of arbitrary
cycle structure. Extracting the factor f for repeated arms accounts for the well known
eigenvalues ±a. The remaining rows encode every other edge. Taking the rows separately
would give zero loss on any cycle. The shared columns in Section 5 and the elimination in
Section 6 supply the extra inequalities. This is what permits a comparison with graphs
outside the proposed families.
Verification boundary. The table and its reconstruction rules suffice to check the proof
with integer arithmetic. The accompanying code independently forms the polynomials
and tests them against direct determinant expansions, using reflected paths for (7).
Supplementary spectral checks cover all 995 connected graphs of orders two through
seven and all 2287 trees of orders two through thirteen, up to isomorphism. The Lean file
proves the coefficient comparisons and their implications for every nonnegative rational
argument, as well as the reflected path inequality for arbitrary lists of integer row data
and selected arithmetic steps. The passage to real integrals, the interpretation of the
polynomials as determinants, and the general graph argument are proved above.

References
[1] I. Gutman, B. Furtula and Ş. B. Bozkurt. On Randić energy. Linear Algebra and its Applications
442 (2014), 50 to 57. doi 10.1016/j.laa.2013.06.010.
[2] L. E. Allem, G. Molina and A. Pastine. Short note on Randić energy. MATCH Communications
in Mathematical and in Computer Chemistry 82 (2019), 515 to 528. arXiv 1811.08776.
[3] L. E. Allem, R. O. Braga and A. Pastine. Randić index and energy. MATCH Communications
in Mathematical and in Computer Chemistry 83 (2020), 611 to 622.
[4] D. M. Cardoso, P. Carvalho, R. C. Díaz and P. Rama. On the Randić energy of caterpillar
graphs. MATCH Communications in Mathematical and in Computer Chemistry 87 (2022), 729
to 744. arXiv 2107.11422.
[5] M. dos Santos Lima, L. E. Allem and V. Trevisan. Double sun with largest Randić energy.
Proceeding Series of the Brazilian Society of Computational and Applied Mathematics 9 (2022),
no. 1, 010065.
[6] D. Yin. Mathematics 14 (2026), no. 18, article 3338. doi 10.3390/math14183338.

12
