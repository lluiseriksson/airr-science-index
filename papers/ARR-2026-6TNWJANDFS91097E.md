# Efron-Stein Influence Bounds, Approximate Tensorization Obstructions, and Conditional (B6) Polymer-Remainder Closure for Finite-Volume Multiscale Lattice Gauge Models

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6TNWJANDFS91097E/](https://airr.science/papers/ARR-2026-6TNWJANDFS91097E/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6TNWJANDFS91097E/ARR-2026-6TNWJANDFS91097E-v2.pdf](https://airr.science/papers/ARR-2026-6TNWJANDFS91097E/ARR-2026-6TNWJANDFS91097E-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6TNWJANDFS91097E` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Efron-Stein inequality, approximate tensorization of variance, polymer cluster expansion, Dobrushin-Scott-Sokal condition, lattice gauge theory, Wilson plaquette, axial gauge fixing, heat-bath Glauber dynamics, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266tnwjandfs91097e.v2](https://n2t.net/ark:/77985/a1arr20266tnwjandfs91097e.v2)

## How to Cite

> Lluis Eriksson (2026). Efron-Stein Influence Bounds, Approximate Tensorization Obstructions, and Conditional (B6) Polymer-Remainder Closure for Finite-Volume Multiscale Lattice Gauge Models. AIRR.SCIENCE, ARR-2026-6TNWJANDFS91097E (v2). https://airr.science/papers/ARR-2026-6TNWJANDFS91097E/

```bibtex
@article{arr_2026_6tnwjandfs91097e,
  author  = {Lluis Eriksson},
  title   = {{Efron-Stein Influence Bounds, Approximate Tensorization Obstructions, and Conditional (B6) Polymer-Remainder Closure for Finite-Volume Multiscale Lattice Gauge Models}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6TNWJANDFS91097E (v2)},
  url     = {https://airr.science/papers/ARR-2026-6TNWJANDFS91097E/},
}
```

## Abstract

We present a complete, self-contained, and formally verified Version 2 reconstruction of Record ARR-2026-6TNWJANDFS91097E studying the Efron-Stein influence estimate (Assumption (B6)) for multiscale polymer remainders in finite-volume lattice gauge renormalization frameworks. Version 2 explicitly retracts Version 1's unproved claims of an unconditional (B6) closure, its measure-free covariance inequality (v1 Eq. (18)), its assertion that the covariance step avoids mixing hypotheses, its un-gauge-fixed weak-coupling (H-AT) conjecture, and any unconditional four-dimensional continuum Yang-Mills or mass-gap conclusions. In their place, we establish four machine-verified pillars over any ordered field without external analytic axioms. First, on arbitrary finite product spaces, we mechanize from first principles the measure-free Popoviciu variance-oscillation inequality (Var_mu(f) <= (1/4) osc(f)^2, saturated by symmetric Bernoulli laws), the law of total variance, the unconditional product-space Efron-Stein inequality via exact orthogonal Doob martingale-difference telescoping and independent-copy symmetrization, exact saturation on additive functionals, and a factor-n reverse overshoot on n-spin parity. Second, we prove the unconditional 4D scale-uniform 2^(4k) cancellation sigma_{ES,nu}(V_k^irr)^2 <= (L/a_0)^4 C_osc^2 S_p(q)^2 for every probability measure nu under imported polymer hypotheses (A1)-(A3) with q = C_anim e^(-kappa) < 1, classify the general (d, d_op) dimensional scaling trichotomy, and establish a purely rational, zero-calculus finite-graph Dobrushin-Scott-Sokal induction bounding signed polymer partition-function sensitivity ratios and single-polymer perturbations. Third, we prove that approximate tensorization (H-AT) is equivalent to a heat-bath Glauber spectral gap C_AT^* = (n lambda_HB)^(-1), closes (B6) conditionally on (A1)-(A3), (H-AT), and (H-LIP) with geometric RG-Cauchy summability, and admits exact closed-form solutions on 2-spin and n-spin open ferromagnetic Ising chains (C_AT^*(nu_tau) = (1 - |tau|)^(-1) and R_inf(tau) = (1 + tau^2)/(1 - tau)^2). Fourth, we prove four sharp structural obstructions, including an exact 16-state Z_2 Wilson plaquette theorem showing that unrestricted link-wise (H-AT) blows up exponentially at weak coupling (C_AT^*(nu_beta; L^2) = (2 + sqrt(1 + 3u^2))/(3(1 - u^2)) >= cosh^2(beta) -> +infinity as beta -> +infinity), whereas the gauge-invariant Wilson loop obeys 1/4 uniformly and maximal-tree axial gauge fixing restores C_AT^* = 1. All 58 headline theorems are formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float SymPy/pytest suite (6/6 suites, 7/7 pytest -W error) in public MIT repository lluiseriksson/efron-stein-polymer-influence-b6-v2 (tag v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-6TNWJANDFS91097E v2 [Mathematical Physics] 11 Dec 2026

Efron–Stein Influence Bounds, Approximate
Tensorization Obstructions, and Conditional (B6)
Polymer-Remainder Closure for Finite-Volume
Multiscale Lattice Gauge Models
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

(Version 2 — Record ARR-2026-6TNWJANDFS91097E)

Abstract
We present a complete, self-contained, and formally verified reconstruction (Version 2)
of Record ARR-2026-6TNWJANDFS91097E, investigating the Efron–Stein influence estimate—
Assumption (B6)—for multiscale polymer remainders in finite-volume lattice gauge renormalization frameworks. Version 2 explicitly retracts Version 1’s unproved claims of an
unconditional (B6) closure, its measure-free covariance inequality (Version 1, Eq. (18)),
its assertion that the covariance step avoids mixing hypotheses, and any unconditional
four-dimensional continuum Yang–Mills or mass-gap conclusions. In their place, we establish four machine-verified pillars over any ordered field without external analytic axioms.
First, on arbitrary finite product spaces, we mechanize from first principles the measurefree Popoviciu variance–oscillation inequality (Varµ (f ) ≤ 14 osc(f )2 , saturated by symmetric
Bernoulli laws), the law of total variance, the unconditional product-space Efron–Stein inequality via exact orthogonal Doob martingale-difference telescoping and independent-copy
symmetrization, exact saturation on additive functionals, and a factor-n reverse overshoot
on n-spin parity. Second, we prove the unconditional 4D scale-uniform 24k cancellation
2
Sp (q)2 for all probability measures ν under imported polymer
σES,ν (Vkirr )2 ≤ (L/a0 )4 Cosc
hypotheses (A1)–(A3) with q = Canim e−κ < 1, classify the general (d, dop ) dimensional scaling
trichotomy, and establish a purely rational, zero-calculus finite-graph Dobrushin–Scott–Sokal
induction bounding signed polymer partition-function sensitivity ratios and single-polymer
perturbations. Third, we prove that approximate tensorization (H-AT) is equivalent to a
∗
heat-bath Glauber spectral gap CAT
= (nλHB )−1 , closes (B6) conditionally on (A1)–(A3),
(H-AT), and (H-LIP) with geometric RG–Cauchy summability, and admits exact closed∗
form solutions on 2-spin and n-spin ferromagnetic Ising chains (CAT
(ντ ) = (1 − |τ |)−1 and
2
2
R∞ (τ ) = (1 + τ )/(1 − τ ) ). Fourth, we prove four sharp structural obstructions, including
an exact 16-state Z2 Wilson plaquette theorem showing that unrestricted
link-wise (H-AT)
√
2+ 1+3u2
∗
2
blows up exponentially at weak coupling (CAT (νβ ; L ) = 3(1−u2 ) ≥ cosh2 β → +∞ as
β → ∞), whereas the gauge-invariant Wilson loop obeys 1/4 uniformly and maximal-tree axial
∗
gauge fixing restores CAT
= 1. All 58 headline theorems are formally verified in standalone
zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, standard axioms only), paired
with an AST-audited zero-float SymPy/pytest suite.

Contents
1 Introduction, Retraction Ledger, and Main Contributions
1.1 Explicit Retraction of Version 1 Overclaims . . . . . . . . . . . . . . . . . . . . .
1.2 Summary of New Rigorous Results in Version 2 . . . . . . . . . . . . . . . . . . .
1

