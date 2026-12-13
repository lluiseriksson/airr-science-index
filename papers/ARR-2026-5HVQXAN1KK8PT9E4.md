# Two-Moment Semigroup Decay, Partial-Fraction Robin Eigenvalues, Diffusion-Shifted Blow-Up Bounds, and Exact Stiff Time-Stepping Constants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5HVQXAN1KK8PT9E4/](https://airr.science/papers/ARR-2026-5HVQXAN1KK8PT9E4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5HVQXAN1KK8PT9E4/ARR-2026-5HVQXAN1KK8PT9E4-v1.pdf](https://airr.science/papers/ARR-2026-5HVQXAN1KK8PT9E4/ARR-2026-5HVQXAN1KK8PT9E4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5HVQXAN1KK8PT9E4` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Differential equations, Mathematical analysis
- **Keywords:** parabolic semigroups, Robin Laplacian eigenvalues, semilinear blow-up, Kaplan inequality, Implicit Euler, Crank-Nicolson, stiff error constants
- **AIRR-RATING-1.4 Screening:** 3.17/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24671537](https://doi.org/10.5281/zenodo.24671537) · **ARK:** [ark:/77985/a1arr20265hvqxan1kk8pt9e4.v1](https://n2t.net/ark:/77985/a1arr20265hvqxan1kk8pt9e4.v1)

## How to Cite

> Lluis Eriksson (2026). Two-Moment Semigroup Decay, Partial-Fraction Robin Eigenvalues, Diffusion-Shifted Blow-Up Bounds, and Exact Stiff Time-Stepping Constants. AIRR.SCIENCE, ARR-2026-5HVQXAN1KK8PT9E4 (v1). https://airr.science/papers/ARR-2026-5HVQXAN1KK8PT9E4/ https://doi.org/10.5281/zenodo.24671537

```bibtex
@article{arr_2026_5hvqxan1kk8pt9e4,
  author  = {Lluis Eriksson},
  title   = {{Two-Moment Semigroup Decay, Partial-Fraction Robin Eigenvalues, Diffusion-Shifted Blow-Up Bounds, and Exact Stiff Time-Stepping Constants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5HVQXAN1KK8PT9E4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5HVQXAN1KK8PT9E4/},
  doi     = {10.5281/zenodo.24671537},
}
```

## Abstract

We prove four self-contained, non-asymptotic theorems in linear and nonlinear partial differential equations and parabolic numerical analysis: (1) an exact two-moment Stieltjes decay ceiling ||e^{-tL}u_0||^2 <= w_1 e^{-2 lam_1 t} + (1-w_1)e^{-2 eta t} for unbounded self-adjoint elliptic operators L >= lam_1 I without upper spectral cutoff, sharpening Poincare decay by 16.84x; (2) a closed-form quadratic partial-fraction sandwich for the first symmetric Robin Laplacian eigenvalue lambda_1(alpha) (omega tan omega = alpha) with proved global relative width < 10/pi^2 - 1 (~1.3212%) across all alpha > 0 (approaching 1.3040% as alpha -> 0+; 0.014% at alpha=20, 4,836x narrower than classical); (3) a heat-semigroup supersolution lifespan criterion (p-1) int_0^{T*} ||e^{s Delta} u_0||_inf^{p-1} ds >= 1 for u_t = Delta u + u^p certifying global existence when < 1 and strictly tightening the classical ODE floor (1.75x at A=1.4 on (0,pi)); and (4) the exact stiffness-free global n-step Implicit-Euler operator-norm pinch (2/n + 1/n^2)e^{-2-1/n} < sup_{z>=0}|(1+z)^{-n} - e^{-nz}| < 2/(e^2 n) (0.250% width at n=200) alongside a three-line positive-series Crank-Nicolson bound 0 < e^{-z} - (1-z/2)/(1+z/2) < z^3/(12(1+z/2)).

## Full Text

Two-Moment Semigroup Decay, Partial-Fraction Robin
Eigenvalues, Diffusion-Shifted Blow-Up Bounds, and
Exact Stiff Time-Stepping Constants
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 30, 2026
Abstract
We prove four self-contained, non-asymptotic theorems in linear and nonlinear partial differen-
tial equations and parabolic numerical analysis. First, for any unbounded self-adjoint operator
L = L∗≥λ1I > 0 generating the contraction semigroup e−tL and any unit initial state u0 ∈D(L)
with Dirichlet energy m1 = ⟨u0, Lu0⟩> λ1 and biharmonic variance v = ∥Lu0∥2 −m2
1 > 0, a
quadratic Rolle-theorem majorant on [λ1, ∞) establishes the exact two-moment decay ceiling
∥e−tLu0∥2 ≤w1e−2λ1t + (1 −w1)e−2ηt (w1 =
v
v+(m1−λ1)2 , η = m1 +
v
m1−λ1 ) with zero upper
spectral cutoff, sharpening Poincar´e decay e−2λ1t by 16.84× on a narrow-band 1D heat wavepacket.
Second, decomposing the partial-fraction tail of tan(
√
λ)/
√
λ on [0, π2/4] into the tight inter-
val [1 −8/π2, 2/π2] yields a closed-form quadratic two-sided sandwich for the first symmetric
Robin Laplacian eigenvalue λ1(α) (ω tan ω = α) with proved global relative width strictly below
10/π2 −1 ≈1.3212% across the entire half-line α ∈(0, ∞) (approaching 1 −π2/10 ≈1.3040%
as α →0+; 0.429% at α = 2, 268× narrower than classical bounds; 0.014% at α = 20, 4,836×
narrower). Third, an explicit heat-semigroup supersolution U(x, t) = α(t)et∆u0(x) for the semi-
linear parabolic equation ut = ∆u + up (p > 1) yields the diffusion-shifted blow-up criterion
(p −1)
R T ∗
0
∥es∆u0∥p−1
∞ds ≥1, certifying global existence when the integral is < 1 and strictly
improving the classical ODE lower bound 1/((p −1)M p−1
0
) (by 1.75× at A = 1.4 on (0, π), and
diverging as M p−1
0
→λ+
1 ). Fourth, we prove the exact stiffness-free global n-step Implicit-Euler
operator-norm sandwich (2/n + 1/n2)e−2−1/n < supz≥0 |(1 + z)−n −e−nz| <
2
e2n (relative width
0.250% at n = 200, exact constant 2/e2 ≈0.27067) alongside a three-line positive power-series
proof of the one-sided Crank–Nicolson bound 0 < e−z −1−z/2
1+z/2 <
z3
12(1+z/2) for all z > 0.
Keywords: parabolic semigroups; Robin Laplacian eigenvalues; semilinear blow-up; Kaplan inequality;
Implicit Euler; Crank–Nicolson; stiff error constants.
1
Introduction
Quantitative analysis of parabolic PDEs relies on non-asymptotic bounds across four core settings: L2
decay of linear semigroups e−tL, boundary-value eigenvalues of Robin Laplacians [1], finite-time blow-
up lifespans for Fujita-type semilinear equations [2, 3], and stiffness-independent operator-norm error
bounds for implicit time-stepping schemes [4]. Classical textbook estimates typically omit available
spectral variance, transcendental tail monotonicity, linear diffusion damping, or exact critical-point
bounds.
Sections 2–5 prove four elementary, completely self-contained theorems (Theorems 2.1–5.1) yielding
sharp closed-form non-asymptotic enclosures in each setting. Section 6 presents deterministic numerical
verification (Table 1, Figures 1–2), and Section 7 delineates scope and natural extensions.
1


2
Two-Moment Stieltjes Decay Ceiling for Unbounded Elliptic
Semigroups
Let L = L∗≥λ1I (λ1 > 0) be a densely defined self-adjoint operator on a complex Hilbert space
H with spectral resolution L =
R
[λ1,∞) λ dE(λ) (no finite upper spectral bound is assumed). For
any unit initial state u0 ∈D(L) (∥u0∥= 1), let m1 := ⟨u0, Lu0⟩≥λ1, m2 := ∥Lu0∥2 ≥m2
1, and
spectral variance v := m2 −m2
1 ≥0. The L2 energy along the semigroup trajectory u(t) = e−tLu0 is
E(t) := ∥u(t)∥2 =
R
[λ1,∞) e−2tλ dµ(λ), where µ(B) := ∥E(B)u0∥2 is a Borel probability measure on
[λ1, ∞).
Theorem 2.1 (Sharp Unbounded-Operator Two-Moment Semigroup Decay Ceiling). Under the
hypotheses above, for every t > 0:
(a) Exact two-moment ceiling. If v = 0, then E(t) = e−2m1t. If v > 0 (which forces m1 > λ1),
setting η := m1 +
v
m1−λ1 > m1 and w1 :=
v
v+(m1−λ1)2 ∈(0, 1),
e−2m1t ≤E(t) ≤w1 e−2λ1t + (1 −w1) e−2ηt < e−2λ1t.
(1)
(b) Exact sharpness on [λ1, ∞). For every v > 0 (hence m1 > λ1), both bounds in (1) are
sharp over all probability measures on [λ1, ∞) with mean m1 and variance v: the upper bound is
attained identically by the two-eigenmode measure w1δλ1 + (1 −w1)δη, while the Jensen lower
bound e−2m1t is the exact infimum, approached by (1 −ε)δm1−εM + εδm1+(1−ε)M as M →∞
with ε(1 −ε)M 2 = v.
Proof. Part (a). The lower bound E(t) =
R
e−2tλdµ ≥e−2tm1 is Jensen’s inequality for the strictly
convex function f(λ) := e−2tλ. If v = 0, then µ = δm1 and E(t) = e−2m1t. Assume v > 0, so m1 > λ1
(if m1 = λ1, then
R (λ −λ1)dµ = 0 forces µ = δλ1 and v = 0). Let Q(λ) be the unique quadratic
polynomial satisfying Q(λ1) = f(λ1), Q(η) = f(η), and Q′(η) = f′(η). Set ∆(λ) := f(λ) −Q(λ).
Because ∆′′′(λ) = f′′′(λ) = −8t3e−2tλ < 0 everywhere on R, Hermite interpolation at the simple node
λ1 and double node η > λ1 yields, for every λ ̸= λ1, η,
∆(λ) = f′′′(ξλ)
6
(λ −λ1)(λ −η)2
for some ξλ between min(λ1, λ) and max(η, λ). Because f′′′(ξλ) < 0 everywhere, ∆(λ) ≤0 for all
λ ≥λ1. Hence e−2tλ ≤Q(λ) identically on [λ1, ∞). Since Q is quadratic,
R
Q dµ depends only on
(m1, m2) and equals its expectation under the two-point measure w1δλ1 + (1 −w1)δη (unique among
two-point measures having an atom at λ1) sharing moments (m1, m2), yielding E(t) ≤
R
Q dµ =
w1e−2λ1t + (1 −w1)e−2ηt < e−2λ1t.
Part (b). Attainment of the upper bound on w1δλ1+(1−w1)δη is immediate. For the lower infimum,
for any sufficiently large M > 0, choose ε ∈(0, 1/2) with ε(1 −ε)M2 = v (so ε ∼v/M2 and εM ∼
v/M →0). Then λ−:= m1 −εM > λ1 for large M, the two-point law (1−ε)δλ−+εδm1+(1−ε)M lies in
[λ1, ∞) with exact mean m1 and variance v, and its energy (1 −ε)e−2t(m1−εM) + εe−2t(m1+(1−ε)M) →
e−2tm1 as M →∞.
3
Closed-Form Partial-Fraction Robin Laplacian Eigenvalue Sand-
wich
Consider the symmetric 1D Robin eigenvalue problem −u′′ = λu on (−1, 1) with boundary conditions
u′(±1) ± αu(±1) = 0 (α > 0), whose first eigenvalue λ1(α) = ω2 ∈(0, π2/4) is the unique positive
root in (0, π2/4) of the transcendental equation
√
λ tan
√
λ = α (which also yields the exact first
Robin eigenvalue dλ1(α) of the d-dimensional cube (−1, 1)d, cf. [1]). Classical algebraic bounds give
only
α
1+α ≤λ1(α) ≤min(α, π2/4).
2


Theorem 3.1 (Global Closed-Form Quadratic Robin Eigenvalue Sandwich). Define the two explicit
constants clo := 1 −8
π2 ≈0.189431 and chi :=
2
π2 ≈0.202642, and for c > 0 and α > 0 set
Q(α; c) :=
2απ2
8 + cπ2 + 4α

+
q8 + cπ2 + 4α
2 −16cαπ2
.
(2)
Then for EVERY α > 0,
Q(α; chi) < λ1(α) < Q(α; clo),
(3)
with global relative width bounded analytically by
Q(α; clo) −Q(α; chi)
λ1(α)
< Q(α; clo)
Q(α; chi) −1 < 10
π2 −1 ≈1.3212%
∀α > 0
(4)
(with limiting relative width 1 −π2
10 ≈1.3040% as α →0+), while Q(α; clo) = α + O(α2) matches
the small-α leading term and Q(α; chi) = π2
4 −π2
2α + O(α−2) matches the large-α expansion to second
order.
Proof. By Mittag-Leffler’s classical partial-fraction expansion of tan ω on (0, π/2), setting λ = ω2 ∈
(0, π2/4),
tan
√
λ
√
λ
=
∞
X
k=0
8
(2k + 1)2π2 −4λ =
8
π2 −4λ + R(λ),
R(λ) :=
∞
X
k=1
8
(2k + 1)2π2 −4λ.
Every term in R(λ) is strictly positive and strictly increasing on [0, π2/4]. Evaluating R at the two
endpoints gives
R(0) = lim
λ→0+
 
tan
√
λ
√
λ
−
8
π2 −4λ
!
= 1 −8
π2 = clo,
and at λ = π2/4 a telescoping series:
R
π2
4

=
∞
X
k=1
8
(2k + 1)2 −1

π2 = 2
π2
∞
X
k=1
1
k(k + 1) = 2
π2 = chi.
Hence clo < R(λ) < chi strictly for all λ ∈(0, π2/4).
Define Fc(λ) := λ
8
π2−4λ + c

, which is
strictly increasing on [0, π2/4) from 0 to +∞. Since Fclo(λ) <
√
λ tan
√
λ < Fchi(λ) on (0, π2/4), the
unique roots λlb := Q(α; chi) and λub := Q(α; clo) in (0, π2/4) satisfy λlb < λ1(α) < λub. Clearing
denominators in Fc(λ) = α gives the quadratic 4cλ2 −(8 + cπ2 + 4α)λ + απ2 = 0; its smaller positive
root is precisely Q(α; c) in (2).
For (4), equating Fclo(λub) = α = Fchi(λlb) and using
8
π2−4λub >
8
π2−4λlb >
8
π2 gives
λub
λlb
=
8
π2−4λlb + chi
8
π2−4λub + clo
<
8
π2−4λlb + chi
8
π2−4λlb + clo
<
8
π2 + 2
π2
8
π2 + (1 −8
π2 ) = 10
π2 ,
since x 7→x+chi
x+clo is strictly decreasing for x > 0. As α →0+, λub =
α
8/π2+clo + O(α2) = α + O(α2) and
λlb = π2
10α + O(α2), so (λub −λlb)/λ1(α) →1 −π2
10 ≈1.3040%. As α →∞,
8λlb
π2−4λlb = α −chiλlb =
α + O(1) gives π2 −4λlb = 2π2
α + O(α−2), i.e., λlb = π2
4 −π2
2α + O(α−2), matching λ1(α) to second
order.
4
Diffusion-Shifted Semilinear Parabolic Blow-Up Time Sandwich
Consider the classical Dirichlet semilinear heat equation [2, 3]
ut = ∆u + up
in Ω× (0, T ∗),
u = 0 on ∂Ω,
u(·, 0) = u0 ≥0,
(5)
on a bounded smooth domain Ω⊂Rd with exponent p > 1, first Dirichlet eigenvalue λ1 > 0, positive
first eigenfunction φ1 > 0 normalized to
R
Ωφ1 dx = 1, and normalized profile ψ1 := φ1/∥φ1∥∞∈(0, 1].
Let T ∗∈(0, ∞] be the maximal classical existence time, M0 := ∥u0∥∞> 0, and y0 :=
R
Ωu0φ1 dx.
3


Theorem 4.1 (Diffusion-Shifted Blow-Up Lower Bound, Global Existence, and Kaplan Sandwich).
Let u0 ∈C(Ω) satisfy u0 ≥0 and u0|∂Ω= 0, and let m(t) := ∥et∆u0∥∞denote the supremum norm
of its linear Dirichlet heat evolution.
(a) Exact heat-semigroup supersolution lifespan criterion. Whenever a classical solution
of (5) blows up in finite time (T ∗< ∞, so lim supt↑T ∗∥u(·, t)∥∞= ∞), its lifespan satisfies
(p −1)
Z T ∗
0
m(s)p−1 ds ≥1.
(6)
Contrapositively, whenever (p −1)
R ∞
0 m(s)p−1 ds < 1, the solution exists globally (T ∗= +∞)
and decays exponentially as ∥u(·, t)∥∞≤
1 −(p −1)
R t
0 m(s)p−1ds
−1/(p−1)m(t) (since m(t) ≤
CΩ∥u0∥∞e−λ1t on bounded smooth Ω).
(b) Explicit diffusion-shifted sandwich for ψ1-dominated data. If u0(x) ≤M0ψ1(x) on Ω,
then m(s) ≤M0e−λ1s, so T ∗= +∞whenever Mp−1
0
≤λ1. When Mp−1
0
> λ1 and yp−1
0
> λ1,
combining (a) with Kaplan’s eigenfunction ceiling [3] yields the symmetric two-sided blow-up
time sandwich
1
(p −1)Mp−1
0
<
1
λ1(p −1) ln
 
Mp−1
0
Mp−1
0
−λ1
!
≤T ∗≤
1
λ1(p −1) ln
 
yp−1
0
yp−1
0
−λ1
!
.
(7)
Proof. Part (a). Let w(x, t) := (et∆u0)(x) ≥0 solve wt = ∆w, w|∂Ω= 0, w(·, 0) = u0. For any
t > 0 satisfying I(t) := (p −1)
R t
0 m(s)p−1ds < 1, define α(t) := (1 −I(t))−1/(p−1), which solves
α′(t) = m(t)p−1α(t)p with α(0) = 1, and set U(x, t) := α(t)w(x, t). Then U(·, 0) = u0, U|∂Ω= 0, and
on Ω× (0, t),
Ut−∆U−Up = α′(t)w+α(t)(wt−∆w)−α(t)pwp = w
α′(t)−α(t)pwp−1
≥w
α′(t)−α(t)pm(t)p−1
= 0,
Since 0 ≤w(x, t) ≤m(t), by the parabolic comparison principle 0 ≤u(x, t) ≤U(x, t) ≤α(t)m(t) < ∞
on [0, t] as long as I(t) < 1. By the standard blow-up alternative for (5), a finite maximal time
T ∗< ∞requires lim supt↑T ∗∥u(·, t)∥∞= ∞, which forces I(T ∗) ≥1 and proves (6) as well as global
existence (T ∗= +∞) when I(∞) < 1 (with exponential decay following from the Dirichlet heat kernel
bound m(t) ≤CΩ∥u0∥∞e−λ1t).
Part (b). If u0 ≤M0ψ1, comparison for the linear heat equation yields w(x, s) ≤M0e−λ1sψ1(x) ≤
M0e−λ1s, so I(t) ≤Mp−1
0
1−e−λ1(p−1)t
λ1
. If Mp−1
0
≤λ1, then I(t) < 1 for all t > 0, giving T ∗= +∞. If
Mp−1
0
> λ1, setting Mp−1
0
1−e−λ1(p−1)T ∗
λ1
≥1 solves directly to the middle lower bound in (7), which
strictly exceeds
1
(p−1)Mp−1
0
since −ln(1 −r) > r for r = λ1/M p−1
0
∈(0, 1). The upper bound follows
from Kaplan’s ODE y′(t) = −λ1y +
R
Ωupφ1 dx ≥−λ1y + yp by Jensen’s inequality [3].
5
Exact Global Stiff Error Constants for Implicit Euler and Crank–
Nicolson
For the abstract parabolic evolution ut + Lu = 0 (L = L∗≥0) with time step h > 0, the n-
step Implicit-Euler and Crank–Nicolson approximations are (I + hL)−nu0 and RCN(hL)nu0, where
RCN(z) := 1−z/2
1+z/2 [4].
Theorem 5.1 (Global Implicit-Euler Pinch and Crank–Nicolson Error Ceiling). For the rational
stability functions above:
(a) Exact n-step Implicit-Euler operator-norm sandwich. For every integer n ≥1, the
worst-case n-step error Mn := supz≥0


(1 + z)−n −e−nz


 satisfies Mn = z∗e−nz∗at the unique
root z∗∈
 2
n, 2
n + 1
n2

of ln(1+z)
z
=
n
n+1, and therefore
 2
n + 1
n2

e−2−1
n < Mn <
2
e2n ≈0.270671
n
.
(8)
4


In particular, for EVERY self-adjoint L ≥0, every h > 0, and every n ≥1, ∥(I + hL)−n −
e−nhL∥2→2 <
2
e2n unconditionally, with asymptotic relative width
1
2n + O(n−2).
(b) One-sided Crank–Nicolson error bound. For EVERY z > 0,
0 < e−z −1 −z/2
1 + z/2 <
z3
12(1 + z/2).
(9)
Consequently, for every L = L∗≥0, u0 ∈D(L3), T = nh > 0, and n ≥1,


RCN(hL)nu0 −e−TLu0


2 ≤Th2
12


L3
I + h
2L u0


2
.
(10)
Proof. Part (a). Since 1+z < ez for z > 0, g(z) := (1+z)−n−e−nz > 0 on (0, ∞) with g(0) = g(∞) = 0.
Differentiating gives g′(z) = n
e−nz −(1 + z)−(n+1)
, which vanishes iff ln(1+z)
z
=
n
n+1. Because
z 7→ln(1+z)
z
decreases strictly from 1 to 0 on (0, ∞), there is a unique maximizer z∗> 0, at which
e−nz∗= (1 + z∗)−(n+1) and Mn = (1 + z∗)−n −(1 + z∗)−(n+1) = z∗(1 + z∗)−(n+1) = z∗e−nz∗. Next, we
invoke two elementary logarithmic bounds for all z > 0:
1
1 + z/2 < ln(1 + z)
z
<
1
√1 + z ,
verified by differentiation:
ln(1+z)−2z
2+z
′ =
z2
(1+z)(2+z)2 > 0 and
z
√1+z −ln(1+z)
′ = (√1+z−1)2
2(1+z)3/2 > 0.
Substituting ln(1+z∗)
z∗
=
n
n+1 yields 1 + z∗
2 > n+1
n
and 1 + z∗< (n+1
n )2, i.e., 2
n < z∗< 2
n + 1
n2 . Because
z 7→ze−nz is strictly decreasing on [ 1
n, ∞) and z∗> 2
n > 1
n, evaluating ze−nz at the endpoints 2
n and
2
n + 1
n2 proves (8); dividing the gap by
2
e2n yields 1 −(1 + 1
2n)e−1/n =
1
2n + O(n−2).
Part (b).
Setting s := z/2 > 0, (1 + s)e−2s −(1 −s) = e−s
(1 + s)e−s −(1 −s)es
=
2e−s P∞
m=1
2m
(2m+1)!s2m+1 > 0, proving the left inequality in (9). For the right inequality, multi-
plying by (1 + z/2)ez > 0 reduces it to (1 −z
2 + z3
12)ez −(1 + z
2) > 0; expanding in power series, all
terms k ≤3 cancel identically and for every k ≥4 the coefficient of zk is
1
k! −
1
2(k −1)! +
1
12(k −3)! = 12 −6k + k(k −1)(k −2)
12 k!
= (k −3)(k −2)(k + 2)
12 k!
> 0.
Finally, since |RCN(z)| < 1 and e−z < 1 for all z > 0, telescoping gives |RCN(z)n −e−nz| ≤
n|RCN(z) −e−z| <
nz3
12(1+z/2); applying the spectral theorem to z = hL yields (10).
6
Deterministic Numerical Verification and Benchmarks
All four theorems were verified in a deterministic Python suite (SEED = 20262000) passing four
automated pytest modules with zero violations across 500 random unbounded spectral measures plus
a 200-mode 1D heat wavepacket (λk = k2 for k = 1, . . . , 200, with nonzero amplitudes c1 = 0.05, c5 =
0.6, c6 = 0.7, c7 = 0.4 and ck = 0 otherwise, normalized to ∥u0∥2 = 1), 1,000 Robin parameters
across α ∈[10−4, 104], semi-implicit spectral simulations of ut = uxx + up (p ∈{2, 3}) on (0, π),
and n-step Implicit-Euler / Crank–Nicolson benchmarks up to n = 200 (with the 200-mode stiff
Crank–Nicolson benchmark in Table 1 comparing (10) against the plain truncation bound Th2
12 ∥L3u0∥2
on the normalized smooth initial state u0,k ∝k−7.5 for k = 1, . . . , 200, λk = k2). Figures 1–2 and
Table 1 summarize the results.
7
Scope, Limitations, and Concluding Remarks
Each theorem operates within well-defined analytic boundaries:
5


0.0
0.2
0.4
0.6
0.8
1.0
Time t
10−5
10−4
10−3
10−2
10−1
100
Normalized L 2 energy E(t) = ‖e−tLu0‖2
2
(a) Unbounded heat-semigroup decay on (0, π)
Poincaré ceiling e−2λ1t
Thm. 2.1 Stieltjes ceiling (16.8 ×  tighter)
Exact heat energy E(t)
Jensen floor e−2m1t
10−2
10−1
100
101
102
103
Robin boundary parameter α > 0
10−4
10−3
10−2
10−1
100
101
102
Relative enclosure width (λub −λlb)/λ1 (%)
(b) Global Robin eigenvalue accuracy (ωtan ω = α)
Classical [
α
1 + α, min(α, π2
4 )] width
Thm. 3.1 quadratic sandwich ( < 1.321% global)
Figure 1: (a) Unbounded heat-semigroup decay on (0, π) for the narrow-band wavepacket (c1 =
0.05, c5 = 0.6, c6 = 0.7, c7 = 0.4): Theorem 2.1 tightens Poincar´e e−2λ1t by 16.84× for t ≥0.25. (b)
Global relative enclosure width of Theorem 3.1’s quadratic Robin sandwich (strictly < 1.3212% for
all α > 0, approaching 1.3040% as α →0+) versus classical bounds.
1.5
2.0
2.5
3.0
3.5
4.0
4.5
5.0
Initial amplitude A (u0(x) = Asin x on (0, π))
100
2 × 10−1
3 × 10−1
4 × 10−1
6 × 10−1
2 × 100
3 × 100
4 × 100
6 × 100
Blow-up time T *
(a) Blow-up time sandwich for ut = uxx + u2
Kaplan (1963) eigenfunction ceiling
Numerical PDE blow-up T *
Thm. 4.1 diffusion-shifted floor
Classical ODE floor 1/A
100
101
102
Number of Implicit-Euler steps n
0.14
0.16
0.18
0.20
0.22
0.24
0.26
0.28
Rescaled operator error n ‖(I + hL)−n −e−nhL‖2 →2
(b) Exact global n-step Implicit-Euler error constant
Thm. 5.1 universal ceiling 2/e2 ≈0.27067
Exact rescaled norm n Mn
Thm. 5.1 floor (2 + 1/n)e−2 −1/n
Figure 2: (a) Two-sided blow-up time sandwich (Theorem 4.1) for ut = uxx + u2 on (0, π) with
u0(x) = A sin x, strictly tightening the ODE floor 1/A (by 1.75× at A = 1.4, diverging as A →1+)
and tracking numerical blow-up times. (b) Exact two-sided pinch of the rescaled global Implicit-Euler
operator error nMn →2/e2 ≈0.27067 (Theorem 5.1).
1. Domain regularity and self-adjointness (Theorem 2.1). Theorem 2.1 requires u0 ∈D(L)
so m2 < ∞; for less regular data u0 ∈D(L1/2) \ D(L), m1 < ∞while v = ∞and w1 →1,
recovering Poincar´e’s e−2λ1t.
2. Negative Robin parameters and general domains (Theorem 3.1). Theorem 3.1 treats
α > 0 on (−1, 1) (and hence boxes (−1, 1)d); extending partial-fraction enclosures to negative
Robin parameters α < 0 or radial disk Bessel equations J′
0(ω) + αJ0(ω) = 0 is a natural
follow-up.
3. Non-smooth Crank–Nicolson data (Theorem 5.1(b)). Because limz→∞RCN(z) = −1,
Crank–Nicolson lacks L-stability on rough L2 data (unlike Implicit Euler’s global 2/(e2n) bound);
applying (10) therefore requires u0 ∈D(L3) (or u0 ∈D(L2) via supλ≥0
λ
1+(h/2)λ = 2
h, yielding
the O(h) bound Th
6 ∥L2u0∥2).
6


Table 1: Quantitative comparison of Theorems 2.1–5.1 against classical baselines (SEED = 20262000;
zero violations across all checks).
Theorem / Setting
Benchmark Configuration
Classical Baseline
Our Sharp Bound
Tightening / Width
Thm. 2.1 (Heat Semigroup)
1D (0, π) wavepacket, t = 0.05
0.9048 (Poincar´e)
0.07906 (exact 0.04582)
11.44× tighter
Thm. 2.1 (Heat Semigroup)
1D (0, π) wavepacket, t = 0.25
0.6065 (Poincar´e)
0.03601 (exact 0.00150)
16.84× tighter
Thm. 3.1 (Robin Eigenvalue)
α = 2.0 (λ1 = 1.15966)
[0.6667, 2.0000]
[1.15689, 1.16187]
0.429% width (268× narrower)
Thm. 3.1 (Robin Eigenvalue)
α = 20.0 (λ1 = 2.23840)
[0.9524, 2.4674]
[2.23837, 2.23868]
0.014% width (4,836× narrower)
Thm. 4.1 (Fujita Blow-Up)
p = 2, u0 = 1.4 sin x (T ∗≈1.734)
≥0.7143 (ODE)
[1.2528, 2.4019]
1.75× sharper floor
Thm. 4.1 (Global Existence)
p = 2, u0 = 0.95 sin x
ODE floor T ∗≥1.05 only
T ∗= +∞certified
Sufficient A ≤1 (true Acrit ≈1.17)
Thm. 5.1(a) (Implicit Euler)
Global M50 / M200
O(1/n) unquantified
[0.005359, 0.005413] / [0.001350, 0.001353]
1.01% / 0.250% of Mn
Thm. 5.1(b) (Crank–Nicolson)
200-mode heat (u0,k ∝k−7.5), T = 1, n = 50
Th2
12 ∥L3u0∥2 = 3.655 × 10−5
3.574 × 10−5 (ex. 1.226 × 10−5)
Exact O(h2) stiff ceiling
Reproducibility and Code Availability
The complete deterministic verification suite (Python code, pytest suite, figure scripts, and results.json)
is publicly available under the MIT License at:
https://github.com/lluiseriksson/pde-semigroup-robin-blowup-timestepping.
References
[1] D. Daners, “A Faber–Krahn inequality for Robin problems in any space dimension,” Mathema-
tische Annalen, vol. 335, pp. 767–785, 2006.
[2] H. Fujita, “On the blowing up of solutions of the Cauchy problem for ut = ∆u + u1+α,” Journal
of the Faculty of Science, University of Tokyo, Section I, vol. 13, pp. 109–124, 1966.
[3] S. Kaplan, “On the growth of solutions of quasi-linear parabolic equations,” Communications on
Pure and Applied Mathematics, vol. 16, no. 3, pp. 305–330, 1963.
[4] V. Thom´ee, Galerkin Finite Element Methods for Parabolic Problems, 2nd ed., Springer Series in
Computational Mathematics, vol. 25, Springer, Berlin, 2006.
7
