# The Rate Inheritance Principle: Exact Conditions, Three-Regime Evanescent Spectral Laws, Entropy-Rate Regularity, and Sharp Counterexamples to Static-to-Dynamical Scaling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2025-528FY1PGWT8QEVWQ/](https://airr.science/papers/ARR-2025-528FY1PGWT8QEVWQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2025-528FY1PGWT8QEVWQ/ARR-2025-528FY1PGWT8QEVWQ-v2.pdf](https://airr.science/papers/ARR-2025-528FY1PGWT8QEVWQ/ARR-2025-528FY1PGWT8QEVWQ-v2.pdf)
- **AIRR Identifier:** `ARR-2025-528FY1PGWT8QEVWQ` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, open quantum systems, rate inheritance principle, decoherence rates, Feshbach-Schur resolvent, Quantum Zeno effect, relative entropy of coherence, modified logarithmic Sobolev inequality, non-Markovian dynamics, decoherence-free subspace, CPMG dynamical decoupling, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.80/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2025528fy1pgwt8qevwq.v2](https://n2t.net/ark:/77985/a1arr2025528fy1pgwt8qevwq.v2)

## How to Cite

> Lluis Eriksson (2026). The Rate Inheritance Principle: Exact Conditions, Three-Regime Evanescent Spectral Laws, Entropy-Rate Regularity, and Sharp Counterexamples to Static-to-Dynamical Scaling. AIRR.SCIENCE, ARR-2025-528FY1PGWT8QEVWQ (v2). https://airr.science/papers/ARR-2025-528FY1PGWT8QEVWQ/

```bibtex
@article{arr_2025_528fy1pgwt8qevwq,
  author  = {Lluis Eriksson},
  title   = {{The Rate Inheritance Principle: Exact Conditions, Three-Regime Evanescent Spectral Laws, Entropy-Rate Regularity, and Sharp Counterexamples to Static-to-Dynamical Scaling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2025-528FY1PGWT8QEVWQ (v2)},
  url     = {https://airr.science/papers/ARR-2025-528FY1PGWT8QEVWQ/},
}
```

## Abstract

We present a self-contained, formally verified Version 2 upgrade of ARR-2025-528FY1PGWT8QEVWQ, replacing the archived Version 1 framing note with complete standalone definitions, exact finite-dimensional models, full proofs, and machine-checked verification resolving every mathematical, logical, and reproducibility defect of Version 1. The Rate Inheritance Principle (RIP) asks when dynamical decoherence rates of an open quantum system separated by a buffer of width epsilon inherit the exponential suppression envelope f(epsilon) of static gapped correlations. First (Section 2), we explicitly refute Version 1's Lemma 3.2 on two independent grounds—the diagonal autocorrelation gap (|x - y| = 0 for alpha = beta) and the Lieb-Robinson light-cone obstruction against uniform-in-omega L^1-in-time factorization—and prove a repaired Operator-Weighted Schur-Kossakowski Weak-RIP Theorem restoring system jump-operator weights ||A_alpha(omega)|| and isolating the exact amplitude-mediated squared-envelope law kappa_eff(epsilon) <= c^2 R_B f(epsilon)^2. Second (Section 3), on an analytically solvable number-conserving tight-binding cavity-buffer chain of arbitrary finite width epsilon >= 1 coupled to a probe at site 1 and a strictly local Markovian sink gamma > 0 at site epsilon, we derive the exact closed-form Feshbach-Schur decay rate Gamma_FS(omega; epsilon) = g^2 gamma G_{1,epsilon}(omega)^2 / [1 + (gamma^2/4) G_{epsilon,epsilon}(omega)^2] and establish its complete three-regime phase diagram: (I) sub-gap evanescent Strong RIP with uniform two-sided sandwich C_inf r^{2 epsilon} < Gamma_FS(omega; epsilon) <= C_1 r^{2 epsilon} (r = e^{-q(omega)}, cosh q(omega) = |omega_c - omega|/(2J)), exact Quantum Zeno turnover at gamma_*(epsilon) = 2/|G_{epsilon,epsilon}|, and exact dressed-pole renormalization omega_0 -> omega_b with residue Z_b = [1 + g^2 r^2/(J^2(1-r^2))]^{-1} matching exact (epsilon+1)x(epsilon+1) Liouvillian rapidities over 12+ decades; (II) critical band-edge inverse-square decay Gamma_FS^edge(epsilon) = g^2 gamma / [J^2(epsilon+1)^2 + (gamma^2/4) epsilon^2] = Theta(epsilon^{-2}), showing finite-g level-repulsion sub-gap binding at bare omega_0 = omega_c - 2J and exact compensated tuning omega_0^crit = omega_c - 2J + g^2/J; and (III) in-band center parity-alternating plateau Gamma_FS^ctr(2k+1) = 4 g^2 / gamma and Gamma_FS^ctr(2k+2) = g^2 gamma / J^2 = O(1). Third (Section 4), we resolve all three Version 1 weak-coherence defects: for qubit pure dephasing we prove the universal integral-monotonicity sandwich 2 gamma_coh C(rho) <= C_dot_loss(rho) <= 2 gamma_coh [F'(s^2)/F'(d^2)] C(rho) (explaining both the factor of 2 from quadratic relative-entropy scaling and the factor of 4 for H_SB = sigma_z x B), while for thermal relaxation we prove the exact two-term limit R_th(p_2) = (gamma_- - gamma_+)/(1 - 2p_2) + [gamma_+(1 - p_2) - gamma_- p_2]/[p_2(1 - p_2) ln((1 - p_2)/p_2)], establishing Gibbs fixed-point reduction R_th(p_2^*) = gamma_- + gamma_+ and dual Theta(1/(eta ln(1/eta))) boundary divergences that refute uniform weak-coherence proportionality; replacing Version 1's vacuous additive tolerance with a multiplicative two-sided maintenance-power sandwich using universal Lambda(s_max) = 2 F'(s_max^2) >= 1 and fresh-copy thermal-swap achievability proves exponentially cheap isolation P_extra^*(rho; epsilon) <= 2 k_B T C_1 Lambda(s_max) r^{2 epsilon} C(rho). Fourth (Section 5), we establish a four-mechanism exact counterexample taxonomy breaking naive RIP in both directions: spectral-gap filtering and in-band plateaus (CE-1), non-Markovian Lorentzian pseudomode backflow with exact rational negative decay rate gamma_eff = -150/7 < 0 (CE-2), two-qubit collective dephasing splitting a flat bath into a decoherence-free subspace rate 0 and superradiant 4x enhancement 8 gamma_0 (CE-3), and exact closed-form CPMG dynamical decoupling on Ornstein-Uhlenbeck noise proved for arbitrary N >= 1 via direct boundary-moment summation yielding the global non-asymptotic O(1/N^2) bound Gamma_CPMG/Gamma_0 <= T^2/(12 N^2 tau_c^2) at epsilon = 0 (CE-4). Finally (Section 6), we give a self-contained Certified RIP Falsification Protocol with an exact ballistic-window artifact theorem at the compensated critical control. All 46 algebraic, rational, recurrence, and monotonicity headline cores are formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice, Quot.sound], 24/46 axiom-free), paired with analytic proofs and an AST-audited zero-float exact rational/SymPy suite (8 suites, 9/9 pytest -W error) in lluiseriksson/rate-inheritance-principle-v2 (tag v1.0.1).

## Full Text

AIRR.SCIENCE · ARR-2025-528FY1PGWT8QEVWQ v2 [Quantum Physics] 10 Dec 2026

The Rate Inheritance Principle: Exact Conditions,
Three-Regime Evanescent Spectral Laws,
Entropy-Rate Regularity, and Sharp
Counterexamples to Static-to-Dynamical Scaling
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026

(Version 2; Version 1: December 19, 2025)

Sovereign Archive Record: ARR-2025-528FY1PGWT8QEVWQ

Abstract
We present a self-contained, formally verified Version 2 upgrade of
ARR-2025-528FY1PGWT8QEVWQ, replacing the archived Version 1 framing note with
complete standalone definitions, exact finite-dimensional models, full proofs, and machinechecked verification resolving every mathematical, logical, and reproducibility defect of
Version 1. The Rate Inheritance Principle (RIP) asks when dynamical decoherence rates
of an open quantum system separated by a buffer of width ϵ inherit the exponential
suppression envelope f (ϵ) of static gapped correlations. First (Section 2), we explicitly
refute Version 1’s Lemma 3.2 on two independent grounds—the diagonal autocorrelation
gap (|x − y| = 0 for α = β) and the Lieb–Robinson light-cone obstruction against
uniform-in-ω L1 -in-time factorization—and prove a repaired Operator-Weighted Schur–
Kossakowski Weak-RIP Theorem restoring system jump-operator weights ∥Aα (ω)∥ and
isolating the exact amplitude-mediated squared-envelope law κeff (ϵ) ≤ c2 RB f (ϵ)2 . Second
(Section 3), on an analytically solvable number-conserving tight-binding cavity-buffer
chain of arbitrary finite width ϵ ≥ 1 coupled to a probe at site 1 and a strictly local
Markovian sink γ > 0 at site ϵ, we derive the exact closed-form Feshbach–Schur decay
rate ΓFS (ω; ϵ) = g 2 γG1,ϵ (ω)2 /[1 + (γ 2 /4)Gϵ,ϵ (ω)2 ] and establish its complete three-regime
phase diagram: (I) sub-gap evanescent Strong RIP with uniform two-sided sandwich
C∞ r2ϵ < ΓFS (ω; ϵ) ≤ C1 r2ϵ (r = e−q(ω) , cosh q(ω) = |ωc − ω|/(2J)), exact quantum
Zeno turnover at γ∗ (ϵ) = 2/Gϵ,ϵ , and exact dressed-pole renormalization ω0 7→ ωb with
residue Zb = [1 + g 2 r2 /(J 2 (1 − r2 ))]−1 matching exact (ϵ + 1) × (ϵ + 1) Liouvillian
rapidities to < 10−5 over 12+ decades; (II) critical band-edge inverse-square decay
2
2
2
2
2
−2
Γedge
); and (III) in-band center parity-alternating
FS (ϵ) = g γ/[J (ϵ + 1) + (γ /4)ϵ ] = Θ(ϵ
2
ctr
ctr
plateau ΓFS (2k + 1) = 4g /γ and ΓFS (2k + 2) = g 2 γ/J 2 = O(1). Third (Section 4), we
resolve all three Version 1 weak-coherence defects: for qubit pure dephasing we prove the
universal integral-monotonicity sandwich 2γcoh C(ρ) ≤ Ċloss (ρ) ≤ 2γcoh [F ′ (s2 )/F ′ (d2 )]C(ρ)
(explaining both the factor of 2 from quadratic relative-entropy scaling and the factor
of 4 for HSB = σz ⊗ B), while for thermal relaxation we prove the exact two-term limit
Rth (p2 ) = (γ− − γ+ )/(1 − 2p2 ) + [γ+ (1 − p2 ) − γ− p2 ]/[p2 (1 − p2 ) ln((1 − p2 )/p2 )], establishing
Gibbs fixed-point reduction Rth (p∗2 ) = γ− + γ+ and dual Θ(1/(η ln(1/η))) boundary
divergences that refute uniform weak-coherence proportionality; replacing Version 1’s
vacuous additive tolerance with a multiplicative two-sided maintenance-power sandwich
∗
proves exponentially cheap isolation Pextra
(ρ; ϵ) = Θ(kB T r2ϵ C(ρ)). Fourth (Section 5), we
establish a four-mechanism exact counterexample taxonomy breaking naive RIP in both
directions: spectral-gap filtering and in-band plateaus (CE-1), non-Markovian Lorentzian
pseudomode backflow with exact rational negative decay rate γeff = −150/7 < 0 (CE-2),
two-qubit collective dephasing splitting a flat bath into a decoherence-free subspace rate 0

1


and superradiant 4× enhancement 8γ0 (CE-3), and exact closed-form CPMG dynamical
decoupling on Ornstein–Uhlenbeck noise proving the global non-asymptotic O(1/N 2 ) bound
ΓCPMG /Γ0 ≤ T 2 /(12N 2 τc2 ) at ϵ = 0 (CE-4). Finally (Section 6), we give a self-contained
Certified RIP Falsification Protocol with an exact ballistic-window artifact theorem at the
critical control. All 46 algebraic, rational, recurrence, and monotonicity headline cores are
formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry,
axioms strictly within [propext, Classical.choice, Quot.sound]), paired with analytic
proofs and an AST-audited zero-float exact rational/SymPy suite (8 suites, 9/9 pytest -W
error) archived under MIT license in lluiseriksson/rate-inheritance-principle-v2.

