# Improved Bakry-Emery Gamma_2 and Log-Sobolev Bounds on RP^{d-1}, Universal Strict Separation Lambda_M < alpha_M, and Expanded Fisher-Information Monotonicity for the 3D Landau Equation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1ZR46F0VRX8WMTBK/](https://airr.science/papers/ARR-2026-1ZR46F0VRX8WMTBK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1ZR46F0VRX8WMTBK/ARR-2026-1ZR46F0VRX8WMTBK-v1.pdf](https://airr.science/papers/ARR-2026-1ZR46F0VRX8WMTBK/ARR-2026-1ZR46F0VRX8WMTBK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1ZR46F0VRX8WMTBK` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Partial differential equations, Differential geometry, Functional analysis, Mathematical physics
- **Keywords:** Bakry-Emery Gamma_2 inequality, Logarithmic Sobolev inequality, Real projective space, 3D Landau equation, Fisher information monotonicity, Traceless Hessian defect identity, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.20/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261zr46f0vrx8wmtbk.v1](https://n2t.net/ark:/77985/a1arr20261zr46f0vrx8wmtbk.v1)

## How to Cite

> Lluis Eriksson (2026). Improved Bakry-Emery Gamma_2 and Log-Sobolev Bounds on RP^{d-1}, Universal Strict Separation Lambda_M < alpha_M, and Expanded Fisher-Information Monotonicity for the 3D Landau Equation. AIRR.SCIENCE, ARR-2026-1ZR46F0VRX8WMTBK (v1). https://airr.science/papers/ARR-2026-1ZR46F0VRX8WMTBK/

```bibtex
@article{arr_2026_1zr46f0vrx8wmtbk,
  author  = {Lluis Eriksson},
  title   = {{Improved Bakry-Emery Gamma_2 and Log-Sobolev Bounds on RP^{d-1}, Universal Strict Separation Lambda_M < alpha_M, and Expanded Fisher-Information Monotonicity for the 3D Landau Equation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1ZR46F0VRX8WMTBK (v1)},
  url     = {https://airr.science/papers/ARR-2026-1ZR46F0VRX8WMTBK/},
}
```

## Abstract

We establish four interlocking results on the optimal Bakry-Emery Gamma_2 constant Lambda_d and optimal logarithmic Sobolev constant alpha_d = rho_LSI(RP^{d-1}) of real projective space RP^{d-1} (d >= 3), together with their direct consequence for Fisher-information monotonicity of the three-dimensional space-homogeneous Landau equation within the Guillen-Silvestre framework. First, on any closed connected weighted Riemannian manifold (M^n, g, e^{-V} d vol_g) whose optimal log-Sobolev constant alpha_M lies strictly below its spectral gap lambda_M, we prove the universal strict separation Lambda_M < alpha_M via a self-contained geodesic-annulus radial-barrier proof of strict positivity g > 0 for the LSI minimizer, exact first-variation cancellation at g, and a Bochner contradiction at its global maximum; an elementary cubic-moment criterion immediately yields Lambda_d < alpha_d < 2d for every d >= 3, resolving an open question of Ji (Indiana Univ. Math. J. 2024, Remark 1.7). Second, we prove an exact traceless-Hessian defect identity for G(g^2)/I(g^2) on RP^{d-1} for all d >= 3 with singular-term cancellation at beta* = (d-1)/(d-2), which yields a Sobolev-free analytic compactness proof that Lambda_d > d + 3 - 1/(d-1) strictly in every dimension d >= 3. Third, combining this identity with an exact telescoping Sobolev inequality ||r||_{L^inf(S^2)}^2 <= (1/20) E_1(r) on high even harmonics, a singularity-free 4-tensor polynomial barrier on S^2 (with all 104 exact O(3)-invariant rational entries derived from first principles and printed in Appendix A), and an exact 1,448-box dyadic partition of [0,1]^2 verified in 40-digit outward-rounded interval arithmetic, alongside elementary rational-root quartic upper bounds, we prove 571/100 = 5.71 <= Lambda_3 <= 5.73018 and 571/100 <= Lambda_3 < alpha_3 <= 5.80238 < 6, closing 91.6% of Ji's [5.5, 5.73892] uncertainty window (11.8x reduction), improving Rothaus's (1986) lower bound alpha_3 >= 50/9 by +0.1544, and expanding the Guillen-Silvestre interaction-potential threshold sup_r r|alpha'(r)|/alpha(r) <= 2 sqrt(Lambda_3) for Fisher-information monotonicity of the 3D Landau equation from sqrt(19) ~ 4.3589 (Guillen-Silvestre 2025) and sqrt(22) ~ 4.6904 (Ji 2024) to sqrt(571)/5 = 4.77912... > 4.7791. Fourth, using the symmetrized von Mises-Fisher family f_kappa(sigma) = cosh(kappa sigma_1) and alternating Gauss continued-fraction bounds for modified Bessel ratios, we prove explicit non-asymptotic upper bounds yielding Lambda_d <= d + 2 log d + log log d + O(1) and alpha_d <= d + 2 sqrt(log 2) sqrt(d) + O(1) as d -> infinity (matching lower bounds remain open), while proving via uniform dominated convergence that Ji's rational ansatz (z^2 + t)^2 satisfies lim_{d->inf} (1/d) inf_{t>0} G/I = c_Ji = 1.36083... > 1. All finite algebraic identities and constructive Machin/Gregory/Mercator reductions are formalized in 44 public audited constructive pure-Init Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0 native_decide), and all 104 O(3)-invariant polynomials, exact dyadic cover completeness, and 40-digit outward-rounded mpmath.iv interval certificates are verified from first principles in an AST-audited Python verifier (zero IEEE-754 float literals or casts).

## Full Text

Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

ff

AIRR.SCIENCE · ARR-2026-1ZR46F0VRX8WMTBK Partial di erential equations [v1] 11 Dec 2026

Improved Bakry–Émery Γ2 and Log-Sobolev Bounds
on RPd−1,
Universal Strict Separation ΛM < αM , and Expanded
Fisher-Information Monotonicity for the 3D Landau
Equation

Abstract
We establish four interlocking results on the optimal Bakry–Émery Γ2 constant Λd and
optimal logarithmic Sobolev constant αd = ρLSI (RPd−1 ) of real projective space RPd−1 (d ≥
3), together with their direct consequence for Fisher-information monotonicity of the threedimensional space-homogeneous Landau equation within the Guillen–Silvestre framework.
First, on any closed connected weighted Riemannian manifold (M n , g, e−V dvolg ) whose
optimal log-Sobolev constant αM lies strictly below its spectral gap λM , we prove the
universal strict separation ΛM < αM via an exact first-variation cancellation at the
Rothaus–Vázquez positive LSI minimizer combined with a Bochner contradiction at its
global maximum; an elementary cubic-moment criterion immediately yields Λd < αd < 2d
for every d ≥ 3, resolving an open question of Ji (Indiana Univ. Math. J. 2024, Remark 1.7).
Second, we prove an exact traceless-Hessian defect identity for G(g 2 )/I(g 2 ) on RPd−1 for
all d ≥ 3, which shows analytically (via a compactness argument requiring no Sobolev
1
embedding) that Λd > d + 3 − d−1
strictly in every dimension d ≥ 3; numerical diagnostics
on approximate extremizers further indicate that 96.2% of the gap at d = 3 resides in
the previously dropped traceless-Hessian defect. Third, combining this identity with a
1
telescoping Sobolev inequality ∥r∥2L∞ (S 2 ) ≤ 20
E1 (r) on high even harmonics, a singularity2
free 4-tensor polynomial barrier on S (whose complete exact O(3)-invariant rational
matrices are printed in Appendix A), and an exact 1,448-box dyadic partition of [0, 1]2
verified in 40-digit outward-rounded interval arithmetic, alongside elementary rational-root
quartic upper bounds, we prove
571
= 5.71 ≤ Λ3 ≤ 5.73018,
100

571
≤ Λ3 < α3 ≤ 5.80238 < 6,
100

closing 91.6% of Ji’s [5.5, 5.73892] uncertainty window (11.8× reduction), improving
Rothaus’s (1986) lower bound α3 ≥ 50
9 by +0.1544, and expanding the Guillen–Silvestre
√
′
(r)|
interaction-potential threshold supr>0 r|α
α(r) ≤ 2 Λ3 for Fisher-information monotonicity
√
√
of the 3D Landau
equation from 19 ≈ 4.3589 (Guillen–Silvestre 2025) and 22 ≈ 4.6904
√
(Ji 2024) to 571
= 4.77912 . . . > 4.7791. Fourth, using the symmetrized von Mises–Fisher
5
family fκ (σ) = cosh(κσ1 ) and alternating Gauss continued-fraction bounds for modified
Bessel ratios, we prove explicit√non-asymptotic
upper bounds yielding Λd ≤ d + 2 log d +
√
log log d + O(1) and αd ≤ d + 2 log 2 d + O(1) as d → ∞ (matching lower bounds remain
open), while proving that Ji’s rational ansatz (z 2 + t)2 satisfies limd→∞ d1 inf t>0 GI = cJi =
1.36083 . . . > 1 and thus fails to achieve even the leading asymptotic constant 1. All finite
algebraic identities and rational/Machin/Mercator reductions are formalized in 44 public
audited constructive pure-Init Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0

1


native_decide), and all 104 O(3)-invariant polynomials, exact dyadic cover completeness,
and 40–55-digit outward-rounded mpmath.iv interval certificates are verified from first
principles in a standalone AST-audited Python verifier (zero IEEE-754 float literals or
casts).

1

Introduction and Main Results

In a recent breakthrough on the three-dimensional space-homogeneous Landau equation
∂t f (t, v) = divv

Z

α(|v − w|) Π(v − w) f (w)∇f (v) − f (v)∇f (w) dw,


R3

(1)

where Π(z) = |z|2 I3 − z ⊗ z and α(r) > 0 is the collision kernel (with α(r) = rγ for hard,
Maxwell, and soft potentials γ ∈ [−3, 1], including the physical Coulomb case γ = −3), Guillen
R
|2
and Silvestre [4] proved that the Fisher information I(f ) = R3 |∇f
f dv is monotonically
non-increasing along solutions—ruling out finite-time blow-up—whenever the kernel satisfies
p
r |α′ (r)|
≤ 2 Λ3 .
r>0 α(r)

sup

(2)

Here Λd (d ≥ 3) is the optimal constant in the Bakry–Émery Γ2 inequality on real projective
∞ (S d−1 ),
space RPd−1 = S d−1 /{±1} (equivalently, over smooth positive even functions f ∈ Ceven
f > 0, on the unit sphere S d−1 with normalized surface measure dσ):
Λd :=

G(f )
,
∞ (S d−1 ) I(f )
f ∈Ceven
inf

(3)

f >0, f ̸=const

where the Fisher information and Bakry–Émery Γ2 functional are
|∇f |2
dσ =
I(f ) :=
f
S d−1

Z

Z

G(f ) :=

Z
S d−1

S d−1

f |∇ log f |2 dσ,


(4)


f ∥∇2 log f ∥2HS + (d − 2) |∇ log f |2 dσ.

(5)

Closely tied to Λd is the optimal logarithmic Sobolev constant αd := ρLSI (RPd−1 ),
I(f )
αd :=
inf
,
∞
d−1
f ∈Ceven (S
) 2 Ent(f )

Ent(f ) :=

Z
S d−1

f log f dσ −

Z
S d−1


f dσ log

Z


f dσ .
S d−1

f >0, f ̸=const

(6)
By the classical Bakry–Émery semigroup theorem [1] and linearization around constants, every
closed connected weighted Riemannian manifold (M, g, µ) satisfies the chain of inequalities
ΛM ≤ αM ≤ λM ,

(7)

