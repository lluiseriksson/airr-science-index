# Non-Commutative Quantum Biological Clocks: Breaking the Barato-Seifert and Aldous-Shepp Ceilings, Exact Quantum TUR Violation, and Coherent Circadian Temperature Compensation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4AVJK8AD7995J9QP/](https://airr.science/papers/ARR-2026-4AVJK8AD7995J9QP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4AVJK8AD7995J9QP/ARR-2026-4AVJK8AD7995J9QP-v1.pdf](https://airr.science/papers/ARR-2026-4AVJK8AD7995J9QP/ARR-2026-4AVJK8AD7995J9QP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4AVJK8AD7995J9QP` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** airr-non-commutative-quantum-biology
- **Keywords:** non-commutative quantum biology, quantum biological clocks, Barato-Seifert bound, Aldous-Shepp bound, quantum thermodynamic uncertainty relation, circadian temperature compensation, GKSL master equation, Aharonov-Bohm chiral clock
- **AIRR-RATING-1.4 Screening:** 3.92/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264avjk8ad7995j9qp.v1](https://n2t.net/ark:/77985/a1arr20264avjk8ad7995j9qp.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Biological Clocks: Breaking the Barato-Seifert and Aldous-Shepp Ceilings, Exact Quantum TUR Violation, and Coherent Circadian Temperature Compensation. AIRR.SCIENCE, ARR-2026-4AVJK8AD7995J9QP (v1). https://airr.science/papers/ARR-2026-4AVJK8AD7995J9QP/

```bibtex
@article{arr_2026_4avjk8ad7995j9qp,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Biological Clocks: Breaking the Barato-Seifert and Aldous-Shepp Ceilings, Exact Quantum TUR Violation, and Coherent Circadian Temperature Compensation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4AVJK8AD7995J9QP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4AVJK8AD7995J9QP/},
}
```

## Abstract

Classical stochastic biomolecular clocks modeled by N-state continuous-time Markov chains face three rigid ceilings: the Karpelevich-Barato-Seifert spectral coherence bound R_cl(N) <= cot(pi/N) (forbidding oscillations for N=2), the Aldous-Shepp waiting-time tick precision ceiling N_tick <= N, and the Thermodynamic Uncertainty Relation (TUR) Q_TUR >= 1, alongside Arrhenius thermal drift. For minimal autonomous N=2 and N=3 GKSL quantum clocks with non-commuting coherent drive, observable tick-jump operators, and pure dephasing, we prove six exact theorems: (1) exact N=2 spectrum omega_Q^2 = 4*Omega^2 - (S-2*gamma_phi)^2/16 shattering R_cl(2)=0, dephasing-accelerated oscillation up to gamma_phi = S/2, and Zeno Exceptional Points; (2) exact first-order and global circadian temperature compensation (Q_10 = 1) along 2*gamma_phi = S; (3) exact waiting-time precision max N_tick = 4(1+alpha)/(1+3*alpha) reaching 4 = 2^2 at alpha=0 and crossing 2 at the same balance line alpha=1; (4) exact finite-affinity FCS Fano law F_Q^min = 1/r - (3+alpha)r/(4(1+alpha)), lowering Q_TUR to 0.6229 (37.7% below 1), with universal TUR restoration iff alpha >= 5 via a termwise-positive shifted-index power series; (5) a chiral N=3 Aharonov-Bohm clock shattering N^2 = 9 (exact rational witness 2892234231649/255271002949 ~ 11.3301) with >2.17x flux-reversal asymmetry; and (6) a four-phase dephasing hierarchy plus an exact sum-of-squares proof (alpha^2-6*alpha-3)^2 + 192*alpha > 0 that no overdamped N=2 GKSL clock can ever violate the classical TUR. Verified via 36 zero-axiom Lean 4.36.0 theorems, 16 AST-pure exact-Q SHA-256 certificates, and 73 full-GKSL adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-4AVJK8AD7995J9QP v1 [airr-non-commutativ...] 13 Dec 2026

Non-Commutative Quantum Biological Clocks:
Breaking the Barato–Seifert and Aldous–Shepp
Ceilings, Exact Quantum TUR Violation, and
Coherent Circadian Temperature Compensation
Lluis Eriksson
Independent Research, Non-Commutative Quantum Biology Program (airr.science)

December 7, 2026

Abstract
Classical stochastic biomolecular clocks modeled by N -state continuous-time Markov chains
face three rigid structural ceilings: (i) the Karpelevich–Barato–Seifert spectral coherence
bound Rcl (N ) := | Im λ|/| Re λ| ≤ cot(π/N ) (which forbids all oscillations for N = 2 since
cot(π/2) = 0); (ii) the Aldous–Shepp / Barato–Seifert waiting-time tick precision ceiling
cl
Ntick
(N ) := ⟨τ ⟩2 / Var(τ ) ≤ N ; and (iii) the Thermodynamic Uncertainty Relation (TUR)
cl
QTUR := 21 A Fcl ≥ 1 at finite affinity A. In addition, classical biochemical oscillators suffer Arrhenius period drift (Q10 ≈ 2–3) unless activation energies are finely balanced across
coupled pathways.
Here we analyze minimal time-independent (coherently driven or tunnel-coupled) N -level
Gorini–Kossakowski–Sudarshan–Lindblad (GKSL) quantum clocks with non-commuting Hamiltonian H, observable tick-jump operators L± , and pure dephasing γϕ , proving six exact theorems:
1. Exact N = 2 Spectrum, Dephasing
pAcceleration, and
p Zeno Exceptional Points
(Theorem 1): For H = Ωσx , L+ = Γ+ |0⟩⟨1|, L− = Γ− |1⟩⟨0| (S := Γ+ + Γ− > 0),
p
2
= 4Ω2 − (S −
and Lϕ = γϕ /2 σz , the population–coherence eigenvalues satisfy ωQ
2
2γϕ ) /16, shattering Rcl (2) = 0 with unbounded RQ → ∞. Adding pure dephasing
accelerates the clock on 0 ≤ γϕ < S/2 to its exact peak ωQ = 2Ω at the dissipation
balance line γϕ = S/2 (even waking oscillations from overdamped 8Ω < S via a lower
Exceptional Point γϕEP,− = S/2 − 4Ω), before quantum Zeno slowing freezes oscillations
at γϕEP,+ = S/2 + 4Ω.
2. Exact Coherent Spectral Temperature Compensation (Theorem 2): When dissipative rates (S(T ), γϕ (T )) vary smoothly with temperature T (e.g. Arrhenius laws) at
temperature-independent coherent coupling Ω, first-order spectral compensation ∂T ωQ |T∗ =
0 (Qinst
10 (T∗ ) = 1) holds identically at any balance temperature 2γϕ (T∗ ) = S(T∗ ) regardless of activation energies; when 2γϕ (T ) ≡ S(T ) globally, the oscillatory eigenvalue
frequency obeys ωQ (T ) ≡ 2Ω (Q10 (T ) ≡ 1) across all temperatures, while we explicitly quantify that the damping rate | Re λ± (T )| = S(T ) and steady-state tick rate J(T )
remain temperature-dependent.
3. Exact Waiting-Time Precision Ntick = 4 = 22 and Triple Coincidence at
γϕ = Γ/2 (Theorem 3): For unidirectional ticks (Γ− = 0, Γ = Γ+ , α := 2γϕ /Γ, y :=
(1+α+y)2
8Ω2 /Γ2 ), exact Laplace inversion gives Ntick (y, α) = (1+α+y)
2 −(3+α)y and max Ω>0 Ntick =
4(1+α)
2
1+3α at y∗ = 1 + α. At γϕ = 0 this reaches Ntick = 4 = 2 (doubling the Aldous–Shepp
2

bound 2 and matching the Liouville-dimension benchmark N = 4), while the exact
same balance line α = 1 (γϕ = Γ/2) simultaneously marks the unidirectional precision
crossing maxΩ Ntick = 2, the spectral frequency peak ωQ = 2Ω, and first-order spectral
temperature compensation ∂T ωQ = 0.

1


4. Exact Finite-Affinity FCS, Quantum TUR Violation, and Universal Restoration Threshold αTUR = 5 (Theorem 4): Via the tilted Liouvillian L(χ) at affinity

A = ln(Γ+ /Γ− ) > 0 (r = tanh(A/2)), the exact Fano factor FQ (r, α, y) = 1r 1 −
(3+α)r 2 y 
1
3+α
min
(1+α+y)2 achieves its A-independent minimum FQ (r, α) = r − 4(1+α) r at y∗ = 1 + α,
plunging the jump-reservoir TUR ratio QTUR := A
2 FQ down to 0.6229 (37.7% below
the classical TUR floor 1). An elementary termwise-positive shifted-index power series
proves that classical TUR is restored globally for all A > 0 and Ω > 0 if and only if
α ≥ 5 (γϕ ≥ 52 S).
5. Chiral N = 3 Aharonov–Bohm Clock Shattering N 2 = 9 (Theorem 5): While
a symmetric N = 3 tridiagonal chain is trapped by destructive interference at Ntick ≤
92/43 ≈ 2.14 < 3, asymmetric hopping breaks Erlang-3 (> 7.9), and adding a chiral Aharonov–Bohm phase (Φ = −π/2) yields an exact rational witness with Ntick =
2892234231649
2
255271002949 ≈ 11.3301 > 9 = 3 , collapsing by > 2.17× upon flux reversal Φ → −Φ.
6. Four-Phase Dephasing Hierarchy and Overdamped TUR-Violation No-Go
(Theorem 6): Separating unidirectional tick precision (Γ− = 0), bidirectional TUR
2
violation (Γ− > 0), and oscillatory spectral coherence (ωQ
> 0), increasing γϕ traverses
EP,+
cl
TUR
four sharp regimes (0 < γϕ = S/2 < γϕ
= 5S/2 < γϕ
= S/2 + 4Ω for Ω > S/2).
2
2
An explicit sum-of-squares identity (α − 6α − 3) + 192α > 0 proves that no overdamped
2
N = 2 GKSL clock (ωQ
≤ 0) can ever violate the classical TUR: breaking Barato–Seifert
(RQ > 0) is strictly necessary for quantum TUR violation.
All algebraic identities and exact rational witnesses are verified via 36 constructive zeroimport Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-pure exact-Q SHA-256 certificates,
and 73 full-GKSL adversarial pytest checks archived in this AIRR deposit. Physical scope is
explicitly delimited to synthetic open-quantum molecular/spin clocks rather than warm wet
physiological circadian oscillators.

Contents
1 Introduction and Scientific Positioning

3

2 Model Formulation and Preliminaries

4

3 Theorem 1: Exact Spectrum, Dephasing Acceleration, and Zeno Exceptional
Points
5
4 Theorem 2: Exact Coherent Circadian Temperature Compensation

6

5 Theorem 3: Waiting-Time Precision Ntick = 4 = 22 and Triple Coincidence

7

6 Theorem 4: Finite-Affinity FCS, Quantum TUR Violation, and αTUR = 5

8

7 Theorem 5: Chiral N = 3 Aharonov–Bohm Clock Shattering N 2 = 9

10

8 Theorem 6: Four-Phase Dephasing Hierarchy and Overdamped TUR No-Go 12
9 Triple-Layer Formal and Adversarial Verification

13

10 Discussion, Physical Scope, and Open Problems

14

A Verification Inventories: 36 Lean 4.36.0 Theorems and 16 Exact-Q Certificates 14
A.1 Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[]) . . . . . 14
A.2 Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py) . . . . 15

