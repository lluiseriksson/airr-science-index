# Complete Resolution of Conjecture 1.5, Universal Power-Exponent Sum-of-Products Dimension Formula, Multi-Phase Freezing Cascades, and Sharp Phase Boundaries for Iterated Sum-Product Sets

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/](https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-6Z8EC4T2GQ843RYE` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Minkowski dimension, iterated sum-product sets, Taylor sets, dyadic shell linear programming, freezing phase transitions, golden ratio, Cantor--Bendixson rank, formal verification
- **AIRR-RATING-1.4 Screening:** 3.40/10 (3★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266z8ec4t2gq843rye.v1](https://n2t.net/ark:/77985/a1arr20266z8ec4t2gq843rye.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Conjecture 1.5, Universal Power-Exponent Sum-of-Products Dimension Formula, Multi-Phase Freezing Cascades, and Sharp Phase Boundaries for Iterated Sum-Product Sets. AIRR.SCIENCE, ARR-2026-6Z8EC4T2GQ843RYE (v1). https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/

```bibtex
@article{arr_2026_6z8ec4t2gq843rye,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Conjecture 1.5, Universal Power-Exponent Sum-of-Products Dimension Formula, Multi-Phase Freezing Cascades, and Sharp Phase Boundaries for Iterated Sum-Product Sets}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6Z8EC4T2GQ843RYE (v1)},
  url     = {https://airr.science/papers/ARR-2026-6Z8EC4T2GQ843RYE/},
}
```

## Abstract

Let F^(τ):= {n^(-τ): n ∈ Z⁺} ∪ {0} for τ > 0, let F_(m,τ) denote its m-fold arithmetic sumset, and let κ = κ_τ:= 1 + 1/τ > 1. Recently, Gu and Jiang (arXiv:2611.41355) determined the Minkowski dimension of finite products PP_(m,τ) = ∏_(i=1)^s F_(m_i,τ_i) and of the quadratic Taylor set T_(2,m) = F_m + F_m F_m at τ = 1, leaving the exact dimension of higher-degree Taylor sets T_(k,m) = ∑_(r=1)^k (F_m)^r for k ≥ 3 as Open Conjecture~1.5. We resolve Conjecture~1.5 completely and establish a universal closed-form Minkowski dimension formula for arbitrary finite sums of finite products \[ \Omega(\mathbf{m},\tau):= \sum_{r=1}^k \prod_{j=1}^{s_r} F_{m_{r,j},\tau} \] at every real decay exponent τ > 0. Setting M_r:= max_j m_(r,j), G_r:= ∑_(j=1)^(s_r)(m_(r,j)-1) - (M_r - 1) sorted as G₁ ≤ ⋯ ≤ G_k, and M_base:= ∑_(r=1)^k ∑_(j=1)^(s_r)(m_(r,j)-1), we prove that dimM(Ω(m,τ)) = 1 - 1/D_max(m,τ) with D_max(m,τ) = max_(0 ≤ r₀ ≤ k) D^(r₀)(m,τ), where the k+1 prefix-freezing exponents satisfy the one-line recurrence \[ D^{(0)}(\mathbf{m},\tau) = \kappa^{M_{\mathrm{base}}}, \qquad D^{(r_0)}(\mathbf{m},\tau) = \kappa\,D^{(r_0-1)}(\mathbf{m},\tau) - \kappa^{\sum_{q=1}^{r_0-1} G_q}\bigl(\kappa^{G_{r_0}} - 1\bigr). \] The upper bound is proved via a general-τ dyadic shell min-cut linear program whose global maximum over all item orderings and simplex allocations is attained at canonical active/frozen extreme points; the matching lower bound is obtained via an unconditional three-stage hybrid near-0/near-1 approximation valid for every r₀ ∈ {0,…,k}. At τ = 1 (κ = 2), all k products stay active (r₀* = k), proving Conjecture~1.5 for every k, m ∈ Z⁺ with quantitative covering bound Cov_(n^(-D_max))(Ω(m,τ)) ≤ C n^(D_max-1)(log n)^N (where N:= ∑_(r,j) m_(r,j)). For τ > 1, we discover an exact multi-phase freezing cascade: the map r₀ ↦ D^(r₀)(m,τ) is unconditionally unimodal, products with G_r ≤ 1 never freeze, and every product with G_r ≥ 2 freezes at a unique strictly ordered threshold τ_k* < τ_(k-1)* < ⋯ < τ_a₂*. In particular, T_(k,m,τ) undergoes exactly k-2 transitions when m = 2 (k ≥ 3) and all k-1 transitions when m ≥ 3 (k ≥ 2). We further establish sharp phase-boundary laws for mixed-exponent products F_(p,τ)F_(q,σ) (exact (p-1)(q-1) ≤ 1 vs.\ ≥ 2 dichotomy and asymmetric sub-cone activation at p=2, q ≥ 3) and uniform powers (F_(m,τ))^s (golden-ratio asymptotics τ_s*(2) - φ ~ 1/√5φ^(3-s), the unique adjacent coincidences τ₄*(2) = τ_∞(3) and τ₃*(3) = τ_∞(4), and the non-adjacent plastic-constant coincidence τ₃*(2) = τ_∞(5)), together with exact Cantor--Bendixson rank CB(Ω(m,τ)) = k + M_base and sharp two-sided relative gap bounds for d_(k,m). Key algebraic cores and concrete arithmetic certificates are verified by a zero-dependency Lean~4.36.0 formalization (11 theorems, 0 sorry, 0 Classical.choice), complemented by an exhaustive integer/rational-only Python certificate suite.

## Full Text

AIRR.SCIENCE | ARR-2026-6Z8EC4T2GQ843RYE | v1
Complete Resolution of Conjecture 1.5, Universal
Power-Exponent Sum-of-Products Dimension
Formula, Multi-Phase Freezing Cascades, and Sharp
Phase Boundaries for Iterated Sum-Product Sets
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
Abstract
Let F (τ) := {n−τ : n ∈Z+}∪{0} for τ > 0, let Fm,τ denote its m-fold arithmetic sumset,
and let κ = κτ := 1 + 1/τ > 1. Recently, Gu and Jiang (arXiv:2611.41355) determined
the Minkowski dimension of ﬁnite products Pm,τ = Qs
i=1 Fmi,τi and of the quadratic Taylor
set T2,m = Fm + FmFm at τ = 1, leaving the exact dimension of higher-degree Taylor sets
Tk,m = Pk
r=1(Fm)r for k ≥3 as Open Conjecture 1.5.
We resolve Conjecture 1.5 completely and establish a universal closed-form Minkowski
dimension formula for arbitrary ﬁnite sums of ﬁnite products
Ω(m, τ) :=
k
X
r=1
sr
Y
j=1
Fmr,j,τ
at every real decay exponent τ > 0. Setting Mr := maxj mr,j, Gr := Psr
j=1(mr,j −1) −
(Mr −1) sorted as G1 ≤· · · ≤Gk, and Mbase := Pk
r=1
Psr
j=1(mr,j −1), we prove that
dimM(Ω(m, τ)) = 1 −1/Dmax(m, τ) with Dmax(m, τ) = max0≤r0≤k D(r0)(m, τ), where the
k + 1 preﬁx-freezing exponents satisfy the one-line recurrence
D(0)(m, τ) = κMbase,
D(r0)(m, τ) = κ D(r0−1)(m, τ) −κ
Pr0−1
q=1
GqκGr0 −1

.
The upper bound is proved via a general-τ dyadic shell min-cut linear program whose
global maximum over all item orderings and simplex allocations is attained at canonical ac-
tive/frozen extreme points; the matching lower bound is obtained via an unconditional three-
stage hybrid near-0/near-1 approximation valid for every r0 ∈{0, . . . , k}. At τ = 1 (κ = 2),
all k products stay active (r∗
0 = k), proving Conjecture 1.5 for every k, m ∈Z+ with quanti-
tative covering bound Nn−Dmax (Ω(m, τ)) ≤C nDmax−1(log n)N (where N := P
r,j mr,j).
For τ > 1, we discover an exact multi-phase freezing cascade: the map r0 7→D(r0)(m, τ)
is unconditionally unimodal, products with Gr ≤1 never freeze, and every product with
Gr ≥2 freezes at a unique strictly ordered threshold τ ∗
k < τ ∗
k−1 < · · · < τ ∗
a2. In particular,
Tk,m,τ undergoes exactly k −2 transitions when m = 2 (k ≥3) and all k −1 transitions when
m ≥3 (k ≥2). We further establish sharp phase-boundary laws for mixed-exponent products
Fp,τFq,σ (exact (p −1)(q −1) ≤1 vs. ≥2 dichotomy and asymmetric sub-cone activation at
p = 2, q ≥3) and uniform powers (Fm,τ)s (golden-ratio asymptotics τ ∗
s (2) −φ ∼
1
√
5φ3−s,
the unique adjacent coincidences τ ∗
4 (2) = τ∞(3) and τ ∗
3 (3) = τ∞(4), and the non-adjacent
plastic-constant coincidence τ ∗
3 (2) = τ∞(5)), together with exact Cantor–Bendixson rank
CB(Ω(m, τ)) = k + Mbase and sharp two-sided relative gap bounds for dk,m. Key algebraic
cores and concrete arithmetic certiﬁcates are veriﬁed by a zero-dependency Lean 4.36.0
formalization (11 theorems, 0 sorry, 0 Classical.choice), complemented by an exhaustive
integer/rational-only Python certiﬁcate suite.
1


Keywords: Minkowski dimension, iterated sum-product sets, Taylor sets, dyadic shell linear
programming, freezing phase transitions, golden ratio, Cantor–Bendixson rank, formal veriﬁca-
tion.
MSC 2020: Primary 28A80; Secondary 11B13, 11D68, 90C05.
1
Introduction
For bounded subsets A, B ⊂R, the arithmetic sumset A + B = {a + b : a ∈A, b ∈B} and
product set AB = {ab : a ∈A, b ∈B} lie at the heart of additive combinatorics [4, 3, 10] and
fractal geometry [5, 9, 6]. While countable compact sets always have Hausdorﬀdimension zero,
their Minkowski (box-counting) dimension captures the ﬁne-scale metric complexity of iterated
sums and products of reciprocal power sequences
F (τ) := {n−τ : n ∈Z+} ∪{0}
(τ > 0),
and their m-fold sumsets Fm,τ := F (τ) + · · · + F (τ) (F0,τ := {0}, Fm := Fm,1). Writing κτ :=
(1 + τ)/τ = 1 + 1/τ > 1, classical estimates for convex decreasing sequences [5, 8, 11] give
dimM(F (τ)) = 1/(1 + τ) = 1 −κ−1
τ , and Chen, Jiang, and Wu [1] (extending the lower bound
of Fraser, Howroyd, and Yu [6] in the context of Egyptian fractions and number expansions [2])
proved that
dimM(Fm,τ) = 1 −κ−m
τ
(m ∈Z+, τ > 0).
(1)
In a recent breakthrough, Gu and Jiang [7] studied how multiplication interacts with iterated
addition on these sets. For a ﬁnite product Pm,τ := Qs
i=1 Fmi,τi with m = (m1, . . . , ms) ∈(Z+)s
and τ = (τ1, . . . , τs) ∈(0, ∞)s, they proved ([7, Theorem 1.2]) that
dimM(Pm,τ) = 1 −
1
D(m, τ),
D(m, τ) := max
0≤i≤s Di(m, τ),
(2)
where D0(m, τ) := Qs
j=1 κmj−1
τj
arises from approximation near 1 and Di(m, τ) := 1 + (κmi
τi −
1) Q
j̸=i κmj−1
τj
(1 ≤i ≤s) arises from approximation near 0 led by factor i. Gu and Jiang then
introduced the degree-k Taylor sets
Tk,m :=
k
X
r=1
(Fm)r =
k
X
r=1
r
Y
j=1
Fm
at τ = 1, proved dimM(T2,m) = 1−(1+23m−1−2m−1)−1 ([7, Theorem 1.3]), established the lower
bound dimM(Tk,m) ≥1 −1/dk,m for all k ≥3 and m ≥2, and posed the exact higher-degree
formula as Conjecture 1.5 [7]:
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
(3)
Their upper-bound method for T2,m relied on an explicit layer-by-layer decomposition of Fm
into Egyptian-fraction preﬁxes Gi plus tails Fm−i(n2i), which does not scale to nested sums of
higher-degree products or general decay exponents τ > 0.
1.1
Overview of main results
In this paper we replace ad-hoc layer decompositions with a uniﬁed power-exponent dyadic
shell min-cut linear program and a matching three-stage hybrid near-0/near-1 approximation.
This resolves Conjecture 1.5 in full generality and uncovers a rich phase-transition structure at
arbitrary τ > 0 that is completely invisible at τ = 1.
2


Speciﬁcally, for any k ∈Z+, any tuple of multiplicity vectors m = (m1, . . . , mk) with
sr ∈Z+ and mr = (mr,1, . . . , mr,sr) ∈(Z+)sr, and any real exponent τ > 0, deﬁne the general
sum-of-products set
Ω(m, τ) :=
k
X
r=1
sr
Y
j=1
Fmr,j,τ.
(4)
When sr = r and mr,j = m, this recovers the power-exponent Taylor set Tk,m,τ := Pk
r=1(Fm,τ)r
(with Tk,m,1 = Tk,m). Set κ = κτ := 1 + 1/τ > 1, and for each r ∈{1, . . . , k} deﬁne:
Lr :=
sr
X
j=1
(mr,j−1),
Mr := max
1≤j≤sr mr,j,
Gr := Lr−(Mr−1) =
sr
X
j=1
(mr,j−1)−(Mr−1) ≥0.
(5)
Without loss of generality (since addition is commutative), permute the k products so that their
multiplicative penalty counts are nondecreasing:
0 ≤G1 ≤G2 ≤· · · ≤Gk.
(6)
Deﬁne the total tail multiplicity Mbase := Pk
r=1 Lr, the preﬁx penalty sums S0 := 0 and
Sr := Pr
q=1 Gq (1 ≤r ≤k), and the k + 1 preﬁx-freezing exponents D(0)(m, τ), . . . , D(k)(m, τ)
recursively by
D(0)(m, τ) := κMbase,
D(r0)(m, τ) := κ D(r0−1)(m, τ)−κSr0−1κGr0 −1

(1 ≤r0 ≤k). (7)
Equivalently, unfolding (7) gives the closed form
D(r0)(m, τ) = κr0+Mbase −
r0
X
j=1
κj−1κSr0−jκGr0+1−j −1
,
(8)
and we set Dmax(m, τ) := max0≤r0≤k D(r0)(m, τ). Our four main theorems are as follows:
1. Universal Sum-of-Products Formula & Complete Resolution of Conjecture 1.5
(Theorem 2.1): For every k ∈Z+, m = (m1, . . . , mk), and τ > 0,
dimM
Ω(m, τ)
 = 1 −
1
Dmax(m, τ),
with quantitative covering bound Nn−Dmax(Ω(m, τ)) ≤C nDmax−1(log n)N (N = P
r,j mr,j).
At τ = 1 (κ = 2), we prove D(0) < D(1) < · · · < D(k) strictly, so Dmax(m, 1) = D(k)(m, 1),
completely resolving Conjecture 1.5 (dimM(Tk,m) = 1 −1/dk,m for all k, m ∈Z+) and
unifying [7, Theorems 1.1, 1.2 (uniform τ), and 1.3].
2. Unconditional Discrete Unimodality & Multi-Phase Freezing Cascades (Theo-
rem 3.1): For every m and τ > 0, r0 7→D(r0)(m, τ) is unimodal. Every product with
Gr ≤1 remains permanently active for all τ > 0, whereas every product with Gr ≥2
freezes at a unique critical threshold τ ∗
r ∈(0, ∞), strictly ordered as τ ∗
k < τ ∗
k−1 < · · · < τ ∗
a2
(a2 := min{r : Gr ≥2}). Thus T2,2,τ never freezes, Tk,2,τ (k ≥3) undergoes exactly k −2
phase transitions (r∗
0 : k →· · · →2), and Tk,m,τ (m ≥3, k ≥2) undergoes all k −1
transitions (r∗
0 : k →· · · →1).
3. Sharp Mixed-Exponent Phase Boundaries & Golden-Ratio Law (Theorem 4.1):
Completing [7, Remarks 2.10 and 2.11], we prove for two-factor products Fp,τFq,σ that the
near-1 branch D0 is strictly redundant for all τ, σ > 0 if and only if (p −1)(q −1) ≤1 (with
exact margin D1−D0 ≥min{1, (κτ −1)2(κτ +1)} at p = q = 2). For (p−1)(q−1) ≥2, when
min(p, q) = 2 < q, D0 never wins along the symmetric diagonal τ = σ yet strictly dominates
max(D1, D2) on every closed sub-cone of the open asymmetric cone σ/(q−1) < τ < σ for all
3


suﬃciently large σ. For uniform powers (Fm,τ)s, a near-1 transition occurs iﬀ(s−1)(m−1) ≥
2 at a unique τ ∗
s (m) ↓τ∞(m) solving τ = (1 + 1/τ)m−1; at m = 2, τ∞(2) = φ = (1 +
√
5)/2
with exact geometric rate τ ∗
s (2) −φ ∼
1
√
5φ3−s. The sole exact coincidences between ﬁnite-
s thresholds and adjacent asymptotic limits τ ∗
s (m) = τ∞(m + 1) are τ ∗
4 (2) = τ∞(3) and
τ ∗
3 (3) = τ∞(4), alongside the non-adjacent plastic-constant coincidence τ ∗
3 (2) = τ∞(5) =
(ρ −1)−1.
4. Cantor–Bendixson Rank, Exact Recurrence, and Relative Gap Bounds (The-
orem 5.1):
Generalizing [7, Remark 4.8], we prove that DMtot(Ω(m, τ)) = {0} and
DMtot+1(Ω(m, τ)) = ∅for all m and τ
> 0, giving exact Cantor–Bendixson rank
CB(Ω(m, τ)) = Mtot := k+Mbase (so CB(Tk,m,τ) = km+ k(k−1)
2
(m−1)). We further estab-
lish universal two-sided relative gap bounds 2−km(1−2−(k−1)(m−1)) ≤1−dk,m/2Mtot(k,m) <
2−km+1 for all k, m ≥2 and provide an exhaustive rational certiﬁcate for the base witness
23/8 ∈(F + F2F2) \ (F4 ∪F2F3) of [7, Lemma 4.6].
2
Universal Sum-of-Products Dimension Formula and Proof of
Conjecture 1.5
Recall that for any nonempty bounded set Ω⊂R, Nr(Ω) denotes the minimum number of closed
intervals of length r covering Ω, and the upper and lower Minkowski dimensions satisfy
dimM(Ω) = lim sup
r→0+
log Nr(Ω)
−log r
= 1 −lim inf
r→0+
log L(Ωr)
log r
,
dimM(Ω) = 1 −lim sup
r→0+
log L(Ωr)
log r
,
(9)
where Ωr := {x ∈R : dist(x, Ω) ≤r} and L is Lebesgue measure [5].
Theorem 2.1 (Universal Sum-of-Products Dimension Formula). Let k ∈Z+, let m =
(m1, . . . , mk) with sr ∈Z+ and mr = (mr,1, . . . , mr,sr) ∈(Z+)sr, and let τ > 0.
Set
κ = κτ := 1+1/τ, deﬁne Lr, Mr, Gr as in (5) sorted so that G1 ≤· · · ≤Gk, and let D(r0)(m, τ)
be given by (7)–(8) with Dmax(m, τ) := max0≤r0≤k D(r0)(m, τ). Then the Minkowski dimension
of Ω(m, τ) = Pk
r=1
Qsr
j=1 Fmr,j,τ exists and equals
dimM
Ω(m, τ)
 = 1 −
1
Dmax(m, τ).
(10)
Moreover, setting N := Pk
r=1
Psr
j=1 mr,j, there exists a constant C = C(m, τ) > 0 such that for
all integers n ≥2,
Nn−Dmax(m,τ)
Ω(m, τ)
 ≤C nDmax(m,τ)−1(log n)N.
(11)
Corollary 2.2 (Complete Resolution of Conjecture 1.5). At τ = 1 (κ = 2), for every k ∈Z+
and every m = (m1, . . . , mk) we have D(0)(m, 1) < D(1)(m, 1) < · · · < D(k)(m, 1), hence
dimM
Ω(m, 1)
 = 1 −
1
D(k)(m, 1).
In particular, for every k, m ∈Z+, Conjecture 1.5 of Gu and Jiang [7] holds:
dimM(Tk,m) = 1 −
1
dk,m
,
dk,m = D(k)(Tk,m, 1).
We establish Theorem 2.1 by proving the upper bound (11) in Subsection 2.1, the matching
lower bound in Subsection 2.2, and Corollary 2.2 in Subsection 2.3.
4


2.1
Upper bound via power-exponent dyadic shell min-cut LP
Before analyzing the covering numbers, we record a summation-by-parts representation of the
penalty term in (8) that governs both optimality of dominant factors and subset selection.
Lemma 2.3 (Summation-by-parts monotonicity). Let κ > 1, let r0 ∈Z+, and let g1, . . . , gr0 ∈
Z≥0 with preﬁx sums su := Pu
q=1 gq (s0 := 0). Deﬁne
Φ(g1, . . . , gr0) :=
r0
X
j=1
κj−1κsr0−jκgr0+1−j −1
.
Then
Φ(g1, . . . , gr0) = κsr0 + (κ −1)
r0−1
X
u=1
κr0−1−uκsu −κr0−1.
(12)
Consequently, Φ(g1, . . . , gr0) is strictly increasing in every coordinate gq (1 ≤q ≤r0) and, over
all permutations of a ﬁxed multiset {g1, . . . , gr0}, is uniquely minimized when g1 ≤g2 ≤· · · ≤gr0.
Proof. Since sr0+1−j = sr0−j +gr0+1−j, we rewrite the j-th summand as κj−1(κsr0+1−j −κsr0−j).
Grouping like terms κsu for u = r0, r0 −1, . . . , 0 (with s0 = 0) gives
Φ(g1, . . . , gr0) = κsr0 +
r0−1
X
u=1
κr0−u −κr0−1−uκsu −κr0−1κs0,
which is (12). Because κ > 1, every term κsu (1 ≤u ≤r0) carries a strictly positive coeﬃcient
in (12). Increasing any gq strictly increases su for all u ≥q and leaves su unchanged for u < q;
sorting g1 ≤· · · ≤gr0 simultaneously minimizes every preﬁx sum su.
We now prove (11), which immediately yields dimM(Ω(m, τ)) ≤1 −1/Dmax(m, τ).
Proof of the upper bound (11) in Theorem 2.1. Fix n ≥2, abbreviate D := Dmax(m, τ) ≥1,
and set ρ := n−D. Every y ∈Ω(m, τ) has a representation
y =
k
X
r=1
sr
Y
j=1
xr,j,
xr,j =
mr,j
X
u=1
a−τ
r,j,u,
where ar,j,u ∈Z+ ∪{∞} (with ∞−τ := 0) and, by symmetry of summands, ar,j,1 ≤ar,j,2 ≤· · · ≤
ar,j,mr,j.
Step 1: Dyadic shells and perturbation scales. For each ﬁnite ar,j,u ∈Z+, let kr,j,u ∈Z≥0
be the unique integer with 2kr,j,u ≤ar,j,u < 2kr,j,u+1, and deﬁne its normalized logarithmic scale
αr,j,u := τkr,j,u/ log2 n ≥0 (if ar,j,u = ∞, set αr,j,u := +∞). Then 2−τn−αr,j,u < a−τ
r,j,u ≤n−αr,j,u,
and for each (r, j) we have 0 ≤αr,j,1 ≤· · · ≤αr,j,mr,j. Deﬁne the leading product scale of product
r by
Ar :=
sr
X
j=1
αr,j,1 ∈[0, ∞],
and for each tail index (r, j, u) (2 ≤u ≤mr,j) with Ar < ∞, deﬁne its eﬀective perturbation
scale and gap parameter by
Er,j,u := Ar −αr,j,1 + αr,j,u ≥Ar,
gr,j := Ar −αr,j,1 =
X
l̸=j
αr,l,1 ≥0.
Call product r kept if Ar < D (and truncated otherwise); call a tail item (r, j, u) (u ≥2) kept if
product r is kept and Er,j,u < D (and truncated otherwise).
Notice that any kept variable ar,j,u satisﬁes αr,j,u ≤Er,j,u < D (or αr,j,1 ≤Ar < D), so
0 ≤kr,j,u < D
τ log2 n. Hence the number of distinct dyadic shell assignments S specifying the
5


set of kept items and the dyadic integers kr,j,u of all kept variables is at most C1(log n)N, where
C1 = C1(m, τ) > 0. It therefore suﬃces to prove that for every ﬁxed dyadic shell S, the set ΩS
of points y ∈Ω(m, τ) realized in S satisﬁes
Nρ(ΩS) ≤C2 nD−1,
(13)
with C2 = C2(m, τ) independent of n and S.
Step 2: Telescoping perturbation bound and min-cut covering inequality. Fix a shell
S and collect all kept items into a ﬁnite list I consisting of:
• one leading item Lr for each kept product r (representing the sr-tuple (ar,1,1, . . . , ar,sr,1)),
with perturbation scale E(Lr) := Ar and logarithmic counting cost
c(Lr) :=
sr
X
j=1
αr,j,1
τ
= (κ −1)Ar

so
sr
Y
j=1
2kr,j,1 = nc(Lr)
;
• one tail item Tr,j,u for each kept tail index (r, j, u) (u ≥2), with perturbation scale
E(Tr,j,u) := Er,j,u and logarithmic counting cost
c(Tr,j,u) := αr,j,u
τ
= (κ −1)
Er,j,u −gr,j


so 2kr,j,u = nc(Tr,j,u)
.
Sort I = (I1, . . . , ImI) (where mI := |I|) in nondecreasing order of perturbation scales 0 ≤E1 ≤
E2 ≤· · · ≤EmI < D, breaking ties so that every leading item Lr precedes all of its tail items
Tr,j,u (which is always possible since Er,j,u ≥Ar). Set EmI+1 := D.
Fix any cut t ∈{0, 1, . . . , mI}, and freeze all integer variables belonging to the preﬁx items
I1, . . . , It. The total number of integer choices for the preﬁx is at most Qt
i=1 nci = n
Pt
i=1 ci,
where ci := c(Ii). We claim that with I1, . . . , It frozen, the residual variation of y across all
choices of the remaining kept and truncated variables has diameter at most C3n−Et+1, where
C3 = C3(m, τ):
1. Every product r whose leading item Lr is truncated (Ar ≥D ≥Et+1) or appears at position
> t (Ar ≥Et+1) satisﬁes
0 ≤
sr
Y
j=1
xr,j ≤
 sr
Y
j=1
mr,j
 sr
Y
j=1
a−τ
r,j,1 ≤
 sr
Y
j=1
mr,j

n−Ar ≤
 sr
Y
j=1
mr,j

n−Et+1.
2. Every product r whose leading item Lr is frozen (at position ≤t) decomposes as xr,j =
xﬁx
r,j + δr,j, where xﬁx
r,j ≥a−τ
r,j,1 contains a−τ
r,j,1 and all frozen tail summands, while δr,j sums all
unfrozen (kept at position > t or truncated) tail summands in factor (r, j). Every summand
a−τ
r,j,u in δr,j satisﬁes Er,j,u ≥Et+1, so αr,j,u ≥Et+1 −Ar + αr,j,1, and therefore
a−τ
r,j,u ≤n−αr,j,u ≤n−(Et+1−Ar)n−αr,j,1 ≤2τn−(Et+1−Ar)a−τ
r,j,1.
Summing over at most mr,j −1 summands gives 0 ≤δr,j ≤mr,j2τn−(Et+1−Ar)a−τ
r,j,1, while
xﬁx
r,j + δr,j ≤mr,ja−τ
r,j,1. Expanding the telescoping product diﬀerence
0 ≤
sr
Y
j=1
(xﬁx
r,j+δr,j)−
sr
Y
j=1
xﬁx
r,j ≤
sr
X
j0=1
δr,j0
Y
j̸=j0
(mr,ja−τ
r,j,1) ≤sr2τ sr
Y
j=1
mr,j

n−(Et+1−Ar)
sr
Y
j=1
a−τ
r,j,1.
Since Qsr
j=1 a−τ
r,j,1
≤
n−Ar, the factors nAr
and n−Ar
cancel, yielding a bound of
sr2τ(Q
j mr,j)n−Et+1.
6


Summing over r = 1, . . . , k, for every ﬁxed choice of I1, . . . , It, the set of resulting values of y lies
in a single interval of length at most C3n−Et+1, which is covered by at most ⌈C3n−Et+1/n−D⌉≤
(C3 + 1)nD−Et+1 intervals of length ρ = n−D. Minimizing over all t ∈{0, . . . , mI} yields
Nρ(ΩS) ≤(C3 + 1)
min
0≤t≤mI n
Pt
i=1 ci+D−Et+1 = (C3 + 1) nD−λ,
λ :=
max
0≤t≤mI

Et+1 −
t
X
i=1
ci

.
(14)
Notice that λ ≥E1 ≥0, and in fact λ > 0: if E1 = 0, then all items with Ei = 0 have
ci = 0, so at the ﬁrst index t with Et+1 > 0 (which exists since EmI+1 = D ≥1) we have
Et+1 −Pt
i=1 ci = Et+1 > 0.
Step 3: Normalization, monotonicity, and completion to full item orderings. To
establish (13), by (14) it suﬃces to prove λ ≥1. Rescale all shell variables by λ > 0:
ˆEi := Ei
λ ,
ˆAr := Ar
λ ,
ˆαr,j,1 := αr,j,1
λ
,
ˆgr,j := gr,j
λ ,
ˆci := ci
λ ,
ˆD := D
λ .
By deﬁnition of λ, setting eSt := 1 + Pt
i=1 ˆci ( eS0 = 1) we have ˆEt+1 ≤eSt for every 0 ≤t ≤mI,
and in particular ˆD = ˆEmI+1 ≤eSmI. Therefore λ = D/ ˆD ≥D/ eSmI, so proving eSmI ≤D =
Dmax(m, τ) proves λ ≥1.
Now deﬁne the upper-envelope sequence S0 := 1 recursively along the ordering (I1, . . . , ImI)
as a function of the vectors ˆαr := (ˆαr,1,1, . . . , ˆαr,sr,1) ∈Rsr
≥0 (writing ˆAr := Psr
j=1 ˆαr,j,1 and
ˆgr,j := ˆAr −ˆαr,j,1):
• if It = Lr (at position pos(r) := t), set St := St−1 + (κ −1) ˆAr;
• if It = Tr,j,u, set St := κSt−1 −(κ −1)ˆgr,j.
Since eSt = eSt−1 +(κ−1) ˆAr at Lr and eSt = eSt−1 +(κ−1)( ˆEt −ˆgr,j) ≤κ eSt−1 −(κ−1)ˆgr,j at Tr,j,u
(using ˆEt ≤eSt−1 and κ > 1), induction gives eSt ≤St for all t, and in particular eSmI ≤SmI.
Moreover, at every kept leading item Lr, the original shell satisﬁes Psr
j=1 ˆαr,j,1 = ˆAr = ˆEpos(r) ≤
eSpos(r)−1 ≤Spos(r)−1.
We claim that for any valid ordering and any allocation ˆα = (ˆα1, . . . , ˆαk) satisfying the
coupled feasibility constraints
ˆαr,j,1 ≥0
(1 ≤j ≤sr),
sr
X
j=1
ˆαr,j,1 ≤Spos(r)−1
(1 ≤r ≤k),
(15)
the sequence S0 ≤S1 ≤· · · ≤SmI is nondecreasing.
Indeed, by induction on t: at Lr,
St = St−1 + (κ −1) ˆAr ≥St−1; at Tr,j,u, since Lr occurred at pos(r) < t, we have ˆgr,j ≤ˆAr ≤
Spos(r)−1 ≤St−1, whence St = St−1 + (κ −1)(St−1 −ˆgr,j) ≥St−1. Consequently, starting from
the original feasible shell, appending any missing (truncated) tail item Tr,j,u of a kept product
at the end of the ordering preserves (15) and cannot decrease SmI; similarly, for each truncated
product r, appending Lr with ˆαr := 0 (which trivially satisﬁes (15)) followed by all Lr of its
tail items multiplies SmI by κLr ≥1. Hence we may embed the original shell feasibly into a
complete valid ordering π containing all M := k + Mbase items (every Lr preceding all its tail
items Tr,j,u), with SM ≥eSmI.
Step 4: Joint simplex extreme-point reduction and three adjacent-swap lemmas.
Consider the global optimization problem of maximizing SM(π, ˆα) over all complete valid or-
derings π and all allocations ˆα = (ˆα1, . . . , ˆαk) in the coupled feasible polytope (15). Since there
are ﬁnitely many valid orderings and each feasible polytope (15) is compact (induction along
pos(σ(1)) < · · · < pos(σ(k)) bounds St uniformly), a global maximum is attained.
Fix any complete valid ordering π, and label the products by the positions of their leading
items pos(σ(1)) < pos(σ(2)) < · · · < pos(σ(k)). Because the recurrence for St is aﬃne in ˆα
7


(with ∇ˆασ(k)SM depending only on (π, κ)) and the ﬁnal vector ˆασ(k) does not appear in any
earlier upper bound Spos(σ(l))−1 (l < k), SM is aﬃne in ˆασ(k) on the simplex
n
ˆασ(k) ∈R
sσ(k)
≥0
:
sσ(k)
X
j=1
ˆασ(k),j,1 ≤Spos(σ(k))−1
o
.
Its maximum over this simplex is therefore attained at a vertex: either ˆασ(k) = 0 (frozen,
ϵσ(k) = 0) or ˆασ(k) = Spos(σ(k))−1 ej∗
σ(k) (active, ϵσ(k) = 1, with a single dominant factor j∗
σ(k) ∈
{1, . . . , sσ(k)}). Because Spos(σ(k))−1 depends aﬃnely on the earlier vectors ˆασ(l) (l < k) and
∇ˆασ(k)SM is independent of those vectors, substituting this vertex relation preserves aﬃneness
of SM in ˆασ(k−1). Backward induction from i = k down to 1 proves that for every complete
valid ordering π, the maximum over (15) is attained at a joint extreme point (ϵ, j∗) ∈{0, 1}k ×
Qk
r=1{1, . . . , sr} satisfying (15) automatically:
• if ϵr = 1 (product r is active), then ˆαr = Spos(r)−1 ej∗r , so ˆAr = Spos(r)−1, Spos(r) =
κSpos(r)−1, the zr := mr,j∗r −1 tail items of factor j∗
r have ˆgr,j∗r = 0 (zero-gap items Z with
update St = κSt−1), and the remaining pr := Lr −zr tail items of product r have ˆgr,j = ˆAr
(penalty items Pact
r
with update St = κSt−1 −(κ −1) ˆAr);
• if ϵr = 0 (product r is frozen), then ˆαr = 0, so Lr is a no-op (Spos(r) = Spos(r)−1) and all Lr
tail items of product r have ˆgr,j = 0, acting identically to Z items (St = κSt−1).
Because moving any frozen Lr (ˆαr = 0) to the very beginning of π leaves the entire sequence of
nonzero updates unchanged and ensures every frozen tail item trivially follows its leading item
Lr, we place all frozen Lr at the front of π and relabel all tail items of frozen products together
with active zero-gap items as eﬀective Z items (Zeﬀ).
Among all global maximizers (π∗, ˆα∗) of SM over (15) that are joint extreme points (ϵ, j∗)
with all frozen Lr placed at the front, choose one minimizing the total number of block-order
inversions among the three remaining item classes ordered as Lact ≺Zeﬀ≺Pact (i.e., pairs of
positions u < v whose item classes violate Lact ≺Zeﬀ≺Pact). If any inversion exists, there must
exist an adjacent inversion at positions (t, t + 1) of one of three types; let S := St−1 > 0:
1. Pattern (Zeﬀ, Lact
r ) →(Lact
r , Zeﬀ): Before the swap, St = κS, ˆAold
r
= κS, St+1 = κ2S.
After swapping positions (t, t + 1) and setting ˆαnew
r
:= S ej∗r (keeping all later ˆαr′′ for
pos(r′′) > t + 1 ﬁxed at their old values), we have ˆAnew
r
= S < κS and Snew
t+1 = κ2S = Sold
t+1
(Lean 4 Theorem 1). For every position u ≥t+1, Snew
u
≥Sold
u
(as reducing ˆAr only reduces
penalties at Pact
r
items), so the modiﬁed allocation satisﬁes (15). If pr ≥1, then Snew
M
> Sold
M ,
contradicting global optimality of (π∗, ˆα∗). If pr = 0, then Snew
u
= Sold
u
identically for all
u ≥t+1, so the same joint extreme point (ϵ, j∗) remains a global maximizer in the swapped
ordering with strictly fewer block-order inversions, contradicting minimality.
2. Pattern (Pact
r′ , Lact
r ) →(Lact
r , Pact
r′ ): Automatically r′̸ = r (since Lr′ precedes Pact
r′ ), and
ˆAr′ ≤S by monotonicity of S.
Before the swap, ˆAold
r
= κS −(κ −1) ˆAr′ and Sold
t+1 =
κ
κS −(κ −1) ˆAr′. After swapping (t, t + 1) and setting ˆαnew
r
:= S ej∗r while holding all
later ˆαr′′ ﬁxed at their old values, direct algebra (Lean 4 Theorem 2) gives
Snew
t+1 −Sold
t+1 = (κ −1)2 ˆAr′ > 0,
ˆAold
r
−ˆAnew
r
= (κ −1)(S −ˆAr′) ≥0.
Hence Snew
u
> Sold
u
for all u ≥t + 1, so the modiﬁed allocation satisﬁes (15) and gives
Snew
M
> Sold
M , contradicting global optimality.
3. Pattern (Pact
r , Zeﬀ) →(Zeﬀ, Pact
r ): Before the swap, Sold
t+1 = κ(κS −(κ −1) ˆAr); after the
swap (holding all ˆαr′′ ﬁxed), Snew
t+1 = κ2S −(κ −1) ˆAr, so Snew
t+1 −Sold
t+1 = (κ −1)2 ˆAr > 0
8


(Lean 4 Theorem 3). Again Snew
u
> Sold
u
for all u ≥t + 1, preserving (15) and strictly
increasing SM, contradicting optimality.
Therefore, after the initial no-op frozen Lr items, (π∗, ˆα∗) has canonical L–Z–P block struc-
ture: all r0 := |{r : ϵr = 1}| active leading items Lι(1), . . . , Lι(r0) come ﬁrst (for some ordering
ι(1), . . . , ι(r0) of the active products), followed by all Zeﬀ:= Mbase −Pr0
j=1 pι(j) eﬀective Z items,
followed by all Pact := Pr0
j=1 pι(j) active penalty items.
Step 5: Canonical rearrangement and closure. If r0 = 0, every tail item is eﬀective Z,
so SM = κMbase = D(0)(m, τ) ≤Dmax(m, τ) directly. Now assume r0 ≥1. In canonical L–Z–P
order, the active scales are ˆAι(j) = κj−1 (1 ≤j ≤r0), and after all L and Z items the state equals
κr0+Zeﬀ. If the Pact penalty items in the ﬁnal suﬃx have penalties B1, . . . , BPact (consisting of
pι(j) copies of κj−1 for each 1 ≤j ≤r0), iterating St = κSt−1 −(κ −1)Bq yields
SM = κr0+Mbase −(κ −1)
Pact
X
q=1
κPact−qBq.
Swapping any adjacent pair with Bq > Bq+1 strictly reduces the sum PPact
q=1 κPact−qBq by (κ −
1)κPact−q−1(Bq −Bq+1) (Lean 4 Theorem 4) and hence strictly reduces the subtracted penalty
(κ−1) P κPact−qBq by (κ−1)2κPact−q−1(Bq−Bq+1) > 0. Thus the maximum is attained uniquely
when B1 ≤· · · ≤BPact, placing all pι(1) copies of κ0 ﬁrst, then pι(2) copies of κ1, and ﬁnally
pι(r0) copies of κr0−1. Summing each geometric block (κ −1) Ppι(j)−1
u=0
κu = κpι(j) −1 gives
SM = κr0+Mbase −
r0
X
j=1
κj−1κ
Pr0
l=j+1 pι(l)κpι(j) −1
 = κr0+Mbase −Φ
pι(r0), pι(r0−1), . . . , pι(1)
.
By Lemma 2.3, Φ is strictly increasing in every argument and minimized over permutations
when pι(r0) ≤pι(r0−1) ≤· · · ≤pι(1). Since pr = Lr −(mr,j∗r −1) ≥Lr −(Mr −1) = Gr for every
choice of j∗
r (with equality when mr,j∗r = Mr), and the smallest r0 values among {G1, . . . , Gk}
are G1 ≤G2 ≤· · · ≤Gr0, Lemma 2.3 gives
SM ≤κr0+Mbase −Φ(G1, G2, . . . , Gr0) = D(r0)(m, τ) ≤Dmax(m, τ).
Hence eSmI ≤Dmax(m, τ), so λ ≥1, establishing (13) and (11).
2.2
Unconditional three-stage hybrid near-0/near-1 lower bound
We now prove that for every preﬁx count r0 ∈{0, 1, . . . , k}—without even assuming r0 maximizes
D(r0)—the neighborhood of k −r0 achieves covering exponent D(r0)(m, τ).
Lemma 2.4 (Near-1 approximation for single and multi-factor products). Let s ∈Z+, n =
(n1, . . . , ns) ∈(Z+)s, and τ > 0, with L := Ps
j=1(nj −1) and κ = κτ.
There exists C =
C(n, τ) > 0 such that for every x ∈(0, 1), there exists u ∈Qs
j=1 Fnj,τ satisfying
0 ≤1 + x −u ≤C xκL.
Proof. For s ≥2, this is [7, Lemma 2.4] with uniform exponents τj = τ (so D0(n, (τ, . . . , τ)) =
κL). For s = 1, [7, Lemma 2.1] produces z ∈Fn1−1,τ with 0 < x −z ≤Cxκn1−1, and setting
u := 1 + z ∈Fn1,τ yields the identical bound (when n1 = 1, L = 0, u = 1, and C = 1).
Proposition 2.5 (Unconditional preﬁx lower bound). Under the hypotheses of Theorem 2.1,
for every r0 ∈{0, 1, . . . , k} there exist constants δ = δ(m, τ, r0) ∈(0, 1) and C = C(m, τ, r0) > 0
such that for every x ∈(0, δ) there exists y ∈Ω(m, τ) satisfying
0 ≤(k −r0 + x) −y ≤C xD(r0)(m,τ).
(16)
Consequently, dimM(Ω(m, τ)) ≥1 −1/Dmax(m, τ).
9


Proof. First assume r0 = 0, so D(0)(m, τ) = κMbase with Mbase = Pk
r=1 Lr.
Starting from
w0 := x ∈(0, δ), apply Lemma 2.4 inductively for r = 1, . . . , k: if wr−1 = 0, set tr = · · · =
tk = 1; otherwise, for δ small enough that wr−1 ∈(0, 1), choose tr ∈Qsr
j=1 Fmr,j,τ with 0 ≤
1 + wr−1 −tr ≤CrwκLr
r−1 and put wr := 1 + wr−1 −tr. Then y := Pk
r=1 tr ∈Ω(m, τ) satisﬁes
0 ≤(k + x) −y = wk ≤Cxκ
Pk
r=1 Lr = CxD(0)(m,τ).
Now assume 1 ≤r0 ≤k. Partition the k products into the r0 active products {1, . . . , r0}
(with smallest penalty counts G1 ≤· · · ≤Gr0) and the k −r0 frozen products {r0 + 1, . . . , k}.
Label the active products in reverse order j = 1, . . . , r0 so that active product j corresponds
to index r(j) := r0 + 1 −j: it has dominant factor multiplicity µj := Mr(j) and non-dominant
product set Qj := Q
l̸=l∗
j Fmr(j),l,τ (taking Qj := {1} if sr(j) = 1) whose total tail multiplicity is
qj := Gr0+1−j
so q1 ≥q2 ≥· · · ≥qr0 ≥0,
r0
X
j=1
qj = Sr0
.
Write Zact := Pr0
j=1(µj −1) and Zfroz := Pk
r=r0+1 Lr, so that Zact + Zfroz = Mbase −Sr0. We
construct y ∈Ω(m, τ) in three explicit stages for x ∈(0, δ) (with δ = δ(m, τ, r0) > 0 suﬃciently
small that every intermediate residual below remains strictly below 1):
Stage 1 (Active leading summands). Set z0 := x. For j = 1, . . . , r0, choose the unique
integer nj ≥2 with n−τ
j
< zj−1 ≤(nj −1)−τ, set aj := nj + 1, and put zj := zj−1 −a−τ
j . By
the Mean Value Theorem on t 7→t−τ,
τ2−τ−1n−τ−1
j
≤n−τ
j
−(nj +1)−τ < zj ≤(nj −1)−τ −(nj +1)−τ ≤2τ(nj −1)−τ−1 ≤2τ+2τn−τ−1
j
.
Since (nj −1)−τ ≤2τn−τ
j
gives zj−1 ≍n−τ
j
and n−τ−1
j
= (n−τ
j )κ, induction on j yields explicit
constants 0 < cj < Cj depending only on (τ, r0) such that for every 1 ≤j ≤r0,
cjxκj ≤zj ≤Cjxκj,
c′
jxκj−1 ≤a−τ
j
≤Cj−1xκj−1.
(17)
Stage 2 (Dominant-factor tails and frozen near-1 products).
Start from the Stage-
1 residual w0 := zr0 ∈(0, Cr0xκr0). Applying [7, Lemma 2.1] sequentially for j = 1, . . . , r0
produces vj ∈Fµj−1,τ (taking vj := 0 ∈F0,τ when µj = 1, or whenever the running residual
hits 0) multiplying the residual exponent by κµj−1 at each step; setting bj := a−τ
j
+ vj ∈Fµj,τ
gives bj ≥a−τ
j
≥c′
jxκj−1 and residual w1 := x −Pr0
j=1 bj ∈[0, eC1xκr0+Zact]. Next, applying
Lemma 2.4 sequentially to each frozen product r = r0 + 1, . . . , k (taking tr := 1 whenever the
running residual reaches 0) produces tr ∈Qsr
l=1 Fmr,l,τ such that the Stage-2 residual
ε0 := (k −r0 + x) −
r0
X
j=1
bj −
k
X
r=r0+1
tr
satisﬁes 0 ≤ε0 ≤eC2xE0, where E0 := κr0+Zact+Zfroz = κr0+Mbase−Sr0.
Stage 3 (Multiplicative reﬁnement of the r0 active products).
Deﬁne exponents
E0, E1, . . . , Er0 inductively by
Ej := κqjEj−1 −(κqj −1)κj−1
(1 ≤j ≤r0).
(18)
Unfolding (18) directly gives, for every 1 ≤j ≤r0 + 1,
Ej−1 = κr0+Mbase−Pr0
l=j ql −
j−1
X
i=1
κi−1κ
Pj−1
l=i+1 ql(κqi −1).
At j = r0 + 1, substituting ql = Gr0+1−l yields Er0 = κr0+Mbase −Φ(G1, . . . , Gr0) = D(r0)(m, τ).
10


We claim that Ej−1 ≥κj > κj−1 unconditionally for every 1 ≤j ≤r0. For j = 1, Mbase ≥
Sr0 gives E0 ≥κr0 ≥κ1 > κ0. For 2 ≤j ≤r0, set Q := Pj−1
l=1 ql ≥0 and Ti := Pj−1
l=i ql ≤Q
(Tj := 0). Summing by parts as in Lemma 2.3 gives
j−1
X
i=1
κi−1(κTi −κTi+1) = κQ +
j−1
X
i=2
(κi−1 −κi−2)κTi −κj−2
≤κQ1 + (κj−2 −1)
 −κj−2 = κj−2+Q −κj−2.
Since r0 + Mbase −Pr0
l=j ql = r0 + Q + (Mbase −Sr0) ≥j + Q, we obtain
Ej−1 ≥κj+Q −κj−2+Q + κj−2 = κj−2κQ(κ2 −1) + 1
 ≥κj−2 · κ2 = κj > κj−1.
We now reﬁne the residual inductively for j = 1, . . . , r0, obtaining uj ∈Qj and updated
residuals εj := εj−1 −bj(uj −1) with 0 ≤εj ≤KjxEj:
• If εj−1 = 0, take uj := 1; then εj = 0 ≤KjxEj (for any Kj > 0).
• If εj−1 > 0 and qj = 0, take uj := 1; then Ej = Ej−1 and εj = εj−1 ≤Kj−1xEj.
• If εj−1 > 0 and qj ≥1, then by (17) and Ej−1 −κj−1 ≥κj−1(κ −1) > 0, choosing δ > 0
suﬃciently small ensures ηj := εj−1/bj ≤(Kj−1/c′
j)xEj−1−κj−1 < 1. Applying Lemma 2.4 to
Qj at ηj produces uj ∈Qj such that 0 ≤1+ηj −uj ≤C(j)ηκqj
j
. Multiplying by bj ≥c′
jxκj−1
(using 1 −κqj ≤0) yields
0 ≤εj = bj(1+ηj −uj) ≤C(j)b1−κqj
j
εκqj
j−1 ≤C(j)(c′
j)1−κqj Kκqj
j−1xκqj Ej−1−(κqj −1)κj−1 = KjxEj.
Setting y := Pr0
j=1 bjuj +Pk
r=r0+1 tr ∈Ω(m, τ) gives 0 ≤(k −r0 +x)−y = εr0 ≤Kr0xD(r0)(m,τ),
proving (16).
For every η ∈(0, δ), setting r := Kr0ηD(r0) →0+ yields (k −r0, k −r0 +
η) ⊂Ω(m, τ)r, so L(Ω(m, τ)r) ≥η = (r/Kr0)1/D(r0), and (9) gives dimM(Ω(m, τ)) ≥1 −
1/D(r0)(m, τ).
Maximizing over r0 ∈{0, . . . , k} completes the proof of Proposition 2.5 and
Theorem 2.1.
2.3
Proof of Corollary 2.2 (Resolution of Conjecture 1.5)
Proof of Corollary 2.2. Set τ = 1, so κ = 2. From (7), for every 1 ≤r0 ≤k we have
D(r0)(m, 1) −D(r0−1)(m, 1) = D(r0−1)(m, 1) −2Sr0−12Gr0 −1
.
In the proof of Proposition 2.5, we proved unconditionally that Ej−1 ≥κj; evaluating the
identical estimate for D(r0−1)(m, 1) (equivalently, bounding Φ(G1, . . . , Gr0−1) ≤2r0−2+Sr0−1 −
2r0−2 by Lemma 2.3) gives
D(r0−1)(m, 1) ≥2r0−1+Mbase −2r0−2+Sr0−1 + 2r0−2 > 2r0−1+Sr0 −2r0−2+Sr0−1 ≥2Sr0 −2Sr0−1,
where the penultimate inequality uses Mbase ≥Sr0 and 2r0−2 > 0, and the ﬁnal inequality
holds because 2r0−1+Sr0 −2r0−2+Sr0−1 = 2r0−2(2 · 2Sr0 −2Sr0−1) ≥2Sr0 −2Sr0−1 (for r0 = 1,
D(0)(m, 1) = 2Mbase ≥2G1 > 2G1 −1 directly). Hence D(r0)(m, 1) > D(r0−1)(m, 1) for every
1 ≤r0 ≤k, so Dmax(m, 1) = D(k)(m, 1).
For the Taylor set Tk,m = Pk
r=1(Fm)r, we have sr = r, Mr = m, Lr = r(m −1), Gr =
(r −1)(m −1) (already sorted), Mbase =
k(k+1)
2
(m −1), and Sk−j =
(k−j)(k−j−1)
2
(m −1).
Substituting into (8) at r0 = k (noting the j = k summand vanishes since G1 = 0):
D(k)(Tk,m, 1) = 2k+ k(k+1)
2
(m−1) −
k−1
X
j=1
2j−1+ (k−j)(k−j−1)
2
(m−1)2(k−j)(m−1) −1
 = dk,m,
since k + k(k+1)
2
(m −1) = km + k(k−1)
2
(m −1). Theorem 2.1 then yields dimM(Tk,m) = 1 −
1/dk,m.
11


3
Unconditional Unimodality and Multi-Phase Freezing Cas-
cades
While τ = 1 always keeps all k products active near 0 (r∗
0 = k), increasing the decay exponent
τ > 1 (equivalently, decreasing κ = 1 + 1/τ ↓1) progressively lowers the advantage of active
leading blocks relative to the multiplicative penalty κGr −1. The following theorem gives a
complete, unconditional classiﬁcation of this phase-transition cascade.
Theorem
3.1
(Unimodality and Multi-Phase Freezing Cascade). Fix k
∈
Z+
and
m = (m1, . . . , mk) with 0 ≤G1 ≤· · · ≤Gk. Deﬁne the normalized ﬁrst diﬀerences
∆r0(κ) := D(r0)(m, τ) −D(r0−1)(m, τ)
κ −1
= D(r0−1)(m, τ) −κSr0−1 κGr0 −1
κ −1
(1 ≤r0 ≤k).
(19)
Then:
(a) (Unconditional discrete unimodality) For every τ > 0 (κ > 1) and every 1 ≤r0 ≤k −1,
∆r0+1(κ) −∆r0(κ) = (κ −1)∆r0(κ) −κSr0−1 κGr0+Gr0+1 −2κGr0 + 1
κ −1
.
(20)
In particular, ∆r0(κ) ≤0 implies ∆r0+1(κ) ≤0 (strictly < 0 whenever Gr0+1 ≥1), so
r0 7→D(r0)(m, τ) is unimodal on {0, 1, . . . , k}.
(b) (Sharp Gr ≤1 vs. Gr ≥2 freezing dichotomy) Every product with Gr ≤1 satisﬁes ∆r(κ) > 0
for all τ > 0 and never freezes. Conversely, let a2 := min{r ∈{1, . . . , k} : Gr ≥2} (when
nonempty). For every r0 ∈{a2, . . . , k}, the rescaled diﬀerence e∆r0(κ) := ∆r0(κ)/
(κ −
1)κSr0−1 is strictly increasing on (1, ∞) with e∆r0(1+) = −∞and e∆r0(+∞) > 0; hence
there exists a unique critical threshold τ ∗
r0 ∈(0, ∞) (κ∗
r0 = 1 + 1/τ ∗
r0) such that ∆r0(κ) >
0 ⇐⇒τ < τ ∗
r0.
(c) (Strict cascade ordering) When Gk ≥2 (so a2 exists), the freezing thresholds are strictly
decreasing in r0:
0 < τ ∗
k < τ ∗
k−1 < · · · < τ ∗
a2 < ∞.
Consequently, as τ increases across (0, ∞), the optimal active count r∗
0(τ) maximizing
D(r0)(m, τ) drops one product at a time from k down to a2−1, undergoing exactly k−a2+1
transitions: speciﬁcally, r∗
0(τ) = r for τ ∈(τ ∗
r+1, τ ∗
r ), where τ ∗
k+1 := 0 and τ ∗
a2−1 := ∞(with
D(r) and D(r−1) tying at each transition point τ = τ ∗
r ).
(d) (Taylor-set cascade count) For Tk,m,τ = Pk
r=1(Fm,τ)r:
• if m = 1 or k = 1, Gr = 0 for all r and no freezing occurs;
• if m = 2, Gr = r −1, so T2,2,τ never freezes while Tk,2,τ (k ≥3) undergoes exactly k −2
transitions (r∗
0 : k →k −1 →· · · →2);
• if m ≥3 and k ≥2, G1 = 0 and Gr = (r −1)(m −1) ≥2 for all r ≥2, so Tk,m,τ
undergoes all k −1 transitions (r∗
0 : k →k −1 →· · · →1).
Proof. Part (a). Substituting D(r0) = D(r0−1) + (κ −1)∆r0(κ) into (19) at index r0 + 1 gives
∆r0+1(κ) −∆r0(κ) =
D(r0) −D(r0−1) −κSr0(κGr0+1 −1) −κSr0−1(κGr0 −1)
κ −1
= (κ −1)∆r0(κ) −κSr0−1 κGr0+Gr0+1 −2κGr0 + 1
κ −1
.
12


Since Gr0+1 ≥Gr0 ≥0 and κ > 1, setting K1 := κGr0 ≥1 and K2 := κGr0+1 ≥K1 gives the
exact algebraic identity (formalized in Lean 4 Theorem 5)
K1K2 −2K1 + 1 = (K1 −1)2 + K1(K2 −K1) ≥0,
with strict inequality whenever K1 > 1 or K2 > K1 (i.e., Gr0+1 ≥1). Thus ∆r0(κ) ≤0 =⇒
∆r0+1(κ) ≤0 (strictly when Gr0+1 ≥1), establishing discrete unimodality.
Part (b). If Gr0 = 0, then G1 = · · · = Gr0 = 0, so D(r0−1)(m, τ) = κr0−1+Mbase ≥1 and
∆r0(κ) = D(r0−1)(m, τ) > 0.
Now suppose Gr0 ≥1, and let a := min{q ≥1 : Gq ≥1} ≤r0. Using (8) (dropping vanishing
summands with Gq = 0) and writing κSq −κSq−1 = (κ −1) PGq−1
j=0
κSq−1+j and κSr0−1 κGr0 −1
κ−1
=
PGr0−1
j=0
κSr0−1−j, we obtain
∆r0(κ) = κr0−1+Mbase −(κ −1)
r0−1
X
q=a
Gq−1
X
j=0
κr0−1−q+Sq−1+j −
Gr0−1
X
j=0
κSr0−1−j.
Dividing both sides by (κ−1)κSr0−1 > 0, setting E := r0 +Mbase −Sr0 ≥r0 ≥1, and separating
the j = 0 term from the ﬁnal sum yields the exact decomposition (valid for every Gr0 ≥1)
e∆r0(κ) = κE −1
κ −1 −
1
κ −1
Gr0−1
X
j=1
κ−j −
r0−1
X
q=a
Gq−1
X
j=0
κ−e(q,j),
(21)
where e(q, j) := Sr0 −Sq−1 −j −(r0 −q). For every a ≤q ≤r0 −1 and 0 ≤j ≤Gq −1, we have
Sq−1 + j ≤Sq −1 and Gu ≥1 for all u ≥a, whence
e(q, j) ≥1 +
r0
X
u=q+1
(Gu −1) ≥1 + (Gr0 −1) = Gr0.
When Gr0 = 1, we have Gq = 1 for all a ≤q ≤r0, so the middle sum in (21) is empty and
e(q, 0) = 1 for each of the r0 −a ≤r0 −1 terms in the third sum. Since E ≥r0 and κ > 1, (21)
immediately yields
e∆r0(κ) =
E−1
X
l=0
κl −(r0 −a)κ−1 ≥r0 −(r0 −1)κ−1 = 1 + (r0 −1)(1 −κ−1) ≥1 > 0,
proving ∆r0(κ) > 0 for all τ > 0 (equivalently D(r0−1) > κSr0−1 unconditionally whenever
Gr0 = 1, which feeds into Lean 4 Theorem 6).
When Gr0 ≥2, we have e(q, j) ≥Gr0 ≥2 for every term in the third sum. Inspecting the
three pieces of (21) on κ ∈(1, ∞):
1.
κE−1
κ−1 = PE−1
l=0 κl is nondecreasing (and ≥1 everywhere);
2. since Gr0 ≥2, both
1
κ−1 and PGr0−1
j=1
κ−j are positive and strictly decreasing, so their negated
product is strictly increasing, tends to −∞as κ →1+, and tends to 0 as κ →+∞;
3. every term −κ−e(q,j) (e(q, j) ≥2) is strictly increasing, ﬁnite at κ = 1+, and tends to 0 as
κ →+∞.
Therefore e∆r0(κ) is strictly increasing on (1, ∞) with e∆r0(1+) = −∞and e∆r0(+∞) ∈[1, +∞].
By the Intermediate Value Theorem, there exists a unique root κ∗
r0 ∈(1, ∞), i.e., a unique
τ ∗
r0 = (κ∗
r0 −1)−1 ∈(0, ∞), with ∆r0(κ) > 0 ⇐⇒κ > κ∗
r0 ⇐⇒τ < τ ∗
r0.
Parts (c) and (d). For any a2 ≤r0 ≤k−1, evaluating (20) at κ = κ∗
r0 (where ∆r0(κ∗
r0) = 0) gives
∆r0+1(κ∗
r0) < 0 because Gr0+1 ≥Gr0 ≥2. By Part (b), ∆r0+1(κ) < 0 ⇐⇒κ < κ∗
r0+1, hence
κ∗
r0 < κ∗
r0+1, i.e., τ ∗
r0+1 < τ ∗
r0. Part (d) follows immediately by substituting Gr = (r −1)(m −1)
for Tk,m,τ.
13


Table 1: Certiﬁed multi-phase freezing cascade thresholds τ ∗
r for power-exponent Taylor sets
Tk,m,τ = Pk
r=1(Fm,τ)r (Module M2, pure-Q bisection to 10−6 precision).
Family
(G1, . . . , Gk)
Mbase
Transitions
Certiﬁed thresholds τ ∗
r
T2,2,τ
(0, 1)
3
0 (none)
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
τ
D(r0)/D(1)
0.90
1.00
1.10
1.20
1.30
1.40
4
8
12
16
20
24
r∗
0 = 3
r∗
0 = 2
r∗
0 = 1
τ ∗
3 ≈6.78 τ ∗
2 ≈17.53
r0 = 3
r0 = 2
r0 = 1
(a) T3,3,τ cascade (r∗
0 : 3 →2 →1)
s
τ ∗
s (m)
1.5
2.0
2.5
3.0
3.5
4.0
4.5
2
3
4
5
6
7
8
9
10
τ∞(2) = φ ≈1.618
τ∞(3) ≈2.148
τ ∗
4 (2) = τ∞(3)
m = 3
m = 2
(b) Uniform (Fm,τ)s phase boundary τ ∗
s (m)
Figure 1: Exact freezing-transition geometry. (a) Normalized preﬁx exponents D(r0)/D(1) for
T3,3,τ, illustrating the two strictly ordered phase transitions r∗
0 : 3 →2 at τ ∗
3 ≈6.78 and 2 →1
at τ ∗
2 ≈17.53 (Theorem 3.1). (b) Near-1 transition threshold τ ∗
s (m) for uniform powers (Fm,τ)s,
converging geometrically to the golden ratio τ∞(2) = φ and τ∞(3) ≈2.148, with the exact
algebraic coincidence τ ∗
4 (2) = τ∞(3) circled (Theorem 4.1).
Table 1 reports exact rational-bisection brackets (certiﬁed to 10−6 by Module M2
of our rational veriﬁer) for the complete multi-phase freezing cascades of Tk,m,τ across
(k, m) ∈{(2, 3), (3, 2), (3, 3), (4, 2), (4, 3)}, and Figure 1(a) visualizes the two-transition cascade
of T3,3,τ.
4
Sharp Mixed-Exponent Phase Boundaries and Golden-Ratio
Law
In [7, Remarks 2.10 and 2.11], Gu and Jiang recorded the specialized three-term maximum for
two-factor mixed-exponent products Fp,τFq,σ and the two-term maximum for uniform products
Qs
i=1 Fmi,τ, without determining when the near-1 branch D0 actually dominates. Theorem 4.1
gives the sharp boundary in both settings.
Theorem 4.1 (Mixed-Exponent and Uniform-Power Phase Boundaries). The sharp near-1 acti-
vation boundaries for two-factor mixed-exponent products and uniform powers are characterized
as follows:
(a) (Two-factor mixed-exponent dichotomy) For p, q ∈Z+ and τ, σ > 0, let D0 := κp−1
τ
κq−1
σ
,
D1 := 1 + (κp
τ −1)κq−1
σ
, and D2 := 1 + (κq
σ −1)κp−1
τ
. Then D0 < max(D1, D2) holds for
all τ, σ > 0 if and only if (p −1)(q −1) ≤1. Speciﬁcally:
14


• if (p, q) = (2, 2) and (by symmetry) κτ ≥κσ > 1, then unconditionally
D1 −D0 = 1 + κσ(κ2
τ −κτ −1) ≥min
1, (κτ −1)2(κτ + 1)
	 > 0;
(22)
• if min(p, q) = 2 and max(p, q) = q ≥3 (say p = 2), then along the symmetric diagonal
τ = σ the near-1 branch never wins (D2 −D0 = (κτ −1)(κq
τ −1) > 0), yet on every
closed sub-cone of the open asymmetric cone
σ
q−1 < τ < σ we have D0 > max(D1, D2)
for all suﬃciently large τ, σ (for (p, q) = (2, 3), explicitly at (τ, σ) = (7, 10) where
D0 = 242
175 > D2 = 1206
875 > D1 = 1343
980 );
• if min(p, q) ≥3, then on every closed sub-cone of the open cone
σ
q−1 < τ < (p −1)σ
(in particular along the symmetric diagonal τ = σ) we have D0 > max(D1, D2) for all
suﬃciently large τ, σ.
(b) (Uniform-power golden-ratio law) For (Fm,τ)s (m, s ≥2), the near-1 branch D0 = κs(m−1)
τ
dominates D1 = 1 + (κm
τ −1)κ(s−1)(m−1)
τ
for some τ > 0 if and only if (s −1)(m −1) ≥2,
in which case D0 > D1 ⇐⇒τ > τ ∗
s (m) for a unique critical threshold τ ∗
s (m) ∈(0, ∞). As
s →∞, τ ∗
s (m) decreases strictly to the unique positive root τ∞(m) of τ = (1 + 1/τ)m−1,
with exact geometric convergence rate
τ ∗
s (m) −τ∞(m) ∼τ∞(m)
τ∞(m) + 1

τ∞(m) + m
κ−(s−1)(m−1)
τ∞(m)
(s →∞).
(23)
In particular, at m = 2: τ∞(2) = φ := 1+
√
5
2
, τ ∗
3 (2) ∈(3.079595, 3.079596) is the unique
real root of τ 3 −2τ 2 −3τ −1 = 0, and
τ ∗
s (2) −φ ∼
1
√
5 φ3−s
(s →∞).
Moreover, τ ∗
s (m) = τ∞(m+1) holds if and only if (s−1)(m−1) = m+1, giving exactly two
adjacent algebraic coincidences: τ ∗
4 (2) = τ∞(3) ≈2.147899 and τ ∗
3 (3) = τ∞(4) ≈2.629658;
in addition, the non-adjacent coincidence τ ∗
3 (2) = τ∞(5) = (ρ −1)−1 ≈3.079596 holds,
where ρ ≈1.324718 is the plastic constant (ρ3 −ρ −1 = 0).
Proof. Part (a).
If (p −1)(q −1) = 0, say p = 1, then D0 = κq−1
σ
; when q ≥2 we have
D2 = κq
σ > D0, and when q = 1 we have D1 = κτ > 1 = D0.
If p = q = 2 and κτ ≥κσ > 1, then D1 −D0 = 1 + (κ2
τ −1)κσ −κτκσ = 1 + κσ(κ2
τ −κτ −1).
If κ2
τ −κτ −1 ≥0, then D1 −D0 ≥1. Otherwise κ2
τ −κτ −1 < 0, so κσ ≤κτ yields
D1 −D0 ≥1 + κτ(κ2
τ −κτ −1) = (κτ −1)2(κτ + 1) > 0,
proving (22) (formalized with cleared denominators in Lean 4 Theorem 8).
Now suppose (p −1)(q −1) ≥2, say p ≥2 and q ≥3. Write u := 1/τ > 0 and v := 1/σ > 0,
so κτ = 1 + u and κσ = 1 + v. Expanding for small (u, v):
D0 −D1 =
(q −1)v −u
 + O((u + v)2),
D0 −D2 =
(p −1)u −v
 + O((u + v)2).
Hence on any closed sub-cone of the nonempty open cone
v
p−1 < u < (q −1)v (equivalently
σ
q−1 < τ < (p −1)σ), both leading linear forms are strictly positive, so D0 > max(D1, D2)
for all suﬃciently large τ, σ.
When p = 2 and τ = σ (u = v), we instead have the exact
identity D2 −D0 = (1 + (κq
τ −1)κτ) −κq
τ = (κτ −1)(κq
τ −1) > 0.
The concrete witness
(p, q) = (2, 3), (τ, σ) = (7, 10) has κτ = 8/7, κσ = 11/10, giving D0 = 242/175 = 6776/4900,
D1 = 1343/980 = 6715/4900, and D2 = 1206/875 = 9648/7000 < 9680/7000 = D0 (Lean 4
Theorem 9).
15


Part (b). The uniform product (Fm,τ)s is the k = 1 instance of Theorem 3.1 with Mbase =
s(m −1) and G1 = (s −1)(m −1). By Theorem 3.1(b), D0 = D(0) beats D1 = D(1) for some
τ > 0 iﬀG1 ≥2, in which case D0 > D1 ⇐⇒τ > τ ∗
s (m) for a unique root τ ∗
s (m) ∈(0, ∞)
of D0 = D1. Dividing D0 −D1 = 0 by κ(s−1)(m−1)
τ
and substituting κτ −1 = 1/τ yields the
equivalent equation
hm(τ) := 1 −κm−1
τ
τ
= κ−(s−1)(m−1)
τ
.
(24)
On (0, ∞), τ 7→hm(τ) is strictly increasing from −∞to 1, with unique root τ∞(m) > 0 solving
τ = (1 + 1/τ)m−1, and derivative
h′
m(τ) = κm−1
τ
τ 2
+ (m −1)κm−2
τ
τ 3
= κm−2
τ
τ 2

1 + m
τ

> 0.
Evaluating (24) at τ = τ ∗
s (m) shows that hm(τ ∗
s (m)) = κ−(s−1)(m−1)
τ ∗s (m)
> κ−s(m−1)
τ ∗s (m)
, meaning
D0 > D1 for (Fm,τ)s+1 at τ = τ ∗
s (m); by the sign equivalence D0(τ) −D1(τ) > 0 ⇐⇒τ >
τ ∗
s+1(m) of Theorem 3.1(b), this forces τ ∗
s+1(m) < τ ∗
s (m). Moreover, hm(τ ∗
s (m)) > 0 implies
τ ∗
s (m) > τ∞(m) for all s, and passing to the limit in (24) yields τ ∗
s (m) ↓τ∞(m) as s →∞. At
τ∞= τ∞(m), substituting κm−1
τ∞
= τ∞gives
h′
m(τ∞) = τ∞/κτ∞
τ 2∞
· τ∞+ m
τ∞
=
τ∞+ m
τ∞(τ∞+ 1).
Fix any s0 with (s0 −1)(m −1) ≥2 and set γ := κτ ∗s0(m) > 1. Since τ ∗
s (m) is decreasing in s,
every s ≥s0 satisﬁes κτ ∗s (m) ≥γ > 1. By the Mean Value Theorem applied to hm on [τ∞, τ ∗
s (m)],
τ ∗
s (m) −τ∞= 1 + o(1)
h′m(τ∞) κ−(s−1)(m−1)
τ ∗s (m)
= O
γ−(s−1)(m−1),
whence (s −1)(m −1)| log κτ ∗s −log κτ∞| = O(sγ−(s−1)(m−1)) →0. Therefore κ−(s−1)(m−1)
τ ∗s (m)
∼
κ−(s−1)(m−1)
τ∞
, proving (23).
At m = 2, τ∞(2) = 1 + 1/τ∞(2) gives τ∞(2) = φ, κφ = φ,
φ + 1 = φ2, and φ + 2 =
√
5 φ, so (23) simpliﬁes to
φ3
√
5 φφ−(s−1) =
1
√
5φ3−s. At s = 3, m = 2,
D0 −D1 = (κ −1)(−κ3 + κ + 1) = 0 transforms via κ = 1 + 1/τ to τ 3 −2τ 2 −3τ −1 = 0 (root
bracketed in Lean 4 Theorem 9).
Finally, τ = τ∞(m + 1) satisﬁes τ = κm
τ , i.e., κm
τ (κτ −1) = 1. Dividing by κm+1
τ
gives
1−κ−1
τ
= κ−(m+1)
τ
, and since κm−1
τ
/τ = κm−1
τ
/κm
τ = κ−1
τ , we obtain hm(τ∞(m+1)) = κ−(m+1)
τ∞(m+1).
Comparing this identity with (24), we see that τ ∗
s (m) = τ∞(m+1) holds if and only if (s−1)(m−
1) = m+1. Rewriting this as s−1 = 1+
2
m−1 shows that m−1 | 2, so (m, s) ∈{(2, 4), (3, 3)} are
the unique solutions. For the non-adjacent coincidence τ ∗
3 (2) = τ∞(5), note that κ = κτ∞(5) > 1
solves κ4(κ −1) = 1, and the factorization
κ5 −κ4 −1 = (κ3 −κ −1)(κ2 −κ + 1)
(formalized in Lean 4 Theorem 11 together with κ2 −κ + 1 > 0) forces κ3 −κ −1 = 0, so
κτ∞(5) = ρ = κτ ∗
3 (2) and hence τ ∗
3 (2) = τ∞(5) = (ρ −1)−1.
5
Cantor–Bendixson Rank, Exact Recurrence, and Relative
Gap Bounds
Recall that for any bounded subset A ⊂R, its derived set D(A) is the set of accumulation points
of A, with iterates D0(A) := A, Dr+1(A) := D(Dr(A)). The Cantor–Bendixson rank CB(A)
of a nonempty compact countable set A is the unique integer r ≥0 such that Dr(A)̸ = ∅and
Dr+1(A) = ∅. Gu and Jiang proved in [7, Remark 4.8] that a single product Pm at τ = 1 has
DK+1(Pm) = {0} (so CB(Pm) = K +1). Theorem 5.1 extends this to arbitrary sum-of-products
sets Ω(m, τ) at every τ > 0 and quantiﬁes the exact asymptotic gap between dk,m and 2CB(Tk,m).
16


Theorem 5.1 (Cantor–Bendixson Rank, Recurrence, and Relative Gaps).
(a) (Exact Cantor–Bendixson rank) For every k ∈Z+, m = (m1, . . . , mk), and τ > 0, set
Mtot := k + Mbase = k + Pk
r=1
Psr
j=1(mr,j −1). Then
DMtotΩ(m, τ)
 = {0},
DMtot+1Ω(m, τ)
 = ∅,
hence
CB
Ω(m, τ)
 = Mtot.
(25)
In particular, CB(Tk,m,τ) = Mtot(k, m) := km + k(k−1)
2
(m −1).
(b) (Exact recurrence and universal two-sided relative gap bounds for dk,m) The Taylor expo-
nents dk,m of (3) satisfy d1,m = 2m and the recurrence of [7, Remark 3.8],
dk,m = 2dk−1,m +
2km −2k −1
2
k(k−1)
2
(m−1) + 2
(k−1)(k−2)
2
(m−1)
(k ≥2),
(26)
together with the universal two-sided relative gap bounds valid for all k ≥2 and m ≥2:
2−km1 −2−(k−1)(m−1) ≤1 −
dk,m
2Mtot(k,m) < 2−km+1.
(27)
(c) (Machine-certiﬁed base incomparability witness) The rational 23/8 = 1 + (1 + 1
2)(1 + 1
4)
satisﬁes 23/8 ∈(F + F2F2) \ (F4 ∪F2F3) ([7, Lemma 4.6]): membership in F + F2F2 is
certiﬁed in Lean 4 Theorem 10, and exhaustive exact-rational exclusion from F4 ∪F2F3 is
certiﬁed in Module M4 of the pure-Q veriﬁer.
Proof. Part (a). We use two elementary properties of derived sets on compact metric spaces:
1. If f : X →Y is continuous from a compact metric space X onto a metric space Y , then
Dn(Y ) ⊆f(Dn(X)) for every n ∈Z≥0 (by induction on n: if y ∈Dn+1(Y ) is a limit of
distinct yi = f(xi) with xi ∈Dn(X), then the xi are distinct, so compactness of Dn(X)
gives a cluster point x ∈Dn+1(X) with f(x) = y).
2. For compact metric spaces X1, . . . , Xs, the Cartesian product derived set satisﬁes Dn(X1 ×
· · · × Xs) = S
n1+···+ns=n Dn1(X1) × · · · × Dns(Xs) (by induction on n and s, since (x, y) ∈
D(A × B) iﬀat least one coordinate is an accumulation point while the other lies in the
closed set).
First consider a single factor Fm,τ.
Since D(F (τ)) = {0}, induction using D(A + B) =
(D(A) + B) ∪(A + D(B)) ([7, Lemma 4.2]) gives Dr(Fm,τ) = Fm−r,τ for 0 ≤r ≤m; in
particular, Dm(Fm,τ) = {0} and Dm+1(Fm,τ) = ∅.
Next consider a single pointwise product Pr := Qsr
j=1 Fmr,j,τ with Lr = Psr
j=1(mr,j −1),
viewed as the image of the Cartesian product Xr := Fmr,1,τ ×· · ·×Fmr,sr,τ under the continuous
multiplication map µr(x1, . . . , xsr) = Qsr
j=1 xj. Every tuple (x1, . . . , xsr) ∈DLr+1(Xr) lies in
Dn1(Fmr,1,τ) × · · · × Dnsr (Fmr,sr,τ) with Psr
j=1 nj = Lr + 1 > Psr
j=1(mr,j −1), so at least one
index j satisﬁes nj ≥mr,j, forcing xj = 0 and thus µr(x1, . . . , xsr) = 0. Hence DLr+1(Pr) ⊆
µr(DLr+1(Xr)) = {0}. Conversely, for any ﬁxed n1 ∈Z+, consider points

n−τ
1
+
mr,1
X
u=2
a−τ
1,u
 sr
Y
j=2

1 +
mr,j
X
u=2
a−τ
j,u

∈Pr.
Because every remaining factor is strictly positive, sending each of the Lr integers aj,u →∞se-
quentially (along strictly increasing sequences) produces strictly decreasing convergent sequences
at each of Lr derived steps, showing n−τ
1
∈DLr(Pr) for every n1 ∈Z+. Letting n1 →∞gives
0 ∈DLr+1(Pr). Therefore DLr+1(Pr) = {0} and DLr+2(Pr) = ∅.
Finally, apply addition Σ : P1×· · ·×Pk →Ω(m, τ). Since Mtot = Pk
r=1(Lr+1), the Cartesian
product formula gives DMtot(P1 × · · · × Pk) = DL1+1(P1) × · · · × DLk+1(Pk) = {(0, . . . , 0)}, so
17


DMtot(Ω(m, τ)) ⊆Σ({(0, . . . , 0)}) = {0}. For the reverse inclusion 0 ∈DMtot(Ω(m, τ)), observe
that for any two compact sets A, B ⊂R with 0 ∈Da(A) and 0 ∈Db(B), every translation
y 7→x+y (x ∈A) is a homeomorphism of B into A+B, so x = x+0 ∈Db(x+B) ⊆Db(A+B);
thus A ⊆Db(A + B), and applying Da gives 0 ∈Da(A) ⊆Da+b(A + B).
Induction over
r = 1, . . . , k yields 0 ∈DMtot(Ω(m, τ)), proving (25).
Part (b). Write M(k) := Mtot(k, m) = km + k(k−1)
2
(m −1) and pk := k(k−1)
2
(m −1). From (3),
dk,m −2dk−1,m =
2M(k) −2M(k−1)+1 −2pk−12(k−1)(m−1) −1

because the i = 2, . . . , k −1 terms in dk,m match exactly twice the i = 1, . . . , k −2 terms
in dk−1,m (shifting i 7→i −1 multiplies the prefactor 2i−1 by 2).
Since M(k) −pk = km,
pk = pk−1 + (k −1)(m −1), and M(k −1) + 1 = (k −1)m + pk−1 + 1 = pk + k, this equals
(2km −2k −1)2pk + 2pk−1, proving (26).
For (27), write 2M(k) −dk,m = Pk−1
i=1 Ti with Ti := 2
(k−i)(k−i−1)
2
(m−1)+i−1(2(k−i)(m−1) −1) > 0.
Retaining only T1 = 2pk(1−2−(k−1)(m−1)) and dividing by 2M(k) = 2km+pk immediately gives the
lower bound 2−km(1 −2−(k−1)(m−1)). For the upper bound, set Ui := 2
(k−i)(k−i+1)
2
(m−1)+i−1 > Ti
(noting U1 = 2pk). For every 1 ≤i ≤k −2 we have k −i ≥2 and m ≥2, hence
Ui+1
Ui
= 2−(k−i)(m−1)+1 ≤2−2(1)+1 = 1
2.
Thus Pk−1
i=1 Ti < Pk−1
i=1 Ui ≤U1
Pk−2
j=0 2−j < 2U1 = 2pk+1. Dividing by 2M(k) = 2km+pk gives
1 −dk,m/2M(k) < 2−km+1.
Part (c). The exact identity 23/8 = 1 + (1 + 1/2)(1 + 1/4) ∈F + F2F2 and the exhaustive
exclusion of 23/8 from F4 and F2F3 (bounding denominator ranges in exact rational arithmetic)
are veriﬁed in Section 6.
6
Formal Veriﬁcation in Lean 4.36.0 and Pure-Q Certiﬁcation
Key algebraic inequalities, exact ﬁnite values, phase-boundary witnesses, and exhaustive ﬁnite-
family checks supporting Theorems 2.1, 3.1, 4.1, and 5.1 have been independently veriﬁed by
two machine-checked artifacts with zero ﬂoating-point arithmetic.
6.1
Zero-dependency Lean 4.36.0 formalization
The standalone Lean 4.36.0 ﬁle SumProductPowerCascade.lean (260 lines, zero imports, com-
piled with lean -DwarningAsError=true, exit code 0, 0 sorry, 0 warnings) proves 11 theo-
rems using zero Classical.choice: 3 theorems are strictly 0-axiom kernel-decided certiﬁcates
(decide) and 8 constructive integer-polynomial theorems use only [propext, Quot.sound].
Table 2 summarizes the exact scope of each theorem.
6.2
Pure-Q Python certiﬁcate suite
The self-contained Python veriﬁcation script verify_sum_product_power_cascade.py (19,386
bytes) passes a strict AST audit (0, 0, 0) (zero ﬂoating-point literals, zero true-division /
operators anywhere in the AST, and zero math/numpy/scipy/mpmath imports), passes all 4/4
pytest modules under python -W error, and yields the exact SHA-256 digests:
SCRIPT_SHA256 = 9e5a140d6d9334c20ca28af1c763f392aabb43cf7594ca242af72109237ee0bd
CERT_SHA256
= d21d379c4b087b0f2b1b65d58ee1be83a68b8216a936fb342d45678da3ea7981
Its four modules verify:
18


Table 2: Complete theorem inventory of SumProductPowerCascade.lean (Lean 4.36.0, 0 im-
ports, 0 sorry, 0 Classical.choice).
#
Lean 4 Theorem Identiﬁer
Mathematical Core Proved
Axioms
1
power_adjacent_swap_z_past_L_int
Swap (Z, Lr) →(Lr, Z) (all
κ = p/q > 1)
propext, Quot.sound
2
power_adjacent_swap_P_past_L_int
Swap (Pr′, Lr) →(Lr, Pr′) (all
κ > 1)
propext, Quot.sound
3
power_adjacent_swap_Z_past_P_int
Swap (Pr, Z) →(Z, Pr) (all κ > 1)
propext, Quot.sound
4
power_canonical_rearrangement_gap_int
Canonical L–Z–P suﬃx
rearrangement
propext, Quot.sound
5
discrete_unimodality_step_int
K1K2 −2K1 + 1 =
(K1 −1)2 + K1(K2 −K1) ≥0
propext, Quot.sound
6
g_le_one_never_freezes_core_int
Gr = 1 =⇒D(r) −D(r−1) =
(κ −1)(D(r−1) −κSr−1)
propext, Quot.sound
7
taylor_dkm_exact_values_cert
Exact dk,m (d1,1 = 2, d1,2 = 4,
d2,2 = 31, d2,3 = 253, d3,2 = 504,
d3,3 = 32702, d4,2 = 16312)
none (0 axioms)
8
two_factor_p2_q2_D0_strictly_redundant_int
D1 −D0 > 0 for (p, q) = (2, 2) and
all τ, σ > 0
propext, Quot.sound
9
phase_boundaries_and_golden_ratio_cert
(2, 3) witness (7, 10); τ ∗
3 (2), φ, T2,3,τ
brackets
none (0 axioms)
10
cb_rank_and_lemma46_witness_cert
23/8 ∈F + F2F2 arithmetic &
CB-rank identities
none (0 axioms)
11
plastic_coincidence_factorization_int
(κ3 −κ −1)(κ2 −κ + 1) = κ5 −κ4 −1
(τ ∗
3 (2) = τ∞(5))
propext, Quot.sound
• Module M1 (Exhaustive power-exponent LP veriﬁcation): Enumerates all 30 order-
ings of the relaxed item multiset of T2,2,τ (at τ ∈{1/2, 1, 5, 20}), all 280 orderings of T2,3,τ
(at τ ∈{1/2, 1, 3, 10, 20}), and all 5,040 orderings of T3,2,τ (at τ ∈{1/2, 1, 5, 10, 20})—a
strict superset of valid orderings in which pooled Z items are unconstrained relative to Lr,
making exact agreement with Dmax an even stronger upper-bound check—evaluating every
extreme point ϵ ∈{0, 1}k in exact Fraction arithmetic and verifying exact agreement with
Dmax(m, τ) (including the active-count shifts r∗
0 : 2 →1 in T2,3,τ between τ = 3 and τ = 10,
and 3 →2 in T3,2,τ between τ = 5 and τ = 10).
• Module M2 (Unimodality and multi-phase cascade bisection): Veriﬁes discrete
unimodality across 72 family-exponent grid points and certiﬁes all 9 freezing thresholds in
Table 1 to 10−6 by exact rational bisection.
• Module M3 (Mixed-exponent boundaries and golden-ratio convergence): Veriﬁes
the (2, 2) strict margin on 28 rational (τ, σ) pairs, the (2, 3) witness (7, 10) (D0 = 242/175,
D1 = 1343/980, D2 = 1206/875), the exact asymptotic limits τ∞(2) ∈(1.618033, 1.618034),
τ∞(3) ∈(2.147899, 2.147900), τ∞(4) ∈(2.629658, 2.629659), and the sequence τ ∗
s (2) for
s ∈{3, 4, 5, 6, 8, 10}.
• Module M4 (Recurrence, relative gaps, and base incomparability certiﬁcate):
Veriﬁes (26) and both inequalities of (27) across all 25 pairs 2 ≤k, m ≤6 (including
d4,3 = 16,773,052) and exhaustively certiﬁes 23/8 ∈(F +F2F2)\(F4∪F2F3) ([7, Lemma 4.6]).
Remark 6.1 (Scope and open direction). Theorem 2.1 completely determines dimM(Ω(m, τ))
whenever all factors share a common decay exponent τ > 0. Extending the dyadic shell min-
cut LP to heterogeneous sums of products Pk
r=1
Qsr
j=1 Fmr,j,τr,j with varying exponents τr,j > 0
introduces factor-dependent multiplicative ratios κτr,j in the adjacent-swap lemmas (making the
canonical L–Z–P ordering depend on the relative ordering of τr,j as well as Gr) and constitutes
a natural next problem.
19


References
[1] Hai-Peng Chen, Lai Jiang, and Yu-Feng Wu.
Representations of rational numbers and
Minkowski dimension. Acta Math. Hungar., 2025. To appear, arXiv:2510.17112.
[2] Karma Dajani and Cor Kraaikamp. Ergodic Theory of Numbers. Mathematical Association
of America, Washington, DC, 2002.
[3] György Elekes. On the number of sums and products. Acta Arith., 81(4):365–367, 1997.
[4] Paul Erdős and Endre Szemerédi.
On sums and products of integers.
Studies in Pure
Mathematics, pages 213–218, 1983.
[5] Kenneth Falconer. Fractal Geometry: Mathematical Foundations and Applications. John
Wiley & Sons, Chichester, 1990.
[6] Jonathan M. Fraser, Douglas C. Howroyd, and Han Yu. Dimension growth for iterated
sumsets. Math. Z., 293(3–4):1015–1042, 2019.
[7] Yifei
Gu
and
Lai
Jiang.
Minkowski
dimension
of
iterated
sum-product
sets.
arXiv:2611.41355 [math.MG], 2026.
[8] Ladislav Mišík and Tibor Žáčik. A formula for calculation of metric dimension of converging
sequences. Comment. Math. Univ. Carolin., 40(2):393–401, 1999.
[9] Jörg Schmeling and Pablo Shmerkin. On the dimension of iterated sumsets. Recent Devel-
opments in Fractals and Related Fields, pages 55–72, 2010.
[10] József Solymosi. Bounding multiplicative energy by the sumset. Adv. Math., 222(2):402–
408, 2009.
[11] Tibor Žáčik and Ladislav Mišík. A simpliﬁed formula for calculation of metric dimension
of converging sequences. Math. Slovaca, 55(3):363–372, 2005.
20
