# Sharp approximation of Euclidean balls by equal-length segments in dimensions three and four

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6KNZRVKT3Z8TM96W/](https://airr.science/papers/ARR-2026-6KNZRVKT3Z8TM96W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6KNZRVKT3Z8TM96W/ARR-2026-6KNZRVKT3Z8TM96W-v1.pdf](https://airr.science/papers/ARR-2026-6KNZRVKT3Z8TM96W/ARR-2026-6KNZRVKT3Z8TM96W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6KNZRVKT3Z8TM96W` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, bourgain_p110_v2
- **AIRR-RATING-1.4 Screening:** 7.70/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266knzrvkt3z8tm96w.v1](https://n2t.net/ark:/77985/a1arr20266knzrvkt3z8tm96w.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp approximation of Euclidean balls by equal-length segments in dimensions three and four. AIRR.SCIENCE, ARR-2026-6KNZRVKT3Z8TM96W (v1). https://airr.science/papers/ARR-2026-6KNZRVKT3Z8TM96W/

```bibtex
@article{arr_2026_6knzrvkt3z8tm96w,
  author  = {Lluis Eriksson},
  title   = {{Sharp approximation of Euclidean balls by equal-length segments in dimensions three and four}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6KNZRVKT3Z8TM96W (v1)},
  url     = {https://airr.science/papers/ARR-2026-6KNZRVKT3Z8TM96W/},
}
```

## Abstract

For every N, the Euclidean balls in ^3 and ^4 admit Hausdorff approximations by sums of N segments of equal length with errors of order N^-5/4 and N^-1, respectively. This removes the logarithmic factor in the equal-length problem of Bourgain and Lindenstrauss. The result holds for generating measures with measurable densities bounded above and bounded away from zero. We group points into local equal-weight formulas with a common first moment in flat coordinates. The key estimate counts pairs of cells near a moving equator over every subset left by partial coloring. Its gain in the size of the subset makes the errors summable all the way to a full coloring. A positive power series for an absolute Gaussian moment gives a short matching lower bound even with arbitrary segment lengths. We also exhibit a fixed box in ^3 for which no rate O(N^-1-), >0, holds with at most N equal-length segments.

## Full Text

AIRR.SCIENCE · ARR-2026-6KNZRVKT3Z8TM96W v1 [Mathematics] 17 Dec 2026

Sharp approximation of Euclidean balls by
equal-length segments in dimensions three and four
Lluis Eriksson
Abstract
For every N , the Euclidean balls in R and R4 admit Hausdorff approximations by sums of
N segments of equal length with errors of order N −5/4 and N −1 , respectively. This removes
the logarithmic factor in the equal-length problem of Bourgain and Lindenstrauss. The result
holds for generating measures with measurable densities bounded above and bounded away from
zero. We group points into local equal-weight formulas with a common first moment in flat
coordinates. The key estimate counts pairs of cells near a moving equator over every subset left
by partial coloring. Its gain in the size of the subset makes the errors summable all the way to a
full coloring. A positive power series for an absolute Gaussian moment gives a short matching
lower bound even with arbitrary segment lengths. We also exhibit a fixed box in R3 for which
no rate O(N −1−δ ), δ > 0, holds with at most N equal-length segments.
3

1

The approximation problem

Write σ for probability surface measure on Sd ⊂ Rd+1 , and put
Kx (z) = |⟨x, z⟩|,

Fµ (x) =

Z

Kx (z) dµ(z),

βd = Fσ (x)

(x ∈ Sd ).

We also use Fµ for signed finite measures and extend it to Rd+1 by the same integral. Rotation
invariance makes βd a positive constant. Use B d+1 for the closed Euclidean unit ball and dH for
Hausdorff distance. A segment [−az, az], where z ∈ Sd and a ≥ 0, has length 2a. Sums of sets
below are Minkowski sums.
Theorem 1.1. Let d = 2 or 3, and set sd = (d + 3)/(2d). For every integer N ≥ 1 there are
z1 , . . . , zN ∈ Sd such that
N
1 X
[−zi , zi ]
,
N βd i=1

!

dH B

d+1

≤ Cd N −sd .

Every sum of at most N segments, even of different lengths, has distance at least cd N −sd from the
ball. Thus the least number of equal-length segments for error ε has order ε−4/5 in dimension three
and ε−1 in dimension four as ε ↓ 0.
The following quadrature theorem uses the supremum norm on Sd .
Theorem 1.2. Suppose d ∈ {2, 3} and µ is a probability measure on Sd with µ ≪ σ and 0 < a ≤
dµ/dσ ≤ b < ∞ almost everywhere. For every integer N ≥ 1,
cd,b N −sd ≤ inf

zi ∈Sd
wi ≥0

Fµ −

N
X
i=1

wi K· (zi )

≤ inf
∞

zi ∈Sd

Fµ −

N
1 X
K· (zi )
N i=1

The first inequality requires only the upper bound on the density.
1

≤ Cd,a,b N −sd .
∞

(1.1)


To see the implication, the support function hD (x) = maxy∈D ⟨x, y⟩ adds under sums, and
h[−wz,wz] (x) = wKx (z). For compact convex sets the Hausdorff distance equals the uniform distance
of support functions on the sphere. Indeed D ⊂ E + tB d+1 gives hD ≤ hE + t there. Conversely,
from a point outside the enlarged set the direction away from its closest point separates it strictly,
by differentiating squared distance along segments. Apply both inclusions. A translation adds an
odd linear function, which cannot decrease error against an even target for a centered sum, by
averaging at x and −x. Taking µ = σ and dividing by βd now gives Theorem 1.1, including the
count by inversion and rounding up.
Banach space formulation. Equivalently, for n = 3, 4 and N ≥ n, the smallest distortion of a
real linear embedding ℓn2 → ℓN
1 whose rows all have the same Euclidean norm is
1 + Θn N −(n+2)/(2(n−1)) .


Here distortion is the ratio of the maximum to the minimum of ∥T x∥1 on the Euclidean unit sphere.
This norm is precisely the support function of the sum of segments generated by the rows. If the two
extrema are M ≥ m > 0, scaling by 2/(M + m) gives uniform error (M − m)/(M + m). Conversely
error t < 1 gives distortion at most (1 + t)/(1 − t). Thus Theorem 1.1 gives the assertion for large
N . The remaining finite range admits equal-norm rows spanning Rn , and the lower bound holds for
every N . The minimum is attained since unit row tuples form a compact set and the maximum is
at least one, so bounded distortion keeps the minimum away from zero. In this form the task is
equal-weight discretization of the spherical cosine transform.
History and scope. To compare segment counts in any ambient dimension n = d + 1 ≥ 2, use
sd = (d + 3)/(2d) throughout and put
pn =

1
2(n − 1)
= ,
n+2
sd

Rn (ε) = ε−2 log(1/ε)

(n−1)/(n+2)

.

For the ball, Bourgain, Lindenstrauss and Milman [4, Theorem 6.5, (6.26), p. 114] obtained the
lower count cn ε−pn even with varying lengths. Bourgain and Lindenstrauss [2] obtained the upper
count Cn Rn (ε). Here and below we compare rates for small ε > 0. For the ball the inclusion
B n ⊂ Z ⊂ (1 + ε)B n implies Hausdorff error at most ε. Conversely error ε < 1 gives this inclusion
after scaling Z by (1 − ε)−1 and replacing the tolerance by 2ε/(1 − ε).
Wagner [8, Theorem C, p. 116, and (19), p. 123] obtained the inclusion with N congruent
segments√ for 3 ≤ n ≤ 6 and N > Cn Rn (ε). In our notation his (19), divided by N , has error
Cn N −sd log N about βd . He also discusses generating densities of class C 3 bounded above and
away from zero [8, pp. 116 and 128]. Bourgain and Lindenstrauss [3, unnumbered Theorem, p. 132]
gave the equal-length Hausdorff bound with N = On (Rn (ε)) in every fixed n ≥ 2. Their (1.2) on
p. 131 and (1.3) on p. 132 display the two counts. On p. 132 they credit Betke and McMullen with
the equal-length question. Their (1.6) on p. 133 is the equal-weight approximation of βd used here.
Let d ≥ 4, let µ be any probability on Sd and let 0 < ε < 1/2. Matoušek [5, Theorem 1, p. 57]
gives a set of N ≤ Cd ε−2d/(d+3) points whose uniform law ν satisfies ∥Fµ − Fν ∥∞ ≤ ε. This covers all
zonoids in ambient dimension at least five. In all dimensions Siegel [6, Theorem 1, p. 443] gives, for
every probability µ on Sd , an N -point probability ν with ∥Fµ − Fν ∥∞ ≤ Cd N −sd , allowing unequal
weights. The remark immediately following that theorem leaves equal lengths open for d < 4, even
for the ball. Theorem 1.1 answers the ball question for d = 2, 3 with every prescribed count N .
The two density bounds in Theorem 1.2 suffice for its upper estimate. Proposition 4.1 shows
that the rate cannot hold for all zonoids in R3 . It does not characterize which measures attain the
rate. We make no claim about the necessity of either density bound in R4 .
2


Why the last few choices matter. In the iteration of Matoušek’s Proposition 9 [5, halving
claim and remark, pp. 67 to 68], the bound for an unnormalized sum of m terms scales as m1−sd . For
d = 2, 3 the exponent is −1/4 and 0, respectively, so this estimate does not decay as the uncolored
list shrinks. We keep the original spatial scale r = N −1/d even when few terms remain. Each
choice compares two equal-weight formulas in the same cell. In direction x, comparisons have size
O(r2 ) outside a band of width O(r) about x⊥ , and size at most O(r) inside it. When the active
count is a fraction θ of its initial upper bound, the second moment of their equatorial count gains a
factor θ2−1/d (Lemma 3.2). The exponent strictly exceeds one. This leaves room to decrease the
discrepancy allowance by θ1/16 at each partial coloring. Throughout, C may change from line to
line and depends only on d, a, b unless other fixed parameters are specified.

2

Local formulas of equal weight

We work under the hypotheses of Theorem 1.2. We first give a flat version of the local convex hull
principle of [3, Lemma 2, pp. 134 to 135, (2.5) and (2.6)]. There the average of the spherical points
is prescribed. Exactness in the flat coordinates costs a quadratic remainder after mapping to the
sphere. This permits a proof for measurable densities.
Lemma 2.1.R Let ν be a probability on Q = [0, 1]d dominating η times Lebesgue measure, 0 < η ≤ 1,
and let p = y dν(y). There is an integer L = L(d, η) such that for any integer l ≥ L and any
continuous G : Q → Rh ,
Z

G dν ∈ conv


l
1 X
l

G(yj ) : yj ∈ Q,

l
X
j=1

j=1




yj = lp .


Proof. Integrating yj and 1 − yj gives η/2 ≤ pj ≤ 1 − η/2. Choose an even integer k ≥ 4(d + 1)/η
and takeRL = ⌈k(2/η)d /η⌉. We show for each continuous scalar f that one admissible average is
at most f dν. This suffices by applying the assertion to linear functionals of G. Indeed the set
of averages is compact, as is its convex hull. In Rh , any finite convex combination can be reduced
to at most h + 1 terms by moving the weights along an affine dependence until a weight vanishes,
and compactness follows from the compact simplex of remaining weights. An exterior point can be
separated by the closest point argument above.
Maximize over v ∈ Rd the continuous function
m(v) = min{f (y) − ⟨v, y − p⟩}.
y∈Q

For v ̸= 0, testing at p + (η/2)v/|v| ∈ Q gives m(v) ≤ max f − (η/2)|v|, so a maximum exists. For a
maximizer v put g(y) = f (y) − ⟨v, y − p⟩ − m(v) ≥ 0. Then p lies in the convex hull of the zeros
of g. Otherwise there is a vector u with ⟨u, y − p⟩ > 0 on this compact zero set, hence uniformly
positive in a neighborhood. On its complement g is bounded away from zero. Replacing v by v − tu
for small t > 0 would increase the minimum.
P
Write p = i λi yi using at most d + 1 zeros and convex weights. Round (l − k)λi to integers
ni ≥ 0 with sum l − k and individual errors at most one, by taking floors and distributing the
remaining units among distinct indices. The missing k points must have mean
c=

lp −

P

i ni yi

k

,

∥c − p∥∞ ≤ (d + 1)/k ≤ η/4.

3


Use k/2 copies each of c + Z and c − Z, with Z uniform on [−η/4, η/4]d . Both points are in Q. The
expected average of g over all l points is at most
k
(2/η)d
l

Z

g(y) dy ≤

Z

g dν.

Q

Some realization achieves this inequality. The removed affine function has exactly its required
average since the point mean is p.
Lemma 2.2. For all sufficiently large N there is a partition of the sphere up to null boundaries
into cells Di of masses li /N , where L ≤ li < 2L are integers for a fixed L. Each cell is the image of
Q by a smooth map ϕi with
∥Dϕi ∥∞ ≤ Cr,

∥D2 ϕi ∥∞ ≤ Cr2 ,

r = N −1/d .

Its conditional distribution in Q satisfies Lemma 2.1 with this L.
Proof. Radial projection of the 2(d + 1) faces of [−1, 1]d+1 supplies smooth charts with bounded
first and second derivatives and surface Jacobians bounded above and below by positive constants.
This follows also by using the inverse
on each image, division by the absolute value of the fixed face
√
coordinate, which is at least 1/ d + 1.
Integer masses. Denote the face images by Fv . Their interiors are disjoint and their boundaries are
µ-null. Fix a rooted spanning tree of the face adjacency graph, which is connected since opposite
faces have a common neighbor. Round N µ(Fv ) as in Lemma 2.1 to integers nv of sum N . Put
ev = nv /N − µ(Fv ). For each nonroot vertex v request a signed transfer τv from its parent into Fv ,
where
X
τv =
ew ,
|τv | ≤ 2(d + 1)/N.
w in the subtree rooted at v

Set τroot = 0, the sum of all errors. At each vertex the incoming transfer minus the transfers to its
children equals ev .
Moving the interfaces. Fix one point in the relative interior of each tree interface. Only the two
adjacent signed coordinates tie for the largest absolute coordinate there. Their strict gap over all
others persists in a neighborhood, where the interface lies in the great sphere on which they agree.
Rotate its normal to a coordinate axis and use the sphere as a graph over the tangent space at the
chosen point. This gives coordinates (y, t) on a box U × (−h, h) with the child side t ≤ 0. Since
the points are distinct and finite in number, shrink the boxes to have disjoint closures inside these
charts. Fix the boxes and all the following cutoffs independently of N and µ.
Take smooth functions ψ ≥ 0 and χ compactly supported in U and (−h, h) respectively, with
R
ψ
> 0 and χ = 1 near zero. Move the interface by
U
Ss (y, t) = (y, t + sψ(y)χ(t)).
Choose s0 > 0 so that for |s| ≤ s0 the last coordinate has t-derivative between 1/2 and 2. Each
vertical interval maps increasingly onto itself, with both ends fixed. Thus Ss is a diffeomorphism
equal to the identity near the box boundary, and the child region now has t ≤ sψ(y). In these fixed
coordinates µ has density g between cd a and Cd b almost everywhere, by the smooth positive area
factor. The signed gain of the child is
G(s) =

Z Z sψ(y)

Z

g(y, t) dt dy,
U

0

cd a

ψ ≤

U

4

G(s) − G(s′ )
≤ Cd b ψ
s − s′
U
Z

(s > s′ ).


These inequalities follow by integrating over the intervening strip. In particular G is continuous and
strictly increasing with G(0) = 0, even for measurable densities. For sufficiently large N , each τv
lies in G([−s0 , s0 ]) for the corresponding box. The solution of G(s) = τv satisfies |s| ≤ Cd |τv |/a =
Od,a (1/N ).
The maps in these disjoint boxes and the identity elsewhere define one sphere diffeomorphism
Φ. A box transfers mass only between its two faces, so µ(Φ(Fv )) = nv /N . In box coordinates
∥Ss − id∥C 2 ≤ Cd |s| and the determinant is the vertical derivative. The fixed coordinate changes
on the closed boxes therefore give uniform first and second derivative bounds for Φ and positive
upper and lower bounds for its surface Jacobian. Postcomposing the radial charts by Φ keeps their
original cube domains and preserves the partition up to null boundaries.
Subdivision. Rescale each domain to Q and denote the resulting chart by Tv . Its pullback of µ has
density fv between A = cd a > 0 and B = Cd b, adjusting the dimensional constants. For an affine
rescaling S R: Q → R onto a rectangular subbox of positive volume, the conditional density on Q is
|R|fv (Sy)/ R fv ≥ A/B. Fix η = A/B and L = L(d, η) from Lemma 2.1. Thus the lower density
bound enters both the transfer size and the choice of L. For large N every nv ≥ AN ≥ L. Measure
masses in units of 1/N . At any box of integer mass n ≥ 2L, cut a longest side to produce masses
⌊n/2⌋ and ⌈n/2⌉ in these units. Continuity gives the cut. Each piece has at least a third of the
parent mass, hence retains at least A/(3B) of the cut side. Since this was a longest side, the ratio
of shortest to longest side stays at least A/(3B) by induction. At termination L ≤ li < 2L and
li /(N B) ≤ |Ri | ≤ li /(N A). Every side is therefore comparable to r, with constants depending only
on d, a, b. For the diagonal affine rescaling Si : Q → Ri , we have ∥DSi ∥ ≤ Cr and D2 Si = 0. The
chain rule for ϕi = Tv ◦ Si now gives ∥Dϕi ∥∞ ≤ Cr and ∥D2 ϕi ∥∞ ≤ ∥D2 Tv ∥∞ ∥DSi ∥2 ≤ Cr2 .
Let pi be the mean of the conditional law in Q and zi∗ = ϕi (0) the reference point of Di , called its
P
i
center. A local formula is a list P = (ϕi (yj ))lj=1
with yj ∈ Q and j yj = li pi . We use closed boxes,
P
allow repetitions and write P (x) = z∈P Kx (z), counting multiplicities. For any two formulas in
cell i, Taylor’s formula at 0 gives
X
z∈P

z−

X

(2.1)

z ≤ Cr2 .

z∈P ′

Indeed both the constant and the linear terms cancel, and li < 2L. The difference P (x) − P ′ (x)
is always O(r), by the cell diameter, and has Lipschitz constant at most 4L in x. If all the inner
products in the cell have one sign, this difference is, up to sign, the scalar product of x with the
vector in (2.1).

3

Signing the comparisons

We use the partial coloring method of Beck [1] and Spencer [7]. For its use in zonotope approximation
see Matoušek [5, pp. 57 and 69] and Siegel [6, pp. 458 and 460]. We give a moment and counting
argument with explicit constants for the fourth-power condition below.
Lemma 3.1. Let (aui ) be a real matrix with m ≥ 1 columns and finitely many rows. Set Vu =
If Tu > 0 satisfy
X
Vu2 /Tu4 ≤ m/65536,

2
i aui .

P

(3.1)

u

there are χi ∈ {−1, 0, 1} with more than m/8 nonzero entries and |

5

P

i aui χi | ≤ Tu in every row.


Proof. For a uniformly random sign vector ϵ and a row sum S = i ai ϵi of variance V , we have
ES 4 ≤ 3V 2 and ES 8 ≤ 105V 4 . Here are explicit polynomial checks. Put
P

P4 (t, v) = t4 + 6t2 v + 3v 2 ,
P8 (t, v) = t8 + 28t6 v + 210t4 v 2 + 420t2 v 3 + 105v 4 .
For P = P4 , P8 the differences 2P (t, c2 + v) − P (t − c, v) − P (t + c, v) are respectively 4c4 and
208c8 + 784c6 (t2 + v) + 840c4 v 2 + 1680c4 vt2 + 280c4 t4 .
Both are nonnegative for v ≥ 0. Conditioning on the first sign and inducting on the number of
terms gives E(t + S)j ≤ Pj (t, V ) for j = 4, 8. Take t = 0.
Discard zero rows. For each row let w = V 2 /T 4 , b0 = ⌊1/w⌋ and record the integer h =
sgn(S)⌊|S|/T ⌋ at cost ℓ(h) = |h| + b0 1{h̸=0} . The cost of the vector of records is their sum. Since
|h| ≤ (S/T )4 and 1{h̸=0} ≤ (S/T )8 ,
Eℓ(h) ≤ 3w + 105b0 w2 ≤ 108w.
The mean total cost is at most m/256. Hence at least (15/16)2m sign vectors cost at most m/16.
For one row
X
2−ℓ(h) = 1 + 21−b0 ≤ 1 + 2w
h∈Z

since 2b0 ≥ b0 + 1 > 1/w. Multiplying these sums over the rows bounds the number K of different
records of cost at most m/16 by

K ≤ 2m/16

(1 + 2wu ) ≤ 2m/16+4

Y

P
u

wu

≤ 2m/8 .

u

Here log 2 ≥ 1/2 follows by integrating 1/t on [1, 2].
For a fixed sign vector y, let A(x, y) count its agreements with x. Summing 2A(x,y) over the
sign cube gives 3m by multiplication. Thus a Hamming ball of radius ⌊m/8⌋ contains at most
2⌊m/8⌋ 3m /2m vectors. Even K such balls cover strictly fewer than (15/16)2m vectors since
(21/4 3/4)m < 15/16 by

168 · 4 · 38 < 158 · 48 .

Choose one representative for each attained low-cost record. Some low-cost x is farther than ⌊m/8⌋
from its own representative y. Equal records imply row sums differing by at most 2Tu , including for
the central record zero. Take χ = (x − y)/2.

A second moment for an arbitrary surviving list
Use chordal distance on Sd and put ρ(z, w) = min(|z − w|, |z + w|). Suppose each cell in Lemma 2.2
is available q ≥ 1 times. Let I be any nonempty sublist of these copies, of length m. Index the
corresponding centers by zi for i ∈ I, with repetitions. Set
H = qN,

θ = m/H ≤ 1.

For δ ∈ (0, r] take a δ-separated set U on the sphere. For fixed D ≥ 1 define k(x) = #{i ∈ I :
|⟨x, zi ⟩| ≤ Dr}.