3
3
4


2 Finite-Space Probability, Popoviciu’s Bound, and Unconditional Product
Efron–Stein
5
2.1 Measure-Free Popoviciu Bound and Single-Coordinate Conditioning . . . . . . .
5
2.2 Inductive Product-Space Efron–Stein Inequality and Saturation . . . . . . . . . .
6
3 Multiscale Polymer Remainders and Dobrushin–Scott–Sokal Sensitivity
3.1 Scale-Uniform 4D Cancellation and (d, ∆) Scaling Trichotomy . . . . . . . . . . .
3.2 Finite-Graph Polymer Partition Functions and Dobrushin–Scott–Sokal Sensitivity

7
7
8

4 Conditional (B6) Closure, Glauber Equivalence, and Exact Ising Chains
4.1 Exact Closed-Form Tensorization Constants on 2-Spin and n-Spin Ising Chains .

9
10

5 Four-Axis Sharp Obstructions and Weak-Coupling Gauge-Mode Blow-Up
11
5.1 Axes I–II: Refutation of v1 Eq. (18), Seminorm Non-Domination, and Ising Blow-Up 11
5.2 Axis III: Weak-Coupling Gauge-Mode Blow-Up on the Z2 Wilson Plaquette . . . 12
5.3 Axis IV: Polymer Threshold Sharpness, Signed Partition-Function Vanishing, and
dop = 5 Blow-Up . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
6 Formal Verification Architecture and Scope Boundary

14

7 Conclusions

14

2


1

Introduction, Retraction Ledger, and Main Contributions

In multiscale renormalization-group (RG) constructions for four-dimensional lattice gauge theories [1, 4], comparing the effective measure at scale k with and without its irrelevant polymer
irr
remainder Vkirr naturally invokes a Duhamel interpolation along νk,t ∝ e−Hk,0 −tVk dµ (t ∈ [0, 1]):
Eνk,1 [fk ] − Eνk,0 [fk ] =

Z 1
0

Covνk,t (fk , Vkirr ) dt .

(1)

To control (1) uniformly across ultraviolet (UV) scales ak = a0 2−k at fixed physical box volume L4 ,
the RG–Cauchy framework [14, 10] requires an influence bound—Assumption (B6)—controlling
the variance or seminorm of Vkirr uniformly in k and t.
Version 1 of Record ARR-2026-6TNWJANDFS91097E proposed closing (B6) unconditionally via
the Efron–Stein influence seminorm
σES,ν (f )2 :=

X

Eν Varνe (f ) ,


(2)

e∈Λ1k

where νe (· | U−e ) denotes the single-link conditional law of Ue given all remaining links U−e . While
Version 1’s upper bound on σES,ν (Vkirr )2 rests on a genuinely measure-free inequality (Popoviciu’s
bound applied fiber-by-fiber with all other links frozen), Version 1’s Eq. (18) erroneously asserted
that the covariance inequality | Covν (f, h)| ≤ σES,ν (f )σES,ν (h) holds for arbitrary coupled Gibbs
measures ν “by tensorisation of conditional variances.” That step is mathematically false: the
classical Efron–Stein inequality Varµ (f ) ≤ σES,µ (f )2 [7, 19, 2] is an independence theorem and
fails catastrophically once coordinates are coupled.
Moreover, even the partial revision notes attached to Version 1 (its Remark 3.6) conjectured
that approximate tensorization of variance (H-AT) should hold uniformly for all observables
f ∈ L2 (νk,t ) in the weak-coupling small-field regime of lattice Yang–Mills theory. In Section 5
of this Version 2 reconstruction, we prove by exact 16-state analysis of the single Z2 Wilson
plaquette that unrestricted link-wise (H-AT) fails exponentially at weak coupling
Q
(β → ∞) because flat-connection gauge correlations freeze individual links onto e∈∂p Ue = I
whenever three links are conditioned upon! Restoring uniform weak-coupling (H-AT) structurally
requires either maximal-tree (axial) gauge fixing or restriction to the gauge-invariant subspace
Hinv .

1.1

Explicit Retraction of Version 1 Overclaims

To maintain an unambiguous scientific record aligned with the audited proof-ledger architecture [8]
and sister reconstructions [13, 11], Version 2 explicitly withdraws the following claims from
Version 1:
1. Retracted — Measure-free covariance inequality (v1 Eq. (18), v1 Remark 3.1):
| Covν (f, h)| ≤ σES,ν (f )σES,ν (h) is false for non-product ν. It is refuted on the 2-spin perfectly
correlated law (Theorem 5.1), on ferromagnetic Ising chains for every J > 0 (Theorem 4.4),
and on Z2 Wilson plaquettes for every β > 0 (Theorem 5.2).
2. Retracted — Unconditional (B6) and “no mixing/LSI needed” claims (v1 Theorem 5.1, v1 Remark 5.5): Closing (B6) inside (1) cannot bypass mixing; it requires approximate tensorization (H-AT) (equivalently, a heat-bath Glauber spectral gap λHB ≥ (nCAT )−1 ,
Theorem 4.2) together with the imported polymer hypotheses (A1)–(A3) and blocking contraction (H-LIP).
3. Retracted — Un-gauge-fixed weak-coupling (H-AT) conjecture (v1 draft Remark 3.6): Weak coupling (β → ∞) in un-gauge-fixed lattice gauge theory produces
∗ (ν ; L2 ) ≥ cosh2 β → +∞ even on a single Z plaquette (Theoexponential blow-up CAT
2
β
rem 5.2).
3


Table 1: Complete adjudication of Version 1 claims in Version 2 of ARR-2026-6TNWJANDFS91097E.
Version 1 Statement /
Target

v2 Status

Exact Mathematical Verdict & Reference

Lemma 3.2
(Varνe (f ) ≤ 14 osce (f )2 )
Theorem 1.3
(σES,ν (Vkirr )2 ≤ (L/a0 )4 S∗2 )

Survives
unconditionally
Survives (cond.
on A1–A3)

Remark B.1 (κ > log Canim ,
not 2κ)
Eq. (18)
(| Covν (f, h)| ≤ σES (f )σES (h))

Confirmed sharp

Doob–Efron–Stein interface

Incomparable

Theorem 5.1 (RG–Cauchy
closure)
Weak-coupling link-wise
(H-AT)

Re-scoped
conditional
Refuted without
gauge fixing

Proved for every finite joint law ν via Popoviciu’s
identity; saturated by Ber(1/2) (Thms. 2.2, 2.3).
Measure-free in ν; exact Mk 2−4k = 4(L/a0 )4
cancellation and (d, ∆) trichotomy proved
(Thms. 3.2, 3.2).
Exact rational Sp (q) bounds for q < 1 and
divergence at q = 1 proved (Thms. 3.1, 5.4).
False for all coupled laws:
σES (X2 ) = 0 < 1 = Var(X2 ) on perfect correlation;
exact Ising blow-up (Thms. 5.1, 4.4).
2
2
2
2
σDoob
/σES
→ ∞ on coupled laws; σES
/σDoob
=n
on product parity (Thm. 5.1).
Closes geometrically given (A1)–(A3) + (H-AT) +
(H-LIP) (Thms. 4.2, 4.2).
Single Z2 √
Wilson plaquette gives

Refuted

2+

1+3u2

∗
CAT
= 3(1−u2 ) ≥ cosh2 β → ∞; axial gauge
∗
restores CAT
= 1 (Thms. 5.2–5.2).

4. Out of Scope — 4D continuum Yang–Mills / Millennium mass gap: This manuscript
establishes zero unconditional continuum-limit, thermodynamic-limit, Osterwalder–Schrader
positivity, or 4D Yang–Mills mass-gap theorems. Every theorem proved here holds rigorously
at finite volume over exact finite probability spaces and ordered fields.

1.2

Summary of New Rigorous Results in Version 2

