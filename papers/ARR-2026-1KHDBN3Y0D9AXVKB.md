# Directional maxima of random polynomials on the circle

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1KHDBN3Y0D9AXVKB/](https://airr.science/papers/ARR-2026-1KHDBN3Y0D9AXVKB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1KHDBN3Y0D9AXVKB/ARR-2026-1KHDBN3Y0D9AXVKB-v1.pdf](https://airr.science/papers/ARR-2026-1KHDBN3Y0D9AXVKB/ARR-2026-1KHDBN3Y0D9AXVKB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1KHDBN3Y0D9AXVKB` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave52
- **AIRR-RATING-1.4 Screening:** 6.96/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261khdbn3y0d9axvkb.v1](https://n2t.net/ark:/77985/a1arr20261khdbn3y0d9axvkb.v1)

## How to Cite

> Lluis Eriksson (2026). Directional maxima of random polynomials on the circle. AIRR.SCIENCE, ARR-2026-1KHDBN3Y0D9AXVKB (v1). https://airr.science/papers/ARR-2026-1KHDBN3Y0D9AXVKB/

```bibtex
@article{arr_2026_1khdbn3y0d9axvkb,
  author  = {Lluis Eriksson},
  title   = {{Directional maxima of random polynomials on the circle}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1KHDBN3Y0D9AXVKB (v1)},
  url     = {https://airr.science/papers/ARR-2026-1KHDBN3Y0D9AXVKB/},
}
```

## Abstract

For the random polynomial with independent identically distributed centered coefficients of variance one weighted by 1/ k, the maximum modulus on the unit circle divided by n tends to one almost surely and in mean square. This answers Problem 3.3 of Nick Cook on the AIM list Zeros of random polynomials. With a finite exponential moment the maximum is within a random error with uniform exponential tails of n- 12 n. The correction depends on how many directions are tested. We prove a formula in terms of a single packing number for arbitrary sets of directions, including sets varying with the degree. A Gaussian comparison in fixed vector dimension and a smooth approximation with frequency dependent derivative bounds give the formula. We also obtain a sufficient logarithmic moment condition and an example showing that its exponent cannot be reduced below one.

## Full Text

AIRR.SCIENCE · ARR-2026-1KHDBN3Y0D9AXVKB v1 [Mathematics] 19 Dec 2026

Directional maxima of random polynomials
on the circle
Lluis Eriksson
Abstract
For the random polynomial with
independent
identically distributed centered coefficients
√
of variance one weighted by 1/ k, the maximum modulus on the unit circle divided by
log n tends to one almost surely and in mean square. This answers Problem 3.3 of Nick
Cook on the AIM list Zeros of random polynomials. With a finite exponential moment
the maximum is within a random error with uniform exponential tails of log n − 12 log log n.
The correction depends on how many directions are tested. We prove a formula in terms
of a single packing number for arbitrary sets of directions, including sets varying with the
degree. A Gaussian comparison in fixed vector dimension and a smooth approximation
with frequency dependent derivative bounds give the formula. We also obtain a sufficient
logarithmic moment condition and an example showing that its exponent cannot be reduced
below one.

1

The maximum and its projections

Let ξk be independent copies of a real or complex random variable ξ with Eξ = 0 and E|ξ|2 = 1.
Identify C with R2 , with its real inner product. Write
Pn (z) =

n
X
ξk z k

√ ,
k
k=1

Mn (D) =

max

|z|=1, u∈D

⟨u, Pn (z)⟩,

Mn = Mn (S 1 ).

Here and below D is a nonempty compact subset of the unit sphere. Taking closures gives the
same results for suprema. The displayed sum on the problem list [6] has a singular weight at
zero. We start at one. Adding a fixed finite random constant changes each maximum by at
most its modulus.
For T ≥ 1 let hT (D) be the largest size of a subset of D with mutual Euclidean distances at
least T −1/2 . Define, with natural logarithms,
mT (D) = T − 34 log T + 21 log hT (D).

(1)

The tail bounds below are uniform for deterministic choices of D. The strong law holds
simultaneously for all D.
Theorem 1. Almost surely and in L2 ,
Mn (D)
− 1 −→ 0.
log n
D⊆S 1
sup

(2)

Put T = log n for n ≥ 3. If E exp(c0 |ξ|) < ∞ for some c0 > 0, then
P |Mn (D) − mT (D)| > y ≤ Ce−cy
(

)

(y ≥ 0).

(3)

With just E[|ξ|2 logp (e + |ξ|)] < ∞ for some p > 1,
sup E|Mn (D) − mT (D)| < ∞.

(4)

n≥3,D

There is a symmetric real law satisfying this moment condition for every p < 1 for which
Mn − mT (S 1 ) → −∞ in probability.
1


For a fixed direction the correction is − 34 log T . For the modulus it is − 21 log T + O(1),
√
since hT (S 1 )√≍ T . More generally the vertex set of a regular polygon with q vertices gives
hT ≍ min(q, T ), by the chord formula. An arc of length T −α , α ≥ 0, gives hT ≍ 1 + T 1/2−α .
Thus the gain can be any fraction of the full 14 log T . We do not determine the limiting law or
settle the moment endpoint p = 1.
Context. The scalar Gaussian comparison behind this work is due to Bramson and Zeitouni
[4] and Acosta [1]. In particular the scalar case of Theorem 2 below follows from Acosta’s
Theorem 1.1. Ding, Roy and Zeitouni [7] obtain convergence in law with further covariance
hypotheses. The full sphere correction in our vector theorem agrees, after scaling, with that of
Mallein [9] for branching Brownian motion and Bezborodov and Gantert [3] for radial branching
walks. As in the branching setting we count directions at angular scale T −1/2 . The issue here
is that a general collection may cluster arbitrarily, and the original Gaussian field need have
neither a tree structure nor rotational invariance.
Multiplicative chaos provides another route to leading orders through thick points. See
Kim and Kriechbaum [8] and Basu Roy Chowdhury and Ganguly [2] for comparisons of chaos
measures for random Fourier series. Here we compare the maxima directly. In the smooth
replacement argument of Lindeberg type [5], using one temperature for the entire circle would
make the derivative estimates depend on the terminal resolution. Nested binary partitions allow
the temperature to increase as the variation of each fixed frequency decreases.

2

A comparison for sets of directions

Let X(x), 0 ≤ x ≤ 1, be a continuous centered Gaussian field in Rd . Use operator norm for
covariance matrices and write K(x, y) = EX(x)X(y)T . Suppose that for some T ≥ 1 and
constant L,
∥K(x, y) − 12 sT (x, y)I∥ ≤ L,

sT (x, y) = min(T, log(1/|x − y|)),

E|X(x) − X(y)|2 ≤ Lr2 ,

∥K(x, x) − K(x, y)∥ ≤ Lr,

r = eT |x − y| ≤ 1.

(5)
(6)

Set sT (x, x) = T .
Theorem 2. For every D ⊂ S d−1 as above,
(

P

max

0≤x≤1, u∈D

)

⟨u, X(x)⟩ − mT (D) > y ≤ Ce−cy ,

y ≥ 0,

where the constants depend only on L, d.
We use ≲ for inequalities up to fixed factors, and ≍ for comparison in both directions. We
often omit D in mT and hT . Euclidean ball packing gives, for 1 ≤ t ≤ T ,
1 ≤ ht ≤ hT ≤ Cd (T /t)d/2 ht .

(7)

Indeed,
√ balls centered at a maximal packing at time t cover D, and disjoint balls of radius
1/(2 T ) fit in their enlargements. In particular replacing T by a time at bounded distance
costs O(1) in the center. For h = hT , a = mT /T and large T we have
1
2 ≤ a ≤ 2,

(1−a2 )T

e

T 3/2
(T − mT )2
=
exp −
h
T

!

≍ T 3/2 /h.

(8)

For a full sphere hT ≍ T (d−1)/2 by surface area comparison, giving the correction (d − 4) log T /4.

2


2.1

An upper comparison process

Take T = m log 2 with m a positive integer. Follow the binary subdivisions of the unit interval.
At each split give each child a fresh independent d dimensional Brownian increment of duration
log 2, retaining the path on the edge. Throughout the proof each Brownian coordinate has
variance t/2 at time t. Write B(t) along a lineage. Give each final cell an independent
2
nonnegative mark Z, independent of the tree, with P(Z > z) ≤ C0 e−c0 z for z ≥ 0.
Lemma 3. The probability that some leaf has supu∈D ⟨u, B(T )⟩ + Z > mT + y is at most Ce−cy .
Proof. It suffices to treat large T , since bounded trees have Gaussian tails. Use the barrier
at + f (t) where
f (t) = y + A log(1 + min(t, T − t)),

A = 10(d + 2),

y ≥ 1.

First consider a scalar Brownian motion W . Its density at aj + f (j) − z, restricted to paths
below the barrier up to j, is at most
C(1 + y)(1 + z)j −3/2 exp(−a2 j − 2af (j) + 2az)

(j ≥ 1, z ≥ 0).

(9)
√
To see this, the probability of staying below b+A log(1+t) to time l ≥ 1 is at most C(1+b)/ l √
for
b ≥ 0. Indeed the first passage time τ satisfies the crude bound P(τ > t) ≲ (b + A log(1 + t))/ t
by reflection. Stopping at τ ∧ t, the expected surviving gap, counting zero on killed paths, is
Z t

b+A
0

P(τ > s)

ds
≲ 1 + b.
1+s

On the second half of [0, l] the boundary rises by at most A log 2, so reflection conditional at
l/2 proves the assertion. Now remove drift a by the Gaussian density ratio in (9). On the
first third use this survival bound with b = y, and on the reversed last third use it with b = z,
√
since f (j − t) − f (j) ≤ A log(1 + t). The free transition density in the middle is at most C/ j.
Multiplication is justified by integrating over both intermediate positions and symmetry of the
driftless transition kernel.
Consider the first time any direction along a lineage crosses the barrier, including a possible
terminal jump by the mark. Cover time by steps from j to min(j + 1, T ) with integer 0 ≤ j < T .
For a first crossing inside a step all directions have respected their barriers up to j. There
√
are at most Cej relevant paths to the end of a step. Use a net in D of radius 1/(4 1 + j)
and size at most Ch1+j by (7). For a crossing direction u let v be a net neighbor. Given
⟨v, B(j)⟩ = aj + f (j) − z, we have
|B(j)⊥ |
⟨u, B(j)⟩ ≤ aj + f (j) − z/2 + √
,
4 1+j
where the perpendicular component is relative to v. This uses ⟨u, v⟩ ≥ 1/2 and aj + f (j) ≥ 0.
For each fixed v and path, the perpendicular term, the largest increment norm in the step and
the mark have a sum with Gaussian upper tail, independent of the past scalar path. The barrier
2
falls by at most A log 2. A crossing therefore costs at most Ce−cz conditional on that scalar
path. Drop the other past constraints, integrate (9) against this bound in z and sum over the
net. At j = 0 use the Gaussian tail directly. The resulting upper bound is
C(1 + y)e−y

h1+j (T 3/2 /h)j/T
.
(1 + j)3/2 (1 + min(j, T − j))A
0≤j<T
X

For j ≤ T /2 use h1+j ≲ (1 + j)d/2 and T j/T ≤ 1 + j by concavity of the logarithm. For j > T /2
use h1+j ≲ h and h1−j/T ≲ (1 + T − j)d/2 by the same reasoning. Both sums are bounded.
3


2.2

Independent increments in scale

Again take T = m log 2 and let GT = {ie−T : 0 ≤ i < eT , i integer}. On this grid use the
Gaussian process Vt (x) starting at zero with independent increments in time and instantaneous
covariance
E[dVt (x)dVt (y)T ] = 21 (1 − et |x − y|)+ I dt,
0 ≤ t ≤ T.
(10)
The scalar kernel without the factor 1/2 is the Gram matrix of normalized interval indicators of
length e−t starting at the grid sites. Thus the process exists, for instance by integration of a
matrix square root against Brownian motion. This is the modified branching random walk used
in [1], with our normalization.
Lemma 4. For y ≥ 0,
(

P

)

max

x∈GT , u∈D

⟨u, VT (x)⟩ < mT − y ≤ Ce−cy .

Proof. For large T , begin with a packing of size h and keep a subset F of size at least cd h
whose pairwise inner products are at least 1/2. This follows by covering the sphere with a fixed
number of small caps. Call a pair (x, u) ∈ GT × F good when
⟨u, Vt (x)⟩ ≤ at + 2

(0 ≤ t ≤ T ),

⟨u, VT (x)⟩ ∈ [aT, aT + 1].

Write N for the number of good pairs. By drift removal and reflection, each has probability
2
comparable to e−a T T −3/2 . Indeed the driftless density at w ∈ [0, 1] is the difference of the free
densities at w and 4 − w. Hence EN ≍ 1 by (8).
For two tests (x, u), (x′ , v) write p = ⟨u, v⟩, s = sT (x, x′ ), r = T − s and f = (1 + p)/2. The
joint probability is at most
C exp(−a2 s/f − 2a2 r)
.
(11)
(1 + s)3/2 (1 + r)3
We give details since directions can be much closer than a fixed angle. Up to s keep only the
barrier for the average of the two projections. By (10) the average is a Brownian motion run at
time
t/2 ≤ b(t) ≤ f t, 0 ≤ f t − b(t) ≤ 1/2.
b(t) = f t − p2 |x − x′ |(et − 1),
If the two gaps below as + 2 at the split are z1 , z2 ≥ 0, let z = (z1 + z2 )/2. For integer l ≥ 0,
the probability of the average barrier and l ≤ z < l + 1 is at most
C(1 + l)(1 + s)−3/2 exp(−a2 s/f + 2al/f ).

(12)

In Brownian time q = b(t) use the larger barrier (a/f )q + 4. The final displacement from its
linear part lies in 2 − z + [0, a/(2f )]. Removing drift a/f costs at most the exponential in (12)
times a constant. For s ≥ 1 reflection at 4 bounds the remaining density by C(1 + l)(1 + s)−3/2 ,
using 1 − e−w ≤ w for w ≥ 0. For s < 1 enlarge C.
After s the continuations are independent if r > 0. Each success probability is bounded by
2

C(1 + zi )(1 + r)−3/2 e−a r−2azi .
Indeed the displacement after subtracting drift lies in [zi − 2, zi − 1] under a constant barrier zi .
Reflection supplies the factor for r ≥ 1. For 0 < r < 1 use the same drift removal and bound
the driftless probability by one. At r = 0 success requires zi ∈ [1, 2], so the bound still applies.
Multiply, use zi ≤ 2z, and sum (12) over l. The net rate 4a − 2a/f is at least 1/2. This proves
(11), including coincident sites.
Since a2 /f − a2 ≥ (1 − p)/8, for j ≤ s < j + 1 the extra angular factor summed in v for
each u is bounded by
X

2

e−j|u−v| /16 ≲ min{h, (1 + T /(1 + j))d/2 }.

v∈F

4

(13)


√
√
For j ≥ 1 sum over annuli of width 1/ j, using disjoint balls of radius 1/(2 T ). For j = 0 use
(7). There are at most Ce2T −j ordered site pairs in the bin. With θ = j/T , (8) and (11) bound
its contribution to EN 2 by
C

T 3−3θ/2
hθ−1 min{h, g},
3/2
3
(1 + j) (1 + T − j)

g = (1 + T /(1 + j))d/2 .

(14)

The last product is at most g θ ≲ 1, since w log(1 + 1/w) is bounded for 0 < w ≤ 1. This
interpolation removes every dependence on the local density of D. Up to T /2 sum (1 + j)−3/2 .
Thereafter use T 1−θ ≤ 1 + T − j and sum (1 + T − j)−3/2 . Thus EN 2 ≲ 1 and P(N > 0) ≥ c
by Cauchy and Schwarz.
For amplification, take b a multiple of log 2 with 0 ≤ b ≤ T /2. Keep alternate cells
of length e−b , using intervals closed on the left and open on the right. After time b their
increments are independent and rescale exactly to (10) at horizon T − b. With probability
at least 1 − C exp(−ceb ) one such cell reaches mT −b (D) using those increments alone. Select
one successful test from the finite packings using just the later increments and a fixed rule
for ties. At that choice the earlier projection is conditionally normal of variance b/2. By (7),
mT − mT −b ≤ b + Cd . For large y ≤ T take b within log 2 below y/4. The Gaussian tail
proves the assertion. For T < y ≤ 4T use monotonicity and for y > 4T use a single projection.
Bounded horizons are covered by increasing constants.

2.3

Transferring the two bounds

Proof of Theorem 2. Assume first T large. Normalize U (x, u) = ⟨u, X(x)⟩ to Y (x, u) of variance
T /2 by positive pointwise factors 1 + O(1/T ). For a Gaussian process W denote its squared
increment metric by d2W . With p = ⟨u, v⟩, (5) gives
d2Y ((x, u), (y, v)) = T − psT (x, y) + O(1).

(15)

At short distances we retain the angular coefficient via
d2Y ((x, u), (y, v)) ≤ (T /2 + C)|u − v|2 + Cr2
d2Y ((x, u), (x, v)) ≥ (T /2 − C)|u − v|2 .

(r ≤ 1),

(16)
(17)

For (16), decompose the raw increment into ⟨u − v, X(x)⟩ + ⟨v, X(x) − X(y)⟩. The cross
covariance is O(r|u − v|) by (6). Normalization increases the squared metric by a factor at most
1 + C/T , by the identity ∥z − w∥2 = (∥z∥ − ∥w∥)2 + ∥z∥∥w∥ ∥z/∥z∥ − w/∥w∥∥2 in L2 . For (17),
apply this identity to the inverse map on the unit sphere of the image of u 7→ U (x, u). That
linear embedding has squared singular values between T /2 − C and p
T /2 + C. Normalizing the
inverse on unit vectors is therefore Lipschitz with constant at most (T /2 + C)/(T /2 − C).
Use Slepian’s inequality in the form that with equal pointwise variances the larger squared
metric gives the stochastically larger maximum. Finite sets suffice, by continuous approximation
on each cell. For the upper tail first restrict D to one of finitely many closed caps with p ≥ 1/2.
Its center is at most the original center. Use the binary tree of Lemma 3 with horizon R the
first multiple of log 2 at least T . In each final cell, with fractional coordinate q ∈ [0, 1], take the
projection onto u of
√
B(R) + H (A1 cos q + A2 sin q),
with fresh independent standard Gaussian vectors A1 , A2 in each cell. On the Y side add
one common independent scalar Gaussian of variance (R − T )/2 + H. For distinct cells with
common ancestral time l, sT (x, y) ≥ min(l, T ), and the tree metric R − pl + 2H dominates (15)
for H large. In one cell the extra metric is 2H(1 − p cos(q − q ′ )) ≳ H(|u − v|2 + r2 ), so (16)
applies. Shared endpoints
may be assigned to either cell. The tree maximum is bounded above
√
using the marks H(|A1 | + |A2 |). The common noise is nonnegative with probability one half
independently. Lemma 3 and (7) give the required upper tail for Y .
5


For the other tail take R the largest multiple of log 2 below T − C1 and use the grid GR .
Compare with the projections of VR plus a common independent scalar Gaussian of variance
(T − R)/2. For distinct grid sites the metric of this process is R − psT (x, y) + O(1) by integration
in (10), since sT ≤ R. At the same site it is (R/2)|u − v|2 . By (15) and (17) it is dominated
by that of Y when C1 is large. Lemma 4 and the tail of the common Gaussian finish the
comparison.
Finally the passage back to U changes the maximum by at most (C/T ) max |Y |, which has
an exponential tail after this scaling by the upper bound with the full sphere. For T in any fixed
bounded range, the supremum of |X| has uniform Gaussian tails beyond a constant. Indeed at
sufficiently fine dyadic levels j the increments to parents have standard deviations O(2−j ) by
2
(6). Union bounds at thresholds (1 + y)2−j/2 sum to Ce−cy , and the initial finite grid obeys
the same estimate with adjusted constants.

3

Fourier coefficients with a Gaussian law

We allow small losses of covariance for use after truncation. For centered complex variables the
covariance matrix always means that of the two real components.
Proposition 5. Suppose independent centered Gaussian coefficients gk have covariance matrices
Σk with 0 ≤ Σk ≤ Σ in positive semidefinite order, tr Σ = 1, and
X

k −1 ∥Σ − Σk ∥ ≤ L.

(18)

k

Then (3) holds with constants depending only on L.
Proof. Put z = eix . Partition the angles away from 0, π modulo 2π on either side of each of
these points into intervals where the distance to the nearer point is in [π2−j /4, π2−j /2], j ≥ 0.
Use levels through J = ⌊log2 n⌋, and fill in the remaining short intervals. On level j put K = 2j .
The sum X over K ≤ k ≤ n, after linear rescaling of the interval to [0, 1], satisfies (5) and (6)
with time R = log(n/K) when R ≥ 1.
Indeed in (5) first replace all matrices by Σ, at cost O(L). The complex covariance
P
ik(x−y) /k.
with conjugation is then
The covariance without conjugation is
K≤k≤n e
P
2
ik(x+y)
Eg
/k for a coefficient with matrix Σ. For w of distance δ from 2πZ,
K≤k≤n e
X

eikw /k = log+ (min(n, 1/δ)/K) + O(1).

(19)

K≤k≤n

Up to 1/δ replace the exponential by one at total cost O(1) and thereafter sum by parts using
geometric sums. For x + y the distance is at least c/K, while |x − y| is a fixed multiple of the
rescaled distance divided by K. Taking real components now gives (5) with the factor 1/2.
For (6) use ∥Σk ∥ ≤ 1 and bound each rotation difference by k|x − y|. The resulting sums are
bounded respectively by Cn2 |x − y|2 and Cn|x − y|.
The lower tail follows from j = 0, since the maximum over that interval is a lower bound.
For the upper tail the low part k < K has a supremum of its norm on the interval with tail at
most
C exp(−cw2 /(1 + j))
at level w.
At one point this follows from variance O(1 + j), and the oscillation has a uniform Gaussian
bound by the dyadic argument above, since its rescaled increment standard deviation is at most
C times distance. This reasoning also covers the entire polynomial on the last short intervals
and when R < 1, using j = J on the short intervals. For R ≥ 1 monotonicity of hT gives
mT − mR ≥ T − R − 43 log(T /R) ≥ (T − R)/4,

T = log n.

Use Theorem 2 for the high part and split the available excess y + cj equally between the two
parts. When using the whole polynomial at the last levels, mT ≥ cT suffices. Summing costs at
′
most Ce−c y since (y + j)2 /(1 + j) ≳ y + j for y + j ≥ 1.
6


4

A smooth maximum at many resolutions

For a finite set of angle and direction pairs (x, u) on the two circles, split dyadically, alternating
the two angle coordinates, until the points are separated. Use half open intervals, starting with
angle representatives in [0, 2π). At a leaf put the corresponding real projection. At a node of
depth j, counting the root as zero, replace the maximum of the occupied child values by
F = b−1
j log

X

ebj Fi ,

bj = (1 + j)p ,

p > 1.

i

This choice of the inverse temperatures will also work in (4). The root value F∗ is between the
P
largest leaf and that value plus Cp = (log 2) j≥0 b−1
j by induction. A single child creates no
error.
Lemma 6. Vary one coefficient ξk along any real line of unit speed. Write Lk = log(e + k).
Uniformly in the set and the other coefficients,
|F∗′ | ≤ k −1/2 ,

0 ≤ F∗′′ ≲p Lpk /k,

3/2
|F∗′′′ | ≲p L2p
.
k /k

Proof. Denote the three derivatives at a node by M, H, K. Let Ei denote averaging over children
with probabilities proportional to ebFi , b = bj . Direct differentiation, writing ∆i = Mi − M ,
gives
M = Ei Mi , H = Ei Hi + bEi ∆2i , K = Ei Ki + 3bEi (∆i Hi ) + b2 Ei ∆3i .
(20)
The leaves have slopes in [−A, A] with A = k −1/2 and zero higher derivatives. Thus H ≥ 0. A
node at depth j has a slope interval, the convex hull of descendant slopes, of length at most
dj = CA min(1, k2−j/2 )
by the coordinate diameters and the Lipschitz bound for the complex exponential. Put b−1 = 0.
Along each path start with s = 0 and pass to si = s + b∆i . Then
|s| ≤ B :=

X

(bj − bj−1 )dj ≲p ALpk .

(21)

j≥0

Indeed, for each ancestor use the difference between the current slope and the ancestor slope,
weighted by the temperature increase there. Summation by parts gives exactly s. For the last
estimate telescope up to ⌈2 log2 k⌉ and use geometric decay thereafter.
We claim that every node satisfies
H + sM ≤ BA,

|K + 3sH| ≤ 5BH.

(22)

The first expression on the left is the average of Hi + si Mi . For the second,
K + 3sH = Ei (Ki + 3si Hi ) + bEi [(b∆i + 3s)∆2i ].
Since |b∆i | ≤ 2B, both claims follow from the leaf values by induction. Apply them at the
root.
For a scalar function ϕ with its first three derivatives bounded by a fixed constant, the third
derivative bound in Lemma 6 also holds for ϕ(F∗ ). For independent inputs ηk , η̃k with matching
real mean vectors and covariance matrices at each index we obtain
|Eϕ(F∗ (η)) − Eϕ(F∗ (η̃))| ≲p

X L2p (
k∈I

k
k 3/2

E|ηk |3 + E|η̃k |3 .
)

(23)

Here I lists the replaced indices, with the others held fixed or independent and unchanged.
Replace one at a time, conditioning on the others. The linear and quadratic Taylor terms cancel
even for singular covariance. The constants for ϕ need no bound on its value. We use (23)
first on finite sets and pass bounds for the actual maxima to nested finite nets dense in
√ the
P
compact parameter set. For fixed n, convergence follows by continuity, with k≤n |ηk |/ k as
an integrable majorant for the absolute maxima.
7


4.1

Exponential tails

Take p = 2 in the smoothing. Let G have independent centered Gaussian coefficients matching ξ.
For y ≥ 1 set q = min(n, ⌊eεy ⌋). The polynomial through q has supremum norm exceeding y/8
with probability at most Ce−cy , both for the given coefficients and the Gaussian ones, provided
ε > 0 is sufficiently small. In fact at a point the exponential moment assumption and centering
give a bound C exp(−c min(y 2 / log(eq), y)) by the exponential Markov inequality on both signed
components, using log Eet⟨u,ξ⟩ ≤ Ct2 for small |t|. Sample O(q) equally spaced points sufficiently
densely that Bernstein’s polynomial derivative inequality bounds the supremum by twice the
sampled maximum. A union bound proves the assertion.
′
Replace just k > q by the Gaussian variables, at cost Ce−c y in (23), since the tail sum
is O(q −1/2 log4 (e + q)) or empty. For either sign use a smooth cutoff of ±(F∗ − mT ) equal to
zero through 3y/4 and one beyond 3y/4 + 1, with uniformly bounded derivatives. For large y
this bounds the original tail at y, and on the mixed side costs at most the tail of the actual
mixed maximum at 3y/4 − C2 . Couple to G using the same coefficients above q. Outside the
two exceptional events the maxima differ by at most y/4. Proposition 5 proves (3), increasing
constants for bounded y. Equivalently one can pass to dense sets first with Lipschitz cutoffs
and absorb the deterministic smoothing error in the thresholds.

4.2

The logarithmic moment

We prove (4) with the given p > 1. Put tk =
its mean. For x ≥ 0 one has

√

k/Lpk , R = |ξ|, and let ηk be ξk 1{|ξk |≤tk } minus

xk −1/2 ≲p 1 + x2 logp (e + x),

(24)

tk <x
X
−3/2
x3 L2p
≲p 1 + x2 logp (e + x).
k k
tk ≥x

(25)

X

For large x, tk < x implies k ≤ Cp x2 log2p (e + x), first using tk ≳p k 1/4 to bound log k.
Conversely tk ≥ x implies k ≥ x2 and hence k ≥ x2 log2p (e + x). Sum the first estimate directly
and the second on doubling intervals. For bounded x both bounds follow by convergence or
finiteness.
By (24) the expected supremum norm of the discarded centered part is bounded uniformly
in n. The covariance loss on replacing ξk by ηk is positive semidefinite, of trace at most
2E[R2 1{R>tk } ] by centering and Cauchy and Schwarz. Thus (18) holds by summing 1/k up to
the cutoff in (24). By (25) and Jensen’s inequality for the subtracted
p mean, the sum in (23)
for ηk and its matching Gaussians is bounded uniformly. Use ϕ(w) = 1 + (w − mT )2 and the
bounded smoothing error. Proposition 5 now proves (4).

5

What finite variance guarantees

5.1

The strong law

For any independent centered coefficients ζk of common second moment σ 2 , put
Wl,n = max max
l≤j≤n |z|=1

X

√
ζk z k / k .

l<k≤j

We will use
2
EWl,n
≤ Cσ 2 log(en)

X

1/k,

l<k≤n

Var Wl,n ≤ Cσ 2

X

1/k.

(26)

l<k≤n

For the first bound, subtract an independent copy by conditional Jensen. The differences are
symmetric, so may be multiplied by independent random signs. Given the differences, the
8


signed sum at any fixed j, z has Gaussian tail bounds on the scale ( |ζk − ζk′ |2 /k)1/2 by the
2
bound cosh x ≤ ex /2 . The same sampling argument as above and a union over at most Cn2
tests give the first inequality by integration.
For the second, resampling coefficient k changes
√
the maximum by at most |ζk − ζk′ |/ k. The variance inequality of Efron and Stein gives the
result, also for directional maxima.
Approximate ξ in L2 by centered bounded truncations. Their directional maxima divided
by log n converge in L2 to their respective standard deviations by (3) and scaling. The first
inequality of (26) with l = 0 gives convergence to one in L2 for the original law, for each fixed D.
For ni = ⌊exp(i2 )⌋, the second inequality and summability of i−2 give almost sure convergence
along ni . In the intervening blocks EWni ,ni+1 = O(i3/2 ) and Var Wni ,ni+1 = O(i). Chebyshev’s
inequality and summability give Wni ,ni+1 = o(i2 ) almost surely. This proves convergence along
all indices. Finally a fixed finite δ net of directions bounds every singleton maximum from
below by the least net maximum minus δMn . All maxima are bounded above by Mn . Apply
the preceding results to the full circle and nets with δ ↓ 0 through a sequence to prove (2) in
both senses.
P

5.2

A loss of variance visible in the maximum

For symmetric real ξ set
Dn∗ =

X

k −1 E[ξ 2 1{|ξ|>√k} ].

k≤n

We claim that with probability tending to one
Mn ≤ T − 12 Dn∗ + 6 log T,

T = log n.

(27)

√
Truncate at k without recentering,
using symmetry. The discarded part has bounded expected
√
P
supremum norm by k<x2 x/ k ≤ 2x2 . For the retained part let ak = E[ξ 2 1{|ξ|≤√k} ]. Its
projection S in any fixed direction at angle x satisfies
log Ee2S ≤ 2 Var S + C ≤ T − Dn∗ + log+ min(n, 1/δ) + C,
where δ is the distance of 2x to 2πZ. The first inequality uses Taylor expansion on
bounded summands with total third absolute moment bounded by the expectation of
P
3 −3/2 ≤ CR2 , R = |ξ|. For the second, expand the squared cosine. The
k≥max(1,R2 ) R k
P
oscillating term has modulus at most | k≤n ak e2ikx /k|, bounded as asserted by (19) since
the ak increase from a nonnegative value to at most one. In detail the weighted sum is a
nonnegative mixture of suffix sums with total weight at most one.
Sample ⌈20nT ⌉ equally spaced points and ⌈10T ⌉ equally spaced directions. By Bernstein’s
inequality and the angular approximation, the largest sampled projection is at least (1 − C/T )
times the truncated maximum. The sum of max(1, min(n, 1/δ)) over the position grid is O(nT 2 )
by harmonic summation, including the singular points. The exponential Markov bound at
T − Dn∗ /2 + 4 log T therefore costs O(T −5 ) after both unions. The sampling loss at this threshold
is bounded, and the discarded part exceeds log T with probability tending to zero. This proves
(27).
P
j
j
For j ≥ 1 put mass cj 2 2−j e−2·2 equally at ±e2 , where c j≥1 j 2 2−j = 1. Put the remaining
mass at zero. This gives unit variance and all the asserted moments below exponent one. For
2j ≤ T < 2j+1 the entire jth pair is discarded even at k = n, so Dn∗ ≥ cj 2 . Equation (27) proves
the last assertion of Theorem 1.

9


Scope of the exact checks
The accompanying Lean file proves the rational form of the recursive bounds (21) and (22)
for arbitrary finite binary trees with supplied probabilities, temperatures and nested slope
intervals. It also treats the quadratic temperature budget, integer versions of the packing and
power estimates in (14), and selected Gaussian algebra. Independent rational tests compare
(20) with truncated series and check covariance and counting formulas. The real differentiation,
probability arguments and limit theorems are proved here on paper.
For clarity, the inputs to the tree check include the probabilities at a fixed evaluation point.
For binary weights p, 1 − p, inverse temperature b and slopes x, y, the new curvature term is
c = bp(1 − p)(x − y)2 . The new third derivative terms are
3bp(1 − p)(x − y)(H1 − H2 ) + cb(1 − 2p)(x − y).
The theorem Directions.hierarchy uses these polynomials and a path budget that charges
each node the increase in inverse temperature times its slope interval length. To check the
recursion independently, center each child polynomial Qi (t) of degree three so Qi (0) = 0 and
expand
(
)
b−1 log p exp(bQ1 (t)) + (1 − p) exp(bQ2 (t)) (mod t4 ).
Centering is legitimate because the constant child values have already entered the weights. This
leaves only rational operations for rational data.

References
[1] J. Acosta. Tightness of the recentered maximum of log correlated Gaussian fields. arXiv
1311.2000.
[2] M. Basu Roy Chowdhury and S. Ganguly. Invariance principle for the Gaussian
multiplicative chaos via a high dimensional CLT with low rank increments. arXiv 2502.17412.
[3] V. Bezborodov and N. Gantert. The maximal displacement of radially symmetric branching
random walk in Rd . arXiv 2309.14738.
[4] M. Bramson and O. Zeitouni. Tightness of the recentered maximum of the two dimensional
discrete Gaussian free field. arXiv 1009.3443.
[5] S. Chatterjee. A generalization of the Lindeberg principle. arXiv math/0508519.
[6] N. Cook. Maximum modulus for log correlated polynomials on the circle. Zeros of random
polynomials, AIM Problem Lists, Problem 3.3, 2019 workshop.
[7] J. Ding, R. Roy and O. Zeitouni. Convergence of the centered maximum of log correlated
Gaussian fields. arXiv 1503.04588.
[8] Y. H. Kim and X. Kriechbaum. Absolute continuity of non Gaussian and Gaussian
multiplicative chaos measures. arXiv 2410.19979.
[9] B. Mallein. Maximal displacement of d dimensional branching Brownian motion. arXiv
1504.00597.

10
