# A Non-Gaussian Clustering-Recovery Bridge via Conditional Mutual Information: Exact Petz-Fawzi-Renner Separation, Interacting Gibbs Collar Benchmarks, and Conditional Entanglement Wedge Reconstruction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/](https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/ARR-2026-7RASMSMHWW8PM9S8-v2.pdf](https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/ARR-2026-7RASMSMHWW8PM9S8-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7RASMSMHWW8PM9S8` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, conditional mutual information, Fawzi-Renner inequality, Petz recovery map, universal rotated Petz map, non-Gaussian quantum states, mixed-field Ising chain, collar pinching, Araki expansion, entanglement wedge reconstruction, approximate quantum error correction, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.70/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267rasmsmhww8pm9s8.v2](https://n2t.net/ark:/77985/a1arr20267rasmsmhww8pm9s8.v2)

## How to Cite

> Lluis Eriksson (2026). A Non-Gaussian Clustering-Recovery Bridge via Conditional Mutual Information: Exact Petz-Fawzi-Renner Separation, Interacting Gibbs Collar Benchmarks, and Conditional Entanglement Wedge Reconstruction. AIRR.SCIENCE, ARR-2026-7RASMSMHWW8PM9S8 (v2). https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/

```bibtex
@article{arr_2026_7rasmsmhww8pm9s8,
  author  = {Lluis Eriksson},
  title   = {{A Non-Gaussian Clustering-Recovery Bridge via Conditional Mutual Information: Exact Petz-Fawzi-Renner Separation, Interacting Gibbs Collar Benchmarks, and Conditional Entanglement Wedge Reconstruction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7RASMSMHWW8PM9S8 (v2)},
  url     = {https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/},
}
```

## Abstract

We present a self-contained, mathematically rigorous, and formally verified Version 2 reconstruction of ARR-2026-7RASMSMHWW8PM9S8. Explicitly auditing and withdrawing Version 1's spurious empirical overshoot claim (which arose from comparing squared fidelity against the half-scale I/2 rather than the exact Fawzi-Renner bound -ln F_sq <= I, collapsing the hardest 1D mixed-field Ising ratio from r ~ 1.23-1.26 to r ~ 0.616), we resolve the underlying structural question across four pillars: (1) Classical Sharpness vs. Exact Quantum Petz-Fawzi-Renner Separation: under the squared-fidelity convention F_sq(rho, sigma) = (Tr sqrt(sqrt(rho) sigma sqrt(rho)))^2, we prove classical (product-basis commuting) states universally obey -ln F_sq^Petz <= I(A:C|B) with sharp ceiling r = 1 (attained on the correlated bit) and universal near-Markov limit r -> 1/2 (Theorems 2.1-2.2); conversely, we prove analytically that unrotated Petz recovery strictly violates the corrected Fawzi-Renner inequality on non-commuting states via an explicit rank-2 charge-conserving three-qubit family rho_ABC(eps; c, s_1), where all O(eps^2 ln(1/eps)) terms cancel identically to give I = 2(1 + c^2) ln(2) eps^2 + O(eps^4 ln(1/eps)), charge conservation forces exact block-diagonality (G_12 = 0), and the leading Petz error evaluates in closed form to Lambda^(s_1)(c) = 4c^2 + 5/2 - sqrt(2) - c sqrt((2 sqrt(2) c + s_1)^2 + 1), giving exact integer radical collapse at c = 2 sqrt(2), s_1 = -1 (r > 1.0488 > 1) and a >2.45x single sign-flip dichotomy at c = sqrt(2) (r^(+) < 0.452 < 1/2 vs. r^(-) > 1.109 > 1 at identical leading CMI 6 ln(2) eps^2), with full-rank positive-definite perturbations (delta = 10^-5) preserving r_Petz = 1.0560 > 1 while universal rotated Petz achieves r_univ = 0.7319 < 1 (Theorems 3.2-3.4); (2) Interacting 1D Ising Collar Pinching, Araki Contraction, and Surplus Suppression: we prove stoquasticity (Metzler off-diagonal positivity of -H_Ising for h_x >= 0), single-site collar pinching, an exact high-temperature collar-pinching degree bound I(A:C|B) = O(beta^(4w+2)) via holomorphic functional calculus with exact w = 1 leading coefficient (2/45) J_1^2 J_2^2 h_x^2 beta^6 independent of h_z, Araki commutator support radius and derivative geometric tail contraction, Petz surplus exponential ratio suppression, and exact Jordan-Wigner dispersion and Matsubara gap monotonicity (Theorems 4.1-4.4); (3) Regenerable 1D Mixed-Field Ising Benchmarks (N in {8, 9, 10}, 146 grid points): exact diagonalization across integrable (h_z = 0) and non-integrable (h_z = 0.5) regimes with censored log-slope fits (y_min = 10^-12, n >= 3) confirms (2/45) beta^6 pinching at w = 1, alpha_Petz ~ 2 alpha_CMI surplus suppression at h_z = 0, and universal compliance with the corrected Fawzi-Renner scale (global max r_Petz = 0.61583 at N = 10, h_z = 0.5, beta = 5, w = 1; universal twirled Petz r_twirled = 0.62840 vs. untwirled t = 4 rotation r = 1.1090 > 1); and (4) Conditional Entanglement Wedge Reconstruction and Deformed 3-Qutrit AQEC: separating Layer I proved finite-dimensional quantum-information bounds from Layer II holographic interface assumptions, we prove the HHH Haar-average fidelity bound, worst-case code-state dominance, Heisenberg bulk-observable reconstruction bounds, collar-width exponential EWR suppression, a sharp three-qubit classical repetition code obstruction proving reference entanglement is indispensable (I_tau(A:C|B) = 0 yet I_Phi(R:C|AB) = ln 2 and F_ent <= 1/2), and an exact analytically solvable deformed three-qutrit holographic AQEC code generalizing Almheiri-Dong-Harlow with F_ent^Petz(eta) = (9 + 2(1 + sqrt(1+eta) + sqrt(1-eta))^2)/27, strict degradation for eta != 0, exact perturbative half-ratio 1/2, and two all-rational Pythagorean witnesses (eta = 24/25 => F_ent = 563/675, F_bar = 197/225; eta = 120/169 => F_ent = 4259/4563, F_bar = 1445/1521; Theorems 6.1-6.3). All 44 headline algebraic, combinatorial, spectral, and witness declarations across four standalone zero-Mathlib Lean 4.36.0 modules compile with -DwarningAsError=true, 0 sorry, 0 warnings, 0 native_decide, and axioms strictly within [propext, Classical.choice, Quot.sound], paired with an AST-audited zero-float exact rational/SymPy suite (4/4 suites, 5/5 pytest -W error) in public MIT repository lluiseriksson/nongaussian-cmi-recovery-bridge-v2 (tag v1.0.1).

## Full Text

AIRR.SCIENCE · ARR-2026-7RASMSMHWW8PM9S8 v2 [Quantum Physics] 10 Dec 2026

A Non-Gaussian Clustering–Recovery Bridge via Conditional
Mutual Information:
Exact Petz–Fawzi–Renner Separation, Interacting Gibbs Collar
Benchmarks,
and Conditional Entanglement Wedge Reconstruction
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 10, 2026

·

Record ARR-2026-7RASMSMHWW8PM9S8 (Version 2)

Canonical Record: https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/
Verification Artifacts (MIT, tag v1.0.1): https://github.com/lluiseriksson/nongaussian-cmi-recovery-bridge-v2

Abstract
We present a self-contained, mathematically rigorous, and formally verified Version 2 reconstruction
of ARR-2026-7RASMSMHWW8PM9S8. Explicitly auditing and withdrawing Version 1’s spurious empirical
overshoot claim (which arose from comparing squared fidelity against the half-scale I/2 rather than
the exact Fawzi–Renner bound − ln Fsq ≤ I, collapsing the hardest 1D mixed-field Ising ratio from
r ≈ 1.23–1.26 to r ≈ 0.616), we resolve the underlying structural question across four pillars:
1. Classical Sharpness vs. Exact Quantum Petz–Fawzi–Renner Separation: Under the
p √ √ 2
squared-fidelity convention Fsq (ρ, σ) = Tr
ρσ ρ , we prove that classical (product-basis
Petz
commuting) states universally obey − ln Fsq
≤ I(A : C|B) with sharp ceiling r = 1 (attained
on the correlated bit) and universal near-Markov limit r → 12 (Theorems 2.1–2.2). Conversely,
we prove analytically that unrotated Petz recovery strictly violates the corrected Fawzi–Renner
inequality on non-commuting states via an explicit rank-2 charge-conserving three-qubit family
ρABC (ε; c, s1 ): all O(ε2 ln(1/ε)) terms cancel identically to give I = 2(1 + c2 ) ln(2) ε2 + O(ε4 ln(1/ε)),
charge conservation forces exact block-diagonality
Petz error evaluates in
p √(G12 = 0), and the leading
√
√
closed form to Λ(s1 ) (c) = 4c2 + 52 − 2 − c (2 2 c + s1 )2 + 1. At c = 2 2, s1 = −1, the nested
√
radical collapses to an integer yielding r > 1.0488 > 1; at c = 2, flipping a single relative sign
s1 7→ −s1 leaves the leading CMI 6 ln(2) ε2 invariant while jumping the Petz ratio by > 2.45× from
r(+) < 0.452 < 12 to r(−) > 1.109 > 1 (Theorems 3.2–3.4). Full-rank positive-definite perturbations
(δ = 10−5 ) preserve rPetz = 1.0560 > 1 while universal rotated Petz achieves runiv = 0.7319 < 1.
2. Interacting 1D Ising Collar Pinching, Araki Contraction, and Surplus Suppression: For
the open 1D mixed-field Ising chain, we prove stoquasticity (Metzler off-diagonal positivity of −HIsing
for hx ≥ 0), single-site collar pinching, an exact high-temperature collar-pinching degree bound
2 2 2 2 6
I(A : C|B) = O(β 4w+2 ) with exact w = 1 leading coefficient 45
J1 J2 hx β independent of hz , Araki
imaginary-time commutator support radius and geometric tail contraction, Petz relative-entropy
surplus exponential ratio suppression, and exact Jordan–Wigner dispersion and Matsubara gap
monotonicity (Theorems 4.1–4.4).
3. Regenerable 1D Mixed-Field Ising Benchmarks (N ∈ {8, 9, 10}): Exact diagonalization across
integrable (hz = 0) and non-integrable (hz = 0.5) regimes with censored log-slope fits (ymin = 10−12 ,
2 6
n ≥ 3) confirms 45
β pinching at w = 1, αPetz ≈ 2αCMI surplus suppression at hz = 0, and universal
compliance with the corrected Fawzi–Renner scale across all 146 grid points: the global maximum is
rPetz = 0.61583 at (N = 10, hz = 0.5, β = 5, w = 1) (> 38% margin), with universal twirled Petz
giving rtwirled = 0.62840 while an untwirled large-angle rotation (t = 4) reaches r = 1.1090 > 1.
4. Conditional Entanglement Wedge Reconstruction and Deformed 3-Qutrit AQEC: Separating the proved quantum-information layer from holographic bulk–boundary interface assumptions,
we prove the Horodecki–Horodecki–Horodecki Haar-average fidelity bound, worst-case code-state
Choi dominance, Heisenberg observable reconstruction bounds, collar-width exponential EWR
suppression, a sharp three-qubit classical repetition code obstruction proving reference entanglement is indispensable (Iτ (A : C|B) = 0 yet IΦ (R : C|AB) = ln 2), and an exact analytically
solvable deformed three-qutrit holographic AQEC code generalizing
Almheiri–Dong–Harlow
with

√
√
Petz
closed-form Petz entanglement fidelity Fent
(η) = 9 + 2(1 + 1 + η + 1 − η)2 /27, strict degradation for η ̸= 0, exact perturbative half-ratio 12 , and two all-rational Pythagorean witnesses
563
4259
(η = 24
⇒ Fent = 675
, F̄ = 197
; η = 120
⇒ Fent = 4563
, F̄ = 1445
; Theorems 6.1–6.3).
25
225
169
1521

1


All 44 headline algebraic, combinatorial, spectral, and witness declarations across four standalone
zero-Mathlib Lean 4.36.0 modules compile with -DwarningAsError=true, zero sorry, zero warnings,
zero native_decide, and axioms strictly within [propext, Classical.choice, Quot.sound], paired
with an AST-audited zero-float exact rational/SymPy verification suite (4/4 suites, 5/5 pytest -W
error) and a fully regenerable numerical benchmark pipeline.

1

Introduction, Epistemic Calibration, and v1-to-v2 Audit

A central program in quantum many-body physics and quantum information theory is to link spatial decay
of correlations in an interacting state ρABC on a tripartition A–B–C (where B is a geometric collar of
width w separating A from C) to the operational recoverability of ρABC from its marginal ρAB via a local
recovery channel RB→BC acting strictly on the collar B [7, 10, 11, 13, 3]. For quasi-free (Gaussian) states,
Wick’s theorem collapses multi-point correlations to two-point functions, whereas for genuinely interacting
non-Gaussian quantum states, conditional mutual information (CMI)
Iρ (A : C|B) := S(ρAB ) + S(ρBC ) − S(ρB ) − S(ρABC )

(1)

provides the canonical non-Gaussian measure of conditional independence, where S(σ) = − Tr(σ ln σ)
denotes the von Neumann entropy in natural units (ln).

1.1

