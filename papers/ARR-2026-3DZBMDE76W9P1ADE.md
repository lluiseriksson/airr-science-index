# Exact CPTP Jordan-Anomaly Cancellation, Second-Order Frechet-Petz Affine Curvature with Rational Goldilocks Metric Inversion, and the Exact N=2/N=3/N>=4 Mixed-Target Global MLSI Phase Transition for Driven Lindblad Semigroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3DZBMDE76W9P1ADE/](https://airr.science/papers/ARR-2026-3DZBMDE76W9P1ADE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3DZBMDE76W9P1ADE/ARR-2026-3DZBMDE76W9P1ADE-v1.pdf](https://airr.science/papers/ARR-2026-3DZBMDE76W9P1ADE/ARR-2026-3DZBMDE76W9P1ADE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3DZBMDE76W9P1ADE` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** quantum Markov semigroups, entropic Ricci curvature, Petz monotone metrics, Jordan-anomaly cancellation, Goldilocks metric inversion, modified logarithmic Sobolev inequality, second-order Landau phase transition, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.52/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263dzbmde76w9p1ade.v1](https://n2t.net/ark:/77985/a1arr20263dzbmde76w9p1ade.v1)

## How to Cite

> Lluis Eriksson (2026). Exact CPTP Jordan-Anomaly Cancellation, Second-Order Frechet-Petz Affine Curvature with Rational Goldilocks Metric Inversion, and the Exact N=2/N=3/N>=4 Mixed-Target Global MLSI Phase Transition for Driven Lindblad Semigroups. AIRR.SCIENCE, ARR-2026-3DZBMDE76W9P1ADE (v1). https://airr.science/papers/ARR-2026-3DZBMDE76W9P1ADE/

```bibtex
@article{arr_2026_3dzbmde76w9p1ade,
  author  = {Lluis Eriksson},
  title   = {{Exact CPTP Jordan-Anomaly Cancellation, Second-Order Frechet-Petz Affine Curvature with Rational Goldilocks Metric Inversion, and the Exact N=2/N=3/N>=4 Mixed-Target Global MLSI Phase Transition for Driven Lindblad Semigroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3DZBMDE76W9P1ADE (v1)},
  url     = {https://airr.science/papers/ARR-2026-3DZBMDE76W9P1ADE/},
}
```

## Abstract

Driven non-unital Lindblad semigroups in dimension N >= 3 suffer a universal linear collapse of entropic Ricci curvature kappa_f(Omega) ~ -c|Omega| -> -infinity whenever their asymptotic Frechet-Jordan symmetrized generator H_inf is anisotropic, while the global modified logarithmic Sobolev inequality (MLSI) for mixed targets exhibits an unexplored dimensional threshold beyond the pure-state boundary. We resolve both open problems completely across all finite dimensions N >= 2 and all symmetric Petz monotone metrics f in F_Petz. First (Theorem 1), within the SU(N-1)-invariant physical Lindblad cone combining N-level thermal amplitude damping/pumping (gamma_down, gamma_up >= 0, gamma = gamma_down + gamma_up > 0), selective target dephasing (w_d), and orthogonal-subspace depolarizing (w_perp), downward damping and upward pumping share the identical Jordan-shifted operator H_inf = gamma diag(N/2, N/4, 1/2) on V_rad + V_cross + V_perp0, so that the unique codimension-2 point (w_d, w_perp) = (1/2, 1/2) -- independent of both dimension N >= 2 and thermal bias -- restores exact isotropy H_inf = (N/2) gamma I and annihilates S_Jordan = 0 for every f in F_Petz, whereas w_perp = 0 is strictly obstructed for every N >= 3. Second (Theorem 2), expanding J_{(1/N)I + delta, f}^{-1} to second order yields the universal affine asymptotic curvature law lim Curv_f = C_0 + f''(1) C_1. For N = 3, H = diag(0, 1, 2), BKM yields the purely dyadic rational spectrum {1, 5/4, 5/4, 11/8, 13/8, 13/8, 13/8, 9/4}, the N = 2 Petz hierarchy completely reverses, and the global maximum over all symmetric Petz metrics is achieved at the exact interior rational Goldilocks parameter f''(1)* = -23/66 with kappa_* = 12/11 (realized by f_*(x) = (10/33)(1+x)/2 + (23/33)(2x/(1+x))); moreover at H = diag(0, 1, 10), kappa_SLD ~ -0.1777 < 0 while BKM (+0.1741), KMS (+0.3414), and Goldilocks (+0.5851) remain strictly positive, establishing metric-dependent curvature sign. Third (Theorem 3), for driven mixed-target reset tau_0 = (1-eta)(I/N) + eta|psi><psi|, spectral convexity reduces global MLSI over all density matrices relative to beta(eta) = (1 - eta/2) gamma to three exact regimes: N = 2 (Lambda_2 = 0, eta_c(2) = 0), N = 3 (exact second-order Landau transition at eta_c(3) = 1/9, Lambda_3 = 1/8, proved globally via D(u) > (596/45)u^4 > 0), and N >= 4 (Lambda_N = +inf, eta_c(N) = 1, strict sub-local separation for every eta in [0, 1)). Fourth (Theorem 4), we quantify the O(1/|Omega|) finite-drive healing window around (1/2, 1/2) and certify N = 4 Harmonic-below-SLD inversion. Core cleared-denominator polynomial inequalities are formalized in 32 Init-only Lean 4.36.0 theorems and matrix/inertia/interval checks in 6 AST-audited zero-float Q(i) suites.

## Full Text

AIRR.SCIENCE · ARR-2026-3DZBMDE76W9P1ADE v1 [math.FA / quant-ph] 8 Dec 2026

Exact CPTP Jordan-Anomaly Cancellation,
Second-Order Fréchet–Petz Affine Curvature with
Rational Goldilocks Metric Inversion, and the Exact
N = 2/N = 3/N ≥ 4 Mixed-Target Global MLSI Phase
Transition for Driven Lindblad Semigroups
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026

Abstract
Driven non-unital Lindblad semigroups in dimension N ≥ 3 suffer a universal linear
collapse of entropic Ricci curvature κf (Ω) ∼ −c|Ω| → −∞ whenever their asymptotic Fréchet–
Jordan symmetrized generator H∞ is anisotropic, while the global modified logarithmic
Sobolev inequality (MLSI) for mixed targets exhibits an unexplored dimensional threshold
beyond the pure-state boundary. We resolve both open problems completely across all finite
dimensions N ≥ 2 and all symmetric Petz monotone metrics f ∈ FPetz . First (Theorem 1),
within the SU (N − 1)-invariant physical Lindblad cone combining N -level thermal amplitude
damping/pumping (γ↓ , γ↑ ≥ 0, γ = γ↓ + γ↑ > 0), selective target dephasing (wd ), and
orthogonal-subspace depolarizing (w⊥ ), we prove that downward damping and upward pumping
share the identical Jordan-shifted operator H∞ = γ diag( N2 , N4 , 12 ) on Vrad ⊕Vcross ⊕V⊥,0 , so that
the unique codimension-2 point (wd , w⊥ ) = ( 12 , 12 )—independent of both dimension N ≥ 2 and
thermal bias γ↓ /γ↑ —restores exact isotropy H∞ = N2 γIH0 and annihilates the linear Jordan
anomaly SJordan ≡ 0 for every f ∈ FPetz . Conversely, without orthogonal-subspace mixing
(w⊥ = 0), Jordan cancellation is strictly obstructed for every N ≥ 3. Second (Theorem 2),
expanding J −1
to second order yields the universal affine asymptotic curvature law
1
IN +δ,f
N