2


1

Introduction and Scientific Positioning

Autonomous biological timekeeping—from cyanobacterial KaiABC circadian rhythms [1] to cellular division cycles—operates far from thermal equilibrium under severe molecular noise. In
classical stochastic thermodynamics, any autonomous N -state continuous-time Markov clock
(ṗ = W p) obeys three sharp, model-independent performance bounds:
1. Spectral coherence ceiling (Dmitriev–Dynkin–Karpelevich–Barato–Seifert): Every nonzero eigenvalue λ of a classical N -state Markov rate matrix W lies inside the Karpelevich region [2, 3], imposing the universal coherence bound [4]
Rcl (W ) :=

| Im λ|
π
≤ cot
| Re λ|
N


.

(1)

In particular, for N = 2 states, cot(π/2) = 0: a classical two-state Markov process
has strictly real
√ eigenvalues and cannot sustain damped oscillations at all. For N = 3,
cot(π/3) = 1/ 3 ≈ 0.5774.
2. Waiting-time tick precision ceiling (Aldous–Shepp / Barato–Seifert): For any
classical phase-type or unicyclic N -state renewal clock with inter-tick waiting time τ , the
dimensionless tick precision Ntick := ⟨τ ⟩2 / Var(τ ) (inverse squared coefficient of variation,
1/CV2 ) satisfies [5, 6]
cl
Ntick
(N ) ≤ N,
(2)
saturated uniquely by an irreversible uniform N -step Poisson (Erlang-N ) ring.
3. Thermodynamic Uncertainty Relation (TUR): At finite cycle affinity A > 0 (entropy
A dissipated per net tick), the steady-state tick current J and diffusion constant DJ (Fano
factor F = DJ /J) of any classical Markovian clock obey [7, 8, 9]
Qcl
TUR :=

Σ̇ DJ
A
= Fcl ≥ 1.
2J 2
2

(3)