1

Introduction and Resolution of Version 1 Defects

Two pillars of mathematical quantum physics stand largely separate. On the static side, gapped
many-body systems with local interactions obey exponential clustering of equal-time correlations
across a spatial buffer of width ϵ: correlators decay as f (ϵ) ∼ poly(mϵ)e−mϵ with correlation
length m−1 governed by the spectral gap [16, 14, 4]. On the dynamical and thermodynamic
side, open quantum systems governed by Gorini–Kossakowski–Sudarshan–Lindblad (GKLS)
semigroups [6, 17, 13, 3] lose quantum coherence C(ρ) := S(ρ∥∆[ρ]) [1, 21] at rate Ċloss (ρ),
imposing thermodynamic entropy-production and coherence-maintenance power bounds [19].
The Rate Inheritance Principle (RIP) isolates the dynamical bridge between these two pillars:
under what exact microscopic hypotheses do dynamical decoherence rates inherit the geometric
suppression envelope f (ϵ) of static gapped correlations, and through what exact mechanisms
does this inheritance fail?

1.1

Transparent Audit of Version 1 Defects and Scope Distinction

The archived Version 1 record of ARR-2025-528FY1PGWT8QEVWQ was a brief six-page companion
framing note whose sole internal proof (Lemma 3.2) contained critical mathematical gaps and
whose substantive models and data were deferred to external records. Every material objection
raised against Version 1 is resolved self-containedly in this Version 2 upgrade, as catalogued in
Table 1.
Distinct positioning within the sovereign archive. To avoid any overlap with upgraded
companion records on AIRR.SCIENCE, we delineate exact technical boundaries: static bosonic
Gaussian recovery bounds are studied in [7]; multi-cycle battery-assisted thermal operations
(BATOs) and Type I factorization obstructions in [8]; the paired superconducting Kitaev wire
with Majorana zero modes in [9]; strict-secular Davies TFIM 1/N Bogoliubov dilution in [11]; the
9×9 hybridized dimer exceptional point and thermal fluctuator floor in [10]; and the three-stage
typed-contract pipeline in [12]. The present paper stands completely on its own, centering
strictly on the Rate Inheritance Principle itself: its exact repaired weak-form hypotheses,
a new number-conserving cavity-buffer three-regime exact spectral solution, exact relativeentropy regularity and thermal boundary divergence laws, and a complete four-mechanism
counterexample taxonomy spanning spectral filtering, non-Markovian backflow, symmetry
selection (DFS vs. superradiance), and exact closed-form CPMG dynamical decoupling.

1.2

Preliminaries and Typed Rate Definitions

Let HS be a finite-dimensional Hilbert space (d = dim HS < ∞) with system Hamiltonian
P
HS = m
< · · · < Em are the distinct eigenvalues of HS and {Πn } are
n=1 En Πn , where E1 < E2P
their orthogonal eigenprojectors ( n Πn = IS ). All logarithms are natural (nats).
Definition 1.1 (Energy Pinching, Coherence Functional, and Distinct Typed Rates). For any
full-rank density operator ρ > 0 on HS :
2


Table 1: Complete audit of Version 1 defects in ARR-2025-528FY1PGWT8QEVWQ and their selfcontained resolutions in Version 2.
Version 1 Defect

Diagnosis

Version 2 Resolution (This
Paper)

Lemma 3.2 diagonal gap

Separated bath support from system by
≥ ϵ but applied |x − y| ≥ ϵ bound,
leaving α = β (|x − y| = 0) unproved.

Remark 3.3 static-to-time
clustering

Claimed static clustering supplies
uniform L1 -in-time factorization for all
ω, ignoring Lieb–Robinson transit
τLR = ϵ/v and in-band O(1) modes.

Three-way equivocation &
factor-of-2/4 error in κ(ϵ)

Conflated bath norm maxω ∥Γ∥
(missing Aα ), relative-entropy rate (off
by 4× for σz dephasing), and
non-Davies rapidity.

Unverified uniform
weak-coherence regime

Assumed |Ċloss − κC| ≤ δC uniformly
over faithful states without boundary
analysis.

Eq. (5) additive δ collapse &
lower-vs-upper gap

Fixed δ > 0 made kB T (κ(ϵ) − δ)C < 0
once κ(ϵ) < δ; lower bound could not
prove cheap isolation.

Unexplained ωb vs. ω0 ,
external models, & no code
URL

Omitted Hamiltonian, ωb shift,
Davies/proxy protocols, and repository
links.

Explicitly refuted (Thm. 2.1,
T05); replaced by
Operator-Weighted
Schur–Kossakowski &
Amplitude-Squared Weak-RIP
Theorems (Thms. 2.5–2.6,
T01–T04).
Explicitly refuted via
Lieb–Robinson transit
obstruction (Prop. 2.2, T10) and
exact band-center O(1) plateau
(Thm. 3.2, T23–T24).
Distinct typed rates κDavies , γcoh ,
ΓFS , Ċloss /C; exact factor-of-4
proof (Prop. 2.3, T06) and exact
Ċloss /C sandwich (Thm. 4.1,
T25).
Exact pure-dephasing sandwich
proves sharp MLSI 2γcoh and
s → 1− blow-up; exact thermal
relaxation limit Rth (p2 ) proves
1
divergences
dual η ln(1/η)
(Thm. 4.2, T29–T31).
Refuted (T07); repaired via
multiplicative tolerance (T08) and
exact two-sided power sandwich
∗
Pextra
= Θ(kB T r2ϵ C) (Thm. 4.3,
T32–T33).
Full self-contained tight-binding
chain, exact (ϵ + 1) × (ϵ + 1) char.
poly., ωb shift & residue Zb (T34),
4 exact counterexamples, and
public MIT repo + Lean 4.36.0
CI.

1. Energy pinching: ∆[ρ] :=

n=1 Πn ρΠn > 0.

Pm

2. Relative entropy of coherence: C(ρ) := S(ρ∥∆[ρ]) = Tr[ρ(ln ρ − ln ∆[ρ])] ≥ 0, smooth on
the open manifold of full-rank states D+ (HS ).
3. Instantaneous coherence-loss rate: For a differentiable trace-preserving evolution ρt = etL (ρ)
d
on D+ (HS ), Ċloss (ρ) := − dt
C(ρt )
.
t=0