Epistemic Audit of Version 1 and Non-Duplication with Sibling Work

Version 1 of ARR-2026-7RASMSMHWW8PM9S8 proposed a CMI-organized clustering–recovery bridge for interacting Gibbs states, benchmarked the explicit Petz recovery map PB→BC on the 1D mixed-field Ising
chain, and sketched a conditional link to entanglement wedge reconstruction (EWR). Subsequent audit
of Version 1 identified a critical factor-of-2 error in the Fawzi–Renner scale under the squared-fidelity
p√ √ 2
Petz
convention Fsq (ρ, σ) = Tr
ρσ ρ : Version 1 compared − ln Fsq
against I/2 rather than I, producing
an apparent “mild overshoot” (rv1 ≈ 1.23–1.26) in the low-temperature, minimal-collar, non-integrable
Ising regime (hz = 0.5, β = 5, w = 1). Against the corrected Fawzi–Renner scale − ln Fsq ≤ I, that
apparent overshoot vanishes completely (r ≈ 0.616), and Version 1’s empirical claim of an Ising-chain
Petz–Fawzi–Renner gap is explicitly withdrawn.
This raises a much sharper mathematical question: once the factor-of-2 bug is fixed, does unrotated Petz
Petz
recovery actually obey − ln Fsq
≤ I(A : C|B) for all quantum states, or does a genuine non-commuting
separation persist—and why do stoquastic 1D Ising Gibbs chains sit so far below r = 1? Version 2 answers
both halves definitively, while upgrading the analytical Gibbs-collar mechanism, the regenerable ED
benchmark suite, and the conditional EWR application to fully proved, machine-checked theorems. Table 1
summarizes every Version 1 deficiency and its Version 2 resolution.
Strict Non-Duplication with Companion Record ARR-2025-6NR077ZRZ19NJ8RG. Companion record
ARR-2025-6NR077ZRZ19NJ8RG [6] investigates why naive two-point clustering fails to imply recovery (via
global-parity states, antisymmetric Werner data-hiding states, K-copy multiplicity collapse, and 1D classical
Ising Chebyshev obstructions), analyzes Lieb’s triple-matrix defect I = D(ρ∥σ MP ) − ln Z, and constructs
normal-MPS/AKLT and commuting-Gibbs/Dobrushin bridges. The present manuscript is mathematically
disjoint: we take CMI clustering as the starting point and establish (i) the exact classical vs. non-commuting
separation between unrotated and universal rotated Petz maps across the corrected Fawzi–Renner threshold
2 6
r = 1; (ii) the high-temperature collar-pinching (4w + 2 degree, 45
β ), Araki-contraction, and Petz-surplus
mechanism of the non-commuting 1D mixed-field Ising chain with full ED/rotated/twirled controls; and (iii)
the rigorous conditional EWR chain, reference-entanglement obstruction, and deformed 3-qutrit holographic
AQEC code.

2

Fidelity Conventions and Classical Petz Sharpness

Let HABC = HA ⊗ HB ⊗ HC be a finite-dimensional tripartite Hilbert space and let ρ = ρABC be a density
operator on HABC with marginals ρAB = TrC ρ, ρBC = TrA ρ, and ρB = TrAC ρ. Throughout this paper
we adopt the squared Uhlmann fidelity and trace distance:
 q√ √ 2
1
Fsq (ρ, σ) := Tr
ρ σ ρ = f (ρ, σ)2 ,
T (ρ, σ) := ∥ρ − σ∥1 ,
(2)
2

2


Table 1: Point-by-point audit of Version 1 shortcomings and their formal resolution in Version 2.
v1 Issue / Gap

What Was Flawed or Missing in v1

Exact Resolution in v2 (Lean 4.36.0 +
SymPy)

Fawzi–Renner
factor-of-2 convention

Compared − ln Fsq against I/2, creating a
spurious r ≈ 1.23–1.26 overshoot in the
non-integrable Ising chain.

Explicitly retracted. Proved squared vs. root
fidelity conversion − ln Fsq ≤ I (Thm. 2.1);
recomputed Ising hardest point gives
r = 0.61583 < 1 (> 38% margin, Table 4).

Unrotated vs. rotated
Petz separation

Left open whether unrotated Petz can violate
the corrected bound − ln Fsq ≤ I at all, or
whether r ≤ 1 always holds.

Resolved cleanly: proved r ≤ 1 universally for
classical/commuting states (Thm. 2.2), and
constructed an exact closed-form 3-qubit
charge-conserving witness proving r > 1.109 > 1
and a > 2.45× sign-flip jump at identical CMI
(Thms. 3.2–3.4).

Interacting Ising
mechanism

Treated the Ising chain mainly numerically
without explaining why I ∼ β 6 at w = 1 or why
rPetz (w) decays in w.

Proved Metzler positivity, single-site collar
pinching, the 4w + 2 degree bound, exact w = 1
2 2 2 2 6
J1 J2 hx β , Araki tail contraction,
coefficient 45
Petz surplus ratio suppression, and
JW/Matsubara gap scaling (Thms. 4.1–4.4).

Conditional EWR and
holographic AQEC

Stated a prose-level conditional EWR link
without quantifying code-dimension scaling,
reference-entanglement necessity, or a solvable
non-exact holographic model.

Proved HHH Haar-average conversion,
worst-case Choi dominance, Heisenberg
observable and collar EWR bounds, the 3-qubit
classical repetition code obstruction (Iτ = 0 vs.
IΦ = ln 2), and the exact deformed 3-qutrit
holographic AQEC code with rational
Pythagorean witnesses (Thms. 6.1–6.3).

Formal verification
and reproducibility

No formal Lean 4 proofs, no AST zero-float
audit, and no CI-verified artifact suite.

44 audited declarations across 4 standalone
zero-Mathlib Lean 4.36.0 modules
(-DwarningAsError=true, 0 sorry, core axioms
only) + 4 zero-float SymPy/Fraction suites (5/5
pytest -W error) + regenerable ED pipeline.

where f (ρ, σ) := Tr

p√

ρσ

√

ρ ∈ [0, 1] is the root fidelity. On the support of ρB , the explicit (unrotated)
[t]

Petz recovery map PB→BC and the rotated Petz family PB→BC (t ∈ R) are defined by [16, 17, 10]
 1/2
1/2
−1/2
−1/2
PB→BC (XB ) := ρBC ρB XB ρB ⊗ IC ρBC ,
 (1−it)/2
[t]
(1+it)/2
−(1+it)/2
−(1−it)/2
PB→BC (XB ) := ρBC
ρB
XB ρB
⊗ IC ρBC
,

(3)
(4)

with pseudoinverses taken on supp(ρB ) (extended trivially on ker ρB to make each map CPTP). The
universal rotated (twirled) Petz map of Junge–Renner–Sutter–Wilde–Winter [10] averages P [t] against the
−1
explicit probability density β0 (t) = π2 cosh(πt) + 1
:
Z ∞
Z ∞
[t]
:=
Runiv
β
(t)
P
dt,
β0 (t) dt = 1.
(5)
0
B→BC
B→BC
−∞

−∞

For any recovery channel RB→BC acting as idA ⊗RB→BC on ρAB , we define the theorem-facing recovery
ratio


− ln Fsq ρABC , (idA ⊗RB→BC )(ρAB )
:=
rR (ρ)
Iρ (A : C|B) > 0 .
(6)
Iρ (A : C|B)
Theorem 2.1 (Fawzi–Renner Squared-Fidelity Scale and Fuchs–van de Graaf Conversion). Let ρABC
be any finite-dimensional tripartite state and RB→BC any CPTP recovery map with recovered state σ =
(idA ⊗RB→BC )(ρAB ).
(i) (Factor-of-2 Conversion; squared_vs_root_fidelity_factor) Because − ln Fsq (ρ, σ) = −2 ln f (ρ, σ),
the root-fidelity Fawzi–Renner bound − ln f (ρ, σ) ≤ 21 Iρ (A : C|B) is algebraically equivalent to
− ln Fsq (ρ, σ) ≤ Iρ (A : C|B),

i.e.,

rR (ρ) ≤ 1.

(7)

By [7, 10], the universal rotated Petz map (5) satisfies (7) for every finite-dimensional state ρABC .
(ii) (Fuchs–van de Graaf Conversion; fuchs_vdg_squared_fidelity) Whenever (1 − T )2 ≤ Fsq (the lower
Fuchs–van de Graaf inequality
[8]), we have 1 − Fsq ≤ T (2 − T ). Conversely, the upper Fuchs–van de
p
Graaf inequality T ≤ 1 − Fsq combined with 1 − x ≤ − ln x (x ∈ (0, 1]) and (7) gives
q
q
q
T (ρ, σ) ≤ 1 − Fsq (ρ, σ) ≤ − ln Fsq (ρ, σ) ≤ Iρ (A : C|B).
(8)
3


In particular, exponential
Markov decay Iρ (A : C|B) ≤ Ke−αw implies both − ln Fsq (ρ, σ) ≤
√ geometric
−αw
−αw/2
Ke
and T (ρ, σ) ≤ K e
.
Proof. For (i), Fsq = f 2 ∈ (0, 1] gives − ln Fsq = 2(− ln f ); multiplying − ln f ≤ I/2 by 2 > 0 yields
− ln Fsq ≤ I. For (ii), expandingp
(1−T )2 = 1−2T p
+T 2 ≤ Fsq immediately gives 1−Fsq ≤ 2T −T 2 = T (2−T ).
For the upper chain, T (ρ, σ) ≤ 1 − f (ρ, σ)2 = 1 − Fsq (ρ, σ) is the standard Fuchs–van de Graaf upper
bound [8], and 1 − x ≤ − ln x for x ∈ (0, 1] follows from concavity of ln at 1.
Before testing non-commuting quantum states, we establish the exact behavior of unrotated Petz
recovery on classical (and commuting) states: there, no rotation is ever needed, rP ≤ 1 holds universally
and sharply, and near-Markov perturbations universally converge to rP → 12 .
Theorem 2.2 (Classical (Product-Basis Commuting) Petz Ceiling, Exact Saturation, and Near-Markov
Half-Ratio). Let p(a, b, c) be any finite classical joint probability distribution on A × B × C (equivalently,
a tripartite quantum state ρABC diagonal in a product eigenbasis; general non-diagonal commuting localHamiltonian Gibbs states are not covered by this classical theorem). The unrotated Petz map reduces to the
classical Bayesian Markov extension
q(a, b, c) :=

pAB (a, b) pBC (b, c)
pB (b)


pB (b) > 0 ,

(9)

and satisfies:
(i) (Normalization;
classical_markov_extension_normalized) One has
P
q(a,
b,
c)
=
1.
a,b,c

P

c q(a, b, c) = pAB (a, b) and

(ii) (Universal Ceiling rP ≤ 1; renyi_half_kl_kernel, renyi_half_le_kl_weighted) For every classical
distribution p,
− ln Fsq (p, q) = D1/2 (p∥q) ≤ D1 (p∥q) = Ip (A : C|B),
(10)
P√
P
where D1/2 (p∥q) = −2 ln
pq is the Rényi- 12 divergence and D1 (p∥q) =
p ln(p/q) is the Kullback–
Leibler divergence.
(iii) (Exact Ceiling Attainment; classical_correlated_bit_exact_ceiling) On the maximally correlated
bit with trivial collar p(0, 0, 0) = p(1, 0, 1) = 12 , we have q(a, 0, c) = 14 for all a, c ∈ {0, 1}, Fsq (p, q) =
p
p
( 1/8 + 1/8)2 = 12 , and − ln Fsq (p, q) = ln 2 = Ip (A : C|B), so rP = 1 exactly.
(iv) (Universal Perturbative Half-Ratio; chi2_perturbative_half_ratio) Let q be a strictly positive Markov
distribution
(q = qAB qBC /qB ), and let pε =
satisfying
P
Pq(1 + εδ) be a marginal-preserving perturbation
P
2
qδ 2 > 0.
c q(a, b, c)δ(a, b, c) = 0 for all (a, b) and
a q(a, b, c)δ(a, b, c) = 0 for all (b, c), with χ :=
1 2 2
Then pε has exact Petz Markov extension qε ≡ q, with Ipε (A : C|B) = D1 (pε ∥q) = 2 χ ε + O(ε3 ) and
− ln Fsq (pε , q) = 41 χ2 ε2 + O(ε3 ), whence
lim

ε→0+

1/4
1
− ln Fsq (pε , qε )
=
= .
Ipε (A : C|B)
1/2
2

(11)

