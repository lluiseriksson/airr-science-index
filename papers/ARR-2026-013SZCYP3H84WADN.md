# Non-Commutative Quantum Cellular Chemotaxis: Saturation-Invariant Quantum Sensing, Irreducible Classical-Reset Breaking, and Dephasing-Induced Metrological Advantage

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-013SZCYP3H84WADN/](https://airr.science/papers/ARR-2026-013SZCYP3H84WADN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-013SZCYP3H84WADN/ARR-2026-013SZCYP3H84WADN-v1.pdf](https://airr.science/papers/ARR-2026-013SZCYP3H84WADN/ARR-2026-013SZCYP3H84WADN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-013SZCYP3H84WADN` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** airr-non-commutative-quantum-biology
- **Keywords:** non-commutative quantum biology, quantum chemotaxis, quantum Fisher information, Berg-Purcell limit, Gammelmark-Molmer metrology, saturation-invariant sensing, open quantum systems, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.00/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026013szcyp3h84wadn.v1](https://n2t.net/ark:/77985/a1arr2026013szcyp3h84wadn.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Cellular Chemotaxis: Saturation-Invariant Quantum Sensing, Irreducible Classical-Reset Breaking, and Dephasing-Induced Metrological Advantage. AIRR.SCIENCE, ARR-2026-013SZCYP3H84WADN (v1). https://airr.science/papers/ARR-2026-013SZCYP3H84WADN/

```bibtex
@article{arr_2026_013szcyp3h84wadn,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Cellular Chemotaxis: Saturation-Invariant Quantum Sensing, Irreducible Classical-Reset Breaking, and Dephasing-Induced Metrological Advantage}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-013SZCYP3H84WADN (v1)},
  url     = {https://airr.science/papers/ARR-2026-013SZCYP3H84WADN/},
}
```

## Abstract

Classical cellular chemoreception suffers catastrophic sensitivity collapse in ligand-saturated or depleted regimes (|r| = |2p - 1| -> 1). Solving the exact asymptotic continuous-monitoring Quantum Fisher Information (QFI) rate of the joint system-plus-environment purification (Gammelmark-Molmer two-sided superoperator, hbar = 1) for a driven/collisional local-GKSL two-conformation quantum chemoreceptor with Stark shift delta(g) = delta0 + chi*g, coherent tunneling Omega*sigma_x, binding/unbinding turnover S = k_+ + k_-, and monitored local dispersive dephasing L_phi = sqrt(gamma_phi/2)*sigma_z (A = 1 + 2*gamma_phi/S, d = 2*delta0/S, y = 8*Omega^2/S^2), we prove six exact theorems for Q = (S/(2*chi^2))*dot(F_Q) (explicitly delimiting monitored dispersive dephasing vs unmonitored noise, and fixed-S vs mass-action S(c) scaling): (1) exact QFI master law and Anti-ENAQT transport-sensing duality (dQ/dA|_{r=0} proportional to A^2 - d^2 for y > 0, global min at A = |d|); (2) exact 1/5 resonant coherence threshold r^2 > A/(3A+2), universal Saturation-Invariant Manifold y_inv = (A^2+d^2)^2/(2*(A^2-d^2)) locking normalized Q independent of r (Q = 2/3 at A=1, d=0, y=1/2; constant physical QFI at fixed S or depleted c << K_d; O(1/c) vs O(1/c^2) at c >> K_d), and Saturation-Assisted Sensing rising above |r| = sqrt(3)/2; (3) tight ceilings for commuting two-state receptors with additive symmetric mixing (2/(3*sqrt(3))) and additive asymmetric one-way resets K_pm >= k_pm (C_asym(r), 16/27 at saturation), strictly surpassed on (r_asym, 1] (r_asym ~ 0.76442, proved via strict convexity Phi''(r) > 0) up to (70 + 26*sqrt(13))/243 (+13.71% over 16/27, +75.07% over 2/(3*sqrt(3)), witness 345/512); (4) universal saturation collapse w(w + c_sat)/(1+w)^3 with c_sat = 2 + 2*(A^2-d^2)/(A*(A^2+d^2)), exact symmetric boundary A > |d|, and exact erasure cubics c_asym ~ 3.4435 and A_asym ~ 1.3855; (5) monitored-dephasing-induced breaking of 2/(3*sqrt(3)) for |d| > 1 peaking at A_opt = |d|*sqrt(2+sqrt(5)) (witness d=2, A=4: 732/1715); and (6) unified Sum-of-Squares No-Go ceilings forbidding breaking 16/27 for A >= 2 or |d| >= 1 (even for full purified QFI). Verified via 36 constructive Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-pure exact-Q SHA-256 certificates, and 77 full-4x4 Gammelmark-Molmer pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-013SZCYP3H84WADN v1 [airr-non-commutativ...] 13 Dec 2026

Non-Commutative Quantum Cellular Chemotaxis:
Saturation-Invariant Quantum Sensing, Irreducible
Classical-Reset Breaking, and Dephasing-Induced
Metrological Advantage
Lluis Eriksson
Independent Research, Non-Commutative Quantum Biology Program (airr.science)

December 7, 2026
Abstract
Classical cellular chemoreception obeys the Berg–Purcell–Bialek–Setayeshgar–Endres–Wingreen
precision limits, under which a two-state stochastic receptor suffers catastrophic sensitivity collapse in the ligand-saturated (c ≫ Kd ) or depleted (c ≪ Kd ) regimes (|r| = |2p−1| → 1). Here
we solve the exact asymptotic continuous-monitoring Quantum Fisher Information (QFI) rate
ḞQ of the joint system-plus-environment purification |Ψg,T ⟩ (Gammelmark–Mølmer two-sided
tilted superoperator, ℏ = 1) for a driven/collisional local-GKSL two-conformation quantum
chemoreceptor whose conformational splitting experiences a ligand- or gradient-induced Stark
shift δ(g) = δ0 + χg, paired with non-commuting coherent tunneling Ωσx , binding/unbinding
rates k+ +k− = S (saturation
p bias r = (k+ −k− )/S ∈ [−1, 1]), and a monitored local dispersive
dephasing channel Lϕ = γϕ /2 σz (A := 1 + 2γϕ /S ≥ 1, d := 2δ0 /S, y := 8Ω2 /S 2 ). Writing
S
Q := 2χ
2 ḞQ , we prove six exact theorems (explicitly delimiting the monitored-dephasing
purification vs. unmonitored-noise upper bound, and fixed-S vs. concentration-dependent
S(c) = kon c + koff scaling):
1. Exact Master Law and Anti-ENAQT Transport–Sensing Duality (Theorem 1):

2
2 2
2
2 
2
+d2
2 (A +d ) −2y(A −d )
Q(r, A, d, y) = A2A+Ay+d
. For any y > 0 (Ω > 0) at balanced
2 1 − r
(A2 +Ay+d2 )2
2

2

−d )
occupancy (r = 0), ∂A Q = (Ay(A
2 +Ay+d2 )2 has the exact opposite sign to environmentassisted quantum transport (ENAQT): monitored dispersive dephasing monotonically
enhances purified QFI for |d| ≤ 1 (Zeno protection) and attains a unique global minimum at A = |d| for |d| > 1.
2. Exact 1/5 Threshold, Saturation-Invariant Manifold, and Saturation-Assisted
Sensing (Theorem 2): At resonance (d = 0), coherent tunneling beats the no-reset
commuting limit Qcl = 1 − r2 if and only if r2 > A/(3A + 2) (1/5 at A = 1, rising
to 1/3 as A → ∞). For every (A, d) with A > |d|, the Saturation-Invariant Manifold
(A2 +d2 )2
2
2
yinv (A, d) := 2(A
2 −d2 ) cancels all r -dependence in normalized Q identically (Q ≡ A+2

at d = 0; Q ≡ 2/3 at A = 1, d = 0, y = 1/2, preserving constant physical ḞQ at fixed
S or under ligand depletion c ≪ Kd , and improving saturated mass-action scaling from
O(1/c2 ) to O(1/c)).
By the Envelope Theorem, Qmax (r, 1, 0) attains its√
global minimum
√
2/3 at |r| = 3/2 and then strictly increases with saturation on |r| ∈ ( 3/2, 1].
3. Universal Classical-Reset Ceilings and Irreducible Quantum Shattering (Theorem 3): Any two-state commuting (Ω = 0) telegraph receptor with additive non2
≈ 0.3849 at saturanegative symmetric mixing (K± = k± + γx ) obeys Q ≤ 3√
3
tion, and even arbitrary additive one-way asymmetric resets (K+ = k+ + g↑ ≥ k+ ,
32
K− = k− + g↓ ≥ k− ) obey the tight ceiling Q ≤ Casym (r) (1 − r2 for |r| ≤ 1/3, 27(1+|r|)
for |r| ≥ 1/3; Casym (1) = 16
both for
27 ≈ 0.5926). Coherent sensing strictly surpasses
√
70+26 13
every |r| ∈ (rasym , 1] (rasym ≈ 0.76442), peaking at Qmax (1, 1, 0) =
≈ 0.673845
243
2
(+13.71% above 16/27, +75.07% above 3√
,
certified
rationally
at
y
=
3/5
by
345/512 >
3
16/27).

1


4. Universal Saturation Scaling and Exact Erasure Cubics (Theorem 4): At
saturation (|r| = 1), under w := Ay/(A2 + d2 ) all (A, d, y) collapse identically to Q =
w(w+csat )
2(A2 −d2 )
2
√
occurs iff A > |d|, while
with csat (A, d) := 2 + A(A
2 +d2 ) ∈ (0, 4]. Beating
(1+w)3
3 3
16
beating 27 occurs iff csat > casym ≈ 3.4435 (unique real root > 2 of 64c3 − 325c2 + 416c −
192 = 0), erased at resonance at the real root Aasym ≈ 1.3855 of 37A3 + 58A2 − 59A −
128 = 0 and at A = 1 at dasym ≈ 0.40200.
5. Monitored-Dephasing-Induced Classical-Ceiling Breaking (Theorem 5): For
any detuned receptor with |d| > 1 under full joint bath purification (including monitored
2
(csat (1, d) < 2), whereas increasing monitored
Lϕ ), zero dephasing falls strictly below 3√
3
dispersive
dephasing
drives
c
across
2
at A = |d| to a global peak at Aopt (d) =
sat
p
√
2
|d| 2 + 5—certified rationally at d = 2, A = 4, y = 15/4 (Q = 732/1715 > 3√
).
3
6. Unified Sum-of-Squares No-Go Ceilings (Theorem 6): Both A ≥ 2 (γϕ ≥ S/2,
all d) and |d| ≥ 1 (|δ0 | ≥ S/2, all A ≥ 1) force csat ≤ 3, which strictly forbids breaking
16
27 (even for the full purified QFI, and a fortiori for unmonitored dephasing) via two
explicit integer Sum-of-Squares identities.
All algebraic identities, SOS certificates, and rational witnesses are verified via 36 constructive
zero-import Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-pure exact-Q SHA-256 certificates, and 77 full-4 × 4 Gammelmark–Mølmer pytest checks. Physical scope is explicitly
delimited to driven/collisional engineered quantum biosensors rather than room-temperature
wet bacterial receptors.

Contents
1 Introduction and Scientific Positioning

2

2 Model Formulation, Two-Sided Superoperator, and Local-GKSL Accounting

4

3 Theorem 1: Exact QFI Master Law and Anti-ENAQT Transport–Sensing Duality
5
4 Theorem 2: Exact 1/5 Threshold, Saturation-Invariant Manifold, and SaturationAssisted Sensing
7
5 Theorem 3: Universal Classical-Reset Ceilings and Irreducible Quantum Shattering
8
6 Theorem 4: Universal Saturation Scaling and Exact Erasure Cubics

9

7 Theorem 5: Monitored-Dephasing-Induced Classical-Ceiling Breaking

10

8 Theorem 6: Unified Sum-of-Squares No-Go Ceilings

11

9 Triple-Layer Formal and Adversarial Verification

12

10 Discussion and Concrete Open Problems

13

A Verification Inventories: 36 Lean 4.36.0 Theorems and 16 Exact-Q Certificates 14

1

Introduction and Scientific Positioning

Living cells sense chemical concentrations c and spatial gradients g = ∇c with remarkable accuracy, yet classical chemoreception is constrained by fundamental stochastic limits established
by Berg and Purcell [1], Bialek and Setayeshgar [2], Endres and Wingreen [3], and Mora and
Wingreen [4]. For a classical two-state receptor switching between unbound |0⟩ and bound
2


|1⟩ conformations with binding rate k+ = kon c and unbinding rate k− = koff (total turnover
S = k+ + k− , steady occupancy p = k+ /S, saturation bias r := (k+ − k− )/S = 2p − 1 ∈ [−1, 1]),
sensitivity collapses whenever the receptor enters the saturated (c ≫ Kd , r → +1) or depleted
(c ≪ Kd , r → −1) regime: both the equilibrium Fisher information c2 Fcleq = p(1 − p) = 14 (1 − r2 )
cl = 2χ2 (1 − r 2 ) vanish as 1 − r 2 → 0.
and the phase-sensing Fisher rate ḞQ
S
Within our ongoing program of Non-Commutative Quantum Biology—extending our exact
analyses of non-commutative evolutionary dynamics [5], quantum kinetic proofreading [6], quantum chemical reaction network theory [7], quantum allostery [8], quantum morphogenesis [9],
quantum biological clocks [10], and quantum molecular motors [11]—we ask a sharp foundational question: when does non-commuting coherent conformational tunneling Ωσx yield an irreducible quantum metrological advantage in continuous-monitoring chemoreception that no classical Markovian receptor—even one augmented with arbitrary incoherent mixing or one-way resetting transitions—can match?
Honest falsification of pure dissipative rate-sensing vs. coherent Stark sensing. Before presenting our main theorems, we highlight an instructive negative result that separates
genuine quantum metrology from mere population desaturation. If an open two-level
receptor
√
senses ligand concentration c solely through a dissipative jump operator L+ = kon c |1⟩⟨0| with
no parameter-dependent Hamiltonian shift (χ = 0), the first-order term M1 of the Gammelmark–
Mølmer two-sided superoperator [12] satisfies Tr(M1 (·)) ≡ 0, forcing the exact continuousmonitoring QFI rate to reduce to ḞQ = kon
c (1 − p1,ss ). Although coherent driving Ωσx increases
1 − p1,ss above the classical equilibrium value 1 − pcl when c > Kd (surpassing the unassisted
Endres–Wingreen rate [3]), any classical incoherent reset rate g↓ |0⟩⟨1| achieves the same or higher
desaturation without quantum coherence.
By contrast, when the ligand concentration or spatial chemical gradient g modulates the
conformational energy splitting via a Stark shift H(g) = 12 (δ0 + χg)σz + Ωσx (as in a coherent chemotactic dimer or spin-dependent conformational biosensor studied within continuousmonitoring open-qubit metrology [13, 14, 12, 15, 16, 17]), continuous monitoring of the bath
output channels yields a strictly irreducible quantum advantage: even against any two-state commuting (Ω = 0) telegraph receptor allowed arbitrary additive non-negative asymmetric reset
rates K± = k± + g↑/↓ ≥ k± (universal ceiling 16/27 ≈ 0.5926 at saturation), coherent tunneling
√
achieves Qmax (1, 1, 0) = (70 + 26 13)/243 ≈ 0.673845 (+13.71%, and +75.07% over all sym2
metric classical mixers 3√
≈ 0.384900), creates an exact Saturation-Invariant Sensing Manifold
3
in normalized Q, and exhibits an Anti-ENAQT duality opposite in sign to environment-assisted
quantum transport [18, 19, 11].
Honest physical scope and disclosure. Following the AIRR-FOUNDER-1.0 protocol, this
manuscript is founder-authored with formal Lean 4.36.0 and exact-Q auditing. All six theorems
are exact mathematical results for the driven/collisional local-GKSL generator (1) evaluated via
the Gammelmark–Mølmer asymptotic continuous-monitoring QFI rate [12, 15, 17] of the full joint
system-plus-environment purification |Ψg,T ⟩ (representing the ultimate Quantum Cramér–Rao
upper bound over
q all joint measurements of the emitted bath trajectories, including the dispersive
channel Lϕ = γϕ /2 σz [20, 21, 17]). As detailed in Remark 1, two physical caveats are central:
(i) when Lϕ is a monitored dispersive probe channel (continuous σz readout), ḞQ is the exact fulloutput QFI rate, whereas when Lϕ is unmonitored environmental noise (traced out), monotonicity
under partial trace leaves ḞQ strictly as a purified upper bound and tracing out Lϕ suppresses
accessible QFI toward 0 as γϕ → ∞; and (ii) local-GKSL jump and dephasing operators do not
relax to a passive Gibbs state and exchange nonzero energy Ėϕ with the sensor [22, 23]. Our model
therefore describes an externally driven or collisional engineered quantum biosensor (e.g. NVcenter/superconducting/optomechanical transducers), and explicitly not wet room-temperature
bacterial chemotaxis receptors (where A ≫ 2 and Theorem 6 strictly forbids breaking 16/27 even
3


for the full purified QFI).

2

Model Formulation, Two-Sided Superoperator, and Local-GKSL
Accounting

Definition 1 (Non-Commutative Local-GKSL Quantum Chemoreceptor). Working in natural
units ℏ = 1, consider a two-conformation chemoreceptor with basis |0⟩ (unbound/left) and |1⟩
(bound/right), right-handed Pauli operators σz = |1⟩⟨1| − |0⟩⟨0|, σx = |1⟩⟨0| + |0⟩⟨1|, and σy =
i(|0⟩⟨1|−|1⟩⟨0|) (satisfying [σz , σx ] = 2iσy ), evolving under the time-independent local-GKSL [24,
25] master equation


ρ̇ = Lg (ρ) = −i H(g), ρ + k+ D[|1⟩⟨0|](ρ) + k− D[|0⟩⟨1|](ρ) +

γϕ
D[σz ](ρ),
2

(1)

where D[L](ρ) := LρL† − 21 {L† L, ρ}, k+ , k− ≥ 0 are ligand binding/unbinding rates with total
turnover S := k+ + k− > 0 and saturation bias r := (k+ − k− )/S ∈ [−1, 1], γϕ ≥ 0 is local pure
dephasing, and the parameter-dependent Hamiltonian is
H(g) =

δ0 + χg
σz + Ω σx ,
2

δ0 ∈ R,

χ ̸= 0,

Ω ≥ 0,

(2)

encoding a linear Stark response χg to an unknown chemical signal or gradient g around operating
point g = 0. We introduce the dimensionless parameters
A := 1 +

2γϕ
≥ 1,
S

d :=

2δ0
∈ R,
S

y :=

8Ω2
≥ 0,
S2

(3)

so the transverse decoherence rate is γ⊥ := S2 + γϕ = SA
2 .
Following Gammelmark and Mølmer [12] and Macieszczak et al. [15], the asymptotic QFI
rate ḞQ := limT →∞ FQ (Ψg,T )/T of the joint system-plus-emitted-bath state |Ψg,T ⟩ around g = 0
is determined by the dominant eigenvalue λ(ε) (λ(0) = 0) of the two-sided tilted superoperator
M(ε) := L+ε/2,−ε/2 ,
M(ε)(ρ) := −iH(+ 2ε )ρ + iρH(− 2ε ) + k+ D[|1⟩⟨0|](ρ) + k− D[|0⟩⟨1|](ρ) +

γϕ
D[σz ](ρ),
2

(4)

via ḞQ = −4 Re λ′′ (0). Writing ρ = 12 (t I + rx σx + ry σy + rz σz ) in the real Pauli coordinates
(t, rx , ry , rz )T , M(ε) = M0 + εM1 is exactly affine in ε with




0
0
0
0
 0 −γ
−δ0
0 


⊥
M0 = 
,
0
δ0 −γ⊥ −2Ω
Sr
0
2Ω
−S



0
 0

M1 = 
 0
− iχ
2

0
0
0
0

0 − iχ
2
0
0 

.
0
0 
0
0


(5)

We define the dimensionless normalized QFI rate and its optimal value over coherent couplings
y ≥ 0:
S
Q(r, A, d, y) :=
ḞQ ,
Qmax (r, A, d) := max Q(r, A, d, y).
(6)
y≥0
2χ2
Remark 1 (Local-GKSL Collisional/Driven Realization, Spectral Gap, and Dephasing Power).
Three structural facts about (1)–(5) merit explicit notice:
1. Unconditional spectral gap (Routh–Hurwitz): For every S > 0, A ≥ 1, d ∈ R, y ≥ 0,
the characteristic polynomial of the 3 × 3 Bloch submatrix A3 of M0 is λ3 + c2 λ2 + c1 λ + c0
2 + δ 2 + 2Sγ + 4Ω2 > 0, c = S(γ 2 + δ 2 ) + 4Ω2 γ > 0, and
with c2 = S + 2γ⊥ > 0, c1 = γ⊥
0
⊥
⊥
0
0
⊥
2 + δ 2 ) + 2Sγ (S + 2γ ) + 4Ω2 (S + γ ) > 0.
Routh–Hurwitz determinant c2 c1 − c0 = 2γ⊥ (γ⊥
⊥
⊥
⊥
0
Hence λ = 0 is unconditionally simple and strictly dominant, ensuring a unique steady state
ρss and analytic perturbation λ(ε) near ε = 0.
4


2. Collisional/driven local-GKSL scope: Because the local jump rates (k+ , k− ) ignore
(δ0 , Ω), the balanced point r = 0 relaxes to I/2 rather than a thermal Gibbs state e−βH /Z.
Moreover, because [σz , H] = 2iΩσy ̸= 0, steady-state pure dephasing exchanges nonzero
energy

γϕ
S δ0 r y
A−1
Ėϕ :=
Tr H D[σz ]ρss = −
= −Ėbath ,
(7)
2
2
2 A + Ay + d2


where Ėbath := Tr H (k+ D[|1⟩⟨0|] + k− D[|0⟩⟨1|])ρss is the steady-state energy flux from the
binding/unbinding bath (Ėϕ +Ėbath = 0), verified to machine precision in test_adversarial.py
(and Bloch-ball positivity |rss |2 ≤ 1 certified in C16). Consistent with local master-equation
thermodynamics [22, 23], Eq. (1) therefore models an externally driven or microscopic collisional quantum biosensor rather than a passive thermal equilibrium receptor.
3. Monitored dispersive dephasing purification vs. unmonitored noise: Eq. (4) computes the exact Gammelmark–Mølmer QFI rate of the joint system-plus-all-baths
pure state
q
|Ψg,T ⟩, which physically includes the dispersive σz channel Lϕ = γϕ /2 σz among the
monitored output baths (cf. continuous environment monitoring [16, 17]). Under monitored dispersive readout, increasing γϕ yields the Zeno protection of Theorem 1(b) and
the classical-ceiling breaking of Theorem 5. Conversely, if Lϕ represents unmonitored environmental dephasing that is traced out, monotonicity of QFI under partial trace implies
unmon ≤ Ḟ , and tracing out L suppresses path interference toward 0 as γ → ∞; hence
ḞQ
Q
ϕ
ϕ
the dephasing-enhanced results of Theorems 1(b) and 5 apply strictly to monitored dispersive dephasing, whereas the No-Go ceilings of Theorem 6 apply both to the full purified
QFI and a fortiori to any unmonitored-dephasing protocol.
4. Commuting limit recovery (y = 0): When Ω = 0 (y = 0), the receptor reduces to
a commuting two-state telegraph chain with phase-imprinting Hamiltonian 21 (δ0 + χg)σz ,
giving purified continuous-monitoring QFI rate Q(r, A, d, 0) = 1 − r2 = 4p(1 − p) (independent of A and d). Note that at Ω = 0 the classical jump-counting Fisher information
about g is zero; Qcl = 1 − r2 is the full bath-purified QFI benchmark at Ω = 0, making our
comparisons in Theorems 2–6 strictly apples-to-apples at the level of purified bath QFI.

3

Theorem 1: Exact QFI Master Law and Anti-ENAQT Transport–
Sensing Duality

Theorem 1 (Exact Continuous-Monitoring QFI Rate and Anti-ENAQT Duality). For the localGKSL quantum chemoreceptor (1)–(3), let D := A2 + Ay + d2 > 0.
(a) Exact closed-form QFI master law: The normalized asymptotic continuous-monitoring
QFI rate (6) is given identically by
"

#

2
2 2
2
2
A2 + d2
2 (A + d ) − 2y(A − d )
Q(r, A, d, y) = 2
1
−
r
.
A + Ay + d2
(A2 + Ay + d2 )2

(8)

(b) Anti-ENAQT Transport–Sensing Duality (r = 0, y > 0, monitored Lϕ ): For any
nonzero coherent coupling y > 0 (Ω > 0) at balanced occupancy (r = 0, k+ = k− = S/2),
2 +d2
differentiating the purified QFI rate Q(0, A, d, y) = A2A+Ay+d
2 with respect to total monitored
dispersive dephasing A = 1 + 2γϕ /S yields
∂Q
y (A2 − d2 )
=
,
∂A r=0 (A2 + Ay + d2 )2

(9)

which carries the exact opposite sign to the environment-assisted quantum transport (ENAQT)
derivative ∂A J ∝ (d2 −A2 ) of a detuned two-level quantum motor [11]. Specifically, for y > 0
5


Figure 1: Anti-ENAQT Transport–Sensing Duality and Saturation Immunity (Theorems 1–2). (a) Normalized QFI rate Q(0, A, d, y = 1) vs. total dephasing A = 1 + 2γϕ /S:
for |d| ≤ 1, dephasing monotonically enhances sensing (Zeno protection); for |d| > 1, Q exhibits a global minimum at A = |d| (e.g. 4/5 at d = 2), exactly dual to the ENAQT transport
maximum. (b) Optimal resonant sensing Qmax (r, A = 1, d =√0) vs. saturation bias |r|: coherent coupling beats classical no-reset (1 − r2 ) above rc = 1/ √
5, stays ≥ 2/3 globally via the
Saturation-Invariant branch y = 1/2, turns upward above |r| = 3/2, and shatters the universal
asymmetric
√ classical-reset ceiling Casym (r) (blue shaded region, |r| > 0.7644) to its gold-star peak
(70 + 26 13)/243 ≈ 0.67385 at |r| = 1.
under monitored Lϕ : (i) for |d| ≤ 1, increasing γϕ strictly increases the purified QFI rate
across all A > 1 toward the commuting Zeno ceiling Q = 1; (ii) for |d| > 1, Q(0, A, d, y)
2|d|
at Amin = |d| (the exact ENAQT
decreases to a unique global minimum Qmin = 2|d|+y
transport maximum) before rising back toward 1 as A → ∞.
Proof. Part (a). By Remark 1(1), A3 is invertible and the steady-state right eigenvector r0 =
(1, rx , ry , rz )T of M0 (with left eigenvector ℓT0 = (1, 0, 0, 0)) satisfies A3 (rx , ry , rz )T = (0, 0, −Sr)T ,
2 +d2
d
4Ωd
yielding rz = r A D
, ry = − S(A4ΩA
2 +d2 ) rz , and rx = − A ry = S(A2 +d2 ) rz . By second-order nondegenerate eigenvalue perturbation of M0 + εM1 ,
λ′ (0) = ℓT0 M1 r0 = −

iχ
rz ,
2

1 ′′
λ (0) = ℓT0 M1 x,
2

where x = (0, x1 , x2 , x3 )T solves A3 (x1 , x2 , x3 )T = − M1 r0 − λ′ (0)r0 1:3 . Computing (M1 r0 −

−1
2
T
λ′ (0)r0 )1:3 = iχ
2 (rz rx , rz ry , rz − 1) and evaluating the fourth row entry x3 = − A3 (M1 r0 −

2
2
χ
λ′ (0)r0 )1:3 3 yields λ′′ (0) = − 2S
Q(r, A, d, y) with Q in (8), hence ḞQ = −4 Re λ′′ (0) = 2χ
S Q(r, A, d, y)
(verified symbolically and against 4th-order finite differences of the full 4 × 4 matrix (4) across
16 parameter regimes in test_adversarial.py).
2 +d2
Part (b). Setting r = 0 in (8) gives Q(0, A, d, y) = A2A+Ay+d
2 , whose A-derivative is (9)
(numerator factorization y(A2 − d2 ) = y(A − d)(A + d) in Lean T03). Global minimality at
A = |d| follows directly over R from the exact polynomial AM–GM identity (A2 + d2 )(2|d| + y) −
2|d|(A2 + Ay + d2 ) = y(A − |d|)2 ≥ 0 (verified as a ring identity in Lean T01–T02; rational valley
witness at d = 2, y = 1 traversing 5/6 → 4/5 → 5/6 → 20/23 in Lean T04 and certificate C02).


6


4

Theorem 2: Exact 1/5 Threshold, Saturation-Invariant Manifold, and Saturation-Assisted Sensing

Theorem 2 (Coherent Threshold 1/5, Saturation-Invariant Manifold, and Envelope Turning
Point). For the quantum chemoreceptor (8):
A
(a) Exact resonant threshold rc2 (A) = 3A+2
: At d = 0 and fixed A ≥ 1, there exists coherent
coupling y > 0 beating the no-reset classical limit Qcl (r) = 1 − r2 if and only if

r2 > rc2 (A) :=

A
3A + 2


1
rc2 (1) = ,
5

lim rc2 (A) =

A→∞

1
.
3

(10)

√
√
At A = 1, d = 0, the unique optimal coherent
coupling for |r| > 1/ 5 is y∗ (r) = |r| 4r2 + 9−
√
2r2 − 1 > 0 (and y∗ (r) = 0 for |r| ≤ 1/ 5).
(b) Universal Saturation-Invariant Manifold (A > |d|): For any (A, d) satisfying A >
|d|, setting the dimensionless coherent coupling to
yinv (A, d) :=

(A2 + d2 )2
>0
2(A2 − d2 )

(11)

cancels the r2 -dependence in (8) identically, locking the normalized QFI rate Q (and hence
2
the physical rate ḞQ = 2χ
S Q at fixed total turnover S) to a saturation-bias-invariant value
for every r ∈ [−1, 1]:
2(A2 − d2 )
A(A2 + d2 ) + 2(A2 − d2 )

2 
.
A+2
(12)
In particular, at (A = 1, d = 0, y = 1/2), Q(r, 1, 0, 1/2) ≡ 2/3 for all r ∈ [−1, 1]. Under
mass-action binding kinetics k+ = kon c, k− = koff where S(c) = kon c + koff varies with
ligand concentration c: (i) in the depleted regime (c ≪ Kd , r → −1), S(c) → koff stays
2
constant, so even the physical QFI rate ḞQ → 2χ
koff Qinv remains strictly finite and constant
(versus the commuting O(c/Kd ) → 0 collapse); (ii) in the high-saturation regime (c ≫ Kd ,
r → +1), S(c) ∼ kon c grows linearly with c, so a fixed physical Ω has y ∝ 1/c2 → 0, whereas
2χ2
co-tuning Ω ∝ c along yinv yields ḞQ = S(c)
Qinv = O(1/c)—a full-order asymptotic gain


Q r, A, d, yinv (A, d) ≡


at d = 0 : Qinv (A, 0) =

2

cl = 2χ (1 − r 2 ) = O(1/c2 ).
over the commuting no-reset collapse ḞQ
S(c)
√
(c) Saturation-Assisted Quantum Sensing (|r| > 3/2): At A = 1, d = 0, the optimal sensing curve Qmax (r, 1, 0) satisfies
Qmax (r, 1, 0) ≥ 2/3 for
√
√ all r ∈ [−1, 1],√ attains
its unique global minimum Qmax (± 3/2, 1, 0) = 2/3 at |r| = 3/2 (where y∗ ( 3/2) =
d
1/2 = yinv (1, 0)), and strictly increases with receptor saturation ( d|r|
Qmax (r, 1, 0) > 0) on
√
√
13
|r| ∈ ( 3/2, 1], climbing to Qmax (1, 1, 0) = 70+26
≈ 0.673845 > 2/3.
243

Proof. Part (a). Clearing the positive denominator (A + y)3 in Q(r, A, 0, y) − (1 − r2 ) gives the
exact polynomial identity (Lean T05)
h

i

(A + y)3 Q(r, A, 0, y) − (1 − r2 ) = y r2 (3A2 + 3Ay + 2A + y 2 ) − (A + y)2 .


2

2

(A+y)
A(A+y)(3A+4+y)
(A+y)
d
Thus Q(r, A, 0, y) > 1−r2 iff r2 > 3A2 +3Ay+2A+y
2 . Because dy 3A2 +3Ay+2A+y 2 = (3A2 +3Ay+2A+y 2 )2 >
2

A
0 for all y > 0, its infimum over y > 0 is achieved as y → 0+ at 3A2A+2A = 3A+2
, strictly increasing from 1/5 at A = 1 to 1/3 as A → ∞ (threshold bounds and witnesses in Lean T06–T09,
2
2 )y+1−5r 2
certificate C03). At A = 1, d = 0, ∂y Q(r, 1, 0, y) = − y +(2+4r
is strictly positive for
(1+y)4
√
2
y ∈ (0, y∗ (r)) and strictly negative for y > y∗ (r) whenever 5r > 1, so y∗ (r) = |r| 4r2 + 9−2r2 −1

7


√
is the unique global maximizer on [0, ∞) (with y∗ (1) = 13 − 3 ∈ (0.605, 0.606) bracketed in
Lean T10).
Part (b). Substituting (11) into the numerator (A2 +d2 )2 −2y(A2 −d2 ) makes it vanish identi2(A2 −d2 )
A2 +d2
cally (Lean T11), reducing Q to A2 +Ay
2 = A(A2 +d2 )+2(A2 −d2 ) (Lean T12–T13, certificate C04).
inv +d
Part (c).√Because Qmax (r, 1, 0) ≥ Q(r, 1, 0, 1/2) = 2/3 globally, 2/3 is a global lower bound.
For |r| > 1/ 5, the Envelope Theorem gives


2r 1 − 2y∗ (r)
dQmax (r, 1, 0)
∂Q
=−
=
3 .
dr
∂r y=y∗ (r)
1 + y∗ (r)
2

√

2

4r +9
dy∗
√
> 0 strictly because (8r2 +
Differentiating y∗ (r) with respect to |r| gives d|r|
= 8r +9−4|r|
4r2 +9

9)2 − 16r2 (4r2 + 9) = 81 > 0. Since y∗ (r) = 1/2 ⇐⇒ 14 + (1 + 2r2 ) + (1 − 5r2 ) = 0 ⇐⇒ r2 = 3/4
√ √
√
max
max
(Lean T14), we have dQd|r|
< 0 on (1/ 5, 3/2) and dQd|r|
> 0 strictly on ( 3/2, 1], reaching
√
√
13
Qmax (1, 1, 0) = 70+26
at y∗ (1) = 13 − 3 (certified rationally at y = 3/5 by 345/512 > 2/3 in
243
Lean T15 and certificate C05).

5

Theorem 3: Universal Classical-Reset Ceilings and Irreducible
Quantum Shattering

To prove that coherent sensing achieves an irreducible quantum advantage impossible for any
incoherent classical desaturation mechanism, we benchmark against the entire class of commuting
(Ω = 0) two-state telegraph phase-imprinting receptors with fixed ligand-binding rates (k+ , k− )
(k+ + k− = S, bias r) augmented by arbitrary g-independent non-negative incoherent mixing or
one-way resetting jump rates g↑ ≥ 0 (|0⟩ → |1⟩) and g↓ ≥ 0 (|1⟩ → |0⟩). (Adding a symmetric
incoherent Lindblad channel γx D[σx ] at Ω = 0 produces the exact same effective rates K± =
k± + γx and identical continuous-monitoring QFI rate Qcl,sym .) Setting K+ := k+ + g↑ ≥ k+
and K− := k− + g↓ ≥ k− , the commuting continuous-monitoring QFI rate is Qcl (K+ , K− ) =
(K+ −K− )2 
4SK+ K−
S
K+ +K− 1 − (K+ +K− )2 = (K+ +K− )3 .
Theorem 3 (Universal Classical-Reset Ceilings and Irreducible Quantum Advantage). Fix ligand
turnover S > 0 and saturation bias r ∈ [−1, 1].
2
(a) Symmetric classical mixing ceiling ( 3√
): For any classical sensor with symmetric
3
incoherent mixing (g↑ = g↓ = γx ≥ 0) at saturation (|r| = 1),

u(u + 2)
2
= √ ≈ 0.384900,
3
3 3
u≥0 (1 + u)

sup Qcl,sym (|r| = 1, γx ) = sup

γx ≥0

attained uniquely at u := 2γx /S =

√

(13)

3 − 1.

(b) Universal additive asymmetric-reset ceiling (Casym (r)): Allowing arbitrary independent additive non-negative one-way reset rates g↑ , g↓ ≥ 0 (so that K+ := k+ + g↑ ≥ k+ and
K− := k− + g↓ ≥ k− ), every commuting (Ω = 0) two-state telegraph sensor obeys the tight
universal bound
sup
K+ ≥k+ , K− ≥k−

Qcl (K+ , K− ) = Casym (r) :=


2

1 − r ,

|r| ≤ 31 ,

32


,
27(1 + |r|)

1
3 ≤ |r| ≤ 1,


Casym (±1) =


16
≈ 0.592593
27

(14)
(c) Irreducible
quantum shattering: At A = 1, d = 0, there is a unique crossing rasym ∈
√ √
(1/ 5, 3/2) (rasym ≈ 0.76442) such that Qmax (r, 1, 0) > Casym (r) strictly for every |r| ∈
8


(rasym ,√1] (and Qmax (r, 1, 0) < Casym (r) on (1/3, rasym )), peaking at saturation |r| = 1
(y∗ = 13 − 3) at
√
70 + 26 13
Qmax (1, 1, 0) =
≈ 0.673845,
(15)
243
exceeding the universal asymmetric classical ceiling 16/27 by +13.71% and the symmetric
2
345
classical ceiling 3√
by +75.07%—certified rationally at y = 3/5 by Q(1, 1, 0, 3/5) = 512
=
3
1361
320
0.673828 > 16
27 (and at finite saturation r = 9/10, y = 3/5 by 2048 > 513 = Casym (9/10)).

Proof. Part (a). At |r| = 1 with u = 2γx /S ≥ 0, Qcl,sym = u(u+2)
. Setting s := u2 + 2u, we have
(1+u)3
(1 + u)2 = s + 1 and the exact polynomial identity (Lean T16–T17, certificate C06)
4(1 + u)6 − 27u2 (u + 2)2 = (u2 + 2u − 2)2 (4u2 + 8u + 1) ≥ 0,
(16)
√
√
with equality uniquely at u = 3 − 1, proving Qcl,sym ≤ 2/(3 3).
Part (b). By symmetry r 7→ −r, assume r ≥ 0 so k+ = S2 (1 + r) ≥ k− = S2 (1 − r). For any
K+ ≥ k+ and K− ≥ 0, the exact algebraic identity (Lean T18–T19, certificate C07)
2
16(K+ + K− )3 − 108K+
K− = 4(4K+ + K− )(K+ − 2K− )2 ≥ 0

(17)

4SK+ K−
16S
32
16S
≤ 27k
= 27(1+r)
, with equality at K+ = k+ , K− = k+ /2 whenever
proves (K
3 ≤ 27K
+
+
+ +K− )
k− ≤ k+ /2 ⇐⇒ r ≥ 1/3. When 0 ≤ r ≤ 1/3 (k− ≥ k+ /2), we split into two exhaustive cases: (i)
+ −2K− )
if k+ ≤ K+ ≤ 2k− , then K+ − 2K− ≤ 0 for all K− ≥ k− , so ∂K− Qcl = 4SK(K++(K+K
≤ 0 gives
4
−)

Qcl (K+ , K− ) ≤ Qcl (K+ , k− ), and on K+ ∈ [k+ , 2k− ] we have k− − 2K+ ≤ k− − 2k+ ≤ −k+ < 0
(since k− ≤ k+ ), so ∂K+ Qcl (K+ , k− ) < 0 yields Qcl ≤ Qcl (k+ , k− ) = 1 − r2 ; (ii) if K+ > 2k− ,
16S
16S
16
Eq. (17) gives Qcl ≤ 27K
≤ 1 − r2 , since 27(1 − r)2 (1 + r) − 16 = (1 − 3r)(11 +
< 54k
= 27(1−r)
−
+
32
6r − 9r2 ) ≥ 0 on [0, 1/3] (with continuity 27(1+1/3)
= 8/9 = 1 − (1/3)2 at r = 1/3, Lean T20).
√
32
Part (c). By symmetry, take r ∈ [1/ 5, 1], where Qmax (r, 1, 0) > Casym (r) = 27(1+r)
is
32
2
2
equivalent to Φ(r) := (1+r)Qmax (r, 1, 0) > 27 . Solving the stationarity quadratic y +(2+4r )y+
√
1 − 5r2 = 0 for r gives the strictly increasing parametrization r(y) = √1+y
on y ∈ [0, 13 − 3] ⊂
5−4y
2(2−y)
7−2y
dr
= (5−4y)
Direct differentiation via
[0, 1) with dy
3/2 > 0 and Qmax (r(y), 1, 0) = (1+y)(5−4y) .
2 +1)
d2 Qmax
d
dr −1 d
= 12(2(y−1)
> 0 and the manifestly positive second derivative
dr = ( dy )
dy yields
dr2
(1+y)3 (7−2y)

h
i
√
4 2(1 + y)3 + 3 2(y − 1)2 + 1 5 − 4y
√
Φ′′ (r) = 2Q′max (r) + (1 + r)Q′′max (r) =
>0
(18)
5 − 4y (1 + y)3 (7 − 2y)
√
√
√
throughout y ∈ [0, 13 − 3]. Thus Φ is strictly convex on [1/ 5, 1]. Since Φ(1/ 5) = 45 (1 +
√
√
√
2
1/ 5) ≈ 1.1578 < 32
3/2) ≈ 1.2440 > 32
(with Φ(1) =
27 ≈ 1.1852 and Φ( 3/2) = 3 (1 +
√
√ 27√
140+52 13
≈ 1.3477), strict convexity guarantees a unique root rasym ∈ (1/ 5, 3/2) (rasym ≈
243
√
32
0.76442) such that Φ(r) < 27
on [1/ 5, rasym ) and Qmax (r, 1, 0) > Casym (r) strictly for every
√
r ∈ (rasym , 1]. Finally, substituting y∗ (1) = 13 − 3 into Q(1, 1, 0, y) = y(y+4)
yields (15)
(1+y)3
(∈ (0.6738, 0.6739), Lean T24–T25), while rational substitution of y = 3/5 yields Q(1, 1, 0, 3/5) =
345
16
2
√
512 > 27 (345 · 27 = 9315 > 8192 = 16 · 512, exceeding 1.75 × 3 3 ; Lean T21–T22, certificate C08),
320
and at r = 9/10, y = 3/5 yields 1361
2048 > 513 (Lean T23, certificate C09).

6

Theorem 4: Universal Saturation Scaling and Exact Erasure
Cubics

Theorem 4 (Universal Single-Parameter Saturation Scaling and Exact Erasure Thresholds). At
ligand saturation (|r| = 1), define the rescaled coherent drive w := A2Ay
> 0 and the universal
+d2
saturation invariant
2(A2 − d2 )
csat (A, d) := 2 +
∈ (0, 4].
(19)
A(A2 + d2 )
9


(a) Exact universal collapse: For all A ≥ 1, d ∈ R, and y > 0,
(A2 + d2 )w  w w + csat (A, d)
Q ± 1, A, d,
,
=
A
(1 + w)3


(20)

(c)(w∗ (c)+c)
whose unique maximum over w > 0 is the strictly increasing function g(c) := w∗(1+w
3
∗ (c))
√
2
at w∗ (c) = c − c + 1 − (c − 1) > 0.

(b) Exact symmetric-mixing breaking boundary (A > |d|): There exists y > 0 surpassing
2
the symmetric classical mixing ceiling 3√
if and only if csat (A, d) > 2, which holds if and
3
only if A > |d| (i.e. S + 2γϕ > 2|δ0 |).
(c) Exact asymmetric-reset erasure cubics: There exists y > 0 surpassing the universal
asymmetric classical ceiling 16
27 if and only if csat (A, d) > casym ≈ 3.443518, where casym is
the unique real root > 2 of the irreducible cubic
64 c3 − 325 c2 + 416 c − 192 = 0.

(21)

In particular: (i) at resonance (d = 0), irreducible quantum advantage is erased by pure
dephasing at the unique real root Aasym ≈ 1.385504 (γϕ /S ≈ 0.1928) of
37 A3 + 58 A2 − 59 A − 128 = 0;
(ii) at zero dephasing (A = 1), it is erased by Stark detuning at |d| = dasym :=
0.40200.

(22)
q

4/casym − 1 ≈

Proof. Part (a). Setting r = ±1 and y = (A2 +d2 )w/A in (8) gives denominator
(A2 +d2 )3 (1+w)3

w
2
2
3
2
2
2
2
2
2
2
and numerator (A + d ) A A(A + d )w + 2A(A + d ) + 2(A − d ) /(A + d2 ) (Lean T26,
gives numerator −w2 −
certificate C10), which simplifies identically to (20). Differentiating w(w+c)
(1+w)3
√
2(c − 1)w + c = 0, solved uniquely on w > 0 by w∗ (c) = c2 − c + 1 − (c − 1); by the Envelope
w∗ (c)
Theorem, g ′ (c) = (1+w
3 > 0 strictly for all c > 0.
∗ (c))
2
2
Part (b). Since g(2) = 3√
(Theorem 3a) and g is strictly increasing, g(csat ) > 3√
⇐⇒
3
3
2
2
csat > 2 ⇐⇒ A − d > 0 ⇐⇒ A > |d| (Lean T27).
Part (c). Eliminating w > 0 between the stationarity quadratic w2 + 2(c − 1)w − c = 0
and the ceiling condition 27w(w + c) − 16(1 + w)3 = 0 via the resultant yields 27(c − 1)(64c3 −
325c2 + 416c − 192) = 0 (with unique root > 2 bracketed in (3.4435, 3.4436) in Lean T28 and
certificate C11). Substituting c = csat (A, 0) = 2 + 2/A into (21) gives the exact polynomial
identity −4(37A3 + 58A2 − 59A − 128) = 0 (Lean T29–T30, certificate C12), bracketing Aasym ∈
(1.3855, 1.3856), while csat (1, d) = 4/(1 + d2 ) = casym brackets dasym ∈ (0.4019, 0.4021) (Lean T31,
certificate C13).

7

Theorem 5: Monitored-Dephasing-Induced Classical-Ceiling
Breaking

Theorem 5 (Monitored-Dephasing-Induced Breaking of the Symmetric Classical Ceiling). Fix
any detuned receptor with |d| > 1 (|δ0 | > S/2) at saturation (|r| = 1), evaluated
via the full jointq
bath purified QFI rate (4) including the monitored dispersive channel Lϕ = γϕ /2 σz (Remark 1).
4
(a) Sub-classical zero-dephasing limit: At γϕ = 0 (A = 1), csat (1, d) = 1+d
2 < 2, so
2
Q(1, 1, d, y) < 3√3 holds strictly for every coherent coupling y > 0.

10


Figure 2: Universal Single-Parameter Saturation Scaling and Exact Erasure Thresholds (Theorem 4). (a) Universal collapse Q(±1, A, d, (A2 + d2 )w/A) = w(w + csat )/(1 + w)3
across six regimes from sub-classical (csat = 4/5) through the symmetric mixing ceiling (csat = 2),
dephasing-induced breaking (csat = 23/10), SOS No-Go (csat = 3), asymmetric erasure cubic
(casym ≈ 3.4435), and peak coherent sensing (csat = 4, rational witness 345/512 marked). (b)
Strictly increasing
√ universal peak function g(csat ) showing both exact classical-ceiling crossings
at csat = 2 (2/(3 3)) and csat = casym ≈ 3.4435 (16/27).
(b) Monitored-dephasing-induced breaking and exact peak: As monitored dispersive dephasing A = 1 + 2γϕ /S increases from 1, csat (A, d) increases strictly on [1, Aopt (d)), crosses
2
the symmetric classical mixing ceiling 3√
at A = |d|, attains its unique global maximum at
3
q

Aopt (d) := |d| 2 +

√

5 ≈ 2.05817 |d|,

2
2
, and then decays monotonically back toward 3√
where Qmax (1, Aopt (d), d) > 3√
3
3
∞.

(23)
+

as A →

(c) Exact rational witness at d = 2: At d = 2: A = 1 =⇒ csat = 4/5 < 2 (sub-classical);
A = 2 =⇒ csat = 2 (exact crossing); and A = 4 (γϕ = 23 S) yields csat = 23/10 > 2,
732
2
with rational drive y = 15/4 (w = 3/4) giving Q(1, 4, 2, 15/4) = 1715
≈ 0.42682 > 3√
≈
3
0.38490.
4
2
√
Proof. For |d| > 1, csat (1, d) = 1+d
. Differentiating (19) with
2 < 2, so g(csat (1, d)) < g(2) =
3 3
respect to A gives
∂csat
2(−A4 + 4A2 d2 + d4 )
=
,
∂A
A2 (A2 + d2 )2
q
√
whose unique positive root is Aopt (d) = |d| 2 + 5 > |d|, strictly increasing csat across 2 at A =
|d| to its global maximum above 2 before returning to 2+ as A → ∞. Direct rational evaluation
732
at d = 2 yields csat (1, 2) = 4/5, csat (2, 2) = 2, csat (4, 2) = 23/10, and Q(1, 4, 2, 15/4) = 1715
2
satisfying (732/1715) > 4/27 (Lean T32, certificate C14, and full 4 × 4 Gammelmark–Mølmer
verification in test_adversarial.py).

8

Theorem 6: Unified Sum-of-Squares No-Go Ceilings

Theorem 6 (Universal Dephasing (A ≥ 2) and Detuning (|d| ≥ 1) No-Go Ceilings). In the localGKSL quantum chemoreceptor (1)–(3) at saturation (|r| = 1), either of the following conditions
16
:
strictly forbids surpassing the universal asymmetric classical-reset ceiling 27
11


Figure 3: Saturation Metrology Phase Diagram and Dephasing-Induced ClassicalCeiling Breaking (Theorems 5–6). (a) Exact phase diagram in (A, |d|): irreducible breaking
of 16/27 (red corner, csat > casym ), breaking of all symmetric classical mixing (green region
A > |d|, csat > 2), sub-classical region (A < |d|, gray), and unified SOS No-Go ceilings A ≥ 2
and |d| ≥ 1 (csat ≤ 3, blue dashed contour). Green horizontal track shows |d| = 2 crossing from
sub-classical (A = 1) across A = 2 into classical-ceiling breaking (A = 4). (b) Optimal saturation
QFI rate Qmax (1, A, |d|) vs. A for |d| = 1.5, 2, 3: adding pure dephasing
lifts every detuned curve
q
√
√
strictly above 2/(3 3) at A = |d| to its gold-star peak Aopt = |d| 2 + 5 (witness 732/1715 at
d = 2, A = 4 marked).
(a) Universal dephasing No-Go (A ≥ 2 ⇐⇒ γϕ ≥ S/2): For every detuning d ∈ R and
every coherent coupling y > 0, Q(±1, A, d, y) < 16
27 .
(b) Universal detuning No-Go (|d| ≥ 1 ⇐⇒ |δ0 | ≥ S/2): For every dephasing A ≥ 1 and
16
.
every coherent coupling y > 0, Q(±1, A, d, y) < 27
Proof. We establish both parts simultaneously through two explicit polynomial Sum-of-Squares
identities valid over R (verified as exact ring identities in Lean T33–T36 and over Q in C15). First,
for every real w ≥ 0,


4 16(1 + w)3 − 27w(w + 3) ≡ 16w(2w − 1)2 + 37(2w − 1)2 + 27 > 0,

(24)

which proves w(w+c)
≤ w(w+3)
< 16
27 strictly for every real w ≥ 0 whenever c ≤ 3. Second,
(1+w)3
(1+w)3
2
2
csat (A, d) ≤ 3 ⇐⇒ A(A + d ) − 2(A2 − d2 ) ≥ 0. For Part (a) (A ≥ 2 and any d ∈ R),
A(A2 + d2 ) − 2(A2 − d2 ) = (A − 2)A2 + (A + 2)d2 ≥ 0.
For Part (b) (d2 ≥ 1 and any A ≥ 1), the second Sum-of-Squares identity gives
A(A2 + d2 ) − 2(A2 − d2 ) = A(A − 1)2 + 2 + (A + 2)(d2 − 1) > 0.


(25)

Thus both A ≥ 2 and |d| ≥ 1 enforce csat (A, d) ≤ 3, and (24) immediately yields Q(±1, A, d, y) <
16
27 for every y > 0.

9

Triple-Layer Formal and Adversarial Verification

All six theorems are supported by three independent verification layers archived in this AIRR
deposit:
12


Figure 4: Saturation-Assisted Quantum Sensing and Exact Dephasing Erasure (Theorems 2, 4, 6). (a)
√ High-saturation zoom r ∈ [0.70, 1]: Qmax (r, 1, 0) dips to its exact global
√ minimum 2/3 at r = 3/2 (green square) and then rises strictly with saturation to (70 + 26 13)/243
(gold star) while all classical asymmetric resets 32/(27(1 + r)) decline monotonically. (b) Dephasing erasure profile Qmax (1, A, d) vs. A: resonant sensing (d = 0) crosses 16/27 at Aasym ≈ 1.3855
(red dot), d = 3/10 still beats 16/27 at A = 1, and the No-Go boundary d = 1 stays strictly
below 16/27 for every A ≥ 1.
1. Constructive Zero-Import Lean 4.36.0 Formalization (lean/QuantumChemotaxis.lean):
36 theorems (T01–T36) formalizing the exact polynomial/ring identities (which hold over any
commutative ring and lift directly to R: AM–GM Anti-ENAQT identity, exact 1/5 numerator factorization, Saturation-Invariant Manifold r2 -cancellation, Envelope turning-point
equation, exact classical symmetric 4(1 + u)6 − 27u2 (u + 2)2 ≥ 0 and asymmetric 16(K+ +
2 K ≥ 0 identities, and both unified SOS identities (24)–(25)) together with
K− )3 − 108K+
−
integer/rational √
witnesses and root brackets (345/512 > 16/27, 1361/2048 > 320/513,
732/1715 > 2/(3 3), casym , Aasym , dasym ); analytic derivatives, Routh–Hurwitz, and continuous real inequalities are proved in Sections 2–8. Compiles under lean -DwarningAsError=true
with 0 sorry, 0 Classical.choice, and BAD_AXIOMS=[].
2. AST-Audited Pure-Stdlib Exact-Q Verifier (verify_zero_float.py): Uses exclusively Python int and fractions.Fraction, self-audits its AST (counts=[0,0,0,0,0]),
and emits 16 SHA-256 certificates (C01–C16) with manifest hash 337d66421a36c1e6....
3. Adversarial Full-4×4 Gammelmark–Mølmer Test Suite (tests/test_adversarial.py):
77 parametrized pytest checks verifying CPTP positivity/trace/spectral-gap under eL0 t ,
exact local-GKSL dephasing energy balance (7), 16 direct 4th-order finite-difference evaluations of the 4×4 two-sided superoperator (4) matching (8) to < 10−6 , Anti-ENAQT
valleys,
√
Saturation-Invariant Manifold constancy, Envelope turning point at 3/2, classical reset
optimization grids, erasure cubic roots, dephasing-induced breaking at d = 2, and unified
SOS No-Go grids. All 77/77 tests pass.

10

Discussion and Concrete Open Problems

Our six theorems establish a sharp structural duality across Non-Commutative Quantum Biology:
A2 −d2
the exact same rational invariant A(A
2 +d2 ) that widens Pietzonka–Seifert breaking in driven
2

2

2(A −d )
quantum molecular motors [11] governs universal saturation metrology csat (A, d) = 2 + A(A
2 +d2 )
in quantum chemoreception—enabling
saturation-invariant sensing (y = yinv ), saturation-assisted
√
precision rises above |r| = 3/2, irreducible shattering of all classical Markovian reset ceilings

13


2
), and dephasing-induced classical-ceiling breaking for
(+13.7% above 16/27, +75.1% above 3√
3
|d| > 1.

Four Concrete Open Problems.
1. Multi-receptor entangled chemotactic clusters (N ≥ 2): For N coupled two-conformation
P
P (j)
(j)
receptors sensing a spatial gradient H(g) = g N
j=1 xj σz + Ω
j σx under local binding/dephasing, does the Saturation-Invariant
Manifold
generalize
to
an N -body manifold
√
70+26 13
achieving super-linear (> N ·
) continuous-monitoring QFI rate?
243
2. Achievable readout measurements (homodyne/photon-counting CFI vs. QFI):
The Gammelmark–Mølmer rate ḞQ upper-bounds all continuous bath measurements; what
fraction of the +13.7% excess over 16/27 is saturated by realistic continuous homodyne or
jump-counting trajectories?
3. Global-bath passive thermal quantum chemoreception: Replacing local jumps (1)
with thermodynamically consistent global eigenbasis jumps coupled to an equilibrium ligand
reservoir (ρss = e−βH /Z), what is the sharpest passive continuous-monitoring QFI bound
near an avoided crossing?
4. Simultaneous concentration and gradient estimation: Extending (4) to two-parameter
quantum metrology of (c, ∇c) via the Quantum Fisher Information Matrix (QFIM), can
non-commuting tunneling overcome classical trade-offs between concentration estimation
and gradient navigation?

A

Verification Inventories: 36 Lean 4.36.0 Theorems and 16
Exact-Q Certificates
ID

Lean Theorem (QuantumChemotaxis.lean)

ID

Lean Theorem (QuantumChemotaxis.lean)

T01
T02
T03
T04
T05
T06
T07
T08
T09
T10
T11
T12
T13
T14
T15
T16
T17
T18

T01_anti_enaqt_amgm_identity
T02_anti_enaqt_global_min
T03_anti_enaqt_deriv_sign
T04_anti_enaqt_witness_d2
T05_resonant_breaking_numerator
T06_threshold_one_fifth_to_one_third
T07_threshold_monotone_in_A
T08_witness_above_one_fifth
T09_witness_below_one_fifth
T10_optimal_drive_r1_bracket
T11_saturation_invariant_cancellation
T12_saturation_invariant_value
T13_resonant_saturation_invariant_value
T14_envelope_turning_point
T15_saturation_assisted_witness
T16_symmetric_classical_ceiling_identity
T17_symmetric_classical_ceiling_bound
T18_asymmetric_classical_ceiling_identity

T19
T20
T21
T22
T23
T24
T25
T26
T27
T28
T29
T30
T31
T32
T33
T34
T35
T36

T19_asymmetric_classical_ceiling_bound
T20_asymmetric_ceiling_continuity
T21_quantum_shatters_asymmetric_reset_r1
T22_quantum_shatters_symmetric_mixing_75pct
T23_finite_saturation_irreducible_witness
T24_peak_Qmax_lower_bound
T25_peak_Qmax_upper_bound
T26_saturation_scaling_identity
T27_symmetric_breaking_iff_A_gt_d
T28_erasure_cubic_c_asym_bracket
T29_dephasing_erasure_A_asym_bracket
T30_cubic_substitution_identity
T31_detuning_erasure_d_asym_bracket
T32_dephasing_induced_breaking_d2
T33_sos_c_le_3_identity
T34_strict_nogo_c_le_3
T35_sos_detuning_nogo
T36_unified_nogo_c_sat_le_3

Table 1:
Complete inventory of 36 zero-import Lean 4.36.0 theorems (0 sorry, 0
Classical.choice, BAD_AXIOMS=[]).

References
[1] Howard C. Berg and Edward M. Purcell. Physics of chemoreception. Biophysical Journal,
20(2):193–219, 1977.

14


Cert

Exact-Q Verification Target

Cert

Exact-Q Verification Target

C01
C02
C03
C04
C05
C06
C07
C08

AST purity [0,0,0,0,0] & classical 1 − r2

C09
C10
C11
C12
C13
C14
C15
C16

Finite-sat witnesses r = 4/5, 9/10 (1361/2048 > 320/513)
Universal saturation collapse f (w, csat )
Erasure cubic bracket casym ∈ (3.4435, 3.4436)
Dephasing cubic Aasym ∈ (1.3855, 1.3856) & A = 5/4
Detuning erasure dasym ∈ (0.4019, 0.4021) & d = 3/10
Dephasing-induced breaking d = 2, A = 4: 732/1715
Unified SOS No-Go (A ≥ 2 or |d| ≥ 1 ⇒ csat ≤ 3)
Bloch-ball |rss |2 ≤ 1 & local-GKSL energy audit

Anti-ENAQT d = 2, y = 1: 5/6 → 4/5 → 5/6 → 20/23
1/5 threshold witnesses (1668/2197 > 3/4)
Saturation-Invariant Manifold (2/3, 1/2, 3/8, 8/23)
Envelope flip r2 = 3/4 & rise 345/512 > 2/3
Symmetric mixing ceiling Q2sym < 4/27
Asymmetric ceiling Casym (1/3) = 8/9, Casym (1) = 16/27
2
Irreducible witness 345/512 > 16/27 & > 1.75 × √
3 3

Table 2: Complete inventory of 16 AST-pure exact-Q SHA-256 certificates (MANIFEST:
337d66421a36c1e6...).
[2] William Bialek and Sima Setayeshgar. Physical limits to biochemical signaling. Proceedings
of the National Academy of Sciences, 102(29):10040–10045, 2005.
[3] Robert G. Endres and Ned S. Wingreen. Maximum likelihood and the single receptor.
Physical Review Letters, 103(15):158101, 2009.
[4] Thierry Mora and Ned S. Wingreen. Limits of sensing temporal concentration changes by
single cells. Physical Review Letters, 104(24):248101, 2010.
[5] Lluis
Eriksson.
Non-commutative
evolutionary
dynamics.
AIRR
preprint
ARR-2026-31HZQD7CW79MQ8ES,
https://airr.science/papers/
ARR-2026-31HZQD7CW79MQ8ES/, 2026.
[6] Lluis Eriksson.
Non-commutative quantum
preprint
ARR-2026-5XW1JR6MZP9X98SA,
ARR-2026-5XW1JR6MZP9X98SA/, 2026.

kinetic proofreading.
AIRR
https://airr.science/papers/

[7] Lluis Eriksson.
Quantum chemical reaction network theory.
AIRR
preprint
ARR-2026-0F7TWRXXRA9NNBTB,
https://airr.science/papers/
ARR-2026-0F7TWRXXRA9NNBTB/, 2026.
[8] Lluis Eriksson.
Non-commutative quantum allostery and ultrasensitive biosensing.
AIRR preprint ARR-2026-03G9K9YB7G9F1APW, https://airr.science/papers/
ARR-2026-03G9K9YB7G9F1APW/, 2026.
[9] Lluis
Eriksson.
Non-commutative
quantum
morphogenesis.
AIRR
preprint
ARR-2026-4ZTB1WN1HX9JST5G,
https://airr.science/papers/
ARR-2026-4ZTB1WN1HX9JST5G/, 2026.
[10] Lluis Eriksson.
Non-commutative quantum
preprint
ARR-2026-4AVJK8AD7995J9QP,
ARR-2026-4AVJK8AD7995J9QP/, 2026.

biological clocks.
AIRR
https://airr.science/papers/

[11] Lluis Eriksson. Non-commutative quantum molecular motors: Load-assisted acceleration, sub-to-super-poissonian bunching transitions, and dephasing-widened Pietzonka–Seifert
breaking. AIRR preprint ARR-2026-4899RBAM2J9CPTJD, https://airr.science/papers/
ARR-2026-4899RBAM2J9CPTJD/, 2026.
[12] Søren Gammelmark and Klaus Mølmer. Fisher information and the quantum Cramér–Rao
sensitivity limit of continuous measurements. Physical Review Letters, 112(17):170401, 2014.
[13] Samuel L. Braunstein and Carlton M. Caves. Statistical distance and the geometry of quantum states. Physical Review Letters, 72(22):3439–3443, 1994.

15


[14] Mankei Tsang. Quantum metrology with open dynamical systems. New Journal of Physics,
15(7):073005, 2013.
[15] Katarzyna Macieszczak, Mădălin Guţă, Igor Lesanovsky, and Juan P. Garrahan. Dynamical phase transitions as a resource for quantum enhanced metrology. Physical Review A,
93(2):022103, 2016.
[16] Alexander Holm Kiilerich and Klaus Mølmer. Bayesian parameter estimation by continuous
homodyne detection. Physical Review A, 94(3):032103, 2016.
[17] Francesco Albarelli, Matteo A. C. Rossi, Dario Tamascelli, and Marco G. Genoni. Restoring
Heisenberg scaling in noisy quantum metrology by monitoring the environment. Quantum,
2:110, 2018.
[18] Martin B. Plenio and Susana F. Huelga. Dephasing-assisted transport: quantum networks
and biomolecules. New Journal of Physics, 10(11):113019, 2008.
[19] Patrick Rebentrost, Masoud Mohseni, Ivan Kassal, Seth Lloyd, and Alán Aspuru-Guzik.
Environment-assisted quantum transport. New Journal of Physics, 11(3):033003, 2009.
[20] B. M. Escher, R. L. de Matos Filho, and L. Davidovich. General framework for estimating the
ultimate precision limit in noisy quantum-enhanced metrology. Nature Physics, 7(5):406–411,
2011.
[21] Rafał Demkowicz-Dobrzański, Jan Kołodyński, and Mădălin Guţă. The elusive Heisenberg
limit in quantum-enhanced metrology. Nature Communications, 3:1063, 2012.
[22] Amikam Levy and Ronnie Kosloff. The local approach to quantum transport may violate
the second law of thermodynamics. Europhysics Letters, 107(2):20004, 2014.
[23] Gabriele De Chiara, Gabriel Landi, Adam Hewgill, Brendan Reid, Alessandro Ferraro, Augusto J. Roncaglia, and Mauro Antezza. Reconciliation of quantum local master equations
with thermodynamics. New Journal of Physics, 20(11):113024, 2018.
[24] Vittorio Gorini, Andrzej Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[25] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.

16
