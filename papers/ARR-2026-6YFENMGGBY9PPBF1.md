# Many-Body Filling Turns Soft Spectral Leakage into a Maintenance Floor: Exact Filled-SSH Sum Rules, Trajectory Block-Diagonality, and an Interaction-Stable Obstruction

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/](https://airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/ARR-2026-6YFENMGGBY9PPBF1-v2.pdf](https://airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/ARR-2026-6YFENMGGBY9PPBF1-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6YFENMGGBY9PPBF1` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, Su-Schrieffer-Heeger model, many-body filling, Davies generator, soft spectral filtering, quantum memory maintenance, spectral flow
- **AIRR-RATING-1.4 Screening:** 3.95/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266yfenmggby9ppbf1.v2](https://n2t.net/ark:/77985/a1arr20266yfenmggby9ppbf1.v2)

## How to Cite

> Lluis Eriksson (2026). Many-Body Filling Turns Soft Spectral Leakage into a Maintenance Floor: Exact Filled-SSH Sum Rules, Trajectory Block-Diagonality, and an Interaction-Stable Obstruction. AIRR.SCIENCE, ARR-2026-6YFENMGGBY9PPBF1 (v2). https://airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/

```bibtex
@article{arr_2026_6yfenmggby9ppbf1,
  author  = {Lluis Eriksson},
  title   = {{Many-Body Filling Turns Soft Spectral Leakage into a Maintenance Floor: Exact Filled-SSH Sum Rules, Trajectory Block-Diagonality, and an Interaction-Stable Obstruction}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6YFENMGGBY9PPBF1 (v2)},
  url     = {https://airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/},
}
```

## Abstract

Soft spectral filtering has a qualitatively more severe effect at finite many-body filling than in a dilute single-particle edge-mode code. We study two identical odd Su-Schrieffer-Heeger (SSH) rails of 2l+1 sites, fill every negative-energy orbital on each rail, and encode one additional fermion in the zero mode of either rail. The resulting two-dimensional code has fixed total fermion number 2l+1, uniform parity, and physical coherence. For a boundary transfer S_x = a_{1,x}^dagger a_{0,x} at an A-sublattice site x with zero-mode weight w_x, the desired logical Davies line has squared matrix element w_x^2. We prove the exact filled-SSH single-direction leakage identity W_leak^{filled}(x) = (1 + 2w_x - 3w_x^2)/4, and for the Hermitian boundary coupling A_x = S_x + S_x^dagger, the exact reverse-channel weight W_rev(x) = (1 - w_x)^2/4 and total unweighted outward leakage W_leak^{Herm}(x) = (1 - w_x^2)/2. At the far boundary x = A_l, w_{l,far} = Theta(zeta^{2l}) (zeta = t_1/t_2 < 1, m = -log zeta), so the logical line scales as Theta(zeta^{4l}) while the summed particle-hole leakage tends to 1/4 (single direction) and 1/2 (Hermitian coupling), contrasting sharply with the dilute identity w_x(1-w_x) = Theta(zeta^{2l}). Under the explicit logical detuning window |delta| < (t_2 - t_1)/2, we prove that the code subspace is spectrally isolated with a 2|delta| buffer across every rail-number sector and that every active leakage Bohr frequency stays separated from +-delta by at least (t_2 - t_1) - 2|delta| > 0. Consequently, ad_{H_l}-equivariance of the full secular Davies generator -- retaining the Lamb-shift Hamiltonian H_{LS,l} -- forces exact trajectory block-diagonality P_L T_t^{(l)}(rho_l) Q_L = 0 for all t >= 0 without requiring global PBP + QBQ invariance (which fails on QBQ for l >= 3). For a soft filter with off-target tail epsilon_l = exp[-q l + o(l)], q in [0, infinity], the bounded-latency exact-refresh power under a fresh-target-cell ledger obeys lim_{l->infty} -(1/l) log P_{l,tau} = min{4m, q}. A width-independent tail (liminf_{l->infty} epsilon_l > 0, a special case of q = 0) produces a strictly positive width-independent maintenance floor, while any epsilon_l > 0 makes the rapid-refresh limit tau -> 0 logarithmically singular at each fixed width. For arbitrary interacting number-conserving rails, we prove the exact static identity W_leak^{int} = n_{e,l} v_{g,l} - |alpha_l|^4, a dimension-independent local spectral-window lemma trapping a fixed fraction of that weight in a width-independent symmetrized Bohr-frequency window using only a local commutator norm, and conditional perturbative persistence under uniformly gapped quasi-local spectral-flow inputs (G1), (G2), (G4) (with endpoint decay (G3) proved unconditionally) and |delta| < Delta_*/2. Reproducible exact diagonalization up to l = 6, full-Fock Davies trajectory checks, an AST-audited zero-float SymPy verifier, and a standalone zero-Mathlib Lean 4.36.0 formalization of 22 core theorems accompany this revision at https://github.com/lluiseriksson/many-body-filling-soft-spectral-leakage-v2 (tag v1.0.1).

## Full Text

--- Page 1 ---
Many-Body Filling Turns Soft Spectral Leakage into a
Maintenance Floor:
Exact Filled-SSH Sum Rules, Trajectory Block-Diagonality, and an Interaction-Stable
Obstruction
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
6 December 2026
Canonical AIRR record (v2): https://airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/
Verification repository (MIT, tag v1.0.1):
https://github.com/lluiseriksson/many-body-filling-soft-spectral-leakage-v2
Abstract
Soft spectral filtering has a qualitatively more severe effect at finite many-body filling than in a
dilute single-particle edge-mode code. We study two identical odd Su–Schrieffer–Heeger (SSH) rails of
2ℓ + 1 sites, fill every negative-energy orbital on each rail, and encode one additional fermion in the
zero mode of either rail. The resulting two-dimensional code has fixed total fermion number 2ℓ + 1,
uniform parity, and physical coherence. For a boundary transfer Sx = a† 1,xa0,x at an A-sublattice site x
with zero-mode weight wx, the desired logical Davies line has squared matrix element w2 x. We prove
the exact filled-SSH single-direction leakage identity
W filled leak (x) = 1 + 2wx − 3w2 x 4 ,
and, for the Hermitian boundary coupling Ax = Sx + S† x, the exact reverse-channel weight Wrev(x) =
(1 −wx)2/4 and total unweighted outward leakage W Herm leak (x) = (1 −w2 x)/2. At the far boundary
x = Aℓ, wℓ,far = Θ(ζ2ℓ) (ζ = t1/t2 < 1, m = − log ζ), so the logical line scales as Θ(ζ4ℓ) while the
summed particle–hole leakage tends to 1/4 (single direction) and 1/2 (Hermitian coupling), contrasting
sharply with the dilute identity wx(1 −wx) = Θ(ζ2ℓ).
Under the explicit logical detuning window |δ|< (t2 −t1)/2, we prove that the code subspace is
spectrally isolated with a 2|δ| buffer across every rail-number sector and that every active leakage Bohr
frequency stays separated from ±δ by at least (t2 −t1) − 2|δ|> 0. Consequently, adHℓ -equivariance of
the full secular Davies generator—retaining the Lamb-shift Hamiltonian HLS,ℓ—forces exact trajectory
block-diagonality PLT (ℓ) t (ρℓ)QL = 0 for all t ≥ 0 without requiring global PBP ⊕QBQ invariance
(which we show fails on QBQ for ℓ ≥ 3). For a soft filter with off-target tail ϵℓ = exp[−qℓ + o(ℓ)],
q∈ [0,∞], the bounded-latency exact-refresh power under a fresh-target-cell ledger obeys
lim
ℓ→∞
−1 ℓ log Pℓ,τ = min{4m,q}.
A width-independent tail (lim infℓ→∞ϵℓ > 0, a special case of q = 0) produces a strictly positive
width-independent maintenance floor rather than halving the membrane exponent, while any ϵℓ > 0
makes the rapid-refresh limit τ ↓ 0 logarithmically singular at each fixed width.
The floor is not a free-fermion artifact. For arbitrary interacting number-conserving rails, we prove
the exact static identity W int leak = ne,ℓvg,ℓ−|αℓ|4, showing that uniform finite local filling and remote edge
indistinguishability force a positive static leakage floor. A dimension-independent local spectral-window
lemma then traps a fixed fraction of that weight inside a width-independent symmetrized Bohr-frequency
window using only a local commutator norm, yielding an interaction-stable Davies outward leakage rate
bound for every logical state. Conditionally on standard uniformly gapped quasi-local spectral-flow
inputs (G1), (G2), and (G4) (with endpoint decay (G3) proved unconditionally) and the detuning
window |δ|< ∆∗/2, we prove persistence of the static leakage floor and Davies rate lower bound in a
perturbative neighborhood of the free filled-SSH endpoint. Reproducible exact diagonalization up to
ℓ = 6, full-Fock Davies trajectory checks, an AST-audited zero-float SymPy verifier, and a standalone
zero-Mathlib Lean 4.36.0 formalization of 22 core theorems accompany this revision.
1
AIRR.SCIENCE  ·  ARR-2026-6YFENMGGBY9PPBF1 v2  [Quantum Physics]  6 Dec 2026

--- Page 2 ---
1 Result, Novelty Boundary, and Revision Summary
The distinction between a dilute single-particle edge-mode code and a half-filled many-body topological
code is easy to miss. In a one-particle sector, a boundary annihilation operator a0,x acting at the far
boundary must first locate the exponentially localized edge fermion before any final state is selected; this
supplies one factor of wx = Θ(ζ2ℓ) to the total norm ∥Sx|0L⟩∥2 and keeps even the summed nonlogical
leakage exponentially small, W dilute leak (x) = wx(1−wx) = Θ(ζ2ℓ). At finite filling, the same local operator can
annihilate a particle from the filled negative-energy Fermi sea and create a particle–hole excitation with order-
oneweight. Selectingthedesiredzeromodeonbothrailsremainsdoublysuppressed, Wlog(x) = w2 x = Θ(ζ4ℓ),
whereas leaking into the orthogonal many-body continuum becomes an O(1) process.
This paper establishes the following rigorous chain:
chiral projector identity =⇒ exact filled-SSH & Hermitian sum rules (Wleak → 1 4 , W Herm leak → 1 2 ),
|δ|< t2 −t1 2 & adHℓ -equivariance =⇒ trajectory block-diagonality (retaining HLS,ℓ),
soft tail ϵℓ = e−qℓ+o(ℓ) =⇒ lim ℓ→∞ − 1 ℓ log Pℓ,τ = min{4m,q} (floor if lim inf ϵℓ > 0),
finite filling + |αℓ|→ 0 =⇒ interacting static floor W int leak = ne,ℓvg,ℓ −|αℓ|4,
static floor + local commutator =⇒ Bohr-window Davies floor & conditional flow persistence.
Relation to prior work and novelty boundary. The nonanalyticity of von Neumann entropy at
rank-deficient states is standard and is treated systematically by Grace and Guha [1]. Davies generators,
KMS detailed balance, and Spohn entropy production are classical [2, 3]. The SSH chain [4], half-filled
SSH ladders, and operational entanglement of filled edge states have been studied by Monkman and
Sirker [5]; we do not claim that finite filling or SSH edge physics is new. A companion study [6] converts
first-order support leakage into a rapid-maintenance singularity and establishes the dilute SSH exponent
law min{4m, 2m + q}. Autonomous quantum error correction bounds [7] and coherence-keeping work
analyses [8] address engineered correction rates and coherence work costs rather than the filled-background
line–continuum sum rule proved here.
The new contributions are specifically: (i) the exact filled-SSH and Hermitian boundary-transfer sum
rules (Theorem 3.1 and Corollary 3.2); (ii) the explicit detuning-window spectral isolation and adHℓ -
equivariance trajectory block-diagonality proof incorporating the full Davies Lamb shift (Lemmas 2.2
and 5.2); (iii) the bounded-latency refresh-power exponent collapse from min{4m, 2m + q} to min{4m,q}
(Theorem 5.7); and (iv) the exact interacting occupation–leakage identity together with the dimension-
independent local spectral-window obstruction and its conditional perturbative persistence (Theorems 6.1,
7.2, and 8.2). We explicitly do not claim a microscopic weak-coupling Davies limit uniform in ℓ, an
autonomous work-only controller lower bound, an interacting fixed-latency power exponent, or a nonper-
turbative phase-wide persistence theorem.
Summary of v2 improvements. Relative to v1, this revision resolves every technical gap identified in
archival review:
1. The unverified global PBP ⊕QBQ invariance postulate of v1 (which we explicitly demonstrate fails
on QBQ for filled SSH at ℓ≥ 3) is completely eliminated and replaced by an unconditional proof of
trajectory block-diagonality from adHℓ -equivariance and the explicit detuning window |δ|< (t2 −t1)/2
(Lemmas 2.2 and 5.2).
2. The Davies Lamb-shift Hamiltonian HLS,ℓ is retained throughout Section 5; we prove that HLS,ℓ
is block-diagonal in PL ⊕QL, diagonal in {|0L⟩,|1L⟩} (scalar when δ = 0), cancels identically in
Lℓ −L(0) ℓ , and leaves the exact-filter free energy F (ηℓ(τ)) invariant, eliminating any need to bound
supω|Sℓ(ω)|.
3. Theorem 4.1 explicitly includes the orthogonal reverse-transfer leakage channels S† x|0L⟩ and Sx|1L⟩
(weight (1 −wx)2/4 each, yielding total Hermitian leakage (1 −w2 x)/2 → 1/2) and proves exact
vanishing of the coherence cross-term via rail-number sector disjointness.
4. Lemma 5.6 and Theorem 5.7 explicitly state uniform target faithfulness and non-stationarity (including
the δ = 0 condition [ρL,σ(L) x ] ̸= 0), cover q∈ [0,∞], and establish the width-independent floor for all
lim infℓϵℓ > 0 via small τ0 without requiring small tail amplitude.
2

--- Page 3 ---
5. Lemma 7.1 and Theorem 7.2 are formulated directly in terms of Bohr frequencies on a symmetrized
window covering every logical state ρℓ = PLρℓPL; Theorem 8.2 notes exact constancy δℓ(s) = ∆1 −∆0
for identical rails and calibrates its claim strictly to static and Davies-rate persistence in a perturbative
neighborhood of the free endpoint.
6. All analytical cores, exact Fock checks, and interacting exact-diagonalization diagnostics up to ℓ = 6
are archived in a public MIT repository (v1.0.1) with standalone Lean 4.36.0 proofs, an AST-audited
zero-float SymPy verifier, and a warning-free pytest suite.
2 Odd SSH Rails at Half Filling and Spectral Isolation
2.1 Single-particle geometry and chiral diagonal splitting
An odd SSH rail [4] has 2ℓ+1 sites A0,B0,A1,B1,...,Bℓ−1,Aℓ. Subtracting an irrelevant uniform chemical
potential, its single-particle Hamiltonian is
hℓ =
ℓ−1∑
j=0
(
t1|Aj⟩⟨Bj| + t2|Aj+1⟩⟨Bj| + h.c.
)
, 0 <t1 <t2. (1)
Set ζ := t1/t2 ∈ (0, 1), m := − log ζ > 0, and bulk gap parameter ∆gap := t2 −t1 > 0. Chiral symmetry is
implemented by the unitary involution
Γ|Aj⟩ = |Aj⟩, Γ|Bj⟩ = −|Bj⟩, ΓhℓΓ = −hℓ. (2)
The spectrum of hℓ consists of a unique zero mode |ψ⟩ and ℓ chiral-conjugate pairs {±εk}ℓ k=1 satisfying
∆gap = t2 −t1 <ε1 <ε2 <···<εℓ <t1 + t2. (3)
The unique normalized zero mode is supported strictly on the A sublattice:
|ψ⟩ = Nℓ
ℓ∑
j=0
(−ζ)j|Aj⟩, N 2 ℓ = 1 −ζ2 1 −ζ2ℓ+2 . (4)
For any site x, define its zero-mode weight wx := |⟨x|ψ⟩|2. Let Π0 := |ψ⟩⟨ψ| and let Π± denote the spectral
projectors of hℓ onto its positive and negative eigenvalues.
Lemma 2.1 (Chiral diagonal splitting). For every A-sublattice site x,
⟨x|Π−|x⟩ = ⟨x|Π+|x⟩ = 1 −wx 2 .
Proof. Since ΓhℓΓ = −hℓ and Γ† = Γ = Γ−1, functional calculus gives ΓΠ+Γ = Π−. Because Γ|x⟩ = |x⟩ for
every A-sublattice site x, we obtain ⟨x|Π−|x⟩ = ⟨x|ΓΠ+Γ|x⟩ = ⟨x|Π+|x⟩. Completeness Π− + Π+ + Π0 = I
gives ⟨x|Π−|x⟩ + ⟨x|Π+|x⟩ = 1 −wx, proving the claim.
At the far boundary x = Aℓ, the zero-mode weight satisfies the exact formula and two-sided bounds
(machine-checked over Q in Lean 4, thm_far_weight_bounds):
wℓ,far = (1 −ζ2)ζ2ℓ 1 −ζ2ℓ+2 , (1 −ζ2)ζ2ℓ ≤wℓ,far ≤ζ2ℓ. (5)
2.2 Filled rails, fixed-number code, and detuning-window isolation
Let f† 0 and f† k,± (k = 1,...,ℓ) be the canonical fermionic creation operators for the zero mode and the
±εk orbitals of a single rail. Define the half-filled negative-sea Slater determinant |gℓ⟩ := ∏ℓ k=1 f† k,−|vac⟩
(particle number ℓ) and the occupied-zero-mode state |eℓ⟩ := f† 0 |gℓ⟩ (particle number ℓ + 1). By Lemma 2.1,
for every A-sublattice site x,
⟨gℓ|nx|gℓ⟩ = 1 −wx 2 , ⟨eℓ|nx|eℓ⟩ = 1 + wx 2 , ⟨gℓ|ax|eℓ⟩ = ψx. (6)
3

--- Page 4 ---
Take two identical rails (r∈{0, 1}) combined via the fermionic graded tensor product (Appendix A),
with rail-number offsets ∆0N0 + ∆1N1:
Hℓ = H(0) ℓ,0 + H(0) ℓ,1 + ∆0N0 + ∆1N1, (7)
where H(0) ℓ,r = ∑ kεk(f† r,k,+fr,k,+ −f† r,k,−fr,k,−) is the second-quantized single-rail SSH Hamiltonian. We
restrict to the fixed total-number sector N = N0 + N1 = 2ℓ + 1 and define the two-dimensional logical code
subspace HL = PLHℓ by
|0L⟩ := |eℓ⟩0 ⊗|gℓ⟩1, |1L⟩ := |gℓ⟩0 ⊗|eℓ⟩1, PL := |0L⟩⟨0L| + |1L⟩⟨1L|, QL := I−PL. (8)
Both code states lie in the same total-number sector 2ℓ+1 and have identical fermion parity, so superpositions
α|0L⟩ + β|1L⟩ are physical. Their energies are
E0,L = C0, E1,L = C0 + δ, δ := ∆1 − ∆0, (9)
where C0 := −2 ∑ℓ k=1 εk + (ℓ + 1)∆0 + ℓ∆1. At corresponding boundary sites x (primarily x = Aℓ), define
the even, total-number-conserving boundary transfer and its Hermitian coupling:
Sx := a† 1,xa0,x, Ax := Sx + S† x. (10)
Because Hℓ commutes with both rail numbers N0 and N1, every eigenstate of Hℓ in the (2ℓ + 1)-particle
sector lies in a definite rail-number sector (N0,N1) = (ℓ + 1 −m,ℓ + m) (m∈ Z), with |0L⟩ in m = 0 and
|1L⟩ in m = 1.
Lemma 2.2 (Detuning-window spectral isolation and Bohr-frequency gap). Assume the logical detuning
satisfies
|δ|< ∆gap
2 = t2 −t1 2 . (11)
Then, uniformly for every width ℓ≥ 1:
(a) Spectral isolation with 2|δ| buffer: Every energy eigenstate |ϕ⟩∈QLHℓ in the (2ℓ + 1)-particle
sector satisfies
Eϕ > max{E0,L −δ, E0,L, E1,L, E1,L + δ}. (12)
In particular, PL is a sum of complete spectral projections of Hℓ, and no eigenstate in QLHℓ lies at
energy Ea ± ∆ for any a∈{0L, 1L} and ∆ ∈{0, +δ,−δ}.
(b) Uniform Bohr-frequency separation: Let Ωout leak,ℓ be the set of all active outward PL → QL
Bohr frequencies ω = Ea −Eϕ of Ax = Sx + S† x (a ∈{0L, 1L}, |ϕ⟩∈ QLHℓ), and set Ωleak,ℓ :=
Ωout leak,ℓ ∪ (−Ωout leak,ℓ). Every ω∈ Ωleak,ℓ satisfies
min
{
|ω−δ|, |ω + δ|
}
≥ ∆gap − 2|δ|> 0, |ω|≤ Ωmax := |δ| + 2(t1 + t2). (13)
Consequently, for ω ∈ {+δ,−δ} the Bohr jump operators of Ax satisfy QLAℓ,±δPL = 0 and
PLAℓ,±δQL = 0.
Proof. Shift energies by C0 so that E0,L −C0 = 0, E1,L −C0 = δ, and the four forbidden relative energies
are {−δ, 0,δ, 2δ}, bounded above by M(δ) := max{2δ,−δ}≤ 2|δ|< ∆gap <ε1.
Part (a). Consider any eigenstate |ϕ⟩∈QLHℓ in rail-number sector (N0,N1) = (ℓ + 1 −m,ℓ + m):
• m = 0, |ϕ⟩̸= |0L⟩: creating at least one excitation above |eℓ⟩0 ⊗|gℓ⟩1 costs at least ε1, so Eϕ−C0 ≥
ε1 > ∆gap >M(δ).
• m = 1, |ϕ⟩̸= |1L⟩: similarly Eϕ −C0 ≥δ + ε1 >δ + ∆gap. For δ≥ 0, δ + ∆gap > 2δ = M(δ) since
δ < ∆gap; for δ < 0, δ + ∆gap >−δ = M(δ) since −2δ < ∆gap.
• m≥ 2: rail 0 has ℓ + 1 −m≤ℓ− 1 particles (at least m− 1 holes in the negative sea) and rail 1 has
ℓ+m≥ℓ+ 2 particles (at least m−1 particles in the positive band), so Eϕ−C0 ≥mδ + 2(m−1)ε1 >
mδ + 2(m− 1)∆gap. If δ≥ 0, (m− 2)δ + 2(m− 1)∆gap > 0, giving Eϕ −C0 > 2δ = M(δ). If δ < 0,
using −2δ < ∆gap gives 2(Eϕ −C0 − (−δ)) > (m + 1)(∆gap + 2δ) + (3m− 5)∆gap > 0 for all m≥ 2.
4

--- Page 5 ---
• m ≤−1: put p := −m ≥ 1, so (N0,N1) = (ℓ + 1 + p,ℓ−p). Rail 0 has at least p positive-band
particles and rail 1 has at least p negative-sea holes, hence Eϕ −C0 ≥ p(2ε1 −δ) > p(2∆gap −δ).
If δ ≤ 0, p(2∆gap −δ) − (−δ) = 2p∆gap + (p− 1)(−δ) > 0. If δ > 0, using 2δ < ∆gap gives
2(Eϕ −C0 − 2δ) > (p + 2)(∆gap − 2δ) + (3p− 2)∆gap > 0 for all p≥ 1.
Thus Eϕ −C0 >M(δ) in every sector, proving (12).
Part (b). Expanding Sx|0L⟩, S† x|0L⟩, S† x|1L⟩, and Sx|1L⟩ in the eigenmode basis (Appendix B), every
active outward PL →QL transition has Bohr frequency ω = Einit −Efinal of the form
ω = sδ−Eexc, s∈{+1,−1}, Eexc ∈{εk, εk + εk′ : 1 ≤k,k′≤ℓ}.
Since ∆gap < Eexc < 2(t1 + t2), we have |ω|≤|δ| + 2(t1 + t2) = Ωmax. Moreover, |ω−sδ| = Eexc >
∆gap > ∆gap − 2|δ|, while |ω + sδ| = |2sδ−Eexc|≥ Eexc − 2|δ| > ∆gap − 2|δ| > 0. By symmetry of
{+δ,−δ} under negation, the same bound holds for every incoming frequency −ω ∈−Ωout leak,ℓ. Since
A† ℓ,ω = Aℓ,−ω for Hermitian Ax, no active PL ↔QL transition occurs at ω = ±δ, so QLAℓ,±δPL = 0 and
PLAℓ,±δQL = (QLAℓ,∓δPL)† = 0.
Remark 2.3 (Necessity of the detuning window). If |δ|∈ [(t2 −t1)/2,t1 + t2], then the active reverse-channel
leakage frequencies ±(δ−εk −εk′) or single-band frequencies ±(δ−εk) can collide with ∓δ (as 2|δ| enters
the excitation band), violating frequency separation; for |δ|≥t2 −t1, states in QL (such as the ground
state of (ℓ + 2,ℓ− 1) at E0,L + 2ε1 −δ) can cross E0,L or E1,L. Condition (11) simultaneously rules
out both obstructions across all ℓ ≥ 1. All rational sector and Bohr-gap inequalities in Lemma 2.2 are
machine-checked in Lean 4.36.0 (thm_sector_m0_isolated through thm_bohr_frequency_gap).
3 Exact Many-Body Leakage Sum Rules
Theorem 3.1 (Filled-SSH transfer sum rule). For a single-direction transfer Sx = a† 1,xa0,x at any
A-sublattice site x,
Wlog(x) := |⟨1L|Sx|0L⟩|2 = w2 x, (14)
Wtot(x) := ∥Sx|0L⟩∥2 = (1 + wx)2 4 , (15)
W filled leak (x) := ∥QLSx|0L⟩∥2 = 1 + 2wx − 3w2 x 4 . (16)
The conjugate transfer S† x acting on |1L⟩ obeys the identical formulas.
Proof. Factorization across the graded tensor product (Appendix A) and (6) give
|⟨1L|Sx|0L⟩| = |⟨gℓ|ax|eℓ⟩⟨eℓ|a† x|gℓ⟩| = |ψx|2 = wx,
yielding (14). Next, on the two-rail Fock space, S† xSx = a† 0,xa1,xa† 1,xa0,x = n0,x(1 −n1,x) (the even operator
n1,x commutes with a0,x). Evaluating in |0L⟩ = |eℓ⟩0 ⊗|gℓ⟩1 via (6) gives
∥Sx|0L⟩∥2 = ⟨eℓ|nx|eℓ⟩⟨gℓ|(1 −nx)|gℓ⟩ =
(1 + wx
2
)(
1 − 1 −wx
2
)
= (1 + wx)2
4 .
Because Sx|0L⟩ lies in rail-number sector (ℓ,ℓ + 1), which is orthogonal to |0L⟩, we have PLSx|0L⟩ =
|1L⟩⟨1L|Sx|0L⟩, and subtracting Wlog(x) yields (16). Rail-exchange symmetry yields the identical identities
for S† x|1L⟩.
As derived in Appendix B, the single-direction leakage W filled leak (x) decomposes into three mutually
orthogonal particle–hole channels:
Process in QLSx|0L⟩ Summed squared weight
zero mode (rail 0) → positive band (rail 1) wx(1 −wx)/2
negative band (rail 0) → zero mode (rail 1) wx(1 −wx)/2
negative band (rail 0) → positive band (rail 1) (1 −wx)2/4
The third row is the finite-density sea-to-band channel absent in the dilute one-particle code.
5

--- Page 6 ---
Corollary 3.2 (Reverse transfer and Hermitian boundary coupling). For the reverse transfer S† x on |0L⟩
(into the orthogonal rail-number sector (ℓ+2,ℓ−1) ⊂QLHℓ) and the full Hermitian coupling Ax = Sx +S† x,
Wrev(x) := ∥S† x|0L⟩∥2 = (1 −wx)2 4 , (17)
W Herm leak (x) := ∥QLAx|0L⟩∥2 = W filled leak (x) + Wrev(x) = 1 −w2 x 2 . (18)
The identical values hold for Sx|1L⟩ and QLAx|1L⟩. At the far boundary x = Aℓ,
Wlog(Aℓ) = Θ(ζ4ℓ), W filled leak (Aℓ) = 1 4 + O(ζ2ℓ), W Herm leak (Aℓ) = 1 2 −O(ζ4ℓ).
In particular, W filled leak (Aℓ) ≥ 1/4 whenever wℓ,far ≤ 2/3, and W Herm leak (Aℓ) ≥ 3/8 whenever wℓ,far ≤ 1/2.
Proof. Since SxS† x = a† 1,xa0,xa† 0,xa1,x = (1 −n0,x)n1,x, evaluating in |0L⟩ via (6) gives ∥S† x|0L⟩∥2 =
1−wx
2 · 1−wx 2 = (1−wx )2 4 . Because Sx|0L⟩∈Hℓ,ℓ+1 and S† x|0L⟩∈Hℓ+2,ℓ−1 occupy orthogonal rail-number
sectors (and PLHℓ+2,ℓ−1 = 0), we have QLAx|0L⟩ = QLSx|0L⟩⊕S† x|0L⟩, so ∥QLAx|0L⟩∥2 = 1+2wx −3w2 x 4 +
1−2wx +w2 x
4 = 1−w2 x 2 . Substitution of (5) yields the far-boundary asymptotics.
Remark 3.3 (Dilute versus filled). In the one-particle dual-rail code [6], completeness yields W dilute leak (x) =
wx(1 −wx). Filling the negative band adds (1 −wx)2/4 in the forward channel and another (1 −wx)2/4 in
the reverse Hermitian channel, lifting the remote leakage from Θ(ζ2ℓ) to Θ(1) (Figure 1(a)).
4 Davies Rates Under a Soft Spectral Filter
Couple the Hermitian boundary operator Ax = Sx + S† x at x = Aℓ weakly to a thermal reservoir at inverse
temperature β = (kBT )−1 > 0, assuming the detuning window (11), |δ|< ∆gap/2. At each fixed width ℓ,
the secular Davies generator [2] takes the standard GKLS form
Lℓ(X) = −i
[
Hℓ + HLS,ℓ, X
]
+ Dℓ(X), (19)
where the Bohr-frequency jump operators Aℓ,ω := ∑ E′−E=ω ΠEAxΠE′ satisfy [Hℓ,Aℓ,ω] = −ωAℓ,ω and
A† ℓ,ω = Aℓ,−ω, the Lamb-shift Hamiltonian is
HLS,ℓ =
∑
ω
Sℓ(ω) A† ℓ,ωAℓ,ω, Sℓ(ω) ∈ R, (20)
and the dissipative generator is
Dℓ(X) =
∑
ω
Gℓ(ω)
(
Aℓ,ωXA† ℓ,ω − 1 2 {A† ℓ,ωAℓ,ω, X} ) , (21)
with nonnegative reservoir spectral weights Gℓ(ω) ≥ 0 obeying KMS detailed balance Gℓ(−ω) = e−βωGℓ(ω)
and a uniform upper bound supℓ,ωGℓ(ω) ≤Gmax <∞.
By Lemma 2.2(b), the logical Bohr frequencies Ωlog := {+δ,−δ} are uniformly separated from the set
Ωleak,ℓ of all active PL ↔QL leakage frequencies, and Ωleak,ℓ ⊂ [−Ωmax, Ωmax]. We impose the explicit
soft-filter envelope: there exist width-independent constants 0 <g−≤g+, 0 <c−≤c+, and a tail sequence
0 ≤ϵℓ ≤ 1 such that
g−≤Gℓ(±δ) ≤g+, (22)
c−ϵℓ ≤Gℓ(ω) ≤c+ϵℓ ∀ω∈ Ωleak,ℓ. (23)
(Because Ωleak,ℓ ⊂ [−Ωmax, Ωmax] issymmetricundernegation, KMSdetailedbalance e−βΩmax ≤Gℓ(ω)/Gℓ(−ω) ≤
eβΩmax automatically propagates a two-sided envelope from Ωout leak,ℓ to all of Ωleak,ℓ by adjusting c±.)
Theorem 4.1 (Davies line–continuum separation). Assume |δ|< (t2−t1)/2 and the soft-filter envelope (22)–
(23). For any logical state ρℓ = PLρℓPL, define its logical transition rate and total outward leakage rate
by
aℓ,log :=
∑
ω∈{±δ}
Gℓ(ω) Tr[PLA† ℓ,ωPLAℓ,ωρℓ], aℓ,leak := Tr[QLLℓ(ρℓ)].
6

--- Page 7 ---
2 4 6 8 10 12
Rail half-width ℓ
10−10
10−8
10−6
10−4
10−2
100
Remote transfer weight
(a) Exact remote weights (ζ = 0.37)
Filled Ax: (1 − w2)/2 → 1/2
Filled Sx: (1 + 2w − 3w2)/4 → 1/4
Dilute Sx: w(1 − w)
Logical line: w2 = Θ(ζ4ℓ)
0 1 2 3 4 5
Filter-tail exponent ratio q/m
0
1
2
3
4
Power decay exponent / m
Maintenance
floor (q = 0)
(b) Fixed-latency exponent collapse
Exponent loss from filling
Dilute: min {4m, 2m + q}
Filled: min {4m, q}
0.0 0.2 0.4 0.6 0.8
Normalized detuning |δ|/Δgap
0.0
0.2
0.4
0.6
0.8
1.0
Normalized gap / Δgap
(c) Detuning window (Lemma 2.2)
Isolated window |δ| < Δgap/2
Collision/crossing regime
Bohr gap (Δgap − 2|δ|)/Δgap
Spectral isolation margin
Figure 1: (a) Exact remote transfer weights at ζ = t1/t2 = 0.37: filling converts the dilute leakage
w(1 −w) = Θ(ζ2ℓ) into an O(1) floor (1/4 for Sx and 1/2 for Ax = Sx + S† x), while the logical line
remains w2 = Θ(ζ4ℓ). (b) Filter-exponent phase diagram: finite filling collapses the bounded-latency power
exponent from min{4m, 2m + q} to min{4m,q}, eliminating exponential suppression completely at q = 0.
(c) Normalized Bohr-frequency gap and spectral isolation margin of Lemma 2.2 as functions of |δ|/∆gap;
both stay strictly positive throughout |δ|< ∆gap/2.
Then, uniformly in ℓ and in the logical state ρℓ,
g−w2 ℓ,far ≤aℓ,log ≤g+w2 ℓ,far, (24)
c−
2 (1 −w2 ℓ,far) ϵℓ ≤aℓ,leak ≤ c+ 2 (1 −w2 ℓ,far) ϵℓ. (25)
In particular, aℓ,log = Θ(ζ4ℓ) and aℓ,leak = Θ(ϵℓ) with width-independent constants.
Proof. Write ρℓ = p0|0L⟩⟨0L| + p1|1L⟩⟨1L| + c|0L⟩⟨1L| + c∗|1L⟩⟨0L| with p0,p1 ≥ 0, p0 + p1 = 1. Because
Hℓ commutes with (N0,N1), every Bohr component Aℓ,ω preserves the rail-number shifts of Ax = Sx + S† x:
Aℓ,ω|0L⟩∈Hℓ,ℓ+1 ⊕Hℓ+2,ℓ−1, Aℓ,ω|1L⟩∈Hℓ+1,ℓ ⊕Hℓ−1,ℓ+2.
These four rail-number sectors are pairwise disjoint, so for every ω,
⟨1L|A† ℓ,ωQLAℓ,ω|0L⟩ = 0, ⟨1L|A† ℓ,ωPLAℓ,ω|0L⟩ = 0. (26)
Hence coherence terms drop out identically. For the logical rate, Lemma 2.2(b) and the graded tensor sign
(−1)ℓ of Appendix A ensure PLAℓ,−δ|0L⟩ = (−1)ℓwℓ,far|1L⟩ and PLAℓ,+δ|1L⟩ = (−1)ℓwℓ,far|0L⟩ (collapsing
into Aℓ,0PL = (−1)ℓwℓ,farσ(L) x when δ = 0), so aℓ,log = (p0Gℓ(−δ) + p1Gℓ(+δ))w2 ℓ,far, yielding (24).
For the outward leakage rate, QLρℓ = ρℓQL = 0 kills the Hamiltonian, Lamb-shift, and anticommutator
terms under Tr[QL·], leaving
aℓ,leak =
∑
ω∈Ωout leak,ℓ
Gℓ(ω)
(
p0∥QLAℓ,ω|0L⟩∥2 + p1∥QLAℓ,ω|1L⟩∥2
)
.
By orthogonality of distinct energy eigenspaces, ∑ ω∈Ωout leak,ℓ ∥QLAℓ,ω|0L⟩∥2 = ∥QLAx|0L⟩∥2 = (1 −w2 ℓ,far)/2
by Corollary 3.2, and identically on |1L⟩. Applying (23) term by term and using p0 + p1 = 1 yields (25).
Corollary 4.2 (Rate exponent collapse). If ϵℓ = exp[−qℓ + o(ℓ)] with q∈ [0,∞] (where q = ∞ denotes an
exact filter ϵℓ = 0), then
lim
ℓ→∞
−1 ℓ log ( aℓ,log + aℓ,leak ) = min{4m,q}.
5 Maintenance Consequences
Let T (ℓ) t := exp(tLℓ) denote the Davies semigroup generated by (19), and define the nonequilibrium free
energy F (ρ) := Tr[Hℓρ] −kBTS(ρ), where S(ρ) = − Tr[ρ log ρ] is the von Neumann entropy. Under the
fresh-target-cell collision ledger detailed in Appendix C, the minimum reversible work per period τ to restore
a discarded state T (ℓ) τ (ρℓ) back to ρℓ equals F (ρℓ) −F (T (ℓ) τ (ρℓ)) = kBT ( D(ρℓ∥γℓ) −D(T (ℓ) τ (ρℓ)∥γℓ) ) ≥ 0,
where γℓ = e−βHℓ / Tr[e−βHℓ ] is the Gibbs state.
7

--- Page 8 ---
5.1 Rapid exact refresh
Lemma 5.1 (Boundary free-energy loss). For any fixed width ℓ, let ρℓ = PLρℓPL be faithful on HL and
supported strictly on HL, with outward leakage rate aℓ := Tr[QLLℓ(ρℓ)] > 0. Then
F (ρℓ) −F
(
T (ℓ) t (ρℓ) ) = kBTaℓt log(1/t) + Oℓ(t) (t↓ 0).
Proof. Complete positivity of T (ℓ) t gives QLLℓ(ρℓ)QL ≥ 0 with trace aℓ. By support-extending entropy
perturbation theory [1, 6], the eigenvalues of T (ℓ) t (ρℓ) emerging from the kernel of ρℓ equal t times the
positive eigenvalues of QLLℓ(ρℓ)QL up to Oℓ(t2), contributing −aℓt log t + Oℓ(t) to S(T (ℓ) t (ρℓ)), while the
strictly positive eigenvalues on HL and the energy Tr[HℓT (ℓ) t (ρℓ)] vary analytically at Oℓ(t).
Hence any nonzero tail ϵℓ > 0 yields aℓ = aℓ,leak > 0 by Theorem 4.1, making the rapid-refresh power
Pℓ,τ :=
(
F (ρℓ) −F (T (ℓ) τ (ρℓ)) ) /τ diverge as kBTaℓ,leak log(1/τ) as τ ↓ 0 at every fixed width ℓ.
5.2 Fixed latency via adHℓ-equivariance (without global block invariance)
Fix a refresh period 0 < τ ≤ τ0 and a width-independent faithful 2 × 2 logical density matrix ρL
(with eigenvalues bounded below by λmin > 0, embedded into HL via {|0L⟩,|1L⟩} as ρℓ = PLρℓPL).
Define the exact-filter Davies generator L(0) ℓ by retaining the full effective Hamiltonian Hℓ + HLS,ℓ and
deleting the complete Lindblad dissipators (both jump and anticommutator terms) for every tail frequency
ω∈ Ωtail := Ωℓ \{±δ}:
L(0) ℓ (X) := −i [ Hℓ + HLS,ℓ, X ] + ∑
ω∈{±δ}
Gℓ(ω)
(
Aℓ,ωXA† ℓ,ω − 1 2 {A† ℓ,ωAℓ,ω, X} ) . (27)
Thus L(0) ℓ is a valid trace-preserving GKLS generator, and the difference
Lℓ −L(0) ℓ = ∑
ω∈Ωtail
Gℓ(ω) D[Aℓ,ω] (28)
is purely dissipative: the Lamb-shift Hamiltonian HLS,ℓ cancels identically.
Let L(ℓ) log,0 be the 2 × 2 normalized logical Davies dissipator on C2 obtained by factoring out w2 ℓ,far:
L(ℓ) log,0(X) :=
{
Gℓ(+δ)D[σ−](X) + Gℓ(−δ)D[σ+](X), δ̸= 0,
Gℓ(0)D[σx](X), δ = 0,
where σ− = |0L⟩⟨1L|, σ+ = |1L⟩⟨0L|, and σx = σ+ + σ−. We require ρL to be non-stationary under L(ℓ) log,0
with uniform positive Spohn entropy production [3]:
• if δ̸= 0, ρL ̸= γL := (1 + e−βδ)−1(|0L⟩⟨0L| + e−βδ|1L⟩⟨1L|);
• if δ = 0, [ρL,σx] ̸= 0 (excluding the maximally mixed state IL/2 and σx-diagonal mixtures, for which
L(ℓ) log,0(ρL) = 0).
Because Gℓ(±δ) ∈ [g−,g+] by (22), the normalized logical entropy-production rate
σ(ℓ) log(ρL) := − d dtkBTD ( etL(ℓ) log,0 (ρL) ‖‖γL )⏐⏐⏐⏐ t=0
satisfies 0 <σ−≤σ(ℓ) log(ρL) ≤σ+ with constants independent of ℓ.
Lemma 5.2 (Trajectory block-diagonality and Lamb-shift structure). Assume |δ|< (t2 −t1)/2. Then for
every ℓ≥ 1 and every t≥ 0:
(i) Exact trajectory block-diagonality: For every ρℓ = PLρℓPL, both T (ℓ) t (ρℓ) and ηℓ(t) := etL(0) ℓ (ρℓ)
lie in the adHℓ -invariant subspace B0 + B−δ + B+δ (a direct sum when δ̸= 0, collapsing to B0 when
δ = 0), where B∆ := {X ∈B(Hℓ) : [Hℓ,X] = ∆X}, and satisfy
PLT (ℓ) t (ρℓ)QL = 0, QLT (ℓ) t (ρℓ)PL = 0, ηℓ(t) = PLηℓ(t)PL. (29)
8

--- Page 9 ---
(ii) Block and diagonal structure of HLS,ℓ and Mout: Both HLS,ℓ and the outward-leakage rate
operator Mout := ∑ ω∈Ωtail Gℓ(ω)PLA† ℓ,ωQLAℓ,ωPL satisfy
PLHLS,ℓQL = 0, PLHLS,ℓPL = s0,ℓ|0L⟩⟨0L| + s1,ℓ|1L⟩⟨1L|,
Mout = r0,ℓ|0L⟩⟨0L| + r1,ℓ|1L⟩⟨1L|,
with s0,ℓ = s1,ℓ whenever δ = 0. In particular, [Mout, Hℓ + HLS,ℓ] = 0.
(iii) Lamb-shift invariance of F (ηℓ(t)): Writing Vℓ(t) := exp[−itPL(Hℓ + HLS,ℓ)PL], one has ηℓ(t) =
Vℓ(t) etw2 ℓ,far L(ℓ) log,0 (ρℓ) Vℓ(t)† and therefore
F (ηℓ(t)) = F
(
etw2 ℓ,far L(ℓ) log,0 (ρℓ) ) , (30)
strictly independent of HLS,ℓ.
Proof. (i) Every secular Davies generator Lℓ (and L(0) ℓ ) commutes with adHℓ because [Hℓ,HLS,ℓ] = 0,
[Hℓ,A† ℓ,ωAℓ,ω] = 0, and [Hℓ,Aℓ,ωXA† ℓ,ω] = Aℓ,ω[Hℓ,X]A† ℓ,ω. Hence each eigenspace B∆ is strictly invariant
under T (ℓ) t and etL(0) ℓ . Because ρℓ = PLρℓPL decomposes into |0L⟩⟨0L|,|1L⟩⟨1L|∈B0, |0L⟩⟨1L|∈B−δ, and
|1L⟩⟨0L|∈B+δ, we have T (ℓ) t (ρℓ) ∈B0 + B−δ + B+δ for all t ≥ 0. Now suppose ⟨a|X|ϕ⟩̸= 0 for some
X ∈B∆ (∆ ∈{0,±δ}), a ∈{0L, 1L}, and an energy eigenstate |ϕ⟩∈ QLHℓ. Then Ea −Eϕ = ∆, so
Eϕ = Ea − ∆ ∈{E0,L −δ,E0,L,E1,L,E1,L + δ}, contradicting Lemma 2.2(a). The symmetric argument
kills ⟨ϕ|X|a⟩. Hence PLXQL = QLXPL = 0 for every X ∈B0 + B−δ + B+δ, proving the first two identities
of (29). For ηℓ(t), Lemma 2.2(b) gives QLAℓ,±δPL = 0, and PLHLS,ℓQL = 0 (proved below), so PLBPL is
invariant under L(0) ℓ .
(ii) Since [Hℓ,HLS,ℓ] = 0 and PL is a sum of complete spectral projections of Hℓ (Lemma 2.2(a)),
PLHLS,ℓQL = 0. Because each A† ℓ,ωAℓ,ω preserves (N0,N1) while |0L⟩∈Hℓ+1,ℓ and |1L⟩∈Hℓ,ℓ+1, we have
⟨0L|A† ℓ,ωAℓ,ω|1L⟩ = 0 identically; thus PLHLS,ℓPL is diagonal in {|0L⟩,|1L⟩}. Likewise, (26) makes Mout
diagonal in {|0L⟩,|1L⟩}, so [Mout,Hℓ + HLS,ℓ] = 0. When δ = 0, the rail-swap unitary Uswap commutes
with Hℓ and Ax, hence commutes with every Aℓ,ω and with HLS,ℓ, and exchanges |0L⟩↔±|1L⟩, forcing
s0,ℓ = s1,ℓ so PLHLS,ℓPL = s0,ℓPL.
(iii) On PLBPL, PLL(0) ℓ (X)PL = −i[PL(Hℓ + HLS,ℓ)PL,X] + w2 ℓ,farL(ℓ) log,0(X). When δ ̸= 0, the jump
operators σ± are eigenoperators of adPL (Hℓ +HLS,ℓ )PL , so the Hamiltonian commutator commutes with
L(ℓ) log,0; when δ = 0, PL(Hℓ + HLS,ℓ)PL is scalar on HL, so its commutator vanishes identically. In both
cases ηℓ(t) = Vℓ(t)etw2 ℓ,far L(ℓ) log,0 (ρℓ)Vℓ(t)†. Since Vℓ(t) is unitary and commutes with PLHℓPL, both S(·) and
Tr[Hℓ·] are invariant under Vℓ(t), yielding (30).
Remark 5.3 (Why global PBP⊕QBQinvariance fails at ℓ≥ 3). Global invariance of PLBPL⊕QLBQL under
Lℓ (postulated in v1) is strictly stronger than (29) and is false in the filled-SSH model whenever ℓ≥ 3, ϵℓ > 0,
and T > 0: taking |ϕ1⟩ = |gℓ⟩0 ⊗f† 1,1,+|gℓ⟩1 ∈ QLHℓ and |ϕ2⟩ = f† 0,2,+f0,3,−|ϕ1⟩∈ QLHℓ, the operator
X = |ϕ1⟩⟨ϕ2|∈QLBQL lies in B−(ε2 +ε3 ) and satisfies ⟨0L|Dℓ(X)|ϕ′⟩ = Gℓ(δ + ε1)|ψx|2|u1,+(x)|2 ̸= 0 for
|ϕ′⟩ = f† 0,2,+f0,3,−|0L⟩∈QLHℓ. Because such operators never enter B0 + B−δ + B+δ, Lemma 5.2 establishes
exact trajectory block-diagonality unconditionally.
For the Davies jump operators Jℓ,ω := Gℓ(ω)1/2Aℓ,ω, define the completely positive crossing maps
Φout ℓ (X) := ∑
ω∈Ωtail
QLJℓ,ωPLXPLJ† ℓ,ωQL, (31)
Φin ℓ (Y ) := ∑
ω∈Ωtail
PLJℓ,ωQLYQLJ† ℓ,ωPL. (32)
Define the full-Hamiltonian interaction-picture state ˜ρℓ(t) := Uℓ(t)†T (ℓ) t (ρℓ)Uℓ(t), withUℓ(t) := exp[−it(Hℓ+
HLS,ℓ)]. Its evolution obeys d dt ˜ρℓ(t) = ~Dℓ(t)(˜ρℓ(t)), where ~Dℓ(t)(X) := Uℓ(t)†Dℓ(Uℓ(t)XUℓ(t)†)Uℓ(t).
Lemma 5.4 (Uniform crossing and dissipator norms). Under |δ| < (t2 −t1)/2 and (23), there exist
width-independent constants C×,M∗ > 0 (independent of Bohr-frequency degeneracies and of HLS,ℓ) such
that
∥Φout ℓ ∥1→1 + ∥Φin ℓ ∥1→1 ≤C×ϵℓ, sup
t≥0
∥~Dℓ(t)∥1→1 = ∥Dℓ∥1→1 ≤M∗.
9

--- Page 10 ---
Proof. For any positive map Φ(X) = ∑ jBjXB† j, its induced trace norm is ∥Φ∥1→1 = ∥Φ∗(I)∥∞ =‖‖∑ jB† jBj ‖‖ ∞. By Lemma 2.2(b), every nonzero term in Φout ℓ or Φin ℓ has ω∈ Ωleak,ℓ, where Gℓ(ω) ≤c+ϵℓ. Hence ∑
ω∈Ωtail
PLJ† ℓ,ωQLJℓ,ωPL ≤c+ϵℓ ∑
ω
PLA† ℓ,ωAℓ,ωPL ≤c+ϵℓ∥Ax∥2PL ≤ 4c+ϵℓPL,
using the energy-pinching identity ∑ ωA† ℓ,ωAℓ,ω = EHℓ (A† xAx) ≤∥Ax∥2I and ∥Ax∥≤∥Sx∥ + ∥S† x∥≤ 2.
The identical bound gives ∥Φin ℓ ∥1→1 ≤ 4c+ϵℓ, so C× := 8c+ works. Similarly, for Dℓ, the completely positive
jump part and the anticommutator part each have induced trace norm at most Gmax∥Ax∥2 ≤ 4Gmax,
giving ∥~Dℓ(t)∥1→1 = ∥Dℓ∥1→1 ≤M∗ := 8Gmax.
Lemma 5.5 (Uniform fixed-time leakage). Under |δ|< (t2 −t1)/2 and (23), there exist width-independent
constants τ0,c,C > 0 such that for every 0 <τ ≤τ0, every ϵℓ ∈ [0, 1], and all ℓ≥ℓ0,
cτϵℓ ≤qℓ(τ) := Tr
[
QLT (ℓ) τ (ρℓ) ] ≤Cτϵℓ.
In particular, qℓ(τ) = 0 when ϵℓ = 0.
Proof. By Lemma 5.2(i)–(ii), T (ℓ) t (ρℓ) = PLρℓ(t)PL ⊕QLρℓ(t)QL and [Hℓ + HLS,ℓ,QL] = 0, giving the
exact crossing balance
q′ ℓ(t) = Tr [ Φout ℓ (PLρℓ(t)PL) ] − Tr [ Φin ℓ (QLρℓ(t)QL) ] .
Lemma 5.4 gives q′ ℓ(t) ≤C×ϵℓ, hence qℓ(t) ≤C×ϵℓt upon integrating from qℓ(0) = 0 (which already yields
qℓ(τ) = 0 if ϵℓ = 0). For the lower bound, Theorem 4.1 gives q′ ℓ(0) = aℓ,leak ≥a−ϵℓ (with a− := 3c−/8 for
all ℓ≥ℓ0 where wℓ,far ≤ 1/2). Moreover, by Lemma 5.2(ii), Mout commutes with Uℓ(t) = e−it(Hℓ +HLS,ℓ ), so
Tr
[
Φout ℓ (PLρℓ(t)PL) ] = Tr[Mout ρℓ(t)] = Tr[Mout ˜ρℓ(t)].
Because ∥˜ρℓ(t) − ˜ρℓ(0)∥1 ≤
∫t
0 ∥~Dℓ(s)∥1→1 ds≤M∗t by Lemma 5.4 and ∥Mout∥∞ = ∥Φout ℓ ∥1→1 ≤C×ϵℓ, we
obtain
q′ ℓ(t) ≥a−ϵℓ −C×M∗ϵℓt−C×ϵℓqℓ(t) ≥ ( a−−C×(M∗ + C×)t ) ϵℓ
using ϵℓ ≤ 1. Choosing τ0 ≤ a−/(2C×(M∗ + C×)) gives q′ ℓ(t) ≥ 1 2 a−ϵℓ for 0 ≤ t ≤ τ0, and integrating
proves the claim with c = a−/2, C = C×.
Lemma 5.6 (Free-energy sandwich). Assume |δ|< (t2 −t1)/2, (22)–(23), and a width-independent faithful
logical target ρL non-stationary under L(ℓ) log,0. There exist width-independent constants τ0,c1,C2,C3 > 0
such that for every 0 <τ ≤τ0, every ϵℓ ∈ [0, 1], and all ℓ≥ℓ0,
c1τw2 ℓ,far + kBT 2 h2(qℓ(τ)) ≤τPℓ,τ ≤C2τw2 ℓ,far + kBT ( h2(qℓ(τ)) + C3ℓqℓ(τ) ) , (33)
where h2(p) := −p log p− (1 −p) log(1 −p) is the binary entropy (with h2(0) = 0).
Proof. Write pout := qℓ(τ). If ϵℓ = 0, Lemma 5.5 gives pout = 0 and T (ℓ) τ (ρℓ) = ηℓ(τ), so (33) reduces to
the logical free-energy loss proved below. Assume ϵℓ > 0, so pout > 0, and decompose the block-diagonal
state (Lemma 5.2(i)) as
T (ℓ) τ (ρℓ) = (1 −pout)σℓ ⊕poutχℓ, σℓ := 1 1 −pout PLT (ℓ) τ (ρℓ)PL, χℓ := 1 pout QLT (ℓ) τ (ρℓ)QL.
We compare T (ℓ) τ (ρℓ) with the exact-filter trajectory ηℓ(τ) = eτL(0) ℓ (ρℓ):
τPℓ,τ =
(
F (ρℓ) −F (ηℓ(τ))
)
/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
(I)
+ Tr
[
Hℓ(ηℓ(τ) −T (ℓ) τ (ρℓ)) ] /bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
(II)
+kBT
(
S(T (ℓ) τ (ρℓ)) −S(ηℓ(τ)) ) /bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
(III)
.
Term (I) (Logical loss). By Lemma 5.2(iii), F (ρℓ) −F (ηℓ(τ)) = kBT
(
D(ρL∥γL) −D(esL(ℓ) log,0 (ρL)∥γL) )
with s := τw2 ℓ,far. Because ρL is fixed, faithful (λmin > 0), and has uniform positive Spohn entropy
production σ(ℓ) log(ρL) ∈ [σ−,σ+], the map s↦→D(esL(ℓ) log,0 (ρL)∥γL) is C2 at s = 0 with uniform derivatives
on [0,τ0]. Shrinking τ0 > 0 (width-independently) yields c1τw2 ℓ,far ≤ (I) ≤C2τw2 ℓ,far.
10

--- Page 11 ---
Duhamel logical-block estimate. Applying Duhamel’s identity to T (ℓ) τ and eτL(0) ℓ , projecting with PL(·)PL,
and using PLL(0) ℓ (QLYQL)PL = 0 (Lemma 2.2(b) and Lemma 5.2(ii)) together with (28) gives
PL
(
T (ℓ) τ (ρℓ) −ηℓ(τ) ) PL = ∫ τ
0
e(τ−s)L(0) ℓ,log ( Φin ℓ (QLρℓ(s)QL)
− 1 2 {Mout, PLρℓ(s)PL} ) ds.
Note that HLS,ℓ does not appear. By trace-norm contractivity of e(τ−s)L(0) ℓ,log and Lemma 5.4,
∥PLT (ℓ) τ (ρℓ)PL −ηℓ(τ)∥1 ≤
∫ τ
0
2C×ϵℓds = 2C×τϵℓ,
and therefore ∥σℓ −ηℓ(τ)∥1 ≤pout + 2C×τϵℓ ≤C4pout (using Lemma 5.5).
Term (II) (Energy-flux bound). Because [Hℓ,Aℓ,ω] = −ωAℓ,ω and [Hℓ,HLS,ℓ] = 0, the Heisenberg action
of Lℓ on Hℓ is exact:
L† ℓ(Hℓ) = D† ℓ(Hℓ) = − ∑
ω
ωGℓ(ω) A† ℓ,ωAℓ,ω.
Similarly, (L(0) ℓ )†(Hℓ) = −∑ ω∈{±δ}ωGℓ(ω)A† ℓ,ωAℓ,ω. Subtracting and splitting ρℓ(t) = PLρℓ(t)PL ⊕
QLρℓ(t)QL gives
d
dt Tr
[
Hℓ(ηℓ(t) −ρℓ(t))
]
=
∑
ω∈Ωtail
ωGℓ(ω) Tr[A† ℓ,ωAℓ,ωPLρℓ(t)PL]
+
∑
ω
ωGℓ(ω) Tr[A† ℓ,ωAℓ,ωQLρℓ(t)QL]
+
∑
ω∈{±δ}
ωGℓ(ω) Tr
[
A† ℓ,ωAℓ,ω(PLρℓ(t)PL −ηℓ(t)) ] .
Every active Bohr frequency of Ax = Sx + S† x on the entire Fock space satisfies |ω|≤ Ωmax = |δ| + 2(t1 + t2)
(since the full single-particle spectrum of hℓ spans [−(t1 + t2), +(t1 + t2)], of total spectral span 2(t1 + t2)).
Bounding the three sums via (23), Gℓ(ω) ≤ Gmax, qℓ(t) ≤ Cϵℓt, ∥PLρℓ(t)PL −ηℓ(t)∥1 ≤ 2C×ϵℓt, and∑
ωA† ℓ,ωAℓ,ω ≤ 4I gives ⏐⏐ d dt Tr[Hℓ(ηℓ(t) −ρℓ(t))] ⏐⏐≤CEϵℓ uniformly on [0,τ0]. Integrating over [0,τ] and
applying Lemma 5.5 yields |(II)|≤CEτϵℓ ≤C′ Epout.
Term (III) (Entropy difference). Block-diagonality yields the exact grouping identity
S
(
T (ℓ) τ (ρℓ) ) = h2(pout) + (1 −pout)S(σℓ) + poutS(χℓ).
Shrinking τ0 > 0 width-independently ensures that ∥ηℓ(τ) −Vℓ(τ)ρLVℓ(τ)†∥1 ≤ λmin/4 and C4C×τ0 ≤
λmin/4, so both ηℓ(τ) and σℓ have all eigenvalues ≥ λmin/2 on the two-dimensional space HL. On
that region S is Lipschitz with constant LS := log(2/λmin), so |(1 −pout)S(σℓ) −S(ηℓ(τ))|≤ (log 2 +
LSC4)pout. Finally, 0 ≤ poutS(χℓ) ≤ pout log dim(QLHℓ), and since dim Hℓ =
(4ℓ+2
2ℓ+1
)
< 24ℓ+2, we have
log dim(QLHℓ) ≤ (4ℓ + 2) log 2 ≤cdℓ. Collecting the O(pout) corrections into a width-independent constant
C1 := C′ E/(kBT ) + log 2 + LSC4, we shrink τ0 once more so that C×τ0 ≤ e−2C1 ; then for every pout ∈
(0,C×τ0], h2(pout) ≥pout log(1/pout) ≥ 2C1pout, so h2(pout) −C1pout ≥ 1 2 h2(pout), establishing (33).
Theorem 5.7 (Many-body exponent collapse and maintenance floor). Assume the hypotheses of Lemma 5.6
and let ϵℓ = exp[−qℓ + o(ℓ)] with q∈ [0,∞] (where q = ∞ means ϵℓ = 0). Then for every fixed 0 <τ ≤τ0,
lim
ℓ→∞
−1 ℓ log Pℓ,τ = min{4m,q}. (34)
When q = 0, the exponential rate vanishes (allowing subexponential decay such as ϵℓ = 1/ℓ). If in
addition lim infℓ→∞ϵℓ = ϵ∗ > 0, then Pℓ,τ satisfies a strictly positive width-independent lower bound
lim infℓ→∞Pℓ,τ ≥ kB T 2τ h2(cτϵ∗/2) > 0.
Proof. If q = ∞ (ϵℓ = 0), Lemma 5.6 gives c1w2 ℓ,far ≤ Pℓ,τ ≤ C2w2 ℓ,far, whose exponential decay rate is
4m = min{4m,∞} by (5). For q ∈ (0,∞), Lemma 5.5 gives qℓ(τ) = exp[−qℓ + o(ℓ)], so h2(qℓ(τ)) =
qℓ(τ) log(1/qℓ(τ)) + O(qℓ(τ)) also has exponential rate q, and polynomial factors in ℓ do not change the
limit; hence (33) yields min{4m,q} (including at the crossover q = 4m). For q = 0, both sides of (33)
decay subexponentially (or remain bounded below), so − 1 ℓ log Pℓ,τ → 0. Finally, if lim infℓϵℓ = ϵ∗ > 0,
then for all sufficiently large ℓ, qℓ(τ) ≥cτϵ∗/2 > 0, and monotonicity of h2 on [0, 1/2] (with C×τ0 ≤ 1/2)
gives τPℓ,τ ≥ kB T 2 h2(cτϵ∗/2) > 0.
11

--- Page 12 ---
Notice that the two limits τ ↓ 0 and ℓ→∞ do not commute whenever ϵℓ > 0 at each fixed width: at
fixed ℓ, limτ↓0 Pℓ,τ = ∞ (Lemma 5.1), whereas at fixed τ ∈ (0,τ0], q > 0 forces exponential decay while
lim infℓϵℓ > 0 enforces a finite nonzero maintenance floor (Figure 1(b)).
6 Exact Interacting Occupation–Leakage Identity
We now discard the free-fermion structure entirely. On a single interacting number-conserving rail, let |gℓ⟩
and |eℓ⟩ be normalized eigenstates in adjacent particle-number sectors Nrail and Nrail + 1 (e.g. ℓ and ℓ + 1).
At a boundary site x, define
αℓ := ⟨gℓ|ax|eℓ⟩, ne,ℓ := ⟨eℓ|nx|eℓ⟩, vg,ℓ := ⟨gℓ|(1 −nx)|gℓ⟩. (35)
Form the identical two-rail fixed-number code |0L⟩ = |eℓ⟩0 ⊗|gℓ⟩1, |1L⟩ = |gℓ⟩0 ⊗|eℓ⟩1, and boundary
transfer Sx = a† 1,xa0,x, Ax = Sx + S† x.
Theorem 6.1 (Interacting occupation–leakage identity). For arbitrary number-conserving rail Hamiltoni-
ans,
W int log := |⟨1L|Sx|0L⟩|2 = |αℓ|4, (36)
W int tot := ∥Sx|0L⟩∥2 = ne,ℓvg,ℓ, (37)
W int leak := ∥QLSx|0L⟩∥2 = ne,ℓvg,ℓ −|αℓ|4. (38)
Moreover, the orthogonal reverse channel has weight W int rev := ∥S† x|0L⟩∥2 = (1−ne,ℓ)(1−vg,ℓ), so W int,Herm leak :=
∥QLAx|0L⟩∥2 = ne,ℓvg,ℓ + (1 −ne,ℓ)(1 −vg,ℓ) −|αℓ|4. Consequently, if ne,ℓ,vg,ℓ ≥ν > 0 and |αℓ|→ 0 as
ℓ→∞, then
lim inf
ℓ→∞
W int leak ≥ν2.
Proof. Factorization across the graded tensor product gives |⟨1L|Sx|0L⟩| = |αℓα∗ ℓ| = |αℓ|2, proving (36).
Since S† xSx = n0,x(1 −n1,x) and SxS† x = (1 −n0,x)n1,x are products of even single-rail operators, (37), (38),
and the reverse-channel weight follow immediately from rail-number orthogonality. The asymptotic lower
bound follows directly (and its rational version is machine-checked in Lean 4, thm_interacting_floor).
Whenever particle–hole symmetry conjugates |gℓ⟩ and |eℓ⟩, one has vg,ℓ = ne,ℓ, so W int tot = n2 e,ℓ and
W int leak = n2 e,ℓ −|αℓ|4. Theorem 6.1 isolates the exact two ingredients replacing free-fermion completeness:
uniform finite local filling supplies the floor, while remote edge indistinguishability (|αℓ|→ 0) suppresses
the logical line.
7 Local Spectral-Window Lemma and Interaction-Stable Davies
Floor
A static leakage floor produces a Davies rate floor only if a fixed fraction of that weight lies in a width-
independent Bohr-frequency window where the reservoir tail is controlled. The next lemma provides that
guarantee without counting exponentially many interacting levels.
Lemma 7.1 (Local spectral window in Bohr frequency). Let Hℓ|0L⟩ = E0,ℓ|0L⟩ and Hℓ|1L⟩ = E1,ℓ|1L⟩
with δℓ := E1,ℓ −E0,ℓ (so [Hℓ,PL] = [Hℓ,QL] = 0 automatically, without requiring PL to be a complete
spectral projection). Set v0,ℓ := QLSx|0L⟩, W0,ℓ := ∥v0,ℓ∥2, and v1,ℓ := QLS† x|1L⟩, W1,ℓ := ∥v1,ℓ∥2. Let
(Sx)ω and (S† x)ω denote the Davies Bohr components of Sx and S† x with respect to Hℓ (ω = Einit −Efinal).
If
max
{‖‖([Hℓ,Sx] −δℓSx)|0L⟩ ‖‖, ‖‖([Hℓ,S† x] + δℓS† x)|1L⟩ ‖‖ } ≤K (39)
uniformly in ℓ, then for every Ω > 0,
∑
ω: |ω+δℓ |≤Ω
∥QL(Sx)ω|0L⟩∥2 ≥W0,ℓ − K2 Ω2 , (40)
∑
ω: |ω−δℓ |≤Ω
∥QL(S† x)ω|1L⟩∥2 ≥W1,ℓ − K2 Ω2 . (41)
In particular, if W0,ℓ,W1,ℓ ≥c0 > 0, choosing Ω ≥
√
2 K/√c0 places at least c0/2 of the leakage weight of
each logical basis state inside its width-independent Bohr-frequency window.
12

--- Page 13 ---
Proof. Because |0L⟩ and |1L⟩ are eigenstates of Hℓ, HℓPL = PLHℓ and hence [QL,Hℓ] = 0. For any
eigenstate |E⟩ of Hℓ contributing to v0,ℓ, its Bohr frequency from |0L⟩ is ω = E0,ℓ −E, so E−E0,ℓ −δℓ =
−(ω + δℓ). The centered second moment of the positive Bohr-frequency spectral measure µ0({ω}) :=
∥QL(Sx)ω|0L⟩∥2 (whose total mass is W0,ℓ) therefore satisfies
∑
ω
(ω + δℓ)2∥QL(Sx)ω|0L⟩∥2 = ∥(Hℓ −E0,ℓ −δℓ)v0,ℓ∥2
≤∥(Hℓ −E0,ℓ −δℓ)Sx|0L⟩∥2 = ∥([Hℓ,Sx] −δℓSx)|0L⟩∥2 ≤K2.
Chebyshev’s inequality on µ0 gives (40). Replacing (|0L⟩,Sx, +δℓ) by (|1L⟩,S† x,−δℓ) gives (41) identically.
(Note that for identical rails with Hℓ = hℓ,0 + hℓ,1 + ∆0N0 + ∆1N1, rail-exchange symmetry ensures that
both norms in (39) are strictly equal.)
For any finite-range lattice Hamiltonian with uniformly bounded local interactions, Sx acts on only
two boundary sites, so ∥[Hℓ,Sx] −δℓSx∥ = ∥[hℓ,0 + hℓ,1,Sx]∥ = O(1) independently of ℓ, the many-body
bandwidth, and the exponential Hilbert-space dimension.
Theorem 7.2 (Interaction-stable Davies floor). Assume the hypotheses of Theorem 6.1 with ne,ℓ,vg,ℓ ≥
ν > 0 and |αℓ|→ 0, together with the uniform commutator hypothesis (39) of Lemma 7.1. Set Ω := 2K/ν
and define the symmetrized punctured Bohr-frequency window
Wℓ(Ω) :=
(
[−δℓ − Ω, −δℓ + Ω] ∪ [+δℓ − Ω, +δℓ + Ω]
)
\{−δℓ, +δℓ}.
Suppose that no active forward leakage transition in QLSx|0L⟩ or QLS† x|1L⟩ has Bohr frequency equal
to +δℓ or −δℓ (no assumption is required on the reverse channels S† x|0L⟩ and Sx|1L⟩), and that the bath
spectral weight obeys Gℓ(ω) ≥c−ϵℓ for all ω∈Wℓ(Ω). Then, for every logical state ρℓ = PLρℓPL and all
sufficiently large ℓ,
aℓ,leak := Tr[QLLℓ(ρℓ)] ≥ c−ν2 4 ϵℓ.
If in addition a uniform upper envelope Gℓ(ω) ≤c+ϵℓ holds on all active Bohr frequencies of QLAx|0L⟩
and QLAx|1L⟩, then aℓ,leak = Θ(ϵℓ) uniformly in ℓ and ρℓ.
Proof. Because QLPL = 0 and ρℓ = PLρℓPL, cyclicity of trace annihilates both −i[Hℓ + HLS,ℓ,ρℓ] and
the anticommutator terms under Tr[QL·] unconditionally, leaving aℓ,leak = ∑ ωGℓ(ω) Tr[QLAℓ,ωρℓA† ℓ,ω].
Because Hℓ and QL commute with the individual rail numbers (N0,N1), the four sectors QL(Sx)ω|0L⟩∈
Hℓ,ℓ+1, QL(S† x)ω|0L⟩ ∈ Hℓ+2,ℓ−1, QL(S† x)ω|1L⟩ ∈ Hℓ+1,ℓ, and QL(Sx)ω|1L⟩ ∈ Hℓ−1,ℓ+2 are pairwise
orthogonal for every ω. Hence the coherence cross-term vanishes identically as in (26), and for every ω
we have ∥QLAℓ,ω|0L⟩∥2 = ∥QL(Sx)ω|0L⟩∥2 + ∥QL(S† x)ω|0L⟩∥2 ≥∥QL(Sx)ω|0L⟩∥2 (and symmetrically on
|1L⟩). Dropping the nonnegative reverse-channel terms therefore requires no non-collision hypothesis on
(ℓ + 2,ℓ− 1) or (ℓ− 1,ℓ + 2) and gives
aℓ,leak ≥p0
∑
ω̸=±δℓ
Gℓ(ω)∥QL(Sx)ω|0L⟩∥2 + p1 ∑
ω̸=±δℓ
Gℓ(ω)∥QL(S† x)ω|1L⟩∥2,
where the restriction ω̸= ±δℓ omits zero terms by the forward non-collision hypothesis. By Theorem 6.1,
W0,ℓ = W1,ℓ = ne,ℓvg,ℓ −|αℓ|4 ≥ ν2/2 =: c0 for all sufficiently large ℓ. Applying Lemma 7.1 with
Ω =
√
2K/√c0 = 2K/ν places at least c0/2 = ν2/4 of the weight of each basis state inside Wℓ(Ω).
Multiplying by Gℓ(ω) ≥c−ϵℓ and summing p0 + p1 = 1 yields aℓ,leak ≥ c−ν2 4 ϵℓ. The matching upper bound
follows from ∑ ω∥QLAℓ,ω|a⟩∥2 ≤∥Ax∥2 ≤ 4. (Note that for a KMS bath at temperature T with bounded
|δℓ|, a lower bound on [−δℓ− Ω,−δℓ + Ω] automatically supplies a lower bound on [+δℓ− Ω, +δℓ + Ω] up to
e−β(|δℓ |+Ω).)
8 Conditional Persistence Under Symmetry-Preserving Interac-
tions
Consider a differentiable one-parameter family of identical finite-range single-rail Hamiltonians hℓ(s),
s ∈ [0,s0], starting at the free filled SSH model hℓ(0), with two-rail Hamiltonian Hℓ(s) = hℓ,0(s) +
13

--- Page 14 ---
hℓ,1(s) + ∆0N0 + ∆1N1. Because both rails share the same single-rail Hamiltonian hℓ(s) and |0L(s)⟩ =
|eℓ(s)⟩0 ⊗|gℓ(s)⟩1, |1L(s)⟩ = |gℓ(s)⟩0 ⊗|eℓ(s)⟩1, the rail energies cancel identically in the logical splitting:
δℓ(s) := E1,ℓ(s) −E0,ℓ(s) = ∆1 − ∆0 = δ (strictly constant in s and ℓ). (42)
We state explicitly the three conditional spectral-flow inputs used below (together with the endpoint
decay (G3), proved unconditionally in Lemma 8.1):
(G1) hℓ(s) conserves fermion number and particle–hole symmetry, and its N = ℓ and N = ℓ + 1 ground
states |gℓ(s)⟩,|eℓ(s)⟩ are unique in their respective particle-number sectors and separated from all
excited states in those sectors by a spectral gap ∆∗ > 0 uniformly in s∈ [0,s0] and ℓ.
(G2) The quasi-adiabatic spectral-flow unitary Uℓ(s) commutes with total rail number, intertwines the
sector ground-state projections, and satisfies the uniform quasi-locality estimate
inf
O(r) : supp O(r) ⊂Br (X)
‖‖Uℓ(s)†OXUℓ(s) −O(r)‖‖≤CF∥OX∥F (r),
where Br(Aℓ) := {Aℓ−r,Bℓ−r,...,Bℓ−1,Aℓ} and F (r) decays faster than every inverse power of r.
(G3) At the free endpoint s = 0, every odd (number-lowering, ∆N = −1) observable O(r) supported in
Br(Aℓ) satisfies |⟨gℓ(0)|O(r)|eℓ(0)⟩|≤C0ζℓ−r∥O(r)∥.
(G4) The spectral-flow generator Dℓ(s) (∂sUℓ(s) = −iDℓ(s)Uℓ(s)) has uniformly bounded commutator
with the boundary occupation: supℓ,s∥[Dℓ(s),nAℓ ]∥≤Cocc <∞.
Conditions (G1), (G2), and (G4) are standard outputs of uniformly gapped quasi-adiabatic continua-
tion [9, 10]; gap-stability theorems provide sufficient conditions for (G1) in weakly perturbed 1D chains [11]
(we do not claim those sufficient conditions cover every coupling value tested numerically in Section 9).
Condition (G3) is proved unconditionally below with explicit constant C0 = 2.
Lemma 8.1 (Free-endpoint anticommutator reduction for (G3)). For the free filled odd-SSH Slater pair
|gℓ(0)⟩,|eℓ(0)⟩ = f† 0 |gℓ(0)⟩, every odd number-lowering observable O(r) supported in Br(Aℓ) (0 ≤ r ≤ ℓ)
satisfies
|⟨gℓ(0)|O(r)|eℓ(0)⟩|≤ 2 ζℓ−r∥O(r)∥.
Proof. Because f0|gℓ(0)⟩ = 0, we have ⟨gℓ(0)|f† 0 O(r)|gℓ(0)⟩ = 0, so
⟨gℓ(0)|O(r)|eℓ(0)⟩ = ⟨gℓ(0)|O(r)f† 0 |gℓ(0)⟩ = ⟨gℓ(0)|{O(r),f† 0 }|gℓ(0)⟩.
Decompose f† 0 = f† 0,in + f† 0,out, where f† 0,in = ∑ℓ j=ℓ−rψja† Aj is supported on Br(Aℓ) and f† 0,out is supported
on its complement. Because O(r) is an odd fermionic operator supported on Br(Aℓ), it anticommutes with
f† 0,out: {O(r),f† 0,out} = 0. Hence
|⟨gℓ(0)|O(r)|eℓ(0)⟩| = |⟨gℓ(0)|{O(r),f† 0,in}|gℓ(0)⟩|≤ 2∥O(r)∥∥f† 0,in∥.
Since f† 0,in is a single-mode creation operator with squared norm
∥f† 0,in∥2 =
ℓ∑
j=ℓ−r
|ψj|2 = 1 −ζ2 1 −ζ2ℓ+2 ℓ∑ j=ℓ−r ζ2j = ζ2(ℓ−r)(1 −ζ2r+2) 1 −ζ2ℓ+2 ≤ζ2(ℓ−r)
(machine-checked over Q in Lean 4, thm_g3_tail_sum_bound), taking square roots yields ∥f† 0,in∥≤ζℓ−r,
proving the lemma.
Theorem 8.2 (Conditional perturbative persistence of the static and Davies-rate floor). Assume (G1),
(G2), and (G4) along a finite-range interaction path hℓ(s) with uniformly bounded local interaction norms
J∗, and assume the detuning window
|δ|< ∆∗
2 . (43)
Then there exists s∗∈ (0,s0], independent of ℓ, such that for all s∈ [0,s∗]:
1. The transported edge matrix element αℓ(s) = ⟨gℓ(s)|aAℓ |eℓ(s)⟩ decays faster than every inverse power
of ℓ as ℓ→∞ (uniformly in s∈ [0,s∗]);
14

--- Page 15 ---
2. ne,ℓ(s) = vg,ℓ(s) ≥ 1/4 for all ℓ≥ 1;
3. lim infℓ→∞W int leak(s) ≥ 1/16 uniformly on [0,s∗];
4. The local spectral-window commutator constant K in (39) can be chosen uniformly in s ∈ [0,s∗]
and ℓ, and every active forward leakage Bohr frequency of QL(s)Sx|0L(s)⟩ and QL(s)S† x|1L(s)⟩ stays
separated from ±δ by at least ∆∗− 2|δ|> 0.
Consequently, there exists a width threshold ℓ1 (independent of s∈ [0,s∗]) such that for every fixed width
ℓ ≥ ℓ1, every s ∈ [0,s∗], and every logical state ρℓ = PL(s)ρℓPL(s), any bath spectral density bounded
below by c−ϵℓ on the width-independent punctured Bohr window Wℓ(8K) yields a Davies outward leakage
rate aℓ,leak(s) ≥ c− 64 ϵℓ; in particular, whenever ϵℓ > 0 and ρℓ is faithful on PL(s)Hℓ, Lemma 5.1 implies a
logarithmic rapid-refresh divergence F (ρℓ) −F (T (ℓ) t (ρℓ)) = kBTaℓ,leak(s) t log(1/t) + Oℓ(t) at every fixed
width ℓ≥ℓ1.
Proof. By number conservation, phases can be chosen so that |gℓ(s)⟩ = Uℓ(s)|gℓ(0)⟩ and |eℓ(s)⟩ =
Uℓ(s)|eℓ(0)⟩. Let O(r) be a radius-r approximant to Uℓ(s)†axUℓ(s) from (G2), and apply the ∆N = −1
gauge average P−1(X) := 1 2π ∫ 2π 0 eiθeiθNXe−iθN dθ. Because Uℓ(s) conserves N, P−1(Uℓ(s)†axUℓ(s)) =
Uℓ(s)†axUℓ(s); because P−1 is an operator-norm contraction that preserves supp O(r) ⊂ Br(Aℓ) (since
eiθNO(r)e−iθN = eiθNBr O(r)e−iθNBr ), the odd number-lowering operator a(s,r) x := P−1(O(r)) is supported
in Br(Aℓ) and obeys ∥Uℓ(s)†axUℓ(s) −a(s,r) x ∥≤CFF (r). Combining (G2) and Lemma 8.1 gives
|αℓ(s)| = |⟨gℓ(0)|Uℓ(s)†axUℓ(s)|eℓ(0)⟩|≤ 2ζℓ−r∥a(s,r) x ∥ + CFF (r) ≤ 2 ( 1 + CFF (r) ) ζℓ−r + CFF (r).
Setting r = ⌊ℓ/2⌋ makes both terms decay faster than every inverse power of ℓ uniformly in s, proving
item 1.
For item 2, differentiating along the flow and invoking (G4) yields
⏐⏐⏐⏐ d ds⟨eℓ(s)|nAℓ |eℓ(s)⟩ ⏐⏐⏐⏐ = ⏐⏐⟨eℓ(s)|i[Dℓ(s),nAℓ ]|eℓ(s)⟩ ⏐⏐≤Cocc.
At s = 0, ne,ℓ(0) = (1 + wℓ,far)/2 ≥ 1/2. Replacing Cocc by ~Cocc := max{Cocc, 1}> 0 and setting s∗ :=
min{s0, 1/(4 ~Cocc)} gives ne,ℓ(s) ≥ 1/2 −~Coccs≥ 1/4 for all s∈ [0,s∗] and all ℓ≥ 1 (and even with an arbi-
traryendpointdriftη≤ 1/8, s≤ 1/(8 ~Cocc) givesn(s) ≥ 1/4; Lean4 thm_gapped_path_occupation_floor).
Particle–hole symmetry (G1) gives vg,ℓ(s) = ne,ℓ(s) ≥ 1/4, proving item 2. Item 3 follows from Theorem 6.1
and item 1.
For item 4, (42) gives [Hℓ(s),Sx] −δℓ(s)Sx = [hℓ,0(s) + hℓ,1(s),Sx]. Because hℓ(s) has finite range
and uniformly bounded local terms J∗, only a width-independent number of local terms intersect the
two-site support of Sx, bounding ∥[Hℓ(s),Sx] −δℓ(s)Sx∥≤K uniformly in s and ℓ (and identically for S† x).
Moreover, by (G1), every eigenstate |ϕ⟩∈QL(s)Hℓ,ℓ+1 orthogonal to |1L(s)⟩ = |gℓ(s)⟩0 ⊗|eℓ(s)⟩1 has energy
Eϕ ≥E1,L(s) + ∆∗ = E0,L(s) + δ + ∆∗, so its Bohr frequency from |0L(s)⟩ satisfies ω = E0,L(s) −Eϕ ≤
−δ− ∆∗. Under (43) (|δ|< ∆∗/2), both |ω− (−δ)|≥ ∆∗ and |ω− (+δ)| = −δ−ω + 2δ≥ ∆∗− 2|δ|> 0.
By rail-exchange symmetry, every active Bohr frequency of QL(s)S† x|1L(s)⟩ obeys ω ≤ +δ− ∆∗ and is
likewise separated from ±δ by at least ∆∗− 2|δ|> 0. Thus Theorem 7.2 applies with ν = 1/4 (and uniform
threshold ℓ1 such that |αℓ(s)|4 ≤ 1/32 for all ℓ ≥ ℓ1 and s ∈ [0,s∗]), yielding aℓ,leak(s) ≥ c− 64 ϵℓ and the
stated Lemma 5.1 divergence for all ℓ≥ℓ1.
We emphasize that Theorem 8.2 establishes perturbative persistence around the free endpoint s = 0 for
the static leakage floor and Davies outward leakage rate; it does not claim an interacting fixed-latency
power exponent or phase-wide control outside the perturbative neighborhood.
9 Reproducible Verification Suite and Exact-Diagonalization Di-
agnostics
To make every analytical identity, finite-size check, and interacting diagnostic independently re-executable,
the companion repository
https://github.com/lluiseriksson/many-body-filling-soft-spectral-leakage-v2 (tag v1.0.1, MIT)
implements a strictly separated three-tier verification architecture summarized in Table 1.
15

--- Page 16 ---
Table 1: Three-tier verification architecture and honest scope boundary (repository tag v1.0.1).
Layer Artifact & Check Scope Verified
Lean 4.36.0 (zero-
Mathlib)
lean/ManyBodyFilling.lean
lean/AuditAxioms.lean
(0 sorry, 0 warnings, 0 custom
axioms)
22 theorems over exact Q: Thms. 3.1, 6.1, Cor. 3.2,
Lem. 2.2 (all 4 sectors + Bohr gap), Eq. (5), Lem. 8.1 tail
sum, Lem. 7.1 Chebyshev step, Thm. 8.2 occupation floor,
Cor. 4.2/Thm. 5.7 exponent collapse.
Zero-float SymPy
(exact rational)
verification/
verify_zero_float.py
Self-AST audit (0 float constructs); symbolic identities;
exact ℓ = 1..4 SSH rails; full 20-dim ℓ = 1 two-rail Fock
check of Wleak = 117 400 , W Herm leak = 99 200 , (26), Lem. 2.2.
Numerical ED &
Davies audit
experiments/ed_ssh_suite.py
tests/test_verification.py
(pytest -W error: 6/6 pass)
Interacting spinless SSH ED (ℓ = 1..6, dim ≤ 1716);
ℓ = 1 Davies semigroup with nonzero HLS (∥P Tτ Q∥1 <
10−15); explicit ℓ = 3 global Cond. (8) failure witness
(3.28 × 10−5).
Table 2: Exact-diagonalization diagnostics of the interacting spinless SSH rail at t1/t2 = 0.37
(experiments/ed_ssh_suite.py). Effective exponent meff is fitted from log |αℓ|2 ∼ const− 2meffℓ over
ℓ = 3,..., 6.
V/t2 ℓ dim(Hℓ) |αℓ|2 ne,ℓ = vg,ℓ W int leak W int,Herm leak Kℓ meff
−0.55 2 10 2.148 × 10−2 0.502914 0.2524607 0.4995555 0.727
−0.55 4 126 7.537 × 10−4 0.500064 0.2500634 0.4999994 0.724
−0.55 6 1716 2.669 × 10−5 0.500002 0.2500019 0.5000000 0.724 0.835
0.00 2 10 1.622 × 10−2 0.508109 0.2579115 0.4998685 0.993
0.00 4 126 3.032 × 10−4 0.500152 0.2501515 0.5000000 0.991
0.00 6 1716 5.682 × 10−6 0.500003 0.2500028 0.5000000 0.991 0.994
+0.55 2 10 1.366 × 10−2 0.526347 0.2768547 0.5012017 1.273
+0.55 4 126 1.720 × 10−4 0.501238 0.2512390 0.5000030 1.262
+0.55 6 1716 2.138 × 10−6 0.500056 0.2500560 0.5000000 1.262 1.096
Honest scope boundary of formalization. The Lean 4.36.0 and zero-float SymPy layers machine-check
all algebraic sum rules, rational geometric-tail bounds, spectral-isolation sector inequalities, Chebyshev
fraction arithmetic, and finite-chain Fock matrices. The operator-theoretic steps (Davies weak-coupling
limit, entropy perturbation in Lemma 5.1, Duhamel free-energy sandwich in Lemma 5.6, and conditional
quasi-adiabatic continuation inputs (G1), (G2), (G4)) are proved analytically in the text and cross-checked
numerically on finite chains.
Interacting spinless SSH exact diagonalization. We test the particle–hole symmetric interacting
spinless SSH rail
Hℓ(V ) = Hℓ(0) + V
2ℓ−1∑
j=0
(
nj − 1 2
)(
nj+1 − 1 2
)
(44)
in the N = ℓ and N = ℓ+1 sectors for ℓ = 1,..., 6, t1/t2 = 0.37, and V/t2 ∈{−0.55, 0, +0.55}. Table 2 and
Figure2reporttheexactground-stateobservables. Ineverycase, particle–holeconjugacy |ne,ℓ−vg,ℓ|< 10−15
holds to machine precision. Consistent with bosonization and interacting-SSH analyses [12], attraction
(V = −0.55) reduces the fitted localization exponent (meff = 0.835 vs. m = − log 0.37 = 0.994 at V = 0),
while repulsion (V = +0.55) increases it (meff = 1.096). Nevertheless, in all three regimes W int leak is already
driven close to 1/4 at ℓ = 6 (0.2500019, 0.2500028, and 0.2500560), W int,Herm leak reaches 0.5000000, and the
exact local commutator norm Kℓ = ∥([Hℓ,Sx] −δSx)|0L⟩∥ remains flat at 0.724, 0.991, and 1.262—strictly
below the analytical local bound 2t2 + |V| even as the single-rail sector dimension grows from 3 to 1716.
Davies semigroup trajectory audit. In addition, experiments/ed_ssh_suite.py explicitly constructs
the full 20-dimensional two-rail Davies superoperator at ℓ = 1, t1/t2 = 0.37, δ = 0.20 < ∆gap/2 = 0.315,
β = 1, ϵ = 0.05, with a nontrivial O(1) Lamb-shift function S(ω) = 0.75 sin(ω + 0.3) + 0.4/(1 + ω2)
and a coherent faithful logical state ρL. Direct matrix exponentiation confirms ∥PLHLSQL∥F = 0,
|⟨0L|HLS|1L⟩| = 0, ∥PLTτ(ρL)QL∥1 = 0, and |F (ητ) −F (ητ|HLS =0)| = 0 to machine precision (< 10−15),
while evaluating the ℓ = 3 counterexample matrix element ⟨0L|D3(|q1⟩⟨q2|)|q′⟩ = 3.284 × 10−5 > 0.
16

--- Page 17 ---
1 2 3 4 5 6
Rail half-width ℓ
10−5
10−4
10−3
10−2
10−1
Single-rail edge weight |αℓ|2
(a) Interacting ED edge localization (ζ = 0.37)
1 3 6
0.26
0.28
0.30
Wint leak → 1/4
Attractive V/t2 = −0.55 (meff = 0.84)
Free V/t2 = 0.00 (meff = 0.99)
Repulsive V/t2 = +0.55 (meff = 1.10)
1 2 3 4 5 6
Rail half-width ℓ (sector dim  up to 1716)
0.5
1.0
1.5
2.0
2.5
Commutator norm Kℓ = ‖([Hℓ, Sx] − δSx)|0L⟩‖
Local bound 2t2 + |V| = 2.55 (V = ±0.55)
Local bound 2t2 = 2.00 (V = 0)
(b) Dimension-independent spectral-window norm (Lemma 7.1)
Attractive V/t2 = −0.55: Kℓ
Free V/t2 = 0.00: Kℓ
Repulsive V/t2 = +0.55: Kℓ
Figure 2: (a) Exact diagonalization of |αℓ|2 for the interacting spinless SSH rail at ζ = 0.37, V/t2 ∈
{−0.55, 0, +0.55}. Interactions substantially shift the edge localization exponent meff, yet the inset shows
W int leak → 1/4 rapidly in all three regimes. (b) Exact local commutator norm Kℓ = ∥([Hℓ,Sx] −δSx)|0L⟩∥
stays width-independent as the single-rail Fock dimension grows from 3 to 1716, remaining well below the
local analytical bound 2t2 + |V|.
10 Scope, Falsification Criteria, and Implications
The exact free-fermion sum rules are falsified by any violation of (16) or (18) under the stated half-filling
and boundary transfer. Theorem 6.1 is falsified if uniform local filling and |αℓ|→ 0 hold while W int leak loses
its floor. Lemma 7.1 is an exact moment inequality and can fail only if the spectral-projector or local
commutator-norm hypothesis is violated.
Several scope limits remain explicit:
• The secular Davies generator is constructed at each fixed width ℓ; no uniform-in-ℓ microscopic
weak-coupling limit is proved.
• The exact fixed-latency exponent law min{4m,q} is proved for the free filled-SSH family under
|δ|< (t2 −t1)/2. For interacting rails, Theorems 7.2 and 8.2 prove a stable static floor and Davies
outward leakage rate lower bound, not a universal interacting logical exponent or fixed-latency power
law.
• The lower envelope Gℓ(ω) ≥ c−ϵℓ on the compact nonlogical Bohr window Wℓ(Ω) is an explicit
reservoir assumption; Lemma 7.1 makes that window width-independent but does not derive the bath
spectrum.
• The fixed-latency refresh-power equality uses a permissive fresh-target-cell collision ledger (Ap-
pendix C) and is not an autonomous work-only controller theorem.
• The obstruction applies to local boundary-transfer couplings Sx,Ax; a nonlocal or active controller
engineered to project out the filled background before transferring the edge charge implements a
different system operator at an additional control-resource cost.
The operational conclusion is sharper than in the dilute regime [6]. Perfect spectral filtering was already
the threshold separating finite from logarithmically singular rapid exact maintenance. At finite many-body
filling, imperfect filtering also determines whether widening the spatial membrane suppresses maintenance
power at all: a width-independent spectral tail does not merely reduce the membrane exponent—it removes
it altogether.
A Fermionic Graded Tensor Factors
The two rails are combined via the Z2-graded fermionic tensor product, in which single-rail creation and
annihilation operators on opposite rails anticommute: {a0,x,a† 1,y} = 0. The transfer operator Sx = a† 1,xa0,x
is bosonic (even) and conserves total particle number N0 + N1. Matrix elements ⟨1L|Sx|0L⟩ between
17

--- Page 18 ---
fixed-total-number basis states acquire at most a convention-dependent uniform sign (−1)ℓ from ordering
the two rails, which disappears upon taking the modulus square |⟨1L|Sx|0L⟩|2. Moreover,
S† xSx = a† 0,xa1,xa† 1,xa0,x = a† 0,x(1 −n1,x)a0,x = n0,x(1 −n1,x),
and likewise SxS† x = (1 −n0,x)n1,x, because the even occupation operators nr,x commute with all operators
on the opposite rail. Hence no fermionic sign enters the occupation or leakage identities.
B Free Spectral Decomposition of Forward and Reverse Leakage
Expand the boundary annihilation operator of rail r∈{0, 1} in the single-particle eigenbasis of hℓ:
ar,x = ψxfr,0 +
ℓ∑
k=1
uk,−(x)fr,k,− +
ℓ∑
k=1
uk,+(x)fr,k,+.
In |eℓ⟩, the zero mode and all negative modes are occupied; in |gℓ⟩, only the negative modes are occupied.
Therefore Sx|0L⟩ = a† 1,xa0,x(|eℓ⟩0 ⊗|gℓ⟩1) decomposes into exactly four orthogonal families of Slater
determinants:
1. f† 1,0f0,0|0L⟩ = (−1)ℓ|1L⟩ (logical |1L⟩ up to the uniform rail-ordering sign of Appendix A, weight
|ψx|4 = w2 x, Bohr frequency ω = −δ);
2. f† 1,k,+f0,0|0L⟩ (zero → positive, ω = −δ−εk, summed weight wx ∑ k|uk,+(x)|2 = wx(1 −wx)/2);
3. f† 1,0f0,k,−|0L⟩ (negative → zero, ω = −δ−εk, summed weight wx ∑ k|uk,−(x)|2 = wx(1 −wx)/2);
4. f† 1,k′,+f0,k,−|0L⟩ (negative → positive, ω = −δ−εk−εk′, summed weight (1−wx)2/4 from Lemma 2.1).
HereLemma2.1supplies∑ k|uk,−(x)|2 = ∑ k|uk,+(x)|2 = (1−wx)/2. Similarly, inS† x|0L⟩ = a† 0,xa1,x(|eℓ⟩0⊗
|gℓ⟩1), the zero and negative modes on rail 0 are already filled while the zero and positive modes on rail 1 are
empty, leaving only the negative-to-positive family f† 0,k′,+f1,k,−|0L⟩ with Bohr frequencies ω = δ−εk −εk′
and total squared norm (1 −wx)2/4.
Because all terms are orthogonal Slater determinants, accidental degeneracies among particle–hole Bohr
frequencies ω merely recombine orthogonal vectors inside a single Bohr block Aℓ,ω|0L⟩, strictly preserving
the summed squared norm without introducing any mode-multiplicity factor.
C Fresh-Target-Cell Resource Ledger
For fixed-period achievability in Section 5, consider a collision-model ancilla cell whose Hamiltonian is
isomorphic to Hℓ and whose initial state is a fresh copy of the target ρℓ. At each refresh step of period
τ, a number-conserving graded SWAP exchanges system and cell at zero energy change, leaving the
system exactly in ρℓ and discarding the drifted state σ = T (ℓ) τ (ρℓ) in the cell. By standard nonequilibrium
thermodynamics with a thermal bath at temperature T, the minimum reversible work required to reset the
discarded cell from σ back to ρℓ is
Wrev(σ→ρℓ) = F (ρℓ) −F (σ) = kBT
(
D(ρℓ∥γℓ) −D(σ∥γℓ)
)
,
giving the refresh power Pℓ,τ =
(
F (ρℓ) −F (T (ℓ) τ (ρℓ)) ) /τ. This ledger yields exact equality within a
permissive collision-model class that consumes prepared target-state resources; it must not be conflated
with autonomous work-only stabilization without fresh ancillas.
References
[1] Michael R. Grace and Saikat Guha. Perturbation theory for quantum information, 2021.
[2] E. B. Davies. Markovian master equations. Communications in Mathematical Physics, 39:91–110,
1974.
18

--- Page 19 ---
[3] Herbert Spohn. Entropy production for quantum dynamical semigroups. Journal of Mathematical
Physics, 19(5):1227–1230, 1978.
[4] W. P. Su, J. R. Schrieffer, and A. J. Heeger. Solitons in polyacetylene. Physical Review Letters,
42(25):1698–1701, 1979.
[5] Kyle Monkman and Jesko Sirker. Operational entanglement of symmetry-protected topological edge
states. Physical Review Research, 2:043191, 2020.
[6] Lluis Eriksson. Support leakage makes rapid quantum maintenance singular: Soft spectral fil-
ters and exponent transmutation in dual-rail SSH codes. AIRR.SCIENCE Record ARR-2026-
2PYSR8HXMA8RD8RV, https://airr.science/papers/ARR-2026-2PYSR8HXMA8RD8RV/, 2026.
[7] Oles Shtanko, Ying-Jer Liu, Simon Lieu, Alexey V. Gorshkov, and Victor V. Albert. Bounds on
autonomous quantum error correction, 2023.
[8] Gabriel Vacanti, Cyril Elouard, and Alexia Auffèves. The work cost of keeping states with coherences,
2015.
[9] M. B. Hastings and Xiao-Gang Wen. Quasiadiabatic continuation of quantum states: The stability of
topological ground-state degeneracy and emergent gauge invariance. Physical Review B, 72:045141,
2005.
[10] Sven Bachmann, Spyridon Michalakis, Bruno Nachtergaele, and Robert Sims. Automorphic equivalence
within gapped phases of quantum lattice systems. Communications in Mathematical Physics, 309:835–
871, 2012.
[11] Alvin Moon and Bruno Nachtergaele. Stability of gapped ground state phases of spins and fermions in
one dimension. Journal of Mathematical Physics, 59:091415, 2018.
[12] Tony Jin, Paola Ruggiero, and Thierry Giamarchi. Bosonization of the interacting Su–Schrieffer–Heeger
model. Physical Review B, 107:L201111, 2023.
19