A fourth biological puzzle is circadian temperature compensation [10, 11]: because biochemical reaction rates scale exponentially with temperature via Arrhenius laws kj (T ) = Aj e−Ej /(kB T ) ,
classical kinetic oscillators typically double or triple their frequency per 10 K (Q10 ≈ 2–3) unless
opposing activation energies are delicately fine-tuned.
In parallel, quantum thermodynamics has demonstrated that quantum coherence can enhance autonomous clocks [12, 13, 14] and violate the classical TUR in coherent transport junctions [15, 16, 17]. Within our ongoing program of Non-Commutative Quantum Biology—following
studies of non-commutative evolutionary dynamics [18], quantum kinetic proofreading [19], quantum chemical reaction network theory [20], quantum allostery [21], and quantum morphogenesis [22]—we unify all four timekeeping frontiers inside minimal, completely solvable N = 2 and
N = 3 GKSL [23, 24] quantum clocks.
Our analysis uncovers three unexpected structural laws: (i) in the minimal N = 2 GKSL
clock, a single dissipation balance line γϕ = S/2 (α = 1) simultaneously controls the end of
super-classical tick precision (maxΩ Ntick = 2), the global frequency peak ωQ = 2Ω (switching
dephasing from clock-accelerating to Zeno-slowing), and exact first-order/global circadian temperature compensation (Q10 = 1); (ii) exact full counting statistics yields a universal dephasing
ceiling αTUR = 5 (γϕ = 25 S) above which classical TUR is restored for every affinity A > 0,
2 ≤ 0) can
together with an exact sum-of-squares no-go proof showing that overdamped clocks (ωQ
never violate the classical TUR; and (iii) in N = 3 states, a synthetic Aharonov–Bohm phase
shatters not only the classical Erlang-3 ceiling (3) but also the quadratic benchmark N 2 = 9,
reaching Ntick > 11.33 in exact rational arithmetic.
3


Honest physical scope, relation to quantum optics, and disclosure. Following the
AIRR-FOUNDER-1.0 protocol, this manuscript is founder-authored with formal Lean 4.36.0 and
exact-Q auditing. All six theorems are exact mathematical results for time-independent Markovian GKSL generators on M2 (C) and M3 (C). Notice that the unidirectional N = 2 model at
γϕ = 0 is mathematically isomorphic to resonance fluorescence of a coherently driven two-level
atom (where the sub-Poissonian Mandel factor F = 1 − 3y/(1 + y)2 ≥ 1/4, i.e. Ntick ≤ 4,
matches the Liouville-space dimension N 2 = 4); our focus is on unifying this driven-qubit baseline with finite-affinity bidirectional counting statistics, dephasing-induced transitions (α = 1
and αTUR = 5), the overdamped TUR no-go law, and chiral N = 3 clocks that surpass even
the quadratic Liouville-dimension benchmark N 2 = 9. In Eq. (4), H = Ωσx represents a timeindependent external coherent drive (or static tunneling coupled to an asymmetric local reservoir)
while Σ̇bath = J ln(Γ+ /Γ− ) = JA measures the entropy dissipated into the tick jump reservoir
(pure dephasing Lϕ = L†ϕ carries zero thermodynamic affinity); violating the classical Markov
TUR (3) therefore reflects coherent quantum-optical driving rather than an undriven SecondLaw violation [15, 16, 17]. Crucially, we explicitly do not claim that wet physiological circadian
clocks (such as cyanobacterial KaiABC at 300 K) maintain quantum coherence: strong thermal
dephasing (γϕ ≫ γϕcl , γϕTUR , γϕEP,+ ) unconditionally restores all classical bounds by Theorems 3,
4, and 6. Instead, our laws apply directly to engineered open-quantum clocks—double quantum
dots, superconducting-qubit chronometers, trapped-ion/Rydberg quantum clocks, and cryogenic
synthetic molecular oscillators.

2

Model Formulation and Preliminaries

Definition 1 (Minimal N = 2 Non-Commutative Quantum Biological Clock and Spectral Coherence). Let ρ(t) ∈ M2 (C) evolve under the time-independent GKSL master equation
ρ̇ = L(ρ) = −i[Ωσx , ρ] + Γ+ D[|0⟩⟨1|](ρ) + Γ− D[|1⟩⟨0|](ρ) +

γϕ
D[σz ](ρ),
2

(4)

where D[L](ρ) := LρL† − 21 {L† L, ρ}, Ω > 0 is the coherent drive/tunneling amplitude, Γ+ > Γ− ≥
0 are the forward (tick) and reverse (anti-tick) jump rates, and γϕ ≥ 0 is the pure dephasing rate.
We introduce the total jump rate S := Γ+ + Γ− > 0, bias ∆ := Γ+ − Γ− ∈ (0, S], dimensionless
parameters
∆
A
r :=
= tanh
S
2


∈ (0, 1],

α :=

2γϕ
≥ 0,
S

y :=

8Ω2
> 0,
S2

(5)

where A := ln(Γ+ /Γ− ) ∈ (0, ∞] is the thermodynamic affinity per net forward tick (with r =
1, A = ∞ in the unidirectional limit Γ− = 0, S = Γ := Γ+ ). More generally, for any finitedimensional GKSL generator L on MN (C) with spectrum σ(L), we define its spectral coherence
ratio by direct analogy with (1) as
| Im λ|
RQ (L) := max
: λ ∈ σ(L), Re λ < 0 .
| Re λ|


(6)

In Bloch coordinates ρ = 12 (I + rx σx + ry σy + rz σz ) (with populations p0 := ρ00 = (1 + rz )/2,
p1 := ρ11 = (1−rz )/2, and coherences u := Re ρ01 , v := Im ρ01 ), Eq. (4) decouples the x-coherence
(u̇ = −( S2 + γϕ )u) from the coupled (p0 , p1 , v) clock sector:
S
ρ̇00 = −Γ− ρ00 +Γ+ ρ11 −2Ωv,
ρ̇11 = Γ− ρ00 −Γ+ ρ11 +2Ωv,
v̇ = Ω(ρ00 −ρ11 )−
+ γϕ v.
2
(7)
Because [σx , |0⟩⟨1|] ̸= 0, coherent driving mixes the observable tick population ρ11 directly with
the off-diagonal coherence v = Im ρ01 .


4


3

Theorem 1: Exact Spectrum, Dephasing Acceleration, and
Zeno Exceptional Points

Theorem 1 (Exact N = 2 Liouvillian Spectrum, Dephasing Acceleration, and Zeno EPs). For
the N = 2 GKSL clock (4) with Ω > 0, S = Γ+ + Γ− > 0, and γϕ ≥ 0:
2 :=
(a) Exact spectrum and Barato–Seifert breaking: Define the discriminant quantity ωQ
(S−2γ )2

2

ϕ
= S16 8y − (1 − α)2 . The four eigenvalues of L on M2 (C) are {0, −(S/2 +
4Ω2 −
16
γϕ ), λ+ , λ− }, where the coupled population–coherence eigenvalues are



q
3S + 2γϕ


± i ω2 ,
−

Q
4
λ± =
q

3S
+
2γ
ϕ

2,
−
± −ωQ
4

2 > 0 (oscillatory),
ωQ
2 ≤ 0 (overdamped / EP).
ωQ

(8)

q

2 > 0), setting ω :=
2 > 0, the observable population
Whenever 8Ω > |S − 2γϕ | (ωQ
ωQ
Q
ρ11 (t) oscillates (from any initial state whose (p0 , p1 , v) projection differs from the steady
state, such as |0⟩⟨0|) with spectral coherence ratio

q

RQ (L) =

max 0, 64Ω2 − (S − 2γϕ )2


3S + 2γϕ

> 0 = cot

π
,
2

 

(9)

strictly breaking the classical N = 2 Karpelevich–Barato–Seifert ceiling Rcl (2) = 0 and
diverging unboundedly (limΩ/S→∞ RQ (L) = ∞).
(b) Dephasing-Accelerated Clock: Differentiating (8) gives

2)
∂(ωQ
S−2γϕ
∂γϕ =
4 . Thus increasing

2 , attaining its unique global maximum
pure dephasing on 0 ≤ γϕ < S/2 strictly increases ωQ
ωQ = 2Ω along the dissipation balance line γϕ = S/2 (α = 1).

(c) Double/Single Zeno Exceptional Points: If 8Ω < S, the clock is overdamped at γϕ = 0,
wakes into coherent oscillation across a lower Exceptional Point γϕEP,− = S2 − 4Ω > 0,
peaks at γϕ = S/2, and freezes via the quantum Zeno effect at an upper Exceptional Point
γϕEP,+ = S2 + 4Ω (where L exhibits a 2 × 2 Jordan block). If 8Ω ≥ S, oscillations persist
2 < 0, R = 0).
across all γϕ ∈ [0, γϕEP,+ ) and freeze strictly for γϕ > γϕEP,+ (ωQ
Q

Proof. Using conservation ρ00 + ρ11 = 1 in (7), set z := ρ00 − ρ11 . Then ż = ∆ − Sz − 4Ωv and
v̇ = Ωz − ( S2 + γϕ )v, whose 2 × 2 Jacobian is
!

Mzv =

−S
−4Ω
.
Ω −(S/2 + γϕ )

Its trace is Tr Mzv = −(3S + 2γϕ )/2 and its determinant is det Mzv = S( S2 + γϕ ) + 4Ω2 . Direct
expansion gives (cleared of denominators in Lean T02–T03, certificate C02)
(Tr Mzv )
2
ωQ
= det Mzv −
4

2

4 2S(S + 2γϕ ) + 16Ω2 − (3S + 2γϕ )2
(S − 2γϕ )2
=
= 4Ω2 −
.
16
16


1 k2
For any classical N = 2 Markov matrix W = −k
k1 −k2 , the eigenvalues are 0 and −(k1 + k2 ) ∈ R
(Lean T01), giving Rcl (2) = 0. By contrast, (9) is strictly positive whenever 64Ω2 > (S − 2γϕ )2
2 is
(e.g. Ω = S = 1, γϕ = 0 =⇒ R2Q = 7 > 1/3 = cot2 (π/3), Lean T32). Since (S − 2γϕ )2 ≥ 0, ωQ
strictly increasing in γϕ on [0, S/2] (Lean T04–T05) and vanishes identically at |S − 2γϕ | = 8Ω,
i.e. γϕEP,± = S/2 ± 4Ω, where Mzv has a single repeated real eigenvalue −(3S + 2γϕ )/4 with off-


diagonal entry −4Ω ̸= 0 (non-diagonalizable Jordan block). For γϕ > γϕEP,+ , (S − 2γϕ )2 > 64Ω2
2 < 0 (Lean T06–T07, certificate C03).
forces ωQ

5


Figure 1: Dephasing-Accelerated Clock, Zeno Exceptional Point, and Exact Circadian
Temperature Compensation (Theorems 1–2). (a) Normalized frequency ωQ /(2Ω) vs. γϕ /S:
pure dephasing strictly accelerates the clock up to its peak ωQ = 2Ω at γϕ = S/2 before Zeno
freezing at γϕEP,+ = S/2 + 4Ω; inset compares oscillatory quantum N = 2 population p1 (t)
against monotonic classical N = 2 relaxation. (b) Temperature dependence ωQ (T )/ωQ (T∗ ) across
T ∈ [275, 325] K at Ω/S(T∗ ) = 0.8 (Ω = 1.6, S(T∗ ) = 2.0): classical Arrhenius drift (Q10 ≈ 1.31)
vs. exact global spectral compensation (ES = Eϕ =⇒ Q10 ≡ 1) and first-order flat compensation
(∂T ωQ |T∗ = 0) even under large activation-energy mismatch (ES = 14, Eϕ = 2 and ES = 20, Eϕ =
0).

4

Theorem 2: Exact Coherent Circadian Temperature Compensation

Theorem 2 (Coherent Spectral Temperature Compensation and Period-Protection Band). Let
the coherent coupling Ω > 0 be temperature-independent while the dissipative rates S(T ) > 0
and γϕ (T ) ≥ 0 are C 1 functions of temperature T (e.g. Arrhenius laws S(T ) = S0 e−ES /(kB T ) ,
γϕ (T ) = γϕ,0 e−Eϕ /(kB T ) ). Then on any temperature interval where ωQ (T ) > 0:
(a) Exact thermal derivative of the oscillatory eigenvalue frequency:
S(T ) − 2γϕ (T ) S ′ (T ) − 2γϕ′ (T )
dωQ
=−
.
dT
16 ωQ (T )


(10)

(b) Activation-energy-independent first-order spectral compensation: At any temperature T∗ satisfying the dissipation balance condition 2γϕ (T∗ ) = S(T∗ ), we have ωQ (T∗ ) = 2Ω
dω
and dTQ
= 0 identically for arbitrary activation energies ES , Eϕ , yielding ωQ (T∗ +
T∗

∆T )/ωQ (T∗ ) = 1 + O(∆T 2 ) and exact instantaneous temperature coefficient Qinst
10 (T∗ ) :=
exp 10 ∂T ln ωQ |T∗ = 1.
(c) Global exact spectral compensation (Q10 ≡ 1) and explicit damping/rate caveat:
If both dissipation channels share the balanced bath scaling 2γϕ (T ) ≡ S(T ) (equal activation energies ES = Eϕ and amplitude ratio 2γϕ,0 = S0 ), then ωQ (T ) ≡ 2Ω and
Q10 (T ) := ωQ (T + 10)/ωQ (T ) ≡ 1 globally for every T . Importantly, this exact invariance governs the transient oscillatory frequency ωQ (T ): along 2γϕ (T ) = S(T ), the damping
rate | Re λ± (T )| = S(T ) (giving coherence ratio RQ (T ) = 2Ω/S(T )) and the steady-state
)S(T )Ω2
tick rate J(T ) = 2r(T
remain temperature-dependent, so sustained coherent oscillaS(T )2 +4Ω2
tion requires operating in a temperature window with S(T ) ≲ 2Ω.
6


(d) Uniform off-balance period protection: On any temperature range where |S(T ) −
2γϕ (T )| ≤ 8εΩ with ε ∈ (0, 1), the oscillatory period Tosc (T ) := 2π/ωQ (T ) satisfies 1 ≤
Tosc (T )/T0 ≤ (1 − ε2 )−1/2 (T0 := π/Ω).
1
′ =
Proof. Differentiating ωQ (T )2 = 4Ω2 − 16
(S(T ) − 2γϕ (T ))2 with respect to T gives 2ωQ ωQ
1
′
′
− 8 (S − 2γϕ )(S − 2γϕ ), and dividing by 2ωQ yields (10). At 2γϕ (T∗ ) = S(T∗ ), the first factor vanishes identically regardless of S ′ (T∗ ) and γϕ′ (T∗ ) (Lean T08). If 2γϕ (T ) ≡ S(T ), then
(S(T ) − 2γϕ (T ))2 ≡ 0 leaves ωQ (T ) ≡ 2Ω strictly constant (Lean T09, T11, certificate C04). Fi2
2
2
nally,
√ |S(T ) − 2γϕ (T )| ≤ 8εΩ implies ωQ (T ) ≥ 4Ω (1 − ε ) (Lean T10), hence T0 ≤ Tosc (T ) ≤
2
T0 / 1 − ε .

5

Theorem 3: Waiting-Time Precision Ntick = 4 = 22 and Triple
Coincidence

√
Consider now the unidirectional renewal clock (Γ− = 0, Γ := Γ+ > 0, Ltick = Γ|0⟩⟨1|). Immediately after a tick jump, the system resets identically to ρ(0) = |0⟩⟨0|, making the inter-tick waiting
times τ1 , τ2 , . . . i.i.d. with density w(τ ) = Γ⟨1|eL0 τ (|0⟩⟨0|)|1⟩, where L0 (ρ) := L(ρ)−Γ|0⟩⟨1|ρ|1⟩⟨0|
is the conditional no-jump generator.
Theorem 3 (Exact Waiting-Time Distribution, Ntick = 4 = 22 , and Triple Coincidence at
γϕ = Γ/2). In the unidirectional N = 2 GKSL clock (Γ > 0, Γ− = 0, Ω > 0, γϕ ≥ 0), let
α := 2γϕ /Γ ≥ 0 and y := 8Ω2 /Γ2 > 0. Then:
b
(a) RExact Laplace transform and moments: The waiting-time Laplace transform w(s)
:=
∞ −sτ
e
w(τ
)
dτ
is
0
b
w(s)
=

4ΓΩ2
,
2s3 + (3Γ + 2γϕ )s2 + (Γ2 + 2Γγϕ + 8Ω2 )s + 4ΓΩ2

b
yielding w(0)
= 1, mean waiting time ⟨τ ⟩ =

Ntick (y, α) :=

(11)

Γ2 +2Γγϕ +8Ω2
= Γ2 1+α+y
, and exact tick precision
y
4ΓΩ2

⟨τ ⟩2
(1 + α + y)2
=
.
Var(τ )
(1 + α + y)2 − (3 + α)y

(12)

(b) Universal AM–GM optimum and Aldous–Shepp breaking: For every fixed α ≥ 0,
Ntick (y, α) attains its unique global maximum over y > 0 at y∗ = 1 + α (i.e. 8Ω2∗ = Γ(Γ +
2γϕ )), with exact value
max Ntick (Ω, Γ, γϕ ) =
Ω>0

4(Γ + 2γϕ )
4(1 + α)
=
.
1 + 3α
Γ + 6γϕ

(13)

At γϕ = 0 (α = 0), maxΩ Ntick = 4 = 22 , strictly doubling the classical N = 2 Aldous–Shepp
cl (2) ≤ 2.
ceiling Ntick
(c) Exact Triple Coincidence at γϕ = Γ/2 (α = 1): The same dissipation balance line
γϕ = Γ/2 of Theorems 1–2 is the exact boundary of super-classical tick precision:
max Ntick > 2 ⇐⇒ γϕ <
Ω>0

Γ
,
2

max Ntick = 2 ⇐⇒ γϕ =
Ω>0

Γ
,
2

4
Γ
< max Ntick < 2 ⇐⇒ γϕ > .
Ω>0
3
2
(14)

For any fixed Ω > 0, limγϕ →∞ Ntick (Ω, Γ, γϕ ) = 1 (Zeno Poisson limit).

7


Figure 2: Shattering the Aldous–Shepp Bound (Ntick = 4 = 22 ) and Exact Triple
Coincidence at α = 1 (Theorem 3). (a) Exact tick precision Ntick (Ω/Γ, α) across α ∈
2
{0, 0.5,
√ 1, 2, 5} vs. the classical N = 2 Erlang ceiling (2), reaching Ntick = 4 = 2 at Ω/Γ =
1/(2 2), α = 0 (confirmed by direct time-domain quadrature of w(τ )). (b) Dual-axis visualization
of the triple transition at α = 1 (γϕ = Γ/2): maxΩ Ntick (α) crosses 2 at the exact point where
ωQ /(2Ω) peaks at 1.0 and ∂T ωQ = 0.
Proof. In the basis (ρ00 , ρ11 , v = Im ρ01 )T , the no-jump generator L0 is represented by
0
0
−2Ω


2Ω
L0 =  0 −Γ
.
Ω −Ω −(Γ/2 + γϕ )




2

b
Solving (sI − L0 )x = (1, 0, 0)T yields x2 (s) = 2s3 +(3Γ+2γϕ )s2 +(Γ4Ω
=
2 +2Γγ +8Ω2 )s+4ΓΩ2 , so w(s)
ϕ
b
b ′ (0) = 2(1+α+y)
Γx2 (s) gives (11). Differentiating w(s)
at s = 0 gives ⟨τ ⟩ = −w
and Var(τ ) =
Γy


4
′′
2
2
2
b (0) − ⟨τ ⟩ = Γ2 y2 (1 + α) − (1 − α)y + y . By the exact excess identity (Lean T12)
w

(1 + α + y)2 − (1 + α)2 − (1 − α)y + y 2 = (3 + α)y,


forming ⟨τ ⟩2 / Var(τ ) gives (12). Since (1 + α + y)2 − 4(1 + α)y = (y − (1 + α))2 ≥ 0 (Lean T13),
(3+α)y
3+α
the denominator excess ratio (1+α+y)
2 is uniquely maximized at y∗ = 1 + α with value 4(1+α)
−1

3+α
= 4(1+α)
(Lean T14–T15), yielding maxy Ntick = 1 − 4(1+α)
1+3α . Setting α = 0 gives 4 (Lean T16,
certificate C05); comparing 4(1 + α) with 2(1 + 3α) and 43 (1 + 3α) immediately yields (14)
(3+α)y
−1 ) → 0
(Lean T17–T19, certificate C06). At fixed Ω, y is fixed while α → ∞, so (1+α+y)
2 = O(α
and Ntick → 1.

6

Theorem 4: Finite-Affinity FCS, Quantum TUR Violation,
and αTUR = 5

Restoring reverse jumps Γ− > 0 (A = ln(Γ+ /Γ− ) > 0, r = tanh(A/2) ∈ (0, 1)), we compute the exact full counting statistics (FCS) of the net tick count Nnet (t) = N+ (t) − N− (t)
via the tilted Liouvillian L(χ) obtained by replacing Γ+ |0⟩⟨1|ρ|1⟩⟨0| 7→ eiχ Γ+ |0⟩⟨1|ρ|1⟩⟨0| and
Γ− |1⟩⟨0|ρ|0⟩⟨1| 7→ e−iχ Γ− |1⟩⟨0|ρ|0⟩⟨1| in (4). The dominant eigenvalue θ(χ) of L(χ) (θ(0) = 0)
yields the steady current J = −iθ′ (0), diffusion DJ = −θ′′ (0), Fano factor FQ := DJ /J, and
reservoir-dissipation TUR ratio QTUR := A
2 FQ (where Σ̇bath = JA is the entropy dissipated into
the tick jump reservoir, excluding external coherent-drive work as noted in Section 1).
8


Theorem 4 (Exact Finite-Affinity FCS and Universal TUR-Restoration Ceiling αTUR = 5).
For the bidirectional N = 2 GKSL clock (4) with Γ+ > Γ− > 0 (r = tanh(A/2) ∈ (0, 1)),
α = 2γϕ /S ≥ 0, and y = 8Ω2 /S 2 > 0:
(a) Exact steady current and Fano master law:
DJ
1
(3 + α)r2 y
FQ (r, α, y) =
=
1−
> 0.
J
r
(1 + α + y)2
"

Sry
J=
,
2(1 + α + y)

#

(15)

In the unidirectional limit r → 1, FQ (1, α, y) ≡ 1/Ntick (y, α) identically.
(b) Affinity-independent optimal drive and Quantum TUR violation: For every fixed
A > 0 and α ≥ 0, FQ (r, α, y) is uniquely minimized at y∗ = 1 + α (independent of A),
giving


1
3+α
1 3
min
.
(16)
FQ (r, α) = − c(α) r,
c(α) :=
∈
,
r
4(1 + α)
4 4
A
min
Near equilibrium (A → 0+ ), the optimal TUR ratio QTUR (A, α) := A
2 FQ (tanh 2 , α)
expands as
5−α
QTUR (A, α) = 1 −
A2 + O(A4 ).
(17)
48(1 + α)

At α = 0, QTUR (A, 0) < 1 on (0, Amax ) (Amax ≈ 7.962), reaching a global minimum
QTUR ≈ 0.6229 (37.7% below the classical TUR floor 1) near A ≈ 3.59.
(c) Universal sharp dephasing restoration threshold αTUR = 5 (γϕTUR = 52 S): Classical
TUR is satisfied for all drives Ω > 0 and all affinities A > 0 if and only if α ≥ 5 (γϕ ≥ 52 S):


∀A > 0, ∀Ω > 0,


QTUR (A, α, y) > 1

5
⇐⇒ α ≥ 5 ⇐⇒ γϕ ≥ (Γ+ + Γ− ).
2

(18)

Proof. Part (a). In the (ρ00 , ρ11 , v) basis, the tilted generator is
−Γ−
Γ+ eiχ
−2Ω


−iχ
−Γ+
2Ω
L(χ) = Γ− e
.
Ω
−Ω −(S/2 + γϕ )




Its characteristic polynomial P (λ, χ) = det(λI − L(χ)) = λ3 + c2 (χ)λ2 + c1 (χ)λ + c0 (χ) satisfies
c0 (0) = 0. Implicit differentiation of P (θ(χ), χ) = 0 at χ = 0 gives
c′ (0)
θ′ (0) = − 0 ,
c1 (0)

c′′ (0) + 2c′1 (0)θ′ (0) + 2c2 (0)θ′ (0)2
θ′′ (0) = − 0
.
c1 (0)

Sry
Direct expansion in terms of (S, ∆, r, α, y) yields J = −iθ′ (0) = 2(1+α+y)
and FQ = −θ′′ (0)/J =


(3+α)r2 y 
1
r 1 − (1+α+y)2 (verified symbolically and against numerical derivatives of the full 4 × 4 tilted

superoperator; denominator positivity in Lean T26, certificate C07).
Part (b). Because r > 0 enters (15) only as a prefactor multiplying y/(1 + α + y)2 , AM–GM
(1 + α + y)2 ≥ 4(1 + α)y uniquely minimizes FQ at y∗ = 1 + α independently of r, yielding (16)
A3
5 ) and A = 1 + A2 + O(A4 ) into
(Lean T20). Substituting r = tanh(A/2) = A
2 − 24 + O(A
2r
12
 2
A
1
4 ) = 1 − 5−α A2 + O(A4 )
QTUR (A, α) = 2r
(1 − c(α)r2 ) gives QTUR = 1 + 12
− c(α)
A
+
O(A
4
48(1+α)
(Lean T22). At α = 0, r = 4/5 (A = ln 9 < 11/5) gives FQmin = 13/20 and QTUR < 143/200 < 1,
while r = 19/20 certifies QTUR < 0.65 < 1 over Q (Lean T25, certificate C08).
Part (c). If 0 ≤ α < 5, then (17) has a strictly negative A2 coefficient, so QTUR (A, α) < 1
3+α
for all sufficiently small A > 0. Conversely, assume α ≥ 5. Because c(α) = 4(1+α)
is strictly
9


Figure 3: Finite-Affinity Quantum TUR Violation, Universal Threshold αTUR = 5, and
Four-Phase Diagram (Theorems 4 and 6). (a) Optimal TUR ratio QTUR (A, α) vs. affinity
A across α ∈ {0, 1, 2.5, 5, 10}: at α = 0, QTUR drops to 0.6229 (37.7% below the classical TUR
floor 1) near A ≈ 3.59, whereas at α = 5 the curve sits strictly above 1 for all A > 0 via (19).
(b) Unified four-phase diagram in (Ω/S, γϕ /S): the exact TUR-violating island (blue contour,
ceff > 1/3) lies strictly inside the oscillatory region bounded by the Zeno EP curves, visually
confirming the Overdamped TUR-Violation No-Go Theorem.
decreasing in α (Lean T24) with c(5) = 1/3 (Lean T21), we have c(α) ≤ 1/3 and hence for every
r = tanh(A/2) ∈ (0, 1) and every y > 0:

artanh(r)
artanh(r)
r2
QTUR (A, α, y) ≥ QTUR (A, α) =
1 − c(α)r2 ≥
1−
r
r
3

Expanding the absolutely convergent Taylor series artanh(r)
=
r
termwise-positive shifted-index power series
artanh(r)
r2
1−
r
3

!

=1+

∞ 
X
k=2

!

.

r2k
k=0 2k+1 for r ∈ (0, 1) yields the

P∞

∞
X
1
4(k − 1) 2k
1
2k
−
r =1+
r > 1,
2 − 1)
2k + 1 3(2k − 1)
3(4k
k=2


(19)

because every term for k ≥ 2 is strictly positive (Lean T23, certificate C09). Thus QTUR > 1
holds globally for every A > 0 and every Ω > 0 whenever α ≥ 5.

7

Theorem 5: Chiral N = 3 Aharonov–Bohm Clock Shattering
N2 = 9

To test whether coherent tick precision scales beyond N —and even beyond the quadratic benchmark N 2 —in higher-dimensional clocks,
consider the N = 3 chiral ring GKSL clock on C3 with
√
single observable tick jump Ltick = Γ|0⟩⟨2| (Γ > 0) and gauge-fixed Hermitian Hamiltonian
0
u iw


0 v ,
H(u, v, w) =  u
−iw v 0




(u, v, w ∈ R),

(20)

where for u, v ̸= 0 and w ̸= 0 the gauge-invariant Aharonov–Bohm loop flux around the threestate cycle 0 → 1 → 2 → 0 is Φ := arg(H02 H21 H10 ) ∈ (−π, π]; in particular, for u, v < 0 and
H02 = iw = |w|eiΦ , w < 0 sets Φ = −π/2 and w > 0 sets Φ = +π/2.
10


Theorem 5 (N = 3 Destructive-Interference Trap and Chiral Aharonov–Bohm
Shattering of
√
2
N = 9). For the N = 3 unidirectional GKSL clock (20) with Ltick = Γ|0⟩⟨2| and zero dephasing
(γϕ = 0):
(a) Closed tridiagonal law (w = 0) and symmetric interference trap: Setting w = 0
and Γ = 1, exact inversion of the 9 × 9 no-jump Liouvillian L0 yields
tri
Ntick
(u, v) =

(4u4 + u2 + 2v 4 )2
.
16u8 + 32u6 v 2 + 8u6 − 16u4 v 4 − 8u4 v 2 + u4 + 8u2 v 6 − 2u2 v 4 + 4v 8

(21)

sym
For symmetric hopping (u = v = Ω, x := Ω2 > 0), (21) collapses to Ntick
(x) = (6x +
2
2
1) /(44x − 2x + 1), which is strictly trapped below the classical Erlang-3 bound 3:

92
≈ 2.1395 < 3,
43

sym
max Ntick
(x) =
x>0

attained uniquely at x∗ =

7
.
50

(22)

Breaking hopping symmetry (v > u) escapes the trap and shatters Erlang-3: the rational
21 9
tri > 7.9 > 3.
witness (u, v) = ( 100
, 25 ) satisfies Ntick
(b) Shattering the quadratic barrier N 2 = 9 via chiral flux (w ̸= 0): Turning on the
chiral Aharonov–Bohm coupling yields the exact rational witness (u, v, w) = (− 15 , − 31 , − 17 )Γ
(Φ = −π/2) with


Ntick − 51 , − 13 , − 17 =

2892234231649
cl
≈ 11.3301 > 9 = 32 > 3 = Ntick
(3).
255271002949

(23)

(c) Chiral flux-reversal asymmetry (w → −w): Reversing solely the sign of the Aharonov–
Bohm phase (Φ = −π/2 → +π/2) at fixed coupling magnitudes collapses precision in the
rational witness by more than 2.17× to


Ntick − 15 , − 31 , + 17 =

37236112781
≈ 5.2176.
7136641481

(24)

Proof. Solving (−L0 )ρ1 = |0⟩⟨0| and (−L0 )ρ2 = ρ1 in the 9-dimensional real Hermitian densitymatrix basis over Q gives ⟨τ ⟩ = Tr(ρ1 ) and ⟨τ 2 ⟩ = 2 Tr(ρ2 ). At w = 0, symbolic Gaussian
elimination gives ⟨τ ⟩ = (4u4 + u2 + 2v 4 )/(2u2 v 2 ) and (21) (cross-checked over Q against exact
9 × 9 elimination in certificate C14). For u = v (x = u2 ), the cleared-denominator deficit satisfies
the exact perfect-square identity (Lean T27–T28, certificate C10)
92(44x2 − 2x + 1) − 43(6x + 1)2 = (50x − 7)2 ≥ 0,
proving (22) with unique equality at x∗ = 7/50. Direct exact rational evaluation of (21) at
tri > 79/10 > 3 (Lean T29, certificate C11). Finally, exact
(u, v) = (21/100, 9/25) verifies Ntick
9 × 9 rational Gaussian elimination over Q at (u, v, w) = (−1/5, −1/3, ∓1/7) yields the exact
fractions (23) and (24), whose strict inequalities > 11.33 > 9 > 3 and chiral ratio > 2.17 are
verified constructively in Lean T30–T31 and certificates C12–C13.
Remark 1 (Numerical spectral coherence and continuous optima for N = 3). Direct numerical
diagonalization of the full 9×9 Liouvillian L using Definition (6) gives RQ (L) ≈ 4.02 > 6 cot(π/3)
at the rational witness (−1/5, −1/3, −1/7)Γ (verified in test_adversarial.py). Numerical optitri ≈ 7.9472 (tridimization (Nelder–Mead, non-rigorous) locates higher continuous optima at Ntick
agonal) and Ntick ≈ 11.4565, RQ (L) ≈ 4.155 (chiral ring). In Fig. 4(b), adding uniform local site
P
dephasing 2j=0 γϕ D[|j⟩⟨j|](ρ) monotonically degrades both Ntick (γϕ ) and RQ (γϕ ) back below 3
√
and cot(π/3) = 1/ 3.

11


Figure 4: Chiral N = 3 Aharonov–Bohm Clock Shattering N 2 = 9 and Dephasing
Restoration (Theorem 5). (a) Tick precision Ntick (Φ) vs. ring flux Φ/π at (|u|, |v|, |w|) =
( 15 , 13 , 17 )Γ: constructive chiral flux hits Ntick = 11.33 > 9 = 32 , while flux reversal drops precision
2.17× to 5.22 (both far above the symmetric chain trap 92/43 ≈ 2.14 and classical Erlang-3
P
ceiling 3). (b) Increasing uniform local site dephasing 2j=0 γϕ D[|j⟩⟨j|](ρ) monotonically degrades
both Ntick (γϕ ) √and RQ (L) (Eq. (6)) back below the classical Erlang-3 (3) and Barato–Seifert
(cot(π/3) = 1/ 3) ceilings.

8

Theorem 6: Four-Phase Dephasing Hierarchy and Overdamped
TUR No-Go

Combining Theorems 1, 2, 3, and 4 reveals both a strict ordering of dephasing thresholds and an
exact impossibility theorem linking spectral coherence to thermodynamic precision.
Theorem 6 (Four-Phase Dephasing Hierarchy and Oscillatory Necessity for Quantum TUR
Violation). For the N = 2 GKSL clock (4) with Ω > 0, S = Γ+ + Γ− > 0, and γϕ ≥ 0:
(a) Exact four-phase threshold chain: Whenever Ω > S/2, the three universal dephasing
thresholds satisfy the strict hierarchy (Lean T33–T35, certificate C15)
0 < γϕcl =

S
5
S
< γϕTUR = S < γϕEP,+ = + 4Ω,
2
2
2

(25)

partitioning γϕ ∈ [0, ∞) into four sharp regimes when evaluated on their respective domains:
• Phase I (0 ≤ γϕ < S/2): dephasing-accelerated oscillatory spectrum (∂γϕ ωQ > 0),
unidirectional (Γ− = 0, S = Γ) super-classical tick precision (maxΩ Ntick > 2), and
bidirectional (Γ− > 0) TUR-violation capability (inf Ω,A>0 QTUR < 1).
• Balance boundary (γϕ = S/2): global spectral frequency peak ωQ = 2Ω, exact unidirec2r
tional crossover maxΩ Ntick = 2 (for bidirectional r < 1, maxΩ FQ−1 = 2−r
2 < 2), and
first-order spectral temperature-compensation locus ∂T ωQ = 0 under the C 1 thermal
hypotheses of Theorem 2.
• Phase II (S/2 < γϕ < 5S/2): Zeno-slowed oscillatory spectrum (∂γϕ ωQ < 0), unidirectional sub-classical precision (maxΩ Ntick < 2), yet persistent bidirectional TURviolation capability (inf Ω,A>0 QTUR < 1; at fixed Ω, TUR violation occurs inside the
bounded island ceff (α, y) > 1/3, which lies strictly within Ω/S < 1, Fig. 3b).
• Phase III (5S/2 ≤ γϕ < γϕEP,+ ): oscillatory (RQ (L) > 0) yet globally TUR-compatible
(QTUR > 1 for all Ω, A > 0).
12


• Phase IV (γϕ ≥ γϕEP,+ ): classical overdamped Zeno (RQ (L) = 0, globally TURcompatible).
(b) Overdamped TUR-Violation No-Go (Oscillatory Necessity): For every parameter
2 ≤ 0 ⇐⇒ 8y ≤ (1 − α)2 ), the effective
triple (Ω, S, γϕ ) in the overdamped regime (ωQ
(3+α)y
reduction coefficient ceff (α, y) := (1+α+y)
2 satisfies ceff (α, y) < 1/3 strictly. Consequently,
2
ωQ
≤ 0 =⇒ QTUR (A, α, y) > 1

for every affinity A > 0.

(26)

In particular, breaking the Barato–Seifert spectral ceiling (RQ > 0) is a strictly necessary
condition for violating the classical TUR in the N = 2 GKSL clock.
Proof. Part (a) follows immediately from 0 < S < 5S and 5S < S + 8Ω ⇐⇒ S < 2Ω (Lean T33–
T35), together with Theorems 1–4 (and the island boundary ceff (α, y) > 1/3 ⇐⇒ y 2 − (7 + α)y +
(1 + α)2 < 0, whose largest root over α ∈ [0, 5) occurs at α = 3 with y = 8 ⇐⇒ Ω/S = 1). For
Part (b), by (15) and (19), QTUR (A, α, y) = artanh(r)
(1−ceff (α, y)r2 ) > 1 holds for every r ∈ (0, 1)
r
whenever ceff (α, y) ≤ 1/3. If α > 5, Theorem 4(c) already yields ceff (α, y) ≤ c(α) < c(5) = 1/3
2
strictly for all y > 0. Assume now α ∈ [0, 5] and 0 < y ≤ y0 (α) := (1−α)
(note that at
8
α = 1, y0 (1) = 0, so no y > 0 is overdamped). Define P (α, y) := (1 + α + y)2 − 3(3 + α)y =
y 2 − (7 + α)y + (1 + α)2 ; then ceff (α, y) < 1/3 ⇐⇒ P (α, y) > 0. Since α ∈ [0, 5], we have
(1 − α)2 ≤ 16, hence y ≤ y0 (α) ≤ 2, which implies ∂y P (α, y) = 2y − (7 + α) ≤ 4 − 7 = −3 < 0
on [0, y0 (α)]. Thus P (α, y) ≥ P (α, y0 (α)) throughout the overdamped region for all α ∈ [0, 5].
Clearing the denominator 64 at y0 (α) = (1 − α)2 /8 yields the exact sum-of-squares identity
(Lean T36, certificate C16):
(1 − α)2
64 P α,
8

!

= 64(1 + α)2 − 8(7 + α)(1 − α)2 + (1 − α)4 = (α2 − 6α − 3)2 + 192α > 0 (27)

for every α ≥ 0 (strictly positive at α = 0 where it equals 9, and for α > 0 because 192α > 0).
Hence P (α, y) > 0 and ceff (α, y) < 1/3 everywhere in the overdamped region, proving (26).

9

Triple-Layer Formal and Adversarial Verification

All six theorems are audited by three independent, reproducible verification layers bundled in
this AIRR deposit:
1. Constructive Zero-Import Lean 4.36.0 Formalization (lean/QuantumBiologicalClocks.lean):
36 theorems (T01–T36) formalizing the cleared-integer spectrum, dephasing acceleration,
Zeno EP, thermal compensation identities, AM–GM optimality, triple coincidence at α = 1,
TUR threshold αTUR = 5, shifted-index power-series numerator 4(k − 1) > 0, N = 3 symmetric trap (50x − 7)2 ≥ 0, chiral witness inequalities > 11.33 > 9 > 3, four-phase chain,
and sum-of-squares identity (27) (analytic derivatives, Laplace transforms, and series convergence are proved in Sections 3–8). Compiles under lean -DwarningAsError=true with
0 sorry, 0 Classical.choice, and BAD_AXIOMS=[].
2. AST-Audited Pure-Stdlib Exact-Q Verifier (verify_zero_float.py): Uses exclusively Python int and fractions.Fraction, self-audits its AST (counts=[0,0,0,0,0]),
and emits 16 SHA-256 certificates (C01–C16), including exact 9 × 9 rational Gaussian elimination for the chiral N = 3 witnesses and exact rational upper/lower series bounds for
artanh(r), with manifest hash adbabdc6caaa4ce0....
3. Adversarial Full-GKSL Test Suite (tests/test_adversarial.py): 73 parametrized
pytest checks verifying full 4 × 4 and 9 × 9 density-matrix superoperators, CPTP trace
and positivity under eLt , direct time-domain quadrature of w(τ ) confirming Ntick = 4.000,
13


Arrhenius thermal sweeps confirming Q10 = 1, numerical SCGF derivatives of L(χ), restoration above α = 5 across 6 decades of affinity, chiral N = 3 precision/asymmetry/dephasing
erasure, and exhaustive overdamped TUR no-go sweeps. All 73/73 tests pass.

10

Discussion, Physical Scope, and Open Problems

The six theorems above uncover a tight geometric architecture governing non-commutative quantum timekeeping. Rather than acting merely as an enemy of precision, pure dephasing below
the balance line (γϕ < S/2) actually accelerates a coherently driven clock while guiding it toward exact circadian temperature compensation (Q10 = 1) right at the critical line γϕ = S/2
where super-classical tick precision (Ntick > 2) ends. Meanwhile, thermodynamic precision advantage (QTUR < 1) survives five times deeper into dephasing (up to γϕTUR = 52 S), yet remains
strictly tethered to spectral coherence (RQ > 0) by the Overdamped TUR-Violation No-Go
Theorem 6(b).
Four Concrete Open Problems.
max (2) = 4 = 22
1. Asymptotic N -scaling of chiral Aharonov–Bohm clocks: Since Ntick
max (3) ≈ 11.4565 > 32 , what is the exact supremum sup N
and Ntick
√H tick (N ) over all Hermitian
N × N Hamiltonians with a single rank-1 tick jump Ltick = Γ|0⟩⟨N − 1|? Does it grow as
O(N 2 ) with prefactor > 1, or super-quadratically?

2. Exact finite-affinity TUR restoration threshold for N ≥ 3: For N = 2 we proved
αTUR = 5 via the shifted-index power series (19). Does the chiral N = 3 bidirectional clock
possess an analogous closed-form critical dephasing threshold αTUR (3), and does oscillatory
coherence (RQ > 0) remain necessary for TUR violation at all N ≥ 3?
3. Many-body collective synchronization of coupled quantum clocks: Coupling M
identical N = 2 GKSL clocks via weak Heisenberg exchange (bridging to our spatial framework [22]), can collective phase locking push Ntick to O(M 2 ) while preserving Q10 = 1
temperature compensation?
4. Non-Markovian structured baths: When the dephasing reservoir is non-Markovian
(e.g. vibrational protein modes with Lorentzian spectral density), can memory backflow
extend the super-classical precision and TUR-violation thresholds past γϕcl = S/2 and
γϕTUR = 5S/2?

A

Verification Inventories: 36 Lean 4.36.0 Theorems and 16
Exact-Q Certificates

A.1

Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[])
ID

