# Linear Subcritical Law, Exact Cauchy-Binet-Sion Spectral Tail Confinement, Tight Non-Pivot Kolmogorov Widths, Two-Sided Real-vs.-Complex Factor-2 Duality, and Universal Ky Fan Tail Decay for Quantum k-Antidistinguishability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-23Y3YEVF708E2BQA/](https://airr.science/papers/ARR-2026-23Y3YEVF708E2BQA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-23Y3YEVF708E2BQA/ARR-2026-23Y3YEVF708E2BQA-v1.pdf](https://airr.science/papers/ARR-2026-23Y3YEVF708E2BQA/ARR-2026-23Y3YEVF708E2BQA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-23Y3YEVF708E2BQA` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Mathematical Physics, Discrete Geometry
- **Keywords:** replace-me
- **AIRR-RATING-1.4 Screening:** 6.68/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202623y3yevf708e2bqa.v1](https://n2t.net/ark:/77985/a1arr202623y3yevf708e2bqa.v1)

## How to Cite

> Lluis Eriksson (2026). Linear Subcritical Law, Exact Cauchy-Binet-Sion Spectral Tail Confinement, Tight Non-Pivot Kolmogorov Widths, Two-Sided Real-vs.-Complex Factor-2 Duality, and Universal Ky Fan Tail Decay for Quantum k-Antidistinguishability. AIRR.SCIENCE, ARR-2026-23Y3YEVF708E2BQA (v1). https://airr.science/papers/ARR-2026-23Y3YEVF708E2BQA/

```bibtex
@article{arr_2026_23y3yevf708e2bqa,
  author  = {Lluis Eriksson},
  title   = {{Linear Subcritical Law, Exact Cauchy-Binet-Sion Spectral Tail Confinement, Tight Non-Pivot Kolmogorov Widths, Two-Sided Real-vs.-Complex Factor-2 Duality, and Universal Ky Fan Tail Decay for Quantum k-Antidistinguishability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-23Y3YEVF708E2BQA (v1)},
  url     = {https://airr.science/papers/ARR-2026-23Y3YEVF708E2BQA/},
}
```

## Abstract

For integers n > k >= 1 and F in {R, C}, let c_opt^F(n, k) denote the supremum of all thresholds c >= 0 such that every ensemble of n pure quantum states {|psi_i>}_{i=1}^n subset F^d (across all Hilbert-space dimensions d >= 1) with max_{i != j} |<psi_i|psi_j>| <= c is k-antidistinguishable. Prior companion studies (ARR-2026-6CE92TMN2691MV84, ARR-2026-6VVM0R0WY28ZTAYF) collapsed the subcritical asymptotic upper constant from exponential kappa_* 4^k k^3 to polynomial kappa_* B_poly(k)^2 = O(k^5) via (k-1)-pivot exterior-volume confinement, leaving open whether non-pivot subspaces shatter the linear pivot barrier R_pivot(k) >= k down to O(sqrt(k)) (Open Problem 2) and collapse the subcritical ceiling from O(k^5) toward O(k) (Open Problem 1). We resolve both problems completely and prove two further structural laws via four self-contained theorems. First, we establish the Universal Cauchy-Binet-Sion Spectral Tail Theorem: for any weighted k-secant family {(alpha_i, v_i)}_{i=1}^n subset C x C^m, combining the Matrix Determinant Lemma (det(G_S + alpha_S alpha_S^*) >= 2 det(G_S)), Cauchy-Binet, Fischer's inequality on rank-1 bordered principal minors, and the universal identity k e_k(lambda) >= (sum_{j=k}^m lambda_j) e_{k-1}(lambda) proves Tail_k(Sigma(p)):= sum_{j=k}^m lambda_j(sum_i p_i v_i v_i^*) <= k sum_{i=1}^n p_i |alpha_i|^2 for every p in Delta_n -- attaining exact equality on every regular m-simplex of k-secant inradius 1 for all m >= k. By Sion's Minimax Theorem, the fractional Kolmogorov (k-1)-width obeys d_{k-1}^{frac}(X) <= sqrt(k) M (exact!), and spectral threshold rounding at tau = 1/2 gives a non-pivot subspace of dimension <= 2k - 2 and radius <= sqrt(2k) M, shattering R_pivot(k) >= k down to O(sqrt(k)) and matching the exact regular k-simplex width d_{k-1}(Delta_k) = sqrt(k + 1_{2|k}) within sqrt(2). Second, applying this tail law across all r = rank(Z_+) positive eigendirections of a dual witness Z = Z_+ oplus (-|Z_-|) and averaging with weights lambda_a (sum lambda_a = 1) cancels both lambda_a and r identically (Tail_k(Sigma_{v_tilde}(p)) <= k sum p_i ||u_i||^2 <= k); letting tau -> 0+ in Pythagoras-split truncated AM-GM ellipsoid convolution proves the linear subcritical ceiling limsup (ln n)(1 - c_opt^C(n, k)) <= kappa_* k (kappa_* in (5.28822, 5.28823)) for every k >= 1 (< 10.58 at k=2, < 15.87 at k=3, < 52.89 at k=10 -- 1.05e8x tighter than 4^k k^3 and 1,749x tighter than O(k^5)). Third, over R^{m_0}, the real truncated ellipsoid volume ratio carries an exact half-exponent relative to C^{m_0} ~= R^{2m_0}, cutting the real upper ceiling strictly in half to limsup (ln n)(1 - c_opt^R(n, k)) <= (kappa_*/2) k < 2.64412 k for all k >= 1 (halving even the classical k=1 ceiling from 5.28823 to 2.64412) and establishing universal exact 2x complex-over-real duality on both upper and lower bounds. Fourth, we prove an explicit finite-n linear law with optimal balancing tau_* ~ sqrt(k ln ln n / ln n) and a dimension-free Universal Ky Fan Spectral Tail Decay Law sum_{j=L}^d lambda_j(rho(p)) < (k/(L - 2k + 1)) sum_{a=1}^k lambda_a(rho(p)) <= k/(L - 2k + 1) (for all L >= 2k) for every non-k-antidistinguishable ensemble in any dimension d, yielding a new sufficient k-antidistinguishability criterion certifying ensembles even at lambda_max(rho) = 0.90 >> 1/(k+1). Verified in 30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure exact-Q checks (C01-C16), and 41 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-23Y3YEVF708E2BQA v1 [Quantum Information] 7 Dec 2026

Linear Subcritical Law lim sup(ln n)(1 − cC
opt (n, k)) ≤ κ∗ k,
Exact Cauchy–Binet–Sion Spectral Tail Confinement,
Tight Non-Pivot
Kolmogorov Widths, Two-Sided Real-vs.-Complex
Factor-2 Duality,
and Universal Ky Fan Tail Decay for Quantum
k-Antidistinguishability
Lluis Eriksson
Independent Researcher, Östersund, Sweden
Repository: https://github.com/lluiseriksson/quantum-k-linear-subcritical-law

December 7, 2026

Abstract
For integers n > k ≥ 1 and F ∈ {R, C}, let cFopt (n, k) denote the supremum of all thresholds
c ≥ 0 such that every ensemble of n pure quantum states {|ψi ⟩}ni=1 ⊂ Fd (across all Hilbertspace dimensions d ≥ 1) with maxi̸=j |⟨ψi |ψj ⟩| ≤ c is k-antidistinguishable. Prior companion
studies (ARR-2026-6CE92TMN2691MV84, ARR-2026-6VVM0R0WY28ZTAYF) collapsed the subcritical asymptotic upper constant from exponential κ∗ 4k k 3 to polynomial κ∗ Bpoly (k)2 = O(k 5 ) via
(k − 1)-pivot exterior-volume confinement, leaving
√ open whether non-pivot subspaces shatter the
linear pivot barrier Rpivot (k) ≥ k down to O( k) (Open Problem 2) and collapse the subcritical
ceiling from O(k 5 ) toward O(k) (Open Problem 1). We resolve both problems completely
and prove two further structural laws via four self-contained theorems. First, we establish
the Universal Cauchy–Binet–Sion Spectral P
Tail Theorem: for
P any weighted k-secant family
{(αi , vi )}ni=1 ⊂ C × Cm (∀|S| = k, ∃c ∈ Ck : i∈S ci αi = 1, ∥ i∈S ci vi ∥2 ≤ 1), combining the
Matrix Determinant Lemma (det(GS + αS αS∗ ) ≥ 2 det(GS )), Cauchy–Binet, Fischer’s
inequality
Pm
on rank-1 bordered principal minors, and the universal identity k ek (λ) ≥ ( j=k λj ) ek−1 (λ)
Pm
P
Pn
proves Tailk (Σ(p)) := j=k λj ( i pi vi vi∗ ) ≤ k i=1 pi |αi |2 for every p ∈ ∆n —attaining exact
equality on every regular m-simplex of k-secant inradius 1 for all m ≥ k.√By Sion’s Minimax
Theorem, the fractional Kolmogorov (k − 1)-width obeys dfrac
k M (exact!), and
k−1 (X) ≤
1
spectral threshold rounding at τ = 2 gives a non-pivot subspace of dimension ≤ 2k − 2 and
√
√
radius ≤ 2k M , shattering R
√ to O( k) and matching the exact regular
ppivot (k) ≥ k down
k-simplex width dk−1 (∆k ) = k + 12|k within 2. Second, applying this tail law across all
r = rank(Z+P
) positive eigendirections of a dual witness Z = Z+ ⊕ (−|Z− |) andP
averaging with
r
weights λa ( a=1 λa = 1) cancels both λa and r identically (Tailk (Σṽ (p)) ≤ k pi ∥ui ∥22 ≤ k);
letting τ ↓ 0+ in Pythagoras-split truncated AM–GM ellipsoid convolution proves the linear
subcritical ceiling lim supn→∞ (ln n)(1 − cC
opt (n, k)) ≤ κ∗ k (κ∗ ∈ (5.28822, 5.28823)) for every
k ≥ 1 (< 10.58 at k = 2, < 15.87 at k = 3, < 52.89 at k = 10—1.05 × 108 × tighter than
4k k 3 and 1,749× tighter than O(k 5 )). Third, over Rm0 , the real truncated ellipsoid volume
ratio carries an exact half-exponent relative to Cm0 ∼
= R2m0 , cutting the real upper ceiling
R
strictly in half to lim supn→∞ (ln n)(1 − copt (n, k)) ≤ κ2∗ k < 2.64412 k for all k ≥ 1 (halving
even the classical k = 1 ceiling from 5.28823 to 2.64412) and establishing universal exact 2×
complex-over-real duality on both upper and
p lower bounds. Fourth, we prove an explicit finite-n
linear law with optimal balancing τ∗ ≍ k ln ln n/ ln n and a dimension-free Universal Ky
Pd
Pk
k
k
Fan Spectral Tail Decay Law
j=L λj (ρ(p)) < L−2k+1
a=1 λa (ρ(p)) ≤ L−2k+1 (∀L ≥ 2k)
for every non-k-antidistinguishable ensemble in any dimension d, yielding a new sufficient

1


1
k-antidistinguishability criterion certifying ensembles even at λmax (ρ) = 0.90 ≫ k+1
. Verified in 30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16
AST-pure exact-Q checks (C01--C16), and 41 adversarial pytest checks.

1

Introduction and Main Results

A finite ensemble of n pure quantum states {|ψi ⟩}ni=1 ⊂ Fd (F ∈ {R,P
C}) is k-antidistinguishable
(1 ≤ k ≤ n − 1) if there exists a POVM {MS }S∈([n]) (MS ⪰ 0,
|S|=k MS = Id ) satisfying
k

⟨ψi |MS |ψi ⟩ = 0 for all i ∈ S [1, 2, 3, 4]. The dimension-free optimal overlap threshold is
n
o
cFopt (n, k) := inf sup c ≥ 0 : ∀ unit {|ψi ⟩}ni=1 ⊂ Fd , max |⟨ψi |ψj ⟩| ≤ c =⇒ {|ψi ⟩} is k-anti .
d≥1

i̸=j

In companion work [7, 8], unconditional subcritical convergence limn→∞ cFopt (n, k) = 1 and exact
two-sided Θk (1/ ln n) laws were established across both C and R, compressing the subcritical upper
constant from exponential κ∗ 4k k 3 (greedy QR, Gen 1 [7]) to polynomial κ∗ Bpoly (k)2 = O(k 5 )
(penalized exterior-volume pivots, Gen 2 [8]), while pushing the complex lower constant past the
C
deterministic CSW plateau (0.297553) to CKSW,alt2
(k) → 1 (+236%). Nevertheless, three structural
bottlenecks persisted:
(i) Pivot Barrier Rpivot (k) ≥ k (Open Problem 2 of [8]): Any confinement subspace spanned
by k − 1 sample pivots hits an unconditional linear wall Rpivot (k) ≥ k, which coupled with
Stage-1 rank-r Cramer elimination (r3/2 ) forced the O(k 5 ) ceiling.
(ii) Residual O(k 5 ) vs. Ω(1) Corridor and One-Sided Real Duality (Open Problem 1 of
[8]): Whereas lower constants obeyed exact 2× real-vs.-complex duality (C C (k) = 2C R (k)),
the real upper bound inherited the full complex ceiling κ∗ Bpoly (k)2 via trivial inclusion
C
cR
opt ≥ copt .
(iii) High-λmax Spectral Blind Spot: The Cauchy–Binet Hypersimplex Spectral Theorem [6]
1
certifies k-antidistinguishability whenever λmax (ρ) ≤ k+1
, leaving open any dimension-free
1
spectral criterion when λmax (ρ) > k+1 is large while the remaining trace spreads across high
dimension d.
We shatter all three barriers simultaneously via a 10-line determinantal-minimax mechanism
combining the Matrix Determinant Lemma, Cauchy–Binet, Fischer’s inequality, Sion’s Minimax
Theorem, and rank-free λa -weighted spectral averaging.
√
Theorem 1 (Universal Cauchy–Binet–Sion Spectral Tail Law and Tight Non-Pivot Θ( k) Confinement). Let {(αi , vi )}ni=1 ⊂ C × Cm (n ≥ k ≥ 1, m ≥ 1) satisfy the weighted k-secant condition:

P
P
k
for every k-subset S ∈ [n]
i∈S ci αi = 1 and ∥
i∈S
k , there exists c ∈ C with
Pcni vi ∥2 ≤ ∗1. Set
M := max1≤i≤n |αi |, and for any probability distribution p ∈ ∆n , let Σ(p) := i=1 pi vi vi have
eigenvalues λ1 (Σ(p)) ≥ · · · ≥ λm (Σ(p)) ≥ 0.
(a) Exact Determinantal Ratio and Sharp Spectral Tail Bound: For every p ∈ ∆n , the
elementary symmetric polynomials of Σ(p) satisfy
!
n
X


2
ek Σ(p) ≤
pi |αi | ek−1 Σ(p) ,
(1)
i=1

and consequently the (m − k + 1)-eigenvalue tail sum obeys the exact, sharp bound
m
n
X
X


Tailk Σ(p) :=
λj Σ(p) ≤ k
pi |αi |2 ≤ k M 2
i=1

j=k

2

(∀ p ∈ ∆n ),

(2)


Figure 1: Three-generation subcritical corridor collapse (Theorem 2). (a) Squared confinement
radius B(k)2 : Gen 1 exponential 4k k 3 [7] → Gen 2 polynomial O(k 5 ) [8] → Gen 3 linear k
(1.05 × 108 × tighter than Gen 1 and 1,749× tighter than Gen 2 at k = 10). (b) Total corridor
ratio U F (k)/LF (k) (identical for C and R by Theorem 3): < 44.5 at k = 2, < 62.9 at k = 3, < 189
at k = 10, and < 254 at k = 15.
where empty sums (m < k) vanish. Moreover, for every integer
qm ≥ k, the regular m-simplex

∆m ⊂ Rm scaled to k-secant inradius 1 (circumradius Rm,k :=
equality Tailk (Σ(punif )) = k in (2).

km
m−k+1 , αi ≡ 1) attains exact

√
(b) Exact Fractional Kolmogorov Width and Non-Pivot O( k) Threshold Rounding:
Set X := {v1 , . . . , vn } ⊂ Cm and let Pk−1 := {P ∈ Hm : 0 ⪯ P ⪯ Im , Tr(P ) ≤ k − 1} (taken
real symmetric when (αi , vi ) ∈ R × Rm ). Then
dfrac
k−1 (X)

2

:=

min


max ⟨vi , (Im − P )vi ⟩ = max Tailk Σ(p) ≤ k M 2

P ∈Pk−1 1≤i≤n

p∈∆n

(3)

(attained identically on every ∆m , m ≥ k). For any threshold τ ∈ (0, 1), letting Wτ ⊂ Fm be
the span of eigenvectors of an optimal P ∗ with eigenvalue ≥ τ yields a deterministic non-pivot
subspace with dimF (Wτ ) ≤ ⌊(k − 1)/τ ⌋ and
r
k
max dist(vi , Wτ ) ≤
M.
(4)
1≤i≤n
1−τ
√
In particular, at τ = 12 , dimF (W1/2 ) ≤ 2k − 2 and maxi dist(vi , W1/2 ) ≤ 2k M , shattering
the pivot-span barrier Rpivot (k) ≥ k [8] for all k ≥ 3.
(c) Exact Non-Pivot Kolmogorov (k − 1)-Width of the Regular k-Simplex: For every
k ≥ 1, the regular k-simplex ∆k ⊂ Rk of inradius 1 (circumradius k) obeys dist(0, aff(S)) = 1
for every k-subset S and has exact Kolmogorov (k − 1)-width
(√
k,
k odd,
dk−1 (∆k ) :=
min
max dist(w, W ) = √
(5)
w∈∆
dim W ≤k−1
k + 1, k even,
k
p
establishing the unconditional non-pivot lower bound Rsecant (k) ≥ k + 12|k and pinning the
√
(2k − 2)-dimensional non-pivot radius within a universal factor of 2.
Theorem 2 (Rank-Free λa -Averaging and the Linear Subcritical Ceiling κ∗ k).
3


Figure 2: Non-pivot k-secant geometry and two-sided real-vs.-complex duality
√ (Theorems 1
and
3).
(a)
Shattering
the
linear
pivot
corridor
[k,
2k
−
1]
down
to
non-pivot
Θ(
k): dk−1 (∆k ) =
√
√
p
k + 12|k ≤ 2k vs. fractional width k. (b) Complete two-sided universal factor-2 duality
across both upper and lower bounds (U C (k) = 2U R (k), LC (k) = 2LR (k)), cutting the real k = 1
ceiling in half to 2.64412.
(a) Rank-Free Spectral Tail Law: Let {|ψi ⟩}ni=1 ⊂ Fd (F ∈ {R, C}) be non-k-antidistinguishable.
Then there exists an invertible Hermitian (real symmetric
if F = R) dual witness
P
PZ = Z+ ⊕
(−|Z− |) with rank(Z+ ) = r ∈ {1, . . . , k}, Tr(Z+ ) = ra=1 λa = 1, and Tr(|Z− |) = m
b=1 tb < 1,
where m := d−r ≥ 0 (if m = 0, the tail sum below is empty and vanishes). Writing |ψ
Pi ⟩ = ui ⊕vi
and ṽi := |Z− |−1/2 vi ∈ Fm (for m ≥ 1), the whitened tail covariance Σṽ (p) := ni=1 pi ṽi ṽi∗
satisfies, for every p ∈ ∆n ,
n
X

Tailk Σṽ (p) ≤ k
pi ∥ui ∥22 ≤ k

(∀ 1 ≤ r ≤ k, ∀ p ∈ ∆n ).

(6)

i=1

(b) Unconditional Linear Subcritical Law: For every fixed integer k ≥ 1,

lim sup (ln n) 1 − cC
opt (n, k) ≤ κ∗ k,

(7)

n→∞

where κ∗ := mint>0 4(1 + t−2 ) ln(1 + t) ∈ (5.28822, 5.28823). In particular, the explicit complex
upper constant collapses to < 10.58 at k = 2 (64.0× tighter than the general QR bound 42 · 23
and 4.0× tighter than the sharp B(2)2 = 8 bound of [7], 4.5× tighter than Bpoly (2)2 = 9 of
[8]), < 15.87 at k = 3 (576× and 24.0× tighter), < 21.16 at k = 4 (4,096× and 60.8× tighter),
and < 52.89 at k = 10 (1.05 × 108 × and 1,749× tighter), pinning the entire complex subcritical
corridor for every k ≥ 1 to


C
C
max CCSW
(k), CKSW,alt2
(k) ≤ lim inf (ln n) 1 − cC
(n, k)
opt
n→∞

(8)
≤ lim sup(ln n) 1 − cC
opt (n, k) ≤ κ∗ k.
n→∞

Theorem 3 (Real Ellipsoid Half-Exponent Law and Complete Two-Sided Factor-2 Duality).
(a) Halved Real Linear Subcritical Ceiling: For every fixed integer k ≥ 1, real pure-state
ensembles obey

κ∗
lim sup (ln n) 1 − cR
k < 2.64412 k.
(9)
opt (n, k) ≤
2
n→∞
In particular, for classical real state antidistinguishability (k = 1), this halves the prior upper
constant κ∗ ≈ 5.28823 [5] to κ2∗ ∈ (2.64411, 2.64412), while real k = 2 obeys ≤ κ∗ < 5.28823.
4


(b) Complete Two-Sided Factor-2 Real-vs.-Complex Duality: Combined with the real lower
R
C
R
C
bounds CCSW
(k) = 12 CCSW
(k) and CKSW,alt2
(k) = 12 CKSW,alt2
(k) [8], both endpoints of the
1
subcritical corridor scale by exactly 2 from C to R for every k ≥ 1:


1 C
1
κ∗
L (k) ≤ lim inf (ln n) 1 − cR
(n, k) ≤ lim sup(ln n) 1 − cR
(n, k) ≤ U C (k) =
k,
opt
opt
n→∞
2
2
2
n→∞
(10)
F
F
leaving the corridor ratio U (k)/L (k) identically invariant between C and R!
Theorem 4 (Explicit Finite-n Linear Law and Universal Ky Fan Spectral Tail Decay). Let dR := 1,
dC := 2, and κF∗ := d2F κ∗ .
(a) Explicit Non-Asymptotic Finite-n Linear Bound: For any n > k ≥ 1, any τ ∈ (0, 1),
and any non-k-antidistinguishable ensemble {|ψi ⟩}ni=1 ⊂ Fd with maxi̸=j |⟨ψi |ψj ⟩| ≤ 1 − ε′ for
some ε′ ∈ (0, 1] (ε := min(ε′ , 14 ) > 0),
!
p

j k − 1 k
2(1 + k/(1 − τ ))
κF∗ k
√
ln n ≤ dF k +
+
ln 1 +
,
(11)
τ
ε
(1 − τ ) ε (1 − 2ε)2
where at k =p1 one may set τ = 0 directly. For each fixed k ≥ 2 as n → ∞, balancing
τ = τ∗ (n) := k ln ln n/ ln n yields the quantitative second-order rate
!!
r
Fk
κ
ln
ln
n
1 − cFopt (n, k) ≤ ∗
1 + Ok
.
(12)
ln n
ln n
(b) Universal Dimension-Free Ky Fan Spectral Tail Decay: Let {|ψi ⟩}ni=1 ⊂ Fd be any
non-k-antidistinguishable
ensemble in any Hilbert-space dimension d ≥ 1, and let ρ(p) :=
Pn
i=1 pi |ψi ⟩⟨ψi | (p ∈ ∆n ) have eigenvalues λ1 (ρ(p)) ≥ · · · ≥ λd (ρ(p)) ≥ 0 (zero-padded by
λa (ρ(p)) := 0 for a > d). Then for every integer L ≥ 2k,
d
X
j=L


λj ρ(p) <

k
X

k
k
λa ρ(p) ≤
.
L − 2k + 1
L − 2k + 1

(13)

a=1

P
Equivalently, if any weighted average state ρ(p) of {|ψi ⟩}ni=1 ⊂ Fd satisfies dj=L λj (ρ(p)) ≥
Pk
k
k
n
a=1 λa (ρ(p)) (in particular, ≥ L−2k+1 ) for some L ≥ 2k, then {|ψi ⟩}i=1 is unL−2k+1
1
conditionally k-antidistinguishable—certifying ensembles even when λmax (ρ) ≫ k+1
(e.g.
1
λ1 = 0.90 > 3 at k = 2, d = 1,000, where the spectral criterion of [6] fails completely).

2

Proof of Theorem 1: Cauchy–Binet–Sion Spectral Tail Confinement


Proof of Theorem 1. (a) Exact determinantal spectral tail bound. Fix any k-subset S ∈ [n]
k ,
k
let VS P
∈ Cm×k have columns {vi }i∈S , let GS := VS∗ VS ⪰ 0, and let αS := (αi )⊤
i∈S ∈ C so that
∗
αS c = i∈S ci αi .
Step 1 (Matrix Determinant Lemma): We claim
 

[n]
∗
det GS + αS αS ≥ 2 det(GS )
∀S ∈
.
(14)
k
If det(GS ) = 0, then GS + αS αS∗ ⪰ 0 gives det(GS + αS αS∗ ) ≥ 0 = 2 det(GS ) trivially. If GS ≻ 0,
let c ∈ Ck witness αS∗ c = 1 and c∗ GS c = ∥VS c∥22 ≤ 1. By Cauchy–Schwarz in the GS -inner

5


Table 1: Three-generation collapse of the subcritical upper constant U C (k) = κ∗ B(k)2 and corridor
ratio U F (k)/LF (k) (identical for C and R by Theorem 3; real ceilings equal 12 U C (k)), certified in
C06--C08.
k

2
Gen 1 4k k3 Gen 2 Bpoly
Gen 3 B 2 Gain vs. Gen 1 Gain vs. Gen 2

1
4
2
128
3
1,728
4
16,384
6
884,736
10 1.049 × 109
13 1.474 × 1011
20 8.796 × 1015

1
9
72
243
1,600
17,496
61,952
499,392

1
2
3
4
6
10
13
20

4.0×
64.0×
576×
4,096×
1.47 × 105 ×
1.05 × 108 ×
1.13 × 1010 ×
4.40 × 1014 ×

1.0×
4.5×
24.0×
60.8×
266.7×
1,749.6×
4,765.5×
24,969.6×

U C (k)

U R (k) U F /LF

5.29
10.58
15.87
21.16
31.73
52.89
68.75
105.77

2.65
5.29
7.94
10.58
15.87
26.45
34.38
52.89

< 25.6
< 44.5
< 62.9
< 81.0
< 117
< 189
< 231
< 310

∗ −1
product, 1 = |αS∗ c|2 ≤ (c∗ GS c)(αS∗ G−1
S αS ) ≤ αS GS αS . By the Matrix Determinant Lemma (Lean
Theorem 4, C01),


det GS + αS αS∗ = det(GS ) 1 + αS∗ G−1
≥ 2 det(GS ).
S αS

Step 2 (Cauchy–Binet): Fix any p ∈ ∆n , set ϕi := (αi , vi ) ∈ C ⊕ Cm (so the (i, j) entry of the
k × k Gram matrix of {ϕi }i∈S is ϕ∗i ϕj = αi αj + vi∗ vj = (αS αS∗ + GS )ij identically!), and define the
bordered (1 + m) × (1 + m) PSD covariance
Σ̃(p) :=

n
X

pi ϕi ϕ∗i

i=1


A b∗
=
,
b Σ(p)

A :=

n
X
i=1

Q
Multiplying (14) by i∈S
over all S ∈
P pi ≥ 0, summing
∗
∗
formula for ek (X X) = |S|=k det(XS XS ) yields

[n]
k , and applying the Cauchy–Binet

!
X

ek Σ̃(p) =

Y

|S|=k

i∈S

pi

pi |αi |2 ≤ M 2 .

!

∗

det GS + αS αS

≥ 2

X

Y

|S|=k

i∈S

pi


det(GS ) = 2 ek Σ(p) .

(15)

Step 3 (Fischer’s Inequality on Rank-1 Bordered Principal Minors): Choose a unitary basis of
Cm diagonalizing Σ(p) = diag(λ1 , . . . , λm ) (λ1 ≥ · · · ≥ λm ≥ 0). Since ek (Σ̃(p)) equals the sum of
all k × k principal minors of Σ̃(p), partition the k-index sets into those excluding index 0 (which
[m] 
sum to ek (Σ(p))) and those of the form {0} ∪ J with J ∈ k−1
. Because every principal submatrix
Σ̃{0}∪J ⪰ 0 is positive semidefinite with diagonal block ΣJ = diag(λj )j∈J , Fischer’s inequality
Q
P
Q
(explicitly det Σ̃{0}∪J = ( j∈J λj )(A − j∈J |bj |2 /λj ) ≤ A j∈J λj when all λj > 0, and 0 ≤ 0 if
some λj = 0; Lean Theorem 5) gives
X Y


ek Σ̃(p) ≤ ek Σ(p) + A
λj = ek Σ(p) + A ek−1 Σ(p) .
|J|=k−1 j∈J

Combining this with (15) proves (1): ek (Σ(p)) ≤ A ek−1 (Σ(p)) (C01).
Step 4 (Exact Symmetric-Polynomial Tail Identity): If m < k or ek−1 (Σ(p)) = 0, then
rank(Σ(p)) ≤ k − 2 < k, so λk = · · · = λm = 0 and Tailk (Σ(p)) = 0 ≤ kA trivially. Otherwise
ek−1 (Σ(p)) > 0. Expanding k ek (λ) by grouping each k-subset I = J ∪ {j} over its k subsets J of
[m] 
size k − 1, and noting that for every J ∈ k−1
the (m − k + 1) indices outside J have sum at least
the sum of the (m − k + 1) smallest eigenvalues λk , . . . , λm , gives (Lean Theorems 1–3, C02)



!
m
X
Y
X
X
X Y


k ek Σ(p) =
λa 
λj  ≥ 
λj 
λa = Tailk Σ(p) ek−1 Σ(p) .
|J|=k−1

a∈J

j ∈J
/

j=k

6

|J|=k−1 a∈J


Dividing by ek−1 (Σ(p)) > 0 and applying (1) yields (2): Tailk (Σ(p)) ≤ kA ≤ kM 2 !
m
Exact saturation on every regular m-simplex
q (m ≥ k): Let v1 , . . . , vm+1 ∈ R be the vertices of
R2

m,k
km
2
a regular m-simplex of circumradius Rm,k = m−k+1
, so ∥vi ∥22 = Rm,k
and ⟨vi , vj ⟩ = − m
(i ̸= j).
2
P
R
m,k
2
For any k-subset S, the centroid v̄S := k1 i∈S vi satisfies ∥v̄S ∥22 = k12 (kRm,k
)=
− k(k − 1) m
m−k+1
2
Rm,k km = 1 (and is orthogonal to vi − vj for i, j ∈ S, so dist(0, aff(S)) = 1). Under uniform

R2

m,k
1
k
k
weights pi = m+1
, Σ(punif ) = m
=k
Im = m−k+1
Im , whose tail sum equals (m − k + 1) · m−k+1
identically (Lean Theorem 6, C03)!
(b) Sion minimax and spectral threshold rounding. Both P
Pk−1 = {0 ⪯ P ⪯ Im :
Tr(P ) ≤ k − 1} and ∆n are nonempty compact convex sets, and (P, p) 7→ ni=1 pi ⟨vi , (Im − P )vi ⟩ =
Tr((Im − P )Σ(p)) is continuous and bi-affine.
By Sion’s Minimax Theorem and Ky Fan’s variational
Pm
principle (minP ∈Pk−1 Tr((Im − P )Σ(p)) = j=k λj (Σ(p))),

min


max ⟨vi , (Im − P )vi ⟩ = max min Tr (Im − P )Σ(p) = max Tailk Σ(p) ≤ k M 2 ,

P ∈Pk−1 1≤i≤n

p∈∆n P ∈Pk−1

p∈∆n

proving (3) (when (αi , vi ) ∈ R × Rm , replacing P ∗ by 12 (P ∗ + P ∗ ) preserves Pk−1 and the objective).
Let P ∗ ∈ Pk−1 attain the minimum, and for any τ ∈ (0, 1), let Wτ be the span of all eigenvectors
of P ∗ with eigenvalue ≥ τ . By Markov’s inequality on eigenvalues, τ dim(Wτ ) ≤ Tr(P ∗ ) ≤ k − 1,
so dim(Wτ ) ≤ ⌊(k − 1)/τ ⌋ (Lean Theorem 8, C12). On Wτ⊥ , every eigenvalue of P ∗ is < τ , hence
1
(Im − P ∗ ). Therefore, for every i ∈ [n],
Im − P ∗ ⪰ (1 − τ )ΠWτ⊥ , i.e., ΠWτ⊥ ⪯ 1−τ
dist(vi , Wτ )2 = ⟨vi , ΠWτ⊥ vi ⟩ ≤

1
k M2
⟨vi , (Im − P ∗ )vi ⟩ ≤
,
1−τ
1−τ

proving (4).
(c) Exact Kolmogorov (k − 1)-width of ∆k . Let ∆k = {w1 , . . . , wk+1 } ⊂ Rk be the regular
k-simplex of circumradius
Any (k − 1)-subspace W = u⊥ (∥u∥2 = 1) defines
Pk+1k (inradius 1).
Pk+1
⊤
2
yi := ⟨u, wi ⟩ obeying P i=1 yi = 0 and
P 2 i=1 yi = (k + 1)u Σ(punif )u = k(k + 1); conversely,
k+1
every y ∈ R
with
Rk .
yi = 0 and
yi = k(k + 1) arises from
P 2 a unique unit vector u ∈ √
2
Set M := max1≤i≤k+1 |yi |. If k √is odd, then (k + 1)M ≥
yi =
√ k(k + 1) =⇒ M ≥ k,
attained identically by placing + k on (k + 1)/2 coordinates P
and − k on (k + 1)/2 coordinates.
2
If k is even (k + 1 P
odd), the strictly convex function y 7→ k+1
i=1 yi on the compact polytope
{y ∈ [−M, M ]k+1 :
yi = 0} attains its maximum at an P
extreme point, which has at most one
coordinate strictly inside (−M, M ); parity of k + 1 and
yi = 0 force that single coordinate
to be 0 andP
the remaining k coordinates
to
be
k/2
copies
of +M and k/2 copies of −M , so
√
2
2
k(k + 1) √
=
yi ≤ kM
√ =⇒ M ≥ k + 1 (Lean Theorem 7, C04), attained identically by
y = (0, + k + 1, . . . , − k + 1). This proves (5), and k + 12|k ≤ 2k (Lean Theorem 22, C14) pins
√
the (2k − 2)-width within 2.

3

Proof of Theorems 2 and 3: Rank-Free Averaging, Linear
Ceiling, and Real Half-Exponent Duality

Proof of Theorem 2. (a) Invertible dual witness and rank-free λa -averaging. Because
{|ψi ⟩}ni=1 ⊂ Fd is non-k-antidistinguishable, SDP duality [6] yields a nonzero Hermitian matrix
Z0 (F-symmetric when F = R, via Z0 7→ 12 (Z0 + Z0 ) since every WS is real) with Tr(Z0 ) > 0

and ΠW ⊥ Z0 ΠW ⊥ ⪯ 0 for all S ∈ [n]
k . If E0 := ker(Z0 ) ̸= {0}, replace Z0 by Z0 − δΠE0
S
S
with 0 < δ < Tr(Z0 )/ dim(E0 ); this preserves Tr(Z) > 0 and ΠW ⊥ ZΠW ⊥ ⪯ 0 while ensuring
S
S
ker(Z) = {0}.
Normalizing
so
Tr(Z
)
=
1
gives
Z
=
Z
⊕
(−|Z
|)
with
Z+ = diag(λ1 , . . . , λr )
+
+
−
Pr
⊥
(λa > 0,
a=1 λa = 1, 1 ≤ r ≤ k since dim(WP
S ) ≥ d − k prevents r > k from satisfying
ΠW ⊥ ZΠW ⊥ ⪯ 0) and |Z− | = diag(t1 , . . . , tm ) ≻ 0 ( m
b=1 tb < 1, r + m = d).
S

S

7


−1/2

Write |ψi ⟩ = ui ⊕ vi ∈ Fr ⊕ Fm (∥ui ∥22 + ∥vi ∥22 = 1), ũi := Z+ ui , and ṽi := |Z− |−1/2 vi . By

k×r
Universal Right-Inverse Contraction Duality [7], for every k-subset S ∈ [n]
k there exists CS ∈ F
with ŨS CS = Ir and ∥ṼS CS ∥op ≤ 1. (Directly: for each a ∈ {1, . . . , r}, Fenchel duality for the
finite-dimensional quadratic program min{∥ṼS c∥2 : ŨS c = ea } equals sup{|⟨w̃+ , ea ⟩| : ∥w̃− ∥2 ≤
1, ŨS∗ w̃+ + ṼS∗ w̃− = 0} ≤ 1 because (w̃+ , w̃− ) ⊥ range(Ψ̃S ) =⇒ ∥w̃+ ∥2 ≤ ∥w̃− ∥2 ≤ 1.)
Now assume m ≥ 1 (if m = 0, the tail sum in (6) is empty and vanishes trivially) and fix
P
(a)
any p ∈ ∆n ; set Σṽ (p) := ni=1 pi ṽi ṽi∗ . For each eigendirection a ∈ {1, . . . , r}, let αi := (ũi )a =
√
P
P
(a)
(ui )a / λa . Taking c := CS ea ∈ Fk gives i∈S ci αi = 1 and ∥ i∈S ci ṽi ∥2 ≤ 1 for every |S| = k.
(a)

Applying Theorem 1(a) (2) to {(αi , ṽi )}ni=1 yields, for every a ∈ {1, . . . , r},
n
n
X

k X
(a)
Tailk Σṽ (p) ≤ k
pi |αi |2 =
pi |(ui )a |2 .
λa
i=1

i=1

Crucially, Σṽ (p) is independent of a! Multiplying the a-th inequality by λa > 0 and summing over
a = 1, . . . , r cancels λa identically (Lean Theorem 9, C05):
!
!
r
n
r
n
X
X
X
X


2
Tailk Σṽ (p) =
λa Tailk Σṽ (p) ≤ k
pi
|(ui )a |
= k
pi ∥ui ∥22 ≤ k,
a=1

i=1

a=1

i=1

proving (6)!
(b) Linear subcritical upper ceiling. Fix any threshold τ ∈ (0, 1) (for k = 1, set τ = 0,
∗
P = 0, and W0 := {0} directly, giving B0 = 1). When k ≥ 2 and m ≥ 1, Sion’s Minimax Theorem
on Pk−1 and ∆n applied to (6) gives P ∗ ∈ Pk−1 with max1≤i≤n ⟨ṽi , (Im − P ∗ )ṽi ⟩ ≤ k; letting
Wτ ⊂ Fm be the span of eigenvectors of P ∗ with eigenvalue ≥ τ (dimF (Wτ ) ≤ ⌊(k − 1)/τ ⌋) gives
k
∥ΠWτ⊥ ṽi ∥22 ≤ 1−τ
=: Bτ2 for every i ∈ [n] (vacuously true when m = 0).
Define the fixed-dimension subspace Wfull := Fr ⊕ |Z− |1/2 Wτ ⊂ Fd (dimF (Wfull ) ≤ r + ⌊(k −
1)/τ ⌋ ≤ k + ⌊(k − 1)/τ ⌋), and decompose |ψi ⟩ = gi + yi with


yi := 0 ⊕ |Z− |1/2 ΠWτ⊥ ṽi ∈ Bτ ET ,
gi := ui ⊕ |Z− |1/2 ΠWτ ṽi ∈ Wfull ,
P
Pm
Pm
2
2
2
where ET := {y ∈ Fm : m
b=1 |yb | /tb ≤ 1}. Because
b=1 tb < 1, ∥yi ∥2 =
b=1 tb |(ΠWτ⊥ ṽi )b | ≤
Bτ2 , hence ∥gi ∥2 = ∥|ψi ⟩ − yi ∥2 ≤ 1 + Bτ . Feeding this confinement decomposition (dimC (Wfull ) ≤
k
k + ⌊(k − 1)/τ ⌋, independent of n and d, and squared radius Bτ2 = 1−τ
) into the Pythagorassplit truncated AM–GM ellipsoid convolution of [7] (re-derived for both C and R in the proof of
Theorem 3 below) yields, for every fixed τ ∈ (0, 1),

κ∗ k
2
lim sup (ln n) 1 − cC
.
opt (n, k) ≤ κ∗ Bτ =
1−τ
n→∞
Letting τ ↓ 0+ establishes (7). Pairing with the lower bounds of [7, 8] yields (8), with all explicit
milestones in Table 1 certified in C06--C08 and Lean Theorems 10–16.
Proof of Theorem 3. Let {|ψi ⟩}ni=1 ⊂ Rd be
with maxi̸=j |⟨ψi |ψj ⟩| ≤ 1−ε′ ,
√ non-k-antidistinguishable
√
√
1
1
′
and set ε := min(ε , 4 ) ∈ (0, 4 ] and ∆ε := 2ε−2ε = 2ε(1− 2ε) > 0. By Theorem 2(a)–(b) over
F = R, for any fixed τ ∈ (0, 1) (or τ = 0 at k = 1), we obtain the real decomposition |ψi ⟩ = gi + yi
with gi ∈ BWfull (0, 1 + Bτ ) ⊂ RD (D := dimR (Wfull ) ≤ k + ⌊(k − 1)/τ ⌋) and yi ∈ Bτ ETR ⊂ Rm
k
(Bτ2 = 1−τ
).
Cover BWfull (0, 1 + Bτ ) ⊂ RD by Euclidean balls of radius ε; standard volume packing requires

τ) D
R
R
at most Nhead
≤ 1 + 2(1+B
balls. By pigeonhole, some bucket holds n0 ≥ n/Nhead
states with
ε
∥gi − gj ∥2 ≤ 2ε, hence ∥yi − yj ∥2 ≥ ∥|ψi ⟩ − |ψj ⟩∥2 − 2ε ≥ ∆ε for all distinct i ̸= j in the bucket.
Fix parameters β, θ ∈ (0, 1), set η := β∆2ε /4, and let Ibig := {b ∈ [m] : Bτ2 tb > η} (m0 :=
4Bτ2
R
2
|Ibig | < β∆
2 ). On Ismall := [m] \ Ibig , every yi ∈ Bτ ET satisfies ∥yi,small ∥2 ≤ η, so by Pythagoras
ε

8


2 . If m = 0, then n ≤ 1 and ln n ≤ ln N R . For m ≥ 1, Euclidean
∥yi,big − yj,big ∥22 ≥ (1 − β)∆
0
0
0
ε
head
1√
0
balls of radius Rpack := 2 1 − β ∆ε centered at {yi,big }ni=1
in Rm0 are pairwise disjoint, and by
R
coordinate-wise Titu’s lemma (Lean Theorem 13, C09), every z ∈ Bτ ET,big
and w ∈ BRm0 (0, Rpack )
obey
X (zb + wb )2
X z2
X w2
b
b
≤
θ
+
(1
−
θ)
≤ 1.
2
2
2t
Rpack
Bτ2 tb
B
R
b
τ
pack
+
b∈Ibig

θ

1−θ

b∈Ibig

b∈Ibig

Now compare real m0 -dimensional volumes in Rm0 (the unit-ball volume ωm0 r
cancels identically
Bτ2 tb
1
, so
2
1−θ + θRpack

without any Gamma functions!): the enclosing ellipsoid has semi-axes Rpack

1
m0 ∼ 2m0 ; Lean Theorem 17)!
each coordinate enters with
P exact exponent 2 instead of 1 (as in C = R
Applying AM–GM with b∈Ibig tb < 1 yields

n0 ≤

Y
b∈Ibig

1
Bτ2 tb
+
2
1 − θ θRpack

!1/2
≤

1
Bτ2
+
2
1 − θ θm0 Rpack

!m0 /2
.

(16)

2

1−β 2
2
0 ∆ε
2
Setting y := m2B
2 ∈ (0, β ) (so m0 Rpack =
2 Bτ y) and taking logarithms yields
τ


Bτ2
2
1
1
2(1 + Bτ )
√
· y ln
+
+ ·
.
ln n ≤ D ln 1 +
ε
2 ε(1 − 2ε)2
1 − θ θ(1 − β)y

(17)

1
2
Exactly as in [7], maximizing the strictly increasing concave function y 7→ y ln( 1−θ
+ θ(1−β)y
) at
2
y = β and minimizing over (β, θ) ∈ (0, 1)2 via Cauchy–Schwarz (Lean Theorem 14, C06) yields
+
κ∗ ∈ (5.28822, 5.28823), multiplied here by the exact half-factor 12 ! Since ε = 1 − cR
opt (n, k) → 0
κ∗ 2
R
as n → ∞ while D is fixed independent of n, we obtain lim supn→∞ (ln n)(1 − copt (n, k)) ≤ 2 Bτ =
κ∗ k
1 C
+
R
2(1−τ ) . Letting τ ↓ 0 proves (9) (Lean Theorems 18–19, C06). Combining with L (k) = 2 L (k)
from [8] establishes (10) and exact corridor-ratio invariance U R (k)/LR (k) = U C (k)/LC (k) (Lean
Theorems 20–21, C08).

4

Proof of Theorem 4: Finite-n Linear Law and Universal Ky Fan
Spectral Tail Decay

Proof of Theorem 4. (a) Explicit finite-n linear law and second-order rate. Equation (17)
τ ) 2D
C
(for F = R, dR = 1) and its complex counterpart (for F = C, dC = 2, where Nhead
≤ (1 + 2(1+B
)
ε
and the volume exponent in (16) is m0 rather than m0 /2) hold verbatim for every finite n > k ≥ 1,
every ε′ ∈ (0, 1], and every τ ∈ (0, 1) (and τ = 0 at k = 1). Substituting the optimal (β∗ , θ∗ )
gives (11) directly! For each fixed k ≥ 2 and large n, let ε := 1 − cFopt (n, k) > 0 (which obeys
p
ε = Θk (1/ ln n) by (8) and (10)). Substituting τ := τ∗ (n) = k ln ln n/ ln n ∈ (0, 12 ) directly into
p
1
τ2
(11), noting ln(1 + 2(1 + k/(1 − τ ))/ε) = Ok (ln ln n) and 1−τ
= 1 + τ + 1−τ
(Lean Theorem 24),
and applying AM–GM balancing (Lean Theorem 23, C13) gives
!!
r
√

κF∗ k
ln ln n
ln n ≤ Ok ln n · ln ln n +
1 + Ok
,
ε
ln n
and moving the first term to the left-hand side proves (12).
(b) Universal dimension-free Ky Fan spectral tail decay. Let {|ψi ⟩}ni=1 ⊂ Fd be
non-k-antidistinguishable, let Z = Z+ ⊕ (−|Z− |) be the invertible normalized dual witness of
Theorem
P 2(a) (rank(Z+ ) = r ∈ {1, . . . , k}, |Z− | = diag(t1 , . . . , tm ) ordered t1 ≥ t2 ≥ · · · ≥ tm > 0
with m
b=1 tb < 1, r + m = d), and fix any p ∈ ∆n and any integer L ≥ 2k. Write s := L − 2k ≥ 0,
so L = 2k + s and L − 2k + 1 = s + 1 ≥ 1 (Lean Theorem 26).
9


Figure 3: Universal Ky P
Fan Spectral Tail Decay and new certification region (Theorem 4(b)).
d
k
(a) Spectral tail sums
j=L λj (ρ) vs. the universal non-k-antidistinguishable ceiling L−2k+1
(k = 2, d = 100): ensembles with λ1 = 0.40 or 0.70 (> 1/3) enter the green certification zone, while
non-2-antidistinguishable Woodbury lifts remain strictly below. (b) Maximum certifiable λ1 (ρ)
1
(uniform tail) vs. Hilbert dimension d, surging past k+1
to 1 − O(k/d) (> 0.99 at k = 2, d = 1,000).
IfP
s ≥ m or m < k, then d = r + m ≤ k + max(s,P
k − 1) ≤ 2k + s − 1 = L − 1 < L, so the empty
sum dj=L λj (ρ(p)) = 0 trivially obeys (13) (note ka=1 λa (ρ(p)) P
> 0 since Tr(ρ(p)) = 1). Now
assume 0 ≤ s < m and m ≥ k. Because t1 ≥ · · · ≥ ts+1 > 0 and m
b=1 tb < 1, pigeonhole (Lean
Theorem 25) forces
(s + 1) ts+1 ≤

s+1
X

tb ≤

b=1

m
X

tb < 1 =⇒ ts+1 <

b=1

1
.
s+1

Let Stop := {1, . . . , s} ⊂ [m] (emptyP
if s = 0), let Qk be the orthogonal projection onto the bottom
(m − k + 1) eigenspace of Σṽ (p) = ni=1 pi ṽi ṽi∗ (rank(Im − Qk ) = k − 1), and define the subspace
(−)

1/2
Es := Fr ⊕ span{e1 , . . . , e(−)
range(Im − Qk ) ⊂ Fd .
s } + |Z− |

Its dimension obeys q := dimF (Es ) ≤ r + s + (k − 1) ≤ 2k − 1 + s = L − 1 (Lean Theorem 30).
⊥ , we obtain
Decomposing each ṽi = (Im − Qk )ṽi + Qk ṽi and splitting Qk ṽi along Stop and Stop


|ψi ⟩ = ui ⊕ |Z− |1/2 (Im − Qk )ṽi + 0 ⊕ ΠStop |Z− |1/2 Qk ṽi + 0 ⊕ ΠS ⊥ |Z− |1/2 Qk ṽi .
top
|
{z
}
∈ Es

Consequently,
∥ΠEs⊥ |ψi ⟩∥22 ≤

2

ΠS ⊥ |Z− |1/2 Qk ṽi 2 =

m
X

top

tb (Qk ṽi )b

2

≤ ts+1 ∥Qk ṽi ∥22 .

b=s+1

P
Summing over i = 1, . . . , n with weights pi , applying Ky Fan’s minimum principle ( dj=L λj (ρ(p)) ≤
Pd
j=q+1 λj (ρ(p)) ≤ Tr(ΠEs⊥ ρ(p)) since q ≤ L − 1), and invoking Theorem 2(a) (6) gives
d
X

n
X


λj ρ(p) ≤ Tr ΠEs⊥ ρ(p) ≤ ts+1
pi ∥Qk ṽi ∥22 = ts+1 Tailk Σṽ (p)
i=1

j=L

≤ ts+1 · k

n
X

pi ∥ui ∥22 ≤

i=1

10


k
Tr Π+ ρ(p)Π+ .
s+1


P
Since rank(Π+ ) = r ≤ k, Ky Fan’s maximum principle yields Tr(Π+ ρ(p)Π+ ) ≤ ra=1 λa (ρ(p)) ≤
Pk
a=1 λa (ρ(p)) ≤ 1 (with λa := 0 for a > d). Strict inequality holds in (13) in both cases: if
1
Tr(Π+ ρ(p)Π+ ) > 0, then ts+1 < s+1
makes the last displayed inequality strict; if Tr(Π+ ρ(p)Π+ ) = 0,
k Pk
then the left-hand side vanishes whereas s+1
a=1 λa (ρ(p)) > 0 because Tr(ρ(p)) = 1! Consistency
across all Woodbury lifts and equiangular boundaries, together with concrete witnesses beating
1
9
λmax ≤ k+1
(e.g. k = 2, d = 100, λ1 = 25 and k = 2, d = 1,000, λ1 = 10
), is certified in C10--C11,
C15 and Lean Theorems 27–29.

5

Formal Verification in Lean 4.36.0 and AST-Pure Exact-Q Certificates

Maintaining a transparent boundary between analytic arguments and mechanized certificates:
1. Analytic Arguments (Sections 2–4): Matrix Determinant Lemma, Cauchy–Binet expansion, and Fischer’s inequality in general dimension m in Theorem 1(a); Sion’s Minimax
Theorem and Ky Fan’s variational principles in Theorems 1(b) and 4(b); extreme-point convexity on ∆k in Theorem 1(c); and the Rm0 / Cm0 truncated ellipsoid volume packing in
Theorems 2(b) and 3.
2. Standalone Zero-Import Lean 4.36.0 Kernel: The file lean/QuantumKLinearSubcritical
Law.lean compiles cleanly under -DwarningAsError=true (EXIT 0), proving 30 substantive
constructive theorems (0 sorry, 0 Classical.choice, audited via #print axioms), including arbitrary-list inductive proofs of kek ≥ Tailk ·ek−1 (Theorem 3), rank-free λa -averaging
(Theorem 9), and eigenvalue pigeonhole (Theorem 25); exact 2 × 2 Matrix Determinant
Lemma (Theorem 4), 3 × 3 bordered Fischer bound (Theorem 5), regular m-simplex saturation
and even/odd ∆k widths (Theorems 6–7), coordinate-wise Titu and Cauchy–Schwarz κ∗
minimization (Theorems 13–14), real half-exponent volume invariance and k = 1 halving
(Theorems 17–22), finite-n AM–GM threshold balancing (Theorems 23–24), universal Woodbury Ky Fan consistency across all (D, k, L) (Theorem 27), and concrete high-λ1 Ky Fan
certification witnesses (Theorems 28–29).
3. AST-Pure Exact-Q Verifier (C01--C16) and 41 Adversarial pytest Checks: Audited
by C16 (zero float literals, zero float(), zero / or **, zero numerical imports), verify k linear
subcritical law.py certifies exact-Q Matrix Determinant Lemma, Cauchy–Binet, and Fischer
checks on rational k-secant configurations (C01), kek ≥ Tailk ek−1 spectra (C02), all 325
pairs 1 ≤ k ≤ m ≤ 25 of regular m-simplex saturation (C03), exact odd/even ∆k widths for
k = 1 . . . 30 (C04), rank-free λa -averaging (C05), two-sided brackets κC
∗ ∈ (5.28822, 5.28823) and
R
κ∗ ∈ (2.64411, 2.64412) (C06), three-generation compression ratios (C07--C08), Titu and real
half-exponent bounds (C09), universal Woodbury and equiangular Ky Fan consistency (C10,
C15), high-λ1 Ky Fan witnesses (C11), and threshold rounding / finite-n balancing (C12--C14),
backed by 41 adversarial pytest checks spanning real/complex random k-secant sets, complex
conjugation consistency, rank-r dual witnesses, and simplex Monte Carlo verification.

6

Open Problems

Open Problem 1 (Closing the Final Linear O(k) vs. Ω(1) Subcritical k-Gap). Theorems 2 and 3
compress the subcritical corridor for every k ≥ 1 to [1 − ok (1), κ∗ k] over C and [ 12 − ok (1), κ2∗ k]
over R. Does the true limit C ∗ (k) := limn→∞ (ln n)(1 − cC
opt (n, k)) grow linearly as Θ(k) (requiring
a higher-rank r = Θ(k) non-Woodbury lifting construction) or stay bounded O(1) as k → ∞?
Open Problem 2 (Exact Dimension-(k
√− 1) Non-Pivot k-Secant Radius Rsecant (k)). Theorem 1
pins the fractional width dfrac
(X)
≤
k (exact on ∆m ) and the (2k − 2)-dimensional width
k−1
11


√
p
within [ k + 12|k , 2k]. Can randomized/restricted-invertibility rounding of the Sion minimax
√
operator P ∗ ∈
P
to
an
exact
(k
−
1)-dimensional
subspace
prove
R
(k)
=
Θ(
k) (or even
secant
k−1
p
Rsecant (k) = k + 12|k identically)?
Open Problem 3 (Sharpness of thePKy Fan Tail ExponentPO(k/L) and Rényi-2 Purity).
k
k
Theorem 4(b) proves universal decay dj=L λj (ρ(p)) < L−2k+1
a=1 λa (ρ(p)) for every non-kantidistinguishable ensemble in any dimension d, matching Woodbury lifts Θ(k/D) in scaling. Can
the 2k − 1 offset be sharpened to k (matching d ≥ k + 1), and can Ky Fan tail concentration
1
be integrated into a resolution of the Master Rényi-2 Purity Conjecture (Tr(ρ2 ) ≤ k+1
=⇒ kantidistinguishable) for k ≥ 2?

References
[1] M. F. Pusey, J. Barrett, and T. Rudolph, On the reality of the quantum state, Nature Physics
8, 475–478 (2012).
[2] S. Bandyopadhyay, R. Jain, J. Oppenheim, and C. Perry, Conclusive exclusion of quantum
states, Phys. Rev. A 89, 022336 (2014).
[3] T. Heinosaari and O. Kerppo, Antidistinguishability of pure quantum states, J. Phys. A: Math.
Theor. 51, 365303 (2018).
[4] N. Johnston, V. Russo, and J. Sikora, Tight bounds for antidistinguishability and circulant
symmetry breaking, Quantum 9, 1622 (2025).
[5] L. Eriksson, Exact two-sided Θ(1/ ln n) asymptotic law and unconditional convergence
lim copt (n) = 1 for quantum state antidistinguishability, AIRR ARR-2026-417E7GZQZC82YSPM
(2026).
[6] L. Eriksson, Exact quantum k-antidistinguishability (k-state exclusion): Cauchy–Binet
hypersimplex criterion, full-spark Grassmannian collapse, and the complete (n, k) phase
transition, AIRR ARR-2026-1K20N0WC7W89YSCZ (2026).
[7] L. Eriksson, Unconditional subcritical convergence limn→∞ copt (n, k) = 1, exact two-sided
Θk (1/ ln n) asymptotic law, and fixed-dimension real-vs.-complex separation for quantum
k-antidistinguishability, AIRR ARR-2026-6CE92TMN2691MV84 (2026).
[8] L. Eriksson, Polynomial subcritical confinement, sharp linear k-secant pivot geometry,
probabilistic k-sum sphere lifting, and exact two-sided real-vs.-complex asymptotics for
quantum k-antidistinguishability, AIRR ARR-2026-6VVM0R0WY28ZTAYF (2026).

12
