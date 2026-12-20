# Support Leakage Makes Rapid Quantum Maintenance Singular: Soft Spectral Filters and Exponent Transmutation in Dual-Rail SSH Codes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2PYSR8HXMA8RD8RV/](https://airr.science/papers/ARR-2026-2PYSR8HXMA8RD8RV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2PYSR8HXMA8RD8RV/ARR-2026-2PYSR8HXMA8RD8RV-v2.pdf](https://airr.science/papers/ARR-2026-2PYSR8HXMA8RD8RV/ARR-2026-2PYSR8HXMA8RD8RV-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2PYSR8HXMA8RD8RV` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, quantum thermodynamics, GKLS master equation, support leakage, von Neumann entropy, Su-Schrieffer-Heeger chain, Davies generator, spectral filtering, exponent transmutation, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.35/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262pysr8hxma8rd8rv.v2](https://n2t.net/ark:/77985/a1arr20262pysr8hxma8rd8rv.v2)

## How to Cite

> Lluis Eriksson (2026). Support Leakage Makes Rapid Quantum Maintenance Singular: Soft Spectral Filters and Exponent Transmutation in Dual-Rail SSH Codes. AIRR.SCIENCE, ARR-2026-2PYSR8HXMA8RD8RV (v2). https://airr.science/papers/ARR-2026-2PYSR8HXMA8RD8RV/

```bibtex
@article{arr_2026_2pysr8hxma8rd8rv,
  author  = {Lluis Eriksson},
  title   = {{Support Leakage Makes Rapid Quantum Maintenance Singular: Soft Spectral Filters and Exponent Transmutation in Dual-Rail SSH Codes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2PYSR8HXMA8RD8RV (v2)},
  url     = {https://airr.science/papers/ARR-2026-2PYSR8HXMA8RD8RV/},
}
```

## Abstract

Exact rapid maintenance behaves singularly at the boundary of quantum state space. Let a finite-dimensional target state rho have support projector P and complement Q = I - P, and let an uncontrolled quantum Markov semigroup T_t = exp(tL) have outward support-leakage rate a = Tr[QL(rho)]. Using elementary Schrieffer-Wolff block diagonalization and Weyl's inequality -- without assuming real-analytic paths -- we prove that whenever a > 0, the nonequilibrium free-energy loss obeys the universal short-time expansion F(rho) - F(exp(tL)rho) = k_B T a t log(1/t) + O(t) (and sharpen the linear coefficient with remainder O(t^2 log(1/t))). Under an explicit fresh-resource-cell ledger, the optimal period-tau exact-refresh power therefore diverges as k_B T a log(1/tau) + O(1). For GKLS generators, a = sum_j gamma_j ||Q L_j sqrt(rho)||_2^2 is a positive sum of squared support-crossing jump amplitudes. We prove the complete dichotomy: a > 0 yields logarithmically infinite rapid power, whereas a = 0 yields finite rapid power even when a support-rotating Hamiltonian generates population outside P at order t^2. We also define a periodic threshold-reset corridor and prove its sharp k_B T a log(1/r) + O(1) small-corridor law with uniform error control. This general singularity has a sharp geometric consequence in topological codes. In a fixed-parity dual-rail odd Su-Schrieffer-Heeger (SSH) code with hopping ratio zeta = t_1/t_2 in (0,1), a boundary transfer S_x = a_{1,x}^dagger a_{0,x} has logical squared weight w_x^2 but exact summed zero-mode-to-bulk weight w_x(1-w_x). At the remote boundary x = l, these scale as Theta(zeta^{4l}) and Theta(zeta^{2l}). Imposing the explicit spectral non-resonance gap delta = Delta_1 - Delta_0 > 2(t_1+t_2) (which eliminates the s_k = 2*delta logical-to-bulk resonance and separates rail spectra), we prove exact direct-sum invariance rho_t = (1-q_t)sigma_t + q_t chi_t for arbitrary coherent logical states and exact decoupling of bulk-bulk/crossing frequency collisions for every zeta in (0,1), together with exact cancellation of diagonal Lamb shifts in Duhamel's formula. Under a width-uniform soft spectral tail epsilon_l = exp[-q*l + o(l)] (q >= 0, epsilon_l <= epsilon_max), the fixed-latency refresh power obeys the exact exponent transmutation law lim_{l->inf} (-l^{-1} log P_{l,tau}) = min{4m, 2m+q} (m = -log zeta), halving the ideal exponent 4m to 2m whenever a width-independent filter floor (q = 0) is present and recovering 4m if and only if q >= 2m. Exact rapid maintenance (tau -> 0) and the wide-membrane limit (l -> inf) fail to commute. All core algebraic, spectral-gap, and envelope inequalities are formally verified in standalone zero-Mathlib Lean 4.36.0 (26 theorems, 0 sorry, 0 custom axioms), accompanied by an AST-audited zero-float SymPy verifier and deterministic full (4l+2)-dimensional GKLS simulations at https://github.com/lluiseriksson/support-leakage-ssh-quantum-maintenance-v2 (tag v1.0.1).

## Full Text

--- Page 1 ---
Support Leakage Makes Rapid Quantum Maintenance
Singular
Soft Spectral Filters and Exponent Transmutation in Dual-Rail SSH Codes
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
6 December 2026
Version 2 (Revision of ARR-2026-2PYSR8HXMA8RD8RV, first archived 12 July 2026)
Abstract
Exact rapid maintenance behaves singularly at the boundary of quantum state space.
Let a finite-dimensional target state ρ have support projector P and complement Q =
I − P , and let an uncontrolled quantum Markov semigroup Tt = exp(tL) have outward
support-leakage rate a = Tr[QL(ρ)]. Using elementary Schrieffer–Wolff block diagonalization
and Weyl’s inequality—without assuming real-analytic paths—we prove that whenever
a > 0, the nonequilibrium free-energy loss obeys the universal short-time expansion F (ρ) −
F (exp(tL)ρ) = kBT a t log(1/t) + O(t) (and sharpen the linear coefficient with remainder
O(t2 log(1/t))). Under an explicit fresh-resource-cell ledger, the optimal period-τ exact-
refresh power therefore diverges as kBT a log(1/τ ) + O(1). For GKLS generators, a =∑
j γj ∥QLj
√ρ∥2 2 is a positive sum of squared support-crossing jump amplitudes. We prove
the complete dichotomy: a > 0 yields logarithmically infinite rapid power, whereas a = 0
yields finite rapid power even when a support-rotating Hamiltonian generates population
outside P at order t2. We also define a periodic threshold-reset corridor and prove its sharp
kBT a log(1/r) + O(1) small-corridor law with uniform error control.
This general singularity has a sharp geometric consequence in topological codes. In a fixed-
parity dual-rail odd Su–Schrieffer–Heeger (SSH) code with hopping ratio ζ = t1/t2 ∈ (0, 1),
a boundary transfer Sx = a† 1,xa0,x has logical squared weight w2 x but exact summed zero-
mode-to-bulk weight wx(1 − wx). At the remote boundary x = ℓ, these scale as Θ(ζ 4ℓ)
and Θ(ζ 2ℓ). Imposing the explicit spectral non-resonance gap δ = ∆1 − ∆0 > 2(t1 + t2)
(which eliminates the sk = 2δ logical-to-bulk resonance and separates rail spectra), we prove
exact direct-sum invariance ρt = (1 − qt)σt ⊕ qtχt for arbitrary coherent logical states and
exact decoupling of bulk-bulk/crossing frequency collisions for every ζ ∈ (0, 1), together with
exact cancellation of diagonal Lamb shifts in Duhamel’s formula. Under a width-uniform
soft spectral tail εℓ = exp[−qℓ + o(ℓ)] (q ≥ 0, εℓ ≤ εmax), the fixed-latency refresh power
obeys the exact exponent transmutation law limℓ→∞(−ℓ−1 log Pℓ,τ ) = min{4m, 2m + q}
(m = − log ζ), halving the ideal exponent 4m to 2m whenever a width-independent filter floor
(q = 0) is present and recovering 4m if and only if q ≥ 2m. Exact rapid maintenance (τ ↓ 0)
and the wide-membrane limit (ℓ → ∞) fail to commute. All core algebraic, spectral-gap,
and envelope inequalities are formally verified in standalone zero-Mathlib Lean 4.36.0 (26
theorems, 0 sorry, 0 custom axioms), accompanied by an AST-audited zero-float SymPy
verifier and deterministic full (4ℓ + 2)-dimensional GKLS simulations at https://github.
com/lluiseriksson/support-leakage-ssh-quantum-maintenance-v2 (tag v1.0.1).
1 Maintenance at the boundary of state space
For a finite-dimensional quantum system with Hamiltonian H and inverse temperature β =
(kBT )−1 > 0, let γ = e−βH / Tr(e−βH ) be the faithful thermal reference and define the nonequi-
1
AIRR.SCIENCE  ·  ARR-2026-2PYSR8HXMA8RD8RV v2  [Quantum Physics]  6 Dec 2026

