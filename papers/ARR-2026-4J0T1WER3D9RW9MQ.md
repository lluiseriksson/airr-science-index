# Exact Phase Transitions, Resolvent Singular-Value Majorization, and the Unique Euclidean Singularity for Audenaert's Matrix Power-Mean In-Betweenness Conjectures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4J0T1WER3D9RW9MQ/](https://airr.science/papers/ARR-2026-4J0T1WER3D9RW9MQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4J0T1WER3D9RW9MQ/ARR-2026-4J0T1WER3D9RW9MQ-v1.pdf](https://airr.science/papers/ARR-2026-4J0T1WER3D9RW9MQ/ARR-2026-4J0T1WER3D9RW9MQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4J0T1WER3D9RW9MQ` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Functional Analysis
- **Keywords:** matrix power means, in-betweenness, distance monotonicity, angle monotonicity, Audenaert conjecture, unitarily invariant norms, Schatten norms, Bregman divergence, resolvent majorization, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264j0t1wer3d9rw9mq.v1](https://n2t.net/ark:/77985/a1arr20264j0t1wer3d9rw9mq.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Phase Transitions, Resolvent Singular-Value Majorization, and the Unique Euclidean Singularity for Audenaert's Matrix Power-Mean In-Betweenness Conjectures. AIRR.SCIENCE, ARR-2026-4J0T1WER3D9RW9MQ (v1). https://airr.science/papers/ARR-2026-4J0T1WER3D9RW9MQ/

```bibtex
@article{arr_2026_4j0t1wer3d9rw9mq,
  author  = {Lluis Eriksson},
  title   = {{Exact Phase Transitions, Resolvent Singular-Value Majorization, and the Unique Euclidean Singularity for Audenaert's Matrix Power-Mean In-Betweenness Conjectures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4J0T1WER3D9RW9MQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4J0T1WER3D9RW9MQ/},
}
```

## Abstract

For positive definite matrices X, Y in H_n^{++}(C), exponent p in R \ {0}, and weight t in [0, 1], the Bhagwat-Subramanian weighted matrix power mean is mu_p(t; X, Y) = (t X^p + (1 - t) Y^p)^{1/p}, extended continuously at p = 0 by the log-Euclidean mean mu_0(t; X, Y) = exp(t log X + (1 - t) log Y). Audenaert (2013) proved Euclidean (r = 2) distance monotonicity and angle monotonicity on p in [1, 2], conjectured both properties for all p >= 2, and with Kittaneh (2012) asked whether distance monotonicity holds in general Schatten r-metrics ||X - Y||_r. Subsequent work by Dinh, Dumitru, and Franco (2017, 2020) proved all-unitarily-invariant-norm in-betweenness at p = 1/2, Euclidean in-betweenness at p = 1/4, and gave an isolated counterexample at p = 6. We establish a sharp structural picture across the entire (p, r) in R x [1, inf] parameter plane in five theorems: (1) Resolvent Singular-Value Majorization and Bregman-Power Norm Domination: for all n >= 1, A, B in H_n^+, and s > 0, sigma_k(s^{1/2} (B + sI)^{-1/2} (A - B) (A + sI)^{-1/2})^2 <= sigma_k(A - B)^2 / (sigma_k(A - B) + s), yielding 0 <= R_q(A, B):= D_q(A)[A - B] - (A^q - B^q) with |||R_q(A, B)||| <= ||||A - B|^q||| <= |||A^q - B^q||| for every q in [1, 2] and every unitarily invariant norm |||.|||. (2) Complete All-UIN Resolution on [1/2, 1]: for every p in [1/2, 1], every n >= 1, and every unitarily invariant norm |||.|||, t -> |||Y - mu_p(t; X, Y)||| is monotonically non-decreasing on [0, 1]. (3) Unique Euclidean Singularity for p > 1: for every Schatten exponent r in [1, inf] \ {2}, every p > 1, and every n >= 2, both in-betweenness and distance monotonicity fail with boundary derivative -C_{p,r}(Y) eps^{1-p} + O(eps^{2-p} + 1) -> -inf; thus the Hilbert-Schmidt metric r = 2 is the unique Schatten metric surviving beyond the arithmetic mean p = 1. (4) Universal Unbounded Blow-Up on (-inf, 0) U (2, inf): for every p > 2, every t in (0, 1), every n >= 2, and every unitarily invariant norm, the distance ratio |||Y - mu_p(t; X, Y)||| / |||Y - X||| diverges as Theta((t(1-t))^{1/p} theta^{2/p - 1}) -> inf while Euclidean angle monotonicity simultaneously fails, completely refuting both of Audenaert's p > 2 conjectures down to the sharp barrier p = 2; likewise for every p < 0, the ratio diverges as Theta(M^{min(|p|/2, 1)}) -> inf. (5) Exact Transcendental Lower Phase Transitions: Euclidean in-betweenness fails for every p < p_*(2) = 0.1802371093428306... (including the log-Euclidean mean p = 0), and operator-norm in-betweenness fails for every p < p_*(inf) = 0.2771079188168522..., the unique root of ((1 - p)/p)^{1 - p} = 2; in particular, p = 1/4 strictly separates Euclidean from operator-norm in-betweenness, and n >= 3 Euclidean angle monotonicity breaks down at p = 1/10. All rational witnesses, threshold brackets, and universal algebraic cores are verified across four reproducible layers: 14 zero-float exact-Q certificates (W01-W14, AST=(0,0,0,0)), 27/27 adversarial pytest -W error checks, an axiom-audited pure Init-only Lean 4.36.0 formalization (9 universal algebraic/Sym2 theorems depending only on [propext] and 10 kernel-checked matrix/threshold certificates depending on zero axioms, 0 sorry, 0 Classical.choice, 0 Quot.sound, 0 warnings), and SHA-256 manifest provenance.

## Full Text

AIRR.SCIENCE · ARR-2026-4J0T1WER3D9RW9MQ v1 [Functional Analysis] 13 Dec 2026

Exact Phase Transitions, Resolvent Singular-Value
Majorization, and the Unique Euclidean Singularity
for Audenaert’s Matrix Power-Mean In-Betweenness
Conjectures
Lluis Eriksson
Independent Researcher

(editor@airr.science)

December 13, 2026
Abstract
For positive definite matrices X, Y ∈ Hn++ (C), exponent p ∈ R \ {0}, and weight t ∈ [0, 1],
the Bhagwat–Subramanian weighted matrix power mean is µp (t; X, Y ) = (tX p +(1−t)Y p )1/p ,
with µ0 (t; X, Y ) = exp(t log X + (1 − t) log Y ) the log-Euclidean mean. Audenaert (2013)
proved that µp satisfies Euclidean (r = 2) distance monotonicity and angle monotonicity on
p ∈ [1, 2], conjectured both properties for all p ≥ 2, and with Kittaneh (2012) asked whether
distance monotonicity holds in general Schatten r-metrics ∥X − Y ∥r . Subsequent work by
Dinh, Dumitru, and Franco (2017, 2020) proved all-unitarily-invariant-norm in-betweenness
at p = 1/2, Euclidean in-betweenness at p = 1/4, and gave an isolated counterexample at
p = 6.
We establish a sharp structural picture across the entire (p, r) ∈ R × [1, ∞] parameter
plane in five theorems: (1) Resolvent Singular-Value Majorization and Bregman–Power
Norm Domination: for all n ≥ 1, A, B ∈ Hn+ , and s > 0, σk s1/2 (B + sI)−1/2 (A − B)(A +
2
sI)−1/2 ≤ σk (A − B)2 /(σk (A − B)+ s), yielding 0 ⪯ Rq (A, B) := Dq (A)[A − B] − (Aq − B q )
with |||Rq (A, B)||| ≤ ||||A − B|q ||| ≤ |||Aq − B q ||| for every q ∈ [1, 2] and every unitarily invariant
norm |||·|||. (2) Complete All-UIN Resolution on [1/2, 1]: for every p ∈ [1/2, 1], every n ≥ 1, and
every unitarily invariant norm |||·|||, t 7→ |||Y − µp (t; X, Y )||| is monotonically non-decreasing on
[0, 1]. (3) Unique Euclidean Singularity for p > 1: for every Schatten exponent r ∈ [1, ∞]\{2},
every p > 1, and every n ≥ 2, both in-betweenness and distance monotonicity fail; thus
the Hilbert–Schmidt metric r = 2 is the unique Schatten metric surviving beyond the
arithmetic mean p = 1. (4) Universal Unbounded Blow-Up on (−∞, 0) ∪ (2, ∞): for every
p > 2, every t ∈ (0, 1), every n ≥ 2, and every unitarily invariant norm |||·|||, the ratio
|||Y − µp (t; X, Y )|||/|||Y − X||| is unbounded with rate Θ((t(1 − t))1/p θ2/p−1 ) → ∞, and
Euclidean angle monotonicity simultaneously fails, completely refuting both of Audenaert’s
p > 2 conjectures down to the exact sharp barrier p = 2; likewise for every p < 0, the ratio
diverges at rate Θ(M min(|p|/2,1) ) → ∞. (5) Exact Transcendental Lower Phase Transitions:
Euclidean in-betweenness fails for every p < p∗ (2) ≈ 0.1802371 (including the log-Euclidean
mean p = 0), and operator-norm in-betweenness fails for every p < p∗ (∞) ≈ 0.2771079, the
unique root of ((1 − p)/p)1−p = 2; in particular, p = 1/4 strictly separates Euclidean from
operator-norm in-betweenness, and n ≥ 3 angle monotonicity breaks down at p = 1/10. All
rational witnesses, threshold brackets, and universal algebraic cores are certified by a zerofloat exact-Q verifier (14/14 checks, AST (0, 0, 0, 0)), 27/27 adversarial pytest checks, and
an axiom-audited pure Init-only Lean 4.36.0 formalization (0 sorry, 0 Classical.choice,
0 Quot.sound).

1

Introduction and Main Results

A fundamental geometric property of every scalar mean µ(x, y) on (0, ∞) is in-betweenness:
min(x, y) ≤ µ(x, y) ≤ max(x, y). Because the Loewner partial order on the cone Hn++ (C) of n×n
1


complex Hermitian positive definite matrices is not total for n ≥ 2, Audenaert [2] introduced
metric formulations of in-betweenness and monotonicity for a weighted matrix mean σt (X, Y )
(t ∈ [0, 1], σ0 (X, Y ) = Y , σ1 (X, Y ) = X) with respect to a metric δ on Hn++ (C):

 In-betweenness: δ Y, σt (X, Y ) ≤ δ(Y, X) for all X, Y ∈ Hn++ (C) and t ∈ [0, 1];

 Distance monotonicity: t 7→ δ Y, σt (X, Y ) is non-decreasing on [0, 1] for all X, Y ∈ Hn++ (C).
Alongside Euclidean distance δ2 (X, Y ) = ∥X − Y ∥F = (Tr(X − Y )2 )1/2 , Audenaert [2] studied
Euclidean angle monotonicity, requiring that the squared cosine
2
Tr[X µp (t; X, Y )]

fp (t; X, Y ) :=
Tr(X 2 ) Tr µp (t; X, Y )2

(1)

be monotonically non-decreasing on t ∈ [0, 1] (equivalently, the Hilbert–Schmidt angle between
X and µp (t; X, Y ) decreases as µp moves from Y toward X).
Our focus is the Bhagwat–Subramanian [4] weighted matrix power mean (which differs from
the Kubo–Ando [8] operator means outside p ∈ {−1, 1})
µp (t; X, Y ) :=

tX p + (1 − t)Y p

1/p

(p ∈ R \ {0}),

(2)

extended
 continuously at p = 0 by the log-Euclidean mean µ0 (t; X, Y ) := exp t log X + (1 −
t) log Y . By Audenaert’s affine semigroup lemma [2, Lemma 1], for every p ∈ R and every
metric δ, in-betweenness of µp over all (X, Y, t) is equivalent to distance monotonicity of µp over
all (X, Y ).
Prior state of the art. Audenaert [2] proved both Euclidean distance monotonicity and
Euclidean angle monotonicity of µp for p ∈ [1, 2], and conjectured both properties for all p ≥ 2
(also collected in Audenaert–Kittaneh [3, Section 4], where the authors additionally asked whether
µp is distance-monotonic in general Schatten r-metrics δr (X, Y ) = ∥X − Y ∥r ). Subsequently,
Dinh, Dumitru, and Franco [7] (referencing their 2017 study) noted an isolated numerical
counterexample at p = 6, proved that µ1/2 satisfies in-betweenness in every unitarily invariant
norm |||·|||, and established Euclidean in-betweenness at p = 1/4 (an earlier preprint by Dumitru
and Franco claiming [1/2, 1] was withdrawn due to an error in its Proposition 4). Until now, the
following core questions remained open:
(i) Does Audenaert’s p > 2 conjecture fail immediately for every p > 2, or is there a survival
window (2, pcrit ) below p = 6? What happens for angle monotonicity at p > 2 and p < 1?
(ii) Does all-unitarily-invariant-norm distance monotonicity hold across the full operator-convex
range p ∈ [1/2, 1]?
(iii) What is the answer to Audenaert–Kittaneh’s Schatten-r question for r ∈ [1, ∞] \ {2}?
(iv) Where do Euclidean (r = 2) and operator-norm (r = ∞) in-betweenness break down in
(0, 1/2), and does p = 1/4 extend to all unitarily invariant norms?
We resolve all four questions completely. Throughout, Hn+ and Hn++ denote the cones
of n × n complex Hermitian positive semidefinitePand positive definite matrices, σ1 (M ) ≥
k
· · · ≥ σn (M ) denote singular values, ∥M ∥(k) =
j=1 σj (M ) denotes the Ky Fan k-norm,
Pn
r
1/r
∥M ∥r = ( j=1 σj (M ) )
denotes the Schatten r-norm (1 ≤ r ≤ ∞, with ∥M ∥∞ = σ1 (M )),
and Dq (A)[H] denotes the Fréchet derivative of X 7→ X q at A ∈ Hn++ in direction H ∈ Hn .

2


1.1

Statement of Main Theorems

Theorem 1 (Resolvent Singular-Value Majorization and Bregman–Power Norm Domination).
Let n ≥ 1 and A, B ∈ Hn+ .
(a) (Resolvent Singular-Value Majorization.) For every s > 0 and every k ∈ {1, . . . , n},

2
σk s1/2 (B + sI)−1/2 (A − B)(A + sI)−1/2
≤

σk (A − B)2
.
σk (A − B) + s

(3)

Consequently, the positive semidefinite resolvent operator Ts (A, B) := s2 (A + sI)−1 (A −
B)(B + sI)−1 (A − B)(A + sI)−1 satisfies the pointwise eigenvalue bound


λk Ts (A, B) ≤ λk |A − B|2 (|A − B| + sI)−1
(1 ≤ k ≤ n).
(4)
(b) (Bregman–Power Norm Domination.) For every q ∈ [1, 2] and A, B ∈ Hn++ (and by
continuity on Hn+ for q ∈ (1, 2]), the operator-convexity Bregman remainder
Rq (A, B) := Dq (A)[A − B] − (Aq − B q )

(5)

satisfies Rq (A, B) ⪰ 0 and, for every unitarily invariant norm |||·||| on Mn (C),
|||Rq (A, B)||| ≤ ||||A − B|q ||| ≤ |||Aq − B q |||.

(6)

The constant 1 in the first inequality of (6) is sharp for every q ∈ (1, 2] (attained as A → 0
with B ̸= 0; at q = 1, R1 ≡ 0 identically), and the constant 1 in the second inequality is
sharp for every q ∈ [1, 2].
Theorem 2 (Complete All-UIN Resolution on p ∈ [1/2, 1]). For every p ∈ [1/2, 1], every
dimension n ≥ 1, every pair X, Y ∈ Hn++ , and every unitarily invariant norm |||·||| on Mn (C),
the function
t 7−→ |||Y − µp (t; X, Y )|||
is monotonically non-decreasing on [0, 1]. In particular, µp (t; X, Y ) satisfies Audenaert’s inbetweenness property |||Y − µp (t; X, Y )||| ≤ |||Y − X||| for every unitarily invariant norm.
Theorem 3 (The Unique Euclidean Singularity at r = 2 for p > 1). Let n ≥ 2, p > 1, and
r ∈ [1, ∞] \ {2}. Then the weighted matrix power mean µp (t; X, Y ) fails both in-betweenness and
distance monotonicity on Hn++ with respect to the Schatten r-metric ∥X − Y ∥r . Specifically, for
every r ∈ [1, ∞] \ {2} there exists a fixed Y ∈ H2++ such that, setting Xϵ = diag(1, ϵ) ⊕ In−2 and
Ye = Y ⊕ In−2 ,
d
Ye − µp (t; Xϵ , Ye ) r = −Cp,r (Y ) ϵ1−p + O(ϵ2−p + 1) −→ −∞
dt t=1−

(ϵ → 0+ )

(7)

with Cp,r (Y ) > 0. By contrast, for r = 2 the leading coefficient satisfies Cp,2 (Y ) ≤ 0 unconditionally for all Y ∈ H2++ , making the Hilbert–Schmidt metric r = 2 the unique Schatten metric
in [1, ∞] for which distance monotonicity survives past p = 1.
Theorem 4 (Sharp Refutation of Audenaert’s p > 2 Conjectures and Negative-p Blow-Up). Let
n ≥ 2, t ∈ (0, 1), and let |||·||| be any unitarily invariant norm on Mn (C).
(a) (Universal Blow-Up and Angle Breakdown for p > 2.) For every p > 2, letting u =
(cos(θ/2), − sin(θ/2))T , v = (cos(θ/2), sin(θ/2))T , and Xθ = (uu∗ + θ4 I2 ) ⊕ θ4 In−2 , Yθ =
(vv ∗ + θ4 I2 ) ⊕ θ4 In−2 , we have as θ → 0+ :


2
|||Yθ − µp (t; Xθ , Yθ )|||
−1
= Θ (t(1 − t))1/p θ p
−→ +∞,
|||Yθ − Xθ |||
3

(8)


and simultaneously Audenaert’s squared cosine (1) violates angle in-betweenness:
fp (t; Yθ , Xθ ) = 1 − (t(1 − t))2/p θ4/p + O(θ8/p + θ2 ) < 1 − 2θ2 + O(θ4 ) = fp (0; Yθ , Xθ ). (9)
In particular, both distance monotonicity and angle monotonicity fail for every p > 2 and
every t ∈ (0, 1).
(b) (Universal Negative-p Blow-Up.) For every p < 0 (setting γ := −p > 0), choosing
κ := 2/(1 − t), sin2 θM = κM −γ , ϵM = M −2−γ , YM = diag(1, M ) ⊕ In−2 , and XM =
R(θM ) diag(ϵM , M )R(θM )T ⊕ In−2 , we have as M → ∞:


|||YM − µp (t; XM , YM )|||
= Θ M min(γ/2, 1) −→ +∞.
|||YM − XM |||

(10)

Theorem 5 (Exact Transcendental Lower Phase Transitions, p = 1/4 Separation, and n ≥ 3
Angle Breakdown). Let n ≥ 2.
(a) (Exact Euclidean Lower Breakdown Threshold p∗ (2).) For p ∈ (0, 1/2), define
p
(x ∈ (0, 1)),
hp (x) := x + xp − 2 1 − 2p x(1+p)/2
and let p∗ (2) ∈ (0, 1/5] be the unique root of maxx∈(0,xcap (p)) hp (x) = 2p, where xcap (p)
solves x + xp = 2 − 2p. For every p ∈ (0, 1/5], the unique interior maximizer of hp is given
algebraically by
x∗ (p) =

!− 2
p
√
1−p
(1 + p) 1 − 2p + (1 + p)2 (1 − 2p) − 4p
,
2p

(11)

and p∗ (2) is rigorously certified to satisfy

p∗ (2) = 0.1802371093428306 . . . ∈

180237 180238
,
1000000 1000000


.

For every p < p∗ (2) (in particular, at the log-Euclidean mean p = 0 and at p = 1/6),
Euclidean distance monotonicity and in-betweenness fail on Hn++ .
(b) (Exact Operator-Norm Lower Threshold p∗ (∞) and Separation at p = 1/4.) Let p∗ (∞) ∈
(0, 1/2) be the unique root of the closed-form transcendental equation
1−p

1
−1
= 2,
(12)
p
rigorously certified to satisfy

p∗ (∞) = 0.2771079188168522 . . . ∈

277107 277108
,
1000000 1000000


.

For every p < p∗ (∞), operator-norm (r = ∞) distance monotonicity and in-betweenness fail
on Hn++ . In particular, at p = 1/4 (where 33 = 27 > 16 = 24 ), operator-norm in-betweenness
fails while Euclidean in-betweenness holds [7], strictly separating the Euclidean metric from
general unitarily invariant norms at p = 1/4.
(c) (n ≥ 3 Angle-Monotonicity Breakdown.) For every n ≥ 3, Euclidean angle monotonicity
fails at p = 1/10, certified by an explicit 3 × 3 integer-scaled positive definite pair at
p = 1/10, t = 1/20.
Figure 1 synthesizes the complete (p, r) phase diagram established by Theorems 1–5. Table 1
summarizes the exact status of every parameter regime.
4


Figure 1: Complete (p, r) phase diagram of matrix power-mean distance monotonicity and inbetweenness across power exponents p ∈ [−0.55, 2.55] and Schatten metrics r ∈ [1, ∞] (vertical
axis mapped via 1 − 1/r). Green shaded band: all unitarily invariant norms hold for all n ≥ 1
on p ∈ [1/2, 1] (Theorem 2). Bold green line at r = 2: unique Euclidean survival spike on
(1, 2] surrounded by universal failure for every r ̸= 2 (Theorem 3). Crimson bands: unbounded
blow-up for all unitarily invariant norms on p < 0 and p > 2 (Theorem 4). Red segments and
markers in [0, 1/2): exact lower thresholds p∗ (2) ≈ 0.18024 and p∗ (∞) ≈ 0.27711 with certified
strict separation at p = 1/4 (Theorem 5).

2

Resolvent Singular-Value Majorization and All-UIN Monotonicity on [1/2, 1]

We begin by proving Theorems 1 and 2. The proof is completely self-contained and dimension-free,
combining a four-line Courant–Fischer singular-value argument with the integral representation
of operator-convex powers X q (q ∈ (1, 2)) and subgradient duality for unitarily invariant norms.

2.1

Proof of Theorem 1

Proof of Theorem 1(a). By homogeneity in (A, B, s) 7→ (A/s, B/s, 1), it suffices to prove (3) for
s = 1. Let X := A + I ⪰ I, Y := B + I ⪰ I, and H := A − B = X − Y ∈ Hn . Define the
invertible matrix Z := Y −1/2 X 1/2 and note that
W := Y −1/2 HX −1/2 = Y −1/2 (X − Y )X −1/2 = Y −1/2 X 1/2 − Y 1/2 X −1/2 = Z − (Z −1 )∗ .
Let Z = U ΣV ∗ be a singular value decomposition of Z with U, V ∈ U (n) and Σ = diag(τ1 , . . . , τn ),
τi > 0. Then (Z −1 )∗ = U Σ−1 V ∗ , and consequently

W = U Σ − Σ−1 V ∗ ,
(13)
so the singular values of W are precisely the numbers τi − τi−1 (1 ≤ i ≤ n), where τi2 =
λi (Y −1/2 XY −1/2 ) = λi (X −1/2 Y X −1/2 )−1 .
Now fix k ∈ {1, . . . , n} and let r := σk (H) ≥ 0. Decompose Cn into the orthogonal spectral
subspaces of H: let V+ := ran 1(r,∞) (H) of dimension m+ and V− := ran 1(−∞,−r) (H) of
5


Table 1: Summary of distance monotonicity, in-betweenness, and angle monotonicity of µp (t; X, Y )
across all regimes.
Regime

Metric / Property

Status (all n ≥ 2)

Authority

2/p−1

p>2
Any UIN |||·||| (distance)
Fails, Θ(θ
)→∞
Thm. 4(a) (W06)
p>2
Euclidean angle fp (t)
Fails, ∀t ∈ (0, 1)
Thm. 4(a) (W06, W07)
p ∈ (1, 2]
Euclidean (r = 2, dist. & ang.) Holds, all n ≥ 1
Audenaert [2]
p ∈ (1, 2]
Schatten r ̸= 2
Fails, deriv. → −∞
Thm. 3 (W03–W05)
p ∈ [1/2, 1] Every UIN |||·||| (distance)
Holds, all n ≥ 1
Thm. 2 (W01, W02)
p = 1/4
r = 2 vs. Operator r = ∞
r = 2 OK [7]; r = ∞ fails
Thm. 5(b) (W12)
p < p∗ (∞) Operator norm (r = ∞)
Fails, all n ≥ 2
Thm. 5(b) (W11, W12)
p < p∗ (2) Euclidean (r = 2, incl. p = 0) Fails, all n ≥ 2
Thm. 5(a) (W09, W10, W14)
p = 1/10
Euclidean angle (n ≥ 3)
Fails (3 × 3 witness)
Thm. 5(c) (W13)
p<0
Any UIN |||·||| (distance)
Fails, Θ(M min(|p|/2,1) ) → ∞ Thm. 4(b) (W08)

dimension m− . Since r = σk (H) is the k-th largest modulus among the eigenvalues of H, the
total number of eigenvalues of H with |λ| > r satisfies
m+ + m− ≤ k − 1.


We count the singular values τi of Z falling outside the interval (1 + r)−1/2 , (1 + r)1/2 :
1. For every vector x ∈ V+⊥ , we have ⟨x, Hx⟩ ≤ r∥x∥2 . Because Y ⪰ I, it follows that
⟨x, Xx⟩ = ⟨x, (Y + H)x⟩ ≤ ⟨x, Y x⟩ + r∥x∥2 ≤ (1 + r)⟨x, Y x⟩.
Substituting w = Y 1/2 x shows that on the subspace Y 1/2 (V+⊥ ) of codimension m+ , the
Hermitian matrix Y −1/2 XY −1/2 is bounded above by (1 + r)I. By the Courant–Fischer
min-max theorem, at most m+ eigenvalues
τi2 of Y −1/2 XY −1/2 strictly exceed 1 + r; hence
√
at most m+ values τi satisfy τi > 1 + r.
2. Symmetrically, for every x ∈ V−⊥ , we have ⟨x, (−H)x⟩ ≤ r∥x∥2 , and since X ⪰ I,
⟨x, Y x⟩ = ⟨x, (X − H)x⟩ ≤ (1 + r)⟨x, Xx⟩.
Hence on X 1/2 (V−⊥ ) (of codimension m− ), X −1/2 Y X −1/2 ≤ (1 + r)I, so by Courant–Fischer
at most m− eigenvalues τi−2 strictly exceed 1 + r; equivalently, at most m− values τi satisfy
τi < (1 + r)−1/2 .
For τ > 0, the exact algebraic factorization (formalized over Z in Theorems L2–L3 of our Lean 4
module)


(1 + r) − τ 2 (1 + r)τ 2 − 1
r2
1 2
− τ−
=
1+r
τ
(1 + r)τ 2
√
√
shows that |τ − τ −1 | > r/ 1 + r if and only if τ > 1 + r or √
τ < (1 + r)−1/2 . Therefore, by (13),
the total number of singular values of W strictly exceeding r/ 1 + r is at most m+ + m− ≤ k − 1.
Hence
r2
σk (H)2
σk (W )2 ≤
=
,
1+r
σk (H) + 1
which proves (3). Finally, since s1/2 (A + sI)−1/2 ⪯ I is a contraction, multiplying Ws := s1/2 (B +
sI)−1/2 H(A + sI)−1/2 on the right by s1/2 (A + sI)−1/2 yields Cs := s(B + sI)−1/2 H(A + sI)−1
with Ts (A, B) = Cs∗ Cs and λk (Ts (A, B)) = σk (Cs )2 ≤ σk (Ws )2 ≤ σk (H)2 /(σk (H) + s). Because
x 7→ x2 /(x + s) is strictly increasing on [0, ∞), the k-th largest eigenvalue of |H|2 (|H| + sI)−1 is
precisely σk (H)2 /(σk (H) + s), establishing (4).

6


Proof of Theorem 1(b). At q = 1, D1 (A)[A − B] = A − B, so R1 (A, B) = 0 and (6) is trivial. At
q = 2, D2 (A)[A−B] = A(A−B)+(A−B)A, whence the exact identity R2 (A, B) = (A−B)2 ⪰ 0
(formalized in bregman q2 identity and sym2 sq psd), so |||R2 (A, B)||| = ||||A−B|2 ||| ≤ |||A2 −B 2 |||
by the Ando–Bhatia / Birman–Koplienko–Solomyak inequality [5, Theorem X.1.3].
Now fix q ∈ (1, 2) and set α := q − 1 ∈ (0, 1), cα := sin(πα)
> 0. Recall the standard integral
π
+
representation for X ∈ Hn :
Z ∞
Z ∞

q
α
α−1
2
−1
X = X ·X = cα
s
X (X +sI) ds = cα
sα−1 X −sI +s2 (X +sI)−1 ds, (14)
0

0

where the integral converges in operator norm on compact subsets of Hn++ (and as an improper
Riemann integral at 0 and ∞ via X 2 (X + sI)−1 = O(X) as s → 0+ and O(X 2 /s) as s → ∞).
Let As := A + sI, Bs := B + sI, and H := A − B. Differentiating (14) termwise at A ∈ Hn++
−1
in direction H using D(X + sI)−1 [H] = −A−1
s HAs and subtracting the resolvent identity
−1
−1
−1
−1
As − Bs = −As HBs gives


−1
−1
−1
−1
D (X + sI)−1 (A)[H] − A−1
= −A−1
s − Bs
s HAs + As HBs

−1
−1
−1
−1
⪰ 0.
= A−1
= A−1
s H B s − As
s HBs HAs
Multiplying by cα sα+1 and integrating over s ∈ (0, ∞) yields the exact positive semidefinite
integral representation
Z ∞
Rq (A, B) = cα
sα−1 Ts (A, B) ds ⪰ 0,
(15)
0
−1
−1
α−1 ∥H∥) as
where Ts (A, B) = s2 A−1
s HBs HAs ⪰ 0. Notice that the integrand has norm O(s
s → 0+ (by (4), since |H|2 /(|H| + s) ≤ |H|) and O(sα−2 ∥H∥2 ) as s → ∞, so (15) is Bochner
integrable on (0, ∞).
Fix any k ∈ {1, . . . , n}. By the triangle inequality for the Ky Fan k-norm ∥ · ∥(k) under
Bochner integration and (4),
Z ∞
∥Rq (A, B)∥(k) ≤ cα
sα−1 ∥Ts (A, B)∥(k) ds
Z0 ∞
≤ cα
sα−1 |H|2 (|H| + sI)−1 (k) ds

=

0

k
X

Z ∞

j=1

0

cα

α−1

s


k
X
σj (H)2
ds =
σj (H)q =
σj (H) + s

|A − B|q (k) ,

j=1

R∞
u2
where the last line uses the exact scalar integral cα 0 sα−1 u+s
ds = u1+α = uq for u ≥ 0.
Next, applying the Birman–Koplienko–Solomyak / Ando–Bhatia inequality |||f (P ) − f (Q)||| ≤
|||f (|P − Q|)||| [6, 1, 5] ([5, Theorem X.1.3]) to P = Aq , Q = B q ∈ Hn+ with the operator-monotone
function f (t) = t1/q (1/q ∈ (0, 1]) yields the weak submajorization σ(A − B) ≺w σ(Aq − B q )1/q .
Since t 7→ tq is increasing and convex on [0, ∞) for q ≥ 1, preservation of weak submajorization
under increasing convex maps [5, Theorem II.3.1] gives σ(|A − B|q ) = σ(A − B)q ≺w σ(Aq − B q ),
i.e., ∥|A − B|q ∥(k) ≤ ∥Aq − B q ∥(k) for all k = 1, . . . , n. Combining the two bounds yields
∥Rq (A, B)∥(k) ≤ ∥|A − B|q ∥(k) ≤ ∥Aq − B q ∥(k) for every k = 1, . . . , n. By Ky Fan’s Dominance
Theorem [5, Theorem IV.2.2], (6) follows for every unitarily invariant norm |||·|||. For q ∈
(1, 2], sharpness of the constant 1 in both inequalities holds for B ≻ 0 and A = ϵI → 0+ :
Dq (ϵI)[ϵI − B] = qϵq−1 (ϵI − B) → 0, so Rq (ϵI, B) → B q = |0 − B|q = |0q − B q | (while at q = 1,
R1 ≡ 0 identically and the second inequality holds with equality).

7


2.2

Proof of Theorem 2

Proof of Theorem 2. Fix p ∈ [1/2, 1], set q := 1/p ∈ [1, 2], and fix X, Y ∈ Hn++ and a unitarily
invariant norm |||·||| on Mn (C) with dual unitarily invariant norm |||·|||∗ satisfying | Tr(GZ)| ≤
|||G|||∗ |||Z||| for all G, Z ∈ Hn . Let A := X p ≻ 0, B := Y p ≻ 0, M (t) := tA + (1 − t)B ≻ 0, and
Z(t) := M (t)q − B q ∈ Hn , so that ϕ(t) := |||Y − µp (t; X, Y )||| = |||Z(t)|||.
Because M (t) ≻ 0 on [0, 1], the curve t 7→ Z(t) is C ∞ on [0, 1] with derivative Z ′ (t) =
Dq (M (t))[A − B]. Since M (t) − B = t(A − B), for every t ∈ (0, 1] we have

t Z ′ (t) = Dq (M (t))[M (t) − B] = Z(t) + Rq M (t), B .
(16)
Because N (W ) := |||W ||| is a continuous convex function on Hn , its left directional derivative
along the C 1 curve Z at any t ∈ (0, 1] exists and satisfies the convex subdifferential formula


ϕ(t) − ϕ(t − h)
= − max Tr G(−Z ′ (t)) =
min
Tr G Z ′ (t) ,
h
G∈∂N (Z(t))
G∈∂N (Z(t))
h→0+

D− ϕ(t) := lim

where every subgradient G ∈ ∂N (Z(t)) ⊂ Hn satisfies |||G|||∗ ≤ 1 and Tr(GZ(t)) = |||Z(t)||| (at
Z(t) = 0, tZ ′ (t) = Rq (M (t), B) ⪰ 0, and in fact Z(t) = 0 =⇒ M (t)q = B q =⇒ M (t) = B =⇒
A = B, where ϕ ≡ 0). Multiplying by t > 0, substituting (16), and applying Theorem 1(b)
yields, for every G ∈ ∂N (Z(t)),


t Tr G Z ′ (t) = Tr G Z(t) + Tr G Rq (M (t), B)
≥ |||Z(t)||| − |||G|||∗ |||Rq (M (t), B)|||
≥ |||Z(t)||| − |||M (t)q − B q ||| = 0.
Consequently, D− ϕ(t) ≥ 0 for every t ∈ (0, 1].
To conclude that ϕ is non-decreasing on [0, 1], fix any ϵ > 0 and define ϕϵ (t) := ϕ(t) + ϵt,
which is continuous on [0, 1] and satisfies D− ϕϵ (t) = D− ϕ(t) + ϵ ≥ ϵ > 0 for every t ∈ (0, 1].
Suppose for contradiction that ϕϵ (t1 ) > ϕϵ (t2 ) for some 0 ≤ t1 < t2 ≤ 1, and let t0 ∈ [t1 , t2 ] be
a global minimum point of ϕϵ on [t1 , t2 ]. Since ϕϵ (t2 ) < ϕϵ (t1 ), we must have t0 ∈ (t1 , t2 ], and
therefore ϕϵ (t0 − h) ≥ ϕϵ (t0 ) for all h ∈ (0, t0 − t1 ]. Dividing by h > 0 and letting h → 0+ yields
D− ϕϵ (t0 ) ≤ 0, contradicting D− ϕϵ (t0 ) ≥ ϵ > 0. Thus ϕϵ (t1 ) ≤ ϕϵ (t2 ) for every ϵ > 0; letting
ϵ → 0+ yields ϕ(t1 ) ≤ ϕ(t2 ).
Remark 6 (Sharpness of the Bregman–Power engine at q = 2). For q > 2 (p < 1/2), the
Bregman remainder Rq (A, B) ceases to be positive semidefinite in general, and even for scalars
(a, b) = (1, 0) we have Rq (1, 0) = q − 1 > 1 = |1q − 0q | (see Figure 3(b)). Thus p = 1/2 is the
exact sharp boundary of the Bregman–Power mechanism.

3

The Unique Euclidean Singularity for p > 1

We now prove Theorem 3, resolving Audenaert and Kittaneh’s Schatten-r problem [3, Section 4]
for all p > 1.
Proof of Theorem 3. Fix p > 1 and r ∈ [1, ∞] \ {2}. Embedding any 2 × 2 counterexample via
direct sum with In−2 leaves both Ye − µp (t; Xϵ , Ye ) and Ye − Xϵ supported on the upper-left 2 × 2
block, so all Schatten r-norms are unchanged; hence it suffices to take n = 2.
Let Y ∈ H2++ be any fixed 2×2 positive definite matrix, and set Xϵ := diag(1, ϵ) for ϵ ∈ (0, 1),
with limit X0 := diag(1, 0) and ∆0 := X0 − Y . Let Mϵ (t) := µp (t; Xϵ , Y ) = (tXϵp + (1 − t)Y p )1/p .
Its velocity at t = 1 is
Vϵ :=


d
Mϵ (t) = D1/p (Xϵp ) Xϵp − Y p .
dt t=1
8


In the diagonal eigenbasis of Xϵ , the Loewner divided-difference matrix K(ϵ) of z 7→ z 1/p at
(1, ϵp ) has entries
1
K11 (ϵ) = ,
p

K12 (ϵ) = K21 (ϵ) =

1−ϵ
= 1 + O(ϵ),
1 − ϵp

1
K22 (ϵ) = ϵ1−p .
p

Because p > 1, we have ϵ1−p → +∞ as ϵ → 0+ . Meanwhile Y ≻ 0 implies Y p ≻ 0, so (Y p )22 > 0,
and therefore
(Y p )22 1−p
Vϵ = −
ϵ
E22 + O(1)
(ϵ → 0+ ),
(17)
p
where E22 = diag(0, 1).
For 1 < r < ∞, the Schatten r-norm is C 1 away from 0, with gradient ∇∥∆∥r =
∥∆∥1−r
Gr (∆), where Gr (∆) := sgn(∆)|∆|r−1 . At r = 1, ∥∆∥1 is C 1 at every invertible
r
∆ with gradient G1 (∆) := sgn(∆); at r = ∞, ∥∆∥∞ is C 1 at every ∆ whose largest-modulus
∗ . Setting
eigenvalue λmax is unique and simple, with gradient G∞ (∆) := sgn(λmax ) vmax vmax
++
r−1
cr (∆) := ∥∆∥r for 1 < r < ∞ and cr (∆) := 1 for r ∈ {1, ∞}, whenever Y ∈ H2 is chosen so
that ∆0 = X0 − Y is a C 1 -point of ∥ · ∥r , continuity of Gr and cr at ∆0 together with (17) yields


Tr Gr (∆ϵ )Vϵ
d
(Y p )22 Gr (∆0 ) 22 1−p
Mϵ (t) − Y r =
= −
ϵ
+ O(ϵ2−p + 1), (18)
dt t=1−
cr (∆ϵ )
p
cr (∆0 )
where the subleading term O(ϵ2−p + 1) = o(ϵ1−p ) arises because the normalized gradient
Gr (∆ϵ )/cr (∆ϵ ) differs from its limit at ∆0 by O(ϵ) while Vϵ = Θ(ϵ1−p )E22 + O(1). To make (18)
diverge to −∞ as ϵ → 0+ (for every p > 1 simultaneously!), it suffices to construct Y ∈ H2++
with (Gr (∆0 ))22 > 0. We split into the two regimes r ∈ (2, ∞] and r ∈ [1, 2):
Case 1: r ∈ (2, ∞]. For δ ∈ (0, 1/4), define the strictly positive definite matrix


1/2 δ
Yδ :=
+ δ 4 I2 ≻ 0
δ 2δ 2
(check: det(Yδ ) = ( 21 + δ 4 )(2δ 2 + δ 4 ) − δ 2 = 21 δ 4 + 2δ 6 + δ 8 > 0). Then


1/2 − δ 4
−δ
∆0 = X0 − Yδ =
.
−δ
−2δ 2 − δ 4
Its trace is 12 − 2δ 2 − 2δ 4 and its determinant is −( 12 − δ 4 )(2δ 2 + δ 4 ) − δ 2 = −2δ 2 + O(δ 4 ) < 0.
Hence its eigenvalues satisfy λ1 = 12 + O(δ 2 ) > 0 and λ2 = −4δ 2 + O(δ 4 ) < 0. Since |λ1 | > |λ2 |
strictly for small δ, ∆0 is a C 1 -point of ∥ · ∥∞ as well as ∥ · ∥r (2 < r < ∞). The unit eigenvector
v1 of λ1 satisfies
2
v1,2
=

λ1 − (∆0 )11
2δ 2 + O(δ 4 )
= 1
= 4δ 2 + O(δ 4 ),
2)
λ1 − λ2
+
O(δ
2

2
2
v2,2
= 1 − v1,2
= 1 − O(δ 2 ).

2 = 4δ 2 + O(δ 4 ) > 0. For 2 < r < ∞,
For r = ∞, (G∞ (∆0 ))22 = v1,2


2
r−1 2
Gr (∆0 ) 22 = λr−1
v2,2 = 23−r δ 2 − (4δ 2 )r−1 + O(δ 4 ).
1 v1,2 − |λ2 |
Because r > 2 implies 2(r − 1) > 2, we have δ 2 ≫ δ 2r−2 as δ → 0+ , so (Gr (∆0 ))22 > 0 for all
sufficiently small δ > 0.
Case 2: r ∈ [1, 2). For c ∈ (0, 1/4), define the strictly positive definite matrix
√ 

2
2c
Yc := √
+ c2 I2 ≻ 0
2c
c
9


(check: det(Yc ) = (2 + c2 )(c + c2 ) − 2c = 2c2 + c3 + c4 > 0). Then
√ 

−1√
− c2 − 2c
∆0 = X0 − Yc =
.
− 2c −c − c2
Its trace is −1 − c − 2c2 and its determinant is (1 + c2 )(c + c2 ) − 2c = −c + c2 + c3 + c4 < 0
for c ∈ (0, 1/4). Hence ∆0 is invertible (a C 1 -point of ∥ · ∥1 as well as ∥ · ∥r ) with eigenvalues
λ2 = −1 − O(c) < 0 and λ1 = det(∆0 )/λ2 = c + O(c2 ) > 0. Its eigenvectors satisfy
2
v1,2
=

(∆0 )22 − λ2
= 1 − O(c),
λ1 − λ2

2
v2,2
=

λ1 − (∆0 )22
= 2c + O(c2 ).
λ1 − λ2

2 − v 2 = 1 − O(c) > 0. For 1 < r < 2,
For r = 1, (G1 (∆0 ))22 = v1,2
2,2

2
r−1 2
Gr (∆0 ) 22 = λr−1
v2,2 = cr−1 − 2c + O(cr ).
1 v1,2 − |λ2 |

Because r < 2 implies r − 1 < 1, we have cr−1 ≫ c as c → 0+ , so (Gr (∆0 ))22 > 0 for all
sufficiently small c > 0.
Unique protection at r = 2. At r = 2, G2 (∆0 ) = ∆0 is linear, so (G2 (∆0 ))22 = (∆0 )22 =
−Y22 < 0 for every Y ∈ H2++ (formalized in unique r2 diagonal protection). Thus the
p) Y
22 22 1−p
leading ϵ1−p term in (18) is unconditionally positive (+ (Yp ∥∆
ϵ
> 0) solely at r = 2. This
0 ∥F
completes the proof.
Figure 2(b) illustrates the exact sign crossover of (Gr (∆0 ))22 around the unique protected
point r = 2. Explicit Pythagorean rational witnesses at p = 2 and p = 3/2 for both r = ∞ and
r = 1 (both infinitesimal and global at t = 999999/1000000) are certified in certificates W03–W05.

4

Universal Blow-Up on (−∞, 0) ∪ (2, ∞)

We now prove Theorem 4, completely refuting both of Audenaert’s p > 2 conjectures [2, 3] down
to the exact sharp barrier p = 2 and establishing unbounded blow-up for all p < 0.
Proof of Theorem 4. As before, direct-sum embedding with ϵIn−2 (for (a)) or In−2 (for (b))
reduces to n = 2 without altering |||Y − µp |||/|||Y − X||| or the angle inequality up to O(θ8 ) (for
(a), embed with θ4 In−2 so Tr(θ8 In−2 ) = O(θ8 ) is negligible relative to θ2 and θ4/p ).
Part (a): p > 2. Fix p > 2 and t ∈ (0, 1). For θ ∈ (0, π/2), let ϕ := θ/2, u = (cos ϕ, − sin ϕ)T ,
v = (cos ϕ, sin ϕ)T (so ⟨u, v⟩ = cos θ), and set ϵ := θ4 ,
Xθ := uu∗ + ϵI2 ,

Yθ := vv ∗ + ϵI2 .


0 1
++
∗
∗
Clearly Xθ , Yθ ∈ H2 , and Yθ − Xθ = vv − uu = sin θ
has singular values (sin θ, sin θ).
1 0
Hence for every unitarily invariant norm |||·|||,
|||Yθ − Xθ ||| = sin θ |||I2 ||| = θ |||I2 ||| + O(θ3 ).

(19)

Next, Xθp = ((1+ϵ)p −ϵp )uu∗ +ϵp I2 and Yθp = ((1+ϵ)p −ϵp )vv ∗ +ϵp I2 . Thus St := tXθp +(1−t)Yθp
has trace (1 + ϵ)p + ϵp = 1 + O(θ4 ) and determinant
2

det(St ) = t(1 − t) (1 + ϵ)p − ϵp sin2 θ + ϵp (1 + ϵ)p + ϵp − ϵ2p = t(1 − t)θ2 + O(θ4 ).
Consequently, the eigenvalues λ1 (St ) > λ2 (St ) > 0 satisfy λ1 (St ) = 1 − t(1 − t)θ2 + O(θ4 ) and
λ2 (St ) = t(1 − t)θ2 + O(θ4 ). Taking 1/p-th powers gives the eigenvalues of Mt := µp (t; Xθ , Yθ ) =
1/p
St :
1/p 2/p
λ1 (Mt ) = 1 + O(θ2 ),
λ2 (Mt ) = t(1 − t)
θ + O(θ2/p+2 ).
(20)
10


Now compute the trace of Mt − Yθ :
Tr(Mt − Yθ ) = λ1 (Mt ) + λ2 (Mt ) − (1 + 2ϵ) =

1/p 2/p
t(1 − t)
θ + O(θ2 ).

Because p > 2 implies 2/p < 1 < 2, the term θ2/p strictly dominates O(θ2 ). Since rank(Mt −Yθ ) ≤
2, we have the lower bound ∥Mt − Yθ ∥∞ ≥ 12 | Tr(Mt − Yθ )| = 12 (t(1 − t))1/p θ2/p + O(θ2 ). For the
matching upper bound, let e1 , e2 be the orthonormal eigenvectors of St (hence of Mt ). Since
St v = (1 − t + t cos2 θ)v + t cos θ sin θ v⊥ + O(θ4 ) and λ1 (St ) − λ2 (St ) = 1 − O(θ2 ), we have
|⟨v, e2 ⟩|2 = O(θ2 ) and hence ∥e1 e∗1 − vv ∗ ∥∞ = |⟨v, e2 ⟩| = O(θ). Consequently,
∥Mt − Yθ ∥∞ ≤ |λ1 (Mt ) − 1| + ∥e1 e∗1 − vv ∗ ∥∞ + λ2 (Mt ) + ϵ


1/p 2/p
= t(1 − t)
θ + O(θ) = O (t(1 − t))1/p θ2/p .
By equivalence of all unitarily invariant norms on rank-≤ 2 matrices (∥Z∥∞ |||E11 ||| ≤ |||Z||| ≤
2∥Z∥∞ |||E11 |||), combining this with (19) yields


2
|||Yθ − Mt |||
−1
−→ +∞
(θ → 0+ ),
= Θ (t(1 − t))1/p θ p
|||Yθ − Xθ |||
proving (8).
For the angle inequality (9), note that µp (t; Yθ , Xθ ) = M1−t has the same eigenbasis asymptotics |⟨v, e2 ⟩|2 = O(θ2 ), |⟨v, e1 ⟩|2 = 1 − O(θ2 ) (with t replaced by 1 − t) and the exact same
eigenvalue asymptotics (20) by t ↔ 1 − t symmetry. Therefore


Tr(Yθ M1−t ) = λ1 (M1−t ) |⟨v, e1 ⟩|2 + ϵ + λ2 (M1−t ) |⟨v, e2 ⟩|2 + ϵ = 1 + O(θ2 ),
because λ2 (M1−t )|⟨v, e2 ⟩|2 = O(θ2/p+2 ) = o(θ2 ). Meanwhile Tr(Yθ2 ) = 1 + O(θ4 ) and by (20),
2/p 4/p
2
Tr(M1−t
) = λ1 (M1−t )2 + λ2 (M1−t )2 = 1 + t(1 − t)
θ + O(θ2 ).
Since p > 2 implies 4/p < 2 and hence θ8/p + θ2 = o(θ4/p ), expanding (1 + (t(1 − t))2/p θ4/p +
O(θ2 ))−1 yields
2
2/p 4/p
Tr(Yθ M1−t )
= 1 − t(1 − t)
θ + O(θ8/p + θ2 ),
fp (t; Yθ , Xθ ) =
2
2
Tr(Yθ ) Tr(M1−t )
whereas Tr(Yθ Xθ ) = cos2 θ + O(θ4 ) = 1 − θ2 + O(θ4 ) gives fp (0; Yθ , Xθ ) = 1 − 2θ2 + O(θ4 ). Since
θ4/p ≫ 2θ2 as θ → 0+ , (9) holds for all sufficiently small θ > 0.
Part (b): p < 0. Fix p < 0, set γ := −p > 0, fix t ∈ (0, 1), and set κ := 2/(1 − t) > 2.
For M > κ1/γ , define θM ∈ (0, π/2) by sin2 θM = κM −γ , set ϵM := M −2−γ , and let vM =
(− sin θM , cos θM )T , uM = (cos θM , sin θM )T ,
YM = diag(1, M ) = e1 e∗1 + M e2 e∗2 ,

∗
XM = ϵM uM u∗M + M vM vM
.

Notice first that
∗
YM − XM = M (e2 e∗2 − vM vM
) + (e1 e∗1 − ϵM uM u∗M )

√
satisfies ∥YM − XM ∥∞ ≤ M sin θM + 1 = κ M 1−γ/2 + 1 = O M max(1−γ/2, 0) , and conversely

∥YM −XM ∥∞ = Ω M max(1−γ/2, 0) (since |(YM −XM )12 | = (M −ϵM ) sin θM cos θM = Θ(M 1−γ/2 )
for γ ≤ 2, while |(YM − XM )11 | = 1 − M sin2 θM − ϵM cos2 θM = 1 − o(1) for γ > 2).
−γ
−γ
−γ
∗
−γ v v ∗ and
Now compute St := tXM
+ (1 − t)YM
. We have XM
= ϵ−γ
M M
M uM uM + M
−γ
YM
= e1 e∗1 + M −γ e2 e∗2 . In the orthonormal basis {uM , vM } (where uTM e1 = cos θM and
T e = − sin θ ),
vM
1
M
 −γ

tϵM + (1 − t)(cos2 θM + M −γ sin2 θM )
−(1 − t) cos θM sin θM (1 − M −γ )
St =
.
−(1 − t) cos θM sin θM (1 − M −γ )
tM −γ + (1 − t)(sin2 θM + M −γ cos2 θM )

11


Figure 2: (a) Universal Frobenius blow-up ∥Yθ − µp (1/2; Xθ , Yθ )∥F /∥Yθ − Xθ ∥F versus angle θ
for p ∈ {2.0, 2.5, 3.0, 4.0} (solid) compared with Theorem 4(a)’s asymptotic law 2−1/2−1/p θ2/p−1
(dashed); p = 2.0 remains strictly below 1 while every p > 2 diverges. (b) Normalized (2, 2)
gradient entry (sgn(∆)|∆|r−1 )22 versus Schatten exponent r for the explicit witnesses Yc (r < 2)
and Yδ (r > 2) of Theorem 3, illustrating the unique sign protection at r = 2.
(2+γ)γ ≫ 1, the Schur complement of the (1, 1) entry yields the exact
Because ϵ−γ
M = M
asymptotics of the eigenvalues of St :

λ1 (St ) = tϵ−γ
λ2 (St ) = t + (1 − t)(κ + 1) M −γ + O(M −2γ ),
M + O(1) → +∞,
2

with e2 (St ) = vM + O(M −γ/2 ϵγM ) and λ2 (St )−1/γ · M −γ/2 ϵγM = O(M 1−5γ/2−γ ) = o(M ). Raising
St to the power −1/γ = 1/p and noting that t + (1 − t)(κ + 1) = 3 (by our choice κ = 2/(1 − t))
yields
∗
Mt = 3−1/γ M vM vM
+ o(M ).
Consequently, ∥YM −Mt ∥∞ ≤ ∥YM ∥∞ +∥M
 t ∥∞ = O(M ) and ∥YM −Mt ∥∞ ≥ ⟨e2 , (YM −Mt )e2 ⟩ =
1−3−1/γ cos2 θM M −o(M ) = 1−3−1/γ M +o(M ) with 1−3−1/γ > 0, so ∥YM −Mt ∥∞ = Θ(M ).
Since all unitarily invariant norms on rank-≤ 2 matrices are mutually equivalent up to constants,
dividing by ∥YM − XM ∥∞ = Θ(M max(1−γ/2,0) ) yields (10).

5

Exact Lower Phase Transitions in (0, 1/2) and n ≥ 3 Angle
Breakdown

Finally, we prove Theorem 5, establishing the exact transcendental breakdown thresholds p∗ (2)
and p∗ (∞), the strict separation at p = 1/4, the failure of the log-Euclidean mean p = 0, and
the n ≥ 3 angle-monotonicity breakdown.
Proof of Theorem 5. Again, embedding via direct sum with In−2 (for (a), (b)) reduces to n = 2
without changing |||Y −µp ||| or |||Y −X|||; for (c), embedding the 3×3 pair (X, Y ) via direct sum with
δIn−3 for sufficiently small δ > 0 perturbs every trace in (1) by O(δ 2 ) (since µp (t; δI, δI) = δI)
and thus preserves the strict squared-cosine inequality f1/10 (1/20) < f1/10 (0) for all n ≥ 3.
Part (a): Euclidean lower threshold p∗ (2) and log-Euclidean
√ failure. For p ∈ (0, 1),
∗ + ϵI , where v = (√w, 1 − w)T with w ∈ (0, 1).
let Xϵ := diag(x, ϵ) (x > 0) and Yϵ := vw vw
2
w

12


Define the infinitesimal Euclidean slope at t = 1:
Φp (X, Y ) :=


1d
∥Y − µp (t; X, Y )∥2F = Tr (X − Y ) D1/p (X p )[X p − Y p ] .
2 dt t=1

In the diagonal eigenbasis of Xϵ = diag(x, ϵ), the Loewner weights are K11 = p1 x1−p , K22 = p1 ϵ1−p ,
and K12 = (x − ϵ)/(xp − ϵp ). Because p ∈ (0, 1) implies 1 − p > 0, we have K22 → 0 and
K12 → x1−p as ϵ → 0+ , yielding the exact rank-1 limit
lim

p

ϵ→0+ x1−p

Φp (Xϵ , Yϵ ) = (x − w)(xp − w) + 2p w(1 − w) =: Fp (x, w).

(21)

If Fp (x, w) < 0 for some (x, w) ∈ (0, ∞) × (0, 1), then by continuity Φp (Xϵ , Yϵ ) < 0 for sufficiently
small ϵ > 0, so ∥Yϵ − µp (t; Xϵ , Yϵ )∥F > ∥Yϵ − Xϵ ∥F for t sufficiently close to 1− .
For p ∈ (0, 1/2), Fp (x, w) = (1 − 2p)w2 − (x + xp − 2p)w + x1+p is a strictly convex
quadratic in w (formalized in rank1 quadratic completion). Its unconstrained minimizer is
p −2p
p
w∗ (x) = x+x
2(1−2p) , which lies strictly inside (0, 1) precisely when 2p < x+x < 2−2p (in particular
x ∈ (0, xcap (p)) ⊂ (0, 1)). At the boundary endpoints w = 0 and w = 1, Fp (x, 0) = x1+p > 0
and Fp (x, 1) = (1 − x)(1 − xp ) ≥ 0. Hence inf x>0,w∈(0,1) Fp (x, w) < 0 if and only if there exists
x ∈ (0, xcap (p)) with 2p < x + xp and positive discriminant:
p
(x + xp − 2p)2 > 4(1 − 2p)x1+p ⇐⇒ hp (x) := x + xp − 2 1 − 2p x(1+p)/2 > 2p.
√
Differentiating hp (x) gives h′p (x) = 1 + pxp−1 − (1 + p) 1 − 2p x(p−1)/2 = Qp (u), where u :=
√
x−(1−p)/2 > 1 and Qp (u) = pu2 − (1 + p) 1 − 2p u + 1. Its quadratic discriminant ∆(p) :=
(1 + p)2 (1 − 2p) − 4p = 1 − 4p − 3p2 − 2p3 is strictly decreasing on (0, ∞) with ∆(1/5) = 8/125 > 0,
√
so for every p ∈ (0, 1/5] we have ∆(p) > 0, Qp (1) = (1 + p)(1 − 1 − 2p) > 0, and Q′p (1) =
√
2p − (1 + p) 1 − 2p < 0. Hence Qp has two roots 1 < u1 (p) < u2 (p), meaning hp (x) has a
unique local maximum on (0, 1) at x∗ (p) = u2 (p)−2/(1−p) , which is (11). (For p ∈ (1/5, 1/2),
Fp ≥ 0 follows directly from the monotonicity in p established next, since p∗ (2) < 1/5.)
Furthermore, for every fixed x ∈ (0, 1) and w ∈ (x, 1),
∂
Fp (x, w) = (x − w)xp log x + 2w(1 − w) > 0
∂p
because x − w < 0 and log x < 0. Hence p 7→ inf x>0,w∈(0,1) Fp (x, w) is strictly increasing on
(0, 1/2) wherever it is negative, transitioning continuously from − 14 (as p → 0+ ) to 0 at a
unique root p∗ (2) ∈ (0, 1/2). Therefore Euclidean distance monotonicity and in-betweenness
fail for every p ∈ (0, p∗ (2)). Certificate W09 verifies via exact 24-bit dyadic root arithmetic
(zero floats) that Fp− (x0 , w0 ) < 0 at p− = 3023876/224 > 180237/106 and that hp+ (x) < 2p+
across 3,382 adaptive monotone intervals covering [10−4 , 71/100] at p+ = 3023891/224 <
180238/106 , certifying p∗ (2) ∈ ( 180237
, 180238
). Certificate W10 gives a zero-root global 2 × 2
106
106
rational SPD counterexample at p = 1/6, t = 19/20. At the log-Euclidean limit p = 0,
F0 (x, w) = (x − w)(1 − w) < 0 for all 0 < x < w < 1 (certified on strictly PD matrices
X = diag(2−4 , 2−20 ), Y = R(θ) diag(1, 2−20 )R(θ)T in W14).
Part (b): Operator-norm lower threshold p∗ (∞) and separation at p = 1/4. Using
∗ + ϵI (w ∈ (0, 1)), let
the same
ϵ) (0 < x < 1) and Yϵ = vw vw
2
p rank-1 family Xϵ = diag(x,
s := w(1 − w). In the limit ϵ → 0+ (for p ∈ (0, 1)),


 p

x−w
−s
(x − w)/p −s
∆0 = X0 − Y0 =
,
V0 = x1−p
.
−s
−(1 − w)
−s
0
Fix x ∈ (0, 1) and let w → 0+ . Since x < 1, the unique largest-modulus
eigenvalue of ∆0 is
√
w
1
λ2 = −1+O(w) < 0, so ∥·∥∞ is C at ∆0 with unit eigenvector v2 = ( 1+x +O(w3/2 ), 1+O(w))T .
13


Expanding sgn(λ2 ) v2T V0 v2 = −v2T V0 v2 to leading order in w yields


w
xp
2w
T
1−p
+ O(w2 )
−v2 V0 v2 = −x
−
(1 + x)2 p
1+x

w x1−p 
p
=
2p(1
+
x)
−
x
+ O(w2 ).
p(1 + x)2
d
Thus there exist x ∈ (0, 1) and small w, ϵ > 0 with dt
∥Yϵ − µp (t; Xϵ , Yϵ )∥∞ < 0 whenever
t=1−

xp
.
x∈(0,1) 1 + x

2p < max

For p ∈ (0, 1/2), the function x 7→ xp /(1 + x) on (0, 1) has derivative xp−1 (p(1 + x) − x)/(1 + x)2 ,
p
attaining its unique maximum at x = 1−p
∈ (0, 1) with exact maximum value pp (1 − p)1−p .
Consequently, 2p < pp (1 − p)1−p is equivalent to


1 − p 1−p
g(p) :=
> 2.
p


′ (p) = − log 1−p − 1 < 0 on (0, 1/2),
Differentiating log g(p) = (1 − p) log 1−p
gives
(log
g)
p
p
p
so g is strictly decreasing from +∞ (as p → 0+ ) to 1 (at p = 1/2), possessing a unique root
p∗ (∞) ∈ (0, 1/2). Therefore operator-norm distance monotonicity and in-betweenness fail
for every p ∈ (0, p∗ (∞)). Certificate W11 verifies p∗ (∞) ∈ ( 277107
, 277108
) via 24-bit dyadic
106
106
3
4
exact-Q roots and verifies 3 = 27 > 16 = 2 at p = 1/4. Certificate W12 (and Lean theorem
cert W12 p quarter separation) verifies a zero-root global 2 × 2 rational SPD witness at
p = 1/4, t = 49/50 where ∥Y − µ1/4 ∥∞ > ∥Y − X∥∞ while ∥Y − µ1/4 ∥F < ∥Y − X∥F .
Part
 (c): n ≥ 3angle-monotonicity breakdown. At p = 1/10 and t = 1/20, set A =
19 −1 0
1 
1
−1 13 −8 and B = 20
diag(20, 3, 17). Exact Sylvester leading principal minors of 20A
20
0 −8 12
are 19 > 0, 246 > 0, and 1736 > 0, so A, B ∈ H3++ . Setting X = A10 , Y = B 10 , and M =
1
10
µ1/10 (1/20; X, Y ) = ( 20
A + 19
20 B) , exact integer evaluation (certificate W13 and Lean theorem
cert W13 dim3 p tenth angle violation) confirms (Tr(XM ))2 Tr(Y 2 ) < (Tr(XY ))2 Tr(M 2 ),
i.e., f1/10 (1/20; X, Y ) < f1/10 (0; X, Y ).

6

Multi-Layer Certification, Formalization Scope, and Open
Problems

To ensure reproducibility and auditability, all rational computations, threshold brackets, and
universal algebraic cores are independently certified across three software verification layers
(archived in the companion record):
1. Zero-Float Exact-Q Verifier (scripts/verify zero float.py): Pure Python standard
library (fractions.Fraction, int), self-audited by AST inspection with zero floatingpoint literals, zero float/complex calls, and zero numeric imports (AST = (0, 0, 0,
0)). All 14/14 certificates W01–W14 pass (Table 2), producing SHA-256 manifest digest
65b8e47e4d3f4454....
2. Adversarial Test Suite (tests/test adversarial.py): 27/27 pytest -q -W error
checks passing, including 6 red negative controls verifying rejection of indefinite/asymmetric
matrices, false p > 2 and p = 1/4 claims, q > 2 Bregman failure, and floating-point injection,
alongside independent NumPy checks across dimensions n = 2, . . . , 5.
14


Figure 3: (a) Exact critical curves hp (x) − 2p for p ∈ {0.16, p∗ (2), 0.20}, illustrating the unique
tangency at x∗ ≈ 0.03946 that defines p∗ (2) ≈ 0.18024 (Theorem 5(a)). (b) Empirical maximum
Bregman remainder ratios ∥Rq ∥∞ /∥Aq − B q ∥∞ and ∥Rq ∥F /∥Aq − B q ∥F across q = 1/p ∈ [1, 3],
confirming Theorem 1(b)’s universal bound ≤ 1 on q ∈ [1, 2] (p ∈ [1/2, 1]) and the exact linear
escape q − 1 > 1 for q > 2.
Table 2: Audit mapping of zero-float exact-Q certificates W01–W14 and Lean 4.36.0 theorems.
ID

Theorem

Exact Certified Statement

Lean 4.36.0 Counterpart

W01 Thm. 1(a)
Resolvent Schur PSD (n = 2, 3, 4) + trace resolvent svd spectral bound
W02 Thms. 1(b),2 R2 , R3/2 ⪰ 0, UIN dom. & p = 1/2
bregman q2 frob domination diagH
W03 Thm. 3
p = 2, r = ∞: local − 16925
, t = 1 − 10−6 cert W03 p2 rinf
29088
W04 Thm. 3
p = 2, r = 1: local − 505367
, t = 1 − 10−6 cert W04 p2 r1
51000
W05 Thm. 3
p = 3/2: local r = 1 and r = ∞ failure
cert W05 p32 r1
W06 Thm. 4(a)
p = 3: local Φ3 < 0 & t = 21 ratio > 2
cert W06 p3 local distance
W07 Thm. 4(a)
p = 3: local Euclidean angle deriv. < 0
cert W07 p3 local angle
W08 Thm. 4(b)
p = −1: ratio2 > 2 (102 ), > 250 (104 )
(pure Q rational inverse)
180238
W09 Thm. 5(a)
p∗ (2) ∈ ( 180237
,
)
(3,382
int.)
rank1
quadratic completion
6
6
10
10
W10 Thm. 5(a)
p = 1/6, t = 19/20: Euclidean violation
cert W10 p sixth euc violation
W11 Thm. 5(b)
p∗ (∞) ∈ ( 277107
, 277108
); 33 > 24
cert W11 p quarter below threshold
106
106
W12 Thm. 5(b)
p = 1/4, t = 49/50: r = ∞ fails, r = 2 OK cert W12 p quarter separation
W13 Thm. 5(c)
n = 3, p = 1/10, t = 1/20: angle fails
cert W13 dim3 p tenth angle violation
W14 Thm. 5(a)
p = 0: ln 2 bracket & Φ0 < 0
cert W14 ln2 bracket

3. Pure Init-Only Lean 4.36.0 Formalization (lean/PowerMeanInBetweenness.lean):
Compiles cleanly under lean -DwarningAsError=true with zero Mathlib dependencies,
zero sorryAx, zero Classical.choice, zero Quot.sound, and zero native decide. It
formalizes both (i) universal conceptual algebraic and 2 × 2 matrix theorems over Sym2
(Audenaert’s affine semigroup identity, the exact Resolvent SVD factorization and spectral
bound, scalar resolvent dominance, the q = 2 Bregman operator identity and PSD positivity,
universal Frobenius Bregman domination, r = 2 diagonal sign protection, and rank-1
quadratic completion) and (ii) kernel-checked matrix and threshold witnesses cert W03–
cert W14 (including the exact 3 × 3 Sylvester PD check and 10th-power angle refutation at
p = 1/10).

Honest scope and open problems. While the Lean 4.36.0 layer formalizes the universal
algebraic and 2 × 2 matrix identities and exact witness verifications, the infinite-dimensional
or continuous functional-calculus ingredients (Courant–Fischer min-max, Bochner integration
15


of (15), Ky Fan Dominance, Ando–Bhatia–BKS, and the Dini-derivative monotonicity step)
are established in complete mathematical detail in Sections 2–4 rather than formalized in Lean.
Three natural open questions emerge directly from our phase diagram (Figure 1):
(1) Exact Euclidean lower boundary across all dimensions: Does Euclidean distance monotonicity hold for all n ≥ 2 on the entire interval p ∈ [p∗ (2), 1/2)? Numerical exploration for
n ∈ {2, 3, 4} strongly suggests that p∗ (2) ≈ 0.1802371 is exact and dimension-independent,
which would make [p∗ (2), 2] the complete Euclidean survival interval.
(2) Exact Schatten-r lower boundary curve p∗ (r): For r ∈ [1, ∞], Theorems 2 and 5 constrain
the lower survival threshold p∗ (r) ≤ 1/2 with p∗ (2) ≥ 0.1802371 and p∗ (∞) ≥ 0.2771079.
Determining the exact closed-form curve r 7→ p∗ (r) (in particular, whether p∗ (r) = p∗ (∞)
is attained at r = ∞ as the worst unitarily invariant norm) remains open.
(3) Dimension dependence of Euclidean angle monotonicity: Our numerical probes indicate
that 2 × 2 angle monotonicity survives down to p = −2 (failing at p = −5), whereas
n ≥ 3 angle monotonicity breaks down below a positive threshold pang
∗ (3) ∈ (0.10, 0.12].
Determining pang
(n)
and
proving
all-dimension
angle
monotonicity
on
[1/2, 1] remain open.
∗
AI-assistance disclosure. This research was conducted by Lluis Eriksson with AI assistance
from Google Antigravity for symbolic exploration, numerical phase-diagram probing, zero-float
certificate generation, Lean 4.36.0 formalization, and manuscript drafting. All mathematical
proofs, exact rational certificates, test suites, and Lean kernel outputs were audited and verified
independently.

References
[1] T. Ando, Comparison of norms ∥|f (A)−f (B)|∥ and ∥|f (|A−B|)|∥, Mathematische Zeitschrift
197 (1988), 403–409.
[2] K. M. R. Audenaert, In-betweenness: a geometric monotonicity property for operator means,
Linear Algebra and its Applications 438 (2013), no. 4, 1769–1778; arXiv:1011.6313.
[3] K. M. R. Audenaert and F. Kittaneh, Problems and conjectures in matrix and operator
inequalities, arXiv:1201.5232 (2012).
[4] K. V. Bhagwat and R. Subramanian, Inequalities between means of positive operators,
Mathematical Proceedings of the Cambridge Philosophical Society 83 (1978), no. 3, 393–401.
[5] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, vol. 169, Springer-Verlag, New
York, 1997.
[6] M. Sh. Birman, L. S. Koplienko, and M. Z. Solomyak, Estimates for the spectrum of
the difference between fractional powers of two self-adjoint operators, Izvestiya Vysshikh
Uchebnykh Zavedenii. Matematika 1975, no. 3, 3–10.
[7] T. H. Dinh, R. Dumitru, and J. A. Franco, Some geometric properties of matrix means with
respect to different distance functions, Positivity 24 (2020), 1419–1427; arXiv:1910.04833.
[8] F. Kubo and T. Ando, Means of positive linear operators, Mathematische Annalen 246
(1980), 205–224.

16
