# Negative Resolution and Gaussian Rigidity for Courtade's Strong Entropy Power Inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6PMCEQ40E69D1T0A/](https://airr.science/papers/ARR-2026-6PMCEQ40E69D1T0A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6PMCEQ40E69D1T0A/ARR-2026-6PMCEQ40E69D1T0A-v1.pdf](https://airr.science/papers/ARR-2026-6PMCEQ40E69D1T0A/ARR-2026-6PMCEQ40E69D1T0A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6PMCEQ40E69D1T0A` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Information Theory, Probability Theory, Functional Analysis
- **Keywords:** Courtade strong entropy power inequality, entropy power inequality, Gaussian rigidity, score rate-distortion obstruction, functional Blaschke-Santalo inequality, log-concave distributions, Fisher information, Stam inequality, convex bodies, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.45/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266pmceq40e69d1t0a.v1](https://n2t.net/ark:/77985/a1arr20266pmceq40e69d1t0a.v1)

## How to Cite

> Lluis Eriksson (2026). Negative Resolution and Gaussian Rigidity for Courtade's Strong Entropy Power Inequality. AIRR.SCIENCE, ARR-2026-6PMCEQ40E69D1T0A (v1). https://airr.science/papers/ARR-2026-6PMCEQ40E69D1T0A/

```bibtex
@article{arr_2026_6pmceq40e69d1t0a,
  author  = {Lluis Eriksson},
  title   = {{Negative Resolution and Gaussian Rigidity for Courtade's Strong Entropy Power Inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6PMCEQ40E69D1T0A (v1)},
  url     = {https://airr.science/papers/ARR-2026-6PMCEQ40E69D1T0A/},
}
```

## Abstract

In A Strong Entropy Power Inequality (arXiv:1602.03033, 2016; IEEE Trans. Inf. Theory 64(4), 2018), Thomas A. Courtade proved that for independent n-dimensional random vectors X and W with W Gaussian and any Markov chain X -> (X+W) -> V, N(X+W) exp(-(2/n) I(X;V)) >= N(X) exp(-(2/n) I(X+W;V)) + N(W), and asked whether this inequality persists for non-Gaussian noise W. We resolve this question in the negative in all dimensions n >= 1 and establish Gaussian rigidity within the finite-Fisher log-concave class. First, an elementary closed-form uniform-cube witness with a boundary-ramp quantizer yields an explicit counterexample in every dimension n >= 1, certified in pure rational arithmetic. Second, for any noise vector W on R^n with density f_W in W^{1,1}(R^n), finite entropy, finite second moment, and finite Sobolev Fisher information J(W) < infinity, we prove a Score Rate-Distortion Obstruction: if W satisfies Courtade's Strong EPI, then N(W) N(S(W) + sqrt(delta) Z) >= 1 for every delta > 0, forcing P(W):= N(W) N(S(W)) >= 1 when S(W) has a density (strictly strengthening Stam's inequality) and refuting the inequality whenever S(W) has a singular or atomic component. Third, combining Gibbs's inequality, Fenchel-Young duality, radial integration by parts, and the functional Blaschke-Santalo inequality gives P(W) <= 1 for every log-concave density f_W = exp(-Phi) on R^n, with an explicit three-term nonnegative deficit identity and equality if and only if W is non-degenerate Gaussian. Together these bounds prove that a log-concave vector W in R^n with f_W in W^{1,1}(R^n) and J(W) < infinity satisfies Courtade's Strong EPI if and only if W is non-degenerate Gaussian. In the infinite-Fisher regime, a boundary-shell quantizer argument proves analytically that every uniform measure on a compact convex body K in R^n and every affine product exponential law also violates the inequality. Beyond log-concavity, we note P(Logistic) = e^2/pi^2 < 1 < pi^2/e^2 = P(Cauchy), establish the exact closed form P(t_3) = 16 pi^2 / e^6 < 2/5 < 1 alongside certified finite-variance Student-t violations at nu in {5, 10} and a certified bimodal non-log-concave Gaussian mixture violation at d = 11/10, and prove rigorously that lim_{d -> infinity} P(W_d) = 4.

## Full Text

AIRR.SCIENCE · ARR-2026-6PMCEQ40E69D1T0A v1 [Mathematics] 13 Dec 2026

Negative Resolution and Gaussian Rigidity for
Courtade’s Strong Entropy Power Inequality
Lluis Eriksson
December 2026

Abstract
In A Strong Entropy Power Inequality (arXiv:1602.03033, 2016; IEEE Trans. Inf. Theory
64(4), 2018), Thomas A. Courtade proved that for independent n-dimensional random
vectors X and W with W Gaussian and any Markov chain X → (X + W ) → V ,
2

2

N (X + W ) e− n I(X;V ) ≥ N (X) e− n I(X+W ;V ) + N (W ),
and asked whether this inequality persists for non-Gaussian noise W . We resolve this question
in the negative in all dimensions n ≥ 1 and establish Gaussian rigidity within the finite-Fisher
log-concave class.
First, an elementary closed-form uniform-cube witness with a boundary-ramp quantizer
yields an explicit counterexample in every dimension n ≥ 1, certified in pure rational
arithmetic. Second, for any noise vector W on Rn with density fW ∈ W 1,1 (Rn ), finite entropy,
finite second moment, and finite Fisher information J(W ) < ∞, we prove a Score
√ RateDistortion Obstruction: if W satisfies Courtade’s Strong EPI, then N (W ) N (S(W )+ δ Z) ≥
1 for every δ > 0 (Z ∼ N (0, In ) independent of W ), forcing P (W ) := N (W ) N (S(W )) ≥ 1
when S(W ) has a density and refuting the inequality whenever S(W ) has a singular or
atomic component. Third, combining Gibbs’s inequality, Fenchel-Young duality, radial
integration by parts, and the functional Blaschke-Santaló inequality gives P (W ) ≤ 1 for
every log-concave density fW = e−Φ on Rn , with an explicit three-term nonnegative deficit
identity and equality if and only if W is non-degenerate Gaussian.
Together these bounds prove that a log-concave vector W in Rn with fW ∈ W 1,1 (Rn )
and J(W ) < ∞ satisfies Courtade’s Strong EPI if and only if W is non-degenerate Gaussian.
In the infinite-Fisher regime, a boundary-shell quantizer argument proves analytically that
every uniform measure on a compact convex body K ⊂ Rn and every affine product
exponential law also violates the inequality. Beyond log-concavity, we note P (Logistic) =
e2 /π 2 < 1 < π 2 /e2 = P (Cauchy), certify finite-variance Student-t(ν) violations at ν ∈
{3, 5, 10} and a bimodal non-log-concave Gaussian mixture violation at d = 11/10, and prove
limd→∞ P (Wd ) = 4.

1

Introduction

1.1

Background and Courtade’s Open Problem

For an Rn -valued random
vector U admitting a Lebesgue density fU with well-defined differential
R
entropy h(U ) = − Rn fU (x) log fU (x) dx ∈ (−∞, ∞) (using natural logarithms throughout), the
normalized entropy power of U is
1
2
N (U ) :=
exp
h(U ) ,
2πe
n


(1)

calibrated so that N (N (µ, Σ)) = (det Σ)1/n . Shannon’s classical Entropy Power Inequality (EPI)
[22, 23] asserts that N (X + W ) ≥ N (X) + N (W ) for all independent random vectors X, W in
Rn , with equality if and only if X and W are Gaussian with proportional covariance matrices.
1


In his 2016 preprint (arXiv:1602.03033v1, Feb. 2016) and 2018 journal paper A Strong
Entropy Power Inequality [11], Thomas A. Courtade established a strengthening of the EPI
when the additive noise W is Gaussian. Courtade states the vector inequality [11, Section I,
2
Theorem 2, Eq. (6) in arXiv:1602.03033v1] using the unnormalized entropy power 2 n h(·) (with
base-2 logarithms) for arbitrary n-dimensional independent vectors X, W (W Gaussian) and
any auxiliary random variable V (not necessarily discrete) forming a Markov chain X →
(X + W ) → V ; converting to natural logarithms and dividing both sides by 2πe yields the
equivalent normalized form:
Theorem 1.1 (Courtade [11, Theorem 2]). Let X and W be independent Rn -valued random
vectors with W ∼ N (µ, Σ) non-degenerate Gaussian and X having a density with well-defined
differential entropy. Then for every random variable V (not necessarily discrete) forming a
Markov chain X → (X + W ) → V ,
2

2

N (X + W ) e− n I(X;V ) ≥ N (X) e− n I(X+W ;V ) + N (W ).

(2)

As shown in [11], inequality (2) implies Costa’s EPI [10] and its commuting vector generalization, yields a sharp reverse EPI improving Stam’s uncertainty principle [23] and Gross’s
logarithmic Sobolev inequality [17, 9], strengthens Madiman’s submodularity inequality for sums
[20], and provides a concise converse for the two-encoder quadratic Gaussian source coding
problem.
Immediately after stating Theorem 1.1 in Section I of arXiv:1602.03033v1 [11], Courtade
asked whether the Gaussianity assumption on the additive noise W can be dropped:
“It is tempting to conjecture that (2) holds when the distribution of W is unconstrained, however we suspect this is not true (but no counterexample was immediately
apparent).”
Subsequent work around the EPI and its strengthenings explored several adjacent directions:
Courtade, Han, and Wu [13] disproved the non-commuting matrix generalization of Costa’s EPI
and established a partial commuting resolution; Courtade, Fathi, and Pananjady [12] proved
quantitative stability bounds for Shannon’s EPI; and Bobkov and Marsiglietti [6] established
Rényi-entropy analogues of the EPI. To our knowledge, no counterexample or resolution of
Courtade’s non-Gaussian noise question for (2) has appeared since 2016, even in dimension
n = 1.

1.2

Main Results

We say that a random vector W in Rn with density fW and finite differential entropy h(W ) ∈ R
satisfies Courtade’s Strong EPI if (2) holds for every independent Rn -valued random vector X
having a density, finite differential entropy h(X) ∈ R, and finite second moment E[∥X∥2 ] < ∞
such that h(X + W ) ∈ R, and every auxiliary random variable V forming a Markov chain
X → (X + W ) → V with I(X + W ; V ) < ∞. (Whenever E[∥W ∥2 ] < ∞, the condition
h(X + W ) ∈ R holds automatically, since conditioning on X gives h(X + W ) ≥ h(W ) > −∞
2
and Gaussian maximum entropy gives h(X + W ) ≤ n2 log( 2πe
n E[∥X + W ∥ ]) < ∞; moreover,
Courtade’s Theorem 1.1 applies to all such X when W is Gaussian [11].) This property is
invariant under invertible affine transformations W 7→ AW + b (A ∈ GLn (R), b ∈ Rn ), and
violations lift verbatim under i.i.d. tensorization from dimension 1 to any dimension n ≥ 1
(Proposition 2.2).
Throughout this paper, we adopt the Sobolev convention for Fisher information. When
fW ∈ W 1,1 (Rn ) has weak gradient ∇fW , its score vector is S(w) := (∇fW (w)/fW (w)) 1{fW (w)>0}
and its scalar Fisher information is J(W ) := E[∥S(W )∥2 ] ∈ [0, ∞]; when fW ∈
/ W 1,1 (Rn ), we
set J(W ) := +∞.
2


A self-contained negative answer to Courtade’s question already follows from an elementary
finite-sum witness in Theorem 1.5(a) below (uniform noise with a boundary-ramp quantizer),
which requires no regularity assumptions and is verified in pure rational arithmetic. To determine
which noise laws can satisfy (2), our first general result extracts a rate-distortion obstruction by
testing W against infinitesimal Gaussian inputs Xσ = σG and smooth noisy observations of the
score vector.
Theorem 1.2 (Score Rate-Distortion Obstruction). Let W be an Rn -valued random vector
(n ≥ 1) with density fW ∈ W 1,1 (Rn ), finite differential entropy h(W ) ∈ R, finite second moment
E[∥W ∥2 ] < ∞, and finite Fisher information J(W ) < ∞. Suppose W satisfies Courtade’s Strong
EPI (2). Then:
(a) (Score rate-distortion
lower bound) For every ϕ ∈ Cc∞ (Rn ; Rn ) and every δ > 0, letting
√
V0 = ϕ(W ) + δ Z with Z ∼ N (0, In ) independent of W ,
i
h
2
1
2
≥ e− n I(W ;V0 ) .
N (W ) E S(W ) − E[S(W ) | V0 ]
n

(3)

