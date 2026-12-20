# Conditional Ultraviolet Stability in Multiscale Lattice Gauge Circuits: Exact Balaban-Doob Martingale Telescoping, Coupled Small-/Large-Field Trapping Regions, and Sharp Threshold Counterexamples

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6RC0ZG5NW08AZ9WD/](https://airr.science/papers/ARR-2026-6RC0ZG5NW08AZ9WD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6RC0ZG5NW08AZ9WD/ARR-2026-6RC0ZG5NW08AZ9WD-v2.pdf](https://airr.science/papers/ARR-2026-6RC0ZG5NW08AZ9WD/ARR-2026-6RC0ZG5NW08AZ9WD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6RC0ZG5NW08AZ9WD` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice gauge theory, Balaban renormalization group, Doob martingale, Dobrushin decoupling, ultraviolet stability, multiscale RG trapping, M-matrix stability, Duhamel UV decay, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.90/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266rc0zg5nw08az9wd.v2](https://n2t.net/ark:/77985/a1arr20266rc0zg5nw08az9wd.v2)

## How to Cite

> Lluis Eriksson (2026). Conditional Ultraviolet Stability in Multiscale Lattice Gauge Circuits: Exact Balaban-Doob Martingale Telescoping, Coupled Small-/Large-Field Trapping Regions, and Sharp Threshold Counterexamples. AIRR.SCIENCE, ARR-2026-6RC0ZG5NW08AZ9WD (v2). https://airr.science/papers/ARR-2026-6RC0ZG5NW08AZ9WD/

```bibtex
@article{arr_2026_6rc0zg5nw08az9wd,
  author  = {Lluis Eriksson},
  title   = {{Conditional Ultraviolet Stability in Multiscale Lattice Gauge Circuits: Exact Balaban-Doob Martingale Telescoping, Coupled Small-/Large-Field Trapping Regions, and Sharp Threshold Counterexamples}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6RC0ZG5NW08AZ9WD (v2)},
  url     = {https://airr.science/papers/ARR-2026-6RC0ZG5NW08AZ9WD/},
}
```

## Abstract

We present a complete, self-contained, and formally verified Version 2 reconstruction of ARR-2026-6RC0ZG5NW08AZ9WD. All unproved or defective assertions from the archived Version 1 manuscript—including its flawed raw-oscillation Doob inequality "for any probability measure" (v1 Lemma 1.5), its overclaimed abstract assertion that all structural hypotheses of four-dimensional continuum SU(Nc) Yang-Mills ultraviolet (UV) stability had been discharged, and its unfinished Remark 1.3—are explicitly retracted and replaced by an audited conditional theorem architecture over arbitrary ordered fields (constructively inhabited by exact rationals QRat) with zero unconditional continuum Yang-Mills or Millennium mass-gap claims. First, for every finite probability space (Omega, nu) without any product-measure hypothesis and any nested filtration F_0 subset... subset F_m, we prove exact cross-level orthogonality E_nu[Delta_i f Delta_j g] = 0 (i != j), the exact Doob covariance identity Cov_nu(f,g) = sum_i E_nu[Delta_i f Delta_i g], Pythagorean variance telescoping Var_nu(f) = sigma_nu(f)^2, the universal Cauchy-Schwarz inequality Cov_nu(f,g)^2 <= sigma_nu(f)^2 sigma_nu(g)^2, and the fiberwise Popoviciu conditional-oscillation bound sigma_nu(f)^2 <= (1/4) sum_i osc_tilde_i(f)^2. Under a Dobrushin-type influence-leakage matrix B with Schur bound b_1 b_2 <= b_*^2 (hypothesis (H-DEC)), a square-root-free Schur l^2 transfer gives sigma_nu(f)^2 <= (1/4)(1 + b_*)^2 sum_i osc_i(f)^2. Conversely, we refute v1 Lemma 1.5 via both a continuous-parameter correlated two-spin family nu_rho (failing by rho/2 > 0 for every rho in (0, 1]) and an n-spin locked magnetization counterexample with unbounded O(n) violation ratio Var_nu(f)/((1/4) sum_i osc_i(f)^2) = n. Second, we prove that normalized local block-averaging stencils with bounded overlap mu and smoothing kappa/S satisfy Assumption A (H-LIP^2) uniformly in the UV scale k, that uniform weights minimize sum w_j^2 >= 1/S, and that the globally 1-Lipschitz delocalized observable Q_max(u) = max_e u_e violates Assumption A exponentially (sum_e osc_e(Q_max)^2 = M_0 L^(dk)). For polymer oscillations S_* L^(-alpha k) across M_0 L^(dk) links, we establish an exact critical-exponent trichotomy (alpha = d/2 exact M_0 S_*^2 invariance, alpha > d/2 exponential UV decay, alpha < d/2 exponential UV blow-up), yielding the conditional 4D uniform polymer bound sigma(V_k^irr)^2 <= (1/4)(1 + b_*)^2 M_0 S_*^2. Third, for the coupled nonlinear RG recursion e_{k+1} = lam_e e_k + c_er r_k + q_e e_k^2 + delta_e u_k, r_{k+1} = c_re e_k + lam_r r_k + q_r r_k^2 + delta_r u_k driven by one-loop asymptotic freedom u_{k+1} = u_k/(1 + beta_0 u_k) = u_0/(1 + k beta_0 u_0), we prove that whenever Delta_BD = (1 - lam_e)(1 - lam_r) - c_er c_re > 0 and D_NL = 1 - 4 A_max u_0 >= 0, the square-root-free closed-form rational box (E_*, R_*) = (2 u_0 E_0, 2 u_0 R_0) is positively invariant for all k >= 0; via the exact transpose identity (I - T)^T (s_r + c_re, c_er + s_e)^T = (Delta_BD, Delta_BD)^T and a Duhamel split at m <= k, we prove explicit UV decay V_k = O(theta^(k-m) + (1 + m beta_0 u_0)^(-1)) -> 0. Fourth, we prove quantitative telescopic Cauchy moduli, uniform UV energy-density bounds, preservation of positivity, normalization, and symmetry invariance under pointwise limits, and the Oresme dyadic lower bound H(2^m) >= 1 + m/2 showing why O(1/k) asymptotic freedom alone cannot close the telescopic sum. Fifth, we prove sharp threshold and runaway counterexamples isolating every stability hypothesis, including an unconditional square-root-free rational-tilt converse W(e,r) = c_re e + (1 - lam_e + eps) r >= (1 + gamma)^k W(e_0, r_0) whenever Delta_BD < 0 even when both individual channels contract (lam_e, lam_r < 1), and uniform nonlinear saddle-node drift x_{k+1} - x_k >= (4 q eta - s^2)/(4 q) > 0 when 4 q eta > s^2. All 200 lemmas and theorems (63 core declarations audited in AuditAxioms.lean) are formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice, Quot.sound]), cross-checked by an AST-audited zero-float SymPy/Fraction suite (5/5 suites, 6/6 pytest -W error) in public MIT repository lluiseriksson/balaban-doob-uv-circuit-v2 (tag v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-6RC0ZG5NW08AZ9WD v2 [Mathematical Physics] 2026-12-11

Conditional Ultraviolet Stability in Multiscale Lattice
Gauge Circuits: Exact Bałaban–Doob Martingale
Telescoping, Coupled Small-/Large-Field Trapping
Regions, and Sharp Threshold Counterexamples
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

(Version 2 of ARR-2026-6RC0ZG5NW08AZ9WD)
Abstract

We present a complete, self-contained, and formally verified Version 2 reconstruction of
ARR-2026-6RC0ZG5NW08AZ9WD. All unproved or defective assertions from the archived Version 1
manuscript—including its flawed raw-oscillation Doob inequality “for any probability measure”
(v1 Lemma 1.5), its overclaimed abstract assertion that all structural hypotheses of fourdimensional continuum SU(Nc ) Yang–Mills ultraviolet (UV) stability had been discharged,
and its unfinished Remark 1.3—are explicitly retracted and replaced by an audited conditional
theorem architecture over arbitrary ordered fields (instantiated constructively by exact rationals
Q) with zero unconditional continuum Yang–Mills or Millennium mass-gap claims.
Our main results isolate and formally verify the five algebraic, probabilistic, and dynamical
cores of the conditional Bałaban–Doob UV stability circuit:
1. Exact finite-filtration Doob martingale telescoping and Dobrushin repair. For every finite
probability space (Ω, ν)—with no product-measure hypothesis—and any nested filtration
F0 ⊂ · · · ⊂ Fm , we prove exact cross-level orthogonality
Eν [∆i f ∆j g] = 0 (i ̸= j), the
P
exact Doob covariance identity Covν (f, g) =
E
[∆
f
i ∆i g], Pythagorean variance
i ν
telescoping Varν (f ) = σν (f )2 , the universal Cauchy–Schwarz bound Covν (f, g)2 ≤
σνP
(f )2 σν (g)2 , and the fiberwise Popoviciu conditional-oscillation inequality σν (f )2 ≤
1
f i (f )2 . Under a Dobrushin-type influence-leakage matrix B with row/column
i osc
4
Schur bound b1 b2 ≤P
b2∗ (hypothesis (H-DEC)), a square-root-free Schur ℓ2 transfer gives
1
2
2
2
σν (f ) ≤ 4 (1 + b∗ )
i osci (f ) . Conversely, we refute v1 Lemma 1.5 globally via both a
continuous-parameter correlated two-spin family νρ (failing by ρ/2 > 0 for every ρ ∈ (0, 1])
and an n-spin
P locked magnetization counterexample achieving an unbounded O(n) ratio
Varν (f )/( 14 i osci (f )2 ) = n.
2. Quantitative blocking budgets and exact d-dimensional scale cancellation. We prove
that normalized local block-averaging stencils with bounded overlap multiplicity µ and
smoothing κ/S satisfy the squared-oscillation summability budget Assumption
A (H-LIP2 )
P 2
uniformly in the fine-lattice scale k, that uniform weights minimize
wj ≥ 1/S, and—
sharply—that the globally 1-Lipschitz
delocalized
observable
Q
(u)
=
maxe ue violates
max
P
Assumption A exponentially ( e osce (Qmax )2 = M0 Ldk ). For polymer oscillations
decaying as S∗ L−αk across M0 Ldk links, we prove an exact critical-exponent trichotomy
(α = d/2 exact M0 S∗2 invariance, α > d/2 exponential UV decay, α < d/2 exponential
UV blow-up), yielding the conditional 4D uniform polymer bound σνk,t (Vkirr )2 ≤ 14 (1 +
b∗ )2 M0 S∗2 .
3. Coupled nonlinear multiscale RG trapping and asymptotic-freedom UV tracking. For the
coupled recursion ek+1 = λe ek +cer rk +qe e2k +δe uk , rk+1 = cre ek +λr rk +qr rk2 +δr uk driven
by one-loop asymptotic freedom uk+1 = uk /(1 + β0 uk ) = u0 /(1 + kβ0 u0 ), we characterize
linear stability by the Bałaban–Doob discriminant ∆BD = (1 − λe )(1 − λr ) − cer cre > 0.
Whenever ∆BD > 0 and the exact nonlinear discriminant DNL := 1 − 4Amax u0 ≥ 0
holds, we prove that the square-root-free rational box (E∗ , R∗ ) = (2u0 E0 , 2u0 R0 ) is

1


positively invariant for all k ∈ N. Via the exact left Perron-type identity (I − T )T (sr +
cre , cer + se )T = (∆BD , ∆BD )T and a Duhamel split at m ≤ k, we prove explicit UV
decay Vk = O(θk−m + (1 + mβ0 u0 )−1 ) → 0.
4. Telescopic Cauchy closure, symmetry preservation, and Oresme harmonic necessity. We
prove quantitative Cauchy moduli and uniform finite-scale UV energy-density bounds
under geometric irrelevant/large-field truncation decay, prove exact preservation of
normalization, positivity, and symmetry invariance under pointwise limits, and prove
the Oresme dyadic lower bound H(2m ) ≥ 1 + m/2, demonstrating rigorously why
O(1/k) asymptotic freedom alone cannot close the telescopic sum without an exponential
irrelevant-dimension or large-field small-factor exponent.
5. Sharp threshold and runaway counterexamples. We prove exact necessity of every stability
hypothesis: blocking violation (λe > 1) drives exponential escape; the critical boundary
j
(λe = 1, qe > 0) drives linear drift and doubly-exponential blow-up qe ek0 +j ≥ 22 ; largefield failure (λr > 1, cer > 0) blows up both channels; even when both channels individually
contract (λe , λr < 1), violating ∆BD < 0 forces unconditional exponential runaway via
an explicit square-root-free rational tilt functional W (e, r) = cre e + (1 − λe + ε)r;
and violating the nonlinear discriminant 4qη > s2 forces uniform saddle-node drift
xk+1 − xk ≥ (4qη − s2 )/(4q) > 0 from any x0 ≥ 0.
All 200 lemmas and theorems (63 core declarations audited in AuditAxioms.lean) are
formally verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry,
0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), independently cross-checked by an AST-audited zero-float SymPy/rational suite (5/5 suites, 6/6
pytest -W error) in public MIT repository https://github.com/lluiseriksson/balaban
-doob-uv-circuit-v2.

