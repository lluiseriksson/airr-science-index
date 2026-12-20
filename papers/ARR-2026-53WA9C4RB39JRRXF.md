# RIP-U and the omega = 0 Obstruction in Davies Dynamics: Upper Envelopes, Multi-Channel Dirichlet Floors, Nonlinear Two-Level Bounds, and Falsification Protocols

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-53WA9C4RB39JRRXF/](https://airr.science/papers/ARR-2026-53WA9C4RB39JRRXF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-53WA9C4RB39JRRXF/ARR-2026-53WA9C4RB39JRRXF-v2.pdf](https://airr.science/papers/ARR-2026-53WA9C4RB39JRRXF/ARR-2026-53WA9C4RB39JRRXF-v2.pdf)
- **AIRR Identifier:** `ARR-2026-53WA9C4RB39JRRXF` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Davies dynamics, GKLS generator, quantum coherence, KMS detailed balance, Dirichlet form, modified logarithmic Sobolev inequality, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.43/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202653wa9c4rb39jrrxf.v2](https://n2t.net/ark:/77985/a1arr202653wa9c4rb39jrrxf.v2)

## How to Cite

> Lluis Eriksson (2026). RIP-U and the omega = 0 Obstruction in Davies Dynamics: Upper Envelopes, Multi-Channel Dirichlet Floors, Nonlinear Two-Level Bounds, and Falsification Protocols. AIRR.SCIENCE, ARR-2026-53WA9C4RB39JRRXF (v2). https://airr.science/papers/ARR-2026-53WA9C4RB39JRRXF/

```bibtex
@article{arr_2026_53wa9c4rb39jrrxf,
  author  = {Lluis Eriksson},
  title   = {{RIP-U and the omega = 0 Obstruction in Davies Dynamics: Upper Envelopes, Multi-Channel Dirichlet Floors, Nonlinear Two-Level Bounds, and Falsification Protocols}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-53WA9C4RB39JRRXF (v2)},
  url     = {https://airr.science/papers/ARR-2026-53WA9C4RB39JRRXF/},
}
```

## Abstract

We establish a self-contained, machine-checked finite-dimensional theory of the dynamic hinge in typed separation-to-rate-to-power pipelines under weak-coupling Markovian Davies dynamics, resolving every mathematical, formalization-boundary, and falsifiability gap of Version 1 of ARR-2026-53WA9C4RB39JRRXF. First, for arbitrary (possibly degenerate) system Hamiltonians H, we prove Bohr-sector invariance and unconditional Delta_H-monotonicity (Delta_H-MONO) together with the exact non-commutative Frechet-integral derivative identity C_dot_{Delta_H,loss}(rho) = -Tr[L(rho)(log rho - log Delta_H[rho])] (repairing Version 1's false assumption that the energy-pinched algebra is commutative), and we refute general Delta-MONO for Delta != Delta_H via an exact one-qubit witness with C_dot_{Delta_X,loss}(rho) = -log(3/2) < 0 (Frobenius coherence loss rate -2/5). Second, under a factorized bath-correlation envelope (CORR), we pair Fourier-envelope inheritance with an exact exponential-correlator saturation witness at omega = 0 and a stretching-memory falsifier, prove simultaneous +-omega unitary diagonalization of multi-channel rate matrices Gamma(omega; epsilon) with a self-contained complex-observable KMS Dirichlet identity, and establish dual upper envelopes (RIP-U): a sharpened global nonlinear BRIDGE-P bound reducing Version 1's constant by an exact factor of 2, and a new temperature-uniform, c_min-free, lambda_min(sigma)-free linearized RIP-U theorem via exact Boltzmann-commutator cancellation (1/2) sqrt(gamma(omega)gamma(-omega)) * 4 cosh^2(beta*omega/4) = (1/2)(1 + e^{-beta|omega|/2})^2 gamma(|omega|) <= 2 gamma(|omega|), showing that omega = 0 uniquely attains the maximal prefactor 2. Third, we prove an exact parametric directionality separation kappa_down(epsilon)/kappa_up(epsilon) <= eta^2 inside a single REG+ qutrit family (eta = 1/32 => 1/1024 < 10^{-3}; exact dark subspace kappa_down = 0 < kappa_up at eta = 0). Fourth, we develop the full multi-channel omega = 0 obstruction theory: KMS detailed balance at omega = 0 forces Gamma(0) to be real symmetric positive semidefinite, yielding the exact complex-matrix identity E_sigma^(0)(O) = (1/2) sum_r mu_r ||[K_r, O]||_{2,sigma}^2; we refute Version 1 Appendix A's false non-Hermitian claim via an exact 2x2 nilpotent counterexample (0 != 1/4 and broken stationarity), prove KMS-paired recovery for A + A^dagger, and prove the exact observable-independent deviation law E_sigma^(+-omega)(O)/E_naive^(+-omega)(O) = sech(beta*omega/2) at omega != 0 (equality iff beta*omega = 0). Finally, we diagonalize E_sigma^(0) in the matrix-unit basis, characterize ker E_sigma^(0) = {K_r: mu_r > 0}', and prove an unconditional nonlinear two-level and block-direct-sum RIP-L lower floor r(rho) >= r^(0)(rho) > 2*Gamma_0 = ||Delta s_{12}||_{Gamma(0)}^2 (for coherent full-rank states with strictly positive omega = 0 block dephasing) via strict convexity of g(u) = h_2(1/2) - h_2(1/2 + sqrt(u)). All 38 algebraic, complex-matrix, and counterexample theorems are formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide, standard axioms only) and corroborated by an AST-audited zero-float Python/SymPy suite (5 suites, 6/6 pytest -W error).

## Full Text

--- Page 1 ---
RIP-U and the ω = 0 Obstruction in Davies
Dynamics:
Upper Envelopes, Multi-Channel Dirichlet Floors, Nonlinear Two-Level Bounds,
and Falsification Protocols
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026 (Version 2; AIRR.SCIENCE Record ARR-2026-53WA9C4RB39JRRXF)
Abstract
We establish a self-contained, machine-checked finite-dimensional theory of the dynamic
hinge in typed separation-to-rate-to-power pipelines under weak-coupling Markovian Davies
dynamics, resolving every mathematical, formalization-boundary, and falsifiability gap of
Version 1 of ARR-2026-53WA9C4RB39JRRXF. First, for arbitrary (possibly degenerate) system
Hamiltonians H, we prove Bohr-sector invariance and unconditional ∆H-monotonicity
(∆H-MONO) together with the exact non-commutative Fréchet-integral derivative identity ˙C∆H ,loss(ρ) = − Tr[L(ρ)(log ρ− log ∆H[ρ])] (repairing Version 1’s false assumption that the
energy-pinched algebra is commutative), and we refute general ∆-MONO for ∆ ̸= ∆H via
an exact one-qubit witness with ˙C∆X ,loss(ρ) = − log(3/2) < 0 (Frobenius coherence loss
rate −2/5). Second, under a factorized bath-correlation envelope (CORR), we pair Fourier-
envelope inheritance with an exact exponential-correlator saturation witness at ω = 0 and a
stretching-memory falsifier, and establish dual upper envelopes (RIP-U): a sharpened global
nonlinear BRIDGE-P bound reducing Version 1’s constant by an exact factor of 2, and a new
temperature-uniform, cmin-free, λmin(σ)-freelinearizedRIP-UtheoremviaexactBoltzmann–
commutator cancellation 1 2 √ γ(ω)γ(−ω) · 4 cosh2(βω/4) = 1 2 (1 + e−β|ω|/2)2γ(|ω|) ≤ 2γ(|ω|),
showing that ω = 0 uniquely attains the maximal prefactor 2. Third, we prove an exact
parametric directionality separation κ↓(ϵ)/κ↑(ϵ) ≤η2 inside a single REG+ qutrit family
(η = 1/32 ⇒ 1/1024 < 10−3; exact dark subspace κ↓ = 0 < κ↑ at η = 0). Fourth,
we develop the full multi-channel ω = 0 obstruction theory: KMS detailed balance at
ω = 0 forces the rate matrix Γ(0) to be real symmetric positive semidefinite, yielding
the exact complex-matrix identity E(0) σ (O) = 1 2 ∑ rµr∥[Kr,O]∥2 2,σ; we refute Version 1
Appendix A’s false non-Hermitian claim via an exact 2 × 2 nilpotent counterexample
(0 ̸= 1/4 and broken stationarity), prove KMS-paired recovery for A + A†, and prove the
exact observable-independent deviation law E(±ω) σ (O)/E(±ω) naive(O) = sech(βω/2) at ω ̸= 0
(equality if and only if βω = 0). Finally, we diagonalize E(0) σ in the matrix-unit basis,
characterize ker E(0) σ as the commutant {Kr : µr > 0}′, and prove an unconditional nonlinear
two-level and block-direct-sum RIP-L lower floor r(ρ) ≥r(0)(ρ) > 2Γ0 = ∥∆s12∥2 Γ(0) (for
coherent full-rank states with strictly positive ω = 0 block dephasing) via strict convexity of
g(u) = h2( 1 2 )−h2( 1 2 +√u). All 38 algebraic, complex-matrix, and counterexample theorems
are formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true,
0 sorry, 0 native_decide, standard axioms only) and corroborated by an AST-audited
zero-float Python/SymPy suite (5 suites, 6/6 pytest -W error).
1
AIRR.SCIENCE  ·  ARR-2026-53WA9C4RB39JRRXF v2  [Mathematical Physics]  8 Dec 2026

