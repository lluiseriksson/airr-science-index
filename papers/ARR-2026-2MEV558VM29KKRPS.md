# When does a group determinant recover the permanent? Signs, lattice polygons and powers of sparse circulants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2MEV558VM29KKRPS/](https://airr.science/papers/ARR-2026-2MEV558VM29KKRPS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2MEV558VM29KKRPS/ARR-2026-2MEV558VM29KKRPS-v1.pdf](https://airr.science/papers/ARR-2026-2MEV558VM29KKRPS/ARR-2026-2MEV558VM29KKRPS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2MEV558VM29KKRPS` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, eq_puzzle_p4_newton_minkowski
- **AIRR-RATING-1.4 Screening:** 7.25/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262mev558vm29kkrps.v1](https://n2t.net/ark:/77985/a1arr20262mev558vm29kkrps.v1)

## How to Cite

> Lluis Eriksson (2026). When does a group determinant recover the permanent? Signs, lattice polygons and powers of sparse circulants. AIRR.SCIENCE, ARR-2026-2MEV558VM29KKRPS (v1). https://airr.science/papers/ARR-2026-2MEV558VM29KKRPS/

```bibtex
@article{arr_2026_2mev558vm29kkrps,
  author  = {Lluis Eriksson},
  title   = {{When does a group determinant recover the permanent? Signs, lattice polygons and powers of sparse circulants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2MEV558VM29KKRPS (v1)},
  url     = {https://airr.science/papers/ARR-2026-2MEV558VM29KKRPS/},
}
```

## Abstract

We classify all restrictions of finite abelian group matrices for which taking absolute values of the determinant coefficients gives the permanent. For connected supports the answer consists of at most three shifts and the four-element parallelograms. Repeated components yield a second threshold. A three-term progression of odd component order survives two copies and fails at three. Progressions of even order and an exceptional triple of order seven survive every power. The cyclic case classifies the supports in Question~2.2(2) of De Poi et al. Two arguments give the converse. A balanced eight-cycle extends to a matching except for an explicit obstruction of exponent two. For Newton polygons with the toroidal dimer sign rule we identify every coefficient losing magnitude in the square with the doubled center of a unimodular flip. A Minkowski sum formula gives all subsequent losses.

## Full Text

AIRR.SCIENCE · ARR-2026-2MEV558VM29KKRPS v1 [Mathematics] 17 Dec 2026

When does a group determinant
recover the permanent?
Signs, lattice polygons and powers of sparse circulants
Lluis Eriksson

Abstract
We classify all restrictions of finite abelian group matrices for which taking absolute
values of the determinant coefficients gives the permanent. For connected supports the
answer consists of at most three shifts and the four-element parallelograms. Repeated
components yield a second threshold. A three-term progression of odd component order
survives two copies and fails at three. Progressions of even order and an exceptional
triple of order seven survive every power. The cyclic case classifies the supports in
Question 2.2(2) of De Poi et al. Two arguments give the converse. A balanced eight-cycle
extends to a matching except for an explicit obstruction of exponent two. For Newton
polygons with the toroidal dimer sign rule we identify every coefficient losing magnitude
in the square with the doubled center of a unimodular flip. A Minkowski sum formula
gives all subsequent losses.

1

The coefficient identity

Write |F |c = u |fu |X u for F =
and a nonempty set S ⊂ G let
P

(

Mij =

Xj−i
0

P

u fu X

j − i ∈ S,
j−i∈
/ S,

u . For a finite abelian group G written additively

D = det M,

P = per M

(i, j ∈ G).

Use one indeterminate per shift. Fix s0 ∈ S, set H = ⟨S − S⟩, m = |H|, and put r = k[G : H]
for an integer k ≥ 1. Translate S by −s0 to view it in H. A progression is a set {z, z+a, z+2a}
of three distinct points. A parallelogram consists of four distinct points that split into two
pairs of equal sum. These definitions are invariant under translation.
Theorem 1. The identity
|Dk |c = P k

(1)

holds precisely in the following cases.
|S|
1 or 2
3
3
3
3
4

Condition on the support in H

Allowed r

arbitrary
progression, m even
progression, m odd
nonprogression, m = 7
other nonprogression
parallelogram

all
all
1, 2
all
1
1

In every other case some coefficient of P k − |Dk |c is strictly positive.

1


For a circulant of order N one takes G = Z/N Z. Then [G : H] = gcd(N, s − s0 : s ∈ S),
so the test at k = 1 needs only the support. For example, on Z/21Z the triples {0, 3, 6} and
{0, 3, 9} have the same number and size of components. Only the second satisfies (1). The
positive cases give an exact evaluation of the weighted perfect matching partition function
from a single symbolic determinant. One takes coefficient magnitudes before specialization.
Relation to earlier work. Loehr, Warrington and Wilf [8] established the connected
cyclic three-shift identity for {0, 1, b}. De Poi, Mezzetti, Michałek, Miró-Roig and Nevo
[3, Question 2.2 and Theorems 2.3 and 2.4] treated general connected cyclic triples and
gave examples of failure for disconnected triples and larger supports. Theorem 1 gives a
necessary and sufficient condition for part (2) of their question. Part (1) asks whether the
sets of monomials agree. This weaker question can have a positive answer in the presence
of cancellation. For instance all prime-power cyclic orders have the support property by
specialization of [2]. On Z/7Z the four shifts {0, 1, 2, 4} fail (1).
The signs in the positive connected cases have a classical torus interpretation [7, Section 3.1.2]. Our main issues are necessity, how aggregation across components changes
signs, and the precise location of losses. We first give a general calculation with signed
Newton polygons, then derive the connected sign formula by lattice paths. We use Eppstein’s
classification of point sets with a unique triangulation [4] and the small-degree generation
theorem for toric surfaces [1, Section 2]. The finite group argument uses a small-set expansion
proof included below.
Reduction to connected blocks. Permuting columns to translate S costs one global sign.
The result is a block diagonal matrix with [G : H] identical blocks. Write D0 , P0 for the
two polynomials of one block. The test becomes |D0r |c = P0r . In the expansion into ordered
tuples of permutations, a monomial getting p positive and n negative contributions has defect
p + n − |p − n| = 2 min(p, n). Thus one pair of opposite signs suffices for failure. Appending
identical permutations preserves failure, as does enlarging the support in a fixed group. An
obstruction on a subgroup extends to the whole group by using identical bijections on all
other cosets, after translating the support. With at most two shifts the connected block
permits only constant shifts, since using the nonzero generator forces its use at the next row
and hence everywhere. Their multiplicities in a tuple are determined by the exponents. This
settles the first line.

2

Loss of magnitude in a signed Newton polygon

Let L be a rank-two lattice, K a two-dimensional lattice polygon, A = K ∩L, and Aj = jK ∩L
for j ≥ 0, with Aj = ∅ for j < 0. Choose a basis of L. Consider a Laurent polynomial
F =

X

(−1)v1 v2 +λ(v) cv X v ,

cv > 0,

(2)

v∈A

where λ is affine modulo two. The hypothesis is basis independent, since an invertible binary
linear change preserves the polar form of v1 v2 . Translation changes only the affine term.
Define

Bj = supp (|F |c )j − |F j |c .
Thus Bj records strict loss, including complete cancellation. A fine chamber of the secondary
fan of A means a maximal chamber corresponding to a regular triangulation using every
point of A. A unit parallelogram has lattice area one. Let U be the set of sums of opposite
corners of all unit parallelograms in K.

2


Theorem 2. For (2) one has B2 = U . Its elements are exactly the doubled centers of possible
flips between fine chambers. In particular B2 is empty if and only if there is just one fine
chamber. For all j ≥ 2,
Bj = (U + Aj−2 ) ∪ (B3 + Aj−3 ).
(3)
If at least four boundary lattice points occur, the first summand alone gives Bj . The least j
with loss is


2


3



∞

if there is more than one fine chamber,
if there is one fine chamber and all four classes modulo 2L occur,
if a class modulo 2L is absent.

Proof. A decomposition of an exponent into j points of A contributes a nonzero term. Call
the four residues in L/2L colors. For two decompositions of equal length and sum, the four
differences in color multiplicities, reduced modulo two, have zero total and zero vector sum.
They are therefore all equal. Only the color (1, 1) enters v1 v2 , and the affine term cancels.
Hence opposite signs occur precisely when all four differences are odd. This already proves
the missing-color assertion.
Quadratic loss at a prescribed sum. Two pairs with the same sum x and opposite signs
must use all four colors. They form the diagonals of a parallelogram of odd lattice area,
because the two adjacent side vectors are independent modulo two. Conversely such a
parallelogram gives a loss at x. Choose one of minimum area with this center and odd area.
If the area exceeds one, Pick’s theorem supplies a lattice point z other than the corners. The
point x − z is also in the parallelogram. The center is nonintegral since each diagonal joins
distinct colors. Translation by x modulo two pairs the colors into the two diagonal pairs.
Keep the diagonal whose colors avoid the color of z, and use z, x − z for the other. The
four colors are again distinct. The area decreases strictly. Indeed the distance from the kept
diagonal’s line is maximized on each side only at the discarded corner. This is a contradiction.
The center has been preserved, proving B2 = U .
Regularity. A flip using all points on both sides exchanges the diagonals of an empty
convex quadrilateral. A collinear circuit would insert or delete a point. Any empty convex
lattice quadrilateral is a unit parallelogram. To see this, put a diagonal at (0, 0), (1, 0) and
the opposite vertices at (0, 1), (t, −1) by unimodularity of the two empty triangles. Crossing
requires 0 < t < 2. Thus t = 1. Conversely put any unit parallelogram at the standard
square. Lifting by i2 + j 2 on the entire configuration makes the square a lower cell, since
i(i−1)+j(j −1) vanishes there and is positive at all other integer points. Strict tangent planes
expose every point. A small generic rational perturbation within the square’s coplanarity
hyperplane preserves these facts and avoids every other circuit hyperplane. This is possible
because a distinct minimal affine dependence has a different support. Moving to either side
gives adjacent fine chambers with the two diagonals. If no empty quadrilateral exists, the
triangulation using all points is unique by [4, Theorem 1]. A fine regular triangulation always
exists by generic perturbation of a strictly convex quadratic lifting.
Propagation. Every Al for l ≥ 1 is the l-fold sum of A. Indeed, a triangulation using
every lattice point has unimodular triangles, so the barycentric coordinates of x/l in one of
them become nonnegative integers after multiplication by l. Adjoining the same terms to
two products of opposite sign gives inclusion of the right side of (3) in Bj .
For the converse use Koelman’s theorem as stated in [1, Section 2]. The kernel of Yv 7→ tX v
for v ∈ A over Q is generated by homogeneous binomials of degrees two and three, with
degree two sufficient when |∂K ∩ L| ≥ 4. In each multidegree (j, x), join products that differ
by one such substitution. This graph is connected. Otherwise the sum of coefficients on
one component vanishes on all monomial multiples of the generators in this multidegree, yet
fails to vanish on a difference across components in the kernel. A path between products of
3


opposite signs contains a sign-changing substitution. Removing the common factor gives the
desired term of (3).
Why the cube suffices. Suppose all colors occur. In a fine triangulation every triangle
uses three colors. Since the graph of triangles joined along edges is connected, some adjacent
triangles have different missing colors. Normalize them as above with opposite vertices
(0, 1), (t, −1). Now t is odd, and t = 1 would give a unit parallelogram. For t < 1 exchange
the shared endpoints and shear to restore the normalization, replacing t by 2 − t. Thus in the
remaining case t = 2h + 1 with h ≥ 1. The points (h − 1, 0), (h, 0) belong to K by convexity,
since the midpoint of the opposite vertices is (h + 1/2, 0). The relation
(0, 1) + (2h + 1, −1) + (h − 1, 0) = 3(h, 0)

(4)

uses four colors with odd multiplicities. This gives a cubic loss.
If Bd ̸= ∅ then at least |Aj−d | coefficients lose magnitude at every j ≥ d. Pick’s formula
leaves only OK (j) possible exceptions when d is the first loss. Boundary lattice points of jK
are exceptions, because all their summands lie on one supporting edge, with at most two
colors. Thus the number of exceptions has order j.
Theorem 2 applies, for example, to the characteristic polynomial of a periodic bipartite
torus dimer model with positive weights and two-dimensional Newton polygon, in height
coordinates. The sign rule is classical [7], and full support is the theorem of Ibeas Martín [6].
See also Nisse [9] for this sign and support condition in the study of Harnack curves. For a
dimer polynomial a power models independent copies recording their total height. It need
not describe a connected cover.

3

The connected sign formula

Consider a connected support {0, a, b} or {0, a, b, a + b} in H, with the displayed elements
distinct. Put
L = {(i, j) ∈ Z2 : ia + jb = 0 in H}.
It has index m. For a permutation let x, y, z count shifts a, b, a + b respectively, using z = 0
in the triple. Its displacement v = (x + z, y + z) belongs to L by summing the differences of
columns and rows.
Lemma 3. Every such permutation has sign
/
(−1)x+y+z+1{v∈2L}
.

(5)

For a triple every point of Tm ∩ L, where Tm = conv{(0, 0), (m, 0), (0, m)}, occurs as a
displacement.
Proof. Identify the vertices with Z2 /L. Draw every nontrivial cycle with unit steps east, north
or northeast. In the plane the possible edges intersect only at endpoints or by coincidence.
Integral translations preserve this property. Thus each cycle is simple on the torus and
different cycles are disjoint. A cycle has a nonzero period w ∈ L in the closed positive quadrant.
Its infinite lift is a graph in coordinates (t, s) = (i + j, i − j), of the form s = αt + f (t) for
bounded periodic f . If w = qu for u ∈ L, q > 1, translating the lift by u gives either a
disjoint graph or the same graph. Indeed, touching would force a common vertex and the
continuation is unique in both directions. A disjoint graph is strictly above or below the
original. Iterating q times contradicts periodicity. Equality gives a repeated projected vertex
before the end of the cycle, since integral points on the path are vertices. Thus w is primitive
in L.

4


Different slopes would force two graphs to meet, by their bounded deviations from lines.
Consequently all nontrivial cycles have the same primitive period and orientation. If there
are l such cycles then v = lw and l is odd exactly when v ∈
/ 2L. The empty family gives
v = 0. There are x + y + z moved vertices, proving (5).
For existence in the triple, write a nonzero v ∈ Tm ∩ L as l(u, w) with (u, w) primitive
in L, and put s = u + w. The integer height h(i, j) = uj − wi changes by a multiple of m
under L. Build a path from zero by stepping east if h ≥ w and north otherwise. It stays in
[0, s) and updates height by u modulo s. After s steps it has height zero and displacement
(u, w). Two vertices among the first s congruent modulo L would have equal heights, since
s ≤ m. Their nonzero difference would be a multiple of (u, w) in L of smaller coordinate sum,
which is impossible. Take l translated copies with starting heights 0, s, . . . , (l − 1)s. Such
translations exist, for example by multiples of (−1, 1). Their height intervals are disjoint
modulo m since ls ≤ m. These cycles, with fixed points elsewhere, realize v. The identity
realizes zero.
This proves (1) for both connected shapes when r = 1. For a triple suppress the variable
for shift zero by homogeneity. Then D0 has full support in the Newton triangle Tm in lattice
L. In any basis of L, 1{v∈2L}
equals v1 + v2 + v1 v2 modulo two. Hence (2) applies and
/
P0 = |D0 |c . Forgetting the shift-zero exponent is reversible at each fixed power.

4

Which triples survive aggregation?

Lemma 4. If the triangle for {0, a, b} has no unit parallelogram and a does not generate H,
then a = 2b and H is cyclic of even order.
Proof. Let d = ord(a) and e = m/d. Since b generates H/⟨a⟩, a basis of L is (d, 0), (s, e)
with 0 ≤ s < d. The origin, the two basis vectors and their sum form a unit parallelogram if
s + d + e ≤ de. For d ≥ 2, e ≥ 3 this follows from d(e − 2) ≥ e − 1. For e = 2 only s = d − 1
escapes. Then (d − 1)a + 2b = 0, so a = 2b and b generates H.
Lemma 5. For triples the allowed powers are exactly the four three-element rows of Theorem 1.
Proof. We first find the candidates for survival at the square. A nongenerating difference can
always be made a by translation and relabeling, so Lemma 4 handles that case. Otherwise H
is cyclic, and after normalization the triple is {0, 1, b} with 1, b, b − 1 units. This forces m
odd. All three edges of Tm are primitive in L, since a step along each edge corresponds to a
difference of two shifts. The area in L is m/2 and Pick’s theorem gives (m − 1)/2 interior
points.
If there is no unit parallelogram, there is no empty convex quadrilateral. By the classification following Theorem 1 in [4, Section 5], a noncollinear configuration of more than six
points with this property has all but at most two points on one line. For m > 7 our line
must contain a corner, and cannot contain two because the edges are primitive. It contains
every interior point. Taking this corner as the origin permutes the three barycentric counts,
hence replaces the shifts by a translated, reordered triple and takes the congruence lattice
isomorphically to the new one. More explicitly, each new pair of counts selects two entries
from (m − x − y, x, y), with the remaining shift subtracted from all three. The positive
primitive step (u, w) on the line in the new lattice satisfies
m−1
(u + w) ≤ m − 1.
2
Thus u = w = 1, and the two new shifts are negatives of each other. This is a progression.
For m = 3, 5 all triples are progressions. For m = 7, b = 2, 4, 6 give progressions and b = 3, 5
are equivalent by exchanging the two nonzero shifts and rescaling.
5


For a progression normalize to {0, 1, 2} in Z/mZ. The coordinates (w, y) = ((x + 2y)/m, y)
identify L with Z2 . The full support becomes
(0, 0),

(2, m),

(1, j)

(0 ≤ j ≤ ⌊m/2⌋).

(6)

When m is even the class (0, 1) modulo two is absent. When m is odd, a four-color pair
equality would use both endpoints and two distinct middle points. Pairing one endpoint on
each side fails in the first coordinate. Pairing both together fails in the second, since the two
middle heights sum to less than m. Thus the square survives. For m = 2h + 1, h ≥ 1, the
opposite-sign relation
(0, 0) + (2, m) + (1, h − 1) = 3(1, h)
kills the cube. Finally for {0, 1, 3} modulo seven the points in (x, y) coordinates are
(0, 0), (7, 0), (0, 7), (1, 2), (2, 4), (4, 1).
Here ordinary coordinate parity identifies L/2L with F22 because m is odd. The class (1, 1) is
missing. In fact (5) gives positive sign at all six points. Theorem 2 and propagation finish
the proof.
For the last case one obtains, in the order of variables 0, 1, 3,
r


P0r = D0r = A7 + B 7 + C 7 + 7(A4 BC 2 + A2 B 4 C + AB 2 C 4 )

.

(7)

For example, the coefficient 7 of A4 BC 2 counts translates of the cycle of steps 1, 3, 3. The
affine transformation s 7→ 2s + 1 permutes the shifts cyclically, giving the other two. The
one-copy calculation is a special case of the known three-line formula.

5

Four shifts and the converse

5.1

Two copies of a parallelogram

Write S = {0, a, b, a + b}. Every triple of its corners generates H by differences. If two copies
survive, each triple must survive two copies. If a difference fails to generate, Lemma 4 forces
each of the two remaining points to be a midpoint of this pair. For a diagonal, translate the
pair to 0, a + b. Then 2a = a + b, impossible. For a side 0, a we get 2b = a = 2(a + b), so
2a = 0 and b generates a cyclic group of order four.
Otherwise H is cyclic of odd order. Normalize a = 1. Outside m = 7, both {0, 1, b} and
{0, 1, 1 + b} must be progressions. Thus
b ∈ {2, −1, 1/2} ∩ {1, −2, −1/2} (mod m).
Excluding 0, 1, −1 leaves only m = 5 (multiply by two and compare). For m = 5 the two
possibilities 2, 3 are inverses. For m = 7 inversion pairs 2, 4 and 3, 5. Inversion here rescales
the parallelogram and exchanges its two side directions.
The table rules out all remaining cases. Each word lists the images of 0, . . . , m − 1 in
order. The pair (p, q) has the same shift counts as (id, t) and the opposite sign. Counts are
ordered by 0, 1, b, 1 + b.
m

b

p

q

t

counts

sgn(p) sgn(q)

4
5
7
7

2
2
2
3

3120
31240
3125460
4123560

2103
31204
3125406
4123056

3201
32410
3254601
4263510

(4, 1, 2, 1)
(5, 2, 1, 2)
(7, 2, 3, 2)
(8, 3, 1, 2)

+
−
−
+

This proves the sharp one-copy limit for parallelograms.
6


5.2

A small expansion lemma

We now assume |S| = 4, H = ⟨S − S⟩, and S is not a parallelogram. A nonzero translation
preserving S would partition it into two pairs with equal difference, or make it a coset of a
cyclic group of order four. Both give parallelograms. Thus S has no nonzero period.
Lemma 6. If S contains no coset of a subgroup of order three, then
|X + S| ≥ |X| + 4

whenever |X| ≥ 2,

|H \ (X + S)| ≥ 2.

Proof. Suppose the minimum boundary κ = |X + S| − |X| subject to these two constraints
is at most three. It is positive because equality of all four translates of X would force X
to be invariant under H. Choose a minimizer W of least size h. For B = H \ (W + S) we
have (S − B) ∩ (−W ) = ∅, so −B is eligible and has boundary at most κ. Thus |B| ≥ h and
2h + κ ≤ m.
Distinct translates W, W ′ meet in at most one element. Indeed, for I = W ∩ W ′ of size at
least two and J = W ∪ W ′ ,
|I + S| + |J + S| ≤ 2(h + κ),

|I + S| ≥ |I| + κ.

Then |J + S| ≤ 2h − |I| + κ ≤ m − 2, making J eligible. Both bounds are tight and I
contradicts minimality of h.
If the period subgroup U of W has size at least two, any intersecting translates coincide
because intersections are unions of U -cosets. All differences of W therefore lie in U , and W
is a single coset. Now |U | divides κ, so |U | = 2 or 3, and S meets exactly two cosets of U .
For size two these are two full pairs. For size three the only allowed split is two plus two, and
both pairs can be oriented with the same difference. Either case gives a parallelogram.
Hence distinct translates have intersection at most one and there are no periods. The
four translates by S yield
h + κ ≥ 4h − 6,
so h ≤ 3. If h = 2, two translates of S overlap at least three times. Equivalently there are at
least three directed edges s 7→ s + t inside S for some nonzero t. Two vertex-disjoint edges
give a parallelogram. For 2t = 0 the directed edges come in reverse pairs and there must be
two disjoint ones. Otherwise the components are paths and cycles, and without disjoint edges
three edges require a triangle, the excluded coset.
Finally let h = 3. Equality forces κ = 3 and every two of the four translates of W to meet.
All nonzero differences of S therefore belong to the six ordered differences of W . Those six
are distinct by the intersection bound, and none is an involution. Each nonzero difference of
S occurs at most twice by the preceding directed-edge argument. The twelve ordered pairs
therefore give exactly six differences, each twice. Up to reversal these give three paths of
length two, partitioning the six edges of the complete graph on S. Their middle vertices are
distinct, since a middle vertex consumes two incident edges. Translate the fourth vertex to
zero. It is an endpoint in all three paths, as it has degree three. Every other vertex x is thus
the middle of 0, x, 2x. Each nonzero vertex is an endpoint once besides being a middle vertex
once. Doubling permutes the three nonzero vertices without a fixed point. They are x, 2x, 4x
with 7x = 0, so m = 7, contradicting m ≥ 2h + κ = 9.

5.3

Completing an eight-cycle

Lemma 7. A connected four-element support which is not a parallelogram admits two
permutations of opposite sign with the same shift counts.

7


Proof. Choose a cyclic order a, b, c, d of the elements of S. Use the four rows R = S and the
four columns
C = {a + b, b + c, c + d, d + a}.
Adjacent sums differ by distinctness and opposite sums by the assumption on S. The columns
form a parallelogram since opposite pairs have the same total. In these rows choose as shift
the successor in the cyclic order, or in all four rows choose the predecessor. Each shift occurs
once and the two column lists differ by a four-cycle. A matching between the remaining rows
and columns completes both choices with opposite signs.
First suppose there is no coset of size three in S. A failure of Hall’s condition on the
remaining graph would give a nonempty X ⊂ H \ S with
|(X + S) \ C| < |X|.
For a singleton this forces a translate of S to equal C, impossible. For larger sets we have
|X + S| ≤ |X| + 3 ≤ m − 1. Lemma 6 forces |X + S| = m − 1, X = H \ S, and C ⊂ X + S.
The missing point g then satisfies g − S = S. There is at most one such g, since composing
two reflections gives a translation preserving S. If a distinct pair sums to g, choose the order
with that pair adjacent from the start. Then g ∈ C, precluding this failure. If there is no
reflection there is no condition on the order.
The only reflection left fixes each shift, so all 2s = g. Translating one shift to zero leaves
three generators of order two. Dependence would make a parallelogram. Thus H = F32 with
shifts 0, 1, 2, 4 in binary notation. In row order 0 through 7 the words
01236475,

01324765

give opposite signs and the same counts (4, 2, 2, 0) directly.
Now suppose S = U ∪ {t} after translation, with |U | = 3 a subgroup and t ∈
/ U . Put
l = [H : U ] ≥ 2 and label cosets U + it cyclically. All within-coset edges are available and
the shift t is a bijection to the next coset. In our cyclic order put u ∈ U opposite t. The
two removed columns in coset zero are u + v for v ∈ U \ {u}, leaving 2u. The two removed
columns in coset one are t + v for those same v, leaving t + u. The remaining rows number
zero in coset zero, two in coset one and three in each later coset.
Use one forward edge from each coset 1, . . . , l − 1, the last landing at 2u. For l > 2 the
last source is unrestricted, and each earlier edge may start at any remaining row in its coset.
For l = 2 choose u so that 2u ̸= 2t, possible since doubling permutes U . Then the source
2u − t is available in coset one. The unused row and column counts now agree in every coset,
and complete bipartite graphs within them finish the matching.

5.4

Five or more shifts

It remains to show that any five shifts force cancellation. If a four-subset fails to be a
parallelogram, apply Lemma 7 in its difference subgroup and extend. Suppose instead all
five four-subsets are parallelograms. After translating, fix a triple 0, a, b. Any fourth point
completing it must be one of a + b, a − b, b − a. Relabeling the triple lets us write the two
additional points as b + a, b − a. Indeed the three expressions are obtained by subtracting
twice one of the triple from the sum of all three, and permutations act on these choices.
The four points 0, b, b + a, b − a force b = 2a or b = −2a. The four points 0, a, b + a, b − a
force a = 2b or 3a = 0. Order three would put all five in a group of size three. Combining the
remaining equations gives ord(a) = 5. In this cyclic subgroup the shifts are all five elements.
The words 03142 and 04321 each use every shift once and have opposite signs. This settles the
five-element case and hence every larger support by restriction. Together with the preceding
lemmas it proves Theorem 1.
□
8


6

Exact secondary polytopes and checks

For the triple 0, 1, b in Z/mZ, dehomogenize at shift zero and use the lattice of Lemma 3.
In the table N counts its points in Tm , V counts all vertices of the secondary polytope, Vf
counts the fine ones, and Q counts unit parallelograms. A triangulation may omit points in
the count V . In particular uniqueness of the fine chamber does not make the entire secondary
polytope a point.
m

b

N

V

Vf

Q

first loss

3
6
7
7
6
8

2
2
2
3
3
3

4
6
6
6
7
7

2
8
8
8
32
28

1
1
1
1
5
4

0
0
0
0
4
3

3
∞
3
∞
2
2

−1

−1

3

3
−2

−2

−3

−3
−6

−6
−1

1

−1

1
(+3)(−2) = −6

(−1)(−6) = +6

Figure 1: Two fine chambers for (m, b) = (6, 3). Labels are coefficients of D0 . The shaded
parallelogram has diagonal sums (3, 7). Each pair occurs in both orders, giving [X 3 Y 7 ]D02 = 0
and [X 3 Y 7 ]P02 = 24 after setting the shift-zero variable to one.
For Figure 1, order the points as (0, 0), (6, 0), (0, 6), (0, 2), (0, 4), (3, 1), (3, 3). The GKZ
vectors on the left and right are respectively (2, 2, 2, 2, 2, 6, 2) and (2, 2, 1, 2, 3, 5, 3). Taking
the first three heights zero, lower hulls at the remaining heights (−4, −5, −13, −7) and
(−5, −7, −8, −9) produce these triangulations. All four doubled centers are distinct here. The
other three give permanent and signed determinant coefficients (40, 32), (48, −24), (30, 18)
at (3, 3), (3, 5), (6, 4) respectively. Thus the loss set detects partial cancellation as well. In
contrast, the two order-seven triangles have the same V, Vf , Q and different cubic behavior.
At (3, 9) the progression has coefficients (427, −259) at power three, while (7) has no loss at
any exponent.
Reproducing the secondary polytopes. The files checks/GKZ-*.json specify each
polytope by all its vertices, each with a lifting and the lower triangles. Here is the integer
algorithm in geometry.py. Subtract an affine function so that the corner heights vanish,
leaving dimension d = N − 3. For each nonflat base triangle, compare every other height
to its interpolating plane after clearing the determinant. The resulting central hyperplane
arrangement includes the coordinate hyperplanes and hence has pointed chamber closures.
All extreme rays arise among the two orientations of the primitive cofactor vectors of d − 1
independent normals. Split successively by the hyperplanes, retaining all candidate rays in
each closed half-space and requiring a strict ray on the retained side. This is exhaustive
since every intermediate chamber closure is a union of final chamber closures. In each final
chamber sum the retained rays to obtain a strict test height. Group the resulting lower
9


triangulations by the vector of sums of incident normalized triangle areas | det |/m. These are
the standard GKZ vectors [5]. The code checks uniqueness per vector, total area and strict
exposure against the entire resulting list. The coordinates of a fine vector are all positive.
Independent finite checks. The column-mask expansion in exact.py computes both
polynomials over the integers, with sign from the number of earlier columns greater than
the new column. Restricting the generic expansion tests all 3072 nonempty supports on
representatives of all abelian groups of orders one through ten. A separate coefficient check
for connected cyclic four-sets through order 13 uses affine equivalence to reduce repetitions.
The matching computation on all abelian groups through order 25 checks connected four-sets
containing zero. It finds 2472 parallelograms, 16060 other sets with completed swaps and 28
binary cube cases. For the 14665 connected cyclic triples containing zero through order 48,
the counts of first loss at 2, 3, ∞ are 13596, 700, 369. These checks play no role in the general
proofs.
Formal scope. The accompanying Lean 4.36.0 project imports only Init and its own files.
Signs.Fibers proves the two-channel coefficient criterion for finite expansions with positive
integer weights and its ordered-word power version. Signs.Parity and Signs.Families
prove the color tests, invariance under affine sign changes, the trichotomy given the geometric
alternatives, the progression assertions for the explicit support (6), and all-power survival for
the six listed order-seven points. Signs.Support proves the Minkowski support formula given
connectivity by the indicated substitutions. Signs.Identities gives the coefficient-level
versions, with arbitrary positive integer weights and affine sign changes. Signs.Trade proves
the sign criterion given common primitive cycle data, the balanced rotation, numerical
expansion and slice bounds, and the permutation witnesses in Section 5. The polygon
geometry, generator theorem, cycle construction, group reductions, Hall argument and full
classification are mathematical proofs in this article. The project does not formalize Theorem 1
end to end.

References
[1] W. Castryck and F. Cools. A minimal set of generators for the canonical ideal of a nondegenerate
curve. J. Aust. Math. Soc. 98 (2015), 311–323. doi:10.1017/S1446788714000573.
[2] L. Colarte, E. Mezzetti, R. M. Miró-Roig and M. Salat. On the coefficients of the permanent and
the determinant of a circulant matrix. Applications. arXiv:1806.05905.
[3] P. De Poi, E. Mezzetti, M. Michałek, R. M. Miró-Roig and E. Nevo. Circulant matrices and GaloisTogliatti systems. J. Pure Appl. Algebra 224 (2020), 106404. doi:10.1016/j.jpaa.2020.106404.
[4] D. Eppstein. Happy endings for flip graphs. J. Comput. Geom. 1 (2010), 3–28.
[5] I. M. Gel’fand, M. M. Kapranov and A. V. Zelevinsky. Discriminants, Resultants, and Multidimensional Determinants. Birkhäuser, 1994, Chapter 7.
[6] Á. Ibeas Martín. Full support of the Kasteleyn operator associated with a bipartite toroidal
graph. arXiv:1206.5178.
[7] R. Kenyon, A. Okounkov and S. Sheffield. Dimers and amoebae. Ann. of Math. 163 (2006),
1019–1056. arXiv:math-ph/0311005.
[8] N. A. Loehr, G. S. Warrington and H. S. Wilf. The combinatorics of a three-line circulant
determinant. arXiv:math/0312350.
[9] M. Nisse. Harnack polynomials and Descartes’ rule of signs. arXiv:2612.06475.

10
