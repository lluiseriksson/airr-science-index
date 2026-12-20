# Brownian excursions with prescribed area

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7NSNTNSNNF9XQB52/](https://airr.science/papers/ARR-2026-7NSNTNSNNF9XQB52/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7NSNTNSNNF9XQB52/ARR-2026-7NSNTNSNNF9XQB52-v1.pdf](https://airr.science/papers/ARR-2026-7NSNTNSNNF9XQB52/ARR-2026-7NSNTNSNNF9XQB52-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7NSNTNSNNF9XQB52` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave149
- **AIRR-RATING-1.4 Screening:** 6.86/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267nsntnsnnf9xqb52.v1](https://n2t.net/ark:/77985/a1arr20267nsntnsnnf9xqb52.v1)

## How to Cite

> Lluis Eriksson (2026). Brownian excursions with prescribed area. AIRR.SCIENCE, ARR-2026-7NSNTNSNNF9XQB52 (v1). https://airr.science/papers/ARR-2026-7NSNTNSNNF9XQB52/

```bibtex
@article{arr_2026_7nsntnsnnf9xqb52,
  author  = {Lluis Eriksson},
  title   = {{Brownian excursions with prescribed area}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7NSNTNSNNF9XQB52 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7NSNTNSNNF9XQB52/},
}
```

## Abstract

For a Brownian excursion of duration 2N and area N we find the sharp law of the maximum on the time scale N^2/3. We also compute the probability of reaching height uN^1/3 there for fixed u>0. Exact area conditioning contributes a relative factor (−4u^3/3). The local limits at unit scale are a Ferrari Spohn diffusion in the interior and its entrance law at the ends. We obtain a Gumbel law for the full maximum independent of the limiting area bridge. For ordered excursions with prescribed total area we prove a transition to the Airy line ensemble as the number of paths grows. We compute the limiting total variation distance on an entire observation interval. Two effects contribute independently, a Gaussian bridge correction for the area and a cutoff at distance p in units of the inverse spectral gap for p paths. The latter has a Gaussian shift profile with amplitude 6/e^2 at the center of the transition.

## Full Text

AIRR.SCIENCE · ARR-2026-7NSNTNSNNF9XQB52 v1 [Mathematics] 19 Dec 2026

Brownian excursions with prescribed area
Lluis Eriksson
Abstract
For a Brownian excursion of duration 2N and area N we find the sharp law of the
maximum on the time scale N 2/3 . We also compute the probability of reaching height uN 1/3
there for fixed u > 0. Exact area conditioning contributes a relative factor exp(−4u3 /3). The
local limits at unit scale are a Ferrari Spohn diffusion in the interior and its entrance law
at the ends. We obtain a Gumbel law for the full maximum independent of the limiting
area bridge. For ordered excursions with prescribed total area we prove a transition to the
Airy line ensemble as the number of paths grows. We compute the limiting total variation
distance on an entire observation interval. Two effects contribute independently, a Gaussian
bridge correction for the area and a cutoff at distance log p in units of the inverse spectral
gap for p paths. The latter has a Gaussian shift profile with amplitude 6/e2 at the center of
the transition.

1

The scales in the excursion question

Problem 2.18 of the 2011 AIM workshop on KPZ universality [1] asks about Airy fluctuations
at height and time scales N 1/3 and N 2/3 for a Brownian excursion on [−N, N ] conditioned to
have area N . An October 2026 preprint of Ferudun [4] establishes uniform collapse on that scale,
with a logarithmic upper bound on the maximum in moment norms. The sharp scale was left
open. We determine both the typical extreme on the proposed window and the small probability
of actually seeing a peak of the proposed height.
Use Brownian variance one and write −aj for the zeros of Ai, with 0 < a1 < a2 < · · · . Let D
have generator
Ai′ (x − a1 )
1 2
∂
+
∂x
(x > 0).
2 x
Ai(x − a1 )
We specify either its stationary start, with density proportional to Ai(x−a1 )2 , or its entrance from
zero. Area conditioning throughout uses the continuous disintegration described in Section 3.
Theorem 1. Let e be the excursion in the question and s = 3/(4a1 ). On any interval of length
o(N ) whose distances from both ends tend to infinity, the restricted law of e is within o(1) in
total variation of the stationary law of sD(t/s2 ). On any initial interval of length o(N ) the same
holds with the entrance start, using time from the left endpoint. The reversed statement holds at
the right endpoint.
Let J be any deterministic window of length w = N 2/3 , including an endpoint window, or the
full interval with w = 2N . Write M = maxJ e, C1 = 1/(4π Ai′ (−a1 )2 ) and W = w/s2 . Then
3/2
4
3 (M/s − a1 )+ − log(W C1 )

=⇒ G,

P(G ≤ x) = exp(−e−x ).

(1)

In particular M/(log N )2/3 tends in probability to s/22/3 on the shorter window and s(3/4)2/3
on the full one. For every fixed u > 0,
{

}

P(M ≥ uN 1/3 ) ∼ W C1 exp − 43 (uN 1/3 /s − a1 )3/2 − 43 u3 .

(2)

Agranov et al. [2, Eq. (10) and Appendix C] predicted the interior marginal by a saddle
calculation. Ferrari and Spohn [5] proved process convergence for a bridge above a curved wall.
A parabolic wall implements an exponential weight on the area. An exact constraint introduces
dependence between distant parts of the path. Meerson [8] studied the cost of subinterval area
deviations. We compute the effect on the law of an observed path and on the maximum. In
particular the time of the maximum, as a fraction of the duration, converges to a uniform variable.
1


The limiting location is independent of both the normalized maximum and the cumulative area
fluctuations.
The distinction between an exact constraint and an exponential weight persists for ordered
paths. Gautié and Smith [6, Section V] predicted a fermionic law for positions under a small
total area constraint. We prove the path version, allowing the number of paths to grow with the
length. The resulting soft edge limit uses the stationary theorem of Dimitrov and Serio [3]. A
second question is how much of the path one may observe before either the endpoints or the area
become detectable. We give the limiting testing distance, including the scale on which the initial
state first becomes invisible.

2

The profile for an observation interval

Work in units in which the reference weight for area A is e−A/2 . For p ≥ 1 take p independent
Brownian bridges from distinct positive ordered positions back to themselves, conditioned to stay
in W = {x1 > · · · > xp > 0}. Let all endpoints tend to zero along a fixed interior ray.
Denote
∫
∑
the resulting ordered excursions on [0, L] by X, put V (x) = i xi , and set AJ = J V (Xt ) dt,
A = A[0,L] . Use
E = 12

p
∑

aj ,

g = 12 (ap+1 − ap ),

d=

j=1

p(2p + 1)
,
3

m=

4E
,
3

σ2 =

8EL
.
9

(3)

Let Q be the law given
A = mL − 2d + yL σ,

yL −→ y ∈ R.

(4)

The boundary correction 2d can exceed σ for growing p. Our length assumption is
gL − 2 log p −→ +∞.

(5)

We consider p fixed or tending to infinity. In particular L → ∞ and the area in (4) is eventually
positive.
Write ψ for the positive normalized ground state of H = (−∆ + V )/2 on W with Dirichlet
boundary. The stationary Dyson Ferrari Spohn diffusion S of [7] has density ψ 2 and drift ∇ log ψ,
with identity diffusion matrix. Write its entrance law from the origin as D. For an interval
I = [l, L − r] let
αL = |I|/L → α,

cl = gl − log p,

cr = gr − log p,

b(c) = 6e−2−c .

In particular b(+∞) = 0. Write ϕv for the centered normal density of variance v, and Φ for the
standard normal cdf.
Theorem 2 (Observation profile). Assume (4) and (5). For growing p suppose cl → u and
cr → v in the extended real line. For fixed p assume l, r → ∞ and set u = v = +∞. If α = 1
or either limit is −∞, then dTV (QI , SI ) → 1. In all other cases put B 2 = b(u)2 + b(v)2 . For
independent standard normals Z, U ,
√
1
ϕ1−α (y − α U )
2
lim dTV (QI , SI ) = E exp(BZ − B /2)
−1 .
(6)
2
ϕ1 (y)
Here total variation is the supremum over events in the whole observed path, including all p
curves. A single time is allowed.
Thus for growing p an interval becomes indistinguishable from stationarity precisely when it
occupies a vanishing fraction of the duration and both end margins in inverse gap units exceed
log p by diverging amounts. At time (log p + c)/g the distance tends to 2Φ(b(c)/2) − 1. This also
gives the cutoff profile for D itself, as proved below. The criterion concerns all coordinates and
need not be necessary for a fixed number of upper curves.
2


Corollary 3 (Airy limit). Let p → ∞. Take physical duration T = s2 L with any s > 0
depending on the parameters and physical total area s3 (mL − 2d + yL σ). At times t0 with
g min(t0 , T − t0 )/s2 − log p → ∞, the physical excursions Y satisfy
(

s−1 Yi (t0 + 2s2 t) − (3πp/2)2/3

)
i≥1

=⇒ A

on every fixed set of top lines, uniformly on compact time intervals in distribution. Here A is the
stationary Airy line ensemble.
Proof. Brownian scaling gives Y (t) = sX(t/s2 ) in law, also under continuous area conditioning.
Theorem 2 transfers every such window to stationarity in total variation. The remaining statement
is precisely [3, Theorem 1], with the factor two in time.
For instance take T = 2N , s = N 1/3 , t0 = N and p → ∞ with p(log p)3 = o(N ). This
produces the two proposed powers with a different area, specified by the corollary. For fixed p
and prescribed physical area a = o(T 3/2 ), choosing s = a/(mT ) gives L → ∞ and yL = 2d/σ.
This proves the local prediction in [6] and gives the scaling in Theorem 1 when p = 1.
The proof of Theorem 2 has two parts. We first analyze the entrance density in the eigenbasis
of H. A statistic of the particle positions realizes its limiting Gaussian shift. We then vary the
area weight on complementary intervals. Log concavity turns convergence of these conditional
transforms into convergence at the prescribed value of the area.
For the single excursion one can skip the growing p estimates in Section 4 and all of Section 5.
Only ground state dominance for fixed p and the elementary tilt derivatives are needed there.
Section 6 gives the local limits. Section 7 uses a ceiling to prove (1). Section 8 uses the flux
through that ceiling to prove (2). The latter calculation detects the area used by a single rare
ascent and descent even though their combined duration is a vanishing fraction of the window.

3

Bridges, conditioning and boundary coefficients

Write Kt (q) = exp(−tHq ) with Hq = −∆/2 + qV on W . We also use Kt (q; x, z) for its density.
For q ≥ 0 this is the kernel of killed Brownian motion weighted by e−qA . Antisymmetric extension
inside the positive orthant gives the determinant of the one particle kernels, since the potential
is symmetric and additive. The same construction works with an additional wall x1 < h.
∏
∏
Here are details on the boundary limits used below. Put P (x) = i xi i<j (x2i − x2j ). This
polynomial is harmonic since its Laplacian has the same alternations and lower degree. For q = 0
the determinant of reflected heat kernels gives
2

2

lim Kt (0; x, z)/P (x) = cp t−p −p/2 P (z)e−|z| /(2t)

x→0

with cp > 0, by the first distinct odd powers in the expansion of sinh. The corresponding double
limit after division by P (x)P (z) is positive. Limits may be taken along fixed rays. For t in a
compact subset of (0, ∞) the single limit admits a polynomial times Gaussian majorant in z by
Taylor’s formula along the ray.
These formulas give the finite dimensional bridge limits. For clarity, the harmonic transform
by P is conservative by optional stopping up to a bounded time and Gaussian moment bounds.
Under it |Xt |2 has drift p + 2p2 by homogeneity. On the first half of a bridge returning to x, the
density with respect to that transform at time t is P (x)KL−t (0; Xt , x)/(P (Xt )KL (0; x, x)). It
is bounded uniformly for small x on the ray. Indeed after removing both polynomial factors
the heat determinant is locally bounded also at collisions, by taking divided differences in the
squared coordinates after removing the linear factors. For unbounded coordinates the derivatives
√
√
√
of sinh( uv/t)/ uv in u, v through any fixed order for v bounded grow at most as CeC u by
its series, absorbed by the Gaussian. Thus the submartingale maximal bound gives tightness at
the two ends by reversal. On compact interior intervals one has tightness by conditioning on the
3


two end positions there. They lie with high probability in a compact subset of W , on which the
free bridge probability of survival is bounded below. This argument also constructs bridges with
just one end at zero, using the same heat determinant bound at that end. Weights with q ≥ 0
pass to these limits by continuity and boundedness. The entrance diffusion below is obtained by
terminal weighting on each finite interval, or by the same harmonic transform argument with
ψ/P bounded, as follows also by applying K1 (1/2) to ψ and using K1 (1/2) ≤ K1 (0).
Lemma 4. The area law has a positive continuous density on (0, ∞). Conditioning on shrinking
intervals around any positive value gives a weakly continuous path law there. Given a proper
closed observation interval, the remaining area has a continuous log concave density, extended
by zero at nonpositive arguments. The likelihood of the observed path at a prescribed total is
the remaining density evaluated at the required difference, divided by the total density. These
assertions also hold under a constant positive tilt.
Proof. Bridge laws are log concave as Gaussian restrictions to convex constraints, followed here
by weak limits. This follows as well by imposing closed ordering on successively finer meshes.
Touching a wall without crossing has probability zero for interior endpoints. Exponential weights
with linear exponent preserve log concavity. Projection to areas and convolution therefore preserve
it by the Prékopa theorem. Given an observed segment, the remaining pieces are independent
bridges given the cut positions. All such area laws have full positive support. For example,
reserve a strictly interior segment, where arbitrary positive integral values can be approached
by strictly ordered polygonal paths joining the given ends. The omitted end intervals can have
arbitrarily small area with positive probability by continuity as their lengths shrink.
To justify evaluation at every value, reserve any fixed segment of positive length h strictly
inside an unobserved piece. Given the rest, the free Gaussian bridges there have total area
variance ph3 /12. After imposing survival their density is bounded by the free normal density
bound divided by the survival probability. The latter divisor cancels against the killed transition
in the joint density of the two cut positions. The resulting bound is integrable by the displayed
heat formula and the free heat kernel. The same proof works with a bounded continuous function
of the whole path inserted. Indeed the free bridges given their integral depend continuously
on it by Gaussian regression. On every compact subinterval of their interior the conditional
law is absolutely continuous relative to the original bridges, by leaving a positive length for a
further Gaussian integral. Hence touching without crossing still has probability zero. Dominated
convergence now gives a continuous density for each inserted expectation, also at zero. This
construction gives the probability kernel by weighting the exterior and filling the reserved segment
with the conditioned Gaussian bridges subject to survival. A tilt multiplies the total density by a
continuous factor before normalization. Positivity on the interior follows from log concavity and
support. The same domination permits arbitrary bounded measurable functions of the observed
path, giving the likelihood identity. For one curve see also Zambotti [12, Theorem 2.1].
For q0 = 1/2 the orthonormal one particle functions and energies are
fj (x) = Ai(x − aj )/ Ai′ (−aj ),

aj /2.

They have derivative one at zero. Normalization follows by integrating (x Ai(x)2 − Ai′ (x)2 )′ =
Ai(x)2 . For general q > 0 dilate by k = (2q)1/3 , replacing fj (x) by k 1/2 fj (kx) and multiplying
energies by k 2 . The ordered determinants ψJ (q), indexed by increasing sets J = (j1 , . . . , jp ), are
an orthonormal basis on W by antisymmetry and the spectral theorem. Use the same overall sign
∑
for all determinants to make the ground state positive. Write J0 = (1, . . . , p), EJ = j∈J aj /2
and E(q) = k 2 E.
The coefficient at the origin is
ψJ (q; x)
= C(q)wJ ,
x→0 P (x)
lim

C(q) = C(q0 )(2q)d/2 ,

wJ =

∏ aj − aj
i
h
i<h

4

ah − ai

.

(7)


In the product ji denotes the ith entry of J. Indeed f ′′ = (x − a)f makes the coefficient of x2r+1
a polynomial of degree r in a with leading term (−a)r /(2r + 1)!. All earlier coefficients have
smaller degree. This gives the first nonzero determinant, of total degree p2 , and the dilation
exponent is p2 + p/2 in k. Formula (7) recovers the weights of Pérez Castillo and Boyer [10, Eq.
(14)]. For each fixed p the origin limit in a positive time kernel holds in L2 . Indeed on a bounded
interval derivatives of each fixed order have polynomial bounds in aj by the differential equation,
√
the unit norm and ∥fj′ ∥2 ≤ aj . Taylor remainders along the ray thus have polynomial bounds
before the exponential damping.
Define the normalized boundary vector and its ratio
Ft (q) =

∑

2

wJ e−tk (EJ −E) ψJ (q),

Rt = Ft (q0 )/ψ.

(8)

J

The actual boundary kernel is C(q)e−tE(q) Ft (q). At q0 omit the argument. By the ground state
transform, Rt is the density of Dt relative to ψ 2 . The bridge weighted by e−A/2 and normalized,
denoted P, has density on I relative to SI given for l, r > 0 by
Rl (Xl )Rr (XL−r )/∥FL/2 ∥22 .

(9)

These identities are path identities since the interior conditional bridges use the same weight.
They also show that all Ft are positive in the interior.

4

Relaxation of the entrance density

Write aj = c0 (j − 1/4)2/3 + O(j −4/3 ), c0 = (3π/2)2/3 , by the Airy expansion [9, Section 9.9].
Thus δj = aj+1 − aj = (2c0 /3)j −1/3 (1 + O(1/j)). The gaps decrease by Sturm comparison applied
from successive zeros of Ai(−x), whose equation is u′′ + xu = 0.
Index J by the partition λ with λi = jp+1−i − (p + 1 − i). Identify determinant coordinates
with vectors in ℓ2 of all partitions, filling unused coordinates by zero. Let f λ count paths from
the empty partition to λ adding one box per step. For b ≥ 0 put
vb (λ) =

b|λ| f λ
,
|λ|!

vb (∅) = 1.

Lemma 5. If p → ∞ and gt − log p → c ∈ R ∪ {+∞}, then the coordinates of Ft converge in ℓ2
to vb(c) . For fixed p and t → ∞, Ft − ψ → 0 in L2 .
Proof. For fixed λ of size n, replace the aj by j in wJ . The resulting dimension product is
pn (f λ /n! + o(1)). One way to see the coefficient is to write it as
h
∏
(p − i + λi )!
i=1

i<j≤h (λi − i − λj + j)
∏h
i=1 (λi + h − i)!

∏

(p − i)!

for fixed h at least the number of rows. The last fraction counts ordered box additions divided
by n!: reflect coordinate walks started at (h − 1, . . . , 0) at the first tie to obtain the determinant
of 1/(λi − i + j)! with negative arguments giving zero. Multiplying rows by the denominator
factorials gives the Vandermonde.
Move one index j = p + O(1) up one vacant step. For indices i < j that are unchanged, the
log correction to the integer ratio is
(

δj
log 1 +
aj − ai

)

1
− log 1 +
.
j−i
(

5

)


Each term is O(1/p), by the gap expansion for i ≥ j/2 and monotonicity otherwise. Finitely
many altered or higher neighbors give o(1) in total, since nearby gap ratios tend to one. The
sum converges by Riemann approximation to
∫ 1(
0

2/3
1
−
dx = log 6 − 2,
2/3
1−x
1−x
)

(10)

using x = z 3 and primitive −2z + log((1 + z)(1 + z + z 2 )). The energy increment is g(1 + O(1/p)).
This proves coordinate convergence for finite c.
To control all coordinates, consider a single replacement h = p − r 7→ k = p + s for 0 ≤ r < p,
s ≥ 1. Its absolute weighted amplitude is
Mrs = e−t(ak −ah )/2

ak − ai
.
|a − ai |
i≤p, i̸=h h
∏

Up to row and column signs these are Lagrange interpolation coefficients from the first p nodes to
the remaining nodes, with row and column exponential factors. Every simultaneous replacement
has amplitude the absolute minor on the corresponding rows and columns. Indeed express
the inserted Vandermonde rows in the old basis and expand along the unchanged rows. With
n = r + s the product before damping is at most
(p + s − 1)!
=
(p − r − 1)! (s − 1)! r! n

(

p+s−1
n

)(

n−1
r

)

≤

(p + s)n 2n
.
n!

(11)

Decreasing gaps bound each factor by its integer counterpart, including the indices between h
and p.
Here are details of uniform summability for gt ≥ log p − C. The ratio (ak − ah )/δp is
√
at least n(1 − C0 (s + 1)/p) for s ≤ εp, by using the last gap. For s ≤ p, (11) thus gives
√
Mrs ≤ C1n /n!. For p < s ≤ εp choose ε small enough to retain at least 3n/4 in that ratio. Then
√
Mrs ≤ (C2 p1/4 /n)n ≤ (C2 / n)n by Stirling. For s > εp the log of the binomial product is at
most Cε p(1 + log(1 + s/p)), using the complementary index p − r − 1 in the first binomial and
r < p in the second. But (ak − ah )/δp ≥ cε p(1 + s/p)2/3 by the gap bounds. Hence this range is
bounded by exp(−c′ε s2/3 ) for all large p. Since n ≤ (1 + 1/ε)s there, the squared entries have
uniformly summable tails in n.
∑ 2
The sum of squared minors, including the empty one, is det(1 + M M ∗ ) ≤ exp( Mrs
) by
Cauchy Binet and truncation. The signs just described factor out of the minors. Deleting a
∑ 2
row of squared norm d0 decreases the determinant by at most d0 exp( Mrs
), by the rank one
formula on the column space. The same holds for columns. Thus the mass involving indices
outside any large fixed square is uniformly small. The remaining minors represent a fixed finite
set of partitions for large p. This proves strong convergence. Larger times decrease all nonground
amplitudes, giving also the case c = +∞. The fixed p assertion follows directly from (8).
Lemma 6. Under (5), let q = q0 − z/σ for fixed real z. If t → ∞ and gt − log p is bounded
below, then ∥Ft (q) − Ft ∥2 + ∥ψJ0 (q) − ψ∥2 = o(1). Also, for 0 ≤ t ≤ L,
t(E − E(q)) = mtz/σ + z 2 t/(2L) + o(1),
log(C(q)/C(q0 )) = −dz/σ + o(1).

(12)
(13)

Proof. We have E ≍ p5/3 , g ≍ p−1/3 and p/σ = O((gL)−1/2 ). Taylor expansion of (1 − 2z/σ)2/3
and log(1 − 2z/σ) proves both formulas. The new spectral time is k 2 t. If gt − log p stays bounded
the change in gap units is O((1 + log p)/σ) = o(1), and if it diverges upward so does the new
margin. It remains by Lemma 5 and subsequences to compare the bases for each fixed partition.
In the one particle basis at q0 the position matrix is
xii = 2ai /3,

xji = −2/(aj − ai )2
6

(i ̸= j).

(14)


The diagonal follows by differentiating the eigenvalue. Integrating the differentiated Airy
equation against fj and using the unit derivatives at the wall gives ⟨fj , fi′ ⟩ = 1/(aj − ai ) for i ̸= j.
Commuting x with −∂ 2 + x gives the second formula. Differentiating a normalized real orbital in
q thus gives coefficients bounded by C|aj − ai |−3 , uniformly near q0 by scaling. In a determinant
only moves from occupied to unoccupied indices survive, and the resulting determinants are
orthogonal. For a fixed partition the squared derivative norm is Oλ (p2 ). Indeed for j > i,
aj − ai ≥ c(j − i)j −1/3 . Up to index 2p at most Oλ (h) pairs at separation h cross the occupied
∑
∑
set, costing Oλ (p2 h−5 ). The larger indices cost Oλ (p j>2p j −4 ) for large p. Integration over
the change in q completes the proof.

5

A statistic detecting the cutoff

Convergence of coefficients gives the squared norm of the density. Total variation requires its
distribution under stationarity. We construct a statistic that captures the full limiting likelihood.
Proposition 7. For p → ∞, gt − log p → c finite, and X ∼ ψ 2 ,
Rt (X) =⇒ exp(b(c)Z − b(c)2 /2),

ERt (X)2 → exp(b(c)2 )

with Z standard normal. Hence dTV (Dt , St ) tends to 2Φ(b(c)/2)−1, with the continuous extensions
at both infinities.
√
Proof. Choose a smooth compactly supported function F on [0, ∞) equal to −2 cos(π 1 − x)
on [0, 1]. The power series in 1 − x permits such an extension. Use the centered multiplication
operator
Sp =

p
∑

F (xi /ap ) −

i=1

p
∑

⟨fi , F (x/ap )fi ⟩.

i=1

In determinant coordinates, for every fixed partition λ,
Sp |λ⟩ −→ (U + D)|λ⟩ in ℓ2 ,

(15)

where U adds a box in all allowed ways and D = U ∗ removes one.
To prove this, first shift the one particle indices by p and extend the operator x/ap by
zero on the unused indices of ℓ2 (Z). By (14) its fixed columns converge in norm to those
of the convolution matrix with diagonal 2/3 and coefficients −2/(π 2 h2 ) at h ̸= 0. Indeed
ap δp2 → π 2 . For indices through 2p a bound C/h2 holds off the diagonal, and for j > 2p the
entries of a fixed shifted column are O(p−2/3∫j −4/3 ). The limiting Fourier multiplier on [−π, π]
is P (|θ|/π) with P (v) = 2v − v 2 . Indeed 01 P (v) dv = 2/3 and two integrations by parts
∫
give (hπ)2 01 P (v) cos(hπv) dv = P ′ (1)(−1)h − P ′ (0) = −2 for nonzero integer h. In particular
F (P (|θ|/π)) = 2 cos θ. Convergence on finite vectors implies strong resolvent convergence. Indeed
for the shifted operators Ap and limit A∞ , the error of the resolvents at i applied to (A∞ − i)v
is at most ∥(Ap − A∞ )v∥ for finite v. These test inputs are dense, and the same holds at −i.
Approximation by polynomials in the resolvents then gives strong convergence for F . Thus the
limiting matrix for F is the sum of the two unit shifts.
Write Tji = ⟨fj , F (x/ap )fi ⟩. To control all the filled levels at once, commute F (x/ap ) with
2
−∂ + x. For i ≤ p,
∑

2
−2/3
(aj − ai )2 |Tji |2 ≤ C(a−4
.
p + ai /ap ) ≤ Cp

j

Here the multiplier preserves the wall condition. For i ≤ p < j with j − i ≥ R, the smallest
possible gap at fixed i is at least cp−1/3 max(R, p + 1 − i) for 1 ≤ R ≤ p, by inspecting
j = max(i + R, p + 1) ≤ 2p. The total squared tail over these pairs is O(1/R). Changing a
7


fixed number of occupations near p costs only rows or columns already controlled by strong
convergence. Multiplication by a sum of one particle functions acts on a determinant by replacing
one column or row at a time, by multilinearity. The diagonal after centering tends to zero. A
unit move into an empty level has positive sign since it passes no other level. The tail bound
and the fixed matrix elements now give (15).
On finite vectors of partitions, DU − U D = 1. Indeed the occupied levels form a binary
string on which adding a box moves a particle one step right into a vacancy. Moves in opposite
directions on disjoint bonds commute. On adjacent distinct bonds both orders give zero. On
one bond the net diagonal is the left bit minus the right bit. Summing telescopes to one, with
a filled left end and an empty right end chosen beyond all moves under consideration. For the
empty vector o = |∅⟩ it follows that
DU n o = nU n−1 o

(n ≥ 1),

∥U n o∥2 = n!,

vb =

∑

bn U n o/n!.

n≥0

For real z, in these coordinates,

2

eizSp o −→ e−z /2 viz .

(16)

Indeed the series on the right solves w′ = i(U + D)w, w(0) = o. Truncate at n = K. The norm
of the differential equation error goes to zero uniformly on compact z sets, by the factorial norms
above for the series, its derivative and its two shifted series. At fixed K, (15) permits replacing
U + D by Sp with an additional o(1) error. Integrating after multiplying by e−izSp , which has
norm one, proves (16).
Taking the empty coordinate and then pairing with Ft gives, under ψ 2 , Sp ⇒ Z and
2
2
ERt eizSp → e−z /2+izb , b = b(c). Lemma 5 gives ERt2 → ∥vb ∥2 = eb . In any joint subsequential
limit (Z, R), uniform integrability of Rt and Fourier uniqueness imply E[R | Z] = exp(bZ − b2 /2).
2
2
This conditional mean has second moment eb , while ER2 ≤ eb by lower semicontinuity. Thus
the conditional variance vanishes. Integration gives the claimed distance by splitting the normal
integral at b/2. For c = +∞ use Lemma 5. For c = −∞ use contraction of total variation under
the stationary transition and then send a fixed comparison margin to −∞.

6

Conditioning at a single area

We now prove Theorem 2. By Lemma 5, ∥FL/2 ∥2 → 1. Under P, the transform of Y =
(A − mL + 2d)/σ is
EP ezY = ez(2d−mL)/σ

C(q)2 e−LE(q) ∥FL/2 (q)∥2
2
−→ ez /2
2
−LE
2
C(q0 ) e
∥FL/2 ∥

by Lemma 6, always using q = q0 − z/σ. Thus its density hL tends to ϕ1 locally uniformly. Here
and below we use the fact that weak convergence of log concave densities to a nondegenerate
Gaussian gives uniform convergence on compact sets [11, Theorem 2.1]. In one dimension this also
follows by bounding the log densities below at two exterior points by interval masses, bounding
them above in between by normalization and concavity, and using the resulting interior slope
bounds.

6.1

The observed and unobserved areas

First let α < 1 and both margins have finite or positive infinite limits as in Theorem 2. Under S
put WI = (AI − m|I|)/σ. Then
√
(Rl (Xl ), Rr (XL−r ), WI ) =⇒ (Hu , Hv , α U ),
(17)

8


where Hc = exp(b(c)Zc − b(c)2 /2) and all normals on the right are independent. To see the
marginal convergence for WI , its transform is the scalar exp(|I|(E − E(q) − mz/σ)) times
⟨ψ, exp(−|I|(Hq − E(q)))ψ⟩.
The latter lies between |⟨ψ, ψJ0 (q)⟩|2 and one. If g|I| → ∞, insertion of bounded continuous
tests of the two ratios at the endpoints gives the same transform with the tests multiplying the
respective outer vectors. Replacing the middle operator by the ground projection costs at most
2
the product of the test bounds times e−k g|I| . Lemma 6 and Proposition 7 now give independence
by uniqueness of transforms. If g|I| stays bounded on a subsequence, α = 0 and at least one ratio
tends to one in L2 by (5), proving (17) also in this case. Uniform integrability of the product
follows since its expectation is ∥FL/2 ∥2 by (9) and the nonnegative limit has expectation one.
√
Therefore (9) also gives WI ⇒ α U under P.
Under P condition on the observed path. The transform of
Y − WI =

AI c − m(l + r) + 2d
σ

equals
e(l+r)(E−E(q)−mz/σ)+2dz/σ

C(q)2 Fl (q; Xl ) Fr (q; XL−r )
.
C(q0 )2 Fl (Xl ) Fr (XL−r )

(18)

Both ratios tend to one in L1 (P). For the left one the expected absolute error is at most
∥Fl (q) − Fl ∥2 ∥Fr ∥2 /∥FL/2 ∥22 by the contraction of e−|I|(H−E) and positivity. The right bound
2
follows by reversal. Hence (18) tends in probability to e(1−α)z /2 .
The conditional densities of Y − WI consequently converge locally uniformly in probability to
ϕ1−α . Indeed on any subsequence take a further one with simultaneous almost sure convergence
of the transforms at all rational z, using a common product probability space. Bounds at positive
and negative rationals give tightness and uniform integrability at interior arguments. Uniqueness
gives weak convergence almost surely, and log concavity from Lemma 4 gives the density assertion.
By tightness of WI we may evaluate at yL − WI . Dividing by hL (yL ) yields
dQI
ϕ1−α (y − WI )
=
+ oL1 (P) (1).
dPI
ϕ1 (y)

(19)

Indeed the error first tends to zero in probability. The displayed main term is bounded with
expectation tending to one by normal convolution. Its positive excess over the true density thus
tends to zero in mean, and the reverse excess follows by normalization. Combining (9), (17) and
2
(19) gives (6), since the product Hu Hv has law eBZ−B /2 .

6.2

Prefixes, early times and large intervals

For a prefix [0, t] with t → ∞, gt − log p bounded below, g(L − t) − log p → ∞ and t/L → α < 1,
the law P[0,t] has density RL−t (Xt )/∥FL/2 ∥2 relative to D[0,t] . Its distance to that law tends to
zero by Cauchy Schwarz with ∥Ft ∥2 = O(1). Now use W = (A[0,t] − mt + d)/σ. Its transform
under D is
C(q)
2
et(E−E(q)−mz/σ)+dz/σ
⟨Ft (q), ψ⟩ → eαz /2 .
C(q0 )
Thus W has the requisite limit also under P. In (18) retain just the right interval, one boundary
coefficient and one correction d. The same norm estimate, now with the other factor ∥Ft ∥2 ,
proves (19) with W in place
√ of WI . For fixed p and prefixes of length o(L) one may enlarge the
prefix to length at least L and restrict back. This proves both local assertions of Theorem 1.
If p → ∞ and gl − log p → −∞, take t = (log p)/g. Along subsequences t/L has limits
in [0, 1/2] and the remaining margin diverges. The prefix likelihood just proved is a bounded
function plus an error tending to zero in mean. Hence events of vanishing D probability on this
9


prefix have vanishing Q probability. At time l Proposition 7 supplies events of vanishing entrance
probability and stationary probability tending to one. This proves separation for the observation,
and reversal handles the other end. Finally if α = 1 restrict to the central interval of length
(1 − ε)L for fixed 0 < ε < 1. To apply the interior formula we need its margins to diverge. When
neither original margin tends to −∞, we have 2 log p ≤ g(l + r) + O(1) = o(gL), as needed. The
limiting distance on the restriction is that between N (0, 1 − ε) and N ((1 − ε)y, ε(1 − ε)), by
completing the square in (6). It tends to one as ε ↓ 0. This completes the proof of Theorem 2.

7

High peaks and the area bridge

Keep p fixed. The following joint limit gives the maximum in Theorem 1 and also describes its
location. Define
Cp∗ =

1
,
′
4π Ai (−ap )2

A[0,tL] − tA
BL (t) =
,
σ

GL (J) = 34

)3/2