--- Page 2 ---
librium free energy
F (ρ) = Tr(Hρ) − kBT S(ρ), S(ρ) = − Tr(ρ log ρ), (1)
using natural logarithms throughout. Only free-energy differences enter our operational state-
ments. Let Tt = exp(tL) (t ≥ 0) be an uncontrolled completely positive trace-preserving (CPTP)
quantum Markov semigroup with generator L, and let ρ be a target density matrix, which need
not be faithful. Let P = supp(ρ) be the orthogonal projector onto the range of ρ, set Q = I − P ,
and define the outward support-leakage rate
aL(ρ) := Tr[QL(ρ)]. (2)
Because Tt(ρ) ≥ 0 for all t ≥ 0 and Tr[Qρ] = 0, we have aL(ρ) = d dt ⏐⏐ t=0+ Tr[QTt(ρ)] ≥ 0. The
strict inequality aL(ρ) > 0 means that probability mass leaves the target support P at first order
in time.
This paper distinguishes three operational maintenance tasks:
1. Fixed-period exact refresh. Free evolution under Tτ for a fixed interval τ > 0 is followed
by an exact restoration from ρτ = Tτ (ρ) back to ρ.
2. Rapid exact maintenance. The optimal fixed-period refresh power is evaluated at each
τ > 0, and then the rapid-refresh limit τ ↓ 0 is taken.
3. Periodic threshold corridor. Exact refreshes are performed periodically with period
τ > 0, subject to the constraint that the leaked probability Tr[QTt(ρ)] never exceeds a
tolerance r > 0 during any cycle.
The third task is an explicitly restricted periodic protocol class; we do not equate it with the
infimum over arbitrary continuous-time autonomous feedback controllers.
1.1 Novelty boundary and revision scope
The nonanalyticity of von Neumann entropy at rank-deficient states is a classical fact in matrix
analysis; in particular, Grace and Guha [1] derive perturbation expansions for support-extending
states whose kernel block carries the same t log(1/t) contribution. Our contributions are: (i) an
elementary Schrieffer–Wolff and Weyl proof valid for arbitrary C2 (non-analytic) paths with
explicit O(t2 log(1/t)) remainder; (ii) the operational conversion via an explicit fresh-resource-cell
ledger into the rapid-refresh power dichotomy (Theorem 3.1) and periodic threshold-corridor law
(Theorem 3.2); (iii) the exact positive GKLS support-crossing sum rule and invariant-support
equivalence (Corollary 2.3); (iv) the exact dual-rail odd-SSH completeness identity wx(1 − wx)
(Proposition 5.1), spectral non-resonance and collision-decoupling analysis (Proposition 5.3,
Lemma 6.3), width-uniform resummed Duhamel sandwich (Lemmas 7.1–7.2), soft-filter exponent
transmutation law min{4m, 2m+q} (Theorem 7.3), and noncommutation of limits (Theorem 8.1);
and (v) machine-checked Lean 4.36.0 and zero-float symbolic verification alongside full (4ℓ + 2)-
dimensional GKLS simulations.
We do not claim a new perturbation theory for entropy, a uniform-in-width pre-Davies weak-
coupling convergence theorem, or a work-only autonomous controller without preloaded target
cells. Relative to Version 1 of this record (ARR-2026-2PYSR8HXMA8RD8RV v1, archived 12 July
2026), Version 2 resolves every referee critique: it replaces the non-analytic perturbation appeal
in Theorem 2.1 with an explicit Schrieffer–Wolff/Weyl proof, introduces the required spectral
non-resonance gap δ > 2(t1 + t2) (diagnosing the sk = 2δ resonance counterexample), proves
exact block-diagonal invariance and bulk-bulk/crossing collision decoupling for all ζ ∈ (0, 1),
includes the diagonal Lamb shift inside Bℓ so it cancels identically in Duhamel’s formula, makes
all hypotheses in Lemma 6.5, Lemma 7.2, and Theorem 8.1 explicit, and provides complete
Lean 4.36.0, zero-float SymPy, and full (4ℓ + 2)-dimensional GKLS verification code.
2

--- Page 3 ---
2 Universal support-leakage expansion
We first prove the finite-dimensional analytic expansion for arbitrary twice-differentiable density-
matrix paths without assuming real analyticity.
Theorem 2.1 (Boundary free-energy expansion). Let ρt (t ≥ 0) be a path of density matrices
on a d-dimensional Hilbert space H satisfying
ρt = ρ + tX + O(t2) (3)
in operator norm as t ↓ 0, with X = X † and Tr(X) = 0. Let P = supp(ρ) (rank r ≥ 1),
Q = I − P (rank m = d − r), ρP = P ρP , and a = Tr(QX). Then QXQ ≥ 0, a ≥ 0, and
S(ρt)−S(ρ) = a t log(1/t) +t

− ∑
µj >0
µj log µj − Tr
[
P XP (log ρP + P )
]

+O ( t2 log(1/t) ) , (4)
where µ1 ≥ · · · ≥ µs > 0 are the positive eigenvalues of QXQ counted with multiplicity (with∑s
j=1 µj = a, and the empty sum zero if a = 0). Consequently, for every fixed Hermitian
Hamiltonian H,
F (ρ) − F (ρt) = kBT a t log(1/t) + O(t). (5)
In particular:
1. If a > 0, then limt↓0[F (ρ) − F (ρt)]/t = +∞.
2. If a = 0, then S(ρt) − S(ρ) = −t Tr(P XP log ρP ) + O(t2 log(1/t)) and [F (ρ) − F (ρt)]/t has
the finite one-sided limit − Tr(HX) − kBT Tr(P XP log ρP ).
Proof. For every unit vector |ϕ⟩ ∈ ran(Q), positivity of ρt gives 0 ≤ ⟨ϕ|ρt|ϕ⟩ = t⟨ϕ|X|ϕ⟩ + O(t2),
so dividing by t > 0 and letting t ↓ 0 yields QXQ ≥ 0 and hence a = Tr(QXQ) ≥ 0.
Write operators in the P ⊕ Q block decomposition:
ρt =
(ρP + tXP P tXP Q
tXQP tXQQ
)
+ Rt, ∥Rt∥∞ ≤ C0t2, (6)
where ρP ≥ λminP > 0 is invertible on ran(P ). Define the bounded anti-Hermitian generator
K :=
( 0 −ρ−1 P XP Q
XQP ρ−1 P 0
)
= −K†, (7)
and the unitary family Ut := exp(tK) = I + tK + O(t2). Direct block multiplication gives
ρK − Kρ =
(0 −XP Q
0 0
)
−
( 0 0
XQP 0
)
= −
( 0 XP Q
XQP 0
)
, (8)
so X + ρK − Kρ = diag(XP P , XQQ). Therefore the unitarily equivalent state ˜ρt := U † t ρtUt
satisfies
˜ρt = Dt + Et, Dt :=
(ρP + tXP P 0
0 tXQQ
)
, ∥Et∥∞ ≤ Ct2, (9)
for a constant C depending only on ρ, X, and C0, for all t ∈ [0, 1].
Let λ↓ 1(A) ≥ · · · ≥ λ↓ d(A) denote eigenvalues in nonincreasing order. For sufficiently small
t > 0, all r eigenvalues of ρP +tXP P satisfy λi(ρP +tXP P ) ≥ λmin/2, whereas all m eigenvalues of
tXQQ satisfy tµj ≤ t∥XQQ∥∞ < λmin/4. Because ˜ρt and ρt are isospectral, Weyl’s perturbation
inequality [2] applied to (9) yields:
3

--- Page 4 ---
 Support eigenvalues (i = 1, . . . , r): |λ(P ) i (t)−λi(ρP +tXP P )| ≤ Ct2, and both lie in [λmin/3, 1]
for small t. Since f (x) = −x log x is smooth on [λmin/3, 1], we obtain
r∑
i=1
f
(
λ(P ) i (t) ) = − Tr [ (ρP + tXP P ) log(ρP + tXP P ) ] + O(t2)
= S(ρ) − t Tr
[
XP P (log ρP + P )
]
+ O(t2), (10)
using the standard trace derivative d dt ⏐⏐ t=0 Tr[f (A + tB)] = Tr[Bf ′(A)] for A > 0.
 Positive kernel directions (µj > 0, j = 1, . . . , s): |λ(Q) j (t) − tµj | ≤ Ct2, so λ(Q) j (t) =
tµj (1 + O(t)) and
−λ(Q) j (t) log λ(Q) j (t) = −tµj (1 + O(t)) ( log t + log µj + O(t) )
= tµj log(1/t) − tµj log µj + O
(
t2 log(1/t) ) . (11)
 Zero kernel directions (µj = 0, j = s + 1, . . . , m): Because ρt ≥ 0, Weyl’s inequality gives
0 ≤ λ(Q) j (t) ≤ Ct2. On [0, e−1], the function x ↦→ −x log x is strictly increasing, so once
Ct2 ≤ e−1,
0 ≤ −λ(Q) j (t) log λ(Q) j (t) ≤ Ct2 log ( 1/(Ct2) ) = O ( t2 log(1/t) ) . (12)
Summing all d = r + m eigenvalue contributions and using ∑s j=1 µj = a yields (4). Since
Tr[H(ρ − ρt)] = −t Tr(HX) + O(t2) is O(t) and O(t2 log(1/t)) ⊂ O(t), equation (5) follows
immediately. When a = 0, QXQ ≥ 0 and Tr(QXQ) = 0 force QXQ = 0, so s = 0 and
Tr(XP P ) = Tr(X) − Tr(XQQ) = 0, yielding the stated finite one-sided derivative.
Remark 2.2 (Refined coefficient and spectral entropy).
Writing pj = µj /a and H(p) = − ∑s j=1 pj log pj for a > 0, the kernel contribution in (4) takes
the form
a t log(1/t) + a t [H(p) − log a] + O
(
t2 log(1/t) ) , (13)
while the support contribution is −t Tr(XP P log ρP ) + a t + O(t2) (using Tr(XP P ) = −a). The
spectral entropy H(p) can grow as log dQ with the number of leakage modes, but cannot change an
exponential decay rate whenever log dQ = o(ℓ). Note also that off-diagonal blocks P XQ + QXP
do not enter the leading coefficient a: positivity of ρt imposes the Schur-complement bound
and Ut eliminates them to first order, so they contribute only at O(t2 log(1/t)) or via the O(t)
energy/support terms.
Corollary 2.3 (GKLS support-crossing formula). Let L be a GKLS generator on H,
L(ρ) = −i[K, ρ] +
∑
j
γj D[Lj ](ρ), D[Lj ](ρ) = Lj ρL† j − 1 2 {L† j Lj , ρ}, (14)
with Hermitian K and rates γj ≥ 0. Then
aL(ρ) =
∑
j
γj Tr
[
QLj ρL† j ] = ∑
j
γj ∥QLj
√ρ∥2 2 ≥ 0. (15)
If ρ is faithful on P , then aL(ρ) = 0 if and only if QLj P = 0 for every j with γj > 0.
Proof. Since Qρ = ρQ = 0, cyclicity of the trace gives Tr(Q[K, ρ]) = Tr(QKρ) − Tr(QρK) =
Tr(ρQK) − 0 = 0, and identically Tr(Q{L† j Lj , ρ}) = 0. Only γj Tr(QLj ρL† j ) survives; using
Q = Q2 = Q† and ρ = √ρ√ρ† yields Tr[(QLj √ρ)(QLj √ρ)†] = ∥QLj √ρ∥2 2. Because γj ≥ 0,
aL(ρ) = 0 holds iff QLj
√ρ = 0 for every j with γj > 0; faithfulness on P makes √ρ invertible
on ran(P ), proving QLj
√ρ = 0 ⇐⇒ QLj P = 0.
4

