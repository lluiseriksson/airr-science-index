# Operational Influence Proxies in the Transverse-Field Ising Chain: Exact Covariance Reduction, One-Octave Identifiability Limits, and Z2-Resolved Davies omega = 0 Witness Envelopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/](https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/ARR-2026-483TABVBKH939V3Q-v2.pdf](https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/ARR-2026-483TABVBKH939V3Q-v2.pdf)
- **AIRR Identifier:** `ARR-2026-483TABVBKH939V3Q` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, transverse-field Ising model, Majorana covariance, GKLS master equation, Davies dynamics, KMS Dirichlet form, small-sample model selection, AICc, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.78/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026483tabvbkh939v3q.v2](https://n2t.net/ark:/77985/a1arr2026483tabvbkh939v3q.v2)

## How to Cite

> Lluis Eriksson (2026). Operational Influence Proxies in the Transverse-Field Ising Chain: Exact Covariance Reduction, One-Octave Identifiability Limits, and Z2-Resolved Davies omega = 0 Witness Envelopes. AIRR.SCIENCE, ARR-2026-483TABVBKH939V3Q (v2). https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/

```bibtex
@article{arr_2026_483tabvbkh939v3q,
  author  = {Lluis Eriksson},
  title   = {{Operational Influence Proxies in the Transverse-Field Ising Chain: Exact Covariance Reduction, One-Octave Identifiability Limits, and Z2-Resolved Davies omega = 0 Witness Envelopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-483TABVBKH939V3Q (v2)},
  url     = {https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/},
}
```

## Abstract

We present a self-contained, formally verified revision (Version 2) of ARR-2026-483TABVBKH939V3Q, resolving every mathematical, reproducibility, and figure-consistency defect identified in Version 1 for operational spatial-influence detection in the open transverse-field Ising chain (TFIM). First, retiring Version 1's unpreserved TEBD/MCWF trajectory figures and duplicated plots, we prove an Exact Majorana Covariance Closure Theorem (Theorem 2.1) for the open TFIM H = -J sum X_i X_{i+1} - h sum Z_i: bulk local dephasing L_k = sqrt(gamma) Z_k at any site k closes strictly linearly on the 2N x 2N two-point Majorana covariance matrix M(t) despite generating non-Gaussian states, while boundary amplitude damping L_1 = sqrt(gamma) sigma_1^- closes via an exact inhomogeneous Lyapunov ODE; moreover, Z2 parity covariance reduces the one-site trace-distance proxy to D_tr(t; epsilon) = (1/2) |M_{2S-1,2S}^{noisy}(t) - M_{2S-1,2S}^{uni}(t)| identically. Cross-checked to < 5e-15 against full 2^4 x 2^4 GKLS evolution at N = 4, this yields deterministic, parameter-complete dynamics at N = 80 (bulk dephasing, k = 40) and N = 24 (boundary amplitude damping, k = 1) exhibiting ballistic fronts and open-boundary reflection upticks. Second, we establish an exact finite-sample identifiability theory for comparing M_exp(epsilon) = A e^{-a epsilon} against M_floor(epsilon) = D_0 + A e^{-a epsilon}: we prove the closed-form AICc penalty wall 2n(n-1)/((n-4)(n-3)) (equaling 20 at n = 5; Theorem 3.1), an exact fourth-power curvature-span scaling law Delta chi^2 ~ (7/32)(D_0/sigma)^2 p^2 (a_0 Delta)^4 on five uniform points alongside a minimax constant-vs-exponential error bound D_0 tanh(a_min Delta) (Theorem 3.2), and a universal monotone-model misspecification floor chi^2_min >= (y_j - y_i)^2/(sigma_i^2 + sigma_j^2) whenever y_j > y_i for epsilon_j > epsilon_i (Theorem 3.3). Third, we replace Version 1's undefined kappa(epsilon) and flawed maximum-to-Gronwall argument with a complete finite-dimensional Davies omega = 0 witness theory separating kappa_sup from kappa_inf, refuting the maximum-to-Gronwall and non-invariant-subspace claims via two exact rational counterexamples (Theorem 4.2), proving exact Z2 parity-block decoupling and exact S(0) = 0 vanishing for Z2-odd couplings S in {X_{j_0}, Y_{j_0}}, regenerating Version 1's declared N = 10 benchmark from scratch with a matching figure, and proving a Parity-Split Thermodynamic Dilution Theorem (Theorem 4.3) establishing alpha_max(j_0) = O(N^{-1}) across all J, h > 0 and every site j_0 (including |alpha_q(j_0)| < 2/N for h >= J and opposite-boundary edge-mode suppression O((h/J)^{N-1}) for h < J), giving R(Z_k; N, beta) <= 16 alpha_max(j_0)^2 = O(N^{-2}) for all beta >= 0 and R_opt^{(L)}(epsilon; N, 0) <= 4(4^L - 1) alpha_max(j_0). All 36 theorems are formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly within [propext, Quot.sound]) and cross-checked by an AST-audited zero-float Python/SymPy suite (5 suites, 7/7 pytest -W error).

## Full Text

--- Page 1 ---
Operational Influence Proxies in the
Transverse-Field Ising Chain:
Exact Covariance Reduction, One-Octave Identifiability Limits, and Z2-Resolved
Davies ω = 0 Witness Envelopes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026 (AIRR.SCIENCE Record ARR-2026-483TABVBKH939V3Q, Version 2)
Abstract
Wepresentaself-contained, formallyverifiedrevision(Version2)of ARR-2026-483TABVBKH939V3Q,
resolving every mathematical, reproducibility, and figure-consistency defect identified in
Version 1 for operational spatial-influence detection in the open transverse-field Ising chain
(TFIM). First, retiring Version 1’s unpreserved TEBD/MCWF trajectory figures and du-
plicated plots, we prove an Exact Majorana Covariance Closure Theorem (Theorem 2.1) for
the open TFIM H = −J∑N −1 i=1 XiXi+1 −h∑N i=1 Zi: bulk local dephasing Lk = √γZk at
anysitek closesstrictlylinearlyonthe 2N×2N two-pointMajoranacovariancematrixM(t)
despite generating non-Gaussian states, while boundary amplitude damping L1 = √γσ− 1
closes via an exact inhomogeneous Lyapunov ODE; moreover, Z2 parity covariance (P =∏
iZi) reduces the one-site trace-distance proxy to Dtr(t; ϵ) = 1 2 |Mnoisy 2S−1,2S(t)−Muni 2S−1,2S(t)|
identically. Cross-checked to < 5 × 10−15 against full 24 × 24 GKLS evolution at N = 4,
this yields deterministic, parameter-complete dynamics at N = 80 (bulk dephasing, k = 40)
and N = 24 (boundary amplitude damping, k = 1) exhibiting ballistic fronts and open-
boundary reflection upticks.
Second, weestablishanexactfinite-sampleidentifiabilitytheoryforcomparing Mexp(ϵ) =
Ae−aϵ against Mfloor(ϵ) = D0 + Ae−aϵ: we prove the closed-form AICc penalty wall
∆pen AICc(n) = 2n(n−1) (n−4)(n−3) (equaling 20 at n = 5; Theorem 3.1), an exact fourth-power
curvature-span scaling law ∆χ2 ≃ 7 32 (D0/σ)2p2(a0∆)4 on five uniform points alongside
a minimax constant-vs-exponential error bound D0 tanh(amin∆) (Theorem 3.2), and a uni-
versal monotone-model misspecification floor χ2 min ≥ (yj−yi)2/(σ2 i + σ2 j ) whenever yj >yi
for ϵj >ϵi (Theorem 3.3). Matched synthetic-injection simulations confirm that detectabil-
ity is governed by the dimensionless decay span a0∆ rather than octave ratio alone, and
demonstrate how an unflagged boundary-reflection uptick (N = 80, α = 1.1,τ = 3.0) yields
a spurious ∆BIC = −6.82 while χ2/dof = 17.67 and the pair bound 34.18 immediately ex-
pose monotone misspecification.
Third, we replace Version 1’s undefined κ(ϵ) and flawed maximum-to-Grönwall argu-
ment with a complete finite-dimensional Davies ω = 0 witness theory: we explicitly distin-
guish the maximal instantaneous rate κsup(ϵ) ≥ γ(0) 2 Ropt(ϵ) from the minimal rate κinf(ϵ) ≥
γ(0)
2 Rinf(ϵ), refute the maximum-to-Grönwall and non-invariant-subspace claims via two ex-
act rational counterexamples (Theorem 4.2), prove exact Z2 parity-block decoupling of the
Pauli-block eigenproblem and exact S(0) = 0 vanishing for Z2-odd couplings S ∈{Xj0 ,Yj0 }
(explaining Version 1’s ∼ 10−29 as floating-point roundoff), regenerate Version 1’s declared
N = 10 benchmark from scratch ([1.789, 5.721] × 10−3 for L = 1, [4.309, 6.821] × 10−3 for
L = 2) with a matching figure, and prove a Parity-Split Thermodynamic Dilution Theorem
(Theorem 4.3): for a single localized coupling S = Zj0 , exact open-chain Bogoliubov–de
Gennes standing-wave normalization and opposite-boundary edge-mode suppression yield
αmax(j0) = O(N −1) for all J,h > 0 and every site j0 (with the explicit uniform bound
|αq(j0)|< 2/N for h≥J), giving R(Zk; N,β) ≤ 16αmax(j0)2 = O(N −2) uniformly for all
1
AIRR.SCIENCE  ·  ARR-2026-483TABVBKH939V3Q v2  [Quantum Physics]  9 Dec 2026

--- Page 2 ---
β ≥ 0, whereas at β = 0 arbitrary Pauli blocks obey R(1) opt(ϵ; N, 0) ≤ 4∥Zj0 (0)∥2 2,I/d ≤
4αmax(j0) = O(N −1) and R(L) opt(ϵ; N, 0) ≤ 4(4L − 1)αmax(j0), corroborated by parity-
blocked ED (N ∈ {4, 6, 8, 10}) and BdG scaling up to N = 80. All 36 algebraic, ma-
trix, identifiability, counterexample, and dilution theorems are machine-checked in stan-
dalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 native_decide,
axioms strictly within [propext, Quot.sound]), cross-checked by an AST-audited zero-
float Python/SymPy suite (5 suites, 7/7 pytest -W error), and archived at https://
github.com/lluiseriksson/tfim-influence-proxies-v2 (release v1.0.2).
1 Introduction and Summary of Version 2 Revisions
Locality bounds in quantum lattice models constrain how rapidly and how strongly localized
perturbations or dissipative channels can alter reduced states at distant probe sites [1]. In
numerical studies of open spin chains, spatial influence is frequently probed through operational
reduced-state proxies—such as one-site trace distances between a noisy evolution and a clean
unitary reference—and summarized by fitting parametric decay laws (pure exponential vs.
exponential-plus-offset) across a finite set of separations ϵ. A recurring diagnostic question
is whether localized Markovian dissipation produces an identifiable nonzero asymptotic offset
(a “floor”), or whether apparent floors and null-floor verdicts reflect finite-sample statistical
collinearity, coherent finite-size reflections, or structural differences between local-Lindblad and
secular Davies dynamics [2, 3, 4].
Version 1 of this record (https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/)
pairedaTEBD/MCWFnumericalscanofthetransverse-fieldIsingmodel(TFIM)withafinite-
size Davies ω = 0 commutator witness test, introducing a synthetic floor-injection check and
an S = X null check. However, critical audits of Version 1 identified six substantive defects:
1. Non-reproducible TFIM surrogate (Version 1 Secs. 2–3): Hamiltonian couplings (J,h),
dissipation rate γ, initial state ρ0, probe/noise geometry, window parameters (α,v,τ),
TEBD/MCWF tolerances, WLS decay-rate grid bounds [amin,amax], and the conversion
of asymmetric 16–84% bootstrap intervals into single WLS weights σi were omitted, and
no trajectory data or TEBD code shipped.
2. Unreconciled figure errors: Version 1 Figures 2 and 3 displayed the exact same N = 24
plot verbatim under two captions, while Version 1 Figure 4 retained obsolete pre-revision
ED curves disagreeing with its declared N = 10 benchmark by factors of 2.4–5×.
3. Monotone misspecification and incomplete power analysis: BIC/AICc were applied to
strictly monotone models on strongly non-monotone curves without reporting χ2/dof,
and the N = 24 window (ϵ ∈ {2, 4, 6, 8, 10}, octave ratio R = 5) lacked a matched
power test explaining why it differed from or resembled the N = 80 one-octave window
(ϵ∈{16, 20, 24, 28, 32}, R = 2).
4. Undefined κ(ϵ) and invalid maximum-to-Grönwall inference (Version 1 Secs. 4.1 & 4.3):
κ(ϵ) was never formally defined, Davies normalization and ω ̸= 0 KMS assumptions were
omitted, and maximizing a commutator Rayleigh quotient over a non-invariant local block
Aϵ cannot yield a Grönwall exponential decay envelope.
5. Missing Z2-parity mechanism for S = X: The null value κmin ∼ 10−29 for S = Xj0
was reported numerically without recognizing that exact spin-flip parity P = ∏ iZi forces
S(0) = 0 identically whenever parity sectors are spectrally disjoint, leaving only squared
IEEE-754 roundoff.
6. Missing thermodynamic N-scaling and self-containment: Version 1 did not analyze how
the N = 10 Davies witness behaves as N grows, and deferred key Grönwall/interface steps
to companion manuscripts.
2

