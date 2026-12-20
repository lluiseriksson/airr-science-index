# Clustering, Conditional Reattachment, and Locality for Finite-Mode Quasi-Free Bosonic States: Exact Covariance, Fidelity, and Lattice Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/](https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/ARR-2025-7GXFT1VQV98JNA6Q-v2.pdf](https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/ARR-2025-7GXFT1VQV98JNA6Q-v2.pdf)
- **AIRR Identifier:** `ARR-2025-7GXFT1VQV98JNA6Q` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Gaussian states, conditional reattachment, Petz recovery map, Bures metric, Combes-Thomas clustering, lattice Klein-Gordon field, symplectic gap, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20257gxft1vqv98jna6q.v2](https://n2t.net/ark:/77985/a1arr20257gxft1vqv98jna6q.v2)

## How to Cite

> Lluis Eriksson (2026). Clustering, Conditional Reattachment, and Locality for Finite-Mode Quasi-Free Bosonic States: Exact Covariance, Fidelity, and Lattice Bounds. AIRR.SCIENCE, ARR-2025-7GXFT1VQV98JNA6Q (v2). https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/

```bibtex
@article{arr_2025_7gxft1vqv98jna6q,
  author  = {Lluis Eriksson},
  title   = {{Clustering, Conditional Reattachment, and Locality for Finite-Mode Quasi-Free Bosonic States: Exact Covariance, Fidelity, and Lattice Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2025-7GXFT1VQV98JNA6Q (v2)},
  url     = {https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/},
}
```

## Abstract

Motivated by split inclusions in algebraic quantum field theory (AQFT), we establish rigorous, non-asymptotic quantitative bounds governing approximate state reconstruction from local data for finite-mode quasi-free (Gaussian) bosonic states on a bipartition h = h1 (+) h2 (with the collar region traced out). We analyze the explicit covariance-level conditional reattachment map Lambda_{Gamma_0}, which coincides with the Petz recovery channel when the reference state is faithful and factorized across the split, but differs strictly when cross-correlations X_0 != 0 are present: for a pure entangled reference with faithful reduced state rho_{0,1} > 0, the Petz map collapses identically to R_{rho_0}(sigma_1) = rho_0, whereas conditional reattachment is non-CP due to a no-broadcasting obstruction and can fail admissibility on strongly entangled or near-pure inputs. First, we prove a Global Symplectic-Gap Geodesic Fidelity Theorem: for any two n-mode Gaussian states (mu_1, Gamma_1) and (mu_2, Gamma_2) sharing a two-sided symplectic gap min(nu_min(Gamma_1), nu_min(Gamma_2)) >= 1 + kappa (kappa > 0), integrating the Gaussian Bures metric along the convex covariance segment Gamma(t) = (1-t)Gamma_1 + t Gamma_2 yields the remainder-free global bound 1 - F <= (1/2) d_A^2 <= (1/8) Delta_mu^T (Gamma_1^{-1} + Gamma_2^{-1}) Delta_mu + (C_kappa / 16) Tr(Gamma_1^{-1} Delta_Gamma Gamma_2^{-1} Delta_Gamma), with C_kappa = (1+kappa)^2/(kappa(kappa+2)) achieving asymptotic constant sharpness 1.000 on one-mode thermal states without ||K||_op <= 1/2 or Taylor remainders. Second, we prove the sharp block-matrix inversion bound ||Gamma^{-1}||_op <= ((1-eta) min(eps_A, eps_B))^{-1} and an unconditional congruence bound on ||Gamma_{tilde{omega}}^{-1}||_op, assembling a self-contained Master Clustering-Reattachment Bridge retaining both 2||Delta^(12)||_HS^2 + ||Delta^(22)||_HS^2 under a one-sided Loewner floor A >= eps A_0 and a two-sided symplectic gap certified by an upgraded Schur-complement criterion. Third, we correct the continuum equal-time massive scalar phi-phi and pi-pi vacuum correlators on R^{d,1} and prove a complete, volume-uniform Combes-Thomas exponential clustering theorem for both field and momentum blocks of d-dimensional massive thermal Klein-Gordon lattices with uniform thermal symplectic gap kappa_th > 0. Fourth, we document exact rational counterexamples diagnosing all eight Version 1 defects and verify our bounds across exact truncated-Fock (N_c = 20) and 1D/2D thermal lattice benchmarks. All 35 algebraic, spectral, and counterexample theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), cross-checked by an AST-audited zero-float SymPy suite (7 suites, 8/8 pytest -W error), and archived at https://github.com/lluiseriksson/clustering-reattachment-gaussian-v2 (release v1.0.3).

## Full Text

AIRR.SCIENCE · ARR-2025-7GXFT1VQV98JNA6Q v2 [Mathematical Physics] 2026-12-08

Clustering, Conditional Reattachment, and Locality
for Finite-Mode Quasi-Free Bosonic States: Exact
Covariance, Fidelity, and Lattice Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026 (Version 2; Canonical Record ARR-2025-7GXFT1VQV98JNA6Q)
Abstract
Motivated by split inclusions in algebraic quantum field theory (AQFT), we establish
rigorous, non-asymptotic quantitative bounds governing approximate state reconstruction
from local data for finite-mode quasi-free (Gaussian) bosonic states on a bipartition
h = h1 ⊕ h2 (with the collar region traced out). We analyze the explicit covariancelevel conditional reattachment map ΛΓ0 , which coincides with the Petz recovery channel
when the reference state is faithful and factorized across the split, but differs strictly
when cross-correlations X0 ̸= 0 are present: for a pure entangled reference with faithful
reduced state ρ0,1 > 0, the Petz map collapses identically to Rρ0 (σ1 ) = ρ0 , whereas
conditional reattachment is non-CP due to a no-broadcasting obstruction and can fail
admissibility on strongly entangled or near-pure inputs (controlled explicitly by our
upgraded Schur-complement criterion).
Our main contributions are fourfold. First, we prove a Global Symplectic-Gap Geodesic
Fidelity Theorem: for any two n-mode Gaussian states (µ1 , Γ1 ) and (µ2 , Γ2 ) sharing
a two-sided symplectic gap min(νmin (Γ1 ), νmin (Γ2 )) ≥ 1 + κ (κ > 0), integrating the
Gaussian Bures metric along the convex covariance segment Γ(t) = (1 − t)Γ1 + tΓ2 yields
the remainder-free global bound
1 − F (ω1 , ω2 ) ≤


1
Cκ
1
−1
−1
dA (ω1 , ω2 )2 ≤ ∆µT (Γ−1
Tr Γ−1
1 + Γ2 )∆µ +
1 ∆Γ Γ2 ∆Γ ,
2
8
16

where Cκ = (1 + κ)2 /(κ(κ + 2)) achieves asymptotic constant sharpness 1.000 on one-mode
thermal states and requires neither ∥K∥op ≤ 1/2 nor unproved Taylor remainders. Second,
we prove the sharp block-matrix inversion bound ∥Γ−1 ∥op ≤ ((1 − η) min(ϵA , ϵB ))−1
and an unconditional congruence bound on ∥Γ−1
ω̃ ∥op , assembling a self-contained Master Clustering–Reattachment Bridge retaining both 2∥∆(12) ∥2HS + ∥∆(22) ∥2HS under a
one-sided Loewner floor A ≥ ϵA0 and a two-sided symplectic gap certified by an upgraded Schur-complement admissibility criterion. Third, we correct the continuum
equal-time massive scalar ϕϕ and ππ vacuum correlators on Rd,1 and prove a complete, volume-uniform Combes–Thomas exponential clustering theorem for both field
and momentum blocks of d-dimensional massive thermal Klein–Gordon lattices, with
ℓ1 decay exponent µ = arccosh(1 + θm2 /(2d)) (recovering the exact coordinate-axis
and d = 1 lattice rate mlat = 2 arsinh(m/2) < m as θ ↑ 1) and uniform thermal
symplectic gap κth > 0. Fourth, we document explicit rational counterexamples diagnosing every flaw in Version 1 and verify our bounds across exact truncated-Fock
(Nc = 20) and 1D/2D thermal lattice benchmarks (where the trace geodesic bound
tracks exact 1 − F within factors 1.03–4.5× across five orders of magnitude). All 35
algebraic, spectral, and counterexample theorems are machine-checked in standalone
zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), cross-checked by an
AST-audited zero-float SymPy suite (7 suites, 8/8 pytest -W error), and archived at
https://github.com/lluiseriksson/clustering-reattachment-gaussian-v2.

1


Contents
1 Introduction
1.1 The Central Problem and Honest Scope . . . . . . . . . . . . . . . . . . . . .
1.2 Summary of Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1.3 Complete Summary of Corrections Relative to Version 1 . . . . . . . . . . . .

2
2
3
4

2 Finite-Mode Bosonic Framework, Petz Recovery, and Conditional Reattachment
2.1 Conventions and Quasi-Free (Gaussian) States . . . . . . . . . . . . . . . . .
2.2 Petz Recovery versus Conditional Reattachment . . . . . . . . . . . . . . . .
2.3 Upgraded Admissibility and Certified Symplectic Gap for Γω̃ . . . . . . . . .

5
5
6
7

3 Continuum Correlators and Thermal Lattice Combes–Thomas Clustering 8
3.1 Corrected Continuum Equal-Time Two-Point Functions . . . . . . . . . . . .
8
3.2 Lattice Klein–Gordon Spectral Bounds and Uniform Thermal Gap . . . . . .
9
3.3 Combes–Thomas Exponential Clustering for Both ϕϕ and ππ Blocks . . . . . 10
4 Global Geodesic Fidelity, Sharp Block Inversion, and the Master Bridge
4.1 Global Symplectic-Gap Geodesic Fidelity Theorem . . . . . . . . . . . . . . .
4.2 Sharp Block-Matrix Inversion and Reattachment Inverse Norm . . . . . . . .
4.3 The Master Clustering–Reattachment Bridge Theorem . . . . . . . . . . . . .

12
12
14
14

5 Exact Rational Witnesses and Numerical Benchmarks
5.1 Exact Zero-Float Rational Witnesses . . . . . . . . . . . . . . . . . . . . . . .
5.2 Exact Truncated-Fock Petz versus Conditional Reattachment . . . . . . . . .
5.3 1D and 2D Thermal Lattice Klein–Gordon Benchmarks . . . . . . . . . . . .

16
16
16
17

6 Scope, Formalization Boundary, and Open Problems in Type III AQFT 18
6.1 Formalization Boundary Map . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
6.2 Well-Posed Open Problems for Type III Split Inclusions and Exact Gaussian Petz 18

1

Introduction

1.1

The Central Problem and Honest Scope

A foundational theme connecting algebraic quantum field theory (AQFT) [12, 5] and quantum
information theory [18, 11, 15, 10, 9] is approximate state reconstruction from local data
across spatially separated regions O1 ⋐ O2 separated by a collar O2 \ O1 of width r > 0.
General von Neumann algebraic recovery theorems [10, 9] establish the existence of universal
(rotated Petz) recovery channels controlled by relative-entropy differences, while leaving
explicit geometric prefactors in concrete field models largely implicit. Conversely, Gaussian
quantum information theory [13, 2, 16, 19] permits closed-form covariance calculations where
the interplay between correlation clustering, mixedness (symplectic gap), and admissibility
(Gaussian steerability) can be quantified with sharp constants.
To avoid any ambiguity between mathematical motivation and proved results, we state
our exact scope upfront:
• Every theorem proved in Sections 2–4 applies to finite-mode bosonic CCR (Gaussian)
algebras on a bipartition h = h1 ⊕ h2 (n = n1 + n2 canonical modes), representing
two spatially separated regions Λ1 , Λ2 with the intervening collar Λcollar traced out. We
reconstruct the bipartite marginal ω|12 on Λ1 ∪ Λ2 , not a global continuum state on
Λ1 ∪ Λcollar ∪ Λ2 .
2