4. Operator-weighted Davies rate ceiling: For a stationary bath with Hermitian coupling
P
operators
Bα (ϵ) and system eigenoperators Aα (ω) = Eb −Ea =ω Πa Aα Πb , let Γαβ (ω; ϵ) :=
R ∞ iωt
⟨Bα (t; ϵ)Bβ (0; ϵ)⟩ dt be the positive semidefinite Hermitian Kossakowski matrix (by
−∞ e
Bochner’s theorem). We distinguish the bare bath norm κbath (ϵ) := maxω ∥Γ(ω; ϵ)∥ from
the operator-weighted ceiling
e
κDavies (ϵ) := max Γ(ω;
ϵ) ,
ω

e (ω; ϵ) := ∥Aα (ω)∥ ∥A (ω)∥ Γ (ω; ϵ).
Γ
αβ
β
αβ

(1)

5. Coherence-amplitude decay rate γcoh and Feshbach–Schur rapidity ΓFS : For a qubit offdiagonal element ρ01 (t) = e−γcoh t ρ01 (0), γcoh denotes the matrix-element decay rate; for a
single-excitation non-Hermitian effective Hamiltonian Heff = H0 − i γ2 |ϵ⟩⟨ϵ|, ΓFS (ω; ϵ) :=
3


−2 Im Σ(ω; ϵ) denotes the Feshbach–Schur self-energy width, and κexact (ϵ) := −2 Im zprobe (ϵ)
denotes the exact probe-localized pole rapidity.
Separating these four objects (κbath , κDavies , γcoh , and ΓFS /κexact ) eliminates Version 1’s
three-way equivocation at the root.

2

Weak Rate Inheritance: Refutation of Version 1 Lemma 3.2
and Exact Repair

2.1

Why Naive Spatial Separation Fails: Diagonal Autocorrelations and
Light Cones

Version 1’s Lemma 3.2 placed bath operators Bα (·; ϵ) at distance ≥ ϵ from the system, invoked
a two-point decay bound |⟨Bα (x, t)Bβ (y, 0)⟩| ≤ gαβ (t)f (ϵ) for |x − y| ≥ ϵ, and concluded
∥Γ(ω; ϵ)∥ ≤ ∥G∥ f (ϵ). That proof fails for two distinct reasons.
Theorem 2.1 (Refutation of Version 1 Lemma 3.2: Diagonal Autocorrelation Gap (T05)).
Suppose n ≥ 2 localized bath operators Bα (·; ϵ) satisfy off-diagonal exponential decay |Γαβ (ω; ϵ)| ≤
Cf (ϵ) for α ̸= β, while each diagonal autocorrelation pairs an operator with itself (|x−y| = 0 < ϵ)
so Γαα (ω; ϵ) = Γ0 > 0 is independent of ϵ. Then the Hermitian Kossakowski matrix satisfies
∥Γ(ω; ϵ)∥ ≥ ⟨e0 , Γ(ω; ϵ)e0 ⟩ = Γ0 ,

(2)

which strictly violates ∥Γ(ω; ϵ)∥ ≤ Cf (ϵ) whenever Cf (ϵ) < Γ0 .
Proof. Take the 2 × 2 witness Γ00 = Γ11 = Γ0 > 0 and Γ01 = Γ10 = Cf (ϵ) with unit vector e0 =
P
(1, 0)T . Direct evaluation yields 1i,j=0 Γij e0,i e0,j = Γ0 , whereas (Cf (ϵ)) ∥e0 ∥22 = Cf (ϵ) < Γ0 .
Machine-checked in WeakRIPAndRepair.lean (T05).
Proposition 2.2 (Lieb–Robinson Transit-Time Obstruction (T10)). In a dispersive gapped
lattice bath with finite Lieb–Robinson velocity v > 0, even off-diagonal cross-correlators
⟨Bx (t)By (0)⟩ at separation |x − y| = ϵ fail to obey a uniform-in-ω L1 -in-time factored bound
|⟨Bx (t)By (0)⟩| ≤ g(t)f (ϵ): excitations cross the buffer at transit time τLR (ϵ) = ϵ/v, so for any
fixed bath correlation time τB > 0, once ϵ > vτB we have τB < τLR (ϵ), violating uniform-in-ϵ
Markovian timescale separation and producing O(1) spectral weight at in-band Bohr frequencies
|ω| > m (realized explicitly in Theorem 3.2, Regime III).
Proposition 2.3 (Exact Qubit σz Factor-of-4 Discrepancy (T06)). For a qubit coupled via
HSB = σz ⊗ B to a stationary bath with Γ(0) = Γ0 > 0, the Davies generator is L(ρ) =
Γ0 (σz ρσz − ρ). Acting on |0⟩⟨1| gives L(|0⟩⟨1|) = −2Γ0 |0⟩⟨1|, so γcoh = 2Γ0 . By the quadratic
scaling of C(ρ) = S(ρ∥∆[ρ]) near ∆[ρ] (Theorem 4.1),
lim

z→0+

Ċloss (ρ)
= 2γcoh = 4Γ0 > Γ0 = κbath ,
C(ρ)

(3)

refuting Version 1’s factor-of-1 identification Ċloss ≈ κbath C.

2.2

Repaired Weak-RIP Theorems

We now state the exact hypotheses under which Weak RIP holds unconditionally.
Lemma 2.4 (Finite-Dimensional Symmetric Schur Test (T01)). Let A, M ∈ Cn×n satisfy
P
|Aij | ≤ Mij for all 0 ≤ i, j < n, where Mij = Mji ≥ 0 and max0≤i<n n−1
j=0 Mij ≤ R. Then for
every u, v ∈ Cn ,
n−1
X
i,j=0

|Aij | |ui | |vj | ≤


R
∥u∥22 + ∥v∥22 ,
2

hence ∥A∥op =
4

sup

∥u∥2 =∥v∥2 =1

|⟨u, Av⟩| ≤ R. (4)


In particular, setting u = v = x gives

2
i,j |Aij ||xi ||xj | ≤ R ∥x∥2 .

P

Proof. By AM–GM, 2|ui ||vj | ≤ |ui |2 + |vj |2 . Multiplying by Mij ≥ 0, summing over i, j, using
P
Mij = Mji on the second sum, applying j Mij ≤ R, and dividing by 2 gives the bilinear
bound for arbitrary (not necessarily Hermitian) A ∈ Cn×n ; optimizing over ∥u∥2 = ∥v∥2 = 1
yields ∥A∥op ≤ R. The quadratic-form case u = v = x is formally verified axiom-free in
WeakRIPAndRepair.lean (T01).
Theorem 2.5 (Repaired Operator-Weighted Weak-RIP Theorem (T02–T03)). Suppose a
stationary bath satisfies the uniform L1 -in-time entrywise bound
⟨Bα (t; ϵ)Bβ (0; ϵ)⟩ ≤ gαβ (t) f (ϵ)

for all pairs (α, β) including α = β,

(5)

∞
with Gαβ := −∞
|gαβ (t)| dt < ∞ symmetric (Gαβ = Gβα ≥ 0) and row-sum ceiling RG :=
P
maxα β Gαβ . If the system eigenoperators satisfy ∥Aα (ω)∥ ≤ Wmax uniformly over all active
Bohr frequencies ω, then for every ω,

R

∥Γ(ω; ϵ)∥ ≤ RG f (ϵ),

2
κDavies (ϵ) ≤ Wmax
RG f (ϵ).

(6)

Theorem 2.6 (Amplitude-Mediated Squared-Envelope Weak-RIP Law (T04, T11)). Suppose
the system couples through a coherent mediating buffer of width ϵ to an unsuppressed local bath
majorant Bαβ = Bβα ≥ 0 (row-sum ceiling RB ), so that effective dressed coupling amplitudes
attenuate as wα (ϵ) = Aeff
α (ω; ϵ) ≤ c f (ϵ) while the local bath autocorrelation remains O(1).
Then for every x ∈ Cn ,
X

wα (ϵ)wβ (ϵ)Bαβ |xα | |xβ | ≤ c2 RB f (ϵ)2

X

(7)

|xα |2 ,

α

α,β

establishing the squared envelope f (ϵ)2 (strictly faster per-site decay r2ϵ < rϵ for f (ϵ) = rϵ ,
0 < r < 1).
Remark 2.7 (Ceiling vs. Floor (T09)). Theorem 2.5 and Theorem 2.6 bound the fastest channel
(κsup ). In any multi-channel system with rates 0 < γslow < γfast , the ceiling γfast cannot
lower-bound γslow (T09); operational power lower bounds therefore require either a two-sided
rate sandwich (Section 4) or a subspace floor.

3

Exact Strong RIP and Three-Regime Phase Diagram on a
Tight-Binding Cavity-Buffer Chain

To realize Strong RIP, its exact squared-amplitude exponent, its probe-frequency renormalization,
and its sharp spectral boundaries completely self-containedly, we solve a finite number-conserving
bosonic/excitonic tight-binding chain of arbitrary width ϵ ≥ 1.

3.1

Microscopic Model and Exact Characteristic Polynomial

Consider a single-mode probe (bosonic annihilation operator a, bare frequency ω0 ) coupled with
strength g > 0 to site 1 of an ϵ-site nearest-neighbor tight-binding buffer (b1 , . . . , bϵ , on-site
frequency ωc , hopping J > 0), with a strictly local Markovian Lindblad sink of rate γ > 0 at
the far boundary site ϵ:
Htot = ω0 a† a − g(a† b1 + b†1 a) +

