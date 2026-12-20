# Phase Diagrams for Poisson Renyi-Entropy Maximality and Schur Majorization over Ultra-Log-Concave and Binomial Laws

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0QDKPYTZS18F1VSG/](https://airr.science/papers/ARR-2026-0QDKPYTZS18F1VSG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0QDKPYTZS18F1VSG/ARR-2026-0QDKPYTZS18F1VSG-v1.pdf](https://airr.science/papers/ARR-2026-0QDKPYTZS18F1VSG/ARR-2026-0QDKPYTZS18F1VSG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0QDKPYTZS18F1VSG` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Information Theory, Combinatorics
- **Keywords:** Poisson distribution, Renyi entropy, Schur majorization, ultra-log-concave distributions, binomial law of small numbers, phase diagram, Bregman divergence, Lambert W function, exact rational certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260qdkpytzs18f1vsg.v1](https://n2t.net/ark:/77985/a1arr20260qdkpytzs18f1vsg.v1)

## How to Cite

> Lluis Eriksson (2026). Phase Diagrams for Poisson Renyi-Entropy Maximality and Schur Majorization over Ultra-Log-Concave and Binomial Laws. AIRR.SCIENCE, ARR-2026-0QDKPYTZS18F1VSG (v1). https://airr.science/papers/ARR-2026-0QDKPYTZS18F1VSG/

```bibtex
@article{arr_2026_0qdkpytzs18f1vsg,
  author  = {Lluis Eriksson},
  title   = {{Phase Diagrams for Poisson Renyi-Entropy Maximality and Schur Majorization over Ultra-Log-Concave and Binomial Laws}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0QDKPYTZS18F1VSG (v1)},
  url     = {https://airr.science/papers/ARR-2026-0QDKPYTZS18F1VSG/},
}
```

## Abstract

We determine the (lambda, alpha) in (0, infinity) x (0, infinity] phase diagrams for Renyi-entropy and Schur-majorization extensions of the Harremoes (2001), Johnson (2007), and Yu (2008, 2009) Poisson maximum-entropy theorems over ultra-log-concave (ULC(lambda)) and binomial (B_n(lambda) = Bin(n, lambda/n)) laws. First, over ULC(lambda) we establish a sharp trichotomy: (i) for alpha in (0, 1] and all lambda > 0, Pois(lambda) uniquely maximizes H_alpha with quantitative Bregman stability H_alpha(Pois(lambda)) - H_alpha(p) >= B_alpha(p||q)/((1-alpha)F_alpha(lambda)) >= (alpha/(2 F_alpha(lambda))) ||p-q||_2^2 (and relative entropy plus Pinsker at alpha = 1); (ii) for alpha in (1, infinity) and all lambda > 0, Pois(lambda) fails even to be an l^1-local maximizer of H_alpha, proved via a Holder Poisson-skewness gap delta(lambda, alpha) >= lambda(1-1/alpha)exp(-alpha*lambda)/F_alpha(lambda) > 0 and a single-bend perturbation threshold M_0(lambda, alpha) = floor(lambda + lambda/delta); (iii) at alpha = infinity, combining Jakimiuk, Murawski, Nayar, and Slobodianiuk (2024, Theorem 2) for integral means with a unified perturbation construction for all non-integer lambda > 0 (complementing Aravinda, 2025), Pois(lambda) maximizes H_infinity over ULC(lambda) if and only if lambda in Z_{>= 1}. Second, for binomial Schur majorization we prove that B_n(lambda) >_Schur B_{n+1}(lambda) for all n >= ceil(lambda) (equivalently B_n(lambda) >_Schur Pois(lambda) for all large n) holds if and only if lambda in {1} union [sqrt(2), infinity). Third, n -> H_alpha(B_n(lambda)) increases strictly to H_alpha(Pois(lambda)) for all lambda > 0 when alpha in (0, 1] and for all lambda >= 1 when alpha in (1, infinity], establishing strict separation between Schur majorization and Renyi-entropy monotonicity on lambda in (1, sqrt(2)). For lambda in (0, 1), there is a unique critical exponent alpha_*(lambda) in (1, infinity) above which H_alpha(B_n(lambda)) > H_alpha(Pois(lambda)) for all large n, with endpoint asymptotics alpha_*(lambda) = 1 + ln(2)/L^2 - (ln 2)^2/L^3 + (11/12)(ln 2)^3/L^4 + o(L^-4) (L = ln(1/lambda) -> infinity) and alpha_*(1-delta) = 2 + W(ln(2)/(4 delta))/ln(2) + O(delta ln(1/delta)) (delta -> 0+); at alpha = infinity, H_infinity(Bern(lambda)) > H_infinity(Pois(lambda)) if and only if lambda in (0, Omega) with Omega = W(1) = 0.5671432904... All seven rational/polynomial certificates are verified in zero-float exact arithmetic and 60-digit precision, with discrete Nat/Int algebraic cores formalized in pure-Init Lean 4.36.0.

## Full Text

AIRR.SCIENCE · ARR-2026-0QDKPYTZS18F1VSG v1 [Mathematics] 13 Dec 2026

Phase Diagrams for Poisson Rényi-Entropy Maximality and Schur
Majorization over Ultra-Log-Concave and Binomial Laws
Lluis Eriksson
December 2026

Abstract
We determine the (λ, α) ∈ (0, ∞) × (0, ∞] phase diagrams for Rényi-entropy and Schurmajorization extensions of the Harremoës (2001), Johnson (2007), and Yu (2008, 2009)
Poisson maximum-entropy theorems over ultra-log-concave (ULC(λ)) and binomial (Bn (λ) =
Bin(n, λ/n)) laws. First, over ULC(λ) we establish a sharp trichotomy: (i) for α ∈ (0, 1] and
all λ > 0, Pois(λ) uniquely maximizes Hα with quantitative Bregman stability Hα (Pois(λ)) −
Bα (p∥q)
Hα (p) ≥ (1−α)F
≥ 2Fαα(λ) ∥p − q∥22 (and relative entropy plus Pinsker at α = 1); (ii) for α ∈
α (λ)
(1, ∞) and all λ > 0, Pois(λ) fails even to be an ℓ1 -local maximizer of Hα , proved via a Hölder
Poisson-skewness gap δ(λ, α) ≥ λ(1 − 1/α)e−αλ /Fα (λ) > 0 and a single-bend perturbation
threshold M0 (λ, α) = ⌊λ + λ/δ(λ, α)⌋; (iii) at α = ∞, combining Jakimiuk, Murawski,
Nayar, and Słobodianiuk (2024, Theorem 2) for integral means with a unified perturbation
construction for all non-integer λ > 0 (complementing Aravinda, 2025), Pois(λ) maximizes H∞
over ULC(λ) if and only if λ ∈ Z≥1 . Second, for binomial Schur majorization we prove that
Bn (λ) ≻Schur Bn+1 (λ) √
for all n ≥ ⌈λ⌉ (equivalently Bn (λ) ≻Schur Pois(λ) for all large n) holds
if and only if λ ∈ {1}∪[ 2, ∞). Third, n 7→ Hα (Bn (λ)) increases strictly to Hα (Pois(λ)) for all
λ > 0 when α ∈ (0, 1] and for all λ ≥ 1 when α ∈ (1, ∞], establishing
√ strict separation between
Schur majorization and Rényi-entropy monotonicity on λ ∈ (1, 2). For λ ∈ (0, 1), there is a
unique critical exponent α∗ (λ) ∈ (1, ∞) above which Hα (Bn (λ)) > Hα (Pois(λ)) for all large n,
(ln 2)2
11(ln 2)3
2
−4
with endpoint asymptotics α∗ (λ) = 1+ ln
) (L = ln(1/λ) → ∞) and
L2 − L3 + 12L4 +o(L
ln 2
+
α∗ (1−δ) = 2+W ( 4δ )/ ln 2+O(δ ln(1/δ)) (δ → 0 ); at α = ∞, H∞ (Bern(λ)) > H∞ (Pois(λ))
if and only if λ ∈ (0, Ω) with Ω = W (1). Exact rational/symbolic certificates and discrete
Nat/Int Lean 4.36.0 (Init-only) algebraic verifications are archived in a companion MIT
repository (Section 5 and Appendix A).

1

Introduction and Main Results

A foundational result of discrete information theory is the Poisson maximum-entropy principle.
Harremoës [3] proved that among all Poisson-binomial distributions (sums of independent Bernoulli
P
random variables) with mean λ > 0, the supremum of Shannon entropy H1 (p) = − k≥0 pk ln pk
equals H1 (Pois(λ)) (so Pois(λ) uniquely maximizes H1 over the closure of the Poisson-binomial
class), and that H1 (Bin(n, λ/n)) increases monotonically to H1 (Pois(λ)). Johnson [6] extended the
maximality of Pois(λ) to the wider class ULC(λ) of ultra-log-concave probability distributions on
Z≥0 with mean λ; Yu [12, 13] gave a convex-order proof of Johnson’s theorem (ULC(λ) ≤cx Pois(λ))
and established entropy monotonicity along compound thinning and the binomial law of small
numbers. Recall that a probability mass function p = (pk )k≥0 on Z≥0 belongs to ULC(λ) if
P
k≥0 kpk = λ, its support is a contiguous integer interval, and the sequence k! pk is log-concave,
equivalently
k p2k ≥ (k + 1)pk−1 pk+1
for all k ≥ 1.
(1)
By Newton’s inequalities, every Poisson-binomial law (and in particular every binomial law
Bn (λ) := Bin(n, λ/n) for integer n ≥ ⌈λ⌉) belongs to ULC(λ), while Pois(λ) with mass function
qk (λ) := e−λ λk /k! achieves equality in (1) for every k ≥ 1.
1


For any probability distribution p = (pk )k≥0 on Z≥0 and any order α ∈ (0, ∞], the Rényi
entropy is defined by
∞
X
1
Hα (p) :=
ln
pαk
1−α
k=0

H1 (p) := −

∞
X

!

(α ∈ (0, 1) ∪ (1, ∞)),


pk ln pk ,


H∞ (p) := − ln max pk .
k≥0

k=0

∞
α
(α) (λ) the α-escort Poisson distribution
We write Fα (λ) :=
k=0 qk (λ) and denote by Q
(α)
Qk (λ) := qk (λ)α /Fα (λ). A distribution p Schur-majorizes r (written p ≻Schur r) if, viewing finite-support distributions as zero-padded sequences in ℓ1 (Z≥0 ), for every integer m ≥ 1 the
sum of the m largest probabilities of p is at least the sum of the m largest probabilities of r:

P

m
X
j=1

p[j] ≥

m
X

r[j]

(∀m ≥ 1),

j=1

where p[1] ≥ p[2] ≥ · · · is the non-increasing rearrangement of p. For finite-support probability
P
P
vectors, Schur’s theorem [9] implies k Φ(pk ) ≤ k Φ(rk ) for every concave function Φ : [0, 1] → R
with Φ(0) = 0 (and hence Hα (p) ≤ Hα (r) for every α ∈ (0, ∞]). For countable probability vectors
P
P
p ≻Schur r and any continuous concave Φ : [0, 1] → R with Φ(0) = 0 and k |Φ(pk )|, k |Φ(rk )| <
∞, the same inequality holds via the standard level-function representation: for every t > 0, setting
P
P
m := #{j ≥ 1 : r[j] > t} < ∞, majorization at index m gives k (rk − t)+ = m
j=1 r[j] − mt ≤
Pm
P
j=1 p[j] − mt ≤
k (pk − t)+ . Writing Φ̃(x) := Φ(x) − Φ(1)x ≥ 0 (concave on [0, 1] with
Φ̃(0) = Φ̃(1) = 0), for each c ∈ (0, 1) let Φ̃c (x) equal sc x on R[0, c] (where sc := Φ̃(c)/c) and Φ̃(x)
on [c, 1]; then 0 ≤ Φ̃c (x) ↑ Φ̃(x) as c ↓ 0 and Φ̃c (x) = sc x − [c,1) (x − t)+ dµc (t) for all x ∈ [0, 1],
where µc is the non-negative Borel measure on [c, 1) with µc ({c}) = sc − Φ̃′+ (c) ≥ 0 and µc ((a, b]) =
P
P
Φ̃′+ (a) − Φ̃′+ (b) ≥ 0. Summing over k ≥ 0 by Tonelli’s theorem yields k Φ̃c (pk ) ≤ k Φ̃c (rk );
P
P
letting c ↓ 0 by the monotone convergence theorem and adding Φ(1) k pk = Φ(1) k rk gives
P
P
k Φ(pk ) ≤
k Φ(rk ). (In the proofs of Theorems 2 and 3, Schur’s theorem is invoked only for the
finite-support pairs (Bn (λ), Bn+1 (λ)), with Poisson limits obtained by dominated convergence.)
Recent work has investigated Rényi-entropy and min-entropy analogues of the Harremoës,
Johnson, and Yu theorems. Madiman, Melbourne, and Roberto [8] studied Rényi entropy of
independent Bernoulli sums via Fourier methods, proving sharp variance-versus-Rényi-entropy
comparisons and discrete min-entropy power superadditivity up to a universal constant (rather
than fixed-mean Poisson maximality or binomial monotonicity in n). Jakimiuk, Murawski, Nayar,
and Słobodianiuk [5, Theorem 2] proved that for any ultra-log-concave random variable X on
Z≥0 with integral mean λ = E[X] ∈ Z≥1 ,
max P(X = k) ≥ P(X = λ) ≥ P(Pois(λ) = λ) = max P(Pois(λ) = k),
k≥0

k≥0

so Pois(λ) maximizes H∞ over ULC(λ) whenever λ ∈ Z≥1 . Aravinda [2] showed that this
maximum-probability bound does not always hold when the integral-mean hypothesis is dropped
(in particular exhibiting counterexamples for non-integer λ > 1). In this paper we determine the
(λ, α) ∈ (0, ∞) × (0, ∞] phase diagrams for ULC(λ), for Schur majorization of Bn (λ), and for
binomial Rényi-entropy monotonicity.
Theorem 1 (ULC(λ) Rényi-Entropy Phase Diagram). Let λ > 0 and write q = Pois(λ).
(a) Regime α ∈ (0, 1] (universal maximality and Bregman stability). For every p ∈ ULC(λ)
and every α ∈ (0, 1),
Hα (q) − Hα (p) ≥

α
Bα (p∥q)
≥
∥p − q∥22 ,
(1 − α)Fα (λ)
2Fα (λ)
2

(2)


α−1
α
α
where Bα (p∥q) := ∞
(pk − qk ) ≥ 0 is the α-Bregman divergence.
k=0 qk − pk + αqk
At α = 1, H1 (q) − H1 (p) ≥ DKL (p∥q) ≥ 21 ∥p − q∥21 . In all cases α ∈ (0, 1], equality
Hα (p) = Hα (q) holds if and only if p = q. More generally, Pois(λ) maximizes every concave
P
Φ-entropy k≥0 Φ(pk ) over ULC(λ) for which Φ : [0, 1] → R is concave, differentiable on
P
P
(0, 1) with Φ(0) = 0, k≥0 |Φ(pk )| < ∞ and k≥0 |Φ(qk )| < ∞, and k 7→ Φ′ (qk (λ)) is


P

discrete-convex and q-summable on Z≥0 (in particular Tsallis entropy Tα (p) =
for α ∈ (0, 1) and Shannon entropy at α = 1).

pα
k −pk
k≥0 1−α

P

(b) Regime α ∈ (1, ∞) (universal local and global failure). For every λ > 0 and every α ∈ (1, ∞),
the Poisson skewness gap


δ(λ, α) := λ − EQ(α) (λ) [X] ≥ λ 1 −

1
α


e−αλ
>0
Fα (λ)

(3)

is strictly positive. Consequently, for every integer M ≥ M0 (λ, α) := ⌊λ + λ/δ(λ, α)⌋, there
exists ε0 = ε0 (λ, M ) > 0 such that the one-parameter ultra-log-concave perturbation family
(M,ε)

pk

:=

1 r(ε)k −ε(k−M )+
e
∈ ULC(λ)
Z(ε) k!

(ε ∈ [0, ε0 )),

d
with r(ε) uniquely chosen near λ so that E[p(M,ε) ] = λ, satisfies dε
Hα (p(M,ε) )

∥p(M,ε) − q∥

1

→ 0 as ε → 0+ .

(4)
> 0 and

ε=0
In particular, Pois(λ) is not an ℓ1 -local maximizer of Hα

over ULC(λ) for any (λ, α) ∈ (0, ∞) × (1, ∞).

(c) Regime α = ∞ (min-entropy characterization). The Poisson law Pois(λ) maximizes H∞
over ULC(λ) if and only if λ ∈ Z≥1 . Specifically, for λ ∈ Z≥1 maximality holds by
Jakimiuk et al. [5, Theorem 2], whereas for every non-integer λ > 0 with fractional part
{λ} = λ − ⌊λ⌋ ∈ (0, 1) and every integer M ≥ ⌊λ + λ/{λ}⌋, the family (4) satisfies
H∞ (p(M,ε) ) > H∞ (Pois(λ)) for all sufficiently small ε > 0.
The qualitative maximality in Theorem 1(a) follows directly from Yu’s convex-order relation
ULC(λ) ≤cx Pois(λ) [12] (because k 7→ qkα−1 is convex for α ∈ (0, 1)); the new contribution
of Part (a) is the explicit Bregman and ℓ2 stability bound (2). Parts (b) and (c) finish the
phase diagram over ULC(λ): Part (b) proves local and global failure at every λ > 0 (including
integers) for every finite α > 1, while Part (c) gives a single unified perturbation proof covering
every non-integer λ > 0 simultaneously (complementing the non-integer counterexamples of
Aravinda [2]; for λ ∈ (0, 1), large-n binomial laws Bn (λ) already violate H∞ maximality, as shown
in Section 4).
We next restrict to the binomial sequence Bn (λ) = Bin(n, λ/n) (n ≥ ⌈λ⌉) and characterize
the exact Schur majorization threshold across all λ > 0.
Theorem 2 (Exact Binomial-to-Poisson Schur Majorization Threshold). Fix λ > 0 and let
Bn (λ) = Bin(n, λ/n) for integer n ≥ ⌈λ⌉. The following three statements are equivalent:
(1) Bn (λ) ≻Schur Bn+1 (λ) for every integer n ≥ ⌈λ⌉;
(2) Bn (λ) ≻Schur Pois(λ) for every sufficiently large integer n (equivalently, for all n ≥ ⌈λ⌉);
√
(3) λ ∈ {1} ∪ [ 2, ∞).
√
Moreover, when λ ∈ (0, 1) ∪ (1, 2), one has Bn (λ) ̸≻Schur Bn+1 (λ) and√Bn (λ) ̸≻Schur Pois(λ)
for all sufficiently large n (with the top-2 reordering {0, 1} for λ ∈ (1, 2) occurring for all
2
n > 4λ−λ
).
2−λ2

3


√ By Schur’s theorem, Theorem 2 implies monotonicity of n 7→ Hα (Bn (λ)) for all λ ∈ {1} ∪
[ 2, ∞) and all α ∈ (0, ∞]. However, Schur
√ majorization is not necessary for Rényi-entropy
monotonicity: throughout the strip λ ∈ (1, 2), Schur majorization fails for all sufficiently large
n, yet every Rényi entropy Hα (Bn (λ)) increases strictly with n. Conversely, for every λ ∈ (0, 1)
there is a unique sharp asymptotic phase boundary α∗ (λ) ∈ (1, ∞) above which binomial laws
eventually exceed Poisson Rényi entropy.
Theorem 3 (Binomial Rényi-Entropy Phase Diagram and Strict Separation). Fix λ > 0 and let
Bn (λ) = Bin(n, λ/n) for integer n ≥ ⌈λ⌉.
(a) Universal monotonicity
for α ∈ (0, 1] (all
λ > 0) and for λ ≥ 1 (all α ∈ (0, ∞]). For every


(λ, α) ∈ (0, ∞)×(0, 1] ∪ [1, ∞)×(1, ∞] , the sequence n 7→ Hα (Bn (λ)) is strictly increasing
√
for n ≥ ⌈λ⌉ and converges to Hα (Pois(λ)). In particular, for every λ ∈ (1, 2), Bn (λ) ̸≻Schur
Bn+1 (λ) for all sufficiently large n, yet Hα (Bn (λ)) < Hα (Bn+1 (λ)) < Hα (Pois(λ)) for every
integer n ≥ 2 and every α ∈ (0, ∞].
(b) Second-order asymptotic expansion (all λ > 0) and critical curve α∗ (λ) on (0, 1). Define
the Poisson second-order curvature functional
Ψ(λ, α) := EQ(α) (λ) X(X − 1) − 2λX + λ2 .


(5)


For every λ > 0 and α ∈ (0, 1) ∪ (1, ∞),
lim n Hα (Bn (λ)) − Hα (Pois(λ)) =


n→∞

α
Ψ(λ, α)
2(α − 1)

(6)

(in particular Ψ(λ, α) ≥ 0 for all λ > 0, α ∈ (0, 1) and Ψ(λ, α) ≤ 0 for all λ ≥ 1, α > 1 by
Part (a)). For every λ ∈ (0, 1), there exists a unique critical exponent α∗ (λ) ∈ (1, ∞) such
that Ψ(λ, α) < 0 for α ∈ (1, α∗ (λ)), Ψ(λ, α∗ (λ)) = 0, and Ψ(λ, α) > 0 for α ∈ (α∗ (λ), ∞).
Hence for every α > α∗ (λ), Hα (Bn (λ)) > Hα (Pois(λ)) for all sufficiently large n, so
n 7→ Hα (Bn (λ)) is not non-decreasing. Moreover, writing L := ln(1/λ), the curve α∗ (λ)
obeys the exact endpoint asymptotics
ln 2 (ln 2)2 11(ln 2)3
−
+
+ o(L−4 )
L2
L3
12L4

(α∗ (1 − δ) − 2) 2α∗ (1−δ) δ = 1 + O δ ln(1/δ)
(δ = 1 − λ → 0+ ),
α∗ (λ) = 1 +

(λ → 0+ ),

(7)
(8)

ln 2
ln(1/δ)
whence α∗ (1 − δ) = 2 + W ln4δ2 / ln 2 + O(δ ln(1/δ)) = ln(1/δ)−ln ln(1/δ)+ln
+ O lnln(1/δ)
,
ln 2
where W is the principal Lambert W branch. At α = ∞, H∞ (Bn (λ)) > H∞ (Pois(λ)) for all
sufficiently large n and all λ ∈ (0, 1), while H∞ (Bern(λ)) > H∞ (Pois(λ)) holds if and only
if λ ∈ (0, Ω), where Ω = W (1) ≈ 0.5671432904 is the Lambert-Omega constant (ΩeΩ = 1).


Remark 4 (Scope and open questions on the subcritical binomial region). While Theorem 2
is a complete global characterization and Theorem 1 (together with [5, Theorem 2] for integer
means at α = ∞) covers all (λ, α) over ULC(λ), two localized questions remain open for Bn (λ)
when λ ∈ (0, 1): (i) on the open subcritical strip (λ, α) ∈ (0, 1) × (1, α∗ (λ)), equation (6) proves
asymptotic Poisson dominance Hα (Bn (λ)) < Hα (Pois(λ)) for all sufficiently large n, whereas
uniform finite-n monotonicity Hα (Bn (λ)) ≤ Hα (Bn+1 (λ)) for all n ≥ 1 remains open; (ii) on the
critical curve α = α∗ (λ) itself, the O(n−1 ) term in (6) vanishes identically, and determining the
asymptotic sign of Hα∗ (λ) (Bn (λ)) − Hα∗ (λ) (Pois(λ)) requires the O(n−2 ) expansion, which we
leave open.

4


α

≥1 (Thm. 1(c))

∞
Hα (Bn ) > Hα (Pois)
(large n, Thm. 3(b))

Pois(λ) fails locally & globally
(skewness gap δ(λ, α) > 0, Thm. 1(b))

1

α∗ (λ)

1

Pois(λ) uniquely maximizes Hα
(Bregman stability, Thm. 1(a))

1

2

3

Ψ<0
(fin.-n open,
Rem. 4)

Strict separation: ̸≻Schur , Hα ↑

∞

αα = ∞: holds iff λ ∈ Z

Bn ≻Schur Bn+1
and Hα ↑
(Thms. 2, 3)

Hα (Bn ) ↑ Hα (Pois) (all λ > 0, α ≤ 1)

λ

4

1

√

2

2

λ

(A) Ultra-log-concave class ULC(λ)(B) Binomial laws Bn (λ) (schematic α axis)

Figure 1: Phase diagrams for Poisson Rényi-entropy maximality and Schur majorization in the
(λ, α) plane (vertical α axis schematic, compactifying (1, ∞]; exact values of α∗ (λ) are given
in Table 2). Left: ULC(λ) (Theorem 1). Right: binomial laws B√
n (λ) and Schur majorization
(Theorems 2 and 3), highlighting the strict-separation band λ ∈ (1, 2) and the asymptotic phase
boundary α∗ (λ) on (0, 1).
Table 1: Summary of the (λ, α) regimes established in Theorems 1, 2, and 3.

2

Problem / Class

Parameter Regime

Exact Behavior

Reference

ULC(λ), Hα
ULC(λ), Hα
ULC(λ), H∞
Bn (λ) ≻Schur Bn+1 (λ)
Bn (λ) ≻Schur Bn+1 (λ)
Bn (λ), Hα
Bn (λ), Hα
Bern(λ), H∞

λ > 0, α ∈ (0, 1]
λ > 0, α ∈ (1, ∞)
λ ∈ Z≥1 vs.√λ ∈
/ Z≥1
∞)
λ ∈ {1} ∪ [ 2, √
λ ∈ (0, 1) ∪ (1, 2)
α ∈ (0, 1] or λ ≥ 1
λ ∈ (0, 1), α > α∗ (λ)
λ ∈ (0, Ω) vs. [Ω, 1)

Pois(λ) unique max; Bregman stability
Fails ℓ1 -locally and globally (δ > 0)
Holds iff λ ∈ Z≥1
Holds for all n ≥ ⌈λ⌉ (and ≻Schur Pois)
Fails for all sufficiently large n
Strictly increasing Hα (Bn ) ↑ Hα (Pois)
Hα (Bn ) > Hα (Pois) for large n
H∞ (Bern) > H∞ (Pois) iff λ < Ω = W (1)

Thm. 1(a)
Thm. 1(b)
Thm. 1(c), [5]
Thm. 2
Thm. 2
Thm. 3(a)
Thm. 3(b)
Thm. 3(b)

Proof of Theorem 1 (Ultra-Log-Concave Phase Diagram)

We begin with a self-contained proof of the discrete convex-order inequality (the Karlin-Novikoff
cut criterion [7, 11] applied to ULC(λ) as in Yu [12]).
Lemma 5 (Discrete Convex-Order Lemma). Let p ∈ ULC(λ) with p ̸= q := Pois(λ).
(i) There exist integers 1 ≤ k1 ≤ k2 < ∞ such that pk ≤ qk for k < k1 , pk ≥ qk for k1 ≤ k ≤ k2 ,
and pk ≤ qk for k > k2 .
(ii) For every discrete-convex function ϕ : Z≥0 → R (meaning ϕ(k) + ϕ(k + 2) ≥ 2ϕ(k + 1) for
P
all k ≥ 0) satisfying ∞
k=0 |ϕ(k)|qk < ∞, one has
∞
X

ϕ(k)(pk − qk ) ≤ 0.

k=0

Proof. (i) Set rk := pk /qk for k ≥ 0. Because p ∈ ULC(λ), rk2 ≥ rk−1 rk+1 for all k ≥ 1, so (rk )
is log-concave on its contiguous support and therefore unimodal. Consequently, the superlevel
P
set {k ∈ Z≥0 : rk ≥ 1} is a contiguous interval of integers. Since k≥0 (pk − qk ) = 0 and p ̸= q,
this set is non-empty and cannot equal Z≥0 . If r0 ≥ 1, then pk ≥ qk on {0, . . . , k2 } and pk ≤ qk
P
for k > k2 (with strict inequality somewhere), whence k≥0 (k − k2 )(pk − qk ) < 0, contradicting
P
P
(pk − qk ) = 0 and k(pk − qk ) = 0. Likewise, if {k : rk ≥ 1} = {k1 , k1 + 1, . . . } were unbounded,
5


then k≥0 (k − k1 )(pk − qk ) > 0, again a contradiction. Hence {k : rk ≥ 1} = {k1 , . . . , k2 } with
1 ≤ k1 ≤ k2 < ∞.
(ii) Since 0 ≤ pk ≤ qk for all k > k2 , we have |ϕ(k)(pk − qk )| ≤ |ϕ(k)|qk for k > k2 , so
P
k≥0 ϕ(k)(pk − qk ) converges absolutely. Define an affine function L(k) = ak + b as follows:
if k1 < k2 , let L be the secant line interpolating (k1 , ϕ(k1 )) and (k2 , ϕ(k2 )); if k1 = k2 , let
L(k) := ϕ(k1 )+(ϕ(k1 +1)−ϕ(k1 ))(k −k1 ). By discrete convexity of ϕ (whose finite-support integer
algebraic core is formalized in Lean 4.36.0 as PoissonRenyi.discrete_karlin_yu_nonpos), we
have ϕ(k) ≥ L(k) for k < k1 and k > k2 , and ϕ(k) ≤ L(k) for k1 ≤ k ≤ k2 . Combining with the
sign pattern in (i) gives (ϕ(k) − L(k))(pk − qk ) ≤ 0 for every k ≥ 0. Summing over k ≥ 0 and
P
P
using k≥0 L(k)(pk − qk ) = a(λ − λ) + b(1 − 1) = 0 yields k≥0 ϕ(k)(pk − qk ) ≤ 0.
P

Proof of Theorem 1(a). Fix λ > 0 and p ∈ ULC(λ). First suppose α ∈ (0, 1) and set β := 1 − α ∈
(0, 1) and ϕ(k) := qk−β . For every k ≥ 1,
ϕ(k + 1)ϕ(k − 1)
=
ϕ(k)2

qk2
qk+1 qk−1

!β

=


k+1
k

β

> 1.

By the AM-GM inequality, 12 (ϕ(k + 1) + ϕ(k − 1)) ≥ ϕ(k + 1)ϕ(k − 1) > ϕ(k), so ϕ is strictly
P
P
discrete-convex. Moreover, k≥0 ϕ(k)qk = k≥0 qkα = Fα (λ) < ∞; in addition, since pk ≤ qk for
P
all k > k2 by Lemma 5(i), we have k≥0 pαk < ∞ for every α > 0. Therefore Lemma 5(ii) gives
P
P
α−1
(qk − pk ) ≥ 0. Writing Bα (p∥q) := k≥0 (qkα − pαk + αqkα−1 (pk − qk )), we obtain the
k≥0 qk
exact identity
p

Fα (λ) −

∞
X

pαk = Bα (p∥q) + α

k=0

∞
X

qkα−1 (qk − pk ) ≥ Bα (p∥q).

k=0

For f (t) = −tα on [0, 1], we have f ′′ (t) = α(1 − α)tα−2 ≥ α(1 − α) on (0, 1]. By Taylor’s
theorem, for every s, t ∈ (0, 1], tα − sα + αtα−1 (s − t) ≥ α(1−α)
(s − t)2 ; at the boundary s = 0,
2
α(1−α)
tα − 0 − αtα = (1 − α)tα ≥
t2 since t ∈ (0, 1] and α ∈ (0, 1). Summing over k ≥ 0 gives
2
P 
α(1−α)
Bα (p∥q) ≥ 2 ∥p−q∥22 . Finally, using ln(1−x) ≤ −x for x < 1 with x = Fα (λ)− pαk /Fα (λ),
we deduce
1
Fα (λ) − pαk
Fα (λ) − pαk
Hα (q) − Hα (p) = −
ln 1 −
≥
1−α
Fα (λ)
(1 − α)Fα (λ)
Bα (p∥q)
α
≥
≥
∥p − q∥22 .
(1 − α)Fα (λ)
2Fα (λ)
P


P

Equality forces ∥p − q∥2 = 0, hence p = q.
At α = 1, ϕ(k) := − ln qk = λ − k ln λ + ln(k!) satisfies ϕ(k + 1) − 2ϕ(k) + ϕ(k − 1) =
P
P
k+1
ln k > 0, with
|ϕ(k)|qk < ∞. Since H1 (q) − H1 (p) = DKL (p∥q) + k≥0 ϕ(k)(qk − pk ),
Lemma 5(ii) and Pinsker’s inequality yield H1 (q) − H1 (p) ≥ DKL (p∥q) ≥ 21 ∥p − q∥21 . More
P
generally, for any concave Φ : [0, 1] → R differentiable on (0, 1) with Φ(0) = 0, k≥0 |Φ(pk )| < ∞,
P
′
k≥0 |Φ(qk )| < ∞, and ϕ(k) := Φ (qk ) discrete-convex and q-summable on Z≥0 , concavity gives
′
Φ(qk ) − Φ(pk ) ≥ Φ (qk )(qk − pk ) = −ϕ(k)(pk − qk ) for all k ≥ 0. Summing over k ≥ 0 (justified
P
by absolute convergence of all three series) and applying Lemma 5(ii) yields k≥0 Φ(qk ) −
P
P
P
k≥0 Φ(pk ) ≥ −
k≥0 ϕ(k)(pk − qk ) ≥ 0. In particular, for Tsallis entropy Tα (p) =
k≥0 Φα (pk )
αq α−1 −1

α

−t
with Φα (t) = t1−α
(α ∈ (0, 1)), Φα (0) = 0, Φα is concave, and Φ′α (qk ) = k1−α is strictly discreteconvex and q-summable; for Shannon entropy Φ1 (t) = −t ln t, Φ1 (0) = 0 and Φ′1 (qk ) = −1 − ln qk
is strictly discrete-convex and q-summable.

We now prove the Poisson-skewness lemma behind Part (b).

6


Lemma 6 (Poisson-Skewness Gap via Hölder). For every λ > 0 and α > 1,
e−αλ
EQ(α) (λ) [X] ≤ λ 1 −
Fα (λ)
1
δ(λ, α) := λ − EQ(α) (λ) [X] ≥ λ 1 −
α


!1−1/α

,

e−αλ
> 0.
Fα (λ)

d
Conversely, for every λ > 0 and α ∈ (0, 1), EQ(α) (λ) [X] > λ. In particular, dλ
Hα (Pois(λ)) > 0
for every α ∈ (0, ∞) and every λ > 0.

Proof. Using the Poisson recurrence kqk = λqk−1 for k ≥ 1 and shifting k 7→ k + 1,
EQ(α) (λ) [X] =

∞
∞
1 X
λ X
α−1
(kqk ) qkα−1 =
qk qk+1
.
Fα (λ) k=1
Fα (λ) k=0

For α > 1, Hölder’s inequality with conjugate exponents α and α/(α − 1) yields
∞
X

α−1
qk qk+1
≤

k=0

∞
X
k=0

!1/α

qkα

∞
X

!1−1/α

= Fα (λ)1/α Fα (λ) − q0α

α
qk+1

1−1/α

.

k=0

Dividing by Fα (λ) and substituting q0α = e−αλ gives the first inequality. By Bernoulli’s inequality
(1 − x)r ≤ 1 − rx for x ∈ (0, 1) and r = 1 − 1/α ∈ (0, 1), we obtain the explicit lower bound on
α−1 α α
δ(λ, α). For α ∈ (0, 1), Hölder’s inequality reverses (writing qkα = (qk qk+1
) (qk+1 )1−α ), giving
P
α−1
qk qk+1
≥ Fα (λ)1/α (Fα (λ) − q0α )1−1/α > Fα (λ) since 1 − 1/α < 0, so EQ(α) [X] > λ.
d
Finally, for α ∈ (0, 1) ∪ (1, ∞), differentiating qk (λ)α gives dλ
Fα (λ) = αλ Fα (λ)(EQ(α) [X] − λ),
d
α
Hα (Pois(λ)) = λ(α−1)
whence dλ
(λ − EQ(α) [X]) > 0. At α = 1, using qk′ (λ) = qk−1 − qk (with
P
q−1 = 0), k≥0 qk′ (λ) = 0, and the elementary inequality ln x ≥ 1 − 1/x (strict for x ̸= 1), we
obtain
∞
∞
∞
X
X
X
qk
d
qk ln
(qk − qk+1 ) = q0 = e−λ > 0.
(qk−1 − qk ) ln qk =
>
H1 (Pois(λ)) = −
dλ
q
k+1
k=0
k=0
k=0

Proof of Theorem 1(b) and (c). Fix λ > 0 and an integer M ≥ 0. For ε ≥ 0 and r > 0, define
P
k
wk (ε, r) := rk! e−ε(k−M )+ and G(ε, r) := ∞
−ε(k − M )+ is concave
k=0 (k − λ)wk (ε, r). Since k 7→
P
on Z≥0 for every ε ≥ 0, the normalized distribution pk (ε, r) := wk (ε, r)/ j≥0 wj (ε, r) satisfies (1).
On the neighborhood |ε| ≤ 1/2, r ∈ (λ/2, 2λ), the series for G and its first partial derivatives
P
2
k k/2 /k! < ∞ (for a λ-dependent constant C
are uniformly dominated by Cλ ∞
λ
k=0 (k + 1) (2λ) e
absorbing |k − λ| and 1/r ≤ 2/λ), so G is C 1 with G(0, λ) = 0 and
∞
1X
λk
eλ
∂r G(0, λ) =
k(k−λ)
= Varq (X) = eλ > 0,
λ k=0
k!
λ

∂ε G(0, λ) = −eλ Eq (X −λ)(X −M )+ .


By the implicit function theorem, there exist ε0 = ε0 (λ, M ) > 0 and a unique C 1 curve r :
(−ε0 , ε0 ) → (λ/2, 2λ) with r(0) = λ, G(ε, r(ε)) = 0 (so p(M,ε) := p(ε, r(ε)) ∈ ULC(λ) for
ε ∈ [0, ε0 )), and


∂ε G(0, λ)
r′ (0) = −
= Eq (X − λ)(X − M )+ .
(9)
∂r G(0, λ)
(M,ε)

Because pk
→ qk pointwise as ε → 0+ , Scheffé’s lemma gives ∥p(M,ε) − q∥1 → 0. Writing
P
Z(ε) = k≥0 wk (ε, r(ε)), we have Z ′ (0)/Z(0) = r′ (0) − Eq [(X − M )+ ], and therefore for every
k ≥ 0,

d
r′ (0)
(M,ε)
ln pk
=
(k − λ) − (k − M )+ − Eq [(X − M )+ ] .
(10)
dε
λ
ε=0
7


(M,ε)

For Part (b), fix α ∈ (1, ∞) and set F (ε) := ∞
)α . Term-by-term differentiation at
k=0 (pk
(M,ε)
ε = 0 is justified by dominated convergence since pk
≤ C(2λ)k ek/2 /k! uniformly near ε = 0.
α
Multiplying (10) by αqk and summing over k ≥ 0 gives
P


F ′ (0)
r′ (0)
=
EQ(α) [X] − λ + Eq [(X − M )+ ] − EQ(α) [(X − M )+ ]
αFα (λ)
λ

δ(λ, α) 
=−
Eq (X − λ)(X − M )+ + Eq [(X − M )+ ] − EQ(α) [(X − M )+ ].
λ

Choose any integer M ≥ M0 (λ, α) := ⌊λ + λ/δ(λ, α)⌋. Because δ(λ, α) > 0 by Lemma 6,
M + 1 − λ > λ/δ(λ, α) > 0. Since (k − M )+ = 0 for k ≤ M and k − λ ≥ M + 1 − λ > 0
for all k ≥ M + 1, we have Eq [(X − λ)(X − M )+ ] ≥ (M + 1 − λ)Eq [(X − M )+ ]. Dropping
−EQ(α) [(X − M )+ ] < 0 yields
F ′ (0)
δ(λ, α)
< 1−
(M + 1 − λ) Eq [(X − M )+ ] < 0.
αFα (λ)
λ


′

F (0)
1
d
Since Hα = 1−α
ln F with 1 − α < 0, dε
Hα (p(M,ε) )
= (1−α)F
> 0. Thus Hα (p(M,ε) ) >
α (λ)
ε=0
Hα (Pois(λ)) for all sufficiently small ε > 0. Explicit finite-support exact rational witnesses at α = 2
P
are certified in Certificate C7: p = (8/13, 4/13, 1/13) ∈ ULC(6/13) has p2k = 81/169 < F2 (6/13)
with margin exceeding 48/10000, and for integer mean λ = 1, pk ∝ (1, r, r2 /2, r3 /6, (1 − r2 /2 −
P
r3 /3)/3) at r = 51/50 lies in ULC(1) and satisfies p2k < F2 (1) with margin exceeding 5/10000.
For Part (c), if λ ∈ Z≥1 then Jakimiuk et al. [5, Theorem 2] proves that for every ultralog-concave random variable X on Z≥0 with integral mean λ, maxk P(X = k) ≥ P(X = λ) ≥
P(Pois(λ) = λ) = maxk P(Pois(λ) = k), so H∞ (X) ≤ H∞ (Pois(λ)). Conversely, suppose λ > 0
is not an integer, let m := ⌊λ⌋, and let {λ} := λ − m ∈ (0, 1). Because qk /qk−1 = λ/k > 1
for 1 ≤ k ≤ m and < 1 for k ≥ m + 1, m is the unique mode of Pois(λ). Choose any integer
M ≥ ⌊λ + λ/{λ}⌋ ≥ m. Then (m − M )+ = 0, so substituting k = m into (10) and using
m − λ = −{λ} gives


{λ} 
d
ln p(M,ε)
=−
Eq (X − λ)(X − M )+ + Eq [(X − M )+ ]
m
dε
λ
ε=0


{λ}
≤ 1−
(M + 1 − λ) Eq [(X − M )+ ] < 0.
λ

Since ∥p(M,ε) − q∥∞ ≤ ∥p(M,ε) − q∥1 → 0 as ε → 0+ , for all sufficiently small ε > 0 we have
(M,ε)
(M,ε)
pm
= maxk≥0 pk
< qm , whence H∞ (p(M,ε) ) > H∞ (Pois(λ)). As an exact rational witness,
p = (1/6, 1/3, 1/3, 1/6) ∈ ULC(3/2) satisfies max pk = 1/3 < 32 e−3/2 with margin exceeding
13/10000 (Certificate C7 and Lean ulc_3_2_counterexample), while Bern(1/2) ∈ ULC(1/2) has
max pk = 1/2 < e−1/2 .

3

Proof of Theorem 2 (Exact Schur Majorization Threshold)
(n)

n
k
n−k for 0 ≤ k ≤ n (and b(n) = 0
k
k (λ/n) (1 − λ/n)
P
(n)
(n+1)
for k > n), dk := bk − bk
, and D(c) := ck=0 dk = P(Bn (λ) ≤ c) − P(Bn+1 (λ) ≤ c). We first

Throughout Sections 3 and 4, write bk

:=

record three elementary rational logarithm bounds whose exact derivative numerators are verified
in Certificate C1 and Lean 4.36.0.

8


Lemma 7 (Elementary Rational Logarithm Bounds).
u(6 + 3u)
< ln(1 + u) < u
6 + 6u + u2
u(6 − 3u)
ln(1 − u) < −
6 − 6u + u2
2v 3
2v 3
2v +
< ln(1 + u) = 2 artanh(v) < 2v +
,
3
3(1 − v 2 )

v :=

u
2+u

(∀u > 0),

(11)

(∀u ∈ (0, 1)),

(12)

(∀u > 0).

(13)

Proof. Each difference vanishes at 0, and direct differentiation gives
u(6 + 3u)
u4
d
ln(1 + u) −
=
>0
du
6 + 6u + u2
(1 + u)(6 + 6u + u2 )2


u(6 − 3u)
d
u4
−
−
ln(1
−
u)
=
>0
du 6 − 6u + u2
(1 − u)(6 − 6u + u2 )2


d
2v 3
4v 4
>0
2v +
− 2 artanh(v) =
2
dv
3(1 − v )
3(1 − v 2 )2
"

(u > 0),
(u ∈ (0, 1)),

#

while 2 artanh(v) =

(v ∈ (0, 1)),

P∞ 2v2j+1
> 2v + 2 v 3 for v ∈ (0, 1).
j=0 2j+1

3

√
Lemma 8 (Discrete Heat Generator and Failure Outside {1} ∪ [ 2, ∞)). Fix λ > 0. For every
fixed integer k ≥ 0, as n → ∞,


1
λ2
qk (λ) 2λk − k(k − 1) − λ2 + Ok,λ (n−2 ) = −
qk − 2qk−1 + qk−2 + Ok,λ (n−2 ),
2n
2n
(14)
with the convention q−1 = q−2 = 0. Consequently, for any integers 0 ≤ a ≤ b,
(n)

bk − qk (λ) =

lim 2n

n→∞

b
X
(n)

bk − qk (λ) = λ2 (qa−1 − qa−2 ) + (qb−1 − qb ) .


(15)

k=a

In particular, if λ ∈ (0, 1) ∪ (1,
for all sufficiently large n.

√

2), then both Bn (λ) ̸≻Schur Pois(λ) and Bn (λ) ̸≻Schur Bn+1 (λ)

Proof. For fixed k ≥ 0 and n > max(k, λ),
(n)

ln

k−1
X
bk
j
=λ+
ln 1 −
qk (λ)
n
j=0


+ (n − k) ln 1 −

λ
n


=


1
2λk − k(k − 1) − λ2 + Ok,λ (n−2 ).
2n

Exponentiating gives the first equality in (14). Using λqk−1 = kqk and λ2 qk−2 = k(k −
1)qk yields the discrete heat identity qk (2λk − k(k − 1) − λ2 ) = −λ2 (qk − 2qk−1 + qk−2 ),
which telescopes over k ∈ {a, . . . , b} to (15) (both identities are formalized in Lean 4.36.0
as discrete_heat_generator_identity and discrete_heat_telescoping).
(n) (n)
(n)
(n)
nλ
λ
Now assume λ ∈ (0, 1). For every n > 1−λ
, b1 /b0 = n−λ
< 1 and bk+1 /bk decreases in
k, so 0 is the unique mode of Bn (λ), Bn+1 (λ), and Pois(λ). Since x 7→ (1 − λ/x)x is strictly
(n)
(n+1)
λ
increasing on (λ, ∞) with limit e−λ , we have b0 < b0
< q0 for all n > 1−λ
, violating top-1
majorization against both Bn+1 (λ) and Pois(λ).
√
2
Next assume λ ∈ (1, 2). Then q1 = λe−λ > q0 = e−λ > λ2 e−λ = q2 > q3 > · · · , and for
(n)

Bn (λ) we have b1
(n)

(n)

> b0

(n)

for all n ≥ 2, b1

(n)

> b2

for all n ≥ 3, and

(n)

⇐⇒ 2(n − λ)2 > n(n − 1)λ2 ⇐⇒ (2 − λ2 )n2 − (4λ − λ2 )n + 2λ2 > 0,
√
√ −
2
which holds for every n > 4λ−λ
(giving the onset scaling Θ(( 2−λ)−1 ) as λ → 2 ). Thus {0, 1}
2−λ2
b0

> b2

2

is the unique top-2 set of Bn (λ), Bn+1 (λ), and Pois(λ) for all n > max 3, 4λ−λ
. Taking a = 0, b =
2−λ2
9


(n)

(n)

1 in (15) gives limn→∞ 2n (b0 + b1 ) − (q0 + q1 ) = λ2 (1 − λ)e−λ < 0, so Bn (λ) ̸≻Schur Pois(λ)
for all sufficiently large n. For consecutive comparisons, define h(x) := (1 − λ/x)x−1 (λ + 1 − λ/x)
(n)
(n)
for x > λ, so h(n) = b0 + b1 . Differentiating directly yields
h′ (x)
λ
= ln 1 −
h(x)
x


+


λ2 (λ − 1)
λ(x − 1)
λ
 =
+ Oλ (x−3 )
+
x(x − λ) x x(λ + 1) − λ
2(λ + 1)x2

(x → ∞).

2

(λ−1)
Because λ > 1, the leading coefficient λ2(λ+1)
is strictly positive, so h′ (x) > 0 for all sufficiently
(n)

(n)

(n+1)

large x. Hence b0 + b1 = h(n) < h(n + 1) = b0
Bn (λ) ̸≻Schur Bn+1 (λ) for all sufficiently large n.

(n+1)

+ b1

for all sufficiently large n, proving

Before proving sufficiency in Theorem 2, we give a self-contained proof of the consecutivebinomial cumulative distribution comparison (cf. Hoeffding [4, Theorem 4] and Anderson and
Samuels [1]) in the exact strict form required by Theorems 2 and 3.
Lemma 9 (Strict Consecutive-Binomial CDF Comparison). Let λ > 0 be real, let n > λ be an
integer, and let c ∈ {0, . . . , n} be an integer. Then
D(c) < 0

whenever c ≤ λ − 1,

D(c) > 0

whenever c ≥ λ.

(16)

Proof. At c = n, D(n) = 1 − 1 − (λ/(n + 1))n+1 = (λ/(n + 1))n+1 > 0, so assume 0 ≤ c ≤ n − 1.

P
Set N := n + 1 ≥ 2 and consider f (p) := P N
i=1 Bern(pi ) ≤ c on the compact polytope
P
K := {p ∈ [0, 1]N : N
i=1 pi = λ}. We claim that whenever λ ≤ c ≤ N − 1, the uniform vector
u := (λ/N, . . . , λ/N ) is the unique global minimizer of f on K.
P
For any p ∈ K and any pair i ̸= j, let S := ℓ̸=i,j Bern(pℓ ) with mass function sk := P(S = k)
(s−1 = 0). Conditioning on S yields the identity


f (p) = P(S ≤ c) − (pi + pj )sc + pi pj (sc − sc−1 ).

(17)

Holding pi + pj fixed, moving (pi , pj ) closer together strictly increases pi pj , while pushing them
apart strictly decreases pi pj . Suppose for contradiction that there exists a global minimizer
p′ ∈ K with p′ ̸= u. If p′ has two distinct interior coordinates 0 < p′i < p′j < 1, then (17) forces
sc = sc−1 (else either equalizing or separating strictly lowers f ), and pushing (p′i , p′j ) apart until
one hits {0, 1} preserves f while strictly increasing the number of {0, 1} coordinates. Thus the
set of global minimizers having at least one coordinate in {0, 1} is non-empty; choose a minimizer
p∗ in this set maximizing the number of coordinates in {0, 1}. By the same argument, all interior
coordinates of p∗ must be equal, so up to permutation p∗ = (1a , rm , 0b ) with a + m + b = N ,
a + b ≥ 1, r ∈ (0, 1), and a + mr = λ. Observe that f (u) < 1 because c ≤ N − 1 and λ > 0.
If m = 0, then X = a = λ ≤ c deterministically, so f (p∗ ) = 1 > f (u), impossible. If m = 1,
then a + r = λ ≤ c with a ∈ Z and r > 0 forces c ≥ a + 1, so X ≤ a + 1 ≤ c deterministically
and f (p∗ ) = 1, impossible. Hence m ≥ 2, and likewise c ≤ a + m − 1 (else X ≤ a + m ≤ c
deterministically).
• If a ≥ 1: apply (17) to (1, r), where S = (a − 1) + Bin(m − 1, r). If c = a + m − 1, then
S ≤ c − 1, so sc = 0 < sc−1 . If a ≤ c ≤ a + m − 2, then
sc
sc−1

=

(m − 1 − c + a)r
< 1 ⇐⇒ mr < c − a + 1 ⇐⇒ λ < c + 1,
(c − a + 1)(1 − r)

which holds strictly since c ≥ λ. Hence sc − sc−1 < 0, so replacing (1, r) by (1 − ε, r + ε)
strictly lowers f , contradicting minimality of p∗ .
• Hence a = 0 and b ≥ 1, with m ≥ 2, mr = λ, and λ ≤ c ≤ m − 1. Apply (17) to (r, 0),
(m−c)λ
sc
where S = Bin(m − 1, r) satisfies sc−1
= (m−c)r
c(1−r) = c(m−λ) . If c > λ, then sc < sc−1 strictly,
10


so replacing (r, 0) by (r/2, r/2) strictly lowers f , contradiction. If c = λ (an integer with
1 ≤ c ≤ m − 1), then sc = sc−1 , so replacing (r, 0) by (r/2, r/2) preserves f and produces
(rm−1 , r/2, r/2, 0b−1 ). Now apply (17) to a pair (r, r/2) in this vector; the remaining sum
is Se = Y + Bern(r/2) with Y ∼ Bin(m − 2, r) (yk := P(Y = k)). Because r = c/m and
c−1
0 ≤ c − 1 ≤ m − 2, we have yc−1 > 0, yc = m−1−c
m−c yc−1 , and yc−2 = c yc−1 (valid also at
c = 1 since y−1 = 0), whence
c
s̃c − s̃c−1
= 1−
yc−1
2m


1
−
m−c


c 1
+
2m c

 

=−

1
< 0.
2(m − c)

Replacing (r, r/2) by (3r/4, 3r/4) therefore strictly lowers f , contradicting minimality of
p∗ .
This proves that u is the unique global minimizer of f on K. Evaluating at p = (λ/n, . . . , λ/n, 0) ∈
K \ {u} yields D(c) = f (p) − f (u) > 0 for all λ ≤ c ≤ n − 1.
Finally, if 0 ≤ c ≤ λ − 1, apply the result just proved to the complemented variables
p̃i := 1 − pi , mean λ̃ := N − λ ∈ (0, N ), and threshold c̃ := N − 1 − c = n − c. Writing
Xn ∼ Bn (λ), Xn+1 ∼ Bn+1 (λ), and their complemented sums X̃n := (n + 1) − Xn = 1 + (n − Xn )
(corresponding to p̃ := (1 − λ/n, . . . , 1 − λ/n, 1)) and X̃n+1 := (n + 1) − Xn+1 (corresponding to
ũ := (1 − λ/N, . . . , 1 − λ/N )), we have λ̃ = n + 1 − λ ≤ n − c = c̃ ≤ n = N − 1 and p̃ ̸= ũ, whence


D(c) = 1 − P(X̃n ≤ c̃) − 1 − P(X̃n+1 ≤ c̃) = f˜(ũ) − f˜(p̃) < 0.
(n)

(n+1)

We now verify the sign pattern of dk = bk − bk
satisfies
rk+1
n−k
n+1−λ
=
·
rk
n+1−k
n−λ

(n)

(n+1)

for n > λ. The ratio rk := bk /bk
(0 ≤ k ≤ n − 1),

which is strictly decreasing in k, while r0 = (1 − λ/n)n /(1 − λ/(n + 1))n+1 < 1 and rn+1 = 0 < 1.
P
Since n+1
k=0 dk = 0, the sequence dk has exact sign pattern (−, +, −): there exist integers
1 ≤ k1 ≤ k2 ≤ n such that
dk < 0 for k < k1 ,

dk ≥ 0 for k1 ≤ k ≤ k2 ,

dk < 0 for k > k2 .

(18)

Our next lemma proves that every mode of Bn+1 (λ) lies inside [k1 , k2 ] whenever λ ≥ 1.
Lemma 10 (Mode Dominance Lemma). Let λ ≥ 1 and let n > λ be an integer. For every
(n)
(n+1)
mode m∗ of Bn+1 (λ) (so m∗ ∈ {⌊λ⌋, ⌈λ⌉}), one has bm∗ ≥ bm∗ , with equality if and only if
(n, λ, m∗ ) = (2, 3/2, 1). In particular, m∗ ∈ [k1 , k2 ].
(n+1)

(n+1)

λ
λ
Proof. Since bj
/bj−1 = n+2−j
j
n+1−λ , the condition that j is a mode of Bn+1 (λ) is λ + n+1 −
λ
1 ≤ j ≤ λ + n+1
. Hence m∗ ∈ {⌊λ⌋, ⌈λ⌉}. We treat both cases directly using the exact log-ratio
formula
(n)

ln

1
= n ln 1 +
(n+1)
n
bj
bj


+ ln(n + 1 − j) − (n + 1 − j) ln(n + 1 − λ) + (n − j) ln(n − λ). (19)

Subcase A: m∗ = b := ⌊λ⌋ ≥ 1. Write k := n − b ≥ 1 and t := λ − b ∈ [0, 1). Since b is a mode
(n+1)
(n+1)
k+1
of Bn+1 (λ), bb+1 ≤ bb
, which simplifies to t ≤ b+k+2
. In terms of (b, k, t), equation (19)
reads
1
Φlo (b, k, t) := (b + k) ln 1 +
b+k


+ ln(k + 1) − (k + 1) ln(k + 1 − t) + k ln(k − t).

11


−t
Differentiating with respect to t gives ∂t Φlo = (k+1−t)(k−t)
≤ 0, and x 7→ x ln(1 + 1/x) is strictly
k+1
increasing on (0, ∞). Hence for fixed k ≥ 1, Φlo (b, k, t) is minimized over b ≥ 1 and t ∈ [0, b+k+2
]
k+1
at b = 1 and t = k+3 , where direct substitution simplifies identically to

Φlo

k+1
1, k,
k+3


2
= ln 1 +
k+1


2
− k ln 1 + 2
.
k + 2k − 1


At k = 1 (corresponding to n = 2, λ = 3/2, m∗ = 1), this equals ln 2 − ln 2 = 0, giving the unique
(2)
(3)
equality case b1 (3/2) = b1 (3/2) = 3/8. For k = 2 + m (m ≥ 0), applying Lemma 7(13) with
y1 := k + 2 (v1 = 1/y1 ) for the lower bound and y2 := k 2 + 2k (v2 = 1/y2 ) for the upper bound
yields
Φlo


k+1
1, k,
k+3


2
2
2
2
>
+ 3 −k
+
y1 3y1
y2 3y2 (y22 − 1)
2m6 + 36m5 + 262m4 + 980m3 + 1966m2 + 1972m + 752
=
> 0,
3y13 y2 (y22 − 1)


where every coefficient of the numerator and denominator is strictly positive (Certificate C2 and
Lean lower_mode_poly_pos).
Subcase B: m∗ = a := ⌈λ⌉ ≥ 1 (with λ < a). Write k := n − a ≥ 0 and s := a − λ ∈ (0, 1).
(n+1)
(n+1)
(a) (a+1)
a
The mode condition ba
≥ ba−1 simplifies to s ≤ a+k+2
. If k = 0 (n = a), then ba /ba
=
a
(1 + 1/a)a /(1 + s) ≥ 2/(1 + a+2
) > 1. For k ≥ 1, equation (19) gives


Φhi (a, k, s) := (a + k) ln 1 +

1
a+k


− k ln 1 +

1
k+s


− ln 1 +

s
.
k+1


−s
a
Differentiation yields ∂s Φhi = (k+s)(k+1+s)
. Writing
< 0, so Φhi is minimized at s = smax := a+k+2
a = 1 + A and k = 1 + K (A, K ≥ 0) and applying (11) to the first and third terms and (13) to
the second term produces an explicit rational lower bound whose degree-9 numerator polynomial
in (A, K) has 48 strictly positive integer terms and minimum coefficient 72, and whose factored
denominator is manifestly positive (displayed in full in Appendix A and verified in Certificate C3).
Hence Φhi (a, k, s) > 0.

Proof of Theorem 2. We prove (1) ⇒ (2) ⇒ (3) ⇒ (1). For (1) ⇒ (2), transitivity gives
Bn (λ) ≻Schur BN (λ) for all N > n; since BN (λ) → Pois(λ) in ℓ1 as N → ∞ and for each fixed
m ≥ 1 the top-m sum is ℓ1 -continuous, passing to N → ∞ yields Bn (λ) ≻Schur
√ Pois(λ) for
all n ≥ ⌈λ⌉. The implication (2) ⇒ (3) and the final assertion on (0, 1) ∪ (1, 2) follow from
Lemma 8.
√
It remains to prove (3) ⇒ (1). Fix λ ∈ {1} ∪ [ 2, ∞) and an integer n ≥ ⌈λ⌉. If n = λ ∈ Z≥1 ,
then Bλ (λ) = δλ trivially majorizes Bλ+1 (λ), so assume n > λ. Because Bn+1 (λ) is log-concave
and hence unimodal, for each m ∈ {1, . . . , n + 1} there exists a contiguous top-m index set
Im = {a, . . . , b} of Bn+1 (λ) containing a mode m∗ of Bn+1 (λ). To prove Bn (λ) ≻Schur Bn+1 (λ),
P
it suffices to verify k∈Im dk ≥ 0 for one such contiguous top-m set Im for each m (since
P
(n)
(n)
k∈Im bk ).
j=1 b[j] ≥

Pm

(n+1)

Case λ = 1 (n ≥ 2). Here b1
(n+1)

(n+1)

1 n
1 n+1
= (1− n+1
) > (1− n+1
)
= b0
(n)

(n+1)

n
1 n−1
> 2(n+1)
(1− n+1
)
=

b2
> · · · . For m = 1, I1 = {1} has b1 > b1
by Lemma 10. For every m ≥ 2,
P
Im = {0, 1, . . .√
, m − 1} has m − 1 ≥ 1 = λ, so k∈Im dk = D(m − 1) > 0 by Lemma 9.
Case λ ≥ 2 (n > λ). By Lemma 10, m∗ ∈ Im ∩ [k1 , k2 ], so the two intervals Im = [a, b] and
[k1 , k2 ] overlap. There are four exhaustive configurations:
Configuration 1 (Im ⊆ [k1 , k2 ]). Every term dk for k ∈ Im is non-negative by (18), so
P
k∈Im dk ≥ 0.
P
Configuration 2 ([k1 , k2 ] ⊆ Im ). Every term dk for k ∈
/ Im is negative by (18), so k∈Im dk =
P
− k∈I
/ m dk ≥ 0.
12


Configuration 3 (k1 < a ≤ k2 < b). If a ≤ λ, then a − 1 ≤ λ − 1, so D(a − 1) < 0 by
P
P
Lemma 9; since dk < 0 for k > b > k2 , we obtain bk=a dk = −D(a − 1) + n+1
k=b+1 (−dk ) > 0.
Suppose instead that a > λ. Since a ≤ m∗ ≤ ⌈λ⌉, we must have a = ⌈λ⌉ = m∗ , and because
(n+1)
(n+1)
Im = {a, . . . , b} is a top-m set with b > a and a − 1 ∈
/ Im , we must have ba+1 ≥ ba−1 . We split
into two subcases:
• Subcase 3a (a = n, b = n + 1, I2 = {n, n + 1}). Writing u := n + 1 − λ ∈ (1, 2), the condition
(n+1)
(n+1)
bn+1 ≥ bn−1 becomes λ2 ≥ n(n+1)
u2 , i.e. u ≤ √n+1
. Then
2
1+

(n+1)

bn

(n+1)

+ bn+1
(n)

bn

n(n+1)/2

1+ √ n
n
nλ
u
1 + n+1
n + 1 − n+1
1+ n(n+1)/2
=
≤
.
=
n
n
(1 + 1/n)
(1 + 1/n)
(1 + 1/n)n

For n = 2, 3 this numerator is strictly less than (1 + 1/n)n by √
exact rational arithmetic
n
√
< 1 + 2 < (5/4)4 ≤ (1 + 1/n)n
(Certificate C4), and for n ≥ 4 we have 1 +
1+

n(n+1)/2

(certified via ((5/4)4 −1)2 = 3692 /2562 > 2 in Certificate C4 and Lean case3a_four_bound).
P
(n)
(n+1)
(n+1)
Hence bn > bn
+ bn+1 , so k∈I2 dk > 0.
• Subcase 3b (a < n, so k := n − a ≥ 1). We show this subcase is empty by proving da+1 > 0,
contradicting b > k2 once b = a + 1. First, setting s := a − λ ∈ (0, 1), we have λ < a and
n + 1 − λ > k + 1, so
(n+1)

k(k + 1)(k + 2)
=
(n+1)
a(a + 1)(a + 2)
b
ba+2
a−1


λ
n+1−λ

3

<

a2
(k + 1)2 − 1
·
<1
(a + 1)(a + 2)
(k + 1)2

(Lean case3b_neighbor_ratio), which forces b = a + 1 since a − 1 ∈
/ Im . Second, the
(n+1)
(n+1)
condition ba+1 ≥ ba−1 is equivalent to (k + 1)(k + 2)(a − s)2 ≥ a(a + 1)(k + 1 + s)2 .
Because s > 0, this gives (k + 1)(k + 2)a2 > a(a + 1)(k + 1)2 , hence a ≥ k + 2. Expanding
a(a + 1)(k + 1 + s)2 − (k + 1)(k + 2)(a − s)2 ≤ 0 gives
−a(k + 1)(a − k − 1) + 2s a(k + 1)(a + k + 3) + s2 a(a + 1) − (k + 1)(k + 2) ≤ 0.


Since a ≥ k +2, the s2 coefficient is strictly positive; dropping it and dividing by a(k +1) > 0
yields
a−k−1
a−k−1
s<
<
=: sub .
2(a + k + 3)
2(a + k + 2)
By (19) at j = a + 1,
(n)

1
ln (n+1) = (a + k) ln 1 +
a+k
b
ba+1
a+1


1
− (k − 1) ln 1 +
k+s


1+s
− ln 1 +
,
k


−1−s
whose s-derivative is (k+1+s)(k+s)
< 0, so it is minimized at s = sub . Writing k = 1 + K and
a = k + 2 + A (K, A ≥ 0) and applying (11) to the first term and (13) to the second and
third terms produces a rational lower bound (Appendix A, Certificate C4) whose degree-13
numerator in (K, A) has 90 strictly positive integer terms (min = 4608) and manifestly
positive factored denominator. Hence da+1 > 0, contradicting b = a + 1 > k2 .

Configuration 4 (a < k1 ≤ b < k2 ). If b ≥ λ, then D(b) > 0 by Lemma 9; since dk < 0 for
P
P
k < a < k1 , we have bk=a dk = D(b) + a−1
k=0 (−dk ) > 0. Suppose instead that b < λ. Since
b ≥ m∗ ≥ ⌊λ⌋, we must have b = ⌊λ⌋ = m∗ . Because a < k1 ≤ b and b + 1 ∈
/ Im , we must have
(n+1)
(n+1)
bb−1 ≥ bb+1 .
√
• If b = 1: since λ ≥ 2 and n ≥ 2, we have n(n + 1)λ2 ≥ 2n(n + 1) > 2n2 > 2(n + 1 − λ)2
(n+1) (n+1)
(n+1)
(n+1)
n(n+1)λ2
(Lean case4_b1_ratio), so b2
/b0
= 2(n+1−λ)
≥ b2
.
2 > 1, contradicting b0
13


• If b ≥ 2: write k := n − b ≥ 1 and t := λ − b ∈ (0, 1). First,
(n+1)

bb+1

=
(n+1)
bb−2

(k + 1)(k + 2)(k + 3)
(b − 1)b(b + 1)


b+t
k+1−t

3

>

(k + 2)(k + 3)
b2
·
>1
(k + 1)2
b2 − 1

(Lean case4_neighbor_ratio), which forces a = b − 1 (so I2 = {b − 1, b}) since b + 1 ∈
/ Im .
(n+1)
(n+1)
Second, the inequality bb−1 ≥ bb+1 is equivalent to b(b+1)(k+1−t)2 ≥ (k+1)(k+2)(b+t)2 ,
which for t > 0 forces k ≥ b (in particular k ≥ b − 1). Expanding (k + 1)(k + 2)(b + t)2 − b(b +
k+1−b
k+1−b
1)(k+1−t)2 ≤ 0 and dropping the positive t2 term yields t < 2(b+k+3)
=: tub < 12 .
< 2(b+k+2)
Now write
(n)
(n)
bb−1 + bb
cn (t)
= Φlo (b, k, t) + ln
ln (n+1)
,
(n+1)
cn+1 (t)
b
+b
b−1

b

b(k−t)
b(k+1−t)
where cn (t) := 1 + (k+1)(b+t)
and cn+1 (t) := 1 + (k+2)(b+t)
. Substituting b = 2 + B,
T
k = 1 + B + D (B, D ≥ 0), and t = 2(1+T
) (T > 0, covering all t ∈ (0, 1/2)), the negative
∂
t-derivative − ∂t
Φlo + ln(cn /cn+1 ) has a numerator with 90 strictly positive integer terms
(min = 64) and strictly positive denominator (Appendix A, Certificate C5). Hence the
log-ratio is strictly decreasing in t on (0, 1/2) and minimized at t = tub . At t = tub ,
1
t
w := cn+1 /cn − 1 > 0 (Appendix A); rewriting Φlo = (b + k) ln(1 + b+k
) + ln(1 + k+1−t
)−
1
k ln(1 + k−t
) and applying (11), (13), and − ln(1 + w) ≥ −w gives a rational lower bound
whose degree-15 numerator in (B, D) has 133 strictly positive integer terms (min = 6480)
and manifestly positive factored denominator (Appendix A, Certificate C5). Therefore
(n)
(n)
(n+1)
(n+1)
bb−1 + bb > bb−1 + bb
, completing Configuration 4 and Theorem 2.


4

Proof of Theorem 3 (Binomial Rényi-Entropy Phase Diagram)

We first note that for every λ > 0, every n ≥ ⌈λ⌉, and every k ∈ {0, . . . , n},
λ
(n)
bk =

k k−1
Y

k! j=0

j
1−
n


λ
1−
n

n−k

≤

λk
= eλ qk (λ).
k!

(20)

Because qk (λ)α and qk (λ)| ln qk (λ)| are summable over k ≥ 0 for every α ∈ (0, ∞), dominated
convergence gives Hα (Bn (λ)) → Hα (Pois(λ)) as n → ∞ for every α ∈ (0, ∞) (and for α = ∞ by
ℓ1 → ℓ∞ convergence via Scheffé’s lemma).

4.1

√
Proof of Part (a): Monotonicity and Strict Separation on (1, 2)

Proof of Theorem 3(a). Fix λ > 0 and an integer n ≥ ⌈λ⌉. If n = λ, then Bn (λ) = δn has
Hα (Bn (λ)) = 0 < Hα (Bn+1 (λ)) for every α ∈ (0, ∞], so assume n > λ.
First suppose α ∈ (0, 1] (for any λ > 0; this reflects the classical convex ordering Bn (λ) ≤cx
(n)
(n+1)
Bn+1 (λ) [12, 13]). By (18), dk = bk − bk
has zero total mass, zero first moment, and
sign pattern (−, +, −) on the finite support {0, . . . , n + 1}. For any function ϕ discreteconvex on {0, . . . , n + 1}, the finite-support affine secant argument (exact integer form in
P
Lean discrete_karlin_yu_nonpos) gives n+1
k=0 ϕ(k)dk ≤ 0. When α ∈ (0, 1) (β := 1 − α),
(n+1) −β
ϕ(k) := (bk
) satisfies
ϕ(k + 1)ϕ(k − 1)
=
ϕ(k)2


k+1 n+2−k
·
k
n+1−k

β

>1

(1 ≤ k ≤ n),
(n+1)

(n)

so ϕ is strictly discrete-convex on {0, . . . , n+1} by AM-GM, giving n+1
)α − nk=0 (bk )α ≥
k=0 (bk
(n+1)
Bα (Bn (λ)∥Bn+1 (λ)) > 0 and hence Hα (Bn (λ)) < Hα (Bn+1 (λ)). When α = 1, ϕ(k) := − ln bk
P

14

P


n+2−k
satisfies ϕ(k + 1) − 2ϕ(k) + ϕ(k − 1) = ln k+1
> 0 (1 ≤ k ≤ n), yielding H1 (Bn+1 (λ)) −
Pn+1 k n+1−k
H1 (Bn (λ)) = DKL (B
(λ)∥B
(λ))
−
ϕ(k)d
≥
D
n+1
KL (Bn (λ)∥Bn+1 (λ)) > 0.
k
k=0
√n
For λ ∈ {1} ∪ [ 2, ∞) and α ∈ (1, ∞], Theorem 2 gives Bn (λ) ≻Schur Bn+1 (λ). Since Bn (λ)
and Bn+1 (λ) have different support sizes (n + 1 versus n + 2), they are not rearrangements of one
another; strict convexity of t 7→ tα therefore gives Hα (Bn (λ)) < Hα (Bn+1 (λ)) for all α ∈ (1, ∞).
(2)
(3)
For α = ∞, strictness follows from Lemma 10, with the sole tie b1 (3/2) = b1 (3/2) = 3/8
(2)
(2)
strictly dominated by
√maxk bk (3/2) = b2 (3/2) = 9/16 > 3/8.
Now fix λ ∈ (1, 2) and an integer n ≥ 2. At α = ∞, let m∗ be any mode of Bn+1 (λ);
(n)
(n)
(n+1)
(n+1)
by Lemma 10 (since λ ̸= 3/2), maxk bk ≥ bm∗ > bm∗ = maxk bk
, whence H∞ (Bn (λ)) <
H∞ (Bn+1 (λ)).
(n+1)
(n+1)
Now fix α ∈ (1, ∞) and set γ := α − 1 > 0. If b0
≤ b2
, then I2 = {1, 2} is a valid
(n+1)
(n+1)
contiguous top-2 set of Bn+1 (λ) (even in the tie case b0
= b2
), and √
the Configuration 1 to
Configuration 4 proof of Theorem 2 applies verbatim (the sole place λ ≥ 2 entered Theorem 2
was Configuration 4 with b = 1, to rule out I2 = {0, 1}), yielding Bn (λ) ≻Schur Bn+1 (λ) and
hence Hα (Bn (λ)) < Hα (Bn+1 (λ)).
√
(n+1)
(n+1)
Assume therefore that b0
> b2
. Since 1 < λ < 2 < 3/2 and n ≥ 2, we have
(n+1) (n+1)
(n+1) (n+1)
nλ
b1
/b0
= (n+1)λ
/b1
= 2(n+1−λ)
< 1 (since (n + 2)λ < 23 (n + 2) ≤
n+1−λ > λ > 1 and b2
2n + 2 for n ≥ 2). Hence the strict decreasing order of Bn+1 (λ) is (π(1), π(2), π(3), . . . ) =
P
(n)
(n+1)
(1, 0, 2, 3, . . . , n+1). Write Sm := m
. Then
j=1 dπ(j) for the top-m partial sums of dk = bk −bk


(n)

(n+1)

S1 = b1 − b1
> 0 by Lemma 10, and for every m ≥ 3, {π(1), . . . , π(m)} = {0, 1, . . . , m − 1}
has m − 1 ≥ 2 > λ, so Sm = D(m − 1) > 0 by Lemma 9 (with Sn+2 = 0). By convexity of t 7→ tα
on [0, ∞) and Abel summation by parts,
n+1
X

(n)

(n+1) α 

(bk )α − (bk

)

≥α

k=0

n+1
X

(n+1) γ

(bk

) dk = α

≥α

(n+1)

(n+1)

(bπ(m) )γ − (bπ(m+1) )γ Sm


m=1

k=0

h

n+1
X

(n+1) γ
(n+1) γ 
(b1
) − (b0
) S1 +

(n+1) γ

(b0

(n+1) γ 

) − (b2

i

) S2 .

If S2 ≥ 0, the right-hand side is strictly positive immediately. Suppose S2 < 0. Factoring out
(n+1) γ
(n+1) (n+1)
(b0
) > 0 and applying uγ − 1 ≥ γ ln u (for u := b1
/b0
> 1) and 1 − v −γ ≤ γ ln v (for
(n+1) (n+1)
v := b0
/b2
> 1) gives
n+1
X

1
(n+1) γ

αγ(b0
(n+1)

Since b1
obtain

(n+1)

/b0

)

(n+1)

(n)

(n+1) α 

(bk )α − (bk

)

≥ S1 ln

k=0
(n+1)

= (n+1)λ
n+1−λ > λ (S1 > 0) while b0

(n+1)

(n+1)

b0
+ S2 ln (n+1)
.
(n+1)
b0
b2

(n+1)

/b2

2
2
S1 ln (n+1) + S2 ln (n+1) > S1 ln λ + S2 ln 2 = ln
λ
λ
b
b
b1

b0

0

2

(n+1)

b1


2

= 2(n+1−λ)
< λ22 (S2 < 0), we
n(n+1)λ2


Gc (n) − Gc (n + 1) ,


2

)
where c(λ) := ln(2/λ
ln(2/λ) ∈ (0, 1) and

λ
Gc (x) := λ 1 −
x


x−1

λ
+c 1−
x


x

λ
= 1−
x


x−1 

λ
λ+c 1−
x


Differentiating gives
d
λ
ln Gc (x) = ln 1 −
dx
x


+

λ(x − 1)
cλ
.
+
x(x − λ) x x(λ + c) − cλ
15

(x ≥ 2).


∂
c
λx
Since ∂c
x(λ+c)−cλ = (x(λ+c)−cλ)2 > 0, replacing c(λ) by any strictly larger upper bound c̄(λ) >
√
2
c(λ) strictly increases the right-hand side. On (1, 2), c(λ) < c̄(λ) := 2−λ
is equivalent to
2−λ
√
2
2
f (λ) := (λ − λ) ln 2 − (λ − 2λ + 2) ln λ < 0. We have f (1) = f ( 2) = 0, and f ′′ (λ) =
2
2 ln(2/λ)
f ′′′ (λ) =√−2/λ − 2/λ2 − 4/λ3 < 0, so f ′′ is strictly decreasing
√ − 3 + 2/λ + 2/λ satisfies
√
′′
on [1, 2] with minimum
> 0 (Certificate C6). Hence f is
√ f ( 2) = ln 2 + 2 − 2 > 107/1000 √
strictly convex on [1, 2] and therefore strictly negative on (1, 2).
Substituting c = c̄(λ), bounding ln(1−λ/x) from above
√ by Lemma 7(12) with u = λ/x ∈ (0, 1),
and setting x = 2 + y (y ≥ 0) and λ = 1 + t (t ∈ (0, 2 − 1) ⊂ (0, 1/2)), we obtain the exact
rational identity

(1 + t)2 P3 (t)y 3 + P2 (t)y 2 + P1 (t)y + P0 (t)
d
ln Gc(λ) (x) < −
,
dx
D(y, t)


with denominator
D(y, t) := (y + 2)(y + 1 − t) 6(y + 2)(y + 1 − t) + (1 + t)2 (1 − t)(3 − t2 ) + 2y(1 − t − t2 ) .


Every factor of D(y, t) is strictly positive for y ≥ 0 and t ∈ (0, 1/2) (since 1 − t − t2 > 1/4 > 0,
Lean abel_den_factor_pos), while the four numerator polynomials admit the explicit positive
decompositions
P3 (t) = 6t2 > 0,
P2 (t) = 1 − 3t + 25t2 − 7t3 = (1 − 2t)2 + t + 7t2 (3 − t) > 0,
P1 (t) = 3 − 11t + 35t2 − 21t3 + 2t4 = 3(1 − 2t)2 + t + 2t2 + 21t2 (1 − t) + 2t4 > 0,
P0 (t) = 2 − 10t + 18t2 − 14t3 + 4t4 = 2(1 − 2t)(1 − t)3 > 0
(verified in Certificate C6; in addition, the homogenized integer identities q d Pj (p/q) > 0 for
0 < 2p < q are formalized in Lean as abel_P3_pos through abel_P0_pos, and under the Möbius
T
3
map t = 2(1+T
) (T > 0) the bivariate numerator P3 (t)y + · · · + P0 (t) clears to a polynomial in
(y, T ) with 25 strictly positive integer terms and minimum coefficient 36, providing an independent
P (n)
P (n+1) α
check in Certificate C6). Hence Gc(λ) (n) > Gc(λ) (n + 1), which gives (bk )α > (bk
) and
Hα (Bn (λ)) < Hα (Bn+1 (λ)) for all α ∈ (1, ∞) and n ≥ 2. Convergence to Hα (Pois(λ)) follows
from (20), and Bn (λ) ̸≻Schur Bn+1 (λ) for all large n follows from Lemma 8.

4.2

Proof of Part (b): Second-Order Asymptotics and Critical Curve α∗ (λ)

Proof of Theorem 3(b). Fix any λ > 0 and α ∈ (0, 1) ∪ (1, ∞), and write gλ (k) := k(k − 1) −
(n)
2λk + λ2 . For n > 2λ and 0 ≤ k ≤ n, let xn,k := ln(bk /qk ) ≤ λ (by (20)). For k ≤ n/2, using
| ln(1 − u) + u| ≤ u2 for u ∈ [0, 1/2], we obtain uniformly
|xn,k | =

k−1
X
j=0

j
ln 1 −
n


j
+
n


k(k − 1)
λ
−
+ (n − k) ln 1 −
2n
n
 


λ
+
n


+

λk
C1 (λ)(1 + k 2 )
≤
.
n
n

(n)

Since |ex − 1| ≤ |x|emax(x,0) ≤ |x|eλ for x ≤ λ, this gives n|bk − qk | ≤ C1 (λ)eλ (1 + k 2 )qk
(n)
for all k ≤ n/2. We bound n|(bk )α − qkα | uniformly for all k ≥ 0 (including k > n, where
(n)
(n)
bk = 0) in two cases: (i) if k ≤ n/2 and |xn,k | ≤ ln 2, then 12 qk ≤ bk ≤ 2qk , so the
(n)

(n)

mean value theorem gives n|(bk )α − qkα | ≤ α2|α−1| qkα−1 n|bk − qk | ≤ α2|α−1| C1 (λ)eλ (1 + k 2 )qkα ;
(ii) if k > n/2 or |xn,k | > ln 2, then n ≤ C3 (λ)(1 + k 2 ) with C3 (λ) := max(2, C1 (λ)/ ln 2),
(n)
(n)
whence (20) gives n|(bk )α − qkα | ≤ n((bk )α + qkα ) ≤ C3 (λ)(eαλ + 1)(1 + k 2 )qkα . In both cases

16


(n)

n|(bk )α − qkα | ≤ C2 (λ, α)(1 + k 2 )qkα , which is summable over k ≥ 0 for every α > 0. By dominated
convergence and (14),
lim n

n→∞

n
X
(n) α

!

(bk ) − Fα (λ)

=

k=0

∞

αX
α
qkα −gλ (k) = − Fα (λ) Ψ(λ, α),
2 k=0
2

and dividing by (1 − α)Fα (λ) yields (6) for all λ > 0 and all α ∈ (0, 1) ∪ (1, ∞).
Now restrict to λ ∈ (0, 1). We prove existence and uniqueness of α∗ (λ) ∈ (1, ∞) by a
self-contained Rolle argument (an instance of Descartes’ rule of signs for generalized Dirichlet
P
−βk α for α > 0,
series [10, Part V, Problem 77]). Define Dλ (α) := Fα (λ)Ψ(λ, α) = ∞
k=0 gλ (k)e
where βk := − ln qk (λ). Because λ ∈ (0, 1), qk+1 /qk = λ/(k + 1) < 1 for all k ≥ 0, so 0 <
β0 < β1 < β2 < · · · are strictly increasing. Evaluate the coefficient signs: gλ (0) = λ2 > 0,
gλ (1) = λ(λ − 2) < 0, and for every k ≥ 3, gλ (k) = k(k − 1 − 2λ) + λ2 > k(k − 3) + λ2 > 0. Set
P
−(βk −β0 )α , which has the same zeros and multiplicities
h0 (α) := eβ0 α Dλ (α) = gλ (0) + ∞
k=1 gλ (k)e
on (0, ∞) as Dλ . Differentiating gives
−h′0 (α) =

∞
X

ck e−(βk −β0 )α ,

ck := (βk − β0 )gλ (k),

k=1

where c1 < 0 and ck > 0 for all k ≥ 3. Let k∗ := 1 if gλ (2) ≥ 0 and k∗ := 2 if gλ (2) < 0, and set
h1 (α) := −e(βk∗ −β0 )α h′0 (α). Differentiating h1 yields
 P
−(βk −β1 )α < 0
− ∞
k=2 (βk − β1 )ck e
h′1 (α) =
P∞

(β2 −β1 )α

(β2 − β1 )c1 e

−

if gλ (2) ≥ 0,

k=3 (βk − β2 )ck e

−(βk −β2 )α < 0

if gλ (2) < 0.

In both cases h′1 (α) < 0 for all α > 0, so h1 (and hence h′0 ) has at most one zero on (0, ∞). By
Rolle’s theorem, h0 (and hence Dλ ) has at most two zeros on (0, ∞) counting multiplicity.
We verify that α = 1 is a simple zero with negative slope: Dλ (1) = Eq [X(X −1)−2λX +λ2 ] = 0,
and using the discrete heat identity qk gλ (k) = λ2 (qk − 2qk−1 + qk−2 ) with double summation by
parts gives
Dλ′ (1) =

∞
X

qk gλ (k) ln qk = λ2

k=0

= λ2

∞
X

∞
X

(qk − 2qk−1 + qk−2 ) ln qk

k=0

qk ln

k=0

∞
X
k+2
qk qk+2
2
=
−λ
qk ln
2
k+1
qk+1
k=0


< 0.

Hence Ψ(λ, α) < 0 for α > 1 near 1, whereas limα→∞ Ψ(λ, α) = gλ (0) = λ2 > 0. By the
intermediate value theorem and the multiplicity bound, Dλ has a unique zero α∗ (λ) ∈ (1, ∞),
which is simple, with Ψ(λ, α) < 0 on (1, α∗ (λ)) and Ψ(λ, α) > 0 on (α∗ (λ), ∞). Consequently,
for α > α∗ (λ), equation (6) gives Hα (Bn (λ)) > Hα (Pois(λ)) for all sufficiently large n, so
n 7→ Hα (Bn (λ)) is not non-decreasing.
Endpoint asymptotics of α∗ (λ). Write eαλ Dλ (α) = 0 explicitly as
λ − λ (2λ − λ ) +
2

α

2

λ2
2

!α

(2 − 4λ + λ ) +
2

∞
X
k=3

λk
k!

!α

gλ (k) = 0.

(21)

• Limit λ → 0+ (direct bracketing). Set L := ln(1/λ) → ∞. For any real constant C, evaluate
2
2
Φ(λ; C) := λ−2 eαλ Dλ (α) at α = α(λ; C) := 1 + ln
− (lnL2)
+ LC4 (strictly greater than 1 for
3
L2
2

all sufficiently large L). Writing u := λα−1 = exp − lnL2 + (lnL2)
− LC3 and r := ln 2, direct
2

17


Taylor expansion in 1/L yields
C + 76 r3
r
3r2
−
+
+ O(L−4 ),
L 2L2
L3
4
3r3 2rC + 55
r2
12 r
+ O(L−5 ),
(1 − u)2 = 2 − 3 +
L
L
L4
!
!
rC − 12 r4
r2
r3
2r 4r2
1−α 2
−5
−3
(1 − 2
)u =
−
+
+ O(L ) 1 −
+ 2 + O(L )
L2 L3
L4
L
L
1−u=

=

4
r2
3r3 rC + 11
2 r
−
+
+ O(L−5 ).
L2
L3
L4

Every remaining term in λ−2 eαλ Dλ (α) is O(λ) = O(e−L ) = o(L−5 ): this holds for λα , for
P
(λ2 /2)α (−4λ + λ2 )/λ2 , and for the tail λ−2 k≥3 (λk /k!)α gλ (k). Subtracting gives


Φ(λ; C) = (1 − u)2 − (1 − 21−α )u2 + O(λ) =

3
r C − 11
12 r


L4

+ O(L−5 ).

11 3
Choosing arbitrary C− < 12
r < C+ therefore forces Dλ (α(λ; C− )) < 0 < Dλ (α(λ; C+ ))
for all sufficiently small λ. Because α∗ (λ) is the unique zero of Dλ on (1, ∞) with Dλ < 0
3
below and > 0 above, α(λ; C− ) < α∗ (λ) < α(λ; C+ ); since C− < 11
12 r < C+ are arbitrary,

2
3
limλ→0+ L4 α∗ (λ) − 1 − Lr2 + Lr 3 = 11
12 r , proving (7).

• Limit λ = 1 − δ → 1− . We first establish a-priori localization. At λ = 1, q0 (1) = q1 (1) = e−1
P
α
and g1 (0) + g1 (1) = 1 − 1 = 0, so D1 (α) = ∞
k=2 g1 (k)qk (1) with g1 (2) = −1 < 0
and g1 (k) = k(k − 3) + 1 > 0 for all k ≥ 3. Multiplying by q2 (1)−α = (2e)α gives
P
α
−1 + ∞
k=3 g1 (k)(2/k!) , which is strictly decreasing on (0, ∞) and vanishes at α = 1; hence
Ψ(1, α) < 0 for every α > 1. For any fixed A > 1, continuity of λ 7→ Ψ(λ, A) at λ = 1
implies Ψ(1 − δ, A) < 0 for all small δ > 0, forcing α∗ (1 − δ) > A; thus α∗ (1 − δ) → ∞.
Conversely, at α1 (δ) := 2 ln(1/δ)
(for δ < 1/4), we have α1 δ → 0 and 2−α1 = δ 2 , so in (21)
ln 2
the k = 0, 1 sum is (1 − 2δ + δ 2 ) − (1 − δ)α1 (1 − δ 2 ) = (α1 − 2)δ + O(α12 δ 2 ) > δ, which
dominates the k = 2 term (magnitude ≤ δ 2 ) and the k ≥ 3 tail (O(6−α1 ) = o(δ 2 )). Thus
D1−δ (α1 ) > 0, forcing α∗ (1 − δ) < 2 ln(1/δ)
and hence α∗ δ = O(δ ln(1/δ)) → 0.
ln 2
Now expand (21) at α = α∗ (1 − δ) using (1 − δ)α = 1 − αδ + O(α2 δ 2 ):
(1 − 2δ + δ 2 ) − (1 − δ)α (1 − δ 2 ) = (α − 2)δ 1 + O(αδ) ,


−2−α (1 − δ)2α (1 − 2δ − δ 2 ) = −2−α 1 + O(αδ) ,


while the k ≥ 3 tail is O(6−α ) = O(2−α · 3−α ). Hence (α − 2)δ 1 + O(αδ) = 2−α 1 +
1
O(αδ) + O(3−α ) , which gives 2α ∼ αδ
and therefore 3−α = O((αδ)log2 3 ) = o(αδ). Since
αδ = O(δ ln(1/δ)), this yields


(α∗ (1 − δ) − 2) 2α∗ (1−δ) δ = 1 + O δ ln(1/δ) ,


proving (8). Rewriting as (α − 2) ln 2 · e(α−2) ln 2 = ln4δ2 1 + O(δ ln(1/δ)) and applying
W (z)
W (using zW ′ (z) = 1+W
(z) → 1, so W (z(1 + η)) = W (z) + O(η)) gives α∗ (1 − δ) =


2 + W ( ln4δ2 )/ ln 2 + O(δ ln(1/δ)), and the expansion W (z) = ln z − ln ln z + O( lnlnlnzz ) cancels
ln 4
2 − ln
2 = 0 to yield the explicit logarithmic formula.
Min-entropy (α = ∞) on (0, 1). For any λ ∈ (0, 1), 0 is the unique mode of Pois(λ) and
(n)
λ
of Bn (λ) for all n > 1−λ
, and b0 = (1 − λ/n)n < e−λ = q0 strictly for every n ≥ 1, so
H∞ (Bn (λ)) > H∞ (Pois(λ)) for all large n. (For λ ∈ (0, 1/2), 0 is the unique mode of Bn (λ) for
all n ≥ 1, so H∞ (Bn (λ)) = −n ln(1 − λ/n) is strictly decreasing for all n ≥ 1, illustrating why
18


Table 2: High-precision values of the critical binomial Rényi-entropy exponent α∗ (λ) on (0, 1)
computed to 60 digits in verify/hp_check.py (rounded to 16 decimal places) and the LambertOmega threshold Ω = W (1) = 0.5671432904097839 . . ..
λ

α∗ (λ)

λ

α∗ (λ)

0.05
0.10
0.20
0.30
0.50

1.0605843147124384
1.0934875359615321
1.1599318116923135
1.2354723235724349
1.4391060605478066

0.70
0.80
0.90
0.95
0.99

1.7900681325721507
2.1016848948774792
2.6892656277615467
3.3287181402388251
4.9448257155562628

“not non-decreasing” rather than “non-monotone” is the sharp statement above α∗ (λ).) For n = 1,
B1 (λ) = Bern(λ) satisfies max(1 − λ, λ) < e−λ if and only if 1 − λ < e−λ (true for all λ ∈ (0, 1))
and λ < e−λ ⇐⇒ λeλ < 1 ⇐⇒ λ < Ω = W (1).

5

Certified Verification Architecture

The symbolic polynomial certificates, rational interval bounds, high-precision numerical checks,
and discrete algebraic Lean formalizations are archived in the public MIT-licensed repository
https://github.com/lluiseriksson/poisson-renyi-ulc-majorization
and run automatically under continuous integration across four layers:
1. Zero-float exact rational and symbolic verifier (verify/verify_zero_float.py):
self-auditing AST count (0, 0, 0) (zero floating-point literals, zero float() calls, zero
floating-point library imports). All transcendental evaluations (exp(r), ln(r), F2 (λ)) use
exact rational Taylor and artanh intervals with explicit domain guards (|y| < 1) and rigorous
geometric tail bounds. This layer certifies all seven rational and polynomial certificates C1
to C7 (Table 3 and Appendix A).
2. High-precision verifier (verify/hp_check.py): 60-digit mpmath verification of Table 2,
both endpoint asymptotics (7) and (8), Bregman stability (2), skewness√gap (3), explicit
TrPoisM (λ) counterexamples, Schur majorization, strict separation on (1, 2), and 50-digit
Ω = W (1).
3. Adversarial test suite (tests/test_poisson_renyi.py): pytest -W error suite of 15
tests including adversarial negative controls (injected floats caught by AST audit, outof-domain interval guards, perturbed negative polynomial coefficients
√ rejected, non-ULC
uniform distribution rejected, Schur failure confirmed outside {1} ∪ [ 2, ∞), and B20 (1/2)
beating Pois(1/2) above α∗ (1/2)).
4. Pure-Init Lean 4.36.0 (lean/PoissonRenyi/): compiled with warningAsError = true,
zero sorry, zero admit, zero native_decide, and zero Mathlib imports. All 18 formalized theorems (audited in lean/AuditAxioms.lean) depend solely on axioms within
{propext, Quot.sound} (zero Classical.choice).
Exact scope and types of the Lean formalization. Because the Lean package imports
only Init (with no real numbers or Mathlib), every formalized theorem is stated over discrete
Nat or Int types (Column 4 of Table 3):
• discrete_karlin_yu_nonpos (Nat -> Int): finite-support discrete convex-order inequality on {0, . . . , n};
19


Table 3: Audit map of Certificates C1 to C7 in verify/verify_zero_float.py and the discrete
Nat/Int theorems formalized in pure-Init Lean 4.36.0 (lean/PoissonRenyi/).
Cert. Mathematical Claim

Zero-Float SymPy / Interval Audit

Pure-Init Lean 4.36.0 (Nat/Int)

C1

Exact rational derivative identities (u4 , u4 ,

pade_L1_num_identity to L3 (Int)

C2
C3
C4
C5
C6
C7

Rational log bounds (Padé L1,
L2; artanh L3)
4v 4 )
Lower-mode dominance
Deg 6 num (7 pos. terms, min = 2); deg 9
(k = 2 + m)
den
Upper-mode dominance
Deg 9 num (48 pos. terms, min = 72);
(a = 1 + A, k = 1 + K)
Appendix A
Case 3a (n = 2, 3, ≥ 4) and
3692 > 2 · 2562 ; deg 13 num (90 pos.,
Case 3b (da+1 > 0)
min = 4608)
Case 4 I2 (−∂t > 0 and
−∂t : 90 pos. (min = 64); LB: 133 pos.
rational LB)
(min√= 6480)
√
107
T
Strict separation on (1, 2)
f ′′ ( 2) > 1000
; P3 ..P0 and t = 2(1+T
)
(25 pos.)
48
5
Heat id., ULC witnesses, Ω,
ULC(6/13) > 104 ; ULC(1) > 104 ;
13
Schur
ULC(3/2) > 10
4

lower_mode_poly_pos (Nat)
Not in Lean (exact SymPy Q[A, K])
case3a_four_bound,
case3b_neighbor_ratio (Nat)
case4_neighbor_ratio,
case4_b1_ratio (Nat)
abel_P3_pos.. P0_pos,
abel_den_factor_pos (Int)
discrete_karlin_yu_nonpos,
discrete_heat_*, ulc_*

• discrete_heat_telescoping and discrete_heat_generator_identity (Nat/Int): exact discrete heat identities underlying Lemma 8;
• pade_L1_num_identity, pade_L2_num_identity, pade_L3_num_identity (Int): cleareddenominator polynomial numerator identities (u4 , u4 , 4v 4 ) for Lemma 7;
• lower_mode_poly_pos (Nat): exact positivity of the degree-6 numerator in C2 for all
m ∈ N;
• For Cases 3a, 3b, and 4 (all over Nat): case3a_four_bound, case3b_neighbor_ratio,
case4_neighbor_ratio, and case4_b1_ratio prove the cleared-denominator integer inequalities;
• abel_P3_pos through abel_P0_pos and abel_den_factor_pos (Int): homogenized positivity q d Pj (p/q) > 0 (and q 2 (1 − p/q − (p/q)2 ) > 0) for all p, q ∈ Z with 0 < 2p < q,
verifying the explicit non-negative decompositions in Section 4 (whose positivity on real
t ∈ (0, 1/2) follows directly by inspection);
• ulc_3_2_counterexample and ulc_6_13_counterexample (Nat): cleared-denominator integer inequalities for the ULC(3/2) and ULC(6/13) witnesses.
Analytic arguments (the implicit function theorem, dominated convergence, Rolle’s theorem,
and the finite-dimensional polytope optimization in Lemma 9) rest on the paper proofs, while
the multivariate polynomial expansions in Certificates C3, C4 (Case 3b), and C5 are verified
by the zero-float SymPy verifier and fingerprinted with a self-contained reproduction script in
Appendix A.

A

Explicit Algebraic Formulas, Fingerprints, and CAS Reproduction for C3, C4, and C5

To make Certificates C3, C4 (Case 3b), and C5 independently reproducible and cross-checkable
from the manuscript alone in any computer algebra system, we record the exact rational lower
bounds, factored positive denominators, complete positive polynomial expansion of C3, exact
integer fingerprints (Table 4), and a self-contained 26-line SymPy script checking all four multiu(6+3u)
variate polynomial certificates and their SHA-256 digests. Throughout, let L1 (u) := 6+6u+u
2 and
3

2v
u
U3 (u) := 2v + 3(1−v
2 ) with v = 2+u , so L1 (u) < ln(1 + u) < U3 (u) for all u > 0 by Lemma 7.

20


Certificate C3 (Upper-Mode Dominance, Lemma 10 Subcase B). Set a = 1 + A,
a
k = 1 + K (A, K ≥ 0), and s = a+k+2
. Then
Φhi (a, k, s) > (a + k)L1


1
a+k


− k U3

1
k+s


−

s
N3 (A, K)
=
,
k+1
D3 (A, K)

where the denominator factors into strictly positive polynomials on A, K ≥ 0:
D3 (A, K) = 12(K + 2)(K + 3)(A + K + 3)(A + K + 4)(AK + 2A + K 2 + 5K + 5)
× (2AK + 5A + 2K 2 + 11K + 14)(6A2 + 12AK + 30A + 6K 2 + 30K + 37),
and the numerator N3 (A, K) =
positive (min = 72):

j=0 cj (K)A

P6

j has all 48 nonzero integer coefficients strictly

c6 (K) = 72K 3 + 420K 2 + 756K + 408,
c5 (K) = 360K 4 + 3420K 3 + 11736K 2 + 17244K + 9216,
c4 (K) = 720K 5 + 9552K 4 + 49356K 3 + 124234K 2 + 152634K + 73604,
c3 (K) = 720K 6 + 12408K 5 + 86880K 4 + 316720K 3 + 634744K 2 + 664148K + 284204,
c2 (K) = 360K 7 + 7812K 6 + 70524K 5 + 344268K 4 + 983388K 3
+ 1646292K 2 + 1497732K + 572088,
c1 (K) = 72K 8 + 2028K 7 + 23688K 6 + 151540K 5 + 584736K 4 + 1399856K 3
+ 2036776K 2 + 1650348K + 571076,
c0 (K) = 72K 8 + 1668K 7 + 16594K 6 + 92674K 5 + 317972K 4 + 686592K 3
+ 911284K 2 + 679700K + 218072.
Certificate C4 (Theorem 2, Configuration 3, Subcase 3b). Set k = 1 + K, a = k + 2 + A
a−k−1
(K, A ≥ 0), and s = 2(a+k+2)
. Then
(n)

ln

ba+1
(n+1)
ba+1

> (a + k)L1


1
a+k


− (k − 1)U3


1
k+s


− U3

1+s
k


=

N4 (K, A)
,
D4 (K, A)

where the denominator factors into strictly positive polynomials on K, A ≥ 0:
D4 (K, A) = 24(K + 1)(2K + 5)2 (A + 2K + 5)2 (A + 2K + 6)
× (2AK + 3A + 4K 2 + 16K + 13)(2AK + 4A + 4K 2 + 18K + 19)
× (4AK + 7A + 8K 2 + 36K + 37)(6A2 + 24AK + 54A + 24K 2 + 108K + 121),
and expanding N4 (K, A) in Z[K, A] produces a degree-13 polynomial with 90 strictly positive
terms (minimum coefficient 4608) and zero negative coefficients.
Certificate C5 (Theorem 2, Configuration 4, b ≥ 2). Set b = 2 + B and k = 1 + B + D
T
∂
(B, D ≥ 0). First, for t ∈ (0, 1/2) parametrized by t = 2(1+T
) (T > 0), expanding − ∂t Φlo (b, k, t)+

ln(cn (t)/cn+1 (t)) over a common denominator in Z[B, D, T ] yields a degree-10 numerator with 90
strictly positive integer terms (min = 64) and a strictly positive denominator. Second, at t = tub =
k+1−b
3
2
2
2
2
2(b+k+2) , defining Qw (B, D) := 8B +12B D +48B +4BD +50BD +94B +9D +52D +60 > 0,
we have
cn+1 (tub )
(B + 2)(4B + 3D + 10)
w :=
−1=
> 0,
cn (tub )
(B + D + 3) Qw (B, D)

21


and the rational lower bound
(n)

ln

(n)

bb−1 + bb

1
> (b + k)L1
(n+1)
(n+1)
b
+
k
bb−1 + bb


+ L1


tub
k + 1 − tub


− k U3

1
k − tub


−w =

N5 (B, D)
D5 (B, D)

has manifestly positive factored denominator
D5 (B, D) = 3(B + D + 3)(2B + D + 4)(2B + 2D + 5)
× (4B 2 + 6BD + 14B + 2D2 + 11D + 10)(4B 2 + 6BD + 16B + 2D2 + 12D + 15)
× (24B 2 + 24BD + 84B + 6D2 + 42D + 73)
× Qw (B, D) 96B 4 + 288B 3 D + 864B 3 + 312B 2 D2 + 1944B 2 D + 2904B 2
+ 144BD3 + 1404BD2 + 4356BD + 4320B
+ 24D4 + 324D3 + 1573D2 + 3240D + 2400 ,


and degree-15 numerator N5 (B, D) ∈ Z[B, D] with 133 strictly positive integer terms (min = 6480)
and zero negative coefficients.
Table 4: Exact integer fingerprints for the uncancelled together forms of Certificates C3,
C4 (Case 3b), and C5 in Z[A, K], Z[K, A], Z[B, D, T ], and Z[B, D]. Every listed polynomial has
zero negative coefficients; SHA-256 prefixes are over repr(sorted(Poly.terms())).
Polynomial
N3 (A, K)
D3 (A, K)
N4 (K, A)
D4 (K, A)
N5∂t (B, D, T )
D5∂t (B, D, T )
N5 (B, D)
D5 (B, D)

Deg. Terms
9
10
13
14
10
12
15
16

Constant term Min coeff.

48
218 072
56
2 237 760
90 15 612 413 050
99 99 523 710 000
90
768
180
7 680
133 16 308 000 000
152 283 824 000 000

Max coeff.

Sum of coeffs. SHA-256 (16 hex)

72
2 036 776
16 920 768
144
27 676 488
248 814 720
4 608
754 020 290 784
7 869 921 633 280
9 216
6 941 759 557 056
75 016 877 580 288
64
58 536
1 001 000
128
878 920
20 055 750
6 480 10 063 825 398 088
158 056 042 603 800
13 824 294 947 881 921 704 5 038 862 452 348 725

40cff17647e2948c
factored above
74ec08a3078ee3c9
factored above
e04d7bd6fe3b5eee
pos. den.
76dd1983397c375f
factored above

Standalone SymPy reproduction script (26 lines). Running the following self-contained
26-line script in Python with SymPy checks positivity and the exact fingerprints in Table 4 for
C3, C4 (Case 3b), and both parts of C5 in exact integer arithmetic:
import hashlib, sympy as sp
A, K, B, D, T, t = sp.symbols("A K B D T t")
L1 = lambda u: u*(6 + 3*u)/(6 + 6*u + u**2)
U3 = lambda u: (lambda v: 2*v + sp.Rational(2,3)*v**3/(1 - v**2))(u/(2 + u))
def chk(expr, vs, deg, nterms, const, sha):
n, d = sp.fraction(sp.together(expr))
Pn, Pd = sp.Poly(sp.expand(n), *vs), sp.Poly(sp.expand(d), *vs)
tn = sorted(Pn.terms())
assert tn and all(c > 0 for _, c in tn)
assert Pd.terms() and all(c > 0 for _, c in Pd.terms())
assert Pn.total_degree() == deg and len(tn) == nterms
assert int(Pn.coeff_monomial(1)) == const
h = hashlib.sha256(repr([(tuple(m), int(c)) for m, c in tn]).encode()).hexdigest()[:16]
assert h == sha
a, k = 1 + A, 1 + K; s = a/(a + k + 2)
chk((a+k)*L1(1/(a+k)) - k*U3(1/(k+s)) - s/(k+1), [A, K], 9, 48, 218072, "40cff17647e2948c")
k4, a4 = 1 + K, 3 + K + A; s4 = (a4 - k4 - 1)/(2*(a4 + k4 + 2))
chk((a4+k4)*L1(1/(a4+k4)) - (k4-1)*U3(1/(k4+s4)) - U3((1+s4)/k4),
[K, A], 13, 90, 15612413050, "74ec08a3078ee3c9")
b5, k5 = 2 + B, 1 + B + D
cn = 1 + b5*(k5 - t)/((k5 + 1)*(b5 + t)); cn1 = 1 + b5*(k5 + 1 - t)/((k5 + 2)*(b5 + t))
dt = -t/((k5 + 1 - t)*(k5 - t)) + sp.diff(cn, t)/cn - sp.diff(cn1, t)/cn1
chk((-dt).subs(t, T/(2*(1 + T))), [B, D, T], 10, 90, 768, "e04d7bd6fe3b5eee")

22


tu = (k5 + 1 - b5)/(2*(b5 + k5 + 2)); w = (cn1/cn - 1).subs(t, tu)
chk((b5+k5)*L1(1/(b5+k5)) + L1(tu/(k5+1-tu)) - k5*U3(1/(k5-tu)) - w,
[B, D], 15, 133, 16308000000, "76dd1983397c375f")

References
[1] T. W. Anderson and S. M. Samuels, Some inequalities among binomial and Poisson probabilities, Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and
Probability, Vol. 1 (1967), pp. 1-12.
[2] H. Aravinda, A note on the maximum probability of ultra log-concave distributions, Statistics
& Probability Letters 223 (2025), 110418.
[3] P. Harremoës, Binomial and Poisson distributions as maximum entropy distributions, IEEE
Transactions on Information Theory 47 (2001), no. 5, pp. 2039-2041.
[4] W. Hoeffding, On the distribution of the number of successes in independent trials, Annals
of Mathematical Statistics 27 (1956), no. 3, pp. 713-721.
[5] J. Jakimiuk, D. Murawski, P. Nayar, and S. Słobodianiuk, Log-concavity and discrete degrees
of freedom, Discrete Mathematics 347 (2024), no. 6, 114020.
[6] O. Johnson, Log-concavity and the maximum entropy property of the Poisson distribution,
Stochastic Processes and their Applications 117 (2007), no. 6, pp. 791-802.
[7] S. Karlin and A. Novikoff, Generalized convex inequalities, Pacific Journal of Mathematics
13 (1963), no. 4, pp. 1251-1279.
[8] M. Madiman, J. Melbourne, and C. Roberto, Bernoulli sums and Rényi entropy inequalities,
Bernoulli 29 (2023), no. 2, pp. 1578-1599.
[9] A. W. Marshall, I. Olkin, and B. C. Arnold, Inequalities: Theory of Majorization and Its
Applications, 2nd edition, Springer, New York, 2011.
[10] G. Pólya and G. Szegő, Problems and Theorems in Analysis II, Springer, Berlin, 1976 (Part V,
Problem 77).
[11] M. Shaked and J. G. Shanthikumar, Stochastic Orders, Springer, New York, 2007.
[12] Y. Yu, On the maximum entropy properties of the binomial distribution, IEEE Transactions
on Information Theory 54 (2008), no. 7, pp. 3351-3353.
[13] Y. Yu, On the entropy of compound distributions on nonnegative integers, IEEE Transactions
on Information Theory 55 (2009), no. 8, pp. 3645-3650.

23