Formalized Statement in lean/QuantumBiologicalClocks.lean

T01–T03

Classical N = 2 real Markov spectrum and exact N = 2 GKSL
2
discriminant 16ωQ
= 64Ω2 − (S − 2γϕ )2 .
Global frequency peak at 2γϕ = S, strict dephasing acceleration, Zeno
EP vanishing, and overdamped freezing.
First-order and global circadian temperature compensation (Q10 = 1),
period-protection band, and 10× Arrhenius witness.
Exact Ntick excess identity, AM–GM deficit (y − (1 + α))2 , universal
2
ceiling 4(1+α)
1+3α , and Ntick = 4 = 2 .

T04–T07
T08–T11
T12–T16

14


ID

Formalized Statement in lean/QuantumBiologicalClocks.lean

T17–T19

Exact triple coincidence max Ntick = 2 at α = 1, sharp dichotomy
across α = 1, and 4/3 dephasing floor.
Finite-affinity Fano minimum, exact αTUR = 5 threshold, Book
Taylor numerator 4(k − 1) > 0, monotonicity, and r = 4/5 witness.
N = 3 symmetric trap (50x − 7)2 ≥ 0 (≤ 92/43 < 3), asymmetric
> 7.9, chiral > 11.33 > 9 = 32 , > 2.17× flux asymmetry, and
R2Q = 7 > 1/3.
Four-phase threshold ordering (0 < γϕcl < γϕTUR < γϕEP,+ ) and
Overdamped TUR No-Go SOS (α2 − 6α − 3)2 + 192α > 0.

