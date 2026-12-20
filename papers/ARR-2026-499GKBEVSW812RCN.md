# The logarithmic energy gap for determinantal points on spheres

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-499GKBEVSW812RCN/](https://airr.science/papers/ARR-2026-499GKBEVSW812RCN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-499GKBEVSW812RCN/ARR-2026-499GKBEVSW812RCN-v1.pdf](https://airr.science/papers/ARR-2026-499GKBEVSW812RCN/ARR-2026-499GKBEVSW812RCN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-499GKBEVSW812RCN` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave55
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026499gkbevsw812rcn.v1](https://n2t.net/ark:/77985/a1arr2026499gkbevsw812rcn.v1)

## How to Cite

> Lluis Eriksson (2026). The logarithmic energy gap for determinantal points on spheres. AIRR.SCIENCE, ARR-2026-499GKBEVSW812RCN (v1). https://airr.science/papers/ARR-2026-499GKBEVSW812RCN/

```bibtex
@article{arr_2026_499gkbevsw812rcn,
  author  = {Lluis Eriksson},
  title   = {{The logarithmic energy gap for determinantal points on spheres}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-499GKBEVSW812RCN (v1)},
  url     = {https://airr.science/papers/ARR-2026-499GKBEVSW812RCN/},
}
```

## Abstract

How close can a determinantal sample come to minimizing logarithmic energy? With unrestricted intensity the infimum of the expected excess is zero. On the unit sphere in three dimensional space, if the relative entropy of the normalized intensity with respect to uniform area is at most D, the infimum is comparable to N e^-D, uniformly in N 2 and D 0. For uniform intensity we place the least expected gap per point asymptotically between 0.415 and 0.462 in the ordered convention. The lower estimate uses fifteen positive definite tests. A separate argument gives an exponential bound on the probability of sublinear excess. In every fixed dimension a positive fraction of the intensity at bounded density costs order N in logarithmic energy. We also obtain the corresponding order N^1+s/d for integrable Riesz interactions.

## Full Text

AIRR.SCIENCE · ARR-2026-499GKBEVSW812RCN v1 [Mathematics] 19 Dec 2026

The logarithmic energy gap for
determinantal points on spheres
Lluis Eriksson
Abstract
How close can a determinantal sample come to minimizing logarithmic energy? With
unrestricted intensity the infimum of the expected excess is zero. On the unit sphere in three
dimensional space, if the relative entropy of the normalized intensity with respect to uniform
area is at most D, the infimum is comparable to N e−D , uniformly in N ≥ 2 and D ≥ 0. For
uniform intensity we place the least expected gap per point asymptotically between 0.415
and 0.462 in the ordered convention. The lower estimate uses fifteen positive definite tests.
A separate argument gives an exponential bound on the probability of sublinear excess. In
every fixed dimension a positive fraction of the intensity at bounded density costs order N
in logarithmic energy. We also obtain the corresponding order N 1+s/d for integrable Riesz
interactions.

1

The role of intensity

In Problem 5.2 of the AIM list on Riesz potentials, Carlos Beltrán asks for a lower estimate on
the difference between expected determinantal logarithmic energy and the minimum [1]. We
study fixed counts on the sphere, as in the spherical ensemble [2] and the harmonic ensemble
[3]. The distinction between a restriction on the intensity and symmetry of the entire kernel is
important. Our results allow complex projections and impose no invariance on the kernel or the
joint law.
Write σ for probability area on the unit sphere S d , r(x, y) = |x − y| for chordal distance and
N ≥ 2 for the number of points. Use natural logarithms and count ordered pairs. Define
V0 (r) = − log r,

Vs (r) = r−s

Es (X) =

(0 < s < d),

X

Vs (r(x, y)).

x̸=y∈X

Write Ms for the deterministic minimum over N points on the same sphere and Gs = EEs − Ms .
A determinantal sample here has a Hermitian projection kernel of rank N on L2 (σ). Its intensity
µ and relative entropy are
Z

dµ = N ρ dσ,

D(ρ) =

ρ log ρ dσ.

Thus ρ = 1 means uniform intensity. We allow infinite expectations.
Theorem 1. On S 2 , put AN (D) = inf D(ρ)≤D G0 and BN (B) = inf ρ≤B G0 . For B = eD ≥ 1,
2−41 N/B ≤ AN (D) ≤ BN (B) ≤ 64N/B,

BN (B) ≥ 2−29 N/B.

(1)

For B ≥ 64 the upper bound can be replaced by N/B.
Theorem 2. With uN = AN (0)/N = BN (1)/N ,
231
83
< lim inf uN ≤ lim sup uN <
.
N →∞
200
500
N →∞
Theorem 3. Fix d ≥ 1, 0 ≤ s < d, B < ∞ and α > 0. If
Z

ρ dσ ≥ α,

(2)

{ρ≤B}

then Gs ≥ c(d, s, B, α)N 1+s/d for all sufficiently large N , with c > 0. Uniform intensity attains
this order. In particular every sequence with Gs = o(N 1+s/d ) puts all but a vanishing fraction of
its intensity on sets of vanishing area.
1


Without any intensity restriction the best lower bound is zero at each N . Take disjoint small
caps about the points of a minimizer. An orthonormal family consisting of one smooth bump
in each cap gives a smooth projection. Expansion of the determinant gives one independent
draw per cap. As the radii shrink the energies converge uniformly to the minimum. The same
construction explains why convergence of normalized intensities to area in the weak sense alone
cannot suffice on S 2 for the logarithm. Indeed logarithmic minimizers equidistribute, as also
follows from the truncation argument below.
Theorems 1 and 3 give sharp orders. We do not identify the optimal coefficient in Theorem 2
or assume a conjecture on the shape of the optimal configurations. In particular the comparison
concerns the distance to the deterministic optimum, a different question from the comparison
between isotropic projections in [3]. The three lower bounds use different arguments. The
first converts motion of a configuration into information about the intensity. The second uses
positivity of the squared kernel. The last compares each sample to a randomized alteration with
exactly the same intensity.

2

Moving many points in one complex variable

In this section d = 2. Identify S 2 with the complex projective line, representing a point x by a unit
column ax ∈ C2 . The map (z, w) 7→ (2ℜ(z w̄), 2ℑ(z w̄), |z|2 − |w|2 ) gives r(x, y) = 2| det(ax , ay )|.
Complete ax to a unitary frame (ax , bx ), chosen measurably. Define
fx (y) = √

det(bx , ay )
,
N det(ax , ay )

X

Fx =

fx (y),

q(v) = min(1, |v|2 ).

y∈X\{x}

Expansion of two determinants gives
p

|fx (y)| =

4 − r(x, y)2
√
,
N r(x, y)

|fx (y) − fx (w)| = √

2r(y, w)
.
N r(x, y)r(x, w)

(3)

Lemma 4. Every configuration of distinct points satisfies
X

q(Fx ) ≤ 20(E0 (X) − M0 ).

x∈X

√
Proof. Join points at distance at most 1/(2 N ). Let e count the edges. Choose one endpoint
per edge and take the union of the chosen vertices. √
Move them sequentially by replacing the
original column ax by the normalization of ax + zbx / N , where z is uniform on the unit circle
independently at each step. For each incident pair the mean increase of the log distance is
log+ |fx (y)| − 12 log(1 + 1/N )
by the circle mean of log |1 + cz|, with y at its current position. At the first move on each edge
the first term exceeds 1 by (3). The cost of the second term per vertex in unordered pairs is at
most 1/2. Consequently the ordered excess L = E0 (X) − M0 is at least e. At most 2L vertices
have a neighbor.
Return to the original configuration. For each isolated vertex choose cx of modulus
min(1, |Fx |)/16 with cx Fx ≥ 0 real, and put cx = 0 elsewhere. Now use one common parameter
z and the columns
√
Ax (z) = ax + zcx bx / N .
√
Q
For |z| ≤ 1 the associated points move by at most 1/(8 N ), so P (z) = {x,y} det(Ax (z), Ay (z))
has no zero on the closed disk. Fix either orientation in each factor. Its logarithmic derivative at
P
zero is x cx Fx . Averaging log |P (eit )/P (0)| against (1 + cos t) dt/(2π) gives half the real part of
this derivative by the power series of the analytic logarithm. Normalization of the columns now
yields
X
X
X
15
L≥
cx Fx − (N − 1)
log(1 + |cx |2 /N ) ≥
q(Fx ).
256 x isolated
x
x
Use 2 + 256/15 < 20.
2


3

A local test for the fluctuation of a sum

We recall the finite projection identities used
√ below. Change reference measure from σ to µ by
dividing each projection basis function by N ρ. Outside the µ null set of zero density the new
kernel K has
K(x, x) = 1. Its values are inner products of unit evaluation vectors v(x) ∈ CN
R
satisfying vv ∗ dµ = I. Correlation densities relative to µ are Gram determinants. Given a list
Z of k distinct points in the sense of reduced Palm conditioning, the remaining process has the
projection obtained by deleting the span of their evaluation vectors. Indeed division of the joint
determinants by the Gram determinant on Z gives precisely this Schur complement. Exceptional
singular lists have zero factorial measure. These statements also follow by integrating the ordered
joint density det K[X]/N ! using orthonormality. In particular
Px (z, w) = K(z, w) − K(z, x)K(x, w),

kx (z) = Px (z, z) = 1 − |K(z, x)|2

(4)

describe the remaining process seen from x, and integrating its expectations against dµ(x) gives
expectations summed over x ∈ X. We use standard finite projection terminology as in [4]. In the
usual positive contraction formulation fixed count forces a projection, since the count variance is
the sum of λ(1 − λ) over the eigenvalues.
P

Lemma 5. For a projection process with kernel P relative to µ, letRRF = y f (y) with f any finite
measurable complex function. If S is a set of ordered pairs with S |P (z, w)|2 dµ(z) dµ(w) ≤ L,
L ≥ 1, then
ZZ
24L Eq(F ) ≥

q(f (z) − f (w))|P (z, w)|2 dµ(z) dµ(w).

(5)

S

Proof. Identify C with R2 . For a frequency ξ, the characteristic function ϕ(ξ) of F is the
determinant of the compression A of multiplication by eiξ·f to the projection range. This follows
by expanding the two basis determinants in the density and integrating each variable. The
matrix is a contraction. The trace
∗

T = tr(I − A A) =

ZZ

(1 − cos(ξ · (f (z) − f (w))))|P (z, w)|2 dµ(z) dµ(w)

dominates its restriction TS . The product of the eigenvalues of A∗ A is at most 1/(1 + T ), by
multiplying 1 − u ≤ 1/(1 + u) for their defects u. Since 0 ≤ TS /L ≤ 2,
2(1 − ℜϕ) ≥ 1 − |ϕ|2 ≥ TS /(3L).
2

Average over a standard Gaussian frequency. Use q(v)/4 ≤ 1 − e−|v| /2 ≤ q(v). The proof
requires no integrability of the untruncated force. Values at a fixed singular point can be assigned
arbitrarily when µ has no atoms.

4

Two radii and an entropy bound

For z ∈ S 2 take the least chordal radii h(z), R(z) at which the closed caps have µ masses 1/2
and 2 respectively. The cap masses are continuous in radius by absolute continuity. Set
H = N h2 /4,

T = N R2 /4,

U = 1 + T,

b = H/U 2 ,

dν = dµ/N.

These definitions use the area formula σ(B(z, r)) = r2 /4 for 0 ≤ r ≤ 2.
Lemma 6. For any x, the set Zx = {z : r(x, z) ≤ R(z)} has µ mass at most 32. Moreover
Z

U dν ≤ 33,

σ{H ≤ t} ≤ 2t,

3

Z

b dµ ≤ 122880G0 .

(6)


Proof. Restrict the directions (z − x)/|z − x| to a cone of half angle π/6. For two such points
the distance between them is no greater than the larger distance to x by the cosine rule. Thus
the points of Zx in this cone have mass at most 2. Indeed take a farthest one, or pass up to
the supremal distance from below, using that a sphere about
x has zero µ mass. A uniform
√
random cone contains each direction
with
probability
(1
−
3/2)/2
> 1/16, proving the assertion.
R
Integrate over
p dσ(x) to get T dν ≤ 32. For the second bound, at each center with H ≤ t a cap
of radius 2 t/N contains mass at least 1/2. The mean mass of these caps over all centers is at
most t.
For the last bound apply Lemma 5 to (4) and fx with L = 32 and
Sx = {(z, w) : z ∈ Zx , r(z, w) ≥ h(z)}.
The row integral of |Px (z, w)|2 is kx (z) ≤ 1. Since |Px (z, w)|2 ≤ kx (z)kx (w), at least kx (z)/2
remains after the exclusion of the small cap. For a = r(x, z) ≤ R, l = r(z, w) ≥ h, we have
√
2l
2h
H
√
≥√
≥
.
2T
N a(a + l)
N R(R + h)
Thus (3) gives q(fx (z) − fx (w)) ≥ b(z)/4. Integrating (5) gives
192 · 32 E

X

q(Fx ) ≥

Z

Z

kx (z) dµ(x) dµ(z) ≥

b(z)

Z

b dµ.

B(z,R(z))

x

The inner mass starts at two and loses at most one by the projection identity. Apply Lemma
4.
Put η = b dν > 0. For W = U −4 exp(−b/η) we have W ≤ min(1, (η/H)2 ) since t2 e−t ≤ 1
for t ≥ 0. Layer integration and (6) give
R

Z

W dσ ≤

Z 1

2ηu−1/2 du = 4η.

0

Nonnegativity of relative entropy with respect to the normalized weight W and concavity of the
logarithm yield
D(ρ) ≥

Z

log W dν − log

Z

W dσ ≥ −4 log 33 − 1 − log(4η).

Hence N e−D(ρ) ≤ 12 · 334 · 122880G0 < 241 G0 for finite entropy. Under ρ ≤ B we also have
H ≥ 1/(2B), so η ≥ 1/(2B · 332 ) by convexity. This proves both lower estimates in (1).

5

Constructions on the two dimensional sphere

Write I = 1/2 − log 2 for the log energy of probability area, obtained by integration in the squared
chord. We include the disk argument for the known lower constant of Lauritsen and Beltrán and
Lizarte [5].
M0 ≥ IN 2 − 12 N log N + (log 2 − 3/4)N.
(7)
Replace each
√ column a by the normalization of a + zb for z uniform in the planar disk of
radius 1/ N . Put m = E log(1 + |z|2 ) ≤ 1/(2N ). By successive circle means, each distinct
pair increases in expected energy by at most m. The energy within one probability disk is
1
2 log N − log 2 + 1/4 + m. Indeed for independent uniform points in the unit disk the mean log
distance is the mean log of the larger radius, namely −1/4. The sum of the N disk laws has
energy at least N 2 I. For this last fact one can expand
− log r = − log 2 + 12

X (1 − r 2 /4)j
j≥1

4

j

.


Each summand is positive definite by tensor powers of (1 + x · y)/2 and has constant potential
against area. Apply positivity to the difference from uniform area and then monotone convergence.
Collecting the disk terms proves (7). Also, the normalized energies of minimizers tend to I, using
independent uniform points for the upper bound. Each fixed truncation passes to weak limits of
the empirical laws since its diagonal contributes O(1/N ). Equality forces all polynomial moments
of the limit to agree with area by the same tensor expansion, proving the equidistribution
assertion.
√
If B ≥ 64, use independent uniform draws on the caps of radius 2/ BN about minimizing
points. The edge argument of Lemma 4 makes these caps disjoint up to area zero. Their
normalized indicators yield a projection with ρ ≤ B. In the preceding chart, |z|2 /(1 + |z|2 ) is
uniform on [0, 1/(BN )]. Therefore the mean normalization cost per ordered pair is at most
1/(2(BN − 1)), by − log(1 − u) ≤ u/(1 − u). The total cost is at most N/B.
Assume now that ρ = 1. Under the map q = N r(x, y)2 /4 denote by pN (q) dq the image of
N |K(x, y)|2 dσ(x)
dσ(y), with K relative to µ. Since q is uniform on [0, N ] under two area draws,
R
0 ≤ pN ≤ 1 and pN = 1. The pair density gives
(

EE0 = IN

2

− 12 N log N + N

log 2 + 21

)

Z N

pN (q) log q dq .

(8)

0

The spherical ensemble [2, Theorem 1.3] has pN (q) = (1−q/N )N −1 . Indeed take the unit columns
⊗(N −1)
ax
in the symmetric tensor space. Their mean outer product is IN /N by integration of
the phase and the binomial masses overR a uniform squared coordinate. Squaring their inner
P
products gives the stated density. Here pN log q = log N − N
j=1 1/j, by integrating the beta
density. With (7) this gives G0 ≤ 3N/4 and lim sup uN ≤ 3/4 − γ/2 < 231/500, where γ is
Euler’s constant. This finishes Theorem 1, since ρ ≤ B implies D(ρ) ≤ log B.

6

Fifteen tests for uniform intensity

Dropping all constraints except mass and 0 ≤ pN ≤ 1 in (8) gives the lower bound −1 on the log
moment by filling [0, 1]. We improve it to −2/3 asymptotically. The improvement comes from
the positive definiteness of |K|2 , even though K need not be zonal.
Let Pj be the Legendre polynomial with Pj (1) = 1. By the spherical harmonic addition
formula, Pj (x · y) is a Gram kernel with unit diagonal. Multiplication by |K|2 preserves this
property by taking tensor products. Consequently
Z N

pN (q)Pj (1 − 2q/N ) dq ≥ 0,

|Pj | ≤ 1 on [−1, 1].

(9)

0

√
For fixed t > 0 take j = ⌊ tN ⌋. On every compact interval in q the polynomials converge
uniformly to
X (−tq)k
√
J0 (2 tq) =
.
2
(k!)
k≥0
Indeed Rodrigues’ formula gives the coefficients of (−q)k /(k!)2 as (j + k)!/((j − k)!N k ) through
k = j. These tend to tk and are at most (4t)k .
t
ct

5
2184

6
1872

9
52

12
3257

15
2489

20
1702

25
3661

t
ct

40
2832

50
2809

64
2334

80
1572

100
981

124
389

150
101

32
2555

√
P
Set β = 321/1000, G(u) = t (ct /1000)J0 (2 t u) and GN (q) equal to the analogous combination
of the polynomials in (9). With [v]− = min(0, v), we get
Z

pN (q) log q dq ≥ β +

Z N
0

5

[log q − β − GN (q)]− dq.

(10)


The integrand vanishes above exp(β + ct /1000) and is dominated near zero by | log q| plus a
constant. The right side converges to the expression in the next lemma, independently of the
projection.
P

Lemma 7. The displayed integers satisfy
Z ∞

698013614117257
2
>− .
1048576000000000
3
0
√
Proof. Here are the details of the integer certificate. First, |J0 (x)| ≤ 1/ x for x ≥ 1. Indeed
√
w = xJ0 (x) satisfies w′′ + (1 + 1/(4x2 ))w = 0 by the series. The quantity w′2 + (1 + 1/(4x2 ))w2
decreases and starts below one at x = 1 by alternating
q √ sums through indices four and five for
P
ct /(1000 2 t) < 10 even with the inner square root
J0 (1) and −J0′ (1). The table gives
rounded down. Hence for u ≥ 16, G(u) ≤ 5/2 < 2 log u − β.
P
′′
Write
√ L(u) = 2 log u − β − G(u). We have |G | ≤ 2 tct /1000 < 1994 by averaging
cos(2 t u cos θ) over the circle, a representation obtained immediately by the power series. In
the following table use mesh width 1/m and truncate the series in u2 at the even index n. An
active interval has a strictly negative lower contribution.
β+

2u[2 log u − β − G(u)]− du ≥ −

Interval

m

n

Cells

Active

[0, 3]
[3, 6]
[6, 16]

1024
128
64

120
220
560

3072
384
640

1018
0
0

On each row the omitted alternating tail starts negative and decreases in absolute terms since
(n + 2)2 ≥ 150u2 . The following recurrences specify the certificate completely. Put S = 109 .
1. At a positive node u = i/m, write u = 2k v with 1 ≤ v < 2. Lower bound S log u by k times
693147180 for k ≥ 0 or 693147181 for k < 0, plus
⌊
X
j=1,3,...,17

2S
j

(

v−1
v+1

)j ⌋

.

Call the result li . The two bounds on S log 2 follow from the same odd series through 47
with a geometric tail.
2. With F = (n!)2 , start x = 0 and for j = n, n − 1, . . . , 0 replace it by
x ←− (−1)j

F X j ⌈ 2 2⌉
ct t + xi /m .
(j!)2 t

The lower endpoint value in units 1/S is vi = 2li − Sβ − ⌈Sx/(1000F )⌉ by monotonicity of
the recurrence.
3. On [(i − 1)/m, i/m] for i > 1, subtract from both endpoint integers
⌉

⌈

1994S + ⌊2Sm2 /(i − 1)2 ⌋ + 1
ei =
.
8m2
The resulting chord is a lower bound for L after division by S, by the second derivative
interpolation error. Clip each lowered endpoint above at zero to obtain a,
b. Concavity of
(
[ · ]−) permits this chord for the clipped function. Its integral against 2u is (3i − 2)a + (3i −
1)b /(3m2 S).
4. For the first cell integrate 2 log u − β − ct /1000 exactly, lowering the endpoint logarithm
P
as above. This gives (2l1 − S − Sβ − S ct /1000)/(m2 S).
P

6


The first row sums to −1034606510117257/1048576000000000. Adding β proves the assertion.
The accompanying file verify.py implements these recurrences.
By [6, Theorem 1.5], the deterministic linear coefficient exists and is at most
√
C∗ = 2 log 2 + 12 log(2/3) + 3 log( π/Γ(1/3)).
Only this upper bound is needed. Equations (8) and (10) give lim inf uN ≥ log 2 − 1/3 − C∗ >
83/200, completing Theorem 2. For reproducible comparisons, π < 355/113 and Γ(1/3) >
2.678938 suffice. The latter follows by integrating the Taylor polynomial through degree 121 in
P
3
−x3 for 3e−x from zero to three. For the other endpoint use γ ≥ 512
j=1 1/j − log 513.

7

An exponential lower tail for the energy

The comparison in Theorem 2 concerns expectations. A different argument shows that exceptional
samples with small excess have exponentially small probability. This also identifies the largest
possible order of the minimum spacing under uniform intensity.
2
Proposition 8. Suppose ρ =
Ya for the number of unordered pairs at distance
√ 1 on S . Write
at most a. For 0 < a ≤ 1/(2 N ) set ba = 2−28 N 3 a4 . Then

Pr(Ya ≤ ba ) ≤ e−ba ,

Pr(E0 − M0 ≤ 2−32 N ) ≤ exp(−2−32 N ).

In particular for tN → ∞ the probability of minimum distance above tN N −3/4 tends to zero. The
spherical ensemble attains the scale N −3/4 by [2, Corollary 1.6].
Proof. Put D(x, y) = 1 − |K(x, y)|2 . This is half the squared Hilbert Schmidt distance of the
two rank one projections onto the evaluation lines. Define
C(θ) = N

2

ZZ

D(x, y) dσ(x) dσ(y).
∠(x,y)≤θ

Subdivide a shortest great circle arc into m equal steps. By Cauchy and Schwarz, D at the
endpoints is at most m times the sum over steps. After averaging the arc over rotations, each step
has the uniform pair law at the reduced angle. Integrate the original angle u against 12 sin u du.
The substitution u = mv and sin(mv) ≤ m sin v on this range give
C(θ) ≤ m4 C(θ/m)

(0 ≤ θ ≤ π).
p

Values
√ on null sets do not matter since all the angles are integrated. Take θ = 2 arcsin 2/N ≤
5/ N , so that√the cap has area 2/N and C(θ) ≥ N by the projection identity. With m =
⌈4θ/a⌉ ≤ 32/(a N ) we obtain EYa/4 ≥ 2−21 N 3 a4 .
Choose a maximal packing of centers at chordal separation at least a. The caps of radius
a cover, so the caps of radius a/4 occupy at least 1/16 of the sphere in area. After a uniform
rotation of the packing any pair at distance at most a/4 has probability at least 1/16 of lying
together in one cap of radius a/2, by considering its first endpoint. These latter caps are disjoint
up to null sets. Fix a rotation attaining at least this fraction in expectation over the process.
Let Z count those latter caps with at least two points. In each, the probability of exactly two
is at least half the expected number of internal pairs, by the Palm void estimate since the cap
mass N a2 /16 is at most 1/2. Thus EZ ≥ 4ba . Negative association of counts in disjoint sets [7,
Theorem 3.7] applies to a finite rank projection on the compact sphere. It also bounds products
of nonnegative decreasing functions by the product of means, by negating both functions in the
covariance bound and then inducting. Hence
Ee−Z ≤

Y(

)

1 − (1 − e−1 ) Pr(X(Bj ) ≥ 2) ≤ e−EZ/2 ,

j

where Bj are the disjoint caps. Now Ya ≥ Z, so Markov’s inequality proves the first assertion.
The second follows at the largest a by the edge estimate in Lemma 4.
7


8

The cost of diffuse intensity in every dimension

We prove Theorem 3. There are two ways for a local sample to waste energy. It can contain a
very close pair. Alternatively, its points can move almost independently inside small sets. In the
latter case one can couple two of the positions more efficiently. To perform many alterations at
once we will use a covariance estimate.
Set ℓ = N −1/d and use the scaled interaction
V (x, y) = Vs (r(x, y)/ℓ).
Work with unordered pairs until the end of this proof. The excess in these units is Gs /(2N s/d ),
also for s = 0 since the additive constant cancels. We can suppose the expectation is finite.

Windows and their interaction
A window A is a measurable region in the sphere. The law of the restriction to it is a probability
on finite configurations. Total variation norm here means the full variation mass of a signed
measure.
Lemma 9. If A, B are disjoint windows of µ mass at most one each, the joint law of their
restrictions differs from the product of those laws in variation norm by at most
72e

4

Z Z

|K(x, y)|2 dµ(y) dµ(x).

A B

Proof. For lists of k, l points let C be the rectangular block of their Gram matrix. Multiply
C, C ∗ by the same real t in [0, 1]. This interpolates between Gram matrices with unit diagonal.
Every square minor has modulus at most one by Cauchy and Schwarz on exterior powers. The
derivative of the determinant at zero vanishes. By multilinearity its second derivative is bounded
P
in absolute value by (2 |Cij |)2 . Thus the difference of the two correlation densities is bounded
P
by 2kl |Cij |2 , vanishing when either list is empty.
Integrate a test of absolute value at most one. For each configuration expand the test as
the sum over its subconfigurations of the alternating subset differences at the empty set. This
is finite inclusion and exclusion. The difference of order (k, l) has modulus at most 2k+l , and
its expectation as a sum over subconfigurations uses the correlation density divided by k!l!.
Integrating the preceding bound, the coefficient of the stated double integral is at most


2

X 2k k 2

k≥1

k!

2
 = 72e4 .

This proves the claim.
Fix p > 1 with sp < d and write θ = 1 − 1/p. On the ball r(x, z) < ℓ put J(x, z) = |V (x, z)|,
and put J = 0 outside. There is a set G ⊂ {ρ ≤ B} with
µ(G) ≥ αN/2,

Z

J(x, z)p dµ(z) ≤ C0

(x ∈ G).

(11)

Indeed the integral of J p in dσ(x) is O(ℓd ) uniformly in z by polar integration. Use µ ≤ BN σ on
the indicated density set, Fubini, and Markov’s inequality. Constants in this section may depend
on d, s, B, α.
In any block of diameter at most D0 ℓ, for x, y ∈ G and a signed density a with |a| ≤ C, we
have
Z
(
)
(V (y, z) − V (x, z))a(z) dµ(z) ≤ C1 ∥a∥1 + ∥a∥θ1 .
(12)
R

Here and below ∥a∥1 = |a| dµ. The difference is bounded by J(x, z) + J(y, z) plus a constant
depending on D0 , s. For the logarithm this uses the ratio of the two distances when both exceed
8


ℓ, and the bound (1 + D0 )ℓ on the larger one otherwise. Apply Hölder’s inequality. The constant
C1 can also depend on C, D0 .
We record the effect of conditioning on the entire contents of a small window W of mass
m ≤ 1/4. For a fixed list Z of one or two points, let DZ be the orthogonal projection onto
their evaluation span and set dZ (z) = v(z)∗ DZ v(z). Given these points, forbidding every further
point of W has probability at least 1 − m by the Palm first moment. Given both conditions the
intensity of the remaining process, extended by zero inside W , has density
1 − dZ + aZ ,

0 ≤ dZ ≤ 1,

Z

dZ dµ = |Z|,

|aZ | ≤ 1,

∥aZ ∥1 ≤ 2m.

(13)

Indeed restrict a Palm orthonormal basis to the complement of W . Its Gram matrix is I − H,
with H positive and tr H ≤ m. The restricted determinant density, after normalization, is
the projection onto that restricted span by a change of basis. In its diagonal formula the
matrix (I − H)−1 lies between I and I/(1 − m). The diagonal can only increase outside, exactly
compensating the mass removed inside. This proves (13). Also
Z

|dZ − dZ ′ | dµ ≤ tr |DZ − DZ ′ |

(14)

by the resolution of the identity.

Many separated blocks
Choose a fixed large L0 . A maximal L0 ℓ separated set has at most Cd N/Ld0 centers by disjoint
caps of half the radius. Its nearest center cells have diameter at most D0 ℓ with D0 = 2L0 . Choose
L0 so that cells with less than four units of G mass together contain at most αN/4 of that mass.
Each cell has at most Cd′ BLd0 units by its area. Thus a positive multiple of N cells have at least
four. Keep a positive multiple with mutual distance at least ℓ, by greedy selection and the same
cap packing bound on the number of nearby centers. All these estimates hold for large N .
In each retained block consider alterations which read only the points in a window W inside
the block with µ(W ) ≤ 1/4. They replace at most two of those points by the same number in
the block. The signed change δ in the counting measure must have mean zero. We consider only
rules with finite expected energy after the change, and include doing nothing. Call the supremum
of the expected decrease, for this block altered alone, its gain.
Suppose along a sequence the total expected excess in scaled units is o(N ). Some retained
block must then have gain tending to zero. To see this, choose one rule per block and use
independent coins of probability a to activate them, with independent auxiliary randomness. For
the unthinned changes δi the expected decrease is the sum of the individual decreases times a,
less
X ZZ
2
a
E
V (x, y) dδi (x) dδj (y).
(15)
i<j

The oscillation of V across two blocks is bounded by a constant since their distance is at least ℓ.
Subtract a constant on this product, using that each change has total mass zero. The resulting
integral is bounded since ∥δi ∥TV ≤ 4, and its expectation under independent
restrictions is zero
RR
by the mean condition. Lemma 9 bounds the sum in absolute value by C |K|2 dµ dµ = CN .
If all gains were bounded below by a fixed positive number along a subsequence, choosing rules
realizing half that bound and then a small fixed a > 0 would save a positive multiple of N , a
contradiction.

The block with vanishing gain
Follow such a block along the sequence. In the block use only subsets of G as windows. On the
scale ℓ their masses are bounded by CB times the dth power of their diameter in scaled units.

9


Lemma 10. There is a fixed r0 > 0 such that for every sequence of subsets A of the good part
of the block of diameter at most r0 ℓ,
Z

(

1 − |K(x, y)|2 dµ(x) dµ(y) −→ 0.
)

A2

Proof. Choose a0 > 0 small enough that no ball of radius 2a0 ℓ contains even one unit of good
mass. Require r0 < a0 and µ(A) ≤ 1/8 by the diameter bound. For nonempty A select another
set B ′ of good mass 1/8 at distance at least a0 ℓ from A. This is possible by nonatomicity. Read
the union window, with a fair coin deciding which of the following two events to use.
On the first branch require exactly two points in A, choose one of them uniformly and call
its conditional law λ. On the second require exactly one point in B ′ and call its conditional law
τ . The probabilities of the two events, before the coin, are at least
(1 − µ(A)) 21

Z

(1 − |K|2 ) dµ dµ,

(1 − µ(B ′ ))µ(B ′ ),

A2

respectively. This follows by the factorial moment formula and the void probability preceding (13).
If the first event is null there is nothing to prove. Thin the more frequent branch independently to
equalize the two accepted probabilities. On the first replace the selected point by an independent
draw from τ , on the second replace the single point by an independent draw from λ. The mean
change is zero.
On the first branch the saving on the pair is at least Vs (r0 ) − Vs (a0 ). For interactions with
the remaining points use (13) with W = A on the first branch and W = B ′ on the second. The
parts with density one cancel in expectation since the moves are reversed in law. Each remaining
error is bounded by a constant independent of r0 by (12) and (13). The rules have finite costs
since the resampled laws are absolutely continuous on G, (11) controls local interactions, and
outside the local ball the kernel is bounded for fixed N . Choose r0 small enough for a net saving
of at least one per pair of accepted events. Vanishing gain now forces the asserted integral to
vanish.
Rotate the block center to the north pole and use coordinates u equal to the first d coordinates
divided by ℓ. On this bounded coordinate set scaled distances converge uniformly to Euclidean
distances, with ratio tending uniformly to one off the diagonal. The images of good mass have
bounded densities by the graph area formula. Pass to a weak limit λ on a compact box. It has
bounded density and mass at least four.
Partition the box into finitely many small cubes with null boundaries and scaled diameter
eventually below r0 . For the preimages of these cubes intersected with the good part, the integral
of 1 − |K|2 over their entire union squared is at least m2 − m if the total good mass is m, by
the projection identity. Cubes of limiting mass zero contribute o(1) and the diagonal cubes
contribute o(1) by Lemma 10. Thus on a subsequence there are two distinct cubes A, B ′ of
positive limiting mass with mean 1 − |K|2 on their product at least 1/2. Here and below we use
the same letters for the corresponding sets of good points.
Within each cube all but o(1) mass has evaluation vectors approaching a single line uniformly.
Indeed the squared Hilbert Schmidt distance of vv ∗ , ww∗ is 2(1 − |v ∗ w|2 ). Choose a representative
by averaging and apply Markov’s inequality with a threshold tending to zero sufficiently slowly.
Discard these exceptions. On the remaining product the two lines are uniformly transverse, with
1 − |K|2 ≥ 1/4 eventually. Furthermore, for any two pairs Z, Z ′ from this product,
sup tr |DZ − DZ ′ | = o(1).

(16)

Z,Z ′

Indeed after adjusting phases each column is uniformly close to its representative, and for the
two column matrix M the projection M (M ∗ M )−1 M ∗ varies uniformly continuously under this
perturbation. The Gram inverses are uniformly bounded and the differences have rank at most
four.
10


Coupling the two positions
Choose two distinct support points u0 , u1 in the interior of the first cube for its limiting mass,
and v0 , v1 in the interior of the second, so that for Cij = Vs (|ui − vj |) one has
C00 + C11 − C01 − C10 > 0.
Indeed the difference of the two potentials of u0 , u1 has nonzero gradient away from these points.
For the logarithm the map w 7→ w/|w|2 is injective, and for s > 0 use w/|w|s+2 . Its level sets
have zero volume. Exchange the two labels in the second cube if necessary.
Choose disjoint small balls about the four points inside their cubes. For the actual scaled
interaction the displayed difference stays above a fixed δ > 0 throughout the four balls for
all large N . Take equal positive µ masses b in each ball from the surviving sets, possible for
every sufficiently small fixed b by weak convergence. Write Ui , Vi for these pieces, U = U0 ∪ U1 ,
V ′ = V0 ∪ V1 and W = U ∪ V ′ , with 4b ≤ 1/4.
Require one point in U and one in V ′ and no other in W . The joint subprobability density on
U × V ′ is the pair determinant times the Palm void probability, hence at least (1/4)(1 − 4b) > 1/8.
Accept with probability equal to 1/8 divided by this density. On acceptance the old pair has the
product law of normalized restrictions. Draw a new pair independently of the old one, using the
two off diagonal rectangles with equal probability and independent normalized positions inside
each. The two marginals have not changed. The expected saving on the internal pair is at least
δ/4 by averaging the displayed difference.
For the other interactions use (13) with this W . Replace dZ by that of one fixed representative
pair. The resulting common density contributes zero mean change by the equality of marginals.
By (14) and (16) the error density has absolute value bounded by two and integral of its modulus
at most 8b + o(1). Applying (12) to the two moves bounds the error by less than δ/8 if b is first
chosen sufficiently small and N then sufficiently large. All costs are integrable as in Lemma 10.
Acceptance has probability b2 /2, contradicting vanishing gain. This proves the lower bound in
Theorem 3.

Order and concentration
For completeness write Is for the energy of probability area. The classical bounds used here are
also treated in [8]. We give the short order argument. In the expansion used for (7) truncate at
m = ⌈N 2/d ⌉. For s > 0 use instead
2−s

X (s/2)(s/2 + 1) · · · (s/2 + j − 1)
j≥0

j!

(1 − r2 /4)j

with empty product one. The area integral of the power is Od ((j + 1)−d/2 ) by polar integration.
The positive degree coefficients are Os (j s/2−1 ) in both cases by the gamma ratio estimate. Thus
the tail costs O(N 1+s/d ) after multiplication by N 2 . Positivity of the truncation and removal of
its diagonal give
N
Ms ≥ N 2 Is − 1{s=0} log N − O(N 1+s/d ).
d
Use an equal area partition into N sets of diameter Od (ℓ) [9]. Their normalized indicators yield
independent uniform draws on the cells, a projection with uniform intensity. Its mean energy is
N 2 Is less the sum of the energies of the N cell probability laws. Each such energy is at least
(log N )/d − Od (1) for the logarithm and is nonnegative otherwise. This gives the matching order
upper bound.
Finally, a smaller order excess forces ν{ρ ≤ B} → 0 for every fixed B. Taking B → ∞
sufficiently slowly gives the last assertion of Theorem 3 since σ{ρ > B} ≤ 1/B. On S 2 Lemma 6
is more explicit. For example, at least half the intensity lies where U ≤ 132 and b ≤ 4η, a set of
area at most 8 · 1322 η. The dependence in (1) and this concentration statement arise from local
fluctuations of the points, without a classification of deterministic minimizers.
11


References
[1] C. Beltrán. Problem 5.2 in Minimal energy problems with Riesz potentials, AIM Problem Lists, section
on determinantal point processes. Workshop list.
[2] K. Alishahi and M. Zamani. The spherical ensemble and uniform distribution of points on the sphere.
Electron. J. Probab. 20 (2015). arXiv 1407.5832.
[3] C. Beltrán, J. Marzo and J. Ortega Cerdà. Energy and discrepancy of rotationally invariant
determinantal point processes in high dimensional spheres. J. Complexity 37 (2016). arXiv 1511.02535.
[4] J. B. Hough, M. Krishnapur, Y. Peres and B. Virág. Zeros of Gaussian Analytic Functions and
Determinantal Point Processes. AMS, 2009, Chapter 4.
[5] C. Beltrán and F. Lizarte. A lower bound for the logarithmic energy on S 2 and for the Green energy
on S n . Constr. Approx. (2023). arXiv 2205.02755.
[6] L. Bétermin and E. Sandier. Renormalized energy and asymptotic expansion of optimal logarithmic
energy on the sphere. Constr. Approx. 47 (2018). arXiv 1404.4485.
[7] R. Lyons. Determinantal probability. Basic properties and conjectures. Proceedings of the International
Congress of Mathematicians, Seoul (2014), volume IV. arXiv 1406.2707.
[8] C. Beltrán, C. Giannitsi, D. P. Hardin and R. W. Matzke. Asymptotics for Riesz and logarithmic
energy on compact submanifolds. arXiv 2612.00172 (2026).
[9] G. Gigante and P. Leopardi. Diameter bounded equal measure partitions of Ahlfors regular metric
measure spaces. arXiv 1510.05236.

12