--- Page 5 ---
Corollary 2.3 upgrades qualitative code invariance into an exact thermodynamic coefficient.
A Hamiltonian K may rotate P into Q and produce leaked population Tr(Qρt) = t2 Tr(QKρK) +
O(t3) at second order, yet unitary rotation preserves spectrum and cannot create the first-order
kernel eigenvalues driving the t log(1/t) singularity.
3 Exact-refresh power and the singular rapid limit
We adopt an explicit, fully specified fresh-resource-cell thermodynamic ledger [3, 4, 5]. At the end
of a free evolution interval τ > 0 taking ρ to ρτ = Tτ (ρ), the system may interact with a thermal
bath in its Gibbs state γB and finite-dimensional fresh resource cells {ωj } via any global unitary
U commuting with the sum of Hamiltonians H + HB + ∑ j HRj (and preserving fermion parity
in Section 5). The ledger cost Wτ is the total decrease of the resource marginals’ nonequilibrium
free energies ∑ j [F (ωj ) − F (Ωf,Rj )]; residual bath athermality and final multipartite correlations
are discarded and not credited back. By the standard multipartite relative-entropy identity
(Appendix A), every exact restoration ρτ ↦→ ρ satisfies
Wτ ≥ F (ρ) − F (ρτ ), (16)
and a single fresh resource cell initialized in ρ together with an energy-conserving SWAP attains
equality. Therefore the optimal fixed-period exact-refresh power in this operational class is
P ∗ τ (ρ, L) = F (ρ) − F (Tτ ρ) τ . (17)
This equality prices preloaded target-state cells; it does not claim an autonomous work-only
controller without target-state preparation. Nevertheless, restricting the controller to a smaller
subset of operations can only increase cost, so any divergence of P ∗ τ remains a valid lower bound
for stricter exact-refresh classes.
Theorem 3.1 (Singular rapid-maintenance dichotomy). Let a = aL(ρ) = Tr[QL(ρ)].
1. If a > 0, then for every fixed τmax > 0 there exists M < ∞ such that
⏐⏐P ∗ τ (ρ, L) − kBT a log(1/τ ) ⏐⏐ ≤ M ∀ τ ∈ (0, τmax], (18)
and hence limτ ↓0 P ∗ τ (ρ, L) = +∞.
2. If a = 0, then P ∗ τ (ρ, L) = O(1) and limτ ↓0 P ∗ τ (ρ, L) = − Tr(HL(ρ)) − kBT Tr(P L(ρ)P log ρP )
is finite. This includes Hamiltonian rotations of the support and dissipative support extension
starting at order τ 2 or higher.
Proof. Since Tτ (ρ) = exp(τ L)ρ is smooth for τ ≥ 0, Theorem 2.1 applies with X = L(ρ).
Dividing (5) by τ yields P ∗ τ (ρ, L) = kBT a log(1/τ ) + R(τ ) where R(τ ) is continuous on (0, τmax]
and has a finite limit as τ ↓ 0 (explicitly given by (4)), hence |R(τ )| ≤ M uniformly on (0, τmax].
When a = 0, the O(τ 2 log(1/τ )) kernel remainder vanishes upon division by τ , leaving the finite
one-sided derivative.
Arbitrarily weak first-order leakage (a > 0) and strictly zero first-order leakage (a = 0) are
therefore not perturbatively equivalent in the rapid exact-maintenance limit.
Theorem 3.2 (Periodic threshold-corridor law). Assume a = aL(ρ) > 0, and let q(t) :=
Tr[QTt(ρ)]. Fix τmax > 0 small enough that q′(t) > 0 on [0, τmax] (possible since q′(0) = a > 0
and q is smooth). For every 0 < r ≤ q(τmax), let τr ∈ (0, τmax] be the unique time with q(τr) = r
(the largest period in (0, τmax] keeping q(t) ≤ r throughout [0, τ ]). Define the optimal periodic
exact-refresh power compatible with tolerance r by
Pper(r) := inf 0<τ ≤τr P ∗ τ (ρ, L). (19)
5

--- Page 6 ---
Then τr = r/a + O(r2) and
Pper(r) = kBT a log(1/r) + O(1) (r ↓ 0). (20)
Proof. Since q(t) = at + O(t2) with q′(t) > 0 on [0, τmax], the inverse function theorem gives
τr = r/a+O(r2) as r ↓ 0. By (18), |P ∗ τ (ρ, L)−kBT a log(1/τ )| ≤ M uniformly for all τ ∈ (0, τmax].
Hence for every 0 < τ ≤ τr ≤ τmax,
P ∗ τ (ρ, L) ≥ kBT a log(1/τ ) − M ≥ kBT a log(1/τr) − M, (21)
while evaluating at τ = τr gives Pper(r) ≤ P ∗ τr (ρ, L) ≤ kBT a log(1/τr) + M . Because log(1/τr) =
log(1/r) + log a + O(r), absorbing ±M + kBT a log a + O(r) into O(1) proves the theorem.
4 Block-respecting leakage and dimension control
In our microscopic SSH family, the secular Davies dynamics maps every initial logical state
ρ = P ρP into a strict direct sum of logical and bulk blocks (proved rigorously in Lemma 6.3):
ρt = (1 − qt) σt ⊕ qt χt, (22)
where qt = Tr(Qρt) ∈ [0, 1], σt = P ρtP/(1 − qt) (for qt < 1), and χt = QρtQ/qt (for qt > 0) are
normalized density matrices on ran(P ) and ran(Q). The von Neumann entropy decomposes
identically as
S(ρt) = h2(qt) + (1 − qt)S(σt) + qtS(χt), (23)
where h2(q) = −q log q − (1 − q) log(1 − q) is the binary entropy.
Proposition 4.1 (Leakage entropy bounds). For any direct-sum state (22) with 0 < qt < 1 and
leakage-block dimension dim ran(Q) ≤ dQ,
h2(qt) + (1 − qt)S(σt) ≤ S(ρt) ≤ h2(qt) + (1 − qt)S(σt) + qt log dQ, (24)
and the binary entropy obeys the exact elementary bounds
qt log(1/qt) ≤ h2(qt) ≤ qt
[
log(1/qt) + 1
]
. (25)
Proof. The entropy bounds follow from (23) and 0 ≤ S(χt) ≤ log dQ. For (25), −(1 − q) log(1 −
q) ≥ 0 gives the lower bound, while log(1/u) ≤ 1/u − 1 for u = 1 − q ∈ (0, 1) gives −(1 −
q) log(1 − q) = u log(1/u) ≤ u(1/u − 1) = q, yielding the upper bound.
When dQ grows subexponentially in membrane width ℓ (here linearly, dQ,ℓ = 4ℓ), the
dimension factor qt log dQ,ℓ cannot alter the asymptotic exponential rate in ℓ.
5 Fixed-parity dual-rail SSH code and spectral non-resonance
We now construct a microscopic topological code in which desired logical transitions and
unwanted zero-mode-to-bulk leakage carry distinct geometric powers of the localization factor.
Take two identical odd Su–Schrieffer–Heeger (SSH) fermionic rails [6] indexed by r ∈ {0, 1}, each
comprising ℓ + 1 sublattice-A sites Ar,0, . . . , Ar,ℓ and ℓ sublattice-B sites Br,0, . . . , Br,ℓ−1 (ℓ ≥ 1).
The number-conserving one-particle Hamiltonian on the (4ℓ + 2)-dimensional single-fermion
sector H1,ℓ = Hrail 0 ⊕ Hrail 1 is
Hℓ =
∑
r∈{0,1}

∆rNr +
ℓ−1∑
j=0
(
t1a† r,j br,j + t2a† r,j+1br,j + h.c. )

 , (26)
6

--- Page 7 ---
with Nr = ∑ℓ j=0 a† r,j ar,j + ∑ℓ−1 j=0 b† r,j br,j and real positive parameters satisfying
0 < t1 < t2, ζ := t1 t2 ∈ (0, 1), ∆0 > t1 + t2, δ := ∆1 − ∆0 > 2(t1 + t2). (27)
Each odd rail hosts an exact zero-hopping edge mode supported exclusively on sublattice A:
f † 0,r =
ℓ∑
j=0
ψj a† r,j , ψj = Nℓ(−ζ)j , N 2 ℓ = 1 − ζ 2 1 − ζ 2ℓ+2 , (28)
at single-particle energy ∆r (indeed t1ψj + t2ψj+1 = 0 for all 0 ≤ j ≤ ℓ − 1). The remaining
2ℓ bulk single-particle modes f † k,σ,r (k = 1, . . . , ℓ, σ ∈ {+, −}) on rail r have energies ∆r + σsk,
where
sk =
√
t2 1 + t2 2 + 2t1t2 cos
( kπ
ℓ + 1
)
∈ (t2 −t1, t2 +t1), s1 > s2 > · · · > sℓ > t2 −t1 > 0. (29)
The logical code is the two-dimensional single-fermion subspace
Hlog = span{|0L⟩, |1L⟩}, |0L⟩ = f † 0,0|vac⟩, |1L⟩ = f † 0,1|vac⟩, (30)
with support projector P = |0L⟩⟨0L| + |1L⟩⟨1L| and bulk projector Q = IH1,ℓ − P of dimension
dQ,ℓ = 4ℓ. Both logical basis states have total fermion number N = 1 and odd fermion
parity, so arbitrary coherent superpositions inside Hlog are physical under fermion parity
superselection [7, 8].
At corresponding A-sublattice sites x ∈ {0, . . . , ℓ}, we couple the two rails to a thermal
reservoir via the Hermitian, fermion-parity-even, number-conserving interaction
Vx = (Sx + S† x) ⊗ B, Sx := a† 1,xa0,x, B = B†, (31)
where B is a self-adjoint bath operator whose KMS spectral density G(ω) =
∫ ∞
−∞ eiωt⟨B(t)B(0)⟩β dt
obeys detailed balance G(−ω) = e−βωG(ω) (ω ∈ R). Because Vx conserves total fermion number
N , the one-particle sector H1,ℓ is strictly invariant. Define the single-rail boundary weight
wx := |ψx|2 = N 2 ℓ ζ 2x. (32)
Proposition 5.1 (Exact logical and leakage sum rules). For the boundary transfer Sx = a† 1,xa0,x
from rail 0 to rail 1,
|⟨1L|Sx|0L⟩|2 = w2 x,
ℓ∑
k=1
∑
σ∈{±}
|⟨k, σ, 1|Sx|0L⟩|2 = wx(1 − wx). (33)
The reverse transfer S† x from |1L⟩ to rail 0 obeys the identical sum rules: |⟨0L|S† x|1L⟩|2 = w2 x and∑
k,σ |⟨k, σ, 0|S† x|1L⟩|2 = wx(1 − wx).
Proof. Expanding the site operator in the orthonormal single-particle eigenbasis of rail r gives
ar,x = ψxf0,r + ∑ k,σ ux,k,σfk,σ,r, where completeness of the eigenbasis at site Ar,x gives |ψx|2 +∑
k,σ |ux,k,σ|2 = 1, i.e., ∑ k,σ |ux,k,σ|2 = 1 − wx. Acting on |0L⟩ yields
Sx|0L⟩ = ψx

ψx|1L⟩ + ∑
k,σ
u∗ x,k,σ|k, σ, 1⟩

 . (34)
Taking squared moduli yields |⟨1L|Sx|0L⟩|2 = |ψx|4 = w2 x and
∑
k,σ
|⟨k, σ, 1|Sx|0L⟩|2 = |ψx|2 ∑
k,σ
|ux,k,σ|2 = wx(1 − wx).
The reverse transfer S† x|1L⟩ follows identically by interchanging rails 0 ↔ 1.
7

