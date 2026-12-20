# Non-Commutative Quantum Molecular Motors: Load-Assisted Acceleration, Sub-to-Super-Poissonian Bunching Transitions, and Dephasing-Widened Pietzonka-Seifert Breaking

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4899RBAM2J9CPTJD/](https://airr.science/papers/ARR-2026-4899RBAM2J9CPTJD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4899RBAM2J9CPTJD/ARR-2026-4899RBAM2J9CPTJD-v1.pdf](https://airr.science/papers/ARR-2026-4899RBAM2J9CPTJD/ARR-2026-4899RBAM2J9CPTJD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4899RBAM2J9CPTJD` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** airr-non-commutative-quantum-biology
- **Keywords:** non-commutative quantum biology, quantum molecular motors, Pietzonka-Seifert trade-off, load-assisted acceleration, super-Poissonian bunching, dephasing-assisted quantum transport, efficiency at maximum power, GKSL master equation
- **AIRR-RATING-1.4 Screening:** 3.73/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264899rbam2j9cptjd.v1](https://n2t.net/ark:/77985/a1arr20264899rbam2j9cptjd.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Molecular Motors: Load-Assisted Acceleration, Sub-to-Super-Poissonian Bunching Transitions, and Dephasing-Widened Pietzonka-Seifert Breaking. AIRR.SCIENCE, ARR-2026-4899RBAM2J9CPTJD (v1). https://airr.science/papers/ARR-2026-4899RBAM2J9CPTJD/

```bibtex
@article{arr_2026_4899rbam2j9cptjd,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Molecular Motors: Load-Assisted Acceleration, Sub-to-Super-Poissonian Bunching Transitions, and Dephasing-Widened Pietzonka-Seifert Breaking}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4899RBAM2J9CPTJD (v1)},
  url     = {https://airr.science/papers/ARR-2026-4899RBAM2J9CPTJD/},
}
```

## Abstract

Classical constant-sum unicyclic stochastic molecular motors walking against an opposing mechanical load f in (0, f_stall) satisfy monotonic force-velocity braking (dv/df < 0), linear-response efficiency at maximum power eta_EMP = 1/2, and the universal Pietzonka-Seifert trade-off Pi_PS <= 1. Solving the exact full counting statistics of a driven/collisional local-GKSL time-independent two-conformation quantum molecular motor (hbar = 1) with mechanical Stark load detuning delta(f) = eps0 - f*L, constant-sum local-basis stepping rates Gamma_+ + Gamma_- = S, and local pure dephasing (A = 1 + 2*gamma_phi/S, d = 2*delta/S, y = 8*Omega^2/S^2), we explicitly derive the steady-state dephasing power exchange E_dot_phi = -((A-1)/A)*delta(f)*J, delimit all thermodynamic ratios to the stepping reservoir Sigma_dot_jump = J*A(f), and prove six exact theorems: (1) mechanical ENAQT peaking at A* = |d| and load-assisted acceleration (dv/df > 0); (2) Stark-resonant efficiency at maximum power eta_EMP -> 1^- surpassing the linear-response benchmark 1/2 below chemical stall eta < 1 (with O(1/kappa) dimensional peak power); (3) exact detuned scaled-Fano law r*F_Q = 1 - r^2*C_eff with a bunching transition at d_bun(A) for A < 2 and universal dephasing silencing for A >= 2; (4) universal velocity J(y*) = S*r/4 along the extremal-drive branch y* = A + d^2/A and sharp jump-reservoir Pietzonka-Seifert breaking window d^2 < A^2(6-A)/(6+A), widened >4.54x in d^2 up to 90*sqrt(5) - 198 at A_peak = 3*sqrt(5) - 3; (5) universal dephasing (A >= 6) and load (|d| >= 2, via SOS A(A-4)^2 + 2(A-3)^2 + 6 > 0) No-Go ceilings; and (6) a dephasing-induced re-entrant four-stage transition along y* = A + d^2/A (for small affinity A_aff > 0) certified on d = 7/4 (-1/260 -> 32/113 -> 817/2440 > 1/3 -> 1201/3750). Verified via 36 zero-axiom Lean 4.36.0 theorems, 16 AST-pure exact-Q SHA-256 certificates, and 75 full-GKSL adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-4899RBAM2J9CPTJD v1 [airr-non-commutativ...] 13 Dec 2026

Non-Commutative Quantum Molecular Motors:
Load-Assisted Acceleration, Sub-to-Super-Poissonian
Bunching Transitions, and Dephasing-Widened
Pietzonka–Seifert Breaking
Lluis Eriksson
Independent Research, Non-Commutative Quantum Biology Program (airr.science)

December 7, 2026
Abstract
Classical constant-sum unicyclic stochastic molecular motors walking against an opposing
mechanical load f ∈ (0, fstall ) (fstall = ∆µ/L) satisfy three rigid biophysical benchmarks:
(i) monotonic force–velocity braking (∂f v < 0); (ii) linear-response efficiency at maximum
lin
power ηEMP
= 1/2; and (iii) the universal Pietzonka–Seifert trade-off between power P = f v,
mechanochemical efficiency η = f L/∆µ, and trajectory displacement variance rate Dx :=
η
2P
limt→∞ Var(Xt )/t, Πcl
PS := βf 2 Dx 1−η ≤ 1.
Here we solve the exact full counting statistics of a driven local-GKSL time-independent
two-conformation quantum molecular motor (ℏ = 1) whose coherent conformational coupling
H(f ) = 21 δ(f )σz + Ωσx experiences a mechanical Stark load detuning δ(f ) = ε0 − f L, paired
with constant-sum local-basis stepping rates Γ+ (f ) + Γ− (f ) = S, Γ+ (f )/Γ− (f ) = eA(f )
(A(f ) = β(∆µ − f L), r = tanh(A/2)), and local pure dephasing γϕ (A := 1 + 2γϕ /S ≥ 1, d :=
2δ(f )/S, y := 8Ω2 /S 2 ). Because local σz dephasing does not commute with H(f ) and local
jumps ignore (δ, Ω), we explicitly derive the exact steady-state dephasing power exchange Ėϕ =
− A−1
A δ(f )J and delimit all thermodynamic ratios (η and the jump-reservoir Pietzonka–Seifert
ratio ΠPS ) to the stepping reservoir Σ̇jump = JA(f ) rather than total entropy production of
an autonomous motor. Within this exact local-GKSL framework we prove six theorems:
1. Exact Velocity, Mechanical ENAQT, and Load-Assisted Acceleration (Theorem 1): v(f ) = L 2(A2SrAy
+Ay+d2 ) exhibits exact environment-assisted quantum transport (ENAQT) peaking at A∗ = |d| (γϕ∗ = |δ(f )| − S/2) for |d| > 1, and strong
load-assisted acceleration (∂f v > 0, mechanical negative differential mobility) whenever
4d(f ) sinh A(f ) > βS(A2 + Ay + d2 ).
2. Efficiency at Maximum Power ηEMP → 1− (Theorem 2): Positioning the Stark
resonance ε0 = η0 ∆µ at any η0 ∈ (1/2, 1) with large dimensionless sharpness κ =
2∆µ/S ≫ 1 (narrow resonance width 1/κ ≪ 1) shifts the global power maximum arbitrarily close to η0 (ηEMP → 1− ), surpassing the classical linear-response benchmark
1/2 while remaining below the chemical stall ratio η < 1 (with dimensional peak power
scaling as O(1/κ) at fixed ∆µ, A, y).
3. Exact Detuned Fano Law, Bunching Transition, and Dephasing Silencing
(Theorem 3): Via the 4×4 tilted Liouvillian L(χ), the affinity-scaled Fano factor obeys
2
(A+2)+(A−2)d2 ]
rFQ = 1 − r2 Ceff (A, d, y) with Ceff = y[A (A
(measuring noise relative to the
2 +Ay+d2 )2
classical unicyclic bidirectional-Poisson baseline Fcl = 1/r). For A ∈ [1, 2) (γϕ < S/2),
stepping undergoes an exact transition from suppressed (rFp
Q < 1) to super-bidirectionalPoisson
burst
bunching
(rF
>
1)
at
|d|
=
d
(A)
:=
A
(A + 2)/(2 − A) (dbun (1) =
Q
bun
√
3). For A ≥ 2 (γϕ ≥ S/2), bunching is universally silenced (Ceff > 0 for all d ∈ R),
enabling simultaneous ENAQT speedup and noise silencing.
4. Extremal Drive, Universal Velocity Sr/4, and Dephasing-Widened Pietzonka–
Seifert Breaking (Theorem 4): Along the extremal-drive branch y∗ = A + d2 /A, ve∗
locity locks universally to J(A, d, y∗ ) = Sr/4 (independent of A and d), while Ceff
(A, d) =

1


A2 −d2
1
4 + 2A(A2 +d2 ) .

The jump-reservoir Pietzonka–Seifert ratio breaks ΠPS > 1 (for some
2

(6−A)
affinity A > 0) if and only if d2 < d2PS (A) := A 6+A
(A ∈ [1, 6)). Counterintuitively,
adding pure√dephasing widens this load window
more
than 4.54× in d2 , from 5/7 at
√
A = 1 to 90 5 − 198 ≈ 3.2461 at Apeak = 3 5 − 3 ≈ 3.7082.

5. Universal Load and Dephasing No-Go Ceilings (Theorem 5): For A ≥ 6 (γϕ ≥
5
2 S), ΠPS < 1 holds globally for all loads and affinities. Moreover, the explicit sum-ofsquares identity A3 − 6A2 + 4A + 24 ≡ A(A − 4)2 + 2(A − 3)2 + 6 > 0 proves d2PS (A) < 4
for all A ≥ 0: no load with |d| ≥ 2 (|δ(f )| ≥ S) can ever break the jump-reservoir
Pietzonka–Seifert ceiling at any dephasing or drive.
6. Dephasing-Induced Re-Entrant Four-Stage Transition
(Theorem 6): For every
p √
p
fixed load in the intermediate band |d| ∈ ( 5/7, 90 5 − 198), increasing dephasing
along the extremal-drive branch y∗ = A + d2 /A drives a re-entrant transition from
ΠPS < 1 into jump-reservoir Pietzonka–Seifert breaking (ΠPS > 1, for sufficiently small
affinity A > 0) and back to ΠPS < 1—certified on the exact rational witness d = 7/4
∗
∗
∗
traversing Ceff
(1) = −1/260 < 0 (bunching) → Ceff
(2) = 32/113 (silenced) → Ceff
(4) =
∗
817/2440 > 1/3 (breaks ΠPS ≤ 1 on A ∈ (0, 0.260)) → Ceff (6) = 1201/3750 < 1/3
(restored).
All algebraic identities and rational witnesses are verified via 36 constructive zero-import
Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-pure exact-Q SHA-256 certificates, and 75
full-GKSL adversarial pytest checks archived in this AIRR deposit. Physical scope is explicitly delimited to synthetic open-quantum nanomotors rather than wet room-temperature
cytoskeletal proteins.

Contents
1 Introduction and Scientific Positioning

3

2 Model Formulation and Preliminaries

4

3 Theorem 1: Exact Velocity, Mechanical ENAQT, and Load-Assisted Acceleration
5
4 Theorem 2: Efficiency at Maximum Power ηEMP → 1−

7

5 Theorem 3: Detuned Fano Law, Bunching Transition, and Dephasing Silencing

7

6 Theorem 4: Drive Optimality and Dephasing-Widened Pietzonka–Seifert Breaking
9
7 Theorem 5: Universal Load and Dephasing No-Go Ceilings

10

8 Theorem 6: Dephasing-Induced Re-Entrant Four-Stage Transition

11

9 Triple-Layer Formal and Adversarial Verification

11

10 Discussion, Physical Scope, and Open Problems

12

A Verification Inventories: 36 Lean 4.36.0 Theorems and 16 Exact-Q Certificates 13
A.1 Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[]) . . . . . 13
A.2 Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py) . . . . 13