ϵ
X

ωc b†j bj − J

j=1

ϵ−1
X
†

(bj bj+1 + b†j+1 bj ),

j=1

5

L=

√

γ bϵ .

(8)


Because Htot conserves total excitation number Nexc = a† a + ϵj=1 b†j bj and L lowers Nexc by 1,
the single-excitation sector is governed exactly by the (ϵ + 1) × (ϵ + 1) non-Hermitian effective
Hamiltonian
!
ω0
−g eT1
Heff =
,
(9)
−g e1 HB − i γ2 eϵ eTϵ
P

where HB is the ϵ × ϵ tridiagonal matrix with diagonal ωc and off-diagonal −J.
Proposition 3.1 (Exact Characteristic Polynomial and Dressed Frequency Shift (T34)). Let
(k)
dk (z) := det(HB − zIk ) obey d0 = 1, d1 = ωc − z, dk = (ωc − z)dk−1 − J 2 dk−2 (d−1 = 0). Then
for every finite width ϵ ≥ 1,


γ
γ
det(Heff − zIϵ+1 ) = (ω0 − z) dϵ (z) − i dϵ−1 (z) − g 2 dϵ−1 (z) − i dϵ−2 (z) .
2
2

(10)

Equivalently, every non-buffer pole z satisfies the exact Feshbach–Schur self-energy equation
z = ω0 + Σ(z; ϵ) with
−1 

.
(11)
Σ(z; ϵ) := −g 2 HB − zIϵ − i γ2 eϵ eTϵ
1,1
For a sub-gap probe (ω0 < ωc −2J), the real bulk dressed frequency ωb solving ωb = ω0 −g 2 G1,1 (ωb )
(where G(ω) := (HB − ωIϵ )−1 has G1,1 (ωb ) > 0) satisfies ωb < ω0 and ωc − ωb > ωc − ω0 > 2J:
level repulsion pushes the dressed mode deeper into the spectral gap, increasing the evanescent
exponent q(ωb ) > q(ω0 ).

3.2

Exact Feshbach–Schur Resolvent and Complete Three-Regime Phase
Diagram

Applying the Sherman–Morrison rank-1 formula to (HB − ωIϵ − i γ2 eϵ eTϵ )−1 for any real frequency
ω outside the finite-chain eigenvalues of HB yields the exact identity
ΓFS (ω; ϵ) := −2 Im Σ(ω; ϵ) =

g 2 γ G1,ϵ (ω)2
2

1 + γ4 Gϵ,ϵ (ω)2

(12)

.

Define the dimensionless spectral parameter a(ω) := (ωc − ω)/J and the tridiagonal Chebyshev
determinant D0 (a) = 1, D1 (a) = a, Dn+2 (a) = aDn+1 (a) − Dn (a).
Theorem 3.2 (Exact Three-Regime Spectral Phase Diagram (T12–T24)). For the tight-binding
cavity-buffer chain (8) of arbitrary finite width ϵ ≥ 1 with J, g, γ > 0, the exact Feshbach–Schur
decay rate (12) exhibits three sharp regimes:
1. Regime I — Sub-Gap Evanescent Strong RIP (|a(ω)| > 2, i.e. |ωc − ω| > 2J):
Write |a(ω)| = r + r−1 with unique r = e−q(ω) ∈ (0, 1), cosh q(ω) = |ωc − ω|/(2J), and sa :=
sgn(a(ω)) ∈ {+1, −1}. Then Dϵ (r +r−1 ) = r−ϵ (1−r2(ϵ+1) )/(1−r2 ) (T12), the exact Green’s
function entries solving (JTϵ (a))v = eϵ (T13–T14 for a > 2, with Dk (−a) = (−1)k Dk (a)
supplying the sign factors for a < −2) are
G1,ϵ (ω) = sϵ−1
a

rϵ (1 − r2 )
,
J(1 − r2(ϵ+1) )

Gϵ,ϵ (ω) = sa

r(1 − r2ϵ )
,
J(1 − r2(ϵ+1) )

(13)

and because (12) depends only on G21,ϵ and G2ϵ,ϵ , the exact decay rate for every ϵ ≥ 1 on both
sub-gap sides (a > 2 and a < −2) is (T15)
ΓFS (ω; ϵ) =

g 2 γ(1 − r2 )2 r2ϵ
2

J 2 (1 − r2(ϵ+1) )2 + γ4 r2 (1 − r2ϵ )2

6

.

(14)


2

The denominator DFS (ϵ) is strictly increasing in ϵ and bounded above by D∞ = J 2 + γ4 r2
(T16), yielding the non-asymptotic two-sided uniform Strong-RIP sandwich for all ϵ ≥ 1
(T17):
C∞ r2ϵ < ΓFS (ω; ϵ) ≤ C1 r2ϵ ,
(15)
2

2 2

2

γ(1−r )
g γ
where C∞ = Jg2 +(γ
2 /4)r 2 and C1 = (1+r 2 )2 J 2 +(γ 2 /4)r 2 . Moreover, the dynamical-to-static2

γ
2
2
squared ratio satisfies 1+γ 2 gr2 /(4J
2 ) < ΓFS (ω; ϵ)/G1,ϵ (ω) < g γ uniformly in ϵ (T18), con-

firming exact squared-amplitude inheritance ΓFS ≍ G21,ϵ ≍ e−2q(ω)ϵ . For fixed ϵ ≥ 1, ΓFS
obeys the Quantum Zeno turnover bound ΓFS (ϵ; γ) ≤ g 2 G21,ϵ /|Gϵ,ϵ | with unique maximum at
γ∗ (ϵ) = 2/|Gϵ,ϵ | → 2J/r (T19) and strong-sink suppression ΓFS < 4g 2 G21,ϵ /(γG2ϵ,ϵ ) = O(1/γ)
(T20).
2. Regime II — Critical Band-Edge Algebraic Law (|a(ω)| = 2, i.e. |ωc − ω| = 2J):
ϵ−1
edge
Here Dϵ (2) = ϵ + 1 (T21), Gedge
1,ϵ = sa /[J(ϵ + 1)], Gϵ,ϵ = sa ϵ/[J(ϵ + 1)], and for every
ϵ ≥ 1 and γ > 0 (T22):
Γedge
FS (ϵ) =

g2γ
2

J 2 (ϵ + 1)2 + γ4 ϵ2

∈

g2γ

g2γ
,
2
(J 2 + γ )(ϵ + 1)2 J 2 (ϵ + 1)2

!

.

(16)

4

Exponential suppression disappears completely and collapses to pure inverse-square Θ(ϵ−2 )
decay.
3. Regime III — In-Band Center Parity-Alternating Plateau (a(ω) = 0, i.e. ω = ωc ):
Here D2k (0) = (−1)k and D2k+1 (0) = 0 for all k ≥ 0 (T23). Evaluating the complex
tridiagonal cofactor ratio yields an exact ϵ-independent plateau (T24):

Γctr
FS (ϵ) =


2

 4g



(ϵ = 2k + 1 odd),

γ
2γ

g



J2

(17)

(ϵ = 2k + 2 even),

with zero spatial suppression for all ϵ ≥ 1 (and opposite Zeno vs. Fermi-Golden-Rule
dependence on γ between odd and even buffer widths).
Exact Pole Comparison and Wavefunction Renormalization Zb . Expanding the exact
pole condition z = ω0 + Σ(z; ϵ) around the bulk real root ωb = ω0 − g 2 r(ωb )/J to first order in
Im z yields the exact asymptotic probe-localized Liouvillian rapidity
κexact (ϵ) = Zb ΓFS (ωb ; ϵ) 1 + O(r2ϵ ) ,

(18)


Zb :=

1
=
1 − ∂ω Re Σ∞ (ωb )

1+

g 2 r(ωb )2
J 2 (1 − r(ωb )2 )

!−1

∈ (0, 1).

Table 2 and Figure 1 verify this formula against exact diagonalization of Heff (9) for ωc = 4,
J = 1, g = 0.2, γ = 1 over ϵ = 1, . . . , 20 (spanning 19 orders of magnitude at ω0 = 0): the raw
ratio ΓFS (ωb ; 10)/κexact (10) − 1 equals 0.003074 (ω0 = 0), 0.005556 (ω0 = 0.8), and 0.012880
(ω0 = 1.5), matching Zb−1 − 1 = g 2 r2 /[J 2 (1 − r2 )] (0.003074, 0.005550, 0.012880) to four to six
significant digits. Crucially, Table 2 also exposes a subtle finite-g effect at the band edge: at bare
ω0 = ωc − 2J = 2.0, level repulsion creates a sub-gap bound state (ωb ≈ 1.9667 < 2.0) whose
exact rapidity decays exponentially (κexact (20) = 1.989 × 10−6 ). Because G∞
1,1 (ωc − 2J) = 1/J,
placing the dressed pole precisely at the critical edge ωb = ωc − 2J requires the compensated
bare frequency ω0crit := ωc − 2J + g 2 /J = 2.04, where exact diagonalization recovers Θ(ϵ−2 )
algebraic decay matching Γedge
FS (ϵ) to 0.46% at ϵ = 10 and 2.7% at ϵ = 20.
7