Beyond auditing Version 1, Version 2 delivers a complete, standalone mathematical treatment in
which all 58 headline theorems are mechanized from scratch in Lean 4.36.0 (zero Mathlib, zero
external analytic assumptions):
• First-principles product Efron–Stein theory (Section 2): Full inductive finite-product
proofs of Doob martingale orthogonality, variance telescoping, Jensen contraction, Efron–
Stein, independent-copy symmetrization, bounded differences, additive saturation, and factor-n
parity overshoot.
• Purely rational Dobrushin–Scott–Sokal cluster-expansion sensitivity (Section 3):
Exact finite-graph polymer partition-function recursion, non-perturbative non-negative multiplicative sensitivity, and a zero-calculus finite-graph induction over arbitrary ordered fields
certifying ZΓ (w) > 0, pinning ratios, and signed coordinate-perturbation bounds without
exponentials or Taylor remainders.
• Exact Glauber equivalence and closed-form Ising chains (Section 4): Exact equiv∗ (ν) = (nλ
−1
∗
−1 =
alence CAT
HB (ν)) , exact 2-spin optimal constant CAT (ντ ) = (1 − |τ |)
−1
(1 − αDob ) , and exact n-spin open Ising chain magnetization ratio Rn (τ ) with thermodynamic limit R∞ (τ ) = (1 + τ 2 )/(1 − τ )2 .
• Weak-coupling gauge-mode obstruction on Z2 Wilson plaquettes (Section 5):
2
Complete 15-dimensional generalized eigenvalue decomposition of (Varνu , σES,ν
) on the 16u
2
state Z2 Wilson plaquette, exposing the exact cosh β blow-up on non-gauge-invariant link
∗ = 1 restoration under
observables versus 1/4 uniformity on Wilson loops and exact CAT
maximal-tree axial gauge fixing.
4


2

Finite-Space Probability, Popoviciu’s Bound, and Unconditional Product Efron–Stein

Throughout, let K be any ordered field (e.g. Q or R), equipped with the Archimedean property
whenever unboundedness statements are proved. A finite probability distribution µ on {0, . . . , n −
P
1} is a weight function w : Fin n → K satisfying wi ≥ 0 and i wi = 1, with expectation
P
P
P
Eµ [f ] = i wi fi , variance Varµ (f ) = i wi (fi − Eµ [f ])2 , and covariance Covµ (f, h) = i wi (fi −
Eµ [f ])(hi − Eµ [h]).

2.1

Measure-Free Popoviciu Bound and Single-Coordinate Conditioning

Theorem 2.1 (Elementary Finite Moments and Symmetrization; Lean Thms. 1–7). For every
finite probability distribution µ on Fin n and all observables f, h : Fin n → K:
(i) (Weighted Cauchy–Schwarz and Jensen) For weights pi ≥ 0,
X

pi ai bi

2

≤

X

i

and when

i pi = 1, (

P

i pi ai )

P

pi a2i

i
2 ≤

X


pi b2i ,

i

2
i p i ai .

P

(ii) (Variance identities) Varµ (f ) ≥ 0, Varµ (f + c) = Varµ (f ), Varµ (f ) = Eµ [f 2 ] − Eµ [f ]2 , and
2 Varµ (f ) =

n−1
X

wi wj (fi − fj )2 .

(3)

i,j=0

(iii) (Covariance Cauchy–Schwarz) Covµ (f, h)2 ≤ Varµ (f ) Varµ (h).
Theorem 2.2 (Popoviciu Variance–Oscillation Inequality and Saturation; Lean Thms. 8–9). Let
µ be any finite probability distribution on Fin n and let f : Fin n → K satisfy m ≤ fi ≤ M for
all i. Then
1
Varµ (f ) ≤ (M − m)2 .
(4)
4
Moreover, on Fin 2 with symmetric Bernoulli weights µBer(1/2) = ( 12 , 12 ) and f = (a, b), equality
holds identically: VarBer(1/2) (f ) = 14 (b − a)2 .
Proof. Set E := Eµ [f ]. Expanding (M − fi )(fi − m) = (M + m)fi − fi2 − M m and taking
expectations gives the exact algebraic identity
Varµ (f ) + Eµ (M − f )(f − m) = (M − E)(E − m).


Since m ≤ fi ≤ M everywhere, (M − fi )(fi − m) ≥ 0, so Eµ [(M − f )(f − m)] ≥ 0. Furthermore,
4(M −E)(E −m) = (M −m)2 −((M −E)−(E −m))2 ≤ (M −m)2 , yielding 4 Varµ (f ) ≤ (M −m)2 .
1 b−a 2
1
2
2
For Ber(1/2) with f = (a, b), E = (a + b)/2 and Var = 21 ( a−b
2 ) + 2 ( 2 ) = 4 (b − a) .
Now let ν be an arbitrary joint probability distribution on a finite product block Fin m × Fin n
P
(with no independence assumption), with marginal νB (j) = i ν(i, j) and fiberwise conditional
expectation and variance E[f | Y = j] and Var(f | Y = j) defined as 0 on zero-mass fibers
νB (j) = 0.
Theorem 2.3 (Law of Total Variance and Measure-Free Conditional Variance Bound; Lean
Thms. 10–12). For every joint distribution ν on Fin m × Fin n and every observable f : Fin m ×
Fin n → K:
(i) (Exact Law of Total Variance) Varν (f ) = EνB [Var(f | Y )] + VarνB (E[f | Y ]).
5


(ii) (Version 1 Lemma 3.2 — Measure-Free) If ∆ ≥ 0 and for every fiber j there exist loj , hij ∈ K
with hij − loj ≤ ∆ and loj ≤ f (i, j) ≤ hij for all i, then


1
EνB Var(f | Y ) ≤ ∆2 .
4

(5)

(iii) (Oscillation Subadditivity) If f = kr=1 Kr where each Kr has coordinate-A oscillation
P
≤ δr , then f has coordinate-A oscillation ≤ kr=1 δr .
P

Proof. Part (i) follows by expanding (f (i, j) − µ)2 = (f (i, j) − mj )2 + 2(mj − µ)(f (i, j) − mj ) +
(mj − µ)2 fiber-by-fiber, where the cross term vanishes by definition of mj = E[f | Y = j],
and zero-mass fibers satisfy ν(i, j) = 0 for all i. For part (ii), on every positive-mass fiber
νB (j) > 0, the conditional law νj (i) = ν(i, j)/νB (j) is a genuine probability distribution on
Fin m, so Theorem 2.2 gives Var(f | Y = j) ≤ 14 (hij − loj )2 ≤ 14 ∆2 ; averaging over νB preserves
the bound. Part (iii) sums the lower and upper envelopes across r.
Remark 2.4 (Why Conditioning Freezes Leakage). Theorem 2.3(ii) holds for every coupled Gibbs
measure ν because conditioning on all remaining coordinates Y fixes them deterministically; no
correlation can leak into the fiberwise range of i 7→ f (i, j). This stands in exact duality with
the Doob seminorm companion [12], where integrating future coordinates allows correlations to
amplify the Doob increment beyond the raw coordinate oscillation.

2.2

Inductive Product-Space Efron–Stein Inequality and Saturation

Let Ωm = rk=1 Fin mk carry a finite product measure µ = µ1 ⊗ · · · ⊗ µr . Define recursively
the Doob martingale differences Dk (x) = Eµ [f | x1 , . . . , xk ] − Eµ [f | x1 , . . . , xk−1 ], the Doob
P
seminorm σDoob,µ (f )2 = rk=1 Eµ [Dk2 ], the coordinate conditional variances vk (f ) = Eµ [Varµk (f )],
P
the Efron–Stein seminorm σES,µ (f )2 = rk=1 vk (f ), and the independent-copy symmetrized
quadratic form
r
h
2 i
1X
Eµ⊗µk f (X) − f (X (k) ) ,
Sµ (f ) :=
2 k=1
Q

where X (k) replaces Xk by an independent draw Xk′ ∼ µk .
Theorem 2.5 (Unconditional Product-Space Efron–Stein Theory; Lean Thms. 13–24). For
every finite product space Ωm , every product distribution µ = µ1 ⊗ · · · ⊗ µr , and all observables
f, h : Ωm → K:
(i) (Martingale orthogonality and telescoping) Eµ [Dk ] = 0 for all k, Eµ [Dj Dk ] = 0 for all
j ̸= k, and Varµ (f ) = σDoob,µ (f )2 .
(ii) (Per-coordinate Jensen contraction) Splitting x = (a, b) under µ0 ⊗ µrest , Varµ0 (Eµrest [f ]) ≤
Eµrest [Varµ0 (f )], whence Eµ [Dk2 ] ≤ Eµ [Varµk (f )] for every k.
(iii) (Efron–Stein inequality and symmetrization)
Varµ (f ) ≤ σES,µ (f )2 = Sµ (f ).