--- Page 8 ---
This sum rule is the microscopic hinge of the entire paper: the desired logical transition
requires zero-mode amplitude on both rails (w2 x), whereas leakage requires zero-mode amplitude
only on the occupied source rail and sums over the entire orthogonal bulk complement (wx(1 −
wx)).
Corollary 5.2 (Remote-boundary powers). At the remote boundary x = ℓ, wfar = (1−ζ 2)ζ 2ℓ/(1−
ζ 2ℓ+2) obeys, for every ℓ ≥ 0,
(1 − ζ 2)ζ 2ℓ ≤ wfar ≤ ζ 2ℓ, (1 − ζ 2)2ζ 4ℓ ≤ w2 far ≤ ζ 4ℓ, (35)
and for every ℓ ≥ 1,
(1 − ζ 2)2ζ 2ℓ ≤ wfar(1 − wfar) ≤ ζ 2ℓ. (36)
Proof. Since 1 − ζ 2ℓ+2 ∈ (0, 1], (1 − ζ 2)ζ 2ℓ ≤ wfar. Because ζ 2ℓ+2 ≤ ζ 2, 1 − ζ 2 ≤ 1 − ζ 2ℓ+2, giving
wfar ≤ ζ 2ℓ. Squaring yields the bounds for w2 far. For ℓ ≥ 1, wfar ≤ ζ 2ℓ ≤ ζ 2, so 1 − wfar ≥ 1 − ζ 2;
multiplying by the bounds for wfar gives the third pair of inequalities.
Next we establish why the gap condition δ > 2(t1 + t2) in (27) is essential for the Davies
master equation and explicitly resolves the sk = 2δ resonance obstruction of Version 1.
Proposition 5.3 (Spectral non-resonance and band separation). Let 0 < t1 < t2 and δ =
∆1 − ∆0 > 0, with bulk energies sk ∈ (t2 − t1, t2 + t1).
1. Necessary avoidance of sk = 2δ resonance. The signed zero-mode-to-bulk Bohr frequencies of
Sx + S† x are Ωcross = {δ ± sk, −δ ± sk : k = 1, . . . , ℓ}. If 2δ ∈ (t2 − t1, t2 + t1) (for instance
t1 = 0.37, t2 = 1, δ = 0.5, where 2δ = 1 ∈ (0.63, 1.37) places 2δ strictly inside the bulk band,
with exact resonance sk = 2δ whenever δ = sk/2 and arbitrarily close collisions as ℓ → ∞),
then the reverse-rail frequency −δ + sk collides with (or approaches) the logical frequency
+δ, breaking uniform band separation and allowing A(+δ) at exact resonance to generate
first-order logical-bulk coherence from coherent ρ.
2. Uniform band separation under δ > t1 + t2. Whenever δ > t1 + t2, none of the logical-bulk
energy differences {±sk, δ ± sk, −δ ± sk} lies in {0, +δ, −δ}, every forward zero-to-bulk
frequency δ ± sk is strictly positive, every reverse zero-to-bulk frequency −δ ± sk is strictly
negative, and the distance from {±δ} to Ωcross is bounded below uniformly in ℓ by the bulk
half-gap t2 − t1 > 0.
3. Full rail disjointness under δ > 2(t1 + t2). Under (27), the entire rail-0 spectrum [∆0 −
(t1 + t2), ∆0 + (t1 + t2)] lies strictly below the rail-1 spectrum [∆1 − (t1 + t2), ∆1 + (t1 + t2)].
Consequently all 4ℓ+2 eigenvalues of Hℓ are strictly non-degenerate, under the Bohr-frequency
convention Eβ − Eα = ω of (37), every transition of Sx = a† 1,xa0,x (rail 0 → 1, raising
energy) has strictly negative Bohr frequency ω ≤ −(δ − 2(t1 + t2)) < 0, and every transition
of S† x (rail 1 → 0, lowering energy) has strictly positive Bohr frequency ω ≥ δ − 2(t1 + t2) > 0,
so Sx and S† x never share a Bohr frequency.
Proof. Part (1) follows by setting −δ + sk = +δ ⇐⇒ sk = 2δ. For Part (2), t2 − t1 < sk <
t1 + t2 < δ implies 0 < δ − sk < δ − (t2 − t1), δ + sk > δ + (t2 − t1), −δ + (t2 − t1) < −δ + sk < 0,
and −δ − sk < −δ − (t2 − t1). Thus every element of Ωcross is separated from ±δ by at least
t2 − t1, and no logical-bulk pair has energy difference in {0, ±δ}. For Part (3), δ > 2(t1 + t2)
yields ∆0 + sk < ∆0 + (t1 + t2) < ∆1 − (t1 + t2) < ∆1 − sk′ so every rail-0 → 1 transition of
Sx has Bohr frequency Ein − Eout = (∆0 + σsk) − (∆1 + σ′sk′ ) ≤ −(δ − 2(t1 + t2)) < 0 (and
its reverse in S† x has Bohr frequency ≥ δ − 2(t1 + t2) > 0) for all k, k′ and σ, σ′ ∈ {±}. Strict
monotonicity s1 > · · · > sℓ > 0 then makes all 4ℓ + 2 one-particle energies pairwise distinct.
8

--- Page 9 ---
6 Soft spectral filters, block invariance, and uniform leakage
bounds
In the standard weak-coupling (Davies) limit [9] at fixed finite width ℓ under (27) and (31), the
Bohr-frequency jump operators A(ω) = ∑ Eβ −Eα=ω |α⟩⟨α|(Sx + S† x)|β⟩⟨β| yield the covariant
GKLS generator
Lℓ(X) = −i[Hℓ + HLS,ℓ, X] +
∑
ω
Gℓ(ω) D[A(ω)](X), HLS,ℓ =
∑
ω
Sℓ(ω) A(ω)†A(ω), (37)
where Gℓ(ω) ≥ 0 satisfies KMS detailed balance Gℓ(−ω) = e−βωGℓ(ω) and Sℓ(ω) ∈ R is the
Lamb-shift coefficient. Because all 4ℓ+2 one-particle eigenvalues are distinct (Proposition 5.3(3)),
A(ω)†A(ω) and therefore HLS,ℓ are strictly diagonal in the energy eigenbasis of Hℓ.
Because Ωcross ⊂ ±[δ − (t1 + t2), δ − (t2 − t1)] ∪ ±[δ + (t2 − t1), δ + (t1 + t2)] is separated from
±δ by t2 − t1 > 0, a continuous bath spectral density can be Θ(1) at ±δ while being suppressed
to O(εℓ) across the entire compact zero-to-bulk frequency set Ωcross.
Assumption 6.1 (Uniform soft-tail and Lamb-shift envelope). There exist width-independent
constants 0 < g− ≤ g+ < ∞, εmax ∈ (0, ∞), and Smax ∈ [0, ∞) such that for every width
ℓ ≥ 1, the tail amplitude satisfies 0 ≤ εℓ ≤ εmax, the bath spectral density on every zero-to-bulk
frequency ω ∈ Ωcross satisfies the two-sided envelope
g−εℓ ≤ Gℓ(ω) ≤ g+εℓ, (38)
and the Lamb-shift coefficient satisfies |Sℓ(ω)| ≤ Smax on {±δ} ∪ Ωcross.
For instance, a continuous positive KMS spectral density built from a raised-cosine passband
around |ω| = δ of half-width (t2 − t1)/2 plus εℓ(1 + (ω/Ωc)2)−1 (explicitly evaluated in Section 10)
satisfies (38) with explicit width-independent g−, g+ > 0. If only the upper bound in (38) holds,
all upper bounds below remain valid verbatim.
Theorem 6.2 (Uniform microscopic leakage bounds). Under (27) and Assumption 6.1, let ρ =
P ρP be any logical density matrix with populations p0 = ⟨0L|ρ|0L⟩, p1 = ⟨1L|ρ|1L⟩ (p0 + p1 = 1,
arbitrary logical coherence). Then the outward support-leakage rate aℓ,x(ρ) = Tr[QLℓ(ρ)] satisfies
g−εℓ wx(1 − wx) ≤ aℓ,x(ρ) ≤ g+εℓ wx(1 − wx). (39)
In particular, at the remote boundary x = ℓ (ℓ ≥ 1),
g−εℓ(1 − ζ 2)2ζ 2ℓ ≤ aℓ,far(ρ) ≤ g+εℓ ζ 2ℓ. (40)
Proof. By Corollary 2.3, aℓ,x(ρ) = ∑ ω Gℓ(ω) Tr[QA(ω)ρA(ω)†]. By Proposition 5.3(3), positive-
frequency jumps act strictly from rail 1 → 0 (decreasing energy by ω > 0) and negative-frequency
jumps act strictly from rail 0 → 1 (increasing energy by |ω|). For any fixed Bohr frequency ω,
QA(ω)P acts solely on either |0L⟩ or |1L⟩ (never both, since their frequencies lie in opposite-sign
bands!), so logical coherences |0L⟩⟨1L| drop out identically from QA(ω)ρA(ω)†. Summing over
the orthogonal bulk eigenstates |k, σ, 1⟩ (from |0L⟩, frequencies −(δ + σsk)) and |k, σ, 0⟩ (from
|1L⟩, frequencies δ − σsk) gives
aℓ,x(ρ) = p0
∑
k,σ
Gℓ(−δ − σsk) wx|ux,k,σ|2 + p1 ∑
k,σ
Gℓ(δ − σsk) wx|ux,k,σ|2. (41)
Applying (38), Proposition 5.1, and p0 + p1 = 1 yields (39); Corollary 5.2 yields (40).
9

