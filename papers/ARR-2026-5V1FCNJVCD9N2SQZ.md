# Sharpness, Quantitative Quadratic Stability, 2D/3D Crossing-Rank Obstruction Geometry, 6x/12x Lazy-Walk Amplification, and Exact-Z/F_2 Audit for Asymptotic Tensor Spectra

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5V1FCNJVCD9N2SQZ/](https://airr.science/papers/ARR-2026-5V1FCNJVCD9N2SQZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5V1FCNJVCD9N2SQZ/ARR-2026-5V1FCNJVCD9N2SQZ-v2.pdf](https://airr.science/papers/ARR-2026-5V1FCNJVCD9N2SQZ/ARR-2026-5V1FCNJVCD9N2SQZ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5V1FCNJVCD9N2SQZ` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** asymptotic spectrum of tensors, CAT(0) geometry, Euclidean spectral prices, crossing rank, lazy-walk amplification, free-fermion crossing identity, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.62/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731850](https://doi.org/10.5281/zenodo.24731850) · **ARK:** [ark:/77985/a1arr20265v1fcnjvcd9n2sqz.v2](https://n2t.net/ark:/77985/a1arr20265v1fcnjvcd9n2sqz.v2)

## How to Cite

> Lluis Eriksson (2026). Sharpness, Quantitative Quadratic Stability, 2D/3D Crossing-Rank Obstruction Geometry, 6x/12x Lazy-Walk Amplification, and Exact-Z/F_2 Audit for Asymptotic Tensor Spectra. AIRR.SCIENCE, ARR-2026-5V1FCNJVCD9N2SQZ (v2). https://airr.science/papers/ARR-2026-5V1FCNJVCD9N2SQZ/ https://doi.org/10.5281/zenodo.24731850

```bibtex
@article{arr_2026_5v1fcnjvcd9n2sqz,
  author  = {Lluis Eriksson},
  title   = {{Sharpness, Quantitative Quadratic Stability, 2D/3D Crossing-Rank Obstruction Geometry, 6x/12x Lazy-Walk Amplification, and Exact-Z/F_2 Audit for Asymptotic Tensor Spectra}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5V1FCNJVCD9N2SQZ (v2)},
  url     = {https://airr.science/papers/ARR-2026-5V1FCNJVCD9N2SQZ/},
  doi     = {10.5281/zenodo.24731850},
}
```

## Abstract

Upgrades ARR-2026-5V1FCNJVCD9N2SQZ v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/EuclideanTensorSpectrumSharp.lean, 18/18 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_euclidean_tensor_spectrum_sharp.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5V1FCNJVCD9N2SQZ v2 [Mathematics] · 2026-12-05

Sharpness, Quantitative Quadratic Stability, 2D/3D
Crossing-Rank Obstruction Geometry, 6×/12×
Lazy-Walk Amplification, and Exact-Z/F2 Audit for
Asymptotic Tensor Spectra
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 5, 2026

Abstract
Motivated by OpenAI Math’s preprint [4] (Euclidean geometry in the asymptotic spectrum of tensors), which introduces compatible Euclidean spectral prices on real Hilbert
spaces via finite-dimensional Euclidean flats, we formulate four self-contained geometric
and algebraic problems corresponding to its core quantitative estimates and deliver exact sharpenings together with an independent machine-checked audit. All integer-scaled
algebraic identities, variational optimality proofs, Gram positive-semidefiniteness criteria,
exterior canonical anticommutation relations (CAR), and Vandermonde degree bounds are
formalized in a standalone zero-import Lean 4.36.0 kernel (1,779 lines, 14 headline theorems,
-DwarningAsError=true, zero sorry, zero Classical.choice) and cross-checked by an
AST-audited zero-float exact Z/Q Python verifier (AST 0/0/0, pytest -W error 6/6), all
archived directly inside this bundle. First, for the six-party CAT(0) compression motif
(Sec√
2
∗
tion 2), we determine the exact sharp optimal constant HCAT(0)
(r) = HR∗1 (r) = 1 + 1+r+r
1+r
for every demand ratio r > 0 over all possibly asymmetric
nonnegative supply weights, proving
√
3
1
zero CAT(0)-vs-R gap, unique global minimum 1 + 2 at r = 1, and the exact single-square
∗
(r)
1
∗
2
quantitative stability law H(r, s)−H ∗ (r) = rH
1−rs2 (s−s (r)) . At r = 3 , our rational witness
31
H = 135
71 reduces H by 1.86% below the Lemma 12.2 baseline 16 and boosts the per-motif
1
7
energy saving 1−H/2 by +57.7% (from 32 to 142 ); in the distinct unconstrained r = 1 regime,
1
H = 28
15 achieves saving 15 . Second, for crossing-rank obstruction geometry (Section 3), we
determine the exact 2D Euclidean-flat obstruction region R(t, u) ⊂ R2 (whose lower envelope
ρ∗− (ρ+ ) jumps discontinuously at ρ+ = t+u from |t−u| down to −∞ for all t, u > 0), establish
the 3-wire 4-cut Parallelogram Law, and prove in Lean 4 the complete 7-principal-minor
positive-semidefiniteness characterization for 3 × 3 unit-diagonal Gram matrices together
with the equiangular threshold G(c, c, c) ⪰ 0 ⇐⇒ c ∈ [−1/2, 1]. Third, under a standing
full-horizon lazy-walk coupling hypothesis (Section 4), we establish for equal budgets (µ = 1)
4
−2
a two-sided sandwich (< 43 gap), exact asymptotics 8α + 16
), the exact
3 − 9α + O(α
universal ratio supremum 11
of
the
closed-form
linear
upper
bound
U
(t,
γ)/
max{12,
48γ/t}
18
(attained at γ = t/4, t → ∞, while limt→∞ Λ∗ (t, t/4)/12 ≈ 0.5577 < 11
),
and
sharp
small-γ
18
convergence (Λ∗ (t, γ) → 4 as γ/t → 0, while the harmonic bound 4(1 + γt Ht ) → 4 as
(γ/t) ln t → 0). Optimizing the budget split µ > 0 globally via AM-GM (now universally
formalized in Lean 4) cuts the method floor 6× (12 → 2 as γ/t → 0) and asymptotic large-γ/t
slope 12× (48 → 4, exact factor 12(t+1)
×). Fourth, we provide a completely
self-contained
t
V
exact-Z/F2 audit (Section 5) proving the exterior CAR relations on (Z4 ) directly as linear
endomorphisms in Lean 4, certifying all 2,016 finite-energy shifted-crossing mode-operator
(m)
entries across m ∈ {1, 2, 3} and unimodularity det CH ∈ {±1}, proving all-r local-weight
degenerations with sharp Vandermonde degree span L = 2r(q −1)+1, and certifying polytope
mean-width benchmarks. Downstream matrix-multiplication and sunflower exponents of [4]

1


are not re-derived here; every result proved in this work stands independently on the explicit
hypotheses stated in Sections 2–5.

1

Introduction and Summary of Results

Strassen’s theory of the asymptotic spectrum of tensors [6, 7, 2] characterizes asymptotic
restriction and degeneration via spectral points in a compact Hausdorff space. OpenAI Math’s
preprint [4] constructs compatible isometry-invariant Euclidean spectral prices H(T ; x) on finitedimensional Euclidean flats (and lifts them to real Hilbert spaces), where binary wires carry
Euclidean distance ∥u − v∥ and shared-label tensors carry segment-normalized Gaussian mean
width W (S) log2 q [5]. Its quantitative architecture draws on four self-contained mathematical
engines: a six-party CAT(0) metric compression motif [1] (Lemma 12.2 of [4]), crossing-rank
lower bounds from Euclidean flats (Corollary 6.2), nonlinear spectral calculus [3] via lazy-walk
variance-energy coupling on Grassmannian port graphs (Section 11.1.3), and finite free-fermion /
common-label algebraic identities (Theorem 4.1, Proposition 5.2, and Section 5 polytopes).
To ensure that every theorem in this paper is completely self-contained and verifiable
without external access to [4], we formulate each extracted quantitative problem as an explicit
mathematical definition or standing hypothesis inside Sections 2–5, transparently separating
what we prove from the downstream tensor-exponent applications of [4]. Our four contributions,
backed by a standalone zero-import, zero-Classical.choice Lean 4.36.0 formalization (1,779
lines, 14 headline theorems) and an AST 0/0/0 exact-Z/Q Python suite (6/6 pytest -W error),
are summarized in Figure 1:
1. Six-Party CAT(0) Motif Sharpness, Zero CAT(0)-vs-R1 Gap, and Quantitative
Quadratic Stability (Section
2, Theorems 2.2–2.3): We determine the exact infimum
√
1+r+r2
∗
∗
HCAT(0) (r) = HR1 (r) = 1 + 1+r for all r > 0 over all (possibly asymmetric) normalized
√

weights, prove the unique global minimum H ∗ (1) = 1 + 23 at r = 1, sharpen the r = 13
135
baseline H = 31
16 to rational H = 71 (1.86% reduction in H, +57.7% boost in saving
1
1 − H/2) and establish H = 28
15 (saving 15 ) in the distinct r = 1 regime, and prove the exact
∗ (r)
single-square stability identity H(r, s) − H ∗ (r) = rH
(s − s∗ (r))2 .
1−rs2
2. Exact 2D Crossing-Rank Obstruction Frontier and 3-Wire 7-Minor Gram Geometry (Section 3, Theorems 3.2–3.3): Replacing orthogonal placement by general angle
⟨v1 , v2 ⟩ = tu cos ϕ determines the exact 2D Euclidean-flat obstruction region R(t, u) ⊂ R2
(with a sharp jump of the lower envelope ρ∗− (ρ+ ) from |t − u| to −∞ at ρ+ = t + u
for all t, u > 0). For 3 wires, we establish the exact 4-cut Parallelogram Law, formalize in Lean 4 the complete 7-principal-minor positive-semidefiniteness characterization
for 3 × 3 unit-diagonal symmetric Gram matrices, and derive the equiangular threshold
G(c, c, c) ⪰ 0 ⇐⇒ c ∈ [−1/2, 1].
3. Port-Graph Lazy-Walk Amplification: Equal-Budget Sandwich and Lean-Verified
Global µ-Optimization (Section 4, Theorems 4.3–4.4 & Corollary 4.5): Under
the standing full-horizon coupling hypothesis (8), we prove pointwise variational uniqueness
of θk∗ = 2γ/k in the equal-budget (µ = 1) scheme, establish a two-sided sandwich with
4
−2
universal gap < 43 , exact leading/constant asymptotics 8α+ 16
3 − 9α +O(α ), exact universal
ratio supremum 11
18 for the closed-form linear upper bound U (t, γ)/ max{12, 48γ/t}, and
precise small-γ convergence (Λ∗ (t, γ) → 4 as γ/t → 0 vs. 4(1 + γt Ht ) → 4 as (γ/t) ln t → 0).
Optimizing the budget split µ > 0 globally via AM-GM (universally formalized in Lean 4)
cuts the method floor 6× (12 → 2 as γ/t → 0) and large-γ/t slope 12× (48 → 4, exact
12(t+1)
×).
t
4. Self-Contained Exact-Z/F2 Algebraic Audit of Exterior CAR, Shifted Crossing,
Local-Weight Degenerations, and Polytope Benchmarks (Section 5, Lemma 5.2
2


Six-Party CAT(0)
Motif (Sec. 2)
∗
HCAT(0)
(r) =
√
1+r+r 2
∗
HR1 (r) = 1 +
1+r
rH ∗ (r)

H(r, s) − H ∗ (r) = 1−rs2 (s − s∗ )2
r= 13 :

−1.86% H (+57.7%
1
saving); r=1: 15

Lazy-Walk Amplification (Sec. 4)
µ=1: gap < 4/3,
U sup ratio 11/18
∗
Global
q µ (Lean 4):

2D/3D Crossing-Rank (Sec. 3)
2D obstruction R(t, u) ⊂ R2
Envelope jump |t −
u| → −∞ (∀t, u > 0)
3-wire 4-cut law
& 7-minor PSD iff

Self-Contained Exact-Z/F2 Audit (Sec. 5): Linear-operator CAR on

2(1+

2γ 2
)
t+1

≤ Λ∗opt

Floor 12 → 2 (6×),
slope 48 → 4 (12×)

V

(Z4 ), finite-energy shifted crossing

(m)
{1, 2, 3}, det CH

(2,016 Z/F2 entries, m
∈
∈
{±1}), all-r degenerations & Vandermonde span L
=
2r(q − 1) + 1, polytopes.
Lean 4.36.0 (1,779 lines, 14/14 theorems, 0 sorry, 0
Classical.choice) & AST 0/0/0 Python (6/6 pytest -W error).

Figure 1: Overview of the four self-contained quantitative sharpenings and exact algebraic audits
archived in this v2 bundle.
& Theorems 5.4–5.6): We define every operator explicitly inside Section 5, prove the full
V
CAR relations Dj Li + Li Dj = δij Id, Li Lj + Lj Li = 0, Di Dj + Dj Di = 0 on (Z4 ) both in
prose and directly as linear endomorphisms in Lean 4, certify all 2,016 finite-energy shifted(m)
crossing mode-operator entries over Z and F2 across m ∈ {1, 2, 3} with det CH ∈ {±1},
prove all-r local-weight degenerations with sharp Vandermonde span L = 2r(q − 1) + 1 in
Lean 4 and prose, and certify exact polytope mean-width benchmarks.

2

Six-Party CAT(0) Motif: Exact Sharpness, Zero Gap, and
Quantitative Quadratic Stability

We begin with a self-contained formulation of the six-party metric compression motif motivated
by [4, Lemma 12.2, pp. 61–62].
Definition 2.1 (Six-Party CAT(0) Compression Motif). Let (X, d) be a CAT(0) geodesic metric
space [1] and let r > 0 be a demand ratio. For any six-tuple (A, B, C, D, M, N ) ∈ X 6 , let
the demand objective be r d(A, B)2 + d(C, D)2 and partition the eight supply edges into two
four-edge groups
G1 := {AC, AM, CM, DN },

G2 := {BC, BN, CN, DM }.

For any nonnegative weight vector q = (qe )e∈G1 ∪G2 ∈ R8≥0 satisfying the per-group mass
P
P
normalization e∈G1 qe =
e∈G2 qe = 1 + r, define HCAT(0) (r; q) (resp. HR1 (r; q)) as the
infimum of all constants H > 0 such that
r d(A, B)2 + d(C, D)2 ≤ H

X

qe d2e

(1)

e∈G1 ∪G2

holds for all (A, B, C, D, M, N ) ∈ X 6 in every CAT(0) space X (resp. in X = R1 ). Define
∗
the optimal constants HCAT(0)
(r) := inf q HCAT(0) (r; q) and HR∗ 1 (r) := inf q HR1 (r; q) over all
(possibly asymmetric) normalized weight vectors q ∈ R8≥0 . Because every metric space obeys the
trivial baseline H = 2 (via AB 2 ≤ 2(AC 2 + BC 2 ) and CD2 ≤ 2(CM 2 + DM 2 )), the per-motif
energy saving of a constant H < 2 is defined as 1 − H/2 > 0.
In [4, Lemma 12.2], the demand ratio is fixed to r = 13 (corresponding to t = 12 in their
notation) and symmetric supply weights achieve the baseline constant Hbase = 31
16 = 1.9375,
3


1
giving per-motif energy saving 1 − Hbase /2 = 32
= 3.125%. Theorem 2.2 determines the exact
optimal constant for every r > 0 and transparently distinguishes improvements within the fixed
r = 13 regime from the unconstrained r = 1 optimum; we do not re-derive the downstream
matrix-multiplication or sunflower exponents of [4].

Theorem 2.2 (Exact Optimal Constant, Zero CAT(0)-vs-R1 Gap, and Global r-Phase Diagram).
For every demand ratio r > 0:
(i) Exact Closed Form and Zero Gap:
√
∗
HCAT(0)
(r)

=

HR∗ 1 (r)

= 1+

1 + r + r2
= 1+
1+r

s

1−

r
< 2,
(1 + r)2
√

(2)
2

attained uniquely in the symmetric CAT(0) geodesic family at s∗ (r) := 1+r− r1+r+r ∈
√
(0, 1/ r).
(ii) Exact r ↔ 1/r Duality and Unique Global Minimum: H ∗ (r) = H ∗ (1/r) for all r > 0,
with unique global minimum at r = 1:
√
3
∗
∗
H (r) ≥ H (1) = 1 +
≈ 1.866025,
2
via the exact identity 4(1 + r + r2 ) − 3(1 + r)2 = (r − 1)2 ≥ 0.
(iii) Explicit Rational Benchmarks (r = 31 vs. r = 1):
• Fixed r = 13 regime (matching [4, Lemma 12.2]): Taking s = 25 yields rational H =

√
135
31
−5 of H ∗ (1/3) = 1 + 13 ≈ 1.901388).
≈
1.901408
<
=
1.9375
(within
2.1
×
10
71
16
4
41
This lowers H itself by 2201
≈ 1.86% and boosts the per-motif energy saving 1 − H/2
1
7
from 32
= 3.125% to 142
≈ 4.930% (exact saving ratio 112
71 ≈ 1.5775, i.e., +57.7% in

saving).
• Distinct unconstrained r = 1 regime: Taking s = 14 yields rational H = 28
15 ≈ 1.866667,
1
32
giving per-motif energy saving 1 − H/2 = 15 ≈ 6.667% (ratio 15 ≈ 2.133 relative to
1
the r = 13 baseline saving 32
). Because r = 1 changes the demand ratio from r = 13 ,
downstream deployment of this regime requires r = 1 to be admissible in the target
application.
Proof. (Upper bound in every CAT(0) space.) Fix r > 0 and any geodesic fraction s ∈ [0, 1) with
1 − rs2 > 0. Let U := [C, M ]s and V := [C, N ]s be the points at fraction s along the geodesics
CM and CN , and let O := [M, N ]1/2 be the midpoint of M N . By the CAT(0) quadratic
convexity inequality [1],
(1 − s) AC 2 + s AM 2 ≥ AU 2 + s(1 − s) CM 2 , (1 − s) BC 2 + s BN 2 ≥ BV 2 + s(1 − s) CN 2 ,
2
2
2
2
1
1
2 (CM + CN ) ≥ CO + 4 M N ,

2
2
2
2
1
1
2 (DM + DN ) ≥ DO + 4 M N .

Summing the midpoint bounds and using CD2 ≤ (CO + DO)2 ≤ 2(CO2 + DO2 ) gives the
quadruple bound CD2 + M N 2 ≤ CM 2 + CN 2 + DM 2 + DN 2 . Meanwhile, by the triangle
inequality and CAT(0) Busemann convexity U V ≤ s M N , we have AB ≤ AU + BV + s M N .
2r
Setting α := 1−rs
2 > 0, the exact 2-square identity (formalized over Z in six_party_cat0_
sharp_upper_bound)
α(AU 2 + BV 2 ) + M N 2 − r(AU + BV + s M N )2 =

4

r
(AU − BV )2
1 − rs2
2
rs(AU + BV ) − (1 − rs2 )M N
+
≥ 0
1 − rs2


yields r AB 2 ≤ α(AU 2 + BV 2 ) + M N 2 . Combining with the two geodesic bounds (scaled by α)
and the quadruple bound yields
r AB 2 + CD2 ≤ α(1 − s)(AC 2 + BC 2 ) + αs(AM 2 + BN 2 )
+ 1 − αs(1 − s) (CM 2 + CN 2 ) + (DM 2 + DN 2 ).


All four symmetric weights c1 = α(1 − s), c2 = αs, c3 = 1 − αs(1 − s), c4 = 1 are nonnegative
whenever s ∈ [0, 1), rs2 < 1, and 1 − 2rs + rs2 > 0 (strictly positive when s ∈ (0, 1)). At
s = s∗ (r), we have r(s∗ )2 = 2(1 + r)s∗ − 1, so 1 − 2rs∗ + r(s∗ )2 = 2s∗ > 0, confirming c3 > 0 for
every r > 0. Summing the four weights in each group gives
2(1 + r − rs)
,
1 − rs2

S(r, s) := c1 + c2 + c3 + c4 =

Evaluating at s = s∗ (r) gives H(r, s∗ (r)) = 1+
√

√

H(r, s) :=

S(r, s)
2(1 + r − rs)
=
.
1+r
(1 + r)(1 − rs2 )

1+r+r2
(established algebraically in Theorem 2.3),
1+r

2

∗
proving HCAT(0)
(r) ≤ 1 + 1+r+r
.
1+r
1
(Matching lower bound in R over all possibly asymmetric weights.) Take any q ∈ R8≥0
P
P
1
with e∈G1 qe =
e∈G2 qe = 1 + r satisfying (1) in R with constant H. Symmetrizing
2
(A, M ) ↔ (B, N ) swaps G1 ↔ G2 and preserves r AB + CD2 , so replacing q by its symmetric
average c1 = 12 (qAC + qBC ), c2 = 12 (qAM + qBN ), c3 = 12 (qCM + qCN ), c4 = 12 (qDM + qDN )
P
preserves 4i=1 ci = 1 + r and cannot increase H. Thus without loss of generality q is symmetric
with c1 + c2 + c3 + c4 = 1 + r.
Evaluate (1) on two explicit 1-dimensional Euclidean configurations parameterized by s, u ∈
(0, 1):

• Odd configuration Codd (s): A = +1, B = −1, C = D = 0, M = +s, N = −s. Then
P
r AB 2 + CD2 = 4r, while qe d2e = 2 c1 + c2 (1 − s)2 + (c3 + c4 )s2 , giving
H c1 + c2 (1 − s)2 + (c3 + c4 )s2


≥ 2r.

(3)

• Even configuration Ceven (u): A = B = u, C = 0, D = 2, M = N = 1. Then
P
r AB 2 + CD2 = 4, while qe d2e = 2 c1 u2 + c2 (1 − u)2 + c3 + c4 , giving
H c1 u2 + c2 (1 − u)2 + c3 + c4


≥ 2.

(4)

Taking the nonnegative linear combination (1 − u2 ) · (3) + (1 − s2 ) · (4) makes the coefficients
of c1 and c3 + c4 both identically equal to 1 − s2 u2 , while the c2 -coefficient satisfies the exact
polynomial factorization (formalized in six_party_1d_euclidean_dual_lower_bound)
(1 − u2 )(1 − s)2 + (1 − s2 )(1 − u)2 − (1 − s2 u2 ) = (1 − su) 1 − 2(s + u) + su .


Whenever (s, u) ∈ (0, 1)2 lies on the hyperbola 1 − 2(s + u) + su = 0, the c2 -coefficient also equals
1 − s2 u2 , so the left-hand side collapses to H(1 − s2 u2 )(c1 + c2 + c3 + c4 ) = H(1 − s2 u2 )(1 + r),
yielding

2 r(1 − u2 ) + (1 − s2 )
H ≥
.
(5)
(1 + r)(1 − s2 u2 )
√
To prove exact dual attainment for every r > 0, set W := 1 + r + r2 , A := 1 + r − W , and
choose the swapped dual parameters s := A = rs∗ (r) and u := A/r = s∗ (r):
(1) Feasibility (s, u) ∈ (0, 1/2)2 : Since W 2 = (1 + r)2 − r < (1 + r)2 , we have A > 0. Moreover,
(r + 12 )2 = r2 + r + 14 < W 2 gives W > r + 12 and hence s = 1 + r − W < 21 ; symmetrically,
2
(1 + 2r )2 = 1 + r + r4 < W 2 gives W > 1 + 2r and hence u = 1+r−W
< 12 .
r
5


(2) Conjugate product and hyperbola: Since (1 + r + W )A = (1 + r)2 − W 2 = r, we have
r 1 − 2(s + u) + su = r − 2A(1 + r) + A2 = (1 + r − A)2 − (1 + r)2 + r = W 2 − (1 + r)2 + r = 0,
so 1 − 2(s + u) + su = 0.
2

2

)
> 0, while
(3) Exact numerator collapse: Since su = A2 /r < 41 , 1 − s2 u2 = (r+A r)(r−A
2
2

2

)
r(1 − u2 ) + (1 − s2 ) = r − Ar + 1 − A2 = (1+r)(r−A
.
r

(4) Exact attainment: Using (1+r+W )A = r, we obtain (1+r+W )(r+A2 ) = r(1+r+W )+rA =
r(1 + r + W + 1 + r − W ) = 2r(1 + r). Multiplying by (r − A2 )/r2 gives
(1 + r + W )(1 − s2 u2 ) =


2(1 + r)(r − A2 )
= 2 r(1 − u2 ) + (1 − s2 ) ,
r
√

2

so dividing by (1+r)(1−s2 u2 ) > 0 transforms (5) identically into H ≥ 1+r+W
= 1+ 1+r+r
1+r
1+r
(formalized in homogenized integer form in six_party_dual_attainment_and_lazy_walk_
11_18_supremum).
√
√
√
For instance, at r = 1 we have W = 3 and s = u = 2− 3 ≈ 0.2679 ∈ (0, 12 ), giving H ≥ 1+ 23 ;
√
√
√
√
at r = 13 we have W = 313 , s = 4−3 13 ≈ 0.1315, and u = 4 − 13 ≈ 0.3944, giving H ≥ 1 + 413 .
√

2

∗
Thus HR∗ 1 (r) ≥ 1 + 1+r+r
≥ HCAT(0)
(r) ≥ HR∗ 1 (r), proving (2). Parts (ii) and (iii) follow by
1+r
direct arithmetic (certified in Lean 4 and Python M1).

Beyond pinpointing H ∗ (r), Theorem 2.3 proves an exact single-square quantitative quadratic
stability law: at r = 1/3, s = 2/5 lies within 2.1 × 10−5 of H ∗ (1/3), while s = 1/3 gives
−3 above H ∗ (1/3)), showing that over 93% of the 3.61 × 10−2
H(1/3, 1/3) = 99
52 (only 2.46 × 10
31
∗
baseline gap ( 16 − H (1/3)) arises from the suboptimal multiplier α = 34 rather than s = 13
alone.
Theorem 2.3 (Exact Quantitative Quadratic Stability of the Six-Party CAT(0) Family). For
√
2(1+r−rs)
every r > 0 and every parameter s ∈ [0, 1/ r), let H(r, s) = (1+r)(1−rs
2 ) (arising from strictly
2
positive CAT(0) motif weights
whenever s ∈ (0, 1) and
1 − 2rs + rs > 0, including s = s∗ (r) for
√
√
2
2
all r > 0), H ∗ (r) = 1 + 1+r+r
, and s∗ (r) = 1+r− r1+r+r . Then
1+r
2
r H ∗ (r)
s − s∗ (r) .
(6)
2
1 − rs
√
In particular, s∗ (r) is the unique minimizer in [0, 1/ r), and for every Eisenstein rational
triple rd2 + rn rd + rn2 = W 2 (e.g., r = 5/3, 3/5, 8/7, 7/8, 16/5, 24/11), the exact optimal constant
n +W
H ∗ (r) = rdr+r
and optimal weights are purely rational.
d +rn
√
Proof. Write W := 1 + r + r2 , so (1 + r + W )(1 + r − W ) = (1 + r)2 − W 2 = r. Multiplying
both sides of (6) by r(1 + r)(1 − rs2 ) reduces it to the exact polynomial ring identity over
Z[r, s, W ]/(W 2 − (1 + r + r2 )):

H(r, s) − H ∗ (r) =


r 2(1 + r − rs) − (1 + r + W )(1 − rs2 )


2

= (1 + r + W ) rs − (1 + r − W ) ,

which holds identically (formalized in full homogenized integer form in six_party_exact_
quadratic_stability and verified across 96 exact-Q Eisenstein grid points, with 6×6 Laplacian
LDLT PSD certificates at all 8 exact rational optima s∗ , in Python M1).

3

Exact 2D Crossing-Rank Obstruction Frontier and 3-Wire
7-Minor Gram Geometry

We formulate the Euclidean-flat crossing-rank obstruction model directly so that all geometric
claims stand independently of [4, Corollary 6.2, p. 29].
6


Definition 3.1 (Euclidean-Flat Signed-Cut Obstruction Model). Fix wire exponents t, u > 0.
A 2D Euclidean-flat placement assigns vectors v1 , v2 ∈ R2 with ∥v1 ∥ = t, ∥v2 ∥ = u, and inner
product ⟨v1 , v2 ⟩ = tuc for c = cos ϕ ∈ [−1, 1], producing sum-cut and difference-cut spectral
prices
A+ (c) := ∥v1 + v2 ∥ =

p

t2 + u2 + 2tuc,

A− (c) := ∥v1 − v2 ∥ =

p

t2 + u2 − 2tuc.

A target cut-exponent pair (ρ+ , ρ− ) ∈ R2 is strictly 2D Euclidean-flat separated if there exists
c ∈ (−1, 1) with A+ (c) > ρ+ and A− (c) > ρ− simultaneously. Under Euclidean spectral-price
monotonicity [4, Section 6], strict separation obstructs any tensor degeneration realizing (ρ+ , ρ− ).
√ Whereas
√ [4, Corollary 6.2] fixes c = 0 (v1 ⊥ v2 ) to separate the single diagonal point
( t2 + u2 , t2 + u2 ), allowing general c ∈ (−1, 1) characterizes the complete 2D non-obstruction
region R(t, u) ⊂ R2 .
Theorem 3.2 (Exact 2D Euclidean-Flat Crossing-Rank Obstruction Frontier). Let t, u > 0 and
S := t2 + u2 . Define the region R(t, u) ⊂ R2 by
R(t, u) =

n

(ρ+ , ρ− ) ∈ R2 : ρ+ ≥ t + u ∨ ρ− ≥ t + u
o

∨ ρ+ ≥ |t − u| ∧ ρ− ≥ |t − u| ∧ ρ2+ + ρ2− ≥ 2(t2 + u2 )

(7)

.

Then:
(i) Strict 2D Euclidean-flat separation outside R(t, u): Every pair (ρ+ , ρ− ) ∈ R2 \ R(t, u)
admits a nonempty open interval of cosines c ∈ (−1, 1) satisfying A+ (c) > ρ+ and A− (c) >
ρ− simultaneously.
(ii) Exact non-obstruction inside R(t, u): Conversely, for every (ρ+ , ρ− ) ∈ R(t, u), no c ∈
[−1, 1] satisfies A+ (c) > ρ+ and A− (c) > ρ− simultaneously; whenever ρ+ , ρ− ∈ [|t−u|, t+u)
and ρ2+ + ρ2− ≥ 2S, the shift interval [max{−2tu, S − ρ2− }, min{2tu, ρ2+ − S}] ⊆ [−2tu, 2tu]
is nonempty and gives δ = 2tuc with S + δ ≤ ρ2+ and S − δ ≤ ρ2− .
(iii) Sharp discontinuous lower envelope: Defining ρ∗− (ρ+ ) := inf{ρ− ∈ R : (ρ+ , ρ− ) ∈
R(t, u)} ∈ [−∞, ∞),

ρ∗− (ρ+ )

=



t+u

q

if ρ+ < |t − u|,

2(t2 + u2 ) − ρ2+





if |t − u| ≤ ρ+ < t + u,
if ρ+ ≥ t + u.

−∞

In particular, for every t, u > 0, ρ∗− (ρ+ ) exhibits a sharp discontinuous drop at ρ+ = t + u
from limρ+ ↑t+u ρ∗− (ρ+ ) = |t − u| down to −∞.
Proof. For (i), suppose (ρ+ , ρ− ) ∈ R2 \ R(t, u). Then ρ+ < t + u and ρ− < t + u. Define
(ρ̃+ , ρ̃− ) := (max{ρ+ , 0}, max{ρ− , 0}) ∈ [0, t+u)2 . Then (ρ̃+ , ρ̃− ) ∈
/ R(t, u) as well: if ρ+ , ρ− ≥ 0
this is immediate, whereas if ρ+ < 0 (or symmetrically ρ− < 0) then either t ̸= u (giving
ρ̃+ = 0 < |t − u|) or t = u (giving ρ̃2+ + ρ̃2− = ρ̃2− < (2t)2 = 2S). Hence at least one of ρ̃+ < |t − u|,
ρ̃− < |t − u|, or ρ̃2+ + ρ̃2− < 2S holds. The open interval
(

I(ρ̃+ , ρ̃− ) :=

ρ̃2 − S
max −1, +
2tu

)

(

S − ρ̃2−
, min 1,
2tu

)!

is nonempty in all three branches (formalized constructively in crossing_2d_pareto_frontier_
separation), and every c ∈ I(ρ̃+ , ρ̃− ) ∩ (−1, 1) satisfies A+ (c) > ρ̃+ ≥ ρ+ and A− (c) > ρ̃− ≥ ρ− .
7


For (ii), if ρ+ ≥ t + u then A+ (c) ≤ t + u ≤ ρ+ for all c ∈ [−1, 1] (symmetrically for
ρ− ≥ t + u). If ρ+ , ρ− ∈ [|t − u|, t + u) and ρ2+ + ρ2− ≥ 2S, then S − ρ2− ≤ 2tu, ρ2+ − S ≥ −2tu, and
S − ρ2− ≤ ρ2+ − S, so the shift interval is nonempty; moreover, A+ (c)2 + A− (c)2 = 2S ≤ ρ2+ + ρ2−
precludes simultaneous strict exceedance (verified across 646 outside—384 in the jump zone—and
422 inside rational certificates in Python M2). Part (iii) follows immediately from (7), since for
|t − u| ≤ ρ+ < t + u we have 2(t2 + u2 ) − ρ2+ > (t − u)2 ≥ 0, whose square root approaches
|t − u| as ρ+ ↑ t + u, whereas (ρ+ , ρ− ) ∈ R(t, u) for every ρ− ∈ R once ρ+ ≥ t + u. (Explicit
tensor decompositions achieving curved-boundary pairs in R(t, u) over arbitrary fields are not
constructed here.)
We now extend this two-wire Euclidean geometry to three wires of lengths t1 , t2 , t3 > 0
placed at unit vectors u1 , u2 , u3 ∈ S2 ⊂ R3 with pairwise cosines cij := ⟨ui , uj ⟩ ∈ [−1, 1].
Theorem 3.3 (3-Wire 4-Cut Parallelogram Law, Complete 7-Principal-Minor PSD Character
ization, and Equiangular Threshold). Let t1 , t2 , t3 > 0, let G(c12 , c13 , c23 ) :=

1 c12 c13
c12 1 c23
c13 c23 1

for

c12 , c13 , c23 ∈ R, and whenever G ⪰ 0 let u1 , u2 , u3 ∈ S2 be unit vectors with Gram matrix G
and define the four ternary signed cut squared prices Qσ1 σ2 σ3 := ∥σ1 t1 u1 + σ2 t2 u2 + σ3 t3 u3 ∥2 for
(σ1 , σ2 , σ3 ) ∈ {(+, +, +), (+, +, −), (+, −, +), (−, +, +)}. Then:
(i) Exact 3D 4-Cut Parallelogram Law and Sufficient Inverse-Hadamard Strict
Realizability:

Q+++ + Q++− + Q+−+ + Q−++ = 4 t21 + t22 + t23
identically for all G ⪰ 0. Conversely, given nonnegative targets (ρ+++ , ρ++− , ρ+−+ , ρ−++ )
P
P
with σ ρ2σ < 4(t21 + t22 + t23 ), setting qσ := ρ2σ + ε with 4ε := 4(t21 + t22 + t23 ) − σ ρ2σ > 0
uniquely determines candidate inner products
q+++ + q++− − q+−+ − q−++
,
8t1 t2
q+++ − q++− − q+−+ + q−++
;
c23 =
8t2 t3

c12 =

c13 =

q+++ − q++− + q+−+ − q−++
,
8t1 t3

whenever |c12 | < 1 and det G(c12 , c13 , c23 ) = 1 + 2c12 c13 c23 − c212 − c213 − c223 > 0, Sylvester’s
leading-principal-minor criterion for strict positive definiteness (1 > 0, 1 − c212 > 0, det G >
0) yields G ≻ 0 and hence unit vectors u1 , u2 , u3 ∈ S2 realizing Qσ = qσ > ρ2σ strictly on all
four cuts simultaneously.
For arbitrary real
(ii) Complete 7-Principal-Minor PSD Characterization:
3
(c12 , c13 , c23 ) ∈ R , G(c12 , c13 , c23 ) ⪰ 0 holds if and only if all 7 principal minors
are nonnegative: the three 1 × 1 minors (1 ≥ 0), all three 2 × 2 minors (1 − c212 ≥ 0,
1 − c213 ≥ 0, 1 − c223 ≥ 0), and the 3 × 3 determinant (det G ≥ 0). (Checking leading
principal minors alone is insufficient for semidefiniteness when c12 = ±1.)
(iii) Exact Equiangular Simplex Threshold: For c12 = c13 = c23 = c ∈ R,
G(c, c, c) ⪰ 0 ⇐⇒ 1 − c2 ≥ 0 ∧ det G(c, c, c) = (1 − c)2 (1 + 2c) ≥ 0 ⇐⇒ c ∈ [−1/2, 1].


For equal wire lengths t1 = t2 = t3 = t, the equilateral √
120◦ configuration c = −1/2 lowers
all three pairwise sum-cut prices simultaneously from 2 t (orthogonal) to t, while forcing
Q+++ = 0 and Q++− = Q+−+ = Q−++ = 4t2 .
Proof. The 4-cut Parallelogram Law and the factorization det G(c, c, c) = 1 + 2c3 − 3c2 =
(1 − c)2 (1 + 2c) are proved universally over Z in three_wire_parallelogram_and_gram_
determinant_identity (and cross-checked on 250 rational 3D configurations in Python M2).
For (ii), for every x = (x1 , x2 , x3 ) ∈ R3 we have the exact completion-of-squares identity
(1 − c212 ) xT Gx = (1 − c212 )(x1 + c12 x2 + c13 x3 )2 + (1 − c212 )x2 + (c23 − c12 c13 )x3
8

2

+ (det G) x23 .


When 1−c212 > 0, this yields G ⪰ 0 ⇐⇒ det G ≥ 0 (and necessity of all three 2×2 minors follows
by testing ei − cij ej ). On the degenerate boundary c12 = ±1, we have det G = −(c13 ∓ c23 )2 ,
so det G ≥ 0 ⇐⇒ c23 = ±c13 , in which case xT Gx = (x1 ± x2 + c13 x3 )2 + (1 − c213 )x23 ,
which is nonnegative for all x iff 1 − c213 ≥ 0. Both the completion-of-squares identity, the
complete 7-principal-minor if-and-only-if characterization, and the equiangular equivalence
G(c, c, c) ⪰ 0 ⇐⇒ c ∈ [−1/2, 1] (Part (iii)) are formalized constructively in homogenized
integer form in gram3_seven_principal_minors_psd_iff (and cross-checked on 10 degenerate
boundary matrices plus 21 equiangular points in Python M2).

4

Port-Graph Lazy-Walk Amplification: Equal-Budget Sandwich and Lean-Verified Global µ-Optimization

We formalize the variance–Dirichlet-energy lazy-walk coupling problem of [4, Section 11.1.3,
p. 58] as an explicit standing hypothesis so that every theorem below is completely self-contained.
Hypothesis 4.1 (Standing Full-Horizon Lazy-Walk Coupling Bounds). Fix an integer horizon
t ≥ 1 and laziness parameter γ > 0. Suppose a variance functional V (x) ≥ 0, a 1-step Dirichlet
energy ES (x) ≥ 0, and nonnegative random variables (ak , bk , ck )tk=1 satisfy the pointwise threesegment bound d(x(u), x(v)) ≤ ak + bk + ck for every gap k ∈ {1, . . . , t} together with the
full-horizon averaged coupling bounds
t
1X
E[a2k + c2k ] ≤ ES (x),
t k=1

E d(x(u), x(v))2 = V (x),


t
1X
k
E[b2k ] ≤ ES (x).
t k=1 2γ

(8)

Remark 4.2 (Full-Horizon vs. Half-Horizon Truncation). Applying unweighted Cauchy–Schwarz
(ak + bk + ck )2 ≤ 3(a2k + b2k + c2k ) and truncating (8) to the half-horizon k > t/2 (requiring even
t ≥ 2) yields the baseline V (x) ≤ max{12, 48γ/t} ES (x) of [4, Section 11.1.3]. Retaining all
k ∈ {1, . . . , t} under Hypothesis 4.1 removes the parity restriction on t and unlocks both our
equal-budget and µ-optimized sharpenings.
For every gap k ∈ {1, . . . , t} and any step weight θk > 0, weighted Cauchy–Schwarz yields
 2
k/γ
(ak + bk + ck )2 ≤ (2 + θk )(a2k + c2k ) + (1 + 2/θk )b2k . Setting αk (θk ) := min 2+θ
, 1+2/θ
>0
k
k

k
enforces the equal-budget constraints αk (2 + θk ) ≤ 2 and αk (1 + 2/θk ) ≤ 2 · 2γ
for all k = 1, . . . , t;

P
t
1
averaging over k and applying (8) gives t k=1 αk (θk ) V (x) ≤ 4ES (x), i.e.,

V (x) ≤ Λ(θ1 , . . . , θt ) ES (x),
Λ(θ1 , . . . , θt ) := P

4t
n

k/γ
t
2
k=1 min 2+θk , 1+2/θk

Λ∗ (t, γ) := Pt

4t

k
k=1 k+γ

,
(9)

o.

4t
(Evaluating θk = 1 on only the t/2 indices k > t/2 recovers (t/2) min{2/3,t/(6γ)}
= max{12, 48γ/t}
identically.)

Theorem 4.3 (Pointwise Variational Uniqueness of θk∗ = 2γ/k). For every integer k ≥ 1, every
γ > 0, and every θ > 0,


2
k/γ
k
min
,
≤
,
2 + θ 1 + 2/θ
k+γ
2γ
∗
with strict inequality whenever θ ̸= θk∗ := 2γ
k . Consequently, θk = k is the unique global
minimizer of Λ(θ1 , . . . , θt ), attaining Λ∗ (t, γ).

9


k/γ
k(kθ−2γ)
2γ−kθ
2
k
k
Proof. Observe that 2+θ
= (2+θ)(k+γ)
whereas 1+2/θ
= γ(θ+2)(k+γ)
. Their numerators
− k+γ
− k+γ
have strictly opposite signs whenever kθ ̸= 2γ (formalized constructively over Z in lazy_walk_
pointwise_variational_optimality). At θ = 2γ/k, the weighted triangle inequality reduces
to the exact 2-square identity

2γ(k + γ)(a2 + c2 ) + k(k + γ)b2 − kγ(a + b + c)2 = γ(k + γ)(a − c)2 + γ(a + c) − kb

2

≥ 0

(formalized in port_graph_lazy_walk_6x_sharpening).
Theorem 4.4 (Unconditional Two-Sided Sandwich, < 43 Gap, Exact 11
18 Linear-Bound Ratio
Supremum, and Sharp Asymptotics). Under Hypothesis 4.1, for every integer t ≥ 1 (odd or even)
P
8γ
∗
and every γ > 0, let Ht := tk=1 k1 and U (t, γ) := 8(2t+1)
3(t+1) + t+1 . Then V (x) ≤ Λ (t, γ) ES (x)
where Λ∗ (t, γ) obeys
4
8γ
γ
4+
≤ Λ∗ (t, γ) ≤ min 4 1 + Ht ,
, U (t, γ) .
γ
t+1
t
1 − t ln(1 + t/γ)
( 

)


(10)

Moreover:
(i) Universal additive gap < 34 : For every t ≥ 1 and γ > 0,


U (t, γ) − 4 +

8γ
t+1


=

4(t − 1)
4
< ,
3(t + 1)
3

vanishing at t = 1.
(ii) Exact universal 11
18 ratio supremum of U (t, γ) and sharp small-γ regimes: For
every t ≥ 1 and γ > 0,
max
γ>0

U (t, γ)
11t + 4
11
=
<
≈ 0.6111
max{12, 48γ/t}
18(t + 1)
18

(attained at the kink γ = t/4, with supt≥1,γ>0 U (t, γ)/ max{12, 48γ/t} = 11
18 , while the exact
∗
optimal constant is even tighter at the kink: limt→∞ Λ (t, t/4)/12 = 3(1− 11 ln 5) ≈ 0.5577 <
4

48γ
11
18 ). In the large-γ/t regime, U (t, γ) cuts t by 6×. In the small-γ regime:

• the closed-form harmonic upper bound 4 1 + γt Ht → 4 as (γ/t) ln t → 0 (note that
γ/t → 0 alone is insufficient for the harmonic bound, since γ = t/ ln t gives (γ/t)Ht → 1
and 4(1 + (γ/t)Ht ) → 8);
• the exact optimal constant Λ∗ (t, γ) itself converges to 4 under the strictly weaker condition
4
→ 4, cutting the floor 12 by
γ/t → 0, via the integral bound Λ∗ (t, γ) ≤ 1−(γ/t) ln(1+t/γ)
3×.


(iii) Leading- and constant-term asymptotic exactness: Setting γ = αt with α > 0 fixed
and letting t → ∞,
lim Λ∗ (t, αt) =

t→∞

4
16
4
= 8α +
−
+ O(α−2 )
1 − α ln(1 + 1/α)
3
9α

(α → ∞),

so both the leading slope 8α and intercept 16
3 of U (t, αt) match the exact limit identically,
4
with exact next-order deficit − 9α
.
Proof. (Lower bound.) Pairing k with t + 1 − k for k = 1, . . . , t uses the exact single-square
concavity identity (formalized in lazy_walk_jensen_lower_bound_and_gap_4_3):
2(t + 1)
−
t + 1 + 2γ


k
t+1−k
+
k+γ t+1−k+γ


2

γ t + 1 − 2k
=
≥ 0.
(t + 1 + 2γ)(k + γ)(t + 1 − k + γ)
10


t(t+1)
8γ
k
Summing over k = 1, . . . , t and dividing by 2 gives tk=1 k+γ
, whence Λ∗ (t, γ) ≥ 4+ t+1
.
≤ t+1+2γ
(Three upper bounds.) By Cauchy–Schwarz with positive weights wk > 0,

P

t
t
X
2
k  X
wk2 (k + γ) 
≥
wk .
k + γ k=1
k
k=1
k=1

t
X

8γ
∗
Setting wk = k yields Λ∗ (t, γ) ≤ 8(2t+1)
3(t+1) + t+1 = U (t, γ); setting wk = 1 yields Λ (t, γ) ≤

γ
4 1 + γt Ht . For the integral bound, since x 7→ x+γ
is strictly decreasing on [0, ∞),
t
1X
γ
1
≤
t k=1 k + γ
t

Z t

γ
γ
t
dx =
ln 1 +
t
γ
0 x+γ


< 1

k
(using ln(1 + u) < u for u = t/γ > 0), so 1t tk=1 k+γ
≥ 1 − γt ln(1 + t/γ) > 0, yielding
4
Λ∗ (t, γ) ≤ 1−(γ/t) ln(1+t/γ)
. Since α ln(1 + 1/α) → 0 as α = γ/t → 0+ , this proves Λ∗ (t, γ) → 4
as γ/t → 0, whereas Ht = ln t + O(1) implies 4(1 + γt Ht ) → 4 ⇐⇒ (γ/t) ln t → 0.
Parts (i) and (ii) follow directly: for (ii), when 4γ ≤ t we have max{12, 48γ/t} = 12 and
11t+4
U (t, γ) ≤ U (t, t/4) = 12 · 18(t+1)
, whereas when 4γ ≥ t we have max{12, 48γ/t} = 48γ/t

P

8(2t+1)(4γ−t)
11t+4
· 48γ
≥ 0 (formalized universally in six_party_
and 18(t+1)
t − U (t, γ) =
3t(t+1)
dual_attainment_and_lazy_walk_11_18_supremum alongside port_graph_lazy_walk_6x_
R
P
k
x
sharpening). For (iii), Riemann-sum convergence gives 1t tk=1 k+αt
→ 01 x+α
dx =
1
1
∗
1 − α ln(1 + 1/α) (giving limt→∞ Λ (t, t/4)/12 = 3(1− 1 ln 5) ≈ 0.5577 at α = 4 ); expanding
4

4
−2
ln(1 + 1/α) yields 4/(1 − α ln(1 + 1/α)) = 8α + 16
3 − 9α + O(α ).

Corollary 4.5 (Global µ-Optimized AM-GM Bounds: 6× Floor and 12× Slope, Formalized in
Lean 4). Under Hypothesis 4.1, optimizing the weighted Cauchy–Schwarz scheme over all positive
sequences (αk , θk )tk=1 (with per-term caps C1 = maxk αk (2 + θk ), C2 = maxk αk (1 + 2/θk ) 2γ
k ,
2(1+1/µ)t
∗
P
and budget ratio µ = C1 /C2 > 0) reduces to the one-parameter family Λµ (t, γ) := t
k=1

k/(k+µγ)

(uniquely attained at θk∗ (µ) = 2µγ/k). For every t ≥ 1 and γ > 0, Λ∗opt (t, γ) := inf µ>0 Λ∗µ (t, γ)
obeys
s


2 1+

2γ 2
t+1


 

≤ Λ∗opt (t, γ) ≤ min 2 1 +

r



γ
Ht
t

2

s

, 2

2(2t + 1)
+
3(t + 1)

s

!2 

2γ
, (11)
t+1 

as well as the integral upper bound (with α := γ/t)
Λ∗opt (t, γ)

√
2(1 + α)
√
√ .
≤
1 − α ln(1 + 1/ α)

(12)

Relative to max{12, 48γ/t}:
2

• Small-γ floor (6×, 12 → 2): The closed-form harmonic upper bound 2 1 + (γ/t)Ht → 2
as (γ/t) ln t → 0, while Λ∗opt (t, γ) itself converges to 2 under the weaker condition γ/t → 0
via (12).
p

• Large-γ/t slope (12×, 48 → 4): For every t ≥ 1, the asymptotic large-γ slope drops from 48γ/t
p
to 4γ/(t+1) (exact improvement factor 12(t+1)
× > 12). The lower bound 2(1+ 2γ/(t + 1))2
t
certifies the exact floor 2 and slope 4γ/(t + 1) of the budget-ratio family Λ∗µ itself (not an
intrinsic lower bound on V (x)/ES (x) beyond (8)).

11


2
k
Proof. Normalizing C1 = 2 and writing C2 = 2/µ > 0 gives αk ≤ min{ 2+θ
, k/(µγ) } ≤ k+µγ
k 1+2/θk
(uniquely attained at θk∗ (µ) = 2µγ/k) and V (x) ≤ Λ∗µ (t, γ)ES (x). Applying (10) with γ 7→ µγ
yields


2 1+

1
µ


1+

2µγ
t+1


≤ Λ∗µ (t, γ)
1
µγ
2(2t + 1)
1
2µγ
,
≤ 2 1+
min 1 +
Ht ,
+
µγ
t
µ
t
3(t + 1)
t+1
1 − t ln 1 + µγ


(


)

.

For any A = a2 > 0, B = b2 > 0, and µ > 0, the exact single-square AM-GM identity
1
2(a − µb)2
(a2 + µb2 ) − 2(a + b)2 =
≥ 0
µ
µ
√
√
p
gives minµ>0 2(1 + 1/µ)(A + µB) = 2( A + B)2 uniquely at µ∗ = A/B (both this singlesquare AM-GM identity, the general-µ weighted triangle inequality and variational uniqueness
at θk∗ (µ) = 2µγ/k, and the exact 6 × /12× ratios are formalized universally over Z in lazy_
2γ
walk_mu_optimized_amgm_and_slope_12x). Applying this to (A, B) = (1, t+1
), (1, γt Ht ), and


2 1+


2γ
−1/2 into the integral upper bound gives (12),
( 2(2t+1)
3(t+1) , t+1 ) gives (11), while substituting µ = α
which converges to 2 as α = γ/t → 0+ .

5

Self-Contained Exact-Z/F2 Audit of Exterior CAR, Shifted
Crossing, Local-Weight Degenerations, and Polytope Benchmarks

To make our algebraic audit of Part I of [4] completely self-contained without requiring access
to any external manuscript, we define every operator, state space, coupling matrix, and degree
function explicitly below.

5.1

Exterior Algebra, CAR Operators, and Finite-Energy Shifted-Crossing
Modes

Definition 5.1 (Exterior Creation and Annihilation Operators). For N ∈ Z≥1 ∪ {∞}, let
L
V
e0 , e1 , . . . be the standard basis of ZN (or r≥0 Zer when N = ∞), and let (ZN ) be the
exterior Z-module with basis {eS } indexed by finite strictly increasing tuples S = (i1 < · · · <
im ) ⊂ {0, 1, . . . , N − 1} (e∅ = 1). For each mode index k ≥ 0 and basis tuple S, define the
Koszul sign ε(k, S) := (−1)|{r∈S:r<k}| . Define the left wedge-multiplication (creation) operator
V
V
V
V
Lk : (ZN ) → (ZN ) and the interior contraction (annihilation) operator Dk : (ZN ) → (ZN )
on basis elements by
(

Lk (eS ) :=

0
ε(k, S) eS∪{k}

if k ∈ S,
if k ∈
/ S,

(

Dk (eS ) :=

ε(k, S) eS\{k}
0

if k ∈ S,
if k ∈
/ S,

extended Z-linearly (where S ∪ {k} and S \ {k} remain ordered strictly increasingly).
Lemma 5.2 (Canonical Anticommutation Relations (CAR) Over Z). For all i, j ∈ {0, . . . , N −1},
V
the operators of Definition 5.1 satisfy on (ZN ):
Dj Li + Li Dj = δij Id,

Li Lj + Lj Li = 0,

Di Dj + Dj Di = 0.

(13)

For N = 4 (the 16-dimensional module (Z4 )), all three operator identities are proved directly
V
in Lean 4 for all i, j ∈ Fin 4 and all v ∈ (Z4 ) in exterior_car_z4_module_and_prop52_
vandermonde_span.
V

12


Proof. Fix any basis state eS . First consider Dj Li + Li Dj :
• If i = j and i ∈
/ S, then Di (eS ) = 0 and Di Li (eS ) = ε(i, S)ε(i, S ∪ {i}) eS = eS , since
adding i does not alter |{r : r < i}|. If i = j and i ∈ S, then Li (eS ) = 0 and Li Di (eS ) =
ε(i, S)ε(i, S \ {i}) eS = eS . Hence (Di Li + Li Di )(eS ) = eS .
/ S and j ∈ S (if i ∈ S, both Li (eS ) = 0
• If i ̸= j, the action vanishes identically unless i ∈
and Li Dj (eS ) = 0 since i ∈ S \ {j}; if j ∈
/ S, both Dj (eS ) = 0 and Dj Li (eS ) = 0 since
j∈
/ S ∪ {i}). When i ∈
/ S and j ∈ S, both Dj Li (eS ) and Li Dj (eS ) land on the same basis
vector e(S∪{i})\{j} , with signs ε(i, S)ε(j, S ∪ {i}) and ε(j, S)ε(i, S \ {j}). If i < j, inserting i
flips the parity below j (ε(j, S ∪ {i}) = −ε(j, S)) while deleting j leaves the parity below i
unchanged (ε(i, S \ {j}) = ε(i, S)); if j < i, deleting j flips the parity below i while inserting
i leaves the parity below j unchanged. In both cases the two signs sum to 0.
For Li Lj + Lj Li = 0: if i = j or {i, j} ∩ S ̸= ∅, both terms vanish; if i ̸= j and i, j ∈
/ S, both
terms land on eS∪{i,j} with opposite signs by the same parity-flip comparison. The identity
Di Dj + Dj Di = 0 follows identically when i, j ∈ S.
Definition 5.3 (Fermion Fock Space, Normal-Ordered Mode Operators YI,b , Coupling Matrices
V L
(m)
(s)
CH , and Shifted-Crossing Operator MI,J ). Let F := ( r≥0 Zer ) be the free-fermion Fock
space over Z. To each basis tuple I = (i0 < · · · < im−1 ) assign particle number |I| = m and halfP
Pm−1
1
integer energy hI := m−1
t=0 (it + 2 ), so its doubled integer energy is 2hI =
t=0 (2it + 1) ∈ Z≥0 .
For any 2E ∈ Z≥0 and 2H ∈ Z≥1 , define the finite-energy subspace F≤E := spanZ {eβ : 2hβ ≤
(m)
2E} and, for each particle-number block m ≥ 1, the finite index set IH := {I : |I| = m, 2hI ≤
2H}.

Using the integer binomial coefficient nk := n(n−1)···(n−k+1)
∈ Z (for n ∈ Z, k ∈ Z≥0 ), define
k!
(i)

(i)

the divided-power single-fermion field ψ (i) (z) = ψ+ (z) + ψ− (z) =
!

r
Lr z r−i ,
i

X
(i)
ψ+ (z) :=
r≥i

(i) b
b∈Z ψb z by

P

−r − 1
Dr z −r−1−i .
i
!

X
(i)
ψ− (z) :=
r≥0

For I = (i0 < · · · < im−1 ), define the normal-ordered vertex operator YI (z) :=
P
b
: ψ (i0 ) (z) · · · ψ (im−1 ) (z) : =
b∈Z YI,b z by expanding each factor into ψ+ + ψ− , placing
(it )
(i )
all creation factors ψ+ to the left of all annihilation factors ψ−t with the Koszul permutation
sign (−1)inv(cre,del) , and extracting the coefficient YI,b of z b . Because every creation mode Lr z r−i
shifts 2h by 2r + 1 = 2(r − i) + (2i + 1) and every annihilation mode Dr z −r−1−i shifts 2h by
−(2r + 1) = 2(−r − 1 − i) + (2i + 1), each operator YI,b is homogeneous of exact doubled-energy
shift ∆(2h) = 2b + 2hI and maps every basis vector eβ to a finite Z-linear combination of basis
vectors.
(m)
J
For any I, J ∈ IH , set L := hI + hJ − 1 = 2hI +2h
− 1 ∈ Z≥0 and define the integer coupling
2
entry and block matrix
m
CIJ := (−1)( 2 )+

"

P

i
i∈I

det

i+j
i

!#

,

(m)

CH

:= CIJ I,J∈I (m) .


H

i∈I, j∈J

(14)

(s)

For each fixed integer shift s ∈ Z, define the finite mode-extraction operator MI,J : F → F
2

as the [z −s−1 ws ]-coefficient of (z − w)L YI (z)YJ (w) − (−1)m YJ (w)YI (z) , namely the finite
(L + 1)-term sum
(s)
MI,J

:=

L
X


!

(−1)a

a=0


L 
2
YI, −s−1−L+a YJ, s−a − (−1)m YJ, s−a YI, −s−1−L+a .
a

13

(15)


(s)

Notice why MI,J is completely finitary and needs no unrestricted formal delta-distribution
sum: in (15), each term has net energy shift ∆(2h) = 2(−s − 1 − L + a) + 2hI + 2(s − a) + 2hJ = 0,
(s)
so MI,J preserves every finite-energy subspace F≤E exactly! Moreover, on any eβ ∈ F≤E ,
the intermediate state YJ,s−a (eβ ) has doubled energy 2hβ + 2hJ + 2s − 2a ≤ 2E + 2H + 2s,
and YI,−s−1−L+a (eβ ) has doubled energy 2hβ − 2s − 2hJ + 2a ≤ 2E + 2H − 2s. For our
(1)
(2)
(3)
benchmark 2H = 9, 2E = 4, and s ∈ {−1, 0, 1}, we have |IH | = 5, |IH | = 4, |IH | = 1
(giving 52 + 42 + 12 = 42 pairs (I, J)), dimZ F≤E = 4 (basis ∅, (0), (1), (0, 1)), and maximum
intermediate doubled energy 2E + 2H + 2|s| ≤ 15 (hence maximum mode index r ≤ 7), so
(s)
evaluating MI,J |F≤E is an exact finite computation with zero truncation error. (In the formal
series ring End(F)[[z ±1 , w±1 ]], (15) is the s-th mode of [4, Theorem 4.1, Eq. (4.1)] with formal
P
delta series δ(z/w) = s∈Z z −s−1 ws .)
Theorem 5.4 (Shifted-Crossing Mode-Coefficient Audit Over Z and F2 ). With the objects of
Definition 5.3:
(i) For all 2hI , 2hJ ≤ 2H, s ∈ Z, and 0 ≤ a ≤ L = hI + hJ − 1, the intermediate doubled
energies obey 2E + 2hJ + 2s − 2a ≤ 2E + 2H + 2s and 2E − 2s
− 2hJ + 2a ≤ 2E + 2H − 2s;
 
P
and the 8 × 8 Pascal–Vandermonde Gram identity iℓ=0 ℓi jℓ = i+j
holds (certified in
i
Lean 4 by free_fermion_shifted_crossing_energy_and_pascal_identities).
(ii) For 2H = 9 and 2E = 4, direct exact-Z and mod-2 (F2 ) evaluation in Python M3 confirms
the finite-energy matrix identity
(s)

MI,J F

≤E

= CIJ IdF≤E

across all 42 × 3 × 42 = 2,016/2,016 matrix entries (m ∈ {1, 2, 3}, s ∈ {−1, 0, 1}), every
(1)
(2)
intermediate energy bound, and unimodularity det CH = +1 (5 × 5), det CH = −1 (4 × 4),
(3)
det CH = +1 (1 × 1).

5.2

All-r Local-Weight Degenerations, Vandermonde Span, and Polytope
Benchmarks

Theorem 5.5 (All-r Characteristic-Free Local-Weight Degenerations and Sharp Vandermonde
Degree Span). Fix integers r ≥ 2 and q ≥ 2.
(i) Primary local-weight degeneration: For all g, h, v1 , v2 , . . . , vr ∈ Z on the hyperplane
P
g = h + rj=2 vj − (r − 1)v1 ,
g 2 + −h2 + 2(r − 1)hv1 − 2h


r
X

vj = (g − h)2 ≥ 0,

j=2

vanishing if and only if g = h.
(ii) Secondary local-weight degeneration: For all v1 , . . . , vr ∈ Z on
r
X

vj2 − (r − 1)v12 =

j=2

r
X

j=2 vj = (r − 1)v1 ,

Pr

(vj − v1 )2 ≥ 0,

j=2

vanishing if and only if v2 = · · · = vr = v1 .
(iii) Sharp Vandermonde degree span L = 2r(q − 1) + 1: For integer label tuples
(h, v1 , . . . , vr , g) ∈ {0, 1, . . . , q − 1}r+2 , define the Proposition 5.2 degree function
deg(h, v1 , . . . , vr , g) := q − 1 − h + (r − 1)v1 +


r
X

(q − 1 − vj ) + g.

j=2

14


Then 0 ≤ deg(h, v1 , . . . , vr , g) ≤ 2r(q − 1) for all tuples, both endpoints 0 and 2r(q − 1) are
attained (so the degree set has exact Vandermonde span L = 2r(q − 1) + 1), and the midpoint
P
slice deg = r(q − 1) coincides identically with the hyperplane g = h + rj=2 vj − (r − 1)v1 of
Part (i).
Proof. For (i), substituting

j=2 vj = g − h + (r − 1)v1 into the left-hand side gives

Pr

g 2 − h2 + 2(r − 1)hv1 − 2h g − h + (r − 1)v1


= g 2 − 2gh + h2 = (g − h)2 ≥ 0,

which vanishes if and only if g = h. For (ii), expanding the right-hand side and substituting
Pr
j=2 vj = (r − 1)v1 gives
r
X

(vj − v1 )2 =

j=2

r
X
j=2

vj2 − 2v1

r
X

vj + (r − 1)v12 =

j=2

r
X

vj2 − (r − 1)v12 ≥ 0,

j=2

which vanishes if and only if v2 = · · · = vr = v1 . For (iii), each of the four summands q − 1 − h ∈
P
[0, q − 1], (r − 1)v1 ∈ [0, (r − 1)(q − 1)], rj=2 (q − 1 − vj ) ∈ [0, (r − 1)(q − 1)], and g ∈ [0, q − 1] is
bounded below by 0 and above by its endpoint, yielding 0 ≤ deg ≤ (1+(r−1)+(r−1)+1)(q−1) =
2r(q − 1). Equality deg = 0 is attained at (h, v1 , v2 , . . . , vr , g) = (q − 1, 0, q − 1, . . . , q − 1, 0) and
deg = 2r(q−1) at (0, q−1, 0, . . . , 0, q−1), certifying the sharp Vandermonde span L = 2r(q−1)+1.
P
Finally, rewriting deg = r(q − 1) + g − h + (r − 1)v1 − rj=2 vj shows deg = r(q − 1) ⇐⇒ g =
P
h + rj=2 vj − (r − 1)v1 . All three parts are proved inductively over List Int for all r ≥ 2 (and
all q ≥ 2) in Lean 4 (common_label_copying_local_weight_degenerations and exterior_
car_z4_module_and_prop52_vandermonde_span) and cross-checked across 163 exact tuples in
Python M3.
Theorem 5.6 (Exact Spectral Polytope Mean-Width
Under the segment√ Benchmarks).

normalized Gaussian mean-width convention W (K) := 2π Eg∼N (0,I) maxx∈K ⟨g, x⟩ (normalized so that a unit segment [0, 1] satisfies W ([0, 1]) = 1, matching binary wire length ∥u − v∥ = 1):
(i) For every D ≥ 1, the unit hypercube [0, 1]D satisfies W ([0, 1]D ) = D against minimum
spanning tree length 2D − 1 (ratio 10/1023 at D = 10).
(ii) For every non-degenerate triangle T = conv{v0 , v1 , v2 } ⊂ Z2 with directed edges e1 = v1 − v0 ,
e2 = v2 −v1 , e3 = v0 −v2 , the Minkowski zonotope identity T +(−T ) = [0, e1 ]+[0, e2 ]+[0, e3 ]
holds: the 6 nonzero edge sums form the 6 vertices of a centrally symmetric hexagon, and
together with the origin give all 7 points {vi − vj : 0 ≤ i, j ≤ 2} (verified on test triangles in
M5).
(iii) For the equilateral triangle T of side length 1, W (T ) = 12 W (T + (−T )) = 32 while its Steiner
√
tree has length 3, yielding W (T )2 /Steiner(T )2 = 3/4 < 1.
Proof. Part (i) follows from Minkowski additivity of W over orthogonal unit segments ([0, 1]D =

PD
[0, ej ]) and MST({0, 1}D ) = 2D − 1. For (ii), since e1 + e2 + e3 = 0, the eight subset sums
Pj=1

j∈S ej (S ⊆ {1, 2, 3}) equal {0, e1 , e2 , e3 , −e3 , −e1 , −e2 , 0} = {vi − vj : 0 ≤ i, j ≤ 2}, whose
convex hull is simultaneously T + (−T ) and [0, e1 ] + [0, e2 ] + [0, e3 ]; non-degeneracy ensures the
6 nonzero differences ±e1 , ±e2 , ±e3 are distinct and form the 6 vertices of a centrally symmetric
hexagon. Part (iii) follows by W (T ) = 12 W (T + (−T )) = 12 (1 + 1 + 1) = 32 .

Remark 5.7 (Scope Assessment Relative to [4]). Every finite Part I algebraic engine we audited
V
(exterior CAR on (Z4 ), shifted-crossing mode identity across 2,016 Z/F2 entries and unimodularity for 2H ≤ 9, all-r local-weight degenerations and Vandermonde span L = 2r(q − 1) + 1)
passed 100% of our exact checks. Our contributions are self-contained quantitative sharpenings
and formal verifications of these algebraic and geometric components; we make no claims regarding the unformalized infinite-dimensional Hilbert-space lift or downstream tensor exponents
of [4].
15


6

Machine Verification, Formalization Boundary, and Reproducibility Ledger

All formal artifacts are archived directly inside this bundle under MIT licenses (lean/, src/,
tests/, data/), with exact checksums recorded in MANIFEST.sha256 and an explicit separation
between machine-checked Lean 4 claims and prose steps:
Remark 6.1 (Honest Formalization Boundary). Our standalone zero-import Lean 4.36.0 file
lean/EuclideanTensorSpectrumSharp.lean (1,779 lines) machine-checks all 14 headline declarations in Table 1 using only [propext, Quot.sound]: (1) the universal integer-scaled CAT(0)
2-square upper bound and exact rational benchmarks 28/15 < 135/71 < 31/16 < 2 (Theorem 2.2(i),(iii)); (2) the 2-configuration R1 dual polynomial factorization, exact swapped dual
attainment identity, and unique global minimum (r − 1)2 ≥ 0 (Theorem 2.2(i)–(ii)); (3) the
homogenized single-square quantitative quadratic stability identity (Theorem 2.3); (4) the 2D
crossing-rank separation interval theorem over integers (Theorem 3.2); (5) the 3-wire 4-cut
Parallelogram Law, equiangular Gram determinant factorization, and the complete constructive
if-and-only-if 7-principal-minor PSD characterization for 3 × 3 unit-diagonal symmetric Gram
matrices plus G(c, c, c) ⪰ 0 ⇐⇒ c ∈ [−1/2, 1] (Theorem 3.3); (6) the weighted 3-term triangle
inequality, strict dominance over max{12, 48γ/t}, universal 11
18 linear-bound kink ratio supremum,
∗
pointwise variational uniqueness of θk = 2γ/k, single-square paired concavity identity and < 4/3
gap, AND the universal AM-GM optimality identity, general-µ triangle inequality and variational
uniqueness, and 6 × /12× ratios of Corollary 4.5 (Theorems 4.3–4.4 & Corollary 4.5); (7) direct
V
V
linear-operator proofs of all three CAR relations on (Z4 ) for arbitrary v ∈ (Z4 ), shiftedcrossing intermediate energy bounds, and the 8 × 8 Pascal–Vandermonde identity (Lemma 5.2 &
Theorem 5.4(i)); and (8) all-r inductive local-weight degenerations, sharp Vandermonde degree
span L = 2r(q − 1) + 1 with endpoint attainment, and midpoint-hyperplane equivalence (Theorem 5.5). The remaining analytic steps are prose proofs: the metric-space CAT(0) Busemann
convexity axiom [1] and real square-root evaluation in Theorems 2.2–2.3; real-parameter lifting
and the external spectral-price monotonicity link to [4] in Section 3; Cauchy–Schwarz finite
summation, integral bounds, and Riemann-sum expansion in Section 4; and the 2,016-entry
finite-energy matrix evaluation and Section 5 polytope benchmarks (independently verified in
exact Z/Q Python M1–M5).
standalone
Theorem 6.2 (Lean 4.36.0 & Exact-Python Certification Summary). (i) The
zero-import Lean 4.36.0 file lean/EuclideanTensorSpectrumSharp.lean (1,779 lines)
compiles with exit code 0 under lean -DwarningAsError=true, with zero sorry, zero
warnings, and zero Classical.choice across all 14 headline declarations audited via
#print axioms (saved verbatim in LF-encoded data/lean_axioms_audit.txt; Table 1).
(ii) The stdlib-only exact Z/Q script src/verify_euclidean_tensor_spectrum_sharp.py
passes AST zero-float auditing (AST 0/0/0: zero float literals, zero float() calls, zero
ast.Div nodes) and pytest -W error (6/6 pass), certifying 96 exact Eisenstein quadraticstability checks (with 6 × 6 LDLT PSD certificates and exact R1 dual attainment at all 8
optima), 1,068 2D separation certificates (646 outside—384 in the jump zone—and 422
inside), 250 3D PSD 4-cut certificates plus 10 degenerate 7-minor boundary PSD checks
V
and 21 equiangular checks, 256 CAR basis-pair checks on (Z4 ), 2,016 shifted-crossing
Z/F2 entries, 163 local-weight checks, 256 two-sided lazy-walk sandwiches, 64 exact γ = t/4
kink checks, 100 Corollary 4.5 rational (µ, t, γ) checks, 64 exact AM-GM optimality
checks, and 96 variational checks. It emits the deterministic LF-encoded JSON report
data/verification_report.json (1,693 bytes) with SHA-256 digest
6b658a396345614766c8add8bea6b311509a8dd70c50b4edc6f230a0e19db97a.

16


Table 1: Verbatim Lean 4.36.0 #print axioms audit of all 14 headline theorems in
lean/EuclideanTensorSpectrumSharp.lean (1,779 lines, EXIT=0, -DwarningAsError=true,
0 sorry, 0 Classical.choice).
Declaration (EuclideanTensorSpectrumSharp.*)

Manuscript Mapping

Axioms

six_party_cat0_sharp_upper_bound
six_party_1d_euclidean_dual_lower_bound
six_party_exact_quadratic_stability
six_party_dual_attainment_and_lazy_walk_11_18_supremum
crossing_2d_pareto_frontier_separation
three_wire_parallelogram_and_gram_determinant_identity
gram3_seven_principal_minors_psd_iff
port_graph_lazy_walk_6x_sharpening
lazy_walk_pointwise_variational_optimality
lazy_walk_jensen_lower_bound_and_gap_4_3
lazy_walk_mu_optimized_amgm_and_slope_12x
free_fermion_shifted_crossing_energy_and_pascal_identities
common_label_copying_local_weight_degenerations
exterior_car_z4_module_and_prop52_vandermonde_span

Thm. 2.2(i),(iii) (CAT(0) 2-square)
Thm. 2.2(i)–(ii) (R1 dual + min)
Thm. 2.3 (single-square stability)
Thm. 2.2 dual + Thm. 4.4(ii) 11/18
Thm. 3.2(i) (2D separation)
Thm. 3.3(i),(iii) (4-cut + det)
Thm. 3.3(ii)–(iii) (7-minor PSD iff)
Thm. 4.3 & Thm. 4.4(ii) (2-sq + dom.)
Thm. 4.3 (unique θk∗ = 2γ/k)
Thm. 4.4(i) (lower bound + < 4/3 gap)
Cor. 4.5 (AM-GM + µ-opt + 6 × /12×)
Thm. 5.4(i) (energy + Pascal + CAR)
Thm. 5.5(i)–(ii) (all-r degenerations)
Lem. 5.2 (linear CAR) + Thm. 5.5(iii) (L)

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

References
[1] Martin R. Bridson and André Haefliger. Metric Spaces of Non-Positive Curvature, volume
319 of Grundlehren der mathematischen Wissenschaften. Springer, 1999.
[2] Matthias Christandl, Péter Vrana, and Jeroen Zuiddam. Universal points in the asymptotic
spectrum of tensors. Journal of the American Mathematical Society, 36(1):31–79, 2023.
[3] Manor Mendel and Assaf Naor. Nonlinear spectral calculus and super-expanders. Publications
Mathématiques de l’IHÉS, 119:1–95, 2014.
[4] OpenAI Math. Euclidean geometry in the asymptotic spectrum of tensors. Preprint,
github.com/openai/math (November 24, 2026, 86 pp.), November 2026.
[5] Rolf Schneider. Convex Bodies: The Brunn–Minkowski Theory. Cambridge University Press,
2nd edition, 2014.
[6] Volker Strassen. The asymptotic spectrum of tensors. Journal für die reine und angewandte
Mathematik, 384:102–152, 1988.
[7] Volker Strassen. Degeneration and complexity of bilinear maps: Some asymptotic spectra.
Journal für die reine und angewandte Mathematik, 413:127–180, 1991.

17