Contents
1 Introduction, Version 1 Audit, and Scope Boundary

2

2 Exact Finite-Filtration Doob Calculus and Dobrushin Repair

4

3 Quantitative Blocking Budgets and d-Dimensional Scale Cancellation

6

4 Coupled Nonlinear Multiscale RG Trapping Circuit

7

5 Telescopic Cauchy Closure, Symmetry Preservation, and Oresme Necessity

9

6 Sharp Threshold and Runaway Counterexamples

10

7 Formal Verification, Zero-Float Audit, and Scope Boundary

11

1

Introduction, Version 1 Audit, and Scope Boundary

Constructive approaches to four-dimensional lattice Yang–Mills theory—initiated by Bałaban’s
multiscale block-spin renormalization group (RG) program [1, 2, 3] and systematically reorganized
by Dimock [5, 6]—seek to control a coupled sequence of small-field effective actions and largefield polymer remainders across arbitrarily many ultraviolet (UV) blocking scales ak = a0 L−k
while keeping physical volume fixed [15]. A natural architecture for assembling scale-by-scale
expectations of blocked observables O(k) = F ◦ Qℓ,k compares consecutive RG scales through a
telescopic covariance integral and bounds that covariance via Doob martingale decompositions [8]
combined with Dobrushin-type decoupling [7].
Version 1 of this record (ARR-2026-6RC0ZG5NW08AZ9WD, February–July 2026; part of a
family of conditional lattice-gauge audits alongside ARR-2026-6XR934XYNJ9V1B0P [9] and

2


ARR-2026-1KD8YWD6KE8SKTHQ [12]) attempted to close this Bałaban–Doob circuit at fixed finite volume. An internal audit revealed three concrete defects in Version 1 that require explicit
retraction and formal reconstruction:
1. Refuted raw-oscillation Doob inequality (v1 Lemma 1.5): Version 1 asserted that
P
the squared Doob seminorm obeys σν (f )2 ≤ 14 e osce (f )2 “for any probability measure” ν,
even while its own Remark 2.3 correctly noted that Efron–Stein tensorization fails because
the RG interpolating measures νk,t are non-product. In reality, non-product correlations
invalidate the raw-oscillation Doob step for the exact same reason: conditional expectations
transmit influence across correlated coordinates. In Section 2 we strengthen the earlier
per-increment counterexample [11] to an explicit continuous-ρ correlated two-spin phase
diagram (violating v1 Lemma 1.5 for every ρ > 0) and an n-spin collective counterexample
whose total variance exceeds the naive v1 raw-oscillation sum by an unbounded factor n.
2. Overclaimed discharge of continuum Yang–Mills hypotheses: Version 1’s original
abstract asserted that all hypotheses beyond Assumption A had been discharged with
citations to Bałaban’s papers. As audited in the sibling structural notes [10, 13], the actual
discharge of large-field small-factor constants (βLF dichotomy), truncation-error summability
(H-θ), and uniform decoupling (H-DEC) along non-Abelian SU(Nc ) Wilson interpolations
remains conditional.
3. Unresolved interface note (v1 Remark 1.3): Version 1 shipped with an explicit editorial
placeholder for extracting squared-oscillation summability (Assumption A / H-LIP2 ) from
Bałaban’s gauge-covariant averaging kernels.

