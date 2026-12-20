# Almost quadratic variance for real zeros of random orthogonal polynomials

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7VE5JT3SDF86PBBV/](https://airr.science/papers/ARR-2026-7VE5JT3SDF86PBBV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7VE5JT3SDF86PBBV/ARR-2026-7VE5JT3SDF86PBBV-v1.pdf](https://airr.science/papers/ARR-2026-7VE5JT3SDF86PBBV/ARR-2026-7VE5JT3SDF86PBBV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7VE5JT3SDF86PBBV` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave46
- **AIRR-RATING-1.4 Screening:** 7.93/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267ve5jt3sdf86pbbv.v1](https://n2t.net/ark:/77985/a1arr20267ve5jt3sdf86pbbv.v1)

## How to Cite

> Lluis Eriksson (2026). Almost quadratic variance for real zeros of random orthogonal polynomials. AIRR.SCIENCE, ARR-2026-7VE5JT3SDF86PBBV (v1). https://airr.science/papers/ARR-2026-7VE5JT3SDF86PBBV/

```bibtex
@article{arr_2026_7ve5jt3sdf86pbbv,
  author  = {Lluis Eriksson},
  title   = {{Almost quadratic variance for real zeros of random orthogonal polynomials}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7VE5JT3SDF86PBBV (v1)},
  url     = {https://airr.science/papers/ARR-2026-7VE5JT3SDF86PBBV/},
}
```

## Abstract

For Gaussian random orthogonal polynomials, the variance of the number of real zeros can exceed any prescribed subquadratic rate along a subsequence. This occurs even for smooth probability densities on a compact interval that are strictly positive in its interior. For one such density the standardized counts have a continuum of distinct bounded limit laws. This answers both parts of a question of Pritsker in the negative. Pairs of narrow peaks in the density make many local quadratic discriminants depend on one Gaussian variable. We also prove a matching qualitative upper bound for densities positive almost everywhere, and a global central limit theorem with linear variance for all weights comparable to a Jacobi weight.

## Full Text

AIRR.SCIENCE · ARR-2026-7VE5JT3SDF86PBBV v1 [Mathematics] 19 Dec 2026

Almost quadratic variance for real zeros
of random orthogonal polynomials
Lluis Eriksson
Abstract
For Gaussian random orthogonal polynomials, the variance of the number of real zeros
can exceed any prescribed subquadratic rate along a subsequence. This occurs even for
smooth probability densities on a compact interval that are strictly positive in its interior.
For one such density the standardized counts have a continuum of distinct bounded limit
laws. This answers both parts of a question of Pritsker in the negative. Pairs of narrow peaks
in the density make many local quadratic discriminants depend on one Gaussian variable.
We also prove a matching qualitative upper bound for densities positive almost everywhere,
and a global central limit theorem with linear variance for all weights comparable to a
Jacobi weight.

1

The question and the answers

Let pj denote the real orthonormal polynomials of a finite positive measure µ with interval
support, with deg pj = j. For independent standard real normal variables gj , put
Pn (x) =

n
X

gj pj (x),

Nn = #{x ∈ R : Pn (x) = 0}.

j=0

We write X̊ = X − EX and X ∗ = X̊/ sd X when the variance is positive. Pritsker [1] asks
for convergence of Var(Nn )/n to a constant and a central limit theorem, assuming absolute
continuity and compact interval support. Here and below a central limit theorem refers to
centering by the true mean. A change of scale of the measure has no effect on zeros.
Theorem 1. Let bn > 0 tend to zero at any rate. There is a C ∞ (R) probability density
supported on [0, 1], positive on (0, 1), such that
lim sup
n

Var Nn
= ∞.
bn n2

We can in addition require lim supn Var Nn /n = ∞. The same density admits uncountably many
distinct compactly supported subsequential limits of Nn∗ , with convergence of second moments.
It also has a subsequence with a Gaussian limit and Var Nn /n → c∗ as in Theorem 3. These
properties hold on a residual set of nonzero nonnegative smooth functions supported in [0, 1],
after normalization.
Theorem 2. If µ has an integrable
density positive almost everywhere on its compact interval
√
of support, then Nn /n → 1/ 3 in every finite Lp with p ≥ 1. In particular Var Nn = o(n2 ).
Theorem 3. Suppose that, after an affine change to [−1, 1], the density satisfies
0<c≤

w(x)
≤C<∞
(1 − x)α (1 + x)β

a.e.,

α, β > −1.

(1)

Then Var Nn /n → c∗ > 0 and Nn∗ ⇒ N (0, 1). For the stationary real Gaussian process S of
covariance r(u) = sin(u)/u, r(0) = 1, let Z(L) count its zeros on [0, L]. Then
c∗ = π lim

L→∞

Var Z(L)
2
≥
.
L
15
1


Relation to previous results. Lubinsky, Pritsker and Xie [8, Theorem 2.1] obtain the mean
constant under bounds outside arbitrarily small closed exceptional sets. Lubinsky and Pritsker
[7, Theorem 1.2] prove the bulk variance asymptotic. Do, Nguyen, Nguyen and Pritsker [3,
Theorems 1.1 and 1.2] give the corresponding bulk central limit theorem and discuss Problem
1.5 explicitly. See also Gass [6, Theorem 1.4] for higher cumulants. The interval counted in
[3] lies strictly inside a region with positive continuous density and uniform bounds on the
orthonormal polynomials. They point out the issue at the edges. A law on the whole line under
the stated AIM assumptions would require control there even for a density that vanishes to
infinite order. Our counterexample exploits this freedom. Theorem 3 allows a measurable factor
in (1) and includes the exterior of the support. Its constant agrees with the bulk constant by
the same local covariance and by applying both results on interior intervals for the Chebyshev
weight.
The proofs use two different representations. Interpolation gives almost independent normal
coordinates for the added peaks. The residual polynomial supplies a common value to all nearby
pairs. For the upper results we use the local kernel limit of Eichinger, Lukić and Simanek [5].
A count of nonreal zeros prevents a loss of mass in Theorem 2. A coupling to a stationary
process in a common white noise gives Theorem 3 without a pointwise decay hypothesis on the
orthogonal polynomials.

2

A group of pairs beyond the old interval

Fix 0 < b < c < d < 1 and a bounded density w0 supported on [0, b], continuous and strictly
positive in its interior. All estimates in this section may depend on these data and a fixed λ > 0.
Take k = ⌊ηn⌋, m = n − 2k, where η > 0 is sufficiently small and fixed as n tends to infinity.
Write
tj = c + (d − c)j/(k + 1),

aj,± = tj ± δ,

δ = n−100 ,

R(x) =

Y

(x − a).

(2)

a

Here 1 ≤ j ≤ k and a runs over all 2k nodes. Let p(x) be the column of orthonormal polynomials
through degree m for R2 w0 dx. Put
H(x) = ∥p(x)∥,

Ua (x) = ⟨p(x), u(a)⟩.

u(x) = p(x)/H(x),

For independent standard normal coordinates G ∈ Rm+1 and ξa ∈ R consider the polynomial
F (x) = R(x)⟨p(x), G⟩ + λδ

X
a

ξa

R(x)
Ua (x).
x−a

(3)

The first term spans all polynomials vanishing at the nodes. Evaluation at a gives F (a) =
λδR′ (a)H(a)ξa , so these coordinates give a basis of Pn , the space of polynomials of degree at
most n.
Lemma 4. On either exterior ray of [0, b], with s = dist(x, [0, b]), one has
∥u′ (x)∥ ≤ 2/s,

∥u′′ (x)∥ ≤ 12/s2 .

For |x| > 2, ∥u′ (x)∥ = O(|x|−2 ) uniformly in m and the weight.
Proof. Use the zeros ri of the next orthogonal polynomial Q as Gaussian quadrature nodes.
√
With the positive quadrature weights vi , the cardinal polynomials Q(x)/((x − ri )Q′ (ri ) vi )
are an orthonormal basis by exactness through degree 2m. Thus up to a fixed orthogonal
√
transformation and a sign, u is the normalization of (Bi /(x − ri ))i with Bi = 1/(Q′ (ri ) vi ). For
that column v the first two derivative norms relative to its norm are bounded by 1/s and 2/s2 .
For e = v/∥v∥ differentiate e′ = (I − eeT )v ′ /∥v∥ once more. This gives the asserted bounds. For
the last bound use the column multiplied by x, whose entries now have logarithmic derivatives
O(|x|−2 ).
2


Lemma 5. There are nonnegative smooth functions fn supported in (b, 1) tending to zero in
every C r norm such that the law of the Gaussian orthogonal polynomial for (w0 + fn ) dx has
total variation distance o(1) from the law of F .
Proof. First add masses
Ma = (λδR′ (a)H(a))−2

(4)

at the nodes. In the coordinates of (3) the added quadratic form is a ξa2 . In L2 (w0 ) the first
m + 1 basis vectors are orthonormal and each remaining vector has norm O(δ) by the gap
and ∥RUa ∥L2 (w0 ) = 1. The map from the last 2k coordinates into L2 (w0 ) therefore has norm
√
O( nδ) by summing squared column norms. Including its cross terms with the old isometry,
√
the Gram matrix differs from the identity by O( nδ + nδ 2 ) in operator norm.
qR
All the masses are exponentially small. Indeed H(a) is at least (a/b)m /
w0 by testing
m
x and using |R| ≤ 1 on [0, b]. With h = (d − c)/(k + 1),
P

|R′ (aj,± )| ≥ 2δ(h/2)2(k−1) ((j − 1)!(k − j)!)2 ≥ δe−C1 k .
The second inequality follows from the binomial theorem and l! ≥ (l/e)l . Thus Ma ≤ e−C2 n for
some C2 > 0 by decreasing η.
Replace each mass by a translate and rescaling of a fixed smooth probability bump of radius
one, with radius ρ = n−300 and total mass Ma . This gives the claimed smooth smallness. To
check the matrix error, let V (x) denote the full column of basis polynomials in (3). Uniformly
for |x − a| ≤ ρ,
∥ Ma V (x) − sgn(R′ (a))ea ∥ = O(n3 ρ/δ)
p

(ea the corresponding coordinate vector).

(5)

Indeed R(x)/((x − a)R′ (a)) = 1 + O(nρ/δ) by its product, and H(x)/H(a) = 1 + O(nρ) since
all zeros of the individual polynomials lie in [0, b] and their logarithmic derivatives are O(n) at
the exterior evaluation points. Lemma 4 controls u. After removing the indicated factors the
old column has norm O(ρ/δ) and each other node contributes O(ρ/δ), from (x − a)/(x − a′ ).
This proves (5). Summing the errors in the outer products gives o(n−1 ). For the resulting Gram
matrix D the desired coordinate law has covariance D−1 . Its relative entropy against standard
P
2
Gaussian is 12 i (d−1
i − 1 + log di ) = o(1) for eigenvalues di of D, since n∥D − I∥ = o(1).
Pinsker’s inequality finishes the proof.
Lemma 6. Put T = n10 and Ij = [tj − T δ, tj + T δ]. Define
D(z, X, Y ) = (X + Y )2 + 4z 2 − 4z(X − Y ),

pλ (z) = P{D(z, λX, λY ) > 0},

where X, Y are independent standard normals. With probability tending to one, simultaneously
for all j, the number of real zeros of F in Ij equals
2 · 1{D(Zj ,λξj,+ ,λξj,− )>0} ,

Zj = ⟨u(tj ), G⟩.

(6)

Proof. Set x = tj +δy. Divide (3) by R(x)H(x) and multiply by y 2 −1, removing the singularities
by continuity. The multiplier on F is smooth and nowhere zero throughout the window. With
Xj = λξj,+ , Yj = λξj,− , the resulting function is
q(y) + e(y),

q(y) = Zj (y 2 − 1) + Xj (y + 1) + Yj (y − 1).

On the event that the full Gaussian vector has norm at most n, ∥e∥C 2 [−T,T ] ≤ n−60 for all large
n. Indeed the background variation before multiplication is O(nδ(T + 1)) in C 2 by Lemma 4.
The two local inner products ⟨u(x), u(aj,± )⟩ differ from one by O(δ(T + 1)) in that norm.
The sum over other nodes costs O(n3 δ) before multiplication since their distances are at least
(d − c)/(2(k + 1)) and kδ = o(1). These bounds remain sufficient after a factor O(T 2 ).
3


We may also impose |Zj | ≥ n−3 and |D(Zj , Xj , Yj )| ≥ n−8 for every j at cost o(1) in
probability. For the latter, condition on Zj and Xj − Yj . The remaining square is that of an
independent
normal of fixed positive variance, whose probability in an interval of length l is
√
O( l). Use a union bound. Now Zj (q + e) is strictly convex, positive at both endpoints, and
Zj q has minimum −D/4 at −(Xj + Yj )/(2Zj ) inside the window. The perturbation Zj e has
supremum norm below |D|/4. Thus the minimum retains its sign, giving (6).
A count estimate on compact intervals. We record details to make sure that fluctuations
elsewhere cannot cancel the effect of the pairs. For a real analytic centered Gaussian field
A(x) = ⟨v(x), g⟩ let e(x) = v(x)/∥v(x)∥. The expected density of zeros is ∥e′ (x)∥/π by the
Gaussian crossing formula [4]. We use the following elementary estimates several times.
Lemma 7. Suppose on each fixed compact subinterval of an open interval J that v is a column
of real polynomials of degree at most n and
√

cJ n ≤ ∥v(x)∥,

(l)

∥v (x)∥ ≤ CJ n

l+1/2

(0 ≤ l ≤ 2),

Z

|⟨v(x), a⟩|2 dx ≤ CJ ∥a∥2 .

(7)

Here constants and the integral refer to the compact subinterval. Then the variance of the zero
count on any such interval is o(n2 ).
Proof. On a uniform mesh of step s ∼ γ/n count sign changes, with 0 < γ < 1. The mean
discrepancy from the actual count on a mesh cell equals the length of the unit curve e minus
its spherical distance between endpoints, divided by π. This follows from the mean formula
and the Gaussian sign formula. By ∥e′′ ∥ ≤ CJ n2 , even the chord misses at most CJ n2 s2 of the
length. Thus the squared L2 error is O(γn2 ) since the discrepancy is nonnegative and at most
n.
P
For fixed γ the mesh vectors ei satisfy i |⟨ei , a⟩|2 R≤ CJ,γ ∥a∥R2 . In fact, for
f = ⟨v, a⟩ use the
R
P
elementary sampling inequality |f (xi )|2 ≤ C(s−1 |f |2 + s |f ′ |2 ) and |f ′ |2 ≤ CJ n2 ∥a∥2 .
For the latter, map a slightly larger interval to [−1, 1] and use Parseval for sin θ f (cos θ) and
P
its derivative, staying away from the endpoints. Hence i,j |⟨ei , ej ⟩|2 = OJ,γ (n). For all but
o(n2 ) pairs of cells all four cross correlations are at most n−1/4 in magnitude. Their sign change
indicators have covariance uniformly o(1) by compactness of correlation matrices and continuity
of sign probabilities, even at singular limits since each marginal is standard normal. This proves
the assertion by letting γ decrease to zero.
Proposition 8. The real count of F outside

S

j Ij has standard deviation o(n).

Proof. Use v = V on (0, b). The Gram bound in Lemma 5 gives the integral bound of (7), since
w0 is bounded below locally. The derivative estimates follow on a smaller interval by the same
sine substitution as in Lemma 7, bounding the Fourier sum by Cauchy and Schwarz.
For the lower bound, a polynomial B of degree at most ⌊n/4⌋ satisfies RB = 1 + O(e−c0 n ) on
[0, b] for η small. Truncate the Taylor series of 1/R at zero on a circle of radius r with b < r < c.
The tail there evaluated on [0, b] costs at most C(b/r)⌊n/4⌋ (2/(c − r))2k by
Cauchy’s estimate.
Rb 2
Multiply B by a polynomial L of degree at most ⌊n/4⌋ with L(x) = 1, 0 L dx = O(1/n) at
an arbitrary interior evaluation point x on a compact set. Such a polynomial is the cosine
projection kernel through that degree after affine rescaling and cosine substitution, divided by
its diagonal, which is comparable to n by summing cos2 (jθ). The old span contains RBL and
its coefficient norm is its L2 (w0 ) norm. This gives the lower bound. Testing RB alone gives
∥V (0)∥, ∥V (b)∥ ≥ c′0 > 0.
For a collar of radius ε about either endpoint the expected count is at most
√
Cn ε + Oε (log(n + 1)).
(8)
Indeed on [ε, b − ε] the supremum is bounded by Cε n2 ∥(G, ξ)∥ by the polynomial L2 inequality
(also immediate from the Legendre expansion). On the circle of radius 2ε around either endpoint
4


√
the Chebyshev expansion
costs an additional factor 2(n + 1) exp(Cn ε), by the formula for
√
Tl (z) in terms of z ± z 2 − 1 after rescaling. Jensen’s formula at the endpoint gives (8) since the
expected log modulus there is bounded below uniformly. The leading constant is independent
of small ε. The count is at most n, so its second moment divided by n2 is arbitrarily small in
the iterated limit.
On the remaining exterior divide F by RH. The column now has first block u(x) and
additional coordinates λδ⟨u(x), u(a)⟩/(x − a). Its norm is at least one. Lemma 4 bounds the
total integral of the derivative norm by
Cε (1 + k/T ) + C

δ
dx = Oε (1).
|x
−
a|2
|x−a|≥(T −1)δ

XZ
a

The mean formula and the degree bound again suffice. Combining the three regions by the
triangle inequality for centered counts proves the claim.

3

Passing to one fixed density

Let Z be standard normal and Aλ = pλ (Z). The function pλ is continuous by the null probability
of zero discriminant, equals one at zero, tends to one at infinity, and is strictly less than one
elsewhere. Indeed one can set X = −Y = z/λ and then perturb slightly. In particular sd Aλ > 0.
Proposition 9. For fixed w0 , b, c, λ and any τ > 0, one can choose d > c sufficiently close to c,
then fix η > 0 sufficiently small, such that for every sufficiently large n the density w0 + fn of
Lemma 5 satisfies


W2 L(N̊n /(2k)), L(Åλ ) < τ.
(9)
Here W2 is the infimum of the L2 distance over couplings.
Proof. For (3), Proposition 8 permits discarding the centered count outside the windows at cost
o(1) after division by 2k, since η is fixed. Lemma 6 has the same error in L2 after scaling by
the degree bound. Conditional on G,
are independent and their average differs
√the indicators
P
−1
2
from k
j pλ (Zj ) by at most 1/(2 k) in L . With Z = ⟨u(c), G⟩,
∥Zj − Z∥2 ≤ 2(d − c)/(c − b).
Uniform continuity and boundedness of pλ make the average arbitrarily close to Aλ in L2 ,
uniformly in n. Centering contracts that norm. Finally the total variation error from Lemma 5
costs o(1) by maximal coupling and n/k = O(1). Choose the parameters in the stated order.
Proof of Theorem 1. Replace bn by max(bn , 1/n) to ensure the additional divergence. Work in
the closed cone of nonnegative smooth functions supported on [0, 1], with its usual complete
topology of uniform convergence of each derivative. Remove the origin, leaving a Baire space.
Positivity on the interior is residual by adding an arbitrarily small positive smooth bump on
(0, 1) and testing the minimum on an exhaustion by compact intervals.
For fixed n, convergence of moments through order 2n to those of a positive definite moment
matrix gives convergence of the count law in W2 . Indeed the monomial coefficient covariance is
the inverse moment matrix. Couple by continuous matrix square roots and use local constancy
of the count away from degree drop and multiple roots, both null events. The count is bounded
and for n ≥ 2 its variance is positive by full support in coefficient space. Standardization is
continuous there.
For each positive rational λ and integer j ≥ 2, take the union over n ≥ j of the open
conditions
Var Nn > jbn n2 ,
W2 (L(Nn∗ ), L(A∗λ )) < 1/j

5


imposed together. This union is dense. Smooth densities as in Section 2 with b < 1 are
dense by compressing the support slightly and adding a small smooth bump on (0, b). Apply
Proposition 9 with τ sufficiently small compared to sd Aλ /j. To compare standardized variables,
first divide both centered variables by sd Aλ , then adjust the first scale. The inequality
| sd X − sd Y | ≤ ∥X − Y ∥2 shows that the standardized distance is at most 2τ / sd Aλ and the
standard deviation of Nn is at least k sd Aλ . Now bn → 0 and fn → 0 smoothly.
Intersecting these open dense sets gives all claimed laws, first for positive rational λ, then for
all λ > 0 by continuity in L2 and a diagonal choice. Since pλ (z) = p1 (z/λ), the unstandardized
support is the fixed interval [min p1 , 1], while sd Aλ → 0 as λ → ∞. The standardized support
length varies continuously and is unbounded, giving uncountably many laws.
For the Gaussian subsequence use instead the conditions | Var Nn /n − c∗ | < 1/j and
W2 (L(Nn∗ ), N (0, 1)) < 1/j. Their unions are dense by Theorem 3. In detail, approximate a
smooth function in a given neighborhood by one supported inside (0, 1) by affine compression.
Add a small multiple of xl (1 − x)l on [0, 1], zero elsewhere, with l larger than the highest
derivative tested by the neighborhood. The resulting density satisfies (1) after rescaling. Weak
convergence and convergence of second moments give W2 convergence. Choose a fixed suitable
degree, then approximate the added term in the tested norms by smooth nonnegative functions
supported in [0, 1], using compression and convolution. Moment continuity preserves both strict
conditions. A final countable intersection and normalization conclude the proof.

4

A local limit and a global count

Rescale to [−1, 1] and put h(θ) = w(cos θ) sin θ on (0, π). We use the kernel Kn (θ, ϕ) =
Pn
j=0 pj (cos θ)pj (cos ϕ) with bilinear continuation to complex angles.
Lemma 10. For h > 0 almost everywhere, from every subsequence one can extract a further
subsequence such that for almost every θ, locally uniformly in complex s, t,
πh(θ)
Kn (θ + s/n, θ + t/n) −→ r(s − t).
n

(10)

Proof. For Lebesgue angle measure the kernel Dn equals π −1 (1 + 2 nj=1 cos(jθ) cos(jϕ)). At a
fixed interior angle its diagonal is n/π + Oθ (1), and Dn (θ, ϕ)2 /Dn (θ, θ) is a probability kernel
bounded by Cθ n/(1 + n|θ − ϕ|)2 by geometric summation. Its integral against h tends to h(θ)
at every Lebesgue point by dyadic subdivision. Testing Dn (θ, ·) in the extremal formula for
Kn gives lim inf h(θ)Kn (θ, θ)/n ≥ 1/π almost everywhere. The integral is (n + 1)/n, hence
convergence holds in L1 by integrating the negative part of the difference from 1/π. Extract
almost everywhere convergence.
Apply [5, Theorem 1.2 and following remark] at x = cos θ, a Lebesgue point with positive
finite w(x). Compact support ensures determinacy and one may normalize the measure to
mass one. The spatial unit in that result is 1/(w(x)Kn (θ, θ)) and the limit normalized by the
diagonal is r(π(s − t)) in those units. The change in x for an angle increment s/n in these units
tends to −s/π. This proves (10), including convergence of derivatives by analyticity.
P

Proof of Theorem 2. Take an extracted subsequence as above. At almost every center the
analytic functions
(πh(θ)/n)1/2 Pn (cos(θ + s/n))
converge in law locally uniformly to the real entire Gaussian process S with bilinear covariance
r(s − t). Indeed the finite dimensional laws converge by reflection, and uniform second moment
bounds on larger disks give tightness by the analytic mean value inequality. One realization of
√
S is the integral of r(s − y)/ π against real white noise on R, by Fourier inversion. It has an
entire version by integrating the Taylor series on each disk, using Cauchy estimates in L2 ( dy).

6


√
The mean number of zeros of S per unit real length is a = 1/(π 3) since −r′′ (0) = 1/3.
Its total intensity per unit horizontal length in the entire plane is 1/π. To see this, write
A(y) = sinh(2y)/(2y) with A(0) = 1. The real and imaginary parts at x + iy are independent
normals of variances (A ± 1)/2. Polar integration gives
Ψ(y) = E log |S(x + iy)| = C + log

q

A(y) + 1 +

q


A(y) − 1 .

Indeed the angular mean of log |a1 cos t + ia2 sin t| for nonnegative axes is log((a1 + a2 )/2)
by Jensen’s formula. The expected zero measure is dx Ψ′′ ( dy)/(2π) distributionally, by the
logarithmic Laplacian identity. Exchange of expectation and testing is valid since the real part
has variance at least one and second moments are locally bounded. The slopes at the two
infinities are 1 and −1, giving the total, including the atom at height zero. Off that line the
intensity has a smooth density. The real zeros are almost surely simple by the bounded marginal
density criterion of Bulinskaya (or a mesh union bound with a bounded second derivative on
each compact interval).
Let B be the rectangle 0 < ℜs < L, |ℑs| < H. Count separately real and strictly nonreal
zeros in B, including multiplicities. Both counts converge in law for almost every center by
continuity at the limiting functions. There are no boundary zeros almost surely and a simple
real zero stays real under small real analytic perturbations. For either count Yn (θ), with
corresponding total Mn = Nn or n − Nn , one has for J = [ε, π − ε] and large n
Mn
1
≥
n
L

Z

min(Yn (θ), B0 ) dθ.

(11)

J

Cosine is injective on the strip 0 < ℜz < π, carries nonreal points there to nonreal points, and
each zero contributes over at most L/n angles. For nonreal counts take expectations and pass
successively to the limit inferior, B0 , H → ∞ and ε ↓ 0. This gives lim sup ENn /n ≤ πa.
For the real count bound E(πa − Nn /n)+ by 2εa plus the integral over J of E(a −
min(Yn , B0 )/L)+ . Pass to the limit and then let B0 increase. The last integrand becomes
E(a − Z(L)/L)+ , tending to zero as L → ∞ since Var Z(L) = O(L) by [6, Theorem 1.5] (all
derivatives of r are O((1 + |s|)−1 ) on the real axis). Letting ε ↓ 0 proves L1 convergence by the
expectation upper bound. Boundedness gives all stated moments, and the extraction proves
convergence for the full sequence.

5

Weights comparable to Jacobi weights

We now prove Theorem 3. We give the estimates for the comparison with the stationary
process, as pointwise control of individual orthogonal polynomials would be a significant extra
assumption. Use t = nθ and
H0 (θ) = θA (π − θ)B ,

In = [1, πn − 1],

A = 2α + 1,

B = 2β + 1.

Thus h ≍ H0 and A, B > −1. All constants below may depend on the comparison data. Write
v(t) = (pj (cos(t/n)))nj=0 , e(t) = v(t)/∥v(t)∥.
Lemma 11. On In , for all sufficiently large n and θ = t/n,
∥v(t)∥ ≍

q

q

∥v(t + z)∥ ≤ CR n/H0 (θ)

n/H0 (θ),

c ≤ ∥e′ (t)∥ ≤ C,

Z

(|⟨e(t), a⟩|2 + |⟨e′ (t), a⟩|2 ) dt ≤ C∥a∥2 .

(|z| ≤ R),

(12)
(13)

In

Here the complex bound is for any fixed R. There is D such that |⟨e(t), e(s)⟩| ≤ 1 − c′ for
|t − s| ≥ D in In .
7


P

Proof. For f (ϕ) = aj pj (cos ϕ) extend the angular variable evenly to the circle. Multiply by
sinl ϕ with a nonnegative integer l such that 2l > max(A, B, 0). The resulting trigonometric
polynomial is reproduced by convolution with the kernel of multiplier χ(j/n) for a smooth
cutoff equal to one on [−2, 2] and zero outside [−3, 3]. At a complex shift of size R/n from a
real angle x this kernel is bounded by
CR,M n(1 + n dist(x, 2πZ))−M
for every fixed integer M , by summation by parts M times on the smoothly modified coefficients.
Constants absorb normalization of convolution. For a disk of radius R/n about θ, estimate first
on a concentric circle of radius R′ /n, R + 1 ≤ R′ ≤ R + 5, staying at least 1/(2n) from the
zeros of sine. Such a radius exists by excluding the radii within 1/2 of the scaled distances to
0, π. On this circle | sin | ≳R sin θ. For 0 < ϕ < π,
sinl ϕ
sinl θ

s

H0 (θ)
≤ C(1 + n|θ − ϕ|)2l−(A+B)/2
H0 (ϕ)

by factoring the endpoint distances. The reflected kernel has circular distance at least |θ − ϕ|
before the complex shift. With M sufficiently large, division and the maximum principle give
q

H0 (θ) sup |f (θ + z/n)| ≤ CR

Z π
0

|z|≤R

p

n|f (ϕ)| h(ϕ)
dϕ.
(1 + n|θ − ϕ|)3

(14)

Cauchy and Schwarz give the upper bounds in (12), also for complex coefficients. The L2
convolution bound and Cauchy’s derivative estimate give the integral in (13) after normalization,
once the lower diagonal bound holds.
For that bound use the even packet


Bθ (ϕ) = J(ϕ − θ) + J(ϕ + θ),

J(x) =

sin(Lx/2)
L sin(x/2)

2q

,

L = ⌊n/(2q)⌋.

For a sufficiently large fixed integer q, both this packet and Bθ (ϕ)n(cos ϕ − cos θ)/ sin θ are
polynomials in cos ϕ of degree at most n, with squared norms at most CH0 (θ)/n. Indeed the
packet is bounded by Cq (1 + n|θ − ϕ|)−2q , the extra factor by C(1 + n|θ − ϕ|)2 , and the integral
of H0 within distance r ≥ 1/n of θ is at most
CrH0 (θ)(1 + nr)|A|+|B| .
This last estimate follows by integration of powers, splitting at π/2 if necessary, since the mass
is bounded by Cr(θ + r)A (π − θ + r)B for r ≤ π. Sum on dyadic shells. At the center the
packet is at least one and the second polynomial vanishes with scaled derivative of magnitude at
least one. Testing evaluation and derivative orthogonal to evaluation proves both lower bounds.
For separation, the packet normalized in coefficient space has inner product with e(t) bounded
below, and with e(s) of magnitude at most Cq (1 + |s − t|)−2q+(|A|+|B|)/2 using the diagonal
bounds. Thus both e(t) ± e(s) have norms bounded below for large separation.
Crossings and variance bounds. For a unit vector curve a(t) in a real Hilbert space, write
Xa (t) = W (a(t)) for evaluation in a common isonormal Gaussian process W , so EXa (t)Xf (s) =
⟨a(t), f (s)⟩. We use smooth versions. Write Ma (J) for the number of zeros on J. We need
two consequences of the Gaussian Rice formulas [2]. For two curves with speeds in [c, C], let
Baf (t, s) be the two by two matrix of inner products between (a(t), a′ (t)) and (f (s), f ′ (s)). If
|⟨a(t), f (s)⟩| ≤ 1 − c′ , the joint crossing intensity minus the product of the intensities satisfies
|ρaf (t, s) − ρa (t)ρf (s)| ≤ C ′ ∥Baf (t, s)∥2F .
8

(15)


In fact the joint intensity is the joint value density at zero times the conditional expectation
of the absolute product of derivatives there. It is uniformly bounded under the displayed
separation by conditioning and Cauchy and Schwarz. Near zero cross matrix it is smooth
with bounded second derivatives by differentiating a uniformly nonsingular Gaussian density
integrated against the absolute product. It is even in the cross matrix by reversing one field.
Taylor’s formula gives (15). The formula applies also to different fields on separated blocks by
using the two parameter map (t, s) 7→ (Xa (t), Xf (s)) with diagonal Jacobian. Simplicity and
endpoint avoidance hold by the bounded marginal densities and smooth paths.
√
For a = e or the curve a(t) = r(t − ·)/ π of S, counts on any block of length at most one
in In have uniformly bounded fourth moments. Use Jensen’s formula on disks of radii 1 and 2
centered at the midpoint. For e use the analytic polynomial in cosine divided by ∥v(tmid )∥, with
bounded second moments on the larger circle by (12). For S the bound follows from stationarity.
The positive log on the circle has bounded fourth moment by this second moment bound, and
the negative log at the center by the standard normal law. For either curve, on a union U of l
disjoint unit mesh blocks (allow a last shorter block),
Var Ma (U ) ≤ Cl.

(16)

Neighboring blocks within distance D contribute O(l) by the moment bound. For the others
integrate (15) and use (13) in the second variable. For S the same separation and integral
estimates follow from decay of r and Plancherel, since the Fourier multiplier of convolution by
r is π1[−1,1] .
Lemma 12. There is a coupling of Pn and S such that on In the difference of the centered
√
zero counts of Pn (cos(t/n)) and S(t) is o( n) in L2 .
Proof. Use common white noise
p on R. Embed the coefficient space isometrically by sending its
jth basis vector to 1(0,nπ) (y) h(y/n)/n pj (cos(y/n)). In this embedding e(t) becomes
q
Kn (t/n, y/n)
a(t)(y) = 1(0,nπ) (y) h(y/n)/n p
.
Kn (t/n, t/n)
√
Write f (t)(y) = r(t − y)/ π and d = a − f . We claim
Z

(∥d(t)∥2 + ∥d′ (t)∥2 ) dt = o(n).

(17)

In

Along an extraction of Lemma 10, at almost every Lebesgue point θ of h, translate t =
nθ + s, y = nθ + z. At s = 0 the two rows a, a′ tend in L2 on every p
bounded z interval
p to
√
√
r(−z)/ π, r′ (−z)/ π. This follows by (10) and its derivatives, with h(θ + z/n) → h(θ)
locally in L2 by Lebesgue differentiation. The full squared norms are one and a quantity tending
to 1/3 by differentiating the diagonally normalized covariance in the two variables. These are
precisely the squared norms of the limiting rows. Hence convergence holds on the whole line.
Boundedness in (13), integration in θ and subsequence extraction give (17).
Partition In into unit blocks and a possible remainder. By (17) all but o(n) blocks have
sup(∥d∥ + ∥d′ ∥) = o(1) uniformly, since both curves have bounded second derivatives by (12)
and the derivative bounds for r. More explicitly, on a unit block a uniform Lipschitz bound and
integral of squares at most ϵ give a supremum O(ϵ1/3 ) for small ϵ. Choose a threshold tending
to zero slowly and discard the remainder too. Discarded blocks cost o(n) in variance by (16).
On every retained block the two counts differ by o(1) in L2 uniformly. The fields approach
each other in probability in C 1 there. For example, on a fixed mesh both differences of values
and derivatives tend to zero in mean square, and the moduli between mesh points are bounded
by the square root of the spacing times the L2 norms of the first and second derivative differences,
of bounded expected square. The zero count is locally constant in C 1 at functions with simple
zeros and nonzero endpoints. Stationarity gives a common law for the reference block, and the
9


fourth moment bounds give uniform integrability. Pairs of blocks within any fixed distance R
thus contribute oR (n) to the variance of the difference.
For the other pairs all four choices of fields meet the separation requirement for large R and
n, by uniform closeness on retained blocks. The squared cross matrices integrated over these
pairs have sum at most
Z

Cn

(r2 + (r′ )2 + (r′′ )2 )(s) ds + o(n).

(18)

|s|>R

Indeed, for each entry subtract its stationary counterpart, changing one vector at a time. The
integral of the squared error over the full square is o(n) by (17) in one variable and the integral
bound (13) or Plancherel in the other. Apply (15) and then send R to infinity. This proves the
lemma.
Proof of Theorem 3. The portion omitted in Lemma 12 has count of L2 norm O(log(n + 1)).
First consider the two disks of radius 2/n2 about the endpoints in the original variable. The
supremum on [−1, 1] is bounded by a fixed power of n times the coefficient norm. Indeed
Markov’s inequality preserves half the maximum on a subinterval of length comparable to n−2
and (1) gives such intervals at least inverse polynomial mass. Chebyshev expansion on the
doubled disks costs only another polynomial factor. The variance at either center is bounded
below by the constant polynomial contribution. Jensen’s formula, as for (8), now gives L2 norm
O(log(n + 1)) for the count, since the positive log of the Gaussian coefficient norm has that
bound. The disks cover the omitted interior.
For the exterior from distance 1/n2 to distance 2, use O(log(n + 1)) dyadic intervals with
distances [s, 2s] from either endpoint. In the quadrature basis of Lemma 4, now for µ and
degree n, divide by Q. On the circle of radius s about the interval midpoint each 1/(z − ri ) is
bounded by three times its magnitude at the center. Normalize to variance one at the center.
Jensen’s formula gives bounded L2 count on each interval. For |x| ≥ 3 substitute z = 1/x and
remove the common z factor to obtain denominators 1 − ri z, using radii 1/3, 2/3 at zero. This
proves the assertion by the triangle inequality.
For clarity, the variance per unit length of S exists by (15) at large separations and finite
second moments on unit blocks, summing the absolutely summable block covariances. For
positivity put
Z
√
a L
(3S ′ (t)2 − S(t)2 ) dt,
a = 1/(π 3).
Y =
2 0
Then Cov(Z(L), Y ) = Var Y . Indeed conditioning a centered square U 2 − EU 2 of any Gaussian
linear functional at a crossing at s gives the contribution per unit length a(3
Cov(U, S ′ (s))2 −
√
Cov(U, S(s))2 ). This follows by regressing on the independent normals S(s), 3S ′ (s), fixing the
first at zero and weighting by the absolute second, which changes its second moment to two.
The marked Rice formula applies by truncation, using finite moments. The same expression is
the covariance with the integrand of Y by Gaussian fourth moments. Thus
Var Z(L)
Var Y
a2
≥ lim
=
L→∞
L→∞
L
L
2

Z

lim inf

(9(r′′ )2 − 6(r′ )2 + r2 ) =

R

2
,
15π

using Plancherel. The stationary central limit theorem [6, Theorem 1.5] applies as in Section 4.
Since |In |/n → π, Lemma 12 and the omitted count bound give both conclusions.

6

An exact example with three pairs

The following example makes the shared randomness in (6) explicit. Independently of k fair
signs sj , choose one fair level z ∈ {1, 3}. Put Xj = sj , Yj = −sj . The identity
4z{z(y 2 − 1) + X(y + 1) + Y (y − 1)} = (2zy + X + Y )2 − D(z, X, Y )
10


gives two roots per pair at level three. At level one only the negative signs give roots, two each.
Thus the sum of the predicted counts has variance k 2 /4 + k/2, the two terms being the variance
of the conditional mean and the mean conditional variance. This is a discrete illustration of the
effect. The Gaussian proof in Section 3 uses its own conditional law.
For a polynomial check take w0 = 1 on [0, 1], m = 9, λ = 1, centers 32, 33, 34 and δ = 1/512.
The large centers allow a modest degree. Use the same definitions of R and H and let K be
the polynomial kernel through degree nine for R2 w0 . With B(x) = K(x, 33) form the sixteen
rational polynomials
zR(x)B(x) + δ

X

σsj

j,σ=±1

R(x)
B(aj,σ )
K(x, aj,σ ).
K(aj,σ , aj,σ ) x − aj,σ

Each has nine real roots in (0, 1), the predicted counts within 8δ of the centers and no other
real roots. The companion verifier uses exact Descartes subdivision. For an interval mapped to
(0, 1) apply the rule of signs to (1 + x)15 P (1/(1 + x)), bisecting until every variation is zero or
one and checking all endpoints. It also provides an independent Sturm count.
For a second check use the basis R times the monic orthogonal polynomials, followed by
δR(x)K(x, a)/(x − a) for each node. The ideal Gram diagonal D0 consists of the squared monic
norms followed by K(a, a). All six masses (4) are below 2−31 . With D the actual Gram matrix,
4344410 < 1014

X (D − D0 )2ij
i,j

(D0 )ii (D0 )jj

< 4344411

both before and after spreading each atom by 2−40 i≥1 2−i Ui for independent uniform variables
on [−1, 1]. This law has a smooth density since any finite number of the convolutions can be
taken first. Moments are rational by conditioning on the first uniform variable. The formal file
covers the interpolation and discriminant algebra, finite variance estimates and the discrete law
for all k. The Gaussian laws, estimates on functions and limiting arguments are proved in the
text.
P

References
[1] I. Pritsker. Variance and CLT for real roots of random orthogonal polynomials. Zeros of random
polynomials, AIM Problem Lists, Problem 1.5, 2019 workshop.
[2] J. M. Azaïs and M. Wschebor. Level Sets and Extrema of Random Processes and Fields. Wiley,
2009, Chapters 3 and 6.
[3] Y. Do, H. H. Nguyen, O. Nguyen and I. E. Pritsker. Central limit theorem for the number of real
roots of random orthogonal polynomials. arXiv 2111.09015.
[4] A. Edelman and E. Kostlan. How many zeros of a random polynomial are real? Bull. Amer. Math.
Soc. 32 (1995), 1 to 37.
[5] B. Eichinger, M. Lukić and B. Simanek. An approach to universality using Weyl m functions. arXiv
2108.01629.
[6] L. Gass. Cumulants asymptotics for the zeros counting measure of real Gaussian processes. arXiv
2112.08247.
[7] D. S. Lubinsky and I. E. Pritsker. Variance of real zeros of random orthogonal polynomials. arXiv
2101.06727.
[8] D. S. Lubinsky, I. E. Pritsker and X. Xie. Expected number of real zeros for random linear
combinations of orthogonal polynomials. arXiv 1503.06376.

11