(b) (δ-invariant lower bound) For every δ > 0 and standard Gaussian Z ∼ N (0, In ) independent
of W ,
√ 
(4)
N (W ) N S(W ) + δ Z ≥ 1.
(c) (High-rate limit and singular-score refutation) The score vector S(W ) must be absolutely continuous with respect to Lebesgue measure on Rn with finite differential entropy
h(S(W )) ∈ (−∞, ∞), and must satisfy
P (W ) := N (W ) N S(W ) ≥ 1


⇐⇒

h(W ) + h S(W ) ≥ n log(2πe).


(5)

In particular, under the hypotheses of the theorem, any W whose score S(W ) has a singular
or atomic component (such as any product Laplace distribution) violates Courtade’s Strong
EPI (2).
A useful feature of (4)
√ is that the noise variance δ > 0 cancels identically when the suboptimal
estimator Sb = ϕk (W )+ δ Z is substituted into (3) and ϕk → S in L2 (fW ), bypassing any a priori
assumption that S(W ) possesses a density. Moreover, because E[∥S(W )∥2 ] = J(W ) implies
N (S(W )) ≤ n1 J(W ) by Gaussian maximum entropy, we have P (W ) = N (W ) N (S(W )) ≤
1
n N (W ) J(W ); hence the necessary condition P (W ) ≥ 1 in (5) strictly strengthens Stam’s
inequality N (W ) J(W ) ≥ n [23, 14]. For example, the standard logistic law has N (W ) J(W ) =
e3 /(6π) ≈ 1.066 > 1, whereas P (W ) = e2 /π 2 ≈ 0.749 < 1 (Theorem 1.6(a)). Sharper
obstructions may also be available from the full MMSE bound (3) using nonlinear estimators.
Our second structural result gives the opposite inequality P (W ) ≤ 1 for every log-concave
random vector in every dimension n ≥ 1. For C 2 strictly convex potentials Φ, this bound is
equivalent to the inverse logarithmic Sobolev inequality of Artstein-Avidan, Klartag, Schütt,
and Werner [2, Theorem 1] via the Jacobian identity h(∇Φ(W )) = h(W ) + E[log det ∇2 Φ(W )].
Non-smooth extensions in terms of the Alexandrov Hessian det ∇2 Φ (via McCann’s change-ofvariables formula and De Giorgi-Federer Gauss-Green) were established by Caglar, Fradelizi,
Guédon, Lehec, Schütt, and Werner [8, Section 3]. Theorem 1.3 avoids Alexandrov Hessians
and Gauss-Green machinery altogether, working directly with the score entropy h(S(W )) via
radial integration by parts, Fenchel-Young duality, and Gibbs’s inequality to expose an explicit
three-term nonnegative deficit identity directly tailored to the rigidity squeeze with Theorem 1.2.
Theorem 1.3 (Score-Entropy Santaló Inequality). Let W be a log-concave random vector in
Rn (n ≥ 1) with density
fW = e−Φ , where Φ : Rn → (−∞, ∞] is proper, lower semicontinuous,
R
and convex with Rn e−Φ(x) dx = 1. Assume without loss of generality that E[W ] = 0, let
3


Ω = int(dom Φ), and suppose E[∥W ∥ ∥∇Φ(W )∥] < ∞ (which holds automatically whenever
fW ∈ W 1,1 (Rn ) and J(W ) < ∞). Denote by Φ∗ (y) = supx∈Rn (⟨x, y⟩ − Φ(x)) the Legendre dual
of Φ, and define the radial boundary flux
B(fW ) :=

Z

lim

S n−1 R→r0 (u)−

Rn e−Φ(Ru) dHn−1 (u) ≥ 0,

(6)

where Rr0 (u) = sup{r > 0 : ru ∈ Ω} ∈ (0, ∞]. Then the dual partition function satisfies
∗
∗
Z ∗ := Rn e−Φ (y) dy ∈ (0, (2π)n ], so qΦ∗ (y) := e−Φ (y) /Z ∗ defines a probability law QΦ∗ on Rn ,
and:
(a) If the score S(W ) = −∇Φ(W ) is absolutely continuous with respect to Lebesgue measure
on Rn , then h(S(W )) ∈ [−∞, ∞) is well-defined and satisfies the exact nonnegative deficit
identity
n log(2πe) − h(W ) − h S(W ) = D P−S(W ) ∥ QΦ∗ + log


(2π)n
+ B(fW ) ≥ 0.
Z∗

(7)

In particular, P (W ) = N (W ) N (S(W )) ≤ 1, with equality if and only if W is a nondegenerate Gaussian random vector.
(b) If S(W ) is not absolutely continuous on Rn , then setting N (S(W )) := 0 yields P (W ) =
0 < 1 strictly.
Combining Theorems 1.1, 1.2, and 1.3 gives the two-sided squeeze 1 ≤ P (W ) ≤ 1, yielding
Gaussian rigidity for finite-Fisher log-concave noise. To cover canonical infinite-Fisher log-concave
laws (uniform measures on convex bodies and product exponential laws), we prove a purely
analytic boundary-shell quantizer obstruction that does not require finite Fisher information.
Theorem 1.4 (Gaussian Rigidity and Infinite-Fisher Refutations). Let n ≥ 1.
(a) (Finite-Fisher log-concave rigidity) Let W be a log-concave random vector in Rn with
density fW ∈ W 1,1 (Rn ) and finite Sobolev Fisher information J(W ) < ∞. Then W
satisfies Courtade’s Strong EPI (2) if and only if W is a non-degenerate Gaussian random
vector.
(b) (Convex-body uniform refutation) For every compact convex body K ⊂ Rn with nonempty
interior (not necessarily symmetric), the uniform distribution W ∼ Unif(K) violates
Courtade’s Strong EPI (2).
(c) (Product exponential refutation) For every λ1 , . . . , λn > 0 and every invertible affine
map A ∈ GLn (R), b ∈ Rn , the affine product exponential vector W = A(Exp(λ1 ) ⊗ · · · ⊗
Exp(λn )) + b violates Courtade’s Strong EPI (2).
To make the refutation explicit and machine-checkable, Theorem 1.5 provides three concrete
counterexample families valid in every dimension n ≥ 1 via i.i.d. tensorization. In particular,
witness (a) alone settles Courtade’s question in the negative with elementary, closed-form finite
sums.
Theorem 1.5 (Explicit Certified Counterexamples in All Dimensions n ≥ 1). For every
dimension n ≥ 1, Courtade’s Strong EPI (2) is violated by each of the following explicit triples
(X, W, V) = ((Xi )ni=1 , (Wi )ni=1 , (Vi )ni=1 ) of i.i.d. coordinates:
(a) (Closed-form uniform cube witness) Let Wi ∼ Unif([−1, 1]) and Xi ∼ Unif([−ε, ε]) with
ε = 1/10, and let Vi ∈ {0}∪{L0 , . . . , Lm−1 }∪{R0 , . . . , Rm−1 } be the (2m+1)-bin boundaryramp quantizer partitioning [−1 − ε, −1 + ε] and [1 − ε, 1 + ε] into m equal bins each and
4


merging [−1 + ε, 1 − ε] into a single central bin 0. Every term in (2) is a finite elementary
sum, and in raw entropy power units (2πe) N (·):
m = 100 :

RHS − LHS = 0.00356479145666 . . . > 3.56 × 10−3 > 0,

m = 1000 :

RHS − LHS = 0.00434592964318 . . . > 4.34 × 10−3 > 0,

where the m = 100 case is certified in pure rational arithmetic (RHSlo − LHShi ≥
0.003564791456 > 0) and both cases are enclosed in FLINT-Arb to 47 decimal digits.
(b) (Laplace-Gaussian binary-sign witness) Let Wi ∼ Laplace(1) with density 12 e−|w| , Xi ∼
N (0, σ 2 ), and Vi = sgn(Xi + Wi ) ∈ {−1, +1}. Because the Laplace law saturates the
Cauchy-Schwarz inequality J(W1 ) − 4fW1 (0)2 = 1 − 4( 12 )2 = 0, the raw entropy power gap
satisfies the purely analytic asymptotic
LHS(σ) − RHS(σ)
πe
= −
≈ −4.26986711 < 0,
2
σ
2
σ→0+
lim

(8)

and at σ = 1/10 and σ = 1/5, FLINT-Arb ball integration (code-certified) yields
σ = 1/10 :

RHS − LHS ∈ [0.0223859, 0.0223861] > 0,

σ = 1/5 :

RHS − LHS ∈ [0.0350989, 0.0350991] > 0.

(c) (Exponential ramp witness) Let Wi ∼ Exp(1), Xi ∼ Unif([0, ε]) with ε = 1/10, and let Vi
be the (m + 1)-bin quantizer partitioning [0, ε] into m equal bins and merging (ε, ∞) into 0.
At m = 100 and m = 200, FLINT-Arb ball integration (code-certified) yields
m = 100 :

RHS − LHS ∈ [0.000773, 0.000775] > 0,

m = 200 :

RHS − LHS ∈ [0.002303, 0.002305] > 0.

Finally, we examine the behavior of P (W ) = N (W ) N (S(W )) and the obstruction P (W ) < 1
outside the log-concave class.
Theorem 1.6 (Non-Log-Concave Families). The normalized score-entropy product P (W ) =
N (W ) N (S(W )) satisfies the following properties:
(a) (Logistic and Cauchy evaluation) For the standard logistic law fLog (w) = e−w /(1 + e−w )2
(smooth, strictly log-concave) and the standard Cauchy law fCau (w) = (π(1 + w2 ))−1
(heavy-tailed, non-log-concave),
P (Logistic) =

e2
π2
≈
0.74866791
<
1
<
1.33570571
≈
= P (Cauchy),
π2
e2

(9)

so P (Logistic) P (Cauchy) = 1. In particular, the Score-Entropy Santaló bound P (W ) ≤ 1
fails without log-concavity.
(b) (Student-t(ν) family) For every ν ≥ 1, the score entropy of Student-t(ν) admits the trigonometric fold representation (32). Code-certified FLINT-Arb enclosures give P (t11/10 ) >
23
1 > P (t23/20 ), proving by continuity the existence of at least one crossing ν∗ ∈ ( 11
10 , 20 )
2
(numerically located at ν∗ ≈ 1.12102479). Note that E[tν ] = ∞ for ν ≤ 2, so ν∗ marks a
sign change of P (tν ) − 1 rather than a Strong EPI transition. At ν = 3, the score is exact
arcsine and yields the purely analytic closed form
P (t3 ) =

16π 2
2
<
< 1,
6
e
5

while code-certified FLINT-Arb enclosures give P (t5 ) < 1 and P (t10 ) < 1; hence tν (and
t⊗n
for all n ≥ 1) violates Courtade’s Strong EPI (2) for ν ∈ {3, 5, 10}.
ν
5


(c) (Symmetric Gaussian mixtures) For Wd = 12 N (−d, 1) + 12 N (d, 1) (d > 0), Wd is logconcave if and only if d ≤ 1, so Wd violates (2) for every d ∈ (0, 1] by Theorem 1.4(a).
For non-log-concave bimodal d > 1, the branch-dominance inequality h(Sd (Wd )) ≤ h(Wd ) +
E[log |Sd′ (Wd )|] together with a code-certified FLINT-Arb enclosure proves P (W11/10 ) ≤
⊗n
0.764664 < 1, establishing that the non-log-concave bimodal law W11/10 (and W11/10
for
all n ≥ 1) violates (2). Numerically, P (Wd ) crosses 1 near d∗ ≈ 1.494630 (P (W1.45 ) ≈
0.91966 < 1 < 1.02240 ≈ P (W1.50 )), and purely analytically,
lim P (Wd ) = 4 > 1.

(10)

d→∞

Remark 1.7 (Scope and Open Boundary). Theorem 1.4 resolves Courtade’s open problem
for all finite-Fisher log-concave noise vectors, all uniform distributions on compact convex
bodies, and all affine product exponential laws in every dimension n ≥ 1, while Theorem 1.6
extends the refutation into the non-log-concave regime (including finite-variance Student-t laws
at ν ∈ {3, 5, 10}, with 50-digit computations suggesting P (tν ) < 1 for all ν > 2, and the
bimodal Gaussian mixture W11/10 ). Two regimes remain outside the reach of Theorems 1.2
and 1.4: (i) infinite-Fisher log-concave densities with non-constant interior scores (such as
truncated Gaussians on convex bodies, where an adaptation of the boundary-shell quantizer
in Theorem 1.4(b) appears promising), and (ii) non-log-concave laws with P (W ) > 1 (such as
Cauchy or widely separated Gaussian mixtures Wd for large d). Whether any non-Gaussian law
in regime (ii) can satisfy (2) globally remains open.

2

Preliminaries: Markov Identity, Affine Invariance, and Tensorization

