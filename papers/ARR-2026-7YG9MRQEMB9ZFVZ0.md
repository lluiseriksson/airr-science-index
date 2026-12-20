# Sharp bounds for intermediate growth of real zeros

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7YG9MRQEMB9ZFVZ0/](https://airr.science/papers/ARR-2026-7YG9MRQEMB9ZFVZ0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7YG9MRQEMB9ZFVZ0/ARR-2026-7YG9MRQEMB9ZFVZ0-v1.pdf](https://airr.science/papers/ARR-2026-7YG9MRQEMB9ZFVZ0/ARR-2026-7YG9MRQEMB9ZFVZ0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7YG9MRQEMB9ZFVZ0` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave98
- **AIRR-RATING-1.4 Screening:** 7.64/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267yg9mrqemb9zfvz0.v1](https://n2t.net/ark:/77985/a1arr20267yg9mrqemb9zfvz0.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp bounds for intermediate growth of real zeros. AIRR.SCIENCE, ARR-2026-7YG9MRQEMB9ZFVZ0 (v1). https://airr.science/papers/ARR-2026-7YG9MRQEMB9ZFVZ0/

```bibtex
@article{arr_2026_7yg9mrqemb9zfvz0,
  author  = {Lluis Eriksson},
  title   = {{Sharp bounds for intermediate growth of real zeros}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7YG9MRQEMB9ZFVZ0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7YG9MRQEMB9ZFVZ0/},
}
```

## Abstract

For every 0<r<1/2 and D>0 we give a single decreasing sequence of positive bounded multipliers for which the expected number of real zeros of the Gaussian sections is asymptotic to Dn^r. This answers Oanh Nguyen's AIM Problem 1.7. We determine the least growth of the variances after geometric rescaling needed to sustain that count. Equality is characterized by a local Gaussian limit at typical radii. Keeping the same limiting log sum, we realize every constant from zero to the optimum. Exceptional degrees permit an extra factor of n. We obtain sharp constants for both effects and realize them in one sequence.

## Full Text

AIRR.SCIENCE · ARR-2026-7YG9MRQEMB9ZFVZ0 v1 [Mathematics] 19 Dec 2026

PROBABILITY

/

RANDOM POLYNOMIALS

Sharp bounds for intermediate growth
of real zeros
Lluis Eriksson
For every 0 < r < 1/2 and D > 0 we give a single decreasing sequence of positive bounded
multipliers for which the expected number of real zeros of the Gaussian sections is asymptotic
to Dnr . This answers Oanh Nguyen’s AIM Problem 1.7. We determine the least growth of the
variances after geometric rescaling needed to sustain that count. Equality is characterized by
a local Gaussian limit at typical radii. Keeping the same limiting log sum, we realize every
p
constant from zero to the optimum. Exceptional degrees permit an extra factor of log n. We
obtain sharp constants for both effects and realize them in one sequence.

1 The cost of a persistent power law
Let ξ k be independent standard real Gaussians. Write Rn for the expected number of real roots
of Pn (z) = ∑nk=0 ck ξ k zk . Take c0 = 1, and allow other terms to vanish. A common scalar and a
geometric factor in ck do not affect Rn . When the deterministic series has radius 0 < ρ < ∞, set
bk = log(c2k ρ2k ),

log 0 = −∞,

α = 2r,

A = max{0, lim sup bk /kα }.
k→∞

Thus lim sup bk /k = 0 by the radius formula. We work throughout with 0 < α < 1.
Theorem 1. For finite A,

r

K ( A)
Rn
,
lim inf r ≤
n→∞ n
π

K ( A) = 2

A (1 − α )
.
α

For A > 0 the choice
ck = exp{( Akα − λk )/2},

λ > A,

(1)
π 2 D2 α

gives convergence to this bound. Thus Rn ∼ Dnr with D > 0 requires A ≥ 4(1−α) , with equality
attainable.
The AIM question [1] asks for nr+o(1) under boundedness alone. In particular (1) uses
every monomial. If the multipliers are bounded and ρ = 1, there is even a subsequence with
Rn = O(log n), as shown below. Thus a persistent positive power forces exponential decay or
faster. This last assertion allows any fixed initial string of zero terms by removing the common
monomial, which changes the count by at most a constant.
p

Related work. Schehr and Majumdar [3] studied variances e−k , finding powers n p/2 for
1 < p < 2 and logarithmic growth for 0 < p < 1. In (1) the remaining exponent after rescaling
is positive and concave. Do, Nguyen and Vu [4] prove logarithmic estimates under polynomial
growth conditions. The upper bound here uses only an upper envelope and allows arbitrary
gaps.

1


Intermediate growth of real zeros

Lluis Eriksson

2 Length, endpoints and the integer lattice
Use u = −2 log(|z|/ρ) and set
n

Fn (u) = log ∑ ebk −ku ,

Pr( J = k ) = ebk −ku− Fn (u) .
u

k =0

Then − Fn′ = Eu J and Fn′′ = Varu J. The length formula of Edelman and Kostlan [2] gives
Z q
πRn =
Fn′′ (u) du.
R

(2)

p
Indeed, on the positive ray the unit vector proportional to (ck ρk e−ku/2 )k has speed Fn′′ /2. The
negative ray has the same speed. The formula also follows by summing Gaussian sign change
probabilities, each equal to the angle divided by π, on refining partitions. Roots are almost
surely simple by conditioning on the constant term, and the degree bounds the counts. The
constant case is immediate.
Lemma 2. For a log sum F of the above form with b0 = 0, put m = − F ′ . For T > 0,
Z ∞√
Z ∞

T

F ′′ du ≤ π ⌈m( T )⌉,

m( T ) ≤ F (0)/T,

(3)

uF ′′ (u) du = F (0).

(4)

If the degree is at most n, H ≥ F (0) and 0 < H < n2 , then
q
Z ∞√
√
√
F ′′ du ≤ H log(n/ H ) + (1 + π ) H + π.

(5)

0

0

Proof. For each integer j, the expectation of ( J − j)( J − j − 1) is nonnegative. Hence F ′′ ≥

(m − j)( j + 1 R− m) when j ≤ m ≤ j + 1. On changing variable from u to m, each unit interval
1
costs at most 0 [ x (1 − x )]−1/2 dx = π. Convexity gives the second bound in (3).√Integration by
parts gives (4), since F√and F ′ decay exponentially at infinity. Split at H/n and H. The initial
R
interval costs at most H by Cauchy and F ′′ ≤ n. On the middle interval apply Cauchy with
weight u and use (4). Finish with (3).
For u ≤ 0 reverse the coefficients around the last nonzero index d, subtract bd , and change
the sign of u. This changes F only by an affine term after reflection. In particular if both
endpoints are within O(1) of the maximum log variance, then Rn = O(log(n + 1)).
Bounded rescaled variances. If sup bk < B < ∞, choose successive strict record minima n of
( B − bk )/k over k ≥ 1. There are infinitely many since the infimum is zero. Adding k( B − bn )/n
to bk puts both endpoints within B of the maximum. This proves the assertion for ρ = 1 and
handles bounded bk in Theorem 1.

2


Intermediate growth of real zeros

Lluis Eriksson

3 The active range of radii
Put f n (s) = n−α Fn (snα−1 ). Thus −1 ≤ f n′ ≤ 0 and πRn /nr =
a define
s a = aα,

x a (s) = ( aα/s)1/(1−α) ,

R p
R

f n′′ . For a positive constant

ga (s) = sup( ax α − sx ) = a(1 − α) x a (s)α ,
x ≥0

g′a (s) = − x a (s),

g′′a (s) =

x a ( s )2− α
aα(1 − α)

Z ∞q

,

sa

g′′a (s) ds = K ( a).

The last identity follows by changing variable to x a . With 0 ≤ x ≤ 1 in the supremum the result
is a − s up to s a and ga thereafter. Denote this restricted function by Ga . It has a continuous
first derivative.
Lemma 3. For arrays with b0 = 0 and bk ≤ C (1 + kα ) uniformly,

lim lim sup

S→∞

n→∞

Z ∞p
S

f n′′ = 0.

If A > 0 is as in Theorem 1, then f n ≤ G A + o (1) uniformly on s ≥ 0.
Proof. The normalized log sum exceeds its largest normalized exponent by at most n−α log(n +

1). This gives the second assertion since maxk≤n (bk − Akα )+ = o (nα ). For the first assertion
take C > 0. On [ T, 2T ] the squared length is at most
T | f n′ ( T )| ≤ 2 f n ( T/2) ≤ 2gC ( T/2) + 2n−α (C + log(n + 1)).
Sum the square roots on dyadic intervals from S up to n1−α . The first terms sum to
O(S−α/(2(1−α)) ), and the errors to o (1). Beyond that point (3) applies at u = 1, with
m(1) ≤ ∑ k exp(C + Ckα − k ) < ∞. Its cost after normalization tends to zero.
An elementary saddle estimate. For bk = akα and fixed s > s a , let x = x a (s) and y =
(k − nx )/n1−r . After subtracting nα ga (s) the exponents converge uniformly for bounded y to
−y2 /(2g′′a (s)). They are bounded above by − aα(1 − α)y2 /2 since the second derivative of ax α
on (0, 1] is at most − aα(1 − α). Riemann sums with mesh nr−1 therefore give convergence of
the first two moments of y to the corresponding normal moments. In particular
f n′′ (s) = Var(y) −→ g′′a (s).

(6)

Fatou gives the lower bound K ( a) for the normalized length. The following comparison gives
the upper bound at every degree for this example and on a suitable subsequence in general.

3


Intermediate growth of real zeros

Lluis Eriksson

4 A comparison with an exact remainder
p
Fix a > 0, abbreviate g = ga and write w = 1/ g′′ . Thus w is a positive constant times s1+ β/2
with β = α/(1 − α) > 0. The key fact is w′′ > 0. For any smooth convex f put h = f − g. On
each interval [s a , T ] one has
2

Z p

(

f ′′ −

p

g′′ ) +

Z

w(

p

f ′′ −

p

g′′ )2 = [wh′ − w′ h]sTa +

Z

w′′ h.

(7)

R
Expanding the square gives wh′′ , and two integrations by parts give the right side. This
formula retains the entire error of replacing a square root by its tangent. The positive weight
on h allows an upper bound on the log sum to control its second derivative in the integral. The
lower endpoint is chosen where the reference curve has the most negative possible slope of f n .
At T the boundary expression for f = f n is at most
w( T )| g′ ( T )| + w′ ( T ) g( T ) = O( T − β/2 ),

(8)

since f n ≥ 0 and f n′ ≤ 0. At s a its negative is at most w′ (s a )h(s a ) since g′ (s a ) = −1.
Proposition 4. Suppose A > 0. Along any subsequence with bn = maxk≤n bk and bn /nα → A the

normalized length has upper limit at most K ( A). If equality holds in Theorem 1, then along every such
subsequence, for each compact interval I ⊂ (s A , ∞),
Z
Z p
q
(9)
| f n − g A | ds → 0,
( f n′′ − g′′A )2 ds → 0.
I

I

Proof. The record condition and (5) on the reversed coefficients give cost O(log n)/nr on s ≤ 0.

At s A the endpoint term gives f n (s A ) ≥ g A (s A ) − o (1). The right secant to s A + δ, Lemma 3
and then δ ↓ 0 give f n′ (s A ) → −1. The cost on [0, s A ] is therefore o (1) by Cauchy. Use (7)
with a = A and the uniform upper bound from Lemma 3, first at fixed T, then let T tend to
infinity using (8) and Lemma 3. This proves the bound. At equality the two nonnegative costs
p
R ′′
R
p
w ( g A − f n )+ and I w( f n′′ − g′′A )2 must both tend to zero by the same estimate, giving
I
(9).
Take indices j with b j /jα → A > 0 and maximize bk up to j. The maximizing index n satisfies
n/j → 1 and meets both conditions. This proves Theorem 1 for A > 0, including convergence
in (1) by (6). If A = 0 and bk is unbounded above, take record indices. On [0, S] use Cauchy on
[0, δ], then | f n′ (δ)| ≤ 2 f n (δ/2)/δ = o (1) on the rest. The two tails are handled as before. This
completes the proof.

4


Intermediate growth of real zeros

Lluis Eriksson

5 Why equality forces frequent large coefficients
It is possible for the last variance to be tiny, so that a large part of the length lies on s < 0. A
proof of rigidity must therefore reach beyond the records used for the upper bound. The next
estimate controls the effect of an earlier group of large coefficients.
Lemma 5. Suppose A > 0 and A/2 ≤ a < A is fixed. Consider a subsequence of pairs l < n with

l → ∞, l/n → d, bn ≥ anα and bk ≤ akα for l < k < n. There are constants d0 > 0 and C depending
only on A, α such that if d ≤ d0 , then
lim sup πRn /nr ≤ K ( a) + C ( A − a)dr .
Proof. First lower bn to anα . Restoring it adds at most π to the length in (2). Indeed the unit

coefficient curve is (cos θ v, sin θ ) with v the unit curve omitting
the final coordinate and θ
p
′
monotone in [0, π/2], after fixing the final sign. Its speed is (θ )2 + cos2 θ ∥v′ ∥2 . Raising bn
decreases the cosine. The old speed is at least the old cosine times ∥v′ ∥. The new speed is at
most the new cosine times ∥v′ ∥ plus the absolute angular speed. The extra integrated speed is
therefore at most π/2 before the factor two in (2).
For the modified array, choose d0 so small that A(2d0 )α < A(1 − α)/4. The indices up to l
give normalized exponents at most A(2d0 )α + o (1) for s ≥ 0. At s a they are strictly below the
endpoint. All other exponents at s a are bounded by the tangent value a − s a . Thus the endpoint
is maximal there. Reversing at this tilt and using (5) gives o (1) normalized cost on the entire
ray s ≤ s a .
For s ≥ s a , the terms up to l exceed ga by at most

( A − a) min{(l/n)α , x A (s)α } + o (1).
Indeed one bound follows by subtracting a(k/n)α from A(k/n)α . The other follows by
evaluating both unrestricted suprema at the maximizer for A. This also bounds f n − ga
since the log sum incurs o (1). Now use (7) and (8). At s a the excess costs O(( A − a)dα ) in the
limit. The integral costs at most a constant times

( A − a)

Z ∞
0

s β/2−1 min{dα , s− β } ds = O(( A − a)dr ).

For d > 0 split at d−(1−α) . For d = 0 the integral vanishes. The o (1) errors are taken at fixed T
before sending T to infinity. Lemma 3 applies uniformly and the weight constants are bounded
for A/2 ≤ a ≤ A.

5


Intermediate growth of real zeros

Lluis Eriksson

Theorem 6. For 0 < A < ∞, equality in Theorem 1 is equivalent to

f n′′ −→ g′′A

in L1loc ((s A , ∞)).

(10)

At equality f n → G A locally uniformly on [0, ∞), and maxk≤n bk ∼ Anα .
Proof. Suppose equality holds. Since K ( A) − K ( a) ≥ c( A − a) for A/2 ≤ a < A with c > 0

independent of a, Lemma 5 gives a single L > 1 with the following property. For each such
fixed a, every sufficiently large integer l has some n ∈ (l, Ll ] with bn ≥ anα . Otherwise take
the first index above l meeting this threshold and pass to a subsequence with l/n → d ≤ 1/L.
Choosing 1/L ≤ d0 and CL−r < c gives a contradiction.
We claim that along every subsequence of degrees j → ∞ there are indices k ≤ j with
k/j → 1 and bk /kα → A. If this fails, there exist 0 < η < 1, 0 < δ < A and arbitrarily large j
such that
bk ≤ ( A − δ)kα ((1 − η ) j ≤ k ≤ j).
(11)
Along these j take l = 2j and let a increase to A sufficiently slowly by a diagonal choice. This
gives 2j < n ≤ 2Lj with bn /nα → A. Take m maximizing bk up to n. As before m/n → 1.
Pass to a subsequence on which j/m → γ ∈ [1/(2L), 1/2]. Choose a nondegenerate compact
interval I with x A ( I ) strictly inside ((1 − η )γ, γ). On this interval (11) lowers the normalized
maximum for f m by a fixed positive amount below g A . Indeed the maximizing x is unique and
stays a positive distance from the complement of the affected interval, where strict concavity
gives a uniform loss. Inside it the loss is at least δ(k/m)α . The log sum error vanishes. This
contradicts the first part of (9).
The claim implies the asserted maximum estimate. For fixed s ≥ 0 use the same claim
at j = ⌊n min(1, x A (s))⌋, using j = n at zero. This supplies a term attaining G A (s) + o (1).
Lemma 3 gives the upper bound, and the common Lipschitz bound gives local uniform
convergence.
For arbitrary n, choose m maximizing bk up to 2n. Then m/n → 2 and Proposition 4 gives
(10) along m by Cauchy applied to the difference of squares. On a compact I ⊂ (s A , ∞), adding
the terms from n + 1 to m to the sum for f n has exponentially small relative effect. Indeed the
exponent at x ≥ 1 is uniformly below g A (s) there, while f n → g A on I. Polynomial factors
from two derivatives preserve this estimate. Hence, writing q = m/n,
f n′′ (s) = q2−α f m′′ (q1−α s) + o (1)

( s ∈ I ).

The same scaling holds exactly for g′′A . This proves necessity. Conversely (10) gives convergence
√
√
of lengths on compact intervals by | x − y|2 ≤ | x − y|. Exhaustion gives the lower bound
K ( A), proving equality.

6


Intermediate growth of real zeros

Lluis Eriksson

6 A local characterization by the Gaussian field
There is a way to recognize equality from observations of the polynomial alone. Write g = g A
and
Z sq
α −1
g′′ (v) dv,
Xn (s) = Pn (ρe−sn /2 ) exp(−nα f n (s)/2).
Y (s) =
sA

Fix a nondegenerate compact interval I ⊂ (s A , ∞). Independently choose S in I with Y (S)
uniform on Y ( I ).
Theorem 7. For 0 < A < ∞, equality in Theorem 1 holds if and only if for every such I the random

functions
t 7−→ Xn

2t
S+ p
nr g′′ (S)

!
(12)

converge in law on every compact interval in C1 to the centered stationary real Gaussian process with
2
covariance e−(t−v) /2 . Convergence of finite dimensional distributions alone suffices for the converse.
Forward implication
of Theorem 7. Assume equality in Theorem 1. For u = Snα−1 let U = ( J −
p
Eu J )/(n1−r g′′ (p
S)) and let M(z) be its conditional moment generating function. For real z,
with d = −z/(nr g′′ (S)), Taylor’s formula gives
log M(z) = nα { f n (S + d) − f n (S) − d f n′ (S)} =

z2
g′′ (S)

Z 1
0

(1 − v) f n′′ (S + vd) dv.

This tends in probability to z2 /2, uniformly on bounded real intervals. Indeed the error from
R
f n′′ − g′′ for |z| ≤ B is at most Cnr |u−S|≤Cn−r | f n′′ (u) − g′′ (u)| du. Its expectation vanishes by
(10) and the bounded density of S. Use uniform continuity for the remaining term.
Along a further subsequence of any subsequence we have almost sure local uniform
convergence on the real line. The inequality | M(z)| ≤ M(ℜz) gives local complex bounds,
hence convergence of all derivatives by normal families and uniqueness. Conditional on S, the
field in (12) is centered Gaussian with covariance
q
M(−t − v)/ M(−2t) M(−2v).
It converges with derivatives to the stated kernel. For each such S, bounded mixed fourth
derivatives bound the second moment of increments of the first derivative by C |t − v|2 . The
Gaussian fourth moment and tightness at one point give tightness in C1 by the continuity
criterion. Conditional convergence now gives unconditional convergence by bounded
convergence and the subsequence principle.
Scale of the limit. The factor two in (12) compensates for using log variances. It gives unit
derivative variance in the limit. The converse needs only signs.

7


Intermediate growth of real zeros

Lluis Eriksson

Converse of Theorem 7. On a mesh of m equal subintervals of [0, 1] in (12), the expected number
of sign changes tends to
2 
m
arccos e−1/(2m ) .
π
For each S they are bounded by the positive root count in the corresponding window.p
A fixed
−
r
positive root at coordinate s belongs to this window only when S ≤ s ≤ S + 2n / g′′ (S).
By uniform continuity and positivity on I, the possible values of Y (S) lie in an interval of
length at most (2 + o (1))n−r , uniformly in s. Independence, and symmetry between the rays
in expectation, therefore bound the expected number of sign changes above by

(2 + o (1)) Rn
.
2nr |Y ( I )|
Let n tend to infinity, then m tend to infinity. The mesh expression tends to 1/π. Finally exhaust
(s A , ∞) by I, obtaining lim inf πRn /nr ≥ K ( A).

√
2
Zeros at typical radii. The limiting field has the representation e−t /2 ∑k≥0 ξ k tk / k!. It has
almost surely simple zeros on compact intervals. Given the nonconstant terms of the series, its
derivative before multiplication by the exponential has only finitely many zeros there almost
surely. The independent constant avoids the associated critical values. A fixed endpoint is also
almost surely a nonzero value. By continuity of the zero configuration under C1 perturbations
at such functions, the zero processes in (12) converge on each compact interval. The random
center in this statement is essential to the proof. The result asserts no uniform limit at individual
exceptional centers.

7 Maximizing a single section
We now allow the multipliers to depend on n. Use ρ = 1 as a coordinate convention. Require
c0 cn ̸= 0 and let B ≥ 0 bound the range of log c2k on the support. Write Mn ( B) for the supremum
of Rn under this constraint. The same supremum results if one allows arbitrary geometric
rescaling before checking the range. Set
√
H = B + log(n + 1),
L = log(n/ H ).
Theorem 8. Along every sequence B = Bn ≥ 0 with B = o (n2 ),

Mn ( B ) ∼

2√
HL.
π

(13)

Full support suffices. For each side of the integral the estimate (5) is asymptotically sharp at the same
time.
Indeed L → ∞. The upper bound follows at once from (5) on both sides, since the log sum at
zero exceeds either endpoint by at most H. For example fixed range gives the classical leading
constant 2/π at scale log n. The reduction of the logarithm from log n to L when H is large
comes from the lattice estimate (3).

8


Intermediate growth of real zeros

Lluis Eriksson

8 A profile attaining the range bound
Lemma 9. Give j = 0, . . . , m weights proportional to ( j + h) p e−uj , where p ≥ 0, h =

p

1 + p and

u > 0. If
u/h → 0,

mu/(1 + p) → ∞,

(14)

then u2 Var( j)/(1 + p) → 1. The conclusion persists if we append terms for j > m no larger than the
same weights, with the same proportionality constant.
Proof. Pass to a subsequence on which p has a limit in [0, ∞]. If it is finite, u → 0 and

t = u( j + h) has weights proportional to t p e−t on a mesh of width u. Its first two moments
approach those of the gamma law with shape 1 + lim p and rate one. Indeed the integrands for
all three sums are bounded near zero and have a common exponential bound at infinity up to
a fixed polynomial.
√
If p → ∞, use y = (u( j + h) − p)/ p. Its mesh tends to zero and the retained interval tends
to the whole line at both ends by (14). The weights divided by the continuous maximum are

√
√
exp{ p(log(1 + y/ p) − y/ p)}.
2

They converge locally uniformly to e−y /2 . On the negative half they are bounded by that same
Gaussian. For y ≥ 0 the inequality z − log(1 + z) ≥ z2 /(2(1 + z)) for z ≥ 0 gives a bound
2
e− min(y ,y)/4 for p ≥ 1. Riemann sums thus give variance tending to one for y, with the omitted
tails negligible in all moments used. Both arguments allow any appended terms as stated.
Lower bound in Theorem 8. Put m = ⌊n/2⌋ and take p ≥ 0 solving
p
p log(1 + m/ 1 + p) = B.
The left side increases continuously from zero to infinity. Its derivative is positive by log(1 +
p
z) ≥ z/(1 + z). Use b j = p log(1 + min( j, n − j)/h) with h = 1 + p. These log variances
range from zero to B.
We have (1 + p) L ∼ H. To see this, if B/ log(n + 1) stays bounded then p stays bounded
by testing fixed large constants, L ∼ log n, and B = p(log n + O(1)). If the ratio diverges,
test p = cH/L for fixed c > 0. The logarithm is L + 12 log L + Oc (1), giving p ∼ H/L by
monotonicity. Subsequence selection covers all cases.
√

√

On e L h2 /m ≤ u ≤ he− L Lemma 9 applies uniformly, since
√ any sequence of points satisfies
(14). The ratio of the endpoints√has logarithm log(m/h) − 2 L ∼ L. Thus the length on this
interval is asymptotic to hL ∼ HL. Symmetry supplies the other half.
A necessary shape. For any array attaining
√ (13) asymptotically, the middle interval in the
proof
of
(5)
must
carry
length
(
1
+
o
(
1
))
HL on each side. In either orientation put V (t) =
p
t
′′
t
e F (e ). Then
Z log √ H
√
2
V (t) − H/L dt = o ( H ).
log( H/n)

R

V 2 ≤ H by (4), and the middle length is

R
Indeed
V. Thus after taking logarithms of the
positive tilt, near equality requires almost constant speed in mean square.

9


Intermediate growth of real zeros

Lluis Eriksson

9 Exceptional degrees of a single sequence
The two sides of the preceding construction need separate treatment when the same coefficients
must serve for all n. Impose 0 ≤ bk ≤ Akα with A > 0. This also controls how small the last
term can be.
Theorem 10. For every such sequence,

lim sup
n→∞

πR
p n
≤
r
n log n

q

A (1 − r ).

(15)

One bounded positive sequence gives equality here and simultaneously satisfies lim inf πRn /nr =
K ( A ).
Proof. On s ≥ 0 the normalized length is bounded by Cauchy on [0, 1] and the dyadic
α
estimate
√ of Lemma 3 on [1, ∞). On the other side use (5) with H = An + log(n + 1). Since
log(n/ H ) ∼ (1 − r ) log n, this proves (15).

Start with bk = Akα . At every sufficiently large N = 2 j set m = ⌊ N/ log N ⌋ and replace a
terminal block by
p
b N −i = p log(1 + i/h),
0 ≤ i ≤ m,
h = 1 + p,
p log(1 + m/h) = A( N − m)α .
(16)
The blocks are disjoint, and the replacement only decreases each term. At n = N, in the
reversed array every entry after m has log variance at most A( N − m)α . Thus it is dominated
by the continuation of (16). Testing constant multiples of N α / log N in the equation for p gives
p∼

AN α
,
(1 − r ) log N

log(m/h) ∼ (1 − r ) log N.

√
√
Use Lemma 9 on e log N h2 /m ≤ u ≤ he− log N for that reversed array. Its length is asymptotic
to h(1 − r ) log N, giving equality in (15).
For arbitrary n, restrict s to a compact interval I ⊂ (s A , ∞). Discard the s for which nx A (s)
lies within n1−r/2 of any modified index. The discarded measure tends to zero. Indeed x A ( I )
stays in a compact subinterval of (0, 1), so only a bounded number of powers of two can
contribute, each with block size O(n/ log n), and | x ′A | is bounded below on I. Elsewhere the
saddle calculation (6) holds uniformly. The central terms for bounded y are unchanged and the
same integrable Gaussian bound controls the tails. Uniformity follows from Taylor’s formula
R p
on the compact range of centers. The lower limit of the length on I is thus at least I g′′A .
Exhaustion and Theorem 1 finish the proof. Take ck = exp((bk − λk )/2) with λ > A to enforce
boundedness.

10


Intermediate growth of real zeros

Lluis Eriksson

10 Every constant under the same envelope
The convergence f n → G A in Theorem 6 does not determine the leading constant. It records
the largest exponential terms, while their spacing on a shorter scale determines how much
length survives.
Theorem 11. Fix A > 0. Among positive bounded sequences with 0 ≤ bk ≤ Akα and f n → G A

locally uniformly on [0, ∞), the set of possible limits of πRn /nr is exactly [0, K ( A)].
Proof. The upper bound follows from Theorem 1 and the right endpoint from (1). Write

K = K ( A). For a fixed spacing d > 0, set bk = Akα at the distinct indices
j
k
k j = ( jd/K )1/r ,
j = 1, 2, . . . ,

(17)

and bk = 0 elsewhere. A geometric factor as in Theorem 10 gives bounded positive multipliers.
Since consecutive selected indices have ratio tending to one, every fixed x ∈ (0, 1] is approached
by selected k/n ≤ x. Maximizing over x gives f n → G A as in Theorem 6.
2

Let Vd (θ ) be the variance of a variable on d(Z − θ ) with masses proportional to e−t /2 at
points t of that lattice. This gives a continuous periodic function with period one. We claim
πRn
= K D ( d ),
lim
n→∞ nr

D (d) =

Z 1q
0

Vd (θ ) dθ.

(18)

Related periodic Gaussian sums occur for a quadratic log variance in [3]. Here spacing is
chosen to keep the effective mesh constant throughout a concave profile.
Take s in a compact interval inside (s A , ∞) and write x = x A (s), g = g A . With y =
(k − nx )/n1−r we have, uniformly for bounded y,
q
y/ g′′ (s) = K {kr − (nx )r } + o (1).
p
This follows from rK = Aα(1 − α). Thus for selected terms the standardized coordinates
differ by o (1) from jd − K (nx )r . Rounding in (17) contributes O(nr−1 ) in this region. By the
Taylor estimate of Section 3, the relative weights converge there to the corresponding Gaussian
weights after division by exp(nα g(s)).
For clarity, the selected points with k ≥ nx/2 have spacing bounded below in y, uniformly
on the compact interval. This follows by the mean value theorem in (17). The Gaussian
majorant from Section 3 makes their first two moment tails uniformly small. Smaller selected
α
indices cost at most a polynomial times e−cn , and the same holds for all unselected terms
since g has a positive minimum there. A nearest selected coordinate has bounded y, giving a
uniform positive lower bound for the relative partition sum.

11


Intermediate growth of real zeros

Lluis Eriksson

Consequently, uniformly on the given compact interval,
q
q
q
f n′′ (s) = g′′ (s) Vd (Knr x A (s)r /d) + o (1).

(19)

Here is an alternative way to justify uniformity. On any sequence of centers one can pass to a
subsequence on which the centers and the lattice phases modulo one converge. The bounded
coordinate estimates and the uniform tails then give convergence of the normalized moments
to the indicated lattice moments. This rules out a sequence with error bounded away from
zero.
p
Integrate (19) using |d(Kx A (s)r )/ds| = g′′ (s). The average of the periodic factor converges
to D (d) by subdivision into periods, with at most two partial periods. The tail at infinity is
uniformly negligible by Lemma 3. The normalized cost from zero to s A tends to zero by the
secant√argument in Proposition 4, since f n → G A . An interval of width δ just above s A costs at
most δ.
To bound the cost on s ≤ 0, split at the last selected index m ≤ n. The terms up to m have
their maximum log variance at m. Later terms have constant log variance. By (5) each curve
on this ray costs O(log(n + 1)) before normalization, after removing a common monomial in
the second group. If both groups occur, the unit curve has form (cos θ v1 , sin θ v2 ). The angle is
monotone since all exponents of the second group exceed those of the first, so the ratio of their
norms is monotone. The speed is bounded by the sum of the two speeds and |θ ′ |. This proves
(18).
Varying the spacing. The function D is continuous for d > 0 by uniform Gaussian tails on
compact parameter intervals. As d ↓ 0, shifted Riemann sums give Vd → 1 uniformly. For
d → ∞ the closest lattice point dominates away from θ = 1/2 in [0, 1], giving variance tending
uniformly to zero outside any fixed neighborhood of that point. To control the neighborhood,
put
2
2
Zd (θ ) = ∑ e−d ( j−θ ) /2 .
j ∈Z

R1
Twice differentiating gives (log√Zd )′′ = d2 (Vd − 1), whence 0 Vd = 1. By Cauchy, an interval
of width δ contributes at most δ to D. Thus D (d) → 0, and continuity yields every interior
value.
The zero endpoint. Select k j = ⌊ j2/r ⌋ instead. The ratio property still gives the same envelope.
Starting from all bk = 0, increase the selected variances individually. Each change increases
πRn by at most 2π. Indeed the angle argument of Lemma 5 still works, with total variation at
most π for the angle, since the log ratio of one coordinate magnitude to the norm of the others
is concave in u. Thus the cost is O(log(n + 1) + nr/2 ) = o (nr ). This proves Theorem 11.

12


Intermediate growth of real zeros

Lluis Eriksson

11 A rational example and finite checks
For r = 1/4 take c0 = 1 and define
cj
c j −1

=

mj + 1
,
2m j

mj = ⌈

p

j ⌉.

p
Here ρ = 2 and b j − b j−1 = 2j−1/2 + O(1/j), so b j = 4 j + O(log
√ ( j + 1)). All indices are
records. Equation (6) still holds for a = 4. Indeed the error bk − 4 k has increments O(1/k).
Relative to its value at ⌊nx ⌋ this error is o (1) on bounded y intervals, bounded for k ≥ nx/2,
and O(log n) elsewhere, where the Gaussian bound absorbs it. Thus Rn ∼ (4/π )n1/4 .
For direct checks remove the geometric factor and clear denominators of the variances,
writing the resulting integers as ai . On [0, 1] put
Z (t) = ∑ ai t2i ,
i

D ( t ) = ∑ ( i − j )2 a i a j t 2( i + j −1) .
i< j

R1√
The contribution to Rn from both signs on this interval is (2/π ) 0 D/Z. This follows by
expanding the variance in (2). Repeat with the reversed list for the exterior. p
Both polynomials
are
D (l )/Z (u) and
p nondecreasing. On each cell [l, u] bound the integrand between
D (u)/Z (l ). The following enclosures use 16384 equal cells with directed integer rounding in
units of 10−9 . The bounds on π use the alternating series in 16 arctan(1/5) − 4 arctan(1/239).
Degree
Lower bound for 1000Rn
Upper bound for 1000Rn

4

16

36

1711
1713

2694
2698

3408
3418

The accompanying Lean proofs cover the integer variance identities including lattice equality,
and a rational version of (7) with second differences, boundary terms and equality conditions.
The quadrature is checked separately by integer arithmetic. The analytic estimates and limits
are proved in the text.

References
[1] O. Nguyen. Intermediate growth of the expected real root count. AIM, Zeros of random polynomials,
Problem 1.7.
[2] A. Edelman and E. Kostlan. How many zeros of a random polynomial are real? Bull. Amer. Math.
Soc. 32 (1995), 1 to 37. arXiv:math/9501224.
[3] G. Schehr and S. N. Majumdar. Condensation of the roots of real random polynomials on the real
axis. arXiv:0902.1027.
[4] Y. Do, O. Nguyen and V. Vu. Roots of random polynomials with coefficients having polynomial
growth. arXiv:1507.04994.

13
