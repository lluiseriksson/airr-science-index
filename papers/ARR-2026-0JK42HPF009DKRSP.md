# Power concavity of stable laws across dimensions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0JK42HPF009DKRSP/](https://airr.science/papers/ARR-2026-0JK42HPF009DKRSP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0JK42HPF009DKRSP/ARR-2026-0JK42HPF009DKRSP-v1.pdf](https://airr.science/papers/ARR-2026-0JK42HPF009DKRSP/ARR-2026-0JK42HPF009DKRSP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0JK42HPF009DKRSP` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave82v2
- **AIRR-RATING-1.4 Screening:** 7.55/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260jk42hpf009dkrsp.v1](https://n2t.net/ark:/77985/a1arr20260jk42hpf009dkrsp.v1)

## How to Cite

> Lluis Eriksson (2026). Power concavity of stable laws across dimensions. AIRR.SCIENCE, ARR-2026-0JK42HPF009DKRSP (v1). https://airr.science/papers/ARR-2026-0JK42HPF009DKRSP/

```bibtex
@article{arr_2026_0jk42hpf009dkrsp,
  author  = {Lluis Eriksson},
  title   = {{Power concavity of stable laws across dimensions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0JK42HPF009DKRSP (v1)},
  url     = {https://airr.science/papers/ARR-2026-0JK42HPF009DKRSP/},
}
```

## Abstract

For the isotropic stable laws on ^d with index 0<a 1 we determine exactly when the measures are convex in every dimension. The threshold is a=2/3, and at this index the sharp common measure parameter is −2. Put =2a/(2−a) and let the index depend on the dimension. If d\,(1−), the shape parameter tends to (1− (,0)^2)/2. Consequently, below the threshold the largest admissible dimension is asymptotic to 16/(81(2/3−a)^2). The same threshold holds for stable Gaussian scale mixtures of full support on an infinite dimensional separable Hilbert space, so these mixtures contradict the first sentence of Conjecture IX.6 of Bobkov and Madiman, which we quote. The proof combines Borell's marginal theorem with a new strictness argument, a comparison of coefficients in Kanter's representation, and a Laplace expansion that is uniform in the moving saddle point and in the index. For 2/3 a<2 the limiting shape parameter is characterised by a one variable variational formula. We do not determine its sign for 1<a<2. On the line we determine the optimal density and distribution function exponents at index one half by a computer assisted proof whose complete source code is listed in the appendix. We also give sharp asymptotics as the index tends to zero and to one.

## Full Text

AIRR.SCIENCE · ARR-2026-0JK42HPF009DKRSP v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

SHAPE CONSTRAINTS

18 December 2026, version 2

Power concavity of stable laws
across dimensions
Lluis Eriksson
Abstract
For the isotropic stable laws on Rd with index 0 < a ≤ 1 we determine exactly when the
measures are convex in every dimension. The threshold is a = 2/3, and at this index the
sharp common√measure parameter is −2. Put γ = 2a/(2−a) and let the index depend on the
dimension. If d (1−γ) → λ, the shape parameter tends to (1−max(λ, 0)2 )/2. Consequently,
below the threshold the largest admissible dimension is asymptotic to 16/(81(2/3 − a)2 ).
The same threshold holds for stable Gaussian scale mixtures of full support on an infinite
dimensional separable Hilbert space, so these mixtures contradict the first sentence of
Conjecture IX.6 of Bobkov and Madiman, which we quote. The proof combines Borell’s
marginal theorem with a new strictness argument, a comparison of coefficients in Kanter’s
representation, and a Laplace expansion that is uniform in the moving saddle point and in
the index. For 2/3 ≤ a < 2 the limiting shape parameter is characterised by a one variable
variational formula. We do not determine its sign for 1 < a < 2. On the line we determine
the optimal density and distribution function exponents at index one half by a computer
assisted proof whose complete source code is listed in the appendix. We also give sharp
asymptotics as the index tends to zero and to one.

1

What changes with dimension?

Let fd,a be the density on Rd with characteristic function exp(−|ξ|a ), 0 < a < 2. We also write
fd,a (r) for its value at radius r. For s < 0, power concavity of order s means convexity of f s .
Write the largest admissible order as
sd (a) = −

1
,
d + Bd (a)

γ = γ(a) =

2a
.
2−a

The dimension is subtracted in Bd for a reason. By Borell’s characterization [3, Proposition
VI.1], Bd ≥ 0 means that the law is a convex measure, and Bd ≥ b > 0 means measure concavity
of order −1/b.
Theorem 1. (i) For 0 < a ≤ 1, the laws fd,a are convex measures in every dimension d ≥ 1 if
and only if a ≥ 2/3. For 2/3 ≤ a ≤ 1 we have Bd (a) ≥ a/(2 − a) for all d. Moreover
inf Bd (2/3) = 12 ,

d≥1

Bd (1) = 1.

(ii) Let dk → ∞ and let ak ∈ (0, 1] be indices, allowed to depend on k, with γk = γ(ak ) and
√
dk (1 − γk ) → λ ∈ R. Then
Bdk (ak ) −→ 12 1 − max(λ, 0)2 .
(

)

(1)

(iii) For a < 2/3 let dmax (a) be the largest d with Bd (a) ≥ 0, or zero if there is none. It is finite,
and dmax (a) ∼ 16/(81(2/3 − a)2 ) as a ↑ 2/3.
No monotonicity in a is assumed or claimed. Part (ii) is the joint limit needed for (iii). It is
proved from estimates that are uniform in the index on compact subintervals of (0, 2) (Lemmas
9 and 10, Proposition 11).
1


Notation. Throughout, D = r∂r acts on functions of the radius r. For functions of the mixing
variable v > 0 we write ω = log v, and primes on the function ℓ(ω) = log A(eω ) of Section
4 denote derivatives in ω. The letter A is reserved for the Kanter amplitude (13). The tail
coefficients of fd,a are c∞ and τ (7). The Kanter constant is c = T (0). The transport quantity
of Lemma 2 is Ξ. The symbol J is used only in (19). The symbol E denotes expectation under
the measure indicated in each place. The letters C and C ′ denote constants that may change
from line to line. Whenever uniformity is asserted they depend only on the stated compact set
of indices.

2

The question, the conjectures and prior work

The AIM question. Problem 1.3 of the AIM problem list [1], credited to J. Wellner, reads
verbatim (quoted from the archived source of the list):
A random variable X with distribution f is called s concave if, for every λ ∈ [0, 1] and all x
and y such that f (x), f (y) > 0, f ((1 − λ)x + λy) > ((1 − λ)f (x)s + λf (y)s )1/s . Suppose Y
α
is a random variable with characteristic function E(eitY ) = e−|t| . Show that Y is s concave
for some s = s(α). Further, if Y has density f , show that the curvature of f at its mode is
negative.

In these quotations a short rule stands for a hyphen in the original. Strict inequality is only
possible for x ̸= y and 0 < λ < 1. Under these qualifications we obtain strictness even at the
optimal order (Section 3). At a = 2 the Gaussian has optimal order zero, meaning log concavity.
We study the sharp form of the question: the optimal order sd (a) in every dimension.
The conjecture of Laha, Miao and Wellner. In [7, Section 5, page 21 of arXiv version 2]
one reads, verbatim:
The stable laws are known to be unimodal; see e.g. Hall (1984) for some history. In
connection with Example 8 we have the following: Conjecture: the α−stable laws are
s−concave with s = −1/(1 + α) for 0 < α < 2.

Their Example 8 is the completely asymmetric Lévy law of index 1/2. For the symmetric laws,
(8) below shows s1 (a) < −1/(1 + a) for every a =
̸ 1 in (0, 2), and the same in every dimension
with 1 + a replaced by d + a. Hence the conjecture fails for every symmetric stable law except
the Cauchy law. This was first observed in the manuscript [2] discussed below. Our proof is self
contained.
Conjecture IX.6 of Bobkov and Madiman. In [3, page 12 of arXiv version 2] one reads,
verbatim:
Conjecture IX.6. Any strictly stable probability measure on an infinite dimensional separable
Hilbert space is convex. In the finite dimensional case, one has a threshold phenomenon:
For fixed κ ≤ 0, a spherically symmetric stable distribution of index α on Rn is κ concave if
and only if α ≥ α∗ (κ, n), where α∗ (κ, n) ∈ (0, 2] is a constant depending only on κ and n.

√
Corollary 3 below contradicts the first sentence for the strictly stable laws Z N0 with a < 2/3,
and identifies the exact range 2/3 ≤ a ≤ 1 of convexity in this family. The unrestricted
first sentence also has an elementary obstruction, for which we claim no priority. A pair of
independent Cauchy variables in a plane of the Hilbert p
space is strictly stable with index one.
Its density raised to the power −1/2 is proportional to (1 + x2 )(1 + y 2 ), whose Hessian has
negative determinant at (2, 2). We make no claim about the second, finite dimensional sentence.
If the asymptotic of [2, Theorem 3] is correct, then on the line the laws with α close to two are
not convex measures while the Gaussian is log concave, and the set of admissible α is not of the
form [α∗ , 2]. We have not checked that asymptotic and use it nowhere.
2


Provenance of the closest prior work. The manuscript [2] was deposited on Zenodo
(record 22659265, version 0.1.0 candidate, 8 September 2026, licence CC0). The only creator it
lists is “Anonymous”. The Zenodo record declares it identical to a release of a public GitHub
repository owned by the account ipitchford. Evidence Press announced it and describes its
status as unrefereed and awaiting independent verification. It is not a work of the present author,
who has no connection with it and does not know who wrote it. As stated there, its results are
the following. Each symmetric stable density on the line is s concave for some negative s. Its
Theorem 2 gives s1 (α) < −1/(1 + α) for α ̸= 1. Its Theorem 3 gives s1 (2 − ε)/ log(1/ε) → −1/6.
We cite it for priority only. The first two statements are reproved below in every dimension
(Section 3). The third is not used.
Reading the parameter. A measure is κ concave if, on convex combinations of compact
sets of positive mass, its mass dominates the corresponding weighted power mean of order κ
of the masses. By [3, Proposition VI.1] a measure with positive density f on Rd is κ concave
for κ ≤ 1/d exactly when f is κ/(1 − dκ) concave. Writing κ = −1/b gives the density order
−1/(d + b). Thus Bd ≥ b is measure concavity of order −1/b, and Bd ≥ 0 is convexity (κ = −∞).
Negative Bd still describes a density inequality. For example Bd (2/3) ≥ 1/2 says that the power
−2/(2d + 1) works. By Theorem 1, no larger common b works in the power −1/(d + b).
Outline of the proof. The non strict monotonicity Bd+1 ≤ Bd is Borell’s marginal theorem.
We add a strictness argument (Lemma 2). The large dimension limit reduces to log concavity
of a weighted inverse scale density. If U is the density of the logarithm of the inverse Gaussian
scale, evaluated at log v, the limiting constant is
B∞ (a) = inf −v 2 (log U )′′ (v).

(2)

v>0

A comparison with the Cauchy mixing density bounds this infimum (Lemma 6). The window
(1) needs a second order Laplace expansion that is uniform in the saddle point, in the dimension
and in the index (Section 5). Pointwise convergence in (2) at fixed a would give no information
on the last dimension.

3

Curvature, strictness and projection

Put β = a/2, let Ee−tZ = exp(−tβ ) for the positive stable variable Z, and set V = Z −1/2 . Then
U (v) = vfV (v). Mixing centered Gaussians of covariance 2ZI gives
fd,a (r) = (4π)−d/2

Z ∞
0

2 2

v d e−r v /4 U (v)

dv
,
v

EV s =

Γ(1 + s/a)
Γ(1 + s/2)

(ℜs > −a).

(3)

The moment formula is EZ −s/2 , obtained by integrating the Laplace transform against
ts/2−1 /Γ(s/2) for ℜs > 0. It extends analytically to ℜs > −a = −2β, where EZ −s/2 is finite.
In particular f ′ < 0 on r > 0, f ′′ (0) < 0, and f is real analytic off zero, by local complex
domination in (3). Differentiating (3) under the integral gives
′
fj,a
(r) = −2πrfj+2,a (r),

(4)

′ (r) → 0 as r ↓ 0. On the line f ′′ (0) = −Γ(3/a)/(πa) by Fourier inversion. With D = r∂
so fj,a
r
define
f f ′′
1
DP
P = −D log f, K = ′ 2 − 1 = − 2 ,
(5)
Md = sup K(r).
(f )
P
P
r>0

For M > 0 the radial function f −M has tangential Hessian eigenvalues −M f −M −1 f ′ (r)/r > 0
and radial eigenvalue M f −M −2 ((M + 1)(f ′ )2 − f f ′′ ). The latter is nonnegative exactly when
M ≥ K(r). Hence sd = −Md and Bd = 1/Md − d once 0 < Md < ∞.
3


The tail. Mellin inversion in (3), equivalently Fourier inversion after tilting log V , gives as
v↓0
n
X
a(−1)k−1 v ka
U (v) =
+ O(v (n+1/2)a ).
(6)
(k
−
1)!
Γ(1
−
ka/2)
k=1
Indeed, move the integration line for v −s EV s from ℜs = 1 to ℜs = −(n + 1/2)a. The poles at
s = −ka come from Γ(1 + s/a), and reciprocal gamma zeros cancel the others. Stirling’s formula
gives exponential decay in ℑs with rate π(1/a − 1/2)/2 up to polynomial factors. This proves
the expansion also after any fixed number of v∂v derivatives, locally uniformly in 0 < a < 2.
Insert (6) in (3) and substitute ζ = rv. The part v > 1 is exponentially small, also with D
derivatives. For p = d + a this gives
f = c∞ r−p (1 + τ r−a + O(r−2a )),

τ =−

2a Γ((d + 2a)/2)Γ(1 − a/2)
,
Γ((d + a)/2)Γ(1 − a)

c∞ > 0.

(7)

Here and below tail remainders for f allow any fixed number of D derivatives. From P =
p + aτ r−a + O(r−2a ) and DP = −a2 τ r−a + O(r−2a ),
K=

1 a(a − 1)τ −a
+
r + O(r−2a ).
p
p2

(8)

The sign of Γ(1 − a) shows a(a − 1)τ > 0 for a ̸= 1. Since also K → −∞ as r ↓ 0 (because
f ′ (0) = 0 > f ′′ (0)), Md is positive, finite and attained, and Md > 1/p, that is Bd < a.
In particular sd (a) < −1/(d + a) for a ̸= 1. When a = 1, the density is proportional to
(1 + r2 )−(d+1)/2 , K = (1 − r−2 )/(d + 1) and Bd (1) = 1.
Strictness at the optimal order. Let M = Md , g = f −M and g = G(|x|). Then
G ′ = −M f −M −1 f ′ > 0 on (0, ∞) and G ′ (ρ) → 0 as ρ ↓ 0 by (4). Also G ′′ ≥ 0 and G is real
analytic on (0, ∞). If G ′′ vanished on an interval, it would vanish identically, so G ′ would be a
positive constant, contrary to G ′ (0+) = 0. Hence the zeros of G ′′ in (0, ∞) are isolated, so there
are at most countably many. Now let x0 =
̸ x1 and consider Υ(t) = g(x0 + t(x1 − x0 )). If the
line through x0 , x1 misses the origin, then Υ′′ = G ′′ (ρ)(e · u)2 + G ′ (ρ)ρ−1 (|u|2 − (e · u)2 ) with
u = x1 − x0 and e the unit radial vector. The last bracket vanishes only if the point is parallel
to u, which would put the origin on the line. So Υ′′ > 0. If the line passes through the origin,
Υ is G(|u||t − t0 |), whose derivative sign(t − t0 )|u|G ′ (|u||t − t0 |) is strictly increasing, because
G ′ is positive and strictly increasing. In both cases Υ is strictly convex. Raising to the power
−1/M gives the strict inequality of the AIM formulation for x0 ̸= x1 , 0 < λ < 1 at the optimal
order s = −Md .
Lemma 2. For a ̸= 1 and d ≥ 1, Bd+1 (a) < Bd (a).
Proof. Put p = d + 1 + Bd+1 = 1/Md+1 . If p ≤ 1 then Bd+1 ≤ −d < Bd , since Md < ∞. Assume
p > 1. The function fd+1,a is (−1/p) concave, with −1/p > −1. Borell’s marginal theorem
[4, 5], as stated in [3, Section VI], says the following. If a function on Rm × R is s concave with
s ≥ −1, then its marginal on Rm is s/(1 + s) concave. The marginal of fd+1,a on Rd is fd,a ,
and s/(1 + s) = −1/(p − 1). So Md ≤ 1/(p − 1), that is Bd ≥ Bd+1 . We now give a direct proof
of this inequality that also yields strictness.
√
Setup. Restrict to the plane spanned by the first and last coordinates. Put ρ = x2 + t2 ,
R
f (x, t) = φ(ρ) with φ = fd+1,a , and g = f −1/p , a convex function. Then F (x) = R f (x, t) dt =
fd,a (|x|). Fix x > 0 and write ⟨t⟩ = 1 + |t| and q̄ = d + 1 + a > 1.
Growth bounds. By (7) in dimension d + 1 with two derivatives, C −1 ρ−q̄ ≤ φ(ρ) ≤ Cρ−q̄
and |φ(j) (ρ)| ≤ Cρ−q̄−j for ρ ≥ 1 and j ≤ 2. Also φ is smooth and positive on [x, ∞). Since
fx = φ′ x/ρ, ft = φ′ t/ρ, fxx = φ′′ x2 /ρ2 + φ′ (ρ−1 − x2 ρ−3 ), fxt = (φ′′ /ρ2 − φ′ /ρ3 )xt and
ftt = φ′′ t2 /ρ2 + φ′ (ρ−1 − t2 ρ−3 ), we get for all t the (not necessarily sharp) bounds
C −1 ⟨t⟩−q̄ ≤ f ≤ C⟨t⟩−q̄ ,

|ft | ≤ C⟨t⟩−q̄−1 ,
4

|fx | + |fxx | + |fxt | + |ftt | ≤ C⟨t⟩−q̄−2 ,


with C locally uniform in x > 0. Dominated convergence gives F ′ = fx dt and F ′′ = fxx dt.
Rt
R
Transport. Let L = F ′ (x)/F (x) and N (t) = −∞
(Lf − fx )(x, u) du. Since R (Lf − fx ) du =
R
LF − F ′ = 0, also N (t) = − t∞ (Lf − fx ) du, so |N (t)| ≤ C⟨t⟩1−q̄ . Put h = N/f (x, ·). Then h
is C 1 , |h(t)| ≤ C⟨t⟩ and
fx + ∂t (hf ) = Lf.
(9)
R

R

Since fx = −pf gx /g and ft = −pf gt /g, (9) reads h′ = L + p Ξ with Ξ = (gx + hgt )/g. As
gx /g = O(⟨t⟩−2 ) and gt /g = O(⟨t⟩−1 ), both Ξ and h′ are bounded.
The identity. Put Q = fxx + 2∂t (hfx ) + ∂t (h2 ft ). The boundary terms hfx = O(⟨t⟩−q̄−1 )
and h2 ft = O(⟨t⟩1−q̄ ) vanish at ±∞. Each term of the expansion below is O(⟨t⟩−q̄ ), so
R
′′
2
′
R Q dt = F (x). In particular f Ξ , f LΞ and f h Ξ are O(f ), hence integrable, and therefore so
is f ∇2 g[ν, ν]/g, being a linear combination of Q and these terms. This justifies splitting the
integral in (10) below. With ν = (1, h(t)), the product rule gives
Q = ∇2 f [ν, ν] + 2h′ (fx + hft ).
From ∇f = −pf ∇g/g and ∇2 f = pf (p + 1)∇g ⊗ ∇g/g 2 − ∇2 g/g we obtain
(

)

(

Q = f p(p + 1)Ξ2 − p

)
∇2 g[ν, ν]
− 2p h′ Ξ .
g

Substitute h′ = L + pΞ and complete the square:
p(p + 1)Ξ2 − 2p(L + pΞ)Ξ = −p(p − 1)Ξ2 − 2pLΞ =

(
L )2
pL2
− p(p − 1) Ξ +
.
p−1
p−1

Let E denote expectation under the probability density f (x, t)/F (x) in t. Integrating Q gives
(
F ′′
pL2
L )2
∇2 g[ν, ν]
=
− p(p − 1) E Ξ +
− pE
.
F
p−1
p−1
g

(10)

Strictness. We have g = G(ρ) with G = φ−1/p . As shown in the paragraph before the
lemma (in dimension d + 1), G ′ > 0, G ′′ ≥ 0, and the zeros of G ′′ in (0, ∞) are isolated. With
e = (x, t)/ρ,
)
G ′ (ρ) ( 2
∇2 g[ν, ν] = G ′′ (ρ)(ν · e)2 +
|ν| − (ν · e)2 .
ρ
Both terms are nonnegative. The second vanishes only when ν ∥ e, and then ν · e ̸= 0. So
′′
∇2 g[ν, ν] = 0 forces
√ G (ρ) = 0, which happens only for t in a countable, hence Lebesgue null,
2
set, because t 7→ x + t2 is at most two to one. Hence the last expectation in (10) is strictly
positive, and F ′′ /F < pL2 /(p − 1). Since F ′ (x) ̸= 0, the curvature quotient of F = fd,a satisfies
K(x) < p/(p − 1) − 1 = 1/(p − 1) at every x > 0. As Md is attained, Md < 1/(p − 1), that is
Bd > p − 1 − d = Bd+1 .
Consequently Bd has an extended limit as d → ∞. The strict comparison will also let us
read off the last dimension of convexity without any assumption on the behaviour between
different indices.
A consequence for Hilbert space.
Corollary 3. Let N0 be a centered Gaussian random element of full support on a separable
Hilbert space of infinite
√ dimension, and let Z be as in (3), independent of N0 . For 0 < a ≤ 1 the
strictly stable law of Z N0 is convex exactly when a ≥ 2/3. Its best measure order at a = 2/3
is −2.

5


Proof. Any orthogonal projection onto a d dimensional subspace has as its law an invertible
linear image of fd,a , by conditioning on Z. The same characteristic functions give strict stability.
Measure concavity passes to projections, by approximating inverse images of compact sets from
within by compact sets. Conversely, take projections Pn onto increasing finite dimensional
spaces with dense union. For every compact K, the events Pn X ∈ Pn K decrease to X ∈ K by
compactness. Apply the inequalities to the projections of two compact sets and pass to the
limit, using linearity also for their weighted sum. Thus the law is κ concave exactly when every
fd,a is, and Theorem 1(i) applies.

4

A comparison for Kanter’s integral

Write q = 1 − β, so γ = 2β/q. For 0 < θ < π define
(

T (θ) =

sin(βθ)β sin(qθ)q
sin θ

)1/q

c = T (0) = qβ β/q ,

,

Y = log(T /c).

Kanter’s representation [6], in the normalization of [8, p. 3], gives V γ = E/T (θ), with E
exponential of mean one and θ independently uniform on (0, π). Consequently, for z = v γ ,
γz
U (v) =
π

Z π

T (θ)e−zT (θ) dθ.

(11)

0

The sine product gives an expansion converging for 0 ≤ θ < π
Y (θ) =

X ζ(2n)
n≥1

nq

(1 − β 2n+1 − q 2n+1 )(θ/π)2n ,

(12)

with positive coefficients. Thus Y ′ , Y ′′ > 0 on (0, π) and T increases from c to infinity. The
measure T dθ in the variable s = T − c has density W (s) = 1/Y ′ (θ), since ds = T Y ′ dθ.
√
Lemma 4. If 0 < β ≤ 1/2, the function s W (s) is nonincreasing on (0, ∞).
Proof. Let Y0 denote Y for β = 1/2. Then Y0 = −2 log cos(θ/2) and Y0′′′ = Y0′ Y0′′ . The ratios of
the coefficients in (12) to the corresponding (positive) coefficients of Y0 are
2n−1 −j
1 − β 2n+1 − q 2n+1
j=0 2 τj
Rn =
=
β
P
2n−1 −j ,
−2n
2q(1 − 2
)
j=0 2

P

τj = (2β)j + (2q)j ,

by the identity 1−β N +1 −q N +1 = βq j<N (β j +q j ). Since τj+1 −τj = (q−β) (2q)j −(2β)j ≥ 0,
Rn+1 is a weighted average of Rn /β and of the two larger values τ2n , τ2n+1 , times β. Hence
Rn ≤ Rn+1 . Letting n → ∞ gives Rn ≤ 1/(2q) ≤ 1. Hence Ri Rj ≤ Rj ≤ Ri+j . In the coefficient
of θ2n−3 in Y ′ Y ′′ the indices of the two factors sum to n, and the products of coefficients enter
with nonnegative weights. So this coefficient is at most Rn times the corresponding coefficient
of Y0′ Y0′′ = Y0′′′ , which is the coefficient of Y ′′′ . Thus Y ′′′ ≥ Y ′ Y ′′ .
Set Ψ = 1 − (Y ′ )2 /(2Y ′′ ). A direct computation gives
(

P

(eY Ψ)′ = eY

)

(Y ′ )2
(Y ′′′ − Y ′ Y ′′ ) ≥ 0.
2(Y ′′ )2

At zero Ψ = 1, so eY Ψ ≥ 1, that is (Y ′ )2 ≤ 2(1 − e−Y )Y ′′ . Since s = c(eY − 1) and
√
∂s log W = −Y ′′ /(T (Y ′ )2 ), this is precisely ∂s log( s W (s)) ≤ 0.

6


The amplitude. For all 0 < a < 2 define
Z ∞

γz c
A(v) = e U (v) =
W (z),
π
cz

c (z) =
W

e−zs W (s) ds,

z = vγ ,

(13)

0

and ℓ(ω) = log A(eω ). Let µz be the probability measure proportional to e−zs W (s) ds, and write
m = Eµz [zs] and κj for the cumulants of zs under µz . Finally put CA (w) = −w2 (log A)′′ (w) =
ℓ′ (log w) − ℓ′′ (log w).
Lemma 5. (a) With ∂ω = γz∂z and z∂z κj = jκj − κj+1 (where κ1 = m),
ℓ′ = γ(1 − m),

ℓ′′ = γ 2 (κ2 − m),

ℓ′′′ = −γ 3 (m − 3κ2 + κ3 ),

ℓ′′′′ = −γ 4 (m − 7κ2 + 6κ3 − κ4 ),

and CA = γ + γ(γ − 1)m − γ 2 κ2 .
(b) Let A ⊂ (0, 2) be compact. Then supa∈A supω∈R |ℓ(j) (ω)| < ∞ for 1 ≤ j ≤ 4. If
A ⊂ (0, 1], then Eµz (zs)j ≤ Γ(j + 12 )/Γ( 12 ) for all z > 0, so the bounds are explicit polynomials
in γ.
(c) Uniformly for a ∈ A, CA (w) = γ/2 + O(w−γ ) as w → ∞.
c (z) and z∂z log W
c = −m. Differentiation of an
Proof. (a) We have ℓ = log(γ/π) + log z + log W
expectation under the exponential family µz gives ∂z Eϕ = E∂z ϕ − Cov(ϕ, s), which yields the
cumulant rule. The displayed formulas follow by iteration, and CA = ℓ′ − ℓ′′ .
(b) By (a) it suffices to bound Eµz (zs)j , j ≤ 4, uniformly in z > 0. If β ≤ 1/2, Lemma 4 says
that the density of µz relative to the gamma law of shape 1/2 and rate z is nonincreasing. So µz is
stochastically smaller than that law, which gives the explicit bound. In general let ϖ(s) = s−1/2
for s < 1 and ϖ(s) = s−q for s ≥ 1. Near θ = 0, s = cY1 θ2 (1 + O(θ2 )) and Y ′ = 2Y1 θ(1 + O(θ2 )),
with Y1 = (1−β 3 −q 3 )/(6q) > 0. Near θ = π, sq (π−θ) → sin(βπ)β sin(qπ)q and (π−θ)Y ′ → 1/q.
The functions θ−2 s and θ−1 Y ′ are jointly analytic and positive near θ = 0, and (π − θ)T q and
(π − θ)Y ′ are jointly analytic and positive near θ = π, for β in a neighbourhood of [β0 , β1 ]. Hence
W/ϖ, written as a function of (θ, β), extends continuously and positively to the compact set
[0, π] × [β0 , β1 ]. Hence C −1 ϖ ≤ W ≤ Cϖ uniformly. The function log ϖ(ex ) is piecewise linear
with slopes −1/2 and −q, so ϖ(u/z)/ϖ(1/z) lies between min(u−1/2 , u−q ) and max(u−1/2 , u−q ).
Substituting u = zs,
R ∞ j −u
u e max(u−1/2 , u−q ) du
Eµz (zs) ≤ C 0R ∞ −u
< ∞.
−1/2 −q
j

2

0

e

min(u

,u

) du

√
(c) Put ψ(s) = s W (s). Since s = s(θ2 , β) is jointly analytic with ∂s/∂(θ2 ) = cY1 > 0 at
θ = 0, the implicit function theorem and compactness of [β0 , β1 ] give s0 > 0 such that θ2 is an
analytic function of s ∈ [0, s0 ] with derivatives bounded uniformly in β. Hence ψ(0) > 0 and
|ψ(s) − ψ(0)| ≤ Cs for s ≤ s0 . On [s0 , 1], ψ is bounded (by the two sided bound in (b)), so
√
|ψ(s) − ψ(0)| ≤ Cs/s0 there. For s ≥ 1, ψ(s) ≤ C s ≤ Cs. Thus |ψ(s) − ψ(0)| ≤ C ′ s for all
s > 0, uniformly in a ∈ A, and with s = u/z the error is at most C ′ u/z for every u > 0. Then
R ∞ j−1/2 −u
Γ(j + 21 )
u
e ψ(u/z) du
=
+ O(1/z).
Eµz (zs) = R0∞ −1/2 −u
1
j

0

u

e

ψ(u/z) du

Γ( 2 )

Thus m = 12 + O(1/z) and κ2 = 34 − 14 + O(1/z), and (a) gives CA = γ/2 + O(z −1 ), with
z = wγ .
Lemma 6. If 0 < a ≤ 1, that is 0 < γ ≤ 2, then for every w > 0
CA (w) ≥

γ
γ γ
+ (1 − 2m)(1 − γm) ≥ .
2
2
2

7


Proof. By Lemma 5(b) with j = 1, m ≤ 1/2. Weight µz and the gamma law of shape 1/2 once
more by s. The density ratio is still nonincreasing, and the comparison law becomes the gamma
law of shape 3/2. Hence E[(zs)2 ]/E[zs] ≤ 3/2, that is E(zs)2 ≤ 3m/2 and κ2 ≤ 3m/2 − m2 . By
Lemma 5(a), CA ≥ γ + γ(γ − 1)m − γ 2 (3m/2 − m2 ), which equals the middle expression by
expansion. Both factors are nonnegative because m ≤ 1/2 and γm ≤ 1.
This lemma holds for every γ ≤ 2. Restoring U = e−cz A adds cγ(γ − 1)v γ to −v 2 (log ·)′′ :
Corollary 7. For 1 ≤ γ ≤ 2 and v > 0, −v 2 (log U )′′ (v) ≥ γ/2 + cγ(γ − 1)v γ .

5

A uniform estimate in dimension

The results of this section include indices above one. Fix a compact set A ⊂ (0, 2) of indices,
let γ0 = min(minA γ, 2) and γ1 = max(maxA γ, 2). All constants below depend only on A.
Theorem 8. If γ ≥ 1, then Bd (a) → B∞ (a), given by (2), which is finite. For γ < 1,
Bd (a) → −∞, and more precisely
dMd (a) −→ max Fγ (y),

Fγ (y) =

0<y≤1

(2 + γ)y − γ
.
y(γ + (2 − γ)y)

(14)

The maximum in (14) exceeds one and is attained at a unique point.
The moving saddle. For r > 0 choose w > 0 and 0 < y < 1 by
r2 w2
= dy,
2

cγwγ = d(1 − y),

k = γ(1 − y) + 2y.

(15)

Adding the first two equations gives d = r2 w2 /2 + cγwγ , whose right side increases from 0 to
∞ in w. So w is unique. Differentiating the logarithms of (15) gives
D log w = −2y/k,

Dy = 2γy(1 − y)/k > 0.

Thus r 7→ y is an increasing bijection of (0, ∞) onto (0, 1), and then w = (d(1 − y)/(cγ))1/γ
ranges over all of (0, ∞). Changing variables v = wet in (3) gives the exact representation
fd,a (r) = (4π)

−d/2

d(1 − y) dy )
exp d log w −
−
A(w) I,
γ
2
(

Z

e−dH(t)

I=
R

A(wet )
dt, (16)
A(w)

with the phase
H(t) = (1 − y)

e2t − 1
eγt − 1
+y
− t,
γ
2

H(0) = H ′ (0) = 0,

H ′′ (0) = k.

We treat y ∈ [0, 1] and ω = log w ∈ R as independent parameters of I.
Elementary bounds on the phase. Since H ′′ (t) = (1 − y)γeγt + 2ye2t ≥ γ0 e−γ1 |t| and H is
convex with H(0) = H ′ (0) = 0, we have H(t) ≥ c1 t2 on [−1, 1] and H(t) ≥ c1 |t| outside, with
c1 = γ0 e−γ1 /2. Also γ0 ≤ k ≤ γ1 , and |H (j) (t)| ≤ C3 = (γ14 + 16)e2γ1 on [−1, 1] for j = 3, 4.
The odd part satisfies |H(t) − H(−t)| ≤ C3 |t|3 on [−1, 1]. Uniformly in y ∈ [0, 1] and a ∈ A,
we have |∂y H(t)| ≤ Ct2 eγ1 |t| and
∂y H =

e2t − 1 eγt − 1
−
= q2 t2 + q3 t3 + O(t4 )
2
γ

(|t| ≤ 1),

q2 =

2−γ
∂y k
=
.
2
2

Lemma 9. Let C0 > 0 and let 0 ≤ n ≤ 8 be an integer. There are d0 and C, depending only
on A and C0 (the finitely many n are absorbed), such that for d ≥ d0 , y ∈ [0, 1], a ∈ A, and
every measurable b with |b(t)| ≤ B|t|n eC0 |t| , the following hold.
8


√ R −dH
d Re
|b| dt ≤ CBd−n/2 .
√ R
(T2) If b is odd, then | d R e−dH b dt| ≤ CBd−(n+1)/2 .
(T1)

(T3) (This part involves no b.) For j = 0, 1, 2,
O(d−j−1 ), with (−1)!! = 1.

dk/(2π) R t2j e−dH dt = (2j − 1)!! (dk)−j +

p

R

Proof. Choose d0 with d0 c1 ≥ 4C0 . Outside [−1, 1], e−dH |b| ≤ B|t|n e−dc1 |t|/2 , whose integral
−dc1 /4 ), smaller than any power of d. On [−1, 1], e−dH |b| ≤ BeC0 |t|n e−dc1 t2 , and
is
√ O(Be
R
R
R
2
d |t|n e−dc1 t dt = O(d−n/2 ). This proves (T1). For (T2) write R e−dH b = 0∞ (e−dH(t) −
2
e−dH(−t) )b(t) dt. On (0, 1] the mean value theorem gives |e−dH(t)√− e−dH(−t) | ≤ dC3 t3 e−dc1 t .
Hence the contribution is O(Bd · d−(n+4)/2 ), and after the factor d it is O(Bd−(n+1)/2 ). The
range t > 1 is as in (T1).
For (T3) let δ0 = min(1, 3γ0 /(2C3 )). On |t| ≤ δ0 write H = kt2 /2 + η with η = h3 t3 /6 + η4 ,
2
where h3 = H ′′′ (0), |η4 | ≤ C3 t4 /24 and |η| ≤ C3 |t|3 /6 ≤ kt2 /4. Then e−dH = e−dkt /2 (1−dη +ϱ)
2
with |ϱ| ≤ 12 (dη)2 ed|η| ≤ Cd2 t6 edkt /4 . The term −dh3 t2j+3 /6 is odd and integrates to zero over
[−δ0 , δ0 ]. The terms dη4 t2j and ϱt2j contribute O(d · d−j−5/2 ) and O(d2 · d−j−7/2 ). Completing
the Gaussian integral and estimating
|t| > δ0 as in (T1) costs an amount smaller than any
p
power of d. Multiplying by dk/2π gives (T3).
p

Lemma 10. Define R by dk/(2π) I = 1 + R. There are d0 and C, depending only on A,
such that for d ≥ d0 , i + j ≤ 2, y ∈ [0, 1], ω ∈ R and a ∈ A,
|∂yi ∂ωj R| ≤ C/d.
Proof. Let Lj = sup |ℓ(j) | for j ≤ 4, finite by Lemma 5(b), and write the amplitude as
α(t) = A(wet )/A(w) = exp(ℓ(ω + t) − ℓ(ω)). Write ℓj = ℓ(j) (ω). Taylor’s formula gives, for all t,
|α| ≤ eL1 |t| ,

|α − 1 − ℓ1 t| ≤ Ct2 eL1 |t| ,

∂ω α = (ℓ′ (ω + t) − ℓ1 )α = ℓ2 t + O(t2 eL1 |t| ),
∂ω2 α = (ℓ′′ (ω + t) − ℓ2 ) + (ℓ′ (ω + t) − ℓ1 )2 α = ℓ3 t + O(t2 eL1 |t| ).
(

)

√ R
Every term below is d e−dH b dt for an explicit b, which we split into an even polynomial
part handled by (T3), an odd part handled by (T2) and a remainder handled by (T1). We
use (T1) and (T2) with C0 = L1 + 2γ1 + 2. Differentiation under the integral in y and ω is
justified because every integrand below, and its derivative in the parameters, is dominated by
2
C(1 + t4 )eC0 |t| e−dc1 min(t ,|t|) , which is integrable for d ≥ d0 .
No derivative. We have α = 1 + ℓ1 t + O(t2 eL1 |t| ). The constant gives 1 + O(1/d) by (T3).
The odd term gives O(1/d) by (T2) with n = 1, and the remainder gives O(1/d) by (T1) with
n = 2. Hence |R| ≤ C/d.
Derivatives in ω only. The amplitudes ∂ω α and ∂ω2 α are an odd term with n = 1 plus a
remainder with n = 2. So ∂ω R and ∂√ω2 R are O(1/d).
√
√
√ R
One derivative in y. We have ∂y k = q2 / k and d ∂y I = − d e−dH d ∂y H α dt. Write
d ∂y H α = dq2 t2 + d q3 t3 + q2 ℓ1 t3 + d O(t4 eC0 |t| ).
√
p
By (T3), (T2) with n = 3 and (T1) with n = 4, this gives d ∂y I = − 2π/k q2 /k + O(1/d).
Therefore
s
k √
q2 q2
q2 √
∂y R = √
dI +
d ∂y I =
−
+ O(1/d) = O(1/d).
2π
k
k
2πk
√
Mixed derivative. The amplitude in d√
∂y ∂ω√
I is −d ∂y H ∂ω α = −dq2 ℓ2 t3 + d O(t4 eC0 |t| ). By
(T2) and (T1) this is O(1/d), and so is ∂y k · d ∂ω I. Hence ∂y ∂ω R = O(1/d).
(

)

9


Two derivatives in y. Since H is affine in y,

√

d ∂y2 I =

√ R −dH 2
d e
d (∂y H)2 α dt, with

d2 (∂y H)2 α = d2 q22 t4 + d2 (odd, n = 5) + d2 O(t6 eC0 |t| ).
√
√
p
So d ∂y2 I = 2π/k 3q22 /k 2 + O(1/d). With ∂y2 k = −q22 k −3/2 ,
q2
q2 ( q2 ) 3q22
−
+ 2 + O(1/d) = O(1/d).
∂y2 R = − 22 + 2 ·
k
k
k
k
All constants depend only on γ0 , γ1 , C3 , L1 , . . . , L4 , hence only on A.
Proposition 11. There are y0 ∈ (0, 1), d0 and C, depending only on A, such that for d ≥ d0 ,
a ∈ A, r > 0 and (y, w) given by (15):
(a) if y ≤ y0 then K(r) < 0;
(b) if y ≥ y0 then
dK(r) − Fγ (y) −

G(y, w)
C
≤ 2,
d
d

G=−

J + DJ
2J Dy
+
,
2
y
y3

(17)

where J is defined in (19);
(c) for y0 ≤ y ≤ 1 and all w > 0, |G(y, w)| ≤ C and
|G(y, w) + CA (w)| ≤ C(1 − y).
Proof. The score. Taking logarithms in (16) and using I =
log f = constd + dω −

(18)

p

2π/(dk)(1 + R),

d(1 − y) dy
−
+ ℓ(ω) − 12 log k + log(1 + R),
γ
2

where D acts as (Dy)∂y + (Dω)∂ω with Dω = −2y/k. The first three terms contribute
−(Dy)d(2 − γ)/(2γ) − (Dω)d = dy to P = −D log f . The next two contribute J:
P = dy + J + ε1 ,

J=

2y ′
(2 − γ)γy(1 − y)
ℓ (ω) +
,
k
k2

ε1 = −D log(1 + R).

(19)

The coefficients Dy, Dω and their D derivatives are bounded functions of y ∈ [0, 1], uniformly
in A. So Lemma 10 gives |ε1 | + |Dε1 | ≤ C/d. Also |J| + |DJ| ≤ C, since DJ involves only
ℓ′ , ℓ′′ . Hence
DP = d Dy + DJ + ε2 ,
|ε2 | ≤ C/d.
(20)
(a) Let µr be the probability measure on t proportional to e−dH(t) α(t) dt and X = e2t . The
integrand of (3) is exp(Φ(v))A(v) dv/v with Φ depending on r only through −r2 v 2 /4, and
D(−r2 v 2 /4) = −r2 v 2 /2 = −dyX. Differentiation under the integral at fixed v gives exactly
P = dy Eµr X,

DP = 2P − (dy)2 Varµr X,

dK =

d Varµr X
1
.
−
2
(Eµr X)
yEµr X

By (T1) with n = 2 and b = (e2t − 1)2 α, together with 1 + R ≥ 1/2, we get Eµr (X − 1)2 ≤ C5 /d
uniformly in y ∈ [0, 1], w and a. Hence 1/2 ≤ Eµr X ≤ 1 + (C5 /d)1/2 ≤ 2 and d Varµr X ≤ C5
for d ≥ 4C5 . Therefore dK ≤ 4C5 − 1/(2y) < 0 for y < y0 := 1/(8C5 ).
(b) Let y ≥ y0 and write P = dy(1 + ϑ) with ϑ = (J + ε1 )/(dy), so |ϑ| ≤ C/d. Then exactly
dK =

d
d DP
1
Dy + (DJ + ε2 )/d
−
=
−
.
2
P
P
y(1 + ϑ)
y 2 (1 + ϑ)2
10


Expanding in ϑ and using Fγ = 1/y − Dy/y 2 gives (17). The constant depends on y0 and the
bounds for J, DJ and Dy.
(c) Since ∂ω J = (2y/k)ℓ′′ and Dω = −2y/k, G is affine in (ℓ′ , ℓ′′ ):
G = g0 (y) + g1 (y)ℓ′ (ω) + g2 (y)ℓ′′ (ω),

g2 =

4
,
k2

2 (3γ 2 − 4γ − 4)y 2 − 4γ(γ − 1)y + γ 2
g1 =
,
yk 3
(

)

and g0 = γ(γ −2)(y−1) (3γ 2 −4γ −4)y 2 −4γ(γ −2)y+γ 2 /(yk 4 ). These are rational in y without
poles on [y0 , 1], with g0 (1) = 0, g1 (1) = −1 and g2 (1) = 1. So G(1, w) = −ℓ′ + ℓ′′ = −CA (w).
The Lipschitz bound in y with |ℓ′ | ≤ L1 and |ℓ′′ | ≤ L2 gives (18) uniformly in w.
)