--- Page 2 ---
1 Scope, Parameter Discipline, and Relation to Version 1 and
Companion Records
Typed pipelines connecting geometric separation ϵ to decoherence rates κ(ϵ) and ulti-
mately to coherence-maintenance power rely on a sharp directional distinction between
worst-case upper envelopes κ↑(ϵ) and family-wide lower envelopes κ↓(ϵ) [7, 4]. Version 1
of ARR-2026-53WA9C4RB39JRRXF isolated the dynamic hinge in finite-dimensional Davies
(weak-coupling Markovian) dynamics [3, 1, 14], introducing the upper-envelope implication
(RIP-U), the zero-frequency Dirichlet identity E(0) σ (O) = γ(0) 2 ∥[S(0),O]∥2 2,σ, and a falsification
table. However, Version 1 contained several mathematical gaps and unverified sketches that
prevented it from standing as a complete, machine-checked technical core:
1. Degenerate-spectrum bug in the derivative identity: Version 1 Lemma 2.8 claimed
that d dt log ∆H[ρt] lies in a “commutative” pinched algebra. Whenever H has degenerate
eigenvalues—the exact setting where nontrivial non-diagonal ω = 0 jump operators
S(0) exist—the energy-pinched algebra AH = {X : ∆H(X) = X} is block-diagonal and
non-commutative. Theorem 2.4 repairs this rigorously using the integral representation
of the Fréchet derivative of the matrix logarithm.
2. Redundant factor of 2 and 1/cmin blow-up in BRIDGE-P: Version 1 Proposition 4.5
bounded ∥ log ρ− log ∆H[ρ]∥∞ by 2 log(1/pmin) instead of the sharp width log(1/pmin),
and its constant diverged as c−1 min near incoherent states. We sharpen the global nonlinear
constant by an exact factor of 2 (Theorem 4.2) and prove a new temperature-uniform, cmin-
free, λmin(σ)-free linearized RIP-U bound via exact Boltzmann–commutator cancellation
(Theorem 4.3).
3. False non-Hermitian claim in Version 1 Appendix A and omitted multi-
channel Γ(0): Version 1 Appendix A asserted that replacing S(0)2 by S(0)†S(0) yields
the same commutator identity for general non-Hermitian S(0), and Section 5 dropped
the bath-correlator matrix indices (α,β) introduced in Section 3. Theorem 5.4 explicitly
refutes that claim on a 2×2 rational nilpotent witness (both the commutator identity and
Gibbs stationarity fail), Theorem 5.5 establishes exact KMS-paired recovery for A + A†,
and Theorem 5.2 proves that KMS detailed balance at ω = 0 forces the multi-channel rate
matrix Γ(0) to be real symmetric positive semidefinite, yielding the exact complex-matrix
multi-channel Dirichlet identity.
4. Unproved ω̸= 0 deviation law: Version 1 Remark 5.10 only noted numerical “20%
to 57%” deviations of the plain-commutator formula at ω ̸= 0 and quoted an earlier
non-manifestly-positive expression. Theorem 5.6 proves the exact observable-independent
ratio law E(±ω) σ (O)/E(±ω) naive(O) = sech(βω/2) for every Hermitian observable O, aligned
with the corrected symmetric Bohr-channel decomposition of companion [5].
5. Gap between linearized witness floors and nonlinear lower envelopes κ↓(ϵ):
Version 1 Corollary 5.7 gave only a linearized observable floor. Theorem 6.3 proves an
unconditional nonlinear lower envelope r(ρ) ≥r(0)(ρ) > 2Γ0 = ∥∆s12∥2 Γ(0) on all full-rank
coherent qubit states and full-rank 2 × 2 block-direct-sum states, sharp as coherence
vanishes, while explicitly leaving general d≥ 3 non-block modified logarithmic Sobolev
inequalities (MLSI) open.
6. Unwitnessed falsifiers and absent formal verification: Every falsifier in Version 1
Table1isnowbackedbyanexplicitprovedtheorem, astandalonezero-MathlibLean4.36.0
proof (38 audited theorems over exact complex matrices Md(Q[i])), and an AST-audited
zero-float Python/SymPy verification suite.
2

--- Page 3 ---
Distinct scope relative to companion AIRR.SCIENCE records. Companion record [5]
(ARR-2026-79JR2RMHHP93RVAD) establishes the spatial-tail commutator reduction, sharp KMS
multiplication constant cσ = (λmax/λmin)1/4, KMS–BKM coherence-rate bridge, and transverse-
field Ising model (TFIM) exact-diagonalization diagnostics; companions [4, 8, 7, 9, 6] treat
the upstream Petz-recovery collar length, TFIM influence proxies, and downstream power
conversion. The present paper is completely self-contained and owns the distinct RIP-U upper-
envelope, multi-channel ω = 0 obstruction, exact sech(βω/2) deviation, nonlinear two-level
floor, and falsification-protocol theorem package.
Parameter convention and explicit non-claims. Throughout, ϵ≥ 0 denotes geometric
separation/buffer width and δ > 0 denotes tolerance/regularization; they are never interchanged.
We work strictly in finite Hilbert-space dimension d = dim H < ∞. We make no claim of
a Hamiltonian spectral gap, no thermodynamic-limit or Lieb–Robinson derivation of bath-
correlator factorization (CORR), no general d≥ 3 nonlinear MLSI bound for non-block-direct-
sum states, and no claim that RIP-U alone implies a uniform lower floor κ↓(ϵ) ≥κ0.
2 Davies Setting, Unconditional ∆H-MONO, and Refutation
for ∆ ̸= ∆H
Let H∼= Cd (d<∞) with system Hamiltonian H = H† = ∑ E∈spec(H) E ΠE, where {ΠE} are
the orthogonal spectral projectors of H (allowing arbitrary eigenspace degeneracies dim ΠE ≥ 1).
Fix inverse temperature β > 0 and the faithful Gibbs state σ = Z−1e−βH ≻ 0.
Definition 2.1 (Davies GKLS Generator and Lowering Bohr Operators). For Hermitian
system coupling operators Sα = S† α (α = 1,...,m) and Bohr frequencies ω∈B(H) := {E′−E :
E,E′∈ spec(H)}, define the lowering Bohr operators
Sα(ω) :=
∑
E′−E=ω
ΠESαΠE′, [H,Sα(ω)] = −ωSα(ω), Sα(−ω) = Sα(ω)†. (1)
A Davies generator L in the Schrödinger picture (with Heisenberg dual L♯ satisfying
Tr(O†L(ρ)) = Tr((L♯(O))†ρ)) has the GKLS form
L(ρ) = −i[H + HLS,ρ] + LD(ρ),
LD(ρ) =
∑
ω∈B(H)
m∑
α,β=1
γαβ(ω)
(
Sβ(ω)ρSα(ω)†− 1 2 {Sα(ω)†Sβ(ω),ρ} ) , (2)
where [HLS,H] = 0 is the Hermitian Lamb-shift Hamiltonian and each rate matrix Γ(ω) =
(γαβ(ω))m α,β=1 is Hermitian positive semidefinite (Γ(ω) = Γ(ω)† ⪰ 0) and obeys the KMS
detailed-balance condition
Γ(−ω)T = e−βω Γ(ω) ⇐⇒ γβα(−ω) = e−βωγαβ(ω) ∀ω∈B(H). (3)
Let Tt := etL (t≥ 0) denote the generated CPTP semigroup.
Definition 2.2 (Relative-Entropy Coherence, Instantaneous Loss, and Envelopes). Fix a
pinching (dephasing) CPTP map ∆ on Md(C). The ∆-coherence functional is C∆(ρ) :=
S(ρ∥∆[ρ]) = Tr(ρ(log ρ− log ∆[ρ])), and its instantaneous loss rate is
˙C∆,loss(ρ) := − d dt ⏐⏐⏐⏐ t=0 C∆(Tt(ρ)), (4)
3

--- Page 4 ---
whenever differentiable. For C∆(ρ) > 0, define r(ρ) := ˙C∆,loss(ρ)/C∆(ρ), and for a state family
Fϵ,
κ↑(ϵ) := sup
ρ∈Fϵ
C∆(ρ)>0
r(ρ), κ↓(ϵ) := inf ρ∈Fϵ
C∆(ρ)>0
r(ρ). (5)
The canonical energy pinching is ∆H(X) := ∑ E∈spec(H) ΠEXΠE, projecting onto the block-
diagonal commutant AH := {X ∈Md(C) : [H,X] = 0}.
Theorem 2.3 (Bohr-Sector Invariance and Unconditional ∆H-MONO for Degenerate H). Let
L be a Davies generator for an arbitrary (possibly degenerate) Hamiltonian H, and define the
Bohr sectors Bν := {X ∈Md(C) : [H,X] = −νX} so that B0 = AH = Ran(∆H). Then:
(i) Every individual Bohr dissipator DL(X) := LXL†− 1 2 {L†L,X} with L∈Bω (and likewise
every cross-term Sβ(ω)XSα(ω)†− 1 2 {Sα(ω)†Sβ(ω),X}) preserves every Bohr sector Bν,
as does −i[H + HLS,·].
(ii) Consequently, L◦ ∆H = ∆H ◦L and Tt ◦ ∆H = ∆H ◦Tt for all t≥ 0.
(iii) For every density matrix ρ, t↦→C∆H(Tt(ρ)) is nonincreasing on [0,∞); in particular, ˙C∆H,loss(ρ) ≥ 0 unconditionally whenever differentiable (∆H-MONO holds with no family
restriction).
Proof. (i) In any eigenbasis {|i⟩} of H with H|i⟩ = Ei|i⟩, X ∈Bν means Xij ̸= 0 ⇒Ej −Ei =
ν. If A ∈ Bν1 and B ∈ Bν2, then (AB)ij = ∑ kAikBkj ̸= 0 implies Ek −Ei = ν1 and
Ej −Ek = ν2, hence Ej −Ei = ν1 + ν2, so AB ∈Bν1+ν2. Moreover A ∈Bω ⇒ A† ∈B−ω.
Thus LXL† ∈Bω+ν−ω = Bν and L†L ∈B0, so L†LX,XL†L ∈Bν. The same applies to
Sβ(ω)XSα(ω)† and Sα(ω)†Sβ(ω) ∈B0, and to −i[H + HLS,·] since H + HLS ∈B0. (ii) Since
Md(C) = ⨁ ν Bν and ∆H is the projection onto B0 annihilating Bν for ν ̸= 0, invariance
of every Bν gives L◦ ∆H = ∆H ◦L directly, and exponentiating gives Tt ◦ ∆H = ∆H ◦Tt.
(Verified formally for arbitrary degenerate E in Lean 4.36.0: davies_bohr_sector_invariant,
davies_commutes_energyPinch.) (iii) By (ii) and monotonicity of quantum relative entropy under
CPTP maps [12, 13], for all t,s≥ 0,
C∆H(Tt+s(ρ)) = S
(
Ts(Ttρ) ∥ ∆H[Ts(Ttρ)]
)
= S
(
Ts(Ttρ) ∥Ts(∆H[Ttρ])
)
≤S
(
Ttρ∥ ∆H[Ttρ]
)
= C∆H(Ttρ).
Theorem 2.4 (Exact Non-Commutative Derivative Identity for Degenerate H). Let H be an
arbitrary (possibly degenerate) finite-dimensional Hamiltonian, let ∆ = ∆H, and let ρ≻ 0 be
any full-rank density matrix. Then t↦→C∆H(Tt(ρ)) is smooth near t = 0 and satisfies
˙C∆H,loss(ρ) = − Tr
(
L(ρ)
(
log ρ− log ∆H[ρ]
))
, (6)
with zero contribution from the Hamiltonian and Lamb-shift commutator −i[H + HLS,ρ].
Proof. Because ρ≻ 0 and ∆H is unital CPTP, τ := ∆H[ρ] ≻ 0; by continuity, ρt := Tt(ρ) ≻ 0
and τt := ∆H[ρt] ≻ 0 for small |t|. The matrix logarithm has the Fréchet derivative
d
dt
⏐⏐⏐⏐
t=0
log At =
∫ ∞
0
(A0 + sI)−1 ˙A0(A0 + sI)−1 ds (7)
for any C1 curve of positive definite matrices At ≻ 0. Using cyclicity of the trace and∫∞
0 (A0 + sI)−2A0 ds = A0 ·A−1 0 = I (valid without assuming [A0, ˙A0] = 0),
Tr
(
A0
d
dt
⏐⏐⏐⏐
t=0
log At
)
= Tr
(
˙A0
∫ ∞
0
(A0 + sI)−1A0(A0 + sI)−1 ds
)
= Tr( ˙A0). (8)
4

