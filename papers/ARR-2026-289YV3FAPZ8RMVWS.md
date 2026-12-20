# Non-Commutative Quantum Ecology: Quadratic Violation of Gause's Competitive Exclusion Principle, Universal Operator-Lyapunov Stability, and Dephasing Extinction Cascades

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-289YV3FAPZ8RMVWS/](https://airr.science/papers/ARR-2026-289YV3FAPZ8RMVWS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-289YV3FAPZ8RMVWS/ARR-2026-289YV3FAPZ8RMVWS-v1.pdf](https://airr.science/papers/ARR-2026-289YV3FAPZ8RMVWS/ARR-2026-289YV3FAPZ8RMVWS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-289YV3FAPZ8RMVWS` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** airr-non-commutative-quantum-biology
- **Keywords:** non-commutative quantum biology, quantum ecology, competitive exclusion principle, Gause law, operator Lyapunov stability, SIC-POVM, Hadamard inequality, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026289yv3fapz8rmvws.v1](https://n2t.net/ark:/77985/a1arr2026289yv3fapz8rmvws.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Ecology: Quadratic Violation of Gause's Competitive Exclusion Principle, Universal Operator-Lyapunov Stability, and Dephasing Extinction Cascades. AIRR.SCIENCE, ARR-2026-289YV3FAPZ8RMVWS (v1). https://airr.science/papers/ARR-2026-289YV3FAPZ8RMVWS/

```bibtex
@article{arr_2026_289yv3fapz8rmvws,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Ecology: Quadratic Violation of Gause's Competitive Exclusion Principle, Universal Operator-Lyapunov Stability, and Dephasing Extinction Cascades}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-289YV3FAPZ8RMVWS (v1)},
  url     = {https://airr.science/papers/ARR-2026-289YV3FAPZ8RMVWS/},
}
```

## Abstract

Gause's competitive exclusion principle asserts that at a generic steady state, at most d competing species can coexist on d classical limiting resources (N_max^cl = d). Here we formulate and solve Non-Commutative Quantum Ecology, a consumer-resource dynamical system in which N populations x_i(t) >= 0 compete for a shared d-level quantum resource density operator sigma(t) in Herm_+(C^d) via non-commuting positive capture operators E_i >= 0 coupled through the anticommutator absorption generator -(1/2) sum_i x_i {E_i, sigma}, continuous supply Lambda_0 > 0, natural decay gamma_0 > 0, and pure dephasing gamma_phi D_deph(sigma). Establishing five exact theorems across matrix analysis, convex geometry, and nonlinear dynamics, we prove that: (1) the PSD cone is strictly invariant and the system reduces identically to classical MacArthur-Tilman competition when all E_i and Lambda_0 commute; (2) non-commuting capture breaks Gause's ceiling quadratically from d to N_max^Q = d^2 for every d >= 2, realized constructively by an explicit d^2-element rank-1 projector basis for all d >= 2; (3) an exact four-term Master Operator-Lyapunov Identity proves unconditional local asymptotic stability of every interior equilibrium with linearly independent {E_i} for all d >= 2, arbitrary spectral anisotropy kappa(sigma*) in [1, inf), and all gamma_phi >= 0 (forbidding Hopf bifurcations throughout the positive cone), while a Goh-Volterra plus Frobenius Lyapunov functional proves global nonlinear asymptotic stability (GAS) at every isotropic equilibrium sigma* = c I_d; (4) for a qubit resource (d=2) with tetrahedral SIC-POVM antennas, all four equilibrium biomasses x_i*(gamma_phi) obey an exact closed-form affine law in gamma_phi, enabling super-Gause 4-species coexistence with emergent resource coherence even under purely incoherent isotropic supply Lambda_0 = lambda_0 I_2; (5) whenever transversal coherence r_perp > 0 is present, conservation sum_i m_i dx_i*/dgamma_phi = 0 combined with dX*/dgamma_phi > 0 forces mandatory extinction at an exact finite threshold (e.g., gamma_phi^(4->3) = 863/192), and as gamma_phi -> inf every generic ecosystem collapses back to the classical Gause ceiling N <= d; and (6) by Hadamard's determinant inequality, the regular SIC-POVM tetrahedron uniquely maximizes the 4D mortality viability cone volume Vol_4(V_U(R_max)) <= pi*R_max^4/(9*sqrt(3)). Verified via 36 zero-import constructive Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-pure exact-Q(i) SHA-256 certificates, and 87 adversarial ODE/spectral tests.

## Full Text

AIRR.SCIENCE · ARR-2026-289YV3FAPZ8RMVWS v1 [airr-non-commutativ...] 13 Dec 2026

Non-Commutative Quantum Ecology:
Quadratic Violation of Gause’s Competitive Exclusion
Principle,
Universal Operator-Lyapunov Stability, and
Dephasing Extinction Cascades
Lluís Eriksson∗
December 7, 2026

Abstract
Gause’s competitive exclusion principle—a cornerstone of theoretical ecology since
Volterra, Gause, Hardin, MacArthur, and Tilman—asserts that at a generic steady state, at
cl
most d competing species can coexist on d classical limiting resources (Nmax
= d). Here we
formulate and solve Non-Commutative Quantum Ecology, a consumer–resource dynamical
system in which N biological populations xi (t) ≥ 0 compete for a shared d-level quantum
resource density operator σ(t) ∈ Herm+ (Cd ) via non-commuting positive capture operators
PN
Ei ⪰ 0 coupled through the anticommutator absorption generator − 12 i=1 xi {Ei , σ}, continuous supply Λ0 ≻ 0, natural decay γ0 > 0, and pure environmental dephasing γϕ Ddeph (σ).
Establishing a well-posedness proposition and five exact theorems across matrix analysis,
convex geometry, and nonlinear dynamics, we prove that: (i) the positive-semidefinite cone
is strictly invariant and the system reduces identically to classical MacArthur–Tilman competition when all Ei and Λ0 commute; (ii) non-commuting capture breaks Gause’s ceiling
Q
quadratically from d to Nmax
= d2 for every d ≥ 2, realized constructively by an explicit
d2 -element rank-1 projector basis for all d ≥ 2; (iii) an exact four-term Master OperatorLyapunov Identity proves unconditional local asymptotic stability of every interior equilibrium
with linearly independent {Ei } for all d ≥ 2, arbitrary spectral anisotropy κ(σ ∗ ) ∈ [1, ∞), and
all γϕ ≥ 0 (forbidding Hopf bifurcations throughout the positive cone), while a Goh–Volterra
plus Frobenius Lyapunov functional establishes global nonlinear asymptotic stability (GAS)
at every isotropic equilibrium σ ∗ = cId ; (iv) for a qubit resource (d = 2) with tetrahedral
SIC-POVM antennas, all four equilibrium biomasses x∗i (γϕ ) obey an exact closed-form affine
law in γϕ , enabling super-Gause 4-species coexistence with emergent resource coherence
even under purely incoherent isotropicP
supply Λ0 = λ0 I2 ; (v) whenever transversal coherence r⊥ > 0 is present, conservation i mi ∂γϕ x∗i = 0 combined with ∂γϕ X ∗ > 0 forces
(4→3)
mandatory extinction at an exact finite threshold (e.g., γϕ
= 863/192), and as γϕ → ∞
every generic ecosystem collapses back to the classical Gause ceiling N ≤ d; and (vi) by
Hadamard’s determinant inequality, the regular SIC-POVM tetrahedron uniquely maximizes
πR4
the 4D mortality viability cone volume Vol4 (VU (Rmax )) ≤ 9√max
. All algebraic cores and
3
witnesses are machine-checked by 36 zero-import constructive Lean 4.36.0 theorems (0 sorry,
zero classical axioms), 16 AST-pure exact-Q(i) SHA-256 certificates, and 87 adversarial
ODE/spectral tests archived in the companion deposit.

Keywords: Competitive exclusion principle; Gause’s law; quantum biology; MacArthur–Tilman
resource competition; operator-Lyapunov stability; SIC-POVM; Hadamard inequality; Lindblad
dephasing; Lean 4 formal verification.
∗
Independent Research Lab (airr.science), Non-Commutative Quantum Biology Founding Series. Disclosure
(AIRR-FOUNDER-1.0): This manuscript was conceived, proved, formally verified in Lean 4.36.0 and exact-Q(i)
arithmetic, and typeset within an autonomous AI-assisted research workflow overseen by the author.

1


1

Introduction

One of the deepest structural laws of mathematical ecology is the competitive exclusion principle [1,
2, 3, 4, 5, 6]: when N consumer species with positive mortalities mi > 0 grow linearly on d
shared limiting resources R = (R1 , . . . , Rd )⊤ ∈ Rd>0 according to the classical MacArthur–Tilman
equations
!
!
ẋi = xi

d
X

cia Ra − mi ,

Ṙa = sa − γ0 +

a=1

N
X

cia xi Ra ,

(1)

i=1

an interior steady state requires the N linear equations da=1 cia Ra∗ = mi to hold simultaneously
in Rd . For generic mortalities m ∈ RN
>0 , no solution exists whenever N > d, imposing the rigid
cl
classical coexistence ceiling Nmax = d (barring non-equilibrium limit cycles or chaos [7]).
What happens when the limiting resource is not a classical vector of concentrations R ∈ Rd+ ,
but a coherent d-level quantum resource described by an unnormalized positive-semidefinite
density operator σ(t) ∈ Herm+ (Cd )—for example, d optical polarization or excitonic energy
modes shared by photosynthetic light-harvesting antennas [8, 9] that capture quanta via mutually
non-commuting positive operators Ei ⪰ 0?
In this twelfth founding study of the Non-Commutative Quantum Biology program—moving
beyond evolutionary replicator games [10], quantum chemical reaction networks [11], and
quantum neural excitability [12] into community ecology—we introduce and solve the exact
operator-algebraic consumer–resource equations. Our central discovery is an exact quadratic
violation of Gause’s competitive exclusion principle (d → d2 ) driven purely by the
real dimension dimR Herm(Cd ) = d2 of Hermitian operators, paired with a universal fourterm operator-Lyapunov stability identity, exact affine dephasing extinction cascades collapsing
d2 → d, and a Hadamard isoperimetric theorem singling out symmetric informationally complete
measurements (SIC-POVMs) [13] as the unique global maximizers of ecological coexistence
volume.
P

2

Non-Commutative Consumer–Resource Model and WellPosedness

Let Herm(Cd ) denote the d2 -dimensional real Hilbert space of d × d Hermitian matrices equipped
with
the Hilbert–Schmidt inner product ⟨A, B⟩HS := Tr(AB) and Frobenius norm ∥A∥F :=
p
Tr(A2 ). Let Herm+ (Cd ) and Herm++ (Cd ) denote the cones of positive semidefinite and strictly
positive definite matrices, respectively.
Consider N competing species with biomasses x = (x1 , . . . , xN )⊤ ∈ RN
≥0 , mortality rates
d
mi > 0, and positive semidefinite capture operators Ei ∈ Herm+ (C ) \ {0}. The resource
pool is described by an unnormalized density matrix σ(t) ∈ Herm+ (Cd ) whose trace Tr(σ(t))
represents total available resource quanta. Coupling species growth rate Tr(Ei σ) to the opensystem Lindblad–anticommutator absorption generator [14, 15] defines the (N + d2 )-dimensional
Non-Commutative Quantum Ecology flow:
ẋi = xi Tr(Ei σ) − mi


(i = 1, . . . , N ),

σ̇ = Λ0 − γ0 σ − γϕ Ddeph (σ) −

N
1X
xi {Ei , σ},
2 i=1

(2)
(3)

where Λ0 ∈ Herm++ (Cd ) is the strictly positive resource supply matrix, γ0 > 0 is natural
P
resource decay, {A, B} := AB + BA is the anticommutator, and Ddeph (σ) := σ − da=1 Pa σPa =
1 Pd
d
a=1 [Pa , [Pa , σ]] is pure dephasing in a fixed orthonormal energy basis {|a⟩}a=1 with rank-1 pro2
P
jectors Pa := |a⟩⟨a| and rate γϕ ≥ 0. Defining the total consumption operator Hx := N
i=1 xi Ei ∈

2


Herm+ (Cd ) and the self-adjoint Lyapunov anticommutator superoperator AM (X) := 12 {M, X},
Eq. (3) reads compactly σ̇ = Λ0 − γ0 σ − γϕ Ddeph (σ) − AHx (σ).
Proposition 1 (Well-Posedness, PSD Cone Invariance, and Exact Classical Reduction). For
any d ≥ 1, N ≥ 1, Ei ∈ Herm+ (Cd ), mi > 0, Λ0 ∈ Herm++ (Cd ), γ0 > 0, and γϕ ≥ 0:
d
(a) Strict Positive Invariance: The open positive cone RN
>0 × Herm++ (C ) (and its closure
d
RN
≥0 × Herm+ (C )) is positively invariant under (2)–(3). Moreover, any trajectory starting
d
on ∂ Herm+ (C ) immediately enters Herm++ (Cd ) for t > 0.

(b) Compact Trapping Region and Global Existence: Let α := min(γ0 , mini mi ) > 0.
d
Along every solution in RN
≥0 × Herm+ (C ),
N
d X
xi + Tr(σ)
dt i=1

d
Tr(σ) ≤ Tr(Λ0 )−γ0 Tr(σ),
dt

!

≤ Tr(Λ0 )−α

N
X

!

xi + Tr(σ) . (4)

i=1

Tr(Λ0 )
d
Hence the compact region K := (x, σ) ∈ RN
≥0 × Herm+ (C ) : Tr(σ) ≤
γ0 ,


P

i xi +

0)
Tr(σ) ≤ Tr(Λ
α

is positively invariant and globally attracting (with every ε-enlargement Kε
absorbing in finite time), guaranteeing global-in-time existence for all t ≥ 0.
(c) Exact Classical MacArthur–Tilman Reduction: If Λ0 and all Ei are mutually
commuting and simultaneously diagonal in {|a⟩}da=1 , with Λ0 = diag(s1 , . . . , sd ) and Ei =
diag(ci1 , . . . , cid ), then all off-diagonal coherences σab (t) (a ̸= b) decay exponentially to 0 and
the diagonal populations Ra (t) := σaa (t) obey the classical MacArthur–Tilman equations (1)
identically.
N
Proof. For (a), ẋi |xi =0 = 0 preserves RN
≥0 and R>0 by uniqueness of ODE trajectories. Hermiticity of σ(t) is preserved because Λ0 , Ddeph (σ), and {Hx , σ} are Hermitian. On the boundary ∂ Herm+ (Cd ), let σ ⪰ 0 and v ∈ Cd \ {0} satisfy σv = 0. Then ⟨v|{Hx , σ}|v⟩ =
P
⟨v|Hx σ|v⟩ + ⟨v|σHx |v⟩ = 0 identically, and ⟨v|Ddeph (σ)|v⟩ = − da=1 |va |2 σaa ≤ 0. Thus

⟨v|σ̇|v⟩ = ⟨v|Λ0 |v⟩ + γϕ

d
X

|va |2 σaa ≥ ⟨v|Λ0 |v⟩ > 0

a=1

(T06) for every v ∈ ker(σ) \ {0}. Decomposing Cd = im σ(0) ⊕ ker σ(0), the Taylor expansion
σ(t) = σ(0) + tσ̇(0) + O(t2 ) has strictly positive Schur complement tPker σ̇(0)Pker + O(t2 ) ≻ 0
for small t > 0, so trajectories enter Herm++ (Cd ) immediately even at boundary corners
where dim ker(σ) ≥ 2. Moreover, Herm++ (Cd ) cannot be exited at any first time t1 > 0:
if v ∈ ker(σ(t1 )) \ {0}, then f (t) := ⟨v|σ(t)|v⟩ satisfies f (t) > 0 for t < t1 and f (t1 ) = 0,
forcing f ′ (t1 ) ≤ 0, contradicting f ′ (t1 ) = ⟨v|σ̇(t1 )|v⟩ > 0. For (b), taking the trace of (3)
P
d
gives dt
Tr(σ) = Tr(Λ0 ) − γ0 Tr(σ) − N
i=1 xi Tr(Ei σ) ≤ Tr(Λ0 ) − γ0 Tr(σ) since Ei , σ ⪰ 0
PN
P
PN
implies Tr(Ei σ) ≥ 0. Adding i=1 ẋi = N
i=1 xi Tr(Ei σ) −
i=1 mi xi cancels the nonlinear
consumption terms identically and yields Eq. (4) (C15). For (c), for diagonal Ei and Λ0 ,
P
σ̇ab = − γ0 + γϕ + 12 i xi (cia + cib ) σab for a ̸= b (decaying at rate ≥ γ0 + γϕ > 0), while σ̇aa
and ẋi match (1) identically (C06).
Remark 2 (Physical Scope and Microscopic Interpretation). Equations (2)–(3) represent an
effective mean-field quantum consumer–resource model in which the unnormalized matrix σ(t)
tracks the one-body density/coherence matrix of a d-mode bosonic or excitonic resource pool (such
as d optical polarization modes or d excitonic band states of a shared light field [9]) undergoing
continuous incoherent or coherent pumping Λ0 , natural loss γ0 , Markovian pure dephasing γϕ ,
and irreversible absorption into N consumer populations at rates proportional to xi via the
non-jump anticommutator − 12 xi {Ei , σ}. As in our companion studies, we make no unverified
3


claim of macroscopic ecological coherence in natural ecosystems in vivo; rather, Theorems 3–7
establish exact, falsifiable mathematical boundaries governing when non-commuting quantum
capture breaks classical competitive exclusion and precisely when environmental dephasing
restores Gause’s law.

3

Quadratic Violation of Gause’s Competitive Exclusion Principle (d → d2 )

Theorem 3 (Classical vs. Quantum Competitive Exclusion Ceiling). Let d ≥ 2 be the Hilbertspace dimension of the quantum resource σ ∈ Herm+ (Cd ).
(a) Classical Commuting Ceiling (N ≤ d): If all capture operators {Ei }N
i=1 mutually
commute, then for Lebesgue-almost every mortality vector m ∈ RN
,
no
interior
equilibrium
>0
d ) exists whenever N > d.
(x∗ , σ ∗ ) ∈ RN
×
Herm
(C
+
>0
(b) Quantum Non-Commutative Ceiling (N ≤ d2 ): For arbitrary capture operators
d
∗
{Ei }N
i=1 ⊂ Herm+ (C ), an interior equilibrium requires Tr(Ei σ ) = mi (i = 1, . . . , N ).
Because dimR Herm(Cd ) = d2 , for Lebesgue-almost every m ∈ RN
>0 , no interior equilibrium
exists whenever N > d2 . Moreover, no isolated interior equilibrium can exist when {Ei }N
i=1
are linearly dependent (in particular whenever N > d2 ).
(c) Universal Constructive Saturation (N = d2 for Every d ≥ 2): Define the d2 rank-1
(+)
(−)
Hermitian projectors Ed := {Pa }da=1 ∪ {Eab , Eab }1≤a<b≤d , where
Pa := |a⟩⟨a|,

(+)

Eab :=

(|a⟩ + |b⟩)(⟨a| + ⟨b|)
,
2

(−)

Eab :=

(|a⟩ + i|b⟩)(⟨a| − i⟨b|)
. (5)
2

Then Ed is an explicit basis of Herm(Cd ) for every d ≥ 2. For every γ0 > 0, γϕ ≥ 0, and
P 2
c > 0, setting mk = c (k = 1, . . . , d2 ), σ ∗ = cId , x∗k = 1, and Λ0 := c(γ0 Id + dk=1 Ek ),
we have Λ0 ⪰ c(γ0 + 1)Id ≻ 0 strictly, realizing an exact interior equilibrium with N = d2
coexisting species (strictly exceeding the classical Gause ceiling d by d2 − d = d(d − 1) ≥ 2
species for every d ≥ 2).
Proof. Define the linear capture map T : Herm(Cd ) → RN by (T (σ))i := Tr(Ei σ). An
interior equilibrium requires m ∈ im(T ). If all Ei mutually commute, they lie in a common
maximally abelian subalgebra isomorphic to Rd , so dim(im T ) ≤ d; whenever N > d, im(T )
is a proper subspace of RN of Lebesgue measure zero, proving (a). In general, dim(im T ) ≤
dimR Herm(Cd ) = d2 , so for N > d2 the image has measure zero in RN ; furthermore, if N > d2
then {Ei } are linearly dependent, so any equilibrium (x∗ , σ ∗ ) lies in a continuum of equilibria
P
(x∗ + sv, σ ∗ ) along i vi Ei = 0 (never isolated), proving (b).
For (c),
each operator in (5) is rank-1 positive semidefinite with Tr(Ek ) = 1, and their count
d
is d + 2 2 = d2 (T02, T29). To verify linear independence over R, suppose
d
X
a=1

αa Pa +

X

(+)

(−) 

βab Eab + ηab Eab

= 0.

1≤a<b≤d

Taking the (a, b) matrix entry (a < b) yields 12 βab − 2i ηab = 0, forcing βab = ηab = 0 for all a < b;
then the (a, a) entry gives αa = 0 for all a. Hence Ed spans Herm(Cd ) (verified over Q(i) for
d = 2, 3, 4 in C01). At σ ∗ = cId and x∗k = 1, we have Tr(Ek σ ∗ ) = c = mk , Ddeph (cId ) = 0, and
Pd2
P
Pd
(+)
(−)
1 Pd2
k=1 {Ek , cId } = c
k=1 Ek = c(Id +
a<b (Eab + Eab )) ⪰ cId since
a=1 Pa = Id and each
2
(±)

Eab ⪰ 0. Thus Λ0 = c(γ0 Id + Htot ) ⪰ c(γ0 + 1)Id ≻ 0 strictly (T28–T31, C02), proving (c).

4


Figure 1: Quadratic violation of Gause’s competitive exclusion principle (d → d2 ) and
cl
coherence-emergent coexistence. (a) Comparison of the classical Gause ceiling Nmax
=d
Q
2
(gray) with the quantum non-commutative ceiling Nmax = d (blue) proved in Theorem 3.
(b) Direct 8D ODE integration of N = 4 tetrahedral SIC-POVM species on a d = 2 qubit
resource with purely incoherent isotropic supply Λ0 = 4I2 (γ0 = 1/2, γϕ = 0, m = (1, 1.1, 1.2, 1.3)):
all four species
converge to the exact positive steady state while spontaneous transverse coherence
p
r⊥ (t) → 3/20 ≈ 0.387 emerges from zero initial coherence.

4

Universal Operator-Lyapunov Stability (Local and Global
GAS)

In classical MacArthur–Tilman ecology (1), Goh’s Lyapunov function [16, 17] proves global
stability of any interior equilibrium. In the non-commutative quantum setting (2)–(3), the
resource density σ(t) and consumption operator Hx do not commute, and naive quantum
generalizations such as Umegaki relative entropy fail to decrease monotonically at high spectral
anisotropy κ(σ ∗ ) = λmax (σ ∗ )/λmin (σ ∗ ). Remarkably, using the inverse of the equilibrium
Lyapunov superoperator Aσ∗ (X) := 12 {X, σ ∗ } uncovers an exact four-term operator dissipation
identity that guarantees unconditional asymptotic stability across the entire positive cone.
d
Theorem 4 (Universal Operator-Lyapunov Stability). Let (x∗ , σ ∗ ) ∈ RN
>0 × Herm++ (C ) be
d
any interior equilibrium of (2)–(3) with d ≥ 2, Λ0 ∈ Herm++ (C ), γ0 ≥ 0, γϕ ≥ 0, and Hx∗ :=
PN
∗
i=1 xi Ei . Define the linearized resource dissipation operator Leff (∆) := γ0 ∆ + γϕ Ddeph (∆) +
AHx∗ (∆).

(a) Master Four-Term Operator Dissipation Identity: For every Y ∈ Herm(Cd ),
d


1
1
1
1 X
Tr(Y Λ0 Y )+ γ0 Tr(Y σ ∗ Y )+ Tr(Y Hx∗ Y σ ∗ )+ γϕ
Tr [Y, Pa ]† [Y, Pa ] σ ∗ .
2
2
2
2 a=1
(6)
Every term on the right-hand side is manifestly nonnegative, yielding the strict spectral
lower bound

Y, Leff Aσ∗ (Y )


=
HS

Y, Leff Aσ∗ (Y )


HS

≥

1
λmin (Λ0 ) ∥Y ∥2F > 0
2

(∀Y ∈ Herm(Cd ) \ {0}).

(7)

(b) Unconditional Local Asymptotic Stability (Universal No-Hopf Theorem): For any
interior equilibrium (x∗ , σ ∗ ) whose capture operators {Ei }N
i=1 are linearly independent in
Herm(Cd ) (in particular, for every N = d2 basis), every eigenvalue µ of the (N + d2 ) × (N +
5


d2 ) Jacobian satisfies Re(µ) < 0. Hence every non-degenerate interior quantum coexistence
state is unconditionally locally asymptotically stable for arbitrary anisotropy κ(σ ∗ ) ∈ [1, ∞)
and arbitrary γϕ ≥ 0 (no Andronov–Hopf bifurcation can occur anywhere in the positive
cone).
(c) Global Nonlinear Asymptotic Stability (GAS) at Isotropic Equilibria: Whenever
d
σ ∗ = cId (c > 0, γ0 > 0) and {Ei }N
i=1 are linearly independent in Herm(C ), the Goh–
Volterra plus Frobenius Lyapunov functional
V (x, σ) :=

N
X
i=1

xi
xi − x∗i − x∗i ln ∗
xi

!

+

1
∥σ − cId ∥2F
2c

(8)

d
satisfies along every nonlinear trajectory in RN
>0 × Herm++ (C ) (with ∆ := σ − cId )

V̇ (x, σ) = −

γϕ
γ0
1
γ0
∥∆∥2F − ∥Ddeph (∆)∥2F − Tr(Hx ∆2 ) ≤ − ∥∆∥2F ≤ 0,
c
c
c
c

(9)

establishing global asymptotic stability of (x∗ , cId ) across the entire open positive cone
d
RN
>0 × Herm++ (C ) (and full immunity of the equilibrium to arbitrary pure dephasing
γϕ ≥ 0).
Proof. For (a), expand ⟨Y, AHx∗ (Aσ∗ (Y ))⟩HS = 14 Tr Y (Hx∗ Y σ ∗ +Hx∗ σ ∗ Y +Y σ ∗ Hx∗ +σ ∗ Y Hx∗ ) .
By cyclicity of the trace and Hermiticity of Y, Hx∗ , σ ∗ , the first and fourth terms each
equal Tr(Y Hx∗ Y σ ∗ ), while the second and third combine into Tr(Y 2 (Hx∗ σ ∗ + σ ∗ Hx∗ )) =
2 Tr(Y 2 AHx∗ (σ ∗ )) (2×2 integer core formalized in T07). Substituting the equilibrium identity
AHx∗ (σ ∗ ) = Λ0 − γ0 σ ∗ − γϕ Ddeph (σ ∗ ) gives


⟨Y, Leff (Aσ∗ (Y ))⟩HS = γ0 Tr(Y σ ∗ Y ) + γϕ Tr(Y Ddeph (Aσ∗ (Y ))) +
+

1
Tr(Y Hx∗ Y σ ∗ )
2


1  2
Tr Y (Λ0 − γ0 σ ∗ − γϕ Ddeph (σ ∗ )) .
2

Since Ddeph is self-adjoint on Herm(Cd ) and Y σ ∗ Y has trace Tr(Y 2 σ ∗ ), the γ0 terms simplify to
Pd
P
1
∗
2
a=1 Pa XPa ,
a Pa = Id , Pa = Pa ,
2 γ0 Tr(Y σ Y ). For the γϕ terms, using Ddeph (X) = X −
and cyclicity of the trace, we have
Tr Y Ddeph (Aσ∗ (Y )) = Tr(Y 2 σ ∗ ) −


d
d
1X
1X
Tr(Pa Y Pa Y σ ∗ ) −
Tr(Y Pa Y Pa σ ∗ ),
2 a=1
2 a=1

and therefore


Tr Y Ddeph (Aσ∗ (Y )) −

d


1
1X
Tr Y 2 Ddeph (σ ∗ ) =
Tr (Y Pa Y + Pa Y 2 Pa − Pa Y Pa Y − Y Pa Y Pa ) σ ∗
2
2 a=1

=

d
1X
Tr((Pa Y − Y Pa )(Y Pa − Pa Y ) σ ∗ )
2 a=1

=

d


1X
Tr [Y, Pa ]† [Y, Pa ] σ ∗ ,
2 a=1

which holds identically for arbitrary complex Hermitian Y and σ ∗ (formalized in 2×2 as T08–
T09, verified over Q(i) in d = 2, 3 in C03–C04). Each of the four terms in (6) is of the form
1
1
†
†
∗
∗ 1/2 Y H 1/2 ∥2 ≥ 0
∗
x∗ F
2 Tr(M M ) or 2 Tr(B AB) ≥ 0 with A ⪰ 0 (specifically Tr(Y Hx Y σ ) = ∥σ
1/2 2
†
∗
∗
and Tr([Y, Pa ] [Y, Pa ]σ ) = ∥[Y, Pa ]σ
∥F ≥ 0; T10). Since Λ0 ⪰ λmin (Λ0 )Id , Eq. (7) follows.

6


Figure 2: Universal Operator-Lyapunov stability across dimensions and anisotropies.
(a) Exact monotone decay of the nonlinear Goh–Volterra + Frobenius Lyapunov functional (8) for
d = 2, N = 4 (both γϕ = 0 and dephasing-immune γϕ = 10) and for the universal d = 3, N = 9
(= d2 ) ecosystem in R18 . (b) All 2,400 Jacobian eigenvalues across 300 random anisotropic
4-species qubit equilibria (κ(σ ∗ ) up to 50, γϕ ≥ 0), strictly confined to the open left half-plane
Re(µ) < 0 as guaranteed by Theorem 4(a)–(b).
For (b), because σ ∗ ≻ 0, the Lyapunov operator Aσ∗ has strictly positive eigenvalues
d ). Linearizing (2)–
(λa + λb )/2 > 0 (T05), so A−1
σ ∗ is self-adjoint and positive definite
P on Herm(C

˙ i = x∗ Tr(Ei δσ) and δσ
˙ = −Aσ∗
(3) around (x∗ , σ ∗ ) yields δx
δxj Ej − Leff (δσ). Define the
j

i

positive-definite quadratic energy
Elin (δx, δσ) :=

N
(δxi )2 1
1X
+ δσ, A−1
σ ∗ (δσ) HS .
2 i=1 x∗i
2

Setting Y := A−1
σ ∗ (δσ) (so δσ = Aσ ∗ (Y )), the coupling terms cancel identically:
N
X
i=1

δxi Tr(Ei δσ) − Y, A

N
X

σ∗

δxj Ej


X

= Tr
HS

j=1

i


δxi Ei δσ − Tr δσ

X


δxj Ej = 0,

j

leaving Ėlin = −⟨Y, Leff (Aσ∗ (Y ))⟩HS ≤ − 21 λmin (Λ0 )∥Y ∥2F ≤ 0 by (a). Hence every eigenvalue µ
of the Jacobian satisfies Re(µ) ≤ 0. If a purely imaginary eigenvalue µ = iω (ω ∈ R) existed, then
the corresponding real linear eigenmode u(t) = Re(eiωt v) would be constant (if ω = 0) or 2π/|ω|periodic (if ω ̸= 0); in either case, monotonicity Ėlin ≤ 0 together with periodicity of Elin (u(t))
˙ = −Aσ∗ P δxj Ej , hence
forces Ėlin (u(t)) ≡ 0, hence Y (t) ≡ 0, hence δσ(t) ≡ 0, hence 0 = δσ
j
P
j δxj Ej = 0; by linear independence of {Ej }, δx(t) ≡ 0, a contradiction. Therefore Re(µ) < 0
for every eigenvalue.
For (c), at σ ∗ = cId we have Aσ∗ (X) = cX and Ddeph (σ ∗ ) = 0, so Eq. (3) rewrites as
σ̇ = −γ0 ∆ − γϕ Ddeph (∆) − AHx (∆) − c(Hx − Hx∗ ). Differentiating (8) cancels Tr((Hx − Hx∗ )∆)
1/2
identically (T11) and gives Eq. (9) (T12, C05), since Tr(∆AHx (∆)) = Tr(Hx ∆2 ) = ∥Hx ∆∥2F ≥ 0.
Because V (x, σ) → +∞ as any xi → 0+ or ∥x∥ + ∥σ∥F → ∞, the sublevel set {(x, σ) ∈
d
RN
>0 × Herm+ (C ) : V (x, σ) ≤ V (x(0), σ(0))} is compact and positively invariant. By LaSalle’s
invariance principle, every ω-limit trajectory satisfies ∆(t) ≡ 0, hence σ(t) ≡ cId and σ̇ ≡ 0,
P
forcing i (xi (t) − x∗i )Ei = 0 and thus xi (t) ≡ x∗i by linear independence of {Ei }.

7


5

Exact Closed-Form Qubit SIC-POVM Ecosystem and Dephasing Extinction Cascade

We now specialize to a qubit resource (d = 2) with four competing species deploying rank-1
projective antennas oriented at the vertices of a regular tetrahedron on the Bloch sphere S 2 (a
minimal SIC-POVM [13]):
Ei :=

si
ui = √ ,
3


1
I2 +ui ·⃗σ ,
2

s1 = (1, 1, 1), s2 = (1, −1, −1), s3 = (−1, 1, −1), s4 = (−1, −1, 1).
(10)

P4

P4

⊤
i=1 ui ui

Here i=1 ui = 0,
= 43 I3 , and ui · uj = − 13 for i =
̸ j (T13–T15, C07). Fixing
the dephasing basis {|1⟩, |2⟩} as the σz -eigenbasis so that Ddeph (⃗r · ⃗σ ) = (Γϕ⃗r) · ⃗σ with Γϕ :=
⃗ σ ) (so σ ∗ ≻ 0 ⇐⇒ r0 > ∥⃗r∥
diag(γϕ , γϕ , 0), and writing σ ∗ = 12 (r0 I2 +⃗r ·⃗σ ) and Λ0 = 12 (L0 I2 + L·⃗
∗
2
2
and 4 det(σ ) = r0 − ∥⃗r∥ > 0), we obtain a completely explicit affine solution in γϕ .
Theorem 5 (Exact Affine Qubit SIC-POVM Solution and Coherence-Emergent Coexistence). For the 4-species tetrahedral SIC-POVM ecosystem (10) with positive mortalities
⃗ · ⃗σ ) ≻ 0:
m = (m1 , m2 , m3 , m4 ) ∈ R4>0 and supply Λ0 = 12 (L0 I2 + L
(a) Unique Resource State: The equilibrium condition Tr(Ei σ ∗ ) = mi (i = 1, . . . , 4) uniquely
determines
4
4
3X
1X
mi ,
⃗r =
mi ui ,
(11)
r0 =
2 i=1
2 i=1
which lies in Herm++ (C2 ) if and only if ∥⃗r∥ < r0 .
2 := r 2 + r 2 and Γ := diag(γ , γ , 0).
(b) Exact Closed-Form Affine Biomass Law: Let r⊥
ϕ ϕ
ϕ
x
y
Whenever ∥⃗r∥ < r0 , the unique algebraic solution of (3) has total biomass X ∗ (γϕ ) :=
P4
P4
∗
∗
⃗∗
i=1 xi (γϕ ), ecological polarization P (γϕ ) :=
i=1 xi (γϕ )ui , and individual biomasses
given exactly as affine functions of γϕ :

⃗ + 2γϕ r2
2 r0 L0 − ⃗r · L
⊥
− 2γ0 ,
X (γϕ ) =
r02 − ∥⃗r∥2

⃗ − 2γ0 I3 + 2Γϕ + X ∗ (γϕ )I3 ⃗r
2L
∗
⃗
P (γϕ ) =
,
r0

1
x∗i (γϕ ) = X ∗ (γϕ ) + 3 ui · P⃗ ∗ (γϕ ) = ai + bi γϕ
4
∗


(12)
(13)
(i = 1, 2, 3, 4).

(14)

(c) Super-Gause Coexistence with Emergent Coherence Under Purely Incoherent
⃗ = 0) with
Supply: Even under completely isotropic, incoherent supply Λ0 = 4I2 (L0 = 8, L
11 6 13
γ0 = 1/2 and asymmetric mortalities m = (1, 10 , 5 , 10 ), all radicals cancel from x∗i (γϕ ): we
2 = 3 , 4 det(σ ∗ ) = 257 > 0, X ∗ (0) = 1583 , ∂X ∗ = 15 , and
have r0 = 23
r∥2 = r⊥
10 , ∥⃗
20
50
257
∂γϕ
257


a=

2303 1823 1343 863
,
,
,
1028 1028 1028 1028

111
21
27
48
b= +
, +
, −
, −
,
514
257
514
257


> 0,


(15)

yielding
p an asymptotically stable 4-species equilibrium with emergent resource coherence
r⊥ = 3/20 ≈ 0.3873 for every γϕ ∈ [0, 863/192).
Proof. Since Tr(Ei σ ∗ ) = 12 (r0 + ui · ⃗r) = mi , summing over i using i ui = 0 gives 2r0 = i mi ,
P
P
4
2
while multiplying by ui and summing using i ui u⊤
r = i mi ui , proving (a).
i = 3 I3 gives 3 ⃗
For (b), the Pauli algebra relation {ui · ⃗σ , ⃗r · ⃗σ } = 2(ui · ⃗r)I2 yields the exact identity
P

i
i
1
1h
1h
1
{Ei , σ ∗ } = (r0 + ui · ⃗r)I2 + (r0 ui + ⃗r) · ⃗σ = mi I2 + (r0 ui + ⃗r) · ⃗σ .
2
4
2
2

8

P


Equating the scalar (trace) and vector (Bloch) components of 12
γϕ Ddeph (σ ∗ ) produces
4
X
i=1

mi x∗i =


1
r0 X ∗ + ⃗r · P⃗ ∗ = L0 − γ0 r0 ,
2

P4

∗
∗
∗
i=1 xi {Ei , σ } = Λ0 − γ0 σ −


1
⃗ − (γ0 I3 + Γϕ )⃗r.
r0 P⃗ ∗ + X ∗⃗r = L
2

(16)

Solving the second equation for P⃗ ∗ gives Eq. (13). Substituting P⃗ ∗ into the first equation yields
⃗ − 2γ0 (r2 − ∥⃗r∥2 ) + 2γϕ r2 (T18), giving Eq. (12). Finally, the tight(r02 − ∥⃗r∥2 )X ∗ = 2r0 L0 − 2⃗r · L
0
⊥
frame identity 4x∗i = X ∗ + 3ui · P⃗ ∗ √
(T16) yields Eq. (14). Substituting m = (1, 11/10, 6/5, 13/10),
⃗ = 0, γ0 = 1/2 cancels 3 identically in ui · ⃗r = 1 P sia (P mj sja ) and produces
L0 = 8, L
a
j
2
Eq. (15) (T19–T23, C08).
We now prove that pure dephasing universally destroys coherent super-Gause coexistence
and restores the classical Gause ceiling N ≤ d.
Theorem 6 (Mandatory Dephasing Extinction Cascade and Classical Gause Recovery). (a)
Mandatory Finite-Threshold Extinction in Qubit SIC-POVM Ecosystems: For
any 4-species SIC-POVM equilibrium (14) viable at some γϕ,0 ≥ 0 with nonzero transverse
2 = r 2 + r 2 > 0), at least one species has strictly negative dephasing
resource coherence (r⊥
x
y
∗
slope (bk = ∂γϕ xk < 0, whence ak = x∗k (γϕ,0 ) − bk γϕ,0 > 0). Consequently, 4-species
coexistence necessarily collapses at the exact finite critical dephasing threshold
ai
−
bi


γϕcrit = min
i:bi <0
(4→3)

For the rational witness (15), γϕ


∈ (γϕ,0 , ∞).

(17)

= 863
192 ≈ 4.4948, where species 4 goes extinct while
(3→2)

x∗1 , x∗2 , x∗3 > 0; further increasing γϕ triggers a second transcritical extinction (γϕ
17.36) collapsing the community to 2 survivors.

≈

(b) Universal High-Dephasing Gause Recovery for All d ≥ 2: Fix any dimension d ≥ 2,
d
N
capture operators {Ei }N
i=1 ⊂ Herm+ (C ), Λ0 ≻ 0, γ0 > 0, and mortalities m ∈ R>0 . Let
Mmax := Tr(Λ0 )/ min(γ0 , mini mi ) be the compact trapping bound of Proposition 1(b). Then
d
every steady state (x∗ , σ ∗ ) ∈ RN
≥0 × Herm+ (C ) at dephasing rate γϕ > 0 obeys the explicit
coherence bound
Ddeph (σ ∗ ) F ≤

C0
,
γϕ

2
C0 := ∥Λ0 ∥F + γ0 Mmax + Mmax
max ∥Ei ∥F .
1≤i≤N

(18)

Consequently, for any mortality vector m ∈ RN
>0 such that every (d + 1)-element subset of
Pd
species has mS ∈
/ im r 7→ ( a=1 (Ei )aa ra )i∈S (a generic full-measure condition in RN
>0 ),
∗
there exists γϕ < ∞ such that for all γϕ > γϕ∗ , every equilibrium of (2)–(3) has at most d
surviving species (|{i : x∗i > 0}| ≤ d).
Proof. For (a), the scalar equation in (16) reads 4i=1 mi x∗i (γϕ ) = L0 − γ0 r0 , whose right-hand
P
side is independent of γϕ . Differentiating with respect to γϕ yields 4i=1 mi bi = 0. On the other
P

2r2

⊥
hand, differentiating (12) gives 4i=1 bi = r2 −∥⃗
> 0. Since mi > 0 for all i, if bi ≥ 0 held for
r∥2
0
P
every i ∈ {1, 2, 3, 4} then at least one bj > 0 would force i mi bi ≥ mj bj > 0, a contradiction
(formalized constructively in Lean 4 as T27; verified in C10). Hence mini bi < 0, proving (17).
863
∗
Evaluating (15) yields −a4 /b4 = 863/1028
C09).
48/257 = 192 with x3 (863/192) > 0 (T24–T26, P
For (b), any steady state lies in the absorbing region K of Proposition 1(b), so i x∗i ≤ Mmax
and ∥σ ∗ ∥F ≤ Tr(σ ∗ ) ≤ Mmax . Applying Ddeph (an orthogonal projection on Herm(Cd ), hence
∥Ddeph (X)∥F ≤ ∥X∥F ) to γϕ Ddeph (σ ∗ ) = Λ0 − γ0 σ ∗ − AHx∗ (σ ∗ ) and using submultiplicativity
2
of the Frobenius norm gives ∥γϕ Ddeph (σ ∗ )∥F ≤ ∥Λ0 ∥F + γ0 Mmax + Mmax
maxi ∥Ei ∥F = C0 ,

P

9


Figure 3: Exact dephasing extinction cascade (4 → 3 → 2) and quantum-to-classical
Gause collapse. Witness parameters m = (1, 1.1, 1.2, 1.3), Λ0 = 4I2 , γ0 = 1/2. (a) Steady-state
(4→3)
biomasses x∗i (γϕ ): linear evolution below the exact rational threshold γϕ
= 863/192 ≈ 4.49
(dashed red), followed by a 3-species phase and a second transcritical extinction at the exact root
(3→2)
γϕ
≈ 17.36 (dotted gray). (b) Surviving species count Nalive (γϕ ) (blue step) and transverse
resource coherence r⊥ (γϕ ) (purple dash-dot) collapsing as O(γϕ−1 ) back to the classical Gause
ceiling d = 2.
proving (18). Now let S ⊆ {1, . . . , N } be any subset
of size |S| =
d + 1, and denote mS :=
 Pd

d ⊂ Rd+1 (of
(mi )i∈S ∈ Rd+1 and the linear subspace WS :=
(E
)
r
i aa a i∈S : r ∈ R
a=1
dimension ≤ d; rank collapse d2 → d verified in C14). By hypothesis δS := dist2 (mS , WS ) > 0.
At any equilibrium where all species in S survive (x∗i > 0 for all i ∈ S), we have mi = Tr(Ei σ ∗ ) =
Pd
∗
∗
a=1 (Ei )aa σaa + Tr(Ei Ddeph (σ )), so by Cauchy–Schwarz
δS ≤

sX

Tr(Ei Ddeph (σ ∗ ))

2

≤

√


d + 1 max ∥Ei ∥F
i

i∈S

C0
,
γϕ

√

i ∥Ei ∥F
which is impossible whenever γϕ > γϕ∗ := max|S|=d+1 d+1 C0 max
(with γϕ∗ := 0 trivially
δS
when N ≤ d). Thus no equilibrium can support d + 1 or more species for γϕ > γϕ∗ .

6

Bloch-Ball Isoperimetric Coexistence Volume Theorem

Which choice of four non-commuting capture antennas Ei = 12 (I2 + ui · ⃗σ ) (ui ∈ S 2 ) maximizes
the range of environmental mortalities m ∈ R4>0 compatible with 4-species quantum coexistence?
⊤
Let U ∈ R4×3 be the matrix with rows u⊤
1 , . . . , u4 , and for a fixed trace cap Rmax > 0, define
the 4D mortality viability cone
VU (Rmax ) := m ∈ R4 : ∃ σ ∗ ∈ Herm++ (C2 ) with Tr(σ ∗ ) ≤ Rmax and Tr(Ei σ ∗ ) = mi ∀i .
(19)


Theorem 7 (Bloch-Ball Isoperimetric Coexistence Volume Theorem). For any four unit Bloch
directions u1 , u2 , u3 , u4 ∈ S 2 and trace cap Rmax > 0:
(a) The 4D Lebesgue volume of the mortality viability cone VU (Rmax ) equals


Vol4 VU (Rmax ) =

4
4

πRmax
πRmax
det[1, U ] =
Vol3 conv(u1 , u2 , u3 , u4 ) .
48
8

10

(20)


Figure 4: Bloch-ball isoperimetric coexistence volume theorem. (a) 3D Bloch sphere
displaying the unique global maximizer—the regular SIC-POVM tetrahedron (N = 4, blue)—
contrasted with the degenerate 1D classical commuting chord (N ≤ 2, dashed red). (b) Empirical
probability density of | det[1, U ]| over 10,000 random 4-species
sets on S 2 , sharply bounded
√
above by the exact Hadamard SIC-POVM ceiling 16/(3 3) ≈ 3.079 (Theorem 7).
(b) Sharp Hadamard Ceiling and Unique SIC-POVM Optimality:
det[1, U ] ≤

16
√ ,
3 3


Vol4 VU (Rmax ) ≤

4
πRmax
√ ,
9 3

(21)

with equality if and only if ui · uj = − 13 for all i ̸= j—that is, if and only if {E1 , E2 , E3 , E4 }
form a regular tetrahedral SIC-POVM (unique up to orthogonal transformation in O(3)).
By contrast, any planar or commuting configuration satisfies det[1, U ] = 0 and has zero 4D
viability volume.
Proof. In Pauli coordinates (r0 , ⃗r) ∈ R4 , the set of valid resource states σ ∗ ≻ 0 with Tr(σ ∗ ) ≤
Rmax is the truncated
4D light-cone D(Rmax ) := {(r0 , ⃗r) : 0 < r0 ≤ Rmax , ∥⃗r∥ < r0 },
R Rmax 4 3
π 4
whose 4D volume is 0
r) := 12 (r0 1 + U⃗r) =
3 πr0 dr0 = 3 Rmax . The linear map ΦU (r0 , ⃗
1
1
⊤
| det[1, U ]|, givr) maps D(Rmax ) onto VU (Rmax ) with Jacobian determinant 16
2 [1, U ](r0 , ⃗
4

max
ing Vol4 (VU (Rmax )) = πR48
| det[1, U ]|. Since | det[1, U ]| = 6 Vol3 (conv(u1 , . . . , u4 )), Eq. (20)
follows.
√
√
For (b), rescale the last three columns by q 3 to form W := [1, 3 U ] ∈ R4×4 . Every row
√
wi = (1, 3 ui ) has Euclidean norm ∥wi ∥2 = 1 + 3∥ui ∥22 = 2. By Hadamard’s determinant
inequality [18],
4
Y
√
3 3 det[1, U ] = | det(W )| ≤
∥wi ∥2 = 24 = 16,

i=1
4
πRmax
√
· 316
48
3

4

max
√ and Vol4 (VU (Rmax )) ≤
√
yielding | det[1, U ]| ≤ 316
= πR
(T32–T36, C11–C12).
3
9 3
Equality holds in Hadamard’s inequality if and only if the rows of W are mutually orthogonal:
0 = wi · wj = 1 + 3(ui · uj ) ⇐⇒ ui · uj = − 13 for all i ̸= j, characterizing the regular tetrahedron
uniquely up to O(3) (Figure 4).

11


7

Formal Verification, Exact-Q(i) Certificates, and Reproducibility

All algebraic cores, complex matrix identities, rational witnesses, and dynamical ODE properties
are verified by a four-pillar machine-checked suite executed in Linux on ovh-compute and
archived verbatim alongside this manuscript in the airr.science deposit (lean/, src/, tests/,
data/, and figures/ directories). In particular, the zero-import Lean 4.36.0 development proves
cleared-denominator integer polynomial cores (T01–T36, including the 9-variable 2×2 Master
Anticommutator Identity T07, dephasing commutator identity T08, PSD trace nonnegativity T10,
mandatory dephasing extinction T27, and Hadamard determinant T33), while continuous ODE
invariance, higher-dimensional operator traces, and real-analytic limits are proved in Sections 2–6
and cross-checked in exact Q(i) and pytest.
Verification Tier

Deposit Path

Checks / Metrics

Status

Lean 4.36.0 (zero-import)

lean/QuantumEcology.lean

PASS

Exact-Q(i) AST-pure

src/verify_zero_float.py

Adversarial ODE/spectral

tests/test_adversarial.py

300-DPI figures

src/generate_figures.py

36 theorems (T01–T36),
0 sorry,
BAD_AXIOMS=[]
16
SHA-256
certs
(C01–C16),
AST=[0,0,0,0,0]
87/87 tests (d = 2..5, 8D/18D ODEs,
Lyapunov, Hadamard)
4 visually audited multi-panel figures

PASS
PASS
PASS

Table 1: Summary of the four-pillar verification suite archived in the companion airr.science
deposit (MANIFEST_SHA256 = 3fb351f2f39f69e1..., full inventory in Appendix A).

8

Discussion and Open Problems

Non-commutative quantum ecology demonstrates that competitive exclusion is fundamentally an
algebraic-dimension phenomenon rather than a mere count of physical resource modes: replacing
a commutative d-dimensional resource algebra Rd by the non-commutative C ∗ -algebra Herm(Cd )
expands maximal stable biodiversity quadratically from d to d2 , while environmental dephasing
acts as a continuous dial interpolating back from d2 to d through exact transcritical extinction
cascades.
We conclude with three concrete open problems for the mathematical biology and quantum
information communities:
Open Problem 1 (Global Nonlinear Asymptotic Stability for Anisotropic Equilibria
(κ(σ ∗ ) > 1)). Theorem 4(a)–(b) proves unconditional local asymptotic stability for every
interior equilibrium (x∗ , σ ∗ ) with arbitrary spectral condition number κ(σ ∗ ) ∈ [1, ∞), while
part (c) proves global nonlinear asymptotic stability whenever σ ∗ = cId . Does there exist a
global convex operator Lyapunov functional V (x, σ) establishing global asymptotic stability on
d
∗
RN
>0 × Herm++ (C ) for arbitrary anisotropic σ ≻ 0, or can large-amplitude non-equilibrium
attractors coexist with a locally stable anisotropic equilibrium?
Open Problem 2 (High-Dimensional Coexistence Volume (d ≥ 3) and Zauner’s SIC-POVM
Conjecture). Theorem 7 proves via Hadamard’s inequality that for d = 2, regular tetrahedral
SIC-POVMs uniquely maximize the 4D mortality viability cone volume among all 4-species
rank-1 projective sets. For general d ≥ 3, consider d2 rank-1 projectors Ei = |ψi ⟩⟨ψi | and the d2 dimensional viability determinant | det[Tr(Ei Bk )]|. Do equiangular d-dimensional SIC-POVMs
1
(Tr(Ei Ej ) = d+1
for i ̸= j, conjectured by Zauner to exist for all d ≥ 2 [13]) uniquely maximize
2
the d -dimensional coexistence viability volume in every dimension d ≥ 3?

12


Open Problem 3 (Coherent Resource Hamiltonian −i[HR , σ] and Quantum Lotka–Volterra
Limit Cycles). Adding a non-commuting unitary resource Hamiltonian −i[HR , σ] to Eq. (3)
preserves Herm+ (Cd ) and contributes a skew-symmetric commutator term to Leff that breaks
the self-adjoint symmetry of the Master Identity (6). Can coherent resource precession −i[HR , σ]
destabilize an interior equilibrium via an Andronov–Hopf bifurcation, generating sustained quantum consumer–resource limit cycles or enabling > d2 oscillating species (a quantum Armstrong–
McGehee mechanism [7])?

A

Formal Verification Inventories

A.1

Lean 4.36.0 Zero-Import Constructive Theorems (T01–T36)

All 36 theorems in lean/QuantumEcology.lean compile under lean -DwarningAsError=true
with zero imports, zero sorry, zero Classical.choice, and zero ofReduceBool (BAD_AXIOMS=[]):

A.2

Theorems T01–T18

Theorems T19–T36

T01_quadratic_gause_separation
T02_hermitian_basis_count
T03_excess_species_at_least_two
T04_concrete_dimension_milestones
T05_lyapunov_operator_eigenvalue_pos
T06_psd_cone_invariance_boundary
T07_master_anticommutator_trace_identity_2x2
T08_dephasing_commutator_identity_2x2
T09_dephasing_commutator_nonneg
T10_psd_sandwich_trace_nonneg
T11_isotropic_lyapunov_cross_cancellation
T12_isotropic_lyapunov_dissipation_bound
T13_sic_povm_zero_sum
T14_sic_povm_tight_frame_isotropy
T15_sic_povm_pairwise_angle
T16_sic_povm_frame_inversion
T17_sic_povm_parseval_mortality
T18_closed_form_total_biomass_algebra

T19_witness_resource_positivity
T20_witness_initial_biomasses_positive
T21_witness_trace_conservation_gphi0
T22_witness_dephasing_slopes_sum
T23_witness_mortality_weighted_slope_zero
T24_witness_exact_extinction_threshold_863_192
T25_witness_species3_alive_at_first_threshold
T26_witness_collapsed_at_gphi5
T27_mandatory_dephasing_extinction
T28_universal_construction_supply_floor
T29_universal_construction_trace
T30_d3_witness_gershgorin_pos
T31_d4_witness_sixteen_species
T32_hadamard_tetrahedron_orthogonality
T33_hadamard_tetrahedron_determinant_16
T34_hadamard_gram_optimality
T35_viability_volume_constant_squared
T36_planar_configuration_zero_volume

Exact-Q(i) SHA-256 Certificate Inventory (C01–C16)

Generated by src/verify_zero_float.py (AST=[0,0,0,0,0], manifest SHA-256 3fb351f2f39f69e1...):
ID
C01
C02
C03
C04
C05
C06
C07
C08
C09
C10
C11
C12
C13
C14
C15
C16

Verified Statement

SHA-256 Prefix

2

Exact rank d of universal rank-1 projectors over Q(i) (d = 2, 3, 4)
Universal isotropic equilibria σ ∗ = Id , Λ0 ⪰ 23 Id (d = 2, 3, 4)
Master 4-term Operator-Lyapunov Identity over Q(i) in d = 2 (γϕ > 0)
Master 4-term Operator-Lyapunov Identity over Q(i) in d = 3 (γϕ > 0)
Exact nonlinear isotropic Lyapunov dissipation V̇ ≤ − γc0 ∥∆∥2F
Exact reduction to classical MacArthur–Tilman for commuting diagonal Ei
SIC-POVM tetrahedron frame isotropy
dot (−1/3)
P(4/3) and pairwise
P
Exact rational 4-species witness (a, b,
mi bi = 0,
bi = 15/257)
(4→3)
Exact rational extinction threshold γϕ
= 863/192 (x∗1 , x∗2 , x∗3 > 0)
Mandatory dephasing extinction proof across 4 rational mortality tuples
⊤
Hadamard orthogonality Wtet
Wtet = 4I4 , | det W | = 16, coeff2 = 1/243
Strictly suboptimal | det[1, U ]|2 < 256/27 for 4 non-tetrahedral sets
Exact 18 × 18 Jacobian trace Tr(J18 ) = −63/2 < 0 for d = 3, N = 9
High-dephasing diagonal projection rank collapse d2 → d (d = 2, 3, 4)
Compact trapping invariant bound Mmax = 16 on witness equilibrium
Dephasing-immune 4-species witness (σ ∗ = I2 , Λ0 eigs {5/2, 7/2})

13

0b5fffc13528e41c
ac0d52157150f5d4
d51812df6bd41f3e
7f997729669e589b
45cfa4c46dd9644c
df2160d01436a6ca
626eef2ae85e628b
7209cc2c5ac38fc3
61b89054fc451e12
2a1f4b1b00385245
083bf8f9059d5977
620106e8fa9fa5bc
ac69256af885a3b5
74d2ea69e7055a57
5062fd98603584d6
01bfb1d536096772


References
[1] Vito Volterra. Variations and fluctuations of the number of individuals in animal species
living together. ICES Journal of Marine Science, 3(1):3–51, 1928.
[2] Georgyi Frantsevich Gause. The Struggle for Existence. Williams & Wilkins, Baltimore,
1934.
[3] Garrett Hardin. The competitive exclusion principle. Science, 131(3409):1292–1297, 1960.
[4] Simon A. Levin. Community equilibria and stability, and an extension of the competitive
exclusion principle. The American Naturalist, 104(939):413–423, 1970.
[5] Robert MacArthur. Species packing and competitive equilibrium for many species. Theoretical Population Biology, 1(1):1–11, 1970.
[6] David Tilman. Resource Competition and Community Structure. Princeton University
Press, Princeton, NJ, 1982.
[7] Robert A. Armstrong and Richard McGehee. Competitive exclusion. The American
Naturalist, 115(2):151–170, 1980.
[8] Martin B. Plenio and Susana F. Huelga. Dephasing-assisted transport: quantum networks
and biomolecules. New Journal of Physics, 10(11):113019, 2008.
[9] Gregory D. Scholes, Graham R. Fleming, Lin X. Chen, Alán Aspuru-Guzik, Andreas
Buchleitner, David F. Coker, Gregory S. Engel, Rienk van Grondelle, Akihito Ishizaki,
David M. Jonas, Jeff S. Lundeen, James K. McCusker, Shaul Mukamel, Jennifer P. Ogilvie,
Alexandra Olaya-Castro, Mark A. Ratner, Frank C. Spano, K. Birgitta Whaley, and
Xiaoyang Zhu. Using coherence to enhance function in chemical and biophysical systems.
Nature, 543(7647):647–656, 2017.
[10] Lluís Eriksson. Non-commutative evolutionary dynamics: Quantum replicator flows,
coherence-protected polymorphism, and exact stability bounds. AIRR.SCIENCE Preprint
ARR-2026-31HZQD7CW79MQ8ES, 2026.
[11] Lluís Eriksson. Quantum chemical reaction network theory: Non-commutative deficiency, lindblad detailed balance, and exact stability bounds. AIRR.SCIENCE Preprint
ARR-2026-0F7TWRXXRA9NNBTB, 2026.
[12] Lluís Eriksson. Non-commutative quantum neural ion-channel gating and excitability: Viètetrisection firing thresholds, dephasing-triggered action potentials, and global bendixson–
dulac spiking ceilings. AIRR.SCIENCE Preprint ARR-2026-0XZ2Q78ANE90T85B, 2026.
[13] Joseph M. Renes, Robin Blume-Kohout, A. J. Scott, and Carlton M. Caves. Symmetric informationally complete quantum measurements. Journal of Mathematical Physics,
45(6):2171–2180, 2004.
[14] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
[15] Vittorio Gorini, Andrzej Kossakowski, and E. C. George Sudarshan. Completely positive
dynamical semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[16] Bean-San Goh. Global stability in many-species systems. The American Naturalist,
111(977):135–143, 1977.
14


[17] Josef Hofbauer and Karl Sigmund. Evolutionary Games and Population Dynamics. Cambridge University Press, Cambridge, 1998.
[18] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2013.

15