We record a structural Markov reformulation and two symmetries of Courtade’s Strong EPI (2)
that underlie all of our explicit and geometric refutations.
Lemma 2.1 (Markov Chain Reformulation). Let X and W be independent Rn -valued random
vectors with densities and finite differential entropies h(X), h(W ) ∈ R such that Y := X + W
also has finite differential entropy h(Y ) ∈ R, and let V be any random variable forming a Markov
chain X → Y → V with I(Y ; V ) < ∞. Then
h(Y ) − I(X; V ) = h(W ) + I(X; Y | V ),

(11)

and consequently Courtade’s Strong EPI (2) is equivalent to
 2


N (W ) e n I(X;Y |V ) − 1

2

≥ N (X) e− n I(Y ;V ) .

(12)

Proof. Since X → Y → V is Markov, the chain rule for mutual information gives I(X; Y ) =
I(X; Y, V ) = I(X; V )+I(X; Y | V ). Because X and W are independent, I(X; Y ) = h(Y )−h(Y |
X) = h(Y ) − h(W ). Subtracting I(X; V ) yields (11), and exponentiating n2 times (11) converts
(2) directly into (12).
Identity (12) explains the mechanism of our boundary-shell witnesses: whenever Y | {X =
x, V = 0} is independent of x on a high-probability event {V = 0}, the conditional mutual
information I(X; Y | V ) receives contributions only from a thin boundary shell, making the
2
left-hand side of (12) of smaller order than N (X) e− n I(Y ;V ) .
Proposition 2.2 (Affine Invariance and Tensorization Lifting). Let W be a random vector in
Rn with density and finite differential entropy.

6


(a) (Affine invariance) For every A ∈ GLn (R) and b ∈ Rn , W satisfies (2) if and only if
AW + b satisfies (2).
(b) (Tensorization lifting) If (X1 , W1 , V1 ) violates (2) in dimension 1 with gap γ = RHS−LHS >
0, then for every n ≥ 1 the i.i.d. product triple (X, W, V) in Rn violates (2) with the exact
same normalized entropy powers, exponents, and gap γ > 0.
Proof. (a) For any independent X and Markov X → (X + W ) → V , define X̃ = AX and W̃ =
AW + b. Then X̃ → (X̃ + W̃ ) → V is Markov, I(X̃; V ) = I(X; V ), I(X̃ + W̃ ; V ) = I(X + W ; V ),
and h(AU + c) = h(U ) + log | det A|, so N (AU + c) = | det A|2/n N (U ). Since | det A|2/n > 0, the
common factor cancels from all three terms of (2).
(b) For n independent copies (Xi , Wi , Vi )ni=1 , additivity of differential entropy and mutual
information gives h(U) = n h(U1 ) (so N (U) = (2πe)−1 exp( n2 · n h(U1 )) = N (U1 ) for U ∈
{X, W, X + W }), I(X; V) = n I(X1 ; V1 ), and I(X + W; V) = n I(X1 + W1 ; V1 ). Hence every
term of (2) in dimension n is numerically identical to the corresponding term in dimension 1.

3

Proof of Theorem 1.2: Score Rate-Distortion Obstruction

Proof of Theorem 1.2. We prove parts (a), (b), and (c) in sequence, justifying every limit
interchange explicitly.
Part (a). Fix ϕ ∈ Cc∞ (Rn ; Rn ) with M := supy∈Rn ∥ϕ(y)∥ < ∞, and fix δ > 0. Let G, Z ∼
N (0, In ) be mutually independent and independent of W . For σ > 0, set
√
√
Xσ := σG,
Yσ := W + Xσ ,
Vσ := ϕ(Yσ ) + δ Z,
V0 := ϕ(W ) + δ Z.
Clearly Xσ → Yσ → Vσ is a Markov chain, and N (Xσ ) = σ 2 . Because W satisfies (2), rearranging
yields for every σ > 0:
2

2
1 − e− n I(Xσ ;Vσ )
N (Yσ ) − N (W )
−
N
(Y
)
≥ e− n I(Yσ ;Vσ ) .
σ
σ2
σ2

(13)

We evaluate the three limits as σ → 0+ .
Step 1 (De Bruijn expansion of N (Yσ ) in Rn ). Let γs denote the centered Gaussian density
√
N (0, sIn ) and fs := fW ∗ γs the smooth density of W + s G for s > 0. Because fW ∈ W 1,1 (Rn )
and J(W ) < ∞, three Rn properties hold directly:
(i) Convolution monotonicity: ∇fs = (∇fW ) ∗ γs , and ∇fW = 0 a.e. on {fW = 0} for
√
fW ∈ W 1,1 (Rn ), so the score of W + s G satisfies the projection identity SW +√sG (y) =
√
√
E[S(W ) | W + s G = y]; conditional Jensen therefore gives J(W + s G) ≤ J(W ) for all
s > 0 [23, 4, 9].
(ii) Lower semicontinuity along the smoothing: For any densityR f ∈ W 1,1 (Rn ) with
J(f ) < ∞
R
∞
n
n
and any test field ψ ∈ Cc (R ; R ), define Lψ (f ) := −2 Rn (div ψ) f dx − Rn ∥ψ∥2 f dx.
Integrating by parts gives
Lψ (f ) = J(f ) −

Z
Rn

∥ψ − Sf ∥2 f dx ≤ J(f ),

√
so Lψ (fs ) ≤ J(W + s G) for all s > 0, while for f = fW taking ψ → S in L2 (fW )
yields J(W ) = supψ∈Cc∞ (Rn ;Rn ) Lψ (fW ) (cf. [18, 5]). Because fs dx ⇒ fW dx weakly as
s → 0+ and div ψ, ∥ψ∥2 ∈ Cc∞ (Rn ), we have lims→0+ Lψ (fs ) = Lψ (fW ) for each ψ, whence
√
lim inf s→0+ J(W + s G) ≥ supψ Lψ (fW ) = J(W ).

7


(iii) Continuity of h at t = 0 and integral de Bruijn√identity: For 0 < τ < t, the
smooth heat-flow
√
√
1 Rt
n
de Bruijn identity in R [23, 3] gives h(W + t G) − h(W + τ G) = 2 τ J(W + s G) ds.
√
√
As τ → 0+ , conditioning on G gives h(W + τ G) ≥ h(W + τ G | G) = h(W ), while
√
√
W + τ G ⇒ W weakly with E[∥W + τ G∥2 ] = E[∥W ∥2 ] + nτ → E[∥W ∥2 ] < ∞, so weak
√
lower semicontinuity of D(· ∥ γ1 ) via (19) gives lim supτ →0+ h(W + τ G) ≤ h(W ). Hence
√
limτ →0+ h(W + τ G) = h(W ), and letting τ → 0+ yields
h(W +

√

t G) − h(W ) =

1
2

Z t
0

J(W +

√

s G) ds

(t > 0).

√
Combining (i) and (ii) yields lims→0+ J(W + s G) = J(W ), so (iii) gives h(Yσ ) = h(W ) +
1
2
2
2 J(W )σ + o(σ ) and
1
N (Yσ ) − N (W )
=
N (W ) J(W ).
(14)
lim
2
+
σ
n
σ→0
−n/2 exp(−∥u∥2 /(2δ)) be the density of
√ Step 2 (Continuity of I(Yσ ; Vσ )).
√ Let γδ (u) = (2πδ)
δ Z. Then I(Yσ ; Vσ ) = h(Vσ ) − h( δ Z), where Vσ has density pσ (v) = E[γδ (v − ϕ(W + σG))].
Since ϕ is continuous and bounded, γδ (v −ϕ(W +σG)) → γδ (v −ϕ(W )) pointwise and is bounded
by (2πδ)−n/2 , so pσ (v) → p0 (v) for every v ∈ Rn . Moreover, using 12 ∥v∥2 − M 2 ≤ ∥v − ϕ(y)∥2 ≤
2∥v∥2 + 2M 2 for all y ∈ Rn , we obtain the uniform Gaussian sandwich
2

2

2

2

(2πδ)−n/2 e−(∥v∥ +M )/δ ≤ pσ (v) ≤ (2πδ)−n/2 e−∥v∥ /(4δ)+M /(2δ)

(∀ v ∈ Rn , σ ≥ 0).

Consequently |pσ (v) log pσ (v)| is dominated uniformly in σ ≥ 0 by an integrable function of v.
By the dominated convergence theorem, limσ→0+ h(Vσ ) = h(V0 ), and therefore
lim I(Yσ ; Vσ ) = I(W ; V0 ).

(15)

σ→0+

Step 3 (Lower bound on lim inf σ→0+ I(Xσ ; Vσ )/σ 2 ). For x, v ∈ Rn , the conditional density of
Vσ given Xσ = x is
Z

p(v | x) =

γδ v − ϕ(y) fW (y − x) dy =


Rn

Z
Rn

γδ v − ϕ(w + x) fW (w) dw.


Because ϕ ∈ Cc∞ (Rn ; Rn ), the second representation shows that (v, x) 7→ p(v | x) is C ∞ on
Rn × Rn with derivatives of every order bounded uniformly on compact sets, and strictly
positive everywhere by the lower bound above. Furthermore, for fixed v ∈ Rn , the shifted
function ηv (y) := γδ (v − ϕ(y)) R− γδ (v) belongs to Cc∞ (Rn ) with ∇ηv (y) = ∇y γδ (v − ϕ(y)).
Since fW ∈ W 1,1 (Rn ), we
have Rn ∇fW (y) dy =R 0, ∇fW = 0 Lebesgue-a.e. on {fW = 0} (so
R
∇fW = S fW a.e.), and Rn ∇ηv (y) fW (y) dy = − Rn ηv (y) ∇fW (y) dy; differentiating the second
representation of p(v | x) at x = 0 therefore gives
∇x p(v | 0) =

Z
Rn

= −

∇y γδ v − ϕ(y) fW (y) dy = −


Z
Rn

Z
Rn

γδ (v − ϕ(y)) − γδ (v) ∇fW (y) dy


γδ v − ϕ(y) ∇fW (y) dy = −p0 (v) E[S(W ) | V0 = v] .


(16)

Define φ(u) := u log u − u + 1 for u > 0; note that φ(u) ≥ 0 everywhere, φ(1) = φ′ (1) = 0, and
φ′′ (1) = 1. Since pσ (v) = EG [p(v | σG)] is the marginal density of Vσ , the mutual information
satisfies
Z


p(v | σG)
I(Xσ ; Vσ ) = EG
φ
pσ (v) dv .
pσ (v)
Rn
Fix arbitrary radii A, R > 0 and let BR = {v ∈ Rn : ∥v∥ ≤ R}. Because φ ≥ 0,
I(Xσ ; Vσ )
1
≥ 2 EG 1{∥G∥≤A}
2
σ
σ


8

p(v | σG)
φ
pσ (v) dv .
pσ (v)
BR

Z


On the compact set {∥g∥ ≤ A} × BR , p(v | σg) is uniformly bounded below by a positive constant
cR > 0. By symmetry of G (E[G] = 0) and uniform boundedness of ∇2x p(v | x) on BR × Rn
(from the second representation of p(v | x)), we have pσ (v) = p0 (v) + OR (σ 2 ) uniformly for
v ∈ BR . Together with (16), Taylor expansion yields uniformly for ∥g∥ ≤ A and v ∈ BR :
p(v | σg)
= 1 − σ E[S(W ) | V0 = v], g + OA,R (σ 2 ).
pσ (v)
Since φ(1 + t) = 21 t2 + O(|t|3 ) near t = 0, letting σ → 0+ inside the compact integral gives
I(Xσ ; Vσ )
1
≥ EG 1{∥G∥≤A}
σ2
2
σ→0+


lim inf

Z

2

BR


E[S(W ) | V0 = v], G p0 (v) dv .

Letting A → ∞ and R → ∞ by monotone convergence and using E[⟨u, G⟩2 ] = ∥u∥2 , we obtain
i
I(Xσ ; Vσ )
1 h
2
.
≥
E[S(W
)
|
V
]
E
0
σ2
2
σ→0+

(17)

lim inf

2

Notice also that I(Xσ ; Vσ ) ≤ I(Xσ ; Yσ ) = h(Yσ ) − h(W ) = O(σ 2 ), so 1 − e− n I(Xσ ;Vσ ) =
2
4
n I(Xσ ; Vσ ) + O(σ ). Taking lim supσ→0+ in (13) and substituting (14), (15), and (17) yields

h
i
2
1
2
N (W ) J(W ) − E E[S(W ) | V0 ]
≥ e− n I(W ;V0 ) .
n