--- Page 5 ---
Applying this to At = ρt gives d dt ⏐⏐ 0 Tr(ρt log ρt) = Tr(L(ρ) log ρ) + Tr(L(ρ)) = Tr(L(ρ) log ρ)
since Tr L(ρ) = 0. For the second term, τt ∈AH for all t implies (τ + sI)−1 ∈AH and
˙τ0 = ∆H[L(ρ)] ∈AH; because AH is a closed subalgebra (even when non-commutative for
degenerate H), the integral (7) yields d dt ⏐⏐ 0 log τt ∈AH, i.e. ∆H (d dt ⏐⏐ 0 log τt ) = d dt ⏐⏐ 0 log τt. By
Hilbert–Schmidt self-adjointness of ∆H (energyPinch_self_adjoint in Lean 4.36.0),
Tr
(
ρ d dt ⏐⏐⏐⏐ t=0 log τt ) = Tr ( ∆H[ρ] d dt ⏐⏐⏐⏐ t=0 log τt ) = Tr( ˙τ0) = Tr(∆H[L(ρ)]) = Tr(L(ρ)) = 0. (9)
Hence d dt ⏐⏐ 0 Tr(ρt log τt) = Tr(L(ρ) log τ), proving (6). Finally, for K := H + HLS ∈ AH,
cyclicity gives Tr(−i[K,ρ] log ρ) = −i Tr(K[ρ, log ρ]) = 0, and because [log τ,K] ∈AH, self-
adjointness of ∆H gives Tr(−i[K,ρ] log τ) = −i Tr(ρ[log τ,K]) = −i Tr(∆H[ρ][log τ,K]) =
−i Tr([τ, log τ]K) = 0. Thus −i[H + HLS,ρ] contributes identically zero even when H is
degenerate and [HLS,τ] ̸= 0 inside a degenerate eigenspace.
Remark 2.5 (Repair of Version 1 Lemma 2.8). The two non-commutative cancellations in the
proof above—using (7) for Tr(τ d dt log τt) = 0 and using ∆H-self-adjointness plus [τ, log τ] = 0
to annihilate Tr(−i[HLS,ρ] log τ) even when [HLS,τ] ̸= 0 inside a degenerate eigenspace—
completely remove Version 1’s unwarranted assumption that AH is commutative.
Theorem 2.6 (Refutation of General ∆-MONO for ∆ ̸= ∆H). Consider the one-qubit
Davies generator L(X) = −i[H + HLS,X] + 4D|0⟩⟨1|(X) + D|1⟩⟨0|(X) with H = diag(0,ω0),
[HLS,H] = 0, and faithful Gibbs stationary state σ = diag(4/5, 1/5) (βω0 = log 4), the non-
energy σx-basis pinching ∆X(X) := |+⟩⟨+|X|+⟩⟨+| + |−⟩⟨−|X|−⟩⟨−|, and the full-rank state
ρ := diag(3/5, 2/5). Then:
(i) ∆X fails covariance with L: (∆X(L(ρ)))00 = 0 ̸= 3 2 = (L(∆X(ρ)))00.
(ii) For all t ≥ 0, Tt(ρ) = diag(p(t), 1 −p(t)) with p(t) = 4 5 − 1 5 e−5t and ∆X[Tt(ρ)] = 1 2 I,
while ˙p(0) = +1 > 0.
(iii) Thermal relaxation strictly creates ∆X-coherence:
˙C∆X,loss(ρ) = − log
(3
2
)
< 0, − d dt ⏐⏐⏐⏐ t=0 ∥Tt(ρ) − ∆X[Tt(ρ)]∥2 F = −2 5 < 0. (10)
Proof. Since H + HLS is diagonal, −i[H + HLS,·] annihilates ρ, 1 2 I, and every diagonal Tt(ρ);
direct matrix evaluation then gives L(ρ) = diag(1,−1), ∆X(ρ) = 1 2 I, ∆X(L(ρ)) = 0, and
L( 1 2 I) = diag( 3 2 ,− 3 2 ) (verified in Lean 4.36.0: qubit_deltaX_noncommute_witness, qubit_deltaX_
coherence_creation_witness). Along the exact trajectory p(t) = 4 5 − 1 5 e−5t, C∆X(Tt(ρ)) = log 2 +
p(t) log p(t) + (1 −p(t)) log(1 −p(t)), whose negative t-derivative at t = 0 is − ˙p(0) log(p(0)/(1 −
p(0))) = − log(3/2) < 0, and −2 Tr((ρ−∆X(ρ))L(ρ)) = −2( 1 10 ·1+(− 1 10 )·(−1)) = − 2 5 < 0.
3 Correlator Envelope Inheritance, Exact Saturation, and Fal-
sification
Assumption 3.1 (CORR: Factorized Bath-Correlation Envelope). For each separation ϵ≥ 0,
the bath correlation functions Gαβ(t; ϵ) obey
|Gαβ(t; ϵ)|≤gαβ(t) f(ϵ) ∀t∈ R, (11)
with nonnegative gαβ ∈L1(R) independent of ϵ and amplitude envelope f(ϵ) ≥ 0.
Theorem 3.2 (Fourier-Envelope Inheritance and Exact Lorentzian Saturation). Define the
Fourier rate coefficients γαβ(ω; ϵ) :=
∫
R eiωtGαβ(t; ϵ) dt.
5

--- Page 6 ---
(i) Under Assumption 3.1, for all ω∈ R and ϵ≥ 0,
|γαβ(ω; ϵ)|≤∥gαβ∥L1 f(ϵ), Tr Γ(ω; ϵ) ≤
( m∑
α=1
∥gαα∥L1
)
f(ϵ), (12)
and ∥Γ(ω; ϵ)∥op ≤∥Γ(ω; ϵ)∥F ≤
(∑
α,β∥gαβ∥2 L1 )1/2f(ϵ).
(ii) (Exact Saturation Witness) For the exponential correlator G(t; ϵ) = f(ϵ)e−λ|t| with
λ> 0 and f(ϵ) > 0, ∥g∥L1 = 2/λ and γ(ω; ϵ) = 2λ λ2+ω2 f(ϵ), which attains exact equality
γ(0; ϵ) = ∥g∥L1f(ϵ) at ω = 0 and strict inequality γ(ω; ϵ) <∥g∥L1f(ϵ) for every ω̸= 0.
Proof. (i) By the triangle inequality and Assumption 3.1, |γαβ(ω; ϵ)|≤
∫
R |Gαβ(t; ϵ)|dt ≤
f(ϵ)
∫
R gαβ(t) dt = ∥gαβ∥L1f(ϵ). The trace and Frobenius/operator-norm bounds follow im-
mediately since Γ(ω; ϵ) ⪰ 0 has nonnegative diagonal entries. (Discrete quadrature envelope
inheritance is verified in Lean 4.36.0: discrete_fourier_envelope_bound.) (ii) Direct integration
gives
∫
R eiωte−λ|t|dt = 2 ∫∞ 0 cos(ωt)e−λtdt = 2λ λ2+ω2 , equaling 2/λ = ∥g∥L1 at ω = 0 and strictly
smaller for ω̸= 0 (verified symbolically in zero-float SymPy and algebraically in Lean 4.36.0:
lorentzian_zero_freq_saturation).
Proposition 3.3 (Non-Factorizable Stretching-Memory Falsifier for CORR). For the
bath correlator G(t; ϵ) := e−|t|/(1+ϵ) (ϵ ≥ 0), the pointwise amplitude is uniformly bounded
(supt∈R |G(t; ϵ)| = 1), yet γ(0; ϵ) = 2(1 + ϵ) diverges linearly with ϵ (exceeding any proposed
constant bound M ≥ 0 at ϵ = M). Thus pointwise amplitude decay without an ϵ-independent
L1 time profile fails CORR and cannot yield a bounded rate envelope.
Proof. γ(0; ϵ) = 2
∫∞
0 e−t/(1+ϵ) dt = 2(1 + ϵ), and for every M ≥ 0, 2(1 + M) −M = 2 + M > 0
(verified in Lean 4.36.0: stretching_memory_corr_falsifier).
4 Dual RIP-U Upper Envelopes and Exact Directionality Sep-
aration
Version 1’s abstract RIP-U implication remains intact: whenever ∆-MONO, CORR, a non-
degeneracy condition REG, and a bridge inequality ˙C∆,loss(ρ) ≤CRIPf(ϵ)C∆(ρ) hold over Fϵ,
dividing by C∆(ρ) > 0 and taking the supremum gives κ↑(ϵ) ≤CRIPf(ϵ). We now discharge
the bridge assumption in two complementary regimes: a sharpened global nonlinear bound on
regularized families, and a completely cmin-free, λmin(σ)-free, temperature-uniform linearized
RIP-U theorem.
To treat general multi-channel Davies generators L = −i[H+HLS,·]+LD from Definition 2.1
uniformly in ϵ (including ϵ-dependent eigenbases of Γ(ω; ϵ)) and to define the KMS Dirichlet
form cleanly on all complex observables O∈Md(C), we first establish the simultaneous ±ω
unitary diagonalization and exact complex-O KMS Dirichlet identity.
Introduce the KMS inner product and dissipative Dirichlet form:
⟨A,B⟩σ := Tr(σ1/2A†σ1/2B), ∥A∥2 2,σ := ⟨A,A⟩σ,
Eσ(O) := −⟨O,L♯ D(O)⟩σ = Re ( −⟨O,L♯(O)⟩σ ) . (13)
The second equality in (13) holds identically for all O∈Md(C): setting K := H + HLS = K†
(which commutes with σ1/2), the Hamiltonian Heisenberg part L♯ H(O) = i[K,O] satisfies
⟨O, [K,O]⟩σ = ⟨[K,O],O⟩σ = Tr(σ1/2(O†K−KO†)σ1/2O) = Tr(σ1/2O†σ1/2(KO−OK)) =
⟨O, [K,O]⟩σ ∈ R, so −⟨O,L♯ H(O)⟩σ = −i⟨O, [K,O]⟩σ ∈iR is purely imaginary (and vanishes
identically whenever O = O†, giving Eσ(O) = −⟨O,L♯(O)⟩σ for every Hermitian observable).
6

