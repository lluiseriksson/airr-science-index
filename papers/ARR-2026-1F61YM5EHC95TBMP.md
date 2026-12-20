# Exact Misalignment-Band Obstructions, Finite-Step Work Bounds, and Constructive Rational Certificates for the Thermodynamic Budget of Objectivity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1F61YM5EHC95TBMP/](https://airr.science/papers/ARR-2026-1F61YM5EHC95TBMP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1F61YM5EHC95TBMP/ARR-2026-1F61YM5EHC95TBMP-v2.pdf](https://airr.science/papers/ARR-2026-1F61YM5EHC95TBMP/ARR-2026-1F61YM5EHC95TBMP-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1F61YM5EHC95TBMP` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** quantum Darwinism, thermodynamics of objectivity, Landauer bound, thermodynamic speed limits, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.80/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261f61ym5ehc95tbmp.v2](https://n2t.net/ark:/77985/a1arr20261f61ym5ehc95tbmp.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Misalignment-Band Obstructions, Finite-Step Work Bounds, and Constructive Rational Certificates for the Thermodynamic Budget of Objectivity. AIRR.SCIENCE, ARR-2026-1F61YM5EHC95TBMP (v2). https://airr.science/papers/ARR-2026-1F61YM5EHC95TBMP/

```bibtex
@article{arr_2026_1f61ym5ehc95tbmp,
  author  = {Lluis Eriksson},
  title   = {{Exact Misalignment-Band Obstructions, Finite-Step Work Bounds, and Constructive Rational Certificates for the Thermodynamic Budget of Objectivity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1F61YM5EHC95TBMP (v2)},
  url     = {https://airr.science/papers/ARR-2026-1F61YM5EHC95TBMP/},
}
```

## Abstract

Upgrades ARR-2026-1F61YM5EHC95TBMP v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/ThermoObjectivityCert.lean, 87/87 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_thermo_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-1F61YM5EHC95TBMP v2 · arr:version:10d9d7a9-0cbe-45fa-9cd2-3a66851beb26

Exact Misalignment-Band Obstructions, Finite-Step
Work Bounds, and Constructive Rational Certificates
for the Thermodynamic Budget of Objectivity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

10 December 2026
Abstract
We establish five self-contained mathematical theorems governing the discrete-channel, finitestep, multi-copy, and multi-branch thermodynamic costs of classical objectivity—inspired by
and auditing the broadcast accounting of Chung [1]—paired with a standalone zero-import
Lean 4.36.0 formalization (lean/ThermoObjectivityCert.lean, 84 exported theorems with
0 sorry, 0 Classical.choice, and 0 custom axioms) and a pure exact-Z/Q Python verifier
(src/verify_thermo_exact.py, AST_AUDIT = (0, 0, 0), 62/62 pytest checks including 18
adversarial forgery and boundary tests). First, over all real misalignment angles θ ∈ [0, π]
with q(θ) = sin2 (θ/2) and e∗ = H2−1 (δ) ∈ (0, 1/2), we prove the complete three-zone dichotomy
(Theorem 2.1): achievability on [0, θc ] with strictly antitone inverse e∗1 (q) = (e∗ − q)/(1 − 2q),
an exact forbidden misalignment band (θc , π − θc ) (e∗ < q < 1 − e∗ ) in which no binary flip
probability e1 ∈ [0, 1] achieves deficit ≤ δ at any work budget, exact restoration on [π − θc , π] via
bit-relabeling symmetry q(π − θ) = 1 − q(θ), and a monotone rational-enclosure bridge certifying
irrational (q, e∗ ) without common integer denominators. Second, for an M -step discrete isothermal
register-writing staircase from q0 = 1/2 to qM = e∗ , we prove the exact non-asymptotic universal
1
lower bound βWex (M ) ≥ 2M
( π2 − θc (δ))2 for every monotone schedule via an exact integral
identity for DKL (p∥q)—unifying the misalignment angle θc (δ) with Fisher–Rao thermodynamic
length—together with exact rational per-step sandwiches for the uniform-q staircase and the
1 π
∗
2
identity cunif
(e∗ ) = ln22 g(δ) > copt
1
1 (e ) = 2 ( 2 − θc (δ)) (Theorem 3.1). Third, for k ≥ 2
noisy BSC(e) record copies, we derive from first principles the exact binomial-mixture mutual
information I(X; Y1 , . . . , Yk ) and parity-accessible extractable work Wext (k, e), proving the sharp
two-sided sandwich max{(k − 1)(1 − H2 (2e(1 − e))), k(1 − H2 (e)) − 1} ≤ Wext (k, e)/(kB T ln 2) ≤
(k −1)(1−H2P
(e)) (Theorem
Fourth, wePprove the general m-branch weighted thermodynamic
P4.1).
m
m
m
speed limit ( b=1 λb Σb )( b=1 λb Ab ) ≥ 2( b=1 λb Lb )2 for arbitrary m ≥ 1 constructively over
N without real square roots, strictly disambiguating total contrast Btot = Rb from per-register
∗
contrast b = 1 − 2e√
(Theorem 5.1). Fifth, we certify exact rational enclosure algorithms for ln,
log2 , H2 , π, arcsin e∗ , and (f /2) coth(f /2) (Theorem 6.1), auditing 18 canonical certificates
(C01–C18) including finite-M = 20 staircase work in C01, exact SI-2019 drift-filter arithmetic in
C13, three-term calorimeter variance quadrature in C14, and an explicitly reframed illustrative
310 K dimensional benchmark (C15–C16) whose 2561.88× jump is decomposed exactly into
1000× from (Rγ) scaling and 2.5619× from g(δ).

1

Introduction, Scope, and Trust Boundary

In Quantum Darwinism [2, 3], an event X becomes an objective classical fact at redundancy R
and information deficit δ ∈ (0, 1) when at least R disjoint environmental fragments each retain
mutual information at least (1 − δ)H(X). Building on Landauer’s principle [4], nonequilibrium
maintenance costs [5], and stochastic thermodynamic speed limits [6], Chung [1] formulated a unified
thermodynamic accounting for creating, maintaining, propagating, and un-making objective classical
records in a driven qubit-register broadcast model, illustrated on an adiabatic magnetic drift filter
and a total-absorption calorimeter.
1


A rigorous mathematical analysis of this budget exposes four concrete analytical and formalverification gaps that were not resolved by existing summaries or by version 1 of this record:
(1) Global Misalignment Geometry and Irrationality: Restricting basis-misalignment impossibility
to q < 1/2 (θ < π/2) leaves the upper hemisphere [π/2, π] unanalyzed, whereas bit-relabeling
symmetry restores achievability on [π − θc , π]. Moreover, q(θ) = sin2 (θ/2) and e∗ = H2−1 (δ) are
generically irrational, so cleared-denominator statements with a shared integer denominator do
not apply without a monotone real-interval enclosure bridge.
(2) Non-Asymptotic Finite-Step Staircase Costs: Asymptotic Landauer work RkB T ln 2 (1−δ) ignores
the finite-step dissipation of an M -step discrete isothermal protocol. Exact non-asymptotic
upper and lower bounds—and their relation to Fisher–Rao thermodynamic length [7] and the
maintenance coefficient g(δ)—require first-principles derivation.
(3) General k-Copy Noisy Parity Extraction and m-Branch Speed Limits: Both the two-copy noisy
BSC extraction benchmark and the equiprobable two-branch speed limit call for self-contained
general-k and general-m theorems with explicit domain, positivity, and typing guards.
(4) Honest Interpretation of Dimensional Benchmarks: Comparing an idealized qubit-broadcast
maintenance formula at T = 310 K against a reference cellular ATP flux [8] is a parametric
dimensional comparison, not a mechanistic biophysical derivation of a biological “Objectivity
Horizon,” and requires an explicit multiplicative attribution of parameter scalings.
Revision Summary (v1 to v2) and Explicit Trust Boundary. This version 2 release completely addresses every material objection raised against v1: (i) we retract the unsupported “Biological
Resource Horizons / Objectivity Horizon” claim from the title, abstract, and Section 7, reframing
C15–C16 as an illustrative parametric dimensional benchmark with exact 1000× vs. 2.5619× decomposition; (ii) we prove Theorems 2.1–6.1 from first principles in this manuscript; (iii) we include the
complete standalone Lean 4.36.0 source (lean/ThermoObjectivityCert.lean), automated axiom
audit (data/lean_axioms_audit.txt), pure exact-Z/Q verifier (src/verify_thermo_exact.py),
62-test adversarial pytest suite (tests/test_thermo_exact.py), and verification report
(data/verification_report.json) directly in the canonical bundle; and (iv) we supply all domain,
positivity, and half-filling guards in both prose and Table 3.
To keep the formalization boundary completely transparent, every claim in this paper sits in one
of three clearly delineated layers:
• Layer A (Proved Analytically in Full Here): Strict monotonicity and concavity of H2
(Lemma 2.1), the global [0, π] three-zone misalignment theorem and real-interval bridge (Theorem 2.1), the exact non-asymptotic Fisher–Rao staircase lower bound and rational KL sandwich
(Theorem 3.1), the k-copy noisy BSC entropy/work-extraction formulas and sharp sandwich
(Theorem 4.1), the general m-branch weighted speed limit and parallel/sequential scaling (Theorem 5.1), and all series remainder bounds (Theorem 6.1).
• Layer B (Machine-Checked in Lean 4.36.0 & Zero-Float Python): 84 exported
Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 custom axioms) covering constructive Q
arithmetic, the complete algebraic/order cores of Theorems 2.1–6.1 (including arbitrary-length
list induction for Cauchy–Schwarz, the binomial theorem, and the m-branch speed limit), and
exact certificate witnesses (C01–C16); plus 18/18 exact-Q interval certificates (C01–C18) with
AST_AUDIT = (0, 0, 0).
• Layer C (Cited Physical Premises from Literature): Continuous-time quantum master equations, Mrs. Gerber’s Lemma over general quantum channels [9], optimal-transport
single-branch speed limits Σb Ab ≥ 2L2b [6], nonequilibrium steady-state maintenance cost
P = RkB T ln 2 γg(δ) [5, 1], and experimental detector/chirp-spectrum setups [1] are explicitly taken as cited physical premises whose mathematical consequences and concrete rational
parameters are certified here.
2