(

Proof of Theorem 8. Take A = {a}. The identity
Fγ (y) − 1 =

(1 − y)((2 − γ)y − γ)
yk

(21)

shows that max Fγ > 1 for γ < 1, and Fγ < 1 on (0, 1) for γ ≥ 1. After clearing (yk)2 , the
numerator of Fγ′ is γ 2 + 2γ(2 − γ)y − (2 + γ)(2 − γ)y 2 . It has exactly one positive zero, which
lies below one by the sign at one.
Case γ < 1. Let y ∗ ∈ (0, 1) be the maximizer and decrease y0 below y ∗ if necessary. Every
y ∈ (0, 1) is attained by a unique r, so Proposition 11(b) at y = y ∗ gives lim inf dMd ≥ Fγ (y ∗ ).
Parts (a) and (b) give dMd ≤ max Fγ + C/d. Hence (14) holds and Bd /d → 1/ max Fγ − 1 < 0.
Case γ ≥ 1, lower bound. Fix w > 0. For d ≥ cγwγ /(1 − y0 ) the point y = 1 − cγwγ /d is
admissible and satisfies y ≥ y0 , and d(1 − y) = cγwγ is fixed. By (21), (17) and (18),
d(dK −1) = cγwγ

(2 − γ)y − γ
+G(y, w)+O(1/d) −→ −cγ(γ −1)wγ −CA (w) = w2 (log U )′′ (w).
yk

Taking the supremum over w gives lim inf d d(dMd − 1) ≥ −B∞ (a). Here B∞ < ∞ trivially, and
B∞ ≥ inf CA > −∞ by Lemma 5(b).
Upper bound. Take radii rd with K(rd ) ≥ Md −d−3 (the supremum need not be attained when
a = 1). By the lower bound, dK(rd ) > 0 for large d, so yd ≥ y0 . By (17), d(Fγ (yd ) − 1) ≥ −C. If
γ > 1, then (2 − γ)y − γ ≤ − min(2γ − 2, γ) < 0, so (21) forces d(1 − yd ) = cγwdγ to be bounded.
Hence wd is bounded and yd → 1. The same expansion gives d(dK − 1) = −cγ(γ − 1)wdγ −
CA (wd ) + o(1) ≤ −B∞ + o(1). If γ = 1, (21) gives F1 − 1 = −(1 − y)2 /(yk), so 1 − yd = O(d−1/2 )
and d(F1 − 1) ≤ 0. Thus d(dK − 1) ≤ G(yd , wd ) + O(1/d) ≤ −CA (wd ) + o(1) ≤ −B∞ + o(1),
since CA = −v 2 (log U )′′ at γ = 1. So d(dMd − 1) → −B∞ , and Bd = 1/Md − d → B∞ .

6

The transition in dimension

Proof of Theorem 1. (i) For 2/3 ≤ a ≤ 1 (1 ≤ γ ≤ 2), Corollary 7 and Theorem 8 give
B∞ ≥ γ/2 = a/(2 − a). For a < 1, Lemma 2 shows that Bd decreases strictly to B∞ , so
Bd > a/(2 − a) for all d. At a = 1, Bd = 1. At γ = 1, Lemma 6 and Lemma 5(c) give
inf w CA (w) = 1/2. Since −v 2 (log U )′′ = CA there, B∞ (2/3) = 1/2 = inf d Bd (2/3). For a < 2/3,
Theorem 8 gives Bd → −∞, so the laws are not convex in high dimension.
(ii) Apply Proposition
11 with A = [1/2, 1], which contains ak for large k. Write
√
√ d = dk ,
δ = 1 − γk , λd = d δ → λ, and for a radius with saddle parameters (y, w) put z = d(1 − y).
Then (21) becomes the exact formula
(

)

z 2λd − (1 + δ)z
d(Fγ − 1) =
.
yk
11

(22)


√
√
Lower bound. Fix z > 0 and choose r with y = 1 − z/ d. Then cγwγ = d z → ∞, so
w → ∞ uniformly in√k, and CA (w) → 1/2 by Lemma 5(c), since γk → 1. Also yk → 2, and
G = −CA (w) + O(z/ d) by (18). Hence d(dK − 1) → λz − z 2 /2 − 1/2. The supremum over
z > 0 is (max(λ, 0)2 − 1)/2, a lower bound for lim inf d(dMd − 1).
Upper bound. Take radii with K ≥ Md − d−3 . As in the proof of Theorem 8, y ≥ y0 , and (17)
with |G| ≤ C gives d(Fγ −1) ≥ −C. Write N = z(2λd −(1+δ)z). If N < 0 then N /(yk)√≤ N /2
because yk ≤ 2. Hence N ≥ −2C, which forces z to be bounded. Then y = 1 − z/ d → 1
and yk → 2. By (18) and Lemma 6, which holds for every γ ≤ 2 and every w > 0, we get
G ≤ −γk /2 + C(1 − y). Therefore
d(dK − 1) ≤

z(2λd − (1 + δ)z) γk
max(λ, 0)2 − 1
−
+ o(1) ≤
+ o(1),
yk
2
2

using z(2λ − z) ≤ max(λ, 0)2 for z ≥ 0. Hence d(dMd − 1) → (max(λ, 0)2 − 1)/2, and
Bd = d/(1 + (d(dMd − 1))/d) − d → (1 − max(λ, 0)2 )/2.
(iii) Let a < 2/3, so δ = 1 − γ > 0. By Theorem 8 and Lemma 2, {d : Bd (a) ≥ 0} is a finite
initial segment, so dmax is finite. Fix 0 < ε < 1 and suppose ak ↑ 2/3 with δk2 dmax (ak ) ≥ 1 + ε.
√
Put dk = ⌈(1 + ε)/δk2 ⌉ ≤ dmax (ak ). By Lemma 2, Bdk (ak ) ≥ Bdmax (ak ) ≥ 0. But dk δk →
√
1 + ε > 1, so by (ii) Bdk (ak ) → −ε/2 < 0, a contradiction. Hence lim sup δ 2 dmax (a) ≤ 1 + ε
as a ↑ 2/3. Directly, for any ak ↑ 2/3 put dk = ⌊(1 − ε)/δk2 ⌋. Then (ii) gives Bdk (ak ) → ε/2 > 0,
so dmax (ak ) ≥ dk for large k, and lim inf δ 2 dmax (a) ≥ 1 − ε. As ε is arbitrary, δ 2 dmax (a) → 1.
Since dγ/da = 4/(2 − a)2 = 9/4 at a = 2/3, δ/(2/3 − a) → 9/4, which gives the constant 16/81.
No rate of convergence is quantified in (ii) or (iii). Near λ = 0 the approach is slow; numerically
B50 (2/3) − 21 ≈ 0.07.
B = 1/2

Nonconvex
0

λ

1

Convex
Limit of Bd in (1). The sign away from λ = 1 decides eventual convexity.

7

Small indices in a fixed dimension

The large dimension estimate is locally uniform in a, away from zero and two. Keeping d fixed
instead produces exponential growth of Md at zero. Define
b = d + 1,

I(t) = t − d − d log(t/d),

Sj (t) =

2−t Γ((j − t)/2)
Γ(j/2)Γ(1 + t/2)

(0 < t < j).

′
Put χ = 1 + bSd+2
(b)/Sd+2 (b) and Cd = 22−d /(dΓ(d/2)2 ).

Theorem 12. As a ↓ 0, for each fixed d ≥ 1,
√
(
)
Cd 2πd χ/b−1 √
Md (a) ∼
e
a exp I(b)/a .
dSd+2 (b)

(23)

Every maximizing radius satisfies ar−a = b − a(b − χ) + o(a).
Write gj (r) = σj rj fj,a (r), where σj = 2π j/2 /Γ(j/2) is the area of the unit sphere in Rj .
This is the density in the variable log r. Use subscripts on P to specify the dimension. By (4),
Pj = j gj+2 /gj ,

K + 1 = (Pd+2 − 1)
12

gd
.
dgd+2

(24)


Lemma 13. Set t = ar−a . Uniformly for t in a compact subinterval of (0, j),
gj (r) = te−t/a (Sj (t) + O(a)),
Pj (r) = j − t + a(1 + tSj′ (t)/Sj (t)) + O(a3/2 ).
Proof. The negative moment of order s of the random radius is Sj (s)Γ(1 + s/a), by (3) and the
Gaussian radius integral. For the inversion let
1
⟨ϕ⟩ =
2πi te−t/a

Z

ϕ(s)Γ(1 + s/a)rs ds.

ℜs=t

Then gj = te−t/a ⟨Sj ⟩ and Dgj = te−t/a ⟨sSj ⟩. These integrals converge absolutely by Stirling’s
formula. Differentiation uses a fixed line before evaluating at the specified radius.
Mellin inversion for the exponential gives ⟨1⟩ = 1. Indeed the unnormalized integral is
−a
ar exp(−r−a ). Its first two D derivatives, with the centering parameter held fixed when
forming moments, yield
⟨s − t⟩ = −a,

⟨(s − t)2 ⟩ = a2 − at.

We now estimate this complex integral in absolute value. On s = t + iu, the gamma quotient in
Sj is polynomially bounded in |u|, uniformly for the indicated t. Put ϱ = 1 + t/a. The gamma
product gives
Y
Γ(ϱ + iu/a) 2
(u/a)2
=
1+
Γ(ϱ)
(ϱ + n)2
n≥0
(

)−1

≤ exp − c0 min(u2 , |u|)/a .
(

)

For |u| ≤ 1 keep the first ⌈1/a⌉ factors and bound the logarithm of each denominator below
by a multiple of u2 . For |u| ≥ 1 keep ⌈|u|/a⌉ factors and use a positive constant. The
remaining normalization Γ(ϱ)rt /(te−t/a ) is O(a−1/2 ) by Stirling. Thus inserting |u|n times a
fixed polynomial in |u| costs O(an/2 ) in the absolute integral.
Expanding Sj to first order with quadratic error near t now gives ⟨Sj ⟩ = Sj (t) + O(a) and
⟨(s − t)Sj ⟩ = −aSj (t) − atSj′ (t) + O(a3/2 ).
The two conclusions follow since Pj = j − Dgj /gj .
Proof of Theorem 12. We first localize. For a ≤ 1, Pj is nondecreasing in r. Indeed log Z has a
log concave density by Simon [8, Theorem and (1.1)]. The logarithm of the Gaussian radius has
density proportional to exp(jx − e2x /4) and is independent of log Z in the mixture. The sum of
this variable and − 12 log Z has a log concave density, since convolution preserves log concavity.
This density is gj (ex ), so its logarithmic derivative j − Pj is nonincreasing.
Choose η > 0 small with d − η > 0, η < 1/2 and I(d − η) < I(b). For t ≤ d − η, monotonicity
and Lemma 13 at d − η give Pd ≥ η/2 for small a, hence K ≤ 2/η by (5). For t ≥ b + η,
Pd+2 < 1 by the same argument at b + η, so (24) gives K < −1.
Throughout d − η ≤ t ≤ b + η we use the elementary bound
gd ≤ σd rd fd,a (0) = Cd rd Γ(1 + d/a).

(25)

This follows by integrating the characteristic function at zero. For t ≥ b − η the quotient of the
two sides tends to one uniformly. To see this, let 0 < ς < 1 − η. The bound 1 − cos x ≤ 2|x|ς
gives
fd,a (r)
Γ((d + ς)/a)
0≤1−
≤ 2rς
.
fd,a (0)
Γ(d/a)
13


By Stirling the right side is bounded by a constant times exp a−1 0ς log((d + u)/t) du , which
is exponentially small.
By Lemma 13 at j = d + 2, Stirling and rd = (a/t)d/a ,
√
gd
Cd 2πd I(t)/a
√ e
≤ (1 + o(1))
,
dgd+2
dtSd+2 (t) a
(

)

R

with asymptotic equality on [b − η, b + η]. On [d − η, b − η] the maximum of I is strictly less than
I(b), by convexity and the choice of η. This part is negligible in (23), since Pd+2 is bounded
there.
Put x = (b − t)/a in the remaining interval. By (24), I ′ (b) = 1/b and Lemma 13, locally
uniformly in x,
√
K +1
Cd 2πd
√ I(b)/a −→
(x + χ)e−x/b .
(26)
dbSd+2 (b)
ae
For sufficiently negative x the numerator is negative, since Pd+2 − 1 = ax + O(a). For x > 0 the
absolute value of the quotient is bounded by C(1+x)e−c2 x for some c2 > 0, using min[b−η,b] I ′ > 0.
This proves localization on bounded intervals of x. The limiting function has a unique positive
maximum, at x = b − χ. Since I(b) > 0, taking that maximum proves both claims.
On the line. In particular lima↓0 a log M1 (a) = 1 − log 2. The new scale lies deep inside
the mode region, in the sense that the density divided by its maximum tends to one. The
derivatives still detect a loss of power concavity.

8

The distribution function and the Cauchy index

Write f0,a (r) = r∞ f1,a (t) dt on the whole line. For d = 0 define K on r > 0 and M0 by (5).
Then −M0 is the sharp common order for the distribution function and its survival function,
called the bi s∗ concavity parameter in [7]. Indeed the survival function has negative second
derivative for r < 0, and the distribution function is its reflection. At zero K for the survival
function tends to −1. Integrating the density tail shows that (8) applies with p = a and τ equal
to half the coefficient for d = 1. For the Cauchy survival function, K = 2r arctan(1/r) − 1 < 1,
with limit one. In particular, for every other index below two the common order is strictly
less than −1/a. This conclusion needs an argument separate from the failure of the density
constraint.
R

Theorem 14. For any fixed d ≥ 0, let p0 = d + 1 and define
√
(Λ, Θ) = (2 π Γ((d + 2)/2)/Γ((d + 1)/2), (d + 1)/2)
for d ≥ 1, and (Λ, Θ) = (π/2, 1/3) for d = 0. As a → 1 through a ̸= 1, the sharp excess satisfies
Md (a) −

1
Λ2
∼
(a − 1)4 .
d+a
8Θp20

Every maximizing radius obeys r−a ∼ Λ(a − 1)2 /(4Θ).
Proof. Put u = r−a . The normalized factor in the tail of fd,a is 1 + τ u + τ2 u2 + O(u3 ),
with the stated derivative control, uniformly near a = 1, by (6) with four terms. Here
τ = Λ(a − 1) + O((a − 1)2 ) by the reciprocal gamma zero, and τ2 → −Θ by the explicit Cauchy
formulas. This also follows for the survival function by integration. Inserting into (5) gives
1
K−
=
d+a

(

Λ
+ o(1) (a − 1)2 u −
p20
)

14

(

2Θ
+ o(1) u2
p20
)


jointly as u → 0, a → 1. Maximizing radii go to infinity, by strictness for Cauchy on bounded
radii and local uniform convergence of the first two derivatives from Fourier inversion. At
zero use f ′′ (0) < 0 for the densities, uniformly near one. Positivity of the excess now forces
u = O((a−1)2 ). Rescaling by this order gives a quadratic with the asserted unique maximum.

9

Two exact optima at index one half

The following computer assisted proof gives the sharp constants by unique root conditions with
rational isolating intervals. It uses no numerical integration and no floating point arithmetic.
The program is listed in full in Appendix A. Write a = 1/2, r = 2/u2 , f = f1,a , Q = f0,a , and
for j = 0, 1, 2 set
Ij (u) = πrj+1 (−1)j f (j) (r)/u,

I−1 (u) = πQ(r)/u.

For i = 1 use (A, B, C) = (I0 , I1 , I2 ), and for i = 0 use (I−1 , I0 , I1 ). Put P = AC and
Ti = P′ B − 2PB′ , with primes in u. In both cases K = P/B2 − 1 and ∂u K = Ti /B3 , with B > 0.
Theorem 15. For i = 1, 0, the global maximum of K is attained only at ui , the unique root of
Ti in (0, 9). The following integers are the indicated floors, and both lower endpoints are strict.
i

⌊1030 ui ⌋

⌊1024 Mi (1/2)⌋

1
0

2105767954696148736294351354467
2996361725702554440322055115266

762656013669565485678475
2562347712146467604443125

Reduction to a bounded interval. If u ≥ 9, then
r ≤ 2/81. In the real Fourier integral use
R ∞ j −√t
2
cos x ≥ 1 − x /2 and | sin x| ≤ |x|. Since 0 t e
dt = 2(2j + 1)!, we get
πf ′′ ≤ −240 + 362880r2 < 0,

πf ≥ 2 − 120r2 ,

π|f ′ | ≤ 240r.

Thus K < −1 for the density and K + 1 ≤ (11/7)240r/(2 − 120r2 )2 < 3 for the survival function,
using Q ≤ 1/2. These bounds fall below the values certified below.
√
An integral for all four functions. For z = (1 + i) t/2, with i the imaginary unit,
Z ∞

Ij (u) =
0

e−t tj

−ℑe−zu
dt,
u

−1 ≤ j ≤ 2.

(27)

(j)
For j ≥ 0, rotate the Fourier integral for
√ f through π/2 and rescale by r. On the outer arc
the square root contributes at most e− R/2 at radius R, and the small arc vanishes. For the
R
survival function integrate the identity for j = 0 in r. Indeed πQ = 2 0u I0 (w) dw.
To verify (27) for j = −1, differentiate u times its proposed right side. The identity
u∂u e−zu = 2t∂t e−zu and integration by parts in t give 2I0 (u), with zero imaginary boundary
term. Both primitives vanish
at zero. All these operations are dominated, since the imaginary
√
part vanishes to order t there.

Rational polynomials. Write N = 256. Taylor expansion in (27) gives the polynomial
whose coefficient of uk−1 is
cj,k =

(−1)k+1 sin(kπ/4)Γ(j + 1 + k/2)
,
2k/2 k!

For 0 ≤ u ≤ 9 the error after m = 0, 1, 2 derivatives is at most
(j + N/2)! 9N −1−m
< 10−75 .
2N/2 N (N − 1 − m)!
15

1 ≤ k < N.

(28)


Indeed, write (1 − e−zu )/u = z 01 e−zuh dh, differentiate, and apply the integral form of the
remainder, using |e−zuh | ≤ 1. This avoids any division by zero.
√
√
In the odd coefficients replace π by 10−110 ⌊10110 π⌋ after simplifying (28). This integer
is obtained by squaring bounds for π = 16 arctan(1/5) − 4 arctan(1/239), using 90 and 28 terms
of the alternating series respectively, together with the first omitted term. Round all coefficients
down to multiples of 10−370 . Denote the resulting polynomials by Ibj .
R

Exact sign test. For each polynomial and its derivatives through order two, the sum of
absolute coefficients weighted term by term by 9degree is below 108 . With weights 4degree it
is below 300. These are finite rational comparisons. The rounding contribution is at most
255 · 2562 · 9254 10−370 < 10−100 . The relative change on replacing the radical is at most 10−110 .
Applying the norm bound to the rounded coefficients and undoing the two changes, the change
on the odd terms in absolute norm is also below 10−100 . Thus each function and both derivatives
have error below 10−74 . Form Tbi from these polynomials as above. Expanding the products of
three factors, with the sum of absolute multipliers at most 12 for derivative order zero or one,
gives
|Ti − Tbi | + |Ti′ − Tbi′ | < 10−54 .
The following table is a short integer certificate. In the three columns, test Tbi , −Tbi′ and −Tbi
respectively, each diminished by 10−18 . The entries count the nonpositive coefficients after the
substitution below.
i

l

h

[0, l/16]

[l/16, h/16]

[h/16, 9]

1
0

32
47

35
49

0
0

0
0

0
0

For the interval [x/16, y/16] and the test polynomial R(u) = nj=0 rj uj , use n = 761 for Tbi and
n = 760 for its derivative, allowing leading zeros. The substitution is
P

x + yz
(16 + 16z) R
.
16 + 16z
n

(

)

Positive coefficients suffice on the closed interval, using the leading coefficient at the right
endpoint. To reproduce the table, initialize the polynomials V = rn and H = 1. For j = n − 1
down to zero, update H ← 16(1 + z)H and then V ← (x + yz)V + rj H. Count the entries ≤ 0
of V . All rj become integers after multiplication by 101110 .
Reproducing the final digits. Let m, n denote the integers in the two columns of Theorem
15 for a given row. With x = m10−30 , y = x + 10−30 and e = 301 · 10−30 , the remaining rational
comparisons are
Tbi (x) > 10−38 ,

Tbi (y) < −10−38 ,

l/16 < x < y < h/16.

In the next display all hatted functions in a row use that row’s three factors. Put (a0 , b0 , c0 ) =
b
b
b
(A(x),
B(x),
C(x)).
All three exceed e, and
n
(a0 − e)(c0 − e)
(a0 + e)(c0 + e)
n+1
<
−1 ≤
−1<
.
24
2
2
10
(b0 + e)
(b0 − e)
1024
These comparisons use only evaluation of (28) with the rounding just specified. The local norm
with weights 4degree makes e sufficient for the entire bracket. The sign table proves that Ti is
positive on the left interval, strictly decreasing in the middle and negative on the right. Thus
the bracket contains the only zero in (0, 9). The estimate for u ≥ 9 completes the proof of
Theorem 15.
16


Interpretation. At this index the sharp density order lies between −0.763 and −0.762, so the
law is a convex measure on the line. The optimal common order for the two distribution functions
lies between −2.563 and −2.562. The two extrema occur at different radii. Substituting the
density order into the usual sufficient condition s/(1 + s) of [7, Proposition 1] would give a
value below −3.

10

Scope and what is verified by computer

Mathematical scope. The threshold in Theorem 1 concerns spherical laws with 0 < a ≤ 1.
Theorem 8 reduces the sign test for 1 < a < 2 to the function of one variable in (2). We leave
the classification of that sign on the whole interval open. The bound a/(2 − a) is sharp at both
endpoints of [2/3, 1] in the common dimension problem. We make no assertion of equality in
the interior. We make no statement about general spectral measures, or about uniqueness of
the optimizing radius at arbitrary index.
The computer assisted part. Only Theorem 15 uses a computer. All other theorems are
proved by hand above. The complete programs are listed in Appendix A, and the checksums of
the bundled files are printed there. The program verify.py recomputes everything in memory
with Python integers and fractions. It uses no floating point literals, no complex literals and no
true division. It exits with an error unless every comparison stated in Section 9 holds. Two
calculations are made. The first, in half.py, forms the factorial coefficients directly, shifts the
polynomials to integer centers before enclosing the radical, uses outward rounding in units of
10−60 , and bisects until the required signs follow. Its six covers have respectively 593, 51, 572
and 278, 8, 311 cells. The second, in bernstein.py, builds the coefficients from the recurrence
cj,k+4 = −cj,k

(2j + 2 + k)(2j + 4 + k)
16(k + 1)(k + 2)(k + 3)(k + 4)

and runs the homogeneous substitution test that produces the table above. The two calculations
√
share only the enclosure of π and the target integers. The file certificate.json is an
output, not an input. It records the cells of the first calculation, and verify.py regenerates it
and compares the two byte for byte. A referee therefore needs only the listings, a Python 3
interpreter and about thirty seconds.
An independent numerical cross check. Separately from the proof, a short script
evaluates (27) by adaptive quadrature at 60 significant digits (mpmath 1.3.0) and solves
∂u K = 0 near the certified roots. It reproduces all four integers of Theorem 15, with u1 =
2.10576795469614873629435135446784 . . ., M1 = 0.76265601366956548567847591 . . ., u0 =
2.99636172570255444032205511526623 . . . and M0 = 2.56234771214646760444312572 . . .. The
quadrature has no error bound, so this agreement is evidence and not part of the proof.
What Lean does not do. A Lean 4.36.0 file in the bundle, importing only Init, rechecks
a few elementary integer identities and inequalities used in the text. Examples are the
coefficient comparison behind Lemma 4, the polynomial inequality behind Lemma 6 (the
theorem tilt_lower, valid for 0 ≤ γ ≤ 2), the identity (21), and the soundness of the
homogeneous substitution test at rational points. It does not formalize stable laws, any analytic
step, any of the main theorems, the numerical table or the Python program. No theorem of this
paper is formally verified, and we do not offer the Lean file as verification.

A

Complete source of the computer assisted proof

The three files below are complete and are reproduced verbatim from the bundle. In this
listing the hyphen and minus character of the source is printed as a minus sign. Run python3
17


verify.py from the directory that contains them. The test suite test_shape.py and the cross
check script are not needed for the proof and are not listed. SHA256 checksums of the bundled
files:
half.py
bernstein.py
verify.py

9d454d5ed7b0a4c220b6fc6076ab12a7342fb02cdac3224048631c2a95155561
4ff9f0928ac4141d2e35e13a2422d0e71114aca8e023f0c476659a211d55a1d5
2d7f9907ed4b9e5c8beb1a3bb32ebe0501ccd8f284201f15cc3cae9fad504847

half.py
1
2
3
4

"""Directed integer enclosures for the global half stable calculation."""
from fractions import Fraction as Q
from functools import cache
from math import comb, factorial, isqrt, lcm

5
6
7
8
9
10
11
12
13

S = 10**60
N = 256
ROOTS = (2105767954696148736294351354467, 2996361725702554440322055115266)
VALUES = (762656013669565485678475, 2562347712146467604443125)
GRID = 10**30
OUT = 10**24
TRIG = (0,1,−1,1,0,−1,1,−1)
JOBS = ((0,1,2),(−1,0,1))

14
15
16
17
18

def need(ok, what):
if not ok:
raise ValueError(what)

19
20
21
22
23
24

def atan_inv(n, m):
a = sum(Q((−1)**i,(2*i+1)*n**(2*i+1)) for i in range(m))
b = a + Q((−1)**m,(2*m+1)*n**(2*m+1))
return min(a,b), max(a,b)

25
26
27
28
29
30

def pi_box():
a,b = atan_inv(5,90)
c,d = atan_inv(239,28)
return 16*a−4*d,16*b−4*c

31
32
33
34
35
36
37
38
39

@cache
def radicals():
lo,hi = pi_box()
t = 10**110
r = isqrt((lo.numerator*t*t)//lo.denominator)
need(Q(r*r,t*t)<lo<hi<Q((r+1)**2,t*t), 'square root')
return Q(r,t),Q(r+1,t)

40
41
42
43
44
45
46
47
48
49

def factor(j,k):
"""Coefficient of u^(k−1), omitting sqrt(pi) for odd k."""
need(j in range(−1,3) and k>0, 'degree')
h = k//2
t = j+h+1
if k%2:
return Q(TRIG[k%8]*factorial(2*t),4**t*factorial(t)*factorial(k)*2**(h+1))
return Q(TRIG[k%8]*factorial(t−1),factorial(k)*2**h)

50
51
52
53
54

def remainder(j,m,n=N):
need(j in range(−1,3) and 0<=m<=2 and n>=4 and n%2==0,'Taylor order')
return Q(factorial(j+n//2)*9**(n−1−m), 2**(n//2)*n*factorial(n−1−m))

55
56
57
58
59
60

@cache
def raw(j):
terms = [factor(j,k) for k in range(1,N)]
den = lcm(*(x.denominator for x in terms))

18


61
62

p = [x.numerator*(den//x.denominator) for x in terms]
return den,p

63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90
91
92
93
94
95
96
97

@cache
def shifted(j,center):
"""Exact integer Taylor translation first. Enclose the radical only after summing."""
den,p = raw(j)
l,h = radicals()
need(0<=center<=9,'center')
T = 10**110
L,H = int(l*T), int(h*T)
need(Q(L,T)==l and Q(H,T)==h, 'root grid')
# Constant terms from odd k have even degree k−1.
rat,irr = [],[]
powers = [center**i for i in range(N)]
for i in range(N−1):
a,b = 0,0
for k in range(i,N−1):
t = p[k]*comb(k,i)*powers[k−i]
if k%2:
a += t
else:
b += t
rat.append(a)
irr.append(b)
result = []
for m in range(3):
q = []
for i in range(m,N−1):
a,b = rat[i],irr[i]
w = S*(1,i,i*(i−1))[m]
q.append(((a*T+min(L*b,H*b))*w//(T*den),
−((−(a*T+max(L*b,H*b))*w)//(T*den))))
need(remainder(j,m)*S < 1,'truncation error')
result.append(tuple(q))
return tuple(result)

98
99
100
101

def add(a,b):
return a[0]+b[0],a[1]+b[1]

102
103
104
105

def neg(a):
return −a[1],−a[0]

106
107
108
109
110
111
112

def mul(a,b):
l,h = a
x,y = b
u,v,w,z = l*x,l*y,h*x,h*y
return min(u,v,w,z)//S, −(−max(u,v,w,z)//S)

113
114
115
116

def twice(a):
return a[0]*2,a[1]*2

117
118
119
120
121
122
123

def evaluate(coeffs,x):
val = (0,0)
for c in reversed(coeffs):
val = add(c,mul(x,val))
return add(val,(−1,1))

124
125
126
127
128
129
130

def box(j,left,right):
need(0<=left<=right<=9*S and right−left<=S,'domain')
center = (left+right+S)//(2*S)
z = left−center*S,right−center*S
return tuple(evaluate(coeffs,z) for coeffs in shifted(j,center))

131
132

19


133
134
135
136
137
138
139
140

def slope(a,b,c):
"""Sign of (AC/B^2)' and derivative of its numerator after removing B."""
p = mul(a[0],c[0])
dp = add(mul(a[1],c[0]),mul(a[0],c[1]))
ddp = add(add(mul(a[2],c[0]),mul(a[0],c[2])), twice(mul(a[1],c[1])))
t = add(mul(dp,b[0]), neg(twice(mul(p,b[1]))))
dt = add(add(mul(ddp,b[0]),neg(mul(dp,b[1]))),neg(twice(mul(p,b[2]))))
return t,dt

141
142
143
144
145
146
147
148

def target(i,l,r):
a,b,c = (box(j,l,r)[0] for j in JOBS[i])
need(b[0]>0,'denominator')
h = mul(a,c)
need(h[0]>0,'numerator')
return Q(S*h[0],b[1]**2)−1,Q(S*h[1],b[0]**2)−1

149
150
151
152
153
154
155
156
157
158
159
160
161
162
163
164
165
166
167
168
169
170
171
172
173
174
175
176
177
178

def cover(i, root, value):
u,v = root*(S//GRID),(root+1)*(S//GRID)
lo,hi = target(i,u,v)
need(Q(value,OUT)<lo<=hi<Q(value+1,OUT),'value')
blocks = []
L,H = ((32,35),(47,49))[i]
for left,right,kind in ((0,L,1),(L,H,0),(H,144,−1)):
pending = [(x*S//16,(x+1)*S//16) for x in range(left,right)][::−1]
edges = [left*S//16]
slack = None
while pending:
x,y = pending.pop()
a,b,c = (box(j,x,y) for j in JOBS[i])
t,dt = slope(a,b,c)
margin = {1:t[0],0:−dt[1],−1:−t[1]}[kind]
if margin>0:
need(edges[−1]==x,'cover')
edges.append(y)
slack = min(slack,margin) if slack is not None else margin
else:
m=(x+y)//2
need(x<m<y and y−x>S//2**36,('split',i,x,y,t,dt))
pending.extend(((m,y),(x,m)))
need(edges[−1]==right*S//16,'right endpoint')
blocks.append(dict(edges=edges,sign=kind,margin=slack))
signs = [slope(*(box(j,x,x) for j in JOBS[i]))[0] for x in (u,v)]
need(L*S//16<u<v<H*S//16 and signs[0][0]>0>signs[1][1],'root')
return dict(blocks=blocks,root=root,value=value,bracket=signs,range=[str(lo),str(hi)])

179
180
181
182

def certificate():
return [cover(i,r,v) for i,(r,v) in enumerate(zip(ROOTS,VALUES,strict=True))]

bernstein.py
1
2
3

"""Independent sign proof with integer polynomials and a homogeneous substitution."""
from fractions import Fraction as Q
from half import need,radicals,ROOTS,GRID,VALUES,OUT

4
5
6
7

D = 10**370
DEG = 254
PI_ROOT = radicals()[0]

8
9
10
11
12
13
14
15
16
17
18
19

def poly(j):
# k=1,2,3 then repeat the four step recurrence
# c(k+4) = −(j+1+k/2)(j+2+k/2)c(k)/(4(k+1)...(k+4)).
c = [PI_ROOT*Q(1,2),−Q(1,4),PI_ROOT*Q(1,48),Q(0)]
for h in range(j+1):
for i in range(4):
c[i] *= Q(2*h+i+1,2)
for k in range(1, DEG−2):
c.append(−c[k−1]*Q((2*j+2+k)*(2*j+4+k),16*(k+1)*(k+2)*(k+3)*(k+4)))
need(len(c)==DEG+1,'degree')

20


20

return [(v.numerator*D)//v.denominator for v in c]

21
22
23
24

def diff(p):
return [i*v for i,v in enumerate(p) if i]

25
26
27
28
29
30
31
32

def prod(p,q):
c = [0]*(len(p)+len(q)−1)
for i,x in enumerate(p):
for j,y in enumerate(q):
c[i+j] += x*y
return c

33
34
35
36

def sum_poly(p,q,t):
return [x+t*y for x,y in zip(p,q,strict=True)]

37
38
39
40
41
42
43
44
45
46

def transform(p,l,r):
"""Multiply by (16+16z)^deg and substitute (l+r z)/(16+16z)."""
out = [p[−1]]
factor = [1]
for c in reversed(p[:−1]):
factor = [16*(a+b) for a,b in zip([0]+factor,factor+[0],strict=True)]
out = [l*a+r*b+c*f for a,b,f in zip(out+[0],[0]+out,factor,strict=True)]
return out

47
48
49
50
51
52
53
54

def evaluate(p,n,d):
out,step = p[−1],1
for v in reversed(p[:−1]):
step *= d
out = out*n+step*v
return Q(out,step)

55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90

def run():
# Bound sum of absolute coefficients for all three derivatives
# on [0,9]. Roundoff in the radical only affects even degrees.
result = []
data = [poly(j) for j in range(−1,3)]
for p in data:
for i in range(3):
need(evaluate(list(map(abs,p)),9,1)<D*10**8,'absolute norm')
need(evaluate(list(map(abs,p)),4,1)<300*D,'local norm')
p = diff(p)
need(255*256**2*9**254*10**100<D,'roundoff')
for i,(l,r) in enumerate(((32,35),(47,49))):
a,b,c = data[1−i:4−i]
p = prod(a,c)
t = sum_poly(prod(diff(p),b),prod(p,diff(b)),−2)
nums=[]
for left,right,g in ((0,l,t),(l,r,[−x for x in diff(t)]),(r,144,[−x for x in t])):
# Require strict polynomial margins > 10^(−18) after normalizing.
g=g.copy()
g[0]−=D**3//10**18
h = transform(g,left,right)
nums.append(sum(x<=0 for x in h))
# part of the proof for the point brackets, using independent polynomials.
for m,sign in ((ROOTS[i],1),(ROOTS[i]+1,−1)):
need(sign*evaluate(t,m,GRID)>Q(D**3,10**38),'point sign')
need(nums==[0,0,0],'homogeneous sign')
q = [Q(evaluate(v,ROOTS[i],GRID),D) for v in (a,b,c)]
e = Q(301,GRID)
need(min(q)>e,'positive factors')
lo = Q((q[0]−e)*(q[2]−e),(q[1]+e)**2)−1
hi = Q((q[0]+e)*(q[2]+e),(q[1]−e)**2)−1
need(Q(VALUES[i],OUT)<lo<=hi<Q(VALUES[i]+1,OUT),'independent optimum')
result.append(nums)
return result

91

21


92
93
94

if __name__ == '__main__':
print(run())

verify.py
1
2
3
4
5
6
7
8

"""Recompute the finite proof twice. All errors are fatal even under python −O."""
import ast
import json
from pathlib import Path
from fractions import Fraction as Q
import half
from half import need
import bernstein

9
10

ROOT = Path(__file__).resolve().parent

11
12
13
14
15
16
17

def audit(data):
nodes = tuple(ast.walk(ast.parse(data)))
return (sum(isinstance(n,ast.Constant) and isinstance(n.value,float) for n in nodes),
sum(isinstance(n,ast.Constant) and isinstance(n.value,complex) for n in nodes),
sum(isinstance(n,ast.Div) for n in nodes))

18
19
20

SOURCES = ['bernstein.py', 'half.py', 'test_shape.py', 'verify.py']

21
22
23
24
25
26
27
28
29

def inventory():
# The proof files live at top level. The crosscheck folder is outside the audit.
files = sorted(ROOT.glob('*.py'))
need([p.name for p in files] == SOURCES, 'unexpected sources')
counts = tuple(map(sum,zip(*(audit(p.read_text()) for p in files))))
need(tuple(counts)==(0,0,0),counts)
print('AST=(0,0,0)')

30
31
32
33
34
35
36
37
38
39
40
41

def coefficients():
for j in range(−1,3):
q = bernstein.poly(j)
for k,b in enumerate(q,1):
t = half.factor(j,k)*(bernstein.PI_ROOT if k%2 else 1)
need(b<=t*bernstein.D<b+1,('coefficient',k,j))
for m in range(3):
need(10**75*half.remainder(j,m)<1,'analytic remainder')
need(half.pi_box()[1]<Q(22,7),'pi bound')
print('1020 coefficients, 12 remainder bounds, Machin enclosure checked')

42
43
44
45
46

def ratio(a,n):
b = 1−a
return Q(1−a**(2*n+1)−b**(2*n+1),2*b*(1−Q(1,4**n)))

47
48
49
50

def weight(a,n):
return Q(a*sum(a**j+(1−a)**j for j in range(2*n)),sum(Q(1,2**j) for j in range(2*n)))

51
52
53
54
55
56
57
58
59
60
61

def saddle(g,y):
need(g>0 and 0<y<=1,'profile domain')
k = g+(2−g)*y
s = Q((2+g)*y−g,y*k)
need(s==Q(1,y)−Q(2*g*(1−y),k*y),'saddle profile')
need((s−1)*y*k==(1−y)*((2−g)*y−g),'profile split')
if g>=1:
need(s<=1,'supercritical')
return s

62
63
64
65
66

def g_coefficients(g,y):
# Exact G = g0 + g1 l1 + g2 l2 of the expansion proposition, part (c), from J and DJ.
k = g+(2−g)*y

22


67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84

dk = 2−g
dy = Q(2*g*y*(1−y),k)
dw = Q(−2*y,k)
def parts(l1,l2):
J = Q(2*y,k)*l1+Q((2−g)*g*y*(1−y),k*k)
dJy = 2*l1*Q(k−y*dk,k*k)+(2−g)*g*Q((1−2*y)*k*k−2*y*(1−y)*k*dk,k**4)
DJ = dy*dJy+dw*Q(2*y,k)*l2
return −Q(J+DJ,y*y)+Q(2*J*dy,y**3)
g0 = parts(0,0)
g1 = parts(1,0)−g0
g2 = parts(0,1)−g0
need(g2==Q(4,k*k),'g2')
need(g1==Q(2*((3*g*g−4*g−4)*y*y−4*g*(g−1)*y+g*g),y*k**3),'g1')
need(g0==Q(g*(g−2)*(y−1)*((3*g*g−4*g−4)*y*y−4*g*(g−2)*y+g*g),y*k**4),'g0')
if y == 1:
need((g0,g1,g2)==(0,−1,1),'G at y=1 equals minus C_A')
for l1,l2 in ((Q(1,3),Q(−2,7)),(Q(5,2),Q(1,11))):
need(parts(l1,l2)==g0+g1*l1+g2*l2,'G affine')

85
86
87
88
89
90
91
92
93
94
95
96
97
98
99
100
101
102
103
104
105

def algebra():
for j in range(1,17):
a = Q(j,32)
r = [ratio(a,i) for i in range(1,28)]
need(r==sorted(r) and r[−1]<=Q(1,2*(1−a))<=1,'coefficient comparison')
need(r==[weight(a,i) for i in range(1,28)],'weighted mean')
for n in range(2,28):
need(all(r[k−1]*r[n−k−1]<=r[n−1] for k in range(1,n)),'coefficient products')
for j in range(1,97):
g = Q(j,24)
for k in range(1,65):
saddle(g,Q(k,64))
g_coefficients(g,Q(k,64))
if g<=2:
m = Q(k,128)
w = Q(3,2)*m−m*m
need(g+g*(g−1)*m−g*g*w−g*Q(1,2)==g*(1−2*m)*(1−g*m)*Q(1,2),'tilt')
need((1−2*m)*(1−g*m)>=0,'tilt sign')
print('432 coefficient ratios, 6144 profile points and G coefficients, 3072 tilt margins')

106
107
108
109
110
111
112
113
114
115
116
117

def certify():
cert = half.certificate()
expected = json.dumps(cert,sort_keys=True,indent=2)+'\n'
need(ROOT.joinpath('certificate.json').read_text()==expected,'changed certificate')
for i,rec in enumerate(cert):
counts = [len(t['edges'])−1 for t in rec['blocks']]
need(tuple(counts)==((593,51,572),(278,8,311))[i],'cover counts')
print('u times 10^30 floor',rec['root'],'M times 10^24 floor',rec['value'],'cells',counts)
print('Nonpositive coefficients in six independent sign checks',bernstein.run())
return cert

118
119
120
121
122
123
124

if __name__ == '__main__':
inventory()
algebra()
coefficients()
certify()

References
[1] J. Wellner. Problem 1.3 in Stein’s method and applications in high dimensional statistics. American
Institute of Mathematics problem list, Section 1. Quoted from an archived copy of the source of the
list.
[2] Anonymous (creator as listed). Power concavity of symmetric stable densities: sharp degeneration at
the Gaussian boundary. Unrefereed manuscript, version 0.1.0 candidate, 8 September 2026. Zenodo
22659265. Identical release in the public GitHub repository of the account ipitchford. Not by the
present author.

23


[3] S. Bobkov and M. Madiman. The entropy per coordinate of a random vector is highly constrained
under convexity conditions. IEEE Transactions on Information Theory 57 (2011), 4940 to 4954.
Numbering and page from arXiv 1006.2883 version 2.
[4] C. Borell. Convex set functions in d space. Periodica Mathematica Hungarica 6 (1975), 111 to 136.
[5] H. J. Brascamp and E. H. Lieb. On extensions of the Brunn Minkowski and Prékopa Leindler
theorems, including inequalities for log concave functions, and with an application to the diffusion
equation. Journal of Functional Analysis 22 (1976), 366 to 389.
[6] M. Kanter. Stable densities under change of scale and total variation inequalities. Annals of
Probability 3 (1975), 697 to 707.
[7] N. Laha, Z. Miao and J. A. Wellner. Bi s∗ concave distributions. Journal of Statistical Planning
and Inference 215 (2021), 127 to 157. Section and page from arXiv 2006.03989 version 2.
[8] T. Simon. Multiplicative strong unimodality for positive stable laws. arXiv 1002.4977, 2010.

24