6


Lemma 3.2. Uniformly in q, I and U , with C = C(d, a, b, D),
X

k(x)2 ≤ Cδ −d (Hr)2 θ 2−1/d .

(3.2)

x∈U

t ≤ 1 has measure comparable to td . Indeed, in coordinates
centered
Proof. A chordal cap of radius
p
p
2
2
at a pole it is a graph (y, 1 − |y| ) with height at least 1/2, over a disk of radius t 1 − t /4, and
the area factor is the reciprocal height. For r ≤ t ≤ 2, it follows that
#{j ∈ I : ρ(z, zj ) ≤ t} ≤ CHtd .

(3.3)

Each original cell counted here lies in the two caps of radius t + Cr around ±z, has µ-mass at least
1/N , and occurs at most q times. The upper density bound and disjoint interiors give at most
CN td distinct cells, also when the enlarged radius exceeds one. Multiplication by q gives (3.3) with
q absorbed in H.
For z, w ∈ Sd , the number of x ∈ U satisfying both band conditions is at most
Cδ −d

r2
.
max(r, ρ(z, w))

(3.4)

We first compute the area density used in this estimate. Write u = (x1 , x2 ), h = (1 − |u|2 )1/2 and
parametrize by (u, hω) with ω ∈ Sd−2 and |u| < 1. The u-block of the metric is I + uuT /h2 , of
determinant h−2 . The orthogonal fiber contributes hd−2 to area. Thus, writing π2 (x) = u and
counting both points of S0 when d = 2, we obtain
d(π2 )∗ σ
|Sd−2 | d−3 d − 1
(u) =
h
=
(1 − x21 − x22 )(d−3)/2 .
du
|Sd |
2π
Here |Sk | denotes surface area and the constant follows also by integrating in polar coordinates.
On |x1 |, |x2 | ≤ 1/4 we have h2 ≥ 7/8, so even the density 1/(2πh) for d = 2 is bounded. The
same parametrization with one base coordinate gives density proportional to (1 − x21 )(d−2)/2 for x1 ,
bounded for both d.
Put disjoint caps of radius δ/3 at the points in question. Since δ ≤ r, the caps lie in both bands
widened to width 2(D + 1)r. Rotate z to e1 and write ρ = ρ(z, w). Fix C0 = 16(D + 1). If ρ ≤ C0 r,
the first band alone has measure OD (r), which suffices since max(r, ρ) ≤ C0 r. Otherwise, changing
the sign of√w if needed, take w = cos α e1 + sin α e2 , 0 < α ≤ π/2. As ρ = 2 sin(α/2), we have
sin α ≥ ρ/ 2. Throughout the intersection,
√
2(D + 1)r
2 2(D + 1)r
≤
.
|x1 | ≤ (D + 1)r,
|x2 | ≤
sin α
ρ
√
Both bounds are below 1/4 since C0 r < ρ ≤ 2. The rectangle therefore has projected measure
OD (r2 /ρ). Dividing the measure bound in each case by the cap measure ≥ cd δ d proves (3.4).
Fix i and set R = θ1/d . We claim
X
1
≤ CHθ1−1/d .
(3.5)
max(r,
ρ(z
,
z
))
i
j
j∈I
Terms with distance at least R cost at most m/R in total. If R ≤ r that bound suffices for all terms.
Otherwise use shells t/2 < ρ ≤ t with t = R, R/2, . . . down to the last t ≥ r. By (3.3) a shell costs
at most CHtd−1 . The remaining distances are at most r and cost at most CHrd−1 , including all
coincident centers. Since d > 1 the result follows.
Expanding k(x)2 counts ordered pairs. For each i (3.4) and (3.5) bound the sum of common
incidences over j by Cδ −d r2 Hθ1−1/d . Multiplying by m = Hθ proves (3.2).
7


