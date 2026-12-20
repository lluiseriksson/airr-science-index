# What planar polynomial zeros remember

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-55N71TSAKG9T5A3W/](https://airr.science/papers/ARR-2026-55N71TSAKG9T5A3W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-55N71TSAKG9T5A3W/ARR-2026-55N71TSAKG9T5A3W-v1.pdf](https://airr.science/papers/ARR-2026-55N71TSAKG9T5A3W/ARR-2026-55N71TSAKG9T5A3W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-55N71TSAKG9T5A3W` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave105v2
- **AIRR-RATING-1.4 Screening:** 8.10/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202655n71tsakg9t5a3w.v1](https://n2t.net/ark:/77985/a1arr202655n71tsakg9t5a3w.v1)

## How to Cite

> Lluis Eriksson (2026). What planar polynomial zeros remember. AIRR.SCIENCE, ARR-2026-55N71TSAKG9T5A3W (v1). https://airr.science/papers/ARR-2026-55N71TSAKG9T5A3W/

```bibtex
@article{arr_2026_55n71tsakg9t5a3w,
  author  = {Lluis Eriksson},
  title   = {{What planar polynomial zeros remember}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-55N71TSAKG9T5A3W (v1)},
  url     = {https://airr.science/papers/ARR-2026-55N71TSAKG9T5A3W/},
}
```

## Abstract

A question of Butez asks whether the zeros of a Gaussian polynomial orthogonalized against a planar charge have the universal planar limit at every interior point. Even the exact mass law (D(0,r))=r^2 does not suffice. For charges with a bounded density that is bounded below near the point, we prove that the local zero law converges precisely when the rescaled density converges weakly. Its limit determines the entire limiting density, already through the mean zero measure. Thus, within this class, the planar law occurs precisely for a constant limit density. We compute the loss of intensity for an angular perturbation of a uniform disk. For any fixed circular coefficient law of finite variance other than Gaussian, we also characterize when the Gaussian answer persists in a chosen basis. The arithmetic behind the explicit constants is printed in full in an appendix. A small part of it, delimited precisely in Section~ repro, is also checked in Lean.

## Full Text

AIRR.SCIENCE · ARR-2026-55N71TSAKG9T5A3W v1 [Mathematics] 19 Dec 2026

What planar polynomial zeros remember
Lluis Eriksson
Abstract
A question of Butez asks whether the zeros of a Gaussian polynomial orthogonalized against
a planar charge have the universal planar limit at every interior point. Even the exact mass
law ν(D(0, r)) = r2 does not suffice. For charges with a bounded density that is bounded
below near the point, we prove that the local zero law converges precisely when the rescaled
density converges weakly. Its limit determines the entire limiting density, already through the
mean zero measure. Thus, within this class, the planar law occurs precisely for a constant limit
density. We compute the loss of intensity for an angular perturbation of a uniform disk. For
any fixed circular coefficient law of finite variance other than Gaussian, we also characterize
when the Gaussian answer persists in a chosen basis. The arithmetic behind the explicit
constants is printed in full in an appendix. A small part of it, delimited precisely in Section 14,
is also checked in Lean.

1 The bulk question
Write dA = dx dy/π and let ν = b dA be a compactly supported probability measure on C. Set
Z

V (z) =

log |z − w| dν(w),

∥p∥2n =

Z

|p|2 e−2nV dν.

Take any orthonormal basis (pnj )nj=1 of the polynomials of degree less than n in this norm. For
independent standard complex Gaussians ξj of variance one put
Pn =

n
X

ξj pnj ,

X

Zn =

j=1

δ√n(z−z0 ) .

Pn (z)=0

We count multiplicities. Throughout, D(w, r) denotes the open disk of center w and radius r.
Convergence of point processes means convergence in law for the vague topology. Denote by Pλ
the zeros of the Gaussian entire function with covariance eλuv̄ , for λ > 0. Its intensity relative to
dA is λ.
The question. The source is Problem 2.4 in Section 2 of the problem list [1] of the 2019 workshop
of the American Institute of Mathematics on zeros of random polynomials. It is attributed there
to Raphael Butez. So that the reader need not consult the list, here is its text in full.
Consider an array of polynomials {pn,k }1≤k≤n<∞ where for Reach n, {pn,k }1≤k≤n is an
orthonormal set with respect to the inner product ⟨p, q⟩n = p q e−2nVν dν, where Vν is
the logarithmic potential for the reference measure ν, and the support S of ν has nonempty
P
interior. Put Pn (z) = 0≤k≤n ξk pn,k , where the ξk are iid (say Gaussian). Show that for any
√
fixed z0 ∈ S o , the point process of zeros of Pn , centered at z0 and blown up by n, converges
in distribution to the zero set of the planar Gaussian analytic function.

We use the full polynomial space of dimension n, so no artificial common zero is available. The
Gaussian results also hold for the full space of degree at most n, as the proof of Proposition 9
shows. The question allows general reference measures. We treat only absolutely continuous ones,
under the following standing assumption, which is in force in every statement about ν below.
Almost everywhere,
0≤b≤M

on C,

b≥m>0
1

on a disk D(z0 , r0 ).

(1)


Lluis Eriksson

What planar polynomial zeros remember

Theorem 1. Assume (1) and let λ > 0. Along any given subsequence, Zn ⇒ Pλ if and only if,
along the same subsequence,
Z

Z
√
h(u)b(z0 + u/ n) dA(u) −→ λ h(u) dA(u)

(h ∈ Cc (C)).

(2)

The same equivalence holds with convergence of the mean zero measures to λ dA in place of
convergence in law.
Corollary 2. Assume (1) and let z0 be a Lebesgue point of b. Then Zn ⇒ Pb(z0 ) along the full
sequence.
R
R
√
Proof. At a Lebesgue point, D(0,R) |b(z0 + u/ n) − b(z0 )| dA(u) = n D(z0 ,R/√n) |b − b(z0 )| dA → 0
for each R. Hence (2) holds with λ = b(z0 ), and b(z0 ) ≥ m > 0 by the second part of (1).

The hypotheses of the corollary matter. The lower bound in (1) is assumed on a whole disk.
A Lebesgue point with b(z0 ) > 0 does not by itself provide such a disk, and we make no claim
about that more general situation, nor about singular reference measures. Within the class (1)
the conjectured law thus holds at every Lebesgue point, but it can fail at other interior points.
That failure, shown in Section 2, cannot be corrected by changing units.
Status of the question. We retrieved the list [1] on 17 December 2026. The entry for Problem
2.4 then carried no remark and no status note. We know of no resolution in the literature. Our
search covered the sources discussed at the end of Section 3 and the papers citing them that
we could locate. This is the only evidence of openness we can offer, and a reader should weigh
the novelty claim accordingly. The theorems and proofs below do not depend on it. For smooth
positive densities, the affirmative answer is in line with known scaling asymptotics of Bergman
kernels [3, 2]. What appears to be new here is the necessary and sufficient condition for rough
densities, the inverse theorem and the explicit failure of universality under exact quadratic mass
growth.

2 The limit and the information it contains
√
Put bn (u) = b(z0 + u/ n). A sequence of densities bounded by M converges weakly if its integrals
against every h ∈ Cc (C) converge, as in (2). By the common bound and density of Cc in L1 , the
same then holds for every h ∈ L1 (C). Densities are identified almost everywhere. Call a weak limit
√
a of bn along a subsequence a tangent density. By (1), bn ≥ m on D(0, r0 n), so each tangent
satisfies m ≤ a ≤ M on the whole plane. Let B = B(m, M ) be the set of all measurable a with
m ≤ a ≤ M , with the topology of weak convergence.
¯ Choose a continuous real solution φa of ∆φa = 2a, for
Use the ordinary Laplacian ∆ = 4∂ ∂.
definiteness the one in Section 4, and form the Hilbert space
{

Ha = f ∈ O(C) :

Z

}

|f |2 ae−2φa dA < ∞ .

(3)

Let Ka be its reproducing kernel and Za the zeros of the centered circular Gaussian analytic
function with this covariance. Lemma 8 and Lemma 10 show that these objects exist. The choice
of solution is immaterial. Adding Re g for an entire g multiplies the functions isometrically by eg
and leaves all zeros in place.
Theorem 3. Assume (1) and fix an infinite set N of positive integers. The following three
statements are equivalent, all limits being taken as n → ∞ within N .
2


Lluis Eriksson

What planar polynomial zeros remember

1. The densities bn converge weakly.
2. The laws of Zn converge.
3. The mean measures EZn converge vaguely.
If the limit in the first statement is a, then the limit in the second is the law of Za and the limit
in the third is Ia dA, where
Ia (u) = 14 ∆ log Ka (u, u).
(4)
The intensity functions of Zn then converge to Ia locally uniformly with all derivatives. The map
a 7→ Ia is injective on B.
An explicit counterexample. On the unit disk take b(reiθ ) = 1 + t cos(4θ), and set b = 0
outside. The mass in every disk about zero of radius r ≤ 1 is exactly r2 . For |t| < 1 the bounds (1)
√
hold at z0 = 0 with m = 1 − |t| and M = 1 + |t|. Since bn = at on D(0, n), the unique tangent
at zero is at = 1 + t cos(4θ) on C. For 0 < |t| < 1, Theorem 3 gives a limit different from every Pλ .
Indeed a constant density a = λ gives precisely this planar process, and a 7→ Ia is injective.
Theorem 4. For 0 < |t| ≤ 1/8 the intensity at the center satisfies
Iat (0) − 1 +

7
13 2
t < t4 ,
360
10

t2
t2
< 1 − Iat (0) < .
40
20

In particular 368369/368640 < Ia1/8 (0) < 73699/73728.
Sections 11 and 12 give the calculation. Section 13 also proves a finite degree bound without
using the inverse theorem.
The two disks have identical mass inside every
centered circle. On the right t = 1/8. The angular
variation changes the limiting zero intensity at the
center.
7/8
9/8

3 Changing the coefficients
A complex variable is circular if multiplication by any fixed unit scalar preserves its law. For
√
z = z0 + u/ n, set
maxj |pnj (z)|
Ln (u) = ( P
) .
2 1/2
j |pnj (z)|
We say the basis is delocalized along a subsequence if Ln → 0 locally uniformly along it. A
common holomorphic factor without zeros has no effect on this test.
Theorem 5. Assume (1) and fix a subsequence along which bn converges weakly to a. Replace the
coefficients by independent copies of any one circular variable ξ with E|ξ|2 = 1 whose law is not
Gaussian. The resulting zeros converge to Za along this subsequence if and only if the basis is
delocalized along it. The sufficient direction also holds for centered variables with Eξ 2 = 0 and
E|ξ|2 = 1.

3


Lluis Eriksson

What planar polynomial zeros remember

If the random polynomial vanishes identically, use the empty measure on that event. Its
probability is at most P(ξ = 0)n and tends to zero. The necessity assertion concerns a single fixed
law and convergence of zeros alone. It requires neither densities nor a fourth moment.
Two bases at the same point. For any background satisfying (1), choose an orthonormal
basis enj , 0 ≤ j < n, adapted to the nested spaces of polynomials vanishing to order at least j at
z0 . Then enj vanishes to order exactly j and Ln (0) = 1. Now apply the unitary discrete Fourier
matrix to this basis. Along any subsequence with a tangent limit, and for each fixed R > 0, the
√
new Ln is OR (1/ n) on |u| ≤ R. Indeed in the transformed coordinates of Section 5 each original
unit vector has modulus at most CR on |u| ≤ 2R by (7). It vanishes to order j at zero, so the
Schwarz lemma bounds its modulus by CR 2−j on |u| ≤ R. The Fourier entries all have modulus
√
1/ n, and the denominator stays bounded below by Proposition 9 and Lemma 8. Thus the choice
of basis matters at every such point.
Relation to the literature. We state what we use from each pinpoint reference. Theorem
1.10 of Butez and García Zelada [5], in the numbering of the second arXiv version, concerns a
rotationally invariant ν with ν(D(0, r))/rα → λ as r → 0. It shows that the zeros multiplied by
n1/α converge to the zeros of an explicit random power series with independent coefficients, of
Mittag Leffler type. Thus the radial case at the origin is settled, and their result already shows
that the scale depends on the local mass exponent when the density degenerates. The question
here is whether exact quadratic mass growth suffices in the absence of rotation symmetry, even
with density bounded above and below. Outliers in components outside the support are treated in
[6]. Our observation point lies inside the charge.
√
Scaling limits of correlations between zeros at scale 1/ n were introduced by Bleher, Shiffman
and Zelditch [3] for Gaussian sections of powers of a positive line bundle with a smooth metric. Their
limit is universal, and it is the planar law in dimension one. Berman [2] studies weighted polynomial
kernels under regularity assumptions on the weight. Buckley, Massaneda and Ortega Cerdà [4]
construct inhomogeneous Gaussian zero sets in generalized Fock spaces, using a regularized area
density. Here the factor a in (3) survives the scaling exactly. It enters both the Hilbert space
measure and the curvature. That coupling enables the inverse implication. The real line result of
Eichinger, Lukić and Woracek [9] connects tangent measures to universality of kernels for fixed
orthogonality measures. Here the weights vary with n, the domain is planar and the observed
data may be only the mean zeros.
The two sided diagonal bound for the kernel in Lemma 8 is standard for Fock spaces whose
weight has bounded Laplacian. It goes back to Christ [7] and, for doubling Laplacians, to Marco,
Massaneda and Ortega Cerdà [16]. We include a short proof only because our norm carries the
rough factor a and because the same construction supplies the auxiliary function with Gaussian
decay. The weighted estimate itself is due to Hörmander [11].
The formula (4) is the Edelman Kostlan formula, and recovery of a Gaussian analytic function
from its first intensity up to a holomorphic factor is classical. See Sodin [18] and the monograph
[12]. We must continue from that factor to the density. For universality of the global distribution
of zeros under general coefficients see Kabluchko and Zaporozhets [13]. For local universality
under coefficient replacement see [15, 19] and the delocalization condition in [17]. Theorem 1.5
of Ghosh and Peres [10] states that the standard planar Gaussian analytic function f satisfies
f = ζg almost surely, where g is a measurable function of the zeros of f and ζ is uniform on the
unit circle and independent of the zeros. Our converse does not use this result. It compares a
possibly non Gaussian limit with its Gaussian counterpart via a harmonic function and a sequence
of almost orthogonal evaluations.
4


Lluis Eriksson

What planar polynomial zeros remember

4 Local potentials and evaluation estimates
We give details of the analytic tools since even a bounded angular density may fail to have a
quadratic potential expansion at the observation point. For any measurable a with 0 ≤ a ≤ M
R
use the representative φa (u) = k(u, v)a(v) dA(v), where
(

u
u2
k(u, v) = log |1 − u/v| + Re
+ 2
v
2v

k(u, v) = log |u − v| (|v| ≤ 1),

)

(|v| > 1).

Lemma 6. The map u 7→ k(u, ·) is continuous from C to L1 (C). Consequently φa is continuous,
|φa | ≤ CM,R on D(0, R), and ∆φa = 2a as distributions. If 0 ≤ ak ≤ M and ak → a weakly, then
φak → φa locally uniformly.
Proof. Fix R ≥ 1 and let |u|, |u′ | ≤ R. For |v| > 2R the second formula is the real part of
log(1 − ζ) + ζ + ζ 2 /2 at ζ = u/v, with |ζ| ≤ 1/2. This function of ζ has derivative −ζ 2 /(1 − ζ), of
modulus at most 2|ζ|2 . Hence
|k(u, v)| ≤ R3 |v|−3 ,

|k(u, v) − k(u′ , v)| ≤ 2R2 |u − u′ | |v|−3

(|v| > 2R),

and |v|>2R |v|−3 dA(v) < ∞. On |v| ≤ 2R the kernel is log |u − v| plus, for 1 < |v| ≤ 2R, a
bounded function that is uniformly continuous in u. Finally u 7→ log |u − ·| is continuous into
L1 (D(0, 2R)) by continuity of translation in L1 . This proves the first claim, and the continuity
and the bound for φa follow.
R

For the Laplacian, on D(0, R) write φa as the logarithmic potential of a1D(0,2R) plus the integral
over |v| > 2R plus a harmonic polynomial of degree at most two coming from 1 < |v| ≤ 2R.
The integral over |v| > 2R is harmonic in u, since its integrand is and the convergence is locally
R
uniform. The Laplacian of log |u − v|a(v) dA(v) is 2a in our normalization of dA.
Let ak → a weakly. The set {k(u, ·) : |u| ≤ R} is compact in L1 . Given ε > 0 cover it by finitely
many balls of radius ε/(2M ) with centers k(ui , ·). For large k the integrals of ak − a against all
centers are below ε in modulus, and then |φak − φa | ≤ 2ε on D(0, R).
For each n there is an entire gn with
√
nV (z0 + u/ n) = φbn (u) + Re gn (u),

(5)

since both sides have Laplacian 2bn in u, so the difference is harmonic on C. No bound on gn is
needed.
Solving the inhomogeneous equation. The following is the elementary one variable form
of the weighted estimate of Hörmander [11]. We need it for weights that are merely continuous
and whose Laplacian is bounded below only near the support of the datum, so we give the proof,
including the regularization.
Proposition 7. Let ψ be continuous and subharmonic on C. Let h ∈ L2 (C) have compact support,
and suppose that ∆ψ ≥ η as distributions on an open set U containing the support of h, for a
¯ = h as distributions and
constant η > 0. Then there is w ∈ L2loc (C) with ∂w
Z

2 −ψ

|w| e

4
dA ≤
η

Z

|h|2 e−ψ dA.

(6)

5


Lluis Eriksson

What planar polynomial zeros remember

Proof. Smooth weights. Assume first that ψ is smooth. Write ⟨f, g⟩ψ = f ḡe−ψ dA and ∥f ∥ψ for
the norm. For v ∈ Cc∞ (C) put D∗ v = −eψ ∂(e−ψ v) = −∂v + (∂ψ)v. Integration by parts gives
¯ v⟩ψ = ⟨f, D∗ v⟩ψ for smooth f , and ∂D
¯ ∗ v = D∗ ∂v
¯ + (∂ ∂ψ)v.
¯
⟨∂f,
Therefore
R

Z

∗

¯ ∗ v, v⟩ψ = ∥∂v∥
¯ 2 +1
∥D v∥2ψ = ⟨∂D
ψ
4

∆ψ |v|2 e−ψ dA.

Since ∆ψ ≥ 0 everywhere and ∆ψ ≥ η on U , which contains the support of h,
2

|⟨h, v⟩ψ |

≤ ∥h∥2ψ

Z

4
∥h∥2ψ ∥D∗ v∥2ψ .
η

|v|2 e−ψ dA ≤

U

Hence the antilinear functional D∗ v 7→ ⟨h, v⟩ψ is well defined on the subspace {D∗ v} of L2 (e−ψ dA)
√
and has norm at most 2∥h∥ψ / η. By the Riesz representation theorem on the closure of
√
that subspace there is w with ∥w∥ψ ≤ 2∥h∥ψ / η and ⟨w, D∗ v⟩ψ = ⟨h, v⟩ψ for all v. Since
¯ −ψ v̄) and e−ψ v̄ ranges over all of C ∞ (C), this says − R w ∂θ
¯ dA = R hθ dA for
D∗ v e−ψ = −∂(e
c
¯ = h.
every test function θ. That is ∂w
Continuous weights. Let ρ be a smooth nonnegative radial function supported in the unit disk
with integral one, ρε (u) = ε−2 ρ(u/ε) and ψε = ψ ∗ ρε . Then ψε is smooth and subharmonic, and
ψε ≥ ψ by the sub mean value property on circles. By continuity, ψε → ψ locally uniformly. The
support of h is compact, so it has positive distance 2ε0 from the complement of U . Let U ′ be
the set of points at distance less than ε0 from that support. For ε < ε0 and a nonnegative test
function θ supported in U ′ , the function θ ∗ ρε is a nonnegative test function supported in U , so
Z

Z

∆ψε θ dA =

ψ ∆(θ ∗ ρε ) dA ≥ η

Z

θ ∗ ρε dA = η

Z

θ dA.

¯ ε = h and
Thus ∆ψε ≥ η on U ′ . The smooth case gives wε with ∂w
Z

4
η

|wε |2 e−ψε dA ≤

Z

|h|2 e−ψε dA ≤

4
η

Z

|h|2 e−ψ dA =: Λ.

On each disk Dk = D(0, k) the ratio e−ψε /e−ψ tends to one uniformly. So wε is bounded in
L2 (Dk ) for every k. By weak compactness and a diagonal choice there are εi → 0 and w ∈ L2loc
¯ shows ∂w
¯ = h. Weak lower
with wεi → w weakly in L2 (Dk ) for every k. Testing against ∂θ
semicontinuity of the norm of L2 (Dk , e−ψ dA) and the uniform convergence of the ratio give
Z

|w|2 e−ψ dA ≤ lim inf
i

Dk

Z
Dk

|wεi |2 e−ψεi dA ≤ Λ.

Let k → ∞ and use monotone convergence.
Upper evaluation bound. Let 0 ≤ a ≤ M on C and let φ be continuous with ∆φ = 2a. Fix w
and subtract from φ the logarithmic potential of a1D(w,2) . The difference is harmonic on D(w, 2),
hence equal to Re g for a holomorphic g there. For u ∈ D(w, 2) the subtracted potential is at
R
most CM = M D(0,4) | log |ζ|| dA(ζ) in modulus. Thus |φ − Re g| ≤ CM on D(w, 2). Let f be
holomorphic on D(w, 1) and suppose a ≥ m on D(w, 1). Since the unit disk has dA measure one,
the mean value inequality for |f e−g |2 gives
2 −2φ(w)

|f (w)| e

4CM

≤e

Z
D(w,1)

2 −2φ

|f | e

e4CM
dA ≤
m

Z

|f |2 ae−2φ dA.

(7)

D(w,1)

In particular, for a ∈ B, convergence in the norm of (3) implies locally uniform convergence. So
Ha is a closed subspace of a weighted L2 space, evaluations are bounded and the reproducing
kernel exists.
6


Lluis Eriksson

What planar polynomial zeros remember

5 From weighted polynomials to entire functions
Lemma 8. Let a ∈ B. Then Ka (w, w)e−2φa (w) lies between two positive constants depending only
on m, M . There is an entire F with F (0) ̸= 0 and
Z

2

|F (u)|2 e−2φa (u)+δ|u| dA(u) < ∞

for some δ > 0. For every f ∈ Ha , |f (w)|2 /Ka (w, w) → 0 as w → ∞.
Proof. The upper bound for the kernel is (7). For the rest we prove the following. Let φ be
continuous with ∆φ = 2a′ , where m′ ≤ a′ ≤ M and m′ > 0. Then for every w there is an entire f
with
Z
2 −2φ(w)
−2CM
|f (w)| e
≥e
,
|f |2 e−2φ dA ≤ C(m′ , M ).
(8)
Take the holomorphic g on D(w, 2) from the preceding paragraph, for φ and a′ . Let χ be a smooth
function of |u − w| supported on D(w, 1), equal to one on D(w, 1/2), with values in [0, 1]. Fix
R > 1 with 4/R2 ≤ 2m′ and for 0 < ε < 1 put
ψε (u) = 2φ(u) + log

|u − w|2 + ε
.
R2 + |u − w|2

A direct computation gives ∆ log(|u|2 + ε) = 4ε/(|u|2 + ε)2 ≥ 0 and ∆ log(R2 + |u|2 ) = 4R2 /(R2 +
¯ is
|u|2 )2 ≤ 4/R2 . So ψε is continuous with ∆ψε ≥ 4m′ − 4/R2 ≥ 2m′ on C. The datum h = eg ∂χ
supported in 1/2 ≤ |u − w| ≤ 1. There |eg |2 e−2φ ≤ e2CM and the logarithmic factor contributes
¯ ε = h and
at most 4(R2 + 1) to e−ψε . Proposition 7 gives vε with ∂v
Z

|vε |2 e−2φ

R2 + |u − w|2
dA ≤ C1 (m′ , M ),
|u − w|2 + ε

uniformly in ε. The weight here is at least one. So a sequence εi → 0 gives a weak limit v
¯ = h. For fixed ε′ > 0 the weights increase as ε decreases, hence lower
in L2 (e−2φ dA) with ∂v
semicontinuity gives the bound with ε′ in the weight and v in place of vε . Monotone convergence
as ε′ → 0 then gives
Z
R2 + |u − w|2
dA ≤ C1 (m′ , M ).
|v|2 e−2φ
|u − w|2
Since h = 0 on D(w, 1/2), v is holomorphic there, and the non integrable factor |u − w|−2 forces
v(w) = 0. Thus f = χeg − v is entire with f (w) = eg(w) , which gives the first part of (8). The
second follows from the bounds for χeg on D(w, 1) and for v.
With φ = φa and a′ = a, the function f in (8) has squared norm at most M C(m, M ) in Ha .
So Ka (w, w) ≥ |f (w)|2 /∥f ∥2 gives the lower bound for the kernel. With w = 0, φ = φa − δ|u|2 /2
and a′ = a − δ for some 0 < δ < m, the function F = f has the stated decay. Finally let f ∈ Ha .
By (7) and the lower kernel bound, |f (w)|2 /Ka (w, w) is at most a constant times the integral of
|f |2 ae−2φa over D(w, 1), which tends to zero as w → ∞.
The transformed spaces. Assume (1) and write φn = φbn . In view of (5) and the change of
√
variables z = z0 + u/ n, the map
√
p 7−→ n−1/2 e−gn (u) p(z0 + u/ n)
is an isometry from the polynomials of degree less than n with the norm ∥ · ∥n onto a space Hn of
R
entire functions with squared norm |f |2 bn e−2φn dA. Denote the kernel of Hn by Kn . The image
of Pn is the Gaussian function Gn with covariance Kn . Its zero measure is Zn , since the factor
e−gn has no zeros. Note that Kn (u, u) > 0 everywhere, since Hn contains e−gn .
7


Lluis Eriksson

What planar polynomial zeros remember

6 Convergence of kernels and of Gaussian functions
Proposition 9. In each of the following two situations, the kernels converge locally uniformly on
C × C to Ka , together with all derivatives.
1. Assume (1), let bn → a weakly along a subsequence and consider Kn along it.
2. Let ak → a in B and consider Kak .
Proof. We write the proof for the first situation and indicate the single change for the second, in
which bn , φn , Hn are replaced by ak , φak , Hak . By Lemma 6, φn → φa locally uniformly. Fix a
compact set. For large n we have bn ≥ m on its unit neighborhood, so (7) holds there with φn
and bn , with a constant independent of n.
Upper bound. Let fn ∈ Hn have norm at most one. By (7) and the uniform bounds for φn ,
the sequence is locally uniformly bounded for large n, hence normal. Suppose fn → f locally
uniformly along a further subsequence. On every disk D about zero
Z

|fn |2 bn e−2φn dA −→

Z

D

|2 e−2φn

|f |2 ae−2φa dA,

D

|f |2 e−2φa

since |fn
→
uniformly on D and the limit times 1D is an integrable test
function. Hence ∥f ∥Ha ≤ 1. Applying this to unit vectors with |fn (w)|2 = Kn (w, w) gives
lim supn Kn (w, w) ≤ Ka (w, w) for each w.
Lower bound. Merely cutting off an entire function would lose the degree constraint, so a global
correction is needed. Fix f ∈ Ha of norm one and w ∈ C. For R > |w| + 1 choose χR with values
¯ R | ≤ C/R. For all sufficiently
in [0, 1], equal to one on D(0, R), supported in D(0, 2R), with |∂χ
large n we have ∆(2φn ) = 4bn ≥ 4m on D(0, 3R), while 2φn is subharmonic on C. Proposition 7
¯ n = f ∂χ
¯ R and
with η = 4m gives vn with ∂v
Z

|vn |2 e−2φn dA ≤

C2
mR2

Z

|f |2 e−2φn dA.

(9)

R<|u|<2R

As n → ∞ the right side tends to C 2 /(mR2 ) times R<|u|<2R |f |2 e−2φa dA ≤ 1/m. In the norm of
Hn the squared cost of vn is at most M times the left side. The function vn is holomorphic on
D(0, R), so (7) at w gives lim supn |vn (w)| ≤ Cw /R.
R

Put hn = χR f − vn . It is entire, and
Z

R

|hn |2 e−2φn dA < ∞ by (9). We claim hn ∈ Hn . By (5),
√

|egn (u) hn (u)|2 e−2nV (z0 +u/ n) dA(u) < ∞.

C

√
For each fixed n, nV (z0 + u/ n) = n log |u| + On (1) at infinity by compact support of ν.
P
k
Write egn hn =
k ck u . Integrating in circles, the integral over |u| > ρ is comparable to
R
P
2 ∞ 2k−2n+1 dr. This is finite only if c = 0 whenever 2k − 2n + 1 ≥ −1, including the
k
k |ck | ρ r
borderline logarithmic divergence at k = n − 1. Thus egn hn is a polynomial of degree at most
n − 2, which suffices for either dimension convention, and hn ∈ Hn . This paragraph is the only
place where the two situations differ. In the second one, hk is entire with finite norm in Hak and
there is nothing to prove.
The squared weighted norm |χR f |2 bn e−2φn dA converges to |χR f |2 ae−2φa dA ≤ 1, as in the
upper bound. By the triangle inequality lim supn ∥hn ∥Hn ≤ 1 + C ′ /R with C ′ depending only on
m, M . Since Kn (w, w) ≥ |hn (w)|2 /∥hn ∥2 and hn (w) = f (w) − vn (w),
R

R

lim inf
n

q

Kn (w, w) ≥

|f (w)| − Cw /R
.
1 + C ′ /R
8


Lluis Eriksson

What planar polynomial zeros remember

p

Let R → ∞ and take f = Ka (·, w)/ Ka (w, w) to get lim inf n Kn (w, w) ≥ Ka (w, w).
Polarization. The inequality |Kn (u, v)|2 ≤ Kn (u, u)Kn (v, v) and the upper bound in (7) show
that the Kn are locally uniformly bounded. They are holomorphic in (u, v̄), hence form a normal
family. Let L be a limit along a further subsequence. Then L is holomorphic in (u, v̄) and
L(u, u) = Ka (u, u) by the two bounds. The Taylor coefficients of a function holomorphic in (u, v̄)
are determined by the derivatives in u and ū of its restriction to v = u. So L = Ka . Every
subsequence has a further subsequence converging to Ka , so the kernels converge locally uniformly.
Convergence of derivatives follows from the Cauchy estimates.
Gaussian functions and their zeros. Let O(C) carry the topology of locally uniform
convergence. It is a Polish space. Let Nf denote the Polish space of locally finite measures on C
with the vague topology, and Z(f ) ∈ Nf the zero measure of f ̸= 0, with multiplicities. By the
theorem of Hurwitz, Z is continuous on O(C) \ {0}.
Lemma 10. Let Xn be random elements of O(C) with E|Xn (u)|2 ≤ κ(u) for a locally bounded
function κ. Then the laws of Xn are tight. If in addition the Xn are centered circular Gaussian
with covariances converging pointwise to K, then Xn converges in law to a centered circular
Gaussian analytic function with covariance K. In particular such a function exists for K = Ka ,
a ∈ B.
Proof. By the mean value inequality over unit disks, supD(0,k) |f |2 ≤ D(0,k+1) |f |2 dA for entire
R
f . Hence E supD(0,k) |Xn |2 ≤ D(0,k+1) κ dA =: κk by the theorem of Tonelli. Given ε > 0 let
c2k = 2k κk /ε. The set of entire f with supD(0,k) |f | ≤ ck for all k ≥ 1 is compact by the theorem
P
of Montel, and by the Markov inequality its complement has probability at most k κk /c2k = ε
under each law. This is tightness.
R

In the Gaussian case, for any points u1 , . . . , ur the vectors (Xn (ui ))i are centered circular
Gaussian with covariance matrices converging to (K(ui , uj )). So they converge in law to the
centered circular Gaussian vector with that covariance. Evaluations at the points of a countable
dense set are continuous and separate the points of the Polish space O(C), hence generate its
Borel sets. So a law on O(C) is determined by its finite dimensional marginals. By the theorem of
Prokhorov every subsequence of Xn has a further subsequence converging in law, and all such
limits have the same marginals, hence the same law. This law is that of a centered circular
Gaussian analytic function with covariance K.
For existence, take Xn = j≤n ξj ej for an orthonormal basis (ej ) of Ha . The covariances are
P
partial sums of Ka (u, v) = j ej (u)ej (v) and are bounded on the diagonal by Ka (u, u), which is
locally bounded by Lemma 8.
P

Proof of the forward implications in Theorem 3. Let bn → a weakly along a subsequence. By
Proposition 9 the covariances Kn of Gn converge locally uniformly to Ka . Each Kn is continuous,
so supn Kn (u, u) is locally bounded. By Lemma 10, Gn converges in law in O(C) to the Gaussian
function G with covariance Ka . Since Ka (0, 0) > 0, the variable G(0) is a nondegenerate Gaussian,
so G =
̸ 0 almost surely. The map Z is continuous off the zero function, and the continuous
mapping theorem gives Zn = Z(Gn ) ⇒ Z(G) = Za .
For the means, let X be a centered circular Gaussian analytic function with covariance
p
K and K(u, u) > 0 on C. Then X(u)/ K(u, u) is a standard complex Gaussian ξ, so
E log |X(u)| = 12 log K(u, u) + E log |ξ|, and E| log |X(u)|| is locally bounded. The zero measure of
X is (2π)−1 ∆ log |X| relative to dx dy in the sense of distributions. Integrating against a test
function and using the theorem of Fubini gives the mean zero measure 14 ∆ log K(u, u) dA. This is
9


Lluis Eriksson

What planar polynomial zeros remember

the Edelman Kostlan formula [12, 18]. It applies to Gn and to G and proves (4). The intensities
1
4 ∆ log Kn (u, u) converge locally uniformly with all derivatives, by the derivative convergence in
Proposition 9 and positivity of Ka (u, u). In particular EZn → Ia dA vaguely.

7 Recovering a rough density from the mean zeros
Suppose Ia = Ic for two densities in B. By (4) the difference of the logarithms of the kernel
diagonals is harmonic on C. Write it as 2 Re g with g entire, choosing the order so that Kc (u, u) =
|eg(u) |2 Ka (u, u). Both sides of
Kc (u, v) = eg(u)+g(v) Ka (u, v)
are holomorphic in (u, v̄) and agree for v = u, hence they agree everywhere, as in the polarization
step of Proposition 9. Thus f 7→ eg f maps Ha unitarily onto Hc . Indeed it maps Ka (·, v) to
e−g(v) Kc (·, v), it preserves the inner products of these kernel vectors, and their spans are dense in
the two spaces. This is the Gaussian rigidity step of [18].
From norms to measures. Use F from Lemma 8. Every polynomial multiple of F belongs
to Ha , since a ≤ M . Equality of inner products of pF and qF with those of their images, for
monomials p, q, gives identical mixed moments in u, ū for the finite measures
µ1 = |F |2 ae−2φa dA,

µ2 = |F |2 ce2 Re g−2φc dA.
2

The first measure has a finite exponential moment eδ|u| dµ1 . Expanding the exponential, equality
of the moments of |u|2 and monotone convergence give the same finite value for µ2 . Consequently,
for each ζ ∈ C, the series for ei Re(uζ̄) may be integrated term by term against both measures, by
domination with e|ζ||u| . So the Fourier transforms agree and µ1 = µ2 . The zeros of F form a
Lebesgue null set. Dividing the densities and taking logarithms yields, almost everywhere,
R

log(c/a) = 2(φc − φa − Re g).
Let h denote the right side. It is continuous, and |h| ≤ H0 := log(M/m) everywhere, since this
holds almost everywhere. Moreover c = aeh almost everywhere, so as distributions
∆h = 4(c − a) = 4a(eh − 1).

(10)

Uniqueness on the plane. We show h = 0. The right side of (10) is bounded, and h is a
difference of logarithmic potentials of bounded densities plus a harmonic function. The gradient
of such a potential is the convolution of the density with a kernel of size 1/|u|, which is locally
integrable. So h is continuously differentiable. Since t 7→ (et − 1)/t is positive and increasing,
q := 4a

eh − 1
1 − e−H0
≥ q0 := 4m
>0
h
H0

where h ̸= 0, and we set q = 4a where h = 0. Then ∆h = qh with q bounded and measurable. Fix
a point, take it as origin of coordinates (x, y) and let Q be the open square |x|, |y| < R. Put
√
√
cosh( q0 x) + cosh( q0 y)
β(x, y) = H0
.
√
cosh( q0 R)
Then β > 0, ∆β = q0 β, and β ≥ H0 ≥ |h| on the boundary of Q. Let w = h − β. It is continuously
differentiable on the closed square and w ≤ 0 on the boundary. We claim w ≤ 0 in Q.
10


Lluis Eriksson

What planar polynomial zeros remember

For ε > 0 the function wε = (w − ε)+ is Lipschitz and vanishes near the boundary of Q. Its
gradient equals ∇w on {w > ε} and zero elsewhere, almost everywhere. Mollifying wε gives test
functions θi → wε uniformly with ∇θi → ∇wε in L2 and supports in a fixed compact subset of Q.
R
R
The distributional identity ∆w = qh − q0 β reads ∇w · ∇θi = − (qh − q0 β)θi , with respect to
area. Both sides pass to the limit, since ∇w and qh − q0 β are bounded on Q. Therefore
Z
{w>ε}

|∇w|2 = −

Z

(qh − q0 β) wε .

On {w > ε} we have h > β > 0, so qh − q0 β ≥ q0 (h − β) > 0 there. The right side is thus at most
zero, and ∇wε = 0 almost everywhere. A Lipschitz function with vanishing gradient and compact
support in Q is zero. So w ≤ ε for every ε, which is the claim.
The function −h satisfies ∆(−h) = q · (−h) with the same q, so the same argument gives
√
−h ≤ β. At the center, |h| ≤ β(0, 0) = 2H0 / cosh( q0 R). Let R → ∞. The point was arbitrary,
so h = 0 everywhere, hence c = a almost everywhere. This proves that a 7→ Ia is injective on B.
Completion of Theorems 3 and 1. Work within N . The first statement implies the other two with
the stated limits by Section 6. Conversely, bounded sets of L∞ are weakly star compact and
metrizable on tests in L1 , so every subsequence of bn has a further subsequence converging weakly,
and every such limit lies in B. Suppose the third statement holds, with limit µ. If a and a′ are
tangents along two subsequences of N , the forward implication gives Ia dA = µ = Ia′ dA. Both
intensities are continuous, so Ia = Ia′ and a = a′ by injectivity. Hence bn converges along N .
Suppose instead the second statement holds. Then for two tangents the processes Za and Za′
have the same law, hence the same mean measure, and again a = a′ . This reasoning requires no
exchange of expectation with a weak limit of point processes.
For a = λ one checks that φ = λ|u|2 /2 is a solution of ∆φ = 2λ, and the monomials are
orthogonal in (3) with squared norms j!/λj . So Kλ = eλuv̄ for this solution, Zλ = Pλ and Iλ = λ.
Theorem 1 is the special case of Theorem 3 with constant tangent, using injectivity once more for
the statement on means.
Scale check. For the uniform unit disk the potential inside is (|z|2 − 1)/2. At zero the scaled
√
2
norm thus has weight e−|u| on |u| < n up to a common scalar. The monomial squared norms
in this convention tend to j!. In particular the intensity tends to one. This fixes the factor of two
in the potential exponent independently of any radial limit formula. When comparing constants
with other sources, one should compare the norms themselves.

8 How many limits can occur at one point?
Theorem 3 distinguishes even densities with identical radial averages. We describe the range of
this phenomenon. The space B is a weakly star closed bounded subset of L∞ (C), the dual of the
separable space L1 (C). So it is compact and metrizable.
Proposition 11. The maps sending a ∈ B to the law of Za and to the measure Ia dA are
homeomorphisms onto their images, for the topology of weak convergence of laws on Nf and the
vague topology respectively.
Proof. Let ak → a in B. By the second case of Proposition 9, Kak → Ka locally uniformly with
all derivatives. As in the proof of the forward implications in Section 6, Lemma 10 then gives
convergence in law of the Gaussian functions, the continuous mapping theorem gives Zak ⇒ Za ,
and derivative convergence gives Iak → Ia locally uniformly. So both maps are continuous. Both
11


Lluis Eriksson

What planar polynomial zeros remember

are injective by Section 7, since the law of Za determines its mean measure. A continuous injective
map from a compact space to a Hausdorff space is a homeomorphism onto its image.
Corollary 12. Assume (1). If Zn converges in law along the full sequence, the limit is Za for a
density a ∈ B depending only on the angle. Conversely every such law occurs for some background.
At a single point of a single background the family of subsequential limits can contain Za for every
a ∈ B.
Proof. By Theorem 3, convergence of Zn gives bn → a weakly. Fix s > 0 and take kn to be the
p
nearest integer to n/s2 . Then bn (su) = bkn (λn u) with λn = s kn /n → 1. For a test function h,
the integrals of h against bkn (λn ·) and against bkn differ by at most M ∥λ−2
n h(·/λn ) − h∥L1 → 0.
R
R
The former integrals converge to h(u)a(su) dA and the latter to ha dA. Thus a(s ·) = a almost
everywhere for each s. In logarithmic polar coordinates this is translation invariance in the
radial coordinate, so a depends only on the angle. Conversely put such an angular density on a
sufficiently small disk at zero and complete to mass one by a bounded density on an outer annulus.
For the last assertion choose a sequence (aj )j≥2 in B such that {aj : j ≥ J} is dense in B for
every J. For instance, list a countable dense subset so that each of its elements appears infinitely
often. Choose integers nj increasing so fast that the annuli
√
√
1/(j nj ) < |z| < j/ nj ,

j ≥ 2,

√
are disjoint inside a small disk D(0, r0 ). Set b(z) = aj ( nj z) on the jth annulus, fill the rest of
the disk by a constant in [m, M ], and complete the mass as above. On any fixed compact set,
bnj − aj is eventually supported in |u| ≤ 1/j and bounded by M , so its integral against every test
function tends to zero. Given a ∈ B choose j1 < j2 < · · · with aji → a. Then bnji → a weakly
and Theorem 3 gives Za as a limit along this subsequence.
Two consequences. Take m < 1 < M . The closed subset of B consisting of densities with
circular mean one for almost every radius admits the same construction within the unit disk, using
the constant one on the gaps and no outer annulus. The original disk masses are then exactly r2
for all r ≤ 1. Testing against radial functions shows that all tangents retain circular mean one for
almost every radius. Thus the subsequential limits are exactly the family indexed by that subset,
including both the planar law and nonstationary laws. Indeed a stationary law has constant
intensity, which forces a constant tangent by injectivity and the constant density calculation.
At the other extreme a Lebesgue point is unnecessary. Take 1 + 12 cos(1/|z|) near zero and
complete the mass. The oscillating term vanishes weakly on rescaling, by polar integration,
substitution s = 1/r and the Riemann Lebesgue lemma. Its absolute value has positive limiting
disk average by the same argument with uniform trigonometric approximation of | cos |. So zero is
not a Lebesgue point, and Theorem 1 gives the planar law.

9 A normalization determined by many evaluations
We now prove Theorem 5. Work along the given subsequence. Denote by Fn the image of the
polynomial with the new coefficients under the map of Section 5, and by G the Gaussian function
with covariance Ka . Then EFn (u)Fn (v) = Kn (u, v), and the first part of Lemma 10 gives tightness
of the Fn in O(C), using only second moments.
Sufficiency.
Assume Ln → 0 locally uniformly. A real linear combination of real and
P
imaginary parts of Fn at finitely many points ui has the form j Re(cnj ξj ) with |cnj | ≤

12


Lluis Eriksson

What planar polynomial zeros remember

p

C maxi Ln (ui ) Kn (ui , ui ) → 0 uniformly in j and
X (

E |cnj ξj |2 1{|cnj ξj |>ε} ≤
)

X

j

P

2
j |cnj | bounded. For ε > 0,

|cnj |2 E |ξ|2 1{|ξ|>ε/ maxj |cnj |} −→ 0
(

)

j

by integrability of |ξ|2 . This is the condition of Lindeberg. The second moments, with Eξ = 0,
Eξ 2 = 0 and E|ξ|2 = 1, are those of the Gaussian case and converge to those of G. So the finite
dimensional laws of Fn converge to those of G. With tightness and the determination of laws by
marginals from the proof of Lemma 10, Fn → G in law in O(C), and the zeros converge to Za as
before.
Necessity, first step. Let ξ be circular. Pass to any further subsequence along which Fn
converges in law in O(C), and call the limit F . Put
k(u, v) = p

Ka (u, v)
.
Ka (u, u)Ka (v, v)

By the last statement of Lemma 8, applied to the functions Ka (·, wi ), one may choose points
w1 , w2 , . . . recursively with |k(wi , wj )| ≤ 2−j for all i < j. We claim that for H = F and H = G,
N
|H(wj )|2
1 X
−→ 1
N j=1 Ka (wj , wj )

in L1 as N → ∞.

(11)

q

A finite matrix argument. For the first N evaluations of Fn divide each by Kn (wj , wj ).
Their vector is Aξ for an N × n matrix A with unit row norms. The matrix AA∗ tends entrywise
to (k(wi , wj ))i,j≤N as n tends to infinity for fixed N . Put B = A∗ A/N . Then
2

lim sup tr(B ) ≤

tr B = 1,

N +2

n

−j
N +1
j≥2 (j − 1)4
≤
.
2
N
N2

P

Truncate each coefficient to η = ξ1{|ξ|≤T } . The variables remain centered and circular. Let
σT2 = E|η|2 . Expanding the quadratic form, independence and vanishing second complex moments
give
E(η ∗ Bη) = σT2 ,

Var(η ∗ Bη) = σT4 tr(B 2 ) + (E|η|4 − 2σT4 )

X

Bii2 ≤ (1 + T 4 ) tr(B 2 ).

i

The difference ξ − η has centered circular independent entries of variance 1 − σT2 . Cauchy Schwarz
applied to ∥Aξ∥2 − ∥Aη∥2 ≤ ∥A(ξ − η)∥ (∥Aξ∥ + ∥Aη∥) bounds the expected absolute change of
q

the quadratic form on truncation by 2 1 − σT2 . The expected absolute deviation from one is lower
semicontinuous under convergence in law, and the normalized evaluations of Fn converge jointly
in law to those of F . So we may pass to the limit in n. The resulting bound for the expected
absolute deviation of the average in (11) from one is
q

2 1 − σT2 + (1 − σT2 ) +

q

(1 + T 4 )(N + 1)/N.

Taking N to infinity and then T to infinity proves (11) for F . For G the vector of normalized
evaluations is Σ1/2 γ with Σ = (k(wi , wj )) and γ standard Gaussian. The same variance formula
with B = Σ/N and E|γ1 |4 = 2 gives variance tr(B 2 ) ≤ (N + 1)/N 2 .

13


Lluis Eriksson

What planar polynomial zeros remember

10 Why zero convergence forces delocalization
By (11), F is almost surely not identically zero. Assume that the zeros of Fn converge in law
to Za along the given subsequence. Since Z is continuous off the zero function, Z(Fn ) ⇒ Z(F )
along the further subsequence. So Z(F ) and Z(G) have the same law.
Lemma 13. Let X and Y be random elements of O∗ = O(C) \ {0} whose zero measures have the
same law. Then there are random elements X ′ and Y ′ on one probability space, with the laws of
X and Y , such that Z(X ′ ) = Z(Y ′ ) almost surely.
Proof. The space O∗ is an open subset of a Polish space, hence Polish, and Z : O∗ → Nf is
continuous. Let µX , µY be the two laws on O∗ and ρ their common image under Z. By the
disintegration theorem for Borel maps between Polish spaces [14, Chapter 6], there is a probability
R
kernel ζ 7→ µζX from Nf to O∗ with µX = µζX ρ(dζ) and µζX (Z −1 {ζ}) = 1 for ρ almost every ζ.
Take the analogous kernel for Y and define a law on O∗ × O∗ by
Z

π=

µζX ⊗ µζY ρ(dζ).

Its marginals are µX and µY . For ρ almost every ζ the product µζX ⊗ µζY is carried by Z −1 {ζ} ×
Z −1 {ζ}, which lies in the closed set {(f, g) : Z(f ) = Z(g)}. So π gives that set full measure. Let
(X ′ , Y ′ ) have law π.
Apply the lemma to F and G and keep their names for the coupled pair. All statements below
that involve only one of the two functions are unaffected, since the marginal laws are unchanged.
A harmonic comparison. In this coupling F and G have the same zeros with the same
multiplicities. So F/G extends to an entire function without zeros, and h = log |F/G| is harmonic
on C. For every fixed w, G(w) ̸= 0 almost surely. Convergence in law gives E|F (w)|2 ≤
lim inf n E|Fn (w)|2 = Ka (w, w). Using log+ t ≤ t2 ,
+

Eh (w) ≤ E log

+ p |F (w)|

Ka (w, w)

p

+ E log

+

Ka (w, w)
1
≤ 1 + E log+ G =: c0 .
|G(w)|
|ξ1 |

Here ξ1G is standard complex Gaussian. In particular no lower tail estimate for F (w) has been
assumed, and c0 does not depend on w.
For a fixed center w, let MR be the average of h+ on the circle of radius R about w. By the
theorem of Tonelli EMR ≤ c0 . The lemma of Fatou along integer radii gives E lim inf R MR ≤ c0 , so
lim inf R MR < ∞ almost surely. Since |h| = 2h+ − h and the circle average of h is h(w), the circle
average of |h| is 2MR − h(w). Differentiating the Poisson formula at the center gives ∂h(w) = R−1
times the circle average of h(w + Reiθ )e−iθ , hence
|∇h(w)| ≤

2
(2MR − h(w)).
R

Taking a sequence of radii along which MR stays bounded shows ∇h(w) = 0 almost surely. Apply
this on a countable dense set of centers and use continuity of ∇h. Hence h is constant, so the
entire function F/G has constant modulus and is a constant C, which is random. Both averages
in (11) tend to one in probability, and their ratio is |C|2 for every N . So |C| = 1 almost surely.
The obstruction from one summand. Every F (w) is circular, as a limit in law of circular
variables. A circular variable X has the law of Θ|X| with Θ uniform on the unit circle and
14


Lluis Eriksson

What planar polynomial zeros remember

independent of |X|, so its law is determined by the law of its modulus. Now |F (w)| = |G(w)|
almost surely, so F (w) is centered complex Gaussian with variance Ka (w, w).
Suppose delocalization fails along the given subsequence. Then there are R, δ > 0, a further
subsequence, points un with |un | ≤ R and indices jn such that the coefficient cn of ξjn in Fn (un )
satisfies |cn |2 ≥ δ 2 Kn (un , un ). Extract again so that un → w, so that Fn → F in law as above,
and so that cn → c. This is possible since |cn |2 ≤ Kn (un , un ) is bounded. By the locally uniform
convergence of the kernels, |c|2 ≥ δ 2 Ka (w, w) > 0. The map (f, u) 7→ f (u) is continuous on
O(C) × C, so Fn (un ) → F (w) in law.
Write Fn (un ) = cn ξjn + Yn . The two summands are independent and Yn has bounded variance,
hence a further limit in law Y . So the Gaussian variable F (w) has the law of cξ + Y with
independent summands. The decomposition theorem of Cramér [8] states that if a sum of two
independent real random variables is normal, then each summand is normal, possibly degenerate.
Apply it to the real part of eiα (cξ + Y ) for each real α. Every real linear functional of cξ, regarded
as a vector in R2 , is then normal, so cξ is a Gaussian vector. It is circular with c ̸= 0, so ξ is
complex Gaussian. This contradiction proves Theorem 5.
Circularity is used only in the converse, to identify one complex marginal from its modulus and
to preserve the elementary moment identities under truncation. For example, with coefficients
uniform on the unit circle, normalized monomials for a uniform disk fail the test at zero. The
Fourier basis of Section 3 restores the planar law for the very same inputs.

11 A variational calculation at the center
Write u = reiθ , s = r2 , c = cos(4θ), x = tc and y = t2 , with |t| ≤ 1/8. The potential
φ(u) = s/2 − xs/6
satisfies ∆φ = 2at since ∆(sc) = −12c off zero. Its gradient is O(r), so there is no singular term
at zero. Relative to dγ = e−s dA, the norm measure in (3) is W dγ with W = (1 + x)exs/3 .
For j = 0, 1 let mj be the minimum squared norm given [uj ]f = 1, where brackets extract a
Taylor coefficient. These functionals are bounded by local evaluation and the Cauchy formula.
P
The squared norm of the functional is 1/mj . Expand Kat (u, v) = k,l κkl uk v̄ l . Then κjj is the
squared norm of [uj ], that is 1/mj . Invariance of the space under u 7→ iu implies κkl = 0 unless
k − l is a multiple of four. Thus
Kat (u, u) = 1/m0 + |u|2 /m1 + O(|u|4 ),

Iat (0) = ∂ ∂¯ log Kat (u, u) u=0 = m0 /m1 .

Primal and dual tests. For j = 0, 1 put
qj =

(j + 2)!/2 + (j + 3)!/6
,
(j + 4)!

1
q0 = 12
,

7
q1 = 120
.

Test the minimum with fj = uj (1 − qj tu4 ). Test its dual with
hj = uj (1 + x + xs/3 − qj tu4 ).
The dual identity is
Z

f hj dγ = j! [uj ]f

for every f ∈ Hat and 0 ≤ j < 4.

(12)

We use it only for j = 0, 1, where j! = 1 and the right side is [uj ]f . For larger j one would have to
R
divide hj by j!. To prove (12), note first that |hj |2 W −1 dγ < ∞ for |t| ≤ 1/8, so f hj is absolutely
15


Lluis Eriksson

What planar polynomial zeros remember

integrable against γ by Cauchy Schwarz with the reciprocal weights W and W −1 . By the theorem
P
of Fubini we may integrate first over each circle, where the Taylor series f = k ck uk converges
uniformly. The term uj of hj picks out cj r2j . The factor x = t(e4iθ + e−4iθ )/2 in uj (x + xs/3) picks
out cj+4 and, for j < 4, nothing else, since cj−4 does not exist. It contributes 2t cj+4 r2j+4 (1 + s/3).
R
The last term contributes −qj tcj+4 r2j+8 . Integrating in s with 0∞ sk e−s ds = k! gives
j! cj + t cj+4

( (j + 2)!

2

+

)
(j + 3)!
− qj (j + 4)! = j! cj
6

by the choice of qj . No density assertion for polynomials is needed. Now let j ≤ 1 and [uj ]f = 1.
R
Then (12) and Cauchy Schwarz give 1 ≤ ∥f ∥2 |hj |2 W −1 dγ. Consequently, with
Z

Uj =

2

|fj | W dγ,

Z

Dj =

|hj |2 W −1 dγ,

we have 1/Dj ≤ mj ≤ Uj and
(D0 U1 )−1 ≤ Iat (0) ≤ U0 D1 .

(13)

The choice of qj has a second purpose. The first variation of W fj at t = 0 is
(

)

uj (1 + s/3)c − qj u4 .
Thus hj is the linear Taylor approximation to W fj , the vector that would give equality in the
weighted Cauchy Schwarz bound for fj . The two tests capture the same quadratic response of the
minimum. The estimates below make this precise with a quartic remainder.
Closed forms. Since t Re u4 = xs2 , we have |fj |2 = sj (1 − 2qj xs2 + qj2 ys4 ) and |hj |2 =
R
sj (H 2 −2qj xs2 H +qj2 ys4 ) with H = 1+x+xs/3. Integrate in s at fixed angle, using 0∞ sk e−λs ds =
k! λ−(k+1) with λ = 1 − x/3 for Uj and λ = 1 + x/3 for Dj . Both are at least 23/24. Write
µk = (j + k)! λ−(j+k+1) . The radial integrals are
TjU = (1 + x) µ0 − 2qj xµ2 + qj2 yµ4 ,
(

TjD =

(1 + x)2 µ0 + 23 x(1 + x)µ1 +

)

(14)

(1 2
)
2
2
2
9 x − 2qj x(1 + x) µ2 − 3 qj x µ3 + qj yµ4

1+x

,

(15)

and Uj , Dj are their averages over the angle. Write ⟨·⟩ for that average.

12 Eight polynomial inequalities
Each of (14) and (15) is a rational function of x plus y times another. The law of x = t cos(4θ)
under the angular average is symmetric. So only the even part in x matters. Write v = x2 and
denote the even part by R(v) + yS(v), where R comes from the terms without y. There are four
rows, U0 , D0 , U1 , D1 , and for each of them two rational functions R, S of v. Their denominators
divide
Ej (v) = 14400 (1 − v)(9 − v)j+5 ,
which is positive on 0 ≤ v ≤ 1/64. For the rows Uj the factor 1 − v is not needed. We keep it for
a uniform layout. So NR = Ej R and NS = Ej S are polynomials. They have integer coefficients,
listed in Appendix A. On 0 ≤ v ≤ 1/64 we claim
3600R(v) ≤ 3600 + rv + Av 2 ,

3600S(v) ≤ s0 + Bv,

(16)

with the constants in the table below. Here r = 3600R′ (0) and s0 = 3600S(0) are forced, while A
and B are convenient integers chosen by us. Any choice for which the verification below succeeds
would serve. The table also gives d = r/2 + s0 and an integer upper bound e for 3A/8 + B/2.
16


Lluis Eriksson

What planar polynomial zeros remember

U0
D0
U1
D1

r

s0

A

B

d

e

−800
−1600
−2280
−3600

600
600
1470
1470

−1044
−1980
−3888
−6480

2052
2664
6480
8064

200
−200
330
−330

720
720
1800
1800

Exact sign check. For each row the following two polynomial identities hold, with polynomials
pR , pS whose integer coefficients are listed in Appendix A.
(3600 + rv + Av 2 )Ej − 3600NR = v 2 pR (v),

(s0 + Bv)Ej − 3600NS = v pS (v).

(17)

Given the appendix, checking (17) and the relations NR = Ej R, NS = Ej S is a finite expansion
of polynomials with rational coefficients. For a polynomial p(v) = c + vq(v) define recursively
β(0) = 0,

β(c + vq) = c + min(0, β(q))/64.

Then p(v) ≥ β(p) for 0 ≤ v ≤ 1/64. Indeed by induction q(v) ≥ β(q), so vq(v) ≥ vβ(q), and
vβ(q) ≥ min(0, β(q))/64 in both cases of the sign of β(q). The eight values of β are as follows.
All are positive.
U0
D0
U1
D1
β(pR ) 19273593600 17006112000 176863564800 272097792000
β(pS ) 25918574400 1330570800 181885682250 94118201100
Since Ej > 0, (17) gives (16). Since ⟨v⟩ = y/2 and ⟨v 2 ⟩ = 3y 2 /8, averaging R(v) + yS(v) over the
angle gives, for each row,
dy + ey 2
⟨R + yS⟩ ≤ 1 +
.
(18)
3600
Completion of Theorem 4. The four quantities are positive. Multiplying the bounds (18)
gives U0 D1 < 1 − 13y/360 + 7y 2 /10 and D0 U1 < 1 + 13y/360 + 7y 2 /10. For both products the
slack times 36002 /y 2 is 66000 ∓ 122400y − 1296000y 2 , positive for 0 < y ≤ 1/64. Use (13) and
1/(1 + z) ≥ 1 − z for z ≥ 0. Since 13/360 − 7/640 > 1/40 and 13/360 + 7/640 < 1/20, all stated
(
)
7
1 13
inequalities follow. The endpoint values are 1 − 64
360 ± 640 .

13 A direct finite degree obstruction
There is a second way to see the failure of universality. It uses only the disk inner product and
the two upper tests U0 , D1 . Fix t = 1/8 and z0 = 0 in the example of Section 2. Let In be the
intensity of the scaled zeros relative to dA.
Theorem 14. For every n ≥ 262144 one has In (0) < 4095/4096.
Proof. Inside the unit disk the potential at reiθ is
V = (r2 − 1)/2 + x(−r2 /6 + r4 /8).
Outside it is log r − x/(24r4 ). Indeed the values and normal derivatives match, the distributional
Laplacian is 2b and the difference from log r tends to zero at infinity. Scaling and dropping
2
a common constant gives norm measure Wn dγ on s ≤ n, with Wn = W e−xs /(4n) . The same
rotational argument as in Section 11 gives the ratio of minimum norms.
17


Lluis Eriksson

What planar polynomial zeros remember

Use f0 unchanged. For the dual test h1 , set Mk = 0n sk e−s ds and replace q1 by q ′ =
(M3 /2 + M4 /6)/M5 . Then divide the test by M1 to extract exactly the linear coefficient. Since
0 ≤ k! − Mk ≤ (k + 1)!/n,
R

q1 (1 − 5/n) ≤ q ′ ≤ q1 /(1 − 6/n),

|q ′ − q1 | ≤ 1/n,

q ′ ≤ 1/8.

Write G = 1 + s2 /96, J = 9/8 + s/24 + s2 /64. Then |f0 | ≤ G and both unnormalized dual tests
√
√
have modulus at most sJ. Their difference is at most s s2 /(8n). On s ≤ n, both signs satisfy
Wn±1 , W ±1 ≤ 2es/24 ,

|Wn±1 − W ±1 | ≤ 2es/24 s2 /(32n)

by the mean value theorem. Thus the primal test and the dual test before the M1 correction cost
at most U0 + C0 /n and D1 + C1 /n, respectively, where
1
(C0 , C1 ) = 16

Z ∞

(s2 G2 , s3 J(J + 8))e−23s/24 ds,

C0 < 1,

C1 < 8.

0

These inequalities follow by integrating each sk as k!(24/23)k+1 . Since M1−2 ≤ 1 + 5/n, D1 ≤ 1
and U0 ≤ 2, we obtain
In (0) ≤ (U0 + 1/n)(D1 + 15/n) ≤ U0 D1 + 32/n < 1 − 1/2560 + 32/n < 4095/4096.

To use this directly, take Gaussian functions in the scaled norm above. Evaluations are locally
bounded in variance by the mean value inequality, and the constant test bounds the variance at
zero away from zero. Along a converging kernel subsequence the functions converge in law by
Lemma 10, and the limiting intensity at zero obeys the same weak upper bound. Continuity near
zero excludes the planar law of unit intensity. This argument needs no inverse theorem.

14 Reproducing the arithmetic and the formal scope
What the paper itself contains. The proof of Theorem 4 depends on computation only
through the relations NR = Ej R, NS = Ej S, the identities (17) and the eight values of β.
Appendix A prints all sixteen coefficient arrays, so these can be checked with any computer algebra
system, or by hand, from this document alone. For example, for U0 the closed form (14) reads
(

(1 + x)

1
x/3
y/6
−
+
.
3
1 − x/3 (1 − x/3)
(1 − x/3)5
)

The even part of its first two terms is R = NR /E0 with the array NR of the row U0 , and the first
coefficients give r = 3600(NR,1 − E0,1 )/E0,0 = −800.
Exact Python. The accompanying file exact.py derives all arrays from the squared moduli
by integer and rational polynomial arithmetic, with no fitting and no floating point numbers.
It regenerates the appendix and compares it, and the Lean tables, with the stored copies. The
tests integrate the expanded monomials directly, and also substitute v = z/(1 + 64z) and clear
denominators to confirm positivity on z ≥ 0 by nonnegative coefficients, independently of the
recursion β.
What is checked in Lean. The file Tangent.lean is compiled with Lean 4.36.0, commit
611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9. It imports only the core library Init. It uses
no external library. Its scope is the following arithmetic and nothing more.
18


Lluis Eriksson

What planar polynomial zeros remember

1. table. For each of the four rows and every rational x with x2 ≤ 1/64, the two inequalities
(16) hold at v = x2 . Here R and S are defined inside Lean as the even parts of the closed
forms (14) and (15), as rational expressions in x. The proof goes through cleared, which
is (17) for rational x in the same range, through lowerQ_le, which is p(v) ≥ β(p) for all
integer coefficient lists and rational 0 ≤ v ≤ 1/64, and through floors, which evaluates the
eight values of β.
2. identity. The identities (17), with the denominators cleared, hold for every integer x. Two
polynomials that agree at all integers coincide. So no count of degrees or interpolation nodes
is required. The ten theorems sample0 to sample9 of the earlier version, which evaluate the
same identities at x = 0, . . . , 9, are retained but are now redundant.
3. angular, upperProduct, lowerProduct, strict_drop and endpoints. The relations d =
r/2 + s0 and 3A/8 + B/2 ≤ e, the two product inequalities for rational 0 < y ≤ 1/64 after
clearing denominators, and the numerical comparisons at the end of Section 12.
4. disk_constants, normalizer and disk_slack. The inequalities C0 < 1, C1 < 8, M1−2 ≤
1 + 5/n in the cleared form n3 ≤ (n + 5)(n − 2)2 , and the final numerical chain in the proof
of Theorem 14.
The following steps are not formalized and rest on the proofs in this article alone. First, that
the closed forms (14) and (15) equal the radial integrals, which is the Gamma integral. Second,
the angular averages ⟨v⟩ = y/2 and ⟨v 2 ⟩ = 3y 2 /8 and the reduction to the even part. Third, the
passage from rational to real arguments, which is immediate by continuity but is not stated in
Lean. Fourth, the variational sandwich (13), the estimates of Section 13 that precede its final
arithmetic, and all of the analysis and probability in Sections 4 to 10. No theorem of this paper
should be read as formally verified. Lean certifies only the arithmetic listed above.
Axiom audit. The file Audit.lean prints the axioms of each of the 34 named theorems.
The 23 theorems of the integer layer, none of which uses the grind tactic, depend on at most
propext and Quot.sound. The 11 theorems added for the rational layer and for identity are
proved with the grind tactic of the core library and depend on at most propext, Quot.sound
and Classical.choice. These are the three standard axioms of Lean. There is no sorry, no
additional axiom and no use of native evaluation. The build uses lake build with warnings as
errors, and the compiled module is replayed by the independent kernel checker of the distribution.
The digests of the files to which these statements refer are printed at the end of Appendix A.

A The complete certificate
All arrays list integer coefficients in ascending powers of v. The first two are the denominators
E0 and E1 . For each row we then give the constants of the table in Section 12, the numerators
NR = Ej R and NS = Ej S, the quotients pR and pS in (17), and the two values of the recursion β.
This appendix is generated by exact.py, and the verification script checks that the printed text
agrees with a fresh computation.
E0 : 850305600, −1322697600, 577368000, −116640000, 12312000, −662400, 14400.
E1 : 7652750400, −12754584000, 6519009600, −1627128000, 227448000, −18273600, 792000, −14400.
Row U0 . r = −800, s0 = 600, A = −1044, B = 2052.
NR : 850305600, −1511654400, 619358400, 74649600, −35380800, 2764800, −43200.
NS : 141717600, 251942400, −332424000, −60652800, −583200.
pR : 19273593600, 230359334400, −337766112000, 99584640000, −12116448000, 680025600, −15033600.

19


Lluis Eriksson

What planar polynomial zeros remember

pS : 44215891200, −1171028275200, 1333125216000, −229858560000, 24866784000, −1350604800, 29548800.
β(pR ) = 19273593600, β(pS ) = 25918574400.
Row D0 . r = −1600, s0 = 600, A = −1980, B = 2664.
NR : 850305600, −1700611200, 692841600, −330091200, 47433600, −2289600, 43200.
NS : 141717600, 393660000, 61236000, 583200.
pR : 17006112000, 2463576768000, −1083002400000, 217105920000, −23421600000, 1288512000,
−28512000.
pS : 54419558400, −3397695206400, 1466024832000, −303341760000, 32401728000, −1755993600, 38361600.
β(pR ) = 17006112000, β(pS ) = 1330570800.
Row U1 . r = −2280, s0 = 1470, A = −3888, B = 6480.
NR : 7652750400, −17601325920, 6282813600, 4814199360, −1219121280, 70774560, −90720.
NS : 3124873080, 8332994880, −8564466960, −2811957120, −81443880.
pR : 176863564800, 11537702208000, −16428408076800, 5487118848000, −839476224000, 69190156800,
−3046464000, 55987200.
pS : 841802544000, −42234679152000, 49974349680000, −9916242912000, 1447000848000, −117248688000,
5110992000, −93312000.
β(pR ) = 176863564800, β(pS ) = 181885682250.
Row D1 . r = −3600, s0 = 1470, A = −6480, B = 8064.
NR : 7652750400, −20407334400, 5423060160, −7650650880, 988873920, −21047040, 129600.
NS : 3124873080, 11457867960, 2893401000, 81443880.
pR : 272097792000, 80865952128000, −39126654720000, 9734961024000, −1405693440000, 115509888000,
−5080320000, 93312000.
pS : 1714216089600, −103686264864000, 49884217286400, −12786811632000, 1807278480000,
−146194070400, 6365520000, −116121600.
β(pR ) = 272097792000, β(pS ) = 94118201100.
File digests. The SHA256 digests of the accompanying files are as follows.
Tangent.lean
Audit.lean
exact.py
verify.py
test_tangent.py
certificate.json

c5d080a84e950c74f53d500a3df5693d55c9174704fe02a2b963f5c1b1c2e4b0
ee92457e48b5310b8be1a2e5f0093a1da1bf4c9234ea2ec852275fb8446cb970
bc75ef9ccedcb33bd19bb798bc4264c100baf2a04dc04ff1f0c75888f4de50fb
b0815039e11107dd8673e694043c24e2da2747ec4cd0ebb0c8af8c9566f55d9c
3a1d57fe5b5f6e0a0e2e90c7fe737078a420f858cc33fc3c972f5512469eb7ee
05651e3c98606a13d650197d64d622b85fedb6e6f7ef3f6712641219a83e5651

References
[1] R. Butez. Universality for local statistics of zeros in the bulk. Problem 2.4 in Section 2, Other properties
of the zero measures, of the AIM Problem List Zeros of random polynomials, from the workshop of
August 2019. Retrieved 17 December 2026.
[2] R. Berman. Bergman kernels for weighted polynomials and weighted equilibrium measures of Cn .
arXiv math/0702357.
[3] P. Bleher, B. Shiffman and S. Zelditch. Universality and scaling of correlations between zeros on
complex manifolds. Invent. Math. 142 (2000), 351 to 395.
[4] J. Buckley, X. Massaneda and J. Ortega Cerdà. Inhomogeneous random zero sets. arXiv 1212.5548.
[5] R. Butez and D. García Zelada. Extremal particles of two dimensional Coulomb gases and random
polynomials on a positive background. Ann. Appl. Probab. 32 (2022), 392 to 425. Theorem numbers
refer to arXiv 1811.12225, version 2.

20


Lluis Eriksson

What planar polynomial zeros remember

[6] R. Butez, D. García Zelada, A. Nishry and A. Wennman. Universality for outliers in weakly confined
Coulomb type systems. arXiv 2104.03959.
[7] M. Christ. On the ∂¯ equation in weighted L2 norms in C1 . J. Geom. Anal. 1 (1991), 193 to 230.
[8] H. Cramér. Über eine Eigenschaft der normalen Verteilungsfunktion. Math. Z. 41 (1936), 405 to 414.
[9] B. Eichinger, M. Lukić and H. Woracek. Necessary and sufficient conditions for universality limits.
arXiv 2409.18045.
[10] S. Ghosh and Y. Peres. Rigidity and tolerance in point processes. Gaussian zeros and Ginibre eigenvalues.
Duke Math. J. 166 (2017), 1789 to 1858. Theorem numbers refer to arXiv 1211.2381, version 3.
[11] L. Hörmander. L2 estimates and existence theorems for the ∂¯ operator. Acta Math. 113 (1965), 89 to
152.
[12] J. B. Hough, M. Krishnapur, Y. Peres and B. Virág. Zeros of Gaussian analytic functions and
determinantal point processes. University Lecture Series 51, American Mathematical Society, 2009.
[13] Z. Kabluchko and D. Zaporozhets. Asymptotic distribution of complex zeros of random analytic
functions. Ann. Probab. 42 (2014), 1374 to 1395. arXiv 1205.5355.
[14] O. Kallenberg. Foundations of modern probability. Second edition, Springer, 2002.
[15] A. Ledoan, M. Merkli and S. Starr. A universality property of Gaussian analytic functions. arXiv
1003.1951.
[16] N. Marco, X. Massaneda and J. Ortega Cerdà. Interpolating and sampling sequences for entire functions.
Geom. Funct. Anal. 13 (2003), 862 to 914.
[17] O. Nguyen and V. Vu. Roots of random functions. A framework for local universality. arXiv 1711.03615.
[18] M. Sodin. Zeros of Gaussian analytic functions. arXiv math/0007030.
[19] T. Tao and V. Vu. Local universality of zeroes of random polynomials. arXiv 1307.4357.

21