2


1

Introduction and Scientific Positioning

Processive biological molecular motors—such as kinesin, myosin, and F0 F1 -ATP synthase—transduce
chemical free energy ∆µ into directed mechanical steps of size L against an opposing force
f [1, 2, 3, 4]. In classical stochastic thermodynamics, any unicyclic Markovian molecular motor
operating in a nonequilibrium steady state obeys three tight structural laws:
1. Monotonic force–velocity braking: Increasing an opposing load f ∈ (0, fstall ) (fstall :=
∆µ/L) strictly reduces the chemical driving affinity A(f ) = β(∆µ − f L) and slows classical
unicyclic stepping (∂f v < 0).
2. Linear-response efficiency at maximum power: Near equilibrium (v(f ) ∝ ∆µ −
f L), mechanical power P (f ) = f v(f ) peaks at thermodynamic efficiency η := f L/∆µ =
1/2 [5, 6].
3. Universal Pietzonka–Seifert power–efficiency–constancy trade-off: By the classical Thermodynamic Uncertainty Relation (TUR) [7], Pietzonka and Seifert [8] proved that
steady-state power P = f v, efficiency η = f L/∆µ, and trajectory displacement variance
rate Dx := limt→∞ Var(Xt )/t (twice the standard Fickian diffusion constant DFick = 21 Dx )
satisfy
η
P
η
2P
=
≤ 1,
(1)
Πcl
PS :=
2
2
βf Dx 1 − η
βf DFick 1 − η
forbidding simultaneous high power, near-unit efficiency, and low positional noise in classical
Markovian motors.
Within our ongoing program of Non-Commutative Quantum Biology—extending our studies of non-commutative evolutionary dynamics [9], quantum kinetic proofreading [10], quantum
chemical reaction network theory [11], quantum allostery [12], quantum morphogenesis [13], and
quantum biological clocks [14]—we introduce the detuned mechanical-load axis δ(f ) = ε0 − f L
into a time-independent two-conformation GKSL [15, 16] quantum molecular motor (working
throughout in natural units ℏ = 1).
Relation to double-quantum-dot (DQD) transport and quantum-TUR literature.
Mathematically, the 4 × 4 tilted Liouvillian (6) is structurally isomorphic to canonical coherently
coupled double-quantum-dot (DQD) and two-level junction models in mesoscopic full counting
statistics (FCS) [17, 18], where detuning-induced super-Poissonian noise enhancement (coherenceinduced bunching) and dephasing suppression were famously identified by Kießlich et al. [18], and
where coherence-driven violations of the classical Thermodynamic Uncertainty Relation (TUR)
were established in resonant or weak-coupling thermoelectric junctions and masers [19, 20, 21,
22, 23]. What distinguishes the present contribution—both mathematically and biophysically—is
coupling the Stark detuning δ(f ) = ε0 − f L and stepping affinity A(f ) = β(∆µ − f L) to a single
mechanical load variable f and obtaining the complete exact closed-form phase structure over the
full (A, d, y, A) parameter space: (i) the drive-independent universal bunching-silencing boundary
A = 2 (γϕ = S/2) paired with mechanical ENAQT (A∗ = |d|); (ii) the extremal-drive manifold
y∗ = A + d2 /A that locks velocity universally to J = Sr/4 independently of (A, d); (iii) the
exact jump-reservoir Pietzonka–Seifert breaking curve d2 < A2 (6 − A)/(6 + A),
√ proving that
2
pure dephasing widens the load-breaking window > 4.54× in d up to Apeak = 3 5 − 3; (iv) the
exact global sum-of-squares load no-go ceiling |d| ≥ 2 and dephasing no-go A ≥ 6; and (v) the
dephasing-induced four-stage re-entrant transition certified on d = 7/4.
Whereas our previous zero-detuning clock analysis [14] studied resonant driving (δ = 0)
where pure dephasing monotonically degrades precision, introducing a mechanical Stark detuning
δ(f ) ̸= 0 reverses that intuition completely: (i) detuned coherence creates super-bidirectionalPoisson step bunching (rFQ > 1, above the classical unicyclic baseline Fcl = 1/r) below γϕ = S/2,
3


