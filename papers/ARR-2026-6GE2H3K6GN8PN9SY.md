# The heaviest edge of a first passage geodesic

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6GE2H3K6GN8PN9SY/](https://airr.science/papers/ARR-2026-6GE2H3K6GN8PN9SY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6GE2H3K6GN8PN9SY/ARR-2026-6GE2H3K6GN8PN9SY-v1.pdf](https://airr.science/papers/ARR-2026-6GE2H3K6GN8PN9SY/ARR-2026-6GE2H3K6GN8PN9SY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6GE2H3K6GN8PN9SY` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave118
- **AIRR-RATING-1.4 Screening:** 7.83/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266ge2h3k6gn8pn9sy.v1](https://n2t.net/ark:/77985/a1arr20266ge2h3k6gn8pn9sy.v1)

## How to Cite

> Lluis Eriksson (2026). The heaviest edge of a first passage geodesic. AIRR.SCIENCE, ARR-2026-6GE2H3K6GN8PN9SY (v1). https://airr.science/papers/ARR-2026-6GE2H3K6GN8PN9SY/

```bibtex
@article{arr_2026_6ge2h3k6gn8pn9sy,
  author  = {Lluis Eriksson},
  title   = {{The heaviest edge of a first passage geodesic}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6GE2H3K6GN8PN9SY (v1)},
  url     = {https://airr.science/papers/ARR-2026-6GE2H3K6GN8PN9SY/},
}
```

## Abstract

1pt. How large an edge can a shortest path afford to use? For independent weights on ^d with continuous distribution and logarithmic upper tail equivalent to t^r, we determine the leading constant when r d 2. A voltage must separate the two parts of the path on either side of the edge. The least energy of this separation gives the constant. At r=d the energy grows logarithmically and in the plane its coefficient is 2/. We also find the exponent for the probability of missing all large edges. In the opposite tail the dominant edge can move from the interior of the path to one of its two ends.

## Full Text

AIRR.SCIENCE · ARR-2026-6GE2H3K6GN8PN9SY v1 [Mathematics] 19 Dec 2026

PROBABILITY

/

RANDOM GEOMETRY

The heaviest edge of a
first passage geodesic
Lluis Eriksson
Abstract. How large an edge can a shortest path afford to use? For independent weights
on Zd with continuous distribution and logarithmic upper tail equivalent to −βtr , we
determine the leading constant when r ≥ d ≥ 2. A voltage must separate the two parts of
the path on either side of the edge. The least energy of this separation gives the constant.
At r = d the energy grows logarithmically and in the plane its coefficient is 2/π. We also
find the exponent for the probability of missing all large edges. In the opposite tail the
dominant edge can move from the interior of the path to one of its two ends.

1 The maximum
Give the undirected nearest neighbor edges independent nonnegative weights Xe with
common atomless law satisfying
lim t−r log P(Xe ≥ t) = −β,

0 < β < ∞,

t→∞

r ≥ d ≥ 2.

Let γ minimize the sum of weights from 0 to a deterministic z with n = ∥z∥1 . Put
Mn = maxe∈γ Xe . All limits allow arbitrary directions. Write
s(t) =

⎧
⎨tr

r > d,

⎩td log t

r = d.

Theorem 1. There is a constant K = Kd,r ∈ (0, ∞) defined in Section 3 such that
βKs(Mn )/ log n → 1 in probability. In particular
Mn
−→ (βK)−1/r
(log n)1/r

(r > d),

Mn
−→
(log n/ log log n)1/d

(

d
βK

)1/d

(r = d).

These two limits
hold in every finite positive moment as well. For d = r = 2 the second
q
constant is π/β.
Auffinger posed the scaling question for z = ne1 at AIM in 2015 [1]. Nakajima [2] found
the orders above, including the logarithmic correction. We identify the multiplier and the
two distinct geometries responsible for the upper tail. The argument below is independent
of the order bounds.

1


Lluis Eriksson

The heaviest edge of a geodesic

2 Two costs for a large edge
Call an edge an end edge if it is incident to 0 or z. Call it interior at level t if both vertices
have distance greater than 2t from both ends in the maximum norm. Let B count interior
edges of γ of weight at least t, and H count all its edges of weight at least t. Write U
for the event of such an end edge and V for the event of such an edge in neither class.
Throughout let
b = βK,
a = βD,
where D is the energy with only one arm required. When r > d, a < b. Our estimates use
a free, arbitrarily small ε > 0.
Theorem 2. For t sufficiently large and n ≥ Cε t,
r

r

r

e−(a+ε)t ≤ P(U ) ≤ e−(a−ε)t ,
−(b−ε)s(t)

EB ≤ ne

P(V ) ≤ e−(a+c)t ,
P(B > 0) ≥ 14 min{1, ne−(b+ε)s(t) }.

,

(1)
(2)

Here c > 0 depends on the law and dimension alone. If ne−(b+ε)s(t) ≥ 1, then
(

)

e−n exp(−(b−ε)s(t)) ≤ P(H = 0) ≤ P B ≤ ne−(b+ε)s(t) ≤ e−n exp(−(b+ε)s(t)) .

(3)

Take s(t) = u log n with u > 0 fixed. Below u = 1/b,
H = n1−bu+oP (1) ,

P(Mn < t) = exp{−n1−bu+o(1) }.

Above 1/b, for r > d,
P(Mn ≥ t) = n− min{bu−1,au}+o(1) .
Given this exceedance, with probability tending to one all exceeding edges are interior
for u < 1/(b − a) and all are end edges for u > 1/(b − a). At r = d and u > 1/b the log
probability is −(a + o(1))td and only end edges contribute in this conditional sense. These
assertions follow by comparison in (1) and (2), Markov’s inequality and (3). We make no
claim on the distribution at either transition.
The mechanism. A neighborhood of an interior edge must be expensive enough
to prevent every shortcut between two arms. There are order n opportunities on the
logarithmic scale. An end has only one arm to protect, but only two ends are available.

2


Lluis Eriksson

The heaviest edge of a geodesic

3 Three finite variational problems
Write QR = [−R, R]d ∩ Zd , for integers R ≥ 2, and write ∂QR = {x : ∥x∥∞ = R}. In a
vertex set A put
X

Er (f ; A) =

|f (x) − f (y)|r ,

0 ≤ f ≤ 1.

{x,y}⊂A, x∼y

Each edge is counted once. Pin f (0) = 0 and f (e1 ) = 1. A zero arm is a path of zeros
from 0 to ∂QR , and a one arm runs from e1 to the same boundary through ones. Minimize
Er (f ; QR ) subject to the following constraints.
Minimum
DR
JR
KR

Extra constraints
A one arm
A one arm and a zero neighbor of 0
Both arms

DR

JR

KR

All three are attained by compactness, are nondecreasing by restriction, and satisfy
1 ≤ DR ≤ JR ≤ KR . Define
D = lim DR ,
R

J = lim JR ,
R

K=

⎧
⎨lim

R KR

r > d,

⎩lim

R KR / log R

r = d.

(4)

Strict separation. D ≤ 2d by taking only the origin zero. Likewise J is finite. Use
two zeros at 0 and −e1 with ones elsewhere. For each finite unnormalized limit the
infinite lattice minimum is attained with the corresponding infinite arms. Indeed, diagonal
extraction gives pointwise convergence, and simple arm prefixes can be fixed successively
by finite branching. Restricting to each fixed cube bounds the full energy from above
by the limit, while restriction of any competitor gives the other inequality. If J = D, a
minimizer for J also minimizes for D. Any zero away from the origin with a positive
neighbor can be increased slightly, decreasing the energy by the derivative test since r > 1.
This preserves the one arm. The lattice with the origin removed is connected, so the extra
zero is impossible. Thus D < J.
First estimates. Let g on Rd \ {0} be a Lipschitz function on the maximum norm
sphere continued radially, equal to zero and one respectively on the negative and positive
first faces. For example use (1 + x1 /∥x∥∞ )/2. With value zero at the origin this gives
P
d−1−r
straight arms. Its differences at radius j are O(1/j), so KR = O(1 + R
). This
j=1 j
proves finiteness above dimension. The critical limit takes more work.

3


Lluis Eriksson

The heaviest edge of a geodesic

4 Folding and repeating a cube
We will use g with larger constant regions. For any fixed A > 1, clip (1 + Ax1 /∥x∥∞ )/2 to
[0, 1]. It is constant on each cone ∥x∥∞ ≤ A|x1 | of fixed sign.
Lemma 1. In the problem for KR we can require the zero arm to lie in x1 = −∥x∥∞ and
the one arm in x1 = ∥x∥∞ .
Proof. Reflect in x1 = 0 and sort each reflected pair of values with the larger on the
positive side. Next do the same for the planes x1 = ±xj , 2 ≤ j ≤ d, with the side
containing e1 positive. Each reflection preserves the lattice cube and its boundary. No
edge goes directly between the open sides. Edges in the plane are unchanged. For paired
edges sorting decreases or preserves their combined cost, since for a ≤ b, c ≤ h,
|a − c|r + |b − h|r ≤ |a − h|r + |b − c|r
by monotonicity of the derivative of |x|r . This includes a fixed endpoint on the plane.
Reflect the pieces of the one arm on the wrong side, and fold the zero arm oppositely.
They stay connected, keep their roots and still reach the boundary. Erase loops. For the
one arm each later fold only increases the first coordinate. If it changes, the new absolute
j coordinate is the old first coordinate. Thus previously imposed inequalities persist, and
likewise for the zero arm with signs reversed.
Boundary values. On QR interpolate a folded minimizer to g by a radial cutoff which
is zero through R/2, linear to one at R, and multiplies g in the convex combination. The
arms are unchanged. The new energy to the power 1/r is at most
1/r

KR + CA Rd/r−1 .

(5)

Indeed, on each edge the old difference is multiplied by a number in [0, 1], with error
OA (1/R) on O(Rd ) edges. Use the triangle inequality in ℓr . For r > d one may continue by
g, extending both arms outward along the first coordinate. The extra energy is OA (Rd−r ).
In particular (5) gives a converging approximation to the infinite minimum.
At the inner boundary. For r = d also set the values at radius one to g, costing
O(1). Restrict to the closed shell between radii one and R. Each arm has a crossing there,
starting at its last visit to radius one. The cutoff keeps all the arm values because both
prescribed functions agree on the respective first faces at every radius. In particular the
folding controls the outlets without imposing straightness on the optimizing paths.

4


Lluis Eriksson

The heaviest edge of a geodesic

5 The critical energy per logarithmic scale
Keep r = d. Fix an integer R ≥ 4. Use the unclipped g of Section 3 on both boundaries
throughout this section. The shell of Section 4 has energy at most
1/d

WR = (KR + CA )d + CA .
We tile by dilates with factors k = 1, R, R2 , . . . using multilinear interpolation on the unit
cubes followed by sampling at mesh 1/k and dilation by k. The dilation preserves the
leading energy with constant one. A fixed loss in this estimate would change the answer.
Energy accounting. Give a cube the sum of its edge energies divided by 2d−1 . In the
refined cube, each first direction difference is 1/k times a convex combination of the old
parallel differences. Sum Jensen’s inequality over the small cubes with the same weights.
There are k longitudinal segments, and in each transverse coordinate the composite
trapezoid sum of either linear basis function is k/2 in mesh units. Thus the multiplier is
k d−r = 1. This holds for every direction. Full interior edges have total weight one and
boundary edges have weight at most one.
To see the normalization explicitly, for each original parallel edge its coefficient after
Jensen is
k −d k (k/2)d−1 = 21−d .
Thus we can sum the estimates first over all unit cubes of the coarse shell and then over
all its copies. At joined faces the weights from the two copies add, so there is no separate
per interface cost.
Matching the interfaces. The function g is affine on each flat face at fixed radius.
It therefore agrees exactly with its interpolants on the interfaces. A wider cone, when
needed, is imposed only at the final radius by (5).
A constant edge of an arm stays constant along its subdivision. On an interface, join
successive endpoints within the appropriate first face by a shortest path there. Fill the
innermost cube with the straight arms. At radius Rj we obtain both arms of total length
OR (Rj ), with energy at most jWR + O(1), since the outer boundary costs O((Rj )−1 ). The
initial cube costs O(1). A fixed shell path is lengthened by k under dilation, and the
join uses Od (k) steps. The geometric sum and loop erasure give the stated length. For
Rj−1 < S ≤ Rj use KS ≤ KRj to get
lim sup
S→∞

KS
WR
≤
.
log S
log R

Take R along a sequence realizing the lower limit. As KR = O(log R), the difference
(WR − KR )/ log R vanishes. This proves existence and gives competitors of controlled
length.

5


Lluis Eriksson

The heaviest edge of a geodesic

6 Positivity and the planar constant
A lower bound in every dimension. On a face of ∂Qj of dimension m = d − 1, the
oscillation of f is at most Cj 1/d E 1/d , where E is its face energy at exponent d. Here is
an elementary proof. From any vertex take nested maximum norm balls intersected with
the face, starting at radius zero and then using 1, 2, 4, . . . up to the face diameter. On a
P
rectangle at scale l the mean absolute deviation from its average is at most Cl1−m |∆f |.
Indeed average over pairs and change coordinates in order. Any edge occurs in at most
Clm+1 of the paths and the rectangle has at least clm vertices. By Hölder the bound is
Cl1/d E 1/d . This also bounds the difference of consecutive averages by bounded volume
ratios, since the average over the smaller rectangle differs from the larger mean by at most
the average absolute deviation from that mean over the smaller rectangle. Summation
gives the claim. Chaining adjacent faces, the two arms imply energy at least c/j on each
disjoint surface, so K > 0.
In two dimensions. Triangulate each unit square by a diagonal and interpolate affinely.
The integral of |∇f |2 on the square is half the sum of its four edge energies. On every
circle of radius 1 < ρ < R the interpolant reaches both zero and one along the arms. The
angular variation is at least two. Consequently
KR ≥

Z R Z 2π
1

0

|∂θ f |2 dθ

dρ
2
≥ log R.
ρ
π

For the opposite bound take the angle from the negative horizontal axis in [0, π], divided
by π, and set f (0) = 0. This gives the correct arms. Away from the origin, at distance
ρ ≥ 2, its second derivatives in either closed half plane are O(ρ−2 ) and gradient length
1/(πρ). Each square lies in one such half plane. Its affine energy therefore differs from the
continuous energy by O(ρ−3 ), summable over squares. The finite core is harmless and the
missing half boundary weights cost O(1/R). Integrating out to the square instead of the
inscribed disk costs O(1). Thus
KR = (2/π) log R + O(1),

K2,2 = 2/π.

(6)

The divergence comes from separating arms on every circle. The capacity from one point
to a distant boundary studied in [3,4] has different boundary data and decays at criticality.

6


Lluis Eriksson

The heaviest edge of a geodesic

7 Why a large edge costs this much
Let T denote passage distance. We record two elementary estimates that will also be
used later. Write m = inf supp Xe . There are c0 , c1 > 0 such that at any given start the
probability of a simple path of length l and cost at most (m + c0 )l is at most e−c1 l . Indeed
Ee−h(Xe −m) → 0, so take h large, then c0 small, and sum over at most (2d)l paths. This
gives existence of minimizers almost surely. They are unique simultaneously for all pairs
by atomlessness. A fixed shortest lattice route of length n has an exponential moment
bound by independence. Hence
P(|γ| > l) ≤ Ce−cl

(l > Cn),

E|γ| ≤ Cn.

(7)

Here and below unspecified positive constants may change.
The voltage test. Traverse γ in either direction and let q denote the starting point.
For an edge vw in traversal order with Xvw ≥ t, clip (T (q, x) − T (q, v))/t to [0, 1]. It is
zero up to v and one from w on the path. By the triangle inequality, on a cube of radius
R rooted at v and oriented along vw,
X

Xer ≥ tr Er (f ; QR (v)).

e⊂QR (v)

For an interior edge choose R = ⌊t⌋. Both arms reach the surface, giving energy at least
KR . For the other edges take R large and fixed, orienting toward the distant endpoint.
This gives DR , and even JR for a nonincident edge. The probability that the sum exceeds
tr h is at most
exp{−(β − δ)tr h + Cδ Rd }
(8)
by the exponential moment at β − δ of Xer . This proves the upper bounds in (1) by D < J
and a union over O(td ) edges.
Paying only for the path. The event that γ uses some edge in a fixed cube is decreasing
in its internal weights with the rest fixed. The best cost using that edge set increases,
while avoidance costs stay fixed. Product association thus bounds its joint probability
with the increasing sum event by the product of their probabilities, first conditionally and
then unconditionally. Summing the touch probabilities over rooted oriented cubes costs
O(Rd )E|γ|. More explicitly, for a given root the high edge indicator is bounded by the
product of the touch indicator and its sum test. The test depends only on the cube, so its
conditional probability is deterministic. The association step follows by iterating the scalar
covariance inequality for oppositely monotone functions, conditioning one coordinate at a
time. Since Rd = o(s(t)), (8) proves the interior upper bound.

7


Lluis Eriksson

The heaviest edge of a geodesic

8 Forcing a large first step
We will use two elementary consequences of the tail hypothesis. For any δ > 0 there is Cδ
with
r
P(Xe ≥ y) ≥ e−(β+δ)y −Cδ (y ≥ 0).
For fixed 0 < u < v, the probability of ut ≤ Xe ≤ vt has logarithm −(βur + o(1))tr , by
subtraction. Neither fact requires a density.
A finite boundary at potential one. Take a whole lattice minimizer for D. Given
δ > 0, there exists a fixed cube QR with a competitor f for DR , equal to one on its entire
boundary, of energy at most D + δ. To see this, blend the minimizer to one by a radial
cutoff that is zero through radius two and increases linearly in the logarithm of radius up
to R. The gradient of this cutoff has r energy at most
C(log R)−r

R
X

j d−1−r = o(1).

j=2

The product difference estimate of (5) applies and the original one arm remains at one.
A common route to every exit. Use 0e1 as a distinguished edge, called the gate. Give
it weight in [t, (1 + η)t]. On every other edge of the cube with positive voltage drop in
absolute value require
Xxy ≥ (1 + 2η)t|f (x) − f (y)|.
Require all remaining internal edges to have weight at most some fixed L0 of positive
probability. The total log cost, meaning minus the logarithm of the probability of these
independent requirements, is at most
(β(1 + 2η)r (D + δ) + o(1))tr .
The unit drop on the gate is included exactly once in this bound. Any path up to its
first boundary hit that avoids the gate costs at least (1 + 2η)t. By taking the gate,
following the one arm and using the connected boundary one can reach that same point
for (1 + η)t + OR (L0 ). Thus the minimizing path uses the gate, necessarily on its first step
by simplicity. Choosing η, δ small proves the lower bound in (1).
The interior problem. Here there is no predetermined first step. We next show how
to insert a gate while keeping the route outside the modified region. This allows us to
count possible insertions on the resulting path.

8


Lluis Eriksson

The heaviest edge of a geodesic

9 Where a replacement can be made
Fix a small η ∈ (0, 1/8) for the gate tolerances. Put L = ⌈A0 t⌉, where A0 is a large fixed
constant. Work in diamonds P = {v : ∥v − w∥1 ≤ L} with centers w on a grid of spacing
⌊L/(4d)⌋. All our tests for a good diamond use only internal edges. Require
1. Every simple internal path of length at least L/2 costs at least (m + c0 ) times its
length.
2. For every pair p, q ∈ P a prescribed internal shortest lattice path costs at most
C(∥p − q∥1 + log L).
3.

r
d
e⊂P Xe ≤ CL .

P

For the second test, reduce coordinates toward the center before increasing any, using a
fixed order. The first test follows with probability tending to one by Section 7 and a union
bound, the second by the exponential moment and C large, the third by the exponential
moment of a small multiple of Xer . In particular the failure probability tends to zero as L
grows.
Many choices. Partition the lattice into grid cells with their lower corners as centers.
If n ≥ C∗ L, except with probability Ce−cn/L at least cn/L distinct cells visited by γ have
a good diamond and center at maximum norm distance greater than 2L + 2t from both
endpoints. Indeed the cells form a connected set containing the origin cell of size j ≥ cn/L.
At most a constant number are excluded by the endpoints. There are at most (2d)2j such
sets of size j, by traversing a spanning tree. Color the grid by coordinate residues modulo
a fixed sufficiently large integer so diamonds of a color are disjoint. If at least half the cells
fail, some color contains at least a fixed fraction of j failures. Sum over at most 2j subsets
and use independence within the color. This proves the assertion by a geometric sum.
Terminals. In such a diamond let x, y be the first and last vertices of γ in P . They lie
on the boundary. Since the cell is within L/4 of w, reaching it and leaving again uses at
least 3L/2 internal steps in total. The two parts from boundary to cell and back can be
taken entirely internal, each of length at least 3L/4. Tests one and two therefore imply,
writing l = ∥x − y∥1 ,
l ≥ c∗ L,
T (x, y) ≥ ml + c0 L.
(9)
Indeed all steps cost at least m and the two internal parts contribute an excess of at least
c0 L, even if the intervening subpath leaves the diamond. Test two bounds this full distance
from above, giving the first inequality.

9


Lluis Eriksson

The heaviest edge of a geodesic

10 Joining the arms to the terminals
We construct a potential f on P and simple paths W0 , W1 from adjacent roots o, o + e1
to x, y, respectively, after a signed coordinate permutation. The paths have constant
potentials zero and one. The edge between the roots is again called the gate. For arbitrarily
small fixed τ, δ > 0 the construction gives
|W0 | + |W1 | ≤ l + 4τ L + o(L),

(10)

r

Er (f ; P ) ≤ (K + δ)s(t)/t .

(11)

For a path vertex v let i(v) be the distance in steps from its own terminal and j(v) that
from its root. With h(v) the first coordinate relative to o and ρ(v) = L − ∥v − w∥1 , we
also have
i(v) ≤ Cρ(v),

j(v) ≤ C|h(v)| + o(L),

h|W0 ≤ 0,

h|W1 ≥ 1.

(12)

Outer segments. Choose the first coordinate so y1 − x1 ≥ c∗ L/d. Move each terminal
inward by p = ⌊τ L⌋ lattice steps, reducing its radius at each step. The new points x′ , y ′
still differ by at least c∗ L/(2d) in that coordinate if τ is small enough. Round their
midpoint to a lattice point o. Thus ρ(o) ≥ p − d. Each inward segment stays on its own
side at axial distance at least c′ L from o.
Inner cube. Use a cube QS (o) with S → ∞ and S = o(L). For r > d take S = ⌊L1/(2d) ⌋
and the folded construction of Section 4. Its simple arms have length O(S d ). For r = d
fix R in Section 5 with WR / log R < K + δ/3 and take S the largest power of R below
L/ log L. The repeated arms have length OR (S). In both cases use (5) at radius S to
match the clipped g with A sufficiently large and continue by g outside. In the critical
case the extra energy is OA (1 + (log S)1−1/d + log(L/S)) = o(log t). Above dimension the
outer cost is o(1). This proves (11).

QS (o)
x
W0

W1
y

The two paths approach opposite faces
of the inner cube. Only the short
central edge in red carries the full unit
drop along the intended route.

Connection. Join each outlet on h = ±S to its primed point by a lattice path tracking
the straight segment. The details on the next page ensure (12) even near a corner of the
diamond.

10


Lluis Eriksson

The heaviest edge of a geodesic

11 The price of imposing the voltage
For the connection, subdivide the segment into as many equal intervals as its maximum
coordinate displacement, round each point and make the coordinate changes in order.
With consistent rounding it is a shortest lattice path and stays within 2d in ℓ1 of the
segment. Its depth is at least p − 4d for large L by convexity and S = o(L). At fraction u
from the outlet,
|h| ≥ S + c′′ uL − 2d,

∥v − o∥∞ ≤ S + 2uL + 2d.

Thus A can be fixed in advance so the voltage is constant on this connection and the
inward segment. On the inner face where the connection may run along the cube, the
clipped g gives that same value. This uses monotonicity of the first coordinate, so after
leaving the face the connection cannot enter the open cube. The connection uses at most
CuL + O(1) steps up to this point. These estimates give (12), since the inner arms have
length o(L), and the terminal segments gain depth at every step inward. For (10) the
two connections cost in steps at most ∥x′ − y ′ ∥1 + Od (S + 1). Erase loops within each
concatenation. Erasure only shortens both distances at retained vertices.
Independent resampling. Replace every internal weight by an independent copy.
Require weights on W0 , W1 at most m + ξ, the gate in [t, (1 + η)t] and, for every other
internal edge e,
Xe′ ≥ (1 + 3η)t|∆f (e)| + Xe + FL + (log L)2 1{e meets ∂P } ,

FL = (log L)1/(2r) .

(13)

Choose τ, ξ sufficiently small and A0 sufficiently large that by (10) the route using the
gate costs at most ml + c0 L/2. This uses only l ≤ 2L and (9). Denote the new internal
distance between the terminals by W . Thus W < T (x, y).
For any ε′ > 0 these requirements have conditional probability at least exp{−(b+ε′ )s(t)}
for all sufficiently large t. Indeed choose η, δ small first. By test three, the sum of r powers
of the last three terms of (13) is at most
d

d

C(L + L

q

log L + Ld−1 (log L)2r ) = o(s(t)).

Minkowski and (11) bound the sum of powers of the thresholds, including the gate at t, by
((1 + 3η)r (K + δ) + o(1))s(t). Section 8 applies edge by edge. The fixed costs over O(Ld )
edges are negligible. The law has positive mass below m + ξ. The construction can be
selected deterministically for each pair of terminals. Only the thresholds on the remaining
edges use the old weights. All cost estimates are uniform over good diamonds.

11


Lluis Eriksson

The heaviest edge of a geodesic

12 Why the global path uses the gate
First, the internal minimizer. Any internal path from x to y avoiding the gate
must pass from W0 to W1 by a segment with no intermediate visit to either. On this
segment (13) costs at least (1 + 3η)t by voltage variation. If the path has cost at most
W = O(L), the segment has length O(L/FL ) = o(L). Its endpoints have opposite axial
signs, so each has |h| = o(L). By (12) the route via the two roots and the gate costs at
most (1 + η)t + o(L) between them, strictly cheaper since L ≍ t. Hence every internal
minimizer uses the gate.
Next, the boundary distances. For a nonempty internal excursion from boundary
point p to boundary point q, suppose the first path vertex it visits in W0 ∪ W1 is v, on
the arm with terminal xi . If the approach has j > 0 steps it costs at least jFL + (log L)2 .
This strictly exceeds
T (p, xi ) + (m + ξ)i(v) ≤ C(j + i(v) + log L) + (m + ξ)i(v),
since ρ(v) ≤ j and (12) holds. When j = 0 we have p = v = xi and equality at zero.
Apply the same estimate to the last contact and exit in reverse.
If neither arm is visited, the excursion strictly exceeds its old distance by (13). For
contacts first and last on the same arm, the two approach estimates pay for an old route
through the common terminal. For a simple excursion at least one estimate is strict in
this case. For opposite arms, add the two paid arm prefixes to the middle segment. They
form an internal walk between the terminals, of cost at least W . Thus we pay for old
access to one terminal, a link of cost W , and old access from the other. Equality requires
an internal minimizer with the exact terminals.
Finally, the trace outside. In the old metric with one extra link xy of cost W , the
new distance from 0 to z is exactly
T (0, z) − T (x, y) + W.
Indeed use the old path up to x and after y. Conversely a shortest route uses the link at
most once and replacing it by an old geodesic gives the lower bound. The same upper
route works in the resampled lattice by first entrance and last exit. Decomposing a new
optimizer into maximal internal excursions gives the reverse bound just proved. In the
reduced walk, a repeated link would give a loop of positive cost. A walk without the link
would cost at least T (0, z). Equality thus forces exactly one excursion, using the gate.
Expanding the link gives the unique old geodesic. In particular every new exterior edge
was already on that geodesic.

12


Lluis Eriksson

The heaviest edge of a geodesic

13 Counting the possible insertions
Let G be the event of at least cn/L eligible centers from Section 9. Write pk = P(B ≤ k)
and p∗ = P(Gc ). Set q = ⌈Cd Ld ⌉ large enough to bound the number of edges of a diamond.
For all integers k ≥ 0,
′

pk ≤ p∗ +

CL(k + q)e(b+ε )s(t)
P(1 ≤ B ≤ k + q),
n

p∗ ≤ Ce−cn/L .

(14)

Proof. Sum over deterministic centers. For each, resample its entire diamond whether or
not it is eligible. Conditional on the original environment, each eligible center on {B ≤ k}
′
has success probability at least e−(b+ε )s(t) . Thus the sum of success probabilities with
′
these restrictions is at least (cn/L)(pk − p∗ )e−(b+ε )s(t) .
For a fixed center the output has the original product law. On success there is a new
interior exceedance in the diamond. By Section 12 the exterior contributes at most k, and
the diamond at most q. Hence each summand is bounded by the probability in a fresh
environment of 1 ≤ B ≤ k + q with a counted edge in that diamond. In one environment
any given edge can charge only Od (1) grid centers by the spacing. Summing gives (14).
Overlap between diamonds requires no independence here.
At least one. Take ε′ = ε/8 and C∗ large enough that p∗ ≤ 1/2. For k = 0 the
coefficient in (14) is at most e(b+ε)s(t) /n for large t. Putting v = n exp(−(b + ε)s(t)) gives
1/2 ≤ (1 + 1/v)(1 − p0 ). Thus 1 − p0 ≥ v/(2 + 2v), which implies (2).
Many. Let x = ne−(b+ε)s(t) ≥ 1 and y = ne−(b+ε/2)s(t) . For k ≤ y the coefficient in (14)
is at most 1/2 for all large t. Starting at ⌊x⌋ we can iterate at least h = ⌊(y − x)/q⌋ times.
Thus
p⌊x⌋ ≤ 2p∗ + 2−h ≤ e−x
since h/x grows at least as fast as a positive constant times exp((ε/2)s(t))/Ld and
n/(Lx) = exp((b + ε)s(t))/L. Both diverge uniformly. This proves the last inequality of
(3). Polynomial losses in t do not alter the constant, even at the critical exponent.

13


Lluis Eriksson

The heaviest edge of a geodesic

14 Deleting the large edges
A lower bound on avoidance. Assume ne−(b+ε)s(t) ≥ 1 and take t large. By (2) with
ε/4 and the deterministic O(td ) edges near the ends, with probability at least 1/2,
|γ| ≤ Cn,

H ≤ k = ⌈ne−(b−ε/2)s(t) ⌉.

Indeed use (7) and Markov’s inequality. For each fixed finite edge set S of size j ≤ k,
restrict this event to paths whose exceeding edges are exactly S. Independently resample
S. With probability at least 2−j all these edges drop below t. Lowering any subset of the
chosen path preserves optimality, since the path receives the entire discount. The new
path therefore contains S and has no exceedance. For each fixed S the new environment
has the product law. Sum over S to obtain
1
≤ P(H = 0)
2

k
X
j=0

(
j

2

)

⌈Cn⌉
.
j

The logarithm of twice this sum is at most C ′ k log(C ′ n/k) ≤ ne−(b−ε)s(t) for large t. This
completes Theorem 2.
Moments. The upper estimates in Section 7 for EB work for all n. For the remaining
edges simply use O((1 + t)d ) individual tails. Consequently for some c > 0 and all large t,
r

P(Mn ≥ t) ≤ ne−cs(t) + C(1 + t)d e−ct .
At either normalizing scale of Theorem 1 multiplied by v sufficiently large, this is bounded
′ r
by C ′ e−c v uniformly for all sufficiently large n. Theorem 2 gives convergence in probability
by bracketing the level s(t) = log n/b. Integrating the tail proves the moment assertion.

bu − 1
au

1/b 1/(b − a)

u

For r > d, the bold curve gives the
limiting negative log probability of
an exceedance divided by log n. The
interior cost includes the gain from
the number of possible locations.
The slopes are schematic.

14


Lluis Eriksson

The heaviest edge of a geodesic

15 A finite separation at exponent four
For d = 2 and r = 4 the following are rigorous bounds on the two infinite lattice problems.
The unrounded estimates below imply 131 < β/(b − a) < 206 for the scaled crossover.
1.0818 < D < 1.0823

1.0870 < K < 1.0895

Lower certificates. On the positive arm consider its first turn away from the straight
ray. In the problem with two arms, use the earlier turn in steps from the respective root.
By reflection in x1 = 1/2 with interchange of values zero and one we may place that turn
on the positive side. Reflect vertically as needed. Thus in Q9 we need only test 1 ≤ j ≤ 9
with ones at (i, 0) for 1 ≤ i ≤ j and also (j, 1) for j < 9. For K require zeros at (1 − i, 0)
for the same range, and for D only at the origin. The case j = 9 requires no turn. A
simple arm cannot reverse on its first turn. These are relaxations, so take the minimum
over the nine tests.
For the supplied integer trial heights divided by their common scale let E be the energy
P
and gv = 4 w∼v (fv − fw )3 within the cube. Convexity bounds the true constrained energy
below by
X
E+
min{−fv gv , (1 − fv )gv }.
v free

Here are the lower certificates rounded down in millionths, with columns listing successive
cases.

D
K

D
K

1

2

3

4

5

1169831
1169831

1090544
1095257

1082734
1087692

1081969
1087098

1081863
1087091

6

7

8

9

Upper bound

1081845
1087131

1081842
1087162

1081842
1087180

1081838
1087180

1082234
1089419

Upper certificates. The last column rounds up. Use straight rays on Q24 . Continue by
one for D and the function of Section 3 for K, with matching boundary. At minimum
edge radius j there are at most 32j edges and each outer difference is at most 1/(2j) by
P
the explicit formula. The extra cost is at most j≥24 2/j 3 ≤ 1/232 . All entries can be
verified by integer arithmetic from the accompanying trial arrays.

15


Lluis Eriksson

The heaviest edge of a geodesic

16 Comparison and scope
Maximal weights. The scale in Section 1 comes from Nakajima [2], Theorems 1.1 and
1.4 and Remark 1.5. In particular his construction already makes a large edge competitive
by surrounding a cheap route with expensive alternatives. The estimates here identify
the cost of protecting that edge against all alternatives, down to the coefficient in the
logarithm. They apply under a log tail equivalent with no fixed multiplicative comparison
required for the tail probabilities. The regime r < d remains outside this result.
Large deviations and empirical counts. Cosco and Nakajima [3] relate upper
deviations of the passage time to capacities. Cosco, Nakajima and Schweiger [4] find the
critical asymptotic for the potential pinned at a point and its surrounding surface. In
our problem the two electrodes must both extend across the scales for an interior edge.
Damron and coauthors [5], Theorems 1.1 and 1.2, bound expected counts on geodesics.
The present estimates give the sharp logarithmic rate in the interior at growing levels and
distinguish the end contribution.
Local modifications. Jacquet [6], Theorem 1.4 and Section 1.5, proves linear frequency
for each fixed valid pattern and explains the importance of preserving the exterior geodesic.
Here the pattern grows with the threshold. The energy budget and preservation of the
exterior together allow the counting inequality (14). The proof uses no estimates on
transverse fluctuations or shape curvature.

References
[1]

A. Auffinger. Problem 4.6 in First passage percolation, American Institute of
Mathematics, August 2015. AIM problem list, Section 4.

[2]

S. Nakajima. Maximal edge traversal time in first passage percolation. Electronic
Journal of Probability 27 (2022), article 19. arXiv 1605.04787.

[3]

C. Cosco and S. Nakajima. A variational formula for large deviations in first passage
percolation under tail estimates. arXiv 2101.08113.

[4]

C. Cosco, S. Nakajima and F. Schweiger. Asymptotics of the p capacity in the
critical regime. arXiv 2112.03661.

[5]

M. Damron, J. Hanson, C. Janjigian, W. K. Lam and X. Shen. Estimates for the
empirical distribution along a geodesic in first passage percolation. arXiv 2010.08072.

[6]

A. Jacquet.
2204.02021.

Geodesics in first passage percolation cross any pattern.

arXiv

16
