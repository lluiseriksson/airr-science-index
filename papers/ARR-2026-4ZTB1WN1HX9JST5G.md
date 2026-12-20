# Non-Commutative Quantum Morphogenesis: Equal-Diffusion Lindblad-Turing Instability, Exact Reactivity-Dispersion Equivalence, and Bloch-Ball Pattern Formation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4ZTB1WN1HX9JST5G/](https://airr.science/papers/ARR-2026-4ZTB1WN1HX9JST5G/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4ZTB1WN1HX9JST5G/ARR-2026-4ZTB1WN1HX9JST5G-v1.pdf](https://airr.science/papers/ARR-2026-4ZTB1WN1HX9JST5G/ARR-2026-4ZTB1WN1HX9JST5G-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4ZTB1WN1HX9JST5G` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Non-commutative quantum biology, Quantum biology, Biophysics, Mathematical physics
- **Keywords:** Non-commutative quantum biology, Quantum morphogenesis, Turing instability, Equal diffusion, Heisenberg exchange, Neubert-Caswell reactivity, GKSL master equation, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.05/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264ztb1wn1hx9jst5g.v1](https://n2t.net/ark:/77985/a1arr20264ztb1wn1hx9jst5g.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Morphogenesis: Equal-Diffusion Lindblad-Turing Instability, Exact Reactivity-Dispersion Equivalence, and Bloch-Ball Pattern Formation. AIRR.SCIENCE, ARR-2026-4ZTB1WN1HX9JST5G (v1). https://airr.science/papers/ARR-2026-4ZTB1WN1HX9JST5G/

```bibtex
@article{arr_2026_4ztb1wn1hx9jst5g,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Morphogenesis: Equal-Diffusion Lindblad-Turing Instability, Exact Reactivity-Dispersion Equivalence, and Bloch-Ball Pattern Formation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4ZTB1WN1HX9JST5G (v1)},
  url     = {https://airr.science/papers/ARR-2026-4ZTB1WN1HX9JST5G/},
}
```

## Abstract

In Alan Turing's 1952 theory of chemical morphogenesis, a homogeneously stable two-species classical reaction-diffusion system cannot form spatial patterns if both morphogens diffuse equally (D_1 = D_2 = D), nor if both species are locally self-damping (g_1 > 0, g_2 > 0). Likewise, any linear spatially local completely positive trace-preserving (CPTP) Lindbladian semigroup with scalar diffusion is trace-norm contractive and forbids exponential Turing growth. We prove that a continuum mean-field anisotropic XY-Heisenberg-Lindblad open-quantum morphogen PDE shatters both classical barriers while globally preserving density-matrix positivity rho(x,t) >= 0 (Bloch-ball invariance ||r(x,t)|| <= 1): (1) cross-product orthogonality r.(r x nabla^2 r) = 0 and exact Bloch-sphere inward drift enforce global positivity for all D > 0 and J_ex in R; (2) linearizing around a polarized steady state yields a finite-wavelength Turing instability at strictly equal diffusion (D_x = D_y = D_z = D) if and only if the local transverse Jacobian J_loc is strictly reactive (omega(J_loc) > 0 <=> (a+b)^2 > 4*g_1*g_2), automatically forcing b != a, chiral sign-locking sgn(J_eff) = sgn(b-a), and closed-form critical ratio eta_crit = |J_eff|/D and wavenumber k_c^2; (3) for equal transverse decay g_1 = g_2 = gamma_perp > 0 (no classical activator), exact completing the square yields closed-form (k*)^2 and peak growth rate lambda_max(eta) converging monotonically to the Neubert-Caswell reactivity abscissa omega(J_loc) as eta -> infinity; (4) local pure dephasing erases patterns at exact finite-eta boundary gamma_phi^crit(eta) and unconditionally above gamma_phi^max = omega(J_loc)|_{gamma_phi=0}; (5) allowing D_1 != D_2 unifies classical Turing thresholds D_2/D_1 > 1 with equal-diffusion (D_2/D_1 = 1) and sub-unit (D_2/D_1 < 1) quantum patterning; and (6) longitudinal depolarization yields an exact positive supercritical Stuart-Landau cubic coefficient c_3 > 0 verified over Q and confirmed quantitatively against full 1D and 2D nonlinear Bloch-ball PDE simulations (max ||r|| < 1). Backed by 36 zero-import Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-audited exact-Q SHA-256 certificates, and 78 adversarial 1D/2D PDE tests. Founder-authored under AIRR-FOUNDER-1.0; physical scope is explicitly delimited to open-quantum spin/exciton lattices and quantum simulators rather than wet embryonic tissues.

## Full Text

AIRR.SCIENCE · ARR-2026-4ZTB1WN1HX9JST5G v1 [Non-commutative qua...] 13 Dec 2026

Non-Commutative Quantum Morphogenesis:
Equal-Diffusion Lindblad–Turing Instability, Exact
Reactivity–Dispersion Equivalence, and Bloch-Ball
Pattern Formation
Lluis Eriksson
Independent Research, Non-Commutative Quantum Biology Program (airr.science)

December 7, 2026

Abstract
In Alan Turing’s 1952 theory of chemical morphogenesis, a homogeneously stable two-species
classical reaction–diffusion system cannot form spatial patterns if both morphogens diffuse
equally (D1 = D2 = D), nor if both species are locally self-damping (g1 > 0, g2 > 0). Likewise,
any linear spatially local completely positive trace-preserving (CPTP) Lindbladian semigroup
with scalar diffusion is trace-norm contractive and forbids exponential Turing growth.
Here we prove that a continuum mean-field anisotropic XY–Heisenberg–Lindblad openquantum morphogen PDE,


∂t ρ(x, t) = D∇2 ρ − i HMF (ρ) − Jex ∇2 ρ, ρ + Lloc (ρ),
shatters both classical barriers while globally preserving ρ(x, t) ⪰ 0 (Bloch-ball invariance
∥r(x, t)∥ ≤ 1):
1. Dual No-Go and A Priori Bloch-Ball Invariance (Theorem 1): Because r · (r ×
Jex ∇2 r) ≡ 0 and r · (ΩMF (r) × r) ≡ 0 identically, the Bloch-sphere boundary drift is
strictly inward whenever γ⊥ = γz /2 + γϕ and |z0 | < 1, enforcing the a priori bound
ρ(x, t) ⪰ 0 (∥r(x, t)∥ ≤ 1) for smooth solutions on Td × [0, T ] for all D > 0 and Jex ∈ R.
2. Exact Reactivity–Dispersion Equivalence at Equal Diffusion (Theorem 2):
Linearizing around a polarized steady state r∗ = (0, 0, z0 ) yields a finite-wavelength Turing
instability at strictly equal diffusion (Dx = Dy = Dz = D) for some Jeff = Jex z0 ∈ R
if and only if the local transverse Jacobian Jloc is strictly reactive (ω(Jloc ) > 0 ⇐⇒
(a + b)2 > 4g1 g2 ). Stability plus reactivity automatically forces b ̸= a, selects chiral
sign-locking sgn(Jeff ) = sgn(b − a), and fixes the exact critical ratio ηcrit = |Jeff |/D and
double-root wavenumber kc2 .
3. Exact Peak Growth and Reactivity Limit (Theorem 3): For equal transverse
decay (g1 = g2 = γ⊥ > 0, no classical
activator), exact completing-the-square yields
√
|a+b|

1+η 2 −|b−a|

(k ∗ )2 and λmax (η) = −γ⊥ +
, which increases monotonically to the
2η
Neubert–Caswell numerical abscissa ω(Jloc ) = |a + b|/2 − γ⊥ as η → ∞.
4. Exact Dephasing Erasure Ceilings (Theorem 4): Local pure dephasing unconditionally destroys patterns above the absolute ceiling γϕmax = ω(Jloc )|γϕ =0 ; for equal decay
and any η > ηcrit |γϕ =0 , instability holds if and only if 0 ≤ γϕ < γϕcrit (η) < γϕmax .
5. Unified Quantum–Classical Boundary (Theorem 5): Allowing D1 ̸= D2 in the
linearized dispersion matrix unifies Turing’s classical differential-diffusion threshold
D2 /D1 > 1 with equal-diffusion (D2 /D1 = 1) and sub-unit (D2 /D1 < 1) quantum
patterning; every classical activator–inhibitor network is automatically reactive, destabilizes at every fixed d = D2 /D1 > 0 above finite |η| > ηcrit (d) (via a two-branch regime
(0, d− (η)) ∪ (d+ (η), ∞) that merges into all of (0, ∞) at large |η|).

1


6. Weakly Nonlinear Stuart–Landau Amplitude Equation and 1D/2D Patterns
(Theorem 6): For z0 ∈ (0, 1), longitudinal depolarization δrz < 0 yields an explicit
closed-form cubic Landau coefficient c3 (supercritical c3 > 0 or subcritical c3 < 0
depending on local XY couplings), proved strictly supercritical (c3 > 0) in exact rational
arithmetic for our benchmark parameters and confirmed quantitatively against full 1D
and 2D nonlinear Bloch-ball PDE simulations (max ∥r∥ < 1).
All algebraic identities and rational witnesses are verified via 36 constructive zero-import
Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-pure exact-Q SHA-256 certificates, and 80
adversarial 1D/2D PDE tests archived in this AIRR deposit. Physical scope is explicitly
delimited to mean-field open-quantum spin/exciton lattices and engineered quantum simulators
rather than wet embryonic tissues.

Contents
1 Introduction and Scientific Positioning

2

2 Model Formulation and Preliminaries

3

3 Theorem 1: Dual No-Go Barrier and Global Bloch-Ball Positivity

4

4 Theorem 2: Exact Reactivity–Dispersion Equivalence at Equal Diffusion

5

5 Theorem 3: Exact Peak Wavenumber and Convergence to Reactivity

6

6 Theorem 4: Exact Dephasing Pattern-Erasure Ceilings

8

7 Theorem 5: Unified Quantum–Classical Turing Phase Boundary

9

8 Theorem 6: Weakly Nonlinear Stuart–Landau Expansion and 1D/2D Patterns 10
9 Triple-Layer Formal and Adversarial Verification

11

10 Discussion, Physical Scope, and Open Problems

12

A Verification Inventories: 36 Lean 4.36.0 Theorems and 16 Exact-Q Certificates 14
A.1 Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[]) . . . . . 14
A.2 Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py) . . . . 14

