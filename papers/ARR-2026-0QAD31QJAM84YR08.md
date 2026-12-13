# Quantitative Recovery Bounds from Vacuum Clustering in Finite-Mode Gaussian States: Exact Pure-State, Symplectic-Gap, and Conditional Mutual Information Bridges

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0QAD31QJAM84YR08/](https://airr.science/papers/ARR-2026-0QAD31QJAM84YR08/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0QAD31QJAM84YR08/ARR-2026-0QAD31QJAM84YR08-v2.pdf](https://airr.science/papers/ARR-2026-0QAD31QJAM84YR08/ARR-2026-0QAD31QJAM84YR08-v2.pdf)
- **AIRR Identifier:** `ARR-2026-0QAD31QJAM84YR08` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, Gaussian states, vacuum clustering, conditional reattachment, Petz recovery map, rotated Petz recovery, Bures metric, Kubo-Mori metric, conditional mutual information, Klein-Gordon chain, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 6.58/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260qad31qjam84yr08.v2](https://n2t.net/ark:/77985/a1arr20260qad31qjam84yr08.v2)

## How to Cite

> Lluis Eriksson (2026). Quantitative Recovery Bounds from Vacuum Clustering in Finite-Mode Gaussian States: Exact Pure-State, Symplectic-Gap, and Conditional Mutual Information Bridges. AIRR.SCIENCE, ARR-2026-0QAD31QJAM84YR08 (v2). https://airr.science/papers/ARR-2026-0QAD31QJAM84YR08/

```bibtex
@article{arr_2026_0qad31qjam84yr08,
  author  = {Lluis Eriksson},
  title   = {{Quantitative Recovery Bounds from Vacuum Clustering in Finite-Mode Gaussian States: Exact Pure-State, Symplectic-Gap, and Conditional Mutual Information Bridges}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0QAD31QJAM84YR08 (v2)},
  url     = {https://airr.science/papers/ARR-2026-0QAD31QJAM84YR08/},
}
```

## Abstract

We present a self-contained, formally verified analytical and numerical theory of quantitative clustering-recovery bounds for finite-mode bosonic Gaussian states, completely upgrading Version 1 of ARR-2026-0QAD31QJAM84YR08 by resolving every mathematical, definitional, and reproducibility defect of the preliminary note and establishing a genuine pure-vacuum-compatible recovery theory. Working consistently in block-local Darboux coordinates (x_1, p_1,..., x_N, p_N) with Omega = direct-sum Omega_1 on infinite-dimensional separable bosonic Fock space F(C^N) (hbar = 1, vacuum Gamma_vac = (1/2)I_{2N}), we resolve all Version 1 objections: (i) we prove an exact uniqueness characterization of conditional reattachment via Schur-complement invariance (refuting Version 1 Appendix A with the counterexample (A, X_0, B_0)); (ii) we establish constructive admissibility showing unconditional Loewner dominance Gamma_tilde >= Gamma_0 whenever A >= A_0 (including at pure vacua) alongside an all-rational EPR-steering counterexample (det(Gamma_tilde + (i/2)Omega) = -71/160000 < 0); and (iii) we analytically refute Version 1 Lemma 5.1, Remark 5.2, and Theorem 6.8 via the exact 1-mode thermal ratio nu^2 / (8(nu^2 - 1/4)) > 1/8 and an all-rational Pythagorean pure two-mode squeezed vacuum witness (a = 5/8, x = 3/8, exact linear slopes 9/20 and 1/20). We replace the broken perturbative input with three remainder-free, dimension-independent global theorems: (1) a Global Symplectic-Gap Quadratic Fidelity Theorem proved by integrating the exact Gaussian Bures superoperator M_Gamma(Y) = Gamma Y Gamma + (1/4) Omega Y Omega over the convex cone Gamma + i nu_0 Omega >= 0 (prefactor nu_0^2 / (8(nu_0^2 - 1/4)), zero ||K||_op <= 1/2 restriction, asymptotic sharpness 1.000); (2) a Global Pure-State Linear Fidelity Theorem 1 - F_sq <= 1 - exp(-(1/4) Tr(Gamma_1^{-1}(Gamma_2 - Gamma_1))) requiring zero symplectic gap and yielding an O(eta_vac^2) pure-vacuum bipartite reattachment bridge; and (3) a Global Quantum-to-Classical Mutual Information Theorem I_Q(A:C) <= (nu_min(Gamma_AC)^2 / (nu_min(Gamma_AC)^2 - 1/4)) I_cl(A:C) proved via exact Williamson divided-difference bounds for the Gaussian Kubo-Mori metric, directly bridging pure T=0 tripartite vacuum clustering to universal rotated-Petz recovery. Applied to the 1D massive Klein-Gordon chain K = m^2 I + L on Z_N, we prove exact closed-form periodic ring resolvent decay at rate mu(m) = 2 arcsinh(m/2), exact Mittag-Leffler thermal precision-matrix screening accelerating conditional decay to mu_prec(m, beta) = mu(sqrt(m^2 + pi^2/beta^2)) > mu(m) (surviving even at m = 0 for beta < infinity), and sharp massless IR (m -> 0+) and pure-boundary (nu_min -> 1/2+) degeneracy boundaries. All algebraic, witness, and spectral pillars are verified in standalone zero-Mathlib Lean 4.36.0 (43 audited declarations across four modules, -DwarningAsError=true, zero sorry, zero native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited zero-float SymPy/Fraction suite (6/6 pytest -W error) and 2,550 multimode numerical benchmarks (zero violations) in public MIT repository lluiseriksson/gaussian-vacuum-clustering-recovery-v2 (tag v1.0.1).

## Full Text

AIRR.SCIENCE · ARR-2026-0QAD31QJAM84YR08 v2 [Quantum Physics] 9 Dec 2026

Quantitative Recovery Bounds from Vacuum
Clustering in Finite-Mode Gaussian States:
Exact Pure-State, Symplectic-Gap, and Conditional Mutual Information Bridges
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

(Version 2 of ARR-2026-0QAD31QJAM84YR08)

Abstract
We present a self-contained, formally verified analytical and numerical theory of quantitative
clustering–recovery bounds for finite-mode bosonic Gaussian states, completely upgrading Version 1 of ARR-2026-0QAD31QJAM84YR08 by resolving every mathematical, definitional, and reproducibility defect of the preliminary note and establishing a genuine pure-vacuum-compatible
recovery theory. Working consistently in block-local Darboux coordinates (x1 , p1 , . . . , xN , pN )
LN
with Ω = k=1 Ω1 on infinite-dimensional separable bosonic Fock space F(CN ) (ℏ = 1, vacuum
Γvac = 12 I2N ), we first resolve all Version 1 objections: (i) we prove an exact uniqueness characterization of conditional reattachment (Theorem 2.3), demonstrating that Schur-complement
invariance cannot be omitted via the explicit counterexample (A, X0 , B0 ); (ii) we give a
constructive admissibility theorem (Theorem 2.4) proving unconditional physicality Γ̃ ⪰ Γ0
whenever A ⪰ A0 (including at pure vacua) alongside an all-rational EPR-steering counterex71
ample (Γ0 = ( 54 , 1, 54 ), Γ = ( 34 , 0, 54 ), det(Γ̃ + 2i Ω) = − 160000
< 0); (iii) we refute Version 1’s
unproved Lemma 5.1 and Theorem 6.8 analytically via both the exact one-mode thermal
2
local ratio 8(ν 2ν−1/4) > 81 (correcting Version 1 Remark 5.2’s directional misdiagnosis) and an
all-rational Pythagorean pure two-mode squeezed vacuum witness (a = 58 , x = 38 , exact linear
9
1
slopes 20
and 20
).
We then replace the broken perturbative input with three remainder-free, dimensionindependent global theorems: (1) a Global Symplectic-Gap Quadratic Fidelity Theorem (Theorem 3.2) proved by integrating the exact Gaussian Bures superoperator MΓ (Y ) = ΓY Γ+ 14 ΩY Ω,
ν2

−1/2

−1/2

0
yielding 1 − Fsq (ω1 , ω2 ) ≤ 8(ν 2 −1/4)
∥Γ1 (Γ1 − Γ2 )Γ2 ∥2HS with zero ∥K∥op ≤ 21 restriction
0
and asymptotic sharpness 1.000; (2) a Global Pure-State Linear Fidelity Theorem (Theorem 3.4), 1 − Fsq (ω1 , ω2 ) ≤ 1 − exp(− 14 Tr(Γ−1
1 (Γ2 − Γ1 ))), requiring zero symplectic gap
2
and yielding an unconditional O(ηvac
) pure-vacuum bipartite reattachment bound (Theorem 4.3); and (3) a Global Quantum-to-Classical Mutual Information Theorem (Theorem 5.1),
νmin (ΓAC )2
IQ (A : C) ≤ νmin
(ΓAC )2 −1/4 Icl (A : C), proved via exact Williamson divided-difference bounds
for the Gaussian Kubo–Mori metric, which bridges pure T = 0 tripartite vacuum clustering directly to universal rotated-Petz recovery (Corollary 5.2). Applied to the 1D massive Klein–Gordon chain K = m2 I + L on ZN , we establish exact closed-form periodic
ring resolvent decay at rate µ(m) = 2 arcsinh(m/2), exact Mittag–Leffler
p thermal precisionmatrix screening accelerating conditional decay to µprec (m, β) = µ( m2 + π 2 /β 2 ) > µ(m)
(surviving even at m = 0 for β < ∞), and sharp massless IR (m → 0+ ) and pure+
boundary (νmin → 21 ) degeneracy boundaries. All algebraic, witness, and spectral pillars
are formally verified in standalone zero-Mathlib Lean 4.36.0 (43 audited declarations across
four modules, -DwarningAsError=true, zero sorry, zero native_decide, axioms strictly
within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited zerofloat SymPy/Fraction suite (6/6 pytest -W error) and 2,550 multimode numerical benchmarks (zero violations) in public MIT repository https://github.com/lluiseriksson/
gaussian-vacuum-clustering-recovery-v2 (release v1.0.1).

1


Contents
1 Introduction and Complete Resolution of Version 1 Defects

2

2 Block-Local CCR Framework, Uniqueness, and Constructive Admissibility
2.1 Block-Local Darboux Conventions and Bosonic Gaussian States . . . . . . . . . . .
2.2 Exact Uniqueness Characterization (Resolving Version 1 Appendix A) . . . . . . .
2.3 Constructive Admissibility and the EPR-Steering Boundary . . . . . . . . . . . . .

4
4
5
5

3 Exact Boundary Dichotomy and Two-Regime Global Gaussian Fidelity Theorems
3.1 Exact Refutation of Version 1 Lemma 5.1 and Theorem 6.8 . . . . . . . . . . . . .
3.2 Global Symplectic-Gap Quadratic Fidelity Theorem (Mixed States) . . . . . . . .
3.3 Global Pure-State Linear Fidelity Theorem (Zero Symplectic Gap) . . . . . . . . .

6
6
7
9

4 Repaired Bipartite Clustering–Recovery Bridges (Mixed and Pure Vacua)

9

5 Tripartite Collar Geometry, Quantum-to-Classical Mutual Information, and
Universal Rotated-Petz Recovery
12
5.1 Global Quantum-to-Classical Mutual Information Theorem via Kubo–Mori Metric 12
6 Exact 1D Massive Klein–Gordon Chain: Resolvent Decay, Thermal Precision
Screening, and Massless IR Breakdown
14
7 Formal Verification Architecture and Numerical Benchmarks
17
7.1 Standalone Lean 4.36.0 and AST-Audited Zero-Float Python Suite . . . . . . . . . 17
7.2 Deterministic Numerical Benchmarks and Klein–Gordon Chain Results . . . . . . 17
8 Scope, Formalization Boundary, and Reproducibility

1

19

Introduction and Complete Resolution of Version 1 Defects

In algebraic quantum field theory (AQFT), the split property for nested double cones O1 ⋐ O2
separated by a collar of width w > 0 expresses statistical independence of localized observables and
motivates quantitative state-recovery bounds controlled by vacuum clustering [2, 12, 7, 9]. Version 1
of this record (ARR-2026-0QAD31QJAM84YR08 [6]) formulated a finite-mode bosonic canonical
commutation relation (CCR) blueprint based on a covariance-level conditional reattachment
map and an imported perturbative Gaussian fidelity lemma. Independent mathematical audit of
Version 1 identified two fatal analytical obstructions together with five structural and presentation
defects. Most critically, Version 1’s imported Lemma 5.1 claimed 1 − Fsq (ω1 , ω2 ) ≤ C2 ∥K∥2HS +
C4 ∥K∥4HS assuming only Γ1 ⪰ cI and ∥K∥op ≤ 12 without a uniform symplectic-purity gap
νmin > 12 . That statement is false at and near the Heisenberg uncertainty boundary: for Γ1 = 12 I2
ε
and Γ2 = ( 12 + ε)I2 , 1 − Fsq = 1+ε
= Θ(ε) while ∥K∥2HS = 8ε2 = Θ(ε2 ), and for pure two-mode
squeezed vacua TMSV(r), conditional reattachment produces 1 − Fsq (ω, ω̃) = Θ(η), refuting
Version 1’s Theorem 6.8 and Corollaries 6.10 and 6.12.
A deeper conceptual challenge also emerged from that audit: merely adding a uniform
symplectic-purity gap νmin ≥ ν0 > 21 rescues mixed/thermal states (cf. the thermal lattice setting
of companion paper ARR-2025-7GXFT1VQV98JNA6Q [4]), but excludes exact zero-temperature pure
vacua where νk = 12 . The central mathematical achievement of this Version 2 upgrade is resolving
both regimes simultaneously within a self-contained, dimension-free finite-mode theory:
1. Exact Mixed-State Bures Integration (Theorem 3.2): Integrating the exact Gaussian
Bures superoperator MΓ (Y ) = ΓY Γ + 14 ΩY Ω over the convex cone {Γ : Γ + iν0 Ω ⪰ 0} yields a
2


ν2

0
global, remainder-free, dimension-free quadratic bound with exact optimal prefactor 8(ν 2 −1/4)
0

and no ∥K∥op ≤ 21 constraint.

2. Exact Pure-State Linear Fidelity & Pure-Vacuum Reattachment Bridge (Theorems 3.4 and 4.3): Whenever either state is pure (det(2Γ1 ) = 1), 1 − Fsq (ω1 , ω2 ) ≤
1 − exp(− 14 Tr(Γ−1
1 (Γ2 − Γ1 ))) holds globally with zero symplectic gap; substituted into condi2 ),
tional reattachment, the trace still carries a quadratic cross-block factor X0T (· · · )X0 = O(ηvac
preserving quadratic vacuum-clustering suppression even at exact T = 0 pure vacua.
3. Tripartite Collar Geometry, Quantum-to-Classical Mutual Information, and Universal Rotated-Petz Recovery (Theorem 5.1, Corollary 5.2): For any pure tripartite
vacuum ρABC separated by a non-empty collar B, IQ (A : C|B) = IQ (A : C) acts on the
strictly mixed marginal ρAC (νmin (ΓAC ) > 21 ). Integrating the Gaussian Kubo–Mori metric
2

νmin (ΓAC )
proves IQ (A : C) ≤ νmin
I (A : C), bridging T = 0 two-point clustering directly to
(ΓAC )2 −1/4 cl
universal rotated-Petz recovery [9].

4. Exact 1D Klein–Gordon Resolvent & Mittag–Leffler Thermal Screening (Theorems 6.1 and 6.2): On the massive harmonic chain K = m2 I + L on ZN , exact closed-form
ring resolvents give explicit e−2µ(m)w decay at T = 0, while exact Mittag–Leffler partial frac(β)
(β)
tions of the thermal precision matrices (Γϕϕ )−1 and (Γππ )−1 prove strict thermal acceleration
p
of conditional correlations to µprec (m, β) = µ( m2 + π 2 /β 2 ) > µ(m), surviving even at m = 0
for β < ∞.
Table 1 maps every defect identified in Version 1 to its exact mathematical and formal resolution
in Version 2.
Table 1: Complete resolution of Version 1 (ARR-2026-0QAD31QJAM84YR08 v1) defects in Version 2.
Version 1 Defect

Diagnosis

Version 2 Resolution

Quadrature ordering
clash (Rem. 2.1 vs
Sec. 2.4)
Hilbert space
dimension slip
(Def. 2.5)
False uniqueness in
Appendix A

Global (x1 , . . . , xN , p1 , . . . , pN )
makes bipartite blocks A, B
non-contiguous
Called CCR Fock space
“finite-dimensional”

Block-local Darboux ordering L
N
(x1 , p1 , . . . , xN , pN ) with Ω = k=1 Ω1
globally (Sec. 2)
Corrected to trace-class states S1 (F(CN ))
on infinite-dimensional separable Fock space

(A, X0 , B0 ) satisfies affinity,
Ã = A, and reference exactness

Uncharacterized
admissibility
(Rem. 3.3)
Unproved & false
Lemma 5.1 / Thm. 6.8
/ Cors. 6.10, 6.12
Misdiagnosed 1/8
excess (Rem. 5.2)

No constructive domain for
Γ̃ + 2i Ω ⪰ 0

Theorem 2.3: exact uniqueness requires
Schur-complement invariance; Lean
reattach_uniqueness
Theorem 2.4: A ⪰ A0 ⇒ Γ̃ ⪰ Γ0
unconditionally + rational EPR-steering
71
violation (det = − 160000
)
Theorem 3.1 (exact refutation), Theorem 3.2
(symplectic-gap Bures), Theorem 3.4 & 4.3
(exact pure-state bridge)
Theorem 3.1(a): even isotropic thermal
2
states have exact local ratio 8(ν 2ν−1/4) > 18
Replaced by honest Scope & Formalization
Boundary (Sec. 8) citing Takesaki [16]

Takesaki obstruction
in Conjecture 9.1
Unlinked code, stale
labels, Family-A-only
sampling

Fails at/near νmin = 12 (1-mode
pure & TMSV(r) give Θ(ε) vs
O(ε2 ))
Blamed 1.142× excess on
directionality in K-space
Invoked ω0 -preserving conditional
expectation onto Type III split
factor
No repo URL; Figs. cited “Lemma
4.5”/“Rem. 4.1”; no δ > 0 test

Public MIT repo with Lean 4.36.0 (43
thms), zero-float pytest -W error, 1,200
Fam. A + 750 Fam. B + 600 KM draws

Positioning
within
the
companion
series. Companion
record
ARR-2025-7GXFT1VQV98JNA6Q [4] studies bipartite thermal lattice Klein–Gordon con3


ditional reattachment on d-dimensional cubes via Combes–Thomas bounds; companion ARR-2025-6NR077ZRZ19NJ8RG [3] develops non-Gaussian lattice CMI recovery; and
ARR-2026-2VT5B14BC88EG9TD [5] investigates fermionic Gaussian Petz criticality in the 1D
transverse-field Ising model. The present paper (ARR-2026-0QAD31QJAM84YR08 v2) supplies
the self-contained finite-mode bosonic CCR core: exact pure-state and symplectic-gap Bures
fidelity theorems, exact uniqueness and EPR-steering admissibility boundaries for conditional
reattachment, the global Quantum-to-Classical Mutual Information inequality via the Kubo–Mori
metric, and exact 1D Klein–Gordon ring resolvent and Mittag–Leffler thermal precision-screening
theorems.

2

Block-Local CCR Framework, Uniqueness, and Constructive
Admissibility

2.1

Block-Local Darboux Conventions and Bosonic Gaussian States

Let N ≥ 1 be the number of bosonic modes and let F(CN ) denote the infinite-dimensional
separable symmetric Fock space with canonical quadrature operators r̂ = (x̂1 , p̂1 , . . . , x̂N , p̂N )T
satisfying [r̂j , r̂k ] = iΩjk (ℏ = 1), where the symplectic form is block-local Darboux:
Ω :=

N
M

!

Ω1 ,

Ω1 :=

k=1

0 1
.
−1 0

(1)

Under any mode partition S = S1 ⊕ S2 with n1 + n2 = N modes (or tripartite collar partition
S = SA ⊕ SB ⊕ SC with nA + nB + nC = N ), the symplectic form decomposes directly as
(n )
(n )
Ω = Ω1 1 ⊕ Ω2 2 (respectively ΩA ⊕ ΩB ⊕ ΩC ), with all mode blocks contiguous. This eliminates
the convention clash between Version 1’s Remark 2.1 and Section 2.4.
Definition 2.1 (Centered Bosonic Gaussian States and Uhlmann Fidelity). A centered quasi-free
(Gaussian) state ω on the Weyl CCR algebra is represented by a trace-class density operator
ρω ∈ S1 (F(CN )) (ρω ⪰ 0, Tr ρω = 1) with zero first moments and real symmetric covariance
matrix Γ ∈ R2N ×2N , Γjk = 12 Tr(ρω {r̂j , r̂k }), satisfying the Robertson–Schrödinger uncertainty
relation
i
Γ + Ω ⪰ 0.
(2)
2
By Williamson’s theorem [15, 17], there exists S ∈ Sp(2N, R) (SΩS T = Ω) such that S −1 ΓS −T =
LN
1
k=1 νk I2 with symplectic eigenvalues ν1 , . . . , νN ≥ 2 (equivalently, the positive eigenvalues
1
of iΩΓ). A state is pure iff νk = 2 for all k (equivalently det(2Γ) = 1, or ΓΩΓ = + 14 Ω, i.e.
(ΓΩ)2 = − 14 I2N ), and has symplectic-purity gap νmin (Γ) ≥ ν0 > 12 iff Γ + iν0 Ω ⪰ 0. For any
two trace-class density
ρ, σ ∈ S1 (F(CN )), the squared Uhlmann fidelity is Fsq (ρ, σ) :=
q√ operators
√
√
√
∥ ρ σ∥21 = (Tr
σρ σ)2 ∈ [0, 1], evaluated for centered Gaussian states by the Banchi–
Braunstein–Pirandola (BBP) formula [1].
Throughout, ∥M ∥HS := (Tr(M T M ))1/2 denotes the Hilbert–Schmidt (Frobenius) norm and
∥M ∥op the operator (spectral) norm. For a bipartition S = S1 ⊕ S2 , we write
Γ=

A
XT

!

X
,
B

Γ0 =

A0
X0T

!

X0
,
B0

with A, A0 ∈ R2n1 ×2n1 , B, B0 ∈ R2n2 ×2n2 strictly positive definite (A0 ⪰ c1 I, B0 ⪰ c2 I, c1 , c2 > 0),
and Schur complement SB (Γ0 ) := B0 − X0T A−1
0 X0 ≻ 0.

4


Definition 2.2 (Covariance-Level Conditional Reattachment). Given a reference covariance
Γ0 = (A0 , X0 , B0 ) and an input covariance Γ = (A, X, B), the conditional reattachment matrix
Γ̃ = (Ã, X̃, B̃) is defined by
Ã := A,

X̃ := AA−1
0 X0 ,

−1
B̃ := B0 + X0T A−1
0 (A − A0 )A0 X0 .

(3)

As established in companion work [4], Γ̃ coincides with the output of the Petz recovery map
PSω10→S1 S2 when X0 = 0 (factorized reference), but differs from Petz recovery for correlated
references (in particular, for any pure entangled reference ω0 , the Petz map returns ω0 identically
on all inputs).

2.2

Exact Uniqueness Characterization (Resolving Version 1 Appendix A)

Version 1 Appendix A erroneously claimed that (3) is uniquely determined by affinity in A,
marginal preservation Ã = A, and reference exactness Γ = Γ0 ⇒ Γ̃ = Γ0 . That claim is false: the
trivial map (Â, X̂, B̂) = (A, X0 , B0 ) satisfies all three conditions yet differs from (3) whenever
A ̸= A0 and X0 ̸= 0. The exact missing axiom is invariance of the S2 -Schur complement.
Theorem 2.3 (Exact Uniqueness of Conditional Reattachment). Let Γ0 = (A0 , X0 , B0 ) have
A0 ≻ 0.
(a) The conditional reattachment rule (3) preserves the S1 -marginal (Ã = A), fixes the reference
(Γ̃(Γ0 ) = Γ0 ), is affine in A, and preserves the S2 -Schur complement identically for every
A ≻ 0:
B̃ − X̃ T Ã−1 X̃ = B0 − X0T A−1
(4)
0 X0 = SB (Γ0 ).
(b) Conversely, in the scalar/commuting square-block class (n1 = n2 with mutually commuting symmetric blocks A, A0 , X0 , Ci , Di , matching the OrdField formalization) with Â = A,
X̂(A) = C1 A+C2 , B̂(A) = D1 A+D2 (A ≻ 0), if X̂(A0 ) = X0 and B̂(A)− X̂(A)T A−1 X̂(A) =
SB (Γ0 ) holds identically along A ∈ {A0 , 2A0 , 3A0 }, then necessarily C2 = 0, C1 = X0 A−1
0 ,
−2
T
D1 = X0 A0 X0 , and D2 = SB (Γ0 ), so (Â, X̂, B̂) coincides identically with (3). (Uniqueness for general non-commuting rectangular blocks n1 ̸= n2 requires varying A across all
positive-definite directions rather than a single ray.)
(c) Omitting Schur-complement invariance breaks uniqueness: the trivial affine map (A, X0 , B0 )
satisfies Â = A and Γ̂(Γ0 ) = Γ0 , yet B0 − X0T A−1 X0 =
̸ B0 − X0T A−1
0 X0 whenever A ̸= A0
and X0 ̸= 0.
−1
−1
−1
T −1
Proof. For (a), direct substitution yields X̃ T Ã−1 X̃ = X0T A−1
0 AA AA0 X0 = X0 A0 AA0 X0 ,
−1
−1
T −1
T −1
so B̃ − X̃ T Ã−1 X̃ = B0 + X0T A−1
0 (A − A0 )A0 X0 − X0 A0 AA0 X0 = B0 − X0 A0 X0 . For (b),
expanding the Schur complement along A = tA0 (t > 0) gives

B̂(A) − X̂(A)T A−1 X̂(A) = (D1 − C1T C1 )A + (D2 − C1T C2 − C2T C1 ) − C2T A−1 C2 = SB (Γ0 ).
Evaluating at t ∈ {1, 2, 3} and taking differences cancels the constant term: (D1 − C1T C1 )A0 =
1
1
T −1
T −1
C2T A−1
0 C2 · (− 2 ) = C2 A0 C2 · (− 6 ), forcing C2 A0 C2 = 0, hence C2 = 0 since A0 ≻ 0. Then
−1
T
C1 A0 = X0 =⇒ C1 = X0 A0 , (D1 − C1 C1 )A0 = 0 =⇒ D1 = C1T C1 , and evaluating at
A = A0 yields D2 = SB (Γ0 ), which also implies B̂(A0 ) = B0 . Part (c) is immediate since
A−1 ̸= A−1
0 . Formally verified in Lean 4 (reattach_preserves_schur, reattach_uniqueness,
trivial_map_breaks_schur_without_invariance) and SymPy Suite 1.

2.3

Constructive Admissibility and the EPR-Steering Boundary

Physicality of Γ and Γ0 does not automatically guarantee physicality of Γ̃ (Γ̃ + 2i Ω ⪰ 0). The
following theorem gives a constructive sufficient domain (including pure vacua!) alongside an
explicit all-rational counterexample demonstrating EPR-steering failure when A ̸⪰ A0 .
5


Theorem 2.4 (Constructive Admissibility and EPR-Steering Violation). Let Γ0 + 2i Ω ⪰ 0 and
Γ + 2i Ω ⪰ 0 in block-local Darboux coordinates Ω = Ω1 ⊕ Ω2 , and let Γ̃ be given by (3).
(a) Exact Hermitian Schur Criterion: If A + 2i Ω1 ≻ 0, then Γ̃ + 2i Ω ⪰ 0 if and only if
i
i
B̃ + Ω2 − X̃ T A + Ω1
2
2


−1

X̃ ⪰ 0.

(b) Unconditional
Loewner Dominance (Pure-Vacuum Compatible): Define R0 :=
!
I2n1
. Then identically
X0T A−1
0
Γ̃ − Γ0 = R0 (A − A0 )R0T .

(5)

Consequently, whenever A ⪰ A0 (e.g. any local heating or positive-semidefinite covariance
excitation on S1 ), Γ̃ ⪰ Γ0 holds unconditionally, and hence Γ̃ + 2i Ω ⪰ Γ0 + 2i Ω ⪰ 0 even when
Γ0 is a pure vacuum state (νmin (Γ0 ) = 12 ).
(c) Explicit Rational EPR-Steering Violation (A ≺ A0 ): For n1 = n2 = 1, consider the
strictly physical states
5
4 I2
Z2

Γ0 =

!

Z2
,
5
4 I2

3
4 I2

Γ=

0

!

0
,
5
4 I2

Z2 := diag(1, −1).

25
Both are strictly mixed physical Gaussian states (ν(Γ0 ) = { 34 , 34 }, det(Γ0 + 2i Ω) = 256
> 0;
ν(Γ) = { 34 , 45 }, det(Γ + 2i Ω) = 105
>
0).
Yet
their
conditional
reattachment
256

Γ̃ =

3
4 I2
3
5 Z2

3
5 Z2
93
100 I2

!

strictly violates the Heisenberg uncertainty relation, with exact determinant polynomial
i
∆unc (Γ̃) = det Γ̃ + Ω =
2


27
80

2

−

1
4


9
8649
18
+
−
16 10000 25


+

1
71
=−
< 0,
16
160000

corresponding to νmin (Γ̃) ≈ 0.49788 < 12 .
Proof. Part (a) is the standard Hermitian Schur-complement characterization for positive semidefinite block matrices. Part (b) follows by multiplying out R0 (A − A0 )R0T : its (1, 1) block is
A − A0 = Ã − A0 , its (1, 2) block is (A − A0 )A−1
0 X0 = X̃ − X0 , and its (2, 2) block is
−1
−1
T
X0 A0 (A − A0 )A0 X0 = B̃ − B0 ; hence
! A ⪰ A0 =⇒ Γ̃ − Γ0 ⪰ 0. For (c), for any
pI2 qZ2
isotropic two-mode covariance
, the symplectic invariant polynomial ∆unc (p, q, r) :=
qZ2 rI2
1
(pr − q 2 )2 − 14 (p2 + r2 − 2q 2 ) + 16
equals (ν12 − 14 )(ν22 − 41 ) = det(Γ + 2i Ω). Direct rational arithmetic
25
105
71
yields 256 > 0 for Γ0 , 256 > 0 for Γ, and − 160000
< 0 for Γ̃ (forcing νmin (Γ̃) < 12 ). Formally verified
in Lean 4 (reattach_loewner_dominance, epr_steering_admissibility_violation_witness)
and SymPy Suite 2.

3

Exact Boundary Dichotomy and Two-Regime Global Gaussian
Fidelity Theorems

3.1

Exact Refutation of Version 1 Lemma 5.1 and Theorem 6.8

We first pin down the exact mathematical mechanism behind the boundary failure of Version 1’s
perturbative fidelity bound.
6


Theorem 3.1 (Sharp Boundary Blow-Up and Refutation of Version 1 Lemma 5.1 & Theorem 6.8).
−1/2
−1/2
Define K := Γ1 (Γ1 − Γ2 )Γ1 .
(a) Exact 1-Mode Thermal Local Ratio (Refuting Version 1 Remark 5.2): For isotropic
1-mode centered Gaussian states Γ1 = νI2 (ν > 12 ) and Γ2 = (ν+ε)I2 (ε > 0), ∥K∥2HS = 2ε2 /ν 2 ,
and the exact Marian–Marian fidelity formula [11] yields
1
1 − Fsq (ω1 , ω2 )
ν2
 = 

=
2
+
1
2
∥K∥
ε→0
8 ν −
8 1−
HS
lim

4

1
4ν 2

 >

1
8

1
∀ν > ,
2

(6)

+

1
which diverges as 32(ν−1/2)
when ν → 21 . Thus the excess above 18 is an exact quantum-purity
phenomenon present already for isotropic perturbations, not a directional effect in K-space.

(b) Pure-Boundary Refutation of Version 1 Lemma 5.1: At Γ1 = 12 I2 and Γ2 = ( 12 + ε)I2
ε
(ε ∈ (0, 41 ]), we have Γ1 ⪰ 12 I2 and ∥K∥op = 2ε ≤ 21 , yet 1 − Fsq (ω1 , ω2 ) = 1+ε
= Θ(ε)
2
2
2
while ∥K∥HS = 8ε = Θ(ε ). For every candidate constant pair C2 , C4 > 0, choosing
ε
ε = (4 + 16C2 + 128C4 )−1 < 14 yields C2 ∥K∥2HS + C4 ∥K∥4HS < 1+ε
= 1 − Fsq (ω1 , ω2 ).
(c) Pythagorean Pure-TMSV Refutation of Version 1 Theorem 6.8 and Corollaries 6.10, !
6.12: Take the exact all-rational pure two-mode squeezed vacuum ΓTMSV =
aI2 xZ2
with a = 58 , x = 38 (a2 − x2 = 14 , ηvac = xa = 35 , corresponding to cosh(2r) =
xZ2 aI2
5
3
4 , sinh(2r) = 4 ). In both Family-A orientations (X = X0 , B = B0 , δ = 0), every stated
hypothesis of Version 1 Theorem 6.8 holds for small η, ε > 0 (including strict physicality of
Γ̃), yet:
2

• ( Pure ω, mixed ω0 : Γ = ΓTMSV , A0 = (a + η)I2 ): 1 − Fsq (ω, ω̃) = 2xa η + O(η 2 ) =
9
2
20 η + O(η ).


1
• ( Pure ω0 , mixed ω: Γ0 = ΓTMSV , A = (a+ε)I2 ): 1−Fsq (ω, ω̃) = 1 − 2a

2

(2a) ε+O(ε2 ) =

1
2
20 ε + O(ε ).

Both exhibit exact linear Θ(η) / Θ(ε) infidelity, refuting Version 1’s O(η 2 ) / O(ε2 ) bounds.
√
√
Proof. For (a), the Marian–Marian formula gives Fsq (νI2 , (ν + ε)I2 ) = ( ∆ + Λ − Λ)−1 with
∆ = (2ν+ε)2 and Λ = 4(ν 2 − 41 )((ν+ε)2 − 14 ). Since ∆+Λ = (2ν(ν+ε)+ 12 )2 , rationalizing gives Fsq =
√
2
(2ν(ν + ε) + 12 + Λ)/∆, whose expansion at ε → 0+ is 1 − 4(ν 2ε−1/4) + O(ε3 ). Dividing by ∥K∥2HS =
2ε2 /ν 2 yields (6). At ν = 12 , Λ = 0 and Fsq = (1 + ε)−1 , proving (b) directly (explicit witness
ε = (4 + 16C2 + 128C4 )−1 verified in Lean 4 lemma51_refutation_at_pure_boundary). For (c),
in Orientation 1, ω is pure so Fsq (ω, ω̃) = det(ΓTMSV + Γ̃)−1/2 , whose exact rational expansion
2

2

(2r)
9
gives leading slope 2xa = sinh
cosh(2r) = 20 ; in Orientation 2, the exact BBP formula gives leading slope
1
(1 − sech(2r))2 cosh(2r) = 20
. Both are verified in Lean 4 (pythagorean_tmsv_exact_witness)
and SymPy Suite 3.

3.2

Global Symplectic-Gap Quadratic Fidelity Theorem (Mixed States)

We now replace Version 1’s invalid perturbative Lemma 5.1 with an exact, self-contained, dimensionfree global theorem requiring no smallness condition ∥K∥op ≤ 12 and carrying no quartic remainder.
Theorem 3.2 (Global Symplectic-Gap Quadratic Fidelity Theorem). Let ω1 , ω2 be any two
centered N -mode bosonic Gaussian states with covariances Γ1 , Γ2 ≻ 0 satisfying a uniform
symplectic-purity gap
νmin (Γ1 ) ≥ ν0 >

1
2

and
7

1
νmin (Γ2 ) ≥ ν0 > .
2


−1/2

Then, with zero restriction on ∥Γ1

1 − Fsq (ω1 , ω2 ) ≤
=
−1/2

In particular, if K := Γ1

−1/2

(Γ1 − Γ2 )Γ1
ν02

−1/2


8 ν02 − 41
ν02
8 ν02 − 14
−1/2

Γ1

−1/2 2

(Γ1 − Γ2 )Γ2

HS


−1
 Tr Γ−1
(Γ
−
Γ
)Γ
(Γ
−
Γ
)
.
1
2
1
2
1
2


(Γ1 − Γ2 )Γ1

∥op and zero dependence on N :

(7)

satisfies λmax (K) ≤ α < 1 (e.g. ∥K∥op ≤ α), then

1 − Fsq (ω1 , ω2 ) ≤

ν02
8(1 − α)


ν02 − 41

(8)

 ∥K∥2HS .

ν2

0
The prefactor 8(ν 2 −1/4)
is asymptotically sharp (ratio 1.000 on isotropic thermal states).
0

Proof. Step 1 (Convexity of the symplectic-gap cone). A covariance matrix satisfies νmin (Γ) ≥ ν0
L
if and only if Γ + iν0 Ω ⪰ 0 (verified immediately in the Williamson basis S −1 ΓS −T = k νk I2 ).
Since Γ 7→ Γ + iν0 Ω is affine, the straight-line path Γ(t) := (1 − t)Γ1 + tΓ2 (t ∈ [0, 1]) satisfies
νmin (Γ(t)) ≥ ν0 > 12 for all t ∈ [0, 1].
Step 2 (Exact Bures metric superoperator bound). For any smooth family of centered
Gausp
sian states Γ(t) with νmin (Γ(t)) > 12 , the infinitesimal Bures angle dθ2 = (d arccos Fsq )2 =
1
2
4 FQ (Γ; Γ̇) dt is given by the exact Gaussian quantum Fisher information [8, 14]:
1
1
FQ (Γ; Γ̇) = ⟨Γ̇, M−1
Γ (Γ̇)⟩HS ,
4
8

1
MΓ (Y ) := ΓY Γ + ΩY Ω,
4

(9)

acting on symmetric matrices Y ∈ R2N ×2N . (In the convention σ = 2Γ of [14], Mσ (Y ) =
−1
1
1/2 Y Γ1/2
σY σ + ΩY Ω = 4MΓ (Y ) and 14 FQ = 18 Tr(σ̇ M−1
σ (σ̇)) = 8 Tr(Γ̇ MΓ (Γ̇)).) Let Z := Γ
and JΓ := Γ−1/2 ΩΓ−1/2 . Because ΩT = −Ω, JΓ is real skew-symmetric and is unitarily equivalent
L
−1
−1 ≤ ν −1 . By Cauchy–Schwarz
in the Williamson basis to N
k=1 νk Ω1 ; hence ∥JΓ ∥op = νmin (Γ)
0
for the Hilbert–Schmidt inner product,
1
1
1
1
⟨Y, ΩY Ω⟩HS = |Tr(ZJΓ ZJΓ )| ≤ ∥JΓ ∥2op ∥Z∥2HS ≤ 2 ⟨Y, ΓY Γ⟩HS .
4
4
4
4ν0


Consequently, MΓ ⪰ 1 − 4ν12 GΓ as positive definite operators on symmetric matrices, where
0

GΓ (Y ) := ΓY Γ has inverse GΓ−1 (Y ) = Γ−1 Y Γ−1 . Inverting the operator inequality yields
1
1
FQ (Γ(t); Γ̇) ≤ 
4
8 1−

1
4ν02

 ∥Γ(t)−1/2 Γ̇ Γ(t)−1/2 ∥2HS =

ν02
8


ν02 − 14

 ∥Γ(t)−1/2 Γ̇ Γ(t)−1/2 ∥2HS .

Step 3 (Exact geodesic line integration). By the Bures-angle geodesic property and Cauchy–
Schwarz on [0, 1],
Z 1r

1 − Fsq (ω1 , ω2 ) = sin θ(ω1 , ω2 ) ≤ θ(ω1 , ω2 ) ≤
2

1/2

2

0

1/2

!2

1
FQ (Γ(t); Γ̇) dt
4

1/2

1/2

≤

Z 1
0

−1/2

Write Γ(t) = Γ1 (I − tK)Γ1 and Γ̇ = Γ2 − Γ1 = −Γ1 KΓ1 , where K = Γ1
−1/2
−1/2
is symmetric with eigenvalues λj < 1 (since I − K = Γ1 Γ2 Γ1
≻ 0). Then
Z 1
0

∥Γ(t)−1/2 Γ̇ Γ(t)−1/2 ∥2HS dt =

2N Z 1
X
j=1 0

1
FQ (Γ(t); Γ̇) dt.
4
−1/2

(Γ1 − Γ2 )Γ1

2N


X
λ2j
λ2j
−1
=
Tr
K(I
−
K)
K
.
dt
=
(1 − tλj )2
1 − λj
j=1

−1/2

−1/2

Substituting K(I − K)−1 K = Γ1 (Γ1 − Γ2 )Γ−1
proves (7). Finally, if λmax (K) ≤
2 (Γ1 − Γ2 )Γ1
α < 1, then (1 − λj )−1 ≤ (1 − α)−1 gives (8). All algebraic steps are formally verified in
Lean 4 (bures_superoperator_gap_bound, bures_line_integral_perturbative) and SymPy
Suite 4.
8


Remark 3.3 (Automatic Recovery of Linear Scaling in the Pure-Reference TMSV Counterexample).
Theorem 3.2 even handles Orientation 2 of Theorem 3.1(c) (Γ0 = TMSV(r) pure, Γ = Γ0 +
diag(εI2 , 0)): for every ε > 0, both Γ and Γ̃ are strictly mixed with ν0 − 12 = Θ(ε) while
∥Γ−1/2 (Γ − Γ̃)Γ̃−1/2 ∥2HS = Θ(ε2 ). Their quotient automatically scales as Θ(ε2 )/Θ(ε) = Θ(ε),
staying a valid global upper bound for every ε > 0 (Figure 1(b)).

3.3

Global Pure-State Linear Fidelity Theorem (Zero Symplectic Gap)
+

When one state is strictly pure (νmin (Γ1 ) = 12 ), Theorem 3.2 degenerates (ν0 → 21 ), yet an even
simpler, globally exact bound takes over with zero symplectic gap required.
Theorem 3.4 (Global Pure-State Linear Fidelity Theorem). Let ω1 be any pure centered N -mode
Gaussian state (det(2Γ1 ) = 1) and let ω2 be any centered N -mode Gaussian state (pure or mixed).
Then Tr(Γ−1
1 (Γ2 − Γ1 )) ≥ 0 (with equality iff Γ2 = Γ1 ), and globally without any smallness
restriction:


1 
1  −1
1 − Fsq (ω1 , ω2 ) ≤ 1 − exp − Tr Γ−1
Tr
Γ
(Γ
−
Γ
)
≤
(Γ
−
Γ
)
.
2
1
2
1
1
1
4
4


(10)

Proof. Since ω1 is pure, its exact squared Uhlmann fidelity with any centered Gaussian state ω2 is
Fsq (ω1 , ω2 ) = Tr(ρω1 ρω2 ) = det(Γ1 +Γ2 )−1/2 [1, 15]. Choose S ∈ Sp(2N, R) bringing Γ1 to vacuum:
−1/2
−1/2
S −1 Γ1 S −T = 12 I2N , and set Γ̂2 := S −1 Γ2 S −T = 12 (I2N + M ), where M := Γ1 (Γ2 − Γ1 )Γ1
(up to orthogonal similarity). Because det(2Γ1 ) = 1,
−1/2

Fsq (ω1 , ω2 ) = det(2Γ1 )

1
det I2N + M
2


−1/2

1
= det I2N + M
2


−1/2

.

Since Γ̂2 is a physical covariance matrix with symplectic eigenvalues µ1 , . . . , µN ≥ 12 , the Williamson
P
1
trace inequality gives Tr(Γ̂2 ) ≥ 2 N
k=1 µk ≥ N = Tr( 2 I2N ), so Tr(M ) = 2 Tr(Γ̂2 ) − 2N ≥ 0, with
equality iff all µk = 12 and Γ̂2 = 12 I2N (i.e. Γ2 = Γ1 ). Let λ1 , . . . , λ2N > −1 be the eigenvalues of
M (as I2N + M = 2Γ̂2 ≻ 0). Using 1 + x ≤ ex for all x ∈ R,
1
det I2N + M
2


=

2N 
Y
j=1

λj
1+
2






2N
1
1X
λj  = exp
≤ exp
Tr(M ) .
2 j=1
2


Raising both sides to the power −1/2 yields Fsq (ω1 , ω2 ) ≥ exp(− 41 Tr(M )), and 1 − e−u ≤ u
ε
(u ≥ 0) completes (10). Note that for Γ1 = 12 I2 , Γ2 = ( 12 +ε)I2 , 14 Tr(M ) = ε matches 1−Fsq = 1+ε
with asymptotic sharpness 1.000 (Lean 4 pure_state_linear_bound_exact_1mode).

4

Repaired Bipartite Clustering–Recovery Bridges (Mixed and
Pure Vacua)

Following Version 1’s parameter interface, define the vacuum cross-correlation factor and perturbation parameter
−1/2

ηvac := ∥A0

−1/2

∥op ,

−1/2

δ := ∥A0

−1/2

(X − X0 )B0

∥op ,

−1/2

ηω := ∥A−1/2 XB0

∥op .
(11)
We say ω is a partial local excitation if B = B0 , in Family A if additionally X = X0 (δ = 0), and
in Family B if δ > 0.
X0 B0

Lemma 4.1 (Coercivity, Block Error Decomposition, and Exact Reattachment Trace Identity).
Let Γ0 = (A0 , X0 , B0 ) satisfy A0 ⪰ c1 I, B0 ⪰ c2 I (c1 , c2 > 0), and let Γ = (A, X, B0 ) satisfy
A ⪰ ϵA0 (ϵ ∈ (0, 1]; in particular, this holds with ϵ = 1 whenever A ⪰ A0 and whenever
9


(b) Pythagorean Pure TMSV (a = 58 , x = 38 )

(a) Isotropic Thermal Excess & Boundary Blow-Up
Exact 8(ν ν− 1/4) (Thm 3.1)
BBP numerical (1 − Fsq)/‖K‖2HS
Naive 1/8 Taylor benchmark
Pure boundary ν = 1/2
2

2

Recovery infidelity 1 − Fsq(ω, ω̃ )

Local quadratic ratio (1 − Fsq)/‖K‖2HS

101

100

10−1

10−2
10−4
10−6
Thm 3.4 pure bound (pure ω)
Exact 1 − Fsq (pure ω, slope 9/20)
Thm 3.2 symp-gap bound (pure ω0)
Exact 1 − Fsq (pure ω0, slope 1/20)
Refuted v1 O(η2) proxy ( 18 ‖K‖2HS)

10−8
10−10

0.5

1.0

1.5

2.0

Symplectic eigenvalue ν

2.5

3.0

10−5

10−4

10−3

10−2

10−1

Perturbation strength η (or ε)

Figure 1: Exact boundary dichotomy and resolution of Version 1 counterexamples.
(a) One-mode thermal local quadratic ratio (1 − Fsq )/∥K∥2HS vs. symplectic eigenvalue ν: exact
2
analytical curve 8(ν 2ν−1/4) (Theorem 3.1(a)) matches the BBP fidelity kernel to machine precision,
strictly exceeds the naive 1/8 Taylor benchmark for all ν > 1/2, and blows up as ν → (1/2)+ .
(b) Both Family-A orientations of the all-rational Pythagorean pure TMSV witness (a = 58 , x = 38 ):
exact 1 − Fsq exhibits linear Θ(η) scaling (refuting Version 1’s O(η 2 ) proxy) and is tightly upperbounded by Theorem 3.4 (pure ω, slope 9/20) and Theorem 3.2 (pure ω0 , slope 1/20).
−1/2

−1/2

∥A0 (A − A0 )A0 ∥op ≤ 1 − ϵ). Set κ := ϵ−1/2 (ηvac + δ) and assume κ < 1. Let ∆Γ := Γ − Γ̃
(22) := B − B̃ = −X T A−1 (A − A )A−1 X .
with blocks ∆(12) := X − X̃ = X − AA−1
0
0
0
0 0
0 X0 and ∆
0
Then:
(a) ηω ≤ κ < 1, Γ ⪰ (1 − κ) diag(A, B0 ), and ∥Γ−1 ∥op ≤ Φ := [(1 − κ) min(ϵc1 , c2 )]−1 .
(b) ∥∆Γ∥2HS = 2∥∆(12) ∥2HS + ∥∆(22) ∥2HS , and in Family A (X = X0 ), ∆(12) = −(A − A0 )A−1
0 X0 ,
−1
(22) = X T A−1 ∆(12) , so ∥∆Γ∥
(12) ∥
∆
≤
C
∥∆
≤
C
∥A
−
A
∥
∥A
X
∥
,
where
C
0 HS
0 op
HS
HS
∆
∆
∆ :=
0 0
0
q
2
2 + ∥X0T A−1
0 ∥op .

(c) Writing SB := B0 −X T A−1 X ≻ 0 for the Schur complement of Γ, the exact trace Tr(Γ−1 (Γ̃−Γ))
satisfies


−1 T −1 (12)
−1 (22)
Tr Γ−1 (Γ̃ − Γ) = 2 Tr SB
X A ∆
− Tr SB
∆
.
(12)
In Family A (X = X0 ), this simplifies identically to the manifestly quadratic-in-X0 identity


−1 T
−1
Tr Γ−1 (Γ̃ − Γ) = Tr SB
X0 A−1
(A − A0 )A−1
0 − 2A
0 X0 .

(13)

−1/2

Proof. Parts (a)–(b) follow by Cauchy–Schwarz (2aT (A−1/2 XB0 )b ≥ −ηω (∥a∥22 + ∥b∥22 ))
and submultiplicativity ∥U V W ∥HS ≤ ∥U ∥op ∥V ∥HS ∥W ∥op , matching Version 1’s valid algebraic
core (formally verified in Lean 4 coercivity_quadratic_lower, coercivity_inverse_upper,
familyA_error_identities,
familyA_hs_reduction). For (c), block inversion of Γ =
!
A X
gives
X T B0
!

−1

Γ

=

−1 T −1
−1
A−1 + A−1 XSB
X A
−A−1 XSB
,
−1 T −1
−1
−SB X A
SB

Γ̃ − Γ =

0
−(∆(12) )T

!

−∆(12)
.
−∆(22)

−1
−1 T −1 (12)
Multiplying and taking the trace yields Tr(A−1 XSB
(∆(12) )T ) + Tr(SB
X A ∆ ) −
−1 (22)
−1 T −1 (12)
−1 (22)
Tr(SB ∆ ) = 2 Tr(SB X A ∆ ) − Tr(SB ∆ ), proving (12). Setting X = X0 ,

10


(22) = −X T A−1 (A − A )A−1 X combines the two traces into (13)
∆(12) = −(A − A0 )A−1
0
0
0 0
0 X0 , and ∆
0
(Lean 4 pure_reattach_trace_identity).

Combining Lemma 4.1 with Theorems 3.2 and 3.4 immediately yields the repaired mixed-state
and pure-state clustering–recovery bridges.
Theorem 4.2 (Repaired Mixed-State Bipartite Clustering–Recovery Bridge (Family A & Family B)). Under the hypotheses of Lemma 4.1, assume Γ̃ is admissible (guaranteed unconditionally
when A ⪰ A0 by Theorem 2.4(b)) and that ν0 := min(νmin (Γ), νmin (Γ̃)) > 12 . Then, with explicit
coercivity bound Φ := [(1 − κ) min(ϵc1 , c2 )]−1 and Φ̃ := ∥Γ̃−1 ∥op :
1 − Fsq (ω, ω̃) ≤

ν02
8


ν02 − 14

 Φ Φ̃ ∥∆Γ∥2HS ,

(14)

where for A ⪰ A0 one has Γ̃ ⪰ Γ0 so Φ̃ ≤ [(1 − ηvac ) min(c1 , c2 )]−1 explicitly. In Family A
(X = X0 , δ = 0), this specializes to the explicit quadratic-clustering collar suppression bound
1 − Fsq (ω, ω̃) ≤
≤

ν02
8


ν02 − 14

2
2
 Φ Φ̃ C∆
∥A − A0 ∥2HS ∥A−1
0 X0 ∥op

2 Φ Φ̃ ∥B ∥
ν02 C∆
0 op


8 ν02 − 41 c1

(15)

2
∥A − A0 ∥2HS ηvac
.

Proof. By submultiplicativity of the Hilbert–Schmidt norm,
∥Γ−1/2 ∆Γ Γ̃−1/2 ∥2HS ≤ ∥Γ−1 ∥op ∥Γ̃−1 ∥op ∥∆Γ∥2HS ≤ ΦΦ̃∥∆Γ∥2HS .
Applying Theorem 3.2 yields (14). When A ⪰ A0 , Theorem 2.4(b) gives Γ̃ ⪰ Γ0 ⪰
(1 − ηvac ) diag(A0 , B0 ), bounding Φ̃ explicitly. In Family A, Lemma 4.1(b) and ∥A−1
0 X0 ∥op ≤
−1/2
1/2
−1
1/2
∥A0 ∥op ηvac ∥B0 ∥op ≤ (c1 ∥B0 ∥op ) ηvac yield (15).
Theorem 4.3 (Unconditional Pure-State Bipartite Clustering–Recovery Bridge (Zero Symplectic
Gap)). Under the hypotheses of Lemma 4.1, assume ω is pure (det(2Γ) = 1, νmin (Γ) = 12 ),
Γ̃ + 2i Ω ⪰ 0, and X = X0 (Family A). Then, with zero symplectic-purity gap required and zero
smallness hypothesis on ∥K∥op :
1 − Fsq (ω, ω̃) ≤

1 −1
∥A − A0 ∥op A−1
∥X0 ∥2HS ,
S
A−1 − 2A−1
0
op
op
4 B op 0

(16)

−1
2 . Thus the recovery
where ∥SB
∥op ≤ ∥Γ−1 ∥op ≤ Φ and ∥X0 ∥2HS ≤ 2 min(n1 , n2 )∥A0 ∥op ∥B0 ∥op ηvac
2
infidelity decays quadratically in vacuum clustering O(ηvac ) (and linearly in ∥A − A0 ∥op ) even at
exact T = 0 pure vacua.

Proof. Apply Theorem 3.4 to the pure state ω and ω̃ and insert the exact trace identity (13),
rewritten cyclically as


−1 T
−1
−1
Tr Γ−1 (Γ̃ − Γ) = Tr (X0 SB
X0 ) (A−1
.
0 − 2A )(A − A0 )A0
−1 T
Because P := X0 SB
X0 ⪰ 0 is positive semidefinite, its trace norm equals Tr(P ) =
−1 T
−1
Tr(SB X0 X0 ) ≤ ∥SB ∥op ∥X0 ∥2HS . By von Neumann’s trace inequality | Tr(P M )| ≤ ∥M ∥op Tr(P )
and submultiplicativity of ∥ · ∥op ,


−1
−1
−1
2
0 ≤ Tr Γ−1 (Γ̃ − Γ) ≤ ∥A−1
0 − 2A ∥op ∥A − A0 ∥op ∥A0 ∥op ∥SB ∥op ∥X0 ∥HS ,
1/2

−1/2

−1/2

1/2

yielding (16). Finally, X0 = A0 (A0 X0 B0 )B0 has rank at most 2 min(n1 , n2 ), so
2 , and S −1 is the (2, 2) prin∥X0 ∥2HS ≤ 2 min(n1 , n2 )∥X0 ∥2op ≤ 2 min(n1 , n2 )∥A0 ∥op ∥B0 ∥op ηvac
B
−1
cipal block of Γ−1 , giving ∥SB
∥op ≤ ∥Γ−1 ∥op ≤ Φ. On the Pythagorean pure TMSV witness
9
(a = 85 , x = 38 ), (13) recovers the exact leading coefficient 20
η to 100% accuracy.
11


5

Tripartite Collar Geometry, Quantum-to-Classical Mutual Information, and Universal Rotated-Petz Recovery

We now pass to the canonical split-inclusion collar geometry S = SA ⊕ SB ⊕ SC , where A is an
inner region, B is a buffer collar of thickness w, and C is the exterior. For a centered Gaussian
state ρABC , the von Neumann entropy is given in closed form by the Williamson symplectic
spectrum {νk } [17, 15]:
S(ρ) =

N
X

1
1
ln ν +
g(ν) := ν +
2
2


g(νk ),

k=1


1
1
− ν−
ln ν −
,
2
2


(17)

with 0 ln 0 := 0. The quantum conditional mutual information (CMI) is IQ (A : C|B) :=
S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC ) ≥ 0, and the bipartite mutual information is IQ (A : C) :=
S(ρA ) + S(ρC ) − S(ρAC ) = D(ρAC ∥ρA ⊗ ρC ).

5.1

Global Quantum-to-Classical Mutual Information Theorem via Kubo–Mori
Metric
ΓA
T
XAC

For any bipartite Gaussian covariance ΓAC =
−1/2

!

XAC
, define the normalized crossΓC

−1/2

correlation operator RAC := ΓA XAC ΓC
with singular values σ1 , . . . , σr ∈ [0, 1) and ηAC :=
∥RAC ∥op = maxj σj . The corresponding classical Gaussian mutual information is
Icl (A : C) :=

r
1 det ΓA det ΓC
1X
ln(1 − σj2 ).
ln
=−
2
det ΓAC
2 j=1

Theorem 5.1 (Global Quantum-to-Classical Mutual Information Theorem). Let ρAC be any
centered (nA + nC )-mode bosonic Gaussian state with strictly mixed covariance ΓAC having
minimum symplectic eigenvalue νmin := νmin (ΓAC ) > 12 . Then, independently of nA , nC and
without any perturbative assumption on ηAC < 1:




r
2
2
1X
νmin
νmin

−
ln(1 − σj2 )
IQ (A : C) ≤ 2
1 Icl (A : C) = 2
1
2
νmin − 4
νmin − 4
j=1

≤

2
νmin


2
2 νmin
− 41


∥RAC ∥2HS
.
2
1 − ηAC

(18)
ν2

In the high-temperature/classical limit νmin → ∞, the amplification factor ν 2 min
→ 1, recovering
min −1/4
the exact identity IQ (A : C) ∼ Icl (A : C).
Proof. Step 1 (Straight-line convexity). Since ΓAC + iνmin ΩAC ⪰ 0, its principal diagonal blocks
satisfy ΓA +iνmin ΩA ⪰ 0 and ΓC +iνmin ΩC ⪰ 0, so Γ0 := ΓA ⊕ΓC also satisfies νmin (Γ0 ) ≥ νmin . By
!
ΓA
tXAC
convexity of Γ + iνmin Ω ⪰ 0, every convex combination Γ(t) := (1 − t)Γ0 + tΓAC =
T
tXAC
ΓC
1
(t ∈ [0, 1]) has νmin (Γ(t)) ≥ νmin > 2 .
Step 2 (Zero first derivative and Kubo–Mori Taylor integral). Set f (t) := −S(ρ(Γ(t))). Since
1 T
ρ(Γ) = Z −1 e− 2 r̂ G(Γ)r̂ with Gibbs matrix G(Γ) = 2iΩ arccoth(2iΓΩ) = 2i arccoth(2iΩΓ)Ω [13, 10],
we have ∇Γ (−S(Γ)) = − 12 G(Γ) (checked on 1-mode Γ = νI2 : −g ′ (ν) = −2 arccoth(2ν), while
Tr(− 12 G(Γ) dΓ) = − 21 · 2 arccoth(2ν) · 2 dν = −2 arccoth(2ν)!dν). At t = 0, G(Γ0 ) = GA ⊕ GC
0
XAC
is block-diagonal whereas ∆Γ := ΓAC − Γ0 =
is purely off-diagonal, so f ′ (0) =
T
XAC
0
− 12 Tr(G(Γ0 )∆Γ) = 0. Taylor’s theorem with integral remainder therefore gives
IQ (A : C) = f (1) − f (0) =

Z 1
0

′′

(1 − t) f (t) dt =
12

Z 1
0

(1 − t) gKM (Γ(t); ∆Γ) dt,

(19)


2

d
where gKM (Γ; Y ) := − ds
S(Γ + sY ) is the Gaussian Kubo–Mori metric.
2
s=0
Step 3 (Williamson divided-difference bound on gKM ). Work in the Williamson basis of Γ
L
1
−1/2 Y D −1/2 with 2 × 2 blocks
where Γ = D = N
k=1 νk I2 (νk ≥ νmin > 2 ), and write Ỹ := D
+
+
+
Ỹjk . Decomposing each block orthogonally into its Ω1 -commuting part Ỹjk
(Ω1 Ỹjk
= Ỹjk
Ω1 )
−
−
−
and Ω1 -anticommuting part Ỹjk (Ω1 Ỹjk = −Ỹjk Ω1 ), standard Daleckii–Krein differentiation of
G(Γ) = 2iΩ arccoth(2iΓΩ) yields

gKM (Γ; Y ) =

N h
i
1 X
− 2
+ 2
Λ+ (νj , νk )∥Ỹjk
∥HS + Λ− (νj , νk )∥Ỹjk
∥HS ,
2 j,k=1

where the exact divided-difference eigenvalues are (with a = min(νj , νk ) ≥ νmin , b = max(νj , νk )):
2ab (arccoth(2a) − arccoth(2b))
ab
Λ+ (a, b) =
=
b−a
b−a
Λ− (a, b) =

Z b

dt

1
a t2 − 4

,

2ab (arccoth(2a) + arccoth(2b))
a+b
ν2

2

a
). Both satisfy Λ± (a, b) ≤ ν 2 min
:
(with continuous diagonal limit Λ+ (a, a) = a2 −1/4
−1/4
min

a2

1
• For Λ+ (a, b): on t ∈ [a, b], t2 −1/4
≤ a2 −1/4 t12 (Lean 4 kubo_mori_integrand_bound), and
2
νmin
ab R b dt
a2
2 −1/4 .
b−a a t2 = 1 identically, giving Λ+ (a, b) ≤ a2 −1/4 ≤ νmin

u2n
n=0 2n+1 ≤
P∞
a2
x2
b
a
b
2n =
. Thus Λ− (a, b) = a+b
(2a arccoth(2a)) + a+b
(2b arccoth(2b)) ≤ a+b
+
n=0 u
x2 −1/4
a2 −1/4
2
2
νmin
a
b
2 −1/4 (Lean 4 kubo_mori_convex_weight_bound).
a+b b2 −1/4 ≤ νmin

1
• For Λ− (a, b): for any x > 12 , setting u = 2x
∈ (0, 1) yields 2x arccoth(2x) =

P∞

Therefore, for every Γ with νmin (Γ) ≥ νmin > 21 and every symmetric Y ,
gKM (Γ; Y ) ≤

2
νmin

2


2
νmin
− 14

Step 4 (Exact straight-line integration).

 ∥Γ−1/2 Y Γ−1/2 ∥2HS .

−1/2
−1/2
Put M := Γ0 ∆Γ Γ0
=
1/2

(20)
0
T
RAC

!

RAC
. The
0
1/2

non-zero eigenvalues of M are precisely ±σ1 , . . . , ±σr . Since Γ(t) = Γ0 (I + tM )Γ0 ,
Z 1
0

(1 − t)∥Γ(t)

−1/2

∆Γ Γ(t)−1/2 ∥2HS dt =

Each summand integrates in closed form via

r Z 1
X

σj2
σj2
(1 − t)
+
dt.
(1 + tσj )2 (1 − tσj )2
j=1 0
"

#

x2
0 (1 − t) (1+tx)2 dt = x − ln(1 + x) (SymPy Suite 4):

R1

(σj − ln(1 + σj )) + (−σj − ln(1 − σj )) = − ln(1 − σj2 ).
ν2

Multiplying by 2(ν 2 min
from (20) yields the first inequality of (18). Finally, − ln(1 − σj2 ) ≤
−1/4)
σj2
σj2
≤
2
2
1−σj
1−ηAC

min

(Lean 4 classical_cmi_rational_envelope) gives the final display.

Corollary 5.2 (Pure-Vacuum Tripartite Collar Recovery via Universal Rotated-Petz Map). Let
ρABC be any pure tripartite finite-mode Gaussian state (νk (ΓABC ) = 12 ) on SA ⊕ SB ⊕ SC whose
bipartite marginal ρAC across a non-empty collar B is strictly mixed (νmin (ΓAC ) > 12 ). Let

13


[t]

Runiv
B→BC (·) := R β0 (t) PB→BC (·) dt be the Junge–Renner–Sutter–Wilde–Winter universal rotatedPetz recovery channel [9]. Then
R


−IQ (A:C|B)
1 − Fsq ρABC , (idA ⊗ Runiv
≤ IQ (A : C|B)
B→BC )(ρAB ) ≤ 1 − e

= IQ (A : C) ≤

νmin (ΓAC )2
Icl (A : C).
νmin (ΓAC )2 − 14

(21)

Proof. Because ρABC is pure, S(ρABC ) = 0, S(ρAB ) = S(ρC ), S(ρBC ) = S(ρA ), and S(ρB ) =
S(ρAC ), whence IQ (A : C|B) = S(ρA ) + S(ρC ) − S(ρAC ) = IQ (A : C). By the universal recovery
theorem of [9] (valid on general separable Hilbert spaces, including F(CN )), − ln Fsq (ρABC , (idA ⊗
−IQ (A:C|B) ≤ I (A : C|B). Applying Theorem 5.1
Runiv
Q
B→BC )(ρAB )) ≤ IQ (A : C|B), so 1−Fsq ≤ 1−e
to the strictly mixed marginal ρAC completes (21).
Proposition 5.3 (Classical Schur-Complement Markovianity vs. Unconditional Factorization).
Let ΣAC|B := ΓAC − ΓAC,B Γ−1
B ΓB,AC denote the Gaussian conditional covariance on A ⊕ C given
off
B, with off-diagonal block Σoff
AC|B . While ΣAC|B = 0 characterizes classical Gaussian Markov
chains (Icl (A : C|B) = 0), it is logically independent of the unconditional block XAC governing
IQ (A : C) (and hence pure-state IQ (A : C|B)). Specifically, the strictly physical three-mode
covariances Γ(1) = M1 ⊗ I2 and Γ(2) = M2 ⊗ I2 with
2 1 0
2 1 12




M2 = 1 2 1
M1 =  1 2 1  ,
1
0 1 2
2 1 2
√
(νmin (Γ(1) ) ≈ 0.814 > 12 , νmin (Γ(2) ) = 2 − 2 ≈ 0.586 > 12 ) satisfy: (i) for Γ(1) , Σoff
AC|B = 0








(classical Markov) yet XAC = 12 I2 =
̸ 0; (ii) for Γ(2) , XAC = 0 (IQ (A : C) = 0) yet Σoff
AC|B =
1
− 2 I2 ̸= 0 (collider-induced conditional correlation).
−1
Proof. Direct rational evaluation gives M1,02 − M1,01 M1,11
M1,12 = 12 − 1·1
2 = 0 and M2,02 −
−1
1
1
1
M2,01 M2,11 M2,12 = 0 − 2 = − 2 ; positivity of Mk − 2 I3 is certified by strictly positive leading
principal minors (Lean 4 three_mode_markov_vs_collider_dichotomy, SymPy Suite 5).

6

Exact 1D Massive Klein–Gordon Chain: Resolvent Decay,
Thermal Precision Screening, and Massless IR Breakdown

Consider the 1D massive harmonic (Klein–Gordon) periodic ring on ZN (N ≥ 4) with Hamiltonian
H=

−1
−1
1 NX
1 NX
π̂j2 +
Kjl ϕ̂j ϕ̂l ,
2 j=0
2 j,l=0

K := m2 IN + L,

(Lψ)j := 2ψj − ψj−1 − ψj+1 ,

(22)

with mass gap m > 0. The eigenvalues of K are ωk2 = m2 + 4 sin2 (πk/N ) ∈ [m2 , m2 + 4]
(k = 0, . . . , N − 1; Lean 4 kg_dispersion_bracket). In the T = 0 pure ground state (vacuum),
the equal-time covariance blocks are Γϕϕ = 12 K −1/2 and Γππ = 12 K 1/2 (with Γϕπ = 0); at inverse
temperature β > 0 (ρβ ∝ e−βH ), they are
1
(β)
Γϕϕ = K −1/2 coth
2


1 1/2
Γ(β)
coth
ππ = K

β 1/2
K
,
2


2


β 1/2
K
.
2


(23)

Theorem 6.1 (Exact Periodic Ring Resolvent and Non-Asymptotic T = 0 Exponential Clustering).
For any m > 0, define the exact discrete Combes–Thomas decay rate
m
µ(m) := 2 arcsinh
2




s



m2
m2 
= ln1 +
+m 1+
> 0,
2
4
14

cosh µ(m) = 1 +

m2
.
2

(24)


10−3
10−4
10−5
10−6
Tightness line 1 − Fsq = Bound
Family A (δ = 0, n = 1200, max ratio 0.95)
Family B (δ > 0, n = 750, max ratio 0.99)

10−7
10−7

10−6

10−5

10−4

10−3

10−2

Global Symplectic-Gap Bound (Thm 3.2)

(b) Quantum-to-Classical MI: 0 / 600 Violations
2.2

101

2.0
1.8

100

1.6

νmin (ΓAC)

10−2

Exact Quantum Mutual Information IQ(A : C)

Exact BBP Infidelity 1 − Fsq(ω, ω̃ )

(a) Bipartite Reattachment: 0 / 1,950 Violations

10−1

1.4
1.2

10−2

1.0
Tightness line IQ = Bound
Random N ∈ {2, 4, 5} (n = 600, max 0.966)

10−3
10−3

10−2

10−1

100

0.8
0.6

101

νmin
Kubo--Mori Bound νmin
2 − 1/4 Icl (A : C) (Thm 5.1)
2

Figure 2: Large-scale multimode numerical certification (zero violations across 2,550
random draws). (a) Bipartite conditional reattachment for n1 = n2 ∈ {1, 2, 3} across 1,200
Family-A (δ = 0) and 750 Family-B (δ > 0) physical draws: exact BBP infidelity 1 − Fsq (ω, ω̃)
versus Theorem 3.2 (0 violations; max ratios 0.9488 and 0.9878). (b) Multimode Quantum-toClassical Mutual Information Theorem 5.1 across 600 random (nA , nC ) ∈ {(1, 1), (2, 2), (2, 3)}
Gaussian states colored by νmin (ΓAC ): 0 violations, max ratio 0.9661, approaching exact tightness
1.000 as νmin increases.
(a) Writing z := eµ(m) > 1 (so z + z −1 = 2 + m2 ), the exact inverse (K −1 )0,r on ZN for
0 ≤ r ≤ N − 1 is


cosh µ(m) N2 − r
z N −r + z r
e−µ(m) distN (0,r)
2
−1
 ≤

√
(K )0,r =
=
,
−1
N
−µ(m)N
µ(m)N
2
(z − z )(z − 1)
m m +4 1−e
2 sinh(µ(m)) sinh
2

(25)

where distN (0, r) := min(r, N − r).

1/2

(b) Via the exact Balakrishnan Stieltjes integral K −1/2 = π2 0∞ (K + s2 IN )−1 ds and K0,r =
R
− π2 0∞ s2 (K + s2 IN )−1
0,r ds (r ≥ 2), both T = 0 pure-vacuum covariance blocks decay exponentially at rate µ(m): for 2 ≤ r ≤ ⌊N/2⌋,
R

0 < (Γϕϕ )0,r ≤

Cϕ (m, N ) −µ(m)r
e
,
2

|(Γππ )0,r | ≤

Cπ (m, N ) −µ(m)r
e
,
2

4
with explicit r-independent constants Cϕ (m, N ) = π(1−e−µ(m)N
)
√

R ∞ s2 e−2(µ(

R∞
0

√

ds
√
m2 +s2 m2 +s2 +4

(26)
< ∞

m2 +s2 )−µ(m))

4
√
√
and Cπ (m, N ) = π(1−e−µ(m)N
ds < ∞. Consequently, for any pure
) 0
m2 +s2 m2 +s2 +4
tripartition A ∪ B ∪ C = ZN of the T = 0 ring in which the two-sided collar B = ZN \ (A ∪ C)
separates A and C on both sides by distN (A, C) = w + 1 ≥ 2, satisfies the Schmidt mode-count
condition |B| ≥ |A| + |C|, and has strictly mixed marginal νmin (ΓAC ) > 12 (uniformly bounded
away from 12 for fixed |A|, |C| as w ≥ 2 grows), Corollary 5.2 yields explicit O(e−2µ(m)w )
exponential decay of both IQ (A : C|B) = IQ (A : C) and universal rotated-Petz recovery
infidelity. (If |B| < |A| + |C|, Schmidt decomposition of the pure state forces νmin (ΓAC ) = 12
identically; if A ∪ B ∪ C ⊊ ZN , ρABC is mixed and IQ (A : C|B) ̸= IQ (A : C) in general.)

Proof. For (a), let Gr := z N −r + z r . Since z + z −1 = 2 + m2 , the geometric modes z r and z N −r
both satisfy the discrete Helmholtz recurrence (2 + m2 )g(r + 1) − g(r) − g(r + 2) = 0 for every
0 ≤ r ≤ N −2 (Lean 4 kg_helmholtz_recurrence_pos). At r = 0, periodicity G−1 = GN −1 = G1
gives (2+m2 )G0 −2G1 = (z−z −1 )(z N −1) (Lean 4 kg_ring_source_normalization),
proving (25)
√
−1
−1
N
−r
r
2
by uniqueness of K . Since 2 sinh µ = z − z
= m m + 4 and (z
+ z )/(z N − 1) ≤
15


−1/2 =
2zR−r /(1 − z −N ) for r ≤ N/2, the upper bound follows. For (b), the spectral identity
√ λ
2 ∞
2
−1
2
2
2
2
ds (λ > 0) holds on the finite spectrum {ωk } ⊂ [m , m + 4]. Since µ( m + s2 ) ≥
π 0 (λ + s )
µ(m) for all
s ≥ 0, pulling out e−µ(m)r gives the convergent integral Cϕ (m, N ) immediately. For
2 R∞
1/2
K
= π 0 (I − s2 (K + s2 I)−1 ) ds at r ≥ 2, the identity matrix drops out, and for large s,
√
√
R
2 + s2 ) ∼ 2 ln s, so e−µ( m2 +s2 )r ∼ s−2r ensures absolute convergence of ∞ s2 ·s−2r s−2 ds =
µ(
m
0
R ∞ −2r
ds < ∞ for every r ≥ 2. Verified over Q at z = 2 (m2 = 12 , N = 6) in SymPy Suite 5 and
0 s
in Lean 4 (kg_decay_root_identity, kg_ring_resolvent_strict_decay).

At finite temperature β > 0, a striking acceleration occurs: the precision matrices (which
govern the Schur-complement conditional covariance ΣAC|B = ((Γ−1 )AC )−1 ) decay strictly faster
than the unconditional two-point function at rate µ(m)!
Theorem 6.2 (Thermal Precision-Matrix Mittag–Leffler Screening). For the thermal Klein–
Gordon Gibbs state (23) on ZN at any inverse temperature β > 0 and any mass m ≥ 0 (including
m = 0 on the zero-mode-orthogonal subspace, or any m > 0 on all of ZN ), define the fermionic
Matsubara frequencies Ωn := (2n+1)π
(n ≥ 0). Then for every off-diagonal pair with distN (i, j) ≥ 2:
β
∞ 

8 X
(K + Ω2n IN )−1 .
ij
ij
ij
β n=0
(27)
p
2 + Ω2 ≥
Every summand
is
an
exact
1D
Klein–Gordon
resolvent
with
effective
mass
m
:=
m
n
n
p
m0 := m2 + π 2 /β 2 . Consequently, the precision matrix off-diagonal entries decay exponentially
at the strictly accelerated screening rate


(β)

(Γϕϕ )−1


=−

∞


8 X
Ω2n (K + Ω2n IN )−1 ,
ij
β n=0

s

µprec (m, β) := µ m2 +

π2
β2


−1
(Γ(β)
ππ )


 = 2 arcsinh


=+

m2 + π 2 /β 2
2

p

!

(28)

> µ(m),

which survives even at m = 0 for every β < ∞ (µprec (0, β) = 2 arcsinh(π/(2β)) > 0) and diverges
as β → 0+ , recovering exact classical Markovianity (Σoff
AC|B → 0) in the high-temperature limit.
∞
1
4ω
Proof. By the classical Mittag–Leffler partial-fraction expansion tanh( βω
n=0 ω 2 +Ω2n
2 ) = β
√
(uniformly convergent on the finite spectrum {ωk } ⊂ [m, m2 + 4]), the inverse covariances
(β)
(β)
(Γππ )−1 = 2K −1/2 tanh( β2 K 1/2 ) and (Γϕϕ )−1 = 2K 1/2 tanh( β2 K 1/2 ) admit the exact spectral
series
∞
∞
8 X
8 X
(β) −1
−1
2
−1
(Γ(β)
)
=
(K
+
Ω
I
)
,
(Γ
)
=
K(K + Ω2n IN )−1 .
ππ
n N
ϕϕ
β n=0
β n=0

P

By the exact algebraic identity K(K + Ω2n IN )−1 = IN − Ω2n (K + Ω2n IN )−1 (Lean 4
kg_mittag_leffler_partial_fraction), the identity matrix drops out for all distN (i, j) ≥ 2
(where Kij = 0), yielding (27). Since mn ≥ m0 > m, each resolvent satisfies (25) with
ratepµ(mn ) ≥ µ(m0 ) = µprec (m, β) > µ(m),
r ≥ 2 the summand in (27) carries
p and for
2 ·(m
2 + 4)−1 e−µ(mn )r ∼ Ω−2r is absolutely summable
(mn m2n + 4)−1 ∼ Ω−2
from
(25),
so
Ω
m
n
n
n
n
n
over n ≥ 0 (even for r ≥ 1). Strict acceleration and massless survival are verified in Lean 4
(kg_thermal_screening_strict_acceleration, kg_massless_thermal_screening_survives)
and SymPy Suite 5.
Proposition 6.3 (Sharp Degeneracy Boundaries: Massless IR Divergence and Symplectic
Blow-Up). Both standing hypotheses of our finite-mode bridges are mathematically sharp:
(a) Massless IR Divergence (m → 0+ at T = 0): On ZN , the k = 0 zero mode has ω0 = m,
1
+ and µ(m) = m − m3 + O(m5 ) →
so (Γϕϕ )k=0 = 2m
→ ∞ while λmin (Γππ ) = m
2 → 0
24
0+ , destroying both uniform coercivity c1 , c2 and exponential collar suppression (Lean 4
kg_massless_ir_blowup).
16


+

ν2

0
(b) Symplectic-Squeezing Blow-Up (νmin → 21 ): Both the Bures quadratic prefactor 8(ν 2 −1/4)

ν2

0

0
(Theorem 3.2) and the Kubo–Mori factor ν 2 −1/4
(Theorem 5.1) diverge as Θ((ν0 − 12 )−1 ) as

+

0

ν0 → 12 (Lean 4 buresQuadFactor_unbounded_near_half), necessitating the transition to
the pure-state linear bound (Theorem 3.4).

7

Formal Verification Architecture and Numerical Benchmarks

7.1

Standalone Lean 4.36.0 and AST-Audited Zero-Float Python Suite

All algebraic, structural, counterexample, and spectral theorems above are machine-checked in two
independent verification tiers in the public MIT repository https://github.com/lluiseriksson/
gaussian-vacuum-clustering-recovery-v2 (release v1.0.1):
1. Standalone Zero-Mathlib Lean 4.36.0 (lean/): Four modules (OrdFieldCore.lean,
GaussianReattachmentCore.lean, FidelityDichotomyCore.lean, KleinGordonChainCore.
lean) abstract over an arbitrary linearly ordered field OrdField F, constructively instantiated
by the quotient rational field QField. Compilation under -DwarningAsError=true builds
all 16 Lake jobs with zero errors, zero warnings, zero sorry, and zero native_decide;
lean/AuditAxioms.lean confirms that all 43 audited headline declarations depend strictly
on Lean 4 core axioms [propext,Classical.choice,Quot.sound].
2. AST-Audited Zero-Float Exact Python/SymPy (src/, tests/): src/ast_zero_
float_audit.py parses every Python file in src/ and tests/ and enforces zero float/complex
literals, zero float() casts, and zero floating-point library imports. src/exact_verify.py
verifies all five exact rational/symbolic suites (general non-commuting matrix Schur invariance
71
and Loewner factorization, EPR-steering determinant − 160000
, exact Marian–Marian limit
9
1
and Pythagorean TMSV slopes 20 and 20 , exact Bures and Kubo–Mori integrals, and exact
N = 6 ring resolvent over Q at z = 2, m2 = 12 ), passing 6/6 tests under pytest -W error.
Table 2 maps every manuscript theorem to its Lean 4 declarations and Python verification
suite.

7.2

Deterministic Numerical Benchmarks and Klein–Gordon Chain Results

The deterministic numerical script scripts/run_gaussian_benchmarks.py (output in
data/gaussian_benchmarks.json) implements the BBP fidelity kernel in pure NumPy/SciPy
and certifies all five exact closed-form anchors (single-mode squeezed vacuum, correlated two-mode
TMSV, Marian–Marian thermal, product multiplicativity, and symplectic invariance) to maximum
error 1.11 × 10−16 . Across 1,200 random Family-A (δ = 0) and 750 random Family-B (δ > 0)
multimode bipartite draws (n1 = n2 ∈ {1, 2, 3}), Theorem 3.2 holds with 0 / 1,950 violations
(max ratios 0.9488 and 0.9878; Figure 2(a)). Across 600 random (nA , nC ) ∈ {(1, 1), (2, 2), (2, 3)}
states, Theorem 5.1 holds with 0 / 600 violations (max ratio 0.9661; Figure 2(b)).
Table 3 and Figure 3 report the 1D Klein–Gordon ring benchmark (N = 40, m = 1.0,
A = {0, 1}, C = {2 + w, 3 + w}). For the T = 0 pure vacuum, we take the full pure tripartition
A ∪ Bfull ∪ C = Z40 with two-sided collar Bfull := Z40 \ (A ∪ C) (|Bfull | = 36 ≥ 4 = |A| + |C|,
thinner side w ∈ {1, . . . , 8} and opposite side 36 − w ≥ 28 ≫ w): here ρABfull C is strictly pure so
T =0 (A : C|B
T =0
−13 ), both decay at the exact
IQ
full ) = IQ (A : C) holds to numerical precision (< 4×10
T =0 (A : C|B
rate 2µ(1) = 1.9248, and Corollary 5.2 / Theorem 5.1’s upper bound tracks IQ
full ) within
a factor of 3.5×–5.9× for all w ≥ 2 (where νmin (ΓAC ) ≥ 0.5047; at w = 1, νmin (ΓAC ) = 0.500001
illustrates the sharp pure-boundary sensitivity of Proposition 6.3(b)). For the finite-temperature
Gibbs state (β = 2.0), we evaluate the contiguous one-sided collar B = {2, . . . , 1 + w} ⊂ Z40 ,
β=2
where IQ
(A : C|B) and ηcond accelerate dramatically to the exact Mittag–Leffler Matsubara
17


Table 2: Theorem-to-Lean 4.36.0 and Zero-Float Exact Python Cross-Reference (43 audited Lean
declarations).
Manuscript
Result

Lean 4.36.0 Audited Declarations
(GaussRec.*)

Zero-Float Exact Python

Ordered field &
Coarsening (v1
Rem. 6.9)

am_gm_two, cauchy_schwarz_2d, inv_antitone,
inv_strict_antitone, ofNat_pos,
one_minus_kappa_coarsening,
QField.instOrdFieldQField
reattach_fixes_marginal,
reattach_fixes_reference,
reattach_preserves_schur, reattach_uniqueness,
trivial_map_breaks_schur_without_invariance
reattach_loewner_dominance, sympUncPoly,
epr_steering_admissibility_violation_witness
marian_marian_thermal_ratio_gt_eighth,
lemma51_refutation_at_pure_boundary,
buresQuadFactor_unbounded_near_half,
pythagorean_tmsv_exact_witness
buresQuadFactor_antitone,
bures_superoperator_gap_bound,
bures_squeezing_better_conditioned,
bures_line_integral_perturbative,
pure_state_linear_bound_exact_1mode
coercivity_quadratic_lower,
coercivity_inverse_upper,
familyA_error_identities, familyA_hs_reduction,
pure_reattach_trace_identity
kuboMoriFactor_antitone,
kubo_mori_integrand_bound,
kubo_mori_convex_weight_bound,
classical_cmi_rational_envelope,
three_mode_markov_vs_collider_dichotomy
kg_dispersion_bracket, kg_decay_root_identity,
kg_helmholtz_recurrence_pos,
kg_ring_source_normalization,
kg_ring_resolvent_strict_decay,
kg_thermal_screening_strict_acceleration,
kg_massless_thermal_screening_survives,
kg_mittag_leffler_partial_fraction,
kg_massless_ir_blowup

AST audit (ast_zero_float_audit.py)

Theorem 2.3
(Uniqueness)

Theorem 2.4
(Admissibility)
Theorem 3.1
(Refutation)

Theorems 3.2–3.4
(Fidelity)

Lemma 4.1 &
Thms. 4.2–4.3

Theorem 5.1 &
Prop. 5.3

Theorems 6.1–6.2
& Prop. 6.3

18

Suite 1 (matrix Schur + symbolic
uniqueness)

Suite 1 (Loewner) & Suite 2
71
(det = − 160000
)
Suite 3 (Marian–Marian limit + TMSV
9
1
slopes 20
, 20
)

Suite 4 (exact Bures integral + Pauli
MΓ )

Suite 3 (exact trace identity)

Suite 4 (Kubo–Mori integral) & Suite 5
(3-mode M1 , M2 )

Suite 5 (exact N = 6 ring resolvent at
z = 2, m2 = 12 + Mittag–Leffler)


precision-screening rate 2µprec (1, 2) = 3.3271 (ratio ηcond (w = 5)/ηcond (w = 6) = 5.2785 vs.
theoretical eµprec (1,2) = 5.2779, matching to 0.01%!). Finally, lowering m from 2.0 to 0.01 at
T = 0 (N = 30, w = 4; Figure 3(b)) causes IQ (A : C|B) to grow by six orders of magnitude
(3.86×10−8 → 3.91×10−2 ), ηAC → 0.7942, and the zero-mode variance (2m)−1 → 50.0, confirming
the sharp massless IR boundary.
Table 3: 1D Massive Klein–Gordon Ring (N = 40, m = 1.0, |A| = |C| = 2) collar sweep: T = 0
T =0 (A : C|B
T =0
full pure tripartition Bfull = Z40 \ (A ∪ C) (µ(1) = 0.9624, where IQ
full ) = IQ (A : C)
identically) vs. thermal β = 2.0 contiguous collar B = {2, . . . , 1 + w} (µprec (1, 2) = 1.6635).
β=2
β=2
T =0
=0
w IQ
(A : C|Bfull ) Cor. 5.2 Bnd νmin (ΓTAC
) IQ
(A : C|B) Icl
(A : C|B)

1.585 × 10−2
1.595 × 10−3
1.938 × 10−4
2.418 × 10−5
3.073 × 10−6
3.965 × 10−7
5.179 × 10−8
6.836 × 10−9

1
2
3
4
5
6
7
8

7.218 × 10+2
9.402 × 10−3
8.448 × 10−4
9.509 × 10−5
1.150 × 10−5
1.442 × 10−6
1.848 × 10−7
2.407 × 10−8

2.593 × 10−3
6.244 × 10−5
1.734 × 10−6
5.423 × 10−8
1.771 × 10−9
5.911 × 10−11
1.991 × 10−12
7.017 × 10−14

0.500001
0.504711
0.505814
0.506098
0.506186
0.506215
0.506225
0.506229

102

2.953 × 10−2
5.227 × 10−3
9.781 × 10−4
1.849 × 10−4
3.501 × 10−5
6.632 × 10−6
1.257 × 10−6
2.381 × 10−7

(b) Massless IR Breakdown (N = 30, T = 0)

10−2
100

10−4
10−6

Magnitude

Information / recovery bound (nats)

(a) 1D Klein--Gordon Ring (N = 40, m = 1)

7.495 × 10−4
2.474 × 10−5
8.749 × 10−7
3.131 × 10−8
1.123 × 10−9
4.032 × 10−11
1.447 × 10−12
5.196 × 10−14

β=2
ηcond

10−8
10−10

T = 0: Cor 5.2 / Thm 5.1 bound (w ≥ 2, νmin ≥ 0.5047)
T = 0 pure partition: IQ(A : C|Bfull) = IQ(A : C)
β = 2: IQ(A : C|B) (Matsubara 2μprec = 3.33)
β = 2: Classical Schur Icl(A : C|B)

10−12
10−14

1

2

3

4

5

6

10−2
10−4
10−6

7

Collar thickness w = |B| (lattice sites)

8

IQ(A : C|B) (w = 4, T = 0)
Cross-correlation ηAC → 1
Zero-mode variance (2m)−1 → ∞

100

10−1

Mass gap m (decreasing toward m → 0 + )

10−2

Figure 3: 1D Klein–Gordon chain collar decay, thermal Matsubara screening, and
massless IR breakdown. (a) Collar sweep on the N = 40, m = 1 ring: for the T = 0 pure
tripartition A ∪ Bfull ∪ C = Z40 (|Bfull | = 36 ≥ 4), IQ (A : C|Bfull ) = IQ (A : C) and Corollary 5.2 /
Theorem 5.1’s upper bound (w ≥ 2) decay at exact rate 2µ(1) = 1.925, while at finite temperature
β = 2.0 (contiguous collar B = {2, . . . , 1 + w}) conditional decay accelerates to the exact Mittag–
Leffler precision-screening rate 2µprec (1, 2) = 3.327 (Theorem 6.2). (b) Massless IR breakdown
(N = 30, T = 0, w = 4): as m → 0+ , IQ (A : C|B) grows six orders of magnitude, ηAC → 1, and
zero-mode variance (2m)−1 → ∞ (Proposition 6.3(a)).

8

Scope, Formalization Boundary, and Reproducibility

Honest Scope and Continuum Type III AQFT Boundary. Every theorem proved in
Sections 2–6 applies strictly to finite-mode centered bosonic Gaussian states on F(CN ). We
explicitly distinguish proved results from open continuum/interacting problems in Table 4. In
particular, Version 1’s Conjecture 9.1 erroneously invoked an ω0 -preserving conditional expectation
onto a canonical Type III split factor; by Takesaki’s theorem [16], a faithful normal state-preserving
conditional expectation onto a subalgebra N ⊂ M exists if and only if N is globally invariant under
19


the modular automorphism group σtω0 , which generically fails for local Type III1 QFT algebras.
The mathematically well-posed Type III programme instead uses the Doplicher–Longo split
′
¯
isomorphism M(O1 ) ∨ M(O2 )′ ≃ M(O1 )⊗M(O
2 ) [2] together with Accardi–Cecchini generalized
conditional expectations (rotated Petz recovery in Haagerup Lp spaces [9]).
Table 4: Strict Scope and Formalization Boundary Map.
Domain / Claim

Status

Exact Basis / Limitation

Finite-mode algebraic,
witness & spectral
identities (43 results)
Global Bures quadratic,
pure-state linear, &
Kubo–Mori MI bounds

Machine-checked
(Lean 4.36.0 +
SymPy)
Proved
analytically +
2,550 numerical
tests
Proved via [9]

Standalone zero-Mathlib Lean 4 over OrdField/QField;
zero sorry, zero native_decide, AST zero-float verified

Universal rotated-Petz
recovery (Corollary 5.2)
Interacting /
non-Gaussian lattice
systems
Continuum Type III1
AQFT split inclusions

Out of scope
Open /
conjectural

Finite-mode bosonic CCR F(CN ); Bures/Kubo–Mori
calculus relies on standard Williamson/Daleckii–Krein
formulas [14, 13]
Uses [9] on separable Hilbert spaces; explicit Gaussianity
of Runiv
B→BC for general mixed states remains open [10]
Addressed separately via non-Gaussian CMI/Petz
methods in [3, 5]
No ω0 -preserving conditional expectation (Takesaki [16]);
requires modular nuclearity & Haagerup Lp recovery

Exact Reproducibility Commands. From the root of the public MIT repository (https:
//github.com/lluiseriksson/gaussian-vacuum-clustering-recovery-v2, tag v1.0.1):
lake build
lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python3 src/ast_zero_float_audit.py
python3 src/exact_verify.py
pytest -W error -v
python3 scripts/run_gaussian_benchmarks.py
python3 scripts/generate_figures.py

References
[1] Leonardo Banchi, Samuel L. Braunstein, and Stefano Pirandola. Quantum fidelity for arbitrary
Gaussian states. Physical Review Letters, 115(26):260501, 2015.
[2] Sergio Doplicher and Roberto Longo. Standard and split inclusions of von Neumann algebras.
Inventiones Mathematicae, 75(3):493–536, 1984.
[3] Lluis Eriksson. Beyond Gaussianity: Extending the clustering–recovery bridge, 2025.
AIRR.SCIENCE Record ARR-2025-6NR077ZRZ19NJ8RG, https://airr.science/papers/
ARR-2025-6NR077ZRZ19NJ8RG/.
[4] Lluis Eriksson. Clustering, recovery, and locality in algebraic quantum field theory: Quantitative bounds via split inclusions and modular theory, 2025. AIRR.SCIENCE Record ARR-20257GXFT1VQV98JNA6Q, https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/.
[5] Lluis Eriksson.
Operational signatures of criticality from Petz recovery: Exact collar-length calculus, direction asymmetry, and fixed-target TFIM scaling,
2026. AIRR.SCIENCE Record ARR-2026-2VT5B14BC88EG9TD, https://airr.science/
papers/ARR-2026-2VT5B14BC88EG9TD/.
20


[6] Lluis Eriksson. Quantitative recovery bounds from vacuum clustering in finite-mode Gaussian
states (version 1), 2026. AIRR.SCIENCE Record ARR-2026-0QAD31QJAM84YR08 (v1),
https://airr.science/papers/ARR-2026-0QAD31QJAM84YR08/.
[7] Omar Fawzi and Renato Renner. Quantum conditional mutual information and approximate
Markov chains. Communications in Mathematical Physics, 340(2):575–611, 2015.
[8] Yang Gao and Hwang Lee. Bounds on quantum multiple-parameter estimation with Gaussian
state. The European Physical Journal D, 68:347, 2014.
[9] Marius Junge, Renato Renner, David Sutter, Mark M. Wilde, and Andreas Winter. Universal
recovery maps and approximate sufficiency of quantum relative entropy. Annales Henri
Poincaré, 19(10):2955–2978, 2018.
[10] Ludovico Lami, Siddhartha Das, and Mark M. Wilde. Approximate reversal of quantum
Gaussian dynamics. Journal of Physics A: Mathematical and Theoretical, 51(12):125301,
2018.
[11] Paulina Marian and Tudor A. Marian. Uhlmann fidelity between two-mode Gaussian states.
Physical Review A, 86(2):022340, 2012.
[12] Dénes Petz. Sufficient subalgebras and the relative entropy of states of a von Neumann
algebra. Communications in Mathematical Physics, 105(1):123–131, 1986.
[13] Stefano Pirandola, Riccardo Laurenza, Carlo Ottaviani, and Leonardo Banchi. Fundamental
limits of repeaterless quantum communications. Nature Communications, 8:15043, 2017.
[14] Dominik Šafránek. Estimation of Gaussian quantum states. Journal of Physics A: Mathematical and Theoretical, 52(3):035304, 2019.
[15] Alessio Serafini. Quantum Continuous Variables: A Primer of Theoretical Methods. CRC
Press, 2017.
[16] Masamichi Takesaki. Conditional expectations in von Neumann algebras. Journal of Functional Analysis, 9(3):306–321, 1972.
[17] Christian Weedbrook, Stefano Pirandola, Raúl García-Patrón, Nicolas J. Cerf, Timothy C.
Ralph, Jeffrey H. Shapiro, and Seth Lloyd. Gaussian quantum information. Reviews of
Modern Physics, 84(2):621–669, 2012.

21