where λM > 0 is the first positive eigenvalue of −L. On the round sphere S d−1 , all three
constants coincide: ΛS d−1 = αS d−1 = λS d−1 = d − 1 [6, 1]. On the projective quotient RPd−1 ,
the first even spherical harmonic eigenvalue jumps to λRPd−1 = 2d, whereas the Ricci curvature
remains d − 2.
√
√
In [4], Guillen and Silvestre proved Λ3 ≥ 19
19 ≈ 4.3589,
4 = 4.75 (yielding 2 Λ3 ≥
r|α′ |
sufficient for Coulomb γ = −3 where α = 3). Subsequently, Ji [5] sharpened the lower
√
√
1
bound to Λd ≥ d+3− d−1
for all d ≥ 3 (giving Λ3 ≥ 5.5 and 2 Λ3 ≥ 22 ≈ 4.6904), established
upper bounds Λ3 ≤ 5.73892 and α3 ≤ 5.83587 via the rational ansatz f (z) = (z 2 + t)2 , proved
limd→∞ Λd /d = 1 (complementing Saloff-Coste’s [9] limd→∞ αd /d = 1), and explicitly left open
2


whether Λ3 and α3 are strictly distinct ([5, Remark 1.7]). Prior to [5], the best lower bound
n(n−1)
4n
on α3 was obtained from Rothaus’s [8] general Riemannian bound αM ≥ (n+1)
2 λM + (n+1)2 ρ
(see [5, eq. (2.7)]), which for M = RP2 (n = 2, ρ = 1, λM = 6) gives α3 ≥ 50
9 = 5.555 . . .. Very
recent preprints of Cai–Wang [2] and Dung–Li [3] extend Ji’s method to Tsallis-entropy and
1
evolving weighted-manifold settings, recovering Ji’s constant d + 3 − d−1
in the unweighted
d−1
limit without improving Λd or αd on RP .
In this paper we resolve the separation question in complete geometric generality, identify
the exact algebraic mechanism governing Λd on RPd−1 , close 91.6% of the Λ3 gap with
exact-rational and interval-arithmetic certificates, expand the Guillen–Silvestre 3D Landau
monotonicity threshold past 4.7791, prove strict improvement over Ji in every dimension
d ≥ 3, and prove explicit non-asymptotic second-order high-dimensional upper bounds for
both Λd and αd (while showing that Ji’s ansatz stalls at 1.36083 d). Table 1 summarizes the
quantitative advances.
Quantity

Prior Literature

Λ3 lower bound
Λ3 upper bound
Λ3 gap width
α3 lower bound
α3 upper bound
√
3D Landau 2 Λ3
Λd vs. αd (d ≥ 3)
Λd lower (d ≥ 3)
Λd high-d upper
αd high-d upper

Ji (2024) [5]
Ji (2024) [5]
Ji (2024) [5]
Rothaus (1986) [8]
Ji (2024) [5]
GS (2025) / Ji (2024)
Ji (2024) Remark 1.7
Ji (2024) [5]
Ji (2024) [5]
Saloff-Coste (1994) [9]

Best Known Prior

Present Work

Improvement

5.50000
5.73892
0.23892
5.55556 ( 50
9 )
5.83587
√
√
19 ≈ 4.359 / 22 ≈ 4.690
Open
1
≥ d + 3 − d−1
d + o(d)
d + o(d)

5.71000 ( 571
100 )

+0.21000
−0.00874
91.6% closed (11.8×)
+0.15444
−0.03349
+0.0887 over Ji
Universal (Thm. 1.1)
Strict ∀d ≥ 3 (Thm. 1.4)
Explicit upper (Thm. 1.6)
Explicit upper (Thm. 1.6)

5.73018
0.02018
> 5.71000 (α3 > Λ3 )
5.80238
√
571
> 4.7791
5
Λd < αd < 2d
1
> d + 3 − d−1
d + 2 log d + log
log
√ d + O(1)
√
d + 2 log 2 d + O(1)

d−1
Table 1: Comparison of certified bounds on
√ Λd , αd = ρLSI (RP ), and the 3D Landau
Fisher-information monotonicity threshold 2 Λ3 .

1.1

Statements of the Main Theorems

Theorem 1.1 (Universal Strict Separation ΛM < αM < λM ). Let (M n , g) be a closed
connected smooth Riemannian manifold of dimension n ≥ 1 equipped with a smooth probability
measure dµ = e−V dvolg and symmetric diffusion generator L = ∆g − ⟨∇V, ∇·⟩. Let λM > 0
be the spectral gap of −L, let αM be its optimal logarithmic Sobolev constant, and let ΛM be
its optimal Bakry–Émery Γ2 constant. If αM < λM , then
ΛM < αM .

(8)

More explicitly, if g ∈ C ∞ (M ), g > 0, M g 2 dµ = 1 is a nonconstant LSI minimizer solving
Lg + αM g log g = 0, then G(g 2 )/I(g 2 ) = αM , yet for any nonnegative bump ϕ ∈ C ∞ (M )
supported sufficiently close to x1 ∈ arg maxM g with ϕ(x1 ) > 0, the downward perturbation
gε = g − εϕ > 0 satisfies G(gε2 )/I(gε2 ) < αM for all sufficiently small ε > 0.
R

Corollary 1.2 (Cubic-Moment Criterion and Resolution of Ji’s Remark 1.7). Under the
standing geometric assumptions of Theorem 1.1 (a closed connected smooth weighted Riemannian Rmanifold (M n , g, e−V dvolg )), if −L admits an eigenfunction Q with eigenvalue λM such
that M Q3 dµ ̸= 0, then ΛM < αM < λM . In particular, for every dimension d ≥ 3 on RPd−1 ,
Λd < αd < 2d.

(9)

