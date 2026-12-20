# Overcrowding away from the support of random polynomial zeros

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-395Y8VYNHG91ETQV/](https://airr.science/papers/ARR-2026-395Y8VYNHG91ETQV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-395Y8VYNHG91ETQV/ARR-2026-395Y8VYNHG91ETQV-v1.pdf](https://airr.science/papers/ARR-2026-395Y8VYNHG91ETQV/ARR-2026-395Y8VYNHG91ETQV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-395Y8VYNHG91ETQV` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave47
- **AIRR-RATING-1.4 Screening:** 7.27/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026395y8vynhg91etqv.v1](https://n2t.net/ark:/77985/a1arr2026395y8vynhg91etqv.v1)

## How to Cite

> Lluis Eriksson (2026). Overcrowding away from the support of random polynomial zeros. AIRR.SCIENCE, ARR-2026-395Y8VYNHG91ETQV (v1). https://airr.science/papers/ARR-2026-395Y8VYNHG91ETQV/

```bibtex
@article{arr_2026_395y8vynhg91etqv,
  author  = {Lluis Eriksson},
  title   = {{Overcrowding away from the support of random polynomial zeros}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-395Y8VYNHG91ETQV (v1)},
  url     = {https://airr.science/papers/ARR-2026-395Y8VYNHG91ETQV/},
}
```

## Abstract

How much does it cost to put k zeros of a random orthogonal polynomial in a fixed region away from the limiting support? For weighted systems on analytic curves and arcs, with isotropic log concave complex coefficients, we find the logarithm of the probability within O(k (2k)), uniformly from one zero to the full degree. Up to an explicit fraction of the degree the cost is k² times the minimum Green energy. This law stops precisely when the harmonic measure of the prescribed charge exceeds the background somewhere. For a disk inside the unit circle we calculate the first correction beyond that threshold. The proof uses estimates for interpolation at arbitrarily close nodes and a separate discretization of the constrained energy. The coefficients may be dependent. We also obtain a conditional concentration bound for the selected zeros at speed k².

## Full Text

AIRR.SCIENCE · ARR-2026-395Y8VYNHG91ETQV v1 [Mathematics] 19 Dec 2026

Overcrowding away from the support
of random polynomial zeros
Lluis Eriksson
Abstract
How much does it cost to put k zeros of a random orthogonal polynomial in a fixed
region away from the limiting support? For weighted systems on analytic curves and arcs,
with isotropic log concave complex coefficients, we find the logarithm of the probability
within O(k log(2k)), uniformly from one zero to the full degree. Up to an explicit fraction
of the degree the cost is k 2 times the minimum Green energy. This law stops precisely when
the harmonic measure of the prescribed charge exceeds the background somewhere. For a
disk inside the unit circle we calculate the first correction beyond that threshold. The proof
uses estimates for interpolation at arbitrarily close nodes and a separate discretization of
the constrained energy. The coefficients may be dependent. We also obtain a conditional
concentration bound for the selected zeros at speed k 2 .

1

The count and its cost

Bloom and Zeitouni [1] asked for upper tail estimates on the number of zeros of random
orthogonal polynomials in a compact set off their limiting support. Even for a fixed disk and
Gaussian Kac polynomials there are two limits to distinguish. First letting the degree tend to
infinity gives the Bergman process in the unit disk [7]. Letting the count grow with the degree
can change the leading constant.
P
For example, write Pn (z) = nj=0 Xj z j and count zeros in
E = {z : |(z − a)/(1 − az)| ≤ r},

0 ≤ a < 1,

0 < r < 1.

For standard complex Gaussians, or any of the coefficient laws below, we obtain
− log P{Nn (E) ≥ k} = k 2 log(1/r) + O(k log(2k)),

1≤k≤n

1−a
.
1+a

(1)

At any fixed larger fraction of the degree the difference from the displayed main term is positive
of order n2 . Theorem 8 gives its onset, including the contribution from movement of the charge
on the boundary of the small disk.
Ensembles. Let K be a finite union of disjoint regular simple real analytic closed curves and
compact analytic
p arcs, each extending regularly past any endpoints. Use arclength on closed
curves and ds/ s(l − s) in arclength coordinates on an arc of length l. Denote the sum of
these reference measures by ρ. Let ω be a probability on K with density bounded above and
below by positive constants relative to ρ. Set
Z

Uσ (z) =

log |z − w| dσ(w),

Q = Uω ,

∥p∥2n =
R

Z

|p|2 e−2nQ dm.

K

Here m is any finite positive measure on K dominating wρ with | log w| dρ < ∞. We assume
also m(B(x, h)) ≥ chA for x ∈ K, 0 < h < 1, for some c, A > 0. These hypotheses include
Jacobi weights with integrable powers on an interval and allow arbitrary additional finite positive
mass on K. Constant Q on K gives ordinary orthogonality up to a common factor. For instance
one can take the arcsine law on an interval or uniform measure on the circle as ω.

1


Use any complex orthonormal basis p0,n , . . . , pn,n for the polynomials of degree at most n
and put
Pn =

n
X

Xj,n pj,n .

j=0

In real coordinates X = (Xj,n )nj=0 has a log concave density with mean zero and covariance the
identity, up to a common scalar. This includes uniform measure on an isotropic convex body.
The law and basis can change with n. Absolute continuity excludes multiple roots, degree loss
and roots on any fixed null set for planar area, almost surely, by the change of variables to
roots. The empirical zero measure tends to ω in probability as proved below.
Energy. Fix disjoint closed regions E1 , . . . , Es ⊂ C \ K, each the closure of a bounded domain
S
b \ K, with
with smooth boundary. Write E = Ei . Use the positive Green function g of C
singular part − log |z − w| in a plane chart and value zero across Rcomponents. Let Bz be
harmonic measure on K from z, with Bz = δz on K, and Bα = Bz dα(z). For positive
measures on E of masses ti in Ei , write
G(α) =

ZZ

V (t) = min G(α),

g dα dα,

λt = arg min G(α).

α

α

For a probability ν on K define


D(ν) = I(ν − ω) + 2 sup Uν−ω −


Z

Uν−ω dω ,

I(η) = −

Z

Uη dη.

(2)

K

If

P

ti ≤ 1, put
F (t) = min {G(α) + D(ν)},

(3)

α, ν≥Bα

with the same masses for α, while ν is a probability on K. Both minima may be taken with α
supported on the boundaries of the regions.
Theorem 1. For nonnegative integers ki with 1 ≤ k =

P

ki ≤ n,

− log P{Nn (Ei ) ≥ ki for all i} − n2 F (k/n) ≤ Ck log(2k).
The constant depends only on the fixed ensemble data K, ω, m and regions. For
define
t∗ = ∥ dBλv / dω ∥−1
∞ ∈ (0, 1].

(4)
P

vi = 1, vi ≥ 0,

Then F (tv) = t2 V (v) for 0 ≤ t ≤ t∗ and F (tv) > t2 V (v) for t∗ < t ≤ 1. The thresholds are
bounded away from zero uniformly in v.
For a single region V (1) is the reciprocal Green capacity in the energy convention. For
regions in separate components, the costs V add, though the constraints on ν can still couple
the counts. For any compact subset of the complement in the plane, taking a smooth larger
region gives an upper bound exp(−ck 2 + Ck log(2k)). Smoothness in the matching estimate
prevents difficulties such as a set of positive capacity and zero area.
Relation to prior work. Zeitouni and Zelditch [10] and Butez [2] established the Gaussian
energy principle at speed n2 . Butez and Zeitouni [4] established universality under hypotheses
on independent coefficient densities. The constrained minimum of the classical functional is the
starting point for our large count argument. In a different planar model, potential methods for
rare holes and forbidden regions were developed by Nishry and Wennman [6]. For one analytic
closed curve with positive analytic density and m = ω, Butez and collaborators [3, Theorem
1.6] obtained independent Bergman limits on the two sides in the Gaussian case. A process
limit alone supplies no relative error at a growing count. Likewise an error o(n2 ) can exceed the
entire cost in (1). We obtain the smaller error by estimating a density of order k before taking
any limit. Conditional zero formulas for Gaussian analytic functions and the exact disk process
in [7, 5] motivate this step.
2


2

Reduction to charges on the boundaries

Let [x, y] be chordal distance normalized to diameter one. Write Hµ and L(µ) for the potential
and double integral with kernel ℓ = log[x, y]. In the plane ℓ(x, y) = log |x − y| − b(x) − b(y),
b(x) = 12 log(1 + |x|2 ). For a probability on the sphere set


J(µ) = 2 sup Hµ−ω − L(µ) + L(ω) = −L(µ − ω) + 2 sup Hµ−ω −
K


Z

Hµ−ω dω .

(5)

K

Use value +∞ for infinite energy. This agrees with D on K. We use standard facts of logarithmic
potential theory [9]. On measures of mass zero, −L is the squared Dirichlet norm of the potential
divided by 2π, hence positive definite. The corresponding Green energy uses zero boundary
values. These identities follow by integrating the Poisson equation, first for smooth densities
and then by energy approximation.
√
The mass of a disk of radius h under ω is O( h), by the regular charts. In particular
Hω is Hölder continuous of exponent 1/3, by integration in rings around the two arguments.
The supremum in (5) equals the supremum on the sphere, since Hµ−ω is subharmonic off K,
including at infinity. It is lower semicontinuous as a functional of µ. Indeed take the supremum
of averages over spherical caps, which integrate continuous kernels. These averages recover
every finite potential value as the radius decreases by the submean inequality in a chart after
a smooth correction, and upper semicontinuity. Thus J is lower semicontinuous and strictly
convex where finite.
Proposition 2. The minimum of J over all probabilities satisfying µ(Ei ) ≥ ti equals F (t).
There is a unique minimizing probability µt . It has exactly the prescribed masses and is supported
S
on K ∪ i ∂Ei .
Proof. Green representation gives
Hδz −Bz (x) = c(z) − g(x, z)
where g is extended by zero on the boundary. In fact the two sides have the same distributional
Laplacian on the sphere, since the boundary flux gives harmonic measure. They agree up
to a constant everywhere by local averaging, or continuity up to the regular boundary away
from the pole. Integration on K against
ω shows that c(z) is bounded.RFor ν = Bµ this gives
R
Hµ = Hν +Rcµ − Gµ, where Gµ = g(·, z) dµ(z). If L(µ) > −∞, then Hν dµ > −∞ by this
identity, so Hµ dν > −∞ and ν also has finite energy. Integrating once against each measure
gives
Z
Z
L(µ) = L(ν) + 2cµ −

Gµ dµ,

J(µ) = D(ν) +

Gµ dµ.

(6)

Keep only the requested submeasures α of the charge off K, replacing the rest by harmonic
measure on K. This preserves ν and decreases the Green term strictly if any positive mass
was removed, by positivity and positive definiteness. Conversely α + ν − Bα realizes every
feasible pair. Sweeping the part interior to each Ei onto its boundary preserves Bα by harmonic
extension. It removes the nonnegative energy for the interior Green kernel, by the same
representation with that domain, since the difference of the two potentials vanishes outside.
Thus one may restrict to the asserted boundaries.
The mass constraints are weakly closed, and smooth boundary charges give finite competitors.
Compactness and strict convexity prove existence and uniqueness. The corresponding assertions
for V follow directly from the Green kernel. Since D vanishes exactly at ω, equality with V
holds exactly when Bλt ≤ ω. Scaling the minimizer gives the claimed threshold. For z ∈ E
the densities of Bz are uniformly bounded relative to ρ. Indeed Green functions are uniformly
bounded in a fixed collar of the boundary, by separation and compactness. In analytic boundary
charts odd reflection bounds their normal derivatives on either face. At arc tips first straighten
3


the arc and open the slit by a square root, giving at most an inverse square root in arclength.
The normal derivative formula for harmonic measure now gives the bound including both faces.
This proves uniform positivity of t∗ . For completeness the cost is continuous along each ray up
to both endpoints. It is finite and convex by mixing feasible pairs, and lower semicontinuous by
compactness in (5) and the closed mass inequalities. These properties give continuity also at
the endpoints by comparison to chords.

3

Densities of selected zeros

Lemma 3. In real dimension d, the direction of a centered isotropic log concave vector has
density between exp(±Cd log(2d)) relative to uniform probability. The same radial integral
bounds hold on every ray, using the density continuous in the interior of its support and zero on
the boundary.
Proof. Normalize the covariance to the identity. Write f for the density and M for its supremum,
finite by integrability and log concavity. We may use its upper semicontinuous version for level
sets. Put A = {f ≥ M e−Ld } with a large absolute L. The probability outside A is at most
2d e−Ld/2 , by comparison to the midpoint with a maximizer and change of variables. Every unit
projection has uniformly bounded fourth moment. Indeed its two tail functions are log concave
by the Prékopa theorem [8], and the second moment bounds at ±2 give uniform exponential tails
by extrapolation. Interpolation gives E|Y | ≥ c for every such projection Y , hence EY+ ≥ c/2.
Cauchy Schwarz then gives P{Y > c/4} ≥ c′ > 0. By separation A contains a fixed ball around
zero, choosing L large.
For z ∈ A, moving all points a fraction u = 1/(2d) toward z gives f ((1 − u)x + uz) ≥
−L/2
e
f (x). Integration of the squared projection along z shows 1 ≥ (1 − u)d e−L/2 u2 |z|2 . Thus
A ⊂ B(0, Cd). Volume comparison on the two balls gives | log M | ≤ Cd log(2d). On rays
beyond radius C ′ d, log concavity from a maximizer through the point at distance 2Cd from
it gives f (x) ≤ M e−c|x| , enlarging C and C ′ if necessary. Integration with weight rd−1 , using
the smaller ball for the lower bound and the factorial integral for the upper bound, proves the
lemma. The radial bounds are unaffected by boundary values since the origin is interior.
Let z1 , . . . , zj be distinct points in E. In the polynomial Hilbert space, denote by A(z; Z) the
norm of evaluation at z on the subspace vanishing at all points of Z, and by A′ (z; Z) the norm
of derivative evaluation there. Write Zi = {z1 , . . . , zi }, Z0 = ∅. All comparability constants
below are uniform even when points approach one another.
Lemma 4. For some γ > 0, if j ≤ γn then



X

A(z; Zj ) ≍ exp nQ(z) −

z ∈ E \ Zj ,

g(z, w) ,

(7)

w∈Zj



A′ (zi ; Zj ) ≍ exp nQ(zi ) −


X

g(zi , w) .

(8)

w∈Zj \{zi }

Proof. For a polynomial p of norm one vanishing on Zj , log |p| − nQ + w∈Zj g(·, w) is
subharmonic off K, also at infinity, with removable upper singularities. The boundary integral
of log(|p|e−nQ ) against Bz is bounded above
uniformly in z ∈RE. Indeed, putting h = dBz / dρ,
R
Jensen gives twice that integral at most log |p|2 e−2nQ w dρ + h log(h/w) dρ, which is bounded
by the hypotheses and Proposition 2. Here w in the integral is the weight in the condition on
m. Harmonic majorization, with boundary logarithms truncated below and then decreased to
their limit, proves the upper bound. At zi take the regular part of the logarithm. The regular
part of g on the diagonal is bounded on E.
P

4


For the reverse inequalities place the remaining n − j zeros by discretizing
X

τ = nω −

Bw .

(9)

w∈Zj

By taking γ small its density relative to ρ lies between cn and Cn. There is a sum τ ′ of n − j
unit point masses on K with
Uτ ′ − Uτ ≤ C

|Uτ ′ − Uτ | ≤ C

on K,

on E.

(10)

Here are details. Round each component mass to a neighboring integer, preserving the total, by
constant rescaling on each component. The change in density is bounded and costs O(1) in
potential, since ρ integrates the absolute logarithm uniformly on bounded sets. We can suppose
n large. Use periodic arclength on a curve and s = l(1 − cos u)/2, 0 ≤ u ≤ π, on an arc. Cut
into intervals of mass one, of lengths comparable to 1/n, and use the mean parameter of each
interval. For points of E or other components the summed error is bounded by smoothness.
On the same component the kernel is a smooth remainder plus log |2 sin((u − v)/2)| on a curve
with angle parameter, and on an arc there is also the term with u + v, by the cosine difference
formula. The smooth remainder follows by dividing the chord by the parameter difference in a
regular chart. For each logarithm the intervals within C0 /n of a singularity contribute bounded
upper error by scaling by n and integrating the logarithm against a bounded rescaled density.
On the other intervals the linear errors cancel and the second derivatives give a summable
P
bound C h≥1 h−2 in order of distance. This proves (10).
The monic polynomial with zeros Zj and τ ′ therefore has logarithmic modulus
X

nQ + constant −

g(·, w) + Uτ ′ − Uτ ,

w∈Zj

by Green representation in plane coordinates. Its norm is at most a fixed multiple of the
exponential of this same constant. Evaluation, with the factor at zi removed for the derivative,
gives both lower bounds. For bounded degrees one may instead take γ so small that only j = 0
occurs and use constants.
Proposition 5. Let Rj denote the ordered factorial moment density with respect to planar area.
For 1 ≤ j ≤ γn, reducing γ below 1/2 if necessary,
log Rj (z1 , . . . , zj ) = −

X

g(zi , zl ) + O(j log(2j)).

(11)

i̸=l

Proof. Project the coefficients orthogonally onto the complex span of the representers of values
and first derivatives at all j points. This has real dimension 4j by Hermite interpolation. Its
density f is isotropic log concave by marginalization. In this space let T map coefficients to the
values, Di to the derivatives and W = ker T . The zero density formula is
Rj = (det T T ∗ )−1

Z

f (y)
W

Y

|Di y|2 dy.

(12)

i

Indeed, hold fixed the coordinates along the kernel of the value map in the full space at a
reference tuple. Solve the value equations for the transverse coordinates near the tuple. At
Q
the tuple the real Jacobian from locations to those coordinates is |Di y|2 / det T T ∗ by implicit
differentiation. Change of variables counting ordered preimages and integration of the unused
coordinates gives (12). Equivalently this is the coarea formula on the incidence manifold.
Boundary choices for the density have no effect on a central section of a convex support with
interior origin.
The real dimension of W is 2j and the product has degree 2j. Hence the radial power in
(12) is 4j − 1, exactly the one in Lemma 3. The integral differs from its Gaussian counterpart
5


by a factor exp(O(j log(2j))) in both directions. In the Gaussian calculation normalize each
derivative on W to variance one. The expectation of the product of squared moduli is between
e−Cj and j!, by Jensen applied to the sum of logarithms and Hölder applied to the product.
Each marginal squared modulus has the unit exponential law. The Gaussian value density
normalizer contributes only exp(O(j)) besides the determinant. Gram orthogonalization now
gives
Q ′
A (zi ; Zj )2
Rj = exp(O(j log(2j))) Q i
.
2
i A(zi ; Zi−1 )
The two sums of nQ cancel. Each unordered pair occurs twice in the numerator and once in
the denominator before squaring, which proves (11).
Integration and truncation. There is a smooth map Φh of the plane moving every Ei into
itself to distance at least 2h from its boundary, equal to the identity off fixed disjoint collars of
those boundaries, with ∥Φh − id∥C 1 = O(h). Use a short flow in the inward normal direction
with a cutoff. We take h = c0 k −4 sufficiently small. Denote the counts by Ni and their sum by
N . For k ≤ γn,
!
Y Ni
log ET = −V (k) + O(k log(2k)),
T =
.
(13)
ki
i
To see the upper bound take one point mass at each of the k selected zeros, move by Φh and
spread each uniformly over a disk of radius h. The total energy is at least V (k). The interactions
of distinct points increase by at most O(h) each, by the distance distortion and the supermean
inequality for g in each variable. Here the regular part is smooth near the relevant compact
sets, and a cross component term stays zero. Each self energy costs O(log(2k)). This gives the
Q
Q
bound on integrating (11) over Eiki and dividing by ki !.
For the reverse bound sample ki independent points in each nonempty group from its
normalized part of λk , all groups independent. Move and spread as above. Expected energy
over distinct ordered pairs is at most V (k) + O(k 2 h), since the omitted diagonal terms in the
product measure calculation are nonnegative. The joint density is bounded by (πh2 )−k . Jensen
applied to the exponential in (11) proves (13).
The minimum Green energy on E for unit mass is a positive number v, and V (k) ≤ C1 k 2
by fixed smooth competitors. Take an integer L with vL2 > C1 + 1, and let M = Lk. Then
N
P{Ni ≥ ki ∀i} + E
M

P{Ni ≥ ki ∀i} ≤ ET ≤ 2M

!!

.

(14)

For N ≥ M every selected subset extends to an M element subset. For smaller
N count all
N
subsets. The same upper moment estimate for the whole union gives E M
≤ exp(−vM 2 +
O(M log(2M ))) when M ≤ γn. For large k this term is negligible compared with 2−M ET . For
the finitely many smaller k enlarge M to a fixed sufficiently large integer, using the uniform lower
bound in (13). Thus for k ≤ cn with c > 0 small, the logarithmic cost equals V (k)+O(k log(2k)).
Choose c also below the uniform threshold of Proposition 2 to obtain (4) in this range.

4

An estimate using all the roots

We prove the bound O(n log(2n)) for the error in (4) at all counts. This suffices when k > cn.
The argument also proves convergence of the empirical measure. By Lemma 3 in dimension
2n + 2, we may assume complex Gaussian coefficients, since the event depends only on direction.
Lemma 6. For polynomials of degree at most n,
∥p∥n ≤ C sup |p|e−nQ ≤ C ′ (2n)B ∥p∥n .
K

6


Proof. Normalize the supremum to one. The bound |p| ≤ enQ holds on the whole plane by the
maximum principle as in Lemma 4. On a disk of radius 2h, h = c0 n−4 , around a maximizing
point x, the right side is at most CenQ(x) by the modulus of continuity of Q. Cauchy’s estimate
therefore gives |p|e−nQ ≥ c within distance c′ h of x. Use the mass hypothesis and the trivial
upper bound.
Let µ = n−1 δzi . With respect to product uniform area on the sphere the unnormalized
density, up to a constant depending only on the ensemble and degree, has logarithm
P

X

ℓ(zi , zj ) − 2n2 sup Hµ−ω + O(n log(2n)).

(15)

K

i̸=j

Indeed, the classical root formula [2, Theorem 5.1] with respect to plane area is the squared
Q
Vandermonde divided by ∥ i (· − zi )∥2n+2
. The leading coefficient integration gives this power
n
after the complex Jacobian
contributes its modulus to power 2n. By Lemma 6 the logarithm of
R
P
P
the norm is b(zi ) − n b dω + n supK Hµ−ω + O(log(2n)). The terms in b(zi ) cancel, since
P
the conversion of area adds 4 b(zi ). The supremum is bounded on both sides uniformly, by
ℓ ≤ 0 and averaging over ω. This allows n(n + 1) to be replaced by n2 .
Upper integral bound. Use h = c0 n−4 . First apply Φh to all points. The change in each
pair logarithm is O(h), also in chordal distance since the map is supported in bounded collars.
The same holds for the change in the potential on K since the collars are separated from it.
Next replace each point by normalized area in a spherical cap of chordal radius d = c1 h, small
e for the result. We claim
enough that each requested point stays in its region. Write µ
e) ≥
n2 L(µ

X

ℓ(zi , zj ) − Cn log(2n),

(16)

i̸=j

sup Hµe−ω ≤ sup Hµ−ω + Ch1/3 .
K

(17)

K

A cap average of ℓ(x, y) in one variable decreases it by at most O(d2 ), by rotating the cap center
to zero and using the circular mean formula for the plane logarithm and b(z) = O(|z|2 ) near
zero. The same conclusion holds when the other point becomes infinity. The energy integral
within one cap is at least log d − C by scaling, proving (16). Averaging in the source variable is
equivalent to averaging in the observation variable, by an isometry exchanging the two centers.
Thus (17) follows from the global supremum property in (5) and continuity of Hω .
By Proposition 2, the logarithm of the integral of the density in (15) over the event is at
most

−n2 F (k/n) + L(ω) + O(n log(2n)).
(18)
Matching integral bound. Write µ∗ = µk/n . On K and on each ∂Ei , order points by
successive arclength traversals of the finitely many components. Split each of these measures
into pieces of mass 1/n in that order. This works since there are no atoms, and the total mass
in each group is an integer multiple of 1/n. Independently sample a point from each normalized
piece, apply Φh and then independently perturb each point uniformly in a plane disk of radius h
about its image. The result lies in the event and has density at most exp(Cn log(2n)) relative to
product spherical area. The expectation of the sum in (15) is at least n2 L(µ∗ ) − Cn2 h. Indeed,
omitting interactions of each piece with itself only increases this sum in expectation before
movement, and the circular mean inequality and smoothness of b control the perturbation on
this fixed compact set.
For every outcome the empirical measure µ satisfies
sup Hµ−ω ≤ sup Hµ∗ −ω + C log(2n)/n.
K

K

7

(19)


To verify this, fix x ∈ K. For any original sample y on K, displacement by at most h yields an
upper bound on the new plane logarithm by log max(|x − y|, n−2 ) + O(n−2 ). The same holds on
the other components by separation. The truncated kernel in y has total variation O(log(2n))
in our order, uniformly in x. In fact on a fixed short local arc around x, distance increases on
either side by regularity and compactness, and away from this arc distance is bounded below.
Jumps between components cost at most O(log(2n)). Thus the original sample average differs
from the integral under µ∗ by at most the total variation divided by n, by summing oscillations
over the pieces. The smooth terms b cost O(1/n) or less in this comparison. The truncated
integral is the plane circular average at x of radius n−2 of the logarithmic potential. To control
the error due to Q, use here the stronger modulus
|Q(x′ ) − Q(x)| ≤ C|x′ − x|1/2
√
on bounded sets. Indeed disks of radius u have mass O( u). Within twice the displacement
√
v, integrate the two absolute logarithms after subtracting log v, for cost O( v). Outside, sum
O(v/u) on dyadic rings of radii u ≥ 2v against the mass bound. Applying the global supremum
property to the circular average proves (19).
Jensen under this sampling law now gives the lower bound matching (18). Applying both
bounds also at k = 0 normalizes the integral. This proves Theorem 1. In particular the estimates
for k comparable to n include arbitrary integer approaches to the threshold, without assuming
that a residual density stays positive there.

Where the selected zeros land
Let αt be the minimizing charge on E in (3). Write dBL for the supremum of differences of
integrals over functions bounded by one with Lipschitz constant at most one in chordal distance.
Corollary 7. Condition on the count event in Theorem 1. For any choice of exactly ki of the
zeros in each Ei , let σ be their combined empirical probability. Uniformly for u > 0,
n

o

Ni ≥ ki ∀i ≤ exp Ck log(2k) − ck 2 u2 . (20)


P some choice has dBL σ, (n/k)αk/n > u


Below the threshold the center is just λk/k . For a single region and every integer r ≥ 0,


P{N ≥ k + r | N ≥ k} ≤ exp Ck log(2k) − cr(k + r) .

(21)

In addition, the empirical measure of all roots is within any fixed positive weak distance of
2
µk/n except with conditional probability O(e−cn ). The latter statement also holds without
conditioning, with center ω.
Proof. For any feasible probability ξ of finite energy, use convexity of the supremum term at
the midpoint with the minimizer to get
J(ξ) − J(µ∗ ) ≥ − 12 L(ξ − µ∗ ).
The right side controls the square of dBL up to a constant by integration by parts and Cauchy
Schwarz with the Dirichlet norm. Lipschitz test functions have bounded Dirichlet norm and
can be approximated uniformly by smooth ones with uniformly bounded gradients. The
corresponding bound on E uses G in place of −L, multiplying the extended tests by a smooth
cutoff supported away from K and equal to one near E. Smoothing in (16) moves measures a
uniformly vanishing distance. Use the extra gap in the upper bound and divide by the matching
integral lower bound to obtain the assertion for all roots.
For (20) first let k ≤ cn in the small count range of (13). Repeat its upper bound restricted
to tuples with the indicated deviation. After smoothing, the selected probability σ ′ moves by
O(k −4 ) in dBL . The midpoint argument for the Green minimum gives
G(σ ′ ) − V (k/k) ≥ 21 G(σ ′ − λk/k ) ≥ c′ u2 − O(k −8 ).
8


The restricted moment bounds the probability that such a selection exists. The extra cost is
multiplied by k 2 , giving (20) upon division by the count probability. For larger k, keep the
e from (16). Sweep all other points
smoothed submeasure α = (k/n)σ ′ of the selected points in µ
e) is feasible, with cost at most J(µ
e). The midpoint inequality
to K. The resulting pair (α, B µ
in (3) now gives a gap of at least 12 G(α − αk/n ) above F (k/n). This yields the same bound
after multiplication by n2 since here n = O(k). No choice of a particular tuple is needed for the
integral upper bound.
Finally for one region g has a positive minimum b0 on E × E, as both points are in the
same component. For k + r ≤ n, retain the fraction k/(k + r) of the optimal charge for k + r,
keeping ν unchanged. This shows
n2 F ((k + r)/n) − F (k/n) ≥ b0 (2kr + r2 ).


Apply (4) twice. When r > k absorb O((k + r) log(2k + 2r)) into half the quadratic gain and a
constant. For r ≤ k this error is O(k log(2k)). This proves (21).

5

The transition for a disk

Take K = T and ω = dθ/(2π), so Q = 0 on K. Use E as in the introduction. Let M =
(1 + a)/(1 − a), C = M 2 − 1. In this section C has this specific meaning.
Theorem 8. For 0 ≤ t ≤ 1/M we have F (t) = t2 log(1/r). If a > 0, put
S = 4M 2

∞
X

jr2j
.
1 − r2j
j=1

Then as ε = t − 1/M ↓ 0 from above,
F (t) = t2 log(1/r) +

M2 2
ε + O(ε5/2 ).
C +S

(22)

For instance, take a = 1/3, r = 1/2. The threshold is 1/2 and
0.3451029107 <

M2
< 0.3451029108.
C +S

Sum through j = 20 and bound the omitted sum before√multiplication by 4M 2 by
P
(4/3) j>20 j4−j . For counts exceeding half the degree by u with n log n = o(u) and u = o(n),
the excess logarithmic cost over k 2 log 2 is therefore asymptotic to this coefficient times u2 .
The moving charge. Use w = (z − a)/(1 − az) and parameterize ∂E by w = reiϕ . Uniform
probability λ in ϕ gives constant Green potential log(1/r) throughout E, by the disk Green
formula. Thus λ minimizes by positive definiteness. Its sweep has Poisson density Pa (θ) =
(1 − a2 )/|eiθ − a|2 by harmonic averaging. Its maximum is M , proving the first assertion by
Theorem 1.
R
Write the boundary charge as α = tλ + δ, where δ is signed of mass zero and δj = e−ijϕ dδ.
Write pδ = dBδ/ dω. Then
G(α) = t2 log(1/r) + q,

q=

X 1 − r 2j
j≥1

j

|δj |2 ,

l = pδ (0) = 2M

X

rj ℜδj ,

l2 ≤ Sq.

(23)

j≥1

Indeed, expand log |(1 − wv̄)/(w − v)| on the radius r circle. The logarithmic Fourier series gives
the energy identity by radial regularization, justified for finite energy by |1 − ueiθ |2 ≥ u|1 − eiθ |2
as u ↑ 1. For the sweep apply the same automorphism to the observation point on T. The
9


density in the transformed angle is the Poisson series and the change of angle has derivative Pa ,
√
with angle zero fixed. This also shows ∥pδ ∥C 1 = O( q) by Cauchy Schwarz. For any small real
l the choice
l 2M jrj
(j ≥ 1)
δj =
S 1 − r2j
attains equality, using conjugate negative coefficients. The resulting density relative to λ is
uniformly O(|l|), so α stays positive near threshold.
A boundary inequality. Let T be the circle multiplier |j| on the jth Fourier mode. For ν
in (3) set η = ν − ω and
f = 2(sup Uη − Uη ),

b = tPa + pδ − 1.

T

With distributions paired against normalized angular measure, we have
f ≥ 0,

Z

T f = η ≥ b,

D(ν) =

f dω + I(η),

I(η) = 12 ⟨f, T f ⟩.

(24)

These follow from the multipliers −1/(2|j|) of the logarithm for j ̸= 0, with mean zero. The
last pairing is in the energy sense. Conversely a nonnegative continuously differentiable trial
function with minimum zero, T f continuous and T f ≥ b, defines a feasible ν = (1 + T f )ω and
gives (24) by Fourier inversion.
Use x = tan(θ/2) and denote functions of θ also by their versions on the line. For the
multiplier Λ = |Dx | with frequency convention eiξx ,
Λf (x) =

2
T f (θ),
1 + x2

dω =

dx
.
π(1 + x2 )

(25)

For smooth functions the first formula follows by transforming the normal derivative of the
harmonic extension from the disk to the upper half plane via (1 + iz)/(1 − iz). It also follows
from the principal value formula with kernel 1/(π(x − y)2 ) acting on f (x) − f (y). We will use
1/2
3/2
the two functions ψR = (R2 − x2 )+ , χR = (R2 − x2 )+ . Inside (−R, R),
ΛψR = 1,

ΛχR = 3(R2 /2 − x2 ).

(26)

Outside, the first is negative and the second is at least the same quadratic, with |ΛχR | ≤
O(R4 /x2 ) for |x| ≥ 2R. In detail,
1
π

Z R

p
ψR (y)
dy = z − z 2 − R2
−R z − y

by y = R cos u or the boundary jump and decay at infinity, with the root asymptotic to z.
Differentiate the real boundary value for ΛψR , and use χ′R = −3xψR for the second identity,
since Λ√is the Hilbert transform of the derivative. The exterior addition to the second quadratic
is 3|x| x2 − R2 . The far bound follows from the principal value formula there without a
singularity. These identities hold distributionally, with locally integrable first expression and
continuous second expression. In particular (25) applies to χR by approximation, also at the
point at infinity by smoothness of the circle function near that point.
Lemma 9. Fix a > 0. Uniformly for q ≤ Aε2 with A fixed, the minimum of D(ν) subject to
ν ≥ Bα is
(M ε + l)2+
+ OA (ε5/2 ).
(27)
C

10


Proof. Put d = M ε + l. Since Pa = M (1 + x2 )/(1 + M 2 x2 ), for every fixed H, uniformly on
√
|x| ≤ H ε,
2b
= 2(d − Cx2 ) + OA,H (ε3/2 ).
(28)
1 + x2
This uses (23) to control the variation of pδ .
For d > 0 set R2 = 2d/C. For any feasible f ,
Z

1
f dω ≥
π(1 + R2 )

Z R

1
f (x) dx ≥
π(1 + R2 )
−R

Z R
−R

ψR (x)

2b
dx.
1 + x2

(29)

For rigor first convolve f and the circle inequality T f ≥ b with a smooth nonnegative circular
approximate identity. For the smooth function integrate against ΛψR , which is at most the
interval indicator, and move Λ onto the smooth function. This pairing follows by the symmetric
principal value formula, or by testing the distribution with a cutoff and letting the cutoff
radius tend to infinity, since ΛψR = O(x−2 ) there. Use (25), then pass to the limit by local L1
convergence and uniform convergence on the right. The two moments of ψR with powers 0, 2,
divided by π, are R2 /2, R4 /8. Hence the right side is dR2 − CR4 /4 + OA (ε5/2 ), as claimed. For
d ≤ 0 use positivity.
For the upper bound put D0 = (d + J0 ε3/2 )+ , R2 = 2D0 /C and take
f (x) = (2C/3)χR (x).
Choose H large in terms of A, a, r, then J0 large in terms of H, then ε small. By (26) and
the exterior inequality, Λf ≥ 2(D0 − Cx2 ) everywhere. Thus (28) gives feasibility on the short
′ ε independently of J once J √ε ≤ 1. For |x| ≥ H √ε the
interval. To check the rest, R2 ≤ CA
0
0
exact formula for Pa and (23) give b ≤ −c min(x2 , 1). Here |x| ≥ 2R and
′′ 2
|T f | ≤ CA
ε (1 + x2 )/x2 ≤ c min(x2 , 1)

by the choice of H and small ε. This includes infinity by a limit. The zero trial when R = 0
satisfies theRsame bounds.
R
Finally χR dx = 3πR4 /8, giving f dω = CR4 /4 + OA (ε3 ). On the support of f , T f =
OA (ε), so I(η) = OA (ε3 ). This yields (27).
Proof of Theorem 8. Taking δ = 0 in Lemma 9 shows that any minimizer has q = O(ε2 ). By
(23) and (27), the excess over the first branch, within O(ε5/2 ), is
(

min
l∈R

l2 (M ε + l)2+
+
S
C

)

=

M 2 ε2
.
C +S

Indeed the minimizing l = −SM ε/(C + S) is realized by the positive charge constructed after
(23). This proves (22) and also shows why holding the equilibrium charge fixed would give a
different coefficient.
Counts on opposite sides. Here is a joint consequence of Theorem 1. Fix 0 < r < a < 1.
Take the disk in the introduction and the reflection of a second such disk across the unit circle,
by z 7→ 1/z̄. For the second disk use the same r and center parameter a or −a before reflection.
The restriction r < a keeps the reflected disk compact. Request at least k zeros in each. The
two Green costs add to 2k 2 log(1/r) since the disks are in different components. The exact
range of this branch in the rate is


k 1/(2M )
≤
n 1/(M + 1/M )

for center parameter a,
for center parameter − a.

11


Indeed reflection fixes the support pointwise and preserves harmonic measure. The combined
swept density per unit mass in each disk is 2Pa or Pa + P−a . The second sum is 2(1 − a4 )/((1 +
a2 )2 − 4a2 cos2 θ), with maximum M + 1/M . Thus in either case there is a range where the
joint leading cost is strictly greater than the sum of the two individual leading costs, even
though each individual count is still below its threshold. This range has k/n strictly between
the displayed endpoint and min(1/2, 1/M ).
Scope. The results concern complex coefficients with a full dimensional log concave law and
the indicated class of supports. Singular coefficient laws need separate hypotheses. For example,
with independent uniform signs the constant term of a Kac polynomial dominates the remaining
terms on every closed disk about zero of radius below 1/2. There is then no positive probability
of even one zero there.

References
[1] T. Bloom and O. Zeitouni. Problem 2.2 in Zeros of random polynomials. American Institute of
Mathematics, workshop of August 2019.
[2] R. Butez. Large deviations for the empirical measure of random polynomials. arXiv 1509.09136,
Section 5.
[3] R. Butez et al. Universality for outliers in weakly confined Coulomb type systems. arXiv 2104.03959.
[4] R. Butez and O. Zeitouni. Universal large deviations for Kac polynomials. arXiv 1607.02392.
[5] J. B. Hough, M. Krishnapur, Y. Peres and B. Virág. Zeros of Gaussian Analytic Functions and
Determinantal Point Processes. AMS, 2009.
[6] A. Nishry and A. Wennman. The forbidden region for random zeros. arXiv 2009.08774.
[7] Y. Peres and B. Virág. Zeros of the i.i.d. Gaussian power series. arXiv math/0310297.
[8] A. Prékopa. On logarithmic concave measures and functions. Acta Sci. Math. 34 (1973), 335 to 343.
[9] T. Ransford. Potential Theory in the Complex Plane. Cambridge University Press, 1995.
[10] O. Zeitouni and S. Zelditch. Large deviations of empirical zero point measures on Riemann surfaces,
I. arXiv 0904.4271.

12