--- Page 7 ---
Proposition 4.1 (Simultaneous ±ω Multi-Channel Diagonalization and Complex-O KMS
Dirichlet Identity). Let L = −i[H +HLS,·]+LD be any finite-dimensional KMS-detailed-balance
Davies generator as in Definition 2.1 with Hermitian couplings Sα = S† α (α = 1,...,m) and
rate matrices Γ(ω; ϵ) = Γ(ω; ϵ)†⪰ 0 obeying Γ(−ω; ϵ) = e−βωΓ(ω; ϵ)T. Define the ϵ-independent
Bohr norm envelopes
Mω :=


m∑
β=1
∥Sβ(ω)∥2 op


1/2
= M−ω. (14)
(i) (Simultaneous ±ω diagonalization with ϵ-uniform jump-norm bound) For each ω ≥ 0,
let Γ(ω; ϵ) = U(ω; ϵ) diag(γ1(ω; ϵ),...,γm(ω; ϵ))U(ω; ϵ)† be a unitary eigendecomposition
(γj(ω; ϵ) ≥ 0; at ω = 0, Theorem 5.2(i) guarantees U(0; ϵ) ∈O(m) real orthogonal). Then
Γ(−ω; ϵ) = U(ω; ϵ) diag(e−βωγ1(ω; ϵ),...,e−βωγm(ω; ϵ))U(ω; ϵ) † . Defining the rotated
eigen-jump operators
Lω,j(ϵ) :=
m∑
β=1
U(ω; ϵ)βj Sβ(ω), L−ω,j(ϵ) :=
m∑
β=1
U(ω; ϵ)βj Sβ(−ω) = Lω,j(ϵ)† (15)
(with L0,j(ϵ) = L0,j(ϵ)† at ω = 0), each Lω,j(ϵ) belongs to Bω, the dissipator decomposes
identically as
LD(ρ) =
∑
ω∈B(H)
m∑
j=1
γj(ω; ϵ) DLω,j(ϵ)(ρ), γj(−ω; ϵ) = e−βωγj(ω; ϵ), (16)
and Cauchy–Schwarz with unitarity of U(ω; ϵ) gives the ϵ-independent operator-norm
bound ∥Lω,j(ϵ)∥op ≤Mω for every ω,j,ϵ, while ∑m j=1 γj(ω; ϵ) = Tr Γ(ω; ϵ).
(ii) (Self-contained complex-O KMS Dirichlet identity) For every complex observable O ∈
Md(C),
Eσ(O) = −⟨O,L♯ D(O)⟩σ = 1 2 ∑ ω∈B(H) m∑ j=1 √ γj(ω; ϵ)γj(−ω; ϵ) ∥[Lω,j(ϵ),O]∥2 2,σ ≥ 0. (17)
In the diagonalized-channel case (Γαβ = δαβγα), U(ω; ϵ) = Im and Lω,α(ϵ) = Sα(ω).
Proof. (i) Taking the transpose of Γ(ω; ϵ) = U(ω; ϵ)D(ω; ϵ)U(ω; ϵ)† yields Γ(−ω; ϵ) =
e−βωΓ(ω; ϵ)T = U(ω; ϵ)(e−βωD(ω; ϵ))U(ω; ϵ) † . Substituting γαβ(ω; ϵ) = ∑ j γj(ω; ϵ)UαjUβj
into Definition 2.1 immediately gives (16) (and the same adjoint-pair formula for L♯ D
using γαβ = γβα). Since Sβ(−ω) = Sβ(ω)†, L−ω,j(ϵ) = Lω,j(ϵ)† (and at ω = 0, U(0; ϵ)
is real so L0,j(ϵ)† = L0,j(ϵ)). By Cauchy–Schwarz and ∑ β|Uβj|2 = 1, ∥Lω,j(ϵ)∥op ≤∑
β|Uβj|∥Sβ(ω)∥op ≤Mω, independent of ϵ.
(ii) Write s := σ1/2 and fix a single pair (L,L†) with L = Lω,j(ϵ) ∈Bω (ω ≥ 0) and
q := e−βω/2 ∈ (0, 1], so sL = q−1Ls, Ls = qsL, sL† = qL†s, L†s = q−1sL†, and [L†L,s] =
[LL†,s] = 0. Expanding ∥[L,O]∥2 2,σ = Tr(s(O†L†−L†O†)s(LO−OL)), commuting s past L
and L†, and using trace cyclicity gives
q∥[L,O]∥2 2,σ = Tr(sO†sL†LO) + q2 Tr(sO†sOLL†) − Tr(sO†sL†OL) −q2 Tr(sO†sLOL†).
Replacing (L,q) by (L†,q−1) and multiplying by q2 gives
q∥[L†,O]∥2 2,σ = q2 Tr(sO†sLL†O) + Tr(sO†sOL†L) −q2 Tr(sO†sLOL†) − Tr(sO†sL†OL).
Adding the two identities, dividing by 2, and multiplying by γj(ω; ϵ) (using γj(ω; ϵ)q =√
γj(ω; ϵ)γj(−ω; ϵ) and γj(ω; ϵ)q2 = γj(−ω; ϵ)) yields for each ω > 0 pair
−
⟨
O,
(
γj(ω; ϵ)D♯ L + γj(−ω; ϵ)D♯ L† ) (O) ⟩ σ = 1 2 √ γj(ω; ϵ)γj(−ω; ϵ) ( ∥[L,O]∥2 2,σ + ∥[L†,O]∥2 2,σ ) .
7

--- Page 8 ---
For ω = 0, q = 1 and L = L†, so half of the above gives −⟨O,γj(0; ϵ)D♯ L(O)⟩σ = 1
2 γj(0; ϵ)∥[L,O]∥2 2,σ. Summing over all ω ∈ B(H) and j = 1,...,m establishes (17) (cor-
roborated on an explicit non-diagonalized 3 × 3 complex multi-channel witness yielding
E(±ω) σ (O) = 118647/320 in zero-float SymPy).
Theorem 4.2 (Sharpened Global Nonlinear BRIDGE-P: Exact Factor-of-2 Improvement).
Let ∆ = ∆H, let Fϵ satisfy REG+ (C∆H(ρ) ≥ cmin > 0 and ρ ⪰ pminI, 0 < pmin ≤ 1/d),
and assume CORR (Assumption 3.1) with Gtr := ∑m α=1 ∥gαα∥L1. Then for any multi-channel
Davies generator as in Definition 2.1 and every ρ∈Fϵ,
r(ρ) ≤Cglob,mc RIP f(ϵ), Cglob,mc RIP := 2Gtr
(∑
ω∈B(H) M 2 ω ) log(1/pmin)
cmin
. (18)
In the eigen-channel parameterization LD(ρ) = ∑NB j=1 γj(ϵ)DLj(ρ) with 0 ≤γj(ϵ) ≤ ¯gf(ϵ) and
∥Lj∥op ≤M (uniformly in ϵ), this specializes to
r(ρ) ≤Cglob RIP f(ϵ), Cglob RIP := 2NB¯gM 2 log(1/pmin) cmin , (19)
and hence κ↑(ϵ) ≤Cglob RIP f(ϵ), improving Version 1 Proposition 4.5’s constant by an exact factor
of 2 (from 4NB¯gM 2 log(1/pmin)/cmin).
Proof. By Theorem 2.4 and Hölder’s inequality for Schatten norms, ˙C∆H,loss(ρ) =
− Tr(LD(ρ)(log ρ − log ∆H[ρ])) ≤ ∥LD(ρ)∥1∥ log ρ − log ∆H[ρ]∥∞. Since pminI ⪯ ρ ⪯ I
and ∆H is unital CPTP, pminI ⪯ ∆H[ρ] ⪯ I as well; hence by operator monotonicity of
log, both log ρ and log ∆H[ρ] lie in the operator interval [− log(1/pmin)I, 0]. For any two
Hermitian matrices A,B with −LI ⪯ A,B ⪯ 0, subtracting yields −LI ⪯ A−B ⪯ LI
(verified in Lean 4.36.0: RatQ.interval_diff_bound), so ∥ log ρ− log ∆H[ρ]∥∞ ≤ log(1/pmin)
(eliminating Version 1’s redundant triangle-inequality factor of 2). For each channel,
∥DL(ρ)∥1 ≤∥LρL†∥1 + 1 2 ∥L†Lρ∥1 + 1 2 ∥ρL†L∥1 ≤ 2∥L∥2 op∥ρ∥1 = 2∥L∥2 op. In the general multi-
channel case, Proposition 4.1(i) and Theorem 3.2(i) give ∥LD(ρ)∥1 ≤ 2 ∑ ωM 2 ω ∑ j γj(ω; ϵ) =
2 ∑ ωM 2 ω Tr Γ(ω; ϵ) ≤ 2Gtr(∑ ωM 2 ω)f(ϵ), yielding (18); in the eigen-channel case ∥LD(ρ)∥1 ≤
2NB¯gM 2f(ϵ), yielding (19) (Lean 4.36.0: bridge_global_factor_two_improvement).
Theorem 4.3 (Boltzmann–Commutator Cancellation and Temperature-Uniform Linearized
RIP-U). Let L = −i[H + HLS,·] + LD be any finite-dimensional KMS-detailed-balance Davies
generator as in Definition 2.1 obeying CORR (Assumption 3.1), with stationary Gibbs state
σ∝e−βH, rotated eigen-jumps Lω,j(ϵ) and eigen-rates γj(ω; ϵ) from Proposition 4.1, Mω as
in (14), and Gtr := ∑m α=1 ∥gαα∥L1. Then:
(i) (λmin-free Bohr commutator bound) For every L ∈Bω (in particular L = Lω,j(ϵ) or
Sα(ω)) and every O∈Md(C),
∥[L,O]∥2 2,σ ≤ 4 cosh2
(βω
4
)
∥L∥2 op ∥O∥2 2,σ. (20)
(ii) (Exact Boltzmann–commutator cancellation) Writing qω := e−β|ω|/4 ∈ (0, 1], we have√
γj(ω; ϵ)γj(−ω; ϵ) = q2 ωγj(|ω|; ϵ) and the exact algebraic cancellation
1
2
√
γj(ω; ϵ)γj(−ω; ϵ) · 4 cosh2
(βω
4
)
= 1 2 ( 1 + e−β|ω|/2)2γj(|ω|; ϵ) ≤ 2 γj(|ω|; ϵ), (21)
where the prefactor 1 2 (1 + e−β|ω|/2)2 ∈ ( 1 2 , 2] attains its strict global maximum 2 uniquely
at ω = 0 (for β > 0) and decays strictly toward 1 2 as β|ω|→∞.
8