More generally, for any perturbation pP
ε = q(1 + εδ) whose conditional projection δ⊥ := δ − Eq [δ|AB] −
2
Eq [δ|BC]+Eq [δ|B] is nonzero (χ2⊥ :=
qδ⊥
> 0), updating to the Petz extension qε = pε,AB pε,BC /pε,B
1 2 2
3
yields Ipε = 2 χ⊥ ε + O(ε ) and − ln Fsq (pε , qε ) = 14 χ2⊥ ε2 + O(ε3 ), preserving (11). In particular, the
one-parameter binary XOR family pη (a, 0, c) = 1−η
1a=c + η2 1a̸=c (η ∈ (0, 12 )) has I = ln 2 + η ln η +
p
p
22
(1 − η) ln(1 − η) and Fsq =
(1 − η)/2 + η/2 , interpolating smoothly from rP → 12 (η → 12 ) to
+
rP → 1 (η → 0 ).
P
Proof. (i) Summing over c gives c pAB (a, b)pBC (b, c)/pB (b) = pAB (a, b)pB (b)/pB (b) = pAB (a, b). (ii)
P
p(a,b,c)pB (b)
Direct expansion gives D1 (p∥q) =
p(a, b, c) ln pAB
= Ip (A : C|B). For the Bhattacharyya
p
p (a,b)pBC (b,c)
P
coefficient B(p, q) = x:p(x)>0 p(x) q(x)/p(x) = Fsq (p, q), Jensen’s inequality applied to the concave
function u 7→ ln u yields
s
s
X
X
q(x)
q(x) X
p(x)
− ln Fsq (p, q) = −2 ln
p(x)
≤ −2
p(x) ln
=
p(x) ln
= D1 (p∥q).
p(x)
p(x)
q(x)
x
x
x
At the algebraic
p kernel level (verified in Lean 4 as renyi_half_kl_kernel and renyi_half_le_kl_weighted),
setting sx = q(x)/p(x) gives 2(sx − 1) ≤ s2x − 1 identically because (sx − 1)2 ≥ 0; weighting by px
4


P√
certifies the Bhattacharyya normalization
px qx ≤ 1 (equivalently D1/2 (p∥q) ≥ 0), while the upper
bound D1/2 (p∥q) ≤ D1 (p∥q) follows from Jensen’s inequality above. (iii) For p(0, 0, 0) = p(1, 0, 1) = 12 , the
q
q
p
marginals are pAB (a, 0) = pBC (0, c) = 12 and pB (0) = 1, so q(a, 0, c) = 14 . Thus Fsq = 12 · 14 + 12 · 14 =
p
P
2 1/8,
P squaring to 4/8 = 1/2, while Ip (A : C|B) = ln 2 + ln 2 − 0 − ln 2 = ln 2. (iv) Under c qδ = 0
and a qδ = 0, the marginals of pε equal qAB , q√
BC , qB identically, so qε ≡ q and Ipε (A
P: C|B) = D1 (pε ∥q).
qδ = 0, we obtain
Using (1 + u) ln(1 + u) = u + 12 u2 + O(u3 ) and 1 + u = 1 + 12 u − 18 u2 + O(u3 ) with
P √
1 2 2
1 2 2
1 2 2
3
3
D1 (pε ∥q) = 2 χ ε + O(ε ) and
q 1 + εδ = 1 − 8 χ ε + O(ε ), hence Fsq = 1 − 4 χ ε + O(ε3 ) and
1 2 2
3
− ln Fsq = 4 χ ε + O(ε ), giving ratio (1/4)/(1/2) = 1/2. For a general
perturbation pε = q(1 + εδ),
P
expanding qε = pε,AB pε,BC /pε,B yields pε /qε = 1 + εδ⊥ + O(ε2 ) with
qε δ⊥ = O(ε), reducing immediately
to the same χ2⊥ expansion. Substituting η = 12 − u in the XOR family (which preserves uniform marginals
qAB = qBC = 12 ) yields I = 2u2 + O(u4 ) and − ln Fsq = u2 + O(u4 ).

3

Exact Analytical Refutation of the Unrotated Petz Fawzi–
Renner Bound

Petz
Theorem 2.2 shows that any violation of − ln Fsq
≤ Iρ (A : C|B) is a strictly non-commuting quantum
phenomenon. In this section we construct an explicit, analytically solvable three-qubit family proving
that unrotated Petz strictly violates the corrected Fawzi–Renner bound, and isolating a sharp sign-flip
mechanism that leaves leading-order CMI unchanged while shifting rP across r = 1 by more than a factor
of 2.45.

Definition 3.1 (Two-Vector Charge-Conserving Three-Qubit Family). On HABC = (C2 )⊗3 with computational basis |abc⟩ (a, b, c ∈ {0, 1}) and total charge operator Q := nA + nB + nC (nX |x⟩ = x|x⟩), for
parameters ε > 0, c > 0, and relative sign s1 ∈ {−1, +1}, define two unnormalized vectors in distinct charge
sectors (Q = 1 and Q = 2):

|v1 ⟩ := |010⟩ + ε|100⟩ + s1 ε|001⟩,
|v2 ⟩ := cε |011⟩ + |110⟩ ,
(12)
and the rank-2 tripartite density operator
ρABC (ε; c, s1 ) :=


1
|v1 ⟩⟨v1 | + |v2 ⟩⟨v2 | ,
Z

Z := 1 + 2(1 + c2 )ε2 .

(13)

For δ ∈ (0, 1), its full-rank strictly positive-definite regularization is ρδ := (1 − δ)ρABC + 8δ I8 .
Theorem 3.2 (Exact Closed-Form Marginals, Block Square Root, and Charge-Sector Decoupling). For all
ε > 0, c > 0, and s1 ∈ {−1, +1}, the state (13) satisfies:
(i) (Orthogonality and Marginals; charge_sector_orthogonality) ⟨v1 |v2 ⟩ = 0, ∥v1 ∥2 = 1 + 2ε2 , ∥v2 ∥2 =
2c2 ε2 , and the unnormalized reduced states are

ZρB = diag 2ε2 , 1 + 2c2 ε2 ,
(14)


2 2
1+c ε
ε
ZρAB = ε2 |00⟩⟨00| + c2 ε2 |11⟩⟨11| +
,
(15)
ε
ε2 {|01⟩,|10⟩}
 2

ε
s1 ε
ZρBC = ε2 |00⟩⟨00| + c2 ε2 |11⟩⟨11| + Mblock ,
Mblock :=
.
(16)
s1 ε 1 + c2 ε2 {|01⟩,|10⟩}
(ii) (Perfect-Square Determinant and Exact Matrix Square Root; marginal_2x2_det_perfect_square,
marginal_2x2_trace_plus_2sqrt_det, marginal_2x2_sqrt_verified) The 2 × 2 block
√ Mblock has
exact perfect-square determinant det Mblock = c2 ε4 , trace-plus-root identity Tr Mblock + 2 det Mblock =
1 + (1 + c)2 ε2 , and exact positive semidefinite square root


1
(1 + c)ε2
s1 ε
1/2
.
(17)
Mblock = p
s1 ε
1 + c(1 + c)ε2
1 + (1 + c)2 ε2
(At c = 2, ε = 14 , the denominator is all-rational via the (3, 4, 5) Pythagorean triple: 1 + (1 + c)2 ε2 = 25
16 .)
(iii) (Exact Block-Diagonality of Petz Fidelity; petz_fidelity_offdiag_vanishes) Because ρAB , ρB , and
ρBC commute with the local charge operators nA + nB , nB , and nB + nC respectively, the unrotated
5


Petz output σP := (idA ⊗PB→BC )(ρAB ) commutes with Q. Consequently, the 2 × 2 fidelity matrix
Gij := Z1 ⟨vi |σP |vj ⟩ (i, j ∈ {1, 2}) has G12 = G21 = 0 identically, and the exact Petz squared fidelity is
Petz
Fsq
(ε; c, s1 ) =

p
2
p
G11 + G22 .

(18)

Proof. (i) Every computational basis component of |v1 ⟩ has Hamming weight 1 while every component of
|v2 ⟩ has Hamming weight 2, so ⟨v1 |v2 ⟩ = 0 and ∥v1 ∥2 + ∥v2 ∥2 = (1 + 2ε2 ) + 2c2 ε2 = Z. Computing partial
traces explicitly:
ZρAB = (|01⟩ + ε|10⟩)(⟨01| + ε⟨10|) + ε2 |00⟩⟨00| + c2 ε2 |01⟩⟨01| + c2 ε2 |11⟩⟨11|,
ZρBC = (|10⟩ + s1 ε|01⟩)(⟨10| + s1 ε⟨01|) + ε2 |00⟩⟨00| + c2 ε2 |11⟩⟨11| + c2 ε2 |10⟩⟨10|,
which gives (15)–(16), and tracing A from ZρAB yields√ZρB = diag(2ε2 , 1 + 2c2 ε2 ). (ii) Since s21 = 1,
det Mblock = ε2 (1 + c2 ε2 ) − ε2 = c2 ε4 . Hence Tr Mblock + 2 det Mblock = 1 + (1 + 2c + c2 )ε2 = 1 + (1 + c)2 ε2 .
Letting Sblock denote the numerator matrix in (17), direct multiplication yields:

2
(Sblock
)11 = (1 + c)2 ε4 + ε2 = ε2 1 + (1 + c)2 ε2 ,


2
(Sblock
)12 = s1 ε (1 + c)ε2 + 1 + c(1 + c)ε2 = s1 ε 1 + (1 + c)2 ε2 ,
2

2
(Sblock
)22 = ε2 + 1 + c(1 + c)ε2 = (1 + c2 ε2 ) 1 + (1 + c)2 ε2 ,
and Sblock has positive trace and positive determinant cε2 (1 + (1 + c)2 ε2 ) > 0, proving (17). (iii) On

√
√
√
2 ⟩⟨v2 |
1 ⟩⟨v1 |
the support span{|v1 ⟩, |v2 ⟩}, ρ = √1Z |v∥v
+ |v∥v
, so the nonzero spectrum of ρ σP ρ coincides
1∥
2∥
−1/2

with that of the 2 × 2 Gram matrix Gij = Z1 ⟨vi |σP |vj ⟩. Since ρAB commutes with nA + nB , ρB
1/2
commutes with nB , and ρBC commutes with nB + nC , every Kraus factor preserves Q = nA + nB + nC ,
so QσP = σP Q. Therefore 1 · G12 = Z1 ⟨Qv1 |σP |v2 ⟩ = Z1 ⟨v1 |σP |Qv2 ⟩ = 2 · G12 , forcing G12 = 0 and
√
√
√
Petz
Fsq
= (Tr G)2 = ( G11 + G22 )2 .
Theorem 3.3 (Exact Asymptotic CMI Cancellation and Closed-Form Petz Coefficient Λ(s1 ) (c)). For every
c > 0 and s1 ∈ {−1, +1}, as ε → 0+ :
(i) (Exact Leading CMI) Every O(ε2 ln(1/ε)) term cancels identically, yielding

Iρ (A : C|B) = 2(1 + c2 ) ln(2) ε2 + O ε4 ln(1/ε) .

(19)

(ii) (Exact Leading Petz Error; asymptotic_radicand_identity) The diagonal Gram entries expand as

5 √ 
G11 = 1 + −4c2 − + 2 ε2 + O(ε4 ),
2

G22 =


c2  √
(2 2 c + s1 )2 + 1 ε4 + O(ε6 ),
4

(20)

Petz
so − ln Fsq
(ε; c, s1 ) = Λ(s1 ) (c) ε2 + O(ε4 ) with exact closed-form coefficient

Λ(s1 ) (c) = 4c2 +

q √
5 √
− 2 − c (2 2 c + s1 )2 + 1,
2

(s1 )
r∞
(c) := lim+ rP (ε; c, s1 ) =
ε→0

Λ(s1 ) (c)
. (21)
2(1 + c2 ) ln 2

Proof. (i) The nonzero eigenvalues of Zρ, ZρB , and ZρAB (which is isospectral to ZρBC ) are:
• Zρ: {1 + 2ε2 , 2c2 ε2 };
• ZρB : {2ε2 , 1 + 2c2 ε2 };
• ZρAB and ZρBC : {ε2 , c2 ε2 , ν+ , ν− }, where ν+ ν− = det Mblock = c2 ε4 and ν+ + ν− = 1 + (1 + c2 )ε2 ,
so ν− = c2 ε4 + O(ε6 ) and ν+ = 1 + (1 + c2 )ε2 − c2 ε4 + O(ε6 ).
Using h(x) = −x ln x and the expansion h(aε2 /Z) = aε2 ln(1/ε2 ) − a ln(a) ε2 + O(ε4 ln(1/ε)) together with
h((1 + uε2 )/Z) = (Z − 1 − uε2 ) + O(ε4 ) (since (1 + uε2 )/Z = 1 − (2 + 2c2 − u)ε2 + O(ε4 )), we evaluate
I = 2S(ρAB ) − S(ρB ) − S(ρ):
• Coefficient of ε2 ln(1/ε2 ): 2(1 + c2 ) − 2 − 2c2 = 0.
• Linear entropy contribution from the near-1 eigenvalues: 2(1 + c2 ) − 2 − 2c2 = 0.
• Residual −a ln a terms: 2(−1 ln 1 − c2 ln c2 ) − (−2 ln 2) − (−2c2 ln(2c2 )) = −2c2 ln c2 + 2 ln 2 + 2c2 ln 2 +
2c2 ln c2 = 2(1 + c2 ) ln 2.
6


Since h(ν− /Z) = O(ε4 ln(1/ε)), this establishes (19).
(ii) Using the exact formulas (14)–(17), define the rescaled vectors |wj ⟩ := (IA ⊗ (ZρBC )1/2 )|vj ⟩ and
the operator
M1 := (IA ⊗ (ZρB )−1/2 )(ZρAB )(IA ⊗ (ZρB )−1/2 ), so Gjj = Z −2 ⟨wj |M1 ⊗ IC |wj ⟩. Writing
p
D := 1 + (1 + c)2 ε2 = 1 + 12 (1 + c)2 ε2 + O(ε4 ) and reading off the components directly from (17):

s1 ε 1 + (1 + c)ε2
1 + c(1 + c)ε2 + s21 ε2
|w1 ⟩ =
|010⟩ +
|001⟩ + ε2 |100⟩,
D
D