which dephasing universally silences at γϕ ≥ S/2; (ii) dephasing simultaneously accelerates offresonant stepping (mechanical ENAQT [24, 25]); and (iii) remarkably, adding dephasing expands
the load window of jump-reservoir Pietzonka–Seifert violation by more than 4.54× in d2 , driving
a re-entrant four-stage transition on fixed off-resonant loads such as d = 7/4.
Honest physical scope, local-GKSL thermodynamic accounting, and disclosure. Following the AIRR-FOUNDER-1.0 protocol, this manuscript is founder-authored with formal Lean 4.36.0
and exact-Q auditing. All six theorems are exact mathematical results for the driven local-basis
2-level GKSL generator (2). As detailed in Remark 1 below, local-GKSL master equations with
Ωσx and σz dephasing are not thermodynamically self-contained passive autonomous engines:
at A(f ) = 0 the generator relaxes to I/2 rather than the Gibbs state e−βH /Z, and because
[σz , H(f )] = 2iΩσy ̸= 0, pure dephasing exchanges nonzero energy Ėϕ = − A−1
A δ(f )J with the
motor (representing an external coherent drive/collision protocol or infinite-temperature dephasing bath). Accordingly, η := f L/∆µ < 1 denotes the substrate-to-load mechanochemical ratio
(strictly below chemical stall fstall = ∆µ/L), and ΠPS = 2/(AFQ ) evaluates the Pietzonka–
Seifert ratio strictly with respect to the stepping-reservoir entropy production Σ̇jump := JA(f ) =
βP (1 − η)/η [20, 21, 22]; we do not claim Second-Law violation or autonomous total-entropy
TUR breaking once external drive and dephasing-bath costs are included (Open Problem 3).
Likewise, we explicitly do not claim coherent mechanical Stark resonances in room-temperature
wet cytoskeletal motors (kinesin/myosin at 300 K experience strong dephasing A ≫ 6, where Theorem 5 restores classical transport); our laws apply to engineered driven quantum nanomotors,
optomechanical/superconducting ratchets, and cryogenic double-quantum-dot transducers.

2

Model Formulation and Preliminaries

Definition 1 (Detuned Two-Conformation Local-GKSL Quantum Molecular Motor). Working
in natural units ℏ = 1, consider a driven molecular motor stepping along a periodic track of step
length L > 0 against an opposing external load f ∈ (0, fstall ), with chemical driving ∆µ > 0,
inverse temperature β > 0, chemical stall force fstall := ∆µ/L, substrate-to-load efficiency ratio
η := f L/∆µ ∈ (0, 1), and mechanochemical stepping affinity A(f ) := β(∆µ−f L) = β∆µ(1−η) >
0. Its two internal conformations |0⟩ (pre-power-stroke) and |1⟩ (post-power-stroke) evolve under
the time-independent local-GKSL master equation


γϕ
ρ̇ = L(ρ) = −i H(f ), ρ + Γ+ (f ) D[|0⟩⟨1|](ρ) + Γ− (f ) D[|1⟩⟨0|](ρ) +
D[σz ](ρ),
(2)
2
where D[L](ρ) := LρL† − 12 {L† L, ρ}, coherent Hamiltonian
H(f ) =

δ(f )
σz + Ωσx ,
2

δ(f ) := ε0 − f L ∈ R,

Ω > 0,

(3)

encodes the mechanical Stark energy shift −f L relative to bare conformational bias ε0 , and
the forward (+L) and backward (−L) local-basis stepping rates obey constant-sum (Michaelis–
Menten / fermionic) bath kinetics:
S
,
1 + e−A(f )

S
,
1 + e+A(f )

Γ+ (f )
= eA(f ) .
Γ− (f )
(4)
A(f ) 
Γ+ −Γ−
= tanh 2 ∈ (0, 1), total dephasing parameter
We define the dimensionless bias r(f ) := S
2γϕ
A := 1 + S ≥ 1 (so transverse decay rate is γ⊥ := S2 + γϕ = SA
2 ), dimensionless Stark detuning
2δ(f )
8Ω2
d(f ) := S ∈ R, and dimensionless drive y := S 2 > 0.
Γ+ (f ) =

Γ− (f ) =

Γ+ (f ) + Γ− (f ) = S > 0,

Remark 1 (Local-GKSL Collisional/Driven Realization and Nonzero Dephasing Power). Two
fundamental thermodynamic features of the local-GKSL generator (2)–(4)—well established in
local master-equation thermodynamics [26, 27]—must be kept explicit throughout:
4


1. Non-Gibbsian zero-affinity limit and collisional/driven realization: Because the
local jump operators |0⟩⟨1|, |1⟩⟨0| carry rates Γ+ /Γ− = eA(f ) independent of (δ(f ), Ω), setting A(f ) = 0 relaxes the motor to the maximally mixed state ρss = I/2 rather than the
thermal Gibbs state e−βH(f ) /Z. Moreover, a passive weak-coupling Markovian bath derivation of local jump operators requires both β|δ(f )|, βΩ ≪ 1 and the non-secular condition
Ω, |δ(f )| ≲ S—conditions that fail at large detuning (|d| ≫ 1, as in Fig. 1) and along
y∗ = A + d2 /A whenever |d| ≫ 1 (Ω ∼ |δ| ≫ S). Consequently, the full parameter space
of (2)–(4) must be interpreted strictly as an externally driven or microscopic collisional
local-GKSL protocol [27] (where external work sustains the coherent coupling Ωσx and local
reset collisions), rather than a passive autonomous thermal engine.
2. Exact steady-state dephasing energy exchange: Because [σz , H(f )] = 2iΩσy ̸= 0, the
local dephasing dissipator (γϕ /2)D[σz ] does not conserve H(f ). Using D[σz ](σx ) = −2σx ,
D[σz ](σz ) = 0, and the steady-state coherence relations u = γδ⊥ w and J = 2Ωw from (6)
below, the steady-state energy flux from the dephasing channel evaluates identically to

γϕ
2γϕ
A−1
Tr H(f ) D[σz ]ρss = −2γϕ Ωu = −
δ(f ) J = −
δ(f ) J = −Ėstep ,
2
S + 2γϕ
A
(5)
where Ėstep is the energy flux from the stepping dissipators (Ėϕ + Ėstep = 0 in steady state).
Thus local σz dephasing acts as an infinite-temperature (βϕ = 0) / collisional channel that
withdraws energy when δ(f ) > 0 and injects energy when δ(f ) < 0; including the associated
external/collisional entropy cost would generally overwhelm small jump-reservoir excesses
(such as the 6 × 10−6 peak at d = 7/4, A = 4).

Ėϕ :=

Accordingly, Σ̇jump := JA(f ) denotes strictly the stepping-reservoir entropy production (omitting
external drive work and collisional/dephasing-bath costs), η = f L/∆µ < 1 denotes the substrateto-load mechanochemical ratio below chemical stall, and ΠPS in (7) measures strictly the jumpreservoir Pietzonka–Seifert ratio against the classical unicyclic benchmark Πcl
PS ≤ 1.
Introducing the counting field χ ∈ R for net mechanical displacement X(t) = L(N+ (t) −
N− (t)), the tilted Liouvillian L(χ) in the four-component basis (ρ00 , ρ11 , u := Re ρ01 , w :=
Im ρ01 )T is the exact 4 × 4 matrix
−Γ−
Γ+ eiχ
0
−2Ω
Γ e−iχ −Γ
0
2Ω 

 −