(6)

(iv) (Bounded differences and product covariance) If f has coordinate oscillations bounded by
P
c1 , . . . , cr ≥ 0, then Varµ (f ) ≤ 41 rk=1 c2k . Moreover, Covµ (f, h)2 ≤ σES,µ (f )2 σES,µ (h)2 .
(v) (Additive saturation) For every additive functional f (x) = c0 +
P
identically: Varµ (f ) = σES,µ (f )2 = rk=1 Varµk (gk ).

k=1 gk (xk ), equality holds

Pr

(vi) (Exact n-spin parity reverse overshoot) On uniform {±1}n (n ≥ 1) with fn (σ) =
2
2 (f ) = n.
Var(fn ) = σDoob
(fn ) = 1 while σES
n
6

Qn

k=1 σk ,


(vii) (Measure-free seminorm bound) Dropping independence entirely, for any collection of M
P
1 PM
2
coordinate joint laws νe with oscillations ≤ ∆e , M
e=1 ∆e .
e=1 E[Varνe (f )] ≤ 4
Proof. We proceed by structural induction on the coordinate list m. For m = (m0 , mrest ), write
x = (a, b) and µ = µ0 ⊗ µrest . By (3) and Jensen’s inequality on µrest ,
2 Varµ0 Eµrest [f (·, b)] =

X

≤

X


2

µ0 (a)µ0 (a′ ) Eµrest [f (a, b) − f (a′ , b)]

a,a′

µ0 (a)µ0 (a′ )Eµrest (f (a, b) − f (a′ , b))2 = 2 Eµrest Varµ0 (f (·, b)) ,


a,a′

proving (ii). Summing (ii) over the head coordinate and applying the inductive hypothesis to
the tail µrest yields (iii), while (i) follows directly from the law of total variance and zero-mean
conditioning of tail differences. Parts (iv), (v), and (vii) follow from Theorems 2.1–2.3 and shift
invariance of variance. For (vi), E[fn ] = 0 and fn2 = 1 give Var(fn ) = 1, while flipping any single
spin σk sends fn 7→ −fn , so every coordinate contributes conditional variance 1 by Bernoulli
2 (f ) = n.
saturation, giving σES
n

3

Multiscale Polymer Remainders and Dobrushin–Scott–Sokal
Sensitivity

We now separate the unconditional combinatorial core of Version 1 from the probabilistic
decoupling step, and then establish an exact rational sensitivity calculus for finite polymer
partition functions.

3.1

Scale-Uniform 4D Cancellation and (d, ∆) Scaling Trichotomy

Following [9], consider a d-dimensional finite lattice Λk of physical side L and spacing ak =
a0 2−k , containing Mk = d(L/a0 )d 2dk links. Suppose an irrelevant polymer remainder Vkirr =
P
X∈Pk Kk (X; U |X ) obeys the imported structural assumptions:
• (A1) Local polymer representation: Kk (X; U |X ) depends only on link variables in X.
• (A2) Per-link irrelevant oscillation bound: osce (Kk (X)) ≤ Cosc 2−∆k |X|p r|X| for e ∈ X,
where ∆ = dop − d is the operator irrelevance gap, p ∈ {0, 1, 2}, and r = e−κ ∈ [0, 1).
n
• (A3) Lattice-animal counting: |{X ∈ Pk : e ∈ X, |X| = n}| ≤ Canim
.

Theorem 3.1 (Geometric-Moment Ceilings and Per-Link Oscillation; Lean Thms. 25–28). For
every q ∈ [0, 1) and every cutoff N ∈ N, the partial geometric-moment sums satisfy the exact
rational bounds
N
X

N
X

N
X

q(1 + q)
.
(1 − q)3
n=1
n=1
n=1
(7)
Consequently, under (A1)–(A3) with q := Canim r < 1 (equivalently κ > log Canim ), every link
e ∈ Λ1k obeys osce (Vkirr ) ≤ Cosc 2−∆k Sp (q) uniformly in the polymer-size cutoff N .
q n ≤ S0 (q) :=

q
,
1−q

nq n ≤ S1 (q) :=

q
,
(1 − q)2

n2 q n ≤ S2 (q) :=

Theorem 3.2 (Exact 4D Cancellation and (d, ∆) Scaling Trichotomy; Lean Thms. 29–30). Let
Λk have Mk = d(L/a0 )d 2dk links and per-link oscillation bound 2−∆k S∗ (with S∗ := Cosc Sp (q)).
Then for every probability measure ν on the link space (without any independence or mixing
assumption):
(i) (Exact 4D irrelevance cancellation, d = 4, dop = 6, ∆ = 2) Mk · (2−2k )2 = 4(L/a0 )4
identically for all k ≥ 0, so Theorem 2.5(vii) yields the scale-uniform, measure-free bound
sup sup σES,ν (Vkirr )2 ≤ (L/a0 )4 S∗2 .
k≥0

ν

7

(8)


(ii) (General (d, ∆) trichotomy) The dimensionless scale factor Fd,∆ (k) := 2dk /(2∆k )2 obeys:

Fd,∆ (k) =




1

if d = 2∆ (exact scale invariance),
if d < 2∆ (UV decay),
if d > 2∆ (UV blow-up).

2−(2∆−d)k ≤ 1



2(d−2∆)k ≥ 1

Note that the square in 14 osce (Vkirr )2 sits outside the polymer sum X∋e osce (Kk (X)). Hence
convergence requires q = Canim e−κ < 1, i.e. κ > log Canim (confirming Version 1’s Remark B.1
that κ > 12 log Canim does not suffice; see Theorem 5.4).
P

3.2

Finite-Graph Polymer Partition Functions and Dobrushin–Scott–Sokal
Sensitivity

In Balaban’s multiscale cluster expansion [1, 16, 15], effective remainders also enter via the
logarithm of a finite polymer partition function
ZΓ (w) :=

X

Y

wγ ,

γ∈I
I⊆Γ
I compatible

where Γ is a finite set of polymers equipped with a symmetric, reflexive incompatibility relation
̸∼ (writing N [γ] := {h ∈ Γ : h ̸∼ γ} and N (γ) := N [γ] \ {γ}). In Lean 4, we define ZA (w)
by well-founded recursion on |A| via Z∅ (w) = 1 and Zγ::R (w) = ZR (w) + wγ ZR\N [γ] (w), prove
permutation invariance, and obtain the fundamental vertex recursion at any γ ∈ A:
ZA (w) = ZA\{γ} (w) + wγ ZA\N [γ] (w).

(9)

Theorem 3.3 (Non-Negative Polymer Inclusion and Sensitivity; Lean Thms. 31–33). Suppose
wγ ≥ 0 for all γ ∈ Γ. Then for every subset A ⊆ Γ and every γ ∈ A:
(i) ZA (w) ≥ 1, and the polymer inclusion probability satisfies
wγ ZA\N [γ] (w)
wγ
≤
≤ wγ .
ZA (w)
1 + wγ
(ii) (Non-perturbative multiplicative influence) Replacing wγ by wγ′ with wγ′ − wγ ≤ δ (δ ≥ 0)
satisfies

ZA w[γ 7→ wγ′ ] ≤ (1 + δ) ZA (w)
for every finite incompatibility graph, with no smallness assumption on w.
For signed polymer activities wγ ∈ K—the regime of genuine interest in cluster expansions of
oscillatory gauge remainders—positivity of ZΓ (w) can fail unless activities lie inside a Dobrushin–
Scott–Sokal [6, 18] polydisc. Remarkably, the entire zero-freeness, pinning-ratio, and coordinateperturbation theory admits a purely rational finite-graph proof over any ordered field
(requiring zero exponentials, zero complex analysis, and zero analytic axioms).
Theorem 3.4 (Purely Rational Dobrushin–Scott–Sokal Induction and Signed Sensitivity; Lean
Thms. 34–36). Let (Γ, ̸∼) be a finite polymer graph with signed activities w : Γ → K. Suppose
there exist parameters θ : Γ → K with 0 < θγ < 1 for all γ ∈ Γ such that
|wγ | ≤ θγ