cε 1 + c(1 + c)ε2
s1 cε2
|w2 ⟩ = c2 ε2 |011⟩ +
|110⟩ +
|101⟩.
D
D
2 2

c ε
On the two-qubit space AB, M1 is block-diagonal with (M1 )00,00 = 12 , (M1 )11,11 = 1+2c
2 ε2 , and 2 × 2 block
on {|01⟩, |10⟩} given by


1 + c2 ε2
1
p
 1 + 2c2 ε2
2(1 + 2c2 ε2 ) 
.
(M1 ){|01⟩,|10⟩} = 


1
1
p
2
2
2
2(1 + 2c ε )

Evaluating Z −2 ⟨w1 |M1 ⊗ IC |w1 ⟩ to O(ε2 ):
2 1+c2 ε2
2
2
4
• |010⟩ diagonal term: Z −2 D−2 1 + (c2 + c + 1)ε2 · 1+2c
2 ε2 = 1 + (−4c − 3)ε + O(ε );
√
• |010⟩ ↔ |100⟩ cross term: 2 · √12 · ε2 + O(ε4 ) = 2 ε2 + O(ε4 );
• |001⟩ diagonal term: 21 · (s1 ε)2 + O(ε4 ) = 12 ε2 + O(ε4 );
• |100⟩ diagonal term: O(ε4 ).
√
Summing yields G11 = 1 + (−4c2 − 52 + 2)ε2 + O(ε4 ). Similarly, evaluating Z −2 ⟨w2 |M1 ⊗ IC |w2 ⟩ at leading
order O(ε4 ):
• |011⟩ term: c4 ε4 ; |110⟩ term: (cε)2 · c2 ε2 = c4 ε4 ;
√
• |011⟩ ↔ |101⟩ cross term (on AB between |01⟩ and |10⟩ with C = |1⟩): 2(c2 ε2 )(s1 cε2 ) √12 = s1 2 c3 ε4 ;
• |101⟩ term: 21 (s1 cε2 )2 = 12 c2 ε4 .
√
√


2
Summing yields G22 = c2 2c2 + s1 2 c + 12 ε4 + O(ε6 ) = c4 8c2 + 4s1 2 c + 2 ε4 + O(ε6 ). By the algebraic
√
√
identity 8c2 + 4s1 2 √
c + 2 =√
(2 2 c + s1 )2 + 1 (verified in Lean 4 as asymptotic_radicand_identity), we
√
√
Petz
obtain (20). Finally, G11 + G22 = 1+( 12 a11 + a22 )ε2 +O(ε4 ) implies Fsq
= 1+(a11 +2 a22 )ε2 +O(ε4 ),
√
Petz
whence − ln Fsq
= (−a11 − 2 a22 )ε2 + O(ε4 ) = Λ(s1 ) (c)ε2 + O(ε4 ).
Theorem 3.4 (Certified Unrotated Petz Violations and the > 2.45× Sign-Flip Dichotomy). In the
two-vector family (13):
√
√
(i) (Integer Radical
Collapse at c = 2 2; unrotated_petz_violation_c_2sqrt2)
At c = 2 2 and
√
√
s1 = −1, (2 2 c − 1)2 + 1 = 72 + 1 = 50, so c 50 = 20 is an exact integer, giving
√
√
√
29 √
29/2 − 2
1048
(−)
(−)
Λ (2 2) =
− 2,
r∞ (2 2) =
>
> 1 (≈ 1.0488).
(22)
2
18 ln 2
1000
√
√
(ii) (Sign-Flip Dichotomy at c = 2; unrotated_petz_sign_flip_gap_c_sqrt2) At c = 2, both signs
s1 = ±1 share the exact same leading CMI I = 6 ln(2) ε2 + O(ε4 ln(1/ε)), yet:
√
√
√
21 √
1109
(−)
Λ(−) ( 2) =
− 2 − 2 5,
r∞
( 2) >
> 1 (≈ 1.1093),
(23)
2
1000
√
√
√
21 √
452
1
(+)
s1 = +1 : Λ(+) ( 2) =
− 2 − 2 13,
r∞
( 2) <
<
(≈ 0.4508),
(24)
2
1000
2
(−) √
(+) √
producing a certified jump ratio r∞ ( 2)/r∞ ( 2) > 245
100 = 2.45 from a single sign flip s1 7→ −s1 .
s1 = −1 :

(iii) (Strict Full-Rank Persistence) For every ε, c > 0, the marginals ρB = Z −1 diag(2ε2 , 1 + 2c2 ε2 ) and
−1/2
1/2
ρBC (with det Mblock = c2 ε4 > 0) are already strictly positive definite at δ = 0, so ρδ,B , ρδ,BC ,
the Petz output σP (ρδ ), Fsq , and Iρδ (A : C|B) are continuous as δ → 0+ with no pseudoinverse
discontinuity. Consequently, the strict violation rP > 1 persists for strictly positive-definite states
ρδ = (1 − δ)ρABC + 8δ I8 (δ > 0 sufficiently small), whereas the universal rotated Petz map (5) satisfies
runiv (ρδ ) ≤ 1 everywhere.
7


Table 2: Finite-ε and strictly positive-definite (δ > 0) realizations of the two-vector charge-conserving witness
(13), comparing unrotated Petz (rP ) against universal rotated Petz (runiv , 81-point quadrature).
c
1.5
2.0
√
√2
√2
√2
2 2

ε
0.05
0.05
0.05
0.01
0.01
0.01

s1

δ

Iρ (A : C|B)

Petz
− ln Fsq

−1
−1
−1
−1
+1
−1

10−5

1.1397 × 10−2

1.2036 × 10−2

10−5
0
0
0
0

1.7485 × 10−2
1.0550 × 10−2
4.1640 × 10−4
4.1640 × 10−4
1.2487 × 10−3

1.8172 × 10−2
1.1406 × 10−2
4.6116 × 10−4
1.8748 × 10−4
1.3068 × 10−3

(a) Exact 2-vector charge-conserving dichotomy (ε → 0 + )

− 2 = 1.0488
c = 2√ 2 : 29/2
18ln 2
√

0.8
Fawzi–Renner scale (r = 1)
Near-Markov classical limit (r = 1/2)
Unrotated Petz violation (r > 1)
Anti-aligned (s1 = −1): Λ(−)/I
Aligned (s1 = +1): Λ(+)/I
Universal rotated Petz (univ, s1 = −1)

0.4
0.5

1.0

1.5

2.0

2.5

runiv

1.0560
1.0393
1.0811
1.1075
0.4502
1.0465

8.3418 × 10−3

0.7319
0.7660
0.7474
0.7486
0.7465
0.8121

1.3394 × 10−2
7.8854 × 10−3
3.1171 × 10−4
3.1084 × 10−4
1.0141 × 10−3

Corrected FR bound (r = 1)

1.2

1.0

0.6

univ
− ln Fsq

(b) Strictly PD witness vs. Ising hardest point (N = 9, hz = 0.5, β = 5, w = 1)

c = √ 2 : r = 1.1093

Ratio −log Fsq/Iρ(A : C|B)

Recovery ratio r = −log Fsq/Iρ(A : C|B)

1.2

rP

3.0

Sector amplitude ratio c

3.5

4.0

1.232

1.056

1.0
0.8

0.732
0.616

0.6

0.627

0.653

0.628

0.4
0.2

4.5

0.0

PD witness PD witness Ising (hard) Ising (hard) Ising (hard) Ising (hard) v1 half-scale
Plain Petz Twirled Petz Plain (t = 0) Rot (t = 0.5) Rot (t = 1) Twirled artifact (2r)

(s )

Figure 1: Exact Petz–Fawzi–Renner separation vs. Ising controls. (a) Asymptotic recovery ratio r∞1 (c)
of the two-vector charge-conserving witness√(13): anti-aligned (s1 = −1,
= 1 across a
√ solid red) strictly breaches r √
broad window peaking above 1.109 at c = 2 and attaining√(29/2 − 2)/(18 ln 2) = 1.0488 at c = 2 2, whereas
aligned (s1 = +1, dashed blue) stays below r = 1/2 at c = 2 and universal rotated Petz (green circles) remains
strictly below 1 throughout. (b) Side-by-side comparison of the strictly positive-definite witness (δ = 10−5 ,
rP = 1.056 > 1 vs. runiv = 0.732) against the hardest 1D mixed-field Ising point (N = 9, hz = 0.5, β = 5, w = 1),
showing plain Petz (0.616), rotated Petz (t = 0.5, 1), twirled Petz (0.628), and the retracted v1 half-scale artifact
(2r = 1.232).

√
√
√
√
√
√
√
√
(−)
(+)
Proof. The exact values Λ(−) (2 2) = 29
( 2) = 21
( 2) = 21
2 − 2, Λ
2 − 2−2 5, and Λ
2√− 2−2 13
follow
by direct
< 2 < 1.4143,
√
√ substitution into (21). Using the exact rational enclosures 1.4142 P
∞
1
5 < 2.2361, 13 > 3.6055, and 0.69314 < ln 2 < 0.69315 (certified zero-float via ln 2 = 2 k=0 (2k+1)3
2k+1
with geometric remainder in src/exact_verify.py, and checked by pure integer arithmetic in Lean 4), all
four inequalities in (22)–(24) and the > 2.45× ratio follow by elementary rational cross-multiplication.
Table 2 and Figure 1 display the complete c-curve and exact finite-ε, full-rank (δ = 10−5 ) numerical
checks comparing unrotated Petz against the universal rotated Petz map (5). Notably, at (c = 1.5, ε =
0.05, s1 = −1, δ = 10−5 ), the strictly positive-definite state
√ has rP = 1.0560 > 1 while universal rotated
Petz achieves runiv = 0.7319 < 1. Moreover, for c = 2, ε = 0.01, flipping s1 from −1 to +1 moves
unrotated Petz from rP = 1.1075 to 0.4502 while universal rotated Petz stays nearly invariant (0.7486 vs.
0.7465).

4

Interacting 1D Ising Gibbs Collar Bridge: Stoquasticity, Collar
Pinching, and Araki Decay

Why does the 1D mixed-field Ising Gibbs state never exhibit the sign-flip Petz violation of Section 3, and
what governs both the high-temperature and finite-temperature decay of Iρ (A : C|B) and rP (w) with collar
width w? Consider the open N -site mixed-field Ising Hamiltonian
HIsing = −

N
−1
X
j=1

Jj Zj Zj+1 −

N
X

hx (j)Xj −

j=1

N
X
j=1

8

hz (j)Zj ,

ρβ =

e−βHIsing
,
Tr e−βHIsing

(25)


partitioned into contiguous blocks A = {1, . . . , LA }, collar B = {LA + 1, . . . , LA + w} of width w ≥ 1, and
C = {LA + w + 1, . . . , N } (uniform case: Jj ≡ J, hx (j) ≡ hx , hz (j) ≡ hz ). For finite-range 1D quantum
Gibbs states at arbitrary temperature β > 0 (and higher-dimensional lattice Gibbs states above threshold
temperature or in shielded small-region geometries), exponential CMI clustering Iρβ (A : C|B) ≤ Ke−αw
holds by Araki’s transfer/expansion theory and quantum Markovness theorems [2, 11, 13, 3]. Here we prove
five structural theorems tailored specifically to the collar geometry of (25).
Theorem 4.1 (Stoquasticity, Single-Site Collar Pinching, and the Exact 4w + 2 Degree Law). For the
open 1D mixed-field Ising Gibbs state (25) on A–B–C with collar width w = |B| ≥ 1:
(i) (Metzler / Stoquastic Positivity; metzler_offdiag_nonneg_ising) Whenever hx (j) ≥ 0 for all j,
every off-diagonal matrix element of −HIsing in the computational Z-basis equals either 0 or +hx (j) ≥ 0,
so e−βHIsing has entrywise non-negative entries in the Z-basis for all β ≥ 0 (and strictly positive entries
whenever hx (j) > 0 for all j and β > 0, exhibiting zero sign-problem interference in the computational
basis).
(ii) (Classical Factorization and Single-Site Collar Pinching; classical_ising_factorization_markov,
single_site_pinch_factorization) If either Je = 0 on any bond e ∈ Ecol (the w + 1 bonds touching
B: (LA , LA + 1), . . . , (LA + w, LA + w + 1)) or hx (j0 ) = 0 at a single collar site j0 ∈ B, then
Iρβ (A : C|B) = 0 identically for all β ∈ R and all choices of the remaining couplings and longitudinal
fields hz (j).
(iii) (Exact 4w + 2 High-Temperature Collar-Pinching Degree Law; collar_pinching_degree_bound) As
β → 0, Iρβ (A : C|B) is real-analytic in the rescaled variables (βJe , βhx (j), βhz (j)) and vanishes
whenever any of the w collar transverse fields hx (j) (j ∈ B) or any of the w + 1 collar-crossing bonds Je
(e ∈ Ecol ) vanishes. Because Iρβ (A : C|B) ≥ 0 everywhere, each vanishing hyperplane has multiplicity
at least 2, forcing
!
!
Y
Y

2
2
(βhx (j))
(βJe ) · Rw (β) = O β 4w+2 ,
Iρβ (A : C|B) =
(26)
j∈B

e∈Ecol

where 2w + 2(w + 1) = 4w + 2 (6, 10, 14 for w = 1, 2, 3 respectively) and Rw (β) is real-analytic at β = 0.
(iv) (Exact Three-Site w = 1 Leading Coefficient; three_site_ising_leading_coeff_pos) For the minimal three-site collar geometry N = 3 (A = {1}, B = {2}, C = {3}, w = 1) with H = −J1 Z1 Z2 −
J2 Z2 Z3 − hx X2 − hz (Z1 + Z2 + Z3 ), the exact Taylor expansion of the CMI at β = 0 is
Iρβ (A : C|B) =

