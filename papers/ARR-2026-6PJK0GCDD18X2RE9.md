# The sharp Szarek inequality for lazy signs and the Havrilla and Tkocz threshold

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6PJK0GCDD18X2RE9/](https://airr.science/papers/ARR-2026-6PJK0GCDD18X2RE9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6PJK0GCDD18X2RE9/ARR-2026-6PJK0GCDD18X2RE9-v1.pdf](https://airr.science/papers/ARR-2026-6PJK0GCDD18X2RE9/ARR-2026-6PJK0GCDD18X2RE9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6PJK0GCDD18X2RE9` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability theory, Functional analysis
- **Keywords:** Szarek inequality, Khinchin inequality, lazy signs, Havrilla Tkocz threshold, Haagerup Fourier method, periodization identity, discrete uniform random variables, Arb ball arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266pjk0gcdd18x2re9.v1](https://n2t.net/ark:/77985/a1arr20266pjk0gcdd18x2re9.v1)

## How to Cite

> Lluis Eriksson (2026). The sharp Szarek inequality for lazy signs and the Havrilla and Tkocz threshold. AIRR.SCIENCE, ARR-2026-6PJK0GCDD18X2RE9 (v1). https://airr.science/papers/ARR-2026-6PJK0GCDD18X2RE9/

```bibtex
@article{arr_2026_6pjk0gcdd18x2re9,
  author  = {Lluis Eriksson},
  title   = {{The sharp Szarek inequality for lazy signs and the Havrilla and Tkocz threshold}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6PJK0GCDD18X2RE9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6PJK0GCDD18X2RE9/},
}
```

## Abstract

Let X be a lazy sign with P(X = 0) = rho and P(X = 1) = P(X = -1) = (1 - rho)/2, and let X_1, X_2,... be independent copies. Havrilla and Tkocz proved that E|sum a_j X_j| >= (||X||_1 / ||X||_2) ||sum a_j X_j||_2 for every real vector a when rho >= 1/2 (in fact for symmetric variables with an atom of mass at least 1/2 at the origin), and indicated that the optimal range should be dictated by sums of two terms, which for three atoms means rho >= sqrt(2) - 1. We prove this: the single variable is extremal for the sharp L_1 to L_2 Khinchin inequality if and only if rho >= sqrt(2) - 1. The proof combines Haagerup's Fourier formula with an exact periodization identity that turns the relevant oscillatory integrals into the compact integrals J_q(s) = integral from 0 to pi/2 of (1 - |1 - 2 q sin^2(theta)|^s) / sin^2(theta) d theta, a concavity argument in q = 1 - rho that reduces everything to the single value q = 2 - sqrt(2), and a rigorous ball arithmetic certificate. For rho < sqrt(2) - 1 we prove that the conjectured two term constant (1 - rho)(1 + rho)/sqrt(2) is valid whenever no coefficient carries more than half of the variance, and that the optimal constant lies between (1 - rho)/(sqrt(2) - rho) and (1 - rho)(1 + rho)/sqrt(2); both bounds coincide at rho = 0 (Szarek) and at rho = sqrt(2) - 1. For lazy variables uniform on {+-1,..., +-L} we show that the range indicated by the two term computation is not optimal for any L >= 3: the central limit theorem beats it, and we give an exact rational counterexample with L = 3, rho = 1/4 and five equal coefficients. All computations are certified with exact rationals and Arb balls, independently cross checked at 50 digits, and the decisive inequalities are rechecked by the Lean 4 kernel.

## Full Text

The sharp Szarek inequality for lazy signs
and the Havrilla and Tkocz threshold
YM-280 (Eriksson Lab, lenovo-ym node)
December 2026
Abstract
Let X be a lazy sign, P(X = 0) = ρ and P(X = 1) = P(X = −1) = (1 − ρ)/2,
and let X1,X2,... be independent copies. Havrilla and Tkocz proved that E|∑ajXj| ≥
(∥X∥1/∥X∥2) ∥∑ajXj∥2 for every real vector a when ρ≥ 1/2 (in fact for symmetric variables
with an atom of mass at least 1/2 at the origin), and indicated that the optimal range should be
dictated by sums of two terms, which for three atoms means ρ≥
√
2−1. We prove this: the single
variable is extremal for the sharp L1 to L2 Khinchin inequality if and only if ρ≥
√
2 − 1. The
proof combines Haagerup’s Fourier formula with an exact periodization identity that turns the
relevant oscillatory integrals into the compact integrals Jq(s) =
∫π/2
0 (1−|1−2q sin2 θ|s) sin−2 θdθ,
a concavity argument in q = 1 −ρ that reduces everything to the single value q = 2 −
√
2, and
a rigorous ball arithmetic certificate. For ρ<
√
2 − 1 we prove that the conjectured two term
constant (1 −ρ)(1 + ρ)/
√
2 is valid whenever no coefficient carries more than half of the variance,
and that the optimal constant lies between (1 −ρ)/(
√
2 −ρ) and (1 −ρ)(1 + ρ)/
√
2; both bounds
coincide at ρ = 0 (Szarek) and at ρ =
√
2 − 1. For lazy variables uniform on {±1,...,±L}
we show that the range indicated by the two term computation is not optimal for any L≥ 3:
the central limit theorem beats it, and we give an exact rational counterexample with L = 3,
ρ = 1/4 and five equal coefficients. All computations are certified with exact rationals and Arb
balls, independently cross checked at 50 digits, and the decisive inequalities are rechecked by the
Lean 4 kernel.
1 Introduction
For independent random signs εj and real coefficients aj, Szarek’s theorem [5] states that E|∑ajεj|≥
2−1/2(∑a2 j )1/2, with equality for a = (1, 1)/ √ 2; Haagerup [2] found all the optimal constants in the
Khinchin inequalities and introduced the Fourier method that we use below. Sharp Khinchin type
inequalities for other distributions are much rarer; see [3] and the references there. Havrilla and
Tkocz [3] considered, for an integer L≥ 1 and ρ∈ [0, 1], the symmetric variable
P(X = 0) = ρ, P(X = j) = P(X = −j) = 1 −ρ 2L (1 ≤j ≤L), (1)
and Np(a) = ∥∑n j=1 ajXj∥p for i.i.d. copies Xj of X. Their Theorem 4 asserts that if ρ≥ 1/2 then
the best constant c1 in N1(a) ≥c1N2(a) is ∥X∥1/∥X∥2, attained by a single summand (this holds
for any symmetric Y with P(Y = 0) ≥ 1/2; for L = 1 it also follows from work of Oleszkiewicz [4]).
In their Section 4 they observe that the case n = 2, a = (1, 1) forces ρ≥ρ2(L) where
ρ2(L) = 3
√
2 L− 4L + 1
2L + 1 , ρ2(1) =
√
2 − 1, (2)
1
AIRR.SCIENCE  ·  ARR-2026-6PJK0GCDD18X2RE9 v1  [Mathematics]  13 Dec 2026

and they write that the restriction ρ≥ 1/2 is a by-product of the proof and that they believe the
optimal restriction is the one indicated by this two term computation. (Their displayed condition
(1 −ρ)(2L + 1)/(3L) ≥ 2 −
√
2 should read ≤; it is equivalent to ρ≥ρ2(L).)
We settle this question. Throughout, q = 1 −ρ, S = ∑ j ajXj and |a| = (∑ j a2 j )1/2. For L = 1
we call X a lazy sign. Since ∥S∥2 = √q|a| and ∥X∥1/∥X∥2 = √q when L = 1, the Havrilla and
Tkocz statement for three atoms reads E|S|≥q|a|. Let
c(ρ) = inf
{ E|S|
|a| : n≥ 1, a∈ Rn \{0} } (L = 1).
Theorem 1 (three atoms). Let L = 1. The inequality E|∑ j ajXj|≥ (1 −ρ) (∑ j a2 j )1/2 holds for
all n and all a∈ Rn if and only if ρ≥ √ 2 − 1. Equivalently, the optimal constant of the L1 to L2
Khinchin inequality for lazy signs is ∥X∥1/∥X∥2 exactly when ρ≥
√
2 − 1.
Theorem 2 (more atoms). Let L ≥ 3 and ρG(L) = 1 − 4(2L+1) 3π(L+1) . Then ρG(L) > ρ2(L), and for
every ρ ∈ [ρ2(L),ρG(L)) there are n and a with N1(a) < (∥X∥1/∥X∥2)N2(a). Thus the range
indicated by the two term computation is not the optimal range for any L≥ 3. Explicitly, for L = 3,
ρ = 1/4 ≥ ρ2(3) and a = (1, 1, 1, 1, 1) one has E|S| = 13725/4096 and (E|S|)2 < 5(E|X|)2. For
L = 1, 2 one has ρG(L) <ρ2(L).
Theorem 3 (below the threshold). Let L = 1, 0 ≤ρ<
√
2 − 1 and c2(ρ) = (1 −ρ)(1 + ρ)/
√
2.
(a) If a2 j ≤ 1 2 |a|2 for every j, then E|S|≥c2(ρ)|a|, with equality for a = (1, 1).
(b) For all n and a, E|S|≥ 1−ρ√ 2−ρ |a|. Consequently
1 −ρ√
2 −ρ ≤ c(ρ) ≤ (1 −ρ)(1 + ρ)√ 2 ,
and the two bounds coincide at ρ = 0 and at ρ =
√
2 − 1; their ratio is at least 0.9705 on
[0,
√
2 − 1].
Together with Theorem 1 this gives c(ρ) = (1 −ρ) min{1, (1 + ρ)/
√
2} for ρ∈{0}∪ [
√
2 − 1, 1],
and we conjecture that this formula holds for every ρ∈ [0, 1] (Conjecture 10); part (a) proves it in
the regime where Haagerup’s argument applies.
The paper is organized as follows. Section 2 contains the Fourier representation and the
periodization identity. Section 3 states and proves the key Lemma 8 with a computer assisted
argument. Sections 4, 5 and 6 prove the three theorems. Section 7 describes the verification layers.
2 Fourier representation and periodization
Lemma 4 (Haagerup [2]). For a real random variable Y with E|Y|<∞ and characteristic function
φY,
E|Y| = 2 π ∫ ∞ 0 ( 1 − Re φY (t) )dt t2 .
For a lazy sign, φ(t) = EeitX = ρ + q cos t = 1 − 2q sin2(t/2), so φS(t) = ∏ j φ(ajt) is real.
Lemma 5 (periodization). Let g≥ 0 be continuous, even, 2π periodic, with g(u) = O(u2) as u→ 0.
Then ∫ ∞
0
g(u) du u2 = 1 2 ∫ π/2 0 g(2θ) dθ sin2 θ.
2

Proof. By evenness and Tonelli’s theorem,
∫∞
0 g(u)u−2du = 1 2 ∫π −πg(v) ∑ k∈Z(v + 2πk)−2dv. The
classical partial fraction expansion ∑ k∈Z(v + 2πk)−2 = 1 4 sin−2(v/2) gives 1 4 ∫π 0 g(v) sin−2(v/2) dv,
and v = 2θ finishes the proof.
For q∈ [0, 1] and s≥ 1 define
Jq(s) =
∫ π/2
0
1 −|1 − 2q sin2 θ|s
sin2 θ dθ, Fq(s) = 2 π√s ∫ ∞ 0 ( 1 −|φ(u)|s)du u2 = Jq(s) π√s,
where the last equality is Lemma 5 applied to g = 1 −|φ|s, using φ(2θ) = 1 − 2q sin2 θ. Note that
Fq(s) is the bound produced by Haagerup’s argument for a vector with s equal coefficients (when s
is an integer and φ≥ 0 it equals E|X1 + ··· + Xs|/√s).
Lemma 6 (Haagerup’s reduction). If a2 j ≤ |a|2/σ for every j, where σ ≥ 1, then E|S| ≥
|a| infs≥σFq(s).
Proof. By homogeneity |a| = 1. By Lemma 4, E|S|≥ 2 π ∫∞ 0 (1 −∏ j |φ(ajt)|)t−2dt. The weighted
arithmetic geometric mean inequality with weights a2 j gives ∏ j |φ(ajt)|≤ ∑ j a2 j|φ(ajt)|sj with
sj = a−2 j ≥σ. Substituting u = ajt in each term yields E|S|≥∑ j a2 jFq(sj).
Lemma 7 (elementary properties). (i) For fixed q ∈ [0, 1], s ↦→ Jq(s) is nondecreasing and
concave on [1,∞).
(ii) For fixed s≥ 1, q↦→Jq(s) is concave on [0, 1] and J0(s) = 0.
(iii) Jq(2) = πq(2 −q), hence Fq(2) = q(2 −q)/
√
2 = c2(1 −q).
Proof. Write x = sin2 θ and y = |1 − 2qx|∈ [0, 1]. (i) ∂s(1 −ys) = −ys log y≥ 0 and ∂2 s (1 −ys) =
−ys(log y)2 ≤ 0. (ii) q↦→|1−2qx| is convex and nonnegative and t↦→ts is convex and nondecreasing
on [0,∞), so |1−2qx|s is convex in q. (iii) (1−(1−2qx)2)/x = 4q−4q2x and ∫π/2 0 sin2 θdθ = π/4.
3 The key lemma
Lemma 8. For every q∈ [29/50, 1] and every s≥ 2,
Jq(s) ≥
√
s/2 Jq(2) = πq(2 −q)
√
s/2, equivalently Fq(s) ≥Fq(2).
Note 29/50 <q∗ := 2 −
√
2 since (71/50)2 > 2. Equality holds at s = 2, so the proof has to be
sharp there. Write Tq(s) = πq(2 −q)
√
s/2, h = 1/100, and let qi = 29/50 + ih, 0 ≤i≤ 43 − 1, so
that q43−1 = 1.
Chord margins. For fixed s, q↦→Jq(s) is concave (Lemma 7) and lies above its chords, while q↦→
Tq(s) is a concave quadratic with leading coefficient −π
√
s/2, so it exceeds its chord on an interval
of length h by at most π
√
s/2 h2/4. Hence, for given s′ and s′′, if Jqi (s′) −Tqi (s′′) ≥π √ s′′/2 h2/4
at all grid points, then Jq(s′) ≥Tq(s′′) for all q∈ [29/50, 1].
3

Region I: 2 ≤ s ≤ 21/10. Let δ = 1/10. By concavity in s (Lemma 7(i)), for s ∈ [2, 2 + δ],
Jq(s) ≥Jq(2) + s−2 δ ( Jq(2 + δ) −Jq(2) ) , and √ s/2 ≤ 1 + (s− 2)/4. Therefore
Jq(s) −Tq(s) ≥ (s− 2)
[Jq(2 + δ) −Jq(2)
δ − Jq(2) 4 ] ,
and it suffices that Jq(21/10) ≥ (1 + δ/4)πq(2 −q) for all q∈ [29/50, 1]. By the chord argument this
follows from Jqi (21/10) ≥ (1 + δ/4)πqi(2 −qi) + (1 + δ/4)πh2/4 at the 43 grid points; the certified
minimal slack is 0.004671.
Region II: 21/10 ≤s≤sK. We use an explicit increasing schedule 21/10 = s0 <s1 <···<sK
with K = 155 and sK = 269.550. For s ∈ [sk,sk+1], monotonicity in s gives Jq(s) ≥ Jq(sk) and
Tq(s) ≤Tq(sk+1), so by the chord argument it suffices that Jqi (sk) −Tqi (sk+1) ≥π
√
sk+1/2 h2/4
for all i and k. These 43 × 155 inequalities hold with certified minimal slack 0.000236.
Region III: s≥ 260. Put x = sin2 θ, so that Jq(s) = 1 2 ∫ 1 0 (1 −|1 − 2qx|s)x−3/2(1 −x)−1/2dx. Keep
only x≤x0 = 1/(2q), use (1−x)−1/2 ≥ 1 and (1−2qx)s ≤e−2qsx, and ∫∞ 0 (1−e−cx)x−3/2dx = 2√πc:
Jq(s) ≥ 1 2 ( 2 √ 2πqs− ∫ ∞ x0 x−3/2dx ) = √ 2πqs− √ 2q.
Since q(2 −q)2 ≤ 32/27 on [1/2, 1] (indeed 32 − 27q(2 −q)2 = (3q− 2)2(8 − 3q)), the inequality√2πqs−√2q≥Tq(s) follows from √s (√ 2π−π 4 3 √ 2/3/ √ 2 ) ≥ √ 2, which holds for s≥ 260 (certified
slack 0.008438 at s = 260). As sK ≥ 260, the three regions cover [2,∞).
Certified evaluation of J. The integrand of Jq(s) is nonnegative, so dropping the pieces [0, 10−7]
and [θ0 − 10−7,θ0 + 10−7], where sin2 θ0 = 1/(2q), gives a lower bound. On the two remaining pieces
the integrand is analytic, and we integrate it with the rigorous Gauss and Legendre integrator of
Arb [1] at 160 bits; the lower endpoints of the resulting balls are rounded downward to rationals.
Upper bounds for Tq(s) and for the chord margins are Arb balls rounded upward. This completes
the proof of Lemma 8.
4 Proof of Theorem 1
Necessity. For a = (1, 1), X1 + X2 equals 0, ±1, ±2 with probabilities ρ2 + q2/2, 2ρq, q2/2, so
E|X1 + X2| = 2ρq + q2 = q(1 + ρ), and E|X1 + X2|≥q √ 2 forces 1 + ρ≥ √ 2.
Sufficiency. Let ρ ≥ ρ∗ :=
√
2 − 1, that is q ≤ q∗ = 2 −
√
2, and normalize |a| = 1 with
|a1| = maxj |aj|; we may assume aj ≥ 0. We argue by induction on n; the case n = 1 is an identity.
The two cases below exhaust all vectors, so the induction closes (this skeleton is checked in Lean,
see Section 7).
Case A: a2 1 ≤ 1/2. By Lemma 6 with σ = 2 it suffices to show Fq(s) ≥ q for s ≥ 2. By
Lemma 7(ii), q ↦→ Fq(s) is concave with F0(s) = 0, so for q ≤ q∗ we have Fq(s) ≥ (q/q∗)Fq∗ (s).
Lemma 8 at q = q∗ ∈ [29/50, 1] and Lemma 7(iii) give Fq∗ (s) ≥ Fq∗ (2) = q∗(2 −q∗)/
√
2 = q∗,
because 2 −q∗ =
√
2. Hence Fq(s) ≥q.
Case B: a2 1 > 1/2. Write S = a1X1 + W with W = ∑ j≥2 ajXj and b = (1 −a2 1)1/2. Conditioning
on X1 and using the symmetry of W,
E|S| = ρ E|W| + q E|a1 + W| ≥ ρqb + qa1,
4

by the induction hypothesis E|W|≥ qb and Jensen’s inequality E|a1 + W|≥ a1. The function
k(a) = ρ
√
1 −a2 + a is concave on [2−1/2, 1] with k(1) = 1 and k(2−1/2) = (1 + ρ)/ √ 2 ≥ 1, so
E|S|≥qk(a1) ≥q.
Remark 9. The threshold enters the proof twice and in the same way: in Case A through Fq∗ (2) = q∗,
and in Case B through k(2−1/2) ≥ 1. Both express that the two term vector (1, 1)/ √ 2 is no better
than a single summand. The range ρ∈ [ρ∗, 1/2) was open; the range ρ≥ 1/2 is [3, Theorem 4],
reproved here.
5 Below the threshold: proof of Theorem 3
Let 0 ≤ρ<ρ∗, so q∈ (q∗, 1] ⊂ [29/50, 1].
(a) Lemma 6 with σ = 2 and Lemma 8 give E|S|≥|a|Fq(2) = c2(ρ)|a|. Equality for a = (1, 1)
was computed in Section 4.
(b) Let c = q/(
√
2 −ρ). First, c≤c2(ρ) because (1 + ρ)(
√
2 −ρ) −
√
2 = ρ(ρ∗−ρ) ≥ 0. We
show E|S|≥c|a| by induction on n; for n = 1 it reads q≥c, that is
√
2 −ρ≥ 1. In Case A we have
E|S|≥c2(ρ) ≥c by part (a). In Case B, as above, E|S|≥ρcb + qa1 =: κ(a1) with κ concave on
[2−1/2, 1]. At the endpoints, κ(1) = q≥c and
κ(2−1/2) = ρc + q√ 2 = q√ 2 · ρ +
√
2 −ρ√
2 −ρ = c.
Hence E|S|≥c. The upper bound c(ρ) ≤c2(ρ) is the vector (1, 1). The ratio
√
2/((1 + ρ)(
√
2 −ρ))
of the two bounds is minimal at ρ = ρ∗/2, where it equals
√
2/(1 + ρ∗/2)2 > 0.9705.
Conjecture 10. For all ρ∈ [0, 1], c(ρ) = (1 −ρ) min{1, (1 + ρ)/
√
2}; equivalently, for ρ<
√
2 − 1
the extremal vector is (1, 1)/
√
2.
Numerically the conjecture is supported by local optimization over n≤ 7 for many values of ρ,
and by Theorem 3(a) it can only fail through vectors with a coefficient carrying more than half of
the variance. In that case Haagerup’s argument for signs uses E|S|≥a1 > 2−1/2; for lazy signs the
loss in E|W|≥cb is what produces the gap in Theorem 3(b).
6 More atoms: proof of Theorem 2
LetU beuniformon{±1,...,±L}andU′ anindependentcopy. Adirectcountgives E|U| = (L+1)/2
and mL := E|U + U′| = (4L− 1)(L + 1)/(6L) (checked exactly for L≤ 40 in the code; the general
case is an elementary summation). For X as in (1), E|X| = q(L + 1)/2, ∥X∥2 2 = q(L + 1)(2L + 1)/6
and E|X1 + X2| = ρq(L + 1) + q2mL. The two term condition E|X1 + X2|≥ √ 2 E|X| is therefore
ρ(2L + 1)/(6L) ≥ 2−1/2 − (4L− 1)/(6L), which is ρ≥ρ2(L) as in (2).
The central limit obstruction. For Sn = X1 + ··· + Xn, Sn/√n converges in law to a centered
Gaussian of variance ∥X∥2 2 and E(Sn/√n)2 = ∥X∥2 2, so by uniform integrability E|Sn|/√n →
∥X∥2
√
2/π. If ∥X∥2
√
2/π < E|X|, that is q > 4(2L+1) 3π(L+1) , that is ρ < ρG(L), then for some n the
vector a = (1,..., 1) gives N1(a)/N2(a) <∥X∥1/∥X∥2.
Comparison. Since 1 −ρ2(L) = 3(2 −
√
2)L/(2L + 1) and 1 −ρG(L) = 4(2L + 1)/(3π(L + 1)),
we have ρG(L) > ρ2(L) if and only if 4(2L + 1)2 < 9π(2 − √ 2)L(L + 1). With π > 333/106 and√
2 < 99/70 one has 9π(2 −
√
2) > 122877/7420, and for L = m + 3
122877(m + 3)(m + 4) − 29680(2m + 7)2 = 4157m2 + 29099m + 20204 > 0,
5

which proves ρG(L) > ρ2(L) for every L ≥ 3. For L = 2 the reverse inequality holds, as 100 ≥
9 · 22 7 · (2 − 707 500 ) · 6 and π < 22/7, √ 2 > 707/500; for L = 1 it is immediate (ρG(1) = 1 − 2/π < √ 2 − 1).
Exact counterexample. For L = 3 and ρ = 1/4 we have ρ2(3) = (9
√
2 − 11)/7 < 1/4 because
81 · 2 · 16 ≤ 512. The law of S5 is obtained by convolving five copies of the weights (1, 1, 1, 2, 1, 1, 1)/8
on {−3,..., 3}, which gives E|S5| = 109800/32768 = 13725/4096, while E|X| = 3/2 and 1098002 ·
4 < 5 · 9 · 327682. Thus E|S5| < √ 5 E|X|, which is the failure of the single variable bound for
a = (1, 1, 1, 1, 1) since N2(a) =
√
5 ∥X∥2.
Remark 11. For L = 2, ρ2(2) = 0.29705 ... exceeds ρG(2) = 0.29263 ..., and local optimization over
n≤ 5 finds no vector better than a single summand for ρ≥ρ2(2). We leave open whether Havrilla
and Tkocz’s indicated range is optimal for L = 2, and the determination of the optimal range for
L≥ 3, which we expect to be ρ≥ρG(L).
7 Verification
The repository accompanying this paper contains five independent layers.
(a) verify/verify_zero_float.py: exact rationals and Arb balls only; an abstract syntax tree
audit confirms that it contains no floating point literal, no call of float and no floating
point library (count (0, 0, 0)). It certifies Regions I, II and III of Lemma 8 (6708 decisive
inequalities), and all exact identities used in Sections 4 to 6, including the counterexample.
(b) verify/hp_check.py: an independent 50 digit mpmath computation of Jq(s), of the peri-
odization identity against direct oscillatory integration, of Haagerup’s formula against exact
enumeration, of Region III, and random stress tests of Theorems 1 and 3.
(c) pytest -W error with adversarial negative controls: values of ρ below the threshold, a
strengthened version of Lemma 8, tampered certificates, the case L = 2, and the floating point
audit.
(d) Lean 4.36.0 with the core library only (no Mathlib), warnings as errors, no sorry, admit or
native_decide; every theorem depends at most on propext and Quot.sound. It proves the
induction skeleton, computes by kernel evaluation the laws behind the obstruction at ρ = 2/5
and the L = 3 counterexample, proves the polynomial inequality for all L≥ 3, and rechecks
the 6708 decisive rational inequalities of Lemma 8 after outward rounding to denominator
1030.
(e) This paper; its numerical constants are generated from the certificate file.
References
[1] F. Johansson, Arb: efficient arbitrary precision midpoint radius interval arithmetic, IEEE Trans.
Comput. 66 (2017), 1281-1288.
[2] U. Haagerup, The best constants in the Khintchine inequality, Studia Math. 70 (1981), 231-283.
[3] A. Havrilla and T. Tkocz, Sharp Khinchin type inequalities for symmetric discrete uniform
random variables, Israel J. Math. 246 (2021), 281-297; arXiv:1912.13345.
[4] K. Oleszkiewicz, Comparison of moments via Poincaré type inequality, in: Advances in Stochastic
Inequalities, Contemp. Math. 234, Amer. Math. Soc., 1999, 135-148.
6

[5] S. J. Szarek, On the best constant in the Khintchine inequality, Studia Math. 58 (1976), 197-208.
7