--- Page 3 ---
Version2resolvesallsixdefectsinacompletelyself-contained, machine-checkedmanuscript.
We explicitly retire Version 1’s unpreserved TEBD/MCWF figures and duplicated/mismatched
plots; every number, table, and figure in Version 2 is regenerated deterministically from scratch
by the shipped verification suite. Within the broader coherence-maintenance series, this pa-
per serves as the self-contained open-TFIM covariance, small-sample identifiability, and bulk-
coupling ω = 0 witness-envelope study, complementing the boundary evanescent-rate and
causal-window analysis of [5], the boundary-bath Bogoliubov 1/N dilution and strict-secular
envelope theory of [6], the general finite-dimensional KMS–BKM Davies interface lemmas of [7],
the multi-channel RIP-U / ω = 0 obstruction and nonlinear two-level bounds of [8], the scalar
entropic Markov interface of [9], and hardware transport stress tests [10]. All results here stand
on their own proofs without borrowing unproved steps from companion records.
2 ExactOpen-TFIMCovarianceReductionandNon-Monotonicity
2.1 Declared Model, Channels, and Operational Proxy
Consider an open-boundary transverse-field Ising chain of length N ≥ 2 on H = (C2)⊗N with
Hamiltonian
H = −J
N−1∑
i=1
XiXi+1 −h
N∑
i=1
Zi, J > 0, h> 0, (1)
where Xi,Yi,Zi are Pauli operators on site i ∈{1,...,N} (Zi|0⟩ = +|0⟩, Zi|1⟩ = −|1⟩). The
chain carries the global Z2 spin-flip parity involution
P :=
N∏
i=1
Zi, P† = P, P 2 = I, [H,P ] = 0. (2)
We evolve an initial state ρ0 under the GKLS master equation
dρ
dt = L(ρ) := −i[H,ρ] + γDL(ρ), DL(ρ) := LρL†− 1 2{L†L,ρ}, (3)
with γ ≥ 0 and either:
• Bulk local dephasing at any site k ∈{1,...,N}: L = Zk (Hermitian, Z2 k = I, parity-even:
PZkP = +Zk); or
• Boundary amplitude damping at k = 1: L = σ− 1 := 1 2 (X1 −iY1) (mapping |0⟩↦→|1⟩ on
site 1, parity-odd: Pσ− 1 P = −σ− 1 ).
For a probe site S ∈{1,...,N} at separation ϵ := |S−k| from the noise site k, let ρnoisy S (t) :=
Tr\S[ρ(t)] and ρuni S (t) := Tr\S[e−iHtρ0eiHt]. The instantaneous one-site trace-distance influence
proxy is
Dtr(t; ϵ) := 1 2 ‖‖‖ρnoisy S (t) −ρuni S (t) ‖‖‖ 1 , (4)
and for a time window W (ϵ) = [t0(ϵ),t1(ϵ)] we compute windowed aggregates DA tr(ϵ) for A ∈
{max, mean, rms} over a declared uniform time grid.
2.2 Exact Majorana Covariance Closure
Define the 2N Hermitian Jordan–Wigner Majorana operators [11]
w2j−1 :=


j−1∏
m=1
Zm

Xj, w2j :=


j−1∏
m=1
Zm

Yj (j = 1,...,N), (5)
3

--- Page 4 ---
which obey the Clifford anticommutation relations {wa,wb} = 2δabI and yield
Zj = −iw2j−1w2j (1 ≤j ≤N), XjXj+1 = −iw2jw2j+1 (1 ≤j ≤N − 1). (6)
Define the real skew-symmetric 2N × 2N two-point Majorana covariance matrix
Mab(t) := i 2 Tr ( ρ(t) [wa,wb] ) = i Tr ( ρ(t) wawb ) (a̸= b), Maa(t) := 0, (7)
so that ⟨Zj(t)⟩ = −M2j−1,2j(t). Let A ∈ R2N×2N be the real skew-symmetric tridiagonal
single-particle generator with nonzero entries A2j−1,2j = −A2j,2j−1 = 2h (1 ≤ j ≤ N) and
A2j,2j+1 = −A2j+1,2j = 2J (1 ≤ j ≤ N − 1), let Pk := e2k−1eT 2k−1 + e2keT 2k be the rank-2
projector onto site k, let Qk := I2N −Pk, and let J1 := e1eT 2 −e2eT 1 .
Theorem 2.1 (Exact Majorana Covariance Closure and Z2 Trace-Distance Reduction). Let
ρ(t) evolve under (1)–(3) from any initial state ρ0.
(i) Bulk local dephasing (L = Zk, any k ∈{1,...,N}): Although Zk = −iw2k−1w2k is
quadratic in Majorana operators (so ρ(t) is generically non-Gaussian), the adjoint dissi-
pator closes strictly linearly on all quadratic products wawb [12]:
D† Zk(wawb) = ZkwawbZk −wawb = −2 1sk(a)̸=sk(b) wawb, (8)
where sk(a) := 1a∈{2k−1,2k}. Consequently, M(t) satisfies the exact closed 2N× 2N skew-
symmetry-preserving ODE
dM
dt = [A,M] − 2γ
(
PkMQk + QkMPk
)
. (9)
(ii) Boundary amplitude damping (L = σ− 1 , k = 1): Since σ− 1 = 1 2 (w1 −iw2) is linear in
Majorana operators (carrying no Jordan–Wigner string), the Lindbladian is quasifree [13]
and M(t) satisfies the exact closed skew-symmetry-preserving inhomogeneous Lyapunov
ODE dM
dt = XM + MXT + γJ1, X := A− γ 2 P1. (10)
(iii) Exact parity-even one-site trace-distance identity: For any jump operator L with
PLP = ±L (covering both Zk and σ− 1 ), PDL(ρ)P = DL(PρP ). Hence if ρ0 is Z2-even
(Pρ0P = ρ0), then Pρ(t)P = ρ(t) for all t ≥ 0, forcing ⟨XS(t)⟩ = ⟨YS(t)⟩ = 0 at every
probe site S and yielding the exact identity
Dtr(t; ϵ) = 1 2 |⟨ZS(t)⟩noisy −⟨ZS(t)⟩uni| = 1 2 ⏐⏐⏐M noisy 2S−1,2S(t) −M uni 2S−1,2S(t) ⏐⏐⏐. (11)
Proof. (i) For any a∈{1,..., 2N}, wa anticommutes with Zk = −iw2k−1w2k if a∈{2k−1, 2k}
(sk(a) = 1) and commutes with Zk otherwise (sk(a) = 0). Thus ZkwaZk = (−1)sk(a)wa. Using
Z2 k = I,
Zk(wawb)Zk −wawb =
(
(−1)sk(a)+sk(b) − 1 ) wawb = −2 1sk(a)̸=sk(b) wawb.
For the Hamiltonian part, H = ih∑N j=1 w2j−1w2j + iJ∑N−1 j=1 w2jw2j+1. Using [wpwq,wa] =
2(δqawp −δpawq) (p ̸= q) gives i[H,wa] = ∑ bAabwb, whence i[H,iwawb] = ∑ c(Aaciwcwb +
Abciwawc) = ∑ c(Aaciwcwb −iwawcAcb), yielding d dtMab ⏐⏐ uni = [A,M]ab. Combining with (8)
produces (9), since (PkMQk + QkMPk)ab = 1sk(a)̸=sk(b)Mab. Skew-symmetry of the right-hand
side follows from (AM −MA)T = MTAT −ATMT = MA−AM = −(AM −MA) and
(PkMQk)T = QkMTPk = −QkMPk.
(ii) For L = σ− 1 = 1 2 (w1 −iw2), we have L† = 1 2 (w1 + iw2) and L†L = 1 2 (I + Z1) = 1
2 (I−iw1w2). Direct Clifford algebra on iwawb (a̸= b) gives:
4