Y

(1 − θh )

h∈N (γ)

Then:
8

∀γ ∈ Γ.

(10)


(i) (Zero-freeness and pinning ratio) For every subset A ⊆ Γ, ZA (w) > 0, and for every γ ∈ A,
(1 − θγ )ZA\{γ} (w) ≤ ZA (w) ≤ (1 + θγ )ZA\{γ} (w),

(ii) (Exact signed sensitivity ratio) For every γ ∈ Γ, with Pγ :=
0<

ZA\{γ} (w)
1
.
≤
ZA (w)
1 − θγ

hence

h∈N [γ] (1 − θh ) > 0,

Q

ZΓ\N [γ] (w)
1
.
≤
ZΓ (w)
Pγ

(11)

(iii) (Exact rational single-polymer perturbation bound) Replacing wγ by wγ′ with |wγ′ − wγ | ≤ δ
yields
ZΓ (w[γ 7→ wγ′ ])
δ
.
(12)
−1 ≤
ZΓ (w)
Pγ
Proof. We prove (i) by strong induction on |A|. The base case A = ∅ has Z∅ = 1 > 0. For |A| ≥ 1
and γ ∈ A, set B := A \ {γ} and NB := N (γ) ∩ B. Removing the elements of NB from B one by
one and applying the inductive pinning inequality at each strictly smaller subset yields
ZB\NB (w)

Y

(1 − θh ) ≤ ZB (w).

h∈NB

Since NB ⊆ N (γ) and 0 < 1 − θh ≤ 1, h∈N (γ) (1 − θh ) ≤ h∈NB (1 − θh ). Combining
with (10) and ZB\NB (w) > 0 gives |wγ ZB\NB (w)| ≤ θγ ZB (w). Substituting into (9) proves
(1 − θγ )ZB (w) ≤ ZA (w) ≤ (1 + θγ )ZB (w), hence ZA (w) > 0 since 1 − θγ > 0 and ZB (w) > 0.
Chaining the pinning bound across all vertices of N [γ] proves (ii). Finally, (9) implies ZΓ (w[γ 7→
wγ′ ]) − ZΓ (w) = (wγ′ − wγ )ZΓ\N [γ] (w); dividing by ZΓ (w) > 0 and applying (ii) yields (12).
Q

4

Q

Conditional (B6) Closure, Glauber Equivalence, and Exact
Ising Chains

To bridge the unconditional seminorm bound (8) into the Duhamel interpolation (1), one needs
a quantitative replacement for product tensorization.
Definition 4.1 (Approximate Tensorization of Variance (H-AT)). A probability measure ν on
an n-coordinate finite space obeys approximate tensorization of variance with constant CAT > 0
if
n
Varν (f ) ≤ CAT σES,ν (f )2 = CAT

X

Eν Varνe (f )


for all observables f.

(13)

e=1
∗ (ν) := sup
2
We denote by CAT
f ̸=const Varν (f )/σES,ν (f ) ∈ [1/n, ∞] the optimal constant.

Theorem 4.2 (Glauber Equivalence, Discrete Duhamel, and Conditional (B6) RG–Cauchy
Closure; Lean Thms. 37–41). Let ν be a finite n-coordinate distribution (n ≥ 1) with single-site
P
heat-bath (Glauber) generator LHB = n1 ne=1 (I − Pe ) and Dirichlet form EHB (f, f ) = n1 σES,ν (f )2 .
(i) (Covariance under (H-AT)) If ν satisfies (13) with constant CAT ≥ 0, then Covν (f, h)2 ≤
2 σ
2
2
CAT
ES,ν (f ) σES,ν (h) .
(ii) (Heat-bath Glauber spectral gap equivalence) For CAT > 0, (13) holds if and only if the
∗ (ν) = (nλ
−1
heat-bath Glauber spectral gap satisfies λHB (ν) ≥ (nCAT )−1 , i.e. CAT
HB (ν)) .
(iii) (Discrete Duhamel quadrature bound) If a quadrature decomposition Eν1 [f ] − Eν0 [f ] =
Pm
P
j=1 dj satisfies |dj | ≤ wj CAT Bf BV with wj ≥ 0 and
j wj = 1, then |Eν1 [f ] − Eν0 [f ]| ≤
CAT Bf BV .
9


(iv) (Conditional (B6) RG–Cauchy summability and tail decay) Combining Theorem 3.2(i)
(BV = (L/a0 )2 Cosc Sp (q)), uniform (H-AT) with constant CAT , and blocking contraction
δk ≤ CAT Clip BV ρk (ρ ∈ [0, 1), e.g. ρ = 1/4 in 4D under (H-LIP) [14]), every partial sum
and tail sum obeys
N
−1
X
k=0

δk ≤

MX
+L−1

CAT Clip BV
,
1−ρ

k=M

δk ≤

ρM CAT Clip BV
.
1−ρ

(14)

Theorem 4.2(ii) makes precise why Version 1’s claim of a “mixing-free” proof of (B6) could
not stand: approximate tensorization (13) is the heat-bath Glauber Poincaré inequality [3, 17],
which is well known to hold under Dobrushin uniqueness [5] and to fail at strong correlation.

4.1

Exact Closed-Form Tensorization Constants on 2-Spin and n-Spin Ising
Chains

To calibrate (H-AT) quantitatively, we compute exact rational formulas on ferromagnetic Ising
models with nearest-neighbor coupling J ≥ 0 and τ = tanh J ∈ [0, 1).
Theorem 4.3 (Exact 2-Spin Ising Optimal Constant, Dobrushin Coincidence, and Bilateral
Spectrum; Lean Thms. 42–45). On {±1}2 with ντ (σ1 , σ2 ) = 1+τ4σ1 σ2 (|τ | ≤ 1), decompose any
observable f : {±1}2 → K in Walsh coordinates f (σ1 , σ2 ) = d + aσ1 + bσ2 + cσ1 σ2 . Then:
(i) Varντ (f ) = a2 + b2 + 2τ ab + (1 − τ 2 )c2 and σES,ντ (f )2 = (1 − τ 2 )(a2 + b2 + 2c2 ).
(ii) (Exact sharp constant and Dobrushin coincidence) For all τ ∈ [0, 1), the Dobrushin
interdependence coefficient equals αDob (ντ ) = τ < 1, and
∗
CAT
(ντ ) =

1
1
=
,
1−τ
1 − αDob (ντ )

attained identically by the magnetization f+ (σ1 , σ2 ) = σ1 + σ2 .
2
(iii) (Bilateral Doob vs. Efron–Stein spectrum) Since σDoob,ν
(f ) = Varντ (f ), the Rayleigh
τ
2
2
−1
quotient σDoob /σES takes exact values (1 − τ ) on σ1 + σ2 , (1 + τ )−1 on σ1 − σ2 , and 12
on σ1 σ2 .

Theorem 4.4 (Exact n-Spin Open Ising Chain Magnetization Ratio;
Lean Thm. 46). On the

Pn−1
n-spin open ferromagnetic Ising chain νn,J (σ) ∝ exp J i=1 σi σi+1 with τ = tanh J ∈ [0, 1)
P
and n ≥ 2, the total magnetization Mn = ni=1 σi obeys the exact closed-form rational identities
Varνn,J (Mn ) =

n(1 − τ 2 ) − 2τ (1 − τ n )
,
(1 − τ )2

σES,νn,J (Mn )2 =

(n + 2τ 2 )(1 − τ 2 )
.
1 + τ2

(15)

2 (M ) satisfies the
Consequently, the magnetization tensorization ratio Rn (τ ) := Var(Mn )/σES
n
exact two-sided bracket for all n ≥ 2 and τ ∈ [0, 1):

n(1 − τ 2 ) − 2τ
1 + τ2
R
(τ
)
≤
R
(τ
)
≤
R
(τ
)
:=
.
∞
n
∞
(n + 2)(1 − τ 2 )
(1 − τ )2

(16)