--- Page 10 ---
We now address a subtle point raised in Version 1’s review: when ζ = t1/t2 > 1/3, the bulk
bandwidth 2t1 exceeds the half-gap t2 − t1, so a zero-to-bulk Bohr frequency δ ± sm can coincide
with a bulk-to-bulk Bohr frequency δ + σ′sk′ − σsk, causing a single Davies jump operator
to take the combined form A(ω) = Jcross(ω) + Jbulk(ω) (with Jcross = QJcrossP or P JcrossQ,
and Jbulk = QJbulkQ). We prove that on the invariant subspace containing ρt, all cross terms
between Jcross and Jbulk vanish identically for every ζ ∈ (0, 1).
Lemma 6.3 (Exact block-diagonal invariance and collision decoupling). Assume (27), and
define the energy-difference subspace
V{0,±δ} :=
⨁
ω∈{0,+δ,−δ}
ker(adHℓ −ω) ⊂ B(H1,ℓ). (42)
Then:
1. Exact direct-sum invariance. Every X ∈ V{0,±δ} is strictly block-diagonal: P XQ = 0 and
QXP = 0. Since Lℓ commutes with adHℓ , V{0,±δ} is Lℓ-invariant, so for every initial logical
state ρ = P ρP (including arbitrary logical coherence), ρt = T (ℓ) t (ρ) satisfies (22) for all
t ≥ 0.
2. Exact decoupling of bulk-bulk/crossing collisions for all ζ ∈ (0, 1). At every Bohr frequency
ω ∈ Ωcross, decompose A(ω) = Jcross(ω) + Jbulk(ω). Then for every X ∈ V{0,±δ},
D[A(ω)](X) = D[Jcross(ω)](X) + D[Jbulk(ω)](X). (43)
Consequently, on V{0,±δ}, Lℓ splits identically as
Lℓ
⏐⏐
V{0,±δ} =
(
Bℓ + Ccross ℓ )⏐⏐ V{0,±δ} , (44)
where Bℓ := −i[Hℓ + HLS,ℓ, ·] + Llog + Lbulk is a block-preserving CPTP GKLS generator
(including the full diagonal Lamb shift HLS,ℓ) and Ccross ℓ := ∑ ω∈Ωcross Gℓ(ω) D[Jcross(ω)] is
the pure standalone crossing dissipator.
Proof. (1) By Proposition 5.3(2), no logical eigenstate |rL⟩ and bulk eigenstate |k, σ, r′⟩ have
energy difference in {0, +δ, −δ}, so P XQ = QXP = 0 for every X ∈ V{0,±δ}. Every Davies
generator commutes with adHℓ , so T (ℓ) t (V{0,±δ}) ⊂ V{0,±δ}. Since ρ = P ρP ∈ V{0,±δ}, ρt is
strictly block-diagonal for all t ≥ 0.
(2) Fix ω ∈ Ωcross and write Jc = Jcross(ω) = Jout + Jin with Jout := QJcP , Jin := P JcQ, and
Jb := Jbulk(ω) = QJbQ. (Note that at ω = ±(δ ± sk), symmetry of the bulk energies ±sk allows
both Jout and Jin to be simultaneously nonzero.) First, we check that J † b Jc = 0 identically:
since QP = 0, J † b Jin = QJ † b (QP )JinQ = 0 immediately; meanwhile, any nonzero matrix element
of J † b Jout would require Jout (originating from a zero mode at energy ∆r) and Jb (originating
from a bulk mode at energy ∆r + σsk) to land in the same output eigenstate |m, σm, ¯r⟩ at
the same Bohr frequency ω = Ein − Eout, forcing Ebulk = Eout + ω = Ezero, contradicting
sk > t2 − t1 > 0. Thus J † b Jout = 0 and J † b Jc = 0, giving A(ω)†A(ω) = J † c Jc + J † b Jb with zero cross
terms (and likewise J † outJin = 0). Second, for any X = P XP + QXQ ∈ V{0,±δ}, the sandwich
cross term JcXJ † b = JoutXJ † b + JinXJ † b vanishes identically: JoutXJ † b = QJout(P XQ)J † b Q = 0
because P XQ = 0, while JinXJ † b = P Jin(QXQ)J † b Q has (|rL⟩, |k, σ, r′⟩) matrix element picking
out entries ⟨α|QXQ|β⟩ with energy difference Eα − Eβ = (ErL + ω) − (Ek,σ,r′ + ω) = ErL −
Ek,σ,r′ /∈ {0, ±δ} (by Proposition 5.3(2)), which vanish identically for every X ∈ V{0,±δ}. Hence
A(ω)XA(ω)† = JcXJ † c +JbXJ † b , proving (43) identically (with JoutXJ † in = QJout(P XQ)J † inP = 0
as well). At ω = ±δ, A(±δ) = Jlog(±δ) + Jbulk(±δ) acts on orthogonal domains P and Q, so
D[A(±δ)] also splits with zero cross terms on every block-diagonal X. Summing over all ω
yields (44).
10

--- Page 11 ---
Remark 6.4 (Strict frequency disjointness for ζ ≤ 1/3). When ζ ≤ 1/3 (i.e., 3t1 ≤ t2), any
three bulk energies s1, s2, s3 ∈ (t2 − t1, t2 + t1) satisfy s1 − s2 < 2t1 ≤ t2 − t1 < s3 < t2 + t1 ≤
2(t2 − t1) < s1 + s2, so bulk-to-bulk and zero-to-bulk Bohr frequencies never overlap at all
(Jbulk(ω) = 0 on Ωcross). Lemma 6.3 ensures that our results hold identically across the entire
topological phase ζ ∈ (0, 1), including ζ = 0.37 and ζ = 0.72.
Lemma 6.5 (Uniform crossing-generator norm). Under (27) and Assumption 6.1, let Ccross ℓ be
the standalone crossing dissipator in (44). On Hermitian operators with the induced trace norm,
∥Ccross ℓ ∥1→1 ≤ 8g+εℓ wx(1 − wx) ≤ Cc aℓ,x(ρ), Cc := 8g+ g− . (45)
Moreover, assuming a width-independent upper bound supℓ Gℓ(±δ) ≤ glog,+ < ∞ on the logical
bath rates (as in Section 7), in the interaction picture of the bare Hamiltonian Hℓ there is a
width-independent constant M∗ < ∞ (depending only on g+, εmax, Smax, and glog,+) such that
∥Lint ℓ (ρ)∥1 ≤ M∗ ∀ ℓ ≥ 1. (46)
Proof. For every rank-one or general bounded jump J, ∥D[J](X)∥1 ≤ ∥J XJ †∥1 + 1 2 ∥J †J X∥1 + 1
2 ∥XJ †J∥1 ≤ 2∥J∥2 ∞∥X∥1, so ∥D[J]∥1→1 ≤ 2∥J∥2 ∞. At each ω ∈ Ωcross, the outward component
Jout(ω) = QJcross(ω)P and inward component Jin(ω) = P Jcross(ω)Q have orthogonal domains
(P vs. Q) and orthogonal ranges (Q vs. P ), so ∥Jcross(ω)∥2 ∞ = max{∥Jout(ω)∥2 ∞, ∥Jin(ω)∥2 ∞} ≤
∥Jout(ω)∥2 ∞ + ∥Jin(ω)∥2 ∞. Counting the two rail directions (0 → 1 and 1 → 0) and their two
KMS-reverse directions yields four crossing families in total. By Proposition 5.1, in each family
the sum of squared jump operator norms equals ∑ k,σ wx|ux,k,σ|2 = wx(1 − wx). Multiplying by
the factor 2 from ∥D[J]∥1→1 and the upper envelope g+εℓ gives ∥Ccross ℓ ∥1→1 ≤ 8g+εℓwx(1 − wx).
Combining with the lower bound of Theorem 6.2 yields ∥Ccross ℓ ∥1→1 ≤ Ccaℓ,x(ρ).
For (46), Lint ℓ (ρ) = −i[P HLS,ℓP, ρ] + Llog(ρ) + Ccross ℓ (ρ) (since Lbulk(ρ) = 0). Using HLS,ℓ =∑
ω Sℓ(ω)A(ω)†A(ω) and completeness ∑ k,σ |ux,k,σ|2 + wx = 1, the diagonal entries of P HLS,ℓP
satisfy ∥P HLS,ℓP ∥∞ ≤ Smaxwx ≤ Smax, so ∥ − i[P HLS,ℓP, ρ]∥1 ≤ 2Smax. The logical dissipator
has ∥Llog(ρ)∥1 ≤ 2(Gℓ(δ) + Gℓ(−δ))w2 x ≤ 4glog,+, and ∥Ccross ℓ (ρ)∥1 ≤ 8g+εmax. Summing these
width-independent bounds yields M∗.
Corollary 6.6 (Exact SSH corridor coefficient). For every fixed finite width ℓ ≥ 1 with remote-
boundary coupling (x = ℓ), εℓ > 0, and any faithful logical target state ρ = P ρP (λmin(ρP ) > 0,
so supp(ρ) = P ), the periodic threshold-corridor power obeys
lim
r↓0
Pper,ℓ(r)
log(1/r) = kBT aℓ,far(ρ) = Θ(εℓ ζ 2ℓ). (47)
Proof. Combine Theorem 3.2 with Theorem 6.2.
7 Exponent transmutation at fixed latency
At any fixed finite width ℓ with εℓ > 0, the rapid-refresh power diverges as τ ↓ 0. A complementary
and experimentally natural question fixes a short refresh period τ > 0 and asks how the exact-
refresh power Pℓ,τ := [F (ρ) − F (T (ℓ) τ ρ)]/τ decays as the membrane width ℓ → ∞. Throughout
this section we work at the remote boundary x = ℓ under (27), Assumption 6.1, and the following
explicit family conditions:
1. The logical bath rates are uniformly bounded above and below: 0 < glog,− ≤ Gℓ(±δ) ≤
glog,+ < ∞, so the logical dissipation scale is sℓ := w2 far = Θ(ζ 4ℓ).
2. Detailed balance holds at all Bohr frequencies with the same inverse temperature β =
(kBT )−1.
11

