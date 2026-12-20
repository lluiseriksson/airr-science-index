# Gauge-Mode Obstructions, Exact DeTurck-Wilson Flow Linearization, and Conditional Ultraviolet Convergence of Gradient-Flow Observables on a 4D Lattice Torus

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5E8SDS6DM8826ABE/](https://airr.science/papers/ARR-2026-5E8SDS6DM8826ABE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5E8SDS6DM8826ABE/ARR-2026-5E8SDS6DM8826ABE-v2.pdf](https://airr.science/papers/ARR-2026-5E8SDS6DM8826ABE/ARR-2026-5E8SDS6DM8826ABE-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5E8SDS6DM8826ABE` (`v2`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice Yang-Mills theory, Wilson gradient flow, DeTurck gauge damping, Hodge decomposition, Lichnerowicz curvature operator, heat kernel, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.05/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265e8sds6dm8826abe.v2](https://n2t.net/ark:/77985/a1arr20265e8sds6dm8826abe.v2)

## How to Cite

> Lluis Eriksson (2026). Gauge-Mode Obstructions, Exact DeTurck-Wilson Flow Linearization, and Conditional Ultraviolet Convergence of Gradient-Flow Observables on a 4D Lattice Torus. AIRR.SCIENCE, ARR-2026-5E8SDS6DM8826ABE (v2). https://airr.science/papers/ARR-2026-5E8SDS6DM8826ABE/

```bibtex
@article{arr_2026_5e8sds6dm8826abe,
  author  = {Lluis Eriksson},
  title   = {{Gauge-Mode Obstructions, Exact DeTurck-Wilson Flow Linearization, and Conditional Ultraviolet Convergence of Gradient-Flow Observables on a 4D Lattice Torus}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5E8SDS6DM8826ABE (v2)},
  url     = {https://airr.science/papers/ARR-2026-5E8SDS6DM8826ABE/},
}
```

## Abstract

We rigorously resolve every mathematical defect, operator-identity failure, and metadata discrepancy documented in the Version 1 retraction erratum of ARR-2026-5E8SDS6DM8826ABE (ai.viXra:2602.0085) for the SU(N) lattice Wilson gradient flow on a finite periodic d-torus Lambda_L = (Z/LZ)^d (d >= 2, L >= 2, N >= 2), establishing exact structural theorems alongside explicit obstructions while keeping all nonlinear ultraviolet (UV) closure claims strictly conditional. First (Theorem 2.1), we establish global well-posedness, exact gauge covariance, Euclidean time-reflection commutation W_tau^(0) o Theta = Theta o W_tau^(0), and action monotonicity d/dtau S_W(V_tau) = -(1/N) sum_{x,mu} ||P_{su(N)}(P_{x,mu}(V_tau))||_HS^2 <= 0 for the unfixed Wilson flow, and prove exact nonlinear gauge equivalence between the alpha_0-damped DeTurck-Wilson flow W_tau^(alpha_0) and W_tau^(0) via dot{Omega}_tau = alpha_0 Lambda(V_tau) Omega_tau, yielding F o W_tau^(alpha_0) = F o W_tau^(0) and osc_e(F o W_tau^(alpha_0)) = osc_e(F o W_tau^(0)) identically for every gauge-invariant observable F and every alpha_0 in R. Second (Theorem 3.1), we compute the exact linearization L^(alpha_0) A_mu = Delta A_mu - (1 - alpha_0) partial_mu(div* A) at U = I_N, obtaining the exact Fourier-Hodge symbol -hat{L}^(alpha_0)(k)_{mu,nu} = lambda(k) delta_{mu,nu} - (1 - alpha_0) z_mu(k) conj(z_nu(k)) with transverse eigenvalue lambda(k) (multiplicity d-1) and longitudinal eigenvalue alpha_0 lambda(k) (multiplicity 1). At alpha_0 = 0, this yields exact kernel dimension dim ker L^(0) = (L^d + d - 1)(N^2 - 1) and an exhaustive case-split refutation of Version 1 Lemma 3.6, while the single-vertex pure-gauge stationary mode ||X_tau^lambda||_{l2}^2 = 2d refutes Version 1 Proposition 3.9 on every torus with L >= 2, d >= 2 (forcing |E| = d L^d <= 2d, a contradiction). Third (Theorem 4.1), at the Feynman-DeTurck point alpha_0 = 1, L^(1) decouples into d(N^2 - 1) scalar torus heat equations with exact l^2 decay p_{2 tau}^{Lambda_L}(0,0) = ((1/L) sum_{m=0}^{L-1} e^{-8 tau sin^2(pi m/L)})^d = (sum_{n in Z} e^{-4 tau} I_{nL}(4 tau))^d <= (min(1, 1/L + sqrt(pi/(32 tau))))^d (whose stationary limit 1/L^d = d/|E| exceeds Version 1's 1/|E| by factor d); conversely, on curved configurations, we prove that the Lichnerowicz curvature coupling 2[F_{mu,nu}, X_nu] is self-adjoint (not skew-adjoint as claimed in Version 1 Lemma 3.6) with strictly positive eigenvalues (explicit SU(2) eigenvalue +4), precluding unconditional Kato domination without small-field curvature bounds. Fourth (Theorem 5.1), we formulate a non-circular conditional RG-Cauchy convergence theorem for flow-observable families on the C*-closure bar{A_t^{Lip}} at fixed volume L and physical flow time t > 0 under three named hypotheses (H-FLOW-OSC), (H-MEAS-DOOB), and (H-SCALE-CONS), while keeping reflection positivity, the t -> 0 limit, Osterwalder-Schrader reconstruction, thermodynamic limit, and mass gap explicitly open. Sixteen finite algebraic, Z[i], Lie-algebraic, and combinatorial theorem cores are kernel-checked in standalone zero-Mathlib Lean 4.36.0 (artifacts/WilsonFlowGaugeObstructions.lean, 0 sorry, 0 warnings), corroborated by an AST-audited zero-float SymPy and 50-digit mpmath suite (artifacts/verify_zero_float.py).

## Full Text

AIRR.SCIENCE

·

ARR-2026-5E8SDS6DM8826ABE v2

[Mathematical Physics]

15 Dec 2026

Gauge-Mode Obstructions, Exact DeTurck–Wilson Flow
Linearization, and Conditional Ultraviolet Convergence
of Gradient-Flow Observables on a 4D Lattice Torus
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

15 December 2026
AIRR Record ARR-2026-5E8SDS6DM8826ABE (Version 2; supersedes ai.viXra:2602.0085)
Abstract
We rigorously resolve every mathematical defect, operator-identity failure, and metadata
discrepancy documented in the Version 1 retraction erratum of ARR-2026-5E8SDS6DM8826ABE
(ai.viXra:2602.0085) for the SU (N ) lattice Wilson gradient flow on a finite periodic d-torus
ΛL = (Z/LZ)d (d ≥ 2, L ≥ 2, N ≥ 2), establishing exact structural theorems alongside explicit
obstructions while keeping all nonlinear ultraviolet (UV) closure claims strictly conditional.
First (Theorem 2.1), we establish global well-posedness, exact gauge covariance, Euclidean
(0)
(0)
d
time-reflection
commutation Wτ ◦ Θ = Θ ◦ Wτ , and action monotonicity dτ
SW (Vτ ) =
P
1
2
− N x,µ ∥Psu(N ) (Px,µ (Vτ ))∥HS ≤ 0 for the unfixed Wilson flow, and prove exact nonlinear gauge
(α )

(0)

equivalence between the α0 -damped DeTurck–Wilson flow Wτ 0 and Wτ via Ω̇τ = α0 Λ(Vτ )Ωτ ,
(α )
(0)
(α )
(0)
yielding F ◦ Wτ 0 = F ◦ Wτ and osce (F ◦ Wτ 0 ) = osce (F ◦ Wτ ) identically for every
gauge-invariant observable F and every α0 ∈ R. Second (Theorem 3.1), we compute the
exact linearization L(α0 ) Aµ = ∆Aµ − (1 − α0 )∂µ (div∗ A) at U ≡ IN , obtaining the exact
(α0 ) (k)
Fourier–Hodge symbol −L[
= λ(k)δ − (1 − α )z (k)z (k) with transverse eigenvalue
µν

µν

0

µ

ν

λ(k) (multiplicity d − 1) and longitudinal eigenvalue α0 λ(k) (multiplicity 1). At α0 = 0,
this yields exact kernel dimension dim ker L(0) = (Ld + d − 1)(N 2 − 1) and an exhaustive
case-split refutation of Version 1 Lemma 3.6, while the single-vertex pure-gauge stationary
mode ∥Xτλ ∥2ℓ2 = 2d refutes Version 1 Proposition 3.9 on every torus with L ≥ 2, d ≥ 2
(forcing |E| = dLd ≤ 2d, a contradiction). Third (Theorem 4.1), at the Feynman–DeTurck
2
point α0 = 1, L(1) decouples into d(N 2 − 1) scalar torus heat equations with exact
p ℓ decay
PL−1 −8τ sin2 (πm/L) d
P
ΛL
1
−4τ
d
−1
p2τ (0, 0) = ( L m=0 e
) = ( n∈Z e
InL (4τ )) ≤ (min(1, L + π/(32τ )))d
d
(whose stationary limit 1/L = d/|E| exceeds Version 1’s 1/|E| by factor d); conversely, on curved
configurations, we prove that the Lichnerowicz curvature coupling 2[Fµν , Xν ] is self-adjoint (not
skew-adjoint as claimed in Version 1 Lemma 3.6) with strictly positive eigenvalues (explicit
SU (2) eigenvalue +4), precluding unconditional Kato domination without small-field curvature
bounds. Fourth (Theorem 5.1), we formulate a non-circular conditional RG–Cauchy convergence
theorem for flow-observable families on the C ∗ -closure ALip
at fixed volume L and physical flow
t
time t > 0 under three named hypotheses (H-FLOW-OSC), (H-MEAS-DOOB), and (H-SCALECONS), while keeping reflection positivity, the t ↓ 0 limit, Osterwalder–Schrader reconstruction,
thermodynamic limit, and mass gap explicitly open. Sixteen finite algebraic, Z[i], Lie-algebraic,
and combinatorial theorem cores are kernel-checked in standalone zero-Mathlib Lean 4.36.0
(artifacts/WilsonFlowGaugeObstructions.lean, 0 sorry, 0 warnings), corroborated by an
AST-audited zero-float SymPy and 50-digit mpmath suite (artifacts/verify_zero_float.py).

1

Introduction and Version 1 Defect Ledger

Lüscher’s lattice Yang–Mills gradient flow (Wilson flow) [7, 8] provides a gauge-covariant,
deter√
ministic smoothing of lattice gauge fields at fixed physical smoothing radius 8t that commutes
1


AIRR.SCIENCE

·

ARR-2026-5E8SDS6DM8826ABE v2

[Mathematical Physics]

15 Dec 2026

with Euclidean time-reflection. In Version 1 of this record (ai.viXra:2602.0085, February 2026),
it was proposed that the variational equation of the unfixed Wilson flow obeys a pointwise scalar
heat-kernel domination inequality (Lemma 3.6 and Lemma 3.8), yielding an unconditional ℓ2 Jacobian
column bound (Proposition 3.9) and squared-oscillation decay (Theorem 3.11) sufficient to close the
RG–Cauchy continuum limit at fixed finite volume and physical flow time t > 0 (Theorem 1.1).
As documented in the July 2026 retraction erratum, Lemma 3.6 Eq. (16) is false already at
the trivial flat configuration U ≡ IN : the unfixed Wilson flow (α0 = 0) leaves every pure-gauge
perturbation stationary, contradicting both a connected scalar graph Laplacian (by kernel dimension)
and a disconnected one (by the 1/|E| stationary bound). Moreover, Version 1’s archive metadata
carried a mismatched earlier draft title and abstract claiming an unconditional universal continuum
limit for Wilson-loop expectations, and its Remark 5.1 contained a circular forward pointer to
ai.viXra:2602.0084 (whose own results depended on the withdrawn Lemma 3.6 and Theorem 1.1).
Version 2 delivers a complete, self-contained mathematical repair:
1. We retain and prove cleanly the surviving structural results (gauge covariance, Euclidean
reflection commutation, action monotonicity) and establish exact nonlinear gauge equivalence
(α )
(0)
between the α0 -damped DeTurck–Wilson flow Wτ 0 and the unfixed Wilson flow Wτ on all
of AL (Theorem 2.1).
2. We derive the exact linearized α0 -damped operator L(α0 ) and its Fourier–Hodge spectrum,
prove the exact kernel dimension (Ld + d − 1)(N 2 − 1) at α0 = 0, and sharpen the refutation
of Version 1 Lemma 3.6 and Proposition 3.9 to every torus with L ≥ 2, d ≥ 2 (Theorem 3.1).
3. We establish the exact closed-form Poisson–Bessel heat kernel and explicit d-dimensional torus
decay bound at the Feynman–DeTurck point α0 = 1, and uncover a second independent
refutation of Version 1 Lemma 3.6 on curved backgrounds: the Lichnerowicz curvature coupling
2[Fµν , Xν ] is self-adjoint with strictly positive eigenvalues (+4 in SU (2)), not skew-adjoint
(Theorem 4.1).
4. We formulate the downstream RG–Cauchy convergence theorem strictly conditionally on
three named hypotheses (H-FLOW-OSC), (H-MEAS-DOOB), and (H-SCALE-CONS) over
at fixed L and t > 0 (Theorem 5.1).
the C ∗ -closure ALip
t
Table 1 records the exact disposition of every Version 1 item.

2

Lattice Wilson Flow and Nonlinear DeTurck Equivalence

Let ΛL = (Z/LZ)d (d ≥ 2, L ≥ 2) be a finite periodic hypercubic lattice with vertex set V = ΛL
(|V | = Ld ), oriented link set E = ΛL × {1, . . . , d} (|E| = dLd ), and plaquette set P (ΛL ). Let
G = SU (N ) (N ≥ 2) with Lie algebra su(N ) = {X ∈ CN ×N : X † = −X, tr X = 0}, equipped with
the bi-invariant Hilbert–Schmidt inner product
⟨X, Y ⟩HS := tr(X † Y ) = − tr(XY ),

∥X∥HS :=

q

tr(X † X).

(1)

The orthogonal projection of any M ∈ CN ×N onto su(N ) is
1
1
Psu(N ) (M ) := (M − M † ) −
tr(M − M † ) IN .
2
2N

(2)

The configuration space is AL := G|E| and the gauge group GL := G|V | acts by (U g )(x, µ) :=
P
g(x) U (x, µ) g(x + µ̂)−1 . With Wilson action SW (U ) := p∈P (ΛL ) (1 − N1 Re tr Up ), let
Px,µ (U ) :=

X

Ux,µ,ν + Ux,µ,−ν

ν̸=µ

2


(3)


·

ARR-2026-5E8SDS6DM8826ABE v2

Version 1 Item

Defect in Version 1

Version 2 Resolution

Status in v2

Lem. 2.2, Prop. 1.3
(Covariance & Θ)

Intact; lacked exact nonlinear
DeTurck α0 -damping equivalence.

Thm. 2.1: rigorous proof of covariance,
reflection commutation, monotonicity,
and exact nonlinear equivalence F ◦
(α )
(0)
Wτ 0 = F ◦ Wτ .

Unconditional

Lem. 3.6 Eq. (16)
(Structure of Lτ )

Omitted
longitudinal
−∂µ (div∗ A) term at U ≡ IN ;
falsely claimed curvature term
AVτ is pointwise skew-adjoint.

Thm. 3.1 & Thm. 4.1(b): exact L(α0 )
Hodge symbol, exhaustive G+ casesplit refutation (dim ker L(0) = (Ld +
d − 1)(N 2 − 1)), and exact self-adjoint
Lichnerowicz +4 witness.

Unconditional
(exact linearization + double
refutation)

Lem. 3.2, Cor. 3.5,
Lem. 3.8, Prop. 3.9

Unfixed flow has stationary
pure-gauge mode ∥Xτλ ∥2ℓ2 = 2d,
forcing |E| ≤ 2d; curved Kato
domination fails.

Thm. 3.1(b) & Thm. 4.1(a): sharp
refutation on all tori L ≥ 2, d ≥ 2;
exact Poisson–Bessel heat kernel and
explicit upper bound at α0 = 1 (stationary limit 1/Ld = d/|E|); Gronwall
small-field bound.

Refutation
&
α0 = 1 linear
bound
unconditional; global
nonlinear open

Thm. 3.11, Thm. 1.1,
Assump. A, Rem. 5.1

Claimed unconditional UV closure and “automatic” Assumption A; circular citation
to 2602.0084; metadata mismatch.

Thm. 5.1: conditional RG–Cauchy
convergence on ALip
at fixed L, t >
t
0 under (H-FLOW-OSC), (H-MEASDOOB), (H-SCALE-CONS); metadata and circular citation resolved.

Conditional (RP,
t ↓ 0, OS, L → ∞,
gap open)

AIRR.SCIENCE

[Mathematical Physics]

15 Dec 2026

Table 1: Complete defect-by-defect resolution ledger from Version 1 (ai.viXra:2602.0085) to
Version 2.
be the sum of the 2(d − 1) oriented plaquette holonomies starting along (x, µ), where Ux,µ,ν =
U (x, µ)U (x + µ̂, ν)U (x + ν̂, µ)† U (x, ν)† and Ux,µ,−ν = U (x, µ)U (x + µ̂ − ν̂, ν)† U (x − ν̂, µ)† U (x −
d
S (esX U ) = − N1 Re tr(XPx,µ (U )) =
ν̂, ν). Differentiating SW (esX U ) along link (x, µ) gives ds
s=0 W
⟨X, N1 Psu(N ) (Px,µ (U ))⟩HS , so the Riemannian gradient is ∇x,µ SW (U ) = N1 Psu(N ) (Px,µ (U )).
Define the site-reflection operator Θ : AL → AL across the x1 = 0 hyperplane by
(ΘU )(x, 1) := U (θx − 1̂, 1)† ,

(ΘU )(x, µ) := U (θx, µ)

(µ ≥ 2),

(4)

where θ(x1 , x2 , . . . , xd ) := (−x1 mod L, x2 , . . . , xd ).
Theorem 2.1 (Structural Properties and Exact Nonlinear DeTurck Equivalence). Let Λ(V ) : V 7→
(Λ(V )(x))x∈ΛL ∈ su(N )|V | be any smooth map on AL (in particular, the nonlinear lattice DeTurck
generator
ΛDT (V )(x) := −

d
X

Psu(N ) V (x, ν) − V (x − ν̂, ν) ∈ su(N )

(5)


ν=1

vanishing at V ≡ IN ). For every α0 ∈ R, consider the α0 -damped DeTurck–Wilson flow ODE on
AL :
V̇τ (x, µ) = −Psu(N ) Px,µ (Vτ ) Vτ (x, µ) + α0 Λ(Vτ )(x) Vτ (x, µ) − Vτ (x, µ) Λ(Vτ )(x + µ̂) ,


(6)

(α )

with initial condition V0 = U ∈ AL , and denote its flow map by Wτ 0 (U ) := Vτ .
(a) Global Flow, Gauge Covariance, Reflection Commutation, and Action Monotonic(α )
ity. For every α0 ∈ R, (6) defines a smooth global diffeomorphism Wτ 0 : AL → AL for all
(0)
τ ∈ R. At α0 = 0 (the unfixed Wilson flow), Wτ is gauge-covariant, commutes with Euclidean
time-reflection, and decreases SW monotonically:
g

Wτ(0) (U g ) = Wτ(0) (U )

∀g ∈ GL ,


Wτ(0) (ΘU ) = Θ Wτ(0) (U ) ,

d
1 X
2
SW Wτ(0) (U ) = −
P
(Px,µ (Vτ )) HS ≤ 0.
dτ
N (x,µ)∈E su(N )

3

(7)
(8)
(9)


AIRR.SCIENCE

·

ARR-2026-5E8SDS6DM8826ABE v2

(α )

[Mathematical Physics]

15 Dec 2026

(0)

(b) Exact Nonlinear Gauge Equivalence of Wτ 0 and Wτ . For any U ∈ AL and α0 ∈ R,
(α )
let Vτ = Wτ 0 (U ) and let Ωτ : ΛL → G be the unique global solution of the linear vertex ODE
Ω̇τ (x) = α0 Λ(Vτ )(x) Ωτ (x),

Ω0 (x) = IN

(x ∈ ΛL ).

(10)
(0)

Then Ṽτ (x, µ) := Ωτ (x)−1 Vτ (x, µ) Ωτ (x + µ̂) solves (6) at α0 = 0 with Ṽ0 = U , i.e., Wτ (U ) =
(α )

Ω−1
τ

. Consequently, for every gauge-invariant function F : AL → C, every α0 ∈ R,
Wτ 0 (U )
every τ ∈ R, and every link e ∈ E:
F ◦ Wτ(α0 ) = F ◦ Wτ(0) ,

osce F ◦ Wτ(α0 ) = osce F ◦ Wτ(0) ,


SW Wτ(α0 ) (U ) = SW Wτ(0) (U ) .


(11)


Proof. Part (a). The right-hand side of (6) is a smooth tangent vector field on the compact manifold
AL because both −Psu(N ) (Px,µ (V )) ∈ su(N ) and Λ(V )(x) − V (x, µ)Λ(V )(x + µ̂)V (x, µ)−1 ∈ su(N )
lie in su(N ), so right-multiplication by V (x, µ) lies in TV (x,µ) G. Global existence, uniqueness,
and smoothness follow by Picard–Lindelöf on compact manifolds. At α0 = 0, Px,µ (U g ) =
g(x)Px,µ (U )g(x)−1 , and since Psu(N ) commutes with conjugation by g(x) ∈ SU (N ), (Vτ )g solves
the same ODE with initial datum U g , proving (7). Under Θ in (4), every plaquette starting along
(x, µ) maps to its reflected plaquette with opposite orientation for µ = 1 (since U (θx − 1̂, 1)†
d
reverses direction) and matching orientation for µ ≥ 2; checking dτ
(U † ) = −U † U̇ U † shows
d
Θ(Vτ ) satisfies the α0 = 0 ODE with initial datum ΘU , proving (8). Finally, dτ
SW (Vτ ) =
P
P
1
−1 ⟩
2 ≤ 0.
⟨∇
S
(V
),
V̇
(x,
µ)V
(x,
µ)
=
−
∥P
(P
(V
))∥
x,µ
τ
τ
τ
x,µ
τ
W
HS
su(N
)
x,µ
x,µ
HS
N
Part (b). Because α0 Λ(Vτ )(x) ∈ su(N ) is smooth in τ , (10) has a unique global solution Ωτ (x) ∈
d
SU (N ) satisfying dτ
(Ωτ (x)−1 ) = −Ωτ (x)−1 Ω̇τ (x)Ωτ (x)−1 = −α0 Ωτ (x)−1 Λ(Vτ )(x). Differentiating
−1
Ṽτ (x, µ) = Ωτ (x) Vτ (x, µ)Ωτ (x + µ̂) yields
Ṽ˙ τ (x, µ) = −α0 Ωτ (x)−1 Λ(Vτ )(x)Vτ (x, µ)Ωτ (x + µ̂)
− Ωτ (x)−1 Psu(N ) (Px,µ (Vτ ))Vτ (x, µ)Ωτ (x + µ̂)
+ α0 Ωτ (x)−1 Λ(Vτ )(x)Vτ (x, µ) − Vτ (x, µ)Λ(Vτ )(x + µ̂) Ωτ (x + µ̂)


+ α0 Ωτ (x)−1 Vτ (x, µ)Λ(Vτ )(x + µ̂)Ωτ (x + µ̂).

(12)

All four α0 terms cancel identically (formalized algebraically in Lean 4 Theorem 13), leaving


Ṽ˙ τ (x, µ) = −Ωτ (x)−1 Psu(N ) Px,µ (Vτ ) Ωτ (x) Ṽτ (x, µ) = −Psu(N ) Px,µ (Ṽτ ) Ṽτ (x, µ),
(0)

by gauge covariance of Px,µ and Psu(N ) . Since Ṽ0 = U , uniqueness gives Ṽτ = Wτ (U ). Gauge
invariance of F and SW then immediately yields (11).

3

Exact Linearization, Hodge Spectrum, and Refutation of Version 1 Lemma 3.6 and Proposition 3.9

Define the forward difference (∂µ f )(x) := f (x + µ̂) − f (x), backward difference (∂µ∗ f )(x) := f (x) −
P
f (x − µ̂), discrete divergence (div∗ A)(x) := dν=1 ∂ν∗ Aν (x), and standard periodic discrete Laplacian
Pd
P
(∆f )(x) := ν=1 (f (x + ν̂) + f (x − ν̂) − 2f (x)) = dν=1 ∂ν∗ ∂ν f (x) on ΛL = (Z/LZ)d .
Theorem 3.1 (Exact α0 -Damped Linearization and Exhaustive Refutation of Version 1). Let d ≥ 2,
L ≥ 2, and N ≥ 2, and consider the α0 -damped DeTurck–Wilson flow (6) with Λ = ΛDT from (5)
linearized around the trivial flat fixed point U ≡ IN via Vτ (x, µ) = exp(ϵAµ (τ, x)) (Aµ (τ, x) ∈ su(N )).
(a) Exact Linearized Operator and Fourier–Hodge Spectrum. To order O(ϵ), A solves
∂τ Aµ (x) = L(α0 ) A µ (x) := (∆Aµ )(x) − (1 − α0 ) ∂µ (div∗ A)(x).


4

(13)


AIRR.SCIENCE

·

ARR-2026-5E8SDS6DM8826ABE v2

Under the discrete Fourier transform Aµ (x) = L−d

P

bL
k∈Λ
(k)|2 =

[Mathematical Physics]

15 Dec 2026

b = 2π (Z/LZ)d ,
Âµ (k)eik·x with Λ
L
L

d
2
setting zµ (k) := eikµ − 1 and λ(k) :=
µ=1 |zµ
µ=1 4 sin (kµ /2), the positivesemidefinite symbol of −L(α0 ) on each su(N ) color channel is the d × d Hermitian matrix

Pd

P

[
(α0 ) (k)
−L
= λ(k) δµν − (1 − α0 ) zµ (k)zν (k).
µν

(14)


[
b \ {0}, the exact eigenvalues of −L
(α0 ) (k) are λ(k) with multiplicity d − 1
For every k ∈ Λ
L
(transverse subspace v ⊥ z(k)) and α0 λ(k) with multiplicity 1 (longitudinal pure-gauge direction
v = z(k)); at k = 0, the eigenvalue 0 has multiplicity d.
(b) Exact Kernel Dimension and Exhaustive Refutation of Version 1 Lemma 3.6. At
α0 = 0 (the unfixed Wilson flow),
dim ker L(0) = (Ld + d − 1)(N 2 − 1) > N 2 − 1.

(15)

Consequently, Version 1 Lemma 3.6 Eq. (16) (asserting L(0) = ∆a + AIN = ∆a for a symmetric
P
nonnegative-weight graph Laplacian (∆a X)(e) = e′ ∼e ae,e′ (X(e′ ) − X(e)) on the link graph
Gk ) fails exhaustively on every torus with L ≥ 2, d ≥ 2:
• Case 1 (G+ := {ae,e′ > 0} connected): dim ker ∆a = N 2 − 1, strictly smaller than (15).
• Case 2 (G+ disconnected): The comparison Markov semigroup Pτ = eτ ∆a is reducible,
so p2τ (e0 , e0 ) → 1/|C(e0 )| > 1/|E| as τ → ∞, refuting Version 1 Corollary 3.5 and
Proposition 3.9’s single global stationary term 1/|E|.
(c) Direct Refutation of Version 1 Proposition 3.9 on Every Torus. Fix any site
x0 ∈ ΛL and unit T ∈ su(N ) (∥T ∥HS = 1), and set λ(x) := δx,x0 T and X0λ (x, µ) := (∂µ λ)(x).
Then X0λ is supported on the 2d links incident to x0 with ∥X0λ (e)∥HS = 1 on each, and
satisfies L(0) X0λ = 0, so Xτλ ≡ X0λ has ∥Xτλ ∥2ℓ2 = 2d for all τ ≥ 0. Applying Version 1
Proposition 3.9 q
via linearity and the triangle inequality over its 2d single-link summands
√
forces 2d ≤ 2d Cjac (τ + 1)−2 + |E|−1 for all τ ≥ 0; taking τ → ∞ yields |E| = dLd ≤ 2d,
contradicting dLd ≥ 4d > 2d for every L ≥ 2 and d ≥ 2.
Proof. Part (a). Expanding Ux,µ,ν and Ux,µ,−ν around IN to O(ϵ) yields
Ux,µ,ν = IN + ϵ Aµ (x) + Aν (x + µ̂) − Aµ (x + ν̂) − Aν (x) + O(ϵ2 ),


Ux,µ,−ν = IN + ϵ Aµ (x) − Aν (x + µ̂ − ν̂) − Aµ (x − ν̂) + Aν (x − ν̂) + O(ϵ2 ).


Adding the two plaquettes gives
2Aµ (x) − Aµ (x + ν̂) − Aµ (x − ν̂)


+ (Aν (x + µ̂) − Aν (x + µ̂ − ν̂)) − (Aν (x) − Aν (x − ν̂)) = −∆ν Aµ (x) + ∂µ ∂ν∗ Aν (x).


For ν = µ, −∆µ Aµ (x) + ∂µ ∂µ∗ Aµ (x) = 0 identically; hence summing over ν =
̸ µ equals summing
∗
ϵA
over all ν = 1, . . . , d, giving Psu(N ) (Px,µ (e )) = ϵ(−∆Aµ (x) + ∂µ (div A)(x)) + O(ϵ2 ). Similarly,
P
ΛDT (eϵA )(x) = −ϵ dν=1 ∂ν∗ Aν (x) + O(ϵ2 ) = −ϵ(div∗ A)(x) + O(ϵ2 ), so
α0 ΛDT (x)V (x, µ) − V (x, µ)ΛDT (x + µ̂) = −ϵα0 ∂µ ΛDT (x) + O(ϵ2 ) = +ϵα0 ∂µ (div∗ A)(x) + O(ϵ2 ).


Combining both terms in (6) yields (13). Taking the discrete Fourier transform uses ∂d
µ f (k) =
−ik
d
d
∗
ν
ˆ
ˆ
ˆ
ˆ
zµ (k)f (k), ∂ν f (k) = (1 − e
)f (k) = −zν (k)f (k), and ∆f (k) = −λ(k)f (k), producing (14). Since
z(k)† z(k) = λ(k), the rank-1 perturbation z(k)z(k)† acts as λ(k) on Cz(k) and 0 on z(k)⊥ , yielding
the exact eigenvalues α0 λ(k) and λ(k) (kernel-checked over Z[i]d in Lean 4 Theorems 1–5).
Parts (b)–(c). At α0 = 0, every k ̸= 0 (Ld − 1 momenta) contributes 1 longitudinal zero mode
and k = 0 contributes d zero modes per su(N ) generator, giving dim ker L(0) = (Ld − 1 + d)(N 2 − 1).
Both cases of the G+ dichotomy follow immediately (Lean 4 Theorems 6–7). For X0λ = ∂λ with
P
λ(x) = δx,x0 T , div∗ (∂λ) = ν ∂ν∗ ∂ν λ = ∆λ, so L(0) X0λ = ∆(∂λ) − ∂(∆λ) = 0. The remaining
algebra in Part (c) is immediate since |E| = dLd ≥ 4d > 2d (Lean 4 Theorems 8–9).
5


AIRR.SCIENCE

4

·

ARR-2026-5E8SDS6DM8826ABE v2

[Mathematical Physics]

15 Dec 2026

Feynman–DeTurck Heat Kernel at α0 = 1 and Curved-Background
Lichnerowicz Obstruction

Setting α0 = 1 in (13) eliminates the longitudinal obstruction completely around U ≡ IN , yielding an
exact decoupled torus heat equation; however, on curved backgrounds Vτ ̸≡ IN , a second structural
obstruction appears.
Theorem 4.1 (Exact α0 = 1 Torus Heat Kernel and Lichnerowicz Curvature Obstruction). (a)
Exact Linearized Feynman–DeTurck Decay (α0 = 1). At α0 = 1, L(1) = ∆ ⊗ Id ⊗ Isu(N )
decouples the d link directions and N 2 − 1 color channels. For any single-link perturba(1)
(1)
tion X0 (e) = δe,e0 T (∥T ∥HS = 1), the linearized flow Xτ = eτ L X0 satisfies the exact
Poisson–Bessel ℓ2 identity
X

L
∥Xτ(1) (e)∥2HS = pΛ
2τ (0, 0) =

e∈E

X
1 L−1
2
e−8τ sin (πm/L)
L m=0

!d

d



=

X

e−4τ InL (4τ ) ,

(16)

n∈Z

and the completely explicit, L-uniform elementary upper bound (valid for all L ≥ 2, d ≥ 1,
τ > 0):
r
d


2d−1
π d/2
1
π
ΛL
d−1
+
.
(17)
≤ d +2
p2τ (0, 0) ≤ min 1,
L
32τ
L
32τ
(1)

In particular, as τ → ∞, e ∥Xτ (e)∥2HS → 1/Ld = d/|E| (strictly larger by factor d than
Version 1’s global connected stationary term 1/|E|).
P

(b) Curved-Background Lichnerowicz Self-Adjointness and Positive Eigenvalue Witness. Around a curved background with antisymmetric field strength Fµν = −Fνµ ∈ su(N ),
the continuum/small-spacing linearization of the α0 = 1 DeTurck–Wilson flow is ∂τ Xµ =
P
−(D† DX)µ + 2 ν [Fµν , Xν ] (where −D† D = D2 ≤ 0 is the covariant Bochner Laplacian,
plus higher lattice-spacing corrections). Contrary to Version 1 Lemma 3.6’s assertion that
the local commutator term AVτ is pointwise skew-adjoint, the Lichnerowicz curvature operator
P
P
(TF X)µ := ν [Fµν , Xν ] is strictly self-adjoint with respect to µ ⟨Yµ , Xµ ⟩HS :
d
X

Yµ , (TF X)µ HS =

µ=1

d
X

(TF Y )µ , Xµ HS .

(18)

µ=1

For G = SU (2) in d ≥ 2 with F12 = −F21 = iσ3 (and all other Fµν = 0), the 6 × 6
operator 2TF on su(2)2 has exact spectrum {−4, −4, 0, 0, +4, +4}, attained at the eigenvector
(X1 , X2 ) = (iσ1 , iσ2 ) with 2TF (X) = +4X and ⟨X, 2TF X⟩HS = +16 > 0. Consequently,
on curved configurations the pointwise Kato domination |Xτ (e)| ≤ R(Pτ |X0 |)(e) of Version 1
Lemma 3.8 fails without an exponential Gronwall factor exp Ccurv 0τ supp ∥Vs,p − IN ∥HS ds
controlled by small-field curvature decay.
(1)

Proof. Part (a). Because L(1) = ∆ ⊗ Id ⊗ Isu(N ) , Xτ stays supported on the Ld links of the
L
same orientation µ0 as e0 , evolving by the scalar heat kernel pΛ
τ (x, x0 ). By symmetry and the
P
Z/LZ
ΛL
2
Λ
L
semigroup property, x∈ΛL pτ (x, x0 ) = p2τ (0, 0), which factorizes as (p2τ (0, 0))d . Fourier
2

−8τ sin (πm/L) , while wrapping the exact 1D Z heat
diagonalization gives p2τ (0, 0) = L1 L−1
m=0 e
P
kernel pZ2τ (0, n) = e−4τ In (4τ ) by Poisson summation gives n∈Z e−4τ InL (4τ ), proving (16). For (17),
Z/LZ
note p2τ (0, 0) ≤ 1, while Jordan’s inequality sin(πu) ≥ 2u on u ∈ [0, 1/2] and symmetry m ↔ L−m
give
Z/LZ

P

⌊L/2⌋

∞
X
1 L−1
1
2 X −32τ (m/L)2
1
1
2
2
e−8τ sin (πm/L) ≤ +
e
≤ +2
e−32τ u du = +
L m=0
L L m=1
L
L
0

Z

6

r

π
,
32τ


AIRR.SCIENCE

·

ARR-2026-5E8SDS6DM8826ABE v2

[Mathematical Physics]

15 Dec 2026

2

since u 7→ e−32τ u is strictly decreasing on [0, ∞). Applying (a + b)d ≤ 2d−1 (ad + bd ) yields (17).
Sending τ → ∞ kills all m ̸= 0 terms, leaving L−d = d/(dLd ) = d/|E| (Lean 4 Theorem 14).
Part (b). By Ad-invariance of ⟨·, ·⟩HS on su(N ), ⟨Yµ , [Fµν , Xν ]⟩HS = −⟨[Fµν , Yµ ], Xν ⟩HS =
⟨[Fνµ , Yµ ], Xν ⟩HS using Fνµ = −Fµν ; relabeling (µ, ν) ↔ (ν, µ) proves (18) (kernel-checked for su(2)
in Lean 4 Theorems 10–11). For F12 = iσ3 , X1 = iσ1 , X2 = iσ2 , we have [iσ3 , iσ2 ] = −[σ3 , σ2 ] =
2iσ1 = 2X1 and [−iσ3 , iσ1 ] = [σ3 , σ1 ] = 2iσ2 = 2X2 , so 2TF (X) = +4X and ⟨X, 2TF X⟩HS =
4(∥X1 ∥2HS + ∥X2 ∥2HS ) = 16 > 0 (Lean 4 Theorem 12).

5

Conditional RG–Cauchy Convergence at Fixed Volume and Flow
Time

Fix a physical torus side length Lphys > 0, a physical flow time t > 0, and an RG refinement
4
sequence ak := a0 L−k
RG (LRG ≥ 2, k ≥ 1) with lattice torus Λk of |Ek | = 4(Lphys /ak ) links and
2
2
2k
|E
|
lattice flow time τk := t/ak = (t/a0 )LRG . Equip Ak = G k with the normalized product metric
P
dk (U, U ′ )2 := |Ek |−1 e∈Ek dG (U (e), U ′ (e))2 and Lipschitz seminorm Lipk (Fk ) := supU ̸=U ′ |Fk (U ) −
Fk (U ′ )|/dk (U, U ′ ).
Definition 5.1 (Flow-Observable Algebra and Lipschitz Subalgebra). Let At be the C ∗ -algebra
of sequences F = (Fk )k≥1 of bounded gauge-invariant measurable functions Fk : Ak → C with
norm ∥F ∥∞ := supk≥1 ∥Fk ∥∞ , and let ALip
:= {F ∈ At : ∥F ∥Lip := supk≥1 Lipk (Fk ) < ∞} with
t
|||F ||| := ∥F ∥∞ + ∥F ∥Lip . Denote by ALip
⊂ At the ∥ · ∥∞ -closure of ALip
in At .
t
t
Let (µk )k≥1 be a sequence of gauge-invariant, Euclidean- and Θ-invariant Rlattice probability
measures on Ak (at bare coupling g0 ∈ (0, g∗ ]) with expectations ωk (G) := Ak G dµk , and let
qk+1,k : Ak+1 → Ak be a gauge-covariant one-step coarsening map. We isolate the three exact
hypotheses required for UV convergence:
Hypothesis 5.1 (Nonlinear Damped-Flow Oscillation Decay, (H-FLOW-OSC)). There exists
Cflow < ∞ (depending on t, N, Lphys , a0 , independent of k) such that for every F ∈ ALip
and all
t
k ≥ 1,
X
X
2
2
−4k
osce Fk ◦ Wτ(0)
=
osce Fk ◦ Wτ(1)
≤ Cflow Lipk (Fk )2 LRG
.
(19)
k
k
e∈Ek

e∈Ek

Hypothesis 5.2 (One-Step Measure-Change Doob Bound, (H-MEAS-DOOB)). There exists Cmeas <
∞ (independent of k) such that for every bounded gauge-invariant G : Ak → C,
1/2


Z
Ak+1

(G ◦ qk+1,k ) dµk+1 −

Z
Ak

G dµk ≤ Cmeas 

X

osce (G)2 

.

(20)

e∈Ek

Hypothesis 5.3 (Observable Scale-Consistency, (H-SCALE-CONS)). There exists Csc < ∞ (independent of k) such that for every F ∈ ALip
and all k ≥ 1,
t
Z

−2k
Fk+1 ◦ Wτ(0)
− Fk ◦ Wτ(0)
◦ qk+1,k dµk+1 ≤ Csc |||F ||| LRG
.
k+1
k


Ak+1

(21)

Theorem 5.1 (Conditional UV Convergence of Gradient-Flow Observable Families). Assume
Hypotheses 5.1,
√ 5.2, and 5.3 hold at fixed finite volume Lphys > 0 and physical flow time t > 0. Set
Ct := Cmeas Cflow + Csc . Then:
(0)

L
(a) For every F ∈ ALip
t , the sequence ωk (Fk ◦ Wτk ) is Cauchy and converges to a limit ωt (F ) :=
(0)
limk→∞ ωk (Fk ◦ Wτk ) with explicit geometric tail bound

ωk (Fk ◦ Wτ(0)
) − ωtL (F ) ≤
k

Ct L2RG
4
−2k
|||F ||| LRG
≤ Ct |||F ||| L−2k
RG .
2
3
LRG − 1
7

(22)


·

AIRR.SCIENCE

ARR-2026-5E8SDS6DM8826ABE v2

[Mathematical Physics]

15 Dec 2026

(b) The linear functional ωtL extends uniquely by ∥·∥∞ -continuity from ALip
to a positive, normalized
t
(|ωtL (F )| ≤ ∥F ∥∞ , ωtL (1) = 1, ωtL (F ∗ F ) ≥ 0), gauge-invariant, Euclidean-covariant state on
the C ∗ -algebra ALip
t .
(c) By Theorem 2.1(a) (8), for every F ∈ ALip
with ΘF := (ΘFk )k≥1 ∈ ALip
t
t ,
ωtL (ΘF )∗ F = lim ωk


k→∞

Θ(Fk ◦ Wτ(0)
)
k

∗

· Fk ◦ Wτ(0)
k

(0)


(23)

.
(0)

Proof. Part (a). For any F ∈ ALip
t , splitting ωk+1 (Fk+1 ◦ Wτk+1 ) − ωk (Fk ◦ Wτk ) by adding and
R
(0)
(0)
subtracting Ak+1 (Fk ◦ Wτk ◦ qk+1,k ) dµk+1 and applying (21), (20) (with G = Fk ◦ Wτk ), and (19)
gives
−2k
ωk+1 (Fk+1 ◦ Wτ(0)
) − ωk (Fk ◦ Wτ(0)
) ≤ Csc |||F ||| L−2k
RG + Cmeas Cflow Lipk (Fk ) LRG
k+1
k

p

−2k
≤ Ct |||F ||| LRG
.

Summing the geometric tail

L2RG
L2RG
−2j
−2k
4
j=k LRG = L2 −1 LRG (Lean 4 Theorem 15, with L2 −1 ≤ 3 since

P∞

RG

RG

LRG ≥ 2) proves Cauchy convergence and (22).
(0)
Part (b). For every F ∈ ALip
and k ≥ 1, |ωk (Fk ◦ Wτk )| ≤ ∥Fk ∥∞ ≤ ∥F ∥∞ , ωk (1) = 1, and
t
R
(0)
(0)
ωk ((Fk∗ Fk ) ◦ Wτk ) = |Fk (Wτk (U ))|2 dµk (U ) ≥ 0. Passing to k → ∞ preserves |ωtL (F )| ≤ ∥F ∥∞ ,
normalization, positivity, gauge invariance, and Euclidean covariance on ALip
t ; uniform boundedness
by ∥ · ∥∞ ensures a unique continuous extension to the C ∗ -closure ALip
preserving all four properties
t
(0)

(and limk→∞ ωk (Fk ◦ Wτk ) = ωtL (F ) holds for all F ∈ ALip
by an ϵ/3 approximation).
t
(0)
(0)
(0)
(0)
Part (c). Because Wτk ◦ Θ = Θ ◦ Wτk , (ΘFk ) ◦ Wτk = Θ(Fk ◦ Wτk ) identically at every scale
k; taking k → ∞ yields (23).

6

Formal Lean 4.36.0 and 50-Digit Zero-Float Verification

6.1

Standalone Zero-Mathlib Lean 4.36.0 Core

The artifact artifacts/WilsonFlowGaugeObstructions.lean compiles cleanly under lean
-DwarningAsError=true (Lean 4.36.0, zero external dependencies, 0 sorry, 0 warnings, standard
axioms [propext, Classical.choice, Quot.sound] only). It machine-checks 16 finite algebraic,
Z[i], Lie-algebraic, and combinatorial theorem cores:
hermitian_symbol_diag_real,
• Exact α0 -damped Fourier–Hodge symbol (Theorems 1–5):
longitudinal_eigenvector_exact,
longitudinal_unfixed_kernel,
transverse_eigenvector_exact, feynman_deturck_exact_decoupling.
• Kernel
dimension
and
Version
1
refutations
(Theorems
6–9):
unfixed_kernel_dim_strictly_exceeds_connected, disconnected_stationary_strictly_exceeds_global,
prop39_torus_contradiction, single_vertex_pure_gauge_contradicts_inv_E.
• Lichnerowicz self-adjointness and +4 witness (Theorems 10–12, where ⟨u, v⟩HS = 2 dot(u, v) in the
basis iσa , so dot = 4 corresponds to ⟨X, 2TF X⟩HS = 16): su2_bracket_antisym_and_adinvariant,
lichnerowicz_coupling_self_adjoint, lichnerowicz_positive_eigenvalue_witness.
• DeTurck cancellation, stationary ratio, and RG–Cauchy scaling (Theorems 13–16):
deturck_gauge_velocity_cancellation,
feynman_stationary_exceeds_global_by_d,
rg_cauchy_geometric_tail_identity, four_d_flow_time_volume_scaling.

Scope boundary: Theorems 7, 9, 13, 14, and 16 encode minimal integer-arithmetic cores, whereas
Theorems 1–6, 8, 10–12, and 15 formalize substantive Z[i]-symbol, su(2)-Lie-bracket self-adjointness,
kernel-dimension, and geometric-tail proofs; all nonlinear ODE, Poisson-summation, and C ∗ -algebraic
arguments are proved analytically in Sections 2–5 and corroborated in verify_zero_float.py.
8


AIRR.SCIENCE

6.2

·

ARR-2026-5E8SDS6DM8826ABE v2

[Mathematical Physics]

15 Dec 2026

AST-Audited Zero-Float SymPy and 50-Digit mpmath Verification

The script artifacts/verify_zero_float.py passes an automated AST audit rejecting every
Python float literal and float() call, executing all symbolic identities in SymPy and all numerical
checks at 50 working decimal digits in mpmath. Key audited outputs are summarized in Table 2.
Theorem / Check

Exact Target

Thm. 2.1(b): Nonlinear SU (2) RK4 on (Z/2Z)2
(τ = 14 )

Wτ (U ) = Ω−1
τ · Wτ (U )

Thm. 2.1(b): Action equality & monotonicity

SW (Wτ ) = SW (Wτ ) < SW (U )

Thm. 2.1(a):
commutation

Wτ (U g ) = Wτ (U )g , Wτ Θ =
(0)
ΘWτ
Exact
Fourier–Hodge
match;
dim ker(α0 = 0) = 10 (SU (2): 30
vs. 3)
L(0) X λ = 0, ∥X λ ∥2ℓ2 = 2d < |E|

err ≤ 7.08 × 10−51 / 1.32 ×
10−52

Spectral sum = Bessel sum ≤ eq. (17)

PB err ≤ 6.68 × 10−52

Gauge

covariance

&

Θ-

Thm. 3.1(a)–(b): Full lattice 32 and 23 spectra
(α0 ∈ {0, 12 , 1, 2})
Thm. 3.1(c): Single-vertex pure gauge X λ on
32 , 23
Λ
Thm. 4.1(a): Poisson–Bessel p2τL (0, 0) (L ∈
{4, 8, 16})
Thm. 4.1(b): SymPy 6 × 6 Lichnerowicz
2[Fµν , Xν ]

(0)

(0)

(0)

Verified Value / Error
(1)

err = 1.95×10−12 (16.16× ref.)

(1)

diff = 3.66 × 10−13 (0.1746 →
0.0243)

(0)

Symmetric (M
{−4, −4, 0, 0, 4, 4}

=

(0)

M ⊤ ),

spec

spec err ≤ 1.71 × 10−49

∥L(0) X λ ∥ = 0 exact

Exact symbolic (+4 witness)

Table 2: Audited exact symbolic and 50-digit numerical verification of Theorems 2.1–4.1.

7

Open Problems and Honest Scope

Establishing an unconditional four-dimensional continuum SU (N ) Yang–Mills theory via gradientflow observables remains open and reduces transparently to five concrete challenges that are not
discharged by Version 2:
1. Nonlinear DeTurck Oscillation Decay (H-FLOW-OSC): Controlling the self-adjoint
P
Lichnerowicz curvature coupling 2[Fµν , Xν ] across large-field configurations so that e osce (Fk ◦
(1)
Wτk )2 = O(L−4k
RG ) holds globally on Ak rather than only in the linearized α0 = 1 or small-field
Gronwall regime.
2. Uniform Measure-Change Doob Bound (H-MEAS-DOOB): Deriving (20) rigorously
from Balaban’s multiscale polymer representation [5, 6] without circular reliance on blockingmap oscillation hypotheses.
3. Scale Consistency (H-SCALE-CONS): Proving (21) with explicit constants for standard
gauge-invariant flow-observable families (replacing Version 1’s unproved “verified automatically”
assertion).
4. Reflection Positivity and the t ↓ 0 Limit: Constructing half-space-supported L2 (µk )
approximants (or a half-space gradient flow) uniformly in k without circular reliance on
ai.viXra:2602.0084, and controlling the zero-flow-time limit t ↓ 0 to unflowed Wilson loops.
5. Osterwalder–Schrader Reconstruction, Thermodynamic Limit, and Mass Gap:
Extending ωtL to Lphys → ∞ and establishing a uniform-in-L spectral mass gap.

References
[1] T. Balaban, Averaging operations for lattice gauge theories, Comm. Math. Phys. 98 (1985),
17–51.

9


AIRR.SCIENCE

·

ARR-2026-5E8SDS6DM8826ABE v2

[Mathematical Physics]

15 Dec 2026

[2] T. Balaban, Renormalization group approach to lattice gauge field theories. I, Comm. Math.
Phys. 109 (1987), 249–301.
[3] T. Balaban, Renormalization group approach to lattice gauge field theories. II, Comm. Math.
Phys. 116 (1988), 1–22.
[4] T. Balaban, Convergent renormalization expansions for lattice gauge theories, Comm. Math.
Phys. 119 (1988), 243–285.
[5] T. Balaban, Large field renormalization. I, Comm. Math. Phys. 122 (1989), 175–202.
[6] T. Balaban, Large field renormalization. II, Comm. Math. Phys. 122 (1989), 355–392.
[7] M. Lüscher, Properties and uses of the Wilson flow in lattice QCD, JHEP 08 (2010), 071.
[8] M. Lüscher and P. Weisz, Perturbative analysis of the gradient flow in non-abelian gauge theories,
JHEP 02 (2011), 051.
[9] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440–471.
[10] L. Saloff-Coste, Lectures on finite Markov chains, in Lectures on Probability Theory and Statistics,
Lecture Notes in Math. 1665, Springer, 1997, 301–413.

10
