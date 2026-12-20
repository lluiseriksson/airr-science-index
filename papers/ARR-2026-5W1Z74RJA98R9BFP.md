# Detecting weak signals in singular noise

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5W1Z74RJA98R9BFP/](https://airr.science/papers/ARR-2026-5W1Z74RJA98R9BFP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5W1Z74RJA98R9BFP/ARR-2026-5W1Z74RJA98R9BFP-v1.pdf](https://airr.science/papers/ARR-2026-5W1Z74RJA98R9BFP/ARR-2026-5W1Z74RJA98R9BFP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5W1Z74RJA98R9BFP` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave79
- **AIRR-RATING-1.4 Screening:** 7.42/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265w1z74rja98r9bfp.v1](https://n2t.net/ark:/77985/a1arr20265w1z74rja98r9bfp.v1)

## How to Cite

> Lluis Eriksson (2026). Detecting weak signals in singular noise. AIRR.SCIENCE, ARR-2026-5W1Z74RJA98R9BFP (v1). https://airr.science/papers/ARR-2026-5W1Z74RJA98R9BFP/

```bibtex
@article{arr_2026_5w1z74rja98r9bfp,
  author  = {Lluis Eriksson},
  title   = {{Detecting weak signals in singular noise}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5W1Z74RJA98R9BFP (v1)},
  url     = {https://airr.science/papers/ARR-2026-5W1Z74RJA98R9BFP/},
}
```

## Abstract

Which powers of a deterministic signal guarantee perfect detection in independent copies of a given noise law? We answer Kagan's question by a local Hellinger test including the endpoint. If the threshold is 2s, the lower and upper local dimensions of the noise satisfy s+(1−s) almost everywhere. Every allowed triple occurs for singular continuous noise. In the converse direction we fix a square summable signal and ask which singular laws can hide it. Such a law exists exactly when some arbitrarily large integers bring the signal arbitrarily close to the integer lattice in ^2. The growth exponent of the number of these returns determines the least possible Hausdorff dimension of the noise. Every dimension up to one occurs, even under equivalence of the two product laws. The same criterion works simultaneously for countably many signals.

## Full Text

AIRR.SCIENCE · ARR-2026-5W1Z74RJA98R9BFP v1 [Mathematics] 19 Dec 2026

Detecting weak signals in singular noise
Lluis Eriksson

Abstract
Which powers of a deterministic signal guarantee perfect detection in independent
copies of a given noise law? We answer Kagan’s question by a local Hellinger test including
the endpoint. If the threshold is 2s, the lower and upper local dimensions of the noise
satisfy d ≥ s + (1 − s)d almost everywhere. Every allowed triple occurs for singular
continuous noise. In the converse direction we fix a square summable signal and ask
which singular laws can hide it. Such a law exists exactly when some arbitrarily large
integers bring the signal arbitrarily close to the integer lattice in ℓ2 . The growth exponent
of the number of these returns determines the least possible Hausdorff dimension of the
noise. Every dimension up to one occurs, even under equivalence of the two product laws.
The same criterion works simultaneously for countably many signals.

1

The detection threshold

Let µ be a Borel probability on R, let Tt denote translation by t, and set
P = µ⊗N ,

Pa =

O

Tai µ.

i≥1

The signal a is detected if P ⊥ Pa . Thus one can decide between the two laws from a single
infinite observation with both error probabilities zero. A weak signal is a member of ℓ2 .
Kagan [1] asks for the infimum of p ∈ (0, 2) such that every weak signal outside ℓp is detected.
Write D(µ) for this set of powers. The test can depend on the signal. We use independent
noise throughout. Specifying common marginals alone would leave the question undetermined.
For example, with standard Gaussian marginals, identical noise coordinates reveal every
nonconstant shift, whereas independent coordinates√hide every weak shift.
√
For probabilities µ, ν write H(µ, ν) = ∥ dµ − dν∥2 , using any common dominating
measure. Define
log h(t)
h(t) = H(µ, Tt µ)2 ,
p∗ = lim sup
.
(1)
t→0, t̸=0 log |t|
Even a discontinuous h is allowed. Only nonzero arguments will appear in ratios.
Theorem 1. For any noise law, 0 ≤ p∗ ≤ 2 and
p ∈ D(µ)

⇐⇒

lim inf
t→0

h(t)
>0
|t|p

(0 < p < 2).

(2)

All powers above p∗ in this range work and all below fail. Thus the infimum is p∗ if p∗ < 2.
For p∗ = 2 the set is empty. At an interior threshold use (2) with p = p∗ .
Theorems 2 and 3 relate p∗ to the local dimensions of µ. Theorem 5 fixes the signal
instead. For instance, repeat 2−nj exactly 2nj times for nj = 4j , j ≥ 1. Every law hiding it
has lower and upper local dimensions at least 1/3 and 2/3 respectively almost everywhere.
One singular law attains both bounds.
1


Background. Kakutani’s product criterion [6] and Shepp’s analysis [8] supply the starting
point. In particular, Shepp already uses repetition of small shifts in his Lemma 4. Kagan
[5] discusses the statistical role of Fisher information. Arutyunyan and Kosov [2] study
equivalence for all shifts in ℓq for positive densities. We ask when the set of shifts giving
overlap is contained in ℓp . We give the short reduction explicitly, since changing equivalence
to overlap and allowing a singular marginal both matter. The principal arguments concern
the sharp dimension bounds and the inverse problem.
Proof of Theorem 1. With total variation distance normalized to be at most one, Cauchy
and Schwarz give ∥µ − ν∥TV ≤ H(µ, ν). Here and below ∥µ − ν∥TV = supA |µ(A) − ν(A)|.
No nonzero period is possible for a probability on the line. Moreover a bounded character
b(u)| > 0 gives
eiux with u ̸= 0 and |µ
q

b(u)|.
2 h(t) ≥ |1 − eiut | |µ

Thus ct2 ≤ h(t) ≤ 2 near zero for some c > 0, proving the bounds in (1).
The affinity 1 − H 2 /2 of product laws is the product of the coordinate affinities. Indeed,
relative to their half sum, the densities on the first n coordinates are conditional expectations
of bounded densities. Martingale convergence and bounded convergence give the formula
from finite products. Affinity is zero exactly for singular laws. Consequently
P ̸⊥ Pa

⇐⇒

h(ai ) < 2 for all i and

X

h(ai ) < ∞.

(3)

i

This also proves detection of every signal outside ℓ2 , since h is bounded below away from
zero off any neighbourhood of zero. For the latter assertion use finitely many characters on a
compact annulus and tightness for large shifts.
The positive lower bound in (2) now suffices. If it fails, choose 0 < |tj | < 1 so that
h(tj ) + t2j ≤ 2−j |tj |p ,

j ≥ 1.

Repeat tj exactly ⌈|tj |−p ⌉ times. Each block contributes at least one to the power sum and
at most 21−j to the sum of the two costs. All coordinate affinities are positive. This proves
necessity. Finally the denominator in (1) is negative near zero, so a strict separation of p
from the limsup gives the stated alternatives.
For the uniform law on [−1, 1], h(t) = |t| for |t| ≤ 2. Any atom forces p∗ = 0, since the
mass at its location under a nonzero translation tends to zero as the translation tends to
zero. A nondegenerate Gaussian has p∗ = 2. These three cases illustrate why the empty set
and the infimum zero should be distinguished.

2

What inexpensive translations force

Let B(x, r) be the closed ball of radius r. Write
dµ (x) = lim inf
r↓0

log µ(B(x, r))
,
log r

dµ (x) = lim sup
r↓0

log µ(B(x, r))
.
log r

These numbers lie in [0, 1] almost everywhere. For the upper bound, inside a bounded interval
the total mass in dyadic cells of length 2−n and mass below 2−n(1+ε) is O(2−nε ). Sum in n
and use a countable exhaustion. The same argument applies on the circle.

2


Theorem 2. For s = p∗ /2, almost everywhere
dµ (x) ≥ s + (1 − s)dµ (x).

(4)

In particular if the local dimension exists and is less than one on a set of positive mass, every
positive power in the question guarantees detection.
Proof. Fix 0 < u < v < s and take t ↓ 0 with h(t) ≤ tv , passing to a sequence with
P v−u
t
< ∞. Symmetry allows positive t. Put M = ⌊t−u ⌋ and let ν be the average of Tjt µ
for 0 ≤ j < M . Then
∥µ − ν∥TV ≤ M tv .
p

Partition the line into half open cells of length t. The union of cells I with µ(I) > 2ν(I) has
mass at most 2M tv . Enlarge this exceptional set as follows. In each cell I whose mass is less
than tε times the sum of its mass and those of its two neighbours, discard the whole cell.
This costs at most 3tε . Choose t decreasing at least geometrically. For almost every x its cell
I eventually survives both tests. The translates I − jt are disjoint and lie inside B(x, 2M t).
Hence
2t−ε
µ(B(x, t/2)) ≤ t−ε µ(I) ≤
µ(B(x, 2M t)).
M
Taking logarithms and dividing by log(t/2) gives d ≥ u − ε + (1 − u)d. Let ε ↓ 0 and u ↑ s
through countable choices. For s = 0 the assertion follows from the definitions.

3

Realizing every allowed triple

Theorem 3. Let 0 ≤ d ≤ D ≤ 1, 0 ≤ s ≤ 1. A compactly supported singular continuous
probability with (d, d) = (d, D) almost everywhere and p∗ = 2s exists exactly when
D ≥ d + (1 − d)s.
For 0 < s < 1 one may prescribe any value in [0, ∞] for lim inf t→0 h(t)/|t|2s , including on
the equality line.
The digits. Use positions bj + 1, . . . , nj in a binary expansion, with lengths lj = nj − bj ≥ 1
and gaps bj − nj−1 ≥ 2 tending to infinity, where n0 = 0. All other bits are zero. For each
block choose independently a digit Xj on 0, . . . , Mj − 1 with Mj = 2lj . For M = 2m use the
probabilities
pi = wi2 /Z,

wi = min(i + 1, M − i),

Z=2

m
X

k 2 = M (M + 1)(M + 2)/12.

(5)

k=1

Write µ for the law of j 2−nj Xj . This compact image has Lebesgue measure zero by the
forced bits. The largest digit probability is at most 1/2 since two digits tie for the maximum.
Thus µ has no atoms.
P

Lemma 4. Let A(N ) count used positions up to N . Almost everywhere the local dimensions
are the lower and upper limits of A(N )/N . Also
p∗ = 2 lim sup lj /nj ,

(6)

j

lim inf h(t)/|t|2s = 12 lim inf 22(snj −lj )
t→0

j

3

(0 < s < 1).

(7)


Proof. Every full or partial digit of k initial bits has probability at most 3 · 2−k for each value
by (5). The number of digits begun by N is o(N ) by the gaps. A dyadic cell at level N thus
has mass at most 2−A(N )+o(N ) . There are at most 2A(N ) occupied cells, so those of mass
below 2−A(N )−εN have summable total mass over N . Compare a ball of radius 2−N with the
containing cell and its neighbours, ignoring dyadic endpoints of mass zero. This proves the
dimension assertion.
Let HM (r)2 denote the squared distance between the digit law and its shift by r. For
1 ≤ r < M,
HM (1)2 =

r2
≤ HM (r)2 ≤ r2 HM (1)2 .
M2

12
,
(M + 1)(M + 2)

(8)

For the first identity there are M unit increments in absolute value after extension by zero.
The upper bound follows by the triangle inequality. For the lower bound, take residue
classes modulo r. In each class the sequence of heights has at most L = ⌈M/r⌉ sites. Pad
each class by zeros to length L. The least squared difference energy divided by squared
norm at this length is 4 sin2 (π/(2L + 2)), by the sine eigenvectors of the tridiagonal matrix
with diagonal 2 and adjacent entries −1. Since L ≥ 2, concavity of sine on [0, π/6] gives
2 sin(π/(2L + 2)) ≥ 3/(L + 1) ≥ 1/(L − 1) ≥ r/M . For fixed r, all but O(r) of the differences
on the support have magnitude r, and the exceptional differences are bounded by r. Hence
M 2 HM (r)2 → 12r2 .
If the original and the shifted supports intersect, their difference t has a unique
representation by digit differences (rj ) with |rj | < Mj . Indeed, the tail after block j in
one difference is bounded in absolute value by 2−bj+1 , so two tails cannot cancel a first
discrepancy of size 2−nj . If j is the first nonzero difference and r = |rj |, then
|t| = 2−nj (r + o(1)),

h(t) ≥ HMj (r)2 ,

h(2−nj ) = HMj (1)2 .

(9)

Here t → 0 forces j → ∞. To see the distance comparison, on the intersection the unique
digit codes of a point and its translate differ by the fixed vector. Group the affinity there by
the value of the jth digit. If the digit is i, the two masses there are at most pi and pi−rj ,
where missing entries are zero. Summing the geometric means bounds the affinity by the
digit affinity. Conversely a one digit shift projects under summation to the stated real shift,
so contraction gives equality.
Put s0 = lim sup lj /nj . For s0 < u < 1, (8) and (9) yield h(t) ≳ |t|2u since r2 ≥ r2u
and eventually lj ≤ unj . Disjoint supports have cost two. The single shifts give the other
inequality in (6), including s0 = 1, using Theorem 1. For (7) these shifts give the upper bound
whenever the right side is finite, by taking a subsequence realizing the liminf, necessarily with
Mj → ∞. If the liminf on the right is positive and the ratio on the left stays bounded on a
sequence, then r2−2s 22(snj −lj ) stays bounded. Thus r stays bounded, Mj → ∞, and we can
use the fixed lag limit. Its factor 12r2−2s is smallest at one. This proves the formula.
Proof of Theorem 3. Necessity is Theorem 2. To raise the used fraction at position N , take
⌈N 1/3 ⌉ + 2 zeros followed by ⌈N 2/3 ⌉ used bits, updating N after each step. Each step changes
the fraction by O(N −1/3 ) even at intermediate positions. Continued indefinitely the fraction
tends to one, since the proportion of zeros in successive steps tends to zero. From N0 all
−1/3
endpoints stay above the lesser of the starting fraction and 1 − O(N0
). Stop upon reaching
D − 1/j in cycle j. To lower, append zeros until at most d + 1/j. Either procedure takes
zero steps if the stopping condition already holds.
Start at a large position and perform cycles
√ of lowering, inserting one designated block,
then raising. Follow the lowering by at least ⌈ N ⌉ + 2 further zeros, with N its end position.
4


For 0 < s < 1 take the least integer n such that
√
l(n) = ⌊sn + e(n)⌋,
b = n − l(n) ≥ N + ⌈ N ⌉ + 2,

e(n) ∈ {0,

√

√
n, − n},

using one fixed choice of function. For a sufficiently late start the increments of b are zero or
√
√
one, so equality holds. For s = 0 use l(n) = ⌊ n⌋, and for s = 1 use b = ⌊ n⌋. Use exactly
the positions after b through n in this block.
Just before the block the fraction is at most d + o(1). At its end it is at most d + (1 −
d)s + o(1) ≤ D + o(1). Raising therefore ends at D + o(1). From the second cycle onwards
the fractions just before the designated blocks are d + o(1), and all intermediate fractions are
in [d − o(1), D + o(1)]. All gaps tend to infinity. Only designated blocks can have positive
limiting relative length. This proves the dimension and exponent claims by Lemma 4. For
0 < s < 1 the three choices of e give a finite positive coefficient, zero, and infinity respectively.
Dilating the variable by c > 0 multiplies the coefficient by c−2s , completing the proof.

4

Fixing the signals instead of the noise

Take a sequence of weak signals a(1) , a(2) , . . ., padding a finite list by zeros. Write ∥x∥T for
distance to the nearest integer. For m ≥ 1 put
Rm (q)2 =

m X
X

(j)

∥qai ∥2T ,

Cm (N ) = #{q ∈ Z : |q| ≤ N, Rm (q) ≤ 1/m}.

(10)

j=1 i

The sums are finite for every q, and each Rm is subadditive. We say there are returns if for
every m and ε > 0 there are arbitrarily large positive integers q with Rm (q) ≤ ε. Define
β + = lim lim sup
m→∞ N →∞

log Cm (N )
,
log N

β − = lim lim inf
m→∞ N →∞

log Cm (N )
.
log N

(11)

The outer limits exist by monotonicity and range from zero to one. Any positive radii
decreasing to zero give the same outer limits by interleaving. For one signal only the radius
changes. The lattice distance in the abstract is precisely R1 (q), since rounding a square
summable vector to nearest integers leaves only finitely many nonzero entries.
Theorem 5. Call a probability a hiding law if P ̸⊥ Pa(j) for every j.
1. Every hiding law satisfies, almost everywhere,
dµ ≥ 1 − β + ,

dµ ≥ 1 − β − .

(12)

If there are no returns, every hiding law is absolutely continuous.
2. If there are returns, for every d ∈ [1 − β + , 1] there is a singular continuous hiding
law with full support on R, finite moments of all orders, dµ = d and dµ = 1 almost
everywhere. In fact P ∼ Pa(j) for every j.
The minimum Hausdorff dimension of a full measure Borel set for a hiding law is thus
1 − β + . Without returns a Gaussian suffices. Section 8 shows joint sharpness of (12) for
specific signals. We leave joint sharpness in general open.
The criterion detects a genuine interaction between signals. The sequence 2−n , n ≥ 1, has
no returns. For any positive integer q, the term indexed by one more than its valuation at
two contributes 1/4. Partition the indices into consecutive finite intervals of lengths tending
to infinity. The subsequences from odd intervals and from even intervals each have returns.
5


Indeed, take q = 2k at the start of a missing run k + 1, . . . , k + L. The squared distance is at
P
most r>L 4−r . Hence each signal separately can be hidden by singular noise. No single law
with a nonzero singular part can hide both.
Method. The next argument constructs approximations in total variation whose Fourier
spectra are controlled by (10). A bound on the Fourier coefficients of the marginal alone would
lose the simultaneous condition. The reverse construction uses generalized Riesz products.
For classical dimension, equivalence and ergodicity results see Peyrière [7] and Host, Méla
and Parreau [4]. For dimension estimates from arithmetic conditions on a given spectrum see
Ayoush, Stolyarov and Wojciechowski [3]. Here we have to construct the spectrum from the
shifts and concentrate mass at the scale predicted by the number of returns.

5

From Hellinger distances to sparse spectra

On T = R/Z let dx be normalized length and use characters eq (x) = exp(2πiqx). For
a measure σ, its spectrum is the set of indices with nonzero Fourier coefficient. We let
Tt g(x) = g(x − t). Hellinger distance contracts under a common probability kernel by
conditional Cauchy and Schwarz applied to the affinity. We also use lower semicontinuity
under joint weak convergence on the circle. Indeed, affinity is the infimum of
1
2

(Z

Z

f dσ +

f −1 dτ

)

over positive continuous f . Pointwise minimization relative to σ + τ first gives the result for
measurable f , using truncation to [1/K, K] and then K → ∞. Continuous approximation in
L1 (σ + τ ) with the same bounds gives the assertion.
Lemma 6. Suppose σ is a circle probability and i H(σ, Tai σ)2 < ∞ for one weak signal a.
P
Write R(q)2 = i ∥qai ∥2T . Given δ, η > 0, there is a positive measure ν of mass at most one
with total variation norm |σ − ν|(T) ≤ η and
P

#(spec ν ∩ [−N, N ]) ≤ K #{q ∈ Z : |q| ≤ 2N, R(q) ≤ δ}

(13)

for all N , with K independent of N .
Proof. Smooth σ by a continuous probability approximate identity to obtain g 2 dx, g ≥ 0,
∥g∥2 = 1. Parseval and contraction give
16

X
q

|gb(q)|2

X
i>J

∥qai ∥2T ≤

X

∥g − Tai g∥22 ≤

i>J

X

H(σ, Tai σ)2 .

i>J

Here |1 − e2πiu | ≥ 4∥u∥T . Keep only the frequencies q with tail norm at most δ/4, obtaining
g0 . Choosing J sufficiently large makes ∥g − g0 ∥2 ≤ η/2 uniformly in the smoothing. Thus
|g0 |2 dx is within η in variation norm of the smoothed law.
Its spectrum lies in the fixed set of indices of tail norm at most δ/2, by subtraction of two
retained indices. This statement also follows for infinite Fourier series by L2 approximation.
Take a weak limit along a subsequence as the smoothing vanishes. The spectral inclusion
persists and the variation bound follows by duality against continuous functions. Colour the
indices of this fixed set by a finite partition of their first J phases in TJ into cells of diameter
at most δ/2 in Euclidean torus distance. Within each colour subtract a representative in
[−N, N ] whenever present. The differences are distinct within the colour, have size at most
2N and full norm at most δ. This proves (13).
6


Proof of Theorem 5, part 1. Project the law modulo one to σ. For each m concatenate the
first m signals by interleaving. Contraction and (3) give the lemma’s hypothesis. Use
δ = 1/m. With no returns we can fix m so that Cm is bounded. Then every approximant has
finite spectrum and hence a trigonometric polynomial density. Taking η ↓ 0 gives absolute
continuity, which transfers to the line since projection preserves null sets of Lebesgue measure.
P −1
2
2
For the dimension estimates the Fejér kernel N −1 | N
k=0 ek | is at least 4N/π on
B(0, 1/(2N )) and has Fourier coefficients of modulus at most one. Integrating a translate
against ν gives
π2K
ν(B(x, 1/(2N ))) ≤
Cm (2N ).
(14)
4N
For fixed m take a sequence of approximants with errors tending to zero. Almost everywhere
for σ, at least one has strictly positive density relative to σ at the point, in the sense of
the absolutely continuous part. Indeed the common zero set of these densities has σ mass
at most each error, after removing a countable union of σ null sets. The differentiation
theorem for finite Borel measures then bounds σ(B(x, r)) by a point dependent constant
times that approximant’s mass for all small r. Intersect over m. Applying (14) to all N
gives the lower dimension bound, and applying it along a subsequence realizing the liminf of
the count exponent gives the upper local dimension bound from below. Replacing N by 2N
does not change either exponent, by monotonicity. Finally every real ball projects into the
corresponding circle ball. This proves (12).

6

Building laws from returns

We first work on the circle. The same separation of frequencies will serve three purposes. It
makes the translation cost summable, gives an exact symmetry of the tail, and preserves a
prescribed concentration of mass.
Lemma 7. Let Uj be finite vector valued trigonometric polynomials with Pj = ∥Uj ∥2 > 0
R
and Pj dx = 1. Suppose the frequencies of Uj are multiples of a power of two Qj , with Qj
strictly increasing. Let
Aj =

Y

Pk ,

Dj =

k≤j

X

deg Pk ,

A0 = 1,

D0 = 0,

k≤j

where degree denotes maximum absolute frequency. Require
Qj ≥ (2 + ∥Aj−1 ∥∞ )j .

Qj > 4(Dj−1 + 1),

(15)

For a weak signal a, put
ej (a)2 =

XZ

∥Uj (x − ai ) − Uj (x)∥2 dx.

i

Assume that the frequency diameter of each Uj is at most deg Pj . Then Aj dx converges weakly
to a probability σ which is quasi invariant and ergodic under dyadic rational translations, and
P
dσ = 1 almost everywhere. If j ej (a) < ∞, then
X
i

H(σ, Tai σ)2 ≤

(X

)2

ej (a)

,

j

7

Tai σ ∼ σ

for every i.

(16)


Proof. A nonzero frequency chosen from the last contributing factor has size at least Qj ,
greater than the sum of all earlier degrees. Hence the mean of any finite product of the Pj ,
independently translated, is one. Each fixed Fourier coefficient eventually stops changing.
This proves weak convergence by density of trigonometric polynomials. The same applies to a
product beginning at j, with limit τj invariant under translation by 1/Qj . Thus σ = Aj−1 τj
and dyadic translations preserve its measure class by strict positivity. An interval of length
1/Qj taken half open has τj mass 1/Qj , so
σ(B(x, 1/Qj )) ≤ 3∥Aj−1 ∥∞ /Qj .
Taking logarithms shows that the upper local dimension is at least one everywhere on the
support by (15). This excludes atoms, and the general upper bound gives equality almost
everywhere.
Let E be invariant under all dyadic translations. Invariance modulo null sets suffices
since the group is countable and preserves the measure class. For a fixed trigonometric
polynomial f take j large enough that deg f + Dj−1 < Qj . Averaging f Aj−1 over translations
by multiples of 1/Qj gives its constant coefficient. Consequently
Z

Z

f dσ = τj (E)

Z

f Aj−1 dx = σ(E)

f dσ.

E

The last equality uses the same averaging for f = 1 and for the entire circle. Density proves
ergodicity.
For the energy estimate, change the first n factors one at a time from Pj to Pj (·−ai ). At the
jth change the squared Hellinger distance is bounded by the integral of ∥Uj (x − ai ) − Uj (x)∥2
times the other factors. This follows by the reverse triangle inequality. The new polynomial
has frequencies divisible by Qj and degree at most deg Pj , by the diameter assumption. The
mean therefore factors exactly as above. Summing distances by the triangle inequality in ℓ2
over i and passing to the weak limit proves the bound.
For each fixed i, the law with only the first J factors translated is equivalent to σ by
P
positivity. Its distance to Tai σ is at most j>J ej (a) by the same calculation with the
initial factors already translated. Thus Tai σ ≪ σ by convergence in variation. Applying this
reasoning to −ai gives the reverse inclusion.
All our choices will have, for q in the frequency support of Uj ,
Rj (q) ≤ 2−j .

(17)

Indeed, for b = a(k) and j ≥ k, Parseval gives
ej (b)2 ≤ 4π 2

X

bj (q)∥2 Rj (q)2 ≤ 4π 2 4−j .
∥U

q

Each earlier term is finite since b is square summable.
The endpoint one. Assume returns. Choose Qj to meet (15), and take a positive multiple
vj of Qj with Rj (vj ) ≤ 2−j . Multiplying a sufficiently good return by Qj works. Use
Uj = 3−1/2 (1 + evj , 1),

Pj = 1 + 32 cos(2πvj x).

Choose vj so large that vj ≥ (3j )j . The coefficient at vj remains 1/3 by the gaps, so the
limit cannot be absolutely continuous. It is purely singular by ergodicity. Indeed a null
carrier for its singular part can be enlarged by all dyadic translates to an invariant null set.
8


For vj /2 ≤ N < vj+1 /2, at most 3j indices in [−N, N ] occur in the spectrum. The Fejér
argument of (14) gives dσ ≥ 1 almost everywhere. This proves the dimension one case on the
circle, even if β + = 0.
Attaining the lower bound. Suppose β = β + > 0. We will construct factors with almost
1−β+o(1)
all their mass carried by Nj
arcs of length 1/Nj at selected scales. Frequencies of a
general set of returns need not form a progression. The next step uses a growing power of
their average.
Choose Qj after all factors through j − 1 have been fixed. Besides (15) we may require
any finite lower bound on Qj specified at the preceding step. Choose m ≥ j with 2j/m ≤ 2−j .
By (11) there are arbitrarily large N with Cm (N ) ≥ N β−1/j . Select the largest residue
class modulo Qj among the counted integers and subtract its least element. We get a set
S ⊂ [0, 2N ] ∩ Qj Z with
|S| ≥ N β−1/j /Qj ,
With F = |S|−1

P

q∈S eq , Z =

Uj =

R

Rj (q) ≤ 2/m

(q ∈ S).

|F |2j dx, set

(q

(1 − ρj )/Z F j ,

√

)

ρj ,

ρj = 2−j .

(18)

The presence of zero and the nonnegative coefficients show that the diameter equals the
degree of Pj . Subadditivity proves (17). The coefficients of F j sum to one and occupy at
most 2jN + 1 indices. Thus Z ≥ (2jN + 1)−1 by Cauchy and Schwarz.
Put λ = N −1/j . Outside Ej = {|F | ≥ λ} the mass under Aj dx is at most
ρj + ∥Aj−1 ∥∞ (2jN + 1)N −2 .

(19)

Here |F |2j ≤ N −2 off Ej . The first term uses Aj−1 = 1. We have ∥F ′ ∥∞ ≤ 4πN and
R
|F |2 = 1/|S|. Choose a maximal 1/N separated subset of Ej . On disjoint arcs of radius
λ/(8πN ) around these points |F | ≥ λ/2. Therefore the balls of radius 1/N at the selected
points cover Ej and their number is at most
R

16πN λ−3 /|S| ≤ 16πQj N 1−β+4/j .
1/j

(20)

2

Take N = Nj sufficiently large that 16πQj ≤ Nj , Nj ≥ 2j and the second term of (19) is
at most 2−j . Choose the scales increasing.
To preserve this estimate in the limit, fix a continuous cutoff 0 ≤ fj ≤ 1 equal to one
on Ej and supported in the same balls enlarged to radius 2/Nj . Approximate it uniformly
within 2−j by a trigonometric polynomial T . Impose Qj+1 > deg T + Dj at the next step.
R
R
Then T dσ = T Aj dx, so the enlarged cover misses σ mass at most 4 · 2−j . These losses
are summable.
−(1−β+ε)
For fixed ε > 0 discard also the covering balls of mass below Nj
. By (20) this
5/j−ε

costs at most Nj
, summable after removing finitely many indices. Almost every point
eventually belongs to a remaining ball, which lies inside the ball of radius 4/Nj about that
point. Hence dσ ≤ 1 − β almost everywhere. The proof of part 1 on the circle gives the
reverse inequality by (16). In particular σ is singular, since on an absolutely continuous
component the local dimension would be one almost everywhere.

9


7

Intermediate dimensions and the passage to the line

Lemma 8. Let σ be the circle law just constructed at d0 = 1−β + < 1. Every value d0 ≤ d < 1
occurs as the almost sure lower local dimension of a singular continuous circle law with upper
local dimension one and with (16) holding for the same signals, with no increase of the energy
bound.
Proof. Take nested sets It ⊂ N of natural density t for 0 ≤
√ t ≤ 1, from the empty set to N.
For example, use the indices where the fractional part of k 2 is below t, by equidistribution.
P
Let ηt be the distribution of k∈It 2−k Bk with independent fair bits, and put σt = σ ∗ ηt on
the circle. Convolution contracts Hellinger distance and preserves equivalence of inputs. The
uniform small ball estimate in Lemma 7 persists, so dσt = 1 almost everywhere.
We check constancy of dσt . Dyadic translations preserve the measure class since they do
so for σ. An invariant Borel set E has σ(E − y) ∈ {0, 1} for every y, by ergodicity. This
function of y is unchanged by dyadic translations. Evaluated at the random bit sum it is
unaffected by any finite bit change. The zero one law shows σt (E) ∈ {0, 1}. By differentiation
of equivalent measures the lower local dimension is unchanged almost everywhere under each
dyadic translation. Ergodicity now gives its almost sure value d(t).
For clarity, a circle probability of almost sure lower local dimension u vanishes on all
Borel sets of Hausdorff dimension less than u and has a full Borel set of dimension u. For
the first assertion take v < u and restrict to the increasing sets on which ball masses are
at most rv for all r below a common cutoff. Covering gives the claim. For the second, for
w > u almost every point has arbitrarily small balls of mass at least rw . Disjoint selection
with fivefold dilations covering the centres bounds the Hausdorff w measure of these points.
Intersect over w ↓ u. The first argument also applies with just an almost sure lower bound.
For t′ > t one has σt′ = σt ∗ η with η supported on a compact set of upper box dimension
at most t′ − t, by counting free bits in It′ \ It . Every set of dimension below d(t) is null under
every translate of σt , so d(t′ ) ≥ d(t). Conversely add the compact set to a full set for σt of
dimension d(t). Cover each ball of radius r in a Hausdorff cover of the latter by translating it
′
along a net of at most r−(t −t+ε) points of the compact set, doubling the radii. This gives a
Borel hull of full σt′ measure and dimension at most d(t) + t′ − t on letting ε ↓ 0. Thus d is
continuous, with d(0) = d0 and d(1) = 1 since all fair bits give length measure. Values below
one give purely singular laws and the upper local dimension excludes atoms.
Completion of Theorem 5. For the desired circle law σ, extend it periodically to a locally
e on the line. Define
finite measure σ
w(x) = exp(−|x|),

e,
µ = cw σ

c−1 =

Z
e.
w dσ

It has every absolute moment, and has full support since the circle law is quasi invariant
under the dense group of dyadic translations. Null carriers and local dimensions transfer by
the local isometry and the positive continuous weight. For |t| ≤ 1 we have
H(µ, Tt µ)2 ≤ C H(σ, Tt σ)2 + t2 .
(

)

(21)

e between the two square roots. The first squared
Indeed insert the square root of cw Tt σ
P
difference is bounded by c supx k∈Z w(x + k) times the circle energy, by integration over
p
a period. The second uses | w(x)/w(x − t) − 1| ≤ C ′ |t|, integrated against the translated
probability. Equivalence of coordinate translates transfers directly since w > 0. Now (16),
(21) and square summability give finite total energy for each signal. Kakutani’s theorem [6]
gives equivalence of the products.

10


A test that does not require the noise law
Corollary 9. Fix one weak signal a. There exists a single Borel tail event E with
P (E) = 0,

Pa (E) = 1

for every noise law with a nonzero singular component if and only if a has no returns.
Proof. Returns rule out such an event by Theorem 5. Conversely, if there are no returns, the
P
proof of part 1 gives i h(ai ) = ∞ for every law in question. Indeed finiteness alone was
used in Lemma 6. All tails of the two product laws are therefore singular.
The common marginal can be read from either observation. For a path x, take the weak
limit M (x) of the empirical probabilities if it exists, and a fixed default law otherwise. This
is a Borel tail function, by a complete metric for weak convergence and invariance under
finite changes. Equivalently one can set every discarded finite prefix to zero before evaluating
it. The strong law on a countable convergence determining family of bounded Lipschitz
functions gives M = µ almost surely under P . The difference of their empirical averages after
translation tends to zero since ai → 0, giving the same conclusion under Pa .
For each k enumerate a countable generating algebra of cylinders on coordinates i ≥ k
using rational endpoints. For a proposed marginal ν choose the first such cylinder having
unshifted probability below 2−k and shifted probability above 1 − 2−k , defaulting to the
empty set if none exists. The choice is Borel in ν, since probabilities of these cylinders are
Borel. For each of our true marginals a cylinder exists by approximation of a separating
event in the sum of the two tail measures. Use ν = M (x) and let E require membership in
the selected cylinders eventually. This is a tail event. Under either law the choices agree
almost surely with the deterministic choices for µ, so the summable error bounds prove the
claim.

8

Simultaneous sharpness for repeated signals

The two dimension bounds use different limits. We compute both and attain them with one
law. The example also shows exactly how much the local dimensions have to oscillate to hide
a signal at its critical power.
Theorem 10. Fix 0 < s < 1 and c > 1/(1 − s). Let nj be strictly increasing positive integers
with nj ∼ cj , let fj = ⌊snj ⌋, and repeat the shift 2−nj exactly 22fj times for each j ≥ 1. This
signal belongs to ℓ2 and lies outside ℓ2s . Every hiding law satisfies almost everywhere
dµ ≥ d =

s
,
(c − 1)(1 − s)

dµ ≥ D =

sc
.
c−1

(22)

There is a single singular continuous law attaining both equalities almost everywhere with
P ∼ Pa . It has p∗ = 2s and 2s ∈
/ D(µ).
Proof. The assertions on power sums follow block by block. Write uj = nj − fj . For an
integer q its squared return distance is
R(q)2 =

X

2−2uj dist(q, 2nj Z)2 .

(23)

j

Count 0 ≤ q < 2L with R(q) ≤ δ, where 0 < δ ≤ 1/2 is fixed. Index the bits of q from zero at
the least significant bit. Let F (L) count positions in [0, L) outside the union of the integer

11


intervals [uj , nj ). The intervals are eventually disjoint, since uj+1 /nj → c(1 − s) > 1. We
claim that the logarithm to base two of the count is
F (L) + Oδ ((1 + log L)2 ).

(24)

Indeed, by (23), the residue modulo 2nj is within 2uj −1 of an endpoint. Its bits in [uj , nj ) are
therefore all zero or all one. At most O(1 + log L) of these intervals begin below L, giving
the upper estimate. For the lower estimate prescribe zeros throughout each enlarged interval
[max(0, uj − j − B), nj )
for a fixed large integer B. Each term before squaring is bounded by 2−j−B or is zero, so
B can be chosen for the given δ. At most Oδ ((1 + log L)2 ) additional bits have been fixed
because even the enlarged intervals start at positions growing geometrically. The other bits
are arbitrary. This proves (24).
F (L)
22
2L/3
14

L/3

6
0

8

16

24

32

40

48

56

64

L

Figure 1 Free positions for s = 1/2, nj = 4j . The graph joins integer values. At L = nj /2
and L = nj the free count is (nj + 2)/3. The two limiting fractions have different consequences
for the noise.
The ratio F (L)/L is nondecreasing on free intervals and nonincreasing on the others.
P
Since ( i≤j fi )/nj → sc/(c − 1) by geometric summation, the limiting fractions at nj and
uj are respectively 1 − D and 1 − d. Passing to signed counts changes the logarithm by a
bounded amount. Monotonicity between powers of two now gives β − = 1 − D and β + = 1 − d.
Theorem 5 proves (22).
For attainment use the tent law µ0 of Section 3 on the blocks ending at nj with lengths
lj = fj + j, starting sufficiently late for the gaps to be at least two. The gaps then tend to
infinity. For the used bits the fractions at the ends are asymptotic to D and those just before
the blocks to d, since the cumulative extra length O(j 2 ) is negligible. Lemma 4 gives (d, D).
Moreover for every retained j,
22fj hµ0 (2−nj ) ≤ 12 · 4−j .

(25)

For the next step it matters that this is a tail estimate. A missing initial shift could have
zero affinity.
Let ζ put positive mass on every dyadic rational and nowhere else, for example assigning
weights proportional to 2−k e−|xk | along an enumeration. Set µ = µ0 ∗ ζ. It is singular
continuous, and every dyadic translate is equivalent to it by reindexing. All squared distances
contract, so (25) and finitely many initial costs give product equivalence. Both local dimensions
persist. Indeed each component translate is absolutely continuous relative to the mixture and
the ratio of their ball masses converges to a positive finite number almost everywhere for that
component, by differentiation. Take their countable mixture. Finally (4) and D = d + (1 − d)s
give p∗ ≤ 2s since d < 1. Failure of detection at 2s proves the opposite inequality and the
endpoint assertion.

12


An exact window. Set s = 1/2 and nj = 4j , so (d, D) = (1/3, 2/3). The first two blocks
and a small positive tail already distinguish a strict inequality from equality at several radii.
For |q| ≤ 65536 let rm = dist(q, mZ). Then
2
2
L(q) = 260 r16
+ 248 r65536
+ q2,

L(q) ≤ 264 R(q)2 ≤ L(q) + 264 q 2 2−255 .

Indeed, after the third block the unsummed cost is at most q 2
inclusive counts, including both signs and zero, are

P

n≥256 2

−n .

The resulting

δ
1/2 1/4 1/8 1/16 1/32
#{|q| ≤ 65536 : R(q) ≤ δ} 83 15
7
3
3.
For example, at radius 1/4 positive returns must be multiples of sixteen with r65536 < 64,
since q 2 > 0. The seven candidates
16,

32,

48,

65488,

65504,

65520,

65536

all satisfy L(q) + 1 ≤ 260 . In the corresponding tent construction starting at j = 2 the width
is 1024 there, and the cost before convolution is 2/175275 per copy, hence 131072/175275 for
that entire block. The finite counts illustrate (23). The dimension statements use the infinite
estimates (24) and (25).

References
[1] A. Kagan. Problem 4.1, in Entropy power inequalities. American Institute of Mathematics,
workshop of 1 to 5 May 2017.
[2] L. M. Arutyunyan and E. D. Kosov. Spaces of quasi invariance of product measures.
Functional Analysis and Its Applications 49 (2015), 142 to 144.
[3] R. Ayoush, D. Stolyarov and M. Wojciechowski. Hausdorff dimension of measures with
arithmetically restricted spectrum. Annales Fennici Mathematici 46 (2021), 537 to 551.
[4] B. Host, J. F. Méla and F. Parreau. Non singular transformations and spectral analysis
of measures. Bulletin de la Société Mathématique de France 119 (1991), 33 to 90.
[5] A. Kagan. Statistical approach to some mathematical problems. Austrian Journal of
Statistics 32 (2003), 71 to 83.
[6] S. Kakutani. On equivalence of infinite product measures. Annals of Mathematics 49
(1948), 214 to 224.
[7] J. Peyrière. Étude de quelques propriétés des produits de Riesz. Annales de l’Institut
Fourier 25 (1975), no. 2, 127 to 169.
[8] L. A. Shepp. Distinguishing a sequence of random variables from a translate of itself.
Annals of Mathematical Statistics 36 (1965), 1107 to 1112.

13