--- Page 12 ---
3. The faithful logical target state ρ = P ρP (λmin(ρ) > 0) is nonthermal for the unit-strength
logical Davies dissipator at temperature T .
4. Setting m := − log ζ > 0, the tail amplitude satisfies 0 < εℓ ≤ εmax and has exponential
suppression rate q ≥ 0, i.e., εℓ = exp[−qℓ + o(ℓ)] as ℓ → ∞.
Lemma 7.1 (Fixed-time leakage mass). Set the width-independent short-time threshold
τ0 := min
{
1, (CcM∗)−1} > 0, (48)
with Cc and M∗ from Lemma 6.5. Then for every fixed 0 < τ ≤ τ0 and every ℓ ≥ 1, the leaked
mass qℓ(τ ) := Tr[QT (ℓ) τ (ρ)] satisfies
1
2 τ aℓ,far ≤ qℓ(τ ) ≤ 3 2 τ aℓ,far. (49)
Proof. Work in the interaction picture of Hℓ: by Davies covariance [Lℓ, adHℓ ] = 0, the interaction-
picture state ˜ρt := T int t (ρ) := eitHℓ T (ℓ) t (ρ)e−itHℓ = exp(tLint ℓ )(ρ) has qℓ(t) = Tr[Q˜ρt] (since
[Hℓ, Q] = 0) and remains in V{0,±δ}. Lemma 6.3 gives Lint ℓ ˜ρt = (Bint ℓ + Ccross ℓ )˜ρt. Because Bint ℓ
preserves the P and Q blocks separately and is trace-preserving, Tr[QBint ℓ (X)] = 0 for every
block-diagonal Hermitian X. Therefore
q′ ℓ(t) = Tr [ QCcross ℓ T int t (ρ) ] , q′ ℓ(0) = aℓ,far. (50)
By CPTP trace-norm contractivity of T int s on Hermitian operators and Lemma 6.5,
∥T int t (ρ) − ρ∥1 ≤
∫ t
0
∥T int s Lint ℓ (ρ)∥1 ds ≤ tM∗. (51)
Hence |q′ ℓ(t) − aℓ,far| ≤ ∥Ccross ℓ ∥1→1∥T int t (ρ) − ρ∥1 ≤ CcM∗aℓ,far t. Integrating from 0 to τ ≤ τ0
yields
|qℓ(τ ) − τ aℓ,far| ≤ 1 2 CcM∗aℓ,far τ 2 ≤ 1 2 τ aℓ,far, (52)
which gives (49). This resummed Dyson estimate inserts ∥Ccross ℓ ∥1→1 once and controls all higher
words uniformly via semigroup contractivity rather than mode-by-mode counting.
Lemma 7.2 (Uniform free-energy sandwich). Let 0 < τ ≤ τ0 be fixed (with τ0 from Lemma 7.1),
let qℓ := qℓ(τ ), and let dQ,ℓ = 4ℓ. Then there exist width-independent constants c0(τ ) > 0,
C0(τ ) > 0, C1(τ ) > 0, and an integer ℓ0(τ ) ≥ 1 such that for all ℓ ≥ ℓ0(τ ),
c0(τ )sℓ + kBT τ qℓ log(1/qℓ) − C1(τ )qℓ ≤ Pℓ,τ
≤ C0(τ )sℓ + kBT τ qℓ [ log(1/qℓ) + 1 + log dQ,ℓ ] + C1(τ )qℓ. (53)
Proof. Let ˜T 0 t := exp(tBℓ) be the block-preserving CPTP semigroup generated by Bℓ = −i[Hℓ +
HLS,ℓ, ·] + Llog + Lbulk, and set ηℓ := ˜T 0 τ (ρ). Because P HLS,ℓP is diagonal in {|0L⟩, |1L⟩}, the
unitary Uτ = exp(−iτ P HLS,ℓP ) commutes with both Hℓ and Llog. Thus ηℓ = Uτ T ideal τ (ρ)U † τ ,
where T ideal τ is the exact-filter (εℓ = 0, zero-Lamb-shift) logical semigroup; unitary invariance
and [Uτ , Hℓ] = 0 give F (ηℓ) = F (T ideal τ (ρ)) identically. Because ρ is faithful and nonthermal for
the primitive unit-strength logical Davies dissipator at temperature T , Spohn’s strict entropy-
production positivity implies that the first derivative of F (ρ) − F (exp(τ gLunit log )ρ) in the effective
logical rate gsℓ is strictly positive at 0. Since Gℓ(δ) ∈ [glog,−, glog,+] uniformly in ℓ (with
12

--- Page 13 ---
Gℓ(−δ) = e−βδ Gℓ(δ)) and sℓ = w2 far → 0, smooth dependence on the rate yields ℓ-dependent
slopes cℓ(τ ) ∈ [c−(τ ), c+(τ )] ⊂ (0, ∞) with uniform O(s2 ℓ ) remainder:
F (ρ) − F (ηℓ)
τ = cℓ(τ )sℓ + O(s2 ℓ ), 0 < c−(τ ) ≤ cℓ(τ ) ≤ c+(τ ) < ∞, (54)
so choosing ℓ0(τ ) large enough places [F (ρ) − F (ηℓ)]/τ ∈ [c0(τ )sℓ, C0(τ )sℓ] for all ℓ ≥ ℓ0(τ ).
Because ˜T 0 s (ρ) ∈ V{0,±δ} for all s ∈ [0, τ ], Lemma 6.3 gives (Lℓ − Bℓ) ˜T 0 s (ρ) = Ccross ℓ ˜T 0 s (ρ) with
exact cancellation of the diagonal Lamb shift HLS,ℓ. Duhamel’s formula and CPTP contractivity
of T (ℓ) τ −s therefore yield
∥T (ℓ) τ (ρ) − ηℓ∥1 ≤
∫ τ
0
∥Ccross ℓ ˜T 0 s (ρ)∥1 ds ≤ τ ∥Ccross ℓ ∥1→1 ≤ τ Ccaℓ,far ≤ 2Ccqℓ, (55)
using Lemma 6.5 and Lemma 7.1. By Lemma 6.3(1), T (ℓ) τ (ρ) = (1 − qℓ)σℓ ⊕ qℓχℓ, and compressing
to P gives ∥(1 − qℓ)σℓ − ηℓ∥1 ≤ 2Ccqℓ. Since qℓ ≤ 3 2 τ0g+εmaxζ 2ℓ → 0, choosing ℓ0(τ ) so that
qℓ ≤ 1/2 gives
∥σℓ − ηℓ∥1 ≤ ∥(1 − qℓ)σℓ − ηℓ∥1 + qℓ∥ηℓ∥1 1 − qℓ ≤ 2(2Cc + 1)qℓ. (56)
Furthermore, setting Vτ := exp(−iτ (P HℓP + P HLS,ℓP )) (unitary on Hlog and commuting with
Llog by covariance), we have ηℓ = Vτ exp(τ Llog)(ρ)V † τ , whence ∥ηℓ −Vτ ρV † τ ∥1 = ∥ exp(τ Llog)(ρ)−
ρ∥1 = O(τ sℓ) → 0 as ℓ → ∞ (valid for arbitrary coherent ρ, without altering τ0). Since Vτ ρV † τ
is isospectral to ρ, increasing ℓ0(τ ) if needed ensures both ηℓ ≥ 1 2 λmin(ρ)P and σℓ ≥ 1 4 λmin(ρ)P
for all ℓ ≥ ℓ0(τ ).
On the set of 2 × 2 states with eigenvalues in [λ0, 1] (λ0 := λmin(ρ)/4), the scalar function
f (x) = −x log x has |f ′(x)| = |1 + log x| ≤ LS := 1 + | log λ0|, so Mirsky’s eigenvalue inequality∑
j |λj (σℓ) − λj (ηℓ)| ≤ ∥σℓ − ηℓ∥1 yields
|S(σℓ) − S(ηℓ)| ≤ LS ∥σℓ − ηℓ∥1 ≤ 2LS (2Cc + 1)qℓ. (57)
Let E∗ := ∆1 + t1 + t2 ≥ ∥Hℓ∥∞ be the width-independent single-particle energy bound. Writing
F (ρ) − F (T (ℓ) τ ρ) = [F (ρ) − F (ηℓ)] + [F (ηℓ) − F (T (ℓ) τ ρ)] and using (23):
F (ηℓ) − F (T (ℓ) τ ρ) = Tr [ Hℓ(ηℓ − σℓ) ] + qℓ Tr [ Hℓ(σℓ − χℓ) ]
+ kBT
[
h2(qℓ) +
(
S(σℓ) − S(ηℓ)
)
− qℓS(σℓ) + qℓS(χℓ)
]
. (58)
Every analytic or bounded remainder is controlled uniformly in ℓ: | Tr[Hℓ(ηℓ − σℓ)]| ≤ 2E∗(2Cc +
1)qℓ, |qℓ Tr[Hℓ(σℓ − χℓ)]| ≤ 2E∗qℓ, |S(σℓ) − S(ηℓ)| ≤ 2LS (2Cc + 1)qℓ, and |−qℓS(σℓ)| ≤ (log 2)qℓ
(since dim Hlog = 2). Combining these into the explicit width-independent constant
C1(τ ) := 1 τ ( 2E∗(2Cc + 2) + kBT [ 2LS (2Cc + 1) + log 2 ]) , (59)
and inserting Proposition 4.1 (qℓ log(1/qℓ) ≤ h2(qℓ) ≤ qℓ[log(1/qℓ) + 1] and 0 ≤ qℓS(χℓ) ≤
qℓ log dQ,ℓ) yields (53).
Theorem 7.3 (Soft-filter exponent transmutation). Under the hypotheses of Section 7, for every
fixed 0 < τ ≤ τ0,
lim
ℓ→∞
(
− 1 ℓ log Pℓ,τ
)
= min{4m, 2m + q}. (60)
More explicitly, when q < 2m, the leakage term dominates the ideal logical term Θ(ζ 4ℓ) and yields
Pℓ,τ = exp[−(2m + q)ℓ + o(ℓ)]; for a width-independent soft filter floor (q = 0), the exponential
decay rate is halved from 4m to 2m.
13

--- Page 14 ---
Proof. By Theorem 6.2, Lemma 7.1, and εℓ = exp[−qℓ + o(ℓ)], we have
qℓ(τ ) = exp
[
− (2m + q)ℓ + o(ℓ)
]
, log(1/qℓ) = (2m + q)ℓ + o(ℓ) → +∞. (61)
Because log(1/qℓ) → ∞ while C1(τ ) is width-independent, for all sufficiently large ℓ the lower
bound in Lemma 7.2 satisfies (kBT /τ )qℓ log(1/qℓ) − C1(τ )qℓ ≥ kBT 2τ qℓ log(1/qℓ) > 0. Meanwhile
dQ,ℓ = 4ℓ gives log dQ,ℓ = O(log ℓ) = o(log(1/qℓ)). Hence both the lower and upper bounds
of (53) are sums of a logical term Θ(exp(−4mℓ)) and a leakage term exp[−(2m + q)ℓ + o(ℓ)].
Taking −ℓ−1 log(·) as ℓ → ∞ isolates the slower decay rate min{4m, 2m + q}.
Corollary 7.4 (Filter-quality threshold). The ideal wide-membrane exponent 4m survives if
and only if the soft spectral tail is suppressed at exponential rate
q ≥ 2m ⇐⇒ εℓ ≤ exp
[
− 2mℓ + o(ℓ)
]
= ζ 2ℓ+o(ℓ). (62)
Any width-independent fabrication floor (q = 0) halves the asymptotic membrane exponent
regardless of how small its amplitude ε > 0 is.
8 Noncommuting limits
The soft-filter family displays a sharp order-of-limits obstruction between rapid control and wide
membranes.
Theorem 8.1 (Rapid-control and wide-membrane limits do not commute). Consider the dual-rail
odd-SSH family with bath coupling strictly at the remote boundary x = ℓ (no near-boundary x = 0
bath channel), satisfying (27), Assumption 6.1, and the Section 7 conditions with 0 < εℓ ≤ εmax
and εℓ = exp[−qℓ + o(ℓ)] for some q ≥ 0. Then
lim
ℓ→∞
lim
τ ↓0
Pℓ,τ = +∞, whereas lim τ ↓0 lim ℓ→∞ Pℓ,τ = 0. (63)
By contrast, under exact spectral filtering (εℓ = 0 for all ℓ), the inner rapid limit is finite at
every width and scales as Θ(ζ 4ℓ), so both iterated limits vanish and commute.
Proof. At every fixed finite ℓ ≥ 1, εℓ > 0 implies aℓ,far(ρ) ≥ g−εℓ(1 − ζ 2)2ζ 2ℓ > 0 by Theorem 6.2.
Theorem 3.1(1) therefore yields limτ ↓0 Pℓ,τ = +∞ for every ℓ, so the outer ℓ → ∞ limit is +∞.
Conversely, for every fixed 0 < τ ≤ τ0, Theorem 7.3 yields Pℓ,τ = exp[− min{4m, 2m + q}ℓ +
o(ℓ)] → 0 as ℓ → ∞ (since min{4m, 2m+q} ≥ 2m > 0), and the subsequent τ ↓ 0 limit is 0. (More
generally, Lemma 7.2 shows that limℓ→∞ Pℓ,τ = 0 holds whenever εℓℓζ 2ℓ → 0, whereas it fails if εℓ
grows at least as ζ −2ℓ.) Under exact filtering (εℓ = 0), aℓ,far(ρ) = 0 at every ℓ, so Theorem 3.1(2)
gives the finite rapid limit − Tr[HℓLlog(ρ)] − kBT Tr[P Llog(ρ)P log ρP ] = Θ(w2 far) = Θ(ζ 4ℓ),
which vanishes as ℓ → ∞.
9 Scope of microscopic exactness
The SSH theorems govern the secular Davies generators (37) obtained after the weak-coupling
limit at each fixed finite width ℓ. Under the non-resonant gap δ > 2(t1 + t2) of (27), the bulk
half-gap t2 − t1 > 0 gives an exact, width-independent separation between the logical frequencies
{±δ} and all zero-to-bulk frequencies Ωcross, and the self-adjoint coupling (31) with continuous
KMS bath spectral density ensures that every forward and reverse zero-to-bulk channel carries a
positive KMS-related rate. (By contrast, a directional coupling Sx ⊗ B + S† x ⊗ B† with ⟨BB⟩ = 0
would drop transitions whose energy sign opposes the bath polarity if δ < t1 + t2, invalidating a
uniform two-sided lower envelope across the entire bulk band.) We do not claim a weak-coupling
convergence estimate uniform in ℓ, nor do we interchange the weak-coupling limit with ℓ → ∞.
Bulk-to-bulk transitions annihilate ρ = P ρP at t = 0 and decouple identically from crossing
transitions on V{0,±δ} for every ζ ∈ (0, 1) by Lemma 6.3, while still participating in the full
(4ℓ + 2)-dimensional evolution at t > 0 (as verified numerically in Section 10).
14