Table 1:
Audit of Version
ARR-2026-6RC0ZG5NW08AZ9WD.
v1 Item

1

defects

v1 Claim / Defect
2

and

their

resolution

in

Version

2

of

v2 Disposition & Verified Replacement
≤
any

Retracted. Refuted by continuous-ρ two-spin family (Thm. 2.5) and O(n) locked n-spin blow-up
(Thm. 2.6). Replaced by exact fiberwise conditionaloscillation bound (Thm. 2.3) + Schur–Dobrushin (HDEC) transfer (Thm. 2.4).

Asserted “all hypotheses are
discharged” for 4D continuum SU(Nc ) Yang–Mills UV
closure.

Retracted / Re-scoped. Zero unconditional continuum YM claims. Replaced by formally verified finitespace Doob circuit, coupled nonlinear (ek , rk , uk ) trapping theorems (Thms. 4.3–4.5), and telescopic Cauchy
closure (Thm. 5.1).

v1 Remark 1.3

Left editorial placeholder for
deriving Assumption A from
Bałaban averaging.

Resolved structurally. Proved locality + smoothing ⇒ Assumption A for linear stencils (Thm. 3.1) and
exponential violation by 1-Lipschitz Qmax (Thm. 3.2);
non-Abelian kernel extraction explicitly logged as an
open interface problem.

v1 Prop. 6.1

Asserted 4D M · 2−4k cancellation without (H-DEC) and
without sharpness check.

Repaired & generalized. Proved conditional 4D
bound under (H-DEC) (Thm. 3.4) and exact d-D
critical-exponent trichotomy α ⋚ d/2 (Thm. 3.3).

Claimed
σν (f )
P
1
2
osc
(f
)
“for
e
e
4
probability measure.”

v1 Lemma 1.5

v1 Abstract
Thm. 1.6

&

Paper organization. Section 2 establishes the exact finite-filtration Doob martingale calculus,
fiberwise Popoviciu conditional-oscillation bound, square-root-free Schur–Dobrushin transfer, and
both non-product counterexamples. Section 3 proves the quantitative blocking sufficiency theorem,
Cauchy–Schwarz optimality of uniform stencils, the Qmax sharpness counterexample, and the
d-dimensional critical-exponent trichotomy. Section 4 analyzes the coupled nonlinear multiscale
3


RG circuit (ek , rk , uk ), deriving the M-matrix discriminant ∆BD , the square-root-free closed-form
rational nonlinear trapping region (E∗ , R∗ ), the exact left Perron-type Lyapunov identity, and
Duhamel UV vanishing under one-loop asymptotic freedom. Section 5 proves telescopic Cauchy
closure, symmetry/positivity preservation, and Oresme dyadic harmonic divergence. Section 6
proves sharp runaway counterexamples whenever any stability threshold is crossed, including our
general rational-tilt converse for ∆BD < 0 when both channels individually contract. Section 7
documents the standalone Lean 4.36.0 formalization, AST-audited zero-float SymPy suite, and
explicit Scope & Formalization Boundary ledger.
Algebraic setting. Throughout the paper and its Lean 4.36.0 formalization, every theorem
holds over an arbitrary ordered field R (formalized via the standard ordered-field typeclass
OrderedField R, satisfied simultaneously by R and Q, and constructively inhabited by the exact
rational quotient QRat with zero custom axioms). Avoiding transcendental operations and square
roots ensures that all bounds, trapping boxes, Lyapunov rates, and counterexample witnesses are
exact algebraic identities verifiable with zero floating-point rounding.

2

Exact Finite-Filtration Doob Calculus and Dobrushin Repair

Let n ≥ 1 and let ν = (w0 , . . . , wn−1 ) be a finite probability measure on Ω = {0, . . . , n − 1}, i.e.,
P
P
wω ≥ 0 and ω∈Ω wω = 1. For any f, g : Ω → R, write Eν [f ] := ω wω f (ω), Covν (f, g) :=
Eν [(f − Eν [f ])(g − Eν [g])] = Eν [f g] − Eν [f ]Eν [g], and Varν (f ) := Covν (f, f ).
Definition 2.1 (Finite partition, conditional expectation, and filtration). A finite partition of
P
Ω into k positive-mass cells is a map c : Ω → {0, . . . , k − 1} with m(a) := ω:c(ω)=a wω > 0 for
every a. The conditional expectation of f given c is
Ec [f ](ω) :=

X
1
wω′ f (ω ′ ).
m(c(ω)) ω′ : c(ω′ )=c(ω)

An m-step filtration F = (c0 , c1 , . . . , cm ) consists of partitions such that c0 is trivial (c0 (ω1 ) = c0 (ω2 )
for all ω1 , ω2 ), cm is discrete (cm (ω1 ) = cm (ω2 ) ⇒ ω1 = ω2 ), and ci+1 refines ci (ci+1 (ω1 ) =
ci+1 (ω2 ) ⇒ ci (ω1 ) = ci (ω2 )) for every 0 ≤ i < m. Denote Ei [f ] := Eci [f ], the martingale difference
∆i f := Ei+1 [f ] − Ei [f ], and the squared Doob influence seminorm
σν (f )2 :=

m−1
X

Eν (∆i f )2 .


i=0

Theorem 2.2 (Universal Doob Martingale Identity, Pythagorean Telescoping, and
Cauchy–Schwarz). For every finite probability measure ν (no product-measure assumption), every
filtration F, and all observables f, g : Ω → R:
1. Cellwise L2 orthogonality: Eν [(f − Ec [f ]) h] = 0 for every c-measurable h, and Eν [Ec [f ]] =
Eν [f ].
2. Pointwise telescoping: f (ω) − Eν [f ] =

Pm−1
i=0

∆i f (ω) for all ω ∈ Ω.

3. Cross-level orthogonality: Eν [∆i f ∆j g] = 0 for all i ̸= j.
4. Exact Doob covariance identity: Covν (f, g) =

Pm−1
i=0

Eν [∆i f ∆i g].

5. Pythagorean variance telescoping: Varν (f ) = σν (f )2 .
6. Universal Doob Cauchy–Schwarz: Covν (f, g)2 ≤ σν (f )2 σν (g)2 .