2 2 2 2 6
J J h β + O(β 8 ),
45 1 2 x

(27)

strictly positive whenever J1 J2 hx β =
̸ 0 and completely independent of the longitudinal field hz at leading
order. (Adding transverse fields −hx (1)X1 − hx (3)X3 strictly inside A and C preserves single-site
pinching at j0 = 2 and hence leaves the O(β 6 ) leading term unchanged.)
Proof. (i) In the Z-basis, −Jj Zj Zj+1 −hz (j)Zj is diagonal, while −(−hx (j)Xj ) = +hx (j)Xj has off-diagonal
entries
Ising + cI has non-negative entries for large enough c, exp(−βHIsing ) =
P +h1x (j) ≥ 0. Since −βH
e−c k≥0 k!
(−βHIsing + cI)k has non-negative entries (and strictly positive entries whenever hx (j) > 0
connects the hypercube). (ii) If Je = 0 on some bond e inside or bordering B, then HIsing = HL +
HR commutes across a cut strictly separating A from C, so ρβ = ρL ⊗ ρR and
L Iρ (A : C|B) = 0. If
hx (j0 ) = 0 at a collar site j0 ∈ B, then Zj0 commutes with HIsing , so HIsing = z=±1 HL (z) + Hz (z) +

HR (z) where HL (z) acts on {1, . . . , j0 − 1} and HR (z) acts on {j0 + 1, . . . , N }. By exp(HL (z) + Hz (z) +
P
HR (z)) = eHL (z) eHz (z) eHR (z) (single_site_pinch_factorization), ρβ = z=±1 p(z) ρL|z ⊗ |z⟩⟨z|j0 ⊗
ρR|z is an exact quantum Markov chain, hence Iρβ (A : C|B) = 0. (iii) On a finite lattice, the map
g = (βJe , βhx (j), βhz (j)) 7→ ρβ (g) and all of its partial traces ρAB , ρBC , ρB are real-analytic into the
open cone of strictly positive-definite Hermitian
ρ0 = 2−N I > 0). By holomorphic
H matrices (at g = 0,
1
−1
functional calculus, A 7→ − Tr(A ln A) = − 2πi Γ z ln z Tr (zI − A)
dz (for a contour Γ in Re z > 0
enclosing Spec(A)) is real-analytic on the entire positive-definite cone regardless of eigenvalue degeneracies.
Hence Iρβ (A : C|B) is real-analytic in g near 0. By (ii), I vanishes identically on each coordinate
hyperplane gµ = 0 for the 2w + 1 coordinates µ ∈ B ∪ Ecol . Because I ≥ 0 everywhere by strong
subadditivity, the first derivative ∂gµ I must also vanish on {gµ = 0}; by analytic divisibility, gµ2 divides
I for every µ ∈ B ∪ Ecol , yielding (26) with total degree 2w + 2(w + 1) = 4w + 2. (iv) For N = 3,
−β H̃
let H̃ = −J1 Z1 Z2 − J2 Z2 Z3 − hx X2 − hz (Z1 + Z2 + Z3 ). Expanding ρβ = Tre e−βH̃ and its marginals
ρAB , ρBC , ρB to order β 6 using exact rational arithmetic over Q[J1 , J2 , hx , hz ] (verified symbolically with
9


zero floats in src/exact_verify.py, Suite 3), all terms of degree ≤ 5 vanish identically by (iii) and the
2 2 2 2
degree-6 coefficient evaluates to 45
J1 J2 hx identically for both hz = 0 and hz ̸= 0.
P
Theorem 4.2 (Araki Commutator Support Radius and Exact Derivative Geometric Tail). Let H = e he
be a nearest-neighbor 1D chain Hamiltonian with boundary bond V∂C = hLA +w, LA +w+1 separating AB from
C across a collar B of width w ≥ 1.
(i) (Commutator Support Radius; araki_commutator_support_radius) For every 0 ≤ n < w, the n-fold
nested commutator adnH (V∂C ) is supported inside [LA + w − n, LA + w + 1 + n], whose left endpoint
satisfies LA + w − n > LA ; hence adnH (V∂C ) is strictly disjoint from region A = [1, LA ].
(ii) (Exact Derivative Geometric Tail; araki_tail_geometric_sum, araki_high_temp_contraction) For
Pw−1
every q ∈ (0, 1) and every integer w ≥ 0, the partial sum S(q, w) := k=0 (k + 1)q k satisfies the exact
identity
(1 − q)2 S(q, w) = 1 − (w + 1)q w + wq w+1 ,
(28)
so the infinite geometric tail from index k ≥ w satisfies

∞
X
(w + 1) − wq q w
k
(k + 1)q =
,
(1 − q)2

(w + 1) − wq > 0.

(29)

k=w

Proof. (i) Each application of adH on a nearest-neighbor 1D Hamiltonian extends the support of an
operator by at most 1 lattice site on each side. Starting from [LA + w, LA + w + 1], after n steps the
left endpoint is at least LA + w − n, which strictly exceeds LA whenever n < w. (ii) Identity (28)
holds by induction on w: at w = 0, both sides equal 0; for the inductive step w → w + 1, adding
w+1
(1 − q)2 (w + 1)q w = (w + 1)q w − 2(w + 1)q w+1 + (w + 1)q w+2 to 1 − (w + 1)q w + wqP
produces
∞
−2
w+1
w+2
1 − (w + 2)q
+ (w + 1)q
. Subtracting (28) from the convergent full sum (1 − q) = k=0 (k + 1)q k
(for 0 < q < 1) gives (29), and (w + 1) − wq = 1 + w(1 − q) > 0 since q < 1.
Remark 4.3 (Link to External Araki Expansional and CMI Clustering Theorems). Theorem 4.2 isolates
the exact combinatorial support-radius and geometric-tail core used in imaginary-time cluster expansions.
Passing from these identities to an explicit operator-norm bound on the Araki expansional Eβ (V∂C ) =
e−βH eβ(H−V∂C ) (with contraction factor q = C0 βg < 1 above a threshold temperature) and thence to
exponential CMI decay Iρβ (A : C|B) ≤ Ke−αw is established in the external literature [2, 11, 13, 3] and is
cited rather than re-proved here.
Next, we record the exact mechanism behind the exponential decay of the ratio rP (w) observed in the
integrable Ising chain, together with the exact Jordan–Wigner dispersion and Matsubara thermal scale.
Theorem 4.4 (Petz Surplus Ratio Suppression and Integrable TFI Matsubara Scale). (i) (Petz Surplus
Ratio Suppression; petz_surplus_decomposition) Suppose for collar width w that I(w) ≥ C0 e−αw > 0
Petz
and − ln Fsq
(w) ≤ C1 e−(α+s)w with C0 , C1 > 0 and surplus decay rate s ≥ 0. Then
rP (w) =

Petz
− ln Fsq
(w)
C1 −sw
≤
e
.
I(w)
C0

(30)

In particular, whenever the Petz recovery error decays with strictly larger exponent αPetz = α + s > α
than the CMI (as occurs at hz = 0 where αPetz ≈ 2αCMI ), rP (w) decays exponentially in w.
(ii) (Jordan–Wigner Dispersion and Matsubara Thermal Gap; jw_critical_dispersion_sq, matsubar
a_gap_monotone) For the integrable transverse-field Ising chain (hz = 0, uniform J, hx > 0), the
Jordan–Wigner quasiparticle dispersion εk satisfies [14, 18]

ε2k = 4 J 2 + h2x − 2Jhx cos k = 4(J − hx )2 + 8Jhx (1 − cos k).
(31)
At the quantum critical point J = hx = 1, the zero-temperature gap closes (ε0 = 0), and the finitetemperature fermionic Matsubara scale ∆Mats (β) = π/β is strictly positive and strictly decreasing in β
(0 < β1 < β2 =⇒ π/β2 < π/β1 ), providing the canonical thermal decay scale governing αCMI (β) at
hz = 0.
Petz
Proof. (i) Dividing − ln Fsq
(w) ≤ C1 e−αw e−sw by I(w) ≥ C0 e−αw > 0 cancels e−αw and yields (30). (ii)
2
Expanding 4(J − hx ) + 8Jhx (1 − cos k) = 4J 2 − 8Jhx + 4h2x + 8Jhx − 8Jhx cos k = 4(J 2 + h2x − 2Jhx cos k)
gives (31). For 0 < β1 < β2 , multiplying β1 < β2 by π/(β1 β2 ) > 0 gives π/β2 < π/β1 .

10


Table 3: Censored exponential decay slopes (ymin = 10−12 , n ≥ 3 pre-floor points) on the open 1D mixed-field
Ising chain (J = hx = 1, LA = 2) for N = 9 and N = 10, comparing CMI slope αCMI , explicit Petz slope αPetz ,
and the critical Matsubara scale π/β. Dashes indicate n < 3 uncensored points above 10−12 .

5

N

hz

β

αCMI

2
RCMI

nCMI

αPetz

2
RPetz

αPetz /αCMI

π/β

9
9
9
9
9

0.0
0.0
0.0
0.0
0.0

0.5
1.0
2.0
3.0
5.0

5.2648
3.0710
1.6471
1.1274
0.7484

0.9997
0.9997
0.9998
0.9995
0.9987

4
6
6
6
6

—
6.0429
3.2569
2.2119
1.3574

—
0.9991
0.9994
0.9993
0.9984

—
1.97
1.98
1.96
1.81

6.2832
3.1416
1.5708
1.0472
0.6283

9
9
9
9
9

0.5
0.5
0.5
0.5
0.5

0.5
1.0
2.0
3.0
5.0

5.3790
3.4350
2.6363
2.7986
3.3562

0.9997
0.9988
0.9935
0.9838
0.9961

4
6
6
6
6

—
6.4624
3.5178
3.4077
3.5857

—
0.9992
0.9627
0.9725
0.9906

—
1.88
1.33
1.22
1.07

6.2832
3.1416
1.5708
1.0472
0.6283

10
10
10
10
10
10

0.0
0.0
0.0
0.5
0.5
0.5

1.0
3.0
5.0
1.0
3.0
5.0

3.0653
1.1105
0.7154
3.5089
2.9480
3.4613

0.9996
0.9993
0.9980
0.9993
0.9914
0.9970

6
6
6
6
6
6

6.0428
2.1944
1.3174
6.4866
3.4822
3.7581

0.9991
0.9991
0.9978
0.9991
0.9728
0.9920

1.97
1.98
1.84
1.85
1.18
1.09

3.1416
1.0472
0.6283
3.1416
1.0472
0.6283

Regenerable Numerical Benchmarks on the 1D Mixed-Field
Ising Chain

To test Theorems 2.1 and 4.1–4.4 without relying on any archived Version 1 data, scripts/run_ising_be
nchmarks.py regenerates from scratch the complete exact-diagonalization benchmark suite on the open
1D Ising chain (25) (J = hx = 1, LA = 2) comparing the integrable critical point (hz = 0) against the
genuinely non-integrable mixed-field regime (hz = 0.5 [12]). The benchmark grid comprises 146 points
in total: for N = 8 (w ∈ {1, . . . , 5}, 50 points) and N = 9 (w ∈ {1, . . . , 6}, 60 points) we sweep all five
inverse temperatures β ∈ {0.5, 1.0, 2.0, 3.0, 5.0} and both hz ∈ {0, 0.5}, while for N = 10 (w ∈ {1, . . . , 6},
36 points) we sweep the three representative temperatures β ∈ {1.0, 3.0, 5.0} across both hz ∈ {0, 0.5} to
keep exact diagonalization under one minute on a single CPU (50 + 60 + 36 = 146).
Censored Log-Slope Fit Protocol. At high temperatures or large collar widths, floating-point entropy
cancellations reach machine noise around 10−14 –10−15 . To prevent noise-floor bias, every exponential decay
slope α is fitted by ordinary least squares to ln y(w) = b − αw strictly over pre-floor points satisfying
y(w) ≥ ymin := 10−12 , and a fit is declared valid only if n ≥ 3 uncensored collar widths remain.
Key Empirical Findings.
Figure 2:

Four quantitative phenomena stand out cleanly from Table 3, Table 4, and

1. Exact O(β 4w+2 ) Pinching Verification: On N = w + 2 (LA = LC = 1), the small-β ED check at
w = 1, β = 0.02 gives I = 2.8408 × 10−12 for both hz = 0 and hz = 0.5, matching Theorem 4.1(iv)’s
2
exact rational prediction 45
(0.02)6 = 2.8444 × 10−12 to 0.13% (with the tiny residual purely O(β 8 )). At
w = 2, I(β) drops from 1.594 × 10−8 (β = 0.3) to 3.334 × 10−10 (β = 0.2) and 3.664 × 10−13 (β = 0.1),
matching the β 10 collar-pinching scaling (0.2/0.1)10 = 1024 (observed ratio 910 at finite β).
2. Matsubara Scaling vs. Longitudinal-Field Gapping: At the integrable critical point (hz = 0),
αCMI closely tracks the Matsubara thermal gap π/β across β ∈ [1, 5] (3.07 vs. 3.14 at β = 1; 1.65 vs.
1.57 at β = 2; 1.11 vs. 1.05 at β = 3; 0.72 vs. 0.63 at β = 5, with R2 ≥ 0.9980). Turning on the
longitudinal field hz = 0.5 opens a finite correlation gap, reversing the low-temperature slope trend so
that αCMI rises to 3.46 at β = 5, N = 10.
3. Petz-Surplus Exponential Ratio Suppression: At hz = 0, αPetz /αCMI ∈ [1.81, 1.98] across all
β ∈ {1, 2, 3, 5} and N ∈ {8, 9, 10}: explicit Petz error decays nearly twice as fast as the CMI, driving
rP (w) down exponentially with collar width w (Figure 2(b)), directly realizing Theorem 4.4(i). Even in
the non-integrable polarized regime (hz = 0.5), αPetz > αCMI at every temperature, so rP (w) decreases
monotonically in w (e.g., at N = 10, hz = 0.5, β = 5: rP (1) = 0.6158, rP (2) = 0.3441).
4. Complete Withdrawal of the v1 Ising Overshoot Claim and Rotated/Twirled Controls:
Across all 146 grid points (N ∈ {8, 9, 10}), explicit unrotated Petz obeys the corrected Fawzi–Renner
11


Table 4: Hardest Ising benchmark point (N = 9, hz = 0.5, β = 5.0, w = 1, Iρ (A : C|B) = 1.56849 × 10−3 ):
comparison of unrotated Petz (t = 0), single rotated Petz maps P [t] , and universal twirled Petz (nquad = 81).
The retracted v1 half-scale ratio 2rFR is shown for transparent audit.
Fsq (ρ, σ)

− ln Fsq (ρ, σ)

Corrected rFR =

0.99903455
0.99901769
0.99897689
0.99882760
0.99826204
0.99901485

9.6591 × 10−4

0.61582
0.62659
0.65262
0.74791
1.10901
0.62840

Recovery Channel
Plain Petz (t = 0.0)
Rotated Petz (t = 0.5)
Rotated Petz (t = 1.0)
Rotated Petz (t = 2.0)
Rotated Petz (t = 4.0)
Universal Twirled Petz

9.8280 × 10−4
1.0236 × 10−3
1.1731 × 10−3
1.7395 × 10−3
9.8563 × 10−4

(a) CMI vs. explicit Petz decay at β = 3.0 (N = 9, LA = 2)

− ln Fsq
I

Retracted v1 2rFR
1.23164
1.25317
1.30524
1.49582
2.21802
1.25679

(b) Petz-surplus suppression (hz = 0) vs. polarized regime (hz = 0.5)

10−2

Explicit Petz ratio rPetz(w) = −log Fsq/I

Information / recovery error (nats)

100

10−4
10−6
10−8

Integrable (hz = 0): CMI I(A : C|B)
Integrable (hz = 0): Petz −log Fsq
Non-integrable (hz = 0.5): CMI I(A : C|B)
Non-integrable (hz = 0.5): Petz −log Fsq
Censoring floor ymin = 10−12
Matsubara ref. ∝ e−(π/β)w

10−10
10−12
1

2

3

4

Collar width w (sites)

5

6

10−1
10−2
10−3
= 0.0, β = 1
= 0.0, β = 3
hz = 0.0, β = 5
hz = 0.5, β = 2

10−4
1

= 0.5, β = 3
= 0.5, β = 5
FR bound (r = 1)
Classical limit (r = 1/2)

hz

hz

hz

hz

2

3

4

Collar width w (sites)

5

6

Figure 2: Interacting 1D mixed-field Ising collar benchmarks (N = 9, LA = 2, J = hx = 1). (a)
Exponential decay of Iρ (A : C|B) vs. collar width w across integrable (hz = 0, blue) and non-integrable
Petz
(hz = 0.5, red/amber) regimes with censoring floor ymin = 10−12 . (b) Explicit Petz ratio rP (w) = − ln Fsq
/I:
exponential surplus suppression (αPetz ≈ 2αCMI ) at hz = 0 vs. slower decay in the polarized regime (hz = 0.5),
remaining strictly below the corrected Fawzi–Renner bound r = 1 across every point (peaking at r = 0.6158 at
w = 1, β = 5, hz = 0.5).

bound with at least 38.4% margin: the global maximum is rP = 0.61583 at (N = 10, hz = 0.5, β =
5, w = 1) (0.61582 at N = 9, 0.61578 at N = 8, confirming negligible finite-size drift). Table 4 reports
the rotated and universal twirled Petz controls at the hardest N = 9 point: plain Petz (t = 0) achieves
rFR = 0.61582 and actually outperforms universal twirled Petz (rtwirled = 0.62840), whereas a fixed
large-angle modular rotation (t = 4) degrades recovery to rFR = 1.10901 > 1. Note also that at N =
8, hz = 0.5, β = 5, w = 1, the Petz relative-entropy surplus ∆Petz := I − D(ρ∥σP ) = −3.077 × 10−4 < 0
(D(ρ∥σP ) = 1.878 × 10−3 > I = 1.570 × 10−3 ), showing that relative entropy D(ρ∥σP ) can exceed I
Petz
even while − ln Fsq
= 9.670 × 10−4 stays far below I.

6

Conditional Entanglement Wedge Reconstruction and AQEC

We now make precise the conditional application of the CMI clustering–recovery bridge to approximate
entanglement wedge reconstruction (EWR) [1, 5, 4]. To preserve strict epistemic discipline, we separate
Layer I (proved finite-dimensional quantum-information theorems) from Layer II (external bulk–boundary
holographic interface assumptions).
Setup (Layer I). Let V : Hcode → HABC = HA ⊗ HB ⊗ HC be an isometry encoding a bulk code
subspace of dimension d = dim Hcode ≥ 1 into a boundary tripartition A–B–C, where C is erased and the
boundary experimenter has access to AB (with collar B separating A from C). Introduce a maximally
entangled reference system R ∼
= Hcode and define the purified Choi code state
d−1

1 X
|ΦRABC ⟩ := √
|i⟩R ⊗ V |i⟩ABC ,
d i=0

12

ΦRABC = |ΦRABC ⟩⟨ΦRABC |.

(32)


For any CPTP recovery channel RAB→ABC (or collar-localized idA ⊗RB→BC ), the entanglement fidelity
is
R ⊗R)(ΦRAB ) , and the Haar-average pure-state code fidelity is F̄ (R) :=
R Fent (R)† := Fsq ΦRABC , (id
dψ ⟨ψ|V R(TrC (V |ψ⟩⟨ψ|V † ))V |ψ⟩.
Theorem 6.1 (Quantitative Conditional EWR Chain). Let V : Hcode → HABC be any d-dimensional
encoding isometry and RAB→ABC any CPTP recovery channel with entanglement fidelity Fent ∈ (0, 1]
satisfying − ln Fent ≤ IΦ (R : C|AB) (for instance, the universal rotated Petz channel [10, 4], which
exists unconditionally for every V , maps into ran(V ) since ΦABC = d1 V V † , and localizes to idA ⊗RB→BC
whenever IΦ (RA : C|B) is used in place of IΦ (R : C|AB)). Define the induced logical map E(σ) :=
e
V † R(TrC (V σV † ))V and, when R may
 leak outside ran(V ), its code-projected CPTP completion E(σ) :=
E(σ) + Tr (I − V V † )R(TrC (V σV † )) σ0 (for any fixed code state σ0 ). Then:
(i) (HHH Haar-Average Fidelity; hhh_haar_average_fidelity_bound) Whenever the induced logical map E
is trace-preserving (in particular whenever ran(R) ⊆ ran(V ), as holds for the Petz and rotated Petz
e the Horodecki–Horodecki–Horodecki / Nielsen formula [9, 15]
channels, or for the CPTP completion E),
gives
d Fent + 1
d
F̄ =
,
1 − F̄ =
(1 − Fent ) ≤ 1 − Fent ≤ IΦ (R : C|AB)
(33)
d+1
d+1
d
(1 − Fent ) < 1 − Fent whenever Fent < 1).
(with strict inequality d+1
(ii) (Worst-Case Code-State Dominance; worst_case_code_state_dominance) For every CPTP recovery
channel RAB→ABC (even with leakage outside ran(V )) and every code state σ ∈ D(Hcode ),
p

(34)
1 − Fworst (R) ≤ d 1 − Fent (R) ≤ d IΦ (R : C|AB),
Tworst (R) ≤ d IΦ (R : C|AB),


†
†
†
†
where Fworst (R) := inf σ Fsq V σV , R(TrC (V σV )) and Tworst (R) := supσ T V σV , R(TrC (V σV )) ,
with extrema over σ ∈ D(Hcode ).
(iii) (Heisenberg Bulk-Observable Reconstruction; heisenberg_observable_error_bound) For every bulk
eAB :=
operator O ∈ B(Hcode ) with ∥O∥op ≤ M , the Heisenberg-reconstructed boundary operator O
R† (V OV † ) satisfies, for every code state σ,
p
eAB TrC (V σV † )) − Tr(Oσ) ≤ 2M Tworst (R) ≤ 2M d IΦ (R : C|AB).
Tr(O
(35)
(iv) (Collar-Width Exponential EWR Suppression; collar_ewr_exponential_suppression) Under the
Layer II conditional interface hypothesis that the Choi code state obeys geometric collar Markovness IΦ (R : C|AB) ≤ Ke−αw (or the stronger collar-localized bound IΦ (RA : C|B) ≤ Ke−αw ), every
bulk observable with ∥O∥op ≤ M admits boundary reconstruction on AB with worst-case error
√
eAB ⟩σ − ⟨O⟩σ ≤ 2M dK e−αw/2 ,
⟨O
(36)
quantifying
the exact code-dimension vs. collar-width trade-off: reaching tolerance ε requires w ≥
√

2
2M dK
, scaling only logarithmically in d (linearly in the number of logical qubits log2 d).
α ln
ε
Proof. (i) For any trace-preserving logical channel on Hcode , the HHH/Nielsen identity F̄ = (dFent +1)/(d+1)
d
[9, 15] rearranges to 1 − F̄ = d+1
(1 − Fent ); since 0 < d/(d + 1) < 1 and 1 − Fent ≤ − ln Fent ≤ IΦ , (33)
e
e ≥ Fent (E).) (ii) Write the trace-non-increasing CP map
follows. (Notice E is CPTP and satisfies Fent (E)
P
P
†
†
E(ρ) = V R(TrC (V ρV ))V in Kraus form E(ρ) = a Ka ρKa† with a Ka† Ka ≤ Id . For any pure code
state |ψ0 ⟩ ∈ Hcode , extend it to an orthonormal basis {|ψj ⟩}d−1
j=0 of Hcode . By Cauchy–Schwarz,
Fent (R) =

X 1
a

d

Tr Ka

2

=

d−1
X 1X
a

d j=0

2

⟨ψj |Ka |ψj ⟩

≤

d−1
d−1
1 XX
1X
2
⟨ψj |E(|ψj ⟩⟨ψj |)|ψj ⟩.
⟨ψj |Ka |ψj ⟩ =
d j=0 a
d j=0

Since each term ⟨ψj |E(|ψj ⟩⟨ψj |)|ψj ⟩ ∈ [0, 1], it follows that
1 − ⟨ψ0 |E(|ψ0 ⟩⟨ψ0 |)|ψ0 ⟩ ≤

d−1
X


1 − ⟨ψj |E(|ψj ⟩⟨ψj |)|ψj ⟩ ≤ d 1 − Fent (R) .

j=0

For any mixed code state σ = α pα |ϕα ⟩⟨ϕα |, write σrec := R(TrC (V σV † )). By joint concavity of root
fidelity f and Jensen’s inequality on u 7→ u2 ,
2
X p
1 − Fsq (V σV † , σrec ) ≤ 1 −
pα ⟨ϕα |E(|ϕα ⟩⟨ϕα |)|ϕα ⟩
P

α

≤

X


pα 1 − ⟨ϕα |E(|ϕα ⟩⟨ϕα |)|ϕα ⟩ ≤ d 1 − Fent (R) ,

α

13


p
p
p
and Fuchs–van de Graaf yields Tworst (R) ≤ 1 − Fworst (R) ≤ d(1 − Fent (R)) ≤ d IΦ (R : C|AB). (iii)
By √
duality of trace and operator norms, | Tr(V OV † (R(TrC (V σV † )) − V σV † ))| ≤ ∥V OV † ∥op · 2Tworst ≤
2M dIΦ . (iv) Substituting IΦ ≤ Ke−αw into (35) yields (36).
Crucially, Theorem 6.1 requires small CMI of the reference-entangled Choi state IΦ (R : C|AB), not
merely small CMI of the maximally mixed code state τABC := d1 V Id V † . The next theorem proves that
replacing IΦ by Iτ is fatally invalid even when Iτ (A : C|B) = 0 identically.
Theorem 6.2 (Sharp Reference-Entanglement Necessity Obstruction). (classical_repetition_ewr_o
bstruction) Consider the three-qubit classical repetition code V |0⟩ = |000⟩, V |1⟩ = |111⟩ (d = 2) on
A = {1}, B = {2}, C = {3}. Then:
(i) The maximally mixed code state τABC = 12 (|000⟩⟨000| + |111⟩⟨111|) is an exact Markov chain: Iτ (A :
C|B) = ln 2 + ln 2 − ln 2 − ln 2 = 0.
(ii) Yet the purified Choi state |ΦRABC ⟩ = √12 (|0⟩R |000⟩ + |1⟩R |111⟩) has IΦ (R : C|AB) = IΦ (R : C) =
ln 2 > 0, and for every CPTP recovery channel RAB→ABC (even unconstrained by collar locality), the
logical entanglement fidelity is bounded strictly away from 1:
Fent (R) ≤

1
,
2

1 − Fent (R) ≥

1
.
2

(37)

Proof. (i) Direct entropy evaluation gives S(τAB ) = S(τBC ) = S(τB ) = S(τABC ) = ln 2, so Iτ (A : C|B) = 0.
(ii) Tracing C from ΦRABC destroys coherence between |0⟩R |00⟩AB and |1⟩R |11⟩AB : ΦRAB = 12 (|000⟩⟨000|
+

|111⟩⟨111|) is separable across R|AB. Hence (idR ⊗R)(ΦRAB ) = 12 |0⟩⟨0|R ⊗ σ0 + |1⟩⟨1|R ⊗ σ1 for states
σ0 , σ1 on ABC. Setting pj := ⟨jjj|σj |jjj⟩ ∈ [0, 1], we obtain
Fent (R) = ⟨ΦRABC |(idR ⊗R)(ΦRAB )|ΦRABC ⟩ =

 1+1
1
1
p0 + p1 ≤
= ,
4
4
2

so 1 − Fent (R) ≥ 21 . Meanwhile ΦRC = 12 (|00⟩⟨00| + |11⟩⟨11|) has S(ΦR ) = S(ΦC ) = S(ΦRC ) = ln 2,
while ΦRABC is pure (S(ΦRAB ) = S(ΦC ) and S(ΦABC ) = S(ΦR )), giving IΦ (R : C|AB) = S(ΦRAB ) +
S(ΦABC ) − S(ΦAB ) − 0 = ln 2 + ln 2 − ln 2 = ln 2.
Finally, to complement the exact Almheiri–Dong–Harlow three-qutrit holographic code [1] with a fully
solvable approximate holographic quantum error-correcting family displaying smooth CMI–recovery scaling
and exact rational witnesses, we introduce a one-parameter balanced skew deformation.
√
Theorem √
6.3 (Exact Deformed Three-Qutrit Holographic AQEC Code). For η ∈ (−1, 1), set s+ := 1 + η
and s− := 1 − η, and define the encoding isometry Vη : C3 → (C3 )⊗3 on boundary qutrits A, B, C by

1
|0L (η)⟩ := √ s+ |000⟩ + s− |111⟩ + |222⟩ ,
3

1
|1L (η)⟩ := √ |012⟩ + s− |120⟩ + s+ |201⟩ ,
3

1
|2L (η)⟩ := √ |021⟩ + |102⟩ + |210⟩ ,
3

(38)

reducing at η = 0 to the exact Almheiri–Dong–Harlow three-qutrit holographic code [1]. When qutrit C is
P2
erased, the purified Choi state |Φη ⟩ = √13 k=0 |k⟩R |kL (η)⟩ABC satisfies:
(i) (Orthonormality and Maximally Mixed Erasure Marginal; deformed_3qutrit_codewords_orthonormal,
deformed_3qutrit_marginal_C_maximally_mixed) The codewords (38) are strictly orthonormal for all
η ∈ (−1, 1), and the complementary marginal is Φη,C = 31 I3 for every η ∈ (−1, 1).
(ii) (Exact Closed-Form Petz Entanglement Fidelity and Choi CMI; deformed_3qutrit_petz_fidelity_for
mula, deformed_3qutrit_strict_degradation) The explicit unrotated Petz recovery channel PAB→ABC
achieves exact entanglement fidelity and Choi CMI
2 
√
√
√
9+2 1+ 1+η+ 1−η
15 + 4 2 i
Petz
Fent
(η) =
∈
,1 ,
(39)
27
27

2
IΦη (R : C|AB) = (1 + η) ln(1 + η) + (1 − η) ln(1 − η) ,
(40)
9
Petz
with strict degradation Fent
(η) < 1 for every η ̸= 0 (unique exact-QEC maximum at η = 0).

14


(iii) (Exact Perturbative Half-Ratio; deformed_3qutrit_perturbative_half_ratio) As η → 0,
1 2
47 4
η +
η + O(η 6 ),
9
1296

2 2
1
η + η 4 + O(η 6 ),
9
27
 1/9
Petz
= 21 .
yielding exact perturbative recovery ratio limη→0 − ln Fent
(η)/IΦη (R : C|AB) = 2/9
Petz
− ln Fent
(η) =

IΦη (R : C|AB) =

(41)

(iv) (All-Rational Pythagorean Witnesses; deformed_3qutrit_rational_witness_24_25, deformed_3qutrit
_rational_witness_120_169) Whenever 1 + η = (a/m)2 and 1 − η = (b/m)2 (a2 + b2 = 2m2 ), both
Petz
Petz
Fent
(η) and the HHH Haar-average fidelity F̄ (η) = (3Fent
(η) + 1)/4 are exact rational numbers:

24
s+ = 75 , s− = 15 :
25

120
7
, s− = 13
η=
s+ = 17
:
13
169

563
≈ 0.83407,
675
4259
Petz
Fent
=
≈ 0.93338,
4563

η=

Petz
Fent
=

197
≈ 0.87556,
225
1445
F̄ =
≈ 0.95003.
1521

F̄ =

(42)
(43)

Proof. (i) The nine computational basis vectors appearing in (38) are pairwise distinct, so ⟨jL (η)|kL (η)⟩ = 0
for j ̸= k, and each squared norm equals 13 ((1 + η) + (1 − η) + 1) = 1. In Φη , tracing RAB sums squared
amplitudes for each value of c ∈ {0, 1, 2} divided by 3: c = 0 receives 19 (s2+ + s2− + 1) = 13 ; c = 1 receives
1 2
1
1
1
2
9 (s− + s+ + 1) = 3 ; c = 2 receives 9 (1 + 1 + 1) = 3 , and distinct (r, a, b) labels make Φη,C strictly diagonal,
1
hence Φη,C = 3 I3 . (ii) Because the nine |ab⟩ pairs in (38) are all distinct, the marginal Φη,AB is diagonal
1−η 1
1 1−η 1+η
in the computational basis of AB with eigenvalues 1+η
9 , 9 , 9 (from k = 0), 9 , 9 , 9 (from k = 1),
and 19 , 19 , 91 (from k = 2). Since Φη is pure, S(Φη,RAB ) = S(Φη,C ) = ln 3 and S(Φη,ABC ) = S(Φη,R ) = ln 3,
while

2
S(Φη,AB ) = ln 9 − (1 + η) ln(1 + η) + (1 − η) ln(1 − η) ,
9

giving IΦη (R : C|AB) = 2 ln 3 − S(Φη,AB ) = 29 (1 + η) ln(1 + η) + (1 − η) ln(1 − η) , which is (40). To
Petz
evaluate Fent
(η) retaining all R-sector coherences, note that each codeword (38) contains each value
c ∈ {0, 1, 2} on qutrit C exactly once, with a unique computational basis pair |ak,c bk,c ⟩AB (pairwise
distinct across all nine (k, c) ∈ {0, 1, 2}2 ) and squared weight wk,c ∈ {1 + η, 1 − η, 1}: specifically,
(w0,0 , w1,0 , w2,0 ) = (1+η, 1−η, 1), (w0,1 , w1,1 , w2,1 ) = (1−η, 1+η, 1), and (w0,2 , w1,2 , w2,2 ) = (1, 1, 1). Thus
P
P2
1/2
Φη,AB = 19 k,c wk,c |ak,c bk,c ⟩⟨ak,c bk,c | and Φη,ABC = √13 k=0 |kL (η)⟩⟨kL (η)|. On the erasure-followedby-Petz logical channel E(X) := Vη† PAB→ABC (TrC (Vη XVη† ))Vη , the composite Kraus operators indexed

1/2
−1/2
by (c′ , c) ∈ {0, 1, 2}2 are Mc′ ,c := Vη† Φη,ABC Φη,AB ⊗ |c′ ⟩C ⟨c|C Vη . For each k, (IAB ⊗ ⟨c|C )|kL (η)⟩ =
p
√
−1/2
wk,c /3 |ak,c bk,c ⟩, which Φη,AB rescales to 3 |ak,c bk,c ⟩. Because each |ak,c bk,c ⟩ pairs uniquely with |c⟩C in
ran(Vη ), every off-diagonal vector |ak,c bk,c c′ ⟩ (c′ ̸= c) is orthogonal to ran(Vη ), giving Mc′ ,c = 0 identically
for all c′ ̸= c, whereas for c′ = c,
q
q
q

w0,c
w1,c
w2,c
Mc,c = diag
,
,
.
3
3
3
P2
†
Since c=0 Mc,c
Mc,c = I3 , E is trace-preserving (so Theorem 6.1(i) applies with exact equality) and the
Kraus entanglement fidelity identity yields
Petz
Fent
(η) =

2
X
1
c=0

3

Tr Mc,c

2

2

=

2

2
1 XX √
wk,c
27 c=0
k=0

(s+ + s− + 1)2 + (s− + s+ + 1)2 + 32
9 + 2(1 + s+ + s− )2
=
=
,
27
27
√

2

√

2)
2
proving (39) (with infimum 9+2(1+
= 15+4
≈ 0.76507 as η → ±1). Since (s+ + s− )2 + (s+ − s− )2 =
27
27
2
2
2
Petz
2(s+ + s− ) = 4, we have (s+ + s− ) < 4 strictly whenever η =
̸ 0 (s+ ̸= s− ), so Fent
(η) < 1 for all η ̸= 0.
1
1 2
1 3
5
5 4
4
5
(iii)–(iv) Expanding s± = 1 ± 2 η − 8 η ± 16 η − 128 η + O(η ) gives 1 + s+ + s− = 3 − 14 η 2 − 64
η + O(η 6 ),
7 1
17 7
yielding (41), and substituting (s+ , s− ) = ( 5 , 5 ) and ( 13 , 13 ) into (39) and F̄ = (3Fent + 1)/4 yields
(42)–(43) by exact integer arithmetic.

7

Formal Verification Architecture and Zero-Float Audit

To guarantee machine-checked soundness of all algebraic, combinatorial, spectral, and witness cores without
heavyweight external dependencies, every algebraic core identity and rational inequality in Sections 2–6 is
15


Information / recovery error

0.30
0.25

563
η = 24
(F = 675
)
25

0.20
0.15
120
4259
η = 169
(F = 4563
)

0.10
0.05
0.00

0.0

0.2

0.4

0.6

Deformation parameter η

0.8

1.0

Worst-case Heisenberg error bound (unit ‖O‖op = 1)

(a) Deformed 3-qutrit holographic code (dcode = 3)
Choi CMI IΦ(R : C|AB)
Petz
Petz −log Fent
(η)
Haar-avg infidelity 1 − F(̄ η)
Leading η2/9 (exact 1/2 ratio)

(b) EWR code-dimension trade-off (α = 1.13, K = 0.25)
100

10−1

10−2
dcode = 2
dcode = 8
dcode = 64
dcode = 512

10−3

Target tolerance ε = 10−2

2

4

6

8

10

Collar width w (sites)

12

14

16

Figure 3: Deformed three-qutrit holographic AQEC code and collar EWR capacity trade-off. (a)
Petz
Exact Choi CMI IΦη (R : C|AB), Petz recovery error − ln Fent
(η), Haar-average infidelity 1 − F̄ (η), and leading
2
η /9 asymptote (exact 1/2 ratio) with the two all-rational Pythagorean witnesses marked (η = 120
and η = 24
).
169
25
√
−αw/2
(b) Collar-width Heisenberg bulk-observable error ceiling 2 dcode K e
from Theorem 6.1(iv) evaluated at
the N = 9, β = 3, hz = 0 Ising slope α = 1.13, illustrating logarithmic collar-width growth with code dimension
dcode ∈ {2, 8, 64, 512}.
Table 5: Exact values of the deformed three-qutrit holographic AQEC code (38), including the exact ADH
point (η = 0) and both all-rational Pythagorean witnesses.
η

(s+ , s− )

Petz (η)
Fent

F̄ (η)

Petz
− ln Fent

IΦη

Ratio

0 (exact)
120/169 (0.7101)
24/25 (0.9600)
0.9950

(1, 1)
(17/13, 7/13)
(7/5, 1/5)
(1.4124, 0.0707)

1
4259/4563 (0.9334)
563/675 (0.8341)
0.79008

1
1445/1521 (0.9500)
197/225 (0.8756)
0.84256

0
0.06895
0.18143
0.23562

0
0.12412
0.26449
0.30030

1/2 (lim.)
0.5555
0.6860
0.7846

formalized in standalone zero-Mathlib Lean 4.36.0 over a self-contained linearly ordered field abstraction
OrdField F (with constructive rational instantiation QRat), compiled with -DwarningAsError=true (while
real-analytic steps involving ln, exp, holomorphic functional calculus, and external theorems are proved
in prose or symbolically verified in SymPy, as demarcated in Table 7). Table 6 provides the complete
theorem-to-Lean cross-reference across all 44 audited declarations in lean/AuditAxioms.lean.
Zero-Float Exact Symbolic Verification and Regenerable Benchmarks. Alongside the Lean 4
kernel build, the repository separates exact symbolic verification (src/, tests/) from floating-point exact
diagonalization (scripts/):
• src/ast_zero_float_audit.py parses the Python AST of every file in src/ and tests/ and verifies zero
floating-point literals, zero float() casts, and zero math/numpy/scipy imports.
• src/exact_verify.py runs four exact SymPy/Fraction suites: (1) classical Petz ceiling and XOR
interpolation; (2) full 8 × 8 symbolic derivation of G11 , G12 = 0, G22 , Λ(s1 ) (c), leading CMI cancellation,
149337754816
Pythagorean denominator 25
16 , and certified rational ln 2 enclosures (ln 2 > 215448838605 ); (3) exact 8 × 8
2 6
8 6
3-site mixed-field Ising Metzler property, collar pinching, and 45 β (and scaled 45
β at J1 = 2) Taylor
coefficient; and (4) full 27 × 27 symbolic verification of the deformed 3-qutrit code, both rational
Pythagorean witnesses, and the 3-qubit repetition code obstruction. All 5 tests pass under pytest -W
error -v.
• scripts/run_ising_benchmarks.py and scripts/generate_figures.py regenerate data/ising_petz_benc
hmarks.json and all three vector PDF figures from scratch in under one minute on a single CPU.

8

Scope, Limitations, and Open Problems

To ensure strict alignment between claims and evidence, Table 7 classifies every statement in this manuscript
by its exact verification status. Four substantive limitations and open problems deserve explicit emphasis:

16


Table 6: Complete cross-reference between manuscript results and all 44 machine-checked declarations
audited in lean/AuditAxioms.lean (standalone zero-Mathlib Lean 4.36.0, -DwarningAsError=true, 0 sorry, 0
native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]).
Lean Module
(Count)