--- Page 9 ---
(iii) (Temperature-uniform, cmin-free, λmin-free linearized RIP-U) Consequently, the KMS
Dirichlet spectral norm of the self-adjoint positive-semidefinite operator −L♯ D obeys the
general multi-channel bound
λmax(−L♯ D) := sup O̸=0 Eσ(O) ∥O∥2 2,σ ≤ 1 2 ∑ ω∈B(H) ( 1 + e−β|ω|/2)2Gtr M 2 ωf(ϵ)
≤ 2 Gtr

 ∑
ω∈B(H)
M 2 ω

f(ϵ), (22)
and in the diagonalized-channel case (Γαβ = δαβγα) the tighter channelwise bound
λmax(−L♯ D) ≤ 1 2 ∑ α,ω ( 1 + e−β|ω|/2)2∥gαα∥L1∥Sα(ω)∥2 op f(ϵ)
≤ 2
(∑
α,ω
∥gαα∥L1∥Sα(ω)∥2 op
)
f(ϵ). (23)
In particular, for every Hermitian single-Bohr-sector perturbation X ∈Bν ⊕B−ν (ν > 0,
X ̸= 0, O := σ−1/2Xσ−1/2), where the BKM-to-KMS factor ϕ(βν) = (βν/2)/ sinh(βν/2)
cancels identically [5], the linearized coherence-loss ratio rlin(X) := limη→0 r(σ + ηX)
satisfies
rlin(X) = 2Eσ(O) ∥O∥2 2,σ ≤ 4 Gtr

 ∑
ω∈B(H)
M 2 ω

f(ϵ) (24)
(with Gtr
∑
ωM 2 ω replaced by ∑ α,ω∥gαα∥L1∥Sα(ω)∥2 op when Γ is diagonal).
Proof. (i) Set Y := σ1/4Oσ1/4, so ∥O∥2,σ = ∥Y∥HS. Because L ∈Bω satisfies HL = L(H −
ω), we have σ1/4L = e+βω/4Lσ1/4 and Lσ1/4 = e−βω/4σ1/4L. Therefore σ1/4(LO)σ1/4 =
e+βω/4LY and σ1/4(OL)σ1/4 = e−βω/4YL. By the Hilbert–Schmidt triangle inequality and
∥AY∥HS,∥YA∥HS ≤∥A∥op∥Y∥HS,
∥[L,O]∥2,σ ≤
(
eβω/4 + e−βω/4) ∥L∥op∥Y∥HS = 2 cosh (βω 4 ) ∥L∥op∥O∥2,σ.
(ii) By Proposition 4.1(i), γj(−ω; ϵ) = e−βωγj(ω; ϵ), so for both ω ≥ 0 and ω < 0 we have√
γj(ω; ϵ)γj(−ω; ϵ) = e−β|ω|/2γj(|ω|; ϵ) = q2 ωγj(|ω|; ϵ). Multiplying by 4 cosh2(βω/4) = (qω +
q−1 ω )2 gives the exact cancellation (qω + q−1 ω )2q2 ω = (1 + q2 ω)2 ≤ 4, with strict inequality < 4
for every 0 < qω < 1 (verified in Lean 4.36.0: RatQ.boltzmann_commutator_cancellation, RatQ.
boltzmann_prefactor_le_four, RatQ.boltzmann_prefactor_strict_lt_four). (iii) Substituting (20)
and (21) into (17) and applying ∥Lω,j(ϵ)∥op ≤Mω together with ∑m j=1 γj(|ω|; ϵ) = Tr Γ(|ω|; ϵ) ≤
Gtrf(ϵ) (Theorem 3.2(i)) yields (22) (and for diagonal Γ, γα(|ω|; ϵ) ≤∥gαα∥L1f(ϵ) gives (23);
Lean 4.36.0: linearized_ripu_temperature_uniform_bound). Multiplying by 2 gives (24).
Remark 4.4 (No Blow-Up and Maximum at ω = 0). Unlike (19), the bound (22)–(24) has
no c−1 min, no log(1/pmin), no λmin(σ)−1, and no exponential β-growth: the exponential growth
of cosh2(βω/4) cancels identically against the KMS Boltzmann factor e−β|ω|/2, leaving the
bounded curve 1 2 (1 + e−β|ω|/2)2 plotted in Figure 1(b). Notably, ω = 0 is not only the locus
of the lower-floor obstruction (Section 5)—it also attains the largest possible upper-envelope
prefactor.
Theorem 4.5 (Exact Directionality Separation in a REG+ Qutrit Family). Let d = 3 with non-
degenerate H = diag(E0,E1,E2) and pure ω = 0 Davies generator L(0)(ρ) = γ0f(ϵ) DS(0)(ρ)
9

--- Page 10 ---
where γ0 > 0, f(ϵ) > 0, and S(0) = diag(0,η, 1) with η ∈ [0, 1]. Consider the two full-rank
states
ρ01 :=

 2/5 1/5 0 1/5 2/5 0
0 0 1/5

, ρ02 :=

 2/5 0 1/5 0 1/5 0
1/5 0 2/5

. (25)
Then:
(i) ρ01 and ρ02 share the exact same spectrum {3/5, 1/5, 1/5}, the same spectral floor pmin =
1/5, and the same positive coherence C∆H(ρ01) = C∆H(ρ02) = 3 5 log 3 − 4 5 log 2 > 0; thus
both belong to the exact same REG+ family Fϵ.
(ii) Their exact nonlinear instantaneous loss rates are ˙C∆H,loss(ρ01) = 1 10 γ0f(ϵ)η2 log 3 and ˙C∆H,loss(ρ02) = 1 10 γ0f(ϵ) log 3, giving the exact envelope separation
κ↓(ϵ)
κ↑(ϵ) ≤ r(ρ01) r(ρ02) = η2. (26)
(iii) At η = 1/32, κ↓(ϵ)/κ↑(ϵ) ≤ 1/1024 < 10−3; at η = 0, r(ρ01) = 0 < r(ρ02), yielding an
exact dark-coherence subspace witness with κ↓(ϵ) = 0 <κ↑(ϵ) inside REG+.
Proof. Both matrices are block-permuted copies of
(
2/5 1/5
1/5 2/5
)
⊕ (1/5), whose eigenvalues
are 3/5, 1/5, 1/5 and whose energy pinching is diag(2/5, 2/5, 1/5) (resp. diag(2/5, 1/5, 2/5)),
giving C∆H = 3 5 log 3 5 + 1 5 log 1 5 − 4 5 log 2 5 = 3 5 log 3 − 4 5 log 2. Applying DS(0) annihilates
diagonals and multiplies entry (0, 1) by − 1 2 η2 and entry (0, 2) by − 1 2 . In the eigenbasis
of the 2 × 2 block, log ρ = 1 2 log 3 25 I + 1 2 log 3 σx, so Theorem 2.4 yields ˙C∆H,loss(ρ01) = 1
10 γ0f(ϵ)η2 log 3 and ˙C∆H,loss(ρ02) = 1 10 γ0f(ϵ) log 3. Dividing cancels C∆H and 1 10 γ0f(ϵ) log 3
identically (verified in zero-float SymPy and Lean 4.36.0: qutrit_directionality_exact_ratio,
qutrit_directionality_eta_1_32_lt_1e3, qutrit_dark_subspace_kappa_down_zero).
5 Multi-Channel ω = 0 Obstruction, Non-Hermitian Refutation,
and Exact sech(βω/2) Law
We now present the complete algebraic and structural theory of the ω = 0 sector and its exact
separation from ω̸= 0 sectors.
Lemma 5.1 (Zero-Frequency Commutation). For every Hermitian coupling Sα = S† α, its
zero-frequency Bohr component Sα(0) = ∑ E∈spec(H) ΠESαΠE is automatically Hermitian
(Sα(0)† = Sα(0)) and satisfies [Sα(0),H] = 0, [Sα(0),σ] = 0, and [Sα(0),σ1/2] = 0 (even for
degenerate H).
Proof. Sα(0)† = ∑ E ΠES† αΠE = Sα(0), and since ΠE are orthogonal spectral projectors of
H, Sα(0) commutes with every function of H, including σ = Z−1e−βH and σ1/2 (Lean 4.36.0:
omega0_commutes_with_s).
Theorem 5.2 (KMS Reality-Symmetry and Multi-Channel ω = 0 Dirichlet Identity). Let
Γ(ω) = (γαβ(ω))m α,β=1 satisfy positivity Γ(ω) = Γ(ω)†⪰ 0 and KMS detailed balance (3), and
let Sα = S† α. Then:
(i) Setting ω = 0 in (3) gives Γ(0)T = Γ(0); combined with Γ(0)† = Γ(0), this forces Γ(0) to
be real symmetric positive semidefinite (Im γαβ(0) = 0 and γαβ(0) = γβα(0)).
10