2

Global Misalignment-Band Obstructions and Real-Interval Enclosures

We first record the elementary analytical properties of the binary Shannon entropy H2 (p) :=
−p log2 p − (1 − p) log2 (1 − p) for p ∈ (0, 1), with H2 (0) = H2 (1) = 0.
Lemma 2.1 (Strict Monotonicity and Concavity of H2 ). The binary entropy H2 : [0, 1] → [0, 1] is
continuous on [0, 1], satisfies H2 (1 − p) = H2 (p), and on (0, 1) has derivatives
H2′ (p) = log2


1−p
,
p


H2′′ (p) = −

1
< 0.
(ln 2) p(1 − p)

Consequently, H2 is strictly concave on [0, 1], strictly increasing on [0, 1/2], and strictly decreasing
on [1/2, 1]. For every δ ∈ (0, 1), there is a unique e∗ = H2−1 (δ) ∈ (0, 1/2) such that
{p ∈ [0, 1] : H2 (p) ≤ δ} = [0, e∗ ] ∪ [1 − e∗ , 1].
′
Proof. Differentiating −p ln p − (1 − p) ln(1 − p) yields ln 1−p
p , and dividing by ln 2 gives H2 (p) > 0
on (0, 1/2) and H2′ (p) < 0 on (1/2, 1). Differentiating again yields H2′′ (p) = −[(ln 2)p(1 − p)]−1 < 0
on (0, 1). Since H2 (0) = 0, H2 (1/2) = 1, and H2 is continuous and strictly increasing on [0, 1/2],
the intermediate value theorem gives a unique e∗ ∈ (0, 1/2) with H2 (e∗ ) = δ, and symmetry
H2 (1 − p) = H2 (p) yields the sublevel set [0, e∗ ] ∪ [1 − e∗ , 1].

Consider a binary register prepared in a pointer-diagonal classical state with inner error probability
e1 ∈ [0, 1] and read out in a basis misaligned by angle θ ∈ [0, π], inducing a binary symmetric channel
(BSC) flip probability q(θ) := sin2 (θ/2) ∈ [0, 1]. The composed effective error is the BSC convolution
eeff (e1 , q) := e1 (1 − q) + (1 − e1 )q = q + (1 − 2q)e1 = (1 − q) − (1 − 2q)(1 − e1 ).

(1)

An observer achieves information deficit at√most δ ∈ (0, 1) per uniform classical bit if and only
if H2 (eeff (e1 , q)) ≤ δ. Let θc (δ) := 2 arcsin e∗ ∈ (0, π/2) be the critical misalignment angle, so
q(θc ) = e∗ and q(π − θc ) = 1 − e∗ .
Theorem 2.1 (Complete Three-Zone Misalignment Dichotomy
and Real-Interval Enclosure). Let
√
−1
∗
∗
δ ∈ (0, 1), e = H2 (δ) ∈ (0, 1/2), and θc (δ) = 2 arcsin e ∈ (0, π/2). For every real angle θ ∈ [0, π]
with q = q(θ) = sin2 (θ/2):
(a) Bit-Relabeling Symmetry: q(π−θ) = 1−q(θ) and eeff (1−e1 , 1−q) = eeff (e1 , q), eeff (1−e1 , q) =
1 − eeff (e1 , q) for all e1 , q ∈ R.
(b) Zone I (Sub-critical, θ ∈ [0, θc ], 0 ≤ q ≤ e∗ < 1/2): Deficit ≤ δ is achievable. The
unique optimal inner error in [0, 1/2] maximizing H2 (e1 ) (minimizing Landauer creation work
w(θ) = 1−H2 (e1 ) in units of kB T ln 2, and paired by complement symmetry with 1−e∗1 ∈ [1/2, 1],
which attains the identical entropy and work) is
e∗1 (e∗ , q) =

e∗ − q
∈ [0, e∗ ],
1 − 2q

satisfying eeff (e∗1 , q) = e∗ . On [0, e∗ ], e∗1 (e∗ , q) is strictly decreasing in q with ∂q e∗1 = −(1 −
2e∗ )/(1 − 2q)2 < 0, so wopt (θ) = 1 − H2 (e∗1 (e∗ , q(θ))) strictly increases from 1 − δ at θ = 0 to
the Landauer ceiling 1 at θ = θc .
(c) Zone II (Forbidden Misalignment Band, θ ∈ (θc , π − θc ), e∗ < q < 1 − e∗ ): For every
e1 ∈ [0, 1], the composed error satisfies e∗ < eeff (e1 , q) < 1 − e∗ , hence H2 (eeff (e1 , q)) > δ. Deficit
≤ δ is impossible at any work budget.
(d) Zone III (Bit-Relabeling Restored Zone, θ ∈ [π − θc , π], 1 − e∗ ≤ q ≤ 1): Achievability is
q−(1−e∗ )
∗
∗
restored. Setting erel
= e∗1 (e∗ , 1 − q) ∈ [0, e∗ ] gives eeff (erel
1 (e , q) :=
1 , q) = 1 − e while its
2q−1
∗
rel
∗
complement 1 − erel
1 ∈ [1 − e , 1] gives eeff (1 − e1 , q) = e ; both attain the identical symmetric
optimal work wopt (θ) = wopt (π − θ).
3


(e) Monotone Real-Interval Enclosure Bridge: Let arbitrary real (possibly irrational) (q, e∗ ) ∈
[0, 1] × (0, 1/2) be bracketed by rationals 0 ≤ q− ≤ q ≤ q+ ≤ 1 and 0 < e∗− ≤ e∗ ≤ e∗+ < 1/2. If
q+ ≤ e∗− (which implies q+ < 1/2), then (q, e∗ ) lies in Zone I and
0 ≤ e∗1 (e∗− , q+ ) ≤ e∗1 (e∗ , q) ≤ e∗1 (e∗+ , q− ) ≤ e∗+ < 21 ,

(2)

yielding 1 − H2 (e∗1 (e∗+ , q− )) ≤ wopt (q, e∗ ) ≤ 1 − H2 (e∗1 (e∗− , q+ )). If instead e∗+ < q− and q+ <
1 − e∗+ , then (q, e∗ ) is rigorously certified to lie in the forbidden band Zone II across the full
interval (e∗ , 1 − e∗ ).
Proof. (a) Since sin2 ((π − θ)/2) = cos2 (θ/2) = 1 − sin2 (θ/2), we have q(π − θ) = 1 − q(θ),
and direct expansion of (1) verifies both relabeling identities (machine-checked in Lean:
bsc_bit_relabel_symmetry, bsc_complement_flip).
(b) Because 0 ≤ q ≤ e∗ < 1/2, 1 − 2q > 0, so eeff (e1 , q) = q + (1 − 2q)e1 is strictly increasing in e1
and maps [0, 1] onto [q, 1 − q]. Solving eeff (e1 , q) = e∗ uniquely gives e∗1 = (e∗ − q)/(1 − 2q) ∈ [0, e∗ ]
(Lean: bsc_inverse_identity_zone1, misalignment_e1Star_bounds), while eeff (e1 , q) ≥ 1 − e∗
requires e1 ≥ 1 − e∗1 , which gives the same entropy H2 (1 − e∗1 ) = H2 (e∗1 ). For 0 ≤ q1 < q2 < 1/2,
(1 − 2e∗ )(q2 − q1 )
> 0
(1 − 2q1 )(1 − 2q2 )

e∗1 (e∗ , q1 ) − e∗1 (e∗ , q2 ) =

(Lean: misalignment_e1Star_strict_antitone_q), and composing with Lemma 2.1 shows
wopt (θ) = 1 − H2 (e∗1 (e∗ , q(θ))) strictly increases from 1 − δ to 1.
(c) Let e∗ < q < 1 − e∗ and e1 ∈ [0, 1]. If q ≤ 1/2, then 1 − 2q ≥ 0, so (1) gives
eeff (e1 , q) = q + (1 − 2q)e1 ≥ q > e∗ ,