Paper Ref.

Audited Declarations (CmiBridge.*)

RatFieldCore.lean

Secs. 2–6

am_gm_sq, cauchy_schwarz_2d, cauchy_schwarz_3d, inv_antitone,
bhattacharyya_2term_le_one, renyi_half_kl_kernel,
chi2_perturbative_half_ratio, instOrdFieldQRat.
squared_vs_root_fidelity_factor, fuchs_vdg_squared_fidelity,
classical_markov_extension_normalized,
classical_correlated_bit_exact_ceiling,
renyi_half_le_kl_weighted, charge_sector_orthogonality,
marginal_2x2_det_perfect_square,
marginal_2x2_trace_plus_2sqrt_det, marginal_2x2_sqrt_verified,
petz_fidelity_offdiag_vanishes, asymptotic_radicand_identity,
unrotated_petz_violation_c_2sqrt2,
unrotated_petz_sign_flip_gap_c_sqrt2.
metzler_offdiag_nonneg_ising,
classical_ising_factorization_markov,
single_site_pinch_factorization, collar_pinching_degree_bound,
three_site_ising_leading_coeff_pos,
araki_commutator_support_radius, araki_tail_geometric_sum,
araki_high_temp_contraction, petz_surplus_decomposition,
jw_critical_dispersion_sq, matsubara_gap_monotone.
hhh_haar_average_fidelity_bound, worst_case_code_state_dominance,
heisenberg_observable_error_bound,
collar_ewr_exponential_suppression,
classical_repetition_ewr_obstruction,
deformed_3qutrit_codewords_orthonormal,
deformed_3qutrit_marginal_C_maximally_mixed,
deformed_3qutrit_petz_fidelity_formula,
deformed_3qutrit_strict_degradation,
deformed_3qutrit_rational_witness_24_25,
deformed_3qutrit_rational_witness_120_169,
deformed_3qutrit_perturbative_half_ratio.