Table 2: True exact diagonalization rapidities κexact (ϵ) = −2 Im zprobe of Heff (9) versus fixedfrequency Feshbach–Schur ΓFS (ω; ϵ) (ωc = 4, J = 1, g = 0.2, γ = 1). For sub-gap probes, ΓFS is
evaluated at ωb and (ΓFS − κexact )/κexact matches Zb−1 − 1. At bare ω0 = 2.0, level repulsion
binds a sub-gap state (ωb = 1.9667); the compensated critical edge ω0crit = ωc − 2J + g 2 /J = 2.04
restores exact Θ(ϵ−2 ) scaling matching ΓFS (2.0; ϵ).
Regime / Bare ω0

Re zprobe (∞)

2q(ωb )

κexact (1)

−0.01069
0.78604
1.48026
1.96667
2.00000
4.00000

2.6401
2.1051
1.4123
0.3676
0 (ϵ−2 )
0 (O(1))

2.444 × 10−3
3.771 × 10−3
6.048 × 10−3
9.173 × 10−3
9.520 × 10−3
0.2000 (odd)

Sub-gap ω0 = 0.0
Sub-gap ω0 = 0.8
Sub-gap ω0 = 1.5
Bare edge ω0 = 2.0
Comp. edge ω0crit = 2.04
Band center ω0 = 4.0

Normalized prefactor ΓFS(ε; γ)/r 2ε

10−4
10−6
10−8
10−10
Sub-gap ω0 = 0 (2q(ωb) = 2.640)
Sub-gap ω0 = 0.8 (2q(ωb) = 2.105)
Sub-gap ω0 = 1.5 (2q(ωb) = 1.412)

10−14

Comp. edge ω0crit = 2.04 (Θ(ε −2))

2.5

5.0

7.5

10.0

Zb−1 − 1
0.003074
0.005550
0.012880
(bound)
—
—

γ ∞* = 2J/r = 4
10−2

ε=1

10

ε=2
ε=4

−3

Band center ω0 = 4.0 (O(1) plateau)

10−16

ΓFS (10)

(b) Uniform Prefactor Sandwich & Zeno Turnover (r = 1/2)

10−2

10−12

κexact (10)

6.250 × 10−8 1.156 × 10−13 1.160 × 10−13
7.992 × 10−7 2.146 × 10−11 2.158 × 10−11
1.827 × 10−5 1.566 × 10−8 1.586 × 10−8
6.437 × 10−4 8.072 × 10−5 2.740 × 10−4
9.597 × 10−4 2.752 × 10−4 2.740 × 10−4
0.1811 (odd) 0.0345 (even) 0.0400 (even)

(a) Exact Three-Regime Spectral Phase Diagram

100

Effective decay rate Γ(ε)

κexact (5)

ε → ∞ (C∞)

12.5

15.0

17.5

20.0

Buffer width ε (sites)

10−1

100

101

102

Local sink rate γ

Figure 1: Exact three-regime spectral phase diagram and Quantum Zeno turnover.
(a) True exact probe-localized rapidities κexact (ϵ) of Heff (markers) versus closed-form ΓFS (ω; ϵ)
(curves) across ϵ = 1, . . . , 20 for sub-gap Strong RIP (ω0 ∈ {0, 0.8, 1.5}), compensated critical
band edge (ω0crit = 2.04, recovering exact Θ(ϵ−2 ) scaling), and in-band center (ω0 = 4.0, O(1)
plateau). (b) Normalized prefactor ΓFS (ϵ; γ)/r2ϵ at r = 1/2, illustrating monotone convergence
to C∞ and unique Zeno maximum at γ∗∞ = 2J/r = 4.

4

Entropy-Rate Regularity, Thermal Boundary Divergence, and
Two-Sided Maintenance Power

We now resolve every defect in Version 1’s weak-coherence regime (Section 1) and operational
maintenance-power bound (Section 6, Eq. (5)).

4.1

Exact Pure-Dephasing Integral-Monotonicity Sandwich
!

p
p
z
Let ρ =
∈ D+ (C2 ) with p ∈ (0, 1) and 0 < z < p(1 − p). Define d := |2p − 1| ∈
z 1−p
√
[0, 1) and s := d2 + 4z 2 ∈ (d, 1), so the eigenvalues of ρ are λ± = (1 ± s)/2. Introduce the
smooth scalar function on [0, 1):

√
∞
1
1+ u
1X
uk
√ =
F ′ (u) = √ ln
.
4 u 1− u
2 k=0 2k + 1
(19)
1
Because every Taylor coefficient 2(2k+1)
is strictly positive (T27), F ′ is strictly positive (≥ 1/2)
and strictly increasing on [0, 1), diverging logarithmically as u → 1− .
F (u) :=

√
√
√
√
1+ u 1+ u 1− u 1− u
ln
+
ln
,
2
2
2
2

8


Theorem 4.1 (Exact Pure-Dephasing Integral-Monotonicity Sandwich (T25–T28)). Under
pure dephasing ṗ = 0, ż = −γcoh z (γcoh > 0), every full-rank qubit state ρ satisfies the exact
identities
C(ρ) = F (s2 ) − F (d2 ) =

Z s2
d2

F ′ (t) dt,

Ċloss (ρ) = 2γcoh (s2 − d2 ) F ′ (s2 ).

Consequently, for EVERY p ∈ (0, 1) and EVERY 0 < z <
2γcoh C(ρ) ≤ Ċloss (ρ) ≤ 2γcoh

p

(20)

p(1 − p),

F ′ (s2 )
C(ρ).
F ′ (d2 )

(21)

