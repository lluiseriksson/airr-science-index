# Nonreal zeros for powers of the Riemann kernel

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5HXR5WPJ889MHAS5/](https://airr.science/papers/ARR-2026-5HXR5WPJ889MHAS5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5HXR5WPJ889MHAS5/ARR-2026-5HXR5WPJ889MHAS5-v1.pdf](https://airr.science/papers/ARR-2026-5HXR5WPJ889MHAS5/ARR-2026-5HXR5WPJ889MHAS5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5HXR5WPJ889MHAS5` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave109
- **AIRR-RATING-1.4 Screening:** 6.86/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265hxr5wpj889mhas5.v1](https://n2t.net/ark:/77985/a1arr20265hxr5wpj889mhas5.v1)

## How to Cite

> Lluis Eriksson (2026). Nonreal zeros for powers of the Riemann kernel. AIRR.SCIENCE, ARR-2026-5HXR5WPJ889MHAS5 (v1). https://airr.science/papers/ARR-2026-5HXR5WPJ889MHAS5/

```bibtex
@article{arr_2026_5hxr5wpj889mhas5,
  author  = {Lluis Eriksson},
  title   = {{Nonreal zeros for powers of the Riemann kernel}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5HXR5WPJ889MHAS5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5HXR5WPJ889MHAS5/},
}
```

## Abstract

At the 2011 AIM workshop on stability and hyperbolicity, James Haglund asked whether the cosine transform of a positive power of the Riemann kernel has nonreal zeros. We prove that it has infinitely many for every positive exponent other than one. For integers m 2 they recur with bounded gaps in a band beyond height m. For nonintegral exponents they eventually leave every horizontal strip. These conclusions require no assumption on the Riemann zeta function. Normalization In the variable t of the AIM list aim put align (t)&= _n 1 (2 ^2 n^4 e^9t 3 n^2 e^5t) (n^2 e^4t), ker\\ (z)&= _ e^ t^2 (t)^ e^ zt t, >0,. defH align Haglund's integral is H_,0/2. The exception H₁,0 is a rescaling of the completed zeta function. Whether all its zeros are real is precisely the Riemann hypothesis. We leave that case open. thm main For every integer m 2 there exist m<A<B and L>0 such that every rectangle of the form \[ [X,X+L]+ \] with X sufficiently large contains a zero of H_m,0. All zeros of H_m,0 lie in some horizontal strip. If >0 is nonintegral, then for every real the entire function has infinitely many zeros and only finitely many in each strip | z| M. thm The Gaussian deformation separates the same two classes of exponents. Write _() for the infimum of parameters yielding only real zeros, with the empty infimum equal to +. thm heat The constant _() is finite for positive integral and infinite otherwise. For m 2 integral, 0< _m<, and ₂0>2. At every fixed >0 and positive integer m, all sufficiently large zeros in modulus are real and simple. thm Section~ cross quantifies the abrupt change at each integer. For fixed >0, as m through nonintegers and L= (1/| m|), the positive real zero count is asymptotic to \[ L L4 (/8 b), b= \y>0: (y)=0\. \] We give

## Full Text

AIRR.SCIENCE · ARR-2026-5HXR5WPJ889MHAS5 v1 [Mathematics] 19 Dec 2026

ANALYSIS

/

AIM PROBLEM 7.2

Nonreal zeros for powers of the Riemann kernel
Lluis Eriksson
At the 2011 AIM workshop on stability and hyperbolicity, James Haglund asked whether
the cosine transform of a positive power of the Riemann kernel has nonreal zeros. We
prove that it has infinitely many for every positive exponent other than one. For integers
m ≥ 2 they recur with bounded gaps in a band beyond height m. For nonintegral
exponents they eventually leave every horizontal strip. These conclusions require no
assumption on the Riemann zeta function.
Normalization. In the variable t of the AIM list [1] put
Φ(t) =

X

(2π 2 n4 e9t − 3πn2 e5t ) exp(−πn2 e4t ),

(1)

n≥1

Hα,λ (z) =

Z

2

eλt Φ(t)α eizt dt,

α > 0,

λ ∈ R.

(2)

R

Haglund’s integral is Hα,0 /2. The exception H1,0 is a rescaling of the completed zeta
function. Whether all its zeros are real is precisely the Riemann hypothesis. We leave
that case open.
Theorem 1. For every integer m ≥ 2 there exist m < A < B and L > 0 such that every
rectangle of the form
[X, X + L] + i[A, B]
with X sufficiently large contains a zero of Hm,0 . All zeros of Hm,0 lie in some horizontal
strip. If α > 0 is nonintegral, then for every real λ the entire function Hα,λ has infinitely
many zeros and only finitely many in each strip | Im z| ≤ M .
The Gaussian deformation separates the same two classes of exponents. Write Λα for the
infimum of parameters λ yielding only real zeros, with the empty infimum equal to +∞.
Theorem 2. The constant Λα is finite for positive integral α and infinite otherwise. For
m ≥ 2 integral, 0 < Λm < ∞, and Λ20 > 2. At every fixed λ > 0 and positive integer m,
all sufficiently large zeros in modulus are real and simple.
Section 7 quantifies the abrupt change at each integer. For fixed λ > 0, as α → m
through nonintegers and L = log(1/|α − m|), the positive real zero count is asymptotic to
L log L
,
4π(π/8 − b)

b = min{y > 0 : Φ(iy) = 0}.

We give a formula with bounded counting error and locate the last real zero within one
local spacing up to a constant factor. Sections 8 and 9 isolate two individual nonreal
zeros for the exponent examined at the workshop.

1


Lluis Eriksson

Powers of the Riemann kernel

1 The question and the two mechanisms
The workshop report [2], pages 3 and 4, describes high precision calculations of moments
for α = 20. It reports a failure of real rootedness among the associated Jensen polynomials
and credits work by Ki, Haglund, Tyaglov and Csordas. This already identified the
phenomenon. Our integer argument proves recurrence even for the square of the kernel
and never uses numerical evidence. For m = 20 we also give direct rational enclosures for
zeros of the integral itself.
Integral powers. Expansion under the integral produces a Dirichlet series over sums
of squares. The first index is m, which has a prime divisor as soon as m > 1. Varying
just the phase of this prime gives a loop with positive winding far to the right. At the
abscissa of convergence, residues of lattice points instead force the loop into the right half
plane. This is the source of the zeros. We prove the argument for general nonnegative
homogeneous weights.
Prime phases and approximation by translates are classical tools. For comparison,
Booker and Thorne [3], Theorem 1.2, work with polynomials in automorphic L functions
subject to hypotheses on their coefficients. Our test uses a fixed modulus and a lattice
sum, without an automorphic decomposition. Lagarias and Rains [4] study powers of
the theta function itself. Here a differential operator acts on theta before the power is
taken, changing both the leading index and the weights. Dobner [6] uses almost periodic
approximation and Rouché to study a Gaussian deformation at negative time. Here the
twist already vanishes at time zero. We need to control a finite sum of Dirichlet series
with distinct gamma factors there.
Nonintegral powers. The first pair of zeros of Φ encountered on translating the line
of integration is simple and purely imaginary. The branch cut then contributes a term of
fixed sign on the positive real axis. It decays more slowly than the Fourier transform
at any adjacent integer power. The coefficient vanishes simply in the exponent at that
integer. This last observation will allow us to follow individual collisions of real zeros.
Basic facts. Let Θ(v) = n∈Z exp(−πn2 v). The Gaussian Poisson formula makes
et Θ(e4t ) even. Direct differentiation gives
P

1
Φ(t) =
16

!

(
)
d2
t
4t
−
1
e
Θ(e
)
.
dt2

The series converge normally on compact subsets of | Im t| < π/8. Thus Φ is even there.
On the nonnegative real axis every summand of (1) is positive. As u → +∞, uniformly
on |v| ≤ h < π/8, the first term dominates at t = u + iv, since Re(πe4t ) ≥ πe4u cos(4h).
These facts justify the real power, give an entire even transform real on R, and imply
local uniform convergence in z as either real parameter varies within its domain.

2


Lluis Eriksson

Powers of the Riemann kernel

2 Winding from a single prime
2
Write Q(n) = m
j=1 nj , with each nj a positive integer. Let W be continuous on the
closed positive orthant, nonnegative, homogeneous of degree d ≥ 0, with W (1, . . . , 1) > 0.
Set ρ = (m + d)/2 and

P

D(s, w) =

X

W (n)Q(n)−s wvp (Q(n)) ,

Re s > ρ,

|w| = 1,

n

where vp counts prime factors p with multiplicity. Convergence is locally uniform by
summing on dyadic shells.
Lemma 1. If m ≥ 2 and p | m is prime, some real σ > ρ and some |w| = 1 satisfy
D(σ, w) = 0.
Proof. Normalize the nonnegative weights at real σ by D(σ, 1). For every fixed q, each
residue vector modulo q has limiting probability q −m as σ ↓ ρ. Indeed, for each class r, a
Riemann sum on the ball in the positive orthant gives
X
Q(n)≤U
n≡r mod q

(

)

W (n) = U ρ q −m I + o(1) ,

I=

Z

W (x) dx > 0.

xj ≥0, Q(x)≤1

Multiply the partial sum by σU −σ−1 and integrate from 1 to infinity. After multiplication
by σ − ρ the bounded initial interval contributes zero in the limit, and the remaining
error is bounded by an arbitrarily small multiple of σ. The limit is ρq −m I.
For p ≥ 5, fixing the last m − 1 residues leaves at most two choices for the first if p | Q.
For p = 3 the two square sum counts are 1, 4, 4 for residues 0, 1, 2, so conditioning on all
but two gives a bound 4/9. Either way, the limiting mass at valuation zero exceeds half.
For p = 2 the limiting even mass is exactly half. The masses a, b′ of valuations 1 and 2
have positive limits, as witnessed modulo 8 by (1, 1) and (2, 0) padded by zeros. Write e
for the current even mass and c = Re w. The real part after normalization is at least
1 − 2e + a(1 + c) + 2b′ c2 ≥ 1 − 2e + 21 min(a, b′ ).
Use c ≥ −1/2 or its complement. This proves uniform positivity near ρ for every p in the
lemma.
At large σ, division by W (1, . . . , 1)m−σ gives wvp (m) + o(1) uniformly, by absolute
convergence. The winding about zero thus changes from zero to vp (m) > 0. Continuity
of the loops forces a zero in between.

3


Lluis Eriksson

Powers of the Riemann kernel

3 From the lattice sum to the Fourier integral
For integral m ≥ 1 put s = (9m + iz)/4, Cm = (2π 2 )m /4, ρ = 5m/2. For 0 ≤ j ≤ m set
Wj (n) =

X Y
|J|=j k∈J

n2k

Y
k∈J
/

n4k ,

Dj (s) =

X

Wj (n)Q(n)j−s ,

n

where J ⊆ {1, . . . , m}. The weights Wj Qj have degree 4m, so all series converge absolutely
when Re s > ρ. There the substitution u = e4t gives
m
X
Hm,0 (z)
(−3/2)j Dj (s)
.
=
D
(s)
+
0
Cm Γ(s)π −s
j=1 (s − 1) · · · (s − j)

(3)

Indeed, selecting the second summand of (1) at j coordinates lowers the power of u by
j. The integral contributes Γ(s − j)(πQ)j−s . Absolute integration is justified by the
same formula at Re s. For m = 1, simplification gives H1,0 (z) = ξ((1 + iz)/2)/4, where
ξ(v) = v(v − 1)π −v/2 Γ(v/2)ζ(v)/2, first in the indicated half plane and then everywhere.
The strip. After multiplication by ms , each Dj is uniformly bounded on Re s ≥ ρ + 1,
and ms D0 (s) tends uniformly to 1 as Re s → ∞. The remaining terms of (3) after
this multiplication are Om (1/|s|) there. This gives a half plane without zeros and, by
reflection, a horizontal strip containing all zeros in the z variable.
Bounded gaps. For m ≥ 2 take the twist in Lemma 1 for W = W0 . Choose a closed
disk about σ in Re s > ρ on whose boundary D(s, w) has positive minimum modulus
η. This function is nonzero far to the right. There are shifts T > 0 with bounded gaps
such that D0 (s + iT ) approximates D(s, w) within η/3 on the disk. In detail, discard
a uniformly small tail and prescribe p−iT near w and the other finitely many prime
phases near 1. The logarithms are rationally independent by unique factorization. More
explicitly, on truncating at Q ≤ N one only needs to approximate the finitely many
Q
monomials ℓ|Q (ℓ−iT )vℓ (Q) in the prime phases. Their limiting prescribed values are
exactly wvp (Q) . Kronecker’s theorem gives a dense forward orbit. The inverse translates
of the desired open set by that orbit cover the torus, and a finite subcover bounds every
waiting time. Indeed, starting at an arbitrary point of the orbit, one of these finitely
many forward times lands in the open set.
For sufficiently large such T , the sum over j ≥ 1 at s + iT is smaller than η/3 in
modulus. Rouché’s theorem gives a zero in each shifted disk, as the normalizing factor
has no zeros or poles there. Here Re z = 4 Im s, Im z = 9m − 4 Re s < −m for the shifted
variable. Conjugate and enlarge the gap bound by the projected disk diameter. This
proves the integral part of Theorem 1.

4


Lluis Eriksson

Powers of the Riemann kernel

4 The first zeros of the kernel
Lemma 2. The only zeros of Φ in | Im t| ≤ 8/25 are ±ib, both simple, where
3194150268 < 1010 b < 3194150269.
d
Φ(iy)|y=b > 0.
Moreover a = − dy

Proof. Use evenness and conjugation to take Re t, Im t ≥ 0. Write u = πe4t = x + iy.
Then |u| ≥ π, x > 9/10, 0 ≤ y < 7x/2, by the sector estimates in Section 9. Divide by
the nonzero first term to obtain
1 + R2 (u) + E(u),

2
4 u − 3/(2n )

Rn = n

u − 3/2

2

e−(n −1)u ,

E=

X

Rn .

n≥3

The modulus of the rational factor following n4 is at most 2, since the numerator is at
most |u| and |u| ≥ π. For x ≤ 6/5 it is at most 6/5, using |u − 3/2|2 = |u|2 − 3x + 9/4
and |u|2 ≥ 9.
2

For n ≥ 3, the ratio of successive n6 e−(n −1)x is at most (4/3)6 e−6.3 < 1/80, also
sufficient for fourth powers. On 1 ≤ x ≤ 6/5 we get
|R2 | + |E| <

81 80
6 16
+
< 1.
5 20 2900 79
(

)

For x ≥ 6/5 use 2 instead of 6/5 and 36 instead of 20, again giving less than one.
In particular any zero must have 9/10 < x < 1. The remaining region lies in the
rectangle 9/10 ≤ x ≤ 1, 29/10 ≤ y ≤ 7/2, since π 2 − 1 > (29/10)2 . On the whole
rectangle the rational factor is still bounded by 6/5, by the same squared estimate with
|u|2 > 9. Its logarithmic derivative is bounded by (3/2)/(29/10)2 < 1/5. Thus
|E| ≤

6 81 80
8
<
,
5 1300 79
100

|E ′ | ≤

6 729 80
7
< .
5 1300 79
10

Take holomorphic logarithms and write J = log R2 − log(1 + E). Then |J ′ + 3| <
1/5 + 0.7/0.92 < 1. Integration along segments makes J injective with nonvanishing
derivative. Its image has diameter below 4 since the rectangle has diameter below 1. The
original equation on this rectangle is equivalent to eJ = −1. The image hits at most one
odd multiple of πi, and simply. Since t 7→ u is injective with nonzero derivative in the
strip, the same uniqueness and simplicity apply in our quadrant. The opposing signs of
Φ(iy) at the stated endpoints, certified in Section 9, give existence and the derivative
sign.

5


Lluis Eriksson

Powers of the Riemann kernel

5 The contribution of the cut
Set h = 8/25. Slit the strip above ib vertically to its upper edge at ih, and symmetrically
below. Continue the logarithm of Φ from its real values on the real axis. The slit domain is
simply connected and Lemma 2 ensures that the logarithm exists. Put P (v) = −Φ(i(b+v)).
This function is positive for 0 < v ≤ h − b and P (v) = av + O(v 2 ).
Proposition 1. For fixed nonintegral α > 0 and real λ, as x = Re z → +∞, uniformly
for bounded Im z,
Hα,λ (z) = Bλ (α)e−bz z −α−1 (1 + O(1/x)),
Bλ (α) = −2 sin(πα)e

−λb2

(4)

aα Γ(1 + α).

For m ≥ 1 integral, the same formula holds for Hα,λ (z) − Hm,λ (z), uniformly over
0 < |α − m| ≤ 1/4.
Proof. Shift the full Fourier contour up by ih. On the right and left banks the arguments
are respectively π and −π, since Φ′ (ib) = ia. The small circle about the branch point
contributes zero in the limit. The shifted integrals on the two half lines give Uα (z) =
2
O(e−hx ). Indeed the double exponential bound in Section 1 absorbs eλt +izt after removing
e−hx on top, and kills the vertical ends. Hence
Hα,λ (z) = Uα (z) − 2 sin(πα)e−bz

Z h−b

2

e−vz−λ(b+v) P (v)α dv.

(5)

0
2

The sign comes from i(eiπα − e−iπα ). Factoring aα v α e−λb in the amplitude leaves 1 + O(v),
uniformly on compact exponent intervals. Extending the leading Laplace integral to
infinity gives Γ(1 + α)z −1−α with exponentially small error. The integral of the error is
O(x−2−α ).
For the difference use Uα − Um = O(|α − m|e−hx ). In fact all these estimates hold
for complex α near m in a sufficiently small disk. At the positive end the continued log
equals −πe4t + 9t + O(1), and at the negative end use evenness. Thus the real part after
multiplication by α remains strongly negative there for a small disk. One logarithmic
factor is integrable. Division by sin(πα) in the difference now has a removable singularity
at m.
For nonintegral powers, (4) and evenness exclude zeros with large absolute real part in
every fixed strip. Also
log max |Hα,λ (z)| = O(R log(2 + R))
|z|≤R

by integrating C exp(R|t| − ce4|t| ) using the gamma integral. Finitely many zeros would
give a polynomial times an exponential of a linear polynomial by Hadamard factorization.
Such a function cannot decay at both real ends. This proves Theorem 1.

6


Lluis Eriksson

Powers of the Riemann kernel

6 Gaussian deformation at an integer
We use the strip theorem of de Bruijn [5], Theorem 13, in the form of [6], Theorem 3. For
2
an even real kernel decaying as O(exp(−|t|b )) for some bq> 2, multiplication by eλt for
λ > 0 reduces a zero strip of half width ∆ to half width max(∆2 − 2λ, 0). Our kernels
satisfy the decay condition at every starting parameter.
Section 3 therefore gives an upper bound for Λm . The set of parameters giving only real
zeros is upward closed, and closed by local uniform convergence and Hurwitz’s theorem
since the value at zero is positive. For m ≥ 2 it omits zero, so Λm > 0. For m = 1 the
lower bound zero is the theorem of Rodgers and Tao [7]. Proposition 1 excludes every
parameter at nonintegral powers. See also Newman and Wu [8] for the general range of
possibilities.
The large real zeros. Fix λ > 0 and m ∈ N, m ≥ 1. Ki, Kim and Lee [9] established
eventual reality and simplicity for m = 1. We need an approximation with error small
enough to differentiate on the scale of the zero spacing. Write
9m + iz
,
s = s(z) =
4

s(z)
ℓ(z) = log
,
πm

!

λ
G(z) = Cm Γ(s)(πm)−s exp
ℓ(z)2 ,
16

using the principal log on the right half of the z plane. Write G∗ (z) = G(z̄).
Lemma 3. For each fixed M , some η > 0 gives, as x = Re z → ∞, uniformly on
| Im z| ≤ M ,
(
)
Hm,λ (z) = G(z) + G∗ (z) + O x−η (|G(z)| + |G∗ (z)|) .
(6)
Proof. The moment generating function of a centered Gaussian of variance 2λ and
absolute integration give
1 Z −r2 /(4λ)
Hm,λ (z) = √
e
Hm,0 (z − ir) dr.
4πλ R
The halves are related by conjugate reflection. Consider r ≥ 0. For r ≥ R0 sufficiently
large in terms of m, M , the real part of s + r/4 exceeds ρ + 1. As in (3),
(

Hm,0 (z − ir) = Cm Γ(s + r/4)(πm)−s−r/4 1 + O(e−cr + 1/x)

)

(7)

with c > 0. For the first series, separate the index m and bound the rest at ρ + 1, gaining
the factor (m/(m + 1))Re s+r/4−ρ−1 . The denominators in the other series supply the 1/x.

7


Lluis Eriksson

Powers of the Riemann kernel

For 0 ≤ r ≤ R0 we claim a bound O(xK e−πx/8 ) for some fixed K. Shift the contour in
Hm,0 to v = π/8 − 1/x, permissible for an integral power. For u ≥ 0, cos(4v) ≫ 1/x, so
|Φ(u + iv)| ≪ e9u

X

2 4u /x

n4 e−c1 n e

≪ e9u x5/2 exp(−c1 e4u /(2x)).

n≥1

Split the exponential in half and bound the remaining Gaussian moment sum by
√
comparison with an integral at scale x. The negative half follows by symmetry. The
shifted integral costs at most a fixed power of x besides e−vx , by the substitution e4u /x.
This proves the claim. It is negligible compared with |G(z)|, which by Stirling has the
extra factor exp((λ/16) log2 x + O(log x)) beyond e−πx/8 .
For r ≥ x1/4 , Stirling in the first quadrant bounds the main factor in (7) by
(

)

e−πx/8 exp O((1 + r) log(x + r)) .
Indeed for w = s + r/4, (Im w)(π/2 − arg w) ≤ Re w. The Gaussian absorbs the error
exponent uniformly on this range since log(x + r)/r = o(1) there. For R0 ≤ r ≤ x1/4 ,
Stirling gives
(
)
Γ(s + r/4)
(πm)−r/4 = erℓ/4 1 + O((1 + r)2 /x) .
Γ(s)
2

Integrating the leading exponential against the full Gaussian yields eλℓ /16 . Taking
2
absolute values before integration loses only the bounded factor eλ(Im ℓ) /16 . The resulting
real Gaussian has mean λ Re ℓ/2, tending to infinity as (λ/2) log x, and fixed variance.
The two deleted tails cost less than every inverse power of x. The error e−cr averages to
O(x−cλ/2 ) by another Gaussian integral. This proves the lemma.
Reality and simplicity. Let θ(x) be a continuous argument of G(x). Stirling gives
G′ /G = iℓ/4 + O(log x/x) in fixed strips, hence θ′ ∼ (log x)/4. For bounded y,
log |G(x + iy)/G∗ (x + iy)| = −(y/2) log(x/(4πm)) + O(|y| log x/x).
A zero in the strip must have y log x = o(1) by (6), then cos θ(x) = o(1). Center at each
large xj with θ(xj ) = (j + 1/2)π. On z = xj + u/θ′ (xj ), uniformly for bounded complex
u, division by 2|G(xj )| gives (−1)j+1 sin u + o(1). Indeed the ratios of G and G∗ to their
values at the center tend respectively to eiu and e−iu by integration of the logarithmic
derivatives. Rouché on |u| = 1 gives one simple zero, real by conjugation. The preceding
localization puts every large zero there, using the strip theorem and evenness. Only the
explicit bound in Theorem 2 remains.

8


Lluis Eriksson

Powers of the Riemann kernel

7 The last real zero near an integer
Fix m ≥ 1 integral and λ > 0. Define
κ=

π
− b,
8

2

Km = 2πe−λb am m!,

Em (x) =

2|G(x)| bx m+1
e x
.
Km

Thus Bλ′ (m) = (−1)m+1 Km . Stirling and its differentiated form give
λ
13m 1
x
log2
+
+
log x + O(1),
16
4πm
4
2
x
+ O(log x/x).
(log Em )′ = −κ + O(log x/x),
θ′ (x) = 41 log
4πm
(

log Em (x) = −κx +

)

(8)

Both second derivatives are O(1/x). In particular Em eventually decreases to zero.
Theorem 3. For small nonzero real δ let T be the unique large solution of Em (T ) = |δ|.
The largest positive real zero Xδ of Hm+δ,λ and its number Nδ of positive real zeros counted
with multiplicity satisfy
Xδ = T + O(1/ log T ),

Nδ = θ(T )/π + O(1).

In particular, writing L = log(1/|δ|),
Xδ ∼ L/κ,

Nδ ∼

L log L
.
4πκ

The theorem also applies at m = 1. Positive λ is essential to the proof, and no assertion
about this count at λ = 0 is intended.
Parameterizing the real zeros. For all sufficiently large real x there is exactly one
|δ| ≤ 1/4 with Hm+δ,λ (x) = 0. Write this solution as δ = d(x). In the coordinate u = θ(x)
we will show
d(x)
= (−1)m cos u + O(x−η1 ),
η1 > 0,
(9)
Em (x)
with the same error bound after one or two u derivatives.
First, the difference estimate of Proposition 1 and (6) force
|δ|x−δ ≪ Em (x)
at a zero. This implies |δ| ≪ x1/4 Em (x), so δ log x = o(1). Substitution back gives
|δ| ≤ (1 + o(1))Em (x), since the ratio |Bλ (m + δ)|/|δ| tends to Km .

9


Lluis Eriksson

Powers of the Riemann kernel

Put δ = vEm (x), |v| ≤ 2. The normalized equation is
Hm+vEm (x),λ (x)
= cos u + (−1)m+1 v + O(x−η1 ).
2|G(x)|

(10)

We justify two derivatives of this estimate explicitly. In |z − x| ≤ 1/ log x, the logarithmic
derivatives of G, G∗ are O(log x), so their moduli are comparable to |G(x)|. Use( A(z) =
(G(z)G∗ (z))1/2 with positive real values on the real interval. It extends |G|, and log G −
)

log G∗ /(2i) extends the phase with compatible branches. Set Em (z) = 2A(z)ebz z m+1 /Km
locally. Its modulus is O(Em (x)). For complex |v| ≤ 3, the difference term after division
by 2A(z) is
Bλ (m + vEm (z)) −vEm (z)
z
(1 + O(1/x)) = (−1)m+1 v + O(1/x),
Km Em (z)
by the complex version proved in Proposition 1. The term at m follows directly from
(6). Cauchy estimates on these disks give the error in (10) with each x derivative costing
O(log x) and each v derivative costing O(1). Conversion to u derivatives cancels the
logarithms. We may take η1 = min(1, η).
On the real interval |v| ≤ 2 the left side is strictly monotone in v and has opposite signs
at the two ends. All solutions have already been localized to this interval. Differentiating
the implicit equation once and twice, its v derivative bounded away from zero, proves (9).
Counting the collisions. In the u variable the first and second derivatives of log Em
are O(1/ log x) and O(1/(x log2 x)), respectively. Consequently du /Em = (−1)m+1 sin u +
O(1/ log x) and duu /Em = (−1)m+1 cos u + O(1/ log x). Outside the π/4 neighborhoods
of kπ the derivative has a fixed sign on each component. Inside each neighborhood it
changes sign exactly once by strict convexity or concavity. These extrema, at x = yk ,
satisfy
θ(yk ) = kπ + O(1/ log yk ),

d(yk ) = (−1)m+k Em (yk )(1 + O(1/ log2 yk )).

At an extremum the zero for that exponent is exactly double, by (10) and the nonzero
second derivative of d.
The spacing is (4π+o(1))/ log yk . Thus the absolute heights decrease strictly eventually,
since the logarithmic drop is (4πκ + o(1))/ log yk . For either sign the last extremum of
that sign reaching the level δ is within O(1/ log T ) of T , by (8) and the spacing. More
explicitly, log |d(yk )| differs from log Em (yk ) by O(1/ log2 yk ), whereas consecutive extrema
of the same sign straddle the last admissible level with separation (8π + o(1))/ log yk in
x. Since (log Em )′ → −κ < 0, the stated localization follows. The next interval supplies
the last intersection. Each earlier monotone interval between extrema supplies one, with
a tangency counted twice. The contribution on a fixed compact interval stays bounded
by local uniform convergence and the argument principle on a surrounding circle free of
limiting zeros. This gives both estimates of Theorem 3, using θ(T ) ∼ T log T /4 for the
equivalents.

10


Lluis Eriksson

Powers of the Riemann kernel

8 Two explicit zeros at exponent twenty
We give a second way to see the effect at the workshop exponent. The following
computation is needed only for these disks and the numerical lower bound for Λ20 .
Proposition 2. For each row there is exactly one zero, counted with multiplicity, of
H20,λ in |z − z0 | < 10−10 .
Re z0

λ

Im z0

0 794.7576454977426 2.5958892751066
2 793.3630670568870 1.4779609035423
In particular Λ20 > 2.
(k)

Error budget. Write ck = H20,λ (z0 )/k!. For 0 ≤ k ≤ 16 use the trapezoidal sum
Sk =

400
1 X
(itj )k
exp(λt2j + iz0 tj )Φ12 (tj )20 ,
400 j=−400 k!

tj = j/400,

(11)

where Φ12 is the sum through 12 at |tj |. We prove |Sk − ck | < 10−120 .
On | Im t| ≤ 1/4, u = | Re t|, use evenness and π cos(1) > 3/2 to obtain
|Φ(t)| ≤ 32e9u

X

2 4u

n4 e−(3/2)n e

≤ 64 exp(9u − (3/2)e4u ).

n≥1

Relative to the first summand, the second is at most 16e−4.5 and later ratios are at most
(3/2)4 e−7.5 < 1/2. The right side is at most 64 by e4u ≥ 1 + 4u + 8u2 .
2

Let gk (t) = (it)k eλt +iz0 t Φ(t)20 /k!. After removing the real frequency x = Re z0 , its
modulus on this strip is bounded by
6420 e exp(184u + 2u2 − 30e4u ) ≤ 6420 e e−u .
Here |t|k /k! ≤ eu+1 and 652 < 4 · 238 · 30. The integral of this majorant is below 1038 .
The same majorant works on the real axis for the defining integral on |z − z0 | ≤ 1, since
| Im z| < 4, with no derivative factor.
Poisson summation on the full mesh replaces the integral by the sum of the integrals
with frequencies x + 800πj, j ∈ Z. It applies since the integrand and all its derivatives
decrease rapidly by the strip bound and Cauchy estimates. Translating each noncentral
integral by ±i/4 according to its frequency bounds the combined error by
2 · 1038

exp(−(800π − 795)/4)
< 10−130 .
1 − exp(−200π)

11


Lluis Eriksson

Powers of the Riemann kernel

9 Rational enclosures and the disk test
For u = 1 + v, v ≥ 0, the bound 30e4u > 1500(1 + 4v + 8v 2 ) makes the preceding exponent
184u + 2u2 − 30e4u < −1300 − u. The discarded mesh tail is below 10−130 by comparison
with the integral of the decreasing exponential. On 0 ≤ u ≤ 1 the discarded kernel tail is
bounded by
X
2
32e9
n4 e−3n ≤ 64 · 104 · 134 e−507 < 10−200 .
n≥13

Successive ratios are below 1/2. Propagating through the twentieth power costs at most
20 · 6519 , the other factors at most e6 , and the mesh mass is below 3. This proves the
error claimed for (11).
Finite arithmetic. The following are outward intervals for components of ck , already
widened for the integration error. For 2 ≤ k ≤ 16 both components have absolute value
below 10−85 .
10107 Re c0

λ

10107 Im c0 1090 Re c1 1090 Im c1

0 [−28310, −28309]
[2359, 2360]
2
[23348, 23349] [−37179, −37178]

[8, 9]
[4, 5]

[6, 7]
[7, 8]

On r = 10−10 , the constant term is below 2 · 10−101 in modulus. Orders 2 through 16
together contribute less than 4 · 10−105 . The unit disk bound on the preceding page and
Cauchy’s inequality give a remaining tail below 1038 r17 /(1 − r) < 10−130 . The linear term
exceeds 3 · 10−100 . Rouché proves Proposition 2. The disk at λ = 2 and closedness of the
parameter ray complete Theorem 2.
The earlier sign test. For Lemma 2, put t = ij/1010 . The values in the last column
enclose 1013 Φ(t).
j

enclosure

3194150268
[769, 770]
3194150269 [−258428, −258427]
Indeed 108 π cos(1.28) lies between 90074239 and 90074240, and 108 (7 cos(1.28) −
2 sin(1.28)) between 9097474 and 9097475. For r = j/1010 , sum through 8 the real parts
(

)

Ae−A cos(4r) 2A cos(9r − A sin(4r)) − 3 cos(5r − A sin(4r)) ,

A = πn2 .

The remaining modulus is at most 64 · 94 e−72 < 10−25 , by the ratio estimate in Lemma 2.

12


Lluis Eriksson

Powers of the Riemann kernel

10 Reproducing the finite steps
The sign and disk calculations use the same rules. With S = 10160 , store endpoints
as integers in units 1/S. Use the four endpoint products and round outwards after
rescaling. Complex arithmetic uses rectangular intervals throughout. Compute π as
16 arctan(1/5) − 4 arctan(1/239) with 120 terms in each alternating series and one unit of
error per series. For ex and eix halve the real argument until |x| ≤ 1, use Taylor through
degree 112, add one unit of error to each component, then square back. The integral
remainder is bounded by 3/113! < 1/S. The short exponential comparisons used in the
proof can be checked by these rules, in particular e7/3 > 10, e7.2 > 1300, e6.3 > 500 and
e8 > 2900.
Companion files. In the private review package the script exact.py computes (11) by
pairing opposite nodes, advancing the phases by multiplication. The file certificate.json
records both components at each order in units 10−107 . Run python verify.py for an
exact comparison. The tests in test_kernel.py repeat the computation with denominator
421 using signed nodes separately, evaluating the angles directly. The preceding tail
estimates still hold with this finer spacing.
The formal development in KernelPowers.lean uses Lean 4.36.0 with just Init. The
theorems largePrimeMargin, threeStrict, halfEven and twoMasses prove finite residue
bounds for arbitrary dimension in their respective ranges. twistMargin gives the scaled
cosine inequality for rational data. corners, outward and diskDominance cover integer
interval operations and the final comparison under supplied bounds. The file Audit.lean
lists all theorem names. The analytic arguments, the connection of the estimates to the
integrals and the execution of the interval calculation lie outside the formalization.

References
[1] J. Haglund. Problem 7.2, Riemann Ξ function. Stability and hyperbolicity. AIM Problem
Lists, 2011.
[2] P. Brändén, G. Csordas, O. Holtz and M. Tyaglov, organizers. Stability, hyperbolicity, and
zero localization of functions. AIM workshop summary, 2011, Section 3, Problem 7.2.
[3] A. R. Booker and F. Thorne. Zeros of L functions outside the critical strip. Algebra &
Number Theory 8 (2014), no. 9, p. 2027.
[4] J. C. Lagarias and E. Rains. On a two variable zeta function for number fields. Annales de
l’Institut Fourier 53 (2003).
[5] N. G. de Bruijn. The roots of trigonometric integrals. Duke Mathematical Journal 17
(1950).
[6] A. Dobner. A proof of Newman’s conjecture for the extended Selberg class. Acta Arithmetica
201 (2021).
[7] B. Rodgers and T. Tao. The de Bruijn Newman constant is nonnegative. Forum of
Mathematics, Pi 8 (2020).
[8] C. M. Newman and W. Wu. Constants of de Bruijn Newman type in analytic number
theory and statistical physics. Bulletin of the American Mathematical Society 57 (2020).
[9] H. Ki, Y. Kim and J. Lee. On the de Bruijn Newman constant. Advances in Mathematics
222 (2009).

13
