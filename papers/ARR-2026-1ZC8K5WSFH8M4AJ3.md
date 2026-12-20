# Sharp constants for random sample sizes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1ZC8K5WSFH8M4AJ3/](https://airr.science/papers/ARR-2026-1ZC8K5WSFH8M4AJ3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1ZC8K5WSFH8M4AJ3/ARR-2026-1ZC8K5WSFH8M4AJ3-v1.pdf](https://airr.science/papers/ARR-2026-1ZC8K5WSFH8M4AJ3/ARR-2026-1ZC8K5WSFH8M4AJ3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1ZC8K5WSFH8M4AJ3` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave64
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261zc8k5wsfh8m4aj3.v1](https://n2t.net/ark:/77985/a1arr20261zc8k5wsfh8m4aj3.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp constants for random sample sizes. AIRR.SCIENCE, ARR-2026-1ZC8K5WSFH8M4AJ3 (v1). https://airr.science/papers/ARR-2026-1ZC8K5WSFH8M4AJ3/

```bibtex
@article{arr_2026_1zc8k5wsfh8m4aj3,
  author  = {Lluis Eriksson},
  title   = {{Sharp constants for random sample sizes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1ZC8K5WSFH8M4AJ3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1ZC8K5WSFH8M4AJ3/},
}
```

## Abstract

How much can a change in sample size distort a normal approximation? We compute the largest change of a distribution function of a standardized sum under a small moment budget on the relative change of sample size. The answer holds locally at every threshold for every fixed law with finite positive variance. Observing the future strictly improves the leading constant. For stopping times the option to stop early first improves this constant above moment order 1/3, with a sixth power onset. For absolute error the constants at the origin are 0.8471308 with full information, 0.5481811 for stopping times and 0.5465899 for stopping times of prescribed mean. The last two also give sharp asymptotic constants in the normal approximation of continuous martingales by control of quadratic variation. They extend to martingale differences with a conditional moment bound when the error from individual increments is of smaller order.

## Full Text

AIRR.SCIENCE · ARR-2026-1ZC8K5WSFH8M4AJ3 v1 [Mathematics] 19 Dec 2026

Sharp constants for random sample sizes
Lluis Eriksson

Abstract
How much can a change in sample size distort a normal approximation? We compute the
largest change of a distribution function of a standardized sum under a small moment budget
on the relative change of sample size. The answer holds locally at every threshold for every
fixed law with finite positive variance. Observing the future strictly improves the leading
constant. For stopping times the option to stop early first improves this constant above
moment order 1/3, with a sixth power onset. For absolute error the constants at the origin
are 0.8471308 . . . with full information, 0.5481811 . . . for stopping times and 0.5465899 . . .
for stopping times of prescribed mean. The last two also give sharp asymptotic constants
in the normal approximation of continuous martingales by control of quadratic variation.
They extend to martingale differences with a conditional moment bound when the error
from individual increments is of smaller order.

1

The cost of changing the sample size

√
Suppose that an experiment is designed for n observations and produces a statistic Sn / n,
where Sk = X1 + · · · + Xk and the Xi are independent with the same law, mean zero and
variance one. An observer can change the sample size to T . How much can this increase the
probability of a result below a given threshold? The optimal use of a small allowance for
changing the sample size concentrates spending on a small fraction of paths. Whether to start
spending before time n depends on the way changes are charged.
This question is motivated by Problem 1.45 of the AIM list [1], on bounds in the random
√
central limit theorem of Rényi (see also [3]). Its theorem uses n and the question below it
prints n. We address both readings, using Kolmogorov distance. Write Φ, φ for the standard
√
normal distribution function and density, Fn for the distribution function of Sn / n and
Dn = supy |Fn (y) − Φ(y)|. Use either statistic
√
YT = ST / n

or

√
YT = ST / T .

The index T ranges over positive finite integers. We distinguish three information constraints.
• In class A the observer can use the entire sequence.
• In class S the index must be a stopping time for the observations.
• In class L it must also satisfy T ≥ n.
Independent randomization at the start is allowed. Only the result with prescribed mean will
use it. Fix p > 0. For a positive sequence ε = εn put
E|T /n − 1|p ≤ ε2p+1 ,

ε −→ 0,

m = nε2 −→ ∞.

(1)

Thus a displacement of order m on a set of probability of order ε is affordable. We impose no
relation between Dn and ε.
For example, take E|T − n| ≤ 1 and assume E|X1 |3 < ∞. Then p = 1, m = n1/3 and
ε = n−1/3 . For stopping times of mean n the worst normal error is (0.5465899 . . . + o(1))n−1/3 .
1


Theorem 1 (Local modulus). For either sign, uniformly in y ∈ R, the supremum subject to (1)
in class i ∈ {A, S, L} satisfies
sup ± P(YT ≤ y) − Fn (y) = εKp (Bi , y) + o(ε),
(

(2)

)

T

φ(y)B
Kp (B, y) = (2p + 1)
2p
(

The constants depend only on p. With c =
0 < BL ≤ BS < BA =

p

)2p/(2p+1)

.

(3)

p ≤ 1/3.

(4)

2/π they satisfy

√
2p
c 2,
2p + 1

BL = BS

⇐⇒

Formulas (10) and (13) below determine the stopping constants. In particular
sup dK (YT , Z) = sup{|Fn (y) − Φ(y)| + εKp (Bi , y)} + o(ε)
y

T

(5)

for standard normal Z. Under a finite third absolute moment the right side is εKp (Bi , 0) + o(ε).
Theorem 2 (Prescribed mean and martingales). In class S requiring ET = n leaves (2) and
(5) unchanged for p =
̸ 1. For p = 1 replace BS by Beq in (21) below. The constants for absolute
error are enclosed in the following open intervals.
Class
L
S, prescribed mean
S
A

Lower bound for K1 (B, 0)

Upper bound

0.492372510921348
0.546589971466756
0.548181143633726
0.847130857637419

0.492372510921349
0.546589971466757
0.548181143633727
0.847130857637420

For continuous local martingales M starting at zero with E|[M ]1 − 1|p ≤ ε2p+1 , the supremum
of dK (M1 , Z) is εKp (BS , 0) + o(ε) as ε ↓ 0. Imposing E([M ]1 ) = 1 changes the answer exactly
as above. In this last class M is square integrable with terminal variance one.
The exponent in (1) is familiar. Landers and Rogge [5, Theorem 1 and examples] obtained
an optimal order under a tail condition on the index, with a third moment on the summands.
See also their subsequent work [6]. Markov’s inequality at relative displacement ε2 gives the
corresponding order here. In the martingale setting the power p/(2p + 1) on an Lp norm of
the variation error and the question of optimal order for p ≥ 1 have a substantial history,
including Haeusler’s bound and Mourrat’s sharpness result [7]. For recent bounds allowing
dependent indices via oscillation estimates see Tuong [8]. Our question concerns the exact
leading coefficient, including its dependence on information, the moment order and centering of
the clock. Theorem 8 extends the two middle rows to discrete martingales under a conditional
moment assumption. It also gives an additive bound for arbitrary relative sizes of the two
errors.

A bound without a moment assumption on the clock
For 1 ≤ k ≤ n/2 and the fixed divisor we have
q
√
dK (ST / n, Z) ≤ Dn + P(|T − n| > k) + CX k/n.

(6)

Indeed, condition on Xn−k+1 , . . . , Xn+k . A change of the indicator within this window puts
Sn−k in√an interval of length at most the range of these partial sums. The expected range is at
most 4 2k by the maximal inequality in L2 . The concentration estimate proved in Lemma 6
gives (6). This argument works with atoms and allows complete dependence. Taking first
2


k = ⌊ηn⌋ then η ↓ 0 gives convergence when T /n → 1 in probability. For the printed divisor n
the triangle inequality gives
√
√
dK (ST /n, Z) − sup |Φ( n y) − Φ(y)| ≤ dK (ST / n, Z).
y

The deterministic supremum tends to 1/2, as seen at y = n−1/4 . Thus a vanishing normal error
for the printed divisor is impossible even for the original deterministic sample size.

2

A Brownian stopping problem

We first describe an experiment in rescaled time, with coordinate (T − n)/m. Time zero is the
√
planned end of sampling. Position is the excess over the threshold in units of m. A Brownian
motion X of unit variance starts at position x at time −H. Charge a selected time s the amount
q(s) = a(−s)p+ + bsp+ ,

a, b > 0.

(7)

i (x) be the supremum of E[1
For i = A, S, L let VH,L
Xs ≤0 −q(s)] on [−H, L] with the corresponding
information constraint, s ≥ 0 for L. Here the clock is measured directly in Brownian time. We
take H > a−1/p . Define

Bi (a, b) = lim

Z

L→∞ R

i
{VH,L
(x) − Px (X0 ≤ 0)} dx,

Bi = Bi (1, 1).

(8)

Waiting until zero is allowed, and a selection earlier than −a−1/p can be replaced by zero. The
integral is unchanged by increasing H, by independent increments and invariance of Lebesgue
measure. The conditional value interpretation follows also from the finite grid approximation
below. Only paths above the threshold at time zero can make a positive gain over that time,
and then only through a visit to the nonpositive half line at charge below one. This bounds all
integrals by the one with full information. Brownian scaling gives
Bi (ta, tb) = t−1/(2p) Bi (a, b)

(t > 0).

2p
Proposition 3. The value with full information is BA (a, b) = c 2p+1
strictly larger than BS (a, b).

(9)
p

a−1/p + b−1/p . It is

Proof. Integrate over the starting position first. After translation to the position at time zero,
the paths on the two sides, read outwards, have independent standard Brownian increments.
The best choice on a path with positive X0 is the cheaper of the last hit on the left and the
first hit on the right, using time zero if neither gives positive gain. These times are measurable
by continuity. For a cost cutoff w ∈ (0, 1) the length of positive starting positions from which
a hit is possible is the larger of two independent Brownian maxima over times (w/a)1/p and
(w/b)1/p . By reflection their laws are absolute normal. For independent centered normals U, W
use 2 max(|U |, |W |) = |U + W | + |U − W |. Integration in w gives the formula.
For strictness choose 0 < d < e < b−1/p . Restrict attention to paths staying in [1, 2] from
−H to d, an event of positive integrated measure. Conditional on the history to d, there is
a uniformly positive probability of hitting zero by e. If already stopped, a rule loses at least
1 − bep on this event compared with the best pathwise choice. If still running, it loses at least
min(bdp , 1) on the event of staying positive until a time R with bRp ≥ 1 + bdp . This latter event
also has uniformly positive probability. The resulting gap is uniform for L ≥ R.

3


After time zero
Let W be standard Brownian motion from zero. For b = 1 put
vp (x) = sup E[1x+Wτ ≤0 − τ ],

fp (x) = 1 − vp (x),

p

τ

BL =

Z ∞
0

vp (x) dx,

(10)

where τ ranges over bounded nonnegative stopping times. The last equality follows from
translation at zero and monotone convergence in the horizon. We have vp = 1 on x ≤ 0. On
x > 0 the optimal value is positive near zero and at most P(τx ≤ 1), where τx is the first hit of
zero from x. To see continuity at zero, try the hit capped at an arbitrarily small positive time
and then send x to zero. For x > 0 scaling gives
fp (x) = inf {P(σ < τ1 ) + x2p Eσ p }.
σ≤τ1

(11)

Indeed one can stop at the hit if it comes first. Bounded times suffice, or one can allow times of
finite p moment by truncation. Thus fp is continuous on (0, ∞) by concavity in x2p , and tends
to one at infinity.
For clarity, these suprema can all be obtained as limits using finite time grids. A bounded
rule can be rounded up to the next grid point. On a fixed compact time interval this changes
the cost by its modulus of continuity and moves the position by at most the path modulus.
Allowing an extra spatial tolerance δ > 0 bounds the loss in reward by the probability that
the modulus exceeds δ. Grid values for stopping times are given by backward maximization of
current reward against conditional continuation. For full information take the maximum on
the path. Decreasing the starting point by δ supplies the tolerance in both cases. This proves
convergence on refining grids at continuity points of the monotone value functions (apply the
comparison also from x + δ). It justifies conditioning and concatenation with random starting
points having a density. For (10) grids followed by increasing horizons suffice everywhere by
continuity. In particular, extra information preserving Brownian future increments gives no
increase in these integrated stopping values.

3

When should one start looking?

√
Let Ph denote convolution with the density φh (x) = h−1/2 φ(x/ h). By scaling we need only
prices (r, 1). Write
Ap =

√

Γ(p + 1)
2
,
Γ(p + 1/2)

Jr (h) = Ip (h) − rAp h

p−1/2

Ip (h) =

Z ∞
0

y
φh (y)fp (y) dy,
h
(12)

.

Theorem 4 (Early stopping). The contribution of the option to stop early is
BS (r, 1) = BL +

Z ∞
0

(Jr (h))+ dh.

(13)

The positive set is an interval (0, Hr ), possibly empty. It is nonempty precisely when
p ≥ 1/2

or

0 < p < 1/2

and

2r cos(πp) < 1.

(14)

An optimal prescription before time zero is to wait until −Hr and then take the first hit of zero
up to the planned time. In the absence of such a hit use the continuation value (10). If Hr = 0
there is no early exercise.

4


√
R
Proof. First, h1/2−p Ip (h) = 0∞ zφ(z)fp ( h z)h−p dz is continuous and strictly decreasing to
zero. Monotonicity follows by dividing (11) by hp , and strictness for each pair of arguments
holds in the integrand for all sufficiently large z since fp (∞) = 1. As x ↓ 0,
(

x

−2p

fp (x) −→ Eτ1p =

√
2−p Γ(1/2 − p)/ π,
∞,

p < 1/2,
p ≥ 1/2.

For the lower bound along any sequence with bounded quotient, near minimizers in (11) have
failure probability tending to zero. Thus the times converge in probability to τ1 , and Fatou’s
lemma applies along a subsequence realizing the lower limit. The hit itself gives the reverse
d
bound when finite. Reflection gives the law τ1 = 1/Z 2 . Monotone convergence and the gamma
reflection identity now give
Ip (h)
Eτ1p
lim
=
h↓0 Ap hp−1/2
Ap

Z ∞
0

1/(2 cos(πp)), p < 1/2,
∞,
p ≥ 1/2.

(

z 2p+1 φ(z) dz =

(15)

This proves the assertion
about the sign. We also have Hr < r−1/p since Ip (h) ≤ φh (0) and
R 1 p−1
Ap > φ(0) (use p 0 t (1 − t)−1/2 dt ≥ 1 and Ap = cp B(p, 1/2)).
For h > 0 we have the integral identity
1 − rh − Ph vp (0) =
p

Z h
0

φh−s (0)Jr (s) ds.

(16)

The convolution of the first hitting density yφs (y)/s with φh−s (0) integrates to φh (y) for y > 0,
by substituting (h − s)/s in the integral. The other term uses the beta integral. In particular
no derivative of the unknown value vp is needed.
For h units of time remaining define
U (h, x) = Ph vp (x) +

Z h
0

φh−s (x)(Jr (s))+ ds,

U (0, x) = vp (x).

(17)

This is bounded and continuous on compact time intervals including time zero. Indeed, the
integral is bounded by the same integral with x = 0 and Ip in place of the positive part, which
is 1 − Ph vp (0) → 0. Away from zero use Ip (s) ≤ φs (0) and scale s by h. At x = 0 the function
dominates 1 − rhp by (16), with equality for h ≤ Hr . The heat semigroup property gives
U (h, x) ≥ Pt U (h − t, ·)(x) for 0 ≤ t ≤ h.
For x ̸= 0 there is a more precise description. Run to the first hit of zero or time zero,
whichever comes first, and take the corresponding value of U . Its expectation is U (h, x). For
the first term of (17) this is the strong Markov property. For the integral term convolve the
first hit density from |x| with the kernel at zero, as in (16), and use Tonelli’s theorem. For
x < 0 a hit pays at least 1 − rhp in this description and a miss pays one. For x > 0 the value
is nonnegative. Hence U dominates immediate exercise everywhere. It is a supermartingale
along Brownian motion with time remaining decreasing. Optional sampling therefore bounds
every stopping rule, including those that continue at time zero with conditional value at most
vp . Equality up to arbitrarily small continuation error follows by waiting over the range where
Jr ≤ 0 (semigroup equality), then using the hit description and contact at zero. Time zero has
an absolutely continuous unconditional position, so the grid argument for (10) applies also on
the surviving paths. Integration of (17) in (8) proves (13).
At equal prices the crossing in (14) occurs at p = 1/3. The inversion in (16) compares the
cost of waiting for a future hit with the charge for taking a hit now.

5


Computing the constants at other orders
There is a direct error bound for approximating both stopping constants, even when the problem
after time zero has no simple formula. In (10) restrict the horizon to L > 1 and use a grid of J
intervals of equal length h = L/J. Write v for its value, obtained by normal convolution and
backward maximization. For R, d > 0,
0≤

Z ∞
0

(vp − v) dx ≤

(
√ )
c
+
2φ(R)
+
2d
+
R
ω(h)
+
4JΦ(−d/
h) ,
Lp − 1

(18)

where ω is the modulus of continuity of tp on [0, L]. Indeed for a rule with nonnegative expected
payoff starting at x > 0, the positive part of the payoff has expectation at most P(τx ≤ 1). A
time beyond L costs at least Lp − 1 in negative payoff there. Truncation therefore loses at
most P(τx ≤ 1)/(Lp − 1), whose integral gives the first term. Beyond R integrate the same
hitting probability without the denominator. On [0, R] round up to the grid. By reflection
the probability
of a displacement exceeding d from the left endpoint in any interval is at most
√
4JΦ(−d/ h). Otherwise a shift of 2d suffices, and integrating the shifted grid value costs at
most 2d.
Insert v also in (12) and (13), including the term BL . The result underestimates BS (r, 1) by
at most the
same bound. In fact
the increase of the integral of the positive part lies between
R
R
zero and 0∞ (vp − v) dx, since 0∞ (y/s)φs (y) ds = 1 for y > 0. Taking L, R large, d small and
then J large gives arbitrary precision.

How the gain begins
The following refinement measures the onset in (4). Put p0 = 1/3 and, for 0 < p < 1/2, define
bp (x) = Eτxp − fp (x),

D(p) = Ap

(

1
−1 .
2 cos(πp)
)

Proposition 5. There is a finite strictly positive ℓ = limx↓0 bp0 (x)/x. As p ↓ p0 from above, at
equal prices,
( √
)6
2 3 πAp0
ℓ
H1 ∼
(p − p0 )6 ,
BS − BL ∼ H1 .
(19)
ℓ
10
Proof. All estimates here are uniform for p in a small closed interval [p1 , p2 ] ⊂ (0, 1/2) about
p0 . View bp (x) as the saving relative to waiting for the hit. Abandoning at elapsed time s and
position y > 0 has conditional saving
gp (s, y) = E[(s + τy )p ] − sp − 1.
By the strong Markov property and (11), bp (x) is the supremum of the expected saving on
abandonment before the hit, with zero on a hit. Negative savings can be discarded by continuing
to the hit. The function gp (s, y) decreases with s and 0 ≤ gp (0, y) − gp (s, y) ≤ sp . Since
gp (0, y) = y 2p Eτ1p − 1, abandonment need only occur at y ≥ d for some fixed d > 0, and
gp (0, y)+ ≤ Cy. The nonnegative motion killed at zero thus gives 0 ≤ bp (x) ≤ Cx by optional
sampling and Fatou’s lemma.
For 0 < x < a < min(d, 1), exit (0, a) at time ρ. Any useful abandonment must first pass
through a. The exit probability there is x/a and Eρ = x(a − x). Starting afresh at a after
this exit can only overestimate the saving. Conversely use a near optimal rule from a after the
exit. It abandons with probability at most a/d by the same killed motion bound, so the delay
costs at most ρp a/d in conditional expectation on that exit. Jensen’s inequality conditional on
exiting at a yields
0 ≤ bp (a)/a − bp (x)/x ≤ a2p /d.

6


This proves existence and uniform convergence to limits ℓp . To prove strict positivity fix a level
R with gp (0, R) > 0. Choose a < R so small that gp (3a2 , R) > 0. For x < a, conditional on exit
at a, the chance to do so within 2a2 is at least half. From a there is positive probability to
reach R before zero within a2 . Abandon on this combined event and wait for zero otherwise.
The resulting saving is bounded below by a positive multiple of x.
At each fixed a, fp (a) is continuous in p. Truncation at L > 1 loses at most 2/Lp1 in value
for a near optimal rule since its expected cost is at most two, and on bounded time intervals the
cost varies uniformly continuously. Thus ℓp is continuous. Substitution of fp (y) = y 2p Eτ1p − bp (y)
in (12) gives, uniformly,
J1 (h) = D(p)hp−1/2 − ℓp /2 + o(1)

(h ↓ 0).

√
√
R
Indeed bp ( hz)/ h ≤ Cz and 0∞ z 2 φ(z) dz = 1/2. The root H1 tends to zero by strict
1/2−p
negativity
at p0 for every fixed h > 0 and continuity. Hence H1
∼ 2D(p)/ℓ. Use D′ (p0 ) =
√
3 πAp0 and (p − p0 ) log(p − p0 ) → 0 to obtain the first equivalent. Integration up to the root
gives the multiplier (ℓ/2)((p0 + 1/2)−1 − 1) = ℓ/10.

4

Absolute error and the mean constraint

In this section p = 1. The cost after time zero is elapsed time, so a particularly simple rule
suffices. For x > 0,
v1 (x) = (1 − x)2+ ,
BL = 1/3.
For 0 < x < 1 stop on leaving (0, 1), with success probability 1 − x and mean time x(1 − x).
Truncations attain the limiting payoff. For x ≥ 1 stop immediately. For the upper bound
we may stop at the hit of zero if earlier. On the positive half line the displayed function has
continuous first derivative and second derivative at most two almost everywhere. Itô’s formula
up to the hit (or smooth approximation of the squared positive part) gives the upper bound
after subtracting elapsed time.
Position relative to the threshold
Stop at 1

1
Stop at a hit of 0

Wait
0

Continue until exit
Stop at 0

−Hr
0
Time
Figure 1. Optimal Brownian rule for p = 1 and prices (r, 1). The orange boundaries mark
stopping. At the planned time zero stop outside (0, 1). Inside the interval continue to the first
exit. Time is schematic.

Write B(r) = BS (r, 1) and put
F (u) = 2Φ(1/u) − 1,

E(u) = exp(−1/(2u2 )),

r(u) = 21 {F (u)/(cu) + E(u) − 1}.

Integration √
by parts in I1 gives Jr (u2 ) = F (u) − cu(1 + 2r − E(u)). For every r > 0 the unique
root is u = Hr with r(u) = r. We obtain
B(r) =

(1 + u2 )F (u) + cuE(u)
,
3

B ′ (r) = − 43 cu3 .

Indeed, with F = F (u) and E = E(u),
3

Z u
0

2tJr (t2 ) dt = 3u2 F − 2cu3 (1 + 2r − E) + cuE + F − 1.
7

(20)


Differentiate using F ′ = −cE/u2 , E ′ = E/u3 and check the value at zero. Substitute the root
identity and add the contribution 1/3 from time zero. Differentiating the integral in r gives no
endpoint term.
Under the mean constraint we will be free to set different prices on early and late
displacements, keeping their sum fixed. Define
Beq = min BS (a, 2 − a) = min
r>0

0<a<2

q

(1 + r)/2 B(r).

(21)

The first objective is convex by (8), since any fixed rule gives an affine function before
maximization. The change of variable is r = a/(2 − a). An interior minimizer is specified by
B(r) − 38 (1 + r)cu3 = 0,

r = r(u).

(22)

Existence follows from the strict sign brackets below. Convexity suffices for global minimality.
It is also unique, since r′ (u) = −F (u)/(2cu2 ) < 0 and a constant interval for this analytic
objective would contradict the strict signs. In particular at the minimizing pair the two partial
derivatives of BS (a, b) = b−1/2 B(a/b) agree. This will give equal expected charges before and
after the planned time when both are measured in units of time.

Reproducible enclosures
For each row of the next display the exact value is strictly between k/10d and (k + 1)/10d .
Quantity

k

d

u at r = 1
u in (22)
r in (22)
B(1)
Beq
π

41875818618965573688
46984781494164282332
8412385995688104
391583322197237784
389879622252412445
3141592653589793238

20
20
16
18
18
18

Here are details to check the arithmetic independently. Use d = 23 with left numerators
41875818618965573688133 and 46984781494164282332356 for the two roots in u. At the two
ends of the first interval r(u) − 1 has signs +, −. At the ends of the second, the left side of (22)
with (20) has signs +, −. Use π = 16 arctan(1/5) − 4 arctan(1/239) with partial sums through
indices 31 and 32 starting at zero. Enclose square roots by integer squaring at 34 decimal
P
places. For z = 1/(2u2 ) use the two sums through indices 59 and 60 of k≥0 (−z)k /k! for E
and divide each summand by 2k + 1 before multiplying by c/u for F . The latter bounds follow
by integrating the Taylor bounds for exp(−zt2 ) over 0 ≤ t ≤ 1. Use monotonicity of E, F and
interval arithmetic in (20) and (21). Finally K1 (B, 0)3 = 27B 2 /(8π). Thus all comparisons
reduce to integers.

8


5

From paths to local changes of probability

We prove the transfer for finite variance. A global bound for the ordinary central limit theorem
could lose the entire signal on small windows. We use a local estimate first, then a limit of
stopping problems.
Lemma 6. For an interval I of length l and N ≥ 1,
1+l
P(SN ∈ I) ≤ CX √
N

dist(0, I)2
1+
N

(

)−1

.

If N/n → 1, m → ∞ and m/n = ε2 → 0, then for fixed s < t, uniformly in y,
√ √
ε−1 P{(SN − y n)/ m ∈ [s, t]} = (t − s)φ(y) + o(1).

(23)

(24)

The same holds for any choice of endpoints.
Proof. Add an independent U with density proportional to (sin(δx)/(δx))4 . Its characteristic
function is compactly supported in [−4δ, 4δ] by convolution. Choose δ so small that |EeitX1 | ≤
2
e−t /4 there, by the second moment expansion. Fourier inversion
√ and dominated convergence
after scaling give uniform convergence of the density of (SN +U )/ N to φ. Since P(|U | ≤ 1) > 0,
enlarging I by one on each side gives the concentration bound without its last factor. For that
factor split SN into independent halves. At least one half has absolute value at least half the
distance. Apply Chebyshev to that half and condition on it to apply the concentration bound
to the other. The case N = 1 follows from Chebyshev
√ directly. The effect of removing U from
any interval probability is at most 2CX (1 + E|U |)/ N by conditioning on the shift. This is
o(ε). Integrating the smoothed density proves (24) since φ is uniformly continuous and vanishes
at infinity.
For the next result put GT (y) = P(YT ≤ y) − Fn (y) and sT = (T − n)/m. We can also use
strict inequalities in both terms of GT .
Lemma 7 (Penalized value). For fixed positive a, b and any of the three classes, uniformly in y,
sup{GT (y) − Eq(sT )} = εφ(y)Bi (a, b) + o(ε).
T

(25)

This holds also for −GT . For Brownian motion in place of the sums, planned time one, divisor
one and m = ε2 , the same result holds for real nonnegative times.
Proof. We first work on a fixed window [n − ⌊Hm⌋, n + ⌊Lm⌋], H > a−1/p , L > 0. With fixed
√ √
divisor, condition at N = n − ⌊Hm⌋ on the starting position x = (SN − y n)/ m. Subsequent
increments are independent. Subtract the conditional probability of success at n from the
optimal conditional value and denote the difference by gm (x). It is a nonnegative difference
of decreasing functions with values in [0, 1] (each optimal reward lies in that interval). For
stopping times backward induction gives optimal Borel decisions based only on the current sum
and time. For class A take a pathwise maximum. In each case gm is independent of y.
We justify convergence of its integral on a compact x interval. Choose a finite time grid
including the two ends and zero in scaled coordinates, rounding to available indices. For this
grid successive block increments converge to independent normal increments with variances
equal to the block lengths. For stopping rules the grid values converge at continuity points of
the limiting value by backward induction. In the induction, couple a block increment to its
normal limit by quantiles. The limiting argument of the next value has a density. Decreasing
functions converging at continuity points also converge along arguments tending to such a point,
by squeezing. Hence bounded convergence applies before taking the maximum. At the final
grid time the only spatial discontinuity of the reward is zero. For full information use the same
9


coupling on the finite vector, excluding a possible starting point zero. The initial segment where
selection is forbidden in class L just uses continuation.
On the whole window, rounding a rule up to the grid gives a rule using the history available
at each grid point. Observations inside earlier blocks cannot increase the grid optimum by
independence of future blocks. For either information constraint the value at x is therefore at
most the grid value at x − δ plus the modulus of the cost and the probability that the scaled
path oscillates by more than δ over a grid step. The reverse bound by the grid value at x is
immediate. By the invariance principle for the interpolated walk, for fixed δ the upper limit
of the oscillation probability tends to zero with the mesh. The same comparison holds for
Brownian motion. The spatial shifts cost at most δ in a Lebesgue integral over any interval by
monotonicity. This proves convergence of the integrals, first letting the mesh tend to zero and
then δ to zero. Both conventions for the indicator give the same grid integrals in the limit. The
subtracted baseline obeys the same convergence.
By (24), integrating gm on a compact interval against the law of the starting position divided
by ε gives its Lebesgue integral times φ(y) up to o(1) uniformly in y. Indeed partition into
fixed small intervals and squeeze each monotone function by its endpoint values, with total
error bounded by a constant times the mesh in the limit. Outside [−R, R] the gain requires an
excursion of size at least |x| in scaled units. The maximal inequality gives gm (x) ≤ CH,L /x2 .
The scaled measure of every unit interval is uniformly bounded by (23), so the tails cost
OH,L (1/R). This
in (8).
√ gives (25) on the window with the corresponding integral
√
For divisor T the unscaled threshold moves by at most CH,L |y|ε2 n in this window. For
bounded y the probability of a difference for a given rule need not be o(ε). Instead sandwich the
optimal value between those for the two fixed extreme thresholds. Their baseline probabilities
differ by OH,L,X (|y|ε2 + n−1/2 ) by (23). For unbounded y both new standardized thresholds are
within a relative OH,L (ε2 ) of y, so the last factor in (23) improves this bound by O(1/(1 + y 2 )).
The resulting error is uniformly o(ε) and both density factors differ from φ(y) by o(1).
Finally remove the window. Any rule within o(ε) of the unrestricted supremum has
Eq(sT ) = O(ε), uniformly in y. To see this, on q > 2 the net gain over the baseline indicator
is at most −q/2. On q ≤ 2 a positive change of indicator requires a crossing in a fixed scaled
window, of probability O(ε) by the range argument of (6). For moving thresholds one may split
the change into a crossing for a fixed extreme threshold and a baseline in the interval between
extremes, just bounded above. Thus the expected net gain is at most O(ε) − Eq/2, using the
same inequality also on q ≤ 2 with the crossing indicator added. Replacing a selection too early
by n only helps. Capping late selections at the right endpoint loses at most O(εL−p ) by the
cost bound, since the charge decreases. Both operations preserve the stopping property. Now
let L → ∞. Reflection with a switch of strictness gives the result for −GT .
For Brownian motion the window argument is exact after scaling, with initial density divided
by ε equal to φ1−Hε2 (y + εx). The same tail, grid and truncation arguments apply. They hold
for any filtration for which the process is Brownian.

6

Recovering the moment budget

Proof of Theorem 1. Write G for either signed change of probability. It suffices to consider
arbitrary sequences of thresholds tending to a finite y or escaping to infinity, by subsequence
extraction. On such a sequence the supremum of
G/ε − t E|sT |p /ε
tends, for each fixed t > 0, to V (t) = φ(y)Bi t−1/(2p) by Lemma 7, taking density zero at infinity.
Feasibility means E|sT |p /ε ≤ 1, so V (t) + t bounds the upper limit of the constrained value
divided by ε. Its infimum is (3). At infinity the rule T = n gives the matching lower bound.

10


For finite y choose a sequence attaining the penalized supremum up to o(1) in the last
display. Write wn = E|sT |p /ε. Comparison with the same rule priced at t ± h, 0 < h < t, gives
V (t) − V (t + h)
V (t − h) − V (t)
≤ lim inf wn ≤ lim sup wn ≤
.
h
h

(26)

Hence wn → −V ′ (t). Choose t just above the unique minimizer t∗ = (φ(y)Bi /(2p))2p/(2p+1) .
Then −V ′ (t) < 1, so these rules are eventually feasible. Their scaled gains tend to V (t) − tV ′ (t).
Letting t ↓ t∗ gives (2). The penalized approximants can be taken from bounded windows of
slowly increasing scaled length by Lemma 7. All comparisons hold for ordinary rules without
randomization. Proposition 3 and Theorem 4 give (4). Taking the supremum also over signs
and thresholds proves (5). For finite third absolute moment the Berry and Esseen bound gives
Dn = O(n−1/2 ) = o(ε).
Proof of Theorem 2. For p = 1 the mean condition is E(−sT )+ = E(sT )+ . Thus every pair
a, b > 0 with a + b = 2 gives the same expected charge as equal prices. Use the minimizing
pair of (21) and multiply it by t. This gives the upper bound as before. To obtain the lower
bound repeat (26) in each price coordinate at (ta, tb). The limiting objective φ(y)BS (ta, tb) is
differentiable in the two prices by (20), and its partial derivatives agree there. Consequently
EsT = o(ε),

E|sT |/ε −→ −V ′ (t),

V (t) = φ(y)Beq t−1/2 .

In the second formula use a + b = 2 and the derivative in the scaling direction. With t > t∗ as
above there is strict slack in the budget.
Here are the details of enforcing exact equality. Write µ = |EsT |. Mix the chosen rule with
a deterministic displacement of opposite sign, of size d in scaled units, using the latter with
probability µ/(d + µ) (zero if µ = 0). This enforces the mean and adds at most µdp−1 to the
scaled moment E|sT |p . For p = 1 take d = ⌈m⌉/m. The mixing probability is o(ε), as is the
cost increase.
For p ̸= 1 use the equal price near optimizers of Theorem 1. We control their first moments
√
by localization. On a fixed window, omit any rule outside paths that start within R m of
the threshold at time N , using n on the omitted paths. This restriction is known before any
selection in the window. The loss in scaled penalized value is OH,L (1/R) for bounded thresholds
√
by the same excursion bound as in Lemma 7 (the moving boundary is within o( m)). For fixed
R, H, L, (23) therefore gives E|sT | ≤ CR,H,L ε. Taking the windows and then R sufficiently large
at each successive accuracy, a diagonal sequence gives
E|sT | ≤ An ε

(27)

for any prescribed An → ∞, with o(1) loss in scaled penalized value. This last assertion,
with a slowly diverging factor, is the estimate we use for both ranges of p. For p > 1 take
√
√
d = ⌈m ε⌉/m → 0. Choose An so slowly that An ε → 0 and An dp−1 → 0. Then the mixing
probability is o(1) and the moment increase is o(ε). The deterministic rule has |G| = o(ε) by
(6)’s range estimate with k = dm and the moving threshold bound, so the mixture preserves
the leading gain. For p < 1 take d = ⌈m/ε⌉/m and choose An with An /d → 0 and An dp−1 → 0.
The mixing probability is now o(ε) and the cost increase is again o(ε). All displacements have
dm = o(n) and are integral in the original units. The slack in the choice of t absorbs the
corrections before passage to t∗ . The argument at infinity needs no correction.
For Brownian motion the proof is identical, omitting integer rounding and taking planned
time one. To pass to a continuous local martingale, extend it after time one by independent
Brownian increments. By the Dambis, Dubins and Schwarz time change theorem [4], M1 = W[M ]1
for Brownian motion in the inverse clock filtration. The bracket at one is a stopping time in
that filtration. Indeed for Cu = inf{s : [M ]s > u} the event {[M ]1 ≤ u} equals {Cu ≥ 1} by
continuity and monotonicity. This gives the upper bound. Conversely the bounded Brownian
11


rules in the proof, with horizon L′ > 0, give martingales Ms = W(L′ s)∧T for 0 ≤ s ≤ 1, with
[M ]1 = T . This gives the lower bound even with the mean restriction. For integrable bracket
the isometry follows by localization and convergence in L2 .

7

The same constants for martingale differences

The argument also yields a sharp form of the variation term in the martingale central limit
P
theorem. Let Mj = jk=1 Dk be a finite real martingale starting at zero, with filtration (Fj ),
P
terminal index N , conditional variances vk = Ek−1 Dk2 and Aj = k≤j vk . Here Ej denotes
conditioning on Fj . Fix 0 < ρ ≤ 1 and assume
δρ,
ρ < 1,
δ log(1/δ), ρ = 1.

(

Ek−1 |Dk |2+ρ ≤ δ ρ vk ,

0 < δ ≤ 1/2,

γ=

(28)

Bounded differences |Dk | ≤ δ qualify with ρ = 1.
Theorem 8. For every p > 0,
n

o

dK (MN , Z) ≤ Cp,ρ γ + (E|AN − 1|p )1/(2p+1) .

(29)

Let ε ↓ 0, γ = o(ε), and take the supremum over all lengths and martingales satisfying (28) and
E|AN − 1|p ≤ ε2p+1 . Then
sup dK (MN , Z) = εKp (BS , 0) + o(ε).

(30)

2 = 1 the same conclusion holds, replacing B by B
Under EMN
eq just when p = 1. Both sharp
S
asymptotics hold also if the supremum is restricted to |Dk | ≤ δ.

For comparison, in the bounded case with p ≥ 1, the estimate [2, (13)] includes a term

δ 2p/(2p+1) . Equation (29) permits the smaller order δ log(1/δ) there. Our input is the uniform

clock estimate in [2, Theorem 2.1]. We give the details because an approximation of a complete
path without control of what can be predicted from its past would risk introducing the larger
constant BA .
Proof. Conditional moment comparison gives vk ≤ δ 2 . Extend the row with independent fair
signs times δ, enough to reach all clock levels used below by a deterministic index. Write
K(t) = min{k : Ak ≥ t} for t > 0. Then 0 ≤ AK(t) − t ≤ δ 2 . The stopped row is obtained
by predictable multipliers,
√ so (28) is preserved. For 1/2 ≤ t ≤ 2 and small δ, Fan’s theorem
applied after division by t gives
√
sup |P(MK(t) ≤ x) − Φ(x/ t)| ≤ Cρ γ.
(31)
x

2
Indeed
√ the normalized variation differs from one by at most δ /t and the moment parameter is
δ/ t.
For (29) set w = γ + (E|AN − 1|p )1/(2p+1) , which we may take small. Except on a set of
probability at most w, |AN − 1| ≤ w2 . Then N lies between K(1 − 2w2 ) and K(1 + 2w2 ). Given
the history at the first index, the conditional second moment of the maximum displacement over
this interval is O(w2 ) by Doob’s inequality and the variation bound. For a threshold y, each
unit interval of the variable x = (MK(1−2w2 ) − y)/w has probability Oρ (w) by (31). A change
of indicator from the initial index in the window requires a displacement at least w|x|, with
conditional probability at most C/(1 + x2 ). Sum over unit intervals and compare the initial
normal law of variance 1 − 2w2 with the standard normal to get (29).

12


For the sharp upper bound, use fixed prices a, b and H > a−1/p , L > 0. Set k(s) = K(1+sε2 )
for −H ≤ s ≤ L, Xs = (Mk(s) − y)/ε, sN = (AN − 1)/ε2 . We claim, uniformly over thresholds
and admissible rows, that
E [1MN ≤y − 1X0 ≤0 − q(sN )] ≤ εφ(y)

Z n

o

S
VH,L
(x) − Px (X0Br ≤ 0) dx + εL−p + o(ε),

(32)

R

where X Br denotes the Brownian experiment. The remainder is for fixed H, L. At the starting
index the law of X−H divided by ε satisfies the local interval limit (24) and the uniform unit
interval bound, by (31) and γ = o(ε). If N < k(−H), its charge exceeds one, and one may use
the nominal index k(0) with zero charge instead. If N > k(L), choosing the final grid point
of charge q(L) loses at most one on this event, which has probability at most εL−p . These
replacements are observable by the respective decision times.
On |X−H | > R the remaining positive gain is bounded by the probability of crossing during
the window, at most CH,L ε/R after integration as in the preceding paragraph. On |X−H | ≤ R
round the remaining choice to the first grid index k(sj ) ≥ N , on a fixed partition of [−H, L]
containing zero. This is a grid stopping rule. For mesh η the charge changes by at most the
modulus of q at η + δ 2 /ε2 on a slightly enlarged window, since Ak(s) overshoots by at most δ 2 .
Here and below the nominal replacement has grid charge zero.
Two conditional estimates justify comparison with the Brownian grid. For consecutive
points spaced by l > 0, the scaled increment has conditional distribution function within o(1)
of that of N (0, l), uniformly given the initial history of the block. Indeed its unscaled √
variation
2
2
is within δ of lε . Apply the same theorem as in (31) to the block divided by ε l, since
δ/ε → 0. For a direct conditional justification, restrict the probability law to any event of
positive probability known at the starting index of that block. With zero increments outside
the block the conditional moment estimates still hold under this law, since on an active step
the restricting event is known before that step. This yields the conditional assertion first at
rational thresholds and then at every threshold. The same argument applies to the whole block
from −H to zero.
Second, for Y the unscaled partial displacement inside one block and D = lε2 + δ 2 ,
conditionally at the start,
Estart max |Y |2+ρ ≤ Cρ (D1+ρ/2 + δ ρ D).
To see this, Taylor expand |y + z|2+ρ to first order with error at most Cρ (|y|ρ z 2 + |z|2+ρ ). Sum
conditionally and use the pathwise bound D on the sum of variances. Doob’s L2 inequality
bounds Estart max |Y |ρ by (4D)ρ/2 . Apply Doob once more with exponent 2 + ρ. Thus for fixed
d > 0 the upper limit of the conditional probability of a displacement over dε from a block start
in any block, given the history at k(−H), is at most CH,L,ρ d−2−ρ η ρ/2 . This follows by summing
l1+ρ/2 , taking the limit first with the partition fixed.
Consequently, on the compact starting interval we may enlarge the threshold by 2d in scaled
units to allow rounding, with the preceding error multiplied by OR (ε). For the resulting grid
problem the Brownian grid value at X−H − 2d bounds the conditional expected payoff up to
o(1) for a fixed grid. In fact, in backward induction each Brownian continuation function of
position is decreasing with range of length at most one. Replacing a normal transition by a
conditional transition therefore costs at most its Kolmogorov error by integration over level sets.
Taking the maximum preserves the error, and the number of grid points is fixed. The baseline
uses the whole block estimate. Integrate with the local interval limit as in Lemma 7. The grid
value is bounded by the continuous value, and the spatial shift costs at most 2d in the Lebesgue
integral. Let η, then d, tend to zero and finally let R tend to infinity. This proves (32).
By (31) at time one the baseline error is o(ε). The argument works with strict indicators
as well, so reflection controls both signs. Let L → ∞ in the upper limit in (32), then optimize
2 . The two choices of prices here are (t, t)
prices as in Theorems 1 and 2, using EAN = EMN
13


and, in the unit variance case at p = 1, (ta, tb) with (a, b) from (21). The expected penalty is
at most tε in either case.
For the lower bound take the bounded stopping rules from Theorems 1 and 2 for independent
√
fair signs, with n chosen arbitrarily large so that 1/ n ≤ δ and nε2 → ∞. The stopped
√
√
differences Xj 1T ≥j / n up to the deterministic horizon have sum ST / n and variation exactly
T /n. This realizes both constants.

Scope of the checks
The arguments for the probability limits, Brownian stopping, integrals and asymptotics are
mathematical proofs in this article. The accompanying rational computations check the
enclosures and compare backward maximization with direct path calculations. The Lean file
proves the finite decision and price inequalities on arbitrary finite binary trees with rational
probabilities. It proves the bound for monotone tests of signed masses used in the finite version
of the transition comparison. It also proves a discrete version of (17). For a nonnegative
transition matrix, prescribe the value at one state at each step and propagate the other entries.
Subtract the continuation there to obtain signed charges. If no positive charge follows a negative
one, injecting just the positive parts solves the recursion allowing exercise at that state. This
is the discrete counterpart of the sign argument, with no passage to Brownian motion in the
formalization. Lean checks the last integer comparisons for the four constants from their input
enclosures.

References
[1] American Institute of Mathematics. Stein’s method and applications in high dimensional
statistics, Problem 1.45. Workshop of August 2018.
[2] X. Fan. Exact rates of convergence in some martingale central limit theorems. Journal
of Mathematical Analysis and Applications 469 (2019), 1028 to 1044. Numbering follows
version 9 of the preprint.
[3] A. Gut. Anscombe’s theorem 60 years later. Sequential Analysis 31 (2012).
[4] I. Karatzas and S. E. Shreve. Brownian Motion and Stochastic Calculus. Second edition,
Springer, 1991. Chapter 3, Section 4.
[5] D. Landers and L. Rogge. The exact approximation order in the central limit theorem for
random summation. Z. Wahrscheinlichkeitstheorie verw. Gebiete 36 (1976), 269 to 283.
[6] D. Landers and L. Rogge. Sharp orders of convergence in the random central limit theorem.
Journal of Approximation Theory 53 (1988), 86 to 111.
[7] J. C. Mourrat. On the rate of convergence in the martingale central limit theorem. Bernoulli
19 (2013).
[8] Tran Manh Tuong. Nonasymptotic bounds for the random Rotar central limit theorem via
Trotter operators. Preprint, 2026.

14