In particular: (i) the lower constant 2γcoh is the sharp modified logarithmic Sobolev inequality
(MLSI) constant, attained in the small-coherence limit limz→0+ Ċloss (ρ)/C(ρ) = 2γcoh uniformly
on every compact purity slice s ≤ smax < 1; and (ii) as ρ approaches any pure state (s → 1− ),
F ′ (s2 ) → +∞ and Ċloss (ρ)/C(ρ) → +∞ unboundedly (T28).
2

)
′ 2
Proof. Since C(ρ) = F (s2 ) − F (d2 ) and ∂(s
= 8z, we obtain ∂C
∂z
∂z = 8zF (s ) and hence
∂C
2
′
2
2
2
′
2
Ċloss = −( ∂z )(−γcoh z) = 8γcoh z F (s ) = 2γcoh (s − d )F (s ). Because F ′ (t) is strictly

increasing on [d2 , s2 ], (s2 − d2 )F ′ (d2 ) ≤
yields (21) directly.

4.2

R s2

′
2
2
′ 2
d2 F (t) dt ≤ (s − d )F (s ). Applying Lemma T25

Exact Thermal-Relaxation Boundary Divergence

What happens when population relaxation accompanies dephasing? Consider the thermal qubit
+
Davies generator ṗ2 = −γ− p2 + γ+ (1 − p2 ) (excited population p2 ∈ (0, 1)), ż = − γ− +γ
z,
2
2
4
with γ− > 0, γ+ ≥ 0. For fixed p2 ∈ (0, 1), expanding C(p2 , z) = c(p2 )z + O(z ) yields
1
′
2
2
c(p2 ) = 1−2p
ln 1−p
p2 = 4F ((1 − 2p2 ) ) > 0.
2
Theorem 4.2 (Exact Thermal-Relaxation Small-Coherence Ratio and Dual Boundary Divergence (T29–T31)). For every p2 ∈ (0, 1) \ {1/2}, the exact small-coherence limit Rth (p2 ) :=
limz→0+ Ċloss (p2 , z)/C(p2 , z) simplifies identically to the two-term formula
Rth (p2 ) =

γ− − γ+ γ+ (1 − p2 ) − γ− p2
+
.
2
1 − 2p2
p2 (1 − p2 ) ln 1−p
p

(22)

2

This formula establishes three sharp phenomena:
1. Gibbs fixed-point reduction (T29): At the stationary population p∗2 = γ+ /(γ− + γ+ ), the
population drift vanishes and Rth (p∗2 ) = γ− + γ+ = 2γcoh identically.
2. Zero-T excited-boundary divergence (T30): For pure amplitude damping (γ+ = 0) at
p2 = 1 − η (0 < η < 1/2, M = ln 1−η
η ),
RAD (1 − η) = γ−


1
1
−
ηM
1 − 2η


∼

γ−
η→0+
−−−−→ +∞.
η ln(1/η)

(23)

3. Finite-T dual boundary divergence (T31): Whenever γ− > 0 and γ+ > 0, Rth (p2 ) diverges
γ+
γ−
to +∞ at both incoherent boundaries: as η ln(1/η)
for p2 = η → 0+ and as η ln(1/η)
for
−
p2 = 1 − η → 1 .
Theorem 4.2 refutes Version 1’s assumption that a uniform small-coherence threshold C0 (δ)
exists over all faithful states under non-dephasing relaxation: populations must be bounded
away from {0, 1} (or fixed at p∗2 ). Figure 2 illustrates both Theorem 4.1 and Theorem 4.2.

9


(b) Thermal Relaxation Boundary Divergences (Rth → + ∞)

Normalized rate Ċ loss/(2γcohC)

7

Exact p = 0.50

Upper p = 0.75

Upper p = 0.50

Exact p = 0.90

Exact p = 0.75

Upper p = 0.90

Small-coherence limit Rth(p2)/(γ − + γ + )

(a) Pure-Dephasing Integral Sandwich & Pure-State Blow-Up

6

5

4

3

2

1
0.0

0.2

0.4

0.6

0.8

1.0

Zero-T AD (γ + = 0, blows up at p2 → 1 − )
Finite-T (γ + /γ − = 0.5, Gibbs p2* = 1/3)
Infinite-T (γ + = γ − , symmetric)

101

Gibbs p2* = 1/3

100

0.0

0.2

0.4

0.6

0.8

1.0

Excited-state population p2

Normalized coherence z/√ p(1 − p)

Figure 2: Exact relative-entropy rate regularity
pand thermal boundary divergences.
(a) Pure-dephasing ratio Ċloss /(2γcoh C) versus z/ p(1 − p) for p ∈ {0.5, 0.75, 0.9} (solid)
bounded above by F ′ (s2 )/F ′ (d2 ) (dashed) and below by the sharp MLSI floor 1. (b) Smallcoherence thermal relaxation limit Rth (p2 )/(γ− + γ+ ) showing exact reduction to 1 at the Gibbs
fixed point p∗2 = 1/3 (γ+ /γ− = 0.5) and dual Θ(1/(η ln(1/η))) divergences near p2 ∈ {0, 1}.

4.3

Repair of Version 1 Eq. (5) and Exponentially Cheap Isolation

Version 1’s Eq. (5) wrote Pextra (ρ) ≥ kB T (κ(ϵ) − δ)C(ρ) for fixed δ > 0, which becomes strictly
negative (vacuous) whenever κ(ϵ) < δ (T07), and cited only a lower bound while claiming
exponentially cheap isolation. We repair both defects completely.
Under pure dephasing (where ∆[ρ] is stationary, so the non-equilibrium free energy difference
satisfies Fβ (ρ) − Fβ (∆[ρ]) = kB T C(ρ)), the First and Second Laws of thermodynamics for any
isothermal Markovian maintenance controller restoring ρdt = edtL (ρ) back to ρ against a thermal
bath at temperature T require entropy export Q̇ctrl /T ≥ Ċloss (ρ), yielding the lower bound
Pextra (ρ) ≥ kB T Ċloss (ρ) [19, 8]. Conversely, a self-contained reversible fresh-copy thermal-swap
protocol achieves equality: over each step dt > 0, one reversibly converts ρdt back to ρ via an
isothermal quasistatic cycle coupled to the bath at temperature T (or equivalently swaps ρdt
with a fresh copy of ρ and isothermally resets ρdt 7→ ρ), which incurs minimum reversible work
Wrev (dt) = Fβ (ρ)−Fβ (ρdt ) = kB T [C(ρ)−C(ρdt )] because Tr[HS (ρ−ρdt )] = 0 and ∆[ρdt ] = ∆[ρ]
∗
under pure dephasing; dividing by dt and taking dt → 0+ yields Pextra
(ρ) = kB T Ċloss (ρ) [12].
′
′
Because F (u) is strictly increasing on [0, 1) with global minimum F (0) = 1/2, every full-rank
state ρ with Bloch radius s ≤ smax < 1 satisfies F ′ (s2 )/F ′ (d2 ) ≤ F ′ (s2max )/F ′ (0) = 2F ′ (s2max )
uniformly over all populations p ∈ (0, 1). Combining this with Theorems 4.1 and 3.2 yields:
Theorem 4.3 (Repaired Two-Sided Maintenance-Power Sandwich & Cheap Isolation (T08,
T32–T33)). On any compact purity slice s ≤ smax < 1 (for arbitrary population p ∈ (0, 1)),
define the universal finite constant
Λ(smax ) :=

1
1 + smax
F ′ (s2max )
= 2F ′ (s2max ) =
ln
≥ 1.
′
F (0)
2smax 1 − smax

(24)

Then under pure dephasing at coherence rate γcoh (ϵ) > 0, the optimal maintenance power
satisfies the uniform, non-vacuous two-sided sandwich
∗
2kB T γcoh (ϵ) C(ρ) ≤ Pextra
(ρ; ϵ) ≤ 2kB T Λ(smax ) γcoh (ϵ) C(ρ).

(25)

In particular, whenever Strong RIP holds (γcoh (ϵ) ≤ C1 r2ϵ with 0 < r < 1), isolation is
rigorously exponentially cheap in buffer width ϵ:
∗
Pextra
(ρ; ϵ) ≤ 2kB T C1 Λ(smax ) r2ϵ C(ρ).

10

(26)


5

Sharp Four-Mechanism Counterexample Taxonomy

Rate inheritance is neither automatically true nor automatically false: its validity depends
critically on spectral support, Markovian memory, symmetry selection, and temporal control.
We establish four exact, self-contained counterexamples showing how naive static-to-dynamical
scaling breaks in both directions (persistent rates despite spatial suppression, and vanishing
rates despite unsuppressed static correlations).
Theorem 5.1 (CE-1: Spectral-Density Filtering & In-Band Resonant Plateau (T35–T36)).
(a) Zero-distance spectral-gap filtering: If a qubit at ϵ = 0 couples transversely (A(0) = 0,
g 2 > 0) to a bath whose static variance V = ⟨B 2 ⟩ > 0 is unsuppressed (f (0) = 1) while
its spectral density vanishes at both transition frequencies (S(±ω0 ) = 0), the Davies rate is
identically 0 despite V > 0 (T35). (b) In-band resonant plateau: In the cavity-buffer chain (8),
at band center ω0 = ωc the exact Feshbach–Schur rate (17) stays O(1) for all ϵ ≥ 1; its ratio to
4g 2 −2ϵ
r
the sub-gap upper envelope C1 r2ϵ diverges exponentially as γC
for odd ϵ (T36; exceeding
1
8
4.36 × 10 by ϵ = 13 at r = 1/2).
Theorem 5.2 (CE-2: Non-Markovian Pseudomode Backflow & Saturation (T37–T38)). Consider a two-level emitter resonantly coupled with strength g > 0 to a damped Lorentzian bath
g 2 λ/π
2 −λ|t| (finite L1
mode with spectral density J(ω) = (ω−ω
2
2 and correlation CB (t) = g e
0 ) +λ
integral G = 2g 2 /λ, Markovian rate ΓMarkov = 2g 2 /λ). The excited-state amplitude c1 (t)
obeys c̈1p+ λċ1 + g 2 c1 = 0, c1 (0) = 1, ċ1 (0) = 0. In the strong-coupling regime 4g 2 > λ2
(Ω := 21 4g 2 − λ2 ),
c1 (t) = e

−λt/2


λ
cos(Ωt) +
sin(Ωt) ,
2Ω


γeff (t) := −2

ċ1 (t)
4g 2 sin(Ωt)
=
. (27)
c1 (t)
λ sin(Ωt) + 2Ω cos(Ωt)

Then:
1. Exact rational negative-rate witness (T37): At g = 5, λ = 6 (Ω = 4) and Pythagorean phase
cos(Ωt) = −4/5, sin(Ωt) = 3/5, the exact instantaneous decay rate is γeff = −150/7 < 0
(P-indivisible coherence revival [2, 18]), whereas ΓMarkov = 25/3 > 0.
2. Envelope saturation (T38): Whenever λ2 < 2g 2 , the long-time population envelope rate λ
is strictly smaller than ΓMarkov = 2g 2 /λ and completely independent of g 2 , breaking linear
scaling in static bath variance.
Theorem 5.3 (CE-3: Two-Qubit Collective Dephasing — DFS Cancellation vs. Superradiance
(T39–T40)). Let two qubits couple identically to a spatially flat bath (f (ϵ) ≡ 1) via HSB =
√
(1)
(2)
(1)
(2)
(σz + σz ) ⊗ B, giving Lindblad !
jump operator L = γ0 (σz + σz ) (γ0 > 0) and rank-1
1 1
Kossakowski matrix Γ = γ0
(∥Γ∥ = 2γ0 ). Between computational basis states with
1 1
(1)

eigenvalues ea , eb ∈ {+2, 0, −2} of σz
γ0
2
2 (ea − eb ) . Consequently:

(2)

+ σz , off-diagonal coherence decays at exact rate

• Inside the antisymmetric decoherence-free subspace (DFS) span{|01⟩, |10⟩} [15], e01 = e10 =
0 gives exact zero decoherence rate ΓDFS = 0 despite unsuppressed f (ϵ) ≡ 1 (T39).
• Inside the symmetric subspace {|00⟩, |11⟩}, e00 − e11 = 4 gives superradiant decay rate
Γsuper = 8γ0 = 4 · (2γ0 ), four times the single-qubit pure-dephasing rate (T40).
Theorem 5.4 (CE-4: Exact Closed-Form CPMG Dynamical Decoupling on Ornstein–Uhlenbeck
Noise (T41–T44)). Consider a qubit at zero spatial separation (ϵ = 0, spatially flat noise f (ϵ) ≡ 1)
subject to stationary Ornstein–Uhlenbeck pure-dephasing noise CB (t) = σ 2 e−|t|/τc (σ, τc > 0),
whose uncontrolled long-time Markovian rate is Γ0 = σ 2 τc . Applying N ≥ 1 equidistant
11


Carr–Purcell–Meiboom–Gill (CPMG) π-pulses [20, 5] at tk = (k − 12 )T /N over total duration
T > 0, let Rx :=
T /(N τc ) > 0 and y := e−x/2 ∈ (0, 1). Then the exact dephasing exponent
1 T RT
χN (T ) = 2 0 0 s(t)s(t′ )CB (t − t′ ) dt dt′ satisfies the universal closed-form identity for EVERY
N ≥ 1 (T41):
χN (T )
x
= N x − 2 tanh
σ 2 τc2
2


− 1 − (−1)N e−N x


1 − sech

x
2

2

(28)

.

Furthermore, the finite-N boundary correction is strictly positive for all N ≥ 1 and x > 0
3
2
(T42), and since g(x) := x12 − x + 2 tanh x2 satisfies g(0) = 0 and g ′ (x) = x4 − tanh2 x2 ≥ 0
globally on [0, ∞) (T44), the effective CPMG rate ΓCPMG (N, T ) := χN (T )/T obeys the global,
non-asymptotic O(1/N 2 ) bound for ALL N ≥ 1, T > 0, τc > 0 (T43):
1
ΓCPMG (N, T )
≤
Γ0
12


T
N τc

2

N →∞

−−−−→ 0.

(29)

Proof. Let τ := T /N , x := τ /τc , and y := e−x/2 . We evaluate χN (T )/(σ 2 τc2 ) directly for
arbitrary N ≥ 1 by partitioning [0, (k + 1)τ ] = R[0, kτ ] ∪ [kτ, (k + 1)τ ] (k = 0, . . . , N − 1). Define
the boundary exponential moment Ek := τc−1 0kτ s(t)e−(kτ −t)/τc dt (E0 = 0). On [kτ, (k + 1)τ ],
the switching function s(t) equals (−1)k on the first half-interval of length τ /2 and (−1)k+1 on
the second half-interval, giving the one-step recursion
Ek+1 = y 2 Ek + (−1)k (y − y 2 ) − (1 − y) = y 2 Ek − (−1)k (1 − y)2 ,


(30)


2

whose unique closed-form solution for every k ≥ 0 is Ek = (−1)k (1−y)
1−(−1)k y 2k (immediate
1+y 2
by induction). The increment ∆k := [χk+1 ((k + 1)τ ) − χk (kτ )]/(σ 2 τc2 ) splits into the self-integral
on [kτ, (k + 1)τ ], namely [x − 2(1 − y)] − (1 − y)2 = x − 3 + 4y − y 2 , plus the cross-integral between
R (k+1)τ
′
[0, kτ ] and [kτ, (k + 1)τ ], namely Ek · τc−1 kτ
s(t′ )e−(t −kτ )/τc dt′ = Ek · (−1)k (1 − y)2 =
4
2
(1−y)4
(1 − (−1)k y 2k ). Using the algebraic identity (−3 + 4y − y 2 ) + (1−y)
= −2 1−y
and
1+y 2
1+y 2
1+y 2


N 2N

1−(−1) y
−1
2 k
summing ∆k from k = 0 to N − 1 via the finite geometric sum N
k=0 (−y ) =
1+y 2
yields
4
χN (T )
1 − y2
N 2N  (1 − y)
=
N
x
−
2N
−
1
−
(−1)
y
,
(31)
σ 2 τc2
1 + y2
(1 + y 2 )2

P

2

2

which equals (28) upon identifying 1−y
= tanh(x/2) and (1−y)
= 1 − sech(x/2) (with the
1+y 2
1+y 2
equivalent polynomial recurrence formally verified for all N ∈ N in T41). Dropping the strictly
positive boundary term (T42) and applying x − 2 tanh(x/2) ≤ x3 /12 (T44) yields (29) (T43).
Remark 5.5 (Fifth Failure Mode: Secular Delocalization). In addition to CE-1 through CE-4,
finite-size strict-secular Davies constructions can delocalize ω = 0 jump operators across the
entire chain, producing separation-independent rate floors (analyzed exhaustively via exact
Bogoliubov 1/N dilution in [11, 12]). Together with CE-1–CE-4, this completes the exact map
of RIP boundaries.

6

Self-Contained Certified Falsification Protocol

Version 1’s Section 7 referred to undefined external notions (“co-moving windows” and “declared
operator subspaces”). We replace it with a completely self-contained protocol and exact artifact
theorem.
Theorem 6.1 (Ballistic Co-Moving Window Artifact vs. Critical Control (T45)). At the gapless
critical band edge of (8)—realized at the Feshbach–Schur frequency ω = ωc − 2J, or equivalently
for exact finite-g poles at the compensated bare probe frequency ω0crit = ωc − 2J + g 2 /J where the
12


(b) CE-4: Exact CPMG O(1/N 2) Suppression at ε = 0

(a) CE-2: Non-Markovian Backflow & Envelope Saturation
Exact non-Markovian |c1(t)|2 (g = 5, λ = 6)

1.0

10

Envelope e −λt = e −6t

Normalized rate ΓCPMG(N, T)/Γ0

Excited-state population |c1(t)|2

Markovian Davies e −(25/3)t
Witness γeff = −150/7 < 0

0.8

Revival (γeff(t) < 0)

0.6

0.4

0.2

0

10−1

10−2

10−3

Exact CPMG (T/τc = 1)

10−4

Exact CPMG (T/τc = 2)
Exact CPMG (T/τc = 4)
Uncontrolled Markovian Γ0 (f(ε) ≡ 1)

0.0
0.0

0.2

0.4

0.6

0.8

1.0

1.2

1.4

100

Time t

101

Number of CPMG π-pulses N (at ε = 0)

Figure 3: Exact non-Markovian and dynamical-decoupling counterexamples to naive
RIP. (a) CE-2: Lorentzian pseudomode (g = 5, λ = 6, Ω = 4) showing excited-state population
|c1 (t)|2 (solid) versus Markovian Davies decay e−(25/3)t (dashed), envelope e−6t (dotted), Pindivisible revival intervals (shaded), and exact rational negative-rate witness γeff = −150/7 < 0
(orange marker). (b) CE-4: Exact CPMG rate suppression ΓCPMG /Γ0 at ϵ = 0 (f (ϵ) ≡ 1)
versus pulse count N , matching our global non-asymptotic bound T 2 /(12N 2 τc2 ) (dashed) over
4+ orders of magnitude.
dressed pole sits at ωb = ωc − 2J without forming a level-repelled sub-gap bound state—the true
−2
decay rate scales algebraically as Γedge
FS (ϵ) = Θ(ϵ ) (Theorem 3.2, Regime II), with consecutive
ϵ 2
ratio ∼ ( ϵ+1 ) . By contrast, a fixed-time or ballistic co-moving window proxy evaluated at
fixed observation time t (prior to Lieb–Robinson arrival τLR = ϵ/(2J)) is bounded by the
perturbative tunneling amplitude squared Pballistic (ϵ; t) ∼ (Jt)2ϵ /(ϵ!)2 , whose per-site contraction
ratio (Jt/(ϵ + 1))2 is strictly smaller than (ϵ/(ϵ + 1))2 for every ϵ > Jt (T45), mimicking
super-exponential suppression at a gapless critical point (Figure 4a).
Protocol 6.2 (Certified Empirical Falsification Protocol for RIP (T46)). To test or falsify
Strong RIP on a physical or numerical platform with buffer width ϵ:
1. Declared operator subspace: Specify explicitly the observable subspace OS (e.g., probe
off-diagonal coherence |0⟩⟨1|, excluding DFS sectors of CE-3).
2. Validated rate extraction: Extract Γmeas (ϵ) either from exact Liouvillian eigenvalues κexact (ϵ)
or from fixed-absolute-time exponential fits over windows t ≫ τLR (ϵ) = ϵ/vLR ; never use
fixed-time t < τLR (ϵ) or co-moving windows.
3. Two mandatory negative controls: (i) Run a dissipation-free baseline (γ = 0) confirming
that the extracted rate vanishes to numerical precision; (ii) run a gap-removed critical
control tuned so the dressed probe frequency lies at the band edge (e.g., compensated
ω0crit = ωc − 2J + g 2 /J, avoiding bare-edge level-repulsion binding) confirming that the
extraction pipeline recovers algebraic decay Θ(ϵ−2 ) rather than spurious exponential decay.
4. Falsification criterion (T46): Once both controls pass in a validated gapped Markovian
regime, Strong RIP (Γ(ϵ) ≤ C1 r2ϵ ) is rigorously falsified if a certified persistent floor
1
Γmeas (ϵ) ≥ Γfloor > 0 persists past the explicit crossover width ϵ∗ > 2 ln(1/r)
ln(C1 /Γfloor ).

13


Normalized magnitude (relative to ε = 1)

(a) Ballistic Window Artifact at Gapless Critical Control
100

(b) Rate Separation Across Exact Regimes & Counterexamples
CE-3: Superrad.
|00⟩⟨11|

10−2

Single-Qubit
ε=0

10−4

Band Edge
ε=8

10−6
10−8

Strong RIP
ε = 8, r = 12

10−10
10−12
10−14

CE-4: CPMG
N = 32, ε = 0

edge

Feshbach--Schur edge ΓFS (ε) ∝ ε −2
Exact Heff comp. edge (ω0crit = 2.04)

CE-3: DFS
|01⟩⟨10|

Fixed-time proxy (Jt)2ε/(ε! )2 (Jt = 2)

10

4×

exact 0

−16

2

4

6

8

10

12

14

10−13

Buffer width ε (sites)

10−11

10−9

10−7

10−5

10−3

10−1

101

Relative decoherence rate (log scale)

Figure 4: Ballistic-window artifact and unified rate-separation map. (a) At the
compensated critical band edge (ω0crit = 2.04), both Γedge
FS (ϵ) (solid purple) and exact Heff
rapidities (markers) decay algebraically as ϵ−2 , whereas a fixed-time proxy at Jt = 2 plunges by
10−8 by ϵ = 10 (red dashed), demonstrating why critical controls are mandatory. (b) Log-scale
comparison of normalized decoherence rates across exact regimes and counterexamples (DFS
exact 0, CPMG N = 32 at ϵ = 0, Strong RIP at ϵ = 8, critical band edge at ϵ = 8, single-qubit
baseline 1, and superradiant 4×).
Table 3: Complete cross-reference between manuscript results, audited Lean 4.36.0 declarations
(46 total in lean/AuditAxioms.lean), and zero-float Python verification suites.
Manuscript Result

Lean 4 Module

Audited Declarations & Python Suite

Sec. 2: Refutation of v1
Lemma 3.2, Repaired Weak RIP,
Factor-of-4, Eq. (5) Repair
Sec. 3: Chebyshev Det., Exact
G1,ϵ /Gϵ,ϵ , 3-Regime Phase
Diagram, Zeno Turnover
Sec. 4: Pure-Dephasing Sandwich,
Thermal Rth Divergences,
Two-Sided Power, ωb Shift
Sec. 5–6: CE-1..CE-4 (Filtering,
Pseudomode −150/7, DFS/4×,
CPMG O(1/N 2 )), CE-5 &
Protocol

WeakRIPAndRepair.lean

T01–T11 (11 thms; 9 axiom-free); Suite 1
(weak_rip_and_refutations)

FeshbachSchurChain.lean

T12–T24 (13 thms; all ⊆ standard axioms);
Suites 2–3 (feshbach_schur, dressed_pole)

EntropyRateAndPower.lean

T25–T34 (10 thms; 6 axiom-free); Suite 4
(entropy_rate_and_thermal_div)

Counterexamples.lean

T35–T46 (12 thms; 7 axiom-free); Suites 5–8
(ce1–ce5)

7

Formal Verification, Reproducibility, and Scope Limitations

7.1

Machine-Checked Lean 4.36.0 and Zero-Float Exact Python Verification

All 46 algebraic, rational, recurrence, and monotonicity headline cores in this paper are
formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry,
0 native_decide, axioms within [propext, Classical.choice, Quot.sound], with 24/46
declarations axiom-free), paired with analytic proofs in the text and cross-checked by an ASTaudited zero-float exact rational/SymPy suite (8 suites, 9/9 pytest -W error). Table 3 maps
paper results to their audited Lean 4 declarations and Python verification suites.
Exact Reproducibility Commands. All Lean proofs, exact Python suites, and figure scripts
are archived under MIT license (release v1.0.1) at https://github.com/lluiseriksson/
rate-inheritance-principle-v2:
lake build && lake env lean lean/AuditAxioms.lean
python3 src/ast_zero_float_audit.py && python3 src/exact_verify.py
14