+
L(χ) = 
.
 0
0
−γ⊥
δ 
Ω
−Ω
−δ −γ⊥




(6)

The dominant eigenvalue θ(χ) (θ(0) = 0) gives steady stepping rate J = −iθ′ (0), mechanical
velocity v = LJ, stepping variance rate DJ = −θ′′ (0), trajectory displacement variance rate
Dx := limt→∞ Var(Xt )/t = L2 DJ (= 2DFick ), Fano factor FQ = DJ /J = Dx /(Lv), mechanical
power P = f v = f LJ, and exact jump-reservoir Pietzonka–Seifert ratio
ΠPS :=

3

2P
η
2(f LJ)
fL
2
=
=
.
βf 2 Dx 1 − η
βf 2 (L2 DJ ) ∆µ − f L
A(f ) FQ

(7)

Theorem 1: Exact Velocity, Mechanical ENAQT, and LoadAssisted Acceleration

Theorem 1 (Detuned Motor Velocity, Exact ENAQT Peak, and Negative Differential Mobility).
For the detuned quantum molecular motor (2)–(4):
(a) Exact steady-state velocity:
J(f ) =

S r(f ) A y
,
2 A2 + Ay + d(f )2
5

v(f ) = L J(f ) > 0.

(8)


Figure 1: Load-Assisted Quantum Acceleration, Mechanical ENAQT, and Efficiency
at Maximum Power ηEMP → 1− (Theorems 1–2). (a) Velocity v/(LS) vs. load ratio η =
f L/∆µ at β∆µ = 4, y = 1, κ = 80: classical monotonic braking (∂f v < 0) vs. Stark-resonant
quantum motor (ηres = 0.85, A = 1) exhibiting load-assisted acceleration across η ∈ (0, 0.849)
(dominant resonant rise shaded on [0.55, 0.85]) and ENAQT wing enhancement at A = 3. (b)
Normalized mechanical power P (η)/Pmax (β∆µ = 4, A = 1, y = 1, κ = 100): classical linearlin
response parabola peaking at ηEMP
= 0.50 vs. Stark-resonant quantum motors reaching ηEMP =
−
0.700, 0.850, 0.919 → 1 (with dimensional peak power Pmax ∝ S ∝ ∆µ/κ).
(b) Exact Mechanical ENAQT: Differentiating (8) with respect to A = 1 + 2γϕ /S gives
∂J
S r y (d2 − A2 )
=
.
∂A
2(A2 + Ay + d2 )2

(9)

Whenever |d| > 1 (|δ(f )| > S/2), increasing pure dephasing γϕ strictly accelerates the
motor up to a unique global maximum at A∗ = |d| (i.e. γϕ∗ (f ) = |δ(f )| − S/2), where
2

Sry
Jmax = 2(2|d|+y)
, boosting velocity over zero dephasing by 1+y+d
2|d|+y (which grows linearly as
|d|/2 → ∞).