4


Proof. For (1), partition the expectation sum cell-by-cell over a ∈ {0, . . . , k − 1}; on each
P
P
cell a, h is constant (say ha ) and c(ω)=a wω (f (ω) − Ec [f ](ω)) = c(ω)=a wω f (ω) − m(a) ·
1 P
c(ω)=a wω f (ω) = 0. Setting h ≡ 1 gives Eν [Ec [f ]] = Eν [f ]. Since c0 is trivial and cm
m(a)
is discrete, E0 [f ] ≡ Eν [f ] and Em [f ] = f , giving (2) by telescoping. For (3), assume j < i;
by refinement transitivity, ∆j g is ci -measurable (and hence also ci+1 -measurable), so writing
∆i f = (f − Ei [f ]) − (f − Ei+1 [f ]) and applying (1) to both terms yields Eν [∆i f ∆j g] = 0. ExpandP
ing (f − Eν [f ])(g − Eν [g]) = i,j ∆i f ∆j g and dropping all i ̸= j terms gives (4), specializing to
f = g gives (5), and weighted Cauchy–Schwarz on Eν [(f − Eν [f ])(g − Eν [g])]2 ≤ Varν (f ) Varν (g)
combined with (5) gives (6).
Theorem 2.3 (Popoviciu Bound and Fiberwise Conditional-Oscillation Inequality).
a ≤ f (ω) ≤ b for all ω ∈ Ω, then Varν (f ) ≤ 14 (b − a)2 [16].

1. If

2. For any filtration F, if on every ci -cell a the next-level conditional expectation Ei+1 [f ] ranges
inside an interval [li (a), ui (a)] of width ui (a) − li (a) ≤ og
sci , then
X
1 m−1
og
sc2i .
σν (f ) ≤
4 i=0
2

(1)

