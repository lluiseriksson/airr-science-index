# What the extreme starts miss

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2VNJNRK5Q2811TMX/](https://airr.science/papers/ARR-2026-2VNJNRK5Q2811TMX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2VNJNRK5Q2811TMX/ARR-2026-2VNJNRK5Q2811TMX-v1.pdf](https://airr.science/papers/ARR-2026-2VNJNRK5Q2811TMX/ARR-2026-2VNJNRK5Q2811TMX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2VNJNRK5Q2811TMX` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave71
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262vnjnrk5q2811tmx.v1](https://n2t.net/ark:/77985/a1arr20262vnjnrk5q2811tmx.v1)

## How to Cite

> Lluis Eriksson (2026). What the extreme starts miss. AIRR.SCIENCE, ARR-2026-2VNJNRK5Q2811TMX (v1). https://airr.science/papers/ARR-2026-2VNJNRK5Q2811TMX/

```bibtex
@article{arr_2026_2vnjnrk5q2811tmx,
  author  = {Lluis Eriksson},
  title   = {{What the extreme starts miss}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2VNJNRK5Q2811TMX (v1)},
  url     = {https://airr.science/papers/ARR-2026-2VNJNRK5Q2811TMX/},
}
```

## Abstract

Suppose we know the entire distribution at every time from each of the two extreme states. Can we recover the mixing time up to a constant? On the Boolean cube, two monotone reversible chains with precisely these same data and the same equilibrium can mix in one step and in order n steps, respectively. Their common equilibrium is a ferromagnetic Ising law on a ladder with external fields. The slower chain has a Gaussian cutoff profile. The optimal multiplicative uncertainty of a point estimate is of order n. We also determine the sharp factor n comparing the diameter with the distance between the extreme rows. The examples use global updates.

## Full Text

AIRR.SCIENCE · ARR-2026-2VNJNRK5Q2811TMX v1 [Mathematics] 19 Dec 2026

What the extreme starts miss
Mixing diagnostics for monotone reversible chains
Lluis Eriksson
Abstract
Suppose we know the entire distribution at every time from each of the two
extreme states. Can we recover the mixing time up to a constant? On the Boolean
cube, two monotone reversible chains with precisely these same data and the same
equilibrium can mix in one step and in order log n steps, respectively. Their common
equilibrium is a ferromagnetic Ising law on a ladder with external fields. The slower
chain has a Gaussian cutoff profile. The optimal multiplicative uncertainty of a
√
point estimate is of order log n. We also determine the sharp factor n comparing
the diameter with the distance between the extreme rows. The examples use global
updates.

1

The diagnostic

Write Pxt for the law at integer time t from x on {0, 1}n with its coordinate order. We
consider irreducible aperiodic chains with stationary law π. A monotone kernel preserves
increasing functions. In our examples one random increasing map updates all possible
starts simultaneously. Put
E(t) = ∥P1t − P0t ∥TV ,

D(t) = max
∥Pxt − Pyt ∥TV ,
x,y

d(t) = max
∥Pxt − π∥TV .
x

Total variation is the maximum absolute difference on an event. Let tmix (ε) be the first
time d ≤ ε, with default ε = 1/4. The data are
(

)

O(P ) = π, (P0t , P1t )t≥0 .
They include every marginal law from either extreme, with all coordinates observed jointly
at the specified time.
Theorem 1. On n = 2m bits there are positive monotone reversible kernels B, P with
O(B) = O(P ) and the same absolute spectral gap, for which
tmix (B) = 1,

tmix (P ) ∼ (log m)/χ

with an explicit χ > 0. Here and below a kernel argument indicates the default tolerance.
The conclusion persists in order for lazy and continuous time dynamics. Among monotone
reversible chains with the same data the largest ratio of mixing times has order log n.
The mechanism uses two strings of bits. The extreme experiments start with equal
counts in the strings. A split start can instead have a large difference between the counts.
A common random update contracts this difference gradually while the expected average
evolves exactly as in the fast chain.
1


2

Comparison and scope

AIM Problem 1.6 [1] asks about the most distant starts and a diagnostic for mixing. We
take up the diagnostic suggested in the status note, allowing even the full data O. It is
important to specify the information available. With the entire transition matrix and
unlimited computation one can simply compute the mixing time. Theorem 1 gives an
obstruction for the general monotone reversible class. The question for the usual single
site Ising dynamics and the separate Potts question remain outside our conclusions.
Cox, Peres and Steif [2, Theorem 2] already obtained bounded mixing from an extreme
versus a logarithmic lower bound from a split start on a noisy voter star. The star there
is nonreversible for large degree. Indeed at a leaf the odds ratio change on flipping the
centre is 9 for the rate one walk with noise rate one, whereas the centre odds given k
positive leaves among n are (n + 2k)/(3n − 2k). The changes cannot be the same as
required by detailed balance around each square. A four state reversible example [3] gives
D(t)/E(t) = 4/3 for all positive times. We address the size of the loss and exact equality
of observations across kernels.
Theorem 2. For a monotone chain on a finite poset with bottom, top and height h
measured in strict steps, D(t) ≤ hE(t). For every n ≥ 4 and 0 ≤ q ≤ 1, on the full cube
sup D(1) = min{1, nq}

(1)

E(1)≤q

even among positive reversible kernels generated by increasing random maps with
ferromagnetic Ising equilibrium on a path.
Proof of the bound. For an upset U all row probabilities lie between the extreme ones. To
compare rows on any event A, complement if necessary so the bottom is absent. Write
A0 = A and recursively take the upward closure Ui of Ai , then Ai+1 = Ui \ Ai . Each
member of Ai has a chain of at least i + 1 strict steps up to it from the bottom. Thus Ah
is empty. The indicator of A is the alternating sum of the first h upset indicators, which
proves the bound.
For reversible chains the difference of the extreme densities at time t is increasing. By
reversibility it is P t applied to the difference of the two initial densities, itself increasing.
Hence E(t) is attained on an upset. For an upset U , P s 1U is increasing with oscillation at
most E(s). Integration against the extreme row difference gives
E(t + s) ≤ E(t)E(s),

d(kt) ≤ D(kt) ≤ hE(t)k

(k ≥ 1).

(2)

This contraction on increasing tests fits the order metric theory of [4, Theorem 3]. The
AIM note already records the orders of both upper bounds.

2


3

Sharpness in one step

Let cj have j initial ones followed by zeros. Put C = {c0 , . . . , cn } and identify states with
sets. The two extra inputs u = {2, n} and v = {3, n} are incomparable to one another
and to every internal cj . Draw J uniformly in {0, . . . , n − 1}. Map the bottom and top to
cJ , cJ+1 respectively. Send u to the even member of this pair and v to the odd member.
Send every internal chain point to the same fair choice from the pair. Extend to the cube
by taking the join of all assigned images below or at the input. This increasing map takes
values in C. Its kernel K satisfies
EK (1) = 1/n,

DK (1) = 1.

The internal rows on C have law ν, with endpoint weights 1/(2n) and internal weights
1/n. Direct multiplication gives detailed balance on C. For instance the flow from either
endpoint to each internal rank is 1/(2n2 ) in both directions. The parity rows have disjoint
support, even though their probabilities on every upper tail are bracketed by the endpoint
rows.
A device for preserving the random maps. Suppose a nonnegative stochastic matrix
R has rows close in ℓ1 to those of a kernel on a chain of outputs containing both extrema.
Suppose the latter has positive entries there and strictly increasing probabilities of every
proper nonempty chain tail along strict input comparisons. For every off chain output
y and input x, take mass R(x, y) of the map sending x to y, all strictly greater inputs
to the top, and everything else to the bottom. These are increasing maps. Their total
mass tends to zero as the error tends to zero on a fixed space. The leftover rows have
equal mass, stay positive on the chain and retain their tail inequalities. A single uniform
quantile then couples all leftover rows increasingly. More precisely, for N inputs and row
error r, each leftover row is within (1 + N )r in ℓ1 of its reference row.
Full support. Write g(x) = 2|x|/n − 1 and B0 (x, y) = ν(y)(1 + g(x)g(y)/4). Every
proper nonempty tail has positive g integral under ν. Use T = (1 − η)K + ηB0 with
0 < η < 1. For 0 < δ < 1 put
π(x) ∝ 2x1 −xn δ #{i:xi <xi+1 } .
This is a ferromagnetic law with fields since 1a<b = (1 − a)b for bits. Its restriction
conditioned on C is ν. Add π(y)T (y, x)/π(x) to each entry from x ∈ C to y ∈
/ C,
deducting the sum from the diagonal. This restores detailed balance. For fixed η and
small δ, after setting aside (1 − η)K the normalized remainder is nonnegative and tends
to B0 . Apply the device above. Mixing in an arbitrarily small independent draw from π
gives positivity. Letting η decrease proves sharpness at the limit. To enforce E(1) ≤ q,
retain a fraction min(1, q/E(1)) of the kernel and otherwise draw from π. Both distances
scale by that fraction. This proves (1).

3


4

A pair with the same observations

We now arrange for a discrepancy to last through many updates. Take m ≥ 4, 0 < c ≤ 1/4,
and two strings of m bits. Let i, j be their counts of ones. Define
rs = 2s/m − 1,

f (x) = (ri + rj )/2,

C = {(cs , cs ) : 0 ≤ s ≤ m},

using strings of length m from now on. Write ν for the uniform law on this new C. Our
reference transition draws a rank s with probabilities
bi (s) =

1 + cri rs
,
m+1

B0 (x, y) = ν(y)(1 + cf (x)f (y)).

(3)

In particular the latter kernel on the diagonal has the former transition rule. For general
inputs its row is the average of bi and bj on C.
The ideal slower update K. Use the same uniform variable in (0, 1) for the two
quantiles of bi , bj , obtaining a, b. If their difference in absolute value is at least two, move
both ranks one unit toward the other. If they differ by one, set both equal to the smaller
or both to the larger by a common fair coin. Preserve ties. Output the two initial strings
cs , ct of the resulting ranks s, t.
Lemma 3. The updates are increasing random maps. K agrees with B0 in every row on
C, in both extreme columns, and on applying the two kernels to f . Every output is either
in C or has strictly smaller count difference in absolute value.
Proof. For the cumulative probability through s we have
s+1
m−s
Fi (s) =
1 − cri
.
m+1
m
(

)

(4)

Thus the quantiles are increasing in the input ranks. Each corrected coordinate is increasing
in both raw ranks for either coin, by inspection of the three regions a + 1 < b, |a − b| ≤ 1
and a > b + 1. The sum of the two ranks is preserved in expectation. This proves the
assertion about f and ties give the row agreement.
For i ≤ j, put k = j − i. The largest cumulative difference, measured in units of
1/(m + 1), is at most ck(m + 1)2 /(2m2 ) ≤ 25ck/32. Each atom has at least 1 − c units.
If b > a, the b − a − 1 intervening atoms of bj fit strictly within this difference at a, so
b − a ≤ k for k > 0. The correction strictly reduces every positive raw width. If a = 0,
then b ≤ 1 since 2c < 1 − c. Reflection handles b = m. Thus each final extreme has the
average of its two raw marginal probabilities, as required.

4


5

A reversible correction

Write N = 4m , η = m−4 and choose
0<δ≤

ηc
1024N 2 m(m + 1)

,

π(x) ∝ δ w(x) ,

B(x, y) = π(y)(1 + cf (x)f (y)).

(5)

Here w counts adjacent rises within both strings plus the number of disagreements across
the rungs. Each rise contributes a ferromagnetic pair term and a field. Each rung
contributes a ferromagnetic term since 1a̸=b = a + b − 2ab. Reversing both strings and
complementing all bits preserves w and negates f , so πf = 0. The zero set of w is C.
Since w ≥ |i − j|, Lemma 3 shows that D0 = K − B0 has nonzero entries only from larger
w to smaller w. In particular D0 vanishes on rows in C. It annihilates 1, f and vanishes
in the extreme columns.
A correction on two rows. Take anchors z− , z+ in C of ranks 1, m − 1, with f = ∓A
in that order, A = 1 − 2/m. Define a signed matrix by
(Lg)(x) = g(x) −

A + sf (x)
g(zs ).
2A
s∈{−1,1}
X

Then L1 = Lf = 0. With Π = diag(π) put
H = LT ΠD0 ,

P = B + (1 − η)Π−1 (H + H T ).

(6)

The correction is reversible and annihilates 1, f since H and its transpose both do so. The
extreme rows of H vanish as neither anchor is extreme, and its extreme columns vanish by
Lemma 3. Thus P has the required rows at time one.
Lemma 4. Both B and P are positive kernels generated by increasing random maps. In
fact P = (1 − η)K + ηR where R is such a kernel.
Proof. In the maximum row ℓ1 norm we claim
∥P − (1 − η)K − ηB0 ∥ ≤ 16N δ.

(7)

The contribution of B − B0 is at most 3N δ by conditioning on C. Put W = ΠD0 ,
J = H − W . Since W goes strictly downhill, the row norm of Π−1 W T is at most N δ. Each
of the two anchor rows of J is a combination of rows of W with coefficients of magnitude at
most two. This bounds ∥Π−1 J∥ by 4N δ using ∥D0 ∥ ≤ 2, and ∥Π−1 J T ∥ by 4N δ using the
transpose bound. Indeed each summand W (y, x)/π(x) has magnitude at most δ because
w(y) ≥ w(x) + 1 whenever it is nonzero. Thus for the transposed anchor correction there
are at most N contributions of magnitude 2δ per anchor. Expanding (6) now gives (7).

5


By (7) the residual R has row error at most r = 16N δ/η from B0 . In columns indexed
by C the reference entries are at least (1 − c)/(m + 1), so R is positive there. If both
states are outside C, the correction adds only nonnegative terms to B and R ≥ B/η there.
In fact H(x, y) = π(x)K(x, y) for such a pair, so the forward term cancels the part set
aside for K. For x ∈ C and y ∈
/ C, K(x, y) = 0. Positivity of P (y, x) and reversibility
imply positivity of R(x, y). Row sums are one. The error for B is at most r as well.
For strictly comparable inputs the f increment is at least 1/m. The sum of rs over any
proper nonempty upper tail of ranks is at least one, by summing the arithmetic progression.
Thus the tail differences for B0 are at least c/(m(m + 1)). Since 2(1 + N )r < c/(m(m + 1)),
the random map construction on page 3 applies to both R and B.

6

Exactly equal observations

The eigenvalue of B on f is λ = cπ(f 2 ) > 0. Equations (3) and (6) give P f = Bf , and
equality of the initial extreme rows. By detailed balance the density of a law after one
step is the same kernel applied to its density. Thus for either kernel, for all t ≥ 1,
P0t (y)
= 1 − cλt−1 f (y).
π(y)

P1t (y)
= 1 + cλt−1 f (y),
π(y)

(8)

Consequently E(t) = cλt−1 π(|f |) and dB (t) = E(t)/2. At time zero some state has
mass at most 1/N , so tmix (B) = 1. By (2) each nonconstant eigenfunction of P with
eigenvalue θ satisfies |θ|t ≤ D(t) ≤ 2mE(t) by comparing the maximum and minimum of
its expectation. Taking roots gives |θ| ≤ λ, proving equality of the absolute gaps.
Why the correction has two anchors. Preserving total mass only requires the
constant function. The second anchor preserves the signed first moment as well. This
keeps both extreme densities in the same two dimensional function space. Reversibility
then propagates the equality without imposing agreement on a typical pair of rows away
from C.
What a trajectory can reveal. Equality in (8) concerns individual times. Even for
entire paths the two experiments can be made arbitrarily close over any prescribed finite
budget. On C the row difference from B0 is at most 16N δ in ℓ1 for each kernel by (7) and
K = B0 there. Couple each experiment to the same B0 simulation until the first mismatch.
For L steps, including adaptive restarts at either extreme, the transcript distance is at
most 16LN δ by a union bound and the triangle inequality. Reducing δ leaves all estimates
below valid.

6


7

From two ranks to a random contraction

Start K anywhere and let Wt denote the absolute rank difference after t updates. Width
zero persists. After one update the two strings have initial ones only, so at positive times
Wt = 0 is equivalent to membership in C. Write p for the split input with counts (0, m).
For t > j ≥ 1 we have
dP (t) ≥ Pp (Wt > 0) − tη − π(C c ),
dP (t) ≤ sup Px (Wt−j > 0) + cj + tη + π(C c ).

(9)

x

The first bound holds also at t = 1. Indeed the first t updates are coupled to K except
with probability at most tη. Test C c for the lower bound. On C the kernel is B0 under
the ideal dynamics, with stationary law ν and row diameter at most c, proving the second
bound by contraction. Also ∥ν − π∥TV = π(C c ) ≤ N δ < η.
For x, v ∈ [0, 1] set
Gx (v) = v − c(2x − 1)v(1 − v),

k(x, v) = 1 + c(2x − 1)(2v − 1).

The derivative in v is k ≥ 3/4. For 0 < u < 1 let Tu (x) = G−1
x (u). Then, with v = Tu (x),
0 < Tu′ (x) =

2cv(1 − v)
1
≤ ,
k(x, v)
6

|∂x log Tu′ (x)| ≤ 2.

(10)

For the latter bound, logarithmic differentiation gives terms bounded in sum by 2c(2 +
1/6)/(1 − c). The factors v(1 − v) in Tu′ cancel the possible singularities from differentiating
log(v(1 − v)). Use independent uniforms Ul to drive both the discrete and continuous
recursions. Write T (t) = TUt ◦ · · · ◦ TU1 .
Lemma 5. Take any X0 ∈ [0, 1] and let St = − log(T (t) )′ (X0 ). For every starting pair of
ranks i, j and every common sequence of uniforms and coins,
e−3−St |i − j| − 8 ≤ Wt ≤ e3−St |i − j| + 8.

(11)

Proof. At a grid point s/m the difference Fi (s) − Gi/m (s/m) lies in [0, 5/(4m)] by (4).
Thus if a is the raw quantile then |Gi/m (a/m) − u| ≤ 5/(4m), using also the previous
grid point when a > 0. Inverting and correcting the ranks costs at most (5/3 + 1)/m
per coordinate. By contraction the accumulated error stays below 4/m. Finally the log
derivatives of the continuous composition at any two starting points differ by at most
P
2 l≥0 6−l < 3 by (10). Apply the mean value theorem and restore the rank scale.

7


8

The mixing scale

Since Gx has symmetric density k(x, v) as a transition in v, the uniform law is stationary.
Choose X0 uniform independently of all updates and let Xl = TUl (Xl−1 ). Define
k(x, v)
,
Z(x, v) = log
2cv(1 − v)
χ = 2 − log(2c) +

St =

t
X

Z(Xl−1 , Xl ),

l=1

Z 1Z 1

k(x, v) log k(x, v) dv dx.

(12)

0

0

Then ESt = tχ, χ ≥ log 6, and the centered increments have uniformly bounded third
absolute moments, even conditional on the past, for 0 < c ≤ 1/4. This follows from
bounded k, the cancellation of log(2c) and integrability of the cube of the endpoint
logarithms.
Lemma 6. There is an absolute constant C∗ with Var St ≤ C∗ t throughout this parameter
range. For fixed c there is σ 2 > 0 such that
√
(St − tχ)/ t =⇒ N (0, σ 2 ).
Proof. Set h(x) = k(x, v)(Z(x, v) − χ) dv on the unit interval. It is uniformly bounded,
even about 1/2 by joint reflection and has mean zero. The transition operator with kernel
k therefore sends h to zero. Consequently
R

M (x, v) = Z(x, v) − χ + h(v) − h(x)
has conditional mean zero given x. Its successive values are martingale differences with
bounded third moments. Their sum differs from St − tχ by a uniformly bounded term,
R
R
proving the variance bound. Put V (x) = k(x, v)M (x, v)2 dv and σ 2 = V (x) dx. This
variance is positive by the logarithmic singularity of Z as v → 0. The bounded even function
V is mapped to its mean by the same symmetry. Thus the average of V (X0 ), . . . , V (Xt−1 )
tends in mean square to σ 2 , since distinct summands have zero covariance.
For completeness let Ml = M (Xl−1 , Xl ). For fixed b ∈ R, each factor
(
)
√
exp ibMl / t + b2 V (Xl−1 )/(2t)
has conditional expectation 1 + Ob (t−3/2 ) by Taylor expansion. All partial products have
bounded modulus, so successive conditioning shows that the expectation of the product
tends to one. The real compensator converges in mean to exp(b2 σ 2 /2) and is bounded.
Removing it gives the Gaussian characteristic function. The bounded endpoint correction
vanishes on this scale.

8


9

The cutoff profile

Write Φ for the standard normal distribution function. We prove a more precise version of
Theorem 1. Fix c ∈ (0, 1/4] and abbreviate am = log m.
Theorem 7. For any fixed z ∈ R and integer times
√
√
t = am /χ + zσ am /χ3/2 + o( am )
one has dP (t) → Φ(−z). The same limit holds for the distance from the split start. For the
lazy kernel (I + P )/2 or for the continuous semigroup generated by P − I, the corresponding
times are
√ 2
√
am
ρσ + τ 2 χ2 √
+z
t=
am + o( am ),
(13)
3/2
ρχ
(ρχ)
where (ρ, τ 2 ) equals (1/2, 1/4) or (1, 1), respectively.
Proof. By (11), if St < am − 6, then Wt > 0 from the split input. On the other hand, if
Sl ≥ am , then Wl ≤ e3 + 8 < 30 from every input. Lemma 3 gives width zero by time
l + 30. For any j ≥ 1 with t > j + 30, (9) thus gives
∥Ppt − π∥TV ≥ P(St < am − 6) − (t + 1)η,
dP (t) ≤ P(St−j−30 < am ) + cj + (t + 1)η.

(14)

1/4
Take j = ⌈am
⌉. Lemma 6 gives the claimed common limit.
For the other clocks take L independent of the updates, binomial with parameters
t, 1/2 or Poisson of mean t. The upper bound averages by convexity. The lower bound
averages as well because it used the same event C c at every time. Times L ≤ j + 30 have
negligible probability and the expected perturbation
√ error is O((t +√1)η). By conditioning
on L, the normalized centered sum (SL − Lχ)/ L and (L − ρt)/ t converge jointly to
independent normals with variances σ 2 and τ 2 . Indeed the first conditional characteristic
function converges to a constant in probability and is bounded, using any convention at
zero. The same holds with L − j − 30 in the first statistic on the good event. In particular
√
SL centered at ρtχ has limiting variance ρσ 2 + τ 2 χ2 on the t scale. Substituting (13)
into the two probability bounds gives Φ(−z) in both cases. Both time changes preserve
the equality of extreme rows by mixing the same powers, and the fast kernel has bounded
mixing time under either clock by (8).

9


10

How accurate can an estimate be?

Define T (q) = min{t : E(t) ≤ q}. This is read directly from the data. By E(t) ≤ 2d(t)
and (2),
T (1/2) ≤ tmix ≤ T (1/2)⌈log2 (4n)⌉.
(15)
This completes Theorem 1 using Theorem 7. For odd dimensions one can append an
independent fair bit refreshed at every step. This changes neither distance at positive
integer times nor the observation equality. The same order of the ratio holds in continuous
time, since (15) applies with real T by the semigroup law, and to lazy kernels in discrete
time.
For a positive real estimate s and true time t use loss max(s/t, t/s). The geometric
√
mean of the two ends
q of (15) gives loss O( log n). The common observations in Theorem 1
force loss at least tmix (P )/tmix (B) on one of the two chains. Hence the optimal worst loss
√
has order log n. Even a randomized procedure cannot improve the order with success
probability 2/3, since the two required answer intervals would be disjoint. The same
obstruction applies to any prescribed finite number of observed trajectory steps from the
extremes with adaptive restarts, by choosing δ so that the transcript distance on page 6 is
less than 1/3.
Theorem 8. Let qn → 0 with log(1/qn ) = o(log n) and qn > 0. Among monotone reversible
chains on the cube, for each fixed 0 < ε < 1,
sup tmix (ε) ∼
E(1)≤qn

log n
.
log(1/qn )

The lower examples have a partner mixing in one step at this tolerance with identical data.
Proof. The upper bound is ⌈log(n/ε)/ log(1/qn )⌉ by (2). Choose m = ⌊n/2⌋ and c = qn
for large n. Then E(1) ≤ qn and χ = log(1/qn ) + O(1) by (12). At t = ⌊(1 − b) log m/χ⌋
for any fixed 0 < b < 1, Chebyshev’s inequality and Lemma 6 imply P(St < log m − 6) → 1.
Use the lower bound of (14) and then let b decrease to zero. Equation (8) proves the
assertion for the partner.
A sharp integer transition. For fixed a > 0 with 1/a nonintegral and qn = n−a , the
supremum in Theorem 8 with this new constraint is exactly l = ⌈1/a⌉ for large n. Indeed
nqnl → 0. With c = qn the same lower proof at time l − 1 works since log m − (l − 1)χ → ∞
with bounded variance. For bounded times the lower line for the split input follows directly
from (11) and (9), without the upper bound in (14). For l = 1 use d(0) ≥ 1 − 2−n .
The leading constant in Theorem 8 pertains to vanishing qn . The optimal coefficient
for a prescribed fixed q is a separate question.

10


11

A finite separation

Take c = 1/4. The split start can be far from equilibrium even when both endpoint
experiments indicate rapid convergence. Here is a direct count. With denominator
M = 4m2 (m + 1) write
(

)

Ai (k) = k 4m2 + (m − 2i)(m + 1 − k) ,

0 ≤ k ≤ m + 1.

This is M times the mass of the first k ranks in (3). Given i ≤ j, survival for one step
requires b ≥ a + 3, so the number of surviving tickets is
H(i, j) =

m−3
X[

]

Ai (a + 1) − max{Ai (a), Aj (a + 3)} .
+

a=0

For two steps from p use the overlap
[

]

Lab = min{A0 (a + 1), Am (b + 1)} − max{A0 (a), Am (b)} .
+

Each interval of length Lab with b ≥ a + 3 moves to (a + 1, b − 1). Therefore
Pp (W2 > 0) = M −2

X

Lab H(a + 1, b − 1).

(16)

b≥a+3

survival
0

1

2

3

4

5

6

7

8
agreement

Filled points are raw ranks. Rings show the corrected pair.

m

Pp (W1 > 0)

32
685/1056
255 41877/43520
1024 103983/104960

Pp (W2 > 0)
0
9860630389/36222566400
1395531143587/1804960006144

By (9), even subtracting (2t + 1)/m4 at m = 1024 leaves more than 99/100 and 77/100 at
the two times. The partner has distance at most 1/8 after one update. These are distances
for all 2048 spins jointly.
Exact mixing times. For input width d > 0, put u = d(m + 1)2 /(6m2 ). The proof of
Lemma 3 gives b − a ≤ ⌈u⌉ for ordered inputs. Hence the next width is at most (⌈u⌉ − 2)+ .
At m = 32 the bound falls from 32 to 4, and at m = 255 it falls from 255 to 41 to 5. In
both cases the next u is at most one. That last update has law B0 since raw ranks differ
by at most one. Thus dP (t) ≤ 1/8 + (t + 1)η < 1/4 at t = 2, 3 respectively. The table and
(9) give dP (t − 1) > 1/4.

11


12

Verification and limits

The asymptotic arguments require no numerical estimates. The additional checks have
three roles.
1. The integer verifier counts the overlap of successive quantile intervals by consuming
their shorter remaining length. A separate computation in the tests uses (16). It
suffices to search b ≤ a + 1 + ⌊m/3⌋ there by the cumulative difference estimate in
Lemma 3. The counts concern ideal width survival. Equation (9) is needed to turn
them into bounds on mixing.
2. Direct rational checks cover the one step construction on four through six bits. For
the pair we check the full cube at m = 4, including all detailed balance identities,
the common eigenfunction and the residual random map decomposition. This small
size exercises the formulas but need not separate the chains. Two further checks use
just the product of sorted strings at m = 8, 10, recomputing the weights on that
space. They test the correction with nonzero deviations from the reference kernel.
3. The Lean module proves the height comparison for signed integer masses under
additivity and upset bounds. It proves propagation of affine densities at every time
from balance, mass and moment hypotheses. It checks the symmetric correction
algebra, the deterministic rank correction and the three survival fractions at time
one. It checks the final numerical margins by cross multiplication. The two step
numerator is computed externally. Construction of the random maps, error bounds,
probability arguments and asymptotic results are manuscript proofs.
All the slow examples rely on global transitions. Their equilibrium weights may be very
uneven. The obstruction uses the difficulty of detecting an atypical initial condition when
the starting states are prescribed. It leaves room for other diagnostics using local structure
or a different choice of inputs.

References
[1] American Institute of Mathematics. Markov chain mixing times, Spin systems, Problem
1.6, Diagnostics. San Jose workshop, June 2016.
[2] J. T. Cox, Y. Peres and J. E. Steif. Cutoff for the noisy voter model. Annals of Applied
Probability 26 (2016), 917 to 932.
[3] Anonymous. Extremes do not always maximise. Evidence Press, version 0.2.0, 2026.
Unrefereed candidate.
[4] T. Kamihigashi and J. Stachurski. A unified stability theory for classical and monotone
Markov chains. Manuscript of 22 November 2018, Section 5.5.

12