--- Page 11 ---
(ii) Writing any real spectral factorization Γ(0) = ∑m r=1 µrv(r)(v(r))T (µr ≥ 0, v(r) ∈
Rm) and defining the Hermitian eigen-jump operators Kr := ∑m α=1 v(r) α Sα(0) (K† r =
Kr, [Kr,σ1/2] = 0), the multi-channel ω = 0 dissipative Dirichlet form E(0) σ (O) :=
−⟨O, (L(0) D )♯(O)⟩σ = Re(−⟨O, (L(0))♯(O)⟩σ) satisfies the exact identity for every complex
observable O∈Md(C) (Hermitian or non-Hermitian):
E(0) σ (O) = 1 2 m∑ α,β=1 γαβ(0) ⟨ [Sα(0),O], [Sβ(0),O] ⟩ σ = 1 2 m∑ r=1 µr∥[Kr,O]∥2 2,σ ≥ 0. (27)
In the single-channel case (m = 1), this specializes to E(0) σ (O) = γ(0) 2 ∥[S(0),O]∥2 2,σ.
Proof. (i) For all α,β, γβα(0) = γαβ(0) (Hermiticity) and γβα(0) = γαβ(0) (KMS at ω = 0),
whence γαβ(0) = γαβ(0) and Im γαβ(0) = 0 (Lean 4.36.0: kms_omega0_matrix_real_symmetric).
(ii) Because each v(r) ∈ Rm and Sα(0)† = Sα(0), every Kr is Hermitian and commutes
with σ1/2. For any single Hermitian K with [K,σ1/2] = 0 and any O ∈ Md(C), expanding
∥[K,O]∥2 2,σ = Tr(σ1/2(O†K−KO†)σ1/2(KO−OK)), commuting K past σ1/2, and applying
cyclicity of trace yields
∥[K,O]∥2 2,σ = Tr(σ1/2O†σ1/2K2O) + Tr(σ1/2O†σ1/2OK2) − 2 Tr(σ1/2O†σ1/2KOK)
= −2⟨O,D♯ K(O)⟩σ.
Multiplying by µr 2 and summing over r = 1,...,m yields (27) (verified over Md(Q[i]) in
Lean 4.36.0: omega0_single_channel_dirichlet_identity, omega0_multichannel_dirichlet_identity).
Example 5.3 (Explicit d = 3 Multi-Channel Complex Witness). To make our exact verification
check directly auditable from the manuscript, take d = 3, σ1/2 = diag( 3 5 , 2 5 , 1 5 ), S1(0) =
diag(1,−1, 2), S2(0) = diag(0, 2,−1), real symmetric PSD rate matrix Γ(0) =
( 5 −4
−4 14
)
=
2
(1
1
)(1
1
)T
+ 3
( 1
−2
)( 1
−2
)T
(so K1 = S1(0) + S2(0) = diag(1, 1, 1) and K2 = S1(0) − 2S2(0) =
diag(1,−5, 4)), and the non-Hermitian complex observable
O =

 1 + i 2 − 3i i −1 + 2i 3 4 + i
2 −i 1 − 2i

.
Direct evaluation of all three forms in (27) gives the exact rational identity E(0) σ (O) = 20817 50
(and for the non-diagonalized complex ω > 0 check of Proposition 4.1 with U = 1 5 ( 3 4i 4i 3 ) ,
γ1 = 7 2 , γ2 = 3 4 , q = 1 2 , σ1/2 = diag(1, 1 2 , 1 4 ), and the same O, both sides equal 118647 320 ).
Theorem 5.4 (Refutation of Version 1 Appendix A’s Non-Hermitian Claim and Complex
Non-KMS Counterexample). Both Hermiticity of the ω = 0 jump operator (or KMS pairing)
and reality-symmetry of Γ(0) are strictly necessary:
(i) (Refutation of Version 1 Appendix A) Take d = 2 with degenerate H = 0, σ = 1 2 I,
non-Hermitian A := |0⟩⟨1| (which satisfies [A,H] = [A,σ1/2] = 0), and O := |0⟩⟨0|. Then
E(0) σ,A(O) = 0 ̸= 1 4 = 1 2∥[A,O]∥2 2,σ, DA(σ) = 1 2σz ̸= 0. (28)
Thus Version 1 Appendix A’s assertion that replacing S(0)2 by S(0)†S(0) yields the same
commutator identity for general non-Hermitian S(0) is false.
11

--- Page 12 ---
(ii) (Complex non-KMS Γ(0) counterexample) Taking H = 0, σ = 1 2 I, Hermitian S1(0) = σx,
S2(0) = σy, and the complex Hermitian PSD matrix Γ(0) =
(
1 i
−i 1
)
⪰ 0 (which
violates KMS symmetry Γ(0)T = Γ(0)) produces the single non-Hermitian eigen-jump
K = σx + iσy = 2|0⟩⟨1|, for which DK(σ) = 2σz ̸= 0, breaking Gibbs stationarity.
Proof. Direct 2×2 matrix calculation: A†A = |1⟩⟨1| annihilates O = |0⟩⟨0|, and A†OA = |1⟩⟨1|
is orthogonal to O, so E(0) σ,A(O) = 0, whereas [A,O] = −|0⟩⟨1| has 1 2 ∥[A,O]∥2 2,σ = 1 2 · 1 2 = 1 4 ;
moreover DA( 1 2 I) = 1 2 (AA†−A†A) = 1 2 σz, and K = 2A gives DK( 1 2 I) = 2σz (Lean 4.36.0:
omega0_nonhermitian_refutes_v1_appendixA, omega0_complex_nonkms_gamma_breaks_stationarity).
Theorem 5.5 (KMS-Paired Recovery for Non-Hermitian ω = 0 Operators). For any (possibly
non-Hermitian) A∈Md(C) with [A,σ1/2] = [A†,σ1/2] = 0 and any γ ≥ 0, pairing A with A† at
equal rate γ restores Gibbs stationarity DA(σ) + DA†(σ) = 0 and obeys the exact symmetrized
commutator identity for every O∈Md(C):
E(0) σ,A(O) + E(0) σ,A†(O) = γ 2 ( ∥[A,O]∥2 2,σ + ∥[A†,O]∥2 2,σ ) . (29)
Proof. Since A and A† commute with σ, DA(σ) = (AA†−A†A)σ and DA†(σ) = (A†A−AA†)σ,
whose sum vanishes identically. Expanding ∥[A,O]∥2 2,σ and ∥[A†,O]∥2 2,σ, the mismatched cross-
terms Tr(σ1/2O†σ1/2AOA†) and Tr(σ1/2O†σ1/2A†OA) swap roles between the two norms, so
their sum matches −2⟨O, (D♯ A + D♯ A†)(O)⟩σ identically (verified over Md(Q[i]) in Lean 4.36.0:
omega0_paired_kms_nonhermitian_identity).
Theorem 5.6 (Exact sech(βω/2) Failure Law at ω̸= 0). Fix any Bohr pair ±ω (ω > 0) with
Hermitian coupling (S(−ω) = S(ω)†) and KMS rates γ(ω) > 0, γ(−ω) = e−βωγ(ω). For every
Hermitian observable O = O†∈Md(C) with [S(ω),O] ̸= 0:
(i) (Adjoint symmetry) ∥[S(−ω),O]∥2 2,σ = ∥[S(ω),O]∥2 2,σ.
(ii) (Exact universal deviation ratio) Comparing the exact pair Dirichlet form E(±ω) σ (O) =
1
2
√
γ(ω)γ(−ω)(∥[S(ω),O]∥2 2,σ + ∥[S(−ω),O]∥2 2,σ) against the naive plain-commutator
sum E(±ω) naive(O) := γ(ω) 2 ∥[S(ω),O]∥2 2,σ + γ(−ω) 2 ∥[S(−ω),O]∥2 2,σ gives the exact observable-
independent ratio
E(±ω) σ (O)
E(±ω) naive(O) = 2e−βω/2 1 + e−βω = sech (βω 2 ) ≤ 1, (30)
with equality if and only if βω = 0 (the ω = 0 sector or infinite temperature β = 0).
Proof. (i) For O = O†, [S(ω)†,O] = −[S(ω),O]†, and ∥A†∥2 2,σ = Tr(σ1/2Aσ1/2A†) =
Tr(σ1/2A†σ1/2A) = ∥A∥2 2,σ (Lean 4.36.0: kmsNormSq_dag, kmsNormSq_comm_dag_of_herm). (ii)
Writing r := e−βω/2 ∈ (0, 1] and c := ∥[S(ω),O]∥2 2,σ > 0, we get E(±ω) σ (O) = rγ(ω)c and
E(±ω) naive(O) = 1+r2 2 γ(ω)c, so their ratio is 2r 1+r2 = sech(βω/2), with 1 + r2 − 2r = (1 −r)2 ≥ 0
vanishing iff r = 1 (Lean 4.36.0: RatQ.sech_ratio_eq_one_iff, bohr_pair_exact_sech_law,
bohr_pair_sech_rational_witnesses).
At exact rational r = e−βω/2 ∈{1/2, 1/3, 1/4, 1/5}, Theorem 5.6 gives E(±ω) σ /E(±ω) naive ∈
{4/5, 3/5, 8/17, 5/13} (fractional reductions 1 −E(±ω) σ /E(±ω) naive = 1 − sech(βω/2) of 20%,
40%, 52.94%, and 61.54%; equivalently, relative overestimations (E(±ω) naive −E(±ω) σ )/E(±ω) σ =
cosh(βω/2) − 1 of 25%, 66.67%, 112.50%, and 160%), analytically explaining Version 1
Remark 5.10’s numerical findings (Figure 1(a)).
12

--- Page 13 ---
0.0 0.5 1.0 1.5 2.0 2.5 3.0 3.5 4.0
Dimensionless Bohr frequency βω
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1.0
(±ω) σ (O) / (±ω) naive(O)
r = 1 (1)
r = 1/2 (4/5)
r = 1/3 (3/5)
r = 1/4 (8/17)
r = 1/5 (5/13)
(a) Exact ω ≠ 0 Deviation Law (Theorem 5.6)
sech(βω/2) (exact)
Naive plain-commutator ratio = 1
Exact rational witnesses
0.0 0.5 1.0 1.5 2.0 2.5 3.0 3.5 4.0
Dimensionless Bohr frequency β|ω|
0.50
0.75
1.00
1.25
1.50
1.75
2.00
Prefactor 1 2(1 + e−β|ω|/2)2
q = 1 (2)
q = 1/2 (25/32)
(b) Boltzmann-Commutator Prefactor (Theorem 4.3)
1
2(1 + e−β|ω|/2)2
Temperature-uniform ceiling = 2 (ω = 0)
Low-temperature asymptote = 1/2
Figure 1: (a) Exact observable-independent ratio E(±ω) σ (O)/E(±ω) naive(O) = sech(βω/2) (The-
orem 5.6) with rational witnesses r = e−βω/2 ∈ {1, 1/2, 1/3, 1/4, 1/5} mapping to
{1, 4/5, 3/5, 8/17, 5/13}, showing why the plain-commutator identity holds uniquely at βω = 0
andexplainingVersion1’s20%–57%numericaldeviations. (b)Temperature-uniformBoltzmann–
commutator prefactor 1 2 (1 + e−β|ω|/2)2 (Theorem 4.3), attaining its strict global maximum 2 at
ω = 0.
6 Spectral Diagonalization, Witness Floors, and Nonlinear
Two-Level Bounds
Theorem 6.1 (Commutant Kernel, Spectral Diagonalization, and Level-Separation Dichotomy).
Let E(0) σ (O) = 1 2 ∑m r=1 µr∥[Kr,O]∥2 2,σ (µr ≥ 0, K† r = Kr, [Kr,σ1/2] = 0) be a multi-channel
ω = 0 Dirichlet form with faithful Gibbs state σ≻ 0.
(i) (Exact commutant kernel) E(0) σ (O) = 0 ⇐⇒ [Kr,O] = 0 for every r with µr > 0, i.e.,
ker E(0) σ = {Kr : µr > 0}′.
(ii) (Non-degenerate diagonalization) When H has simple spectrum, so that Sα(0) =
diag(sα(1),...,sα(d)) and Kr = diag(vr(1),...,vr(d)), E(0) σ diagonalizes in the
matrix-unit basis |j⟩⟨k|:
E(0) σ (O) =
d∑
j,k=1
Γ(0) jk σ1/2 j σ1/2 k |Ojk|2,
Γ(0) jk := 1 2 m∑ α,β=1 γαβ(0) ( sα(j) −sα(k) )( sβ(j) −sβ(k) ) ≥ 0. (31)
(iii) (Level-separation dichotomy) Over all purely energy-coherent observables (∆H[O] = 0,
O̸= 0),
inf
∆H[O]=0
O̸=0
E(0) σ (O)
∥O∥2 2,σ = ∆(0) min := min j̸=k Γ(0) jk , (32)
which is strictly positive if and only if ∆sjk := s(j) −s(k) /∈ ker Γ(0) for every j ̸= k.
Proof. (i) Because σ ≻ 0, ∥A∥2 2,σ = 0 ⇐⇒ A = 0 (kmsNormSq_eq_zero_iff), so a nonnegative
sum ∑ rµr∥[Kr,O]∥2 2,σ vanishes iff [Kr,O] = 0 whenever µr > 0 (omega0_kernel_iff_commutant).
(ii) For diagonal Kr = diag(vr), [Kr,O]jk = (vr(j) −vr(k))Ojk; substituting into (27) and
expanding ∥A∥2 2,σ = ∑ j,kσ1/2 j σ1/2 k |Ajk|2 yields (31) (omega0_diagonal_spectral_formula). (iii)
13