By orthogonality of conditional expectation in L2 , J(W ) − E[∥E[S(W ) | V0 ]∥2 ] = E[∥S(W ) −
E[S(W ) | V0 ]∥2 ], proving (3).
Part (b). Fix δ > 0. Since fW dx is a finite Radon measure on Rn and S ∈ L2 (Rn , fW dx; Rn ),
Cc∞ (Rn ; Rn ) is dense in L2 (Rn , fW dx; Rn ). Choose a sequence √
ϕk ∈ Cc∞ (Rn ; Rn ) such√that
2
ηk := E[∥S(W ) − ϕk (W )∥ ] → 0 as k → ∞, and set Uk := ϕk (W ) + δ Z and U := S(W ) + δ Z.
For each k, E[S(W ) | Uk ] minimizes mean squared error
√ among all measurable functions of
Uk . Testing the suboptimal estimator Sb = Uk = ϕk (W ) + δ Z and using Z ⊥ W yields
i
h
h
i
√
2
2
≤ E S(W ) − ϕk (W ) − δ Z
E S(W ) − E[S(W ) | Uk ]
= ηk + nδ.
On the right-hand side of (3), we have
2


e− n I(W ;Uk ) = exp −

√

2
h(Uk ) − h( δ Z)
n


=

δ
.
N (Uk )

Substituting both into (3) and dividing by δ > 0 (which cancels identically) gives
ηk
N (W ) N (Uk ) 1 +
nδ


≥ 1

(∀ k ≥ 1).

(18)

Since ϕk (W ) → S(W ) in L2 , we have Uk → U in L2 , hence weakly, with E[∥Uk ∥2 ] → E[∥U ∥2 ] =
J(W ) + nδ < ∞. Let γ1 denote the standard Gaussian measure N (0, In ). For any random
vector R with density and E[∥R∥2 ] < ∞,
D(PR ∥ γ1 ) = −h(R) +

1
n
E[∥R∥2 ] + log(2π).
2
2

(19)

Because relative entropy D(· ∥ γ1 ) is weakly lower semicontinuous, lim inf k→∞ D(PUk ∥ γ1 ) ≥
D(PU ∥ γ1 ), and since E[∥Uk ∥2 ] → E[∥U ∥2 ], identity (19) implies lim supk→∞ h(Uk ) ≤ h(U ),
hence
lim supk→∞ N (Uk ) ≤ N (U ). Passing to the limit k → ∞ in (18) gives N (W ) N (S(W ) +
√
δ Z) ≥ 1, proving (4).
√
√
Part (c). As δ → 0+ , S(W ) + δ Z ⇒ S(W ) weakly with E[∥S(W ) + δ Z∥2 ] = J(W ) + nδ →
J(W ) < ∞. Applying weak lower semicontinuity of D(· ∥ γ1 ) via (19):
9


• If S(W ) is not absolutely continuous with respect to Lebesgue measure on Rn , then
D(PS(W ) ∥ γ1 ) = +∞, forcing limδ→0+ D(PS(W )+√δZ ∥ γ1 ) = +∞, hence limδ→0+ h(S(W ) +
√
√
δ Z) = −∞ and N (S(W ) + δ Z) → 0, contradicting (4).
√
• If S(W ) has a Lebesgue density, then lim supδ→0+ h(S(W ) + δ Z) ≤ h(S(W )) (note
h(S(W )) < ∞ because E[∥S(W )∥2 ] = J(W ) < ∞), so letting δ → 0+ in (4) yields
N (W ) N (S(W )) ≥ 1, which also forces h(S(W )) > −∞.
This completes the proof of Theorem 1.2.

4

Proof of Theorem 1.3: Score-Entropy Santaló Inequality

Proof of Theorem 1.3. Since fW = e−Φ is a probability density on Rn with E[W ] = 0, the convex
domain dom Φ has full dimension n and 0 ∈ Ω := int(dom Φ). By Rademacher’s theorem, the
convex function Φ is locally Lipschitz and differentiable Lebesgue-a.e. on Ω, with S(x) = −∇Φ(x)
a.e. on Ω. Notice also that log-concavity implies exponential tail decay [7, Lemma 2.2.1]: there
exist constants a > 0 and b ∈ R such that Φ(x) ≥ a∥x∥ − b for all x ∈ Rn . In particular, W has
finite moments of all orders and h(W ) = E[Φ(W )] ∈ R.
Step 1 (Radial integration by parts without boundary smoothness). For each unit vector u ∈ S n−1 ,
set r0 (u) := sup{r > 0 : ru ∈ Ω} ∈ (0, ∞]. Along the ray r ∈ (0, r0 (u)), gu (r) := Φ(ru) is convex
and hence locally absolutely continuous; by Fubini’s theorem in polar coordinates, for Hn−1 -a.e.
u ∈ S n−1 we have gu′ (r) = ⟨u, ∇Φ(ru)⟩ for a.e. r ∈ (0, r0 (u)). For any 0 < ε < R < r0 (u),
integrating by parts on [ε, R] gives
Z R
ε

h

r gu′ (r) e−gu (r) rn−1 dr = −rn e−gu (r)

iR

+n

ε

Z R
ε

rn−1 e−gu (r) dr.

As ε → 0+ , εn e−gu (ε) → 0 because 0 ∈ Ω so gu (0) = Φ(0) < ∞. As R → r0 (u)− , the limit
L(u) := limR→r0 (u)− Rn e−gu (R) ≥ 0 exists in [0, ∞): if r0 (u) = ∞, exponential tail decay
e−Φ(Ru) ≤ eb−aR gives L(u) = 0; if r0 (u) < ∞, convexity of gu implies gu (R) is eventually
monotone as R → r0 (u)− , so e−gu (R) has a finite nonnegative limit. Moreover, u 7→ L(u) is
Borel measurable as the pointwise limit of the Borel functions u 7→ (rk (u))n e−Φ(rk (u)u) where
rk (u) := min(k, (1 − k −1 )r0 (u)) (using lower semicontinuity of r0 on S n−1 ). Integrating over
u ∈ S n−1 in polar coordinates (justified by Fubini’s theorem since E[∥W ∥ ∥∇Φ(W )∥] < ∞)
yields the exact identity
E[⟨W, ∇Φ(W )⟩] = n − B(fW ),

B(fW ) =

Z
S n−1

L(u) dHn−1 (u) ≥ 0.

(20)

Step 2 (Fenchel-Young equality and barycenter functional Blaschke-Santaló inequality). At every
differentiability point x ∈ Ω of the convex function Φ, supporting-hyperplane convexity gives
Φ(z) ≥ Φ(x) + ⟨∇Φ(x), z − x⟩ for all z ∈ Rn , with equality at z = x. Taking the supremum over
z ∈ Rn yields the Fenchel-Young equality
Φ∗ ∇Φ(x) = ⟨x, ∇Φ(x)⟩ − Φ(x)


for Lebesgue-a.e. x ∈ Ω.

(21)

Set Y := −S(W ) = ∇Φ(W ). By (21), E[|Φ∗ (Y )|] ≤ E[∥W ∥ ∥∇Φ(W )∥] + E[|Φ(W )|] < ∞, so
Φ∗ (Y ) ∈ L1 , and taking expectations using (20) gives
E Φ∗ (Y ) = n − B(fW ) − h(W ).


(22)

We next establish Z ∗ ∈ (0, (2π)n ] and its Gaussian equality characterization by reducing our
barycenter normalization E[W ] = 0 via Legendre biconjugation to the Santaló-point functional
10


Blaschke-Santaló inequality of Artstein, Klartag, and Milman [1, Theorem 1.2] (and Fradelizi
and Meyer [16]; see also Lehec [19, Theorem 2] and Caglar et al. [8, Section 3] for the equivalent
barycentric formulation). Recall
that [1, Theorem 1.2] asserts that for any measurable function
R
U : Rn → (−∞, ∞] with 0 < Rn e−U (y) dy < ∞, denoting translates by Ũz (y) := U (y + z),
Z

e

−U (y)

Rn

dy


Z

inf

e

z∈Rn Rn

−(Ũz )∗ (x)

dx


≤ (2π)n ,

with equality if and only if e−U is a non-degenerate Gaussian function, i.e., U (y) = 12 ⟨y −
y0 , B(y − y0 )⟩ + c′ Lebesgue-a.e. for some symmetric positive definite matrix B ≻ 0, y0 ∈ Rn ,
and c′ ∈ R (see also [16, 8]).
To apply
this to U := Φ∗ , note first that Φ(x) ≥ a∥x∥−b implies Φ∗ (y) ≤ b whenever ∥y∥ ≤ a,
R
∗
∗
so Z := Rn e−Φ (y) dy > 0; conversely, since 0 ∈ Ω = int(dom Φ) and Φ is convex, there exist
r > 0 and C0 < ∞ such that Φ(x) ≤ C0 for all ∥x∥ ≤ r, whence Φ∗ (y) ≥ r∥y∥ − C0 for all
y ∈ Rn and Z ∗ < ∞. Because Φ is proper, lower semicontinuous, and convex, Fenchel-Moreau
biconjugation gives U ∗ = Φ∗∗ = Φ. For any z ∈ Rn , (Ũz )∗ (x) = U ∗ (x) − ⟨x, z⟩ = Φ(x) − ⟨x, z⟩,
and hence
Z
Z
−(Ũz )∗ (x)
G(z) :=
e
dx =
e−Φ(x)+⟨x,z⟩ dx.

Rn
Rn
n
The function G : R → (0, ∞] is convex, finite and smooth on {∥z∥ < a} (by Φ(x) ≥ a∥x∥ − b),

and satisfies ∇G(0) = Rn x e−Φ(x) dx = E[W ] = 0. By convexity, z = 0 is a Rglobal minimizer,
i.e., the origin is the Santaló point of U = Φ∗ , with G(0) = inf z∈Rn G(z) = Rn e−Φ(x) dx = 1.
Applying [1, Theorem 1.2] to U = Φ∗ directly yields
R

Z∗ =

Z
Rn

e−U (y) dy


infn

Z

z∈R

Rn

∗

e−(Ũz ) (x) dx


≤ (2π)n .

(23)

If equality Z ∗ = (2π)n holds, then U (y) = 12 ⟨y − y0 , B(y − y0 )⟩ + c′ a.e. (and hence everywhere
on Rn , since both U = Φ∗ and the quadratic are proper lower semicontinuous convex functions).
Taking the Legendre dual Φ = U ∗ gives
1
1
Φ(x) = ⟨x, B −1 x⟩ + ⟨x, y0 ⟩ − c′ = ⟨x + By0 , B −1 (x + By0 )⟩ + c′′ ,
2
2
−Φ
so fWR = e is N (−By0 , B); the barycenter condition E[W ] = 0 removes the translation (y0 = 0)
and e−Φ = 1 fixes c′′ = 12 log det(2πB), proving that W ∼ N (0, B) is centered non-degenerate
Gaussian.
Step 3 (Gibbs / Kullback-Leibler decomposition). Part (b) is immediate by definition. For part (a),
suppose Y = −S(W ) has a Lebesgue density g on Rn (note h(S(W )) = h(Y ) by sign symmetry).
∗
Let qΦ∗ (y) := e−Φ (y) /Z ∗ be the dual probability density on Rn . Pointwise on {g > 0}, write


−g(y) log g(y) = − g(y) log


g(y)
−g(y)+qΦ∗ (y) + qΦ∗ (y)−g(y) +g(y) Φ∗ (y)+g(y) log Z ∗ .
qΦ∗ (y)

The first parenthesized term is nonnegative everywhere by u log u−u+1 ≥ 0, while the remaining
three terms belong to L1 (Rn ) since g, qΦ∗ ∈ L1 (Rn ) and Φ∗ (Y ) ∈ L1 . Therefore the positive
part of −g log g is integrable, so h(Y ) ∈ [−∞, ∞) is well-defined, and integrating over Rn gives
h(Y ) + D PY ∥ QΦ∗


= E Φ∗ (Y ) + log Z ∗ .


Substituting (22) and rearranging gives the exact identity (7):
(2π)n
+ B(fW ) ≥ 0,
Z∗
where all three terms on the right-hand side are nonnegative by Gibbs’s inequality, (23), and
(6). Exponentiating gives P (W ) = N (W ) N (S(W )) ≤ 1. Equality holds if and only if all three
nonnegative terms vanish; in particular Z ∗ = (2π)n , which by the equality characterization of
(23) holds if and only if W is non-degenerate Gaussian (for which S(W ) = −A(W − µ) also
achieves D(P−S(W ) ∥QΦ∗ ) = 0 and B(fW ) = 0).
n log(2πe) − h(W ) − h S(W ) = D P−S(W ) ∥ QΦ∗ + log


11


5

Proof of Theorem 1.4: Gaussian Rigidity and Boundary-Shell
Obstruction