lim|Ω|→∞ Curvf (L∗heal , Ω) = C0 +f ′′ (1)C1 , making κf (∞) a concave function of f ′′ (1) ∈ [− 12 , 0].
For the canonical N = 3, H = diag(0, 1, 2) benchmark, the BKM spectrum is purely dyadic
13 13 13 9
rational {1, 54 , 54 , 11
8 , 8 , 8 , 8 , 4 }, the N = 2 Petz hierarchy completely reverses, and the global
optimum over all symmetric Petz metrics is achieved at the exact interior rational “Goldilocks”
12
10 1+x
23 2x
point f ′′ (1)∗ = − 23
66 with κ∗ = 11 (realized by f∗ (x) = 33 2 + 33 1+x ), strictly beating SLD,
WY, BKM, KMS, and Harmonic; moreover at H = diag(0, 1, 10), κSLD (∞) ≈ −0.1777 < 0
while κBKM (∞) ≈ +0.1741, κKMS (∞) ≈ +0.3414, and κ∗ ≈ +0.5851 remain strictly positive,
establishing metric-dependent curvature sign in N ≥ 3. Third (Theorem 3), for driven
mixed-target reset τ0 = (1 − η) N1 IN + η|ψ⟩⟨ψ|, spectral convexity reduces the global MLSI
over all density matrices ρ ∈ D+ (CN ) relative to the N ≥ 3 local rate β(η) := (1 − η2 )γ
glob
to a sharp three-regime phase diagram: αMLSI
(∞) ≥ β(η) holds for all η ∈ [0, 1] in N = 2
glob
(Λ2 = 0, ηc (2) = 0), αMLSI (∞) = αloc (∞) = β(η) undergoes an exact continuous second-order
Landau phase transition at ηc (3) = 19 (Λ3 = 18 ) in N = 3 (proved globally via a 4-line analytic
glob
4
bound D(u) > 596
45 u > 0), and strict sub-local separation αMLSI (∞) < αloc (∞) persists for
every η ∈ [0, 1) in every dimension N ≥ 4 (ΛN = +∞, ηc (N ) = 1). Fourth (Theorem 4),
we quantify the O(1/|Ω|) finite-drive healing window around (wd , w⊥ ) = ( 12 , 12 ) (whenever
κf (∞) > 0) and confirm complete N = 4 Goldilocks inversion. The core cleared-denominator
algebraic and polynomial inequalities are formalized in 32 standalone Init-only Lean 4.36.0
theorems, while exact matrix superoperators, Bunch–Kaufman LDL∗ inertia, and rational
interval cross-checks are certified in 6 AST-audited zero-float Q(i) suites.

1


Keywords: Quantum Markov semigroups; Entropic Ricci curvature; Petz monotone metrics;
Jordan-anomaly cancellation; Goldilocks metric inversion; Modified logarithmic Sobolev inequality;
Second-order Landau phase transition.
Record & Code: AIRR record ARR-2026-3DZBMDE76W9P1ADE; MIT verification repository https:
//github.com/lluiseriksson/cptp-jordan-healing-goldilocks-petz-mlsi-transition.

1

Introduction

The differential geometry of quantum Markov semigroups (QMS) built on Petz’s classification
of monotone Riemannian metrics [1, 2] and Carlen–Maas entropic Ricci curvature [3, 4, 5, 6] is
well understood for detailed-balance (reversible) generators, where positive curvature directly
implies modified logarithmic Sobolev inequalities (MLSI) [7, 10, 11]. Far less is known for driven
non-unital Lindblad semigroups [13, 14]
L∗Ω (ρ) = −iΩ[H, ρ] + L∗ (ρ),

(1)

whose non-equilibrium steady state (NESS) σΩ > 0 breaks detailed balance and approaches a
dephased limit σ∞ = PC(H) (τ0 ) as |Ω| → ∞.
Recent work established two sharp structural phenomena for driven non-unital dynamics [15,
16]:
1. Universal Fréchet–Jordan Equivariance and N ≥ 3 Curvature Collapse: When
σ∞ = N1 IN , the metric-symmetrized generator HA (Ω) converges for every symmetric Petz
monotone metric f ∈ FPetz to the universal metric-independent operator
H∞ (L∗ ) = Hdiss (L∗ ) +

N
{Y, ·}0 ,
4

1
Hdiss := − (L∗ + Π0 L),
2

Y := L∗


1
N IN


, (2)

where Π0 (X) = X− Tr(X)
N IN projects onto the traceless Hermitian subspace H0 = Herm0 (MN (C))
and {Y, X}0 := Π0 (Y X+XY ) is the traceless Jordan anticommutator. Whenever [H∞ , adH ] ̸=
0, the entropic curvature operator
1 −1/2
−1/2
Curvf (L∗Ω ) = HA + HA [HA , KA ]HA ,
2

1/2

−1/2

= HA + KA , (3)

−1/2

−1/2

A := Mf (−L∗Ω )Mf

develops a linear-in-|Ω| Jordan anomaly Ω SJordan with SJordan = 12 H∞ [H∞ , i adH ]H∞ ,
forcing κf (Ω) := λmin (Curvf (L∗Ω )) ∼ −c|Ω| → −∞. For isotropic reset L∗reset (ρ) = γ(τ0 − ρ),
Clifford algebra in N = 2 kills {Y, ·}0 ≡ 0 so κf (Ω) > 0 persists uniformly for all Ω ∈ R with
strict ordering SLD < WY < BKM < KMS < HARM√= γ, whereas for every N ≥ 3 and
p
pure τ0 = |ψ⟩⟨ψ| the Jordan term collapses κf (Ω) ∼ − N2−2 Var(H)|Ω| → −∞ [16].
2. Pure-Target Global MLSI Phase Transition: At η = 1 (pure target |ψ⟩⟨ψ|), the
glob
γ
γ
asymptotic global MLSI constant jumps discontinuously from αMLSI
(∞) = 2 ln
2 > 2 =
glob
αloc (∞) at N = 2 to αMLSI
(∞) = γ2 = αloc (∞) for every N ≥ 3 [16].
These results left three fundamental open questions:
(Q1) Can a genuinely non-unital physical CPTP Lindbladian cancel the N ≥ 3 Jordan anomaly
identically (SJordan ≡ 0), restoring strictly positive entropic Ricci curvature κf (Ω) > 0 for
all Ω ∈ R and all N ≥ 2?
(Q2) Once SJordan ≡ 0 in N ≥ 3, how does lim|Ω|→∞ Curvf (L∗ , Ω) depend on the Petz metric
f ∈ FPetz ? Does the N = 2 Harmonic-optimal hierarchy survive, or does it invert?
(Q3) For general mixed targets τ0 = (1 − η) N1 IN + η|ψ⟩⟨ψ| (η ∈ [0, 1]), where does global MLSI
coincide with local MLSI αloc (∞) = (1 − η2 )γ, and where does strict sub-local separation
occur (as known at η = 0 for N ≥ 3 depolarizing semigroups [8, 9])?
2


In this paper we answer (Q1)–(Q3) completely and in closed form. Surprisingly, all three
answers uncover sharp, exact rational landmarks that are invisible in N = 2:
1. Counter-anisotropic CPTP Jordan healing: An isotropic dissipator (L∗reset ) is destabilized in N ≥ 3 by the non-unital Jordan drift + N4 {Y, ·}0 . Restoring exact isotropy
H∞ = N2 γIH0 requires a deliberately anisotropic physical Lindbladian L∗heal whose dissipative
anisotropy exactly counter-compensates the Jordan drift at the universal, dimension- and
temperature-independent weights (wd , w⊥ ) = ( 12 , 12 ) (Theorem 1).
2. Second-order Fréchet–Petz affine law and rational Goldilocks inversion: In N ≥ 3,
the two second-order operator structures {∆2 , X}0 and ∆X∆ are linearly independent,
yielding an exact affine law Curv∞,f = C0 + f ′′ (1)C1 whose minimum eigenvalue is concave
in f ′′ (1) ∈ [− 21 , 0]. Harmonic crashes below WY, BKM, and KMS (and below SLD in
N = 4), while the unique global optimum in N = 3, H = diag(0, 1, 2) sits at the exact
23
interior rational “Goldilocks” metric f ′′ (1)∗ = − 66
with κ∗ = 12
11 (Theorem 2). Even more
strikingly, at H = diag(0, 1, 10), SLD yields strictly negative curvature (≈ −0.1777) while
BKM, KMS, and Goldilocks remain strictly positive.
3. Three-regime mixed-target global MLSI phase diagram with exact Landau
transition at ηc (3) = 19 : While N = 2 has exact local–global coincidence for all η ∈ [0, 1]
(ηc (2) = 0) and every N ≥ 4 has strict sub-local separation for every η ∈ [0, 1) (ηc (N ) = 1),
the qutrit N = 3 sits uniquely at the boundary and exhibits an exact continuous second-order
Landau bifurcation at ηc (3) = 19 (Λ3 = 81 ) (Theorem 3).

2

Preliminaries and Setup

Fix N ≥ 2 and let H0 = {X ∈ MN (C) : X = X † , Tr(X) = 0} be the (N 2 − 1)-dimensional
real Hilbert space equipped with the Hilbert–Schmidt inner product ⟨X, Y ⟩HS = Tr(XY ). For a
symmetric operator-monotone Petz function f : (0, ∞) → (0, ∞) satisfying f (1) = 1 and f (x) =
xf (x−1 ) (written f ∈ FPetz ), Petz’s representation [1] implies f ′ (1) = 12 and f ′′ (1) ∈ [− 12 , 0] [2].
The five canonical benchmarks are:
Metric
f (x)
f ′′ (1)

SLD

WY

BKM

1+x
2

√
(1+ x)2
4
− 18

x−1
ln x
− 16

0

