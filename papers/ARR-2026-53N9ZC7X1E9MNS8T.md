# Polyanalytic Berger-Shaw Traces, All-Dimension Complex-Structure Hyponormality, and Improved Individual Berezin-Li-Yau Constants for Polyharmonic and Dirichlet Laplacians

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-53N9ZC7X1E9MNS8T/](https://airr.science/papers/ARR-2026-53N9ZC7X1E9MNS8T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-53N9ZC7X1E9MNS8T/ARR-2026-53N9ZC7X1E9MNS8T-v1.pdf](https://airr.science/papers/ARR-2026-53N9ZC7X1E9MNS8T/ARR-2026-53N9ZC7X1E9MNS8T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-53N9ZC7X1E9MNS8T` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Spectral Theory (math.SP), Analysis of PDEs (math.AP), Functional Analysis (math.FA)
- **Keywords:** Berezin-Li-Yau inequality, Levine-Protter inequality, Polya conjecture, polyharmonic clamped plate, polyanalytic Bergman space, Berger-Shaw theorem, hyponormal self-commutator, coupled Fourier projection, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.38/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202653n9zc7x1e9mns8t.v1](https://n2t.net/ark:/77985/a1arr202653n9zc7x1e9mns8t.v1)

## How to Cite

> Lluis Eriksson (2026). Polyanalytic Berger-Shaw Traces, All-Dimension Complex-Structure Hyponormality, and Improved Individual Berezin-Li-Yau Constants for Polyharmonic and Dirichlet Laplacians. AIRR.SCIENCE, ARR-2026-53N9ZC7X1E9MNS8T (v1). https://airr.science/papers/ARR-2026-53N9ZC7X1E9MNS8T/

```bibtex
@article{arr_2026_53n9zc7x1e9mns8t,
  author  = {Lluis Eriksson},
  title   = {{Polyanalytic Berger-Shaw Traces, All-Dimension Complex-Structure Hyponormality, and Improved Individual Berezin-Li-Yau Constants for Polyharmonic and Dirichlet Laplacians}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-53N9ZC7X1E9MNS8T (v1)},
  url     = {https://airr.science/papers/ARR-2026-53N9ZC7X1E9MNS8T/},
}
```

## Abstract

We establish four interconnected improvements to universal individual lower bounds for Dirichlet eigenvalues of polyharmonic operators (-Delta)^m (m >= 1) and the classical Dirichlet Laplacian (m = 1) on arbitrary open sets Omega subset R^n (n >= 2) of finite positive measure, with no boundary regularity, convexity, or connectedness hypotheses. First, for every planar finite-measure open set Omega subset R^2 and every polyharmonic order m >= 2, we intertwine the coordinate multiplication operator Mu = zu on the clamped-plate energy space H_m(Omega) = H_0^m(Omega) with multiplication on the orthogonal complement of the conjugate m-polyanalytic Bergman space V_m(Omega) = {f in L^2(Omega): d_z^m f = 0}. Using a self-contained Cauchy-Pompeiu duality proof of rational m-multicyclicity on smooth inner exhaustions together with the Berger-Shaw theorem, we obtain the sharp self-commutator trace bound Tr_{H_m}[M*, M] <= m|Omega|/pi (exact on disks and annuli, with explicit Hilbert-space shift norms ||B_L||_F^2 = m(L+m)/(L+2m) on the unit disk). Coupled with the exact double-commutator identity sum_l d_{jl} = 2m^2 <(-Delta)^{m-1} u_j, u_j> and the radial energy-orthogonality bathtub principle, this yields the closed-form universal bound lambda_k^{(m)}(Omega) >= c_{2,m}^{PB} (4 pi k / |Omega|)^m with c_{2,m}^{PB} = (1 + (1 - exp(-(1 - 1/m)))/(m - 1))^{-m} > 1/2, improving both the classical Levine-Protter (1985) constant 1/(m+1) and the best possible min-max power-lifting (C_2)^m from m = 1 across every m >= 2: for the planar clamped plate (m = 2), c_{2,2}^{PB} = (2 - exp(-1/2))^{-2} > 0.514997 improves 1/3 by +54.50% and surpasses (37/54)^2 ~ 0.4695 by +9.70%; for m = 3, c_{2,3}^{PB} > 0.520332 improves 1/4 by +108.13% and (37/54)^3 by +61.75%; and whereas both 1/(m+1) and (C_2)^m vanish as m -> infinity, we prove via an elementary five-line argument that c_{2,m}^{PB} is strictly increasing in m > 1 and converges to exp(exp(-1) - 1) = 0.5314636.... Second, for all dimensions n >= 2 and all integer polyharmonic orders m >= 1, the single-index energy-orthogonality envelope c^{env}(n/(2m)) strictly beats n/(n+2m) everywhere, exhibits a rigorously certified non-monotonic dip (c^{env}(1/6) < 0.3445 < 0.349245 < c^{env}(1/10)), and converges as q = n/(2m) -> 0+ to e^{-1} = 0.3678794..., overtaking power-lifting (C_n^{(3)})^m for all m >= 4 in dimensions n = 3, 4. Third, for every n >= 2 and every m >= 1, an exact binomial Plancherel decomposition proves that the n(n-1)/2 complex coordinate operators M_{alpha beta} u = (x_alpha + i x_beta) u are hyponormal on H_0^m(Omega), yielding a_j^{(m)} >= 0 for all j >= 1 (with sharp threshold n >= 2, witnessed by a_2^{(1)} = -1/2 < 0 on (0, pi)). Fourth, for the classical Dirichlet Laplacian (m = 1), retaining the exact spectral energy density tau(eta) alongside the coupled scalar-vector Fourier projection reduces the three-density dual problem via an exact completing-the-square lemma to a one-variable piecewise-analytic problem, strictly beating the Wang-Xie (arXiv:2611.01741) constants in every dimension n = 2,...,10 under rigorous zero-float interval arithmetic; in dimension n = 2, unifying Speciel's trace bound (arXiv:2610.05636) with the three-density Fourier bound through the spectral average ratio rho = m_k / lambda_k at the exact rational threshold rho_0 = 37/40 establishes the certified planar Dirichlet lower bound lambda_k(Omega) >= (37/54)(4 pi k / |Omega|) = 0.685185... (4 pi k / |Omega|), strictly surpassing both Speciel (2/3) and Wang-Xie (0.681188). All numerical certificates are verified by an AST-audited zero-float mpmath.iv + Fraction suite (AST_AUDIT=(0,0,0)), 8/8 adversarial pytest tests, and 61 standalone Init-only Lean 4.36.0 theorems formalizing the algebraic engines and rational headline bounds.

## Full Text

AIRR.SCIENCE · ARR-2026-53N9ZC7X1E9MNS8T v1 [Spectral Theory (ma...] 11 Dec 2026

Polyanalytic Berger–Shaw Traces, All-Dimension
Complex-Structure Hyponormality, and Improved
Individual Berezin–Li–Yau Constants for
Polyharmonic and Dirichlet Laplacians
Lluı́s Eriksson
December 11, 2026
Abstract
We establish four interconnected improvements to universal individual lower bounds for
Dirichlet eigenvalues of polyharmonic operators (−∆)m (m ≥ 1) and the classical Dirichlet
Laplacian (m = 1) on arbitrary open sets Ω ⊂ Rn (n ≥ 2) of finite positive measure, with no
boundary regularity, convexity, or connectedness hypotheses. First, for every planar finitemeasure open set Ω ⊂ R2 and every polyharmonic order m ≥ 2, we intertwine the coordinate
multiplication operator M u = zu on the clamped-plate energy space Hm (Ω) = H0m (Ω) with
multiplication on the orthogonal complement of the conjugate m-polyanalytic Bergman space
Vm (Ω) = {f ∈ L2 (Ω) : ∂zm f = 0}. Using a self-contained Cauchy–Pompeiu duality proof of
rational m-multicyclicity on smooth inner exhaustions together with the Berger–Shaw theorem,
we obtain the sharp self-commutator trace bound TrHm [M ∗ , M ] ≤ m|Ω|/π (exact on disks and
annuli, with explicit Hilbert-space shift norms ∥BL ∥2F =
Pm(L + m)/(L + 2m) on the unit disk).
Coupled with the exact double-commutator identity ℓ djℓ = 2m2 ⟨(−∆)m−1 uj , uj ⟩ and the
radial energy-orthogonality bathtub principle, this yields the closed-form universal bound

m

−m
4πk
1 − e−(1−1/m)
1
(m)
PB
λk (Ω) ≥ cPB
,
c
:=
1
+
> ,
2,m
2,m
|Ω|
m−1
2
shattering both the classical Levine–Protter (1985) constant 1/(m+1) and the best possible min–
max power-lifting (C2 )m from m = 1 across every m ≥ 2: for the planar clamped plate (m = 2),
−1/2 −2
cPB
) > 0.514997 improves 1/3 by +54.50% and surpasses (37/54)2 ≈ 0.4695 by
2,2 = (2 − e
3
+9.70%; for m = 3, cPB
2,3 > 0.520332 improves 1/4 by +108.13% and (37/54) by +61.75%; and
m
whereas both 1/(m + 1) and (C2 ) vanish as m → ∞, we prove via an elementary five-line
e−1 −1
argument that cPB
= 0.5314636 . . ..
2,m is strictly increasing in m > 1 and converges to e
Second, for all dimensions n ≥ 2 and all integer polyharmonic orders m ≥ 1, the single-index
energy-orthogonality envelope cenv (n/(2m)) strictly beats n/(n + 2m) everywhere, exhibits
a rigorously certified non-monotonic dip (cenv (1/6) < 0.3445 < 0.349245 < cenv (1/10)), and
(3)
converges as q = n/(2m) → 0+ to e−1 = 0.3678794 . . ., overtaking power-lifting (Cn )m
for all m ≥ 4 in dimensions n = 3, 4. Third, for every n ≥ 2 and every m ≥ 1, an
exact binomial Plancherel decomposition proves that the n2 complex coordinate operators
(m)
Mαβ u = (xα + ixβ )u are hyponormal on H0m (Ω), yielding aj ≥ 0 for all j ≥ 1 (with sharp
(1)

threshold n ≥ 2, witnessed by a2 = −1/2 < 0 on the 1D interval (0, π)). Fourth, for the
classical Dirichlet Laplacian (m = 1), retaining the exact spectral energy density τ (η) alongside
the coupled scalar–vector Fourier projection reduces the three-density dual problem via an
exact completing-the-square lemma to a one-variable piecewise-analytic problem, strictly
beating the Wang–Xie (arXiv:2611.01741) constants in every dimension n = 2, . . . , 10 under
rigorous zero-float interval arithmetic; in dimension n = 2, unifying Speciel’s trace bound
(arXiv:2610.05636) with the three-density Fourier bound through the spectral average ratio
ρ = mk /λk at the exact rational threshold ρ0 = 37/40 establishes the certified planar Dirichlet
lower bound
37 4πk
4πk
λk (Ω) ≥
·
= 0.685185 . . . ·
,
54 |Ω|
|Ω|

1


strictly surpassing both Speciel (2/3 ≈ 0.666667) and Wang–Xie (0.681188). All numerical certificates are verified by an AST-audited zero-float mpmath.iv + Fraction suite
(AST AUDIT=(0,0,0)), 8/8 adversarial pytest tests, and 61 standalone Init-only Lean 4.36.0
theorems formalizing the algebraic engines and rational headline bounds.

MSC 2020: Primary 35P15; Secondary 47B20, 47B47, 30G30, 35J40.
Keywords: Berezin–Li–Yau inequality, Levine–Protter inequality, Pólya’s conjecture, polyharmonic clamped plate, polyanalytic Bergman space, Berger–Shaw theorem, hyponormal selfcommutator, coupled Fourier projection.

1

Introduction and Summary of Main Results

Let Ω ⊂ Rn (n ≥ 2) be an open set of finite positive Lebesgue measure V = |Ω| ∈ (0, ∞), and
let ωn = |B1 (0)| = π n/2 /Γ(n/2 + 1) denote the volume of the Euclidean unit ball in Rn . For
any integer m ≥ 1, the Dirichlet polyharmonic operator (−∆)m on Ω is the positive self-adjoint
operator associated with the closed symmetric quadratic form
Z
Qm (u, v) :=
|ξ|2m u
b(ξ) vb(ξ) dξ,
u, v ∈ H0m (Ω),
(1)
Rn

where H0m (Ω) is Rthe closure of Cc∞ (Ω) in H m (Rn ) (functions extended by zero outside Ω) and
u
b(ξ) = (2π)−n/2 Ω e−ix·ξ u(x) dx is the unitary Fourier transform on L2 (Rn ). For m = 1 this is
the Dirichlet Laplacian −∆ on H01 (Ω); for m = 2 it is the clamped-plate biharmonic operator
∆2 on H02 (Ω). Because |Ω| < ∞, Rellich–Kondrachov compactness (via truncation to balls and
finite-measure tail control) ensures that H0m (Ω) ,→ L2 (Ω) is compact, so (−∆)m has purely
discrete spectrum
(m)
(m)
0 < λ1 (Ω) ≤ λ2 (Ω) ≤ · · · → ∞,
repeated according to multiplicity, with Weyl asymptotic benchmark

m
(m)
Wk (Ω) := (2π)2 ωn−2/n V −2/n k 2/n
= (2π)2m ωn−2m/n V −2m/n k 2m/n .

(2)

(m)

In dimension n = 2 with area A = |Ω|, ω2 = π and Wk (Ω) = (4πk/A)m .
(1)
(1)
Pólya’s conjecture [9, 10] asks whether λk (Ω) ≥ Wk (Ω) holds for every k ≥ 1 and every
finite-measure open set Ω ⊂ Rn ; it is known for tiling domains [10] and recently for Euclidean balls,
sectors, and annuli [4], but remains open in general. For arbitrary domains without boundary
regularity, the Berezin–Li–Yau inequality [2, 8] and its polyharmonic generalization by Levine
and Protter [6] establish the semiclassically sharp average bound
k

(m)

mk

:=

1 X (m)
n
(m)
λj (Ω) ≥
W (Ω)
k
n + 2m k

(∀k ≥ 1).

(3)

j=1

(m)

Since mk

(m)

≤ λk , (3) immediately yields the classical individual lower bound
(m)

λk (Ω) ≥

n
(m)
Wk (Ω).
n + 2m

(4)

Notice how severely the prefactor n/(n + 2m) decays as the order m increases: in dimension n = 2,
(4) gives only 1/3 for the clamped plate (m = 2), 1/4 for the triharmonic operator (m = 3), and
1/(m + 1) → 0 as m → ∞.
For the classical Dirichlet Laplacian (m = 1), three late-2026 breakthroughs broke the n/(n+2)
barrier for the first time since 1983. Wang and Xie [12] introduced a frequency-dependent energyenv = 0.538307 . . . vs. 1/2). Shortly thereafter,
orthogonality cap improving n/(n + 2) to cenv
n (c2
2


Speciel [11] introduced a planar trace identity for the self-commutator [M ∗ , M ] of M u = zu on
H01 (Ω) (linked in [11, Remark 6] to the Berger–Shaw theorem [3]), proving
2mk
4πk
·
≤ λk ,
4mk − λk A

whence

λk ≥

2 4πk
·
3 A

(5)

for every planar open set. Most recently, Wang and Xie [13] combined coordinate commutator
identities [5, 7] with a coupled scalar–vector Fourier projection inequality to obtain Cnnew for all
n ≥ 2 (C2new ≈ 0.681188, C3new ≈ 0.748347, C4new ≈ 0.792643, etc.). For higher-order polyharmonic
operators (−∆)m (m ≥ 2), note that the elementary Courant–Fischer and Jensen power-lifting
(m)
(1)
inequality λk (Ω) ≥ (λk (Ω))m (Proposition 3.1) immediately converts any m = 1 individual
(m)
(m)
prefactor Cn < 1 into λk ≥ Cnm Wk . While this already improves Levine–Protter for low orders
2
new
in higher dimensions (e.g., (C3 ) ≈ 0.5600 > 3/7 for the 3D clamped plate), any power-lifted
prefactor Cnm decays exponentially to zero as m → ∞, and in dimension n = 2 yields at most
(0.681188)2 ≈ 0.4640 (or (37/54)2 ≈ 0.4695 using our new Theorem 1.4(c)) for the clamped plate
(m = 2). No direct operator-theoretic mechanism yielding a uniform, non-vanishing prefactor in
m was previously known.

1.1

Statement of Main Theorems

We bridge polyanalytic Bergman space theory, all-dimension complex-structure hyponormality,
and three-density Fourier–commutator duality in four main theorems.
Theorem 1.1 (Polyanalytic Berger–Shaw Trace and Planar Polyharmonic Eigenvalue Bounds).
Let Ω ⊂ R2 be any open set of finite positive area A = |Ω| ∈ (0, ∞) and let m ≥ 1 be an integer.
(a) (Polyanalytic Berger–Shaw trace bound) If Ω is bounded with C ∞ boundary, then M u = zu
defines a bounded hyponormal operator on Hm (Ω) = (H0m (Ω), Qm ) whose self-commutator
Cm := [M ∗ , M ] ≥ 0 is trace class and satisfies
∞
X
mA
(m)
TrHm (Ω) [M , M ] =
aj
≤
,
π
∗

(6)

j=1

q
(m)
(m)
where aj = ⟨Cm ej , ej ⟩Hm ≥ 0 in the orthonormal eigenbasis ej = uj / λj . Equality
holds on every disk and annulus; on the unit disk D, the angular-momentum shift blocks
L+m
satisfy the exact rational identity ∥BL ∥2F = m L+2m
for all L ≥ 0.
(b) (Universal closed-form polyharmonic eigenvalue bound) For every open set Ω ⊂ R2 of finite
positive area (with no boundary regularity or boundedness hypothesis), every m ≥ 2, and
every k ≥ 1,
!−m

m
−(1−1/m)
4πk
1
−
e
(m)
,
cPB
.
(7)
λk (Ω) ≥ cPB
2,m
2,m := 1 +
|Ω|
m−1
(c) (Strict monotonicity and non-vanishing transcendental limit) The map m 7→ cPB
2,m is strictly
increasing for all real m > 1 and converges as m → ∞ to
lim cPB
m→∞ 2,m

−1 −1

= ee

= 0.5314636053 . . . >

1
.
2

(8)

−1/2 )−2 > 0.514997 improves
In particular, for the planar clamped plate (m = 2), cPB
2,2 = (2−e
PB
the Levine–Protter bound 1/3 by +54.50%; for m = 3, c2,3 > 0.520332 improves 1/4 by
e−1 −1
+108.13%; and for general m ≥ 2, the multiplicative ratio (m + 1)cPB
2,m ∼ (m + 1)e
diverges linearly to +∞.

3


Theorem 1.2 (All-Dimension Polyharmonic Envelope and Non-Monotonic Phase Transition).
Let n ≥ 2, let m ≥ 1 be an integer, and set q := n/(2m) > 0. For every open set Ω ⊂ Rn of finite
positive measure and every k ≥ 1, the Dirichlet eigenvalues of (−∆)m on H0m (Ω) satisfy
(m)

(m)

λk (Ω) ≥ cenv (q) Wk

(Ω),

cenv (q) := max
a>1


a−1
Jq (a)

1/q
>

q
,
q+1

(9)

q

−a
1
where J1 (a) = a ln a + 12 and Jq (a) = aq−1
+ q+1
for q ̸= 1. Viewed as a function of real q ∈ (0, ∞):

(a) (Exact q → 0+ limit) Unlike the classical Levine–Protter prefactor q/(q + 1) → 0, the
universal envelope satisfies limq→0+ cenv (q) = e−1 = 0.36787944 . . ..
(b) (Certified non-monotonicity) The map q 7→ cenv (q) is strictly non-monotonic on (0, ∞): in
particular, cenv (1/6) < 0.3445 < 0.349245 < cenv (1/10) < e−1 .

Theorem 1.3 (All-Dimension n2 -Pair Complex-Structure Hyponormality). Let n ≥ 2, m ≥ 1,
and let Ω ⊂ Rn be any bounded open set. For every unordered coordinate pair 1 ≤ α < β ≤ n, set
zαβ := xα + ixβ and Mαβ u := zαβ u on Hm (Ω) = (H0m (Ω), Qm ). Then every Mαβ is bounded and
∗ , M ] ≥ 0 on H (Ω)). Summing over all n pairs yields
hyponormal ([Mαβ
m
αβ
2
(m)
aj :=

∞
X

1

ℓ=1

λj

(m)

+

1
(m)

λℓ

!
(m)
(m) 
λℓ − λj

n
X

|⟨xα uj , uℓ ⟩|2 ≥ 0

(∀j ≥ 1).

(10)

α=1
(1)

The dimensional threshold n ≥ 2 is sharp: for n = 1, m = 1 on Ω = (0, π), a2 = −1/2 < 0.
Theorem 1.4 (Three-Density Coupled Fourier Projection and Improved Dirichlet Constants).
Let m = 1 (Dirichlet Laplacian −∆) on an arbitrary open set Ω ⊂ Rn (n ≥ 2) of finite positive
measure.
(a) (All-dimension three-density
improvement)
Retaining
the
√
R
R normalized spectral energy density
P
τ (η) = (ΛMΩ )−1 kj=1 λj |b
uj ( Λη)|2 subject to Rn τ = Rn |η|2 f strictly improves the Wang–
Xie [13] individual coefficient Cnnew in every dimension n = 2, . . . , 10 (Table 2).
(b) (Exact (ρ, γ) unification of
R Speciel and Wang–Xie in 2D) Let ρ := mk /λk ∈ (1/4, 1] and
γ := Ik /(kλk ) where Ik = R2 Gk (ξ) dξ is the projected-gradient commutator integral. Then
0 ≤ γ ≤ min(1 − ρ, 3ρ − 1) and Speciel’s trace bound refines to the exact two-parameter
coupling
λk
2ρ
2ρ
≥
≥
.
(11)
Wk
(ρ + γ)(3ρ − γ)
4ρ − 1
(c) (Planar Dirichlet constant 37/54) Coupling (5) for ρ ≤ ρ0 := 37/40 with the three-density
Fourier bound for ρ ≥ 37/40 proves that for every finite-measure open set Ω ⊂ R2 and every
k ≥ 1,
37 4πk
4πk
λk (Ω) ≥
·
= 0.68518518 . . . ·
,
(12)
54 |Ω|
|Ω|
strictly surpassing both Speciel (2/3 = 36/54) and Wang–Xie (0.681188).

2

Polyanalytic Berger–Shaw Traces and Planar Polyharmonic
Bounds

Identify R2 ∼
= C via z = x + iy, with Wirtinger derivatives ∂z̄ = 12 (∂x + i∂y ) and ∂z = 12 (∂x − i∂y ),
so that −∆ = −4∂z ∂z̄ .

4


(m)

Table 1: Planar polyharmonic individual Weyl prefactors λk (Ω)/(4πk/|Ω|)m (Theorem 1.1, C01)
compared with Levine–Protter [6], min–max power-lifting (37/54)m from Theorem 1.4(c), and the
scalar energy envelope cenv (1/m) (Theorem 1.2, C02).
Order m

1
Levine–Protter m+1

Power-lift (37/54)m

Envelope cenv (1/m)

New cPB
2,m (cert.)

Gain vs. LP

Gain vs. (37/54)m

2 (clamped plate)
3 (triharmonic)
4 (quadharmonic)
5
6
8
10
20
100
∞ (limit)

0.333333
0.250000
0.200000
0.166667
0.142857
0.111111
0.090909
0.047619
0.009901
0

0.469479
0.321680
0.220410
0.151022
0.103478
0.048581
0.022808
5.20 × 10−4
2.84 × 10−17
0

0.416995
0.371621
0.353165
0.346136
0.344261
0.346031
0.349302
0.358487
0.366032
e−1 = 0.367879

0.51499755
0.52033275
0.52305964
0.52471411
0.52582458
0.52722094
0.52806311
0.52975707
0.53112130
−1
ee −1 = 0.53146360

+54.50%
+108.13%
+161.53%
+214.83%
+268.08%
+374.50%
+480.87%
+1012.49%
+5264.33%
+∞

+9.70%
+61.75%
+137.31%
+247.44%
+408.15%
+985.24%
+2215.27%
> 103 ×
> 1016 ×
+∞

2.1

Polyanalytic Bergman–Sobolev Intertwining and Cauchy–Pompeiu Multicyclicity

Lemma 2.1 (Polyharmonic Wirtinger Isometry). For every open set Ω ⊂ C, every integer m ≥ 1,
and every u ∈ H0m (Ω),
∥u∥2Hm := Qm (u, u) = 4m ∥∂z̄m u∥2L2 (Ω) .
(13)
Consequently, Um : Hm (Ω) → L2 (Ω) defined by Um u := 2m ∂z̄m u is a linear isometry whose closed
range Wm (Ω) := Ran(Um ) has orthogonal complement

Vm (Ω) := Wm (Ω)⊥ = f ∈ L2 (Ω) : ∂zm f = 0 in D′ (Ω) ,
the conjugate m-polyanalytic Bergman space on Ω.
i
m ∂ m u(ξ)|2 =
Proof. For u ∈ Cc∞ (Ω) extended by zero to R2 , ∂d
u(ξ), hence |2\
z̄ u(ξ) = 2 (ξ1 + iξ2 )b
z̄
2m
2
2m
2
∞
|ξ1 + iξ2 | |b
u(ξ)| = |ξ| |b
u(ξ)| . Plancherel’s theorem yields (13) on Cc (Ω), and density extends
it to H0m (Ω). Because Um is an isometry
on a Hilbert space, Wm (Ω) is closed. For f ∈ L2 (Ω),
R
m
f ⊥ WRm (Ω) holds if and only if Ω f ∂z̄ u dA = 0 for all u ∈ Cc∞ (Ω), which is equivalent to
(−1)m Ω f ∂zm u dA = 0 for all u ∈ Cc∞ (Ω), i.e., ∂zm f = 0 in D′ (Ω).

Assume now that Ω ⊂ C is bounded. Since ∂z̄ (z) = 0, the Leibniz rule gives ∂z̄m (zu) = z ∂z̄m u for
every u ∈ Cc∞ (Ω), and hence by density for every u ∈ H0m (Ω). Thus M u := zu defines a bounded
operator on Hm (Ω) with ∥M u∥Hm = ∥zUm u∥L2 (Ω) ≤ (supΩ |z|)∥u∥Hm and Um M = Mz Um , where
Mz denotes multiplication by z on L2 (Ω). Because Wm (Ω) is invariant under Mz , its orthogonal
complement Vm (Ω) is invariant under Mz∗ = Mz̄ (directly, ∂zm (z̄f ) = z̄∂zm f = 0). Writing
Nm := Mz̄ |Vm (Ω) and Bm : Wm (Ω) → Vm (Ω) for Bm g := ProjVm (z̄g), the block decomposition of
the normal operator Mz̄ on L2 (Ω) = Vm (Ω) ⊕ Wm (Ω) reads


Nm
Bm
Mz̄ =
−1 )∗ .
0 (Um M Um
Normality [Mz̄∗ , Mz̄ ] = 0 yields the exact block identities
∗
∗
[Nm
, Nm ] = Bm Bm
≥ 0,

−1
∗
Um [M ∗ , M ]Um
= Bm
Bm ≥ 0.

(14)

Hence both M on Hm (Ω) and Nm on Vm (Ω) are hyponormal, and their nonnegative selfcommutators have identical traces in [0, ∞]:
∗
∗
∗
TrHm (Ω) [M ∗ , M ] = Tr(Bm
Bm ) = Tr(Bm Bm
) = TrVm (Ω) [Nm
, Nm ].

(15)

Lemma 2.2 (Self-Contained Cauchy–Pompeiu Rational m-Multicyclicity). Let D ⊂ C be a
bounded open set with C ∞ boundary. Then the linear span

Rm (D) := span z j (z̄ − w̄)−1 : 0 ≤ j ≤ m − 1, w ∈ C \ D
5


is dense in Vm (D). Consequently, Nm = Mz̄ |Vm (D) is rationally m-multicyclic with generating set
{1, z, . . . , z m−1 } and spectrum σ(Nm ) ⊂ D, and
∗
TrHm (D) [M ∗ , M ] = TrVm (D) [Nm
, Nm ] ≤

m|D|
.
π

(16)

Proof. For every w ∈ C \ D, the function (z̄ − w̄)−1 is smooth, bounded, and antiholomorphic on
D, so multiplication by (z̄ − w̄)−1 preserves Vm (D) and provides a bounded two-sided inverse to
Nm − w̄I; hence σ(Nm ) ⊂ D and Rm (D) ⊂ Vm (D).
Now suppose h ∈ Vm (D) is orthogonal in L2 (D) to Rm (D), meaning
Z
h(z)
D

z̄ j
dA(z) = 0
z−w

(∀ 0 ≤ j ≤ m − 1, ∀ w ∈ C \ D).

(17)

m−1

w̄
Consider the fundamental kernel Em (w) := π(m−1)!w
on C \ {0}. Since Em ∈ L1loc (C) (as
|Em (w)| = O(|w|m−2 ) for m ≥ 1) and for every 1 ≤ r ≤ m − 1 the function w̄r /w is locally
bounded near 0 with weak derivative ∂w̄(w̄r /w) = rw̄r−1 /w, induction on r together with the
1
m E = δ in D ′ (C). Define the convolution
classical Cauchy–Pompeiu identity ∂w̄ πw
= δ0 gives ∂w̄
m
0
u := Em ∗ (h1D ):
Z
1
(w̄ − z̄)m−1
u(w) =
h(z)
dA(z).
π(m − 1)! D
w−z

Because h1D ∈ L2 (C) is compactly supported and Em ∈ L1loc (C), Young’s convolution inequality
m u = h1 in D ′ (C). For every w ∈ C \ D, expanding (w̄ − z̄)m−1 =
yields
∈ L2loc (C) with ∂w̄
D
Pm−1 um−1
m−1−j (−z̄)j and invoking (17) yields u(w) = 0. Therefore supp(u) ⊂ D is compact,
w̄
j=0
j
m u(ξ)| ∈ L2 (R2 ) implies (1 +
m
so u ∈ L2 (R2 ). Taking Fourier transforms, |∂d
w̄ u(ξ)| = (|ξ|/2) |b
b ∈ L2 (R2 ), i.e., u ∈ H m (R2 ) with supp(u) ⊂ D. Because D has compact C ∞ boundary,
|ξ|2 )m/2 u
every u ∈ H m (R2 ) supported in D belongs to H0m (D) (by local boundary flattening and inward
translation). Thus h = 2−m Um u ∈ Wm (D) = Vm (D)⊥ . Since h ∈ Vm (D) ∩ Vm (D)⊥ , we conclude
h = 0, proving density of Rm (D) in Vm (D).
Consequently, Nm is a rationally m-multicyclic hyponormal operator with spectrum σ(Nm ) ⊂
D. By the Berger–Shaw theorem [3, Theorem 1],
∗
TrVm (D) [Nm
, Nm ] ≤

m
m
m|D|
Area(σ(Nm )) ≤
Area(D) =
,
π
π
π

as Area(∂D) = 0 for a C ∞ boundary. Combining with (15) proves (16).
Proposition 2.3 (Exact All-m Equality on Disks and Annuli via Jacobi Telescoping). For every
integer m ≥ 1:
L
(a) On the unit disk D (|D| = π), decomposing A2m (D) = L≥−(m−1) HL by angular momentum
eiLθ , the shift blocks BL : HL → HL+1 of Mz satisfy the exact closed-form identity
∥BL ∥2F = m

L+m
L + 2m

(∀ m ≥ 1, ∀ L ≥ 0),

(18)

and consequently TrHm (D) [M ∗ , M ] = limN →∞ ∥BN ∥2F = m = m|D|
π .
(b) On every annulus Ar0 = {z ∈ C : r0 < |z| < 1} (0 < r0 < 1), TrHm (Ar0 ) [M ∗ , M ] =
m(1 − r02 ) =

m|Ar0 |
π .

6


Proof. Because Mz maps HL into HL+1 orthogonally across distinct L, we have [Mz∗ , Mz ]|HL =
∗
BL∗ BL − BL−1 BL−1
≥ 0 (with B−m = 0 on D), so the partial traces telescope identically:
N
−1
X


Tr [Mz∗ , Mz ]|HL = ∥BN −1 ∥2F

(on D),

L=−(m−1)
N
−1
X


Tr [Mz∗ , Mz ]|HL = ∥BN −1 ∥2F − ∥B−N −1 ∥2F

(on Ar0 ).

L=−N

For part (a), fix L ≥ 0. Every f ∈ HL hasR the form f (reiθ ) = rL p(r2 )eiLθ withRdeg(p) ≤ m − 1.
1
1
Setting t := r2 ∈ [0, 1] gives ∥f ∥2L2 (D) = π 0 tL |p(t)|2 dt and ∥Mz f ∥2L2 (D) = π 0 tL+1 |p(t)|2 dt.
Under the affine change x = 2t − 1 ∈ [−1, 1], the weight tL dt becomes 2−L−1 (1 + x)L dx, whose
(0,L)
orthonormal polynomials are the normalized Jacobi polynomials {pr (x)}m−1
r=0 . By the classical
(α,β)
three-term recurrence for Jacobi polynomials Pr
(x) at (α, β) = (0, L), the diagonal expectation
of x is
L2
⟨x pr(0,L) , pr(0,L) ⟩ =
(2r + L)(2r + L + 2)
(interpreted as 0 for L = 0, the Legendre case). Since t = (1 + x)/2, summing over r = 0, . . . , m − 1
telescopes in r:

m−1
m−1 
X
m L2 X
1
1
2
(0,L) (0,L)
∥BL ∥F =
⟨t pr , pr ⟩ =
+
−
2
4
2r + L 2r + L + 2
r=0
r=0


m L2 1
1
m
mL
L+m
=
+
−
=
+
=m
.
2
4 L L + 2m
2
2(L + 2m)
L + 2m
(The inductive algebraic step is formally checked in Lean 4.36.0 as jacobi telescoping step,
and C03 independently confirms (18) via exact rational Gram inversions for m ≤ 4, L ≤ 6.) Letting
L → ∞ gives Tr[M ∗ , M ] = m = m|D|/π.
2
2
For part (b) on Ar0 , for every L ∈ Z the basis {tj }m−1
j=0 of HL (in t = r ∈ [r0 , 1] with
R
1
L+i+j dt. Changing basis to
weight tL dt) yields ∥BL ∥2F = Tr(GL+1 G−1
L ) where (GL )ij = r2 t
0

−1
{(L(1 − t))j }m−1
j=0 (which leaves Tr(GL+1 GL ) invariant) and substituting t = 1 − u/L with L > 0,
e L and M
fL by
define G
Z L(1−r2 )
Z L(1−r2 )


0
0
u L
u L+1
i+j
e
f
(GL )ij :=
u
1−
du,
(ML )ij :=
ui+j 1 −
du,
L
L
0
0
R
fL G
e −1 ). Since 0 ≤ (1−u/L)L ≤ e−u on [0, L(1−r2 )] and ∞ ui+j+1 e−u du =
so that ∥BL ∥2F = Tr(M
0
L
0
e L → H and M
fL = G
eL −
(i + j + 1)! < ∞, the dominated convergence theorem gives G
R
2)
L(1−r
1
0
ui+j+1 (1 − u/L)L du → H entrywise as L → +∞, where Hij = (i + j)! is the
L 0
positive-definite (hence invertible) m × m Laguerre moment matrix. By continuity of mafL G
e −1 ) → Tr(Im ) = m. Symmetrically, for L = −K − 1
trix inversion at H, ∥BL ∥2F = Tr(M
L
2
(K → +∞), changing basis to {(K(t/r02 − 1))j }m−1
j=0 and substituting t = r0 (1 + u/K) (noting (1 + u/K)−K ≤ (1 + u/2)−2 for K ≥ 2 and (1 + u/K)−K → e−u ), dominated converb K → H and M
cK → r2 H, whence ∥B−K−1 ∥2 = Tr(M
cK G
b −1 ) → mr2 . Therefore
gence gives G
0
0
F
K
Tr[M ∗ , M ] = limN →∞ (∥BN −1 ∥2F − ∥B−N −1 ∥2F ) = m(1 − r02 ) = m|Ar0 |/π.

2.2

Double-Commutator Identity, Universal Fourier-Trace Bound, and Bathtub Proof

2
Let D ⊂ R2 be bounded with C ∞ boundary, and let {uj }j≥1 ⊂ H0m (D) be real-valued
q L (m)

orthonormal eigenfunctions of (−∆)m with eigenvalues 0 < λ1

(m)

≤ λ2

≤ · · · . Set ej := uj /

(m)

(an orthonormal basis of Hm (D)), cjℓ := ⟨zuj , uℓ ⟩L2 (D) , and djℓ := (λℓ
7

(m)

− λj

(m)

λj

)|cjℓ |2 = −dℓj .


Lemma 2.4 (Polyharmonic Commutator Identities). For every j ≥ 1, the diagonal entries
(m)
aj = ⟨Cm ej , ej ⟩Hm ≥ 0 satisfy
!
∞
X
1
1
(m)
aj =
+ (m) djℓ ,
(19)
(m)
λj
λℓ
ℓ=1
Z
∞
X
2
m−1
2
|ξ|2m−2 |b
uj (ξ)|2 dξ.
(20)
djℓ = 2m ⟨(−∆)
uj , uj ⟩L2 (D) = 2m
R2

ℓ=1
(m)

Proof. Since M uj = zuj ∈ H0m (D) and (−∆)m uℓ = λℓ uℓ , we have
v
v
u (m)
u (m)
u λj
u
λ
(m) (m) −1/2
∗
ℓ
⟨M ej , eℓ ⟩Hm = (λj λℓ )
Qm (zuj , uℓ ) = t (m) cjℓ ,
⟨M ej , eℓ ⟩Hm = t (m) cjℓ .
λj
λℓ
Parseval’s identity in Hm (D) yields
(m)
aj = ∥M ej ∥2Hm − ∥M ∗ ej ∥2Hm =

∞
X

λℓ

ℓ=1

λj

(m) !

(m)
(m)

−

λj

2

|cjℓ | =

(m)

λℓ

∞
X

1

ℓ=1

λj

(m)

+

!

1
(m)

λℓ

djℓ ,

proving (19). For (20), write |cjℓ |2 = |⟨x1 uj , uℓ ⟩|2 + |⟨x2 uj , uℓ ⟩|2 (as uj , uℓ are real-valued). Since
xα uj ∈ H0m (D), expanding in {uℓ } gives
∞
X

djℓ =

2
X

(m)

Qm (xα uj , xα uj ) − λj


∥xα uj ∥2L2 .

α=1

ℓ=1

m
2 u (ξ) = −∂ 2 u
In Fourier space, x[
bj (ξ) and x[
α uj (ξ) = i∂ξα u
α j
ξα bj (ξ). Because uj ∈ H0 (D) is
(m)

compactly supported, u
bj is smooth and x2α uj ∈ H0m (D), so Qm (uj , x2α uj ) = λj

∥xα uj ∥2L2 .

Applying Plancherel and the pointwise identity |∂ξα ψ|2 + Re(ψ ∂ξ2α ψ) = 12 ∂ξ2α (|ψ|2 ), followed
by two integrations by parts in ξ (justified via smooth radial cutoffs χR (ξ) = χ(ξ/R) since
|ξ|2m |b
uj |2 , |ξ|2m |∂ξα u
bj |2 ∈ L1 (R2 )), gives
Z

1
(m)
Qm (xα uj , xα uj ) − λj ∥xα uj ∥2L2 =
∂ξ2α (|ξ|2m ) |b
uj (ξ)|2 dξ.
2 R2
Summing over α ∈ {1, 2} replaces ∂ξ2α (|ξ|2m ) by the radial Laplacian ∆ξ (|ξ|2m ) = 4m2 |ξ|2m−2 in
R2 (more generally 2m(2m + n − 2)|ξ|2m−2 in Rn ). Dividing by 2 yields (20).
Proof of Theorem 1.1. Part (a) is Lemma 2.2 and Proposition 2.3. For part (b), assume first that
(m)
Ω = D is bounded with C ∞ boundary and fix k ≥ 1 with Λ := λk (D). Summing (19) and (20)
over 1 ≤ j ≤ k, all internal terms 1 ≤ j, ℓ ≤ k cancel by antisymmetry djℓ = −dℓj , while every
1
1
cross term j ≤ k < ℓ satisfies djℓ ≥ 0 and (m)
+ (m)
> Λ1 . Combined with (16), this yields
λj

k
X
X
mA
(m)
≥
aj
=
π
j=1

j≤k<ℓ

1
(m)

λj

+

1
(m)

λℓ

!

λℓ

Z
1 X
2m2
djℓ ≥
djℓ =
|ξ|2m−2 Fk (ξ) dξ, (21)
Λ
Λ R2
j≤k<ℓ

P
A
A
where Fk (ξ) := kj=1 |b
uj (ξ)|2 . Let MD := (2π)
2 = 4π 2 , and define the radialized normalized
density f : (0, ∞) → [0, 1] via u := |ξ|2m /Λ:
Z 2π

1
f (u) :=
Fk (Λu)1/(2m) (cos θ, sin θ) dθ.
2πMD 0
We verify two simultaneous constraints on f :
8


1. Pointwise energy-orthogonality envelope: For any ξ =
̸ 0, set Eξ (x) := (2π)−1 e−ix·ξ and qξ :=
Pk
bj (ξ)uj ∈ H0m (D). Bessel’s inequality gives Fk (ξ) = ∥qξ ∥2L2 (D) ≤ ∥Eξ ∥2L2 (D) = MD .
j=1 u
Moreover, define the local m-th order differential operator Dm by Dm v := (−∆)m/2 v if m is
even and Dm v := ∇(−∆)(m−1)/2 v if m is odd, with corresponding unit-modulus plane-wave
field Φξ := Eξ (even m) or Φξ := −i(ξ/|ξ|)Eξ (odd m). Because qξ ∈ H0m (D), integration
by parts m times incurs zero boundary terms and yields
|ξ|m Fk (ξ) = ⟨Dm qξ , Φξ ⟩L2 (D)
≤ ∥Dm qξ ∥L2 (D) ∥Φξ ∥L2 (D) =

q
p
Qm (qξ , qξ ) MD ≤ ΛFk (ξ) MD ,

(22)

p
Pk
(m)
uj (ξ)|2 ≤ ΛFk (ξ). Dividing by Fk (ξ) yields Fk (ξ) ≤
since Qm (qξ , qξ ) =
j=1 λj |b
MD min(1, Λ/|ξ|2m ), whence 0 ≤ f (u) ≤ min(1, 1/u) for all u > 0.
Λ
2. Universal Fourier-trace bound: Substituting r = (Λu)1/(2m) (r2m−1 dr = 2m
du) into the
right-hand side of (21) gives
Z
Z ∞
Z ∞
AΛ
2m−2
2m−1
2m
f (u) du.
|ξ|
Fk (ξ) dξ = 2πMD
r
f (r /Λ) dr =
4πm 0
R2
0

Inserting this into (21) and cancelling mA
π from both sides yields the m-independent universal
constraint
Z ∞
f (u) du ≤ 2.
(23)
0

Now evaluate the mass integral k =
(m)

Wk
Λ

!1/m
=

R

1
1/m u1/m−1 du, we obtain
R2 Fk (ξ) dξ: using r dr = 2m Λ

1
4πk
=
m
AΛ1/m

Z ∞

1

f (u) u m −1 du.

(24)

0

1

For every m ≥ 2, the weight u m −1 is strictly decreasing on (0, ∞). By the bathtub principle,
maximizing (24) over measurable 0 ≤ f (u) ≤ min(1, 1/u) subject to (23) saturates the upper
RR
envelope on (0, R] where 0 min(1,
du = 2: namely f ∗ (u) = 1 on (0, 1] (consuming 1) and
R e 1/u)
∗
−1
f (u) = 1/u on (1, e] (consuming 1 u du = 1). Evaluating (24) at f ∗ (u) = min(1, 1/u)1(0,e] (u)
gives
!
Z
Z
(m) 1/m
Wk
1 e 1 −2
1 − e−(1−1/m)
1 1 1 −1
m
≤
u
du +
u m du = 1 +
.
Λ
m 0
m 1
m−1
Raising both sides to the (−m)-th power proves (7) for every smooth bounded open set D ⊂ R2 .
To pass to an arbitrary open set Ω ⊂ R2 of finite positive area, let φ ∈ C ∞ (Ω) be a smooth
proper exhaustion function on Ω. By Sard’s theorem, there exists a strictly increasing sequence of
regular values cr ↑ +∞ such that each sublevel
is a bounded open set
S set Ωr := {x ∈ Ω : φ(x) < cr } S
with compact C ∞ boundary, Ωr ⋐ Ωr+1 , r Ωr = Ω, and |Ωr | ↑ |Ω|. Since r Cc∞ (Ωr ) = Cc∞ (Ω)
(m)
(m)
is a form core for Qm on H0m (Ω), the min–max principle implies λk (Ωr ) ↓ λk (Ω). Passing to
the limit r → ∞ in (7) on Ωr establishes (7) on Ω.
−(1−x)
Finally, we prove part (c). Set x := 1/m ∈ (0, 1) and ϕ(x) := 1−e1−x , so that ln cPB
2,m = −g(x)
where

ln 1 + xϕ(x)
g(x) :=
.
x
e
As x → 0+ , ϕ(x) → 1 − e−1 , hence g(x) → 1 − e−1 and cPB
2,m → e

−1 −1

, proving (8). To prove

strict monotonicity for all m > 1, we show g ′ (x) > 0 on (0, 1). For every y > 0, ln(1 + y) < y(2+y)
2(1+y)

9


2

y
(equality at y = 0, and the derivative of the difference is 2(1+y)
2 > 0). Setting y = xϕ(x) > 0
yields


2
xϕ(x) + x2 ϕ′ (x)
1
x2
2 ′
′
x g (x) =
ϕ (x) − ϕ(x)
.
− ln 1 + xϕ(x) >
1 + xϕ(x)
1 + xϕ(x)
2

Putting u := 1 − x ∈ (0, 1), direct differentiation yields


1
2u2 ϕ′ (x) − ϕ(x)2 = 2 1 − (1 + u)e−u − (1 − e−u )2 = 1 − 2ue−u − e−2u =: h(u).
2
Since h(0) = 0 and h′ (u) = 2e−u (u − 1 + e−u ) > 0 for all u > 0, we have h(u) > 0 for all u > 0.
−g(1/m) is strictly increasing for all real m > 1.
Therefore g ′ (x) > 0 on (0, 1), and cPB
2,m = e
Remark 2.5 (Clamped-Disk Verification). In test adversarial.py (test 04) we compute the
first 30 exact clamped-plate eigenvalues of the unit disk D (roots of Jν (µ)Iν′ (µ) − Iν (µ)Jν′ (µ) = 0,
(2)
(2)
(2)
λ = µ4 ) and confirm λk (D)/(16k 2 ) ≥ 1.474 > cPB
≈ 6.523
2,2 > 1/3 across all k, with λ1 /W1
(2)

(2)

and λ50 /W50 ≈ 1.475.

3

All-Dimension Polyharmonic Envelope and Non-Monotonic
Transition

In arbitrary dimension n ≥ 2 and for every integer polyharmonic order m ≥ 1, the local integrationby-parts estimate (22) extends verbatim to Ω ⊂ Rn with MΩ := V /(2π)n , yielding the pointwise
energy-orthogonality envelope 0 ≤ Fk (ξ) ≤ MΩ min(1, Λ/|ξ|2m ).
Proof of Theorem 1.2. Set q := n/(2m) > 0, and let
Z


1
f (u) :=
Fk (Λu)1/(2m) θ dσ(θ) ∈ 0, min(1, 1/u)
n−1
MΩ |S
| S n−1
be the spherical average of the normalized Fourier density at u = |ξ|2m /Λ. In polar coordinates,
1
rn−1 dr = 2m
Λq uq−1 du and |S n−1 | = nωn , so
!
Z ∞
Z ∞
(m) q
(m)
Wk
mk
k
q−1
q−1
S :=
=
=
q
f
(u)
u
du,
q
u
f
(u)
u
du
=
S ≤ S.
Λ
MΩ ωn Λq
Λ
0
0
Hence, for every a > 1,
Z ∞
Z a
q−1
(a − 1)S ≤ q
(a − u)f (u) u
du ≤ q
(a − u) min(1, 1/u) uq−1 du =: Jq (a).
0

0

Direct integration splits (0, a) at u = 1:
Z 1
Jq (a) = q

(a − u)uq−1 du + q

0

Z a

(a − u)uq−2 du =

1


a ln a + 1 ,
2


aq −a
q−1

1
+ q+1
,

q = 1,
q ̸= 1.

(m)

Rearranging gives Λ/Wk ≥ ((a − 1)/Jq (a))1/q for every a > 1, proving (9). Since replacing
min(1, 1/u) by 1 strictly increases Jq (a) to aq+1 /(q + 1) (whose maximum at a = (q + 1)/q yields
q/(q + 1)), we have cenv (q) > q/(q + 1) strictly for all q > 0.
q
1
For part (a) (limq→0+ cenv (q) = e−1 ), fix 0 < q < 1/3 so that Jq (a) = a−a
1−q + 1+q . For the
lower bound, choosing aq := e1/q gives aqq = e and

aq − 1
1 − e−1/q
−1/q
= (1 − q) ·
=
(1
−
q)
1
+
O(e
)
,
−1/q
Jq (aq )
1 − e · e−1/q + 1−q
1+q e
10


1/q
whence (aq − 1)/Jq (aq )
= (1 − q)1/q (1 + O(e−1/q ))1/q → e−1 as q → 0+ . For the upper bound,
q
1/q
write y := a > 1 (so a = y ) and rewrite
!
2
y − 1+q
Jq (a)
1
1 − 1/q
.
=
a−1
1−q
y −1
1/q
Jq (a)
2
2
1
If y ≤ 1+q
, then a−1
, so (a − 1)/Jq (a)
≤ (1 − q)1/q < e−1 . If y > 1+q
≥ 1−q
> 23 (as
q < 1/3), then y 1/q > (3/2)3 > 2, so y 1/q − 1 > 21 y 1/q and
2
y − 1+q

y 1/q − 1

< 2y

1−1/q

 1−1/q
3
<2
,
2

yielding


a−1
Jq (a)

1/q

 1−1/q !−1/q
3
1−2
−→ e−1
2

≤ (1 − q)1/q

(q → 0+ ).

Thus limq→0+ cenv (q) = e−1 .
For part (b) (certified non-monotonicity), at q = 1/10 evaluating the rational trial a = 762
in interval arithmetic (C02) yields cenv (1/10) > 0.349245. Conversely, at q = 1/6 we prove
cenv (1/6) < 0.3445 for all a > 1: setting M := (3445/10000)1/6 and x := a1/6 > 1, the inequality
(a − 1)/J1/6 (a) < M is equivalent to

P (x) :=

6M
1−
5


6M
6M
x +
x− 1+
<0
5
7
6

(∀x > 1).

Since 6M/5 > 1, P ′′ (x) = 30(1 − 6M/5)x4 < 0 on (0, ∞), so P is strictly concave with unique
1/5
global maximum at x∗ = M/(6M − 5)
. Certificate C02 verifies P (x∗ ) < −0.00839 < 0 in
env
mpmath.iv, rigorously establishing c (1/6) < 0.3445 < 0.349245 < cenv (1/10) < e−1 .
Proposition 3.1 (Comparison with Min–Max Power-Lifting and Combined All-(n, m) Bound).
For every open set Ω ⊂ Rn (n ≥ 2) of finite positive measure, every integer m ≥ 1, and every
k ≥ 1,
m
(m)
(1)
λk (Ω) ≥ λk (Ω) .
(25)
Consequently, combining (25) with Theorems 1.1, 1.2, and 1.4 yields:
WX )m strictly for every integer m ≥ 2 (Table 1:
m
(i) In dimension n = 2, cPB
2,m > (37/54) > (C2
+9.70% at m = 2, +61.75% at m = 3, +137.31% at m = 4).

(ii) In every dimension n ≥ 3,
(m)
λk (Ω)


 (m)
(3) m
env n
≥ max Cn
, c
Wk (Ω).
2m
(3)

In particular, power-lifting our certified C3 ≥ 0.749471 gives the sharpest known low-order
(3)
bounds in R3 —(C3 )2 ≥ 0.561708 > (C3WX )2 ≈ 0.5600 > cenv (3/4) ≈ 0.4828 > 3/7 for the
(3)
3D clamped plate (m = 2) and (C3 )3 ≥ 0.420984 > cenv (1/2) ≈ 0.4170 for m = 3—while
(3)
for every m ≥ 4 in R3 (cenv (3/8) > 0.382476 > 0.3155 ≈ (C3 )4 ) and every m ≥ 4 in
(3)
R4 (cenv (1/2) > 0.416994 > 0.3964 ≈ (C4 )4 ), Theorem 1.2 overtakes power-lifting and
dominates exponentially as m → ∞.

11


Proof. For every u ∈ H0m (Ω) with ∥u∥L2 (Ω) = 1, Jensen’s inequality applied to the probability meam
R
R
u(ξ)|2 dξ ≥ Rn |ξ|2 |b
sure |b
u(ξ)|2 dξ on Rn gives Qm (u, u) = Rn (|ξ|2 )m |b
u(ξ)|2 dξ
= Q1 (u, u)m .
m
1
Since H0 (Ω) ⊂ H0 (Ω), the Courant–Fischer min–max principle implies
m
(m)
(1)
m
λk (Ω) = min
max
Q
(u,
u)
≥
min
max
Q
(u,
u)
=
λ
(Ω)
.
m
1
k
m
E⊂H01 (Ω) u∈E
dim E=k ∥u∥2 =1

E⊂H0 (Ω) u∈E
dim E=k ∥u∥2 =1

(m)

Items (i) and (ii) follow immediately by substituting Wk
constants from C01, C02, C04, and C05.

4

All-Dimension

(1)

= (Wk )m and comparing the certified

n
2 -Pair Complex-Structure Hyponormality


(1)

Speciel’s planar proof [11] relies crucially on the nonnegativity aj ≥ 0 of the diagonal selfcommutator entries of M u = zu on H01 (Ω). We show that this positivity is not a two-dimensional
accident, nor restricted to m = 1: it holds in every dimension n ≥ 2 and for every polyharmonic
order m ≥ 1.
Proof of Theorem 1.3. Fix n ≥ 2, m ≥ 1, a bounded open set Ω ⊂ Rn , and an unordered
(αβ)
coordinate pair 1 ≤ α < β ≤ n. Write zαβ = xα + ixβ , ∂z̄
= 12 (∂α + i∂β ), and denote the
remaining (n − 2) coordinates by x⊥ with Fourier variable ξ⊥ ∈ Rn−2 and ζ = ξα + iξβ . Since
|ξ|2 = |ζ|2 + |ξ⊥ |2 , the binomial theorem gives

m  
m   X 
X
X
m
m
m−r
2ν
|ξ|2m =
|ζ|2r |ξ⊥ |2(m−r) =
|ζ|2r ξ⊥
,
r
r
ν
r=0

r=0

|ν|=m−r

 (m−r)!
where ν ∈ N0n−2 runs over multi-indices of length m−r with multinomial coefficient m−r
= ν! .
ν
By Plancherel’s theorem on Cc∞ (Ω) (and density in H0m (Ω)), the energy inner product on Hm (Ω)
decomposes identically as


m  
X
m r X
m−r
(αβ)
(αβ)
ν
ν
⟨u, v⟩Hm =
4
(∂z̄ )r ∂⊥
u, (∂z̄ )r ∂⊥
v L2 (Ω) .
(26)
r
ν
r=0

|ν|=m−r

(αβ)

Because ∂z̄ (zαβ ) = 0 and ∂γ (zαβ ) = 0 for every γ ∈
/ {α, β}, the operator Mαβ u := zαβ u
commutes with every differential monomial in (26):
(αβ) r ν
(αβ)
ν
) ∂⊥ (zαβ u) = zαβ (∂z̄ )r ∂⊥
u.

(∂z̄

Consequently, Mαβ is bounded on Hm (Ω), and for all u, v ∈ Hm (Ω),
∗
⟨Mαβ
u, v⟩Hm = ⟨u, zαβ v⟩Hm

=

X

(αβ) r ν
(αβ)
ν
) ∂⊥ u, (∂z̄ )r ∂⊥
v L2 (Ω)

cr,ν zαβ (∂z̄

r,ν

!1/2
≤

X

(αβ)
ν
cr,ν ∥zαβ (∂z̄ )r ∂⊥
u∥2L2

∥v∥Hm = ∥Mαβ u∥Hm ∥v∥Hm ,

r,ν
m r m−r
r 4
ν

∗ u∥
∗
> 0. Thus ∥Mαβ
Hm ≤ ∥Mαβ u∥Hm , proving [Mαβ , Mαβ ] ≥ 0.
q
(m)
∗ , M ]e , e ⟩
Now evaluate ⟨[Mαβ
≥
0
in
the
orthonormal
eigenbasis
e
=
u
/
λj . Exactly
j
j
αβ j j Hm
as in Lemma 2.4,
!
∞
X

1
1
(m)
(m) 
∗
2
2
⟨[Mαβ , Mαβ ]ej , ej ⟩Hm =
−
λ
|⟨x
u
,
u
⟩|
+
|⟨x
u
,
u
⟩|
≥ 0.
+
λ
α
j
j
ℓ
β
ℓ
j
ℓ
(m)
(m)
λ
λ
ℓ=1
j
ℓ

where cr,ν =


12


Summing over all n2 unordered pairs 1 ≤ α < β ≤ n, each coordinate γ ∈ {1, . . . , n} appears in
exactly (n − 1) ≥ 1 pairs (formalized in Lean 4.36.0 as pair count identity). Dividing by n − 1
proves (10).
≥ 2 is sharp, consider n = 1, m = 1 on Ω = (0, π) with uk (x) =
p Finally, to see that n
2/π sin(kx) and λk = k 2 . For k ̸= j with k+j odd, direct integration gives ⟨xuj , uk ⟩ = − π(k28jk
−j 2 )2
(and 0 for k + j even). Hence
(1)

aj

=

X
k≥1
k+j odd

k4 − j 4
64j 2 k 2
64
·
= 2
j 2 k2
π 2 (k 2 − j 2 )4
π

X
k≥1
k+j odd

k2 + j 2
.
(k 2 − j 2 )3

320
At j = 2, the k = 1 term alone contributes − 27π
2 ≈ −1.2008, and certificate C03 rigorously
(1)

bounds the positive odd tail k ≥ 3 to prove a2 ∈ [−0.5000011, −0.4999965] < 0 (exact value
(1)
−1/2). By contrast, test 05 verifies aj > 0 across the first ten modes of the 3D cube (0, π)3 .

5

Three-Density Fourier Projection and Dirichlet Bounds

We now specialize to the classical Dirichlet Laplacian (m = 1) on a bounded open set Ω ⊂
Rn (n ≥ 2), with the extension to general finite-measure open sets following immediately via
ΩR = P
Ω ∩ BR as in [13, Theorem 4.1]. Fix k ≥ 1, set Λ := λk (Ω), MΩ := |Ω|/(2π)n , p := n/2,
Σk := kj=1 λj = kmk , and Dk := kΛ − Σk ≥ 0.

5.1

The Three-Density System and Second Commutator Inequality

Following [13], define for ξ ∈ Rn the plane wave Eξ (x) := (2π)−n/2 e−ix·ξ , its projection qξ :=
P
Pk Eξ = kj=1 u
bj (ξ)uj , and the three nonnegative Fourier densities
Fk (ξ) := ∥qξ ∥22 =

k
X

|b
uj (ξ)|2 ,

Tk (ξ) := ∥∇qξ ∥22 =

j=1

k
X

λj |b
uj (ξ)|2 ,

Gk (ξ) := ∥Pk ∇qξ ∥22 ,

j=1

√
where Pk is the componentwise extension of Pk to L2 (Ω; Cn ). In normalized frequency η := ξ/ Λ
and t := |η|2 , define
√
√
√
Fk ( Λη)
Tk ( Λη)
Gk ( Λη)
f (η) :=
,
τ (η) :=
,
g(η) :=
.
MΩ
ΛMΩ
ΛMΩ
To make the derivation self-contained, we record the short direct proof of the coupled projection
inequality [13, Prop. 3.3] and integral identities [13, Prop. 3.2]: setting Yξ := −i(ξ/|ξ|)Eξ ∈
L2 (Ω; Cn ) (so ∥Yξ ∥22 = MΩ , Pk Yξ = −i(ξ/|ξ|)qξ , ∥Pk Yξ ∥22 = Fk (ξ), and ∥(I − Pk )Yξ ∥22 = MΩ −
Fk (ξ)), integration by parts on qξ ∈ H01 (Ω) gives
|ξ|Fk (ξ) = ⟨∇qξ , Yξ ⟩ = ⟨Pk ∇qξ , Pk Yξ ⟩ + ⟨(I − Pk )∇qξ , (I − Pk )Yξ ⟩,
and Cauchy–Schwarz on the two orthogonal summands yields
q
p


Fk (ξ)Gk (ξ) +
MΩ − Fk (ξ) Tk (ξ) − Gk (ξ) ,
|ξ|Fk (ξ) ≤
which normalizes directly to
√

t f (η) ≤

q
p


f (η) g(η) +
1 − f (η) τ (η) − g(η) ,

13

(27)


(α)

(α)

with 0 ≤ g ≤ τ ≤ f ≤ 1. Similarly, since ⟨∂α uj , ui ⟩ = 12 (λi − λj )aij (aij := ⟨xα ui , uj ⟩),
R
P
P
(α)
Plancherel’s identity gives Rn Gk (ξ) dξ = Ik := 14 nα=1 ki,j=1 (λi − λj )2 |aij |2 , and the commutator sum
n X
k
∞
X
X
(α)
nDk =
(Λ − λj )
(λi − λj )|aij |2
α=1 j=1

i=1

splits at i = k via the symmetrization identity (Λ − λj )(λi − λj ) + (Λ − λi )(λj − λi ) = (λi − λj )2
(Lean: commutator
symmetrization) into nDk = 2Ik + Bk with Bk ≥ 0, whence Ik ≤ n2 Dk .
R
Setting S := Rn f dη = ωn (Wk /Λ)p and ρ := mk /Λ ∈ (0, 1], these identities take the normalized
form
Z
Z
Z
Ik
t f (η) dη =
τ (η) dη = ρS,
g(η) dη =
S ≤ p(1 − ρ)S.
(28)
kΛ
Rn
Rn
Rn
Proposition 5.1 (Second Commutator Inequality and Exact (ρ, γ) Speciel Coupling). With
γ := Ik /(kΛ), the following hold for every bounded open set Ω ⊂ Rn (n ≥ 2) and every k ≥ 1:

(a) Two-sided commutator bound: 0 ≤ γ ≤ min p(1 − ρ), (p + 2)ρ − p .
(b) Planar P
(ρ, γ) refinement of Speciel’s
inequality: When n = 2 (p = 1), the weighted averages
1
1 P
α = 2k j≤k<ℓ λj djℓ and β = 2k j≤k<ℓ λℓ djℓ in [11, Lemma 5] evaluate explicitly to
α = mk +

Ik
= (ρ + γ)Λ,
k

β = 3mk −

Ik
= (3ρ − γ)Λ,
k

(29)

and yield (11).
P
(α)
Proof. Set wjℓ := (λℓ − λj ) nα=1 |ajℓ |2 for j ≤ k < ℓ. By the standard coordinate commutator
P
P∞
(α) 2
2
2 (α) 2
identities [1, 5], ∞
ℓ=1 (λℓ − λj )|ajℓ | = 1 and
ℓ=1 (λℓ − λj ) |ajℓ | = 4∥∂α uj ∥2 . Summing over
1 ≤ j ≤ k and 1 ≤ α ≤ n gives
X
wjℓ = nk,
j≤k<ℓ

X

(Λ − λj )wjℓ = nDk − 2Ik ≥ 0,

j≤k<ℓ

X

(λℓ − λj )wjℓ = 4Σk − 4Ik .

j≤k<ℓ

For every j ≤ k < ℓ, λj ≤ Λ ≤ λℓ implies (Λ − λj )wjℓ ≤ (λℓ − λj )wjℓ (formalized in Lean as
second commutator cross bound), whence nDk − 2Ik ≤ 4Σk − 4Ik , i.e., 2Ik ≤ 4Σk − nDk =
(n + 4)Σk − nkΛ. Dividing by 2kΛ yields
Pγ ≤ (p + 2)ρ − p, proving part (a).
P
For part (b) (n = 2), the two sums j≤k<ℓ (λℓ + λj )wjℓ = 8kmk and j≤k<ℓ (λℓ − λj )wjℓ =
4(kmk − Ik ) divide by 2k to give α + β = 4mk and β − α = 2(mk − Ik /k), solving uniquely to
Pk
(1)
8kmk
1
1
(29). Inserting (29) into the Cauchy–Schwarz estimate A
j=1 aj ≥ 2k( α + β ) = αβ (where
π ≥
Pk
(1)
j=1 aj ≤ A/π follows self-containedly from our Theorem 1.1(a) at m = 1 on smooth inner
exhaustions, as well as from [11, Proposition 2]) gives
λk
2ρ
≥
.
Wk
(ρ + γ)(3ρ − γ)
The exact polynomial factorization (4ρ − 1) − (ρ + γ)(3ρ − γ) = (1 − ρ − γ)(3ρ − 1 − γ) ≥ 0
(formalized in Lean 4.36.0 as speciel gamma factorization and speciel gamma dominance)
shows that part (a) implies (ρ + γ)(3ρ − γ) ≤ 4ρ − 1, establishing (11).

14


5.2

Exact Completing-the-Square Reduction and Affine-Majorant Secant Enclosure

In [13], the
relaxed (27) pointwise by substituting τ (η) ≤ f (η), discarding the integral
R authors
R
equality τ = tf . Retaining τ introduces a free Lagrange multiplier b > 0 on τ . Specifically, for
any real β < 0 and u1 > 0 with b := pu1 + β > 0 (all-dimension problem) or for fixed ρ ∈ (1/4, 1]
and any α < 0, b > 0, c > 0 (fixed-ρ problem), combining (28) yields
Z
Z tmax


S ≤
(A0 + αt)f (η) − b τ (η) − c g(η) dη ≤ ωn
L(t) ptp−1 dt,
(30)
Rn

0

where tmax := −A0 /α, with (A0 , α, b, c) = (1 + pu1 , β, pu1 + β, u1 ) in the ρ-free bound and
A0 (ρ) = 1 + c + (b − α − c)ρ in the fixed-ρ bound, and


L(t) :=
max
A(t)f − bτ − cg ,
A(t) := A0 + αt.
0≤g≤τ ≤f ≤1
(27)

Lemma 5.2 (Exact Completing-the-Square Inner Maximization). Fix t > 0, A ∈ R, b > 0, c > 0,
and f ∈ (0, min(1, 1/t)]. Define
2
ψ(t, f ) := c2 (1 − f )tf 2 − (1 − tf ) b + c(1 − f ) ,
and the two explicit closed-form branches
b(b + c)
tf 2 ,
b + c(1 − f )
√
2
p
ΦB (t, f ) := (A − b)f − cf
t f − (1 − f )(1 − tf ) .
ΦA (t, f ) := Af −

+

(31)
(32)

Then the exact maximum Φ(t, f ) := max(τ,g) (Af − bτ − cg) over all (τ, g) satisfying 0 ≤ g ≤ τ ≤ f
and (27) equals ΦA (t, f ) when ψ(t, f ) ≤ 0 and equals ΦB (t, f ) when ψ(t, f ) > 0. In all cases,
Φ(t, f ) ≤ ΦA (t, f ).
√
√
Proof. Set s := g ∈ [0, f ]. When f = 1, (27) forces g ≥ t and τ ≥ g ≥ t, so Φ(t, 1) =
A − (b + c)t = ΦA (t, 1).√Assume f ∈ (0, 1). Squaring (27) expresses the exact minimum admissible
2
2
τ for given s: √
for s ≥ tf , τmin (s)
√ = s (on which Af − (b + c)s decreases in s, so its maximum
occurs at s = tf ); for 0 ≤ s ≤ tf ,
√
√
√
( t f − f s)2
s2 − 2 t f 3/2 s + tf 2
2
τmin (s) = s +
=
.
1−f
1−f
Because b > 0, maximizing Af − bτ − cs2 over τ ∈ [τmin (s),
√ f ]3/2sets τp= τmin (s) subject to
the feasibility
constraint τmin (s)
p reduces to |s − t f | ≤ f (1 − f )(1 − tf ), i.e.,
√
√ ≤ f , which
s ∈ [s√lo , t f 3/2 ] where slo := ( t f 3/2 − f (1 − f )(1 − tf ))+ . Putting D := b + c(1 − f ) > 0 and
r := t f 3/2 (r2 = f · tf 2 ), the exact completing-the-square identity (formalized in Lean 4.36.0 as
phi A completing square) reads
b τmin (s) + cs2 −

b(b + c) 2 (Ds − br)2
tf =
≥ 0.
D
(1 − f )D

(33)

Thus Q(s) := Af − b τmin (s) √
− cs2 is strictly concave in s with global maximum ΦA (t, f ) attained
at s∗ := br/D ∈ (0, r] ⊂ (0, tf ]. In particular, Φ(t, f ) ≤ ΦA (t, f ) everywhere. We claim that
s∗ ≥ slo holds if and only if ψ(t, f ) ≤ 0:
p
 If r ≤ f (1 − f )(1 − tf ) (so the positive part truncates slo to 0), then s∗ > 0 = slo holds
automatically, and simultaneously tf 2 ≤ (1 − f )(1 − tf ) together with 0 < c(1 − f ) <
b + c(1 − f ) = D implies
c2 (1 − f )tf 2 ≤ c2 (1 − f )2 (1 − tf ) < D2 (1 − tf ),
so ψ(t, f ) < 0 (formalized in Lean 4.36.0 as s lo zero implies psi nonpos).
15


p
p
 If r > f (1 − f )(1 − tf ), then slo = r − f (1 − f )(1 − tf ) > 0, so s∗ ≥ slo is equivalent
p
)√
to r − s∗ = c(1−f
t f 3/2 ≤
f (1 − f )(1 − tf ), which upon squaring is equivalent to
D
ψ(t, f ) ≤ 0.
Therefore, when ψ(t, f ) ≤ 0, s∗ is feasible and Φ(t, f ) = ΦA (t, f ); when ψ(t, f ) > 0, s∗ < slo so
strict concavity forces the maximum to the left boundary s = slo (where τmin (slo ) = f ), giving
Φ(t, f ) = ΦB (t, f ).
Lemma 5.3 (Rigorous O(1/Nt2 ) Affine-Majorant Secant Enclosure). Fix any subinterval [tL , tR ] ⊂
[0, tmax ] with tL < tR , and partition [0, min(1, 1/tL )] into three pairwise-disjoint t-independent
regions:

A := f ∈ [0, min(1, 1/tL )] : ψ(tL , f ) ≤ 0 ,

B1 := f ∈ [0, min(1, 1/tL )] : ψ(tL , f ) > 0 and tR f ≤ 1 ,

B0 := f ∈ [0, min(1, 1/tL )] : ψ(tL , f ) > 0 and tR f > 1 .
For every f ∈ [0, min(1, 1/tL )] and every t ∈ [tL , tR ], define a single affine function of t:
 If f ∈ A, set

M (t, f ) := MA (t, f ) := (A0 + αt)f −

b(b + c)
f 2 t.
b + c(1 − f )

p
√
 If f ∈ B1 , put v(t) := ( t f √− (1 − f )(1 − tf ))+ (well-defined on [tL , tR ] since tf ≤ tR f ≤
1−f
1) and mv (f ) := 2√ft + 2f√1−t
> 0, and set
f
R

L


(1)
M (t, f ) := MB (t, f ) := (A0 − b + αt)f − cf v(tL )2 + 2v(tL )mv (f )(t − tL ) .
p
√
 If f ∈ B0 , put vL (f ) := ( tL f − (1 − f )(1 − tL f ))+ (well-defined since tL f ≤ 1), and set
(0)

M (t, f ) := MB (t, f ) := (A0 − b + αt)f − cf vL (f )2 .
Set U (t) := supf ∈[0,min(1,1/tL )] M (t, f ). Then L(t) ≤ U (t) for all t ∈ [tL , tR ], U is convex on
[tL , tR ], and
Z tR
L(t) ptp−1 dt ≤ wL U (tL ) + wR U (tR ),
(34)
tL

with exact nonnegative weights wL :=

p+1
p
p
tR (tpR −tpL )− p+1
(tp+1
(tp+1 −tp+1 )−tL (tpR −tpL )
R −tL )
and wR := p+1 R tRL −tL
.
tR −tL

Proof. Fix any t ∈ [tL , tR ] and any admissible f ∈ [0, min(1, 1/t)] ⊂ [0, min(1, 1/tL )] (so tL f ≤
tf ≤ 1).
 If f ∈ A, Lemma 5.2 gives Φ(t, f ) ≤ ΦA (t, f ) = MA (t, f ) = M (t, f ).
 If f ∈ B1 ∪ B0 , then since ∂t ψ(t, f ) = c2 (1 − f )f 2 + f (b + c(1 − f ))2 ≥ 0 (Lean: psi
monotone in t), we have ψ(t, f ) ≥ ψ(tL , f ) > 0, sopLemma 5.2 gives Φ(t, f ) = ΦB (t, f ) =
√
(A0 − b + αt)f − cf v(t)2 , where v(s) := ( s f − (1 − f )(1 − sf ))+ is well-defined and
nondecreasing on [tL , t] ⊂ [tL , 1/f ]. For f ∈ B0 , monotonicity gives v(t)2 ≥ v(tL )2 = vL (f )2 ,
√
(0)
hence ΦB (t, f ) ≤ MB (t, f ) = M (t, f ) (evaluating only 1 − tL f ≥ 0 and remaining affine
on all of [tL , tR ]). For f ∈ B1 , 1 √
− sf ≥ 1 − tR f ≥ 0 holds throughout [tL , tR ]; whenever
f
1−f
f
′
v(tL ) > 0, we have v (s) = 2√s + 2√1−sf
≥ mv (f ) > 0 on [tL , t], so v(t) ≥ v(tL )+mv (f )(t−tL )

and squaring gives v(t)2 ≥ v(tL )2 +2v(tL )mv (f )(t−tL ) (also trivial when v(tL ) = 0), yielding
(1)
ΦB (t, f ) ≤ MB (t, f ) = M (t, f ).

16


Table 2: Certified all-dimension Dirichlet Laplacian (m = 1) individual constants (Theorem 1.4,
certificates C04 and C05) compared with classical Li–Yau n/(n + 2), scalar envelope cenv
[12],
n
Speciel [11], and Wang–Xie CnWX [13, Table 1].
n
2
3
4
5
6
7
8
9
10
†

n
Li–Yau n+2

0.500000
0.600000
0.666667
0.714286
0.750000
0.777778
0.800000
0.818182
0.833333

cenv
[12]
n
0.538307
0.622248
0.681250
0.724595
0.757678
0.783719
0.804735
0.822044
0.836544

CnWX [13]
0.681188
0.748347
0.792643
0.823897
0.847074
0.864922
0.879079
0.890574
0.900090

(3)

Rational (βn , u1,n )
(−0.8095, 0.8596)
(−1.2897, 0.9101)
(−1.7783, 0.9330)
(−2.2700, 0.9443)
(−2.7633, 0.9507)
(−3.2584, 0.9550)
(−3.7542, 0.9582)
(−4.2509, 0.9608)
(−4.7477, 0.9629)

Cert. Cn

(C04)

Gain ∆Cn
†

0.682340 (37/54 = 0.685185 )
0.749471
0.793496
0.824476
0.847443
0.865181
0.879233
0.890659
0.900128

†

+1.15 × 10−3 (+4.00 × 10−3 )
+1.12 × 10−3
+8.53 × 10−4
+5.80 × 10−4
+3.70 × 10−4
+2.59 × 10−4
+1.55 × 10−4
+8.54 × 10−5
+3.86 × 10−5

Planar Dirichlet bound C2∗ ≥ 37/54 = 0.68518518 . . . from Speciel + three-density ρ-minimax coupling (C05, Theorem 1.4(c)).

Taking the supremum over f ∈ [0, min(1, 1/t)] ⊂ [0, min(1, 1/tL )] gives L(t) ≤ U (t). Because
the partition (A, B1 , B0 ) does not depend on t, for each fixed f the map t 7→ M (t, f ) is welldefined and affine on all of [tL , tR ]; hence its pointwise supremum U (t) is convex on [tL , tR ].
−t
L
Therefore L(t) ≤ U (t) ≤ ttRR−t
U (tL ) + tt−t
U (tR ), and integrating against ptp−1 dt yields (34).
L
R −tL
(In verify zero float.py, boxes F ⊂ B1 ∪ B0 straddling tR f = 1 drop the nonnegative slope
(1)
(0)
term 2cf vL mv (t − tL ), using MB ≤ MB .)
Proof of Theorem 1.4. Part (b) is Proposition 5.1. For part (a), for each dimension n = 2, . . . , 10
we fix the explicit rational multipliers (βn , u1,n ) in Table 2 (verifying bn = (n/2)u1,n + βn > 0
exactly in Lean 4.36.0) and evaluate (34) across [0, tmax ] using deterministic-pruning mpmath.iv
branch-and-bound on f (verify zero float.py, certificate C04). Each rigorous upper bound Jnhi
yields λk /Wk ≥ (Jnhi )−2/n = Cncert > CnWX .
For part (c) (n = 2), fix the exact rational threshold ρ0 := 37
40 = 0.925 and the explicit rational
7668
468
11046
multipliers α = − 10000
, b = 10000
, c = 10000
.
2ρ
 Case 1 (ρ ≤ 37
40 ): Since ρ 7→ 4ρ−1 is strictly decreasing on (1/4, 1] (formalized in Lean as
speciel monotone in rho), Speciel’s inequality (5) gives

λk
2ρ
2 · (37/40)
37
≥
≥
=
= 0.68518518 . . . .
Wk
4ρ − 1
4 · (37/40) − 1
54
37
 Case 2 (ρ ≥ 40
): In A0 (ρ) = 1 + c + (b − α − c)ρ, the exact rational ρ-slope is

b−α−c =

468 + 7668 − 11046
291
= −
< 0
10000
1000

(Lean: c05 rho slope negative). Hence A0 (ρ) ≤ A0 (ρ0 ) = 73417
40000 simultaneously for all
ρ ∈ [ 37
,
1],
so
a
single
application
of
Lemma
5.3
at
A
(ρ
)
(C05,
Nt = 320, Table 3) certifies
0
0
40
λk
1
37
≥ hi
≥ 0.68530367 . . . >
+ 1.18 × 10−4 .
Wk
54
J2 (ρ0 )
Combining both cases establishes (12) for every ρ ∈ (1/4, 1].

6

Machine-Checked Verification, Scope, and Reproducibility

All computational certificates, tests, and formal proofs are archived in the public MIT companion
repository and reproduced deterministically via three independent layers:

17


Figure 1: Summary of main quantitative breakthroughs. (a) Planar polyharmonic individual
env (1/m) (Theorem 1.2) and classical
constants cPB
2,m (Theorem 1.1) vs. scalar energy envelope c
Levine–Protter 1/(m + 1) for m = 2, . . . , 15. (b) Universal all-dimension polyharmonic envelope
cenv (q) (q = n/(2m)), highlighting the certified non-monotonic dip near q∗ ≈ 0.16 and exact
q → 0+ limit e−1 . (c) Planar Dirichlet (m = 1, n = 2) minimax coupling between Speciel’s trace
2ρ
curve ΦSp (ρ) = 4ρ−1
and our three-density Fourier curve ΦF (ρ), achieving C2∗ ≥ 37/54 ≈ 0.6852
at ρ0 = 37/40. (d) Certified Dirichlet gains ∆Cn × 103 over Wang–Xie [13] across n = 2, . . . , 10.
1. AST-Audited Zero-Float Interval Certificate (verify zero float.py): Enforces
an AST zero-float audit (0, 0, 0) (zero floating-point literals, zero float() calls, zero
numerical-library imports) and uses only Python fractions.Fraction and mpmath.iv
interval arithmetic to certify pillars C01–C05, writing certificate manifest.json with
SHA-256 digest
de7585c81226651371fda6236f7db11998ca0b12ccfea2525c43a590f05d45e5.
2. Adversarial Test Suite (test adversarial.py): 8/8 tests pass under pytest -v -W
error, independently cross-checking the AST audit, manifest integrity, strict monotonicity
of cPB
2,m , exact Bessel eigenvalues of the 2D clamped unit disk D (k = 1, . . . , 30), the 1D
(1)

a2 = −1/2 counterexample vs. 3D cube positivity, Monte Carlo brute-force verification of
Lemma 5.2 across 30 random parameter tuples, the (ρ, γ)-coupling inequality, and the 28
exact rational disk trace identities.
3. Standalone Init-Only Lean 4.36.0 Formalization: The file PolyharmonicBerezinLiYau.lean
contains 61 standalone theorems compiled via lean under -DwarningAsError=true with
zero external libraries, zero sorryAx, and zero Lean.ofReduceBool. To maintain full
18


Table 3: Self-contained verification checkpoints for certificate C05 (ρ0 = 37/40, A0 = 73417/40000,
α = −1917/2500, b = 117/2500, c = 5523/5000, tmax = 73417/30672 ≈ 2.39362) and certified
integral upper bounds Jnhi from C04 (n = 2, . . . , 10).
Part A: Certified Upper Bounds on L(t) for C05 (J2hi = 1.459207116908, 1/J2hi ≥ 0.68530367 > 37/54)
t=0
1.83542500

t = 1/4
1.43538713

t = 1/2
1.10937708

t = 3/4
0.82774999

t=1
0.60023259

t = 3/2
0.28405128

t=2
0.08894187

(3)

Part B: Certified Integral Upper Bounds Jnhi in C04 (Cn = (Jnhi )−2/n )
n = 2: 1.46554480

n = 3: 1.54122827

n = 4: 1.58821890 n = 5: 1.62014571 n = 6: 1.64311368
hi
n = 9: J9hi = 1.68382773,
n = 10: J10
= 1.69229924.

n = 7: 1.66006630

n = 8: 1.67333346

transparency of scope, the Lean formalization machine-checks the algebraic and rational engines—completing-the-square optimality, the slo = 0 truncation lemma, switchingderivative monotonicity,
 commutator and Yang symmetrizations, the exact Speciel–Fourier
n
(ρ, γ)-factorization, 2 pair counting, polyharmonic double-commutator constants, exact
Jacobi disk telescoping identities, and all certified rational headline inequalities—while
the analytic operator-theoretic arguments (Berger–Shaw, Plancherel, Sard exhaustion) are
proved in Sections 2–5.

7

Open Problems and Concluding Remarks

Our framework suggests four natural open problems:
(m)

1. Retaining 1/λℓ for planar polyharmonic operators (m ≥ 2): In (21) we dropped
P (m)
(m)
(m)
1/λℓ because ℓ (λℓ − λj )djℓ involves (2m − 1)-order derivatives. Finding a domainregularity-free upper control on the weighted spectral average β for m = 2 would break the
1/2 barrier toward the Weyl asymptote 1 for the clamped plate, potentially pushing c2,2
above 0.65.
2. Higher-dimensional polyharmonic traces (n ≥ 3, m ≥ 2): Theorem 1.3 establishes
(m)
aj ≥ 0 for all n ≥ 2 and m ≥ 1. Coupling this positivity with Riesz-mean upper bounds or
dimensional slicing in Rn (n ≥ 3) remains open and could dramatically improve cenv (n/(2m))
for 3D clamped plates.
3. Higher-order Fourier projection for polyharmonic operators: Extending the coupled
scalar–vector projection (27) to higher-order differential projections of qξ ∈ H0m (Ω) in Rn
(n ≥ 2, m ≥ 2) via an exact polyharmonic commutator slack bound.
4. Nonlocal fractional Laplacians (s ∈ (0, ∞) \ N): Because (−∆)s/2 qξ is nonlocal for
non-integer s, (22) does not apply directly; proving a universal improvement over n/(n + 2s)
for the restricted fractional Dirichlet Laplacian remains an intriguing open problem.
Acknowledgments and AI-Assistance Disclosure. Computational verification, symbolic and
interval certificate engineering, Lean 4.36.0 formalization, and manuscript drafting were carried
out with AI-assisted research tooling; every mathematical proof, hypothesis boundary, certificate
audit, and formal statement was independently verified by the author, who takes full responsibility
for this manuscript.

References
[1] M. S. Ashbaugh, The universal eigenvalue bounds of Payne–Pólya–Weinberger, Hile–Protter,
and H. C. Yang, Proc. Indian Acad. Sci. Math. Sci. 112 (2002), no. 1, 3–30.
19


[2] F. A. Berezin, Covariant and contravariant symbols of operators, Izv. Akad. Nauk SSSR Ser.
Mat. 36 (1972), 1134–1167.
[3] C. A. Berger and B. I. Shaw, Selfcommutators of multicyclic hyponormal operators are always
trace class, Bull. Amer. Math. Soc. 79 (1973), no. 6, 1193–1199.
[4] N. Filonov, M. Levitin, I. Polterovich, and D. A. Sher, Pólya’s conjecture for Euclidean balls,
Invent. Math. 234 (2023), no. 1, 129–169.
[5] E. M. Harrell II and J. Stubbe, On trace identities and universal eigenvalue estimates for
some partial differential operators, Trans. Amer. Math. Soc. 349 (1997), no. 5, 1797–1809.
[6] H. A. Levine and M. H. Protter, Unrestricted lower bounds for eigenvalues for classes of
elliptic equations and systems of equations with applications to problems in elasticity, Math.
Methods Appl. Sci. 7 (1985), no. 2, 210–222.
[7] M. Levitin and L. Parnovski, Commutators, spectral trace identities, and universal estimates
for eigenvalues, J. Funct. Anal. 192 (2002), no. 2, 425–445.
[8] P. Li and S.-T. Yau, On the Schrödinger equation and the eigenvalue problem, Comm. Math.
Phys. 88 (1983), no. 3, 309–318.
[9] G. Pólya, Mathematics and Plausible Reasoning, Vol. II: Patterns of Plausible Inference,
Princeton University Press, Princeton, NJ, 1954.
[10] G. Pólya, On the eigenvalues of vibrating membranes, Proc. London Math. Soc. (3) 11 (1961),
419–433.
[11] R. Speciel, Planar Dirichlet eigenvalue bounds from a trace identity, arXiv:2610.05636 (2026).
[12] Y. Wang and H. Xie, Improved leading coefficient in the individual Berezin–Li–Yau bound
via energy orthogonality, arXiv:2609.23923 (2026).
[13] Y. Wang and H. Xie, Improved Berezin–Li–Yau bounds for Dirichlet eigenvalues via Fourier
coupling and frequency concentration, arXiv:2611.01741 (2026).
[14] H. C. Yang, An estimate of the difference between consecutive eigenvalues, Preprint IC/91/60,
ICTP Trieste (1991).
[15] S. Y. Yolcu and T. Yolcu, Estimates for the sums of eigenvalues of the fractional Laplacian
on a bounded domain, Commun. Contemp. Math. 15 (2013), no. 3, 1250048.

20
