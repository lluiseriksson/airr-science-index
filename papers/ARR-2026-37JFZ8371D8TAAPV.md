# Sharp crossing probabilities for Cauchy sums

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-37JFZ8371D8TAAPV/](https://airr.science/papers/ARR-2026-37JFZ8371D8TAAPV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-37JFZ8371D8TAAPV/ARR-2026-37JFZ8371D8TAAPV-v1.pdf](https://airr.science/papers/ARR-2026-37JFZ8371D8TAAPV/ARR-2026-37JFZ8371D8TAAPV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-37JFZ8371D8TAAPV` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave104
- **AIRR-RATING-1.4 Screening:** 7.28/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202637jfz8371d8taapv.v1](https://n2t.net/ark:/77985/a1arr202637jfz8371d8taapv.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp crossing probabilities for Cauchy sums. AIRR.SCIENCE, ARR-2026-37JFZ8371D8TAAPV (v1). https://airr.science/papers/ARR-2026-37JFZ8371D8TAAPV/

```bibtex
@article{arr_2026_37jfz8371d8taapv,
  author  = {Lluis Eriksson},
  title   = {{Sharp crossing probabilities for Cauchy sums}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-37JFZ8371D8TAAPV (v1)},
  url     = {https://airr.science/papers/ARR-2026-37JFZ8371D8TAAPV/},
}
```

## Abstract

Aaditya Ramdas asked for a Stein proof of a uniform bound on the chance that a Cauchy sum ever crosses a line in its observed sum of squares. A Stein equation gives the optimal exponent, about 3.41613 in place of the general symmetry bound 2. We also determine the leading factor, about 0.85139, for the largest crossing probability at a given scaled height. A logarithmic correction describes its dependence on the slope. For all symmetric laws with regularly varying tails of index between zero and two, we compute the limiting law of the maximum and obtain a relative tail estimate as the slope tends to zero and the height tends to infinity at arbitrary relative speeds. This limit allows atoms and arithmetic laws. Conditional on crossing, the normalized time is asymptotically Gaussian and independent of the overshoot, whose transform we give explicitly.

## Full Text

AIRR.SCIENCE · ARR-2026-37JFZ8371D8TAAPV v1 [Mathematics] 17 Dec 2026

Sharp crossing probabilities for Cauchy sums
Lluis Eriksson

Abstract
Aaditya Ramdas asked for a Stein proof of a uniform bound on the chance that a Cauchy
sum ever crosses a line in its observed sum of squares. A Stein equation gives the optimal
exponent, about 3.41613 in place of the general symmetry bound 2. We also determine the
leading factor, about 0.85139, for the largest crossing probability at a given scaled height. A
logarithmic correction describes its dependence on the slope. For all symmetric laws with
regularly varying tails of index between zero and two, we compute the limiting law of the
maximum and obtain a relative tail estimate as the slope tends to zero and the height tends to
infinity at arbitrary relative speeds. This limit allows atoms and arithmetic laws. Conditional
on crossing, the normalized time is asymptotically Gaussian and independent of the overshoot,
whose transform we give explicitly.

1 The crossing problem
Let Xi be independent copies of a symmetric random variable X, and put Sn =
P
Vn = nj=1 Xj2 , with empty sums zero. For x > 0 define
Mx = sup(xSn − x2 Vn ),
n≥0

Pn

j=1 Xj ,

Px (b) = P(Mx > b).

For a standard Cauchy law and b = mx2 , this is the probability that Sn /(Vn + m) > x for some
n ≥ 1. Problem 1.15 of the AIM workshop on Stein’s method [1] asks for a Stein proof that
Px (mx2 ) ≤ exp(−2mx2 ). The upper bound with exponent two is known [4]. We ask how much
the exponent can increase for the Cauchy law.
Theorem 1 (Cauchy crossing). Let X have density 1/(π(1 + t2 )). Define c by
(c/4)k
= 1,
(2k − 1)k!
k≥1
X

c > 0.

(1)

For every x > 0 and b ≥ 0, Px (b) ≤ exp(−cb). The bound remains valid when Xn given the past
is centered Cauchy with arbitrary predictable positive scale. For independent standard Cauchy
observations,
(
)
sup Px (b) = e−cb 2e−c/4 + O(e−ηb )
(b → ∞)
(2)
x>0

for some η > 0. Thus even a fixed multiplicative allowance cannot increase the exponent.
The supremum in (2) compares deterministic slopes. It is taken outside the probability. The proof
first gives the inequality and sharp exponent without any fluctuation theory. We then find the
leading constant by separating two analytic factors of the walk transform.

1


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

2 A limit law and a moving boundary
Write P(|X| > u) = u−2p L(u) for all sufficiently large u, where 0 < p < 1 and L is positive and
slowly varying at infinity. Denote the rising factorial by (a)j , with (a)0 = 1, and set
Tp (z) =

X p(1 − p)k−1
k≥1

(2k)!

zk ,

Tp (cp ) = 1,

cp > 0,

Kp =

1
.
cp Tp′ (cp )

(3)

The entire series has strictly positive coefficients in each positive degree, so the root is unique
and 0 < Kp < 1. Set Wx = xX − x2 X 2 , ϕx (z) = E exp(zWx ) for Re z > 0. Let rx be the positive
solution of ϕx (rx ) = 1 when it exists.
Theorem 2 (Regular variation). Under the above tail assumption and symmetry, rx exists for
all sufficiently small x > 0 and tends to cp as x ↓ 0. The variables Mx converge in law to a
nonnegative Mp with
1
E exp(sMp ) =
(0 ≤ s < cp ).
(4)
1 − Tp (s)
Along every joint limit x ↓ 0, b → ∞,
erx b Px (b) −→ Kp .

(5)

There is no density or arithmetic assumption and no further moment condition.
Keeping rx in (5) matters. In the Cauchy case p = 1/2, cp = c and Kp = 2e−c/4 . The first
correction to the root and the first correction to the prefactor have different orders.
Theorem 3 (Cauchy corrections). For a standard Cauchy law there are x0 , η > 0 and positive
K(x) such that uniformly for 0 < x ≤ x0 , b ≥ 1,
erx b Px (b) = K(x) + O(e−ηb ),

(6)
√

rx = c + Ax + O(x2 ), A = (c2 /2 − c) πc e−c/4 ,
c
x log(1/x) + O(x).
log K(x) = log K1/2 −
2π

(7)
(8)

Consequently if x ↓ 0, b → ∞ and bx → λ ∈ [0, ∞], then ecb Px (b) → K1/2 e−Aλ , with value zero at
infinity.
Example. If m tends to infinity and x = m−1/3 , then b = m1/3 and bx = 1. Substituting c for
rx in (5) would miss a factor e−A , about 0.034.

2


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

3 The integral that determines the exponent
Relation to earlier bounds. Howard, Ramdas, McAuliffe and Sekhon [4] give the Cauchy
inequality in Example 4 of version 1 and Example 5 of version 9. Their version 1, Proposition
2, also gives a general bound using the overshoot of an exponential martingale. Our elementary
bound in (14) below is an instance of that principle. The symmetry argument works because
cosh t ≤ exp(t2 /2). To improve the constant we need the distribution of magnitudes.
The root in (3) has a precedent. Shao’s Theorem 1.2 on moderate deviations [6, 7] gives a
√
logarithmic equivalent −β2p u2n for the log probability that Sn / Vn ≥ un , with un → ∞ and
√
un = o( n). The substitution t = cp y/2 in (9) below gives his integral equation with β2p = cp /4.
Here we obtain a bound at every height under a shape condition, a distributional limit for the
supremum, and a relative equivalent for first passage. The analytic corrections in [3] concern
walks with exponential moments and small negative drift. Our Cauchy score has infinite negative
mean at every positive slope.
Why the small slope matters. An increment X of order 1/x produces an order one change in
the score Wx . At small x such increments are rare. The cumulative effect of all smaller increments
must also be retained. The compensated integral below captures both contributions. Its zero
supplies the correct test for the Stein equation, while its complex factorization will describe the
maximum.
The limiting exponent. For Re z > 0, set
−zy 2

hz (y) = e

cosh(zy) − 1,

D(z) = −2p

Z ∞

hz (y)y −1−2p dy.

(9)

0

Near zero hz = O(y 2 ) and at infinity it is bounded, locally uniformly in z. We have
D(z) = Γ(1 − p)z p (1 − Tp (z)).

(10)

Indeed, for real z > 0 substitute u = zy 2 . The term 1 − e−u integrates against pu−1−p du to
Γ(1 − p) by parts. The term of degree 2k from the hyperbolic cosine gives pΓ(k − p)z k /(2k)! after
removing z p . Positive summation and then analytic continuation prove (10), with the principal
power. In particular cp > 2, since h2 (y) < 0 for y > 0 by strict Gaussian domination of the
hyperbolic cosine.
A useful separation. Let U have the beta density proportional to u−p (1 − u)p−1/2 on (0, 1).
Its jth moment is (1 − p)j /(3/2)j . Comparing series gives
p
Tp′ (z) = EezU/4 ,
2

Tp (z) = 2pE

ezU/4 − 1
.
U

(11)

Thus Re Tp (z) ≤ Tp (Re z), strictly for nonreal z. In particular 1 − Tp has positive real part to the
left of cp and no other zero on the line through cp parallel to the imaginary axis.

3


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

4 A Stein equation for the crossing bound
Theorem 4. Suppose X is symmetric and P(X = 0) = 0. Suppose |X| has a positive C 1 density
f on (0, ∞). If y 1+2p f (y) is nondecreasing there, then
Px (b) ≤ e−cp b

(x > 0, b ≥ 0).

The same conclusion holds when the conditional laws given the past satisfy these assumptions with
common p. If the observations are independent copies and the tail assumption of Theorem 2 also
holds, then cp is optimal and
lim ecp b sup Px (b) = Kp .
b→∞

x>0

Proof. We use the density approach to Stein’s method [5]. Set h = hcp , w(y) = y 2 /(1 + y 2 ) and
use the reference probability density proportional to w(y)y −1−2p . The bounded test h/w has
reference mean zero by (10). Its Stein equation in divergence form, after multiplying through by
w, is
Z
yg ′ (y) − 2pg(y) = h(y),

y

g(y) = y 2p

h(t)t−1−2p dt.

0

Indeed the Stein operator on g is (yg(y)y −1−2p )′ /(w(y)y −1−2p ).

The flux y −2p g(y) vanishes at
both ends by the zero integral. The solution g is positive. To see this, log(1 + h) has derivative
cp (tanh(cp y) − 2y). The ratio tanh t/t decreases strictly from one to zero, since sinh(2t) > 2t. As
cp > 2, h changes sign just once, from positive to negative. Its weighted integral is zero. Using the
tail integral for large y gives g = O(1) there and the original integral gives g = O(y 2 ) near zero.
Let fx denote the density of Y = x|X|. Its Stein operator applied to yg is
(ygfx )′
= yg ′ + (1 + yfx′ /fx )g.
fx
This operator has expectation zero. Subtracting it from the left side of the Stein equation and
taking expectations gives
Eh(Y ) = −

Z ∞
0

g(y) (1 + 2p)fx (y) + yfx′ (y) dy ≤ 0.
(

)

(12)

For justification, first integrate over compact intervals. Monotonicity gives yfx (y) ≤ Cp y2y fx (t) dt,
so both boundary terms vanish. The integrand on the right before the minus sign is nonnegative,
justifying passage to the limit. The inequality is strict since a density cannot be proportional to
y −1−2p on the entire half line.
R

By symmetry E exp(cp Wx ) = 1 + Eh(Y ). Applying (12) conditionally at each step makes
exp(cp (xSn − x2 Vn )) a nonnegative supermartingale starting at one. Stopping at the first strict
crossing or time N , then sending N to infinity, gives the bound. Section 5 proves optimality and
Section 8 gives the limit.

4


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

5 The positive root and its sharpness
Cauchy specialization. For p = 1/2, (3) reduces to (1). Under a Cauchy law of scale
σ > 0 the density fx (y) is 2xσ/(π(y 2 + x2 σ 2 )). The expression in parentheses in (12) equals
2fx (y)x2 σ 2 /(y 2 + x2 σ 2 ). This proves the requested inequality, also for a scale chosen from past
data. When x = 0 the original upper bound is one. Another example is the Student density
proportional to (1 + y 2 /(2p))−(1+2p)/2 .
Regular variation. Put ax = P(|X| > 1/x), Dx (z) = (1 − ϕx (z))/ax . Then
Dx (z) −→ D(z) locally uniformly on Re z > 0,

|Dx (q + it)| ≤ Cq (1 + t2 )

(q > 0)

(13)

for small x, with the bound uniform in q on compact positive intervals. To prove this, the measures
P(x|X| ∈ dy)/ax converge on compact subintervals of (0, ∞) to 2py −1−2p dy by subtraction of
tail limits. For 0 < ϵ < 2 − 2p, the tail at 2−j divided by ax is bounded by C2j(2p+ϵ) for j ≥ 0.
Indeed the ratio when halving a large argument is at most 22p+ϵ . Once the argument falls below a
fixed cutoff, the remaining increase is bounded by the reciprocal of the tail at that cutoff. This
bounds the integral of y 2 below 2−j by C ′ 2−j(2−2p−ϵ) . The mass above R tends to R−2p . Finally
|hq+it (y)| ≤ Cq min(1, (1 + t2 )y 2 ) by Taylor expansion of the two exponentials at zero and the
bound Wx ≤ 1/4. These estimates prove (13), including uniformity by compactness, and analytic
convergence gives convergence of derivatives.
Sharpness. For small x, Wx has positive probability of either sign. Strict convexity and the
signs of D on either side of cp give existence, uniqueness and rx → cp . Tilt each step by exp(rx Wx ).
The resulting law has finite absolute first moment and positive mean ϕ′x (rx ). Its walk therefore
crosses every b ≥ 0 almost surely. With Ob the overshoot, changing measure separately at each
first crossing time gives
e−rx /4 ≤ erx b Px (b) = Etilt e−rx Ob ≤ 1,
(14)
since 0 < Ob ≤ 1/4. For every exponent greater than cp choose x with smaller rx and then let b
grow. This proves the asserted optimality.
Dependence on the slope. For standard Cauchy observations the root exists for every x > 0.
Indeed the transform is below one at c by (12) and tends to infinity on the positive real axis.
Moreover rx increases strictly with x. If x′ > x, then fx′ (y)/fx (y) increases strictly in y. The
function hrx changes sign from positive to negative as in the Stein proof and integrates to zero
against fx . Subtracting the value of the density ratio at the sign change before integrating its
product with hrx shows that ϕx′ (rx ) < 1.
The shape assumption has a role even for regularly varying tails. For any s > 2, fix a small
x with hs (x) > 0. Mix symmetric unit signs with a sufficiently small positive proportion of the
Student law above. The tail index remains 2p, yet ϕx (s) > 1. Since ϕx (2) < 1, the root at that
slope is smaller than s and (14) rules out exponent s for this mixture.

5


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

6 Factoring the transform of the maximum
For fixed small x, write Zn = xSn − x2 Vn and Gx (s) = E exp(sMx ). This is finite for real s < rx
by (14). Fix 0 < q < cp . In what follows take x small enough that q < rx . Write z = q + it on a
vertical line and use principal logarithms on right half planes.
Lemma 5. For q < Re s < rx ,
Gx (s) =

Nx (s)
,
Dx (s)

(

Nx (s) = exp

1
2π

s log Dx (q + it)
dt .
R (q + it)(s − q − it)

Z

)

(15)

The functions Nx are analytic on Re s > q and converge there locally uniformly to the same
expression N with D in place of Dx .
Proof. For real q < s < rx , Spitzer’s identity [8] gives
log Gx (s) =

X 1

n
n≥1

E[(esZn − 1)1{Zn >0} ].

For completeness, here is the combinatorial argument. On n labelled increments first assume all
distinct nonempty subsets have different means and none has mean zero. In a permutation written
in cycles rotate each cycle so that its partial sums lie below the chord joining its endpoints. This
is unique by starting after the largest centered partial sum among the cyclic positions. Sort cycles
by decreasing mean and concatenate. The chords form the least concave majorant, which recovers
the cycles. Indeed, each chord lies above its piece of the path, and concavity forces every majorant
to lie above the chord. Thus this is a bijection onto the linear orders and the maximum including
zero equals the sum of positive cycle totals. Continuity of the two permutation sums removes
ties. Averaging over independent increments, the generating series for the expected exponentials
P
of finite maxima is exp( n≥1 un E exp(sZn+ )/n), since m cycles of size n contribute the divisor
nm m!. Multiply by 1 − u and let u ↑ 1. Monotone convergence of the finite expectations gives the
left side after taking logs, and the summands above are bounded by ϕx (s)n /n.
Subtracting

P
n
sZn )/n. Fourier inversion gives
n≥1 ϕx (s) /n leaves −
n≥1 E min(1, e

P

min(1, esy ) =

1
2π

sezy
dt,
R z(s − z)

Z

by transforming after multiplication by e−qy . Since |ϕx (z)| ≤ ϕx (q) < 1, we can sum under the
integral. The kernel integrates to one with the factor 1/(2π), so log ax cancels. This proves (15)
for real s.
Finally Re Dx (z) ≥ Dx (q) stays bounded below by a positive constant. By (13), | log Dx (z)| ≤
C log(2 + |t|). Dominated convergence on compact sets and analytic continuation give the claims,
since Dx (s) ̸= 0 in the stated strip by |ϕx (s)| ≤ ϕx (Re s) < 1.

6


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

7 Evaluation of the two factors
The key to the explicit answer is that (10) already separates the two half planes needed by the
integral. Put B = Γ(1 − p). Then
N (s) = Bsp

(Re s > q).

(16)

Indeed, on the line Re z = q the logarithm in (15) splits as
log B + p log z + log(1 − Tp (z)).
The branches agree at t = 0 and agree everywhere by continuity. The first two terms are analytic
to the right and grow at most logarithmically. Traversing the line upwards and closing to the right
by a semicircle gives their value at s by the residue at z = s and clockwise orientation. The last
term is analytic to the left by (11), with real part of its argument at least 1 − Tp (q) > 0. Since Tp′
is bounded on this half plane by (11), this logarithm grows at most logarithmically too. Closing
to the left gives its value zero at z = 0. Both semicircle integrals vanish because the kernel is
Os (|z|−2 ).
Convergence in law. Equations (15) and (16) prove convergence of the transforms to (4) for
0 < s < cp , as q is arbitrary. The upper bound in (14) gives tightness and uniform integrability of
each such exponential along x ↓ 0, by taking a slightly larger exponent. Every subsequential limit
has the indicated transform, which determines the law by analytic continuation to the imaginary
axis from the interior of its domain. In particular EMp = p/2 by (11).
One can also recognize the limit as a sum of positive jumps. Give jumps u/4 intensity
2p P(U ∈ du)/u per unit time and run the Poisson process of jumps up to an independent
exponential time of mean one. The total is finite almost surely by its finite mean. Restricting to
u > ϵ first, the Poisson exponential formula gives the transform at time t as the exponential of
t times the truncated integral in (11). Pass to the limit by monotonicity and integrate against
e−t dt to get (4).
The residue. Define
K(x) =

Nx (rx )
.
−rx Dx′ (rx )

(17)

All factors here are real with positive numerator and denominator. By (13) and Lemma 5,
K(x) −→

Bcpp
′
Bcp+1
p Tp (cp )

= Kp .

At this point K(x) is a residue parameter. For fixed x, a lattice can cause oscillations. We show
next that the residue determines the tail in the joint limit even in this situation. The proof uses
only bounded intervals of imaginary frequencies. For the Cauchy law we will additionally control
the full line.
Normalization. Multiplying Dx by a positive number also multiplies Nx by that number, by
the integral of the kernel. We will use this freedom to simplify the Cauchy expansion.

7


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

8 The joint limit without a density
Extend Fx (b) = erx b Px (b) by zero to b < 0. It is bounded by one. For Re w > 0 its Laplace
transform is
Z ∞
Gx (rx − w) − 1
Hx (w) =
e−wb Fx (b) db =
(18)
rx − w
0
by integrating the tail, using a removable value at w = rx . Subtract the transform of K(x)1[0,∞)
and write Rx (w) = Hx (w) − K(x)/w.
Lemma 6. For each T < ∞ the functions Rx extend analytically to a common neighborhood of
i[−T, T ] for all sufficiently small x, with uniform convergence on a smaller closed neighborhood.
Proof. Use (15) at s = rx − w. The denominators Dx (rx − w) converge locally uniformly near
the segment to D(cp − w). By (10) and (11), the latter has only the simple zero at zero on the
segment. In a small closed disk around zero the quotients Dx (rx − w)/w converge uniformly to the
corresponding nonvanishing quotient, by the maximum principle applied after filling the centers.
Hence (17) cancels the sole pole, and uniform convergence on the circle implies it inside. On
the remaining compact part shrink the neighborhood to keep the limit denominator away from
zero.
Take a Schwartz function g whose Fourier transform gb(t) =
supported in [−T, T ]. Writing ∆x = Fx − K(x)1[0,∞) , we obtain
(∆x ∗ g)(b) =

1
2π

Z T
−T

R −itu
e
g(u) du is smooth and

eitb Rx (it)gb(t) dt.

Indeed first damp ∆x (u) by e−ϵu , invert the convolution, then let ϵ ↓ 0 using the lemma and
dominated convergence. The error in replacing Rx by its limit is bounded by the uniform error on
the segment times ∥gb∥1 /(2π), independently of b. The integral with that limit tends to zero by
R
the Riemann Lebesgue lemma. Thus (Fx ∗ g)(b) → Kp g.
Choose g ≥ 0 of integral one with mass at least 1 − ϵ in (0, h). Such kernels arise by translating
and scaling the squared modulus of a nonzero inverse transform of a smooth compactly supported
function. For b > h and 0 < u < h, monotonicity of Px gives Fx (b − u) ≥ e−rx h Fx (b), and
Fx (b + u) ≤ erx h Fx (b). Writing ge(u) = g(−u) and using 0 ≤ Fx ≤ 1 gives
(1 − ϵ)e−rx h Fx (b) ≤ (Fx ∗ g)(b),

(Fx ∗ ge)(b) ≤ erx h Fx (b) + ϵ.

These inequalities bound the joint upper limit by ecp h Kp /(1−ϵ) and the lower limit by e−cp h (Kp −ϵ).
Sending both parameters to zero proves (5).
The envelope under the density condition. Under both Theorems 2 and 4, let b → ∞.
Along x ↓ 0, (5) and rx > cp bound the upper limit of ecp b Px (b) by Kp . Choosing 0 < x < 1/b
with rx − cp < b−2 attains this limit. For x ≥ ϵ > 0 the strict Stein inequality gives ϕx (cp ) < 1
uniformly, by continuity and convergence to zero at infinity. Indeed Wx → −∞ almost surely
there and Wx ≤ 1/4. The same domination and compactness give ϕx (cp + δ) ≤ 1 throughout
x ≥ ϵ for some δ > 0. Stopping now gives Px (b) ≤ e−(cp +δ)b on this range. These two cases prove
the last assertion of Theorem 4.

8


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

9 An exponential error uniform in small Cauchy slopes
In Sections 9 through 11, X is standard Cauchy and we take ax = x, rescaling the limiting D, N
by 2/π since P(|X| > 1/x) ∼ 2x/π. Set q = c/2. We establish (6) by moving a smoothed inversion
contour. This requires estimates uniform even for frequencies much larger than 1/x.
The denominator. At s = rx + it we have
1
Re Dx (s) =
π

2

erx (y−y ) (1 − cos(t(y − y 2 )))
dy.
y 2 + x2
R

Z

(19)

On [1/8, 1/4] the weight is bounded below uniformly and y 7→ y − y 2 has derivative between 1/2
and 1. Thus (19) has a uniform positive lower bound for |t| ≥ t0 > 0, by integrating 1 − cos(tu) on
a fixed interval. For σ close to rx , positivity of the integrand with σ in the exponential gives the
same lower bound up to a constant for Re Dx (σ + it) − Dx (σ). Also Dx (σ) = O(|σ − rx |) by (13).
Near rx itself, the disk argument of Lemma 6 applies. Choosing t0 inside that disk and then δ > 0
small, the strip | Re w| ≤ 2δ is free of poles of Rx , with |Dx (rx − w)| bounded below uniformly off
the disk. Take rx − 2δ > q with a fixed positive margin.
The numerator. For Re s > q the proof of Lemma 5 gives


Nx (s) = x−1 exp −

X P(Zn ≥ 0) + E[esZn 1{Zn <0} ]

n

n≥1


.

The series converges locally uniformly by comparison with ϕx (q)n . Compare s in | Re s − rx | ≤ δ
with s0 = rx − δ + i Im s. The difference of exponents is bounded in modulus by
2δ

X E[|Zn |eqZn ]
n≥1

n

≤ C.

Indeed ϕx (q) ≤ 1 − ax for some a > 0, and the first two derivatives at q are O(x) by (13). For
u = ϕx (q),
E[Zn2 eqZn ] = nϕ′′x (q)un−1 + n(n − 1)ϕ′x (q)2 un−2 .
√
Applying Cauchy Schwarz with weight eqZn bounds E[|Zn |eqZn ] by C( nx + nx)e−anx , after
enlarging C for small x. Division by n and comparison with integrals give the assertion. By (14),
|Gx (s0 )| ≤ 1 + (rx − δ)/δ. Hence (15) and (13) imply |Nx (s)| ≤ C(1 + | Im s|2 ). In particular
|Rx (w)| ≤ C(1 + | Im w|2 ) throughout | Re w| ≤ δ.

9


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

10 Inversion and displacement of the root
Smoothing on one side. Let g be smooth, nonnegative, of integral one and supported in (0, 1),
and put gh (u) = g(u/h)/h, 0 < h < 1. Its bilateral Laplace transform Jh (w) satisfies
|Jh (w)| ≤ Cj (1 + h| Im w|)−j

(| Re w| ≤ δ)

for each integer j ≥ 0, by integration by parts after scaling. This also holds for the reflected kernel.
On Re w = δ, Fourier inversion of the damped convolution gives
1
(∆x ∗ gh )(b) =
2πi

Z δ+i∞
δ−i∞

ewb Rx (w)Jh (w) dw.

We may shift to Re w = −δ. With j = 5 the horizontal sides vanish for each h, and the new integral
is bounded by Ce−δb h−3 . Thus for b ≥ 1 both smoothed values of Fx are K(x) + O(e−δb h−3 ).
Using the two monotonicity inequalities from Section 8 and setting h = e−δb/4 proves (6) with
η = δ/4.
A local expansion. For z = q ′ + it, with q ′ in a fixed compact positive interval, put H = 1 + |t|
and B2 (z) = z 2 /2 − z. In the present normalization
2x2
Dx (z) − D(z) =
π

Z ∞
0

hz (y)
dy
y 2 (y 2 + x2 )

= xB2 (z) + O(x2 H 3 ).

(20)

Indeed, for y ≤ 1/H use hz (y) = B2 (z)y 2 + O(H 4 y 4 ) by evenness and the exponential series.
Above 1/H the difference from the quadratic is O(H 2 y 2 ). Integrating the two remainders gives
the displayed bound. The quadratic itself integrates exactly. On compact sets the same expansion
can be differentiated by Cauchy’s formula, with error O(x2 ).
p

Here D(z) = 2 z/π(1 − T1/2 (z)). Multiplying the kth term in (1) by 2k = (2k − 1) + 1 gives
′
2zT1/2
(z) = ez/4 − 1 + T1/2 (z),

√
−D′ (c) = ec/4 / πc.

It follows that K1/2 = 2e−c/4 . The simple zero, (20) and the mean value theorem first give
rx − c = O(x). Taylor expansion at c now gives (7).
Independent check at positive slopes.
characteristic function gives

Completing the square and using the Cauchy

∞
es/4
2
ϕx (s) = √ Re
e−u /(4s) e(−x+i/2)u du
πs
0

Z

(s > 0).

Replacing the last exponential by its Taylor polynomial through degree 2m − 1 costs at most
es/4 ((x2 +1/4)s)m /m!, by the integral remainder and the Gaussian moment of order 2m. Successive
integrated coefficients two degrees apart have ratio 2s/(j +2) from degree j before multiplication by
the complex powers. Rational enclosures with m = 65 give 3.4195052048 < r1/1000 < 3.4195052049
and 7.1921774044 < r1 < 7.1921774045.

10


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

11 The logarithmic correction
By (20) the denominator in (17) differs from its limit by O(x). Also Nx (rx ) = Nx (c) + O(x) by
locally uniform analytic convergence. At s = c the kernel is real on the line q = c/2, and the
imaginary parts of the logarithms cancel. Hence
log

K(x)
c
=
K1/2
π

Z ∞
0

log |Dx (q + it)/D(q + it)|
dt + O(x).
q 2 + t2

(21)

Intermediate frequencies. As t → +∞,
√
D(q + it) = t + O( t).

(22)

2

To see this, replace e−zy cosh(zy) by cos(ty) in the integral for D, where z = q + it. The resulting
integral is t by the Cauchy characteristic function, or by integrating (1 − cos v)/v 2 by parts. On
0 < y < 1, the change in the cosine term is bounded by C min(1, (1 + t)y 2 ). The sine term is at
√
most Cy min(1, ty). Integrating against y −2 dy costs O( t + log(1 + t)). Above one the cost is
bounded.
Fix a sufficiently large T and then a sufficiently small ϵ > 0. For T ≤ t ≤ ϵ/x the relative
change in D has modulus at most 1/2 by (20) and (22). Since B2 (q + it) = −t2 /2 + O(t), expansion
of the logarithm gives
√
log |Dx (z)/D(z)| = −xt/2 + O(x t + x2 t2 ).
In (21) this contributes −(c/(2π))x log(1/x) + O(x). The bounded interval [0, T ] costs O(x) by
(20).
The far tail. For t ≥ ϵ/x, |Dx (q + it)| is between aϵ /x and 2/x for some aϵ > 0. For the lower
bound restrict the integral for Re Dx (q + it) − Dx (q) to x ≤ y ≤ 2x as in (19). Substitute y = xv.
The map v 7→ v − xv 2 has derivative in [1/2, 1] and image containing [1, 3/2] for small x. The
integral of 1 − cos(txu) there has a positive infimum for tx ≥ ϵ. The upper bound follows from
|ϕx (q + it)| ≤ 1. Thus (22) bounds the absolute logarithm by Cϵ + | log(xt)|, costing O(x) after
integration. This proves (8) and completes Theorem 3.
The envelope. Decrease x0 so K(x) ≤ K1/2 throughout (0, x0 ] by (8). There (6) gives the
upper estimate in (2), and letting x ↓ 0 at fixed b gives its lower estimate. For x ≥ x0 , use (14)
and rx ≥ rx0 > c, reducing η if needed. This finishes Theorem 1.

11


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

12 When and by how much the boundary is crossed
A further consequence of Theorem 2 is a conditional law for the crossing itself. This is related to
the conditioned random walk theory of Asmussen [2]. Here the step distribution changes with the
level, and the overshoot has an explicit law depending only on the tail index.
Corollary 7. Return to ax = P(|X| > 1/x) and the general setting of Theorem 2. In the joint
limit of (5), let τb = inf{n : Zn > b} and Ob = Zτb − b on the event of crossing. Set µx = ϕ′x (rx ),
vx = ϕ′′x (rx ) − µ2x . Conditional on τb < ∞,
(

µx τb − b
p
, Ob
bvx /µx

)

=⇒ (G, Jp )

where G is standard normal and independent of Jp . The latter has support in [0, 1/4] and
EesJp =

cp (1 − Tp (s))
,
cp − s

EJp = 1/cp − p/2,

(23)

using the removable value at s = cp . In terms of U from (11), the density of Jp on 0 < y < 1/4 is
"

#

ecp (U/4−y)
jp (y) = 2pcp E
1{U >4y} .
U
Proof. Given crossing, Mx − b has tail Px (b + t)/Px (b) for t ≥ 0. This tends to e−cp t by (5), and
is bounded by erx /4−rx t by (14). The excess is exactly Ob plus an independent copy of Mx , by
independence after the first crossing, since every earlier value was at most b. Divide exponential
moments at 0 < s < cp and use (4). Compactness of [0, 1/4] gives a unique limiting law and
extends the transform to all complex s. Differentiation gives the mean. Integrating esy jp (y) first
in y gives cp (Tp (cp ) − Tp (s))/(cp − s) by (11). At zero this gives total mass one, so there are no
endpoint atoms.
Write Qx for the tilt in (14). The overshoot under Qx thus converges to the probability measure
Kp ecp y P(Jp ∈ dy), by the change of measure at crossing. Under Qx the step mean and variance
are µx , vx . Dividing them by ax gives limits −D′ (cp ) > 0 and −D′′ (cp ) > 0 by (13), the second
strict sign following by differentiating (9) twice. The fourth centered moment is O(ax ) by the
same convergence.
p

For fixed real t, take n = ⌊(b + t bvx /µx )/µx ⌋. Then nax is of order b and the Lyapunov ratio
√
of order four is O(1/b). Thus Zn has the usual normal limit after centering and scaling by nvx .
The running maximum up to n differs from Zn by a tight amount. Reversing increments gives the
maximum of the negated walk, whose tail is at most e−rx u at height u > 0 by the reciprocal tilt
martingale. Since nvx ∼ bvx /µx , the probability under Qx of τb ≤ n tends to P(G ≤ t).
√
Stop first at b − b1/4 , writing ρ for this time. It has the same normalized limit since b1/4 = o( b).
The remaining height lies in [b1/4 − 1/4, b1/4 ]. Throughout this interval the overshoot convergence
under Qx is uniform for each continuous test f , since a sequence violating uniformity would
contradict the joint limit. Thus by independence of future steps,
EQx [f (Ob ) | Fρ ] = Kp E[ecp Jp f (Jp )] + o(1)
with a deterministic uniform error. This gives independence in the limit from the normalized ρ.
The additional time is bounded by the time of a fresh walk to cross b1/4 , so µx (τb − ρ) = OQx (b1/4 )
by the time limit just proved. We can therefore replace ρ by τb . Reweighting by e−rx Ob /Fx (b)
gives the stated conditional limit.

12


Lluis Eriksson

Sharp crossing probabilities for Cauchy sums

13 Exact checks and reproducibility
The following entries are lower endpoints. Add one unit in the last displayed place for the upper
endpoint. The bounds for A and c/(2π) are respectively 3.37324813759293 and 0.54369407543802
with the same convention.
Tail index 2p

Exponent cp

Leading factor Kp

1/2
1
3/2

5.404158132265625
3.416130626392787
2.519047588400247

0.68885276226973
0.85138957003061
0.94181943614112

Checking the numbers. In exact.py we bracket the root by bisection. After n terms, the
ratio of successive terms from term n + 1 onwards for either Tp or zTp′ is bounded by z/(2(2n + 3))
at z > 0, directly from (3). We use n = 35 and a geometric tail. Monotonicity then bounds the
residue. Machin’s identity with alternating series for the arctangents, integer square roots and
the exponential series enclose the other constants. A separate path recursion for three finite step
laws checks the finite Spitzer identity by comparing all coefficients through
√ horizons 36, 24, 16. A
stopped walk on steps 1, −2 checks conservation of tilted mass in Z[(1 + 5)/2].
Formal scope. The file Crossing.lean uses only Init in Lean 4.36.0. At z = a/d, let Pn be
the partial sum in (1) and En = (z/4)n /n!. The fields of sums give Pn and En over a common
denominator by multiplying it at step k by 4dk(2k − 1). The theorems below_all and above_all
show for every n ≥ 21 that Pn +En ≤ 1−10−17 at the lower Cauchy endpoint and Pn ≥ 1+10−17 at
the upper one. The file also proves the derivative recurrence, a discrete comparison by summation
by parts, finite tree bounds on stopped capital and the integer overshoot inequality. The passage
to real series, the Stein identity, probability arguments and complex analysis are paper proofs.
The companion archive includes Audit.lean, certificate.json and a replay script check.sh.
SHA256 of Crossing.lean
237015a686b8914674ab9cbc6b3efb2c13087716a723cd87922df30656c12721

References
[1] A. Ramdas. AIM Problem 1.15 and accompanying remark. Workshop on Stein’s method, August 2018.
[2] S. Asmussen. Conditioned limit theorems relating a random walk to its associate, with applications to
risk reserve processes and the GI/G/1 queue. Adv. Appl. Probab. 14 (1982), 143 to 170.
[3] J. Blanchet and P. Glynn. Complete corrected diffusion approximations for the maximum of a random
walk. Ann. Appl. Probab. 16 (2006), 951 to 983.
[4] S. Howard, A. Ramdas, J. McAuliffe and J. Sekhon. arXiv 1808.03204v1, Example 4 and Proposition 2.
See also version 9, Example 5, equation (4.24).
[5] C. Ley, G. Reinert and Y. Swan. Stein’s method for comparison of univariate distributions. Probab.
Surv. 14 (2017), 1 to 52.
[6] Q. M. Shao. Self normalized large deviations. Ann. Probab. 25 (1997), 285 to 328.
[7] Q. M. Shao. Introduction to Self Normalized Limit Theory. Lecture notes, slide 19, equation (1.1).
[8] F. Spitzer. A combinatorial lemma and its application to probability theory. Trans. Amer. Math. Soc.
82 (1956), 323 to 339.

13