--- Page 5 ---
• If a,b ≥ 3, both wa,wb anticommute with w1,w2, so wawb commutes with L,L† and
D† σ− 1 (iwawb) = 0.
• If a ∈{1, 2} and b ≥ 3, L†waL = 0 (since (w1 + iw2)w1(w1 −iw2) = (w1 + iw2)(I −
iw1w2) = 0 and similarly for w2), while L†L commutes with wb and {L†L,wa} = wa,
leaving D† σ− 1 (iwawb) = − 1 2 iwawb.
• For (a,b) = (1, 2), iw1w2 = −Z1, and D† σ− 1 (−Z1) = − ( σ+ 1 Z1σ− 1 − 1 2 {σ+ 1 σ− 1 ,Z1} ) =
−
(
−σ+ 1 σ− 1 −σ+ 1 σ− 1 ) = 2σ+ 1 σ− 1 = I + Z1 = −(−Z1) + I, giving −γM12 + γ (and +γM21 −γ
for (2, 1)).
Assembling all cases gives dM dt = [A,M] − γ 2 (P1M + MP1) + γJ1 = (A− γ 2 P1)M + M(A− γ
2 P1)T +γJ1, which preserves MT = −M because (XM)T = MTXT = −MXT and JT 1 = −J1.
(iii) Let PLP = sL with s ∈{+1,−1}. Taking adjoints with P† = P gives PL†P = sL†,
so PL†LP = s2L†L = L†L, and
PDL(ρ)P = (PLP )(PρP )(PL†P )−1 2{PL†LP,PρP} = s2L(PρP )L†−1 2{L†L,PρP} = DL(PρP ).
Since [H,P ] = 0, the full generator commutes with AdP, so Pρ0P = ρ0 implies Pρ(t)P = ρ(t)
for all t≥ 0. Because PXSP = −XS and PYSP = −YS, cyclicity of trace yields Tr(ρ(t)XS) =
Tr(Pρ(t)PXS) = − Tr(ρ(t)XS) = 0, and likewise ⟨YS(t)⟩ = 0. Hence ρS(t) = 1 2 (I + ⟨ZS(t)⟩ZS)
is diagonal in the ZS eigenbasis, whose trace distance to ρuni S (t) is 1 2 ( | 1+z1 2 − 1+z2 2 | + | 1−z1 2 − 1−z2
2 |
)
= 1 2 |z1 −z2|.
Remark 2.2 (Scope Boundary for Bulk Amplitude Damping). For amplitude damping at an
interior site k> 1, σ− k = (∏ m<kZm) 1 2 (w2k−1 −iw2k) carries a nonlocal Jordan–Wigner string,
so the two-point covariance matrix no longer closes linearly. Theorem 2.1(ii) applies strictly to
boundary amplitude damping (k = 1, or k = N by reflection), while Theorem 2.1(i) applies to
dephasing at every bulk or boundary site k∈{1,...,N}.
2.3 Exact N = 4 Full-GKLS Cross-Check and Deterministic N = 80, N = 24
Benchmarks
Beforerunninglarge-chainbenchmarks, theverificationsuite(scripts/run_benchmarks_and_figures.py)
cross-checks Theorem 2.1 directly against full 24 ×24 vectorized GKLS matrix-exponential evo-
lution at N = 4, J = 1, h = 1.05, γ = 0.5, ρ0 = |0⟩⊗4 (Zj = +1), t = 1.3. The maximum
absolute discrepancy across all 64 entries of M(t) is 4.77 × 10−15 (unitary), 8.33 × 10−16 (bulk
dephasing at site 2), and 1.39 × 10−15 (boundary amplitude damping at site 1), while the
one-site trace-distance identity (11) matches exact Bloch-vector norms across all 4 sites to
1.89 × 10−15.
We now declare and evaluate exact, deterministic open-TFIM benchmarks replacing Ver-
sion 1’s unpreserved TEBD/MCWF runs:
• Common Hamiltonian and state: J = 1.0, h = 1.05 (paramagnetic side, exact Jordan–
Wigner quasiparticle maximum group velocity vLR = 2 min(J,h) = 2.0), dissipation rate
γ = 0.5, parity-even product initial state ρ0 = |0⟩⊗N (M2j−1,2j(0) = −1).
• Bulk dephasing (N = 80, k = 40 [0-indexed 39]): Fourth-order Runge–Kutta integra-
tion of (9) to tmax = 26.0 with step ∆t = 0.025 (verified converged against ∆t = 0.01 to
< 10−9), probing ϵ∈{16, 20, 24, 28, 32} (S = k + ϵ∈{56, 60, 64, 68, 72}) under two post–
light-cone sliding windows t0(ϵ) = αϵ/vLR, t1(ϵ) = t0(ϵ) + τ: (α,τ) = (1.0, 4.0) (ending
at t1(32) = 20.0) and (α,τ) = (1.1, 3.0) (reaching t1(32) = 20.6, past the open-boundary
quench-pair reflection onset t∗ = (N −k)/vLR = 20.0, where a global-quench pair born at
m = N−ϵ = 48 sends its left-mover through the dephasing site k = 40 at t1 = 4.0 while its
right-mover reflects off site N = 80 to meet the causal k→S front at S = 72 at t∗ = 20.0).
5

--- Page 6 ---
5 10 15 20 25 30 35
Separation ε = S − k
10−2
2 × 10−2
3 × 10−2
4 × 10−2
Dmax tr (ε) = 1 2maxt |⟨ZS⟩noisy − ⟨ZS⟩uni|
(a) Exact N = 80 Bulk Dephasing (k = 40, J = 1, h = 1.05, γ = 0.5)
Sliding (α = 1.0, τ = 4.0)
Sliding (α = 1.1, τ = 3.0, boundary refl.)
Sampled window ε ∈ [16, 32]
2.5 5.0 7.5 10.0 12.5 15.0 17.5
Separation ε = S − 1
0.06
0.08
0.10
0.12
0.14
0.16
0.18
Dmax tr (ε)
(b) Exact N = 24 Boundary Amplitude Damping (k = 1)
Sliding (α = 1.0, τ = 4.0)
Fixed post-reflection (t ∈ [12, 20])
Sampled window ε ∈ [2, 10]
Figure 1: Exact deterministic Majorana-covariance one-site trace-distance proxies Dmax tr (ϵ)
(J = 1, h = 1.05, γ = 0.5, ρ0 = |0⟩⊗N), replacing Version 1’s unpreserved TEBD/MCWF
figures and duplicated plots. (a) Bulk dephasing at N = 80, k = 40: the (α = 1.0,τ = 4.0)
window tracks ballistic attenuation, whereas shifting slightly to (α = 1.1,τ = 3.0) captures
open-boundary reflections near S = 72, producing a sharp non-monotone jump at ϵ = 32
(1.640×10−2 vs. 1.068×10−2 at ϵ = 28). (b) Boundary amplitude damping at N = 24, k = 1:
the clean sliding window decays smoothly across ϵ ∈ [2, 10], whereas the fixed post-reflection
window t∈ [12, 20] displays coherent finite-size oscillations with an uptick at ϵ = 10.
• Boundary amplitude damping (N = 24, k = 1 [0-indexed 0]): Integration of (10) to
tmax = 24.0 with ∆t = 0.02, probing ϵ∈{2, 4, 6, 8, 10} under both a clean sliding window
(α,τ) = (1.0, 4.0) and a fixed post-reflection window t∈ [12.0, 20.0].
Figure 1 and Table 1 present the exact curves and weighted least-squares (WLS) diagnostics
(using a declared 5% relative error bar σi = 0.05 Dmax tr (ϵi) matching typical MCWF trajectory-
bootstrapprecision, andthedeclaredlog-spaceddecay-rategrid a∈ [10−4, 1.0] with 200 points).
Two physical mechanisms stand out immediately:
1. Even in the clean sliding window at N = 80 (α = 1.0,τ = 4.0), ballistic quasiparticle
spreading produces an algebraic/oscillatory profile rather than a pure exponential, yielding
χ2 exp = 13.88 (χ2/dof = 4.63) and zero χ2 improvement from adding a constant offset
(∆BIC = 1.61, ∆AICc = 20.00).
2. In the reflection-contaminated sliding window at N = 80 (α = 1.1,τ = 3.0), Dmax tr (ϵ) jumps
upwardfrom 1.068×10−2 atϵ = 28 to 1.640×10−2 atϵ = 32 (peakingatt = 20.600, directly
above the t∗ = (N −k)/vLR = 20.0 boundary-reflection onset; on an extended N = 120
chain with identical k = 40 and S = k + ϵ, the same window decays monotonically through
1.188×10−2, 1.100×10−2, 1.038×10−2 forϵ = 24, 28, 32, confirming that the spike is strictly
a finite-size boundary effect). Fitting strictly monotone models produces a spurious BIC
preference for the floor model (∆BIC = −6.82) solely because a constant offset absorbs
part of the upward boundary-reflection spike, whereas inspecting χ2 floor/dof = 17.67 and
Theorem 3.3’s pair misspecification floor (34.18) immediately diagnoses monotone-model
failure.
3 Small-Sample Model Selection, Curvature-Span Collinearity,
and Misspecification
We now formalize the exact statistical and approximation-theoretic limits governing WLS dis-
crimination between the two-parameter exponential model Mexp(ϵ) = Ae−aϵ (k1 = 2, A ≥ 0,
6

--- Page 7 ---
Table 1: Exact Majorana-covariance Dmax tr (ϵ) values (J = 1,h = 1.05,γ = 0.5,ρ0 = |0⟩⊗N) and
WLS model-selection diagnostics (n = 5, σi = 0.05 yi, a ∈ [10−4, 1.0], 200 log-spaced points).
Reporting χ2/dof and Theorem 3.3’s pair lower bound prevents confusing non-monotone re-
flection artifacts with genuine floors.
Regime & Window χ2 exp χ2 exp/dof χ2 floor χ2 floor/dof ∆BIC ∆AICc Pair LB (Thm. 3.3)
N = 80 deph., (α = 1.0,τ = 4.0) 13.88 4.63 13.88 6.94 +1.61 +20.00 0.00
N = 80 deph., (α = 1.1,τ = 3.0) 43.77 14.59 35.34 17.67 −6.82 +11.57 34.18
N = 24 amp. damp., (α = 1.0,τ = 4.0) 0.41 0.14 0.13 0.06 +1.32 +19.71 0.00
N = 24 amp. damp., fixed [12, 20] 0.95 0.32 0.82 0.41 +1.48 +19.87 0.02
a ∈ [amin,amax]) and the three-parameter floor model Mfloor(ϵ) = D0 + Ae−aϵ (k2 = 3,
D0,A ≥ 0, a ∈ [amin,amax]) on n ≥ 5 observations {(ϵi,yi,σi)}n i=1 with weights wi = σ−2 i .
Whenever uncertainties come from trajectory bootstrap quantiles [q16,i,q84,i], we fix the sym-
metric WLS standard error convention σi := 1 2 (q84,i −q16,i) so weights are uniquely defined.
Theorem 3.1 (Exact Small-Sample AICc Penalty Wall). Under fixed-weight Gaussian WLS
(known noise variances σ2 i, so the effective parameter counts are k1 = 2 for Mexp and k2 = 3
for Mfloor; if an additional free noise-variance parameter were estimated from data, both k1 and
k2 would increase by 1 and AICc would already diverge at n = 5), let BICk = χ2 k + k ln n and
AICck = χ2 k + 2k + 2k(k+1) n−k−1 [14, 15]. Then the penalty gaps between Mfloor (k2 = 3) and Mexp
(k1 = 2) for every integer n≥ 5 are
∆pen BIC(n) = ln n, ∆pen AICc(n) = 2 + 24 n− 4 − 12 n− 3 = 2n(n− 1) (n− 4)(n− 3). (12)
In particular, ∆pen AICc(5) = 20, ∆pen AICc(6) = 10, ∆pen AICc(8) = 28 5 = 5.6, and ∆pen AICc(12) = 11 3 ≈
3.67; moreover, ∆pen AICc(n) is strictly decreasing in n≥ 5 and strictly exceeds 2 for all n≥ 5.
Proof. Combining fractions over the common positive denominator (n− 4)(n− 3) yields
2(n−4)(n−3)+24(n−3)−12(n−4) = (2n2−14n+24)+(24n−72)−(12n−48) = 2n2−2n = 2n(n−1).
For n≥ 5, (n− 4)(n− 3) = n2 − 7n + 12 <n2 −n, so ∆pen AICc(n) > 2. Finally,
∆pen AICc(n + 1) − ∆pen AICc(n) = 2n
[
(n + 1)(n− 4) − (n− 1)(n− 2)
]
(n− 4)(n− 3)(n− 2) = −12n (n− 4)(n− 3)(n− 2) < 0.
Theorem 3.2 (Minimax Constant-vs-Exponential Approximation and (a0∆)4 Curvature-Span
Scaling). Let ϵ1 < ··· < ϵn lie in a window [¯ϵ− ∆, ¯ϵ + ∆] with midpoint ¯ϵ = 1 2 (ϵ1 + ϵn) and
half-width ∆ = 1 2 (ϵn −ϵ1) > 0, with uniform uncertainty σ > 0.
(i) Pure constant floor against grid cutoff a ≥ amin > 0: For yi ≡ D0 > 0, setting
u := eamin∆ > 1 and A∗ := 2D0eamin¯ϵ u+u−1 = D0eamin¯ϵ sech(amin∆) achieves exact minimax
uniform error
max
ϵ∈[¯ϵ−∆,¯ϵ+∆]
⏐⏐A∗e−aminϵ −D0 ⏐⏐ = D0 u−u−1 u + u−1 = D0 tanh(amin∆) <D0 amin∆, (13)
yielding the exact noiseless separation upper bound ∆χ2 const(D0; amin) ≤n (D0/σ)2 tanh2(amin∆)
(which vanishes identically as amin → 0+).
(ii) Floor-plus-exponential log-curvature ceiling: For y(ϵ) = D0 +A0e−a0ϵ (D0,A0,a0 >
0),
d2
dϵ2 ln y(ϵ) = a2 0 p(ϵ) ( 1 −p(ϵ) ) ≤ a2 0 4 , p(ϵ) := A0e−a0ϵ D0 + A0e−a0ϵ ∈ (0, 1), (14)
with equality if and only if p(ϵ) = 1/2 (i.e., D0 = A0e−a0ϵ).
7