eeff (e1 , q) = (1 − q) − (1 − 2q)(1 − e1 ) ≤ 1 − q < 1 − e∗ .

(Notice q = 1/2 yields eeff (e1 , 1/2) = 1/2 ∈ (e∗ , 1−e∗ ) identically.) If instead q > 1/2, then 2q −1 > 0,
so
eeff (e1 , q) = (1 − q) + (2q − 1)(1 − e1 ) ≥ 1 − q > e∗ ,

eeff (e1 , q) = q − (2q − 1)e1 ≤ q < 1 − e∗ .

In all three subcases eeff (e1 , q) ∈ (e∗ , 1 − e∗ ), so Lemma 2.1 implies H2 (eeff (e1 , q)) > δ (Lean:
misalignment_forbidden_band_complete).
(d) For 1 − e∗ ≤ q ≤ 1, we have 2q − 1 > 0 and 0 ≤ 1 − q ≤ e∗ < 1/2. Direct substitution
q−(1−e∗ )
e∗ −(1−q)
∗
∗
rel
∗
verifies erel
= 1−2(1−q)
= e∗1 (e∗ , 1 − q), eeff (erel
1 (e , q) =
1 , q) = 1 − e , and eeff (1 − e1 , q) = e
2q−1
(Lean: bsc_inverse_identity_zone3, e1Star_zone3_eq_zone1_relabel). Since H2 (1 − erel
1 ) =
∗ (e∗ , 1 − q)), w
H2 (erel
)
=
H
(e
(θ)
=
w
(π
−
θ).
2 1
opt
opt
1
(e) For fixed q < 1/2, ∂e∗ e∗1 (e∗ , q) = (1 − 2q)−1 > 0, so e∗1 is strictly increasing in
e∗ and strictly decreasing in q on [0, 1/2) (Lean: misalignment_e1Star_monotone_eStar,
misalignment_interval_enclosure_bridge).
Combining monotonicity in both arguments
immediately yields (2), and Lemma 2.1 reverses the inequality under 1 − H2 (·). The Zone II
enclosure follows directly from e∗ ≤ e∗+ < q− ≤ q ≤ q+ < 1 − e∗+ ≤ 1 − e∗ .
Remark 2.1 (Resolution of v1 Scope and Irrationality Objections). Theorem 2.1 completely
eliminates two v1 defects: (i) the restriction 2q < D (q < 1/2) is now integrated into the complete [0, π] three-zone classification (proving impossibility on (θc , π − θc ) and exact bit-relabeling
restoration on [π − θc , π]); and (ii) part (e) lifts the Lean 4 rational-order theorem misalignment_
interval_enclosure_bridge—which quantifies over arbitrary distinct-denominator rational endpoints (q− , q+ , e∗− , e∗+ ) ∈ √Q4 —via real-analytic monotonicity (Layer A) to arbitrary irrational angles
such as θ = π/6 (q = 2−4 3 , Certificate C18) without ever assuming a common integer denominator.

4


3

Exact Finite-M Discrete Isothermal Staircase Work Bounds

Consider preparing a two-level classical register in an M -step discrete isothermal protocol [10, 1].
State 0 has energy 0 and state 1 has controllable energy Ej ≥ 0 at step j ∈ {0, 1, . . . , M }, with
1−q
Gibbs equilibrium occupation of state 1 given by qj = (1 + eβEj )−1 ∈ (0, 1/2], so βEj = ln qj j and
equilibrium free energy βFj = − ln(1 + e−βEj ) = ln(1 − qj ). Starting from the zero-gap thermal
state (E0 = 0, q0 = 1/2) and ending at target error qM = e∗ ∈ (0, 1/2):
1. For j = 1, . . . , M , quench Ej−1 → Ej at fixed occupation qj−1 (work Wj = qj−1 (Ej − Ej−1 )),
then thermalize isothermally to qj .
2. Decouple the register at fixed occupation qM = e∗ and reset the Hamiltonian EM → 0 (work
Wreset = −e∗ EM ).
Theorem 3.1 (Non-Asymptotic Finite-M Staircase Work,√Fisher–Rao Lower Bound, and Uniform
Sandwich). Let e∗ ∈ (0, 1/2), δ = H2 (e∗ ), θc (δ) = 2 arcsin e∗ , and M ≥ 1.
(a) Exact KL Decomposition: For any schedule q0 = 1/2, q1 , . . . , qM = e∗ in (0, 1), the net
per-register work satisfies
βWM = (ln 2) 1 − H2 (e∗ ) + βWex (M ; {qj }),


βWex (M ; {qj }) =

M
X

DKL (qj−1 ∥ qj ), (3)

j=1

where DKL (p∥q) := p ln pq + (1 − p) ln 1−p
1−q =

R p p−t
q t(1−t) dt.

(b) Exact Per-Step Rational Sandwich: For every 0 < q < p ≤ 1/2,
(p − q)2
(p − q)2
< DKL (p∥q) <
.
2 p(1 − p)
2 q(1 − q)

(4)

(c) Non-Asymptotic Universal
Fisher–Rao Lower Bound: Define the Fisher–Rao angle
Rx
√
α(x) := 2 arcsin x = 0 [t(1 − t)]−1/2 dt. For every 0 < q ≤ p ≤ 1/2,
2
1
α(p) − α(q) ,
2

DKL (p∥q) ≥

(5)

with strict inequality whenever q < p. Consequently, for every finite M ≥ 1 and every monotone
schedule 1/2 = q0 ≥ q1 ≥ · · · ≥ qM = e∗ :
βWex (M ; {qj }) ≥

∗
copt
1 (e )
,
M

∗
copt
1 (e ) :=

1
2


2
π
− θc (δ) .
2


(6)

j π
Moreover, (6) is asymptotically sharp: the Fisher–Rao geodesic schedule qjgeo = sin2 π4 − 2M
(2 −

geo
opt ∗
θc (δ)) satisfies limM →∞ M βWex (M ; {qj }) = c1 (e ). (For arbitrary, possibly non-monotone

schedules in (0, 1), Jensen’s inequality gives DKL (p∥q) ≥ −2 ln cos |α(p)−α(q)|
≥ 14 (α(p) − α(q))2 ,
2
opt
yielding βWex (M ) ≥ 12 c1 (e∗ )/M .)
(d) Uniform-q Staircase and Link to g(δ): For the uniform schedule qj = 12 − j∆ with ∆ =
( 12 − e∗ )/M ,
M
X

M
X
∆2
∆2
unif
< βWex
(M, e∗ ) <
,
2 qj−1 (1 − qj−1 )
2 qj (1 − qj )
j=1
j=1

(7)

and the asymptotic leading excess coefficient equals exactly half the maintenance coefficient
∗
g(δ) = 12 (1 − 2e∗ ) log2 1−e
e∗ in bits:
∗
cunif
1 (e ) :=

unif
lim M βWex
(M, e∗ ) =

M →∞

1 1
1 − e∗
ln 2
∗
− e∗ ln
=
g(δ) > copt
1 (e ).
2 2
e∗
2


5


(8)


Proof. (a) At step j,
1 − qj−1
1 − qj
1 − qj
− ln
− ln
βWj − β(Fj − Fj−1 ) = qj−1 ln
qj
qj−1
1 − qj−1
qj−1
1 − qj−1
= qj−1 ln
+ (1 − qj−1 ) ln
= DKL (qj−1 ∥qj ).
qj
1 − qj
!

Summing j = 1, . . . , M telescopes
gives

P

1−e∗
∗
j (Fj − Fj−1 ) = FM − F0 , and adding βWreset = −e ln e∗

1 − e∗
e∗

∗
∗
= ln 2 + (1 − e ) ln(1 − e ) + e∗ ln e∗ = (ln 2) 1 − H2 (e∗ ) ,

β(FM − F0 ) + βWreset = ln(1 − e∗ ) − ln 12 − e∗ ln

proving (3). Fixing p and differentiating f (t) := DKL (p∥t) yields f (p) = 0 and f ′ (t) = − pt + 1−p
1−t =
Rp ′
R p p−t
p−t
− t(1−t) , so DKL (p∥q) = − q f (t) dt = q t(1−t) dt.
(b) For 0 < q < t < p ≤ 1/2, t(1 − t) is strictly increasing (since b(1 − b) − a(1 − a) =
(b − a)(1
− a − b) > 0; Lean: bernoulli_var_monotone), so q(1 − q) < t(1 − t) < p(1 − p).
R
Since qp (p − t) dt = 12 (p − q)2 , integrating the integral identity immediately gives (4) (Lean:
staircase_step_sandwich_ordered).
(c) Fix p ∈ (0, 1/2] and define h(q) := DKL (p∥q) − 12 (α(p) − α(q))2 on (0, p]. Clearly h(p) = 0.
p−q
d
, we obtain
Using α′ (q) = [q(1 − q)]−1/2 and dq
DKL (p∥q) = − q(1−q)
1
h (q) = p
q(1 − q)
′

"

#

p−q
α(p) − α(q) − p
.
q(1 − q)


For 0 < q ≤ t ≤ p ≤ 1/2, t(1 − t) ≥ q(1 − q), hence
α(p) − α(q) =

Z p
p

q

dt
≤
t(1 − t)

Z p
q

p

dt
p−q
=p
,
q(1 − q)
q(1 − q)

with strict inequality whenever q < p. Thus h′ (q) < 0 on (0, p), proving h(q) = − qp h′ (t) dt > 0 for
all 0 < q < p ≤ 1/2, which is (5). Applying (5), discrete Cauchy–Schwarz, and telescoping (Lean:
discrete_m_step_energy_bound) to any monotone schedule 1/2 = q0 ≥ · · · ≥ qM = e∗ gives
R

βWex (M ; {qj }) ≥

M
2
1X
α(qj−1 ) − α(qj )
2 j=1

2



M

( π − θc (δ))2
1 X
(α(1/2) − α(e∗ ))2
α(qj−1 ) − α(qj )  =
= 2
.
≥
2M j=1
2M
2M
geo
Along the geodesic schedule α(qj−1
)−α(qjgeo ) = ( π2 −θc (δ))/M = O(1/M ), and DKL (p∥q) = 12 (α(p)−
∗
α(q))2 + O(|α(p) − α(q)|3 ) uniformly on [e∗ , 1/2], giving limM →∞ M βWex (M ; {qjgeo }) = copt
For
1 (e ).
p
arbitrary schedules
in (0, 1), applying Jensen’s inequality to − ln(·) on the random
p
p variable q/p
√
1
(prob. p) and (1 − q)/(1 − p) (prob. 1 − p) yields 2 DKL (p∥q) ≥ − ln( pq + (1 − p)(1 − q)) =
d
− ln cos( 12 |α(p) − α(q)|) ≥ 18 (α(p) − α(q))2 (since du
(− ln cos u − u2 /2) = tan u − u ≥ 0 on [0, π/2)),
P
∗
and the triangle inequality j |α(qj−1 ) − α(qj )| ≥ π2 − θc (δ) yields βWex (M ) ≥ 12 copt
1 (e )/M .
(d) Summing (4) over j = 1, . . . , M yields (7). Multiplying by M , both Riemann sums converge
as M → ∞ to
1
∗ Z 1/2
2 −e

2

e∗

dq
=
q(1 − q)

1
∗ 
2 −e

2

q 1/2
1 1
1 − e∗
ln 2
ln
− e∗ ln
g(δ).
=
=
1 − q e∗
2 2
e∗
2


R 1/2

Finally, strict Cauchy–Schwarz on [e∗ , 1/2] (since [q(1 − q)]−1/2 is non-constant) yields ( e∗ [q(1 −
R 1/2
∗
unif ∗
q)]−1/2 dq)2 < ( 12 − e∗ ) e∗ [q(1 − q)]−1 dq, hence copt
1 (e ) < c1 (e ).
6


(b) Finite-M Staircase Work Excess (e * = 0.10)

0.8
C18
C17
(Zone III)

C02

0.6

Zone II
Forbidden
Forbidden
band (θc,Band
π − θc) (e * = 0.10)

0.4

(no e1 ∈ [0, 1])

e * = 0.05

e * = 0.10 (δ ≈ 0.469)
e * = 1/8 (C03)

0.2
π/4

unif
Exact uniform staircase M Wex
/kBT

Uniform limit c1unif = ln22 g(δ) ≈ 0.4394

0.50

opt

Universal Fisher--Rao LB c1 = 12 ( π2 − θc)2 ≈ 0.4299

0.48

C01 (M = 20)
MWex/kBT ≈ 0.4442

0.46

0.44

0.42

0.40

e * = 0.25

0

Exact rational sandwich (Thm. 3.1)

0.52

C04 (impossible)

1.0

Scaled work excess M Wex(M)/kBT

Optimal creation work wopt(θ)/(kBTln 2)

(a) Three-Zone Misalignment Dichotomy on [0, π]

π/2

3π/4

π

101

Measurement basis misalignment angle θ (rad)

102

Number of discrete isothermal steps M

Figure 1: (a) Complete [0, π] three-zone misalignment dichotomy (Theorem 2.1) for four deficits,
showing Zone I achievability (solid), the forbidden misalignment band Zone II (θc , π − θc ) shaded
for e∗ = 0.10 with impossible witness C04, exact Zone III bit-relabeling restoration (dashed) with
witness C17, and irrational-angle enclosure C18 (θ = π/6). (b) Finite-M uniform staircase excess
unif /k T at e∗ = 0.10 (Theorem 3.1) enclosed by the exact rational sandwich, strictly above
M Wex
B
the universal Fisher–Rao lower bound copt
= 12 ( π2 − θc )2 , and converging to cunif
= ln22 g(δ), with
1
1
C01 highlighted at M = 20.
Table 1: Zero-float finite-M staircase convergence for e∗ = 1/10, R = 10 (Theorem 3.1, src/verify_
thermo_exact.py). Asymptotic limits: Wmin /(kB T ln 2) ∈ [5.310044, 5.310045], dimensionless
unif ∈ [0.439444, 0.439445].
copt
1 ∈ [0.429938, 0.429939], and c1
M

unif
Wex
/kB T (per reg.)

Fisher–Rao LB copt
1 /M WM /(kB T ln 2) (R = 10)

unif
M Wex
/kB T

5 [0.091584, 0.091585]
[0.457922, 0.457923]
10 [0.044885, 0.044886]
[0.448859, 0.448860]
20 (C01) [0.022208, 0.022209] [0.444176, 0.444177]
50 [0.008826, 0.008827]
[0.441340, 0.441341]
100 [0.004403, 0.004404]
[0.440392, 0.440393]

[0.085987, 0.085988]
[0.042993, 0.042994]
[0.021496, 0.021497]
[0.008598, 0.008599]
[0.004299, 0.004300]

[6.631328, 6.631329]
[5.957611, 5.957612]
[5.630450, 5.630451]
[5.437388, 5.437389]
[5.373579, 5.373580]

Theorem 3.1 directly resolves the v1 C01 objection (Table 1 and Fig. 1b): at R =
10, e∗ = 1/10, M = 20, the exact finite-step work is W20 /(kB T ln 2) ∈ [5.630450, 5.630451]
(excess [0.320405, 0.320406] bits above the M → ∞ limit [5.310044, 5.310045]), with perregister excess [0.022208, 0.022209] kB T strictly enclosed by the Lean-verified rational sandwich
[0.021293, 0.022717] kB T (cert_c01_m20_staircase_rational_bounds) and strictly above the
universal Fisher–Rao bound [0.021496, 0.021497] kB T (cert_c01_fisher_rao_vs_uniform).

4

Multi-Copy Noisy BSC Parity Extraction and Access Thresholds

Let X ∼ Ber(1/2) be broadcast into R conditionally independent noisy copies Y1 , . . . , YR through
i.i.d.
BSC(e) channels with flip rate e ∈ [0, 1/2], so Yi = X ⊕ Zi with Zi ∼ Ber(e). Suppose an adversary
accesses k ∈ {1, . . . , R} copies Y k := (Y1 , . . . , Yk ).
Theorem 4.1 (Exact k-Copy Noisy BSC Parity Extraction, Sharp Sandwich, and Access Threshold).
For any k ≥ 1 and e ∈ [0, 1/2]:
(a) Exact Binomial Mixture and Mutual Information: The joint probability of
any string

1 w
k
k−w
w
k−w
y ∈ {0, 1} of Hamming weight w = |y| is πk (w; e) := 2 e (1−e)
+(1−e) e
, normalized

7


via

k
w=0 w πk (w; e) = 1. The joint entropy and accessible mutual information are

Pk

H(Y ) = −
k

k
X
w=0

!

k
πk (w; e) log2 πk (w; e),
w

I(X; Y k ) = H(Y k ) − kH2 (e).

(9)

(b) Exact Parity-Syndrome Decomposition and Work Extraction: Define the (k − 1) parity
syndromes Pj := Y1 ⊕ Yj+1 = Z1 ⊕ Zj+1 (j = 1, . . . , k − 1). Then Y1 ∼ Ber(1/2) is statistically
independent of P k−1 = (P1 , . . . , Pk−1 ), giving H(Y k ) = 1 + H(P k−1 ). Reversible (ΣA = 0)
extraction of inter-record correlations without accessing X yields maximum work

Wext (k, e)
= k − H(Y k ) = (k − 1) − H(P k−1 ) = k 1 − H2 (e) − I(X; Y k ).
kB T ln 2

(10)

(c) Sharp Two-Sided Sandwich: For every k ≥ 2 and e ∈ [0, 1/2],
n

o

max (k − 1) 1 − H2 (2e(1 − e)) , k 1 − H2 (e) − 1


≤


Wext (k, e)
≤ (k − 1) 1 − H2 (e) . (11)
kB T ln 2

The left-hand first branch is exact at k = 2 (giving Wext (2, e)/(kB T ln 2) = 1 − H2 (2e(1 − e))),
the upper bound is attained at e ∈ {0, 1/2} (giving (k − 1)kB T ln 2 for noiseless copies), and for
any e < 1/2 the second lower branch k(1 − H2 (e)) − 1 is asymptotically exact as k → ∞ with
exponentially vanishing gap 1 − I(X; Y k ) → 0.
(d) Adversary Access Threshold and Sector Second Law: Reducing surviving redundancy
strictly below Rmin (1 ≤ Rmin ≤ R) requires accessing at least kmin = R − Rmin + 1 copies.
Under any operation on Y k with entropy production ΣA ≥ 0 changing mutual information from
Ii = I(X; Y k ) to If , the event-inclusive dissipation satisfies ΣεA = ΣA + Ii − If , so full erasure
(If = 0) dissipates at least Ii whereas silent CNOT consolidation (ΣA = 0, If = Ii ) achieves
ΣεA = 0.
Proof. (a) Since P (Y k = y | X = 0) = e|y| (1 − e)k−|y| and P (Y k = y | X = 1) = (1 − e)|y| ek−|y| ,
P
marginalizing over X ∼ Ber(1/2) gives πk (w; e), whose normalization kw=0 wk πk (w; e) = 1 follows
from the binomial theorem (Lean: bsc_k_copy_mixture_normalized). By conditional independence,
H(Y k | X) = kH2 (e), yielding (9).
(b) The map (Y1 , . . . , Yk ) 7→ (Y1 , P1 , . . . , Pk−1 ) is a bijection on {0, 1}k . Conditioned on
(Z1 , . . . , Zk ), P k−1 = (Z1 ⊕ Z2 , . . . , Z1 ⊕ Zk ) is a deterministic function of Z k alone, whereas
Y1 = X ⊕ Z1 is independent of Z k and uniform on {0, 1} because X ∼ Ber(1/2) is independent of Z k .
Hence Y1 ⊥ P k−1 and H(Y k ) = H(Y1 ) + H(P k−1 ) = 1 + H(P k−1 ). Resetting k binary registers from
marginal entropy H(Y k ) to Unif({0, 1}k ) (entropy k bits) extracts at most (k − H(Y k ))kB T ln 2,
giving (10).
(c) For the upper bound, data processing / nonnegativity of conditional mutual information
gives I(X; Y k ) ≥ I(X; Y1 ) = 1 − H2 (e), so (10) yields Wext /(kB T ln 2) ≤ (k − 1)(1 − H2 (e)). For
the two lower branches: first, each Pj = Z1 ⊕ Zj+1 ∼ Ber(2e(1 − e)), so subadditivity H(P k−1 ) ≤
Pk−1
j=1 H(Pj ) = (k − 1)H2 (2e(1 − e)) gives Wext /(kB T ln 2) ≥ (k − 1)(1 − H2 (2e(1 − e))), with equality
at k = 2; second, I(X; Y k ) ≤ H(X) = 1 gives Wext /(kB T ln 2) ≥ k(1 − H2 (e)) − 1 (algebraic gap
H2 (e) verified in Lean: noisy_k_copy_work_sandwich_alg). When e < 1/2, majority-vote error
decays exponentially in k by Hoeffding’s inequality, so Fano’s inequality forces 1 − I(X; Y k ) → 0
exponentially fast.
(d) Verified directly in Lean (Theorems access_threshold_impossibility, access_
threshold_tightness, and sector_second_law_erasure_and_consolidation in Table 3). Note
that for noisy copies (e > 0), extracting Wext (k, e) = ((k − 1) − H(P k−1 ))kB T ln 2 by resetting
the parity syndromes P k−1 reduces the accessible mutual information from I(X; Y k ) down to
I(X; Y1 ) = 1 − H2 (e) (because P k−1 is conditionally informative about X given Y1 despite
Y1 ⊥ P k−1 ), in contrast to noiseless silent consolidation (C06) where If = Ii = 1.

8


Table 2: Zero-float multi-copy noisy BSC(e = 1/10) mutual information and parity work extraction
(Theorem 4.1), matching C08 at k = 2 and illustrating rapid convergence to the lower sandwich
branch k(1 − H2 (0.1)) − 1.
k

I(X; Y k ) (nats)

Wext /kB T

Wext /(kB T ln 2)

2 (C08) [0.514374, 0.514375] [0.221753, 0.221754]
3 [0.597782, 0.597783]
[0.506410, 0.506411]
4 [0.639039, 0.639040]
[0.833217, 0.833218]
5 [0.663279, 0.663280]
[1.177041, 1.177042]
8 [0.687526, 0.687527]
[2.256987, 2.256988]
10 [0.691280, 0.691281]
[2.989361, 2.989362]

5

[0.319922, 0.319923]
[0.730595, 0.730596]
[1.202078, 1.202079]
[1.698112, 1.698113]
[3.256144, 3.256145]
[4.312736, 4.312737]

Lower bound (bits) Upper bound (bits)
[0.319922, 0.319923]
[0.639845, 0.639846]
[1.124017, 1.124018]
[1.655022, 1.655023]
[3.248035, 3.248036]
[4.310044, 4.310045]

[0.531004, 0.531005]
[1.062008, 1.062009]
[1.593013, 1.593014]
[2.124017, 2.124018]
[3.717030, 3.717031]
[4.779039, 4.779040]

General m-Branch Weighted Speed Limit and Broadcast Scaling

To avoid the symbol overloading flagged in v1, we strictly distinguish the per-register contrast
b := 1 − 2e∗ ∈ [0, 1] from the total R-register contrast Btot := Rb = R(1 − 2e∗ ).
Theorem 5.1 (General m-Branch Weighted Thermodynamic Speed Limit and Broadcast Scaling).
Let m ≥ 1 be any finite number of event branches with nonnegative weights λ1 , . . . , λm ≥ 0 summing
P
to Λ := m
b=1 λb > 0.
(a) General m-Branch Square-Root-Free Composition: Suppose each branch satisfies
Σb , Ab , Lb ≥ 0 and the single-branch optimal-transport bound Σb Ab ≥ 2L2b [6]. Then
m
X

!

λb Σb

b=1

m
X

!

λ b Ab

≥ 2

b=1

m
X

!2

λb Lb

(12)

.

b=1

Equivalently, for branch-averaged entropy production Σ = Λ−1 b λb Σb and activity A =
P
P
Λ−1 b λb Ab , Σ A ≥ 2(Λ−1 b λb Lb )2 . Equality holds if and only if Σb Ab = 2L2b for all active branches (λb > 0) and Σb Ac = Σc Ab for all active pairs (b, c).
P

(b) Equiprobable Two-Branch Corollary: For m = 2, λ0 = λ1 = 1, 2Σ = Σ0 +Σ1 , 2A = A0 +A1 ,
2 = R2 b2 .
and L0 + L1 ≥ Btot , (12) specializes to 2Σ A ≥ Btot
(c) Exact Factor-R Parallel-vs.-Sequential Broadcast Advantage: Under a shared deadline
τ > 0 and per-register activity cap acap > 0 (so 2acap τ > 0), parallel broadcasting uses
2
2
total activity Apar = Racap τ , giving Σmin
par = Btot /(2Apar ) = Rb /(2acap τ ), whereas sequential
writing of R registers over windows τ /R yields per-register activity acap τ /R, giving Σmin
seq =
R · b2 /(2acap τ /R) = R2 b2 /(2acap τ ) = R Σmin
.
par
(d) Zero-Gap Thermal Permutation Invariance and (Dc , Mpol ) Swapping: Representing
branch probabilities (p0 , p1 ) with denominator D > 0, define Dc := p0 −p1 and Mpol := p0 +p1 −D.
′ ) = (M
′
′
Under the controlled flip (p0 , p1 ) 7→ (p0 , D − p1 ), (Dc′ , Mpol
pol , Dc ) and |Dc | + |Mpol | =
′
′
|Dc | + |Mpol |. At half-filling (D = 2m and p0 = p1 = m), Dc = Mpol = Dc = Mpol = 0.
Proof. (a) For every pair (b, c) ∈ {1, . . . , m}2 , nonnegativity of (Σb Ac − Σc Ab )2 yields
(Σb Ac + Σc Ab )2 = (Σb Ac − Σc Ab )2 + 4(Σb Ab )(Σc Ac ) ≥ 4(2L2b )(2L2c ) = (4Lb Lc )2 .
Since both Σb Ac + Σc Ab and 4Lb Lc are nonnegative, monotonicity of x 7→ x2 on [0, ∞) (proved
constructively in Lean over N via nat_le_of_sq_le_sq without real square roots) gives Σb Ac +
Σc Ab ≥ 4Lb Lc (cross_term_speed_limit_nat). Expanding the product and grouping diagonal and
off-diagonal pairs:
m
X
b=1

!

λ b Σb

m
X

!

λ c Ac

=

c=1

m
X

λ2b Σb Ab +

b=1

≥

m
X

λb λc (Σb Ac + Σc Ab )

X
1≤b<c≤m

2λ2b L2b +

b=1

X
1≤b<c≤m

9

4λb λc Lb Lc = 2

m
X
b=1

!2

λb Lb

,


(a) Emergence Speed Limit (R = 10, e * = 0.1, Btot = 8)

14

(b) Parallel vs. Sequential Scaling (b = 0.8, acapτ = 0.8)

2
Forbidden (2ΣA < Btot
)

min
Parallel broadcast Σpar
= 2aRbcapτ ∝ R

2
Asymptotic bound ΣA = 12 Btot
(Btot = 8)

min
R 2b 2
Sequential write Σseq
= 2a
∝ R2
cap τ

2

Minimum entropy production Σmin

16

Entropy production Σ

Constant-affinity f = 2 (coth 1 ≈ 1.3130)

12
10
8
C09 (saturated)
Σ = 4, A = 8

6
4
2

C10 (inadmissible)
2ΣA = 60 < 64

102

10 × penalty
Σseq = 40

101

C09 (R = 10)
Σpar = 4

100

0
2

4

6

8

10

12

14

16

18

20

2.5

Dynamical activity A

5.0

7.5

10.0

12.5

15.0

17.5

20.0

Redundancy R (disjoint record copies)

2
2 at R = 10, e∗ = 0.1 (B
Figure 2: (a) Emergence speed limit ΣA ≥ 12 Btot
tot = 8, Btot = 64), showing
the asymptotic boundary, constant-affinity f = 2 boundary (coth 1 ∈ [1.313035, 1.313036]), saturated
witness C09 (Σ = 4, A = 8), and ruled-out witness C10 (2ΣA = 60 < 64). (b) Exact factor-R
dissipation advantage of parallel broadcasting over sequential writing at b = 0.8 and acap τ = 0.8,
min
where C09 lies directly on the parallel curve at (R = 10, Σmin
par = 4) vs. Σseq = 40 (resolving the v1
Figure 2 right-panel label mismatch).

with equality iff every single-branch and cross-term inequality is an equality (Lean induction over arbitrary finite branch lists: general_m_branch_speed_limit). Parts (b)–(d) follow immediately and
are verified with full positivity and half-filling guards in Lean (see Table 3 for the four corresponding
exported theorems).

6

Exact Rational Enclosure Calculus and Lean 4.36.0 Formalization

Theorem 6.1 (Certified Rational Series Enclosures). Every transcendental function appearing in the
18 canonical certificates admits exact zero-float rational enclosures over Q with explicit error bounds:
(a) Logarithms (ln, log2 , H2 , g(δ), DKL , I(X; Y k )): Any x ∈ Q>0 reduces as x = 2k r with k ∈ Z
and r ∈ [2/3, 4/3] (uniquely on the half-open interval [2/3, 4/3)), where u = (r − 1)/(r +
1) satisfies |u| ≤ 1/5 (Lean: atanh_u_bound_on_reduced_interval). Truncating ln r =
P
2|u|2T +1
2m+1 /(2m + 1) at T terms incurs remainder |R | ≤
2 ∞
. Using the exact idenT
m=0 u
(2T +1)(1−u2 )
2
tity 2 = (4/3) (9/8) (Lean: ln2_range_reduction_identity) gives ln 2 = 2 ln(4/3) + ln(9/8)
with width < 10−25 at T = 24.
(b) Constant-Affinity Factor (f /2) coth(f /2): For f ∈ Q>0 , scaling y = f /2m ≤ 1/2 ensures
eξ ≤ e1/2 < 2 on [0, y], so Taylor truncation of ey at degree N has exact Lagrange remainder
0 ≤ RN ≤ 2y N +1 /(N + 1)!, and m-fold squaring brackets ef ∈ [E− , E+ ] with E− > 1. Since
x 7→ (x + 1)/(x − 1) is strictly decreasing on (1, ∞) (Lean: coth_ratio_antitone),
f
f
f E+ + 1
≤
coth
2 E+ − 1
2
2

 

≤

f E− + 1
.
2 E− − 1

(c) Critical Angle θc (δ) and π: Machin’s alternating series
√ π = 16 arctan(1/5)2− 4 arctan(1/239)
brackets π; exact integer Newton square root brackets e∗ ∈ [s− , s+ ] with s− ≤ e∗ ≤ s2+ ; and
P −1
(2n)!
(2N )!
x2N +1
2n+1 + R
the positive series arcsin x = N
N (0 ≤ RN ≤ 4N (N !)2 (2N +1) 1−x2 for
n=0 4n (n!)2 (2n+1) x
√
0 ≤ x ≤ 3/4) brackets θc (δ) = 2 arcsin e∗ .

10


Proof. (a) For r ∈ [2/3, 4/3], r + 1 ≥ 5/3 > 0 and 5|r − 1| ≤ r + 1, so |u| ≤ 1/5, and
|RT | = 2

∞
X
|u|2m+1
m=T

n

2m + 1

≤

∞
X
2
2|u|2T +1
.
|u|2m+1 =
2T + 1 m=T
(2T + 1)(1 − u2 )

ξ N +1

y
e y
1/2 < 2 (because e < 4), the Lagrange
(b) Since ey = N
n=0 n! + (N +1)! for some ξ ∈ (0, y) and e
remainder lies in [0, 2y N +1 /(N + 1)!]; antitonicity of (x + 1)/(x − 1) follows from (a + 1)(b − 1) − (b +
1)(a − 1) = 2(b − a) ≥ 0 for 1 < a ≤ b. (c) Alternating Leibniz error bounds hold for arctan(1/5)
and arctan(1/239), while monotonicity of 4n (n!)(2n)!
2 (2n+1) gives the geometric tail bound for arcsin.

P

Lean 4.36.0 Machine-Checked Core. The standalone zero-import Lean 4.36.0 development
(ThermoObjectivityCert.lean under lean/) compiles cleanly with zero warnings and passes our
automated #print axioms audit (scripts/audit_lean_axioms.py; full log in data/lean_axioms_
audit.txt), confirming:
THEOREM_COUNT=84 | FORBIDDEN_AXIOM_COUNT=0 | AXIOMS ⊆ {propext, Quot.sound}