--- Page 15 ---
Table 1: Verification coverage across Lean 4.36.0 (lean -DwarningAsError=true, 0 sorry,
0 custom axioms), AST-audited zero-float SymPy (src/exact verifier.py), and deterministic
full GKLS numerics (src/gkls numerics.py).
Result / Component Verification layer Scope verified
Thm. 2.1 (Schrieffer–Wolff + Weyl) Analytic + SymPy Block diag. & exact O(t) coeff. on 3D test path
Cor. 2.3 (GKLS sum rule & inv.) Lean 4.36.0 (7 thms) Arbitrary dim. n over any LinOrdField α
Prop. 5.1 & Cor. 5.2 Lean 4.36.0 (6 thms) Arbitrary ℓ ≥ 1, ζ ∈ (0, 1), kernel & bounds
Prop. 5.3 & Lem. 6.3 Lean 4.36.0 (5 thms) δ > t1 + t2, δ > 2(t1 + t2), ζ ≤ 1 3 , J † b Jc = 0
Thm. 6.2, Lem. 6.5–7.1, Cor. 7.4 Lean 4.36.0 (4 thms) Envelope, Cc ratio, 1 2 τ a ≤ q ≤ 3 2 τ a, min{4m, 2m+
q}
4D & SSH exact witnesses Lean 4.36.0 (4 thms) Constructive Q model, a = 661/2500, arot = 0
Duhamel integral & limits Analytic + GKLS Lem. 7.2, Thm. 7.3, Thm. 8.1
10 Formal, symbolic, and numerical verification
All verification artifacts—the standalone zero-Mathlib Lean 4.36.0 development, the AST-audited
zero-float SymPy verifier, the deterministic full (4ℓ + 2)-dimensional GKLS simulation suite, and
the figure-generation scripts—are publicly released under the MIT license at https://github.
com/lluiseriksson/support-leakage-ssh-quantum-maintenance-v2 (release tag v1.0.1).
Table 1 states the exact boundary between machine-checked Lean theorems, exact symbolic
checks, and analytic proofs in the manuscript.
10.1 Lean 4.36.0 and zero-float SymPy verification
The standalone module lean/SupportLeakageSSH.lean (zero Mathlib, zero external imports)
proves 26 named theorems over an arbitrary linearly ordered field LinOrdField α (hence valid
verbatim over R) and instantiates LinOrdField constructively on exact rationals ExactQ. Compi-
lation with lean -DwarningAsError=true and axiom inspection via lean/AuditAxioms.lean
confirm zero sorry, zero warnings, zero native decide, and no custom axioms (only stan-
dard propext, Classical.choice, Quot.sound, with 10 theorems axiom-free). Independently,
src/exact verifier.py passes a fail-closed AST audit (3,061 AST nodes, 0 floating-point
literals, 0 float() calls, 0 numpy/scipy imports) and verifies exact Schrieffer–Wolff block di-
agonalization, the linear entropy coefficient in (4), exact odd-SSH projector completeness for
ζ ∈ {37/100, 1/2, 72/100} (ℓ = 1, . . . , 6), the sk = 2δ counterexample, and exact superoperator
commutation [Llog, adP HLS,ℓP ] = 0.
10.2 Explicit 4D dichotomy and periodic-corridor benchmark
To make the abstract theorems completely reproducible, we fix kBT = 1, H4 = diag(0, 1, 2, 3),
target ρ = diag(9/25, 16/25, 0, 0) (with exact rational square root R = diag(3/5, 4/5, 0, 0) on
P = diag(1, 1, 0, 0)), support-rotating Hamiltonian K = 3 10 (|0⟩⟨2| + |2⟩⟨0|) + 1 5 (|1⟩⟨3| + |3⟩⟨1|),
and support-crossing jump (γ1 = 1)
L1 = 1 2 |2⟩⟨0| + 1 5 |3⟩⟨0| + 1 2 |2⟩⟨1|. (64)
Both Lean (bench 4d leaking exact) and SymPy certify the exact leakage rate aL(ρ) =
9
25 ( 1 4 + 1 25 ) + 16 25 · 1 4 = 661 2500 = 0.2644 for L = −i[K, ·] + D[L1], and arot(ρ) = 0 with second-order
leaked mass 1 2 Tr[QL2 rot(ρ)] = 29 500 = 0.058 for Lrot = −i[K, ·]. Matrix exponentiation of the exact
16 × 16 superoperator reproduces:
 Rapid divergence (a = 0.2644): Linear regression of P ∗ τ against log(1/τ ) over the seven
smallest times τ ∈ [10−7, 3.16 × 10−6] yields slope 0.26440079 (error 7.86 × 10−7).
15

--- Page 16 ---
 Periodic corridor: Inverting q(τr) = r over r ∈ [10−6, 10−2] recovers corridor slope 0.264429
(error 2.92 × 10−5); on [10−4, 10−1], q(t)/(at) ∈ [0.9965, 1.0000].
 Hamiltonian-rotation branch (a = 0): Maximum entropy drift is 3.22 × 10−15, q(t)/t falls
to 5.80 × 10−9 at t = 10−7, and P ∗ τ = −7.77 × 10−9 approaches its exact finite limit 0
(analytic −0.058τ = −5.80 × 10−9 plus the ∼ 2 × 10−9 double-precision entropy-floor ratio
3.22 × 10−15/10−7; Figure 2(b)).
10.3 Full (4ℓ + 2)-dimensional dual-rail SSH Davies dynamics
For the SSH code we test two non-resonant parameter sets certified in Lean via bench ssh
params nonresonant: Set A (t1 = 0.37, t2 = 1, ∆0 = 2, ∆1 = 5, δ = 3 > 2(t1 + t2) = 2.74) and
Set B (t1 = 0.72, t2 = 1, ∆0 = 2, ∆1 = 6, δ = 4 > 2(t1 + t2) = 3.44), at β = kBT = 1, with the
explicit continuous KMS bath spectral density
Gℓ(ω) = 2 1 + e−βω
(
Fpass(|ω|) + εℓ 1 + (ω/10)2
)
, (65)
where Fpass(u) = 1 2 [1 + cos(π|u − δ|/h)] for |u − δ| < h := (t2 − t1)/2 and 0 otherwise. We take
the faithful coherent nonthermal logical target ρlog = ( 0.35 0.25 0.25 0.65 ).
1. Exact completeness sum rules (ℓ = 2, . . . , 40): Direct diagonalization of Hℓ matches Corol-
lary 5.2 and Proposition 5.1 to 1.73 × 10−17 (Set A) and 2.36 × 10−16 (Set B); fitted
log-slopes match 4 log ζ and 2 log ζ to 1.35 × 10−9 and 6.31 × 10−10 (Set A) and 5.12 × 10−5
and 1.81 × 10−6 (Set B).
2. Full (4ℓ + 2)2 superoperator cross-check: At ℓ = 2 (100 × 100 superoperator) and ℓ = 3
(196 × 196 superoperator) for Set B (ζ = 0.72 > 1/3, ε = 2 × 10−3, τ = 0.08), exact
exponentiation of the full Bohr-grouped Davies superoperator yields max |P ρτ Q| = 0.0 and
zero bulk off-diagonal coherence (0.0), agreeing with the exact covariant (4ℓ + 2)-dimensional
evolution to relative power error 7.66 × 10−14 (ℓ = 2) and 0.0 (ℓ = 3).
3. Full (4ℓ + 2)-dimensional fixed-latency transmutation (τ = 0.08, ℓ = 2, . . . , 22, Set B): As
shown in Figure 1(b), exact filtering (ε = 0) decays at fitted rate 1.3126 vs. 4m = 1.3140
(0.11% finite-width offset); a soft floor (q = 0, ε = 2 × 10−3) transmutes the rate to 0.6332
vs. 2m = 0.6570 (the −3.6% offset at ℓ ∈ [12, 22] reflects the exact logarithmic prefactor
log(1/qℓ) = Θ(ℓ) in Lemma 7.2, whose finite-ℓ derivative shifts the slope by −O(1/ℓ)); an
intermediate tail (q = m, εℓ = 2 × 10−3ζ ℓ) gives 1.0128 vs. 3m = 0.9855; and a critically
suppressed tail (q = 2m, εℓ = ζ 2ℓ) restores 4m (1.2757 vs. 1.3140).
4. Full (4ℓ + 2)-dimensional rapid limit at ℓ = 8 (d = 34, Set B): Figure 1(c) compares
ε = 2 × 10−3 against ε = 0 over τ ∈ [10−6, 10−1]. The soft-tail refresh power diverges
linearly in log(1/τ ) with fitted slope 5.53470 × 10−6, matching the exact microscopic rate
a8,far = 5.53453 × 10−6 to relative error 3.03 × 10−5, whereas the exact-filter curve saturates
at the finite plateau 3.9396 × 10−5.
11 Relation to prior work
Davies generators [9] and Spohn’s entropy-production identity [10] provide the open-system
thermodynamic foundation, while Audenaert’s sharp continuity bound [11] and Grace and Guha’s
perturbation expansion [1] characterize the boundary behavior of von Neumann entropy. Recent
constructions of Lindbladians with prescribed steady states and KMS detailed balance [12, 13]
and coherence-selective reset protocols [14] address fixed points, mixing, and finite-time reset
16