Proof of Theorem 1.4. Part (a). Sufficiency follows from Courtade’s Theorem 1.1 ([11, Section I,
Theorem 2 in arXiv:1602.03033v1]), which applies to every independent X with a density and welldefined differential entropy and every (not necessarily discrete) V forming X → (X + W ) → V ,
and hence covers the entire admissible class defined in Section 1.2. Conversely, let W be
a log-concave random vector in Rn with fW = e−Φ ∈ W 1,1 (Rn ) and finite Sobolev Fisher
information J(W ) < ∞ that satisfies (2). Because Φ is locally Lipschitz on the open convex
set Ω = int(dom Φ), the weak gradient of fW = e−Φ equals −∇Φ e−Φ a.e. on Ω, while ∂Ω
has Lebesgue measure zero and fW = 0 outside Ω; thus the Sobolev score S(W ) agrees a.e.
with −∇Φ(W ). By log-concavity, h(W ) ∈ R and E[∥W ∥2 ] < ∞, so Cauchy-Schwarz gives
E[∥W ∥ ∥∇Φ(W )∥] ≤ (E[∥W ∥2 ] J(W ))1/2 < ∞. By Theorem 1.2(c), S(W ) must have a Lebesgue
density and satisfy P (W ) ≥ 1. By Theorem 1.3(a), P (W ) ≤ 1, with equality if and only if W is
non-degenerate Gaussian. Hence P (W ) = 1, forcing W to be non-degenerate Gaussian.
Part (b). Let K ⊂ Rn be any compact convex body with nonempty interior and W ∼ Unif(K).
By affine invariance (Proposition 2.2(a)), assume without loss of generality that 0 ∈ int(K) and
|K| = 1, so there exist 0 < r ≤ R < ∞ with rB2n ⊂ K ⊂ RB2n .
For ε ∈ (0, 1/2), take an independent input Xε ∼ Unif(−εK) and set Yε := Xε + W . Notice
that N (Xε ) = ε2 N (W ). Define the shrunken interior Iε := (1 − ε)K and the boundary shell
Aε := (K + (−εK)) \ Iε . For every y ∈ Iε and every x ∈ −εK, we have −x ∈ εK, so convexity
of K yields
y − x ∈ (1 − ε)K + εK = K.
Hence the conditional density of Yε given Xε = x satisfies fYε |Xε (y | x) = 1/|K| = 1 for all y ∈ Iε
and all x ∈ −εK, independent of x. In particular,
pε := P(Yε ∈ Aε ) = 1 − |Iε | = 1 − (1 − ε)n ≤ nε,
where the last bound is Bernoulli’s inequality (1 − ε)n ≥ 1 − nε.
For an integer m ≥ 1, cover the bounded set K + (−εK) ⊂ [−2R, 2R)n (using K + (−εK) ⊂
(1 + ε)RB2n ⊂ 32 RB2n ) by a uniform grid of mn disjoint half-open cubic cells C1 , . . . , Cmn of side
length η = 4R/m, and define the finite-alphabet quantizer Vε,m of Yε by setting Vε,m = 0 if
Yε ∈ Iε and Vε,m = j if Yε ∈ Bj := Cj ∩ Aε .
Upper bound on I(Yε ; Vε,m ) = H(Vε,m ). By the grouping rule for discrete entropy and
max H ≤ log(mn ) on the mn boundary cells,
H(Vε,m ) ≤ H2 (pε ) + pε log(mn ) ≤ pε 1 + log(1/pε ) + n log m ,

(24)


using −(1 − p) log(1 − p) ≤ p for p ∈ (0, 1).
Upper bound on I(Xε ; Yε | Vε,m ). On the event {Vε,m = 0} = {Yε ∈ Iε }, Yε is conditionally
uniform on Iε independently of Xε , so I(Xε ; Yε | Vε,m = 0) = 0. For each boundary cell j ≥ 1
with P(Vε,m = j) > 0, we have h(Yε | Vε,m = j) ≤ log |Bj | (since Yε | {Vε,m = j} is supported in
Bj ), whereas conditioned on Xε = x and Vε,m = j, Yε is uniform on Bj ∩ (x + K) with entropy
log |Bj ∩ (x + K)| whenever |Bj ∩ (x + K)| > 0. Writing qj (x) := |Bj ∩ (x + K)|/|Bj | ∈ [0, 1],
we have P(Vε,m = j | Xε = x) = |Bj ∩ (x + K)| = |Bj | qj (x), and therefore
I(Xε ; Yε | Vε,m ) =

X


P(Vε,m = j) h(Yε | Vε,m = j) − h(Yε | Xε , Vε,m = j)

j≥1





1 
≤ EXε 
|Bj | qj (Xε ) log
.
qj (Xε )
j≥1
X

12


Note that qj (x) log(1/qj (x)) = 0 whenever qj (x) ∈ {0, 1}, which holds for every cell Cj that
does not intersect the translated boundary x + ∂K. For cells intersecting x + ∂K, we use
supq∈[0,1] q log(1/q) = e−1 and observe that every point of such a cell lies within Euclidean
√
√
distance ρ := n η = 4R n/m of x + ∂K. Because rB2n ⊂ K, for ρ < r/2 we have (1 − ρ/r)K ⊂
K \ (∂K + ρB2n ) and K + ρB2n ⊂ (1 + ρ/r)K, so
2n · 2n−1
Cn,K
ρ =
,
r
m
√
where Cn,K = 2n+2 n3/2 R/r depends only on n and K. Hence, for all m > 8R n/r,
|∂K + ρB2n | ≤ (1 + ρ/r)n − (1 − ρ/r)n ≤

I(Xε ; Yε | Vε,m ) ≤

Cn,K
.
em

(25)

Conclusion for part (b). By Lemma 2.1, h(Yε ) − I(Xε ; Vε,m ) = h(W ) + I(Xε ; Yε | Vε,m ).
1
Taking ε ∈ (0, 2n
) so that pε ≤ nε < 12 < 1 (where p 7→ p(1 + log(1/p)) is strictly increasing
on (0, 1)) and choosing m(ε) := ⌈ε−3 ⌉, (25) gives I(Xε ; Yε | Vε,m(ε) ) = O(ε3 ), while (24) gives
H(Vε,m(ε) ) = O(ε log(1/ε)) → 0 as ε → 0+ . Therefore,
2
I(Xε ; Yε | Vε,m(ε) ) = N (W ) + O(ε3 ),
n


2
RHS = N (W ) + ε2 N (W ) exp − H(Vε,m(ε) ) = N (W ) + ε2 N (W ) 1 − o(1) ,
n
LHS = N (W ) exp


so LHS < RHS for all sufficiently small ε > 0.
Part (c). By affine invariance and tensorization lifting (Proposition 2.2), it suffices to refute
W ∼ Exp(1) in dimension 1. For ε ∈ (0, 1/2) and integer m ≥ 1, let Xε ∼ Unif(0, ε) be
independent of W , set Yε := Xε + W , and define the (m + 1)-bin quantizer Vε,m partitioning
[0, ε) into equal bins Bj = [j∆, (j + 1)∆) (∆ = ε/m, j = 0, . . . , m − 1) and assigning Vε,m = tail
on [ε, ∞).
On the tail event {Vε,m = tail} = {Yε ≥ ε}, the memoryless property of Exp(1) implies
that Yε | {Xε = x, Vε,m = tail} has density e−(y−ε) 1y≥ε independent of x ∈ (0, ε), so I(Xε ; Yε |
Vε,m = tail) = 0. For each head bin j ∈ {0, . . . , m − 1}, h(Yε | Vε,m = j) ≤ log ∆. Conditioned
on Xε = x and Vε,m = j:
• if x ≥ (j + 1)∆, then P(Vε,m = j | Xε = x) = 0;
R (j+1)∆ −u
e du ≤ e∆ /∆ on

• if x ≤ j∆, then Yε | {Xε = x, Vε,m = j} has density p(y) = e−y / j∆
Bj , so h(Yε | Xε = x, Vε,m = j) ≥ log ∆ − ∆;

• if x ∈ (j∆, (j + 1)∆), letting Lx := (j + 1)∆ − x ∈ (0, ∆), the conditional density on
[x, (j + 1)∆) is p(y) = e−(y−x) /(1 − e−Lx ) ≤ eLx /Lx ≤ e∆ /Lx (using 1 − e−L ≥ Le−L ), so
h(Yε | Xε = x, Vε,m = j) ≥ log Lx − ∆ while P(Vε,m = j | Xε = x) = 1 − e−Lx ≤ Lx .
Averaging over Xε ∼ Unif(0, ε) and summing over j = 0, . . . , m − 1 gives
I(Xε ; Yε | Vε,m ) =

m−1
X

h

i

EXε P(Vε,m = j | Xε ) h(Yε | Vε,m = j) − h(Yε | Xε , Vε,m = j)

j=0

≤ ∆ P(Yε < ε) +

X ∆
1 m−1
∆
∆
≤ ∆.
L log dL = ∆ P(Yε < ε) +
ε j=0 0
L
4
Z

Meanwhile, phead := P(Yε < ε) = 1 − (1 − e−ε )/ε ≤ ε/2 ≤ 1/4 < 1/2 (since 1 − e−ε ≥ ε − ε2 /2).
Because the binary entropy H2 is strictly increasing on [0, 1/2], we have H2 (phead ) ≤ H2 (ε/2)
13


and thus H(Vε,m ) ≤ H2 (ε/2) + 2ε log m. Choosing m(ε) := ⌈ε−2 ⌉ gives ∆ = ε/m(ε) ≤ ε3 , hence
I(Xε ; Yε | Vε,m(ε) ) ≤ ε3 and H(Vε,m(ε) ) = O(ε log(1/ε)) → 0. Therefore,
LHS = N (W ) e2I(Xε ;Yε |Vε,m(ε) ) = N (W ) + O(ε3 ),
RHS = N (W ) +


ε2 −2H(Vε,m(ε) )
ε2
e
= N (W ) +
1 − o(1) ,
2πe
2πe

so LHS < RHS for all sufficiently small ε > 0. (An explicit quantitative violation at ε = 1/10 is
also certified in Theorem 1.5(c).)

6

Proof of Theorem 1.5: Explicit Certified Witnesses

Proof of Theorem 1.5. By Proposition 2.2(b), every one-dimensional counterexample lifts verbatim with identical gap to all dimensions n ≥ 1. We verify parts (a), (b), and (c) in turn and
record the exact remainder and tail bounds implemented in verify/verify_zero_float.py.
Part (a): Closed-Form Uniform Cube m-Bin Ramp Witness.
Let W ∼ Unif([−1, 1]) and X ∼ Unif([−ε, ε]) with 0 < ε < 1. The density of Y = X + W is
the symmetric trapezoid
fY (y) =


1


2,

|y| ≤ 1 − ε,
1 − ε < |y| ≤ 1 + ε,
|y| > 1 + ε,

1+ε−|y|
,
 4ε


0,

whose differential entropy evaluates in closed form:
h(Y ) = (1 − ε) log 2 − 2

Z 2ε
0

u
u
ε
log
du = log 2 + ,
4ε
4ε
2

while h(W ) = log 2 and h(X) = log(2ε). Let V be the (2m + 1)-bin quantizer assigning V = 0
on [−1 + ε, 1 − ε], V = Lj on [−1 − ε + j∆, −1 − ε + (j + 1)∆) (∆ = 2ε/m, 0 ≤ j ≤ m − 1), and
V = Rj symmetrically on the right ramp [1 − ε, 1 + ε].
Parameterizing X = −ε + 2εt with t ∼ Unif([0, 1]), we have P(V = 0 | t) = 1 − ε identically,
while for the left ramp bin Lj :

P(V = Lj | t) =



ε/m,


(j + 1)/m − t ε,




0,

t ≤ j/m,
j/m < t < (j + 1)/m,
t ≥ (j + 1)/m.

Integrating over t ∈ [0, 1] yields exact marginal probabilities p0 := P(V = 0) = 1 − ε and
pj := P(V = Lj ) = P(V = Rj ) =
satisfying p0 + 2

Pm−1
j=0

pj = 1 − ε + mε2

ε(2j + 1)
2m2

(j = 0, . . . , m − 1),

j=0 (2j + 1) = 1. Hence

Pm−1

I(Y ; V ) = H(V ) = −p0 log p0 − 2

m−1
X

pj log pj .

(26)

j=0

For the conditional entropy H(V | X) = 01 H(V | t) dt, on each subinterval t ∈ [ℓ/m, (ℓ + 1)/m]
(0 ≤ ℓ ≤ m − 1) there are exactly m − 1 − ℓ full left bins (each of probability ε/m) and one partial
left bin with probability sε/m (s = ℓ + 1 − mt ∼ Unif([0, 1])). Averaging over ℓ = 0, . . . , m − 1
R