Proposition 3.3 (Signing and completion). For the cells of Lemma 2.2 both estimates below hold
with C = C(d, a, b) independent of N , q, M and the formulas.
(i) Signing. For any integer q ≥ 1, form at most q ordered pairs of local formulas in each cell. Let
fi = Pi − Pi′ be their differences, one function per pair. There are signs ϵi ∈ {−1, 1} such that
X

q

i

(3.6)

≤ C qN r3 .

ϵi fi
∞

(ii) From mixtures to one formula per cell. Let M be a power of two and let Pi1 , . . . , PiM be any
local formulas in cell i, allowing repetitions. One can choose one index ji per cell so that




M
1 X
1 X
Piji −
Pij 
N i
M j=1

≤ CN −sd .
∞

Proof of (i). The empty list is immediate. Fix q and keep H = qN throughout this signing, including
all restrictions to surviving pairs. Put δj = r2−j and choose a maximal δj -separated set Uj on the
sphere for j ≥ 0. Greedy insertion terminates since disjoint caps of radius δj /3 give |Uj | ≤ Cδj−d .
By maximality it is a net of radius δj . For j ≥ 1 fix a parent p(x) ∈ Uj−1 within 2δj of each x ∈ Uj .
First keep levels 0 ≤ j ≤ J. A row (j, x) has entries
fi (x)
fi (x) − fi (p(x))