T20–T26
T27–T32

T33–T36

A.2

Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py)
ID

Verified Exact-Q Claim

SHA-256 Prefix

C01
C02

Self-AST zero-float purity audit (counts=[0,0,0,0,0])
N = 2 GKSL spectrum witness
R2Q = 7 > 1/3 = cot2 (π/3)
Dephasing acceleration peak at γϕ = S/2 and Zeno EP at
S/2 + 4Ω
Exact global thermocompensation Q10 = 1 and 99/100
off-balance band
Waiting-time optimum Ntick = 4 = 22 doubles classical
bound 2
Triple coincidence at α = 1: max Ntick crosses 2 exactly
Finite-affinity FCS Fano minimum FQmin = 1/r − c(α)r at
y∗ = 1 + α
Certified exact-Q TUR violation QTUR < 0.65 < 1
(r = 4/5, 19/20)
Universal TUR restoration at αTUR = 5 via Book Taylor
series
N = 3 symmetric tridiagonal interference trap
Ntick ≤ 92/43 < 3
Asymmetric N = 3 tridiagonal (21/100, 9/25, 0) yields
Ntick > 7.9 > 3
Chiral N = 3 Aharonov–Bohm witness shatters N 2 = 9
(> 11.33)
Chiral flux-reversal asymmetry (> 2.17× collapse under
w → −w)
Exact match: 9 × 9 rational elimination vs. closed N = 3
formula
Strict four-phase dephasing chain
0 < γϕcl < γϕTUR < γϕEP,+
Overdamped TUR No-Go SOS identity
(α2 − 6α − 3)2 + 192α > 0