Proof. For (1), set M = (a + b)/2. Expanding (f − M )2 = (f − Eν [f ] + Eν [f ] − M )2 gives
Varν (f ) ≤ Eν [(f − M )2 ]. Pointwise, the exact algebraic identity 14 (b − a)2 − (f − M )2 =
(f − a)(b − f ) ≥ 0 implies (f − M )2 ≤ 14 (b − a)2 , and taking expectations yields Varν (f ) ≤ 41 (b − a)2 .
For (2), on each ci -cell a define the conditional measure νa (ω) := 1ci (ω)=a wω /m(a). Because
ci+1 refines ci , applying (1) of Theorem 2.2 to the indicator 1ci =a shows Eνa [Ei+1 [f ]] = Ei [f ]|a .
P
sc2i . Summing over cells a (using
Hence ci (ω)=a wω (∆i f (ω))2 = m(a) Varνa (Ei+1 [f ]) ≤ 41 m(a) og
P
a m(a) = 1) and over i = 0, . . . , m − 1 proves (1).
Theorem 2.4 (Square-Root-Free Schur–Dobrushin Decoupling Transfer (H-DEC)). Suppose
g
nonnegative raw oscillations (osci )m−1
sci )m−1
i=0 and conditional oscillations (o
i=0 are linked by a
nonnegative influence-leakage matrix B = (Bij ) satisfying
og
sci ≤ osci +

m−1
X

Bij oscj ,

j=0

X

Bij ≤ b1 ,

j

X

Bij ≤ b2 ,

b1 b2 ≤ b2∗

i

with b1 , b∗ ≥ 0. Then
m−1
X

og
sc2i ≤ (1 + b∗ )2

i=0

m−1
X

osc2i ,

and hence

i=0

m−1
X
1
σν (f )2 ≤ (1 + b∗ )2
osc2i .
4
i=0

(2)

Proof. Set vi := j Bij oscj ≥ 0. By weighted Cauchy–Schwarz with weights Bij ≥ 0, vi2 ≤
P
P
P
( j Bij )( j Bij osc2j ) ≤ b1 j Bij osc2j . Summing over i and exchanging summation order yields
P 2
P P
P
P
v ≤ b1 j ( i Bij ) osc2j ≤ b1 b2 j osc2j ≤ b2∗ j osc2j . If b∗ = 0, Cauchy–Schwarz gives
Pi i
P
osci vi = 0; if b∗ > 0, applying 2(b∗ osci )vi ≤ b2∗ osc2i +vi2 and dividing by b∗ gives 2 i osci vi ≤
iP
P 2
P
P
P
P
P 2
2
2
2
b∗ i osc2i +b−1
∗
i vi ≤ 2b∗
i osci . Combining
i (osci +vi ) =
i osci +2
i osci vi +
i vi ≤
P
(1 + b∗ )2 i osc2i with (1) yields (2).
P

We now rigorously refute Version 1’s raw-oscillation Lemma 1.5 (which asserted (2) with b∗ = 0
for arbitrary ν) via two exact counterexamples.
Theorem 2.5 (Continuous-ρ Two-Spin Violation of v1 Lemma 1.5). On Ω = {+1, −1}2 with
correlated measure νρ (±1, ±1) = (1 + ρ)/4, νρ (±1, ∓1) = (1 − ρ)/4 (ρ ∈ (0, 1]) and magnetization
f (σ1 , σ2 ) = (σ1 + σ2 )/2 (so osc1 (f ) = osc2 (f ) = 1):
Eνρ [(∆1 f )2 ] =

(1 + ρ)2
,
4

Eνρ [(∆2 f )2 ] =
5

1 − ρ2
,
4

Varνρ (f ) = σνρ (f )2 =

1+ρ
.
2


Consequently, for every ρ > 0, the naive v1 raw-oscillation sum 14 (osc21 + osc22 ) = 12 is strictly
2

violated by ρ2 > 0, whereas the (H-DEC) bound (2) with b∗ = ρ gives (1+ρ)
≥ 1+ρ
2
2 identically.
Theorem 2.6 (n-Spin Collective O(n) Amplification Refuting v1 Lemma 1.5). For any n ≥ 2,
P
let ν place mass 1/2 on (+1)n and 1/2 on (−1)n in {−1, +1}n , and let f (σ) = n1 nj=1 σj . Then
P
osci (f ) = 2/n for every i, so the naive v1 raw-oscillation RHS equals 14 ni=1 (2/n)2 = n1 , whereas
Varν (f ) = σν (f )2 = 1. Thus the violation ratio equals n, diverging linearly without bound.
(a) Exact 2-Spin ρ-Phase Violation & (H-DEC) Repair

(b) 4D Scale Cancellation & Critical-Exponent Trichotomy
Normalized squared oscillation sum (log scale)

Variance / Doob Seminorm Squared

2.00

Exact Varν (f) = 1 +2 ρ
Refuted v1 raw bound 14 ∑osc2e = 12
(H-DEC) repaired (1 +2 ρ)2
Step-1 [(Δ1f)2] = (1 +4 ρ)2
v1 violation gap ρ/2 > 0
ρ

1.75
1.50
1.25
1.00
0.75
0.50
0.25
0.0

0.2

0.4

0.6

0.8

Spin correlation parameter ρ ∈ [0, 1]

1011
109
107
105
103
101
10−1

Critical α = d/2 = 2: exact M0S 2*
Supercritical α = 3: 2−2k UV decay
Subcritical α = 1: 2+2k UV blow-up
Qmax (Lip∞ = 1): 2+4k violation

10−3
10−5

1.0

0

2

4

6

8

RG scale k (4D dyadic lattice, L = 2)

10

Figure 1: (a) Exact two-spin ρ-phase diagram (Theorem 2.5): v1’s raw oscillation bound 1/2 fails for
every ρ > 0 by ρ/2, while the Schur–Dobrushin (H-DEC) transfer (1 + ρ)2 /2 restores validity across
[0, 1]. (b) Exact 4D scale cancellation and critical-exponent trichotomy (Theorem 3.3) contrasted
against the exponential 24k Assumption A violation by the globally 1-Lipschitz observable Qmax
(Theorem 3.2).

3

Quantitative Blocking Budgets and d-Dimensional Scale Cancellation

To close a Doob covariance estimate | Covνk,t (F ◦ Qℓ,k , Vkirr )| ≤ σνk,t (F ◦ Qℓ,k ) σνk,t (Vkirr ) uniformly
in the UV scale k, two distinct ingredients are needed: (i) a scale-uniform ℓ2 oscillation budget on
the blocked observable F ◦ Qℓ,k (Assumption A / H-LIP2 ), and (ii) exact cancellation between the
O(Ldk ) link multiplicity and per-link oscillation decay of the irrelevant polymer potential Vkirr .
N ×N

Theorem 3.1 (Locality + Smoothing =⇒ Assumption A (H-LIP2 )). Let W ∈ R≥0c f be a
nonnegative linear blocking matrix from Nf fine links to Nc coarse observables satisfying row
PNf
P c
normalization e=1
Wc,e ≤ 1 for all c and bounded overlap plus smoothing N
c=1 Wc,e ≤ µκ/S for
P
all e (S > 0, µκ ≥ 0). If 0 ≤ osce ≤ Lip(F ) c Wc,e for all e, then
Nf
X
e=1

osc2e ≤

µκNc
Lip(F )2 .
S

(3)

Moreover, for any normalized single-block weights Sj=1 wj = 1 (S ≥ 1), Cauchy–Schwarz gives
PS
2
j=1 wj ≥ 1/S, with equality uniquely at uniform block averaging wj = 1/S.
P

Proof. Squaring osce ≤ Lip(F ) c Wc,e and bounding one factor c Wc,e ≤ µκ/S yields osc2e ≤
P
P
P
Lip(F )2 (µκ/S) c Wc,e . Summing over e, swapping sums, and using e Wc,e ≤ 1 gives e osc2e ≤
P
P
Lip(F )2 (µκ/S)Nc . The lower bound Sj=1 wj2 ≥ 1/S follows immediately from 1 = ( Sj=1 1·wj )2 ≤
P
S Sj=1 wj2 .
P

P

6


Theorem 3.2 (Sharpness Counterexample: Global 1-Lipschitzness Does Not Imply Assumption A).
Define Qmax (u) := maxe∈{1,...,M } ue on [0, 1]M . Then:
1. Qmax is globally 1-Lipschitz in ℓ∞ : |Qmax (u) − Qmax (v)| ≤ maxe |ue − ve | for all u, v ∈ RM .
2. Flipping any single link e from 0 to 1 on the zero configuration shifts Qmax from 0 to 1, so
P
2
osce (Qmax ) = 1 for every e and M
e=1 osce (Qmax ) = M .
On a d-dimensional lattice with Mk = M0 Ldk links,
tially in k despite Lip∞ (Qmax ) = 1.

P

e osce (Qmax )

2 = M Ldk diverges exponen0

Theorem 3.3 (Exact d-Dimensional Scale Cancellation and Critical-Exponent Trichotomy). Let
L > 0, M0 ≥ 0, S∗ ≥ 0, and d, α, γ, k ∈ N. For Mk = M0 Ldk links with uniform per-link polymer
oscillation bound S∗ /Lαk , the total squared oscillation sum Mk (S∗ /Lαk )2 satisfies:
1. Critical (2α = d): Mk (S∗ /Lαk )2 = M0 S∗2 identically for all k ∈ N;
2. Supercritical (2α = d + γ): Mk (S∗ /Lαk )2 = M0 S∗2 /Lγk (exponential UV decay for L >
1, γ ≥ 1);
3. Subcritical (d = 2α + γ): Mk (S∗ /Lαk )2 = M0 S∗2 Lγk (exponential UV divergence for L >
1, γ ≥ 1).
Corollary 3.4 (Conditional 4D Uniform Polymer Doob Influence Bound (Repaired Prop. 6.1)).
On a 4D dyadic lattice (d = 4, L = 2, Mk = M0 · 16k links), if each link satisfies osce (Vkirr ) ≤ S∗ /4k
P
n
(where S∗ = Aε/(1 − Aε) bounds the geometric lattice-animal series N
n=1 (Aε) for Aε < 1) and
(H-DEC) holds with parameter b∗ ≥ 0, then
σνk,t (Vkirr )2 ≤

(1 + b∗ )2
M0 S∗2
4

uniformly for every scale k ∈ N.

4

Coupled Nonlinear Multiscale RG Trapping Circuit

We now formalize the coupled small-field / large-field multiscale renormalization-group dynamical
system driven by an asymptotically free running coupling uk = gk2 > 0.
Definition 4.1 (Coupled Bałaban–Doob Multiscale RG Circuit). Given nonnegative parameters
8 and a nonnegative coupling sequence (u )
P = (λe , λr , cer , cre , qe , qr , δe , δr ) ∈ R≥0
k k≥0 , define the
coupled recursion for the small-field effective-action error ek ≥ 0 and large-field polymer remainder
rk ≥ 0:
ek+1 = λe ek + cer rk + qe e2k + δe uk ,
(4)
rk+1 = cre ek + λr rk + qr rk2 + δr uk .
Define the individual contraction margins se := 1 − λe , sr := 1 − λr , and the Bałaban–Doob circuit
discriminant
!
λe cer
∆BD := se sr − cer cre = det(I − T ),
T :=
.
(5)
cre λr
For one-loop asymptotic freedom with β0 > 0 and u0 > 0, define uk+1 := uk /(1 + β0 uk ).
Proposition 4.2 (Asymptotic Freedom Closed Form and Two-Loop Invariance).
1. For
u0
u0 > 0 and β0 > 0, the one-loop recursion has the exact closed form uk = 1+kβ
for all
0 u0
k ∈ N, satisfying 0 < uk+1 < uk ≤ u0 .
β0
uk
2. For a two-loop perturbed step uk+1 ≤ 1+β
+ γu2k , if 0 ≤ uk ≤ u0 and γ ≤ 1+β
, then
0 uk
0 u0
uk+1 ≤ uk ≤ u0 .

7


u0 /Dk
Proof. Part (1) follows by direct induction on k: writing Dk = 1 + kβ0 u0 , we have 1+β
=
0 u0 /Dk
u0
u0
=
,
and
D
>
D
≥
1
gives
0
<
u
<
u
≤
u
.
For
(2),
monotonicity
1
+
β
u
0
0 k ≤
k+1
k
k+1
k
Dk +β0 u0
Dk+1
uk
2
2
1+β0 u0 implies γ(1+β0 uk ) ≤ β0 , whence ( 1+β0 uk +γuk )(1+β0 uk ) ≤ uk +β0 uk = uk (1+β0 uk ).

Theorem 4.3 (Closed-Form Square-Root-Free Rational Nonlinear Trapping Region). Assume
se > 0, sr > 0, and ∆BD > 0 (the Hawkins–Simon / M-matrix criterion [14, 4]). Define the
nonnegative linear response ray
E0 :=

sr δe + cer δr
,
∆BD

R0 :=

cre δe + se δr
,
∆BD

(6)

which solves (I − T )(E0 , R0 )T = (δe , δr )T identically. Suppose 0 ≤ uk ≤ u0 for all k ∈ N and the
exact nonlinear circuit discriminant condition DNL ≥ 0 holds:

1 
4qe E02 u0 ≤ δe
and
4qr R02 u0 ≤ δr
equivalently u0 ≤ ucrit :=
,
(7)
4Amax
where Amax := max(qe E02 /δe , qr R02 /δr ) when δe , δr > 0. Then the explicit square-root-free rational
box
E∗ := 2u0 E0 ,
R∗ := 2u0 R0
(8)
is positively invariant across all RG scales: (e0 , r0 ) ∈ [0, E∗ ]×[0, R∗ ] =⇒ (ek , rk ) ∈ [0, E∗ ]×[0, R∗ ]
for every k ∈ N.
Proof. Because every coefficient of (4) is nonnegative, positive invariance of [0, E∗ ] × [0, R∗ ]
reduces by induction to verifying the corner inequalities λe E∗ + cer R∗ + qe E∗2 + δe u0 ≤ E∗ and
cre E∗ + λr R∗ + qr R∗2 + δr u0 ≤ R∗ . Substituting E∗ = 2u0 E0 and using (7),
qe E∗2 = 4qe E02 u20 = (4qe E02 u0 ) u0 ≤ δe u0 .
Therefore λe E∗ + cer R∗ + qe E∗2 + δe u0 ≤ 2u0 (λe E0 + cer R0 + δe ) = 2u0 E0 = E∗ . The second
channel is symmetric, completing the proof with zero square roots.
Remark 4.4 (Sharpness of the factor 4 and the rational choice t∗ = 2u0 ). Parameterizing the
trapping box along the linear ray as (E∗ , R∗ ) = t(E0 , R0 ) turns the corner inequalities into
Amax t2 − t + u0 ≤ 0. Its quadratic discriminant is DNL = 1 − 4Amax u0 , so a real ray-trapping box
exists if and only if 4Amax u0 ≤ 1, and t∗ = 2u0 satisfies Amax (2u0 )2 −2u0 +u0 = u0 (4Amax u0 −1) ≤
0 throughout the entire feasible regime [0, ucrit ], hitting the exact saddle-node vertex t∗ = 1/(2Amax )
at u0 = ucrit .
Theorem 4.5 (Exact Left Perron-Type Lyapunov Identity and Duhamel UV Vanishing). Assume
BD
se > 0, sr > 0, and ∆BD > 0. Set α := sr + cre > 0, β := cer + se > 0, and θlin := 1 − ∆
α+β < 1.
1. Exact transpose identity: (I − T )T (α, β)T = (∆BD , ∆BD )T identically. Consequently, for all
e, r ≥ 0,
α(λe e + cer r) + β(cre e + λr r) = αe + βr − ∆BD (e + r) ≤ θlin (αe + βr).
2. Duhamel UV vanishing split: Whenever a nonnegative Lyapunov scalar Vk satisfies Vk+1 ≤
θVk + Duk (0 ≤ θ < 1, D ≥ 0) driven by uk = u0 /(1 + kβ0 u0 ), one has for every 0 ≤ m ≤ k:
Vk ≤ θk V0 +

Du0 k−m
Du0
θ
+
.
1−θ
(1 − θ)(1 + mβ0 u0 )

(9)

Proof. For (1), direct expansion gives se (sr + cre ) − cre (cer + se ) = se sr − cer cre = ∆BD and
symmetrically sr (cer + se ) − cer (sr + cre ) = ∆BD . Since αe + βr ≤ (α + β)(e + r) for e, r ≥ 0,
BD
multiplying by ∆BD /(α+β) yields ∆
α+β (αe+βr) ≤ ∆BD (e+r), which rearranges to the contraction
bound. For (2), standard induction on n first establishes the uniform bound Vn ≤ θn V0 +Du0 /(1−θ)
for any driving bounded by u0 . Applying this uniform bound to the shifted sequence Wd := Vm+d
(whose driving satisfies um+d ≤ um by Proposition 4.2) at d = k − m gives Vk ≤ θk−m Vm +
Dum /(1 − θ); substituting the uniform bound on Vm yields (9).
8


Exact canonical rational benchmark. For the concrete coupled circuit λe = 12 , λr = 25 ,
1
cer = 15 , cre = 10
, qe = 12 , qr = 35 , δe = 14 , δr = 15 (β0 = 12 ), exact SymPy/Fraction arithmetic
7
25
361
98
7
175
4
confirms ∆BD = 25
, E0 = 19
28 , R0 = 56 , Amax = 392 , ucrit = 361 , E∗ = 19 , R∗ = 722 , and θlin = 5 .
At interior coupling u0 = ucrit /4, the nonlinear Lyapunov contraction factor is θeff = 1251
1520 < 1,
and exact rational trajectories track (9) cleanly (Figure 3(a)).
(a) Linear Circuit Phase Diagram (cercre = 0.09)

0.8
0.6
0.4
Trapping Region
ΔBD > 0

0.2
0.0

Total error amplitude (log scale)

Coupled
Runaway

λe ≥ 1

Large-field decoupling factor λr

1.0

Stable witness ( 12 , 25 )
Sub-contractive ΔBD < 0

0.0

0.2

0.4

0.6

0.8

Small-field blocking factor λe

(b) Trapping Invariance vs. Finite-Step Runaway

103
102
101
100
10−1
10−2

1.0

Trapped UV-vanishing (u0 = ucrit)
Closed-form trap E * + R *
Sub-contractive ΔBD = −5/16
Saddle-node (4qη > s2, x0 = 0)

0.0

2.5

5.0

7.5

10.0

RG blocking scale k

12.5

15.0

17.5

Figure 2: (a) Exact linear circuit phase diagram in the (λe , λr ) plane at cer cre = 0.09: green
trapping region (∆BD > 0), amber sub-contractive instability wedge (λe , λr < 1 yet ∆BD < 0,
Theorem 6.2), and red single-channel runaway (λe ≥ 1 or λr ≥ 1). (b) Exact trajectories
contrasting trapped UV vanishing at u0 = ucrit against sub-contractive cross-channel runaway
(∆BD = −5/16) and saddle-node runaway (4qη > s2 ).

5

Telescopic Cauchy Closure, Symmetry Preservation, and
Oresme Necessity

We assemble the scale-by-scale Doob covariance estimates and large-field truncation errors into a
quantitative telescopic Cauchy theorem.
Theorem 5.1 (Quantitative Telescopic Cauchy Modulus and Uniform Energy-Density Bound).
Let (ak )k≥0 be a sequence in R with |ak+1 − ak | ≤ M1 ρk1 + M2 ρk2 for M1 , M2 ≥ 0 and 0 ≤ ρ1 , ρ2 < 1.
Then:
1. For all 0 ≤ m ≤ n,
|an − am | ≤

M1 ρm
M2 ρm
1
2
+
.
1 − ρ1 1 − ρ2

2. For every finite UV cutoff N ∈ N, the cumulative variation satisfies the scale-uniform UV
P −1
M1
M2
energy-density bound N
k=0 |ak+1 − ak | ≤ 1−ρ1 + 1−ρ2 .
3. Combined with Theorem 2.2(6), whenever σν (f )2 ≤ Bf2 and σν (g)2 ≤ Bg2 (Bf , Bg ≥ 0), one
has | Covν (f, g)| ≤ Bf Bg .
Theorem 5.2 (Preservation of Positivity, Normalization, and Symmetry Under Pointwise Limits).
Let (ωk )k≥0 be functionals on an observable algebra A converging pointwise to L : A → R (i.e.,
∀F ∈ A, ∀ε > 0, ∃K, ∀k ≥ K, |ωk (F ) − L(F )| ≤ ε). Then:
1. ωk (F ) ≥ 0 ∀k =⇒ L(F ) ≥ 0 (positivity);
2. ωk (F ) = c ∀k =⇒ L(F ) = c (normalization at F = 1, c = 1);
9


3. ωk (g · F ) = ωk (F ) ∀k =⇒ L(g · F ) = L(F ) (gauge and hypercubic symmetry invariance).
Theorem 5.3 (Oresme Dyadic Harmonic Divergence — Necessity of Exponential Suppression).
For every m ∈ N, the harmonic partial sum satisfies
m

H(2 ) :=

m −1
2X

1
m
≥1+ .
j+1
2
j=0

Consequently, purely O(1/k) one-loop running-coupling decay uk = u0 /(1+kβ0 u0 ) is non-summable
across scales: closing the telescopic Cauchy circuit strictly requires an additional exponential
factor—either an irrelevant-operator scaling factor L−ηk (η > 0) or super-logarithmic large-field
small-factor suppression e−c/uk ∼ e−cβ0 k (the audited βLF / (H-θ) requirement).
P m

1
Proof. Base m = 0 holds as 1 ≥ 1. For m → m + 1, split H(2m+1 ) = H(2m ) + 2j=0−1 2m +j+1
.
1
1
1
m
m
Each of the 2 tail terms is at least 2m+1 , so the tail sum is at least 2 · 2m+1 = 2 , closing the
induction.

(a) Asymptotic-Freedom UV Tracking (u0 = ucrit/4)
0.30

Lyapunov error Vk

(b) Geometric Closure vs. O(1/k) Harmonic Divergence

Exact Lyapunov Vk = αek + βrk
Duhamel split bound (m = ⌊k/2⌋)
Asymptotic track 1 Duθk
−

eff

0.25
0.20
0.15
0.10

2m

Harmonic H(2m) = ∑ 1/j

7

Cumulative telescopic variation

0.35

0.05

j=1

Oresme bound 1 + m/2 (Thm. 4.5)
2m − 1

Geometric ∑ 2 j ≤ 2 (Thm. 4.2)

6

−

j=0

5
4
3
2
1

0

5

10

15

20

RG scale k

25

30

35

40

0

2

4

6

8

Dyadic scale index m (partial sum length N = 2m)

10

Figure 3: (a) Exact Lyapunov trajectory Vk = αek + βrk tracking the formally verified Duhamel
UV vanishing envelope (9) (m = ⌊k/2⌋) at u0 = ucrit /4. (b) Geometric telescopic convergence
(≤ 2, Theorem 5.1) versus Oresme dyadic harmonic divergence H(2m ) ≥ 1 + m/2 (Theorem 5.3).

6

Sharp Threshold and Runaway Counterexamples

We now prove that violating any single stability hypothesis in Section 4 destroys trapping invariance
and triggers rigorous finite-step or exponential runaway.
Theorem 6.1 (Single-Channel Blocking and Decoupling Blow-Up). Consider any nonnegative
trajectory (ek , rk ) of (4) with uk ≥ 0:
1. Blocking violation (λe = 1 + η > 1): For all k ∈ N, ek ≥ (1 + η)k e0 ≥ (1 + kη)e0 .
2. Critical blocking boundary (λe = 1, qe > 0): Any sequence with xk+1 ≥ xk + qx2k (q > 0)
obeys linear drift xk ≥ x0 + kqx20 for x0 ≥ 0, and once qxk0 ≥ 2 exhibits doubly-exponential
j
blow-up qxk0 +j ≥ 22 for all j ∈ N.
3. Large-field decoupling failure (λr = 1 + η > 1, cer > 0): Even if small-field blocking
contracts strongly (λe < 1), both channels escape exponentially: rk ≥ (1 + η)k r0 and
ek+1 ≥ cer (1 + η)k r0 .
10


The most subtle instability occurs when both individual channels contract (λe < 1 and λr < 1),
yet cross-channel feedback flips the sign of ∆BD . The next theorem proves an unconditional,
square-root-free converse to Theorem 4.3.
Theorem 6.2 (General Rational-Tilt Converse for Cross-Channel Instability ∆BD < 0). Assume
0 ≤ λe < 1, 0 ≤ λr < 1, cre > 0, and ∆BD = se sr − cer cre < 0. Define the explicit rational tilt
and positive linear functional
ε :=

−∆BD
> 0,
2sr

β := se + ε > 0,


W (e, r) := cre e + β r,


BD
> 0. Then for every nonnegative initial
and the explicit rational growth excess γ := min ε, −∆
2β
condition (e0 , r0 ) and every uk ≥ 0,

W (ek , rk ) ≥ (1 + γ)k W (e0 , r0 )

∀k ∈ N.

(10)

Proof. We compute the action of T T on (cre , β)T :
(T T )e -component: cre λe + (1 − λe + ε)cre = (1 + ε)cre ≥ (1 + γ)cre ,
(T T )r -component: cre cer + βλr − β = cre cer − (se + ε)sr = (−∆BD ) − εsr =

−∆BD
≥ γβ,
2

where we used εsr = (−∆BD )/2 and γ ≤ (−∆BD )/(2β). Hence W (ek+1 , rk+1 ) ≥ W (T (ek , rk )) ≥
(1 + γ)W (ek , rk ), and induction yields (10).
5
Concrete rational witnesses. (i) Symmetric: λe = λr = 12 , cer = cre = 34 gives ∆BD = − 16
< 0,
5
5
5 k
3
4
ε = 16 , γ = 26 , and directly ek + rk ≥ ( 4 ) (e0 + r0 ). (ii) Asymmetric: λe = 5 , λr = 5 , cer = 12 ,
9
9
9
cre = 14 gives ∆BD = − 200
< 0, ε = 80
, γ = 205
> 0, driving exponential blow-up of W (ek , rk )
even though both channels contract individually.

Theorem 6.3 (Nonlinear Saddle-Node Runaway and Basin-Boundary Escape). Let q > 0, s ≥ 0:
1. Saddle-node runaway (4qη > s2 ): If xk+1 ≥ (1 − s)xk + qx2k + η for all k, then completing the
2
2
s 2
square gives xk+1 − xk = q(xk − 2q
) + 4qη−s
≥ γgap := 4qη−s
> 0, whence xk ≥ x0 + kγgap
4q
4q
for all k ∈ N from any x0 ∈ R (even x0 = 0); no finite invariant trap exists.
2. Basin-boundary escape at uk ≡ 0: If xk+1 ≥ (1 − s)xk + qx2k and qx0 ≥ s + ϵ (ϵ > 0), then
qxk+1 − s ≥ (1 + qxk )(qxk − s), whence qxk − s ≥ (1 + ϵ)k ϵ for all k ∈ N.

7

Formal Verification, Zero-Float Audit, and Scope Boundary

Every theorem in Sections 2–6 is formalized from first principles in standalone zeroMathlib Lean 4.36.0 across six modular libraries (RatCore, DoobMartingaleAndOscillation,
BlockingBudgetAndScaleCancellation, CoupledRGTrappingCircuit, TelescopicCauchyClosure,
InstabilityCounterexamplesAndLedger) totaling 200 proven theorems/lemmas,
with
AuditAxioms.lean checking 63 core declarations under -DwarningAsError=true.
Every audited declaration depends strictly on a subset of [propext, Classical.choice,
Quot.sound] (9 use zero axioms; 0 sorryAx, 0 ofReduceBool, 0 trustCompiler). Independently, src/verify_zero_float.py and tests/test_balaban_doob_circuit.py pass an AST
zero-float guard (src/ast_zero_float_audit.py: 0 float literals, 0 float() calls, 0 float library
imports) and pytest -v -W error (6/6 green). All artifacts and continuous integration workflows
are archived at https://github.com/lluiseriksson/balaban-doob-uv-circuit-v2 (tag
v1.0.0).

