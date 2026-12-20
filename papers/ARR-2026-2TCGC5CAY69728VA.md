# Perimeter and spanning tree weights on the square grid

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2TCGC5CAY69728VA/](https://airr.science/papers/ARR-2026-2TCGC5CAY69728VA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2TCGC5CAY69728VA/ARR-2026-2TCGC5CAY69728VA-v1.pdf](https://airr.science/papers/ARR-2026-2TCGC5CAY69728VA/ARR-2026-2TCGC5CAY69728VA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2TCGC5CAY69728VA` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave66
- **AIRR-RATING-1.4 Screening:** 7.74/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262tcgc5cay69728va.v1](https://n2t.net/ark:/77985/a1arr20262tcgc5cay69728va.v1)

## How to Cite

> Lluis Eriksson (2026). Perimeter and spanning tree weights on the square grid. AIRR.SCIENCE, ARR-2026-2TCGC5CAY69728VA (v1). https://airr.science/papers/ARR-2026-2TCGC5CAY69728VA/

```bibtex
@article{arr_2026_2tcgc5cay69728va,
  author  = {Lluis Eriksson},
  title   = {{Perimeter and spanning tree weights on the square grid}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2TCGC5CAY69728VA (v1)},
  url     = {https://airr.science/papers/ARR-2026-2TCGC5CAY69728VA/},
}
```

## Abstract

Two equal area cuts of the unit square can have the same length and the same number of corners, yet their shares of the combined spanning tree weight need not converge. Counting all admissible assignments in a narrow strip can give shares tending to zero and to one on different subsequences, even under exact balance. We give a limit criterion for rounded rectilinear cuts, with a constant expressed through random walk bridges and Dirichlet heat traces. For center sampling the cost of a positive slope has a derivative jump at every rational and nowhere else. For a fixed number of connected districts we find the sharp asymptotic factor by which one cut length must exceed another to force a smaller score. It is 4G/((1+ 2)), where G is Catalan's constant. The proof compares probabilities of prescribed paths in a uniform spanning tree. Among simple paths of fixed length in the infinite square lattice, only straight paths maximize this probability.

## Full Text

AIRR.SCIENCE · ARR-2026-2TCGC5CAY69728VA v1 [Mathematics] 19 Dec 2026

Perimeter and spanning tree weights
on the square grid
Lluis Eriksson

Abstract
Two equal area cuts of the unit square can have the same length and the same number of
corners, yet their shares of the combined spanning tree weight need not converge. Counting
all admissible assignments in a narrow strip can give shares tending to zero and to one on
different subsequences, even under exact balance. We give a limit criterion for rounded
rectilinear cuts, with a constant expressed through random walk bridges and Dirichlet heat
traces. For center sampling the cost of a positive slope has a derivative jump at every
rational and nowhere else. For a fixed number of connected districts we find the sharp
asymptotic factor√by which one cut length must exceed another to force a smaller score. It
is 4G/(π log(1 + 2)), where G is Catalan’s constant. The proof compares probabilities of
prescribed paths in a uniform spanning tree. Among simple paths of fixed length in the
infinite square lattice, only straight paths maximize this probability.

1

From continuum templates to grid plans

Place the vertices of the grid Gn at the centers of the n2 equal square cells of the unit square,
with edges across common sides. A plan P partitions the vertices into k ≥ 2 nonempty connected
districts. Write τ (H) for the number of spanning trees of H, including one tree for a singleton.
The cut size m counts edges between districts. We study
Y

S(P ) =

τ (Gn [D]),

R(P ) = S(P )/τ (Gn ).

D∈P

In particular R is a relative weight, with a common denominator for all plans. For a finite list
of proposed partitions of the square, Jonathan Mattingly asks for the limiting shares of the tree
weights of grid plans that resemble each one [1]. In symbols, for families Ai (n), the shares are
Wi (n)
,
j Wj (n)

P

Wi (n) =

X

R(P ).

(1)

P ∈Ai (n)

What counts as resemblance is left open. We will use two precise conventions. One rounds the
coordinates of the cut to grid lines. The other counts every plan respecting the original labels
of all cell centers farther than 1/(16n) from the cut. In both conventions even two rectilinear
templates suffice to disprove general convergence.

1.1

The cost of a cut edge

All logarithms are natural. Set
G=

(−1)j
,
(2j + 1)2
j≥0
X

h=

4G
,
π

α = log(1 +

√

2),

We first give bounds that do not require any limiting shape.

1

q = e−α =

√

2 − 1.


Theorem 1. There is an absolute C such that every plan satisfies
√ )
(
−hm − C k log(1 + m/k) + m ≤ log R(P ) ≤ −αm + Ck log(1 + m/k).

(2)

If the entire interface of two districts is a simple path of m unit grid sides with only its endpoints
on the boundary and T turns, then
R(P ) ≤ q m−1 exp − max(T − 1, 0)/1024 .
(

)

(3)

Both exponential rates in (2) are attained in the limit by exactly balanced plans of this path type.
Corollary 2. For m1 → ∞ and k = o(m1 ) the sharp asymptotic comparison threshold on
square grids is
ρ = h/α,

1.32321144325081 < ρ < 1.32321144325082.

For plans on the same grid with k districts each, if m2 ≥ (ρ + ε)m1 with fixed ε > 0 then
S(P2 )/S(P1 ) decays exponentially in m2 or faster. For each 1 < r < ρ there are pairs of exactly
balanced plans with two districts on the same grids such that m2 /m1 → r and this ratio grows
exponentially in m1 .
This is a statement about individual plans. Counting a family can change the answer
exponentially. We prove sharpness on a common sequence of square grids in Section 5. The
upper comparison follows directly by subtracting (2), since k log(1 + m2 /k) = o(m2 ).

1.2

The cost of a corner

Let P now denote a fixed simple rectilinear arc joining two distinct points in the relative
interiors of sides of the unit square, meeting the boundary only at its endpoints and normally
there. Its segments are maximal and have positive length. Write ℓ for its length and b for its
number of turns. Approximate it by any arcs with the same consecutive directions and vertices
on the mesh 1/n, converging vertex by vertex, keeping the endpoints on their sides. For all
large n these separate two connected districts. Indeed the arc is simple by positive separation
of disjoint segments. Each open component is tiled up to cell boundaries, and a path inside it
can avoid the finite set of cell corners. Write mn for the number of cut edges and Rn for the
relative weight.
Theorem 3. There is a positive finite constant C(P ), given by (19), independent of the
approximating sequence, such that
Rn = C(P ) q mn n−1/2−b/18 (1 + o(1)).

(4)

In particular, for one such plan per template in a finite list with coordinate errors O(1/n), retain
first those of minimal length and then among those, the ones with fewest turns. All other shares
in (1) vanish. On the retained set the shares converge if and only if all pairwise differences of
the integer lengths mn are eventually constant. If di are these eventual differences from one
retained reference, the limiting shares are proportional to C(Pi )q di .
Indeed the differences on the retained set are bounded integers, so the retained shares stay
bounded below. Ratios of converging shares force convergence of the corresponding discrete
powers of q. The same reasoning gives every subsequential limit.

2


Theorem 4. There are two fixed partition templates of equal area halves, both with ℓ = 2 and
b = 8, with the following properties.
1. Under nearest coordinate rounding the
√ odds of their shares have positive finite subsequential
limits differing by a factor 17 + 12 2.
2. Under the strip convention above the first share has subsequences converging to zero and
to one, whether or not exact balance is required.
All the indicated subsequences use even grid sizes and involve no rounding ties. Both conclusions
also hold for weights mR.
The latter weight includes a choice of one joining edge between the two trees. The constructions
and their precise indexing appear in Section 9.

1.3

Relation to previous bounds

Procaccia and Tucker Foltz [8] gave a general comparison of plan scores by cut size using degree
bounds in both primal and dual graphs. They report a sufficient factor of about 7.23 for grids.
Tapp [10] relates the score to the number of retained faces for simple grid districts and gives
bounds with a volume term. Zhang [12] determines the maximizers for a single set of fixed
cardinality in the square lattice. Our comparison works at the scale of the interface even when it
is small compared with the volume. It allows holes, junctions and a growing number of districts.
Expansions involving area, boundary length, corners and a continuum determinant have
a substantial history. See Kenyon [6], Izyurov and Khristoforov [5] and Greenblatt [4]. In
particular the powers in (4) for integral dilations of fixed lattice polygons agree with the known
Dirichlet corner formula. Here the vertices may move with the mesh. We obtain the constant
by counting translations of individual loops, isolating a missing area in a bridge bounding box
at each bend. This allows different rounding phases to be compared without assuming uniform
errors in a theorem for fixed polygons. Our negative answer concerns the two specified readings
of [1]. A different size of neighborhood can lead to a different counting problem.

2

Straight paths and Green matrices

Use lattice units for the rest of the proof unless stated otherwise. For z > 4 let K =
(zI − A)−1 , with A the adjacency operator of Z2 . For a simple path p = (p0 , . . . , ps ) put
Kp = (K(pi , pj ))0≤i,j≤s . Let B be the matrix taking successive differences in path order, and
li = (i, 0). Let t(p) count direction changes.
Lemma 5. For M = I or M = B and s ≥ 1,
log

det(M Kp M T )
≤ −4z −6 t(p).
det(M Kl M T )

(5)

Proof. Every entry of Kp − Kl is nonnegative, and its diagonal vanishes. To see this, rotate
coordinates to u = x + y, v = x − y. A walk of length j becomes two independent sign walks.
For a displacement attainable in d steps, both coordinates have magnitude at most d and agree
with d in parity. The count of j step sign walks is symmetric and decreases along each parity
class away from zero, by the binomial formula. Thus the product of the two counts is minimized
at (u, v) = (d, d). Sum with weights z −j−1 . Across a turn, at index separation two, even the
term j = 2 gives an excess z −3 , from two walks versus one.
Put H = Kl−1 . Its off diagonal entries are nonpositive and its row sums are nonnegative.
Indeed, eliminating the complement U of the straight segment gives
H = zI − All − AlU (zI − AU U )−1 AU l .
3


The inverse in this expression is entrywise nonnegative. The vector (zI − AU U )−1 AU l 1 is at most
1 by the walk series, or by applying the inverse on bounded functions to AU l 1 ≤ (zI − AU U )1.
This proves the row assertion. For |i − j| = 2, Hij ≤ −2z −3 by the two detours of four steps on
opposite sides of the line, with all internal vertices in U .
The supporting plane inequality for log det bounds the left side of (5) by tr(J(Kp − Kl )),
where
(
H
M = I,
T
T −1
J = M (M Kl M ) M =
T
−1
T
H − H1(1 H1) 1 H M = B.
For the second identity both matrices annihilate 1 and act identically on the columns of Kl B T ,
which together with 1 form a basis. The subtracted matrix is entrywise nonnegative. Each turn
therefore contributes at most −4z −6 from the two orders of its endpoint pair. All other terms
are nonpositive.
For a finite set D write LD = 4I − ADD for its Dirichlet matrix, retaining diagonal four even
at the boundary. Its inverse is the Green matrix of the graph wired outside D in the electrical
normalization. A uniform spanning tree of this graph contains a given list of distinct internal
edges with probability
T
det(BE L−1
D BE ),
where BE is their oriented incidence matrix with rows indexed by edges. This follows by
Q
multiplying each conductance by 1 + xe and taking the coefficient of xe in the matrix tree
determinant divided by det LD , using det(I + XY ) = det(I + Y X). It is the transfer current
formula [2], also valid with edges to the wired vertex by dropping its column.
Proposition 6. In the wired limit of the square lattice the probability of containing p is at most
e−t(p)/1024 times the straight path probability Ds . The same upper bound holds in any finite
wired set containing the path. For a constant c∗ > 0,
Ds ∼ c∗ s1/4 q s .
Proof. For z > 4 the finite Green matrix is dominated in positive semidefinite order by the
restriction of K, by Schur complementation. Take differences and let z ↓ 4. In Fourier
coordinates the finite support difference vectors vanish at frequency zero, so their quadratic
forms have finite limits by cancellation of the quadratic zero of the Laplacian. This also identifies
the wired limit. Indeed for any such vector the quadratic forms increase both with the domain
and as z decreases, so the two suprema commute. The limiting forms on the path differences
are positive definite by independence of the rows. Apply Lemma 5 with M = B.
For a straight path, integrating out the transverse frequency gives the Toeplitz symbol
Z 2π

f (θ) =
0

2 − 2 cos θ
du
=
4 − 2 cos θ − 2 cos u 2π

s

1 − cos θ
|1 − eiθ |
=q
.
3 − cos θ
|1 − q 2 eiθ |

The last equality uses q 2 + q −2 = 6. The determinant asymptotic is the single root case of
the Fisher and Hartwig formula [3, Theorem 1.1]. The root exponent is 1/2, the jump is zero
and the smooth real log factor has mean log q. Thus the power is 1/4, with a finite positive
prefactor.

3

From paths to plans

In lattice units the bounded faces of Gn have centers at D = {1, . . . , n − 1}2 . The dual graph
has these vertices and a single exterior vertex o, with all edges leaving D wired to o, retaining
multiplicities. Choose k − 1 cut edges connecting the districts as a tree. Delete all other cut
edges in the primal. Every spanning tree of the resulting graph uses the chosen edges and a
4


tree in each district. By planar tree duality, R(P ) equals the probability that a uniform dual
tree contains the set F dual to the deleted edges. In particular F is a forest.
Let J consist of all dual cut edges, with just their incident vertices. Write S for the vertices
of J other than o, and put s = |S|. Every vertex of J has degree at least two, since in the cyclic
list of district labels around a face a change cannot occur just once. This includes the outer face.
The cycle rank of J is k − 1. Indeed the complementary primal graph has k components, which
correspond to faces of the embedded dual cut graph (a dual face for each connected group of
primal vertices joined across uncut edges). Euler’s formula gives the assertion. Thus J has at
most k − 1 components, the sum of degrees in excess of two is at most 2(k − 1), and
m − k ≤ s ≤ m.

(6)

Upper bound. Omit from F the edges incident with o and with vertices of degree at least
three in J. Their total number is O(k), since d ≤ 3(d − 2) for d ≥ 3. What remains is a
collection of O(k) paths, ignoring isolated vertices. Indeed deleting each edge increases the
number of components by at most one, starting with J. Dropping edge requirements increases
the probability. The determinant of the remaining transfer current matrix is at most the product
of its diagonal block determinants by the Hadamard and Fischer inequality. By Proposition 6,
a path with a edges contributes at most C0 (1 + a)1/4 q a . Taking logarithms and using concavity
of log(1 + a) gives the upper estimate of (2). Here m ≥ k − 1 absorbs the O(k) term.
A lower comparison. Put a = ⌈m/k⌉ and take U to consist of the sites of D at maximum
norm distance at most a from S. We have |U | ≤ m(2a + 1)2 . Wiring outside U only decreases
the probability of containing F , by Green matrix order in the transfer formula. All incidences
of F are unchanged, including those to o.
Contract the edges of F in this smaller wired graph. Its tree count is the numerator for this
probability. In addition to o there remain
j = s − |F | = s − m + k − 1 ≤ k − 1
roots representing components of the forest on S ∪ {o}, including isolated vertices there.
Grounding all j roots as well as o gives the determinant det LU \S . By the complementary minor
identity, the ratio of this minor to the contracted tree count is the determinant of the Green
matrix on these j roots in the contracted graph with only o grounded.
Visit the roots in order of first appearance on a traversal of a doubled spanning tree starting
at o. By successive Schur complements, this last determinant is a product of diagonal Green
entries, each with all earlier roots grounded. Such an entry is the resistance to the grounded
set, at most the length of the walk since the previous root, by sending one unit along a path.
Equivalently, the inverse diagonal entry minimizes Dirichlet energy with value one at that root
and zero on the ground, and summing squared differences along the path gives the bound. The
sum of the lengths is at most 2|U |. The product is thus at most (2|U |/j)j for j > 0, and one for
j = 0. Its log is at most Ck log(1 + m/k), by the size of U and monotonicity of x log(1 + 2|U |/x).
Hence
det LU \S
log R(P ) ≥ log
− Ck log(1 + m/k).
(7)
det LU
The correction matters. For a singleton central district on the (2N + 1) square, contracting
its four surrounding faces leaves one additional root. In the full graph its resistance to o is at
P
least N
i=1 1/(8i), by the edge disjoint square cutsets of side 2i sites around the center. Here
the outermost cutset consists of all edges to o. A unit flow spends energy at least 1/(8i) on
each by Cauchy and Schwarz. The sum exceeds one for N = 2048. The localization to U avoids
paying for the size of a large ambient grid.

5


Exact identity for an arc. For a boundary to boundary path take as joining edge the primal
edge crossed at the last step. Then F connects all m − 1 interior sites of the arc to o. With no
extra roots we have exactly
R(P ) =

det LD\S
= det(L−1
D )SS .
det LD

(8)

To get the finite bound (3), use first z > 4 in the Green matrix on the right. Extend the ordered
list of interior sites backwards by u sites in a straight line starting with the boundary site and
continuing out of the box. Conditioning the full lattice Green matrix on these u sites, that
is, taking their Schur complement, gives the Green matrix with just those sites removed. It
dominates the Green matrix on D. Consequently its determinant on S bounds our determinant
from above. It is the determinant on the combined path divided by that on the straight prefix.
Lemma 5 with M = I bounds it by
exp − 4z −6 max(T − 1, 0)
(

) Du+m−1 (gz )

Du (gz )

,

gz (θ) = (z − 2 cos θ)2 − 4
(

)−1/2

,

where Dv (g) is the Toeplitz determinant of order v with symbol g. We used the normal entry
and discarded at most the last turn. The symbol follows by transverse integration. For fixed
z > 4 it is positive and smooth, so by the smooth case of [3, Theorem 1.1] the quotient tends as
u → ∞ to the exponential of m − 1 times the mean of log gz . As z ↓ 4 this mean tends to log q
by dominated convergence, using an integrable logarithm at zero and f = |1 − eiθ |2 g4 almost
everywhere. This proves (3).

4

Loop translations and the lower estimate

For i ≥ 1 sample a simple random walk from the origin conditioned to return after 2i steps.
Let W be its visited set. Define
( )2

pi =

2i
i

16−i ,

ci =

pi
.
2i

The two sign walks give the return probability pi . For any finite U ⊂ Z2 and S ⊂ U ,
write H(U, S, W ) for the number of translations putting W entirely inside U and meeting S.
Expanding both logarithmic determinants in traces yields
log

X
det LU \S
= −|S| log 4 +
ci EH(U, S, W ).
det LU
i≥1

(9)

The killed transition matrix on a finite set has spectral radius less than one, and odd returns
are impossible. Each trace difference counts precisely the rooted loops lost. In particular all
summands are nonnegative.
Write X, Y for the numbers of integer columns and rows in the bounding box of W , and
r = max(X, Y ). The sign walk representation and the reflection principle give
P(r > v) ≤ C exp(−cv 2 /i),

v ≥ 1.

(10)

( 2i ) (2i)

Indeed a sign bridge reaches height u ≥ 1 with probability i+u / i ≤ exp(−u2 /(2i)) by the
product formula for u ≤ i, and never for u > i. Apply the bound to both signs of both bridges
and use the inverse coordinate transform. Also pi = 1/(πi) + O(i−2 ) by Stirling’s formula.
Lemma 7. The loop coefficients satisfy
( )

log 4 −

X

ci = h,

pi EY = 16−i

i≥1

log 4 −

X

ci EY = α.

4i
,
2i

pi E(XY ) = 1/2,

(11)
(12)

i≥1

6


Proof. For n > 2i + 1, the normalized adjacency trace of order 2i on D is pi E[(n − X)(n − Y )].
By the sine basis this trace of (ADD /4)2i is the sum of ((cos u + cos v)/2)2i on the interior mesh
u, v ∈ {πj/n : 1 ≤ j < n}. In each variable the sum equals n times the uniform mean on [0, π]
less the average of the endpoint values, by cosine orthogonality. Comparing the linear and
constant coefficients in n gives (11) for Y and XY . Indeed the mean along one side is the mean
of cos4i (u/2), and the corner average is 1/2.
For the first identity in (11), the planar mean of ((cos u + cos v)/2)2i is pi . Summing the log
series by symmetry and monotone convergence gives the mean of log(4 − 2 cos u − 2 cos v). The
mean over v is arcosh(2 − cos u) = 2 arsinh(sin(u/2)), by factoring the quadratic in eiv . The
integral of arsinh(t sin x) on [0, π/2] has derivative arctan(t)/t by substituting cos x. Integration
from zero to one gives G by the arctangent series. Finally the left hand side of (12) is log 4
4
2
2
plus half the mean of log(1 − cos
√ (u/2)). The factors sin (u/2) and 1 + cos (u/2) have mean
logarithms − log 4 and log((3 + 8)/4) by the same quadratic factorization.
A placement bound. Use S, U, a of (7). For r ≤ a we claim
√
H(U, S, W ) ≥ s − Cr s.

(13)

√
We may assume 1 ≤ r < s/100, since otherwise a large absolute C suffices. Normalize the
bounding box of W to have lower left corner zero. Isolate two vertical strips by splitting lines at
√
√
integer distances between s/8 and s/4 from the left and right sides. Split the middle region
√
horizontally by an integer line in the middle third. Since s ≤ n − 1, these three lines may be
√
chosen to discard at most Cr s points of S within distance r of them, by averaging. In the
√
two strips discard also the points within r of the bottom or top side. This costs O(r s).
For each remaining point in the left strip translate a fixed leftmost site of W to it. Use a
rightmost site in the right strip. In the lower and upper parts of the middle region use a lowest
and highest site respectively. Every translate stays in D by these choices, and in U since r ≤ a.
Within each region the translation vectors are distinct by subtraction of a fixed vector. Across
a splitting line they are distinct since each coordinate changes by at most r. This proves (13).
P
P
Now
ci Er < ∞ by (10), and
ci P(r > a) ≤ C/a2 by summing i−2 exp(−ca2 /i), for
instance on dyadic intervals. Ignoring walks with r > a thus costs at most Cs/a2 = O(k) in the
lower estimate. Equations (9), (13) and (11) give
log

√
det LU \S
≥ −hs − C( s + k).
det LU

With (6) and (7) this proves the remaining inequality of Theorem 1.

5

Why the two rates are sharp

We construct both examples by giving the number xj of cells of the left district in row j, counted
from the bottom. Each row is split into two nonempty intervals. Both districts are connected
along the sides and the interface is a simple arc with
m=n+

n−1
X

|xj+1 − xj |.

j=1

The condition xj + xn+1−j = n guarantees exact balance.

7


Separated rows

Consecutive rows

Figure 1. Both plans have equal district sizes. In the left plan successive long segments fill a rectangle
of dual sites. In the right plan the spacing can grow with the grid.

Take n = u2 with u a multiple of four. In the first plan use xj = n/2 except on the middle
u rows, alternating there between n/4 and 3n/4. Thus m1 = n + un/2. Its interior dual set S is
contained in a rectangle of width n/2+1 and height u+1 together with at most n other sites. For
every fixed W , the translations hitting this rectangle number at most (n/2 + 1 + 2r)(u + 1 + 2r),
and those hitting the other sites number at most n|W |. Together with (13) applied inside the
full box, this gives H(D, S, W )/m1 → 1.
For a prescribed r0 > 0 take an even number v ∼ r0 u of consecutive row blocks in the second
plan. Give the first half of the blocks nearly equal heights summing to n/2 and reflect these
heights for the rest. Alternate n/4 and 3n/4 by blocks. Then m2 = n + (v − 1)n/2. For fixed
W the long horizontal segments are eventually separated from each other and the exterior by
more than 2r. On each, every one of Y transverse placements gives n/2 + O(r) longitudinal
placements, by using any one point of the corresponding row for a lower bound and the entire
row span for an upper bound. The vertical portions contribute at most O(n|W |) additional
placements. Thus H(D, S, W )/m2 → Y .
For both examples we may pass these limits through the series in (9). In fact for a connected
set of s sites, a walk of at most 2s steps visits all of them. Breaking it into pieces of r steps
bounds the number of translations by C(sr + r2 ) using one box per piece. Here m ≥ n, and
for r > n there are no placements. Hence H/m ≤ Cr. By (8) and (11) to (12) the limits of
log R/m are −h and −α respectively. This proves sharpness and Corollary 2.
√
Even the order m of the lower error is needed. On an even grid alternate 1 and n − 1 on
every row. Each district is a tree, so m = n2 − 2n + 2 and S(P ) = 1. By counting placements
in D,
log τ (Gn ) = (n − 1)2 log 4 −

X

ci E[(n − X)+ (n − Y )+ ] = hn2 − 2αn + O(log n).

i≥1

Indeed for i ≤ n2 removing the positive parts costs O(1) in the sum by (10), while the XY
term costs O(log n). For i > n2 the original terms and the tails of the constant and linear terms
in X, Y cost O(1). Thus log R + hm equals −2(h − α)n + O(log n).

6

An exact corner count

Turn now to the moving arcs of Theorem 3. We keep the origin of the walk at its starting point.
Let M (W ) count sites (u, v) in its integer bounding box for which no point of W has both
coordinates at least u, v respectively. This is the area missed when rectangles are drawn from
the lower left corner of the box to each visited site, counting sites rather than Euclidean area.

8


Lemma 8. Put Hn = H(D, S, W ) for the arc on the mesh, in lattice units. There exists δ > 0
depending only on the limiting arc such that, for all large n and each i,
EHn = mn EY − E(XY ) − bEM (W ) + En,i ,

|En,i | ≤ Ci exp(−cn2 /i).

(14)

The formula before the error term holds exactly on multiplying all four quantities inside the
expectations by 1{r≤δn} .
Proof. Choose δ small enough that on the stated event segment lengths, distances between
nonincident segments and distances to nonincident boundary sides exceed 10r. For boundary
distances here one omits the side on which a segment terminates. The assertions follow from
positive separation in the limiting picture. A translation can meet two segments only at a
common bend, in the sense that it meets both arms near that bend. It cannot meet three.
Count translations for each segment, then subtract overlaps.
For a horizontal segment of length L away from the boundary, a row of W with extreme
abscissae lv , hv gives L + 1 + hv − lv placements. The allowed intervals overlap since L > r.
Charge L to the segment, hv + 1/2 to its left end and 1/2 − lv to its right end. Use the same rule
after rotations. For an endpoint on the left wall the first admissible translation is 1 − minW x in
the horizontal coordinate, so its charge becomes minW x − 1/2 per row. By reflection the mean
wall charge summed over rows is −E(XY )/2. There are two wall endpoints. All expectations
in this calculation can include the cutoff, which is invariant under the symmetries.
At a bend rotate or reflect to point the arms to the right and up. The overlap count I is the
number of sites (u, v) in the box for which both the rightward and upward rays from (u, v) meet
W . Indeed −(u, v) translates the walk to the two arms based at zero, and the finite lengths do
not constrain such an overlap. Normalize the box to [0, X − 1] × [0, Y − 1] temporarily, and
denote the coordinates of the walk origin there by (s, t). With hv and ku the normalized row
and column maxima, the two end charges less the overlap are
X

X

v

u

(hv + 1) +

(ku + 1) − I − (X + Y )/2 − sY − tX.

The first three terms count the union of the two ray events. This union has size XY − M (W ).
In fact if the walk reaches the northeast quadrant from (u, v), follow it from a leftmost site
to such a point, using connectedness. At the first entry it meets a ray, including the case
where the starting site is already in that quadrant. The converse is immediate. Reflection gives
E(sY ) = E((X − 1)Y )/2 and E(tX) = E((Y − 1)X)/2. The mean net charge is thus −EM (W ),
as claimed.
Summing the segment terms uses EX = EY . Outside the cutoff, Hn ≤ n2 , mn = O(n) and
XY, M (W ) ≤ r2 . Integration of (10) bounds the entire discarded part by Ci exp(−cn2 /i) after
reducing c.

7

The shape constant

Let B be thepstandard planar Brownian bridge of duration one with independent coordinates,
and let µ = π/2 be the mean range of a coordinate. This follows by integrating the bridge
2
maximum tail e−2x for x ≥ 0 and reflecting. Define M (B) by the same missing set as for W
using ordinary area. Put β = EM (B). We first obtain
√
EM (W ) = iβ + O( i log(2i)).
(15)
By Lawler
and Trujillo Ferreras [7, Corollary 3.2] the linearly interpolated walk of 2i steps
√
and iB, with time rescaled, can be coupled within C log(2i) in uniform distance except with
probability O(i−30 ).

9


Here is the area estimate justifying the use of this coupling. Translate the minimum of
each coordinate to zero. For two traces within distance d in maximum norm, the normalized
traces are within 2d and the box side lengths differ by at most 2d. The closed region dominated
coordinatewise by the first trace in its box, restricted to coordinates at least 2d, translates by
(−2d, −2d) into that of the second. Thus the difference of these areas, and also of box areas, is
bounded by Cd(L + d) with L the larger diameter. For the discrete trace one may take just the
visited vertices, changing the distance by at most one. Replacing their dominated integer sites
by unit squares changes the corresponding area relative to the continuous rectangles by O(r),
by the same translation argument with shift one. The exceptional event contributes O(1) by
Cauchy and Schwarz, (10) and the bridge maximum tail. This proves (15).
Let Ω be the open unit square, A1 , A2 its open pieces cut by P , and ZA (t) the Dirichlet
heat trace for generator ∆/2 on A. Define
(

)

HP (t) = 2πt ZΩ (t) − ZA1 (t) − ZA2 (t) ,
√
FP (t) = HP (t) − ℓµ t.

(16)
(17)

√
In particular HP (t) is the expected area of starting points for which a translated tB stays
inside the square and hits the arc, by the killed heat kernel formula for a Brownian bridge.
Lemma 9. If i/n2 → t ∈ (0, ∞), then
√
n−2 mn EY → ℓµ t.

n−2 EHn → HP (t),
Moreover β = π/18.

Proof. For the first assertion take a uniform point in [0, 1)2 independent of the bridge and round
both coordinates down on the mesh. The probability of the discrete event is exactly EHn /n2 .
Interpolating the lattice walk does not change it since the arc and the walk both follow unit
edges, and exterior contact is forbidden. The coupling above gives convergence in probability
of the translated curves. Almost surely the uniform starting point is on no boundary, and
the Brownian path avoids all vertices of the polygons by polarity of points in two dimensions.
When it first hits a side before the terminal time it visits both sides locally, by the strong
Markov property for Brownian motion and absolute continuity of the bridge on every shorter
time interval. The terminal point is the initial one. These crossings persist under small uniform
perturbations of path and arc, while a path avoiding a closed boundary has positive distance
from it by compactness. Thus the event indicators converge in probability. The assertion about
Y follows from the same coupling and (10).
By (14), (15) and pi E(XY ) = 1/2,
FP (t) = −(π/2 + bβ)t + O(te−c/t )

(t ↓ 0).

(18)

To evaluate the coefficient we use the polygon heat trace expansion of van den Berg and
Srisatkunarajah [11, Theorem
1]. In our normalization the terms are area divided by 2πt, minus
√
perimeter divided by 4 2πt, plus the sum over angles θ of
π2 − θ2
.
24πθ
√
The area terms cancel, and the extra perimeter 2ℓ gives exactly ℓµ t in HP (t). The four
original corners cancel. Each endpoint introduces two right angles giving 2/16. Each bend gives
a pair of angles π/2, 3π/2 contributing 1/16 − 5/144 = 1/36. Hence the linear coefficient in
FP (t) is −2π(1/4 + b/36). Applying (18) to any arc with a bend gives β = π/18.
Write γ for Euler’s constant and put
db =

1
b
+ ,
4 36

Ai = E(XY ) + bEM (W ).
10


Our constant is
log C(P ) = log 4 − γdb −

i≥1

Z ∞

+
0

db
ci Ai −
i

X(

)

FP (t) + 2πdb t 1{t≤1}
dt.
2πt2

(19)

Both parts converge absolutely. For the series use (15) and (11). For the integral use (18) and
0 ≤ HP (t) ≤ 1. When ℓ and b tie, the log ratio of the constants is simply the integral of the
difference of the two HP functions divided by 2πt2 .
Proof of Theorem 3. Since |S| = mn − 1, equations (8), (9) and (12) give
log Rn + αmn = log 4 +

X

ci (EHn − mn EY ).

i≥1

Add Ai inside the parentheses for i ≤ n2 and subtract the corresponding sum outside. The
latter sum is
X
2db log n + γdb +
(ci Ai − db /i) + o(1).
i≥1

The modified sum tends to the integral in (19). Indeed at t = i/n2 its summands multiplied by
n2 converge along every sequence tending to a positive t ̸= 1, by Lemma 9 and ci ∼ 1/(2πi2 ).
For t ≤ 1 their absolute values after multiplication are bounded by Ct−1 e−c/t by (14). For
t > 1 a bound is C(t−2 + t−3/2 ) by (10) and Hn ≤ n2 . These give integrable bounds also for the
associated step functions on ((i − 1)/n2 , i/n2 ], using a constant bound near zero. Dominated
convergence proves the assertion. As 2db = 1/2 + b/18 this proves (4), and the share criterion
follows as in the introduction.

8

The cost of a slope

A different phenomenon already occurs at the leading order if the grid follows a sloping line.
Let a continuous piecewise affine graph y = g(x), 0 ≤ x ≤ 1, lie strictly between the top and
bottom of the square. Assign each cell by its center, with equality assigned below. Thus column
j has height hj = ⌊ng((j − 1/2)/n) + 1/2⌋ below the cut. For all large n both districts are
connected. Write pj (z) here for the probability of displacement z after j unconditioned steps
and set
X
X
1
K(z) =
pj (z)/j,
σ(t) = h(1 + |t|) −
|y − tx|K(z)2 .
2
2
j≥1
z=(x,y)∈Z

Theorem 10. If the affine pieces have horizontal lengths La and slopes ta , then
− log Rn = n

X

La σ(ta ) + Og (log n).

a

We have σ(0) = α. On positive slopes σ is strictly concave and differentiable precisely at the
irrationals. At a reduced positive rational p/d its left derivative minus its right derivative is
2d

X

jK(j(d, p))2 ∼

j≥1

2ζ(3)d
π 2 (d2 + p2 )2

(d2 + p2 → ∞).

(20)

For t ̸= 0 one has σ(t) > α(1 + |t|).
Proof. For a bridge W let wt (W ) be the range of y − tx on W . We claim that the expected
number of translations lost in (9) is obtained from the following deterministic estimate.
H(D, S, W ) = n

X

La (1 + |ta | + wta (W )) + Og (r2 ).

a

11

(21)


Consider one piece with slope t ≥ 0, with equation y = tx + b in lattice units. At integer abscissa
j away from its ends, the interior dual sites are those of heights hj through hj+1 inclusive.
Equivalently
−(1 + t)/2 < y − tj − b ≤ (1 + t)/2.
For negative slope use the same test with 1 + |t|, interchanging the two heights. For fixed
horizontal shift u, the vertical shifts giving a hit are the integers in a union of translates of this
interval. These translates join into a single interval, since neighboring walk sites change the
projection by at most max(1, |t|). Its length is 1 + |t| + wt (W ).
Counting integer shifts costs only Og (r) in total rounding error over any consecutive block
of u. In fact the two interval endpoints are tu + A and tu + B for constants with B − A = l + tj
for integers l, j of size O(r), by the two extreme walk sites. The fractional parts in the difference
of floors thus cancel after shifting the summation by j, leaving at most 2|j| terms. This holds
for every intercept, including ties. Use the estimate for horizontal shifts at distance more than
2r + 2 from all piece ends within the piece. When r is below a sufficiently small fixed multiple
of n, there is then no obstruction from the outer walls. The Og (r) remaining possible horizontal
shifts near vertices and ends allow only Og (r) vertical shifts each by the Lipschitz bound on g.
For larger r the trivial bound H ≤ n2 suffices for (21).
P
The cut size is n a La (1 + |ta |) + Og (1) by monotonicity on each piece. Sum (21) through
i = n2 using Er2 = O(i). The error costs Og (log n), and the tails√of the original sum and of
the proposed leading term cost Og (1) since H ≤ n2 and Er = O( i). Thus the cost per unit
horizontal length is
X
h(1 + |t|) −
ci Ewt (W ).
(22)
i≥1

We recall the cyclic proof of the classical Kac formula for exchangeable steps (see also Spitzer
[9]). For N exchangeable real steps with partial sums Uj starting at zero, the mean range is
PN
j=1 E|Uj |/j when the steps are integrable. Indeed the increase of the running maximum at
step j is the positive part of the smallest nonempty suffix sum. Over the j cyclic shifts of the
first j steps these increases sum to (Uj )+ . For Uj ≤ 0 each vanishes. Otherwise repeat the steps
periodically in both directions. The heights tend to minus infinity backwards, and the prior
maximum for each step is attained within the preceding j times. The increases thus telescope
over a period to Uj . Take expectations and apply the same proof to the negatives.
Apply this identity to projected bridge steps. With z = (x, y), splitting at time j gives
X
i≥1

ci Ewt (W ) =

X

|y − tx|

z

X pj (z)pk (z)
j,k≥1

j(j + k)

=

1X
|y − tx|K(z)2 .
2 z

The final time term vanishes, odd total lengths give zero, and the second equality averages the
two orders. The sums are nonnegative. Finiteness at slopes zero and one gives summability
of (|x| + |y|)K(z)2 . Thus the one sided derivatives on positive slopes can be taken termwise.
Their difference is the sum of |x|K(z)2 on the line y = tx, giving the series in (20) and strict
concavity since the positive jumps are dense. Symmetry gives σ(−t) = σ(t). The range bound
wt ≤ Y − 1 + |t|(X − 1) and Lemma 7 give the asserted lower bound and equality at zero. For
t > 0 the range bound is strict on the walk visiting (0, 0), (1, 0), (1, 1) and retracing its steps.
Finally, K(z) ∼ 1/(π|z|2 ) as the Euclidean norm |z| tends to infinity. To see the
normalization, the two sign walk formula and Stirling’s estimate give, on the allowed parity,
pj (z) =

2 −|z|2 /j
e
(1 + o(1))
πj
2

uniformly when j/|z|2 stays in any compact subinterval of (0, ∞). Globally pj (z) ≤ Cj −1 e−c|z| /j
by bounding each binomial coefficient relative to its central value with the
successive ratios, as
R
in (10). Hence the Riemann sum on one parity gives |z|2 K(z) → π −1 0∞ u−2 e−1/u du = 1/π.
The tails at zero and infinity are uniform by the displayed bound, summing on dyadic intervals.
Substitution proves (20).
12


The strict inequality has a geometric consequence. For a single sloping segment one may
√
instead keep the height constant on blocks of ⌊ n⌋ columns, using the center height of each
block. This gives the same limiting shape and the same limiting cut size divided by n. Yet the
cost divided by n now tends to α(1+|t|). For fixed W , all but a bounded number of segments are
eventually separated from nonincident ones by more than 2r. Counting transverse placements as
√
√
in Section 5 gives H/n → Y + |t|X, since the O( n) ends and bends cost O( n r2 ) placements.
The connected set bound there again permits summation. Thus even prescribing the limiting
length in grid units per n need not identify the exponential rate.

9

Two templates with no limiting share

Choose parameters (a, c, e) from the following table, and set d = 1/3.
a
c
e
P 1/3 2/3 1/11
Q 1/4 5/8 1/13
Start at (a, 0) and follow the vertices
(a, e),

(c, e),

(c, d),

(1/2, d),

(1/2, 1/2).

Complete the arc by rotation through π about the center. The middle two vertical pieces merge.
Each arc has eight bends, divides area equally by symmetry and has length 4c − 2a = 2.
Q

P

Figure 2. The two fixed templates. The marked horizontal portions are the only places where labels
may vary on the strip subsequences. Lengths in the proof use the exact fractions in the table.

Rounding. For a mesh with sufficiently large even n round the coordinates in the lower
half to their nearest grid lines, and reflect the choices in the upper half. The resulting plans
are balanced. If A, C are the rounded values of na, nc, the discrete length is 4C − 2A. On
n ≡ 0, 8, 16 (mod 24) the lengths for P are respectively 2n, 2n − 2, 2n + 2, and for Q the length
is always 2n. None of the coordinates is at a rounding tie. By Theorem 3 the limiting odds for
P against Q are respectively
)
C(P ) (
1, q −2 , q 2
C(Q)
√
in the indicated order. The largest divided by the smallest is q −4 = 17 + 12 2. This argument
also applies if each weight is multiplied by its cut size.

13


Counting a strip. Label the two pieces by their left and right sides. Call a plan admissible
if the labels of all cell centers at Euclidean distance greater than 1/(16n) from the template
interface agree with the template, and both districts are connected. We can also require the
district sizes to be equal. Consider two progressions:
n mod 3432 n mod 24 n mod 11 n mod 13
1248
0
5
0
0
0
6
2112
In each, one template lies entirely on grid lines, so its only admissible plan is the exact one. For
the other, the marked heights in Figure 2 have distance 1/22 or 1/26 in lattice units from a row
of centers. All other segments are aligned. Thus P admits choices in the first progression, Q in
the second. On either progression the nearest rounded plans both have mn = 2n, and the ratio
of their weights converges to a positive finite constant.
For the template admitting choices start with the rounded plan. Along the lower marked
segment choose every third eligible cell in the indicated row, staying at least three units from
the ends. There are Jn ≥ c0 n choices for some c0 > 0 and all large n. Independently for each
choice we may switch its label and that of its rotated partner. These switches preserve exact
balance and produce distinct simple arcs. Each switched cell replaces one side by the other
three sides of its square, and the detours are disjoint and away from every other segment. The
new sites of the dual path are two per switched cell. No old sites disappear.
If j pairs are switched, the relative weight is at least 4−4j times the rounded weight by
(8). In detail, deleting one further index from a Dirichlet determinant multiplies it by the
corresponding inverse diagonal, which is at least 1/4 by the walk series. Hence the strip weight
is at least
Rrounded (1 + 1/256)Jn .
It dominates the other template’s single weight exponentially. This remains true after dropping
balance or multiplying each weight by its cut size, since our detours only increase that size.
Theorem 4 follows.

10

Exact checks and scope

The constants in the comparison can be enclosed using rational arithmetic. For G integrate
− log x/(1 + x2 ) on [0, 1] and expand the reciprocal as a geometric series in (1 − x2 )/2. The
sum through k = 63 is
( )
63
k
X
X
k
(−1)j
2−k−1
j (2j + 1)2
j=0
k=0
with positive remainder at most 2−64 . Use the alternating arctangent series with
√ 64 terms
and the first omitted term in π = 16 arctan(1/5) − 4 arctan(1/239). Bracket 2 by integer
square root at denominator 268 and use α = 2 arctanh q, bounding the tail after 64 terms by
2q 129 /(129(1 − q 2 )). This gives the following strict bounds, displayed as numerators over 1014 .
Lower

Upper

h
116624361612327 116624361612328
α
88137358701954 88137358701955
h/α 132321144325081 132321144325082
The accompanying verifier checks these intervals and compares primal tree counts with contracted
dual determinants for all 6 + 53 + 627 unordered connected bipartitions of grids of sides two
through four. As a separate check on the corner calculation, it enumerates all rooted walks
returning at time 2i through i = 4. The sums of M (W ) are 0, 4, 96, 1852 respectively. For each
14


time it counts translations directly for three arcs with zero, one and two bends, with segment
lengths at least i + 2, and checks the formula of Lemma 8 without an error term. In these
examples the walk spans at most i steps along either axis, so all requisite separations hold
directly. For the slope calculation the verifier compares the range sum with the convolution
of two displacement counts at each of these four return times. At slope 2/5, for example, the
sums over bridges of the range of 5y − 2x are 14, 222, 3308, 49262.
The Lean proofs cover the walk recursion and straight displacement comparison, the finite
signed sum used in the determinant comparison, the quadrant and placement arguments at
the level of individual sites, cancellation between shifted sums of integer remainders, and
arithmetic of the examples and their multiplicities. The graph identities, analytic inequalities
and limiting arguments are mathematical proofs in the text. No finite enumeration substitutes
for an asymptotic step.

References
[1] American Institute of Mathematics. Mathematical foundations of sampling connected balanced graph
partitions. Problem 5.2, J. Mattingly, Perimeter in the limit. AIM Problem Lists, Section 5.
[2] R. Burton and R. Pemantle. Local characteristics, entropy and limit theorems for spanning trees
and domino tilings via transfer impedances. Ann. Probab. 21 (1993), 1329 to 1371.
[3] P. Deift, A. Its and I. Krasovsky. Asymptotics of Toeplitz, Hankel, and Toeplitz plus Hankel
determinants with Fisher and Hartwig singularities. Ann. of Math. 174 (2011), 1243 to 1299. arXiv
0905.0443.
[4] R. L. Greenblatt. Discrete and zeta regularized determinants of the Laplacian on polygonal domains
with Dirichlet boundary conditions. J. Math. Phys. 64 (2023), 043301. arXiv 2102.04837.
[5] K. Izyurov and M. Khristoforov. Asymptotics of the determinant of discrete Laplacians on
triangulated and quadrangulated surfaces. Comm. Math. Phys. (2022). arXiv 2007.08941.
[6] R. Kenyon. The asymptotic determinant of the discrete Laplacian. Acta Math. 185 (2000), 239 to
286.
[7] G. F. Lawler and J. A. Trujillo Ferreras. Random walk loop soup. Trans. Amer. Math. Soc. 359
(2007). arXiv math/0409291.
[8] A. D. Procaccia and J. Tucker Foltz. Compact redistricting plans have many spanning trees. SODA
(2022), 3754 to 3771. arXiv 2109.13394.
[9] F. Spitzer. A combinatorial lemma and its application to probability theory. Trans. Amer. Math.
Soc. 82 (1956), 323 to 339.
[10] K. Tapp. Spanning tree bounds for grid graphs. Electron. J. Combin. 31 (2024), P1.26.
[11] M. van den Berg and S. Srisatkunarajah. Heat equation for a region in R2 with a polygonal boundary.
J. London Math. Soc. 37 (1988), 119 to 127.
[12] J. Zhang. Spanning tree maximization forces isoperimetry in the square lattice. arXiv 2605.23773,
version 3 (2026).

15