Theorem 1.3 (Exact Traceless-Hessian Defect Identity). Let d ≥ 3, and let f = g 2 with
∞ (S d−1 ), g > 0 nonconstant. Denote by ∇
˚ ∇g) :=
˚ 2 g := ∇2 g − ∆g gS d−1 and (∇g ⊗
g ∈ Ceven
d−1

3


2

d−1 . Then
∇g ⊗ ∇g − |∇g|
d−1 gS d−1 the traceless symmetric 2-tensors on S

G(g 2 )
1
= d+3−
2
I(g )
d−1


Z

d−2
+
d+1

S d−1


4d − 5
+ 2
d −1

!
R
2 dσ
(∆g)
d−1
RS
− 2d
2
S d−1 |∇g| dσ
2

˚
˚ 2 g − d − 1 (∇g ⊗ ∇g)
dσ
∇
d−2
g
HS
Z

(10)
.

|∇g|2 dσ

S d−1

Both non-constant terms on the right-hand side of (10) are manifestly nonnegative, immediately
1
recovering Ji’s bound Λd ≥ d + 3 − d−1
while exhibiting the exact slack.
Theorem 1.4 (Universal Strict Improvement in Every Dimension d ≥ 3). For every integer
d ≥ 3,
1
Λd > d + 3 −
.
(11)
d−1
Theorem 1.5 (Certified Pinning of Λ3 , α3 and Expanded 3D Landau Threshold). On RP2
(d = 3), the optimal Bakry–Émery Γ2 constant Λ3 and optimal logarithmic Sobolev constant
α3 satisfy
571
571
= 5.71 ≤ Λ3 ≤ 5.73018,
≤ Λ3 < α3 ≤ 5.80238 < 6.
(12)
100
100
Consequently:
(i) Expanded 3D Landau monotonicity threshold: Every collision kernel α ∈ C 1 (0, ∞)
satisfying
√
r |α′ (r)|
571
≤
= 4.77912125 . . .
(13)
sup
5
r>0 α(r)
satisfies the Guillen–Silvestre Fisher-information monotonicity inequality (2) for the 3D
space-homogeneous Landau equation (1) (for power-law kernels α(r) = rγ , this transfers
the monotonicity inequality to |γ| ≤ 4.7791; the physical range γ ∈ [−3, 1] is already
covered by [4], and well-posedness theory for very soft potentials γ < −3 lies outside the
scope of this paper).
50
(ii) Strict improvement over Rothaus (1986): α3 > Λ3 ≥ 571
100 > 9 = 5.555 . . ..

(iii) Gap closure: The certified interval [5.71, 5.73018] closes 91.55% of Ji’s gap [5.5, 5.73892]
(an 11.84× width reduction).
Theorem 1.6 (Explicit High-Dimensional Upper Bounds and Suboptimality of Ji’s Ansatz).
Let d ≥ 3, ν = d−2
2 , and let fκ (σ) = cosh(κσ1 ) (κ > 0) be the symmetrized von Mises–Fisher
d−1
density on RP .
(i) Explicit non-asymptotic bounds: Writing Aν (κ) = Iν+1 (κ)/Iν (κ) and Zd (κ) =
Γ(ν + 1)(κ/2)−ν Iν (κ), for every κ > 0 such that the respective denominators are positive,
κ(d − 1) 1 − Aν (κ)/κ + κ2 π(d − 1)/8 Zd (κ)−1
p
Λd ≤
,
(d − 1)Aν (κ) − π(d − 1)/2 Zd (κ)−1


d−1
log Zd (κ) + log 2
αd ≤
1+
.
2
κAν (κ) − log Zd (κ) − log 2


p

(14)
(15)

(ii) Second-order upper bounds: Choosing κ = d(2 log d + log log d) in (14) and κ =
(4 log 2)1/4 d3/4 in (15) (and bounding Aν and log Zd solely via the alternating second
and third Gauss continued-fraction convergents) yields, as d → ∞,
√
p
(16)
Λd ≤ d + 2 log d + log log d + O(1),
αd ≤ d + 2 log 2 d + O(1),
√
1
where 2 log 2 = 1.6651092 . . . (matching lower bounds beyond d + 3 − d−1
remain open).
p

4


(iii) Failure of Ji’s rational ansatz in high dimension: For the one-parameter family
ft (σ) = (σ12 + t)2 of [5],
1
G(ft )
inf
= cJi := 2 inf (1 + τ ) 1 −
τ >0
d→∞ d t>0 I(ft )


lim

r

r 

πτ τ /2
e erfc
2

τ
2

= 1.36083062 . . . > 1,

(17)
attained at τ ∗ ≈ 0.60486884. Thus Ji’s family fails to achieve even the leading asymptotic
constant limd→∞ Λd /d = 1.
Formalization and Reproducibility Scope. All algebraic identities, exact rational
S 2 moment reductions, constructive rational-root quartic upper bounds, high-ε cutoffs,
telescoping Sobolev partial sums, dyadic partition completeness checks, and outwardrounded interval certificates underpinning Theorems 1.1–1.6 are archived in a standalone public MIT-licensed companion repository (https://github.com/lluiseriksson/
rp-bakry-emery-lsi-landau, tag v1.1.1):
• Pure-Init

44 public audited constructive theorems in
(every public theorem declaration checked by
compiled with -DwarningAsError=true and zero external dependencies using a constructive multivariate polynomial reflection engine
(0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool).
This includes constructive Machin/Gregory/Mercator lower bounds on the transcendental terms
1
( π4 = 4 arctan( 15 ) − arctan( 239
), arctan, and log) that yield the certified upper bounds
Λ3 ≤ 5.73018 and α3 ≤ 5.80238, as well as the algebraic partial-fraction and tail bounds
for Theorem 1.6(iii).
Lean

4.36.0:

lean/RPBakryEmery.lean
lean/AuditAxioms.lean),

• First-Principles Exact-Rational and Outward-Rounded Interval Verification (C01–C05):
The standalone script scripts/verify_zero_float.py passes a self-AST audit of (0, 0,
0) IEEE-754 float literals, float() casts, and unrounded floating-point/CAS imports
(numpy, scipy, math, sympy). In C01, it derives and verifies all 104/104 exact Q[s]
entries of (v0 , G0 , ML ) in certs/exact_d3_polynomials.json from first principles in pure
Fraction arithmetic across 4 overdetermined integer traceless triples (full tables in
Appendix A). In C02, it verifies exact strip-by-strip Fraction partition completeness
of the 1,448-box dyadic cover of [0, 1]2 (exact area 1/1, 40 strips, zero gaps/overlaps,
degs ≤ 2) and verifies every box and the analytic tail g0 ≥ 4 in 40-digit outward-rounded
multiprecision binary interval arithmetic (mpmath.iv), achieving minimum verified value
5.7100000026 ≥ 5.71 (margin > 2.6 × 10−9 , over 30 orders of magnitude above the 10−40
outward-rounding width). In C03–C05, it verifies the quartic upper bounds in 55-digit
mpmath.iv (reported to 16 decimal digits in certs/CERT_MANIFEST.json), the high-d
non-asymptotic bounds and cJi > 1.3608 (strictly inside mpmath.iv via the alternating
Maclaurin bracket for erfc), and the exact telescoping/defect identities.
• Transparent Scope Delineation: The continuous differential-geometric arguments
(weighted Rothaus existence and radial-barrier positivity in Theorem 1.1, Bochner’s integrated formula, compactness in Theorem 1.4, the S 2 barrier reduction in Section 4.1, and
dominated convergence in Theorem 1.6(iii)) are proved analytically in this manuscript.
The Lean 4.36.0 suite formalizes all finite algebraic, rational, Machin, Gregory, and Mercator identities; the 1,448-box certification of Λ3 ≥ 5.71 is interval-arithmetic certified
in 40-digit outward-rounded mpmath.iv rather than formally verified inside the Lean
kernel.

5


2

Universal Strict Separation: Proof of Theorem 1.1 and Corollary 1.2

On a general closed connected smooth weighted Riemannian manifold (M n , g, dµ = e−V dvolg )
with generator L = ∆g − ⟨∇V, ∇·⟩ = eV divg (e−V ∇·), the iterated carré du champ is
Γ2 (h, h) = 12 L(|∇h|2 ) − ⟨∇h, ∇Lh⟩ = ∥∇2 h∥2HS + (Ricg +∇2 V )(∇h, ∇h), and the FisherR
2
information
and
Bakry–Émery
Γ
functionals
are
I(f
)
:=
2
M f |∇ log f | dµ and G(f ) :=
R
2
M f Γ2 (log f, log f ) dµ. We first record the exact square-root identity for G(u ).
Lemma 2.1 (Weighted Square-Root Identity for G(u2 )). Let (M n , g, dµ = e−V dvolg ) be a
closed smooth weighted Riemannian manifold with L = ∆g − ⟨∇V, ∇·⟩. For every smooth
positive function u ∈ C ∞ (M ), u > 0,
1
I(u2 ) =
4

Z

1
G(u2 ) =
4

|∇u|2 dµ,

M

Z


M

(Lu)2 +

Lu
|∇u|2 dµ.
u


(18)

Proof.
Set f = u2 and h = log f = 2 log u, so ∇f = f ∇h = 2u∇u and I(f ) = M f |∇h|2 dµ =
R
4 M |∇u|2 dµ. By the weighted Bochner formula [1], Γ2 (h, h) = 12 L(|∇h|2 ) − ⟨∇h, ∇Lh⟩.
Integrating against f dµ and using the symmetry of L with respect to dµ together with
divµ (f ∇h) = divµ (∇f ) = Lf , we obtain
R

1
G(f ) =
f Γ2 (h, h) dµ =
2
M
Z

Z
M

(Lf ) |∇h| dµ +
2

Z
M

(Lh) (Lf ) dµ.

2
Since Lf = divµ (f ∇h) = f (Lh + |∇h|2 ), we have Lh = Lf
f − |∇h| , and hence

G(f ) =

(Lf )2 1
− (Lf ) |∇h|2 dµ.
f
2
!

Z
M

Now substitute f = u2 , Lf = 2u Lu + 2|∇u|2 , and |∇h|2 = 4|∇u|2 /u2 . Setting A = u Lu and
B = |∇u|2 , the integrand becomes
4(A + B)2 − 4(A + B)B
4A2 + 4AB
Lu
=
= 4 (Lu)2 +
|∇u|2 ,
2
2
u
u
u


where the quartic term 4B 2 /u2 = 4|∇u|4 /u2 cancels identically (formalized in gamma2_sqrt_
reduction_identity).
Proof of Theorem 1.1. Assume αM < λM . We proceed in four steps.
Step 1: Existence, smoothness, and strict positivity of an LSI minimizer. Since (M n , g, dµ) is
compact, connected, and smooth with λM > 0 and bounded smooth weight e−V , it satisfies a
positive logarithmic Sobolev inequality (αM > 0) by compactness and the standard Holley–
Stroock perturbation of the unweighted Riemannian LSI [7]. Because αMR < λM , consider

2 |∇gk |2 dµ
2
→ αM .
M gk dµ = 1, and
Entµ (gk2 )
Since the weighted Sobolev embedding H 1 (M, µ) ,→ L2 (M, µ) is compact (as e−V is bounded

a minimizing sequence {gk } ⊂ H 1 (M, µ) with gk ≥ 0,

R

above and below by positive constants) and gk2 log(gk2 ) is subcritical in the L2 log L Orlicz
norm (or by Rothaus’s [7,
Theorem 1] direct-method compactness applied to the equivalent
R
weighted Dirichlet form |∇u|2 e−V dvol
), a subsequence converges weakly in H 1 (M, µ) and
R g 2
2
strongly in L (M, µ) to g ≥ 0 with
R M g dµ = 1; if g ≡ 1, then writing gk = 1 + wk with
2

|∇gk |2

wk dµ = O(∥wk ∥22 ) gives lim inf Ent (g2 ) ≥ λM > αM , contradiction. Hence g is nonconstant
µ k
and solves the Euler–Lagrange equation
R

Lg + αM g log g = 0
6

(19)


weakly on M (with 0 log 0 := 0). Because |g log g| ≤ Cδ (1 + g 1+δ ) is strictly subcritical for
every δ > 0, Moser iteration gives g ∈ L∞ (M ), whence Lg ∈ L∞ (M ) and Calderón–Zygmund
/ Schauder elliptic regularity imply g ∈ C 1,γ (M ) globally and g ∈ C ∞ on {g > 0}.
To prove g > 0 everywhere on M directly (adapting Vázquez’s radial barrier [10] to the
weighted manifold operator L), suppose for contradiction that Z := {g = 0} is nonempty.
Since g ̸≡ 0 and M is connected, there exists a geodesic ball BR (x0 ) ⊂ {g > 0} (R smaller
than half the injectivity radius of M ) tangent to Z at a point p ∈ ∂BR (x0 ) ∩ Z. On the
annulus A := BR (x0 ) \ BR/2 (x0 ), the geodesic distance r(x) = dg (x, x0 ) is smooth with
|∇r| = 1, and M0 := supx∈A |Lr(x)| < ∞.R Set β(t) := αM t log(1/t) for t ∈ [0, e−1 ], which is
strictly increasing on [0, e−1 ] with B(t) := 0t β(τ ) dτ = α2M t2 (log 1t + 12 ) satisfying the Osgood
condition

R e−1
0

B(t)−1/2 dt = +∞. For δ > 0, let ψδ solve the 1D ODE
ψδ′′ (s) − M0 ψδ′ (s) = β(ψδ (s)),

ψδ (0) = 0,

ψδ′ (0) = δ > 0.

d 1 −2M0 s
While ψδ (s) ∈ [0, e−1 ], multiplying by e−2M0 s ψδ′ (s) gives ds
(2e
(ψδ′ )2 ) = e−2M0 s β(ψδ )ψδ′ ≤
p
d
′
M0 s δ 2 + 2B(ψ (s)) and therefore
δ
ds B(ψδ ), whence ψδ (s) ≤ e

Z ψδ (s)
0

dt
p
≤
2
δ + 2B(t)

Z s

eM0 τ dτ.

0

Because 0y B(t)−1/2 dt = +∞ for every y > 0, monotone convergence forces ψδ (R/2)
→ 0+ as

−1
+
δ → 0 . Choose δ > 0 small enough that 0 < ψδ (R/2) < min e , min∂BR/2 (x0 ) g , and define
v(x) := ψδ (R − r(x)) on A. Since ψδ′ > 0, on A we have
R

Lv(x) = ψδ′′ (R − r) − (Lr) ψδ′ (R − r) ≥ ψδ′′ (R − r) − M0 ψδ′ (R − r) = β(v(x)),
while Lg = β(g) on A and v ≤ g on ∂A. If g − v attained a negative minimum at an interior
point q ∈ A, then 0 ≤ g(q) < v(q) < e−1 would yield 0 ≤ L(g − v)(q) ≤ β(g(q)) − β(v(q)) < 0
(strict monotonicity of β on [0, e−1 ]), a contradiction. Thus g ≥ v on A, which forces the
inward normal derivative at p to satisfy ∂in g(p) ≥ ψδ′ (0) = δ > 0, contradicting ∇g(p) = 0 at
the interior global minimum p of g ∈ C 1 (M ). Consequently g > 0 everywhere on M , so g log g
is smooth and g ∈ C ∞ (M ) solves (19) classically.
Step 2: Exact saturation G(g 2 ) = αM I(g 2 ). Applying Lemma 2.1 to u = g and substituting
Lg = −αM g log g, integration by parts gives
1
G(g 2 ) =
4

Z

(Lg)(−αM g log g) − αM (log g)|∇g|2 dµ


M Z

= αM

ZM

= αM

M

⟨∇g, ∇(g log g)⟩ dµ − αM
(1 + log g)|∇g| dµ − αM
2

Z
ZM
M

(log g)|∇g|2 dµ
(log g)|∇g| dµ = αM
2

Z
M

|∇g|2 dµ =

αM
I(g 2 ).
4

∞ (M ) → R by
Step 3: Exact first-variation cancellation. Define the smooth functional J : C+

J(u) :=


1
G(u2 ) − αM I(u2 ) =
4

Z


(Lu)2 +

M

Lu
|∇u|2 − αM |∇u|2 dµ.
u


By Step 2, J(g) = 0. For any test function ϕ ∈ C ∞ (M ), the first variation at g is
δJ(g)[ϕ] =
=

d
J(g + εϕ)
dε ε=0
Z
M


Lϕ
Lg
Lg
2(Lg)(Lϕ) +
|∇g|2 − 2 |∇g|2 ϕ + 2 ⟨∇g, ∇ϕ⟩ − 2αM ⟨∇g, ∇ϕ⟩ dµ.
g
g
g


7


Substitute Lg = −αM g log g and integrate the first term by parts:
2

Z
M

(Lg)(Lϕ) dµ = −2αM

Z
M

(g log g)(Lϕ) dµ = 2αM

Z
M

(1 + log g)⟨∇g, ∇ϕ⟩ dµ.

Summing the first, fourth, and fifth terms yields the pointwise identity
2αM (1 + log g) − 2αM log g − 2αM ⟨∇g, ∇ϕ⟩ ≡ 0


(formalized in universal_separation_variational_cancellation). Integrating Lϕ by
parts in the second term leaves purely
δJ(g)[ϕ] =

Z
M

|∇g|2
Ψ(g) := L
g

Ψ(g) ϕ dµ,

!

−

Lg
|∇g|2 .
g2

(20)

Step
4: Bochner positivity at the global maximum and downward bump. Since M is compact,
R
2
M g dµ = 1, and g is nonconstant, g attains its global maximum at some x1 ∈ M with
g(x1 ) > 1 and ∇g(x1 ) = 0. From (19),
∆g g(x1 ) = Lg(x1 ) = −αM g(x1 ) log g(x1 ) < 0,
because the drift term −⟨∇V (x1 ), ∇g(x1 )⟩ vanishes at x1 . Let h := |∇g|2 . Then h(x1 ) = 0
and ∇h(x1 ) = 2(∇2 g)(∇g) x1 = 0, so both the quotient rule and the drift term simplify
identically at x1 :
h
Lh(x1 )
∆g (|∇g|2 )(x1 )
(x1 ) − 0 =
=
.
g
g(x1 )
g(x1 )

 

Ψ(g)(x1 ) = L

By Bochner’s formula 12 ∆g (|∇g|2 ) = ∥∇2 g∥2HS + ⟨∇g, ∇∆g g⟩ + Ricg (∇g, ∇g) evaluated at
∇g(x1 ) = 0, together with Cauchy–Schwarz ∥∇2 g∥2HS ≥ n1 (∆g g)2 , we obtain
Ψ(g)(x1 ) =

2
2
2 ∥∇2 g(x1 )∥2HS
2 (∆g g(x1 ))2
2αM
≥
=
g(x1 ) log g(x1 ) > 0.
g(x1 )
n g(x1 )
n

(21)

By continuity of Ψ(g), there exists a neighborhood U ∋ x1 on which
Ψ(g) > 0. Taking any
R
nonnegative ϕ ∈ Cc∞ (U ) with ϕ(x1 ) > 0, we have δJ(g)[−ϕ] = − U Ψ(g) ϕ dµ < 0. Hence, for
sufficiently small ε > 0, gε := g−εϕ > 0 is smooth, nonconstant, and satisfies J(gε ) < J(g) = 0,
i.e., ΛM ≤ G(gε2 )/I(gε2 ) < αM .
Proof of Corollary
1.2. Let −LQ = λM Q with M Q2 dµ = 1 and (replacing Q by −Q if
R
necessary) M Q3 dµ > 0. Since M is compact, Q ∈ L∞ (M ), so fε := 1 + εQ > 0 for small
ε > 0. Expanding as ε → 0+ :
R

ε2 |∇Q|2
dµ = ε2
|∇Q|2 dµ − ε3
1
+
εQ
M
M
Z
λM 3
2
3
= λM ε −
ε
Q dµ + O(ε4 ),
2
M

I(1 + εQ) =

where we used
Meanwhile,

R

Z

Z

Z
M

Q|∇Q|2 dµ + O(ε4 )

λM R
1R
1R
2
2
2
3
M Q|∇Q| dµ = 2 M ⟨∇(Q ), ∇Q⟩ dµ = − 2 M Q LQ dµ = 2
M Q dµ.

2 Ent(1 + εQ) = 2

1
(1 + εQ) log(1 + εQ) dµ = ε2 − ε3
3
M

Z

Z
M

Q3 dµ + O(ε4 ).

Dividing gives
I(1 + εQ)
1
= λM 1 − ε
Q3 dµ + O(ε2 ) < λM
2 Ent(1 + εQ)
6 M


Z

8


for sufficiently small ε > 0, whence αM < λM and Theorem 1.1 yields ΛM < αM < λM .
On RPd−1 (d ≥ 3), the first even spherical harmonic space H2 (S d−1 ) has eigenvalue
e
λRPd−1 = 2d and contains the zonal eigenfunction Q(σ)
= dσ12 − 1. Using the standard
R
(2k−1)!!
Gaussian-to-sphere moments S d−1 σ12k dσ = d(d+2)···(d+2k−2)
(k = 1, 2, 3), a direct rational
calculation gives
Z
S d−1

(dσ12 − 1)3 dσ =

15d2 − 9d(d + 4) + 2(d + 2)(d + 4)
8(d − 1)(d − 2)
=
>0
(d + 2)(d + 4)
(d + 2)(d + 4)

∀d ≥ 3.

Hence Λd < αd < 2d for every d ≥ 3.
Remark 2.2. Corollary 1.2 highlights the geometric role of the Z2 -quotient: on the sphere
S d−1 , the first eigenfunctions are odd and have vanishing cubic moment (while Bakry–Émery
curvature Ric = d − 2 and spectral gap λS d−1 = d − 1 independently yield the equality
ΛS d−1 = αS d−1 = λS d−1 = d − 1 [6, 1]); passing to even functions on RPd−1 removes the
Q 7→ −Q sign symmetry and creates a strictly positive cubic moment for prolate harmonics
dσ12 − 1, triggering strict separation Λd < αd < 2d.

3

Exact Traceless-Hessian Defect Identity and Universal Strict
Improvement for All d ≥ 3

3.1

Proof of Theorem 1.3

∞ (S d−1 ) be positive and nonconstant, and set
Proof of Theorem 1.3. Let g ∈ Ceven

A :=

Z
S d−1

∆g
B :=
|∇g|2 dσ,
d−1
g
S
Z

(∆g) dσ,
2

D :=

Z

|∇g|2 dσ.

S d−1

By Lemma 2.1, 41 G(g 2 ) = A + B and 14 I(g 2 ) = D.
For any real parameter β ∈ R, expand the L2 -norm of the traceless symmetric 2-tensor
˚
˚ 2 g − β (∇g⊗∇g)
Wβ (g) := ∇
on S d−1 :
g

Z
S

∥Wβ (g)∥2HS dσ =
d−1

Z
S d−1

+ β2

˚ 2 g∥2HS dσ − 2β
∥∇

˚ ∇g)⟩
˚ 2 g, (∇g ⊗
⟨∇
dσ
g
S d−1

Z

˚ ∇g)∥2
∥(∇g ⊗
HS
dσ.
g2
S d−1

Z

We evaluate each of the three integrals in (22) explicitly in terms of A, B, D :=
R
4
dσ:
and R := S d−1 |∇g|
g2
1. By the integrated Bochner identity on S d−1 (Ric = (d − 2)gS d−1 ),
1
2)D, and subtracting the trace component d−1
(∆g)2 yields
Z
S d−1