(

max X1 (Lt) − ap
t∈J

+

− log(LCp∗ ).

Theorem 8. For any fixed partition of [0, 1] into closed intervals Ji of positive lengths θi with
disjoint interiors, under (4) the variables GL (Ji ) converge jointly to independent variables of
cdf exp(−θi e−x ). Jointly, BL converges in C[0, 1] to a standard Brownian bridge independent of
them. The first maximizing time of the top path divided by L converges to a uniform variable
independent of the limiting full maximum and bridge.
Proof. Put a Dirichlet ceiling at h = ap + ( 34 (log(LCp∗ ) + x))2/3 for fixed x and denote the new
ground energy by Eh (q). Uniformly for q = q0 + O(1/σ),
L(Eh (q) − E(q)) −→ e−x .

(20)

Indeed after dilation the rescaled one particle zeros a satisfy
Ai(kh − a)
Ai(−a)
=
.
Bi(−a)
Bi(kh − a)
Each fixed indexed zero tends to its half line value by the variational principle and compactly
supported approximation. The derivative of the left side at aj is π Ai′ (−aj )2 by the Wronskian.
At aj the right side is asymptotic to 12 exp(− 43 (kh − aj )3/2 ) by [9, Section 9.7], and its derivative
is uniformly o(1) in a fixed neighborhood. Apply the mean value theorem to the difference and
multiply the shift by k 2 /2. Only j = p contributes in the limit, since for j < p the extra exponent
tends to infinity. Replacing kh by h changes the exponent by O(h3/2 /σ) = o(1). This proves
(20).
For each fixed j, the normalized orbitals with the ceiling, extended by zero, converge in L2
to fj and their derivatives converge on compact sets near zero. Indeed their bounded energy
controls the L2 tail by the linear potential. Compactness on bounded intervals, the equation
and simplicity identify the limit with signs fixed by the derivatives. The ground determinants
therefore converge to ψ. The corresponding boundary coefficients converge to C(q0 ) by the Taylor
argument in (7), retaining the individual derivatives at zero. The first gap stays bounded away
from zero by convergence of the first p + 1 one particle levels. For boundary vectors the excited
terms over a long interval are uniformly negligible after factoring out the ground exponential. At
time one the unnormalized boundary vector has bounded norm by domination by the free heat
kernel divided by P at the starting end, and the remaining time gives exponential suppression
by the gap. This avoids any uniform large index asymptotics at a moving ceiling.
Under P put Ti = (ALJi − mθi L)/σ, where LJi denotes the dilated time interval. For real zi
and xi ,
(
)
[ ∑

EP e

zi Ti

]

1{GL (Ji )≤xi ∀i} −→ exp

∑
i

10

θi (zi2 /2 − e−xi ) .

(21)


To verify this, concatenate the kernels of lengths θi L with qi = q0 −zi /σ and the indicated ceilings.
The first and last use the origin limits. Use their ground terms and project each internal kernel
onto its ground state. All adjacent scalar products tend to one by the preceding convergence.
The boundary factors cancel in the limit against the two in the normalizer of P. The exponents
give (21) by (12) and (20). With a single interval one splits the kernel at its midpoint for the
two origin limits. Omitting any ceilings gives the same formula with the corresponding e−xi set
to zero.
To pass to the exact slice, keep the exponential and indicators in (21) as a weight. The
∑
resulting finite measure projected onto Y = Ti + 2d/σ has log concave density since the ceilings
impose convex constraints. It has a continuous version by the reserved segment argument in
Lemma 4, taking the segment inside a partition piece. A maximum equals a fixed positive
ceiling with probability zero by absolute continuity on compact subintervals of the open pieces
and by the densities at partition points. For evaluation on a fixed area slice one can reserve a
different segment to test each such contact on a proper subinterval. Exponential weights on the
slice are bounded locally in the total area since all subareas are nonnegative. Thus evaluation
agrees with the continuous conditioning. Adding a common parameter to all zi shows that the
∑
normalized projection converges to the unit variance normal of mean
θi zi . Local uniform
density convergence and division by hL (yL ) introduce the factor
ϕ1 (y −

∑

θi zi )/ϕ1 (y).

Together with (21) this is the transform for independent normals of variances θi conditioned on
sum y, with the separate extreme value probabilities. Refining the partition proves all asserted
finite dimensional limits.
√
For tightness, under S and h ≥ 1 the transform of (A[0,h] − mh)/ h at sufficiently small
fixed positive
√ and negative arguments is uniformly bounded. Use the operator norm bound for
Kh (q0 − z/ h) and a second order Taylor bound on E(q). Thus the centered fourth moment
about mh is O(h2 ). For h < 1 Jensen gives O(h4 ) since the Airy orbitals have all moments. The
fourth moment criterion gives tightness of the centered integral divided by σ on the rescaled
interval. Under D discard the first unit of time, whose entire integral divided by σ vanishes
in probability. Thereafter the initial density R1 is in L2 (ψ 2 ), transferring tightness by Cauchy
Schwarz. On a prefix of length 2L/3 the likelihood estimate in Section 6.2 transfers tightness to
Q. Reversal handles the last 2L/3, using the deterministic total in (4). Subtracting the linear
term now gives the claimed bridge limit.
Finally for a partition the limiting maximum has cdf exp(−e−x ), and its winning interval
has probabilities θi independently of its value. This follows by exponentiating the negatives to
obtain independent exponentials with rates θi . Ties have limiting probability zero. Letting the
mesh tend to zero gives the joint location statement by uniform approximation. This proves
Theorem 8, and scaling proves (1) on the full interval. For a shorter window of length W in
scaled time, let its distance from the nearer endpoint tend to infinity. Theorem 2 transfers it to
stationarity. Under stationarity the survival probability up to time W below the ceiling from
(20) with L replaced by W tends to exp(−e−x ) by the same ground projection, now between
two copies of ψ. If the nearer distance stays bounded, use the prefix result after reversal if
needed. Under D survival from zero through the far end of this window has the same limit by
the boundary coefficient convergence and ground projection. The omitted bounded interval has
tight maximum. These alternatives on subsequences prove (1) for every stated window.

8

The probability of reaching the proposed height

The location of a high peak matters on a short window. Moreover an o(1) error in total variation
cannot establish a relative asymptotic for such a rare event. We work with one curve and the
normalization (4). Write a = a1 , C∗ = C1∗ and let h/L1/3 tend to a strictly positive finite
11


constant. Set
δ = C∗ exp{− 34 (h − a)3/2 },

D∗ = lim

4h3/2
.
3σ

For any deterministic interval J ⊂ [0, L] of length w we claim
Q(max X ≥ h) ∼ wδ
J

ϕ1 (y − D∗ )
ϕ1 (y)

√
( L = o(w),

w = o(L) or w = L).

(22)

We use the first hit to avoid subtracting two nearly equal probabilities.

8.1

Flux and a long return

Let q = q0 − z/σ for fixed real z and use a subscript q on a path law for the weight with this
parameter. Put δq = Eh (q) − E(q). The one particle calculation in (20), before multiplying by
L, gives
3/2
δq ∼ C∗ e−4(kh−a) /3 ,
δq /δ −→ ezD∗ .
(23)
√
Here k = 1 − 2z/(3σ) + O(σ −2 ). The correction from replacing h h − a by h3/2 in the linear
term is o(σ) before division by σ.
Denote the positive normalized ground orbitals with and without the ceiling by uq and vq
respectively, with slopes u′q (0), vq′ (0) at the origin. Write K h for the ceiling kernel. The density
of the first hitting time τ of h under Pq is
[− 12 ∂x ∂b Kth (q; 0, h)] ∂b KL−t (q; h, 0)
,
∂x ∂b KL (q; 0, 0)

(24)

where x, b index first and second positions. Indeed for an interior start the weighted exit measure
at the upper boundary is the outward flux −∂b Kth (q; x, h)/2. This follows by testing the heat
equation against a smooth function vanishing at zero with prescribed value at h and integrating
by parts, or from the Dirichlet solution with that time dependent boundary data. Attach the
unrestricted return by the Markov property. Divide by the starting and ending heights and
take them to zero. On compact subintervals of (0, L) the differentiated kernels converge by heat
smoothing. The first hit law there agrees with this limit since paths immediately cross after
hitting by local absolute
continuity, and they start below h.
√
Choose t∗ = K L with K a sufficiently large fixed constant. Uniformly for t∗ ≤ t ≤ L − t∗ ,
the density (24) equals
)
u′q (0) ( 1 ′
(1 + o(1)) ′
− 2 uq (h)vq (h) e−tδq = (1 + o(1))δq .
vq (0)

(25)

In fact the parentheses equal δq ⟨uq , vq ⟩ by integration by parts. The overlap and the slope ratio
tend to one. For error control, at time one the L2 norms of boundary derivatives at either end
and of point kernels at h are bounded independently of h. Compare by positivity to the free
kernel on the line for point evaluation and the reflected heat kernel at the appropriate wall
for a boundary derivative, dividing by distance to that wall. Thus after removing the ground
exponential the absolute errors for a kernel over time t are O(e−ct ) by the uniform gap and
splitting off a unit at either end. The same holds for the other
factor at time L − t. Their leading
√
−C
L
product in (24) after normalization is of order δq ≥ e
by (23), so choosing K large proves
the relative estimate. The same K works for each fixed z since the leading exponential rate is
unchanged.
We record why a long return permits evaluating even a rare event at a single area. Consider
the q0 bridge from h to zero in time R ∈ [ηL, L] for fixed η > 0. Writing A′ for the return area,
the density of (A′ − mR)/σ differs uniformly on R by o(1) from the normal density of variance
R/L and mean D∗ /2. Indeed its transform uses the ratio of ∂b KR (q; h, 0) to the same expression
12


√

at q0 . The relative ground approximation just used applies since vq (h) ≥ e−C L by the Airy
expansion. The slope ratio tends to one, and
k 1/2 Ai(kh − a)
vq (h)
=
−→ ezD∗ /2 .
vq0 (h)
Ai(h − a)
Equation (12) supplies the variance term. Apply log concavity and [11, Theorem 2.1] on every
subsequence on which R/L converges. This gives the asserted uniformity, including uniform
boundedness and asymptotic equicontinuity of the densities.
Let S be a stopping time bounded by (1 − η)L, and F an event measurable up to S on which
XS = h. In applications cap the hitting time at the indicated bound and keep only actual hits.
Under P, given F of positive probability, the density of Y is a mixture of translates of these
return densities. This uses the strong Markov property of the tilted bridge, obtained by terminal
weighting of the killed process on each proper prefix. The mixture is continuous by domination
and is uniformly bounded and asymptotically equicontinuous. Since F is measured on a proper
prefix, Lemma 4 gives
Q(F ) ≤ Cη P(F ) ≤ Cη′ D(F ).
(26)
For the second inequality, the bridge likelihood relative to the entrance law at S on F is
RL−S (h)/∥FL/2 ∥22 = 1 + o(1) by the same return estimate. Here RL−t denotes the density in (8).
If F = {τ ∈ J} for any positive length interval J ⊂ [t∗ , (1−η)L], then (25) gives Pq (F ) ∼ |J|δq .
Hence the conditional transform EP [ezY | F ] converges to exp(z 2 /2 + zD∗ ) by (23) and the
unconditional transform in Section 6. The equicontinuity just proved upgrades weak convergence
to density convergence at yL , by averaging on a short fixed interval and then shrinking it.
Consequently
Q(τ ∈ J) ∼ |J|δ ϕ1 (y − D∗ )/ϕ1 (y).
(27)

8.2

Returns to the high level

Under stationarity the chance to reach or exceed h in time t is at most C(1 + t)δ. Indeed survival
below h has probability at least ⟨uq0 , vq0 ⟩2 e−tδq0 by spectral expansion. Extending uq0 by zero in
the quadratic form gives 1 − ⟨uq0 , vq0 ⟩2 ≤ δq0 /g by the gap. This upper bound on reaching the
level holds also from the entrance by coupling scalar diffusions with the same Brownian noise.
Interior solutions preserve order by uniqueness up to meeting, and zero is an entrance. More
explicitly one may start the entrance process at a small positive time, couple to an independent
stationary starting position there with common future noise, and let that time decrease to zero.
The initial order fails with vanishing probability, as does a hit before that time. It follows from
(26) that Q(τ ≤ t∗ ) = O((1 + t∗ )δ).
After a hit under D, the state an additional t∗ later has a density relative to stationarity
bounded in L2 by a constant. Indeed its norm is eEt∗ ∥Kt∗ (q0 ; h, ·)∥2 /ψ(h), bounded by the
ground projection and the gap estimate above, increasing K if necessary. By
p Cauchy Schwarz its
probability of reaching the level over a further interval of length L is O( (1 + L)δ). Thus the
event of a first hit by 2L/3 and another visit to h at least t∗ later by 3L/4 has Q probability at
most C((1 + L)δ)3/2 , by (26) at the first such return. This is o(δ).
For w = o(L) reverse time if necessary so that J = [l, l + w] ends before 2L/3. A first hit in
J is sufficient. For the upper bound enlarge J by t∗ to the left, clipping at zero. If the first hit is
earlier and J reaches the level, there must be a second visit as just considered. Indeed remaining
above h from the time of the high point in J until 3L/4 would violate the prescribed area since
hL/12 > mL − 2d + yL σ eventually. Now (27) and t∗ = o(w) prove (22). For the full interval
use (27) through (1 − η)L and bound the final ηL by reversal and (26), with a uniform constant
for η < 1/2. Let η decrease to zero.
In the original units h = uN 1/3 /s, y = 0 and D∗2 = 2u3 /(a1 s) = 8u3 /3. This is the source of
the last exponential factor in (2).
13


9

Scope of the limits

The scales can also be expressed directly in terms of physical area. In the long interval regime
gL − 2 log p → ∞, the leading relation is a ∼ mT s. Merely substituting this leading relation in a
many path edge limit can move the centering by more than the fluctuation scale. For example,
take s = 1, T = L = p2/3 and yL = 0. Then 2d/(mL) is of order p−1/3 and multiplying by ap
gives order p1/3 . The boundary term in (4) prevents this error. Theorem 2 makes no assertion
about shorter durations where the two entrance transitions overlap. The extreme value theorem
keeps the number of paths fixed.

References
[1] American Institute of Mathematics. The Kardar Parisi Zhang equation and universality
class, 2011. Problem 2.18, Gibbs line ensembles.
[2] T. Agranov, P. Zilber, N. R. Smith, T. Admon, Y. Roichman and B. Meerson. The Airy
distribution, experiment, large deviations and additional statistics. Physical Review Research
2 (2020), 013174. arXiv 1908.08354.
[3] E. Dimitrov and C. Serio. Uniform convergence of Dyson Ferrari Spohn diffusions to the
Airy line ensemble. arXiv 2305.03723.
[4] A. Ferudun. Uniform height bounds for Brownian excursions with an exact area constraint.
EulerSolve preprint, 5 October 2026. Zenodo 23148017.
[5] P. L. Ferrari and H. Spohn. Constrained Brownian motion, fluctuations away from circular
and parabolic barriers. Annals of Probability 33 (2005), 1302 to 1325. Journal article.
[6] T. Gautié and N. R. Smith. Constrained noncrossing Brownian motions, fermions and the
Ferrari Spohn distribution. arXiv 2011.12995.
[7] D. Ioffe, Y. Velenik and V. Wachtel. Dyson Ferrari Spohn diffusions and ordered walks
under area tilts. arXiv 1601.04444.
[8] B. Meerson. Area fluctuations on a subinterval of Brownian excursion. arXiv 2007.08903.
[9] F. W. J. Olver. Airy and related functions. NIST Digital Library of Mathematical Functions,
Chapter 9.
[10] I. Pérez Castillo and D. Boyer. A generalised Airy distribution function for the accumulated
area swept by N vicious Brownian paths. arXiv 1507.03203.
[11] D. Schuhmacher, A. Hüsler and L. Dümbgen. Multivariate log concave distributions as a
nearly parametric model. arXiv 0907.0250.
[12] L. Zambotti. A conservative evolution of the Brownian excursion. arXiv 0711.1068.

14