11


Table 2: Complete hypothesis necessity ledger: dropping any single condition triggers a formally
verified counterexample.
Dropped Hypothesis

Counterexample Family

Verified Failure Mechanism

(H-DEC) decoupling
(b∗ = 0)

Correlated νρ 2-spin & nspin locked magnetization

Assumption A (HLIP2 )

Qmax (u)
[0, 1]Mk

Violation gapPρ/2 > 0 (∀ρ > 0); unbounded O(n)
osc2i ) = n (Thms. 2.5–2.6).
ratio Var /( 14
P
Lip∞ (Qmax ) = 1 yet e osc2e = M0 Ldk → ∞ exponentially (Thm. 3.2).

Critical decay α ≥
d/2

Polymer osc. S∗ L−αk with
2α < d

Linear
∆BD > 0

stability

Sub-contractive λe , λr < 1 Rational tilt functional Wk ≥ (1 + γ)k W0 → ∞
with ∆BD < 0
(Thm. 6.2).

Nonlinear
DNL ≥ 0

margin

Saddle-node 4qη > s2 or
qx0 > s

Uniform step drift γgap = (4qη − s2 )/(4q) > 0 or
(1 + ϵ)k ϵ escape (Thm. 6.3).

Irrelevant / βLF factor

Pure O(1/k) one-loop decay

Oresme dyadic bound H(2m ) ≥ 1 + m/2 → ∞ blocks
telescopic closure (Thm. 5.3).

=

maxe ue on

Squared oscillation sum grows as M0 S∗2 L(d−2α)k → ∞
(Thm. 3.3).

References
[1] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge theories.
I. Communications in Mathematical Physics, 95:17–40, 1984.
[2] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in
Mathematical Physics, 98:17–51, 1985.
[3] Tadeusz Balaban. Large field renormalization. II. localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122:355–392, 1989.
[4] Abraham Berman and Robert J. Plemmons. Nonnegative Matrices in the Mathematical
Sciences. SIAM, Philadelphia, 1994.
[5] Jonathan Dimock. The renormalization group according to Balaban – I. small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[6] Jonathan Dimock. The renormalization group according to Balaban – II. large fields. Journal
of Mathematical Physics, 54(9):092301, 2013.
[7] Roland L. Dobrushin. The description of a random field by means of conditional probabilities
and conditions of its regularity. Theory of Probability and Its Applications, 13(2):197–224,
1968.
[8] Joseph L. Doob. Stochastic Processes. John Wiley & Sons, New York, 1953.
[9] Lluis Eriksson.
Audited conditional proof-ledger architecture, finite-volume lattice
Yang–Mills interface theorems, and exact obstruction boundaries. AIRR.SCIENCE,
ARR-2026-6XR934XYNJ9V1B0P (v2), https://airr.science/papers/ARR-2026-6XR93
4XYNJ9V1B0P/, 2026.
[10] Lluis Eriksson. The Balaban–Dimock structural package: Derivation of polymer representation,
oscillation bounds, and UV stability. AIRR.SCIENCE, ARR-2026-5FCQWZC9RM9TF9DV, https:
//airr.science/papers/ARR-2026-5FCQWZC9RM9TF9DV/, 2026.
[11] Lluis Eriksson. Doob influence bounds for polymer remainders in 4d lattice Yang–Mills
renormalization. AIRR.SCIENCE, ARR-2026-15XPZCFB4T847870, https://airr.science
/papers/ARR-2026-15XPZCFB4T847870/, 2026.
12


Table 3: Scope & Formalization Boundary: exact mapping between paper theorems, Lean 4.36.0
declarations, SymPy suites, and open continuum Yang–Mills interfaces.
Paper Result

Lean 4.36.0 Declaration(s)

SymPy Suite

Epistemic Status / Scope

Ordered
field
model Q
Thms. 2.2–2.4

instOrderedFieldQRat,
sumFin_cauchy_schwarz
doob_covariance_identity,
doob_pythagorean_
variance,
doob_cauchy_
popoviciu_
schwarz,
variance_bound,
doob_
conditional_oscillation_
dobrushin_schur_
bound,
oscillation_transfer
two_spin_rho_
n_spin_
counterexample,
collective_violation
local_blocking_implies_
assumption_A,
uniform_
stencil_l2_optimal,
maxFin_is_one_lipschitz,
maxFin_unit_oscillation_
divergence,
critical_
exponent_trichotomy,
polymer_doob_b6_uniform_4d
runCoupling_closed_form,
two_loop_perturbed_
coupling_trapped,
linear_ray_exact_fixed_
closed_form_
point,
rational_nonlinear_trap,
coupled_lyapunov_exact_
contraction,
duhamel_uv_
vanishing_split
telescopic_cauchy_modulus,
uniform_uv_energy_density_
bound,
limit_preserves_
positivity,
limit_
preserves_symmetry, oresme_
harmonic_dyadic_divergence
blocking_violation_
exponential_runaway,
critical_blocking_doubly_
exponential_blowup,
large_field_failure_
blows_up_both_channels,
discriminant_violation_
general_exponential_
runaway, nonlinear_saddle_
node_runaway,
nonlinear_
basin_escape

AST guard

Proved unconditionally (constructive witness).
Proved unconditionally for all
finite probability spaces and filtrations over any ordered field.

Thms. 2.5–2.6

Thms. 3.1–3.4

Prop.
4.2,
Thms. 4.3–4.5

Thms. 5.1–5.3

Thms. 6.1–6.3

4D
continuum
SU(Nc ) YM UV
closure

Not formalized here (open interface)

13

Suite 1

Suite 1

Proved unconditionally (refutes v1 Lemma 1.5).

Suite 2

Proved unconditionally for
linear stencils, Qmax , and d-D
oscillation scaling; non-Abelian
kernel extraction remains open.

Suite 3

Proved unconditionally for
the coupled (ek , rk , uk ) multiscale recursion across all k ∈ N.

Suite 4

Proved unconditionally for
abstract observable functionals
and harmonic partial sums.

Suite 5

Proved
unconditionally
(sharp necessity converse for
every threshold).

—

Conditional / Open. Extracting (H-LIP2 ), uniform (H-DEC),
and βLF constants from 4D Wilson actions, OS reconstruction,
thermodynamic limit, and mass
gap are not proved here.


[12] Lluis Eriksson. Large-field suppression and conditioning obstructions in finite-volume Wilson
lattice gauge theories. AIRR.SCIENCE, ARR-2026-1KD8YWD6KE8SKTHQ (v2), https://airr
.science/papers/ARR-2026-1KD8YWD6KE8SKTHQ/, 2026.
[13] Lluis Eriksson. RG–Cauchy summability for blocked observables in 4d lattice Yang–Mills
theory. AIRR.SCIENCE, ARR-2026-70T922KQ6294MT24, https://airr.science/papers/
ARR-2026-70T922KQ6294MT24/, 2026.
[14] David Hawkins and Herbert A. Simon. Note: Some conditions of macroeconomic stability.
Econometrica, 17(3–4):245–248, 1949.
[15] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In The Millennium Prize
Problems, pages 129–152. Clay Mathematics Institute / American Mathematical Society,
2006.
[16] Tiberiu Popoviciu. Sur les équations algébriques ayant toutes leurs racines réelles. Mathematica
(Cluj), 9:129–145, 1935.

14