(8)

PetzSeparationCore
.lean (13)

Thms. 2.1–3.4

GibbsCollarCore.le
an (11)

Thms. 4.1–4.4

HolographicAQECCor
e.lean (12)

Thms. 6.1–6.3

1. Finite-Dimensional and Finite-N Scope: All Lean 4 and SymPy proofs operate on finite-dimensional
Hilbert spaces, and the Ising ED benchmarks cover open chains N ∈ {8, 9, 10}. While the hardest-point
ratio rP (w = 1, β = 5, hz = 0.5) is stable to four significant figures from N = 8 (0.61578) through
N = 9 (0.61582) to N = 10 (0.61583), rigorous thermodynamic-limit (N → ∞) uniform bounds on
rP (w) remain outside the scope of finite-N ED.
2. Higher-Dimensional Low-Temperature Gibbs CMI Clustering: While 1D finite-range Gibbs
states enjoy unconditional exponential CMI clustering at all finite β > 0 [2, 3] and higher-dimensional
lattice Gibbs states satisfy CMI clustering above threshold temperature [13] or in shielded small-region
geometries, proving unconditional bulk CMI decay for non-commuting d ≥ 2 lattice Gibbs states at
arbitrary low temperatures remains an open problem in mathematical physics.
3. Stoquasticity vs. Unrotated Petz Compliance: Our two-vector counterexample relies critically
on a negative relative phase (s1 = −1), whereas the 1D Ising Hamiltonian (25) with hx ≥ 0 is
stoquastic (Metzler) and stays below rP ≤ 0.616 across our entire benchmark grid. Whether every
stoquastic Gibbs state (or every entrywise positive tripartite density matrix in a product basis) obeys
Petz
− ln Fsq
≤ I(A : C|B) is an intriguing open conjecture—note that Theorem 3.4 shows that sign-free
alignment (s1 = +1) already drops our witness from 1.109 to 0.451.
4. External Holographic Interface (Layer II): Section 6 proves exact quantum-information bounds
once an encoding isometry V and a Choi CMI decay bound IΦ (R : C|AB) ≤ Ke−αw are given, and
explicitly illustrates both the failure without reference entanglement (Theorem 6.2) and exact AQEC
behavior (Theorem 6.3). Deriving the isometric/approximate-isometric holographic map V or collar
Choi CMI decay directly from bulk AdS/CFT dynamics or continuum quantum gravity is not claimed
here and remains an external physics hypothesis.