--- Page 8 ---
(iii) Five-point fourth-power curvature-span law: On five equally spaced points ϵi =
¯ϵ + mih (mi ∈{−2,−1, 0, 1, 2}, ∆ = 2h), let p := p(¯ϵ) and y(¯ϵ) = D0/(1 −p). Matching
y(¯ϵ) and y′(¯ϵ) by the tangent exponential ytan(ϵ) = y(¯ϵ)e−pa0(ϵ−¯ϵ) leaves the exact leading
quadratic residual as a0∆ → 0 (for fixed p∈ (0, 1) and D0/σ):
y(ϵ)−ytan(ϵ) = 1 2 y(¯ϵ) p(1−p) a2 0(ϵ−¯ϵ)2+O ( y(¯ϵ)(a0∆)3) = 1 2 D0 pa2 0(ϵ−¯ϵ)2+O ( y(¯ϵ)(a0∆)3) .
Projecting (m2 i ) orthogonally onto the complement of span{1,mi} leaves m2 i−2 = (2,−1,−2,−1, 2)
with squared norm V2 = ∑5 i=1(m2 i − 2)2 = 14, giving the leading-order noiseless WLS sep-
aration ∆χ2 = ∆χ2 lead + O ( (y(¯ϵ)/σ)2(a0∆)5) with
∆χ2 lead = V2 4 (D0 σ )2 p2(a0h)4 = 7 32 (D0 σ )2 p2(a0∆)4. (15)
Proof. (i) Since e−amin(ϵ−¯ϵ) is strictly decreasing on [¯ϵ− ∆, ¯ϵ + ∆] with endpoint values u and
u−1, the maximum of |Ae−aminϵ −D0| for any A ≥ 0 is achieved at the endpoints ¯ϵ∓ ∆. For
A = A∗, both endpoint errors have equal magnitude and opposite signs:
A∗e−amin(¯ϵ−∆) −D0
D0
= 2u u + u−1 −1 = u−u−1 u + u−1 , D0 −A∗e−amin(¯ϵ+∆) D0 = 1− 2u−1 u + u−1 = u−u−1 u + u−1 .
IncreasingA>A∗ strictlyraisestheleft-endpointerrorAe−amin(¯ϵ−∆)−D0, whiledecreasingA<
A∗ strictly raises the right-endpoint error D0−Ae−amin(¯ϵ+∆), proving that A∗ is the unique min-
imax approximant over A≥ 0 at rate a = amin with uniform error D0 tanh(amin∆) <D0amin∆.
Summing the n squared residuals divided by σ2 yields ∆χ2 const ≤n(D0/σ)2 tanh2(amin∆).
(ii) Differentiating ln y(ϵ) gives (ln y)′ = −a0p(ϵ) and p′(ϵ) = −a0p(ϵ)(1 −p(ϵ)), whence
(ln y)′′ = a2 0p(ϵ)(1−p(ϵ)). The identity 1 4 −p(1−p) = (p− 1 2 )2 ≥ 0 establishes the upper bound
and its unique equality condition p = 1/2.
(iii) Expanding y(¯ϵ + x) = y(¯ϵ)
[
(1 −p) + p(1 −a0x + 1 2 a2 0x2 + O(x3)) ] and ytan(¯ϵ + x) =
y(¯ϵ)
[
1−pa0x+ 1 2 p2a2 0x2+O(x3) ] cancelstheO(1) andO(x) termsandleaves 1 2 y(¯ϵ)p(1−p)a2 0x2 = 1
2 D0pa2 0x2. Varying (A,a) around the tangent exponential spans the two-dimensional subspace
span{1,mi} at leading order; since ∑5 i=1 mi = 0 and 1 5 ∑5 i=1 m2 i = 2, the orthogonal projection
of (m2 i ) onto span{1,mi}⊥ is (m2 i −2) with ∑5 i=1(m2 i −2)2 = 4+1+4+1+4 = 14. Substituting
h = ∆/2 gives 14 4 · 1 16 = 7 32 .
Theorem 3.3 (Exact Monotone-Model Misspecification Floor). Let wk = σ−2 k > 0 (k =
1,...,n). If a dataset {(ϵk,yk)} is non-monotone at a pair i ̸= j with ϵi < ϵj and yi < yj,
then every monotone non-increasing model prediction f1 ≥···≥fn (including both Mexp and
Mfloor for all A,D0,a≥ 0) obeys
χ2(f) :=
n∑
k=1
wk(yk −fk)2 ≥ wiwj wi + wj (yj −yi)2 = (yj −yi)2 σ2 i + σ2 j . (16)
Proof. Dropping nonnegative terms k /∈{i,j} leaves wi(yi−fi)2 +wj(yj−fj)2. Put a := fi−yi
and b := yj −fj. Then a + b = (yj −yi) + (fi−fj) ≥yj −yi > 0 because fi ≥fj. By the exact
algebraic identity
(wi + wj)(wia2 + wjb2) = wiwj(a + b)2 + (wia−wjb)2 ≥wiwj(yj −yi)2,
dividing by wi + wj > 0 yields (16).
Figure 2 corroborates both predictions quantitatively. For the matched synthetic-injection
experiment in Figure 2(a), each design generates ytrue(ϵi) = D0 + A0e−a0ϵi with D0 = (SNR) σ
across SNR ∈{0, 2, 5, 10, 15, 20, 30, 40, 60, 80}, adds i.i.d. N (0,σ2) noise clipped at 10−9 over 60
8

--- Page 9 ---
0 10 20 30 40 50 60 70 80
Injected floor SNR D0/σ
0.0
0.2
0.4
0.6
0.8
1.0Floor-model selection rate (60 reps)
(a) Synthetic Floor-Injection Power (BIC vs. AICc)
BIC: N = 80 (R = 2, a0Δ = 0.8)
AICc: N = 80 (Δpen AICc = 20)
BIC: N = 24 (R = 5, a0Δ = 0.4)
BIC: N = 24 (R = 5, a0Δ = 1.2)
AICc: N = 24 (a0Δ = 1.2)
0.2 0.4 0.6 0.8 1.0 1.2
Dimensionless decay span a0Δ
10−1
100
101
Noiseless Δχ2 (D0/σ = 20, p = 1/2)
(b) Exact (a0Δ)4 Curvature-Span Scaling Law
Thm. 3.2: 7 32(D0/σ)2p2(a0Δ)4
Exact WLS noiseless Δχ2
BIC threshold ln 5 ≈ 1.61
AICc threshold Δpen AICc(5) = 20
Figure 2: Matched synthetic floor-injection power analysis (n = 5, 60 repetitions per level,
deterministic NumPy PRNG seed 20260483, i.i.d. Gaussian noise N (0,σ2) clipped from be-
low at 10−9, declared grid a ∈ [10−4, 1.0] with 200 log-spaced points) and verification of
Theorem 3.2. (a) Detection rates (∆BIC < 0 and ∆AICc < 0) across three baselines cali-
brated to identical midpoint signal-to-noise ratio A0e−a0¯ϵ/σ = 20 (so p(¯ϵ) = 20/(20 + D0/σ)):
the N = 80 one-octave window (ϵ ∈ {16, 20, 24, 28, 32}, R = 2, a0 = 0.10, a0∆ = 0.80,
A0e−a0¯ϵ = 0.012, σ = 6 × 10−4), the N = 24 multi-octave window at matched decay rate
(ϵ ∈{2, 4, 6, 8, 10}, R = 5, a0 = 0.10, a0∆ = 0.40, A0e−a0¯ϵ = 0.090, σ = 4.5 × 10−3), and
N = 24 at a0 = 0.30 (R = 5, a0∆ = 1.20, A0e−a0¯ϵ = 0.090, σ = 4.5 × 10−3). Despite having
a larger octave ratio (R = 5 > 2), the a0∆ = 0.40 design has strictly lower detection power
than the R = 2,a0∆ = 0.80 design, confirming that the dimensionless decay span a0∆—not
octave ratio alone—controls identifiability. (b) Exact noiseless WLS ∆χ2 vs. Theorem 3.2’s
leading formula 7 32 (D0/σ)2p2(a0∆)4 at D0/σ = 20,p = 1/2, agreeing within 0.1%–3.3% for
a0∆ ∈ [0.6, 1.2].
repetitions (deterministic seed 20260483), and calibrates every baseline to the same midpoint
signal-to-noise ratio A0e−a0¯ϵ/σ = 20 (specifically A0e−a0¯ϵ = 0.012,σ = 6 × 10−4 for N = 80,
and A0e−a0¯ϵ = 0.090,σ = 4.5 × 10−3 for both N = 24 baselines, so the midpoint exponential
fraction p(¯ϵ) = 20/(20 + D0/σ) is identical across all three curves at every D0/σ). First, at
D0/σ = 20,p = 1/2, the ratio of exact noiseless WLS ∆χ2 to Theorem 3.2’s leading expression
(15) is 1.0008 at a0∆ = 0.6, 0.9949 at a0∆ = 0.8, 0.9909 at a0∆ = 1.0, and 0.9671 at a0∆ = 1.2.
Second, comparing matched synthetic power curves resolves the N = 24 vs. N = 80 ambiguity
raised against Version 1: on ϵ ∈{2, 4, 6, 8, 10} (∆ = 4, octave ratio R = 5) with a0 = 0.10
(a0∆ = 0.40), AICc has 0% detection even at D0/σ = 80 and BIC reaches only 53% at
D0/σ = 80; on ϵ ∈{16, 20, 24, 28, 32} (∆ = 8, R = 2) with a0 = 0.10 (a0∆ = 0.80), BIC
reaches 77% at D0/σ = 10 and 93% at D0/σ = 15 while AICc reaches only 72% at D0/σ = 80;
only when a0∆ reaches 1.20 (N = 24,a0 = 0.30) do both BIC (88% at 5σ) and AICc (88% at
15σ) gain substantial power.
4 Z2-Resolved Davies ω = 0 Witness Theory and Thermody-
namic Dilution
4.1 Self-Contained Finite-Dimensional Davies Generator and KMS Dirich-
let Identity
To establish an exact, self-contained witness framework independent of spatial curve fitting,
consider a finite-dimensional system Hamiltonian H = ∑ nEnΠn (with distinct eigenvalues En
and orthogonal eigenspace projectors Πn) on H (dim H = d < ∞) coupled via a Hermitian
9

