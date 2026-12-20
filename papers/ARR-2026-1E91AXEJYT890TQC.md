# Mito-Polaritons Meet the Resource Boundary: Exact Hopfield A^2 Invariants, Thermodynamic Maintenance Horizons, and Constructive Lean 4 Certificates for the 71-THz Mitochondrial Quantum State

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1E91AXEJYT890TQC/](https://airr.science/papers/ARR-2026-1E91AXEJYT890TQC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1E91AXEJYT890TQC/ARR-2026-1E91AXEJYT890TQC-v2.pdf](https://airr.science/papers/ARR-2026-1E91AXEJYT890TQC/ARR-2026-1E91AXEJYT890TQC-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1E91AXEJYT890TQC` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** mito-polariton, mitochondria, Hopfield A^2, ultrastrong coupling, resource boundary, quantum thermodynamics, Lean 4, zero-float certificates
- **AIRR-RATING-1.4 Screening:** 5.57/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261e91axejyt890tqc.v2](https://n2t.net/ark:/77985/a1arr20261e91axejyt890tqc.v2)

## How to Cite

> Lluis Eriksson (2026). Mito-Polaritons Meet the Resource Boundary: Exact Hopfield A^2 Invariants, Thermodynamic Maintenance Horizons, and Constructive Lean 4 Certificates for the 71-THz Mitochondrial Quantum State. AIRR.SCIENCE, ARR-2026-1E91AXEJYT890TQC (v2). https://airr.science/papers/ARR-2026-1E91AXEJYT890TQC/

```bibtex
@article{arr_2026_1e91axejyt890tqc,
  author  = {Lluis Eriksson},
  title   = {{Mito-Polaritons Meet the Resource Boundary: Exact Hopfield A^2 Invariants, Thermodynamic Maintenance Horizons, and Constructive Lean 4 Certificates for the 71-THz Mitochondrial Quantum State}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1E91AXEJYT890TQC (v2)},
  url     = {https://airr.science/papers/ARR-2026-1E91AXEJYT890TQC/},
}
```

## Abstract

Upgrades ARR-2026-1E91AXEJYT890TQC v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/MitoPolaritonHopfieldCert.lean, 42/42 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_mito_hopfield_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-1E91AXEJYT890TQC v2 · arr:version:8f60fa4f-b0d6-484b-a381-84b9ccd555cd

Mito-Polaritons Meet the Resource Boundary: Exact
Hopfield A2 Invariants, Thermodynamic Maintenance
Horizons, and Constructive Lean 4 Certificates for the
71-THz Mitochondrial Quantum State
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

09 December 2026

Abstract
We present a self-contained mathematical-physics and open-quantum-system audit of the
71.0-THz mitochondrial cristae “mito-polariton” model proposed by Yang, Gu, and Song
(bioRxiv:10.64898/2026.09.10.750628v1, Sep. 2026; unrefereed), paired with a standalone
zero-import Lean 4.36.0 formalization (42 constructive theorems, 0 sorry, 0 Classical.choice,
0 Lean.ofReduceBool) and an AST-audited zero-floating-point Python verification suite
(AST_AUDIT = (0, 0, 0), 16/16 exact rational interval certificates, 9/9 side-effect-free pytest
tests). Five self-contained results establish sharp spectroscopic, thermodynamic, open-system,
and electrodynamic boundaries: (i) Exact Off-Resonant Hopfield A2 Secular Theory &
Detuning Manifold: Direct 4 × 4 symplectic diagonalization of the Coulomb-gauge Hamiltonian
HC = ωc a† a + ω0 b† b + ig(a + a† )(b − b† ) + D(a + a† )2 yields the exact off-resonant secular
equation λ2 − (ωc2 + ω02 + 4Dωc )λ + ωc2 ω02 + 4ωc ω0 (Dω0 − g 2 ) = 0, whose Thomas–Reiche–Kuhn
(TRK, f = 1, D = g 2 /ω0 ) linear coefficient carries the off-resonant factor 4g 2 (ωc /ω0 ) (correcting
naive 4g 2 off resonance). At strict resonance (ωc = ω0 = 87 THz, f = 1) with ν− = 71 THz,
coupling enters the ultrastrong regime (η = g/ω0 = 1264/6177 ≈ 0.2046 > 1/5) and forces
Hop
ν+
= 7569/71 ≈ 106.6056 THz (+3.6056 THz above RWA’s 103 THz). However, along the
exact 2D detuning manifold ν+ (ωc ) = ωc ω0 /ν− , a 3.4% cavity red-detuning (ωc = 84 THz)
shifts ν+ = 7308/71 ≈√102.93 THz; combined with physical mass-doubling CD2 scaling
(m → 2m =⇒ ω0 → ω0 / 2, D → D/2, g → g/23/4 , yielding ν− ≈ 57.41 THz) and D2 O O–D
proximity (∼ 74.9 THz, only +3.9 THz above MP− ), spectroscopic tests must jointly determine
(ωc , ω0 , g, D). (ii) Self-Contained 310 K Maintenance Horizons & Three-Regime
Dichotomy: From Spohn’s entropy production, energy-pinching orthogonality, and Lindblad–
Uhlmann data processing under Davies covariance [L, ∆] = 0, we prove self-contained maintenance
power lower bounds separating both off-diagonal coherence loss and diagonal non-equilibrium
population dissipation. This partitions hypotheses into Regime Ia (passive Gibbs equilibrium
ρ = σ, zero maintenance power), Regime Ib (driven diagonal population C∆ = 0, n− = 1, requiring
Ẇpop ≥ 10.30 kB T γ1 and T1 ≳ 5.3 µs), and Regime II (active coherence C∆ ≥ 1 nat, requiring
κ↓ ≲ 1.94 × 106 s−1 , T2 ≳ 0.52 µs, 5.15 × 105 × below bulk-water dephasing), together with exact
310 K GNS-vs.-KMS inner-product ratios (cosh(βℏ∆ω/2) ≈ 7.90 for MP− ↔ MP+ and 121.85
for |0⟩ ↔ |MP− ⟩) and a parametric κ0 ∈ [103 , 1012 ] s−1 sensitivity sweep. (iii) Exact 4 × 4
Bogoliubov Weights & 310 K Dressed-Basis KMS Master Equation: Exact Bogoliubov
Coul
diagonalization proves |ub,− |2 = 542967/895310 ≈ 0.60646 > wmat
= 7569/12610 ≈ 0.60024,
†
while bare-basis local dephasing D[bj bj ] violates KMS detailed balance and spuriously pumps
64
the squeezed ground state |GS⟩ at exact rate NN−1 6177
γloc . Passing to the physically valid
310 K dressed-basis KMS master equation eliminates elastic ω = 0 MP− → D scattering
identically and suppresses inelastic uphill scattering (∆ω = 16 THz) by the exact Bose–Einstein
factor nth (16 THz) ≈ 0.09169 (10.91× thermal suppression, Γ↓ /Γ↑ = eβℏ∆ω ≈ 11.91), while
retaining zero 1/N collective protection as N → ∞. (iv) First-Principles 2 × 2 Abeles
Subwavelength No-Go Theorem for Cristae: Using exact unimodular 2 × 2 optical transfer
matrices and operator-norm submultiplicativity, we prove a non-asymptotic rational transmittance

1


floor |TS |2 ≥ 4RS2 /(RS2 + 1)2 valid for every inter-crista spacing d2 , yielding |T5 |2 > 0.99993
and |T9 |2 > 0.99977 for physiological lipid bilayers (d1 = 5 nm) and |T9 |2 > 0.9348 > 0.90
even at extreme contrast (n1 = 2.0, n2 = 1.33, d1 = 15 nm, 110 THz), ruling out passive
subwavelength Bragg stopbands (r ≤ 10−3 ) across S = 5–9 cristae. (v) Revised Experimental
Falsification Matrix: We deliver a confounder-audited four-test protocol (2D-IR photon echo T2
vs. inhomogeneous T2∗ , harmonic linear-Stark vanishing requiring anharmonicity/∆α, CD2 /D2 O
joint spectroscopy, and uncoupler-controlled metabolic perturbation).

1

Introduction, Scope, and Summary of Version 2 Improvements

In September 2026, Yang, Gu, and Song [15] reported mid-infrared spectroscopic signatures of a
71.0-THz (2368 cm−1 ) mode observed in intact living cells and structurally preserved mitochondria,
absent upon cristae disruption or dehydration, and modeled it as a collective lipid CH2 vibrational
polariton (“mito-polariton”) arising from coupling between bare CH2 stretches (ω0 ≈ 87 THz) and
cristae-confined infrared electromagnetic modes, accompanied by an inferred symmetric rotatingwave-approximation (RWA) upper branch at 103 THz and reported ∼ 10% ATP modulation under
resonant irradiation.
Epistemic scope and independence. We maintain two strict methodological boundaries throughout this paper. First, [15] is an unrefereed bioRxiv preprint whose experimental claims await independent replication; we neither endorse nor assume its biological conclusions, but instead treat its
quantitative Hamiltonian and biophysical parameter regime as a target for exact algebraic, openquantum-system, and electrodynamic auditing. Second, unlike Version 1 of this record, Version 2 is
100% self-contained: every thermodynamic inequality, KMS master-equation rate, Bogoliubov
identity, GNS-vs.-KMS norm comparison, and electrodynamic transfer-matrix no-go theorem is
derived completely from first principles inside this manuscript using only peer-reviewed foundational
results [9, 8, 11, 12, 14, 13, 2, 1, 5, 6, 7, 3, 4, 10].
Substantive upgrades in Version 2. Version 2 completely resolves all technical limitations
identified in Version 1:
(1) Exact off-resonant Hopfield secular theory and CD2 /D2 O physics (Section 2): derives the exact
off-resonant 4Dωc linear coefficient from the 4 × 4 symplectic equations of motion (correcting
Version 1’s off-resonant 4g 2 errors in C03/C04), states ωc = ω0 and f = 1 hypotheses explicitly,
maps the 2D detuning degeneracy ν+ (ωc ) = ωc ω0 /ν− , implements physically consistent massdoubling isotope scaling (g ∝ m−3/4 , D ∝ m−1 ), reconciles Figure 1a/1b RWA labeling, and
audits D2 O O–D overlap (∼ 74.9 THz).
(2) Self-contained three-regime maintenance thermodynamics and GNS-vs.-KMS separation (Section 3): proves Ẇmaint ≥ kB T (Σ̇diag + Ċ∆,loss ) self-contained, closes the diagonal non-equilibrium
population gap (Regime Ib vs. passive Gibbs Regime Ia vs. active coherence Regime II), quantifies exact 310 K GNS-vs.-KMS inner-product ratios, specifies O explicitly in C09 and all collar
parameters in C12, and performs a parametric κ0 ∈ [103 , 1012 ] s−1 sensitivity sweep.
(3) Exact Bogoliubov dark-mode matrix elements and 310 K dressed-basis KMS master equation
Coul discrepancy, proves unphysical ground-state pumping by
(Section 4): fixes the |ub,− |2 vs. wmat
†
bare D[bj bj ], withdraws the invalid universal > γloc /4 bare-basis floor at 310 K, and derives the
exact KMS-respecting dressed-polariton uphill (10.91× Bose–Einstein suppressed) and downhill
rates.
(4) First-principles 2 × 2 Abeles subwavelength transfer-matrix no-go theorem (Section 5): replaces
Version 1’s synthetic crista-filter parameters (C15–C16) with a non-asymptotic electrodynamic
proof that S = 5–9 subwavelength cristae maintain passive mid-IR transmittance |TS |2 > 0.90
for every spacing d2 .

2


(5) Confounder-audited falsification matrix and expanded 42-theorem Lean 4.36.0 kernel (Sections 6–
7): separates homogeneous T2 from inhomogeneous T2∗ , proves harmonic linear-Stark vanishing
for |0⟩ ↔ |MP− ⟩, audits slow ms–s non-Markovian drift and oligomycin confounding, states an
explicit Formalization Boundary, and upgrades the standalone Lean 4.36.0 kernel from 18 to 42
substantive zero-Classical.choice theorems.

2

Exact Off-Resonant Hopfield A2 Secular Theory, Detuning Manifold, and Isotope Scaling

Consider a single confined mid-infrared cavity mode a of bare frequency ωc > 0 coupled in the
Coulomb gauge to a collective bright bosonic CH2 vibrational mode b of bare frequency ω0 > 0 with
vacuum Rabi coupling g ≥ 0 and diamagnetic A2 strength D ≥ 0 (ℏ = 1 in frequency units):
HC = ωc a† a + ω0 b† b + ig(a + a† )(b − b† ) + D(a + a† )2 ,

(1)

with canonical bosonic commutators [a, a† ] = [b, b† ] = 1 and [a, b] = [a, b† ] = 0 [9, 7, 4]. By the
Thomas–Reiche–Kuhn (TRK) oscillator-strength sum rule for a single dipole-active harmonic band
saturating oscillator strength f = 1, gauge invariance fixes D = f g 2 /ω0 = g 2 /ω0 [12, 10].
Theorem 2.1 (Exact Off-Resonant 4 × 4 Hopfield Secular Equation and Non-Collapse). For arbitrary
ωc , ω0 > 0 and g, D ∈ R:
(i) In the bosonic operator basis v = (a, b, a† , b† )⊤ , the Heisenberg commutator [v, HC ] = M v is
governed by the 4 × 4 symplectic dynamical matrix M , which is similar via the unitary diagonal
matrix U = diag(1, i, 1, −i) to the purely real matrix
ωc + 2D −g
2D
−g
 −g
ω0
−g
0 


Mreal = U −1 M U = 
.
 −2D
g −(ωc + 2D)
g 
g
0
g
−ω0




(2)

Equivalently, in real canonical quadratures q = (xa , pa , xb , pb )⊤ , q̇ = Kquad q has characteristic
polynomial det(sI4 − Kquad ) = det(isI4 − Mreal ), and direct 4 × 4 cofactor expansion yields
det(νI4 − Mreal ) = ν 4 − ωc2 + ω02 + 4Dωc ν 2 + ωc2 ω02 + 4ωc ω0 (Dω0 − g 2 ).


(3)

(ii) Under the TRK sum rule (f = 1, D = g 2 /ω0 ), setting λ = ν 2 , Eq. (3) reduces exactly to


PTRK (λ) = λ2 − ωc2 + ω02 + 4g 2

ωc
λ + ωc2 ω02 = 0,
ω0


(4)

whose discriminant satisfies the exact sum-of-squares identity
∆TRK = (ωc2 − ω02 )2 + 8g 2

ωc 2
ω2
(ωc + ω02 ) + 16g 4 c2 ≥ 0,
ω0
ω0

(5)

guaranteeing strictly positive real polariton roots 0 < ν− < min(ωc , ω0 ) ≤ max(ωc , ω0 ) < ν+ for
all g > 0 (no superradiant instability at any detuning) and exact Vieta product ν+ ν− = ωc ω0 .
(iii) Resonant specialization (ωc = ω0 and f = 1): Only when both ωc = ω0 and D = g 2 /ω0 hold
simultaneously does Eq. (4) simplify to λ2 − (2ω02 + 4g 2 )λ + ω04 = 0, giving the resonant invariants
ν+ ν− = ω02 and ν+ − ν− = 2g.
Proof. Computing canonical commutators from (1) directly gives [a, HC ] = (ωc + 2D)a + igb +
2Da† − igb† , [b, HC ] = −iga + ω0 b − iga† , [a† , HC ] = −2Da − igb − (ωc + 2D)a† + igb† , and
[b† , HC ] = −iga − iga† − ω0 b† . Conjugating by U = diag(1, i, 1, −i) removes all factors of i and
3


produces (2). Expanding det(νI4 − Mreal ) along the first row into its four 3 × 3 cofactors (with
p := ωc + 2D) gives
C00 = (ν 2 − ω02 )(ν + p) + 2g 2 ω0 ,
C02 = −2D(ν

2

C01 = g(ν + ω0 )(ν + ωc ),

− ω02 ) − 2g 2 ω0 ,

C03 = −g(ν − ω0 )(ν + ωc ),

and assembling (ν − p)C00 − gC01 − 2DC02 − gC03 cancels all odd powers of ν identically and yields (3)
(mechanized directly in Lean 4.36.0 via the two 4 × 4 determinant theorems, Theorems 1–2 of Table 2).
Setting D = g 2 /ω0 annihilates 4ωc ω0 (Dω0 − g 2 ) and replaces 4Dωc by 4g 2 (ωc /ω0 ), yielding (4) (Lean
Theorem 3). Expanding the discriminant gives (5), which is manifestly nonnegative for ωc , ω0 > 0
2 + ν 2 − 2ν ν = (2ω 2 + 4g 2 ) − 2ω 2 = 4g 2 , proving
(Lean Theorem 4). At ωc = ω0 , (ν+ − ν− )2 = ν+
+ −
−
0
0
ν+ − ν− = 2g (Lean Theorem 5).
Remark 2.2 (Off-resonant 4Dωc correction vs. Version 1). Notice that in (4) the diamagnetic shift
in the linear coefficient is 4Dωc = 4g 2 (ωc /ω0 ), not 4g 2 , whenever ωc ̸= ω0 . (The alternative textbook
2
2
2
2 2
convention writing λ2 −(ω
frequency Ω2P = Dωc = g 2 ωc /ω0
p c +ω0 +4ΩP )λ+ωc ω0 = 0 defines the plasma
2
with coupling g = ΩP ω0 /ωc .) Version 1 inadvertently used 4g in off-resonant benchmarks C03
and C04; both are corrected exactly below.
Theorem 2.3 (Resonant +3.61 THz TRK Shift and 2D Cavity-Detuning Degeneracy). Fix ω0 =
87 THz, observed lower polariton ν− = 71 THz, and TRK sum rule D = g 2 /ω0 (f = 1).
(i) Strict resonance (ωc = ω0 = 87 THz, Certificate C01): The exact upper polariton frequency,
RWA = 2ω − ν = 103 THz, coupling g, and normalized
blue-shift over the naive RWA branch ν+
0
−
coupling η = g/ω0 are
256
≈ +3.6056 THz,
71
1264
1
η=
≈ 0.20463 > .
6177
5

7569
≈ 106.6056 THz,
71
1264
g=
≈ 17.8028 THz,
71

Hop
ν+
− 103 =

Hop
ν+
=

(6)

(ii) 2D cavity-detuning manifold (ωc ̸= ω0 ): For any bare cavity frequency ωc > ν− , solving (4) with
fixed (ω0 , ν− ) enforces the exact manifold
ωc ω0
ν+ (ωc ) =
,
ν−

1
g(ωc ) =
2ν−

r

ω0 2
2 )(ω 2 − ν 2 ).
(ω − ν−
−
0
ωc c

(7)

In particular, a modest −3.4% cavity red-detuning to ωc = 84 THz yields ν+ (84) = 84×87
=
71
7308
71 ≈ 102.9296 THz (with g ≈ 16.1755 THz, η ≈ 0.1859), mimicking naive RWA’s 103 THz
within 0.07 THz. Consequently, observing a single upper-polariton frequency near 103 THz or
106.6 THz cannot separate Hopfield A2 from RWA unless (ωc , ω0 , g, D) are jointly constrained
(e.g., via coupled CD2 deuteration and cavity dispersion).
Proof. Part (i) follows directly from Theorem 2.1(iii): ν+ = 872 /71 = 7569/71, 2g = 7569/71 − 71 =
2528/71, and η = 1264/(71 × 87) = 1264/6177 (Lean Theorem 7). For part (ii), Vieta’s product in (4)
2 ) = 0 isolates 4g 2 (ω /ω )ν 2 = ν 4 −(ω 2 +ω 2 )ν 2 +ω 2 ω 2 =
gives ν+ ν− = ωc ω0 , and evaluating PTRK (ν−
c
0 −
−
c
c 0
0 −
2 )(ω 2 − ν 2 ), yielding (7) (Lean Theorem 6).
(ωc2 − ν−
−
0
Proposition 2.4 (Physical Mass-Doubling CD2 Isotope Scaling vs. Fixed-g Off-Resonant Bounds).
Under complete CH2 → CD2 lipid deuteration, the reduced vibrational mass doubles (m → 2m) at
fixed harmonic force constant k and effective
charge q. In the Coulomb-gauge Hamiltonian (1),
√
the bare frequency scales as ω0′ = ω0 / 2 ∈ (61.5182, 61.5183) THz, the diamagnetic coefficient
√
D ∝ q 2 A20 /(2mℏ) scales as D′ = D/2, and the A·p coupling g ∝ (qA0 /m) mω0 ∝ m−3/4 scales
as g ′ = g/23/4 ∈ (10.5856,
10.5857) THz (from gH = 1264/71 THz), preserving the TRK identity
√
′
′
2
D ω0 = (D/2)(ω0 / 2) = g /23/2 = (g ′ )2 identically. Keeping ωc = 87 THz fixed, exact off-resonant
root certification of (4) yields:
4


(b) 2D Cavity-Detuning Degeneracy & D2O Confounders

(a) Resonant Hopfield TRK vs. RWA Branches
114

120
+
MPHop
= 106.61

112

RWA(ηHop)=104.80

100

Upper polariton ν + (ωc) (THz)

Polariton frequency (THz)

110

RWA(ν − = 71)=103.0

90

80
C01: ν − = 71.0

70
Hopfield A

2

TRK (ν + ν − = ω02)

Note: D2O O--D ( ∼ 74.9 THz)
sits only +3.9 THz above MP − (71 THz)

110
108
106

ωc = 84 THz (−3.4%)
ν + = 102.93 THz!

104
102
TRK manifold ν + (ωc) = ωcω0/71

100

RWA (ω0 ± g at same η)

Naive RWA ν RWA
= 103.0 THz
+

USC threshold (η = 0.1)

60

0.00

0.05

0.10

0.15

Resonant TRK (ωc = 87): 106.61 THz

98

Naive RWA matched to ν − = 71 (g = 16, ν + = 103)

0.20

0.25

Amide-A / residual HOD ( ∼ 98--100 THz)

82

Normalized coupling η = g/ω0 (at ωc = ω0 = 87 THz)

Resonant ωc = 87
ν + = 106.61 THz

84

86

88

90

92

Bare cavity frequency ωc (THz), fixed ν − = 71, ω0 = 87 THz

Figure 1: Exact Hopfield A2 Spectrum, Aligned RWA Comparison, and 2D CavityDetuning Manifold. (a) Resonant (ωc = ω0 = 87 THz) Hopfield TRK branches (ν+ ν− = ω02 , solid
navy) vs. RWA (ω0 ± g, dashed crimson) across η = g/ω0 , explicitly distinguishing RWA evaluated at
ηHop = 0.2046 (ω0 + gHop ≈ 104.80 THz, crimson square) from naive RWA matched to ν− = 71 THz
RWA = 103.00 THz, amber triangle), eliminating Version 1’s Fig. 1a/1b labeling
(gRWA = 16 THz, ν+
mismatch. (b) Exact 2D TRK detuning manifold ν+ (ωc ) = ωc ω0 /71 illustrating how a −3.4% reddetuning (ωc = 84 THz) mimics 103 THz (ν+ = 102.93 THz), alongside amide-A/HOD (98–100 THz)
and D2 O O–D (74.9 THz) confounders.
• Physical mass-scaled CD2 (C03a):
(93.2294, 93.2295) THz.

CD2 ,ms
ν−

CD2 ,ms
∈ (57.4077, 57.4078) THz and ν+

∈

• Fixed-g control (C03b, ωc = 87, ω0 = 61.5, g = 15, D = 150/41 THz): ν− ∈ (54.4349, 54.4350) THz
and ν+ ∈ (98.2917, 98.2918) THz (fixing Version 1’s 56.06 THz).
• Detuned USC benchmark (C04, ωc = 90, ω0 = 87, g = 18, D = 108/29 THz): ν− ∈
(72.0047, 72.0048) THz and ν+ ∈ (108.7428, 108.7429) THz (fixing Version 1’s 72.25 THz).
(The idealized heavy-carbon limit m → 2m provides a clean harmonic benchmark; realistic C–H/C–D
reduced-mass scaling µCD /µCH ≈ 13/7 ≈ 1.857 shifts bare ω0′ upward to ∼ 63.8 THz, which (4)
accommodates directly.)
Spectroscopic confounder audit for D2 O substitution. Substituting D2 O shifts liquid water’s broad O–H stretching band (∼ 102 THz) down to the O–D stretching band at ∼ 74.9 THz
(2500 cm−1 ), opening transmission across 100–110 THz. However, three experimental confounders
must be controlled explicitly (Lean Theorem 12): (1) the D2 O O–D band at 74.9 THz lies only
+3.9 THz above the 71 THz MP− mode itself, potentially introducing resonant dielectric loss and
dispersive refractive-index shifts n(ω) near 71 THz that detune ωc ; (2) residual HOD and protein
amide-A bands (∼ 98–100 THz) flank the lower edge of the 100–110 THz window; and (3) intrinsic
CH2 vibrational linewidths (∼ 0.5–1.0 THz) require full complex-dielectric line-shape fitting across
H2 O/D2 O and CH2 /CD2 isotopologue pairs rather than peak-picking alone.

3

Self-Contained Thermodynamic Maintenance Horizons, ThreeRegime Dichotomy, and GNS-vs.-KMS Norm Separation

To establish bioenergetic feasibility bounds without external reliance on unrefereed preprints, we prove
the complete open-system maintenance inequality directly from Davies [8], Lindblad–Uhlmann [11, 14],
and Spohn–Alicki [13, 2].
5


Let H be a finite-dimensional Hilbert space (truncating bosonic polariton manifolds at energy
P
cutoff Emax ≫ kB T ), with Hamiltonian H = k Ek Πk (Πk orthogonal spectral projections), Gibbs
P
state σ = e−βH /Z (β = (kB T )−1 ), and energy-pinching map ∆[ρ] := k Πk ρΠk . Define the
quantum relative entropy D(ρ∥τ ) := Tr(ρ(ln ρ − ln τ )) (in nats), the non-equilibrium free energy
F (ρ) := Tr(Hρ) − kB T S(ρ) = F (σ) + kB T D(ρ∥σ), and the relative entropy of coherence C∆ (ρ) :=
D(ρ∥∆[ρ]) = S(∆[ρ]) − S(ρ) ≥ 0.
Theorem 3.1 (Self-Contained Pythagorean Maintenance Power Bound). Let L be a Markovian Davies
generator on H with thermal fixed point L(σ) = 0 and energy-covariance [L, ∆] = 0, and let an external
metabolic control Lctrl maintain a full-rank steady state ρ > 0 (or supp(L(ρ)) ⊆ supp(ρ)) satisfying
d
L(ρ) + Lctrl (ρ) = 0. Define the bath entropy-production rate Σ̇bath (ρ) := − dt
D(etL (ρ)∥σ) and
+
t=0
d
tL
ctrl
minimal external free-energy input power Ẇmaint (ρ) := dt
F (e
(ρ)). Then:
t=0+

(i) Steady-state free-energy balance: Ẇmaint (ρ) = kB T Σ̇bath (ρ) ≥ 0.
(ii) Exact nonnegative Pythagorean decomposition:
Σ̇bath (ρ) = Σ̇diag (∆[ρ]) + Ċ∆,loss (ρ),
d
where Σ̇diag (∆[ρ]) := − dt

t=0+

Σ̇diag (∆[ρ]) ≥ 0,

Ċ∆,loss (ρ) ≥ 0,

d
D(etL (∆[ρ])∥σ) and Ċ∆,loss (ρ) := − dt

t=0+

(8)

C∆ (etL (ρ)).

(iii) Simultaneous coherence and population floors: Whenever Ċ∆,loss (ρ) ≥ κ↓ C∆ (ρ) with C∆ (ρ) ≥
C0 ≥ 0,
Ẇmaint (ρ) ≥ kB T Σ̇diag (∆[ρ]) + kB T κ↓ C0 ≥ max kB T Σ̇diag (∆[ρ]), kB T κ↓ C0 .


(9)

d
d
Proof. At steady state, dt
F (ρ) = 0 implies Ẇmaint (ρ) = − dt

F (etL (ρ)) = kB T Σ̇bath (ρ). Because
t=0+
etL is completely positive and trace-preserving (CPTP) with etL (σ) = σ, the Lindblad–Uhlmann data-

processing inequality [11, 14] yields D(etL (ρ)∥σ) ≤ D(ρ∥σ) for all t ≥ 0, hence Σ̇bath (ρ) ≥ 0 [13]. Since
∆[σ] = σ, Tr(ρ ln σ) = Tr(∆[ρ] ln σ) and Tr(ρ ln ∆[ρ]) = Tr(∆[ρ] ln ∆[ρ]), yielding the exact algebraic
identity D(ρ∥σ) = D(∆[ρ]∥σ) + C∆ (ρ) for every state ρ. Evaluating along ρt = etL (ρ) and invoking
Davies covariance ∆[ρt ] = etL (∆[ρ]) gives: (a) D(∆[ρt ]∥σ) = D(etL (∆[ρ])∥etL (σ)) ≤ D(∆[ρ]∥σ) by
data processing, hence Σ̇diag (∆[ρ]) ≥ 0; and (b) C∆ (ρt ) = D(etL (ρ)∥etL (∆[ρ])) ≤ D(ρ∥∆[ρ]) = C∆ (ρ)
again by data processing, hence Ċ∆,loss (ρ) ≥ 0. Differentiating D(ρt ∥σ) = D(∆[ρt ]∥σ) + C∆ (ρt ) at
t = 0+ establishes (8), and (9) follows immediately (Lean Theorem 27).

Theorem 3.2 (Diagonal Non-Equilibrium Population Dissipation and Three-Regime Classification
at 310 K). Consider a lower-polariton mode MP− (ν− = 71 THz) coupled to a thermal bath at
T = 310 K via a KMS-detailed-balanced amplitude-damping Davies generator Lamp (ρ) = γ1 (1 +
†
nth )D[γ− ](ρ) + γ1 nth D[γ−
](ρ), where nth (ν− ) = (eβhν− − 1)−1 ≈ 1.6839 × 10−5 (βhν− ≈ 10.9918).
(i) For any energy-diagonal steady state ρ = ∆[ρ] (C∆ (ρ) = 0) with mean occupation n− =
†
Tr(γ−
γ− ρ) > nth (ν− ), the heat power dissipated into the bath is
Q̇pop = − Tr(HLamp (ρ)) = γ1 hν− n− − nth (ν− ) > 0,


(10)

and for a diagonal thermal-like occupation distribution at mean n− > nth , the exact diagonal
free-energy dissipation rate is
n− (1 + nth )
kB T Σ̇diag (ρ) = γ1 kB T n− − nth ln
nth (1 + n− )


> 0.

(11)

In particular, maintaining even a single incoherent non-thermal polariton (C∆ = 0, n− = 1)
requires Q̇pop ≈ 10.992 kB T γ1 and kB T Σ̇diag ≈ (10.9918 − ln 2)kB T γ1 ≈ 10.2985 kB T γ1 .

6


(ii) Using exact SI 2019 constants (h, kB , e, NA ) at T = 310 K (kB T ≈ 26.7137 meV, kB T /h ≈
6.4594 THz, ∆GATP = 50 kJ/mol ≈ 518.21 meV ≈ 19.3988 kB T ), allocating a whole mitochondrion’s ATP flux RATP = 105 s−1 provides a hard ceiling Pmito /(kB T ) ∈ (1.93987 × 106 , 1.93988 ×
106 ) s−1 , partitioning physical hypotheses into three sharply separated regimes:
• Regime Ia (Passive Gibbs Vacuum-Dressed Polariton, C05): ρ = σ (C∆ = 0 and
n− = nth ). Both Σ̇diag = 0 and Ċ∆,loss = 0, so Ẇmaint = 0. Metabolic energy maintains
membrane architecture, not polariton non-equilibrium.
• Regime Ib (Incoherent Non-Equilibrium Population, C07): C∆ = 0 with n− ∼ 1.
By (11), staying within Pmito requires γ1 ≤ 1.8837 × 105 s−1 (T1 ≳ 5.31 µs).
• Regime II (Active Non-Equilibrium Off-Diagonal Coherence, C06–C07): C∆ ≥ 1 nat.
Bulk-water picosecond dephasing (κbulk = 1012 s−1 ) exceeds Pmito by 5.155 × 105 ×; feasibility
requires κ↓ ≲ 1.94 × 106 s−1 (homogeneous T2 ≳ 0.52 µs).
†
Proof. Direct evaluation of Tr(γ−
γ− Lamp (ρ)) = −γ1 (n− − nth ) yields (10). For a geometric diagonal
k
state pk = (1 − r)r with r = n− /(1 + n− ) and Gibbs ratio rth = e−βhν− = nth /(1 + nth ),
ln(pk /σk ) = const + k ln(r/rth ), so − Tr(Lamp (ρ)(ln ρ − ln σ)) = γ1 (n− − nth ) ln(r/rth ), proving (11)
(Lean Theorems 26 and 28). Note further that two 71-THz photons carry 2hν− ≈ 21.984 kB T ≈
1.1332 ∆GATP > ∆GATP , and periodic endpoint refresh (M W0 over horizon T ) cannot emulate
continuous holding (T kB T κ0 C0 ; Lean Theorem 29, proved strictly over N).

Proposition 3.3 (Exact GNS vs. KMS Inner-Product Separation and Davies ω = 0 Floor). Let
P
P
σ = k σk |k⟩⟨k| (σk > 0) be a Gibbs state, and for an observable O = j,k ojk |j⟩⟨k| compare the
P
GNS inner product ⟨O, O⟩GNS = Tr(σO† O) = j,k σk |ojk |2 with the KMS inner product ⟨O, O⟩KMS =
P √
Tr(σ 1/2 O† σ 1/2 O) = j,k σj σk |ojk |2 .
(i) For a pure-dephasing (ω = 0) Davies generator L(0)∗ (O) = − γ20 [S (0) , [S (0) , O]] with diagonal
(0)

(0)

S (0) = diag(s1 , s2 ), the Dirichlet forms EGNS (O) = γ20 ⟨[S (0) , O], [S (0) , O]⟩GNS and EKMS (O) =
γ0
(0)
(0)
(0)
2 ⟨[S , O], [S , O]⟩KMS share the exact vanishing kernel [S , O] = 0 (s1 = s2 , Certificate C10)
and agree identically on σ = I/2, where O = σx = |1⟩⟨2| + |2⟩⟨1| gives E (0) (σx ) = γ20 (s1 − s2 )2
(2 × 106 s−1 for s− = 3/2, s+ = −1/2, γ0 = 106 s−1 , Certificate C09a), whereas O = |1⟩⟨2| gives
half that value (E (0) (|1⟩⟨2|) = γ40 (s1 − s2 )2 = 106 s−1 , C09b).
(ii) On any non-degenerate Gibbs transition pair (E2 − E1 = h∆ν > 0, σ2 /σ1 = e−βh∆ν ), the two
norms separate quantitatively on O = σx by the exact factor
⟨σx , σx ⟩GNS
σ1 + σ2
βh∆ν
= √
= cosh
⟨σx , σx ⟩KMS
2 σ1 σ2
2


> 1.

(12)

At T = 310 K, this yields σ(MP+ )/σ(MP− ) ≈ 4.037 × 10−3 with GNS/KMS ≈ 7.901 (∆ν =
2528/71 THz), and σ(MP− )/σ(0) ≈ 1.684 × 10−5 with GNS/KMS ≈ 121.85 (∆ν = 71 THz).
Proof. Direct matrix multiplication gives [S (0) , σx ] = (s1 − s2 )(|1⟩⟨2| − |2⟩⟨1|) and [S (0) , |1⟩⟨2|] =
√
(s1 − s2 )|1⟩⟨2| (Lean Theorem 30). Evaluating Tr(σσx2 ) = σ1 + σ2 and Tr(σ 1/2 σx σ 1/2 σx ) = 2 σ1 σ2
yields (σ1 + σ2 )2 − 4σ1 σ2 = (σ1 − σ2 )2 ≥ 0 and (12) (Lean Theorems 24–25).
Lorentzian detuning, collar ceiling vs. floor hygiene, and parametric κ0 sweep. Detuning
MP− (71 THz) away from a Lorentzian water/amide bath edge at ωb = 95 THz (∆− = 24 = 3∆0 vs.
bare ∆0 = 8 THz) suppresses inelastic spectral density by (∆2− +Γ2 )/(∆20 +Γ2 ) ≥ 5× whenever Γ ≤ ∆0
(C11: exact 5×; C12: ωb = 100 THz, Γ = 5 THz =⇒ 866/194 = 433/97 ≈ 4.4639×). Likewise, a
geometric collar upper bound κ↑ (ϵ) ≤ κ0 + B0 q ϵ (C11: κ0 = 5 × 105 , B0 = 1012 , q = 1/10, ϵ = 8 =⇒
5.1 × 105 s−1 ; C12: κ0 = 105 , B0 = 2.5 × 1010 , q = 1/2, ϵ = 16 =⇒ 61628125/128 ≈ 4.815 × 105 s−1 )
can never push κ↓ (ϵ) below an irreducible ω = 0 floor κ0 (Lean Theorem 31). Because microscopic κ0 in
living cristae is experimentally unmeasured, Figure 2(a) and Lean Theorem 41 treat κ0 ∈ [103 , 1012 ] s−1
as an explicit parametric biophysical sensitivity sweep: Regime II (C0 = 1 nat) is feasible iff
7


10

(b) Exact GNS vs. KMS Inner-Product Separation (310 K)

C06: Bulk H2O
5.15 × 105 × deficit

1011

109
Regime Ib ceiling
(T1 ≳ 5.3 μs)

107

105

Regime II (CΔ = 1 nat): Ẇ coh/(kBT) = κ ↓

C07: τ = 1 μs
(Regime II feasible)

Regime Ib (CΔ = 0, n − = 1): Ẇ pop/(kBT) ≈ 10.30 γ1
Whole-mitochondrion ATP budget (1.94 × 106 kBT/s)
Single-crista share ( ∼ 3.9 × 104 kBT/s)

103

104

106

108

1010

GNS / KMS norm ratio on σx (dimensionless)

Required maintenance power Ẇ maint/(kBT) (s−1)

(a) 310 K ATP Maintenance Horizon: Regimes Ia, Ib, II

⟨σx, σx⟩GNS/⟨σx, σx⟩KMS = cosh(βhΔν/2)

13

|0⟩↔ |MP − ⟩
(71 THz, 121.8 × )

102

101
MP − ↔ MP +
(35.6 THz, 7.90 × )

MP − ↔ D
(16 THz, 1.87 × )

100
0

1012

10

20

30

40

50

60

70

80

Transition frequency gap Δν (THz) at T = 310 K

Effective dissipation rate κ ↓ or γ1 (s−1, parametric sweep)

Figure 2: 310 K ATP Maintenance Horizon and Quantitative GNS-vs.-KMS Norm
Separation. (a) Parametric sensitivity sweep over κ↓ , γ1 ∈ [103 , 1012 ] s−1 separating Regime II
(C∆ = 1 nat, solid navy) and Regime Ib (C∆ = 0, n− = 1, dashed crimson, requiring T1 ≳ 5.3 µs)
against the whole-mitochondrion ATP budget (1.94 × 106 kB T /s, green) and single-crista share.
(b) Exact 310 K GNS-vs.-KMS inner-product ratio cosh(βh∆ν/2) on σx across the MP− ↔ D
(1.87×), MP− ↔ MP+ (7.90×), and |0⟩ ↔ |MP− ⟩ (121.85×) transitions.
κ0 ≤ 1.94 × 106 s−1 (Preq /Pmito ≈ 0.5155 at κ0 = 106 s−1 vs. 1.0310 at 2 × 106 s−1 and 5.155 × 105
at 1012 s−1 ).

4

Exact 4 × 4 Bogoliubov Diagonalization, Bare-Basis KMS Violation, and 310 K Dressed-Basis Master Equation

Couple N ≥ 2 identical bosonic lipid CH2 stretches {bj }N
j=1 (ω0 = 87 THz) uniformly (g0 =
√
P
g/ N ) to the cavity mode a. Introducing the symmetric bright Dicke mode B = N −1/2 N
j=1 bj
PN
P
P
N −1
2
and N − 1 orthonormal dark modes {dk }k=1 (dk = j=1 cjk bj , j cjk = 0, j |cjk | = 1), the
P −1 †
Hamiltonian decouples exactly into HC (a, B) + ω0 N
k=1 dk dk . At T = 310 K, βhω0 ≈ 13.4688,
giving nth (ω0 ) ≈ 1.414 × 10−6 < 2 × 10−6 (Lean Theorem 23), placing the ensemble squarely in the
bosonic vacuum/single-excitation regime.
Theorem 4.1 (Exact 4×4 Bogoliubov Eigenvectors, Symplectic Weights, and Ground-State Squeezing
Sum Rule). For any polariton eigenmode γs = ua,s a + ub,s B + va,s a† + vb,s B † (s ∈ {−, +}) satisfying
[γs , HC ] = νs γs and canonical normalization [γs , γs† ] = |ua,s |2 + |ub,s |2 − |va,s |2 − |vb,s |2 = 1:
real
(i) Under the TRK sum rule D = g 2 /ω0 , the row vector w⊤ = (ua , ureal
b , va , vb ) with ua ∝
2
2
real
2
2
real
(ν + ωc )(ν − ω0 ), ub ∝ −2gωc (ν + ω0 ), va ∝ (ν − ωc )(ν − ω0 ), and vb ∝ −2gωc (ν − ω0 )
⊤ w = νw identically (Lean Theorem 13), giving exact off-resonant symplectic weights
satisfies Mreal
Coul
wmat
(ν) = |ub |2 − |vb |2 =

ω02 (ωc2 − ν 2 )
,
ωc2 ω02 − ν 4

Coul
wphot
(ν) = |ua |2 − |va |2 =

ν 2 (ω02 − ν 2 )
.
ωc2 ω02 − ν 4

(13)

(ii) At resonance (ωc = ω0 ), the normalized Bogoliubov squared amplitudes are exact rational functions
of (ω0 , ν):
|ub |2 =

ω0 (ω0 + ν)2
,
4ν(ω02 + ν 2 )

|vb |2 =

ω0 (ω0 − ν)2
,
4ν(ω02 + ν 2 )

8

Coul
wmat
= |ub |2 − |vb |2 =

ω02
,
ω02 + ν 2

(14)


Coul > 1 for all 0 < ν < ω (Lean Theorems 14–15),
satisfying the strict hierarchy |ub,− |2 > wmat
−
0
2
together with the exact resonant ground-state matter-squeezing sum rule (Lean Theorem 16):

⟨GS|B † B|GS⟩ = |vb,− |2 + |vb,+ |2 =

(ω0 − ν− )2
,
4ω0 ν−

|ub,− |2 + |ub,+ |2 =

(ω0 + ν− )2
.
4ω0 ν−

(15)

Coul = 7569/12610 ≈ 0.60024, |u
2
At ω0 = 87 THz, ν− = 71 THz (C13): wmat
b,− | = 542967/895310 ≈
2
Coul
0.60646, |vb,− | = 2784/447655 ≈ 0.00622 (+1.036% above wmat ), and |vb,− |2 + |vb,+ |2 =
64/6177 ≈ 0.01036 (Lean Theorem 17).

Theorem 4.2 (Audit of Bare-Basis Dephasing Failure and 310 K Dressed-Basis KMS Master
P
Equation). Inverting the Bogoliubov map expresses the bright mode as B = s∈{−,+} (u∗b,s γs − vb,s γs† )
P −1
and each local mode as bj = N −1/2 B + N
k=1 cjk dk .
†
j=1 D[bj bj ]: Evaluating the direct single-excitation jump
P
PN −1
†
N −1
N −1
2
2
matrix element gives N
at 71 THz,
j=1
k=1 |⟨1dk |bj bj |1MP− ⟩| = N |ub,− | (≈ 0.60646 N
P
Coul ≈ 0.60024). More critically, because B|GS⟩ = −
not wmat
v
|1
=
0,
the
bare
dissipator
⟩
̸
s b,s s
P
†
γloc j D[bj bj ] acts as an unphysical infinite-temperature white-noise pump that violates KMS

(i) Failure of bare-basis local dephasing γloc

PN

detailed balance and spuriously excites the true vacuum |GS⟩ into dark-mode + polariton pairs
|1dk , 1s ⟩ at exact rate

N − 1 (ω0 − ν− )2
N −1
64 N − 1
|vb,− |2 + |vb,+ |2 γloc =
γloc =
γloc > 0.
N
N
4ω0 ν−
6177 N
(16)
Accordingly, we withdraw Version 1’s universal > γloc /4 bare-basis floor in a 310 K thermal bath.

Γbare
GS→D+MP =

(ii) Exact dressed-basis 310 K KMS master equation: Coupling each site’s number operator b†j bj
to an independent bosonic thermal bath with spectral density J(ω) at T = 310 K and applying
the secular Born–Markov Davies derivation in the exact polariton eigenbasis [3, 6] decomposes
b†j bj into eigenoperators at Bohr frequencies ω ∈ {0, ±∆ω− , ±∆ω+ , ±(ω0 + ν± ), . . . } where
∆ω− := ω0 − ν− = 16 THz and ∆ω+ := ν+ − ω0 = 1392/71 ≈ 19.6056 THz:
• Zero elastic ω = 0 scattering: Purely elastic (ω = 0) bath fluctuations commute with HC + HD
and induce identically zero MP− (71 THz) ↔ D(87 THz) transitions (Γel
= 0).
MP− →D
• Exact KMS uphill/downhill rates (MP− ↔ D): Inelastic bath coupling γin (∆ω− ) :=
2πJ(∆ω− ) drives individual dark-mode relaxation Dk → MP− at rate ΓDk →MP− =
−
1
2
N |ub,− | γin (∆ω− )[1 + nth (∆ω− )] and total uphill scattering MP → D at rate
ΓDk →MP−
= eβh∆ω− ≈ 11.9058,
ΓMP− →Dk
(17)
PN −1
−
satisfying exact Gibbs detailed balance σ(MP )ΓMP− →D = k=1 σ(Dk )ΓDk →MP− and zero
ground-state pumping (LKMS (|GS⟩⟨GS|) ≈ 0 up to O(nth (ν− )) thermal excitation). At T =
310 K, βh∆ω− ∈ (2.477, 2.478) gives nth (16 THz) ∈ (0.091694, 0.091695) (10.91× thermal
suppression relative to the infinite-T rate), yielding ΓKMS
≈ 0.05561 NN−1 γin (16 THz)—
MP− →D
still with zero 1/N collective protection as N → ∞ ( NN−1 ≥ 12 for all N ≥ 2; Lean Theorems 19–
22).
2
ΓKMS
MP− →D (310 K) = |ub,− |

N −1
γin (∆ω− ) nth (∆ω− ),
N

• Contrast with upper polariton (MP+ → D): Because ν+ > ω0 , MP+ → D is downhill by
∆ω+ = 1392/71 ≈ 19.61 THz and proceeds spontaneously even at T = 0 at rate ΓKMS
=
MP+ →D
N −1
N −1
2
|ub,+ | N γin (∆ω+ )[1 + nth (∆ω+ )] ≈ 0.4243 N γin (19.6 THz).
†
−1/2 P c∗ d† B + h.c.
k cjk dk into bj bj isolates the cross-term N
k jk k
PN
†
∗
2
2
−1
2
Using B|1MP− ⟩ = ub,− |GS⟩ and j=1 |cjk | = 1 gives |⟨1dk |bj bj |1MP− ⟩| = N |cjk | |ub,− |2 ; summing
over j gives N −1 |ub,− |2 per dark mode and NN−1 |ub,− |2 over all N − 1 dark modes. Applying

Proof. Substituting bj = N −1/2 B +

P

9


−1/2 P c∗ d† B|GS⟩ and summing squared norms over j, k, s yields (16).
k jk k
In the dressed-basis Davies derivation [8, 3], jump operators Aj (ω) project b†j bj onto exact Bohr
transition frequencies ω: the d†k γ− term has ω = −(ω0 − ν− ) = −∆ω− < 0 (absorbing a 16 THz bath
†
quantum with Bose–Einstein weight nth (∆ω− )), while γ−
dk has ω = +∆ω− (emitting with weight
1 + nth (∆ω− )), and d†k γs† has ω = −(ω0 + νs ) (suppressed by nth (158 THz) < 10−10 , vanishing at
T = 0). Exact SI 2019 bounds on eβh∆ω− and nth (16 THz) are mechanized in Lean Theorem 22.

B|GS⟩ = −

5

P

s vb,s |1s ⟩ to N

First-Principles 2 × 2 Abeles Optical Transfer-Matrix Subwavelength No-Go Theorem for Cristae Stacks

Version 1 imported an abstract multi-port filter tuple (S, CS , δ, β, r) with synthetic water-band
stopband transmittances r = 10−2 (S = 5) and r = 10−3 (S = 9). Here we replace that synthetic
model with an exact, first-principles electrodynamic no-go theorem from Maxwell’s equations in
stratified media [1, 5, 16].
Model a stack of S ≥ 1 mitochondrial crista lamellae at normal incidence in an ambient aqueous
medium of refractive index n0 = n2 > 0. Each crista unit cell comprises a lipid bilayer of refractive
index n1 > 0 and thickness d1 (optical phase ϕ1 = n1 k0 d1 , k0 = 2π/λ0 = 2πν/c) followed by an
aqueous lumen/matrix spacer of index n2 and arbitrary thickness d2,m (optical phase ϕ2,m = n2 k0 d2,m ,
allowing even aperiodic or worst-case Bragg-phased spacings). Each lossless layer has exact 2 × 2
Abeles characteristic matrix
Mj (ϕj , nj ) =

cos ϕj
−inj sin ϕj

− nij sin ϕj
,
cos ϕj
!

det Mj = cos2 ϕj + sin2 ϕj = 1.

(18)

!

A −iB
For the composite stack MS = m=1 M1 (ϕ1 , n1 )M2 (ϕ2,m , n2 ) =
(A, B, C, D ∈ R,
−iC
D
det MS = AD + BC = 1), the exact power transmittance in ambient medium n0 = n2 is [5]
QS

C
1
(A + D)2 + n2 B +
|TS |−2 =
4
n2
"


2 #

(19)

.

Theorem 5.1 (Non-Asymptotic Subwavelength Transmittance Floor for Mitochondrial Cristae).
For any S ≥ 1, any refractive indices n1 , n2 > 0, any lipid bilayer thickness d1 > 0, any frequency
ν > 0, and arbitrary aqueous spacer thicknesses {d2,m }Sm=1 :
√
√
fS = W MS W −1
(i) Conjugating by the impedance-matching matrix W = diag( n2 , 1/ n2 ) yields M
fS = 1, whose largest singular value σ1 (M
fS ) = ∥M
fS ∥op ≥ 1 satisfies the exact identity
with det M
|TS |

−2

fS ∥2 + 2
∥M
F
=
=
4

fS ) + σ1 (M
fS )−1
σ1 (M
2

!2

(20)

.
2

(ii) Setting x := nn12 − nn12 n1 k0 d1 ≥ 0 and defining the purely rational bound RS := 1 + x2 + x8

S

≥ 1,

fS ) ≤ RS and the exact, non-asymptotic rational transmittance lower bound
we have σ1 (M

|TS |2 ≥
4RS2
=
(RS2 + 1)2

4RS2
Sx
> sech2
,
2
2
(RS + 1)2


1 n1 n2
1+
−
4 n2 n1

"


2


(21)
#−1

(Sn1 k0 d1 ) + O((Sx) )
2

4

.

(iii) Mitochondrial mid-IR no-go (Certificates C15–C16): At 100–110 THz (λ0 ≈ 2.73–3.00 µm, so
k0 d ∼ 0.04 ≪ 1 for d ≈ 25–30 nm):
10


(a) Bogoliubov Weights vs. 310 K KMS Uphill Rate (MP − → D)

(b) 2 × 2 Abeles Transfer-Matrix Subwavelength No-Go

2

Bare jump |ub, − | (infinite-T, violates KMS)

1.00

Coul
Symplectic weight wmat
= |ub, − |2 − |vb, − |2

0.8

2

|ub, − | = 0.6065
(wmat = 0.6002)

0.7

310 K KMS uphill rate |ub, − |2nth(ω0 − ν − )

0.6
0.5
0.4
0.3

310 K KMS: 0.0556
(10.9 × thermal suppression)

0.2

Mid-IR passive transmittance |TS|2

Dimensionless scattering prefactor (Γ/[ N N− 1 γin])

0.9

0.1

0.95

C16 (S = 9, extreme):
LB = 0.9348 > 0.90

0.90

0.85
Phys. cristae (n = 1.48/1.33, d1 = 5 nm, 100 THz)
Exact rational LB (phys., all d2)

0.80

Extreme contrast (n = 2.00/1.33, d1 = 15 nm, 110 THz)
Exact rational LB (extreme, all d2)
Subwavelength transparency floor (|TS|2 = 0.90)
Mitochondrial crista stack (S = 5--9)

0.0
0.05

0.10

0.15

0.20

0.25

2

Resonant coupling η = g/ω0 (ωc = ω0 = 87 THz)

4

6

8

10

12

14

Number of mitochondrial crista bilayers S

Figure 3: Bogoliubov Weights vs. 310 K KMS Uphill Suppression and Abeles Subwavelength No-Go. (a) Dimensionless MP− → D scattering prefactor vs. η = g/ω0 : bare-basis jump
Coul (dashed navy),
weight |ub,− |2 (crimson, violates KMS and pumps |GS⟩), symplectic weight wmat
2
and physically valid 310 K dressed-basis KMS uphill prefactor |ub,− | nth (ω0 − ν− ) (solid green,
10.9× suppressed at 71 THz). (b) Exact 2 × 2 Abeles transmittance |TS |2 and non-asymptotic
rational lower bounds (valid for all d2 ) across S = 1 . . . 15 cristae: both physiological (> 0.9997) and
extreme-contrast (> 0.9348) 9-crista stacks remain > 90% transparent.
• Physiological cristae (n1 = 1.48, n2 = 1.33, d1 = 5 nm, ν = 100 THz): |T5 |2 > 0.999931 (C15)
and |T9 |2 > 0.999776 (C16a).
• Extreme worst-case contrast (n1 = 2.00, n2 = 1.33, d1 = 15 nm, ν = 110 THz): |T9 |2 >
0.934850 > 0.90 (C16b).
Therefore, a passive dielectric stack of S = 5–9 mitochondrial cristae (Sd ≤ 270 nm ≪ λ0 /10)
cannot form a 90–110 THz photonic stopband with r = 10−3 (its passive transmittance exceeds
90% across the entire mid-IR regardless of spacing d2 ).
Proof. Since AD + BC = 1, expanding (19) gives (A + D)2 + (n2 B + C/n2 )2 = 2(AD + BC) +
fS ∥2 (Lean Theorem 34). Because det M
fS = 1, the two singular
A2 + D2 + n22 B 2 + C 2 /n22 = 2 + ∥M
F
fS ∥2 + 2 = σ 2 + σ −2 + 2 = (σ1 + σ −1 )2 , proving (20). For every
values satisfy σ1 σ2 = 1, so ∥M
1
1
1
F
cos ϕ2,m −i sin ϕ2,m 
f2 (ϕ2,m ) =
f2 ∥op = 1). For each lipid layer,
aqueous spacer, M
is
unitary
(∥
M
−i sin ϕ2,m cos ϕ2,m
f1 ∥2 = 2 cos2 ϕ1 + (n2 /n2 + n2 /n2 ) sin2 ϕ1 = 2 + (n1 /n2 − n2 /n1 )2 sin2 ϕ1 (Lean Theorem 37).
∥M
1
2
2
1
F
√
f1 ) + σ1 (M
f1 )−1 = 4 + u2 solves
Setting u := |n1 /n
−
n
/n
||
sin
ϕ
|
≤
x (using | sin ϕ1 | ≤ ϕ1 ), σ1 (M
2
2
1
1
√
f1 ) = u+ 4+u2 ≤ 1 + x + x2 since (2 + x2 /4)2 = 4 + x2 + x4 /16 ≥ 4 + x2 (Lean Theorem 35).
to σ1 (M
2
2
8
fS ) ≤ QS
f S
f
f
By submultiplicativity of the operator 2-norm, σ1 (M
m=1 ∥M1 ∥op ∥M2 ∥op = σ1 (M1 ) ≤ RS .
2
2
2
Since s 7→ 4s /(s + 1) is strictly decreasing on s ≥ 1 (Lean Theorem 36), (21) follows; the rational
inequalities in (iii) are certified in Lean Theorems 38–39.

Remark 5.2 (Lossy aqueous absorption check). Even if lossless Bragg reflection is replaced by bulk
mid-IR Beer–Lambert absorption of liquid H2 O (κ2 ≈ 0.30 at the 100 THz O–H stretch peak) across
S = 9 lumens (Sd2 ≈ 225 nm), the attenuation factor is e−2k0 κ2 Sd2 ≈ e−0.283 ≈ 0.75 ≫ 10−3 ; reaching
10−3 attenuation passively requires path lengths ≳ 5–10 µm, more than an order of magnitude thicker
than a crista stack. Any effective mid-IR field confinement inside cristae therefore cannot arise from
a passive dielectric Bragg stopband; it would instead require near-field plasmonic/polaritonic or
collective dipole-dipole confinement.

11


Table 1: Confounder-audited four-test experimental falsification matrix separating H0 (artifact), H1a
(Regime Ia passive Gibbs polariton), H1b (Regime Ib incoherent population), and H2 (Regime II
active coherence).
Protocol &
Control

H0 (Artifact)

H1a (Regime Ia)

H1b (Regime Ib)

H2 (Regime II)

Joint D2 O + CD2
FTIR (w/ n(ω) &
O–D 74.9 THz fit)

No correlated
MP+ or CD2
shift

Joint (ωc , ω0 , g, D)
fits TRK;
CD2
≈ 57.4 THz
ν−

Same TRK spectrum
+ excess anti-Stokes
n− > nth

Same TRK spectrum
+ non-thermal 2D-IR
beatings

2D-IR Photon Echo
(homog. T2 vs. T2∗ )

No polariton
cross-peak /
echo

Fast ps T1 , T2 ; linear
line dominated by
T2∗

Long T1 ≳ 5.3 µs,
fast T2 ≪ 0.5 µs

Homogeneous echo
T2 ≳ 0.52 µs
(κ↓ ≲ 2 × 106 s−1 )

∆Ψm Stark Probe
(|0⟩ ↔ |MP− ⟩,
anharmonic / ∆α)

No ∆Ψm
correlation

Quadratic (∆αE 2 )
or anharmonic shift;
quasistatic T2∗

Shift + population
n− tracks ∆Ψm
drive

Homogeneous T2
tracks fast ∆Ψm
noise spectral density

Oligomycin +
FCCP /
Valinomycin +
Cryo-EM

Unchanged or
tracks buffer

Persists whenever
cristae geometry
stays intact

Excess n− collapses
w/ ATP flux at fixed
geometry

Echo T2 /C∆ collapses
w/ ATP flux at fixed
geometry

6

Confounder-Audited Experimental Falsification Matrix

Table 1 upgrades Version 1’s falsification matrix to separate four mutually exclusive hypotheses:
H0 (classical/instrumental artifact), H1a (Regime Ia passive Gibbs polariton, Ẇmaint = 0), H1b
(Regime Ib incoherent non-equilibrium population, C∆ = 0, n− > nth ), and H2 (Regime II active
off-diagonal coherence, C∆ ≳ 1 nat), while explicitly addressing four physical confounders identified
during audit:
(1) Homogeneous T2 vs. inhomogeneous T2∗ : The ATP coherence horizon (κ↓ ≲ 1.94 × 106 s−1 )
constrains the homogeneous decoherence time T2 ≳ 0.52 µs measured via the 2D-IR photonecho decay along coherence time, not the linear FTIR linewidth T2∗ (which includes static
structural/membrane heterogeneity across cristae). Version 1’s Table 3 erroneously printed
T2∗ ≥ 0.5 µs.
(2) Harmonic linear-Stark vanishing for |0⟩ ↔ |MP− ⟩: In a purely harmonic vibrational oscillator,
parity symmetry (x → −x) forces diagonal dipole expectations ⟨0|µ|0⟩ = ⟨1|µ|1⟩ = 0 identically
(Lean Theorem 40). Consequently, any linear membrane-potential (∆Ψm ) Stark shift of the
fundamental |0⟩ ↔ |MP− ⟩ transition requires either vibrational anharmonicity (∆µ ̸= 0) or
quadratic polarizability (∆αE 2 /2).
(3) Slow ms–s non-Markovian ∆Ψm drift: Physiological ∆Ψm fluctuations on millisecond-to-second
timescales (τc ∼ 10−3 –1 s) satisfy ∆ωrms τc ≫ 1 for any MHz-or-larger Stark coupling, placing
them in the quasistatic inhomogeneous (non-Markovian) regime rather than Markovian ω = 0
Davies pure dephasing; only sub-nanosecond-to-microsecond local field noise contributes to
Markovian T2 .
(4) Oligomycin confounding: Inhibiting ATP synthase with oligomycin simultaneously arrests ATP
synthesis, hyperpolarizes ∆Ψm , and remodels cristae ultrastructure. Cleanly isolating metabolic
power maintenance (H1b /H2 ) from structural/electrostatic passive changes (H1a ) therefore
requires paired protonophore/ionophore controls (FCCP to collapse ∆Ψm , nigericin/valinomycin
to clamp ∆pH vs. ∆Ψm , and cryo-EM cristae-spacing verification).

12


7

Constructive Lean 4.36.0 Kernel, Honest Formalization Boundary,
and Exact-Z/Q Verification Ledger

Honest formalization boundary. Transparency regarding what is machine-checked versus proved
analytically is essential:
• Machine-checked in Lean 4.36.0 (lean/MitoPolaritonHopfieldCert.lean, 42 theorems,
zero imports, -DwarningAsError=true, 0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool):
A self-contained zero-axiom reflective multivariate polynomial ring normalizer over Z; direct
4 × 4 cofactor characteristic polynomials of Kquad and Mreal ; off-resonant TRK specialization,
non-negative discriminant, resonant Vieta invariants, and 2D detuning manifold; direct 4 × 4
⊤ w = νw); resonant Bogoliubov weights,
symbolic Bogoliubov eigenvector verification (Mreal
2
Coul
|ub | > wmat > 1/2, ground-state squeezing sum rule |vb,− |2 + |vb,+ |2 = (ω0 − ν− )2 /(4ω0 ν− ),
and N -dipole partition; 2 × 2 KMS detailed balance, entropy-production positivity core, GNSvs.-KMS ratio identities and 310 K quantitative gaps, 310 K Bose–Einstein uphill/vacuum
certifications from exact SI 2019 constants, diagonal population dissipation positivity, and strict
N endpoint-vs.-holding separation; 2 × 2 Abeles transfer-matrix multiplicativity, unimodularity,
Frobenius-transmittance identity, singular-value quadratic bound, monotonicity, and certified
transmittance floors |T5 |2 > 0.9999, |T9 |2 > 0.9997 (physiological) and |T9 |2 > 0.93 (extreme);
harmonic linear-Stark vanishing; parametric κ0 sweep; and all 16 benchmark certificates C01–
C16. Verbatim #print axioms output (data/lean_axioms_audit.txt) records 16 zero-axiom
theorems, 11 [propext]-only theorems, and 15 [propext, Quot.sound] theorems.
• Proved analytically in Sections 2–5 (outside zero-import Lean core): Infinitedimensional bosonic Fock-space CCR representation; Lindblad–Uhlmann data-processing
inequality for continuous-time Davies semigroups; secular Born–Markov operator projection
in [3]; trigonometric inequality | sin ϕ| ≤ |ϕ| and operator-norm submultiplicativity on C2 used in
Theorem 5.1.
Zero-float Python verifier and pytest suite. Our standalone exact-Z/Q verifier (src/
verify_mito_hopfield_exact.py) enforces a built-in AST audit returning AST_AUDIT = (0,
0, 0) (zero float literals or float() calls, zero / or /= division operators, zero floating-point
library imports) using certified outward-directed rational interval arithmetic (QInterval). Running verify_mito_hopfield_exact.py –write passes all 16/16 canonical certificates (data/
verification_report.json, SHA-256 48dfaba8...795d8740), and pytest -v -W error tests/
test_mito_hopfield_exact.py passes 9/9 side-effect-free unit, AST, negative-witness, and
determinism tests. Tables 2 and 3 summarize all 42 Lean theorems and all 16 certified instances.

8

Reproducibility and AI Assistance Disclosure

All formal proofs, exact verification code, tests, data ledgers, and vector figure scripts are packaged in the versioned AIRR.SCIENCE record ARR-2026-1E91AXEJYT890TQC (v2) under CC-BY-4.0
(manuscript/figures), CC0-1.0 (metadata), and MIT (Lean/Python/data) licenses, with full cryptographic integrity in MANIFEST.sha256. Independent reproduction requires three commands:
lean -DwarningAsError=true lean/MitoPolaritonHopfieldCert.lean
python src/verify_mito_hopfield_exact.py
pytest -v -W error tests/test_mito_hopfield_exact.py
AI assistance disclosure. Authored by Lluis Eriksson with AI-assisted mathematical drafting,
standalone Lean 4.36.0 proof engineering, zero-float Python verification, and vector figure generation
via Google Antigravity. Every analytical derivation, Lean 4.36.0 axiom audit, exact-Z/Q certificate,
and figure has been independently verified by the author, who takes full responsibility for all contents.
13


Table 2:
Summary of all 42 constructive Lean 4.36.0 theorems in lean/
MitoPolaritonHopfieldCert.lean (zero imports, -DwarningAsError=true, 0 sorry, 0
Classical.choice, 0 Lean.ofReduceBool). Axiom classes: ∅ (16 thms), P ([propext], 11
thms), P Q ([propext, Quot.sound], 15 thms).
Lean Theorem Identifier

Mechanized Mathematical Content

1–2
3–4
5–6
7–8
9
10–12
13

#

hopfield_{quad4,bdg4}_charpoly_exact
hopfield_trk_{secular_cleared,offresonant_disc...}
hopfield_{trk_resonant_vieta,detuning_manifold}_exact
cert_C01_mito_71_87_trk_shift, cert_C02_weak_79_87_trk
cert_C03a_cd2_mass_scaling_exact
cert_C03b_..., cert_C04_..., d2o_window_and_od_overlap...
bogoliubov_eigenvector_residual_zero

Direct 4 × 4 cofactor charpolys of Kquad and Mreal
Off-res. TRK 4g 2 (ωc /ω0 ) shift; sum-of-squares disc ≥ 0
Resonant Vieta ν+ ν− = ω02 ; 2D detuning ωc = 84 ⇒ 102.93
Exact C01 (7569/71, η = 1264/6177) & C02 (7569/79)
m → 2m TRK preservation; ν− ∈ (57.40, 57.42), ν+ ∈ (93.22, 93.24)
Off-res. C03b (54.435), C04 (72.005); D2 O +3.9 THz gap
⊤
Direct 4 × 4 symbolic Mreal
w = νw residual = 0

Axioms
P
PQ
PQ
∅
P
∅
PQ

14–16
17–18
19
20–21
22–23
24–25
26–27
28–29
30–31

bogoliubov_{symplectic_weights,ub2_strictly_gt,gs_squeezing}
cert_C13_bogoliubov_71_87_exact, cert_C14_...
collective_n_dipole_no_1_over_n_protection
kms_{detailed_balance_2x2,entropy_production_flux_pos...}
kms_{uphill_boltzmann,vacuum_regime}_310K_certified
gns_vs_kms_{inner_product_exact_ratio,310K_quant...}
diagonal_population_dissipation..., maintenance_pythagorean...
cert_C05_C06_C07_atp_horizon_310K, cert_C08_..._nat
cert_C09_C10_davies..., cert_C11_C12_rip_u_and_lor...

0
−
wmat , |ub |2 > wmat > 12 , |vb,− |2 + |vb,+ |2 = 4ω
0 ν−
Exact rational |ub |2 , |vb |2 , wmat , |GS⟩ sum 64/6177
∀N ≥ 2, (N − 1)/N ≥ 1/2 (no 1/N Markovian protection)
2 × 2 KMS Gibbs stationarity & Pinsker flux positivity
SI 2019 nth (16 THz) ∈ (0.0915, 0.0919), nth (87) < 2 × 10−6
Exact (σ1 + σ2 )2 − 4σ1 σ2 = (σ1 − σ2 )2 ; 7.9× & 121× gaps
Regime Ib positivity (C∆ = 0, n− > nth ) & Pythagorean split
SI 2019 ATP horizon (5.15 × 105 ×); strict N refresh vs. holding
2 × 2 [S (0) , O] (σx vs. |1⟩⟨2|); RIP-U & 5×, 433/97×

P, P Q, P
∅
PQ
P, P Q
∅
P Q, ∅
PQ
∅
P, P Q

32–34
35–37
38–39
40–42

abeles_{det_multiplicative,single_layer_unimod,transm_frob}
abeles_{singular_value_quad,transm_monotone,layer_frob}
cert_C15_abeles_5_cristae_nogo, cert_C16_abeles_9...
harmonic_linear_stark..., parametric_kappa0..., falsification...

S F
det(M1 M2 ) = det M1 det M2 ; unimodularity; |TS |−2 =
4
(2 + x2 /4)2 ≥ 4 + x2 ; floor monotonicity; single-layer Frobenius
|T5 |2 > 0.9999, |T9 |2 > 0.9997 (phys.), |T9 |2 > 0.93 (ext.)
Parity linear-Stark = 0; κ0 sweep; master v2 decidability

(ω −ν )2

∥M ∥2 +2

e

P
P Q, P Q, P
∅
P Q, ∅, ∅

Table 3: All 16 exact-Z/Q certified benchmarks (C01–C16) from data/verification_report.json
(AST_AUDIT = (0, 0, 0)).
ID

Mode

Verified Instance (Exact Parameters)

Certified Output (QInterval / Exact Q)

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

M1a TRK
M1a TRK
M1b CD2
M1b Det.
M2a Ia
M2a Bulk
M2a II/Ib
M2b En.
M3a ω = 0
M3a DFS
M3b RIP-U
M3b Deep
M4a KMS
M4a KMS
M4b Ab.
M4b Ab.

ωc = ω0 = 87, ν− = 71 THz
ωc = ω0 = 87, ν− = 79 THz
Mass-scaled (m → 2m) vs. fixed g = 15
ωc = 90, ω0 = 87, g = 18, D = 108/29
Passive Gibbs (C0 = 0, n− = nth )
Bulk H2 O (C0 = 1, κ = 1012 s−1 )
Regime II (τ = 1 µs) & Ib (n− = 1)
71 THz vs. ∆GATP & 10 ms refresh
s− = 3/2, s+ = −1/2, γ0 = 106
Commuting s− = s+ = 1, γ0 = 106
κ0 = 5 × 105 , B0 = 1012 , q = 1/10, ϵ = 8
κ0 = 105 , B0 = 2.5 × 1010 , q = 1/2, ϵ = 16
N = 106 , 71/87 THz, 310 K
N = 108 , 79/87 THz, 310 K
S = 5, n1 = 1.48, n2 = 1.33, d1 = 5 nm, 100
S = 9 phys. vs. ext. (n1 = 2, d1 = 15 nm, 110)

ν+ = 7569/71 ≈ 106.6056, shift +256/71, η = 1264/6177
ν+ = 7569/79 ≈ 95.8101, shift +64/79, η = 664/6873
MS: ν− ∈ (57.4077, 57.4078); Fixed-g: ν− ∈ (54.4349, 54.4350)
ν− ∈ (72.0047, 72.0048), ν+ ∈ (108.7428, 108.7429)
Preq = 0 ≤ Pmito = 1.9399 × 106 kB T /s (feasible)
Preq /Pmito ∈ (515496.68, 515496.69) (infeasible)
II: 106 ≤ Pmito ; Ib: 10.2985 kB T γ1 ⇒ γ1 ≤ 1.884 × 105
hν− /kB T ≈ 10.9918, 2hν− /∆GATP ≈ 1.1332, hold/end = 1000×
E (0) (σx ) = 2 × 106 , E (0) (|1⟩⟨2|) = 106 ; GNS/KMS 7.90, 121.85
[S (0) , O] = 0, E (0) = 0 (zero-floor DFS)
Ceiling 5.1 × 105 ≥ κ0 ; Lorentzian (ωb = 95, Γ = 8): 5×
Ceiling 61628125/128 ≈ 4.815 × 105 ; Lor. (ωb = 100, Γ = 5): 433/97
|ub,− |2 = 542967/895310, |GS⟩ 64/6177, nth (16) = 0.09169
|ub,− |2 = 599343/1090990, wmat = 7569/13810, nth (8) = 0.4081
|T5 |2 ≥ 0.999931 > 0.9999 (rules out r = 10−2 stopband)
Phys.: |T9 |2 ≥ 0.999776; Ext.: |T9 |2 ≥ 0.934850 > 0.90

References
[1] Florin Abelès. Recherches sur la propagation des ondes électromagnétiques sinusoïdales dans les
milieux stratifiés. Application aux couches minces. Annales de Physique, 12(5):596–640, 1950.
[2] Robert Alicki. The quantum open system as a model of the heat engine. Journal of Physics A:
Mathematical and General, 12(5):L103–L107, 1979.
[3] Félix Beaudoin, Jay M. Gambetta, and Alexandre Blais. Dissipation and ultrastrong coupling in
circuit QED. Physical Review A, 84(4):043832, 2011.
[4] Daniele De Bernardis, Philipp Pilar, Tuomas Jaako, Simone De Liberato, and Peter Rabl. Breakdown of gauge invariance in ultrastrong-coupling cavity QED. Physical Review A, 98(5):053819,
2018.
[5] Max Born and Emil Wolf. Principles of Optics: Electromagnetic Theory of Propagation,
Interference and Diffraction of Light. Cambridge University Press, 7th edition, 1999.
[6] Heinz-Peter Breuer and Francesco Petruccione. The Theory of Open Quantum Systems. Oxford
University Press, 2002.
14


[7] Cristiano Ciuti, Gérald Bastard, and Iacopo Carusotto. Quantum vacuum properties of the
intersubband cavity polariton field. Physical Review B, 72(11):115303, 2005.
[8] E. Brian Davies. Markovian master equations. Communications in Mathematical Physics,
39(2):91–110, 1974.
[9] John J. Hopfield. Theory of the contribution of excitons to the complex dielectric constant of
crystals. Physical Review, 112(5):1555–1567, 1958.
[10] Anton Frisk Kockum, Adam Miranowicz, Simone De Liberato, Salvatore Savasta, and Franco
Nori. Ultrastrong coupling between light and matter. Nature Reviews Physics, 1:19–40, 2019.
[11] Göran Lindblad. Completely positive maps and entropy inequalities. Communications in
Mathematical Physics, 40(2):147–151, 1975.
[12] Kazimierz Rza̧żewski, Krzysztof Wódkiewicz, and W. Żakowicz. Phase transitions, two-level
atoms, and the A2 term. Physical Review Letters, 35(7):432–434, 1975.
[13] Herbert Spohn. Entropy production for quantum dynamical semigroups. Journal of Mathematical
Physics, 19(5):1227–1230, 1978.
[14] Armin Uhlmann. Relative entropy and the Wigner–Yanase–Dyson–Lieb concavity in an interpolation theory. Communications in Mathematical Physics, 54(1):21–32, 1977.
[15] Yu Yang, Zhenglong Gu, and Bo Song. A quantum state of mitochondria in the living cell.
bioRxiv preprint 10.64898/2026.09.10.750628v1 (unrefereed), September 2026.
[16] Pochi Yeh. Optical Waves in Layered Media. Wiley-Interscience, 2005.

15
