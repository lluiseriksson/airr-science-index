# Non-Asymptotic PAC-Bayes KL-Inversion, Ridge Excess-Risk Transfer, Matrix Bennett Concentration, and Self-Bounding Rademacher Envelopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2KSEW48E6B8E1B6R/](https://airr.science/papers/ARR-2026-2KSEW48E6B8E1B6R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2KSEW48E6B8E1B6R/ARR-2026-2KSEW48E6B8E1B6R-v1.pdf](https://airr.science/papers/ARR-2026-2KSEW48E6B8E1B6R/ARR-2026-2KSEW48E6B8E1B6R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2KSEW48E6B8E1B6R` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical statistics, Machine learning
- **Keywords:** PAC-Bayes KL inversion, ridge regression excess risk, Matrix Bennett inequality, covariance Loewner concentration, self-bounding Rademacher complexity, statistical learning theory
- **AIRR-RATING-1.4 Screening:** 3.10/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24662197](https://doi.org/10.5281/zenodo.24662197) · **ARK:** [ark:/77985/a1arr20262ksew48e6b8e1b6r.v1](https://n2t.net/ark:/77985/a1arr20262ksew48e6b8e1b6r.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Asymptotic PAC-Bayes KL-Inversion, Ridge Excess-Risk Transfer, Matrix Bennett Concentration, and Self-Bounding Rademacher Envelopes. AIRR.SCIENCE, ARR-2026-2KSEW48E6B8E1B6R (v1). https://airr.science/papers/ARR-2026-2KSEW48E6B8E1B6R/ https://doi.org/10.5281/zenodo.24662197

```bibtex
@article{arr_2026_2ksew48e6b8e1b6r,
  author  = {Lluis Eriksson},
  title   = {{Non-Asymptotic PAC-Bayes KL-Inversion, Ridge Excess-Risk Transfer, Matrix Bennett Concentration, and Self-Bounding Rademacher Envelopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2KSEW48E6B8E1B6R (v1)},
  url     = {https://airr.science/papers/ARR-2026-2KSEW48E6B8E1B6R/},
  doi     = {10.5281/zenodo.24662197},
}
```

## Abstract

We establish four self-contained, explicit, non-asymptotic quantitative theorems unifying PAC-Bayes generalization, fixed- and random-design ridge regression, matrix concentration, and empirical Rademacher complexity. First, we prove a sharp two-sided, three-regime closed-form sandwich for the binary Kullback-Leibler upper inverse kl_+^{-1}(p, c), combining a chi-square lower envelope with the minimum of Pinsker, variance-adaptive quadratic, and Hellinger upper branches (proving strict optimality on disjoint open regions), paired with an elementary all-n >= 1 PAC-Bayes normalizer ceiling xi(n) <= 2 + sqrt(pi n / 2) strictly tightening Maurer's 2 sqrt(n) for every n >= 8. Second, for ridge regression we derive two-sided effective-dimension variance sandwiches, a sharp AM-GM/pseudoinverse bias ceiling, and an exact two-sided out-of-sample Loewner transfer sandwich. Third, we prove self-contained Matrix Bennett and Matrix Bernstein inequalities with closed-form quantile inversion, strict super-Bernstein dominance h(u) > u^2/(2(1+u/3)), and an explicit relative-Loewner covariance certificate coupling directly into ridge out-of-sample risk. Fourth, via an entropy-tensorization ODE proof, we show that n R_hat_n(F) is (1,0)-self-bounding for every class F subset [-1,1]^Z, yielding a fast-rate observable Rademacher certificate.

## Full Text

Non-Asymptotic PAC-Bayes KL-Inversion, Ridge Excess-Risk Transfer,
Matrix Bennett Concentration, and Self-Bounding Rademacher Envelopes
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, explicit, non-asymptotic quantitative theorems unifying
PAC-Bayes generalization, fixed- and random-design ridge regression, matrix concentration, and
empirical Rademacher complexity. First, we prove a sharp two-sided, three-regime closed-form
sandwich for the binary Kullback–Leibler upper inverse kl−1
+ (p, c), combining a χ2 lower envelope
with the minimum of Pinsker, variance-adaptive quadratic, and Hellinger upper branches—each
strictly dominant in its own risk regime—paired with an elementary all-n ≥1 PAC-Bayes
normalizer ceiling ξ(n) ≤2 +
p
πn/2 that strictly improves Maurer’s 2√n for every n ≥8
(Theorem 2.1). Second, for ridge regression we derive two-sided effective-dimension variance
sandwiches, a sharp AM–GM/pseudoinverse bias ceiling, and an exact two-sided out-of-sample
Loewner transfer sandwich (1 + ϵ)−1Rin(λ) ≤Rout(λ) ≤(1 −ϵ)−1Rin(λ) (Theorem 3.1).
Third, we prove self-contained Matrix Bennett and Matrix Bernstein tail inequalities with
closed-form quantile inversion, establish strict super-Bernstein dominance h(u) >
u2/2
1+u/3 for
all u > 0, and derive an explicit relative-Loewner sample-covariance certificate that couples
directly into ridge out-of-sample excess risk (Theorem 4.1). Fourth, via a compact entropy-
tensorization ODE argument, we prove that nbRn(F) is (1, 0)-self-bounding for every class
F ⊆[−1, 1]Z, yielding exact variance, Bennett upper, and sub-Gaussian lower tails and a
fast-rate empirical-to-population Rademacher certificate that strictly outperforms McDiarmid’s
bound in low-complexity regimes (Theorem 5.1). All four theorems, boundary regimes, and
numerical benchmarks are deterministically verified in an MIT-licensed Python test suite.
1
Introduction and Scope
Modern statistical learning theory relies on four quantitative pillars: PAC-Bayes KL-generalization
bounds [1, 2], spectral bias–variance decompositions for regularized estimators [3], matrix concen-
tration inequalities for empirical covariances [4], and data-dependent Rademacher complexity [5, 6].
In practice, standard textbook formulations frequently incur unnecessary looseness: (i) Pinsker
relaxation of kl−1
+ (p, c) sacrifices fast O(c) rates near p = 0, while Maurer’s PAC-Bayes normalizer
2√n requires n ≥8 and leaves a 38% constant gap at n = 100; (ii) fixed-design ridge analyses
often separate from random-design population risk without an explicit two-sided transfer; (iii)
Matrix Bernstein drops the logarithmic super-exponential factor ln(1 + Lt/v) retained by Matrix
Bennett; and (iv) McDiarmid concentration of empirical Rademacher complexity bRn(F) imposes
an O(n−1/2) penalty even when Rn(F) ≪1.
Sections 2–5 resolve all four issues in a single self-contained paper with completely explicit
constants and gap-free proofs, followed by deterministic numerical verification in Section 6
(https://github.com/lluiseriksson/statistical-learning-concentration-geometry, tag
v1.0.0).
1


2
Three-Regime Binary KL-Inversion and All-n PAC-Bayes Bounds
For p, q ∈[0, 1], define the binary Kullback–Leibler divergence kl(p∥q) := p ln p
q + (1 −p) ln 1−p
1−q
(with 0 ln 0 = 0 and kl(p∥q) = +∞if p > 0, q = 0 or p < 1, q = 1), and for c ≥0 its upper inverse
kl−1
+ (p, c) := sup

q ∈[p, 1] : kl(p∥q) ≤c
	
.
Theorem 2.1 (Three-Regime KL-Inversion Sandwich and All-n PAC-Bayes Generalization).
(a) Sharp Two-Sided Three-Regime KL-Inversion Sandwich. For every p ∈[0, 1] and
c ≥0,
2p + c +
p
c2 + 4cp(1 −p)
2(1 + c)
≤kl−1
+ (p, c) ≤min

1, p +
rc
2, p + c +
p
2pc + c2, (√p + √c)2

.
(1)
All three non-trivial upper branches are strictly optimal (and strictly below 1) in disjoint
nonempty open regions of (p, c) ∈(0, 1) × (0, 1/2): Hellinger when p < c/2 and √c + 2√p <
1/
√
2, variance-adaptive quadratic when c/2 < p < 1
4 −
p
c/2, and Pinsker when max(c/2, 1
4 −
p
c/2) < p < 1 −
p
c/2.
(b) Universal All-n ≥1 PAC-Bayes Normalizer and Risk Certificate. Define ξ(n) :=
Pn
k=0
n
k
 k
n
k1 −k
n
n−k. For every integer n ≥1,
ξ(n) ≤2 +
rπn
2 ,
(2)
which is strictly smaller than Maurer’s 2√n for every n ≥8. Consequently, for any product-
measurable [0, 1]-valued loss ℓ(h, z), i.i.d. sample S = (Z1, . . . , Zn), prior P on H, and confi-
dence δ ∈(0, 1), with probability at least 1 −δ simultaneously for all posteriors Q ≪P,
R(Q) ≤kl−1
+
 bRn(Q), Cn(Q, P, δ)

,
Cn(Q, P, δ) := KL(Q∥P) + ln
(2 +
p
πn/2)/δ

n
,
(3)
where R(Q) := Eh∼QEZ[ℓ(h, Z)] and bRn(Q) := Eh∼Q[ 1
n
Pn
i=1 ℓ(h, Zi)], and R(Q) is bounded
explicitly in closed form by substituting (3) into (1).
Proof. (a) The boundary cases c = 0 (all expressions equal p) and p = 1 (all expressions equal 1)
are immediate. Assume p ∈[0, 1) and c > 0, and let q ∈(p, 1).
Lower bound: Using ln u ≤u −1 for u > 0: if p ∈(0, q), then p ln p
q ≤p(p
q −1) = p(p−q)
q
and (1 −p) ln 1−p
1−q ≤
(1−p)(q−p)
1−q
, summing to kl(p∥q) ≤(q −p)
 1−p
1−q −p
q

=
(q−p)2
q(1−q); if p = 0,
kl(0∥q) = ln
1
1−q ≤
q
1−q = (q−0)2
q(1−q). Thus any q ∈[p, 1) solving (q −p)2 ≤c q(1 −q), i.e. (1 + c)q2 −
(2p + c)q + p2 ≤0, satisfies kl(p∥q) ≤c. The larger root qlo := 2p+c+√
c2+4cp(1−p)
2(1+c)
∈(p, 1) therefore
satisfies qlo ≤kl−1
+ (p, c).
Three upper branches: For fixed q ∈(0, 1), consider p ∈[0, q]:
(i) Pinsker: g1(p) := kl(p∥q) −2(q −p)2 has g1(q) = g′
1(q) = 0 and g′′
1(p) =
1
p(1−p) −4 ≥0 on
(0, q), so kl(p∥q) ≥2(q −p)2; inverting 2(q −p)2 ≤c gives q ≤p +
p
c/2.
(ii) Variance-adaptive quadratic: g2(p) := kl(p∥q) −(q−p)2
2q
has g2(q) = g′
2(q) = 0 and g′′
2(p) =
 1
p −1
q

+
1
1−p > 0 on (0, q), so kl(p∥q) ≥(q−p)2
2q
; inverting q2 −2(p + c)q + p2 ≤0 gives
q ≤p + c +
p
2pc + c2.
2


(iii) Hellinger: By ln u ≤u −1, (1 −p) ln 1−p
1−q = −(1 −p) ln 1−q
1−p ≥q −p. If p = 0, this already gives
kl(0∥q) ≥q = (√q −
√
0)2. If p > 0, p ln p
q = −2p ln
p
q/p ≥−2p(
p
q/p −1) = 2p −2√pq,
so adding gives kl(p∥q) ≥q + p −2√pq = (√q −√p)2; inverting gives √q ≤√p + √c, i.e.
q ≤(√p + √c)2.
Since kl−1
+ (p, c) ≤1 and kl(p∥·) is continuous and strictly increasing on [p, 1), taking the minimum
yields (1). To verify the three disjoint open optimality regions for c ∈(0, 1/2), denote the three
upper branches by BP := p+
p
c/2, BQ := p+c+
p
2pc + c2, and BH := (√p+√c)2 = p+c+2√pc.
Direct algebra gives: (1) BH < BQ ⇐⇒4pc < 2pc + c2 ⇐⇒p < c/2, and BH < BP
⇐⇒
√c + 2√p < 1/
√
2 (which also implies BH < BP < 1); (2) BQ < BP
⇐⇒
p
2pc + c2 <
p
c/2 −c ⇐⇒p < 1
4 −
p
c/2 (since c < 1/2 makes
p
c/2 > c), so BQ < min(BH, BP , 1) whenever
c/2 < p < 1
4 −
p
c/2 (nonempty for all c < 3/2 −
√
2 ≈0.0858, e.g. c = 0.02, p = 0.05); and
(3) BP < min(BH, BQ, 1) whenever max(c/2, 1
4 −
p
c/2) < p < 1 −
p
c/2 (where p > c/2 gives
BQ < BH, p > 1
4 −
p
c/2 gives BP < BQ, and p < 1 −
p
c/2 gives BP < 1).
(b) For n = 1, ξ(1) = 2 ≤2 +
p
π/2. For n ≥2, the k = 0 and k = n terms each equal 1. For
1 ≤k ≤n −1, Robbins’ Stirling bounds
√
2πm(m/e)me1/(12m+1) ≤m! ≤
√
2πm(m/e)me1/(12m)
give
n
k
 k
n
k 
1 −k
n
n−k
≤
1
√
2πn
1
q
k
n
1 −k
n
 exp
 1
12n −
1
12k + 1 −
1
12(n −k) + 1

.
By Cauchy–Schwarz,
1
12k+1 +
1
12(n−k)+1 ≥
4
12n+2 >
1
12n (as 36n > 2), so the exponential factor
is < 1. Let f(t) := (t(1 −t))−1/2 on (0, 1), which is strictly decreasing on (0, 1/2] and strictly
increasing on [1/2, 1), and set m := ⌊n/2⌋. Every subinterval [(k −1)/n, k/n] (1 ≤k ≤m) lies
inside [0, 1/2] with f(t) ≥f(k/n), and every subinterval [k/n, (k + 1)/n] (m + 1 ≤k ≤n −1) lies
inside [1/2, 1] with f(t) ≥f(k/n); moreover these n −1 intervals are pairwise disjoint. Hence
1
n
n−1
X
k=1
f
k
n

≤
Z m/n
0
f(t) dt +
Z 1
(m+1)/n
f(t) dt <
Z 1
0
dt
p
t(1 −t)
= π,
and multiplying by p n
2π plus the two endpoint terms gives ξ(n) ≤2 +
p
πn/2.
Note that
p
π/2 ≈1.2533, so 2 +
p
πn/2 < 2√n ⇐⇒√n(2 −
p
π/2) > 2 ⇐⇒n >
4
(2−√
π/2)2 ≈7.174, i.e.
every n ≥8.
Finally, fix any h ∈H with µ = E[ℓ(h, Z)] ∈[0, 1]. If µ ∈{0, 1}, then ℓ(h, Zi) = µ almost surely
for every i, so bRn(h) = µ almost surely and ES[en kl( bRn(h)∥R(h))] = 1 < 2 ≤ξ(n). If µ ∈(0, 1), the
function (x1, . . . , xn) 7→exp
n kl( 1
n
P
i xi∥µ)

is convex on [0, 1]n, so by convex-order domination
of [0, 1]-valued random variables by Bernoulli(µ) variables [2],
ES

en kl( bRn(h)∥R(h))
≤
n
X
k=0
n
k

µk(1 −µ)n−k
k/n
µ
k 1 −k/n
1 −µ
n−k
= ξ(n) ≤2 +
rπn
2 .
Applying Tonelli’s theorem over h ∼P, Markov’s inequality with δ, the Donsker–Varadhan
variational identity Eh∼Q[n kl( bRn(h)∥R(h))] ≤KL(Q∥P) + ln Eh∼P [en kl( bRn(h)∥R(h))], and joint
convexity of kl(·∥·) yields kl( bRn(Q)∥R(Q)) ≤Cn(Q, P, δ) simultaneously for all Q ≪P, proving (3).
3
Ridge Excess-Risk Sandwiches and Loewner Transfer
Theorem 3.1 (Fixed-Design Ridge Sandwiches and Out-of-Sample Loewner Transfer). Let X ∈
Rn×d be a design matrix with empirical covariance bΣn := 1
nX⊤X ∈Sd
+ (smax := ∥bΣn∥2, r :=
rank(bΣn) ≥1), let y = Xθ∗+ ε with E[ε] = 0 and E[εε⊤] = σ2In (σ > 0), and for λ > 0 let
bθλ := (bΣn + λI)−1 1
nX⊤y. Define the effective dimension deff(λ) := tr
bΣn(bΣn + λI)−1
.
3


(a) Exact Bias–Variance Decomposition and Two-Sided Sandwiches. The in-sample
prediction excess risk satisfies Rin(λ) := E
 1
n∥X(bθλ −θ∗)∥2
2

= B(λ) + V (λ) with B(λ) :=
λ2θ⊤
∗(bΣn + λI)−1bΣn(bΣn + λI)−1θ∗and V (λ) := σ2
n tr
bΣ2
n(bΣn + λI)−2
, obeying
σ2
n
deff(λ)2
r
≤V (λ) ≤σ2
n
smax
smax + λ deff(λ) ≤σ2
n deff(λ),
(4)
and the universal sharp bias ceiling
B(λ) ≤λ
4 ∥θ∗∥2
2,
and whenever θ∗∈range(bΣn),
B(λ) ≤min
λ
4 ∥θ∗∥2
2, λ2 θ⊤
∗bΣ+
n θ∗

,
(5)
with exact attainment of λ
4∥θ∗∥2
2 whenever bΣnθ∗= λθ∗.
(b) Exact Out-of-Sample Covariance-Perturbation Transfer Sandwich. Let Σ ∈Sd
++
be a population covariance matrix and assume ϵ := ∥Σ−1/2(bΣn −Σ)Σ−1/2∥2 < 1. Then the
out-of-sample excess risk Rout(λ) := E

∥Σ1/2(bθλ −θ∗)∥2
2

satisfies
1
1 + ϵ Rin(λ) ≤Rout(λ) ≤
1
1 −ϵ Rin(λ).
(6)
Proof. (a) Substituting y = Xθ∗+ε gives bθλ −θ∗= −λ(bΣn +λI)−1θ∗+(bΣn +λI)−1 1
nX⊤ε. Because
E[ε] = 0 and E[( 1
nX⊤ε)( 1
nX⊤ε)⊤] = σ2
n bΣn, expanding E[(bθλ −θ∗)⊤bΣn(bθλ −θ∗)] yields Rin(λ) =
B(λ) + V (λ). Let s1 ≥· · · ≥sr > 0 be the nonzero eigenvalues of bΣn and aj :=
sj
sj+λ ∈(0,
smax
smax+λ].
Then deff(λ) = Pr
j=1 aj and V (λ) = σ2
n
Pr
j=1 a2
j. By Cauchy–Schwarz, (Pr
j=1 aj)2 ≤r Pr
j=1 a2
j,
giving the lower bound in (4); multiplying aj ≤
smax
smax+λ < 1 by aj > 0 and summing gives the
upper bounds. For (5), every eigenvalue s ≥0 of bΣn obeys
λ2s
(s+λ)2 ≤λ
4 by AM–GM ((s + λ)2 ≥4λs,
equality iff s = λ), while for s > 0 we also have
λ2s
(s+λ)2 < λ2
s , yielding (5).
(b) From ∥Σ−1/2(bΣn −Σ)Σ−1/2∥2 = ϵ < 1, congruence by Σ1/2 yields (1 −ϵ)Σ ⪯bΣn ⪯(1 + ϵ)Σ.
Evaluating this quadratic form on the random vector v := bθλ −θ∗gives (1 −ϵ)v⊤Σv ≤v⊤bΣnv ≤
(1 + ϵ)v⊤Σv pointwise; taking expectations over ε and dividing by 1 ± ϵ > 0 establishes (6).
4
Matrix Bennett Concentration and Loewner Covariance Cer-
tificates
Theorem 4.1 (Matrix Bennett Dominance, Matrix Bernstein Quantile, and Covariance Certificate).
Let X1, . . . , Xn ∈Sd be independent centered random symmetric matrices (E[Xi] = 0) satisfying
∥Xi∥2 ≤L almost surely (L > 0), and set v :=


Pn
i=1 E[X2
i ]


2.
(a) Matrix Bennett Inequality and Strict Super-Bernstein Dominance. Define h(u) :=
(1 + u) ln(1 + u) −u for u ≥0. If v = 0, then Pn
i=1 Xi = 0 almost surely. If v > 0, then for
every t > 0,
P
 
λmax
 n
X
i=1
Xi
!
≥t
!
≤d exp

−v
L2 h
Lt
v

< d exp

−
t2/2
v + Lt/3

.
(7)
(b) Closed-Form Matrix Bernstein Quantile Inversion. For every δ ∈(0, 1) and v ≥0,
with probability at least 1 −δ,
λmax
 n
X
i=1
Xi
!
≤L
3 lnd
δ +
sL
3 lnd
δ
2
+ 2v lnd
δ ,
(8)
and the same bound with d replaced by 2d holds for the spectral norm


Pn
i=1 Xi


2.
4


(c) Relative-Loewner Sample-Covariance Certificate for Theorem 3.1(b). Let z1, . . . , zn ∈
Rd be i.i.d. with E[ziz⊤
i ] = Σ ∈Sd
++ and ∥Σ−1/2zi∥2
2 ≤K almost surely (K ≥d ≥1), and let
bΣn := 1
n
Pn
i=1 ziz⊤
i . Then for every δ ∈(0, 1), with probability at least 1 −δ,
ϵn :=


Σ−1/2(bΣn −Σ)Σ−1/2

2 ≤K
3n ln2d
δ +
s K
3n ln2d
δ
2
+ 2(K −1)
n
ln2d
δ .
(9)
Proof. (a) If v = 0, then E[X2
i ] = 0 for every i, so E[tr(X2
i )] = 0 and Xi = 0 a.s. Assume v > 0
and θ > 0. By Lieb’s concavity theorem [4] (concavity of A 7→tr exp(H + ln A) on Sd
++) applied
inductively over independent X1, . . . , Xn,
E tr exp
 
θ
n
X
i=1
Xi
!
≤tr exp
 n
X
i=1
ln E[eθXi]
!
.
For every scalar x ∈[−L, L] and θ > 0, expanding eθx = 1 + θx + x2 P∞
k=2
θkxk−2
k!
≤1 + θx +
ψ(θ)x2 where ψ(θ) := eθL−1−θL
L2
. By symmetric functional calculus, eθXi ⪯I + θXi + ψ(θ)X2
i .
Taking expectations (with E[Xi] = 0) and using I + A ⪯eA yields E[eθXi] ⪯I + ψ(θ)E[X2
i ] ⪯
exp(ψ(θ)E[X2
i ]). Because ln is operator-monotone on Sd
++, ln E[eθXi] ⪯ψ(θ)E[X2
i ]. Summing over
i and applying Markov’s inequality to λmax(P
i Xi) gives
P
 
λmax
 n
X
i=1
Xi
!
≥t
!
≤e−θt tr exp
 
ψ(θ)
n
X
i=1
E[X2
i ]
!
≤d exp
−θt + v ψ(θ)

.
Minimizing −θt + v ψ(θ) at θ∗:= 1
L ln(1 + Lt/v) > 0 yields −θ∗t + v ψ(θ∗) = −v
L2 h(Lt
v ), proving
the first inequality in (7). For the strict dominance over Matrix Bernstein, set g(u) := h(u) −u2/2
1+u/3
on [0, ∞). Direct differentiation gives g(0) = g′(0) = 0 and
g′′(u) =
1
1 + u −
1
(1 + u/3)3 =
u2/3 + u3/27
(1 + u)(1 + u/3)3 > 0
(∀u > 0),
whence g(u) > 0 for all u > 0, establishing the strict second inequality in (7).
(b) If v = 0, then Pn
i=1 Xi = 0 almost surely by (a) and (8) holds trivially since its right-
hand side is nonnegative.
Assume v > 0; setting d exp(−
t2/2
v+Lt/3) = δ yields the quadratic
t2 −2L
3 ln(d
δ ) t −2v ln(d
δ ) = 0, whose unique positive root is the right-hand side of (8). Applying (8)
to both {Xi} and {−Xi} with failure probability δ/2 each gives the spectral-norm bound with
2d/δ.
(c) Let wi := Σ−1/2zi, so E[wiw⊤
i ] = Id, ∥wi∥2
2 ≤K a.s., and Xi := 1
n(wiw⊤
i −Id) is centered.
Since −Id ⪯wiw⊤
i −Id ⪯(K −1)Id and K ≥1, ∥Xi∥2 ≤max(K−1,1)
n
≤K
n =: L. Moreover,
(wiw⊤
i −Id)2 = ∥wi∥2
2 wiw⊤
i −2wiw⊤
i + Id ⪯(K −2) wiw⊤
i + Id,
whose expectation is (K −2)Id + Id = (K −1)Id. Hence v =


Pn
i=1 E[X2
i ]


2 ≤K−1
n . Substituting
L = K/n and v ≤(K −1)/n into the two-sided form of (8) proves (9).
5
Self-Bounding Entropy ODE and Fast-Rate Rademacher En-
velopes
Theorem 5.1 (Self-Bounding Rademacher Concentration and Fast-Rate Generalization). Let
Z = (Z1, . . . , Zn) be independent random variables taking values in Z, and let F ⊆[−1, 1]Z be any
nonempty countable class of measurable functions (or a class of measurable functions admitting
a countable subset dense in the topology of pointwise convergence on Z, which preserves every
5


finite-sum supremum and leave-one-out supremum and ensures measurability). Define the empirical
and population Rademacher complexities
bRn(F) := Eσ

sup
f∈F
1
n
n
X
j=1
σjf(Zj)

,
Rn(F) := EZ
bRn(F)

,
where σ = (σ1, . . . , σn) are i.i.d. Rademacher (±1) variables independent of Z.
(a) Exact (1, 0)-Self-Bounding Property and Poisson MGF Ceiling. Setting g(Z) :=
n bRn(F) ≥0 and gi(Z(−i)) := Eσ

supf∈F
P
j̸=i σjf(Zj)

, we have 0 ≤g(Z) −gi(Z(−i)) ≤1
for every i ∈{1, . . . , n} and Pn
i=1(g(Z) −gi(Z(−i))) ≤g(Z) everywhere. Consequently,
ln E

eλ(g(Z)−E[g(Z)])
≤
eλ −λ −1

E[g(Z)]
(∀λ ∈R),
(10)
which implies the sharp variance ceiling Var
bRn(F)

≤Rn(F)/n.
(b) Two-Sided Variance-Adaptive Tails and Fast-Rate Observable Certificate.
If
Rn(F) = 0, then bRn(F) = 0 almost surely. If Rn(F) > 0, then for every t > 0,
P

bRn(F) −Rn(F) ≥t

≤exp
 
−
nt2
2Rn(F) + 2
3t
!
,
P

Rn(F) −bRn(F) ≥t

≤exp

−
nt2
2Rn(F)

.
(11)
Inverting the lower tail gives, for every δ ∈(0, 1), with probability at least 1 −δ,
Rn(F) ≤bRn(F) + ln(1/δ)
n
+
s
2 bRn(F) ln(1/δ)
n
+
ln(1/δ)
n
2
.
(12)
Proof. (a) Fix any f0 ∈F; since Eσ[P
j σjf0(Zj)] = 0, we have g(Z) ≥0. Fix i ∈{1, . . . , n} and ε >
0. For each realization of σ(−i), choose fε(σ(−i)) ∈F with P
j̸=i σjfε(Zj) ≥supf∈F
P
j̸=i σjf(Zj)−
ε. Taking Eσi (using E[σi] = 0) gives
Eσi

sup
f∈F
n
X
j=1
σjf(Zj)

≥Eσi

X
j̸=i
σjfε(Zj) + σifε(Zi)

=
X
j̸=i
σjfε(Zj) ≥sup
f∈F
X
j̸=i
σjf(Zj) −ε.
Averaging over σ(−i) and letting ε ↓0 yields g(Z) −gi(Z(−i)) ≥0. Next, because |f(Zi)| ≤1,
supf
Pn
j=1 σjf(Zj) −supf
P
j̸=i σjf(Zj) ≤supf(σif(Zi)) ≤1, so g(Z) −gi(Z(−i)) ≤1. Finally, for
each σ, pick efε(σ) ∈F with Pn
j=1 σj efε(Zj) ≥supf
Pn
j=1 σjf(Zj) −ε/n. Then
n
X
i=1

sup
f∈F
n
X
j=1
σjf(Zj) −sup
f∈F
X
j̸=i
σjf(Zj)

≤
n
X
i=1
 ε
n + σi efε(Zi)

≤ε + sup
f∈F
n
X
j=1
σjf(Zj).
Taking Eσ and letting ε ↓0 establishes Pn
i=1(g(Z) −gi(Z(−i))) ≤g(Z).
Now let ϕ(x) := ex −x −1 ≥0 and F(λ) := ln E[eλg(Z)] (finite for all λ ∈R since 0 ≤g ≤
n). By tensorization of entropy for product measures and the variational identity Enti(Y ) =
infu>0 Ei[Y (ln Y −ln u) −Y + u] evaluated at Y = eλg and u = eλgi [6],
Ent(eλg) ≤
n
X
i=1
E
h
eλg ϕ
−λ(g −gi)
i
.
Because ϕ is convex on R, ϕ(0) = 0, and g −gi ∈[0, 1], we have ϕ(−λ(g −gi)) ≤(g −gi)ϕ(−λ)
for every λ ∈R. Summing over i and invoking P
i(g −gi) ≤g gives Ent(eλg) ≤ϕ(−λ)E[geλg].
6


Dividing by E[eλg] yields λF ′(λ) −F(λ) ≤ϕ(−λ)F ′(λ), i.e. (1 −e−λ)F ′(λ) −F(λ) ≤0 for all
λ ∈R. Therefore, for every λ ̸= 0,
d
dλ
 F(λ)
eλ −1

=
eλ
(eλ −1)2
h
(1 −e−λ)F ′(λ) −F(λ)
i
≤0.
Since limλ→0
F(λ)
eλ−1 = F ′(0) = E[g], we obtain F(λ)
eλ−1 ≤E[g] for all λ > 0 and F(λ)
eλ−1 ≥E[g] for all λ < 0.
Multiplying by eλ −1 (which flips the sign when λ < 0) yields F(λ) ≤(eλ −1)E[g] for ALL λ ∈R,
proving (10). Expanding both sides of (10) as λ →0 gives 1
2λ2 Var(g) + o(λ2) ≤1
2λ2E[g] + o(λ2),
hence Var(g) ≤E[g] and Var(bRn) ≤Rn/n.
(b) If E[g] = 0, then g ≥0 forces g = 0 a.s. Assume µ := E[g] = nRn > 0. By Chernoff’s bound
and (10) at λ = ln(1 + s/µ) > 0 (for s = nt > 0), P(g −µ ≥s) ≤exp(−µh(s/µ)) ≤exp(−
s2
2µ+2s/3),
giving the first inequality in (11). For the lower tail, note that ϕ(λ) = eλ−λ−1 ≤λ2/2 for all λ ≤0
(since ϕ(0) = ϕ′(0) = 0 and ϕ′′(λ) = eλ ≤1); setting λ = −s/µ < 0 in (10) yields P(µ −g ≥s) ≤
exp(−s2/(2µ)), proving the second inequality in (11). Setting exp(−
n(Rn−bRn)2
+
2Rn
) = δ and solving
the resulting quadratic Rn −bRn ≤√2cRn (with c := ln(1/δ)/n) gives Rn ≤bRn +c +
q
2cbRn + c2,
which is (12).
6
Computational Verification and Quantitative Benchmarks
All four theorems, boundary regimes (p ∈{0, 1}, c = 0, n = 1, exact AM–GM attainment,
K = d = 1, and sparse low-complexity Rademacher regimes), and both figures are deterministi-
cally verified in our MIT-licensed companion repository (https://github.com/lluiseriksson/
statistical-learning-concentration-geometry, tag v1.0.0; pytest -q passes all 4 test mod-
ules in 3.70 s using fixed NumPy seeds 20261220–20261225). Table 1 summarizes the quantitative
improvements across Theorems 2.1–5.1.
Table 1: Quantitative verification across Theorems 2.1–5.1 (seeds 20261224–20261225, repo
v1.0.0).
Theorem
Regime / Parameters
Classical Baseline
New Theorem Ceiling
Exact / Empirical
Thm. 2.1(a)
kl−1
+ (0, 0.08)
Pinsker 0.2000
Hellinger 0.0800 (2.5×)
0.0769 (χ2 lo 0.0741)
Thm. 2.1(a)
kl−1
+ (0.35, 0.08)
Quad. 0.6798 / Hell. 0.7647
Pinsker 0.5500
0.5490 (χ2 lo 0.4914)
Thm. 2.1(b)
Normalizer ξ(100)
Maurer 20.000
2 +
√
50π = 14.533
ξ(100) = 13.210
Thm. 3.1(a–b)
Ridge d = 16, n = 200, ϵ = 0.25, λ = 0.0766
—
[0.0584, 0.0973]
Rout = 0.0761
Thm. 4.1(a)
Matrix tail v = 1, L = 1, d = 10, t = 10
Bernstein 9.75 × 10−5
Bennett 7.72 × 10−7 (126×)
—
Thm. 4.1(c)
Cov. cert. d = 6, K = 6, n = 1000, δ = 0.05
—
ϵn ≤0.2454
0% exc. (n = 1000, 200 runs)
Thm. 5.1(b)
Rademacher d = 4, n = 1600, pact = 0.04, δ = 0.05
McDiarmid 0.0353
Self-bounding 0.0112 (3.15×)
bR1600 = 0.0047
As shown in Figures 1 and 2 (where the ridge benchmark uses population spectrum λj(Σ) =
5 · 20−(j−1)/15, j = 1, . . . , 16, random orthonormal eigenbasis, σ = 1, ∥θ∗∥2 = 1, and symmetric
perturbation bΣn = Σ1/2(I + W)Σ1/2 with ∥W∥2 = ϵ = 0.25), every empirical quantity remains
inside its certified non-asymptotic envelope across all tested regimes, and the four theorems couple
seamlessly: assuming conditional homoscedastic noise E[ε | X] = 0 and E[εε⊤| X] = σ2In (e.g.
ε independent of X), conditioning on any design realization X satisfying the high-probability
event of Theorem 4.1(c) (ϵn ≤0.2454, exact value 0.2453254 at d = 6, K = 6, n = 1000, δ = 0.05,
verified with 0 exceedances in 200 spherical-design Monte Carlo trials, which guarantees bΣn ≻0
and hence r = d ≥1), Theorem 3.1(b) yields the conservative outward-rounded X-conditional
ridge risk bracket [0.8029 Rin(λ), 1.3253 Rin(λ)] (derived directly from (1 + 0.2454)−1 = 0.80295
and (1 −0.2454)−1 = 1.32521) holding with probability at least 1 −δ over X.
7


0.0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
Empirical risk p
0.0
0.2
0.4
0.6
0.8
1.0
Population risk bound q
(a) Three-Regime Binary KL-Inversion Sandwich (c = 0.08)
Pinsker p + √c/2
Quadratic p + c + √2pc + c2
Hellinger (√p + √c)2
Thm. 2.1(a) 3-regime upper envelope
Exact kl−1
+ (p, c)
Thm. 2.1(a) χ2 lower envelope
10−2
10−1
100
Regularization λ
10−1
100
Excess risk
(b) Ridge Excess-Risk Loewner Transfer (ε = 0.25)
Thm. 3.1(a,b) closed-form ceiling
Thm. 3.1(b) in/(1 −ε)
Exact out-of-sample out(λ)
Exact in-sample in(λ)
Thm. 3.1(b) in/(1 + ε)
Figure 1: (a) Theorem 2.1(a): three-regime binary KL-inversion sandwich (c = 0.08, plotted
on p ∈[0, 0.70]) confirming that Hellinger dominates near p = 0 (0.080 vs. Pinsker 0.200), the
variance-adaptive quadratic dominates on (0.04, 0.05), Pinsker dominates on (0.05, 0.70] (and
analytically up to 0.80), and the χ2 lower envelope closely tracks exact kl−1
+ (p, c). (b) Theorem 3.1:
fixed-to-population ridge excess-risk Loewner transfer (d = 16, n = 200, σ = 1, ∥θ∗∥2 = 1, ϵ = 0.25)
sandwiching Rout(λ) tightly between Rin/(1 + ϵ) and Rin/(1 −ϵ) across nearly three decades of λ.
0
2
4
6
8
10
12
14
Deviation threshold t
10−12
10−10
10−8
10−6
10−4
10−2
100
Tail probability bound
(a) Matrix Bennett vs. Bernstein (v = 1, L = 1, d = 10)
Matrix Bernstein dexp(−
t2/2
v + Lt/3)
Thm. 4.1(a) Matrix Bennett dexp(−v
L2h(Lt
v ))
102
103
Sample size n
10−2
10−1
Rademacher complexity bound
(b) Self-Bounding vs. McDiarmid Rademacher (δ = 0.05)
McDiarmid 
̂
ℜn + √
ln(1/δ)
2n
Thm. 5.1(b) self-bounding ceiling
Empirical mean 
̂
ℜn() (pact = 0.04)
Figure 2: (a) Theorem 4.1(a): strict super-Bernstein decay of Matrix Bennett over Matrix Bernstein
(v = 1, L = 1, d = 10), achieving a 126× tighter tail probability at t = 10. (b) Theorem 5.1(b):
self-bounding observable Rademacher ceiling vs. McDiarmid (δ = 0.05, linear unit-ball class
fw(z) = ⟨w, z⟩, ∥w∥2 ≤1 in R4 with sparse unit-sphere inputs active with probability pact = 0.04,
40 draws per n), achieving a 3.15× reduction at n = 1600.
8


7
Conclusion
We have presented four self-contained, sharp, non-asymptotic quantitative theorems spanning three-
regime binary KL-inversion and all-n PAC-Bayes bounds, ridge excess-risk Loewner transfer, Matrix
Bennett concentration and covariance certification, and entropy-ODE self-bounding Rademacher
envelopes. Every constant is explicit, every degenerate boundary regime is treated without gaps,
and all inequalities and figures are verified in a reproducible MIT-licensed test suite.
References
[1] D. A. McAllester, PAC-Bayesian model averaging, in Proc. 12th Annu. Conf. Comput. Learn.
Theory (COLT), 1999, pp. 164–170.
[2] A. Maurer, A note on the PAC Bayesian theorem, arXiv:cs/0411099, 2004.
[3] D. Hsu, S. M. Kakade, and T. Zhang, Random design analysis of ridge regression, Found.
Comput. Math. 14 (2014), 569–600.
[4] J. A. Tropp, User-friendly tail bounds for sums of random matrices, Found. Comput. Math. 12
(2012), 389–434.
[5] P. L. Bartlett and S. Mendelson, Rademacher and Gaussian complexities: Risk bounds and
structural results, J. Mach. Learn. Res. 3 (2002), 463–482.
[6] S. Boucheron, G. Lugosi, and P. Massart, Concentration Inequalities: A Nonasymptotic Theory
of Independence, Oxford University Press, 2013.
9
