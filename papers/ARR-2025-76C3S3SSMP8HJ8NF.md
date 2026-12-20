# The Conditional Maintenance Work Theorem: Multi-Cycle Battery-Assisted Power Lower Bounds, Exact Pinching and Non-Tracial Petz-Takesaki Decompositions, and Type I Factorization Obstructions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/](https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/ARR-2025-76C3S3SSMP8HJ8NF-v2.pdf](https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/ARR-2025-76C3S3SSMP8HJ8NF-v2.pdf)
- **AIRR Identifier:** `ARR-2025-76C3S3SSMP8HJ8NF` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Thermodynamics and Energy
- **Keywords:** Thermodynamics and Energy, quantum thermodynamics, coherence maintenance, battery-assisted thermal operations, entropy production, energy pinching, Petz-Takesaki conditional expectation, Type I factor factorization, Davies generator, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.38/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202576c3s3ssmp8hj8nf.v2](https://n2t.net/ark:/77985/a1arr202576c3s3ssmp8hj8nf.v2)

## How to Cite

> Lluis Eriksson (2026). The Conditional Maintenance Work Theorem: Multi-Cycle Battery-Assisted Power Lower Bounds, Exact Pinching and Non-Tracial Petz-Takesaki Decompositions, and Type I Factorization Obstructions. AIRR.SCIENCE, ARR-2025-76C3S3SSMP8HJ8NF (v2). https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/

```bibtex
@article{arr_2025_76c3s3ssmp8hj8nf,
  author  = {Lluis Eriksson},
  title   = {{The Conditional Maintenance Work Theorem: Multi-Cycle Battery-Assisted Power Lower Bounds, Exact Pinching and Non-Tracial Petz-Takesaki Decompositions, and Type I Factorization Obstructions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2025-76C3S3SSMP8HJ8NF (v2)},
  url     = {https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/},
}
```

## Abstract

We present a self-contained, formally verified revision (v2) of ARR-2025-76C3S3SSMP8HJ8NF, establishing exact operational lower bounds on the thermodynamic work and power required to sustain quantum coherence against uncontrolled Markovian open-system dynamics under battery-assisted thermal operations (BATOs), alongside explicit refutations and obstruction theorems that resolve every structural flaw identified in the archived first release. Work is defined as battery non-equilibrium free-energy consumption at bath temperature T > 0, W:= F_W(sigma_W) - F_W(sigma'_W) with F_X(sigma):= k_B T S(sigma || gamma_X). Resolving v1's finite-battery contradiction and multi-cycle correlation gap, we prove exact N-cycle work bounds for both Model I (fresh-battery tape, with exact fresh-copy SWAP tightness) and Model II (persistent reusable battery), where a global N-cycle S-W telescoping proof shows that final and decohered system-battery mutual informations enter strictly as nonnegative thermodynamic penalties, W_N^{pers} >= N[F_S(rho) - F_S(rho_{dt})] + k_B T I_{rho^{(N)}}(S:W) + k_B T sum_{k=1}^N Delta I_{dec}^{(k)}, yielding the finite-battery capacity ceiling and an explicit 2-cycle correlation-borrowing witness. We refute v1's unrestricted stroboscopic infimum via large-dt swaps (P_min = 0) and replace it with the Conditional Maintenance Work Theorem across continuous-holding, fixed-dt trajectory-integral, and eta-uniform holding regimes (with rational factor bound eta / (-ln(1 - eta)) >= 2(1 - eta)/(2 - eta)), together with epsilon-efficient and free-baseline extra-power laws. Separating Heisenberg conditional expectations E from Schrodinger preduals E_*, we unconditionally prove the block-factorized non-tracial Petz-Takesaki Pythagorean identity even when E != E^dagger and gamma_S not in A, prove arbitrary-degeneracy covariant Davies commutation Delta o L = L o Delta via ker(ad_{H_S}) + ran(ad_{H_S}) splitting, and prove the Finite-Dimensional Takesaki Type I Factor Factorization Theorem characterizing sigma-preserving expectations onto M_n (x) I_m by exact factorization sigma = sigma_A (x) sigma_B (retracting v1 Remark 7.4(i) via a faithful Werner-state obstruction and formulating the corrected Doplicher-Longo product-split blueprint). For qubit pure dephasing, we prove the global non-asymptotic bound C_loss_dot^Delta >= 2 Gamma_phi C^Delta via Maclaurin term domination, strict convexity, Gronwall envelope, and monotone rational enclosures, and refute v1 Corollary 8.2 via a zero-work thermal-bath swap correlation-erasure counterexample. All finite-dimensional algebraic, matrix, and partial-sum cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (65 audited declarations, -DwarningAsError=true, axioms strictly within [propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float exact SymPy/Fraction suite (7 suites, 8/8 pytest -W error) in public MIT repository lluiseriksson/conditional-maintenance-work-v2 (tag v1.0.2).

## Full Text

AIRR.SCIENCE · ARR-2025-76C3S3SSMP8HJ8NF v2 [Thermodynamics and...] 9 Dec 2026

The Conditional Maintenance Work Theorem:
Multi-Cycle Battery-Assisted Power Lower Bounds,
Exact Pinching and Non-Tracial Petz–Takesaki
Decompositions, and Type I Factorization Obstructions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
ARR-2025-76C3S3SSMP8HJ8NF (v2: December 9, 2026; v1: December 16, 2025)

Abstract
We present a self-contained, formally verified revision (v2) of ARR-2025-76C3S3SSMP8HJ8NF,
establishing exact operational lower bounds on the thermodynamic work and power required
to sustain quantum coherence against uncontrolled Markovian open-system dynamics under
battery-assisted thermal operations (BATOs), alongside explicit refutations and obstruction
theorems that resolve every structural flaw identified in the archived first release. Work
is defined as battery non-equilibrium free-energy consumption at bath temperature T > 0,
′
W := FW (σW ) − FW (σW
) with FX (σ) := kB T S(σ∥γX ) (in nats). Our main proved results are:
(i) Multi-Cycle Battery Accounting and S–W Correlation Telescoping: Resolving v1’s finitebattery contradiction and multi-cycle correlation gap, we prove exact N -cycle work bounds
for both Model I (fresh-battery tape, with exact fresh-copy SWAP tightness) and Model II
(persistent reusable battery), where a global N -cycle S–W telescoping proof shows that final
and decohered system–battery mutual informations enter strictly as nonnegative thermodyPN
(k)
namic penalties, WNpers ≥ N [FS (ρ) − FS (ρδt )] + kB T Iρ(N ) (S : W ) + kB T k=1 ∆Idec . We
(0)

deduce the finite-battery capacity ceiling N ≤ FW (σW )/[FS (ρ) − FS (ρδt )] and construct
an explicit 2-cycle correlation-borrowing witness demonstrating why single-cycle bounds
fail when cycles start correlated while global telescoping holds.
(ii) Unrestricted Stroboscopic Refutation and the Conditional Maintenance Work Theorem: We
prove that under v1’s unrestricted stroboscopic class (all δt > 0), fresh-copy swaps drive
(δt)
Pstrob (ρ) ≤ FS (ρ)/δt → 0, refuting v1’s Lemma 4.7 and Theorem 4.8. Replacing unrestricted optimization with fixed-δt, continuous-holding (δt → 0+ ), and η-uniform trajectoryholding regimes, we prove the Conditional Maintenance Work Theorem: exact continuousE
holding equality Pcont (ρ) = kB T σ(ρ) = kB T (ḞE (ρ) + Ċloss
(ρ)), diagonal/subalgebraE
contraction coherence bounds Pcont ≥ kB T Ċloss (ρ) (holding for all covariant Davies generators even with degenerate energy levels), finite-δt trajectory-integral bounds, and η-uniform
η
E
exponential-envelope bounds Pη ≥ kB T − ln(1−η)
κC E (ρ) ≥ kB T 2(1−η)
2−η κC (ρ), together
with ε-efficient and free-baseline extra-power laws.
(iii) Non-Tracial Petz–Takesaki Pythagoras and Type I Factorization Obstruction: Separating
Heisenberg conditional expectations E from Schrödinger preduals E∗ , we unconditionally
prove the block-factorized Petz–Takesaki Pythagorean identity even when E =
̸ E † and
γS ∈
/ A (with an explicit M2 ⊗M2 witness). We then prove the Finite-Dimensional Takesaki
Type I Factorization Theorem: a state σ on Mn ⊗ Mm admits a σ-preserving conditional
expectation onto Mn ⊗ Im if and only if σ = σA ⊗ σB (Iσ (A : B) = 0), explicitly retracting
v1’s vacuum-invariance claim (Remark 7.4(i)) via a faithful Werner-state obstruction and
formulating the corrected Doplicher–Longo product-split blueprint.
(iv) Global Non-Asymptotic Qubit Dephasing Laws and Corrected One-Shot Correlation Bounds:
∆
For qubit pure dephasing, we prove via Maclaurin term domination that Ċloss
(ρ) ≥
d2
∆
∆
2Γϕ C (ρ) holds globally (not merely as |c| → 0), prove strict convexity dt2 C (ρt ) > 0 and
monotone rational enclosures [LM (r2 ), UM (r2 )], and certify the δt = 10 refutation of v1’s

1


Corollary 5.2. Finally, we refute v1’s Corollary 8.2 via a zero-work thermal-bath swap
correlation-erasure counterexample and state the corrected one-shot correlation-creation
bound with distinct two-sided constants.
All algebraic, matrix-algebraic, multi-cycle, and series-enclosure cores are machinechecked in standalone zero-Mathlib Lean 4.36.0 (65 audited headline declarations,
-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice,
Quot.sound]), paired with an AST-audited zero-float exact rational/symbolic Python/SymPy
suite (7 suites, 8/8 pytest -W error) in public MIT repository https://github.com/lluis
eriksson/conditional-maintenance-work-v2.

Contents
1 Introduction
1.1 Complete Audit of Version 1 Flaws and Scope of Version 2 . . . . . . . . . . . . . .
1.2 Strict Epistemic Classification of Results . . . . . . . . . . . . . . . . . . . . . . . .

2
3
3

2 Operational Framework and Multi-Cycle Battery Models
2.1 Resolving the Multi-Cycle Battery Contradiction: Models I and II . . . . . . . . .

4
5

3 Energy Pinching and Non-Tracial Petz–Takesaki Expectations

7

4 The Conditional Maintenance Work Theorem
8
4.1 Uncontrolled Semigroup Dynamics and Refutation of Unrestricted Stroboscopic Infima 8
4.2 Rate Pythagoras and Covariant Davies Generators (Including Degeneracies) . . . .
9
4.3 The Conditional Maintenance Work Theorem . . . . . . . . . . . . . . . . . . . . . 10
4.4 Extra Power Against Efficient Population-Maintenance Baselines . . . . . . . . . . 11
5 Exact Qubit Pure-Dephasing Analysis: Global Bounds and Enclosures

12

6 Type I Factor Factorization Obstruction and Corrected Split Blueprint
6.1 Exact Finite-Dimensional Takesaki Factorization Theorem . . . . . . . . . . . . . .
6.2 Consequences for Continuum Type III Split Inclusions (Conditional Blueprint) . .

15
15
16

7 Corrected One-Shot Correlation Thermodynamics and Conditional Geometric
Scaling
16
7.1 Refutation of v1 Corollary 8.2 and Corrected One-Shot Creation Bounds . . . . . . 16
7.2 Corrected Conditional Geometric Maintenance Scaling and Operational Scope . . . 17
8 Formal Verification, Exact Zero-Float Suite, and Revision Ledger
8.1 Standalone Zero-Mathlib Lean 4.36.0 Formalization . . . . . . . . . . . . . . . . . .
8.2 AST-Audited Zero-Float Exact Python/SymPy Suite and Reproducibility . . . . .

1

18
18
18

Introduction

Maintaining quantum coherence against uncontrolled environmental dissipation is a quantitative
dynamical control problem: a thermal bath drives an open quantum system S toward its Gibbs
equilibrium γS , while a controller expends free energy from an explicit battery to hold a target
state ρ stationary or within a prescribed fidelity tolerance. Operational quantum thermodynamics
[2, 9] provides sharp single-shot inequalities relating free-energy changes to battery work, and
Spohn’s entropy-production theorem [11] governs the instantaneous dissipation rate of Markovian
quantum dynamical semigroups [5]. Translating these static and infinitesimal ingredients into
dynamical multi-cycle maintenance power bounds, however, exposes subtle pitfalls concerning

2


cycle-time optimization, battery capacity and system–battery correlations, non-tracial conditional
expectations, and operator-algebraic obstructions in Type I and Type III split inclusions.

1.1

Complete Audit of Version 1 Flaws and Scope of Version 2

The archived first deposit of ARR-2025-76C3S3SSMP8HJ8NF (internally marked as an earlier revision)
established valid static and t = 0 identities—single-step battery work monotonicity, energy-pinching
orthogonality, t = 0 rate differentiation, and the closed-form qubit pure-dephasing rate—and
transparently documented an earlier sign fix and unlinked-pairs infimum fix. However, independent
technical audit exposed four fatal structural defects and four additional technical gaps in the
archived manuscript:
(F1) Unrestricted stroboscopic cycle-time collapse (v1 Lemma 4.7, Thm. 4.8, Cor. 4.12, Thm. 4.16,
Prop. 4.20, Cor. 5.2, Thm. 6.3, Cor. 8.4): Including all cycle durations δt > 0 in Ctrl(ρ) and
taking Pmin = inf s∈Ctrl(ρ) P (s) confuses lim inf δt→0+ w(δt)/δt with inf δt>0 w(δt)/δt. Because
wmin (δt) = FS (ρ) − FS (ρδt ) ≤ FS (ρ), letting S decohere over large δt and swapping S with a
fresh battery copy achieves P ≤ FS (ρ)/δt → 0, yielding Pmin = 0 identically and invalidating
every dynamical lower bound in v1.
(F2) Inconsistent battery model and multi-cycle S–W correlations (v1 Defs. 2.2, 2.4, 2.5, 4.5):
Restricting W to a single finite-dimensional system forces FW (σW (0)) − FW (σW (t)) ≤
FW (σW (0)) < ∞, making asymptotic power P (s) ≤ 0 and Ctrl(ρ) = ∅ whenever σ(ρ) > 0.
Conversely, reusing an unbounded battery across cycles generates S–W correlations I(S :
W ) > 0 after cycle 1, invalidating per-cycle applications of product-input work bounds unless
a global N -cycle telescoping proof is supplied.
(F3) False one-shot correlation-erasure work bound (v1 Cor. 8.2) and unproved scaling (v1 Cor. 8.4):
Because joint free energy FS Env = FS + FEnv + kB T I(S : Env) increases with mutual
information, erasing correlations decreases joint free energy rather than costing positive
work. Swapping S with a thermal bath copy at ρS = γS reduces I(S : Env) to 0 at work
W = 0. Moreover, two-sided constants c1 ≤ c2 yield c1 L21 − c2 L20 , not cI [L20 − δ 2 ]+ , and
v1’s Corollary 8.4 omitted achievability, the −ε offset, uniform coherence floors, and Bessel
polynomial prefactors.
(F4) Takesaki obstruction in the Type III vacuum split blueprint (v1 Assump. 7.2, Remark 7.4(i)):
∼ N ⊗ (N ′ ∩ M ), so by Takesaki’s
For an intermediate Type I factor N ⊂ M = A(O2 ), M =
theorem [12] a vacuum-preserving conditional expectation Eω0 : M → N exists only if the
global vacuum ω0 factorizes across N and N ′ ∩ M , which fails for entangled relativistic vacua.
Nuclearity yields a product split state φsplit , not σtω0 -invariance of N .
Four secondary gaps in v1 are also closed completely here: (G1) separating Heisenberg vs.
Schrödinger conditional expectations (v1 Defs. 3.1–3.2 conflated trace-preservation with unitality/bimodularity, forcing E = E † and γS ∈ A); (G2) handling degenerate energy eigenspaces in
Davies generators (v1 Prop. 4.11 assumed classical diagonal decoupling); (G3) explicitly naming
the central Conditional Maintenance Work Theorem promised by the title and listing all hypotheses
(T > 0, Γϕ ≥ 0, removable singularity at r = 0); and (G4) upgrading verification from static
t = 0 floating-point checks to standalone Lean 4.36.0 machine-checked proofs plus an AST-audited
zero-float multi-cycle Python/SymPy suite.

1.2

Strict Epistemic Classification of Results

To preserve complete mathematical transparency, every claim in this paper falls into one of three
strictly separated tiers:
• (S1) Proved Finite-Dimensional Theorems (with Machine-Checked Algebraic/Matrix Cores): Theorems 2.4, 2.7, 2.8, 3.2, 3.3, 4.7 (The Conditional Maintenance Work Theorem), 4.10, 5.1, 6.1, 7.2, together with Propositions 4.5, 4.6, 4.11, 5.2, and
3


Corollaries 2.9, 4.12. Throughout, standalone Lean 4.36.0 machine-checks the ordered-field
thermodynamic, multi-cycle, concrete matrix-algebraic (K = 1), and Maclaurin partial-sum
cores (taking quantum relative-entropy unitary invariance, DPI, calculus, and infinite-series
limits as explicit hypotheses), while the AST-audited zero-float SymPy suite checks concrete
matrix logarithms and GKSL Lindblad generators.
• (S2) Proved Refutation and Obstruction Theorems: Theorems 4.3 (unrestricted stroboscopic collapse) and 7.1 (zero-work correlation erasure refuting v1 Cor. 8.2), Propositions 2.5,
2.10, 4.8, 5.3, and 6.2 (faithful entangled Werner-state obstruction).
• (S3) Conditional Continuum Blueprint and External Geometric Interfaces: Section 6.2 (corrected Doplicher–Longo product-split blueprint with explicit vacuum-to-split
mismatch S(ω0 ∥φsplit ); no new continuum Type III AQFT theorems are claimed) and Proposition 7.3 (explicitly conditioned on two-sided relaxation interfaces).

2

Operational Framework and Multi-Cycle Battery Models

Throughout Sections 2–7, all Hilbert spaces HX are finite-dimensional (dim HX < ∞), bath
temperature satisfies T > 0 with inverse temperature β := 1/(kB T ) > 0, and all logarithms are
natural (ln, entropies in nats).
Definition 2.1 (Gibbs state, relative entropy, and non-equilibrium free energy). For a finitedimensional system X with Hermitian Hamiltonian HX at temperature T > 0, the thermal Gibbs
state is γX := e−βHX / Tr(e−βHX ) > 0. For density operators ρ, σ ∈ S(HX ), the quantum relative
entropy is
(
Tr[ρ(ln ρ − ln σ)] if supp(ρ) ⊆ supp(σ),
S(ρ∥σ) :=
+∞
otherwise,
and the non-equilibrium free energy relative to γX is FX (σ) := kB T S(σ∥γX ) ≥ 0. For a bipartite
state ρXY , the mutual information is Iρ (X : Y ) := S(ρXY ∥ρX ⊗ ρY ) ≥ 0; for a tripartite state
ρXY Z , the multi-information is Iρ (X : Y : Z) := S(ρXY Z ∥ρX ⊗ ρY ⊗ ρZ ) ≥ 0.
Lemma 2.2 (Product-reference decomposition). For any joint state ρXY and full-rank reference
states σX , σY ,
S(ρXY ∥σX ⊗ σY ) = S(ρX ∥σX ) + S(ρY ∥σY ) + Iρ (X : Y ),
(1)
and analogously for three parties, S(ρXY Z ∥σX ⊗ σY ⊗ σZ ) = S(ρX ∥σX ) + S(ρY ∥σY ) + S(ρZ ∥σZ ) +
Iρ (X : Y : Z).
Proof. Expanding ln(σX ⊗ σY ) = ln σX ⊗ IY + IX ⊗ ln σY and using Tr[ρXY (ln σX ⊗ IY )] =
Tr[ρX ln σX ] gives S(ρXY ∥σX ⊗ σY ) − S(ρX ∥σX ) − S(ρY ∥σY ) = Tr[ρXY ln ρXY ] − Tr[ρX ln ρX ] −
Tr[ρY ln ρY ] = S(ρXY ∥ρX ⊗ ρY ) = Iρ (X : Y ). The tripartite case is identical.
Definition 2.3 (Battery-assisted thermal operation (BATO) and work consumption). A single-step
battery-assisted thermal operation on S (with thermal bath B in γB and battery W in σW ) is induced
by a global energy-conserving unitary U on HS ⊗ HB ⊗ HW , satisfying [U, HS + HB + HW ] = 0,
mapping the initial product state ρSBW := ρS ⊗γB ⊗σW to ρ′SBW := U ρSBW U † , with reduced final
′ := Tr
′
states ρ′S := TrBW (ρ′SBW ), ρ′B := TrSW (ρ′SBW ), and σW
SB (ρSBW ). The work consumed
from the battery is
′
W := FW (σW ) − FW (σW
).
(2)
Theorem 2.4 (Single-step BATO work bound and tightness characterization). For every single-step
BATO (Definition 2.3),
W − FS (ρ′S ) − FS (ρS ) = FB (ρ′B ) + kB T Iρ′ (S : B : W ) ≥ 0.


(3)

In particular, W ≥ FS (ρ′S ) − FS (ρS ), with equality if and only if ρ′B = γB (FB (ρ′B ) = 0) and
′ (I ′ (S : B : W ) = 0).
ρ′SBW = ρ′S ⊗ γB ⊗ σW
ρ
4


Proof. Since [U, HS + HB + HW ] = 0, U (γS ⊗ γB ⊗ γW )U † = γS ⊗ γB ⊗ γW . Unitary invariance of
quantum relative entropy yields S(ρ′SBW ∥γSBW ) = S(ρSBW ∥γSBW ). Applying Lemma 2.2 to both
sides, noting FB (γB ) = 0 and Iρ (S : B : W ) = 0 for the product input, gives FS (ρ′S ) + FB (ρ′B ) +
′ ) + k T I ′ (S : B : W ) = F (ρ ) + F (σ ). Rearranging produces (3). Since F (ρ′ ) ≥ 0,
FW (σW
S S
W
W
B B
B
ρ
Iρ′ (S : B : W ) ≥ 0, and kB T > 0, the sum vanishes iff both terms vanish; faithfulness of relative
′ . (Machine-checked: bato_single_step_
entropy implies ρ′B = γB and ρ′SBW = ρ′S ⊗ ρ′B ⊗ σW
exact_identity, bato_single_step_work_bound, bato_work_tight_iff.)
Proposition 2.5 (Refutation of v1’s work-sign convention). Under the sign convention Wv1 :=
′ )−F (σ ) used in the original December 2025 draft, the inequality W
FW (σW
v1 ≥ ∆FS fails: for a
W
W
reversible energy-conserving SWAP raising FS by 1 while draining FW by 1, Wv1 = −1 < 1 = ∆FS ,
whereas (3) gives W = 1 = ∆FS . Suite 1 of src/exact_verify.py certifies the same violation on
an exact 8-dimensional Pythagorean energy-conserving unitary on SBW . (Machine-checked: v1_
work_sign_error_counterexample.)

2.1

Resolving the Multi-Cycle Battery Contradiction: Models I and II

To eliminate the finite-battery contradiction and multi-cycle S–W correlation gap (Defect (F2))
cleanly, we formalize two distinct, internally consistent multi-cycle architectures for maintaining a
target state ρ ∈ S(HS ) under a fixed cycle period δt > 0 against a thermal CPTP free-evolution
channel Eδt (Eδt (γS ) = γS , writing ρδt := Eδt (ρ)).
Definition 2.6 (Multi-cycle stroboscopic battery models). Fix δt > 0 and a target state ρ ∈ S(HS ).
Model I: (Fresh-Battery Tape / Per-Cycle Register Bank). In each cycle k ∈ {1, . . . , N }, S evolves
freely under Eδt (ρ 7→ ρδt ) and is then restored to ρ via a single-step BATO using a fresh
finite-dimensional bath Bk in γBk and a fresh independent finite-dimensional battery
register Wk in σWk via an energy-conserving unitary Uk on SBk Wk . The N -cycle
cumulative work is
WNtape :=

N
X

′
FWk (σWk ) − FWk (σW
) ,
k


k=1
tape
and the asymptotic power is P
(s) := lim supN →∞ WNtape /(N δt).

Model II: (Persistent Reusable Battery W with Arbitrary S–W Correlations). A single finite(0)
(0)
dimensional battery register W is initialized in a product state ρSW = ρ ⊗ σW (Iρ(0) (S :
W ) = 0) and reused across cycles k = 1, . . . , N with fresh thermal baths Bk in γBk .
(k)
(k−1)
In cycle k, free evolution acts on S alone, ρ̃SW := (Eδt ⊗ idW )(ρSW ), followed by an
(k)
(k)
energy-conserving unitary Uk on SBk W yielding ρSW := TrBk [Uk (ρ̃SW ⊗ γBk )Uk† ] with
(k)
(0)
(N )
system marginal ρS = ρ. The N -cycle battery drain is WNpers := FW (σW ) − FW (σW ).
Theorem 2.7 (Model I N -cycle work bound and exact SWAP tightness). Every N -cycle Model I
maintaining protocol at period δt > 0 satisfies
WNtape ≥ N FS (ρ) − FS (ρδt ) ,


WNtape
FS (ρ) − FS (ρδt )
≥
N δt
δt

(N ≥ 1),

(4)

and hence P tape (s) ≥ [FS (ρ) − FS (ρδt )]/δt. Moreover, (4) is achieved with exact equality for every
N ≥ 1 and δt > 0 by choosing Wk ∼
= S (HWk = HS ), initializing σWk = ρ, and applying the
energy-conserving unitary Uk = SWAPS,Wk ⊗ IBk .
Proof. Each cycle k begins in the product state ρδt ⊗γBk ⊗σWk , so Theorem 2.4 applies independently
′ ) ≥ F (ρ) − F (ρ ). Summing over k = 1, . . . , N yields
to each cycle giving FWk (σWk ) − FWk (σW
S
S δt
k
(4). For Uk = SWAPS,Wk ⊗ IBk , [Uk , HS + HBk + HWk ] = 0 since HWk = HS ; after the swap,
′
ρ′S = ρ, σW
= ρδt , ρ′Bk = γBk , and Iρ′ (S : Bk : Wk ) = 0, saturating (3) in every cycle. (Machinek
checked: fresh_tape_n_cycle_work_bound, fresh_tape_avg_power_bound, fresh_tape_swap_
achieves_equality.)
5


In Model II, cycle 1 generally correlates S and W (Iρ(1) (S : W ) > 0), so Theorem 2.4 cannot
be invoked cycle-by-cycle for k ≥ 2. Nevertheless, telescoping the joint free energy FSW (τ ) :=
kB T S(τ ∥γS ⊗ γW ) yields an even stronger global inequality showing that S–W correlations cannot
reduce total N -cycle work.
Theorem 2.8 (Model II Exact N -Cycle Global S–W Telescoping Theorem). Let s be any N -cycle
(0)
(0)
Model II maintaining protocol starting from the product state ρSW = ρ ⊗ σW . Denote the per-cycle
(k)
(k)
correlation loss during free evolution by ∆Idec := Iρ(k−1) (S : W ) − Iρ̃(k) (S : W ). Then ∆Idec ≥ 0
for every k = 1, . . . , N , and
N
X


(0)
(N )
(k)
pers
WN = FW (σW ) − FW (σW ) ≥ N FS (ρ) − FS (ρδt ) + kB T Iρ(N ) (S : W ) + kB T
∆Idec
k=1

(5)

≥ N FS (ρ) − FS (ρδt ) .


(k)

(k−1)

Proof. In cycle k, free evolution Eδt ⊗ idW leaves the W -marginal invariant (ρ̃W = ρW
(k−1)
maps ρS
= ρ to ρδt . By Lemma 2.2,
(k−1)

(k)

) and

(k)

FSW (ρSW ) − FSW (ρ̃SW ) = FS (ρ) − FS (ρδt ) + kB T ∆Idec ,


and the data-processing inequality (DPI) for quantum relative entropy under the local CPTP
(k−1)
(k−1)
map Eδt ⊗ idW gives Iρ̃(k) (S : W ) = S((Eδt ⊗ idW )(ρSW )∥Eδt (ρ) ⊗ ρW ) ≤ Iρ(k−1) (S : W ), hence
(k)

∆Idec ≥ 0. Next, during the energy-conserving unitary Uk on SBk W , unitary invariance and
partial-trace DPI over Bk yield
FSW (ρ̃SW ) = FSBk W (ρ̃SW ⊗ γBk ) = FSBk W Uk (ρ̃SW ⊗ γBk )Uk† ≥ FSW (ρSW ).
(k)

(k)

(k)

(k−1)


(k)

(k)

(k)

Combining both steps gives FSW (ρSW ) − FSW (ρSW ) ≥ [FS (ρ) − FS (ρδt )] + kB T ∆Idec . Summing
k = 1, . . . , N telescopes the left-hand side to
(0)

(N )

(0) 

(N )

FSW (ρSW ) − FSW (ρSW ) = FS (ρ) + FW (σW ) − FS (ρ) + FW (σW ) + kB T Iρ(N ) (S : W ) ,


using Iρ(0) (S : W ) = 0. Moving kB T Iρ(N ) (S : W ) to the right yields (5). (Machine-checked:
persistent_battery_n_cycle_telescoping, persistent_battery_n_cycle_work_bound.)
Corollary 2.9 (Finite-battery capacity ceiling). In Model II, whenever FS (ρ) − FS (ρδt ) > 0
(0)
(N )
and the battery has finite initial free energy FW (σW ) < ∞, since FW (σW ) ≥ 0, the number of
sustainable maintenance cycles is strictly bounded by
(0)

N≤

FW (σW )
< ∞.
FS (ρ) − FS (ρδt )

(6)

Consequently, no single fixed finite-dimensional battery can sustain positive asymptotic power
(N → ∞): sustained asymptotic maintenance strictly requires either Model I (fresh battery tape) or
a family of finite batteries W (N ) whose capacity grows at least linearly with N . (Machine-checked:
finite_battery_max_cycles_bound, finite_battery_cannot_sustain_asymptotic_power.)
Proposition 2.10 (Single-cycle correlation-borrowing counterexample). If cycle 2 of a Model II
(1)
protocol begins from a correlated state ρSW with Iρ(1) (S : W ) > 0, the single-cycle battery drain
(1)

(2)

FW (σW ) − FW (σW ) can be strictly smaller than FS (ρ) − FS (ρδt ), violating cycle-wise Theorem 2.4.
Explicitly (Suite 2 of src/exact_verify.py), on a qubit S and 4-level battery W at H = 0
(γS = I2 /2, γW = I4 /4) with target ρ = diag(3/4, 1/4) and depolarizing noise E(ρ) = 34 ρ + 14 (I2 /2)
(ρdec = diag(11/16, 5/16)), preparing the correlated state p(1) (0, w) = 15/64, p(1) (1, w) = 1/64
(1)
(1)
(w ∈ {0, 1, 2}) and p(1) (0, 3) = 3/64, p(1) (1, 3) = 13/64 leaves σW = I4 /4 (FW = 0) and
6


7
8
Iρ(1) (S : W ) > 0. In cycle 2, applying the doubly stochastic thermal mixture 15
id + 15
X(w=3) —
where X(w=3) is the controlled bit-flip exchanging |0, 3⟩ ↔ |1, 3⟩ on the w = 3 fiber, purified into
an exact Model II energy-conserving unitary on SB2 W using an auxiliary 15-level bath register
P
P
(2)
B2 (HB2 = 0, γB2 = I15 /15) via U2 = 6b=0 ISW ⊗ |b⟩⟨b| + 14
b=7 X(w=3) ⊗ |b⟩⟨b|—restores ρS =
(2)

(2)

diag(3/4, 1/4) while keeping σW = I4 /4 (FW = 0), achieving Wcycle 2 = 0 < FS (ρ) − FS (ρdec ).
(1)
Yet global 2-cycle telescoping (5) holds strictly because preparing ρSW in cycle 1 consumed at
least [FS (ρ) − FS (ρdec )] + kB T Iρ(1) (S : W ). (Machine-checked: single_cycle_correlation_
borrowing_counterexample.)

3

Energy Pinching and Non-Tracial Petz–Takesaki Expectations

Version 1’s Definitions 3.1–3.2 conflated trace-preservation (a Schrödinger-picture property) with
unitality and A-bimodularity (Heisenberg-picture properties), accidentally forcing Hilbert–Schmidt
self-adjointness E = E † and γS ∈ A. We now separate the dual pictures rigorously and prove exact
Pythagorean identities in both the energy-pinching and non-tracial block-factorized settings.
Definition 3.1 (Heisenberg conditional expectation and Schrödinger predual). Let A ⊆ B(HS )
be a unital ∗-subalgebra and γS > 0 a faithful Gibbs state.
(a) A Heisenberg conditional expectation E : B(HS ) → A is a completely positive, unital (E(I) = I),
idempotent (E ◦ E = E) map satisfying the A-bimodule identity E(AXB) = A E(X) B for all
A, B ∈ A and X ∈ B(HS ). It is γS -preserving if Tr[γS E(X)] = Tr[γS X] for all X ∈ B(HS ).
(b) Its Schrödinger predual E∗ : B(HS ) → B(HS ) is the unique linear map satisfying Tr[E∗ (ρ)X] =
Tr[ρE(X)] for all ρ, X. Equivalently, E∗ is CPTP, idempotent, and satisfies E∗ (γS ) = γS iff E
is γS -preserving.
(c) The relative-entropy coherence of a state ρ with respect to E∗ is C E (ρ) := S(ρ∥E∗ (ρ))
(generalizing the standard basis-coherence measure of [1]).
Theorem 3.2 (Arbitrary-degeneracy energy pinching and Pinching Pythagoras). Let HS =
PB
b=1 Eb Πb be the spectral decomposition of HS into distinct eigenvalues E1 < · · · < EB with
orthogonal spectral projectors Πb (allowing arbitrary degeneracies rank Πb ≥ 1), and let A :=
P
{HS }′ = {X : XΠb = Πb X ∀b}. The energy pinching map ∆[X] := B
b=1 Πb XΠb is simultaneously
a γS -preserving Heisenberg conditional expectation onto A and its own Schrödinger predual (∆∗ =
∆). For every faithful state ρ > 0,
S(ρ∥γS ) = S(∆[ρ]∥γS ) + S(ρ∥∆[ρ]),

equivalently

FS (ρ) = FS (∆[ρ]) + kB T C ∆ (ρ).

(7)

Proof. Because Πb Πb′ = δbb′ Πb and b Πb = I, ∆ is CPTP, unital, idempotent, A-bimodule,
and Hilbert–Schmidt self-adjoint (Tr[A∆[B]] = Tr[∆[A]B]). Since ln ∆[ρ] ∈ A and ln γS =
−βHS −(ln Z)I ∈ A, self-adjointness gives Tr[(ρ−∆[ρ])(ln ∆[ρ]−ln γS )] = 0. Expanding S(ρ∥γS )−
S(∆[ρ]∥γS ) − S(ρ∥∆[ρ]) = Tr[(ρ − ∆[ρ])(ln ∆[ρ] − ln γS )] = 0 proves (7). (Algebraic core machinechecked for arbitrary degenerate block partitions: pinch_idempotent, pinch_trace_preserving,
pinch_unital, pinch_self_adjoint, pinch_bimodule, pinch_trace_orthogonality, pinch_
pythagoras_residual_zero.)
P

What happens when E is not self-adjoint and γS ∈
/ A? In v1’s Section 6, the generalE Pythagorean identity was posited as an unproved “Assumption 6.1.” In finite dimensions,
Takesaki’s structure theorem [12, 10] yields an unconditional proof for every block-factorized
γS -preserving expectation.
Theorem 3.3 (Unconditional Non-Tracial Petz–Takesaki Pythagorean Theorem). Let HS =
LK
LK
LK
k=1 (HAk ⊗ HBk ) and A =
k=1 (B(HAk ) ⊗ IBk ). Suppose γS =
k=1 pk (γAk ⊗ γBk ) > 0 (pk > 0,

7


k pk = 1, γAk , γBk full-rank density matrices, where γBk need not be maximally mixed). Define
the Heisenberg conditional expectation E : B(HS ) → A and its Schrödinger predual E∗ by

P

E(X) :=

K
M

idAk ⊗ωγBk (Pk XPk ) ⊗ IBk ,


E∗ (ρ) :=

k=1

K
M

TrBk (Pk ρPk ) ⊗ γBk ,

(8)

k=1

where Pk projects onto HAk ⊗ HBk and ωγBk (Y ) := Tr(γBk Y ). Then:
(i) E is a γS -preserving Heisenberg conditional expectation onto A, and E∗ is its exact Schrödinger
predual (Tr[E∗ (ρ)X] = Tr[ρE(X)]), with E∗ (γS ) = γS .
(ii) Whenever γBk ̸= dim 1HB IBk for some k, we have E ̸= E∗ and γS ∈
/ A (refuting v1’s conflation
k

of trace-preservation and unitality).
(iii) For every faithful state ρ > 0 on HS , the exact Pythagorean identity holds unconditionally:
S(ρ∥γS ) = S(E∗ (ρ)∥γS ) + S(ρ∥E∗ (ρ)).

(9)

Proof. Direct calculation establishes unitality, idempotence, A-bimodularity of E, exact duality
Tr[E∗ (ρ)X] = Tr[ρE(X)], and E∗ (γS ) = γS . Write ρAk := TrBk (Pk ρPk ) > 0. Taking matrix
logarithms block-by-block gives
ln E∗ (ρ) − ln γS =
=

K h
M
k=1
K
M

ln ρAk ⊗ IBk + IAk ⊗ ln γBk − ln(pk γAk ) ⊗ IBk + IAk ⊗ ln γBk


i

ln ρAk − ln(pk γAk ) ⊗ IBk ∈ A.


k=1

The non-tracial ln γBk terms cancel identically! Since Y := ln E∗ (ρ) − ln γS ∈ A satisfies E(Y ) =
Y , exact duality yields Tr[(ρ − E∗ (ρ))Y ] = Tr[ρY ] − Tr[ρE(Y )] = 0, proving (9). (Machinechecked on Mn ⊗ Mm : heisExpect_unital, heisExpect_idempotent, heisExpect_bimodule,
schrodPredual_trace_preserving, heis_schrod_exact_duality, non_tracial_pythagoras_
trace_orthogonality, and concrete M2 ⊗ M2 witness γB = diag(1/3, 2/3) in non_tracial_
expectation_not_self_adjoint_witness and Suite 5 of src/exact_verify.py.)

4

The Conditional Maintenance Work Theorem

4.1

Uncontrolled Semigroup Dynamics and Refutation of Unrestricted Stroboscopic Infima

Assumption 4.1 (Thermal Markovian semigroup and faithfulness). The uncontrolled dynamics
of S is a quantum dynamical semigroup ρt = etL (ρ) (t ≥ 0) with GKSL generator L possessing
the faithful Gibbs state γS > 0 as a stationary point, L(γS ) = 0. The target state ρ ∈ S(HS ) is
faithful (ρ > 0).
Definition 4.2 (Instantaneous dissipation rates). Under Assumption 4.1 and a γS -preserving
expectation (E, E∗ ) satisfying (9) (in particular E = ∆), define at t = 0:
d E
C (ρt )
.
dt
t=0
(10)
By Spohn’s theorem [11], t 7→ S(ρt ∥γS ) is nonincreasing, so σ(ρ) = − Tr[L(ρ)(ln ρ − ln γS )] ≥ 0.
σ(ρ) := −

d
S(ρt ∥γS )
,
dt
t=0

ḞE (ρ) := −

d
S(E∗ (ρt )∥γS )
,
dt
t=0

E
Ċloss
(ρ) := −

We first prove formally why v1’s unrestricted stroboscopic formulation collapsed to Pmin = 0.

8


Theorem 4.3 (Refutation of unrestricted stroboscopic maintenance (v1 Defect (F1))). Let
S
Ctrlunr (ρ) := δt>0 Ctrl(δt) (ρ) denote all Model I maintaining strategies across unrestricted refresh
periods δt > 0. Then for every target state ρ with finite FS (ρ) < ∞,
inf

s∈Ctrlunr (ρ)

P tape (s) = inf

δt>0

FS (ρ) − FS (ρδt )
= 0,
δt

(11)

regardless of how large σ(ρ) > 0 is. Furthermore, whenever t 7→ FS (ρt ) is strictly convex on [0, δt],
(δt)
the exact δt-stroboscopic swap power satisfies Pmin (ρ) = [FS (ρ) − FS (ρδt )]/δt < kB T σ(ρ) strictly
for every δt > 0.
Proof. By Theorem 2.7, for every δt > 0 the fresh-copy SWAP strategy sδt ∈ Ctrl(δt) (ρ) achieves
exact power P tape (sδt ) = [FS (ρ) − FS (ρδt )]/δt. Because FS (ρδt ) ≥ 0, for any ε > 0 taking
δt := (FS (ρ) + 1)/ε gives 0 ≤ P tape (sδt ) ≤ FS (ρ)/δt < ε, proving (11). If t 7→ FS (ρt ) is strictly
convex on [0, δt], its secant slope over [0, δt] is strictly less than its right-hand tangent slope
kB T σ(ρ) at t = 0. (Machine-checked: unrestricted_stroboscopic_collapse, stroboscopic_
swap_strictly_below_slope.)
Theorem 4.3 diagnoses the exact physical reason v1 failed: an unrestricted δt-stroboscopic
protocol is allowed to let S decohere completely for an arbitrarily long time and only flash back to
ρ at isolated instants t = N δt. Genuine state maintenance must constrain inter-cycle drift. We
therefore define three well-posed operational maintenance regimes.
Definition 4.4 (Fixed-δt, continuous-holding, and η-uniform holding power). Under Model I (or
Model II over finite horizon N with PNpers := WNpers /(N δt)):
(δt)

(i) Fixed-δt minimal stroboscopic power: Pmin (ρ; L, T ) := inf s∈Ctrl(δt) (ρ) P tape (s).
(δt)

(ii) Continuous-holding power: Pcont (ρ; L, T ) := lim inf δt→0+ Pmin (ρ; L, T ), corresponding to holding the state strictly at ρ with vanishing inter-cycle drift (supt≥0 ∥ρ(t) − ρ∥1 → 0).
(iii) η-uniform coherence-holding power: For η ∈ (0, 1) and a target with C E (ρ) > 0, let CtrlE
η (ρ)
be the set of Model I strategies whose refresh period δt > 0 keeps the inter-cycle coherence
above (1 − η)C E (ρ) for all t ∈ [0, δt] (equivalently C E (ρδt ) ≥ (1 − η)C E (ρ) when t 7→ C E (ρt )
is nonincreasing). Define PηE (ρ; L, T ) := inf s∈CtrlEη (ρ) P tape (s).

4.2

Rate Pythagoras and Covariant Davies Generators (Including Degeneracies)

Proposition 4.5 (Rate Pythagoras). Under Assumption 4.1 and any γS -preserving expectation
(E, E∗ ) satisfying (9) (in particular energy pinching E = ∆ or any block-factorized Petz–Takesaki
expectation of Theorem 3.3),
E
σ(ρ) = ḞE (ρ) + Ċloss
(ρ).
(12)
Proof. Since ρ > 0, ρt > 0 and E∗ (ρt ) > 0 on a neighborhood of t = 0, so all three terms in
S(ρt ∥γS ) = S(E∗ (ρt )∥γS ) + S(ρt ∥E∗ (ρt )) are smooth at t = 0. Differentiating at t = 0 yields
(12). (Algebraic split machine-checked: rate_pythagoras_split; symbolic zero-residual check in
Suite 4 of src/exact_verify.py.)
Proposition 4.6 (Davies generators: degenerate-block covariance and diagonal contraction). Let
L satisfy Assumption 4.1 and time-translation covariance [L, Ad(HS )] = 0 (satisfied by every
weak-coupling secular Davies generator [5], regardless of energy-level degeneracy). Then:
(i) (Exact pinching commutation, arbitrary degeneracy): ∆ ◦ L = L ◦ ∆ and ∆ ◦ etL = etL ◦ ∆ for
all t ≥ 0.
(ii) (Unconditional diagonal/block contraction): For every ρ > 0 and t ≥ 0, t 7→ S(∆[ρt ]∥γS ) =
S(etL (∆[ρ])∥γS ) is nonincreasing, so Ḟ∆ (ρ) = σ(∆[ρ]) ≥ 0 unconditionally.
9


(iii) (Non-degenerate specialization): If all eigenvalues E1 < · · · < Ed of HS are simple, ∆[ρ]
is strictly diagonal and etL |A is a classical detailed-balance Markov semigroup on energy
populations. When HS has degenerate eigenspaces (rank Πb > 1), diagonal populations within
a degenerate block can couple to intra-eigenspace coherences inside ∆[ρ] (verified explicitly on
a degenerate qutrit Davies generator in Suite 4 of src/exact_verify.py, where population
drift depends on ρ01 with nonzero coupling 1/10), yet (i) and (ii) still hold exactly.
Proof. Consider the commutator superoperator K(X) := [HS , X] on B(HS ). In an eigenbasis of
P
HS = B
b=1 Eb Πb (with distinct eigenvalues Eb ), K(X)ij = (Eblk(i) − Eblk(j) )Xij , so B(HS ) splits
into ker(K) = Ran(∆) and Ran(K) = ker(∆) (explicitly, any off-block operator X − ∆[X] equals
K(Z) with Zij := Xij /(Eblk(i) − Eblk(j) ) for blk(i) ̸= blk(j) and 0 otherwise). Time-translation
covariance [L, Ad(HS )] = 0 implies L ◦ K = K ◦ L (note that individual spectral projections Πb need
not commute with L when inter-level thermal jumps are present). Consequently, L preserves both
ker(K) = Ran(∆) and Ran(K) = ker(∆), whence ∆[L(X)] = ∆[L(∆[X])] + ∆[L(X − ∆[X])] =
L(∆[X]) + 0 = L(∆[X]) (machine-checked over arbitrary degenerate block partitions in pinch_
commutes_of_adH_covariance). Exponentiating gives ∆ ◦ etL = etL ◦ ∆. Part (ii) follows
immediately from Spohn’s monotonicity theorem (DPI for etL with fixed point γS ) applied to
∆[ρ].

4.3

The Conditional Maintenance Work Theorem

We now state and prove the central unified theorem of this work.
Theorem 4.7 (The Conditional Maintenance Work Theorem). Assume Assumption 4.1 and let
(E, E∗ ) be any γS -preserving conditional expectation satisfying the Pythagorean identity (9) (in
particular energy pinching E = ∆ or any block-factorized Petz–Takesaki expectation of Theorem 3.3).
Then:
(i) (Exact continuous-holding law and sharpness): For every faithful target ρ > 0,
E
Pcont (ρ; L, T ) = kB T σ(ρ) = kB T ḞE (ρ) + Ċloss
(ρ) ≥ 0,


(13)

where the lower bound holds for every Model I protocol (and every Model II finite-horizon
protocol per cycle in the δt → 0+ limit), and equality is achieved by Model I fresh-copy SWAP
protocols.
(ii) (Subalgebra-contraction coherence power bound): If t 7→ S(E∗ (ρt )∥γS ) is nonincreasing at
t = 0 (i.e. ḞE (ρ) ≥ 0; automatic for E = ∆ under every covariant Davies generator by
Proposition 4.6), then
E
Pcont (ρ; L, T ) ≥ kB T Ċloss
(ρ).
(14)
(iii) (Finite-δt trajectory-integral power bound): For every fixed period δt > 0,
(δt)

Pmin (ρ; L, T ) =

FS (ρ) − FS (ρδt )
kB T
=
δt
δt

Z δt
0

σ(ρu ) du ≥ kB T

inf σ(ρu ).

u∈[0,δt]

(15)

(iv) (η-uniform exponential-envelope holding bound): Suppose C E (ρ) > 0, t 7→ S(E∗ (ρt )∥γS ) is
nonincreasing on [0, ∞), and the uncontrolled coherence satisfies the upper envelope C E (ρt ) ≤
e−κt C E (ρ) for all t ≥ 0 and some κ > 0 (e.g. κ = 2Γϕ for qubit pure dephasing, Theorem 5.1).
1
1
Then for every η ∈ (0, 1), every strategy s ∈ CtrlE
η (ρ) obeys δt ≤ κ ln 1−η and satisfies the
explicit finite-η power lower bound
PηE (ρ; L, T ) ≥ kB T κ C E (ρ)

η
2(1 − η)
≥ kB T κ C E (ρ)
.
− ln(1 − η)
2−η

(16)

η
As η → 0+ , the prefactor − ln(1−η)
→ 1, recovering the continuous-holding floor; as η → 1− , it
vanishes continuously, recovering Theorem 4.3.

10


(δt)

Proof. By Theorem 2.7, for every δt > 0 the exact minimal δt-stroboscopic power is Pmin (ρ) =
[FS (ρ) − FS (ρδt )]/δt. By the fundamental theorem of calculus applied to the smooth trajectory
u 7→ FS (ρu ) (u ∈ [0, δt]),
FS (ρ) − FS (ρδt ) = −

Z δt
0

d
FS (ρu ) du = kB T
du

Z δt
0

σ(ρu ) du,

(δt)

proving (15). Taking δt → 0+ yields limδt→0+ Pmin (ρ) = kB T σ(ρ), and Proposition 4.5 gives
(13); in Model II, Theorem 2.8 yields the same lower bound WNpers /(N δt) ≥ [FS (ρ) − FS (ρδt )]/δt.
Part (ii) follows immediately from (13) and ḞE (ρ) ≥ 0. For part (iv), because ρ > 0 and γS > 0,
there exists α > 0 with ρ ≥ αγS , so positivity of etL and etL (γS ) = γS ensure ρt ≥ αγS > 0
(faithfulness persists for all t ≥ 0). Let s ∈ CtrlE
η (ρ) have cycle period δt > 0. The holding
E
E
−κδt
E
condition (1 − η)C (ρ) ≤ C (ρδt ) ≤ e
C (ρ) implies δt ≤ L/κ where L := − ln(1 − η) > 0. By
the Pythagorean identity (9) applied to the faithful state ρδt and monotonicity of S(E∗ (ρt )∥γS ),
FS (ρ) − FS (ρδt ) = FS (E∗ (ρ)) − FS (E∗ (ρδt )) + kB T C E (ρ) − C E (ρδt ) ≥ kB T C E (ρ) − C E (ρδt ) .


Using C E (ρδt ) ≤ e−κδt C E (ρ) together with the strict decrease of x 7→ (1 − e−x )/x on (0, ∞), we
obtain for every δt ∈ (0, L/κ]:
1 − e−κδt
1 − e−L
η
C E (ρ) − C E (ρδt )
≥ C E (ρ)
≥ C E (ρ)
= κ C E (ρ)
.
δt
δt
L/κ
− ln(1 − η)
Finally, for all η ∈ (0, 1),
− ln(1 − η) =

∞
X
ηk
k=1

k

≤η+

∞
1X
η2
η(2 − η)
ηk = η +
=
,
2 k=2
2(1 − η)
2(1 − η)

η
so − ln(1−η)
≥ 2(1−η)
establishing (16).
(Machine-checked core:
conditional_
2−η ,
maintenance_work_unconditional, conditional_maintenance_work_diagonal_contraction,
finite_cycle_integral_power_bound, eta_uniform_holding_power_bound, neg_log_one_
minus_upper_partial, eta_holding_factor_lower_bound.)

4.4

Extra Power Against Efficient Population-Maintenance Baselines

Proposition 4.8 (Vacuity of unlinked-pairs infima). For any fixed continuous-holding strategy
s maintaining ρ, appending battery-burning unitaries on Bk Wk (leaving S untouched) produces
valid strategies sdiag maintaining ∆[ρ] with arbitrarily large power P (sdiag ), so inf (s,sdiag ) [P (s) −
P (sdiag )] = −∞. (Machine-checked: unlinked_pairs_infimum_unbounded_below.)
Definition 4.9 (ε-efficient continuous-holding baseline and extra power). Assume ∆ ◦ etL = etL ◦ ∆
(population/block autonomy, Proposition 4.6), so σ(∆[ρ]) = Ḟ∆ (ρ). For ε ≥ 0, a continuous-holding
baseline sequence maintaining ∆[ρ] with power Pdiag is ε-efficient if Pdiag ≤ kB T σ(∆[ρ]) + ε. The
continuous-holding extra power is Pextra (ρ; L, T ) := Pcont (ρ; L, T ) − Pcont (∆[ρ]; L, T ).
Theorem 4.10 (Extra power against ε-efficient baselines). Under Assumption 4.1 and pinching
commutation ∆ ◦ etL = etL ◦ ∆, for every continuous-holding power P ≥ Pcont (ρ) and every
ε-efficient baseline power Pdiag ,
∆
P − Pdiag ≥ kB T Ċloss
(ρ) − ε.

(17)

∆ (ρ)), while P
Proof. By Theorem 4.7(i), P ≥ kB T (Ḟ∆ (ρ)+Ċloss
diag ≤ kB T Ḟ∆ (ρ)+ε by Definition 4.9.
Subtracting gives (17). (Machine-checked: extra_power_epsilon_efficient_baseline.)

11


Proposition 4.11 (Free baseline: stationary pinched target). Assume Assumption 4.1, L(∆[ρ]) = 0,
and ∆[L(ρ)] = 0 (both hold automatically for pure dephasing). Then the do-nothing strategy
maintains ∆[ρ] at zero power, Pcont (∆[ρ]) = 0, Ḟ∆ (ρ) = 0, and
∆
Pextra (ρ; L, T ) = Pcont (ρ; L, T ) = kB T σ(ρ) = kB T Ċloss
(ρ).

(18)

Proof. L(∆[ρ]) = 0 implies etL (∆[ρ]) = ∆[ρ], so Pcont (∆[ρ]) = kB T σ(∆[ρ]) = 0 by Theorem 4.7(i), and ∆[L(ρ)] = 0 yields Ḟ∆ (ρ) = 0. (Machine-checked: extra_power_free_baseline_
stationary_pinched.)
Corollary 4.12 (Difference of infima and Model I achievability). Under Assumption 4.1 and
pinching commutation ∆ ◦ etL = etL ◦ ∆, within Model I (where fresh-copy SWAP achieves
Pcont (∆[ρ]) = kB T σ(∆[ρ]) by Theorem 2.7), the difference of infima satisfies unconditionally
∆
Pextra (ρ; L, T ) = Pcont (ρ; L, T ) − Pcont (∆[ρ]; L, T ) = kB T Ċloss
(ρ).

(19)

Remark 4.13 (Correction to v1 Remark 4.19 and coherence-reference tape interpretation). Version 1’s Remark 4.19 speculated that achieving the classical population floor Pcont (∆[ρ]) =
kB T σ(∆[ρ]) required unproved slow-driving stochastic control. In Model I, fresh-copy battery
registers Wk ∼
= S prepared in ∆[ρ] with Uk = SWAPS,Wk achieve Pcont (∆[ρ]) = kB T σ(∆[ρ])
directly (and likewise fresh copies of ρ achieve Pcont (ρ) = kB T σ(ρ), functioning operationally as a
pre-prepared coherence-reference tape rather than an incoherent energy reservoir). Only if one
restricts the control set to forbid pre-prepared copies of ∆[ρ] (e.g. permitting only energy-eigenstate
work batteries) does achievability of kB T σ(∆[ρ]) become an additional hypothesis (Landauer
achievability, machine-checked in extra_power_landauer_achievable).

5

Exact Qubit Pure-Dephasing Analysis: Global Bounds and
Enclosures

Consider a non-degenerate qubit (d = 2, Hamiltonian HS = diag(E0 , E1 ) with E0 ̸= E1 so energy
pinching ∆[ρ] = diag(p, 1 − p) is strictly diagonal) in its energy eigenbasis with faithful state
!

ρ=

p
c
,
c̄ 1 − p

p ∈ (0, 1),

|c| <

q

p(1 − p),

Bloch coordinates z := 2p − 1 ∈ (−1, 1), u := 4|c|2 ≥ 0, and Bloch radius r := z 2 + 4|c|2 ∈ [0, 1).
Under pure dephasing at rate Γϕ ≥ 0, p(t) = p is constant and c(t) = c e−Γϕ t , so u(t) = u e−2Γϕ t ,
L(∆[ρ]) = 0, and ∆[L(ρ)] = 0.
Define the smooth analytic function Φ : [0, 1) → [1, ∞) by

√
1
1+ x

∞

k
X
√ ln
√
if x ∈ (0, 1),
x
Φ(x) :=
(20)
= 2 x 1− x

2k + 1 
k=0
1
if x = 0,
p

which resolves the removable singularity at r = 0 ((p, c) = (1/2, 0)) smoothly.
Theorem 5.1 (Global Non-Asymptotic Qubit Pure-Dephasing Law and Strict Convexity). For
every faithful qubit state ρ (r ∈ [0, 1)) under pure dephasing at rate Γϕ ≥ 0 and bath temperature
T > 0:
(i) (Exact continuous-holding power):
∆
Pextra (ρ) = Pcont (ρ) = kB T Ċloss
(ρ) = 4kB T Γϕ |c|2 Φ(r2 ) = kB T

with continuous limit 0 at r = 0.
12

2Γϕ |c|2 1 + r
ln
,
r
1−r

(21)


(ii) (Global non-asymptotic rate-to-coherence inequality): For every faithful qubit state (not merely
as |c| → 0),
∆
Ċloss
(ρ) ≥ 2Γϕ C ∆ (ρ),
(22)
with strict inequality whenever c ̸= 0 and Γϕ > 0.
(iii) (Strict convexity and finite-δt secant drop): For c ̸= 0 and Γϕ > 0,
r2 + z 2 1 + r
d2 ∆
4|c|2
= 4Γ2ϕ |c|2
C (ρt )
ln
+ 2
> 0.
2
3
2)
dt
2r
1
−
r
r
(1
−
r
t=0
"

#

(23)

(δt)

Hence t 7→ C ∆ (ρt ) is strictly convex on [0, ∞), and for every finite δt > 0, Pmin (ρ) < Pcont (ρ)
strictly.
(iv) (Global Gronwall envelope and η-uniform holding bound): For all t ≥ 0, C ∆ (ρt ) ≤
e−2Γϕ t C ∆ (ρ). Moreover, whenever Γϕ > 0 and c ̸= 0 (so C ∆ (ρ) > 0), for every δt > 0,
(δt)

Pmin (ρ) ≥ 2kB T Γϕ C ∆ (ρ)

1 − e−2Γϕ δt
,
2Γϕ δt

(24)

and for every η ∈ (0, 1), the η-uniform coherence-holding power satisfies
Pη∆ (ρ) ≥ 2kB T Γϕ C ∆ (ρ)

2(1 − η)
η
≥ 2kB T Γϕ C ∆ (ρ)
.
− ln(1 − η)
2−η

(25)

x2k
k=1 2k(2k−1) for x ∈ (−1, 1). Since ρ has
eigenvalues (1 ± r)/2 and ∆[ρ] has eigenvalues (1 ± z)/2, C ∆ (ρ) = S(∆[ρ]) − S(ρ) = f (r) − f (|z|) =
1−x
Proof. Let f (x) := 1+x
2 ln(1 + x) + 2 ln(1 − x) =

P∞

g(u) where

g(u) :=

∞
X
(z 2 + u)k − z 2k
k=1

2k(2k − 1)

g ′ (u) =

,

∞
X
(z 2 + u)k−1
k=1

1
= Φ(z 2 + u).
2(2k − 1)
2

∆ (ρ) = 2Γ ug ′ (u) = 4Γ |c|2 Φ(r 2 ), proving
Differentiating C ∆ (ρt ) = g(ue−2Γϕ t ) at t = 0 gives Ċloss
ϕ
ϕ
(21) via Proposition 4.11.
For (22), we apply the elementary algebraic telescopic identity for a := z 2 ≥ 0, u ≥ 0, and
every k ≥ 1:

(a + u)k − ak = u

k−1
X

(a + u)j ak−1−j ≤ k u (a + u)k−1 ,

j=0

with strict inequality for every k ≥ 2 when u > 0. Dividing by 2k(2k − 1) > 0 and summing
′ (u) for every partial sum M ≥ 1 (strict for M ≥ 2, u > 0).
over k = 1, . . . , M gives gM (u) ≤ ugM
∆ (ρ) globally!
Letting M → ∞ proves C ∆ (ρ) = g(u) ≤ ug ′ (u) = 2Γ1ϕ Ċloss
2

d
∆
2
′
2 ′′
Differentiating g(u(t)) twice at t = 0 yields dt
2 C (ρt )|t=0 = 4Γϕ (ug (u) + u g (u)), which
simplifies directly to (23) (verified symbolically in Suite 3 of src/exact_verify.py). Finally,
d ∆
(22) along the trajectory reads − dt
C (ρt ) ≥ 2Γϕ C ∆ (ρt ), so Gronwall’s lemma gives C ∆ (ρt ) ≤
−2Γ
t
∆
e ϕ C (ρ), yielding (24) and (25) via Theorem 4.7(iv). (Series/convexity core machine-checked:
powF_sub_le_mul_pred, qubit_series_global_rate_ge_coherence, qubit_series_strict_
rate_gt_coherence, qubit_series_deriv_strictly_increasing, qubit_series_secant_lt_
tangent.)
∆ (ρ)). For every M ≥ 1 and
Proposition 5.2 (Monotone rational enclosures for Φ(r2 ) and Ċloss
x = r2 ∈ [0, 1), define the rational lower and upper enclosures

LM (x) :=

M
−1
X

xk
,
2k + 1
k=0

UM (x) := LM (x) +
13

xM
.
(2M + 1)(1 − x)

(26)


(b) Uniform η-Holding Factor & Rational Bounds

Δ

̇ = 1 ln 3 ≈ 0.2747
Continuous floor kBTCloss
4
(δt)
Exact swap power Pstrob
(ρ)
Gronwall lower bound 2ΓϕC Δ 1 −2eΓ δt
Large-δt envelope C Δ(ρ)/δt → 0

0.30

−2Γϕδt

ϕ

Power P/(kBTΓϕ)

0.25
0.20
0.15

δt = 10: P ≈ 0.01308 < 0.0131

0.10

(refutes v1 Cor. 5.2)

0.05
0.00

0

2

4

6

8

Refresh cycle period δt (units of Γϕ )

Dimensionless holding factor Pη/(2kBTΓϕC Δ)

(a) Stroboscopic Power Collapse vs Continuous Holding
1.0
0.8
0.6
0.4

0.0

10

Certified rational band [ 2(12 −−ηη) , 2 +2 η ]
Exact η-holding factor η/(−ln(1 − η))
Machine-checked LB 2(1 − η)/(2 − η)
Machine-checked UB 2/(2 + η)

0.2

0.0

−1

0.2

0.4

0.6

0.8

Allowed fractional coherence drift η ∈ (0, 1)

1.0

(δt)

Figure 1: (a) Exact stroboscopic swap power Pstrob (ρ) versus cycle duration δt for qubit pure
(δt)
dephasing at (p, c, Γϕ , kB T ) = (1/2, 1/4, 1, 1): strict convexity drives Pstrob < Pcont = 14 ln 3 ≈
0.2747 for every δt > 0 and collapses to 0 as δt → ∞ (marking the certified δt = 10 refutation
point P < 0.0131), bounded below by the global Gronwall curve (24). (b) Dimensionless η-uniform
holding factor η/(− ln(1 − η)) bracketed by the machine-checked rational bounds [2(1 − η)/(2 −
η), 2/(2 + η)].
Then 1 ≤ LM (x) ≤ LM +1 (x) ≤ Φ(x) ≤ UM +1 (x) ≤ UM (x) with enclosure width UM (x) − LM (x) =
xM
(2M +1)(1−x) . In particular (M = 1),
!

4Γϕ |c|

2

∆
≤ Ċloss
(ρ) ≤ 4Γϕ |c|2

r2
1+
.
3(1 − r2 )

Proof. Since 2k + 1 ≥ 2M + 1 for all k ≥ M , the nonnegative tail

(27)

xk
k=M 2k+1 is bounded above by

P∞

P∞
1
xM
k
k=M x = (2M +1)(1−x) . Monotonicity UM +1 (x) ≤ UM (x) follows from the exact identity
2M +1
2xM +1
UM (x) − UM +1 (x) = (2M +1)(2M
+3)(1−x) ≥ 0. (Machine-checked: atanhLower_mono, atanhUpper_

antimono, atanh_bracket_valid, qubit_rate_closed_form_rational_bracket.)
Proposition 5.3 (Certified large-δt refutation of v1 Corollary 5.2). At (p, c, Γϕ , kB T ) =
(1/2, 1/4, 1, 1) we have z = 0, r2 = 1/4, 4Γϕ |c|2 = 1/4, C ∆ (ρ) = 34 ln 3 − ln 2 ∈ (0.1308, 0.1309),
and Pcont (ρ) = 14 ln 3 ∈ (0.2746, 0.2747) (note that Φ(1/4) = ln 3, so 4Γϕ |c|2 Φ(1/4) = 14 ln 3). Using
13
1
purely rational arithmetic (zero floats), L2 (1/4) = 13/12 certifies Pcont (ρ) > 14 · 12
= 13
48 > 4 , while
25
1
377
∆
the degree-2 Maclaurin sum plus geometric tail certifies C (ρ) ≤ 192 + 1440 = 2880 (simultaneously
377
390
< 1440
certifying 2Γϕ C ∆ (ρ) ≤ 1440
= 13
48 < Pcont (ρ)), so at δt = 10 the fresh-copy SWAP strategy
satisfies
C ∆ (ρ)
377
131
(10)
Pmin (ρ) <
≤
<
= 0.0131 ≪ 0.2746 < Pcont (ρ),
10
28800
10000
directly refuting v1’s Corollary 5.2 under unrestricted δt > 0 by more than a factor of 20 (Figures 1
and 2). (Machine-checked: qubit_large_dt_counterexample_rational_cert and Suite 3 of
src/exact_verify.py.)

14


Δ

(a) Global Rate-to-Coherence Ratio Ċloss/(2ΓϕC Δ)
3.5

|z| = 0.0

Δ

Logarithmic amplification factor Φ(r2)

|z| = 0.3

Ratio Ċloss(ρ)/(2ΓϕC Δ(ρ))

(b) Monotone Rational Enclosures for Φ(r2)

|z| = 0.6

3.0

|z| = 0.8

Global lower bound 1 (Thm. 5.1)

2.5
2.0
1.5
1.0

M = 1 bracket [1, 1 + r 2/(3(1 − r 2))]

2.4

M = 2 bracket [L2(r 2), U2(r 2)]
M = 4 bracket [L4(r 2), U4(r 2)]

2.2

Exact Φ(r2) = 2r1 ln 11 +− rr

2.0
1.8
1.6
1.4
1.2
1.0

0.0

0.2

0.4

0.6

Bloch radius r = √ z2 + 4|c|2

0.8

0.0

0.1

0.2

0.3

0.4

0.5

Bloch radius r

0.6

0.7

0.8

∆ (ρ)/(2Γ C ∆ (ρ)) ≥ 1 across Bloch
Figure 2: (a) Global non-asymptotic rate-to-coherence ratio Ċloss
ϕ
radius r ∈ [0, 0.96] for |z| ∈ {0, 0.3, 0.6, 0.8}, illustrating Theorem 5.1(ii). (b) Monotone rational
1
enclosure bands [LM (r2 ), UM (r2 )] for Φ(r2 ) = 2r
ln 1+r
1−r at M = 1, 2, 4 (Proposition 5.2).

6

Type I Factor Factorization Obstruction and Corrected Split
Blueprint

6.1

Exact Finite-Dimensional Takesaki Factorization Theorem

Version 1’s Section 7 posited an intermediate Type I factor N in a split inclusion A(O1 ) ⊂
N ⊂ A(O2 ) =: M carrying a vacuum-preserving conditional expectation Eω0 : M → N , and
Remark 7.4(i) asserted this followed from nuclearity. We now prove cleanly in finite dimensions
why this is mathematically impossible for any entangled state.
Theorem 6.1 (Finite-Dimensional Takesaki Type I Factor Factorization Theorem). Let M =
Mn (C) ⊗ Mm (C) (n, m ≥ 1) and let N = Mn (C) ⊗ Im ⊂ M be a Type I subfactor.
(i) (Product form of conditional expectations): Every unital N -bimodule map E : M → N has
the form E(X ⊗ Y ) = ψ(Y ) (X ⊗ Im ) for a unique linear functional ψ : Mm (C) → C with
ψ(Im ) = 1.
(ii) (Exact factorization equivalence): A state σ ∈ S(Cn ⊗ Cm ) (Tr σ = 1) satisfies Tr[σE(X)] =
Tr[σX] for some unital N -bimodule conditional expectation E : M → N if and only if σ
factorizes as a product state:
σ = TrB (σ) ⊗ TrA (σ)

equivalently Iσ (A : B) = 0 .


(28)

Proof. For (i), fix Y ∈ Mm (C) and write E(In ⊗ Y ) = AY ⊗ Im ∈ N . For every matrix unit
Epq ∈ Mn (C), the left and right N -bimodule properties give
(Epq AY ) ⊗ Im = (Epq ⊗ Im )E(In ⊗ Y ) = E(Epq ⊗ Y ) = E(In ⊗ Y )(Epq ⊗ Im ) = (AY Epq ) ⊗ Im ,
so AY commutes with all Epq , hence AY = ψ(Y )In for a scalar ψ(Y ) := (AY )00 . Then E(X ⊗ Y ) =
(X ⊗ Im )E(In ⊗ Y ) = ψ(Y )(X ⊗ Im ).
For (ii), if σ is preserved by E, testing on X = Eji ⊗ Eba gives
σia,jb = Tr[σ(Eji ⊗ Eba )] = Tr[σE(Eji ⊗ Eba )] = ψ(Eba ) Tr[σ(Eji ⊗ Im )] = ψ(Eba ) (TrB σ)ij .
Setting i = j and summing over i uses Tr(TrB σ) = Tr σ = 1 to identify ψ(Eba ) = (TrA σ)ab ,
hence σia,jb = (TrB σ)ij (TrA σ)ab . Conversely, if σ = σA ⊗ σB , then E := EσB from (8) is a
15


σ-preserving conditional expectation onto N . (Machine-checked over arbitrary OrdField F:
mat_commuting_with_all_units_is_scalar, bimodule_expectation_product_form, typeI_
factor_expectation_iff_factorized_state.)
Proposition 6.2 (Faithful entangled Werner-state obstruction). On M2 (C) ⊗ M2 (C), the faithful
entangled Werner state
1
1
σW := |Φ+ ⟩⟨Φ+ | + I4
2
8

|Φ+ ⟩ = √12 (|00⟩ + |11⟩)


has strictly positive eigenvalues (5/8, 1/8, 1/8, 1/8), exact mutual information IσW (A : B) =
5
8 ln 5 − ln 2 > 0, off-diagonal entry (σW )00,11 = 1/4 ̸= 0 = (TrB σW )01 (TrA σW )01 , and admits no
σW -preserving conditional expectation onto M2 (C) ⊗ I2 . (Machine-checked: entangled_werner_
state_no_preserving_expectation and Suite 6 of src/exact_verify.py.)

6.2

Consequences for Continuum Type III Split Inclusions (Conditional
Blueprint)

Remark 6.3 (Retraction of v1 Remark 7.4(i) and Corrected Product-Split Blueprint). Theorem 6.1
is the finite-dimensional avatar of Takesaki’s theorem [12, 13]: for any Type I intermediate factor
N inside a Type III local algebra M = A(O2 ), we have M ∼
= N ⊗ (N ′ ∩ M ), so N is σtω0 -invariant
(equivalently, admits a faithful normal ω0 -preserving conditional expectation Eω0 : M → N ) if and
only if ω0 factorizes across N and N ′ ∩M . In relativistic QFT (e.g. concentric double cones O1 ⋐ O2
W
in conformal QFT, where σtω0 sweeps O1 along the timelike diameter so t σtω0 (A(O1 )) = A(O2 ) is
Type III1 ), the global vacuum ω0 is entangled and cannot factorize. We therefore explicitly retract
v1’s Assumption 7.2 and Remark 7.4(i).
The mathematically valid conditional blueprint uses the canonical Doplicher–Longo split product
state φsplit := ω0 |A(O1 ) ⊗ ω0 |A(O2 )′ (which exists under Buchholz–Wichmann nuclearity [6, 4, 3]
and does factorize across N and N ′ ∩ M ):
(a) Because φsplit factorizes across N and N ′ ∩ M , a canonical φsplit -preserving conditional
expectation Eφsplit : M → N does exist, defining the split-relative coherence Csplit (ω) :=
SAraki (ω∥ω ◦ Eφsplit ) and satisfying the Araki–Petz identity relative to φsplit : S(ω∥φsplit ) =
S(ω ◦ Eφsplit ∥φsplit ) + Csplit (ω).
(b) Relating φsplit back to the true global vacuum ω0 introduces an irreducible collar entanglement offset governed by the split mutual information S(ω0 ∥φsplit ) (finite on finite-mode
lattice/Gaussian regularizations, as analyzed rigorously in the upgraded companion work [7]).
No new continuum Type III AQFT proofs (Haagerup Lp dynamics, unbounded Hamiltonian domain
control, or continuum semigroup differentiation) are claimed here; all proved operator-algebraic
theorems in this manuscript are strictly finite-dimensional.

7

Corrected One-Shot Correlation Thermodynamics and Conditional Geometric Scaling

7.1

Refutation of v1 Corollary 8.2 and Corrected One-Shot Creation Bounds

Version 1’s Corollary 8.2 asserted without proof that reducing a system–environment correlation
proxy from Leak(ϵ) to δ via a thermal operation costs work W ≥ kB T cI [Leak(ϵ)2 − δ 2 ]+ . We now
prove this claim is false as stated and establish the true operational law.
Theorem 7.1 (Zero-work correlation erasure counterexample (refuting v1 Corollary 8.2)). Let
S and Env be identical qubits with HS = HEnv = diag(0, 1) and Gibbs state γ = diag(3/4, 1/4).

16


Prepare the entangled Gibbs-purified state |Ψγ ⟩ = 3/4 |00⟩ + 1/4 |11⟩ on S Env, which has
thermal marginals ρS = γS , ρEnv = γEnv , and strictly positive mutual information
p

p

3 4 1
Iρ (S : Env) = 2S(γ) = 2
ln + ln 4 > 1 nat.
4 3 4


Applying the energy-conserving unitary U = SWAPS,B ⊗ IEnv with a thermal bath copy γB = γS
(no battery needed, W = 0) satisfies [U, HS + HB + HEnv ] = 0, preserves both marginals ρ′S = γS
and ρ′Env = γEnv , and maps ρS Env to γS ⊗ γEnv , reducing Iρ′ (S : Env) to 0 at work cost W = 0.
(Machine-checked: oneshot_zero_work_correlation_erasure_counterexample and Suite 7 of
src/exact_verify.py.)
Theorem 7.2 (Corrected one-shot joint work identity and two-sided correlation-creation bound).
For any single-step BATO on composite S Env B W starting from ρS Env ⊗ γB ⊗ σW ,
W ≥ ∆FS + ∆FEnv + kB T Iρ′ (S : Env) − Iρ (S : Env) .

(29)


In particular, creating correlations at fixed marginals (∆FS = ∆FEnv = 0) costs positive work,
whereas erasing correlations lowers joint free energy and can release up to kB T Iρ (S : Env) of
extractable work. Furthermore, under a two-sided quadratic interface c1 L2 ≤ I(S : Env) ≤ c2 L2
with distinct constants 0 < c1 ≤ c2 , raising the proxy from Linit to Ltarget at fixed marginals obeys
(30)

W ≥ kB T c1 L2target − c2 L2init ,


p

which becomes positive only once Ltarget > c2 /c1 Linit (explicitly falsifying v1’s common-constant
factor cI [L20 − δ 2 ]+ when c1 < c2 ; e.g. c1 = 1/2, c2 = 2, L0 = 1, δ = 3/4 gives L20 − δ 2 = 7/16 >
0 yet c1 L20 − c2 δ 2 = −5/8 < 0). (Machine-checked: oneshot_joint_work_bound, oneshot_
correlation_creation_bound.)
Proof. Applying Lemma 2.2 to S Env B W with product reference γS ⊗ γEnv ⊗ γB ⊗ γW gives
′
FS Env B W (ρ) = FS + FEnv + kB T Iρ (S : Env) + FW initially and FS Env B W (ρ′ ) = FS′ + FEnv
+
′
′
kB T Iρ′ (S : Env) + FB + FW + kB T Iρ′ (S Env : B : W ) finally. Unitary invariance yields (29), and
substituting Iρ′ ≥ c1 L2target , Iρ ≤ c2 L2init yields (30).

7.2

Corrected Conditional Geometric Maintenance Scaling and Operational
Scope

Proposition 7.3 (Corrected conditional geometric maintenance-power scaling (replacing v1
Cor. 8.4)). Suppose a family of finite-dimensional systems indexed by collar width ϵ > 0 (mass gap
m > 0) satisfies Assumption 4.1, pinching commutation ∆ ◦ etLϵ = etLϵ ◦ ∆, a uniform coherence
floor C ∆ (ρϵ ) ≥ C0 > 0, and an uncontrolled decay bound C ∆ (etLϵ (ρϵ )) ≤ e−κ(ϵ)t C ∆ (ρϵ ) with
two-sided Bessel interface
b (mϵ)β Kν (mϵ) ≤ κ(ϵ) ≤ B (mϵ)β Kν (mϵ)

(B ≥ b > 0, β ≥ 0).

Then:
(i) Against any ε-efficient continuous-holding baseline (Theorem 4.10), P (ϵ) − Pdiag (ϵ) ≥
kB T b C0 (mϵ)β Kν (mϵ) − ε.
(ii) In the free-baseline or Model I exact-infimum regime (Proposition 4.11, Corollary 4.12),
Pextra (ϵ) ≥ kB T b C0 (mϵ)β Kν (mϵ), and in the η-uniform holding regime (Theorem 4.7(iv)),
β
Pη∆ (ϵ) ≥ kB T b C0 2(1−η)
2−η (mϵ) Kν (mϵ).
(iii) Explicitly in the large-mϵ asymptotic regime (mϵ → ∞), where Kν (x) ∼
q

π −x
2x e , the lower
π
β−1/2 e−mϵ (restoring the
2 (mϵ)

bound scales with its exact polynomial prefactor as kB T b C0
polynomial prefactors and large-mϵ regime omitted in v1 Remark 9.3).
17

q


Remark 7.4 (Operational scope: resource boundary, not a collapse theory). This manuscript
does not propose an ontological wave-function collapse mechanism, does not derive the Born
rule, and does not solve the foundational measurement problem. The Conditional Maintenance
Work Theorem quantifies a strictly operational resource criterion: maintaining a coherent target
state within drift tolerance η (or continuously) requires thermodynamic controller power bounded
below by kB T times the intrinsic coherence-loss rate. When available control power or isolation
collar width falls below this threshold, steady-state coherence maintenance becomes operationally
infeasible; the accompanying resource-boundary analysis of evanescent rate inheritance in gapped
buffers is developed in the upgraded companion work [8].

8

Formal Verification, Exact Zero-Float Suite, and Revision
Ledger

8.1

Standalone Zero-Mathlib Lean 4.36.0 Formalization

All algebraic, multi-cycle, matrix-algebraic, and qubit series theorems are formally verified in a standalone zero-Mathlib Lean 4.36.0 project (lean/ThermodynamicCore.lean,
lean/PinchingAndFactorization.lean,
lean/QubitDephasingBounds.lean,
and
lean/AuditAxioms.lean)
built
with
-DwarningAsError=true.
Specifically,
ThermodynamicCore.lean formalizes the scalar/algebraic thermodynamic conservation,
multi-cycle telescoping, and power-bound laws over an arbitrary linearly ordered field OrdField F
(inhabited by the constructive exact rational field QField, taking unitary invariance and DPI
as explicit record hypotheses); PinchingAndFactorization.lean formalizes concrete n × n and
bipartite Mn ⊗ Mm matrix algebras directly; and QubitDephasingBounds.lean formalizes exact
Maclaurin series domination, strict convexity, rational enclosures, and η-holding bounds. Matrix
logarithms and GKSL Lindblad generators are verified separately in exact symbolic arithmetic
by src/exact_verify.py. Running lake build and lake env lean -DwarningAsError=true
lean/AuditAxioms.lean confirms 65 audited headline declarations, 0 sorry, 0 warnings,
0 native_decide, and axioms strictly within [propext, Classical.choice, Quot.sound].
Table 1 maps every major paper result to its verified Lean 4 declaration(s).

8.2

AST-Audited Zero-Float Exact Python/SymPy Suite and Reproducibility

To complement the Lean 4 proofs with concrete quantum-state matrix witnesses involving matrix
logarithms and Lindblad generators, src/exact_verify.py implements 7 exact symbolic and
rational verification suites using strictly fractions.Fraction, arbitrary-precision integers, and
exact sympy algebra (enforced by src/ast_zero_float_audit.py with 0 floating-point literals, 0
calls to float()/evalf()/N(), and 0 imports of math/numpy/scipy/mpmath):
Suite 1: Exact 8-dim SBW energy-conserving Pythagorean unitary verifying [U, Htot ] = 0, exact
symbolic relative-entropy conservation, Wv2 > ∆FS > 0, and Wv1 < ∆FS .
Suite 2: Explicit 2-cycle S–W quantum protocol demonstrating single-cycle correlation borrowing
(Wcycle 2 = 0 < ∆FS ) alongside strict global 2-cycle telescoping (5).
Suite 3: Exact symbolic qubit dephasing derivatives (21) and (23), zero-float rational certificate
∆ >
of the δt = 10 refutation (Pswap (10) < 0.0131 < 0.2746 < 14 ln 3), global bound Ċloss
∆
2Γϕ C , and 5-point rational verification of the η-holding factor band.
Suite 4: Non-degenerate and degenerate-energy qutrit Davies generators certifying exact symbolic
Rate Pythagoras (zero residual), ∆ ◦ L = L ◦ ∆, and nonzero intra-block population–
coherence coupling (1/10) in the degenerate case.
Suite 5: Non-tracial 4 × 4 Petz–Takesaki conditional expectation (γB = diag(1/3, 2/3)) certifying
E ̸= E∗ , exact duality, ln E∗ (ρ) − ln γS ∈ M2 ⊗ I2 , and exact symbolic Pythagorean
identity (zero residual).
18


Paper Result

Module

Audited Lean 4.36.0 Declaration(s)

Thm. 2.4, Prop. 2.5

ThermodynamicCore

Thm. 2.7 (Model I)

ThermodynamicCore

Thm. 2.8, Cor. 2.9,
Prop. 2.10

ThermodynamicCore

Thm. 4.3 (v1
Refutation)
Thm. 4.7, Prop. 4.5

ThermodynamicCore

Prop. 4.8, Thm. 4.10,
Prop. 4.11, Cor. 4.12

ThermodynamicCore

Thm. 7.2, Thm. 7.1

ThermodynamicCore

Thm. 3.2, Prop. 4.6

PinchingAndFactorization

Thm. 3.3

PinchingAndFactorization

Thm. 6.1, Prop. 6.2

PinchingAndFactorization

Thm. 5.1, Prop. 5.2,
Prop. 5.3

QubitDephasingBounds

bato_single_step_exact_identity, bato_single_step_work_
bound, bato_work_tight_iff, v1_work_sign_error_
counterexample
fresh_tape_n_cycle_work_bound, fresh_tape_avg_power_bound,
fresh_tape_swap_achieves_equality
persistent_battery_n_cycle_telescoping, persistent_battery_
n_cycle_work_bound, finite_battery_max_cycles_bound, finite_
battery_cannot_sustain_asymptotic_power, single_cycle_
correlation_borrowing_counterexample
unrestricted_stroboscopic_collapse, stroboscopic_swap_
strictly_below_slope
rate_pythagoras_split, conditional_maintenance_work_
unconditional, conditional_maintenance_work_diagonal_
contraction, finite_cycle_integral_power_bound, eta_uniform_
holding_power_bound
unlinked_pairs_infimum_unbounded_below, extra_power_epsilon_
efficient_baseline, extra_power_free_baseline_stationary_
pinched, extra_power_landauer_achievable
oneshot_joint_work_bound, oneshot_correlation_creation_
bound, oneshot_zero_work_correlation_erasure_counterexample
matTr_mul_comm, pinch_idempotent, pinch_trace_preserving,
pinch_unital, pinch_self_adjoint, pinch_bimodule, pinch_
trace_orthogonality, pinch_pythagoras_residual_zero, pinch_
eq_sum_blockProj, pinch_commutes_of_adH_covariance
heisExpect_unital, heisExpect_idempotent, heisExpect_
bimodule, schrodPredual_trace_preserving, schrodPredual_
idempotent, schrodPredual_preserves_product_gibbs, heis_
schrod_exact_duality, non_tracial_pythagoras_trace_
orthogonality, non_tracial_expectation_not_self_adjoint_
witness
mat_commuting_with_all_units_is_scalar, bimodule_
expectation_product_form, typeI_factor_expectation_iff_
factorized_state, entangled_werner_state_no_preserving_
expectation
powF_sub_le_mul_pred, powF_sq_sub_lt_two_mul, qubit_series_
global_rate_ge_coherence, qubit_series_strict_rate_gt_
coherence, qubit_series_deriv_strictly_increasing, qubit_
series_secant_lt_tangent, atanhLower_mono, atanhUpper_
antimono, atanh_bracket_valid, qubit_rate_closed_form_
rational_bracket, neg_log_one_minus_upper_partial, eta_
holding_factor_lower_bound, eta_holding_factor_upper_bound,
qubit_large_dt_counterexample_rational_cert

ThermodynamicCore

Table 1:
Complete cross-reference between manuscript theorems and audited
Lean 4.36.0 declarations (65 declarations audited in lean/AuditAxioms.lean, including
QField.instOrdFieldQField, pinch_isBlockDiag; all axioms strictly within [propext,
Classical.choice, Quot.sound]).
Suite 6: Faithful entangled Werner state σW on M2 ⊗M2 certifying exact I(A : B) = 58 ln 5−ln 2 >
0 and impossibility of any σW -preserving expectation onto M2 ⊗ I2 .
Suite 7: Gibbs-purified entangled two-qubit state certifying exact W = 0 thermal-bath SWAP
correlation erasure (Iinit > 1 → Ifinal = 0) and two-sided constant mismatch witness.
Exact Reproduction Commands. All proofs, exact Python suites, and figures reproduce
cleanly from https://github.com/lluiseriksson/conditional-maintenance-work-v2 (tag
v1.0.2):
lake build
lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python src/ast_zero_float_audit.py
python src/exact_verify.py
pytest -W error -v

19


v1 Item / Defect

Diagnosis in v1 Audit

Resolution in Version 2

Def. 4.3–4.6, Lem. 4.7,
Thm. 4.8, Cor. 5.2

Unrestricted δt > 0 yields Pmin = 0
via large-δt swaps

Defs. 2.2, 2.4, 4.5
(Battery)

Single finite-W forces P (s) ≤ 0;
reused W breaks per-cycle
Prop. 2.8
Conflated TP and
unitality/bimodule; Assump. 6.1
unproved
Assumed non-degenerate classical
decoupling
Violated Takesaki’s theorem for
entangled vacuum ω0

Proved refutation (Thm. 4.3, Prop. 5.3); replaced by
continuous-holding, fixed-δt integral, and η-uniform holding
bounds (Thm. 4.7)
Separated Model I (fresh tape, Thm. 2.7) and Model II
(global S–W telescoping, Thm. 2.8, Cor. 2.9, Prop. 2.10)

Defs. 3.1–3.2, Sec. 6

Prop. 4.11 (Davies)
Sec. 7, Rem. 7.4(i)

Cor. 8.2, Cor. 8.4,
Rem. 9.3
Qubit law (Sec. 5,
App. B)

Separated E vs. E∗ (Def. 3.1); unconditionally proved
non-tracial Petz–Takesaki Pythagoras (Thm. 3.3)
Proved degenerate-block covariance ∆ ◦ L = L ◦ ∆ and DPI
contraction (Prop. 4.6) + degenerate qutrit witness
Proved finite-dim Type I factorization equivalence (Thm. 6.1,
Prop. 6.2); retracted Rem. 7.4(i) and replaced with
Doplicher–Longo product-split blueprint (Rem. 6.3)
Refuted Cor. 8.2 at W = 0 (Thm. 7.1); proved true creation
bound with distinct (c1 , c2 ) (Thm. 7.2); stated full-hypothesis
Bessel scaling (Prop. 7.3)
∆ ≥ 2Γ C ∆ , strict convexity, Gronwall
Proved global Ċloss
ϕ
envelope, and monotone rational enclosures (Thm. 5.1,
Prop. 5.2)

False correlation-erasure sign;
constant mismatch; dropped
prefactors
Leading-order O(|c|2 ) asymptotic
only; singularity at r = 0

Table 2: Complete v1 → v2 Revision Ledger for ARR-2025-76C3S3SSMP8HJ8NF.

References
[1] T. Baumgratz, M. Cramer, and M. B. Plenio. Quantifying coherence. Physical Review Letters,
113:140401, 2014.
[2] F. G. S. L. Brandão, M. Horodecki, N. Ng, J. Oppenheim, and S. Wehner. The second laws of
quantum thermodynamics. Proceedings of the National Academy of Sciences, 112:3275–3281,
2015.
[3] D. Buchholz, C. D’Antoni, and R. Longo. Nuclear maps and modular structures i: General
properties. Journal of Functional Analysis, 88:233–250, 1990.
[4] D. Buchholz and E. H. Wichmann. Causal independence and the energy-level density of states
in local quantum field theory. Communications in Mathematical Physics, 106:321–344, 1986.
[5] E. B. Davies. Markovian master equations. Communications in Mathematical Physics,
39:91–110, 1974.
[6] S. Doplicher and R. Longo. Standard and split inclusions of von neumann algebras. Inventiones
Mathematicae, 75:493–536, 1984.
[7] L. Eriksson. Clustering, conditional reattachment, and locality for finite-mode quasifree bosonic states: Exact covariance, fidelity, and lattice bounds. AIRR.SCIENCE,
ARR-2025-7GXFT1VQV98JNA6Q (v2, 2026; v1: 2025), 2026.
[8] L. Eriksson. The heisenberg cut as a resource boundary: Exact evanescent rate inheritance,
parity-resolved coherence maintenance, and causal-window diagnostics. AIRR.SCIENCE,
ARR-2025-1Q29S482V08T1VV0 (v2, 2026; v1: 2025), 2026.
[9] M. Lostaglio, D. Jennings, and T. Rudolph. Description of quantum coherence in thermodynamic processes requires constraints beyond free energy. Nature Communications, 6:6383,
2015.
[10] D. Petz. Sufficient subalgebras and the relative entropy of states of a von neumann algebra.
Communications in Mathematical Physics, 105:123–131, 1986.

20


[11] H. Spohn. Entropy production for quantum dynamical semigroups. Journal of Mathematical
Physics, 19:1227–1230, 1978.
[12] M. Takesaki. Conditional expectations in von neumann algebras. Journal of Functional
Analysis, 9:306–321, 1972.
[13] M. Takesaki. Theory of Operator Algebras I–III. Springer, 2003.

21