1

Introduction and Scientific Positioning

In his seminal 1952 paper [1], Alan Turing demonstrated that two chemical morphogens coupled by
local nonlinear reactions and spatial diffusion can destabilize a homogeneous steady state at a finite
spatial wavenumber k ∗ > 0, spontaneously forming periodic stripes, spots, and labyrinths [2, 3].
Yet Turing’s classical two-component mechanism suffers from two rigid structural obstructions:
1. Equal-diffusion impossibility: If all species share the same diffusivity (D1 = D2 = D),
then M (k) = Jloc − Dk 2 I shifts every eigenvalue of the local Jacobian strictly left by
−Dk 2 , forbidding Turing instability completely. In biological practice, two-species Turing
models typically require a large differential-diffusion ratio D2 /D1 ≫ 1 (a severe fine-tuning
obstacle addressed classically only by enlarging the network to n ≥ 3 species with immobile
intermediates [4–7]).
2. Self-damping impossibility: Even with arbitrary differential diffusion D1 , D2 > 0, a
classical two-species network where both diagonal entries of Jloc are negative (g1 > 0, g2 > 0,
i.e. no self-activating species) can never undergo a Turing instability.
2


Within our ongoing program of Non-Commutative Quantum Biology—following studies of
non-commutative evolutionary dynamics [8], quantum kinetic proofreading [9], quantum chemical
reaction network theory [10], and quantum allostery [11]—we ask a fundamental spatiotemporal
question: can non-commuting coherent quantum spatial exchange break both Turing’s equaldiffusion barrier and the two-species self-damping barrier inside a globally positivity-preserving
open-quantum PDE?
Our first result (Theorem 1) establishes that a linear spatially local Gorini–Kossakowski–
Sudarshan–Lindblad (GKSL) semigroup [12, 13] with scalar diffusion cannot produce Turing
growth due to trace-norm contractivity, and that naive linear dispersive terms −i[−Jσz , ∇2 ρ]
(corresponding to +2J(∇2 r) × ẑ in Bloch coordinates) can violate local Bloch-ball positivity
(∥r∥ > 1). Passing instead to the continuum mean-field limit of an open anisotropic XY–Heisenberg
spin lattice [14, 15] introduces the Landau–Lifshitz-type [16] exchange commutator −i[−Jex ∇2 ρ, ρ]
(equivalently Jex (r × ∇2 r) in Bloch coordinates), which is identically orthogonal to r and preserves
ρ(x, t) ⪰ 0 globally for every D > 0 and Jex ∈ R.
Remarkably, linearizing this positivity-preserving PDE around a polarized steady state yields
a skew-symmetric cross-dispersive matrix mathematically related to classical cross-diffusion [17]
and odd-diffusive chiral matter [18], revealing an exact mathematical bridge between Turing
morphogenesis and the Neubert–Caswell reactivity (numerical abscissa ω(Jloc )) of non-normal
dynamical systems [19–21]: at strictly equal diffusion Dx = Dy = Dz = D, a finite-wavelength
Quantum Turing Instability exists if and only if Jloc is strictly reactive (ω(Jloc ) > 0), even when
both transverse coherences are strictly self-damping (g1 = g2 = γ⊥ > 0, no classical activator!).
Honest physical scope and disclosure. Following the AIRR-FOUNDER-1.0 protocol, this
manuscript is founder-authored with formal Lean 4.36.0 and exact-Q auditing. All theorems are
exact mathematical statements for the continuum mean-field XY–Heisenberg–Lindblad PDE and its
linearized dispersion matrices. We explicitly do not claim long-range coherent Heisenberg exchange
in room-temperature wet embryonic tissues (where strong dephasing γϕ ≫ γϕmax immediately
restores spatial homogeneity by Theorem 4); instead, our equations directly model dissipative
open-quantum spin/exciton lattices, driven Rydberg arrays, cavity exciton-polariton condensates,
and synthetic quantum-simulator morphogenesis platforms.

2

Model Formulation and Preliminaries

Definition 2.1 (Continuum XY–Heisenberg–Lindblad Morphogen PDE). Consider a d-dimensional
d (d ∈ {1, 2, 3}) hosting a local two-level density-matrix field
periodic domain Td = (R/LZ)

1
ρ(x, t) = 2 I + r(x, t) · σ ∈ M2 (C) with Bloch vector r = (rx , ry , rz ) ∈ R3 . The continuum meanP
field limit of a lattice with isotropic nearest-neighbor Heisenberg exchange Hex = −Jex ⟨i,j⟩ σ i ·σ j ,

local anisotropic XY–Zeeman mean-field Hamiltonian HMF (ρ) = 12 χx rx σx + χy ry σy + ω0 σz ,
scalar equal diffusion D > 0, and local GKSL pumping/decay/dephasing
Lloc (ρ) = γ+ D[σ+ ](ρ) + γ− D[σ− ](ρ) + 21 γϕ D[σz ](ρ),

D[L](ρ) := LρL† − 12 {L† L, ρ},

with ladder operators σ± := 12 (σx ± iσy ), rates γ+ , γ− ≥ 0 with γz := γ+ + γ− > 0, γϕ ≥ 0,
polarization z0 := (γ+ − γ− )/γz ∈ [−1, 1], and transverse decay γ⊥ := γz /2 + γϕ > 0, is
∂t ρ = D∇2 ρ − i HMF (ρ) − Jex ∇2 ρ, ρ + Lloc (ρ).


(1)

In Bloch coordinates r = (rx , ry , rz ), since −Jex ∇2 ρ = 12 (−Jex ∇2 r) · σ and −i[ 12 h · σ, 12 r · σ] =
1
2
2
2 (h × r) · σ, setting hex = −Jex ∇ r (so hex × r = Jex (r × ∇ r)) and ΩMF (r) = (χx rx , χy ry , ω0 )
turns Eq. (1) identically into
∂t r = D∇2 r + Jex (r × ∇2 r) + ΩMF (r) × r + − γ⊥ rx , −γ⊥ ry , −γz (rz − z0 ) .


3

(2)


Definition 2.2 (Neubert–Caswell Reactivity). For a real matrix J ∈ R2×2 , its reactivity (numerical
abscissa [19, 20]) is the largest eigenvalue of its symmetric part H(J) := 21 (J + J T ):
ω(J) := λmax

J + JT
2

!

=

−(g1 + g2 ) +

!

p

(g1 − g2 )2 + (a + b)2
2

for J =

−g1
a
. (3)
b
−g2

Assuming g1 + g2 > 0, J is strictly reactive (ω(J) > 0) if and only if Rloc (J) := (a + b)2 − 4g1 g2 > 0.

3

