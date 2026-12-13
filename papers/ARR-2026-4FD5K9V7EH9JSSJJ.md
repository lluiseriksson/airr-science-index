# Exact Sharp Logarithmic Sobolev Laws, Discontinuous Integrated-Gamma_2 Phase Transition at p_c = 1/8, and All-Dimension chi^2-to-KL Limits for Classical Jacobi and Wright-Fisher Diffusions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4FD5K9V7EH9JSSJJ/](https://airr.science/papers/ARR-2026-4FD5K9V7EH9JSSJJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4FD5K9V7EH9JSSJJ/ARR-2026-4FD5K9V7EH9JSSJJ-v1.pdf](https://airr.science/papers/ARR-2026-4FD5K9V7EH9JSSJJ/ARR-2026-4FD5K9V7EH9JSSJJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4FD5K9V7EH9JSSJJ` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluís Eriksson
- **Subjects:** Probability Theory, Functional Analysis, Mathematics, Information Theory
- **Keywords:** logarithmic-sobolev-inequality, jacobi-diffusion, wright-fisher-diffusion, bakry-emery-gamma2, nonlinear-integration-by-parts, bobkov-isoperimetric-profile, chi-squared-to-kl-inequality, lean4-formalization
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264fd5k9v7eh9jssjj.v1](https://n2t.net/ark:/77985/a1arr20264fd5k9v7eh9jssjj.v1)

## How to Cite

> Lluís Eriksson (2026). Exact Sharp Logarithmic Sobolev Laws, Discontinuous Integrated-Gamma_2 Phase Transition at p_c = 1/8, and All-Dimension chi^2-to-KL Limits for Classical Jacobi and Wright-Fisher Diffusions. AIRR.SCIENCE, ARR-2026-4FD5K9V7EH9JSSJJ (v1). https://airr.science/papers/ARR-2026-4FD5K9V7EH9JSSJJ/

```bibtex
@article{arr_2026_4fd5k9v7eh9jssjj,
  author  = {Lluís Eriksson},
  title   = {{Exact Sharp Logarithmic Sobolev Laws, Discontinuous Integrated-Gamma_2 Phase Transition at p_c = 1/8, and All-Dimension chi^2-to-KL Limits for Classical Jacobi and Wright-Fisher Diffusions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4FD5K9V7EH9JSSJJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4FD5K9V7EH9JSSJJ/},
}
```

## Abstract

We establish four quantitative results on the sharp logarithmic Sobolev constant rho_LS(p,q) of the classical Jacobi diffusion L_{p,q} f(x) = x(1-x) f''(x) + (p - (p+q)x) f'(x) on (0,1) with invariant measure Beta(p,q) (p,q > 0) and its multivariate Wright-Fisher / Dirichlet(alpha_1,...,alpha_d) extension on the (d-1)-simplex Delta_{d-1}. (1) For symmetric Jacobi diffusions (p = q > 0), an exact four-line nonlinear integration-by-parts identity proves a sharp discontinuous phase transition at p_c = 1/8 for the exponentially weighted integrated-Gamma_2 functional kappa_FI(p) = 2p (p >= 1/8) vs -inf (0 < p < 1/8), yielding the exact sharp logarithmic Sobolev constant rho_LS(p,p) = 2p = lambda_1(L_{p,p}) for all p >= 1/8 (4x below the Bakry-Emery p = 1/2 wall), an explicit C^inf([0,1]) Bernoulli obstruction family u_eps(x) = (4(p+1)/3) ln(x + eps) with exact Beta-function divergence rate below 1/8, and an elementary global optimal-transport bound rho_LS(p,p) >= 8*pi * 16^{-p} B(p,p)^{-2} > 0 proving strict separation for 0 < p < 1/8. (2) For asymmetric Jacobi diffusions (p >= q > 0), a three-parameter nonlinear flux yields the closed-form lower bound rho_+(p,q) = (4p^2 + 4pq + 2p - q + Delta(p,q)^{1/2})/(8p) whenever Delta(p,q) = (8p-1)(8p^2 q - 4p^2 + 4pq - q^2) >= 0, which reduces to 2p on p = q >= 1/8, analytically dominates the entire Bakry-Emery family sup_{n in [2p, inf]} rho_CD(p,q; n) for every p > q >= 1/2 (up to 2.75x at (1, 1/2)), and penetrates into the Ric = -inf regime down to q_min(p) = 2p/(2p + 1 + 2(p(p+1))^{1/2}) < 1/2. (3) We determine the exact large-N logarithmic Sobolev law lim_{N->inf} rho_LS(theta N, (1-theta)N)/N = lim_{N->inf} rho_OT(theta N, (1-theta)N)/N = rho_inf(theta):= inf_x (theta - x)^2 / (2 x(1-x) D_KL(theta || x)) with an explicit O((ln N)/N) lower rate, prove rho_inf(1/2 - delta) = 1 - (8/9) delta^2 + O(delta^4) (showing every CD(rho,n) bound and rho_+ are strictly asymptotically suboptimal for theta != 1/2), prove strict monotonicity on (0, 1/2], and extend the limit to general 1D exponential-family diffusions. (4) We prove the exact all-dimension sharp chi^2-to-KL inequality D_KL(theta || x) <= (1/(2 rho_inf(theta_*))) chi^2(theta || x) <= (1/(1 + 2(theta_*(1-theta_*))^{1/2})) chi^2(theta || x) on Delta_{d-1} for all d >= 2 via two-level Lagrange collapse; establish an exact diagonal warped-product stick-breaking metric for Wright-Fisher diffusions giving rho_LS^{WF}(a,...,a) >= 2a for all d >= 2 and all a >= (2d-3)^2/(8(d-1)^2) < 1/2; and prove Gamma_WF(D_KL(theta ||.)) = chi^2(theta ||.) yielding the sharp multivariate WKB upper bound limsup_{N->inf} rho_LS^{WF}(theta N)/N <= rho_inf(theta_*) < 1 for every d >= 3. All core algebraic identities and inequalities are machine-verified in 33 standalone Init-only Lean 4.36.0 theorems, 5 zero-float 60-digit interval-arithmetic certificates, and 11 adversarial pytest checks.

## Full Text

Exact Sharp Logarithmic Sobolev Laws, Discontinuous
Integrated-Γ2 Phase Transition at pc = 1/8, and
All-Dimension χ2-to-KL Limits for Classical Jacobi and
Wright–Fisher Diffusions
Lluís Eriksson∗
December 10, 2026

Abstract
We establish four quantitative results on the sharp logarithmic Sobolev constant ρLS (p, q) of the
classical Jacobi diffusion Lp,q f (x) = x(1 − x)f ′′ (x) + (p − (p + q)x)f ′ (x) on (0, 1) with invariant measure
µp,q = Beta(p, q) (p, q > 0) and its multivariate Wright–Fisher / Dirichlet(α1 , . . . , αd ) extension on the
(d − 1)-simplex ∆d−1 .
First, for symmetric Jacobi diffusions (p = q > 0), we establish an exact four-line nonlinear integrationby-parts identity for the integrated Γ2 functional and prove a sharp discontinuous phase transition at
pc = 1/8:
R

Γ2 (u) eu dµp,p
2p,
p ≥ 1/8,
R
=
κFI (p) :=
inf
Γ(u) eu dµp,p
−∞, 0 < p < 1/8.
u∈C 2 ([0,1])
u̸≡const

For p ≥ 1/8, this establishes exponential Fisher-information decay and the exact sharp logarithmic
Sobolev constant ρLS (p, p) = 2p = λ1 (Lp,p ), penetrating a factor of 4 below the Bakry–Émery curvature
wall p = 1/2 deep into the Ric = −∞ boundary regime. For 0 < p < 1/8, the explicit smooth family
uε (x) = 4(p+1)
ln(x + ε) ∈ C ∞ ([0, 1]) annihilates the square term and drives the quotient to −∞ at the
3
B(p+2,(2−7p)/3) −(2−7p)/3
ε
exact Beta-function rate − 1−8p
, while an elementary optimal-transport bound
9
B((7p+1)/3,p+1)
−p
−2
yields ρLS (p, p) ≥ 8π · 16 B(p, p) > 0, proving strict separation between κFI and ρLS .
Second, for asymmetric Jacobi diffusions (p ≥ q > 0), we derive a closed-form nonlinear Γ2 lower bound
ρ+ (p, q) = (4p2 + 4pq + 2p − q + ∆(p, q)1/2 )/(8p) whenever ∆(p, q) := (8p − 1)(8p2 q − 4p2 + 4pq − q 2 ) ≥ 0.
It reduces identically to 2p on the diagonal p = q ≥ 1/8, strictly dominates the entire Bakry–Émery family
supn∈[2p,∞] ρCD (p, q; n) analytically for every p > q ≥ 1/2 (up to 2.75× sharper at (1, 1/2)), penetrates
into the Ric = −∞ regime q < 1/2 down to qmin (p) = 2p/(2p + 1 + 2(p(p + 1))1/2 ) < 1/2, and converges
in the large-N limit to 21 + (θ(1 − θ))1/2 .
Third, we determine the exact large-N logarithmic Sobolev law for every asymmetry fraction θ ∈ (0, 1):
lim

N →∞

ρLS (θN, (1 − θ)N )
ρOT (θN, (1 − θ)N )
= lim
N →∞
N
N
= ρ∞ (θ) :=

(θ − x)2
,
x∈(0,1)\{θ} 2x(1 − x) DKL (θ∥x)
inf

with an explicit O((ln N )/N ) non-asymptotic lower rate proved via an exact incomplete-Beta hazard
inequality, a self-contained four-line proof of Bobkov’s Gaussian tail bound, and a three-line isoperimetric
ratio minimum principle, and extend this limit to general one-dimensional exponential-family diffusions.
We prove ρ∞ (1/2 − δ) = 1 − 89 δ 2 + O(δ 4 ), showing that every Bakry–Émery CD(ρ, n) bound as well
as our closed-form nonlinear Γ2 bound ρ+ (all saturating at 1 − δ 2 + O(δ 4 )) is strictly asymptotically
suboptimal for every θ ̸= 1/2.
Fourth, we prove the exact all-dimension sharp χ2 -to-KL inequality on ∆d−1 : for every d ≥ 2 and
θ ∈ int(∆d−1 ) with θ∗ := mini θi ≤ 1/2, DKL (θ∥x) ≤ 2ρ∞1(θ∗ ) χ2 (θ∥x) with sharp constant 2ρ∞1(θ∗ ) ≤
1
< 1. For the multivariate Wright–Fisher / Dirichlet(α) diffusion, an exact warped-product
1+2(θ (1−θ ))1/2
∗

∗

2
2
stick-breaking metric identity yields ρWF
LS (a, . . . , a) ≥ 2a for all d ≥ 2 and all a ≥ (2d−3) /(8(d−1) ) < 1/2
2
(penetrating Ric = −∞ in every dimension), while the identity ΓWF (DKL (θ∥·)) = χ (θ∥·) yields the

∗ Independent Research. Public record ARR-2026-4FD5K9V7EH9JSSJJ on https://airr.science. Formal Lean 4.36.0 proof artifact (JacobiLogSobolev.lean, 33 standalone theorems) and zero-float interval-arithmetic verification suite (certify_cycle8.py,
5 certified theorems, 11 adversarial tests) are archived with this record.

1


sharp WKB upper bound lim supN →∞ ρWF
LS (θN )/N ≤ ρ∞ (θ∗ ) < 1 for every d ≥ 3. All core algebraic
identities and inequalities are machine-verified in 33 standalone Init-only Lean 4.36.0 theorems and
5 zero-float 60-digit interval-arithmetic certificates.

MSC 2020: 39B62, 60J60, 47D07, 26D10, 94A17.
Keywords: logarithmic Sobolev inequality, Jacobi diffusion, Wright–Fisher diffusion, Bakry–Émery Γ2
calculus, nonlinear integration by parts, Bobkov isoperimetric profile, χ2 -divergence, Kullback–Leibler
divergence.

1

Introduction and Main Results

The classical Jacobi diffusion operator on (0, 1) with shape parameters p, q > 0 is given by

Lp,q f (x) = x(1 − x)f ′′ (x) + p − (p + q)x f ′ (x),

(1)

symmetric with respect to the Beta(p, q) probability measure
dµp,q (x) = fp,q (x) dx =

1
xp−1 (1 − x)q−1 dx,
B(p, q)

x ∈ (0, 1),

with carré du champ Γ(f ) = x(1 − x)(f ′ )2 and spectral gap λ1 (Lp,q ) = p + q (realized by the linear
p
eigenfunction f (x) = x − p+q
). Under the affine rescaling y = 1 − 2x ∈ (−1, 1), the operator 4Lp,q coincides
with the standard Jacobi polynomial generator Lα,β g(y) = (1 − y 2 )g ′′ (y) + ((β − α) − (α + β + 2)y)g ′ (y) with
α = p − 1 and β = q − 1; in particular, the symmetric case p = q = d/2 corresponds to the radial part of the
spherical Laplacian on Sd (the ultraspherical operator of dimension d), while p = q = 1/2 is the Chebyshev
operator on S1 .
Following Gross [13] and Bakry–Gentil–Ledoux [3], the optimal logarithmic Sobolev constant ρLS (p, q) ∈
[0, ∞) of (Lp,q , µp,q ) is the largest ρ ≥ 0 such that
Entµp,q (f ) :=
2