--- Page 10 ---
operator S = S† to a thermal bath at inverse temperature β ≥ 0 with Gibbs state σ :=
e−βH/ Tr(e−βH) > 0 (including the infinite-temperature limit β = 0, where σ = I/d and
γ(−ω) = γ(ω)). Define the lowering Bohr operators
S(ω) :=
∑
En−Em=ω
ΠmSΠn, S(−ω) = S(ω)†, [H,S(ω)] = −ωS(ω), (17)
whereinparticularS(0) = ∑ n ΠnSΠn = S(0)† commuteswithH. Thestrict-secularHeisenberg-
picture Davies generator [2, 3, 4] is
L†(O) = i[Heff,O] + ∑
ω
γ(ω)
(
S(ω)†OS(ω) − 1 2{S(ω)†S(ω),O} ) , (18)
with [Heff,H] = 0, nonnegative spectral weights γ(ω) ≥ 0, and KMS detailed balance
γ(−ω) = e−βωγ(ω) ∀ω. (19)
Equip Md(C) with the KMS inner product ⟨A,B⟩σ := Tr(σ1/2A†σ1/2B) and norm ∥O∥2,σ :=√
⟨O,O⟩σ.
Theorem 4.1 (KMS-Symmetric Davies Dirichlet Identity and Z2 Parity-Block Decoupling).
Under (17)–(19):
(i) For every O∈Md(C), the Davies Dirichlet form Eσ(O) := − Re
⟨
O,L†(O) ⟩
σ
satisfies
Eσ(O) = 1 2 ∑ ω √ γ(ω)γ(−ω) ∥[S(ω),O]∥2 2,σ ≥ E(0) σ (O) := γ(0) 2 ∥[S(0),O]∥2 2,σ ≥ 0. (20)
(ii) If P is a Hermitian involution (P† = P, P 2 = I) with [H,P ] = [S,P ] = 0, then for
every parity-even operator Oeven (POevenP = Oeven) and every parity-odd operator Oodd
(POoddP = −Oodd),
⟨Oeven,Oodd⟩σ = 0 and ⟨[S(0),Oeven], [S(0),Oodd]⟩σ = 0. (21)
Consequently, for any real basis {Ba}m a=1 of a P-invariant operator subspace Aϵ (in par-
ticular any Pauli block) partitioned into parity-even and parity-odd basis elements, the
KMS Gram matrix Gab := Re ⟨Ba,Bb⟩σ and ω = 0 commutator Dirichlet matrix Kab :=
Re ⟨[S(0),Ba], [S(0),Bb]⟩σ are both block-diagonal, so the generalized eigenproblem Kc =
λGc decouples strictly into Z2-even and Z2-odd sub-blocks.
Proof. (i) Since [Heff,σ] = 0, Re ⟨O,i[Heff,O]⟩σ = 0. For the dissipative sum, write σ1/2S(ω) =
eβω/2S(ω)σ1/2 (from [H,S(ω)] = −ωS(ω)) and σ1/2S(ω)† = e−βω/2S(ω)†σ1/2. Using cyclicity
of trace and γ(ω)e−βω/2 = √ γ(ω)γ(−ω) =: wω = w−ω, pairing ±ω yields
−
⟨
O,D†(O) ⟩
σ
=
∑
ω
γ(ω)
[1
2 Tr
(
σ1/2O†σ1/2(S(ω)†S(ω)O + OS(ω)†S(ω)) ) − Tr ( σ1/2O†σ1/2S(ω)†OS(ω) )]
= 1 2 ∑ ω wω Tr ( σ1/2[S(ω),O]†σ1/2[S(ω),O] ) = 1 2 ∑ ω wω∥[S(ω),O]∥2 2,σ,
where the diagonal ω = 0 term has w0 = γ(0) and every ω ̸= 0 term is nonnegative because
wω ≥ 0 and ∥·∥2 2,σ ≥ 0. (ii) Because [H,P ] = 0, every spectral projector Πn commutes with
P; combining with [S,P ] = 0 gives PS(0)P = ∑ nP ΠnSΠnP = ∑ n Πn(PSP )Πn = S(0), i.e.,
[S(0),P ] = 0. Since H, S(0), and P are mutually commuting Hermitian operators, they admit
a common eigenbasis in which P = diag(pi) (pi ∈{±1}), σ1/2 = diag(si), and S(0) = diag(ei).
Parity forces (Oeven)ij = 0 whenever pipj = −1 and (Oodd)ij = 0 whenever pipj = +1, so their
entrywise supports are disjoint; since [S(0),O]ij = (ei −ej)Oij preserves support, both KMS
inner products vanish entrywise, making G and K strictly block-diagonal across the Z2-even
and Z2-odd sub-blocks.
10

--- Page 11 ---
4.2 Explicit Rate Definitions and Resolution of the Max-vs-Min Grönwall
Flaw
Let A(L) ϵ denote the (4L− 1)-dimensional real span of traceless Pauli strings supported on the
contiguous block {j0 + ϵ,...,j0 + ϵ + L− 1} of length L. To fix Version 1’s undefined κ(ϵ)
and its invalid maximum-to-Grönwall claim, we define both extremal instantaneous KMS decay
rates on A(L) ϵ :
κsup(ϵ; L) := sup
0̸=O∈A(L) ϵ
Eσ(O)
∥O∥2 2,σ ≥ κ(0) opt(ϵ; L) := γ(0) 2 R(L) opt(ϵ), R(L) opt(ϵ) := max 0̸=O∈A(L) ϵ ∥[S(0),O]∥2 2,σ ∥O∥2 2,σ ,
(22)
κinf(ϵ; L) := inf
0̸=O∈A(L) ϵ
Eσ(O)
∥O∥2 2,σ ≥ κ(0) inf (ϵ; L) := γ(0) 2 R(L) inf (ϵ), R(L) inf (ϵ) := min 0̸=O∈A(L) ϵ ∥[S(0),O]∥2 2,σ ∥O∥2 2,σ .
(23)
Theorem 4.2 (Max-vs-MinGrönwallDichotomy, Counterexamples, andNested-SupportMono-
tonicity).
(i) Valid operational meaning of Ropt(ϵ) > 0: Whenever γ(0) > 0 and R(L) opt(ϵ) > 0, there
exists an explicit local witness O∗∈A(L) ϵ whose initial logarithmic KMS-norm decay rate
satisfies
− d dt ⏐⏐⏐⏐ t=0 ln ‖‖‖etL† (O∗) ‖‖‖ 2,σ = Eσ(O∗) ∥O∗∥2 2,σ ≥ γ(0) 2 R(L) opt(ϵ) > 0,
which certifies A(L) ϵ ̸⊂ ker Eσ (no decoherence-free local algebra on that block).
(ii) Conditional invariant-subspace Grönwall bound: If V⊆ Md(C) is a L†-invariant
subspace (L†(V) ⊆V) on which inf0̸=O∈VEσ(O)/∥O∥2 2,σ ≥ λ > 0, then ‖‖‖etL† (O) ‖‖‖ 2,σ ≤
e−λt∥O∥2,σ for every O∈V and t≥ 0.
(iii) Exact refutation of maximum-to-Grönwall (Witness 4.2a) and non-invariant
subspaces (Witness 4.2b): On one qubit (d = 2, σ = I/2, S(0) = Z, γ(0) = 1,
L† (0)(O) = ZOZ−O):
• Witness 4.2a: On A = span{Z,X}, Ropt(A) = R(X) = 4 > 0, yet Z ∈A satisfies
[S(0),Z] = 0, so Rinf(A) = 0 and
‖‖‖‖etL† (0)(Z) ‖‖‖‖
2,σ
≡∥Z∥2,σ (no uniform exponential
decay envelope).
• Witness 4.2b: On the 1-dimensional non-invariant subspace A = span{Z + X}, even
the minimum equals the maximum: Rinf(A) = Ropt(A) = 2 > 0 (κ(0) inf = 1). Yet exact
evolution gives O(t) = etL† (0)(Z + X) = Z + rX with r := e−2t ∈ (0, 1), whose norm
squared satisfies
∥O(t)∥2 2,I/2 −r∥O(0)∥2 2,I/2 = (1 + r2) − 2r = (1 −r)2 > 0 ∀t> 0, (24)
violating the naive Grönwall bound e−2κ(0) inf t∥O(0)∥2 2,I/2 at every t > 0 and converging
to 1 > 0 as t→∞.
(iv) Opposite nested-support monotonicity: Since A(L) ϵ ⊂A(L+1) ϵ , variational monotonic-
ity implies
R(L+1) opt (ϵ) ≥R(L) opt(ϵ) and R(L+1) inf (ϵ) ≤R(L) inf (ϵ). (25)
11