with zero sorryAx, zero Classical.choice, zero Lean.ofReduceBool, zero Lean.trustCompiler,
and zero custom axioms. Table 3 catalogs the primary domain and certificate theorems alongside
their complete domain, positivity, and typing guards (explicitly fixing every guard omitted in v1).

7

Instrument Benchmarks (C13–C14) and Illustrative 310 K Dimensional Comparison (C15–C16)

Mode 4 of our certificate suite audits two physical instrument benchmarks from [1] alongside an
illustrative parametric dimensional comparison at T = 310 K. We state every constituent parameter
explicitly and separate energetics from resolution variance.
C13: Adiabatic Magnetic Drift Filter (Exact SI-2019 Kinematics and Monochromatic
Photon Ratio). Using exact SI-2019 rationals c = 299,792,458 m/s, h = 662,607,015 × 10−42 J · s,
kB = 1,380,649×10−29 J/K, and eq = 1,602,176,634×10−28 C for an 18.6 keV electron with axial drift
vz = 2.6×105 m/s in a B = 1 T field radiating total energy Erad = 0.66 meV at reference cyclotron frequency ν = 28 GHz over laboratory radius r = 10 m, both Lean 4 (cert_c13_si2019_drift_filter)
and src/verify_thermo_exact.py certify:
c
∈ [1153.047, 1153.048],
vz
hν
Tq =
∈ [1.3437, 1.3438] K,
kB