91078ce98b5da68a
e9986164a7d9cd6f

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

e1d2c35da1fb40ad
5e62acf5a1bef3b5
53e0ba133a2a5011
9de42f1b59ba4c79
e04a925d932c4c1b
e9c8a374e11f5f20
37fc04423fff39c4
60982ef120f4c6b9
244fe4016c7aa005
46c79cea77d776ea
ee365c1436f7fd25
546a3a7c7b776c4f
dfb9591491eb36f5
8c9ee5712b6b0b6d

Manifest SHA-256: adbabdc6caaa4ce0f52ede991d641f896e5fe95bcd7804d899c89c8954aedb27.

15


References
[1] Masato Nakajima, Keiko Imai, Hiroshi Ito, Taeko Nishiwaki, Yoriko Murayama, Hideo
Iwasaki, Tokitaka Oyama, and Takao Kondo. Reconstitution of circadian oscillation of
cyanobacterial KaiC phosphorylation in vitro. Science, 308(5720):414–415, 2005.
[2] N. Dmitriev and E. Dynkin. On the characteristic numbers of a stochastic matrix. Doklady
Akademii Nauk SSSR, 49:159–162, 1945.
[3] F. I. Karpelevich. On the characteristic roots of matrices with nonnegative elements. Izvestiya
Akademii Nauk SSSR. Seriya Matematicheskaya, 15(4):361–383, 1951.
[4] Andre C. Barato and Udo Seifert. Coherence of biochemical oscillations is bounded by
driving force and network topology. Physical Review E, 95(6):062409, 2017.
[5] David Aldous and Larry Shepp. The least variable phase type distribution is Erlang. Communications in Statistics. Stochastic Models, 3(3):467–473, 1987.
[6] Andre C. Barato and Udo Seifert. Cost and precision of brownian clocks. Physical Review
X, 6(4):041053, 2016.
[7] Andre C. Barato and Udo Seifert. Thermodynamic uncertainty relation for biomolecular
processes. Physical Review Letters, 114(15):158101, 2015.
[8] Patrick Pietzonka, Andre C. Barato, and Udo Seifert. Universal bounds on current fluctuations. Physical Review E, 93(5):052145, 2016.
[9] Robert Marsland, Wenping Cui, and Jordan M. Horowitz. The thermodynamic uncertainty
relation in biochemical oscillations. Journal of the Royal Society Interface, 16(154):20190098,
2019.
[10] Colin S. Pittendrigh. On temperature independence in the clock system controlling emergence time in Drosophila. Proceedings of the National Academy of Sciences, 40(10):1018–
1029, 1954.
[11] Peter Ruoff. Introducing temperature-compensation in any reaction kinetic oscillator model.
Journal of Interdisciplinary Cycle Research, 23(2):92–99, 1992.
[12] Paul Erker, Mark T. Mitchison, Ralph Silva, Mischa P. Woods, Nicolas Brunner, and Marcus
Huber. Autonomous quantum clocks: Does thermodynamics limit our ability to measure
time? Physical Review X, 7(3):031022, 2017.
[13] Mischa P. Woods, Ralph Silva, and Jonathan Oppenheim. Autonomous quantum machines
and finite-sized clocks. Annales Henri Poincaré, 20(1):125–218, 2019.
[14] Florian Meier, Emanuel Schwarzhans, Paul Erker, and Marcus Huber. Fundamental accuracy-resolution trade-off for timekeeping devices.
Physical Review Letters,
131(22):220201, 2023.
[15] Bijay Kumar Agarwalla and Dvira Segal. Assessing the validity of the thermodynamic
uncertainty relation in quantum systems. Physical Review B, 98(15):155438, 2018.
[16] Junjie Liu and Dvira Segal. Thermodynamic uncertainty relation in quantum thermoelectric
junctions. Physical Review E, 99(6):062141, 2019.
[17] Giacomo Guarnieri, Gabriel T. Landi, Stephen R. Clark, and John Goold. Thermodynamics
of precision in quantum nonequilibrium steady states. Physical Review Research, 1(3):033021,
2019.
16