--- Page 12 ---
Proof. (i) For O(t) = etL† (O∗), d dt ∥O(t)∥2 2,σ = 2 Re ⟨ O(t),L†(O(t)) ⟩ σ = −2Eσ(O(t)), so at
t = 0, −d dt ln ∥O(t)∥2,σ ⏐⏐ t=0 = Eσ(O∗)/∥O∗∥2 2,σ ≥ γ(0) 2 R(L) opt(ϵ) > 0. (ii) If L†(V) ⊆V, then
O(t) ∈V for all t≥ 0, whence d dt ∥O(t)∥2 2,σ = −2Eσ(O(t)) ≤−2λ∥O(t)∥2 2,σ; Grönwall’s lemma
gives ∥O(t)∥2 2,σ ≤ e−2λt∥O(0)∥2 2,σ. (iii) Direct evaluation using ∥M∥2 2,I/2 = 1 2 Tr(M†M) gives
∥X∥2 2,I/2 = ∥Z∥2 2,I/2 = 1, ∥[Z,X]∥2 2,I/2 = ∥2iY∥2 2,I/2 = 4, ∥[Z,Z]∥2 2,I/2 = 0, ∥Z + X∥2 2,I/2 = 2,
and ∥[Z,Z + X]∥2 2,I/2 = 4, so Rinf(span{Z + X}) = 4/2 = 2. Since L† (0)(Z) = 0 and L† (0)(X) =
−2X, etL† (0)(Z + X) = Z + e−2tX has ∥O(t)∥2 2,I/2 = 1 + e−4t, yielding (24). (iv) Immediate
from taking the maximum and minimum of the same Rayleigh quotient over nested subsets
A(L) ϵ ⊂A(L+1) ϵ .
4.3 Z2-Parity Selection and Parity-Split Thermodynamic Dilution
We now resolve both Version 1’s S = X null puzzle and the missing thermodynamic N-scaling
of the Davies ω = 0 witness on the open TFIM (1).
Theorem 4.3 (Z2-Parity Selection and Parity-Split Thermodynamic Dilution). Consider the
open TFIM (1) of length N ≥ 2 with parity P = ∏N i=1 Zi.
(i) Exact Z2-odd vanishing: If PSP = −S (e.g., S = Xj0 or S = Yj0 at any site j0)
and spec(H|H+) ∩ spec(H|H−) = ∅, then every eigenspace projector Πn has definite parity
(P Πn = ΠnP = ±Πn), forcing ΠnSΠn = 0 for every n and hence S(0) = 0 identically.
(ii) Exact Bogoliubov-fermion representation and O(N−1) amplitude bound for S =
Zj0: Let B ∈ RN×N be the bidiagonal coupling matrix with Bj,j = h (1 ≤ j ≤ N) and
Bj+1,j = −J (1 ≤j ≤N− 1), so that H = −∑N j,l=1 Bj,l(−iw2j−1w2l), with singular value
decomposition B = ΦΣΨT (Φ, Ψ ∈ O(N), singular values εq > 0). Because BTB is an
unreduced symmetric tridiagonal matrix for all J,h > 0, its singular values are strictly
distinct (ε1 >···>εN > 0), and the ω = 0 projection of Zj0 is
Zj0(0) =
N∑
q=1
αq(j0) Nq, αq(j0) := Φj0,q Ψj0,q, (26)
where Nq := −iaqbq = 1 − 2η† qηq are commuting Bogoliubov mode parities (N 2 q = I) and
H = −∑N q=1 εqNq = ∑N q=1 εq(2η† qηq − 1). Orthogonality of Φ, Ψ yields the exact ℓ1 sum
rule and ℓ2 dilution inequality:
N∑
q=1
|αq(j0)|≤ 1, ∥Zj0(0)∥2 2,I/2N =
N∑
q=1
αq(j0)2 ≤αmax(j0) := max 1≤q≤N |αq(j0)|. (27)
Moreover, for all J,h > 0 and every site j0 ∈{1,...,N}, exact open-chain standing-
wave normalization gives αmax(j0) = O(N−1): specifically, |αq(j0)| < 2/N uniformly
for all h ≥ J > 0 and N ≥ 2, while for 0 < h < J every extended mode satisfies
|αq(j0)|≤ 2/(N−h/(J−h)) (N >h/(J−h)) and the single topological edge mode obeys
the uniform opposite-boundary bound |α1(j0)| = O((h/J)N−1).
(iii) Uniform-in-β O(N−2) dilution in the parity-even quadratic sector (Zk): Since
Zk = −iw2k−1w2k is quadratic in Bogoliubov fermions, every nonzero matrix element
(Zk)mn connects eigenstates differing in at most two mode occupations Np,Nq (each shift-
ing by ±2), so |em −en|≤ 4αmax(j0). Therefore, unconditionally for all β ≥ 0 and all
sites k∈{1,...,N},
R(Zk; N,β) =
∥[Zj0(0),Zk]∥2 2,σ
∥Zk∥2 2,σ ≤ 16 αmax(j0)2 = O(N−2). (28)
12

--- Page 13 ---
(iv) Universal β = 0 O(N−1) dilution for arbitrary Pauli strings and fixed-L blocks:
At β = 0 (σ = I/2N), for any unitary operator U (U†U = UU† = I)—including every
Pauli string of arbitrary support L ≤ N and every real unit combination c1Xk + c2Yk
(c2 1 + c2 2 = 1) in the L = 1 parity-odd block—unitary invariance of the Frobenius norm
gives
∥[Zj0(0),U]∥2 2,I/2N
∥U∥2 2,I/2N ≤ 4 ∥Zj0(0)∥2 2,I/2N = 4
N∑
q=1
αq(j0)2 ≤ 4 αmax(j0) = O(N−1). (29)
Consequently, R(1) opt(ϵ; N, 0) ≤ 4 ∑ qαq(j0)2 ≤ 4αmax(j0) = O(N−1), and for every fixed
block length L ≥ 1, Cauchy–Schwarz over the mL := 4L − 1 orthonormal traceless Pauli
strings yields
R(L) opt(ϵ; N, 0) ≤ 4(4L − 1)
N∑
q=1
αq(j0)2 ≤ 4(4L − 1)αmax(j0) = O(4L/N). (30)
Proof. (i) For any Πn with P Πn = ΠnP = σnΠn (σn ∈ {±1}), ΠnSΠn = σ2 nΠnSΠn =
(ΠnP )S(P Πn) = Πn(PSP )Πn = −ΠnSΠn, so 2 ΠnSΠn = 0.
(ii) By (6), Zj = −iw2j−1w2j and XjXj+1 = −iw2jw2j+1 = +iw2j+1w2j = −(−iw2j+1w2j),
so
H = −h
N∑
j=1
(−iw2j−1w2j) + J
N−1∑
j=1
(−iw2j+1w2j) = −
N∑
j,l=1
Bj,l(−iw2j−1w2l),
with Bj,j = h and Bj+1,j = −J. Defining rotated Majoranas aq = ∑ j Φj,qw2j−1 and bq =∑
l Ψl,qw2l viaB = ΦΣΨT yields{ap,aq} = {bp,bq} = 2δpqI,{ap,bq} = 0, andH = −∑N q=1 εq(−iaqbq) =∑N
q=1 εq(2η† qηq − 1), where ηq := 1 2 (aq + ibq) are canonical Dirac fermions with single-particle
excitation energy +2εq > 0 and mode parity Nq = −iaqbq = 1 − 2η† qηq. Inverting w2j0−1 =∑
p Φj0,pap and w2j0 = ∑ q Ψj0,qbq gives Zj0 = ∑ p,q Φj0,pΨj0,q(−iapbq). For p = q, −iaqbq = Nq
commutes with H (Bohr frequency 0). For p ̸= q, −iapbq = ηpη† q − η† pηq − ηpηq + η† pη† q
shifts the energy by ±2(εp −εq) or ±2(εp + εq), all strictly nonzero since εp,εq > 0 and
εp ̸= εq. Energy pinching therefore kills every p ̸= q term and leaves (26). Cauchy–Schwarz
on unit rows of Φ, Ψ ∈ O(N) yields ∑ q|Φj0,qΨj0,q| ≤ (∑ q Φ2 j0,q)1/2(∑ q Ψ2 j0,q)1/2 = 1, and∑
qα2 q ≤αmax ∑ q|αq|≤αmax.
To prove αmax(j0) = O(N−1) rigorously for all J,h > 0 and all sites j0 ∈ {1,...,N},
observe that BTB and BBT are symmetric tridiagonal Toeplitz matrices perturbed only at
one corner: (BTB)j,j = h2 + J2 for j < N, (BTB)N,N = h2, and (BTB)j,j+1 = −Jh, while
BBT = R(BTB)R under spatial reversal Rj,l = δj,N+1−l. Every bulk (extended) singular
vector with ε2 q = h2 + J2 − 2Jh cos kq (kq ∈ (0,π)) takes the exact standing-wave form Ψj,q =
Cq sin(kqj) and Φj,q = ±Cq sin(kq(N+1−j)), wheretheopen-boundaryequationatsiteN reads
J sin(kqN) = h sin(kq(N + 1)). Summing sin2(kqj) and substituting sin(kq(N + 1)) cos(kq(N +
1)) = 1 2 sin(2kq(N + 1)) via the boundary equation gives the exact closed-form normalization
1
C2q =
N∑
j=1
sin2(kqj) = 2N + 1 4 − sin(kq(2N + 1)) 4 sin kq = 2N + 1 4 + h2 −J2 4ε2q .
(Indeed, setting sN := sin(kqN) = hr and sN+1 := sin(kq(N + 1)) = Jr via the bound-
ary condition gives cos(kqN) sin kq = sN+1 − sN cos kq = r(J − h cos kq) and cos(kq(N +
1)) sin kq = sN+1 cos kq−sN = r(J cos kq−h); then cos2(kqN) + s2 N = 1 yields r2 = sin2 kq/ε2 q,
whence sin(kq(2N + 1)) sin kq = (sN+1 cos(kqN) + sN cos(kq(N + 1))) sin kq = r2(J2 −h2) =
J2−h2
ε2q sin2 kq.) When h≥J > 0, (h2 −J2)/(4ε2 q) ≥ 0 so 1/C2 q >N/2, forcing |Φj0,q|,|Ψj0,q|≤
Cq <
√
2/N and hence |αq(j0)| < 2/N uniformly for all q,j0, and N ≥ 2 (machine-checked
13

--- Page 14 ---
in Lean 4, Theorem 35). When 0 < h < J, every extended mode satisfies ε2 q ≥ (J −h)2,
so 1/C2 q ≥ 2N+1 4 − J2−h2 4(J−h)2 = N 2 − h 2(J−h) , giving |αq(j0)|≤ C2 q ≤ 2 N−h/(J−h) = O(N−1) for
N >h/(J−h). The sole remaining mode when h<J (for N >h/(J−h)) is the topological
edge mode k1 = iκ (κ > 0, J sinh(κN) = h sinh(κ(N + 1)), e−κ → h/J exponentially fast),
whose right and left singular vectors localize on opposite ends of the chain: Ψj,1 = ˜C1 sinh(κj)
peaks at j = N while Φj,1 = ± ˜C1 sinh(κ(N + 1 −j)) peaks at j = 1, with ˜C2 1 = Θ(e−2κN).
Consequently, their sitewise product
|α1(j0)| = ˜C2 1 sinh(κj0) sinh(κ(N + 1 −j0)) ≤ ˜C2 1 4 eκ(N+1) = O(e−κ(N−1)) = O ( (h/J)N−1)
is exponentially small in N uniformly at every site j0 ∈{1,...,N} (including both boundaries
j0 ∈{1,N}), completing the proof that αmax(j0) = O(N−1) across all J,h> 0 and all j0.
(iii) In the energy eigenbasis,
∥[Zj0(0),Zk]∥2 2,σ = ∑
m,n
smsn(em−en)2|(Zk)mn|2 ≤ (4αmax)2 ∑
m,n
smsn|(Zk)mn|2 = 16α2 max ∥Zk∥2 2,σ.
(iv) By |x−y|2 ≤ 2(|x|2 + |y|2) entrywise, ∥DU −UD∥2 F ≤ 2(∥DU∥2 F + ∥UD∥2 F ) = 4 ∥D∥2 F
for any unitary U. Dividing by 2N = ∥U∥2 F gives (29). For L = 1 and any O = c1Xk + c2Yk
with c2 1 + c2 2 = 1, O† = O and O2 = (c2 1 + c2 2)I = I, so every extremal vector in the Z2-odd
L = 1 block is unitary, while Zk spans the orthogonal Z2-even block. For general L ≥ 1,
expanding any O = ∑mL a=1 caPa ∈A(L) ϵ in the mL = 4L − 1 orthonormal traceless Pauli strings
(∥O∥2 2,I/2N = ∑ ac2 a) and applying the triangle inequality and Cauchy–Schwarz gives
∥[Zj0(0),O]∥2 2,I/2N ≤
(mL∑
a=1
|ca|∥[Zj0(0),Pa]∥2,I/2N
)2
≤
(mL∑
a=1
c2 a
)(mL∑
a=1
∥[Zj0(0),Pa]∥2 2,I/2N
)
≤ 4mL∥Zj0(0)∥2 2,I/2N ∥O∥2 2,I/2N ,
yielding (30) (general-L Cauchy–Schwarz step machine-checked in Lean 4, Theorem 36).
Example 4.4 (Exact N = 2 Rational TFIM Witness (J = 3,h = 2)). At N = 2, J = 3,
h = 2, the Hamiltonian H = −3X1X2 − 2(Z1 + Z2) has bidiagonal BdG matrix B2 =
( 2 0
−3 2
)
=
Φ2 diag(4, 1)ΨT 2 with exact orthogonal factors Φ2 = 1√ 5 ( 1 2 −2 1 ) , Ψ2 = 1√ 5 ( 2 1 −1 2 ) , and single-
particle singular values ε1 = 4,ε2 = 1 (giving H = −4N1 −N2 with four exact rational
nondegenerate eigenvalues {−5, +5} in H+ and {−3, +3} in H−). All four eigenprojectors
have rational entries, yielding exact X1(0) = Y1(0) = 0 (illustrating Theorem 4.3(i)) and
Z1(0) = 4 25


