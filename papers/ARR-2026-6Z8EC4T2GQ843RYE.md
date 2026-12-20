# Completely Heterogeneous Weighted Sum-of-Products Minkowski Dimension, Exact Smith-Ratio Ordering, Complete Assouad Spectrum, and Multi-Phase Freezing Cascades

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/](https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/ARR-2026-6Z8EC4T2GQ843RYE-v2.pdf](https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/ARR-2026-6Z8EC4T2GQ843RYE-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6Z8EC4T2GQ843RYE` (`v2`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Minkowski dimension, Assouad spectrum, iterated sum-product sets, Smith's rule, dyadic-shell min-cut LP, freezing cascades, Cantor-Bendixson rank, plastic constant, Lean 4 formalization, zero-float verification
- **AIRR-RATING-1.4 Screening:** 4.38/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266z8ec4t2gq843rye.v2](https://n2t.net/ark:/77985/a1arr20266z8ec4t2gq843rye.v2)

## How to Cite

> Lluis Eriksson (2026). Completely Heterogeneous Weighted Sum-of-Products Minkowski Dimension, Exact Smith-Ratio Ordering, Complete Assouad Spectrum, and Multi-Phase Freezing Cascades. AIRR.SCIENCE, ARR-2026-6Z8EC4T2GQ843RYE (v2). https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/

```bibtex
@article{arr_2026_6z8ec4t2gq843rye,
  author  = {Lluis Eriksson},
  title   = {{Completely Heterogeneous Weighted Sum-of-Products Minkowski Dimension, Exact Smith-Ratio Ordering, Complete Assouad Spectrum, and Multi-Phase Freezing Cascades}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6Z8EC4T2GQ843RYE (v2)},
  url     = {https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/},
}
```

## Abstract

For any real decay exponent tau > 0, let F^(tau) = {n^(-tau): n in Z+} U {0}, let F_{m,tau} denote its m-fold arithmetic sumset, and let kappa_tau = 1 + 1/tau > 1. Gu and Jiang (arXiv:2611.41355) determined the Minkowski dimension of finite heterogeneous products prod_{j=1}^s F_{m_j,tau_j} and of the quadratic Taylor set T_{2,m} = F_m + F_m^2 at tau = 1, posing higher-degree Taylor sets T_{k,m} = sum_{r=1}^k (F_m)^r (k >= 3) as Conjecture 1.5; version 1 of this record resolved Conjecture 1.5 and uniform-exponent sums of products while leaving heterogeneous factor exponents tau_{r,j} open. In this substantially expanded, fully self-contained version 2, we solve the completely heterogeneous, arbitrarily weighted sum-of-products problem Omega(m, tau; c) = sum_{r=1}^k c_r prod_{j=1}^{s_r} F_{m_{r,j}, tau_{r,j}} subset R for arbitrary multiplicities m_{r,j} in Z+, arbitrary real exponents tau_{r,j} > 0, and arbitrary nonzero real weights c_r in R \ {0}, proving five main theorems with zero unproved external lemmas: (1) Completely Heterogeneous Master Theorem and Exact Smith-Ratio Rule: dim_M(Omega) exists, is independent of the nonzero weights c, and equals 1 - 1/D_max(m, tau); in the heterogeneous dyadic-shell min-cut LP, backward induction establishes joint extreme-point reduction, all adjacent block swaps hold unconditionally for arbitrary kappa_{r,j} > 1, penalty swaps are multiplier-independent, active products telescope into P_r(j_r^*) - 1, and active products are ordered uniquely by Smith's ratio rho(r, j_r^*) = (P_r(j_r^*) - 1)/(kappa_{r, j_r^*} - 1), matched by a signed three-stage hybrid lower bound with overshoot/undershoot sign steering. (2) Universal tau <= 1 Permanent-Activity Principle, rho(r,j) < K_r Non-Freezing Criterion, and Three Genuinely Heterogeneous Transitions: exact Smith-ratio order-reversal cusp in F_{2,1}F_{2,tau} + F_{2,1/2}F_{2,2} at tau = 4 (D_max = 529/8), active dominant-factor switching in F_{2,tau}F_{3,1} + F_{2,1} at tau_sw^* = (1+sqrt(1217))/38, and multiplicity-reversed freezing in (F_{2,3/2})^5 + (F_{2,40})^4. (3) Complete Fractal Dimension Spectrum and Exact Assouad Spectrum: dim_H = dim_P = dim_L = 0, dim_M = 1 - 1/D_max, exact Fraser-Yu Assouad spectrum dim_A^theta(Omega) = min{(1 - 1/D_max)/(1 - theta), 1} with sharp phase transition at theta_* = 1/D_max, dim_A(Omega) = 1, and exponent/weight-invariant Cantor-Bendixson rank CB(Omega) = k + M_base. (4) Multi-Phase Uniform Freezing Cascades and Algebraic Coincidences: discrete unimodality, G_r <= 1 vs >= 2 dichotomy, mixed-exponent (p-1)(q-1) <= 1 vs >= 2 boundary, golden-ratio convergence tau_s^*(2) - phi ~ phi^(3-s)/sqrt(5), and unique plastic-constant coincidence tau_3^*(2) = tau_inf(5) = (rho - 1)^(-1). Verified by 20 standalone zero-Mathlib Lean 4.36.0 theorems (0 sorryAx, 0 Lean.ofReduceBool, 2 zero-axiom kernels), an AST-audited pure-Z/Q Python verifier (7,355 AST nodes, 1,717 exact assertions, 0 floats, 0 true-divisions), and 6/6 adversarial pytest suites.

## Full Text

=== PAGE 1 ===
Completely Heterogeneous Weighted Sum-of-Products
Minkowski Dimension, Exact Smith-Ratio Ordering,
Complete Assouad Spectrum, and Multi-Phase
Freezing Cascades
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 7, 2026
Abstract
For any real decay exponent τ > 0, let F (τ) := {n−τ : n ∈Z+} ∪{0}, let Fm,τ denote its
m-fold arithmetic sumset, and let κτ := 1+1/τ > 1. Recently, Gu and Jiang [8] determined the
Minkowski dimension of finite heterogeneous products Qs
j=1 Fmj,τj and of the quadratic Taylor
set T2,m = Fm +F 2
m at τ = 1, posing the higher-degree Taylor sets Tk,m = Pk
r=1(Fm)r (k ≥3)
as Conjecture 1.5; version 1 of this record resolved Conjecture 1.5 and uniform-exponent sums
of products Pk
r=1
Qsr
j=1 Fmr,j,τ while leaving heterogeneous factor exponents τr,j open.
In this substantially expanded and fully self-contained version 2, we solve the completely
heterogeneous, arbitrarily weighted sum-of-products problem
Ω(m, τ; c) :=
k
X
r=1
cr
sr
Y
j=1
Fmr,j,τr,j ⊂R
for arbitrary multiplicities mr,j ∈Z+, arbitrary real exponents τr,j > 0, and arbitrary nonzero
real weights cr ∈R \ {0}, establishing five main theorems with zero unproved external lemmas:
1. Completely Heterogeneous Master Theorem & Exact Smith-Ratio Rule (The-
orem 3.1):
The Minkowski dimension of Ω(m, τ; c) exists, is independent of the
nonzero weights c, and equals dimM(Ω) = 1 −1/Dmax(m, τ) with covering bound
Nn−Dmax(Ω) ≤C nDmax−1(log n)N. In the heterogeneous dyadic-shell min-cut LP, ev-
ery adjacent block swap holds unconditionally for arbitrary κr,j > 1, penalty swaps depend
only on scale order (independent of multipliers κr,j), each active product telescopes into
Pr(j∗
r)−1, and active products are ordered uniquely by Smith’s ratio ρ(r, j∗
r) := Pr(j∗
r )−1
κr,j∗r −1 ,
yielding the one-line recurrence D(q) = κqD(q−1) −Πq−1(Pq −1). A signed three-stage
hybrid near-0/near-1 approximation (with overshoot/undershoot sign steering) matches
Dmax for every c ∈(R \ {0})k.
2. Universal τ ≤1 Permanent-Activity Principle, ρ < Kr Non-Freezing Criterion,
and New Heterogeneous Transitions (Theorem 4.1): Any product possessing at least
one factor with τr,j ≤1—or more generally any factor satisfying ρ(r, j) < Kr—is strictly
active in every global maximizer regardless of all other exponents, vastly generalizing
Conjecture 1.5. Conversely, heterogeneous exponents induce three phenomena invisible
at uniform τ: an exact Smith-ratio order-reversal cusp (Ωcusp(τ) = F2,1F2,τ + F2,1/2F2,2
at τ = 4 with r∗
0 ≡2), active dominant-factor switching (Ωsw(τ) = F2,τF3,1 + F2,1 at
τ ∗
sw = 1+
√
1217
38
), and multiplicity-reversed freezing (G1 = 4 active while G2 = 3 freezes).
3. Complete Fractal Dimension Spectrum & Exact Assouad Spectrum (Theo-
rem 5.1): Across every heterogeneous Ω(m, τ; c) with D = Dmax > 1, dimH(Ω) =
dimP(Ω) = dimL(Ω) = 0, dimM(Ω) = 1 −1/D, the Fraser–Yu Assouad spectrum is
dimθ
A(Ω) = min{ 1−1/D
1−θ , 1} for every θ ∈(0, 1) with sharp phase transition at θ∗= 1/D,
dimA(Ω) = 1, and the Cantor–Bendixson rank is CB(Ω) = k + Mbase.
1
AIRR.SCIENCE  ·  ARR-2026-6Z8EC4T2GQ843RYE v2  [math.CA]  7 Dec 2026

=== PAGE 2 ===
4. Uniform Freezing Cascades, Golden-Ratio Law & Algebraic Coincidences
(Theorems 6.1 and 6.2): Recovers and sharpens the unimodal multi-phase freezing
cascade, mixed-exponent (p −1)(q −1) ≤1 vs. ≥2 dichotomy, golden-ratio convergence
τ ∗
s (2) −φ ∼
1
√
5φ3−s, unique adjacent coincidences τ ∗
4 (2) = τ∞(3) and τ ∗
3 (3) = τ∞(4),
plastic-constant coincidence τ ∗
3 (2) = τ∞(5), and Taylor relative-gap bounds.
5. Modular Lean 4.36.0 & Pure-Z/Q Certification (Section 7): Verified by 20
substantive standalone zero-Mathlib Lean 4.36.0 theorems across 4 modules (including
inductive list proofs of penalty telescoping, recurrence unfolding, heterogeneous/uniform
summation-by-parts, and permanent activity; 0 sorryAx, 0 Lean.ofReduceBool), an
AST-audited zero-float pure-Z/Q Python verifier (1,717 assertions, 7,355 AST nodes), and
6/6 adversarial pytest suites.
Keywords: Minkowski dimension, Assouad spectrum, iterated sum-product sets, heterogeneous
exponents, Smith’s rule, dyadic shell linear programming, freezing cascades, Cantor–Bendixson
rank, Lean 4 formalization.
MSC 2020: Primary 28A80; Secondary 11B13, 11D68, 90C05.
1
Introduction
Understanding how arithmetic addition A + B = {a + b : a ∈A, b ∈B} and multiplication
AB = {ab : a ∈A, b ∈B} govern metric complexity is a central theme uniting additive
combinatorics [4, 3, 11] and fractal geometry [5, 10, 6]. For reciprocal power sequences
F (τ) := {n−τ : n ∈Z+} ∪{0}
(τ > 0),
and their m-fold sumsets Fm,τ := F (τ) + · · · + F (τ) (F0,τ := {0}, Fm := Fm,1), classical convex-
sequence estimates [5, 9, 12] yield dimM(F (τ)) =
1
1+τ = 1 −κ−1
τ
where κτ := 1 + 1/τ > 1,
and Chen, Jiang, and Wu [1] (building on Fraser, Howroyd, and Yu [6] and Egyptian-fraction
expansions [2]) proved dimM(Fm,τ) = 1 −κ−m
τ
.
Gu and Jiang [8] initiated the study of iterated sum-product sets generated by Fm,τ, estab-
lishing the exact Minkowski dimension of a single heterogeneous product Pm,τ = Qs
j=1 Fmj,τj:
dimM(Pm,τ) = 1 −
1
D(m, τ),
D(m, τ) = max
n s
Y
j=1
κmj−1
τj
, max
1≤i≤s

1 + (κmi
τi −1)
Y
j̸=i
κmj−1
τj
o
,
(1)
and resolving the quadratic Taylor set T2,m = Fm + F 2
m at τ = 1 via ad-hoc Egyptian-fraction
layer decompositions while posing the higher-degree Taylor sets Tk,m = Pk
r=1(Fm)r (k ≥3) as
Conjecture 1.5:
dimM(Tk,m) = 1−
1
dk,m
,
dk,m := 2km+ k(k−1)
2
(m−1)−
k−1
X
i=1
2
(k−i)(k−i−1)
2
(m−1)+i−12(k−i)(m−1)−1
.
(2)
Version 1 of the present AIRR record resolved Conjecture 1.5 and determined dimM(Pk
r=1
Qsr
j=1 Fmr,j,τ)
for a common decay exponent τ > 0, leaving the heterogeneous-exponent problem (different
τr,j > 0 across factors and summands) open in Remark 6.1, relying on three cited lemmas from [8]
without reproving them, and providing only a small 11-lemma Lean 4 file.
1.1
Key advances in version 2
In this version 2, we remove every restriction of version 1 and build a completely self-contained
theory for arbitrary heterogeneous weighted sums of products
Ω(m, τ; c) :=
k
X
r=1
cr
sr
Y
j=1
Fmr,j,τr,j ⊂R,
(3)
where k ∈Z+, sr ∈Z+, mr,j ∈Z+, τr,j ∈(0, ∞) (with κr,j := 1 + 1/τr,j > 1), and cr ∈R \ {0}
are arbitrary nonzero real coefficients. Crucially:
2

=== PAGE 3 ===
1. Resolution of Remark 6.1 of v1 (Heterogeneous Smith-Ratio Rule): Despite factor-
dependent multiplicative ratios κr,j, we discover that all three LP adjacent-swap lemmas
remain unconditionally valid across arbitrary κr,j > 1, penalty sorting inside the suffix is
completely independent of the multipliers κr,j (Theorem 3.1, Step 5), each active product
telescopes into a single factor Pr(j∗
r) −1, and optimal ordering of active products is governed
by Smith’s rule on the exact ratio ρ(r, j∗
r) = Pr(j∗
r )−1
κr,j∗r −1 .
2. Sign-Invariance via Overshoot/Undershoot Steering: We prove that arbitrary nonzero
real weights c1, . . . , ck ∈R \ {0} (including arbitrary negative signs and cancellations) leave
both dimM(Ω) and CB(Ω) completely invariant.
3. Universal Permanent Activity & New Heterogeneous Phase Transitions: We
establish the sharp τr,j ≤1 permanent-activity principle and the sharper ρ(r, j) < Kr non-
freezing criterion, alongside explicit rational witnesses for three genuinely heterogeneous
transitions (Smith-ratio order-reversal cusp, active dominant-factor switching, and multiplicity-
reversed freezing).
4. Complete Fractal Dimension Spectrum: Using our matching lower bound, we determine
the exact Fraser–Yu Assouad spectrum dimθ
A(Ω) = min
 1−1/Dmax
1−θ
, 1
	 for all θ ∈(0, 1),
proving dimA(Ω) = 1 with sharp transition at θ∗= 1/Dmax.
5. Full Self-Containment, Step 4 Repair, and Modular Lean 4.36.0: Section 2 reproves
all three previously cited auxiliary lemmas from scratch; Step 4 of Theorem 3.1 replaces
v1’s compressed vertex reduction with an airtight commuting-maximum proof; and Section 7
upgrades Lean 4 to 20 substantive modular theorems across 4 files (including genuine inductive
proofs over arbitrary Lists).
2
Self-Contained Analytic and Topological Toolbox
For any nonempty bounded E ⊂R and r > 0, let Nr(E) be the minimum number of closed
intervals of length r covering E, and Er := {x ∈R : dist(x, E) ≤r}. The upper and lower
Minkowski (box-counting) dimensions satisfy [5]
dimM(E) = lim sup
r→0+
log Nr(E)
−log r
= 1 −lim inf
r→0+
log L(Er)
log r
,
dimM(E) = 1 −lim sup
r→0+
log L(Er)
log r
,
(4)
where L is Lebesgue measure. We now prove from first principles the three self-contained lemmas
needed for our signed lower bound and Cantor–Bendixson rank theorem.
Lemma 2.1 (Self-contained signed single-sumset approximation). Let m ∈Z+ and τ > 0 with
κ = κτ = 1 + 1/τ. There exist constants δ1 = δ1(m, τ) ∈(0, 1) and C1 = C1(m, τ) > 0 such that
for every x ∈(0, δ1) and every prescribed sign σ ∈{+1, −1}, there exists v ∈Fm,τ satisfying
0 ≤σ(x −v) ≤C1 xκm.
(5)
Proof. Induct on m ≥1. For m = 1, choose δ1 := 2−τ so that for x ∈(0, δ1) there is a unique
integer n ≥2 with n−τ < x ≤(n −1)−τ. By the Mean Value Theorem on t 7→t−τ on [n −1, n],
(n −1)−τ −n−τ ≤τ(n −1)−τ−1 ≤τ2τ+1n−τ−1 < τ2τ+1xκ.
Setting v := n−τ ∈F (τ) when σ = +1 gives 0 < x −v ≤(n −1)−τ −n−τ < τ2τ+1xκ; setting
v := (n −1)−τ ∈F (τ) when σ = −1 gives 0 ≤v −x < (n −1)−τ −n−τ < τ2τ+1xκ.
For the inductive step from m−1 to m ≥2, choose δ1(m, τ) small enough that x ∈(0, δ1) gives
n ≥2 with n−τ < x ≤(n −1)−τ and x′ := x −n−τ < δ1(m −1, τ) (since x′ ≤τ2τ+1xκ). If x′ = 0,
set v := n−τ ∈Fm,τ (zero error). Otherwise apply the induction hypothesis to x′ ∈(0, δ1(m−1, τ))
with sign σ to obtain w ∈Fm−1,τ satisfying 0 ≤σ(x′ −w) ≤C1(m −1, τ)(x′)κm−1. Setting
v := n−τ + w ∈Fm,τ yields x −v = x′ −w and 0 ≤σ(x −v) ≤C1(m −1, τ)(τ2τ+1)κm−1xκm.
3

=== PAGE 4 ===
Lemma 2.2 (Self-contained signed heterogeneous near-1 product approximation). Let s ∈Z+,
n = (n1, . . . , ns) ∈(Z+)s, and τ = (τ1, . . . , τs) ∈(0, ∞)s, and set K := Qs
j=1 κnj−1
τj
≥1.
(a) If K = 1 (every nj = 1), then u = 1 ∈Qs
j=1 Fnj,τj trivially satisfies 0 ≤1 + x −u = x = xK
for all x > 0.
(b) If K > 1 (at least one nj ≥2), there exist δ2 = δ2(n, τ) ∈(0, 1) and C2 = C2(n, τ) > 0 such
that for every x ∈(0, δ2) and every prescribed sign σ ∈{+1, −1}, there exists u ∈Qs
j=1 Fnj,τj
satisfying
0 ≤σ(1 + x −u) ≤C2 xK.
(6)
Proof. Part (a) is immediate. For Part (b), permute the factors so that ns ≥2, and induct on
s ≥1. For s = 1, n1 −1 ≥1; Lemma 2.1 produces v ∈Fn1−1,τ1 with 0 ≤σ(x −v) ≤C1xκn1−1
τ1
,
and setting u := 1 + v ∈Fn1,τ1 gives 1 + x −u = x −v.
For s ≥2, let K′ := Qs−1
j=1 κnj−1
τj
≥1. Applying the induction hypothesis (with σ = +1,
or Part (a) if K′ = 1) to factors 1, . . . , s −1 yields u′ ∈Qs−1
j=1 Fnj,τj with 1 ≤u′ ≤1 + x and
0 ≤1 + x −u′ ≤C′xK′. If u′ = 1 + x, set us := 1 and u := u′, giving zero error. Otherwise
set η := (1 + x −u′)/u′ ∈(0, C′xK′). Choosing δ2 small enough that C′δK′
2
< δ1(ns −1, τs),
Lemma 2.1 (since ns −1 ≥1) produces vs ∈Fns−1,τs with 0 ≤σ(η −vs) ≤C1ηκns−1
τs
. Putting
us := 1+vs ∈Fns,τs and u := u′us ∈Qs
j=1 Fnj,τj gives 1+x−u = u′(η −vs), and since 1 ≤u′ ≤2,
0 ≤σ(1 + x −u) = u′ · σ(η −vs) ≤2C1(C′)κns−1
τs
xK′κns−1
τs
= C2xK.
Lemma 2.3 (Self-contained compact sumset derived-set identity). For any nonempty compact
subsets A, B ⊂R, the derived set D(A + B) satisfies D(A + B) = (D(A) + B) ∪(A + D(B)).
Proof. If a ∈D(A) and b ∈B, choosing distinct ai ∈A with ai →a gives distinct ai + b ∈A + B
converging to a + b, so D(A) + B ⊆D(A + B); symmetrically A + D(B) ⊆D(A + B). Conversely,
if z ∈D(A + B), pick pairwise distinct zi = ai + bi ∈A + B (ai ∈A, bi ∈B) with zi →z. By
compactness of A × B, passing to a subsequence we may assume ai →a ∈A and bi →b ∈B, so
z = a + b. Since the sums ai + bi are pairwise distinct, at least one of (ai) or (bi) takes infinitely
many distinct values, forcing either a ∈D(A) or b ∈D(B), hence z ∈(D(A)+B)∪(A+D(B)).
3
Completely Heterogeneous Weighted Master Theorem and
Exact Smith-Ratio Rule
Fix k ∈Z+, multiplicities m = (m1, . . . , mk) with mr = (mr,1, . . . , mr,sr) ∈(Z+)sr, heterogeneous
exponents τ = (τ 1, . . . , τ k) with τr,j ∈(0, ∞), and nonzero real weights c = (c1, . . . , ck) ∈
(R \ {0})k. Set κr,j := 1 + 1/τr,j > 1,
Kr :=
sr
Y
j=1
κmr,j−1
r,j
≥1,
Kbase :=
k
Y
r=1
Kr ≥1,
Lr :=
sr
X
j=1
(mr,j−1),
Mbase :=
k
X
r=1
Lr.
For each product r ∈{1, . . . , k} and candidate dominant factor j ∈{1, . . . , sr}, define its penalty
multiplier and Smith ratio:
Pr(j) :=
Y
l̸=j
κmr,l−1
r,l
≥1,
ρ(r, j) := Pr(j) −1
κr,j −1
= τr,j
Pr(j) −1
 ≥0
(7)
(with empty product Pr(j) = 1 when sr = 1). For any active subset A ⊆{1, . . . , k} of cardinality
r0 = |A| and any dominant-factor selection j∗= (j∗
r)r∈A ∈Q
r∈A{1, . . . , sr}, order the elements
of A as a1, a2, . . . , ar0 in nondecreasing order of Smith ratio:
0 ≤ρ(a1, j∗
a1) ≤ρ(a2, j∗
a2) ≤· · · ≤ρ(ar0, j∗
ar0).
(8)
4

=== PAGE 5 ===
Writing κq := κaq,j∗aq , Pq := Paq(j∗
aq), and prefix penalty products Π0 := 1, Πq := Qq
l=1 Pl, define
the Smith-ordered heterogeneous exponent DSmith(A, j∗) := D(r0) via the one-line recurrence
D(0) := Kbase,
D(q) := κq D(q−1) −Πq−1(Pq −1)
(1 ≤q ≤r0),
(9)
which unfolds identically (Lean 4 thm07, proved by induction over arbitrary lists) to
DSmith(A, j∗) = Kbase
r0
Y
l=1
κl −
r0
X
q=1

r0
Y
l=q+1
κl
q−1
Y
l=1
Pl

(Pq −1).
(10)
Set the global maximum over all 2k-weighted active/dominant configurations
Dmax(m, τ) :=
max
A⊆{1,...,k}
max
j∗∈Q
r∈A{1,...,sr} DSmith(A, j∗).
(11)
Note that for k = 1, (11) reduces immediately to Gu–Jiang’s heterogeneous product formula (1)
(A = ∅gives K1 = D0; A = {1}, j∗
1 = i gives κiK1 −(P1(i) −1) = 1 + (κmi
i
−1)P1(i) = Di);
and for uniform τr,j ≡τ, ρ(r, j) = τ(κLr−(mr,j−1) −1) is minimized at mr,j = Mr (giving
Gr = Lr −(Mr −1)) and sorted identically to G1 ≤· · · ≤Gk, recovering v1’s uniform master
formula.
Theorem 3.1 (Completely Heterogeneous Weighted Sum-of-Products Master Theorem). For
every k ∈Z+, m = (m1, . . . , mk), heterogeneous exponent tuple τ ∈(0, ∞)N (N := P
r,j mr,j),
and arbitrary nonzero real weight vector c ∈(R \ {0})k, the Minkowski dimension of Ω(m, τ; c) =
Pk
r=1 cr
Qsr
j=1 Fmr,j,τr,j exists, is independent of c, and equals
dimM
Ω(m, τ; c)
 = 1 −
1
Dmax(m, τ).
(12)
Moreover, there exists a constant C = C(m, τ, c) > 0 such that for all integers n ≥2,
Nn−Dmax(m,τ)
Ω(m, τ; c)
 ≤C nDmax(m,τ)−1(log n)N.
(13)
3.1
Upper bound via heterogeneous dyadic-shell min-cut LP and Smith’s rule
Proof of the upper bound (13). Fix n ≥2, set D := Dmax(m, τ) ≥maxr κr,1 > 1, ρ := n−D, and
Cc := maxr |cr| > 0. Every y ∈Ω(m, τ; c) has a representation y = Pk
r=1 cr
Qsr
j=1 xr,j with
xr,j = Pmr,j
u=1 a−τr,j
r,j,u and ar,j,1 ≤· · · ≤ar,j,mr,j in Z+ ∪{∞} (∞−τ := 0).
Step 1: Heterogeneous dyadic shells. If ar,j,1 = ∞for any j ∈{1, . . . , sr}, then xr,j = 0,
so product r is identically 0 and is classified as truncated (zero variation). Otherwise every
leading denominator ar,j,1 is finite, and for every finite ar,j,u ∈Z+ let kr,j,u ∈Z≥0 satisfy
2kr,j,u ≤ar,j,u < 2kr,j,u+1 with normalized logarithmic scale αr,j,u := τr,jkr,j,u/ log2 n ≥0 (and
αr,j,u = +∞if ar,j,u = ∞). Then 2−τr,jn−αr,j,u < a−τr,j
r,j,u ≤n−αr,j,u. Define
Ar :=
sr
X
j=1
αr,j,1 ∈[0, ∞),
gr,j := Ar −αr,j,1 ≥0,
Er,j,u := gr,j + αr,j,u ≥Ar
(u ≥2).
Call product r kept if Ar < D (and truncated otherwise), and a tail index (r, j, u) (u ≥2)
kept if product r is kept and Er,j,u < D. Every kept variable satisfies 0 ≤kr,j,u <
D
τmin log2 n
(τmin := minr,j τr,j > 0), so the number of distinct shells S specifying the kept subsets and
dyadic integers kr,j,u is at most C1(m, τ)(log n)N. It suffices to show Nρ(ΩS) ≤C2(m, τ, c)nD−1
uniformly over all shells S.
Step 2: Telescoping perturbation bound and min-cut inequality. Fix a shell S and
collect all kept items into I = (I1, . . . , ImI), sorted by nondecreasing perturbation scales 0 ≤
E1 ≤· · · ≤EmI < D with every leading item Lr preceding all of its kept tail items Tr,j,u (and
EmI+1 := D):
5

=== PAGE 6 ===
• each kept leading item Lr has scale E(Lr) = Ar and heterogeneous logarithmic counting cost
c(Lr) =
sr
X
j=1
αr,j,1
τr,j
=
sr
X
j=1
(κr,j −1)αr,j,1;
• each kept tail item Tr,j,u (u ≥2) has scale E(Tr,j,u) = Er,j,u and heterogeneous cost
c(Tr,j,u) = αr,j,u
τr,j
= (κr,j −1)(Er,j,u −gr,j).
For any cut t ∈{0, . . . , mI}, freezing I1, . . . , It incurs at most n
Pt
i=1 ci integer choices. The
unfrozen variation of every truncated or unfrozen product r is bounded by |cr|(Q
j mr,j)n−Et+1
(and identically 0 if some ar,j,1 = ∞), while for every frozen product r (xr,j = xfix
r,j + δr,j),
every unfrozen tail summand satisfies a−τr,j
r,j,u
≤n−(Et+1−Ar)n−αr,j,1 ≤2τmaxn−(Et+1−Ar)a−τr,j
r,j,1
(τmax := maxr,j τr,j). Expanding the telescoping product difference gives residual variation at
most
|cr|
sr
X
j0=1
δr,j0
Y
j̸=j0
(mr,ja−τr,j
r,j,1 ) ≤Ccsr2τmax sr
Y
j=1
mr,j

n−Et+1.
Summing over r = 1, . . . , k gives diameter ≤C3(m, τ, c)n−Et+1 (note C3 depends explicitly only
on m, τ, c and not on n or S). Covering each residual interval by ≤(C3 + 1)nD−Et+1 intervals of
length ρ = n−D and minimizing over t yields
Nρ(ΩS) ≤(C3 + 1) nD−λ,
λ :=
max
0≤t≤mI

Et+1 −
t
X
i=1
ci

> 0.
(14)
Step 3: Normalization, upper envelope, and feasible completion. Rescale ˆEi := Ei/λ,
ˆαr,j,1 := αr,j,1/λ, ˆAr := Ar/λ, ˆgr,j := gr,j/λ, ˆci := ci/λ. With eSt := 1+Pt
i=1 ˆci, we have ˆEt+1 ≤eSt
for all t and D/λ ≤eSmI; hence proving eSmI ≤D gives λ ≥1. Define the heterogeneous upper
envelope S0 := 1 recursively along (I1, . . . , ImI):
• at It = Lr: St := St−1 + Psr
j=1(κr,j −1)ˆαr,j,1;
• at It = Tr,j,u: St := κr,jSt−1 −(κr,j −1)ˆgr,j.
Since ˆEt ≤eSt−1 and κr,j > 1, induction gives eSt ≤St for all t, and ˆα lies in the coupled compact
polytope
P(π) :=
n
ˆα : ˆαr,j,1 ≥0,
sr
X
j=1
ˆαr,j,1 ≤Spos(r)−1 for all 1 ≤r ≤k
o
.
(15)
Induction shows St is nondecreasing on P(π) (at Tr,j,u, ˆgr,j ≤ˆAr ≤Spos(r)−1 ≤St−1). Appending
missing tail items of kept products at the end, and appending truncated products with ˆαr = 0
followed by their Lr tails at the end, preserves (15) and cannot decrease S, embedding the shell
into a complete valid ordering π of all M := k + Mbase items with SM(π, ˆα) ≥eSmI.
Step 4: Commuting-maximum extreme-point reduction and heterogeneous adjacent
swaps. Fix any complete valid ordering π, and index products by leading positions pos(σ(1)) <
· · · < pos(σ(k)). We claim directly that
max
ˆα∈P(π) SM(π, ˆα) =
max
(ϵ,j∗)∈{0,1}k×Q
r{1,...,sr} SM
π, ˆα(ϵ,j∗),
(16)
where ˆα(ϵ,j∗) is the joint extreme point setting ˆαr = 0 if ϵr = 0 (frozen) and ˆαr = Spos(r)−1 ej∗r
if ϵr = 1 (active). Indeed, prove by backward induction on l = k, k −1, . . . , 1 that for every
fixed prefix (ˆασ(1), . . . , ˆασ(l−1)) and every fixed suffix vertex pattern v>l = (ϵσ(m), j∗
σ(m))m>l,
the resulting map ˆασ(l) 7→SM(π, ˆα≤l, v>l) is a single affine function of ˆασ(l) (because every
6

=== PAGE 7 ===
update in the recurrence after pos(σ(l)) is homogeneous linear in (St−1, ˆα≤l) once v>l fixes each
subsequent ˆασ(m) as a fixed linear multiple of Spos(σ(m))−1!). Its maximum over the compact
simplex {ˆασ(l) ≥0 : P
j ˆασ(l),j,1 ≤Spos(σ(l))−1} is therefore attained at a vertex vl = (ϵσ(l), j∗
σ(l)).
Commuting the finite maximum over v>l with maxˆασ(l) completes the induction and proves (16)
with zero convexity ambiguity.
At any joint extreme point (ϵ, j∗), move all frozen Lr (ˆαr = 0, no-op) to the front of π, and
label all tail items of frozen products together with dominant-factor tail items of active products as
effective Z items (Zeff, update St = κzSt−1 with κz > 1), active leading items as Lact
r
(St = κLSt−1,
ˆAr = St−1), and non-dominant tail items of active products as Pact
r
(St = κpSt−1 −(κp −1) ˆAr).
Among all global maximizers (π∗, ˆα∗) that are joint extreme points with frozen Lr at the front,
choose one minimizing block-order inversions with respect to Lact ≺Zeff ≺Pact. Any adjacent
inversion (t, t + 1) (with S := St−1 > 0) contradicts optimality or minimality for arbitrary
heterogeneous multipliers κL, κz, κp > 1:
1. (Zeff(κz), Lact
r (κL)) →(Lact
r , Zeff) (Lean 4 thm01): setting ˆαnew
r
= S ej∗r gives Snew
t+1 = κzκLS =
Sold
t+1 and ˆAnew
r
= S < κzS = ˆAold
r , strictly increasing SM if product r has any penalty item
and strictly reducing inversions otherwise.
2. (Pact
r′ (κp), Lact
r (κL)) →(Lact
r , Pact
r′ ) (Lean 4 thm02): automatically r′̸ = r and ˆAr′ ≤S; setting
ˆαnew
r
= S ej∗r yields ˆAnew
r
≤ˆAold
r
and Snew
t+1 −Sold
t+1 = (κL−1)(κp−1) ˆAr′ > 0, strictly increasing
SM across every suffix.
3. (Pact
r (κp), Zeff(κz)) →(Zeff, Pact
r ) (Lean 4 thm03): gives Snew
t+1 −Sold
t+1 = (κz −1)(κp −1) ˆAr > 0,
strictly increasing SM.
Hence (π∗, ˆα∗) has canonical Lact–Zeff–Pact block order.
Step 5: Multiplier-independent penalty sorting, exact block telescoping, and Smith’s
rule. Let A = {r : ϵr = 1} (r0 = |A|). If r0 = 0, SM = Kbase = DSmith(∅) ≤Dmax. Assume
r0 ≥1 and let the active leading block be ordered as ι(1), . . . , ι(r0), so ˆAι(q) = Qq−1
l=1 κ∗
ι(l) is strictly
increasing in q. In the trailing penalty block Pact with item pairs (µ1, B1), . . . , (µPact, BPact)
(µu > 1), iterating S ←µuS −(µu −1)Bu gives
SM = Kbase
r0
Y
q=1
κ∗
ι(q) −
Pact
X
u=1
 Pact
Y
v=u+1
µv

(µu −1)Bu.
Swapping any adjacent penalty pair ((µu, Bu), (µu+1, Bu+1)) changes the local subtracted penalty
by
µu+1(µu−1)Bu+(µu+1−1)Bu+1
−
µu(µu+1−1)Bu+1+(µu−1)Bu
 = (µu−1)(µu+1−1)(Bu−Bu+1)
(17)
(Lean 4 thm04), which is completely independent of the relative size of µu and µu+1. Therefore
the maximum is attained uniquely when B1 ≤· · · ≤BPact, grouping all penalty items of ι(q)
(which share the identical scale B = ˆAι(q)) consecutively in order q = 1, 2, . . . , r0. Within each
block q, the penalty items telescope identically (Lean 4 thm05, proved by induction over arbitrary
multiplier lists) into (Pι(q)(j∗
ι(q)) −1) ˆAι(q), yielding
SM(ι) = Kbase
r0
Y
q=1
κ∗
ι(q) −
r0
X
q=1
q−1
Y
l=1
κ∗
ι(l)

r0
Y
l=q+1
P ∗
ι(l)
P ∗
ι(q) −1
.
Finally, swapping two adjacent active products (a, b) = (ι(q), ι(q + 1)) →(b, a) changes the local
subtracted penalty (factoring out Q
l<q κ∗
ι(l)
Q
l>q+1 P ∗
ι(l) > 0) by
Pb(Pa −1)+κa(Pb −1)
−
Pa(Pb −1)+κb(Pa −1)
 = (κa −1)(κb −1)
Pb −1
κb −1 −Pa −1
κa −1

(18)
(Lean 4 thm06). Thus SM(ι) is maximized over all r0! permutations of A when ρ(ι(1)) ≥ρ(ι(2)) ≥
· · · ≥ρ(ι(r0)). Reversing indices aq := ι(r0 + 1 −q) gives nondecreasing Smith ratios (8) and
SM(ι) = DSmith(A, j∗) ≤Dmax(m, τ), proving λ ≥1 and (13).
7

=== PAGE 8 ===
3.2
Signed heterogeneous three-stage hybrid lower bound
Proposition 3.2 (Unconditional signed heterogeneous lower bound). Fix any active subset
A ⊆{1, . . . , k} (r0 = |A|), any dominant-factor choice j∗∈Q
r∈A{1, . . . , sr} with Smith-ordered
exponent D := DSmith(A, j∗), and any nonzero real weights c ∈(R \ {0})k. Set the anchor point
x0 := P
r/∈A cr ∈Ω(m, τ; c). Then there exist a sign σ0 ∈{+1, −1} and constants δ ∈(0, 1),
C > 0 depending only on (m, τ, c, A, j∗) such that for every x ∈(0, δ) there exists y ∈Ω(m, τ; c)
satisfying


(x0 + σ0x) −y


 ≤C xD.
(19)
Consequently, dimM(Ω(m, τ; c)) ≥1 −1/Dmax(m, τ), completing the proof of Theorem 3.1.
Proof. We construct y in three explicit stages using overshoot/undershoot sign steering so every
non-trivial step matches the sign of its weight cr.
If r0 = 0, D = Kbase. If Kbase = 1, y = x0 ∈Ωtrivially gives |(x0 + x) −y| = x = x1.
Otherwise let r1 < · · · < rp be the products with Krl > 1, set σ0 := sgn(cr1), and initialize
w0 := σ0x. For l = 1, . . . , p, if wl−1 = 0 set trl = · · · = trp = 1; otherwise sgn(wl−1) = sgn(crl),
and Lemma 2.2(b) applied to |wl−1|/|crl| with prescribed output sign sgn(crl) · sgn(crl+1) (or +1
at l = p) produces trl ∈Q
j Fmrl,j,τrl,j such that wl := crl + wl−1 −crltrl has sign sgn(crl+1) (or
0) and |wl| ≤Cl|wl−1|Krl. Setting tr := 1 for products with Kr = 1 gives y = Pk
r=1 crtr with
|(x0 + σ0x) −y| = |wp| ≤CxKbase.
Now assume r0 ≥1. Index the active products in reverse Smith order j = 1, . . . , r0 by
ι(j) := ar0+1−j, with leading multipliers λj := κι(j),j∗
ι(j), leading exponents τ ∗
j := τι(j),j∗
ι(j),
dominant multiplicities µj := mι(j),j∗
ι(j), non-dominant product sets Qj := Q
l̸=j∗
ι(j) Fmι(j),l,τι(j),l
with exponents Qj := Pι(j)(j∗
ι(j)) ≥1, and prefix products Λ0 := 1, Λj := Qj
l=1 λl. Collect in order
all subsequent non-trivial steps across Stages 2 and 3 (each active j with µj ≥2, each frozen
r /∈A with Kr > 1, and each active j with Qj > 1), recording the weight sign sgn(c) ∈{+1, −1}
required at each step. Set σ0 := sgn(cι(1)) and z0 := σ0x.
Stage 1 (Signed active leading summands). For j = 1, . . . , r0, we have sgn(zj−1) = sgn(cι(j))
and |zj−1| ≍xΛj−1. Let σnext ∈{+1, −1} be the sign of the next step (cι(j+1) if j < r0, or the
first non-trivial Stage 2/3 step if j = r0, or +1 if none exists). Choose the unique integer nj ≥3
with n
−τ ∗
j
j
< |zj−1|/|cι(j)| ≤(nj −1)−τ ∗
j .
• If σnext = sgn(cι(j)) (undershoot), set aj := nj + 1; then |cι(j)|a
−τ ∗
j
j
< |zj−1|, so zj :=
zj−1 −cι(j)a
−τ ∗
j
j
has sign σnext.
• If σnext = −sgn(cι(j)) (overshoot), set aj := nj −2 ≥1; then |cι(j)|a
−τ ∗
j
j
> |zj−1|, so
zj := zj−1 −cι(j)a
−τ ∗
j
j
has sign σnext.
In both cases, the Mean Value Theorem on t 7→t−τ ∗
j gives cjxΛj ≤|zj| ≤CjxΛj and c′
jxΛj−1 ≤
a
−τ ∗
j
j
≤C′
jxΛj−1.
Stage 2 (Dominant-factor tails and frozen products). Starting from w0 := zr0, apply
Lemma 2.1 sequentially to each active j with µj ≥2 (obtaining vj ∈Fµj−1,τ ∗
j and setting bj :=
a
−τ ∗
j
j
+ vj ∈Fµj,τ ∗
j , bj ≥a
−τ ∗
j
j
≥c′
jxΛj−1, steering the residual sign to the next non-trivial step, or
stopping with zero perturbations if the residual hits 0), and then apply Lemma 2.2(b) sequentially
to each frozen product r /∈A with Kr > 1 (setting tr = 1 if Kr = 1 or the residual hits 0).
Writing KZ := Kbase/ Qr0
l=1 Ql ≥1, the Stage-2 residual ε0 := (x0+σ0x)−Pr0
j=1 cι(j)bj −P
r/∈A crtr
satisfies |ε0| ≤eC2xE0 where E0 := Λr0KZ, and either ε0 = 0 or sgn(ε0) matches the first Stage-3
product with Qj > 1.
8

=== PAGE 9 ===
Stage 3 (Heterogeneous multiplicative refinement). Define Ej := QjEj−1 −(Qj −1)Λj−1
for 1 ≤j ≤r0. Unfolding gives
Ej−1 = Λr0KZ
j−1
Y
l=1
Ql −
j−1
X
i=1
Λi−1
 j−1
Y
l=i+1
Ql

(Qi −1),
so Er0 = DSmith(A, j∗) = D. We verify unconditionally that Ej−1 ≥Λj > Λj−1 for every
1 ≤j ≤r0: for j = 1, E0 = Λr0KZ ≥Λ1 > Λ0 = 1; for 2 ≤j ≤r0, writing Ppref := Qj−1
l=1 Ql ≥1
and Ti := Qj−1
l=i Ql ≤Ppref (Tj := 1), summation by parts (Lean 4 thm08) gives
j−1
X
i=1
Λi−1(Ti −Ti+1) = Ppref +
j−1
X
i=2
(Λi−1 −Λi−2)Ti −Λj−2 ≤Λj−2(Ppref −1),
and since Λr0KZ ≥Λj = λjλj−1Λj−2,
Ej−1 ≥Λj−2
Ppref(λjλj−1 −1) + 1
 ≥Λj−2 λjλj−1 = Λj > Λj−1.
Thus for each j = 1, . . . , r0: if εj−1 = 0 or Qj = 1, set uj := 1 (εj = εj−1); otherwise ηj :=
|εj−1|/(|cι(j)|bj) ≤C′′
j xEj−1−Λj−1 < δ2 (for small δ, since Ej−1 −Λj−1 > 0), and Lemma 2.2(b)
yields uj ∈Qj steering the sign of εj := εj−1 −cι(j)bj(uj −1) to the next Qj′ > 1 step with
|εj| = |cι(j)|bj|1 + ηj −uj| ≤C(j)|cι(j)|b1−Qj
j
|εj−1|Qj ≤Kj xQjEj−1−(Qj−1)Λj−1 = Kj xEj.
Setting y := Pr0
j=1 cι(j)bjuj + P
r/∈A crtr ∈Ω(m, τ; c) yields |(x0 + σ0x) −y| = |εr0| ≤Kr0xD,
proving (19). For every η ∈(0, δ), setting r := Kr0ηD implies that the open interval between x0
and x0 + σ0η (of Lebesgue measure η) lies inside Ωr, giving L(Ωr) ≥η = (r/Kr0)1/D and hence
dimM(Ω) ≥1 −1/D by (4).
4
Universal Permanent Activity and New Heterogeneous Phase
Transitions
Theorem 3.1 reveals both universal stability principles across arbitrary heterogeneous exponents
and three phase-transition phenomena that cannot occur when τr,j ≡τ.
Theorem 4.1 (Permanent Activity, Non-Freezing Criterion, and Heterogeneous Transitions).
Let Ω(m, τ; c) be any heterogeneous weighted sum-of-products set.
(a) (Universal τ ≤1 Permanent-Activity Principle.) If product r ∈{1, . . . , k} possesses at least
one factor j with τr,j ≤1 (i.e., κr,j ≥2), then r ∈A∗in every global maximizer (A∗, j∗) of
(11), regardless of all other exponents τr′,j′ ∈(0, ∞) in the sum. In particular, whenever
minj τr,j ≤1 for all r = 1, . . . , k, all k products stay strictly active (A∗= {1, . . . , k}),
generalizing Conjecture 1.5 ([8], τr,j ≡1, dimM(Tk,m) = 1 −1/dk,m).
(b) (Universal Heterogeneous Non-Freezing Criterion ρ < Kr.) If product r possesses any factor
j ∈{1, . . . , sr} whose Smith ratio satisfies
ρ(r, j) = Pr(j) −1
κr,j −1
< Kr =
sr
Y
l=1
κmr,l−1
r,l
,
(20)
then r ∈A∗in every global maximizer (A∗, j∗) (Lean 4 thm10).
(c) (Three genuinely heterogeneous transitions.)
9

=== PAGE 10 ===
(i) Smith-ratio order-reversal cusp: For Ωcusp(τ) := F2,1F2,τ + F2,1/2F2,2 (τ > 1), both
products stay permanently active (A∗= {1, 2}) with dominant factors j∗
1 = j∗
2 = 1 and
Smith ratios ρ1(τ) = 1/τ vs. ρ2 = 1/4, yielding
Dmax(Ωcusp(τ)) = max

53 + 105
2τ , 107
2
+ 101
2τ

,
D1,2(τ) −D2,1(τ) = τ −4
2τ
,
with an exact non-differentiable order-reversal cusp at τ = 4 (Dmax = 529
8 ; Dmax(2) = 317
4 ,
Dmax(6) = 743
12 ; Lean 4 thm18).
(ii) Active dominant-factor switching: For Ωsw(τ) := F2,τF3,1 + F2,1 (τ > 0), both products
stay permanently active, while the dominant factor inside F2,τF3,1 switches from F2,τ
(D = 16κ2
τ −3) to F3,1 (D = 31κτ + 1) at the unique critical exponent τ ∗
sw = 1+
√
1217
38
∈
(0.944355, 0.944356) (Lean 4 thm18).
(iii) Multiplicity-reversed freezing: In (F2,3/2)5 + (F2,40)4, product 1 has G1 = 4 yet satisfies
ρ1 = 272
27 < 3125
243 = K1 and stays strictly active, whereas product 2 has smaller G2 = 3 < 4
and freezes (A∗= {1}, Module M1).
Proof. Part (a). Suppose (A∗, j∗) maximizes (11) and r /∈A∗has a factor j with κr := κr,j ≥2
and penalty Pr := Pr(j) ≥1. Appending (r, j) at the end of the Smith-ordered list of A∗(which
gives a lower bound on DSmith(A∗∪{r}, j∗∪{j})) yields increment (κr −1)D(A∗) −PA∗(Pr −1),
where PA∗:= Q
u∈A∗Pu. If A∗= ∅, D(∅) = Kbase ≥Pr > Pr −1, so (κr −1)D(∅) > Pr −1. If
r0 = |A∗| ≥1, the summation-by-parts bound of Stage 3 (Lean 4 thm08–thm09) together with
Kbase ≥PA∗Pr yields
D(A∗) ≥KbaseΛr0 −Λr0−1(PA∗−1) ≥PA∗Λr0−1(λr0Pr −1) + Λr0−1 > PA∗(Pr −1)
because Λr0−1 ≥1 and λr0 > 1. Since κr −1 ≥1, we obtain (κr −1)D(A∗) > PA∗(Pr −1),
contradicting optimality of A∗. At τr,j ≡1 for Tk,m, A∗= {1, . . . , k} gives Dmax(Tk,m, 1) = dk,m
by (10), resolving Conjecture 1.5.
Part (b). For any maximizer (A∗, j∗) with r /∈A∗, optimality over ∅gives D(A∗) ≥Kbase ≥PA∗Kr
(since r /∈A∗is disjoint from A∗). If ρ(r, j) = (Pr(j) −1)/(κr,j −1) < Kr, then (κr,j −1)D(A∗) ≥
PA∗(κr,j −1)Kr > PA∗(Pr(j) −1) (Lean 4 thm10), strictly increasing D upon appending (r, j).
Part (c).
In (i), both products contain a factor with τ ≤1, so A∗= {1, 2} by Part (a),
and Kbase = 9(1 + 1/τ). Evaluating (10) for (j∗
1, j∗
2) = (1, 1) gives D2,1(τ) = 53 + 105
2τ and
D1,2(τ) =
107
2 + 101
2τ , whence D1,2 −D2,1 =
τ−4
2τ .
Every alternative dominant-factor choice
is strictly suboptimal for all τ > 1: for (j∗
1, j∗
2) = (2, 1) (ρ2 =
1
4 < τ = ρ1), (10) gives
D(2,1)(τ) = 25 + 107
2τ + 27
τ 2 , so D2,1(τ) −D(2,1)(τ) = (τ−1)(28τ+27)
τ 2
> 0; and whenever j∗
2 = 2
(κ∗
2 = 3
2), D ≤κ∗
1κ∗
2Kbase ≤3 · 9(1 + 1/τ) = 27 + 27
τ < 53 + 105
2τ = D2,1(τ). In (ii), both products
have a factor with τ = 1, so A∗= {1, 2} and ρ2 = 0 ≤ρ1; evaluating (10) at j∗
1 = 1 vs. j∗
1 = 2
yields 16κ2
τ −3 vs. 31κτ + 1, whose difference 16κ2
τ −31κτ −4 = (−19τ 2 + τ + 16)/τ 2 changes sign
uniquely at τ ∗
sw = 1+
√
1217
38
∈(0.944355, 0.944356). Part (iii) follows from Part (b) on (F2,3/2)5
(ρ1 = 272
27 < 3125
243 = K1) and direct evaluation of (10) (Module M1).
5
Complete Fractal Dimension Spectrum and Exact Assouad
Spectrum
Recall the Fraser–Yu Assouad spectrum [7] of a nonempty bounded set E ⊂R at scale parameter
θ ∈(0, 1):
dimθ
A(E) := inf

α ≥0 : ∃C > 0, ∀x ∈E, ∀R ∈(0, 1), NR1/θ
B(x, R) ∩E
 ≤C
 R
R1/θ
α
,
which interpolates between dimM(E) = limθ→0+ dimθ
A(E) and the Assouad dimension dimA(E) ≥
supθ∈(0,1) dimθ
A(E), obeying the universal Fraser–Yu upper bound dimθ
A(E) ≤min
 dimM(E)
1−θ
, 1
	 [7,
Proposition 3.1].
10

=== PAGE 11 ===
Theorem 5.1 (Complete Fractal Dimension Spectrum and Heterogeneous CB Rank). For every
heterogeneous weighted sum-of-products set Ω= Ω(m, τ; c) with D := Dmax(m, τ) > 1 and
Mtot := k + Mbase:
(a) (Zero-dimensional vs. full-dimensional extremes.) dimH(Ω) = dimP(Ω) = dimL(Ω) = 0,
dimM(Ω) = 1 −1
D, and dimA(Ω) = 1.
(b) (Exact Assouad spectrum for all θ ∈(0, 1).)
dimθ
A(Ω) = min
1 −1/D
1 −θ
, 1

∀θ ∈(0, 1)
,
(21)
exhibiting a unique sharp phase transition at θ∗=
1
Dmax(m,τ) ∈(0, 1) (Lean 4 thm19).
(c) (Heterogeneous weighted Cantor–Bendixson rank.) DMtot(Ω) = {0} and DMtot+1(Ω) = ∅, so
CB(Ω) = Mtot = k + Pk
r=1
Psr
j=1(mr,j −1) independently of τ ∈(0, ∞)N and c ∈(R \ {0})k.
Proof. Parts (a) and (b).
Because Ωis countable and compact with isolated points (e.g.,
maxx∈Ωx or any point outside D(Ω) since DMtot+1(Ω) = ∅), countable stability yields dimH(Ω) =
dimP(Ω) = 0, and isolated points give dimL(Ω) = 0. For the Assouad spectrum, the upper bound
dimθ
A(Ω) ≤min
 1−1/D
1−θ , 1
	 follows directly from Theorem 3.1 and [7, Proposition 3.1].
For the matching lower bound, let (A∗, j∗) attain D = Dmax(m, τ), and let x0 = P
r/∈A∗cr ∈Ω,
σ0 ∈{+1, −1}, δ ∈(0, 1), and C > 0 be given by Proposition 3.2. Fix any θ ∈(0, 1) and any
small R ∈(0, δ/2), and put r := R1/θ.
• If θ ≥1/D, then 1/θ ≤D; choosing R0 ∈(0, δ/2) so that 2CRD
0 ≤R1/θ
0
(if θ > 1/D) or
setting ˜R := min(R, (r/(2C))1/D) when θ = 1/D gives a sub-interval I ⊂B(x0, R) of length
η = min(R, (2C)−1/DR) ≍R such that every point of I lies within distance CηD ≤r/2 of
Ω∩B(x0, R). Any cover of B(x0, R) ∩Ωby N intervals of length r covers I by N intervals of
length 2r, forcing Nr(B(x0, R) ∩Ω) ≥η
2r ≍(R/r)1, hence dimθ
A(Ω) ≥1 and dimA(Ω) = 1.
• If 0 < θ < 1/D, then 1/(θD) > 1, so for sufficiently small R we have η := (r/(2C))1/D =
(2C)−1/DR1/(θD) < R/2. Every point of the interval I between x0 and x0 + σ0η lies inside
B(x0, R) and within distance CηD = r/2 of B(x0, R) ∩Ω. Therefore
NR1/θ
B(x0, R) ∩Ω
 ≥
η
2r = c r
1
D −1 = c R−1−1/D
θ
= c
 R
R1/θ
 1−1/D
1−θ ,
proving dimθ
A(Ω) ≥1−1/D
1−θ .
By Lean 4 thm19, 1−1/D
1−θ
< 1 ⇐⇒θ < 1/D, confirming the unique phase transition at θ∗= 1/D.
Part (c). By Lemma 2.3 and D(F (τ)) = {0}, induction yields Du(Fm,τ) = Fm−u,τ (0 ≤u ≤m),
Dm(Fm,τ) = {0}, and Dm+1(Fm,τ) = ∅for every τ > 0.
For each scaled product Pr :=
cr
Qsr
j=1 Fmr,j,τr,j (cr̸ = 0), the continuous map µr(x1, . . . , xsr) = cr
Q
j xj on the compact product
Xr = Q
j Fmr,j,τr,j satisfies DLr+1(Xr) = SP
nj=Lr+1
Q
j Dnj(Fmr,j,τr,j), where P nj > P(mr,j−1)
forces some nj ≥mr,j and hence xj = 0, giving DLr+1(Pr) ⊆µr(DLr+1(Xr)) = {0}. Conversely,
sequentially sending the Lr tail integers aj,u →∞inside cr(n−τr,1
1
+ Pmr,1
u=2 a−τr,1
1,u
) Qsr
j=2(1 +
Pmr,j
u=2 a−τr,j
j,u
) and then n1 →∞yields 0 ∈DLr+1(Pr), so DLr+1(Pr) = {0} and DLr+2(Pr) = ∅.
Finally, applying addition Σ : P1 × · · · × Pk →Ωwith Mtot = Pk
r=1(Lr + 1) (Lean 4 thm15) yields
DMtot(Ω) ⊆{0}, while translation homeomorphism y 7→x + y gives 0 ∈Da(A), 0 ∈Db(B) =⇒
0 ∈Da+b(A + B), so induction gives DMtot(Ω) = {0}.
6
Uniform Freezing Cascades, Golden-Ratio Law, and Taylor
Gap Bounds
When all factors share a common decay exponent τr,j ≡τ > 0 (κ = 1 + 1/τ), Theorem 3.1
specializes to the k + 1 prefix exponents D(0)(m, τ) = κMbase and D(r0)(m, τ) = κD(r0−1)(m, τ) −
11

=== PAGE 12 ===
κSr0−1(κGr0 −1) with sorted penalty counts 0 ≤G1 ≤· · · ≤Gk (Gr = Lr−(Mr−1), Sr = Pr
q=1 Gq;
Lean 4 thm11 proves the exact uniform summation-by-parts identity by list induction). We
summarize the complete uniform cascade, mixed-exponent boundary, and Taylor gap laws (all
certified in Modules M3, M4, M6 and Lean 4 thm11–thm20).
Theorem 6.1 (Uniform Unimodality and Multi-Phase Freezing Cascade). Fix m with 0 ≤G1 ≤
· · · ≤Gk, and set ∆r0(κ) := (D(r0) −D(r0−1))/(κ −1).
(a) (Unconditional discrete unimodality.) For all κ > 1 and 1 ≤r0 ≤k −1,
∆r0+1(κ) −∆r0(κ) = (κ −1)∆r0(κ) −κSr0−1 κGr0+Gr0+1 −2κGr0 + 1
κ −1
,
where K1K2 −2K1 + 1 = (K1 −1)2 + K1(K2 −K1) ≥0 (strictly > 0 if Gr0+1 ≥1, Lean 4
thm12). Thus r0 7→D(r0)(m, τ) is unimodal for every τ > 0.
(b) (Gr ≤1 vs. Gr ≥2 dichotomy and strict cascade ordering.) Every product with Gr ≤1
satisfies ∆r(κ) > 0 for all τ > 0 and never freezes (Lean 4 thm13). Conversely, let a2 :=
min{r : Gr ≥2}; each r0 ∈{a2, . . . , k} freezes at a unique τ ∗
r0 ∈(0, ∞) strictly ordered as
0 < τ ∗
k < τ ∗
k−1 < · · · < τ ∗
a2 < ∞. In particular, T2,2,τ never freezes, Tk,2,τ (k ≥3) has k −2
transitions, and Tk,m,τ (m ≥3, k ≥2) has all k −1 transitions (Table 1, Figure 1(b)).
Proof. Part (a) follows by substituting D(r0) = D(r0−1) + (κ −1)∆r0(κ) into ∆r0+1 and applying
Lean 4 thm12. For Part (b), dividing ∆r0 by (κ −1)κSr0−1 (with a := min{q : Gq ≥1} and
E := r0 +Mbase −Sr0 ≥r0) gives e∆r0(κ) = κE−1
κ−1 −
1
κ−1
PGr0−1
j=1
κ−j −Pr0−1
q=a
PGq−1
j=0
κ−e(q,j) where
e(q, j) ≥Gr0. For Gr0 = 1, e∆r0(κ) ≥r0 −(r0 −a)κ−1 ≥1 > 0 (Lean 4 thm13). For Gr0 ≥2, e∆r0
is strictly increasing on (1, ∞) from −∞to [1, ∞], giving a unique root κ∗
r0; evaluating Part (a)
at κ∗
r0 gives ∆r0+1(κ∗
r0) < 0, forcing τ ∗
r0+1 < τ ∗
r0.
Table 1: Pure-Q certified freezing thresholds τ ∗
r for Tk,m,τ (Module M3, 10−6 precision).
Family
(G1, . . . , Gk)
Mbase
Transitions
Certified thresholds τ ∗
r
T2,2,τ
(0, 1)
3
0
never freezes (r∗
0 ≡2)
T2,3,τ
(0, 2)
6
1 (2 →1)
τ ∗
2 ∈(8.867159, 8.867160)
T3,2,τ
(0, 1, 2)
6
1 (3 →2)
τ ∗
3 ∈(8.239695, 8.239696)
T3,3,τ
(0, 2, 4)
12
2 (3 →2 →1)
τ ∗
3 ∈(6.776205, 6.776206),
τ ∗
2 ∈(17.528307, 17.528308)
T4,2,τ
(0, 1, 2, 3)
10
2 (4 →3 →2)
τ ∗
4 ∈(7.014824, 7.014825),
τ ∗
3 ∈(13.979289, 13.979290)
T4,3,τ
(0, 2, 4, 6)
20
3 (4 →3 →2 →1)
τ ∗
4 ∈(7.224078, 7.224079),
τ ∗
3 ∈(12.524470, 12.524471),
τ ∗
2 ∈(29.071968, 29.071969)
Theorem 6.2 (Mixed-Exponent Boundaries, Golden-Ratio Law, Coincidences, and Taylor Gaps).
(a) (Two-factor mixed-exponent dichotomy.) For Fp,τFq,σ, D0 < max(D1, D2) for all τ, σ > 0 iff
(p−1)(q−1) ≤1. At (p, q) = (2, 2) (κτ ≥κσ), D1−D0 ≥min{1, (κτ −1)2(κτ +1)} > 0 (Lean 4
thm16); for (p −1)(q −1) ≥2, D0 dominates on every closed sub-cone of
σ
q−1 < τ < (p −1)σ
for large τ, σ (witness (p, q) = (2, 3), (τ, σ) = (7, 10): D0 = 242
175 > D2 = 1206
875 > D1 = 1343
980 ,
Lean 4 thm18).
(b) (Golden-ratio law and algebraic coincidences.) For (Fm,τ)s (m, s ≥2, (s −1)(m −1) ≥2),
the near-1 threshold τ ∗
s (m) ↓τ∞(m) (solving τ = (1 + 1/τ)m−1) obeys τ ∗
s (m) −τ∞(m) ∼
τ∞(m)(τ∞(m)+1)
τ∞(m)+m
κ−(s−1)(m−1)
τ∞(m)
; at m = 2, τ∞(2) = φ = 1+
√
5
2
with τ ∗
s (2) −φ ∼
1
√
5φ3−s. The
unique adjacent coincidences τ ∗
s (m) = τ∞(m + 1) are τ ∗
4 (2) = τ∞(3) ≈2.147899 and τ ∗
3 (3) =
τ∞(4) ≈2.629658 (from (s−1)(m−1) = m+1, Lean 4 thm17), alongside the plastic-constant
coincidence τ ∗
3 (2) = τ∞(5) = (ρ−1)−1 ≈3.079596 (from κ5 −κ4 −1 = (κ3 −κ−1)(κ2 −κ+1),
Lean 4 thm17).
12

=== PAGE 13 ===
(c) (Taylor recurrence, relative gaps, and 23/8 witness.) For all k, m ≥2, dk,m = 2dk−1,m +
(2km −2k −1)2pk +2pk−1 (pk = k(k−1)
2
(m−1), Lean 4 thm14), with 2−km(1−2−(k−1)(m−1)) ≤
1−dk,m/2Mtot(k,m) < 2−km+1. Moreover, 23/8 = 1+(1+ 1
2)(1+ 1
4) ∈(F +F2F2)\(F4 ∪F2F3)
(Lean 4 thm20 and exhaustive exclusion in Module M6).
Proof. Part (a): at p = q = 2, ρ(1, 1) = (κσ −1)/(κτ −1) ≤1 < κτκσ = K1 gives non-freezing
immediately from Theorem 4.1(b), and Lean 4 thm16 sharpens the margin; for (p −1)(q −1) ≥2,
small-u, v expansion (u = 1/τ, v = 1/σ) gives D0 −D1 = (q −1)v −u + O((u + v)2) and
D0 −D2 = (p −1)u −v + O((u + v)2). Part (b): dividing D0 = D1 by κ(s−1)(m−1) yields
hm(τ) := 1 −κm−1
τ
/τ = κ−(s−1)(m−1)
τ
, with h′
m(τ∞) =
τ∞+m
τ∞(τ∞+1), giving the geometric rate via
MVT and the coincidence classification via Lean 4 thm17. Part (c): the recurrence follows
directly from Lean 4 thm14, and the relative-gap bounds follow from retaining T1 and dominating
P Ti < U1
Pk−2
j=0 2−j < 2U1 (verified on 25 pairs in Module M6 alongside exhaustive 23/8
exclusion).
Figure 1: (a) Heterogeneous Smith-ratio order-reversal cusp in Ωcusp(τ) = F2,1F2,τ + F2,1/2F2,2
at τ = 4 (Dmax = 529
8 , slope jump +1
8) while both products stay permanently active (r∗
0 ≡2).
(b) Multi-phase freezing cascade of T3,3,τ (r∗
0 : 3 →2 →1 at τ ∗
3 ≈6.78, τ ∗
2 ≈17.53). (c) Exact
Fraser–Yu Assouad spectrum dimθ
A(Ω) = min{1−1/Dmax
1−θ
, 1} across four families, showing the
sharp transition at θ∗= 1/Dmax.
7
Formal Lean 4.36.0 and Pure-Z/Q Verification
7.1
Modular standalone Lean 4.36.0 formalization (20/20 theorems)
The Lean 4.36.0 package (lean/SumProduct/{HeterogeneousLP, SmithOrdering, FreezingCascade,
DimensionCertificates}.lean, zero Mathlib imports, compiled with -DwarningAsError=true)
proves 20 substantive theorems audited via lean/AuditAxioms.lean (saved in data/
lean_axioms_audit.txt): 0 sorryAx, 0 Lean.ofReduceBool, 0 warnings (2 strictly zero-axiom
kernel certificates, 1 [propext], 12 [propext, Quot.sound], 5 [propext, Classical.choice,
Quot.sound]). Table 2 records every theorem and honestly delimits scope: Lean formalizes the
exact cleared-denominator LP swaps, arbitrary-list inductive penalty telescoping, Smith’s rule,
arbitrary-list recurrence unfolding, inductive heterogeneous and uniform summation-by-parts,
permanent-activity and non-freezing criteria, Taylor recurrence, Assouad transition, and exact
root/witness certificates, while real covering-number limits and MVT approximations are proved
analytically in Sections 2–5.
7.2
AST-audited pure-Z/Q Python verifier and adversarial tests
The standalone script scripts/verify_hetero_sum_product_v2.py executes strictly in ex-
act int and fractions.Fraction arithmetic, passing self-AST hygiene with AST_AUDIT
= (0 floats, 0 banned imports, 0 banned calls, 0 true-division / operators)
13

=== PAGE 14 ===
Table 2: Complete Lean 4.36.0 theorem and axiom audit (20/20 public theorems, 0 sorryAx, 0
Lean.ofReduceBool, 0 warnings).
# Module
Theorem Identifier
Formalized Mathematical Core
Axioms
1 HeterogeneousLP
thm01_hetero_swap_Z_past_L
Direct (Z, L) swap + suffix invariance
[propext]
2 HeterogeneousLP
thm02_hetero_swap_P_past_L
Direct (P, L) gap + strict suffix mono
[propext, Quot.sound]
3 HeterogeneousLP
thm03_hetero_swap_P_past_Z
Direct (P, Z) gap + strict suffix mono
[propext, Quot.sound]
4 HeterogeneousLP
thm04_hetero_penalty_swap_mu_independent
Multiplier-independent penalty swap
[propext, Quot.sound]
5 HeterogeneousLP
thm05_hetero_penalty_block_telescoping
Inductive list telescoping (Pr −1)B
[propext, Quot.sound]
6 SmithOrdering
thm06_smith_rule_adjacent_swap
Exact Smith-ratio swap identity
[propext, Quot.sound]
7 SmithOrdering
thm07_hetero_recurrence_unfolding
Inductive list recurrence unfolding
[propext, Quot.sound]
8 SmithOrdering
thm08_hetero_sbp_penalty_bound
Inductive list heterogeneous SBP bound
[propext, Choice, Quot.sound]
9 SmithOrdering
thm09_universal_tau_le_1_permanent_activity
Universal τ ≤1 permanent activity
[propext, Choice, Quot.sound]
10 SmithOrdering
thm10_hetero_nonfreezing_rho_lt_K_criterion
Universal ρ(r, j) < Kr non-freezing
[propext, Quot.sound]
11 FreezingCascade
thm11_uniform_sbp_exact_identity
Inductive list uniform SBP identity
[propext, Quot.sound]
12 FreezingCascade
thm12_discrete_unimodality_step
Unimodality quadratic identity + strictness
[propext, Quot.sound]
13 FreezingCascade
thm13_g_le_one_never_freezes_universal
Universal Gr ≤1 never freezes
[propext, Choice, Quot.sound]
14 FreezingCascade
thm14_taylor_dkm_recurrence_and_gap_lower
Universal Remark 3.8 Taylor recurrence
[propext, Quot.sound]
15 FreezingCascade
thm15_cb_rank_sum_product_combinatorics
Inductive list CB-rank additivity
[propext, Quot.sound]
16 DimensionCertificates thm16_two_factor_p2_q2_universal_margin
Universal (2, 2) strict redundancy margin
[propext, Quot.sound]
17 DimensionCertificates thm17_plastic_and_adjacent_coincidences
Plastic factorization + (s −1)(m −1) = m + 1 [propext, Choice, Quot.sound]
18 DimensionCertificates thm18_hetero_smith_crossing_and_factor_switch_cert Smith cusp, factor switch & (7, 10) cert
none (0 axioms)
19 DimensionCertificates thm19_assouad_spectrum_transition_identity
Universal Assouad θ∗= 1/D transition
[propext, Choice, Quot.sound]
20 DimensionCertificates thm20_taylor_exact_values_and_base_witness_cert
Exact dk,m, φ/ρ roots & 23/8
none (0 axioms)
across 7,355 AST nodes and certifying 1,717 exact assertions across seven modules
(data/verification_report.json), with canonical digest
CANONICAL_SHA256 = 8e238707c11ede3ff92ee3ffd8569615f95223b17364f9168861462514fc9ac3.
Specifically: M1 exhaustively enumerates all valid heterogeneous LP orderings and joint extreme
points across Ωcusp(τ) (τ = 2, 4, 6: 80 orderings each, matching 317
4 , 529
8 , 743
12 ), Ωsw(τ) (45 orderings
each, matching 141, 5533
81 , 63, 127
3 ), mixed 2 × 2 families (80 orderings, 4228
135 ), (F2,3/2)5 + (F2,40)4,
and T2,2,τ, T2,3,τ; M2 audits 120 heterogeneous multi-product families (480 Smith permutation
checks and 300 Stage-3 checks Ej−1 ≥Λj > Λj−1); M3 certifies τ ∗
sw ∈(0.944355, 0.944356), 72
unimodality checks, and all 9 thresholds in Table 1; M4 certifies 36 (2, 2) margins, τ∞(2..5), τ ∗
s (2),
and all three coincidences; M5 verifies 29 Assouad spectrum transition points; M6 checks 25 Taylor
pairs (d4,3 = 16,773,052) and exhaustively excludes 23/8 from F4 ∪F2F3; and M7 constructs a
concrete signed 3-stage witness in F2,1F2,2−F2,1 (Dmax = 47
2 ) at x =
1
100 ( 1
99 +
1
98000100 −
1
9899 =
1
100,
error 0 < 10−40). Six adversarial pytest suites (tests/test_hetero_sum_product_v2.py) pass
cleanly (6 passed).
7.3
Open directions
Two natural questions remain open beyond our heterogeneous theorem: (i) determining whether
Dmax(m, τ) in (11) can always be computed in polynomial time in k when all τr,j vary freely
(for uniform τ, unimodality reduces evaluation to O(k log k), whereas for arbitrary heterogeneous
τr,j the subset-selection problem couples Smith-ratio ordering with dominant-factor choice); and
(ii) determining the exact Minkowski dimension of dependent-variable polynomials P(x1, . . . , xs)
where the same element xi ∈Fmi,τi appears across multiple monomials simultaneously (e.g.,
{x + x2 : x ∈Fm,τ} vs. independent Fm,τ + F 2
m,τ).
References
[1] Hai-Peng Chen, Lai Jiang, and Yu-Feng Wu. Representations of rational numbers and
Minkowski dimension. Acta Math. Hungar., 2025. To appear, arXiv:2510.17112.
[2] Karma Dajani and Cor Kraaikamp. Ergodic Theory of Numbers. Mathematical Association
of America, Washington, DC, 2002.
[3] György Elekes. On the number of sums and products. Acta Arith., 81(4):365–367, 1997.
[4] Paul Erdős and Endre Szemerédi. On sums and products of integers. Studies in Pure
Mathematics, pages 213–218, 1983.
14

=== PAGE 15 ===
[5] Kenneth Falconer. Fractal Geometry: Mathematical Foundations and Applications. John
Wiley & Sons, Chichester, 1990.
[6] Jonathan M. Fraser, Douglas C. Howroyd, and Han Yu. Dimension growth for iterated
sumsets. Math. Z., 293(3–4):1015–1042, 2019.
[7] Jonathan M. Fraser and Han Yu. New dimension spectra: finer information on scaling and
homogeneity. Adv. Math., 329:273–328, 2018.
[8] Yifei Gu and Lai Jiang. Minkowski dimension of iterated sum-product sets. arXiv:2611.41355
[math.CA], 2026.
[9] Ladislav Mišík and Tibor Žáčik. A formula for calculation of metric dimension of converging
sequences. Comment. Math. Univ. Carolin., 40(2):393–401, 1999.
[10] Jörg Schmeling and Pablo Shmerkin. On the dimension of iterated sumsets. Recent Develop-
ments in Fractals and Related Fields, pages 55–72, 2010.
[11] József Solymosi. Bounding multiplicative energy by the sumset. Adv. Math., 222(2):402–408,
2009.
[12] Tibor Žáčik and Ladislav Mišík. A simplified formula for calculation of metric dimension of
converging sequences. Math. Slovaca, 55(3):363–372, 2005.
15
