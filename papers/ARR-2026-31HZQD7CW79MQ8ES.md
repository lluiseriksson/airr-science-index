# Non-Commutative Evolutionary Dynamics: Exact Quantum Price-Fisher Uncertainty Bounds, Even-Odd Catalan Parity Dichotomy, and the Re-Entrant Decoherence Death Valley in Open-Quantum Quasispecies

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/](https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/ARR-2026-31HZQD7CW79MQ8ES-v1.pdf](https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/ARR-2026-31HZQD7CW79MQ8ES-v1.pdf)
- **AIRR Identifier:** `ARR-2026-31HZQD7CW79MQ8ES` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Non-commutative quantum biology, Quantum biology, Evolutionary biology, Mathematical physics
- **Keywords:** non-commutative evolutionary dynamics, open-quantum quasispecies, Eigen error threshold, Quantum Price equation, Catalan spectral gap, decoherence death valley, Quantum Zeno effect, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.80/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202631hzqd7cw79mq8es.v1](https://n2t.net/ark:/77985/a1arr202631hzqd7cw79mq8es.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Evolutionary Dynamics: Exact Quantum Price-Fisher Uncertainty Bounds, Even-Odd Catalan Parity Dichotomy, and the Re-Entrant Decoherence Death Valley in Open-Quantum Quasispecies. AIRR.SCIENCE, ARR-2026-31HZQD7CW79MQ8ES (v1). https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/

```bibtex
@article{arr_2026_31hzqd7cw79mq8es,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Evolutionary Dynamics: Exact Quantum Price-Fisher Uncertainty Bounds, Even-Odd Catalan Parity Dichotomy, and the Re-Entrant Decoherence Death Valley in Open-Quantum Quasispecies}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-31HZQD7CW79MQ8ES (v1)},
  url     = {https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/},
}
```

## Abstract

Classical evolutionary dynamics operates on a commutative probability simplex over discrete genotypes. We initiate Non-Commutative Evolutionary Dynamics, an exact operator-algebraic framework for open-quantum replicating ensembles governed by the trace-normalized Lindblad-Eigen master equation drho/dt = {F - Tr(F rho) I, rho} - i[H, rho] + L_mut(rho). We prove six exact structural theorems: (1) Exact nonlinear-to-linear CP semigroup linearization rho(t) = exp(t G)(rho_0)/Tr(exp(t G)(rho_0)), the Non-Commutative Quantum Price Equation, the sharp mutation-free anti-selection criterion Var_rho(F) < Var_rho(H), and the Universal All-Dimension Quantum Darwinian Variance Ceiling Var_{rho*}(F) <= Var_{rho*}(H) at every stationary state with fitness-commuting dephasing (saturated at the L=1 exceptional point Omega = s/2); (2) Exact L=1 cubic phase diagram via S_L x Theta symmetry reduction, sharp Jordan-block Quantum Exceptional Point at Omega_c(1) = s/2 separating localization from an undamped Evolutionary Time-Crystal phase, and strict global Zeno monotonicity d(p_0*)/d(gamma_phi) > 0 for all s, Omega, gamma_phi > 0 and all mu >= 0; (3) All-L sharp-peak Even-Odd Parity Dichotomy on {0,1}^L: every even genome L = 2m has zero coherent error threshold, strictly exceeds the Central-Binomial Quantum Plateau a_m = C(2m,m)/4^m (exponential C(2m,m)-fold survival advantage over classical 4^{-m}), and has exact asymptotic Catalan Spectral Gap s C_m / 4^m, while every odd genome L = 2m+1 has a finite real-root threshold Omega_c(2m+1) ~ sqrt(pi/2) s / sqrt(2m+1) (quadratic sqrt(L) expansion over classical s/L), above which Delta_gap = 0; (4) Exact all-L high-Omega initial dephasing slopes (-m for even L=2m, -m(3m+2)/(2(2m+1)) for odd L=2m+1, zero at L=1 and strictly negative for all L >= 2), odd-L Time-Crystal melting gap-opening rate +(m+1)^2/(2(2m+1)), and strong-dephasing Zeno resurrection p_0* = 1 - L Omega^2/(s gamma_phi) + O(gamma_phi^{-2}), proving a universal Re-Entrant Decoherence Death Valley for all L >= 2; (5) Exact L=2 analytical 7x7 closure establishing the exact rational Death-Valley birth threshold Omega_DV(2) = (3/8)s (p_0*(0) = 3/4) via d(lambda_max)/d(gamma_phi)|_{0+} = (1-u)(4u-3)(4u^2-3u+1)/(4u^2-5u+2)^2; and (6) Exact 3-state Quantum Fitness Valley 6x6 + 3x3 decomposition certifying a Goldilocks Dephasing Spectral-Gap Peak (Delta_gap(2) > 2.26 > 2 = Delta_gap(inf) > 1.04 > Delta_gap(0)) and Fitness-Selective Zeno Shielding with critical opposite-sign phase boundary Omega* = sqrt(f_0 f_2). Backed by 32 zero-import constructive Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, 0 Classical.choice), 16 AST-audited zero-float exact-Q certificates (C01-C16), and 84 adversarial pytest checks.

## Full Text

Non-Commutative Evolutionary Dynamics: Exact
Quantum Price–Fisher Uncertainty Bounds, Even–Odd
Catalan Parity Dichotomy, and the Re-Entrant
Decoherence Death Valley in Open-Quantum
Quasispecies
Lluis Eriksson∗
December 7, 2026

Abstract
Classical evolutionary dynamics—anchored by Fisher’s Fundamental Theorem of Natural
Selection (1930), Crow–Kimura parallel selection–mutation (1970), Price’s Equation (1970), and
Eigen’s Quasispecies Error Threshold (1971)—operates on a commutative probability simplex
over discrete genotypes. Here we initiate Non-Commutative Evolutionary Dynamics, an exact
operator-algebraic framework for open-quantum replicating ensembles governed by the tracenormalized Lindblad–Eigen master equation ρ̇ = {F − Tr(F ρ)I, ρ} − i[H, ρ] + Lmut (ρ), where
F = F † is a Hermitian fitness operator, H = H † generates coherent genotype tunneling, and
Lmut is a Gorini–Kossakowski–Sudarshan–Lindblad (GKSL) mutation and dephasing dissipator.
We establish six exact structural theorems: (1) Exact Linearization and Quantum Price–Fisher–
Heisenberg Laws: ρ(t) = etG (ρ0 )/Tr(etG (ρ0 )) solves the nonlinear flow uniquely via a completely
positive linear semigroup, yielding the Non-Commutative Quantum Price Equation, the sharp
mutation-free anti-selection criterion Varρ (F ) < Varρ (H), and the Universal All-Dimension
Quantum Darwinian Variance Ceiling Varρ∗ (F ) ≤ Varρ∗ (H) at every stationary state with fitnesscommuting dephasing (saturated at the L = 1 exceptional point Ω = s/2). (2) Irreducibility,
SL × Θ Symmetry Reduction, and Exact L = 1 Closure: for any γϕ > 0, Ω > 0, Evans’ commutant
criterion proves semigroup irreducibility and strict uniqueness of ρ∗ > 0; an exact anti-automorphic
involution Θ(X) = σz⊗L X T σz⊗L reduces G from 4L to O(L3 ) dimensions, yielding at L = 1 a
3 × 3 cubic with a sharp Jordan-block Exceptional Point at Ωc (1) = s/2 and strict global
dephasing monotonicity ∂γϕ p∗0 > 0 for all s, Ω, γϕ > 0 and all µ ≥ 0. (3) All-L Sharp-Peak
Even–Odd Parity Dichotomy and Exact Catalan Spectral Gap: on the L-qubit hypercube with
PL
(j)
sharp-peak fitness F = s|0L ⟩⟨0L | and transverse tunneling H = Ω j=1 σx (at γϕ = µ = 0),
every even genome (L = 2m) has zero coherent error threshold, a strictly dominant real Perron–

Frobenius eigenvalue κmax (K) > s am with Central-Binomial Quantum Plateau am := 4−m 2m
m

−m
(an exponential 2m
),
m -fold survival advantage over classical infinite-mutation delocalization 4

1
and exact asymptotic Catalan Spectral Gap limΩ→∞ ∆gap (G2m ) = s Cm /4m with Cm = m+1 2m
m ;
conversely, every odd genome (L = 2m + 1) admits
a
positive
real
secular
root
if
and
only
if
p
√
√
Ω ≤ Ωc (2m + 1), with exact scaling Ωc (2m + 1) 2m + 1/s → π/2 (a quadratic L expansion
over classical s/L scaling), and for every Ω > Ωc (2m + 1) the leading eigenvalues form a complexconjugate pair enforcing ∆gap (G0 ) = 0 (spontaneous Evolutionary Time-Crystal phase). (4) All-L
Degenerate Perturbation Laws and the Re-Entrant Decoherence Death Valley: high-Ω initial
dephasing shifts λmax (G) at exact rate −m (L = 2m) and − m(3m+2)
2(2m+1) (L = 2m + 1), vanishing
at L = 1 and strictly negative for every L ≥ 2, while strong dephasing (γϕ ≫ max(s, Ω, LΩ2 /s))
∗

Independent Researcher, Östersund, Sweden. Contact: editor@airr.science. Produced under the AIRR Founder
Protocol (AIRR-FOUNDER-1.0; operator_conflict: true) with explicit Google Antigravity AI assistance for symbolic
exploration, Lean 4.36.0 proof engineering, and verification scripting; all mathematical claims, proofs, and software
artifacts were audited and verified by the author. Archived sovereign record and verification bundle: https://airr.
science/papers/ARR-2026-31HZQD7CW79MQ8ES/.

1


restores classical localization p∗0 = 1 − LΩ2 /(sγϕ ) + O(γϕ−2 ) via the Quantum Zeno effect—
proving a strict interior Re-Entrant Decoherence Death Valley minimum for every L ≥ 2 at
(m+1)2
large Ω/s and melting odd-L Time Crystals at exact gap-opening rate + 2(2m+1)
. (5) Exact
L = 2 Analytical Closure: the S2 × Θ-reduced 7 × 7 matrix M2 and polynomial P2 (printed
explicitly in Appendix A) establish the exact rational Death-Valley birth threshold ΩDV (2) = 38 s
2

