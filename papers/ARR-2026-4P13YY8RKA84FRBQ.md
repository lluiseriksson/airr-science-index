# Multiscale Correlator Telescoping, Kotecky-Preiss Polymer Clustering, Coupling-Control Trichotomy, and Conditional Spectral-Gap Interfaces for 4D Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4P13YY8RKA84FRBQ/](https://airr.science/papers/ARR-2026-4P13YY8RKA84FRBQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4P13YY8RKA84FRBQ/ARR-2026-4P13YY8RKA84FRBQ-v2.pdf](https://airr.science/papers/ARR-2026-4P13YY8RKA84FRBQ/ARR-2026-4P13YY8RKA84FRBQ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4P13YY8RKA84FRBQ` (`v2`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice Yang-Mills theory, multiscale renormalization group, Kotecky-Preiss cluster expansion, asymptotic freedom, lattice animals, Osterwalder-Schrader transfer matrix, spectral gap, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.87/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264p13yy8rka84frbq.v2](https://n2t.net/ark:/77985/a1arr20264p13yy8rka84frbq.v2)

## How to Cite

> Lluis Eriksson (2026). Multiscale Correlator Telescoping, Kotecky-Preiss Polymer Clustering, Coupling-Control Trichotomy, and Conditional Spectral-Gap Interfaces for 4D Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-4P13YY8RKA84FRBQ (v2). https://airr.science/papers/ARR-2026-4P13YY8RKA84FRBQ/

```bibtex
@article{arr_2026_4p13yy8rka84frbq,
  author  = {Lluis Eriksson},
  title   = {{Multiscale Correlator Telescoping, Kotecky-Preiss Polymer Clustering, Coupling-Control Trichotomy, and Conditional Spectral-Gap Interfaces for 4D Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4P13YY8RKA84FRBQ (v2)},
  url     = {https://airr.science/papers/ARR-2026-4P13YY8RKA84FRBQ/},
}
```

## Abstract