--- Page 14 ---
Since ∆H[O] = 0 sets Ojj = 0, the Rayleigh quotient is a weighted average of Γ(0) jk over j ̸= k,
whose exact minimum is ∆(0) min (omega0_uniform_floor_and_witness_C1), attained at any matrix
unit |j∗⟩⟨k∗| achieving the minimum.
Corollary 6.2 (Witness Floor C1 and Linearized Coherence-Loss Floor). If γ(0) > 0 and an ob-
servable family Oϵ ̸= 0 satisfies ∥[S(0),Oϵ]∥2 2,σ ≥c∥Oϵ∥2 2,σ (c> 0), then E(0) σ (Oϵ) ≥ γ(0) 2 c∥Oϵ∥2 2,σ
(Lean 4.36.0: omega0_ uniform_ floor_ and_ witness_ C1 ). Moreover, for any Hermitian single-Bohr-
sector witness Xϵ = σ1/2Oϵσ1/2 ∈Bν ⊕B−ν (ν > 0), the KMS–BKM cancellation of [5] yields
the linearized coherence-loss floor rlin(Xϵ) = 2Eσ(Oϵ)/∥Oϵ∥2 2,σ ≥ 2E(0) σ (Oϵ)/∥Oϵ∥2 2,σ ≥γ(0) c.
We now bridge the gap left open in Version 1 Remark 5.8 by proving a true nonlinear
state-level lower floor on all full-rank coherent qubit states and full-rank 2 × 2 block-direct-sum
states, with zero regularization parameters pmin or cmin.
Theorem 6.3 (Exact Nonlinear Two-Level and Block-Direct-Sum ω = 0 RIP-L Floor). Let
L = L(0) + L(̸=0) be any finite-dimensional Davies generator.
(i) (Unconditional nonlinear qubit floor) Let d = 2 with non-degenerate H = diag(E1,E2)
(E1 ̸= E2) and multi-channel ω = 0 dephasing rate Γ0 := Γ(0) 12 = 1 2 ∥∆s12∥2 Γ(0) > 0.
For every full-rank coherent qubit state ρ =
(
p c
¯c 1 −p
)
(0 <|c|2 < p(1 −p)), writing
a := |p− 1 2 | and r0 := √ a2 + |c|2 ∈ (a, 1 2 ),
C∆H(ρ) = g(r2 0) −g(a2), ˙C(0) ∆H,loss(ρ) = 2Γ0 g′(r2 0) (r2 0 −a2), (33)
where g(u) := 1+2√u 2 log(1 + 2√u) + 1−2√u 2 log(1 − 2√u) is strictly convex on [0, 1/4).
Consequently,
r(ρ) =
˙C∆H,loss(ρ)
C∆H(ρ) ≥r(0)(ρ) > 2Γ0 = ∥∆s12∥2 Γ(0) ∀ρ∈D+(C2), C∆H(ρ) > 0, (34)
and the lower bound is sharp: infρ∈D+(C2),C∆H (ρ)>0 r(0)(ρ) = 2Γ0 as |c|→ 0.
(ii) (Full-rank 2 × 2 block-direct-sum states in arbitrary dimension d) For any non-degenerate
d-level Davies system and any full-rank state ρ = ⨁K b=1 qbρb ⊕ρdiag composed of 2 × 2
blocks ρb ∈D+(C2) on disjoint energy pairs {jb,kb} (weights qb > 0) plus optional full-
rank diagonal spectators ρdiag satisfying C∆H(ρ) > 0 (so the coherent-block index set
{b : cb ̸= 0} is nonempty) and Γ(0) jbkb > 0 on every coherent block b with cb ̸= 0,
r(ρ) ≥r(0)(ρ) > min
b: cb̸=0
2Γ(0) jbkb = min b: cb̸=0 ∥∆sjbkb∥2 Γ(0). (35)
(If only Γ(0) jbkb ≥ 0 is assumed on coherent blocks, the weak inequality r(ρ) ≥ r(0)(ρ) ≥
minb: cb̸=0 2Γ(0) jbkb holds, with equality 0 = 0 when Γ(0) jbkb = 0 on every coherent block.)
Proof. (i) The eigenvalues of ρ are 1 2 ±r0 and those of ∆H[ρ] = diag(p, 1 −p) are 1 2 ±a,
so C∆H(ρ) = Tr(ρ log ρ) − Tr(∆H[ρ] log ∆H[ρ]) = g(r2 0) −g(a2) since log ∆H[ρ] is diagonal.
Under L(0) = −i[H + HLS,·] + L(0) D , the diagonal populations stay constant while the diagonal
Hamiltonian commutator −i[H+HLS,·] only rotates the phase of c(t) (contributing 0 to ˙C∆H,loss
by Theorem 2.4) and L(0) D damps the modulus as |c(t)| = |c|e−Γ0t; thus u(t) := a2 + |c|2e−2Γ0t
obeys ˙u(0) = −2Γ0|c|2 = −2Γ0(r2 0 −a2), giving (33). Setting x = 2√u ∈ (0, 1), direct
differentiation gives
g′(u) = 1 2√u log
(
1 + 2√u
1 − 2√u
)
= 2
∞∑
n=0
4n
2n + 1 un, g′′(u) = 2
∞∑
n=1
n 4n
2n + 1 un−1 > 0 (36)
14

--- Page 15 ---
0.0 0.2 0.4 0.6 0.8 1.0
Normalized coherence |c| / √ p(1 − p)
1.0
1.5
2.0
2.5
3.0
3.5Ratio r(0)(ρ) / (2Γ0)
(a) Nonlinear Two-Level ω = 0 Floor (Theorem 6.3)
p = 1/2 (a = 0)
p = 7/10 (a = 1/5)
p = 17/20 (a = 7/20)
Exact MLSI floor = 1 (r(0) > 2Γ0)
10−2 10−1 100
Coupling asymmetry parameter η
10−4
10−3
10−2
10−1
100
Upper bound on κ ↓ (ε) / κ ↑ (ε)
( 1 32, 1 1024)
At η = 0: exact dark subspace
κ ↓ (ε) = 0 < κ ↑ (ε)
(b) Qutrit REG +  Directionality (Theorem 4.5)
Exact ratio κ ↓ /κ ↑ ≤ η2
10−3 separation benchmark
Exact witness η = 1/32 ⇒ 1/1024
Figure 2: (a) Exact nonlinear two-level ω = 0 ratio r(0)(ρ)/(2Γ0) (Theorem 6.3) versus
normalized coherence |c|/
√
p(1 −p) for populations p∈{1/2, 7/10, 17/20}: strictly above the
universal MLSI floor 1 and diverging as |c|→
√
p(1 −p). (b) Exact qutrit REG+ directionality
separation κ↓(ϵ)/κ↑(ϵ) ≤η2 (Theorem 4.5), highlighting η = 1/32 ⇒ 1/1024 < 10−3 and the
exact dark-coherence witness at η = 0.
on (0, 1/4) (every monomial un+1 obeys un+1 1 −un+1 0 < (n+1)un 1 (u1−u0) for 0 ≤u0 <u1, n≥ 1;
verified in Lean 4.36.0: nonlinear_two_level_block_and_taylor_convexity and verified symbolically
in SymPy). By the mean value theorem, g(r2 0)−g(a2) = g′(ξ)(r2 0 −a2) <g′(r2 0)(r2 0 −a2) for some
ξ ∈ (a2,r2 0), yielding r(0)(ρ) > 2Γ0. Because L = L(0) + L(̸=0) is a sum of two ∆H-covariant
GKLS generators and ρ≻ 0, Theorem 2.4 gives ˙C∆H,loss(ρ) = ˙C(0) ∆H,loss(ρ) + ˙C(̸=0) ∆H,loss(ρ), where
˙C(̸=0) ∆H,loss(ρ) ≥ 0 unconditionally by Theorem 2.3(iii). This proves (34); sharpness follows since
g′(r2 0)(r2 0 −a2)/(g(r2 0) −g(a2)) → 1 as r2 0 → (a2)+. (ii) Both C∆H and ˙C(0) ∆H,loss decompose
additively across orthogonal blocks (ρdiag contributing 0 to both), while ˙C(̸=0) ∆H,loss(ρ) ≥ 0 by
Theorem 2.3(iii) on the full-rank state ρ. Summing the strict inequalities ˙C(0) ∆H,loss(ρb) >
2Γ(0) jbkbC∆H(ρb) across all coherent blocks yields the claim (weighted-sum step verified in
Lean 4.36.0: nonlinear_two_level_block_and_taylor_convexity).
Remark 6.4 (Scope Boundary for General d≥ 3 Nonlinear MLSI). Theorem 6.3 establishes
the exact nonlinear MLSI constant αMLSI = 2Γ0 for relative entropy of coherence on two-level
systems and 2 × 2 block-direct-sum states (see Figure 2(a)), complementing the general-
dimension quantum MLSI literature [11, 2, 10]. Extending the exact nonlinear bound r(0)(ρ) ≥
2∆(0) min to arbitrary non-block-direct-sum full-rank states in d ≥ 3 remains an explicit open
problem and is not claimed here.
7 Falsification Matrix, Formalization Boundary, and Repro-
ducibility
Table 1 upgrades Version 1’s falsification matrix so that every falsifier and witness is tied
directly to a proved theorem and machine-checked witness in this paper. Table 2 states the
exact 1-to-1 formalization boundary between the 38 standalone zero-Mathlib Lean 4.36.0
theorems and the 5 paper-level analytic theorems.
Machine-checked verification and reproduction. All artifacts are archived under
the MIT license at https://github.com/lluiseriksson/rip-u-omega-zero-davies-v2 (re-
15