--- Page 17 ---
5 10 15 20
Membrane width ℓ
10−12
10−10
10−8
10−6
10−4
10−2
100
Squared transfer weight
(a) Exact SSH weights (ζ = 0.72)
Leakage wfar(1 − wfar) = Θ(ζ2ℓ)
Logical w2 far = Θ(ζ4ℓ)
Upper ζ2ℓ
Upper ζ4ℓ
5 10 15 20
Membrane width ℓ
10−12
10−10
10−8
10−6
10−4
10−2
100
Refresh power Pℓ, τ (kBT = 1)
(b) Full (4ℓ + 2)-dim GKLS (τ = 0.08)
Soft floor (q = 0, ε = 2 × 10−3): 2m
Partial tail (q = m): 3m
Critical tail (q = 2m): 4m
Exact filter (ε = 0): 4m
2 4 6 8 10 12 14
log(1/τ)
5.0
7.5
10.0
12.5
15.0
17.5
20.0
22.5
Refresh power P8, τ (×10−5)
(c) Rapid limit at ℓ = 8 (d = 34 GKLS)
Soft tail (ε = 2 × 10−3)
kBTaℓ, farlog(1/τ) + c
Exact filter (ε = 0, finite)
Figure 1: Full (4ℓ + 2)-dimensional dual-rail SSH verification (ζ = 0.72, ∆0 = 2, ∆1 = 6,
δ = 4 > 2(t1 + t2), β = kBT = 1, coherent logical target ρlog). (a) Exact logical weight
w2 far = Θ(ζ 4ℓ) versus summed zero-to-bulk weight wfar(1 − wfar) = Θ(ζ 2ℓ) and Corollary 5.2
upper envelopes. (b) Exact full (4ℓ + 2)-dimensional GKLS fixed-latency refresh power Pℓ,τ at
τ = 0.08, displaying exponent transmutation from 4m (ε = 0) to 3m (q = m) and 2m (q = 0),
and restoration of 4m at the critical threshold q = 2m. (c) Exact 34-dimensional GKLS rapid-
refresh power at fixed ℓ = 8: soft-tail logarithmic divergence with slope a8,far = 5.5345 × 10−6
versus finite exact-filter plateau.
efficiency. Here the focus is complementary: the target is rank deficient, exact restoration is
iterated, and the thermodynamic singularity originates directly at the initial boundary point.
Thermodynamic resource theories [3, 4] and the companion maintenance-horizon framework [5]
establish the fresh-resource-cell free-energy ledger; our result shows that even this permissive
controller suffers infinite rapid exact-refresh power whenever aL(ρ) > 0, turning perfect spectral
filtering from a technical convenience into a sharp operational phase boundary. Companion
extensions treat the interaction-stable many-body filled-SSH floor [15] and the operator-algebraic
characterization showing that faithfulness rather than von Neumann algebra type controls the
rapid-maintenance singularity [16].
12 Status, limitations, and falsification
Proved here. (1) The universal kBT a t log(1/t) + O(t) free-energy loss with O(t2 log(1/t))
remainder for arbitrary C2 paths (Theorem 2.1); (2) the positive GKLS support-crossing sum
rule and invariant-support equivalence (Corollary 2.3); (3) the complete finite/infinite rapid-
maintenance dichotomy and uniform periodic threshold-corridor law under the fresh-resource-cell
ledger (Theorems 3.1–3.2); (4) the exact dual-rail odd-SSH completeness sum rule wx(1 − wx),
remote-boundary powers, and non-resonant band separation under δ > 2(t1+t2) (Propositions 5.1–
5.3, Corollary 5.2); (5) exact direct-sum invariance and bulk-bulk/crossing collision decoupling
for all ζ ∈ (0, 1), uniform crossing-norm control, and Lamb-shift cancellation in Duhamel’s
formula (Theorem 6.2 and Lemmas 6.3–7.2); (6) the soft-filter exponent transmutation law
min{4m, 2m + q}, critical threshold q ≥ 2m, and noncommutation of τ ↓ 0 and ℓ → ∞
(Theorem 7.3, Corollary 7.4, Theorem 8.1).
Not proved here. (1) Optimality of periodic threshold resets among arbitrary autonomous
continuous-time corridor controllers; (2) uniform-in-width error bounds for pre-Davies microscopic
weak-coupling dynamics; (3) a work-only implementation that avoids consuming preloaded target-
state cells; (4) interacting many-body bulk spectra (see [15] for filled-SSH extensions).
17

--- Page 18 ---
−4 −2 0 2 4
Bohr frequency ω (t1 = 0.37, t2 = 1.0)
Non-resonant
(δ = 3.0)
Resonant
(δ = 0.5)
(a) Spectral band separation vs. sk = 2δ collision
Logical ±δ (collides at sk = 2δ)
Isolated logical ±δ (gap t2 − t1)
Zero-to-bulk bands ±δ ± sk
Separated bands (δ > 2(t1 + t2))
2 4 6 8 10 12 14 16
log(1/τ) or log(1/r)
0
1
2
3
4
Refresh power (kBT = 1)
(b) 4D rapid-maintenance dichotomy & corridor law
Fixed-period P * τ  (a = 661/2500)
Periodic corridor Pper(r) vs. log(1/r)
Hamiltonian rotation (a = 0, finite limit)
Figure 2: (a) Bohr-frequency band diagram for t1 = 0.37, t2 = 1: when δ = 0.5 (2δ ∈
[t2 − t1, t2 + t1]), the reverse zero-to-bulk band −δ + sk collides with +δ; under the v2 non-
resonant gap δ = 3.0 > 2(t1 + t2), logical frequencies ±δ are isolated from all zero-to-bulk
bands by width-uniform margin t2 − t1 = 0.63. (b) Explicit 4D benchmark (a = 661/2500 vs.
a = 0 Hamiltonian rotation) confirming Theorem 3.1 and the periodic threshold-corridor law of
Theorem 3.2.
Falsification. The abstract singularity is falsified if any finite-dimensional GKLS generator with
γj > 0 and QLj
√ρ ̸= 0 fails to exhibit limτ ↓0 P ∗ τ / log(1/τ ) = kBT ∑ j γj ∥QLj √ρ∥2 2. The SSH
exponent law is conditional on (27) and the two-sided spectral envelope (38); modifying the tail
suppression rate q changes the asymptotic decay exponent strictly according to min{4m, 2m + q}.
A Short derivation of the resource-cell ledger
Let the global state prior to refresh be ρτ ⊗ γB ⊗ ⨂ j ωj , with total product Gibbs reference
Γtot = γ ⊗ γB ⊗ ⨂ j γRj at inverse temperature β = (kBT )−1. Any global unitary U commuting
with Htot = H + HB + ∑ j HRj preserves Γtot and therefore preserves the global relative entropy
D(Ω∥Γtot) = β[F (Ω) − F (Γtot)]. Denoting the post-unitary global state by Ωf with marginals
Ωf,S = ρ, Ωf,B , and Ωf,Rj , the multipartite identity
D(Ωf ∥Γtot) = D(ρ∥γ) + D(Ωf,B ∥γB ) +
∑
j
D(Ωf,Rj ∥γRj ) + Itot(Ωf ) (66)
(with total correlation Itot(Ωf ) ≥ 0 and bath excess free energy F ex B (Ωf,B ) = kBT D(Ωf,B ∥γB ) ≥
0) yields
Wτ :=
∑
j
[
F (ωj )−F (Ωf,Rj )
]
= F (ρ)−F (ρτ )+F ex B (Ωf,B )+kBT Itot(Ωf ) ≥ F (ρ)−F (ρτ ). (67)
A single fresh copy of the system prepared in ρ and swapped with ρτ via an energy-conserving
SWAP attains equality with F ex B = Itot = 0. For the dual-rail fermionic code of Section 5,
the canonical graded fermionic SWAP [7, 8] is parity-even, number-conserving, and energy-
conserving; on the odd-odd single-fermion sector its exchange sign (−1) is purely global and
cancels identically in conjugation U (·)U †.
References
[1] M. R. Grace and S. Guha. Perturbation theory for quantum information. arXiv:2106.05533,
2021.
18

--- Page 19 ---
[2] T. Kato. Perturbation Theory for Linear Operators. Springer, 1995. Reprint of the 1980
edition.
[3] F. G. S. L. Brand˜ao, M. Horodecki, J. Oppenheim, J. M. Renes, and R. W. Spekkens.
Resource theory of quantum states out of thermal equilibrium. Physical Review Letters,
111:250404, 2013. arXiv:1111.3882.
[4] G. Vacanti, C. Elouard, and A. Auff`eves. The work cost of keeping states with coherences
out of thermal equilibrium. arXiv:1503.01974, 2015.
[5] L. Eriksson. Maintenance is not restoration: Endpoint no-go theorems, exact SSH
resource horizons, and quantum rapid-replacement equality. AIRR.SCIENCE, https:
//airr.science/papers/ARR-2026-77MR0BB1E487CAYR/, 2026.
[6] W. P. Su, J. R. Schrieffer, and A. J. Heeger. Solitons in polyacetylene. Physical Review
Letters, 42:1698–1701, 1979.
[7] S. Szalay, Z. Zimbor´as, M. M´at´e, G. Barcza, C. Schilling, and ¨O. Legeza. Fermionic systems
for quantum information people. arXiv:2006.03087, 2020.
[8] N. T. Vidal, M. L. Bera, A. Riera, M. Lewenstein, and M. N. Bera. Quantum operations in
an information theory for fermions. Physical Review A, 104:032411, 2021. arXiv:2102.09074.
[9] E. B. Davies. Markovian master equations. Communications in Mathematical Physics,
39:91–110, 1974.
[10] H. Spohn. Entropy production for quantum dynamical semigroups. Journal of Mathematical
Physics, 19:1227–1230, 1978.
[11] K. M. R. Audenaert. A sharp continuity estimate for the von Neumann entropy. Journal of
Physics A: Mathematical and Theoretical, 40:8127–8136, 2007. arXiv:quant-ph/0610146.
[12] J. Guo, O. Hart, C.-F. Chen, A. J. Friedman, and A. Lucas. Designing open quantum
systems with known steady states: Davies generators and beyond. arXiv:2404.14538, 2024.
[13] H. Chen, Z. Ding, and R. Zhang. Overcoming the Lamb shift in system-bath interac-
tion models via KMS detailed balance: High-accuracy thermalization with time-bounded
interactions. arXiv:2604.15616, 2026.
[14] J. Kumar, A. Lazarides, and T. Ala-Nissila. Thermodynamics of coherence-selective quantum
reset protocols. arXiv:2604.17152, 2026.
[15] L. Eriksson. Many-body filling turns soft spectral leakage into a maintenance floor: Exact
filled-SSH sum rules and an interaction-stable obstruction. AIRR.SCIENCE, https://
airr.science/papers/ARR-2026-6YFENMGGBY9PPBF1/, 2026.
[16] L. Eriksson. Faithfulness, not algebra type, controls the rapid-maintenance singularity.
AIRR.SCIENCE, https://airr.science/papers/ARR-2026-6EVZ1F28PK8YDR6X/, 2026.
19