pytest -v -W error
python3 scripts/generate_figures.py

7.2

Honest Scope, Limitations, and Open Problems

We record four explicit boundaries of our results:
1. Quasi-free vs. interacting gapped buffers: Theorem 3.2 proves Strong RIP completely
for the number-conserving quadratic tight-binding chain (8). Extending non-asymptotic
squared-envelope rate inheritance to interacting gapped spin/boson buffers with strictly
local bulk/boundary dissipation (where multiparticle continua and thermal scattering can
open sub-gap channels) remains a major open mathematical problem.
2. Finite-dimensional Hilbert spaces: All relative-entropy, Davies, and maintenance-power
results hold rigorously on finite-dimensional HS (d < ∞); infinite-dimensional Type III
AQFT extensions are outside the scope of this work.
3. Abstract ordered-field formalization: Our Lean 4.36.0 proofs operate over an axiomatized
OrderedField F (covering both R and Q simultaneously without Mathlib) for all algebraic,
rational, √recurrence, and monotonicity cores; analytic limit passages (such as F ′ (u) =
1
√
√u and g ′ (x) = x2 /4 − tanh2 (x/2)) are proved analytically in the text and crossln 1+
4 u
1− u
checked symbolically in SymPy (exact_verify.py).
4. Classical vs. quantum noise in CE-4: Theorem 5.4 models Ornstein–Uhlenbeck puredephasing noise (equivalently, the infinite-temperature Gaussian dephasing limit); nonGaussian or finite-temperature non-commuting baths require generalized filter-function
analysis [5].