Z 1
0

f ln f dµp,q −
2

2

Z 1


f dµp,q ln
2

Z 1


2

f dµp,q

0

0

2
≤
ρ

Z 1

Γ(f ) dµp,q

(2)

0

R
1
for all smooth f ∈ C 1 ([0, 1]), or equivalently Entµp,q (g) ≤ 2ρ
Iµp,q (g) where Iµp,q (g) := Γ(g)
g dµp,q =
R
Γ(ln g) g dµp,q is the Fisher information of a positive density g. Linearizing (2) around f ≡ 1 gives the
universal spectral upper bound ρLS (p, q) ≤ λ1 (Lp,q ) = p + q.
In the geodesic coordinate x = sin2 (θ/2) (θ ∈ (0, π)), the metric becomes flat (Γ(f ) = (f ′ (θ))2 ), the
−1
invariant measure takes the form dµp,q (θ) = ψp,q (θ) dθ with ψp,q (θ) = Zp,q
(sin(θ/2))2p−1 (cos(θ/2))2q−1 , and
′′
′
′
the generator reads Lp,q f = f − Vp,q (θ)f with

1
θ 
1
θ
′
Vp,q
(θ) = − p −
cot + q −
tan ,
2
2
2
2

′′
Vp,q
(θ) =

2p − 1
2q − 1
+
.
2
4 sin (θ/2) 4 cos2 (θ/2)

(3)

Accordingly, the iterated carré du champ Γ2 (f ) := 12 Lp,q (Γ(f )) − Γ(f, Lp,q f ) is
′′
Γ2 (f )(θ) = (f ′′ (θ))2 + Vp,q
(θ) (f ′ (θ))2 .

Two classical barriers have governed the literature since Mueller–Weissler [14], Bakry–Émery [2], Bakry [1],
Diaconis–Saloff-Coste [8], Fontenas [12], Dolbeault–Esteban–Loss [9, 10], and Bakry–Gentil–Ledoux [3]:
′′
1. The curvature wall min(p, q) = 1/2. From (3), inf θ Vp,q
(θ) = −∞ whenever min(p, q) < 1/2: the
density ψp,q (θ) diverges as an integrable power law at the boundary, and every standard Bakry–Émery
curvature-dimension condition CD(ρ, n) with dimension n ∈ [1, ∞] fails (ρ = −∞; while generalized
sub-unit CD(2p − 1, 2p) formally holds for 0 < p < 1/2, its curvature 2p − 1 < 0 is negative and the
quadratic coefficient 1 − 1/(2p) < 0 reverses sign, so the classical CD(ρ, n) log-Sobolev derivation
breaks down). For p ≥ q ≥ 1/2, Bakry–Émery CD(ρ, n) yields the family of bounds

p + q − 1 + (2p − 1)(2q − 1)
ρCD(∞) (p, q) =
2

1/2
,

ρCD(2p) (p, q) =

p(p + 3q − 2)
,
2p − 1

(4)

and more generally supn∈[2p,∞] ρCD (p, q; n) (explicitly recorded in (24) below). On the symmetric
diagonal p = q ≥ 1/2, CD(2p − 1, 2p) gives the exact constant ρLS (p, p) = 2p, leaving the entire
2


singular regime 0 < p < 1/2 (fractional ultraspherical dimension d = 2p ∈ (0, 1)) outside the standard
CD(ρ, n) (n ≥ 1) framework. Nonlinear-flow and integrated-Γ2 methods (Bakry [1], Fontenas [12],
Dolbeault–Esteban–Kowalczyk–Loss [9], Dolbeault–Esteban–Loss [10]) have been developed primarily
for integer/super-unit spherical dimensions d ≥ 1 (p ≥ 1/2) and interpolation inequalities; Theorem 1.1
determines the exact sharp domain p ≥ 1/8 of exponential-weight integrated-Γ2 positivity for symmetric
Jacobi diffusions and identifies the precise Riccati/Bernoulli obstruction below 1/8.
2. The asymmetric gap and large-N exact limit. For p ̸= q, the exact value of ρLS (p, q) is unknown
even asymptotically as p = θN , q = (1 − θ)N , N → ∞. Both ρCD(∞) (θN, (1 − θ)N )/N and
supn≥2p ρCD (θN, (1 − θ)N ; n)/N converge to 12 + (θ(1 − θ))1/2 < 1, whereas λ1 /N = 1, leaving an
O(N ) gap across every θ ∈ (0, 1) \ {1/2}.
In this paper we resolve both barriers and establish their multivariate simplex counterparts in four
interlocking theorems.
Theorem 1.1 (Discontinuous Integrated-Γ2 Phase Transition at pc = 1/8 and Sharp Symmetric LSI). Let
p > 0 and consider the symmetric Jacobi diffusion (Lp,p , µp,p ) on (0, 1).
d
u(sin2 (θ/2)),
(i) Exact nonlinear integration-by-parts identity. For every u ∈ C 2 ([0, 1]), setting v(θ) := dθ
#
2
Z π
Z π "
 u
3
8p − 1
4
′
2
v eu dµp,p . (5)
Γ2 (u) − 2p Γ(u) e dµp,p =
v − cot θ v +
v
+
2
4(p
+
1)
16(p
+
1)
0
0

(ii) Exact discontinuous phase transition. Define the optimal Fisher-information exponential decay rate
R1
Γ (u) eu dµp,p
0 2
κFI (p) :=
inf
.
R
1
u∈C 2 ([0,1])
Γ(u) eu dµp,p
0
u̸≡const