r
∈ [33.356, 33.357] ns,
c
Erad
∈ [5.6995, 5.6996].
hν

We emphasize that Erad /(hν) ∈ [5.6995, 5.6996] is the exact monochromatic photon-number ratio at
28 GHz; the higher ∼ 9-photon estimate quoted in [1] arises from integrating over a decelerating
chirp spectrum and is treated strictly as an unformalized external calculation in [1].
C14: Total-Absorption Calorimeter Resolution Variance Quadrature (Detector Resolution Benchmark, Not Energetics). Unlike C13, Certificate C14 audits a dimensionless
detector-resolution variance quadrature benchmark for a 20 GeV hadron shower (not a thermodynamic
work or dissipation bound). Defining the three independent relative energy-resolution components
explicitly as
σstoch = 1.20% = 65 %,

σconst = 0.40% = 25 %,

11

1
σnoise = 0.05% = 20
%,


(b) Parametric 310 K Benchmark: 1000 × vs. 2.562 ×

Extractable parity work Wext/(kBTln 2)

Idealized qubit rate P/ΔGATP (ATP/s at 310 K)

(a) Multi-Copy Noisy BSC Parity Extraction (Thm. 4.1)
5

Theorem 4.1 exact sandwich
Upper bound (k − 1)(1 − H2(e))
Lower bound max {(k − 1)(1 − H2(2e(1 − e))), k(1 − H2(e)) − 1}
Exact Wext(k, e)/(kBTln 2)