KMS
√
x
− 14

HARM
2x
1+x
− 12

For any faithful state σ > 0, the Petz mean operator Jσ,f = Rσ f (Lσ Rσ−1 ) defines the monotone
−1
metric ⟨X, Y ⟩σ,f = Tr(X † Jσ,f
(Y )) on H0 , with positive-definite Gram matrix Mf (σ). In the Mf 1/2

−1/2

orthonormalized frame, the driven generator −L∗Ω has representation A = Mf (−L∗Ω )Mf
†
HA
,

=

†
−KA
),

HA + KA (HA =
KA =
local MLSI (Poincaré) rate αloc (Ω) = λmin (HA ), and
−1/2
−1/2
entropic Ricci curvature operator Curvf (L∗Ω ) = HA + 12 HA [HA , KA ]HA
with lower bound
κf (Ω) = λmin (Curvf (L∗Ω )) [15, 16].
Fix a pure target vector |ψ⟩ ∈ CN with rank-1 projector P := |ψ⟩⟨ψ| and orthogonal complement Q := IN − P . The space H0 decomposes orthogonally under the SU (N − 1) stabilizer of P
into three irreducible sectors:
H0 = Vrad ⊕ Vcross ⊕ V⊥,0 ,
(4)
where Vrad = R(P − N1 IN ) (dim = 1), Vcross = {P XQ + QXP : X ∈ H0 } (dim = 2(N − 1)),
and V⊥,0 = {QXQ : X ∈ H0 , Tr(QXQ) = 0} (dim = (N − 1)2 − 1 = N 2 − 2N ), with
1 + 2(N − 1) + (N 2 − 2N ) = N 2 − 1 (at N = 2, V⊥,0 = {0}). Throughout Theorems 1–
4, H = diag(E1 , . . . , EN ) is a non-degenerate Hermitian Hamiltonian with unbiased target
|⟨Ej |ψ⟩|2 = N1 (canonically |ψ⟩ = √1N (1, . . . , 1)⊤ , so diagH (P ) = N1 IN and lim|Ω|→∞ σΩ = N1 IN ).
3


3

Theorem 1: Universal Physical CPTP Jordan-Anomaly Cancellation

∗ (ρ) := LρL† − 1 {L† L, ρ}
Let {|ϕ1 ⟩, . . . , |ϕN −1 ⟩} be any orthonormal basis of ran(Q), and write DL
2
for the standard GKLS dissipator. Define the four SU (N − 1)-invariant physical CPTP elementary
generators:

L∗AD (ρ) :=
L∗UP (ρ) :=

N
−1
X
k=1
N
−1
X

∗
D|ψ⟩⟨ϕ
(ρ) = Tr(Qρ) P − 21 {Q, ρ},
k|

(5)

∗
D|ϕ
(ρ) = Tr(P ρ) Q − N 2−1 {P, ρ},
k ⟩⟨ψ|

(6)

k=1
L∗DEPH (ρ) := DP∗ (ρ) = P ρP − 12 {P, ρ},
N
−1
X
∗
L∗PERP (ρ) :=
D|ϕ
(ρ) = Tr(Qρ) Q − N 2−1 {Q, ρ}.
j ⟩⟨ϕk |
j,k=1

(7)
(8)

For thermal pumping rates γ↓ , γ↑ ≥ 0 with γ := γ↓ + γ↑ > 0 and dimensionless non-negative
weights wd , w⊥ ≥ 0, consider the physical CPTP cone
L∗wd ,w⊥ := γ↓ L∗AD + γ↑ L∗UP + γwd L∗DEPH + γw⊥ L∗PERP .

(9)

Theorem 1 (Universal Physical CPTP Jordan-Anomaly Cancellation and Cone Obstruction).
Let N ≥ 2, γ↓ , γ↑ ≥ 0 with γ = γ↓ + γ↑ > 0, and wd , w⊥ ≥ 0. Then for every symmetric Petz
monotone metric f ∈ FPetz :
1. Temperature-independent block spectrum of H∞ : On H0 = Vrad ⊕ Vcross ⊕ V⊥,0 , the
non-unital drift is Y = L∗wd ,w⊥ ( N1 IN ) = (γ↓ − γ↑ )(P − N1 IN ), and the universal Fréchet–
Jordan limit (2) is diagonal across the three sectors with eigenvalues independent of the
thermal ratio γ↓ /γ↑ :
H∞ (L∗wd ,w⊥ ) = γ diag


N N
wd N − 1
1
,
+
+
w⊥ , + (N − 1)w⊥ .
2 4
2
2
2


(10)

2. Unique dimension- and temperature-independent healing point: For every N ≥ 3
(under the standing Preliminaries assumption that H is non-degenerate with |⟨Ej |ψ⟩|2 = N1 ),
−1/2

−1/2

H∞ (L∗wd ,w⊥ ) is isotropic—equivalently, the linear Jordan anomaly SJordan = 12 H∞ [H∞ , i adH ]H∞
vanishes identically, since adH (Xrad ) ∈ Vcross \{0} and P HX⊥ Q ̸= 0 for some X⊥ ∈ V⊥,0 —if
and only if


1 1
(wd , w⊥ ) =
,
,
(11)
2 2
yielding H∞ (L∗heal ) = N2 γ IH0 and αloc (∞) = N2 γ. At N = 2, V⊥,0 = {0} and in the
{|ψ⟩, |ϕ1 ⟩} basis L∗DEPH = L∗PERP = 14 Dσ∗z (equivalently 14 Dσ∗x in the H-eigenbasis when
|ψ⟩ = |+⟩), so any wd + w⊥ = 1 recovers the Optical Bloch T1 = T2 isotropic limit
H∞ = γIH0 .
3. Genuine dissipator anisotropy: For N ≥ 3 and γ↓ = γ, γ↑ = 0, the healed generator
∗
L
 heal has pure steady state P and three pairwise strictly distinct dissipator eigenvalues
−γ, − N 4+2 γ, − N 2+1 γ on (Vrad , Vcross , V⊥,0 ); hence L∗heal is strictly non-depolarizing and
cancels SJordan by exact counter-anisotropy.
4. CPTP cone obstruction without orthogonal-subspace mixing: For every N ≥ 3 and
w⊥ = 0 (amplitude damping/pumping plus selective dephasing only), H∞ |Vrad − H∞ |V⊥,0 =
N −1
2 γ > 0 independently of wd ≥ 0, so SJordan ̸= 0 and κf (Ω) → −∞ linearly for all wd ≥ 0.
4


Proof. Direct evaluation of the basis-free forms (5)–(8) and their Heisenberg adjoints projected to
H0 on Xrad = P − N1 IN , Xcross ∈ Vcross , and X⊥ ∈ V⊥,0 gives:
• For L∗AD : λ∗ = (−1, − 12 , −1), Π0 LAD = (−1, − 21 , −1), so Hdiss (AD) = (1, 12 , 1), while YAD =
P − N1 IN . Since {P − N1 IN , X}0 has eigenvalues ( 2(NN−2) , NN−2 , − N2 ) on (Vrad , Vcross , V⊥,0 ),
adding + N4 {YAD , ·}0 = ( N 2−2 , N 4−2 , − 12 ) yields
N −2 1 N −2
1
H∞ (AD) = 1 +
, +
, 1−
2
2
4
2


=


N N 1
.
,
,
2 4 2


• For L∗UP : λ∗ = (−(N − 1), − N 2−1 , 0) = Π0 LUP , so Hdiss (UP) = (N − 1, N 2−1 , 0), while
YUP = −(P − N1 IN ) = −YAD carries the opposite Jordan shift (− N 2−2 , − N 4−2 , + 12 ). Adding
them yields the exact same vector:


H∞ (UP) = (N − 1) −

N −2 N −1 N −2
1
,
−
, 0+
2
2
4
2


=


N N 1
.
,
,
2 4 2


• For the unital self-adjoint channels L∗DEPH and L∗PERP , Y = 0 and H∞ (DEPH) = Hdiss (DEPH) =
(0, 12 , 0), H∞ (PERP) = Hdiss (PERP) = (0, N 2−1 , N − 1).
Linearity of (2) in L∗ immediately produces (10). For N ≥ 3, equating the V⊥,0 and Vrad entries
gives 12 + (N − 1)w⊥ = N2 ⇐⇒ w⊥ = 12 ; substituting into Vcross gives N4 + w2d + N 4−1 =
1
N
1
N
N −1
> 0 for all N ≥ 3, proving the cone obstruction.
2 ⇐⇒ wd = 2 . At w⊥ = 0, 2 − 2 =
2
1 1
Finally, at (γ↓ , γ↑ , wd , w⊥ ) = (γ, 0, 2 , 2 ), the dissipator eigenvalues on (Vrad , Vcross , V⊥,0 ) are
(−1, − 12 − 14 − N 4−1 , −1 − N 2−1 )γ = (−1, − N 4+2 , − N 2+1 )γ, which are strictly decreasing for all
N ≥ 3.

4

Theorem 2: Second-Order Fréchet–Petz Affine Law and Rational Goldilocks Inversion

Once H∞ = c IH0 (c = N2 γ), the leading O(Ω) commutator in (3) vanishes identically, and the
asymptotic curvature is governed by the second-order expansion of the Petz metric inverse around
the maximally mixed state.
Lemma 1 (Universal Second-Order Fréchet–Petz Operator Expansion). For every symmetric
Petz monotone function f ∈ FPetz , every N ≥ 2, and every traceless Hermitian perturbation
δ ∈ H0 with ∥δ∥ < N1 ,


′′
N2
1 + 2f ′′ (1)
−1
3 1 − 2f (1) 2
J 1 I +δ,f (X) = N X −
{δ, X} + N
{δ , X} +
δXδ + O(∥δ∥3 ).
N
2
4
2
N

(12)

Proof. In the eigenbasis of σ = N1 IN + δ with eigenvalues λj = N1 + dj , the (j, k) entry of
−1
Jσ,f
(X) is Xjk /mf (λj , λk ), where mf (a, b) = b f (a/b). Writing u = N dj , v = N dk , symmetry
f (x) = xf (x−1 ) gives f (1) = 1, f ′ (1) = 12 , and
1
1+v
N mf ( 1+u
N , N )

=

1
(1 + v)f


1+u
1+v

 = 1−

u + v 1 − 2f ′′ (1) 2 2 1 + 2f ′′ (1)
+
(u +v )+
uv+O((|u|+|v|)3 ).
2
4
2

Multiplying by N Xjk and identifying u2 + v 2 with {δ 2 , X} and uv with δXδ yields (12).
Notice why N = 2 and N ≥ 3 behave qualitatively differently at second order: for N = 2
traceless 2 × 2 matrices, δ 2 = 12 Tr(δ 2 )I2 is scalar, so {δ 2 , X}0 = Tr(δ 2 )X acts isotropically on
H0 while δXδ flips sign between X ∥ δ and X ⊥ δ; as a result, the anisotropic second-order
perturbation is purely proportional to 1 + 2f ′′ (1) and κf (∞) is strictly decreasing in f ′′ (1),
5


attaining its unique maximum at the boundary f ′′ (1) = − 12 (Harmonic) where δXδ drops out [16].
For N ≥ 3, {δ 2 , X}0 is genuinely non-scalar and linearly independent of δXδ: SLD (f ′′ (1) = 0)
puts maximal weight 12 on δXδ and minimal weight 14 on {δ 2 , X}, whereas Harmonic (f ′′ (1) = − 12 )
kills δXδ completely and doubles the anisotropic {δ 2 , X}0 weight to 12 , driving an interior balance
point.
Theorem 2 (Affine Petz Curvature Law, Exact Rational Goldilocks Optimum, and Metric-Sign
Separation). Let L∗ be any Jordan-healed Lindbladian with H∞ (L∗ ) = c IH0 (c > 0) and
lim|Ω|→∞ σΩ = N1 IN , and write the NESS perturbation series as σΩ = N1 IN + Ω−1 ∆1 + Ω−2 ∆2 +
O(Ω−3 ).
1. Universal Affine Curvature Law: For every f ∈ FPetz , the asymptotic entropic Ricci
curvature operator exists and is strictly affine in f ′′ (1) ∈ [− 12 , 0]:
lim Curvf (L∗ , Ω) = C0 + f ′′ (1) C1 ,

Tr(C0 ) = c(N 2 − 1),

|Ω|→∞

Tr(C1 ) = 0,

(13)

where C0 , C1 are explicit Hermitian operators on H0 independent of f . Consequently,
κf (∞) := λmin (C0 + f ′′ (1)C1 ) is a concave piecewise-analytic function of f ′′ (1) ∈ [− 12 , 0].
2. Exact N = 3 Algebraic Benchmark (H = diag(0, 1, 2), L∗heal with γ↓ = 1, γ↑ = 0): The
characteristic polynomial det(C0 + f2 C1 − λI8 ) factors over Z[f2 , λ] as
18345885696 det(C0 + f2 C1 − λI8 ) = Flin (f2 , λ) FQ1 (f2 , λ) FQ2 (f2 , λ) Fcub (f2 , λ),

(14)

where Flin = 24λ + 24f2 − 35, FQ1 = −1152λ2 + (1152f2 + 3504)λ + (36f22 − 1644f2 − 2615),
FQ2 (f2 , λ) = −1152λ2 + (2544 − 1152f2 )λ + (900f22 + 1884f2 − 1295),
and Fcub = 576λ3 − (576f2 + 3048)λ2 + (−1368f22 + 1128f2 + 5122)λ + (108f23 + 2214f22 −
459f2 − 2770). In particular:
(a) Purely dyadic rational BKM spectrum: At f2 = − 16 ,


spec(Curv∞,BKM (L∗heal )) = 1,

5 5 11 13 13 13 9
, ,
,
,
,
,
,
4 4 8 8 8 8 4


with exact spectral sum 12, sum of squares 19, variance 18 , and κBKM (∞) = 1 > 0.
(b) Exact rational Goldilocks Petz optimum: Over all symmetric Petz monotone metrics
f ∈ FPetz , κf (∞) achieves its unique global maximum value κ∗ = 12
11 at the unique
optimal second-derivative parameter
f ′′ (1)∗ = −

23
≈ −0.348485,
66

max κf (∞) =

f ∈FPetz

12
≈ 1.090909,
11

(15)

attained by every f ∈ FPetz with f ′′ (1) = − 23
66 , and explicitly realized by the operator10 1+x
2x
monotone convex combination f∗ (x) = 33 2 + 23
33 1+x ∈ FPetz .
(c) Complete reversal of the N = 2 Petz hierarchy: All five classical Petz metrics satisfy
the strict ordering
κSLD ≈ 0.7959 < κHARM ≈ 0.9360 < κWY ≈ 0.9551 < κBKM = 1 < κKMS ≈ 1.0658 < κ∗ =
(16)
3. Metric-Dependent Curvature Sign in N = 3: For L∗heal with H = diag(0, 1, 10), the
asymptotic SLD curvature is strictly negative (κSLD (∞) ≈ −0.17767 < 0), whereas WY
(+0.08780), Harmonic (+0.08876), BKM (+0.17406), KMS (+0.34141), and the Goldilocks
metric (+0.58514 at f ′′ (1) ≈ −0.3834) all remain strictly positive.
6

12
.
11


Proof. Write ε = Ω−1 . By Lemma 1, Mf (σΩ ) = N I + εM1 + ε2 (M2,0 + f2 M2,1 ) + O(ε3 ), where
√
1/2
M1 , M2,0 , M2,1 are independent of f . Taking the matrix square root gives Mf = N (I + εS1 +
1
1
1
ε2 (S2,0 + f2 S2,1 ) + O(ε3 )) with S1 = 2N
M1 , S2,0 = 2N
M2,0 − 12 S12 , and S2,1 = 2N
M2,1 strictly
−1/2

1/2

linear in f2 . Expanding A = Mf (iΩ adH −L∗ )Mf
= ε−1 A−1 + A0 + ε(A1,0 + f2 A1,1 ) + O(ε2 )
gives A−1 = i adH (skew-adjoint) and HA = HA,0 + ε(HA,1,0 + f2 HA,1,1 ) + O(ε2 ). Since HA,0 =
H∞ = c IH0 , we have [HA,0 , A−1 ] = 0 identically, so
Curvf (L∗Ω ) = c IH0 +

1
[HA,1,0 + f2 HA,1,1 , i adH ] + O(Ω−1 ) = C0 + f2 C1 + O(Ω−1 ).
2c

Since every commutator is traceless, Tr(C0 ) = c(N 2 − 1) and Tr(C1 ) = 0. Concavity of λmin (C0 +
f2 C1 ) follows from the Rayleigh–Ritz variational principle as an infimum of affine functions.
For N = 3, H = diag(0, 1, 2) and L∗heal (γ↓ = 1, γ↑ = 0), solving −i[H, ∆1 ] + L∗heal ( 13 I3 ) = 0
and the diagonal secular condition yields exact rational matrices ∆1 (entries ± 3i , ± 6i ) and ∆2
1 1
1
1
(diagonal (− 18
, 9 , − 18
), off-diagonals 13
24 , 24 ), producing exact rational 8 × 8 operators C0 , C1
whose characteristic polynomial factors as (14). The smaller root of FQ2 = 0 is
(Q )

λmin2 (f2 ) =

53 − 24f2 −

q

DQ2 (f2 )

48

DQ2 (f2 ) := 2376f22 + 1224f2 + 219.

,

Remarkably, 11DQ2 (f2 ) = 6(66f2 + 17)2 + 675 > 0 everywhere, and the exact sum-of-squares
identity
121 DQ2 (f2 ) − (7 − 264f2 )2 = 50 (66f2 + 23)2 ≥ 0
(17)
(Q )

23
23
2
∗
proves λmin2 (f2 ) ≤ 12
11 for all f2 ∈ R, with unique equality at f2 = − 66 where DQ2 (− 66 ) = 81 = 9 .
23
35
23
477
12
12
∗
At f2 = − 66 , the linear branch equals 24 + 66 = 264 > 11 , both FQ1 roots exceed 11 (verified
23 12
12
by FQ1 (− 66
, 11 ) < 0 and vertex > 12
11 ), and all three Fcub roots exceed 11 (Descartes’ sign
23 12
rule on Fcub (− 66
, 11 − z)). Hence κ∗ = 12
11 is the unique global maximum over FPetz . To
establish the complete five-metric reversal (16) across all four polynomial factors, Descartes’
sign rule on Fcub together with vertex and endpoint evaluations of Flin , FQ1 , FQ2 (mechanized
in Lean thm32_n3_complete_five_metric_hierarchy_reversal) certifies that all 8 eigenvalues
9
9 19
19
exceed 10
at HARM (f2 = − 21 , with Fcub (− 21 , 19
20 ) > 0 trapping κHARM ∈ ( 10 , 20 )), exceed 20 at
(Q )

(Q )

4
WY (f2 = − 81 , with λmin2 < 1), and exceed 1 at KMS (f2 = − 14 , with λmin2 < 12
11 ), while κSLD < 5 ;
this is independently cross-certified on the full 8×8 matrices by exact Bunch–Kaufman LDL∗ inertia
brackets in Suite 2 of verify_zero_float.py. Part 3 is certified directly by exact Bunch–Kaufman
LDL∗ inertia of C0 + f2 C1 for H = diag(0, 1, 10) in Suite 3 of verify_zero_float.py.

5

Theorem 3: Exact Three-Regime Mixed-Target Global MLSI
Phase Transition

We now resolve the global MLSI constant for the driven mixed-target reset semigroup L∗Ω (ρ) =
−iΩ[H, ρ] + γ(τ0 − ρ) with
τ0 = (1 − η)

IN
+ η P,
N

η ∈ [0, 1],

diagH (P ) =

IN
.
N

(18)

As |Ω| → ∞, the steady state converges to σ∞ = N1 IN , the relative entropy approaches D∞ (ρ) =
D(ρ∥ INN ) = ln N + Tr(ρ ln ρ), and the local MLSI constant equals αloc (∞) = λmin (H∞ ) = (1 − η2 )γ
(from H∞ (τ0 ) = γ(I + N4η {P − INN , ·}0 ) whose minimum eigenvalue on V⊥,0 —and on Vcross for
N = 2—is (1 − η2 )γ). The exact asymptotic entropy production is [16]
I∞ (ρ) = lim

|Ω|→∞

− Tr L∗Ω (ρ)(ln ρ − ln σΩ )


h

 

= γ Tr(ρ ln ρ) − Tr(τ0 ln ρ) + N Tr ρ τ0 − INN

i

.

(19)
7


Theorem 3 (Exact Three-Regime Mixed-Target Global MLSI Phase Diagram). Let N ≥ 2, η ∈
I∞ (ρ)
glob
M ∥q)
[0, 1], and define αMLSI
(∞) := inf ρ∈D+ (CN )\{IN /N } 2D
and crev (M ) := inf q∈∆◦M \{UM } D(U
D(q∥UM )
∞ (ρ)
1
1
(where UM = ( M
,..., M
)).
1. Exact Spectral-Convexity Classical Reduction: For every ρ ∈ D+ (CN ),
IN
I∞ (ρ) = γ D ρ
N
 


IN
+ (1 − η) D
ρ + η N ⟨ψ|ρ|ψ⟩ − 1 − ⟨ψ| ln(N ρ)|ψ⟩ .
N


(20)

N −1
Writing the spectral decomposition ρ =
r |v ⟩⟨v | with weights wk := |⟨ψ|vk ⟩|2
P
PN −1 k=0 k k k
( k wk = 1), the last term equals k=0 wk (N rk − 1 − ln(N rk )) ≥ mink (N rk − 1 −
ln(N rk )) = N rk∗ − 1 − ln(N rk∗ ). Rotating ρ unitarily so |vk∗ ⟩ 7→ |ψ⟩ preserves D∞ (ρ)
glob
and D( INN ∥ρ) while lowering I∞ (ρ); hence αMLSI
(∞) is attained on classical probability
◦
vectors p = (p0 , p1 , . . . , pN −1 ) ∈ ∆N diagonal with |ψ⟩ as an eigenvector (p0 = rk∗ ).

P

2. Universal Equivalence Criterion: Writing β(η) := (1 − η2 )γ (which equals αloc (∞) for
glob
glob
all N ≥ 3), the bound αMLSI
(∞) ≥ β(η) (equivalently αMLSI
(∞) = αloc (∞) for N ≥ 3) holds
if and only if
η
D(p∥UN ) − D(UN ∥p)
≥ ΛN := sup
.
(21)
1−η
N p0 − 1 − ln(N p0 )
p∈∆◦N
p0 ̸=1/N

3. Sharp Three-Regime Dimensional Phase Transition:
(a) Qubit (N = 2): Λ2 = 0 and ηc (2) = 0. Writing β(η) := (1 − η2 )γ for the universal
glob
N ≥ 3 local rate, one has αMLSI
(∞) ≥ β(η) for every η ∈ [0, 1] (strictly for η > 0,
γ
decreasing smoothly from γ at η = 0 to 2 ln
2 ≈ 0.7213γ at η = 1, while remaining
strictly below the N = 2 local rate αloc (∞) = γ for every η > 0 via the cubic term
− 83 ηε3 in I∞ /γ − 2D∞ ).
(b) Qutrit (N = 3) — Exact Second-Order Landau Phase Transition at ηc (3) = 19 :
Λ3 = 18 and ηc (3) = 19 exactly:
glob
– For 0 ≤ η < 19 : strict sub-local separation αMLSI
(∞) < (1 − η2 )γ, driven by a
1
∗
∗
continuous Landau bifurcation p0 (η) < 3 < p1 (η) converging to ( 31 , 13 , 13 ) as η ↑ 19 .
glob
(∞) = (1 − η2 )γ over all
– For 19 ≤ η ≤ 1: exact local–global coincidence αMLSI
3
ρ ∈ D+ (C ).

(c) Higher Dimensions (N ≥ 4): ΛN = +∞ and ηc (N ) = 1. On the penalty-free
orthogonal slice p0 = N1 (writing pj = NN−1 qj , j = 1, . . . , N − 1),
I∞ (ρ)
=
2D∞ (ρ)


1 1 − η D(UN −1 ∥q)
+
γ,
2
2 D(q∥UN −1 )


(22)

and crev (N − 1) < 1 strictly for every N ≥ 4, proving strict sub-local separation
glob
αMLSI
(∞) ≤


1 1−η
η
+
crev (N − 1) γ < 1 −
γ = αloc (∞)
2
2
2


glob
for every N ≥ 4 and every η ∈ [0, 1), while recovering αMLSI
(∞) = 21 γ at η = 1.

Remark 1 (Exact N = 2 Mixed-Target Local and Global Rate). At N = 2, the Jordan anticommutator {P − 21 I2 , ·}0 ≡ 0 vanishes identically on H0 , so αloc (∞) = γ for all η ∈ [0, 1] (unlike
N ≥ 3, where V⊥,0 ̸= {0} lowers αloc (∞) to (1 − η2 )γ). Since D(U2 ∥p) ≥ D(p∥U2 ) for all p ∈ ∆◦2
I∞ (p)
η
(with equality only at U2 ), (20) immediately gives 2D
≥
1
−
2 γ for all η ∈ [0, 1] (and in
(p)
∞
η
fact at N = 2 the exact infimum is even strictly larger than (1 − 2 )γ, rising from γ at η = 0 to
γ
2 ln 2 ≈ 0.7213γ at η = 1). To unify all N ≥ 2 cleanly, we record in Theorem 3 that Λ2 = 0 (so
Φ2 (p; η) ≥ 0 for every η ∈ [0, 1], with strict excess for η > 0).
8


Proof of Theorem 3. Step 1 (Identity (20) and Criterion (21)). Substituting τ0 = (1 − η) INN +
P −1
ηP into (19) and adding/subtracting ln N yields (20) directly. For any ρ = N
k=0 rk |vk ⟩⟨vk | ∈
P
D+ (CN ) with wk := |⟨ψ|vk ⟩|2 ≥ 0 ( k wk = 1), both D(ρ∥ INN ) and D( INN ∥ρ) depend solely on the
spectrum r = (r0 , . . . , rN −1 ), whereas
N ⟨ψ|ρ|ψ⟩−1−⟨ψ| ln(N ρ)|ψ⟩ =

N
−1
X

wk N rk −1−ln(N rk ) ≥

min


k=0

N rk −1−ln(N rk ) = N rk∗ −1−ln(N rk∗ ).


0≤k≤N −1

Choosing a unitary U mapping |vk∗ ⟩ 7→ |ψ⟩, the rotated state ρ̃ = U ρU † has |ψ⟩ as an eigenvector
with eigenvalue p0 = rk∗ , satisfies D∞ (ρ̃) = D∞ (ρ), and obeys I∞ (ρ̃) ≤ I∞ (ρ). Thus minimizing
I∞ (ρ)/(2D∞ (ρ)) over all ρ ∈ D+ (CN ) reduces exactly to classical probability vectors p ∈ ∆◦N with
|ψ⟩ an eigenstate of eigenvalue p0 .
Set ΦN (p; η) := I∞ (p)/γ − (2 − η)D(p∥UN ). From (20),


ΦN (p; η) = (1 − η) D(UN ∥p) − D(p∥UN ) + η N p0 − 1 − ln(N p0 ) .

(23)

Because N p0 − 1 − ln(N p0 ) ≥ 0 with equality iff p0 = N1 , ΦN (p; η) ≥ 0 holds for all p ∈ ∆◦N if and
only if (21) holds (provided D(UN ∥p) − D(p∥UN ) ≥ 0 whenever p0 = N1 , which holds for N = 2, 3
and fails for N ≥ 4).
Step 2 (Exact Landau Bifurcation in N = 3 at ηc (3) = 19 ). Parameterize ∆◦3 around U3
by p0 = 13 + u, p1 = 13 − u2 + v, p2 = 13 − u2 − v. Along the parabola u = ct2 , v = t, exact Taylor
expansion of (23) yields Φ3 (ct2 , t; η) = A4 (η, c)t4 + A6 (η, c)t6 + O(t8 ) with
A4 (η, c) =


9 2
9η
η−1
c η − cη + c − 2η + 2 =
c−
2
2
2η


2

−

9(η − 1)(9η − 1)
.
8η

9(η−1)(9η−1)
For 0 < η < 19 , setting c∗ (η) = η−1
< 0, proving
2η < 0 makes A4,min (η) = −
8η
glob
Φ3 (c∗ t2 , t; η) < 0 for all small t > 0 and hence αMLSI
(∞) < (1 − η2 )γ (at η = 0, crev (3) ≈
glob
0.961649 < 1 gives αMLSI
(∞) ≈ 0.980825γ < γ). At η = 19 , c∗ = −4 gives A4 ( 19 , −4) = 0 and
A6 ( 91 , −4) = + 808
5 > 0, confirming a continuous second-order bifurcation.
Step 3 (Global Positivity Φ3 (p; 19 ) ≥ 0 on all of ∆◦3 ). Notice D(UN ∥p) − D(p∥UN ) =
P −1
1
1
− N
j=0 (pj + N ) ln(N pj ). Setting xj := 3pj > 0 (x0 + x1 + x2 = 3) and W (x) := 27Φ3 (p; 9 ) gives
the separable functional

W (x0 , x1 , x2 ) = g0 (x0 )+h(x1 )+h(x2 ),

g0 (x) := 3(x−1)−(8x+11) ln x,

h(x) := −8(x+1) ln x.
(24)
On the boundary ∂∆3 (xj → 0+ ), W → +∞, so any global minimum is attained at an interior
Lagrange critical point g0′ (x0 ) = h′ (x1 ) = h′ (x2 ) =: λ, where h′ (x) = −8(ln x + 1 + x1 ) (strictly
increasing on (0, 1), strictly decreasing on (1, ∞), unique maximum h′ (1) = −16) and g0′ (x) =
11
11
′
−8 ln x − 5 − 11
x (strictly increasing on (0, 8 ), strictly decreasing on ( 8 , ∞), with g0 (1) = −16).
3−x0
0
• Case A (x1 = x2 = 3−x
2 ): Direct differentiation of Wsym (x0 ) = g0 (x0 ) + 2h( 2 ) gives
′′
Wsym
(x0 ) =


3(17x20 − 46x0 + 33)
3
2
=
(17x
−
23)
+
32
>0
0
x20 (3 − x0 )2
17x20 (3 − x0 )2

′ (1) = 0, W
for all x0 ∈ (0, 3). Since Wsym (1) = Wsym
sym (x0 ) > 0 for all x0 ̸= 1.

• Case B (x1 < 1 < x2 with h′ (x1 ) = h′ (x2 )): Setting t = x2 /x1 = e2u (u > 0), the relation
ln x2 + x12 = ln x1 + x11 admits the exact explicit parameterization
x1 (u) =

1 − e−2u
sinh u
= e−u
,
2u
u

x2 (u) =
9

e2u − 1
sinh u
= eu
,
2u
u

x1 (u)+x2 (u) =

sinh(2u)
> 2.
u


For u ≥ umax ≈ 0.811066 (where sinh(2u)
≥ 3), x0 + x1 + x2 > 3 trivially. For u ∈ (0, umax ),
u
sinh(2u)
set z(u) := 3 −
∈ (0, 1). Since g0′ is strictly increasing on (0, 11
u
8 ), both roots
11
′
′
x0,L < 1 < 8 < x0,R of g0 (x0 ) = h (x1 (u)) satisfy x0 + x1 + x2 > 3 provided x0,L > z(u),
equivalently
D(u) := h′ (x1 (u)) − g0′ (z(u)) > 0
∀ u ∈ (0, umax ).
4
We prove D(u) > 596
45 u > 0 analytically across the entire interval u ∈ (0, umax ) in four
elementary lines:

(i) By induction (2k + 3)(2k + 2) ≥ 6(k + 1), one has (2k + 1)! ≥ 6k k! for all k ≥ 0, whence
P
P∞ (u2 /6)k
2
2
u2k
u
sinh u
= ∞
= eu /6 and therefore ln sinh
≤ u6 for all u > 0.
k=0 (2k+1)! ≤
k=0
u
k!
u
2

4k(k−1) 2k+1
≥ 0 term-by-term for all u > 0,
k=1 3(2k+1)! u
1
2u
u2
we have x1 (u) = 1−e−2u = u + u coth u ≤ 1 + u + 3 for all u > 0. Combining (i)–(ii)

(ii) Since (1 + u3 ) sinh u − u cosh u =

P∞

yields, for every u > 0,

sinh u
8
4
u2
h (x1 (u)) = 8u − 8 ln
−8−
≥ 8u − u2 − 8 − 8 1 + u +
u
x1 (u)
3
3
′

!

= −16 − 4u2 .

(iii) Conversely, for every w ∈ (0, 1), expanding −8 ln(1 − w) and −11/(1 − w) gives
P
8
8
m
2
g0′ (1−w) = −16− ∞
m=1 (11− m )w < −16−3w−7w (every coefficient 11− m ≥ 3 > 0
for m ≥ 1). For every u ∈ (0, umax ), setting w(u) := sinh(2u)
−2 =
u
4 4
4 2
3 u + 15 u yields
g0′ (z(u)) = g0′ (1 − w(u)) < −16 − 3


4 2
4
4
u + u4 − 7 u2
3
15
3


2

2(2u)2m
m=1 (2m+1)! >

P∞

= −16 − 4u2 −

596 4
u .
45

4
(iv) Subtracting (iii) from (ii) proves D(u) = h′ (x1 (u)) − g0′ (z(u)) > 596
45 u > 0 for every
u ∈ (0, umax ) (independently cross-checked by 540 graded rational interval boxes on
1 4
[ 10
, 5 ] and tail > 250 on [ 45 , umax ) in Suite 4 of verify_zero_float.py).

Thus Case B has no interior critical points on x0 + x1 + x2 = 3, proving W (x) ≥ 0 globally
and hence Φ3 (p; η) ≥ 0 for all η ∈ [ 91 , 1].
Step 4 (Universal Strict Separation for N ≥ 4). Restricting (20) to the penalty-free
slice p0 = N1 (where N p0 − 1 − ln(N p0 ) = 0) with pj = NN−1 qj (q ∈ ∆◦M , M = N − 1 ≥ 3)
M
yields D(p∥UN ) = M
N D(q∥UM ) and D(UN ∥p) = N D(UM ∥q), establishing (22). Choosing the
1
1
ε
1
one-parameter witness qε = ( M + ε, M − M −1 , . . . , M
− Mε−1 ) gives
D(UM ∥qε ) − D(qε ∥UM ) = −

M 3 (M − 2) 3 M 4 (M 2 − 3M + 3) 4
ε +
ε + O(ε5 ),
6(M − 1)2
6(M − 1)3

(25)

which is strictly negative for all small ε > 0 whenever M = N − 1 ≥ 3 (whereas the cubic term
vanishes identically at M = 2, i.e. N = 3). Hence crev (N − 1) < 1 strictly for every N ≥ 4, yielding
strict sub-local separation for every η ∈ [0, 1) and ΛN = +∞, ηc (N ) = 1.

6

Theorem 4: Codimension-2 Finite-Ω Stability and N = 4 Benchmarks

Theorem 4 (Codimension-2 Healing Window and N = 4 Goldilocks Inversion).
1. Codimension2 stability window: For N ≥ 3 and detuned weights (wd , w⊥ ) = ( 12 + δd , 12 + δ⊥ ), the
operator H∞ in (10) has anisotropic block shifts δH∞ = γ diag(0, 12 δd + N 2−1 δ⊥ , (N − 1)δ⊥ ),
which vanish iff δd = δ⊥ = 0. Consequently, any nonzero detuning re-ignites a linear Jordan
slope −κ1 (δd , δ⊥ )|Ω| with κ1 = O(∥δ∥), so whenever the healed asymptotic curvature satisfies
κf (∞) > 0, strictly positive curvature κf (Ω) > 0 is restricted to an O(1/|Ω|) window around
the codimension-2 critical point ( 12 , 12 ).
10


2. N = 4 Goldilocks Petz inversion: For L∗heal in N = 4 with H = diag(0, 1, 2, 3) (γ↓ =
1, γ↑ = 0), H∞ = 2I15 exactly, Tr(C0 ) = 30, Tr(C1 ) = 0, and the five classical Petz metrics
invert even beyond N = 3 with Harmonic dropping strictly below SLD:

κHARM ≈ 1.10085 < κSLD ≈ 1.14826 < κWY ≈ 1.34131 < κBKM ≈ 1.39160 < κKMS ≈ 1.45769 < κ∗ ≈ 1.47
with the Goldilocks optimum attained at f ′′ (1)∗ ≈ −0.30717.
−1/2

−1/2

Proof. Part 1 follows directly from (10) and the linear Jordan slope SJordan = 12 H∞ [δH∞ , i adH ]H∞
O(∥δ∥), which overwhelms the O(1) second-order curvature once |Ω| ≳ C/∥δ∥. Part 2 is certified
by exact 15 × 15 Q(i) perturbation algebra and Bunch–Kaufman LDL∗ inertia in Suite 3 of
115
135
140
verify_zero_float.py (brackets κHARM < 111
100 < κSLD < 100 < κWY < 100 < κBKM < 100 <
146
κKMS < 100
< κ(−61/200)).

7

=

Numerical Benchmarks, Figures, and Three-Layer Verification

Tables 1–3 and Figures 1–2 summarize reproducible benchmarks generated by scripts/reproduce_numerics.py
and scripts/generate_figures.py.
Table 1: Universal CPTP Jordan healing, thermal invariance, and codimension-2 detuning in
N = 3, H = diag(0, 1, 2) (BKM metric, γ = γ↓ + γ↑ = 1). Notice the finite-Ω turnover of the
detuned w⊥ = 0.51 curve from +0.971 at Ω = 20 to −1.214 at Ω = 500, contrasted with exact
asymptotic positivity at (wd , w⊥ ) = ( 12 , 21 ).
Generator configuration (γ↓ , γ↑ ; wd , w⊥ )
Healed pure (1.0, 0.0; 0.50, 0.50)
Healed thermal (0.7, 0.3; 0.50, 0.50)
Healed inverted (0.2, 0.8; 0.50, 0.50)
Detuned (1.0, 0.0; 0.50, 0.51)
Cone-obstructed (1.0, 0.0; 0.50, 0.00)

Ω=5

Ω = 20

Ω = 100

Ω = 500

+0.92770
+1.36891
+1.24381
+0.91949
−1.10956

+0.99401
+1.38780
+1.23588
+0.97099
−7.15457

+0.99975
+1.38990
+1.23526
+0.75235
−39.79751

+0.99999
+1.39000
+1.23524
−1.21418
−203.09367

Table 2: Exact asymptotic Petz curvature κf (∞) = λmin (C0 + f ′′ (1)C1 ) across all five classical
Petz metrics and the Goldilocks optimum (f ′′ (1)∗ , κ∗ ) for L∗heal (γ↓ = 1, γ↑ = 0). At N = 3, H =
23 12
diag(0, 1, 2), (f ′′ (1)∗ , κ∗ ) = (− 66
, 11 ) is exact rational; at H = diag(0, 1, 10), SLD is strictly
negative while BKM, KMS, and Goldilocks are strictly positive.
Model
N = 3, H = (0, 1, 2)
N = 3, H = (0, 1, 4)
N = 3, H = (0, 1, 10)
N = 4, H = (0, 1, 2, 3)

7.1

SLD

WY

BKM

KMS

HARM

f ′′ (1)∗

κ∗

+0.79586
+0.61428
−0.17767
+1.14826

+0.95510
+0.79365
+0.08780
+1.34131

+1.00000
+0.84795
+0.17406
+1.39160

+1.06579
+0.94137
+0.34141
+1.45769

+0.93602
+0.79903
+0.08876
+1.10085

− 23
66

+ 12
11
+1.02135
+0.58514
+1.47265

−0.37524
−0.38338
−0.30717

Three-Layer Machine-Checked Verification Architecture

To guarantee complete mathematical reproducibility without relying on unverified floating-point
heuristics, our MIT repository provides three independent verification layers (all executed in CI):

1. Layer 1 — Standalone Init-only Lean 4.36.0 Formalization (lean/CptpJordanHealingGoldilocksM
32 standalone theorems compiled with lean -DwarningAsError=true (zero sorry, zero
warnings, zero Mathlib, zero Classical.choice), mechanizing the exact cleared-denominator
integer/rational polynomial cores of Theorems 1–4: thermal-invariant cancellation and cone
obstruction (Thms. 1–8), Petz second-order weights, the exact SOS Goldilocks bound (17),
11


(b) Second-Order Affine Petz Law & Goldilocks Metric Inversion

(a) Universal CPTP Jordan Healing (N = 3, H = diag(0, 1, 2))
2

N = 4, H = (0, 1, 2, 3) (max 1.473 at f (1) ≈ − 0.307)
00

N = 3, H = (0, 1, 10) (SLD < 0 < BKM, KMS, Goldilocks)

0
1.5

−2

Asymptotic curvature κf(∞)/γ

BKM entropic Ricci curvature κBKM(Ω)/γ

N = 3, H = (0, 1, 2) (exact max 12
at − 23
)
11
66

−4
−6
−8
−10
−12
−14

Healed thermal (γ ↓ = 0.7, γ ↑ = 0.3): → + 1.390
Healed pure (wd = w ⟂ = 12 ): → + 1.000
Detuned (wd = 0.50, w ⟂ = 0.55): O(|Ω|) turnover
Cone-obstructed (w ⟂ = 0): linear Jordan collapse

5

10

15

20

Driving strength Ω/γ

1.0
Goldilocks (− 23
, 12
66 11 )

0.5

0.0
25

30

35

BKM

WY

HARM

KMS

−0.5

−0.4
−0.3
−0.2
−0.1
Petz second derivative f (1) ∈ [− 12 , 0]

SLD

0.0

00

Figure 1: (a) Exact CPTP Jordan-anomaly cancellation in N = 3, H = diag(0, 1, 2): both pure
and thermal healed generators at (wd , w⊥ ) = ( 12 , 12 ) maintain strictly positive BKM curvature for
all Ω > 0, whereas detuning (w⊥ = 0.55) triggers O(|Ω|) turnover and cone obstruction (w⊥ = 0)
collapses linearly. (b) Universal affine Petz curvature κf (∞) vs. f ′′ (1) ∈ [− 12 , 0] showing the exact
12
rational Goldilocks maximum (− 23
66 , 11 ) in N = 3, metric-sign separation at H = diag(0, 1, 10)
(κSLD < 0 < κBKM < κ∗ ), and N = 4 Harmonic-below-SLD inversion.

Table 3: Left: exact N = 3 second-order Landau transition of global MLSI at ηc (3) = 19 (γ = 1).
Right: penalty-free orthogonal-slice separation constants crev (N − 1) for N ≥ 3 and resulting
upper bounds at η = 0.5 (αloc = 0.75).
η (N = 3)

αloc

αglob

Deficit

p∗0

0.00000
0.04000
0.08000
0.10000
1/9
0.50000

1.000000
0.980000
0.960000
0.950000
0.944444
0.750000

0.980825
0.971989
0.958417
0.949794
0.944444
0.750000

0.019175
0.008011
0.001583
0.000206
0.000000
0.000000

0.25034
0.27439
0.30472
0.32254
0.33333
0.33333

12

Dim. N (M = N − 1)
N = 3 (M = 2)
N = 4 (M = 3)
N = 5 (M = 4)
N = 6 (M = 5)
N = 8 (M = 7)

crev (M )

Slice UB (η = 12 )

1.00000000
0.96164915
0.90941278
0.86374162
0.79295553

0.750000
0.740412
0.727353
0.715935
0.698239


(a) Three-Regime Global MLSI Phase Diagram (N = 2, 3, ≥ 4)

1.04

(b) Continuous Second-Order Landau Bifurcation in N = 3
Minimizer spectrum p * (η) = (p0* , p1* , p2* )

glob
Ratio αMLSI
(∞)/β(η), β(η) = (1 − η2 )γ

0.50
1.02
1.00
0.98
ηc(3) = 19

0.96
N = 2: αglob/β(η)

≥ 1 (ηc = 0, clipped above 1.04)

N = 3: exact transition at ηc(3) = 19

N = 4 slice upper bound (crev(3) = 0.9616)

0.94

N = 6 slice upper bound (crev(5) = 0.8637)

0.2

0.4

0.6

Target purity bias η ∈ [0, 1]

0.8

0.40
0.35
0.30

Critical bias ηc(3) = 19
Orthogonal spike p1* (η)
Target component p0* (η) = ⟨ψ|ρ * |ψ⟩
Orthogonal trough p2* (η)

0.25

N = 5 slice upper bound (crev(4) = 0.9094)

0.0

Exact local
regime
(αglob = αloc)

0.45

1.0

0.00

0.02

0.04

0.06

0.08

0.10

Target purity bias η

0.12

0.14

0.16

Figure 2: (a) Exact three-regime mixed-target global MLSI phase diagram relative to the universal
glob
N ≥ 3 local benchmark β(η) = (1 − η2 )γ: αMLSI
(∞)/β(η) ≥ 1 for all η ∈ [0, 1] in N = 2 (ηc = 0,
1
rising smoothly to ln 2 ≈ 1.443 at η = 1), undergoes a sharp transition to unity at ηc (3) = 19 for
N = 3, and stays strictly below unity on [0, 1) for every N ≥ 4 (ηc (N ) = 1). (b) Continuous
second-order Landau bifurcation of the N = 3 global minimizer spectrum p∗ (η) = (p∗0 , p∗1 , p∗2 )
collapsing onto ( 13 , 13 , 31 ) at ηc (3) = 91 .
dyadic BKM spectrum, and all-four-factor Descartes/quadratic certification of κ∗ = 12
11
and the complete five-metric reversal (16) (Thms. 9–16, 25–28, 31–32), the exact Landau
quartic/sextic bifurcation at ηc (3) = 19 , strict convexity of Wsym , the algebraic core of
4
the global D(u) > 596
45 u proof, and the N ≥ 4 cubic witness (25) (Thms. 17–24), and
codimension-2 detuning (Thms. 29–30). Matrix superoperators, Bunch–Kaufman inertia,
and transcendental interval arithmetic are certified separately in Layer 2.

2. Layer 2 — AST-Audited Zero-Float Exact Q(i) Suite (verify/verify_zero_float.py):
6 exact Gaussian-rational suites audited by Python’s ast module (ZERO_FLOAT_AST_CLEAN,
zero float literals/imports, master_sha256 51a995147bb951a69bc31eec7477988a8932e8b382db342c69509
certifying: (S1) full N = 2, 3, 4 basis-free CPTP superoperators across 4 thermal regimes
and cone obstruction; (S2) exact 8 × 8 C0 , C1 matrices, all 8 dyadic BKM eigenvalues, and
12
exact Goldilocks inertia (7, 1, 0) at (− 23
66 , 11 ); (S3) N = 3, H = diag(0, 1, 10) metric-sign
separation and N = 4 15 × 15 Harmonic-below-SLD inversion; (S4) 540 graded rational
1 4
interval boxes on [ 10
, 5 ] plus analytic tail > 250 on [ 45 , umax ) certifying D(u) > 0, sub-local
1
witness at η = 10 , and N = 4, 5, 6 slice witnesses; (S5) finite-Ω = 100 exact 9 × 9 → 8 × 8
79
70
SLD curvature contrast between healed (> 100
), detuned (< 100
), and cone-obstructed
(< −38); and (S6) strict AST audit.
3. Layer 3 — Reproducible Numerical Benchmarks & Figures (scripts/reproduce_numerics.py,
scripts/generate_figures.py, tests/test_c30.py): Reproduces Tables 1–3, Figures 1–
2, and 6/6 pytest checks.

8

Discussion and Open Directions

Our results reveal two striking design principles for non-equilibrium quantum information geometry
in N ≥ 3:
1. Counter-anisotropy as a general principle for positive curvature: Contrary to the
intuition that isotropic noise maximizes Ricci curvature, isotropic reset triggers catastrophic
−Ω Jordan collapse in every N ≥ 3, whereas deliberate dissipative anisotropy engineered to
13


cancel the non-unital Jordan drift + N4 {Y, ·}0 restores strictly positive curvature uniformly in
Ω. Extending this cancellation principle to non-unbiased Hamiltonians (diagH (P ) ̸= N1 IN )
and multi-partite tensor-product Lindbladians is a natural next step.
2. Non-monotone Petz metric selection and interior Goldilocks optima: In N ≥ 3,
the classical five-metric hierarchy completely breaks down and even the sign of asymptotic
entropic Ricci curvature becomes metric-dependent (Theorem 2(3)). Whether optimal
functional-inequality contraction rates for driven open systems are likewise governed by
interior Petz metrics near f ′′ (1) ≈ − 13 rather than BKM or Harmonic remains an exciting
open question.

References
[1] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244 (1996), 81–96.
[2] A. Lesniewski and M. B. Ruskai, Monotone Riemannian metrics and relative entropy on
noncommutative probability spaces, J. Math. Phys. 40 (1999), 5702–5724.
[3] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[4] E. A. Carlen and J. Maas, Non-commutative calculus, optimal transport and functional
inequalities in dissipative quantum systems, J. Stat. Phys. 178 (2020), 319–378.
[5] N. Datta and C. Rouzé, Relating relative entropy, optimal transport and Fisher information:
a quantum HWI inequality, Ann. Henri Poincaré 21 (2020), 2115–2150.
[6] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups, Comm.
Math. Phys. 401 (2023), 241–274.
[7] M. J. Kastoryano and K. Temme, Quantum logarithmic Sobolev inequalities and rapid mixing,
J. Math. Phys. 54 (2013), 052202.
[8] P. Diaconis and L. Saloff-Coste, Logarithmic Sobolev inequalities for finite Markov chains,
Ann. Appl. Probab. 6 (1996), 695–750.
[9] A. Müller-Hermes, D. Stilck França, and M. M. Wolf, Relative entropy convergence for
depolarizing channels, J. Math. Phys. 57 (2016), 022202.
[10] L. Gao and C. Rouzé, Complete entropic inequalities for quantum Markov chains, Arch.
Ration. Mech. Anal. 245 (2022), 183–238.
[11] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci
curvature bounded below, Adv. Math. 394 (2022), 108129.
[12] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics 169, Springer, New York, 1997.
[13] G. Lindblad, On the generators of quantum dynamical semigroups, Comm. Math. Phys. 48
(1976), 119–130.
[14] V. Gorini, A. Kossakowski, and E. C. G. Sudarshan, Completely positive dynamical semigroups
of N -level systems, J. Math. Phys. 17 (1976), 821–825.
[15] L. Eriksson, Exact BKM entropic Ricci curvature for driven optical Bloch equations and
chiral quantum diodes, AIRR Research Record ARR-2026-4DESMNGY8Z9ZTTED (2026).

14


[16] L. Eriksson, Universal Fréchet–Jordan equivariance, the sharp N = 2 vs. N ≥ 3 entropic curvature dichotomy, Petz monotone-metric classification, and exact N -dimensional
global MLSI phase transition for driven Lindblad semigroups, AIRR Research Record
ARR-2026-2D3BHGCZF59WRBFZ (2026).

15
