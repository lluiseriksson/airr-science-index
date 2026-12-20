# The second term in the real zero count of a Kac polynomial

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7Q755FE2R69GDBNJ/](https://airr.science/papers/ARR-2026-7Q755FE2R69GDBNJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7Q755FE2R69GDBNJ/ARR-2026-7Q755FE2R69GDBNJ-v1.pdf](https://airr.science/papers/ARR-2026-7Q755FE2R69GDBNJ/ARR-2026-7Q755FE2R69GDBNJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7Q755FE2R69GDBNJ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave67
- **AIRR-RATING-1.4 Screening:** 6.96/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267q755fe2r69gdbnj.v1](https://n2t.net/ark:/77985/a1arr20267q755fe2r69gdbnj.v1)

## How to Cite

> Lluis Eriksson (2026). The second term in the real zero count of a Kac polynomial. AIRR.SCIENCE, ARR-2026-7Q755FE2R69GDBNJ (v1). https://airr.science/papers/ARR-2026-7Q755FE2R69GDBNJ/

```bibtex
@article{arr_2026_7q755fe2r69gdbnj,
  author  = {Lluis Eriksson},
  title   = {{The second term in the real zero count of a Kac polynomial}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7Q755FE2R69GDBNJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-7Q755FE2R69GDBNJ/},
}
```

## Abstract

For centered coefficients in the domain of attraction of the normal law we prove that the expected number of real zeros minus (2/) n has a finite limit exactly when the variance is finite. Otherwise the excess is asymptotic to a positive universal constant times the logarithm of the capped second moment at the normalizing scale. We evaluate the constant as a strict Jensen gap. For instance, a symmetric tail of probability x^−2 gives an additional 0.149471384 n and then a constant. The same coefficient measures the change in the finite part when variance escapes through many scales. As a result, among smooth positive symmetric densities with the same moments of every order the possible finite parts can contain an interval of any prescribed length.

## Full Text

AIRR.SCIENCE · ARR-2026-7Q755FE2R69GDBNJ v1 [Mathematics] 19 Dec 2026

The second term in the real zero count
of a Kac polynomial
Lluis Eriksson
Abstract
For centered coefficients in the domain of attraction of the normal law we prove that
the expected number of real zeros minus (2/π) log n has a finite limit exactly when the
variance is finite. Otherwise the excess is asymptotic to a positive universal constant times
the logarithm of the capped second moment at the normalizing scale. We evaluate the
constant as a strict Jensen gap. For instance, a symmetric tail of probability x−2 gives an
additional 0.149471384 . . . log log n and then a constant. The same coefficient measures the
change in the finite part when variance escapes through many scales. As a result, among
smooth positive symmetric densities with the same moments of every order the possible
finite parts can contain an interval of any prescribed length.

1

The threshold for a constant term

Let X0 , X1 , . . . be independent copies of a nonconstant centered real variable X. Write Nn for
P
the number of real zeros, with multiplicity, of Pn (x) = nj=0 Xj xj . Assign zero to the identically
zero polynomial. Put
V (b) = E min(X 2 , b2 ),

m(b) = b2 /V (b),

p(b) = m(b)P(|X| > b),

m(bs ) = s.

(1)

We use the inverse only for large s. Our hypothesis is p(b) → 0. This is the classical normal
domain of attraction criterion [4], equivalently slow variation of V . Indeed d log V = 2p d log b
almost everywhere, and V (b) − V (b/2) ≥ 3b2 P(|X| > b)/4. The ordinary truncated second
moment E[X 2 1|X|≤b ] is V (b)(1 − p(b)). In particular m is eventually strictly increasing and
bs = s1/2+o(1) .
Yen Do asked for the term following (2/π) log n and a formula for it in Problem 1.3 of the
AIM list [1]. The printed question has no tail or centering condition. We use the hypotheses
of the leading term theorem of Ibragimov and Maslova [5]. Even in this class the proposed
constant need not exist.
Theorem 1. Let T be exponential of mean one and set
)
2(
log 2 − E log(1 + (1 − T )2 ) = 0.14947138402103173 . . . .
π
Under the above hypotheses,

κ=

2
log n + CX + o(1)
π
2
ENn = log n + (κ + o(1)) log V (bn )
π
ENn =

(2)

if EX 2 < ∞,

(3)

if EX 2 = ∞.

(4)

More precisely the remainder after subtracting both (2/π) log n and κ log V (bn ) is
Z bn

OX 1 +
b∗

db
p(b)2
b

!

(5)

for any sufficiently large fixed b∗ . It converges if the integral to infinity is finite. Formula (19)
below gives CX by an absolutely convergent series of expected counts.
1


Since E(1 − T )2 = 1, strict concavity gives κ > 0. For a concrete counterexample take an
independent fair sign times U −1/2 with U uniform on (0, 1). Then V (b) = 1 + 2 log b for b ≥ 1
and p = 1/V there. Thus V (bn ) = 1 + log n + log V (bn ) ∼ log n, and
ENn =

2
log n + κ log log n + C + o(1).
π

The same expansion, with its own constant, holds for a purely discrete example. Give |X| mass
3/4j+1 at 2j for j = 0, 1, . . . and use a fair sign. For 2r ≤ b < 2r+1 we have
V (b) = 3(r + 1)/4 + b2 /4r+1 ,

p(b) = b2 /(4r+1 V (b)).

Thus p(b) = O(1/ log b) and V (bn ) ∼ 3 log n/(8 log 2). In both examples the coefficient of
log log n is the same. Every finite variance suffices in (3), even with no logarithmic improvement
in the moment.
Theorem 2. For each L > 0 there is a family of laws with identical moments of all orders,
mean zero and variance one, for which the range of CX contains an interval of length L. One
can restrict to symmetric, strictly positive, infinitely differentiable densities.
Relation to earlier work. Do, Nguyen and Vu [2] proved existence for important discrete
and continuous classes. Lam and Nguyen [6] proved it for all centered laws with a finite moment
of some order above two. Their Corollary 1.4 expresses the constant using the infinite series.
Their Question 1.7 asks whether the moments give it. Theorem 2 rules this out even with no
atom at zero. Our extension concerns the endpoint, the divergent correction and the size of the
variation left by all the moments. We use the same interior and boundary distinction as [6].
The control of microscopic counts by analytic bounds and small ball estimates is also related to
Michelen and Yakir [8]. We give details since a small error on each of order log n intervals can
change the answer.
Method. At distance 1/s from the circle there are roughly s relevant coefficients. Changing
their common variance has no effect on a Gaussian count. We subtract this change before
estimating the comparison error. Keeping the response to a single coefficient and bounding the
cost of two replacements gives a quadratic remainder. Integrating the single response over the
scales of one coefficient gives (2). The same argument applies uniformly to sequences of laws
with bounded variance and a nondegenerate weak limit.

2

Estimates on one interval

Write Y = |X| and define
D(b) = m(b)Ew(Y /b),

w(z) = min(z 3 , z)

(z ≥ 0).

(6)

We will switch between s and b = bs repeatedly. The reason for using the capped moment in
(1) is the exact identity
E min((X/bs )2 , 1) = 1/s.
This allows a Taylor comparison with a normal of variance 1/s even when EX 2 is infinite.
Its error per variable is controlled by D(bs )/s. Unless stated otherwise, the estimates on a
single interval hold for a fixed law as above, or uniformly for a weakly convergent sequence
of nonconstant centered laws of uniformly bounded second moment with a nonconstant limit,
including that limit. The limit in this second setting is centered. Constants can depend on the
sequence. In this setting c ≤ V (b) ≤ C and 1 − p(b) ≥ c for all large b, by mass in a bounded

2


annulus. For a fixed law the logarithmic derivative of V tends essentially to zero. Consequently,
in either setting, for b′ ≥ b large,
V (b′ )/V (b) ≤ C(b′ /b)1/4 ,

c≤

d log m
= 2(1 − p) ≤ 2
d log b

a.e.

(7)

In particular bs ≤ Cs4/7 , and D(bs ) is comparable at scales differing by a factor at most two.
For M large, n ≥ M , and σ ∈ {1, −1} consider
−v/M
F (v) = b−1
),
M Pn (σe

1/2 ≤ v ≤ 1.

We allow n = ∞ for the series on the open unit disk, which converges there almost surely
by EY < ∞. When M ≤ n ≤ 2M we also use the edge interval 0 ≤√v ≤ 1. Denote either
interval by I. Let F g be the Gaussian reference with coefficients Gj / M in place of Xj /bM ,
where the Gj are independent standard normals. A tilde adds M −1/8 (A + Bv) with two further
independent standard normals. All statements apply to either sign.
Lemma 3. On a fixed complex neighborhood of I, the suprema of these four functions and
of their first two derivatives have bounded moments of order 3/2. Take either a fixed number
of distinct evaluations on [1/2, 1], a single value at any point in I, or the pair of value and
derivative there. For the corresponding vector Z of dimension d,
sup P(|Z − a| ≤ r) ≤ Cd (r + M −1/4 )d .

(8)

a

Constants for distinct evaluations may depend on their locations. These estimates allow any
mixture of the two types of independent coefficients and deletion of up to two indices.
Proof. Write b = bM . Center the summands truncated at Y ≤ b. Their variances after division
by b are at most 1/M . The centered remainder has absolute moment of order q = 3/2 at most
C/M , since
M P(Y > bz) ≤ Cz −7/4
(z ≥ 1)
by (7). For centered independent variables the q moment of their sum is bounded by 2q times
the sum of their q moments. Indeed subtract independent copies by Jensen, randomize signs
of the differences and bound the conditional q moment by the second moment to power q/2.
On a slightly enlarged region the deterministic weights and their fixed derivatives are bounded
by Ce−cj/M , using j ≤ 2M at the edge. This proves pointwise bounds, and integrating on
enclosing contours gives the supremum bounds by Cauchy’s formula.
Let aj be the vector of weights, without the normalization or sign. In 0 ≤ j ≤ M at least
cM projections on any unit vector have absolute value at least c. Indeed the corresponding
continuous functions of u = j/M are independent exponentials, or e−vu and −ue−vu . A single
evaluation gives one strictly positive exponential. Their Gram matrix on [0, 1] is uniformly
positive by compactness, and the Riemann sums converge uniformly. All weights are bounded.
For the characteristic function ϕ of X and small |h| > 0,
1 − |ϕ(h)|2 ≥ ch2 V (1/|h|).
To see this use 1 − cos(h(X − X ′ )) for an independent copy. Restrict X ′ to a bounded set and
2|X ′ | ≤ Y ≤ 1/(2|h|). This gives the bound for unbounded V by slow variation and p → 0.
For bounded variance use two separated bounded sets of positive probability, uniformly in the
sequence setting. Thus for 1 ≤ |t| ≤ M 1/4 , independence and (7) give
|ϕZ (t)| ≤ C exp(−c|t|7/4 ).

(9)

Indeed |t|/b → 0 uniformly, and on the selected indices each loss is at least c|t|7/4 /M , also for
Gaussian indices. The affine noise can only help. For (8) majorize the ball indicator by a scaled
nonnegative integrable function with Fourier support in the unit ball before scaling, for instance
a suitably dilated product of squared sinc functions times a constant. Use radius r + M −1/4
and Fourier inversion.
3


Lemma 4. Write N (f, J) for the zero count of f on an interval J, with the convention above.
The four counts on I have uniformly bounded second moments. On any subinterval J ⊆ I with
any endpoint convention, the expected counts for F and Fe differ by O(M −η ) for some absolute
η > 0. This holds also for the Gaussian comparison.
Proof. Choose 32 distinct centers in (0.70, 0.75). About each, disks of radii 0.4, 0.5 cover I in
the bulk and lie in the right half plane. At the edge use radii 1, 2. The supremum estimate of
Lemma 3 applies on all these disks. Jensen’s inequality for zeros implies that if there are at
least k zeros, either a supremum exceeds eak or all center values have modulus at most e−ak ,
for a sufficiently small fixed a > 0. Hence
P(N ≥ k) ≤ C(e−ck + M −8 ).
This suffices up to k = M 2 .
For larger k, a finite sum with affine noise has at most n + 1 zeros unless identically zero,
by differentiating twice and applying Rolle’s theorem with multiplicities to the exponential
sum (the second derivative is a polynomial with zero constant term in e−v/M , with the affine
case immediate). Thus we need only consider n ≥ k − 1 or n = ∞. At one center v0 select
indices j = 0, H, 2H, . . . up to δk, with H = ⌈C0 M ⌉. Each coefficient before normalization has
a fixed positive chance of being a fair choice between two values separated by at least d > 0
and at most D0 < ∞. This follows by extracting equal masses on two separated bounded sets,
sampling one value on each and tossing a coin. Use independent extractions. Choose C0 so
P
D0 l≥1 e−0.70lC0 < d/2. Condition on everything except the activated coins. The first differing
√
coin separates any two sums by at least (d/2)e−v0 δk/M /bM for the original law, with M for
the Gaussian. Taking δ small this exceeds 2e−ak for k > M 2 and large M . Averaging the
reciprocal number of coin strings bounds the probability by Ce−ck/M . Its contribution to the
second moment above M 2 is bounded uniformly.
For stability set r = M −1/16 . Except with probability O(M −c ), the perturbation has C 1
norm less than r and the original C 2 norm is at most r−1/2 by Lemma 3. A change of count
requires an endpoint value of size at most r or a simultaneous value and derivative of size at
most r somewhere, by linear interpolation and persistence of simple zeros. The latter event
forces both to have size at most 2r on some grid point of mesh r3/2 . By (8) the probabilities cost
O(r + r−3/2 r2 ). The Cauchy Schwarz inequality and the second moment bound therefore give
the assertion with η = 1/64. Indeed the exceptional probabilities from the two norm bounds are
O(r3/2 + r3/4 ), and the grid costs O(r1/2 ). This argument also covers singleton intervals.
Fixed interior intervals. On [−R, R], 0 < R < 1, the original polynomial counts converge
in mean to those of the infinite series for a fixed law. We record details also for continuity
in law. Choose x0 > 0 with R + 2x0 < 1. Use Jensen disks centered at x0 with radii strictly
between R + x0 and 1 − x0 . The supremum has bounded first moment by absolute summation.
The same coin argument with fixed spacing and weights xj0 gives an exponential tail for the
counts, uniformly in the sequence setting. It also excludes a root at any fixed x with 0 < |x| < 1
for the series.
For completeness, simplicity away from zero follows from an order argument. On the positive
axis a root of order l ≥ 2 is a stationary zero of the derivative of order l − 2, which is strictly
convex or strictly concave on a small closed rational interval about the root since the derivative
of order l does not vanish there. Its minimum or maximum is zero. Fix l, the interval and the
choice of extremum. Extract coins at arbitrarily many indices j ≥ l as before. Increasing any
activated coefficient strictly increases this extremum, since its weight has positive minimum on
the interval. The event that the extremum equals
zero is an antichain of coin strings. With
( h )
h coins its conditional probability is at most 2−h ⌊h/2⌋
by the maximal chain count. Letting
the number of trials grow proves the claim. On the negative axis use P∞ (−x) and reverse odd
choices. This gives a direct real variable argument for the simplicity needed here, cf. [7, 6].
4


Couple weakly convergent laws by common uniform quantiles independently at each index.
On compact subdisks the series then converge in probability uniformly by the uniform first
moment bound on coefficients and truncation. For a fixed law the partial sums converge almost
surely. When the atom probabilities at zero converge as well, the indicators of zero coefficients
converge in probability in this coupling, since the endpoints of the zero quantile intervals
converge. Indeed the mass near but distinct from zero is uniformly small in the limit as the
neighborhood shrinks. The finite order at zero consequently stabilizes in probability. Factoring
it out leaves a function nonzero at zero. Simplicity, conjugation and uniform integrability now
give convergence of expected counts on compact real subintervals with fixed endpoint choices,
including at the origin.

3

The cost of two replacements

For the bulk put s = M/v and u = j/s. At a point v change coordinates from a function f and
its derivative to
Zf =

√ bM
(f, f + 2vf ′ ),
2
bs

(a(u), d(u)) = h(u) =

√

2e−u (1, 1 − 2u).

(10)

j
Thus the
Gaussian comparison use the
p individual vectors for F are σ h(j/s)Xj /bs . For the
√
factor M/s instead of bM /bs so the increments use Gj / s. These transformations have
uniformly bounded norms and inverses. At the edge simply take (f, f ′ ), s = M , with weights
(e−vj/M , −(j/M )e−vj/M ), j ≤ n ≤ 2M .
R
For a vector with smooth density q write R(q) = |y|q(0, y) dy, using also the law or the
vector as argument. For a smoothed function the expected count is the integral of R(Zf ) against
dv/(2v) in the bulk, or dv at the edge. This follows directly by conditioning on everything
except the affine intercept and applying change of variables on the intervals of monotonicity
of the remaining function. The intercept has a density, so endpoints and critical values have
zero probability. At a zero the second coordinate of (10) is the derivative of the first times 2v.
Continuity of the scalar factor suffices at such points. This accounts for the factor even if the
normalization varies with v.

Lemma 5. In either coordinate system let Z be the sum of any mixture of the stated independent
increments with at most two indices removed, plus independent centered Gaussian noise of
covariance comparable to M −1/4 times the identity. Then
fZ (x) = R(Z + x),

|∂ α fZ (x)| ≤ C(1 + |x|)

(|α| ≤ 6).

Proof. The proof of Lemma 3 works unchanged with the new weights, since s/M ∈ [1, 2] and
both normalizations change by bounded factors. The density q has bounded derivatives of
every fixed order. Indeed (9) controls the Fourier integral up to M 1/4 and the noise contributes
exp(−cM −1/4 |t|2 ) beyond. The moment of order 3/2 stays bounded.
Here are details on the weighted restriction to a line. For z ∈ R2 let H(z) be the mass of its
unit disk. For |α| ≤ 6,
|∂ α q(z)| ≤ CH(z)9/10 .
Convolve with a smooth kernel supported in a disk of radius δ ≤ 1, of integral one with vanishing
moments of degrees 1 through 79, obtained for example by a linear combination of distinct
dilates of one bump by Vandermonde inversion. Taylor expansion of the derivative gives an
error Cδ 80 , and differentiating the kernel gives Cδ −8 H(z). Take δ = H(z)1/88 , or pass to zero
if necessary. Uniformly in u,
Z

(1 + |y|)3/2 H(u, y) dy ≤ C.

5


Hölder’s inequality thus bounds (1 + |y|)H(u, y)9/10 dy since (1 − (3/2)(9/10))10
= −7/2. The
R
same bounds with disk radius two dominate local translations. Differentiating |y|q(−x1 , y −
x2 ) dy proves the lemma.
R

Write b = bs , ∆ = D(b) + s−1/2 . For a deterministic vector hj including the sign and
|hj | ≤ Ce−cj/M =: wj , let
√
Tj f (x) = Ef (x + hj X/b) − Ef (x + hj G/ s).
Here and below G is standard normal. Use ∥f ∥k = max|α|≤k supx |∂ α f (x)|/(1 + |x|).
∥Tj f ∥k ≤ Cwj

∆
∥f ∥k+3 .
s

(11)

Indeed, for each derivative subtract the constant and linear terms using centering. With z = X/b,
also subtract 12 min(z 2 , 1)∂h2j f and for the normal subtract G2 ∂h2j f /(2s). The expectations of
these subtractions agree. For |z| ≤ 1 Taylor’s bound costs Cwj3 |z|3 after the norm factors. For
|z| > 1 the linear growth bound costs C(1 + wj |z|), which alone is insufficient for small wj . If
wj |z| < 1 use the first derivative for the difference and bound the clipped quadratic by Cwj2 . If
wj |z| ≥ 1 absorb the constant. Thus the cost is Cwj |z| throughout that tail. For the Gaussian
√
√
use ordinary Taylor expansion with cost Cwj3 E[(|G|/ s)3 (1 + wj |G|/ s)]. This proves (11).
Proposition 6. In either system let ZX , ZG denote the full sums using respectively the original
and normal increments with the same Gaussian noise as in Lemma 5. With ZG,bj omitting index
j,
X
R(ZX ) − R(ZG ) =
Tj fZ (0) + O(∆2 ) = O(∆).
(12)
G,j

b

j

Proof. Order the indices increasingly. For a finite sum write Aj and Bj for expectation over
the original and Gaussian variable at index j, acting on a function of all coordinates. Products
mean iterated expectation. With Tj = Aj − Bj on this product, the exact difference is
Y
j

Aj −

Y

Bj =

X

j

Tj

j

Y

Bi +

i̸=j

X

Y

Tj Tk

j<k

i<k, i̸=j

Y

Bi

Ai .

i>k

Indeed replace coordinates from the left, and at each difference telescope the remaining original
suffix once more. On a function of the sum the differences act by the translations in (11).
Take as that function the translated response of the Gaussian noise. Every pair term is then
Tj Tk fZ (0) with those two indices removed. Lemma 5 and two applications of (11) bound their
P
sum by C( j wj ∆/s)2 . Independence and integration against the noise justify the translation
identities. For infinite sums first truncate beyond M , then pass to the limit. The tails vanish in
L1 for fixed M , and convolution with the fixed Gaussian noise gives a continuous response of at
most linear growth. The estimates are uniform in the truncation.

4

Passing from polynomials to a series

Let G(2) have two independent standard normal coordinates. Its translated response is
2

f (x, y) = R(G(2) + (x, y)) = π −1 e−x /2 H(y),

H(y) =

E|G + y|
.
E|G|

2

In particular H(0) = 1, H ′ (0) = 0, H ′′ (y) = e−y /2 . Define
K(z) =

1
2

Z ∞

[f (zh(u)) − f (0, 0)] du.

0

6

(13)


The identities 0∞ hhT du = I2 and ∇2 f (0, 0) = π −1 diag(−1, 1) cancel the quadratic term.
Evenness and Taylor expansion then give K(z) = O(z 4 ) at zero. At infinity K(z) = O(|z|) by
|f (x, y) − f (0, 0)| ≤ C(|x| + |y|).
Let Bσ (M, n) denote the expected count difference from the Gaussian polynomial on
x = σe−t , 1/(2M ) ≤ t < 1/M . The definition extends to a subinterval by restricting t. In
integrals below the corresponding s = 1/t range is understood. Write ∆s = D(bs ) + s−1/2 .
R

Lemma 7. For n ≥ M and M large, uniformly on these intervals with η = 1/64,
Bσ (M, ∞) =

Z 2M
M

ds
sEK(Y /bs ) + O M −η +
s

(

Z 2M
M

)

|Bσ (M, n) − Bσ (M, ∞)| ≤ C M −η + min{∆M , e−cn/M } .

ds
∆2s
s

!

,

(14)
(15)

At the edge 0 ≤ t < 1/M , M ≤ n ≤ 2M , the expected count difference is O(M −η + ∆M ),
including for any subinterval.
Proof. Smooth by Lemma 4. In the bulk choose noise in both coordinate systems as induced
by Fe . For the reference Gaussian this changes its natural smoothed covariance by O(M −1/4 ),
costing as much in response. Indeed its covariance without noise is uniformly positive and
bounded by the projection argument, and on this compact range the Gaussian density and
derivatives vary smoothly with covariance, with derivatives bounded by a fixed polynomial
2
times Ce−c|x| . In particular the translated response varies Lipschitz continuously in ∥·∥3 . The
edge claim and the ∆M bound in (15) follow from Proposition 6. For the exponential bound
add back the missing tail in the smoothed sum. It has first absolute moment O(e−cn/M ) by
the truncation and centering proof of Lemma 3. For a deterministic tail z, Lemma 5 gives
|fZ (z) − fZ (0)| ≤ C|z| using derivatives for |z| ≤ 1 and growth otherwise. Apply this to both
laws.
For the infinite sum in the bulk, ZG,bj has covariance I2 + O(M −1/4 ) uniformly in j, by a
Riemann sum with integrable derivative. In (12) we may therefore replace every translated
response by f , at total cost O(M −1/4 ∆s ) by (11). The Gaussian terms
X [
√
]
E f (h(j/s)G/ s) − f (0, 0)
j≥0

are O(1/s) by the quadratic cancellation, the same Riemann estimate and a fourth order
remainder (the bound by C|x|4 after quadratic subtraction also holds for large vectors). The
signs disappear by evenness. To pass to the integral for the original terms, observe that
Z ∞

|∂u f (zh(u))| du ≤ C min(z 2 , |z|).

0

Indeed a′ = −a, so the derivative of the Gaussian factor costs at most C min((za)2 , 1) multiplied
by 1 + C|zd|. Also |H ′ (zd)| ≤ C min(1, |zd|). The expected Riemann error for the sum is
O(1/s) by (1) and the tail bound in Lemma 3. The factor 1/2 in (13) now comes from
|dv|/(2v) = |ds|/(2s).
We next record a useful tail estimate. For b ≥ b∗ large,
(

p(b) ≤ D(b) ≤ C

b∗
+
b

Z ∞

e

−| log(t/b)|/2

b∗

dt
p(t)
.
t
)

Indeed, by integrating the increasing function w against the tail,
D(b) =

3
bV (b)

Z b
0

t2 P(Y > t) dt +
7

b
V (b)

Z ∞
b

P(Y > t) dt.

(16)


Use monotonicity on the first integral and (7) on the second. In particular D(b) → 0 for a fixed
law. For q = 1, 2 and B ≥ b∗ ,
Z B

D(b)

q db

b

b∗

≤C 1+

Z B

p(b)

q db

b

b∗

!

.

(17)

This follows by Jensen and integration, since p ≤ 1 beyond B and the kernel has an integrable
first moment.
Let Aσ be the expected count difference between the two infinite series on 0 < σx ≤ e−1 ,
and a0 = P(X = 0). For m0 = 2⌊log2 n⌋ ,
X
a0
+2
Aσ +
1 − a0
σ=±1
(

ENn − ENng =

)

X
k≥0: 2k <m

Bσ (2k , ∞) + o(1).

(18)

0

Here Nng denotes the Gaussian count. To verify the formula, reversal of coefficients gives
identical expectations in the exterior and in the punctured interior. Roots at ±1 have expected
multiplicity o(1) by the singleton estimate of Lemma 4. At zero the initial run of zero coefficients
gives the displayed geometric mean in the limit. The edge contributes o(1) to the difference
by Lemma 7. For fixed k use compact convergence. The smoothing errors are summable on
the remaining blocks, with arbitrarily small tail. In (15) the other errors tend to zero in sum
by dominated convergence indexed by log2 m0 − k, using the exponential bound and ∆M → 0.
This proves (18).
For clarity the Gaussian constant in our convention is
2
log 2 +
π
[

Cg =

Z ∞ (q

u−2 − sinh−2 u −

0

1u>1
u

)

]

du .

Indeed
the Gaussian formula of [3] gives ENng as 2/π times the integral over t > 0 of
q

sinh−2 t − l2 sinh−2 (lt) for l = n + 1, since the variance of j under weights proportional
to e−2jt , 0 ≤ j ≤ n, equals
n
)
X
1(
1 d2
−2jt
−2
2
−2
log
e
=
sinh
t
−
l
sinh
(lt)
.
4 dt2
4
j=0

The intensity in t is the square root of this variance divided by π, with four equal contributions
by reversal and symmetry. Subtract 1t>1/l / sinh t, whose integral is log(2l) + o(1). With u = lt
p
the difference is bounded by u−2 − sinh−2 u below one and 1/ sinh u above it. Dominated
convergence gives ENng =
(2/π) log n + Cg + o(1).
R
For finite variance, b∞
p d log b < ∞. Since |K| ≤ Cw on the positive axis, (17) and (14)
∗
prove absolute convergence in
X
X
a0
CX = Cg +
+2
Aσ +
Bσ (2k , ∞) .
1 − a0
σ=±1
k≥0
(

)

(19)

This proves (3). The next step evaluates the response that is no longer absolutely summable
for general V .

5

A Jensen gap from a single coefficient

Lemma 8. The absolutely convergent integral J =

R∞
0

K(z)z −3 dz equals κ/8.

Proof. Set r = 1 − 2u, so d = ar. For a fixed r define
Z ∞[

L(r) =

−v 2 /2

e
0

]

r2 − 1 2
dv
H(rv) − 1 −
v 1v<1 3 .
2
v
8


Writing c0 =

R ∞ −v2 /2
(e
−1

v<1 ) dv/v gives

0

L′′ (r) = c0 − 21 log(1 + r2 ),

L′ (0) = 0,

L(0) = − 41 − c0 /2.

For the first identity dilate the Gaussian in the integral of H ′′ by
integration by parts gives
Z ∞

2

−v 2 /2

(e
ϵ

dv
e−ϵ /2 − 1 1
− 1) 3 =
−
v
2ϵ2
2

Z ∞

2

e−v /2

ϵ

√

1 + r2 . For the last,

dv
.
v

Adding 12 log(1/ϵ) and taking the limit gives the stated value. Taylor’s estimate at zero and
Gaussian decay at infinity justify differentiation on compact r ranges.
Inside (13) first subtract a2 (r2 − 1)z 2 1z<1 /(2π) from the bracket, which integrates to zero
in u. This permits Fubini, by the integrable bound Cz 4 |h|4 for the bracket at z < 1 and Cz|h|
above. The substitution v = az changes the cutoff to v < a, yielding
Z ∞

2πJ =
0

(

)

a2 L(r) − 12 (r2 − 1) log a du.

(20)

Under a2 du the variable r has law R = 1 − T , so ER = 0, ER2 = 1, RER3 = −2. As 2 log a =
log 2 + r − 1, the cutoff change contributes 1/2 to (20). Put Q(r) = 0r (r − x) log(1 + x2 ) dx.
Thus
2πJ = 14 − 12 EQ(R).
Two integrations by parts against er−1 dr on r ≤ 1 give
EQ(R) = Q(1) − Q′ (1) + E log(1 + R2 ) = 21 − log 2 + E log(1 + R2 ).
Here Q(1) − Q′ (1) = − 01 x log(1 + x2 ) dx. This proves the formula.
R

Summation without regularity of the tail. For z > 0 let
L0 (z) = K(z) − 2J1z>1 ,

W (z) = z 2

Z z

dy
L0 (y) 3 ,
y
0

W (0) = 0.

By Lemma 8 the integral to infinity vanishes. Using either end shows |W (z)| + |L0 (z)| ≤ Cw(z),
and zW ′ (z) = 2W (z) + L0 (z) almost everywhere. Put U (b) = m(b)EW (Y /b). With dots
denoting derivatives in log b,
|U | ≤ CD,

U̇ = −2pU − mEL0 (Y /b),

mEK(Y /b) = 2Jp − U̇ − 2pU.

(21)

Local absolute continuity follows by integration of the derivative bound on compact scale ranges
using EY < ∞. Atoms at the moving cutoff cause no extra term because W is continuous there.
In particular |U̇ | ≤ CD. Since d log m = 2(1 − p) d log b,
mEK(Y /b) d log m = 2J d log V − 2 dU + E(b) d log b,

|E(b)| ≤ CD(b)2 .

(22)

Indeed the error is −4Jp2 + 2pU̇ − 4p(1 − p)U . Keeping the derivative separate avoids
differentiating any tail probability.
Combining (18), (14) and (22) proves (5) by (17). There are four contributions, each with
coefficient 2J. Replacing m0 by n in the logarithm of V costs o(1) by (7) and p → 0. When p
is square integrable inRlog b, all the error series converge absolutely and U tends to zero. In
general, if V diverges, bB∗ p2 d log b = o(log V (B)) by p → 0. This proves Theorem 1.

9


6

How far can the constant move with all moments fixed?

A consequence of the proof is a uniform estimate for the tail in (19). Put S = 2k , B = bS , and
write vX = EX 2 < ∞. In the bounded variance sequence setting we have, for either sign,
X

Bσ (2j , ∞) = 2J log

2j ≥S

vX
+ O S −η + D(B) +
V (B)
(

Z ∞

D(b)2

B

db
.
b
)

(23)

This follows directly by summing (14) and (22), since U tends to zero for each law. The constant
in the bound is common to the sequence. Moreover,
Z ∞

D(b)
B

[
]
db
≤ CE Y 2 min(1, Y /B) .
b

Indeed V is bounded below and integrating b2 w(Y /b) from B gives at most 2Y 2 min(1, Y /B) in
logarithmic measure. The same expectation bounds supb≥B D(b) up to a constant.
Proposition 9. Suppose centered laws Xi converge weakly to a nonconstant X, EXi2 → v < ∞
and P(Xi = 0) → P(X = 0). Write Di for (6) of Xi . If
lim lim sup sup Di (b) = 0,

B→∞

i→∞

(24)

b≥B

then
lim CXi = CX + κ log

i→∞

v
.
EX 2

In particular CXi → CX if the second moments converge to EX 2 .
Proof. For fixed sufficiently large S, the inverses bS,i converge to bS , by convergence of capped
expectations at fixed arguments,
near the limiting inverse.
√ monotonicity and strict increase
2
They are uniformly at least c S. In (23) the integral of Di is bounded by the supremum
of Di there times a common bound for the integral of Di . Hence all errors tend to zero in
the successive limits of (24). The remaining finite part in (19) converges for fixed S by the
compact argument of Section 2. Sending S to infinity proves the claim. In the last case uniform
integrability of the squares gives (24).
Producing the gap. Fix 0 < v0 < 1. Start with a centered Gaussian of variance v0 . Let Z
have a smooth symmetric density supported where 1 < |Z| < 2 and let d2 = EZ 2 . For each
large i replace a fraction
qj =

1 − v0
,
i(d2 A2j − v0 )

Aj = 2i+j ,

1≤j≤i

of the original probability by the law of Aj Z, for each j. The remaining Gaussian weight is
P
1 − j qj . The resulting law has variance one and converges weakly to the starting Gaussian.
The contribution of the added components to Di (b) for large b is at most
i
CX
min(Aj /b, b/Aj ) ≤ C ′ /i.
i j=1

The Gaussian contribution satisfies (24) as well. Since multiplying coefficients by a common
nonzero scalar preserves the zeros, the constants converge to Cg + κ log(1/v0 ). By choosing v0
small and then i large we have two smooth strictly positive symmetric laws of variance one with
all moments and with constants differing by more than L + 1. The second law is the standard
Gaussian.

10


Repairing all higher moments. We show that any such pair µ, ν can be approximated
simultaneously by two laws sharing all moments. Use positive measures on magnitudes and
restore independent fair signs. For a measure P let Sa P be its dilation by a. Starting at
(P0 , Q0 ) = (δ1 , 0) iterate
Pr+1 = S2 Pr + 2r Qr ,

Qr+1 = S2 Qr + 2r Pr .

(25)

The difference of moments of order j at stage k equals
Y

(2j − 2r ).

0≤r<k

Thus every lower moment agrees and the moment of order k differs by a strictly positive
number gk . Multiplying all locations by an independent smooth variable in (1, 2) preserves
these properties and multiplies gk by its moment of order k.
Fix ϵ > 0. Work successively at even orders k = 4, 6, . . .. If the current discrepancy at k has
magnitude a > 0, dilate this smoothed pair by a common Hk and multiply both measures by
a/(Hkk gk′ ), where gk′ is the smoothed gap. Add them to the two current measures in the order
canceling the discrepancy. All lower moments stay matched. Choose Hk larger than k and so
large that each addition has absolute moments of every integer order from zero through k − 1
at most ϵ2−k . This is possible by the powers of Hk . Skip zero discrepancies.
The sums are locally finite additions of smooth densities, with all moments finite since for
each order all but finitely many additions have summable moments. Their masses and second
moments coincide across the pair and lie between 1 and 1 + ϵ. Restore signs, divide by the
common mass and rescale to variance one. The two positive densities have identical moments.
As ϵ ↓ 0 they converge weakly to the original pair with convergence of second moments and no
atoms at zero. Proposition 9 preserves the strict gap above L for small ϵ. Along the segment of
mixtures of the resulting pair all moments remain fixed and the constant is continuous by the
same proposition. The intermediate value theorem proves Theorem 2.

7

An exact enclosure

The sign in Theorem 1 is independent of numerical evaluation. For the size, integration by
parts gives
Z
1−t
4 ∞ −t
dt.
κ=
e
π 0
1 + (1 − t)2
Here is a rational certificate for
14947138402103173 < 1017 κ < 14947138402103174.

(26)

Discard t > 48 at cost at most (3/8)48 /2 in the integral since e > 8/3. Split [0, 48] into 96 equal
cells. For center c = (2j + 1)/4, 0 ≤ j < 96, write t = c + x, h = 1/4. Use the polynomial
P
k
P (x) = 18
k=0 (−x) /k! and integrate
P (h)2j+1 P (x) ℜ

35
X

xk
(1 − c + i)k+1
k=0

(−h ≤ x ≤ h).

The exponential error for |x| ≤ h is at most a = 2h19 /19!. Since 0 < P (h) < 1, the center error
is at most 191a. The complex geometric error is at most b = h36 /(1 − h) and the partial sum has
modulus at most 4/3. Thus a pointwise allowance of 400a + 2b suffices by changing the center
first, the exponential next and the rational factor last. Integrate monomials exactly. Bound
π = 16 arctan(1/5) − 4 arctan(1/239) by consecutive alternating sums of lengths 16 and 17.
These instructions give (26) by rational comparison. The rational verifier evaluates the integrals
11


directly. An independent integer calculation in Lean puts y = 4x, so that the rational factor
times dx becomes the real part of dy/(3 − 2j + 4i − y). It uses Horner evaluation and rounds each
resulting polynomial integral down in units of 10−25 . The sum is 1173945504905930241722592
units. The truncation allowance above is less than 288948 units, with fewer than 96 further units
lost to rounding. Lean also checks the finite replacement identity and the moment construction
(25). The analytic, probability and approximation arguments are proved in the text.

References
[1] Y. Do. Problem 1.3, subleading order for the expected number of real roots. Zeros of
random polynomials, American Institute of Mathematics, 2019. AIM problem list.
[2] Y. Do, H. Nguyen and V. Vu. Real roots of random polynomials: expectation and repulsion.
Proc. Lond. Math. Soc. 111 (2015), 1231 to 1260. arXiv 1409.4128.
[3] A. Edelman and E. Kostlan. How many zeros of a random polynomial are real? Bull. Amer.
Math. Soc. 32 (1995), 1 to 37.
[4] W. Feller. An Introduction to Probability Theory and Its Applications, volume II, second
edition, Wiley, 1971, Chapter XVII.
[5] I. A. Ibragimov and N. B. Maslova. On the expected number of real zeros of random
polynomials I. Coefficients with zero means. Theory Probab. Appl. 16 (1971), 228 to 248.
doi 10.1137/1116023.
[6] P. Lam and O. Nguyen. On the first nonuniversal term in random polynomial real zeros.
2025. arXiv 2509.12170.
[7] M. Michelen and O. Yakir. Limit law for root separation in random polynomials. 2025.
arXiv 2505.02723.
[8] M. Michelen and O. Yakir. A simple proof of local universality for roots of Kac polynomials.
2026. arXiv 2511.21455.

12