8

Conclusion

We have replaced Version 1’s framing note with a self-contained, formally verified theory of
the Rate Inheritance Principle. Naive static-to-dynamical inheritance fails through diagonal
autocorrelations, Lieb–Robinson light cones, in-band resonances, non-Markovian backflow,
symmetry selection (DFS vs. superradiance), and temporal dynamical decoupling. Conversely,
under explicit operator-weighted or amplitude-mediated sub-gap hypotheses, Strong RIP
holds non-asymptotically with the exact squared-amplitude exponent 2q(ωb ), Quantum Zeno
turnover, and a two-sided operational maintenance-power sandwich proving exponentially cheap
∗
coherence isolation Pextra
(ρ; ϵ) = Θ(kB T r2ϵ C(ρ)). Together, these positive theorems, sharp
counterexamples, and certified falsification controls convert the Rate Inheritance Principle from
an informal heuristic into a rigorous, machine-checked framework.

References
[1] Tillmann Baumgratz, Marcus Cramer, and Martin B. Plenio. Quantifying coherence.
Physical Review Letters, 113(14):140401, 2014.
[2] Heinz-Peter Breuer, Elsi-Mari Laine, and Jyrki Piilo. Measure for the degree of nonMarkovian behavior of quantum processes in open systems. Physical Review Letters,
103(21):210401, 2009.
[3] Heinz-Peter Breuer and Francesco Petruccione. The Theory of Open Quantum Systems.
Oxford University Press, 2002.

15


[4] Jean-Michel Combes and Lawrence Thomas. Asymptotic behaviour of eigenfunctions for
multiparticle Schrödinger operators. Communications in Mathematical Physics, 34(4):251–
270, 1973.
[5] Łukasz Cywiński, Roman M. Lutchyn, Cody P. Nave, and S. Das Sarma. How to enhance
dephasing time in superconducting qubits. Physical Review B, 77(17):174509, 2008.
[6] E. Brian Davies. Markovian master equations. Communications in Mathematical Physics,
39(2):91–110, 1974.
Clustering, conditional reattachment, and locality for finite[7] Lluis Eriksson.
mode quasi-free bosonic states: Exact covariance, fidelity, and lattice bounds.
AIRR.SCIENCE record ARR-2025-7GXFT1VQV98JNA6Q, https://airr.science/
papers/ARR-2025-7GXFT1VQV98JNA6Q/, 2025.
[8] Lluis Eriksson. The conditional maintenance work theorem: Multi-cycle battery-assisted
power lower bounds, exact pinching and non-tracial Petz–Takesaki decompositions, and
type I factorization obstructions. AIRR.SCIENCE record ARR-2025-76C3S3SSMP8HJ8NF,
https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/, 2025.
[9] Lluis Eriksson. The Heisenberg cut as a resource boundary: Exact evanescent
rate inheritance, parity-resolved coherence maintenance, and causal-window diagnostics. AIRR.SCIENCE record ARR-2025-1Q29S482V08T1VV0, https://airr.science/
papers/ARR-2025-1Q29S482V08T1VV0/, 2025.
[10] Lluis Eriksson. Operational coherence maintenance under finite-dimensional open dynamics:
Regularity-complete thermodynamic bounds, exact secular-breakdown thresholds, and
certified rate-proxy diagnostics. AIRR.SCIENCE record ARR-2025-13JDAZFXPP81EBY4,
https://airr.science/papers/ARR-2025-13JDAZFXPP81EBY4/, 2025.
[11] Lluis Eriksson. Stress testing the rate inheritance principle: Exact strict-secular
Davies envelopes, Bogoliubov 1/N dilution, and linearized coherence resource horizons. AIRR.SCIENCE record ARR-2025-1D8QJ84MY09CNBJ8, https://airr.science/
papers/ARR-2025-1D8QJ84MY09CNBJ8/, 2025.
[12] Lluis Eriksson. From static recoverability to maintenance power: A finite-dimensional
typed-contract pipeline with exact Davies ω = 0 obstructions and two-sided power
envelopes. AIRR.SCIENCE record ARR-2026-34XCH3HCWK9ENB44, https://airr.
science/papers/ARR-2026-34XCH3HCWK9ENB44/, 2026.
[13] Vittorio Gorini, Andrzej Kossakowski, and E. C. G. Sudarshan. Completely positive
dynamical semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[14] Matthew B. Hastings and Tohru Koma. Spectral gap and exponential decay of correlations.
Communications in Mathematical Physics, 265(3):781–804, 2006.
[15] Daniel A. Lidar, Isaac L. Chuang, and K. Birgitta Whaley. Decoherence-free subspaces for
quantum computation. Physical Review Letters, 81(12):2594–2597, 1998.
[16] Elliott H. Lieb and Derek W. Robinson. The finite group velocity of quantum spin systems.
Communications in Mathematical Physics, 28(3):251–257, 1972.
[17] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications
in Mathematical Physics, 48(2):119–130, 1976.

16


[18] Ángel Rivas, Susana F. Huelga, and Martin B. Plenio. Quantum non-Markovianity:
characterization, quantification and detection. Reports on Progress in Physics, 77(9):094001,
2014.
[19] Herbert Spohn. Entropy production for quantum dynamical semigroups. Journal of
Mathematical Physics, 19(5):1227–1230, 1978.
[20] Lorenza Viola, Emanuel Knill, and Seth Lloyd. Dynamical decoupling of open quantum
systems. Physical Review Letters, 82(12):2417–2421, 1999.
[21] Andreas Winter and Dong Yang. Operational resource theory of coherence. Physical
Review Letters, 116(12):120404, 2016.

17