˚ 2 g∥2 dσ =
∥∇
HS

R

R

(22)

2
S d−1 |∇g| dσ,

∥∇2 g∥2HS = A − (d −

d−2
A − (d − 2) D.
d−1

˚ ∇g) = ∇g ⊗ ∇g − |∇g|2 g d−1 is traceless and symmetric, its squared
2. Since (∇g ⊗
d−1 S
Hilbert–Schmidt norm is pointwise
˚ ∇g)∥2 = |∇g|4 −
∥(∇g ⊗
HS
so the third integral equals β 2 d−2
d−1 R.
9

1
d−2
|∇g|4 =
|∇g|4 ,
d−1
d−1


˚ ∇g)⟩ = ⟨∇2 g, ∇g ⊗ ∇g⟩ − 1 (∆g)|∇g|2 and the
˚ 2 g, (∇g ⊗
3. For the cross term, using ⟨∇
d−1
integration-by-parts identity
⟨∇2 g, ∇g ⊗ ∇g⟩
1
dσ =
g
2
S d−1

⟨∇(|∇g|2 ), ∇g⟩
dσ
g
S d−1


Z
1
1
∇g
1
dσ = − B + R,
=−
|∇g|2 div
2 S d−1
g
2
2

Z

Z

we obtain
˚ ∇g)⟩
˚ 2 g, (∇g ⊗
1
1
1
d+1
1
⟨∇
B+ R=−
dσ = −
+
B + R.
g
2 d−1
2
2(d − 1)
2
S d−1


Z

Substituting these three exact identities into (22) gives
Z
S d−1

∥Wβ (g)∥2HS dσ =

The singular quartic term R =

d−2
d+1
A − (d − 2) D + β
B+β
d−1
d−1
R |∇g|4
g2


d−2
β − 1 R.
d−1


(23)

dσ vanishes identically at the unique nonzero choice
β ∗ :=

d−1
,
d−2

(24)

for which (23) simplifies to the exact linear relation
Z
S d−1

∥Wβ ∗ (g)∥2HS dσ =

d−2
d+1
A − (d − 2) D +
B.
d−1
d−2

(25)

Solving (25) for B and adding A yields
d−2
d−2
∥Wβ ∗ (g)∥2HS dσ + (d − 2)D −
A
A+B =A+
d + 1 S d−1
d−1
Z
(d − 1)(d + 1) − (d − 2)2
(d − 2)2
d−2
=
A
+
D
+
∥Wβ ∗ (g)∥2HS dσ
d2 − 1
d+1
d + 1 S d−1
Z
4d − 5
(d − 2)2
d−2
= 2
A+
D+
∥Wβ ∗ (g)∥2HS dσ.
d −1
d+1
d + 1 S d−1
Z


Finally, writing A = 2d D + (A − 2d D) and observing the exact rational identity
4d − 5
(d − 2)2
2d(4d − 5) + (d − 2)2 (d − 1)
d3 + 3d2 − 2d − 4
1
·
2d
+
=
=
=d+3−
2
2
2
d −1
d+1
d −1
d −1
d−1
(the rational weights and constant recovery in (10) are formalized in defect_weight_partition
and defect_ji_constant_recovery, while the cleared-denominator quadratic identity linking
Ji’s β-family to β ∗ is formalized in defect_full_quadratic_identity), dividing by D =
R
|∇g|2 dσ > 0 yields (10). Since g is even and nonconstant, the Rayleigh quotient of −∆ on
L
d−1 ) satisfies A/D ≥ 2d, so both remainder terms are nonnegative.
m≥1 H2m (S
Remark 3.1 (Numerical diagnostic of the slack decomposition). As a numerical observation (not
an analytic consequence of Theorem 1.3), high-precision optimization of G/I over axisymmetric
test functions on RP2 (d = 3, Λ3 ≈ 5.72997) and RP3 (d = 4, Λ4 ≈ 7.20263) indicates that on
the approximate extremizers, the dropped traceless-Hessian defect accounts for 96.2% of the
gap Λ3 − 5.5 (0.22117 out of 0.22997) in d = 3 and 90.8% of Λ4 − 20
3 (0.48684 out of 0.53597)
in d = 4. This motivated coupling the spectral excess A/D − 2d with a positive lower bound
on ∥Wβ ∗ (g)∥2L2 in Section 4.
10


3.2

Proof of Theorem 1.4

1
We now prove that Λd > d + 3 − d−1
strictly in every dimension d ≥ 3 by a completely analytic,
computer-free compactness argument requiring no H 2 ,→ L∞ Sobolev embedding.
1
Proof of Theorem 1.4. Suppose for contradiction that Λd = d + 3 − d−1
for some d ≥ 3. Then
∞
d−1 ) normalized by
there
exists
a
sequence
of
smooth
positive
even
functions
g
∈
C
(S
k
even
R
2
S d−1 |∇gk | dσ = 1 such that, by Theorem 1.3,

Z

Z

(∆gk ) dσ → 2d,
2

S d−1

∥Wβ ∗ (gk )∥2HS dσ → 0

S d−1

(k → ∞).

(26)

Decompose gk = g0,k + Qk + rk orthogonally in L2 (S d−1 ), where g0,k = S d−1 gk dσ > 0,
L
Qk ∈ H2 (S d−1 ), and rk ∈ m≥2 H2m (S d−1 ). Because −∆ has eigenvalue 2d on H2 and
eigenvalues µm = 2m(2m + d − 2) ≥ 4(d + 2) on H2m (m ≥ 2),
R

Z
S d−1

(∆gk )2 dσ − 2d

Z
S d−1

|∇gk |2 dσ =

Z

(∆rk )2 − 2d |∇rk |2 dσ ≥


S d−1

d+4
2d + 4

Z
S d−1

(∆rk )2 dσ.

Hence (26) forces rk → 0 strongly in H 2 (S d−1 ), and in particular |∇Qk |2 dσ → 1. Passing
to a subsequence
in the finite-dimensional space H2 (S d−1 ), Qk → Q ∈ H2 (S d−1 ) in C ∞ (S d−1 )
R
2
with |∇Q| dσ = 1 (so Q ̸≡ 0). We distinguish two cases according to the positive sequence
g0,k .
R

Case 1: g0,k → +∞
along a subsequence. Notice that by the pointwise norm identity
q
d−2
˚
∥(∇g ⊗ ∇g)∥HS =
|∇g|2 and the triangle inequality in L2 (S d−1 ),
d−1

s

˚ ∇gk )
(∇gk ⊗
d − 1 |∇gk |2
= β∗
d−2
gk
gk
L2 (S d−1 )
L2 (S d−1 )
˚ 2 gk ∥L2 (S d−1 ) + ∥Wβ ∗ (gk )∥L2 (S d−1 ) ≤ Cd
≤ ∥∇

uniformly in k, because ∥gk − g0,k ∥H 2 is uniformly bounded! Now Rsplit S d−1 = Gk ∪ Bk where
1
1
|∇gk |2 = 2d
Bk := {gk < g0,k /2}. By Poincaré’s inequality ∥Qk + rk ∥2L2 ≤ 2d
, Chebyshev’s
2
inequality gives |Bk | ≤ d g2 → 0. Therefore:
0,k

|∇gk |2
2
dσ ≤
d−1
gk
g0,k
S

Z

Z
Gk

|∇gk |2 dσ + |Bk |1/2

|∇gk |2
2
≤
+ Cd |Bk |1/2 → 0.
gk
g
0,k
2
L

˚ 2 Q ∈ L∞ (S d−1 ). On
Now pair Wβ ∗ (gk ) in L2 (S d−1 ) with the smooth bounded tensor T := ∇
˚2Q
˚ 2 gk → ∇
one hand, |⟨Wβ ∗ (gk ), T ⟩L2 | ≤ ∥Wβ ∗ (gk )∥L2 ∥T ∥L2 → 0. On the other hand, since ∇
strongly in L2 (S d−1 ) while

R ⟨(∇gk ⊗∇g
˚ k ),T ⟩
gk

˚ 2 Q⟩L2 =
0 = lim ⟨Wβ ∗ (gk ), ∇
k→∞

=

d−2
d−1

Z
S d−1

dσ ≤ ∥T ∥L∞

Z
S d−1

(∆Q)2 dσ − (d − 2)

R |∇gk |2
gk

dσ → 0, we obtain

˚ 2 Q∥2 dσ
∥∇
HS
Z
S d−1

|∇Q|2 dσ =

(d − 2)(d + 1)
> 0,
d−1

a contradiction.
Case 2: g0,k → g0 ∈ [0, ∞) along a subsequence. Then gk → g∞ := g0 + Q strongly in
˚ 2 gk → ∇
˚ 2 Q, and
H 2 (S d−1 ). Passing to a further subsequence, gk → g∞ , ∇gk → ∇Q, ∇
d−1
Wβ ∗ (gk ) → 0 pointwise a.e. on S . Since gk > 0, g∞ = g0 + Q ≥ 0 everywhere on S d−1 .
Because Q ∈ H2 (S d−1 ) is a nonconstant quadratic form, after an O(d) rotation we may write
P
P
Q(x) = di=1 λi x2i with λ1 ≥ λ2 ≥ · · · ≥ λd , di=1 λi = 0, and λ1 > 0 > λd . The zero set
11


{g∞ = 0} is algebraic of measure zero; on the dense open set {g∞ > 0}, Wβ ∗ (g∞ ) = 0 a.e. and
hence by continuity everywhere, giving the global polynomial tensor identity on S d−1 :
˚2Q =
(g0 + Q) ∇

d−1
˚ ∇Q)
(∇Q ⊗
d−2

on S d−1 .

(27)

Since g∞ ≥ 0, we have g0 ≥ −λd > 0. Note that at any coordinate pole em ∈ S d−1 ,
∇Q(em ) = 0 and the tangential Hessian of Q in the orthonormal basis {ej : j ̸= m} of
Tem S d−1 is diagonal with entries 2(λj − λm ).
• Subcase 2a (g0 + λd > 0): Evaluating (27) at ed (where ∇Q(ed ) = 0 and g0 + Q(ed ) > 0)
˚ 2 Q(ed ) = 0, hence λ1 = λ2 = · · · = λd−1 =: µ > 0 and λd = −(d − 1)µ.
forces ∇
˚ 2 Q(e1 ) = 0, which
Evaluating (27) at e1 (where ∇Q(e1 ) = 0 and g0 +λ1 > 0) then forces ∇
2
contradicts the fact that the d − 1 ≥ 2 diagonal entries of ∇ Q(e1 ) are (0, . . . , 0, −2dµ),
not all equal.
• Subcase 2b (g0 + λd = 0): Evaluating (27) at e1 (where g0 + λ1 = λ1 − λd > 0 and
∇Q(e1 ) = 0) forces λ2 = · · · = λd =: −µ < 0 and λ1 = (d − 1)µ, whence g0 = µ
and g∞ (x) = dµ x21 . Along the meridian x(θ) = cos θ e1 + sin θ e2 with θ ∈ (0, π/2),
′ (θ) = −2dµ cos θ sin θ, (∇
˚ 2 g∞ )11 =
direct differentiation gives g∞ (θ) = dµ cos2 θ, g∞
d−2
d−2
2
2 2
2
2
˚
d−1 · 2dµ sin θ, and ((∇g∞ ⊗ ∇g∞ ))11 = d−1 · 4d µ cos θ sin θ. The (1, 1)-component
˚ ∇g∞ ) is therefore
˚ 2 g∞ − d−1 (∇g∞ ⊗
of g∞ ∇
d−2

d−2
2d3 µ2
2d µ cos θ sin θ
−2 =−
cos2 θ sin2 θ < 0
d−1
d−1
2 2

2

2


(formalized in all_dim_prolate_contradiction), contradicting (27).
1
Both cases lead to contradiction, proving Λd > d + 3 − d−1
for all d ≥ 3.

4

Certified Pinning of Λ3 and α3 : Proof of Theorem 1.5

4.1

Exact Telescoping Sobolev Inequality on RP2 and Singularity-Free
Barrier

∞ (S 2 ),
Specializing Theorem 1.3 to d = 3 gives, for any smooth positive even g ∈ Ceven

˚
˚ 2 g − 2 (∇g ⊗ ∇g) .
W
(g)
:=
∇
2
2
4
g
S 2 |∇g| dσ
S 2 |∇g| dσ
(28)
R
L
2
2
2
Normalize g = g0 + Q + r (g0 > 0, Q ∈ H2 (S ), r ∈ m≥2 H2m (S )) so that S 2 |∇Q| dσ = 1
7
71
(if Q ≡ 0, then A/D ≥ µ2 = 20 and (28) immediately gives G/I ≥ 11
2 + 8 (20 − 6) = 4 =
17.75 > 5.71). Define the high-mode spectral excess
G(g 2 )
11 7
=
+
2
I(g )
2
8

!
R
R
2
1 S 2 ∥W (g)∥2HS dσ
2 (∆g) dσ
S
R
R
−6 +
,

ε := E1 (r) :=

Z
S2

(∆r)2 − 6 |∇r|2 dσ ≥ 0.

(29)


Since −∆ has eigenvalues µm = 2m(2m + 1) ≥ 20 on H2m (m ≥ 2), the following exact sharp
bounds hold on r:
Lemma 4.1 (Exact High-Mode Sobolev and Energy Inequalities on RP2 ). For every r ∈
L
2
m≥2 H2m (S ) with E1 (r) = ε,
1
ε,
|∇r| dσ ≤
2
14
S
1
∥r∥2L∞ (S 2 ) ≤
ε,
20

Z

2

10
ε,
(∆r) dσ ≤
2
7
S
1
∥r∥2L2 (S 2 ) ≤
ε.
280
Z

2

12

Z
S2

˚ 2 r∥2 dσ ≤
∥∇
HS

9
ε,
14

(30)
(31)


Proof. Expanding r = m≥2 r2m in spherical harmonics with µm = 2m(2m + 1) ≥ 20, we have
µm
20
10 µm −2
18
9
1P
9
˚2 2
µm (µm − 2)∥r2m ∥22 ≤ 14
µm − 6 ≥ 14, µm
ε,
−6 ≤ 14 = 7 , µm −6 ≤ 14 = 7 (so ∥∇ r∥L2 = 2
formalized in rp2_traceless_hessian_energy_ratio and rp2_high_mode_poincare), and
µm (µm − 6) ≥ 20 · 14 = 280. For ∥r∥L∞ , the addition theorem on S 2 yields ∥r2m ∥L∞ (S 2 ) ≤
√
4m + 1 ∥r2m ∥L2 (S 2 ) , whence Cauchy–Schwarz gives
P

∥r∥2L∞ (S 2 ) ≤
=

∞
X

4m + 1
µ (µ − 6)
m=2 m m

! ∞
X

µm (µm − 6)∥r2m ∥2L2

m=2

∞
X

4m + 1
ε.
2m(2m + 1)(2m − 2)(2m + 3)
m=2
!

The series telescopes identically:
1
1
4m + 1
=
−
,
2m(2m + 1)(2m − 2)(2m + 3)
4(m − 1)(2m + 1) 4m(2m + 3)
1
1
1
so every partial sum equals 20
(formalized by induction in sobolev_partial_
− 4m(2m+3)
< 20
1
sum_closed_form and sobolev_partial_sum_lt_one_twentieth), summing to exactly 20
.

High-ε Cutoff. Since
already gives

R

|∇g|2 = 1 +

R

ε
|∇r|2 ≤ 1 + 14
, dropping the defect term in (28)

7
G(g 2 ) 11
8ε
−
≥
ε .
I(g 2 )
2
1 + 14

(32)

27
7·27 1400
21
Whenever ε ≥ 100
, the right-hand side is at least 8·100
· 1427 = 1323
5708 > 0.2317 > 100 (formalized
in high_eps_cutoff), immediately certifying Λ3 > 5.731 > 5.71. Thus we may restrict to
27
ε ∈ [0, 100
).

Singularity-Free Polynomial Barrier. To avoid any division by g (which may approach 0
near arg min Q), multiply W (g) by g and apply Cauchy–Schwarz against an arbitrary smooth
traceless symmetric test 2-tensor T on S 2 :
R
Z
S2

∥W (g)∥2HS dσ ≥

S 2 ⟨g W (g), T ⟩ dσ
2
2
S 2 g ∥T ∥HS dσ

R

2
+

(33)

.

˚ ∇Q), so that g W (g) = (g0 + Q + r)(H +
˚ 2 Q, and QQ := (∇Q ⊗
Write gq := g0 + Q, H := ∇
˚ ∇(Q + r)) decomposes cleanly into orders 0, 1, and 2 in r:
˚ 2 r) − 2 (∇(Q + r) ⊗
∇
Z
S2

⟨g W (g), T ⟩ dσ =

Z

⟨gq H − 2 QQ, T ⟩ dσ +

S2

{z

|

+

}

=:v0 (T )

Z
S2

|

Z
S2

˚ 2 r + rH − 4 (∇Q ˚
⟨gq ∇
⊗ ∇r), T ⟩ dσ

|

{z

}

=:L1 (T )[r]

˚ ∇r), T ⟩ dσ .
˚ 2 r − 2 (∇r ⊗
⟨r ∇
{z

=:Q2 (T )[r]

}

Let us bound L1 , Q2 , and the denominator rigorously in terms of ε = E1 (r):
1. Exact H −2 operator norm of L1 (T ): Integrating by parts, L1 (T )[r] =
∞ (S 2 ) is
where the scalar field Φ(T ) ∈ Ceven
Φ(T ) = div2 (gq T ) + ⟨H, T ⟩ + 4 div T (∇Q) .


13

R

S 2 r Φ(T ) dσ,


Decomposing Φ(T ) = m≥0 Φ2m (T ) in spherical harmonics (in fact Φ(T ) has degree
L
at most 8 when T is chosen from our polynomial basis below!), since r ∈ m≥2 H2m ,
Cauchy–Schwarz yields the exact spectral bound
P

|L1 (T )[r]| ≤

q

ML (T )

√

X ∥Φ2m (T )∥2L2 (S 2 )

ML (T ) :=

ε,

µm (µm − 6)

m≥2

(34)

.

˚ ∇r)∥HS = √1 |∇r|2 ,
2. Quadratic remainder Q2 (T ): By Lemma 4.1 and ∥(∇r ⊗
2
˚ 2 r∥L2 +
|Q2 (T )[r]| ≤ ∥T ∥L∞ ∥r∥L2 ∥∇


where Cquad :=

q


√
2∥∇r∥2L2 ≤ Cquad ∥T ∥L∞ ε,

(35)

√
2
9
3920 + 14 .

3. Denominator: By Minkowski’s inequality and Lemma 4.1,
Z
S

2

g ∥T ∥2HS dσ
2

1/2

≤

Z
2
| S

gq2 ∥T ∥2HS dσ
=:

≤

√{z

1/2

+∥r∥L2 ∥T ∥L∞

}

(36)

G0 (T )

q

G0 (T ) + √

√
1
∥T ∥L∞ ε.
280

Inserting (34)–(36) into (28) and (33) yields the universal quantitative lower bound

G(g 2 ) 11
−
≥
I(g 2 )
2


p
 2
√
7
1  v0 (T ) − ML (T ) ε − Cquad ∥T ∥L∞ ε + 
p
ε+
√
8
4
G0 (T ) + √ 1 ∥T ∥L∞ ε
280

ε
1 + 14

(37)

.

Reduction and 4-Tensor Basis. Because Q ∈ H2 (S 2 ) satisfies |∇Q|2 =
O(3)-Invariant
R 2
6 Q = 1, after an O(3) Rrotation Q(x) = λ1 x21 + λ2 x22 + λ3 x23 with λ1 + λ2 + λ3 = 0 and
P
2 P 2
λ21 + λ22 + λ23 = 54 (since S 2 ( λi x2i )2 dσ = 15
λi = 16 ). Thus the O(3)-orbit of Q is
parameterized by the single cubic invariant
R

s := λ31 + λ32 + λ33 ∈ [−smax , smax ],

smax =

r

125
,
384

15
and the minimum eigenvalue λmin = mini λi obeys the depressed cubic 6λ3min −p
2s = 0
4 λmin −p
(formalized in o3_depressed_cubic and o3_smax_bound), mapping λmin ∈ [− 5/6, − 5/24]
15
3
bijectively
and
p
p algebraically onto s = 3λmin − 8 λmin ∈ [−smax , smax ]. Notice the exact identity
1
5/24 = 2 5/6, which gives the singularity-free linear parameterization

5
α
1−
,
6
2

r 

λmin (α) = −
q


α ∈ [0, 1],

(38)

with λmax (α) = 21 −λmin + 52 − 3λ2min .
Furthermore, positivity g = g0 + Q + r > 0 at arg min Q forces g0 + λmin + r(xmin ) > 0.
Defining the excess texc := g0 + λmin , whenever texc < 0 Lemma 4.1 imposes the strict coupling


r

|texc | < ∥r∥L∞ (S 2 ) ≤

ε
=⇒ ε > 20 t2exc .
20

(39)

1162
27
In particular, if texc ≤ − 10000
, then ε > 20(0.1162)2 = 0.2700488 > 100
, which is already
certified by the high-ε cutoff!

14


We now select T from the 4-dimensional O(3)-equivariant traceless tensor basis
B = {T0 , T1 , T2 , T3 } := {H, QH, QQ, Q H},
2

T =

3
X

(40)

ci Ti .

i=0

By O(3)-invariance, for every c ∈ Q4 , v0 (T ) = c⊤ v0 (s, g0 ), G0 (T ) = c⊤ G0 (s, g0 )c, and
ML (T ) = c⊤ ML (s, g0 )c are exact low-degree polynomials in Q[s, g0 ] of degree at most 2 in s.
Their complete exact rational coefficients are printed in Tables 2–4 of Appendix A, derived
from first principles in pure Fraction arithmetic across 4 overdetermined integer traceless
triples in C01 of scripts/verify_zero_float.py (all 104/104 entries exact), and additionally
cross-checked against triaxial S 2 quadrature to < 10−11 in pytest. For instance, for T = H:
v0 (H) = 2g0 −

128
s,
35

G0 (H) = 2g02 −

64
5
s g0 + ,
35
21

ML (H) =

648
.
1715

To bound ∥T ∥L∞ (S 2 ) rigorously without any spherical grid search, we establish exact algebraic
pointwise envelopes on S 2 :
Lemma 4.2 (Exact Pointwise L∞ Envelopes on S 2 ). For every Q ∈ H2 (S 2 ) with
P
1 ( λ2i = 45 ) and every x ∈ S 2 :
∥H(x)∥2HS ≤ 5 − 6 Q(x)2 ,

r

∥QQ(x)∥HS ≤

25
.
8

R

|∇Q|2 dσ =

(41)

Consequently, for T = c0 H + c1 QH + c2 QQ + c3 Q2 H,
∥T ∥L∞ (S 2 ) ≤

max

q∈[λmin ,λmax ]

|c0 + c1 q + c3 q |
2

q

5 − 6q 2 + |c2 |

r

25
.
8

(42)

Proof. At any x ∈ S 2 , let q = Q(x) = x⊤ Ax and w = ∥Ax∥2 =
λ2i x2i . Since ∇Q =
2
2
2
2(Ax − qx), |∇Q| = 4(w − q ). For the tangential Hessian ∇ Q = 2Atan − 2qI2 on Tx S 2 , we
have Tr(Atan ) = Tr(A) − q = −q, ∆Q = −6q, and Tr(A2tan ) = Tr(A2 ) − 2w + q 2 = 54 − 2w + q 2 ,
so
∥∇2 Q∥2HS = 4 Tr(A2tan ) − 8q Tr(Atan ) + 8q 2 = 5 − 8w + 20q 2 .
P

Subtracting 12 (∆Q)2 = 18q 2 yields the exact pointwise identity ∥H(x)∥2HS = 5 − 8w + 2q 2 =
5−8(w −q 2 )−6q 2 ≤ 5−6q 2 since w −q 2 = 14 |∇Q|2 ≥ 0. For QQ, ∥QQ(x)∥HS = √12 |∇Q(x)|2 =
√
P
P 2 2
2 2(w − q 2 ); since q =
λi x2i and w =
λi xi are the mean and second moment of a
probability distribution on [λmin , λmax ], Popoviciu’s inequality and the spread bound (λmax −
P
λmin )2 ≤ 2 λ2i = 52 (formalized in o3_spread_envelope) give w − q 2 ≤ 14 (λmax − λmin )2 ≤ 58 ,
√

hence ∥QQ(x)∥HS ≤ 5 4 2 =
yields (42).

q

25
8 .

Applying the triangle inequality and Q(x) ∈ [λmin , λmax ]

571
Complete Certification of Λ3 ≥ 100
(Tail + 1,448-Box Dyadic Partition). The
parameter space (α, texc ) ∈ [0, 1] × (−∞, ∞) is partitioned exhaustively into three disjoint
regions:
1162
27
1. Negative excess tail (texc ≤ − 10000
): By (39), ε > 20 t2exc > 100
, so (32) yields Λ3 >
5.731 > 5.71.

2. Large-g0 analytic tail (g0 ≥ 4): Taking the single tensor T = g0−1 H with u := g0−1 ∈ [0, 14 ]
√
and applying the uniform L∞ envelope ∥T ∥L∞ ≤ 5 u from Lemma 4.2, we obtain
64
5 2
648 2
v0 (T ) = 2 − 128
35 su, G0 (T ) = 2 − 35 su + 21 u , and ML (T ) = 1715 u . Evaluating (37)
over the single joint interval box (u, s) ∈ [0, 41 ] × [−smax , smax ] (conservatively enclosing
15


all (u, s) simultaneously rather than subdividing,
which trades pointwise slack ≈ 5.80
p
√
for a one-box proof) and bisecting ε ∈ [0, 27/100] in 40-digit mpmath.iv certifies
Λ3 ≥ 5.73620472 > p
5.71 (C02). Note that at the upper boundary texc = 18
5 = 3.6,
g0 = −λmin + texc ≥ 5/24 + 3.6 > 4.056 > 4, overlapping the tail strictly.
3. Compact core [0, 1]2 (interval-arithmetic certified, outside Lean): Parameterize (α, β) ∈
1162
[0, 1]2 with λmin (α) as in (38) and texc (β) = − 10000
+ 37162
10000 β ∈ [−0.1162, 3.6]. Certificate
certs/lambda3_box_certificate.json provides 1,448 exact dyadic rectangles [α0 , α1 ] ×
[β0 , β1 ] ⊂ [0, 1]2 (areas spanning 1/64 [39 boxes] down to 1/262,144 [230 deepest boxes at
1243
239
245 123
6821
depth 12], e.g. [ 119
128 , 256 ] × [ 1024 , 512 ] with rational barrier vector c = (− 10000 , − 10000 , 0, 1)
near the prolate active region ε ≈ 0.08) paired with explicit rational vectors c ∈ Q4 . In
C02, scripts/verify_zero_float.py verifies:
• Exact partition completeness: exact Fraction area sum equals 1/1, and sweep-line
verification over all 40 elementary α-strips confirms contiguous exact covering of
[0, 1] with zero gaps and zero overlaps;
• Outward-rounded interval positivity: on every single box, jointly centered Taylor
interval evaluation of c⊤ v0 , c⊤ G0 c, and c⊤ ML c in 40-digit mpmath.iv together with
√
21
adaptive u = ε interval bisection certifies (37) ≥ 100
(minimum verified box value
571
5.7100000026 ≥ 100 ).
Hence Λ3 ≥ 571
100 = 5.71.

4.2

Exact Rational-Root Quartic Upper Bounds for Λ3 and α3

To complement the certified lower bound, consider even axisymmetric quartic square-roots
g(z) = (z 2 + r1 )(z 2 + r2 ) (rj = a2j ∈ Q>0 , z = cos θ ∈ [−1, 1]) on S 2 . Because the surface
measure on S 2 is uniform in z ∈ [0, 1], all integrals reduce by partial fractions and the
R
2k
1
exact rational recurrence Jk (a2 ) = 01 z 2z+a2 dz = 2k−1
− a2 Jk−1 (a2 ), J0 (a2 ) = a1 arctan( a1 ), to
elementary closed forms in Q, arctan, and log:
289
2
2
1. Upper bound for Λ3 : Taking a1 = 17
20 , a2 = 4, i.e. gΛ (z) = (z + 400 )(z + 16), exact
rational integration gives
2)
G(gΛ
755395620064423881 31323142162234377
20
−
arctan
=
2
33251799712000
665035994240000
17
I(gΛ )
 
1
96162496659180
−
arctan
= 5.730175075196 . . . < 5.73018.
1039118741
4


In RPBakryEmery.lean, we certify this upper bound purely constructively via Machin
π
3
π
1
1
reduction arctan( 20
17 ) = 4 +arctan( 37 ) (using 4 = 4 arctan( 5 )−arctan( 239 )) and alternating Gregory series (quartic_lambda3_upper_bound_cert, atan_20_17_lower_bound, atan_
quarter_lower_bound), and independently confirm it in 55-digit mpmath.iv (reported to
16 decimal digits in C03).
17
1521
289
2
2
2. Upper bound for α3 : Taking a1 = 39
40 , a2 R= 10 , i.e. gα (z) = (z + 1600 )(z + 100 ), exact
1 2
31996944741943
integration yields I(gα2 ) = 47925341
1008000 , Z = 0 gα dz = 1612800000000 , and

149462626495912223
Ent(gα2 ) = −
+ Z log

92859702815943
4064256000000000
31996944741943
 
 
4101428810814543
40
39422348063141
10
+
arctan
+
arctan
,
286720000000000
39
2520000000000
17

16


2

I(gα )
giving α3 ≤ 2 Ent(g
= 5.802370361947 . . . < 5.80238. In RPBakryEmery.lean, every
2
α)
transcendental lower bound entering Ent(gα2 ) is proved constructively via Machin/Gregory
π
1
π
1
1
reductions arctan( 40
39 ) = 4 + arctan( 79 ) (with 4 = 4 arctan( 5 ) − arctan( 239 )) and
10
1
1
3
arctan( 17 ) = arctan( 3 )+arctan( 7 )+arctan( 44 ) together with the positive-term Mercator
7
series for log( 92859702815943
31996944741943 ) = 3 log( 5 )+log R0 (atan_40_39_machin_reduction, atan_40_
39_lower_bound, atan_10_17_machin_reduction, atan_10_17_lower_bound, log_alpha3_
arg_lower_bound, and quartic_alpha3_upper_bound_cert), and independently confirmed
in 55-digit mpmath.iv (reported to 16 decimal digits in C03).
√
√
571
571
Finally, by Theorem 1.1, Λ3 < α3 , and since 4 · 571
=
=
22.84
>
22,
2
Λ
≥
=
3
100
25
5
√
4.77912125 . . . > 22 (formalized in landau_3d_threshold_beats_sqrt22, beats_rothaus_1986,
and gap_reduction_factor). This completes the proof of Theorem 1.5.

5

High-Dimensional Asymptotics and Suboptimality of Ji’s
Ansatz: Proof of Theorem 1.6

5.1

Non-Asymptotic Symmetrized vMF Bounds and Second-Order Scaling

d−1
Let d ≥ 3, ν = d−2
2 , and consider the even radial test density fκ (z) = cosh(κz) on S
d−3

Γ(d/2)
(z = cos θ, normalized marginal dµd (z) = cd (1 − z 2 ) 2 dz with cd = √π Γ((d−1)/2)
).

Proof of Theorem 1.6(i)–(ii). By the classical Bessel representation of the von Mises–Fisher
partition function,
Zd (κ) :=
Aν (κ) :=

Z
S d−1

cosh(κz) dσ =

Z
S d−1

eκz dσ = Γ(ν + 1)

Iν+1 (κ)
Z ′ (κ)
= d
.
Iν (κ)
Zd (κ)

 −ν
κ

2

Iν (κ),

Integrating ∆S d−1 (cosh(κz)) = κ2 (1 − z 2 ) cosh(κz) − (d − 1)κz sinh(κz) over S d−1 gives the
exact identity
Z
S d−1

Let Sp (d, κ) :=

(1 − z 2 ) cosh(κz) dσ =

d−1 ′
d−1
Zd (κ) =
Aν (κ)Zd (κ).
κ
κ

(43)

p
of the Gamma function (Bohr–Mollerup),
S d−1 sech (κz) dσ. By log-convexity
q
d+1
d−1
d−1 2
d−1
2 d−3
2
≤ 1 for d ≥ 3,
Γ( d2 )2 < Γ( d−1
2 )Γ( 2 ) = 2 Γ( 2 ) , so cd <
2π . Since (1 − z )

R

cd ∞
πcd
π(d − 1)/2
S1 (d, κ) <
sech(y) dy =
<
,
κ −∞
κ
κ
p
Z
πcd
π(d − 1)/8
cd ∞
3
S3 (d, κ) <
sech (y) dy =
<
.
κ −∞
2κ
κ
p

Z

(44)

Bound on Λd . For u(θ) = log cosh(κ cos θ), we have u′ = −κ sin θ tanh(κz) and u′′ =
2
−κz tanh(κz) + κ2 sin2 θ sech2 (κz). Using sinh
cosh = cosh − sech and (43),
I(fκ ) = κ2

Z
S d−1

(1 − z 2 ) cosh(κz) − sech(κz) dσ ≥ κ(d − 1)Aν (κ)Zd (κ) − κ2 S1 (d, κ).


′ 2

(u )
2
−2 θ).
For radial u on S d−1 , ∥∇2 u∥2HS + (d − 2)|∇u|2 = (u′′ )2 + (d − 2) sin
2 θ (since cot θ + 1 = sin
sinh(κz)
Expanding (u′′ )2 cosh(κz), dropping the nonpositive cross term −2κ3 z(1 − z 2 ) cosh
≤0
2
(κz)

17


2

3
2
2 2
(as z sinh(κz) ≥ 0), and bounding sinh
cosh ≤ cosh in the z term and (1 − z ) ≤ 1 in the sech
term gives

G(fκ ) ≤ κ2

Z
S d−1

(d − 2 + z 2 ) cosh(κz) dσ + κ4 S3 (d, κ)


= κ2 (d − 1)Zd (κ) 1 −

Aν (κ)
κ


+ κ4 S3 (d, κ),

where we used d − 2 + z 2 = (d − 1) − (1 − z 2 ) and (43). Dividing by I(fκ ) and applying (44)
establishes (14).
Bound on αd . Observe that ψ(x) := log cosh(x) − x tanh(x) + log 2 satisfies ψ(0) = log 2 > 0,
ψ ′ (x) = −x sech2 (x) ≤ 0 for x ≥ 0, and limx→∞ ψ(x) = 0; hence log cosh(x) ≥ x tanh(x)−log 2
for all x ∈ R. Integrating against cosh(κz) gives
Ent(fκ )
1
=
Zd (κ)
Zd (κ)

Z
S d−1

cosh(κz) log cosh(κz) dσ − log Zd (κ) ≥ κAν (κ) − log Zd (κ) − log 2.

Meanwhile I(fκ ) ≤ κ2 (1 − z 2 ) cosh(κz) dσ = (d − 1)κAν (κ)Zd (κ). Dividing yields
R

d−1
log Zd (κ) + log 2
(d − 1)κAν (κ)
I(fκ )
 =
1+
,
≤
αd ≤
2 Ent(fκ )
2
κA
(κ)
− log Zd (κ) − log 2
2 κAν (κ) − log Zd (κ) − log 2
ν


proving (15).
Second-order upper bounds via Gauss continued fractions. Recall Gauss’s positive continued
t
fraction Aν (t) =
(t > 0), whose convergents strictly alternate around
t2
d+
t2
d+2+
.
d + 4 + ..
Aν (t):
t
t
< Aν (t) <
.
(45)
t2
t2
d + d+2
d+
t2
d+2+ d+4

2

d
κ
Integrating dt
yields the elementary
log Zd (t) = Aν (t) over [0, κ] with M := d + 2 + d+4
two-sided bounds

d+2
κ2
log 1 +
2
d(d + 2)
• For Λd , choose κ =

!

M
κ2
< log Zd (κ) <
log 1 +
2
dM

!

.

(46)

2

κ
d(2 log d + log log d). Then Aνκ(κ) < d+ d+2
= d+2 log d+log log d+


√
log2 d
1
O(1), while (46) gives Zd (κ) > exp log d + 2 log log d − O( d ) ∼ d log d. Hence
√
√
 √ 
κ2 π(d−1)/8
π(d−1)/2
κ d
the error terms in (14) satisfy (d−1)Aν (κ)Zd (κ) = O Zd (κ) = O(1) and (d−1)Aν (κ)Zd (κ) =

p

1
O( d log
d ), proving Λd ≤ d + 2 log d + log log d + O(1).

c
• For αd , since A 7→ 1 + A−c
is strictly decreasing in A > c > 0, substituting the lower
bound of (45) and the upper bound of (46) into (15) gives an explicit elementary upper
2
κ4
bound. Choosing κ = (4 log 2)1/4 d3/4 yields κAν (κ) = κd − d2 (d+2)
+ O(d−1/2 ) and
2

4

log Zd (κ) = κ2d − 4d2 κ(d+2) + O(d−1/2 ), whence

√
log Zd (κ) + log 2
κ2 4d log 2
4 log 2
−1
+ O(d ) = 1 + √
+ O(d−1 ),
=1+ 2 +
κAν (κ) − log Zd (κ) − log 2
d
κ2
d
√
√
and multiplying by d−1
yields
α
≤
d
+
2
log
2
d + O(1).
d
2

For illustration, the purely elementary continued-fraction bounds certified in C04 give at d =
2000: Λ2000 ≤ 2017.32 √
(only +0.086
above 2000 + 2 log 2000 + log log 2000) and α2000 ≤ 2078.70
√
(+4.23 above 2000 + 2 log 2 2000).
18


5.2

Exact High-Dimensional Limit of Ji’s (z 2 + t)2 Ansatz

Proof of Theorem 1.6(iii). Consider gt (z) = z 2 + t (ft = gt2 , t > 0) on S d−1 . By direct
spherical differentiation,
|∇gt |2 R= 4z 2 (1 − z 2 ) and ∆gt = 2 − 2dz 2 . Using exact spherical
R
1
3
2
moments S d−1 z dσ = d and S d−1 z 4 dσ = d(d+2)
, both the Fisher information and the
squared-Laplacian term are independent of t:
1
4(d − 1)
I(ft ) = 4
z 2 (1 − z 2 ) dσ =
,
4
d(d + 2)
S d−1
Z
Z
8(d − 1)
(∆gt )2 dσ = 4
(1 − dz 2 )2 dσ =
.
d−1
d−1
d+2
S
S
Z

√
Hence, by Lemma 2.1, setting τ := d t ∈ (0, ∞) and changing variables to y = d z with
d−3
marginal density ρd (y) := √cdd (1 − y 2 /d) 2 1|y|≤√d on R, we obtain the exact identity
G(ft )
2(d + 2)
=2+
d I(ft )
d−1

Z

ϕd,τ (y) ρd (y) dy,

ϕd,τ (y) :=

R

(1 − y 2 ) y 2 (1 − y 2 /d)
.
y2 + τ

(47)

√
d−3
2
For all d ≥ 6 and |y| ≤ d, the elementary inequality (1 − y 2 /d) 2 ≤ exp(− d−3
2d y ) ≤
√
2
2
e−y /4 together with cd / d → (2π)−1/2 provides a d-uniform envelope ρd (y) ≤ Ce−y /4 , and
2
2
ρd (y) → γ1 (y) := (2π)−1/2 e−y /2 pointwise on R. Moreover, because 0 ≤ y2y+τ ≤ 1 and
0 ≤ 1 − y 2 /d ≤ 1, the integrand satisfies the uniform-in-τ two-sided bound
√
|ϕd,τ (y)| ≤ 1 + y 2
∀ τ > 0, |y| ≤ d,
2

so |ϕd,τ (y)|ρd (y) ≤ C(1 + y 2 )e−y /4 ∈ L1 (R) uniformly in d ≥ 6 and τ > 0.
G(f )

t)
−1
Now let td > 0 be any sequence satisfying d1 I(fttd ) ≤ inf t>0 d1 G(f
I(ft ) + d , and set τd := d td .
d
Passing to any subsequence along which the limit inferior is achieved and τd → τ ∈ [0, ∞], the
Dominated Convergence Theorem applies cleanly in all three regimes:
2

2

)y
• Finite positive limit τ ∈ (0, ∞): ϕd,τd (y) → (1−y
pointwise. Using the exact algey 2 +τ
2

2

)
)
braic partial fraction y y(1−y
= −y 2 + (1 + τ ) − τy(1+τ
(formalized in ji_stieltjes_
2
2 +τ
R 2 +τ
R
partial_fraction), R y γ1 (dy) = 1, and the Gaussian Stieltjes integral R y2τ+τ γ1 (dy) =

q

πτ τ /2
erfc(
2 e

p

τ /2), we obtain

G(ftd )
= 2(1 + τ ) 1 −
d→∞ d I(ftd )
lim


r

r 

πτ τ /2
e erfc
2

τ
2

=: ΦJi (τ ) ≥ cJi .

• Vanishing limit τ = 0: For every y ̸= 0, ϕd,τd (y) → 1 − y 2 , so
G(f )
y 2 )γ1 (dy) = 0, giving limd→∞ d I(fttd ) = 2 > cJi .

R

R ϕd,τd ρd dy →

R

R (1 −

d

• Divergent limit τ = ∞: For every y ∈ R, ϕd,τd (y) → 0, so
G(f )
limd→∞ d I(fttd ) = 2 > cJi .
d

R ϕd,τd ρd dy → 0, again giving

R

t)
Thus lim inf d→∞ d1 inf t>0 G(f
I(ft ) ≥ inf τ >0 ΦJi (τ ) = cJi . Conversely, evaluating (47) at fixed
t)
t = τ /d gives lim supd→∞ d1 inf t>0 G(f
I(ft ) ≤ ΦJi (τ ) for every τ > 0; taking the infimum over τ > 0
√
2
proves (17). Finally, by the alternating Mills-ratio asymptotic bound πxex erfc(x) < 1− 2x12 +
3
, we have ΦJi (τ ) ≥ 2(1 − τ2 − τ32 ) ≥ 154
100 for all τ ≥ 10 (formalized in ji_tail_lower_bound);
4x4
on (0, 10], monotonicity of τ 7→ 1 + τ and the Mills ratio certified strictly inside mpmath.iv via
the alternating Maclaurin bracket for erfc (C04) yields cJi ∈ [1.360800, 1.360831] > 1.36.

19


6

Discussion and Open Questions

Our results narrow Λ3 to [5.71, 5.73018] and α3 to (5.71, 5.80238], with high-precision numerical
optimization on both axisymmetric and triaxial spherical harmonic bases indicating Λ3 ≈
5.72997 and α3 ≈ 5.80236. Two natural open problems remain:
1. Axisymmetry of the RPd−1 extremizers: Our 2D non-axisymmetric numerical experiments on S 2 (initialized from 12 random triaxial starts) all converged to the prolate
axisymmetric minimizer. Proving analytically that the global minimizers of Λd and αd
on RPd−1 are axisymmetric would immediately reduce Λ3 to a 1D variational problem
and narrow the gap to < 10−5 .
2. Matching lower-order high-d
asymptotics:
Theorem 1.6 proves Λd ≤ d+2 log d+log log d+
√
√
O(1) and αd ≤ d + 2 log√2 d + O(1), while numerical optimization up to d = 200
suggests that αd − d ∼ cα d and Λd − d ∼ cΛ log d may in fact be the true asymptotic
1
orders. Establishing matching lower bounds beyond d + 3 − d−1
as d → ∞ remains an
inviting challenge.

Acknowledgments and AI Assistance Disclosure
Autonomous frontier mathematical discovery, exact symbolic invariant reduction, standalone
pure-Init Lean 4.36.0 formalization (44 public audited constructive theorems), AST-audited
exact-rational and outward-rounded interval Python verification, and adversarial numerical
testing were conducted with Google Antigravity under the direction, review, and verification of
the author. All code, certificates, and formal proofs are publicly archived under the MIT license
at https://github.com/lluiseriksson/rp-bakry-emery-lsi-landau (tag v1.1.1).

A

Exact Rational O(3)-Invariant Polynomial Matrices for d = 3

In this appendix we record the first-principles ambient Cartesian derivation and the complete exact Q[s, g0 ] tables of v0 (s, g0 ), GR0 (s, g0 ), and ML (s, g0 ) for the 4-tensor basis B =
P
{H, QH, QQ, Q2 H} on S 2 normalized by S 2 |∇Q|2 dσ = 1 (equivalently Tr(A2 ) = 3i=1 λ2i =
P3
5
3
3
i=1 λi ).
4 , s = Tr(A ) =
First-Principles Ambient Formulas. In ambient Cartesian coordinates x = (x1 , x2 , x3 ) ∈
S 2 with tangential projector Pij = δij −xi xj and diagonal traceless matrix A = diag(λ1 , λ2 , λ3 ),
the quadratic harmonic Q = x⊤ Ax, its gradient, and the basis tensors are exact homogeneous
polynomials in (x1 , x2 , x3 ):
∇Q = 2(Ax − Qx),

H = 2P AP + QP,

QQ = ∇Q ⊗ ∇Q − 12 |∇Q|2 P.

The tangential divergence of a vector field u and symmetric tensor S on S 2 and the spherical
Laplacian of a scalar f are
divS 2 u =

3
X
i=1

∂i ui −

3
X

xi xj ∂i uj ,

(divS 2 S)j =

i,j=1

∆S 2 f =

3
X



3
3
X
X
Pjk  ∂i Sij −
xi xℓ ∂i Sℓj  ,

k=1
3
X

∂i2 f − 2xi ∂i f −


i=1

3
X

i=1

i,ℓ=1

xi xj ∂i ∂j f.

i,j=1

For each Ti ∈ B, Φ(Ti ) = g0 Ai + Bi with Ai := div2S 2 (Ti ) and Bi := div2S 2 (QTi ) + ⟨H, Ti ⟩ +
L4
4 divS 2 (Ti ∇Q) is an even polynomial on S 2 of degree at most 8 (spanning
m=0 H2m ,
20


eigenvalues µm ∈ {0, 6, 20, 42, 72}). Thus the exact spectral filter

∥Φ2m ∥2
m=2 µm (µm −6)

P4

equals

k Φ dσ, where (c , . . . , c ) ∈ Q5 is the unique exact solution of the 5 × 5
0
4
k=0 ck S 2 Φ (−∆S 2 ) P
Vandermonde system 4k=0 ck µkm = 1m≥2 /(µm (µm − 6)). Every surface integral reduces to

P4

R

the exact rational monomial formula
Z
S2

2b 2c
x2a
1 x2 x3 dσ =

(2a − 1)!! (2b − 1)!! (2c − 1)!!
(2a + 2b + 2c + 1)!!

(with (−1)!! := 1, and 0 whenever any exponent is odd). Because every entry of v0 , G0 , ML is an
O(3)-invariant homogeneous polynomial in A of total degree D ≤ 8, it is an exact polynomial
in Tr(A2 ) and s = Tr(A3 ) of degree at most 2 in s; evaluating at the 4 integer traceless triples
(1, 0, −1), (2, −1, −1), (3, −1, −2), (4, −1, −3) uniquely determines and overdetermines all 104
entries in pure Fraction arithmetic (C01 of scripts/verify_zero_float.py).
Ti

v0,a [i](s) (coeff. of g0 )

v0,b [i](s) (const. in g0 )

H
QH
QQ
Q2 H

2

− 128
35 s

5
21
− 10
7
80
− 231
s

− 32
35 s
48
35 s
5
21

Table 2: Exact rational entries of v0 [i](s, g0 ) = v0,a [i](s) g0 + v0,b [i](s).

(Ti , Tj )
(H, H)
(H, QH)
(H, QQ)
(H, Q2 H)
(QH, QH)
(QH, QQ)
(QH, Q2 H)
(QQ, QQ)
(QQ, Q2 H)
(Q2 H, Q2 H)

G0,M 0 [i, j](s)

G0,M 1 [i, j](s)

2
32
− 35
s
48
s
35

− 32
s
35
5
21

5
21
5
21

0
32
− 231
s

5
7
8
s
77
475
256 2
− 2145
s
6006

0
32
− 231
s
32
− 231
s
8
s
77
475
256 2
− 2145
s
6006
16
s
77
25
192 2
− 6006
+ 5005
s
200
− 9009
s

G0,M 2 [i, j](s)
5
21

32
− 231
s
8
s
77
475
256 2
− 2145
s
6006
475
256 2
− 2145
s
6006
25
192 2
− 6006
+ 5005
s
200
− 9009
s
575
64
+ 3003
s2
9009
20
s
1001
625
12160 2
− 153153
s
18564

Table 3: Exact rational entries of the symmetric Gram matrix G0 [i, j](s, g0 ) = G0,M 0 [i, j]g02 +
2 G0,M 1 [i, j]g0 + G0,M 2 [i, j].
(Ti , Tj )
(H, H)
(H, QH)
(H, QQ)
(H, Q2 H)
(QH, QH)
(QH, QQ)
(QH, Q2 H)
(QQ, QQ)
(QQ, Q2 H)
(Q2 H, Q2 H)

ML,2 [i, j](s) (coeff. of g02 )
0
0
0
0

45
686
45
343
72
− 3773
s
90
343
144
− 3773
s
9025
32
2
+
1444716
17199 s

ML,1 [i, j](s) (coeff. of g0 )

ML,0 [i, j](s) (const. in g0 )

0

648
1715
26784
− 94325 s
3456
94325 s
4302
200448 2
49049 − 1226225 s
45655
2184608 2
882882 + 18393375 s
3355
45952 2
80262 − 1672125 s
24428
− 735735 s
40415
381952 2
441441 − 18393375 s
8248
− 735735 s
810930605
3448737472 2
24517191699 − 40861986165 s

54
343
108
343
864
− 18865
s
4464
− 18865 s
4176
− 18865
s
277565
561056 2
−
5297292
11036025 s
1152
18865 s
11420
144896 2
120393 − 1003275 s
6848
− 441441 s

Table 4: Exact rational entries of the symmetric H −2 -adjoint matrix ML [i, j](s, g0 ) =
ML,2 [i, j]g02 + ML,1 [i, j]g0 + ML,0 [i, j].

21


References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, in Séminaire de Probabilités XIX,
Lecture Notes in Math. 1123, Springer, Berlin, 1985, pp. 177–206.
[2] X. Cai and X. Wang, A modified Bakry–Émery Γ2 criterion inequality and the monotonicity
of the Tsallis entropy, arXiv:2512.15525, 2025.
[3] H. T. Dung and Y. Li, Spectral Γ2 inequalities for the V -Laplacian with evolving weighted
measures, arXiv:2610.36091, 2026.
[4] N. Guillen and L. Silvestre, The Landau equation does not blow up, Acta Math. (2025),
arXiv:2311.09420.
[5] S. Ji, Bounds for the optimal constant of the Bakry–Émery Γ2 criterion inequality on
RPd−1 , Indiana Univ. Math. J. (2024), arXiv:2408.13954.
[6] C. E. Mueller and F. B. Weissler, Hypercontractivity for the heat semigroup for ultraspherical polynomials and on the n-sphere, J. Funct. Anal. 48 (1982), no. 2, 252–283.
[7] O. S. Rothaus, Logarithmic Sobolev inequalities and the spectrum of Schrödinger operators,
J. Funct. Anal. 42 (1981), no. 1, 110–120.
[8] O. S. Rothaus, Hypercontractivity and the Bakry–Émery criterion for compact Lie groups,
J. Funct. Anal. 65 (1986), no. 3, 358–367.
[9] L. Saloff-Coste, Precise estimates on the rate at which certain diffusions tend to equilibrium,
Math. Z. 217 (1994), no. 4, 641–677.
[10] J. L. Vázquez, A strong maximum principle for some quasilinear elliptic equations, Appl.
Math. Optim. 12 (1984), no. 3, 191–202.

22