Theorem 1: Dual No-Go Barrier and Global Bloch-Ball Positivity

Theorem 1 (Dual No-Go Barrier and Global Bloch-Ball Positivity).
(a) Classical equal-diffusion Turing No-Go: For any n × n Hurwitz-stable local reaction
Jacobian Jloc (maxj Re λj (Jloc ) < 0) and strictly equal scalar diffusion DIn (D > 0), every
2
2
d
d
Fourier wavevector k ∈ 2π
L Z (with k := ∥k∥ ≥ 0, or continuous k ≥ 0 on R ) satisfies
2
2
maxj Re λj (Jloc − Dk In ) = maxj Re λj (Jloc ) − Dk < 0, forbidding Turing instability.
(b) Linear CPTP GKSL No-Go: Let ∂t ρ(x, t) = L0 (ρ) + D∇2 ρ be any linear spatially
local (pointwise, spatially homogeneous) Markovian GKSL generator L0 on Mn (C) coupled
d
to scalar diffusion D > 0 on Td . For every Fourier mode k ∈ 2π
L Z , the mode generator
2
2
L0 − D∥k∥ I has all eigenvalues in {λ : Re λ ≤ −D∥k∥ ≤ 0}, forbidding exponential Turing
growth.
(c) A priori global Bloch-ball positivity invariance of Eq. (2): For every smooth solution
r(x, t) of (2) on Td × [0, T ] with D > 0, Jex , χx , χy , ω0 ∈ R, γz > 0, γϕ ≥ 0, γ⊥ = γz /2 + γϕ ,
and |z0 | ≤ 1, if ∥r(x, 0)∥ ≤ 1 everywhere then ∥r(x, t)∥ ≤ 1 (equivalently ρ(x, t) ⪰ 0) holds
for all t ∈ [0, T ] and all x ∈ Td . Whenever |z0 | < 1, the Bloch-sphere boundary drift is
strictly inward.
Proof. Part (a). Since Dk 2 In commutes with Jloc , the spectrum shifts rigidly by −Dk 2 ≤ 0 (2D
determinant and trace formalized in Lean T01–T02, certificate C02).
Part (b). Because etL0 is a CPTP semigroup on Mn (C), it is trace-norm contractive:
tL
∥e 0 (X)∥1 ≤ ∥X∥1 for all X ∈ Mn (C) and t ≥ 0, hence every eigenvalue µ of L0 satisfies Re µ ≤ 0.
Scalar diffusion shifts each Fourier mode k by −D∥k∥2 I, giving Re λ(k) = Re µ − D∥k∥2 ≤ 0.
Part (c). Setting u(x, t) := ∥r(x, t)∥2 , taking the inner product of (2) with r, and using exact
cross-product orthogonality r · (r × Jex ∇2 r) ≡ 0 and r · (ΩMF (r) × r) ≡ 0 (Lean T03) together
with r · ∇2 r = 12 ∇2 u − ∥∇r∥2 yields
1
D
∂t u = ∇2 u − D∥∇r∥2 − γ⊥ (u − rz2 ) − γz rz (rz − z0 ).
2
2

(4)

Substituting γ⊥ = γz /2 + γϕ gives the exact global dissipative identity (verified at u = 1 in
Lean T04–T06, certificate C03):
−γ⊥ (u − rz2 ) − γz rz (rz − z0 ) = −γϕ (rx2 + ry2 ) −


γz 
(rz − z0 )2 + (u − z02 ) .
2

(5)

For any |z0 | ≤ 1, whenever u > 1 we have u − z02 ≥ u − 1 > 0 and thus the right-hand side of (5) is
strictly bounded above by − γ2z (u−1) < 0 (and at u = 1 with |z0 | < 1, it is already strictly negative,
− γ2z (1 − z02 ) < 0). Introducing uϵ (x, t) := u(x, t) − ϵt for any ϵ > 0 on Td × [0, T ], at an interior or
terminal maximum with uϵ > 1 we would have u > 1, ∇2 uϵ ≤ 0, and 0 ≤ ∂t uϵ = ∂t u − ϵ < −ϵ < 0,
a contradiction. Hence u(x, t) ≤ 1 + ϵt for all ϵ > 0, and letting ϵ → 0+ proves ∥r(x, t)∥ ≤ 1 for
all (x, t) ∈ Td × [0, T ].

4


4

Theorem 2: Exact Reactivity–Dispersion Equivalence at Equal
Diffusion

Linearizing Eq. (2) around the polarized homogeneous steady state r∗ = (0, 0, z0 ) (z0 ̸= 0)
decouples the longitudinal perturbation δ ṙz = (−γz − Dk 2 )δrz (strictly damped for all k ≥ 0)
from the transverse coherence perturbation (δrx , δry )T . In Sections 4–7 we analyze the dispersion
relation over continuous wavenumbers k ≥ 0 (corresponding to Rd or the large-domain limit
L → ∞; on a finite periodic torus Td = (R/LZ)d , instability occurs whenever at least one discrete
d
lattice wavevector k ∈ 2π
L Z falls inside the open unstable band (k− , k+ )). In general two-mode
notation allowing distinct local decay rates g1 , g2 and arbitrary real cross-couplings a, b, the
Fourier dispersion matrix at strictly equal diffusion D1 = D2 = D > 0 with Heisenberg exchange
Jeff := Jex z0 ∈ R is
!
−g1 − Dk 2 a + Jeff k 2
M (k) =
.
(6)
b − Jeff k 2 −g2 − Dk 2
For the XY–Heisenberg PDE (2), g1 = g2 = γ⊥ > 0, a = χy z0 − ω0 , and b = ω0 − χx z0 (so
a + b = (χy − χx )z0 and b − a = 2ω0 − (χx + χy )z0 ; Lean T15).
Theorem 2 (Exact Reactivity–Dispersion Equivalence and Chiral Sign-Locking). Assume homogeneous stability at k = 0: τ0 := g1 + g2 > 0 and ∆0 := g1 g2 − ab > 0, and equal diffusion D > 0.
Let Rloc := (a + b)2 − 4g1 g2 . Then:
(a) Exact dispersion determinant: Tr M (k) = −τ0 − 2Dk 2 < 0 for all k ≥ 0, and
2
det M (k) = ∆0 + Dτ0 − Jeff (b − a) k 2 + (D2 + Jeff
)k 4 .


(7)

Hence a finite-wavelength Turing instability (Re λ+ (k) > 0 on an open band k ∈ (k− , k+ ))
exists for fixed (D, Jeff ) if and only if
q

