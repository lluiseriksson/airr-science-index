# Integrated Cross-Scale Derivative Bounds, Polchinski Bakry-Emery Flow, and Sharp Windowed Obstructions to Multiscale Log-Sobolev Assembly

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-62METTRRHF9Q081B/](https://airr.science/papers/ARR-2026-62METTRRHF9Q081B/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-62METTRRHF9Q081B/ARR-2026-62METTRRHF9Q081B-v2.pdf](https://airr.science/papers/ARR-2026-62METTRRHF9Q081B/ARR-2026-62METTRRHF9Q081B-v2.pdf)
- **AIRR Identifier:** `ARR-2026-62METTRRHF9Q081B` (`v2`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, logarithmic Sobolev inequality, Polchinski renormalization group, Bakry-Emery flow, Bauerschmidt-Bodineau assembly, cross-scale derivative bounds, Rothaus closure, Finding F-ABS, windowed lattice gauge theory, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.48/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202662mettrrhf9q081b.v2](https://n2t.net/ark:/77985/a1arr202662mettrrhf9q081b.v2)

## How to Cite

> Lluis Eriksson (2026). Integrated Cross-Scale Derivative Bounds, Polchinski Bakry-Emery Flow, and Sharp Windowed Obstructions to Multiscale Log-Sobolev Assembly. AIRR.SCIENCE, ARR-2026-62METTRRHF9Q081B (v2). https://airr.science/papers/ARR-2026-62METTRRHF9Q081B/

```bibtex
@article{arr_2026_62mettrrhf9q081b,
  author  = {Lluis Eriksson},
  title   = {{Integrated Cross-Scale Derivative Bounds, Polchinski Bakry-Emery Flow, and Sharp Windowed Obstructions to Multiscale Log-Sobolev Assembly}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-62METTRRHF9Q081B (v2)},
  url     = {https://airr.science/papers/ARR-2026-62METTRRHF9Q081B/},
}
```

## Abstract

We present a complete, self-contained, formally verified Version 2 reconstruction of Record ARR-2026-62METTRRHF9Q081B. All unproved four-dimensional continuum Yang-Mills claims, unconditional volume-uniform lattice logarithmic Sobolev inequality (LSI) assertions, inverted renormalization-group flow premises, and unverified large-field absorption closures from Version 1 are explicitly retracted and adjudicated in Section 1 and Table 1. In their place, we isolate and mechanize from first principles the exact finite-dimensional ordered-field and algebraic theory underlying integrated cross-scale derivative bounds, discrete Polchinski/Gaussian-convolution Bakry-Emery flow, Bauerschmidt-Bodineau multiscale LSI assembly, sharp three-mode counterexamples and bound-collapse obstructions, and necessary-and-sufficient windowed-to-global assembly criteria. All 66 headline theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 across five modular files (-DwarningAsError=true, 0 sorry, 0 admit, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), universally quantified over Archimedean ordered fields carrying a zero-axiom exponential-logarithm interface and concretely instantiated over Q for purely rational witnesses, and mirrored 1:1 by an AST-audited zero-float Python/SymPy suite (5/5 exact suites, 7/7 pytest -W error, 0 float literals or casts). Key contributions include: (1) the exact discrete Gaussian-convolution Riccati semigroup law, telescoping cross-scale Hessian conservation, 2x2 block-Hessian Schur complement stability threshold, sharp Bauerschmidt-Bodineau multiscale LSI assembly, and cleanly separated L1 sweeping-out, shifted-expectation Poincare factorization, and variance-controlled essential-supremum Rothaus tight-LSI closure; (2) formal adjudication of Finding F-ABS proving unconditional absorption failure without strong-form large-field suppression, a closed-form correction to Version 1's implicit saturated absorption window k_abs(beta_0) = (c beta_0 eps_*^2 - Gamma_0)/(Lambda_dim + c Delta_beta eps_*^2) with exact rational witness 12000/4001 < 3 excluding k = 3 at beta_0 = 400, a uniform multiscale assembly certificate under geometric drift decay, and a signed mod-2*pi pigeonhole proof underlying the d = 2 axial-gauge conditional obstruction; (3) three sharp obstruction modes covering non-summable drift and the massless N-site chain (lambda_1 <= 12/(N(N+1))), discrete-chain rare-event perturbations (alpha_LSI <= 2/log(1/delta)), and volume-window exit / extensive Holley-Stroock degradation; and (4) an exact windowed-to-global assembly ledger with an if-and-only-if critical-threshold dichotomy (q < 1 vs q = 1 vs q > 1), Cauchy-Schwarz optimal weight allocation, local-neighborhood zero-calculus proof of the exact spectral-gap factor lambda_1 >= alpha_*, and exact rational certificates. All code and artifacts are archived in public MIT repository lluiseriksson/cross-scale-derivative-lsi-v2 (tag v1.0.2).

## Full Text

AIRR.SCIENCE · ARR-2026-62METTRRHF9Q081B v2 [Mathematical Physics] 16 Dec 2026

Integrated Cross-Scale Derivative Bounds, Polchinski
Bakry–Émery Flow, and Sharp Windowed
Obstructions to Multiscale Log-Sobolev Assembly
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

(Version 2 of Record ARR-2026-62METTRRHF9Q081B)
Abstract

We present a complete, self-contained, formally verified Version 2 reconstruction of AIRR.SCIENCE
Record ARR-2026-62METTRRHF9Q081B. All unproved four-dimensional continuum Yang–Mills claims,
unconditional volume-uniform lattice logarithmic Sobolev inequality (LSI) assertions, inverted
renormalization-group flow premises, and unverified large-field absorption closures from Version 1
are explicitly retracted and adjudicated in Section 1 and Table 1. In their place, we isolate and
mechanize from first principles the exact finite-dimensional ordered-field and algebraic theory underlying
integrated cross-scale derivative bounds, discrete Polchinski/Gaussian-convolution Bakry–Émery flow,
Bauerschmidt–Bodineau multiscale LSI assembly, sharp three-mode counterexamples and boundcollapse obstructions, and necessary-and-sufficient windowed-to-global assembly criteria. All 66
headline theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 across five modular
files (-DwarningAsError=true, zero sorry, zero admit, zero native_decide, axioms strictly within
[propext, Classical.choice, Quot.sound]), universally quantified over Archimedean ordered fields
carrying a zero-axiom exponential-logarithm interface and concretely instantiated over Q for purely
rational witnesses, and mirrored 1:1 by an AST-audited zero-float Python/SymPy suite (5/5 exact
suites, 7/7 pytest -W error, zero float literals or casts). Key contributions include: (i) the exact
discrete Gaussian-convolution Riccati semigroup law, telescoping cross-scale Hessian conservation,
2 × 2 block-Hessian Schur complement stability threshold, sharp Bauerschmidt–Bodineau multiscale
LSI assembly, and cleanly separated L1 sweeping-out, shifted-expectation Poincaré factorization, and
essential-supremum Rothaus tight-LSI closure; (ii) formal adjudication of Finding F-ABS proving
unconditional absorption failure without strong-form large-field suppression, a closed-form correction to
Version 1’s implicit saturated absorption window kabs (β0 ) = (cβ0 ε2∗ − Γ0 )/(Λdim + c∆βε2∗ ), a uniform
multiscale assembly certificate under geometric drift decay, and a signed mod 2π pigeonhole proof
underlying the d = 2 axial-gauge conditional obstruction; (iii) three sharp obstruction modes covering
non-summable drift and the massless N -site chain (λ1 ≤ 12/(N (N + 1))), discrete-chain rare-event
perturbations (where Poincaré stays > 1 while LSI collapses as 2/ log(1/δ)), and volume-window exit /
extensive Holley–Stroock degradation; and (iv) an exact windowed-to-global assembly ledger with an
if-and-only-if critical-threshold dichotomy (q < 1 vs. q = 1 vs. q > 1), Cauchy–Schwarz optimal weight
allocation, local-neighborhood zero-calculus proof of the exact spectral-gap factor λ1 ≥ α∗ , and exact
rational certificates.

Contents
1 Introduction, Explicit Retraction of Version 1, and Scope
1.1 Explicit Retraction and Adjudication of Version 1 . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Non-Overlap with Companion Records and Distinct Scope of Version 2 . . . . . . . . . . . .
1.3 Verification Architecture and Transparent Trust Boundaries . . . . . . . . . . . . . . . . . .

2
2
2
3

2 Ordered-Field Core and Exact Polchinski Bakry–Émery Flow
2.1 Zero-Axiom Exponential-Logarithm Flow Core . . . . . . . . . . . . . . . . . . . . . . . . .
2.2 Exact Polchinski / Gaussian-Convolution Riccati Calculus . . . . . . . . . . . . . . . . . . .
2.3 Bauerschmidt–Bodineau Multiscale LSI Assembly, Sweeping-Out, and Rothaus Closure . .

4
4
5
6

1


3 Finite-Lattice Cross-Scale Models, Finding F-ABS, and Exact Window Scaling
7
3.1 Unconditional Wilson Energy–Distance and Per-Direction Derivative Bounds . . . . . . . .
8
3.2 Formal Adjudication of Finding F-ABS and Corrected Closed-Form Double Window . . . .
8
3.3 Geometric-Drift Multiscale Assembly Certificate and Signed d = 2 Axial-Gauge Impossibility 10
4 Sharp Three-Mode Obstructions Proving Necessity of All Audited Inputs

10

5 Exact Windowed-to-Global Assembly Ledger and Critical-Threshold Dichotomy

12

6 Machine-Checked Verification Ledger and Reproducibility

13

7 Conclusion and Open Frontier

15

A Complete 66-Theorem Lean 4.36.0 Axiom-Audit Inventory

17

1

Introduction, Explicit Retraction of Version 1, and Scope

Multiscale renormalization-group (RG) decomposition has become one of the most powerful conceptual
frameworks for establishing functional inequalities—especially logarithmic Sobolev inequalities (LSIs)—for
interacting spin and lattice gauge measures [4, 5, 13, 1]. Unlike single-scale Bakry–Émery curvature criteria,
which break down whenever the bare potential develops non-convex regions (such as antipodal plaquettes in
compact Wilson lattice gauge theory [15, 9]), a multiscale decomposition splits the global entropy Entµ (f 2 )
across scales k = 0, . . . , K − 1 and asks two quantitative questions:
(i) Does each renormalized single-scale conditional measure satisfy a uniform LSI with constant αk > 0,
even in the presence of bounded non-convexity compensated by the scale covariance ck ?
(ii) Are the integrated cross-scale derivatives—measuring how fluctuations at scale k couple to the renormalized effective potential generated by finer scales < k—summable across the active scale range, and
do large-field events stay sufficiently suppressed to be absorbed into the small-field geometric decay?
Version 1 of Record ARR-2026-62METTRRHF9Q081B attempted to replace Assumption 5.4 of the companion record ARR-2026-3TG8KQ8WTF9M4SP7 [9] and, together with single-scale curvature estimates from
ARR-2026-7709A2RGAP84Y9YZ [11] and Balaban-type large-field hypotheses [2, 3], deduce a volume-uniform
LSI for Wilson lattice gauge theory at weak coupling. A rigorous mathematical audit reveals that Version 1
mixed genuine finite-dimensional algebraic identities and valid single-scale toy bounds with unproved
continuum/infinite-volume assertions, an inverted-sign RG coupling flow, an unproved strong-exponent absorption hypothesis (Finding F-ABS), and an implicit window denominator that omitted the running-coupling
shift −k∆β.

1.1

Explicit Retraction and Adjudication of Version 1

To establish an unambiguous scientific record, we explicitly retract every unproved continuum, infinitevolume, or unconditional four-dimensional Yang–Mills claim from Version 1. Table 1 records the exact
disposition of every major claim, hypothesis, and formula in Version 1.

1.2

Non-Overlap with Companion Records and Distinct Scope of Version 2

This manuscript forms a strictly disjoint pillar alongside four companion records in the same formalverification series:
• ARR-2026-3TG8KQ8WTF9M4SP7 [9] treats single-product entropy tensorization, Herbst sub-Gaussian concentration, geometric birth–death versus asymmetric Bernoulli LSI separation, and single-rotor/doublewell Holley–Stroock bounds.
• ARR-2026-7709A2RGAP84Y9YZ [11] treats orbit-space Ricci/sectional curvature and covariant Faddeev–
Popov geometry.
• ARR-2026-6RKVSY9K529RTVRV [10] treats multiscale martingale variance telescoping and three-regime
Poincaré propagation.
• ARR-2026-6TNWJANDFS91097E [8] treats Efron–Stein influence bounds and approximate tensorization
obstructions.
2


Table 1:
Complete mathematical audit and disposition of Version 1 claims in Record
ARR-2026-62METTRRHF9Q081B. Every surviving finite-dimensional result is formally mechanized in
Lean 4.36.0 and SymPy.
Version 1 Claim / Input

Disposition

Exact v2 Adjudication & Lean Reference

Unconditional 4D continuum
Yang–Mills / volume-uniform
Wilson LSI
Inverted RG flow (βk growing
with k, p0 (gk ) → ∞ along cascade)
Unconditional
Absorption
Step (v1 Thm 1.1 / Eq. (16))

Retracted

No unconditional volume-uniform LSI for 4D SU (Nc ) Wilson theory is
proved here; all infinite-volume gauge claims are withdrawn.

Retracted

Implicit saturated
kabs in v1 §1.5

window

Corrected

Per-direction Wilson bound
(v1 Lemma 3.1)
Energy–distance & SU (2) angle identities (v1 Eqs. (13),
(24))
Sweeping-out defective LSI,
shifted
factorization
&
Rothaus closure (v1 §6)

Retained
Verified
Retained
Verified

Under 1-loop asymptotic freedom βk = β0 − k∆β decreases with k; perturbative control holds strictly inside k ≤ k∗ (β0 ) (asymptotic_freedom_
window_iff).
Finding F-ABS formally proved (f_abs_obstruction_exact): boundedp0 suppression fails absorption for all k ≥ kfail ; strong form requires
explicit hypothesis (H-ABS).
Solving βk = β0 − k∆β explicitly adds +c∆βε2∗ to the denominator
(absorption_window_saturated_closed_form); v1 over-counted boundary integer scales (e.g. k = 3 at β0 = 400).
Exact squared bound c2W = 2(d − 1)2 β 2 /Nc proved unconditionally
(wilson_per_direction_derivative_bound).
Proved algebraically over arbitrary fields (wilson_energy_distance_
identity, wilson_su2_angle_distance_identity).

SU (2), d = 2 single-plaquette
tail & U (1) conditional impossibility (v1 §7)
Spectral-gap factor correction
λ1 ≥ α∗ (v1 App. A)

Retained
Verified

&

Retained
Verified

&

Refuted / Conditional

&
&

Reconstructed
& Scoped

2 -defective) sweeping-out
Mechanized cleanly separating L1 (M∞
(sweeping_out_defective_lsi), shifted Gk+1 Poincaré factorization
(shifted_ess_sup_poincare_factorization), and variance-controlled
essential-supremum Rothaus closure (rothaus_tight_lsi_closure,
windowed_sweeping_out_rothaus_master).
Exact eβ cancellation (su2_single_plaquette_tail_cancellation),
block union bound, and axial-gauge pigeonhole impossibility (u1_axial_
gauge_conditional_impossibility).
Zero-calculus Archimedean proof eliminating the spurious factor of 2
in α∗ /2 (lsi_implies_spectral_gap_exact_factor) + SymPy Taylor
certificate.

By contrast, the present paper constructs a self-contained, formally verified theory of integrated cross-scale
derivative calculus, Polchinski Bakry–Émery renormalization flow, Bauerschmidt–Bodineau multiscale LSI
assembly, sharp three-mode LSI obstructions, and necessary-and-sufficient windowed-to-global assembly
criteria on finite lattices.

1.3

Verification Architecture and Transparent Trust Boundaries

Every theorem stated in Sections 2–5 is formally proved in standalone zero-Mathlib Lean 4.36.0 across five
modular files (CrossScaleFieldCore, PolchinskiBakryEmeryFlow, FiniteLatticeCrossScaleModels,
SharpThreeModeObstructions, and WindowedGlobalAssemblyLedger) totaling 66 audited headline
theorems, compiled with -DwarningAsError=true and checked by AuditAxioms.lean to depend strictly
on standard kernel axioms [propext, Classical.choice, Quot.sound] with zero sorry, zero admit, and
zero native_decide.
Explicit Trust Boundaries and Standing Conditional Wilson/Balaban Inputs. Because our
Lean development deliberately avoids external dependencies (zero Mathlib), it mechanizes the exact
finite-dimensional ordered-field, combinatorial, and algebraic skeleton of multiscale LSI assembly rather than
measure-theoretic integration, Lie-group differential geometry, or continuous Polchinski PDEs. Real-analytic
transcendental functions are represented through a minimal, zero-axiom structure ExpLogFlowField R over
an ordered field R (Definition 2.1). In classical analysis, (R, exp, ln) canonically inhabits ExpLogFlowField
R and ArchOrderedField R; all purely rational theorems and concrete witnesses (wilson_per_direction_
derivative_bound, rational_massless_chain_concrete_witness, rational_three_regime_separation_witness, rational_
double_window_certificate) instantiate directly over core Rat with zero transcendental hypotheses. Where
continuum or non-Abelian Wilson lattice gauge theory is discussed in Section 3, all unproved analytic inputs
from the Balaban/Wilson program are explicitly isolated as standing conditional hypotheses and never
silently assumed inside unconditional theorems:
• (B1)–(B4) (Balaban small-field inputs [2, 3]): analyticity and exponential decay of polymer activities
inside the small-field region Ωsf
k and uniform control of the residual derivative vSk,res across the
perturbative window k ≤ k∗ (β0 ).

3


• (H-SFI) (Slow-field interface bound): uniform boundary control of conditional block activities under
fixed coarse slow fields Gk+1 .
• (H-P0) (Power-law large-field penalty): Balaban-type large-field probability suppression exp(−csf p0 (gk ))
with coupling-dependent exponent p0 (gk ) remaining bounded along the asymptotic-freedom window.
• (H-ABS) (Strong-form absorption exponent): the strictly stronger conditional suppression ess supGk+1 µk (Zk (B) |
−(d−1)k

2

Gk+1 ) ≤ Cblk e−cβk ε∗ required to absorb geometric small-field decay LRG

(Theorem 3.2(a),(c)).

• (H-YGZ) (Uniform fiber LSI ): uniform positive lower bound α̂0 > 0 on single-scale RG fiber LSI
constants without volume- or β-degrading Holley–Stroock factors [11, 9].

2

Ordered-Field Core and Exact Polchinski Bakry–Émery Flow

2.1

Zero-Axiom Exponential-Logarithm Flow Core

Let (R, +, ·, ≤) be a linearly ordered field satisfying the Archimedean property (ArchOrderedField R: for every
x ∈ R, there exists n ∈ N with x < n · 1R , canonically inhabited in Lean by core Rat and classically by R).
Definition 2.1 (Exponential-Logarithm Flow Field). An exponential-logarithm flow interface ExpLogFlowField
R over an ordered field R consists of maps exp, log : R → R satisfying five elementary laws:
(1) exp(0) = 1;
(2) exp(x + y) = exp(x) exp(y) for all x, y ∈ R;
(3) 1 + x ≤ exp(x) for all x ∈ R;
(4) log(exp(x)) = x for all x ∈ R;
(5) exp(log(x)) = x for all x > 0.
From these five field laws alone—without derivatives, power series, or real completeness—Module 1
(CrossScaleFieldCore.lean) derives 12 foundational analytic and combinatorial lemmas used throughout
the multiscale theory.
Theorem 2.2 (Ordered-Field Core Identities and Inequalities). Let E be an ExpLogFlowField R over an
ordered field R. Then:
(a) (exp_pos, exp_neg_eq_inv, exp_monotone) For all x, y ∈ R, exp(x) > 0, exp(−x) = exp(x)−1 , and x ≤
y =⇒ exp(x) ≤ exp(y).
(b) (exp_neg_le_inv_one_add, exp_quadratic_lower_bound, log_le_sub_one) For all x ≥ 0, exp(−x) ≤ (1 + x)−1
and 1 + x + x2 /4 ≤ exp(x) (via exp(x) = exp(x/2)2 ≥ (1 + x/2)2 ); for all x > 0, log(x) ≤ x − 1.
(c) (weighted_cauchy_schwarz_engel) For any n ∈ N and sequences a, w : N → R with wi > 0 for i < n,
n−1
X

ai

2

≤

n−1
X

i=0

wi

n−1
X a2 

i=0

i

wi
i=0

.

(d) (discrete_gronwall_exponential, discrete_gronwall_multiplicative) If uk+1 ≤ e2δk uk + γk for k < K, then
K−1
 K−1
 K−1

X 
X
X
uK ≤ exp 2
δj u0 +
γk exp 2
δj .
j=0

k=0

j=k+1

Likewise, if uk ≥ 0 and uk+1 ≤ (1 + ηk )uk + bk for k < K, then uK ≤ exp(
P
PK−1
k<K bk exp(
j=k+1 ηj ).

j<K ηj )u0 +

P

(e) (geometric_sum_exact_identity, geometric_sum_uniform_bound, harmonic_dyadic_lower_bound) For all r ∈ R and
PK−1
PK−1
K ∈ N, (1 − r) k=0 rk = 1 − rK ; for 0 ≤ r < 1, k=0 rk ≤ (1 − r)−1 ; and for all m ∈ N,
m
2X
−1

k=0

1
m
≥ 1+ .
k+1
2
4


Proof. We outline the zero-calculus ordered-field proofs mechanized in CrossScaleFieldCore.lean:
• Positivity, inversion, and monotonicity: Writing exp(x) = exp(x/2)2 ≥ 0 and exp(x) exp(−x) =
exp(0) = 1 ̸= 0 forces exp(x) > 0 and exp(−x) = exp(x)−1 . For x ≤ y, 1 ≤ 1 + (y − x) ≤ exp(y − x), so
multiplying by exp(x) > 0 yields exp(x) ≤ exp(y).
• Decay, quadratic lower bound, and logarithm tangent: For x ≥ 0, inverting 0 < 1 + x ≤ exp(x) gives
exp(−x) ≤ (1 + x)−1 . Squaring 0 ≤ 1 + x/2 ≤ exp(x/2) gives 1 + x + x2 /4 ≤ exp(x) without power
series. Substituting log x into 1 + u ≤ exp(u) for x > 0 gives 1 + log x ≤ x.
2

2

2

2

(av−bu)
• Weighted Cauchy–Schwarz (Engel form): The two-term identity au + bv − (a+b)
u+v = uv(u+v) ≥ 0 (u, v > 0)
P
closes the induction on n after clearing the positive denominator i<n wi .

• Discrete Grönwall: Inducting on K, multiplying the step-m hypothesis by exp(2δm ) > 0, and applying
Pm−1
Pm
exp(2δm ) exp(2 j=k+1 δj ) = exp(2 j=k+1 δj ) telescopes both the initial term and every forcing term
γk . The multiplicative variant substitutes δk = ηk /2 via 1 + ηk ≤ exp(ηk ).
P
• Geometric and dyadic harmonic sums: Telescoping (1 − r) k<K rk = 1 − rK immediately gives
P
k
−1
for 0 ≤ r < 1. For the harmonic sum, splitting [0, 2k+1 ) into [0, 2k ) and [2k , 2k+1 )
k<K r ≤ (1 − r)
k
bounds each of the 2 tail terms below by (2k+1 )−1 , adding exactly 2k /2k+1 = 1/2 per doubling step.

2.2

Exact Polchinski / Gaussian-Convolution Riccati Calculus

In Polchinski’s continuous renormalization group [13] and the Bauerschmidt–Bodineau multiscale decomposition [4, 5], integrating out a Gaussian fluctuation field of covariance c ≥ 0 transforms a quadratic potential
V0 (x) = 12 Ax2 (A > 0) into the renormalized potential Vc (y) = 21 Rc (A)y 2 with precision operator
Rc (A) :=

A
.
1 + cA

Module 2 (PolchinskiBakryEmeryFlow.lean) mechanizes the exact discrete semigroup algebra, telescoping
Hessian conservation law, and 2 × 2 block-Hessian Schur complement reduction.
Theorem 2.3 (Polchinski Riccati Semigroup and Telescoping Hessian Conservation). Over any ordered
field R:
(a) (gaussian_convolution_riccati_step) For A > 0 and c ≥ 0, Rc (A) > 0 and Rc (A)−1 = A−1 + c.
(b) (polchinski_riccati_semigroup) For A > 0 and c1 , c2 ≥ 0, Rc2 (Rc1 (A)) = Rc1 +c2 (A).
(c) (polchinski_cross_scale_hessian_diff) For A > 0 and c ≥ 0, the cross-scale Hessian step satisfies the
exact discrete Riccati identity and sharp quadratic bound
A − Rc (A) = c A Rc (A),

0 ≤ A − Rc (A) ≤ cA2 .

(d) (polchinski_telescoping_hessian_sum) Along any K-step Riccati flow Hk+1 = Rck (Hk ) with ck ≥ 0 and
Hk > 0, the integrated cross-scale Hessian drop telescopes identically:
K−1
X

ck Hk Hk+1 = H0 − HK .

k=0

Proof. (a) Since c ≥ 0 and A > 0, the denominator 1 + cA > 0, so Rc (A) > 0. Direct multiplication
A
gives Rc (A)(A−1 + c) = 1+cA
· 1+cA
= 1, proving Rc (A)−1 = A−1 + c. (b) Applying (a) twice gives
A
−1
−1
−1
Rc2 (Rc1 (A)) = Rc1 (A) + c2 = A + c1 + c2 = Rc1 +c2 (A)−1 ; since both precision operators are strictly
positive, equality of reciprocals implies equality. (c) Multiplying Rc (A)−1 = A−1 + c by ARc (A) yields
A = Rc (A) + cARc (A), i.e. A − Rc (A) = cARc (A) ≥ 0; hence Rc (A) ≤ A and A − Rc (A) ≤ cA2 . (d)
By (c), ck Hk Hk+1 = Hk − Hk+1 for each k < K, and summing from k = 0 to K − 1 telescopes identically
to H0 − HK .
Hcc Hcf 
Theorem 2.4 (Exact Two-Block Schur Complement Cross-Derivative Reduction). Let H = Hcf
Hf f
be a symmetric 2 × 2 coarse-fast block Hessian with Hf f > 0, and define the effective coarse Hessian
2
Heff := Hcc − Hcf
/Hf f .

5


(a) (two_block_schur_cross_derivative) For all (x, y) ∈ R2 ,

Hcf 2
Hcc x2 + 2Hcf xy + Hf f y 2 = Heff x2 + Hf f y +
x ,
Hf f
2
and integrating out the fast mode y reduces the coarse Hessian by exactly Hcc − Heff = Hcf
/Hf f ≥ 0.

(b) (schur_cross_scale_stability_iff) Strict convexity of the renormalized coarse potential holds if and only
if the cross-scale coupling stays strictly subcritical:
2
Heff > 0 ⇐⇒ Hcf
< Hcc Hf f .

Proof. Completing the square in the fast variable y with Hf f > 0 yields the exact identity in (a), and
2
2
Hcc − Heff = Hcf
/Hf f ≥ 0 follows directly from Hcf
≥ 0 and Hf f > 0. For (b), multiplying Heff =
2
2
Hcc − Hcf /Hf f by Hf f > 0 gives Hf f Heff = Hcc Hf f − Hcf
, which is strictly positive if and only if
2
Hcf < Hcc Hf f .
Theorem 2.5 (Semigroup Commutation Chain and Non-Convex Bakry–Émery Absorption). Let E be an
ExpLogFlowField R over an ordered field R.
(a) (semigroup_commutation_chain) If scale energies satisfy Uk+1 ≤ e2δk Uk for all k < K, then
 K−1
X 
δj U0 .
UK ≤ exp 2
j=0

(b) (polchinski_bakry_emery_local_constant) Let µk ∈ R be a lower bound on the scale-k renormalized potential
Hessian ∇2 Vk (possibly negative, µk < 0). Whenever the Gaussian covariance scale ck > 0 satisfies
1 + ck µk > 0 (equivalently ck < (−µk )−1 when µk < 0), the Bauerschmidt–Bodineau renormalized
Bakry–Émery curvature is strictly positive:
λk :=

1
1 + ck µk
+ µk =
> 0.
ck
ck

Proof. (a) Immediate specialization of Theorem 2.2(d) with γk ≡ 0. (b) Since ck > 0, c−1
k +µk = (1+ck µk )/ck ,
which is strictly positive whenever 1 + ck µk > 0.

2.3

Bauerschmidt–Bodineau Multiscale LSI Assembly, Sweeping-Out, and
Rothaus Closure

We now present the central multiscale assembly inequalities of Pillar 1, establishing both the sharp
Bauerschmidt–Bodineau form [4] and the reconstructed sweeping-out / Rothaus closure chain of Version 1 §6
[14, 16, 12, 1].
Theorem 2.6 (Sharp Bauerschmidt–Bodineau Multiscale LSI Assembly). Let E be an ExpLogFlowField R.
Suppose a K-scale decomposition satisfies:
PK−1
(i) Entropy chain rule: Enttot = k=0 Entk ;
(ii) Per-scale renormalized LSI: Entk ≤ α2k Ek with αk > 0 for each k < K;
(iii) Cross-scale Polchinski drift bound: Ek ≤ wk exp 2

Pk−1

j=0 δj


Etot for each k < K.

Then:
(a) (bauerschmidt_bodineau_multiscale_lsi_assembly) The global decomposition obeys


K−1
 k−1
X wk
X 
Enttot ≤ 2 
exp 2
δj  Etot .
αk
j=0
k=0

Whenever K ≥ 1 and wk > 0 (so the resistance sum is strictly positive), this yields the inverse-constant
PK−1
P
−1
assembly bound αeff
≤ k=0 (wk /αk ) exp(2 j<k δj ) (Definition 5.1).
6


(b) (bauerschmidt_bodineau_uniform_drift_corollary) If Etot ≥ 0, wk ≥ 0,
P
2∆max
Etot , uniformly in K.
k<K wk /αk ≤ B, then Enttot ≤ 2Be

j<k δj ≤ ∆max for all k < K, and

P

(c) (bauerschmidt_bodineau_sharpness_attainment) If equality holds in (ii) and (iii) at every scale k < K, then
equality holds identically in (a): no constant in the Bauerschmidt–Bodineau assembly inequality can be
improved.
Proof. (a) For each
P k < K, multiplying the drift bound (iii) by 2/αk > 0 and chaining with (ii) gives Entk ≤
2(wk /αk ) exp(2 j<k δj )Etot . SummingP
over k = 0, . . . , K − 1 via (i) and factoring out 2 and Etot proves the
assembly bound. (b) Under wk ≥ 0 and j<k δj ≤ ∆max , monotonicity of exp bounds each exponential factor
 2∆
P
P
P
max
uniformly by exp(2∆max ), yielding k<K (wk /αk ) exp(2 j<k δj ) ≤
≤ Be2∆max . (c)
k<K wk /αk e
When every scale satisfies (ii) and (iii) with equality, term-by-term congruence of finite sums replaces each
inequality by an identity.
Theorem 2.7 (Sweeping-Out Defective LSI, Shifted Factorization, and Rothaus Closure). Let α̂0 > 0 be a
PK−1
uniform per-scale fiber LSI/Poincaré constant across scales k = 0, . . . , K − 1, and let k=0 Ek = Etot . To
P
(1)
(1)
K−1
avoid conflating L1 and essential-supremum cross-scale bounds, let D∗ := k=0 Dk denote an integrated
P
K−1
(L1 ) cross-scale sum and D∗sh := k=0 Dksh denote a shifted (Gk+1 ) essential-supremum cross-scale sum.
P
(a) (sweeping_out_defective_lsi) If Enttot = k<K Entk , Entk ≤ (2/α̂0 )Fk , and the L1 sweeping-out split
(1)
2
Fk ≤ 2Ek + 2M∞
Dk holds for all k < K (where M∞ controls ∥f ∥∞ ), then
(1)

Enttot ≤

4
4D∗
2
Etot +
M∞
.
α̂0
α̂0

P
−1
(b) (shifted_ess_sup_poincare_factorization) If Vartot =
k<K Vk , Vk ≤ α̂0 Gk , and the shifted tower
sh
factorization Gk ≤ 2Ek + 2Dk Etot holds for all k < K, then
Vartot ≤

2(1 + D∗sh )
Etot ,
α̂0

i.e., λ1 ≥

α̂0
.
2(1 + D∗sh )

(c) (rothaus_tight_lsi_closure) Combining Rothaus centering Ent(f 2 ) ≤ Ent(f˜2 ) + 2 Var(f ) with a variancedefective LSI Ent(f˜2 ) ≤ CLS E(f, f ) + Cdef Var(f ) (CLS > 0, Cdef ≥ 0) and spectral gap Var(f ) ≤
λ−1
1 E(f, f ) (λ1 > 0) yields a tight LSI with exact constant
αtight =

2λ1
> 0,
CLS λ1 + Cdef + 2

Ent(f 2 ) ≤

2
E(f, f ).
αtight

(1)

2
Proof. (a) Multiplying Fk ≤ 2Ek + 2M∞
Dk by 2/α̂0 > 0, chaining with Entk ≤ (2/α̂0 )Fk , and summing
P
P
(1)
(1)
2
2
over k < K gives Enttot ≤ (4/α̂0 ) k<K Ek + (4M∞
/α̂0 ) k<K Dk = (4/α̂0 )Etot + (4D∗ /α̂0 )M∞
. (b)
−1
sh
Analogously, multiplying Gk ≤ 2Ek + 2Dk Etot by α̂0 > 0 and summing over k < K gives Vartot ≤
2(1+D sh )

∗
α̂0−1 (2Etot + 2D∗sh Etot ) =
Etot . (c) Substituting the variance-defective LSI into Rothaus centering
α̂0
2
gives Ent(f ) ≤ CLS E(f, f ) + (Cdef + 2) Var(f ). Applying Var(f ) ≤ λ−1
1 E(f, f ) with Cdef + 2 > 0 gives
Ent(f 2 ) ≤ CLS + (Cdef + 2)λ−1
E(f, f ). Setting αtight = 2λ1 /(CLS λ1 + Cdef + 2) satisfies αtight > 0 and
1
2/αtight = CLS + (Cdef + 2)λ−1
1 identically.

Figure 1 illustrates both the exact Polchinski Riccati telescoping conservation law (Theorem 2.3(d)) and
the three-regime Bauerschmidt–Bodineau multiscale LSI dichotomy proved in Section 5.

3

Finite-Lattice Cross-Scale Models, Finding F-ABS, and Exact
Window Scaling

Module 3 (FiniteLatticeCrossScaleModels.lean) separates the unconditional finite-lattice identities
that survive Version 1 from the conditional large-field and running-coupling mechanisms that govern lattice
gauge theory.

7


(b) Exact Polchinski Riccati Telescoping (H0 = 3, ck = (k + 2)−1)

(a) Three-Regime Multiscale LSI Dichotomy (R0 = 2)
K = 10: 256/1023

10−1

Precision / integrated Hessian drop

Certified LSI lower bound αcert(K)

100

1/20

10−2
1/2046

10−3
Subcritical (q = 1/2): αcert(K) ↓ 1/4
Sharp limit (1 − q)/R0 = 1/4
Critical (q = 1): αcert(K) = 1/(2K)
Supercritical (q = 2): Θ(2−K) collapse

10−4
10−5

2

4

6

8

10

Number of RG scales K

12

14

3.0
2.5
2.0

Renormalized Hessian Hk = Rc − (Hk − 1)
Cumulative drift ∑ cjHjHj + 1

1.5

Exact conservation Hk + ∑ cjHjHj + 1 = H0 = 3

1

j<k

j<k

1.0
0.5
0.0

16

k

0

1

2

3

4

Scale index k

5

6

7

8

Figure 1: (a) Exact three-regime Bauerschmidt–Bodineau multiscale LSI dichotomy for geometric scale
resistances Rk = 2q k : subcritical (q = 1/2, converging monotonically to the sharp limit 1/4 with K = 10
rational certificate 256/1023), critical (q = 1, exact 1/(2K) collapse, 1/20 at K = 10), and supercritical
(q = 2, exponential collapse, 1/2046 at K = 10). (b) Exact Polchinski
Gaussian-convolution Riccati flow
P
(H0 = 3, ck = (k + 2)−1 ) verifying the conservation law Hk + j<k cj Hj Hj+1 = H0 identically at every
scale.

3.1

Unconditional Wilson Energy–Distance and Per-Direction Derivative
Bounds

P
For gauge group G = SU (Nc ) with normalized Wilson plaquette functional SW (U ) = P (1 − N1c Re tr UP ),
Wilson action Sβ (U ) := βSW (U ) (β > 0), and bi-invariant metric
√ ⟨X, Y ⟩ = −2 tr(XY ) on su(Nc ), the
classical Lie-algebraic reduction (tr(U ∗ U ) = Nc and ∥X∥HS = 1/ 2 for unit X ∈ su(Nc )) feeds into the
following scalar and combinatorial identities mechanized unconditionally in Lean 4.36.0:
Proposition 3.1 (Wilson Algebraic Identities, Derivative Split, and Tail Cancellation). (a) (wilson_
energy_distance_identity, wilson_su2_angle_distance_identity) For any Nc > 0 and r ∈ R, 1 − r/Nc =
(2Nc − 2r)/(2Nc ) (representing ∥U − I∥2HS /(2Nc ) when r = Re tr U and tr(U ∗ U ) = Nc ). Whenever
c = 1 − 2s2 , 4 − 4c = 8s2 (representing ∥U − I∥2HS = 4 − 4 cos θ = 8 sin2 (θ/2) on SU (2)).
, combined_pointwise_derivative_bound) Under the classical bound
(b) (wilson_per_direction_derivative_bound
√
|v( N1c Re tr UP )| ≤ 1/ 2Nc summed over the 2(d − 1) plaquettes incident to a single link, the squared
per-direction Wilson action derivative |v(βSW )|2 is bounded by c2W = 2(d − 1)2 β 2 /Nc ; Lean 4 verifies
the exact specializations c2W = β 2 at (d = 2, Nc = 2) and c2W = 9β 2 at (d = 4, Nc = 2), together with
2
(a + b)2 ≤ 2a2 + 2b2 , giving Mk2 = 2cW (k)2 + 2Cres
(1 + βk )2q for v(βk SW + Sk,res ).
(c) (su2_single_plaquette_tail_cancellation, block_union_large_field_bound) For the single-plaquette SU (2)
2
measure dνβ (θ) = Z1 (β)−1 sin2 θ eβ cos θ dθ, any upper numerator bound Inum ≤ C1 eβ(1−ε /4) (C1 ≥ 0)
β
−3/2
and lower partition bound Z1 ≥ C2 βpow e (C2 , βpow > 0, e.g. βpow = β
) cancel eβ identically
2
−βε /4
to
. Across an m-plaquette block (m = 4 for a 2 × 2 block),
P yield Inum /Z1 ≤ (C1 /(C2 βpow ))e
i<m pi ≤ mp1 .

3.2

Formal Adjudication of Finding F-ABS and Corrected Closed-Form Double
Window

Decomposing the scale-k integrated derivative expectation into small-field and large-field events gives
−(d−1)k
2
E[|vV<k |2 ] ≤ ASF (k) + Mk2 pLF (k), where ASF (k) = CSF
LRG
decays geometrically with ratio
−(d−1)
r = LRG
∈ (0, 1). By small_large_field_absorption_iff, absorption into 2ASF (k) holds if and only
if Mk2 pLF (k) ≤ ASF (k).
Theorem 3.2 (Formal Adjudication of Finding F-ABS and Closed-Form Double Window). Over any
Archimedean ordered field R:
(a) (f_abs_obstruction_exact) Suppose the large-field contribution Mk2 pLF (k) remains bounded below by a
uniform positive floor η > 0 (as occurs whenever Balaban’s large-field exponent p0 (gk ) stays bounded
8


2
along the cascade). Then for any CSF
∈ R and r ∈ (0, 1), there exists an explicit finite critical scale
kfail ∈ N such that
2
∀k ≥ kfail ,
CSF
rk < η,

so absorption fails unconditionally at every scale k ≥ kfail without an additional strong-form exponent
hypothesis (H-ABS).
(b) (asymptotic_freedom_window_iff) Under discrete 1-loop asymptotic freedom βk = β0 − k∆β (∆β > 0),
perturbative coupling control βk ≥ βmin holds if and only if
k ≤ k∗ (β0 ) :=

β0 − βmin
.
∆β

(c) (absorption_window_saturated_closed_form) Under the strong-form saturated absorption condition cβk ε2∗ ≥
kΛdim + Γ0 with βk = β0 − k∆β and Λdim + c∆βε2∗ > 0, the exact necessary and sufficient scale window
is
cβ0 ε2∗ − Γ0
k ≤ kabs (β0 ) :=
.
Λdim + c∆βε2∗
Proof. (a) Since 0 < r < 1, x := r−1 − 1 > 0. By the Archimedean property there exists N ∈ N with
2
(CSF
/η)/x < N . For every k ≥ N , Bernoulli’s inequality (bernoulli_pow_ge) gives (r−1 )k = (1 + x)k ≥
2
2 k
1 + kx > CSF
/η. Multiplying both sides by η rk > 0 and using rk (r−1 )k = 1 yields CSF
r < η. (b)
−1
Rearranging βmin ≤ β0 − k∆β ⇐⇒ k∆β ≤ β0 − βmin and multiplying by ∆β > 0 gives the equivalence.
(c) Collecting the k-dependent terms in kΛdim + Γ0 ≤ c(β0 − k∆β)ε2∗ gives k(Λdim + c∆βε2∗ ) ≤ cβ0 ε2∗ − Γ0 ;
dividing by the strictly positive denominator Λdim + c∆βε2∗ proves the closed-form iff criterion.
Remark 3.3 (Exact Correction of Version 1 §1.5). Version 1 §1.5 left the running coupling βk inside the
numerator of kabs (β) = (cβk ε2∗ − Γ0 )/Λdim without solving for k. Substituting βk = β0 − k∆β moves ck∆βε2∗
to the left-hand side, producing the strictly larger denominator Λdim + c∆βε2∗ in Theorem 3.2(c). At the
concrete rational witness of rational_double_window_certificate (β0 = 400, ∆β = 1/50, βmin = 20, c = 1/4,
ε2∗ = 1/10, Λdim = 2, Γ0 = 4), we obtain
k∗ (β0 ) = 19000,

kabs (β0 ) =

cβ0 ε2∗ − Γ0
12000
≈ 2.99925 < 3 =
.
4001
Λdim

Thus k = 3 is erroneously admitted by the uncorrected formula but strictly violates the true absorption
3 1
inequality (10 = 3 · 2 + 4 > 14 (400 − 50
) 10 = 19997
2000 ), as verified in both Lean 4 and SymPy Suite 2. Figure 2
2
visualizes both Finding F-ABS (kfail = 3 for CSF
= 4, r = 1/8, η = 1/100) and the exact closed-form kabs (β0 )
curve.
101

(a) Finding F-ABS: Absorption Breakdown Without (H-ABS)
Maximum certified RG scale kabs(β0)

Scale-k derivative budget

100
kfail = 3: 1/128 < 1/100

10−1
10−2
10−3
10−4

−(d − 1)k = 4 ⋅ 8−k
Small-field target CSF2 LRG
Bounded-p0 large-field floor η = 1/100
F-ABS failure region (k ≥ kfail = 3)

10−5
10−6

0

1

2

3

4

Renormalization-group scale k

5

25

(b) Exact Closed-Form Saturated Absorption Window kabs(β0)

20
15
10

β0 = 400: 12000/4001 < 3

5
0
200

6

Uncorrected v1 implicit formula (Δβ = 0)
Corrected kabs(β0) (Δβ = 1/50)
Corrected kabs(β0) (strong running Δβ = 40)

(k = 3 excluded!)

400

600

800

1000

1200

1400

Bare inverse coupling β0

1600

1800

2000

2
Figure 2: (a) Formal adjudication of Finding F-ABS (f_abs_obstruction_exact): with CSF
= 4, r = 1/8, and
bounded-p0 floor η = 1/100, the small-field target drops below η at kfail = 3 (1/128 < 1/100), refuting
scale-uniform absorption without (H-ABS). (b) Corrected closed-form saturated absorption window kabs (β0 )
compared against Version 1’s uncorrected implicit formula; at β0 = 400, 12000/4001 < 3 excludes the
boundary integer scale k = 3.

9


3.3

Geometric-Drift Multiscale Assembly Certificate and Signed d = 2 AxialGauge Impossibility

In contrast to non-Abelian Wilson theory beyond the window, any multiscale model satisfying the Theorem 2.6
decomposition with geometrically decaying cross-scale drift δk = δ0 ρk (δ0 ≥ 0, 0 ≤ ρ < 1) and uniformly
bounded baseline resistance closes uniformly at every scale count K:
Theorem 3.4 (Geometric-Drift Assembly Certificate and Signed d = 2 Axial-Gauge Impossibility). Over
any ordered field R carrying an ExpLogFlowField R:
(a) (hierarchical_block_spin_drift_summable; hierarchical_block_spin_uniform_lsi) For δ0 ≥ 0 and 0 ≤ ρ < 1,
PK−1
the drift sum obeys k=0 δ0 ρk ≤ δ0 /(1 − ρ) uniformly in K. Consequently, any K-scale decomposition
satisfying Theorem 2.6’s
Pentropy chain rule, per-scale LSI, and geometric Polchinski drift bound with
Etot ≥ 0, wk ≥ 0, and k<K wk /αk ≤ B satisfies Enttot ≤ 2B exp(2δ0 /(1 − ρ))Etot uniformly in K;
whenever B > 0, this certifies the K-independent LSI constant
 2δ 
0
αunif ≥ B −1 exp −
> 0.
1−ρ
(b) (u1_axial_gauge_conditional_impossibility) Let θ1 , θ2 , θ3 , θ4 ∈ R be any four signed angles whose sum
satisfies either θ1 + θ2 + θ3 + θ4 ≥ πval or θ1 + θ2 + θ3 + θ4 ≤ −πval (which holds for every odd multiple
(2m + 1)π, m ∈ Z, arising from the U (1) coarse holonomy constraint ei(θ1 +θ2 +θ3 +θ4 ) = ŪB = −1).
Then at least one fine plaquette satisfies |θi | ≥ πval /4 (i.e. θi ≥ πval /4 or θi ≤ −πval /4). In classical
d = 2 axial-gauge U (1) lattice theory on a 2 × 2 block, this forces µβ (Z0 (B) | ŪB = −1) = 1 for
every threshold ε < π/4 (in angle metric, or 2 sin(π/8) in Hilbert–Schmidt distance), proving that no
2
ŪB -uniform exponential suppression Cβ 3/2 e−cβε can hold even in d = 2.
PK−1
PK−1
Proof. (a) By Theorem 2.2(e), k=0 δ0 ρk = δ0 k=0 ρk ≤ δ0 /(1 − ρ) for every K ∈ N, so Theorem 2.6(b)
P4
applies with ∆max = δ0 /(1 − ρ). (b) In the positive-sum branch i=1 θi ≥ πval , assuming θi < πval /4
P4
for all i ∈ {1, 2, 3, 4} yields i=1 θi < πval , a contradiction; symmetrically, in the negative-sum branch
P4
P4
i=1 θi ≤ −πval , assuming θi > −πval /4 for all i yields
i=1 θi > −πval , a contradiction. Hence at least
one i satisfies |θi | ≥ πval /4.

4

Sharp Three-Mode Obstructions Proving Necessity of All Audited Inputs

A central question left open by conditional multiscale papers is whether any of the three core inputs—
(A) cross-scale derivative summability, (B) large-field tail control, or (C) finite volume-window confinement—
is merely a technical artifact. Module 4 (SharpThreeModeObstructions.lean) addresses all three inputs
quantitatively, combining assembly-bound collapse theorems (for the Bauerschmidt–Bodineau resistance
and Holley–Stroock perturbation envelopes in Theorems 4.1(a)–(b) and 4.3(b)) with concrete measure-level
counterexamples on finite Markov chains (the massless N -site path graph in Theorem 4.1(c) and discrete
jump chains with rare events in Theorem 4.2, connecting to classical discrete LSI separation [7, 6]).
Theorem 4.1 (Failure Mode (A): Non-Summable Cross-Scale Drift and Massless Chain Collapse). (a)
(failure_mode_A_constant_drift_exp_collapse) Under constant per-scale weights wk ≡ w0 > 0, fiber
constants αk ≡ α0 > 0, and drift δk ≡ δ0 > 0, any effective LSI constant αeff > 0 bounded by the
(K + 1)-scale Bauerschmidt–Bodineau resistance sum collapses exponentially:
αeff (K + 1) ≤

α0
exp(−2Kδ0 ).
w0

1
(b) (failure_mode_A_harmonic_drift_algebraic_collapse) Under non-summable harmonic drift δk = 2(k+1)
, the
m
cumulative exponential amplification at scale 2 diverges at least linearly in m:
m
−1
 2X

m
exp 2
δk ≥ 2 + .
2

k=0

(c) (failure_mode_A_massless_chain_ramp_variance, failure_mode_A_massless_chain_quadratic_collapse, rational_
massless_chain_concrete_witness) On the massless N -site chain (N ≥ 2) with uniform site weight 1/N ,
10


the linear ramp f (i) = i has exact variance VarN (f ) = (N 2 − 1)/12 and exact Dirichlet energy
EN (f ) = (N − 1)/N . Hence any spectral gap or LSI constant collapses algebraically as
αLSI (N ) ≤ λ1 (N ) ≤

12
,
N (N + 1)

with pure-Q certificates λ1 (10) ≤ 6/55 and λ1 (100) ≤ 3/2525.
Proof. (a) Since every scale term in the (K + 1)-scale resistance sum is nonnegative, the total resistance
−1
is at least its final term (w0 /α0 ) exp(2Kδ0 ); inverting the inequality
αeff
≥P(w0 /α0 ) exp(2Kδ0 ) yields
P
1
αeff ≤ (α0 /w0 ) exp(−2Kδ0 ). (b) Substituting δk = 2(k+1) gives 2 k<2m δk = k<2m (k + 1)−1 ≥ 1 + m/2
P
byPTheorem 2.2(e), and 1 + uP≤ exp(u) yields exp(2 k<2m δk ) ≥ 2 + m/2. (c) By induction over R,
2 i<N i = N (N − 1) and 6 i<N i2 = (N − 1)N (2N − 1). Dividing by N gives µN = (N − 1)/2
2

2

−1)
and VarN (f ) = (N −1)(2N
= N12−1 . Since (i + 1 − i)2 = 1 on each of the N − 1 edges,
− (N −1)
6
4
EN (f ) = (N − 1)/N , and dividing by VarN (f ) = (N − 1)(N + 1)/12 > 0 cancels (N − 1) to give
λ1 (N ) ≤ 12/(N (N + 1)).

Theorem 4.2 (Failure Mode (B): Discrete Rare Large-Field Perturbations and Poincaré–LSI Separation).
Let E be an ExpLogFlowField R, and consider a discrete Markov jump chain admitting a rare large-field event
A of arbitrarily small probability mass δ ∈ (0, 1) (so 1A has finite discrete Dirichlet energy, in contrast to
continuum diffusions where E(1A ) = ∞; cf. [7, 6]).
(a) (failure_mode_B_rare_event_entropy_exact, failure_mode_B_rare_event_lsi_collapse) The indicator test function 1A has exact entropy Entµ (12A ) = −δ log δ = δ log(δ −1 ) > 0. If its Dirichlet energy satisfies
E(1A , 1A ) ≤ κδ, then every LSI constant α > 0 obeys
α ≤

2κ
−→ 0
log(δ −1 )

(δ ↓ 0).

(b) (failure_mode_B_tunneling_exp_collapse) If the large-field well is separated by an energetic barrier B > 0
2κ0
−B
with conductance κ = κ0 e−B , then α ≤ log(δ
.
−1 ) e
(c) (failure_mode_B_poincare_survives_lsi_vanishes) Setting δn = e−n (n ≥ 1) and unit boundary conductance
κ = 1, the Poincaré Rayleigh quotient stays uniformly bounded away from zero,
E(1A )
δn
1
=
=
> 1,
Var(1A )
δn (1 − δn )
1 − e−n
whereas any LSI constant collapses as αLSI ≤ 2/n → 0. Thus spectral-gap control alone cannot prevent
large-field LSI breakdown.
Proof. (a) Since exp(− log δ) = δ −1 for δ > 0, taking log gives log(δ −1 ) = − log δ. By Theorem 2.2(b),
log δ ≤ δ − 1 < 0 for δ ∈ (0, 1), so log(δ −1 ) > 0 and Entµ (12A ) = −δ log δ = δ log(δ −1 ) > 0. Substituting
into the LSI δ log(δ −1 ) ≤ (2/α)κδ and multiplying by αδ −1 (log(δ −1 ))−1 > 0 yields α ≤ 2κ/ log(δ −1 ).
(b) Immediate specialization of (a) at κ = κ0 e−B . (c) For δn = e−n (n ≥ 1), δn ≤ (1 + n)−1 < 1
and log(δn−1 ) = log(en ) = n, giving αLSI ≤ 2/n. Meanwhile, δn − δn (1 − δn ) = δn2 > 0, so dividing by
δn (1 − δn ) > 0 yields E(1A )/ Var(1A ) = (1 − δn )−1 > 1.
Theorem 4.3 (Failure Mode (C): Volume Window Exit and Master Necessity Synthesis). (a) (failure_
mode_C_window_exit_strong_coupling) For any scale k > (β0 − βmin )/∆β, the 1-loop running coupling exits
the perturbative window: βk = β0 − k∆β < βmin .
(b) (failure_mode_C_domain_wall_exp_collapse, failure_mode_C_extensive_holley_stroock_collapse) Beyond the
window, an L-block domain-wall interface with conductance C0 e−cβL and variance ≥ v0 > 0 forces
αLSI (L) ≤ (C0 /v0 )e−cβL ; similarly, N blocks with uncompensated local oscillation ω > 0 degrade the
global Holley–Stroock factor to α0 e−2N ω ≤ α0 /(1 + 2N ω).
(c) (three_mode_necessity_synthesis) Over any Archimedean ordered field and for every tolerance ε > 0, all
three failure modes drive the certified LSI upper bound strictly below ε at explicit finite parameters
N, n, M ∈ N.
Proof. (a) Direct contrapositive of Theorem 3.2(b). (b) Multiplying αv0 ≤ C0 e−cβL by v0−1 > 0 gives the
domain-wall collapse; applying exp(−x) ≤ (1 + x)−1 at x = 2N ω ≥ 0 gives the extensive Holley–Stroock
envelope. (c) By the Archimedean property, choosing K1 > 12/ε (with N = K1 + 2), K2 > 2/ε (with
n = K2 + 1), and M > (α0 /ε)/(2ω) makes all three upper bounds strictly smaller than ε simultaneously.
Figure 3 displays all three sharp counterexample modes side by side.
11


N = 10: 6/55

10−1

10−2
λ1(N) ≤ N(N12+ 1)

101

N = 100: 3/2525

Chain length N

102

1.75
1.50
1.25
1.00
0.75
0.50
0.25
0.00

2

4

6

8

10

12

Rarity exponent n = log(1/δn)

(c) Mode (C): Extensive Volume (ω = 1/4)
100

Normalized Holley–Stroock factor

Poincaré quotient (1 − e−n)−1 > 1
LSI upper bound 2/n → 0

2.00

100

10−3

(b) Mode (B): Rare Event δn = e−n

2.25

Functional constant / quotient

Upper bound on αLSI(N), λ1(N)

(a) Mode (A): Non-Summable / Massless

10−1
10−2
10−3
10−4
10−5

14

Exact factor α0e−2Nω
Certified envelope α0/(1 + 2Nω)

0

5

10

Block count N = L d

15

20

Figure 3: Three independent sharp counterexample families proving necessity of all three audited inputs:
(a) Mode (A) massless N -site chain O(N −2 ) ramp collapse with exact rational witnesses 6/55 (N = 10) and
3/2525 (N = 100); (b) Mode (B) rare large-field event (δn = e−n ) where the Poincaré Rayleigh quotient
stays strictly above 1 while the LSI constant collapses as 2/n → 0; (c) Mode (C) extensive Holley–Stroock
volume degradation α0 e−2N ω ≤ α0 /(1 + 2N ω).

5

Exact Windowed-to-Global Assembly Ledger and CriticalThreshold Dichotomy

Module 5 (WindowedGlobalAssemblyLedger.lean) unifies Pillars 1 and 2 into a complete algebraic assembly
ledger that combines per-scale LSI constants αk > 0, local Holley–Stroock / large-field truncation oscillations
Pk−1
ωk ≥ 0, and cumulative cross-scale Polchinski drifts ∆k = j=0 δj .
Definition 5.1 (Effective Scale Resistance and Certified Windowed LSI). For scale weights wk > 0, base
fiber LSI constants αk > 0, local Holley–Stroock oscillations ωk ∈ R, and cross-scale drifts δj ∈ R, define
the scale-k effective resistance and K-scale certified LSI constant by
k−1

X 
wk
Rk :=
exp 2ωk + 2
δj ,
αk
j=0

αcert (K) :=

K−1
X

!−1
Rk

.

k=0

Theorem 5.2 (Master Windowed Assembly Ledger and Necessary–Sufficient Uniformity). Let E be an
ExpLogFlowField R over an Archimedean ordered field R.
(a) (holley_stroock_perturbed_scale_resistance, windowed_assembly_master_theorem) Suppose K ≥ 1, the entropy
PK−1
chain rule Enttot = k=0 Entk holds, and each scale k < K obeys the Holley–Stroock perturbed LSI
2
Entk ≤ αk e−2ω
Ek and Polchinski drift bound Ek ≤ wk e2∆k Etot with wk , αk > 0. Then αcert (K) > 0
k
and Enttot ≤ αcert2(K) Etot .
(b) (windowed_assembly_nec_suff_uniformity) For any positive resistance sequence (Rk ) and target α∗ > 0,

∀K ≥ 1, α∗ ≤ αcert (K) ⇐⇒

∀K ≥ 1,

K−1
X


Rk ≤ α∗−1 .

k=0

(c) (geometric_resistance_exact_closed_form, geometric_subcritical_uniform_lower_bound, geometric_subcritical_
limit_sharpness, geometric_critical_and_supercritical_collapse, geometric_uniformity_iff_subcritical) For
geometric scale resistances Rk = R0 q k (R0 > 0, q > 0), a window-independent LSI constant exists if
and only if q < 1:
• Subcritical (0 < q < 1): αcert (K) > (1 − q)/R0 > 0 for every finite K ≥ 1, and for every ε > 0
there exists K ≥ 1 with αcert (K) < (1 − q)/R0 + ε (the uniform limit is sharp and unimprovable);
P
• Critical (q = 1):
k<K Rk = KR0 , forcing exact 1/(R0 K) collapse;
P
K
• Supercritical (q > 1):
k<K Rk ≥ KR0 (and grows as R0 (q − 1)/(q − 1)), forcing exponential
collapse.

12


(d) (windowed_sweeping_out_rothaus_master) Suppose a centered test function satisfies a variance-controlled
P
(∞)
(∞)
(∞)
essential-supremum sweeping-out bound Fk ≤ 2Ek + 2 Var(f )Dk (with D∗ := k<K Dk ≥ 0,
(1)
strictly stronger than the L1 bound D∗ of Theorem
together with shifted-expectation Poincaré
P 2.7(a))
sh
factorization Gk ≤ 2Ek + 2Dksh Etot (D∗sh :=
D
≥
0) and Rothaus centering Ent(f 2 ) ≤
k
k<K
2
˜
Ent(f ) + 2 Var(f ). Then combining Theorems 2.7(a)–(c) yields the explicit closed-form tight LSI
(∞)
1
constant αtight = CLS λ12λ
/α̂0 , and λ1 = α̂0 /(2(1 + D∗sh )).
+Cdef +2 > 0 with CLS = 4/α̂0 , Cdef = 4D∗
Remark 5.3 (Why L1 Sweeping-Out Alone Does Not Feed Rothaus Closure). For a general centered
observable f˜ = f − E[f ], ∥f˜∥2∞ ≥ Var(f ) and the ratio ∥f˜∥2∞ / Var(f ) is unbounded (for instance, on the
rare-event indicator of Theorem 4.2(c), ∥f˜∥2∞ / Var(f ) ≥ en ). Consequently, an L1 sweeping-out defect
(1)
(1)
2
M∞
D∗ (Theorem 2.7(a)) cannot be replaced by Var(f )D∗ merely by centering. Theorem 5.2(d) therefore
(∞)
(1)
keeps D∗ (variance-controlled essential-supremum cross-scale input) strictly separated from D∗ and D∗sh ;
1
closing a tight LSI from L -only bounds requires an external truncation or hypercontractive bootstrap.
Proof. (a) By exp(2ωk + 2∆k ) = exp(2ωk ) exp(2∆k ) and exp(−2ωk )−1 = exp(2ωk ), the Holley–Stroock
2∆k
perturbed resistance equals Rk = (wk /(αk e−2ωk ))e
> 0. Applying Theorem 2.6(a) with effective
P
−2ωk
per-scalePconstant αk e
> 0 yields Enttot ≤ 2( k<K Rk )Etot = (2/αcert (K))Etot . (b) Because both
α∗ and k<K Rk are strictly positive for K ≥ 1, inversion is an order-reversing involution on (0, ∞),
P
yielding the exact iff equivalence. (c) For 0 < q < 1, (1 − q) k<K R0 q k = R0 (1 − q K ) < R0 , so
P
k
k<K R0 q < R0 /(1 − q) and inverting gives αcert (K) > (1 − q)/R0 strictly for every K ≥ 1. For sharpness,
given ε > 0, apply Theorem 3.2(a) to pick K ≥ 1 with q K < ε/((1 − q)/R0 + ε);
P algebraic rearrangement
yields αcert (K) < (1 − q)/R0 + ε. Conversely, if q ≥ 1, then q k ≥ 1 for all k, so k<K R0 q k ≥ KR0 , which
exceeds any candidate bound B by the Archimedean property. (d) Applying Theorem 2.7(a)–(c) with
(∞)
CLS = 4/α̂0 > 0, Cdef = 4D∗ /α̂0 ≥ 0, and λ1 = α̂0 /(2(1 + D∗sh )) > 0 closes the proof.
Theorem 5.4 (Spectral-Gap Factor Correction, Optimal Budget Allocation, and Drift Stability). (a)
(lsi_implies_spectral_gap_exact_factor) Over any Archimedean ordered field, if there exists a neighborhood radius ε0 > 0 such that the second-order expansion of an LSI Ent((1 + εg)2 ) ≤ α2∗ E(1 + εg) obeys
2ε2 Var(g) − Cε3 ≤ α2∗ ε2 E(g, g) for all 0 < ε < ε0 , then Var(g) ≤ α∗−1 E(g, g), i.e. λ1 ≥ α∗ (confirming
Version 1 Appendix A’s factor-of-2 correction over α∗ /2 without calculus).
(b) (optimal_budget_allocation_cauchy_schwarz) P
Given positive scale cost amplitudes bk > 0 (k < K, K ≥ 1)
and any probability weights wk > 0 with k<K wk = 1,
K−1
X

K−1

 X 2
b2k
bk ,
≥
wk
k=0
k=0
P
with exact attainment at the optimal allocation wk∗ = bk / j<K bj .
(c) (drift_perturbation_sensitivity_bound) Perturbing cross-scale drifts δj 7→ δj + ηj (ηj ≥ 0) inflates total
PK−1 
scale resistance by at most exp 2 j=0 ηj .
(d) (rational_three_regime_separation_witness, rational_double_window_certificate) Pure-Q certificates verify:
at K = 10, R0 = 2, αcert (10) equals 256/1023 > 1/4 (q = 1/2), 1/20 (q = 1), and 1/2046 (q = 2); and
at the rational lattice witness of Remark 3.3, k∗ = 19000 while kabs = 12000/4001 < 3.
Proof. (a) Suppose for contradiction that ∆ := Var(g) − α∗−1 E(g, g) > 0. Since C ≤ C 2 + 1 and ε0 > 0, the
−1
Archimedean property supplies N ∈ N with (C 2 + 1)/(2∆) + ε−1
satisfies
0 < N + 1. Setting ε = (N + 1)
2
2
3
2
0 < ε < ε0 and Cε < 2∆, and multiplying by ε > 0 gives 2ε Var(g) P
− Cε > (2/α∗ )ε E(g, g), contradicting
the local hypothesis.
from Theorem 2.2(c) P
with
k<K wk = 1; direct substitution of
P (b) Immediate P
2
wk∗ = bk /B
(B
=
b
>
0)
gives
b
/(b
/B)
=
B
b
= B 2 . (c) For every k < K, since
k
k
j
j<K
k<K
P
P
Pk<K k
P
ηj ≥ 0, j<k ηj ≤ j<K ηj , so exp(2 j<k ηj ) ≤ exp(2 j<K ηj ) by monotonicity; multiplying by the
nonnegative baseline resistance Rk and summing over k < K yields the sensitivity bound. (d) Verified by
exact rational field arithmetic over Rat in Lean 4.36.0 and SymPy.

6

Machine-Checked Verification Ledger and Reproducibility

All Lean 4.36.0 proofs, AST-audited zero-float Python/SymPy scripts, pytest tests, figure generation
scripts, and exact JSON certificates are archived under the MIT license in the public repository https:
//github.com/lluiseriksson/cross-scale-derivative-lsi-v2 (tag v1.0.2). Table 2 summarizes the
module-by-module verification inventory, and Table 3 lists the headline exact rational and symbolic certificates
verified identically in Lean 4.36.0 and SymPy.
13


Table 2: Standalone zero-Mathlib Lean 4.36.0 verification ledger (-DwarningAsError=true, 0 sorry,
0 admit, 0 native_decide). Every theorem audited by AuditAxioms.lean uses strictly [propext,
Classical.choice, Quot.sound].
Module

Headlines

Count

CrossScaleFieldCore

#1–#12

12

PolchinskiBakryEmeryFlow

#13–#26

14

FiniteLatticeCrossScaleModels

#27–#39

13

SharpThreeModeObstructions

#40–#52

13

WindowedGlobalAssemblyLedger

#53–#66

14

Total (AuditAxioms.lean)

#1–#66

66

Principal Formalized Results
ExpLogFlowField,
Engel/Cauchy–Schwarz,
multiplicative/exponential discrete Grönwall, geometric sum, dyadic
harmonic divergence.
Riccati semigroup & telescoping, 2 × 2 Schur complement, nonconvex BE margin, sharp Bauerschmidt–Bodineau assembly,
sweeping-out, shifted factorization, Rothaus closure.
Wilson energy–distance & c2W , Finding F-ABS refutation, closedform k∗ and kabs , hierarchical uniform LSI, U (1) d = 2 impossibility, SU (2) tail cancellation.
Constant/harmonic drift collapse, massless chain 12/(N (N + 1)),
rare-event 2κ/ log(1/δ) vs. Poincaré > 1, window exit, extensive
Holley–Stroock, master necessity synthesis, Q witness.
Master Holley–Stroock + Polchinski ledger, iff uniformity,
critical-threshold dichotomy (q < 1 vs. q = 1 vs. q > 1) +
sharpness, sweeping-out+Rothaus master, λ1 ≥ α∗ , optimal
budget, stability, Q certificates.
100% standard kernel axioms; 0 warnings; 0 external
packages.

Table 3: Exact rational and symbolic certificates cross-verified 1:1 between Lean 4.36.0 and the AST-audited
zero-float Python/SymPy suite (data/verification_summary.json, 5/5 suites, 7/7 pytest -W error, 0
float violations).
Quantity / Identity
Polchinski Riccati 8-step drop H0 −
H8
2 =
Finding F-ABS first failure (CSF
4, r = 1/8, η = 1/100)
Double window (β0 = 400, ∆β =
1/50, βmin = 20)
Massless chain ramp bound (N =
10, 100)
Rare-event LSI vs. Poincaré (δn =
e−n )
Three-regime separation (K =
10, R0 = 2)
Optimal budget b = (1, 12 , 31 , 14 )
Entropy second-order Taylor ratio

Exact Value
H0 − H8 =

Lean 4 / SymPy Cross-Check

P7

c H H
k=0 k k k+1

polchinski_telescoping_hessian_sum / Suite 1

kfail = 3 (1/128 < 1/100)

f_abs_obstruction_exact / Suite 2

k∗
=
19000, kabs
=
12000/4001 < 3
6/55 (N = 10), 3/2525 (N =
100)
αLSI ≤ 2/n, E/ Var = (1 −
e−n )−1 > 1
256/1023 > 1/4 (q = 21 ), 1/20
(qP
= 1), 1/2046 (q = 2)
( bk )2 = 625/144 < 205/36
(uniform)
Ent((1 + εg)2 ) = 2ε2 Var(g) +
O(ε3 )

rational_double_window_certificate / Suite 2

14

rational_massless_chain_concrete_witness
/
Suite 3
failure_mode_B_poincare_survives_lsi_vanishes /
Suite 3
rational_three_regime_separation_witness
/
Suite 4
optimal_budget_allocation_cauchy_schwarz
/
Suite 4
lsi_implies_spectral_gap_exact_factor / Suite 4


Reproducibility Commands. To reproduce every proof, exact certificate, and vector figure from a clean
checkout of cross-scale-derivative-lsi-v2 (tag v1.0.2):
lake build
lake env lean lean/AuditAxioms.lean
python3 src/verify_zero_float.py
pytest -v -W error tests/
python3 scripts/generate_figures.py

7

Conclusion and Open Frontier

Version 2 of ARR-2026-62METTRRHF9Q081B replaces the over-claimed four-dimensional continuum assertions of Version 1 with a complete, machine-checked finite-lattice theory of cross-scale derivative bounds,
Polchinski Bakry–Émery flow, and conditional multiscale log-Sobolev assembly. Our sharp three-mode
counterexamples (Section 4) and necessary-and-sufficient critical-threshold dichotomy (Section 5) delineate
the exact mathematical boundary between volume-uniform multiscale LSI and volume-dependent collapse:
achieving an unconditional, volume-uniform LSI for non-Abelian Wilson lattice gauge theory in d = 4
requires overcoming both the asymptotic-freedom window exit (k > k∗ (β0 )) and the F-ABS large-field
absorption obstruction (Theorem 3.2(a)) without losing uniform fiber LSI control. Formalizing these exact
algebraic and analytic mechanisms in zero-Mathlib Lean 4.36.0 and zero-float SymPy provides an auditable
foundation for future multiscale renormalization-group investigations.

References
[1] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion
Operators, volume 348 of Grundlehren der mathematischen Wissenschaften. Springer, 2014.
[2] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge theories. I.
Communications in Mathematical Physics, 95(1):17–40, 1984.
[3] Tadeusz Balaban. Large field renormalization. II. localization, exponentiation, and bounds for the R
operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[4] Roland Bauerschmidt and Thierry Bodineau. A very simple proof of the LSI for high temperature spin
systems. Journal of Functional Analysis, 276(8):2582–2588, 2019.
[5] Roland Bauerschmidt and Thierry Bodineau. Log-sobolev inequality for the continuum sine-gordon
model. Communications on Pure and Applied Mathematics, 74(10):2064–2113, 2021.
[6] Sergey G. Bobkov and Prasad Tetali. Modified logarithmic Sobolev inequalities in discrete settings.
Journal of Theoretical Probability, 19(2):289–336, 2006.
[7] Persi Diaconis and Laurent Saloff-Coste. Logarithmic Sobolev inequalities for finite Markov chains.
Annals of Applied Probability, 6(3):695–750, 1996.
Efron–stein influence bounds and approximate tensorization obstructions.
[8] Lluis Eriksson.
AIRR.SCIENCE Record ARR-2026-6TNWJANDFS91097E, 2026.
[9] Lluis Eriksson. Entropy tensorization, herbst sub-gaussian concentration, and sharp compact-rotor
and double-well obstructions to uniform log-sobolev inequalities. AIRR.SCIENCE Record ARR-20263TG8KQ8WTF9M4SP7 (v2), 2026.
[10] Lluis Eriksson. Multiscale martingale variance telescoping and three-regime poincaré propagation on
finite lattices. AIRR.SCIENCE Record ARR-2026-6RKVSY9K529RTVRV, 2026.
[11] Lluis Eriksson. Ricci curvature of the orbit space of lattice gauge theory and single-scale log-sobolev
inequalities. AIRR.SCIENCE Record ARR-2026-7709A2RGAP84Y9YZ, 2026.
[12] Felix Otto and Maria G. Reznikoff. A new criterion for the logarithmic sobolev inequality and two
applications. Journal of Functional Analysis, 243(1):121–157, 2007.
[13] Joseph Polchinski. Renormalization and effective lagrangians. Nuclear Physics B, 231(2):269–295, 1984.

15


[14] Oscar S. Rothaus. Analytic inequalities, isoperimetric inequalities and logarithmic sobolev inequalities.
Journal of Functional Analysis, 64(2):296–313, 1985.
[15] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
[16] Bogusław Zegarliński. Dobrushin uniqueness theorem and logarithmic Sobolev inequalities. Journal of
Functional Analysis, 105(1):77–111, 1992.

16


A

Complete 66-Theorem Lean 4.36.0 Axiom-Audit Inventory

For complete traceability between manuscript statements and machine-checked proofs, Table 4 enumerates
all 66 audited headline theorems in lean/AuditAxioms.lean (namespace CrossScaleDerivativeLsiV2).
Every declaration compiles under Lean 4.36.0 with -DwarningAsError=true, zero external packages,
zero sorry, zero admit, zero native_decide, and axioms strictly within [propext, Classical.choice,
Quot.sound].
Table 4: Complete 66-theorem inventory audited by lean/AuditAxioms.lean.
#

Module

Lean 4.36.0 Theorem Identifier (CrossScaleDerivativeLsiV2.*)

1
2
3
4
5
6
7
8
9
10
11
12

CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore
CrossScaleFieldCore

exp_pos
exp_neg_eq_inv
exp_monotone
exp_neg_le_inv_one_add
exp_quadratic_lower_bound
log_le_sub_one
weighted_cauchy_schwarz_engel
discrete_gronwall_exponential
discrete_gronwall_multiplicative
geometric_sum_exact_identity
geometric_sum_uniform_bound
harmonic_dyadic_lower_bound

13
14
15
16
17
18
19
20
21
22
23
24
25
26

PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow
PolchinskiBakryEmeryFlow

gaussian_convolution_riccati_step
polchinski_riccati_semigroup
polchinski_cross_scale_hessian_diff
polchinski_telescoping_hessian_sum
two_block_schur_cross_derivative
schur_cross_scale_stability_iff
semigroup_commutation_chain
polchinski_bakry_emery_local_constant
bauerschmidt_bodineau_multiscale_lsi_assembly
bauerschmidt_bodineau_uniform_drift_corollary
bauerschmidt_bodineau_sharpness_attainment
sweeping_out_defective_lsi
shifted_ess_sup_poincare_factorization
rothaus_tight_lsi_closure

27
28
29
30
31
32
33
34
35
36
37
38
39

FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels
FiniteLatticeCrossScaleModels

wilson_energy_distance_identity
wilson_su2_angle_distance_identity
wilson_per_direction_derivative_bound
combined_pointwise_derivative_bound
small_large_field_absorption_iff
f_abs_obstruction_exact
asymptotic_freedom_window_iff
absorption_window_saturated_closed_form
hierarchical_block_spin_drift_summable
hierarchical_block_spin_uniform_lsi
u1_axial_gauge_conditional_impossibility
su2_single_plaquette_tail_cancellation
block_union_large_field_bound

40
41
42
43
44
45
46
47
48
49
50
51
52

SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions
SharpThreeModeObstructions

failure_mode_A_constant_drift_exp_collapse
failure_mode_A_harmonic_drift_algebraic_collapse
failure_mode_A_massless_chain_ramp_variance
failure_mode_A_massless_chain_quadratic_collapse
failure_mode_B_rare_event_entropy_exact
failure_mode_B_rare_event_lsi_collapse
failure_mode_B_tunneling_exp_collapse
failure_mode_B_poincare_survives_lsi_vanishes
failure_mode_C_window_exit_strong_coupling
failure_mode_C_domain_wall_exp_collapse
failure_mode_C_extensive_holley_stroock_collapse
three_mode_necessity_synthesis
rational_massless_chain_concrete_witness

53
54
55
56
57
58
59
60
61
62
63
64
65
66

WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger
WindowedGlobalAssemblyLedger

holley_stroock_perturbed_scale_resistance
windowed_assembly_master_theorem
windowed_assembly_nec_suff_uniformity
geometric_resistance_exact_closed_form
geometric_subcritical_uniform_lower_bound
geometric_subcritical_limit_sharpness
geometric_critical_and_supercritical_collapse
geometric_uniformity_iff_subcritical
windowed_sweeping_out_rothaus_master
lsi_implies_spectral_gap_exact_factor
optimal_budget_allocation_cauchy_schwarz
drift_perturbation_sensitivity_bound
rational_three_regime_separation_witness
rational_double_window_certificate

17