4 0 0 3
0 0 0 0
0 0 0 0
3 0 0 −4

, α1 = Φ1,1Ψ1,1 = 2 5, α2 = Φ1,2Ψ1,2 = 2 5, ∥Z1(0)∥2 2,I/4 = 8 25.
On A(1) 1 = span{X2,Y2,Z2} at β = 0, the 3 × 3 eigenproblem is strictly diagonal with G = I3
and K = diag( 16 25 , 16 25 , 288 625 ), confirming 0 < Rinf = 288 625 < 16 25 = Ropt, alongside R(Z2) = 288 625 ≤
64
25 = 16α2 max and R(X2) = 16 25 ≤ 32 25 = 4 ∥Z1(0)∥2 2,I/4. Every equality and inequality in this
example is machine-checked in Lean 4 (Theorems 26 and 34) and cross-checked symbolically
in SymPy Suite 4.
4.4 Regenerated N = 10 Declared Benchmark and Finite-N Scaling
Using parity-blocked exact diagonalization (scripts/run_benchmarks_and_figures.py), we
regenerate Version 1’s declared N = 10 benchmark from scratch: J = 1, h = 1.05, S = Zj0
14

--- Page 15 ---
1 2 3
Separation ε = k − j0 (j0 = 5, 0-indexed)
0
2
4
6
8
Witness bound κ(0)(ε) × 103
(a) Regenerated N = 10 Declared Benchmark (γ(0) = 0.1)
L = 2 κopt (β = 0.5)
L = 1 κopt (β = 0.5)
L = 2 κopt (β = 1.0)
L = 1 κopt (β = 1.0)
L = 1 κinf  (β = 1.0, Zk)
L = 2 κopt (β = 2.0)
L = 1 κopt (β = 2.0)
4 6 8 10 16 24 40 80
Chain length N
10−3
10−2
10−1
Witness rate κ(0)(ε = 1; N)
(b) Parity-Split Thermodynamic Dilution (N−1 vs. N−2)
Thm. 4.3 odd UB γ(0) 2 ⋅ 4‖Zj0(0)‖2 2, I/2N ∼ N−1
ED κopt (Xk, Yk, β = 0)
ED κopt (Xk, Yk, β = 1)
Thm. 4.3 even UB γ(0) 2 ⋅ 16α2 max ∼ N−2
ED κinf  (Zk, β = 0)
ED κinf  (Zk, β = 1)
Figure 3: Regenerated Davies ω = 0 witness benchmark and parity-split thermodynamic dilu-
tion (J = 1,h = 1.05,γ(0) = 0.1). (a) Exact N = 10 declared benchmark (j0 = 5, 0-indexed)
matching Section 4.4 and Table 2 verbatim (retiring Version 1’s mismatched Fig. 4), contrast-
ing κ(0) opt (L = 1, 2) with κ(0) inf (L = 1, Zk). (b) Parity-resolved N-scaling at ϵ = 1,L = 1
(j0 = N/2−1): parity-odd κ(0) opt (Xk,Yk) scales as Θ(N−1) below Theorem 4.3(iv)’s β = 0 BdG
upper bound, while parity-even κ(0) inf (Zk) scales as Θ(N−2) below Theorem 4.3(iii)’s uniform-
in-β BdG upper bound (plotted up to N = 80).
at j0 = ⌊N/2⌋ = 5 (0-indexed, i.e., site 6 of 1 ... 10), γ(0) = 0.1, ϵ ∈{1, 2, 3}, β ∈{0.5, 1, 2},
L∈{1, 2}. The minimum cross-parity spectral gap is 2.85×10−4 > 0, confirming that S = Xj0
yields S(0) = 0 identically by Theorem 4.3(i) (explaining Version 1’s κmin ∼ 10−29 as squared
IEEE-754 roundoff). For S = Zj0, our regenerated bounds reproduce Version 1 Section 4.4’s
declared ranges to four significant digits:
κ(0) opt ∈ [1.789 × 10−3, 5.721 × 10−3] (L = 1), κ(0) opt ∈ [4.309 × 10−3, 6.821 × 10−3] (L = 2),
now plotted consistently in Figure 3(a) (retiring Version 1’s 2.4–5× mismatched Figure 4)
together with κ(0) inf , which obeys Theorem 4.2(iv)’s opposite monotonicity: enlarging L =
1 → 2 increases κ(0) opt while decreasing κ(0) inf from [3.475 × 10−4, 2.113 × 10−3] down to [4.238 ×
10−6, 1.030 × 10−3]!
Table 2 and Figure 3(b) exhibit the exact parity-split N-scaling across N ∈{4, 6, 8, 10}
(ED) and N up to 80 (exact N ×N BdG SVD). At β = 0, N ·κ(0) opt approaches the con-
stant 0.100 (0.0984, 0.0992, 0.0995, 0.0997 for N = 4, 6, 8, 10) while N 2 ·κ(0) inf approaches 0.18
(0.1545, 0.1677, 0.1751, 0.1799), confirming Θ(N−1) odd-sector vs. Θ(N−2) even-sector dilu-
tion at both β = 0 and β = 1. Thus, while the ω = 0 commutator witness produces a strictly
positive, certified instantaneous decay floor at any fixed finite N, a single localized coupling
S = Zj0 does not sustain an O(1) witness floor in the N →∞ thermodynamic limit (match-
ing the boundary-bath dilution phenomenon of [6]; recovering an O(1) thermodynamic floor
requires an extensive bath coupling ∑ j∈BZj with |B| = Θ(N)).
5 Formal Verification Boundary, Reproducibility, and Explicit
Non-Claims
Table 3 documents the exact one-to-one mapping between every claim in this manuscript, its
standalonezero-MathlibLean4.36.0machine-checkedendpoints(lean/TFIMInfluenceWitness.lean
and lean/AuditAxioms.lean, 36 audited theorems, -DwarningAsError=true, 0 sorry, 0
native_decide, axioms strictly within [propext, Quot.sound]), its AST-audited zero-float
15

