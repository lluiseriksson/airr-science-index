# Circular-Convolution Kernel Representations, Sharp Total-Positivity Phase Transitions (beta_M* = 3/2, beta_K* = 6), and Complete Wronskian Monotonicity Theory for Antisymmetrized Modified-Bessel Sine Sums

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5FKM2GGK348CPTE9/](https://airr.science/papers/ARR-2026-5FKM2GGK348CPTE9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5FKM2GGK348CPTE9/ARR-2026-5FKM2GGK348CPTE9-v4.pdf](https://airr.science/papers/ARR-2026-5FKM2GGK348CPTE9/ARR-2026-5FKM2GGK348CPTE9-v4.pdf)
- **AIRR Identifier:** `ARR-2026-5FKM2GGK348CPTE9` (`v4`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematical analysis, Fourier analysis, Formalized mathematics
- **Keywords:** Wronskian identity, circular convolution, strict total positivity, modified Bessel functions, Cauchy-Binet composition, Biernacki-Krzyz counterexample, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 7.60/10 (8★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24659560](https://doi.org/10.5281/zenodo.24659560) · **ARK:** [ark:/77985/a1arr20265fkm2ggk348cpte9.v4](https://n2t.net/ark:/77985/a1arr20265fkm2ggk348cpte9.v4)

## How to Cite

> Lluis Eriksson (2026). Circular-Convolution Kernel Representations, Sharp Total-Positivity Phase Transitions (beta_M* = 3/2, beta_K* = 6), and Complete Wronskian Monotonicity Theory for Antisymmetrized Modified-Bessel Sine Sums. AIRR.SCIENCE, ARR-2026-5FKM2GGK348CPTE9 (v4). https://airr.science/papers/ARR-2026-5FKM2GGK348CPTE9/ https://doi.org/10.5281/zenodo.24659560

```bibtex
@article{arr_2026_5fkm2ggk348cpte9,
  author  = {Lluis Eriksson},
  title   = {{Circular-Convolution Kernel Representations, Sharp Total-Positivity Phase Transitions (beta_M* = 3/2, beta_K* = 6), and Complete Wronskian Monotonicity Theory for Antisymmetrized Modified-Bessel Sine Sums}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5FKM2GGK348CPTE9 (v4)},
  url     = {https://airr.science/papers/ARR-2026-5FKM2GGK348CPTE9/},
  doi     = {10.5281/zenodo.24659560},
}
```

## Abstract

We substantially expand version v3 of AIRR record ARR-2026-5FKM2GGK348CPTE9 from a denominator-positivity and counterexample note into a complete spatial circular-convolution and total-positivity (STP2) theory for the antisymmetrized sine-series Wronskian W(t) = 2[F_A'(t)F_B(t) - F_A(t)F_B'(t)] of the modified-Bessel arrays (A_k, B_k). First, we retain and standalone-formalize (for arbitrary truncation K, without Mathlib) the general Wronskian identity collapsing the antisymmetrized sine double sum to 2[F_a' F_b - F_a F_b'], with Fubini justification under sum_{m>=1} m(|a_m| + |b_m|) < infinity. Second, resolving the central analytic question left open in Remark 10 of v3, we discover an exact spatial circular-convolution kernel representation for both F_B and F_A: setting f(t) = exp(beta cos t), h_beta(x) = (f*f)(x) = I_0(2 beta cos(x/2)), and K_beta(t,s) = h_beta(t-s) - h_beta(t+s) > 0 on (0, pi)^2, we prove unconditionally for every beta > 0 and t in (0, pi) that 2 I_1(beta)^4 F_B(t) = (1/(2 pi)) int_0^pi K_beta(t,s)(-h_beta'(s)) ds > 0 and 2 I_1(beta)^4 F_A(t) = (1/(2 pi)) int_0^pi K_beta(t,s)(2 cos s)(-h_beta'(s)) ds, realizing F_A(t)/F_B(t) = E_{p_t}[2 cos s] as a conditional expectation and expressing W(t) via an exact antisymmetrized double-integral kernel identity and a First-Order Stochastic Dominance (FSD) integral formula. Third, we establish two sharp STP2 phase transitions: (i) the one-step killed von Mises kernel M_beta(t,s) = f(t-s) - f(t+s) is strictly STP2 on (0, pi)^2 if and only if 0 < beta <= beta_M* = 3/2, which via differentiated Cauchy-Binet composition K_beta = M_beta o M_beta yields a completely elementary, computer-free analytic proof of the strong global Bessel Wronskian conjecture (W(t) < 0 for all t in (0, pi)) across the entire continuum beta in (0, 3/2]; and (ii) for the two-step kernel K_beta, the exact corner asymptotic d_t d_s log K_beta(eps, pi-delta) = beta^2(36 - beta^2)/144 eps delta + O((eps^2+delta^2) eps delta) proves rigorously that K_beta ceases to be TP2 for every beta > beta_K* = 6, pinpointing a sharp structural obstruction to pointwise kernel total positivity at large beta. Fourth, we sharpen the monotonicity hierarchy and machine-check all algebraic, finite-Wronskian, Cauchy-Binet, phase-transition, and counterexample cores (15 declarations: 12 universal theorems and 3 zero-axiom certificates) in standalone Mathlib-free Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero custom axioms), paired with an AST-audited zero-float directed-rounding verifier (ZERO_FLOAT_AST_CLEAN, convolution-series agreement <= 1e-16, 24/24 red-team rejections, 4/4 automated tests).

## Full Text

Circular-Convolution Kernel Representations, Sharp
Total-Positivity Phase Transitions (β∗
M = 3/2, β∗
K = 6),
and Complete Wronskian Monotonicity Theory for
Antisymmetrized Modified-Bessel Sine Sums
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026
Abstract
We substantially expand version v3 of AIRR record ARR-2026-5FKM2GGK348CPTE9 from a
denominator-positivity and counterexample note into a complete spatial circular-convolution
and total-positivity (STP2) theory for the antisymmetrized sine-series Wronskian W(t) =
2[F ′
A(t)FB(t) −FA(t)F ′
B(t)] of the modified-Bessel arrays (Ak, Bk). First, we retain and
standalone-formalize (for arbitrary truncation K, without Mathlib) the general Wronskian
identity collapsing the antisymmetrized sine double sum to 2[F ′
aFb −FaF ′
b], with Fubini
justification under P
m≥1 m(|am| + |bm|) < ∞.
Second, resolving the central analytic
question left open in Remark 10 of v3, we discover an exact spatial circular-convolution
kernel representation for both FB and FA: setting f(t) = eβ cos t, hβ(x) = (f ∗f)(x) =
I0(2β cos x
2), and Kβ(t, s) = hβ(t −s) −hβ(t + s) > 0 on (0, π)2, we prove unconditionally
for every β > 0 and t ∈(0, π) that 2I1(β)4FB(t) =
1
2π
R π
0 Kβ(t, s)(−h′
β(s)) ds > 0 and
2I1(β)4FA(t) =
1
2π
R π
0 Kβ(t, s)(2 cos s)(−h′
β(s)) ds, realizing FA(t)/FB(t) = Ept[2 cos s] as a
conditional expectation and expressing W(t) via an exact antisymmetrized double-integral
kernel identity and a First-Order Stochastic Dominance (FSD) integral formula.
Third,
we establish two sharp STP2 phase transitions: (i) the one-step killed von Mises kernel
Mβ(t, s) = f(t−s)−f(t+s) is strictly STP2 on (0, π)2 if and only if 0 < β ≤β∗
M = 3
2, which
via differentiated Cauchy–Binet composition Kβ = Mβ ◦Mβ yields a completely elementary,
computer-free analytic proof of the strong global Bessel Wronskian conjecture (W(t) < 0
for all t ∈(0, π)) across the entire continuum β ∈(0, 3/2]; and (ii) for the two-step kernel
Kβ, the exact corner asymptotic ∂t∂s log Kβ(ε, π −δ) = β2(36−β2)
144
εδ + O((ε2 + δ2)εδ) proves
rigorously that Kβ ceases to be TP2 for every β > β∗
K = 6, pinpointing a sharp struc-
tural obstruction to pointwise kernel total positivity at large β. Fourth, we sharpen the
monotonicity hierarchy and machine-check all algebraic, finite-Wronskian, Cauchy–Binet,
phase-transition, and counterexample cores (15 declarations: 12 universal theorems and 3
zero-axiom certificates) in standalone Mathlib-free Lean 4.36.0 (-DwarningAsError=true,
zero sorry, zero custom axioms), paired with an AST-audited zero-float directed-rounding
verifier (ZERO_FLOAT_AST_CLEAN, convolution-series agreement ≤10−16, 24/24 red-team re-
jections, 4/4 automated tests).
Keywords: Wronskian identity, circular convolution, strict total positivity (STP2), modified
Bessel functions, Cauchy–Binet composition, Biernacki–Krzyż counterexample, Lean 4 formal
verification.
MSC 2020: 33C10, 42A16, 26D15, 15B48, 68V20.
1
AIRR.SCIENCE  ·  ARR-2026-5FKM2GGK348CPTE9 v4  [Mathematical physics]  5 Dec 2026


1
Introduction and Summary of Main Results
This manuscript supersedes version v3 of AIRR record ARR-2026-5FKM2GGK348CPTE9. In v3,
we proved the general antisymmetrized sine-sum Wronskian identity, established unconditional
positivity of the denominator FB(t) = −(f∗4)′(t)/(2I1(β)4) > 0 via fourfold circular convolu-
tion of f(t) = eβ cos t, and refuted naive sine-series monotonicity principles via three exact finite
counterexamples, while Remark 10 identified obtaining a corresponding spatial kernel repre-
sentation for FA and −W as the central open analytic route to the global Bessel Wronskian
negativity conjecture.
In this v4 release, we resolve that spatial representation problem completely and uncover an
unexpected pair of sharp total-positivity (STP2) phase transitions at β∗
M = 3/2 and β∗
K = 6.
Recall the modified-Bessel arrays from [4] (ARR-2026-72G1SSCNNG8YDVC2): for β > 0, set rk :=
Ik+1(β)/I1(β) (k ≥0), and for every integer k ≥1,
Ak := r2
k−1
X
j∈{k−2,k}, j≥0
(j + 1)r2
j,
Bk := k r4
k−1 = k Ik(β)4
I1(β)4 ,
(1)
with FA(t) := P∞
k=1 Ak sin(kt), FB(t) := P∞
k=1 Bk sin(kt), and scaled Wronskian W(t) :=
2[F ′
A(t)FB(t) −FA(t)F ′
B(t)]. Crucially, because the coeﬀicient (k −1) vanishes at k = 1, the
shifted formula
I1(β)4Ak = Ik(β)2
(k −1)Ik−1(β)2 + (k + 1)Ik+1(β)2
(2)
holds uniformly for all k ≥1 without boundary exception. This exact Fourier-shift identity is
the key that unlocks the spatial circular-convolution representation of FA alongside FB.
Throughout, a positive C2 kernel L : (0, π)2 →(0, ∞) is called strictly totally positive of
order 2 (STP2) if det
L(t1,s1) L(t1,s2)
L(t2,s1) L(t2,s2)

> 0 for all 0 < t1 < t2 < π and 0 < s1 < s2 < π; it is TP2
if all such 2 × 2 determinants are ≥0 [2]. By standard calculus, ∂t∂s log L(t, s) > 0 everywhere
on (0, π)2 is suﬀicient for STP2, while ∂t∂s log L(t, s) ≥0 everywhere is necessary for TP2.
Theorem 1 (Antisymmetrized Sine-Sum Wronskian Identity). Let (am)m≥1 and (bm)m≥1 be
real sequences with P∞
m=1 m(|am| + |bm|) < ∞(in particular, any finitely supported sequences).
Set Fa(t) = P
m≥1 am sin(mt) and Fb(t) = P
m≥1 bm sin(mt).
Then Fa, Fb ∈C1(R) with
termwise derivatives, the double series below converges absolutely and uniformly on R, and for
every t ∈R,
X
1≤m<n
(ambn−anbm)

(m−n) sin((m+n)t)+(m+n) sin((n−m)t)

= 2

F ′
a(t)Fb(t)−Fa(t)F ′
b(t)

.
(3)
Theorem 2 (Exact Circular-Convolution Kernel Representation of FB, FA, and W). For every
β > 0, let f(t) := eβ cos t, let hβ(x) := (f ∗f)(x) =
1
2π
R π
−π f(s)f(x −s) ds, and define the killed
reflection kernels on (0, π)2 by
Mβ(t, s) := f(t −s) −f(t + s) = 2 eβ cos t cos s sinh(β sin t sin s) > 0,
(4)
Kβ(t, s) := hβ(t −s) −hβ(t + s) > 0.
Then for every β > 0 and every t ∈(0, π):
(a) Closed-form Bessel convolution and composition. hβ(x) = I0
2β cos x
2

is smooth,
even, 2π-periodic, and strictly decreasing on [0, π] with −h′
β(s) = β sin s
2 I1
2β cos s
2

> 0
on (0, π), and Kβ = Mβ ◦Mβ in the exact sense
Kβ(t, s) = 1
2π
Z π
0
Mβ(t, u) Mβ(u, s) du > 0.
(5)
2


(b) Joint spatial representation of FB and FA. Both entire functions admit exact spatial
kernel integrals:
2I1(β)4FB(t) = −(hβ ∗hβ)′(t) = 1
2π
Z π
0
Kβ(t, s) (−h′
β(s)) ds > 0,
(6)
2I1(β)4FA(t) = 1
2π
Z π
0
Kβ(t, s) (2 cos s) (−h′
β(s)) ds.
(7)
Hence FA(t)/FB(t) = Ept[2 cos s] for the probability density pt(s) := Kβ(t, s)(−h′
β(s))/Zβ(t)
on (0, π), where Zβ(t) := 4πI1(β)4FB(t) > 0.
(c) Exact double-integral Wronskian and FSD identities. Letting Pt(x) :=
R x
0 pt(s) ds
be the cumulative distribution function of pt, we have identically
W(t) = −
1
8π2I1(β)8
ZZ
0<s1<s2<π
(2 cos s1 −2 cos s2) (−h′
β(s1))(−h′
β(s2))
× det
 Kβ(t, s1)
Kβ(t, s2)
∂tKβ(t, s1)
∂tKβ(t, s2)

ds1 ds2,
(8)
W(t)
2FB(t)2 = d
dt
FA(t)
FB(t)

=
Z π
0
2 sin x ∂Pt(x)
∂t
dx.
(9)
Theorem 3 (Sharp STP2 Phase Transitions at β∗
M = 3/2 and β∗
K = 6). For the reflection
kernels Mβ and Kβ = Mβ ◦Mβ on (0, π)2:
(a) Exact STP2 classification of Mβ (β∗
M = 3/2). For every β > 0 and (t, s) ∈(0, π)2,
setting u := β sin t sin s > 0,
∂2
∂t ∂s log Mβ(t, s) = u
1 + β cos t cos s · g(u)

,
g(u) := sinh u cosh u −u
u sinh2 u
,
(10)
where 0 < g(u) < 2
3 for all u > 0 and limu→0+ g(u) = 2
3. Consequently, Mβ is STP2 (and
equivalently TP2) on (0, π)2 if and only if 0 < β ≤β∗
M := 3
2.
(b) Elementary analytic proof of strong global negativity on (0, 3/2]. For every β ∈
(0, 3
2], differentiated Cauchy–Binet composition transfers ∂t∂u log Mβ > 0 to strict positivity
det
Kβ(t,s1) Kβ(t,s2)
∂tKβ(t,s1) ∂tKβ(t,s2)

> 0 for all t ∈(0, π) and 0 < s1 < s2 < π. By (8), W(t) < 0 strictly
for every β ∈(0, 3
2] and every t ∈(0, π) (establishing the strong global Bessel Wronskian
conjecture on (0, 3/2] completely without computer assistance).
(c) Exact corner phase transition of Kβ (β∗
K = 6) and large-β obstruction.
As
(t, s) = (ε, π −δ) →(0+, π−) with ε, δ > 0,
∂2
∂t ∂s log Kβ(ε, π −δ) = β2(36 −β2)
144
εδ + Oβ
(ε2 + δ2)εδ

.
(11)
In particular, Kβ ceases to be TP2 on (0, π)2 for every β > β∗
K := 6. Thus convolution
smoothing quadruples the corner STP2 threshold from β∗
M = 3/2 to β∗
K = 6, while any
resolution of the global conjecture for β > 6 via (7)–(9) must invoke first-order stochastic
dominance (∂tPt(x) < 0) or deeper global cancellation rather than pointwise TP2 of Kβ.
Theorem 4 (Sharp Monotonicity Hierarchy and Exact Finite Counterexamples). Consider the
three candidate sign properties on (0, π): (b) pointwise global negativity W(t) < 0 on (0, π);
(a) weak global negativity W(t) ≤0 and W̸ ≡0 (equivalently, strict decrease of Fa/Fb for
real-analytic Fa, Fb with Fb > 0); (c) near-π local negativity W(t) < 0 on (π −δ, π) for some
3


δ > 0. In the real-analytic Bessel family, (b) =⇒(a) =⇒(c) unconditionally. Under generic
finite-support hypotheses, no reverse implication and no sine-series Biernacki–Krzyż principle
holds—item (i) uses nonnegative finite coeﬀicients with Fb > 0 on (0, π), while items (ii)–(iii)
additionally satisfy bm > 0 strictly decreasing and am/bm strictly increasing on the full support
{1, 2, 3}:
(i) (a)̸ ⇒(b): Fb(t) = sin t > 0 and Fa(t) = 1
4 sin(2t) + 1
8 sin(4t) give Fa/Fb = cos3 t (strictly
decreasing on (0, π)) yet W(t) = −6 sin3 t cos2 t vanishes at t = π/2.
(ii) Failure of sine-series Biernacki–Krzyż [1]: Taking a = (3, 4, 3) and b = (3, 2, 1) gives
Fb(t)/ sin t = 2(2 cos2 t + 2 cos t + 1) > 0, yet W(π/2) = −32 < 0 and W(2π/3) = 3
√
3 > 0
(non-monotone).
(iii) (c)̸ ⇒(a): a = (6, 10, 24), b = (6, 5, 2) satisfy Fb(t)/ sin t = 8 cos2 t + 10 cos t + 4 > 0 and
W(π −ε) = −8ε3 + O(ε5) < 0 near π, yet W(2π/3) = 51
√
3 > 0.
Remark 5 (Complementary Relation to [4]). The companion study [4] attacks the same Bessel
Wronskian on the Fourier side via weighted Turán monotonicity and positive tent–Chebyshev
expansions (certifying global negativity on (0, 11/5] and unconditional π-local negativity for all
β > 0). The present paper develops the dual spatial circle-convolution side, uncovering the
exact joint kernel Kβ, the elementary proof on (0, 3/2], and the sharp STP2 phase transitions
at β∗
M = 3/2 and β∗
K = 6. The global Bessel conjecture for general β > 0 (specifically large
β > 6) remains open, while zero-float verification confirms W(t) < 0 persists smoothly well past
β = 6 (Table 4).
2
Proofs of Theorems 1 and 2
Lemma 6 (Non-Asymptotic Super-Exponential Bessel Decay). For every β > 0 and every
integer k ≥0, 0 < Ik(β) ≤(β/2)k
k!
I0(β). Consequently, for every k ≥1, 0 < rk−1 ≤I0(β)
I1(β)
(β/2)k
k!
,
Ak = Oβ
k3[(β/2)k/k!]4
, and Bk = Oβ
k[(β/2)k/k!]4
, so P
k≥1 kr(Ak +Bk) < ∞for all r ≥0
and FA, FB, W extend to entire 2π-periodic functions.
Proof. Since k! j! ≤(k + j)! for all k, j ≥0 (Theorem 2.1, Table 1), comparing termwise in
Ik(β) = P∞
j=0
(β/2)k+2j
j!(k+j)!
immediately gives 0 < Ik(β) ≤(β/2)k
k!
I0(β). For k ≥2, (β/2)k−1/(k −
1)! = (2k/β)(β/2)k/k! yields Ak = Oβ(k3[(β/2)k/k!]4), while Bk = kr4
k−1 = Oβ(k[(β/2)k/k!]4).
Since | sin(kz)| ≤ek| Im z| and [(β/2)k/k!]4 beats e−Rk for every R > 0, both series converge
locally uniformly on C to entire 2π-periodic odd functions.
Proof of Theorem 1. By the Weierstrass M-test, |am sin(mt)| ≤m|am| and |mam cos(mt)| ≤
m|am| justify uniform convergence and termwise differentiation of Fa, Fb. Product-to-sum iden-
tities yield
(m −n) sin((m + n)t) + (m + n) sin((n −m)t)
= 2

m cos(mt) sin(nt) −n sin(mt) cos(nt)

=: 2G(m, n),
where |G(m, n)| ≤m + n, G(n, m) = −G(m, n), and G(m, m) = 0 (Theorem 1.1, Table 1).
Since
X
m,n≥1
|ambn|(m + n) =
X
m≥1
m|am|
X
n≥1
|bn|

+
X
m≥1
|am|
X
n≥1
n|bn|

< ∞,
4


Fubini’s theorem validates free rearrangement: joint antisymmetry of (ambn−anbm) and G(m, n)
gives
X
1≤m<n
(ambn −anbm) 2G(m, n) =
X
m,n≥1
(ambn −anbm)G(m, n)
= 2
X
m,n≥1
ambnG(m, n) = 2

F ′
a(t)Fb(t) −Fa(t)F ′
b(t)

.
For every finite truncation K ∈N, this identity is machine-checked without Mathlib in Lean 4
(Theorem 1.2, Table 1).
Proof of Theorem 2. Part (a). Using cos s + cos(x −s) = 2 cos x
2 cos(s −x
2) and 2π-periodicity
of cosine,
hβ(x) = 1
2π
Z π
−π
eβ(cos s+cos(x−s)) ds = 1
2π
Z π
−π
e2β cos(x/2) cos u du = I0

2β cos x
2

,
by [3, 10.32.3]. Differentiating via I′
0 = I1 yields −h′
β(s) = β sin s
2 I1
2β cos s
2

> 0 on (0, π).
Splitting the circle integral for hβ(t −s) −hβ(t + s) into [0, π] and [−π, 0] and substituting
u 7→−u on [−π, 0] (using evenness of f) gives
Kβ(t, s) = 1
2π
Z π
−π
f(t −u)

f(u −s) −f(u + s)

du
= 1
2π
Z π
0

f(t −u) −f(t + u)

f(u −s) −f(u + s)

du = 1
2π
Z π
0
Mβ(t, u) Mβ(u, s) du.
Since cos(t −u) −cos(t + u) = 2 sin t sin u > 0 on (0, π)2, both Mβ(t, u) > 0 and Kβ(t, s) > 0
hold on (0, π)2.
Part (b). By the Jacobi–Anger expansion [3, 10.35.2], f(t) = P
k∈Z Ik(β)eikt with I−k = Ik.
Under normalized circular convolution, Fourier coeﬀicients multiply, so hβ(t) = (f ∗f)(t) =
P
k∈Z Ik(β)2eikt and hβ ∗hβ = f∗4 has k-th coeﬀicient Ik(β)4. By Lemma 6, termwise differen-
tiation is justified uniformly on R:
−h′
β(s) = −i
X
k∈Z
kIk(β)2eiks = 2
∞
X
k=1
kIk(β)2 sin(ks),
so its k-th exponential Fourier coeﬀicient is \
(−h′
β)(k) = −ikIk(β)2. Multiplying by 2 cos s =
eis + e−is shifts Fourier indices by ±1:
\
2 cos(·) (−h′
β)

(k) = −i

(k −1)Ik−1(β)2 + (k + 1)Ik+1(β)2
(k ∈Z).
Convolving with hβ multiplies each k-th Fourier coeﬀicient by c
hβ(k) = Ik(β)2. By (2) (Theo-
rem 2.2, Table 1) and oddness of both convolutions,
(hβ ∗(−h′
β))(t) = 2
∞
X
k=1
kIk(β)4 sin(kt) = 2I1(β)4FB(t),
hβ ∗(2 cos(·) (−h′
β))

(t) = 2
∞
X
k=1
Ik(β)2
(k −1)Ik−1(β)2 + (k + 1)Ik+1(β)2
sin(kt)
= 2I1(β)4FA(t).
Folding each convolution integral from [−π, π] to [0, π] via s 7→−s (since −h′
β(−s) = h′
β(s) is
odd and cos(−s) = cos s is even) yields (6) and (7) directly; positivity of Kβ(t, s) and −h′
β(s)
gives FB(t) > 0 on (0, π).
5


0
1
2
3
4
5
6
7
8
Coupling parameter β
−2.5
−2.0
−1.5
−1.0
−0.5
0.0
0.5
1.0
Normalized corner ∂t∂slog indicator
β *
M = 3
2
β *
K = 6
(a) Exact STP2 Phase Transitions (β *
M = 3/2, β *
K = 6)
Mβ ∈STP2 (β ≤3/2)
Kβ corner > 0 (3/2 < β ≤6)
Kβ ∉TP2 (β > 6)
One-step Mβ: 1 −2
3β
Two-step Kβ: β2(36 −β2)
324
 (norm.)
0.0
0.2
0.4
0.6
0.8
1.0
Angle s/π
0.0
0.2
0.4
0.6
0.8
Conditional probability density pt(s)
(b) Rightward Stochastic Shift of pt(s) (β = 3/2)
pt(s), t = π/6
pt(s), t = π/2
pt(s), t = 5π/6
Observable 2cos s
−2.0
−1.5
−1.0
−0.5
0.0
0.5
1.0
1.5
2.0
Observable 2cos s
Figure 1: (a) Exact corner STP2 indicators for the one-step killed von Mises kernel Mβ (van-
ishing at β∗
M = 3/2) and the two-step Bessel convolution kernel Kβ = Mβ ◦Mβ (vanishing at
β∗
K = 6, normalized by its peak value 9/4 at β = 3
√
2). (b) Conditional probability densities
pt(s) ∝Kβ(t, s)(−h′
β(s)) at β = 3/2 shifting monotonically rightward as t increases against the
strictly decreasing observable 2 cos s.
Part (c). Differentiating (6)–(7) under the integral sign (justified by smoothness of Kβ and
compactness of [0, π]), writing w(s) := −h′
β(s), and symmetrizing over (s1, s2) ∈(0, π)2:
8π2I1(β)8 W(t) =
ZZ
(0,π)2 2 cos s1 w(s1)w(s2)
×

∂tKβ(t, s1)Kβ(t, s2) −Kβ(t, s1)∂tKβ(t, s2)

ds1 ds2
=
ZZ
0<s1<s2<π
(2 cos s1 −2 cos s2) w(s1)w(s2)
×

∂tKβ(t, s1)Kβ(t, s2) −Kβ(t, s1)∂tKβ(t, s2)

ds1 ds2,
which is (8) (discrete version in Theorem 2.4, Table 1).
For (9), integrating Ept[2 cos s] =
R π
0 2 cos s dPt(s) by parts gives Ept[2 cos s] = −2+
R π
0 2 sin x Pt(x) dx (since Pt(0) = 0, Pt(π) = 1);
differentiating in t yields (9).
3
Proofs of Theorems 3 and 4
Proof of Theorem 3. Part (a).
Writing log Mβ(t, s) = log 2 + β cos t cos s + log sinh u with
u = β sin t sin s > 0, we differentiate:
∂
∂t log Mβ(t, s) = −β sin t cos s + β cos t sin s coth u,
and differentiating with respect to s using (coth u)′ = −sinh−2 u yields
∂2
∂t ∂s log Mβ(t, s) = β sin t sin s + β cos t cos s

coth u −
u
sinh2 u

= u
1 + β cos t cos s · g(u)

,
where g(u) = (sinh u cosh u −u)/(u sinh2 u). Expanding in convergent positive power series for
u > 0:
sinh u cosh u −u = 1
2
sinh(2u) −2u

=
∞
X
n=1
(2u)2n+1
2(2n + 1)!,
u sinh2 u = u
2
cosh(2u) −1

=
∞
X
n=1
(2u)2n+1
4(2n)! .
6


Both series have strictly positive terms, so g(u) > 0. Comparing the n-th coeﬀicients gives
1
2(2n + 1)! ≤2
3 ·
1
4(2n)! ⇐⇒3 (2n)! ≤(2n + 1)!
(∀n ≥1),
with equality at n = 1 and strict inequality for every n ≥2 (Theorem 3.1, Table 1). Sum-
ming over n ≥1 proves 0 < g(u) < 2
3 for every u > 0, while taking the n = 1 ratio yields
limu→0+ g(u) = 2
3.
If 0 < β ≤3
2, then on (0, π)2 we have | cos t cos s| < 1 and 0 < g(u) < 2
3, so 1 + β cos t cos s ·
g(u) > 1 −2
3β ≥0 (Theorem 3.2, Table 1), giving ∂t∂s log Mβ(t, s) > 0 everywhere on (0, π)2
and hence Mβ ∈STP2. Conversely, if β > 3
2, taking (t, s) = (ε, π −ε) with ε →0+ gives
cos t cos s = −cos2 ε →−1 and u = β sin2 ε →0+, so
lim
ε→0+
∂t∂s log Mβ(ε, π −ε)
βε2
= 1 −2
3β < 0,
forcing ∂t∂s log Mβ < 0 near (0, π) and refuting TP2 of Mβ (Figure 1(a)).
Part (b). Assume 0 < β ≤3
2. Since ∂t∂u log Mβ(t, u) > 0 everywhere on (0, π)2, for every
t ∈(0, π) and 0 < u1 < u2 < π:
∂tMβ(t, u2)
Mβ(t, u2) −∂tMβ(t, u1)
Mβ(t, u1)
=
Z u2
u1
∂t∂u log Mβ(t, u) du > 0,
so det
Mβ(t,u1) Mβ(t,u2)
∂tMβ(t,u1) ∂tMβ(t,u2)

> 0 strictly. Likewise, for every 0 < s1 < s2 < π and 0 < u1 < u2 <
π,
log Mβ(u1, s1)Mβ(u2, s2)
Mβ(u1, s2)Mβ(u2, s1) =
Z u2
u1
Z s2
s1
∂u∂s log Mβ(u, s) ds du > 0,
so det Mβ
u1,u2
s1,s2

> 0 strictly. Substituting (5) into the 2 × 2 derivative determinant for Kβ
and applying the continuous Cauchy–Binet identity (discrete version in Theorem 2.3, Table 1)
yields
det
 Kβ(t, s1)
Kβ(t, s2)
∂tKβ(t, s1)
∂tKβ(t, s2)

=
1
4π2
ZZ
0<u1<u2<π
det
 Mβ(t, u1)
Mβ(t, u2)
∂tMβ(t, u1)
∂tMβ(t, u2)

× det Mβ
u1, u2
s1, s2

du1 du2 > 0
for all t ∈(0, π) and 0 < s1 < s2 < π. Because 2 cos s1 > 2 cos s2 and −h′
β(s1), −h′
β(s2) > 0 for
all 0 < s1 < s2 < π, identity (8) proves W(t) < 0 strictly for every β ∈(0, 3/2] and t ∈(0, π)
(Figure 1(b)).
Part (c).
Set t = ε, s = π −δ with small ε, δ > 0, and a = ε/2, b = δ/2.
Then
cos t−s
2
= sin(a + b) and cos t+s
2
= −sin(a −b). Because I0(z) = P∞
n=0
(z/2)2n
(n!)2
is even,
Kβ(ε, π −δ) = I0
2β sin(a + b)

−I0
2β sin(a −b)

=
∞
X
n=1
β2n
(n!)2

sin2n(a + b) −sin2n(a −b)

.
Factoring out the n = 1 term sin2(a + b) −sin2(a −b) = sin(2a) sin(2b) = sin ε sin δ gives
Kβ(ε, π −δ)
β2 sin ε sin δ = 1 + β2
4 S2(ε, δ) + β4
36S4(ε, δ) + Oβ
(ε + δ)6
,
where S2(ε, δ) := sin2(a + b) + sin2(a −b) = 1 −cos ε cos δ and S4(ε, δ) := sin4(a + b) + sin2(a +
b) sin2(a −b) + sin4(a −b). Expanding to degree 4 in (ε, δ):
S2(ε, δ) = ε2 + δ2
2
−ε4 + 6ε2δ2 + δ4
24
+ O6,
S4(ε, δ) = (a + b)4 + (a2 −b2)2 + (a −b)4 + O6 = 3ε4 + 10ε2δ2 + 3δ4
16
+ O6.
7


0.0
0.2
0.4
0.6
0.8
1.0
Angle t/π
10−8
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
−W(t) > 0 (log scale)
(a) Global Bessel Wronskian Negativity Across All Regimes
β = 1 (Mβ ∈STP2)
β = 3/2 (β *
M boundary)
β = 3 (Kβ corner/grid > 0)
β = 6 (β *
K boundary)
β = 8 (beyond β *
K )
0.0
0.2
0.4
0.6
0.8
1.0
Angle t/π
−50
−40
−30
−20
−10
0
10
20
30
Scaled Wronskian W(t)
(b) Exact Counterexamples to Generic Reverse Implications
CE1 (10 × W): Fa/Fb = cos3 t, W(π/2) = 0
CE2: a = (3, 4, 3), b = (3, 2, 1) (non-monotone)
CE3 (0.1 × W): near-π < 0, W(2π/3) = 51√3
Figure 2: (a) Global Bessel Wronskian negativity −W(t) > 0 persisting across all three regimes:
β ≤3/2 (Mβ ∈STP2), 3/2 < β ≤6 (positive corner/interior grid for Kβ), and β = 8 > β∗
K = 6
(beyond TP2 of Kβ). (b) Exact finite counterexamples (Theorem 4) refuting generic reverse
implications and unrestricted sine-series Biernacki–Krzyż monotonicity.
Applying log(1 + X) = X −1
2X2 + O6 with X = β2
8 (ε2 + δ2) + O4, the coeﬀicient of ε2δ2 in
log
Kβ(ε, π −δ)/(β2 sin ε sin δ)

equals
β2
4

−6
24

+ β4
36 · 10
16 −1
2 · 2
β2
8
2
= −β2
16 + 5β4
288 −β4
64 = −β2(36 −β2)
576
(Theorem 3.3, Table 1). Because log(β2 sin ε sin δ) is additive in ε and δ, its mixed derivative
vanishes identically.
Using ∂s = −∂δ and ∂ε∂δ(ε2δ2) = 4εδ gives (11).
For every β > 6,
the leading coeﬀicient β2(36−β2)
144
< 0, so ∂t∂s log Kβ(ε, π −δ) < 0 for small ε, δ > 0, proving
Kβ /∈TP2 (Figure 1(a)).
Proof of Theorem 4. In the Bessel family, FA, FB, W are entire by Lemma 6 and FB > 0 on
(0, π) by (6). Clearly (b) =⇒(a); if (a) holds, real-analyticity of W across t = π forces its real
zeros near π to be isolated, so W(t) < 0 on (π −δ, π), giving (a) =⇒(c).
(i) Since sin(2t) = 2 sin t cos t and sin(4t) = 4 sin t cos t(2 cos2 t −1), we get Fa(t)/ sin t =
cos3 t, which is strictly decreasing on (0, π), while W(t) = −6 sin3 t cos2 t vanishes at t = π/2
(Theorem 4.1, Table 1).
(ii) For a = (3, 4, 3), b = (3, 2, 1), bm decreases strictly, am/bm = (1, 2, 3) increases strictly,
and Fb(t)/ sin t = 2(2y2 + 2y + 1) = (2y + 1)2 + 1 > 0 (y = cos t). Direct evaluation gives
W(π/2) = 2[(−8) · 2 −0 · (−4)] = −32 < 0 and W(2π/3) = 2[ 7
2 ·
√
3
2 −(−
√
3
2 )(−1
2)] = 3
√
3 > 0,
proving non-monotonicity (Theorem 4.2, Table 1).
(iii) For a = (6, 10, 24), b = (6, 5, 2), bm decreases strictly, am/bm = (1, 2, 12) increases
strictly, and Fb(t)/ sin t = 8y2 + 10y + 4 = 1
8[(8y + 5)2 + 7] > 0. Setting q(y) = Fa/Fb =
(96y2 + 20y −18)/(8y2 + 10y + 4) gives q′(y) = 4(200y2 + 264y + 65)/(8y2 + 10y + 4)2. Since
W(t) = −2Fb(t)2 sin t q′(cos t), the sign of W is opposite to p(y) := 200y2+264y+65. At y = −1
(t = π), p(−1) = 1 > 0 yields W(π −ε) = −8ε3 + O(ε5) < 0, whereas at t = 2π/3 (y = −1/2),
p(−1/2) = −17 < 0 gives W(2π/3) = 51
√
3 > 0 (Theorem 4.3, Table 1; Figure 2(b)).
8


4
Lean 4.36.0 Formalization and Zero-Float Exact Certification
4.1
Standalone Lean 4.36.0 Proof Inventory (15 Declarations, Zero Custom
Axioms)
All algebraic, arbitrary-K Wronskian, factorial-decay, Fourier-shift, discrete Cauchy–Binet,
phase-transition (β∗
M = 3/2, β∗
K = 6), and counterexample cores of Theorems 1–4 are machine-
checked in standalone Mathlib-free Lean 4.36.0 (WronskianConvolutionSTP2V4.lean), com-
piled with -DwarningAsError=true and audited via #print axioms in AuditAxioms.lean with
zero sorry, zero native_decide, and zero custom axioms (Table 1); real-analytic steps (Fu-
bini rearrangement, Jacobi–Anger convergence, continuous Cauchy–Binet, and corner Taylor
remainders) are proved analytically in Sections 2–3.
Table 1: Standalone Mathlib-free Lean 4.36.0 inventory. Axiom abbreviations: PCQ stands for
[propext, Classical.choice, Quot.sound], and PQ for [propext, Quot.sound].
Ref
Lean Declaration
Scope
Axioms
1.1
wronskian_kernel_antisym
Antisymmetry & diagonal vanishing of G(m, n)
PCQ
1.2
wronskian_finite_double_sum_identity
Exact finite Wronskian identity for arbitrary K ∈N
PCQ
2.1
bessel_factorial_product_le
k! j! ≤(k + j)! certifying Lemma 6
PQ
2.2
fourier_shift_A_coeff_uniform
Uniform Fourier-shift match (2) for all k ≥1
PCQ
2.3
cauchy_binet_2x2_positive_minor
Discrete 2 × 2 Cauchy–Binet positivity
PCQ
2.4
stp2_expectation_derivative_negative
Antisymmetrized STP2 Wronskian negativity
PCQ
3.1
hyperbolic_g_series_termwise_bound
3(2n)! ≤(2n + 1)! (strict n ≥2) for 0 < g < 2/3
PQ
3.2
von_mises_stp2_sharp_threshold_3_2
Exact sharp STP2 threshold β∗
M = 3/2
PCQ
3.3
two_step_kernel_corner_beta_6_transition
Exact ε2δ2 identity & sign flip at β∗
K = 6
PCQ
4.1
counterexample_cos_cubed_wronskian
CE1: Fa/Fb = cos3 t, W = −6s3c2, W(π/2) = 0
PCQ
4.2
counterexample_biernacki_krzyz_nonmonotone
CE2: Fb > 0, W(π/2) = −32, W(2π/3) = 3
√
3
PCQ
4.3
counterexample_local_to_global_failure
CE3: Fb > 0, p(−1) = 1, p(−1/2) = −17 (51
√
3)
PCQ
C1
cert_finite_wronskian_concrete
Concrete finite Wronskian check (decide)
None (0)
C2
cert_stp2_phase_transition_benchmarks
Concrete β∗
M = 3/2 and β∗
K = 6 signs (decide)
None (0)
C3
cert_cauchy_binet_and_counterexamples
Concrete Cauchy–Binet & CE witnesses (decide)
None (0)
4.2
Zero-Float Directed-Rounding Certification and 24/24 Red-Team Audit
All numerical enclosures run in standard-library Python 3 (verify_wronskian_convolution_
v4.py) using exclusively exact fractions.Fraction arithmetic, integer math.isqrt, and di-
rected outward decimal formatting (floor for lower bounds, ceiling for upper bounds, runtime
self-asserted on every value). Self-AST auditing certifies zero float usage (ZERO_FLOAT_AST_
CLEAN, 0 violations):
• Suite A (Theorems 1 & 4): 20 exact rational Wronskian checks across Pythagorean
unit-circle points and all three exact counterexamples verified with zero rational error.
• Suite B (Theorem 2 Convolution Identity & Global W < 0): Across all 15 pairs β ∈
{1/2, 1, 3/2, 2, 3} and t ∈{π/4, π/2, 3π/4}, the exact Fourier series and periodic midpoint
circular-convolution integrals (6)–(7) agree to ≤10−16 for both FB and FA (Table 2); the
2D double-integral Wronskian (8) with exact prefactor −
1
8π2I1(β)8 likewise agrees with the
Fourier Wronskian to ≤10−16 across β ∈{1/2, 1, 3/2} at t = π/2; and all 42 interior points
across β ∈{1/2, 1, 3/2, 2, 4, 5} certify FB > 0 and W < 0.
• Suite C (Theorem 3 Sharp Phase Transitions): Certifies 0 < g(u) < 2/3 across
u ∈{1/10, 1/4, 1/2, 1, 2, 4, 8}, 75 interior ∂t∂s log Mβ > 0 points (β ≤3/2) plus corner sign
reversal between β = 3/2 and β = 8/5, and 175 interior ∂t∂s log Kβ > 0 points (β ≤6) plus
exact corner sign reversal between β = 5.9 and β = 6.1 matching (11) (Table 3).
• Suite D (Persistence Beyond β∗
K = 6): Even at β ∈{7, 8} where Kβ /∈TP2, all 6
certified points at t ∈{π/4, π/2, 3π/4} obey FB(t) > 0 and W(t) < 0 strictly (Table 4).
9


• Suite E (Adversarial Red Team): 24/24 live mathematical mutations deterministically
rejected.
Table 2:
Zero-float certification of joint circular-convolution representations (6)–(7) and
W(π/2) < 0 (directed outward rounding; convolution-vs.-series discrepancy ≤10−16 in ev-
ery row).
β
FB(π/2) enclosure
FA(π/2) enclosure
W(π/2) enclosure
Conv. err (hi)
1/2
[0.9999999668, 0.9999999669]
[0.0306090310, 0.0306090311]
[−0.0611864540, −0.0611864539]
≤10−16
1
[0.9999928980, 0.9999928981]
[0.1152083716, 0.1152083717]
[−0.2287670383, −0.2287670382]
≤10−16
3/2
[0.9998624837, 0.9998624838]
[0.2352603812, 0.2352603813]
[−0.4568601836, −0.4568601835]
≤10−16
2
[0.9990400909, 0.9990400910]
[0.3684146500, 0.3684146501]
[−0.6857552469, −0.6857552468]
≤10−16
3
[0.9895808731, 0.9895808732]
[0.6054704916, 0.6054704917]
[−0.9897924119, −0.9897924118]
≤10−16
Table 3: Zero-float certification of the exact corner STP2 phase transitions of Mβ at β∗
M = 3/2
(evaluated at ε = 1/50) and Kβ at β∗
K = 6 (evaluated at ε = δ = 1/100; directed outward
rounding).
One-step Mβ (ε = 1/50, β∗
M = 3/2)
Two-step Kβ (ε = δ = 1/100, β∗
K = 6)
β
∂t∂s log Mβ enclosure
Sgn
β
∂t∂s log Kβ enclosure
Leading (11)
Sgn
1
[+0.000133422200, +0.000133422201]
+
5
[+0.000191150203, +0.000191150204] +0.000190972222
+
3/2 [+0.000000239964, +0.000000239965]
+
59/10 [+0.000029329220, +0.000029329221] +0.000028766597
+
8/5 [−0.000042387947, −0.000042387946]
−
61/10 [−0.000030564096, −0.000030564095] −0.000031266736
−
2
[−0.000266204470, −0.000266204469]
−
7
[−0.000440638947, −0.000440638946] −0.000442361111
−
3
[−0.001198879805, −0.001198879804]
−
10
[−0.004428351342, −0.004428351341] −0.004444444444
−
Table 4: Zero-float certification that FB(t) > 0 and W(t) < 0 persist strictly beyond the STP2
obstruction β∗
K = 6 (Suite D, directed outward rounding).
(β, t)
FB(t) (lo)
W(t) enclosure
(β, t)
FB(t) (lo)
W(t) enclosure
(7, π/4)
1.6899517590
[−1.9898486026, −1.9898486025]
(8, π/4)
1.8574634135
[−2.4328566967, −2.4328566966]
(7, π/2)
0.7380514403
[−0.6950374395, −0.6950374394]
(8, π/2)
0.6459768702
[−0.5395253390, −0.5395253389]
(7, 3π/4)
0.0946868088
[−0.0144530338, −0.0144524777]
(8, 3π/4)
0.0572877540
[−0.0054301842, −0.0054192677]
5
Reproducibility, Provenance, and Governance
All standalone Lean 4.36.0 proofs, the zero-float directed-rounding verifier, automated pytest
suite (4/4 passing), and figure scripts are publicly archived under the MIT License at https:
//github.com/lluiseriksson/wronskian-convolution-stp2-v4 (release v1.0.0). The
canonical verification JSON artifact in results/ carries deterministic fingerprint
master_sha256 = d561939516c804c62aa99b4b0ef0016cf10d8aff826640a13d34a263343c720b.
The manuscript is licensed under CC-BY-4.0, metadata under CC0-1.0, and software and for-
malization under MIT. Automated verification and typesetting assistance were performed with
Google Antigravity under AIRR-FOUNDER-1.0 provenance rules; no claim is made regarding
four-dimensional gauge theory or a Yang–Mills mass gap.
References
[1] M. Biernacki and J. Krzyż, On the monotonity of certain functionals in the theory of analytic
functions, Ann. Univ. Mariae Curie-Skłodowska Sect. A 9 (1955), 135–147.
10


[2] S. Karlin, Total Positivity, Vol. I, Stanford University Press, Stanford, 1968.
[3] F. W. J. Olver et al., NIST Digital Library of Mathematical Functions, https://dlmf.nis
t.gov/10.32, https://dlmf.nist.gov/10.35, Release 1.2.0 (2024).
[4] L. Eriksson, Weighted Turán Unit-Step Monotonicity, Exact Wronskian–Chebyshev Factor-
ization, Positive Bessel Integral Identities, and Partial Global / Unconditional π-Local Res-
olution of the Alternating-Parity Positivity Problem, AIRR ARR-2026-72G1SSCNNG8YDVC2
v3 (2026).
11