17


Table 7: Epistemic calibration ledger separating machine-checked, symbolically verified, analytically proved,
numerically demonstrated, and open statements.
Epistemic Tier

Results in This Manuscript

Machine-checked in
Lean 4.36.0 (44 decls, 0
sorry)

Ordered-field core + QRat; squared vs. root FR factor; FvdG squared conversion; classical Petz
normalization, Rényi- 21 /KL kernel, correlated-bit ceiling, perturbative 21 ratio; 2-vector charge
orthogonality,
exact 2 √
× 2 square root, G√
12 = 0, radicand identity, rational bounds proving
√
r(2 2) > 1.048, r(−) ( 2) > 1.109, r(+) ( 2) < 0.452, jump > 2.45×; Ising Metzler positivity,
classical/pinch factorization, 4w + 2 degree bound, w = 1 coefficient positivity, Araki support radius
& geometric tail, Petz surplus ratio bound, JW dispersion & Matsubara monotonicity; HHH bound,
worst-case dominance, Heisenberg & collar EWR bounds, repetition code obstruction, deformed
3-qutrit normalization, ΦC = 31 I3 , closed-form Fent , strict degradation, both rational Pythagorean
witnesses, perturbative 12 ratio.

Zero-float SymPy /
Fraction verified (4
suites, 5/5 pytest)

Full 8 × 8 symbolic derivation of G11 , G12 = 0, G22 , Λ(s1 ) (c), I = 2(1 + c2 ) ln(2) ε2 , certified
2 2 2 2 6
J1 J2 hx β for hz = 0
rational ln 2 series bounds; full 8 × 8 3-site Ising O(β 6 ) expansion giving 45
and hz = 12 ; full 27 × 27 deformed 3-qutrit codewords, ΦC , Fent , IΦ , Taylor series, and 3-qubit
repetition code CMI.

Analytically proved in
prose (invoking
standard cited
theorems)

Fawzi–Renner / JRSWW universal rotated Petz bound [7, 10]; Jensen proof of D1/2 ≤ D1 ;
real-analyticity and O(β 4w+2 ) divisibility in Theorem 4.1(iii); full-rank continuity of rP > 1 in
Theorem 3.4(iii); HHH/Nielsen identity [9, 15] and dual-norm Heisenberg bound.

Finite-N numerical ED
benchmarks
(regenerable)

Open 1D mixed-field Ising chains (N ∈ {8, 9, 10}, 146 points): censored CMI/Petz slopes, small-β
2 6
verification of 45
β , global maximum rP = 0.61583, rotated/twirled controls at N = 9, and
finite-ε/δ = 10−5 full-rank witness checks.

Explicitly open /
external hypotheses

Universal compliance of stoquastic Gibbs states with unrotated Petz (rP ≤ 1); unconditional bulk
low-temperature d ≥ 2 non-commuting Gibbs CMI clustering; deriving holographic bulk–boundary
isometries and Choi CMI decay from quantum gravity (Layer II).

9

Conclusion

By correcting Version 1’s Fawzi–Renner factor-of-2 convention and replacing its retracted Ising overshoot
claim with exact finite-dimensional mathematics, Version 2 establishes a sharp, fully verified picture of
the non-Gaussian CMI clustering–recovery bridge. On the one hand, unrotated Petz recovery obeys
Petz
− ln Fsq
≤ I universally and sharply for classical/commuting states (r ≤ 1, near-Markov limit 12 )
and with > 38% margin throughout the interacting 1D mixed-field Ising chain (r ≤ 0.61583), governed
2 6
by stoquasticity, O(β 4w+2 ) collar pinching ( 45
β at w = 1), Araki contraction, and Petz-surplus ratio
suppression (αPetz ≈ 2αCMI at hz = 0). On the other hand, non-commuting quantum states with negative
Petz
phase interference strictly violate − ln Fsq
≤ I—reaching r > 1.109 > 1 and exhibiting a > 2.45× single
sign-flip jump at identical CMI—confirming that modular-flow averaging in the universal rotated Petz
channel is genuinely indispensable even under the corrected squared-fidelity Fawzi–Renner bound. Finally,
our conditional EWR chain, classical repetition obstruction, and exact deformed three-qutrit holographic
AQEC family provide a calibrated, machine-checked bridge from CMI clustering to bulk-observable
reconstruction.

References
[1] Ahmed Almheiri, Xi Dong, and Daniel Harlow. Bulk locality and quantum error correction in AdS/CFT.
Journal of High Energy Physics, 2015(4):163, 2015.
[2] Huzihiro Araki. Gibbs states of a one dimensional quantum lattice. Communications in Mathematical
Physics, 14(2):120–157, 1969.
[3] Andreas Bluhm, Ángela Capel, and Antonio Pérez-Hernández. Exponential decay of mutual information
for Gibbs states of local Hamiltonians. Quantum, 6:650, 2022.
[4] Jordan Cotler, Patrick Hayden, Geoffrey Penington, Grant Salton, Brian Swingle, and Michael Walter.
Entanglement wedge reconstruction via universal recovery channels. Physical Review X, 9(3):031011,
2019.
[5] Xi Dong, Daniel Harlow, and Aron C. Wall. Reconstruction of bulk operators within the entanglement
wedge in gauge-gravity duality. Physical Review Letters, 117(2):021601, 2016.

18


[6] Lluis Eriksson. Beyond Gaussianity: Sharp obstructions, exact matrix-product and commutingGibbs bridges, and quantitative clustering–recovery theorems.
AIRR.SCIENCE Record
ARR-2025-6NR077ZRZ19NJ8RG, Version 2, 2026. https://airr.science/papers/ARR-2025-6NR
077ZRZ19NJ8RG/.
[7] Omar Fawzi and Renato Renner. Quantum conditional mutual information and approximate Markov
chains. Communications in Mathematical Physics, 340(2):575–611, 2015.
[8] Christopher A. Fuchs and Jeroen van de Graaf. Cryptographic distinguishability measures for quantummechanical states. IEEE Transactions on Information Theory, 45(4):1216–1227, 1999.
[9] Michał Horodecki, Paweł Horodecki, and Ryszard Horodecki. General teleportation channel, singlet
fraction, and quasidistillation. Physical Review A, 60(3):1888–1898, 1999.
[10] Marius Junge, Renato Renner, David Sutter, Mark M. Wilde, and Andreas Winter. Universal
recovery maps and approximate sufficiency of quantum relative entropy. Annales Henri Poincaré,
19(10):2955–2978, 2018.
[11] Kohtaro Kato and Fernando G. S. L. Brandão. Quantum approximate Markov chains are thermal.
Communications in Mathematical Physics, 370(1):117–149, 2019.
[12] Hyungwon Kim and David A. Huse. Ballistic spreading of entanglement in a diffusive nonintegrable
system. Physical Review Letters, 111(12):127205, 2013.
[13] Tomotaka Kuwahara, Kohtaro Kato, and Fernando G. S. L. Brandão. Clustering of conditional
mutual information for quantum Gibbs states above a threshold temperature. Physical Review Letters,
124(22):220601, 2020.
[14] Elliott Lieb, Theodore Schultz, and Daniel Mattis. Two soluble models of an antiferromagnetic chain.
Annals of Physics, 16(3):407–466, 1961.
[15] Michael A. Nielsen. A simple formula for the average gate fidelity of a quantum dynamical operation.
Physics Letters A, 303(4):249–252, 2002.
[16] Dénes Petz. Sufficient subalgebras and the relative entropy of states of a von Neumann algebra.
Communications in Mathematical Physics, 105(1):123–131, 1986.
[17] Dénes Petz. Sufficiency of channels over von Neumann algebras. The Quarterly Journal of Mathematics,
39(1):97–108, 1988.
[18] Pierre Pfeuty. The one-dimensional Ising model with a transverse field. Annals of Physics, 57(1):79–90,
1970.

19