Then the integrated-Γ2 functional κFI (p) (as distinct from ρLS (p, p), which stays positive below 1/8)
undergoes a discontinuous jump from −∞ to 1/4 at pc = 1/8:
(
2p,
p ≥ 1/8,
κFI (p) =
(6)
−∞, 0 < p < 1/8.
Specifically, for every 0 < p < 1/8, the smooth elementary family uε (x) := 4(p+1)
ln(x + ε) ∈ C ∞ ([0, 1])
3
(ε > 0) annihilates the square term in (5) identically and satisfies
R1

2−7p

Γ (u ) euε dµp,p
1 − 8p B p + 2, 3
0 2 ε
 ε−(2−7p)/3 1 + o(1) −→ −∞ (ε ↓ 0). (7)
= 2p −
R1
7p+1
9
B 3 , p+1
Γ(uε ) euε dµp,p
0
(iii) Exact sharp logarithmic Sobolev constant for all p ≥ 1/8. For every p ≥ 1/8, the heat semigroup
satisfies Iµp,p (Pt f ) ≤ e−4pt Iµp,p (f ) for all smooth f > 0, and
ρLS (p, p) = 2p = λ1 (Lp,p )

∀p ≥

1
.
8

(8)

(iv) Strict separation below pc = 1/8. For every 0 < p ≤ 1/2, the optimal-transport constant ρOT (p, p)
satisfies
ρLS (p, p) ≥ ρOT (p, p) ≥ 8π · 16−p B(p, p)−2 > 0.
(9)
In particular, for every 0 < p < 1/8, κFI (p) = −∞ < 0 < ρLS (p, p).
Theorem 1.2 (Closed-Form Asymmetric Nonlinear Γ2 Bound Dominating CD(ρ, n) and Penetrating q < 1/2).
Let p ≥ q > 0 satisfy p > 1/8 and

∆(p, q) := (8p − 1) 8p2 q − 4p2 + 4pq − q 2 ≥ 0.
(10)
R
Then theR asymmetric Jacobi diffusion (Lp,q , µp,q ) satisfies the integrated Γ2 inequality Γ2 (u) eu dµp,q ≥
ρ+ (p, q) Γ(u) eu dµp,q for all u ∈ C 2 ([0, 1]), and hence
ρLS (p, q) ≥ ρ+ (p, q) :=

4p2 + 4pq + 2p − q + ∆(p, q)1/2
.
8p

Moreover:
3

(11)


(i) Diagonal reduction. For p = q ≥ 1/8, ∆(p, p) = p2 (8p − 1)2 and ρ+ (p, p) = 2p, recovering Theorem 1.1(iii).
(ii) Strict analytic dominance over the entire Bakry–Émery CD(ρ, n) family. Condition (10) holds for
all p ≥ q ≥ 1/2, and for every p > q ≥ 1/2, ρ+ (p, q) > supn∈[2p,∞] ρCD (p, q; n) strictly (while at
p = q ≥ 1/2, ρ+ (p, p) = 2p = ρCD (p, p; 2p) > ρCD(∞) (p, p) = 2p − 1; e.g. ρ+ (1, 1/2) = 11/8 =
2.75 supn≥2 ρCD (1, 1/2; n) = 5.5 ρCD(∞) (1, 1/2)).
(iii) Penetration into Ric = −∞. For every p > 1/8, (10) holds down to
qmin (p) :=

1
1/2 < 2
2p + 1 + 2 p(p + 1)
2p

(e.g. qmin (1) = 6 − 4 · 21/2 ≈ 0.3431, with ρ+ (1, 2/5) ∈ [1.164575, 1.164576] vs. CD = −∞).
(iv) Large-N scaling. For fixed θ ∈ [1/2, 1), limN →∞ ρ+ (θN, (1 − θ)N )/N = 12 + (θ(1 − θ))1/2 , matching
CD(∞) at leading order while retaining an explicit strictly positive O(1) gain.
Theorem 1.3 (Exact Large-N Jacobi Log-Sobolev Law and Structural Anatomy of ρ∞ (θ)). For θ ∈ (0, 1),
define the binary reverse Kullback–Leibler divergence DKL (θ∥x) := θ ln(θ/x) + (1 − θ) ln((1 − θ)/(1 − x))
(x ∈ (0, 1)) and
(θ − x)2
ρ∞ (θ) :=
inf
g(θ, x),
g(θ, x) :=
.
(12)
2x(1 − x) DKL (θ∥x)
x∈(0,1)\{θ}
x(1−x)f

(x)2

p,q
Let ρOT (p, q) := inf x∈(0,1) ϕ(Φ−1 (Fp,q
(x)))2 denote the Bobkov Gaussian optimal-transport lower bound for µp,q
(where Fp,q is the CDF of µp,q and ϕ, Φ are the standard Gaussian density and CDF).

(i) Exact asymptotic law. For every θ ∈ (0, 1),
lim

N →∞

ρLS (θN, (1 − θ)N )
ρOT (θN, (1 − θ)N )
= lim
= ρ∞ (θ).
N
→∞
N
N

(13)

Moreover, for every θ ∈ (0, 1) \ {1/2}, there exists an explicit constant K(θ) > 0 such that ρLS (θN, (1 −
θ)N )/N ≥ ρOT (θN, (1 − θ)N )/N ≥ ρ∞ (θ) − K(θ) (ln N )/N for all sufficiently large N .
(ii) Exact analytic properties of ρ∞ . The function ρ∞ : (0, 1) → (1/2, 1] satisfies ρ∞ (1 − θ) = ρ∞ (θ),
ρ∞ (1/2) = 1, limθ↓0 ρ∞ (θ) = 1/2, and is strictly increasing on (0, 1/2]. For every θ ∈ (0, 1/2), every
minimizer x∗ (θ) of g(θ, ·) lies strictly in (θ, 1/2). Furthermore, for every θ ∈ (0, 1) \ {1/2},
1/2
1
+ θ(1 − θ)
≤ ρ∞ (θ) < 1,
2

(14)

with strict inequality ρ∞ (θ) > 12 + (θ(1 − θ))1/2 near θ = 1/2 quantified by the exact Taylor expansion


1
8
1
1 1
ρ∞
− δ = 1 − δ 2 + O(δ 4 ),
x∗
−δ =
− δ + O(δ 3 )
(δ ↓ 0),
(15)
2
9
2
2 3
whereas 21 + (θ(1 − θ))1/2 = 1 − δ 2 + O(δ 4 ).
(iii) Laguerre scaling limit. For every fixed q ≥ 1/2, limp→∞ ρLS (p, q)/p = 1/2.
−1 −N I(x)
Theorem 1.3 extends to general 1D exponential-family diffusions dµN (x) = ZN
e
ω(x) dx with
diffusivity a(x) > 0 (Theorem 5.4, Section 5).
Finally, consider the multivariate Wright–Fisher diffusion on the open (d − 1)-simplex int(∆d−1 ) =
Pd
{x ∈ (0, 1)d : i=1 xi = 1} (d ≥ 2) with parameters α = (α1 , . . . , αd ) ∈ (0, ∞)d and invariant measure
µα = Dirichlet(α) [11] (whose qualitative finite-type logarithmic Sobolev dichotomy was established by
Stannat [18]):

LWF
α f (x) =

d
X

xi (δij − xj ) ∂xi ∂xj f (x) +

i,j=1

whose carré du champ is ΓWF (f )(x) =

d
X
i=1

Pd


αi − |α|xi ∂xi f (x),

|α| :=

d
X

αi ,

(16)

i=1

WF
i,j=1 xi (δij − xj )(∂xi f )(∂xj f ) and spectral gap is λ1 (Lα ) = |α|.
Pd
For θ, x ∈ int(∆d−1 ), recall the Kullback–Leibler divergence DKL (θ∥x) := i=1 θi ln(θi /xi ) and the Pearson
2
Pd
Pd θ 2
i)
χ2 -divergence χ2 (θ∥x) := i=1 (θi −x
= i=1 xii − 1.
xi

4


Table 1: Certified 60-digit outward-rounded benchmarks comparing Bakry–Émery CD(ρ, ∞), Bakry’s
CD(ρ, 2p), and our closed-form nonlinear Γ2 bound ρ+ (p, q) (Theorem 1.2). All decimal entries are certified
enclosures from cycle8_certificates.json.
(p, q)

ρCD(∞) (p, q)

ρCD(2p) (p, q)

ρ+ (p, q) (Thm. 1.2)

Gain over max(CD(∞), CD(2p))

(1/8, 1/8)
(1/4, 1/4)
(1, 2/5)
(1, 1/2)
(2, 1/2)
(2, 1)
(5, 1)
(10, 5)
(84, 36)
(700, 300)

−∞
−∞
−∞
0.250000
0.750000
1.866025
4.000000
13.538348
113.944926
957.211973

−∞
−∞
−∞
0.500000
1.000000
2.000000
3.333333
12.105263
95.568862
799.571122

0.250000 (exact)
0.500000 (exact)
1.164575
1.375000 (11/8)
1.937500 (31/16)
2.848386
4.928122
14.513748
114.910321
958.177288

+∞ (Ric = −∞)
+∞ (Ric = −∞)
+∞ (Ric = −∞)
2.750× (+0.875)
1.938× (+0.938)
1.424× (+0.848)
1.232× (+0.928)
+0.975
+0.965
+0.965

Theorem 1.4 (All-Dimension Sharp χ2 -to-KL Inequality and Wright–Fisher Simplex LSI Bounds). Let
d ≥ 2.
(i) Exact sharp χ2 -to-KL inequality on ∆d−1 . For every θ ∈ int(∆d−1 ) with minimum atom θ∗ :=
min1≤i≤d θi ∈ (0, 1/2],
χ2 (θ∥x)
inf
= ρ∞ (θ∗ ).
(17)
x∈int(∆d−1 )\{θ} 2 DKL (θ∥x)
Equivalently, for all x ∈ int(∆d−1 ),
DKL (θ∥x) ≤

1
1
χ2 (θ∥x) ≤
χ2 (θ∥x),
2ρ∞ (θ∗ )
1 + 2(θ∗ (1 − θ∗ ))1/2

(18)

where the first constant 2ρ∞1(θ∗ ) is exact and strictly sharpens the distribution-free inequality DKL (θ∥x) ≤
χ2 (θ∥x) (cf. Csiszár [7], Sason–Verdú [17]) to its optimal fixed-θ constant for every θ ∈ int(∆d−1 ).
(ii) Warped-product stick-breaking lower bound and all-dimension Ric = −∞ penetration. For every
α ∈ (0, ∞)d ,


d
X
απ(k) ,
ρWF
min ρJac
απ(j)  > 0.
(19)
LS (α) ≥ max
LS
π∈Sd 1≤k≤d−1

j=k+1

In particular, for symmetric Dirichlet(a, . . . , a) on ∆d−1 , defining
ac (d) :=

1
(2d − 3)2
<
2
8(d − 1)
2

(d ≥ 2),

we have ρWF
LS (a, . . . , a) ≥ 2a for every a ≥ ac (d), penetrating strictly below the Bakry–Émery curvature
wall a = 1/2 in every simplex dimension d ≥ 2.
(iii) Sharp multivariate WKB upper bound and strict gap below λ1 . On int(∆d−1 ), ΓWF (DKL (θ∥·))(x) =
χ2 (θ∥x) identically, and consequently for every θ ∈ int(∆d−1 ),
ρWF
LS (θN )
≤ ρ∞ (θ∗ ).
N
N →∞

lim sup

(20)

In particular, for the symmetric simplex θ = (1/d, . . . , 1/d) in every dimension d ≥ 3, this yields a
strict gap below the spectral gap: lim supN →∞ ρWF
LS (N/d, . . . , N/d)/N ≤ ρ∞ (1/d) < 1 = λ1 /N .
Figure 1 and Table 1 summarize the quantitative improvements certified by our zero-float 60-digit
interval-arithmetic suite across all four theorems.

2

Polynomial-Space Semigroup Invariance for All p, q > 0

Because the singular regime min(p, q) < 1/2 has unbounded negative Ricci curvature near the boundary
{0, 1}, one must verify rigorously that the Bakry–Émery heat-flow differentiation of entropy and Fisher
information introduces no anomalous boundary terms. The algebraic structure of Lp,q resolves this cleanly
in one lemma.
5


Figure 1: Quantitative summary of Theorems 1.1–1.4. (a) Discontinuous phase transition of κFI (p) at
pc = 1/8 (2p for p ≥ 1/8 vs. −∞ for 0 < p < 1/8, illustrated by the finite-ε Rayleigh quotients of
uε (x) = 4(p+1)
ln(x + ε)), contrasted with Bakry–Émery’s p = 1/2 wall and the global OT lower bound
3
8π · 16−p B(p, p)−2 > 0. (b) Exact large-N Jacobi law ρ∞ (θ) strictly above both the nonlinear-Γ2 /CD(∞)
limit 12 + (θ(1 − θ))1/2 and Bakry’s CD(ρ, 2p) limit 32 − max(θ, 1 − θ). (c) Closed-form asymmetric bound
ρ+ (p, q) strictly dominating supn≥2p CD(p, q; n) and penetrating the Ric = −∞ slice q = 0.4. (d) All1
dimension sharp χ2 -to-KL constant 2ρ∞1(1/d) , closed-form bound 1+2(d−1)
1/2 /d , and symmetric Wright–Fisher
simplex envelope on ∆d−1 (d = 2, . . . , 10).
Lemma 2.1 (Polynomial Invariance and Integrated-Γ2 Criterion for All p, q S
> 0). Let p, q > 0. Let PN
denote the space of real polynomials of degree at most N on [0, 1], and let P = N ≥0 PN .
(i) For every N ≥ 0, Lp,q (PN ) ⊆ PN . The Jacobi semigroup Pt = etLp,q restricts to a smooth oneR1
parameter Markov semigroup on PN satisfying min[0,1] Pt f ≥ min[0,1] f and limt→∞ Pt f = 0 f dµp,q
in C ∞ ([0, 1]).
R1
R1
(ii) For all g, h ∈ C 2 ([0, 1]), 0 (Lp,q g) h dµp,q = − 0 Γ(g, h) dµp,q .
R1
R1
(iii) If ρ > 0 satisfies 0 Γ2 (u) eu dµp,q ≥ ρ 0 Γ(u) eu dµp,q for all u ∈ C ∞ ([0, 1]), then for every f ∈ P
with min[0,1] f > 0 and all t ≥ 0,
Iµp,q (Pt f ) ≤ e−2ρt Iµp,q (f ),
and the logarithmic Sobolev inequality (2) holds with constant ρ, i.e., ρLS (p, q) ≥ ρ.
Proof. (i) For any k ≥ 0, Lp,q (xk ) = −k(k + p + q − 1)xk + k(k + p − 1)xk−1 ∈ Pk , so Lp,q is upper triangular
on PN with distinct non-positive eigenvalues −λk = −k(k + p + q − 1) (0 ≤ k ≤ N ; note λk > 0 for all
k ≥ 1 since p + q > 0). Thus Pt = etLp,q is well-defined on PN by finite-dimensional
matrix exponentiation
R
and converges exponentially in every C m ([0, 1]) norm to the λ0 = 0 projection f dµp,q . By the parabolic
6


maximum principle (at an interior minimum x ∈ (0, 1), f ′ = 0 and f ′′ ≥ 0 so Lp,q f ≥ 0; at x = 0, f ′ (0) ≥ 0
and p > 0 so Lp,q f (0) = pf ′ (0) ≥ 0; at x = 1, f ′ (1) ≤ 0 and q > 0 so Lp,q f (1) = −qf ′ (1) ≥ 0), Pt preserves
positivity and constants, hence min[0,1] Pt f ≥ min[0,1] f .
(ii) Since (xp (1 − x)q g ′ (x))′ = xp−1 (1 − x)q−1 Lp,q g(x), integration by parts on [δ, 1 − δ] gives
Z 1−δ

(Lp,q g) h dµp,q +

δ

Z 1−δ

Γ(g, h) dµp,q =

δ

i1−δ
1 h p
x (1 − x)q g ′ (x)h(x)
.
B(p, q)
δ

Because g ′ , h are bounded on [0, 1] and p, q > 0, the boundary term vanishes as δ ↓ 0.
(iii) Fix f ∈ PN with min[0,1] f > 0 and set ft := Pt f ∈ PN and ut := ln ft ∈ C ∞ ([0, 1]) for all t ≥ 0.
Every function in {ft , ut , Lp,q ft , Lp,q ut , Γ(ut )} lies in C ∞ ([0, 1]), so (ii) applies without boundary terms at
every step:
Z 1
Z 1
d
Entµp,q (ft ) =
(Lp,q ft ) (ut + 1) dµp,q = −
Γ(ft , ut ) dµp,q = −Iµp,q (ft ).
dt
0
0
R
Likewise, writing Iµp,q (ft ) = Γ(ut )eut dµp,q and differentiating in t (using ∂t ut = (Lp,q ft )/ft = Lp,q ut +
Γ(ut ) ∈ C ∞ ([0, 1]) and the symmetry rule (ii)),
d
Iµ (ft ) =
dt p,q
=

Z 1

2Γ(ut , Lp,q ut + Γ(ut )) + Γ(ut ) Lp,q ut + Γ(ut )

 ut
e dµp,q

0

Z 1

Z 1

2Γ(ut , Lp,q ut ) − Lp,q (Γ(ut )) eut dµp,q = −2
Γ2 (ut ) eut dµp,q ,

0

0

R
where the second
equality uses Lp,q (Γ(ut )) eut Rdµp,q = − Γ(Γ(ut ), eut ) dµRp,q = − Γ(Γ(ut ), ut ) eut dµp,q toR
gether with Γ(ut )(Lp,q ut + Γ(ut )) eut dµp,q = Γ(ut ) Lp,q (eut ) dµp,q = − Γ(Γ(ut ), ut ) eut dµp,q , both valid
d
by (ii) since Γ(ut ), eut ∈ C ∞ ([0, 1]). By hypothesis, dt
Iµp,q (ft ) ≤ −2ρIµp,q (ft ), so Iµp,q (ft ) ≤ e−2ρt Iµp,q (f ) by
R
d
Grönwall’s inequality. Integrating dt Entµp,q (ft ) = −Iµp,q (ft ) from 0 to ∞ (since ft → f dµp,q uniformly)
1
yields Entµp,q (f ) ≤ 2ρ
Iµp,q (f ). Finally, for any h ∈ C 1 ([0, 1]), replacing h by (h2 + ε2 )1/2 > 0 (which
R
decreases Γ and approaches Ent(h2 ) as ε ↓ 0) and approximating its derivative uniformly by polynomials
(Weierstrass) yields a sequence of strictly positive polynomials converging in C 1 ([0, 1]), establishing (2) for
all h ∈ C 1 ([0, 1]).
R

3

R

Proof of Theorem 1.1: Discontinuous Phase Transition at pc =
1/8

Proof of Theorem 1.1. Part (i): Exact nonlinear IBP identity. In geodesic coordinate x = sin2 (θ/2) ∈
(0, 1) (θ ∈ (0, π)), we have dx/dθ = 12 sin θ = (x(1 − x))1/2 and cot(θ/2) − tan(θ/2) = 2 cot θ, so (3) simplifies
′
′′
to Vp,p
(θ) = −(2p − 1) cot θ and Vp,p
(θ) = (2p − 1) csc2 θ = (2p − 1)(1 + c2 ), where c := cot θ satisfies
′
2
c = −(1 + c ). The probability measure with respect to dθ is
dµp,p (θ) =

21−2p
(sin θ)2p−1 dθ.
B(p, p)

d
For u ∈ C 2 ([0, 1]), let v(θ) := dθ
u(sin2 (θ/2)) = (x(1 − x))1/2 u′ (x), and set W (θ) := eu(θ) (sin θ)2p−1 , so
′
W /W = v + (2p − 1)c. Consider the nonlinear flux


1
2
3
F (θ) := c v −
v W (θ).
2(p + 1)

Differentiating F and dividing by W gives


F′
3
1
= −(1 + c2 )v 2 + 2cvv ′ −
v 2 v ′ + cv 2 −
v 3 v + (2p − 1)c
W
2(p + 1)
2(p + 1)
3
3
1
= −(1 + c2 )v 2 + (2p − 1)c2 v 2 + 2cvv ′ −
v2 v′ +
cv 3 −
v4 ,
2(p + 1)
2(p + 1)
2(p + 1)
2p−1
3
where the coefficient of cv 3 uses 1 − 2(p+1)
= 2(p+1)
. Subtracting 2pv 2 + F ′ /W from Γ2 (u) = (v ′ )2 + (2p −
1)(1 + c2 )v 2 yields the exact pointwise identity (machine-verified in Lean 4 as symm_gamma2_ibp_identity

7


and symbolically in C01):
Γ2 (u) − 2p Γ(u) −

F′
3
3
1
= (v ′ )2 + c2 v 2 − 2cvv ′ +
v2 v′ −
cv 3 +
v4
W
2(p + 1)
2(p + 1)
2(p + 1)


2 
3
1
9
′
2
= v − cv +
v4
v
+
−
4(p + 1)
2(p + 1) 16(p + 1)2

2
3
8p − 1
= v ′ − cv +
v4 .
v2 +
4(p + 1)
16(p + 1)2

Check the boundary terms of F (θ) as θ ↓ 0 and θ ↑ π: since u ∈ C 2 ([0, 1]), u′ (x) is bounded on [0, 1], so
v(θ) = 12 sin θ u′ (x) = O(θ) as θ ↓ 0. Hence cv 2 = O(θ) and v 3 = O(θ3 ), while W (θ) = Θ(θ2p−1 ). Therefore
F (θ) = O(θ2p ) → 0 as θ ↓ 0 for every p > 0, and symmetrically F (θ) = O((π − θ)2p ) → 0 as θ ↑ π.
21−2p
W (θ) and integrating over (0, π) proves (5).
Multiplying by B(p,p)
Parts (ii) and (iii): Phase transition at pc = 1/8
R and sharp LSI.RWhen p ≥ 1/8, both terms on the
right-hand side of (5) are pointwise non-negative, so ΓR2 (u) eu dµp,p ≥ 2p R Γ(u) eu dµp,p for all u ∈ C 2 ([0, 1]).
Taking uδ (x) = δ(x − 1/2) and letting δ → 0 gives Γ2 (uδ )euδ dµp,p / Γ(uδ )euδ dµp,p → λ1 (Lp,p ) = 2p,
proving κFI (p) = 2p for all p ≥ 1/8. By Lemma 2.1(iii), this implies Iµp,p (Pt f ) ≤ e−4pt Iµp,p (f ) and
ρLS (p, p) ≥ 2p; combined with ρLS (p, p) ≤ λ1 (Lp,p ) = 2p, we obtain (8).
Now assume 0 < p < 1/8. For any ε > 0, define the smooth function uε (x) := 4(p+1)
ln(x+ε) ∈ C ∞ ([0, 1]).
3
1/2

(x(1−x))
Then vε (θ) = (x(1 − x))1/2 u′ε (x) = 4(p+1)
3
x+ε
1−2x
cot θ = 2(x(1−x))1/2 gives

vε′ (θ) =

4(p + 1)
3


d
d
. Direct differentiation using dθ
= (x(1 − x))1/2 dx
and

1 − 2x
x(1 − x)
−
2(x + ε)
(x + ε)2


= cot θ vε (θ) −

3
vε (θ)2 ,
4(p + 1)

so the square term in (5) vanishes identically on (0, π) (Lean theorem bernoulli_ode_exact_solution_alg).
Substituting vε and euε (x) = (x + ε)4(p+1)/3 into (5) yields
R1
0

Γ2 (uε ) euε dµp,p

R1
0

Γ(uε ) euε dµp,p

R1

8p − 1
= 2p +
9

0

xp+1 (1 − x)p+1 (x + ε)(4p−8)/3 dx
.
R1
xp (1 − x)p (x + ε)(4p−2)/3 dx
0

(21)

Since 0 < p < 1/8, we have 7p+1
> 13 > 0, so by dominated convergence the denominator converges as ε ↓ 0
3
to the finite positive constant


Z 1
7p + 1
(7p−2)/3
p
x
(1 − x) dx = B
, p+1 .
3
0
For the numerator, substituting x = εt (t ∈ (0, 1/ε)) factors out ε(7p−2)/3 :
Z 1
x

p+1

(1 − x)

p+1

(x + ε)

(4p−8)/3

dx = ε

−(2−7p)/3

0

Z 1/ε

tp+1 (1 + t)(4p−8)/3 (1 − εt)p+1 dt.

0

Since 0 < p < 1/8, the exponent (2 − 7p)/3 exceeds 3/8 > 0, so the integrand is dominated uniformly in
ε > 0 by the Rintegrable function tp+1 (1 + t)(4p−8)/3 ∈ L1 ((0, ∞)). By dominated convergence, the integral
∞
converges to 0 tp+1 (1 + t)−(p+2)−(2−7p)/3 dt = B(p + 2, 2−7p
3 ). Because 8p − 1 < 0, (21) gives (7), proving
κFI (p) = −∞ for every 0 < p < 1/8.
Part (iv): Strict separation below pc = 1/8. By Bobkov’s functional isoperimetric criterion [4, 6]
−1
(pushing forward the standard Gaussian log-Sobolev inequality via the monotone rearrangement T = Fp,p
◦Φ
′
′
−2
in geodesic coordinate θ, where T (z) = ϕ(z)/ψp,p (T (z)) and hence ρLS ≥ inf z (T (z)) = ρOT ), we have
ρLS (p, p) ≥ ρOT (p, p) =

ψp,p (θ)2
.
−1
(Fp,p (θ)))2
θ∈(0,π) ϕ(Φ
inf

1−2p

2
When 0 < p ≤ 1/2, 2p − 1 ≤ 0 and 0 < sin θ ≤ 1 imply sin(θ)2p−1 ≥ 1 for all θ ∈ (0, π), so ψp,p (θ) ≥ B(p,p)

globally. Simultaneously, ϕ(Φ−1 (u)) ≤ ϕ(0) = (2π)−1/2 for all u ∈ (0, 1). Squaring the ratio immediately
yields (9).

8


4

Proof of Theorem 1.2: Closed-Form Asymmetric Nonlinear Γ2
Bound

Proof of Theorem 1.2. Set t := tan(θ/2) ∈ (0, ∞), so s1 := cot(θ/2) = 1/t, s2 := tan(θ/2) = t, s1 s2 = 1,
′′ 2
′′
2
s′1 = −(1 + s21 )/2, and s′2 = (1 + s22 )/2. From (3), Γ2 (u) = (v ′ )2 + Vp,q
v with Vp,q
= p−1/2
2 (1 + s1 ) +
q−1/2
2
u(θ)
2p−1
2q−1
(sin(θ/2))
(cos(θ/2))
satisfies
2 (1 + s2 ), and the unnormalized geodesic weight W (θ) := e
W ′ /W = v + (p − 1/2)s1 − (q − 1/2)s2 .
For any real parameters (A1 , A2 , B), introduce the three-parameter nonlinear flux

F (θ) := (A1 s1 − A2 s2 )v 2 + Bv 3 W (θ).
For every u ∈ C 2 ([0, 1]), we have v(θ) = O(θ) as θ ↓ 0 and v(θ) = O(π − θ) as θ ↑ π, so F (θ) = O(θ2p ) → 0
at 0 and F (θ) = O((π − θ)2q ) → 0 at π for all p, q > 0. Differentiating F/W = (A1 s1 − A2 s2 )v 2 + Bv 3 using
s′1 = −(1 + s21 )/2, s′2 = (1 + s22 )/2, s1 s2 = 1, and W ′ /W = v + (p − 1/2)s1 − (q − 1/2)s2 yields

A1 (1 + s21 ) + A2 (1 + s22 ) 2
F′
= −
v + 2(A1 s1 − A2 s2 )v + 3Bv 2 v ′
W
2

+ (p − 1/2)A1 s21 + (q − 1/2)A2 s22 − (p − 1/2)A2 − (q − 1/2)A1 v 2


 
+ A1 + (p − 1/2)B s1 − A2 + (q − 1/2)B s2 v 3 + Bv 4 .
2 2 q−1/2
2 2
Subtracting ρNL v 2 +F ′ /W from Γ2 (u) = (v ′ )2 + p−1/2
2 (1+s1 )v +
2 (1+s2 )v and completing the square in
′
v produces the exact pointwise identity (also machine-verified in Lean 4 as asym_gamma2_general_identity
and in C02):

Γ2 (u) − ρNL v 2 −


2
F′
3
= v ′ − (A1 s1 − A2 s2 )v − Bv 2 + K1 s21 v 2 + K2 s22 v 2 + Dv 4 − C1 s1 v 3 + C2 s2 v 3 , (22)
W
2

where
ρNL = 2A1 A2 + qA1 + pA2 +

p+q−1
,
2

1
K1 = − (2A1 − 1)(2A1 + 2p − 1),
4
1
D = − B(9B + 4),
4

1
C1 =
2A1 (1 + 3B) + (2p − 1)B ,
2

1
K2 = − (2A2 − 1)(2A2 + 2q − 1),
4

C2 =


1
2A2 (1 + 3B) + (2q − 1)B .
2

1
Now specialize A1 := 12 and B := − 2(p+1)
. This annihilates K1 and C1 identically (asym_specialization_
K1_C1_zero), and yields D = (8p − 1)/(16(p + 1)2 ) > 0 (since p > 1/8). Writing u := 2A2 , we obtain

(p + 1)u + p + 2q − 1
,
2
(u − 1)(u + 2q − 1)
,
K2 (u) = −
4

ρNL (u) =

C2 (u) =

(2p − 1)u − (2q − 1)
.
4(p + 1)

The remaining quartic form K2 s22 v 2 + C2 s2 v 3 + Dv 4 is pointwise non-negative whenever 4K2 (u)D ≥ C2 (u)2
(since D > 0, 4K2 D ≥ C22 ≥ 0 automatically forces K2 ≥ 0, making the quadratic form in (s2 v, v 2 ) positive
semidefinite). Using the exact algebraic identity (asym_discriminant_quadratic_identity)
8p ρNL (u) − (4p2 + 4pq + 2p − q)

2


− ∆(p, q) = 64p(p + 1)3 C2 (u)2 − 4K2 (u)D ,

(23)

whenever ∆(p, q) ≥ 0 the maximal admissible value of ρNL (u) is achieved at the larger root of C2 (u)2 =
4K2 (u)D, which equals ρ+ (p, q) in (11). Integrating (22) against dµp,q and applying Lemma 2.1(iii) proves
ρLS (p, q) ≥ ρ+ (p, q).
Verification of (i)–(iv). (i) For p = q ≥ 1/8, 8p3 − 4p2 + 4p2 − p2 = p2 (8p − 1), so ∆(p, p) = p2 (8p − 1)2 and
ρ+ (p, p) = (8p2 +p+p(8p−1))/(8p) = 2p (asym_discriminant_diagonal_factorization, asym_rho_plus_
reduces_to_2p_on_diagonal).
(ii) Let p ≥ q ≥ 1/2. Then 8p2 q − 4p2 + 4pq − q 2 = 4p2 (2q − 1) + q(4p − q) > 0, so ∆(p, q) > 0
(asym_discriminant_pos_above_half). Comparing 8pρ+ (p, q) with 8pρCD(∞) (p, q) = 4p2 + 4pq − 4p +
9


4p((2p − 1)(2q − 1))1/2 , both the linear part and the radicand satisfy strict inequalities (rho_plus_
strictly_beats_cd_inf):
(4p2 + 4pq + 2p − q) − (4p2 + 4pq − 4p) = 6p − q > 0,
∆(p, q) − 16p2 (2p − 1)(2q − 1) = 56p2 q − 12p2 − 8pq 2 − 4pq + q 2
= 16p2 (3q − 1) + 4p(p − q)(2q + 1) + q 2 > 0,
hence ρ+ (p, q) > ρCD(∞) (p, q) strictly for all p ≥ q ≥ 1/2.
We now prove analytically that ρ+ (p, q) strictly dominates the entire Bakry–Émery CD(ρ, n) family for
every p > q ≥ 1/2. For n ∈ [2p, ∞], completing the square in Γ2 (f ) − n1 (Lp,q f )2 ≥ ρ(f ′ )2 yields the full
CD(ρ, n) LSI bound
"
1/2 #
(2p − 1)(2q − 1)(n − 2p)(n − 2q)
n
p + q − 1 (2p − 1)(2q − 1)
ρCD (p, q; n) =
.
+
+
n−1
2
2(n − 1)
2(n − 1)

(24)

Set s := 1/(n − 1) ∈ [0, 1/(2p − 1)], u1 := 2p − 1 > 0, and u2 := 2q − 1 ≥ 0 (so (u1 + u2 )/2 = p + q − 1). By
AM–GM, ((1 − u1 s)(1 − u2 s))1/2 ≤ 1 − (p + q − 1)s, while u1 u2 − (p + q − 1)(u1 u2 )1/2 = (u1 u2 )1/2 ((u1 u2 )1/2 −
(u1 + u2 )/2) ≤ 0. Substituting into (24) yields the uniform upper bound
ρCD (p, q; n) ≤ (1 + s) ρCD(∞) (p, q) ≤

2p
ρCD(∞) (p, q)
2p − 1

∀ n ∈ [2p, ∞].

2p
We prove ρ+ (p, q) > 2p−1
ρCD(∞) (p, q) for all p > q ≥ 1/2. Multiplying by 8p(2p − 1) > 0, this is equivalent
to
1/2
(2p − 1)∆(p, q)1/2 + A(p, q) > 8p2 (2p − 1)(2q − 1)
,

where A(p, q) := (2p − 1)(4p2 + 4pq + 2p − q) − 8p2 (p + q − 1) = 8p2 − 6pq − 2p + q. Writing p = q + a
and q = 1/2 + b with a > 0 and b ≥ 0, we have A = 8a2 + 10ab + 3a + 2b2 + b > 0. If q = 1/2 (so the
right-hand side is 0) or if 8p2 ((2p − 1)(2q − 1))1/2 ≤ A, the inequality holds immediately. Otherwise q > 1/2
and 8p2 ((2p − 1)(2q − 1))1/2 − A > 0; squaring both sides and using the exact polynomial identity
64p4 (2p − 1)(2q − 1) + A2 − (2p − 1)2 ∆(p, q) = 16p3 (2q − 1)(p + q − 1)
reduces the inequality to A((2p − 1)(2q − 1))1/2 > p(2q − 1)(p + q − 1), i.e. A2 (2p − 1) > p2 (2q − 1)(p + q − 1)2 .
Direct expansion in (a, b) gives (machine-verified in Lean 4 as rho_plus_strictly_beats_sup_n_cd)

A2 (2p − 1) − p2 (2q − 1)(p + q − 1)2 = a 128a4 + 446a3 b + 96a3 + 572a2 b2 + 246a2 b + 18a2

4
3
2
+ 318ab3 + 206ab2 + 59
ab
+
64b
+
56b
+
12b
> 0
2
for all a > 0, b ≥ 0. Hence ρ+ (p, q) > supn∈[2p,∞] ρCD (p, q; n) strictly for every p > q ≥ 1/2.
(iii) For fixed p > 1/8, solving the quadratic q 2 − 4p(2p + 1)q + 4p2 = 0 gives the smaller positive root

1/2 
qmin (p) = 2p 2p + 1 − 2 p(p + 1)
=

2p
2p + 1 + 2 p(p + 1)

1/2 .

Moreover, qmin (p) < 1/2 ⇐⇒ 2(p(p + 1))1/2 > 2p − 1 ⇐⇒ 4p2 + 4p > 4p2 − 4p + 1 ⇐⇒ 8p > 1, so strict
penetration below q = 1/2 occurs for every p > 1/8.
(iv) Setting p = θN and q = (1−θ)N with θ ∈ [1/2, 1), we have ∆(θN, (1−θ)N ) = 64θ3 (1−θ)N 4 +O(N 3 )
1/2

and 4p2 +4pq = 4θN 2 , so ρ+ (θN, (1−θ)N )/N = 4θ+8θ(θ(1−θ))
8θ

5

+O(N −1 ) = 12 +(θ(1−θ))1/2 +O(N −1 ).

Proof of Theorem 1.3: Exact Large-N Jacobi Law and Universal
1D Limit

We assemble the proof of Theorem 1.3 from three self-contained elementary lemmas, requiring neither the
central limit theorem nor Laplace’s method for the lower bound.
p
Lemma 5.1 (Exact Incomplete-Beta Hazard and Uniform Stirling Tail Bound). Let p, q > 0 and µ := p+q
.

10


(i) For every x ∈ (0, µ),
Fp,q (x) ≤

x(1 − x)
fp,q (x),
p − (p + q)x

(25)

x(1−x)
and symmetrically, for every x ∈ (µ, 1), 1 − Fp,q (x) ≤ (p+q)x−p
fp,q (x).

(ii) Whenever p = θN ≥ 1 and q = (1 − θ)N ≥ 1 (θ ∈ (0, 1)), for every x ∈ (0, θ),


1
1
2πN θ
1
1
ln
≤ N DKL (θ∥x) + CN (θ),
CN (θ) := ln
+
+
,
Fp,q (x)
2
1−θ
12θN
12(1 − θ)N

(26)

and symmetrically for x ∈ (θ, 1) with 1 − Fp,q (x) and θ ↔ 1 − θ.
Proof. (i) Directly differentiating t(1 − t)fp,q (t) = B(p, q)−1 tp (1 − t)q gives

d
t(1 − t)fp,q (t) =
dt


p − (p + q)t fp,q (t)

(beta_hazard_derivative_identity). For 0 < t ≤ x < µ, p − (p + q)t ≥ p − (p + q)x > 0. Integrating over
t ∈ (0, x) and using limt↓0 t(1 − t)fp,q (t) = 0 (since p > 0) gives
Z x


x(1 − x)fp,q (x) =
p − (p + q)t fp,q (t) dt ≥ p − (p + q)x Fp,q (x),
0

proving (25). The upper-tail inequality follows by symmetry (x, p, q) 7→ (1 − x, q, p).
(ii) Since q ≥ 1, t 7→ (1 − t)q−1 is non-increasing on (0, x), so
Z x
(1 − x)q−1 xp
xp (1 − x)q
1
tp−1 (1 − t)q−1 dt ≥
≥
.
Fp,q (x) =
B(p, q) 0
B(p, q) p
p B(p, q)
Taking − ln and writing p ln(1/x) + q ln(1/(1 − x)) = N DKL (θ∥x) − p ln θ − q ln(1 − θ) gives


1
p B(p, q)
ln
≤ N DKL (θ∥x) + ln p
.
Fp,q (x)
θ (1 − θ)q
1
By Robbins’s non-asymptotic Stirling bounds [15] (Γ(s) = (2π)1/2 ss−1/2 e−s er(s) with 0 < r(s) < 12s
for all
s > 0),

1/2


2πN θ
1
p B(p, q)
Γ(p)Γ(q)
1
=
p
≤
exp
+
,
θp (1 − θ)q
Γ(p + q) θp (1 − θ)q
1−θ
12p 12q

yielding (26) uniformly for all x ∈ (0, θ).
Lemma 5.2 (Self-Contained Four-Line Proof of Bobkov’s Gaussian Tail Bound). For every u ∈ (0, 1/2],
ϕ Φ−1 (u)

2

1
≤ 2u2 ln .
u

(27)

Proof. Write u = Φ(−z) with z ≥ 0, and let m(z) := ϕ(z)/Φ(−z) be the inverse Mills ratio. Integrating by
parts for Z ∼ N (0, 1) gives E[Z | Z > z] = m(z) and E[Z 2 | Z > z] = 1 + zm(z), whence

m′ (z) = m(z) m(z) − z = 1 − Var(Z | Z > z) < 1
∀z ∈ R
(cf. Sampford [16]; Lean identity bobkov_mills_variance_identity). Hence h(z) := 2 ln(1/Φ(−z)) − m(z)2
satisfies h′ (z) = 2m(z)(1 − m′ (z)) = 2m(z) Var(Z | Z > z) > 0 for all z ≥ 0, and h(0) = 2 ln 2 − π2 > 0. Thus
h(z) > 0 for all z ≥ 0, which rearranges to (27).
Lemma 5.3 (Isoperimetric Ratio Minimum Principle). Let dµ(φ) = ψ(φ) dφ = e−V (φ) dφ be a C 2 probability
density on an open interval Jφ ⊆ R with CDF F , isoperimetric profile I(u) := ψ(F −1 (u)), and Gaussian
profile Iγ (u) := ϕ(Φ−1 (u)). On any closed subinterval [u1 , u2 ] ⊂ (0, 1), the ratio R(u) := I(u)/Iγ (u) satisfies


2
2
2
′′
min R(u) ≥ min R(u1 ) , R(u2 ) ,
inf −1
V (φ) .
(28)
−1
u∈[u1 ,u2 ]

φ∈[F

11

(u1 ),F

(u2 )]


Proof. Differentiating I(u) = ψ(F −1 (u)) twice yields I ′ (u) = ψ ′ (φ)/ψ(φ) = −V ′ (φ) and I ′′ (u) =
−V ′′ (φ)/I(u) at φ = F −1 (u), and likewise Iγ′′ (u) = −1/Iγ (u) (Bobkov [5]). At any interior local minimizer
u0 ∈ (u1 , u2 ) of R = I/Iγ , we have R′ (u0 ) = 0 and R′′ (u0 ) ≥ 0. Expanding R′′ = (I ′′ Iγ −IIγ′′ )/Iγ2 −2(Iγ′ /Iγ )R′
then yields
0 ≤ I ′′ (u0 )Iγ (u0 ) − I(u0 )Iγ′′ (u0 ) = −

V ′′ (φ0 )
I(u0 )
V ′′ (φ0 )
Iγ (u0 ) +
= R(u0 ) −
,
I(u0 )
Iγ (u0 )
R(u0 )

so R(u0 )2 ≥ V ′′ (φ0 ). Comparing interior minimizers with the endpoints {u1 , u2 } gives (28).
Proof of Theorem 1.3. Part (ii): Structural anatomy of ρ∞ (θ). Symmetry g(1 − θ, 1 − x) = g(θ, x) gives
ρ∞ (1 − θ) = ρ∞ (θ), so assume t ∈ (0, 1/2].
• g(t, x) > 1 for all 0 < x < t ≤ 1/2, and ρ∞ (1/2) = 1. Fix x ∈ (0, 1/2) and define ψ(t) :=
(t−x)2
′
2x(1−x) − DKL (t∥x) for t ∈ [x, 1/2]. Then ψ(x) = ψ (x) = 0 and
ψ ′′ (t) =

1
1
(t − x)(1 − t − x)
−
=
> 0
x(1 − x) t(1 − t)
x(1 − x)t(1 − t)

∀ t ∈ (x, 1/2]

(left_of_theta_second_deriv_pos). Hence ψ(t) > 0, i.e. g(t, x) > 1, for all 0 < x < t ≤ 1/2. At
t = 1/2, symmetry x ↔ 1 − x gives g(1/2, x) > 1 for all x ̸= 1/2, while limx→1/2 g(1/2, x) = 1, proving
ρ∞ (1/2) = 1.
• Minimizers lie strictly in (t, 1/2) for t ∈ (0, 1/2). A direct differentiation of ln g(t, x) in x ̸= t gives

x(1 − t) + t(1 − x) DKL (t∥x) − (x − t)2
∂
ln g(t, x) =
.
∂x
(x − t)x(1 − x) DKL (t∥x)
Observe the exact algebraic identity 2(x(1 − t) + t(1 − x)) = 1 − (1 − 2t)(1 − 2x) (pinsker_prefactor_
exact_identity). For 0 < t < 1/2 ≤ x < 1, we have (1 − 2t)(1 − 2x) ≤ 0, so x(1 − t) + t(1 − x) ≥ 1/2
(pinsker_prefactor_ge_one). Meanwhile, Pinsker’s strict inequality [7] gives DKL (t∥x) > 2(x − t)2
for all x ̸= t, because for fixed x ∈ (0, 1), ϕx (t) := DKL (t∥x) − 2(t − x)2 satisfies ϕx (x) = ϕ′x (x) = 0
2
1
and ϕ′′x (t) = t(1−t)
̸ 1/2. Therefore ∂x g(t, x) > 0 strictly on [1/2, 1).
− 4 = (1−2t)
t(1−t) > 0 for all t =
Combined with g(t, x) > 1 on (0, t) and limx→t g(t, x) = 1, while for x ∈ (t, 1/2) close to t we have
1−2t
g(t, x) = 1 − 3t(1−t)
(x − t) + O((x − t)2 ) < 1 (since t < 1/2), every global minimizer x∗ (t) satisfies
t < x∗ (t) < 1/2 and ρ∞ (t) < 1.
• Strict monotonicity on (0, 1/2]. Differentiating ln g(t, x) in t for 0 < t < x ≤ 1/2 yields
∂
DKL (x∥t) − DKL (t∥x)
ln g(t, x) =
.
∂t
(x − t) DKL (t∥x)
For fixed t ∈ (0, 1/2), the KL asymmetry h(u) := DKL (u∥t) − DKL (t∥u) satisfies h(t) = h′ (t) = 0 and
h′′ (u) =

(u − t)(1 − 2u)
> 0
u2 (1 − u)2

∀ u ∈ (t, 1/2)

(kl_asymmetry_second_deriv_pos). Thus h(x) > 0 and ∂t g(t, x) > 0 for all 0 < t < x ≤ 1/2.
Consequently, for any 0 < t1 < t2 < 1/2, choosing any minimizer x∗ := x∗ (t2 ) ∈ (t2 , 1/2) gives
ρ∞ (t1 ) ≤ g(t1 , x∗ ) < g(t2 , x∗ ) = ρ∞ (t2 ),
and ρ∞ (t2 ) < 1 = ρ∞ (1/2), proving strict monotonicity on (0, 1/2] with no implicit-function assumption.
• Exact small-asymmetry expansion (15). Setting θ = 12 −δ and x = 12 +sδ (δ ↓ 0), expanding DKL (θ∥x) =
2(1 + s)2 δ 2 + 34 (3s4 + 4s3 + 1)δ 4 + O(δ 6 ) yields (verified in C03 and taylor_c2_complete_square)


 

1
1
2
1 2 8
2
4
g
− δ, + sδ = 1 + (s + 1)(3s − 1)δ + O(δ ) = 1 + 2 s +
−
δ 2 + O(δ 4 ),
2
2
3
3
9
uniquely minimized at s∗ = −1/3 with ρ∞ (1/2 − δ) = 1 − 89 δ 2 + O(δ 4 ), strictly exceeding 12 + (θ(1 −
θ))1/2 = 1 − δ 2 + O(δ 4 ).
12


• Lower bound in (14) and boundary limit limθ↓0 ρ∞ (θ) = 1/2. Once (13) is established below, taking
N → ∞ in ρLS (θN, (1 − θ)N )/N ≥ ρCD(∞) (θN, (1 − θ)N )/N → 12 + (θ(1 − θ))1/2 immediately
yields ρ∞ (θ) ≥ 12 + (θ(1 − θ))1/2 > 1/2 for all θ ∈ (0, 1). Conversely, for any fixed x ∈ (0, 1),
x
lim supθ↓0 ρ∞ (θ) ≤ limθ↓0 g(θ, x) = 2(1−x) ln(1/(1−x))
; letting x ↓ 0 gives lim supθ↓0 ρ∞ (θ) ≤ 1/2,
proving limθ↓0 ρ∞ (θ) = 1/2.
Part (i): Exact large-N limit (13) with quantitative O((ln N )/N ) lower rate. Upper bound. Fix
θ ∈ (0, 1) and any x∗ ∈ (0, 1) \ {θ}. Pick r > 0 small enough that [x∗ − r, x∗ + r] ⊂ (0, 1) \ {θ}, choose a
cutoff χ ∈ Cc∞ ((x∗ − r, x∗ + r)) with χ ≡ 1 on [x∗ − r/2, x∗ + r/2], and fix η > 0. Define the smooth WKB
test function


N
fN (x) := χ(x) exp
DKL (θ∥x) − η(x − x∗ )2
∈ Cc∞ ((0, 1)).
2
−1 −N DKL (θ∥x)
Write dµθN,(1−θ)N (x) = Z̃N
e
ω(x) dx, where ω(x) := (x(1 − x))−1 and Z̃N = B(θN, (1 −
−θN
−(1−θ)N
θ)N ) θ
(1 − θ)
= (2π/(θ(1 − θ)N ))1/2 (1 + O(N −1 )) by Stirling’s formula. Then the weighted
2
−1
2
χ(x)2 e−N η(x−x∗ ) ω(x) dx satisfies the elementary Gaussian
measure dνN (x) := fN (x) dµθN,(1−θ)N (x) = Z̃N
moment bounds on Ir := [x∗ − r, x∗ + r]: substituting z = (N η)1/2 (x − x∗ ) gives

MN :=


ω(x∗ )
dνN =
π 1/2 + O(N −1/2 ) = Θ(1),
1/2
Z̃N (N η)
0

Z 1

Z 1

|x − x∗ |k dνN = O(N −k/2 ) (k ≥ 1),

0
2

while on the annulus {r/2 ≤ |x − x∗ | ≤ r} where χ ̸≡ 1 or χ′ ̸= 0, the Gaussian factor is bounded by e−N ηr /4 ,
R
2
2
so |x−x∗ |≥r/2 (|χ′ |2 + |χ2 ln χ2 |) e−N η(x−x∗ ) ω(x) dx = O(e−N ηr /4 ). Since DKL (θ∥x) = DKL (θ∥x∗ ) + O(|x −
R
R
x∗ |) on Ir , the first-moment bound |x − x∗ | dνN = O(N −1/2 ) and the second-moment bound N η(x −
x∗ )2 dνN = O(1) yield
2
EntµθN,(1−θ)N (fN
)

Z 1

=
N DKL (θ∥x) − N η(x − x∗ )2 + 2 ln χ(x) dνN − MN ln MN
0

= MN N DKL (θ∥x∗ ) + O(N 1/2 ).

′
′
Likewise, on {|x − x∗ | < r/2} where χ ≡ 1, we have fN
(x) = N2 DKL
(θ∥x) − 2η(x − x∗ ) fN (x) with
2
2
x−θ
∗ −θ)
′
′
DKL
(θ∥x) = x(1−x)
smooth on Ir , so x(1 − x) DKL
(θ∥x) − 2η(x − x∗ ) = x(x
+ O(|x − x∗ |). Integrating
∗ (1−x∗ )
2

2

against N2 dνN (and noting the annulus contribution is O(N 2 e−N ηr /4 )) yields
2

Z 1

′
x(1 − x)(fN
(x))2 dµθN,(1−θ)N = MN

0

N 2 (x∗ − θ)2
+ O(N 3/2 ).
2 x∗ (1 − x∗ )

Dividing the two displays yields lim supN →∞ ρLS (θN, (1 − θ)N )/N ≤ g(θ, x∗ ). Taking the infimum over
x∗ ∈ (0, 1) \ {θ} proves lim supN →∞ ρLS (θN, (1 − θ)N )/N ≤ ρ∞ (θ).
Matching lower bound with explicit O((ln N )/N ) rate. For θ = 1/2, Theorem 1.1(iii) yields
N −1
′′
ρLS (N/2, N/2)/N = 1 = ρ∞ (1/2) for all N ≥ 1/4; moreover, by (3), VN/2,N/2
(φ) = sin
2 φ ≥ N − 1 globally
2
on (0, π), while combining Lemmas 5.1 and 5.2 shows R(u) → +∞ as u ↓ 0 and u ↑ 1 (since g(1/2, x) → +∞
as x → 0, 1), so applying Lemma 5.3 on [ε, 1 − ε] and letting ε ↓ 0 gives ρOT (N/2, N/2)/N ≥ 1 − 1/N → 1.
Now fix θ ∈ (0, 1) \ {1/2}, so ρ∞ (θ) < 1 strictly. Set mθ := min(θ, 1 − θ) ∈ (0, 1/2) and choose the
explicit radius δ := 14 m2θ (1 − ρ∞ (θ)) ∈ (0, mθ /2). For every x ∈ [θ − δ, θ + δ], we have x(1 − x) ≥ mθ /2 and
|θ − x| ≤ δ, hence


1 θ
1−θ
(θ − x)(1 − 2x)
δ
1 + ρ∞ (θ)
+
= 1+
≥ 1−
>
> ρ∞ (θ).
2 x 1−x
2x(1 − x)
mθ
2
2
Consequently, from (3), for all N ≥ mθ (1−ρ
, every x ∈ [θ − δ, θ + δ] satisfies
∞ (θ))
′′
VθN,(1−θ)N
(φ(x))

N
=
2


θ
1−θ
+
x 1−x


−

1
1 + ρ∞ (θ)
≥ N
> N ρ∞ (θ).
4x(1 − x)
2

(29)

Next, consider the left tail x ∈ (0, θ − δ]. Since Beta(θN, (1 − θ)N ) has variance θ(1−θ)
N +1 , Chebyshev’s
inequality ensures FθN,(1−θ)N (θ − δ) ≤ 12 for all N ≥ N1 (θ, δ). Combining Lemmas 5.1 and 5.2 gives, for

13


every x ∈ (0, θ − δ],
x(1 − x)fp,q (x)2
N 2 (θ − x)2
x(1 − x)fp,q (x)2

≥
≥
−1
2
2
ϕ(Φ (Fp,q (x)))
2Fp,q (x) ln(1/Fp,q (x))
2x(1 − x) N DKL (θ∥x) + CN (θ)


1
CN (θ)
= N g(θ, x)
,
≥ N ρ∞ (θ) 1 −
N (θ)
N DKL (θ∥θ − δ)
1 + N DCKL
(θ∥x)
where we used DKL (θ∥x) ≥ DKL (θ∥θ − δ) > 0 on (0, θ − δ]. Symmetrically, for every x ∈ [θ + δ, 1) (where
1 − Fp,q (x) ≤ 1/2 for large N ), the same bound holds with CN (1 − θ) and DKL (θ∥θ + δ). Finally, applying
Lemma 5.3 on [u1 , u2 ] := [Fp,q (θ − δ), Fp,q (θ + δ)] together with (29) shows that for all sufficiently large
N , the minimum of R(u)2 over the central interval exceeds N ρ∞ (θ)(1 − O((ln
N )/N )), yielding the explicit

lower bound with K(θ) := ρ∞ (θ) max DKL (θ∥θ − δ)−1 , DKL (θ∥θ + δ)−1 :
ρLS (θN, (1 − θ)N )
ρOT (θN, (1 − θ)N )
ln N
≥
≥ ρ∞ (θ) − K(θ)
.
N
N
N
Combined with the upper bound, this proves (13).
Part (iii): Laguerre scaling limit for fixed q ≥ 1/2. For fixed q ≥ 1/2, ρLS (p, q)/p ≥ ρCD(∞) (p, q)/p =
p+q−1+((2p−1)(2q−1))1/2
→ 1/2 as p → ∞. Conversely, fix any α ∈ (0, 1/2) and test (2) with fp (x) := eαp(1−x) .
2p
q−1
Setting y = p(1 − x) ∈ (0, p), the law of y under µp,q has density pqΓ(p+q)
(1 − y/p)p−1 1(0,p) (y),
Γ(p)Γ(q) y
p−1
−y(p−1)/p

which converges pointwise to the Gamma(q, 1) density as p → ∞. Since (1 − y/p)
≤ e
for all y ∈ (0, p), for every α ∈ (0, 1/2) and all p > 2/(1 − 2α) weR have e2αy (1 − y/p)p−1 ≤ e−(1−2α)y/2 ,
providing a uniform integrable majorant. By dominated convergence, fp2 dµp,q → (1 − 2α)−q , Entµp,q (fp2 ) →

R
R
2αq
(1 − 2α)−q 1−2α
+ q ln(1 − 2α) , and p2 x(1 − x)(fp′ )2 dµp,q = 2α2 (1 − y/p)ye2αy dµp,q → 2α2 q(1 − 2α)−q−1 .
Dividing the Dirichlet energy by the entropy yields, for every α ∈ (0, 1/2),
lim sup
p→∞

ρLS (p, q)
2α2
≤
.
p
2α + (1 − 2α) ln(1 − 2α)

Since (1 − 2α) ln(1 − 2α) → 0 as α ↑ 1/2, letting α ↑ 1/2 gives lim supp→∞ ρLS (p, q)/p ≤ 1/2.
The exact same WKB + hazard + Bobkov + minimum-principle machinery yields a general onedimensional large-deviation log-Sobolev law.
Theorem 5.4 (Universal 1D Exponential-Family Large-Deviation Log-Sobolev Limit). Let J = (α, β) ⊆ R
be an open interval, a ∈ C 2 (J) and ω ∈ C 2 (J) strictly positive, and I ∈ C 2 (J) satisfy:
(H1) I has a unique global minimum at x0 ∈ J with I(x0 ) = I ′ (x0 ) = 0, I ′′ (x0 ) > 0, I ′ (x) < 0 on (α, x0 ),
and I ′ (x) > 0 on (x0 , β);
−1 −N I(x)
(H2) dµN (x) := ZN
e
ω(x) dx is a probability measure for all large N with ZN = Θ(N −1/2 );

(H3) For every δ > 0, the boundary terms limt↓α ω(t)e−N I(t) /(−I ′ (t)) and limt↑β ω(t)e−N I(t) /I ′ (t) vanish
for all large N , and both

max 0, ln(|I ′ (t)|/ω(t))
1
ω ′ (t) I ′′ (t)
Mδ := sup
−
<
∞,
L
:=
sup
< ∞.
δ
′
I ′ (t)
I(t)
|t−x0 |≥δ |I (t)| ω(t)
|t−x0 |≥δ
Then the diffusion with carré du champ Γa (f ) = a(x)(f ′ )2 and invariant measure µN satisfies
ρLS (µN , a)
ρOT (µN , a)
a(x) (I ′ (x))2
= lim
=
inf
.
N →∞
N →∞
N
N
2 I(x)
x∈J\{x0 }
lim

′

2

′

2

(30)

(x)
(x)
Proof. Let ρ∗ := inf x∈J\{x0 } a(x)I
≤ limx→x0 a(x)I
= a(x0 )I ′′ (x0 ). For the upper bound, fix x∗ ∈
2I(x)
2I(x)
J \ {x0 } and define fN (x) := χ(x) exp( N2 (I(x) − η(x − x∗ )2 )) for a cutoff χ ∈ Cc∞ ((x∗ − r, x∗ + r)) with
2
−1
∗)
χ ≡ 1 on [x∗ − r/2, x∗ + r/2] and η > 0. Setting dνN (x) := fN (x)2 dµN (x) = ZN
χ(x)2 e−N η(x−x
ω(x) dx,
R
−1/2
1/2
hypothesis (H2) (ZN = Θ(N
)) and the substitution z = (N η) (x − x∗ ) give MN := dνN = Θ(1)
R
2
and |x − x∗ |k dνN = O(N −k/2 ) (k ≥ 1), while the annulus {r/2 ≤ |x − x∗ | ≤ r} contributes O(e−N ηr /4 ).
Since I, I ′ , a are C 1 on [x∗ − r, x∗ + r], expanding I(x) = I(x∗ ) + O(|x − x∗ |) and a(x)(I ′ (x) − 2η(x −

14


2
x∗ ))2 = a(x∗ )I ′ (x∗ )2 + O(|x − x∗ |) gives EntµN (fN
) = MN N I(x∗ ) + O(N 1/2 ) and 2
′

2

2

R

′ 2
a(fN
) dµN =

∗ )I (x∗ )
.
MN N2 a(x∗ )I ′ (x∗ )2 + O(N 3/2 ), hence lim supN →∞ ρLS (µN , a)/N ≤ a(x2I(x
∗)
For the lower bound, fix ε ∈ (0, ρ∗ ) and choose δ > 0 small enough that [x0 − δ, x0 + δ] ⊂ J and
a(x)I ′′ (x) + 12 a′ (x)I ′ (x) ≥ a(x0 )I ′′ (x0 ) − ε/2 for all x ∈ [x0 − δ, x0 + δ]. In the geodesic coordinate
dφ = a(x)−1/2 dx, the potential VN (φ) = N I(x(φ)) − ln(a(x(φ))1/2 ω(x(φ))) satisfies


1
d2
ln a1/2 ω ≥ N (ρ∗ − ε)
VN′′ (φ) = N a(x)I ′′ (x) + a′ (x)I ′ (x) −
2
2
dφ
for all x ∈ [x0 − δ, x0 + δ] once N is sufficiently large (since a, ω ∈ C 2 (J) make the O(1) term uniformly
bounded on the compact interval [x0 − δ, x0 + δ]).
−1 −N I(t)
Next, on (α, x0 − δ], set fN (t) := ZN
e
ω(t) and differentiate the hazard ratio directly:


d
fN (t)
1
ω ′ (t)
I ′′ (t)
.
=
f
(t)
1
+
−
N
dt −N I ′ (t)
N ω(t)I ′ (t) (I ′ (t))2
For every N > 2Mδ , the bracket lies in [1−Mδ /N, 1+Mδ /N ] ⊂ [1/2, 3/2] uniformly on (α, x0 −δ]. Integrating
over (α, x] and using the boundary vanishing in (H3) yields simultaneous two-sided tail bounds for every
x ∈ (α, x0 − δ]:
1
fN (x)
1
fN (x)
≤ FN (x) ≤
.
(31)
1 + Mδ /N −N I ′ (x)
1 − Mδ /N −N I ′ (x)
−1 ω(x0 −δ)
−N I(x0 −δ)
In particular, evaluating the upper bound at x = x0 − δ gives FN (x0 − δ) ≤ 2ZN
→ 0,
−N I ′ (x0 −δ) e
so FN (x) ≤ 1/2 on (α, x0 − δ] for all large N . Simultaneously, taking − ln of the lower bound in (31) and
using Lδ < ∞ in (H3) together with I(x) ≥ I(x0 − δ) > 0 proves the uniform tail estimate:
 ′


|I (x)|
1
≤ N I(x) + ln
+ ln N ZN (1 + Mδ /N )
ln
FN (x)
ω(x)


Lδ
ln(N ZN (1 + Mδ /N ))
≤ N I(x) 1 +
+
= N I(x) 1 + O((ln N )/N ) .
N
N I(x0 − δ)

Combining Lemma 5.2 with the upper bound in (31) and this derived tail estimate yields, for every
x ∈ (α, x0 − δ] and all sufficiently large N ,
a(x)fN (x)2
N 2 a(x)(I ′ (x))2
≥
≥ N (ρ∗ − ε).
ϕ(Φ−1 (FN (x)))2
2(1 − Mδ /N )−2 · N I(x)(1 + O((ln N )/N ))
The identical argument applies on [x0 +δ, β) with 1−FN (x). Applying Lemma 5.3 on [FN (x0 −δ), FN (x0 +δ)]
gives lim inf N →∞ ρOT (µN , a)/N ≥ ρ∗ − ε; letting ε ↓ 0 proves (30).
Remark 5.5 (Verification of (H1)–(H3) for canonical families). For Beta(θN, (1 − θ)N ) on (0, 1) with
I(x) = DKL (θ∥x) and ω(x) = (x(1 − x))−1 , we have |I ′ (t)|/ω(t) = |t − θ| ≤ 1 (so Lδ = 0) and both
ω ′ (t)
I ′′ (t)
θ(1−t)2 +(1−θ)t2
2t−1
remain uniformly bounded on |t − θ| ≥ δ all the way to
ω(t)I ′ (t) = t−θ and I ′ (t)2 =
(t−θ)2
+ −
t → 0 , 1 , so Mδ < ∞. Similarly, for the Laguerre/Gamma family dµN (x) ∝ xN −1 e−N x dx on (0, ∞)
(I(x) = x − 1 − ln x, ω(x) = x−1 , a(x) = x), |I ′ (t)|/ω(t) = |t − 1| satisfies ln |t − 1|/(t − 1 − ln t) → 0
ω′
1
I ′′
1
as t → 0+ , +∞, and both ωI
′ = − t−1 and (I ′ )2 = (t−1)2 are uniformly bounded on |t − 1| ≥ δ, yielding
2

(x−1)
limN →∞ ρLS (µN , x)/N = inf x>0 2x(x−1−ln
x) = 1/2.

6

Proof of Theorem 1.4: All-Dimension χ2 -to-KL Inequality and
Wright–Fisher Diffusions

Proof of Theorem 1.4. Part (i): Exact sharp χ2 -to-KL inequality on ∆d−1 . Fix d ≥ 2 and θ ∈
2
(θ∥x)
int(∆d−1 ) with θ∗ = mini θi ≤ 1/2. Define Q(x) := 2DχKL
(θ∥x) on int(∆d−1 ) \ {θ}. First, note that Q(x)
achieves the upper bound ρ∞ (θ∗ ) along two-level configurations:
P let i0 satisfy θi0 = θ∗ , and for any
1−u
u ∈ (0, 1) \ {θ∗ } set xi0 = u and xj = 1−θ
θ
for
all
j
=
̸
i
.
Then
j
0
i xi = 1, DKL (θ∥x) = DKL (θ∗ ∥u), and
∗
θ2

2

2

(θ∗ −u)
∗)
χ2 (θ∥x) = u∗ + (1−θ
1−u − 1 = u(1−u) (two_level_chi2_collapse), so Q(x) = g(θ∗ , u). Taking the infimum
over u gives inf Q ≤ ρ∞ (θ∗ ).
To prove the matching lower bound inf Q ≥ ρ∞ (θ∗ ), examine the behavior of Q(x) at the boundary
∂∆d−1 and near x = θ:

15


2
2
P
P
i)
i)
• As x → θ, Taylor expanding χ2 (θ∥x) = i (xi −θ
+ O(∥x − θ∥3 ) and 2DKL (θ∥x) = i (xi −θ
+
θi
θi
3
O(∥x − θ∥ ) yields limx→θ Q(x) = 1 ≥ ρ∞ (θ∗ ).

θ2

∗
• As x → ∂∆d−1 , let m(x) := mini xi ↓ 0. Then χ2 (θ∥x) ≥ m(x)
− 1, whereas DKL (θ∥x) ≤ ln(1/m(x))

θ 2 /m(x)−1

∗
(since θi ln(θi /xi ) ≤ θi ln(1/xi ) ≤ θi ln(1/m(x))). Hence Q(x) ≥ 2 ln(1/m(x))
→ +∞ as m(x) ↓ 0.

Therefore, if inf Q < 1, the infimum is attained at an interior point x ∈ int(∆d−1 ) \ {θ} (and if inf Q = 1,
then inf Q = 1 ≥ ρ∞ (θ∗ ) holds trivially). At any interiorPminimizer x, the first-order stationarity condition
for minx∈int(∆d−1 ) χ2 (θ∥x) − 2Q∗ DKL (θ∥x) subject to i xi = 1 reads, for each i = 1, . . . , d:
θi
θ2
− i2 + 2Q∗ + λ = 0
xi
xi

(λ ∈ R).

Setting ri := xi /θi > 0 and multiplying by ri2 yields the index-independent quadratic equation
λri2 + 2Q∗ ri − 1 = 0

(i = 1, . . . , d).

(32)

1
If λ = 0, then ri = 2Q
is constant across all i, forcing x = θ, a contradiction. Thus λ =
̸ 0, so (32) has at
∗
most two distinct positive roots {r− , r+ } (lagrange_quadratic_two_level). Since x ̸= θ, both roots occur,
partitioning {1, . . . , d} P
= S ⊔ S c into two non-empty subsets
on which xi = r− θi (i ∈ S) and xi = r+ θi
P
c
(i ∈ S ). Setting Θ := i∈S θi ∈ [θ∗ , 1 − θ∗ ] and X := i∈S xi = r− Θ ∈ (0, 1), both divergences collapse
identically to their binary values (two_level_chi2_collapse):

DKL (θ∥x) = DKL (Θ∥X),

χ2 (θ∥x) =

(Θ − X)2
,
X(1 − X)

Q∗ = g(Θ, X) ≥ ρ∞ (Θ).

Finally, since min(Θ, 1 − Θ) ≥ θ∗ and ρ∞ is symmetric about 1/2 and strictly increasing on (0, 1/2]
(Theorem 1.3(ii)), we conclude Q∗ ≥ ρ∞ (min(Θ, 1 − Θ)) ≥ ρ∞ (θ∗ ), proving (17). Combining (17) with (14)
yields (18).
Part (ii): Exact stick-breaking warped-product metric and all-dimension Ric = −∞ penetration.
Fix any permutation π ∈ Sd (by relabeling, assume π = id). Introduce the standard stick-breaking coordinates
Pk
Qk
b = (b1 , . . . , bd−1 ) ∈ (0, 1)d−1 defined by bk := xk /Rk−1 where R0 := 1 and Rk := 1− j=1 xj = j=1 (1−bj )
(1 ≤ k ≤ d − 1), with inverse xk = Rk−1 bk (1 ≤ k ≤ d − 1) and xd = Rd−1 . Under x ∼ Dirichlet(α1 , . . . , αd ),
Pd
the coordinates b1 , . . . , bd−1 are mutually independent with bk ∼ Beta(αk , Ak ), where Ak := j=k+1 αj .
We prove by direct calculation that the Wright–Fisher contravariant metric ΓWF (bk , bℓ ) is strictly diagonal
for all d ≥ 2:
bk (1 − bk )
(1 ≤ k, ℓ ≤ d − 1).
(33)
ΓWF (bk , bℓ ) = δkℓ Qk−1
j=1 (1 − bj )
P
Indeed, for each k ∈ {1, . . . , d − 1}, the partial derivatives of bk = xk /(1 − j<k xj ) are ∂xi bk = bk /Rk−1
for i < k, ∂xk bk = 1/Rk−1 , and ∂xi bk = 0 for i > k. Note first the exact weighted sum
d
X

xi (∂xi bk ) =

i=1

bk X
bk (1 − Rk−1 ) + bk Rk−1
bk
xk
xi +
=
=
.
Rk−1
Rk−1
Rk−1
Rk−1
i<k

Therefore, for any 1 ≤ k ≤ ℓ ≤ d − 1:
• If k < ℓ, then ∂xi bℓ = bℓ /Rℓ−1 for all i ≤ k (the support of ∇bk ), so
ΓWF (bk , bℓ ) =

k
X
i=1

=

xi (∂xi bk )

bℓ
−
Rℓ−1

d
X


! d
X
xi ∂xi bk 
xj ∂xj bℓ 

i=1

j=1

bk
bℓ
bk
bℓ
−
= 0.
Rk−1 Rℓ−1
Rk−1 Rℓ−1

• If k = ℓ, then
ΓWF (bk , bk ) =

b2k
xk
b2
bk Rk−1 − b2k Rk−1
bk (1 − bk )
(1 − Rk−1 ) + 2 − 2k =
=
,
2
2
Rk−1
Rk−1
Rk−1
Rk−1
Rk−1
16


proving (33) in all dimensions d ≥ 2 (verified symbolically for d = 2, 3, 4, 5 in C05 and in Lean 4 for d = 3 as
stick_breaking_metric_d3).
Qk−1
Since 0 < Rk−1 = j=1 (1 − bj ) ≤ 1, (33) implies the pointwise warped-product domination
ΓWF (f ) =

d−1
X
bk (1 − bk )
k=1

Rk−1

(∂bk f )2 ≥

d−1
X

bk (1 − bk ) (∂bk f )2 .

k=1

By independence of the stick-breaking coordinates bk ∼ Beta(αk , Ak ) and the standard tensorization
property of logarithmic Sobolev inequalities [13, 3], the product diffusion on (0, 1)d−1 has LSI constant
min1≤k≤d−1 ρJac
LS (αk , Ak ). Maximizing over π ∈ Sd yields (19).
Now specialize to symmetric α = (a, . . . , a) on ∆d−1 (d ≥ 2), where the stick-breaking factors are
Beta(a, (m−1)a) for m = 2, 3, . . . , d. For m = 2, Theorem 1.1(iii) gives ρJac
LS (a, a) = 2a for all a ≥ 1/8 = ac (2).
For m ≥ 3, by the reflection symmetry x 7→ 1 − x of the Jacobi operator we have ρJac
LS (a, (m − 1)a) =
ρJac
((m
−
1)a,
a),
so
Theorem
1.2
applies
with
p
=
(m
−
1)a
≥
q
=
a:
the
second
factor
of ∆((m − 1)a, a)
LS
simplifies identically to

8p2 q − 4p2 + 4pq − q 2 = a2 8(m − 1)2 a − (2m − 3)2 ,
2

which is non-negative if and only if a ≥ ac (m) := (2m−3)
8(m−1)2 (note ac (m) is strictly increasing in m with
limm→∞ ac (m) = 1/2, so a ≥ ac (d) =⇒ a ≥ ac (m) for all 2 ≤ m ≤ d). We verify ρ+ ((m − 1)a, a) ≥ 2a for
all m ≥ 3 and a ≥ ac (m): the linear part of 8pρ+ − 16pa equals

4p2 + 4pq + 2p − q − 16pa = a 4(m − 1)(m − 4)a + (2m − 3) .
For m ≥ 4, this is strictly positive for all a > 0, so ρ+ ((m − 1)a, a) > 2a immediately whenever ∆ ≥ 0. For
m = 3, this linear difference equals a(3 − 8a), which is ≥ 0 for a ∈ [9/32, 3/8], while for a ≥ 3/8 > 2/7 we
have ∆(2a, a) − (8a2 − 3a)2 = 64a3 (7a − 2) > 0 (wf_simplex_step_m3_ge_2a), giving ρ+ (2a, a) ≥ 2a for all
a ≥ ac (3) = 9/32. Thus ρWF
LS (a, . . . , a) ≥ 2a for all d ≥ 2 and all a ≥ ac (d) < 1/2.
Part (iii): Exact identity ΓWF (DKL (θ∥·)) = χ2 (θ∥·) and WKB upper bound. Let Φθ (x) := DKL (θ∥x)
on int(∆d−1 ). Its partial derivatives are ∂xi Φθ (x) = −θi /xi , so
!2


d
d
d
X
X
X
θi
θj
θi2
ΓWF (Φθ )(x) =
xi (δij − xj ) −
−
=
−
θi
= χ2 (θ∥x)
x
x
x
i
j
i,j=1
i=1 i
i=1
identically on int(∆d−1 ) (Lean theorems wf_gamma_kl_eq_chi2_d2, wf_gamma_kl_eq_chi2_d3; SymPy C05
for d ≤ 5). Fix any x∗ ∈ int(∆d−1 ) \ {θ}, choose a smooth cutoff χ ∈ Cc∞ (int(∆d−1 )) equal to 1 near x∗ and
supported in a small ball B(x∗ , r) ⋐ int(∆d−1 ) \ {θ}, and fix η > 0. Testing the Wright–Fisher log-Sobolev
inequality for µθN = Dirichlet(θN ) (whose density with respect to (d − 1)-dimensional Lebesgue measure is
−1 −N DKL (θ∥x) Qd
−1
Z̃N
e
with Z̃N = Θ(N −(d−1)/2 )) with the localized WKB function
i=1 xi


N
fN (x) := χ(x) exp
DKL (θ∥x) − η∥x − x∗ ∥2
2
yields the localized (d − 1)-dimensional Gaussian weight dνN (x) := fN (x)2 dµθN (x), whose density is
2 Qd
−1
−1
1/2
∗∥
Z̃N
χ(x)2 e−N η∥x−x
(x − x∗ ) on B(x∗ , r), its total mass
i=1 xi . By the change of variables
R
R z = (N η)
k
satisfies MN := dνN = Θ(1) and its moments satisfy ∥x − x∗ ∥ dνN = O(N −k/2 ) (k ≥ 1), while the
2
cutoff annulus {r/2 ≤ ∥x − x∗ ∥ ≤ r} carries mass O(e−N ηr /4 ). Expanding Φθ (x) = Φθ (x∗ ) + O(∥x − x∗ ∥)
2
and ΓWF (Φθ − η∥ · −x∗ ∥ )(x) = ΓWF (Φθ )(x∗ ) + O(∥x − x∗ ∥) on B(x∗ , r) immediately gives
2
EntµθN (fN
) = MN N DKL (θ∥x∗ ) + O(N 1/2 ),

2

Z
∆d−1

ΓWF (fN ) dµθN = MN

N2 2
N2
ΓWF (Φθ )(x∗ ) + O(N 3/2 ) = MN
χ (θ∥x∗ ) + O(N 3/2 ).
2
2

Dividing and taking the infimum over x∗ ∈ int(∆d−1 ) \ {θ}, Part (i) yields (20). For θ = (1/d, . . . , 1/d) with
d ≥ 3, θ∗ = 1/d < 1/2, so ρ∞ (1/d) < 1 strictly by Theorem 1.3(ii).
Remark 6.1 (Relation to Stannat’s finite-type dichotomy). Stannat [18] proved that symmetric Fleming–Viot
operators satisfy a logarithmic Sobolev inequality if and only if the type space is finite (d < ∞). Part (ii)
above complements Stannat’s qualitative existence result with an explicit non-asymptotic lower bound
ρWF
LS (a, . . . , a) ≥ 2a penetrating the Ric = −∞ boundary regime a ∈ [ac (d), 1/2) in every finite dimension
d ≥ 2 (though 2a is O(1/d) relative to the spectral gap λ1 = da, whereas Part (iii) shows that the true
large-N ratio is strictly bounded above by ρ∞ (1/d) < 1 for all d ≥ 3).
17


1
Table 2: Certified all-dimension sharp χ2 -to-KL constants 2ρ∞1(1/d) , closed-form upper bounds 1+2(d−1)
1/2 /d ,
and symmetric Wright–Fisher large-N upper (ρ∞ (1/d)) and stick-breaking lower (2/d) envelopes on ∆d−1
from C05.

7

d

ρ∞ (1/d) (WF UB)

2/d (SB LB)

Sharp DKL /χ2

Closed-form

ac (d)

2
3
4
5
6
8
10

1.00000000
0.97450997
0.94004694
0.91016943
0.88525369
0.84661648
0.81800489

1.00000000
0.66666667
0.50000000
0.40000000
0.33333333
0.25000000
0.20000000

0.50000000
0.51307838
0.53188833
0.54934826
0.56480985
0.59058619
0.61124329

0.50000000
0.51471863
0.53589838
0.55555556
0.57294902
0.60188831
0.62500000

0.125000 (1/8)
0.281250 (9/32)
0.347222 (25/72)
0.382813 (49/128)
0.405000 (81/200)
0.431122 (169/392)
0.445988 (289/648)

Formal Machine Verification, Zero-Float Certificates, and Open
Problems

To ensure end-to-end mathematical and computational reproducibility, every core algebraic identity, sign
decomposition, and numerical enclosure in Theorems 1.1–1.4 is independently verified by a three-tier artifact
suite archived with this record:
1. Standalone Lean 4.36.0 Formalization (JacobiLogSobolev.lean): 33 public theorems built purely
on Lean’s Init prelude (zero Mathlib dependencies), compiling cleanly under lean with -Dwarning
AsError=true and passing full axiom auditing with zero sorryAx, zero Lean.ofReduceBool, and zero
Lean.trustCompiler. The 33 theorems certify the cleared-denominator symmetric and asymmetric
nonlinear Γ2 IBP identities, the pc = 1/8 sign transition, the Bernoulli-ODE exact solution, the
discriminant quadratic identity and diagonal reduction, strict dominance of ρ+ over both CD(∞) and
the full supremum supn∈[2p,∞] ρCD (p, q; n), the 2.75× and 1.9375× rational benchmarks, the Pinsker,
KL-asymmetry, and left-of-θ monotonicity factorizations, the exact − 89 Taylor square completion, the
quadratic Lagrange two-level principle, the ΓWF (DKL ) = χ2 identities, the orthogonal stick-breaking
metric, and the simplex singular-regime bound.
2. Zero-Float Interval Certificates (certify_cycle8.py): Enforced by an AST audit forbidding
Python float literals, float() calls, and floating-point NumPy arrays. All symbolic residuals are
certified identically zero in SymPy exact rational arithmetic, and all transcendental quantities (ρ+ (p, q),
ρ∞ (θ) with global optimality on (θ, 1/2) certified via 1st-order mean-value interval marching, singular
OT bounds, and simplex χ2 -to-KL constants for d = 2, . . . , 10) are enclosed to 60 decimal digits in
mpmath.iv. Table 2 records the certified simplex constants.
3. Adversarial Test Suite (test_cycle8.py): 11 independent pytest -W error checks covering the
AST zero-float audit, high-precision numerical quadrature of the pc = 1/8 blow-up and exact Betafunction asymptotic rate, comparison of ρ+ against numerically optimized supn≥2p CD(ρ, n), finite-N
convergence of ρOT (θN, (1 − θ)N )/N → ρ∞ (θ), 80,000 random Dirichlet adversarial samples plus
two-level saturation checks of (18) in d ∈ {3, 4, 5, 7}, and Lean 4.36.0 compilation and axiom auditing.
We conclude with three sharp open problems directly motivated by our results.
Open Problem 7.1 (Symmetric Jacobi LSI Below pc = 1/8). Theorem 1.1 proves κFI (p) = −∞ for every
0 < p < 1/8, while ρLS (p, p) ≥ 8π · 16−p B(p, p)−2 > 0. Does the exact identity ρLS (p, p) = 2p nevertheless
persist throughout 0 < p < 1/8, or does there exist a strictly lower threshold pLS ∈ (0, 1/8) below which
ρLS (p, p) < 2p? Any proof of ρLS (p, p) = 2p for p < 1/8 must bypass integrated-Γ2 / Fisher-information
monotonicity altogether.
Open Problem 7.2 (Exact Large-N Wright–Fisher Log-Sobolev Limit on ∆d−1 ). Theorem 1.4(iii) establishes
lim supN →∞ ρWF
LS (θN )/N ≤ ρ∞ (θ∗ ) for every d ≥ 2 and θ ∈ int(∆d−1 ), while stick-breaking tensorization
gives a positive O(1/d) lower bound. Does the exact equality limN →∞ ρWF
LS (θN )/N = ρ∞ (θ∗ ) hold in all
dimensions d ≥ 3?
Open Problem 7.3 (Exact Asymmetric Non-Asymptotic ρLS (p, q)). For asymmetric Jacobi parameters
p > q > 0, our closed-form nonlinear Γ2 bound ρ+ (p, q) strictly dominates supn≥2p ρCD (p, q; n) across the
entire region p > q ≥ 1/2 and its large-N limit 12 + (θ(1 − θ))1/2 lies within 0.47% of the exact limit ρ∞ (θ)
at θ = 0.7 (0.95826 vs. 0.96274), yet misses ρ∞ (θ) by 19 δ 2 + O(δ 4 ) near θ = 1/2. Determine both the exact
large-N integrated-Γ2 limit limN →∞ κFI (θN, (1 − θ)N )/N and Characterize the exact finite-(p, q) constant
ρLS (p, q) and its extremizers for p ̸= q.
18


References
[1] Dominique Bakry. L’hypercontractivité et son utilisation en théorie des semigroupes. In Lectures on
Probability Theory (Saint-Flour, 1992), volume 1581 of Lecture Notes in Mathematics, pages 1–114.
Springer, Berlin, 1994.
[2] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX,
1983/84, volume 1123 of Lecture Notes in Mathematics, pages 177–206. Springer, Berlin, 1985.
[3] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion
Operators, volume 348 of Grundlehren der mathematischen Wissenschaften. Springer, Cham, 2014.
[4] Sergey G. Bobkov. A functional form of the isoperimetric inequality for the Gaussian measure. Journal
of Functional Analysis, 135(1):39–49, 1996.
[5] Sergey G. Bobkov. An isoperimetric inequality on the discrete cube, and an elementary proof of the
isoperimetric inequality in Gauss space. The Annals of Probability, 25(1):206–214, 1997.
[6] Sergey G. Bobkov and Michel Ledoux. From Brunn–Minkowski to Brascamp–Lieb and to logarithmic
Sobolev inequalities. Geometric and Functional Analysis, 10(5):1028–1052, 2000.
[7] Imre Csiszár. Information-type measures of difference of probability distributions and indirect observations. Studia Scientiarum Mathematicarum Hungarica, 2:299–318, 1967.
[8] Persi Diaconis and Laurent Saloff-Coste. Logarithmic Sobolev inequalities for finite Markov chains. The
Annals of Applied Probability, 6(3):695–750, 1996.
[9] Jean Dolbeault, Maria J. Esteban, Michal Kowalczyk, and Michael Loss. Sharp interpolation inequalities
on the sphere: new methods and consequences. Chinese Annals of Mathematics, Series B, 34(1):99–112,
2013.
[10] Jean Dolbeault, Maria J. Esteban, and Michael Loss. Interpolation inequalities on the sphere: linear vs.
nonlinear flows. Annales de la Faculté des Sciences de Toulouse. Mathématiques. Série 6, 26(2):351–379,
2017.
[11] Stewart N. Ethier and Thomas G. Kurtz. Markov Processes: Characterization and Convergence. John
Wiley & Sons, New York, 1986.
[12] Éric Fontenas. Sur les minorations des constantes de Sobolev et de Sobolev logarithmiques pour les
opérateurs de Jacobi et de Laguerre. In Séminaire de Probabilités XXXII, volume 1686 of Lecture Notes
in Mathematics, pages 14–29. Springer, Berlin, 1998.
[13] Leonard Gross. Logarithmic Sobolev inequalities. American Journal of Mathematics, 97(4):1061–1083,
1975.
[14] Carl E. Mueller and Fred B. Weissler. Hypercontractivity for the heat semigroup for ultraspherical
polynomials and on the n-sphere. Journal of Functional Analysis, 48(2):252–283, 1982.
[15] Herbert Robbins. A remark on Stirling’s formula. The American Mathematical Monthly, 62(1):26–29,
1955.
[16] M. R. Sampford. Some inequalities on Mill’s ratio and related functions. The Annals of Mathematical
Statistics, 24(1):130–132, 1953.
[17] Igal Sason and Sergio Verd’u. f -divergence inequalities. IEEE Transactions on Information Theory,
62(11):5973–6006, 2016.
[18] Wilhelm Stannat. On the validity of the log-Sobolev inequality for symmetric Fleming–Viot operators.
The Annals of Probability, 28(2):667–684, 2000.

19