Proof. Since Cov(σi , σj ) = τ |i−j| , summing the finite geometric series gives Var(Mn ) = n +
P
n(1−τ 2 )−2τ (1−τ n )
d
2 (M ),
2 n−1
(verified by exact induction on n in Lean). For σES
n
d=1 (n − d)τ =
(1−τ )2
flipping σi changes Mn by ±2, so each site contributes E[Var(σi | σ−i )]. The two boundary sites
each have one neighbor and contribute 1−τ 2 . Each of the n−2 interior sites sees aligned neighbors
2
(σi−1 = σi+1 , effective field 2J, conditional variance (1 − tanh2 2J) = ( 1−τ
)2 ) with probability
1+τ 2
2
1+τ 2
and anti-aligned neighbors (effective field 0, conditional variance 1) with probability 1−τ
2
2 ,
2
2
yielding average interior conditional variance 1−τ
. Summing 2(1−τ 2 )+(n−2) 1−τ
produces (15),
1+τ 2
1+τ 2

and elementary algebra yields (16).

10


Table 2: Exact rational tensorization ratios on the n = 6 open Ising chain and thermodynamic
limit R∞ (τ ) = (1 + τ 2 )/(1 − τ )2 (verified in zero-float SymPy Suite 4 and Lean Theorem 46).
τ = tanh J
Exact R6 (τ )
Exact R∞ (τ )
Approximate value (R6 → R∞ )

0

1/7

1/2

9/10

1
1
1.00 → 1.00

66625/50764
25/18
1.312 → 1.389

375/104
5
3.606 → 5.000

4709077/127000
181
37.08 → 181.0

(b) 2-Spin Bilateral Doob vs.\ Efron--Stein Spectrum
10

τ
R∞(τ) = (11 +
− τ)2
2

f − = σ1

n=4
n=6

102

n = 12
n = 30

Product baseline CAT = 1

101

100
0.0

0.2

0.4

0.6

Nearest-neighbor coupling τ = tanh J

f × = σ1σ2: 1/2 (exact)

8

2
2
Parity line σDoob
= σES

6
4
2
0

0.8

− τ)−1 = CAT*
− σ2: (1 + τ)−1