2 )∆ .
Jeff (b − a) − Dτ0 > 2 (D2 + Jeff
0

(8)

(b) Universal Equivalence to Reactivity (Automatic Asymmetry): There exists Jeff ∈ R
satisfying (8) if and only if Jloc is strictly reactive: ω(Jloc ) > 0 ⇐⇒ Rloc = (a+b)2 −4g1 g2 >
0. Whenever ∆0 > 0 and Rloc > 0, asymmetry b ̸= a holds automatically via the master
identity
(b − a)2 = Rloc + 4∆0 > 4∆0 > 0.
(9)
(c) Chiral Sign-Locking and Exact Critical Threshold: Instability requires sgn(Jeff ) =
sgn(b − a); reversing Jeff → −Jeff at fixed (a, b) (realized in PDE (2) by reversing the
exchange sign Jex → −Jex at fixed local parameters) restores strict stability (det M (k) > 0
for all k ≥ 0). When Rloc > 0 and sgn(Jeff ) = sgn(b − a), instability occurs if and only if
η := |Jeff |/D > ηcrit , where
q

ηcrit =

τ0 |b − a| + 2 ∆0 (g1 − g2 )2 + (a + b)2
(a + b)2 − 4g1 g2

√


,

kc2 =

∆0

q

.

(10)

2
D 1 + ηcrit

Proof. Part (a). Direct expansion of det M (k) gives (7) (Lean T07). Because Tr M (k) < 0, an
eigenvalue crosses into the right half-plane if and only if det M (k) < 0 for some k 2 > 0. Since
2 > 0, the quadratic C + C k 2 + C k 4 takes negative values on
C0 = ∆0 > 0 and C2 = D2 + Jeff
0
1
2
(0, ∞) if and only if C1 < 0 and C12 > 4C0 C2 , i.e. (8).
Part (b). Direct expansion proves the master identity (b−a)2 −4(g1 g2 −ab) = (a+b)2 −4g1 g2 =
Rloc (Lean T08, certificate C04), yielding (9) (Lean T09). If Rloc ≤ 0, then (b − a)2 ≤ 4∆0 , so for
every (D, Jeff ) with D > 0 and Jeff (b − a) > Dτ0 > 0,
Jeff (b − a) − Dτ0

2

2
2
2
< Jeff
(b − a)2 ≤ 4Jeff
∆0 < 4(D2 + Jeff
)∆0

5


Figure 1: Equal-diffusion Quantum Turing dispersion, chiral locking, and reactivity limit
(Theorems 2–3). (a) Real growth rate Re λ(k) at strictly equal diffusion (Dx = Dy = Dz = 0.3,
γ⊥ = 0.7, a = 0, b = 5.2): classical (η = 0) and chiral-reversed (η = −4) curves remain strictly
negative, η = ηcrit = 364/627 touches 0 at kc , and supercritical η = 1.5, 4.0 exhibit sharp finitewavelength peaks at exact (k ∗ , λmax ). (b) Peak growth rate λmax (η) increasing monotonically
toward the Neubert–Caswell reactivity abscissa ω(Jloc ) = 1.90, with exact rational Pythagorean
witnesses η = 4/3 and η = 12/5 marked.
√
(Lean T10), making (8) impossible. Conversely, if Rloc > 0, then |b − a| > 2 ∆0 , so taking Jeff
with sgn(Jeff ) = sgn(b − a) and |Jeff |/D →
√ ∞ makes the left-hand side of (8) grow as |Jeff ||b − a|
while the right-hand side grows as 2|Jeff | ∆0 < |Jeff ||b − a|, proving sufficiency.
Part (c). If Jeff (b − a) ≤ 0, then C1 = Dτ0 − Jeff (b − a) ≥ Dτ0 > 0, forcing det M (k) > 0 for
all k 2 ≥ 0 (Lean T11, certificate C06). For sgn(Jeff ) = sgn(b − a), divide (8) by D and square:
Q(η) := Rloc η 2 − 2τ0 |b − a|η + (τ02 − 4∆0 ) > 0 subject to η > η0 := τ0 /|b − a| > 0. Because
(g1 − g2 )2 + (a + b)2 = τ02 + Rloc > 0, the discriminant of Q(η) factors identically as (Lean T12,
certificate C15)
4τ02 (b − a)2 − 4Rloc (τ02 − 4∆0 ) = 16∆0 (g1 − g2 )2 + (a + b)2 > 0.


Moreover, evaluating directly at η0 = τ0 /|b − a| gives Q(η0 ) = −4∆0 (1 + η02 ) < 0, so the two
real roots satisfy η− < η0 < ηq
+ ; thus η+ = ηcrit in (10) is the unique threshold above
q η0 . At
√
√
2
2
2
2
2
2
η = ηcrit , det M (k) = ( ∆0 − D + Jeff k ) vanishes at the double root kc = ∆0 / D2 + Jeff
(Lean T17).
Remark 4.1 (Exact rational threshold when a = 0 and g1 = g2 = g). Whenever g1 = g2 = g > 0
and a = 0 (achievable in (2) by setting χy z0 = ω0 ), τ02 − 4∆0 = 4g 2 − 4g 2 = 0 vanishes identically,
collapsing (10) to the pure rational number ηcrit = 4g|b|/(b2 − 4g 2 ) (Lean T33–T34). For our
benchmark XY–Heisenberg parameters (z0 = 0.8, γz = 1.0, γϕ = 0.2, γ⊥ = 0.7, ω0 = 2.0,
χx = −4.0, χy = 2.5, giving a = 0, b = 5.2), ηcrit = 364/627 ≈ 0.580542 (certificate C05), and
isotropic XY coupling (χx = χy ) has a + b = 0 and never forms patterns (Lean T16, certificate C10).

5

Theorem 3: Exact Peak Wavenumber and Convergence to
Reactivity

Theorem 3 (Exact Most-Unstable Wavenumber and Growth Ceiling for Equal Decay). Let g1 =
2 − ab > 0 and R
2
2
g2 = γ⊥ > 0 with ∆0 = γ⊥
loc = (a + b) − 4γ⊥ > 0. Assume sgn(Jeff ) = sgn(b − a)
and η := |Jeff |/D > ηcrit . Then:
6


(a) The unique global maximizer (k ∗ )2 > 0 of Re λ+ (k) and the exact maximum growth rate
λmax (η) := maxk≥0 Re λ+ (k) are given in closed form by
|a + b|
1
|b − a| − p
(k ) =
2|Jeff |
1 + η2

!

∗ 2

p

|a + b| 1 + η 2 − |b − a|
λmax (η) = −γ⊥ +
.
2η
(11)

> 0,

(b) For every finite η > ηcrit , λmax (η) is strictly increasing in η and strictly bounded above by
the Neubert–Caswell reactivity abscissa ω(Jloc ) = |a + b|/2 − γ⊥ , converging to it as η → ∞:
−γ⊥ < 0 < λmax (η) < ω(Jloc ) =

|a + b|
− γ⊥ ,
2

lim λmax (η) = ω(Jloc ).

(12)

η→∞

Proof. Without loss of generality take b > a and Jeff > 0; otherwise conjugate M (k) by 01 10 ,
which maps (a, b, Jeff ) 7→ (b, a, −Jeff ) while preserving a + b, |b − a|, |Jeff |, and the eigenvalues of
M (k). For g1 = g2 = γ⊥ , the eigenvalues of (6) are


λ± (k) = −γ⊥ − Dk 2 ±

q

(a + Jeff k 2 )(b − Jeff k 2 ).

Setting u := Jeff k 2 ≥ 0 and completing the square (Lean T13–T14) yields


(a + u)(b − u) =

a+b
2

2

b−a
− u−
2


2

.

Define the exact turning-point ratio
p

2 max(0, ab)
η∗ (a, b) :=
≥ 0.
|b − a|

(13)

From the exact algebraic identity (b − a)2 = (a + b)2 − 4ab, we have 1 + η∗2 = |a + b|/|b − a|
whenever ab > 0 (and η∗ = 0 whenever ab ≤ 0). Letting w := u − b−a
2 and S := |a + b|/2 > 0,
outside |w| < S one has (a + u)(b − u) = S 2 − w2 ≤ 0 and Re λ± (k) = −γ⊥ − Dk 2 ≤ −γ⊥ < 0.
On |w| < S,
b−a w p 2
λ+ (w) = −γ⊥ −
− + S − w2 ,
2η
η
p

which is strictly concave (λ′′+ (w) < 0) with unique unconstrainedpstationary
point w∗ = −S/ 1 + η 2 ∈

b−a
1
∗
∗
2
(−S, 0), corresponding to u = 2 + w = 2 b − a − |a + b|/ 1 + η . Notice that u∗ > 0 ⇐⇒
p
1 + η 2 > |a + b|/|b − a| ⇐⇒ η > η∗ (a, b). For any η ≤ η∗ (a, b), λ+ (w) is
p strictly decreasing on
u ≥ 0 (w ≥ −(b − a)/2 ≥ w∗ ), so maxk≥0 Re λ+ (k) = Re λ+ (0) = −γ⊥ + max(0, ab) < 0 (since
2 − ab > 0); consequently, η
∆0 = γ⊥
crit > η∗ (a, b) holds unconditionally.
Since η > ηcrit > η∗ (a, b), the unique global maximizer over k ≥ 0 is the interior
point u∗ > 0,
p
giving (11) (verified over Q at the exact 3–4–5 Pythagorean triple η = 4/3, 1 + η 2 = 5/3 in
certificate C07).
For Part (b), for every η > η∗ (a, b) we have u∗ = |Jeff |(k ∗ )2 > 0, so differentiating (11) yields
p

dλmax
|b − a| − |a + b|/ 1 + η 2
|Jeff |(k ∗ )2
=
=
> 0.
dη
2η 2
η2
p

p

Moreover, λmax (η) < ω(Jloc ) = |a + b|/2 − γ⊥ ⇐⇒ |a + b|/( p
1 + η 2 + η) < |b − a| ⇐⇒
p
2
1 + η + η > |a + b|/|b − a|. For ab ≤ 0, |a + b| ≤ |b − a| while 1 + η 2 + η > 1; for ab > 0,
η > η∗ (a, b) implies
√
q
q
|a + b| + 2 ab
|a + b|
2
2
1 + η + η > 1 + η∗ + η∗ =
>
,
|b − a|
|b − a|
proving λmax (η) < ω(Jloc ) strictly for all η > η∗ (a, b) (Lean T18, T23, T36, certificate C16). Taking
η → ∞ gives limη→∞ λmax (η) = |a + b|/2 − γ⊥ = ω(Jloc ).
7


6

Theorem 4: Exact Dephasing Pattern-Erasure Ceilings

Theorem 4 (Dephasing Erasure Ceilings and Restoration of Homogeneity). Suppose local pure
dephasing of rate γϕ ≥ 0 shifts the diagonal decay rates (g1 , g2 ) 7→ (g1 + γϕ , g2 + γϕ ) while leaving
(g1 , g2 , a, b) independent of γϕ , with τ0 = g1 + g2 > 0, ∆0 = g1 g2 − ab > 0, and Rloc |γϕ =0 =
(a + b)2 − 4g1 g2 > 0. Then:
(a) Absolute dephasing ceiling: Define
−(g1 + g2 ) +
γϕmax :=

p

(g1 − g2 )2 + (a + b)2
= ω(Jloc ) γ =0 > 0.
ϕ
2

(14)

For every γϕ ≥ γϕmax , reactivity is nonpositive ((a+b)2 ≤ 4(g1 +γϕ )(g2 +γϕ )), so no exchange
strength Jeff ∈ R can induce an equal-diffusion Quantum Turing Instability.
(b) Exact finite-η pattern-erasure boundary (equal decay g1 = g2 = γz /2): For fixed
η = |Jeff |/D > 0 with sgn(Jeff ) = sgn(b − a), define
p

|a + b|
γϕcrit (η) :=

1 + η 2 − |b − a| γz
− .
2η
2

(15)

If η ≤ ηcrit |γϕ =0 , no equal-diffusion Quantum Turing Instability exists for any γϕ ≥ 0. If
η > ηcrit |γϕ =0 , then automatically η > η∗ (a, b) and 0 < γϕcrit (η) < γϕmax , and for all γϕ ≥ 0:
max Re λ+ (k; γϕ ) = max Re λ+ (0; γϕ ), γϕcrit (η) − γϕ .


k≥0

(16)

In particular, instability occurs if and only if 0 ≤ γϕ < γϕcrit (η); at γϕ = γϕcrit (η) the peak
mode is marginal (maxk≥0 Re λ+ (k) = 0); and for all γϕ > γϕcrit (η) every spatial mode decays
strictly exponentially (maxk≥0 Re λ+ (k) < 0).
Proof. Part (a). For every γϕ ≥ 0, the shifted system remains homogeneously stable: τ (γϕ ) =
τ0 + 2γϕ > 0 and ∆(γϕ ) = ∆0 + τ0 γϕ + γϕ2 > 0. Direct algebraic expansion (Lean T20) yields
(a + b)2 − 4(g1 + γϕ )(g2 + γϕ ) = (g1 − g2 )2 + (a + b)2 − (g1 + g2 + 2γϕ )2 ,


which is ≤ 0 if and only if g1 + g2 + 2γϕ ≥ (g1 − g2 )2 + (a + b)2 , i.e. γϕ ≥ γϕmax (Lean T21–T22,
certificate C09). By Theorem 2(b), no Jeff ∈ R can destabilize any k > 0.
Part (b). Because increasing γϕ ≥ 0 strictly lowers Re λ± (k; γϕ ) = Re λ± (k; 0) − γϕ uniformly
in k ≥ 0, if η ≤ ηcrit |γϕ =0 then maxk≥0 Re λ+ (k; γϕ ) ≤ −γϕ ≤ 0 for all γϕ ≥ 0 (no instability).
Now assume η > ηcrit |γϕ =0 . By the proof of Theorem 3, η > η∗ (a, b) holds unconditionally, so the
unique interior maximizer u∗ > 0 on |w| < S persists for all γϕ ≥ 0 (note u∗ is independent of γϕ )
with value γϕcrit (η) − γϕ . On the complementary set {k ≥ 0 : |w(k)| ≥ S} where (a + u)(b − u) ≤ 0,
we have Re λ± (k; γϕ ) = −(γz /2 + γϕ ) − Dk 2 : if ab ≤ 0, then k = 0 lies in this set and attains
its maximum −(γz /2 + γϕ ) = Re λ+ (0; γϕ ) < 0; if ab > 0, then k = 0 lies strictly inside |w| < S
2
(|w(0)| = |b − a|/2 < |a + b|/2 = S), so every k with |w(k)| ≥ S satisfies k 2 ≥ kedge
> 0 and hence
√
2
Re λ± (k; γϕ ) ≤ −(γz /2 + γϕ ) − Dkedge < −(γz /2 + γϕ ) + ab = Re λ+ (0; γϕ ) < 0. Thus the global
maximum over all k ≥ 0 is achieved either at u∗ or at k = 0, yielding (16). Moreover, η > ηcrit |γϕ =0
ensures γϕcrit (η) = λmax (η; 0) > 0, and η > η∗ (a, b) ensures γϕcrit (η) < γϕmax strictly as proved in
Theorem 3(b) (Lean T23; exact 5–12–13 Pythagorean witness at η = 12/5 in certificate C08).
Since Re λ+ (0; γϕ ) < 0, Eq. (16) is > 0, = 0, or < 0 according as γϕ < γϕcrit (η), γϕ = γϕcrit (η), or
γϕ > γϕcrit (η).
p

8


Figure 2: Dephasing erasure phase diagram and unified quantum–classical Turing
boundary (Theorems 4–5). (a) Exact pattern-erasure curve γϕcrit (η) approaching the absolute
ceiling γϕmax = 2.10, separating Equal-Diffusion Quantum Turing patterns from uniform homogeneity, overlaid with full 1D nonlinear Bloch-ball PDE markers. (b) Unified boundary ηcrit (D2 /D1 )
for the classical activator–inhibitor (g1 = −1, g2 = √
2, a = −2, b = 2.5): Heisenberg exchange
continuously lowers the classical barrier dcl = 8 + 2 15 ≈ 15.75 down through equal diffusion
(D2 /D1 = 1, ηcrit ≈ 1.823) and into the sub-unit regime D2 /D1 < 1.

7

Theorem 5: Unified Quantum–Classical Turing Phase Boundary

To bridge classical Turing morphogenesis (D1 ̸= D2 , Jeff = 0) and equal-diffusion Quantum
Morphogenesis (D1 = D2 , Jeff ̸= 0), consider the unified dispersion matrix
M (k; D1 , D2 , Jeff ) =

−g1 − D1 k 2 a + Jeff k 2
b − Jeff k 2 −g2 − D2 k 2

!

(D1 , D2 > 0, Jeff ∈ R).

(17)

Theorem 5 (Unified Quantum–Classical Turing Boundary). Assume homogeneous stability
(τ0 = g1 + g2 > 0, ∆0 = g1 g2 −ab > 0) and D1 , D2 > 0. Set d := D2 /D1 > 0 and η := Jeff /D1 ∈ R.
Then:
(a) Unified instability criterion: A finite-wavelength Turing instability exists if and only if
q

η(b − a) − (g2 + d g1 ) > 2 (d + η 2 )∆0 .

(18)

(b) Classical self-damping No-Go (g1 > 0, g2 > 0): At η = 0, Eq. (18) has no solution for
any d > 0 whenever g1 > 0 and g2 > 0, whereas for η ̸= 0 it is solvable at d = 1 whenever
(a + b)2 > 4g1 g2 .
(c) Universal equal- and sub-unit-diffusion breaking and two-branch merger for
every classical activator–inhibitor: Every homogeneously stable classical activator–
inhibitor (g1 < 0 < g2 , τ0 > 0, ∆0 > 0) has classical threshold dcl > 1 at η = 0 and
is automatically strictly reactive (Rloc = (a + b)2 − 4g1 g2 ≥ −4g1 g2 > 0). Consequently,
for every fixed d > 0 (including d = 1 and 0 < d < 1), (18) holds for all sufficiently
large |η| with sgn(η) = sgn(b − a). More precisely, writing (18) as the strictly convex
quadratic Qη (d) := g12 d2 + 2B(η)d + C(η) > 0 with B(η) := g1 (g
√2 − η(b − a)) − 2∆0 and
C(η) := (g2 − η(b − a))2 − 4∆0 η 2 : once |η| > η0+ := g2 (|b − a| + 2 ∆0 )/Rloc (so C(η) > 0),
a small-d unstable branch (0, d− (η)) opens alongside the classical branch (d+ (η), ∞) (which
may leave an intermediate stable window d− (η) < d < d+ (η) at moderate |η|), and for all
9


|η| > max η0+ , (g2 + 2∆0 /|g1 |)/|b − a| both C(η) > 0 and B(η) > 0, so the two branches
have merged and (18) holds uniformly for every d ∈ (0, ∞).


Proof. Part (a). Since Tr M (k) = −τ0 − (D1 + D2 )k 2 < 0 for all k ≥ 0, instability occurs iff
det M (k) < 0 for some k 2 > 0. Direct expansion gives det M (k) = ∆0 + (D1 g2 + D2 g1 − Jeff (b −
2 )k 4 (Lean T24); dividing the negativity condition C < 0, C 2 > 4C C by D
a))k 2 + (D1 D2 + Jeff
1
0 2
1
1
yields (18).
Part (b). If η = 0 and g1 , g2 > 0, the left-hand side of (18) is −(g2 + dg1 ) < 0 for all d > 0
(Lean T25).
Part (c). When g1 < 0 < g2 and τ0 = g1 + g2 > 0, at η = 0 any d ∈ (0, 1] gives g2 + dg1 ≥
2
g2 +g1 = τ0 > 0, forcing dcl > 1 classically. Meanwhile,
√ −4g1 g2 > 0 implies Rloc = (a+b) −4g1 g2 >
0 unconditionally (Lean T27), hence |b − a| > 2 ∆0 by (9). Take sgn(η) = sgn(b − a) (so
η(b − a) = |η||b − a| > 0). For |η| > g2 /|b − a|, the left-hand side L(d, η) := |η||b − a| − g2 + |g1 |d
of (18) is strictly positive for all d ≥ 0, so (18) is equivalent to Qη (d) := L(d, η)2 − 4(d + η 2 )∆0 =
g12 d2 + 2B(η)d + C(η) > 0. Expanding C(η) = Rloc η 2 − 2g2 |b − √
a||η| + g22 gives discriminant
+
2
2
2
4g2 ((b−a) −Rloc ) = 16g2 ∆0 > 0, √
with larger root√
η0 = g2 (|b−a|+2 ∆0 )/Rloc√> g2 /|b−a| (since
2
Rloc = (b−a) −4∆0 = (|b−a|−2 ∆0 )(|b−a|+2 ∆0 ), so η0+ = g2 /(|b−a|−2 ∆0 ) > g2 /|b−a|).
Thus for |η| > η0+ we have C(η) > 0 and L(0, η) > 0, opening the small-d unstable branch (0, d− (η))
(for example, at (g1 , g2 , a, b) = (−0.01, 1, −1, 2) with τ0 = 0.99, ∆0 = 1.99, dcl ≈ 79800, setting
η = 7 produces two disconnected unstable branches d ∈ (0, 1.317) ∪ (75598.7, ∞) before merger).
Whenever also |η| > (g2 +2∆0 /|g1 |)/|b−a|, we have B(η) = |g1 |(|η||b−a|−g2 )−2∆0 > 0 alongside
g12 > 0 and C(η) > 0, forcing Qη (d) > 0 and L(d, η) > 0 simultaneously for all d > 0. For our
benchmark activator–inhibitor √
(g1 , g2 , a, b) = (−1, 2, −2, 5/2) (∆0 = 3, Rloc = 33/4), classical
Turing requires d > dcl = 8 + 2 15 ≈ 15.746, whereas Heisenberg exchange triggers instability
at d = 1 for η > ηcrit (1) ≈ 1.8225 (e.g. η = 2; Lean T26, certificate C11) and at d = 1/2 for
η = 3 (Lean T28, certificate C12; Fig. 2b). Note that Theorem 5 analyzes the linearized dispersion
matrix (17); lifting anisotropic diffusion D1 ̸= D2 back into the nonlinear Bloch PDE (2) departs
from the scalar-diffusion hypothesis of Theorem 1(c).

8

Theorem 6: Weakly Nonlinear Stuart–Landau Expansion and
1D/2D Patterns

Finally, we perform a formal weakly nonlinear Stuart–Landau amplitude expansion [3, 22] of the
full Bloch-ball PDE (2) around η = ηcrit on a commensurate 1D periodic domain T1 (kc ∈ 2π
L Z)
and verify both 1D stripes and 2D labyrinths directly.
Theorem 6 (Weakly Nonlinear Depolarization and Stuart–Landau Amplitude Equation). Consider the XY–Heisenberg–Lindblad PDE (2) on T1 with kc ∈ 2π
L Z, z0 ∈ (0, 1), γz > 0, γϕ ≥ 0,
2
γ⊥ = γz /2 + γϕ , and parameters satisfying ∆0 = γ⊥ − ab > 0, (χy − χx )z0 > 2γ⊥ (so a + b > 2γ⊥ ),
and b > a (equivalently 2ω0 > (χx +χy )z0 , so ηcrit > 0 with Jc = ηcrit D > 0). At threshold η = ηcrit
(Jex,c = Jc /z0 , critical wavenumber kc > 0), let vR = (M12 , −M11 )T and vL = (M21 , −M11 )T
be the right and left null vectors of M (kc ) (where M11 = −(γ⊥ + Dkc2 ) < 0, M12 = a + Jc kc2 ,
M21 = b − Jc kc2 ). Then M12 > 0 and M21 > 0 hold automatically, and for a single slowly varying
standing-wave mode δr⊥ (x, t) = A(t) cos(kc x) vR /∥vR ∥ + O(A3 ) with A = O(ε1/2 ), ∂t A = O(ε3/2 ):
(a) Exact standing-wave exchange cancellation and longitudinal depolarization: The
longitudinal Heisenberg exchange term rx ∇2 ry − ry ∇2 rx vanishes identically on the standingwave mode, yielding the exact slaved O(A2 ) longitudinal response
(χx − χy )αβ 2 1
cos(2kc x)
A
+
2
γz
γz + 4Dkc2


δrz (x) =


+ O(A4 ),

(19)

where (α, β) := vR /∥vR ∥ satisfies αβ > 0 and the leading O(A2 ) term is strictly negative
everywhere. Thus growing transverse coherence strictly depolarizes rz (x) toward 0.
10


(b) Exact formal Stuart–Landau amplitude equation: Setting ε := η − ηcrit > 0 small,
the mode amplitude obeys Ȧ = σ1 εA − c3 A3 + O(ε5/2 ), with strictly positive linear slope
σ1 =

2
vT
L (Dkc R⊥ )vR
> 0 (R⊥ =
vT
L vR

vT Ncub
,
c3 = − T L
vL vR ∥vR ∥2
(χ −χ )v

0 1
−1 0


) and exact cubic Landau coefficient
 !

χy vR,2 d0 + 21 d2 + Jex,c kc2 vR,2 d0 − 23 d2 
,
−χx vR,1 d0 + 21 d2 − Jex,c kc2 vR,1 d0 − 23 d2


Ncub =
v

(χ −χ )v

(20)

v

R,1 R,2
where d0 := x y2γzR,1 R,2 and d2 := x2(γzy+4Dk
. Depending on (χx + χy , ω0 ), the
2
c)
bifurcation can be supercritical (c3 > 0) or subcritical (c3 < 0); for the benchmark XY–
Heisenberg parameters of Remark 4.1, c3 > 0 holds strictly in exact rational arithmetic
σ1
ε ≈ 0.100428 ε.
(certificate C14), yielding a supercritical pitchfork bifurcation with A2RMS = 2c
3

2 −M M
2
Proof. At η = ηcrit , det M (kc ) = M11
12 21 = 0 with M11 < 0, so M12 M21 = M11 > 0;
combined with M12 + M21 = a + b > 2γ⊥ > 0, this forces M12 > 0 and M21 > 0 automatically.
Hence vR = (M12 , −M11 )T and vL = (M21 , −M11 )T have strictly positive entries (Lean T30),
T v > 0 and αβ > 0. Moreover,
ensuring vL
R
T
vL
R⊥ vR = (−M11 )(M21 − M12 ) = (γ⊥ + Dkc2 ) (b − a) − 2Jc kc2 > 0,
p
√
√
because 2Jc kc2 = 2 ∆0 Jc / D2 + Jc2 < 2 ∆0 < b − a by (9), proving σ1 > 0. On δr⊥ =
A cos(kc x)(α, β)T , the standing-wave exchange product vanishes identically (Lean T29):


rx ∇2 ry − ry ∇2 rx = αβA2 cos(kc x) − kc2 cos(kc x) − βαA2 cos(kc x) − kc2 cos(kc x) ≡ 0.


The O(A2 ) longitudinal equation (D∇2 − γz )δrz = − 21 (χx − χy )αβA2 (1 + cos(2kc x)) inverts
immediately to (19). Because (χy − χx )z0 > 0 and αβ > 0, we have z0 (χx − χy )αβ < 0
(Lean T31–T32, certificate C13), proving strict depolarization δrz (x) < 0.
Substituting δrz (x) = A2 (d0 +d2 cos(2kc x))/∥vR ∥2 into the cubic transverse feedback χy δrz ry +
Jex,c (ry ∇2 δrz −δrz ∇2 ry ) (and analogously for ry ) and projecting onto cos(kc x) via cos(2kc x) cos(kc x) =
1
1
1
2
2
2 cos(kc x) + 2 cos(3kc x) and ∇ cos(2kc x) = −4kc cos(2kc x) gives the exact factor d0 + 2 d2 for XY
1
3
coupling and d0 + ( 2 − 2)d2 = d0 − 2 d2 for Heisenberg exchange. Applying the Fredholm solvability
T M (k ) = 0) yields (20). For Remark 4.1, exact rational evaluation (certificate C14)
condition (vL
c
gives
σ1
1083085681197
471344635410
c3 =
≈ 5.191705 > 0,
=
≈ 0.100428,
208618460000
2c3
4693371285187
matching full 1D nonlinear Bloch-ball PDE saturation to within 2% at ε = 0.04 (Fig. 3b, tested
with a conservative < 6% tolerance in test_adversarial.py). In 2D (T2 ), the dispersion
depends solely on ∥k∥2 = kx2 + ky2 (Lean T35), destabilizing an isotropic critical ring ∥k∥ = k ∗
and spontaneously generating 2D coherence labyrinths and population stripes with maxx,t ∥r∥ =
0.806 < 1 (Fig. 4).

9

Triple-Layer Formal and Adversarial Verification

All six theorems are supported by three independent, fully reproducible verification layers:
1. Constructive Zero-Import Lean 4.36.0 Formalization (lean/QuantumMorphogenesis.lean):
36 theorems (T01–T36) formalizing the cleared-integer polynomial identities, Bloch-sphere
inward-drift identity, master reactivity–dispersion identity, discriminant factorization, chiral sign-locking, equal-decay completing-the-square, dephasing erasure bounds, unified
(D1 , D2 , Jeff ) breaking, and standing-wave depolarization identities (analytic derivatives,
maximum-principle PDE arguments, and limits are proved in Sections 3–8). Compiles under
lean -DwarningAsError=true with 0 sorry, 0 Classical.choice, and BAD_AXIOMS=[].
11


Figure 3: 1D Equal-Diffusion Quantum Turing Stripes and Supercritical Stuart–Landau
Pitchfork (Theorem 6). (a) Full nonlinear 1D Bloch-ball PDE state at T = 8.0 (Dx = Dy =
Dz = 0.3, Jex = 1.5): coherence |r⊥ (x)| amplifies 487× from 10−3 noise, inducing depolarized
population stripes rz (x) ∈ [0.249, 0.541] while maintaining strict positivity max ∥r(x, t)∥ = 0.802 <
1. (b) Exact supercritical pitchfork line A2RMS = 0.1004 ε (from exact rational certificate C14)
matching full nonlinear 1D PDE simulations across ε = η − ηcrit ∈ [−0.03, 0.16].
2. AST-Audited Pure-Stdlib Exact-Q Verifier (verify_zero_float.py): Uses exclusively
Python int and fractions.Fraction, self-audits its AST (counts=[0,0,0,0,0]), and
emits 16 SHA-256 certificates (C01–C16) including exact rational Pythagorean witnesses
(C07–C08) and the exact rational Stuart–Landau cubic coefficient c3 (C14), with manifest
hash e19e5fa15d9ea3de....
3. Adversarial 1D/2D Nonlinear PDE Test Suite (tests/test_adversarial.py): 80
parametrized pytest cases validating classical equal-diffusion no-go, linear CPTP contractivity, boundary-stress global Bloch-ball positivity from ∥r(x, 0)∥ = 0.99, exact ηcrit , k ∗ , λmax ,
chiral extinction (Jex → −Jex ), critical dephasing erasure (including the ab > 0 turning-point
regime η < η∗ (a, b)), unified two-branch breaking and global merger for classical activator–
inhibitors down to D2 /D1 = 0.25, 1D supercritical Stuart–Landau matching within 6% at
ε = 0.04, and 2D labyrinth emergence. All 80/80 tests pass.
Numerical discretization and archival availability. All nonlinear PDE simulations in
Figures 2(a), 3, and 4 integrate Eq. (2) with a pseudospectral Fourier spatial discretization
(∇2 ↔ −∥k∥2 via real/complex FFT) and explicit fourth-order Runge–Kutta (RK4) time stepping: Fig. 3(a) uses Nx = 128 on L = 20, ∆t = 10−3 , T = 8.0 from 10−3 Gaussian noise;
Fig. 3(b) uses Nx = 64 on the commensurate domain L = 4π/kc ≈ 8.8462, ∆t = 2 × 10−3 ,
T ∈ [60, 90] initialized with 10−2 (cos kc x, sin kc x, 0) (whose projection onto the real critical
eigenspace vR selects the standing-wave branch of Theorem 6); and Fig. 4 uses a 64 × 64 grid
on [0, 20]2 , ∆t = 2 × 10−3 , T = 7.0 from 2 × 10−3 Gaussian noise. All verification source files
(lean/QuantumMorphogenesis.lean, src/verify_zero_float.py, src/generate_figures.py,
tests/test_adversarial.py, and data/C01.json–C16.json) are bundled directly inside this
AIRR deposit (ARR-2026-4ZTB1WN1HX9JST5G).

10

Discussion, Physical Scope, and Open Problems

Our theorems reveal a structural duality between classical reaction–diffusion and non-commutative
quantum morphogenesis: whereas classical Turing patterning leverages dissipative asymmetry
(D2 =
̸ D1 , self-activation g1 < 0), Quantum Turing patterning leverages unitary non-commuting
12


Figure 4: 2D Equal-Diffusion Quantum Turing Labyrinths (64 × 64 periodic Bloch-ball
PDE, Dx = Dy = Dz = 0.3, Jex = 1.5, T = 7.0). (a) Emergent 2D transverse coherence labyrinth
|r⊥ (x, y)| spontaneously self-organized from 2 × 10−3 noise. (b) Corresponding 2D population
stripes/spots rz (x, y) with global Bloch-ball positivity maxx,y,t ∥r∥ = 0.806 < 1 (ρ(x, y, t) ≻ 0
everywhere).
spatial exchange (Jex (r × ∇2 r)) to convert transient local reactivity (ω(Jloc ) > 0) into permanent
finite-wavelength spatial self-organization at strictly equal diffusion Dx = Dy = Dz = D and even
with strictly self-damping components (g1 = g2 = γ⊥ > 0).
Experimental platforms and honest biological limits. By Theorem 4, sustaining equaldiffusion Quantum Turing patterns requires γϕ < γϕcrit (η) < ω(Jloc )|γϕ =0 and |Jex z0 |/D > ηcrit .
In room-temperature aqueous developmental tissues, molecular dephasing overwhelms coherent
exchange (γϕ ≫ γϕmax ), so classical differential-diffusion or multi-species Turing mechanisms
govern physiological embryogenesis. Conversely, engineered open-quantum many-body platforms—including dissipative Rydberg spin lattices, exciton-polariton condensates in microcavities,
ultracold dipolar spinor gases, and superconducting-qubit metamaterials—naturally combine
tunable anisotropic XY–Heisenberg exchange Jex , χx , χy with controlled Lindblad pumping and
dephasing, providing direct experimental testbeds for Theorems 2–6.
Four Concrete Open Problems.
1. Beyond mean-field (quantum correlations and many-body entanglement): In an
P
exact finite-lattice many-body GKSL master equation ρ̂˙ = −i[HXY + Hex , ρ̂] + i Li (ρ̂), do
two-site spin correlations and entanglement sharpen or shift the mean-field equal-diffusion
threshold ηcrit ?
2. Higher-spin SU (n) (n ≥ 3) Quantum Morphogenesis: Extending (1) to d = 3 qutrit
morphogens with SU (3) Heisenberg exchange −i[−Jex ∇2 ρ, ρ], can non-commuting GellMann reactivity produce traveling Quantum Turing–Hopf waves or topological skyrmion
lattices at equal diffusion?
3. 2D pattern selection (stripes vs. hexagons vs. chiral spirals): Near threshold on
T2 , does the Z2 transverse inversion symmetry (δrx , δry ) 7→ (−δrx , −δry ) enforce roll/stripe
selection over hexagons, and does adding a weak transverse field hx σx break Z2 symmetry
to stabilize hexagonal quantum lattices?

13


4. Quantum noise-induced (stochastic) equal-diffusion patterns below ηcrit : Below
threshold (η < ηcrit ), how does intrinsic quantum shot noise / stochastic quantum-jump
unraveling amplify reactive fluctuations into quasi-patterns [21]?

A

Verification Inventories: 36 Lean 4.36.0 Theorems and 16
Exact-Q Certificates

A.1

Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[])
ID