4

3

2

1
C08 (k = 2)
0.3199 bits

0
2

3

4

5

6

7

8

9

10

109
×2.562
(g(δ) factor)

108
×1000
(rate scaling)

107

106

105

4.70e+04
Reference flux 5 × 105 ATP/s

104
C15
Rγ = 106 s−1

Accessed noisy copies k (BSC flip rate e = 0.10)

1.20e+08

4.70e+07

*

e = 0.10

Intermediate
Rγ = 109 s−1
*

e = 0.10 (×1000)

C16
Rγ = 109 s−1
*

e = 0.01 (×2.562)

Figure 3: (a) Multi-copy noisy BSC(e = 0.10) parity work extraction Wext (k, e)/(kB T ln 2) (Theorem 4.1), matching C08 at k = 2 and tightly enclosed by the exact two-sided sandwich. (b) Illustrative
parametric dimensional benchmark at T = 310 K (C15 vs. C16 against 5 × 105 ATP/s), explicitly
showing that the 2561.88× jump decomposes into exactly 1000× from scaling Rγ (106 → 109 s−1 )
and only 2.5619× from g(δ) (1.267970 · · · → 3.248384 . . . ).
both Lean 4 (cert_c14_calorimeter_quadrature) and the zero-float verifier certify the exact
quadrature variance
2
2
2
2
σquad
= σstoch
+ σconst
+ σnoise
=