14


1
m−1
1
m−1
1
uses m
ℓ=0 (m − 1 − ℓ) = 2 and 0 s log s ds = − 4 , and doubling for the symmetric right
ramp gives
ε
ε
.
(27)
H(V | X) = −p0 log p0 − ε log +
m 2m
Subtracting (27) from (26) cancels −p0 log p0 identically and yields

R

P

I(X; V ) = ε log(2m) −

m−1
X

ε
ε(2j + 1)
log(2j + 1) −
.
2
m
2m
j=0

(28)

In raw entropy power units (2πe) N (·) = e2h(·) , Courtade’s Strong EPI (2) asserts LHS :=
4 eε−2I(X;V ) ≥ 4 + 4ε2 e−2H(V ) =: RHS.
Pure-Q Certification Bounds (verify_zero_float.py, Cert 2). For ε = 1/10 and m = 100,
every logarithm log(x) is bracketed in pure rational arithmetic via reduction x = 2k q with
q ∈ [ 23 , 43 ], y = (q − 1)/(q + 1) satisfying |y| ≤ 15 < 1, and the artanh series log((1 + y)/(1 −
y)) = 2

2N +1
PN −1 2j+1
/(2j + 1) + RN with exact geometric remainder |RN | ≤ (2N2|y|
. The
j=0 y
+1)(1−y 2 )

constant log 2 used in the reduction log(2k q) = k log 2 + log q is bracketed by the same artanh
series evaluated at y = (2 − 1)/(2 + 1) = 13 < 1 with N ′ = N + 8 terms and remainder
2N ′ +1

s

s