[18] Lluis
Eriksson.
Non-commutative
evolutionary
dynamics.
AIRR
preprint
ARR-2026-31HZQD7CW79MQ8ES,
https://airr.science/papers/
ARR-2026-31HZQD7CW79MQ8ES/, 2026.
[19] Lluis Eriksson.
Non-commutative quantum
preprint
ARR-2026-5XW1JR6MZP9X98SA,
ARR-2026-5XW1JR6MZP9X98SA/, 2026.

kinetic proofreading.
AIRR
https://airr.science/papers/

[20] Lluis Eriksson.
Quantum chemical reaction network theory.
AIRR
preprint
ARR-2026-0F7TWRXXRA9NNBTB,
https://airr.science/papers/
ARR-2026-0F7TWRXXRA9NNBTB/, 2026.
[21] Lluis Eriksson.
Non-commutative quantum allostery and ultrasensitive biosensing.
AIRR preprint ARR-2026-03G9K9YB7G9F1APW, https://airr.science/papers/
ARR-2026-03G9K9YB7G9F1APW/, 2026.
[22] Lluis Eriksson. Non-commutative quantum morphogenesis: Equal-diffusion Lindblad–
Turing instability, exact reactivity–dispersion equivalence, and Bloch-ball pattern formation. AIRR preprint ARR-2026-4ZTB1WN1HX9JST5G, https://airr.science/papers/
ARR-2026-4ZTB1WN1HX9JST5G/, 2026.
[23] Vittorio Gorini, Andrzej Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[24] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.

17
