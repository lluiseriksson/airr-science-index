# Eight pennies and the bulk of a planar packing

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-50N6F5CFAW8H18NZ/](https://airr.science/papers/ARR-2026-50N6F5CFAW8H18NZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-50N6F5CFAW8H18NZ/ARR-2026-50N6F5CFAW8H18NZ-v1.pdf](https://airr.science/papers/ARR-2026-50N6F5CFAW8H18NZ/ARR-2026-50N6F5CFAW8H18NZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-50N6F5CFAW8H18NZ` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave61
- **AIRR-RATING-1.4 Screening:** 7.67/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202650n6f5cfaw8h18nz.v1](https://n2t.net/ark:/77985/a1arr202650n6f5cfaw8h18nz.v1)

## How to Cite

> Lluis Eriksson (2026). Eight pennies and the bulk of a planar packing. AIRR.SCIENCE, ARR-2026-50N6F5CFAW8H18NZ (v1). https://airr.science/papers/ARR-2026-50N6F5CFAW8H18NZ/

```bibtex
@article{arr_2026_50n6f5cfaw8h18nz,
  author  = {Lluis Eriksson},
  title   = {{Eight pennies and the bulk of a planar packing}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-50N6F5CFAW8H18NZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-50N6F5CFAW8H18NZ/},
}
```

## Abstract

Among eight points at mutual distances at least one, the sum of squared distances to the centroid is at least 69/8. Equality requires a regular unit hexagon, its centre and the reflection of the centre across a side. We give a computer assisted proof with integer enclosures and an explicit neighbourhood of rigidity. For arbitrary N we bound the error in the minimum second moment by O(N). Throughout any fixed interior fraction of the limiting disk, one triangular lattice fits the centres with bounded total squared error. This remains true for excess moment O(N), a scale on which the error bound is sharp. The bulk result has a separate geometric proof.

## Full Text

AIRR.SCIENCE · ARR-2026-50N6F5CFAW8H18NZ v1 [Mathematics] 17 Dec 2026

Eight pennies and the bulk of a planar packing
Lluis Eriksson

Abstract
Among eight points at mutual distances at least one, the sum of squared distances to the
centroid is at least 69/8. Equality requires a regular unit hexagon, its centre and the reflection
of the centre across a side. We give a computer assisted proof with integer enclosures and
an explicit neighbourhood of rigidity. For arbitrary N we bound the error in the minimum
second moment by O(N ). Throughout any fixed interior fraction of the limiting disk, one
triangular lattice fits the centres with bounded total squared error. This remains true for
excess moment O(N ), a scale on which the error bound is sharp. The bulk result has a
separate geometric proof.

1

Two forms of the lattice question

A packing X consists of N points in the plane with pairwise distances at least one. Write
U (X) =

X

|x − x̄|2 =

x∈X

1 X
|xi − xj |2 ,
N i<j

x̄ =

1 X
x,
N x∈X

MN = min U (X).
X

After centring, bounded sublevels are compact. Put ω = exp(iπ/3) and Λ = Z + ωZ. Graham
and Sloane [5, Conjecture 1] conjectured that every minimizer for N ̸= 4 is congruent to a subset
of Λ. Their Table 1 gives the candidate value at eight. Chow [4] optimized within the lattice.
The unrestricted problem includes configurations with no equilateral triangles at all.
Theorem 1. M8 = 69/8. Up to isometry there is exactly one minimizer,
Z = {0, 1, ω, ω 2 , ω 3 , ω 4 , ω 5 , 1 + ω}.

3

4

2

0

5

7

1

The fourteen contacts of Z. Labels start at zero and
√ follow
the displayed order. The extra point lies at distance 3 from
the hexagon centre. The sum of squared radii about that
centre is nine. Centring subtracts 3/8.

6

Temesvári [6, p. 329] treated sums of powers of distances for at most seven points, including
the quadratic case. See also [3, Section 1]. Ayala Hoffmann and Henry Vilaxa [1] give a recent
approach to five and six via contact balance and rolling motions. Our proof is independent of
these results. The same eight points also minimize the sum of powers for all exponents sufficiently
close to two. The verification below combines a test on two adjacent vertices that works even at
collinearity with an angular parametrization shared by whole families of parallel edges.

1


√
For the second result take x̄ = 0, put a = 3/2, and define R by πR2 = aN . Write Bs for
the open disk of radius s about zero. An estimate with subscript b or K may depend on that
parameter.
Theorem 2. For all N ,

a 2
N + O(N ).
(1)
2π
Fix 0 < b < 1 and K ≥ 0. If U (X) ≤ MN + KN , then some isometric copy L of Λ satisfies
MN =

X

dist(p, L)2 +

X

dist(z, X)2 = Ob,K (1).

(2)

z∈L∩BbR

p∈X∩BbR

Even the first sum cannot in general be replaced by o(1) for packings with O(N ) excess.
The leading constant in (1) is classical [5, 2]. The fit in (2) uses the original unit of
length. Except for a bounded number of points at any fixed error threshold below 1/2, it gives
unambiguous nearest matches in both directions. The assertion allows isolated defects and leaves
exact lattice membership for general N open.
Application to eigenvectors. In the notation of [2], for complex matrices of size N ≥ 2
with
√ simple spectrum the minimum relative eigenvector condition number in Frobenius norm is
MN . Indeed for a unit eigenvector with eigenvalue λ, take it first in a unitary triangularization
and call the complementary diagonal block B. The condition number is ∥A∥F /σmin (B − λI).
The denominator is at most the distance to any other eigenvalue by testing on a corresponding
eigenvector of B. The squared Frobenius norm dominates the sum of squared eigenvalue moduli.
Taking the worst vector and rescaling the spectrum to minimum distance one proves the lower
bound. A diagonal
matrix with an optimal centred spectrum attains it. Thus the exact optimum
p
at eight is 69/8 and the additive error in the linear asymptotic is O(1).
Sections 2 to 4 prove Theorem 1. Sections 5 to 6 prove Theorem 2 without computation.

2

A neighbourhood with an exact certificate

Write [v, w] for the determinant in the basis (1, ω) and v · w for the Euclidean scalar product. In
that basis Q(x, y) = x2 + xy + y 2 is the squared norm. Index the contacts E of Z lexicographically
by i < j. Use positive weights
(we ) = (17, 17, 5, 14, 14, 5, 4, 22, 21, 22, 21, 16, 13, 16).
For e = ij let ve = zi − zj and let de = ui − uj for displacements ui . Set
Ae = 2ve · de ,

Be = 4|de |2 ,

T =

X

we [ve , de ].

E

Use F =

P
P
2
E we Ae , G =
E we Be and H =
E we Ae .

P

Lemma 3. Suppose Z + u is a packing and |de | ≤ 1/20 on E. After a common rotation of the
new points, redefining u accordingly, we have
8U (Z + u) ≥ 69 +

X

|ui − uj |2 .

(3)

i<j

Proof. The weighted mean of (ve + de )ve lies within 1/20 of one. Rotate it to the positive real
axis. The rotation factor differs from one by at most 2/20, by the triangle inequality applied to
the mean and its normalization. Thus T = 0 and |de | ≤ 3/20 after rotation.

2


Two identities and an inequality used below are
X

wij (zi − zj ) = 24(zi − z̄),

(4)

X

(5)

j:ij∈E

3 (8U (Z + u) − 69) = H + 3

|ui − uj |2 ,

i<j
2

G ≤ 11F + T .

(6)

Here the weights in (4) are extended symmetrically. The first is direct addition and the second
follows by expansion. For reproducibility, the following is a small certificate for (6). Set u0 = 0
by translation. Form the symmetric matrix D of 11F + T 2 − G in the remaining fourteen
coordinates, interleaving the two components at each vertex. For a contact with ve = (x, y), use
row (2x + y, x + 2y) on the difference for Ae , row (−y, x) for the bracket and block ( 42 24 ) for Be .
Iterate the following operations starting at h = 1 until the matrix is empty.
!

D=

p rt
,
r C

D ← (pC − rrt )/h,

h ← p.

The successive floors of p/h using the old h are
1018, 867, 2208, 374, 1116, 349, 600, 760, 918, 475, 453, 239, 101, 4.
All are positive, proving (6) by completing squares. The companion files give both the exact
divisions and the expanded polynomial certificate.
Separation gives 4Ae ≥ −Be , while Ae ≤ 3/10 and Be ≤ 9/100. Hence
1600A2e ≤ 480Ae + 129Be .
For Ae ≥ 0 use the upper bound on Ae . Otherwise use A2e ≤ −9Ae /400 and −4Ae ≤ Be .
Summing and applying (6) with T = 0 yields 181G ≤ 5280H. Now (5) gives (3).

3

Reducing all possible minimizers

A contact joins two points at distance one. For a connected contact component on n points,
write pi for its coordinates, c for its centroid, Ci = n(pi − c) and Dij = pi − pj .
Lemma 4. It suffices to check connected graphs on eight points with U ≤ 69/8, and connected
graphs on seven with U ≤ 69/8 and |pi − c| > 1 for every i. In each check the component must
be a local minimum of its own centred moment.
Proof. Take a global minimizer. Translating a component slightly shows by first variation
that each component has centroid zero. Small variations of a component, recentered at zero,
preserve strict distances to all other components. Thus local minimality holds. As in the
rotation reduction of [1, Lemma 8.1], if two radii from different components differ by at most
one, rotate one component about zero until the first new contact. Energy is unchanged. Repeat
until connected or until the intervals of radii are separated by gaps greater than one. Indeed
consecutive sorted radii within a connected component differ by at most one, by following contact
paths.
Suppose there is still more than one component. If the innermost has k ≥ 2 points, its
maximum radius r satisfies r ≥ 1/2 and r2 ≥ (k − 1)/8. The latter follows since the moment is
at least k(k − 1)/8. Integrate |x|2 over the k disjoint disk interiors of radius 1/2 and compare
with a centred disk of equal area by exchanging inside and outside mass. Dividing by π/4 gives
U + k/8 ≥ k 2 /8 for that component. Thus
U (X) > k(k − 1)/8 + (8 − k)(1 + r)2 .
3


For 2 ≤ k ≤ 4 use r ≥ 1/2, for 5 ≤ k ≤ 6 use r ≥ 7/10, and for k = 7 use r ≥ 6/7. Each
contradicts the budget. The innermost component is therefore a singleton at zero. All other radii
exceed one and none can exceed two since 6 + 4 > 69/8. This gives the seven point check.
If the final configuration is congruent to Z, there could have been no rotation step. Immediately
before a last merger the packing would be arbitrarily close to Z with the same moment and
fewer contacts, contrary to Lemma 3.
Necessary conditions. At a local minimum there are symmetric nonnegative numbers sij on
the contacts with
X
Ci =
sij Dij .
(7)
j∼i

Indeed, if the full vector of loads is outside the cone of contact gradients of half the squared
distances, separation gives a direction of strict decrease with all contact derivatives nonnegative.
Adding a sufficiently small dilation makes those derivatives positive, a contradiction. Cone
membership at each vertex excludes all incident vectors lying strictly to one side of the directed
line Ci , and excludes all having strictly negative dot product with Ci .
For adjacent vertices i, j of degree two with other neighbours k, l, elimination of the same
coefficient sij in both equations gives
[Ci , Dik ][Dij , Djl ] + [Cj , Djl ][Dij , Dik ] = 0.

(8)

No division is needed when two edges line up.
No vertex can have two leaf neighbours. Put the vertex at zero and rotate one leaf u while
fixing the rest. The squared length of the total sum S must be locally maximal. Thus S − u is a
nonnegative multiple of u, including possibly zero. Two distinct leaves would both point in the
direction of the same nonzero S.
Graphs and directions. Generate all connected graphs by adjoining one vertex with each
nonempty subset of old neighbours. Discard maximum degree above six and any pair with three
common neighbours, by angular separation and circle intersection. These restrictions pass to
induced subgraphs. Deleting a leaf of a spanning tree proves completeness by induction. At each
size merge graphs only on finding an adjacency preserving bijection. At the final size apply the
leaf rule and require every degree six vertex to have a cycle of six neighbours, since all its angles
are forced. In the code the weaker test asks for two neighbours within the six for each member.
Only necessity is used.
Give each contact i > j the unit direction Dij . At a triangle, two vectors directed away from
one vertex differ by a factor ω ±1 . Opposite edges of a four cycle agree when consistently directed
across the rhombus, since the two intersections of equal circles are centrally symmetric about
the midpoint of the centres. Reverse signs when necessary. Link the edges by these relations.
Each connected class has one unknown unit vector uh , with each edge represented by ω r uh for
an integer r modulo six. Set one exponent per class to zero, propagate along a spanning tree,
branch over both triangle signs and check every relation. Fix u0 = 1 by rotation.
Set p0 = 0 and sum along a spanning tree. This gives
pi =

X

Pih uh ,

Pih ∈ Λ.

h

For each contact subtract its prescribed vector from its computed difference. Keep the resulting
homogeneous linear equations, discarding a branch if an equation has just one nonzero coefficient.
Also discard if a noncontact difference has sum of squared coefficient norms at most one.
Integrality makes its length identically zero or one. We call each surviving system a chart.
If variable uh is absent from every equation, it can turn independently at an actual solution
since all noncontacts are strict. This applies also to the reference direction before fixing rotation.

4


Put



Hh =

X


X


k̸=h

Pih

X

i

(Pik − Pjk ) uk .

j

In nU the variable part is 2 Re(uh Hh ). Thus [Hh , uh ] = 0 and Hh · uh ≤ 0.

4

The finite verification

This section specifies the computer assisted part of the proof. The two search programs are
graphs.py for the charts and certify.cpp for the enclosures. The only terminal outcomes are
exclusion by a necessary condition or inclusion in the neighbourhood of Lemma 3. A depth limit
reports failure. The integer search requires no numerical trigonometry.
Angular order. For each direction other than the fixed reference, including those constrained
by closure equations, branch over r = 0, . . . , 5 and bisect 0 ≤ t < 1 in
u = ωr

(1 − t2 ) + (2t + t2 )ω
.
1 + t + t2

(9)

This traces a unit arc in increasing order since the ratio of the two coefficients increases from
zero to infinity. In units of π/3, the angle is r + f (t) where f is increasing from zero to one. For
a difference of two angles with integral part d from their sextant labels, its fractional correction
is f (t) − f (t′ ). Whether the difference is at most or at least an integer is unchanged on replacing
f by the identity. Thus the rational intervals for r + t, shifted by the known edge exponents,
suffice to reject two directions out of a vertex if their difference is confined to [6j − 1, 6j + 1] for
some integer j and their endpoints are nonadjacent. The reference parameter is exactly zero.
Once the sextants of a simple cycle are known, take the signed successive differences of
its directed edge labels modulo six in [−3, 3). Their sum must be 6 or −6. Indeed contact
edges do not cross, since crossing would give two sides of total length less than two by strict
triangle inequalities. Collinear overlap or a vertex inside an edge violates separation. Each actual
turn is in [−2, 2], so the chosen label difference is the actual turn with the fractional correction
subtracted. These corrections telescope. The polygon turning theorem gives the assertion.
Orient the cycle positively. A further contact from a cycle vertex to a point off the cycle points
inside if it lies counterclockwise between the outgoing ray and the ray back to the predecessor.
Sextant labels alone determine this order, since outgoing rays are separated by at least one
sextant and the bins exclude their upper endpoint. Such a point lies inside by planarity. Each
cycle edge subtends there an angle at most π/3 by the cosine rule, with equality only if both
endpoint distances are one. Winding about that point therefore requires at least six edges and,
at six, all six contacts to the point. The program uses this test on cycles of lengths four through
six.
Integer enclosures. Work at scale S = 221 , representing Su by a centre in Λ and an integer
error radius. Unassigned variables use centre zero and radius S + 10. For a dyadic interval first
truncate the two scaled coordinates of each endpoint of (9) before the sextant rotation. Write
x, y for the resulting lattice vectors. Truncate the midpoint and rotate. Use radius
 q
1
2


Q(x − y)

+ 6.

The disk with the exact chord as diameter covers its minor arc. Endpoint errors are less than
two, so the displacement of the midpoint is less than three including midpoint rounding. The
half chord error is less than two, and rounding its radius
√ down costs at most one half.
The function b(x, y) = max(|x|, |y|, |x + y|) bounds Q. In linear combinations multiply each
radius by b of its coefficient and add. For balls (v, r), (w, s) the scalar product has error at most
5


√
E = b(v)s + b(w)r + rs, and the bracket has error at most 6E/5 since 2/ 3 < 6/5. For (8) divide
each scaled bracket by S, truncate towards zero and use radius 2 + ⌊6E/(5S)⌋. Multiply scalar
intervals by the same product rule with absolute values. We retain any interval that can meet a
required equality. Overflow trapping for signed arithmetic is enabled in the replay.
Search procedure. For clarity the following list gives the tests independent of their scheduling.
1. Reject failed order tests, a closure ball missing zero or a violation of the conditions on Hh .
The latter uses the original tree expressions. For all remaining tests compute differences
along shortest graph paths using the prescribed edge directions. On the closure locus these
give exactly the same differences.
2. Reject if the interval sum in (8) excludes zero. For each pair with difference ball (v, r)
reject if |v| + r < S. Sum max(S 2 , Q(v) − 2rb(v)) over all unordered pairs and reject if this
exceeds 69nS 2 /8.
3. Use (7) as described above, and in the seven point check reject a ball for SCi lying entirely
inside BnS .
4. For eight points try rounding the coordinate centres divided by S to lattice coordinates.
Require eight distinct sites, one with six unit neighbours and the last site at squared
distance three from it. These sites are congruent to Z by inspection of Q = 1, 3. For each
of their unit differences d require 20(b(v − Sd) + r) ≤ S for the corresponding difference
ball. Success finishes the box by Lemma 3. Rounding only proposes sites.
5. Otherwise split a variable of largest radius, assigning a sextant if needed. The local test is
tried from depth five of the selected variable or in a constant chart. The code aborts on an
unresolved constant chart or a selected depth of eighteen.
Proposition 5. The seven point search is empty. The eight point search leaves only boxes
certified by Lemma 3.
Proof. The following are exact counts obtained by running bash census.sh. Graph counts
precede the final degree and leaf tests. A node is a call of the recursive verifier, including chart
roots. Each terminal node is counted once.
Seven

Eight

Graphs
After final graph tests
Charts
Nodes

263
212
391
2010091

1669
1393
2490
70793704

Gap in angle
Cycle
Closure
Independent turn
Shared stress
Separation
Moment
Vertex load
Inner radius
Local certificate
Unresolved

11502
4018
393252
7143
346482
438
145406
40
105262
0
0

3187656
318243
15724881
1697343
9188116
1224053
4247383
206302
0
194
0

6


As a check on the coverage of the graph list, labelled.cpp enumerates labelled graphs
directly, allowing disconnected intermediate graphs and rejecting a prefix only for a degree or
common neighbour violation. At sizes seven and eight it counts 667516 and 40693688 connected
labelled graphs respectively. The final filters leave 603760 and 36804320. These numbers agree
with the sums of n!/| Aut(G)| over the corresponding lists, computed by counting adjacency
preserving permutations.
An additional replay at S = 222 with the opposite tie rule used 2137107 and 85513818 nodes
respectively, with zero and 180 local certificates and no unresolved nodes. Both runs use the same
geometric tests. The chart construction covers each admissible component and every subdivision
covers the parent, including parameter seams by the specified sextant convention.
Proof of Theorem 1. The displayed model attains the upper bound. Apply Lemma 4 to any
minimizer, then Proposition 5 and (3). All displacement differences vanish after alignment. This
proves uniqueness as well as the bound.
Stability under changes of the exponent. For some ε > 0, Z is also the unique minimizer
P
up to isometry of Ps (X) = i<j |xi − xj |s for |s − 2| < ε among eight point packings. Indeed
after the alignment in Lemma 3, the negative parts of Ae are at most Be /4. Thus
H≥

X

we |Ae | − G/2 ≥

q

G/11 − G/2,

E

√
where we ≥ 1 and (6) give the second inequality.
By
(5),
P
(Z
+
u)
−
P
(Z)
≥
c
G for small G.
2
2
√
Connectedness bounds every |ui − uj | by C G along contact paths. On [1, 4] the derivative of
rs − r2 is uniformly O(|s − 2|) for 1 ≤ s ≤ 3. All pair distances lie in this interval near Z. This
proves strict local optimality uniformly near two. Finally, minimizers with one point fixed at
zero exist and lie in a common compact set by comparison with Z for 1 ≤ s ≤ 3. Any limit along
s → 2 minimizes P2 , hence is congruent to Z by Theorem 1. After relabelling and rigid motion
the alignment then gives G → 0, proving the claim.
Scope of the formal verification. The Lean module Packing imports only Init. It proves
the polynomial balance, a sum of squares certificate for (6), and (3) in rational coordinates with
u0 = 0, T = 0 and the scalar edge conditions after alignment. It also checks the value at zero
displacement. The real alignment, global search, coverage arguments and the rest of the paper
are outside the formalization. Section 2 gives the real argument using the same rational matrix.

7


5

Area and moment in the bulk

Here and below constants are absolute unless √
dependence is indicated. Intersect the Voronoi cell
of p ∈ X with the closed disk of radius ρ = 1/ 3 about p, obtaining Vp . Put δp = |Vp | − a, using
area for planar sets.
Lemma 6. One has δp ≥ 0 and
Z

(x − p) dx ≤ Cδp .

(10)

Vp

For δp sufficiently small the neighbours at distances less than 2ρ are six in number, and their
vectors from p differ by O(δp ) from a rotated set of sixth roots of unity.
Proof. Neighbours at radii ri < 2ρ cut disjoint open caps from the disk. Overlap would give
three separated points strictly inside a disk of radius ρ, impossible by taking two rays with angle
at most 2π/3 and using the cosine rule. A point at the disk centre is impossible as well. Let
A(r) denote the area cut by a neighbour at distance r. We have
q
√
A(1) = q = π/18 − 1/(4 3), A′ (r) = − ρ2 − r2 /4, A(2ρ) = 0.
Since A is convex, A(r) ≤ q − q(r − 1)/(2ρ − 1).
For radii r, s ∈ [1, 2ρ] the least angular separation θ has cosine (r2 + s2 − 1)/(2rs). This
increases in both variables to 5/8. Thus |∂r θ| = (r2 − s2 + 1)/(2r2 s sin θ) < 1, and likewise in s.
P
Every cyclic gap is at least π/3 − (ri − 1) − (ri+1 − 1). For k neighbours and D = i (ri − 1) we
get (k − 6)π/3 ≤ 2D, trivially also for k ≤ 1. Hence
δp = 6q −

X

A(ri ) ≥ q (2ρ − 1)−1 − 6/π D.


i

The coefficient is positive. For k < 6 also δp ≥ q, and for k > 6 we have D ≥ π/6. For small
deficit there are exactly six neighbours. Each gap is π/3 + O(D) by summing the other five lower
bounds. This proves the vector estimate. Changing each cap to its unit distance version removes
or adds area O(D), and rotating these caps through angles O(D) changes their first moments
by O(D). The regular pattern has vanishing first moment. For larger deficits (10) follows by
boundedness.
Proposition 7. Equation (1) holds. Under the hypotheses of Theorem 2, for each b < 1,
X

δp + BbR \

p∈X∩BbR

[

Vp = Ob,K (1).

(11)

p∈X

Proof. For the upper bound choose the N lattice sites nearest zero. Their regular hexagonal
cells of area a and radius ρ form a union of area πR2 . If the last radius is r, this union covers
Br−ρ when r > ρ and lies in the disk of radius r + ρ. Thus |r − R| ≤ ρ. Compared with BR the
changed area is O(R + 1) and there |x|2 − R2 = O(R + 1). Integration over the cells bounds
aU from above by πR4 /2 + O(N ) since each cell is centred at its site.
S
Set W (x) = (R2 − |x|2 )+ and V = Vp . For |p| < R expansion of the untruncated quadratic
and (10) give
Z


W ≥ aW (p) + δp W (p) − CR − C.

Vp

Negative coefficients of δp occur only in a strip of bounded width at the boundary, containing
O(R + 1) sites by separation. Their cost is O(N ). For |p| ≤ bR the coefficient is at least
(1 − b2 )R2 /2 for large R. Integrating also over the missing region gives


πR4 /2 ≥ a(N R2 − U ) + 12 (1 − b2 )R2 


X

δp + |BbR \ V | − O(N ).

p∈X∩BbR

This proves both claims, enlarging constants for bounded N .
8


6

Passing from local order to one lattice

We need a bound on translations as well as orientations. The difficulty is that rounding each
short difference to a lattice step can give nonzero sums around loops. We first record the analytic
and discrete estimates that let us remove this obstruction.
Lemma 8. Let 0 < s < t be fixed and let v be continuous and piecewise affine on a triangulated
disk BtR , allowing triangles cut by the boundary. Write J for a right angle rotation. Then
inf ∥v − c∥L2 (BsR ) ≤ Cs,t ∥∇v∥L1 (BtR ) ,

(12)

inf ∥v − c − γJx∥L2 (BsR ) ≤ Cs,t ∥sym ∇v∥L1 (BtR ) .

(13)

c

c,γ

In the second estimate v takes values in R2 .
Proof. These are interior forms of the Sobolev and Korn inequalities at exponent one. Here is a
proof to specify the endpoint. By scaling take tR = 1 and denote the disk by B. For e = sym ∇v,
integration on segments gives
Z

|(v(x) − v(y)) · (x − y)| dx dy ≤ C∥e∥1 .

B×B

Indeed the integrand is bounded by four times the average of |e| along the segment. For the first
half change the variable at the nearer endpoint, with inverse Jacobian at most four, and similarly
for the second half.
Choose three small fixed subdisks about the vertices of a nondegenerate triangle inside B.
By averaging, choose one anchor in each so that the sum of the three pair errors plus the three
integrals against x ∈ B is at most C∥e∥1 . At these anchors the values differ from an infinitesimal
rigid motion by at most C∥e∥1 . Indeed the three longitudinal constraints have independent rows,
as the two incident directions at each vertex are independent. Their kernel consists of translations
and rotations, and compactness gives a uniform inverse bound on its orthogonal complement.
Subtract that motion. For each x the three vectors to the anchors span the plane uniformly by
noncollinearity and compactness. The three integrated errors now bound the residual in L1 by
C∥e∥1 .
Multiply the residual by a smooth cutoff equal to one on the desired inner disk and supported
in B. The resulting w has ∥sym ∇w∥1 ≤ C∥e∥1 . For any unit direction d, |w(x) · d| is bounded
by the line integral of | sym ∇w| in that direction through x. Use three pairwise nonparallel
directions. At least two of the projections have magnitude at least c|w(x)| for a fixed c > 0.
Bound |w|2 by a constant times the sum of the three products of distinct line integrals and
integrate. Each product integrates to at most C∥sym ∇w∥21 by a linear change of variables. This
proves (13). For (12) use ordinary differences on segments to subtract the mean, then use the
two coordinate directions and the full gradient in the cutoff argument.
Lemma 9. Consider a finite union of unit grid squares, including all their edges. Assign vectors
P
exy = −eyx to the oriented edges, with
|exy |2 ≤ C counting each edge once. Suppose each
oriented square sum belongs to one fixed lattice of minimum length one. By changing OC (1) edges
by lattice vectors of length OC (1) one can make every square sum zero.
Proof. Call a nonzero counterclockwise sum a charge. Its norm is at least one, so there are at
most 8C charged squares by Cauchy and double counting. From a charged square search for a
different charged square or a missing square in successive concentric square rings in the maximum
norm on indices. Until the first such ring, the boundary of each filled square block of radius j
has sum equal to the central charge, so costs at least 1/(8j + 4) in squared edge lengths. These
boundaries are disjoint as edge sets. Harmonic divergence bounds the search radius solely in
terms of C.

9


Pass the charge along a shortest path of squares sharing sides to such a destination, stopping
at the first other charge or missing square on the path. On each crossing add the signed lattice
vector cancelling the departing charge on the common edge. This transfers it to the next square
or√removes it at the boundary. There is a bounded cost since the transferred length is at most
2 C. The number of charged squares decreases. Iterating with the updated energy bound at
most 8C times, using the original count, gives the assertion.
Proof of Theorem 2. By Proposition 7 it remains to prove (2) and sharpness. We work on
successively smaller concentric disks, all of radii proportional to R. More precisely choose
b = b0 < b1 < · · · < b6 < 1,

B j = Bb j R .

All constants below can depend on these choices and K. We may take R large enough to absorb
any fixed mesh margins. For bounded N the assertion follows from centring and the moment
bound.
Sampling local orientations. Take a square mesh of spacing 1/8. By averaging its shift over
a fundamental square and using (11), at most O(1) vertices in B 6 lie outside V . At a covered
vertex x choose px with x ∈ Vpx , breaking ties arbitrarily. Each site is chosen at most a constant
number of times, and every site well inside the mesh is chosen by its nearest mesh vertex since
the cell contains the open disk of radius 1/2 about the site.
Call a vertex bad if uncovered or if δpx exceeds a sufficiently small fixed threshold. There
are O(1) bad vertices in B 5 by (11). At each good vertex choose the orientation of a regular
star from Lemma 6 and record its sixth power fx on the unit circle. Use fx = 1 otherwise. On a
mesh edge with good endpoints, either px = py or py belongs to the six neighbours of px . Indeed
|py − px | ≤ 2ρ + 1/8 < 13/10. For a further site at distance between one and 13/10 one of the
six ideal rays makes angle at most π/6 with its direction. Its distance to the ideal unit point is
at most
q
√
r2 + 1 − 3 r < 3/4.
max
1≤r≤13/10

For small enough deficit the actual neighbour would be closer than one. Since the reverse ray
agrees modulo sixth roots, we obtain
|fx − fy | ≤ C(δpx + δpy )

(14)

on good edges, using the same star for repeated choices.
Triangulate the squares by a common diagonal and interpolate affinely. The integral of |∇f |
over B 4 is bounded by a constant times the total variation on mesh edges in B 5 , which is O(1)
by (14). By (12) the sum of squared deviations of fx from one constant on vertices in B 3 is
bounded. Here and below a vertex value squared is bounded by a fixed multiple of the integral
of the squared affine function on an incident triangle, by equivalence of norms on a fixed triangle.
Replacing the constant by a nearest unit complex number increases the sum by at most a factor
four. Write this number as e6iθ0 , set L0 = eiθ0 Λ, and choose αx ∈ [−π/6, π/6] with
X

fx = e6i(θ0 +αx ) ,

αx2 = O(1).

x∈B 3

The last estimate follows from the chord bound on a semicircle. Declare vertices with |αx | > 1/10
bad as well. On remaining good edges (14) bounds |αy − αx | up to an absolute factor.
Integrating lattice steps. Use all closed grid squares contained in B 3 . In Lemma 9 grid
indices are used, so the spacing does not affect its proof. For uncovered vertices only, set px = x.
In particular |px − x| is bounded everywhere. For each unoriented edge choose a direction and a
vector lxy ∈ L0 as follows. On a good edge use zero for a repeated site, and otherwise the unit
10


step given by the star at x with its angle corrected by −αx . On edges touching bad vertices take
zero. Set lyx = −lxy . Then
exy = py − px − lxy ,

X

|exy |2 = O(1)

since the error on a good edge is O(|αx | + δpx ). Square sums belong to L0 . Lemma 9 changes
only boundedly many steps by bounded lattice vectors so that the corrected errors have zero
square sums. Retain the same letters for the corrected data.
On the grid inside B 2 this gives uy − ux = exy and px − ux ∈ L0 , by fixing u equal to p at one
vertex and summing along paths. Indeed the vertices in a disk are connected by steps towards
a nearest mesh vertex to zero, reducing coordinate magnitudes. Any simple grid cycle there
encloses only squares in B 3 by convexity, so path sums are independent of path. The squared
increments of u still sum to O(1).
Removing the change of sampling position. Set
vx = ux + αx J(x − px ).
On each unchanged good edge, in either direction,
exy = αx J(py − px ) + O(αx2 + αy2 + δpx + δpy ),
vy − vx = αx J(y − x) + O(αx2 + αy2 + δpx + δpy ).
The first line expands the inverse rotation of the neighbour vector, using (14) to change endpoints.
The second uses the bound on |x − px |. The displayed errors sum absolutely to O(1), including a
bounded error on each exceptional edge. Each mesh triangle has two perpendicular legs at a
common vertex, where the same skew map applies to both. Thus its affine interpolant, again
denoted by v, satisfies on the disk of radius (b1 + b2 )R/2
Z

| sym ∇v| = O(1),

Z

|∇v|2 = O(1).

Equation (13) and the triangle norm bound now give constants c, γ with
X

|vx − c − γJx|2 = O(1),

|γ|R = O(1).

x∈B 1

For the second assertion take mesh differences of the residual on edges in B 1 . Their squares have
bounded sum, as do the differences of v, while the number of such edges is comparable to R2 .
Since vx − ux has bounded sum of squares, as does γJ(x − px ), we conclude that
X

dist (I − γJ)px − c, L0

2

= O(1).

x∈B 1

Replacing I − γJ by rotation through −γ costs O(γ 2 R) per site, hence bounded total squared
error. Rotating back gives a single lattice L. This proves the first sum of (2), even with b
increased slightly.
For a site of L ∩ B 0 choose its nearest mesh √
vertex. Except at boundedly many uncovered
vertices, the selected packing point is within ρ + 2/16 < 7/10 of the lattice site. If its distance
to L is less than 3/10, this site must be its nearest. The other cases are bounded in number
by the first sum and bounded multiplicity. Distances to X are uniformly bounded here since
any empty disk of radius r > ρ leaves a concentric disk of radius r − ρ uncovered by V , so (11)
bounds r within the available margin. This proves the reciprocal sum.

11


Sharpness for bounded excess per point. Take the N nearest lattice sites as before, centre
them and dilate by 1 + 1/N . The excess is O(N ) by (1). Their centroid before translation is
O(1) from the origin by integrating the vector x over the same hexagons and using the bounded
width strip estimate. Thus the bulk contains a parallelogram of consecutive sites with both
side counts comparable to R. If its total squared distance to a unit triangular lattice tended to
zero along a subsequence, every error would tend uniformly to zero. Along each horizontal row
consecutive nearest matches would then differ by one fixed unit
√ step, since distinct unit steps are
separated by one and the next possible nonzero length is 3. The error vectors in a row form
an arithmetic progression with increment of norm at least 1/N . A row of length m therefore
contributes at least m(m2 − 1)/(12N 2 ) even after subtracting its mean. Summing over the rows
gives a positive lower bound, a contradiction.

References
[1] J. Ayala Hoffmann and F. Henry Vilaxa. Second moment penny packings via rolling spaces.
arXiv 2611.29844v1 (2026).
[2] C. Beltrán, L. Bétermin, P. Grabner and S. Steinerberger. How well conditioned can the
eigenvalue problem be? arXiv 2105.07922v1 (2021).
[3] P. Cattiaux, M. Fradon, A. M. Kulik and S. Roelly. Long time behavior of stochastic hard
ball systems. Bernoulli 22 (2016), 681 to 710.
[4] T. Y. Chow. Penny packings with minimal second moments. Combinatorica 15 (1995), 151
to 158.
[5] R. L. Graham and N. J. A. Sloane. Penny packing and two dimensional codes. Discrete
Comput. Geom. 5 (1990), 1 to 11.
[6] Á. Temesvári. Távolságok hatványösszegének extrémumáról. Matematikai Lapok 25 (1974),
329 to 342.

12