σquad ∈ [1.26589, 1.26590]%.

36
4
1
641 2
+
+
=
% = 1.6025 %2 ,
25 25 400
400

Comparing against a single-readout baseline σbase = 2.10%, the variance-reduction factor relative
to the quoted full-instrument dual-readout resolution σref = 1.29% is (2.10/1.29)2 = 4900/1849 ∈
2 − σ2
2
[2.6500, 2.6501] (accounting for a residual systematic variance σref
quad = 77/1250 = 0.0616 % ),
2 /σ 2
while the idealized quadrature variance reduction is σbase
quad = 1764/641 ∈ [2.7519, 2.7520].
C15–C16: Illustrative Parametric Dimensional Benchmark at T = 310 K (Explicit NonMechanistic Scope and Exact Multiplicative Decomposition). To provide an intuitive
order-of-magnitude scale for Chung’s idealized steady-state qubit-broadcast maintenance rate P =
138,064,900
R kB T ln(2) γ g(δ) [5, 1], we evaluate P/∆GATP at T = 310 K (kB T = 310 · 1,602,176,634
meV ≈
26.714 meV) using a standard physiological reference hydrolysis free energy ∆GATP = 500 meV and
compare it dimensionally against a reference single-mitochondrion ATP flux of 5 × 105 ATP/s [8].
Explicit disclaimer: This comparison is strictly an illustrative parametric dimensional benchmark;
no mechanistic biophysical derivation connects cellular or mitochondrial kinetics to a re-thermalizing
qubit broadcast register, and we make no claim of establishing a biological “Objectivity Horizon.”
Crucially, evaluating C15 (R = 100, γ = 104 s−1 , e∗ = 0.10) yields P15 /∆GATP ∈
[46,956.856, 46,956.857] ATP/s (0.0939× the reference flux), whereas C16 (R = 1000, γ =
106 s−1 , e∗ = 0.01) yields P16 /∆GATP ∈ [1.202977 × 108 , 1.202978 × 108 ] ATP/s (240.60× the
reference flux). Both Lean 4 (cert_c15_c16_multiplicative_decomposition) and our exact
verifier certify the exact multiplicative decomposition of the ratio P16 /P15 ∈ [2561.8782, 2561.8783]
(Fig. 3b):
P16
R16 γ16
g(δ16 )
=
×
.
P15
R15 γ15
g(δ15 )
| {z }

| {z }

= 1000 (exact)

∈ [2.561878, 2.561879]

Thus 1000× of the jump is driven by scaling the macroscopic turnover rate Rγ (106 → 109 s−1 ),
while tightening e∗ from 0.10 to 0.01 contributes only a factor of 2.5619× via g(δ) (correcting the v1
prose attribution).
12


8

Complete 18-Certificate Audit and Reproducibility

Table 4 lists all 18 canonical certificates (C01–C16 upgrading v1 plus C17–C18 witnessing Zone III
relabeling and irrational-angle enclosure) together with their exact zero-float decimal brackets and
cryptographic SHA-256 prefixes from data/verification_report.json, whose canonical report
digest is
661a3d88b0e496d1dd6547219c4f01d09bfab58905d630041d8cd68dcf020f6c.
Self-Contained Deterministic Reproduction Commands. Every artifact is packaged directly
in this canonical bundle and reproduces deterministically via:
1. Lean 4.36.0 verification and axiom audit: lean lean/ThermoObjectivityCert.lean and
python3 scripts/audit_lean_axioms.py (84/84 theorems, 0 sorry, 0 Classical.choice,
log in data/lean_axioms_audit.txt).
2. Zero-float certificate audit: python3 src/verify_thermo_exact.py (AST_AUDIT = (0, 0,
0), 18/18 PASS, generating data/verification_report.json).
3. Adversarial pytest suite: pytest -q tests/test_thermo_exact.py (62/62 passing, including 18 adversarial forgery-rejection and boundary-guard tests across all four modes).
4. Vector figure regeneration and manifest integrity: python3 scripts/reproduce_
figures.py and SHA-256 verification against MANIFEST.sha256.
AI Assistance Disclosure and Licensing. Authored by Lluis Eriksson with AI-assisted mathematical drafting, standalone zero-import Lean 4.36.0 proof engineering, and exact-Q verification suite
development via Google Antigravity. All formal statements were machine-checked by the Lean 4.36.0
kernel and exact rational tests. Manuscript and figures are licensed CC-BY-4.0; metadata is licensed
CC0-1.0; Lean proofs, Python scripts, tests, and data artifacts are licensed MIT.

13


Table 3: Primary machine-checked Lean 4.36.0 theorems in lean/ThermoObjectivityCert.lean
(subset of the 84 exported theorems; all 84 verified with 0 sorry, 0 Classical.choice, 0 warnings).
Every domain, positivity, and typing guard is explicitly enforced.
Lean Theorem Identifier

Guards / Typing

Certified Statement

bsc_conv_comm, bsc_conv_assoc
bsc_bit_relabel_symmetry
bsc_inverse_identity_zone1
bsc_inverse_identity_zone3
misalignment_forbidden_band_
complete
misalignment_e1Star_strict_
antitone_q
misalignment_interval_
enclosure_bridge

e1 , q, q1 , q2 ∈ Q (or Z scaled)
e1 , de1 , q, dq ∈ Z
e∗ , q ∈ Q, 2q < 1 (de , dq > 0)
e∗ , q ∈ Q, 2q > 1 (de , dq > 0)
de1 , de > 0, 0 ≤ e1 ≤ de1 ,
e∗ < q < 1 − e∗
2e∗ < de , 2qi < di , q1 < q2

Commutativity and associativity of BSC convolution
eeff (1 − e1 , 1 − q) = eeff (e1 , q) (θ 7→ π − θ symmetry)
eeff (e∗1 (e∗ , q), q) ≈ e∗ (distinct denominators)
∗
∗
rel ∗
∗ ∗
eeff (erel
1 (e , q), q) ≈ 1 − e ; e1 (e , q) ≈ e1 (e , 1 − q)
e∗ < eeff (e1 , q) < 1 − e∗ across q < 1/2, q = 1/2,
q > 1/2
e∗1 (e∗ , q2 ) <Q e∗1 (e∗ , q1 ) (positive denominators)

0 ≤ q− ≤ q ≤ q+ < 12 ,
e∗− ≤ e∗ ≤ e∗+ ≤ 12 , q+ ≤ e∗−

0 ≤ e∗1 (e∗− , q+ ) ≤ e∗1 (e∗ , q) ≤ e∗1 (e∗+ , q− ) ≤ e∗+

bernoulli_var_monotone
staircase_excess_decreases_
with_steps
staircase_step_sandwich_ordered
discrete_cauchy_schwarz_list

a, b ∈ Q, a ≤ b ≤ 1/2
c1 ∈ Z, c1 ≥ 0,
0 < M1 ≤ M2 ∈ N
0 < q ≤ p ≤ 1/2 in Q
Arbitrary finite xs : List Z