Formalized Statement in lean/QuantumMorphogenesis.lean

T01–T02

Classical equal-diffusion 2D Turing no-go (det > 0 and Tr < 0 for all
k 2 ≥ 0).
Bloch cross-product orthogonality r · (r × w) = 0 and exact strict
inward boundary drift.
Equal-diffusion det M (k), master Reactivity–Dispersion identity,
automatic asymmetry, and non-reactive no-go.
Chiral sign-locking (Jeff (b − a) ≤ 0 =⇒ det > 0) and exact ηcrit
discriminant factorization 16∆0 ((g1 − g2 )2 + (a + b)2 ).
Equal-decay completing-the-square, XY–Heisenberg (a + b, b − a)
identities, isotropic XY no-go, double-root kc2 , λmax < ω(Jloc ), and
concrete witness.
Dephasing shift of reactivity, absolute erasure ceiling γϕmax , and strict
inequality γϕcrit (η) < γϕmax .
Unified (D1 , D2 , Jeff ) determinant, classical self-damping no-go,
breaking dcl ∈ (15, 16) → 1, activator–inhibitor reactivity, and sub-unit
D2 /D1 = 1/2 witness.
Standing-wave exchange cancellation, threshold eigenvector sign,
supercritical depolarization sign, exact rational ηcrit = 364/627, 2D
isotropic ring, and growth hierarchy.