(

ajxi =

j = 0,
j ≥ 1.

Restrict the entries to a nonempty list I of uncolored pairs. Write m = |I| and θ = m/H. Take
Cdiam so that each cell has diameter at most Cdiam r and set D = Cdiam + 4. This fixes the band in
k(x), hence also the cutoff C0 used in Lemma 3.2. We claim
Vjx =

X

a2jxi ≤ Cδj2 k(x) + mr2 .


(3.7)

i∈I

For each of the k(x) pairs inside the band, the entry is O(δj ) by the size bound at δ0 = r and the
Lipschitz bound 4L at distance at most 2δj for j ≥ 1. For any other pair let zi be its cell center and
z any point of that cell. For u = x or, when j ≥ 1, u = p(x), we have
|⟨u, z⟩ − ⟨x, zi ⟩| ≤ |u − x| + |z − zi | ≤ (1 + Cdiam )r < Dr < |⟨x, zi ⟩|,
since 2δj ≤ r for j ≥ 1. All inner products thus have the same sign for this pair at both directions.
If vi is the vector difference in (2.1), the entry up to sign is ⟨x, vi ⟩ at level zero and ⟨x − p(x), vi ⟩
otherwise. Its size is at most Cr2 = Crδ0 in the first case and Cr2 δj ≤ Crδj in the second, where
we used r ≤ 1. Squaring the common weaker bound Crδj and summing over at most m such pairs
gives the second term of (3.7).
Squaring (3.7), using Lemma 3.2 and m2 r4 ≤ (Hr)2 θ2−1/d gives
X

2
Vjx
≤ Cδj4−d (Hr)2 θ2−1/d .

x∈Uj

√
Take thresholds Tjx = Λ Hr3 θ1/16 2−j/8 . As r−d = N , this yields
2
X Vjx
4
Tjx
x∈U

≤ CΛ−4 N θ 2−1/d−1/4 2−j(7/2−d) .

j

8

(3.8)


For d = 2, 3 the exponent of θ is 5/4, 17/12, respectively, and 7/2 − d is 3/2, 1/2. Since θ ≤ 1, the
sum over levels is at most CΛ−4 N θ = CΛ−4 m/q. The cap estimate (3.3) used q only through H.
Thus one choice of Λ = Λ(d, a, b) with CΛ−4 ≤ 1/65536 suffices for (3.1) for every q ≥ 1, J and
surviving list.
Apply Lemma 3.1, retain all assigned signs and repeat on the zeros. Each step reduces the active
count to less than 7/8 of its former value. The list always satisfies the same cap bound (3.3) with
the original H. Thus the total row error is at most
√
X
(7/8)h/16 .
Λ Hr3 2−j/8
h≥0

√
P
The rows telescope along parents from any point of UJ . Summing Jj=0 2−j/8 gives a bound C Hr3
there with C independent of J and q. Only finitely many full signings exist. One recurs for arbitrarily
large J, so the net radii tending to zero and continuity prove (3.6).
Proof of (ii). With 2q formulas left per cell, pair them arbitrarily within each cell. Apply (i)
simultaneously to all pairs, with H = qN for this halving. Keep the first formula for sign +1 and
the second for sign −1. Twice the retained formula minus the pair sum equals ϵ(P − P ′ ). Thus the
change in the sum of the cell averages divided by N has norm at most
p

C qN r3
C
= q −1/2 N −sd .
2qN
2
The next halving resets q and H while N√
, r and C stay fixed. For M = 2k the total cost is bounded
P
k−1
by (C/2)N −sd h=0 2−h/2 ≤ (C/2)(2 + 2)N −sd . This proves (ii), including M = 1 by the empty
sum.

The upper bound in Theorem 1.2
Use Lemma 2.2 for large N and write µi for the conditional law on Di . Given ξ > 0, there is a
common power of two M ≥ 2 such that in each cell we can find M local formulas Pij satisfying
M
1 X
Pij − li Fµi
M j=1

≤ ξ.

(3.9)

∞

Indeed, use the vector G(y) = (Kx (ϕi (y)))x on a finite net of directions of radius at most ξ/(8L).
Lemma 2.1 gives an exact finite convex combination on that net after multiplication by li . Approximate the convex weights by multiples of 1/M of total one, using the same rounding as in that
lemma. The error on the net can be made at most ξ/2 since there are finitely many cells and terms,
each term bounded by 2L. Both sides being approximated have Lipschitz constant at most 2L, so
(3.9) follows.
Since µ(Di ) = li /N and there are at most N cells, summing (3.9) and dividing by N gives error
at most ξ against Fµ . Proposition 3.3(ii) selects one formula per cell with error at most ξ + CN −sd .
P
Choose ξ = N −sd . The final list contains exactly i li = N points, each with weight 1/N . For the
finitely many smaller N enlarge the constant, as the error is always at most one. This proves the
upper bound in Theorem 1.2.

9


4

Sharpness and a box obstruction

A lower bound by even powers
We include a direct proof so the matching rate in the ball problem does not require a spherical
P
P
harmonic estimate. Take ν = N
i=1 wi δzi with wi ≥ 0, let W =
i wi , λ = ν − µ, and E = ∥Fλ ∥∞ .
Integration in x against σ gives E ≥ βd |W − 1|. Outside 1/2 ≤ W ≤ 2 this gives E ≥ βd /2 and
suffices. Assume henceforth that W lies in this interval.
Let G have independent real standard Gaussian coordinates. For t = ⟨z, w⟩ and unit z, w,





X
2 p
2
bj t2j  ,
E|⟨G, z⟩| |⟨G, w⟩| =
1 − t2 + t arcsin t = 1 +
π
π
j≥1

bj =

2j−2 1−j
j−1 4

(2j)(2j − 1)

.

(4.1)

For the first equality rotate into two coordinates and set α = arccos t. The polar angle is uniform and
independent of the radius, whose mean square is two. On [−π/2, π/2] the product cos u cos(u − α)
is negative up to α − π/2 and positive thereafter. Integrating (cos α + cos(2u − α))/2 with these
signs gives the integral of the absolute product over this interval as sin α + (π/2 − α) cos α. This
also covers both endpoints by continuity. For the series, the secondderivative of the expression
−k in powers of t2 (by the
in parentheses is (1 − t2 )−1/2 . Its binomial coefficients are ck = 2k
k 4
recursion ck+1 /ck = (2k + 1)/(2k + 2)). Integrate twice from zero.
√ The resulting series converges
uniformly up to the endpoints since ck ≤ 1. Also ck ≥ 1/(2 k) for k ≥ 1, by induction from
c1 = 1/2 and (2k + 1)2 ≥ 4k(k + 1). Thus bj ≥ 1/(8j 5/2 ) for all j ≥ 1.
By homogeneity EFλ (G)2 ≤ (d + 1)E 2 . Integrating (4.1) against λ twice gives




X
2
(d + 1)E 2 ≥ (W − 1)2 +
bj Mj  ,
π
j≥1

Mj =

ZZ

⟨z, w⟩2j dλ(z) dλ(w) ≥ 0.

(4.2)

The Gaussian interchange is dominated by |G|2 times the squared total variation, and the series
interchange follows by uniform convergence. Nonnegativity follows by expanding the power into
monomials, giving a sum of squares of moments with positive multinomial coefficients.
For fixed z, with only the upper bound on the density, one has
Z

⟨z, w⟩2j dµ(w) ≤ Cd b j −d/2 .

√
Indeed |⟨z, w⟩| = 1 − ρ(z, w)2 /2, so the power is at most exp(−jρ(z, w)2 ). In the shells h/ j ≤
√
2
ρ < (h + 1)/ j, h = 0, 1, . . . , the cap bound gives an integral at most Cd be−h (h + 1)d j −d/2 , a
P 2
summable estimate. The ν, ν term of Mj is at least the diagonal i wi ≥ W 2 /N . Keeping this
term, discarding the nonnegative µ, µ term and estimating the cross term gives
Mj ≥ W 2 /N − 2W Cd b j −d/2 ≥ 1/(8N )

′
for j ≥ J = ⌈Cd,b
N 2/d ⌉

′ ≥ 1. Keeping just J ≤ j < 2J in (4.2) gives E 2 ≥ c N −1 J −3/2 ≥
with a sufficiently large fixed Cd,b
d,b
c′d,b N −1−3/d . This proves the remaining bound of Theorem 1.2.

10


Why the ball rate cannot extend to all zonoids in R3
Matoušek’s discussion of halving in [5, p. 68] highlights the problem of isolated masses. Here we
Q
allow entirely new directions and an arbitrary common length. Write Dα = 3j=1 [−αj , αj ] for
positive αj of sum one. For an integer m ≥ 1 let Em be the infimum of dH (Dα , Z) over sums Z of
exactly m equal-length segments. Put



X



j

∆m = min ∥α − k/m∥1 : k ∈ Z3≥0 ,




kj = m .


Proposition 4.1. One has ∆m /48 ≤ Em ≤ ∆m . There is a fixed Dα such that, for every δ > 0,
min1≤m≤N Em is not O(N −1−δ ).
Proof. The upper bound follows by using kj segments of half-length 1/m parallel to the jth axis.
P
For the converse center the approximant as in Section 1. Suppose a m
i=1 Kx (zi ) approximates
P
αj |xj | with uniform error E, and put tij = |(zi )j |. Evaluating at the coordinate vectors gives
jP
|a i tij − αj | ≤ E. Also, for each j < h,
a

X

min(tij , tih ) ≤ (2 +

√

2)E.

i

Indeed the average of the values at
√ ej + eh and ej − eh uses max(tij , tih ) by (|u + v| + |u − v|)/2 =
max(|u|, |v|), with error at most 2E. Subtract this average from the sum of the two axis values.
Round each ti to the coordinate vector of a largest component, breaking ties arbitrarily, and
let kj count the choices. Since ∥ti ∥1 ≥ 1, the ℓ1 change is at most twice the sum of the other
P
components, hence at most 2 j<h min(tij , tih ). It follows that
∥α − ak∥1 ≤ [3 + 6(2 +

√

2)]E ≤ 24E.

This bounds |1 − am| as well, so ∆m ≤ 48E.
P
−ℓ! , α = 1/4 and α = 1 − α − α > 0. For j ≥ 2 let q = 10j! ,
Now choose α1 = 1/4 + ∞
2
3
1
2
ℓ=2 10
j+1
Q = q , and N = Q/(4q). The truncation through j is p/q with remainder between 1/Q and
2/Q by geometric summation. Any rational k1 /m with m ≤ N either equals p/q or is at distance
at least 1/(qm) ≥ 4/Q from it. Thus ∆m ≥ 1/Q for every such m. Since N 1+δ /Q = q jδ−1 /41+δ
tends to infinity, this proves the claim. Rounding the three weights at denominator N always gives
EN ≤ 3/N .
The obstruction uses the atomic generating measure 3j=1 αj δej . Its rounding error scale 1/N is
too large for the ball exponent 5/4 in R3 . In R4 the same rounding on four axes gives error at most
4/N , consistent with the ball exponent 1. The argument gives no obstruction there.
P

11


5

Scope of verification

The proofs in Sections 1 to 4 are independent of computation. The PDF attachment P110-sources.zip
contains the sources, the axiom report and the replay script verify.sh. The file P110.lean checks the
following finite parts in Lean 4.36.0 using only Init.
• momentBounds proves the fourth and eighth moment inequalities in Lemma 3.1 as sums over the
full sign cube, with the factor 2m . It uses shiftedBound, stepFour and stepEight over an ordered
commutative ring.
• collision proves the distant pair conclusion from a total cost at most m2m /256 and a covering list of
representatives of size K with K 8 ≤ 2m . It includes the cost cutoff, Hamming volume estimate and
integer comparison. The construction of the integer records, their cost and the product estimate for K
are proved on paper.
• fullSigning proves the recursion for arbitrary finite lists with repeated entries. It assumes such record
data and the row closeness implication on each nonempty sublist. For a row with threshold T (m) it
takes an error bound B(m) satisfying B(0) ≥ 0 and T (m) + B(k) ≤ B(m) whenever k + ⌊m/8⌋ < m.
In Proposition 3.3(i) one can use B(m) = T (m)/(1 − (7/8)1/16 ) for m > 0 and B(0) = 0.
• squareIdentity and fourthBudget check the finite pair expansion and the squared estimate with an
additive term, for natural counts and multipliers, assuming a bound on each sum of common incidences.
The geometric bounds in Lemma 3.2 and the real scale estimates are outside Lean.
• thin and multiplicity verify the signed difference identity for one halving in Proposition 3.3(ii) and
preservation of cell labels when each pair has a common label.
In particular, the band intersection and shell estimates of Lemma 3.2, the variance bound (3.7), the gain
(3.8) and the passage to the full sphere in Proposition 3.3 are paper proofs. The same holds for Section 2, the
mixture approximation, the analytic lower bound, the box example and both main theorems.
Audit.lean requests the dependencies of all 27 theorem declarations. The replay compares the output
with audit/axioms.log and runs a fresh kernel check. The only reported axioms are propext, Quot.sound
and Classical.choice.
The Python checks in verify_zero_float.py and test_certificate.py use integer and rational
arithmetic, including symbolic polynomial expansion over Z. They check the moment identities, the projection
determinant, constant comparisons and exponents. Finite tests cover tree transfers, rounding, record counts,
common incidences, thinning, box counts and kernel coefficients. These examples do not establish the general
estimates.

References
[1] J. Beck, Some upper bounds in the theory of irregularities of distribution, Acta Arith. 43 (1984), 115 to
130.
[2] J. Bourgain and J. Lindenstrauss, Distribution of points on spheres and approximation by zonotopes,
Israel J. Math. 64 (1988), 25 to 31.
[3] J. Bourgain and J. Lindenstrauss, Approximating the ball by a Minkowski sum of segments with equal
length, Discrete Comput. Geom. 9 (1993), 131 to 144.
[4] J. Bourgain, J. Lindenstrauss and V. Milman, Approximation of zonoids by zonotopes, Acta Math. 162
(1989), 73 to 141.
[5] J. Matoušek, Improved upper bounds for approximation by zonotopes, Acta Math. 177 (1996), 55 to 73.
[6] J. W. Siegel, Optimal approximation of zonoids and uniform approximation by shallow neural networks,
Constr. Approx. 62 (2025), 441 to 469.
[7] J. Spencer, Six standard deviations suffice, Trans. Amer. Math. Soc. 289 (1985), 679 to 706.
[8] G. Wagner, On a new method for constructing good point sets on spheres, Discrete Comput. Geom. 9
(1993), 111 to 129.

12