a(1 − a) ≤Q b(1 − b)
c1 /M2 ≤Q c1 /M1
2
(p
p)] ≤Q (p − q)2 /[q(1 − q)]
P− q) /[p(1 − P
( xj )2 ≤ |xs|
x2j (inductive, any M )

discrete_m_step_energy_bound

Arbitrary schedule a0 :: rest

(a0 − aM )2 ≤ M

 w k−w
Pk
k
a b
= (a + b)k
Pkw=0 wk  w
k−w

PM

j=1

(aj−1 − aj )2

binom_theorem_int

∀k ∈ N, a, b ∈ Z

bsc_k_copy_mixture_normalized
bsc_two_copy_parity_bounds
access_threshold_impossibility,
..._tightness
noisy_k_copy_work_sandwich_alg
sector_second_law_erasure_and_
consolidation

∀k ∈ N, e, d ∈ Z
0 ≤ e, 2e ≤ d
1 ≤ Rmin ≤ R ∈ N

(e (d − e)
+ (d − e)w ek−w ) = 2dk
ed ≤ 2e(d − e) and 2[2e(d − e)] ≤ d2
k < kmin ⇒ R − k ≥ Rmin ; kmin = R − Rmin + 1 tight

1 ≤ k ∈ N, 0 ≤ h
ΣA ≥ 0

k(D − h) − D ≤ (k − 1)(D − h) with exact gap h
If = 0 ⇒ ΣεA ≥ Ii ; ΣA = 0, If = Ii ⇒ ΣεA = 0

cross_term_speed_limit_nat
general_m_branch_speed_limit
two_branch_speed_limit_
corollary
parallel_vs_sequential_
dissipation_ratio
zero_gap_permutation_no_record
controlled_flip_swaps_contrast_
and_polarization
agreement_upper_bound_scaled

Σi , Ai , Li ∈ N, Σi Ai ≥ 2L2i
Arbitrary bs : List Branch (N)
N, 2Σ = Σ0 + Σ1 , 2A = A0 + A1 ,
Btot ≤ L0 + L1
N, 0 < 2aτ , per-register b

ΣP
A1 ≥ 4L1 L2 (no
1 A2 + Σ2P
P square roots)
( λb Σb )( λb Ab ) ≥ 2( λb Lb )2
2 ≤ 2Σ A
Btot
Σpar (2aτ ) = Rb2 ∧ Σseq (2aτ ) = R2 b2 ⇒ Σseq = RΣpar

D = 2m, p0 = p1 = m
p0 , p 1 , D ∈ Z

′
Dc = Mpol = Dc′ = Mpol
=0
′
′
′ | = |D | + |M
Dc = Mpol , Mpol = Dc , |Dc′ | + |Mpol
c
pol |

D, e, R ∈ N, e ≤ D, 1 ≤ R

(D − e)R + eR ≤ DR (inductive in R)

ln2_range_reduction_identity
atanh_u_bound_on_reduced_
interval
coth_ratio_antitone
cert_c01_m20_staircase_
rational_bounds
cert_c01_fisher_rao_vs_uniform
cert_c02–cert_c13
cert_c14_calorimeter_quadrature

Exact Q
r ∈ Q, 2/3 ≤ r ≤ 4/3

(4/3)2 (9/8) ≈ 2
r + 1 > 0 and −1/5 ≤ (r − 1)/(r + 1) ≤ 1/5

x1 , x2 ∈ Q, 1 < x1 ≤ x2
Exact N (M = 20, e∗ = 1/10)

cert_c15_c16_multiplicative_
decomposition

Certified g15 , g16 brackets

(x2 + 1)/(x2 − 1) ≤Q (x1 + 1)/(x1 − 1)
Per-reg. rational sandwich
∈ (0.02129, 0.02130)..(0.02271, 0.02272)
copt
< cunif
and copt
1
1
1 /20 ∈ (0.02149, 0.02150)
Exact witnesses for C02, C03, C04, C08, C09, C10, C13
1.202 + 0.402 + 0.052 = 1.6025;
(2.1/1.29)2 = 4900/1849; ∆2sys = 0.0616
R16 γ16 /(R15 γ15 ) = 1000; g16 /g15 ∈ (2.5618, 2.5619)

w=0

Brackets for π2 − θc , ln 9
Exact Q/Z/N
Exact N

14

w


Table 4: Canonical 18-certificate zero-float suite (THERMO-OBJECTIVITY-CERT-2.0, 18/18 PASS, AST_
AUDIT = (0,0,0)). Full SHA-256 digests and exact rational inputs reside in data/verification_
report.json.
ID (Mode) Target Regime / Parameters

Exact Certified Output Brackets

SHA-256 (12)

C01 (M1)

Pointer (q = 0),
1
, M = 20
R = 10, e∗ = 10
1
1
Zone I q = 20 < e∗ = 10
,R=8
Critical boundary q = e∗ = 18 ,
R = 12
Zone II forbidden
1
9
q = 16 ∈ ( 10
, 10
)
Zone III relabel
1
q = 19
, e∗ = 10
,R = 8
20
Irrational θ = π6 ,

δ ∈ [0.468995, 0.468996], W∞ ∈ [5.310044, 5.310045],
W20 ∈ [5.630450, 5.630451]
Exact e∗1 = 1/18; Wopt /(kB T ln 2) ∈ [5.523652, 5.523653]
Exact e∗1 = 0; hits Landauer ceiling Wopt /(kB T ln 2) = 12

0dce1bc036c2

reachable = false; min(q, 1 − q) = 1/6 > 1/10

413046694f0d

e∗1 ∈ [0.03811978, 0.03811979]; Wopt ∈ [6.131167, 6.131168]

890d2266c481

Access threshold
R = 12, Rmin = 5, k = 7
Silent consolidation
R = 12, Rmin = 5, k = 8
Full erasure
R = 10, Rmin = 1, k = 10
Noisy k = 2 BSC(e = 0.1)
extraction

kmin = 8, can_reduce = false, 5 survive, Wext = 6kB T ln 2

98d57a89c653

can_reduce = true, ΣA = 0, If = Ii ⇒ ΣεA = 0

b13e9c62bd07

Wext = 9kB T ln 2, ΣεA = ln 2 (1 bit)

46196fce9f00

C02 (M1)
C03 (M1)
C04 (M1)
C17 (M1)
C18 (M1)

C05 (M2)
C06 (M2)
C07 (M2)
C08 (M2)
C09 (M3)
C10 (M3)
C11 (M3)
C12 (M3)
C13 (M4)
C14 (M4)
C15 (M4)
C16 (M4)

√
1
q = 2−4 3 , e∗ = 10
,R = 8

rel
Exact erel
1 = 1/18 (1 − e1 = 17/18); Wopt ∈ [5.523652, 5.523653] eb29d59296eb

Wext /kB T ∈ [0.221753, 0.221754], Ii ∈ [0.514374, 0.514375] nats 1f67f290e163

2 ; g(δ) ∈ [1.267970, 1.267971]
Speed-limit saturation
b = 45 , Btot = 8, 2ΣA = 64 = Btot
1
∗
R = 10, e = 10
2
Sub-bound witness Σ = 3, A = 10 admissible = false: 2ΣA = 60 < 64 = Btot
1
∗
High-fidelity e = 100 , f = 2
g(δ) ∈ [3.248384, 3.248385];
drive
(f /2) coth(f /2) ∈ [1.313035, 1.313036]
′
Zero-gap half-filling
g(δ) ∈ [0.396240, 0.396241]; Dc = Mpol = Dc′ = Mpol
=0
e∗ = 14 , p0 = p1 = 12

Drift filter (vz = 2.6 × 105 ,
28 GHz, 0.66 meV)
Calorimeter resolution
(1.20, 0.40, 0.05%)
310 K benchmark
(Rγ = 106 s−1 , e∗ = 0.10)
310 K benchmark
(Rγ = 109 s−1 , e∗ = 0.01)

c10108f74f8e
f9c5e6d93d2a

c/vz ∈ [1153.047, 1153.048], r/c ∈ [33.356, 33.357] ns,
Tq ∈ [1.3437, 1.3438] K
2
σquad
= 641
%2 , σquad ∈ [1.26589, 1.26590]%,
400
(2.1/1.29)2 ∈ [2.6500, 2.6501]
[46,956.856, 46,956.857] ATP/s (0.0939× ref. 5 × 105 ATP/s)

de65b4fe01aa
accfeec9948e
91a972910356
a074d808e6a9
d965971abf9d
7fa93c441d26
c76274e476e9

[1.202977 × 108 , 1.202978 × 108 ] ATP/s (1000 × Rγ × 2.5619 × g) 9e4c24e23e99

15


References
[1] Wonyong Chung. The thermodynamic budget of objectivity, 2026. arXiv:2611.34909v1.
[2] Harold Ollivier, David Poulin, and Wojciech H. Zurek. Environment as a witness: Selective
proliferation of information and emergence of objectivity in a quantum universe. Physical
Review A, 72(4):042113, 2005.
[3] Wojciech H. Zurek. Quantum darwinism. Nature Physics, 5(3):181–188, 2009.
[4] Rolf Landauer. Irreversibility and heat generation in the computing process. IBM Journal of
Research and Development, 5(3):183–191, 1961.
[5] Jordan M. Horowitz, Kevin Zhou, and Jeremy L. England. Minimum energetic cost to maintain
a target nonequilibrium state. Physical Review E, 95(4):042102, 2017.
[6] Naoto Shiraishi, Ken Funo, and Keiji Saito. Speed limit for classical stochastic processes.
Physical Review Letters, 121(7):070601, 2018.
[7] David A. Sivak and Gavin E. Crooks. Thermodynamic metrics and optimal paths. Physical
Review Letters, 108(19):190602, 2012.
[8] Lluis Eriksson. Geometry, membranes, and life as a resource boundary. AIRR.SCIENCE Record
ARR-2025-2AQXS44H6Z8GQAG2, 2025.
[9] Aaron D. Wyner and Jacob Ziv. A theorem on the entropy of certain binary sequences and
applications: Part I. IEEE Transactions on Information Theory, 19(6):769–772, 1973.
[10] Massimiliano Esposito and Christian Van den Broeck. Second law and Landauer principle far
from equilibrium. EPL (Europhysics Letters), 95(4):40004, 2011.

16
