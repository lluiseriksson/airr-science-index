# Breaking the One-Sided Barrier on Spencer's Discrepancy Constant: Rank-1 Coupled Symmetric Row Potentials and Certified Bounds C_10c <= 2.846

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7D8DD5VHJA9ZHR9F/](https://airr.science/papers/ARR-2026-7D8DD5VHJA9ZHR9F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7D8DD5VHJA9ZHR9F/ARR-2026-7D8DD5VHJA9ZHR9F-v1.pdf](https://airr.science/papers/ARR-2026-7D8DD5VHJA9ZHR9F/ARR-2026-7D8DD5VHJA9ZHR9F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7D8DD5VHJA9ZHR9F` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Optimization
- **Keywords:** Spencer discrepancy constant, Six standard deviations suffice, Combinatorial discrepancy, Rank-1 collinearity collapse, Coupled nonlinear heat PDE, Capped trace lemma, Dawson integral, Bernstein polynomials, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267d8dd5vhja9zhr9f.v1](https://n2t.net/ark:/77985/a1arr20267d8dd5vhja9zhr9f.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the One-Sided Barrier on Spencer's Discrepancy Constant: Rank-1 Coupled Symmetric Row Potentials and Certified Bounds C_10c <= 2.846. AIRR.SCIENCE, ARR-2026-7D8DD5VHJA9ZHR9F (v1). https://airr.science/papers/ARR-2026-7D8DD5VHJA9ZHR9F/

```bibtex
@article{arr_2026_7d8dd5vhja9zhr9f,
  author  = {Lluis Eriksson},
  title   = {{Breaking the One-Sided Barrier on Spencer's Discrepancy Constant: Rank-1 Coupled Symmetric Row Potentials and Certified Bounds C_10c <= 2.846}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7D8DD5VHJA9ZHR9F (v1)},
  url     = {https://airr.science/papers/ARR-2026-7D8DD5VHJA9ZHR9F/},
}
```

## Abstract

Let D_n:= sup_{A in [-1,1]^{n x n}} disc(A)/sqrt(n), where disc(A):= min_{x in {-1,1}^n} ||Ax||_inf, and let C_10c:= sup_{n >= 1} D_n denote Spencer's discrepancy constant (Problem 10c of Tao's optimizationproblems repository). Recent variational potential proofs by Reis-Song (Sep 2026: C_10c <= 3.999112, limsup D_n <= 2.999111) and Iqbal (Dec 2026: C_10c <= 2.899, limsup D_n <= 2.8297) treat the two opposing half-spaces <a_i, x> <= Delta and <-a_i, x> <= Delta via 2n additive one-sided potentials, which encounter a one-sided ODE limit near C_1s* approx 2.82292. We surpass this one-sided limit via Rank-1 Collinearity Collapse: because <-a_i, v>^2 = <a_i, v>^2, each matrix row a_i consumes only one rank-1 slot in the Capped Trace Lemma, reducing 2n one-sided potentials to n symmetric coupled row potentials governed by a 1+1D nonlinear heat PDE. Introducing a Signed-Weight Capped Trace Lemma that automatically discharges rows whenever H >= 1 without requiring spatial convexity there, and the explicit rational quadratic-denominator coupling H(a,b) = a + b - (37/50)ab / (1 + (4/25)(a^2+b^2) + (3/4)ab) composed with a sparse five-term Pade-Gaussian base potential and degree-8 Bernstein-certified coordinate barriers, we establish four main results: (1) All-n Record: C_10c <= 1423/500 = 2.846 for every n >= 1 (peak 2.845523 at n = 69, tail n >= 121 bounded by 2.845797); (2) Surpassing the One-Sided ODE Limit: limsup D_n <= 2.7936 (certified 2.793533 < 2.82292) and globally disc(A) <= 2.794*sqrt(n) + 1.11 for all n >= 1; (3) Rectangular m x n Scaling: certified coupled bounds for aspect ratios lambda = m/n in {1, 3/2, 2, 3, 5, 10} with exact asymptotic coupling gain Delta C(lambda) = (c*rho_0^(3/2)/(4*sqrt(2*gamma_asym)) + o(1))*(lambda*sqrt(ln lambda))^-1; and (4) Exact Coordinate Barrier Ceiling: closed-form proof that gamma_max(rho_0) = F(sqrt(-ln(1-rho_0)))^2 (Dawson's integral), achieving global maximum gamma* = F_max^2 approx 0.292729 at rho_0* approx 0.574285. Every algebraic identity, Bernstein certificate, coupling bound, and bridge theorem (28 theorems, 1,836 lines) is formally verified in standalone Init-only Lean 4.36.0 (0 sorryAx, 0 native_decide, zero Mathlib), while all transcendental interval enclosures are certified by an AST-audited, zero-float, 50-digit outward-rounded stdlib Python verifier (14/14 pytest controls).

## Full Text

AIRR.SCIENCE · ARR-2026-7D8DD5VHJA9ZHR9F v1 [Mathematics] 13 Dec 2026

Breaking the One-Sided Barrier on Spencer’s
Discrepancy Constant:
Rank-1 Coupled Symmetric Row Potentials and
Certified Bounds C10c ≤ 2.846
Lluís Eriksson
Independent Researcher, Östersund, Sweden
https://github.com/lluiseriksson/spencer-c10c-coupled-pde

December 10, 2026

Abstract
√
Let Dn := supA∈[−1,1]n×n disc(A)/ n, where disc(A) := minx∈{±1}n ∥Ax∥∞ , and let
C10c := supn≥1 Dn be Spencer’s discrepancy constant (Problem 10c of Tao’s optimization
problems repository). Recent variational potential proofs by Reis–Song (Sep 2026: C10c ≤
3.999112, lim sup Dn ≤ 2.999111) and Iqbal (Dec 2026: C10c ≤ 2.899, lim sup Dn ≤ 2.8297)
treat the two opposing half-spaces ⟨ai , x⟩ ≤ ∆ and ⟨−ai , x⟩ ≤ ∆ via 2n additive one-sided
∗
potentials, which encounter a hard one-sided ODE barrier at C1s
≈ 2.82292.
We break this one-sided barrier by exploiting Rank-1 Collinearity Collapse: because
⟨−ai , v⟩2 = ⟨ai , v⟩2 , each matrix row ai consumes only a single rank-1 slot in the Capped Trace
Lemma, reducing 2n one-sided potentials to n symmetric coupled row potentials governed
by a 1+1D nonlinear heat PDE. Introducing a Signed-Weight Capped Trace Lemma that
automatically discharges rows whenever H ≥ 1 without requiring spatial convexity there, and
an explicit rational quadratic-denominator coupling
H(a, b) = a + b −

(37/50) ab
1 + (4/25)(a2 + b2 ) + (3/4) ab

composed with a sparse five-term Padé-Gaussian base potential and degree-8 Bernstein-certified
coordinate barriers, we establish four main results:
1. All-n Record: C10c ≤ 1423/500 = 2.846 for every n ≥ 1 (certified peak 2.845523 at
n = 69, continuous tail n ≥ 121 bounded by 2.845797), improving Iqbal by 0.053 and
Reis–Song by 1.153.
2. Surpassing the One-Sided ODE Limit: lim
√ supn→∞ Dn ≤ 2.7936 (certified 2.793533 <
∗
2.82292 = C1s
), and globally disc(A) ≤ 2.794 n + 1.11 for all n ≥ 1.
3. Rectangular m × n Scaling: Certified coupled asymptotic constants for aspect ratios
λ = m/n ∈ {1, 3/2, 2, 3, 5, 10} strictly beating the one-sided potential across all λ, with
√
p
3/2
proved asymptotic gain ∆C(λ) = (c ρ0 /(4 2γasym ) + o(1)) (λ ln λ)−1 .
4. Exact Coordinate Barrier Ceiling:
Closed-form proof that the maximal coordinate
p
barrier constant is γmax (ρ0 ) = F ( − ln(1 − ρ0 ))2 (Dawson’s integral), achieving global
2
maximum γ ∗ = Fmax
≈ 0.292729 at ρ∗0 ≈ 0.574285 (accompanied by numerical benchmarks
∗
for the one-sided ODE limit C1s
≈ 2.8229 and continuum 1+1D PDE limit CPDE ≈ 2.7782).
All 28 algebraic, Bernstein-polynomial, coupling-invariant, and bridge theorems (1,836 lines)
are formally verified in standalone Init-only Lean 4.36.0 (0 sorry, 0 native_decide, zero
Mathlib dependencies), while all transcendental interval enclosures, region covers, and numerical
inversions are independently certified by two distinct directed-rounding interval verifiers: an
AST-audited, zero-float, 50-digit Python standard-library verifier and an independent 40-digit
mpmath.iv replicator.

1


Table 1: Quantitative progression on Spencer’s discrepancy constant C10c (Problem 10c of
optimizationproblems). Hadamard matrices yield lim inf n→∞ Dn ≥ 1, and small-n sign-matrix
certificates catalogued in [7] give C10c ≥ 1.5.
All-n (C10c ) Asymp. (lim sup Dn )

Reference

Method

Spencer (1985) [1]
Belshaw (2013) [5]
Pesenti–Vladu (2022/26) [6]
Reis–Song (Sep 2026) [8]
Iqbal (Dec 2026) [9]
1-sided ODE floor (Rem. 1.5)

Partial coloring / entropy
Re-optimized Spencer method
Regularization (v2, algorithmic)
Reciprocal-sinh minimizer
1-sided rational-Gaussian + deg-8
Exact 1-sided ODE + Dawson ceiling

This work (Thms. 1.1–1.2)
Rank-1 coupled 2D PDE (certified)
Continuum 1+1D PDE (Rem. 1.5) Exact 1+1D PDE numerical floor

1

5.32 (6)
5.1990
—
3.999112
2.8990
—

5.3200
5.1990
4.1000
2.999111
2.8297
2.822924

2.8460
—

2.793533
≈ 2.7782

Introduction and Main Results

In 1985, Joel Spencer proved his celebrated theorem “Six Standard Deviations Suffice” [1]: for
every integer n ≥ 1 and every matrix A ∈ [−1, 1]n×n , there exists a coloring x ∈ {±1}n such that
√
∥Ax∥∞ ≤ 6 n. Formally, defining
disc(A) :=

min ∥Ax∥∞ ,

x∈{±1}n

Dn :=

sup

A∈[−1,1]n×n

disc(A)
√
,
n

C10c := sup Dn ,
n≥1

Spencer showed C10c ≤ 6 (with a non-constructive entropy argument yielding C10c ≤ 5.32 for large
n). Subsequent algorithmic breakthroughs by Bansal [2], Lovett–Meka [3], and Rothvoss [4] produced polynomial-time constructions, yet sharp quantitative bounds on C10c and lim supn→∞ Dn
remained open and were catalogued as Problem 10c of Terence Tao’s optimizationproblems
repository [7].
Very recently, a major analytical breakthrough occurred through deterministic variational
potential methods coupled to nonlinear heat-type differential inequalities:
• Reis–Song (September 2026) [8]: Using a deterministic potential-minimizer
argument
p
based on a reciprocal-sinh potential, they established disc(A) ≤ 3n arsinh(10m/n)
+ 4 for
√
all A ∈ [−1, 1]m×n , giving C10c ≤ 3.999112 for all n ≥ 1 and lim supn→∞ Dn ≤ 3 arsinh 10 ≈
2.999111.
• Iqbal (December 2026) [9]: In a contribution to optimizationproblems Problem 10c,
Rahim Iqbal generalized the one-sided potential method of Reis–Song via four key ingredients—
a degree-8 concave coordinate barrier with local Hessian rescaling reducing the budget to
2γ/(−ρ′′ (u)) + ρ(u) ≤ 1, a zero-cancellation rational-Gaussian 1D potential with C 2 cubic inverse-gluing, stopping-margin minimization on R(x) ≥ 1 + δ, and Karamata exact
√
convex rounding—achieving C10c ≤ 2.899 for all n ≥ 1 and disc(A) ≤ 2.8297 n + 1.21
(lim supn→∞ Dn ≤ 2.8297).
We build directly on the coordinate-barrier, stopping-margin, and Karamata-rounding framework of [8, 9], and identify the exact structural bottleneck preventing any one-sided additive
∗ ≈ 2.822924: treating +⟨a , x⟩ and −⟨a , x⟩ as 2n separate
potential from dropping below C1s
i
i
potentials wastes two capped-trace slots per row.

1.1

Core Conceptual Breakthrough: Rank-1 Collinearity Collapse

Why did prior potential methods stall above 2.82292? Because every row ai ∈ [−1, 1]n imposes a
two-sided constraint −∆ ≤ ⟨ai , x⟩ ≤ ∆. Treating these as 2n separate one-sided potentials ϕ(ti+ )
and ϕ(ti− ) forces the Capped Trace Lemma to pay two separate capacity factors (1 − ϕ(ti+ )) and
(1 − ϕ(ti− )) for the same vector ai . Yet the two constraints are collinear: ⟨−ai , v⟩2 = ⟨ai , v⟩2 .
2


Consequently, any symmetric coupled potential Fi (ui , s) = H(ϕ(ti+ ), ϕ(ti− )) has a rank-1 spatial
Hessian Huu ai a⊤
i , consuming only a single rank-1 slot in the capped trace inequality with the
strictly tighter joint factor (1 − H) whenever H < 1. Because H(a, b) < a + b strictly in the
positive quadrant, the coupled potential starts strictly lower at x = 0 (H(ϕ, ϕ) < 2ϕ), immediately
∗ ≈ 2.82292.
penetrating below the one-sided ODE floor C1s
Two further technical ideas make the resulting 2D coupled PDE certifiable in closed form
without losing sharpness:
1. Signed-Weight Capped Trace Lemma (Lemma 2.1): Replacing each Hessian weight
wi by its positive part wi+ = max(wi , 0) removes any requirement on Huu whenever H ≥ 1.
Rows with H ≥ 1 discharge automatically from Ψ > 0 alone, allowing H to cross 1 freely near
the corner (x0 , x0 ) without singular behavior.
2. Quadratic-Denominator Rational Coupling: Choosing H(a, b) = a + b − c ab/(1 + r(a2 +
b2 ) + µ ab) with exact rational parameters c = 37/50, r = 4/25 = (2/5)2 , µ = 3/4 eliminates
linear O(a2 b + ab2 ) attenuation near (0, 0) while guaranteeing 4r − c2 = 231/2500 > 0,
√
√
r = 2/5 ∈ Q, Ha , Hb ≥ 1 − c/(2 r) = 3/40 > 0, and H(a, b) > max(a, b) globally on
(0, ∞)2 .

1.2

Statements of the Main Theorems

Theorem 1.1 (All-n World Record on Problem 10c). For every integer n ≥ 1 and every matrix
A ∈ [−1, 1]n×n ,
√
1423 √
disc(A) ≤
n = 2.846 n,
500
√
and hence C10c ≤ 2.846. Specifically, for 1 ≤ n ≤ 8 the trivial coloring gives Dn ≤ 8 < 2.8285;
for 9 ≤ n ≤ 120 the certified envelope peaks at n = 69 with D69 ≤ 2.845523; and for all n ≥ 121 a
continuous tail cover certifies Dn ≤ 2.845797 < 2.846.
Theorem 1.2 (Asymptotic Improvement Past the One-Sided ODE Limit & Global Linear Bound).
Spencer’s asymptotic discrepancy constant satisfies
lim sup Dn ≤ 2.7936
n→∞

∗
(certified upper bound 2.79353328 < 2.822924 = C1s
),

surpassing the one-sided additive ODE limit by more than 0.0293. Moreover, globally for every
integer n ≥ 1 and every A ∈ [−1, 1]n×n ,
disc(A) ≤

√
1397 √
111
n+
= 2.794 n + 1.11.
500
100

Theorem 1.3 (Rectangular m × n Discrepancy). Let λ = m/n ≥ 1 be a fixed rational aspect
√
ratio, and let Dm,n := supA∈[−1,1]m×n disc(A)/ n. With the coupled row potential H(ϕ, ϕ) and
coordinate barrier ρasym ,
s

lim sup Dλn,n ≤ Ccoupled (λ) := TH (ρ0 /λ)
n→∞

ρ0
γasym

,

where TH (y) solves H(ϕ(TH ), ϕ(TH )) = y. For every λ ∈ {1, 3/2, 2, 3, 5, 10}, the certified bound
Ccoupled (λ) strictly improves upon the one-sided bound C1s (λ) using the same barrier (Table 2).
Moreover, as λ → ∞, the coupling advantage satisfies the exact asymptotic law
3/2

∆C(λ) := C1s (λ) − Ccoupled (λ) =

3

cρ
1
√
p 0
.
+ o(1)
4 2γasym
λ ln λ
!


Theorem 1.4 (Exact Dawson Integral Coordinate Barrier Ceiling). Let ρ ∈ C 2 ([−1, 1]) be any
even concave function with ρ(±1) = 0, ρ(0) = ρ0 ∈ (0, 1), and ρ′′ (u) < 0 on (−1, 1) satisfying the
coordinate barrier inequality
2γ
+ ρ(u) ≤ 1
−ρ′′ (u)

∀ u ∈ (−1, 1).

Then necessarily
γ ≤ γmax (ρ0 ) := F

q

− ln(1 − ρ0 )

2

,

where F (z) := e

−z 2

Z z

2

et dt

0

is Dawson’s integral. Equality is attained by the unique extremal solution solving 2γ/(−ρ′′ ) + ρ = 1,
and maximizing over ρ0 ∈ (0, 1) yields the sharp universal ceiling
γ ∗ = max γmax (ρ0 ) = F (z ∗ )2 ≈ 0.29272885
ρ0 ∈(0,1)

∗ 2

at ρ∗0 = 1 − e−(z ) ≈ 0.574285,

where z ∗ ≈ 0.92413887 solves 2z ∗ F (z ∗ ) = 1.
∗ and C
Remark 1.5 (Method-Internal Numerical Benchmarks: C1s
PDE ). We emphasize that the
∗
one-sided barrier C1s ≈ 2.822924 and the continuum 1+1D PDE benchmark CPDE ≈ 2.7782 are
numerical limits internal to this variational potential framework, not lower bounds on Spencer’s
constant C10c itself. Specifically, shooting the exact one-sided ODE ϕ′′ (1 − ϕ) = −xϕ′ − 2ϕ for its
∗ ≈
critical amplitude A∗ ≈ 1.152093 and pairing with the exact Dawson ceiling γmax (ρ0 ) yields C1s
2.822924 at ρ0 ≈ 0.3259; solving the exact 1+1D coupled PDE (1/T 2 )Huu (1 − H) = T HT − 2H
numerically on refined grids yields CPDE ≈ 2.7782. Thus our certified closed-form bound 2.793533
penetrates 0.0294 below the one-sided additive ODE ceiling and lies within 0.0153 of the numerical
1+1D PDE continuum limit.

1.3

Verification Architecture and Trust Boundary

To make our verification boundary completely transparent, every proof obligation is cleanly
partitioned into two independent machine-checked layers:
• Layer 1 (Formal Proof in Standalone Lean 4.36.0): The file C10cCoupledSpencer.lean
(in lean/, 1,836 lines, Init-only, zero Mathlib imports) formally verifies 28 core theorems under lean -DwarningAsError=true using only standard Lean 4 axioms (propext,
Classical.choice, Quot.sound), with zero sorryAx and zero Lean.ofReduceBool (the
native_decide tactic is never used). This layer proves: (i) both degree-8 coordinate barrier
polynomials ρasym and ρall via pure-kernel List Int Bernstein reflection; (ii) all six global
algebraic properties of H(a, b) (Q > 0, H > max(a, b), H ≥ 1 auto-discharge, stopping margin
extraction, Ha ≥ 3/40, and the exact Euler identity (12)); (iii) the Signed-Weight Capped
Trace Lemma, minimizer boundary contradiction, collinearity collapse, s-monotonicity, cleared
zero-cancellation 1D/2D PDE identities, cubic gluing positivity, far-tail quadratic algebra,
Karamata two-point convex push, and the n ≤ 8 and n ≤ 400 global bridges.
• Layer 2 (Dual Independent Outward-Rounded Interval Verifiers): All transcendental
exponential enclosures, 1D/2D region covers, and numerical TH inversions in Theorems 1.1–1.3
are independently certified by two separate implementations with disjoint arithmetic backends:
(a) our primary verifier verify_c10c_coupled.py (in src/), using exclusively Python’s standard library (decimal, fractions, math, json) with an AST-verified ban on floating-point
literals and float() calls in 50-digit outward-rounded arithmetic (ROUND_FLOOR and ROUND_
CEILING), audited by 14 adversarial pytest controls; and (b) an independent second-tool
replicator replicate_mpmath_iv.py built on mpmath.iv (40-digit directed-rounding interval
arithmetic, zero shared code and zero use of Python’s decimal module), which independently
re-certifies the 1D cover, Regions I–III, and all bounds of Theorems 1.1–1.3.
4


Figure 1: (a) Exact Dawson integral coordinate barrier ceiling γmax (ρ0 ) = F ( − ln(1 − ρ0 ))2
(Theorem 1.4) together with our two Bernstein-certified degree-8 polynomial barriers ρasym
(99.84% of optimum) and ρall (99.77% of optimum). (b) Breaking the fundamental one-sided
∗ ≈ 2.82292: our certified rational-coupled bound 2.79353 (Theorem 1.2)
ODE asymptotic floor C1s
enters deeply into the coupled PDE zone bounded below by the continuum 1+1D PDE limit
CPDE ≈ 2.7782.
p

We do not claim that the transcendental interval branch-and-bound covers or TH inversions
are replayed inside the Lean kernel; rather, Lean certifies the algebraic, structural, and polynomial backbone, while two independent directed-rounding interval backends cross-certify the
transcendental enclosures.

2

Rank-1 Collinearity Collapse and the Signed-Weight Capped
Trace Method

We now present a complete, self-contained proof of the deterministic variational minimizer reduction
from discrepancy to the coupled 2D potential PDE.
Lemma 2.1 (Signed-Weight Scalar Capped-Trace Inequality). Let H ≥ 0, Ψ > 0, θ > 0, and
w ∈ R satisfy the conditional PDE inequality

Let w+ := max(w, 0) ≥ 0. Then

H < 1 =⇒ w(1 − H) ≤ Ψ.

(1)

min(θ, w+ ) ≤ Ψ + θH.

(2)

Proof. We consider three exhaustive cases (formalized constructively in Lean as scalar_capped_
trace_signed):
1. If H ≥ 1, then min(θ, w+ ) ≤ θ ≤ θH < Ψ + θH regardless of the sign or magnitude of w.
2. If H < 1 and w ≤ 0, then w+ = 0, so min(θ, w+ ) = 0 < Ψ + θH.
3. If H < 1 and w > 0, then w+ = w and (1) gives w(1 − H) ≤ Ψ. If θ ≤ w, then θ(1 − H) ≤
w(1 − H) ≤ Ψ, so min(θ, w) = θ = θ(1 − H) + θH ≤ Ψ + θH. If w < θ, then wH < θH, so
min(θ, w) = w = w(1 − H) + wH ≤ Ψ + θH.
Remark 2.2. Lemma 2.1 is the key mechanism enabling global non-convexity of H inside
the corner H ≥ 1: because w+ is bounded above by θ in min(θ, w+ ), any row with Hi ≥ 1
automatically satisfies min(θ, wi+ ) ≤ θ ≤ θHi < Ψi + θHi with zero condition on Huu .
5


Lemma 2.3 (Matrix Capped Trace Lemma). Let W ⊂ Rk be a nonzero linear subspace of
dimension d = dim W ≥ 1, let u1 , . . . , um ∈ W satisfy ∥ui ∥22 ≤ L for some L > 0, and let
w1 , . . . , wm ∈ R satisfy
m
X

wi ⟨ui , v⟩2 ≥ α∥v∥22

∀v ∈ W

i=1

for some α > 0. Setting θ := α/L > 0 and wi+ := max(wi , 0), we have
dθ ≤

m
X

min(θ, wi+ ).

i=1
+
⊤
Proof. Because wi+ ≥ wi , the positive semidefinite operator M := m
i=1 wi ui ui on W satisfies
−1
−1
M ⪰ αIW in Loewner order, hence M is invertible on W with 0 ≺ M ⪯ α IW . For each i,
define ti := ⟨ui , M −1 ui ⟩ ≥ 0. Then:

P

•


+
−1 Pm w + u u⊤ = Tr (I ) = d;
W W
i=1 wi ti = TrW M
i=1 i i i

Pm

q

q

+
+
−1 ( w + u )⟩ ≤ 1;
• since wi+ ui u⊤
i ⪯ M , we have wi ti = ⟨ wi ui , M
i i

• since M −1 ⪯ α−1 IW and ∥ui ∥22 ≤ L, we have wi+ ti ≤ wi+ L/α = wi+ /θ.
Multiplying wi+ ti ≤ min(1, wi+ /θ) by θ and summing over i = 1, . . . , m yields d θ = θ
Pm
+
i=1 min(θ, wi ).

Pm

+
i=1 wi ti ≤

Now let ϕ ∈ C 2 ((0, ∞)) be a strictly decreasing positive potential with limt→0+ ϕ(t) = +∞,
let H ∈ C 2 ((0, ∞)2 ) be a symmetric coupling function satisfying H(a, b) > max(a, b) > 0, and
let ρ ∈ C 2 ([−1, 1]) be an even concave coordinate barrier with ρ(±1) = 0, ρ(0) = ρ0 ∈ (0, 1),
ρ′′ (u) < 0 on [−1, 1], and
2γ
+ ρ(u) ≤ 1
∀ u ∈ [−1, 1]
(3)
−ρ′′ (u)
for a constant γ > 0. For a matrix A ∈ [−1, 1]m×n p
with rows a1 , . . . , am , a threshold ∆ > 0, and
a remaining budget s > 0, define the scale σ(s) := s/γ, the scaled margins
∆ ± ⟨ai , x⟩
,
σ(s)

ti± (x, s) :=
and the symmetric coupled row potential

Hi (x, s) := H ϕ(ti+ (x, s)), ϕ(ti− (x, s)) .


Writing a = ϕ(t+ ), b = ϕ(t− ), and suppressing arguments, the exact scaled spatial second derivative
and scale-weighted time derivative of H are
sc
Huu
(t+ , t− ) := Ha ϕ′′ (t+ ) + Hb ϕ′′ (t− ) + Haa ϕ′ (t+ )2 + Hbb ϕ′ (t− )2 − 2Hab ϕ′ (t+ )ϕ′ (t− ),
′

′

Ψ(t+ , t− ) := −t+ Ha ϕ (t+ ) − t− Hb ϕ (t− ) − 2H(a, b).

(4)
(5)

Note the minus sign on the cross term −2Hab ϕ′ (t+ )ϕ′ (t− ): because ∂u t+ = +1/σ and ∂u t− = −1/σ,
the two opposing margins move in opposite directions, while ⟨−ai , v⟩2 = ⟨ai , v⟩2 collapses the
spatial Hessian of Hi with respect to x to a single rank-1 matrix:
∇2x Hi (x, s) =

1
γ sc
sc
⊤
Huu
(ti+ , ti− ) ai a⊤
i = Huu (ti+ , ti− ) ai ai .
2
σ(s)
s

(6)

Similarly, since ∂s ti± = −ti± /(2s) (formalized in Lean as potential_s_derivative_identity),
∂ Hi (x, s)
∂s
s


=

6

Ψ(ti+ , ti− )
.
2s2

(7)


Proposition 2.4 (Variational Minimizer Existence and Stopping Margin). Suppose that for all
(t+ , t− ) ∈ (0, ∞)2 , writing H := H(ϕ(t+ ), ϕ(t− )),
Ψ(t+ , t− ) > 0,

sc
H < 1 =⇒ Huu
(t+ , t− )(1 − H) ≤ Ψ(t+ , t− ).

and

(8)

Fix δ > 0 such that s0 := nρ0 − 1 > δ, and choose ∆ > 0 such that
∆
mH ϕ p
s0 /γ

!

∆
,ϕ p
s0 /γ

!!

(9)

< s0 .

Then there exists x∗ ∈ [−1, 1]n satisfying both
n
X

s

ρ(x∗j ) = 1 + δ

and

∗

|⟨ai , x ⟩| < ∆ − xδ

j=1

δ
γ

∀ i ∈ {1, . . . , m},

where xδ > 0 is any number satisfying ϕ(xδ ) ≥ δ.
Proof. Define s(x) := nj=1 ρ(xj ) − 1 and the compact set K := {x ∈ [−1, 1]n : s(x) ≥ δ}, which
contains 0 since s(0) = s0 > δ. On K∆ := {x ∈ K : ∥Ax∥∞ < ∆}, define the continuous objective
P

m
1 X
Φ(x) :=
Hi (x, s(x)).
s(x) i=1

By (9), Φ(0) < 1. Whenever a sequence x(k) ∈ K∆ approaches the boundary ∥Ax∥∞ = ∆, at
least one scaled margin ti± tends to 0+ , so ϕ(ti± ) → +∞ and hence Φ(x(k) ) → +∞ because
H(a, b) > max(a, b) and s(x) ≤ nρ0 − 1. Therefore Φ attains its global minimum on K∆ at some
P
∗ ∗
∗
∗
∗
point x∗ ∈ K∆ with Φ(x∗ ) ≤ Φ(0) < 1, meaning m
i=1 Hi (x , s ) < s where s := s(x ) ≥ δ.
∗
∗
We claim that s = δ. Suppose for contradiction that s > δ. Let J := {j ∈ [n] : |x∗j | < 1} be
P
the set of unfrozen coordinates. Since ρ(±1) = 0 and ρ(u) ≤ ρ0 < 1, we have |J|ρ0 ≥ j∈J ρ(x∗j ) =
s∗ +1 > 1, forcing |J| ≥ 2. Restricting Φ to the open neighborhood of x∗ in the face RJ ×{±1}[n]\J ,
x∗ is an interior local minimizer of a C 2 function. Consider the tangent hyperplane
W := v ∈ RJ : ⟨∇J s(x∗ ), v⟩ = 0 ,


which has dimension d := dim W ≥ |J| − 1 ≥ 1. For every v ∈ W , the first directional derivative
Dv s(x∗ ) vanishes, so all terms involving Dv s drop out of Dv2 Φ(x∗ ). By (6), (7), and second-order
optimality Dv2 Φ(x∗ ) ≥ 0,
0 ≤ Dv2 Φ(x∗ ) =

m
m
X
γ X
i=1 Ψi
sc
2
ρ′′ (x∗j )vj2
H
(t
,
t
)⟨a
,
v⟩
+
i
uu i+ i−
∗
2
∗
2
(s ) i=1
2(s ) j∈J

P

∀ v ∈ W.

Multiplying by 2(s∗ )2 > 0 and rearranging gives
m
X

sc
Huu
(ti+ , ti− ) 2γ⟨ai , v⟩2 ≥

i=1

m
X

!

Ψi

i=1

X

−ρ′′ (x∗j ) vj2


∀ v ∈ W.

j∈J

f := D 1/2 W (dim W
f = d), and âi,j :=
Setting D := diag(−ρ′′ (x∗j ))j∈J ≻ 0, ṽ := D1/2 v ∈ W
q

f:
2γ/(−ρ′′ (x∗j )) ai,j for j ∈ J, we obtain for every ṽ ∈ W
m
X

2

wi ⟨ui , ṽ⟩

sc
wi := Huu
(ti+ , ti− ),

≥ α∥ṽ∥22 ,

i=1

ui := PW
e âi ,

α :=

m
X

Ψi > 0.

i=1

Since a2i,j ≤ 1, the coordinate barrier inequality (3) bounds every norm uniformly:
0 < ∥ui ∥22 ≤ ∥âi ∥22 ≤

X

2γ
≤
1 − ρ(x∗j ) = |J| − (s∗ + 1) ≤ d − s∗ .
′′ (x∗ )
−ρ
j
j∈J
j∈J
X

7


In particular, L := d − s∗ > 0. Setting θ := α/(d − s∗ ) > 0 so that α + θs∗ = d θ, Lemma 2.3 and
Lemma 2.1 (applied to each row via (8)) yield
dθ ≤

m
X

min(θ, wi+ ) ≤

i=1

m
X

Ψi + θHi = α + θ


i=1

m
X

Hi < α + θs∗ = d θ,

i=1

a contradiction (formalized in Lean as minimizer_boundary_contradiction).
P
P
∗
Hence s∗ = δ, so nj=1 ρ(x∗j ) = 1 + δ. Finally, Φ(x∗ ) < 1 implies m
i=1 Hi (x , δ) < δ; since
Hi > max(ϕ(ti+ ), ϕ(ti− )) > 0, every row
p satisfies ϕ(ti± ) < δ ≤ ϕ(xδ ). Strict monotonicity of ϕ
forces ti± > xδ , i.e., |⟨ai , x∗ ⟩| < ∆ − xδ δ/γ.
Lemma 2.5 (Karamata Convex Rounding Bound). Let ρ ∈ C 2 ([−1, 1]) be even with ρ(0) = ρ0 ∈
P
(0, 1), ρ(±1) = 0, and ρ′′ (u) < 0 on [−1, 1]. If x∗ ∈ [−1, 1]n satisfies nj=1 ρ(x∗j ) = R > 0, then
rounding yj := sgn(x∗j ) ∈ {±1} (with sgn(0) = 1) satisfies for every A ∈ [−1, 1]m×n :
∗

∥A(y − x )∥∞ ≤

n
X

(1 − |x∗j |) ≤ B(ρ, R) := (k + 1) − ρ−1 (R − kρ0 ),

j=1

where k := ⌊R/ρ0 ⌋ and ρ−1 : [0, ρ0 ] → [0, 1] is the inverse of ρ|[0,1] .
Proof. Because ρ′ (0) = 0 and ρ′′ (u) < 0 on [0, 1], ρ′ (u) < 0 on (0, 1], so ρ|[0,1] is strictly decreasing
with inverse u(r) := ρ−1 (r) satisfying u′ (r) = 1/ρ′ (u) < 0 and u′′ (r) = −ρ′′ (u)/(ρ′ (u))3 < 0.
Hence g(r) := 1 − u(r) is strictly convex on [0, ρ0 ] with g(0) = 0 and g(ρ0 ) = 1. Setting
P
rj := ρ(|x∗j |) ∈ [0, ρ0 ], we have nj=1 rj = R. By convexity (two-point pushing, formalized in Lean
as karamata_two_point_push), moving any pair 0 < ra ≤ rb < ρ0 outward to (ra − ϵ, rb + ϵ)
P
strictly increases g(ra ) + g(rb ). Thus nj=1 g(rj ) is maximized when k = ⌊R/ρ0 ⌋ entries equal
ρ0 , one entry equals R − kρ0 , and the rest equal 0, yielding k · 1 + (1 − ρ−1 (R − kρ0 )) = B(ρ, R).
P
P
Finally, |(A(y − x∗ ))i | ≤ nj=1 |ai,j |(1 − |x∗j |) ≤ nj=1 (1 − |x∗j |) ≤ B(ρ, R).
Combining Proposition 2.4 and Lemma 2.5 yields the master deterministic discrepancy bound:
for any n with nρ0 − 1 > δ,
q


disc(A) ≤ ∆ + B(ρ, 1 + δ) − xδ δ/γ ,
whenever m H(ϕ(T ), ϕ(T )) < s0 = nρ0 − 1 with ∆ = T

3

(10)

p

s0 /γ.

Exact Algebraic Construction of the Coupled Potential and
Barriers

Every constant in our construction is an explicit rational number.

3.1

The Quadratic-Denominator Rational Coupling H(a, b)

Define for (a, b) ∈ (0, ∞)2 with exact rational parameters c = 37/50, r = 4/25 = (2/5)2 , µ = 3/4
(denoted m in the code):
H(a, b) := a + b −

c ab
,
Q(a, b)

Q(a, b) := 1 + r(a2 + b2 ) + µ ab.

(11)

Because r = (2/5)2 is a rational square, all global invariants of H are purely rational (no square
roots required in Lean 4):
Proposition 3.1 (Global Algebraic Properties of H, Formalized in Lean 4). For all a > 0 and
b > 0:
8


1. Denominator Positivity: Q(a, b) > 1 > 0.
2. Strict Max Dominance: Since 4r − c2 = 231/2500 > 0, completing the square yields
H(a, b) − a =


b Q(a, b) − c a
=
Q(a, b)

c
b r a − 2r

2


2

2
+ 4r−c
4r + rb + µ ab

Q(a, b)

> 0,

and by symmetry H(a, b) > max(a, b).
3. Automatic H ≥ 1 Discharge: Whenever a ≥ 1 or b ≥ 1, H(a, b) > 1.
√
4. Global Uniform Monotonicity: Since 4r − c2 = 231/2500 > 0 and r = 2/5,
c b 1 + r(b2 − a2 )
c
3
≥1− √ =
Ha (a, b) = 1 −
> 0,
Q(a, b)2
2 r
40


and symmetrically Hb (a, b) ≥ 3/40 > 0.
5. Exact Euler Identity:
2c ab 1 − r(a2 + b2 ) − µ ab
E2 (a, b) := 2 aHa + bHb − H = −
.
Q(a, b)2


(12)

In particular, whenever r(a2 + b2 ) + µ ab ≥ 1 (e.g., a ≥ 5/2 since r(5/2)2 = 1, or a, b ≥ 1
since 2r + µ = 107/100 > 1), we have E2 (a, b) ≥ 0 identically!
Proof. Items (1)–(3) follow immediately from Q > 1, the completed-square identity 1 − ca +
ra2 = r(a − c/(2r))2 + (4r − c2 )/(4r) ≥ 231/1600 > 0, and H(a, b) > max(a, b) ≥ 1 whenever
a ≥ 1 or b ≥ 1. For (4), write Na := b(1 + r(b2 − a2 )); since rb2 − ra2 ≤ rb2 , we have
√
√
Na ≤ b(1 + rb2 ) ≤ b Q. Moreover, by AM–GM, (2 r b − 1)2 ≥ 0 gives 2 r b ≤ 1 + rb2 ≤ Q,
√
hence b/Q ≤ 1/(2 r) = 5/4 and Ha ≥ 1 − c(b/Q) ≥ 1 − 37/40 = 3/40. For (5), setting
Na := 1 + r(b2 − a2 ) and Nb := 1 + r(a2 − b2 ) gives Na + Nb = 2, so direct differentiation yields
aHa + bHb − H = c ab(Q − Na − Nb )/Q2 = c ab(Q − 2)/Q2 = −c ab(1 − r(a2 + b2 ) − µ ab)/Q2 . Every
item is verified symbolically over an abstract ordered field in C10cCoupledSpencer.lean.

3.2

The Sparse Five-Term Padé-Gaussian 1D Potential ϕ(x) and C 2 Cubic
Gluing
2

On [x0 , ∞), let w(x) := Axe−x /2 with A = 91/80 = 1.1375, and define the sparse five-term
denominator polynomial with exponent tuple (1, 2, 4, 9, 16):
D(w) := 1 −

12
9
133 4 63 9 7753 16
w − w2 −
w − w −
w ,
25
50
500
50
500

ϕ+ (x) :=

w(x)
.
D(w(x))

The sparse exponents (1, 2, 4, 9, 16) match the asymptotic expansion of the exact 1D ODE solution
ϕ′′ (1 − ϕ) = −xϕ′ − 2ϕ near w = 0 (since d1 = 12/25 = 0.48 < 1/2 preserves a positive O(w2 )
leading margin 1 − 2d1 = 1/25 = 0.04) while maintaining strict 1D PDE slack all the way down to
the unique root x0 ∈ [1.399109005687123022482, 1.399109005687123022483] where ϕ+ (x0 ) = 1.
To obtain a globally C 2 ((0, ∞)) potential that blows up as x → 0+ , we define on (0, x0 ] with
t := x0 /x − 1 ≥ 0 and free cubic parameter c3 = 50:
1
c2 := x20 ϕ′′+ (x0 ) − c1 .
(13)
2
Direct differentiation confirms ϕ− (x0 ) = 1 = ϕ+ (x0 ), ϕ′− (x0 ) = −c1 /x0 = ϕ′+ (x0 ), and ϕ′′− (x0 ) =
2(c1 + c2 )/x20 = ϕ′′+ (x0 ), so ϕ ∈ C 2 ((0, ∞)). Moreover, on (0, x0 ]:
ϕ− (x) := 1 + c1 t + c2 t2 + c3 t3 ,

c1 := −x0 ϕ′+ (x0 ),

ψ− (x) := −xϕ′− (x) − 2ϕ− (x) = (c1 − 2) + (2c2 − c1 )t + 3c3 t2 + c3 t3 .
With c1 ∈ [2.1252209, 2.1252210] and c2 ∈ [−0.0522169, −0.0522168], choosing c3 = 50 makes the
quadratic discriminant (2c2 −c1 )2 −12(c1 −2)c3 ≈ −70.16 < 0, certifying ψ− (x) ≥ 0.116935 > 0.115
and ϕ′− (x) < 0, ϕ′′− (x) > 0 for all x ∈ (0, x0 ] (formalized as cubic_gluing_psi_pos).
9


3.3

Degree-8 Bernstein-Certified Coordinate Barriers

We use two even degree-8 coordinate barrier polynomials ρ(u) = (1 − y)
with δ = 11/40 = 0.275:

P3

k=0 bk y

k (y = u2 ∈ [0, 1])

• Asymptotic barrier ρasym : coefficients b = (71/200, −61/2000, 37/5000, −1/625), budget
γasym = 124147/500000 = 0.248294 (99.84% of the Dawson optimum at ρ0 = 0.355).
• All-n barrier ρall : coefficients b = (93/200, −38/625, 11/500, −3/500), budget γall =
140497/500000 = 0.280994 (99.77% of the Dawson optimum at ρ0 = 0.465).
Because ρ(u) ≥ 0, −ρ′′ (u) > 0, and (1 − ρ(u))(−ρ′′ (u)) − 2γ > 0 are polynomials
in y = u2 ∈ [0, 1],
d j
each is certified globally on [−1, 1] by expanding in the Bernstein basis j y (1 − y)d−j with strictly
positive rational coefficients: degree (3, 3, 7) for ρasym (minimum scaled integer weight +600) and
degree (3, 3, 23) for ρall (minimum scaled integer weight +150). All eight Bernstein identities are
verified by pure kernel rfl in Lean 4.36.0.

4

Zero-Cancellation Decomposition and Global 2D PDE Certification

To prove (8) over the entire open quadrant (t+ , t− ) ∈ (0, ∞)2 with zero gaps and zero exponential
wrapping in outward-rounded interval arithmetic, we exploit two exact algebraic factorizations
(both formalized in Lean 4).

4.1

Zero-Cancellation 1D and 2D Identities

Let N1 (w) := D(w) − wD′ (w) and N2 (w) := −wD(w)D′′ (w) − 2D′ (w)N1 (w). Then for x ≥ x0 :
−

ϕ′+ (x)
N1 (w) x2 − 1
=
,
ϕ+ (x)
D(w) x

ψ+ (x)
N1 (w)(x2 − 1) − 2D(w)
=
,
ϕ+ (x)
D(w)

and the 1D PDE residual ε1D (x) := ψ+ (x)−ϕ′′+ (x)(1−ϕ+ (x)) factors cleanly with exact cancellation
of the O(w) leading term (phi_zero_cancellation_cleared):
ε1D (x) =

w(x)2
x2 D(w(x))4

P1D (x, w(x)),

(14)

where P1D (x, w) := x2 D N1 (x2 − 3) − 2DD′ − (D − w)N2 (x2 − 1)2 . Splitting P1D in powers
of x2 gives P1D = K4 (w)x4 + K2 (w)x2 + K0 (w) with K4 (0) = 1 − 2d1 = 1/25 > 0, certifying
ε1D (x) > 0 analytically for all x ≥ 6 (P1D ≥ 46.5597) and via 4,525 interval cells on [x0 , 6]
(min P1D ≥ 6.1016 × 10−7 ).
sc (t , t )(1 − H), using
For the 2D coupled PDE residual R2D (t+ , t− ) := Ψ(t+ , t− ) − Huu
+ −
′′
Ψ = Ha ψ(t+ )+Hb ψ(t− )+E2 (a, b) and substituting ψ(t+ )−ϕ (t+ )(1−H) = ε1D (t+ )+ϕ′′ (t+ )(H −a)
yields the exact zero-cancellation identity (coupled_2d_zero_cancellation):


R2D = Ha ε1D (t+ )+ϕ′′ (t+ )(H −a) +Hb ε1D (t− )+ϕ′′ (t− )(H −b) +E2 (a, b)−Ccross (1−H), (15)


where Ccross := Haa ϕ′ (t+ )2 + Hbb ϕ′ (t− )2 − 2Hab ϕ′ (t+ )ϕ′ (t− ). Critically, every single term in (15)
divides cleanly by a · b = ϕ(t+ )ϕ(t− ) in closed form (since (H − a)/b = (r(a − c/(2r))2 + (4r −
c2 )/(4r) + rb2 + µ ab)/Q, Haa /b is polynomial over Q3 , and E2 /(ab) is rational in a, b), completely
eliminating exponential interval wrapping!

10


4.2

Exhaustive 3-Region Partition of (0, ∞)2

By symmetry t+ ↔ t− , we assume 0 < t+ ≤ t− < ∞ (equivalently a ≥ b > 0) and partition the
upper wedge into three exhaustive regions:
• Region I (0 < t+ ≤ x0 , so a ≥ 1): By Proposition 3.1(3), H(a, b) > 1 everywhere in Region I,
so by Lemma 2.1 it suffices to verify Ψ(t+ , t− ) > 0. From Section 3.2, the cubic gluing satisfies
the absolute lower bound ψ− (t) ≥ 0.116935 > 23/200 = 0.115 for all t ∈ (0, x0 ]. First, whenever
b ≥ 1 (so t− ≤ x0 ) or a ≥ 5/2, Proposition 3.1(5) guarantees E2 (a, b) ≥ 0 (via 2r + µ =
107/100 > 1 or r(5/2)2 = 1), and since Ha , Hb ≥ 3/40 > 0 and ψ > 0 everywhere on (0, ∞), we
obtain Ψ = Ha ψ(t+ ) + Hb ψ(t− ) + E2 (a, b) > 0 analytically. Second, on the remaining compact
rectangle (a, b) ∈ [1, 5/2] × (0, 1], we have t+ ≤ x0 and t− ≥ x0 , so ψ(t+ ) = ψ− (t+ ) ≥ 23/200
while the 1D cover on [x0 , 6] and analytic tail x ≥ 6 certify ψ+ (t− )/b ≥ 1.16236 > 23/20 = 1.15
for b ∈ (0, 1/2] and ψ+ (t− )/b ≥ 0.119388 > 23/200 = 0.115 for b ∈ [1/2, 1]. Substituting into


Ψ(t+ , t− ) = Ha ψ− (t+ ) + b Hb

ψ+ (t− )
E2 (a, b) 
+a
b
ab

certifies Ψ ≥ 0.001066 > 0 across 43 adaptive interval cells.
• Region III (Compact Core Triangle x0 ≤ t+ ≤ t− ≤ 6): Adaptive 50-digit outwardrounded subdivision covers the entire triangle in 68,779 cells: 107 cells near (x0 , x0 ) satisfy
H ≥ 1 with Ψ/(a + b) > 0 (automatic discharge via Lemma 2.1), and all remaining 68,672
cells satisfy Ψ/(a + b) ≥ 0.003370 > 0, Ccross /(ab) ≥ 0, and R2D /(ab) ≥ 1.6986 × 10−8 > 0
(Figure 2(a)).
• Region II (Infinite Far Tail x0 ≤ t+ ≤ t− and t−√ ≥ 6): As proved analytically in
Appendix A, ϕ′′+ (t)/ϕ+ (t) > t2 − 3 holds for all t ≥ 3, while for all t− ≥ 6 we have
b = ϕ+ (t− ) ≤ ϕ+ (6) < 1.1 × 10−7 and 1 ≤ N1 (w)/D(w) ≤ 1.000001. Throughout Region II
(0 < a ≤ 1, 0 < b < 1.1 × 10−7 ), we have Haa > 0, Hbb > 0, and −Hab > 0 (since
1 + 3rb2 − ra2 ≥ 1 − r = 21/25 dominates the O(b) term), so Ccross > 0 strictly and replacing
1 − H by 1 in −Ccross (1 − H) is valid whenever 0 < H < 1. Because c = 37/50 < 1, we split
at t+ = 7/2:
1. Sub-case IIa (t+ ≥ 7/2, t− ≥ 6): Here a ≤ ϕ+ (7/2) < 0.009, b < 1.1 × 10−7 , and
N1 (w)/D(w) ≤ 1.005 on [7/2, ∞). Using ϕ′′+ (t)/ϕ+ (t) > t2 − 3, |ϕ′+ (t)|/ϕ+ (t) ≤ (N1 /D)t,
and 1 − H ≤ 1 in (15) gives
R2D
≥ α1 t2+ + α2 t2− − βt+ t− − γIIa ≥ κ+ t2+ + κ− t2− − γIIa ,
ab
where κ+ := α1 − β/2 > 0.20 and κ− := α2 − β/2 > 0.20 via t+ t− ≤ (t2+ + t2− )/2, certifying
R2D /(ab) ≥ κ+ (7/2)2 +κ− 62 −γIIa ≥ 4.6390 > 0 (formalized as far_tail_diagonal_amgm).
2. Sub-case IIb (x0 ≤ t+ ≤ 7/2, t− ≥ 6): Covering [x0 , 7/2] by 8 explicit 1D intervals
I (tabulated in full in Table 3 of Appendix A), on each cell I we obtain an upwardopening parabola R2D /(ab) ≥ q2 (I)t2− − q1 (I)t− − q0 (I) with q2 (I) > 0.285, derivative
12q2 (I) − q1 (I) ≥ 2.9892 > 0, and value at t− = 6 bounded below by 1.5941 > 0, proving
positivity for all t− ≥ 6 (far_tail_quadratic_pos). Moreover, as shown in Appendix A,
Ψ/b ≥ Hb (36 − 3) − 2c ≥ 10.468 > 0 globally across Region II.

5

Proofs of Theorems 1.1, 1.2, 1.3, and 1.4

5.1

Proof of Theorem 1.1 (C10c ≤ 2.846 for All n ≥ 1)

We combine three exhaustive regimes for n ≥ 1 (Figure 3):
11


Figure 2: (a) Certified 2D coupled PDE residual log10 (R2D (t+ , t− )/(ab)) on the compact triangle
x0 ≤ t+ ≤ t− ≤ 6 (Region III, 68,779 cells). Inside the red-bordered corner H ≥ 1 (107 cells),
Lemma 2.1 discharges rows automatically from Ψ > 0. (b) Certified rectangular m × n asymptotic
constants C(λ) across
√ λ ∈ [1, 10] (Theorem 1.3), with inset showing the strict coupling advantage
−1
∆C(λ) = Θ(λ / ln λ).
1. Small n (1 ≤ n ≤ 8): For any A ∈ [−1, 1]n×n and any x ∈ {±1}n , |(Ax)i | ≤ nj=1 |ai,j | ≤ n,
√
√
so disc(A) ≤ n and Dn ≤ n ≤ 8 < 1423/500 = 2.846 because 8 < (1423/500)2 =
2024929/250000 = 8.099716 (formalized in Lean as thm1_small_n_trivial_bridge).
P

2. Intermediate n (9 ≤ n ≤ 120): Applying (10) with ρall (ρ0 = 93/200, γall = 140497/500000,
δ = 11/40), we have nρ0 > 1 + δ = 51/40 for all n ≥ 3 (and certainly n ≥ 9). Our
zero-float verifier
p certifies B(ρall , 51/40) ≤ 2.513839, xδ ≥ 2.155543, and net additive error
Eall := B − xδ δ/γall ≤ 0.381410.
For each integer 9 ≤ n ≤ 120, inverting H(ϕ(Tn ), ϕ(Tn )) <
p
√
ρ0 − 1/n certifies Dn ≤ (Tn (nρ0 − 1)/γall + Eall )/ n ≤ 2.845523 < 2.846, attaining its
maximum at n = 69.
3. Infinite Tail (n ≥ 121): Partitioning [121, ∞) into 12 contiguous blocks [na , nb ] (ending at
√
[1000, ∞)), monotonicity of TH (y) and y gives on each block the rigorous uniform upper
bound
s
Eall
ρ0 − 1/nb
sup Dn ≤ TH (ρ0 − 1/na )
+ √ ≤ 2.845797 < 2.846.
γall
na
n∈[na ,nb ]

5.2

√
Proof of Theorem 1.2 (lim sup Dn ≤ 2.7936 and disc(A) ≤ 2.794 n + 1.11)

Using ρasym (ρ0 = 71/200, γasym = 124147/500000, δ = 11/40), our zero-float verifier certifies
TH (ρ0 ) ≤ 2.336269, giving
s

lim sup Dn ≤ TH (ρ0 )
n→∞

ρ0
≤ 2.79353328 < 2.7936,
γasym
q

and net additive error Easym := B(ρasym , 51/40)−xδ δ/γasym ≤ 3.375673−2.268506 = 1.107166 <
√
1.11. For the global linear bound disc(A) ≤ 2.794 n + 1.11:
√
√
√
• For 1 ≤ n ≤ 400, Theorem 1.1 already yields disc(A) ≤ 2.846 n = 2.794 n + 0.052 n ≤
√
√
2.794 n + 1.04 < 2.794 n + 1.11 (formalized in Lean as thm2_bridge_n_le_400).
• For all n ≥ 401, the quantity sn := ρ0 − 1/n lies in [ρ0 − 1/401,
q ρ0 ]. Partitioningqthis interval
into 30 equal subintervals [sa , sb ] certifies sups∈[sa ,sb ] TH (s) s/γasym ≤ TH (sa ) sb /γasym ≤
√
2.793676 < 2.794, hence disc(A) ≤ 2.794 n + 1.11 for all n ≥ 401.
12


Figure 3: (a) Certified all-n envelope (Theorem 1.1, solid teal, peaking at D69 ≤ 2.8455 < 2.846)
and global linear envelope (Theorem 1.2, dashed navy, crossing below Theorem 1.1 near n ≈ 600
and dropping below the one-sided ODE numerical benchmark 2.8229 for n ≥ 1475). (b) 2026
record progression on Problem 10c.
Table 2: Certified rectangular m × n asymptotic bounds (Theorem 1.3) using barrier ρasym ,
comparing our Rank-1 coupled potential against the one-sided potential on the same barrier.
Aspect ratio λ = m/n

1

Coupled Ccoupled (λ) (upper bound) 2.793533
1-Sided C1s (λ) (same ϕ, ρasym )
2.833123
Coupling gain ∆C(λ)
+0.039590

5.3

3/2

2

3

5

10

3.027968
3.052122
+0.024153

3.181453
3.198529
+0.017075

3.383301
3.393855
+0.010554

3.618228
3.624056
+0.005828

3.910224
3.912874
+0.002651

Proof of Theorem 1.3 (Rectangular m × n Scaling)

For m = λn, the initialization conditionq(9) becomes H(ϕ(T ), ϕ(T )) < (ρ0 − 1/n)/λ. Sending n →
∞ gives lim supn→∞ Dλn,n ≤ TH (ρ0 /λ) ρ0 /γasym . Since H(a, a) = 2a − ca2 /(1 + (2r + µ)a2 ) < 2a,
for every λ ≥ 1 we have TH (ρ0 /λ) < ϕ−1 (ρ0 /(2λ)), strictly improving the one-sided potential with
the same barrier ρasym (Table 2).
To establish the exact asymptotic rate as λ → ∞, let a1s := ρ0 /(2λ) = ϕ(T1s ) and aH := ϕ(TH )
solve H(aH , aH ) = 2a1s , so TH < T1s and aH > a1s → 0. Since H(a, a) = 2a − ca2 + O(a4 ) as
2
2
a → 0+ , inverting yields aH − a1s = 2c a21s + O(a31s ). Because ϕ+ (t) = Ate−t /2 (1 + O(te−t /2 )),
√
√
taking logarithms of ϕ+ (T1s ) = ρ0 /(2λ) gives T1s = 2 ln λ (1 + o(1)) and TH = 2 ln λ (1 + o(1)).
By the Mean Value Theorem, there exists ξ ∈ (TH , T1s ) such that
T1s − TH =

aH − a1s
.
−ϕ′+ (ξ)

2

1 (w(ξ)) ξ −1
Since −ϕ′+ (ξ) = ND(w(ξ))
ξ ϕ+ (ξ) = (1 + o(1)) ξ a1s as λ → ∞ (with a1s ≤ ϕ+ (ξ) ≤ aH =
a1s (1 + o(1))), we obtain rigorously

T1s − TH = √
Multiplying by

q

c 2
2 a1s (1 + o(1))

2 ln λ a1s (1 + o(1))

ρ0 /γasym yields ∆C(λ) =

=

3/2

√c ρ0

4

2γasym


1
c ρ0
√ + o(1)
√
.
4 2
λ ln λ


 √
+ o(1) (λ ln λ)−1 . In Table 2, ∆C(1) =

0.0396, ∆C(2) = 0.0171, ∆C(5) = 0.0058, and ∆C(10) = 0.0027, closely tracking this asymptotic
law.

13


5.4

Proof of Theorem 1.4 (Exact Dawson Integral Barrier Ceiling)

Proof of Theorem 1.4. Let ρ ∈ C 2 ([−1, 1]) be even with ρ(0) = ρ0 ∈ (0, 1), ρ(1) = 0, ρ′′ (u) < 0
on (−1, 1), and 2γ/(−ρ′′ (u)) + ρ(u) ≤ 1, which rearranges to
−ρ′′ (u) ≥

2γ
1 − ρ(u)

∀ u ∈ [0, 1).

Since ρ′ (0) = 0 and ρ′′ < 0, we have −ρ′ (u) > 0 on (0, 1). Multiplying both sides by 2(−ρ′ (u)) > 0
gives

d ′ 2
4γ(−ρ′ (u))
d
ρ (u) = 2ρ′ (u)ρ′′ (u) ≥
= 4γ
ln 1 − ρ(u) .
du
1 − ρ(u)
du
Integrating from 0 to u ∈ (0, 1) with ρ′ (0) = 0 and ρ(0) = ρ0 yields
−ρ′ (u)

2

≥ 4γ ln

−ρ′ (u)
1 − ρ(u)
√
≥ 2 γ.
=⇒ q
1−ρ(u)
1 − ρ0
ln
1−ρ0

Integrating u from 0 to 1 and substituting s = 1 − ρ(u) ∈ [1 − ρ0 , 1] (with ds = −ρ′ (u) du) gives
√

2 γ≤
Now substitute t =

q

Z 1

ds

1−ρ0

q

s
∈ [0, z], where z :=
ln 1−ρ
0

s
ln 1−ρ
0

.
2

− ln(1 − ρ0 ) > 0. Then s = (1 − ρ0 )et ,

p

2

2

ds = 2(1 − ρ0 )tet dt, and 1 − ρ0 = e−z , so
√

2 γ≤

Z z
0

2

2

2e−z tet
2
dt = 2e−z
t

Z z
0

2

et dt = 2F (z).

Squaring yields γ ≤ F (z)2 = F ( − ln(1 − ρ0 ))2 = γmax (ρ0 ). Equality holds throughout for
the unique extremal ODE solution solving −ρ′′ (u) = 2γmax (ρ0 )/(1 − ρ(u)). Finally, Dawson’s
integral satisfies F ′ (z) = 1 − 2zF (z), so F achieves its unique global maximum on (0, ∞) at
∗ 2
z ∗ ≈ 0.9241388730 where 2z ∗ F (z ∗ ) = 1, giving γ ∗ = F (z ∗ )2 ≈ 0.29272885 at ρ∗0 = 1 − e−(z ) ≈
0.574285.
p

6

Open Problems

Our results immediately suggest three concrete frontier questions:
Open Problem 6.1 (Closing the 2.7935 → 2.7782 Rational-Coupling Gap). Can a higher-order
rational or Padé-2D coupling H(a, b) (or an explicit bivariate rational approximant to the exact
1+1D continuum PDE solution) certify lim supn→∞ Dn ≤ 2.780 and C10c ≤ 2.82?
Open Problem 6.2 (Multi-Row / Matrix-Potential Coupling). Rank-1 Collinearity Collapse
couples pairs of antipodal rows {+ai , −ai }. For matrices with correlated rows (or general m × n
matrices), can higher-rank symmetric coupled potentials H(ϕ1 , . . . , ϕk ) push the continuum PDE
barrier below 2.7782?
Open Problem 6.3 (Full Kernel-Level Transcendental Certification in Lean 4). Extending
our standalone C10cCoupledSpencer.lean formalization to replay the 4,525 1D and 68,779 2D
interval cells via verified rational Taylor models for exp(−x2 /2) inside Lean 4 would eliminate
Layer 2 from the trust boundary entirely.

14


Reproducibility and Code Availability
All source code, exact rational certificates, 300-DPI figure scripts, adversarial pytest suite (14/14
passing with -W error), and the standalone Lean 4.36.0 formalization (C10cCoupledSpencer.lean
and AuditAxioms.lean) are publicly archived under the MIT license at:
https://github.com/lluiseriksson/spencer-c10c-coupled-pde

A

Analytic Tail Bounds, Region IIb Parabolas, and Lean 4 Audit
Map

A.1

Pure Analytic Proof of ϕ′′+ (x)/ϕ+ (x) > x2 − 3 and Tail Enclosure for x ≥ 6

Because every denominator coefficient dk of D(w) = 1 − k∈{1,2,4,9,16} dk wk is strictly positive,
for every w ∈ (0, w(x0 )] with D(w) > 0 we have −D′ (w) > 0 and −D′′ (w) > 0. Consequently:
P

N1 (w) = D(w) + w −D′ (w) > D(w) > 0,


N2 (w) = wD(w) −D′′ (w) + 2 −D′ (w) N1 (w) > 0.


Direct differentiation of ϕ+ (x) = w(x)/D(w(x)) with w′ = w(1 − x2 )/x and w′′ = w(x2 − 3) gives
ϕ′′+ (x)
N1 (w) 2
N2 (w) (x2 − 1)2
=
(x − 3) +
w(x).
ϕ+ (x)
D(w)
D(w)2
x2
Since N1 (w)/D(w) > 1 and the second term
√is strictly positive for all x > 1, it follows immediately
that ϕ′′+ (x)/ϕ+ (x) > x2 − 3 for every x ≥ 3 (and in particular for all x ≥ 6).
2
For x ≥ 6, monotonicity of w(x) = (91/80)xe−x /2 gives 0 < w(x) ≤ w(6) = (273/40)e−18 <
1.04 × 10−7 . Evaluating the monotonic polynomial enclosures on w ∈ [0, 1.04 × 10−7 ] yields
D(w) ≥ 0.99999995, 1 ≤ N1 (w)/D(w) ≤ 1.00000006 < 1.000001, ϕ+ (x) ≤ ϕ+ (6) < 1.1 × 10−7 ,
and P1D (x, w) = K4 (w)x4 + K2 (w)x2 + K0 (w) ≥ 46.5597 > 0 (since K4 (w) > 0.0399 and
K4 (w) · 36 + K2 (w) > 0).
Similarly, in Region II (t+ ≥ x0 =⇒ a ≤ 1 and t− ≥ 6), we have Ha ψ(t+ ) > 0, ψ+ (t− )/b =
(N1 /D)(t2− − 1) − 2 > t2− − 3 ≥ 33, and a(1 − r(a2 + b2 ) − µ ab)/Q2 ≤ 1, so
Ψ(t+ , t− )
Ha ψ(t+ )
ψ+ (t− )
E2 (a, b)
=
+ Hb
+a
≥ Hb (36 − 3) − 2c.
b
b
b
ab
Since a ≤ 1 implies a(1 + r(a2 − b2 ))/Q2 ≤ 1/(1 + r) (via a(1 + ra2 )/(1 + ra2 )2 = a/(1 + ra2 ) ≤
1/(1 + r) on [0, 1] because r = 4/25 < 1), we have Hb ≥ 1 − c/(1 + r) = 21/58 ≈ 0.36207, giving
Ψ/b ≥ 33(21/58) − 37/25 = 10.46827 . . . > 10.
Finally, the 12 contiguous tail blocks certifying Theorem 1.1 for n ≥ 121 are [121, 130],
[130, 140], [140, 152], [152, 166], [166, 185], [185, 210], [210, 245], [245, 300], [300, 400], [400, 600],
[600, 1000], and [1000, ∞), with maximum certified block bound 2.845797 < 2.846.

A.2

Explicit 8-Cell Parabola Table for Region IIb (x0 ≤ t+ ≤ 7/2, t− ≥ 6)

On each cell I = [u0 , u1 ] partitioning [x0 , 7/2], outward-rounded evaluation of (15) over b ∈
[0, 1.1 × 10−7 ] yields R2D (t+ , t− )/(ab) ≥ q2 t2− − q1 t− − q0 for all t+ ∈ I and t− ≥ 6. Table 3 lists
all 8 certified cells, each directly verifiable via q2 > 0, 12q2 − q1 > 0, and 36q2 − 6q1 − q0 > 0.

A.3

Lean 4.36.0 Audited Theorem Inventory (C10cCoupledSpencer.lean)

Table 4 summarizes all 28 formally verified theorems checked by lean -DwarningAsError=true
and AuditAxioms.lean (zero sorryAx, zero Lean.ofReduceBool, standard Lean 4 axioms only).
15


Table 3: Complete 8-cell upward-parabola certificate for Region IIb (x0 ≤ t+ ≤ 7/2, t− ≥ 6).
Every cell satisfies q2 > 0, derivative 12q2 −q1 ≥ 2.9892 > 0, and value 36q2 −6q1 −q0 ≥ 1.5941 > 0
at t− = 6.
Cell [u0 , u1 ]

q2

q1

q0

val(6)

deriv(6)

[1.399109, 1.530415]
[1.530415, 1.661720]
[1.661720, 1.924332]
[1.924332, 2.186943]
[2.186943, 2.449555]
[2.449555, 2.712166]
[2.712166, 2.974777]
[2.974777, 3.500000]

0.28572
0.40199
0.48367
0.67176
0.80236
0.88723
0.93922
0.96914

0.43937
0.85240
2.02449
2.71253
3.29489
3.80664
4.27535
5.66286

+2.69893
+2.84723
+3.67103
+3.07388
+2.23928
+1.20336
−0.02306
−1.33054

4.9507
6.5100
1.5941
4.8341
6.8762
7.8973
8.1830
2.2424

2.9892
3.9715
3.7795
5.3485
6.3334
6.8402
6.9953
5.9668

Table 4: Summary of the 28 audited theorems in lean/C10cCoupledSpencer.lean (standalone
Init-only Lean 4.36.0).
Group (Count)

Lean Theorem Names

Paper Role Axioms

Barriers (8)

rho_{asym,all}_{quot,negd2,diff}_pos,
rho_{asym,all}_barrier_ineq
Coupling H (8) coupling_Q_pos,
coupling_gt_{left,right},
coupling_Ha_ge_margin,
coupling_auto_
discharge_ge_one,
coupling_stopping_
margin_extract,
coupling_euler_identity,
master_coupling_params_valid
Minimizer (4)
scalar_capped_trace_signed,
collinearity_
collapse_identity,
minimizer_boundary_
contradiction, potential_s_derivative_identity
PDE & Tail (5) phi_zero_cancellation_cleared,
coupled_2d_
zero_cancellation,
cubic_gluing_psi_pos,
far_tail_quadratic_pos, far_tail_diagonal_amgm
Bridges (3)
karamata_two_point_push,
thm1_small_n_
trivial_bridge, thm2_bridge_n_le_400

Sec. 3.3

Std

Prop. 3.1

Std / None

Sec. 2

propext / None

Secs. 3–4

propext / None

Secs. 2, 5

Std

References
[1] J. Spencer, Six standard deviations suffice, Trans. Amer. Math. Soc. 289 (1985), no. 2, 679–706.
[2] N. Bansal, Constructive algorithms for discrepancy minimization, Proc. 51st IEEE FOCS
(2010), 3–10.
[3] S. Lovett and R. Meka, Constructive discrepancy minimization by walking on the edges, SIAM
J. Comput. 44 (2015), no. 5, 1573–1582.
[4] T. Rothvoss, Constructive discrepancy minimization for convex sets, SIAM J. Comput. 46
(2017), no. 1, 224–234.
[5] A. W. Belshaw, Strong Normality, Modular Normality, and Flat Polynomials: Applications of
Probability in Number Theory and Analysis, Ph.D. thesis, Simon Fraser University (2013).
[6] L. Pesenti and A. Vladu, Discrepancy Minimization via Regularization, arXiv:2211.05509v2
(updated April 2026).
[7] T. Tao et al., Optimization Problems Repository (Problem 10c: Spencer’s Discrepancy Constant), GitHub repository teorth/optimizationproblems, accessed December 2026.
[8] V. Reis and Z. Song, Three Standard Deviations Suffice While One Does Not, arXiv:2609.34471
(28 September 2026).

16


[9] R. Iqbal, Spencer discrepancy upper bounds C10c ≤ 2.899 (for all n ≥ 1) and disc(A) ≤
√
2.8297 n + 1.21 via degree-8 concave coordinate barriers, rational-Gaussian row potential, stopping-margin minimization, and Karamata exact convex rounding, contributed to
teorth/optimizationproblems Problem 10c, pinned at abdulrahimiqbal/rsi-library
(examples/spencer_c10c @ a6c6314, 8 December 2026).

17
