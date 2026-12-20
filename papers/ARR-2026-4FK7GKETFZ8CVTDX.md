# When does Fourier chaos survive? Variance loss, local dimension and a Brownian integral test

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FK7GKETFZ8CVTDX/](https://airr.science/papers/ARR-2026-4FK7GKETFZ8CVTDX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FK7GKETFZ8CVTDX/ARR-2026-4FK7GKETFZ8CVTDX-v1.pdf](https://airr.science/papers/ARR-2026-4FK7GKETFZ8CVTDX/ARR-2026-4FK7GKETFZ8CVTDX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FK7GKETFZ8CVTDX` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave65
- **AIRR-RATING-1.4 Screening:** 7.60/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fk7gketfz8cvtdx.v1](https://n2t.net/ark:/77985/a1arr20264fk7gketfz8cvtdx.v1)

## How to Cite

> Lluis Eriksson (2026). When does Fourier chaos survive? Variance loss, local dimension and a Brownian integral test. AIRR.SCIENCE, ARR-2026-4FK7GKETFZ8CVTDX (v1). https://airr.science/papers/ARR-2026-4FK7GKETFZ8CVTDX/

```bibtex
@article{arr_2026_4fk7gketfz8cvtdx,
  author  = {Lluis Eriksson},
  title   = {{When does Fourier chaos survive? Variance loss, local dimension and a Brownian integral test}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FK7GKETFZ8CVTDX (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FK7GKETFZ8CVTDX/},
}
```

## Abstract

A centered coefficient of variance one can make every subcritical Fourier chaos vanish under Gaussian variance subtraction. The precise obstruction is an infinite logarithmic second moment. We prove this for the real part of the analytic series with arbitrary real or complex input. A scalar correction gives a positive limit of the Gaussian dimension throughout the subcritical interval. We also obtain this dimension using just the observed coefficients for normalization. At the endpoint the corrected limit can be diffuse with dimension zero. A convergent integral characterizes this case exactly. The proof gives a deterministic test on ball masses for arbitrary starting measures. It also recovers the logarithm of the limiting mass of a typical ball, up to logarithmic error in the scale index, from the largest subsequent value of a single process at its centre.

## Full Text

AIRR.SCIENCE · ARR-2026-4FK7GKETFZ8CVTDX v1 [Mathematics] 17 Dec 2026

When does Fourier chaos survive?
Variance loss, local dimension and a Brownian integral test
Lluis Eriksson

Abstract
A centered coefficient of variance one can make every subcritical Fourier chaos vanish
under Gaussian variance subtraction. The precise obstruction is an infinite logarithmic
second moment. We prove this for the real part of the analytic series with arbitrary real
or complex input. A scalar correction gives a positive limit of the Gaussian dimension
throughout the subcritical interval. We also obtain this dimension using just the observed
coefficients for normalization. At the endpoint the corrected limit can be diffuse with
dimension zero. A convergent integral characterizes this case exactly. The proof gives
a deterministic test on ball masses for arbitrary starting measures. It also recovers the
logarithm of the limiting mass of a typical ball, up to logarithmic error in the scale index,
from the largest subsequent value of a single process at its centre.

1

The normalization matters

Let T = R/(2πZ) with normalized length λ. Take independent copies ξk of a real or complex
random variable ξ with Eξ = 0 and E|ξ|2 = 1. Fix γ > 0 and write
Pn (x) =

n
X

eikx
ξk √ ,
k
k=1

Xn (x) = ℜPn (x),

a=

γ2
.
4

Ofer Zeitouni asks in AIM Problem 3.2 [1] for convergence of the chaos and equality of its
Hausdorff dimension with the Gaussian value. We start at one since the weight at zero is
undefined. The displayed field in the question is complex even for real input. For positive chaos
we take its real part and subtract the actual pointwise variance term,
(

)

µn ( dx) = exp γXn (x) − 12 γ 2 Var Xn (x) λ( dx).

(1)

Corollary 6 removes all dependence on the law from the normalization. Section 7.2 treats the
complex exponential itself. All almost sure assertions are for a fixed choice of parameters on
one infinite sequence. Convergence of measures is weak on the compact space. Exact dimension
s means that the ratio of log ball mass to log radius tends to s almost everywhere for that
measure. This gives Hausdorff dimension s by the usual covering and mass distribution bounds.
P
Put Y = |ξ|2 , Hn = k≤n 1/k, and define
mk = E[Y 1{Y >k} ],

Dn =

X mk

k
k≤n

D(t) = E[Y min(t, log+ Y )]

,

(t ≥ 0),

(2)

where log+ 0 = 0. Consider two corrected measures,
(
aDn

νn = e

µn ,

νbn = exp a

X 1 − |ξk |2
k≤n

k

)

µn .

(3)

Only the extra factor in the second formula is estimated from observations. The variance in (1)
still uses the second moments of the law.
1


Theorem 1. All three measures converge almost surely.
1. For 0 < γ < 2, both corrected limits are finite, have full support and are exact dimensional
of dimension 1 − a. Their ratio is a positive finite random constant. The ordinary limit is
a positive multiple of the first if E[Y log+ Y ] < ∞ and is zero otherwise.
2. At γ = 2 the ordinary limit is always zero. Both corrected limits have full support, have
no atoms and are exact dimensional of dimension zero precisely when
)
)
(
√
Z ∞(
d D(t)
dD(t)2 dt
I1 < ∞,
Id =
1+ √
(d > 0).
(4)
exp −
4t
t
2t
1
Otherwise both vanish.
3. For γ > 2 all three limits are zero.
For a counterexample take ξ symmetric with total mass 4−m /(m(m + 1)) on the pair ±2m for
each m ≥ 1 and the remaining mass at zero. Its variance is one by telescoping. Its logarithmic
P
second moment is (log 4) m≥1 1/(m + 1) = ∞. Thus (1) loses all mass even for arbitrarily
small fixed γ. Convergence alone misses the obstruction to the dimension assertion. In fact for
each 0 < γ < 2 a deterministic positive multiplier cn gives a finite nonzero limit almost surely
exactly when cn e−aDn tends to a strictly positive finite number. This follows by testing the
total mass in Theorem 1.
Related results. Junnila [8, Theorem 1] proves subcritical convergence for paired Fourier
coefficients with exponential moments, dividing by the exponential expectation. Kim and
Kriechbaum [9] and Basu Roy Chowdhury and Ganguly [3] couple such measures to Gaussian
chaos with mutual absolute continuity, the √
latter throughout the subcritical interval. Their
variance convention gives critical parameter 2. Fan and Meyer [5, Theorems 5.2, 6.1 and 6.3]
obtain dimension loss γ 2 /4 and strict dimension criteria in the model of independent uniform
phases. For exact dimension in the Gaussian setting see also Falconer and Jin [4]. The present
question allows real coefficients, unequal or dependent components, and even laws for which no
exponential normalization by expectation exists.
The logarithmic moment and the loss from truncation at Y = k have an important precedent.
Guo [6, Theorem 1.1 and Section 1.7] states a threshold for circular inputs at criticality with
an additional square root logarithmic factor and studies mixed cutoffs. That preprint was
withdrawn over a coefficient argument. A related withdrawn manuscript [7] uses the integrated
tail and a tilted walk for Taylor coefficients. We credit these ideas independently of the status
of the proofs. We use no theorem from either manuscript. Our questions concern the ordinary
subcritical limit and a different correction at the endpoint. In particular (4) permits positive
mass only for an unbounded variance loss.
The use of a typical point of the random measure goes back to the Peyrière measure. Barral
and Jin [2, Theorem 2.1] compare a supremum and a sum along the distinguished branch of a
symbolic cascade. Our estimates replace separation of branches by cancellation in a ratio and
two bounded moments. A Brownian shift closes the gap between the sum and the supremum.
This yields a criterion even at equality of dimensions, including starting measures with irregular
ball masses. Throughout the proof constants in inequalities can depend on fixed parameters
and on the chosen compact arc.

2

A test for arbitrary ball masses

We first give the argument in a form that also applies to Gaussian fields. Let K be a compact
subset of Euclidean space and σ a Borel probability on K. The same proof works on a compact
2


arc with angular distance. Let Uj be independent positive continuous random functions with
EUj (x) = 1, on their product space. Put
Wj =

j
Y

Ui ,

Mj = Wj σ,

Zj = Mj (K),

Bj (x) = B(x, e−j ),

Jj (x) = σ(Bj (x))Wj (x).

i=1

Balls are open and restricted to K. Start with W0 = 1. Let Fj record the first j functions.
For fixed x, let Qx be the product law tilted in coordinate i by Ui (x). Write Q( dω, dx) =
Qx ( dω)σ( dx). Thus on the first j coordinates and the point, Q has density Wj (x) relative to
P ⊗ σ. This construction precedes any assertion of uniform integrability.
Use the following two bounds, uniform in j ≥ 1, n ≥ j and the indicated points,
E
n
Y

Wj (x)2
≤C
Wj (y)

E[Ui (x)Ui (y)] ≤ C

(y ∈ Bj (x)),

(5)

(|x − y| ≥ e−j−1 ).

(6)

i=j+1

For the second bound we also require the case j = 0 when |x − y| ≥ e−1 . In addition suppose
that there are deterministic numbers uj ∼ cj, c > 0, increasing strictly eventually, such that for
σ almost every x one can couple under Qx to a standard Brownian motion B with
log Wj (x) = 21 uj + B(uj ) + o(j 1/3 )

almost surely.

(7)

Only the large indices with uj > 0 are used. The coupling need not be simultaneous in x.
Here is a deterministic calculation at x ∈ supp σ. Group the indices by sj = log uj ∈ [l, l + 1)
for integers l ≥ 1. Within a nonempty group form
(
)
√
bj (x) = − log σ(Bj (x)) − 12 uj ,
fl (s) = min
max{1, bj (x)/ uj } e|s−sj |/2 .
(8)
j in group

Let G be the Borel set of points of the support where
X Z l+1
l

l

2

fl (s)e−fl (s) /2 ds < ∞,

(9)

omitting empty groups. Each minimum is finite. Borel measurability follows from that of the
ball masses.
Theorem 2. Under (5) to (7), Mj converges weakly almost surely to a finite random measure
M with
EM ( dx) = 1G (x)σ( dx).
For each fixed open set V the limit charges V almost surely exactly when σ(G ∩ V ) > 0. The
limit is diffuse. Almost surely, for M almost every x,
log M (Bj (x)) = sup log Jk (x) + O(log j).

(10)

k≥j

Where σ has local dimension d(x) this gives local dimension d(x) − c/2 at M almost every such
point.
For example, consider independent centered continuous Gaussian increments with partial
sums Fj whose covariances satisfy
Cj (x, y) = c min{j, log+ (1/|x − y|)} + O(1)
uniformly, with the value cj + O(1) on the diagonal. Take Wj = exp(Fj − Var Fj /2). In (5)
the expectation equals exp(Var(Fj (x) − Fj (y))), and the product in (6) equals exp(Cn (x, y) −
Cj (x, y)). Under the tilt the log density at x has the law of Brownian motion plus half its
clock, at times Cj (x, x). These differ from uj = cj by a bounded amount, so Gaussian tails give
(7). This includes arbitrary singular starting measures for such decompositions. The question
here is survival without any further rescaling. Critical chaos with derivative or square root
normalization as in Lacoin [10] is a different limit.
3


3

Crossing a boundary

Write Rs = e−s/2 B(es ). This stationary Gaussian process has unit variance and correlation
e−|s−t|/2 . Its law is invariant under time reversal.
Lemma 3. On a unit interval I, if f ≥ 1 and log f is Lipschitz with constant L, then
P{∃s ∈ I, Rs ≥ f (s)} ≍L

Z

2

f (s)e−f (s) /2 ds.

(11)

I

For a finite nonempty set of sample times in I and arbitrary real thresholds, the same comparison
holds for crossing at a sample, using the envelope in (8) with the given thresholds in place of
√
bj / uj . Its constants are absolute.
Proof. Put h = minI f , N = ⌈h2 ⌉ and divide I into N equal parts. For their left endpoints si
put vi = f (si ) and pi = P(Rsi ≥ vi ). On each part f lies between h and eL h and its square
P
2
varies by OL (1). The normal tail bounds pi ≍ vi−1 e−vi /2 thus identify the integral with i pi up
to constants. If w is the minimum on the part, reflection for B bounds its crossing probability
by twice the normal upper tail at we−1/(2N ) , which is OL (pi ).
For the converse count successful left endpoints. For two of them with thresholds u, v and
correlation ρ, a joint success implies that uRsi + vRsj ≥ S = u2 + v 2 . The variance is S + 2ρuv.
Since
S2
S
(1 − ρ)S
− ≥
,
(12)
2(S + 2ρuv)
4
8
√
the joint probability is at most CL pi pj exp(−c0 |i − j|) for an absolute c0 > 0. Indeed the
√
normal tail prefactor is at most C/h, and 1 − ρ ≥ c1 |i − j|/N . Summing with 2 pi pj ≤ pi + pj
P
bounds the second moment by CL i pi . Cauchy and Schwarz give the lower bound in (11).
For sampled times, a threshold below one makes both sides comparable to one. Otherwise
every sampled success is an envelope crossing. Split the latter event according to whether some
witnessing sample lies to the right or left of the crossing. In the first case stop at the earliest s
with
Rs ≥ vi e(si −s)/2 for some si ≥ s,
now using the given times and thresholds. This is a stopping time by continuity and finiteness.
Choose the first eligible index in a fixed ordering. Given the stopped past, the conditional
mean at the chosen time is at least vi by the Gaussian Markov transition, so the conditional
chance of success is at least one half. Time reversal gives the other case. Thus the continuous
probability is at most four times the sampled probability. The envelope has logarithm Lipschitz
with constant 1/2.
Events Al in successive unit intervals of R occur infinitely often almost surely if l P(Al ) = ∞.
To see this, for l < k condition on the facing endpoints of the two intervals. The Markov
property gives
q
| Cov(1Al , 1Ak )| ≤ e−(k−l−1)/2 P(Al )P(Ak ).
P

Indeed conditional expectation contracts the centered L2 norm and for two standard normals
of correlation r ≥ 0 the centered correlation bound is r. Expanding in orthonormal Hermite
polynomials proves it since degrees m ≥ 1 have multipliers rm , by the Gaussian generating
function. For adjacent intervals ordinary Cauchy and Schwarz suffice. Hence the variance of
any finite consecutive count is bounded by a constant times its mean. Chebyshev’s inequality
gives a hit after every fixed index almost surely. For a finite sum of probabilities the opposite
conclusion is immediate.
Apply this argument to the sampled events in Lemma 3. For fixed x, Brownian motion
crosses bj (x) at times uj infinitely often with probability zero on G, one off G within the
support. These alternatives are unchanged if the path is shifted by ±H(t), where H(t) = t1/3
4


for t ≥ 1 and H(t) = t before one. In fact 0∞ H ′ (t)2 dt < ∞. On the increasing sequence of
times, including zero, the squared shifts of the standardized independent increments have sum
bounded by this integral. Their finite Gaussian likelihood ratios are bounded in L2 since the
second moment is the exponential of the sum of squared shifts. Passing to the limit in both
directions gives equivalence of the laws. From (7) there is therefore a constant η > 0 such that
Qx almost surely
1/3
x ∈ G =⇒ Jj (x) ≤ e−ηj
eventually,
(13)
1/3
x∈
/ G =⇒ Jj (x) ≥ eηj
infinitely often
R

for σ almost every x. This argument uses the coupling separately for each point and the
resulting events concern only the original coordinates.

4

From the distinguished point to the whole measure

Proof of Theorem 2. The nonnegative martingales Mj (g) for continuous g ≥ 0 converge almost
surely. Using a countable dense family including one, boundedness of the total masses and the
representation of positive linear functionals gives the asserted weak limit. Write Λ( dω, dx) =
P( dω)M (ω, dx). We first identify this finite measure on the enlarged space.
The finite part of the tilted law. Let F = {supj Zj < ∞}. Then
Λ = Q|F .

(14)

For a bounded nonnegative function of a finite prefix multiplied by a continuous nonnegative
function of the point, Fatou gives Λ ≤ Q on such tests. Approximation on K by regularity
and extension from finite unions of cylinder rectangles give the inequality on all events. Also
Λ(F c ) = 0 by martingale convergence under P. For the reverse inequality add the indicator of
maxi≤j Zi ≤ L to the test at stage j. Under P its integral against Mj is bounded by L times the
test bound. Dominated convergence on that side and decreasing events under Q give equality
on {supi Zi ≤ L}. Let L increase and use the same determining tests to get (14). Under the
marginal of Q on the field, 1/Zj is a nonnegative martingale since the marginal density through
j is Zj > 0. Consequently either F holds or Zj → ∞, up to a Q null set.
Two ratios. Fix x ∈ supp σ. For 1 ≤ j < n let Aj = Bj (x) \ Bj+1 (x), and use A0 = K \ B1 (x)
and An = Bn (x) for this truncation. For j = 0 set J0 = 1. Cancellation of the prefix gives
EQx

Mn (Aj )
=
Wj (x)

Z

n
Y

Aj i=j+1

E[Ui (x)Ui (y)]σ( dy) ≤ Cσ(Aj ).

(15)

Indeed after cancellation the past factor is just Wj (y) of mean one. The final ball has an empty
product. The reciprocal estimate, for every deterministic Borel A ⊂ Bj (x) of positive σ mass, is
EQx

σ(A)Wj (x)
1
≤
Mj (A)
σ(A)

Z
A

E

Wj (x)2
σ( dy) ≤ C.
Wj (y)

(16)

Here Jensen’s inequality was applied with the normalized restriction of σ. These are the only
spatial moment estimates used.
For x ∈
/ G, Markov’s inequality and (16) show that eventually Zj ≥ Jj (x)/j 2 almost surely
under Qx . Thus the second line of (13) excludes F . For the converse set
Vn =

n
X

Mn (Aj )
.
(1 + j)2 Jj (x)
j=0
5


Equation (15) gives supn EQx Vn < ∞. In particular lim inf n Vn < ∞ almost surely. For x ∈ G,
(13) gives supj (1 + j)2 Jj (x) < ∞, so lim inf n Zn < ∞. By the marginal dichotomy this implies
F for Q almost every pair with x ∈ G. We conclude that
Λ( dω, dx) = Qx ( dω)1G (x)σ( dx).

(17)

In particular the stated expectation holds. Deleting any finite prefix changes the limit only by
division by a continuous strictly positive function on K. Thus charging a fixed open set is a
tail event up to null sets. The zero or one law proves the assertion about open sets.
Mass of a ball at the limit. Work almost everywhere for Λ. For n ≥ j we have
Mn (Bj (x)) ≤ Vn sup(1 + k)2 Jk (x).
k≥j

The open set inequality for weak convergence, valid pathwise for all open sets, gives this upper
bound for M (Bj (x)) with lim inf n Vn . It implies diffuseness by (13) since an atom would have
positive measure among the points being tested.
For a lower bound take a fixed grid of half open cubes of diameter strictly less than e−j and
side comparable to e−j in the ambient space. Let Cj (x) be the cell containing x intersected with
K. Each cell has a bounded number of possible neighbors within distance e−j , each counted a
bounded number of times. Hence
Z

σ(Bj (x))
σ( dx) ≤ CK .
σ(Cj (x))

Null cells may be omitted. By (16) the Λ integral of σ(Cj (x))Wj (x)/Mj (Cj (x)) is at most C.
Finally
Z
X
Mj (Cj (x))
Mj (C) ≤ 1.
(18)
dΛ = E
M (Cj (x))
C: M (C)>0
All three ratios are eventually at most j 2 each, by summability. Thus M (Bj (x)) ≥ j −6 Jj (x)
eventually. Monotonicity gives the same lower bound with j replaced on the right by any k ≥ j.
There are at most CK emj cells in ambient dimension m. Summing over cells of mass
below e−(m+1)j shows that σ(Bj (x)) ≥ e−(m+1)j eventually for σ almost every x. Since (7)
gives log Wj (x)/j → c/2, we have log Jj (x) ≥ −C ′ j eventually. By (13), indices k > j 4
cannot maximize Jk or (1 + k)2 Jk for large j. The polynomial factors on the remaining
range cost O(log j) in the logarithm. This proves (10). At a point of local dimension d(x),
log Jk (x)/k → c/2 − d(x) ≤ 0. If negative, bound all subsequent terms by a line of slightly
larger negative slope. If zero, use Jj and the eventual upper bound one. In both cases the
supremum divided by j has the same limit. Squeezing between consecutive radii completes the
proof.

5

Truncation and the tilted clock

The loss in (2) is increasing and concave in continuous time. More precisely
Z t

D(t) =
0

E[Y 1{Y >es } ] ds = o(t),

0 ≤ Dn − D(log n) ≤ 1.

(19)

For the second assertion fix Y = y. The harmonic sum over k ≤ n, k < y, exceeds
min(log n, log+ y) by between zero and one, by integral comparison. Now integrate with
weight y. In particular Dn stays bounded exactly for a finite logarithmic second moment.

6


Set

γ
ηk = ξk 1{|ξk |2 ≤k} , Lk (x) = √ ℜ(ηk eikx ),
k
X
Lk (x)
ψk (x) = log Ee
, Tn (x) = exp
(Lk (x) − ψk (x)).
k≤n

There are only finitely many deletions almost surely since k P(Y > k) ≤ EY . The following
three sums are finite,
X |Eηk |
X E|ηk |4
X E|ηk |3
√ ,
,
.
(20)
2
3/2
k
k
k
k
k
k
P
√
−1/2
≤ 2 y. For the others sum inside the expectation
For the first use centering and k<y k
over k ≥ max(1, y), bounding the resulting integrands by Cy. In particular
P

X 1 − |ξk |2
k≤n

k

− Dn =

X E|ηk |2 − |ηk |2

k

k≤n

−

X |ξk |2 − |ηk |2
k≤n

k

(21)

has a finite almost sure limit by square integrable martingale convergence and finite deletion.
Call a closed arc regular if it lies strictly inside one of the two semicircles separated by 0, π.
In estimates on a regular arc the constants are uniform over its points. For a sequence zk of
bounded variation with bounded supremum, summation by parts gives
n
X

C(supk≥l |zk | + k≥l |zk+1 − zk |)
eikv
zk
≤
k
l| sin(v/2)|
k=l
P

(22)

whenever the denominator is nonzero. We use this for 1 − mk and qk = Eηk2 . Both have total
variation at most one by disjointness of the discarded layers. In particular with Qk (x, y) =
E[Lk (x)Lk (y)] we have
Qk (x, y) =

)
2a (
(1 − mk ) cos k(x − y) + ℜ(qk eik(x+y) ) .
k

(23)

Lemma 4. Let Nj = ⌊ej ⌋ for j ≥ 1 and N0 = 0. On a regular arc the functions Wj = TNj
satisfy (5), (6) and (7) with
uj = 2a(j − D(j)).
(24)
p

In (7) the error can be taken to be O( log(j + 1)) almost surely.
Proof. For any fixed bounded linear combination L of at most two of Lk (x), Lk (y), log EetL
has Taylor expansion through the variance term with errors bounded by CE|L|3 for the value
and the first two derivatives at t = 1. Indeed the third derivative is a centered third moment
under a tilt with bounded density for 0 ≤ t ≤ 1. The sum of errors is bounded uniformly by
(20). Replacing variance by the raw second moment in the expansion also costs an absolutely
summable error by the first sum there.
For (5), apply this expansion to 2Lk (x) − Lk (y) and subtract 2ψk (x) − ψk (y). The log
expectation is
X

E[(Lk (x) − Lk (y))2 ] + O(1) ≤ C|x − y|2

k≤Nj

X

k + O(1).

k≤Nj

P

For (6), the log product equals Nj <k≤Nn Qk (x, y) + O(1). In (23) the difference phase has
| sin((x − y)/2)| ≥ c2 e−j and the sum phase stays away from resonance. Thus (22) bounds both
terms, including the case j = 0.
At the root, tilt each independent input by exp(Lk (x) − ψk (x)). Its projection to the
sequence of block functions has the required law. The tilted mean of log Wj (x) and its variance
vj are respectively
1
2

X

Qk (x, x) + O(1) = uj /2 + O(1),

k≤Nj

X
k≤Nj

7

Qk (x, x) + O(1) = uj + O(1).

(25)


This follows by differentiation, (19) and (22). Moreover vj − vj−1 → 2a. Indeed the summable
errors on one block tend to zero, the reflected term tends to zero by (22), mk → 0, and the
harmonic sum on the block tends to one. The total third absolute moment of the individual
centered tilted summands, summed over all indices, is finite by (20) and boundedness of each
tilt density.
For clarity we give the normal approximation used here. If centered independent real
variables Zi have total variance v > 0, their finite sum can be coupled to N (0, v) with mean
P
absolute error at most Cv −1 i E|Zi |3 . Scale to v = 1. For a smooth Lipschitz test g of Lipschitz
constant one centered at a standard normal, the solution
f (z) = −

Z ∞

2

g(z + t)e−zt−t /2 dt

0

of f ′ − zf = g has bounded second derivative by an absolute constant. In fact f ′′ = (1 + z 2 )f +
2
zg + g ′ . For z ≥ 1 the integral without g differs from 1/z by at most 1/z 3 by 1 − e−t /2 ≤ t2 /2.
Replacing g(z + t) by g(z) costs at most 1/z 2 , and |g(z)| ≤ |z| + 1. On [0, 1] use the integral
P
directly and on the negative axis use centering and reflection. If S = i Zi , Si = S − Zi , Taylor
P
P
expansion of E[Sf (S)] about the Si gives i EZi2 Ef ′ (Si ) within C i E|Zi |3 . Replacing Si
by S costs at most the same order by Hölder. This proves the test bound. In one dimension
the supremum over Lipschitz tests is the integral of the absolute difference of the distribution
functions, by integrating the sign of their difference and smooth approximation. The common
quantile coupling attains this integral by Fubini.
Apply the bound separately to each sufficiently late centered block under Qx . Use
independent couplings, lifting them to the inputs by conditioning on each block sum. Since
block variances are bounded below eventually, the absolute errors have summable expectations.
Thus the centered path differs by O(1) almost surely from independent normal sums of variances
vj − vj−1 , allowing arbitrary matching of the finitely many early blocks. Realize these sums as
B(vj ) by inserting Brownian bridges, skipping zero durations. By (25) the Gaussian differences
B(vj ) − B(uj ) have uniformly bounded variance. Gaussian tails and summability prove the
stated error. Finally uj ∼ 2aj and uj+1 − uj → 2a by (19).

6

Converting the crossing test to a tail integral

Proposition 5. Suppose σ is supported on a regular arc and for all x in its support and all
small r,
C −1 rd ≤ σ(B(x, r)) ≤ Crd
for some d > 0. Then Tn σ converges weakly almost surely. The limit has expectation σ if
a < d or if a = d and Id < ∞. In those cases it has full relative support and is diffuse of exact
dimension d − a. In all other cases it is zero.
Proof. The weak limit exists by the martingale argument for all n, hence agrees with that for
Nj . In (8) the boundary now equals
bj = (d − a)j + aD(j) + O(1).

(26)

For d =
̸ a the linear drift decides the crossing event since B(uj ) = o(j) almost surely. For a = d
we can omit the bounded error by the shifts in the proof of (13). Write u(t) = 2d(t − D(t)).
Almost everywhere for large t one has u′ (t) → 2d in the sense that the derivative lies uniformly
within any prescribed tolerance of 2d on a sufficiently late tail. Also 0 ≤ D′ ≤ 1 almost
everywhere. Therefore sampling B(u(t)) only at integer t does not change the zero or one
alternative for infinitely many
√ crossings of dD(t). Indeed on each unit interval the Brownian
oscillation is eventually O( log t) almost surely by reflection, while the boundary varies by at

8


most d. In the case of only finitely many sampled hits the shift argument gives an eventual gap
of order t1/3 , and the converse follows by inclusion.
p
Under s = log u(t) the continuous threshold is g(s) = dD(t)/ u(t). If D vanishes identically
the test diverges and crossings recur. Otherwise D is positive eventually and concavity gives
0 ≤ tD′ (t) ≤ D(t). Hence log g is Lipschitz on a tail, since ds/ dt ≍ 1/t. Lemma 3 and the
2
count argument after it give the integral of (1 + g)e−g /2 ds as convergence test. On unit
intervals where g dips below one both the hit probability and the integral are comparable to
one by the Lipschitz bound. This justifies that form even at small levels.
Now g 2 /2 = dD(t)2 /(4(t − D(t))). For D(t) ≤ t3/5 the difference from dD(t)2 /(4t) is
−1/5
O(t
). On the complementary set both integrands with respect to dt/t are bounded by
√ −c t1/5
C(1 + t)e 3
with c3 > 0. Thus the test is precisely (4). Theorem 2 proves the assertion,
using a countable base for full support.
In the strictly subcritical case there is also a local fluctuation formula. Let M denote the
limit in Proposition 5 and take a < d. Under P( dω)M (ω, dx), conditionally for σ almost every
x, there is a coupling in which
log M (Bj (x)) = −(d − a)j − aD(j) + B(uj ) + O(log j)

almost surely.

(27)

Indeed, for each j the supremum over k ≥ j of
B(uk ) − B(uj ) − 12 (d − a)(k − j)
has a uniform exponential upper tail, since uk − uj ≤ 2a(k − j) and one can sum the exponential
moment bounds with a sufficiently
small fixed positive exponent. These suprema are eventually
p
O(log j). For the error O( log(k + 1)) in Lemma 4, absorb growth beyond j into the other
half of the linear drift, using log(k + 1) ≤ log(j + 1) + (k − j). Monotonicity of D and (10)
give
√ (27). For example the limsup and liminf after adding (d − a)j + aD(j) and dividing by
4aj log log j are 1 and −1. This follows from the Brownian law of the iterated logarithm since
the time gaps are bounded. The almost sure limits at typical points persist after multiplying
M by a positive continuous function.

7

Returning to the original coefficients

Proof of Theorem 1. Let M be the almost sure weak limit of Tn λ on the whole circle. Its
expectation is dominated by λ by Fatou on continuous nonnegative tests. Thus it charges
neither 0 nor π, nor any other fixed endpoint. Take a countable exhaustion of the two open
semicircles by regular arcs. Almost surely the restrictions converge on all these arcs since their
boundaries are null. Proposition 5 applied to normalized length there determines M everywhere.
In the case of survival it has full support and the claimed dimension. In the remaining cases it
vanishes.
It remains to justify the change of density, particularly near the two exceptional points. Put
q = Eξ 2 and δ(x) = dist(x, {0, π}). The variance in (1) is
Var Xn (x) = 21 Hn + 21 ℜ

X

q e2ikx /k.

k≤n

By the Taylor expansion of Lemma 4, (20) and the finite deletion property,
νn = Rn Tn λ,

log Rn (x) = An (x) − aℜ

X

(q − qk )e2ikx /k,

(28)

k≤n

where An converges uniformly almost surely to a continuous function. Indeed An is the sum
P
P
of γXn − k≤n Lk and k≤n (ψk − Qk (x, x)/2). The first stabilizes and the second converges
absolutely and uniformly. The nonoscillating loss aDn cancels exactly.
9


The coefficients q − qk tend to zero and their tail variation from l onward is at most ml .
Thus (22) gives local uniform convergence of Rn to a strictly positive continuous R off the
exceptional set. For every ε > 0,
sup Rn (x) ≤ Cε (ω)(1 + δ(x)−ε )

(δ(x) > 0)

(29)

n

with almost surely finite Cε . In fact, beyond a fixed index where aml ≤ ε, sum absolutely up to
⌈1/δ⌉ at cost at most ε log+ (1/δ) + O(1), then apply (22) and | sin x| ≥ 2δ/π to the rest.
Fix 0 < ε < 1 and put w = 1 + δ −ε off the two points, with any finite values there. For
r > 0 the integrals of w1{δ<r} against Tn λ form a nonnegative martingale. By the maximal
inequality the probability that their supremum exceeds b > 0 is at most
b−1

Z

w dλ = O(b−1 r1−ε ).

{δ<r}

Monotonicity as r ↓ 0 and countably many b show that the supremum tends to zero almost
surely. Also M (w) < ∞ almost surely. This and (29) permit removing a continuous cutoff near
the two points after passing to the limit elsewhere. Thus νn → RM , with no extra mass at
the exceptional points. Local positivity and continuity preserve the dimension, diffuseness and
support conclusions.
Equation (21) gives the assertion for νbn . Multiplying by e−aDn gives that for µn . At a = 1
either Dn → ∞ or D is bounded, in which latter case (4) diverges. In both cases µn → 0.

7.1

A normalization requiring no input law

The scalar in (3) can be used without knowing even q. The price is a change of density in the
limit. In the case of real inputs that density can have a nonintegrable singularity with respect
to length, so a separate argument is needed.
Corollary 6. Under the hypotheses of Theorem 1 the measures
(

ρn ( dx) = exp γXn (x) − a

X |ξk |2

k

k≤n

)

λ( dx)

converge almost surely to a finite measure with the same null sets as the limit νb of νbn . Off the
two exceptional points its density relative to νb is
(

exp aℜ

)
X

2ikx

qe

/k .

k≥1

In particular the survival test and all conclusions about dimension apply without knowing the
distribution.
Proof. The formula for Var Xn gives the finite version of the density, with locally uniform
convergence away from the two points by (22). To rule out concentration there it suffices to
treat the auxiliary measures
Pn∗ ( dx) = eSn (x)−ahn λ( dx),

Sn =

X

Lk ,

hn = Hn − Dn .

k≤n

Indeed ρn /Pn∗ as a ratio of densities is bounded uniformly in n, x almost surely by finite deletion
and (21).
Fix z = 0 or π. For large j write l = Nj and Ij = B(z, e−j ). For A ⊂ Ij of positive length,
E[Pl∗ (A)1/2 ] ≤ Cλ(A)1/2 .
10

(30)


Factor out eSl (z)/2 and use Jensen under the probability tilted by this factor. First, log EeSl (z)/2 ≤
ahl /2 + C since the sum of raw second moments at z is at most 4ahl and the remaining errors
are summable. Second, under this tilt the expectation of eSl (x)−Sl (z) is uniformly bounded for
x ∈ Ij . Indeed the logarithm is the difference of the log expectations for Sl (x) − Sl (z)/2 and
Sl (z)/2. Their linear contributions are bounded by (20). The quadratic difference is a sum of
P
E[Lk (x)(Lk (x) − Lk (z))] up to the factor 1/2, bounded in absolute value by C k≤l |x − z| ≤ C.
This proves (30).
For n ≥ l compare Pn∗ (A) with the positive martingale in n
Tn (x) ∗
Pl ( dx).
A Tl (x)

Z

Yn (A) =

We have Pn∗ (A) ≤ CYn (A) in either of two ranges. For A = Ij \ Ij+1 take every n ≥ l. For
P
A = Ij take l ≤ n < Nj+1 . In fact the log density difference equals aℜ l<k≤n qk e2ikx /k + O(1)
by the same expansion as (28). This is bounded by (22) in the first range and by the harmonic
sum over one block in the second.
Conditionally on the first l inputs, the maximal inequality bounds the chance of
supn≥l Yn (A) > b by min(1, Pl∗ (A)/b). By (30) its unconditional probability is at most
C(e−j /b)1/2 . Choose b = e−j/2 and sum in j. Almost surely, for all large j both comparisons
give bounds Ce−j/2 throughout their respective ranges. For Nk ≤ n < Nk+1 and k ≥ j,
decompose Ij into the annuli through k − 1 and the final Ik . The geometric sum tends to zero
with j, uniformly in those n. This proves the required tightness away from the points. The
local limits thus define a finite global limit with zero mass there.

7.2

The complex exponential

There are two natural readings of variance for the literal complex expression. Under the
Hermitian convention E|Pn |2 = Hn , the total variation measure of exp(γPn − γ 2 Hn /2)λ is
2

e−γ (Hn −Var Xn )/2 µn .
The multiplier is at most one everywhere and tends to zero uniformly on each regular arc.
By Theorem 1 the limiting positive measure has no atoms at 0, π. Taking closed shrinking
neighborhoods there gives convergence to zero in total variation.
With the bilinear subtraction EPn2 there is almost surely no weak limit in the space of
finite complex measures for any fixed γ > 0. On a fixed regular arc K of positive length the
subtraction is uniformly bounded by (22). Choose 0 < β < min(γ, 2). From (3) at β, the
variance formula and positive mass on the interior,
Z

(

βXn

e
K

β2
dλ ≥ c(ω) exp
(Hn − Dn )
4

)

−→ ∞

eventually with c(ω) > 0. Hölder gives divergence at γ, hence divergence of total variation. Weak
convergence would imply bounded norms by uniform boundedness on C(T). This argument
concerns measures and makes no assertion about distributional limits on smooth tests.

8

Examples at the boundary

The integral test separates very different outcomes even when all laws violate the logarithmic
p
p
moment. For p = 1, 2, 3 set Y = 4m √
with probability 4−m /(m(m + 1)) for each m ≥ 1, put
the remaining mass at zero, and give Y a fair independent sign. Each law has variance one.
In units of log 4, the continuous loss at t = rp log 4 is
r
r−1
X
X (j + 1)p − j p
D(rp log 4)
mp
rp
=
+
=
.
log 4
m(m + 1) r + 1 j=0
j+1
m=1

11

(31)


The first equality integrates over the atoms, the second over the successive intervals between
their logs. Between successive displayed times the loss is linear. The exact values are as follows
for a = 1 and starting measure λ.
p

D(rp log 4)/ log 4

Order of D(t)

Corrected limit

1
2
3

Hr
2r − Hr
3r(r − 1)/2 + Hr

log
√ t
t
t2/3

zero
zero
positive and diffuse

For p = 3, (10) even gives log ν(Bj (x)) ∼ −D(j) at typical points of the corrected limit ν.
Indeed the Brownian error is o(D(j)) almost surely by Gaussian tails, and D is increasing. The
weight in (28) changes the local logarithm by a bounded
amount.
√
To see the sharp constants, suppose D(t) ∼ C t log log t with C > 0. Then I1 converges
for C > 2 and diverges for C < 2. At equality prescribe on a tail
q

D(t) = 2 t(log log t + b log log log t) + O(1).

(32)

The integrand including the differential is then comparable to
dt
.
t log t (log log t)b−1/2
Survival holds exactly for b > 3/2. Every displayed profile isprealized up to bounded error.
Write F for the desired leading function. In each case F = C tL(t) with L > 0, tL′ /L → 0
and t2 L′′ /L → 0. Thus F ′ ∼ F/(2t) and F ′′ ∼ −F/(4t2 ). Choose a probability law ρ on [0, ∞)
with tail F ′ (t) for large t, assigning unused mass to zero. Give Y = ez law e−z ρ( dz) under
this parametrization and put the remaining probability at Y = 0. Then EY = 1 and (19) gives
D′ = F ′ eventually. A fair sign again supplies centered real coefficients. This construction
explains why a second moment alone cannot decide the behavior at criticality after correction.

9

Finite verification

The proof uses no numerical fit. The accompanying Lean module Fourier proves finite rational
versions of (15) and (16) and the corresponding tail bounds for any finite list of independent
layers, with arbitrary dependence within each layer. In annulus the location law is the
normalized restriction to a shell. The variables in the two lists are the prefix and the later
layers. In core the location law is the normalized restriction to a ball or cell. The factors on
the right are computed from the individual laws. The lemmas energyTail and logDivergence
give the energy remainder and the lower bound
k −1
2X

m=1

m

1
≥ k/2
m(m + 1)

for the example. There is no formalization here of weak convergence, Brownian motion or the
Fourier estimates.
The Python verification independently enumerates the product atoms, uses the terminal tilt
on both sides of the time split and checks every jump of the two ratio tails. It checks (18) on finite
partitions, (12) on a rational grid and (31) by both summations. For reproducible checks of the
strict inequality Y > k in (2), the integer parts of 109 Dn at (p, n) = (1, 4096), (2, 256), (3, 65536)
are respectively
3902533733,
3978188106,
6750453215.
All three include a truncation level at the last index. These checks serve to detect normalization
or indexing errors.
12


References
[1] American Institute of Mathematics. Zeros of random polynomials. Problem 3.2, posed by
O. Zeitouni. Workshop held in 2019.
[2] J. Barral and X. Jin. On the action of multiplicative cascades on measures. International
Mathematics Research Notices (2022).
[3] M. Basu Roy Chowdhury and S. Ganguly. Invariance principle for the Gaussian
multiplicative chaos via a high dimensional CLT with low rank increments. arXiv 2502.17412.
[4] K. Falconer and X. Jin. Exact dimensionality and projection properties of Gaussian
multiplicative chaos measures. Transactions of the American Mathematical Society 372
(2019).
[5] A. Fan and Y. Meyer. Trigonometric multiplicative chaos and application to random
distributions. arXiv 2104.02524, version 2.
[6] F. Guo. Critical measures and coefficient limits for non Gaussian holomorphic chaos. arXiv
2610.34371, version 2. Withdrawn.
[7] F. Guo. Almost sure bounds and tail phases for critical non Gaussian holomorphic chaos.
arXiv 2611.08467, version 1. Withdrawn.
[8] J. Junnila. On the multiplicative chaos of non Gaussian log correlated fields. International
Mathematics Research Notices (2020).
[9] Y. H. Kim and X. Kriechbaum. Absolute continuity of non Gaussian and Gaussian
multiplicative chaos measures. arXiv 2410.19979.
[10] H. Lacoin. Critical Gaussian multiplicative chaos for singular measures. Stochastic Processes
and their Applications (2024).

13