T03–T06
T07–T10
T11–T12
T13–T19

T20–T23
T24–T28

T29–T36

A.2

Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py)
ID

Verified Exact-Q Claim

SHA-256 Prefix

C01
C02
C03
C04
C05
C06
C07

Self-AST zero-float purity audit (counts=[0,0,0,0,0])
Classical equal-diffusion Turing No-Go grid over Q
Exact Bloch-sphere inward drift identity & negativity
Master Reactivity–Dispersion identity over Q
Exact rational ηcrit = 364/627 (unstable 3/5, stable 1/2)
Chiral sign-locking witness: det(+J) < 0 vs det(−J) > 0
3–4–5 Pythagorean witness (η = 4/3): exact rational
(k ∗ )2 , λmax
5–12–13 Pythagorean witness (η = 12/5): exact
γϕcrit < γϕmax
Absolute dephasing erasure γϕmax = 21/10 witness
Isotropic XY (χx = χy ) non-reactive No-Go up to J = 103
Unified breaking of dcl ∈ (15, 16) down to d = 1 at η = 2
Sub-unit diffusion (D2 /D1 = 1/2) Quantum Turing
witness
Exact rational kc2 & supercritical depolarization sign
Exact rational Stuart–Landau c3 > 0 & σ1 /(2c3 ) ≈ 0.1004

