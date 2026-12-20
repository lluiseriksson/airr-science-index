# Two-Sided Bounds for the Random Plane Wave Nodal Count and a Sharp Circle Criterion

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5EYKERMBNP98WVZJ/](https://airr.science/papers/ARR-2026-5EYKERMBNP98WVZJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5EYKERMBNP98WVZJ/ARR-2026-5EYKERMBNP98WVZJ-v1.pdf](https://airr.science/papers/ARR-2026-5EYKERMBNP98WVZJ/ARR-2026-5EYKERMBNP98WVZJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5EYKERMBNP98WVZJ` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Spectral Geometry and Probability, Formal verification
- **Keywords:** Jean Bourgain open problems, P318, Spectral Geometry and Probability, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265eykermbnp98wvzj.v1](https://n2t.net/ark:/77985/a1arr20265eykermbnp98wvzj.v1)

## How to Cite

> Lluis Eriksson (2026). Two-Sided Bounds for the Random Plane Wave Nodal Count and a Sharp Circle Criterion. AIRR.SCIENCE, ARR-2026-5EYKERMBNP98WVZJ (v1). https://airr.science/papers/ARR-2026-5EYKERMBNP98WVZJ/

```bibtex
@article{arr_2026_5eykermbnp98wvzj,
  author  = {Lluis Eriksson},
  title   = {{Two-Sided Bounds for the Random Plane Wave Nodal Count and a Sharp Circle Criterion}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5EYKERMBNP98WVZJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-5EYKERMBNP98WVZJ/},
}
```

## Abstract

For the isotropic monochromatic plane wave, we bound the expected number of nodal domains per unit area, multiplied by 4, between 0.02628 and 0.18856. For the lower bound we count critical points surrounded by a circle of opposite sign. We prove that the center is a strict global extremum in the disk up to the sharp radius j₁,1. The proof uses a positive Helmholtz kernel in six dimensions. A decomposition of the Gaussian law of four angular modes gives a weighted crossing bound. For the upper bound we change the signed curvature by an exact derivative before taking absolute values. Both numerical inequalities use rational enclosures.

## Full Text

AIRR.SCIENCE · ARR-2026-5EYKERMBNP98WVZJ v1 [Mathematics] 15 Dec 2026

Two-sided bounds for the random plane wave nodal count and a
sharp circle criterion
Lluis Eriksson
Abstract
For the isotropic monochromatic plane wave, we bound the expected number of nodal
domains per unit area, multiplied by 4π, between 0.02628 and 0.18856. For the lower bound we
count critical points surrounded by a circle of opposite sign. We prove that the center is a strict
global extremum in the disk up to the sharp radius j1,1 . The proof uses a positive Helmholtz
kernel in six dimensions. A decomposition of the Gaussian law of four angular modes gives a
weighted crossing bound. For the upper bound we change the signed curvature by an exact
derivative before taking absolute values. Both numerical inequalities use rational enclosures.

1

Results

Let F be the real stationary centered Gaussian field on R2 of covariance J0 (|x − y|), and let N (L)
count the nodal domains of F contained in the open disk BL of radius L. A nodal domain is a
connected component of {F ̸= 0}. We use the normalization
EN (L)
L→∞ πL2

ν = 4π lim

of Ingremeau and Rivera [4]. Existence of the limit follows from Nazarov and Sodin [5]. Write jk,1
for the first positive zero of Jk .
Theorem 1. For r = 18/5 and every L > r,
0.02628(1 − r/L)2 <

4EN (L)
< 0.18856.
L2

Moreover 0.02628 < ν < 0.18856.
Bourgain [2, Section 1] asked for improvements on Faber–Krahn counting for random waves
2 , about 0.692. Bourgain also reported
(P318 in [6]). In these units the planar area bound gives 4/j0,1
a factor of about 3.604 above the√percolation prediction, citing Krishnapur. The unmodified
turning argument below gives 1/(π 2), about 0.2251. Ingremeau and Rivera proved ν ≥ 1.39 · 10−4
by testing circles centered at arbitrary points. Here the centers are critical points. The new
lower bound is over 189 times that particular bound. The predictions near 0.06 remain inside our
interval.
Theorem 2 (Sharp circle criterion). Let f solve ∆f + f = 0 in a neighborhood of the closed plane
disk of radius r centered at zero. Suppose
f (0) > 0,

∇f (0) = 0,

f |∂Br < 0.

If j0,1 < r ≤ j1,1 , then f (x) < f (0) for every 0 < |x| ≤ r. For every j1,1 < r < j2,1 there are
examples satisfying the three hypotheses with f (x) > f (0) arbitrarily close to zero.
1


Random plane wave nodal domains

Lluis Eriksson

The sharpness refers to the extremum assertion. Neither endpoint of the numerical interval in
Theorem 1 is proposed to be optimal.

2

A positive kernel and the critical point test

Normalize f (0) = 1. Put c = −J0 (r) > 0 and g(θ) = −f (r, θ)/c > 0. Throughout this section
angular averages use dθ/(2π). By separation of variables the circular mean of f at distance t is
J0 (t), and its first angular harmonics vanish identically by the critical point condition. Thus g has
mean one and zero first moments. In particular there is no ambiguity in the first mode even when
J1 (r) = 0.
For 0 < t < r < j2,1 write an = Jn (t)/Jn (r), n ≥ 2. They are positive and decrease strictly
′
to zero. Indeed the derivative of s(Jn+1
Jn − Jn+1 Jn′ ) is (2n + 1)Jn Jn+1 /s > 0 on this interval,
and the expression starts at zero. Thus Jn+1 /Jn increases. The fixed-argument power series gives
an = (t/r)n (1 + O(1/n)). We use the classical monotonicity and interlacing of Bessel zeros and
derivative recurrences [3].
Let Tn denote the Chebyshev polynomial of the first kind. For any chosen ray, rotating g
accordingly, Fourier expansion gives
f (t, 0) = J0 (t) − c

Z

g(θ)Kt (cos θ)

dθ
,
2π

Kt (u) = 2

X

an Tn (u).

(1)

n≥2

Lemma 3. The function Kt is convex on [−1, 1] for 0 < t < r < j2,1 .
2 , in Gegenbauer
Proof. Twice differentiating the Chebyshev polynomials gives Tn′′ = 2nCn−2
notation. Hence
X
Jk+2 (t) 2
Kt′′ (u) = 4
(k + 2)
C (u).
Jk+2 (r) k
k≥0

The series and the needed derivatives converge uniformly by geometric decay. On the sixdimensional ball of radius r, the regular radial solution for boundary harmonics of degree k has
multiplier (r/t)2 Jk+2 (t)/Jk+2 (r). With probability surface measure the zonal projection kernel is
(k + 2)Ck2 (u)/2 by the spherical harmonic addition formula. Thus Kt′′ is 8(t/r)2 times the Poisson
kernel for ∆ + 1 on this ball.
2 /r 2 > 1. A solution with
For the sign, the first Dirichlet eigenvalue of the six-ball is j2,1
nonnegative smooth boundary data cannot have a nonempty negative set. Its negative part would
have Rayleigh quotient one on that set, whereas Faber–Krahn bounds the quotient below by that
of the entire ball. Equivalently test the equation against the negative part and use the ball’s
Dirichlet inequality. By testing with nonnegative smooth functions concentrated in any cap, the
continuous interior kernel is nonnegative, as required.
Proof of Theorem 2. By Jensen’s inequality and the vanishing first moment, the integral in (1) is
at least Kt (0) = 2(−a2 + a4 − a6 + · · · ) ≥ −2a2 . For r ≤ j1,1 , J2 (r) = c + 2J1 (r)/r ≥ c, whence
f (t, 0) ≤ J0 (t) + 2c a2 ≤ J0 (t) + 2J2 (t) = 1 −

Z t
0

J3 (s) ds < 1.

This holds on every ray.
For j1,1 < r < j2,1 , interlacing gives J0 (r) < 0 and 0 < J2 (r) < c. Choose
a strictly positive
R
trigonometric polynomial g of mean one, even and π-periodic, with b = − g(θ) cos(2θ) dθ/(2π) >
2


Random plane wave nodal domains

Lluis Eriksson

J2 (r)/c. One can normalize sin2m θ, for which b = m/(m + 1), and mix in a sufficiently small
positive constant of mean one. Construct f by the finite expansion (1) with the appropriate
rotation for each ray. It is an entire regular Helmholtz solution, with constant angular mode J0 ,
no first harmonics and boundary data −cg. Along the horizontal ray
t2
f (t, 0) = 1 +
4


cb
− 1 + O(t4 ).
J2 (r)


This proves sharpness.

3

Counting marked critical points

From now on r = 18/5, between j0,1 and j1,1 . Indeed the series in Section 5 gives J0 (r) < 0
and J1 (r), J2 (r) > 0. The alternating series for J3 (s) is positive for 0 < s ≤ r, since r2 /16 < 1.
Applying (s−n Jn )′ = −s−n Jn+1 for n = 2, 1, 0 in order proves the claimed location. Mark a critical
point of positive height if the circle of radius r around it is strictly negative. Reverse signs at
negative height. Its domain lies inside the disk. Two marks in the same domain would each
have strictly larger absolute height than the other by Theorem 2. Thus the marks in BL−r count
distinct domains contained in BL .
We use the real analytic version of the wave. Its expansion in law at any fixed origin is
√ X
F (s, θ) = T J0 (s) + 2
Jn (s)(Xn cos nθ + Yn sin nθ)
(2)
n≥1

with independent standard real normals, by the Bessel addition formula. This also
√ gives local
smooth convergence with derivatives, almost surely. At the origin ∇F = (X1 , Y1 )/ 2 has density
1/π at zero, independently of the remaining modes. Put En = (Xn2 + Yn2 )/2. At height t, the
Hessian is
!
1
t
X2 Y2
− I+ √
,
4 det ∇2 F = t2 − E2 .
2
2 2 Y2 −X2
For use of Rice formulas [1, Chapter 6], we give the regularity details. The field and gradient
have a nonsingular joint law. Critical points are almost surely nondegenerate. Indeed the four
entries (∇F, ∇2 F v) have bounded joint density uniformly in v ∈ S 1 , by the displayed laws and
isotropy. On a compact set of positions and unit directions this smooth four-vector almost surely
misses zero, by covering a three-dimensional parameter set by a mesh of size δ on the event of
bounded derivatives, then letting δ ↓ 0 and removing the derivative bound. The same reasoning
for (F, ∇F ) excludes critical zeros. The circle mark is an open condition on the translated field
and height. One may approximate its indicator increasingly by bounded continuous functions of
these data in the weighted root formula, and use monotone convergence. The weighted length
formula below likewise follows by truncation, cutting away zero gradients and then removing the
cutoffs. All jet moments used after conditioning are finite.
Condition on zero gradient and height t > 0. Write Jn = Jn (r) in this section, and let Y (θ)
be the sum over
√ n ≥ 2 in (2) at r, so the mark event is At = {maxθ Y (θ) < ct}, c = −J0 . Let
2
ϕ(t) = e−t /2 / 2π. Multiplying the Rice intensity by 4π and using both signs gives
4EN (L)
≥ (1 − r/L)2 L,
L2

L=2

3

Z ∞
0

ϕ(t)E |t2 − E2 |1At dt.


(3)


Random plane wave nodal domains

3.1

Lluis Eriksson

Splitting the Gaussian law before counting crossings

A single estimate by the mean number of upcrossings is inefficient when its value exceeds one. We
apply such estimates separately to positive measures whose sum is the original law, discarding a
term whenever the estimate for it is negative.
Set
ρn
(ρ2 , ρ3 , ρ4 , ρ5 ) = (1/100, 3/250, 3/100, 7/50),
wn = 1 − ρn ,
pn (z) =
.
1 − wn z
For 0 ≤ z ≤ 1 multiply the law of the modes by
exp −(1 − z)

5
X

!

(wn /ρn )En .

n=2

The resulting finite measure µ(z) expands as k≥0 z k µk with nonnegative measures by the
P
Q
exponential series, and k µk = µ(1). Gaussian integration gives its mass M (z) = 5n=2 pn (z).
After normalization each real coordinate of mode n = 2, . . . , 5 has variance pn (z), independently,
and all other modes are unchanged. In particular
P

mk = µk (1) = [z k ]M (z),

hk = µk (E2 ) = [z k ]M (z)p2 (z),

where µk (H) denotes integration of H.
Under this normalized law Y, Y ′ at any angle are independent normals of variances
V (z) = 1 − J02 − 2J12 −
D(z) = r2 /2 − 2J12 −

5
X

2Jn2 (1 − pn (z)),

n=2
5
X

2n2 Jn2 (1 − pn (z)).

n=2

Indeed the full wave and its angular derivative have variances 1, r2 /2, respectively. Both residual
variances are positive even at z = 0. For a ≥ 0, let Ua count upcrossings of ca in one period. At
this fixed level tangencies have probability zero by the same mesh argument applied to (Y − ca, Y ′ ).
As Y has angular mean zero, 1Aca ≤ Ua almost surely, including at a = 0 since Y is almost surely
nonconstant. By the one-dimensional Rice formula,
s

Ca (z) =

X

z k µk (Ua ) = M (z)

k≥0

!

D(z)
c2 a2
exp −
.
V (z)
2V (z)

(4)

The factor 2π from the circle cancels the factors from the normal density and the mean positive
derivative. Positivity justifies the series, and finiteness at z = 1 justifies coefficient extraction at
zero.
R
For a height cell [a, b], write Wj = 2 ab tj ϕ(t) dt. For t ≥ a, monotonicity of the mark in the
height gives
|t2 − E2 |1At ≥ t2 1Aa − E2 ≥ t2 (1 − Ua ) − E2 .
Integrate this inequality under each µk , integrate in t, and retain the better of the resulting bound
and zero. With a = i/100, b = (i + 1)/100 this gives
L≥

549 X
225 h
X

W2 mk − [z k ]Ca (z) − W0 hk


i=0 k=0

i
+

.

(5)

The heights above 5.5 and higher coefficients are omitted only after passing to nonnegative
contributions.
4


Random plane wave nodal domains

4

Lluis Eriksson

An upper bound by corrected turning

Almost surely the zero set is regular. Each bounded nodal domain contained in BL has a distinct
outer simple closed nodal curve in B L . Indeed, compactness and local regularity give a finite
collection of boundary circles. By Jordan separation the exterior boundary is unique, and the
domain immediately inside a circle is unique. This also handles nested loops. The ambient disk is
convex, and its boundary has zero nodal length almost surely by Fubini.
Orient the zero set with unit normal N = ∇F/G, G = |∇F | and tangent T given by one
fixed quarter turn of N . In this section T denotes the tangent. Let subscripts denote Euclidean
derivative tensors evaluated on the indicated vectors. Write
H = FT T ,

K = FT N ,

U = FT T T ,

V = FT T N +G/4,

Z = FT T T T +H,

W = FT T T N +K/2.

Primes denote arclength differentiation along T . The moving frame satisfies G′ = K, N ′ =
(H/G)T, T ′ = −(H/G)N . The trace identities FN N = −H, FT N N = −U follow from the wave
equation on the zero set. Thus
GU ′ = GZ − (G/4 + 3V )H,

GV ′ = GW − GK/4 + 3HU.

(6)

For example differentiating FT T N gives FT T T N − 2(H/G)FT N N + (H/G)FT T T .
The integral of H/G around a simple closed curve is ±2π by the turning theorem, while any
single-valued smooth function of the jets has integral of its derivative zero. We use the polynomial
P (U, V ) = U (6/5 − 4V /3 + V 2 /3 − 7U 2 /6),
Consequently
2πN (L) ≤

A = PU ,

B = PV .

H
d
+ P (U, V ) ds.
ds
BL ∩{F =0} G

Z

(7)

The polynomial was chosen to reduce the expected absolute value on the right. The proof only
needs this particular choice.
2

Lemma 4. Conditional on F = 0 at a point, G has density 2ge−g for g > 0. Independently
of G, the variables H, K, U, V, Z, W are independent centered normals with respective variances
1/8, 1/8, 1/32, 1/32, 1/128, 1/128.
Proof. First work in a fixed orthonormal frame. Jet covariances are the real inner products on
the uniform spectral circle of the symbols formed by multiplying i cos θ or i sin θ per derivative.
This follows by differentiating the covariance. Remove the constant and first harmonics, which
amount to conditioning on the value and gradient. The second derivatives have residual symbols
−(cos 2θ, sin 2θ)/2. The cubic symbols after removal of the linear part are −i(cos 3θ, sin 3θ)/4. The
removed parts are −3FT /4, −FN /4. In degree four, adding H, K/2 cancels the second harmonics,
leaving (cos 4θ, sin 4θ)/8 after removing the constant. The residual pairs are independent isotropic
Gaussian vectors. Conditioning first on the gradient therefore permits the frame used here, in
which FT = 0, FN = G. Finally the two gradient coordinates have variance 1/2 each.
By (6), the expression inside the absolute value in (7), multiplied by G, equals
[1 − (G/4 + 3V )A + 3U B]H − (G/4)BK + GAZ + GBW.
Under the law of Lemma 4, conditional on G, U, V , this is centered normal of variance Q/8, where
Q = [1 − (G/4 + 3V )A + 3U B]2 + (G/4)2 (A2 + 2B 2 ).
5

(8)


Random plane wave nodal domains

Lluis Eriksson

√
The weighted Rice length formula contributes the factor G already included and the density 1/ 2π
of the field at zero. Taking the mean absolute value and dividing (7) by 2π therefore gives
1 p
1 Xq
4EN (L)
√
√
≤
E
Q
≤
P(J)E[Q1J ].
L2
π 2
π 2 J

(9)

Here J ranges over any finite box partition of (G, U, V ), and the last step is Cauchy–Schwarz on
each box. The inequality with P = 0 gives the unmodified bound stated in the introduction.

5

Rational certificates

This section specifies finite calculations. The accompanying exact.py implements them with
integers and rational numbers. All displayed decimal bounds are terminating rationals.
Lower calculation. Compute the series in (4) through degree 225. Invert a series f with positive
P
constant term by b0 = 1/f0 , bk = − kj=1 fj bk−j /f0 , and use Lf = zf ′ /f . The coefficients of the
logarithmic derivative of Ca are
ℓk =

5
X
n=2

wnk + 21 [z k ](LD − LV ) −

kc2 a2 k
[z ](1/V ),
2

1 ≤ k ≤ 225.

Both the constant coefficient and the coefficient of a2 in each ℓk are checked nonnegative. Starting
P
from the value of (4) at zero, compute upward bounds by kCa,k = kj=1 ℓj Ca,k−j . The values of
M and M p2 use ordinary polynomial convolution. Of the 550 · 226 contributions in (5), 66,887
have a strictly positive certified lower endpoint. The sum rounded down to units of 10−9 is
L ≥ 0.026289855.

(10)

Upper calculation. Use that Q is even in U . For G use the 32 intervals with left endpoints
i/8, 0 ≤ i < 32, the last interval extending to infinity. For |U | use i/32 in the same manner. For V
use both signs of the latter intervals separately. Null endpoints are immaterial. The densities are
2
2 √
2 √
respectively 2ge−g , 8e−16u / π and 4e−16v / π. Expand (8) and use independence to compute
its unnormalized box integrals from moments through orders 2, 4, 6 in G, |U |, V . For each of the
65,536 boxes round the square root of the product in (9) upwards. The resulting bound is
1 Xq
√
P(J)E[Q1J ] ≤ 0.188559904.
π 2 J

(11)

Enclosures. For reproducibility, the elementary enclosures are as follows.
• Use π = 16 arctan(1/5) − 4 arctan(1/239) and the alternating power series. For Jn (r) start
at (r/2)n /n! and multiply by −r2 /(4k(k + n)) at step k ≥ 1. Bound by the two partial sums
through indices 120 and 121 for arctangent, 85 and 86 for Bessel functions.
• For e−x , 0 ≤ x ≤ 1024, enclose
the series for e−x/1024 through indices 104 and 105 and square
R x −αt2
P
ten times. For I0 (x) = 0 e
dt use the integrated series x k≥0 (−αx2 )k /(k!(2k + 1))
through indices 235 and 236. All finite endpoints here have αx2 ≤ 20. Thus in every use the
omitted tail is alternating with decreasing term magnitudes.
6


Random plane wave nodal domains

Lluis Eriksson

2

• With Ij denoting the same integral with factor tj , use 2αI1 = 1 − e−αx and 2αIj =
p
2
(j − 1)Ij−2 − xj−1 e−αx for j ≥ 2. At infinity the boundary terms vanish and I0 = π/α/2.
• Interval operations round out to multiples of 10−155 . For the positive crossing recurrence
use upper endpoints on a 10−115 grid, also rounding the mass down on that grid. For
box moments round out to 10−36 and use integer products with the common polynomial
denominator. Square roots use the integer square root rounded out, with one extra unit for
the upper endpoint.
Combining (3), (5), (10) and (9), (11) proves the two strict finite bounds and, with the same
margins after passage to the limit, Theorem 1.
□
Formal scope. The standalone Lean file proves the ordered-ring implications of the angular
supporting line and alternating sum estimates, the marked crossing and cell inequalities, coefficient
majorization, the moving frame and variance algebra, and finite rounding steps. It does not
formalize the differential equations, Gaussian process theory or numerical tables. The latter are
certified separately by the rational program.

References
[1] J.-M. Azaïs and M. Wschebor. Level Sets and Extrema of Random Processes and Fields. Wiley,
2009, Chapter 6.
[2] J. Bourgain. On Pleijel’s nodal domain theorem. arXiv:1308.4422, 2013.
[3] NIST Digital Library of Mathematical Functions. Section 10.6, Section 10.21 and Section 18.9.
[4] M. Ingremeau and A. Rivera. A lower bound for the Bogomolny–Schmit constant for random
monochromatic plane waves. Math. Res. Lett. 26 (2019), 1179–1186. arXiv:1803.02228.
[5] F. Nazarov and M. Sodin. Asymptotic laws for the spatial distribution and the number of
connected components of zero sets of Gaussian random functions. J. Math. Phys. Anal. Geom.
12 (2016), 205–278. arXiv:1507.02017.
[6] P. Ivanisvili, curator. Problem P318, Open problems from Jean Bourgain’s papers, 2026.

7