(c) Load-Assisted Quantum Acceleration (∂f v > 0): Whereas any classical unicyclic
constant-sum motor (vcl ∝ r(f )) obeys ∂f vcl < 0 everywhere on (0, fstall ), the quantum
motor (8) satisfies
1 ∂v
βL
4Ld(f )/S
=−
+ 2
,
(10)
v ∂f
sinh A(f ) A + Ay + d(f )2
which is strictly positive (∂f v > 0, mechanical negative differential mobility) whenever
d(f ) > 0 (f < ε0 /L) and 4d(f ) sinh A(f ) > βS(A2 + Ay + d(f )2 ).
Proof. Expanding the characteristic polynomial P (λ, χ) = det(λI − L(χ)) = λ4 + c3 (χ)λ3 +
c2 (χ)λ2 + c1 (χ)λ + c0 (χ) of (6) at χ = 0 yields c0 (0) = 0, c′0 (0) = −i 2Ω2 γ⊥ ∆ (with ∆ :=
2 + δ 2 ) + 4Ω2 γ . Since θ ′ (0) = −c′ (0)/c (0), we obtain
Γ+ − Γ− = Sr), and c1 (0) = S(γ⊥
1
⊥
0
2Ω2 γ⊥ ∆
′
′
J = −iθ (0) = i c0 (0)/c1 (0) = S(γ 2 +δ2 )+4Ω2 γ ; substituting γ⊥ = SA/2, δ = Sd/2, 8Ω2 = S 2 y,
⊥

⊥

and ∆ = Sr gives (8). Direct differentiation of A/(A2 + Ay + d2 ) yields (9), with exact AM–GM
optimality A2 + d2 − 2A|d| = (A − |d|)2 ≥ 0 (Lean T01–T05, certificate C02). For Part (c),
differentiating ln J(f ) = ln r(f ) − ln(A2 + Ay + d(f )2 ) + const with r′ (f )/r(f ) = −βL/ sinh A(f )
and d′ (f ) = −2L/S yields (10) directly (witnesses in Lean T06, certificate C03).

6


4

Theorem 2: Efficiency at Maximum Power ηEMP → 1−

Theorem 2 (Stark-Resonant Shift of Efficiency at Maximum Power ηEMP → 1− ). Consider
mechanical power P (f ) = f v(f ) = ∆µ
L η v(η∆µ/L) as a function of the substrate-to-load ratio
η ∈ (0, 1) at fixed β, ∆µ > 0.
(a) Classical linear-response benchmark: For any linear-response motor vlin (η) = v0 (1 −
lin
η), Plin (η) ∝ η(1 − η) attains its unique maximum at ηEMP
= 1/2 (Lean T07–T08).
(b) Quantum Stark-resonance shift ηEMP → 1− : Fix any target ratio η0 ∈ (1/2, 1), any
tolerance ε ∈ (0, min(η0 , 1 − η0 )), and any dimensionless (A, y) with A ≥ 1, y > 0. Setting
bare bias ε0 = η0 ∆µ (so d(η) = κ(η0 − η) with sharpness κ := 2∆µ/S > 0), whenever
!

A2 + Ay
1
 −1 ,
κ2 >
1
2
ε
η0 tanh 2 β∆µ(1 − η0 )

(11)

every global maximizer ηEMP ∈ (0, 1) of P (η) lies strictly inside (η0 − ε, η0 + ε) ⊂ (0, 1)—in
particular, limκ→∞ ηEMP (κ) = η0 can be tuned arbitrarily close to 1− while remaining
strictly below chemical stall (η < 1).
Proof. Part (a) follows from 4η(1 − η) = 1 − (1 − 2η)2 ≤ 1 (Lean T07–T08). For Part (b), write
η0 r(η0 )
η r(η)
P (η) = C0 A2 +Ay+κ
2 (η −η)2 with C0 = ∆µ SAy/2 > 0. At resonance η = η0 , P (η0 ) = C0 A2 +Ay .
0
For any η ∈ (0, 1) outside (η0 − ε, η0 + ε), we have |η0 − η| ≥ ε and η r(η) < 1, hence
P (η) <

C0
.
2
A + Ay + κ2 ε2
2

+Ay
Condition (11) rearranges identically to A2 + Ay + κ2 ε2 > A
η0 r(η0 ) , forcing P (η) < P (η0 ) for every
|η − η0 | ≥ ε. Since P is continuous on [0, 1] with P (0) = P (1) = 0, its global maximum on (0, 1)
must lie strictly inside (η0 − ε, η0 + ε) (concrete rational power-dominance witness P (9/10) >
P (1/2) verified in Lean T09–T10, certificate C04). We note two physical caveats: (i) strongly
nonlinear classical Markovian motors with sharp load-gated rates can likewise exceed the linearresponse value 1/2; and (ii) at fixed (∆µ, A, y), sending κ = 2∆µ/S → ∞ decreases S ∝ 1/κ, so
the dimensional peak power Pmax ∝ S scales as O(1/κ) even as the normalized curve P (η)/Pmax
concentrates sharply at η0 .

5

Theorem 3: Detuned Fano Law, Bunching Transition, and Dephasing Silencing

Theorem 3 (Exact Detuned Fano Factor, Bunching Transition, and Silencing at A = 2). For the
detuned GKSL molecular motor (2)–(4) with r ∈ (0, 1), A = 1 + 2γϕ /S ≥ 1, d = 2δ(f )/S ∈ R,
and y = 8Ω2 /S 2 > 0:
(a) Exact detuned Fano master law:
y A2 (A + 2) + (A − 2)d2
Ceff (A, d, y) :=
.
(A2 + Ay + d2 )2


2

r FQ (A, d, y) = 1 − r Ceff (A, d, y),

(12)

(b) Exact Sub-to-Super-Bidirectional-Poisson Bunching Transition (1 ≤ A < 2):
Recall that a classical unicyclic bidirectional Poisson stepper has Fano factor Fcl = 1/r =
coth(A/2), so rFQ = FQ /Fcl measures noise relative to the bidirectional-Poisson baseline
(reducing to the raw Fano factor FQ as r → 1− ; at small affinity A ≪ 1, raw FQ can

7


Figure 2: Exact Bunching Transition and Dephasing-Quieted Motor (Theorem 3).
(a) Affinity-scaled Fano factor rFQ = FQ /Fcl (relative to the classical unicyclic bidirectionalPoisson baseline Fcl = 1/r) vs. Stark detuning |d| (y =√1, r = 0.9): for A < 2, rFQ crosses
1 into super-bidirectional-Poisson bunching at dbun (A) ( 3 at A = 1); for A ≥ 2 (γϕ ≥ S/2),
bunching is universally silenced across all loads. (b) Dual-axis plot at fixed load d = 7/4, y = 1:
increasing dephasing A from 1 to 1.75 simultaneously accelerates the motor (ENAQT peak at
A∗ = |d| = 1.75) while silencing its scaled Fano noise from rFQ > 1 to rFQ < 1.
exceed 1 even when rFQ < 1). Whenever γϕ < S/2 (A ∈ [1, 2)), define the critical bunching
detuning
s
√ 
A+2
dbun (A) := A
dbun (1) = 3 .
(13)
2−A
Independent of drive y > 0, stepping is strictly suppressed relative to the bidirectionalPoisson baseline (rFQ < 1, Ceff > 0) for |d| < dbun (A), matches the baseline (rFQ = 1,
Ceff = 0) at |d| = dbun (A), and exhibits strictly super-bidirectional-Poisson burst bunching
(rFQ > 1, Ceff < 0) for |d| > dbun (A), approaching inf d,y Ceff (A, d, y) = − 2−A
4A (i.e. −1/4
at A = 1) as |d| → ∞ along y = A + d2 /A.
(c) Universal Dephasing Silencing (A ≥ 2 ⇐⇒ γϕ ≥ S/2): Whenever γϕ ≥ S/2,
A − 2 ≥ 0 implies Ceff (A, d, y) > 0 strictly for every load detuning d ∈ R and every drive
y > 0: pure dephasing universally eliminates
√ super-bidirectional-Poisson step bunching
(rFQ > 1). For any off-resonant load |d| > 3, increasing γϕ from 0 to S/2 (A = 1 → 2)
simultaneously increases net velocity (J(2) > J(1), accelerating monotonically past A = 2
for |d|
√ > 2, attaining its ENAQT peak at A∗ = 2 when |d| = 2, and peaking at A∗ = |d| < 2
for 3 < |d| < 2, Theorem 1b) and quiets its scaled noise (rFQ drops from > 1 to < 1).
Proof. Implicitly differentiating P (θ(χ), χ) = det(θ(χ)I − L(χ)) = 0 twice at χ = 0 using θ′′ (0) =
−(c′′0 (0) + 2c′1 (0)θ′ (0) + 2c2 (0)θ′ (0)2 )/c1 (0) gives DJ = −θ′′ (0) and FQ = DJ /J in (12) (verified
symbolically and against 4th-order finite differences of the 4×4 matrix (6) in test_adversarial.py;
2 in Lean T11). Because
numerator factorization A3 + 2A2 + Ad2 − 2d2 = A2 (A + 2) + (A − 2)d

2
2
2
2
2
y > 0 and (A + Ay + d ) > 0, sgn(Ceff ) = sgn A (A + 2) + (A − 2)d . For A ∈ [1, 2), 2 − A > 0,
so this numerator vanishes uniquely at d2 = A2 (A + 2)/(2 − A) = dbun (A)2 (Lean T12–T13, T15,
certificate C05); whenever |d| > dbun (A), AM–GM (A2 + Ay + d2 )2 ≥ 4Ay(A2 + d2 ) minimizes Ceff
A
∗ (A, d) = − 2−A +
over y > 0 at y∗ = A + d2 /A to Ceff
, which approaches − 2−A
4A
4A strictly from
A2 +d2
above as |d| → ∞. For A ≥ 2, A2 (A+2) > 0 and (A−2)d2 ≥ 0, guaranteeing Ceff > 0 for all d ∈ R
2
2
2
(Lean T14,
√ certificate C06), while J(2) > J(1) follows from 2(1+y +d )−(4+2y +d ) = d −2 > 0
for |d| > 3 (Lean T34).

8


6

Theorem 4: Drive Optimality and Dephasing-Widened Pietzonka–
Seifert Breaking

Theorem 4 (Extremal Drive, Universal Velocity Sr/4, and Dephasing-Widened PS Window).
For fixed (A, d) with A ≥ 1 and d ∈ R:
(a) Exact drive extremality and universal velocity: Setting y∗ (A, d) := A + d2 /A > 0,
the motor velocity along this extremal-drive (universal-velocity) branch is identically independent of both dephasing A and load detuning d:


J A, d, y∗ (A, d) =

Sr
.
4

(14)

Whenever A2 (A + 2) + (A − 2)d2 > 0 (including all A ≥ 2 and the entire ΠPS > 1 domain),
Ceff (A, d, y) attains its unique global maximum over y > 0 at y = y∗ (A, d)—whereas when
A < 2 and |d| > dbun (A) (negative numerator), y = y∗ (A, d) attains its unique global
minimum (maximal burst bunching)—with exact value
∗
Ceff
(A, d) := Ceff A, d, y∗ (A, d) =


1
A2 − d2
+
.
4 2A(A2 + d2 )

(15)

(b) Sharp jump-reservoir Pietzonka–Seifert breaking window: For fixed (A, d), there
exist drive y > 0 and affinity A > 0 breaking the classical jump-reservoir Pietzonka–Seifert
∗ (A, d) > 1/3, which is algebraically equivalent to
ceiling (ΠPS > 1) if and only if Ceff
A ∈ [1, 6)

d2 < d2PS (A) :=

and

A2 (6 − A)
.
6+A

(16)

(c) Dephasing-widened breaking (> 4.54× expansion in d2 ): The load-window width
d2PS (A) is strictly increasing on A ∈ [1, Apeak ) and strictly decreasing on (Apeak , 6], attaining
its unique global maximum at
√
√
Apeak = 3 5 − 3 ≈ 3.7082,
d2PS (Apeak ) = 90 5 − 198 ≈ 3.2461,
(17)
which is more than 4.54× wider in d2 (2.13× wider in |d|) than the zero-dephasing window
d2PS (1) = 5/7 ≈ 0.7143.
Proof. Part (a). Substituting y∗ = A + d2 /A = (A2 + d2 )/A into A2 + Ay∗ + d2 = 2(A2 + d2 )
yields (14) immediately (Lean T35, certificate C08). Moreover, (A2 + Ay + d2 )2 − 4Ay(A2 + d2 ) =
(A2 + d2 − Ay)2 ≥ 0 (Lean T16) uniquely maximizes y/(A2 + Ay + d2 )2 at y = y∗ with value
1
. Using the identity A2 (A + 2) + (A − 2)d2 = A(A2 + d2 ) + 2(A2 − d2 ) (Lean T17,
4A(A2 +d2 )
certificate C07) gives (15).
artanh(r)
A
Part (b). By (7) and (12), Π−1
(1 − Ceff r2 ). Near A → 0+ (r → 0+ ),
PS = 2 FQ =
r
−1
1
2
4
∗
ΠPS = 1 + ( 3 − Ceff )r + O(r ), so Ceff (A, d) > 1/3 guarantees ΠPS > 1 for all sufficiently small
∗ (A, d) ≤ 1/3, then for every y > 0 we have C (A, d, y) ≤ 1/3 (when
A > 0. Conversely, if Ceff
eff
∗ (A, d) ≤ 1/3; when the numerator is
the numerator of Ceff is nonnegative, Ceff (A, d, y) ≤ Ceff
negative, Ceff (A, d, y) < 0 < 1/3 automatically), so for every r ∈ (0, 1),
artanh(r)
Π−1
PS ≥
r

r2
1−
3

!

=1+

∞
X
4(k − 1)

3(4k 2 − 1)
k=2

r2k > 1

(18)

∗ (A, d) >
(Lean T23), forbidding ΠPS ≥ 1. Clearing the positive denominator 12A(A2 + d2 ) in Ceff
1/3 yields (Lean T18)

3 A(A2 + d2 ) + 2(A2 − d2 ) − 4A(A2 + d2 ) = A2 (6 − A) − d2 (6 + A) > 0,


9


Figure 3: Dephasing-Widened Pietzonka–Seifert Phase Diagram and Universal Load
No-Go (Theorems 4–5). (a) Exact phase diagram in (A, |d|):qthe Pietzonka–Seifert breaking
√
√
domain (blue) widens 4.54× in d2 to its gold-star peak (3 5 − 3, 90 5 − 198), bounded strictly
below the universal load No-Go |d| ≥ 2 (gray) and A = 6; green horizontal track shows the
re-entrant witness |d| = 7/4. (b) ΠPS (A) vs. affinity A: resonant motor (d = 0, A = 1) peaks at
∗ = 2/5) crosses to Π
ΠPS = 1.605 > 1, re-entrant d = 1, A = 2 (Ceff
PS = 1.012 > 1 on A ∈ (0, 1.83)
(inset zoom, whereas zero-dephasing d = 1, A = 1 stays below 1), and the 4-stage witness d = 7/4
stays below 1 at A = 1, 6 while exceeding 1 on A ∈ (0, 0.260) (peak 1.000006) at A = 4.
which holds for some d ∈ R iff A < 6 and d2 < A2 (6 − A)/(6 + A).
2 (6−A)
Part (c). Differentiating d2PS (A) = A 6+A
gives numerator (12A − 3A2 )(6 + A) − A2 (6 − A) =
√
−2A(A2 + 6A − 36) (Lean T21), whose unique positive root is Apeak = 3√ 5 − 3 ∈ (3.70, 3.71)
√
√
5)2
√
=
90
5 − 198 ∈
(Lean T22). Direct algebraic rationalization yields d2PS (3 5 − 3) = 18(3−
5+1
(3.24, 3.25), exceeding 4.54 × (5/7) (Lean T19–T20, T27–T28, certificate C09).

7

Theorem 5: Universal Load and Dephasing No-Go Ceilings

Theorem 5 (Universal Dephasing (A ≥ 6) and Load (|d| ≥ 2) Pietzonka–Seifert No-Go). In the
detuned two-conformation GKSL molecular motor (2)–(4):
(a) Universal dephasing ceiling: Whenever A ≥ 6 (γϕ ≥ 25 S), ΠPS < 1 holds strictly for
every load detuning d ∈ R, every drive Ω > 0, and every affinity A > 0.
q √
(b) Universal load ceiling (Sum-of-Squares No-Go): For every load with |d| ≥ 90 5 − 198 ≈
1.8017—and in particular for every |d| ≥ 2 (|δ(f )| ≥ S) via an elementary sum-of-squares
certificate—ΠPS < 1 holds strictly for every dephasing γϕ ≥ 0, every drive Ω > 0, and
every affinity A > 0.

Proof. Part (a) follows immediately from A2 (6 − A) ≤ 0 ≤ d2 (6 + A) for A ≥ 6 (Lean T24,
∗ (A, d) ≤ 1/3 (with equality C ∗ (6, 0) = 1/3 only at the boundary
certificate C11), which gives Ceff
eff
point A = 6, d = 0, where limA→0+ ΠPS = 1 while the strictly positive O(r4 ) series terms in (18)
still
4(c) gives d2PS (A) ≤
√ enforce strict ΠPS < 1 for every A > 0). For Part (b), Theorem
90 5 − 198 < 4 for all A ≥ 1. Moreover, the clean threshold |d| ≥ 2 (d2 ≥ 4) admits a one-line
global sum-of-squares proof valid for all A ≥ 0 (Lean T25–T26, T29, certificate C10):
4(6 + A) − A2 (6 − A) = A3 − 6A2 + 4A + 24 ≡ A(A − 4)2 + 2(A − 3)2 + 6 > 0.

10

(19)


∗ (A, d) < 1/3
Hence for any d2 ≥ 4 and any A ≥ 1, d2 (6 + A) ≥ 4(6 + A) > A2 (6 − A), forcing Ceff
and therefore ΠPS < 1 strictly for every Ω > 0 and A > 0 by (18).

8

Theorem 6: Dephasing-Induced Re-Entrant Four-Stage Transition

Theorem 6 (Re-Entrant Four-Stage Transition Induced by Pure Dephasing). Fix any offresonant Stark load detuning in the intermediate band
|d| ∈

q

5
7,

q


√
90 5 − 198 ≈ (0.8452, 1.8017).

(20)

Then as pure dephasing A = 1 + 2γϕ /S increases from 1 to ∞, the motor evaluated along the
extremal-drive branch y∗ = A + d2 /A undergoes a re-entrant transition: ΠPS < 1 holds globally at
A = 1 (zero dephasing), ΠPS > 1 breaks the classical jump-reservoir Pietzonka–Seifert ceiling (for
sufficiently small A > 0) on an open intermediate interval A ∈ (A− (d), A+ (d)) ⊂ (1, 6) (the two
roots of A3 − 6A2 + d2 A + 6d2 q
= 0 in (1, 6)), and ΠPS < 1 is restored globally for all A ≥ A+ (d).
√
√
Moreover, when |d| ∈ ( 3, 90 5 − 198) ≈ (1.7321, 1.8017), the motor along y∗ = A + d2 /A
traverses all four distinct statistical regimes as dephasing increases—certified explicitly at the
exact rational witness d = 7/4 (d2 = 49/16 = 3.0625):
∗ (1, 7/4) = − 1 < 0 ( super-bidirectional-Poisson bunching
1. Stage 1 (A = 1, γϕ = 0): Ceff
260
rFQ > 1, where y∗ maximizes bunching, ΠPS < 1);
∗ (2, 7/4) = 32 ∈ (0, 1 ) ( silenced rF < 1, Π
2. Stage 2 (A = 2, γϕ = S/2): Ceff
Q
PS < 1);
113
3
∗ (4, 7/4) = 817 > 1 ( breaks jump-reservoir Pietzonka–
3. Stage 3 (A = 4, γϕ = 23 S): Ceff
2440
3
Seifert: ΠPS > 1 on A ∈ (0, 0.260), with larger re-entrant excess e.g. ΠPS = 1.012 at
d = 1, A = 2, Fig. 3b);
∗ (6, 7/4) = 1201 < 1 ( restored Π
4. Stage 4 (A = 6, γϕ = 52 S): Ceff
PS < 1 for all A > 0).
3750
3
√
Proof. For any |d| satisfying (20), d2PS (1) = 5/7 < d2 < 90 5 − 198 = d2PS (Apeak ) and d2PS (6) =
0 < d2 . Because d2PS (A) is continuous, strictly increasing on [1, Apeak ], and strictly decreasing on
[Apeak , 6] (Theorem 4c), the Intermediate Value Theorem yields unique crossings 1 < A− (d) <
∗ > 1/3 precisely
Apeak < A+ (d) < 6 solving d2PS (A) = d2 ⇐⇒ A3 −6A2 +d2 A+6d2 = 0, giving Ceff
on (A− (d), A+ (d)). Direct rational substitution of d = 7/4 into (15) evaluates to −1/260 < 0
(A = 1), 32/113 ∈ (0, 1/3) (A = 2), 817/2440 > 1/3 (3 · 817 = 2451 > 2440 at A = 4), and
1201/3750 < 1/3 (3 · 1201 = 3603 < 3750 at A = 6), verified constructively in Lean T30–T33, T36
and certificates C12–C15 (with certified exact-Q ΠPS > 1 at r = 1/10 in C14 and full 4 × 4 GKSL
verification at A = 0.20 in test_adversarial.py).

9

Triple-Layer Formal and Adversarial Verification

All six theorems are supported by three independent, fully reproducible verification layers bundled
in this AIRR deposit:
1. Constructive Zero-Import Lean 4.36.0 Formalization (lean/QuantumMolecularMotors.lean):
36 theorems (T01–T36) formalizing exact ENAQT AM–GM optimality, classical EMP 1/2
and quantum η = 9/10 witnesses, detuned Fano numerator factorization, universal silencing
at A ≥ 2, drive optimality and universal velocity J(y∗ ) =
√ Sr/4, Pietzonka–Seifert window
2
2
equivalence d < A (6 − A)/(6 + A), peak bracketing 90 5 − 198 ∈ (3.24, 3.25) (> 4.54×),
sum-of-squares load No-Go A(A−4)2 +2(A−3)2 +6 > 0, and the four-stage re-entrant chain
11


∗ (A, |d|)
Figure 4: Dephasing-Induced Re-Entrant Four-Stage Transition and Global Ceff
∗
Map (Theorem 6). (a) Exact curve Ceff (A, 7/4) vs. A = 1 + 2γϕ /S with all four certified
rational stages marked: super-Poissonian (−1/260 < 0), silenced (32/113), Pietzonka–Seifert
breaking (817/2440 > 1/3, green shaded dome), and classical restoration (1201/3750 < 1/3). (b)
∗ (A, |d|) along the universal-velocity branch J(y ) = Sr/4, overlaid with exact
Global map of Ceff
∗
zero-bunching (0) and Pietzonka–Seifert (1/3) contours.

at d = 7/4 (analytic derivatives and infinite series convergence are proved in Sections 3–8).
Compiles under lean -DwarningAsError=true with 0 sorry, 0 Classical.choice, and
BAD_AXIOMS=[].
2. AST-Audited Pure-Stdlib Exact-Q Verifier (verify_zero_float.py): Uses exclusively Python int and fractions.Fraction, self-audits its AST (counts=[0,0,0,0,0]),
and emits 16 SHA-256 certificates (C01–C16) including certified rational artanh bounds for
ΠPS > 1 at d = 7/4, A = 4 (C14) and ΠPS > 20/13 at resonance (C16), with manifest hash
8f15e22cf644075f....
3. Adversarial Full-GKSL Test Suite (tests/test_adversarial.py): 75 parametrized
pytest checks verifying full 4 × 4 tilted superoperator L(χ) SCGF derivatives, CPTP
trace/positivity preservation under eLt , ENAQT peaks, load-assisted acceleration and EMP
→ 1− , exact bunching threshold dbun (A) and silencing at A ≥ 2, universal velocity Sr/4, a
20-point phase-diagram grid across (d, A, A), universal load/dephasing No-Go bounds, and
the 4-stage re-entrant transition at d = 7/4. All 75/75 tests pass.

10

Discussion, Physical Scope, and Open Problems

Our six theorems establish that introducing a mechanical Stark load detuning δ(f ) = ε0 − f L
turns environmental dephasing from a pure adversary into an active thermodynamic control knob:
below γϕ = S/2 it silences load-induced
super-Poissonian step bunching while boosting velocity
√
via ENAQT, and up to Apeak = 3 5 − 3 (γϕ ≈ 1.354 S) it expands the load domain of Pietzonka–
Seifert violation more than 4.54× in d2 , unlocking a four-stage re-entrant transition at fixed
off-resonant loads before classical transport is universally restored above γϕ = 52 S or |δ(f )| ≥ S.
Four Concrete Open Problems.
1. Multi-conformation (N ≥ 3) chiral Stark motors: Combining mechanical Stark detuning δj (f ) with an N = 3 Aharonov–Bohm ring phase Φ (cf. [14]), can chiral interference
push the universal load ceiling past |d| = 2 or trigger load-induced current reversal (v(f ) < 0
below fstall )?
12


2. General load-dependent total rate S(f ): How do the ENAQT peak A∗ = |d| and the
re-entrant window (16) deform under Arrhenius–Bell kinetics Γ+ (f ) = k0 eθA(f ) , Γ− (f ) =
k0 e−(1−θ)A(f ) where S(f ) = Γ+ (f ) + Γ− (f ) varies with load f ?
3. Autonomous thermal-gradient quantum motors: Replacing external coherent coupling Ωσx with an autonomous multi-bath quantum absorption refrigerator / thermal
ratchet architecture, what is the tightest analog of the load-window law d2PS (A) = A2 (6 −
A)/(6 + A) when total entropy production includes all baths?
4. Collective coupled quantum motors: When M detuned quantum motors pull a shared
cargo load f along a common track, does load sharing sharpen or suppress the re-entrant
dephasing-induced Pietzonka–Seifert breaking?

A

Verification Inventories: 36 Lean 4.36.0 Theorems and 16
Exact-Q Certificates

A.1

Inventory of All 36 Constructive Lean 4.36.0 Theorems (BAD_AXIOMS=[])
ID

Formalized Statement in lean/QuantumMolecularMotors.lean

T01–T06

Exact mechanical ENAQT AM–GM optimality (A∗ = |d|), > 2.45×
boost witness, and load-assisted acceleration sign witness.
Classical linear-response EMP = 1/2 proof, quantum Stark η = 9/10
power dominance witness, and Second-Law η < 1 bound.
Detuned Fano numerator factorization, d2 = 3 bunching switch,
∗
universal silencing at A ≥ 2, drive AM–GM, and Ceff
(A, d) identity.
2
2
Exact PS window d < A (6 − A)/(6 + A), 5/7 zero-dephasing
window, > 4× widening, derivative −2A(A2 + 6A − 36), Apeak
bracketing, Positive series coeff, and A ≥ 6 restoration.
Universal load No-Go SOS
A3√− 6A2 + 4A + 24 = A(A − 4)2 + 2(A − 3)2 + 6 > 0, peak bracketing
90 5 − 198 ∈ (3.24, 3.25) (> 4.54×), and |d| ≥ 2 No-Go.
Four-stage re-entrant chain at d = 7/4 (−1/260, 32/113,
817/2440 > 1/3, restoration at A = 6), simultaneous
ENAQT+silencing, and universal velocity J(y∗ ) = Sr/4.

T07–T10
T11–T17
T18–T24

T25–T29

T30–T36

A.2

Inventory of All 16 Exact-Q SHA-256 Certificates (verify_zero_float.py)
ID

Verified Exact-Q Claim

SHA-256 Prefix

C01
C02

Self-AST zero-float purity audit (counts=[0,0,0,0,0])
Mechanical ENAQT velocity peak at A∗ = |d|
(27/11 > 2.45×)
Load-assisted acceleration (> 25× speedup at Stark
resonance)
EMP power dominance (> 46× higher power at η = 9/10
vs. 1/2)
Zero-dephasing bunching transition at d2 = 3 toward
Ceff = −1/4
Universal dephasing silencing at A ≥ 2 across all loads
A2 −d2
∗
Exact optimality identity Ceff
(A, d) = 14 + 2A(A
2 +d2 )
Universal velocity J(A, d, y∗ ) = Sr/4 independent of A, d
Dephasing-widened PS window d2PS (A) (> 4.54× growth)

91078ce98b5da68a
70780f34007d1377

C03
C04
C05
C06
C07
C08
C09

13

36dece6fdbacb2cc
9a3275bfc9fd1035
2c13f95dae03fd00
9f02a12030441d01
b1a91903def72d06
616131e76fbc6c60
385b055ee0298946


ID

Verified Exact-Q Claim

SHA-256 Prefix

C10

Universal load No-Go |d| ≥ 2 via SOS
A(A − 4)2 + 2(A − 3)2 + 6 > 0
Universal PS restoration (ΠPS < 1) for all A ≥ 6, d, r
Re-entrant Stage 1 (d = 7/4, A = 1): super-Poissonian
−1/260 < 0
Re-entrant Stage 2 (d = 7/4, A = 2): silenced
32/113 ∈ (0, 1/3)
Re-entrant Stage 3 (d = 7/4, A = 4): breaks PS
(817/2440 > 1/3, ΠPS > 1)
Re-entrant Stage 4 (d = 7/4, A = 6): restored
(1201/3750 < 1/3)
Strong PS violation ΠPS > 20/13 at Stark resonance
(d = 0, A = 1)

3b790eb5d90390fe

C11
C12
C13
C14
C15
C16

3bc278939d43180f
832a0bd009836d46
366098b064d8815b
0b062991c3f8cef1
680f9993cf66157c
78f242a3813f109d

Manifest SHA-256: 8f15e22cf644075f56e0123cd69c0f0cae553964e727af846cc461d67b6a0647.

References
[1] Frank Jülicher, Armand Ajdari, and Jacques Prost. Modeling molecular motors. Reviews of
Modern Physics, 69(4):1269–1282, 1997.
[2] Peter Reimann. Brownian motors: noisy transport far from equilibrium. Physics Reports,
361(2–4):57–265, 2002.
[3] Hongyun Wang and George Oster. The Stokes efficiency for molecular motors and its applications. Europhysics Letters, 57(1):134–140, 2002.
[4] Wonseok Hwang and Changbong Hyeon. Energetic costs, precision, and transport efficiency
of molecular motors. Journal of Physical Chemistry Letters, 9(3):513–520, 2018.
[5] Tim Schmiedl and Udo Seifert. Efficiency of molecular motors at maximum power. Europhysics Letters, 83(3):30005, 2008.
[6] Udo Seifert. Efficiency of autonomous soft nanomachines at maximum power. Physical
Review Letters, 106(2):020601, 2011.
[7] Andre C. Barato and Udo Seifert. Thermodynamic uncertainty relation for biomolecular
processes. Physical Review Letters, 114(15):158101, 2015.
[8] Patrick Pietzonka and Udo Seifert. Universal trade-off between power, efficiency, and constancy in steady-state heat engines. Physical Review Letters, 120(19):190602, 2018.
[9] Lluis
Eriksson.
Non-commutative
evolutionary
dynamics.
AIRR
preprint
ARR-2026-31HZQD7CW79MQ8ES,
https://airr.science/papers/
ARR-2026-31HZQD7CW79MQ8ES/, 2026.
[10] Lluis Eriksson.
Non-commutative quantum
preprint
ARR-2026-5XW1JR6MZP9X98SA,
ARR-2026-5XW1JR6MZP9X98SA/, 2026.

kinetic proofreading.
AIRR
https://airr.science/papers/

[11] Lluis Eriksson.
Quantum chemical reaction network theory.
AIRR
preprint
ARR-2026-0F7TWRXXRA9NNBTB,
https://airr.science/papers/
ARR-2026-0F7TWRXXRA9NNBTB/, 2026.
14


[12] Lluis Eriksson.
Non-commutative quantum allostery and ultrasensitive biosensing.
AIRR preprint ARR-2026-03G9K9YB7G9F1APW, https://airr.science/papers/
ARR-2026-03G9K9YB7G9F1APW/, 2026.
[13] Lluis Eriksson. Non-commutative quantum morphogenesis: Equal-diffusion Lindblad–
Turing instability, exact reactivity–dispersion equivalence, and Bloch-ball pattern formation. AIRR preprint ARR-2026-4ZTB1WN1HX9JST5G, https://airr.science/papers/
ARR-2026-4ZTB1WN1HX9JST5G/, 2026.
[14] Lluis Eriksson. Non-commutative quantum biological clocks: Breaking the Barato–Seifert
and Aldous–Shepp ceilings, exact quantum TUR violation, and coherent circadian temperature compensation. AIRR preprint ARR-2026-4AVJK8AD7995J9QP, https://airr.science/
papers/ARR-2026-4AVJK8AD7995J9QP/, 2026.
[15] Vittorio Gorini, Andrzej Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[16] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
[17] Tobias Brandes. Coherent and collective quantum optical effects in mesoscopic systems.
Physics Reports, 408(5–6):315–474, 2005.
[18] G. Kießlich, E. Schöll, T. Brandes, F. Hohls, and R. J. Haug. Noise enhancement due to
quantum coherence in coupled quantum dots. Physical Review Letters, 99(20):206602, 2007.
[19] Krzysztof Ptaszyński. Coherence-enhanced constancy of a quantum thermoelectric generator.
Physical Review B, 98(8):085425, 2018.
[20] Bijay Kumar Agarwalla and Dvira Segal. Assessing the validity of the thermodynamic
uncertainty relation in quantum systems. Physical Review B, 98(15):155438, 2018.
[21] Junjie Liu and Dvira Segal. Thermodynamic uncertainty relation in quantum thermoelectric
junctions. Physical Review E, 99(6):062141, 2019.
[22] Giacomo Guarnieri, Gabriel T. Landi, Stephen R. Clark, and John Goold. Thermodynamics
of precision in quantum nonequilibrium steady states. Physical Review Research, 1(3):033021,
2019.
[23] Alex Arash Sand Kalaee, Andreas Wacker, and Patrick P. Potts. Violating the thermodynamic uncertainty relation in the three-level maser. Physical Review E, 104(1):L012103,
2021.
[24] Martin B. Plenio and Susana F. Huelga. Dephasing-assisted transport: quantum networks
and biomolecules. New Journal of Physics, 10(11):113019, 2008.
[25] Patrick Rebentrost, Masoud Mohseni, Ivan Kassal, Seth Lloyd, and Alán Aspuru-Guzik.
Environment-assisted quantum transport. New Journal of Physics, 11(3):033003, 2009.
[26] Amikam Levy and Ronnie Kosloff. The local approach to quantum transport may violate
the second law of thermodynamics. Europhysics Letters, 107(2):20004, 2014.
[27] Gabriele De Chiara, Gabriel Landi, Adam Hewgill, Brendan Reid, Alessandro Ferraro, Augusto J. Roncaglia, and Mauro Antezza. Reconciliation of quantum local master equations
with thermodynamics. New Journal of Physics, 20(11):113024, 2018.

15