• Split inclusions of Type III von Neumann factors [5, 4, 14] motivate the geometric
bipartition and the open Type III problem in Section 6, but neither Doplicher–Longo
split isomorphisms nor Tomita–Takesaki modular theory are used in the proofs of our
finite-mode Gaussian theorems.
• For a pure massive vacuum restricted to a large exterior Σ2 , the minimum symplectic
eigenvalue νmin (B0 ) approaches 1 exponentially fast in the depth of Σ2 , causing Cκ to
diverge. Uniformly controlled symplectic gaps κ > 0 independent of exterior volume
hold naturally for finite-temperature KMS (thermal) reference states (β < ∞) on
massive Klein–Gordon lattices, which form our primary rigorous instantiation in Section 3.

1.2

Summary of Main Results

For a finite-mode reference covariance Γ0 =

A0
X0T

X0
B0

!

and a partial local excitation

!

A X
Γω =
(unchanged exterior marginal B = B0 ), conditional reattachment constructs
X T B0
Γω̃ = S diag(A, C0 ) S T with regression matrix W = A−1
covariance C0 =
0 X0 , conditional
!
I
0
B0 − X0T A−1
0 X0 , and lower-triangular congruence S = W T I . Our four main results are:
1. Global Symplectic-Gap Geodesic Fidelity Theorem (Theorem 4.1): If two
n-mode Gaussian states (µ1 , Γ1 ) and (µ2 , Γ2 ) both satisfy a common symplectic gap
νmin (Γj ) ≥ 1 + κ (κ > 0), then the Bures angle dA (ω1 , ω2 ) = arccos F (ω1 , ω2 ) and infidelity
1 − F (ω1 , ω2 ) satisfy globally (with no norm restriction ∥K∥op ≤ 1/2 and no Taylor
remainder)
1 − F (ω1 , ω2 ) ≤


1
1
Cκ
−1
−1
dA (ω1 , ω2 )2 ≤ ∆µT (Γ−1
Tr Γ−1
1 + Γ2 )∆µ +
1 ∆Γ Γ2 ∆Γ , (1)
2
8
16

with Cκ = (1 + κ)2 /(κ(κ + 2)), which is asymptotically sharp with exact constant 1.000 as
ν2 → ν1 = 1 + κ.
2. Sharp Block Inversion and Congruence Bounds
! (Lemma 4.3): For any symA X
metric positive definite block matrix Γ =
with A ≥ ϵA I, B ≥ ϵB I, and
XT B
η = ∥A−1/2 XB −1/2 ∥op < 1,
∥Γ−1 ∥op ≤

1
,
(1 − η) min(ϵA , ϵB )

∥Γ−1
ω̃ ∥op ≤

