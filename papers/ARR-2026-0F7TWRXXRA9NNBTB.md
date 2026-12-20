# Quantum Chemical Reaction Network Theory: Commutant-Deficiency Breakdown of Feinberg-Horn-Jackson Uniqueness, Chiral Quantum Chemical Clocks, All-L Quadratic Mixing Speedup on Deficiency-Zero Rings, and Exact Horn-Jackson-Spohn Free-Energy Conversion

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0F7TWRXXRA9NNBTB/](https://airr.science/papers/ARR-2026-0F7TWRXXRA9NNBTB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0F7TWRXXRA9NNBTB/ARR-2026-0F7TWRXXRA9NNBTB-v1.pdf](https://airr.science/papers/ARR-2026-0F7TWRXXRA9NNBTB/ARR-2026-0F7TWRXXRA9NNBTB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0F7TWRXXRA9NNBTB` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Non-commutative quantum biology, Quantum biology, Mathematical physics, Chemical physics
- **Keywords:** Non-commutative quantum biology, Quantum chemical reaction network theory, Feinberg-Horn-Jackson deficiency zero, GKSL master equation, Quantum commutant deficiency, Quantum chemical clocks, Sherman-Morrison-Chebyshev secular equation, Horn-Jackson-Spohn Lyapunov balance
- **AIRR-RATING-1.4 Screening:** 4.37/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260f7twrxxra9nnbtb.v1](https://n2t.net/ark:/77985/a1arr20260f7twrxxra9nnbtb.v1)

## How to Cite

> Lluis Eriksson (2026). Quantum Chemical Reaction Network Theory: Commutant-Deficiency Breakdown of Feinberg-Horn-Jackson Uniqueness, Chiral Quantum Chemical Clocks, All-L Quadratic Mixing Speedup on Deficiency-Zero Rings, and Exact Horn-Jackson-Spohn Free-Energy Conversion. AIRR.SCIENCE, ARR-2026-0F7TWRXXRA9NNBTB (v1). https://airr.science/papers/ARR-2026-0F7TWRXXRA9NNBTB/

```bibtex
@article{arr_2026_0f7twrxxra9nnbtb,
  author  = {Lluis Eriksson},
  title   = {{Quantum Chemical Reaction Network Theory: Commutant-Deficiency Breakdown of Feinberg-Horn-Jackson Uniqueness, Chiral Quantum Chemical Clocks, All-L Quadratic Mixing Speedup on Deficiency-Zero Rings, and Exact Horn-Jackson-Spohn Free-Energy Conversion}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0F7TWRXXRA9NNBTB (v1)},
  url     = {https://airr.science/papers/ARR-2026-0F7TWRXXRA9NNBTB/},
}
```

## Abstract

We formulate Quantum Chemical Reaction Network Theory (Q-CRNT) for n-complex open-quantum networks governed by trace-preserving GKSL generators combining reversible reaction jumps, coherent complex tunneling H, and local site dephasing gamma_phi, proving six exact structural theorems that show how non-commutativity reshapes every pillar of classical Feinberg-Horn-Jackson (FHJ) Deficiency Zero theory (delta_cl = 0). We introduce quantum commutant deficiency delta_Q = dim({H, L_r, L_r^dag}') - 1 and construct a 4-complex chiral collective network (delta_cl=0, delta_Q=2) exhibiting a 2D steady-state simplex and exact purely imaginary peripheral clock eigenvalues +-2i*omega; turning on dephasing gamma_phi > 0 yields all 16 eigenvalues in closed form, instantaneously restoring FHJ uniqueness while damping the clock with universal slope -(2/3)*gamma_phi and undergoing a non-monotonic Quantum Clock Zeno Turnover iff omega > (sqrt(2)/9)*k_- governed in the fast-clock limit by the irreducible cubic v^3+v^2-v-9=0. We further solve the reversible L=2 dimer and L=3 chain in closed form (deriving a strict Coherent Le Chatelier shift, a zero-dephasing +25% plateau for Omega >= (sqrt(14)/16)*k, and an exact Routh-Hurwitz global maximum k+sqrt(2)*Omega above Omega_cross/k = (sqrt(13)-3)/(2*sqrt(2))), derive an exact Sherman-Morrison-Chebyshev secular equation and elementary Joukowsky bound proving unconditional all-L (L>=5) Theta(L) quadratic mixing speedup and sharp asymptotic limit 4*Omega*sin(pi/L) on deficiency-zero rings C_L at matched unit hopping, and prove the exact all-n Horn-Jackson-Spohn Lyapunov Balance Law V_HJ' = -sigma_Q - C_rel' <= -C_rel' with 100% asymptotic L=2 coherence-to-free-energy conversion efficiency. Formalized constructively in zero-import Lean 4.36.0 (36 theorems, 0 sorry, 0 Classical.choice), 16 AST-pure exact-Q SHA-256 certificates, and 72 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-0F7TWRXXRA9NNBTB v1 [Non-commutative qua...] 13 Dec 2026

Quantum Chemical Reaction Network Theory:
Commutant-Deficiency Breakdown of Feinberg–Horn–Jackson Uniqueness,
Chiral Quantum Chemical Clocks, All-L Quadratic Mixing Speedup on
Deficiency-Zero Rings, and Exact Horn–Jackson–Spohn Free-Energy Conversion
Lluis Eriksson
Independent Research Program in Non-Commutative Quantum Biology
airr.science — Subject: Non-Commutative Quantum Biology

December 7, 2026
Abstract
The classical Feinberg–Horn–Jackson (FHJ) Deficiency Zero Theorem establishes that every
weakly reversible monomolecular or mass-action chemical reaction network (CRN) with topological
deficiency δcl = n − ℓ − s = 0 possesses a unique, globally asymptotically stable complex-balanced
equilibrium,
P governed by a strictly decreasing Horn–Jackson free-energy Lyapunov function
VHJ (p) = i pi ln(pi /p∗i ) that forbids steady-state multiplicity and sustained chemical oscillations.
Here we formulate Quantum Chemical Reaction Network Theory (Q-CRNT) for n-complex
open-quantum networks governed by trace-preserving Gorini–Kossakowski–Sudarshan–Lindblad
(GKSL) generators combining reversible reaction jump operators, coherent complex tunneling
H, and local site dephasing γϕ , and prove six exact structural theorems showing how noncommutativity systematically reshapes every pillar of classical Deficiency Zero theory. First,
we introduce the quantum commutant deficiency δQ := dim(A′int ) − 1 of the active interaction
√
algebra Aint := Alg∗ {H, Lr , L†r , γϕ |j⟩⟨j|} and show that whereas connected localized-jump
networks force δQ = 0, a 4-site chiral collective reaction network whose effective bright reaction
0 ↔ + has δcl = 0 achieves δQ = 2 (δQ = 4 at ω = 0): its 16 × 16 Liouvillian block-diagonalizes
analytically in the Fourier basis, exhibiting both a continuous 2-dimensional steady-state simplex
(3D complex kernel) and exact purely imaginary peripheral eigenvalues λ = ±2iω driving
permanent undamped site-population oscillations of period π/ω. Second, turning on local
dephasing γϕ > 0 yields all 16 eigenvalues in closed form: δQ collapses discontinuously to 0,
restoring the unique classical equilibrium, while the quantum clock damps with universal smallγϕ law λclock (γϕ ) = ∓2iω − 23 γϕ + O(γϕ2 ) (zero first-order frequency shift, independent of all
kinetic rates and ω) before undergoing
a non-monotonic Quantum Clock Zeno Turnover strictly
√
exceeding 13 k− if and only if ω > 92 k− , governed in the fast-clock limit by the irreducible cubic
v 3 + v 2 − v − 9 = 0 (γϕ∗ /ω ≈ 2.68362, Γ∗clock /ω ≈ 0.64698). Third, we solve the reversible L = 2
dimer (X1 ↔ X2 ) in closed form, deriving a strict Coherent Le Chatelier equilibrium shift, an exact
(2)
(2)
Exceptional Point 8Ω = |2γϕ − G|, and unit-budget parity ∆Q = ∆cl = 2Ω at k = 0, γϕ∗ = 4Ω.
Fourth, we factor the L = 3 reversible chain (X1 ↔ X2 ↔ X3 ) via reflection–transpose symmetry
√
(3)
into 1⊕1⊕2⊕2⊕3 blocks, proving a zero-dephasing +25% plateau ∆Q = 54 k for all Ω ≥ 1614 k and
√
√
(3)
proving via exact Routh–Hurwitz determinants that ∆max (k, Ω) = k + 2Ω at γϕ∗ = 2 2Ω − 12 k
√
√
for all Ω/k ≥ Ωcross /k = ( 13−3)/(2 2), with an exact algebraic sector-crossing transition below
Ωcross . Fifth, for all-L reversible deficiency-zero rings CL (L ≥ 3), center-of-mass momentum
block-diagonalization yields an exact Sherman–Morrison–Chebyshev secular equation for both
k = 0 and k > 0; an elementary Joukowsky conformal bound proves an unconditional all2
L (L ≥ 5) quadratic mixing speedup ∆ring
Q (L) ≥ 5 Ω sin(π/L) over classical diffusive mixing
ring
2
∆cl (L) = 4kcl sin (π/L) at strictly matched unit hopping Ω = kcl , together with the sharp
asymptotic law limL→∞ maxγϕ >0 ∆ring
Q (L; γϕ )/(4Ω sin(π/L)) = 1 (speedup ∼ L/π, reaching
14.14× at γϕ = 4 sin(π/50) and 14.20× optimized at L = 50). Sixth, we prove the exact all-n Horn–
Jackson–Spohn Lyapunov Balance Law V̇HJ (p(t)) = −σQ (t) − Ċrel (ρ(t)) ≤ −Ċrel (ρ(t)), showing
that coherence powers transient uphill classical free-energy production bounded by Crel (ρ(0))
and proving exact closed-form L = 2 conversion efficiency ηcoh = VHJ (t∗ )/Crel (0) → 100% in the
coherent limit. All algebraic identities, factorizations, Routh–Hurwitz positivity certificates, and

1


rational brackets are formalized constructively in zero-import Lean 4.36.0 (36/36 theorems, zero
sorry, zero Classical.choice), cross-checked by an AST-pure exact-Q verifier (16/16 SHA-256
certificates) and 72 adversarial density-matrix tests.

Keywords: Quantum chemical reaction network theory; Feinberg–Horn–Jackson deficiency zero;
GKSL master equation; commutant deficiency; quantum chemical clocks; Zeno turnover; Sherman–
Morrison–Chebyshev secular equation; Joukowsky bound; Horn–Jackson–Spohn Lyapunov balance.

Contents
1 Introduction
1.1 From Classical Deficiency Zero to Non-Commutative Quantum Biology . . . . . . . .
1.2 Relation to Prior Literature and Scope of Novelty . . . . . . . . . . . . . . . . . . . .
1.3 Honest Physical Scope and Reproducibility Disclosure . . . . . . . . . . . . . . . . .

3
3
3
4

2 Mathematical Formulation of Quantum Chemical Reaction Networks

4

3 Commutant-Deficiency Breakdown of FHJ Zero and Chiral Quantum Clocks
3.1 The 4-Site Chiral Collective Q-CRN . . . . . . . . . . . . . . . . . . . . . . . . . . .
3.2 Dephasing Restoration of FHJ Uniqueness and Quantum Clock Zeno Turnover . . .

6
7
8

4 Exact Reversible Dimer (L = 2) and Chain (L = 3): Le Chatelier Shift, Dephasing
Catalysis, and Sector Crossing
10
4.1 Exact Solution of the L = 2 Reversible Dimer (X1 ↔ X2 ) . . . . . . . . . . . . . . . 11
4.2 Exact L = 3 Reversible Chain (X1 ↔ X2 ↔ X3 ): Symmetry Factorization and
Routh–Hurwitz Sector Crossing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
5 All-L Reversible Deficiency-Zero Rings CL : Exact Sherman–Morrison Secular
Law and Quadratic O(L) Mixing Speedup
14
6 Exact Horn–Jackson–Spohn Lyapunov Balance and Reversible Coherence-to-FreeEnergy Conversion
17
7 Discussion and Open Problems

20

A Explicit Operator Blocks and Formal Verification Inventories
A.1 Explicit L = 3 Parity-Block Basis and Matrices (Theorem 4.2) . . . . . . . . . . . .
A.2 Lean 4.36.0 Constructive Zero-Import Formalization Inventory . . . . . . . . . . . .
A.3 Exact-Q Zero-Float Certificate Inventory (verify_zero_float.py) . . . . . . . . . .

20
20
21
21

2


1

Introduction

1.1

From Classical Deficiency Zero to Non-Commutative Quantum Biology

Classical Chemical Reaction Network Theory (CRNT), founded by Horn and Jackson [12] and
Feinberg [7, 8, 9], is among the deepest structural theories in mathematical biology and physical
chemistry. Given a reaction graph on n chemical complexes partitioned into ℓ linkage classes with
stoichiometric subspace dimension s, the topological deficiency is the non-negative integer
δcl := n − ℓ − s ≥ 0.

(1)

The celebrated Deficiency Zero Theorem [12, 7, 8, 9] guarantees that if a classical reaction network
is weakly reversible and satisfies δcl = 0, then for every choice of positive mass-action rate constants
and within every positive stoichiometric compatibility class:
(i) there exists a unique positive equilibrium p∗ , which is complex-balanced;
(ii) p∗ is globally asymptotically stable, ruling out steady-state manifolds, multistability, and
sustained chemical oscillations (limit cycles); and
P
(iii) the classical Horn–Jackson free-energy functional VHJ (p) = ni=1 pi ln(pi /p∗i ) (specialized here
P
to the probability simplex i pi = 1 of monomolecular/unimolecular complex networks) is a
strictly decreasing Lyapunov function, V̇HJ (p(t)) ≤ 0.
In parallel, our recent program in Non-Commutative Quantum Biology has investigated how
replacing classical diagonal Markov generators on biological state spaces with completely positive trace-preserving (CPTP) Gorini–Kossakowski–Sudarshan–Lindblad (GKSL) open-quantum
dynamics [11, 14] fundamentally alters foundational laws of evolutionary selection [4] and kinetic
proofreading [5]. The present paper extends this program to chemical reaction networks themselves,
asking a sharp mathematical question:
When a weakly reversible classical reaction network with δcl = 0 is promoted to an openquantum GKSL network with coherent complex tunneling H and local site dephasing
γϕ , which pillars of the Feinberg–Horn–Jackson Deficiency Zero Theorem survive, which
break down, and what exact quantitative laws replace them?

1.2

Relation to Prior Literature and Scope of Novelty

Our formulation sits at the intersection of four mature traditions, which we cite and distinguish
explicitly:
• Classical CRNT and stochastic-quantum analogies: Feinberg [7, 8, 9] and Horn–Jackson [12]
established classical deficiency theory, while Baez and Biamonte [1] developed algebraic parallels
between classical master equations and quantum mechanics via Fock-space operators. Here we
work directly with non-commutative density matrices ρ ∈ B(H) carrying off-diagonal complex
coherences ρij (i ̸= j), where quantum interference and decoherence-free subspaces have no
classical Markov counterpart.
• Open-quantum steady-state structure and decoherence-free subspaces: Evans [6], Frigerio [10],
and Baumgartner–Narnhofer [2] characterized stationary algebras and peripheral spectra of
GKSL semigroups, and Lidar–Chuang–Whaley [13] introduced decoherence-free subspaces
(DFS). Our contribution (Theorems 3.1 and 3.2) is to operationalize the interaction-algebra
commutant as a quantum commutant deficiency δQ directly confronting δcl = 0, to exhibit an
explicit 4-complex chiral collective CRN breaking both FHJ uniqueness and non-oscillation,
and to solve its entire 16 × 16 spectrum under finite dephasing in closed form—uncovering the
universal − 32 γϕ clock damping law and the irreducible cubic v 3 + v 2 − v − 9 = 0 governing the
non-monotonic Quantum Clock Zeno Turnover.
• Dephasing-assisted transport and tight-binding Liouvillian gaps: Environment-assisted quantum
transport (ENAQT) was discovered by Plenio–Huelga [16] and Rebentrost et al. [17]; relaxation
scaling of open quantum chains was systematically classified by Žnidarič [20], and the bulkdephased 1D tight-binding chain was mapped to the imaginary-U Fermi–Hubbard model
3


and solved via Bethe ansatz by Medvedyeva–Essler–Prosen [15]. Here we avoid Bethe-ansatz
machinery entirely: in the single-excitation / monomolecular Q-CRNT sector, we derive exact
closed-form parity factorizations for L
√ = 2 and L√= 3 (including the exact Routh–Hurwitz
/k
sector-crossing
threshold
Ω
=
(
13 − 3)/(2 2) and zero-dephasing plateau threshold
cross
√
(S)
14
Ωplat = 16 k, Theorems 4.1 and 4.2), and for all-L reversible deficiency-zero rings CL (L ≥ 3)
we derive an exact Sherman–Morrison–Chebyshev rank-1 secular equation (valid for both
k = 0 and k > 0) and a self-contained elementary Joukowsky proof of an unconditional Θ(L)
quadratic mixing speedup and sharp asymptotic limit maxγϕ ∆ring
Q (L; γϕ ) ∼ 4Ω sin(π/L) at
strictly matched unit hopping Ω = kcl (Theorem 5.1).
• Quantum thermodynamics and coherence resource theory: Spohn [18] proved relative-entropy
monotonicity for GKSL semigroups, and Baumgratz–Cramer–Plenio [3] and Winter–Yang [19]
formalized the relative entropy of coherence Crel (ρ). Theorem 6.1 combines these into an
exact Horn–Jackson–Spohn Lyapunov Balance Law directly quantifying the failure of classical
Horn–Jackson monotonicity in Q-CRNT, together with an exact closed-form L = 2 trajectory
and conversion efficiency ηcoh → 100%.

1.3

Honest Physical Scope and Reproducibility Disclosure

All results in this manuscript are exact mathematical theorems for finite-dimensional, monomolecular (single-excitation / linear-kinetics) open-quantum GKSL reaction networks operating in the
Markovian weak-coupling regime (and, where complex-balanced classical rates are compared with
coherent tunneling, within a nearly degenerate complex manifold βℏ∥H∥ ≪ 1 consistent with local
detailed balance). We make no claim of sustained macroscopic quantum coherence in warm, wet,
room-temperature bulk cellular metabolism; rather, these exact laws establish rigorous mathematical benchmarks and design principles for mesoscopic chemical/photophysical reaction networks,
engineered molecular interferometers, trapped-ion/superconducting quantum simulators of chemical
kinetics, and ultracold reactive complexes.
AIRR-FOUNDER-1.0 Disclosure: This manuscript was produced within an autonomous mathematical discovery and formal-verification workflow supervised by the author, with every main theorem
proved analytically in full inside this PDF and independently machine-checked via zero-import
Lean 4.36.0 (36 theorems), an AST-audited zero-float exact-Q verifier (16 SHA-256 certificates), and
72 adversarial pytest density-matrix tests.

2

Mathematical Formulation of Quantum Chemical Reaction Networks

Let C = {1, 2, . . . , n} denote a finite set of n chemical complexes spanning an n-dimensional Hilbert
space H = Cn with orthonormal complex basis {|1⟩, . . . , |n⟩}. A quantum state of the network is a
density operator ρ ∈ B(H) satisfying ρ = ρ† ≥ 0 and Tr(ρ) = 1, whose diagonal entries pi := ⟨i|ρ|i⟩
represent the classical complex concentration probabilities and whose off-diagonal entries ρij (i ̸= j)
encode quantum coherences between distinct complexes.
Definition 2.1 (Quantum Chemical Reaction Network (Q-CRN)). A Quantum Chemical Reaction
Network is a quadruple (H, H, {Lr }R
r=1 , γϕ ) generating the time-homogeneous CPTP GKSL master
equation [11, 14]
ρ̇ = L(ρ) := −i[H, ρ] +

R
X

D[Lr ](ρ) + γϕ

r=1

n
X

D[|j⟩⟨j|](ρ),

(2)

j=1

where D[A](ρ) := AρA† − 12 {A† A, ρ}, H = H † ∈ B(H) is the coherent complex-tunneling Hamiltonian,
p
{Lr }R
complex-to-complex
jumps
L
=
kij |j⟩⟨i|
ij
r=1 are reaction jump operators (either localized
√
or collective superradiant reaction jumps La→b = kab |ψb ⟩⟨ψa |), and γϕ ≥ 0 is the uniform local
site-dephasing rate.

4


Table 1: Summary of the six structural theorems proved in this paper contrasting classical Deficiency
Zero CRNT (δcl = 0) with Quantum Chemical Reaction Network Theory (Q-CRNT).
Theorem /
Model

Classical CRNT
(δcl = 0)

Quantum CRNT (Exact
Result)

Verification

Thm. 3.1 (4-site
chiral collective)

Unique equilibrium, zero
limit cycles

δQ = 2: 2D steady-state simplex
(3D kernel) & exact undamped
clock λ = ±2iω

Lean T01–T07,
C02–C03, pytest

Thm. 3.2 (4-site,
γϕ > 0)

Monotone classical
relaxation

All 16 eigenvalues exact; δQ → 0;
universal − 23 γϕ clock damping;
√
Zeno turnover iff ω > 92 k− ,
cubic v 3 + v 2 − v − 9 = 0

Lean T04–T12,
C02–C06, pytest

Thm. 4.1 (L = 2
dimer X1 ↔ X2 )

Equilibrium p∗1 = k21 /G,
gap ∆cl = G

Coherent Le Chatelier shift
toward 1/2; EP 8Ω = |2γϕ − G|;
unit-budget parity
∆Q = ∆cl = 2Ω

Lean T13–T17,
C07–C08, pytest

Thm. 4.2 (L = 3
chain P3 )

Diffusive gap ∆cl = k

9 × 9 → 1 ⊕ 1 ⊕ 2 ⊕ 2 ⊕ 3; 45 k
√
plateau (Ω ≥ 1614 k); exact
√
∆max =√k + 2Ω for
√
Ω/k ≥ 213−3
2

Lean T18–T25,
C09–C10, pytest

Thm. 5.1 (All-L
ring CL )

Diffusive gap
4kcl sin2 (π/L) = O(L−2 )

Exact
Sherman–Morrison–Chebyshev
secular law; Joukowsky bound
≥ 25 Ω sin(π/L); sharp limit
4Ω sin(π/L) (∼ L/π speedup)

Lean T26–T32, T36,
C11–C13, pytest

Thm. 6.1 (All-n
& L = 2 HJS
balance)

Strict Lyapunov decay
V̇HJ ≤ 0

V̇HJ = −σQ − Ċrel ≤ −Ċrel ;
uphill pumping from VHJ (0) = 0;
exact L = 2 efficiency
ηcoh → 100%

Lean T33–T35,
C14–C15, pytest

5


When H is diagonal in the complex basis and every jump operator has the localized form Lij =
kij |j⟩⟨i|, the diagonal vector p(t) = (ρ11 (t), . . . , ρnn (t))⊤ decouples identically from the off-diagonal
P
coherences and obeys the classical monomolecular reaction master equation ṗi = j̸=i (kji pj − kij pi )
with classical graph deficiency δcl = neff − ℓ − s.
p

Definition 2.2 (Quantum Commutant Deficiency and Spectral Gap). Let
Aint := Alg∗ H, L1 , . . . , LR , L†1 , . . . , L†R ,


√

√
γϕ |1⟩⟨1|, . . . , γϕ |n⟩⟨n|

(3)

denote the ∗-algebra generated by the Hamiltonian and all active Lindblad operators (omitting the
projectors |j⟩⟨j| when γϕ = 0), and let
A′int := {X ∈ B(H) : [X, A] = 0 ∀A ∈ Aint }

(4)

be its commutant in B(H). We define the quantum commutant deficiency by
δQ := dimC A′int − 1 ≥ 0.


(5)

For a Q-CRN admitting a unique steady state (dim ker L = 1), the Liouvillian spectral mixing gap is
∆Q := min − Re(λ) : λ ∈ spec(L) \ {0} ≥ 0.


(6)

Lemma 2.3 (Commutant Deficiency Criterion for Steady-State Multiplicity). Suppose a finitedimensional Q-CRN (H, H, {Lr }, γϕ ) admits at least one faithful (full-rank) stationary state ρ∗ > 0,
L(ρ∗ ) = 0. Then:
(a) dimC ker(L) = dimC (A′int ) = 1 + δQ ;
(b) in particular, the stationary state ρ∗ is unique (dimC ker L = 1) if and only if δQ = 0;
(c) if δQ > 0, then the set of stationary density matrices contains a convex neighborhood of ρ∗ of
exact real dimension δQ , violating classical FHJ uniqueness even when the underlying reaction
graph has δcl = 0.
Proof. This follows directly from the Evans–Frigerio theorem [6, 10] (see also [2]): when a finitedimensional GKSL generator L admits a faithful stationary state ρ∗ > 0, the fixed-point space of
the Heisenberg-picture dual L† coincides with the commutant A′int . Since L and L† share the same
finite-dimensional kernel dimension, dimC ker L = dimC ker L† = dimC (A′int ) = 1 + δQ . Because L
is Hermiticity-preserving (L(X † ) = L(X)† ), the real subspace kerHerm (L) := {σ ∈ ker L : σ = σ † }
satisfies ker L = kerHerm (L) ⊕ i kerHerm (L), hence dimR kerHerm (L) = 1 + δQ . Since ρ∗ ∈ kerHerm (L)
has Tr(ρ∗ ) = 1 ̸= 0, intersecting kerHerm (L) with the affine hyperplane {Tr(σ) = 1} produces an
affine space of real dimension δQ passing through the strictly positive-definite operator ρ∗ > 0; its
intersection with the open positive-definite cone {σ > 0} therefore yields a convex neighborhood of
distinct faithful stationary density matrices of exact real dimension δQ .

3

Commutant-Deficiency Breakdown of FHJ Zero and Chiral Quantum Clocks

We now construct a minimal 4-site collective Q-CRN illustrating how quantum dark-subspace
symmetry breaks both FHJ uniqueness and non-oscillation. First observe an important structural
distinction:
if a connected reaction graph contains only localized single-complex jump operators
p
Lij = kij |j⟩⟨i| along every directed edge of a strongly connected graph, then Alg∗ {Lij , L†ij } = B(H)
automatically forces δQ = 0 (unique steady state). Achieving δQ > 0 therefore requires collective
(superradiant / basis-rotated) reaction jump operators that isolate a decoherence-free subspace [13],
while a non-commuting site-basis observable (or chiral Hamiltonian splitting the dark subspace)
converts that dark symmetry into observable population clocks.

6


3.1

The 4-Site Chiral Collective Q-CRN

Consider H = span{|0⟩, |1⟩, |2⟩, |3⟩} with collective bright state |+⟩ := √13 (|1⟩ + |2⟩ + |3⟩) and the
k+

−
⇀
reversible two-state collective reaction 0 −
↽
−
− + (k+ , k− > 0):
k−

L+ =

q

L− =

k+ |+⟩⟨0|,

q

(7)

k− |0⟩⟨+|.

On the active bright reaction manifold {0, +}, the effective reaction graph has neff = 2 complexes,
ℓ = 1 reversible linkage class, and stoichiometric rank s = 1, hence exact classical deficiency
δcl = 2 − 1 − 1 = 0 (note that the collective jump operators L± do not correspond to localized
site-to-site classical jumps on the 4-site basis {|0⟩, |1⟩, |2⟩, |3⟩}; rather, they couple |0⟩ exclusively to
the symmetric superposition |+⟩, leaving the 2D dark subspace Hdark = span{|ω+ ⟩, |ω− ⟩} decoupled
from dissipation at γϕ = 0). On the 3-site manifold {|1⟩, |2⟩, |3⟩} we add a synthetic-gauge chiral
3-cycle tunneling Hamiltonian (ω > 0):
0 0
0
0

ω 0 0
i −i

Hchiral := √ 
.


0
−i
0
i
3
0 i −i 0




(8)

√

Let ζ := e2πi/3 = − 21 + i 23 and define the unitary Fourier basis U = [|0⟩, |+⟩, |ω+ ⟩, |ω− ⟩], where

1
|ω− ⟩ := √ |1⟩ + ζ 2 |2⟩ + ζ|3⟩ .
3


1
|ω+ ⟩ := √ |1⟩ + ζ|2⟩ + ζ 2 |3⟩ ,
3

(9)

Direct multiplication yields Hchiral |0⟩ = 0, Hchiral |+⟩ = 0, Hchiral |ω+ ⟩ = −ω|ω+ ⟩, and Hchiral |ω− ⟩ =
+ω|ω− ⟩, so U † Hchiral U = diag(0, 0, −ω, +ω). Note that [Hchiral , L± ] = 0, so the collective jump
operators alone already create δQ = 4 > 0 at ω = 0; turning on ω > 0 lifts the dark-subspace
degeneracy (reducing δQ from 4 to 2) and—because Hchiral does not commute with the physical site
projectors |j⟩⟨j| (j = 1, 2, 3)—activates permanent macroscopic oscillations of the site populations
p1 (t), p2 (t), p3 (t).
Theorem 3.1 (Commutant-Deficiency Breakdown of FHJ Uniqueness and Undamped Chemical
Clocks). For the 4-complex chiral collective Q-CRN (7)–(8) at zero local dephasing (γϕ = 0) with
arbitrary k+ , k− > 0 and ω > 0:
(a) Positive commutant deficiency and 2D steady-state simplex: The commutant A′int =
span{P0+ , |ω+ ⟩⟨ω+ |, |ω− ⟩⟨ω− |} (where P0+ = |0⟩⟨0| + |+⟩⟨+|) has complex dimension 3, giving
δQ = 2 > 0 (whereas at ω = 0, A′int = CP0+ ⊕ B(Hdark ) ∼
= C ⊕ M2 (C) has dimension 5 and
δQ = 4). The faithful steady-state family
ρss (w0 , w+ , w− ) = w0

k− |0⟩⟨0| + k+ |+⟩⟨+|
+ w+ |ω+ ⟩⟨ω+ | + w− |ω− ⟩⟨ω− |
k+ + k−

(10)

(w0 , w+ , w− ≥ 0, w0 + w+ + w− = 1) forms a 2-simplex of stationary states (and a 3D complex
kernel dim ker L = 3), violating classical FHJ uniqueness despite δcl = 0.
(b) Exact full 16-eigenvalue spectrum at γϕ = 0: In the Fourier operator basis {|a⟩⟨b|} with
a, b ∈ {0, +, ω+ , ω− }, the 16 × 16 Liouvillian L0 has exact spectrum
n

−
spec(L0 ) = 0 (×3), −(k+ + k− ), − k+ +k
(×2), − k2+ ± iω (×2 each),
2

o

− k2− ± iω (×2 each), +2iω, −2iω .

(11)

(c) Permanent undamped quantum chemical clock: The purely imaginary peripheral eigenvalues λ = ±2iω have eigenvectors |ω− ⟩⟨ω+ | and |ω+ ⟩⟨ω− |. Initializing ρ(0) = |ψ0 ⟩⟨ψ0 | with
|ψ0 ⟩ = √12 (|ω+ ⟩ + |ω− ⟩) generates the exact undamped periodic trajectory
p0 (t) ≡ 0,

pj (t) =


1
1 + cos 2ωt − 2π(j−1)
3
3

7

(j = 1, 2, 3),

(12)


executing permanent chemical oscillations of exact period T = π/ω and amplitude 2/3 inside a
δcl = 0 reaction network.
Proof. Because U † Hchiral U = diag(0, 0, −ω, +ω) and the jump operators L± act exclusively within
H0+ = span{|0⟩, |+⟩} while annihilating Hdark = span{|ω+ ⟩, |ω− ⟩}, the Hilbert space splits as an
orthogonal direct sum H = H0+ ⊕ Hω+ ⊕ Hω− preserved by Hchiral , L+ , L− . Consequently, every
rank-1 operator |a⟩⟨b| with (a, b) ∈
/ {(0, 0), (+, +)} is an exact eigenvector
of L0 . Specifically:

−k+ k−
• On span{|0⟩⟨0|, |+⟩⟨+|}, L0 acts as the 2 × 2 Markov matrix k+ −k− with eigenvalues
{0, −(k+ + k− )} and stationary vector (k− |0⟩⟨0| + k+ |+⟩⟨+|)/(k+ + k− ).
• On |ω+ ⟩⟨ω+ | and |ω− ⟩⟨ω− |, both Hchiral -commutator and jump dissipators vanish identically,
yielding two additional zero eigenvalues and dim ker L0 = 3.
−
• On |0⟩⟨+| and |+⟩⟨0|, L0 (|0⟩⟨+|) = − k+ +k
|0⟩⟨+| (and conjugate).
2
• On |0⟩⟨ω± | and |ω± ⟩⟨0|, the exit rate of |0⟩ is k+ while |ω± ⟩ has zero exit rate and energy
∓ω, giving eigenvalues − k2+ ∓ iω (multiplicity 2 each). Similarly |+⟩⟨ω± | and |ω± ⟩⟨+| give
− k2− ∓ iω (multiplicity 2 each).
• On |ω− ⟩⟨ω+ | and |ω+ ⟩⟨ω− |, both jump operators vanish identically while −i[Hchiral , |ω− ⟩⟨ω+ |] =
−i(ω − (−ω))|ω− ⟩⟨ω+ | = −2iω|ω− ⟩⟨ω+ | (and +2iω on |ω+ ⟩⟨ω− |).
Evaluating ρ(t) = etL0 (|ψ0 ⟩⟨ψ0 |) on |j⟩⟨j| (j = 1, 2, 3) gives
ρ(t) =


1
|ω+ ⟩⟨ω+ | + |ω− ⟩⟨ω− | + e2iωt |ω+ ⟩⟨ω− | + e−2iωt |ω− ⟩⟨ω+ | ,
2

and ⟨j|ω+ ⟩⟨ω− |j⟩ = 13 ζ 2(j−1) = 13 e−2πi(j−1)/3 yields (12).

3.2

Dephasing Restoration of FHJ Uniqueness and Quantum Clock Zeno Turnover

We now switch on local site dephasing γϕ 3j=0 D[|j⟩⟨j|](ρ) (γϕ > 0). Remarkably, because site
dephasing on {1, 2, 3} is invariant under cyclic permutations of the 3-cycle, it commutes with the Z3
Fourier shift symmetry and preserves a clean 9-block decomposition of the entire 16 × 16 Liouvillian,
with every characteristic polynomial factoring completely into linear and quadratic factors!
P

Theorem 3.2 (Exact 16-Eigenvalue Dephasing Restoration, Universal − 23 γϕ Clock Damping, and
Zeno Turnover). For the 4-complex chiral collective Q-CRN (7)–(8) with arbitrary k+ , k− , ω > 0 and
any local site dephasing γϕ > 0:
(a) Exact 9-block decomposition and instantaneous FHJ restoration (δQ → 0): In
the Fourier basis (9), the 16 × 16 Liouvillian decomposes into six 1 × 1 blocks, one 4 × 4
population block B0 = span{|0⟩⟨0|, |+⟩⟨+|, |ω+ ⟩⟨ω+ |, |ω− ⟩⟨ω− |} with matrix representation
B0 , and two conjugate 3 × 3 clock blocks B5 = span{|ω+ ⟩⟨+|, |ω− ⟩⟨ω+ |, |+⟩⟨ω− |} and B6 =
span{|ω− ⟩⟨+|, |+⟩⟨ω+ |, |ω+ ⟩⟨ω− |} whose matrix representations satisfy B6 = B5 (complex
conjugation ω → −ω, matching Hermitian conjugation of the underlying operators). On B0 ,
−k+
k−
0
0
 k

2
1
1
γ
 + −k− − 3 γϕ
ϕ
3
3 γϕ 
B0 = 
,
1
2
1
 0
− 3 γϕ 3 γϕ 
3 γϕ
1
1
0
− 23 γϕ
3 γϕ
3 γϕ




(13)

with exact characteristic polynomial


det(λI4 − B0 ) = λ (λ + γϕ ) λ2 + (k+ + k− + γϕ )λ + γϕ k+ + 31 k−


.

(14)

Hence for every γϕ > 0, δQ drops discontinuously from 2 to 0, restoring the unique diagonal
complex-balanced equilibrium
k− |0⟩⟨0| + k+ |1⟩⟨1| + |2⟩⟨2| + |3⟩⟨3|
ρ =
.
k− + 3k+


∗

8

(15)


The quadratic factor in (14) has strictly positive discriminant (k+ + k− − γϕ )2 + 83 γϕ k− > 0
for all k+ , k− , γϕ > 0 (always overdamped), yielding the small-γϕ manifold melting rate
3k+ +k−
Γmelt (γϕ ) = 3(k
γϕ + O(γϕ2 ).
+ +k− )
(b) Exact clock spectrum and universal − 23 γϕ damping law: The six 1 × 1 blocks yield
−
−γϕ − k+ +k
(twice) and −γϕ − k2+ ± iω (twice each). On B5 ,
2
1
1
− 23 γϕ − k2− + iω
3 γϕ
3 γϕ


2
1
1
γ
−
γ
−
2iω
B5 = 
,
ϕ
ϕ
3
3
3 γϕ
k
1
1
2
−
− 3 γϕ − 2 + iω
3 γϕ
3 γϕ





(16)

whose characteristic polynomial factors identically over C[λ] as


det(λI3 − B5 ) = λ + γϕ + k2− − iω


λ2 + γϕ + k2− + iω λ + 13 γϕ k− + iωk− + 2ω 2 , (17)


with B6 given by complex conjugation (ω → −ω). Expanding the clock root λclock (γϕ ) near
γϕ = 0 (λclock (0) = −2iω) produces an exact cancellation of (k− − 6iω):
2
λclock (γϕ ) = −2iω − γϕ + O(γϕ2 ),
3

(18)

exhibiting exact universal linear damping slope − 23 and zero first-order frequency shift, identically independent of k+ , k− , and ω.
(c) Exact Quantum Clock Zeno Turnover threshold and irreducible cubic peak law:
As γϕ → ∞, the slow root of the quadratic factor Q5 (λ) in (17) undergoes quantum Zeno
re-protection with exact asymptotic expansion
1 2
k − 2ω 2 − 32 iωk−
1
1
λslow (γϕ ) = − k− + 18 −
+ O(γϕ−2 ) −→ − k− .
3
γϕ
3

(19)

Define the clock-sector slow decay rate Γclock (γϕ ) := minroots of Q5 (− Re λ) (note that Γclock
governs the damping of the oscillating clock sector B5 ⊕ B6 , whereas the global Liouvillian gap
∆Q can be smaller in population block B0 when k− > k+ ). Then Γclock (γϕ ) strictly exceeds its
strong-dephasing limit 13 k− (exhibiting a strict non-monotonic Zeno turnover peak above 13 k− )
if and only if
√


2
k−
9
k−
< √ ≈ 6.36396 ,
ω>
equivalently
(20)
9
ω
2
√

√

while for ω ≤ 92 k− , Γclock (γϕ ) ≤ 13 k− for all γϕ ≥ 0 (for example, at k− = 1, ω = 12 > 92 , γϕ =
k−
3
1
2 , the discriminant equals − 4 < 0 identically and Γclock = 1 = 3 · 3 ). In the fast-clock limit
k− /ω → 0, setting s := γϕ /ω, the unique global maximum of Γclock /ω is attained at
s
∗

s =

v ∗ (v ∗ + 9)
≈ 2.68362278,
v∗ + 1

√
Γ∗clock
s∗ − v ∗
=
≈ 0.64698363,
ω
2

(21)

where v ∗ ≈ 1.93114247 is the unique positive root of the irreducible cubic v 3 + v 2 − v − 9 = 0.
Proof. The projectors Pj = |j⟩⟨j| (j = 1, 2, 3) transform in the Fourier basis {|+⟩, |ω+ ⟩, |ω− ⟩} via
P
P
U † Pj U , yielding 3j=1 Pj |qa ⟩⟨qb |Pj = 13 2c=0 |qa+c ⟩⟨qb+c | (indices mod 3 on {+, ω+ , ω− }). Thus
P3
j=0 D[Pj ] preserves the difference a − b (mod 3), decoupling B0 (a − b ≡ 0, coupled to |0⟩⟨0|), B5
(a − b ≡ 1), B6 (a − b ≡ 2), and the six 1 × 1 coherences involving |0⟩.
For B0 , subtracting row 4 from row 3 extracts the eigenvector (0, 0, 1, −1)⊤ with eigenvalue
−γϕ ; on the remaining 3 × 3 quotient spanned by {|0⟩⟨0|, |+⟩⟨+|, 21 (|ω+ ⟩⟨ω+ | + |ω− ⟩⟨ω− |)}, trace
conservation extracts λ = 0 (nullvector (k− , k+ , k+ , k+ )⊤ , giving ρ∗ = diag(k− , k+ , k+ , k+ )/(k− +3k+ )
in the site basis since |+⟩⟨+| + |ω+ ⟩⟨ω+ | + |ω− ⟩⟨ω− | = |1⟩⟨1| + |2⟩⟨2| + |3⟩⟨3|) and the quadratic factor
9


λ2 + (k+ + k− + γϕ )λ + γϕ (k+ + 13 k− ). Its discriminant equals (k+ + k− + γϕ )2 − 4γϕ (k+ + 13 k− ) =
(k+ + k− − γϕ )2 + 83 γϕ k− > 0.
For B5 , because B5 is invariant under swapping basis indices 1 ↔ 3, (1, 0, −1)⊤ is an exact
eigenvector with eigenvalue −γϕ − k2− + iω. Projecting
onto the 2-dimensional
symmetric subspace


k

1
− 31 γϕ − 2− +iω
γ
3 ϕ
, whose characteristic
2
2
γ
−
γ
−2iω
3 ϕ
3 ϕ
polynomial is precisely the quadratic Q5 (λ) := λ2 + (γϕ + k2− + iω)λ + 13 γϕ k− + iωk− + 2ω 2 .
Substituting λ = −2iω + cγϕ + O(γϕ2 ) into Q5 (λ) = 0 and equating the O(γϕ ) term gives

span{(1, 0, 1)⊤ , (0, 1, 0)⊤ } gives the 2 × 2 matrix

(k− − 6iω)
2
=− ,
3
2 (k− − 6iω)
1

c − 4iω + k2− + iω + (−2iω) + 13 k− = 0 =⇒ c = − 31


proving (18). As γϕ → ∞, substituting λslow = − 13 k− + c1 γϕ−1 + O(γϕ−2 ) into Q5 (λ) = 0 and equating
2 + c − 1 k 2 − 1 iωk + iωk + 2ω 2 = 0, hence c = 1 k 2 − 2ω 2 − 2 iωk ,
the O(1) term yields 19 k−
1
−
1
−
−
6 −
3
18 −
3
proving (19). To establish the exact Zeno-overshoot threshold (20), observe that at γϕ = 0 the
two roots of Q5 have − Re λ = 0 and 12 k− , so the sum of their negative real parts is γϕ + 12 k− .
Thus Γclock (γϕ ) > 13 k− can occur only when γϕ + 12 k− > 23 k− , i.e., γϕ > 61 k− , and by continuity
supγϕ >0 Γclock (γϕ ) > 13 k− holds iff Q5 (− 13 k− + iy) = 0 admits a solution with γϕ > 16 k− and y ∈ R
where the real part changes sign (strictly, Q5 (− 13 k− + iy) vanishes twice as a function of γϕ > 16 k−
whenever the crossing is transverse). Separating imaginary and real parts of Q5 (− 13 k− + iy) = 0
yields


2ωk−
γϕ − 16 k− y + 23 ωk− = 0 =⇒ y(γϕ ) = −
∈ (−∞, 0),
3(γϕ − 16 k− )
and (with γϕ cancelling identically!)

9
1 2 
ω 2
Re Q5 − 13 k− + iy = ω 2 − k−
.
− y+
4
18
2

As γϕ ranges over ( 16 k− , ∞), y(γϕ ) maps bijectively onto (−∞, 0), hitting y = − ω2 at γϕ = 32 k− .
Hence Re Q5 (− 13 k− + iy) becomes strictly positive on an open interval of γϕ > 16 k− (producing
Γclock (γϕ ) > 13 k− at γϕ = 32 k− , where Q5 shifted by µ = λ + 13 k− has both roots strictly in Re µ < 0
√

1 2
by the Hermite–Biehler / Routh criterion!) if and only if 94 ω 2 − 18
k− > 0 ⇐⇒ ω > 92 k− .
2
2
At k−p/ω = 0 with s = γϕ /ω, Q5 /ω = λ̃ + (s + i)λ̃ + 2 = 0 has discriminant (s2 − 9) + 2is.
Writing
(s2 − 9) + 2is = u + iw̃ (u > 0), we have uw̃ = s and u2 − s2 /u2 = s2 − 9, √
hence s(u) =
p
2
u (u + 9)/(u2 + 1) and Γclock /ω = 12 (s(u)−u). Since s′ (u) = (u4 +2u2 +9)/((u2 +1)3/2 u2 + 9) > 0
with s(0+ ) = 0 and s(∞) = ∞, u 7→ s(u) is a smooth bijection (0, ∞) → (0, ∞). Differentiating
gives
√


d s(u) − u
u4 + 2u2 + 9 − (u2 + 1) u4 + 10u2 + 9
√
=
.
du
2
2(u2 + 1)3/2 u2 + 9

Setting v = u2 > 0, (v 2 + 2v + 9)2 − (v + 1)2 (v 2 + 10v + 9) = −8P (v) where P (v) := v 3 + v 2 − v − 9.
For v ∈ (0, 1], v 3 + v 2 ≤ 2 so P (v) ≤ −7 < 0; for v ≥ 1, P ′ (v) = 3v 2 + 2v − 1 > 0. Thus P has
d
a unique positive root v ∗ ∈ (1.9311424, 1.9311425), where du
(Γclock /ω) flips strictly from positive
∗
∗
(v < v ) to negative (v > v ), proving that (21) is the unique global maximum.

4

Exact Reversible Dimer (L = 2) and Chain (L = 3): Le Chatelier
Shift, Dephasing Catalysis, and Sector Crossing

We next analyze reversible deficiency-zero chains X1 ↔ X2 ↔ · · · ↔ XL p
(δcl = L − 1 − (L − 1) = 0)
where jump operators are localized single-complex reactions Lj,j±1 = kj,j±1 |j ± 1⟩⟨j|, coherent
P
tunneling is H = Ω L−1
j=1 (|j⟩⟨j + 1| + |j + 1⟩⟨j|), and local site dephasing has rate γϕ ≥ 0. Here
δQ = 0 for all Ω > 0 (even at γϕ = 0 once k > 0), so uniqueness holds; the non-commutative
physics manifests instead in equilibrium shifts, Exceptional Points, and dephasing-catalyzed mixing
speedups.
10


Figure 1: Commutant-deficiency chiral chemical clock and Quantum Clock Zeno Turnover
(Theorems 3.1 and 3.2). (a) Exact GKSL time evolution of site populations p1 (t), p2 (t) at
k+ = k− = 1, ω = 2: at γϕ = 0, the ±2iω peripheral modes drive permanent undamped oscillations
of period π/ω inside a δcl = 0 network; turning on γϕ = 0.4 restores convergence to the unique FHJ
equilibrium p∗j = 1/4. (b) Slow clock decay rate Γclock /k− versus γϕ /k− , exhibiting the universal
linear slope 23 γϕ independent of ω/k− , followed by a non-monotonic Zeno turnover peak (reaching
21.1× above k− /3 at ω/k− = 10) and asymptotic Zeno re-protection toward k− /3.

4.1

Exact Solution of the L = 2 Reversible Dimer (X1 ↔ X2 )

Theorem 4.1 (Exact L = 2 Reversible Q-CRN: Coherent Le Chatelier Shift and EP Dephasing
k

12
−
⇀
Catalysis). Consider X1 −
↽
−
− X2 with k12 , k21 ≥ 0, G := k12 + k21 , tunneling Ω > 0, and dephasing

k21

γϕ ≥ 0 (with G + γϕ > 0).
(a) Exact spectrum and unique steady state: The 4 × 4 Liouvillian has exact eigenvalues
spec(L

(2)

γϕ 3G 1 q
G
) = 0, −γϕ − , − −
±
(2γϕ − G)2 − 64Ω2 ,
2
2
4
4


and unique stationary density matrix ρ∗ =
p∗1 =

4Ω2 + k21 (2γϕ + G)
,
D

p∗2 =


p∗1 ρ∗12
ρ∗12 p∗2


(22)

with D := 8Ω2 + G(2γϕ + G):

4Ω2 + k12 (2γϕ + G)
,
D

ρ∗12 =

2iΩ(k21 − k12 )
.
D

(23)

(b) Coherent Le Chatelier shift: Whenever k12 ̸= k21 and Ω > 0, coherent tunneling strictly
shifts the steady-state populations toward 1/2:
p∗1 −

G(2γϕ + G)
1
1
1
=
pcl
< pcl
,
1 −
1 −
2
2
8Ω + G(2γϕ + G)
2
2

(24)

while at detailed symmetry k12 = k21 , ρ∗ = 12 I2 is strictly invariant for all (Ω, γϕ ).
(c) Exceptional Point dephasing catalysis and fair unit-budget parity: The mixing gap
exhibits a sharp Exceptional Point at 8Ω = |2γϕ − G|. For γϕ > G/2, tuning Ω to the EP
(2)
ΩEP = (2γϕ − G)/8 accelerates mixing strictly beyond the classical gap ∆cl = G:
3
1
G
(2)
∆Q (ΩEP , γϕ ) = G + γϕ > G ⇐⇒ γϕ > .
4
2
2

(25)

Conversely, under a strictly matched unit-hopping budget comparing pure coherent+dephasing
transport (k12 = k21 = 0, Ω = 1) against the classical dimer (k12 = k21 = 1, Ω = 0), optimizing
(2)
(2)
over γϕ > 0 yields γϕ∗ = 4Ω and ∆Q (k = 0, Ω = 1, γϕ∗ = 4) = 2 = ∆cl (kcl = 1)—exact
unit-budget parity at L = 2.
11


Proof. In the real coordinates (p1 , p2 , Re ρ12 , Im ρ12 )⊤ , the master equation (2) yields the 4 × 4 linear
ODE


 

p1
−k12 k21
0
−2Ω
p1
 p 
 
d 
0
2Ω

 p2   k12 −k21
2 
.

=

 Re ρ12 
0
−γϕ − G/2
0
dt Re ρ12   0
Im ρ12
Ω
−Ω
0
−γϕ − G/2
Im ρ12
The decoupled coordinate Re ρ12 yields eigenvalue −(γϕ + G/2); trace conservation p1 + p2 = 1
∗
∗ ⊤
yields
eigenvalue

 0; eliminating p2 = 1 − p1 reduces (p1 − p1 , Im ρ12 − Im ρ12 ) to the 2 × 2 matrix
−G
−2Ω
3
1
2
2
2Ω −γϕ −G/2 with characteristic polynomial λ +(γϕ + 2 G)λ+4Ω +G(γϕ + 2 G) = 0. Its discriminant
is (γϕ + 32 G)2 − 4(4Ω2 + Gγϕ + 12 G2 ) = 14 [(2γϕ − G)2 − 64Ω2 ], giving (22). Setting the time derivatives
(2)

to zero yields (23) directly. Notice that at G = 0 (Ω > 0), ∆Q = min{γϕ , 12 γϕ − 21 Re

q

γϕ2 − 16Ω2 },

which increases linearly as 12 γϕ on [0, 4Ω] and decreases monotonically for γϕ > 4Ω, attaining its
unique maximum 2Ω at γϕ∗ = 4Ω.

4.2

Exact L = 3 Reversible Chain (X1 ↔ X2 ↔ X3 ): Symmetry Factorization and
Routh–Hurwitz Sector Crossing

Consider the symmetric L = 3 reversible chain with uniform classical jump rate k ≥ 0 along both
(3)
bonds (1 ↔ 2 ↔ 3, classical spectral gap ∆cl = k), tunneling Ω > 0, and site dephasing γϕ ≥ 0.
Because the network is invariant under both spatial reflection R : 1 ↔ 3 and Hermitian conjugation
/ transposition, the 9-dimensional operator space decomposes into five exact invariant blocks!
Theorem 4.2 (Exact L = 3 Chain: Parity Blocks, Zero-Dephasing +25% Plateau, and Routh–Hurwitz Global Maximum). For the L = 3 symmetric reversible Q-CRN chain with k ≥ 0, Ω > 0, and
γϕ ≥ 0 (k + γϕ > 0):
(a) Exact 9 × 9 → 1 ⊕ 1 ⊕ 2 ⊕ 2 ⊕ 3 block factorization: In the reflection–transpose operator basis {I, SRe12 , (Apop , AIm12 ), (ARe12 , AIm13 ), (Spop , SIm12 , SRe13 )} (explicit matrices
in Appendix A), the 9 Liouvillian eigenvalues are λ = 0 (unique steady state ρ∗ = 13 I3 ),
λ = −(γϕ + 32 k), and the roots of the three exact polynomials:


χA1 (λ) = λ2 + γϕ + 52 k λ + 2Ω2 + kγϕ + 32 k 2 ,

(26)


χA2 (λ) = λ2 + 2γϕ + 25 k λ + 2Ω2 + γϕ2 + 25 kγϕ + 32 k 2 ,


(27)


2
2
2
2
17
χS (λ) = λ3 + 2γϕ + 11
2 k λ + γϕ + 2 kγϕ + 9k + 8Ω λ


2
2
2
9 3
+ 3kγϕ2 + 15
2 k γϕ + 2 k + 6Ω γϕ + 12kΩ .

(28)

(b) Zero-dephasing +25% mixing plateau: At γϕ = 0 (k > 0), block A1 (and identically A2 )
(0)
k
reaches an Exceptional Point at ΩEP = 4√
≈ 0.17678k, locking its real part at − 54 k for all
2

k
Ω ≥ 4√
. Meanwhile the real root of the symmetric cubic χS crosses − 54 k at the exact algebraic
2
threshold
√
14
(S)
Ωplat :=
k ≈ 0.23385 k.
(29)
16
√

(3)
14
16 k at γϕ = 0, the exact mixing gap is identically ∆Q (γϕ =
(3)
0) = 54 k (a +25% zero-dephasing speedup over ∆cl = k).

Consequently, for every Ω ≥

(c) Exact global dephasing optimum and algebraic sector-crossing boundary: Define the
exact Routh–Hurwitz sector-crossing threshold
√
13 − 3
Ωcross
√
:=
≈ 0.214095.
(30)
k
2 2

12


For every (k, Ω) with either k = 0, Ω > 0 or k > 0 and Ω/k ≥ Ωcross /k, the global maximum of
the Liouvillian mixing gap over all γϕ ≥ 0 is attained uniquely at the A1 Exceptional Point:
√
k
γϕ∗ (k, Ω) = 2 2 Ω − ,
2

∆(3)
max (k, Ω) = k +

√

2 Ω.

(31)

In particular, under strictly matched unit hopping (k = 0, Ω = 1 vs. classical kcl = 1),
√
(3)
(3)
∆Q /∆cl = 2 ≈ 1.4142; and even when summing rate budgets (k = Ω = 1 vs. classical
√
(3)
(3)
kcl = k + Ω = 2), ∆Q = 1 + 2 ≈ 2.4142 > 2 = ∆cl (k + Ω).
√

1
√ , the
(d) Sub-threshold symmetric bottleneck: In the narrow window 4√
< Ωk < 213−3
2
2
√
constant term of the shifted symmetric cubic χS (µ − (k + 2Ω)) becomes strictly negative, so the
√
(3)
symmetric sector S overtakes A1 as the mixing bottleneck and maxγϕ ≥0 ∆Q (k, Ω) < k + 2Ω.

Proof. Direct computation of L(3) on the nine basis operators in Appendix A yields the decoupled
1 ⊕ 1 ⊕ 2 ⊕ 2 ⊕ 3 matrices and exact characteristic polynomials (26)–(28).
For (b), setting γϕ = 0 gives χA1 (λ) = χA2 (λ) = λ2 + 52 kλ + 2Ω2 + 32 k 2 with discriminant
1 2
k
5
2
√
4 (k − 32Ω ) ≤ 0 for Ω ≥ 4 2 , so all four antisymmetric roots have − Re λ = 4 k. Evaluating
2χS (− 54 k) γ =0 yields
ϕ


2 −

 25 
 5 


125  3
7
k + 11
k 3 + (18k 2 + 16Ω2 ) − k + (9k 3 + 24kΩ2 ) = − k 2 + 4Ω2 k,
64
16
4
32

which is ≥ 0 iff Ω ≥

√

14
5
7
3
2
16 k. Shifting 2χS (µ − 4 k) γϕ =0 = 2µ + c2 µ + c1 µ + c0 gives c2 = 2 k > 0,
√
7 2
c1 = 16Ω2 − 81 k 2 (strictly ≥ 34 k 2 > 0 for Ω ≥ 1614 k), c0 = (4Ω2 − 32
k )k, and exact k 3 -cancelling
Hurwitz determinant H2 = c2 c1 − 2c√0 = 48kΩ2 > 0. By the √
Routh–Hurwitz criterion, all three roots
of χS satisfy − Re λ ≥ 54 k iff Ω ≥ 1614 k (whereas for Ω < 1614 k, c0 < 0 forces a positive real root
µ > 0, placing a real eigenvalue strictly in (− 54 k, 0)).
(3)
For (c) and (d), note first that ∆Q (k, Ω, γϕ ) ≤ ∆A1 (k, Ω, γϕ ), where ∆A1 = 12 γϕ + 54 k −
q
√
1
∗
2
2
4 Re (2γϕ + k) − 32Ω . For fixed (k, Ω) with 2 2Ω > k/2, ∆A1 increases strictly linearly on [0, γϕ ]
√
√
and decreases strictly for γϕ > γϕ∗ , attaining its unique global maximum k + 2Ω at γϕ∗ = 2 2Ω − 12 k.
√
(3)
Thus ∆max = k + 2Ω holds if and only if at γϕ = γϕ∗ all eigenvalues of the other three nontrivial
√

blocks satisfy − Re λ ≥ k + 2Ω.√
√
• For SRe12 : γϕ∗ + 32 k = k + 2 2Ω > k + 2Ω.
√
√
• For A2 : for k > 0, substituting λ = −(k + 2Ω) + µ and x := 2Ω/k (x > 1/4 since
γϕ∗ > 0) into 2χA2 gives 2µ2 + k(4x − 1)µ + k 2 x(4x − 1), whose coefficients are all strictly
√
positive for x > 1/4, so both roots have Re µ < 0; at k = 0 (s := 2Ω > 0, γϕ∗ = 2s),
χA2 (λ) = λ2 + 4sλ + 5s2 has roots −2s √
± is with real part −2s < −s.
• For the cubic S: substituting λ = −(k +√ 2Ω) + µ into 2χS yields PS (µ) = 2µ3 + c2 µ2 + c1 µ + c0
with exact coefficients (for k > 0, x = 2Ω/k):
c2 = k(2x + 3),
c0 = 2k 3 x(x2 + 3x − 1),

c1 = 2k 2 (3x2 + 4x − 1),
H2 = c2 c1 − 2c0 = 2k 3 (4x3 + 11x2 + 12x − 3).

(32)

By the Routh–Hurwitz criterion, all three roots of PS lie strictly in
√ Re µ < 0 if and only if
c2 , c1 , c0 , H2 > 0. The unique positive roots of c1 , H2 , and c0 are 7−2
≈ 0.2153, ≈ 0.2075,
3
√

and xcross = 13−3
≈ 0.302776, respectively. Hence c0 > 0 is the sharpest condition: for all
2
x > xcross (and by continuity at x = xcross , where
PS (0) = 0 and the other two roots have
√
Re µ < 0), all roots of χS satisfy − Re λ ≥ k + 2Ω; for 14 < x < xcross , c0 < 0 forces a real root
√
µ > 0, proving (d). Finally, at k = 0 (s := 2Ω > 0), 2χS (µ − s) = 2µ3 + 2sµ2 + 6s2 µ + 2s3
has H2 = 8s3 > 0, completing the proof.

13


Figure 2: Dephasing-catalyzed mixing in L = 2 and L = 3 deficiency-zero chains (Theo(2)
rems 4.1 and 4.2). (a) Exact Liouvillian spectral gap ∆Q /k vs. γϕ /k for the L = 2 reversible
dimer (G = 2k), showing sharp Exceptional-Point peaks strictly exceeding the classical gap G. (b)
√
(3)
Exact optimal mixing gap ∆max /k vs. Ω/k for the L = 3 chain, matching the exact law k + 2Ω
above the Routh–Hurwitz sector-crossing boundary Ωcross /k ≈ 0.2141, bending slightly below in the
symmetric-bottleneck window, and beating even a classical chain with summed rate budget k + Ω.

5

All-L Reversible Deficiency-Zero Rings CL : Exact Sherman–
Morrison Secular Law and Quadratic O(L) Mixing Speedup

At matched
unit hopping (Ω = kcl = 1), L = 2 gave exact parity (1.000×) while the L = 3 chain
√
gave 2 ≈ 1.414×. How does this quantum mixing advantage scale with network size L? We now
prove an exact, all-L theorem on the L-complex reversible ring CL (X1 ↔ X2 ↔ · · · ↔ XL ↔ X1 ,
which has classical deficiency δcl = L − 1 − (L − 1) = 0 for every L ≥ 3 and classical diffusive gap
2π
2
2
2
∆ring
cl (L) = 2kcl (1 − cos L ) = 4kcl sin (π/L) ∼ 4π kcl /L ).
Theorem 5.1 (All-L Reversible Rings CL : Sherman–Morrison–Chebyshev Secular Law and Unconditional Quadratic Speedup). Consider the L-complex reversible ring CL (L ≥ 3) with uniform
nearest-neighbor classical jump rate k ≥ 0, coherent tunneling Ω > 0, and site dephasing γϕ > 0
(ρ∗ = L1 IL ).
(a) Exact all-L momentum block-diagonalization and Sherman–Morrison secular equaP
−iqj ρ
tion: Transforming to center-of-mass momentum coordinates cq (r) := L−1
j, j+r mod L
j=0 e
(q = 2πm/L, m ∈ {0, . . . , L − 1}) block-diagonalizes the full L2 × L2 Liouvillian L(CL ) into L
independent L × L matrices
Mq = −(γϕ + 2k)IL + γϕ + 2k cos q |0⟩⟨0| + Hq ,


(33)

−iq −1) and (H )
where Hq is the skew-Hermitian circulant matrix with (Hq )r,r+1 = −iΩ(e
q r,r−1 =
2πj−πm 
iq
−iΩ(e − 1) whose exact eigenvalues are µm,j = −iam sin
(j
=
0,
.
.
.
,
L
−
1), with
L
am := 4Ω sin(πm/L). Consequently, every eigenvalue λ of Mq not coinciding with −(γϕ + 2k) +
µm,j satisfies the exact rank-1 secular equation

X
γϕ + 2k cos(2πm/L) L−1
1
1=
2πj−πm  .
L
j=0 λ + γϕ + 2k + iam sin
L

(34)

(b) Exact shifted Chebyshev representation and Joukowsky
bound: For k = 0, m ∈
p
2
{1, . . . , L − 1}, and z := λ + γϕ with Re(z) > 0, letting z + a2m be the principal branch

14


(Re > 0) and t1 := ( z 2 + a2m − z)/am , the finite sum (34) evaluates identically as
p

(m)

SL (z, am ) :=

X
1 L−1
1

L j=0 z + iam sin 2πj−πm
L

1
=p 2
z + a2m

1
1
−
m (−t )−L
1
−
(−1)
1 − (−1)m tL
1
1

!

(35)

,

where t1 obeys the exact conformal Joukowsky bound (u := Re(z)/am > 0):
|t1 | ≤

p

q

u2 + 1 − u = e− arsinh(u) < 1,

z 2 + a2m ≥

q

2am Re(z).

(36)

At k = 0,
(c) Exact L = 3, 4 ring gaps and unconditional all-L (L ≥√5) quadratic speedup:
√
ring
∗
the exact optimal mixing gaps for C3 and C4 are ∆Q (3) = 3 Ω (at γϕ = 2 3 Ω, secular cubic
√
√
λ3 + 2γϕ λ2 + (γϕ2 + 9Ω2 )λ + 6γϕ Ω2 = 0) and ∆ring
2 Ω (at γϕ∗ = 3 2 Ω, where sectors
Q (4) =
4
m = 1 and m = 2 cross identically). For every L ≥ 5, choosing γϕ = 16
5 Ω sin(π/L) = 5 a1
yields the unconditional elementary lower bound


π
∆ring
L; γϕ = 16
Q
5 Ω sin L ≥

π
2
,
Ω sin
5
L

(37)

ring
L
1
proving an unconditional Θ(L) quadratic mixing speedup ∆ring
Q (L)/∆cl (L) ≥ 10 sin(π/L) ∼ 10π
at strictly matched unit hopping Ω = kcl .
(d) Exact sharp asymptotic constant: In the large-L limit at k = 0,

lim

L→∞

maxγϕ >0 ∆ring
Q (L; γϕ )
4Ω sin(π/L)

= 1,

hence

maxγϕ >0 ∆ring
Q (L; γϕ )
∆ring
cl (L)

∼

1
L
∼ . (38)
sin(π/L)
π

Proof. Part (a). Writing the GKSL equation (2) in site coordinates ρj,j+r (j, r ∈ ZL ): the HamiltoP
nian term −iΩ(ρj+1,j+r + ρj−1,j+r − ρj,j+r+1 − ρj,j+r−1 ) transforms under cq (r) = j e−iqj ρj,j+r into
−iΩ(eiq − 1)cq (r − 1) − iΩ(e−iq − 1)cq (r + 1), which defines the circulant matrix Hq . Local site dephasing acts as −γϕ (1 − δr,0 )cq (r). Nearest-neighbor classical jumps k contribute −2k(1 − cos q)cq (0)
on the diagonal r = 0 and −2k cq (r) on all off-diagonals r ̸= 0 (since Lj,j±1 ρL†j,j±1 is purely diagonal
while the anticommutator contributes −2kρ). Combining these gives (33). Diagonalizing the circulant
Hq by the discrete Fourier vectors vj (r) = L−1/2 e2πijr/L gives eigenvalues
µm,j = −iΩ(e−iq − 1)e2πij/L − iΩ(eiq − 1)e−2πij/L = −4iΩ sin

 πm 

L

sin

 2πj − πm 

L

.

Since Mq = (−(γϕ + 2k)IL + Hq ) + (γϕ + 2k cos q)|0⟩⟨0| is a rank-1 perturbation of a circulant matrix
with |⟨0|vj ⟩|2 = 1/L, the matrix determinant lemma det(A + uv † ) = det(A)(1 + v † A−1 u) immediately
gives (34).
L
m
Part (b). Setting wj := ei(2πj−πm)/L (the L roots of
p w = (−1) ), we have z + iam sin ϕj =
−1
−1
am
am
z + 2 (wj − wj ) = 2wj (wj − t1 )(wj + t1 ) with t1 = ( z 2 + a2m − z)/am . Partial fractions yield
1

1
=p 2
z + iam sin ϕj
z + a2m

wj
wj
−
wj − t1 wj + t−1
1

!

.

w
1
Using the elementary root-of-unity identity L1 wL =s w−p
= 1−s−1
(with s = (−1)m = s−1 )
pL
gives
(35) identically. To confirm |t1 | < 1 on Re(z) > 0, write z = x + iy (x > 0) and w :=
p
2
z + a2m = ũ + iṽ (ũ > 0); since w2 = (x2 − y 2 + a2m ) + 2ixy gives ũṽ = xy, we obtain Re(zw) =
xũ+yṽ = x(ũ+y 2 /ũ) > 0, hence |w−z| < |w+z| and therefore |t1 | = |w−z|/am < |w+z|/am = |t1 |−1 ,
iθ
so |t1 | < 1. To prove (36), write z/am = u + iv = 12 (t−1
1 − t1 ) with t1 = re (0 < r < 1). Taking the

P

15


√
−1
−1
real part gives u = r 2−r cos θ ≤ r 2−r , so r−1 − r ≥ 2u, i.e., |t1 | = r ≤ u2 + 1 − u = e− arsinh(u) .
For the second inequality, writing z = x + iy, the exact polynomial identity
|(x + iy)2 + a2m |2 = (x2 − y 2 + a2m )2 + (2xy)2 = (x2 + y 2 − a2m )2 + 4a2m x2 ≥ 4a2m x2
p
√
yields | z 2 + a2m | ≥ 2am x.
√
Part (c). For L = 3 (m = 1, a1 = 2 3Ω), {µ1,j }√= {0, ±3iΩ} reduces (34) to PC3 (λ) :=
λ3 + 2γϕ λ2 + (γϕ2 + 9Ω2 )λ + 6γϕ Ω2 = 0. Setting s := 3Ω, we have PC3 (0) = 6γϕ Ω2 > 0 and
identically
PC3 (−s) = −s(γϕ − 2s)2 ≤ 0,
√
strictly negative for every γϕ ̸= 2s, forcing a real root in (−s, 0) whenever γϕ ̸= 2s; at γϕ∗ = 2s = 2 3Ω,
PC3 (λ) = (λ + s)(λ2 + 3sλ + 4s2 ) (discriminant −7s2 < 0, real part − 32 s < −s), proving global
√
optimality of ∆ring
3Ω. For L = 4, m = 1 has {µ1,j } = {±2iΩ twice} giving λ2 +γϕ λ+4Ω2 = 0,
Q (3) =
while m = 2 has {µ2,j } = {0, 0, ±4iΩ} giving PC4 ,m=2 (λ) := λ3 + 2γϕ λ2 + (γϕ2 + 16Ω2 )λ + 8γϕ Ω2 = 0.
√
Setting s := 2Ω, PC4 ,m=2 (0) = 8γϕ Ω2 > 0 and identically PC4 ,m=2 (−s) =√−s(γϕ − 3s)2 < 0 for
all γϕ ̸= 3s, forcing a real root in (−s, 0) whenever γϕ ̸= 3s; at γϕ∗ = 3s = 3 2Ω, m = 1 factors as
2
2
2
(λ + s)(λ + 2s) and m = 2 factors
√ as (λ + s)(λ + 5sλ + 12s ) (discriminant −23s < 0), proving
ring
global optimality of ∆Q (4) = 2Ω.
Now let L ≥ 5 and set γϕ = 45 a1 = 16
5 Ω sin(π/L). Suppose for contradiction that some sector
m ∈ {1, . . . , L − 1} has an eigenvalue λ = −α + iy with 0 ≤ α < 81 γϕ = 25 Ω sin(π/L). Then
7
a1 , and for every m ∈ {1, . . . , L − 1} we have a1 ≤ am ≤ 4Ω, hence
x := γϕ − α > 78 γϕ = 10
7
um := x/am ≥ 10 sin(π/L). On the one hand,
4
a1
γ
γϕ
p
q 5
√ ϕ
≤
≤
=
2
2
2am x
| z + am |
2a1 · 7 a1
10

r

16
.
35

7
7
On the other hand, since L sin(π/L) is increasing in L ≥ 5, Lum ≥ 10
·5 sin(π/5) > 2.057. If um ≤ 10
,
concavity of arsinh gives arsinh(um )/um ≥ arsinh(0.7)/0.7 > 0.932, so L arsinh(um ) > 1.917; if um >
7
L
−1.917 < 0.148 < 4 ,
10 , then L arsinh(um ) > 5 arsinh(0.7) > 3.26 > 1.917. Thus in all cases |t1 | ≤ e
25
m

L

(−t1 )
and noting that in (35) the bracket equals (1−(−1)1+(−1)
m tL )(1−(−1)m (−t )L ) · (unit factor)—more directly,
1
1
−
1−stL
1−s(−1)L t−L
1
1

=

s(−1)L tL
1
+ 1−s(−1)L1tL
1−stL
1
1

≤

1
1+|t1 |L
1−|t1 |L

1

(by the triangle inequality since |1 ± |t1 |L |
L

L

|t1 |
1+|t1 |
bounds both denominators from below by 1 − |t1 |L , and adding 1−|t11 |L + 1−|t
L = 1−|t |L !)—we
1|
1
obtain
r
r
r
16 1 + 4/25
16 29
13456
(m)
|γϕ SL (z, am )| ≤
·
=
·
=
< 1,
35 1 − 4/25
35 21
15435
(m)

contradicting 1 = γϕ SL (z, am ). Since the m = 0 sector has nontrivial eigenvalue −γϕ and every
non-secular eigenvalue −γϕ + µm,j of any sector m ≥ 1 likewise has − Re λ = γϕ = 16
5 Ω sin(π/L) >
2
Ω
sin(π/L),
this
proves
(37).
5
Part (d). First observe that for every fixed L ≥ 3, ∆ring
Q (L; γϕ ) is continuous and strictly positive
ring
−1
+
on γϕ ∈ (0, ∞), with ∆Q (L; γϕ ) ≤ γϕ → 0 as γϕ → 0 and ∆ring
Q (L; γϕ ) = O(γϕ ) → 0 as γϕ → ∞
(from the m = 1 real diffusive root), so maxγϕ >0 ∆ring
Q (L; γϕ ) is always attained on (0, ∞).
Uniform upper bound: Fix any η ∈ (0, 1). If γϕ ≤ (1 + η)a1 , then the m = 0 eigenvalue −γϕ
immediately gives ∆ring
Q (L; γϕ ) ≤ (1 + η)a1 . Now consider any γϕ = ra1 with r ≥ 1 + η, and
(1)

evaluate the real-valued m = 1 secular function FL (x) := γϕ SL (x, a1 ) for real x ∈ [x0 , γϕ ] with
x0 := γϕ − a1 = (r − 1)a1 ≥ ηa1 . At x = γϕ ,
FL (γϕ ) =

X
γϕ2
1 L−1
 <1
L j=0 γϕ2 + a21 sin2 2πj−π
L

16


2πj−π
identically for every L ≥ 3 p
and every γϕ > 0 (as at least
L ) ̸= 0). At
p one term has sin( −1
2
2
x0 = (r − 1)a1 , letting t1 = ( (r − 1) + 1 − (r − 1)) = ( (r − 1) + 1 + (r − 1)) ∈ (0, 1), (35)
2tL 
yields FL (x0 ) ≥ √ r 2
1 − 1L . Observe that
(r−1) +1

1−t1

r
2(r − 1)
r−1
p
 ≥ 2
−1= p
.
2
2
2
r
+1
(r − 1) + 1
(r − 1) + 1 r + (r − 1) + 1

p

1
Split r ≥ 1 + η into two uniform regimes: (i) for r ≥ 2 and L ≥ 5, t1 < 2(r−1)
and (r − 1)5 ≥ 1, so
2L (r − 1)L − 1 ≥ 32(r − 1)5 − 1 ≥ 31(r − 1)5 , hence

2
2tL
2
r−1
1
< L
≤
<
,
L
L
5
2 (r − 1) − 1
31(r − 1)
2(r2 + 1)
1 − t1
where the final inequality holds for every r ≥ 2 because setting y := r − 1 ≥ 1 gives 4(r2 + 1) =
η
− arsinh(η) < 1,
4y 2 + 8y + 8 ≤ 20y 2 < 31y 6 = 31(r − 1)6 ; (ii) for 1 + η ≤ r ≤ 2, rr−1
2 +1 ≥ 5 , while t1 ≤ e
2tL

η
so 1−t1L < 10
uniformly for all L ≥ L0 (η). Thus for all L ≥ max(5, L0 (η)) and every γϕ ≥ (1 + η)a1 ,
1

FL (x0 ) > 1 > FL (γϕ ), forcing a real secular root xL ∈ (γϕ − a1 , γϕ ) and hence ∆ring
Q (L; γϕ ) ≤
ring
γϕ − xL < a1 . Combining both cases gives lim supL→∞ maxγϕ >0 ∆Q (L; γϕ )/a1 ≤ 1 + η for every
η > 0, hence ≤ 1.
Lower bound: Fix any ϵ ∈ (0, 1/2) and set γϕ = (1 − 2ϵ )a1 . Note that any non-secular eigenvalue
−(γϕ ) + µm,j already has − Re λ = γϕ = (1 − 2ϵ )a1 > (1 − ϵ)a1 . We claim that for all sufficiently
large L, no secular root in any sector m ∈ {1, . . . , L − 1} has x = γϕ − α ≥ 2ϵ a1 (which forces
α > (1 − ϵ)a1 !). Indeed, split m into two regimes:
L
(i) High momentum am ≥ L1/2 a1 : Here Lum = Lx/am ≥ 2ϵ L sin(π/L) → πϵ
2 > 0, so (1+|t1 | )/(1−
√
|t1 |L ) ≤ C(ϵ) < ∞ uniformly in L, while γϕ / 2am x ≤ (a1 /(ϵam ))1/2 ≤ ϵ−1/2 L−1/4 → 0, so
(m)
|γϕ SL | < 1 for all large L.
(ii) Low momentum a1 ≤ am < L1/2 a1 : Here Lum ≥ 2ϵ L1/2 → ∞, so |t1 |L ≤ exp(−cϵL1/2 ) → 0
γϕ
w (1 + δL ) with
2
2
2
2
|δL | ≤
→ 0, hence w = γϕ (1 + δL ) and therefore z + am = w = γϕ (1 + δL )2 . Taking
the real part gives x2 − y 2 + a2m = γϕ2 + O(|δL |γϕ2 ), while taking the imaginary part gives
2xy = O(|δL |γϕ2 ). Since x ≥ 2ϵ a1 , this forces |y| = O(|δL |γϕ /ϵ) → 0, whence x2 + a2m =
γϕ2 + o(a21 ) = (1 − 2ϵ )2 a21 + o(a21 ) < a21 ≤ a2m —impossible for large L since x2 > 0!
ϵ
Hence lim inf L→∞ ∆ring
Q (L; (1 − 2 )a1 )/a1 ≥ 1 − ϵ for every ϵ > 0, proving (38).

uniformly! Let w :=
2|t1 |L
1−|t1 |L

6

(m)

z 2 + a2m (Re w > 0). By (35), 1 = γϕ SL

p

=

Exact Horn–Jackson–Spohn Lyapunov Balance and Reversible
Coherence-to-Free-Energy Conversion

Finally, we confront the third pillar of classical Deficiency Zero theory: strict monotonicity of the
P
Horn–Jackson free-energy Lyapunov function VHJ (p) = ni=1 pi ln(pi /p∗i ).
Theorem 6.1 (Exact Horn–Jackson–Spohn Lyapunov Balance Law and L = 2 Coherence Conversion
Efficiency). Let (H, H, {Lr }, γϕ ) be any n-complex Q-CRN admitting a full-rank diagonal stationary
P
state ρ∗ = diag(p∗1 , . . . , p∗n ) (p∗i > 0, i p∗i = 1). Let p(t) := diag(ρ(t)) be the complex probability
P
vector, ∆(ρ) := ni=1 |i⟩⟨i|ρ|i⟩⟨i| the dephasing map, S(ρ∥σ) := Tr(ρ(ln ρ − ln σ)) the quantum
relative entropy, and Crel (ρ) := S(∆(ρ)) − S(ρ) ≥ 0 the relative entropy of coherence [3, 19].
(a) Exact all-n Lyapunov balance law and overshoot ceiling: Along every GKSL trajectory
ρ(t) = etL (ρ(0)),
S(ρ(t)∥ρ∗ ) = VHJ (p(t)) + Crel (ρ(t)),
(39)

17


Figure 3: All-L quadratic mixing speedup on deficiency-zero rings CL and open chains
PL at strictly matched unit hopping Ω = kcl = 1 (Theorem 5.1). (a) Log–log scaling of the
spectral mixing gap ∆(L) versus L: the classical ring closes diffusively as 4 sin2 (π/L) = O(L−2 ),
whereas the dephasing-catalyzed quantum ring sits between the unconditional Joukowsky lower
bound 25 sin(π/L) and the sharp asymptotic ceiling 4 sin(π/L) = O(L−1 ). (b) Matched-budget
speedup ratio ∆Q /∆cl growing linearly with L for rings at γϕ = 4 sin(π/L) (CL , reaching 14.14× at
L = 50, or 14.20× when maximized over γϕ > 0) and open chains (PL , L = 2 . . . 9, maximized over
γϕ , reaching 4.14× at L = 9).
and by CPTP data processing (S(etL (ρ(0))∥ρ∗ ) ≤ S(ρ(0)∥ρ∗ ) for all t ≥ 0), every trajectory
obeys the universal finite-time free-energy overshoot ceiling for all t ≥ 0:
VHJ (p(t)) − VHJ (p(0)) ≤ Crel (ρ(0)) − Crel (ρ(t)) ≤ Crel (ρ(0)).

(40)

Moreover, at every time t ≥ 0 where ρ(t) > 0 (full rank; e.g., for all t ≥ 0 when ρ(0) > 0, or for
all t > 0 under strictly positive/primitive generators such as part (b) with k + γϕ > 0), Spohn’s
d
entropy-production inequality dt
S(ρ(t)∥ρ∗ ) = −σQ (t) ≤ 0 [18] yields the exact differential
Lyapunov balance law:
V̇HJ (p(t)) = −σQ (t) − Ċrel (ρ(t)) ≤ −Ċrel (ρ(t)).

(41)

(b) Exact closed-form L = 2 free-energy overshoot and 100% conversion limit: Consider
the symmetric L = 2 dimer (k12 = k21 = k ≥ 0, Ω > 0, γϕ ≥ 0, ρ∗ = 12 I2 ) initialized
at exact classical equilibrium p(0) = ( 12 , 12 ) (VHJ (0) = 0) with purely imaginary coherence
1
1
0
ρ(0) = 12 (I2 + r0 σy ), r0 ∈ (0, 1], so Crel (0) = DKL 1+r
2 ∥ 2 > 0. Setting α := 2 (γϕ + 3k), the
2
2
population imbalance z(t) = p1 (t) − p2 (t) obeys V̇HJ (0) = 0, V̈HJ (0) = 4Ω r0 > 0 (strict uphill
free-energy creation!), and attains its unique first maximum zmax = z(t∗ ) > 0 given explicitly
π
in all damping regimes (with t∗ = 4Ω
, zmax = r0 in the unitary limit k = γϕ = 0, and for
k + γϕ > 0):
q
• Underdamped (4Ω > |γϕ − k|, ωeff := 12
ω 
1
eff
t =
arctan
,
ωeff
α
∗

16Ω2 − (γϕ − k)2 ):
2Ωr0

α
ωeff
zmax = q
exp −
arctan
ωeff
α
4Ω2 + 2k(γϕ + k)


.

(42)

0
• Critically damped EP (4Ω = |γϕ − k|): t∗ = α−1 , zmax = 2Ωr
eα .

q

• Overdamped (4Ω < |γϕ − k|, β := 12 (γϕ − k)2 − 16Ω2 < α): t∗ = β −1 artanh(β/α),

zmax = √ 2 2Ωr0
exp − αβ artanh αβ .
4Ω +2k(γϕ +k)

18


The coherence-to-chemical-free-energy conversion efficiency ηcoh := VHJ (p(t∗ ))/Crel (ρ(0)) =
0 1
DKL ( 1+z2max ∥ 12 )/DKL ( 1+r
2 ∥ 2 ) satisfies ηcoh → 1 (100% reversible conversion) as (k, γϕ )/Ω →
0.
Proof. Part (a). Because ρ∗ = diag(p∗ ) is diagonal in the complex basis, ln ρ∗ is diagonal and
therefore Tr(ρ ln ρ∗ ) = Tr(∆(ρ) ln ρ∗ ). Adding and subtracting the von Neumann entropy S(∆(ρ)) =
− Tr(∆(ρ) ln ∆(ρ)) gives
S(ρ∥ρ∗ ) = −S(ρ) − Tr(ρ ln ρ∗ ) = S(∆(ρ)) − S(ρ) + Tr ∆(ρ)(ln ∆(ρ) − ln ρ∗ )


= Crel (ρ) + VHJ (p),
establishing (39) for all ρ ≥ 0. Because etL is CPTP with fixed point ρ∗ , Uhlmann–Lindblad data
processing gives S(ρ(t)∥ρ∗ ) ≤ S(ρ(0)∥ρ∗ ) for all t ≥ 0 without requiring boundary differentiability;
substituting (39) and Crel (ρ(t)) ≥ 0 yields (40) unconditionally. Whenever ρ(t) > 0, both S(ρ(t)∥ρ∗ )
d
and Crel (ρ(t)) are C 1 in t, and Spohn’s inequality dt
S(ρ(t)∥ρ∗ ) = −σQ (t) ≤ 0 [18] yields (41) directly.
1
Part (b). Writing ρ = 2 (I2 + xσx + yσy + zσz ) in the Bloch basis, the symmetric L = 2
generator yields ẋ = −(γϕ + k)x and the closed (y, z) system ẏ = −(γϕ + k)y − 2Ωz, ż = 2Ωy − 2kz.
1
1 2
4
With y(0) = r0 , z(0) = 0, we have ż(0) = 2Ωr0 , and since VHJ (z) = DKL ( 1+z
2 ∥ 2 ) = 2 z + O(z ),
2
2
2
V̇HJ (0) = 0 and V̈HJ (0) = (ż(0)) = 4Ω r0 > 0. In the underdamped regime, solving the 2 × 2 linear
0 −αt
ODE yields z(t) = 2Ωr
sin(ωeff t), whose derivative vanishes first at tan(ωeff t∗ ) = ωeff /α, where
ωeff e
q

2 . The exact Pythagorean identity
sin(ωeff t∗ ) = ωeff / α2 + ωeff
2
α2 + ωeff
=

(γϕ + 3k)2 + 16Ω2 − (γϕ − k)2
= 4Ω2 + 2k(γϕ + k)
4

directly gives (42); the critical EP and overdamped expressions
q follow by analytic continuation
ωeff → 0 and ωeff = iβ. As (k, γϕ )/Ω → 0, α/ωeff → 0 and 4Ω2 + 2k(γϕ + k)/(2Ω) → 1, so
zmax → r0 and ηcoh → 1.

Figure 4: Exact Horn–Jackson–Spohn Lyapunov balance and coherence-to-chemical-freeenergy conversion (Theorem 6.1). (a) Time evolution of S(ρ(t)∥ρ∗ ), classical Horn–Jackson
free energy VHJ (p(t)), and relative entropy of coherence Crel (ρ(t)) at Ω = 2, k = γϕ = 0.1, r0 = 1:
starting from exact classical equilibrium (VHJ (0) = 0), coherence is consumed to pump VHJ (t) uphill
to 77.1% of Crel (0) while total S(ρ(t)∥ρ∗ ) remains strictly monotone. (b) Exact peak conversion
efficiency ηcoh = VHJ (t∗ )/Crel (0) versus Ω/k across dephasing ratios γϕ /k ∈ {0, 1, 5, 15}, converging
to 100% reversible conversion in the coherent limit.

19


7

Discussion and Open Problems

Together with our founding papers on Non-Commutative Evolutionary Dynamics [4] and NonCommutative Quantum Kinetic Proofreading [5], the six theorems proved here demonstrate that
non-commutativity does not merely introduce small perturbative corrections to classical biological
network laws: it introduces exact topological invariants (δQ ), exact peripheral clock spectra (±2iω
with universal − 32 γϕ damping and cubic Zeno turnover), exact O(L) ballistic-dephasing mixing
speedups on deficiency-zero rings, and exact coherence-fueled violations of classical Horn–Jackson
monotonicity.
We leave four concrete open problems for the broader research community:
Open Problem 1 (Nonlinear Bimolecular Q-CRNT and Many-Body Deficiency). Extend Definition 2.1 from single-excitation monomolecular complexes
√ to second-quantized bosonic/fermionic
Fock-space bimolecular reactions (A + B ↔ C with L = k c† ab), characterizing how commutant
deficiency δQ interacts with particle-number conservation and non-Gaussian dark manifolds.
Open Problem 2 (Exact All-L Open-Chain Mixing Constant). In Figure 3(b), our numerical
sweeps on open reversible chains PL (L = 2 . . . 9) show L · maxγϕ ∆chain
(L) climbing smoothly
Q
from 4.000 (L = 2) to 4.491 (L = 9). Determine the exact analytical limit Copen := limL→∞ L ·
maxγϕ >0 ∆chain
(L; k = 0, Ω = 1) and compare it with the ring limit 4π ≈ 12.566 (or 2π ≈ 6.283
Q
under half-wavelength reflection).
Open Problem 3 (Higher-Graph Quantum Deficiency and Chiral Clock Geometry). Classify
all finite directed reaction graphs with δcl = 0 admitting a chiral tunneling Hamiltonian H with
δQ > 0 and purely imaginary peripheral clock eigenvalues ±iωclock ; determine whether the universal
small-dephasing clock damping coefficient c = − 23 generalizes to cm = − m−1
m for m-site collective
chiral rings coupled to an external complex |0⟩.
Open Problem 4 (Multi-Complex Horn–Jackson–Spohn Efficiency Ceiling). Generalize Theorem 6.1(b) to arbitrary n-complex deficiency-zero networks: for a given graph G and uniform rates
(k, Ω, γϕ ), characterize the optimal initial coherent state ρ(0) with classical equilibrium marginals
diag(ρ(0)) = p∗ that maximizes the transient classical free-energy overshoot VHJ (p(t∗ )).

A

Explicit Operator Blocks and Formal Verification Inventories

A.1

Explicit L = 3 Parity-Block Basis and Matrices (Theorem 4.2)

With elementary matrix units Eab := |a⟩⟨b| (a, b ∈ {1, 2, 3}), the nine-dimensional operator basis
partitioning L(3) into 1 ⊕ 1 ⊕ 2 ⊕ 2 ⊕ 3 invariant blocks is:
I = E11 + E22 + E33 ,

SRe12 = E12 + E21 + E23 + E32 ,

Apop = E11 − E33 ,

AIm12 = i(E12 − E21 + E23 − E32 ),

ARe12 = E12 + E21 − E23 − E32 ,

AIm13 = i(E13 − E31 ),

Spop = E11 − 2E22 + E33 ,

SIm12 = i(E12 − E21 − E23 + E32 ),

SRe13 = E13 + E31 .

In this basis, the three nontrivial multi-dimensional block matrices are:
!

MA 1 =

−k
−2Ω
,
Ω −γϕ − 23 k

!

MA2 =

−γϕ − 32 k
−Ω
,
2Ω
−γϕ − k

−3k
−2Ω
0


Ω ,
MS =  3Ω −γϕ − 32 k
0
−2Ω
−γϕ − k




whose characteristic polynomials are identically (26)–(28).
20


A.2

Lean 4.36.0 Constructive Zero-Import Formalization Inventory

The companion file lean/QuantumCRNT.lean compiles cleanly under lean -DwarningAsError=true
(Lean 4.36.0, zero external imports, zero sorry, zero Classical.choice, zero grind; every theorem
depends exclusively on [propext, Quot.sound] or no axioms). Note honestly that Lean 4.36.0
formalizes the core algebraic identities, polynomial factorizations, Routh–Hurwitz strict-positivity
inequalities, rational root brackets, and Joukowsky modulus bounds listed below, while the operatortheoretic Evans–Frigerio, Spohn, and complex-analytic large-L limit arguments are proved directly
in Sections 2–6 and cross-checked numerically by the 72-test pytest suite.
Table 2: Complete inventory of the 36 constructive zero-import Lean 4.36.0 theorems in
lean/QuantumCRNT.lean.

A.3

IDs

Scope

Formalized Theorem Identifiers (All BAD_AXIOMS=[])

T01–T06

Thm. 3.1, 3.2(a)

T01_collective_classical_deficiency_zero,
T02_commutant_deficiency_positive,
T03_block0_charpoly_at_zero_dephasing,
T04_block0_discriminant_identity, T05_block0_strictly_overdamped,
T06_block0_unique_equilibrium

T07–T12

Thm. 3.1, 3.2

T07_clock_mode_exact_undamped,
T08_universal_two_thirds_clock_damping,
T09_clock_exact_zeno_witness_km1_w_half,
T10_clock_zeno_peak_cubic_identity, T11_clock_peak_cubic_bracket,
T12_clock_cubic_strictly_increasing

T13–T17

Thm. 4.1

T13_L2_le_chatelier_shift_strict, T14_L2_steady_state_exact,
T15_L2_EP_discriminant, T16_L2_dephasing_beats_classical,
T17_L2_unit_budget_parity

T18–T25

Thm. 4.2

T18_L3_A1_discriminant, T19_L3_zero_dephasing_25pct_boost,
T20_L3_routh_hurwitz_c0_positive, T21_L3_routh_hurwitz_c1_positive,
T22_L3_routh_hurwitz_H2_positive, T23_L3_sector_crossing_bracket,
T24_L3_pure_coherent_S_hurwitz, T25_L3_matched_budget_dominance

T26–T32, T36

Thm. 5.1

T26_ring_classical_deficiency_zero, T27_joukowsky_modulus_identity,
T28_joukowsky_universal_lower_bound, T29_secular_imaginary_rigidity,
T30_ring_L4_exact_gap_at_g_eq_3w,
T31_ring_L4_complete_integer_factorization,
T32_ring_L3_exact_cubic_factorization,
T36_ring_speedup_threshold_certificate

T33–T35

Thm. 6.1

T33_L2_bloch_pythagorean_identity, T34_L2_overshoot_prefactor_bound,
T35_HJS_initial_uphill_curvature_positive

Exact-Q Zero-Float Certificate Inventory (verify_zero_float.py)

The pure-stdlib verifier verify_zero_float.py (AST purity counts [0, 0, 0, 0, 0]: zero float
literals, zero complex literals, zero float calls, zero banned numerical imports, zero integer truedivisions) verifies all Faddeev–LeVerrier characteristic polynomials over Q and Q(i), steady-state
balances, Routh–Hurwitz determinants, and Joukowsky rational bounds, emitting 16 SHA-256
certificates (MANIFEST.json SHA-256 prefix 1699fa3447b1869a).

References
[1] John C. Baez and Jacob D. Biamonte. Quantum Techniques in Stochastic Mechanics. World
Scientific, 2018.
[2] Bernhard Baumgartner and Heide Narnhofer. Analysis of quantum semigroups with GKS–
Lindblad generators: II. General. Journal of Physics A: Mathematical and Theoretical,
41(39):395303, 2008.
[3] Tillmann Baumgratz, Marcus Cramer, and Martin B. Plenio. Quantifying coherence. Physical
Review Letters, 113(14):140401, 2014.
21


Table 3: Exact-Q zero-float SHA-256 certificate inventory (C01–C16).
Cert

SHA-256 Prefix (64-bit)

Verified Mathematical Statement

C01
C02

794cf3d263e4b4cd
a107a1ea2c75465d

C03
C04
C05

16d0e11f7aa2183e
3132e3376fad6051
7367d135c5a661e6

C06

1f999d68ea696ef0

C07

420b4b9385e32672

C08

573cc42536a292bf

C09

31b2fcc43ad86f4f

C10

5749809087c8f484

C11

074489f03d9dfdc6

C12

c14aa38c09c33f1f

C13

814e6d2108c336f9

C14

61e02a9f70d1fbff

C15

5d178c8363882c26

C16

4160d2f31304dff1

Self-AST zero-float purity audit: counts [0,0,0,0,0]
Chiral 4-complex Block B0 exact charpoly, 3D kernel at γϕ = 0, overdamping for γϕ > 0
Clock Block B5 exact 3 × 3 Q(i) factorization & ±2iω roots at γϕ = 0
Universal − 23 γϕ clock damping slope & zero O(γϕ ) frequency shift
Irreducible cubic v 3 + v 2 − v − 9 = 0 rational bracket v ∗ ∈
(1.9311424, 1.9311425)
Exact Zeno turnover witness (k− = 1, ω = 12 , γϕ = 32 ) =⇒ Γclock = 1 =
3(k− /3)
L = 2 exact 4 × 4 charpoly, steady state, and strict Coherent Le Chatelier
shift
L = 2 EP dephasing speedup (∆ = 4 > G = 2) and unit-budget parity
(k = 0, Ω = 1, γϕ = 4 =⇒ ∆ = 2)
L = 3 exact parity-block charpolys χA1 , χA2 , χS via Faddeev–LeVerrier
over Q
L = 3 Routh–Hurwitz positivity & exact crossing bracket xcross ∈
(0.3027756, 0.3027757)
√
C3 ring√shifted-momentum secular cubic & exact optimal gap 3Ω at
γϕ = 2 3Ω
√
C4 ring exact Q(i) blocks Mq=π/2 , Mq=π & m = 1, 2 crossing gap 2Ω
√
at γϕ = 3 2Ω
Joukowsky modulus identity & all-L (L ≥ 5) bound (16/35)(29/21)2 =
13456/15435 < 1
2 = 2(2Ω2 +
L = 2 Bloch (y, z) generator & Pythagorean identity α2 + ωeff
kγϕ + k2 )
HJS initial uphill curvature V̈HJ (0) = 4Ω2 r02 > 0 & unitary Bloch norm
conservation
Classical Feinberg deficiency δcl = n − ℓ − s = 0 across all models

[4] Lluis Eriksson. Non-commutative evolutionary dynamics: Exact Price–Fisher–Heisenberg
bounds, even–odd Catalan parity dichotomy, and re-entrant decoherence death valleys. AI
Research Repository (AIRR.SCIENCE), Record ARR-2026-31HZQD7CW79MQ8ES (v1), 2026.
[5] Lluis Eriksson. Non-commutative quantum kinetic proofreading: Universal f 2N +1 Zeno–Hopfield
exponent doubling, exact speed–accuracy–dissipation Pareto dominance, re-entrant N = 2 error
domes, and Fano dark-state annihilation. AI Research Repository (AIRR.SCIENCE), Record
ARR-2026-5XW1JR6MZP9X98SA (v1), 2026.
[6] David E. Evans. Irreducible quantum dynamical semigroups. Communications in Mathematical
Physics, 54(3):293–297, 1977.
[7] Martin Feinberg. Complex balancing in general kinetic systems. Archive for Rational Mechanics
and Analysis, 49(3):187–194, 1972.
[8] Martin Feinberg. Chemical reaction network structure and the stability of complex isothermal
reactors—I. The deficiency zero and deficiency one theorems. Chemical Engineering Science,
42(10):2229–2268, 1987.
[9] Martin Feinberg. Foundations of Chemical Reaction Network Theory, volume 202 of Applied
Mathematical Sciences. Springer, 2019.
[10] Alberto Frigerio. Stationary states of quantum dynamical semigroups. Communications in
Mathematical Physics, 63(3):269–276, 1978.
[11] Vittorio Gorini, Andrzej Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical
semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825, 1976.
[12] Fritz Horn and Roy Jackson. General mass action kinetics. Archive for Rational Mechanics and
Analysis, 47(2):81–116, 1972.

22


[13] Daniel A. Lidar, Isaac L. Chuang, and K. Birgitta Whaley. Decoherence-free subspaces for
quantum computation. Physical Review Letters, 81(12):2594–2597, 1998.
[14] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
[15] Mariya V. Medvedyeva, Fabian H. L. Essler, and Tomaž Prosen. Exact Bethe ansatz spectrum
of a tight-binding chain with dephasing noise. Physical Review Letters, 117(13):137202, 2016.
[16] Martin B. Plenio and Susana F. Huelga. Dephasing-assisted transport: quantum networks and
biomolecules. New Journal of Physics, 10(11):113019, 2008.
[17] Patrick Rebentrost, Masoud Mohseni, Ivan Kassal, Seth Lloyd, and Alán Aspuru-Guzik.
Environment-assisted quantum transport. New Journal of Physics, 11(3):033003, 2009.
[18] Herbert Spohn. Entropy production for quantum dynamical semigroups. Journal of Mathematical
Physics, 19(5):1227–1230, 1978.
[19] Andreas Winter and Dong Yang. Operational resource theory of coherence. Physical Review
Letters, 116(12):120404, 2016.
[20] Marko Žnidarič. Relaxation times of dissipative many-body quantum systems. Physical Review
E, 92(4):042143, 2015.

23