--- Page 16 ---
Table 2: Parity-resolved N-scaling of the Davies ω = 0 witness at J = 1,h = 1.05,γ(0) =
0.1,ϵ = 1,L = 1 (j0 = N/2 − 1, 0-indexed), comparing exact parity-blocked ED against
Theorem 4.3’s Bogoliubov–de Gennes upper bounds UBeven = γ(0) 2 · 16α2 max and UBodd =
γ(0)
2 · 4 ∑ qα2 q.
N ∑ q|αq| αmax κ(0) inf (β = 0) κ(0) inf (β = 1) UBeven κ(0) opt (β = 0) κ(0) opt (β = 1) UBodd
4 0.7788 0.3789 9.654 × 10−3 3.692 × 10−3 1.149 × 10−1 2.461 × 10−2 1.755 × 10−2 4.541 × 10−2
6 0.8428 0.2853 4.659 × 10−3 1.721 × 10−3 6.513 × 10−2 1.654 × 10−2 1.104 × 10−2 3.148 × 10−2
8 0.8412 0.2251 2.736 × 10−3 1.012 × 10−3 4.055 × 10−2 1.244 × 10−2 7.759 × 10−3 2.410 × 10−2
10 0.8259 0.1850 1.799 × 10−3 6.676 × 10−4 2.739 × 10−2 9.968 × 10−3 5.875 × 10−3 1.953 × 10−2
24 0.8341 0.0812 — — 5.272 × 10−3 — — 8.407 × 10−3
80 0.8341 0.0248 — — 4.932 × 10−4 — — 2.580 × 10−3
Python/SymPy tests (src/exact_verify.py, src/ast_zero_float_audit.py, 7/7 pytest
-W error), andthedeterministicnumericalcompanion(scripts/run_benchmarks_and_figures.py).
Explicit Non-Claims and Scope Boundaries.
1. No thermodynamic O(1) floor for a single local coupling: Theorem 4.3 and Table 2 show
that a single-site coupling S = Zj0 produces a strictly positive Davies ω = 0 witness floor
at every finite N, which dilutes to zero as O(N−2) (parity-even Zk, all β ≥ 0) and O(N−1)
(parity-odd Xk,Yk, proved at β = 0 and observed at β = 1).
2. No bulk amplitude-damping Gaussian closure: Theorem 2.1(ii) holds strictly for boundary
amplitude damping (k = 1 or k = N); bulk k > 1 amplitude damping breaks quadratic
closure via Jordan–Wigner strings.
3. No finite-β proof of O(N−1) odd-sector upper bound: Theorem 4.3(iv)’s unitary-invariance
upper bound (29) is proved analytically and in Lean 4 at β = 0; at finite β > 0,
Θ(N−1) scaling in the odd sector is established numerically by parity-blocked ED for
N ∈{4, 6, 8, 10} (while the even-sector O(N−2) bound (28) holds unconditionally for all
β ≥ 0).
4. Analytic vs. discrete Lean boundary: Continuous-timeGrönwallintegration(Theorem4.2(ii)),
trigonometric/hyperbolic open-chain standing-wave quantization (Theorem 4.3(ii)), RK4
ODE propagation, and floating-point ED/BdG eigenproblems are proved analytically or
verified numerically in scripts/run_benchmarks_and_figures.py, whereas all 36 finite-
dimensional rational/complex-matrix algebraic identities, bounds, and counterexamples
are formally checked in Lean 4.36.0.
16

--- Page 17 ---
Table 3: One-to-one formalization boundary and verification matrix for
ARR-2026-483TABVBKH939V3Q Version 2.
Manuscript Result Machine-Checked Lean 4.36.0 (36 Thms) SymPy Zero-Float / Numerical
Scope
Core exact field,
Cauchy–Schwarz,
Rayleigh monotonicity,
Tr(AB) = Tr(BA)
Thms 1–5: cauchy_schwarz_fin, sq_nonneg_
diff, weighted_pair_monotone_lb,
rayleigh_quotient_nested_bounds, mTrace_
mul_comm
Exact algebraic primitives over Q
and Md(Q[i]); zero external
libraries.
Sec. 2: Majorana
covariance closure,
skew-symmetry, Z2 parity
& 1-site Dtr (Thm. 2.1)
Thms 6–13: majorana_dephasing_adjoint_
formula, dephasing_cov_rhs_skew_
symmetric, amp_damp_cov_rhs_skew_
symmetric, tfim_n2_majorana_identities,
tfim_n2_dephasing_cov_closure_exact,
tfim_n2_amp_damp_cov_closure_exact,
parity_preserves_dephasing_and_amp_damp,
parity_even_single_qubit_trace_distance
Suite 1 verifies N = 2, 3 exact
matrix closure in SymPy;
numerical script cross-checks
N = 4 full 16 × 16 GKLS
(< 5 × 10−15) and integrates
N = 80, 24 (Fig. 1, Table 1).
Sec. 3: AICc wall
(Thm. 3.1),
curvature-span &
minimax (Thm. 3.2),
misspecification floor
(Thm. 3.3)
Thms 14–20: aicc_penalty_gap_formula,
aicc_penalty_exact_values, aicc_penalty_
strictly_decreasing, uniform_five_point_
curvature_constant, curvature_fraction_
bound, minimax_constant_exp_
approximation, monotone_
misspecification_floor
Suite 2 verifies symbolic
Taylor/log-curvature expansions in
SymPy; numerical script runs
60-rep power curves on N = 80 &
N = 24 and verifies (a0∆)4
(Fig. 2).
Sec. 4: KMS Dirichlet
identity, parity
decoupling, Z2-odd null,
Witnesses 4.2a/b
(Thms. 4.1–4.2)
Thms 21–28: kmsInner_pos_definite,
omega0_dirichlet_commutator_identity,
full_davies_ge_omega0_floor, parity_
block_decoupling_kms_gram_and_dirichlet,
z2_odd_coupling_zero_diagonal_
projection, tfim_n2_x_coupling_s0_
vanishes_exact, max_rayleigh_does_not_
imply_gronwall_witness, non_invariant_
subspace_breaks_gronwall_witness
Suites 3–4 verify d = 3 complex
KMS identity, Witnesses 4.2a/b,
and N = 2 rational TFIM + BdG
SVD in SymPy. Conditional
Grönwall step (Thm. 4.2(ii)) is
proved analytically in the text.
Sec. 4: Bogoliubov ℓ1/ℓ2,
O(N−2) even & O(N−1)
β = 0 odd dilution,
standing-wave 2/N &
general-L bounds, N = 2
witness (Thm. 4.3,
Ex. 4.4)
Thms 29–36: bogoliubov_l1_sum_rule,
bogoliubov_l2_le_linf_bound, even_
sector_two_mode_commutator_bound,
infinite_temp_universal_commutator_
bound, l1_block_unitary_extremal_bound,
tfim_n2_z_coupling_exact_witness_values,
bdg_paramagnetic_norm_bound, general_L_
pauli_block_cauchy_schwarz_bound
Suite 5 verifies symbolic L = 1
unitarity and 4-mode rational
bounds; numerical script
regenerates N = 10 benchmark
and N ∈{4, 6, 8, 10} ED + N ≤ 80
BdG scaling (Fig. 3, Table 2).
17

--- Page 18 ---
6 Conclusions
We have replaced Version 1’s unpreserved numerical surrogates and flawed witness-envelope
sketch with a unified, self-contained, and formally verified theory of operational influence prox-
ies in the open transverse-field Ising chain. For localized Markovian noise, exact Majorana
covariance closure (Theorem 2.1) eliminates TEBD/MCWF sampling uncertainty and proves
why post–light-cone one-site trace distances exhibit ballistic attenuation with coherent open-
boundary reflection upticks. For parametric floor testing, exact small-sample AICc penalties
(Theorem 3.1), the (a0∆)4 curvature-span collinearity law (Theorem 3.2), and the monotone-
model misspecification floor (Theorem 3.3) establish that narrow-n model selection is governed
by dimensionless decay span and goodness-of-fit rather than octave ratio alone. Finally, for the
secular Davies ω = 0 witness, separating κsup from κinf with explicit counterexamples (The-
orem 4.2), proving Z2-parity selection and Bogoliubov-fermion dilution (Theorem 4.3), and
regenerating the N = 10 benchmark and N-scaling from scratch clarify both when a controlled
finite-N witness floor exists and why a single local bath coupling dilutes as O(N−1)/O(N−2)
with system size.
Data and Code Availability. The standalone Lean 4.36.0 formalization, AST-audited
zero-float Python/SymPy suite, reproducible numerical benchmark and figure generator, and
this manuscript are archived under the MIT license (manuscript CC-BY-4.0, data CC0-1.0)
at https://github.com/lluiseriksson/tfim-influence-proxies-v2 (release tag v1.0.2)
and https://airr.science/papers/ARR-2026-483TABVBKH939V3Q/.
References
[1] Elliott H. Lieb and Derek W. Robinson. The finite group velocity of quantum spin systems.
Communications in Mathematical Physics, 28(3):251–257, 1972.
[2] E. Brian Davies. Markovian master equations. Communications in Mathematical Physics,
39(2):91–110, 1974.
[3] Herbert Spohn. Entropy production for quantum dynamical semigroups. Journal of Math-
ematical Physics, 19(5):1227–1230, 1978.
[4] Heinz-Peter Breuer and Francesco Petruccione. The Theory of Open Quantum Systems.
Oxford University Press, Oxford, 2002.
[5] Lluis Eriksson. The Heisenberg cut as a resource boundary: Exact evanescent
rate inheritance, parity-resolved coherence maintenance, and causal-window diagnos-
tics, 2026. AIRR.SCIENCE Record ARR-2025-1Q29S482V08T1VV0, https://airr.
science/papers/ARR-2025-1Q29S482V08T1VV0/.
[6] Lluis Eriksson. Stress testing the rate inheritance principle: Exact strict-secular
Davies envelopes, Bogoliubov 1/n dilution, and linearized coherence resource hori-
zons, 2026. AIRR.SCIENCE Record ARR-2025-1D8QJ84MY09CNBJ8, https://airr.
science/papers/ARR-2025-1D8QJ84MY09CNBJ8/.
[7] Lluis Eriksson. Finite-dimensional Davies interface lemmas: Exact weighted commu-
tator Dirichlet forms, KMS–BKM coherence-rate bridge, and TFIM witness diagnos-
tics, 2026. AIRR.SCIENCE Record ARR-2026-79JR2RMHHP93RVAD, https://airr.
science/papers/ARR-2026-79JR2RMHHP93RVAD/.
18

--- Page 19 ---
[8] Lluis Eriksson. RIP-U and the ω = 0 obstruction in Davies dynamics: Upper en-
velopes, multi-channel Dirichlet floors, nonlinear two-level bounds, and falsification proto-
cols, 2026. AIRR.SCIENCE Record ARR-2026-53WA9C4RB39JRRXF, https://airr.
science/papers/ARR-2026-53WA9C4RB39JRRXF/.
[9] Lluis Eriksson. Geometric Markov bounds and rate inheritance modulo fixed
points: A scalar entropic interface from static locality to Davies dynamics, 2026.
AIRR.SCIENCE Record ARR-2026-1HR3DENYAZ9S8VCR, https://airr.science/
papers/ARR-2026-1HR3DENYAZ9S8VCR/.
[10] Lluis Eriksson. Refix-path Bell transport on IBM quantum hardware: High-resolution
replication, comparative geometry dependence, and stress tests of a static–dynamic link,
2026. AIRR.SCIENCERecordARR-2025-42P63ZKJP39JK98S, https://airr.science/
papers/ARR-2025-42P63ZKJP39JK98S/.
[11] Elliott Lieb, Theodore Schultz, and Daniel Mattis. Two soluble models of an antiferro-
magnetic chain. Annals of Physics, 16(3):407–466, 1961.
[12] Viktor Eisler. Crossover between ballistic and diffusive transport: the quantum exclusion
process. Journal of Statistical Mechanics: Theory and Experiment, 2011(06):P06007, 2011.
[13] Tomaž Prosen. Third quantization: a general method to solve master equations for
quadratic open Fermi systems. New Journal of Physics, 10(4):043026, 2008.
[14] Clifford M. Hurvich and Chih-Ling Tsai. Regression and time series model selection in
small samples. Biometrika, 76(2):297–307, 1989.
[15] Kenneth P. Burnham and David R. Anderson. Model Selection and Multimodel Inference:
A Practical Information-Theoretic Approach. Springer, New York, 2nd edition, 2002.
19