--- Page 16 ---
Table 1: Complete falsification matrix for the dynamic hinge (every falsifier/witness is proved
and machine-checked in Version 2).
Item Status Proved Result / Proxy Concrete Falsifier / Witness
CORR [Assumed] Factorized |Gαβ(t; ϵ)| ≤
gαβ(t)f(ϵ)
Stretching memory G(t; ϵ) =
e−|t|/(1+ϵ): |G(0; ϵ)| = 1 yet
γ(0; ϵ) = 2(1 + ϵ) →∞ (Prop. 3.3).
Fourier env. [Proved] |γαβ(ω; ϵ)|≤∥gαβ∥L1 f(ϵ)
(Thm. 3.2)
Sharpness: G(t; ϵ) = f(ϵ)e−λ|t| sat-
urates at ω = 0; refute via non-
integrable g.
∆H-MONO [Proved] Unconditional for degen-
erate H (Thms. 2.3–2.4)
Refuted for ∆ ̸= ∆H: 1-qubit ∆X
gives ˙C∆X ,loss = − log(3/2) < 0
(Thm. 2.6).
BRIDGE-P
(global)
[Proved] Factor-2 sharpened Cglob RIP
on REG+ (Thm. 4.2) Sequence with pmin → 0 or cmin → 0 violates REG+; repaired near σ by
Thm. 4.3.
Linearized
RIP-U
[Proved] cmin-free, λmin-free, β-
uniformbound(Thm.4.3)
Refute CORR or KMS detailed bal-
ance (3); ω = 0 attains max prefac-
tor 2.
Directionality [Proved] κ↓/κ↑ ≤ η2 in REG+
(Thm. 4.5)
Qutrit witness η = 1/32 ⇒
1/1024 < 10−3; η = 0 ⇒ κ↓ = 0 <
κ↑.
ω = 0 identity [Proved] Multi-channel real PSD
Γ(0) (Thm. 5.2)
Refuted for unpaired non-Hermitian
A (0 ̸= 1/4, Thm. 5.4) and at ω̸= 0
(sech(βω/2) < 1, Thm. 5.6).
Nonlinear floor [Proved] (2×2
blocks); [Open]
(d≥ 3)
r(ρ) > 2Γ0 on full-rank
qubit / 2 × 2 blocks
(Thm. 6.3)
Fails if γ(0) = 0 or ∆sjk ∈ ker Γ(0)
(Thm. 6.1(iii), dark subspace at η =
0).
lease tag v1.0.1). Independent reproduction requires only Lean 4.36.0 (zero Mathlib) and
Python 3.12 with sympy and pytest:
cd lean && lean -DwarningAsError=true -o RIPUOmegaZero.olean RIPUOmegaZero.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
python src/ast_zero_float_audit.py && python src/exact_verify.py && pytest -W error -v
The axiom audit confirms that all 38 theorems depend strictly on standard Lean axioms
within [propext, Classical.choice, Quot.sound] withzero sorry, zerowarnings, andzero
native_decide. The AST zero-float audit confirms zero floating-point literals or evaluators
across src/ and tests/, and all 5 symbolic/rational suites pass (6/6 pytest -W error),
reproducing every exact quantity reported in Sections 2–6 (including the multi-channel complex
Dirichlet checks E(0) σ (O) = 20817/50 and E(±ω) σ (O) = 118647/320, the ∆X loss rates − log(3/2)
and −2/5, the sech rational benchmark table {1, 4/5, 3/5, 8/17, 5/13}, and g′′(1/16) = 64/3 −
16 log 3 > 0).
References
[1] Heinz-Peter Breuer and Francesco Petruccione. The Theory of Open Quantum Systems.
Oxford University Press, Oxford, 2002.
[2] Raffaella Carbone and Emanuela Sasso. Hypercontractivity for a quantum Ornstein–
Uhlenbeck semigroup. Probability Theory and Related Fields, 140:505–522, 2008.
[3] E. B. Davies. Markovian master equations. Communications in Mathematical Physics,
39:91–110, 1974.
16

--- Page 17 ---
[4] Lluis Eriksson. The Heisenberg cut as a resource boundary: Exact evanescent rate
inheritance, parity-resolved coherence maintenance, and causal-window diagnostics.
AIRR.SCIENCE Record ARR-2025-1Q29S482V08T1VV0, 2025.
[5] Lluis Eriksson. Finite-dimensional Davies interface lemmas: Exact weighted commuta-
tor Dirichlet forms, KMS–BKM coherence-rate bridge, and TFIM witness diagnostics.
AIRR.SCIENCE Record ARR-2026-79JR2RMHHP93RVAD, 2026.
[6] Lluis Eriksson. Finite-size scaling of Petz recovery length in the TFIM: Threshold-
dependent operational exponents from exact diagonalization. AIRR.SCIENCE Record
ARR-2026-0MHWPSFFX696C8KW, 2026.
[7] Lluis Eriksson. From static recoverability to maintenance power: A typed pipeline with
ω = 0 obstructions. AIRR.SCIENCE Record ARR-2026-34XCH3HCWK9ENB44, 2026.
[8] Lluis Eriksson. Operational influence proxies in a TFIM surrogate: Non-monotonicity
and a controlled ω = 0 witness floor mechanism. AIRR.SCIENCE Record ARR-2026-
483TABVBKH939V3Q, 2026.
[9] Lluis Eriksson. Operational signatures of criticality from Petz recovery: Collar-length
requirements in TFIM exact diagonalization. AIRR.SCIENCE Record ARR-2026-
2VT5B14BC88EG9TD, 2026.
[10] Li Gao and Cambyse Rouzé. Complete entropic inequalities for quantum Markov chains.
Archive for Rational Mechanics and Analysis, 245:183–238, 2022.
[11] Michael J. Kastoryano and Kristan Temme. Quantum logarithmic Sobolev inequalities
and rapid mixing. Journal of Mathematical Physics, 54(5):052202, 2013.
[12] Göran Lindblad. Completely positive maps and entropy inequalities. Communications in
Mathematical Physics, 40:147–151, 1975.
[13] Alexander Müller-Hermes and David Reeb. Monotonicity of the quantum relative entropy
under positive maps. Annales Henri Poincaré, 18:1777–1788, 2017.
[14] Herbert Spohn and Joel L. Lebowitz. Irreversible thermodynamics for quantum systems
weakly coupled to thermal reservoirs. Advances in Chemical Physics, 38:109–142, 1978.
17

--- Page 18 ---
Table 2: Exact 1-to-1 formalization boundary between standalone zero-Mathlib Lean 4.36.0
(lean/RIPUOmegaZero.lean, 38 audited theorems) and paper-level analytic proofs.
Section Lean 4.36.0 Audited Theorems
(38)
Paper-Level Analytic Theorems (5)
Core / KMS
(11)
RatQ.interval_diff_bound,
boltzmann_commutator_
cancellation,
boltzmann_prefactor_le_four,
boltzmann_prefactor_strict_lt_
four, sech_ratio_eq_one_iff,
mTrace_mul_comm,
kmsInner_eq_doubleSum,
kmsNormSq_nonneg,
kmsNormSq_eq_zero_iff,
kmsNormSq_dag,
kmsNormSq_comm_dag_of_herm
Standard finite-dimensional Schatten norm
inequalities and matrix square-root functional
calculus on Md(C).
Sec. 2 (6) energyPinch_idempotent,
energyPinch_self_adjoint,
davies_bohr_sector_invariant,
davies_commutes_energyPinch,
qubit_deltaX_noncommute_witness,
qubit_deltaX_coherence_creation_
witness
(A1) Data processing for S(ρ∥τ) under CPTP
Ts [12, 13] (Thm. 2.3(iii)); (A2) Integral
Fréchet derivative (7) of log (Thm. 2.4, exact
− log(3/2) checked in zero-float SymPy).
Sec. 3 (3) discrete_fourier_envelope_bound,
lorentzian_zero_freq_saturation,
stretching_memory_corr_falsifier
(A3) Continuous L1(R) Fourier integral
triangle inequality and∫∞
0 cos(ωt)e−λtdt = λ/(λ2 + ω2) (Thm. 3.2, checked in SymPy).
Sec. 4 (5) bridge_global_factor_two_
improvement, linearized_ripu_
temperature_uniform_bound, qutrit_
directionality_exact_ratio,
qutrit_directionality_eta_1_32_
lt_1e3, qutrit_dark_subspace_
kappa_down_zero
(A4) Unitary eigendecomposition of Γ(ω; ϵ)
(Prop. 4.1), Schatten Hölder/trace-norm
inequality ∥DL(ρ)∥1 ≤ 2∥L∥2 op and operator
monotonicity of log (Thm. 4.2); KMS–BKM
ϕ(βν) cancellation [5].
Sec. 5 (9) omega0_commutes_with_s,
omega0_single_channel_dirichlet_
identity,
kms_omega0_matrix_real_symmetric,
omega0_multichannel_dirichlet_
identity, omega0_nonhermitian_
refutes_v1_appendixA,
omega0_complex_nonkms_gamma_
breaks_stationarity, omega0_
paired_kms_nonhermitian_identity,
bohr_pair_exact_sech_law,
bohr_pair_sech_rational_witnesses
Real spectral factorization of real symmetric
PSD Γ(0) over Rm (Thm. 5.2(ii);
complex-matrix identity verified directly over
Md(Q[i]) for arbitrary real eigen-channels).
Sec. 6 (4) omega0_kernel_iff_commutant,
omega0_diagonal_spectral_formula,
omega0_uniform_floor_and_witness_
C1, nonlinear_two_level_block_and_
taylor_convexity
(A5) Convergence of the power series
g′(u) = 2 ∑ n≥0 4n 2n+1 un and mean value
theorem on (0, 1/4) (Thm. 6.3; term-by-term
monomial strict convexity proved in Lean,
symbolic g′′(u) and sample strict inequalities
checked in zero-float SymPy).
18