2(1/3)
x
x
x/2 )2
0 < RN ′ ≤ (2N
′ +1)(1−1/9) . Every exponential e is bracketed via range reduction e = (e
with |u| = |x/2s | ≤ 14 < 1 and Taylor remainder |RN | ≤ 2|u|N /N !. These pure-Q bounds
(cross-checked in FLINT-Arb and 50-digit mpmath) certify

RHSlo − LHShi ≥ 0.003564791456 > 0

(m = 100, pure Q),

RHS − LHS ∈ [0.004345929643, 0.004345929644] > 0

(m = 1000, Arb).

Part (b): Laplace-Gaussian Binary-Sign Witness.
Let W ∼ Laplace(1) (fW (w) = 12 e−|w| , h(W ) = 1 + log 2, e2h(W ) = 4e2 , J(W ) = 1,
fW (0) = 12 ), X ∼ N (0, σ 2 ), and V = sgn(X + W ) ∈ {−1, +1}. By symmetry, P(V = 1) = 12 , so
I(X + W ; V ) = H(V ) = log 2 and e−2I(X+W ;V ) = 14 , giving the exact raw right-hand side
RHS(σ) =

1
πe 2
(2πeσ 2 ) + 4e2 = 4e2 +
σ .
4
2

The convolution Y = X + W has the exact closed-form symmetric density
2

"

eσ /2 −y
σ2 − y
e erfc √
fX+W (y) =
4
2σ

!

σ2 + y
+ e erfc √
2σ
y

!#

,

(29)

so h(X + W ) = −2 0∞ fX+W (y) log fX+W (y) dy. Conditioned on X = x, P(V = 1 | X = x) =
1 − 12 e−x for x ≥ 0 and 12 ex for x < 0, so by symmetry of H2 (p) = H2 (1 − p),
R

H(V | X) = 2

Z ∞

H2
0


1 −σz
2e


ϕ(z) dz,

2

I(X; V ) = log 2 − H(V | X),

where ϕ(z) = (2π)−1/2 e−z /2 . As σ → 0+ , de Bruijn’s identity gives h(X + W ) = h(W ) +
1
1 2
1 −t
2
2
2
2 J(W )σ + o(σ ) = h(W ) + 2 σ + o(σ ). For I(X; V ), set g(t) := log 2 − H2 ( 2 e ) for t ≥ 0;
then g(0) = g ′ (0) = 0 and g ′′ (t) = (2et − 1)−1 − 21 e−t log(2et − 1) ≤ 1 for all t ≥ 0, so
0 ≤ g(t) ≤ 12 t2 globally while g(t)/t2 → 21 as
t → 0+ . By dominated convergence (dominated
R∞ 1 2
1 2
1
2
by 2 z ϕ(z) ∈ L ), limσ→0+ I(X; V )/σ = 2 0 2 z ϕ(z) dz = 12 (reflecting the Cauchy-Schwarz
saturation J(W )−4fW (0)2 = 1−1 = 0). Hence h(X+W )−I(X; V ) = h(W )+o(σ 2 ), so LHS(σ) =
2
2
4e2 + o(σ 2 ) while RHS(σ) = 4e2 + πe
2 σ , establishing (8). Numerically, (RHS(σ) − LHS(σ))/σ
decreases from πe/2 ≈ 4.27 as σ → 0+ to ≈ 0.88 at σ = 1/5, reflecting higher-order cancellation
that makes certified ball integration essential at σ = 1/5.
15


Rigorous Arb Tail Bounds (verify_zero_float.py, Cert 4). For any σ ∈ (0, 12 ] and y ≥ 2,
2
using erfc(u) ≤ 2 (u ∈ R) and erfc(u) ≤ e−u (u > 0) in (29) gives
2

eσ /2
3 2
2
2
2 
fX+W (y) ≤
2e−y + e−σ /2−y /(2σ ) ≤ eσ /2 e−y ≤ e−y < e−1 ,
4
4
since 34 e1/8 < 1 and y 2 /(2σ 2 ) ≥ 2y ≥ y. Because t 7→ −t log t is strictly increasing on (0, e−1 ],
we obtain for every L ≥ 2:
0 ≤ −2

Z ∞
L

fX+W (y) log fX+W (y) dy ≤ 2

For H(V | X), using H2 (p) ≤ log 2 and
0 ≤ 2

Z ∞

H2


Z0

Z ∞
L

ye−y dy = 2(L + 1)e−L .

(30)

R ∞ −z 2 /2
2
dz ≤ Z0−1 e−Z0 /2 gives for every Z0 > 0:
Z0 e

1 −σz
2e


2 log 2 −Z 2 /2
ϕ(z) dz ≤ √
e 0 .
2π Z0

(31)

Combining Johansson’s certified FLINT-Acb ball integration on [0, 25] and [0, 10] with (30)
(< 7.3 × 10−10 ) and (31) (< 1.1 × 10−23 ) certifies RHS − LHS ∈ [0.0223859, 0.0223861] > 0 at
σ = 1/10 and [0.0350989, 0.0350991] > 0 at σ = 1/5.
Part (c): Exponential Ramp Witness.
Let W ∼ Exp(1) (h(W ) = 1, e2h(W ) = e2 ), X ∼ Unif([0, ε]) (0 < ε < 1), and Y = X + W ,
whose density is fY (y) = (1 − e−y )/ε on [0, ε] and ce−y on (ε, ∞) with c = (eε − 1)/ε and tail
probability
p0 = P(Y > ε) = (1 − e−ε )/ε. Thus h(Y ) = hhead + p0 (ε + 1 − log c) with hhead =
Rε
− 0 fY (y) log fY (y) dy. Partitioning [0, ε] into m equal bins Bj = [j∆, (j + 1)∆] (∆ = ε/m,
0 ≤ j ≤ m − 1) and setting V = 0 on (ε, ∞) yields exact bin probabilities pj = (∆ − (e−j∆ −
e−(j+1)∆ ))/ε. Conditioned
on X = x ∈ [0, ε]: (i) the
tail bin has P(V = 0 | x) = e−(ε−x) , whose
R ε −(ε−x)
R ε −u
−1
−(ε−x)
−1
contribution −ε
log e
dx = ε
du evaluates to (1 − (1 + ε)e−ε )/ε; (ii)
0 e
0 ue
each full bin Bj (j R≥ 1) with x ≤ aj := j∆ has P(V = j | x) = ex dj where dj := e−aj − e−(j+1)∆ ,
a
contributing −ε−1 0 j ex dj (x + log dj ) dx = −(dj /ε)((aj − 1)eaj + 1 + (log dj )(eaj − 1)); and (iii)
the single partial bin containing x ∈ [aj , aj+1 ] has probability 1 − e−(aj+1 −x) , so summing over
R
j = 0, . . . , m − 1 and substituting u = aj+1 − x yields −∆−1 0∆ (1 − e−u ) log(1 − e−u ) du. Adding
all three contributions gives
I(Y ; V ) = H(V ) = −p0 log p0 −

m−1
X

pj log pj ,

j=0

H(V | X) =


X dj 
1 − (1 + ε)e−ε m−1
−
(aj − 1)eaj + 1 + (log dj )(eaj − 1)
ε
ε
j=1

1
−
∆

Z ∆
0

(1 − e−u ) log(1 − e−u ) du,

with I(X; V ) = H(V ) − H(V | X), LHS = e2(h(Y )−I(X;V )) , and RHS = ε2 e−2H(V ) + e2 . To
enclose the integrable 0 log 0 endpoint at y = 0 and u = 0 rigorously in FLINT-Arb (Cert 5 of
verify_zero_float.py), we split at δ1 = ε/104 and
δ = ∆/104 . Since 0 ≤ fY (y) ≤ fY (δ1 ) <
R δ1 2
−1
e on [0, δ1 ], monotonicity of −t log t yields 0 ≤ − 0 fY (y) log fY (y) dy ≤ −δ1 fY (δ1 ) log fY (δ1 )
(and similarly on [0, δ2 ]), certifying RHS − LHS ∈ [0.000773, 0.000775] > 0 at m = 100 and
[0.002303, 0.002305] > 0 at m = 200 for ε = 1/10.

7

Proof of Theorem 1.6: Non-Log-Concave Families

Proof of Theorem 1.6. Part (a). For the standard logistic density fLog (w) = e−w /(1 + e−w )2
with CDF F (w) = (1 + e−w )−1 , direct integration gives h(W ) = 2, so e2h(W ) = e4 . Its score
16


is S(w) = (log fLog )′ (w) = 1 − 2F (w) = − tanh(w/2). Because F (W ) ∼ Unif((0, 1)), we have
S(W ) ∼ Unif((−1, 1)) exactly, so h(S(W )) = log 2 and e2h(S(W )) = 4. Hence
P (Logistic) =

e2
e4 · 4
= 2.
2
(2πe)
π

For the standard Cauchy density fCau (w) = (π(1 + w2 ))−1 , we have h(W ) = log(4π) so
e2h(W ) = 16π 2 . Writing W = tan Θ with Θ ∼ Unif((− π2 , π2 )), its score is
S(W ) = −

2W
= − sin(2Θ),
1 + W2

where 2Θ√∼ Unif((−π, π)), so S(W ) follows the arcsine distribution on (−1, 1) with density
g(s) = (π 1 − s2 )−1 . Its differential entropy is
1
h(S(W )) = log π +
2π

Z π/2
−π/2

log(cos2 θ) dθ = log π − log 2 = log

π
,
2

whence e2h(S(W )) = π 2 /4 and therefore
16π 2 · (π 2 /4)
π2
=
.
(2πe)2
e2

P (Cauchy) =

Thus P (Logistic) P (Cauchy) = 1, and e < 2.71829 < 3.14159 < π yields e2 /π 2 < 34 < 1 <
4
2 2
3 < π /e . In particular, since the logistic density is smooth, log-concave, and has finite
variance and Fisher information (J = 1/3), P (Logistic) < 1 combined with Theorem 1.2(c) (or
Theorem 1.4(a)) directly refutes (2) for logistic noise.
√
Part (b). For Student-t(ν) (ν ≥ 1) with density fν (w) = ( ν B( ν2 , 12 ))−1 (1 + w2 /ν)−(ν+1)/2 ,
√
ν+1
ν
ν 1
′
standard integration gives h(tν ) = ν+1
2 [ψ( 2 ) − ψ( 2 )] + log( ν B( 2 , 2 )), where ψ = Γ /Γ is the
2
digamma function. The score S(w) = −(ν + 1)w/(ν + w ) is odd and maps (0, ∞) two-to-one
√
√
onto (0, Smax ] with Smax = (ν + 1)/(2 ν). Substituting w = ν tan θ (θ ∈ (0, π/2)) gives
S(w) = −Smax sin(2θ) and density pθ (θ) = 2(cos θ)ν−1 /B( ν2 , 12 ) for |θ| on (0, π/2). Setting
α = 2θ ∈ (0, π/2) so that |s| = Smax sin α has preimages θ1 = α/2 and θ2 = π2 − α/2 with
| ds/ dθ| = 2Smax cos α, the even density gν (s) of S(tν ) satisfies
gν (Smax sin α) Smax cos α = g̃ν (α) :=

cosν−1 (α/2) + sinν−1 (α/2)
,
2 B( ν2 , 12 )

yielding the trigonometric fold integral representation
h S(tν ) = −2


Z π/2
0

g̃ν (α) log


g̃ν (α)
Smax cos α


dα.

(32)

At ν = 3, cos2 (α/2) + sin2 (α/2) = 1 and B( 32 , 12 ) = π2 give the constant fold density g̃3 (α) ≡ π1
√
√
on (0, π/2) with Smax (3) = √23 (so S(t3 ) is exact arcsine on (−2/ 3, 2/ 3)), whence

2π
2
h S(t3 ) = log √ +
3 π

Z π/2
0

π
log cos α dα = log √ ,
3

√
√
while h(t3 ) = 2[ψ(2) − ψ( 32 )] + log( 23π ) = log(8 3π) − 2. Consequently e2h(t3 ) = 192π 2 e−4 and
e2h(S(t3 )) = π 2 /3, yielding the exact closed form

P (t3 ) =

192π 2 e−4 · (π 2 /3)
16π 2
16 · 10
2
=
<
=
< 1
2
2
6
2
4π e
e
20
5
17


(using π 2 < 10 and e3 > 20). For the remaining parameters, rigorous FLINT-Arb certification
(verify_zero_float.py, Cert 6) integrates (32) on [δ, π2 − δ] (δ = π2 · 10−4 ), bounds [0, δ] via
monotonicity of cosν−1 (α/2) and sinν−1 (α/2), and bounds [ π2 − δ, π2 ] using 2u
π ≤ sin u ≤ u on
Rδ
2δ
(0, δ] (so 0 log sin u du ∈ [δ(log π − 1), δ(log δ − 1)]). This certifies
P (t11/10 ) ∈ [1.046 ± 4 × 10−4 ] > 1,

P (t23/20 ) ∈ [0.942 ± 5 × 10−4 ] < 1,

P (t2 ) ∈ [0.4211 ± 3 × 10−5 ] < 1,

P (t3 ) ∈ [0.3914 ± 3 × 10−5 ] < 1,

P (t5 ) ∈ [0.5206 ± 6 × 10−5 ] < 1,

P (t10 ) ∈ [0.82299 ± 8 × 10−6 ] < 1.

To verify continuity of ν 7→ P (tν ) on [1, ∞), fix any M > 1. For ν ∈ [1, M ], the functions B( ν2 , 12 )
√
and Smax (ν) = (ν + 1)/(2 ν) are continuous
and bounded above and away from 0, while for
√
all α ∈ (0, π/2) we have cos(α/2) ≥ 1/ 2 and thus cosν−1 (α/2) + sinν−1 (α/2) ∈ [2(1−M )/2 , 2].
Hence g̃ν (α) ∈ [cM , CM ] uniformly on [1, M ] × (0, π/2) for constants 0 < cM ≤ CM < ∞, so the
′ (1 + | log cos α|) ∈ L1 (0, π/2). By the dominated
integrand in (32) is uniformly dominated by CM
convergence theorem, ν 7→ h(S(tν )) (and therefore ν 7→ P (tν )) is continuous on [1, ∞), so the
23
intermediate value theorem guarantees at least one crossing ν∗ ∈ ( 11
10 , 20 ) (located numerically
2
at ν∗ ≈ 1.12102479 in 50-digit mpmath). Because E[tν ] = ∞ for ν ≤ 2, Theorem 1.2 does not
apply at ν∗ . By contrast, for every ν > 2 we have fν ∈ W 1,1 (R), E[t2ν ] = ν/(ν − 2) < ∞, and
J(tν ) = (ν + 1)/(ν + 3) < ∞; hence the certified bounds P (tν ) < 1 at ν ∈ {3, 5, 10} combine
with Theorem 1.2(c) and Proposition 2.2(b) to prove that tν and t⊗n
(n ≥ 1) violate (2) for
ν
ν ∈ {3, 5, 10}.
Part (c). Write Wd = Bd + G with B ∼ Unif({−1, +1}) independent of G ∼ N (0, 1). The
2
2
density is fd (w) = (2π)−1/2 e−(w +d )/2 cosh(dw), with score Sd (w) = −w + d tanh(dw) and
derivative Sd′ (w) = −1 + d2 sech2 (dw). Thus Wd is log-concave (Sd′ ≤ 0 everywhere) if and only if
d ≤ 1, where every d ∈ (0, 1] violates (2) by Theorem 1.4(a) (numerically, P (W1 ) ≈ 0.38150356).
Certified bimodal non-log-concave refutation at d = 11/10. For d > 1, Sd′ (w) vanishes uniquely
on (0, ∞) at w0 := d−1 arcosh(d) > 0, so Sd is strictly monotone on each of the three intervals
I1 = (−∞, −w0 ), I2 = (−w0 , w0 ), and I3 = (w0 , ∞). Writing the pushforward density of Sd (Wd )
P
as gSd (s) = k:s∈Sd (Ik ) pk (s) where pk (s) = fd (wk (s))/|Sd′ (wk (s))| ≥ 0, we have pk (s) ≤ gSd (s)
and therefore − log gSd (s) ≤ − log pk (s) for every k. Integrating yields the branch-dominance
upper bound
h Sd (Wd ) =


=

3
X
1
1
pk (s) log
pk (s) log
ds ≤
ds
gSd (s)
pk (s)
R k
k=1 Sd (Ik )

Z X
3 Z
X

k=1 Ik

Z

fd (w) log


|Sd′ (w)|
dw = h(Wd ) + E log |Sd′ (Wd )| ,
fd (w)

(33)

and consequently P (Wd ) ≤ Pub (Wd ) := exp(4h(Wd ) + 2E[log |Sd′ (Wd )|])/(2πe)2 . To certify
Pub (W11/10 ) < 1 rigorously in FLINT-Arb (verify_zero_float.py, Cert 7), we use even
symmetry and integrate on [0, L] (L = 12, U = L − d > 4) via acb.integral:
2

• On [L, ∞), fd (w) ≤ (2π)−1/2 e−(w−d) /2 < e−1 yields both the entropy tail bound 0 ≤
R
−U 2 /2 and the score-derivative tail bound
−2 L∞ fd log fd ≤ √22π ( U +1/U
+ log(2π)
2
2U )e
√

∞

2
2
e−U /2 log 1 − d2 sech2 (dL) ≤ 2
fd (w) log |Sd′ (w)| dw ≤ 0.
2π U
L

Z

• Around the simple zero w0 on [w0 − δ, w0 + δ] (δ = 10−4 ), Sd′ (w) is strictly decreasing with
|Sd′′ (w)| = 2d3 sech2 (dw) tanh(dw) ∈ [m1 , M1 ] (m1 > 0, M1 δ < 1) and fd (w) ∈ [fmin , fmax ],
so the mean value theorem gives m1 |w − w0 | ≤ |Sd′ (w)| ≤ M1 |w − w0 | < 1, whence
R +δ
2 ww00−δ
fd log |Sd′ | ∈ [4fmax δ(log(m1 δ) − 1), 4fmin δ(log(M1 δ) − 1)].
18


This certifies P (W11/10 ) ≤ Pub (W11/10 ) ∈ [0.764663 ± 5 × 10−7 ] < 1 (with exact 50-digit
value P (W11/10 ) ≈ 0.355780). Since W11/10 has finite moments of all orders and finite Fisher
⊗n
information, Theorem 1.2(c) and Proposition 2.2(b) prove that W11/10 and W11/10
(n ≥ 1)
violate (2). Numerically, preimage summation in 50-digit mpmath yields P (W1.45 ) ≈ 0.91966 <
1 < 1.02240 ≈ P (W1.50 ) and locates the crossing near d∗ ≈ 1.494630.
Rigorous proof of limd→∞ P (Wd ) = 4. First, h(Wd ) = H(B) + h(Wd | B) − H(B | Wd ) =
log 2 + 12 log(2πe) − H(B | Wd ), and since P(B =
̸ sgn(Wd )) = P(G < −d) → 0, Fano’s inequality
gives H(B | Wd ) → 0, so limd→∞ h(Wd ) = log 2 + 12 log(2πe). It therefore suffices to prove
limd→∞ h(Sd (Wd )) = 21 log(2πe).
For the upper bound, Tweedie’s formula [21, 15] (or direct computation) gives E[G | Wd =
w] = w − d tanh(dw) = −Sd (w), so Jensen’s inequality yields Var(Sd (Wd )) = E[Sd (Wd )2 ] ≤
E[G2 ] = 1. By the Gaussian maximum-entropy principle, h(Sd (Wd )) ≤ 12 log(2πe) for every
d > 0, whence lim supd→∞ h(Sd (Wd )) ≤ 12 log(2πe).
For the lower bound, take d ≥ 4 (so w0 = d−1 arcosh(d) < 1) and split R = Ed ∪ Vd into
the outer region Ed := {|w| > 1} and the valley Vd := [−1, 1], decomposing gSd (s) = gout,d (s) +
gval,d (s) into the corresponding pushforward densities. On Ed , |Sd′ (w)| = 1 − d2 sech2 (dw) ∈ [1 −
−2d
√
4d2 e−2d , 1] ⊂ [0.97, 1] and fd (w) ≤ 1+e
, so summing the two monotone outer branches (1, ∞)
2 2π
−8

1+e√
< 12 for all s ∈ R and d ≥ 4. Moreover,
and (−∞, −1) gives the uniform bound gout,d (s) ≤ 0.97
2π
for each fixed s ∈ R, the unique outer preimages w± (s) ∈ Ed (defined once Sd (1) = d tanh(d)−1 >
|s|) satisfy w± (s) ∓ d → −s and |Sd′ (w± (s))| → 1, so gout,d (s) → 12 ϕ(s) + 12 ϕ(s) = ϕ(s). In the
valley Vd , for any fixed s ∈ R and d > 2|s| + 4 we have Sd (1) > d2 − 1 > |s|, so s has no preimage
in [−1, −w0 ] ∪ [w0 , 1] and a single preimage w2 (s) ∈ (−w0 , w0 ), where d| tanh(dw2 )| ≤ |s| + 1 ≤ d2
2
implies Sd′ (w2 ) ≥ 34 d2 − 1 ≥ 1 and hence gval,d (s) ≤ fd (w2 (s)) ≤ (2π)−1/2 e−(d−1) /2 → 0. Thus
gSd (s) → ϕ(s) < 1 pointwise for every s ∈ R. By Fatou’s lemma applied to the nonnegative
functions 1{gS ≤1} (−gSd log gSd ),
d

Z

lim inf
d→∞

−gSd (s) log gSd (s) ds ≥


{gSd ≤1}

Z

−ϕ(s) log ϕ(s) ds =


R

1
log(2πe).
2

On the complementary set {gSd > 1}, the uniform bound gout,d < 21 implies gval,d > 12 and
P
gSd < 2gval,d . Using u log u ≤ u3/2 for u ≥ 1 (so (2t) log(2t) ≤ 3t3/2 for t ≥ 12 ) and ( 3k=1 ak )3/2 ≤
3/2

2 3k=1 ak over the three monotone subintervals [−1, −w0 ], [−w0 , w0 ], [w0 , 1] of Vd , changing
variables on each branch gives
P

0 ≤

Z
{gSd >1}

gSd (s) log gSd (s) ds ≤ 3

Z

gval,d (s)

3/2

ds ≤ 6

Z 1

R
3

−1

fd (w)3/2 |Sd′ (w)|−1/2 dw.

2

On [−1, 1], fd√
(w)3/2 ≤ e− 4 (d−1) . By even symmetry, split [0, 1] according to y = cosh(dw):
where y ≤ d/ 2 we have Sd′ (w) ≥ 1, so |Sd′ |−1/2 ≤ 1; where y ≥ 2d we have |Sd′ (w)| ≥ 34 , so
p
√
√
|Sd′ |−1/2 ≤ 2; and where y ∈ [d/ 2, 2d], we have sinh(dw) = y 2 − 1 ≥ y/ 2 (for d ≥ 4), so
substituting y = cosh(dw) gives
Z
√

{y∈[d/ 2,2d]}

|Sd′ (w)|−1/2 dw =

y dy

Z 2d

p
p
√
d/ 2 d y 2 − 1 |d2 − y 2 |

√ Z
√
2 2d
dy
4 2
≤ 3/2
≤
≤ 2.
√ p
d
d
|y − d|
d/ 2

− 34 (d−1)2
→ 0.
{gSd >1} gSd log gSd ds ≤ 60 e
1
Combining both sets proves lim inf d→∞ h(Sd (Wd )) ≥ 2 log(2πe), hence limd→∞ h(Sd (Wd )) =
1
2
2 log(2πe) and limd→∞ P (Wd ) = (4 · 2πe)(2πe)/(2πe) = 4.

Thus

R1

′
−1/2 dw ≤ 2(1 + 2 + 2) = 10, yielding
−1 |Sd (w)|

19

R


(b) Non-log-concave Student-t(ν) family
1.4

1.0

Gaussian (p = 2)
Unique equality

Score-entropy product P(tν)

Score-entropy product P(W) = N(W)N(S(W))

(a) Log-concave laws: P(W) ≤ 1 (Gaussian unique)

0.8
0.6
0.4

Gaussian optimum P() = 1
Gen. Gaussian e−|w| (p > 1)
Gamma(k) (k > 1)
Logistic e2/π2 ≈ 0.7487
p

0.2
0.0

1

2

3

4

Shape parameter (p or k)

5

1.2

ν * ≈ 1.1210

1.0
0.8
0.6

Threshold P = 1
Student-t(ν) (ν ≥ 1)
Cauchy (ν = 1): π2/e2 ≈ 1.3357
Finite variance (ν > 2; cert. ν = 3, 5, 10)

0.4
6

2

4

6

Degrees of freedom ν

8

10

Figure 1: Normalized score-entropy product P (W ) = N (W ) N (S(W )) across parametric families.
(a) Log-concave densities obey the Score-Entropy Santaló upper bound P (W ) ≤ 1 (Theorem 1.3),
p
shown for the generalized Gaussian family fp (w) ∝ e−|w| (p ≥ 1) with unique equality at the
Gaussian (p = 2). (b) Non-log-concave Student-t(ν) densities cross P = 1 near ν∗ ≈ 1.1210,
linking the Cauchy law P = π 2 /e2 and certified finite-variance violations at ν ∈ {3, 5, 10}
(diamond markers).

8

Verification and Reproducibility

All computational certificates, tests, and formal combinatorial scripts are archived under the
MIT license at
https://github.com/lluiseriksson/courtade-strong-epi-rigidity
with automated GitHub Actions continuous integration covering four verification artifacts:
(1) Zero-Float Exact-Q and FLINT-Arb Certificates (verify/verify_zero_float.py):
Passes an internal AST audit with (0, 0, 0) (zero floating-point literals, zero math, numpy,
scipy, or mpmath imports, and zero float() calls). Implements pure-Q rational bounds
for log and exp with explicit |y| < 1 assertions and geometric/Taylor remainders certifying
Logistic vs. Cauchy (e2 /π 2 < 3/4 < 1) and the Uniform Cube witness (ε = 1/10, m = 100),
plus FLINT-Arb/Acb enclosures implementing the analytic tail and endpoint bounds of
23
Section 5 and Theorem 1.6(b)-(c) (including Student-t at ν ∈ { 11
10 , 20 , 2, 3, 5, 10} and the
11
bimodal Gaussian mixture branch-dominance certificate at d = 10 ).
(2) 50-Digit Independent High-Precision Cross-Check (verify/hp_check.py): Independently evaluates all witnesses, the Laplace asymptotic ratio −πe/2, the Gaussian
positive control, the branch-dominance bound at d = 1.1, Student-t at ν ∈ {3, 5, 10}, and
the numerically located crossings ν∗ and d∗ at 50+ decimal digits in mpmath (HP_ALL_PASS).
(3) Adversarial Test Suite (tests/test_sepi.py): Runs under pytest -W error (9/9
tests passing), verifying AST (0, 0, 0) hygiene, rational enclosure bracketing, all-n tensorization and affine invariance, Fenchel-Young and three-term Santaló deficit identities on
the logistic law, Gaussian positive controls, Cauchy negative controls, and the bimodal
mixture and Student-t bounds.
(4) Pure Init-Only Lean 4.36.0 Combinatorial Check: The Lean modules Basic.lean
and AuditAxioms.lean (under lean/) compile with -DwarningAsError=true, zero sorry,
zero admit, zero native_decide, and axioms strictly contained in {propext, Quot.sound}
20


(b) Uniform cube m-bin ramp witness (all n ≥ 1)

(a) Laplace witness vs. Gaussian control (V = sgn(X + W))
25

2

SEPI gap (LHS − RHS) × 103

Scaled SEPI gap (LHS − RHS)/σ2

3

1
0

−1
−2
−3

Laplace limit −πe/2 ≈ − 4.2699
W ∼ Laplace(1) (SEPI violated)
W ∼ (0, 1) (control: holds)

−4
0.00

0.05

0.10

0.15

0.20

0.25

Gaussian perturbation scale σ

0.30

Uniform cube W ∼ Unif([−1, 1]n), ε = 0.1
Certified Arb/Q points (m = 100, 1000)

20
15
10
5
0

−5

0.35

101

102

103

Number of ramp quantization bins m (log scale)

Figure 2: Certified violations of Courtade’s Strong EPI (2) (lifting verbatim to all dimensions
n ≥ 1 by Proposition 2.2(b)). (a) Laplace noise W ∼ Laplace(1) with X ∼ N (0, σ 2 ) and
V = sgn(X + W ) exhibits a negative scaled gap approaching −πe/2 as σ → 0+ , in contrast to
the Gaussian positive control W ∼ N (0, 1). (b) Uniform cube m-bin ramp witness at ε = 0.1,
with pure-Q and FLINT-Arb certified points at m = 100 and m = 1000.
Table 1: Directed-rounded numerical summary across Layer 1 (zero-float pure-Q / FLINT-Arb;
all lower bounds rounded down, upper bounds rounded up, and Arb enclosures displayed as
outward-rounded intervals) and Layer 2 (50-digit mpmath). Witness gaps are in raw entropy
power units (2πe) N (·) and lift identically to all n ≥ 1.
Target / Quantity

Layer 1 Directed Bounds (AST (0, 0, 0))

Layer 2 (50-dps)

Verdict

1
Uniform Cube (ε = 10
, m = 100) ≥ 0.003564791456 (pure Q)
1
Uniform Cube (ε = 10
, m = 1000) [0.004345929643, 0.004345929644] (Arb)
1
)
[0.0223859, 0.0223861] (Arb)
Laplace+Gauss (σ = 10
Laplace+Gauss (σ = 15 )
[0.0350989, 0.0350991] (Arb)
1
Exponential (ε = 10
, m = 100)
[0.000773, 0.000775] (Arb)
1
Exponential (ε = 10
, m = 200)
[0.002303, 0.002305] (Arb)
Logistic P = e2 /π 2
≤ 0.748667909944 < 1 (Q/Arb)

Cauchy P = π 2 /e2
11 23
Student-t (ν = 10
, 20 )
Student-t (ν = 3, 5, 10)
Bimodal GM (d = 11
)
10
1
Gaussian control (σ = 10
)

+0.003564791457
Violates SEPI
+0.004345929643
Violates SEPI
+0.022385995914
Violates SEPI
+0.035098969567
Violates SEPI
+0.000774260634
Violates SEPI
+0.002304342429
Violates SEPI
0.748667909943
P <1
[1.335705707054, 1.335705707056] > 1
1.335705707055
P >1
[1.045, 1.047] > 1 > [0.941, 0.943] (Arb)
ν∗ ≈ 1.121024788167
Crossing
16π 2 /e6 ; [0.5205, 0.5207], [0.82298, 0.82301] 0.3914, 0.5206, 0.8230
Violates SEPI
P ≤ Pub ∈ [0.764662, 0.764664] < 1
P ≈ 0.355780 ≤ 0.764663 Violates SEPI
Positive control (pytest)
LHS − RHS > 0
Holds

(zero Classical.choice). We state its scope plainly: because an Init-only Lean environment has no real-analysis or measure-theory library, no measure-theoretic or real-analytic
theorem is formalized in Lean. Rather, Lean machine-checks the finite combinatorial, integer,
P
2
and cleared-denominator rational skeletons (probability conservation m−1
j=0 (2j + 1) = m ,
Pm−1
full-bin sum 2 ℓ=0 ℓ = m(m − 1), central-bin cancellation, the algebraic nonnegativity
and equality skeleton of the three-term deficit, Laplace saturation 1 − 4( 12 )2 = 0, the
rational inequality e2 /π 2 < 3/4 < 1 < 4/3 < π 2 /e2 from rational brackets on e and π,
Bernoulli’s bound 1 − (1 − ε)n ≤ nε in integer form, and cleared-denominator witness
margins). All measure-theoretic and analytic arguments are proved in full in Sections 3
to 6.

References
[1] S. Artstein, B. Klartag, and V. Milman, The Santaló point of a function, and a functional
form of the Santaló inequality, Mathematika 51(1/2) (2004), 33 to 48.
21


[2] S. Artstein-Avidan, B. Klartag, C. Schütt, and E. M. Werner, Functional affine-isoperimetry
and an inverse logarithmic Sobolev inequality, J. Funct. Anal. 262(9) (2012), 4181 to 4204.
[3] A. R. Barron, Entropy and the central limit theorem, Ann. Probab. 14(1) (1986), 336 to
342.
[4] N. M. Blachman, The convolution inequality for entropy powers, IEEE Trans. Inf. Theory
11(2) (1965), 267 to 271.
[5] S. G. Bobkov, G. P. Chistyakov, and F. Götze, Fisher information and the central limit
theorem, Probab. Theory Relat. Fields 159(1/2) (2014), 1 to 59.
[6] S. G. Bobkov and A. Marsiglietti, Variants of the entropy power inequality, IEEE Trans.
Inf. Theory 63(12) (2017), 7747 to 7752.
[7] S. Brazitikos, A. Giannopoulos, P. Valettas, and B.-H. Vritsiou, Geometry of Isotropic
Convex Bodies, Math. Surveys Monogr. 196, Amer. Math. Soc., Providence, RI (2014).
[8] U. Caglar, M. Fradelizi, O. Guédon, J. Lehec, C. Schütt, and E. M. Werner, Functional
versions of Lp -affine surface area and entropy inequalities, Int. Math. Res. Not. 2016(4)
(2016), 1223 to 1250.
[9] E. A. Carlen, Superadditivity of Fisher’s information and logarithmic Sobolev inequalities, J.
Funct. Anal. 101(1) (1991), 194 to 211.
[10] M. H. M. Costa, A new entropy power inequality, IEEE Trans. Inf. Theory 31(6) (1985),
751 to 760.
[11] T. A. Courtade, A strong entropy power inequality, IEEE Trans. Inf. Theory 64(4) (2018),
2173 to 2192 (arXiv:1602.03033, Feb. 2016).
[12] T. A. Courtade, M. Fathi, and A. Pananjady, Quantitative stability of the entropy power
inequality, IEEE Trans. Inf. Theory 64(8) (2018), 5691 to 5703.
[13] T. A. Courtade, G. Han, and Y. Wu, Counterexample to the vector generalization of Costa’s
entropy power inequality, and partial resolution, IEEE Trans. Inf. Theory 64(7) (2018), 5453
to 5454.
[14] A. Dembo, T. M. Cover, and J. A. Thomas, Information theoretic inequalities, IEEE Trans.
Inf. Theory 37(6) (1991), 1501 to 1518.
[15] B. Efron, Tweedie’s formula and selection bias, J. Amer. Statist. Assoc. 106(496) (2011),
1602 to 1614.
[16] M. Fradelizi and M. Meyer, Some functional forms of the Blaschke-Santaló inequality, Math.
Z. 256(2) (2007), 379 to 395.
[17] L. Gross, Logarithmic Sobolev inequalities, Amer. J. Math. 97(4) (1975), 1061 to 1083.
[18] O. Johnson, Information Theory and the Central Limit Theorem, Imperial College Press,
London (2004).
[19] J. Lehec, A direct proof of the functional Santaló inequality, C. R. Math. Acad. Sci. Paris
347(1/2) (2009), 55 to 58.
[20] M. Madiman, On the entropy of sums, Proc. IEEE Information Theory Workshop (ITW),
Porto (2008), 303 to 307.
22


[21] H. Robbins, An empirical Bayes approach to statistics, Proc. Third Berkeley Symp. Math.
Statist. Probab. 1 (1956), 157 to 163.
[22] C. E. Shannon, A mathematical theory of communication, Bell Syst. Tech. J. 27 (1948),
379 to 423 and 623 to 656.
[23] A. J. Stam, Some inequalities satisfied by the quantities of information of Fisher and
Shannon, Inf. Control 2(2) (1959), 101 to 112.

23