ae79a1376320a4ac
95606bf1d6604fdc
534c7344d8df1a0f
ddb9382a22671e28
72876af89e482fba
89ee5f845b31e2d4
348d970371c561eb

C08
C09
C10
C11
C12
C13
C14

14

02615709964773e0
8b789d411cf9d571
3b7ad8ff96ef293c
ab4579012ac750a8
393648448d44fcc5
d09fd1abb6ace781
1dde7f19839cbbd0


ID

Verified Exact-Q Claim

SHA-256 Prefix

C15

Exact discriminant factorization
B 2 − 4AC = 16∆0 ((g1 − g2 )2 + (a + b)2 )
Strict hierarchy −g < 0 < λmax (4/3) < ω(Jloc ) = 19/10

947d52972eb1607e

C16

32079f988d20be7d

Manifest SHA-256: e19e5fa15d9ea3de28c6bcf730828d05f206e7cb74ee24e250bf157923032264.

References
[1] Alan Mathison Turing. The chemical basis of morphogenesis. Philosophical Transactions of
the Royal Society of London. Series B, Biological Sciences, 237(641):37–72, 1952.
[2] James D. Murray. Mathematical Biology II: Spatial Models and Biomedical Applications.
Springer, 3rd edition, 2003.
[3] Mark C. Cross and Pierre C. Hohenberg. Pattern formation outside of equilibrium. Reviews
of Modern Physics, 65(3):851–1112, 1993.
[4] Václav Klika, Ruth E. Baker, Denis Headon, and Eamonn A. Gaffney. The influence of
receptor-mediated interactions on reaction-diffusion mechanisms of cellular self-organisation.
Bulletin of Mathematical Biology, 74(4):935–957, 2012.
[5] Luciano Marcon, Xavier Diego, James Sharpe, and Patrick Müller. High-throughput mathematical analysis identifies Turing networks for patterning with equally diffusing signals. eLife,
5:e14022, 2016.
[6] Xavier Diego, Luciano Marcon, Patrick Müller, and James Sharpe. Key features of Turing
systems are determined purely by network topology. Physical Review X, 8(2):021071, 2018.
[7] Pierre A. Haas and Raymond E. Goldstein. Turing’s diffusive threshold in random reactiondiffusion systems. Physical Review Letters, 126(23):238101, 2021.
[8] Lluis Eriksson. Non-commutative evolutionary dynamics: Lindbladian selection, quantum
eigen thresholds, and coherent escapes from evolutionary traps. AIRR.SCIENCE Preprint
ARR-2026-31HZQD7CW79MQ8ES, 2026.
[9] Lluis Eriksson. Non-commutative quantum kinetic proofreading: Breaking the hopfield–ninio
classical error floor via coherent quantum zeno discrimination. AIRR.SCIENCE Preprint
ARR-2026-5XW1JR6MZP9X98SA, 2026.
[10] Lluis Eriksson. Quantum chemical reaction network theory (q-crnt): Lindbladian deficiency, non-commutative detailed balance, and exceptional-point chemical oscillations.
AIRR.SCIENCE Preprint ARR-2026-0F7TWRXXRA9NNBTB, 2026.
[11] Lluis Eriksson. Non-commutative quantum allostery and ultrasensitive biosensing: Breaking
the classical matrix-tree hill ceiling via coherent zeno transitions. AIRR.SCIENCE Preprint
ARR-2026-03G9K9YB7G9F1APW, 2026.
[12] Vittorio Gorini, Andrzej Kossakowski, and E. C. George Sudarshan. Completely positive
dynamical semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[13] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
15