We establish a self-contained, rigorously audited analytical framework connecting multiscale renormalization-group (RG) covariance decompositions, running-coupling control under asymptotic freedom, Kotecky-Preiss polymer clustering, and transfer-matrix spectral gaps for four-dimensional lattice gauge theories. This Version 2 manuscript thoroughly rewrites and corrects Version 1 (ai.viXra:2602.0088), resolving four structural defects identified during formal audit. First (Theorem 2.1), for F_0-measurable L^2 observables, we prove the exact law-of-total-covariance telescoping identity across nested coarse-graining filtrations and establish a k_*-uniform closed-form upper bound sum_{k=0}^{k_*-1} exp(-kappa R/a_k) <= exp(-kappa L(R/a_*)) / (1 - exp(-kappa L(L-1))) for all R >= a_* and L >= 2 via the sharp inductive bound L + L(L-1)(j-1) <= L^j. Second (Theorem 3.1), we prove the complete (A_0, p_*) trichotomy for the large-field suppression inequality A_0 g^{-2 p_*} >= 4 C_lf g^{-2} (sublinear breakdown as g -> 0, critical threshold A_0 >= 4 C_lf, and exact superlinear onset l_* = (4 C_lf/A_0)^{1/(p_*-1)}), explicitly refute Version 1 Proposition 4.1's infrared-free sign error g_k^{-2} >= g_0^{-2} + k b_0/2 under 4D SU(N) asymptotic freedom (c_1 = 2 beta_0 ln L = (11 N / (24 pi^2)) ln L > 0), and prove by backward telescoping induction that bare-coupling tuning u_0 = gamma_0^{-2} + c_1 k_* + (C_rem/c_1) ln(1 + c_1 gamma_0^2 k_*) maintains g_k <= gamma_0 for all 0 <= k <= k_* together with the physical two-loop O(ln ln eta^{-1}) upper bound on u_{k_*}. Third (Theorem 4.1), under site-pinned Kotecky-Preiss convergence with explicit constant C_0 = max(2, kappa_obs alpha_0), we refute Version 1's silent assumption supp(E[O | F_{k_*}]) subset supp(O) via the exact rational conditional expectation E[phi_0 | bar_phi] = bar_phi_0 - (1/7) bar_phi_1 + (1/7) bar_phi_2 on the 6-site (mu = 1) massive Gaussian ring (and geometric decay (1, -63/496, 1/62, -1/496, 0) on 16 sites), and prove double-sum polymer-clustering transfer to exponentially localized finite-support observables above the Klarner-Ruelle lattice-animal entropy threshold kappa_loc > ln(2 d e) with explicit rate tilde_m = min(m_*, kappa_loc - ln K_d - eps) > 0. Fourth (Theorem 5.1), we prove unconditionally via spectral-measure Chebyshev exclusion that exponential clustering on a dense core D subset Omega^perp forces ||T|_{Omega^perp}||_op <= exp(-m) and Delta >= m > 0, and assemble a transparently conditional 4D SU(N) lattice Yang-Mills interface on symmetric periodic tori under four explicit open hypotheses (H-R_beta), (H-P0'), (H-KP), and (H-LOC), keeping continuum temperedness OS0, general n-point OS4, and full O(4) rotational invariance OS1 explicitly open. Sixteen discrete algebraic, inductive, rational linear-system, and Bernoulli-contraction cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (artifacts/MultiscaleClusteringGap.lean, 0 sorry, 0 warnings, standard axioms only), corroborated by an AST-audited zero-float SymPy and 50-digit mpmath suite (artifacts/verify_zero_float.py).

## Full Text

AIRR.SCIENCE

·

ARR-2026-4P13YY8RKA84FRBQ v2

[Mathematical Physics]

16 Dec 2026

Multiscale Correlator Telescoping, Kotecký–Preiss
Polymer Clustering,
Coupling-Control Trichotomy, and Conditional
Spectral-Gap Interfaces
for 4D Lattice Yang–Mills Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

16 December 2026
AIRR Record ARR-2026-4P13YY8RKA84FRBQ (Version 2; supersedes v1, ai.viXra:2602.0088)

Abstract
We establish a self-contained, rigorously audited analytical framework connecting multiscale renormalization-group (RG) covariance decompositions, running-coupling control under
asymptotic freedom, Kotecký–Preiss polymer clustering, and transfer-matrix spectral gaps for
four-dimensional lattice gauge theories. This Version 2 manuscript thoroughly rewrites and
corrects Version 1 (ai.viXra:2602.0088), resolving four structural defects identified during
formal audit:
1. Exact multiscale covariance telescoping and uniform UV scale summation (Theorem 2.1):
for F0 -measurable L2 observables, we prove the exact law-of-total-covariance telescoping
identityPacross nested coarse-graining filtrations and establish a k∗ -uniform closed-form upper
k∗ −1 −κR/ak
bound k=0
e
≤ e−κL(R/a∗ ) /(1 − e−κL(L−1) ) for all R ≥ a∗ and L ≥ 2 via the sharp
exponent bound L + L(L − 1)(j − 1) ≤ Lj .
2. Sharp (A0 , p∗ ) trichotomy and correction of Version 1’s sign-reversed RG coupling bound
(Theorem 3.1): we prove the complete trichotomy for the large-field suppression condition
A0 g −2p∗ ≥ 4Clf g −2 (sublinear breakdown as g → 0, critical threshold A0 ≥ 4Clf , and
exact superlinear onset ℓ∗ = (4Clf /A0 )1/(p∗ −1) ), explicitly refute Version 1 Proposition 4.1’s
IR-free sign error gk−2 ≥ g0−2 + kb0 /2, and prove by backward telescoping induction that
bare-coupling tuning u0 = γ0−2 + c1 k∗ + (Crem /c1 ) ln(1 + c1 γ02 k∗ ) maintains both gk ≤ γ0
across all 0 ≤ k ≤ k∗ and the physical two-loop O(ln ln η −1 ) upper bound on uk∗ .
3. Exact Gaussian-ring delocalization witness and sharp double-sum localization transfer (Theorem 4.1): under site-pinned Kotecký–Preiss convergence with explicit constant C0 =
max(2, κobs α0 ), we refute Version 1’s silent assumption supp Õ ⊆ supp O by computing
the exact rational conditional expectation E[ϕ0 | ϕ̄] = ϕ̄0 − 17 ϕ̄1 + 17 ϕ̄2 on the 6-site
63
1
1
(µ = 1) massive Gaussian ring (and geometric decay 1, − 496
, 62
, − 496
, 0 on 16 sites), and
prove that P
polymer clustering transfers to exponentially localized finite-support observables F̃ = Y ∩SF ̸=∅ cY (F )OY whenever κloc > ln Kd (Kd = 2de), yielding explicit rate
m̃ = min(m∗ , κloc − ln Kd − ε) > 0.
4. Unconditional clustering-to-spectral-gap theorem and honest conditional 4D Yang–Mills
interface (Theorem 5.1): we prove unconditionally via spectral-measure Chebyshev exclusion
that exponential clustering on a dense core D ⊂ Ω⊥ forces ∥T |Ω⊥ ∥op ≤ e−m and ∆ =
inf spec(H|Ω⊥ ) ≥ m > 0, while keeping the four non-perturbative 4D SU (N ) inputs (HRβ ), (H-P0’), (H-KP), and (H-LOC) strictly explicit as open conditional hypotheses (with
continuum temperedness OS0, general n-point OS4, and O(4) invariance OS1 explicitly
open).
All discrete algebraic, induction, rational linear-system, and Chebyshev-contraction cores are
machine-checked in standalone zero-Mathlib Lean 4.36.0 (16 theorems, zero sorry, zero warnings,

1


standard axioms only), accompanied by an AST-audited zero-float SymPy and 50-digit mpmath
verification suite.

1

Introduction and Scope Audit

A central architectural motif of constructive gauge theory [1, 2, 4, 7] is to separate the ultraviolet
(UV) weak-coupling renormalization-group (RG) flow from the infrared (IR) strong-coupling cluster
expansion at an intermediate physical length scale a∗ ∼ Λ−1
YM . If the effective measure at scale a∗
admits a convergent polymer representation satisfying the Kotecký–Preiss criterion [6, 3], and if
the conditional fluctuations integrated out between lattice spacing η = a0 and a∗ = Lk∗ η decay
exponentially at each scale ak , then one expects uniform exponential clustering and a strictly
positive transfer-matrix mass gap.
Version 1 of this record (ai.viXra:2602.0088, February 2026) sketched a conditional pipeline
along these lines, introducing a multiscale covariance telescoping identity, a coupling-control
proposition, a polymer-clustering transfer step, and a spectral-gap conclusion. A rigorous line-byline audit of Version 1 revealed four substantive mathematical defects that must be repaired before
the interface can serve as a reliable reference:
1. Sign reversal in RG coupling control (Version 1 Proposition 4.1). Version 1 asserted
gk−2 ≥ g0−2 + kb0 /2 as the RG flows from UV scale a0 = η to coarser scale ak = Lk η. That
inequality has the infrared-free sign: in asymptotically free 4D SU (N ) Yang–Mills theory
−2
11N
(β0 = 48π
by c1 := 2β0 ln L > 0
2 > 0), coarsening decreases the inverse coupling uk := gk
per step. To keep gk ≤ γ0 up to scale k∗ , the bare inverse coupling u0 must be tuned upward
linearly in k∗ plus a two-loop O(ln k∗ ) logarithmic buffer.
2. Missing measurability and unproved UV sum uniformity (Version 1 Sections 2
and 6). The covariance telescoping identity requires F, G to be F0 -measurable so that F0 = F
P ∗ −1 −κR/a
k requires an explicit k -uniform
and G0 = G almost surely, and the UV sum kk=0
e
∗
bound demonstrating that the prefactor does not diverge as η ↓ 0 (k∗ → ∞).
3. Silent local-support preservation and unstated animal entropy threshold (Version 1
Section 7). Conditioning a local observable Ox on block-averaged variables Fk∗ does not
preserve compact support: even for a 1D massive Gaussian free field, Õx = E[Ox | Fk∗ ] acquires
strictly nonzero, exponentially decaying tails on distant blocks. Furthermore, transferring
clustering across a double sum over localized clusters Y ∋ 0 and Z ∋ x requires an explicit
lattice-animal convergence margin κloc > ln Kd (Kd = 2de) and careful accounting of the
support-size factor |Y ||Z|.
4. Incomplete spectral-gap proof and boundary of OS axioms (Version 1 Section 8).
Version 1 invoked transfer-matrix clustering without a self-contained spectral-measure proof of
∥T |Ω⊥ ∥op ≤ e−m on a dense core D, and did not cleanly separate unconditional lattice reflection
positivity (lattice OS2/OS3) from conditional spectral-gap transfer and strictly open continuum
axioms (continuum temperedness OS0, general n-point OS4, and full O(4) covariance OS1).
Table 1 summarizes the complete Version 1 → Version 2 repair ledger and delineates what is
proved unconditionally here versus what remains an explicit conditional hypothesis for 4D SU (N )
Yang–Mills theory.

2

Exact Multiscale Covariance Telescoping and UV Scale Summation

Let (Ω, F, µ) be a probability space equipped with a finite decreasing filtration of sub-σ-algebras
F0 ⊇ F1 ⊇ · · · ⊇ Fk∗ ,
2

(1)


Table 1: Version 1 → Version 2 mathematical audit ledger and epistemic status classification.
Component

Version 1 Status /
Defect

Version 2 Resolution

Epistemic
Status

Multiscale
covariance
telescoping & UV
sum
Large-field
(A0 , p∗ ) condition

Missing
F0 -measurability; no
k∗ -uniform UV tail
constant
Treated qualitatively
without sharp boundary

Unconditional
(Lean Thms 1–4)

Asymptoticallyfree RG coupling
flow
Conditional
observable
localization

Sign-reversed
(uk ≥ u0 + kb0 /2, IR-free
sign!)
Silently assumed
supp Õ ⊆ supp O; no
animal threshold

Clustering ⇒
spectral gap

Cited without dense-core
spectral-measure proof

4D SU (N )
Yang–Mills mass
gap

Blended interface with
continuum OS axioms

Theorem 2.1: exact tower-property
identity + sharp
L + L(L − 1)(j − 1) ≤ Lj closed-form
UV sum bound
Theorem 3.1(a): complete sublinear /
critical / superlinear trichotomy with
exact onset ℓ∗
Theorem 3.1(b): refutation + exact
backward telescoping
(u0 = γ0−2 + c1 k∗ + Ccrem
ln(1 + c1 γ02 k∗ ))
1
Theorem 4.1(b)–(c): exact rational
Gaussian-ring refutation (M = 3:
w = (1, − 17 , 17 ); M = 8: geometric
decay) + double-sum transfer for
κloc > ln Kd
Theorem 5.1(a): self-contained 3-line
spectral-measure Chebyshev exclusion
proving ∆ ≥ m > 0
Theorem 5.1(b): explicit conditional
interface on (H-Rβ ), (H-P0’), (H-KP),
(H-LOC); continuum OS0, n-point OS4,
OS1 (O(4)) explicitly open

Unconditional
(Lean Thms 5–6)
Conditional on
(H-Rβ ) (Lean
Thms 7–8)
Unconditional
refutation +
conditional
transfer (Lean
Thms 9–12)
Unconditional
(Lean
Thms 13–15)
Conditional
interface (Clay
problem OPEN)

representing successive block-spin or gauge-covariant coarse-grainings at lattice spacings ak := Lk η
(k = 0, 1, . . . , k∗ ), where L ∈ Z≥2 is the blocking factor, η = a0 > 0 is the UV lattice spacing,
and a∗ := ak∗ = Lk∗ η is the fixed IR polymer scale. For any F, G ∈ L2 (Ω, F0 , µ), define the
coarse-grained observables
Fk := E[F | Fk ],

Gk := E[G | Fk ]

(0 ≤ k ≤ k∗ ).

(2)

Notice that F0 -measurability of F and G ensures F0 = F and G0 = G µ-a.s., and the tower property
yields E[Fk | Fk+1 ] = Fk+1 and E[Gk | Fk+1 ] = Gk+1 µ-a.s. for every 0 ≤ k < k∗ .
Theorem 2.1 (Exact Covariance Telescoping and Super-Exponential UV Scale Summation). Let
(Ω, F, µ) carry the decreasing filtration (1) and let F, G ∈ L2 (Ω, F0 , µ).
(a) Exact telescoping identity. With conditional covariances Cov(Fk , Gk | Fk+1 ) := E[Fk Gk |
Fk+1 ] − E[Fk | Fk+1 ]E[Gk | Fk+1 ], we have the exact identity
Cov(F, G) = Cov(Fk∗ , Gk∗ ) +

kX
∗ −1

E Cov(Fk , Gk | Fk+1 ) .


(3)

k=0

(b) Sharp exponent bound and k∗ -uniform UV summation. For every integer L ≥ 2 and
every integer j ≥ 1,
L + L(L − 1)(j − 1) ≤ Lj ,
(4)
with equality at j = 1 and j = 2. Consequently, for any κ > 0, any k∗ ≥ 1, and any physical
separation R ≥ a∗ = Lk∗ η,
kX
∗ −1

R
exp −κ
ak
k=0


exp −κL(R/a∗ )
.
≤
1 − exp −κL(L − 1)


3

(5)


In particular, the right-hand side is independent of k∗ and η, and decays exponentially in R/a∗
with effective UV rate cUV := κL.
Proof. Part (a). Since F, G ∈ L2 (Ω, F0 , µ), we have F0 = F and G0 = G µ-a.s., and by conditional
Jensen’s inequality Fk , Gk ∈ L2 (µ) so Fk Gk ∈ L1 (µ) for every k ∈ {0, . . . , k∗ }. By the tower
property, E[Fk ] = E[F ] and E[Gk ] = E[G] for every k, and
E Cov(Fk , Gk | Fk+1 ) = E E[Fk Gk | Fk+1 ] − Fk+1 Gk+1 = E[Fk Gk ] − E[Fk+1 Gk+1 ].


Summing over k = 0, . . . , k∗ −1 telescopes to E[F0 G0 ]−E[Fk∗ Gk∗ ] = E[F G]−E[Fk∗ Gk∗ ]. Subtracting
E[F ]E[G] = E[Fk∗ ]E[Gk∗ ] from both sides yields (3).
Part (b). We prove (4) by induction on j ≥ 1. At j = 1, both sides equal L. Assume
L + L(L − 1)(n − 1) ≤ Ln for some n ≥ 1. Multiplying by L ≥ 2 gives
Ln+1 ≥ L2 + L2 (L − 1)(n − 1)
= L + L(L − 1) + L · L(L − 1)(n − 1)


≥ L + L(L − 1) + L(L − 1)(n − 1) = L + L(L − 1)n,
since L ≥ 2 > 1 and L(L − 1)(n − 1) ≥ 0. This establishes (4) (machine-checked as Lean Theorem 3).
Now re-index j := k∗ − k ∈ {1, . . . , k∗ } so that R/ak = (R/a∗ )Lj . Since R/a∗ ≥ 1, multiplying (4)
by κ(R/a∗ ) and using (R/a∗ )(j − 1) ≥ j − 1 yields
κ

R
R
R
= κ Lj ≥ κL + κL(L − 1)(j − 1).
ak
a∗
a∗

Exponentiating and summing over j = 1, . . . , k∗ gives
kX
∗ −1
k=0

e−κR/ak ≤ e−κL(R/a∗ )

k∗
X

e−κL(L−1)(j−1) ≤

j=1

e−κL(R/a∗ )
,
1 − e−κL(L−1)

which is (5).
Remark 2.1 (Sharpness and role of F0 -measurability). Without F0 -measurability, the identity
(3) decomposes Cov(F0 , G0 ) rather than Cov(F, G), leaving an unaccounted sub-lattice conditional
covariance E[Cov(F, G | F0 )]. In lattice gauge theory at spacing η = a0 , F0 is the full σ-algebra of
link variables on Λη , so every lattice observable is F0 -measurable automatically.

3

Coupling-Control Trichotomy and Asymptotically-Free RG Recursion

In Balaban-type small-field/large-field decompositions [1], large-field regions carry a Peierls suppression exponent A0 g −2p∗ while the fluctuation-determinant and entropy cost scales as 4Clf g −2
(where Clf > 0 is a combinatorial lattice-dimension constant and p∗ > 0 encodes the large-field
threshold scaling). Simultaneously, the effective inverse squared coupling uk := gk−2 evolves along
the RG trajectory from UV scale a0 = η to IR scale ak∗ = a∗ . We resolve both mechanisms sharply
in Theorem 3.1.
Hypothesis 3.1 (Asymptotically-Free One-Loop RG Recursion (H-Rβ )). For 4D SU (N ) lattice
11N
Yang–Mills theory with one-loop beta coefficient β0 := 48π
2 > 0 and blocking factor L ∈ Z≥2 , define
the positive one-loop decrement per RG step
c1 := 2β0 ln L =

4

11N
ln L > 0.
24π 2

(6)


There exist constants γ0 ∈ (0, 1] and Crem > 0 (independent of η and finite volume Λ) such that
whenever uk := gk−2 ≥ γ0−2 at step k ∈ {0, . . . , k∗ − 1}, the next-scale running inverse coupling
satisfies
Crem
uk+1 = uk − c1 + rk ,
|rk | ≤
.
(7)
uk
Theorem 3.1 ((A0 , p∗ ) Trichotomy and Asymptotically-Free Coupling-Control Recursion). Let
A0 > 0, Clf > 0, p∗ > 0, and write ℓ := g −2 > 0.
(a) Exact (A0 , p∗ ) trichotomy. The large-field dominance inequality A0 ℓp∗ ≥ 4Clf ℓ exhibits three
mutually exclusive regimes:
• Sublinear (0 < p∗ < 1): fails for every ℓ > (A0 /(4Clf ))1/(1−p∗ ) ; in particular, dominance
always breaks down in the UV weak-coupling limit g ↓ 0.
• Critical linear (p∗ = 1): holds for all ℓ > 0 if and only if A0 ≥ 4Clf , independently of g.
−1/2
• Superlinear (p∗ > 1): holds for all ℓ ≥ ℓ∗ := (4Clf /A0 )1/(p∗ −1) (equivalently g ≤ ℓ∗ ) and
fails strictly for every 0 < ℓ < ℓ∗ .
(b) Refutation of Version 1 Proposition 4.1 and exact asymptotically-free recursion.
Under Hypothesis 3.1, whenever u0 ≥ γ0−2 and either r0 ≤ 0 or |r0 | < c1 (and inductively across
all steps 0 ≤ j < k whenever uj ≥ γ0−2 and |rj | < c1 , e.g. when Crem γ02 < c1 ), the running
inverse coupling satisfies u1 < u0 (resp. uk < u0 ), directly falsifying Version 1 Proposition 4.1’s
claimed universal lower bound uk ≥ u0 + kb0 /2 for all k ≥ 1. Instead, for any k∗ ≥ 1, tune the
bare inverse squared coupling at scale a0 = η to
u0 := γ0−2 + c1 k∗ +


Crem
ln 1 + c1 γ02 k∗ .
c1

(8)

Then under (7), every intermediate scale k ∈ {0, 1, . . . , k∗ } satisfies the uniform lower bound
uk ≥ γ0−2 + c1 (k∗ − k) +

kX
∗ −k

Crem
−2
m=1 γ0 + c1 m

≥ γ0−2

(so gk ≤ γ0 ),

(9)

and the terminal IR inverse coupling obeys the physical two-loop O(ln ln η −1 ) upper bound
γ0−2 ≤ uk∗ ≤ γ0−2 +


2Crem
ln 1 + c1 γ02 k∗ .
c1

(10)

Proof. Part (a). Dividing A0 ℓp∗ ≥ 4Clf ℓ by ℓ > 0 yields the equivalent inequality ℓp∗ −1 ≥ 4Clf /A0 .
When p∗ = 1, ℓ0 = 1, giving A0 ≥ 4Clf for all ℓ > 0. When p∗ > 1, x 7→ xp∗ −1 is strictly increasing
on (0, ∞), yielding ℓ ≥ (4Clf /A0 )1/(p∗ −1) = ℓ∗ and strict failure for 0 < ℓ < ℓ∗ . When 0 < p∗ < 1,
ℓ1−p∗ ≤ A0 /(4Clf ) fails for all ℓ > (A0 /(4Clf ))1/(1−p∗ ) .
Part (b). For the refutation, whenever u0 ≥ γ0−2 and either r0 ≤ 0 or |r0 | < c1 (with c1 > 0),
equation (7) gives u1 = u0 − c1 + r0 < u0 < u0 + b0 /2 for every b0 > 0 (and inductively uk < u0
whenever uj ≥ γ0−2 and |rj | < c1 for all 0 ≤ j < k; the discrete integer core ¬(u0 + c1 ≤ u1 ) under
u1 ≤ u0 − c1 and c1 ≥ 1 is machine-checked as Lean Theorem 8). To prove (9), first observe that
t 7→ (γ0−2 + c1 t)−1 is strictly decreasing on [0, ∞), so the right-endpoint Riemann sum obeys the
exact integral bound
k∗
X

Crem
S(k∗ ) :=
≤
−2
m=1 γ0 + c1 m

Z k∗
0

Crem
dt
−2
γ0 + c1 t

=


Crem
ln 1 + c1 γ02 k∗ .
c1

(11)

Hence (8) guarantees u0 ≥ γ0−2 + c1 k∗ + S(k∗ ), which is the base case k = 0 of (9). Inductively,
suppose (9) holds at some k ∈ {0, . . . , k∗ −1}, and set m := k∗ −k ≥ 1. Then uk ≥ γ0−2 +c1 m ≥ γ0−2 ,
so Hypothesis 3.1 applies and gives
|rk | ≤

Crem
Crem
≤ −2
.
uk
γ0 + c1 m
5


Peeling off the m-th term from the inductive sum S(m) = S(m − 1) + Crem /(γ0−2 + c1 m) (Lean
Theorem 7), we obtain
uk+1 = uk − c1 + rk ≥ γ0−2 + c1 m + S(m − 1) +

Crem
Crem
− c1 − −2
−2
γ0 + c1 m
γ0 + c1 m

= γ0−2 + c1 (m − 1) + S(m − 1),
completing the induction and yielding uk ≥ γ0−2 for all 0 ≤ k ≤ k∗ . Finally, telescoping (7) from
k = 0 to k∗ gives
kX
∗ −1
Crem
Crem
−2
2 
ln 1 + c1 γ0 k∗ +
uk∗ = u0 − c1 k∗ +
rk ≤ γ0 +
,
−2
c
γ + c1 (k∗ − k)
1
k=0 0
k=0
kX
∗ −1

and applying (11) a second time yields (10).
Remark 3.1 (Physical consistency with asymptotic freedom). Since k∗ = logL (a∗ /η), equation (8)
reproduces the exact one-loop bare coupling scaling g0−2 (η) = 2β0 ln(a∗ /η) + γ0−2 + O(ln ln(a∗ /η))
of 4D SU (N ) Yang–Mills theory (pinning uk∗ to a fixed η-independent value at scale a∗ in a
constructive RG corresponds to shooting u0 (η) inside the O(ln ln(a∗ /η)) window (10)). In contrast,
Version 1’s gk−2 ≥ g0−2 + kb0 /2 would have allowed a fixed η-independent bare coupling to become
arbitrarily weak in the infrared, violating asymptotic freedom.

4

Kotecký–Preiss Polymer Clustering, Exact Gaussian Delocalization Witness, and Double-Sum Localization Transfer

We now connect an infrared polymer gas at scale a∗ on a finite d-dimensional hypercubic domain
Λ—either a finite subset of Zd or a symmetric periodic torus (Z/(2M )Z)d , equipped with its
graph ℓ1 metric distΛ (which obeys the triangle inequality and has maximum vertex degree
≤ 2d)—to exponentially clustering correlation functions of coarse-grained finite-support observables
F̃ := E[F | Fk∗ ].
Hypothesis 4.1 (Site-Pinned Kotecký–Preiss Polymer Representation (H-KP)). At the IR scale
a∗ , the partition function of the coarse effective measure µ∗ on a finite domain Λ (subset of
Zd or periodic torus (Z/(2M )Z)d in a∗ -units) admits an abstract polymer representation ZΛ =
P
Q
Γ compat. γ∈Γ w(γ) over a family P of finite nonempty connected clusters (polymers) γ ⊂ Λ,
where incompatibility γ ≁ γ ′ is overlap (γ ∩ γ ′ =
̸ ∅). There exist constants α0 > 0, m∗ > 0, and
κobs > 0 (uniform in Λ and η) such that:
(i) Site-pinned Kotecký–Preiss criterion: for every lattice site u ∈ Λ,
X

|w(γ)| exp α0 |γ| + m∗ d∗ (γ) ≤ α0 ,

(12)


γ∈P: γ∋u

where d∗ (γ) ≥ diamΛ (γ) denotes the minimal spanning-tree distΛ -length of γ (for connected
nearest-neighbor polymers, d∗ (γ) = |γ| − 1). Note that summing (12) over u ∈ γ0 (Lean
P
′
′
Theorem 11) immediately implies γ ′ ∩γ0 ̸=∅ |w(γ ′ )|eα0 |γ |+m∗ d∗ (γ ) ≤ α0 |γ0 | for every finite
subset γ0 ⊂ Λ, whether or not {u} ∈ P.
(ii) Ursell observable-truncation bound: for any finite nonempty disjoint subsets Y, Z ⊂ Λ and any
bounded observables OY , OZ supported on Y, Z respectively, the connected correlation obeys
the standard cluster-expansion truncation bound [6, 3]
Covµ∗ (OY , OZ ) ≤ κobs ∥OY ∥∞ ∥OZ ∥∞

X

X

u∈Y

X conn.
u∈supp X, supp X∩Z̸=∅

ϕT (X)

Y

|w(γ)|,

(13)

γ∈X

where the inner sum runs over all connected multisets (clusters) X of polymers in P whose
S
union supp X := γ∈X γ contains u and intersects Z, and ϕT (X) is the Ursell function of X.
6


Hypothesis 4.2 (Exponentially Localized Connected-Animal Expansion (H-LOC)). For every
continuous bounded local gauge-invariant observable F supported in a finite nonempty union
SF ⊂ Λ of a∗ -blocks (in a∗ -units), the coarse-grained observable F̃ := E[F | Fk∗ ] admits an
absolutely convergent decomposition over finite connected lattice animals Y ⊂ Λ intersecting SF ,
F̃ =

X

cY (F ) OY ,

∥OY ∥∞ ≤ 1,

(14)

Y ⊂Λ conn.
Y ∩SF ̸=∅

where each OY is supported on Y , and there exist a universal decay rate κloc > ln Kd (Kd := 2de,
the Klarner–Ruelle lattice-animal entropy constant for graphs of maximum degree ≤ 2d) and
a support-dependent constant Cloc (F ) < ∞ (uniform in Λ and η, and invariant under lattice
translations F 7→ τx F ) such that
|cY (F )| ≤ Cloc (F ) exp −κloc |Y |

∀ Y ⊂ Λ conn. with Y ∩ SF ̸= ∅.


(15)

Theorem 4.1 (KP Polymer Clustering, Gaussian-Ring Delocalization Refutation, and Double–
Sum Localization Transfer). Let Λ be either a finite subset of Zd or a symmetric periodic torus
(Z/(2M )Z)d with graph ℓ1 metric distΛ , and let Kd := 2de.
(a) Volume-uniform polymer clustering (Kotecký–Preiss). Under Hypothesis 4.1, set the
explicit constant

C0 := max 2, κobs α0 ≥ 2
(16)
(uniform in Λ and η). Then for all finite nonempty subsets Y, Z ⊂ Λ (disjoint or overlapping;
if either subset is empty the observable is constant and Covµ∗ = 0 trivially) and all bounded
observables OY , OZ supported on Y, Z respectively,
Covµ∗ (OY , OZ ) ≤ C0 min(|Y |, |Z|) ∥OY ∥∞ ∥OZ ∥∞ exp −m∗ distΛ (Y, Z)


(17)

≤ C0 |Y ||Z| ∥OY ∥∞ ∥OZ ∥∞ exp −m∗ distΛ (Y, Z) .


(b) Exact rational refutation of compact-support preservation under block conditioning.
Consider the 6-site periodic 1D massive Gaussian free field with precision matrix Qij =
(2 + µ2 )δij − 1(i−j) mod 6∈{1,5} (equivalently distZ/6Z (i, j) = 1) at µ = 1 and M = 3 block
averages ϕ̄m := 12 (ϕ2m + ϕ2m+1 ) (m = 0, 1, 2). Then the exact conditional expectation of the
single-site field ϕ0 given ϕ̄ = (ϕ̄0 , ϕ̄1 , ϕ̄2 ) is
E[ϕ0 | ϕ̄] = ϕ̄0 −

1
1
ϕ̄1 + ϕ̄2 .
7
7

(18)

In particular, both non-local coefficients w1 = − 17 and w2 = + 17 are strictly nonzero, refuting
the assumption supp E[O | Fk∗ ] ⊆ supp O used silently in Version 1 Section 7. On the 16-site
(M = 8, µ = 1) ring, the exact rational weights decay geometrically with base ≈ 1/8:
1
63 1
,
, −
, 0 ,
(w0 , w1 , w2 , w3 , w4 ) = 1, −
496 62
496


w8−m = −wm (1 ≤ m ≤ 3).

(19)

(c) Sharp double-sum localization-to-clustering transfer. Assume Hypotheses 4.1 and 4.2
with κloc > ln Kd . For any ε ∈ (0, κloc − ln Kd ), define the effective IR clustering rate
q := Kd exp −(κloc − m̃) ≤ e−ε < 1. (20)

m̃ := min m∗ , κloc − ln Kd − ε > 0,


Then for all continuous bounded local observables F, G supported on arbitrary finite nonempty
unions SF , SG ⊂ Λ of a∗ -blocks, uniformly in Λ and η,
Covµ∗ (F̃ , G̃) ≤ C0 |SF ||SG | Cloc (F )Cloc (G)


q
(1 − q)2

2

exp −m̃ distΛ (SF , SG ) .


(21)

In particular, when SF = {x} and SG = {y} are single a∗ -blocks, |SF | = |SG | = 1 and
distΛ (SF , SG ) = distΛ (x, y).
7


Proof. Part (a). By the Kotecký–Preiss cluster expansion theorem [6] (see also Fernández–
Procacci [3]), the site-pinned condition (12) implies that for every lattice site u ∈ Λ (adding
a dummy zero-weight test vertex {u} incompatible with {γ ∈ P : γ ∋ u} yields the same criterion
with right-hand side α0 ), the pinned cluster sum obeys

X

ϕT (X) 

X conn.
u∈supp X







|w(γ)| expm∗

Y

γ∈X

X

d∗ (γ) ≤ α0 .

γ∈X

When Y ∩ Z = ∅, let X be any connected cluster with u ∈ supp X (for some u ∈ Y ) and
supp X ∩ Z ̸= ∅. Extract a simple (loop-free) path of distinct polymer occurrences γi1 , . . . , γis in
the multiset X such that u ∈ γi1 , γis ∩ Z =
̸ ∅, and γit ∩ γit+1 =
̸ ∅ for 1 ≤ t < s. Because the path
is simple, each occurrence is counted at most once, so by the distΛ triangle inequality
distΛ (Y, Z) ≤ distΛ (u, Z) ≤

s
X

diamΛ (γit ) ≤

t=1

X

d∗ (γ),

γ∈X

with zero bridging slack. Multiplying and dividing each summand in (13) by exp(m∗
exp(m∗ distΛ (Y, Z)) and summing over u ∈ Y (Lean Theorem 11) gives

γ∈X d∗ (γ)) ≥

P

Covµ∗ (OY , OZ ) ≤ κobs α0 |Y | ∥OY ∥∞ ∥OZ ∥∞ e−m∗ distΛ (Y,Z) .
Symmetrizing in (Y, Z) replaces |Y | by min(|Y |, |Z|). When Y ∩ Z ̸= ∅, distΛ (Y, Z) = 0 and
the elementary bound | Covµ∗ (OY , OZ )| ≤ 2∥OY ∥∞ ∥OZ ∥∞ is covered immediately because C0 =
max(2, κobs α0 ) ≥ 2 and min(|Y |, |Z|) ≥ 1. Since min(|Y |, |Z|) ≤ |Y ||Z|, both inequalities in (17)
follow.
Part (b). Because (ϕ, ϕ̄) is jointly centered Gaussian with ϕ̄ = Bϕ and Σ = Q−1 , the linear
regression theorem yields E[ϕ0 | ϕ̄] = w⊤ ϕ̄ where w = (BΣB ⊤ )−1 (BΣe0 ). For M = 3 (6 sites,
µ = 1), exact rational inversion of the circulant 6 × 6 matrix Q gives
10 3 3
1 

BΣB ⊤ =
 3 10 3  ,
32
3 3 10


10
1  
BΣe0 =
 2 .
32
4







Clearing the common factor 1/32 and scaling by 7 yields the integer system
7w0
70
10 3 3


  
 3 10 3  7w1  = 14 ,
28
3 3 10
7w2










whose unique solution is (7w0 , 7w1 , 7w2 ) = (7, −1, 1) (machine-checked as Lean Theorem 9),
establishing (18). The antisymmetry w1 = −w2 arises because ϕ0 is the left site of block 0, adjacent
to block 2 rather than block 1; the same reflection symmetry about the midpoint of block 0 gives
w8−m = −wm and hence w4 = 0 on the 16-site ring (19), verified by exact rational arithmetic in
verify_zero_float.py.
Part (c). Expanding (14) bilinearly for arbitrary finite nonempty subsets SF , SG ⊂ Λ (without
assuming translation invariance of the finite-volume measure µ∗ ) and applying (17) together with
∥OY ∥∞ , ∥OZ ∥∞ ≤ 1 gives
Covµ∗ (F̃ , G̃) ≤

X

X

|cY (F )| |cZ (G)| C0 |Y ||Z| e−m∗ distΛ (Y,Z) .

Y ⊂Λ conn. Z⊂Λ conn.
Y ∩SF ̸=∅ Z∩SG ̸=∅

For any connected lattice animals Y, Z ⊂ Λ with Y ∩ SF ̸= ∅ and Z ∩ SG ̸= ∅, pick u0 ∈ Y ∩ SF ,
v0 ∈ Z ∩ SG , and u ∈ Y, v ∈ Z attaining distΛ (Y, Z) = distΛ (u, v). Since Y and Z are connected,
8


distΛ (u0 , u) ≤ |Y | − 1 < |Y | and distΛ (v, v0 ) ≤ |Z| − 1 < |Z| (replacing |Y | − 1 by |Y | simply
discards a harmless factor e−2m̃ ). By the distΛ triangle inequality,
distΛ (SF , SG ) ≤ distΛ (u0 , v0 ) ≤ distΛ (u0 , u)+distΛ (u, v)+distΛ (v, v0 ) ≤ |Y |+distΛ (Y, Z)+|Z|.
Since 0 < m̃ ≤ m∗ and distΛ (Y, Z) ≥ 0, Lean Theorems 10 and 12 yield
m̃ distΛ (SF , SG ) ≤ m̃|Y | + m∗ distΛ (Y, Z) + m̃|Z|
e−m∗ distΛ (Y,Z) ≤ e−m̃ distΛ (SF ,SG ) em̃|Y | em̃|Z| .

=⇒

Because every vertex of Λ (whether a subset of Zd or a periodic torus (Z/(2M )Z)d ) has degree
at most 2d, the Klarner–Ruelle bound [5, 8] states that at most aΛ (n) ≤ (2de)n = Kdn connected
lattice animals of size n contain any fixed site u0 ∈ Λ. Hence at most |SF |Kdn connected animals
Y ⊂ Λ of size n intersect SF (and similarly |SG |Kdn intersect SG ). Combining this with (15) and
q = Kd e−(κloc −m̃) ≤ e−ε < 1, the double sum factorizes cleanly:
Covµ∗ (F̃ , G̃) ≤ C0 |SF ||SG |Cloc (F )Cloc (G) e−m̃ distΛ (SF ,SG )

∞
X

!2

n qn

n=1

q
= C0 |SF ||SG |Cloc (F )Cloc (G)
(1 − q)2


using the exact identity

5

P∞

n=1 nq

2

e−m̃ distΛ (SF ,SG ) ,

n = q/(1 − q)2 for 0 < q < 1.

Unconditional Spectral-Gap Transfer and Conditional 4D Yang–
Mills Interface

We first prove unconditionally that exponential clustering on a dense core of the vacuum-orthogonal
subspace forces a strictly positive transfer-matrix spectral gap, and then assemble the exact
conditional interface for 4D SU (N ) lattice Yang–Mills theory.
Hypothesis 5.1 (Uniform Scale-by-Scale Conditional Covariance Decay (H-P0’)). There exists
a universal decay rate κ > 0 (uniform in η, Λ, k), and for every pair of continuous bounded local
gauge-invariant observables F, G supported in finite nonempty unions SF , SG ⊂ Λ of a∗ -blocks
(where Λ is a finite subset of Z4 or a symmetric periodic torus (Z/(2M )Z)4 ) there exists a constant
CUV (F, G) < ∞ (uniform in η, Λ, k, and invariant under lattice translations of G away from F ), such
that whenever the physical separation R := a∗ distΛ (SF , SG ) satisfies R ≥ a∗ and 0 ≤ k ≤ k∗ − 1,
E Cov(Fk , Gk | Fk+1 )


R
≤ CUV (F, G) exp −κ
ak


.

(22)

Theorem 5.1 (Unconditional Clustering-to-Gap Transfer and Conditional 4D Yang–Mills Assembly).
(a) Unconditional spectral-gap transfer. Let (H, Ω, T ) be a Hilbert space with unit vector Ω
and self-adjoint contraction 0 ≤ T ≤ I satisfying T Ω = Ω. Suppose there exist m > 0 and a
dense linear subspace D ⊂ Ω⊥ such that for every ψ ∈ D there is a constant Cψ < ∞ with
⟨ψ, T n ψ⟩ ≤ Cψ e−mn

∀ n ∈ Z≥1 .

(23)

Then ∥T |Ω⊥ ∥op ≤ e−m , i.e., spec(T |Ω⊥ ) ⊆ [0, e−m ]. Equivalently, the self-adjoint generator
H := − ln T (extended as +∞ on ker T ) has a strictly positive mass gap
∆ := inf spec H|Ω⊥
9


≥ m > 0.

(24)


(b) Conditional 4D SU (N ) Yang–Mills interface. Consider 4D SU (N ) lattice Yang–Mills
theory with the standard Wilson plaquette action on symmetric periodic tori ΛM := (Z/(2M )Z)4
(in a∗ -units) at lattice spacing η = L−k∗ a∗ (k∗ ≥ 0; with bare coupling tuned via (8) for k∗ ≥ 1).
Assume Hypotheses 3.1 (H-Rβ ), 5.1 (H-P0’), 4.1 (H-KP) (at scale a∗ ), and 4.2 (H-LOC) (with
κloc > ln K4 = ln(8e)). Let Θ denote the standard antilinear Osterwalder–Schrader site-plane
time reflection across x0 = 0 (mapping x0 7→ −x0 on a∗ -block coordinates and taking complex
conjugates, with a∗ -blocks aligned to {x0 ≥ 0}). Then:
(i) For every pair of continuous bounded local gauge-invariant observables F, G supported
in finite nonempty unions SF , SG ⊂ ΛM of a∗ -blocks with physical separation R :=
a∗ distΛM (SF , SG ) ≥ a∗ , we have the η- and M -uniform exponential clustering bound
"

q
Covη,ΛM (F, G) ≤ C0 |SF ||SG |Cloc (F )Cloc (G)
(1 − q)2


2

CUV (F, G)
+
1 − e−κL(L−1)

#

(25)

× exp −mphys R ,


where mphys := min(m̃, κL)/a∗ > 0 (Lean Theorem 16; for k∗ = 0 the UV term is empty
and (25) holds trivially with the IR term alone).
(ii) Passing at fixed η = L−k∗ a∗ to a subsequential weak∗ infinite-volume limit M → ∞ (ΛM ↑
Z4 , which exists by compactness of SU (N ) on lattice links), the limiting lattice measure
preserves Osterwalder–Seiler reflection positivity [7] (lattice OS2 and OS3) and inherits
(25) for all continuous bounded local gauge-invariant observables with distZ4 (SF , SG ) ≥ 1
k∗
(without wrap-around). Let Ta∗ := e−a∗ H = TηL be the positive self-adjoint Osterwalder–
Schrader transfer matrix advancing Euclidean time by one physical block step a∗ . Because
finite linear combinations of centered finite-support positive-time continuous bounded gaugeinvariant observables [F − ⟨F ⟩] form a dense subspace D ⊂ Ω⊥ in the infinite-volume lattice
Osterwalder–Schrader Hilbert space HOS , Part (a) applied to T = Ta∗ with m = mphys a∗
yields the η-uniform physical spectral gap
∆phys := inf spec H|Ω⊥


= −

1
ln Ta∗ |Ω⊥ op ≥ mphys > 0.
a∗

(26)

Moreover, on any subsequential continuum limit η ↓ 0 conditioned additionally on:
(A) existence of a limiting Osterwalder–Schrader state satisfying continuum OS0–OS3; and
(B) existence of a dense linear subspace Dcont ⊂ Ω⊥
cont of centered positive-time limiting
states ψ each realized via continuous bounded local lattice approximants Fη obeying
Covη (ΘFη , τna∗ e0 Fη ) → ⟨ψ, Tan∗ ψ⟩cont (∀ n ≥ 1) together with η-uniform constants
supη |SFη |Cloc (Fη ) < ∞, supη |SΘFη |Cloc (ΘFη ) < ∞, and supη CUV (ΘFη , τna∗ e0 Fη ) <
∞ (uniform in n ≥ 1),
the exponential decay bound (25) persists for pairs of continuum observables realized by
such η-uniform approximants, and the physical mass gap (26) persists in the continuum.
Proof. Part (a). Since T is self-adjoint with 0 ≤ T ≤ I and T Ω = Ω, the orthogonal complement
Ω⊥ is T -invariant and T1 := T |Ω⊥ is a self-adjoint operator with spec(T1 ) ⊆ [0, 1]. Let E(·) be
the projection-valued spectral measure of T1 on [0, 1], and for ψ ∈ D let µψ (·) := ⟨ψ, E(·)ψ⟩
be the associated finite positive Borel measure. Fix any ε > 0 and set Aε := [e−m + ε, 1]. By
Chebyshev/Markov’s inequality for λ 7→ λn ≥ 0,
(e−m + ε)n µψ (Aε ) ≤

Z
[0,1]

λn dµψ (λ) = ⟨ψ, T n ψ⟩ ≤ Cψ e−mn

Hence
0 ≤ µψ (Aε ) ≤ Cψ

e−m
e−m + ε
10

!n

−→ 0

as n → ∞,

(∀ n ≥ 1).


where the discrete Bernoulli convergence bound for integer ratios p/q < 1 is machine-checked in
Lean Theorems 13 and 14. Thus ∥E(Aε )ψ∥2 = µψ (Aε ) = 0, i.e., E(Aε )ψ = 0 for every ψ ∈ D.
Because E(Aε ) is a bounded orthogonal projection and D is dense in Ω⊥ , E(Aε ) = 0 on all of Ω⊥ .
Taking the countable union over ε = 1/r (r ∈ Z≥1 ) gives E((e−m , 1]) = 0, so spec(T1 ) ⊆ [0, e−m ]
and ∥T1 ∥op ≤ e−m . By the functional calculus for H = − ln T on (ker T )⊥ (with ker T corresponding
to energy +∞ > m), spec(H|Ω⊥ ) ⊆ [m, ∞), proving (24).
Part (b). For k∗ ≥ 1, Theorem 3.1(b) ensures that the bare-coupling tuning (8) maintains
gk ≤ γ0 across all 0 ≤ k ≤ k∗ . Theorem 2.1(a) decomposes Covη,ΛM (F, G) into the IR term
Covµ∗ (Fk∗ , Gk∗ ) plus the k∗ conditional fluctuation terms (for k∗ = 0, the UV sum is empty).
Bounding the IR term by Theorem 4.1(c) (rate m̃/a∗ > 0) and the UV sum by Hypothesis 5.1
together with Theorem 2.1(b) (rate κL/a∗ > 0) yields (25) with mphys = min(m̃, κL)/a∗ > 0.
For (ii), fix η = L−k∗ a∗ and extract a subsequential weak∗ infinite-volume limit M → ∞ of the
periodic-torus measures on ΛM = (Z/(2M )Z)4 (by compactness of SU (N ) on lattice links). For
any fixed continuous bounded local gauge-invariant observables F, G on Z4 , once M exceeds the
diameter of SF ∪ SG , the torus distance distΛM (SF , SG ) equals distZ4 (SF , SG ) without wrap-around;
passing to the weak∗ limit preserves both Osterwalder–Seiler reflection positivity (0 ≤ Tη ≤ I)
and (25). Now let F be any continuous bounded local gauge-invariant observable supported in a
finite nonempty union SF of a∗ -blocks inside {x0 ≥ 0}, and let ψ := [F − ⟨F ⟩] ∈ D ⊂ Ω⊥ . Under
the antilinear site-plane time reflection Θ (which maps x0 7→ −x0 and takes complex conjugates)
and Euclidean time translation τna∗ e0 (n ∈ Z≥1 ), the support SΘF ⊂ {x0 ≤ 0} and the shifted
support Sτna∗ e0 F ⊂ {x0 ≥ na∗ } satisfy distZ4 (SΘF , Sτna∗ e0 F ) ≥ n ≥ 1, so their physical separation
is Rn ≥ na∗ ≥ a∗ . By Osterwalder–Schrader reflection positivity (with bilinear Cov(X, Y ) =
E[XY ] − E[X]E[Y ] and antilinear Θ, so ⟨[F − ⟨F ⟩], Tan∗ [F − ⟨F ⟩]⟩OS = Cov(ΘF, τna∗ e0 F )) and
translation invariance of the prefactors in (25),
⟨ψ, Tan∗ ψ⟩OS = Cov ΘF, τna∗ e0 F


≤ Cψ exp −(mphys a∗ )n


∀ n ∈ Z≥1 ,

with Cψ < ∞ independent of n (and independent of η whenever F = Fη satisfies the η-uniform
bounds in condition (B)). Since finite linear combinations of such centered positive-time continuous
bounded local observables are dense in Ω⊥ in the infinite-volume lattice Osterwalder–Schrader
Hilbert space (and by condition (B) on a continuum OS0–OS3 limit), Part (a) applied to T = Ta∗
with m = mphys a∗ yields ∥Ta∗ |Ω⊥ ∥op ≤ e−mphys a∗ , and scaling H = − a1∗ ln Ta∗ yields (26).
Remark 5.1 (Explicit epistemic boundary of the Yang–Mills Millennium Problem). Theorem 5.1(b)
is a strictly conditional structural interface. It does not prove the existence of a non-trivial continuum
4D SU (N ) Yang–Mills quantum field theory or establish an unconditional mass gap:
1. Unconditionally verifying Hypotheses (H-Rβ ), (H-P0’), (H-KP), and (H-LOC) (especially
bridging the weak-coupling Balaban UV regime to a strong-coupling IR polymer gas with
κloc > ln(8e) for arbitrary finite-support local observables) remains open.
2. Osterwalder–Seiler [7] proves lattice reflection positivity (lattice OS3) and permutation symmetry
(OS2), not continuum temperedness (OS0) or general n-point cluster decomposition (OS4).
Establishing continuum OS0, non-triviality, general n-point OS4, and full Euclidean O(4)
rotational invariance (OS1) on subsequential continuum limits all remain open.

6

Formal Verification in Lean 4.36.0 and Zero-Float Computational Audit

6.1

Standalone Lean 4.36.0 Formalization and Honest Scope Boundary

The companion artifact MultiscaleClusteringGap.lean compiles cleanly under Lean 4.36.0 with
zero Mathlib dependencies, zero sorry, and -DwarningAsError=true, using only standard axioms
(propext, Classical.choice, Quot.sound). Table 2 lists all 16 verified theorems and transparently
distinguishes substantive inductive/algebraic proofs from minimal integer-arithmetic sanity cores.
11


Table 2:
Inventory of the 16 machine-checked
MultiscaleClusteringGap.lean (zero sorry, zero warnings).

Lean

4.36.0

theorems

in

#

Lean Theorem Identifier

Mathematical Content

Proof Depth

1

telescoping_sum_exact

Inductive

2

cov_telescoping_core

3

uv_exponent_linear_lower_bound

4
5
6

geometric_sum_exact
critical_p1_trichotomy

7

af_coupling_telescoping_step

Exact
Pn−1 Z-telescoping
k=0 (fk − fk+1 ) = f0 − fn
Law-of-total-covariance algebraic
identity
Sharp L + L(L − 1)(j − 1) ≤ Lj for
L ≥ 2, j ≥ 1
PM −1
Exact (r − 1) j=0 rj + 1 = rM
∀ℓ ≥ 1, 4ℓ ≤ A0 ℓ ⇐⇒ 4 ≤ A0
Exact onset ℓ∗ = 4 for
p∗ = 2, A0 = Clf = 1
One-step AF cancellation of c1 and rk

8

af_coupling_sign_refutation

9

gaussian_3block_delocalization_witness

10

polymer_tree_triangle_bound

11
12

kp_single_site_implies_polymer_sum

13

spectral_chebyshev_strict_pow

14

bernoulli_ratio_divergence

15

two_state_transfer_matrix_gap

16

assembled_rate_positive

superlinear_p2_onset

double_sum_rate_margin

Refutes u1 ≥ u0 + c1 under
u1 ≤ u0 − c1
Unique solution (7, −1, 1) of cleared
3-block system
m̃d0x ≤ m̃dY + m∗ dY Z + m̃dZ
P
∀i, Si ≤ a =⇒
i∈Fin m Si ≤ am
Positivity of m̃ and margin
κloc − m̃ > ln Kd
Strict monotonicity pn < q n for
1 ≤ p < q, n ≥ 1
(p + n)pn ≤ pq n forcing (p/q)n → 0
Exact vacuum/excited spectrum of
[[a, b], [b, a]]
Positivity of min(mIR , cUV )

12

Algebraic
Inductive
(core)
Inductive
Bi-implication
Two-sided
bound
Arithmetic
core
Arithmetic
core
Exact Z3
system
Bilinear
inequality
Inductive
Arithmetic
core
Inductive
Inductive
(core)
Eigenvalue
core
Arithmetic
core


Scope boundary. The Lean development formally verifies the finite algebraic, inductive,
rational linear-system, and discrete Bernoulli-contraction cores of Theorems 2.1–5.1. Measuretheoretic conditional expectations on infinite-dimensional spaces, the full Kotecký–Preiss Ursellfunction convergence theorem, Klarner–Ruelle lattice-animal enumeration, and the continuous
Spectral Theorem for bounded self-adjoint operators are proved analytically in Sections 2–5 and
cross-checked computationally in Subsection 6.2. In particular, Theorems 7, 8, 12, and 16 are
minimal integer-arithmetic cores that certify sign consistency and inequality propagation rather
than full continuum measure theory.

6.2

AST-Audited Zero-Float SymPy and 50-Digit mpmath Verification

The companion script verify_zero_float.py starts with an AST self-audit rejecting any Python
float literal or float() call, and then runs exact rational checks (Fraction, sympy.Rational)
and 50-digit mpmath bounds across all four theorems. Table 3 reports the exact audited outputs.
Table 3: Audited zero-float exact rational and 50-digit mpmath verification benchmarks
(verify_zero_float.py).
Theorem / Check

Test Specification

Thm 2.1(a): 3-scale
telescoping

Cov(F, G) = − 4837
648 =
P1
CovIR + k=0 Rk (exact)
κ = 12 , R/a∗ = 1, truncated j = 1 . . . 59 vs. closed L = 2:
upper bound
0.52186594 ≤ 0.58197671;
L = 3:
0.23424053 ≤ 0.23482122;
L = 4:
0.13567075 ≤ 0.13567158
11
Superlinear p∗ = 10 , A0 = 1; sublinear
ℓ∗ = 410 = 1,048,576 (res.
1
25
p∗ = 2 , A0 = 10 (threshold 4 )
6.73 × 10−44 ); sublinear holds
at ℓ = 6, fails
∀ℓ ∈ {7, 10, 100, 104 }
−2
N = 3, L = 2, k∗ = 50, γ0 = 20, Crem = 2
Adverse
ln 2
(c1 = 33
≈
0.09656693,
shift
4.478836)
uk∗ = 20.450594 ≥ 20; benign
2
24π
uk∗ = 27.971216 ≤ 28.957672
Exact SymPy rational inversion for M = 3 (6 sites) M = 3: w = (1, − 71 , 17 );
63
1
1
and M = 8 (16 sites)
M = 8: (1, − 496
, 62
, − 496
, 0)
(w8−m = −wm )
Exact transfer-matrix check of volume-uniform
m∗ = − ln tanh( 15 ) =
1
−m∗ x
clustering (CovL ≤ 2e
) for J = 5 ,
1.6226481839889; exact
clustering bound uniform in L
L ∈ {20, 50, 200}, x ∈ {2, 5, 10}
(not a KP criterion check)
∆ = − ln( 35 ) =
4 × 4 positive symmetric T with
3 1 1
spec(T ) = {1, 5 , 4 , 10 }
0.5108256237659907; ratio err
(n = 40, 80): 1.72 × 10−18

Thm 2.1(b): UV sum
bound

Thm 3.1(a): (A0 , p∗ )
trichotomy
Thm 3.1(b): AF
SU (3) recursion
Thm 4.1(b): Gaussian
ring (µ = 1)
Thm 4.1(a)
benchmark: solvable
1D Ising ring
Thm 5.1(a):
Transfer-matrix gap

7

Verified Output (Exact /
50-dps)

8-outcome exact Fraction probability space,
nested block sizes 1, 2, 4

Open Problems and Outlook

Closing the gap between the conditional interface of Theorem 5.1(b) and a complete construction
of 4D SU (N ) Yang–Mills theory reduces cleanly to four concrete mathematical problems:
1. Non-perturbative matching across the confinement threshold. Balaban’s multiscale
RG controls the running coupling only while gk ≤ γ0 ≪ 1. Proving that the effective action at
13


the crossover scale a∗ enters a convergent Kotecký–Preiss polymer regime (H-KP) without an
intervening bulk phase transition remains the central non-perturbative obstacle.
2. Uniform conditional covariance decay (H-P0’). Establishing (22) uniformly in η and
Λ requires combining small-field Gaussian decay with large-field Peierls decoupling across
non-Abelian Gribov-copy-free gauge fixings.
3. Sharp localization margin κloc > ln(8e). As Theorem 4.1(b)–(c) demonstrates, conditional
expectations under block-averaging are strictly non-local and must beat the 4D lattice-animal
entropy threshold ln(8e) ≈ 3.07944 to preserve exponential clustering.
4. Full Euclidean O(4) invariance (OS1). Proving that subsequential limits of lattice correlations restore full rotational symmetry requires controlling irrelevant lattice-breaking operators
down to the IR scale.

References
[1] T. Balaban, Large field renormalization II. Localization, exponentiation, and bounds for the R
operation, Commun. Math. Phys. 122 (1989), 355–392.
[2] P. Federbush, A phase cell approach to Yang–Mills theory. III. Local stability, modified renormalization group transformation, Commun. Math. Phys. 110 (1987), 293–309.
[3] R. Fernández and A. Procacci, Cluster expansion for abstract polymer models. New bounds from
an old approach, Commun. Math. Phys. 274 (2007), 123–140.
[4] J. Glimm and A. Jaffe, Quantum Physics: A Functional Integral Point of View, 2nd ed.,
Springer, New York, 1987.
[5] D. A. Klarner, Cell growth problems, Canad. J. Math. 19 (1967), 851–863.
[6] R. Kotecký and D. Preiss, Cluster expansion for abstract polymer models, Commun. Math. Phys.
103 (1986), 491–498.
[7] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110 (1978), 440–471.
[8] D. Ruelle, Statistical Mechanics: Rigorous Results, W. A. Benjamin, New York, 1969.

14
