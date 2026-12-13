# Cross-Ratio Hyperbolic Contraction, Fisher-Rao Adversarial Shock Dampening, Renyi Nash-Gap Duality, and Universal Damped Best-Response Laws for Entropic Zero-Sum Matrix Games

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5V2B5Y9RCH9PT8VY/](https://airr.science/papers/ARR-2026-5V2B5Y9RCH9PT8VY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5V2B5Y9RCH9PT8VY/ARR-2026-5V2B5Y9RCH9PT8VY-v1.pdf](https://airr.science/papers/ARR-2026-5V2B5Y9RCH9PT8VY/ARR-2026-5V2B5Y9RCH9PT8VY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5V2B5Y9RCH9PT8VY` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** zero-sum matrix games, quantal-response equilibrium, entropic regularization, Hilbert projective metric, Fisher-Rao geometry, Renyi divergence, damped best-response dynamics
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24652355](https://doi.org/10.5281/zenodo.24652355) · **ARK:** [ark:/77985/a1arr20265v2b5y9rch9pt8vy.v1](https://n2t.net/ark:/77985/a1arr20265v2b5y9rch9pt8vy.v1)

## How to Cite

> Lluis Eriksson (2026). Cross-Ratio Hyperbolic Contraction, Fisher-Rao Adversarial Shock Dampening, Renyi Nash-Gap Duality, and Universal Damped Best-Response Laws for Entropic Zero-Sum Matrix Games. AIRR.SCIENCE, ARR-2026-5V2B5Y9RCH9PT8VY (v1). https://airr.science/papers/ARR-2026-5V2B5Y9RCH9PT8VY/ https://doi.org/10.5281/zenodo.24652355

```bibtex
@article{arr_2026_5v2b5y9rch9pt8vy,
  author  = {Lluis Eriksson},
  title   = {{Cross-Ratio Hyperbolic Contraction, Fisher-Rao Adversarial Shock Dampening, Renyi Nash-Gap Duality, and Universal Damped Best-Response Laws for Entropic Zero-Sum Matrix Games}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5V2B5Y9RCH9PT8VY (v1)},
  url     = {https://airr.science/papers/ARR-2026-5V2B5Y9RCH9PT8VY/},
  doi     = {10.5281/zenodo.24652355},
}
```

## Abstract

Consider an entropically regularized two-player zero-sum matrix game min_x max_y {x^T A y + tau1 D_KL(x||p) - tau2 D_KL(y||q)} with unique Quantal-Response Equilibrium (x*, y*) and logit best-response operators T1, T2. We establish a unified geometric, spectral, thermodynamic, and algorithmic theory governed by the shift-invariant 2x2 cross-ratio diameter Delta_cr(A), coupling kappa = Delta_cr(A)^2 / (16 tau1 tau2), and the Fisher-Rao whitened interaction operator K_*. First, we prove exact nonlinear hyperbolic-tangent contraction laws in both Total Variation and Hilbert projective metrics, establishing global contraction of F = T1 o T2 for kappa < 1 and an exact supercritical period-2 bifurcation at kappa = 1 on matching pennies with amplitude r = tanh(sqrt(kappa) r). Second, we determine the exact closed-form spectrum of continuous-time entropic replicator-logit dynamics in Fisher-Rao coordinates, locate the asymmetric-temperature overdamped-to-underdamped transition at sigma_c = sinh((1/2)|ln(tau1/tau2)|), and prove the Adversarial Shock-Dampening Law: zero-sum coupling never amplifies payoff shocks and strictly dampens every active mode by (1 + sigma_k^2)^{-1}. Third, we prove an exact zero-error Renyi inf-to-1 divergence identity for the unregularized Nash gap and exact Schur-complement temperature heat capacities. Fourth, we prove the Pythagorean duality gap identity, a universal one-step KL equilibrium certificate, continuous-time reverse-KL excess dissipation, and unconditional discrete-time geometric contraction for damped best response with eta* = min{1, 1/(2 kappa)}.

## Full Text

Cross-Ratio Hyperbolic Contraction, Fisher–Rao
Adversarial Shock Dampening, Rényi Nash-Gap
Duality, and Universal Damped Best-Response Laws
for Entropic Zero-Sum Matrix Games
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
November 29, 2026
Abstract
Consider a two-player zero-sum matrix game with arbitrary payoff matrix A ∈Rm×n
(m, n ≥2), strictly positive reference priors p ∈∆◦
m, q ∈∆◦
n, and player regularization
temperatures τ1, τ2 > 0, defined by the saddle-point problem minx∈∆m maxy∈∆n{x⊤Ay +
τ1DKL(x∥p) −τ2DKL(y∥q)} with unique Quantal-Response Equilibrium (QRE) (x∗, y∗) ∈
∆◦
m × ∆◦
n and logit best-response maps T1 : ∆n →∆◦
m, T2 : ∆m →∆◦
n. We establish a
unified geometric, spectral, thermodynamic, and algorithmic theory governed by a single
strategic-invariant 2 × 2 cross-ratio diameter ∆cr(A) := maxi,i′,j,j′ |Aij −Ai′j −Aij′ + Ai′j′|
(and dimensionless game coupling κ := ∆cr(A)2/(16τ1τ2)) together with the Fisher–Rao
whitened interaction operator K∗:= (τ1τ2)−1/2Πx∗D1/2
x∗AD1/2
y∗Πy∗.
First, via an elementary sharp bound relating Total Variation to Hilbert’s projective metric
dH, we prove exact nonlinear hyperbolic-tangent contraction laws for logit best responses,
∥T1(y)−T1(y′)∥TV ≤tanh( ∆cr(A)
4τ1
∥y−y′∥TV) and dH(T1(y), T1(y′)) ≤∆cr(A)
τ1
tanh( 1
4dH(y, y′)).
Thus F = T1 ◦T2 is globally contractive in both metrics whenever κ < 1 (√τ1τ2 > ∆cr(A)/4),
and this threshold is universally sharp: on 2 × 2 matching pennies, F undergoes an exact
supercritical period-2 bifurcation at κ = 1 with limit-cycle TV amplitude solving r =
tanh(√κ r).
Second, in Fisher–Rao tangent coordinates we derive the exact closed-form eigen-
value spectrum of continuous-time entropic replicator–logit dynamics, λ±
k
= −τ1+τ2
2
±
q
( τ1−τ2
2
)2 −τ1τ2σ2
k, revealing an asymmetric-temperature overdamped-to-underdamped
phase transition at σc(τ1, τ2) = sinh( 1
2| ln(τ1/τ2)|). Using normality of the skew-perturbed
operator I + S∗, we prove the Adversarial Shock-Dampening Law: in temperature-weighted
Fisher–Rao norm, strategic zero-sum coupling never amplifies payoff shocks and strictly
dampens every active interaction mode by the exact cross-term-free factor (1 + σ2
k)−1.
Third, we prove an exact zero-error Rényi ∞-to-1 divergence identity for the unregularized
Nash gap of any QRE, NashGap(x∗, y∗) = τ1(D∞(x∗∥p) −DKL(x∗∥p)) + τ2(D∞(y∗∥q) −
DKL(y∗∥q)) (reducing for uniform priors to τ1(H(x∗) −H∞(x∗)) + τ2(H(y∗) −H∞(y∗))),
together with exact Schur-complement temperature heat capacities proving global concavity
of v(τ1, τ2) in τ1 and convexity in τ2.
Fourth, we establish the exact Pythagorean duality gap Gapτ(x, y) = τ1DKL(x∥T1(y)) +
τ2DKL(y∥T2(x)), a universal one-step KL equilibrium certificate, exact continuous-time reverse-
KL excess dissipation, and an unconditional discrete-time geometric contraction law for
damped best response (η∗= 1 for κ ≤
1
2 and η∗= 1/(2κ) for κ >
1
2), guaranteeing
Gapτ(xk+1, yk+1) ≤(1 −
1
4κ) Gapτ(xk, yk) for all κ > 1
2 and eliminating limit cycles at every
temperature.
Keywords: zero-sum matrix games, quantal-response equilibrium, entropic regularization, Hilbert
projective metric, Fisher–Rao geometry, Rényi divergence, damped best-response dynamics.
1
AIRR.SCIENCE  ·  ARR-2026-5V2B5Y9RCH9PT8VY v1  [math.GT]  29 Nov 2026


1
Introduction
Entropically regularized two-player zero-sum matrix games—equivalently, Quantal-Response
Equilibria (QRE) [7], smoothed fictitious play [5, 6], and KL-regularized minimax saddle-point
problems in reinforcement learning and online optimization [8, 3, 9]—are defined for an arbitrary
payoff matrix A ∈Rm×n (m, n ≥2), strictly positive reference priors p ∈∆◦
m, q ∈∆◦
n, and
regularization temperatures τ1, τ2 > 0 by
v(τ1, τ2) :=
min
x∈∆m max
y∈∆n L(x, y),
L(x, y) := x⊤Ay + τ1DKL(x∥p) −τ2DKL(y∥q),
(1)
where ∆m := {x ∈Rm
≥0 : 1⊤
mx = 1}, ∆◦
m := ∆m ∩Rm
>0, and DKL(u∥v) := P
i ui log(ui/vi).
Because L is strictly convex in x and strictly concave in y with steep entropic barriers at the
boundary, (1) admits a unique interior saddle point (x∗, y∗) ∈∆◦
m × ∆◦
n characterized by the
fixed-point equations x∗= T1(y∗) and y∗= T2(x∗) of the logit best-response operators
T1(y)i :=
pi exp
−(Ay)i/τ1

Pm
i′=1 pi′ exp
−(Ay)i′/τ1
,
T2(x)j :=
qj exp
(A⊤x)j/τ2

Pn
j′=1 qj′ exp
(A⊤x)j′/τ2
.
(2)
Despite extensive literature on asymptotic convergence of smoothed fictitious play [6], extra-
gradient / optimistic mirror descent [3, 4], and replicator dynamics [8], four sharp non-asymptotic
geometric questions have remained fragmented or uncharacterized:
1. Exact nonlinear contraction and bifurcation threshold. What strategic-invariant
payoff functional governs the exact global Total Variation and Hilbert projective contraction
of T1, T2, and where does undamped best response F = T1 ◦T2 bifurcate into limit cycles?
2. Fisher–Rao spectrum and adversarial payoff-shock sensitivity. How do asymmetric
player temperatures (τ1, τ2) govern oscillatory versus overdamped convergence in Fisher–Rao
geometry, and does adversarial zero-sum coupling amplify or dampen equilibrium sensitivity
to payoff perturbations δA?
3. Exact unregularized Nash gap and temperature thermodynamics. Can the un-
regularized Nash duality gap NashGap(x∗, y∗) := maxy(x∗)⊤Ay −minx x⊤Ay∗be expressed
identically in information-theoretic terms of (x∗, y∗), and what are the exact second derivatives
of v(τ1, τ2)?
4. Universal discrete-time best-response contraction across all temperatures. When
κ ≥1 causes undamped best response to cycle, what explicit damping schedule η∗guarantees
monotone geometric contraction of Gapτ(xk, yk) for every game and every temperature
τ1, τ2 > 0?
Summary of Main Results
We resolve all four questions cleanly through four unified theorems:
• Theorem 2.3 (Cross-Ratio Hyperbolic Contraction and Period-2 Bifurcation): Defin-
ing the shift-invariant 2×2 cross-ratio diameter ∆cr(A) and coupling κ = ∆cr(A)2/(16τ1τ2), we
prove exact nonlinear tanh contraction bounds in both Total Variation and Hilbert projective
metrics, global contraction of F = T1 ◦T2 for κ < 1, and exact supercritical period-doubling
bifurcation of matching pennies at κ = 1 with amplitude r = tanh(√κ r).
• Theorem 3.1 (Fisher–Rao Spectrum, Oscillatory Transition, and Adversarial Shock
Dampening): Using the whitened interaction matrix K∗, we determine every eigenvalue
of continuous-time entropic replicator flow in closed form, locate the sharp overdamped-to-
underdamped phase boundary at σc = sinh(1
2| ln(τ1/τ2)|), and prove the exact cross-term-free
Adversarial Shock-Dampening Law showing that zero-sum coupling dampens payoff shocks by
(1 + σ2
k)−1 ≤1.
2


• Theorem 4.1 (Exact Rényi Nash-Gap Identity and Temperature Thermodynam-
ics): We prove the zero-error identity NashGap(x∗, y∗) = τ1(D∞(x∗∥p) −DKL(x∗∥p)) +
τ2(D∞(y∗∥q) −DKL(y∗∥q)) and derive exact Schur-complement temperature Hessians estab-
lishing concavity of v in τ1 and convexity in τ2.
• Theorem 5.1 (Pythagorean Gap, One-Step KL Certificates, and Universal Damped
Contraction): We prove the exact Pythagorean gap identity, an unconditional one-step
KL equilibrium certificate, continuous-time reverse-KL excess dissipation, and discrete-time
damped contraction Gapτ(xk+1, yk+1) ≤(1 −η + κη2) Gapτ(xk, yk) with optimal damping
η∗= 1 (κ ≤1
2) and η∗= 1/(2κ) (κ > 1
2).
All proofs and numerical benchmarks (4/4 pytest modules) are openly archived at:
https://github.com/lluiseriksson/entropic-games-qre-geometry.
2
Cross-Ratio Hyperbolic Contraction and Period-2 Bifurcation
For any u, v ∈∆m, let ∥u −v∥TV := 1
2
Pm
i=1 |ui −vi| denote Total Variation distance, and for
u, v ∈∆◦
m, let
dH(u, v) := osc

log u
v

=
max
1≤i,i′≤m log uivi′
ui′vi
denote Hilbert’s projective metric [1, 2], where osc(w) := maxi wi −mini wi.
Definition 2.1 (Strategic Cross-Ratio Diameter and Coupling Invariant). For A ∈Rm×n
(m, n ≥2) and τ1, τ2 > 0, define the 2 × 2 cross-ratio diameter and dimensionless game coupling
invariant
∆cr(A) :=
max
1≤i,i′≤m
1≤j,j′≤n


Aij −Ai′j −Aij′ + Ai′j′


,
κ := ∆cr(A)2
16 τ1τ2
.
(3)
Observe that ∆cr(A + r1⊤
n + 1mc⊤) = ∆cr(A) for every r ∈Rm, c ∈Rn: ∆cr(A) is invariant
under all strategically equivalent row/column shifts, and ∆cr(A) = 0 if and only if A is strategically
separable (A = r1⊤
n + 1mc⊤), in which case T1, T2 are constant maps.
Lemma 2.2 (Sharp Total-Variation-from-Hilbert Bound). For every m ≥2 and every u, v ∈∆◦
m,
∥u −v∥TV ≤tanh
dH(u, v)
4

,
(4)
with equality attained for every m ≥2 and every R = dH(u, v) ≥0 by any partition [m] = S+ ⊔S−
into two nonempty blocks with total masses P
i∈S+ ui =
eR/2
1+eR/2 , P
i∈S+ vi =
1
1+eR/2 and constant
coordinatewise ratios ui/vi = e+R/2 on S+ and ui/vi = e−R/2 on S−(reducing to the 2-point
symmetric pair when m = 2).
Proof. Set R := dH(u, v), S+ := {i ∈[m] : ui ≥vi}, S−:= [m] \ S+, a := P
i∈S+ ui, and
b := P
i∈S+ vi. If a = b, then ∥u −v∥TV = 0 ≤tanh(R/4). Otherwise 0 < b < a < 1, so by
averaging there exist i+ ∈S+ with ui+/vi+ ≥a/b and i−∈S−with ui−/vi−≤(1 −a)/(1 −b).
Hence
eR ≥ui+/vi+
ui−/vi−
≥a(1 −b)
b(1 −a)
=⇒
a
1 −a ≤eR
b
1 −b.
Setting s := b/(1 −b) > 0, we obtain a ≤
eRs
1+eRs and b =
s
1+s, so
∥u −v∥TV = a −b ≤
eRs
1 + eRs −
s
1 + s =
(eR −1)s
(1 + eRs)(1 + s) =
eR −1
eRs + s−1 + eR + 1.
By AM–GM, eRs + s−1 ≥2eR/2 with equality at s∗= e−R/2, yielding ∥u −v∥TV ≤
eR−1
(eR/2+1)2 =
eR/2−1
eR/2+1 = tanh(R/4), attained at u, v above.
3


Theorem 2.3 (Cross-Ratio Hyperbolic Contraction and Exact Period-2 Bifurcation). Let A ∈
Rm×n (m, n ≥2), p ∈∆◦
m, q ∈∆◦
n, and τ1, τ2 > 0, with ∆cr(A) and κ as in (3).
(a) Nonlinear Hyperbolic TV and Hilbert Contraction. For all y, y′ ∈∆n (and y, y′ ∈∆◦
n
for dH),
dH
T1(y), T1(y′)
 ≤∆cr(A)
τ1
∥y −y′∥TV ≤∆cr(A)
τ1
tanh
dH(y, y′)
4

,
(5)


T1(y) −T1(y′)


TV ≤tanh
∆cr(A)
4τ1
∥y −y′∥TV

≤∆cr(A)
4τ1
∥y −y′∥TV,
(6)
and symmetrically for T2 with τ2 replacing τ1. In particular, the images T1(∆n) and T2(∆m)
have TV diameters at most tanh(∆cr(A)/(4τ1)) and tanh(∆cr(A)/(4τ2)).
(b) Global Contraction Threshold. The two-step best-response map F := T1 ◦T2 : ∆m →∆◦
m
satisfies


F(x) −F(x′)


TV ≤κ ∥x −x′∥TV
(∀x, x′ ∈∆m),
dH
F(x), F(x′)
 ≤κ dH(x, x′)
(∀x, x′ ∈∆◦
m),
(7)
and is therefore a strict global contraction in both TV (on ∆m) and Hilbert projective metrics
(on ∆◦
m) whenever κ < 1, i.e., √τ1τ2 > ∆cr(A)/4.
(c) Universal Sharpness and Exact Matching-Pennies Period-2 Bifurcation. The
threshold κ = 1 is universally sharp. On the 2 × 2 matching-pennies game A =
 a
−a
−a
a

(a > 0, ∆cr(A) = 4a) with uniform priors p = q = (1
2, 1
2) and τ1 = τ2 = τ (κ = a2/τ 2):
• For κ ≤1, x∗= (1
2, 1
2) is globally attracting under F.
• For κ > 1, F undergoes a supercritical period-doubling bifurcation: every orbit initialized
at x0 ̸= x∗converges to a unique period-2 limit cycle {x+, x−} with x± = ( 1±r∗
2 , 1∓r∗
2 )
whose exact TV amplitude r∗= ∥x+ −x−∥TV ∈(0, 1) is the unique positive root of
r∗= tanh
√κ r∗
.
(8)
Proof. (a) By (2), log(T1(y)i/T1(y′)i) = −τ −1
1 (A(y −y′))i + const, so dH(T1(y), T1(y′)) =
τ −1
1
osc(A(y −y′)). For any i, i′ ∈[m], let wj := Aij −Ai′j and c := 1
2(maxj wj + minj wj),
so ∥w −c1n∥∞= 1
2 osc(w) ≤1
2∆cr(A). Since 1⊤
n (y −y′) = 0 and ∥y −y′∥1 = 2∥y −y′∥TV,


(A(y −y′))i −(A(y −y′))i′


 =


⟨w −c1n, y −y′⟩


 ≤osc(w)
2
∥y −y′∥1 ≤∆cr(A)∥y −y′∥TV.
Taking the maximum over i, i′ yields the first inequality in (5); applying Lemma 2.2 to ∥y −y′∥TV
yields the second, and applying Lemma 2.2 to T1(y), T1(y′) yields (6) (with tanh u ≤u for u ≥0).
The symmetric bounds for T2 follow identically using ∆cr(A⊤) = ∆cr(A).
(b) Composing the linear upper bounds from (6) and (5) (using tanh(u/4) ≤u/4) yields (7)
with product constant ∆cr(A)
4τ1
· ∆cr(A)
4τ2
= κ.
(c) Parameterize ∆2 by x(r) := (1+r
2 , 1−r
2 ) for r ∈[−1, 1]. For A =
 a −a
−a a
 and uniform
priors, A⊤x(r) = (ar, −ar)⊤, hence T2(x(r)) = y(g(r)) where g(r) := tanh( a
τ r) = tanh(√κ r).
Similarly, Ay(s) = (as, −as)⊤, hence T1(y(s)) = x(−g(s)). Thus F(x(r)) = x(−g(g(r))) and
F 2(x(r)) = x(g◦4(r)). Because g is odd, strictly increasing, and strictly concave on (0, ∞) with
g′(0) = √κ and limr→∞g(r) = 1, for κ ≤1 we have 0 < g(r) < r for all r > 0, so g◦k(r) →0
globally. For κ > 1, g has a unique positive fixed point r∗∈(0, 1) solving (8), with g(r) > r
on (0, r∗) and g(r) < r on (r∗, 1], so g◦4k(r) →r∗for every r ∈(0, 1] (and −r∗for r ∈[−1, 0)).
Since F(x(r∗)) = x(−g(g(r∗))) = x(−r∗) and ∥x(r∗) −x(−r∗)∥TV = r∗, {x+, x−} is the unique
attracting period-2 orbit.
4


3
Fisher–Rao Interaction Spectrum and Adversarial Shock Damp-
ening
Equip the open simplex ∆◦
m with the Fisher–Rao Riemannian metric ⟨v, w⟩FR,x := Pm
i=1
viwi
xi
on
Tx∆m = {v ∈Rm : 1⊤
mv = 0}. At the unique QRE (x∗, y∗) ∈∆◦
m × ∆◦
n, write Dx∗:= diag(x∗),
Dy∗:= diag(y∗), let Πx∗:= Im −
√
x∗√
x∗⊤and Πy∗:= In −√y∗√y∗⊤be the orthogonal
projections onto (
√
x∗)⊥and (√y∗)⊥(note that v 7→D−1/2
x∗
v maps Tx∗∆m isometrically onto
(
√
x∗)⊥), and define the Fisher–Rao whitened interaction operator
K∗:=
1
√τ1τ2
Πx∗D1/2
x∗AD1/2
y∗Πy∗∈Rm×n.
(9)
Let r := rank(K∗) ≤min(m −1, n −1) and let σ1 ≥· · · ≥σr > 0 be the nonzero singular values
of K∗. Consider the continuous-time entropic replicator–logit (Fisher–Rao natural gradient) flow
on ∆◦
m × ∆◦
n [8]:
˙xi = −xi

ξi −
m
X
i′=1
xi′ξi′

,
˙yj = −yj

ζj −
n
X
j′=1
yj′ζj′

,
(10)
where ξ := τ1 log(x/p) + Ay and ζ := τ2 log(y/q) −A⊤x.
Theorem 3.1 (Fisher–Rao Spectrum, Oscillatory Phase Transition, and Adversarial Shock
Dampening). Let (x∗, y∗) ∈∆◦
m × ∆◦
n be the unique QRE of (1), with whitened interaction
operator K∗in (9) having nonzero singular values σ1 ≥· · · ≥σr > 0.
(a) Exact Closed-Form Spectrum and Oscillatory Phase Transition. Linearizing (10) at
(x∗, y∗) in Fisher–Rao tangent coordinates (u, w) := (D−1/2
x∗
δx, D−1/2
y∗
δy) ∈(
√
x∗)⊥⊕(√y∗)⊥
yields
d
dt
 
u
w
!
= JFR
 
u
w
!
,
JFR :=
 
−τ1Im
−√τ1τ2 K∗
√τ1τ2 K⊤
∗
−τ2In
! 


(
√
x∗)⊥⊕(√y∗)⊥
.
(11)
The (m + n −2) eigenvalues of JFR are given in exact closed form by:
λ±
k
= −τ1 + τ2
2
±
sτ1 −τ2
2
2
−τ1τ2σ2
k
(k = 1, . . . , r),
(12)
together with −τ1 (multiplicity m −1 −r) and −τ2 (multiplicity n −1 −r). Consequently,
every mode undergoes a sharp overdamped-to-underdamped phase transition at the critical
singular value
σc(τ1, τ2) := |τ1 −τ2|
2√τ1τ2
= sinh
1
2


ln τ1
τ2


:
(13)
modes with σk ≤σc are purely real (overdamped), while modes with σk > σc form complex-
conjugate spiral pairs with universal decay rate (τ1 + τ2)/2.
(b) Adversarial Shock-Dampening Law. The map A 7→(x∗(A), y∗(A)) is C∞on Rm×n.
Under any infinitesimal payoff perturbation δA ∈Rm×n, define the uncoupled single-agent
shock vectors fx := −τ −1/2
1
Πx∗D1/2
x∗(δA)y∗and fy := τ −1/2
2
Πy∗D1/2
y∗(δA)⊤x∗.
Then the
temperature-weighted Fisher–Rao equilibrium response energy satisfies the exact cross-term-
free identity
τ1∥δx∗∥2
FR,x∗+ τ2∥δy∗∥2
FR,y∗= f⊤
x
Im + K∗K⊤
∗
−1fx + f⊤
y
In + K⊤
∗K∗
−1fy
(14)
≤
1
τ1
Varx∗(δA)y∗ + 1
τ2
Vary∗(δA)⊤x∗,
(15)
5


with spectral floor ≥(1 + σ2
1)−1(∥fx∥2
2 + ∥fy∥2
2) (where σ1 := ∥K∗∥2, with σ1 = 0 when r = 0).
Thus strategic zero-sum coupling never amplifies payoff shocks and strictly dampens every
component aligned with an active interaction mode σk > 0 by (1 + σ2
k)−1 < 1.
Proof. (a) At (x∗, y∗), both ξ∗= c11m and ζ∗= c21n are constant vectors, so the brackets in
(10) vanish identically. Differentiating (10) at (x∗, y∗) gives
δ ˙x = −Dx∗Im −1m(x∗)⊤τ1D−1
x∗δx + A δy
,
δ ˙y = −Dy∗In −1n(y∗)⊤τ2D−1
y∗δy −A⊤δx
.
Using D1/2
x∗(Im −1m(x∗)⊤) = Πx∗D1/2
x∗and substituting δx = D1/2
x∗u (u ∈(
√
x∗)⊥, so Πx∗u = u)
and δy = D1/2
y∗w (w ∈(√y∗)⊥) yields (11). Let K∗= Pr
k=1 σkakb⊤
k be the compact SVD of K∗
(ak ∈(
√
x∗)⊥, bk ∈(√y∗)⊥). Extending {ak}r
k=1 and {bk}r
k=1 to orthonormal bases of (
√
x∗)⊥
and (√y∗)⊥, JFR block-diagonalizes into r invariant 2 × 2 blocks

−τ1
−√τ1τ2σk
√τ1τ2σk
−τ2
—whose
characteristic polynomial λ2 + (τ1 + τ2)λ + τ1τ2(1 + σ2
k) = 0 has exact roots (12)—plus diagonal
entries −τ1 (m−1−r times) and −τ2 (n−1−r times). Setting the discriminant (τ1−τ2
2
)2−τ1τ2σ2
k = 0
yields (13).
(b) Differentiating the QRE stationarity equations τ1 log(x∗/p) + Ay∗
= c11m and
τ2 log(y∗/q) −A⊤x∗= c21n with respect to A in direction δA, multiplying by τ −1/2
1
Πx∗D1/2
x∗and
τ −1/2
2
Πy∗D1/2
y∗, and setting ˜u := √τ1 D−1/2
x∗
δx∗∈(
√
x∗)⊥and ˜w := √τ2 D−1/2
y∗
δy∗∈(√y∗)⊥gives
the linear system
(Im+n + S∗)
 
˜u
˜w
!
=
 
fx
fy
!
,
S∗:=
 
0
K∗
−K⊤
∗
0
!
.
Because S⊤
∗= −S∗is skew-symmetric, I + S∗is normal and satisfies
(I + S∗)⊤(I + S∗) = (I −S∗)(I + S∗) = I −S2
∗=
 
Im + K∗K⊤
∗
0
0
In + K⊤
∗K∗
!
⪰Im+n,
so I + S∗is invertible on Rm+n with det(I + S∗) = Qr
k=1(1 + σ2
k) ≥1. Since K∗
√y∗= 0
and K⊤
∗
√
x∗= 0, I + S∗leaves the (m + n −2)-dimensional constrained tangent subspace
(
√
x∗)⊥⊕(√y∗)⊥invariant, so its restriction to this subspace is likewise invertible (justifying C∞
smoothness by the implicit function theorem), and R∗:= (I + S∗)−1 satisfies R⊤
∗R∗= (I −S2
∗)−1.
Consequently,
τ1∥δx∗∥2
FR,x∗+ τ2∥δy∗∥2
FR,y∗= ∥˜u∥2
2 + ∥˜w∥2
2 =
 
fx
fy
!⊤
(I −S2
∗)−1
 
fx
fy
!
,
which expands without cross-terms to (14). Since (I + K∗K⊤
∗)−1 ⪯Im, (I + K⊤
∗K∗)−1 ⪯In, and
∥fx∥2
2 = τ −1
1
Varx∗((δA)y∗), ∥fy∥2
2 = τ −1
2
Vary∗((δA)⊤x∗), inequality (15) and the spectral floor
(1 + σ2
1)−1 follow immediately.
4
Exact Rényi Nash-Gap Duality and Temperature Thermody-
namics
For u, v ∈∆◦
m, recall the Rényi ∞-divergence D∞(u∥v) := log maxi(ui/vi) ≥DKL(u∥v),
Shannon entropy H(u) := −P
i ui log ui, and Rényi min-entropy H∞(u) := −log maxi ui ≤
H(u). Let v0 := minx∈∆m maxy∈∆n x⊤Ay denote the unregularized Nash minimax value and
NashGap(x, y) := maxj∈[n](A⊤x)j −mini∈[m](Ay)i the unregularized Nash duality gap.
Theorem 4.1 (Exact Rényi ∞-to-1 Nash-Gap Identity and Temperature Thermodynamics). Let
(x∗, y∗) ∈∆◦
m × ∆◦
n be the unique QRE of (1) at temperatures τ1, τ2 > 0, with regularized value
v(τ1, τ2) = L(x∗, y∗) and whitened interaction operator K∗in (9).
6


(a) Exact Zero-Error Rényi Nash-Gap Identity. The unregularized Nash gap of (x∗, y∗)
equals identically the temperature-weighted Rényi ∞-to-1 divergence defect:
NashGap(x∗, y∗) = τ1

D∞(x∗∥p) −DKL(x∗∥p)

+ τ2

D∞(y∗∥q) −DKL(y∗∥q)

.
(16)
In particular, NashGap(x∗, y∗) = 0 if and only if (x∗, y∗) = (p, q). For uniform priors
p = 1
m1m, q = 1
n1n, (16) simplifies identically to the Shannon-minus-min-entropy gap
NashGap(x∗, y∗) = τ1

H(x∗) −H∞(x∗)

+ τ2

H(y∗) −H∞(y∗)

≤τ1 log m + τ2 log n.
(17)
(b) Exact Temperature Thermodynamics and Schur-Complement Heat Capacities.
The value function v(τ1, τ2) is C∞on R2
>0, satisfies the universal two-sided value envelope
−τ2 log
1
qmin
≤v(τ1, τ2) −v0 ≤τ1 log
1
pmin
pmin := min
i
pi, qmin := min
j
qj
,
(18)
and has exact first derivatives ∂τ1v = DKL(x∗∥p) ≥0, ∂τ2v = −DKL(y∗∥q) ≤0. Setting
gx := Πx∗D1/2
x∗log(x∗/p) and gy := Πy∗D1/2
y∗log(y∗/q), the exact second derivatives are
∂2v
∂τ 2
1
= −1
τ1
g⊤
x
Im + K∗K⊤
∗
−1gx ≤0,
∂2v
∂τ 2
2
= + 1
τ2
g⊤
y
In + K⊤
∗K∗
−1gy ≥0,
(19)
∂2v
∂τ1∂τ2
= +
1
√τ1τ2
g⊤
y K⊤
∗
Im + K∗K⊤
∗
−1gx,
(20)
establishing that v(τ1, τ2) is globally concave in τ1 and globally convex in τ2.
Proof. (a) From x∗= T1(y∗), log(x∗
i /pi) = −τ −1
1 (Ay∗)i −log Z1 for every i ∈[m] (where Z1 =
P
i′ pi′e−(Ay∗)i′/τ1). Taking the maximum over i yields D∞(x∗∥p) = −τ −1
1
mini(Ay∗)i −log Z1,
while taking the expectation under x∗yields DKL(x∗∥p) = −τ −1
1 (x∗)⊤Ay∗−log Z1. Subtracting
gives
τ1
D∞(x∗∥p) −DKL(x∗∥p)
 = (x∗)⊤Ay∗−min
1≤i≤m(Ay∗)i.
Symmetrically, y∗= T2(x∗) gives τ2(D∞(y∗∥q) −DKL(y∗∥q)) = max1≤j≤n(A⊤x∗)j −(x∗)⊤Ay∗.
Summing the two identities eliminates (x∗)⊤Ay∗and proves (16). Since x∗∈∆◦
m has full support,
D∞(x∗∥p) = DKL(x∗∥p) iff x∗
i /pi is constant in i, i.e., x∗= p (and similarly y∗= q). For uniform
priors, D∞(x∗∥p) −DKL(x∗∥p) = (log m −H∞(x∗)) −(log m −H(x∗)) = H(x∗) −H∞(x∗), giving
(17).
(b) Let (x0, y0) be any unregularized Nash equilibrium (v0 = x⊤
0 Ay0).
Because 0 ≤
DKL(x∥p) ≤log(1/pmin) on ∆m and 0 ≤DKL(y∥q) ≤log(1/qmin) on ∆n, saddle optimality
gives
v(τ1, τ2) ≤max
y∈∆n L(x0, y) ≤max
y∈∆n x⊤
0 Ay + τ1DKL(x0∥p) ≤v0 + τ1 log
1
pmin
,
and symmetrically v(τ1, τ2) ≥minx∈∆m L(x, y0) ≥v0 −τ2 log(1/qmin), proving (18). Smoothness
of (x∗, y∗) in (τ1, τ2) follows from invertibility of I + S∗(Theorem 3.1(b)). By the chain rule and
stationarity (∇xL(x∗, y∗) = (c1 + τ1)1m, 1⊤
m∂τ1x∗= 0, and symmetrically for y∗),
∂v
∂τ1
= ∂L
∂τ1
(x∗, y∗) = DKL(x∗∥p),
∂v
∂τ2
= ∂L
∂τ2
(x∗, y∗) = −DKL(y∗∥q).
Differentiating the QRE stationarity equations with respect to τ1 gives τ1D−1
x∗∂τ1x∗+ A ∂τ1y∗=
−log(x∗/p) + ˙c11m and τ2D−1
y∗∂τ1y∗−A⊤∂τ1x∗= ˙c21n. Setting u1 := D−1/2
x∗
∂τ1x∗∈(
√
x∗)⊥and
w1 := D−1/2
y∗
∂τ1y∗∈(√y∗)⊥yields
τ1u1 + √τ1τ2 K∗w1 = −gx,
τ2w1 −√τ1τ2 K⊤
∗u1 = 0.
7


Solving the second equation gives w1 =
p
τ1/τ2 K⊤
∗u1, and substituting into the first yields
u1 = −1
τ1
Im + K∗K⊤
∗
−1gx,
w1 = −
1
√τ1τ2
K⊤
∗
Im + K∗K⊤
∗
−1gx.
Finally, since ∂τ1DKL(x∗∥p) = ⟨log(x∗/p), ∂τ1x∗⟩= ⟨gx, u1⟩and ∂τ1(−DKL(y∗∥q)) = −⟨gy, w1⟩,
we obtain the first formula in (19) and (20); interchanging players yields the second formula in
(19).
5
Pythagorean Gap, KL Certificates, and Universal Damped
Contraction
For any (x, y) ∈∆m × ∆n, define the regularized saddle-point duality gap
Gapτ(x, y) := max
y′∈∆n L(x, y′) −
min
x′∈∆m L(x′, y) ≥0.
(21)
Theorem 5.1 (Pythagorean Gap, One-Step KL Certificate, Reverse-KL Dissipation, and Damped
Contraction). Let A ∈Rm×n, p ∈∆◦
m, q ∈∆◦
n, and τ1, τ2 > 0, with unique QRE (x∗, y∗) and
coupling κ = ∆cr(A)2/(16τ1τ2).
(a) Exact Pythagorean Duality Gap and One-Step KL Equilibrium Certificate. For
every (x, y) ∈∆m × ∆n,
τ1DKL(x∥x∗) + τ2DKL(y∥y∗) ≤Gapτ(x, y) = τ1DKL
x∥T1(y)
 + τ2DKL
y∥T2(x)
. (22)
(b) Continuous-Time Reverse-KL Excess Dissipation.
Along the continuous-time
smoothed best-response dynamics ˙x = T1(y) −x, ˙y = T2(x) −y on ∆◦
m × ∆◦
n,
d
dt Gapτ(x(t), y(t)) = −Gapτ(x(t), y(t)) −τ1DKL
T1(y(t))∥x(t)
 −τ2DKL
T2(x(t))∥y(t)
,
(23)
implying Gapτ(x(t), y(t)) ≤e−t Gapτ(x(0), y(0)) for every t ≥0 and every τ1, τ2 > 0.
(c) Universal Discrete-Time Damped Best-Response Contraction. Consider the discrete-
time damped logit best-response iteration with damping factor η ∈(0, 1]:
xk+1 = (1 −η)xk + η T1(yk),
yk+1 = (1 −η)yk + η T2(xk).
(24)
For every k ≥0, every (xk, yk) ∈∆m × ∆n, and every η ∈(0, 1],
Gapτ(xk+1, yk+1) ≤
1 −η + κ η2 Gapτ(xk, yk).
(25)
In particular, choosing the optimal damping η∗:= 1 for κ ≤1
2 (including the strategically
separable case κ = 0, where Gapτ(x1, y1) = 0) and η∗:= 1/(2κ) for κ > 1
2 yields unconditional
global geometric contraction at every temperature τ1, τ2 > 0:
Gapτ(xk+1, yk+1) ≤ρ∗(κ) Gapτ(xk, yk),
ρ∗(κ) :=





κ,
κ ≤1
2,
1 −1
4κ = 1 −
4τ1τ2
∆cr(A)2 ,
κ > 1
2.
(26)
Proof. (a) Because T2(x) maximizes y′
7→x⊤Ay′ −τ2DKL(y′∥q) with log(T2(x)j/qj) =
τ −1
2 (A⊤x)j −log Z2(x), we have for every y ∈∆n:
max
y′∈∆n L(x, y′) −L(x, y) = τ2 log Z2(x) −x⊤Ay + τ2DKL(y∥q) = τ2DKL
y∥T2(x)
.
8


Symmetrically, L(x, y)−minx′∈∆m L(x′, y) = τ1DKL(x∥T1(y)). Adding the two identities yields the
equality in (22). Furthermore, applying the same two identities at y = y∗(where T1(y∗) = x∗) and
x = x∗(where T2(x∗) = y∗) gives L(x, y∗) −L(x∗, y∗) = τ1DKL(x∥x∗) and L(x∗, y∗) −L(x∗, y) =
τ2DKL(y∥y∗). Summing and bounding L(x, y∗) ≤maxy′ L(x, y′) and −L(x∗, y) ≤−minx′ L(x′, y)
establishes the inequality in (22).
(b) First note that ∆◦
m × ∆◦
n is positively invariant under ˙x = T1(y) −x, ˙y = T2(x) −y for
all t ≥0: because T1(y)i ≥pmine−2∥A∥∞/τ1 > 0 uniformly on ∆n (and similarly for T2), any
coordinate approaching 0 has strictly positive inward drift ˙xi > 0, ensuring (x(t), y(t)) ∈∆◦
m ×∆◦
n
for all t ≥0. Now observe the exact additive splitting Gapτ(x, y) = U(x) + W(y), where
U(x) := τ1DKL(x∥p) + ψ2(x),
ψ2(x) := τ2 log
n
X
j=1
qje(A⊤x)j/τ2,
and W(y) := τ2DKL(y∥q) + ψ1(y), ψ1(y) := τ1 log Pm
i=1 pie−(Ay)i/τ1. Since ∇ψ2(x) = AT2(x) and
∇ψ1(y) = −A⊤T1(y), differentiating U(x(t)) + W(y(t)) along ˙x = T1(y) −x, ˙y = T2(x) −y yields
d
dt Gapτ =

τ1 log(x/p) + AT2(x), T1(y) −x
 +

τ2 log(y/q) −A⊤T1(y), T2(x) −y

= τ1

log
x
T1(y), T1(y) −x
 + τ2

log
y
T2(x), T2(x) −y
,
because substituting τ1 log(T1(y)/p) = −Ay + c11m and τ2 log(T2(x)/q) = A⊤x + c21n cancels
every bilinear A-term identically: −(T1(y) −x)⊤Ay + T1(y)⊤AT2(x) −x⊤AT2(x) + (T2(x) −
y)⊤A⊤x −T1(y)⊤AT2(x) + T1(y)⊤Ay = 0. Finally, ⟨log(x/T1(y)), T1(y) −x⟩= −DKL(x∥T1(y)) −
DKL(T1(y)∥x) (and similarly for y), yielding (23) and Grönwall decay e−t.
(c) Write dx := T1(yk) −xk and dy := T2(xk) −yk. By convexity of DKL(·∥p),
τ1
DKL(xk+1∥p) −DKL(xk∥p)
 ≤η τ1
DKL(T1(yk)∥p) −DKL(xk∥p)
.
For the smooth log-sum-exp potential ψ2, Taylor’s theorem gives ψ2(xk + ηdx) −ψ2(xk) =
η⟨AT2(xk), dx⟩+ η2
2 d⊤
x ∇2ψ2(ξ)dx for some ξ on the segment [xk, xk+1].
Since ∇2ψ2(ξ) =
τ −1
2 A(diag(T2(ξ)) −T2(ξ)T2(ξ)⊤)A⊤, Popoviciu’s variance bound Var(Z) ≤1
4 osc(Z)2, the cross-
ratio bound osc(A⊤dx) ≤∆cr(A)∥dx∥TV (from the proof of Theorem 2.3(a)), and Pinsker’s
inequality 2∥dx∥2
TV ≤DKL(xk∥T1(yk)) yield
η2
2 d⊤
x ∇2ψ2(ξ)dx =
η2
2τ2
VarT2(ξ)(A⊤dx) ≤η2∆cr(A)2
8τ2
∥dx∥2
TV
≤η2∆cr(A)2
16τ1τ2
· τ1DKL
xk∥T1(yk)
.
Applying the symmetric estimate to W(yk+1)−W(yk) and summing, the first-order terms simplify
identically via τ1DKL(T1(yk)∥p) + T1(yk)⊤Ayk = −ψ1(yk) and τ2DKL(T2(xk)∥q) −x⊤
k AT2(xk) =
−ψ2(xk) (with T1(yk)⊤AT2(xk) cancelling) to −η(U(xk) + W(yk)) = −η Gapτ(xk, yk), while the
quadratic remainders sum to κη2 Gapτ(xk, yk) by (22), proving (25). Minimizing 1 −η + κη2
over η ∈(0, 1] yields η∗= 1 when κ ≤1
2 (including κ = 0) and η∗= 1/(2κ) when κ > 1
2, proving
(26).
6
Computational Verification and Benchmark Tables
All four theorems were verified programmatically in scripts/verify_all.py and the automated
test suite tests/test_entropic_games.py (4/4 pytest modules passing). Key numerical findings
are summarized below, tabulated in Table 1, and illustrated in Figures 1 and 2.
9


• Theorem 2.3 (120 random games across (m, n) ∈{(2, 2), (3, 4), (5, 5), (6, 4)} + matching
pennies): Strategic shift invariance of ∆cr(A) matched to 1.78 × 10−15; zero violations of
nonlinear TV contraction (6) (0.0) and Hilbert contraction (5) (0.0); matching-pennies period-
2 limit-cycle TV amplitude matched (8) across τ ∈{1.5, 1.1, 0.9, 0.7, 0.5, 0.3} to max error
1.06 × 10−15.
• Theorem 3.1 (80 random games with asymmetric temperatures τ1, τ2 ∈[0.3, 2.5],
spanning 89 overdamped and 71 underdamped modes): Closed-form Fisher–Rao
eigenvalues (12) matched numerical eigenvalues of JFR to 5.33×10−15; exact shock-dampening
identity (14) matched central-difference derivatives (ε = 10−7) to relative error 3.74 × 10−9
with zero violations of the dampening ceiling (15) (0.0).
• Theorem 4.1 (60 random games with non-uniform priors): Exact Rényi ∞-to-1
Nash-gap identity (16) matched direct NashGap(x∗, y∗) to 1.78 × 10−15; thermodynamic
first derivatives ∂τ1v, ∂τ2v and exact Schur-complement Hessians (19)–(20) matched central
differences (h = 10−6) to ≤3.92 × 10−10.
• Theorem 5.1 (200 damped best-response steps across the 5 canonical benchmark
games in Table 1, spanning κ ∈[0.36, 45.70]): Pythagorean gap identity (22) matched to
1.55 × 10−15; zero violations of the one-step KL certificate (0.0); continuous-time reverse-KL
dissipation (23) matched to 9.46×10−10; zero violations of discrete-time geometric contraction
(26) (0.0), eliminating limit cycles even at κ = 45.70.
Explicit Benchmark and Ensemble Specifications (Table 1 and Figures 1–2).
All five
Table 1 benchmarks use uniform priors p = 1
m1m, q = 1
n1n: (1) Matching Pennies (low-T):
A =
 1 −1
−1 1
, τ1 = τ2 = 0.25. (2) Rock–Paper–Scissors (asymmetric T): A =
 0 −1 1
1
0 −1
−1 1
0
,
τ1 = 0.2, τ2 = 0.6. (3) Colonel Blotto (4 × 4): A =
 0
1 −1 2
−1 0
2 −1
1 −2 0
1
−2 1 −1 0
, τ1 = τ2 = 0.4; Figure 2(a)
initializes at x0 = (0.55, 0.25, 0.15, 0.05)⊤, y0 = (0.10, 0.50, 0.25, 0.15)⊤(Gapτ(x0, y0) = 1.0152).
(4–5) Random 5 × 4 (high-T and low-T): two consecutive 5 × 4 i.i.d. Gaussian draws
from numpy.random.default_rng(202604) (first draw σ = 1.0 at τ1 = τ2 = 1.5; second draw
σ = 2.0 at τ1 = 0.3, τ2 = 0.4).
In the random-game suites above, matrix dimensions are
(m, n) ∈{(2, 2), (3, 4), (5, 5), (6, 4)} (30 each) for Theorem 2.3, {(2, 2), (3, 3), (4, 3), (5, 4)} (20 each)
for Theorem 3.1, and {(2, 2), (3, 4), (5, 3), (4, 4)} (15 each) for Theorem 4.1; payoffs have i.i.d.
N(0, σ2) entries (σ = 1.5, 1.2, 1.5, seeded by 202601, 202602, 202603), priors and test strategies are
normalized Exp(1) + 0.05 vectors, and temperatures are drawn uniformly on [0.2, 3.0], [0.3, 2.5],
and [0.3, 2.0], respectively.
Table 1: Benchmark invariants, optimal damping η∗, contraction factor ρ∗(κ), leading Fisher–Rao
singular value σ1(K∗), shock-dampening floor (1 + σ2
1)−1, and exact Rényi Nash gap across five
games.
Game (m × n, τ1, τ2)
∆cr(A)
κ
η∗
ρ∗(κ)
σ1(K∗)
(1 + σ2
1)−1
NashGap
Matching Pennies (2 × 2, 0.25, 0.25)
4.00
16.00
0.031
0.9844
4.000
0.0588
0.0000
RPS asymmetric (3 × 3, 0.20, 0.60)
3.00
4.69
0.107
0.9467
1.667
0.2647
0.0000
Colonel Blotto (4 × 4, 0.40, 0.40)
6.00
14.06
0.036
0.9822
1.858
0.2247
0.2868
Random high-T (5 × 4, 1.50, 1.50)
3.58
0.36
1.000
0.3552
0.263
0.9352
0.8669
Random low-T (5 × 4, 0.30, 0.40)
9.37
45.70
0.011
0.9945
1.637
0.2717
0.2207
7
Discussion and Open Directions
We have established a cohesive geometric, spectral, and thermodynamic framework for entropic
zero-sum matrix games anchored by the cross-ratio coupling κ = ∆cr(A)2/(16τ1τ2) and the
10


0
1
2
3
4
5
6
Dimensionless game coupling κ = Δcr(A)2/(16τ1τ2)
0.0
0.2
0.4
0.6
0.8
1.0
Period-2 TV amplitude ‖x + −x −‖TV
Global TV contraction
(unique fixed point)
Period-2 limit cycle
(a) Exact Supercritical Period-2 Bifurcation at κ = 1
Exact bifurcation curve r = tanh(√κ r)
Simulated undamped QRE F = T1 ∘T2
Sharp threshold κc = 1 (√τ1τ2 = Δcr/4)
100
101
Temperature asymmetry ratio max(τ1/τ2, τ2/τ1)
0.0
0.5
1.0
1.5
2.0
2.5
3.0
Whitened interaction singular value σk(K * )
(b) Fisher–Rao Oscillatory Phase Transition
Critical boundary σc = sinh(1
2|ln(τ1/τ2)|)
Overdamped regime (real eigenvalues)
Underdamped spiral regime (complex pairs)
RPS mode σ1(K * ) = 1.667 (τ1τ2 = 0.12)
Figure 1: (a) Supercritical period-2 bifurcation of undamped QRE best response F = T1 ◦T2 on
matching pennies at κc = 1: simulated TV amplitudes (red circles) match r = tanh(√κ r)
(blue curve) to 10−15.
(b) Fisher–Rao overdamped-to-underdamped phase diagram in
(max(τ1/τ2, τ2/τ1), σk(K∗)), with the exact transition boundary σc = sinh(1
2| ln(τ1/τ2)|) and
RPS modes (τ1τ2 = 0.12).
0
20
40
60
80
100
120
Iteration k
10−3
10−2
10−1
100
Regularized duality gap Gapτ(xk, yk)
(a) Universal Damped Contraction on 4×4 Blotto (κ = 14.06)
Undamped BR (η = 1, limit cycle)
Damped BR (η * = 1/(2κ) = 0.036)
Envelope Gap0(1 −1/(4κ))k (ρ = 0.9822)
0.0
0.5
1.0
1.5
2.0
Leading whitened interaction singular value σ1(K * )
0.0
0.2
0.4
0.6
0.8
1.0
Coupled / uncoupled Fisher–Rao shock energy ratio
(b) Adversarial Shock-Dampening Law (Theorem 3.1(b))
80 random games (coupled / uncoupled shock energy)
Universal upper ceiling = 1 (zero amplification)
Exact spectral floor (1 + σ1(K * )2)−1
Figure 2: (a) Duality-gap decay on 4 × 4 Colonel Blotto (κ = 14.06, Gapτ(x0, y0) = 1.0152): un-
damped best response (η = 1, red dotted) locks into a limit cycle, while optimal damped
best response (η∗= 1/(2κ), blue solid) contracts strictly below the Theorem 5.1(c) enve-
lope Gapτ(x0, y0)(1 −1/(4κ))k (black dashed). (b) Adversarial Shock-Dampening Law (Theo-
rem 3.1(b)) across 80 random games: every coupled/uncoupled Fisher–Rao shock energy ratio
(τ1∥δx∗∥2
FR,x∗+ τ2∥δy∗∥2
FR,y∗)/(∥fx∥2
2 + ∥fy∥2
2) lies in the closed interval [(1 + σ2
1)−1, 1].
11


Fisher–Rao interaction operator K∗. Two natural open directions follow:
1. Multi-player polymatrix zero-sum games. Extending the skew-symmetric normality
proof of the Adversarial Shock-Dampening Law (Theorem 3.1(b)) to network zero-sum
polymatrix games with graph-structured skew coupling S∗.
2. Tightness of ρ∗(κ) vs. alternating Gauss–Seidel damping. Determining whether
alternating damped updates (yk+1 using xk+1) strictly improve the global contraction factor
1 −1/(4κ) to 1 −c/√κ across all payoff matrices without extragradient lookahead.
Reproducibility and Open-Source Code
All numerical experiments, tables, figures, and automated tests (4/4 pytest modules) are openly
archived under the MIT license at:
https://github.com/lluiseriksson/entropic-games-qre-geometry.
References
[1] G. Birkhoff, Extensions of Jentzsch’s theorem, Trans. Amer. Math. Soc. 85 (1957), 219–227.
[2] P. J. Bushell, Hilbert’s metric and positive contraction mappings in a Banach space, Arch.
Rational Mech. Anal. 52 (1973), 330–338.
[3] S. Cen, Y. Wei, and Y. Chi, Fast policy extragradient methods for competitive games with
entropy regularization, Adv. Neural Inf. Process. Syst. 34 (2021), 27952–27964.
[4] C. Daskalakis and I. Panageas, Last-iterate convergence: Zero-sum games and constrained
min-max optimization, ITCS (2019), 27:1–27:18.
[5] D. Fudenberg and D. M. Kreps, Learning mixed equilibria, Games Econom. Behav. 5 (1993),
320–367.
[6] J. Hofbauer and E. Hopkins, Learning in perturbed asymmetric games, Games Econom.
Behav. 52 (2005), 133–152.
[7] R. D. McKelvey and T. R. Palfrey, Quantal response equilibria for normal form games, Games
Econom. Behav. 10 (1995), 6–38.
[8] P. Mertikopoulos and W. H. Sandholm, Learning in games via reinforcement and regularization,
Math. Oper. Res. 41 (2016), 1297–1324.
[9] J. Perolat, R. Munos, J.-B. Lespiau, S. Omidshafiei, M. Rowland, P. Ortega, N. Burch,
T. Anthony, D. Balduzzi, B. De Vylder, G. Piliouras, M. Lanctot, and K. Tuyls, From
Poincaré recurrence to convergence in imperfect information games: Finding equilibrium via
regularization, ICML (2021), 8525–8535.
12