(1 + Cvac ηvac )2
.
2 )c
min ϵc1 , (1 − ηvac
2

3. Master Clustering–Reattachment Bridge (Theorem 4.4): Under B = B0 , one-sided
Loewner lower bound A ≥ ϵA0 (ϵ ∈ (0, 1]), ϵ−1/2 (ηvac + δX ) < 1, and two-sided symplectic
gap min(νmin (Γω ), νmin (Γω̃ )) ≥ 1 + κ (the latter certified explicitly by Theorem 2.7),
centered states satisfy
(1 + Cvac ηvac )2 2∥∆(12) ∥2HS + ∥∆(22) ∥2HS
Cκ

1 − F (ω, ω̃) ≤
.
2 )c )
16 1 − ϵ−1/2 (ηvac + δX ) min(ϵc1 , c2 ) min(ϵc1 , (1 − ηvac
2


(2)

For strictly local covariance perturbations (X = X0 , δX = 0) with uniformly bounded ∥A−
2 η 2 )C 2 η 2 ∥A−
A0 ∥HS and gap κ, Corollary 4.5 shows 2∥∆(12) ∥2HS +∥∆(22) ∥2HS ≤ (2+Cvac
vac
vac vac
2(d−1)
2
2
−2µd
sep
A0 ∥HS , establishing explicit O(ηvac ) = O(dsep e
) fidelity-loss decay.

3


4. Thermal Lattice Klein–Gordon Combes–Thomas Clustering (Theorems 3.3–
3.4): On any finite or infinite d-dimensional cubic lattice Λ ⊂ Zd with mass m > 0 and
inverse temperature
β ∈ (0, ∞], we prove m2 I ≤ HΛ ≤ (m2 + 4d)I, uniform thermal gap
√
β
κth = coth( 2 m2 + 4d) − 1 > 0, and explicit exponential Combes–Thomas bounds on
(π)

(ϕ)

both the ϕϕ and ππ blocks via Γ0,β = HΛ Γ0,β with ℓ1 exponent µ = arccosh(1 + θm2 /(2d))
(recovering the exact coordinate-axis and d = 1 rate mlat = 2 arsinh(m/2) < m as θ ↑ 1).

1.3

Complete Summary of Corrections Relative to Version 1

Hostile audit of Version 1 of ARR-2025-7GXFT1VQV98JNA6Q identified eight material mathematical, dimensional, or scope defects. Version 2 resolves every one of them with explicit
counterexamples and repaired proofs:
1. Lemma 4.6 (Gaussian fidelity bound) was unproved and false: Its one-sided symplectic gap
allowed Γ2 toptouch the pure boundary; for Γ1 = (1 + κ)I2 and Γ2 = I2 at κ = 1/50, exact
1 − F = 1 − 100/101 ≈ 4.963 × 10−3 violates both v1 eq. (27) (76/30603 ≈ 2.483 × 10−3 )
and v1 eq. (28) (1/303 ≈ 3.300 × 10−3 ). Replaced by our remainder-free two-sided
Theorem 4.1.
2. Theorem 4.8 Step 5 failed on a 2-mode family: For A0 = B0 = (1 + κ)I2 , X0 = κI2 ,
Γω = (1 + κ)I4 at κ = 1/100, Γω̃ = Γ0 has a pure mode νmin (Γω̃ ) = 1 (κ̃ = 0), and exact
1 − F ≈ 2.915 × 10−3 exceeds v1’s Step 5 bound 605/242406 ≈ 2.496 × 10−3 . Resolved by
requiring a two-sided gap κ > 0 certified via Theorem 2.7.
3. Lemma 4.7 (block inversion)
claimed (1 − η 2 )−1 instead of (1 − η)−1 : Refuted for all
!
1 η
−1
η ∈ (0, 1) by Mη =
(at η = 1/2: ∥M1/2
∥op = 2 > 4/3), because v1 bounded only
η 1
the diagonal Schur block. Repaired in Lemma 4.3 and propagated throughout (2).
4. Abstract eq. (1) and Theorem 4.8 eq. (33) omitted ∆(22) : For A = (1+λ)A0 , X = (1+λ)X0 ,
B = B0 (λ > 0, X0 ̸= 0), ∆(12) = 0 while ∆(22) = −λX0T A−1
0 X0 ̸= 0. Theorem 4.4 retains
2∥∆(12) ∥2HS + ∥∆(22) ∥2HS unconditionally, and Corollary 4.6 makes ∆(12) -dominance an
explicit hypothesis.
5. Section 3 continuum correlator, Schur measure, momentum block, and lattice rate errors:
Fixed ω0 (ϕ(x)ϕ(y)) to ν = (d − 1)/2 with (m/s)(d−1)/2 , added ω0 (π(x)π(y)), corrected
ωd−1 sd−1 ds, replaced the continuum Schur heuristic with rigorous lattice Combes–Thomas
clustering (Theorem 3.4) for both ϕϕ and ππ blocks, and proved mlat = 2 arsinh(m/2) < m.
6. Remark 2.8 reversed the Dirichlet spectral inequality: (m2 + π 2 /R2 )−1/2 is an upper
bound on (−∆D + m2 )−1/2 , not a lower bound. Replaced by the exact lattice bracket
m2 I ≤ HΛ ≤ (m2 + 4d)I (Theorem 3.3).
7. Lemma 2.14(b) omitted faithfulness of ρ0,1 and Example 4.16 ignored exterior displacement:
Repaired in Lemma 2.3 (explicitly distinguishing pure entangled faithful-marginal collapse
from the degenerate pure-product boundary) and Proposition 2.6 (explicit exterior shift
µ̃2 = X0T A−1
0 µ1 ).
8. Scope, Doplicher–Longo attribution, and unreferenced stubs: Removed the inaccurate
modular-invariance attribution (clarifying that Doplicher–Longo [5, Thm. 4.1] gives invariance under the split product state, not the global vacuum ω0 ), removed the unreferenced
Haagerup Lp stub, replaced the heuristic Example 4.17 with fully computed lattice
benchmarks, and documented the exact formalization boundary in Table 4.

4


2

Finite-Mode Bosonic Framework, Petz Recovery, and Conditional Reattachment

2.1

Conventions and Quasi-Free (Gaussian) States

Consider a finite-mode bosonic system with n = n1 + n2 canonical degrees of freedom
∼ R2n1 ⊕ R2n2 . Let R = (R1 , R2 )T denote the quadrature operators
partitioned as h = h1 ⊕ h2 =
R = (q1 , p1 , . . . , qn , pn )T satisfying the canonical commutation relations (CCR)
[Rj , Rk ] = i Ωjk ,

Ω = Ω1 ⊕ Ω2 ,

Ωm =

m
M

!

0 1
.
−1 0

ℓ=1

Note that ΩT = −Ω and Ω2 = −I2n . Weyl operators are defined by W (z) := exp(iz T R) for z =
(z1 , z2 ) ∈ R2n . A Gaussian (quasi-free) state ω with mean vector µ ∈ R2n (µj = ω(Rj )) and
real symmetric covariance matrix Γ ∈ R2n×2n (Γjk = ω({Rj − µj , Rk − µk }) = 2 Covω (Rj , Rk ))
is uniquely determined by its characteristic function
1
χω (z) := ω(W (z)) = exp iz µ − z T Γz .
4


T

(3)

In this normalization (matching Γ = 2V of [2]), the vacuum has Γ = I2n , the Robertson–
Schrödinger uncertainty relation reads
Γ + iΩ ≥ 0,

(4)

and Williamson’s theorem provides a symplectic matrix S ∈ Sp(2n, R) (SΩS T = Ω) such that
SΓS T = diag(ν1 , ν1 , . . . , νn , νn ) with symplectic eigenvalues νj (Γ) ≥ 1. A state is pure if and
only if νj (Γ) = 1 for all j.
Definition 2.1 (Symplectic Gap). A covariance matrix Γ ∈ R2n×2n has symplectic gap κ > 0
if νmin (Γ) ≥ 1 + κ, equivalently
1
.
1+κ

(5)

(1 + κ)2
(1 + κ)2
1
=
= 1+
> 1,
(1 + κ)2 − 1
κ(κ + 2)
κ(κ + 2)

(6)

Γ + (1 + κ)iΩ ≥ 0

∥Γ−1/2 ΩΓ−1/2 ∥op ≤

⇐⇒

We associate to κ > 0 the strictly decreasing symplectic multiplier
Cκ :=

which satisfies (1−(1+κ)−2 )Cκ = 1 and Cκ ↓ 1 as κ → ∞ (Lean 4: RatQ.symplectic_factor_pos_and_monot
Under the bipartition h = h1 ⊕ h2 , any covariance matrix takes the block form
Γ0 =

!

A0
X0T

X0
,
B0

Γω =

A
XT

!

X
,
B

with A0 , A ∈ R2n1 ×2n1 , B0 , B ∈ R2n2 ×2n2 , and X0 , X ∈ R2n1 ×2n2 . Throughout, we assume
the reference blocks satisfy uniform spectral bounds A0 ≥ c1 I and B0 ≥ c2 I with c1 , c2 > 0.
Definition 2.2 (Correlation Factor and Amplification Constant). For a reference covariance
Γ0 with A0 ≥ c1 I and B0 ≥ c2 I, define the dimensionless vacuum correlation factor and
amplification constant by
−1/2

ηvac := ∥A0
−1/2

−1/2

−1/2

X0 B0

∥op ∈ [0, 1),

1/2

−1/2

Cvac := c1

1/2
∥B0 ∥op
.

(7)

1/2

Since ∥A0 ∥op ≤ c1
and ∥B0 ∥op = ∥B0 ∥op , the regression matrix W := A−1
0 X0 satisfies
the exact operator-norm bound
−1/2

∥W ∥op = ∥A−1
0 X0 ∥op ≤ ∥A0

−1/2

∥op ∥A0
5

−1/2

X0 B0

1/2

∥op ∥B0 ∥op ≤ Cvac ηvac .

(8)


2.2

Petz Recovery versus Conditional Reattachment

For a bipartite reference density operator ρ0 on H1 ⊗ H2 with reduced state ρ0,1 = Tr2 (ρ0 ) of
full support (ρ0,1 > 0), the Petz recovery map [18] for the partial trace Tr2 is the completely
positive trace-preserving (CPTP) channel
1/2

Rρ0 (σ1 ) := ρ0

−1/2

−1/2

ρ0,1 σ1 ρ0,1

 1/2

(9)

⊗ I2 ρ0 .

The following lemma clarifies when Rρ0 preserves the input marginal σ1 and repairs the
missing faithfulness hypothesis of Version 1 Lemma 2.14(b).
Lemma 2.3 (Petz Marginal Preservation and Pure-Entangled Collapse). Let ρ0 be a bipartite
density operator on H1 ⊗ H2 with reduced state ρ0,1 = Tr2 (ρ0 ).
(a) Faithful factorized reference: If ρ0 = ρ0,1 ⊗ ρ0,2 with ρ0,1 faithful (ρ0,1 > 0), then
Rρ0 (σ1 ) = σ1 ⊗ ρ0,2 for every state σ1 on H1 , so Tr2 (Rρ0 (σ1 )) = σ1 .
(b) Pure entangled reference with faithful marginal: If ρ0 = |Ψ0 ⟩⟨Ψ0 | is pure and
ρ0,1 > 0 (for example, any pure two-mode squeezed vacuum with s > 0, whose reduced
state is thermal with n̄ = sinh2 s > 0), then for every density operator σ1 on H1 for which
−1/2
−1/2
ρ0,1 σ1 ρ0,1 is bounded,
−1/2

−1/2

Rρ0 (σ1 ) = ⟨Ψ0 |(ρ0,1 σ1 ρ0,1

⊗ I2 )|Ψ0 ⟩ |Ψ0 ⟩⟨Ψ0 | = Tr1 (σ1 ) ρ0 = ρ0 .

Hence Rρ0 is constant and violates marginal preservation whenever σ1 ̸= ρ0,1 (Lean 4:
petz_pure_entangled_collapse_2x2).
1/2

Proof. (a) Since ρ0

1/2

1/2 −1/2

1/2

−1/2 1/2

= ρ0,1 ⊗ ρ0,2 , substituting into (9) gives ρ0,1 ρ0,1 σ1 ρ0,1 ρ0,1 ⊗ ρ0,2 =
1/2

σ1 ⊗ ρ0,2 . (b) Since ρ0 is a rank-1 projection, ρ0 = ρ0 = |Ψ0 ⟩⟨Ψ0 |. Using ⟨Ψ0 |(Y ⊗ I2 )|Ψ0 ⟩ =
−1/2
−1/2
1/2
−1/2
Tr1 (ρ0,1 Y ) for Y = ρ0,1 σ1 ρ0,1 yields Tr1 (ρ0,1 σ1 ρ0,1 ) = Tr1 (σ1 ) = 1, so Rρ0 (σ1 ) = ρ0 .
Remark 2.4 (Degenerate Pure-Product Boundary). Faithfulness of ρ0,1 in Lemma 2.3(b)
cannot be dropped. For the pure product state ρ0 = |00⟩⟨00| (ρ0,1 = |0⟩⟨0| not faithful)
and orthogonal input σ1 = |1⟩⟨1|, the Moore–Penrose pseudoinverse formula (9) evaluates to
0 (verified in SymPy Suite 6), whereas taking the limit of faithful product regularizations
τ1 ⊗ τ2 → |00⟩⟨00| yields σ1 ⊗ |0⟩⟨0| = |10⟩⟨10| by part (a).
In contrast to the Petz map (whose exact Gaussian action [16] alters the subsystem-1
marginal whenever X0 ̸= 0), we study the explicit covariance-level conditional reattachment
procedure.
Definition 2.5 (Gaussian Conditional Reattachment).
Let ω0 be a centered Gaussian
!
A0 X0
reference state with covariance Γ0 =
(A0 > 0), regression matrix W := A−1
0 X0 ,
X0T B0
and conditional covariance C0 := B0 − X0T A−1
0 X0 > 0. Define the Heisenberg-picture dual
action on Weyl operators by

1
Λ∗Γ0 W (z1 , z2 ) := exp − z2T C0 z2 W1 (z1 + W z2 ).
4


(10)

Given a Gaussian state σ1 on subsystem 1 with mean µ1 and covariance A, pairing σ1 with (10)
produces the Gaussian characteristic function χω̃ (z) = σ1 (Λ∗Γ0 (W (z))), whose covariance and
mean are
!

Γω̃ = S diag(A, C0 ) S

T

=

A
AA−1
0 X0
,
−1
T
T
X0 A0 A B0 + X0 A−1
(A
− A0 )A−1
0
0 X0

6

!

µ̃ =

µ1
,
W T µ1
(11)


!

I
0
where S :=
(Lean 4: reattachment_block_identity, reattachment_fixed_point).
T
W
I
Whenever Γω̃ + iΩ ≥ 0, ω̃ := ΛΓ0 [σ1 ] defines a valid Gaussian state with exact marginal
ω̃|1 = σ1 and fixed point ΛΓ0 [ω0 |1 ] = ω0 .
Proposition 2.6 (No-Broadcasting Obstruction and Exterior Displacement Shift). Let Γ0
have X0 ̸= 0.
(a) Non-CP / No-broadcasting: No completely positive map Φ : S(H1 ) → S(H1 ⊗ H2 )
can realize ΛΓ0 globally on all Gaussian inputs: for any pure input σ1 = |ψ⟩⟨ψ| on H1 ,
any valid bipartite extension with marginal σ1 must factorize (Γ(12) = 0), contradicting
(12)
Γω̃ = AA−1
0 X0 ̸= 0.
(b) Exterior displacement shift (refuting Version 1 Example 4.16): Let ωα be a
locally displaced coherent excitation of ω0 with Γωα = Γ0 and mean µ = (µ1 , 0)T (µ1 ̸= 0).
Applying the centered Weyl dual (10) to ωα |1 yields Γω̃α = Γ0 but nonzero exterior mean
µ̃2 = W T µ1 = X0T A−1
0 µ1 (Lean 4: displaced_reattachment_exterior_shift), giving
exact fidelity
1
F (ωα , ω̃α ) = exp − ∆µT Γ−1
0 ∆µ
4


!

< 1,

∆µ =

0
,
−X0T A−1
0 µ1

(12)

whenever X0T A−1
̸ 0. Exact recovery F = 1 holds if and only if either X0 = 0 or the
0 µ1 =
reattachment is explicitly supplemented by an exterior mean reset µ̃ 7→ (µ1 , 0)T .
Proof. (a) Follows from the monogamy/no-broadcasting property of pure states: if Tr2 (ρ) =
|ψ⟩⟨ψ|, then ρ = |ψ⟩⟨ψ|⊗ρ2 has zero cross-covariance, whereas AA−1
̸ 0 because A, A0 > 0
0 X0 =
1 T
T
are invertible. (b) Pairing χσ1 (u) = exp(iu µ1 − 4 u Au) with (10) yields
1
1
χω̃α (z1 , z2 ) = exp i(z1 + W z2 )T µ1 − (z1 + W z2 )T A0 (z1 + W z2 ) − z2T C0 z2
4
4
!
!
1
µ1
= exp iz T
− z T Γ0 z ,
T
W µ1
4


(13)

so Γω̃α = Γ0 and µ̃2 = W T µ1 = X0T A−1
0 µ1 . In the Banchi–Braunstein–Pirandola convention
Vj = Γj /2 [2], the displacement factor is exp(− 14 ∆µT (V1 + V2 )−1 ∆µ) = exp(− 12 ∆µT (Γ1 +
Γ2 )−1 ∆µ). For equal covariances Γ1 = Γ2 = Γ0 , this reduces to exp(− 14 ∆µT Γ−1
0 ∆µ) (for
√
2
T
one-mode vacuum Γ0 = I2 and coherent state ∆µ = ( 2α, 0) , recovering |⟨0|α⟩| = e−α /2 ),
giving (12).

2.3

Upgraded Admissibility and Certified Symplectic Gap for Γω̃

Version 1 Proposition 2.17 certified only admissibility (Γω̃ +iΩ ≥ 0, i.e. νmin (Γω̃ ) ≥ 1). Because
our Global Geodesic Fidelity Theorem requires a two-sided symplectic gap, we strengthen
Proposition 2.17 to certify νmin (Γω̃ ) ≥ 1 + κ̃ for any target gap κ̃ ≥ 0.
Theorem 2.7 (Certified Symplectic Gap and Admissibility of Γω̃ ). Assume the marginal
blocks satisfy symplectic gaps νmin (A) ≥ 1 + κ1 and νmin (B0 ) ≥ 1 + ν0 with κ1 , ν0 > 0. Fix
any target gap κ̃ ∈ [0, min(κ1 , ν0 )) and define
γ1 (κ̃) :=

κ1 − κ̃
λmin (A) > 0,
1 + κ1

γ2 (κ̃) :=

ν0 − κ̃
c2 > 0,
1 + ν0

2
2
2
γ2′ (κ̃) := γ2 (κ̃) − ηvac
∥B0 ∥op − (1 + κ̃) Cvac
ηvac
.

7

(14)


If γ2′ (κ̃) > 0 and

2
2
(1 + κ̃)2 Cvac
ηvac
≤ γ1 (κ̃) γ2′ (κ̃),

(15)

then Γω̃ + (1 + κ̃)iΩ ≥ 0, i.e., ω̃ is a valid Gaussian state with certified symplectic gap
νmin (Γω̃ ) ≥ 1 + κ̃ (Lean 4: reattachment_symplectic_gap_sufficient).
Proof. Because Γω̃ = S diag(A, C0 ) S T with invertible S =
I
−W T

0
I

!

0
, congruence by S −1 =
I

I
WT

!

shows Γω̃ + (1 + κ̃)iΩ ≥ 0 if and only if


N (κ̃) := S −1 Γω̃ +(1+κ̃)iΩ S −T =

A + (1 + κ̃)iΩ1
−(1 + κ̃)iΩ1 W
−(1 + κ̃)iW T Ω1 C0 + (1 + κ̃)iΩ2 + (1 + κ̃)iW T Ω1 W

(This block identity is verified symbolically in SymPy Suite 2.) By (5), ∥A−1/2 Ω1 A−1/2 ∥op ≤
(1 + κ1 )−1 , so
A + (1 + κ̃)iΩ1 = A

1/2

−1/2

I + (1 + κ̃)iA

Ω1 A

−1/2 

A

1/2

1/2

1 + κ̃
A ≥ γ1 (κ̃) I.
1−
1 + κ1


≥

1/2

T
Similarly B0 +(1+κ̃)iΩ2 ≥ γ2 (κ̃) I. Since X0T A−1
with ∥Y0 ∥op = ηvac and
0 X0 = B0 Y0 Y0 B0
−1
T
2
T
∥Ω1 ∥op = 1, we have ∥X0 A0 X0 ∥op ≤ ηvac ∥B0 ∥op and ∥(1+κ̃)iW Ω1 W ∥op ≤ (1+κ̃)∥W ∥2op ≤
2 η 2 by (8). Hence the (2, 2) block of N (κ̃) is bounded below by γ ′ (κ̃) I, while the
(1 + κ̃)Cvac
vac
2
off-diagonal block satisfies ∥ − (1 + κ̃)iΩ1 W ∥op ≤ (1 + κ̃)Cvac ηvac . By the Hermitian Schur
complement criterion (Lean 4: reattachment_symplectic_gap_sufficient), (15) implies
N (κ̃) ≥ 0.

Remark 2.8 (Admissibility, Gaussian Steerability, and Volume-Uniformity). Setting κ̃ = 0 in
Theorem 2.7 gives a sufficient condition for admissibility Γω̃ + iΩ ≥ 0, which is equivalent
to N (0) ≥ 0. Because the (2, 2) block of N (0) equals C0 + iΩ2 + iW T Ω1 W and couples to
A + iΩ1 , Gaussian EPR steerability of ρ0 (C0 + iΩ2 ̸≥ 0 [21]) is neither necessary nor sufficient
for admissibility failure at a fixed input A: at the fixed point A = A0 , Γω̃ = Γ0 is always valid
even when C0 + iΩ2 ̸≥ 0, and in Table 2 at n̄ = 0.10 one has C0 ≈ 0.956 I2 (steerable) yet
λmin (Γω̃ + iΩ) = +0.0271 > 0; conversely, for any pure input A with X0 ̸= 0, admissibility
fails even when C0 + iΩ2 ≥ 0 by Proposition 2.6(a). Rather, admissibility depends jointly on
A, C0 , and W , failing in the strongly entangled low-mixedness regime (such as n̄ ∈ {0, 0.02}
in Table 2). Crucially, deducing admissibility or a uniform gap κ̃ > 0 for all collar widths
r ≥ r1 requires c1 , c2 , ∥B0 ∥op , κ1 , ν0 to be bounded uniformly in r and exterior volume. As
shown in Section 3, this uniformity holds unconditionally for finite-temperature KMS states
on massive Klein–Gordon lattices, whereas for a pure massive vacuum (T = 0) on a large
exterior Σ2 , ν0 = νmin (B0 ) − 1 decays exponentially with exterior depth.

3

Continuum Correlators and Thermal Lattice Combes–
Thomas Clustering

3.1

Corrected Continuum Equal-Time Two-Point Functions

Before proving our rigorous lattice clustering theorems, we record the exact continuum equaltime vacuum two-point functions for a massive real scalar field (m > 0) on Rd,1 (d ≥ 1),
correcting the Bessel index, dimensional prefactor, and omitted momentum block of Version 1
Theorem 3.1 and Lemma 3.4.

8

!

≥ 0.


Proposition 3.1 (Continuum Equal-Time Massive Scalar Correlators on Rd,1 ). For the free
massive real scalar field of mass m > 0 in d spatial dimensions (d ≥ 1, natural units ℏ = c = 1),
the equal-time vacuum two-point functions at nonzero spatial separation s = |x − y| > 0
(understood distributionally as Fourier transforms away from x = y) are given exactly by
ω0 ϕ(x)ϕ(y) =


dd k
eik·(x−y)
1
p
=
d
(d+1)/2
2
2
d
(2π)
(2π)
2
|k|
+
m
R

Z

dd k
ω0 π(x)π(y) =
d
Rd (2π)


Z


m
s

 d−1

|k|2 + m2 ik·(x−y)
1
e
= −
(d+1)/2
2
(2π)

m(d−2)/2 e−ms
,
2(2π)d/2 sd/2

K d−1 (ms),

(16)

2

p

while
ω0 ({ϕ(x), π(y)}) = 0 by time-reversal symmetry.
p
π/(2ms) e−ms , so
ω0 (ϕ(x)ϕ(y)) ∼

2


m
s

 d+1
2

K d+1 (ms), (17)
2

As ms → ∞, Kν (ms) ∼

ω0 (π(x)π(y)) ∼ −

md/2
e−ms
.
2(2π)d/2 s(d+2)/2

d

ik·r

1−α

d k
e
2
d/2−α K
Proof. Using the d-dimensional Bessel–Fourier transform Rd (2π)
d (|k|2 +m2 )α = (2π)d/2 Γ(α) (m/s)
d/2−α (m
√
at α = 1/2 (Γ(1/2) = π) and dividing by 2 yields (16). For s > 0, ω0 (π(x)π(y)) =
(−∆x + m2 )ω0 (ϕ(x)ϕ(y)) (no contact term away from x = y); applying the radial Laplacian
and modified Bessel identities Kν′ (z) = −Kν+1 (z) + (ν/z)Kν (z) yields (17). Dimensional
consistency: [ϕ] = L−(d−1)/2 , [π] = L−(d+1)/2 , and [m/s] = L−2 , matching both equations identically. Numerical checks at d = 1, 2, 3 confirm (16)–(17) to < 3.1 × 10−6 in
data/benchmarks.json.

R

Remark 3.2 (Why Continuum Schur Integrals and Sharp Cutoffs Fail to Bound Lattice ηvac ).
Version 1’s Lemma 3.4 applied a continuum Schur integral to the ϕϕ kernel alone using
sd−2 ds instead of the d-dimensional spherical measure
ωd−1 sd−1 ds, ignored the ππ block (17),
R ∞ d/2−1
and attempted to absorb the r-growing ratio r s
e−ms ds/K(d−1)/2 (mr) ∼ r(d−1)/2
into an r-independent constant. Furthermore, a sharp UV momentum cutoff |k| ≤ ΛUV
destroys exponential decay altogether (yielding algebraic ringing O(s−d )), whereas a unitspacing cubic lattice preserves strict exponential decay with true rate mlat = arccosh(1 +
m2 /2) = 2 arsinh(m/2) < m (Lean 4: lattice_mass_gap_strictly_lt_continuum), which
asymptotically violates e−mr . We therefore prove exponential clustering directly on the
massive Klein–Gordon lattice where the finite-mode CCR algebra lives.

3.2

Lattice Klein–Gordon Spectral Bounds and Uniform Thermal Gap

Let Λ ⊂ Zd be a finite subset of the d-dimensional unit cubic lattice with Dirichlet or Neumann
boundary conditions (so every edge of Λ is a nearest-neighbor edge of Zd ), and define the
discrete Klein–Gordon Hamiltonian
(HΛ f )(x) := (−∆Λ + m2 )f (x) = (degeff (x) + m2 )f (x) −


X

f (y),

(18)

y∈Λ
|y−x|1 =1

where degeff (x) = 2d for Dirichlet boundaries on Λ ⊂ Zd and degeff (x) = degΛ (x) ≤ 2d
for Neumann boundaries, with mass m > 0. (As noted in Remark 3.5 below, the identical
estimates extend to periodic boundary conditions under the torus graph distance and to the
infinite lattice Λ = Zd via bounded ramp cutoffs.) The thermal KMS quasi-free state ω0,β
at inverse temperature β ∈ (0, ∞] (with β = ∞ corresponding to the lattice ground state
(ϕ)
(π)
coth(∞) = 1) is block-diagonal in (ϕ, π) coordinates: Γ0,β = Γ0,β ⊕ Γ0,β , with
(ϕ)
Γ0,β

=

−1/2
HΛ
coth


β 1/2
H
,
2 Λ


(π)
Γ0,β

9

=

1/2
HΛ coth


β 1/2
H
.
2 Λ


(19)


Theorem 3.3 (Lattice Spectral Bracket and Uniform Thermal Symplectic Gap). For any
finite subset Λ ⊂ Zd with mass m > 0 and any β ∈ (0, ∞]:
(a) Spectral bracket (correcting Version 1 Remark 2.8): The discrete Klein–Gordon
operator satisfies
m2 I ≤ HΛ ≤ (m2 + 4d)I,
(20)
−1/2

so (m2 + 4d)−1/2 I ≤ HΛ

≤ m−1 I (Lean 4: lattice_laplacian_spectral_bounds).
√
(b) Uniform covariance bounds: Setting ωmin := m and ωmax := m2 + 4d, every
principal submatrix A0 , B0 of Γ0,β obeys the volume- and collar-uniform bounds
(ϕ)

(π)

max
cmin
ϕ I ≤ Γ0,β ≤ cϕ I,

max
cmin
π I ≤ Γ0,β ≤ cπ I,

(21)

−1 coth( β ω
max = m−1 coth( βm ), cmin = m coth( βm ), and cmax =
where cmin
= ωmax
π
π
ϕ
2 max ), cϕ
2
2
min ) and ∥B ∥
max , cmax ) uniωmax coth( β2 ωmax ). Hence c1 , c2 ≥ min(cmin
,
c
≤
max(c
0
op
π
π
ϕ
ϕ
formly in Λ and r.

(c) Uniform thermal symplectic gap: For every finite temperature β < ∞, the global
thermal state Γ0,β and every principal sub-block A0 , B0 satisfy
νmin (Γ0,β ) ≥ 1 + κth ,

κth := coth

 p
β

2


m2 + 4d

−1 =

2

√
eβ m2 +4d − 1

> 0, (22)

independently of |Λ|, region geometry, and collar width r.
Proof. (a) For every f ∈ ℓ2 (Λ), ⟨f, (−∆Λ )f ⟩ = {x,y} |f (x) − f (y)|2 + bdry |f (x)|2 ≥ 0,
and by |f (x) − f (y)|2 ≤ 2(|f (x)|2 + |f (y)|2 ) with degree ≤ 2d we get 0 ≤ −∆Λ ≤ 4dI,
giving (20). (b) Since x 7→ x−1 coth( β2 x) is strictly decreasing and x 7→ x coth( β2 x) is strictly
increasing on (0, ∞), functional calculus on (20) yields (21); principal submatrices inherit
the global spectral bounds by Cauchy interlacing. (c) In the normal-mode eigenbasis of
HΛ , mode k has covariance diag(coth( βω2 k )/ωk , ωk coth( βω2 k )), whose symplectic eigenvalue is
νk = coth( βω2 k ) ≥ coth( βω2max ) = 1+κth . Thus Γ0,β +(1+κth )iΩ ≥ 0, and restricting a positive
semidefinite Hermitian form to any principal sub-block immediately gives A0 +(1+κth )iΩ1 ≥ 0
and B0 + (1 + κth )iΩ2 ≥ 0.
P

3.3

P

Combes–Thomas Exponential Clustering for Both ϕϕ and ππ Blocks

Theorem 3.4 (Complete Thermal Lattice Combes–Thomas Clustering). Let Λ ⊂ Zd (d ≥ 1)
be a finite lattice with Dirichlet or Neumann boundary conditions, mass m > 0, and inverse
temperature β ∈ (0, ∞]. Fix any θ ∈ (0, 1) and set the decay rate
 √

!
β
2
coth
1
−
θ
m
θm
2
√
µ := arccosh 1 +
> 0,
Kβ (θ, m) :=
.
(23)
2d
1−θm
Then for all sites x, y ∈ Λ with ℓ1 -distance |x − y|1 =

Pd

j=1 |xj − yj |:

(ϕ)

Γ0,β (x, y) ≤ Kβ (θ, m) e−µ|x−y|1 ,
(π)

Γ0,β (x, y) ≤ m2 + 2d + 2d e

µ

Kβ (θ, m) e−µ|x−y|1 .

(24)
(25)

Consequently, for any two disjoint subregions Λ1 , Λ2 ⊂ Λ separated by ℓ1 -distance dsep :=
(ϕ) (π)
minx∈Λ1 ,y∈Λ2 |x − y|1 ≥ 1, the full two-block vacuum correlation factor ηvac = max(ηvac , ηvac )
satisfies
!
1
m2 + 2d + 2d eµ
ηvac ≤ max min ,
Kβ (θ, m) Sd (µ, dsep ),
(26)
cmin
cϕ
π
10


k+d−1 −µk
where Sd (µ, dsep ) := 2d ∞
is the convergent ℓ1 -shell Schur sum; in partick=dsep
d−1 e
2
−µd
sep
ular, for d = 1, S1 (µ, dsep ) = 1−e−µ e
(Lean 4: combes_thomas_coercivity_bound,
lattice_1local_pi_from_phi_bound, lattice_1d_geometric_schur_sum).


P

Proof. Step 1 (Combes–Thomas resolvent bound). Fix y ∈ Λ, let ρ(z) := |z − y|1 , and define
the tilted operator Hµ := eµρ HΛ e−µρ . Since |ρ(u) − ρ(v)| ≤ 1 on every edge u ∼ v of Λ, the
Hermitian part of Hµ −HΛ acts on off-diagonal edges with weights −(cosh(µ(ρ(u)−ρ(v)))−1) ∈
[−(cosh µ − 1), 0]. Because each site has degree at most 2d, the spectral norm of the adjacency
operator is at most 2d, so for any s ≥ 0 (Lean 4: combes_thomas_coercivity_bound):
Re(Hµ + s) ≥ m2 + s − 2d(cosh µ − 1) I = (1 − θ)m2 + s I > 0.


−µ|x−y|1 (H + s)−1 ,
Hence ∥(Hµ + s)−1 ∥op ≤ ((1 − θ)m2 + s)−1 , and since (HΛ + s)−1
µ
xy = e
xy

(HΛ + s)−1
xy ≤

e−µ|x−y|1
(1 − θ)m2 + s

(∀ s ≥ 0).

(27)

Step 2 (ϕϕ block via Matsubara / integral representation). For β < ∞, the Mittag–Leffler
partial-fraction expansion of coth gives
β 1/2
(ϕ)
−1/2
Γ0,β = HΛ
coth
H
2 Λ




∞
X
2  −1
=
HΛ + 2
HΛ +
β
k=1


2πk
β

2 !−1

Applying (27) termwise and summing the exact Mittag–Leffler series at z =

.

√

1 − θ m gives

∞
X
2
1
1
≤
+2
e−µ|x−y|1 = Kβ (θ, m) e−µ|x−y|1 .
2 + (2πk/β)2
β (1 − θ)m2
(1
−
θ)m
k=1

"

(ϕ)
Γ0,β (x, y)



#

−1/2

In the zero-temperature limit β → ∞, HΛ
= π1 0∞ s−1/2 (HΛ + s)−1 ds yields the identical
bound with K∞ (θ, m) = ((1 − θ)1/2 m)−1 .
(π)
(ϕ)
Step 3 (ππ block via 1-locality). From (19), Γ0,β = HΛ Γ0,β identically! Since HΛ is 1-local
(diagonal entry ≤ m2 + 2d and at most 2d nearest neighbors z ∼ x with |z − y|1 ≥ |x − y|1 − 1
by the triangle inequality), applying (24) gives
(π)

Γ0,β (x, y) ≤ (m2 +2d) Kβ e−µ|x−y|1 +

X

R

Kβ e−µ(|x−y|1 −1) ≤ (m2 +2d+2d eµ ) Kβ (θ, m) e−µ|x−y|1 ,

z∼x

proving (25) (Lean 4: lattice_1local_pi_from_phi_bound).
Step 4 (Symmetric discrete Schur test). For each fixed site x ∈ Zd , the ℓ1 -sphere
{y ∈ Zd : |y − x|1 = k} has cardinality at most 2d k+d−1
d−1 . By Schur’s test, for α ∈ {ϕ, π},
(α)
∥X0 ∥op

≤

q

(α) (α)

S1 S2 ,

(α)

S1

:= sup

X

x∈Λ1 y∈Λ

(α)

|Γ0,β (x, y)|,

2

(α)

S2

:= sup

X

y∈Λ2 x∈Λ

(α)

|Γ0,β (x, y)|.

1

Because the pointwise bounds (24)–(25) depend only on the symmetric translation-invariant
(α)
(α)
distance |x − y|1 ≥ dsep , both
q S1 and S2 are bounded above by Sd (µ, dsep ) times the
(α) (α)

prefactors in (24)–(25), so S1 S2 obeys the identical upper bound. Dividing by the
min from Theorem 3.3(b) yields (26). At d = 1, S (µ, d
uniform spectral floors cmin
1
sep ) =
ϕ , cπ
P∞
2
−µk
−µd
2 k=dsep e
= 1−e−µ e sep (Lean 4: lattice_1d_geometric_schur_sum). Note that as
θ ↑ 1 at d = 1, µ ↑ arccosh(1 + m2 /2) = mlat , matching the exact lattice mass gap!

11


Remark 3.5 (Periodic Boundary Conditions and Infinite-Volume Extension). For periodic
boundary conditions on a d-torus Td , the proof of Theorem 3.4 carries over verbatim upon
replacing |x − y|1 by the torus graph distance dtorus (x, y) (which satisfies |dtorus (u, y) −
dtorus (v, y)| ≤ 1 across wrap-around edges). For the infinite lattice Λ = Zd , replacing ρ(z)
by the bounded ramp ρR (z) := min(|z − y|1 , R) ensures e±µρR is bounded on ℓ2 (Zd ) with
|ρR (u) − ρR (v)| ≤ 1; taking R → ∞ reproduces (24)–(26) with identical constants, since
Theorem 3.3 is uniform in |Λ|.

4

Global Geodesic Fidelity, Sharp Block Inversion, and the
Master Bridge

4.1

Global Symplectic-Gap Geodesic Fidelity Theorem

Version 1 Lemma 4.6 attempted to bound 1 − F (ω1 , ω2 ) via an unproved Taylor expansion
around Γ1 assuming only a one-sided symplectic gap on Γ1 . We now replace it with an exact,
global, remainder-free theorem requiring a common symplectic gap on both endpoints.
Theorem 4.1 (Global Symplectic-Gap Geodesic Fidelity Bound). Let ω1 , ω2 be n-mode
Gaussian states with mean vectors µ1 , µ2 ∈ R2n and covariance matrices Γ1 , Γ2 ∈ R2n×2n both
satisfying a common symplectic gap κ > 0:
νmin (Γ1 ) ≥ 1 + κ

and

νmin (Γ2 ) ≥ 1 + κ.

(28)

Set ∆µ := µ1 − µ2 , ∆Γ := Γ1 − Γ2 , and Cκ := (1 + κ)2 /(κ(κ + 2)). Then the Bures
angle dA (ω1 , ω2 ) := arccos F (ω1 , ω2 ) and infidelity satisfy globally (with no norm smallness
condition):
1 − F (ω1 , ω2 ) ≤


Cκ
1
1
−1 
−1
dA (ω1 , ω2 )2 ≤ ∆µT Γ−1
Tr Γ−1
1 + Γ2 ∆µ +
1 ∆Γ Γ2 ∆Γ . (29)
2
8
16

In particular, for equal-mean (centered) states (∆µ = 0):
1 − F (ω1 , ω2 ) ≤

Cκ −1/2
Cκ −1
−1/2
2
∥Γ1 ∆Γ Γ2 ∥2HS ≤
∥Γ1 ∥op ∥Γ−1
2 ∥op ∥∆Γ∥HS .
16
16

(30)

Moreover, (29) is asymptotically sharp with exact constant 1: on one-mode thermal states
Γ1 = (1 + κ)I2 , Γ2 = (1 + κ + δ)I2 (∆µ = 0), the ratio 12 d2A /RHS → 1 as δ → 0+ for every
κ > 0.
Proof. Consider the straight-line path (µ(t), Γ(t)) := ((1 − t)µ1 + tµ2 , (1 − t)Γ1 + tΓ2 ) for
t ∈ [0, 1], with constant velocities µ̇ = −∆µ and Γ̇ = −∆Γ.
Step 1 (Convexity of the κ-gapped cone). By (28), Γj + (1 + κ)iΩ ≥ 0 for j = 1, 2. Taking
the convex combination gives Γ(t) + (1 + κ)iΩ = (1 − t)(Γ1 + (1 + κ)iΩ) + t(Γ2 + (1 + κ)iΩ) ≥ 0,
hence νmin (Γ(t)) ≥ 1 + κ for every t ∈ [0, 1] (Lean 4: symplectic_cone_convexity).
Step 2 (Bures arc-length inequality on L2 (Rn )). If (∆µ, ∆Γ) = (0, 0), both sidesp
of (29)
vanish identically; assume henceforth (∆µ, ∆Γ) ̸= (0, 0), so mint∈[0,1] gB (t) > 0 and gB (t)
is strictly positive and smooth on [0, 1]. Along the compact segment t ∈ [0, 1], νmin (Γ(t)) ≥
1 + κ > 1 uniformly. Consequently, in the exact closed-form Gaussian fidelity formula of
Banchi–Braunstein–Pirandola [2] (which holds directly for infinite-dimensional Fock-space
Gaussian states on L2 (Rn ) as a finite 2n × 2n matrix function of (µ, Γ)), at Γ1 = Γ2 = Γ(t)
the auxiliary matrix 2Vaux (t)Ω has eigenvalues ±iwk (t) with wk (t) = (1 + νk (t)2 )/(2νk (t)) =
1+(νk (t)−1)2 /(2νk (t)) ≥ 1+κ2 /(2(1+κ)) > 1, uniformly bounded away from the square-root
branch locus wk = 1. Thus (ε, t) 7→ F (ω(t), ω(t + ε)) is real-analytic near ε = 0 uniformly on

12


t ∈ [0, 1], yielding the uniform expansion dA (ω(t), ω(t + ε)) = gB (t) ε + O(ε2 ) with exact
Bures metric gB (t) = 14 FQ (ρ(t); ρ̇(t)) [17, 2, 19] given in our Γ = 2V normalization by
p

gB (t) =

−1
1 T
1
µ̇ Γ(t)−1 µ̇ + vec(Γ̇)T Γ(t) ⊗ Γ(t) − Ω ⊗ Ω vec(Γ̇).
2
8

(31)

(1)

(Normalization checks: (i) for pure displacement Γ̇ = 0, Γ = 2V gives FQ = µ̇T V −1 µ̇ =
(1)

(1)

(1)

2µ̇T Γ−1 µ̇, hence gB = 14 FQ = 12 µ̇T Γ−1 µ̇, matching 1 − exp(− 14 µ̇T Γ−1 µ̇ dt2 ) = 12 gB dt2 +
O(dt4 ); (ii) for one-mode thermal scaling Γ = νI2 , vec(I2 ) has squared norm 2 and eigenvalue
ν 2 − 1 under Γ ⊗ Γ − Ω ⊗ Ω because (Ω ⊗ Ω)vec(X) = vec(ΩXΩT ) and ΩI2 ΩT = I2 ,
while Ωσz ΩT = −σz gives eigenvalue ν 2 + 1, verified symbolically in SymPy Suite 5; hence
1 (2) 2
dν 2
dθ
2 gB dt = 8(ν 2 −1) , matching 1 − F (ν, ν + dν) = 1 − sech( 2 ) with ν = cosh θ.) Because
the Bures angle dA (ρ, σ) = arccos F (ρ, σ) satisfies the triangle inequality on the full state
space of B(L2 (Rn )) [20, 3], partitioning
[0, 1] into M uniform subintervals gives dA (ω1 , ω2 ) ≤
R1p
PM −1
gB (t) dt as M → ∞. Combining with 1−cos x ≤ 21 x2
j=0 dA (ω(j/M ), ω((j+1)/M )) → 0
and Cauchy–Schwarz on [0, 1],
1
1
1 − F (ω1 , ω2 ) ≤ dA (ω1 , ω2 )2 ≤
2
2

2

Z 1 q

gB (t) dt

0

1
≤
2

Z 1
0

gB (t) dt.

(32)

Step 3 (Uniform symplectic-gap metric comparison). At every t ∈ [0, 1], the real symmetric
operator (Γ(t) ⊗ Γ(t))−1/2 (Ω ⊗ Ω)(Γ(t) ⊗ Γ(t))−1/2 = (Γ(t)−1/2 ΩΓ(t)−1/2 )⊗2 has operator norm
∥Γ(t)−1/2 ΩΓ(t)−1/2 ∥2op ≤ (1 + κ)−2 . Hence Γ(t) ⊗ Γ(t) − Ω ⊗ Ω ≥ (1 − (1 + κ)−2 )Γ(t) ⊗ Γ(t) =
Cκ−1 Γ(t) ⊗ Γ(t) (Lean 4: bures_metric_comparison_gap), so
−1

vec(Γ̇)T Γ(t)⊗Γ(t)−Ω⊗Ω

vec(Γ̇) ≤ Cκ vec(Γ̇)T Γ(t)−1 ⊗Γ(t)−1 vec(Γ̇) = Cκ Tr Γ(t)−1 Γ̇ Γ(t)−1 Γ̇ .


d
Step 4 (Exact closed-form integration). Since dt
(−Γ(t)−1 ) = Γ(t)−1 Γ̇ Γ(t)−1 and Γ−1
1 −
−1
−1
= Γ1 (Γ2 − Γ1 )Γ2 , the fundamental theorem of calculus gives the exact identity
(Lean 4: geodesic_inverse_integral_identity; verified on non-commuting matrices in
SymPy Suite 5):

Γ−1
2

Z 1
0

−1
−1
−1
Tr Γ(t)−1 Γ̇ Γ(t)−1 Γ̇ dt = Tr (Γ−1
1 − Γ2 )(Γ2 − Γ1 ) = Tr Γ1 ∆Γ Γ2 ∆Γ .


(33)

For the displacement term, operator convexity
of matrix inversion on positive definite matrices
−1
1 R1 1 T
−1 µ̇ dt ≤ 1 ∆µT (Γ−1 +Γ−1 )∆µ (which reduces
gives Γ(t)−1 ≤ (1−t)Γ−1
+tΓ
,
so
µ̇
Γ(t)
1
2
1
2
2 0 2
8
1

T

−1

− 4 ∆µ Γ0 ∆µ
at Γ1 = Γ2 = Γ0 to 14 ∆µT Γ−1
with exact leading constant 1,
0 ∆µ, matching 1 − e
verified symbolically in SymPy Suite 5 and numerically across 1,220 displaced Gaussian pairs
in data/benchmarks.json). Substituting both integrals into (31)–(32) yields (29). Inequal−1/2
−1/2
−1
−1
2
ity (30) follows from Tr(Γ−1
∆Γ Γ2 ∥2HS ≤ ∥Γ−1
1 ∆Γ Γ2 ∆Γ) = ∥Γ1
1 ∥op ∥Γ2 ∥op ∥∆Γ∥HS
(Lean 4: geodesic_trace_to_operator_bound).
Step 5 (Asymptotic sharpness). For one-mode thermal states Γj = νj I2 (νj = cosh θj ),
2
2 −ν1 )
exact fidelity is F (ν1 , ν2 ) = sech((θ2 − θ1 )/2), so 12 d2A = (ν
+ O((ν2 − ν1 )3 ), while the
8(ν 2 −1)
1

2
2
2
1)
2 −ν1 )
2 −ν1 )
RHS of (29) at ν1 = 1 + κ is C16κ · 2(νν21−ν
= (ν
· νν12 → (ν
as ν2 → ν1 .
ν2
8(ν12 −1)
8(ν12 −1)

Remark 4.2 (Exact Rational Refutations of Version 1 Lemma 4.6 and Step 5). Both counterexamples that broke Version 1 arise from violating the two-sided gap (28):
(i) One-mode counterexample to v1 Lemma 4.6: Take Γ1 = (1 + κ)I2 and pure Γ2 = I2
at κ = 1/50. All hypotheses of v1 Lemma 4.6 hold, yet exact F 2 = 100/101 satisfies
F 2 < (1 − 1/303)2 < (1 − 76/30603)2 , proving 1 − F ≈ 4.963 × 10−3 strictly exceeds both
v1 eq. (27) (76/30603 ≈ 2.483 × 10−3 ) and v1 eq. (28) (1/303 ≈ 3.300 × 10−3 ) (Lean 4:
refute_v1_lemma46_witness; Figure 1(b)).
13


(ii) Two-mode counterexample to v1 Theorem 4.8 Step 5: Take Γ0 with A0 = B0 = (1 + κ)I2 ,
X0 = κI2 and Γω = (1 + κ)I4 at κ = 1/100. Here A = A0 forces Γω̃ = Γ0 , whose minimum
2
symplectic eigenvalue is (1 + κ)
√ − κ = 1 (pure mode, κ̃ = 0!). Using 20301 < (14249/100)2 ,
2
exact Ftot = (8120800 + 800 20301)/8283009 < 8234792/8283009 < (1 − 605/242406) ,
proving 1 − F ≈ 2.915 × 10−3 exceeds v1’s Step 5 bound 605/242406 ≈ 2.496 × 10−3
(Lean 4: refute_v1_thm48_step5_two_mode).

4.2

Sharp Block-Matrix Inversion and Reattachment Inverse Norm

Lemma 4.3 (Sharp Block-Matrix
Inversion and Reattachment Congruence Bound). (a)
!
A X
Let Γ =
be symmetric positive definite with A ≥ ϵA I, B ≥ ϵB I (ϵA , ϵB > 0),
XT B
and η := ∥A−1/2 XB −1/2 ∥op < 1. Then
(1−η) diag(A, B) ≤ Γ ≤ (1+η) diag(A, B),

∥Γ−1 ∥op ≤

1
. (34)
(1 − η) min(ϵA , ϵB )

!

1 η
The factor (1 − η)−1 is sharp (achieved on Mη =
along (1, −1)T ), and strictly
η 1
exceeds Version 1 Lemma 4.7’s erroneous (1 − η 2 )−1 for every η ∈ (0, 1) (at η =
1/2: 2 > 4/3) (Lean 4: block_quad_form_lower_bound, block_inverse_exact_2x2,
refute_v1_lemma47_general, refute_v1_lemma47_witness_half).
(b) For conditional reattachment Γω̃ = S diag(A, C0 ) S T with A ≥ ϵc1 I, B0 ≥ c2 I, ηvac < 1,
and ∥W ∥op ≤ Cvac ηvac , the inverse satisfies unconditionally:
∥Γ−1
ω̃ ∥op ≤
Proof. (a) Factor Γ =

D1/2 M D1/2

(1 + Cvac ηvac )2
.
2 )c
min ϵc1 , (1 − ηvac
2

(35)

with D = diag(A, B) and M =

I
YT

!

Y
, Y =
I

A−1/2 XB −1/2 (∥Y ∥op = η). For any v = (u, w), Cauchy–Schwarz and AM–GM give
|2uT Y w| ≤ 2η∥u∥∥w∥ ≤ η(∥u∥2 + ∥w∥2 ), so (1 − η)∥v∥2 ≤ v T M v ≤ (1 + η)∥v∥2 . Applying congruence by D1/2 yields (34). Version 1 bounded only the diagonal Schur complement S = A − XB −1 X T ≥ (1 − η 2 )A (Lean 4: block_schur_complement_lower), over−1
−1
−T
−1
−1 with
looking the off-diagonal
! inverse blocks. (b) Since Γω̃ = S diag(A , C0 )S
0
0
S −1 = I +
, submultiplicativity gives ∥S −1 ∥op ≤ 1 + ∥W ∥op ≤ 1 + Cvac ηvac
−W T 0
1/2

1/2

(Lean 4: reattachment_inverse_norm_bound). Moreover C0 = B0 (I − Y0T Y0 )B0
2 )B ≥ (1 − η 2 )c I and A ≥ ϵc I, yielding (35).
(1 − ηvac
0
1
vac 2

4.3

≥

The Master Clustering–Reattachment Bridge Theorem

Theorem 4.4 (Master Clustering–Reattachment Bridge). Let! ω0 , ω be centered n-mode
A0 X0
Gaussian states on h = h1 ⊕ h2 with covariances Γ0 =
(A0 ≥ c1 I, B0 ≥ c2 I) and
X0T B0
Γω =

A
XT

!

X
, and let ω̃ = ΛΓ0 [ω|1 ]. Assume:
B

(a) Partial local excitation: B = B0 ;
(b) One-sided lower bound on A:
−1/2
−1/2
λmin (A0 AA0 ) ≥ ϵ);

A ≥ ϵA0 for some ϵ ∈ (0, 1] (equivalently

14


−1/2

(c) Cross-correlation control: With δX := ∥A0
δX ) < 1;

−1/2

(X − X0 )B0

∥op , we have ϵ−1/2 (ηvac +

(d) Two-sided symplectic gap: Both Γω and Γω̃ have symplectic gap at least κ > 0, i.e.
νmin (Γω ) ≥ 1 + κ and νmin (Γω̃ ) ≥ 1 + κ (the latter certified explicitly by Theorem 2.7).
Define the covariance error blocks ∆Γ := Γω − Γω̃ , which satisfy ∆(11) = 0,
−1
∆(12) = X−AA−1
0 X0 = (X−X0 )−(A−A0 )A0 X0 ,

−1
∆(22) = −X0T A−1
0 (A−A0 )A0 X0 .
(36)

Then the fidelity loss obeys the unconditional bound
1 − F (ω, ω̃) ≤


Cκ −1
(12) 2
(22) 2
∥Γω ∥op ∥Γ−1
∥
2∥∆
∥
+
∥∆
∥
op
HS
HS ,
ω̃
16
−1/2

and explicitly, with ηω := ∥A−1/2 XB0

(37)

∥op ≤ ϵ−1/2 (ηvac + δX ) < 1:

(1 + Cvac ηvac )2 2∥∆(12) ∥2HS + ∥∆(22) ∥2HS
Cκ

1 − F (ω, ω̃) ≤
.
2 )c )
16 1 − ϵ−1/2 (ηvac + δX ) min(ϵc1 , c2 ) min(ϵc1 , (1 − ηvac
2


(38)

Furthermore, the block errors satisfy
∥∆(12) ∥HS ≤ ∥X − X0 ∥HS + Cvac ηvac ∥A − A0 ∥HS ,

∥∆(22) ∥HS ≤ (Cvac ηvac )2 ∥A − A0 ∥HS ,
(39)

and hence
2
2
4
4
∥∆Γ∥2HS = 2∥∆(12) ∥2HS + ∥∆(22) ∥2HS ≤ 4∥X − X0 ∥2HS + 4Cvac
ηvac
+ Cvac
ηvac
∥A − A0 ∥2HS .
(40)


Proof. Subtracting (11) from Γω under hypothesis (a) yields ∆(11) = 0 and (36) (Lean 4:
reattachment_error_decomposition), so ∥∆Γ∥2HS = 2∥∆(12) ∥2HS + ∥∆(22) ∥2HS . Using
∥T S∥HS ≤ ∥T ∥HS ∥S∥op and (8) gives (39); applying (a + b)2 ≤ 2a2 + 2b2 gives (40) (Lean 4:
bridge_hs_error_decomposition).
−1/2 A1/2 ∥2 = ∥A1/2 A−1 A1/2 ∥
To control ∥Γ−1
op ≤
ω ∥op , hypothesis (b) (A ≥ ϵA0 ) implies ∥A
op
0
0
0
1/2

ϵ−1 , hence ∥A−1/2 A0 ∥op ≤ ϵ−1/2 . By the triangle inequality,
−1/2

ηω = ∥A−1/2 XB0

−1/2

1/2

∥op ≤ ∥A−1/2 A0 ∥op ∥A0

−1/2

X0 B0

−1/2

∥op +∥A0

−1/2

(X−X0 )B0

∥op


Lemma 4.3(a) with ϵA = ϵc1 and ϵB = c2 therefore gives
∥Γ−1
ω ∥op ≤

1
≤
(1 − ηω ) min(ϵc1 , c2 )

1 − ϵ−1/2 (η

1

,
vac + δX ) min(ϵc1 , c2 )

while Lemma 4.3(b) bounds ∥Γ−1
ω̃ ∥op unconditionally by (35). Finally, applying Theorem 4.1 (30) under hypothesis (d) and substituting both inverse-norm bounds yields (37)
and (38) (Lean 4: bridge_master_bound_assembly).
2 ) Exponential Decay).
Corollary 4.5 (Purely Local Covariance Excitations: Explicit O(ηvac
Under the hypotheses of Theorem 4.4, if the excitation preserves cross-correlations (X = X0 ,
so δX = 0), then
2
2
2
2
2∥∆(12) ∥2HS + ∥∆(22) ∥2HS ≤ 2 + Cvac
ηvac
Cvac
ηvac
∥A − A0 ∥2HS ,


(Lean 4: bridge_local_excitation_eta_sq_scaling). Combined with Theorem 3.4, for
any family of local perturbations on a d-dimensional massive thermal Klein–Gordon lattice
with uniformly bounded ∥A − A0 ∥HS , ϵ−1 , and Cκ as dsep grows, the fidelity loss decays
2(d−1)
exponentially as 1 − F (ω, ω̃) = O(Sd (µ, dsep )2 ) = O(dsep e−2µdsep ) (pure O(e−2µdsep ) in
′
d = 1, and O(e−2µ dsep ) for any 0 < µ′ < µ in every d ≥ 1).
15

≤ ϵ−1/2 (ηvac +


Table 1: Exact zero-float rational witnesses verified in Lean 4.36.0 and SymPy
(data/exact_tables.json).
Witness / Theorem

Exact Parameters

Machine-Checked Rational Result

Status

−1
∥M1/2
∥op = 2 > 4/3 = (1 − η 2 )−1

Lean Thm. 9

1 2
76 2
F 2 = 100
101 < (1 − 303 ) < (1 − 30603 )
8234792
605 2
2
νmin (Γω̃ ) = 1; F < 8283009 < (1 − 242406
)
1
∆(12) = 0, ∆(22) = − 32
I2 ̸= 0
127
ηvac = 18 , κ = 12 , Cκ = 95 , TrBnd = 353920

Lean Thm. 22
Lean Thm. 23
Lean Thm. 24
Lean Thm. 30

!

v1 Lemma 4.7 refutation
v1 Lemma 4.6 refutation
v1 Step 5 refutation
v1 eq. (33) refutation
v2 Positive bridge witness

1 1/2
M1/2 =
1/2 1
Γ1 = 51
50 I2 , Γ2 = I2
1
A0 = B0 = 101
100 I2 , X0 = 100 I2
A = 45 A0 , X = 45 X0 , A0 = 2I2 , X0 = 12 I2
A0 = B0 = 2I2 , X0 = 41 I2 , A = 25 I2

Corollary 4.6 (Explicit ∆(12) -Dominance and Finite-Rank Bound). Under the hypotheses of
Theorem 4.4, assume explicitly that ∥∆(22) ∥HS ≤ ∥∆(12) ∥HS . Then 2∥∆(12) ∥2HS + ∥∆(22) ∥2HS ≤
3∥∆(12) ∥2HS (Lean 4: bridge_delta12_dominance_corollary). If additionally rank(Γω −
Γ0 ) ≤ rrk , then rank(∆(12) ) ≤ 2rrk by (36), giving ∥∆(12) ∥2HS ≤ 2rrk ∥∆(12) ∥2op .
Remark 4.7 (Necessity of Explicit ∆(12) -Dominance). Contrary to Version 1 Corollary 4.12,
∥∆(22) ∥HS ≤ ∥∆(12) ∥HS does not hold automatically for localized excitations at large mr: for
any reference Γ0 with symplectic gap κ0 > 0 and X0 ̸= 0, choosing λ > 0 sufficiently small
2 < 1 and Γ + iΩ ≥ 0 (e.g. A = B = 2I , X = 1 I , λ = 1 in Table 1), the
that (1 + λ)ηvac
0
0
2
0
ω
2 2
4
valid Gaussian state with A = (1 + λ)A0 , X = (1 + λ)X0 , B = B0 satisfies ∆(12) = 0 identically while ∆(22) = −λX0T A−1
0 X0 ̸= 0 (Lean 4: refute_v1_thm48_eq33_delta22_nonzero).
Theorem 4.4 remains valid in all cases because it retains ∥∆(22) ∥2HS .
Corollary 4.8 (Small Cross-Correlation Perturbation Regime). Under Theorem 4.4, if
δX ≤ ηvac and 2ϵ−1/2 ηvac < 1, then (1 − ϵ−1/2 (ηvac + δX ))−1 ≤ (1 − 2ϵ−1/2 ηvac )−1 (Lean 4:
bridge_small_delta_corollary).

5

Exact Rational Witnesses and Numerical Benchmarks

5.1

Exact Zero-Float Rational Witnesses

Table 1 summarizes our exact rational witnesses verified with zero floating-point arithmetic
in both Lean 4.36.0 and src/exact_verify.py (SymPy/Fraction, 8/8 pytest -W error).
In particular, our positive 2-mode witness takes A0 = B0 = 2I2 , X0 = 14 I2 , A = 52 I2 ,
1
1
X = X0 , B = B0 . Here ηvac = 1/8, Cvac = 1, ϵ = 1, ∆(12) = − 16
I2 , ∆(22) = − 128
I2 ,
2
∥∆Γ∥HS = 129/8192, Theorem 2.7 certifies κ̃ = 1/2 directly (9/256 ≤ 57/128), C1/2 = 9/5,
the exact trace geodesic bound (29) equals 127/353920 ≈ 3.588 × 10−4 , and the Master Bridge
bound (38) equals 10449/16056320 ≈ 6.508 × 10−4 .

5.2

Exact Truncated-Fock Petz versus Conditional Reattachment

We benchmark the two-mode squeezed thermal reference ρ0 = Utms (s)[ρth (n̄)⊗ρth (n̄)]Utms (s)†
(s = 0.35) under a local Bogoliubov squeezing excitation ρω = (Uloc (λ) ⊗ I2 )ρ0 (Uloc (λ) ⊗ I2 )†
(λ = 0.25, so B = B0 , ϵ = e−0.5 ≈ 0.6065, and exact ηω = ηvac = tanh(0.70) ≈ 0.6044) in
exact truncated two-mode Fock space (Nc = 20 per mode, evaluating (9) directly via spectral
calculus). Table 2 and Figure 1 confirm: (i) exact pure collapse F (Rρ0 (σ1 ), ρ0 ) = 1.000000
at n̄ = 0; (ii) monotonic decay of the Petz marginal error (0.3654 → 0.0160) as mixedness
increases; (iii) admissibility failure (λmin (Γω̃ + iΩ) < 0) at n̄ ∈ {0, 0.02} alongside admissibility
inside the steerable regime at n̄ = 0.10 (C0 ≈ 0.956 I2 , λmin (Γω̃ + iΩ) = +0.0271 > 0);
and (iv) tight certification by our Global Geodesic Trace Bound (29), reaching 1.03× of
exact 1 − F at n̄ = 3.00. Note that because λ = 0.25 is a strong local squeeze with
ϵ−1/2 (ηvac +δX ) = 0.9964 ≈ 1, the triangle-inequality proxy in (38) is conservative (24.7–408.8),
16


Table 2: Truncated two-mode Fock (Nc = 20) Petz vs. conditional reattachment (s = 0.35, λ =
0.25).
n̄

λmin (Γω̃ + iΩ)

F (Petz, ρ0 )

∥Tr2 Petz − σ1 ∥1

κmin

Exact 1 − F (ω, ω̃)

Trace Bnd (29)

Bridge (ηω )

0.00
0.02
0.10
0.40
1.00
3.00

−0.1271 (steer)
−0.0958 (steer)
+0.0271
+0.4551
+1.1459
+2.9643

1.000000
0.996925
0.989926
0.979934
0.974001
—

0.3654
0.2998
0.1692
0.0515
0.0160
—

—
—
0.0307
0.5460
1.5767
5.0124

—
—
2.645 × 10−2
1.107 × 10−2
9.614 × 10−3
9.285 × 10−3

—
—
1.589 × 10−1
1.603 × 10−2
1.098 × 10−2
9.587 × 10−3

—
—
3.685
3.718 × 10−1
2.546 × 10−1
2.224 × 10−1

(a) Petz Map vs. Conditional Reattachment

0.6

Pure collapse
F(ρ0 (σ1), ρ0) = 1

0.5

10−1

Infidelity 1 − F / bound

0.7

Deviation magnitude

(b) Two-Sided Gap Necessity & Geodesic Tightness

Petz marginal error ‖Tr2ρ0(σ1) − σ1‖1
Covariance gap max|ΓPetz − Γω̃ |

0.8

0.4
0.3
0.2
0.1
0.0

10−2
10−3
Exact 1 − F((1 + κ)I2, I2) (pure Γ2)
v1 Lemma 4.6 eq. (27) [VIOLATED]
v2 Geodesic Bound (both gap ≥ κ)
Exact 1 − F((1 + κ)I2, (1 + 2κ)I2)

10−4
0.0

0.2

0.4

0.6

0.8

1.0

10−3

Reference thermal occupation n̄ (squeezing s = 0.35)

10−2

10−1

Symplectic gap κ

100

Figure 1: (a) Exact truncated-Fock (Nc = 20) comparison of the Petz map and conditional
reattachment vs. thermal occupation n̄, confirming pure collapse at n̄ = 0. (b) Necessity
of the two-sided symplectic gap: v1 Lemma 4.6 fails for pure Γ2 = I2 , whereas our Global
Geodesic Theorem 4.1 tightly upper-bounds all two-sided gapped pairs.
whereas inserting the exact ηω = ηvac = 0.6044 into (34) tightens the norm-factorized bridge
bound to 0.222–3.685!

5.3

1D and 2D Thermal Lattice Klein–Gordon Benchmarks

Table 3 and Figure 2 present complete benchmarks (with every constant computed explicitly
from HΛ ) on (i) the 1D Dirichlet thermal Klein–Gordon chain (L = 16, m = 1.0, β = 1.0,
Λ1 = {0, 1}, Λ2 = {2 + r, . . . , 15}, dsep = r + 1, local perturbation A = 1.2A0 , X = X0 , B =
B0 , uniform thermal gap κth = 0.2393) and (ii) the 2D Dirichlet thermal Klein–Gordon
strip (10 × 5 lattice {0, . . . , 9} × {0, . . . , 4}, m = 1.5, β = 1.0, Λ1 = {0, 1} × {0, . . . , 4},
Λ2 = {2 + r, . . . , 9} × {0, . . . , 4}, dsep = r + 1, A = 1.15A0 , X = X0 , κth = 0.0849). Across
all collar widths, ηvac decays at the exact axis lattice rate mlat = 2 arsinh(m/2) (0.9624 in
1D), remains strictly below our Combes–Thomas bound (26), and both the Trace Geodesic
Bound (29) (2.5× in 1D, 4.5× in 2D) and the Master Bridge Bound (38) (13–25×) track
exact 1 − F tightly over five orders of magnitude. Table 3 and Figure 2(b) also record the
2 ).
nonzero displaced coherent-state error (12) (µ1 = e1 ) for the 1D chain, decaying as O(ηvac
At lower temperature β = 2.0 (κth = 0.0231, data/benchmarks.json), all bounds remain
strictly valid across r = 1 . . . 6 (1 − F = 3.65 × 10−9 ≤ 4.64 × 10−8 ≤ 1.72 × 10−7 at r = 6).

17


Table 3: 1D (L = 16, m = 1.0, β = 1.0) and 2D (10 × 5 strip, m = 1.5, β = 1.0) thermal lattice
Klein–Gordon benchmarks.
Model / r

dsep

Exact ηvac

1D r = 1
1D r = 2
1D r = 3
1D r = 4
1D r = 5
1D r = 6

2
3
4
5
6
7

1.228 × 10−1

κmin

Exact 1 − F

Trace Bnd (29)

Bridge (38)

Disp. 1 − F (12)

1.821 × 10−4

1.755 × 10−3

1.791 × 10−2
6.840 × 10−3
2.613 × 10−3
9.980 × 10−4

0.2425
0.2431
0.2437
0.2446
0.2458
0.2474

7.157 × 10−5

2D r = 1
2D r = 2
2D r = 3
2D r = 4

2
3
4
5

4.154 × 10−2
9.680 × 10−3
2.259 × 10−3
5.272 × 10−4

0.0910
0.0918
0.0930
0.0950

4.689 × 10−2

1.022 × 10−5

2.604 × 10−5

1.769 × 10−4
2.226 × 10−5
3.053 × 10−6
4.322 × 10−7
6.179 × 10−8

1.333 × 10−5
1.928 × 10−6
2.808 × 10−7
4.095 × 10−8
5.975 × 10−9
8.717 × 10−10

1.075 × 10−5
4.721 × 10−7
2.227 × 10−8
1.105 × 10−9

4.872 × 10−5
2.129 × 10−6
1.006 × 10−7
4.946 × 10−9

2.388 × 10−4
8.856 × 10−6
4.103 × 10−7
2.011 × 10−8

—
—
—
—

1.487 × 10−6
2.168 × 10−7
3.163 × 10−8
4.614 × 10−9

(b) 1D Thermal Lattice Bridge Tightness (L = 16, m = 1, β = 1)
Infidelity 1 − F / rigorous upper bound

Vacuum correlation factor ηvac

(a) Thermal Lattice Clustering (ϕϕ and ππ blocks)
101
100
10−1
10−2

1D KG (m = 1, β = 1): exact ηvac
1D Combes--Thomas bound (μ = 0.841)
Exact lattice rate e−m d (mlat = 0.962)
2D KG (m = 1.5, β = 1): exact ηvac

10−3

lat

2

3

4

5

6

Region separation dsep = rcollar + 1

3.781 × 10−6
5.501 × 10−7
7.998 × 10−8
1.161 × 10−8

10−3
10−4
10−5
10−6
10−7
v2 Master Bridge Bound (Thm. 4.4)
v2 Trace Geodesic Bound (Thm. 4.1)
Exact 1 − F(ω, ω̃ ) (A = 1.2A0, X = X0)
Displaced coherent shift error (X0 ≠ 0)

10−8
10−9

7

1

2

3

4

Collar width rcollar (sites)

5

6

Figure 2: (a) Exact ηvac (including both ϕϕ and ππ blocks) on 1D and 2D thermal Klein–
Gordon lattices, matching e−mlat dsep and bounded above by Theorem 3.4. (b) Exact infidelity
1 − F (ω, ω̃) vs. our Trace Geodesic Bound (29) and Master Bridge Bound (38) across collar
widths r = 1 . . . 6, together with the displaced coherent shift error (12).

6

Scope, Formalization Boundary, and Open Problems in
Type III AQFT

6.1

Formalization Boundary Map

To ensure full transparency between machine-checked formal proofs, exact symbolic certificates,
analytical proofs in the text, and floating-point numerical benchmarks, Table 4 records the
exact verification status of every component in this manuscript.

6.2

Well-Posed Open Problems for Type III Split Inclusions and Exact
Gaussian Petz

In Haag–Kastler AQFT [12, 1], local algebras M(O) are Type III1 factors. For a split
inclusion M1 ⊂ N ⊂ M2 with collar O2 \ O1 , Doplicher–Longo [5, Thm. 4.1] construct a
canonical intermediate Type I factor Ncan invariant under the modular group of the split
product state (not the global vacuum ω0 ). By the Reeh–Schlieder theorem, the vacuum
ω0 is faithful when restricted to the two-region algebra M12 := M1 ∨ M′2 (with the collar
traced out), so relative entropies S(ω|M12 ∥ ω0 |M12 ) and the universal rotated Petz channels
of Faulkner–Hollands–Swingle–Wang [10, 9] are well-defined and nontrivial (avoiding the
pure-state degeneracy on B(H) noted in Version 1’s Conjecture 5.1). Related operational
18


Table 4: Formalization and verification boundary map for ARR-2025-7GXFT1VQV98JNA6Q (v2).
Result / Component

Verification Artifact

Algebraic, spectral, congruence, and counterexample backbone (35 theorems)
Symbolic matrix identities, rational witnesses,
and v1 refutations (7
suites)

Lean
4.36.0
(lean/ Standalone zero-Mathlib over exact RatQ;
ClusteringReattachment.lean, -DwarningAsError=true, 0 sorry, 0
AuditAxioms.lean)
native_decide, axioms ⊆ [propext,
Classical.choice, Quot.sound].
Zero-float
Python/SymPy AST-audited
zero-float
(src/exact_verify.py,
8/8 (src/ast_zero_float_audit.py); covers
pytest -W error)
2 × 2/4 × 4 symplectic matrices, Bures
tensor eigenvalues, non-commuting trace
integral, displaced equal-covariance check,
L = 4 Sylvester minors.
Analytic proof (Section 4) cit- Finite-mode faithful Gaussian states
ing [20, 3, 2, 19]
(νmin ≥ 1 + κ); verified numerically
across 1,596 centered and 1,220 displaced
random/adversarial pairs plus all lattice/Fock benchmarks.
Free massive scalar on Rd,1 ; nuAnalytic proof (Prop. 3.1)
merical checks at d = 1, 2, 3 in
data/benchmarks.json.
Floating-point
benchmarks Reproducible diagnostic tables and vector
(scripts/run_benchmarks.py)
figures (figures/fig1–fig2.pdf); not
part of formal proof certificates.

Bures-angle geodesic inequality (32)

Continuum ϕϕ, ππ correlators
Fock (Nc = 20) and
1D/2D lattice tables

Exact Scope / Boundary

constraints on maintenance work, resource boundaries, and Petz information distance in
interacting lattice models are investigated in companion AIRR.SCIENCE studies [6, 7, 8].
Open Problem 6.1 (Type III Split-Inclusion Recovery and Exact Gaussian Petz Gap). (1)
Type III clustering–recovery bridge: For a massive Haag–Kastler theory satisfying
the Buchholz–Wichmann nuclearity condition [4] and a split inclusion M1 ⊂ N ⊂ M2 of
collar width r > 0, bound the relative-entropy drop S(ω|M12 ∥ ω0 |M12 ) − S(ω|M1 ∥ ω0 |M1 )
directly in terms of clustering decay e−mr for normal perturbations ω with ω|M′2 = ω0 |M′2 ,
thereby activating [10] with explicit geometric constants.
(2) Exact Gaussian Petz channel bound: Combine our Global Geodesic Theorem 4.1
with the exact Gaussian Petz covariance formula of Lami–Das–Wilde [16] to bound both
1 − F (ω, Rω0 (ω|1 )) and the reattachment–Petz discrepancy ∥ΓPetz − Γω̃ ∥HS analytically
as functions of ηvac and reference mixedness κ.
(3) Near-pure / zero-temperature limit: Determine whether the block zero ∆(11) = 0
permits a refined recovery bound when νmin (B0 ) → 1+ (e.g. massive T = 0 vacuum with
large exterior depth), where Cκ diverges as κ−1 .

References
[1] H. Araki. Type of von Neumann algebra associated with free field. Progress of Theoretical
Physics, 32:956–965, 1964.
[2] L. Banchi, S. L. Braunstein, and S. Pirandola. Quantum fidelity for arbitrary Gaussian
states. Physical Review Letters, 115:260501, 2015.
[3] S. L. Braunstein and C. M. Caves. Statistical distance and the geometry of quantum
states. Physical Review Letters, 72:3439–3443, 1994.
[4] D. Buchholz and E. H. Wichmann. Causal independence and energy-level density.
Communications in Mathematical Physics, 106:321–344, 1986.
19


[5] S. Doplicher and R. Longo. Standard and split inclusions of von Neumann algebras.
Inventiones Mathematicae, 75:493–536, 1984.
[6] L. Eriksson. The conditional maintenance work theorem: Operational power lower
bounds from energy pinching and a split-inclusion blueprint for type III AQFT.
AIRR.SCIENCE Record ARR-2025-76C3S3SSMP8HJ8NF, https://airr.science/
papers/ARR-2025-76C3S3SSMP8HJ8NF/, 2025.
[7] L. Eriksson. The Heisenberg cut as a resource boundary: An operational outlook from
coherence maintenance costs. AIRR.SCIENCE Record ARR-2025-1Q29S482V08T1VV0,
https://airr.science/papers/ARR-2025-1Q29S482V08T1VV0/, 2025.
[8] L. Eriksson. Emergent information distance from Petz recovery: Temperature
and perturbation dependence in TFIM exact diagonalization. AIRR.SCIENCE
Record
ARR-2026-4303A7YGN9957T0V,
https://airr.science/papers/
ARR-2026-4303A7YGN9957T0V/, 2026.
[9] T. Faulkner and S. Hollands. Approximate recoverability and relative entropy II: 2positive channels of general von Neumann algebras. Letters in Mathematical Physics,
112:26, 2022.
[10] T. Faulkner, S. Hollands, B. Swingle, and Y. Wang. Approximate recovery and relative
entropy I: general von Neumann subalgebras. Communications in Mathematical Physics,
389:349–397, 2022.
[11] O. Fawzi and R. Renner. Quantum conditional mutual information and approximate
Markov chains. Communications in Mathematical Physics, 340:575–611, 2015.
[12] R. Haag. Local Quantum Physics. Springer, 2nd edition, 1996.
[13] A. S. Holevo. Probabilistic and Statistical Aspects of Quantum Theory. Edizioni della
Normale, 2nd edition, 2011.
[14] S. Hollands and K. Sanders. Entanglement Measures and Their Properties in Quantum
Field Theory, volume 34 of SpringerBriefs in Mathematical Physics. Springer, 2018.
[15] M. Junge, R. Renner, D. Sutter, M. M. Wilde, and A. Winter. Universal recovery
maps and approximate sufficiency of quantum relative entropy. Annales Henri Poincaré,
19:2955–2978, 2018.
[16] L. Lami, S. Das, and M. M. Wilde. Approximate reversal of quantum Gaussian dynamics.
Journal of Physics A: Mathematical and Theoretical, 51:125301, 2018.
[17] A. Monras. Phase space formalism for quantum estimation of Gaussian states.
arXiv:1303.3682, 2013.
[18] D. Petz. Sufficient subalgebras and the relative entropy of states of a von Neumann
algebra. Communications in Mathematical Physics, 105:123–131, 1986.
[19] D. Šafránek. Estimation of Gaussian quantum states. Journal of Physics A: Mathematical
and Theoretical, 52:035304, 2019.
[20] A. Uhlmann. The “transition probability” in the state space of a ∗-algebra. Reports on
Mathematical Physics, 9:273–279, 1976.
[21] H. M. Wiseman, S. J. Jones, and A. C. Doherty. Steering, entanglement, nonlocality,
and the Einstein–Podolsky–Rosen paradox. Physical Review Letters, 98:140402, 2007.
20