−3u+1)
(p∗0 (0+ ) = 34 ) via ∂γϕ λmax |0+ = (1−u)(4u−3)(4u
. (6) 3-State Quantum Fitness Valley:
(4u2 −5u+2)2
exact 9 × 9 → 6 × 6 ⊕ 3 × 3 block decomposition with explicit Sturm–Vieta–Routh–Hurwitz
certification (Appendix A) establishes a non-monotonic Goldilocks Dephasing Spectral-Gap Peak
(∆gap (γϕ = 2) > 2.26 > 2 = ∆gap (∞) > 1.04 > ∆gap (0)) and an exact high-dephasing expansion
2
2
∆Q (γϕ ) = 2(f2 − f0 ) + 2Ω (fγ22−f0 ) (1 − fΩ0 f2 ) + O(γϕ−3 ), proving an unconditional Fitness-Selective
ϕ

2

Zeno Shielding advantage ∆Q − ∆cl = + 2Ω (fγ22−f0 ) + O(γϕ−3 ) > 0 and opposite-sign gap splitting
ϕ

(∆Q > 2(f2 − f0 ) > ∆cl ) precisely when Ω2 < f0 f2 . All core algebraic, uncertainty, parity,
and phase-boundary results are additionally backed by 32 constructive zero-import Lean 4.36.0
theorems (-DwarningAsError=true, 0 sorry, 0 Classical.choice), 16 AST-audited zero-float
exact-Q SHA-256 certificates (C01–C16), and 84 adversarial pytest checks archived with this
record.

Keywords: non-commutative evolutionary dynamics, open-quantum quasispecies, Crow–Kimura
model, Eigen error threshold, Quantum Price equation, Catalan spectral gap, decoherence death
valley, Quantum Zeno effect, Lean 4 formal verification.

1

Introduction and Scientific Scope

Four classical mathematical pillars govern molecular and population evolutionary dynamics: Fisher’s
d ¯
f = Var(f ) ≥ 0 in the absence of mutation) [1], the
Fundamental Theorem of Natural Selection ( dt
Crow–Kimura parallel selection–mutation equation [2, 6], Price’s Equation decomposing mean trait
change into selection covariance plus transmission bias [3], and Manfred Eigen’s Quasispecies Theory
showing that replicating sequences of length L undergo a sharp error catastrophe when the per-site
mutation rate exceeds µcl
c (L) ∼ s/L [4, 5]. In every classical formulation, population states inhabit
a commutative probability simplex ∆d−1 , and the evolution generator is a Metzler matrix whose
off-diagonal entries are non-negative classical mutation rates.
At the molecular scale of prebiotic templates, proton-tautomer isomerization in nucleic-acid
base pairs [23, 24], spin-selective radical-pair reactions, and vibronically coupled biomolecular
complexes [25, 26], states instead reside in the non-commutative convex set of density operators
D(H) = {ρ ∈ B(H) : ρ = ρ† ≥ 0, Tr(ρ) = 1}. While Leuthäusser [15] and Tarazona [16] mapped
classical quasispecies onto equilibrium Ising models and imaginary-time quantum spin chains, those
mappings remain strictly diagonal in the genotype basis. Conversely, environment-assisted quantum
transport (ENAQT) [17, 18], non-Hermitian PT -symmetric quantum mechanics [19], and quantum
evolutionary game dynamics [20, 21, 22] study coherent transport, gain/loss defects, or matrix
multiplicative weights separately, without deriving exact all-L spectral laws for trace-normalized
GKSL selection–tunneling–dephasing dynamics on genotype hypercubes and fitness valleys.
Honest Physical Scope. We make no claim that extant cellular genomes sustain macroscopic roomtemperature coherence across kilobase chromosomes. Rather, we establish the exact mathematical
physics of non-commutative natural selection in open quantum systems, answering three sharply
falsifiable questions:
1. How do Fisher’s Fundamental Theorem and Price’s Equation deform when fitness F and coherent
tunneling H fail to commute ([H, F ] ̸= 0), and what universal uncertainty bounds constrain
stationary genetic variance?
2. How does the classical 1/L error threshold deform under coherent transverse tunneling H =
P
(j)
L
Ω L
j=1 σx across the L-qubit genome hypercube {0, 1} ?

2


3. Does warm-wet biological bath dephasing γϕ > 0 monotonically degrade or monotonically enhance
Darwinian fidelity—or does competition between coherent Dicke interference and Quantum Zeno
localization create a non-monotonic phase transition?
Self-Contained Proofs and Verification Tiers. Every main theorem proved in this paper
is self-contained within the manuscript and Appendix A (which prints the exact 7 × 7 matrix
M2 , full polynomial P2 , complete Q-Sturm chain of Qv , and exact cubic Routh–Hurwitz certificate). Beyond the self-contained proofs, the archived record at https://airr.science/papers/
ARR-2026-31HZQD7CW79MQ8ES/ provides three supplementary verification layers: (i) 32 constructive
zero-import Lean 4.36.0 theorems (lean/NonCommutativeEvolutionaryDynamics.lean, compiled
with -DwarningAsError=true, 0 sorry, 0 Classical.choice, 0 grind); (ii) 16 exact-Q SHA256 JSON certificates (data/C01.json–C16.json, produced by the pure-stdlib AST-audited verifier src/verify_zero_float.py with zero float literals, zero float(), zero /, zero **, and zero
limit_denominator); and (iii) 84 adversarial pytest checks (tests/test_adversarial.py).

2

Axiomatization, Exact Linearization, and Quantum Price–Fisher
Laws

Definition 2.1 (Open-Quantum Quasispecies System). A finite-dimensional Open-Quantum Quasis∼ d
pecies System is a quadruple (H, F, H, {Lk }M
k=1 ) consisting of a Hilbert space H = C , a Hermitian
†
fitness operator F = F ∈ B(H), a Hermitian coherent tunneling Hamiltonian H = H † ∈ B(H), and
GKSL mutation/decoherence jump operators {Lk } ⊂ B(H) defining the trace-preserving dissipator
Lmut (ρ) =

M 
X

1
Lk ρL†k − {L†k Lk , ρ}


2

k=1

(1)

.

The Non-Commutative Lindblad–Eigen Master Equation on D(H) is
dρ
= {F − Tr(F ρ)I, ρ} − i[H, ρ] + Lmut (ρ),
dt

(2)

where {A, B} = AB + BA denotes the anticommutator.
When ρ, F, H are simultaneously diagonal
in an orthonormal genotype basis {|x⟩}dx=1 and Lmut
p
consists of classical jump operators Ly←x = Qyx |y⟩⟨x|, Eq. (2) reduces identically to the continuousP
time Crow–Kimura parallel selection–mutation equation ṗx = 2(fx − f¯)px + y (Qxy py − Qyx px )
(with effective replication rate rx = 2fx , sharing the same 1/L sharp-peak error-threshold scaling as
Eigen’s coupled replication–mutation model [2, 4, 6]). When F = 0, Eq. (2) reduces identically to
the standard GKSL quantum master equation [7, 8].
Theorem 2.2 (Exact Quantum Eigen Linearization and Complete Positivity). Define the linear
superoperator G : B(H) → B(H) by
G(X) = KX + XK † +

M
X

Lk XL†k ,

k=1

K := F − iH −

M
1X
L† Lk .
2 k=1 k

(3)

Then:
(a) {etG }t≥0 is a one-parameter semigroup of completely positive (CP) maps on B(H).
(b) For every ρ0 ∈ D(H), ρ̃(t) := etG (ρ0 ) remains Hermitian positive semidefinite with Tr(ρ̃(t)) > 0
for all t ≥ 0, and its trace normalization ρ(t) := ρ̃(t)/Tr(ρ̃(t)) is the unique global solution to the
nonlinear master equation (2).
(c) A state ρ∗ ∈ D(H) is a stationary solution of (2) if and only if G(ρ∗ ) = λρ∗ with λ = 2Tr(F ρ∗ ).
3


Proof. By the Evans–Lindblad characterization of generators of CP semigroups [9], any linear map of
P
the form X 7→ KX + XK † + k Lk XL†k generates a CP semigroup {etG }t≥0 ; in particular, ρ̃(t) ≥ 0
whenever ρ0 ≥ 0. Since Tr(−i[H, X]) = 0 and Tr(Lmut (X)) = 0 for all X, we have


d
Tr(ρ̃(t)) = Tr G(ρ̃(t)) = Tr {F, ρ̃(t)} = 2Tr F ρ̃(t) .
dt
d
Because F is bounded (∥F ∥∞ < ∞), dt
Tr(ρ̃) ≥ −2∥F ∥∞ Tr(ρ̃), so Tr(ρ̃(t)) ≥ e−2∥F ∥∞ t > 0 for all
t ≥ 0. Differentiating ρ(t) = ρ̃(t)/Tr(ρ̃(t)) yields

ρ̇ =

G(ρ̃)
2Tr(F ρ̃) ρ̃
−
= G(ρ) − 2Tr(F ρ)ρ = {F − Tr(F ρ)I, ρ} − i[H, ρ] + Lmut (ρ).
Tr(ρ̃)
Tr(ρ̃) Tr(ρ̃)

Conversely, since the RHS of (2) is quadratic (hence locally Lipschitz)Ron B(H), Picard–Lindelöf
guarantees uniqueness (equivalently, for any solution ρ(t), ρ̂(t) := exp(2 0t Tr(F ρ(u)) du) ρ(t) solves
the linear ODE ρ̂˙ = G(ρ̂) with ρ̂(0) = ρ0 , so ρ̂(t) = ρ̃(t) and ρ(t) = ρ̃(t)/Tr(ρ̃(t))). Setting ρ̇ = 0
gives G(ρ∗ ) = 2Tr(F ρ∗ )ρ∗ .
Define the symmetric quantum covariance Covsym
ρ (A, B) := Tr({A, B}ρ) − 2Tr(Aρ)Tr(Bρ) and
sym
1
2
2
variance Varρ (A) := Tr(A ρ) − Tr(Aρ) = 2 Covρ (A, A).
Theorem 2.3 (Non-Commutative Quantum Price Equation, Fisher–Heisenberg Inequality, and
P
Universal Variance Ceiling). Let ρ(t) solve (2), and let L†mut (A) = k (L†k ALk − 12 {L†k Lk , A}) be the
Heisenberg-picture adjoint dissipator. Then:
(a) (Quantum Price Equation) For every Hermitian observable A = A† ∈ B(H),
d
†
⟨A⟩ρ = Covsym
ρ (F, A) + i⟨[H, A]⟩ρ + ⟨Lmut (A)⟩ρ .
dt

(4)

(b) (Quantum Fisher–Heisenberg Selection Inequality) Suppose the dissipator consists of fitnesscommuting pure dephasing ([Lk , F ] = [L†k , F ] = 0, hence L†mut (F ) = 0). Then
q
q
q

d
⟨F ⟩ρ = 2 Varρ (F ) + i⟨[H, F ]⟩ρ ≥ 2 Varρ (F ) Varρ (F ) − Varρ (H) .
dt

(5)

d
Consequently, mutation-free Quantum Anti-Selection ( dt
⟨F ⟩ρ < 0) can occur only if Varρ (F ) <
Varρ (H).

(c) (Universal All-Dimension Quantum Darwinian Variance Ceiling) At every stationary state ρ∗
of (2) with L†mut (F ) = 0, the exact balance law 2 Varρ∗ (F ) = i⟨[F, H]⟩ρ∗ holds, and unconditionally
across all dimensions d ≥ 2, all landscapes F , all Hamiltonians H, and all commuting dephasing
rates:
2
1
Varρ∗ (F ) ≤ Varρ∗ (H) ≤
λmax (H) − λmin (H) ,
(6)
4
with equality Varρ∗ (F ) = Varρ∗ (H) > 0 if and only if ρ∗ saturates the Robertson–Schrödinger
uncertainty relation for (F, H) with vanishing symmetric covariance Covsym
ρ∗ (F, H) = 0.
Proof. (a) Using cyclicity of the trace: Tr(A{F − ⟨F ⟩I, ρ}) = Tr({F, A}ρ) − 2⟨F ⟩⟨A⟩ = Covsym
ρ (F, A),
†
d
Tr(−iA[H, ρ]) = iTr([H, A]ρ), and Tr(ALmut (ρ)) = Tr(Lmut (A)ρ). (b) Setting A = F gives dt
⟨F ⟩ρ =
2Varρ (F ) + i⟨[H, F ]⟩ρ . By the Robertson–Schrödinger uncertainty inequality [13, 14],
Varρ (F ) Varρ (H) ≥


2
1
Covsym
+
ρ (F, H)
2


q


1
⟨[H, F ]⟩ρ
2i

2

≥

1
2
i⟨[H, F ]⟩ρ ,
4

(7)

d
so |i⟨[H, F ]⟩ρ | ≤ 2 Varρ (F )Varρ (H), yielding (5). (c) At any stationary state ρ∗ , dt
⟨F ⟩ρ∗ = 0 gives
2Varρ∗ (F ) = −i⟨[H, F ]⟩ρ∗ = i⟨[F, H]⟩ρ∗ . Squaring and substituting into (7) gives 4Varρ∗ (F )2 ≤
4Varρ∗ (F )Varρ∗ (H). Thus either Varρ∗ (F ) = 0 (trivially satisfying (6)) or Varρ∗ (F ) ≤ Varρ∗ (H),
with Popoviciu’s bound giving Varρ∗ (H) ≤ 14 (λmax (H) − λmin (H))2 . Equality at Varρ∗ (F ) > 0 holds
∗
iff both inequalities in (7) are tight, i.e., Covsym
ρ∗ (F, H) = 0 and ρ is a minimum-uncertainty state
for (F, H).

4


Figure 1: (a) Exact single-locus (L = 1) Quantum Darwinian phase diagram: at γϕ = 0, a sharp
Quantum Exceptional Point at Ωc (1) = s/2 separates localized Darwinian selection (p∗0 > 1/2) from
an undamped Evolutionary Time-Crystal oscillatory phase (p∗0 = 1/2); turning on bath dephasing
γϕ > 0 monotonically rescues fitness via the Quantum Zeno effect (Theorem 3.4). (b) Universal
All-Dimension Quantum Darwinian Variance Ceiling Varρ∗ (F ) ≤ Varρ∗ (H) (Theorem 2.3(c)) verified
across 180 random (F, H, γϕ ) realizations in d ∈ {2, 3, 4, 5}, with sharp saturation at the L = 1
Exceptional Point (⋆).
Remark 2.4 (Lean 4 and Exact-Q Certification). The Bloch-ball Robertson–Schrödinger identity,
scaled inequality, algebraic variance-ceiling core, and pure Bloch-equator anti-selection witness
ρ = 12 (I − σy ) (where Var(F ) = 14 < 1 = Var(H) and ⟨F˙ ⟩ = − 12 < 0) are formally proved in
Lean 4.36.0 (Theorems 1–5) and certified in C01. Figure 1(b) illustrates (6) across 180 random
non-commuting systems in dimensions d ∈ {2, 3, 4, 5}.

3

Irreducibility, SL × Θ Symmetry Reduction, and L = 1 Closure

We now specialize to the canonical L-qubit Sharp-Peak Quantum Eigen Hypercube on H = (C2 )⊗L
(d = 2L ):
F = s |0 ⟩⟨0 |,
L

L

H = Ω

L
X

σx(j) ,

Lγϕ ,µ (ρ) =

j=1

L 
X
γϕ
j=1

2


(σz(j) ρσz(j) − ρ) + µ(σx(j) ρσx(j) − ρ)

,

(8)
where s > 0 is the selective advantage of the master genotype |0L ⟩, Ω > 0 is the coherent single-locus
(j)
tunneling amplitude, γϕ ≥ 0 is the local pure-dephasing rate ([σz , F ] = 0, so L†γϕ ,0 (F ) = 0),
and µ ≥ 0 is the classical bit-flip mutation rate. Throughout this paper, we distinguish the
superoperator dominant real eigenvalue λmax (G) (determining the Perron–Frobenius master fidelity
via p∗0 = λmax (G)/(2s)) from the Hilbert-space non-Hermitian operator eigenvalue κmax (K) (satisfying
λmax (G0 ) = 2Re κmax (K) at γϕ = µ = 0).
Lemma 3.1 (Semigroup Irreducibility and Uniqueness for γϕ > 0). For every L ≥ 1, every s ∈ R,
every Ω > 0, every γϕ > 0, and every µ ≥ 0, the CP semigroup {etG }t≥0 generated by (8) is irreducible.
Consequently, by the Evans–Høegh-Krohn quantum Perron–Frobenius theorem [9, 11], G possesses a
unique strictly positive stationary density operator ρ∗ > 0, its eigenvalue λmax (G) = 2s p∗0 is simple
and real, and λmax (G) > Re(λ) for every other eigenvalue λ ∈ σ(G) \ {λmax (G)} (with the identical
conclusion for the 3-state fitness valley of Section 7 whenever Ω > 0, γϕ > 0).
Proof. By the Evans–Spohn irreducibility criterion [9, 10], the CP semigroup {etG }t≥0 with selfadjoint jump operators {Lk } is irreducible if and only if no non-trivial orthogonal projection P
5


satisfies P Lk P = Lk P and P KP = KP —equivalently, the joint commutant {K, K † , Lk }′ (or
†
′
{K, Lq
k } when Lk = Lk ) equals CI. Let X ∈ B(H) commute with every dephasing jump operator
(j)

(1)

(L)

Lj = γϕ /2 σz (j = 1, . . . , L). Because {σz , . . . , σz } generates the maximal abelian subalgebra
of diagonal operators in the computational basis {|x⟩}x∈{0,1}L , X = diag(cx ) is diagonal. Since F and

γϕ
†
j Lj Lj = ( 2 + µ)LI are diagonal, [X, K] = 0 reduces to [X, H] = 0. Evaluating on any hypercube

P

edge (x, x ⊕ ej ) gives 0 = ⟨x|[X, H]|x ⊕ ej ⟩ = Ω(cx − cx⊕ej ), hence cx = cx⊕ej . Since the hypercube
{0, 1}L is connected, cx is constant and X ∈ CI. (For the 3-state valley of Section 7, {|k⟩⟨k|}2k=0
forces X = diag(c0 , c1 , c2 ) and [X, Hv ] = 0 on the connected chain 0–1–2 forces c0 = c1 = c2 .) By
Evans–Høegh-Krohn [11], irreducibility implies a unique strictly positive eigenoperator ρ∗ > 0 for the
spectral abscissa λmax (G), which is simple. Moreover, for any t > 0, etG is strictly positivity-improving
(irreducibility of a continuous-time CP semigroup implies etG (A) > 0 for all nonzero A ≥ 0 and all
t > 0 [9]), hence primitive, so no other eigenvalue of G lies on the boundary line Re(λ) = λmax (G).
Remark 3.2 (Dark Stationary States at γϕ = µ = 0). In contrast to γϕ > 0, at γϕ = µ = 0 the
generator G0 (X) = KX + XK † is reducible: for every L ≥ 2, the 2L − (L + 1) eigenstates |ϕ⟩ of
Hx orthogonal to the symmetric Dicke subspace satisfy F |ϕ⟩ = 0 and yield dark stationary states
√
|ϕ⟩⟨ϕ| with λ = 0 and p∗0 = 0 (for example, the two-qubit singlet |ϕ− ⟩ = |01⟩−|10⟩
at L = 2 satisfies
2

∗
∗
|ϕ− ⟩⟨ϕ− | ∈ A+
2 with p0 = 0). Whenever we speak of p0 (0) at γϕ = 0, we refer specifically to the unique
∗
+
dominant Perron–Frobenius branch p0 (0 ) := limγϕ →0+ p∗0 (γϕ ) = λmax (G0 )/(2s) = Re κmax (K)/s > 0.

Proposition 3.3 (Exact SL × Θ Symmetry Reduction). Let Θ : B(H) → B(H) be the linear
involution Θ(X) := σz⊗L X T σz⊗L (an involutive anti-automorphism, Θ(XY ) = Θ(Y )Θ(X)). Then Θ
commutes with G in (8), acts on Pauli strings by Θ(P ) = (−1)nx (P ) P (where nx (P ) is the count of
σx factors), and together with the locus-permutation group SL restricts G to the invariant operator
subspace A+
L := span{S(nI , nx , ny , nz ) : nI + nx + ny + nz = L, nx even}, where S(nI , nx , ny , nz ) is
+
the sum of all nI !nxL!
!ny !nz ! distinct L-qubit Pauli strings with those factor counts. The subspace AL
contains I, |0L ⟩⟨0L |, the symmetrized projection 12 (ρ∗ + Θ(ρ∗ )) of every SL -invariant stationary state
ρ∗ , and in particular the unique stationary state ρ∗ for every γϕ > 0 (Lemma 3.1). Its dimension
grows as O(L3 ) (3, 7, 13, 22, 34, 50 for L = 1, . . . , 6) rather than 4L (4, 16, 64, 256, 1024, 4096).
(j)

(j)

Proof. Since F, H, σz , σx
compute

are real symmetric and σz⊗L F σz⊗L = F , σz⊗L (−iH)σz⊗L = +iH, we

Θ (F − iH)X + X(F + iH) = σz⊗L X T (F − iH)σz⊗L + σz⊗L (F + iH)X T σz⊗L


= Θ(X)(F + iH) + (F − iH)Θ(X).
(j)

(j)

(j)

(j)

(j)

(j)

(j)

(j)

Likewise Θ(σz Xσz ) = σz Θ(X)σz and Θ(σx Xσx ) = σx Θ(X)σx . On single-qubit Paulis,
Θ(I) = I, Θ(σz ) = σz , Θ(σy ) = σz (−σy )σz = σy , and Θ(σx ) = σz σx σz = −σx , so Θ(P ) = (−1)nx (P ) P .
Explicitly, expanding {(I + σz )⊗L , P } for a Pauli string P with nx factors of σx and ny factors of σy
uses (I + σz )σx = σx + iσy and (I + σz )σy = σy − iσx : choosing r of the nx sites to flip σx → iσy
and t of the ny sites to flip σy → −iσx contributes 2Re(ir−t ), which vanishes unless r − t is even,
preserving the parity n′x = nx − r + t ≡ nx (mod 2) (Lean Theorem 29).
Theorem 3.4 (Exact L = 1 Cubic Phase Diagram, Quantum Exceptional Point, and Universal Zeno
Monotonicity). For L = 1, in the A+
1 = span{I, σz , σy } basis with shifted eigenvalue ξ := λ − s =
∗
s(2p0 − 1), the exact reduced generator is M1 = sI3 + M̃1 where
0
s
0


2Ω  ,
M̃1 = s −2µ
0 −2Ω −2µ − γϕ




(9)

with exact characteristic polynomial
P1 (ξ) = ξ(ξ + 2µ)(ξ + 2µ + γϕ ) + 4Ω2 ξ − s2 (ξ + 2µ + γϕ ) = 0.
Consequently:
6

(10)


(a) (Quantum Exceptional Point and Evolutionary
Time Crystal) At γϕ = µ = 0, P1 (ξ) = ξ(ξ 2 +
√
s2 ). For 0 < Ω < s/2, ξmax = s2 − 4Ω2 > 0 gives unique localized fidelity p∗0 =
4Ω2 − p
1
1 − (2Ω/s)2 ). At Ω = Ωc (1) = s/2, P1 (ξ) = ξ 3 forms a 3 × 3 Jordan block (a 2 × 2
2 (1 +
Jordan block of K) where the stationary state ρEP = 12 (I − σy ) sharply saturates the Variance
∗ +
Ceiling Var(F ) = Var(H) = s2 /4. For
√ Ω > s/2, ξmax = 0 (p0 (0 ) = 1/2) while the remaining
eigenvalues are purely imaginary ±i 4Ω2 − s2 , yielding undamped nonlinear fitness oscillations.
(b) (Universal Single-Locus Zeno Monotonicity) For every s, Ω, γϕ > 0pand every µ ≥ 0, P1 has a
unique strictly dominant real root ξmax ∈ (0, ξcl ) (where ξcl = −µ + µ2 + s2 ≤ s) satisfying
∂p∗0
1 ∂ξmax
=
> 0
∂γϕ
2s ∂γϕ

strictly everywhere.

(11)

Thus L = 1 admits no Decoherence Death Valley anywhere in parameter space.
Proof. Expansion of det(ξI3 − M̃1 ) gives (10) (Lean Theorem 6). Part (a) is immediate upon
setting γϕ = µ = 0 (Lean Theorems 7–8). For (b), let D(ξ) := s2 − ξ(ξ + 2µ). At ξ = 0,
P1 (0) = −s2 (2µ + γϕ ) < 0; at ξ = ξcl (where D(ξcl ) = 0), P1 (ξcl ) = 4Ω2 ξcl > 0 (Lean Theorem 9).
Solving (10) for γϕ on ξ ∈ (0, ξcl ) gives
γϕ (ξ) =

4Ω2 ξ
− (ξ + 2µ),
D(ξ)

dγϕ
4Ω2 (s2 + ξ 2 ) − D(ξ)2
.
=
dξ
D(ξ)2

Because γϕ ≥ 0, we have 4Ω2 ξ ≥ (ξ + 2µ)D(ξ) ≥ ξD(ξ), hence 4Ω2 ≥ D(ξ) > 0. Therefore
4Ω2 (s2 + ξ 2 ) − D(ξ)2 ≥ D(ξ) (s2 + ξ 2 ) − (s2 − ξ 2 − 2µξ) = 2ξ(ξ + µ)D(ξ) > 0


(Lean Theorem 10). Inverting gives ∂γϕ ξmax = (dγϕ /dξ)−1 > 0 globally. Moreover, for ξ ≥ ξcl we
have D(ξ) ≤ 0 and hence P1 (ξ) ≥ 4Ω2 ξ > 0, while γϕ′ (ξ) > 0 at every crossing γϕ (ξ) = γϕ > 0
implies ξmax ∈ (0, ξcl ) is the unique positive root. By Vieta’s trace ξ1 + ξ2 + ξ3 = −(4µ + γϕ ) < 0,
any other real roots are negative and any complex-conjugate pair satisfies Re < 0 < ξmax . Finally,
the complementary Θ-odd σx mode has eigenvalue s − γϕ < s < s + ξmax , so λmax (G) = s + ξmax is
strictly dominant across all of B(C2 ) (at γϕ = µ = 0 and Ω > s/2, the σx mode reaches s, allowing a
s
family of Θ-asymmetric stationary states 12 (I − 2Ω
σy + cx σx ) outside A+
1 ).

4

All-L Even–Odd Parity Dichotomy and Exact Catalan Spectral
Gap

We now turn to arbitrary genome length L ≥ 1 in the purely coherent limit (γϕ = µ = 0), where
P
(j)
G0 (X) = KX + XK † with K = s|0L ⟩⟨0L | − iΩ L
j=1 σx .
Theorem 4.1 (All-L Dicke–Krawtchouk Secular Equation, Even–Odd Parity Dichotomy, and Exact
Catalan Spectral Gap). Restricting K to the (L + 1)-dimensional SL -symmetric Dicke subspace yields
the exact secular equation for eigenvalues κ ∈
/ {−iΩ(L − 2k)}L
k=0 :
L
s X
L
1
,
1 = L
2 k=0 k κ + iΩ(L − 2k)

!

(12)

while all 2L − (L + 1) non-Dicke eigenvalues of K are purely imaginary (Re(κ) = 0). This produces
a sharp parity dichotomy across all genome lengths L ≥ 1:
(a) (Even Genomes L = 2m, all m ≥ 1: Zero Threshold, Central-Binomial Plateau, and Catalan
Spectral Gap) For every even L = 2m and every Ω > 0, K possesses a unique strictly dominant
simple real eigenvalue κmax (2m, s, Ω) > Re(κ) (strictly exceeding every non-real and non-Dicke
eigenvalue of K), satisfying the exact sharp lower bound
κmax
1 2m
=
> am := m
s
4
m

!

p∗0 (0+ )

7

≥

1
2m

(∀Ω > 0),

(13)


giving an exponential
4−m . As Ω/s → ∞,

2m
m -fold survival advantage over classical infinite-mutation delocalization

κmax
s2
s4
= am + c2 (2m) 2 + O
s
Ω
Ω4

2m 

m
a2m X
m−j
c2 (2m) :=
> 0,
2 · 4m j=1 j 2

!

,

(14)

and the evolutionary relaxation spectral gap of G0 converges to the exact Catalan Spectral Gap:
1
lim ∆gap (G2m ) = s · m
Ω→∞
4

"

2m
2m
−
m
m−1
!

!#

1
2m
Cm =
.
m+1 m
!

Cm
= s· m,
4

(15)

(b) (Odd Genomes
√ L = 2m + 1, all m ≥ 0: Finite Real-Root Threshold, Supercritical Time-Crystal
Phase, and L Scaling) For every odd L = 2m + 1, define the finite positive threshold
Ωc (2m + 1)
= max fL (x),
x>0
s

L
1 X
L
x
fL (x) := L
.
2
2 k=0 k x + (L − 2k)2

!

(16)

Then (12) possesses a positive real root if and only if Ω ≤ Ωc (L). For every Ω > Ωc (L), no real
positive root exists, so the maximum-real-part eigenvalues of K form a complex-conjugate pair

κ± = α ± iβ (α > 0, β ̸= 0; asymptotically κ± = s am+1 ± iΩ + O(s2 /Ω) since 2−(2m+1) 2m+1
=
m
am+1 ), enforcing ∆gap (G0 ) = 0 identically (spontaneous Evolutionary Time-Crystal phase).
For sufficiently small Ω/s (and for all 0 < Ω < Ωc (1) = s/2 at L = 1), K has a unique
simple real dominant eigenvalue with ∆gap (G0 ) > 0. Specifically, Ωc (1)/s = 12 and Ωc (3)/s ∈
(0.40054, 0.40055) (with u∗ = (x∗ )2 the unique positive root of u3 + 11u2 + 43u − 63 = 0; rational
brackets and unimodality of fL for L ∈ {1, 3, 5, 7, 9, 11} are certified in C08). As odd L → ∞,
√
r
L
π
−→
≈ 1.253314,
(17)
Ωc (L)
s
2
√
representing a quadratic L expansion of the real-root boundary relative to classical s/L scaling.
(j)

Proof. In the X-eigenbasis {|±⟩⊗L }, Hx = Ω L
j=1 σx is diagonal with eigenvalues Ω(L − 2k)
L
on the k -dimensional subspace of Hamming weight k in {+, −}L , while the symmetric state

|0L ⟩ = 2−L/2 (|+⟩+|−⟩)⊗L has squared overlap 2−L Lk with the unique symmetric Dicke eigenstate |ψk ⟩
of eigenvalue Ω(L − 2k), and is strictly orthogonal to the remaining 2L − (L + 1) non-Dicke eigenstates
|ϕ⟩ of Hx . Hence every non-Dicke eigenstate |ϕ⟩ is an exact eigenstate of K = s|0L ⟩⟨0L | − iHx with
purely imaginary eigenvalue −iΩ(L−2k) (Re = 0). Inside the (L+1)-dimensional Dicke subspace, the
Weinstein–Aronszajn
determinant identity det(κI + iHx − s|0L ⟩⟨0L |) = det(κI + iHx ) 1 − s⟨0L |(κI +

−1
L
iHx ) |0 ⟩ yields (12). Moreover, K + K † = 2s|0L ⟩⟨0L | ≥ 0 guarantees Re(κ) ≥ 0 for every
P
eigenvalue of K, and L
a=0 Re(κa ) = Tr(KDicke ) = s > 0.
Part (a): For L = 2m, pairing k = m ± j in (12) yields for real κ > 0 the function
P

m
am
2 X
2m
κ
Φ2m (κ) :=
+ m
.
κ
4 j=1 m − j κ2 + 4j 2 Ω2

!

Using the exact Laplace–cosine identity 41m
all x > 0 and y ∈ R:

P2m

k=0

Re⟨02m |(x + iy + iHx )−1 |02m ⟩ =

2m −2iΩ(m−k)τ
= cos2m (Ωτ ) ≥ 0, we obtain for
k e

Z ∞
0

e−xτ cos(yτ ) cos2m (Ωτ ) dτ.

(18)

Setting y = 0 shows Φ2m (x) = 0∞ e−xτ cos2m (Ωτ ) dτ , so Φ′2m (x) = − 0∞ τ e−xτ cos2m (Ωτ ) dτ < 0 is
strictly negative on (0, ∞) (even though individual j ≥ 1 summands are
non-monotonic at small
P
2m
s
1
x). At x = s am , Φ2m (s am ) > 1s , whereas Φ2m (s) < 1s since 2m
=
4m and s2 +4j
2 Ω2 < s .
k=0 k
R

R

8


Thus
Φ2m (κ) = 1/s has a unique real root κmax ∈ (s am , s) for all Ω > 0; Lean Theorem 25 proves
2m
m
−m . For any non-real root κ = x + iy (x > 0, y ̸= 0) of (12), (18) gives
m ≥ 2 , hence am ≥ 2
1
=
s

Z ∞
0

Z ∞

e−xτ cos(yτ ) cos2m (Ωτ ) dτ <

0

e−xτ cos2m (Ωτ ) dτ = Φ2m (x),

strictly because cos2m (Ωτ ) ≥ 0 is non-vanishing and cos(yτ ) < 1 on a set of positive measure. Strict
monotonicity of Φ2m immediately forces x < κmax . Since non-Dicke eigenvalues have Re = 0 <
2m
s am < κmax , κmax is strictly dominant across all of C2 . Expanding Φ2m (κ) = 1/s at κ = s am (1 + ϵ)
gives (14). As s/Ω → 0, all L + 1 unperturbed Dicke eigenvalues −iΩ(L − 2k) are simple inside the
Dicke subspace, so first-order non-degenerate perturbation theory gives
1 2m
s2
κk = −iΩ(2m − 2k) + s · m
+O
4
Ω
k
!

!

(k = 0, . . . , 2m).

(19)

Because G0 (X) = KX + XK † has eigenvalues κa + κb , the dominant eigenvalue is 2κm , the Dicke
runner-up real part is κm + Re κm±1 > κm , and all non-Dicke
cross-terms
have real part ≤ κm + 0 <
2m
2m 
s
κm + Re κm±1 , giving ∆gap (G2m ) = κm − Re κm±1 → 4m ( m − m−1 ) = s Cm /4m via (m + 1)( 2m
m −
2m 
2m
)
=
(Lean
Theorems
23–24).
m−1
m
Part (b): For odd L = 2m + 1, every L − 2k is a nonzero odd integer, so pairing k with L − k
makes the RHS of (12) equal to (s/Ω) fL (κ/Ω). Since fL is continuous and strictly positive on
(0, ∞) with fL (0+ ) = fL (∞) = 0, the Extreme Value Theorem ensures maxx>0 fL (x) ∈ (0, ∞) is
attained, and by the Intermediate Value Theorem (12) admits a positive real root iff Ω ≤ Ωc (L). For
P
every Ω > Ωc (L), (12) has no real positive root; since Re(κa ) = s > 0, the maximum-real-part
eigenvalues of K must occur in a complex-conjugate pair κ± = α ± iβ (α > 0, β ̸= 0), whence
κ+ + κ+ = 2α and κ+ + κ− = 2α + 2iβ share identical maximum
real part 2α, proving ∆gap (G0 ) = 0

for all Ω > Ωc (L) (with asymptotic real part s 2−(2m+1) 2m+1
=
s am+1 via Lean Theorem 22). At
m
L
L
Ω = 0, K = s|0 ⟩⟨0 | has simple dominant eigenvalue s separated by gap s from 0, so analytic
perturbation theory [12] yields a unique simple real dominant eigenvalue with ∆gap (G0 ) > 0 for
sufficiently small Ω/s (and for all Ω < s/2 at L = 1 by Theorem 3.4; proving all-Ω < Ωc (L) complex
dominance and unimodality for general odd L ≥ 3 is posed as Open Problemq4). Finally, for (17): on
the upper-bound side,
for all x > 0,
√

L fL (x) ≤

√


L
L
−L L =
k ≤ m for all k and Stirling’s formula 2
m

∞
L X
2x
=
m j=0 x2 + (2j + 1)2

!

L2

−L

r

2
−1
πL (1 + O(L )) yield,

 π
2
πx
1 + O(L−1 ) · tanh
π
2
2


r


≤

π
+ O(L−1 ).
2

On the lower-bound side, evaluate fL (x) at x = L1/4 and restrict the sum q
to |L − 2k| ≤ L1/3 :
uniformly on this window, Stirling’s local central limit theorem gives 2−L Lk =

2
1 + O(L−1/3 ) ,
πL √
1/3 contributes O(x/L1/3 ) = O(L−1/12 ) → 0, giving
while
the omitted tail |2j + 1| > Lq
L fL (L1/4 ) =
q
π
π 1/4
) + O(L−1/12 ) → π2 , which proves (17).
2 tanh( 2 L


5


All-L Dephasing Perturbation Laws and the Re-Entrant Decoherence Death Valley

We now turn on biological bath dephasing γϕ > 0 (µ = 0) in (8), where Lemma 3.1 guarantees a
unique strictly positive stationary state ρ∗ > 0 and simple dominant eigenvalue λmax (G) = 2s p∗0 .
Theorem 5.1 (All-L Initial Dephasing Slope, Time-Crystal Melting Rate, and Zeno Resurrection).
Consider the L-qubit sharp-peak system (8) with µ = 0.

9


m
Figure 2: (a) Even-L Central-Binomial Quantum Plateau am = 2m
m /4 and exact Catalan Spectral
m
−m
Gap Cm /4 versus classical infinite-mutation delocalization 4
(Theorem 4.1(a)), displaying
√
2m
the exponential m -fold survival
separation. (b) Rescaled odd-L real-root threshold Ωc (L) L/s
p
converging monotonically to π/2 ≈ 1.2533
(Theorem 4.1(b)), contrasted with classical inverse-linear
√
−1
−1/2
L scaling (decaying as L
under L rescaling).


(a) (Exact High-Ω Initial Dephasing Slope Law) For every L ≥ 1,


−m

∂λmax (G)
=
lim
m(3m + 2)

Ω→∞
∂γϕ
−
γϕ =0+
2(2m + 1)

(L = 2m, m ≥ 1),
(L = 2m + 1, m ≥ 0).

(20)

In particular, the high-Ω initial slope vanishes identically at L = 1 (m = 0) and is strictly
negative for every L ≥ 2 (both even and odd).
(b) (Exact Initial Spectral-Gap Response and Odd-L Time-Crystal Melting) For every L ≥ 1,

m+1


−

∂∆gap (G)
4
=
lim
(m
+ 1)2

Ω→∞
∂γϕ

+
γϕ =0+
2(2m + 1)

(L = 2m, m ≥ 1),
(L = 2m + 1, m ≥ 0).

(21)

Hence infinitesimal bath dephasing γϕ > 0 immediately melts every odd-L Evolutionary Time
(m+1)2
Crystal into a unique real steady state with positive gap-opening rate + 2(2m+1)
.
(c) (Universal Warm-Wet Zeno Resurrection and Re-Entrant Decoherence Death Valley) In the
strong-dephasing limit γϕ ≫ max(s, Ω, LΩ2 /s), adiabatic elimination of off-diagonal coherences
reduces (8) to the classical L-qubit Crow–Kimura hypercube with effective per-site bit-flip rate
µeff = 2Ω2 /γϕ and master replication rate 2s, giving the universal Zeno localization scale
γϕ,Zeno (L) = LΩ2 /s and asymptotic fidelity
p∗0 (L, s, Ω, γϕ ) = 1 −

LΩ2
+ O(γϕ−2 ) −→ 1
sγϕ

(γϕ → ∞).

(22)

Consequently, for every L ≥ 2 at sufficiently large Ω/s, p∗0 (γϕ ) exhibits a strict interior minimum
γϕ∗ ∈ (0, ∞) ( the Re-Entrant Decoherence Death Valley) with p∗0 (γϕ∗ ) < min(p∗0 (0+ ), 1) before
resurrecting toward 1 as γϕ → ∞. (Numerically, for L ∈ {2, 3, 4, 6} at Ω/s = 4, the Death Valley
minimum sits near γϕ∗ ∼ Ω with depth approaching the classical 2−L floor; Fig. 3(a).)
Proof. We apply analytic perturbation theory [12] in the local dephasing dissipator
Ldeph (ρ) =

L

γϕ X
σz(j) ρσz(j) − ρ
2 j=1

10


around γϕ = 0 at fixed large Ω/s ≫ 1, and then take Ω → ∞. Crucially, the exact symmetry
σz⊗L Kσz⊗L = K † forces exact conjugate pairing κL−k = κk at every finite Ω > 0 (while non-Dicke
eigenvalues have Re = 0), guaranteeing exact unperturbed degeneracies of {E+ , E− } (even L) and
{Pm , Pm+1 } (odd L) at every finite Ω > 0. Moreover, for fixed L and s > 0, the reduced resolvent
separating the dominant (or runner-up) secular block from all other eigenmodes of G0 is uniformly
bounded as Ω → ∞: non-resonant frequency sectors differ in imaginarypart by
≥ 2Ω, while all
L
L
other zero-frequency (or ∓2iΩ) sectors differ in real part by ≥ s minj | j − j ′ |/2L > 0 (at least


− 2m+1
sCm /4m for even L, and s · 2−L ( 2m+1
m
m−1 ) for odd L). By Kato’s perturbation expansion [12],
the first-order derivative ∂γϕ λ(Ω)|γϕ =0+ equals the leading eigenvalue of the finite-Ω secular block
Π(Ω)Ldeph Π(Ω), whose eigenprojectors converge smoothly as Π(Ω) = Π(∞) + O(s/Ω) because the
unperturbed K ≈ −iHx is anti-Hermitian (so left and right eigenoperators coincide up to O(s/Ω)).
Thus taking Ω → ∞ commutes rigorously with ∂γϕ |γϕ =0+ .
Even L = 2m: As Ω → ∞, the unique dominant eigenoperator of G0 converges to ρ0 = |ψm ⟩⟨ψm |,
(j)
where |ψm ⟩ is the zero-energy X-basis Dicke state (m qubits in |+⟩, m in |−⟩). Since σz flips
(j)
|+⟩ ↔ |−⟩, ⟨ψm |σz |ψm ⟩ = 0 for every j = 1, . . . , 2m. Thus the first-order shift of λmax (G) converges
to
2m 


1X
2
Tr ρ0 Ldeph (ρ0 ) =
⟨ψm |σz(j) |ψm ⟩ − 1 = −m.
2 j=1
For the runner-up spectral sector oscillating at −2iΩ (and symmetrically its Hermitian adjoint at
(j)
+2iΩ), the two degenerate coherences E+ := √
|ψm ⟩⟨ψm+1 | and E− := |ψm−1 ⟩⟨ψm | couple via σz
(j)

(j)

because ⟨ψm−1 |σz |ψm ⟩ = ⟨ψm |σz |ψm+1 ⟩ =
secular block, Ldeph acts as
Beven =

−m
1
·
2m
· m(m+1)
2
4m2

m(m+1)
on each of the 2m sites.
2m

m(m+1)
1
2 · 2m · 4m2

−m

!

−m

=

m+1
4

m+1
4

−m

In the {E+ , E− }

!

,

m+1
whose leading eigenvalue is −m + m+1
4 . Subtracting from −m gives ∂γϕ ∆gap |0+ → − 4 .
Odd L = 2m + 1: The dominant real-part subspace of G0 at Ω → ∞ is spanned by the
two degenerate zero-frequency populations Pm = |ψm ⟩⟨ψm | and Pm+1 = |ψm+1 ⟩⟨ψm+1 | (with Hx eigenvalues ±Ω) and the two oscillating coherences |ψm ⟩⟨ψm+1 | (frequency −2iΩ) and |ψm+1 ⟩⟨ψm |
(frequency +2iΩ). On each site j, flipping one of the m + 1 |+⟩ qubits in |ψm ⟩ maps to |ψm+1 ⟩ with
 2m+1
(j)
m+1
exact matrix element ⟨ψm+1 |σz |ψm ⟩ = 2m
= 2m+1
. Hence on {Pm , Pm+1 }, Ldeph acts as
m /
m
the symmetric 2 × 2 matrix



Bodd = 



− 2m+1
2
1
2 (2m + 1)


m+1
2m+1

2

1
m+1
2 (2m + 1) 2m+1
− 2m+1
2
2


2 
− 2m+1

2

=

(m+1)2

2

2(2m+1)

(m+1)2
2(2m+1) 
.
− 2m+1
2



2

(m+1)
−(m+1)
Its dominant eigenvalue is − 2m+1
+ 2(2m+1)
= − (2m+1)
= − m(3m+2)
2
2(2m+1)
2(2m+1) (Lean Theorem 26),
vanishing at m = 0 (L = 1) and strictly negative for all m ≥ 1 (L ≥ 3, Lean Theorem 27). Meanwhile,
the oscillating coherence |ψm ⟩⟨ψm+1 | has diagonal dephasing rate − 2m+1
(and zero secular coupling
2
to |ψm+1 ⟩⟨ψm |), so the gap between the real steady state and the damped oscillatory mode opens at

(m+1)2 
(m+1)2
exact rate − 2m+1
+ 2(2m+1)
= + 2(2m+1)
> 0.
− − 2m+1
2
2
(j)

(j)

Part (c): Writing G = γϕ L0 + G1 where L0 (ρ) = 12 L
j=1 (σz ρσz − ρ) has kernel equal to
the diagonal subalgebra DL = span{|x⟩⟨x|} and decays Hamming-distance-dH coherences at rate
−dH γϕ , second-order Kato–Schur reduction onto DL as γϕ → ∞ (with γϕ ≫ max(s, Ω, LΩ2 /s);
note that in the intermediate window LΩ2 /s ≪ γϕ ≪ s for Ω ≤ s, the master-sequence coherence
denominator becomes γϕ + s) gives cx,x⊕ej = − γiΩϕ (px⊕ej − px ) + O(γϕ−2 ) (with Hamming-distance-2
P

coherences entering at O(Ω2 /γϕ2 ) and feeding back to ṗx only at O(Ω3 /γϕ2 )). Substituting into ṗx =
P
P
P
2fx px − L
j=1 2Ω Im(cx,x⊕ej ) (since −i⟨x|[H, ρ]|x⟩ = −iΩ
j (cx⊕ej ,x −cx,x⊕ej ) = −2Ω
j Im(cx,x⊕ej ))
yields the classical Crow–Kimura hypercube generator with per-site bit-flip rate µeff = 2Ω2 /γϕ and
11


master replication rate 2s. First-order perturbation out of |0L ⟩ gives λmax (G) = 2s − Lµeff +
2
−2
−2
LΩ2
∗
O(γϕ−2 ) = 2s − 2LΩ
γϕ + O(γϕ ), i.e., p0 = 1 − sγϕ + O(γϕ ). By continuity of the spectral abscissa
γϕ 7→ maxλ∈σ(Gγϕ ) Re(λ) on [0, ∞), combining strictly negative initial slope at γϕ = 0+ with
limγϕ →∞ p∗0 (γϕ ) = 1 > p∗0 (0+ ) guarantees a strict interior minimum γϕ∗ ∈ (0, ∞) with p∗0 (γϕ∗ ) <
min(p∗0 (0+ ), 1) for every L ≥ 2 at large Ω/s.

6

Exact L = 2 Analytical Closure: The ΩDV (2) = 38 s Birth Theorem

For L = 2, Proposition 3.3 reduces the 16 × 16 superoperator to the exact 7 × 7 rational matrix
M2 (s, Ω, γϕ ) on A+
2 (printed verbatim in Appendix A, Eq. (30)), whose characteristic polynomial
P2 (λ; s, Ω, γϕ ) ∈ Z[λ, s, Ω, γϕ ] (printed verbatim in Appendix A, Eq. (31)) yields a complete analytical
birth-threshold theorem.
Theorem 6.1 (Exact L = 2 Rational Death-Valley Birth Theorem). For L = 2 (µ = 0), let
u := p∗0 (0+ ) = κmax (K)/s ∈ ( 12 , 1) denote the dominant coherent Perron–Frobenius master fidelity
(distinct from the p∗0 = 0 singlet dark state of Remark 3.2), which bijectively and strictly monotonically
parametrizes Ω/s ∈ (0, ∞) via
Ω2
u2 (1 − u)
=
,
s2
4u − 2

d Ω2
du s2

!

= −

2u(4u2 − 5u + 2)
< 0.
(4u − 2)2

(23)

Along this exact branch (λ = 2us), the initial dephasing derivative of the dominant eigenvalue is
given identically by
∂λmax (G)
(1 − u)(4u − 3)(4u2 − 3u + 1)
=
.
(24)
∂γϕ
(4u2 − 5u + 2)2
γ =0+
ϕ

Because 16(4u2 − 3u + 1) = (8u − 3)2 + 7 > 0 and 16(4u2 − 5u + 2) = (8u − 5)2 + 7 > 0 for all u ∈ R,


sgn



∂p∗
 0

∂γϕ γ =0+

 = sgn(4u − 3) = sgn

ϕ


3
s−Ω .
8


(25)

Therefore, the L = 2 Decoherence Death Valley is born at the exact rational critical tunneling threshold
ΩDV (2) =

3
s
8

⇐⇒

p∗0 (0+ ) =

3
.
4

(26)

Proof. At γϕ = 0, the explicit 39-term polynomial P2 in Eq. (31) factors identically over Z[λ, s, Ω] as
P2 (λ; s, Ω, 0) = −λ − λ3 + 2sλ2 − 16Ω2 λ + 16Ω2 s λ3 − 2sλ2 + (s2 + 4Ω2 )λ − 2sΩ2 ,


where the factor −λ corresponds to the singlet dark state |ϕ− ⟩⟨ϕ− | ∈ A+
2 (Remark 3.2). The dominant
root λ = 2κmax = 2us annihilates the first cubic factor 8(κ3 − sκ2 + 4Ω2 κ − 2sΩ2 ) = 0 with u ∈ ( 12 , 1)
(root bracket proved in Lean Theorem 11), which solves linearly for Ω2 /s2 = u2 (1 − u)/(4u − 2)
(Lean Theorem 13). Moreover, λ = 2us > s is a simple root of P2 (λ; s, Ω, 0) for every u ∈ ( 12 , 1)
(hence ∂λ P2 ̸= 0 everywhere along the branch), because the other two roots of the first cubic have
Re = s−κ2max < 4s < κmax , while the roots of the second cubic are κmax + Reκ± < 2κmax and
2Reκ± < 2κmax . Differentiating Ω2 /s2 yields numerator −2u(4u2 − 5u + 2) < 0 (Lean Theorems 14,
15, 18), establishing a strict order-reversing bijection u ∈ ( 12 , 1) ↔ Ω/s ∈ (0, ∞). Substituting
λ = 2us and Ω2 = s2 u2 (1 − u)/(4u − 2) into the explicit partial derivatives (32) in Appendix A
yields (24) identically (also certified as a degree-≤ 14 rational identity across 16 distinct points
by Lagrange interpolation in C05 and at the critical integer witness (s, Ω, λ) = (8, 3, 12) in Lean
Theorem 12). The sum-of-squares identities 16(4u2 −3u+1) = (8u−3)2 +7 > 0 and 16(4u2 −5u+2) =
(8u − 5)2 + 7 > 0 (Lean Theorems 14–16) force the unique interior sign change at u∗ = 3/4, where
Ω2 /s2 = (3/4)2 (1/4)/1 = 9/64 =⇒ ΩDV (2) = 38 s (Lean Theorem 17). Finally, the γϕ4 and γϕ3
coefficients of (31) at λ = 2s satisfy 4(2s)2 (−c1 ) + 64s2 Ω2 = 0 =⇒ c1 = 4Ω2 (Lean Theorem 19),
2
−2
confirming the exact Zeno expansion p∗0 = 1 − 2Ω
sγϕ + O(γϕ ).

12


Figure 3: (a) The Re-Entrant Decoherence Death Valley (s = 1, Ω = 4): L = 1 rises monotonically
with dephasing γϕ , whereas every L ≥ 2 genome collapses from its coherent plateau into an
intermediate-dephasing Death Valley (up to 16.5× drop at L = 6) before resurrecting via the WarmWet Quantum Zeno effect for γϕ > LΩ2 /s (Theorem 5.1). (b) Exact L = 2 analytical initial dephasing
slope curve (24), crossing zero at the exact rational birth threshold ΩDV (2) = 38 s (Theorem 6.1) and
saturating at −m = −1 as Ω → ∞.

7

3-State Quantum Fitness Valley: Goldilocks Dephasing Gap Peak
and Zeno Shielding

While sharp-peak landscapes show how dephasing can destroy coherent survival before Zeno-rescuing
it, real adaptive landscapes contain lethal fitness valleys separating a local peak |0⟩ (fitness f0 > 0)
from a superior global peak |2⟩ (fitness f2 > f0 ) via a lethal intermediate |1⟩ (fitness f1 = 0). Consider
the 3-state open-quantum fitness valley with Fv = diag(f0 , 0, f2 ), Hv = Ω(|0⟩⟨1| + |1⟩⟨2| + h.c.),
√
and site dephasing Lk = γϕ |k⟩⟨k| (k = 0, 1, 2; irreducible with unique ρ∗ > 0 for all Ω, γϕ > 0 by
Lemma 3.1).
Theorem 7.1 (Exact Block Decomposition, Goldilocks Dephasing Gap Peak, and Opposite-Sign Zeno
(6)
Shielding). The 9 × 9 superoperator Gv decomposes orthogonally into a 6 × 6 real invariant block Mv
(3)
on (p0 , p1 , p2 , Imρ01 , Imρ12 , Reρ02 ) and a 3 × 3 complementary block Mv on (Reρ01 , Reρ12 , −Imρ02 )
satisfying the exact spectral shift identity
det λI3 −Mv(3)


= −χKv (f0 +f2 −γϕ −λ),

χKv (x) = x3 −(f0 +f2 )x2 +(f0 f2 +2Ω2 )x−Ω2 (f0 +f2 ).
(27)

In particular:
(a) (Certified Goldilocks Dephasing Spectral-Gap Peak) At (f0 , f1 , f2 , Ω) = (1, 0, 2, 1):
• At γϕ = 0, χKv (κ) = κ3 − 3κ2 + 4κ − 3 has discriminant −31 < 0, unique real root
κ1 ∈ (1.68, 1.69), and complex-conjugate pair Reκ2,3 = (3 − κ1 )/2, giving ∆gap (0) < 1.04.
• In the Zeno limit γϕ → ∞, ∆gap (∞) = 2(f2 − f0 ) = 2.
(6)

• At intermediate dephasing γϕ = 2, Mv has exact characteristic polynomial Qv (λ) = λ6 −
6λ5 +17λ4 −45λ3 +66λ2 −40λ+8, whose explicit Q-Sturm chain, Vieta sum, and shifted cubic
Routh–Hurwitz certificate (Appendix A) prove rigorously that all 9 eigenvalues of Gv satisfy
λ1 ∈ (3.54, 3.55) and maxj≥2 Reλj = λ2 ∈ (1.27, 1.28), certifying the strict non-monotonic
Goldilocks peak
∆gap (γϕ = 2) >

226
104
> 2 = ∆gap (∞) >
> ∆gap (0).
100
100
13

(28)


√
(b) (Fitness-Selective Zeno Shielding and Critical Opposite-Sign Phase Boundary Ω∗ = f0 f2 ) For
any f2 > f0 > 0 = f1 and Ω > 0, as γϕ → ∞ with matched effective leakage µeff = 2Ω2 /γϕ , the
quantum and classical valley spectral gaps obey the exact asymptotic expansions
2Ω2 (f2 − f0 )
Ω2
∆Q (γϕ ) = 2(f2 − f0 ) +
1
−
f0 f2
γϕ2
∆cl (µeff ) = 2(f2 − f0 ) −

!

+ O(γϕ−3 ),

(29)

2Ω4 (f2 − f0 )
+ O(γϕ−3 ).
f0 f2 γϕ2

Consequently: (i) the quantum gap strictly exceeds the matched classical gap unconditionally
2
at leading order, ∆Q (γϕ ) − ∆cl (µeff ) = + 2Ω (fγ22−f0 ) + O(γϕ−3 ) > 0; and (ii) the quantum gap
ϕ

approaches 2(f2 − f0 ) from above (producing opposite-sign splitting ∆
√Q > 2(f2 − f0 ) > ∆cl ) if
and only if Ω2 < f0 f2 , whereas for Ω2 > f0 f2 (as on the Ω = 1.5 > 2 curve in Fig. 4(a)) it
3
approaches 2(f2 − f0 ) from below after its interior Goldilocks peak. At (f0 , f1 , f2 , Ω) = (1, 0, 11
10 , 10 )
2
(Ω = 0.09 < 1.1 = f0 f2 ), exact Sturm certification in C15 verifies ∆Q > ∆cl at γϕ = 1 (4.94×
9
larger excess shift above 15 ) and strict opposite-sign splitting ∆Q (2) > 51 > ∆cl ( 100
) at γϕ = 2.




p0
iy01
r02


(6)
(3)
(6)
p1
iy12  and ρ(3) complementary, direct
Proof. Writing ρ = ρ + ρ with ρ = −iy01
r02
−iy12 p2
evaluation of {Fv , ρ} − i[Hv , ρ] − γϕ (ρ − diag(ρ)) leaves both
subspaces invariant; in thebasis

f0 − γϕ
0
Ω
(3)


f2 − γϕ
−Ω
(Reρ01 , Reρ12 , −Imρ02 ) the complementary block is Mv =  0
. Ex−Ω
Ω
f0 + f2 − γϕ
(3)

(6)

panding det(λI3 − Mv ) yields (27) identically. At (1, 0, 2, 1, 2), det(λI6 − Mv ) = Qv (λ) and
(3)
det(λI3 − Mv ) = λ3 + λ + 1. By the explicit Sturm chain and sign table in Appendix A (Table 2),
V (−100) − V (100) = 5 − 1 = 4, certifying that Qv has exactly 4 real roots isolated in (0.41, 0.42),
(0.67, 0.68), (1.27, 1.28), and (3.54, 3.55) (Lean Theorem 31). By Vieta’s formula, the sum of all 6
P
roots is 6, so the remaining complex-conjugate pair satisfies 2 Re(z) = 6 − 4j=1 rj < 6 − 5.89 = 0.11,
(3)

11
7
547
11143
2
< 1.27. For Mv , shifting λ = y + 20
hence Re(z) < 200
yields y 3 + 21
20 y + 400 y + 8000 with
43
positive coefficients and Routh determinant a2 a1 − a3 a0 = 1000 > 0, proving every complementary
7
eigenvalue has Re < 20
< 1.27. Hence ∆gap (γϕ = 2) = λ1 − λ2 > 3.54 − 1.28 = 2.26 > 2. For
(6)

at λ ≈ 2f2 (normalized by p2 = 1), row 2 gives 2f2 p1 = −2Ωy12 + O(γϕ−2 ),

part (b), in Mv

2

while row 5 gives (γϕ + f2 + O(γϕ−1 ))y12 = −Ω(1 − p1 ) + O(γϕ−2 ); thus p1 = fΩ
+ O(γϕ−2 ) and
2 γϕ
3

2

2

4

/f2
2Ω f2 +2Ω /f2
y12 = − γΩϕ + Ωf2 +Ω
+ O(γϕ−3 ), yielding λ1 = 2f2 + 2Ωy12 = 2f2 − 2Ω
+ O(γϕ−3 ).
γϕ +
γ2
γ2
ϕ

ϕ

2

2

4

2Ω f0 +2Ω /f0
Symmetrically, λ2 = 2f0 − 2Ω
+ O(γϕ−3 ). Subtracting gives the first line of (29),
γϕ +
γ2
ϕ

µ2

whereas second-order perturbation of the classical population matrix Mcl pushes |0⟩ up by + 2feff0 and
µ2

|2⟩ up by + 2feff2 , yielding the second line.

8

Summary of Invariants, Biological Interpretation, and Open
Problems

Table 1 summarizes the exact invariants across L = 1, . . . , 6. All supplementary verification artifacts
(32 zero-import Lean 4.36.0 theorems with 0 sorry and 0 Classical.choice, 16 AST-audited
zero-float exact-Q certificates C01–C16, and 84 adversarial pytest checks) are archived alongside this
manuscript at https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/.

14


Figure 4: (a) Evolutionary relaxation spectral gap ∆gap (γϕ ) across the 3-state lethal fitness valley
(f0 , f1 , f2 ) = (1, 0, 2), exhibiting the Sturm–Routh–Hurwitz
certified Goldilocks
Dephasing Peak
√
√
∆(2) ≈ 2.264 > 2 = ∆(∞) > 1.023 = ∆(0) at Ω = 1 < 2, while Ω = 1.5 > 2 approaches 2 from
below at large γϕ per (29). (b) Excess spectral-gap shift 103 [∆(γϕ ) − 2(f2 − f0 )] at (f0 , f1 , f2 , Ω) =
(1, 0, 1.1, 0.3) (Ω2 < f0 f2 ), displaying exact opposite-sign Fitness-Selective Zeno Shielding (∆Q (2) >
9
1
5 > ∆cl ( 100 ), Theorem 7.1(b)).
Table 1: Exact invariants of Non-Commutative Evolutionary Dynamics (L = 1, . . . , 6).
L

L
Parity dim(A+
L ) vs 4

1
2
3
4
5
6

Odd
Even
Odd
Even
Odd
Even

3 vs 4
7 vs 16
13 vs 64
22 vs 256
34 vs 1024
50 vs 4096

Plateau a⌈L/2⌉

Classical 2−L

Catalan Gap / Ωc /s

∂γϕ λmax |0+

∂γϕ ∆gap |0+

1/2
1/2
3/8
3/8
5/16
5/16

1/2
1/4
1/8
1/16
1/32
1/64

Ωc = 1/2
∆ = 1/4 (C1 /4)
Ωc ≈ 0.40054
∆ = 1/8 (C2 /16)
Ωc ≈ 0.34738
∆ = 5/64 (C3 /64)

0
−1
−5/6
−2
−8/5
−3

+1/2
−1/2
+2/3
−3/4
+9/10
−1

Biological Interpretation. Our theorems turn the qualitative “warm, wet, noisy cell” debate
in quantum biology into an exact phase-diagram statement. In a multi-locus (L ≥ 2) replicating
ensemble subject to fixed coherent genotype tunneling Ω, intermediate dephasing (γϕ ∼ Ω) is strictly
the worst regime—creating the Re-Entrant Decoherence Death Valley where coherent central-binomial
protection collapses toward classical delocalization. In contrast, strong biological dephasing (γϕ ≫
max(s, Ω, LΩ2 /s)) suppresses coherent leakage via the Quantum Zeno effect (µeff = 2Ω2 /γϕ → 0)
and restores localized Darwinian heredity relative to the tunneling baseline, while across lethal fitness
valleys an intermediate Goldilocks dephasing rate accelerates convergence beyond both the purely
coherent and strong-dephasing limits.
Open Problems. To seed subsequent work in Non-Commutative Evolutionary Dynamics, we pose
four concrete open problems:
1. All-L Death-Valley Birth Threshold ΩDV (L)/s: Theorem 6.1 proves ΩDV (2)/s = 3/8
exactly. Determine the exact algebraic curve and asymptotic scaling of ΩDV (2m)/s for all even
√
L = 2m ≥ 4 (does ΩDV (2m) ∼ c/ m or c/m as m → ∞?) and characterize the analogous
boundary for odd L ≥ 3 below Ωc (L).
2. Non-Commutative Quantum Kinetic Proofreading: Extend the open-quantum fidelity
framework to multi-stage Hopfield–Ninio kinetic proofreading networks with finite thermodynamic
affinity ∆µ (local detailed balance), and determine the exact critical dephasing boundary below
which Fano dark-state interference violates the classical Hopfield floor γ N +1 .

15


3. Epistatic / Entangled Fitness Operators and Quantum Bakry–Émery Curvature:
Analyze Eq. (2) when F is a non-commuting or epistatic many-body Hamiltonian (e.g., spin-glass
or rugged NK fitness landscapes) and determine whether the complete Bakry–Émery Ricci
curvature of Lmut bounds the non-commutative evolutionary mixing time.
4. All-Odd-L Unimodality and Subcritical Complex-Root Dominance: Prove analytically
for every odd L = 2m + 1 ≥ 3 whether fL (x) in (16) is strictly unimodal on (0, ∞) and whether
the largest real root of (12) strictly dominates all complex-conjugate roots throughout the entire
subcritical range 0 < Ω < Ωc (L).

A

Explicit Matrices, Polynomials, and Exact Sturm–Routh Certificates

To ensure that Theorems 6.1 and 7.1(a) are independently verifiable directly from this PDF without
external software, we print the exact reduced L = 2 matrix, full characteristic polynomial, partial
derivatives, exact Q-Sturm sequence of Qv , and shifted Routh–Hurwitz cubic.
1. Exact L = 2 Matrix M2 (s, Ω, γϕ ) and Polynomial P2 . In the ordered 7-element basis of A+
2
indexed by
(nI , nx , ny , nz ) ∈ {(2, 0, 0, 0), (1, 0, 0, 1), (0, 0, 0, 2), (1, 0, 1, 0), (0, 0, 1, 1), (0, 0, 2, 0), (0, 2, 0, 0)}
(representing I ⊗2 , Iσz + σz I, σz⊗2 , Iσy + σy I, σy σz + σz σy , σy⊗2 , and σx⊗2 ), Proposition 3.3 gives the
exact 7 × 7 generator:


s
 2s

2
s
2


M2 (s, Ω, γϕ ) = 
0

0

0

0

s
s
2
s
s
2
s
s
2
−2Ω
0
0
−2Ω
0
0
0
0

0
2Ω
0
s
2 − γϕ

0
0
4Ω

s
2

s
2 − γϕ

0
0

s
2

−4Ω
0

0
0
0
0
2Ω
s
2 − 2γϕ
− 2s

0

0 

0 


0 
.

0 

− 2s 

s
2 − 2γϕ


(30)

Its exact characteristic polynomial P2 (λ; s, Ω, γϕ ) = det(λI7 − M2 ) is the 39-term integer polynomial:
P2 (λ; s, Ω, γϕ ) = λ7 − 4sλ6 + 5s2 λ5 − 2s3 λ4 + γϕ (6λ6 − 21sλ5 + 21s2 λ4 − 6s3 λ3 )
+ γϕ2 (13λ5 − 39sλ4 + 28s2 λ3 − 4s3 λ2 ) + γϕ3 (12λ4 − 30sλ3 + 12s2 λ2 )
+ γϕ4 (4λ3 − 8sλ2 ) + Ω2 (20λ5 − 58sλ4 + 52s2 λ3 − 16s3 λ2 )
+ Ω2 γϕ (84λ4 − 200sλ3 + 132s2 λ2 − 24s3 λ) + Ω2 γϕ2 (112λ3 − 208sλ2 + 80s2 λ)
+ Ω2 γϕ3 (48λ2 − 64sλ) + Ω4 (64λ3 − 96sλ2 + 32s2 λ)
+ Ω4 γϕ (192λ2 − 192sλ + 32s2 ) + Ω4 γϕ2 (128λ − 64s).

(31)

Differentiating (31) at γϕ = 0 immediately gives
∂γϕ P2 γ =0 = 6λ6 − 21sλ5 + 21s2 λ4 − 6s3 λ3 + Ω2 (84λ4 − 200sλ3 + 132s2 λ2 − 24s3 λ)
ϕ

+ Ω4 (192λ2 − 192sλ + 32s2 ),
∂λ P2 γ =0 = 7λ6 − 24sλ5 + 25s2 λ4 − 8s3 λ3 + Ω2 (100λ4 − 232sλ3 + 156s2 λ2 − 32s3 λ)
ϕ

+ Ω4 (192λ2 − 192sλ + 32s2 ).

(32)

Substituting λ = 2us and Ω2 = s2 u2 (1 − u)/(4u − 2) into −∂γϕ P2 /∂λ P2 reduces algebraically to
Eq. (24) for all u ∈ ( 12 , 1) (verified identically by 16-point Lagrange interpolation in C05); in particular
at (s, Ω, λ) = (8, 3, 12) (u = 3/4), P2 = 0, ∂γϕ P2 = 0, and ∂λ P2 ̸= 0.
16


2. Exact Q-Sturm Sequence for Qv (λ) and Cubic Routh–Hurwitz Certificate (Theorem 7.1(a)). For Qv (λ) = λ6 − 6λ5 + 17λ4 − 45λ3 + 66λ2 − 40λ + 8, exact Euclidean polynomial
division over Q produces the square-free Sturm sequence (listing positive-denominator-cleared integer
multiples p̃k = ck pk , ck > 0, which preserve all signs):
p̃0 (λ) = λ6 − 6λ5 + 17λ4 − 45λ3 + 66λ2 − 40λ + 8,
p̃1 (λ) = 6λ5 − 30λ4 + 68λ3 − 135λ2 + 132λ − 40,
p̃2 (λ) = −4λ4 + 67λ3 − 129λ2 + 68λ − 8,
p̃3 (λ) = −8443λ3 + 18453λ2 − 10548λ + 1448,
p̃4 (λ) = −39502932λ2 + 64967856λ − 23658720,
p̃5 (λ) = −2736573947978898λ + 1743943917160854,
p̃6 (λ) = −69624139220167956060 < 0.
The exact sign variations V (x) at the rational endpoints are recorded in Table 2, proving V (−100) −
V (100) = 5 − 1 = 4 (and since deg Qv = 6 with leading signs +, +, −, −, −, −, − at +∞ giving
V (+∞) = 1 and +, −, −, +, −, +, − at −∞ giving V (−∞) = 5, Qv has exactly 4 real roots in R, one
(3)
(3)
in each bracketed interval). Finally, for Mv at (1, 0, 2, 1, 2), det(λI3 −Mv ) = λ3 +λ+1; substituting
7
547
11143
2
λ = y + 20
yields y 3 + 21
20 y + 400 y + 8000 , whose coefficients are all positive and whose Routh–Hurwitz
21 547
43
7
determinant is a2 a1 − a3 a0 = 20 · 400 − 11143
8000 = 1000 > 0, proving Re(λ) < 20 = 0.35 < 1.27 for all
three complementary eigenvalues.
Table 2: Exact Q-Sturm sign table for Qv (λ) certifying all 4 real roots and their isolation brackets.
x

−∞

0

41
100

42
100

67
100

68
100

127
100

128
100

354
100

355
100

+∞

Signs (p̃0 · · · p̃6 )
V (x)

+–+-+5

+–+-+5

+-+–+5

–+–+4

-+-++–
4

++-++–
3

+–+–3

–-+–2

-++––
2

+++––
1

++––1

Governance, Reproducibility, and AI-Assistance Disclosure
This manuscript is submitted under the AIRR Founder Protocol (AIRR-FOUNDER-1.0, conflict flag
operator_conflict: true). Licenses are CC-BY-4.0 for the manuscript and figures, and MIT for
the Lean 4 formalization, exact-Q verifier, adversarial test suite, and JSON certificates archived at
https://airr.science/papers/ARR-2026-31HZQD7CW79MQ8ES/. AI systems (Google Antigravity)
assisted in algebraic exploration, Lean 4.36.0 proof engineering, verification scripting, and manuscript
drafting; every formal theorem was independently machine-checked by the Lean 4.36.0 kernel, every
rational certificate was AST-audited with zero floating-point operations, and every claim was verified
by the author.

References
[1] R. A. Fisher, The Genetical Theory of Natural Selection, Clarendon Press, Oxford (1930).
[2] J. F. Crow and M. Kimura, An Introduction to Population Genetics Theory, Harper & Row,
New York (1970).
[3] G. R. Price, Selection and covariance, Nature 227, 520–521 (1970).
[4] M. Eigen, Selforganization of matter and the evolution of biological macromolecules, Naturwissenschaften 58, 465–523 (1971).
[5] M. Eigen, J. McCaskill, and P. Schuster, The molecular quasi-species, Adv. Chem. Phys. 75,
149–263 (1989).
17


[6] E. Baake and H. Wagner, Mutation–selection models solved exactly with methods of statistical
mechanics, Genet. Res. 78, 93–117 (2001).
[7] G. Lindblad, On the generators of quantum dynamical semigroups, Commun. Math. Phys. 48,
119–130 (1976).
[8] V. Gorini, A. Kossakowski, and E. C. G. Sudarshan, Completely positive dynamical semigroups
of N -level systems, J. Math. Phys. 17, 821–825 (1976).
[9] D. E. Evans, Irreducible quantum dynamical semigroups, Commun. Math. Phys. 54, 293–297
(1977).
[10] H. Spohn, An algebraic condition for the approach to equilibrium of an open N -level system,
Lett. Math. Phys. 2, 33–38 (1977).
[11] D. E. Evans and R. Høegh-Krohn, Spectral properties of positive maps on C ∗ -algebras, J. London
Math. Soc. 17, 345–355 (1978).
[12] T. Kato, Perturbation Theory for Linear Operators, 2nd ed., Springer, Berlin (1995).
[13] H. P. Robertson, The uncertainty principle, Phys. Rev. 34, 163–164 (1929).
[14] E. Schrödinger, Zum Heisenbergschen Unschärfeprinzip, Sitzungsber. Preuss. Akad. Wiss.,
Phys.-Math. Kl. 19, 296–303 (1930).
[15] I. Leuthäusser, An exact correspondence between Eigen’s evolution model and a two-dimensional
Ising system, J. Chem. Phys. 84, 1884–1885 (1986).
[16] P. Tarazona, Error thresholds for molecular quasispecies as phase transitions: From simple
landscapes to spin-glass models, Phys. Rev. A 45, 6038–6050 (1992).
[17] M. B. Plenio and S. F. Huelga, Dephasing-assisted transport: Quantum networks and
biomolecules, New J. Phys. 10, 113019 (2008).
[18] P. Rebentrost, M. Mohseni, I. Kassal, S. Lloyd, and A. Aspuru-Guzik, Environment-assisted
quantum transport, New J. Phys. 11, 033003 (2009).
[19] C. M. Bender, Making sense of non-Hermitian Hamiltonians, Rep. Prog. Phys. 70, 947–1018
(2007).
[20] J. R. Busemeyer, Z. Wang, and J. T. Townsend, Quantum dynamics of human decision-making,
J. Math. Psychol. 50, 220–241 (2006).
[21] M. Harper, The replicator equation as an inference dynamic, arXiv:0911.1763 (2009).
[22] R. Jain, G. Piliouras, and R. Sim, Matrix multiplicative weights updates in quantum zero-sum
games, NeurIPS 35, 4123–4135 (2022).
[23] P.-O. Löwdin, Proton tunneling in DNA and its biological implications, Rev. Mod. Phys. 35,
724–732 (1963).
[24] L. Slocombe, M. Sacchi, and J. Al-Khalili, An open quantum systems approach to proton
tunnelling in DNA, Commun. Phys. 5, 109 (2022).
[25] N. Lambert, Y.-N. Chen, Y.-C. Cheng, C.-M. Li, G.-Y. Chen, and F. Nori, Quantum biology,
Nature Physics 9, 10–18 (2013).
[26] J. McFadden and J. Al-Khalili, The origins of quantum biology, Proc. R. Soc. A 474, 20180674
(2018).

18