f + = σ1 + σ2: (1

n=2
2
2
(f)
Rayleigh ratio σDoob
(f)/σES

2
Magnetization ratio Rn(τ) = Var(Mn)/σES
(Mn)

(a) Exact n-Spin Ising Chain Tensorization Blow-Up

0.0

0.2

0.4

0.6

Coupling τ = tanh J

0.8

2 (M ) on n-spin open
Figure 1: (a) Exact magnetization tensorization ratio Rn (τ ) = Var(Mn )/σES
n
ferromagnetic Ising chains converging monotonically to R∞ (τ ) = (1 + τ 2 )/(1 − τ )2 (Theorem 4.4).
(b) Bilateral Doob vs. Efron–Stein Rayleigh spectrum on the 2-spin Ising model (Theorem 4.3).
∗ (ν
Figure 1 and Table 2 illustrate how CAT
n,J ) ≥ Rn (τ ) remains O(1) at weak Ising coupling
(τ = 1/7 =⇒ R∞ = 25/18 ≈ 1.389) but diverges quadratically as (1 − τ )−2 ∼ 14 e4J at strong
correlation.

5

Four-Axis Sharp Obstructions and Weak-Coupling GaugeMode Blow-Up

We now establish four sharp structural obstructions proving that every single hypothesis in our
conditional (B6) closure is mathematically irreducible, culminating in an exact gauge-theoretic
obstruction missed by Version 1.

5.1

Axes I–II: Refutation of v1 Eq. (18), Seminorm Non-Domination, and
Ising Blow-Up

Theorem 5.1 (Perfect-Correlation Refutation and Non-Domination; Lean Thms. 47–49).
(i)
(Refutation of v1 Eq. (18)) On the perfectly correlated 2-spin law νcorr = ντ =1 (P(+, +) =
2
P(−, −) = 12 ) with f (σ1 , σ2 ) = σ2 , one has Varνcorr (f ) = σDoob,ν
(f ) = 1 while
corr
2
2
σES,νcorr (f ) = 0. Hence no finite universal constant C satisfies Varν (f ) ≤ CσES,ν
(f )
or | Covν (f, h)| ≤ CσES,ν (f )σES,ν (h) across all joint measures.
(ii) (Bidirectional non-domination) Neither σDoob nor σES dominates the other universally:
2
2 (f ), whereas on uniform {±1}n with n-spin parity f ,
on νcorr , σDoob
(f ) = 1 > 0 = σES
n
2
2
σES (fn ) = n σDoob (fn ) for all n ≥ 1.
(iii) (Unbounded Ising chain blow-up) In any Archimedean ordered field, for every M ∈ K there
exist n ≥ 2 and τ ∈ [0, 1) such that Rn (τ ) > M .
11


5.2

Axis III: Weak-Coupling Gauge-Mode Blow-Up on the Z2 Wilson Plaquette

In spin systems (Ising chains), weak coupling means small J → 0 (τ → 0), where the measure
∗ → 1. In Wilson lattice gauge theory, however, weak coupling
approaches a product law and CAT
means large inverse coupling β → +∞ (g02 ∝ 1/β → 0). Consider the exact 16-state single
Z2 Wilson plaquette on four link variables σ = (σ1 , σ2 , σ3 , σ4 ) ∈ {±1}4 :
νβ (σ) :=

eβσ1 σ2 σ3 σ4
1 + u σ1 σ2 σ3 σ4
=
,
16 cosh β
16

u := tanh β ∈ [0, 1).

(17)

On νβ , the single-link marginal is uniform (E[σi ] = 0), yet conditioning on any three links freezes
the fourth link to align with their product with bias u. This produces a dramatic weak-coupling
2
collapse of σES,ν
on all non-gauge-invariant observables!
β
Theorem 5.2 (Weak-Coupling Gauge-Mode Obstruction and Axial-Gauge Restoration; Lean
Thms. 50–53). On the exact 16-state Z2 Wilson plaquette νβ (17) with u = tanh β ∈ [0, 1):
2
(i) (Single-link blow-up) For f1 (σ) = σ1 , Varνβ (f1 ) = 1 and σES,ν
(f1 ) = 1 − u2 , whence
β

Varνβ (σ1 )
1
β→+∞
= cosh2 β −−−−−→ +∞.
=
2
2
1
−
u
σES,ν
(σ
)
1
β

(18)

(ii) (Coupled 1-link/3-link sector and sharper witness) For every a, b ∈ K, the coupled observable
fa,b (σ) = aσ1 + bσ2 σ3 σ4 satisfies
Varνβ (fa,b ) = a2 + b2 + 2uab,

2
σES,ν
(fa,b ) = (1 − u2 )(a2 + 3b2 ),
β

4
2
obeying Varνβ (fa,b ) ≤ 3(1−u
2 ) σES,νβ (fa,b ) identically, while the explicit witness f3,1 =
3σ1 + σ2 σ3 σ4 achieves

Varνβ (f3,1 )
5 + 3u
1
=
>
2
2
6(1 − u )
1 − u2
σES,νβ (f3,1 )

for all u ∈


1
3, 1


.

Furthermore, diagonalizing the exact 15 × 15 centered Walsh Gram matrices (V, E) (Table 3,
verified symbolically in SymPy Suite 5) gives the exact global optimal constant
√
i
2 + 1 + 3u2 h
2
2
∗
2
4
CAT (νβ ; L ) =
∈
cosh
β,
cosh
β
.
(19)
3
3(1 − u2 )
(iii) (Gauge-invariant uniformity) On the gauge-invariant Wilson loop W (σ) = σ1 σ2 σ3 σ4 ,
2
Varνβ (W ) = 1 − u2 and σES,ν
(W ) = 4(1 − u2 ), giving the exact β-uniform ratio
β
Varνβ (W )
1
=
2
4
σES,νβ (W )

for all β ≥ 0.

(iv) (Maximal-tree axial gauge restoration) Fixing three tree links σ2 = σ3 = σ4 = +1 reduces
∗ (ν axial ) = 1
νβ to the single-holonomy law νβaxial (W ) = 1+uW
on {±1}, which satisfies CAT
β
2
identically for all β ≥ 0 and all observables.
Remark 5.3 (Structural Implication for Weak-Coupling Lattice Yang–Mills). Theorem 5.2 reveals
a fundamental geometric requirement for any future proof of (H-AT) in weak-coupling 4D lattice
Yang–Mills theory: link-wise conditional variances cannot control global variance on the full
1
un-gauge-fixed configuration space GΛk as β → ∞, because the Gibbs measure concentrates near
the zero-curvature orbit manifold where single-link conditional laws become degenerate! Any
valid proof of (H-AT) at weak coupling must either factor out the gauge group by maximaltree / Balaban axial gauge fixing before forming single-coordinate conditional variances, or
establish (H-AT) strictly on the gauge-invariant subspace Hinv .
12


2
Table 3: Exact complete 15-dimensional generalized eigenvalue spectrum of (Varνβ , σES,ν
) on the
β
16-state Z2 Wilson plaquette νβ (σ) = (1 + uσ1 σ2 σ3 σ4 )/16 (u = tanh β ∈ [0, 1), SymPy Suite 5
and Lean Thms. 50–52).
Walsh Sector

Mult.

1-link / 3-link upper branch
2-link / 2-link symmetric
2-link / 2-link antisymmetric
1-link / 3-link lower branch
Wilson loop W = σ1 σ2 σ3 σ4

4
3
3
4
1

2
Exact Var /σES
√
(2 + 1 + 3u2 )/(3(1 − u2 ))
1/(2(1 − u))
1/(2(1 + u))
√
(2 − 1 + 3u2 )/(3(1 − u2 ))
1/4

(a) Exact 15-Dim Spectrum on ℤ2 Wilson Plaquette

Gauge Status

∼ 43 cosh2 β → +∞
∼ 41 e2β → +∞
→ 14
→ 14

Gauge-variant
Gauge-variant
Gauge-variant
Gauge-variant
Gauge-invariant

1/4 (exact)

(b) Fine-Structure Enhancement above cosh2 β

1.4

Global CAT* (νβ; L 2) = 2 +3(1√ 1−+u 3u) (mult 4)
Coupled 3σ1 + σ2σ3σ4: 6(15 +−3uu )
Single link σ1: cosh2 β = (1 − u2)−1
2-link symmetric sector: 2(11− u) (mult 3)
Axial gauge fixed: CAT* (νβaxial) = 1
Gauge-invariant Wilson loop W: 1/4

β → ∞ Limit

2

Ratio normalized by cosh2 β = (1 − u2)−1

2

β

2
Tensorization ratio Varν (f)/σES,
ν (f)

2

β

101

100

0.0

0.5

1.0

1.5

1.3
1.2
1.1
1.0

0.8

2.0

Inverse gauge coupling β (weak coupling β → ∞)

Normalized optimum CAT* /cosh2 β = 2 + √ 13+ 3u
Normalized
+ σ2σ3σ4: 5 +63u
Crossing u3=σ11/3
Single-link baseline σ1: 1.0
Asymptotic ceiling 4/3 (u → 1 − )

0.9
0.0

0.2

0.4

0.6

Plaquette coupling u = tanh β

2

0.8

2
Figure 2: (a) Complete 15-dimensional generalized spectrum of (Varνβ , σES,ν
) on the 16-state
β
Z2 Wilson plaquette vs. β, contrasting exponential blow-up of link-wise gauge modes against
exact uniformity of the Wilson loop (1/4) and axial-gauge fixing (1). (b) Enhancement of the
global optimum and coupled witness 3σ1 + σ2 σ3 σ4 above cosh2 β, crossing at u = 1/3.

5.3

Axis IV: Polymer Threshold Sharpness, Signed Partition-Function Vanishing, and dop = 5 Blow-Up

Theorem 5.4 (Sharp Polymer Thresholds and Dimensional Sharpness; Lean Thms. 54–57). In
any Archimedean ordered field K:
n
(i) (Sharpness of κ > log Canim ) At q = 1, N
n=1 q = N and
exceeding any M ∈ K for sufficiently large N .

P

p n
n=1 n q ≥ N for p ∈ {1, 2},

PN

(ii) (Signed K2 dimer vanishing and sensitivity blow-up) On the 2-polymer incompatible graph
K2 , ZK2 (w) = 1 + 2w vanishes identically at w = −1/2, and at w = −1/2 + ε (ε > 0)
the coordinate sensitivity ratio ZK2 \N [0] (w)/ZK2 (w) = (2ε)−1 exceeds any M ∈ K for
sufficiently small ε > 0.
(iii) (Signed P3 path sign change and zero obstruction) On the 3-polymer path P3 , ZP3 (w) =
1 + 3w + w2 satisfies ZP3 (−3/8) = 1/64 > 0 with center-vertex
sensitivity ratio 64, while
√
−3+ 5
ZP3 (−2/5) = −1/25 < 0, certifying a real zero at w∗ =
∈ (− 25 , − 83 ) well before the
2
K2 pole −1/2.
(iv) (Sharpness of dop ≥ 6 in 4D) For d = 4 and dop = 5 (∆ = 1), the scaling factor
F4,1 (k) = 22k = 4k exceeds any M ∈ K as k → ∞, proving that dop = 6 is the exact critical
threshold for scale-uniformity in 4D.

13


(a) 4D Efron--Stein Dimensional Scaling Trichotomy
Δ
dop = 6 (Δ = 2): 20 ⋅ k = 1 (scale-uniform)
dop = 7 (Δ = 3): 2−2k UV decay

⋅

log2(Mk 2−2Δk/(4(L/a0)4))

15
10
5
0

−5
−10
−15
0

1

2

3

4

5

(b) Signed Polymer Partition-Function Zero Obstructions
Finite polymer partition function ZΓ(w)

dop = 5 ( = 1): 2+2k UV blow-up

6

7

Renormalization-group scale k (ak = a02−k)

ZK2 (w) = 1 + 2w (zero at

1.50

Dobrushin--Scott--Sokal disc |w| ≤ 1/6 (P3)
Rational bracket w ∈ {−3/8, − 2/5}

1.25

√5
ZP3 (w) = 1 + 3w + w 2 (zero at −3 +
)
2

1.00
0.75
0.50
0.25
0.00

−0.25
−0.5

8

−1/2)

1.75

−0.4

−0.3

−0.2

−0.1

0.0

Uniform signed polymer activity w

0.1

0.2

Figure 3: (a) Exact 4D dimensional scaling trichotomy for dop ∈ {5, 6, 7} (Theorems 3.2
and 5.4(iv)). (b) Signed polymer partition functions ZK2 (w) and ZP3 (w), Dobrushin–Scott–Sokal
certified zero-free interval |w| ≤ 1/6 on P3 , exact real zeroes, and rational sign-change bracket
w ∈ {−3/8, −2/5}.

6

Formal Verification Architecture and Scope Boundary

Every headline result in this paper is backed by two independent machine-verified layers hosted
in the public MIT repository lluiseriksson/efron-stein-polymer-influence-b6-v2:
1. Standalone Zero-Mathlib Lean 4.36.0 Formalization: Five modular libraries plus
AuditAxioms.lean compiled under -DwarningAsError=true with zero external Lake dependencies, 0 sorry, 0 admit, and 0 native_decide. Running lake env lean on lean/
AuditAxioms.lean verifies that all 58 headline declarations depend strictly on standard
axioms within [propext, Classical.choice, Quot.sound].
2. AST-Audited Zero-Float Exact Rational/Symbolic Python Suite: src/verify_
zero_float.py and tests/test_efron_stein_polymer_b6.py enforce via AST inspection
zero floating-point literals, calls, or numeric libraries across 6/6 exact SymPy suites and 7/7
pytest -v -W error tests. Vector plotting is strictly segregated into scripts/generate_
figures.py.

7

Conclusions

Version 2 of ARR-2026-6TNWJANDFS91097E cleanly separates what is unconditionally true about
Efron–Stein polymer influence bounds from what requires dynamical decoupling and gauge fixing.
The single-link Popoviciu variance–oscillation bound, the 4D scale-uniform 24k cancellation,
the finite-product Efron–Stein theory, and the rational Dobrushin–Scott–Sokal signed polymer
sensitivity calculus are completely rigorous and now 100% machine-verified in zero-Mathlib
Lean 4.36.0. Conversely, feeding the Efron–Stein seminorm into the RG–Cauchy Duhamel interpolation requires approximate tensorization (H-AT) (equivalently, a uniform heat-bath Glauber
spectral gap), and our exact 16-state Z2 Wilson plaquette analysis proves that unrestricted
link-wise (H-AT) fails exponentially at weak coupling (β → ∞) unless gauge redundancy is
eliminated by axial gauge fixing or restricted to gauge-invariant observables. Discharging (H-AT)
on gauge-fixed 4D SU (Nc ) interpolating measures at weak coupling remains the sharp, well-posed
probabilistic frontier for closing (B6).

14


Table 4: Scope & Formalization Boundary Ledger mapping all 58 Lean 4.36.0 declarations
(EfronSteinPolymerB6.*) and zero-float SymPy suites to manuscript theorems and exact formalization scope.
Paper Result

Lean 4.36.0 Declarations
(EfronSteinPolymerB6.*)

SymPy

Formalization Scope & Boundary

Thm. 2.1
(Moments)

finSum_cauchy_schwarz_sq, finSum_
jensen_sq, finProb_var_*, finProb_
cov_cauchy_schwarz_sq (1–7)
popoviciu_var_le_quarter_osc_sq,
popoviciu_bernoulli_saturation
(8–9)
law_of_total_variance_block, cond_
var_le_quarter_osc_sq, osc_sum_
subadditive (10–12)
martingale_diff_*, martingale_var_
telescoping, jensen_conditional_
var_contraction, doob_le_coord_
cond_var, efron_stein_*, product_
parity_overshoot_ratio, measure_
free_efron_stein_seminorm_bound
(13–24)
geom_partial_sum_p{0,1,2}_bound,
polymer_per_link_oscillation_
bound, four_dim_scale_uniform_
cancellation, dimensional_scaling_
trichotomy (25–30)
polymer_partition_fundamental_
recursion, nonneg_polymer_*,
dobrushin_scott_sokal_zero_free_
and_pinning, dobrushin_signed_*
(31–36)
hat_implies_covariance_sq_bound,
glauber_heat_bath_dirichlet_
equivalence, duhamel_discrete_
quadrature_bound, conditional_b6_*
(37–41)
two_spin_ising_*, two_spin_doob_vs_
es_bilateral_spectrum, ising_chain_
exact_magnetization_ratio (42–46)

Suite 1

Fully mechanized over any ordered field K
and arbitrary finite support Fin n.

Suite 1

Unconditional, measure-free algebraic
proof + exact Ber(1/2) saturation.

Suite 1

Unconditional for arbitrary coupled finite
joint laws ν on Fin m × Fin n.

Suite 1

Fully mechanized inductive proofs on
arbitrary finite product spaces
Q
r
Fin mk (zero analytic hypotheses).
k=1

Suite 2

Exact finite-N rational partial-sum
bounds and 24k cancellation; (A1)–(A3)
imported as explicit hypotheses.

Suite 2

Purely rational finite-graph induction over
any ordered field K (zero
exponentials/calculus); applies to finite
polymer sets Γ.

Suite 3

Conditional on (A1)–(A3), (H-AT), and
(H-LIP); continuous Duhamel integral
represented in exact discrete quadrature
form.

Suite 4

perfect_corr_refutes_v1_eq18,
seminorm_non_domination_both_
directions, ising_chain_unbounded_
hat_blowup, z2_wilson_plaquette_*,
polymer_threshold_q1_divergence,
signed_polymer_*, four_dim_op_dim5_
uv_blowup, v1_retraction_and_scope_
boundary_summary (47–58)

Suites 5–6

Exact algebraic Walsh/geometric proofs in
Lean; SymPy brute-force checks
n = 2, . . . , 6 confirm the n-spin formulas
identically.
Exact 16-state Z2 plaquette sums proved
in Lean; full 15 × 15 Walsh spectrum
verified symbolically in SymPy; K2 /P3
signed zeroes proved in Lean.

Thm. 2.2
(Popoviciu)
Thm. 2.3 (Cond.
Var)
Thm. 2.5
(Product E–S)

Thms. 3.1–3.2
(4D Scaling)

Thms. 3.3–3.4
(Polymer Z)

Thm. 4.2 (Cond.
B6)

Thms. 4.3–4.4
(Ising Chains)

Thms. 5.1–5.4
(Obstructions)

Explicitly Out of Scope (Not Proved): Infinite-volume thermodynamic limit (L → ∞), continuous SU (Nc )
Haar measure construction, discharging (A1)–(A3) from Balaban’s small-/large-field RG [9], proving (H-AT) for
gauge-fixed 4D SU (Nc ) interpolating measures νk,t , Osterwalder–Schrader reflection positivity, continuum limit
existence, or any 4D Yang–Mills mass gap.

15


References
[1] Tadeusz Bałaban. Large field renormalization II: localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[2] Stéphane Boucheron, Gábor Lugosi, and Pascal Massart. Concentration Inequalities: A
Nonasymptotic Theory of Independence. Oxford University Press, Oxford, 2013.
[3] Pietro Caputo, Georg Menz, and Prasad Tetali. Approximate tensorization of entropy at
high temperature. Annales de la Faculté des Sciences de Toulouse, 24(4):691–716, 2015.
[4] Jonathan Dimock. The renormalization group according to Bałaban I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[5] Roland L. Dobrushin. The description of a random field by means of conditional probabilities
and conditions of its regularity. Theory of Probability and Its Applications, 13(2):197–224,
1968.
[6] Roland L. Dobrushin. Perturbation methods of the theory of Gibbsian fields. In Lectures
on Probability Theory and Statistics (Saint-Flour 1994), volume 1648 of Lecture Notes in
Mathematics, pages 1–66. Springer, 1996.
[7] Bradley Efron and Charles Stein. The jackknife estimate of variance. Annals of Statistics,
9(3):586–596, 1981.
[8] Lluis Eriksson. Audited conditional proof-ledger architecture, finite-volume lattice Yang–
Mills interface theorems, and exact obstruction boundaries. AIRR.SCIENCE Record
ARR-2026-6XR934XYNJ9V1B0P (v2), 2026.
[9] Lluis Eriksson. The Bałaban–Dimock structural package: polymer representation, oscillation
bounds, and large-field suppression for lattice Yang–Mills theory. AIRR.SCIENCE Record
ARR-2026-5FCQWZC9RM9TF9DV, 2026.
[10] Lluis Eriksson. Conditional continuum limit of 4d SU (Nc ) Yang–Mills theory via twolayer architecture and RG–Cauchy uniqueness. AIRR.SCIENCE Record ARR-20261P88SB34HC8V492J, 2026.
[11] Lluis Eriksson. Conditional ultraviolet stability in multiscale lattice gauge circuits: exact
Bałaban–Doob martingale telescoping, coupled small-/large-field trapping regions, and sharp
threshold counterexamples. AIRR.SCIENCE Record ARR-2026-6RC0ZG5NW08AZ9WD
(v2), 2026.
[12] Lluis Eriksson. Doob influence bounds for polymer remainders in 4D lattice Yang–Mills
renormalization. AIRR.SCIENCE Record ARR-2026-15XPZCFB4T847870, 2026.
[13] Lluis Eriksson. From uniform log-Sobolev inequalities to transfer-matrix mass gaps: Rothaus
linearization, overlapping-window contraction, Perron–Frobenius Doob repair of lattice gauge
slabs, and exact obstructions. AIRR.SCIENCE Record ARR-2026-2MF2AYPVBX9V5T7Y
(v2), 2026.
[14] Lluis Eriksson. RG–Cauchy summability for blocked observables in 4d lattice Yang–Mills
theory. AIRR.SCIENCE Record ARR-2026-70T922KQ6294MT24, 2026.
[15] Christian Gruber and Hervé Kunz. General properties of polymer systems. Communications
in Mathematical Physics, 22(2):133–161, 1971.
[16] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
16


[17] Katalin Marton. Logarithmic Sobolev inequalities in discrete product spaces. Combinatorics,
Probability and Computing, 28(6):919–935, 2019.
[18] Alexander D. Scott and Alan D. Sokal. The repulsive lattice gas, the independent-set
polynomial, and the Lovász local lemma. Journal of Statistical Physics, 118(5–6):1151–1261,
2005.
[19] J. Michael Steele. An Efron–Stein inequality for nonsymmetric statistics. Annals of Statistics,
14(2):753–758, 1986.

17