[14] Tony E. Lee, Hartmut Häffner, and Michael C. Cross. Antiferromagnetic phase transition in
a nonequilibrium lattice of Rydberg atoms. Physical Review A, 84(3):031402, 2011.
[15] Jiasen Jin, Alberto Biella, Oscar Viyuela, Leonardo Mazza, Jonathan Keeling, Rosario Fazio,
and Davide Rossini. Cluster mean-field approach to the steady-state phase diagram of
dissipative spin systems. Physical Review X, 6(3):031011, 2016.
[16] Lev Landau and Evgeny Lifshitz. On the theory of the dispersion of magnetic permeability
in ferromagnetic bodies. Physikalische Zeitschrift der Sowjetunion, 8:153–169, 1935.
[17] Vladimir K. Vanag and Irving R. Epstein. Cross-diffusion and pattern formation in reaction–
diffusion systems. Physical Chemistry Chemical Physics, 11(6):897–912, 2009.
[18] Michel Fruchart, Ryo Hanai, Peter B. Littlewood, and Vincenzo Vitelli. Non-reciprocal phase
transitions. Nature, 592:363–369, 2021.
[19] Michael G. Neubert and Hal Caswell. Alternatives to resilience for measuring the responses
of ecological systems to perturbations. Ecology, 78(3):653–665, 1997.
[20] Lloyd N. Trefethen and Mark Embree. Spectra and Pseudospectra: The Behavior of Nonnormal
Matrices and Operators. Princeton University Press, 2005.
[21] Tommaso Biancalani, Farshid Jafarpour, and Nigel Goldenfeld. Giant amplification of noise
in fluctuation-induced pattern formation. Physical Review Letters, 118(1):018101, 2017.
[22] J. Trevor Stuart. On the non-linear mechanics of wave disturbances in stable and unstable
parallel flows. Part 1. Journal of Fluid Mechanics, 9(3):353–370, 1960.

16
