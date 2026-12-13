# Weighted Turán Unit-Step Monotonicity, Exact Wronskian-Chebyshev Factorization, Positive Bessel Integral Identities, and Partial Global / Unconditional pi-Local Resolution of the Alternating-Parity Positivity Problem

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/](https://airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/ARR-2026-72G1SSCNNG8YDVC2-v3.pdf](https://airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/ARR-2026-72G1SSCNNG8YDVC2-v3.pdf)
- **AIRR Identifier:** `ARR-2026-72G1SSCNNG8YDVC2` (`v3`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Exact computational mathematics, Mathematics
- **Keywords:** modified Bessel functions, weighted Turan inequality, Amos bound, Chebyshev polynomials, Wronskian positivity, Neumann addition theorem, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 7.13/10 (7★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24659578](https://doi.org/10.5281/zenodo.24659578) · **ARK:** [ark:/77985/a1arr202672g1sscnng8ydvc2.v3](https://n2t.net/ark:/77985/a1arr202672g1sscnng8ydvc2.v3)

## How to Cite

> Lluis Eriksson (2026). Weighted Turán Unit-Step Monotonicity, Exact Wronskian-Chebyshev Factorization, Positive Bessel Integral Identities, and Partial Global / Unconditional pi-Local Resolution of the Alternating-Parity Positivity Problem. AIRR.SCIENCE, ARR-2026-72G1SSCNNG8YDVC2 (v3). https://airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/ https://doi.org/10.5281/zenodo.24659578

```bibtex
@article{arr_2026_72g1sscnng8ydvc2,
  author  = {Lluis Eriksson},
  title   = {{Weighted Turán Unit-Step Monotonicity, Exact Wronskian-Chebyshev Factorization, Positive Bessel Integral Identities, and Partial Global / Unconditional pi-Local Resolution of the Alternating-Parity Positivity Problem}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-72G1SSCNNG8YDVC2 (v3)},
  url     = {https://airr.science/papers/ARR-2026-72G1SSCNNG8YDVC2/},
  doi     = {10.5281/zenodo.24659578},
}
```

## Abstract

We resolve the principal analytic, structural, and pi-boundary open problems raised in version v2 of AIRR record ARR-2026-72G1SSCNNG8YDVC2 for the modified-Bessel Wronskian series W(t; beta) = sum_{1 <= m < n} (A_m B_n - A_n B_m)[(m - n) sin((m + n)t) + (m + n) sin((n - m)t)], where r_j(beta) = I_{j+1}(beta)/I_1(beta), B_k = k r_{k-1}^4, and A_k = (k - 1) r_{k-2}^2 r_{k-1}^2 + (k + 1) r_{k-1}^2 r_k^2 (A_1 = 2 r_0^2 r_1^2). First, we establish weighted Turan unit-step monotonicity phi_{m+1}(beta) > phi_m(beta) for phi_m = A_m/B_m and all m >= 1, beta > 0 via an exact two-factor algebraic elimination of adjacent Bessel ratios calibrated by the classical Amos upper bound rho_m(beta) < U_m(beta); we prove weight-uniqueness rigidity within the one-parameter family phi_{m,alpha}, showing alpha = 1 is uniquely selected by m = 1 boundary elimination together with universal factor positivity, and deduce c_{m,n}(beta) = A_m B_n - A_n B_m < 0 for every 1 <= m < n. Second, we prove the exact Wronskian identity W(t; beta) = 2(F_A'(t) F_B(t) - F_A(t) F_B'(t)) together with an exact Positive Tent-Chebyshev Factorization q sin(pt) - p sin(qt) = 4 sin^3(t) sum_k c_k(m, n) U_{k-1}(cos t) with strictly positive tent weights c_k(m, n) = min(m k, p(q - k)/2) > 0 and sharp norm sum_k k c_k(m, n) = (1/6) m n (n^2 - m^2) for all 1 <= m < n. Third, combining this sharp sin^3(t) envelope with elementary termwise Bessel power-series ratio bounds yields a complete global proof that W(t; beta) < 0 for all t in (0, pi) across the analytic continuum beta in (0, 11/5] (R_elem(2) <= 0.3567369639 < 1, R_elem(11/5) <= 0.6692681922 < 1), extended at certified exact-Bessel benchmark points through beta = 3 (R_exact(3) in [0.6822777852, 0.6822777853] < 1). Fourth, we resolve Open Problem 6 of v2 unconditionally near t = pi for every beta in (0, infinity): we prove exact triple-zero telescoping F_A(pi) = F_A'(pi) = F_A''(pi) = 0 and derive via Parseval's identity and a Bessel-recurrence kernel cancellation two exact strictly positive integral representations for -I_1(beta)^4 F_B'(pi) > 0 and -I_1(beta)^4 F_A'''(pi) > 0, proving W(pi - eps; beta) = -(2/3)(-F_B'(pi))(-F_A'''(pi)) eps^3 + O(eps^5) < 0 for all sufficiently small eps > 0 and all beta > 0. All 14 standalone Mathlib-free Lean 4.36.0 declarations (11 universal theorems and 3 zero-axiom certificates, -DwarningAsError=true, zero sorry, zero custom axioms) and a zero-float directed-rounding Python verifier (ZERO_FLOAT_AST_CLEAN, 24/24 live red-team rejections, 4/4 pytest) are archived publicly under the MIT License.

## Full Text

Weighted Turán Unit-Step Monotonicity, Exact
Wronskian–Chebyshev Factorization, Positive Bessel
Integral Identities, and Partial Global /
Unconditional π-Local Resolution of the
Alternating-Parity Positivity Problem
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026
Abstract
We resolve the principal analytic, structural, and π-boundary open problems raised in
version v2 of AIRR record ARR-2026-72G1SSCNNG8YDVC2 for the modified-Bessel Wronskian
series W(t; β) = P
1≤m<n(AmBn −AnBm)[(m −n) sin((m + n)t) + (m + n) sin((n −m)t)],
where rj(β) = Ij+1(β)/I1(β), Bk = kr4
k−1, and Ak = (k −1)r2
k−2r2
k−1 + (k + 1)r2
k−1r2
k
(A1 = 2r2
0r2
1). First, we establish weighted Turán unit-step monotonicity φm+1(β) > φm(β)
for φm = Am/Bm and all m ≥1, β > 0, via an exact two-factor algebraic elimination of
adjacent Bessel ratios calibrated by the classical Amos upper bound ρm(β) < Um(β); we
further prove weight-uniqueness rigidity within the one-parameter family φm,α, showing that
α = 1 is uniquely selected by m = 1 boundary elimination together with universal factor
positivity, and deduce cm,n(β) = AmBn−AnBm < 0 for every 1 ≤m < n. Second, we prove
the exact Wronskian identity W(t; β) = 2(F ′
A(t)FB(t) −FA(t)F ′
B(t)) together with an exact
Positive Tent–Chebyshev Factorization q sin(pt) −p sin(qt) = 4 sin3 t P
k ck(m, n)Uk−1(cos t)
with strictly positive tent weights ck(m, n) = min(mk, 1
2p(q −k)) > 0 and sharp norm
P
k kck(m, n) =
1
6mn(n2 −m2) for all 1 ≤m < n.
Third, combining this sharp sin3 t
envelope with elementary termwise Bessel power-series ratio bounds yields a complete, self-
contained global proof that W(t; β) < 0 for all t ∈(0, π) across the continuum β ∈(0, 11/5]
(with outward-rounded analytic ratio Relem(2) ≤0.3567369639 < 1 and Relem(11/5) ≤
0.6692681922 < 1), extended at certified exact-Bessel benchmark points through β = 3
(Rexact(3) ≤0.6822777853 < 1). Fourth, we resolve Open Problem 6 of v2 unconditionally
near t = π for every β ∈(0, ∞): we prove exact triple-zero telescoping FA(π) = F ′
A(π) =
F ′′
A(π) = 0 and derive via Parseval’s identity and a Bessel-recurrence kernel cancellation two
exact strictly positive integral representations for −I1(β)4F ′
B(π) > 0 and −I1(β)4F ′′′
A (π) >
0, establishing W(π −ε; β) = −2
3(−F ′
B(π))(−F ′′′
A (π))ε3 + O(ε5) < 0 for all suﬀiciently
small ε > 0 and all β > 0. All algebraic, discrete-Green, and termwise-factorial cores (14
declarations: 11 universal theorems and 3 zero-axiom certificates) are machine-checked in
standalone Mathlib-free Lean 4.36.0 (-DwarningAsError=true, zero sorry, zero custom
axioms), and all rational-interval and quadrature cross-checks are audited by a zero-float
Python standard-library verifier (ZERO_FLOAT_AST_CLEAN, 24/24 live red-team rejections).
Keywords: modified Bessel functions, Turán-type inequalities, Amos bound, Chebyshev poly-
nomials, Wronskian positivity, Neumann addition theorem, Lean 4 formal verification.
MSC 2020: 33C10, 26D07, 42A05, 68V20.
1
AIRR.SCIENCE  ·  ARR-2026-72G1SSCNNG8YDVC2 v3  [Analysis]  5 Dec 2026


1
Introduction and Summary of Main Results
This manuscript supersedes version v2 of AIRR record ARR-2026-72G1SSCNNG8YDVC2 and pro-
vides a unified analytic and machine-checked framework for the modified-Bessel Wronskian se-
ries arising in alternating-parity positivity analysis of trigonometric-Bessel transfer ratios. For
β > 0, let Iν(β) = P∞
j=0
(β/2)ν+2j
j! Γ(ν+j+1) denote the modified Bessel function of the first kind of order
ν ≥0, and set the normalized ratios
rj(β) := Ij+1(β)
I1(β)
(j ≥0, r0 = 1),
ρm(β) := Im+1(β)
Im(β)
(m ≥1).
(1)
Define the positive harmonic weight sequences (Ak)k≥1 and (Bk)k≥1 by
Bk(β) := k rk−1(β)4,
Ak(β) :=
(
2 r2
0r2
1,
k = 1,
(k −1) r2
k−2r2
k−1 + (k + 1) r2
k−1r2
k,
k ≥2,
(2)
together with the weighted Turán ratio sequence
φm(β) := Am(β)
Bm(β) = (m −1) Im−1(β)2 + (m + 1) Im+1(β)2
m Im(β)2
(m ≥1),
(3)
the pairwise determinants cm,n(β) := Am(β)Bn(β) −An(β)Bm(β) for 1 ≤m < n, and the
antisymmetrized sine series
W(t; β) :=
X
1≤m<n
cm,n(β) Tm,n(t),
Tm,n(t) := (m −n) sin((m + n)t) + (m + n) sin((n −m)t).
(4)
Version v2 established the weighted Turán inequality cm,n(β) < 0 via the Amos bound,
but left open (Open Problem 6 of v2) the analytic sign determination of W(t; β) on (0, π)—in
particular both global negativity W(t; β) < 0 on (0, π) and the delicate π-boundary behavior
where the sine modes oscillate with alternating signs (−1)k+1. In this v3 release, we resolve
both regimes and strengthen the entire algebraic and formal architecture through four main
theorems.
Theorem 1 (Weighted Turán Unit-Step Monotonicity and Weight-Uniqueness Rigidity). For
every integer m ≥1 and every real β > 0, let u = ρm(β) = Im+1(β)/Im(β), Sm = u + u−1, and
Pm = u−1 −u.
(a) Exact two-factor elimination. Using only the modified Bessel recurrence Iν−1(β) −
Iν+1(β) = 2ν
β Iν(β) at ν = m and ν = m + 1, the scaled unit step satisfies identically
∆m(β) := m(m + 1)
φm+1(β) −φm(β)

= 2m(m + 1)

Sm −3
β

Pm −2m + 1
β

+ 2m + 1
β2

.
(5)
(b) Amos calibration and strict monotonicity. By the Amos bound [1, 2],
0 < ρm(β) < Um(β) :=
β
m + 1
2

+
qm + 1
2
2 + β2
.
(6)
Since Um(β)−1 −Um(β) = (2m + 1)/β, strict monotonicity of u 7→u−1 −u gives Pm >
(2m + 1)/β and hence Sm = Pm + 2u > (2m + 1)/β ≥3/β. Consequently ∆m(β) > 0,
φm(β) < φm+1(β) for all m ≥1, and by telescoping
cm,n(β) = Am(β)Bn(β) −An(β)Bm(β) < 0
for all 1 ≤m < n and all β > 0.
(7)
2


(c) Weight-uniqueness rigidity.
Within the one-parameter family φm,α(β) :=
(m −
α)I2
m−1 + (m + α)I2
m+1

/(mI2
m), the eliminated step factors for every α ∈R as
m(m + 1)(φm+1,α −φm,α)
2m(m + 1)
=

Sm −2α + 1
β

Pm −2m + 1
β

+ 2m + 1
β2
.
Boundary elimination of I2
0 at m = 1 (1 −α = 0) uniquely forces α = 1, while universal
positivity of the first factor from Sm > (2m + 1)/β ≥3/β holds for all m ≥1 if and only
if 2α + 1 ≤3
⇐⇒
α ≤1. Thus α = 1 is the unique extremal weight satisfying both
conditions.
Theorem 2 (Exact Wronskian Antisymmetrization and Positive Tent–Chebyshev Factoriza-
tion). Define the real-analytic odd 2π-periodic functions FA(t; β) := P∞
k=1 Ak(β) sin(kt) and
FB(t; β) := P∞
k=1 Bk(β) sin(kt).
(a) Exact Wronskian representation. For every truncation N ≥1,
WN(t; β) :=
X
1≤m<n≤N
cm,n(β) Tm,n(t) = 2
F ′
A,N(t; β)FB,N(t; β) −FA,N(t; β)F ′
B,N(t; β)

,
(8)
and taking N →∞yields W(t; β) = 2
F ′
A(t; β)FB(t; β) −FA(t; β)F ′
B(t; β)

uniformly on
R.
(b) Positive Tent–Chebyshev sin3 t identity. For every pair of integers 1 ≤m < n with
p := n −m and q := n + m, and every t ∈R,
Tm,n(t) = q sin(pt) −p sin(qt) = 4 sin3 t
X
1≤k≤q−2
k≡p
(mod 2)
ck(m, n) Uk−1(cos t),
(9)
where Uk−1(cos t) = sin(kt)/ sin t is the Chebyshev polynomial of the second kind and
ck(m, n) := min

mk, p(q −k)
2

> 0
(1 ≤k ≤q −2, k ≡p
(mod 2)).
(10)
(c) Exact sharp envelope. The weighted tent sum satisfies identically
X
1≤k≤q−2
k≡p
(mod 2)
k ck(m, n) = 1
6 mn(n2 −m2),
(11)
and consequently, since |Uk−1(cos t)| ≤k for all t ∈R with equality as t →0+,
sup
t∈(0,π)
|Tm,n(t)|
4 sin3 t
= 1
6 mn(n2 −m2)
for all 1 ≤m < n.
(12)
Theorem 3 (Global Resolution of W(t; β) < 0 on (0, π) for β ∈(0, 11/5] and Certified Exten-
sion to β = 3). For β > 0, define the exact Tent–Chebyshev dominance ratio
Rexact(β) :=
1
|c1,2(β)|
X
1≤m<n
(m,n)̸=(1,2)
1
6 mn(n2 −m2) |cm,n(β)|.
(13)
(a) Dominance criterion. For every β > 0 and every t ∈(0, π),
W(t; β)
4 sin3 t ≤−|c1,2(β)|
1 −Rexact(β)

.
(14)
In particular, Rexact(β) < 1 implies W(t; β) < 0 globally on the entire open interval (0, π).
3


(b) Elementary analytic continuum β ∈(0, 11/5]. Using only the termwise power-series
inequalities rs(β) ≤(β/2)s/(s + 1)!, rs(β)/r1(β) ≤2(β/2)s−1/(s + 1)! (all s ≥1, β > 0),
and |c1,2(β)| ≥r1(β)2(1 −β4/64), there exists an explicit strictly increasing rational-series
majorant Relem(β) ≥Rexact(β) on (0, 2
√
2) satisfying
Relem(2) ≤0.3567369639 < 1,
Relem(11/5) ≤0.6692681922 < 1.
Hence W(t; β) < 0 holds unconditionally for every t ∈(0, π) and every real β ∈(0, 11/5].
(c) Certified exact-Bessel extension to β = 3.
Evaluating (13) via zero-float rational
interval arithmetic with rigorous tail bounds (n > 16) certifies Rexact(β) < 1 at every
benchmark β ∈{1/5, 1/2, 1, 3/2, 2, 5/2, 3}, with Rexact(3) ≤0.6822777853 < 1.
Theorem 4 (Triple-Zero Telescoping, Positive Bessel Integrals, and Unconditional π-Local
Resolution for All β > 0). For every real β ∈(0, ∞):
(a) Exact triple zero of FA at t = π. FA(π; β) = F ′′
A(π; β) = 0 by oddness, and the partial
derivative sums telescope identically:
N
X
k=1
(−1)kkAk(β) = (−1)NN(N + 1) rN−1(β)2rN(β)2 −−−−→
N→∞0,
(15)
proving F ′
A(π; β) = 0. Moreover,
−F ′′′
A (π; β) =
∞
X
k=1
(−1)kk3Ak(β)
=
∞
X
m=1
(−1)m+1(2m + 1)m(m + 1) rm−1(β)2rm(β)2.
(16)
(b) Two exact strictly positive Bessel integral identities. Every β > 0 satisfies
−I1(β)4F ′
B(π; β) =
∞
X
k=1
(−1)k+1k2Ik(β)4
= β2
2π
Z π
0
sin θ
2 cos θ
2 I1

2β sin θ
2

I1

2β cos θ
2

dθ > 0,
(17)
−I1(β)4F ′′′
A (π; β) =
∞
X
m=1
(−1)m+1(2m + 1)m(m + 1) Im(β)2Im+1(β)2
= 2β3
π
Z π
0
sin2 θ
2 cos3 θ
2 I2

2β sin θ
2

I1

2β cos θ
2

dθ > 0.
(18)
(c) Unconditional π-local negativity for all β > 0. As ε →0+,
W(π −ε; β) = −2
3
−F ′
B(π; β)
−F ′′′
A (π; β)

ε3 + Oβ(ε5).
(19)
Since both factors in the leading coeﬀicient C3(β) := 2
3(−F ′
B(π; β))(−F ′′′
A (π; β)) are strictly
positive by (17)–(18), for every β ∈(0, ∞) there exists ε0(β) > 0 such that W(π −ε; β) < 0
for all ε ∈(0, ε0(β)).
Remark 5 (Epistemic Boundary). Theorems 1, 2, and 4 hold unconditionally for all β ∈(0, ∞).
Theorem 3 proves W(t; β) < 0 globally on all of (0, π) across the continuum β ∈(0, 11/5]
analytically and at the certified exact-Bessel benchmark grid up to β = 3. For large β > 3 (e.g.,
β ∈{5, 8, 10}), the triangle-inequality envelope Rexact(β) exceeds 1 near β ≈3.34 because higher
harmonics cancel coherently rather than dominating in ℓ1. Direct rational-interval certification
confirms W(t; β) < 0 at all 72 tested (β, t) grid points through β = 10 (Section 6), while a
single uniform analytic proof of global negativity on (0, π) simultaneously for all β > 3 remains
an open problem.
4


2
Proof of Theorem 1: Weighted Turán Monotonicity and Rigid-
ity
Proof of Theorem 1. Fix an integer m ≥1 and β > 0, and write c := 1/β > 0 and u :=
ρm(β) = Im+1(β)/Im(β) > 0.
From the standard three-term modified Bessel recurrence
Iν−1(β) −Iν+1(β) = 2νc Iν(β) [3, 4], dividing by Im(β) at ν = m and by Im+1(β) at ν = m + 1
yields
Im−1(β)
Im(β)
= u + 2mc,
Im+2(β)
Im+1(β) = 1
u −2(m + 1)c.
(20)
Substituting (20) into (3) for φm(β) and φm+1(β) gives
∆m(β) = m(m + 1)
φm+1(β) −φm(β)

= m2u−2 + m(m + 2)
u−1 −2(m + 1)c
2 −(m2 −1)(u + 2mc)2 −(m + 1)2u2.
Expanding the squares and collecting powers of c:
• c0 term:
2m2 + 2m

u−2 −
2m2 + 2m

u2 = 2m(m + 1)(u−2 −u2) = 2m(m + 1)SmPm;
• c1 term: −4m(m+1)(m+2)cu−1−4m(m+1)(m−1)cu = −2m(m+1)
(2m+1)cSm+3cPm

;
• c2 term: 4m(m + 1)2(m + 2)c2 −4m2(m2 −1)c2 = 8m(m + 1)(2m + 1)c2.
Since (Sm −3c)(Pm −(2m + 1)c) = SmPm −(2m + 1)cSm −3cPm + 3(2m + 1)c2 and 4(2m +
1) −3(2m + 1) = 2m + 1, factoring out 2m(m + 1) establishes (5) identically.
This exact
cleared-denominator polynomial identity is formalized over Z in Lean 4 (Theorem 1.1, Table 1).
For Part (b), the classical Amos inequality [1] (see also [2, Thm. 1]) states that ρm(β) <
β/
a+
p
a2 + β2
for a = m+ 1
2 and all β > 0. Writing s :=
p
a2 + β2 > a and Um = β/(a+s),
we compute directly
U −1
m −Um = (a + s)2 −β2
β(a + s)
= 2a(a + s)
β(a + s) = 2a
β = 2m + 1
β
.
Because 0 < u < Um and u 7→u−1 −u is strictly decreasing on (0, ∞), we obtain
Pm = 1
u −u >
1
Um
−Um = 2m + 1
β
.
Since u > 0 and m ≥1, it follows immediately that Sm = Pm + 2u > (2m + 1)/β ≥3/β.
Thus both factors in (5) are strictly positive, the residual (2m + 1)/β2 is strictly positive, and
therefore ∆m(β) > 0, i.e. φm(β) < φm+1(β) for all m ≥1 (Theorems 1.2–1.3 in Table 1). Since
Bk(β) > 0 for all k ≥1, the strict chain φ1 < φ2 < · · · implies Am/Bm < An/Bn, hence
cm,n(β) = AmBn −AnBm < 0 for all 1 ≤m < n (Theorem 1.5 in Table 1).
For Part (c), repeating the same expansion for φm,α = ((m−α)I2
m−1 +(m+α)I2
m+1)/(mI2
m)
yields c0 coeﬀicient 2m(m + 1)SmPm, c1 coeﬀicient −2m(m + 1)((2m + 1)cSm + (2α + 1)cPm),
and c2 coeﬀicient 4m(m+1)(2m+1)(α+1)c2. Since 2(α+1)−(2α+1) = 1 identically for all α,
factoring yields (Sm −(2α+1)c)(Pm −(2m+1)c)+(2m+1)c2. Setting m = 1 eliminates the I2
0
term if and only if 1−α = 0 ⇐⇒α = 1, while Sm > (2m+1)c ≥3c guarantees Sm > (2α+1)c
for all m ≥1 if and only if 2α + 1 ≤3 ⇐⇒α ≤1 (Theorem 1.4 in Table 1).
3
Proof of Theorem 2: Wronskian and Positive Tent–Chebyshev
Identity
Proof of Theorem 2. Part (a). For any N ≥1 and any sequences A, B, expanding the bilinear
Wronskian product and separating diagonal (m = n) terms (which vanish identically) from
5


paired off-diagonal terms (m, n) and (n, m) gives
F ′
A,N(t)FB,N(t) −FA,N(t)F ′
B,N(t) =
N
X
m=1
N
X
n=1
AmBn
m cos(mt) sin(nt) −n sin(mt) cos(nt)

=
X
1≤m<n≤N
(AmBn −AnBm)
×
m cos(mt) sin(nt) −n sin(mt) cos(nt)

.
This purely algebraic antisymmetrization is machine-checked for all N ∈N in Lean 4 (Theo-
rem 2.1, Table 1). Applying the product-to-sum identities 2 cos(mt) sin(nt) = sin((m + n)t) +
sin((n −m)t) and 2 sin(mt) cos(nt) = sin((m + n)t) −sin((n −m)t) gives
2
m cos(mt) sin(nt)−n sin(mt) cos(nt)

= (m−n) sin((m+n)t)+(m+n) sin((n−m)t) = Tm,n(t),
proving (8). Because rs(β) ≤(β/2)s/(s + 1)! (Lemma 6 below), P
k kjAk(β) and P
k kjBk(β)
converge absolutely for every j ≥0, so WN(t; β) →W(t; β) = 2(F ′
AFB −FAF ′
B) uniformly on
R.
Parts (b)–(c). Fix 1 ≤m < n and set p = n −m ≥1, q = n + m = p + 2m ≥3. Let
k0 ∈{1, 2} be the unique element with k0 ≡p (mod 2), write p = k0 +2rp (rp = (p−k0)/2 ≥0),
and index the parity-matched frequencies kj := k0 + 2j for 0 ≤j < rp + m (so krp = p and
krp+m−1 = q −2). Define the odd-extended discrete second-difference operator on any sequence
s : N →R with s(0) = 0 by
(∆2s)(k) := 2s(k) −s(k + 2) −
(
−s(1),
k = 1,
s(k −2),
k ≥2.
For s(k) = sin(kt), we have 2 sin(kt) −sin((k + 2)t) −sin((k −2)t) = 4 sin2 t sin(kt) for all k ≥1
(using sin(−t) = −sin t at k = 1 and sin(0) = 0 at k = 2).
Observe that the tent sequence ck = ck(m, n) = min(mk, 1
2p(q −k)) satisfies:
• ckj = mkj > 0 for 0 ≤j ≤rp, and ckj = p(rp + m −j) > 0 for rp ≤j < rp + m;
• its discrete Laplacian (∆2c)(kj) = 2ckj −ckj+1 −ckj−1 vanishes for every interior index
j̸ = rp, takes the Dirac spike (∆2c)(p) = 2mp −m(p −2) −p(m −1) = p + 2m = q at the
peak k = p, and leaves the upper boundary term −cq−2s(q) = −p s(q).
More explicitly, induction establishes the exact prefix telescoping identities (proved for arbitrary
1 ≤m < n and arbitrary s with s(0) = 0 in Lean 4, Theorem 2.2 in Table 1):
r−1
X
j=0
ckj(∆2s)(kj) = m
krs(kr−1) −kr−1s(kr)

(1 ≤r ≤rp),
rp+u−1
X
j=0
ckj(∆2s)(kj) = q s(p) + p
(m −u)s(p + 2u −2) −(m −u + 1)s(p + 2u)

for 1 ≤u ≤m.
At u = m, (m −u) = 0 leaves Prp+m−1
j=0
ckj(∆2s)(kj) = q s(p) −p s(q).
Substituting s(k) = sin(kt) and (∆2s)(k) = 4 sin2 t sin(kt) = 4 sin3 t Uk−1(cos t) yields (9).
Finally, splitting 6 Prp+m−1
j=0
ckjkj at j = rp gives the exact closed polynomials
6
rp−1
X
j=0
mk2
j = mrp
6k2
0 + 12k0(rp −1) + 4(rp −1)(2rp −1)

,
6
m−1
X
u=0
p(m −u)(p + 2u) = pm
6mp + 3(2m −p)(m −1) −2(m −1)(2m −1)

,
6


whose sum simplifies identically (for both k0 = 1 and k0 = 2, machine-checked in Theorem 2.2 of
Table 1) to mn(n2−m2), proving (11). Since ck(m, n) > 0 and |Uk−1(cos t)| = | sin(kt)/ sin t| ≤k
for all t ∈R with limt→0+ Uk−1(cos t) = k, the triangle inequality yields (12).
4
Proof of Theorem 3: Global Resolution on (0, 11/5] and Ex-
tension to β = 3
We begin with the elementary termwise Bessel ratio bounds whose factorial cores are proved in
Lean 4 (Theorems 4.1–4.2 in Table 1).
Lemma 6 (Termwise Bessel Power-Series Ratio Bounds). For every real β > 0 and every
integer s ≥1:
rs(β) = Is+1(β)
I1(β)
≤(β/2)s
(s + 1)!,
rs(β)
r1(β) = Is+1(β)
I2(β)
≤2 (β/2)s−1
(s + 1)! .
(21)
Moreover, for all β ∈(0, 2
√
2),
|c1,2(β)| = r1(β)21 + 3r2(β)2 −4r1(β)4
≥r1(β)2

1 −β4
64

> 0.
(22)
Proof. For every k, h ≥0, induction on h gives (k + 1)! (h + 1)! ≤(k + 1 + h)! (Theorem 4.1,
Table 1). Therefore, comparing the h-th Taylor coeﬀicient of Is+1(β) against the h-th Taylor
coeﬀicient of I1(β) term-by-term,
(β/2)s+1+2h
h! (s + 1 + h)! ≤(β/2)s
(s + 1)! · (β/2)1+2h
h! (h + 1)!
for all h ≥0.
Summing over h ≥0 gives the first inequality in (21). Similarly, (k+2)·(k+1+h)! ≤(k+2+h)!
yields Ik+2(β)/Ik+1(β) ≤β/(2(k + 2)) for all k ≥0, and multiplying these bounds for k =
1, . . . , s −1 gives Is+1(β)/I2(β) ≤(β/2)s−1/ Qs+1
j=3 j = 2(β/2)s−1/(s + 1)!. Finally, substituting
A1 = 2r2
1, B1 = 1, A2 = r2
1(1 + 3r2
2), B2 = 2r4
1 yields |c1,2| = A2B1 −A1B2 = r2
1(1 + 3r2
2 −4r4
1);
applying r1(β) ≤β/4 gives 4r1(β)4 ≤β4/64, proving (22).
Proof of Theorem 3. Since T1,2(t) = 3 sin t −sin(3t) = 4 sin3 t and c1,2(β) < 0 by Theorem 1(b),
separating the (1, 2) mode in (4) and applying (12) yields
W(t; β)
4 sin3 t = −|c1,2(β)| +
X
1≤m<n
(m,n)̸=(1,2)
cm,n(β) Tm,n(t)
4 sin3 t ≤−|c1,2(β)|
1 −Rexact(β)

,
proving Part (a).
For Part (b), note that cm,n(β) < 0 and Am, Bn > 0 imply |cm,n(β)| = AnBm −AmBn <
AnBm. Dividing by r1(β)2 and applying Lemma 6:
• For m = 1, n ≥3: B1 = 1 and An(β)/r1(β)2 ≤A
(1)
n (β), where
A
(1)
n (β) := (n −1)
2(β/2)n−3
(n −1)!
2(β/2)n−1
n!
2
+ (n + 1)
2(β/2)n−2
n!
2 (β/2)n
(n + 1)!
2
.
• For 2 ≤m < n: writing An(β) ≤An(β) := (β/2)2
4
A
(1)
n (β) and Bm(β)/r1(β)2 ≤B
(1)
m (β) :=
4
(β/2)2 m
(β/2)m−1/m!
4, the factors 4/(β/2)2 and (β/2)2/4 cancel identically, so
|cm,n(β)|
r1(β)2
< A
(1)
n (β) Bm(β),
Bm(β) := m
(β/2)m−1
m!
4
.
7


1
2
3
4
5
6
7
8
Inverse temperature β
100
101
102
Weighted Turán step φm + 1(β) −φm(β)
(a) Strict Unit-Step Monotonicity φm + 1 > φm (Theorem 1)
m = 1 (φ2 −φ1)
m = 2 (φ3 −φ2)
m = 3 (φ4 −φ3)
m = 4 (φ5 −φ4)
0.5
1.0
1.5
2.0
2.5
3.0
Inverse temperature β
0.0
0.2
0.4
0.6
0.8
1.0
1.2
Tent–Chebyshev dominance ratio (β)
β = 2 : 0.357
β = 3 : 0.682
(b) Global W(t) < 0 Dominance Envelope (Theorem 3)
Analytic elementary elem(β)
Exact Bessel exact(β)
Global threshold = 1
Analytic continuum β ∈(0, 2.2]
Figure 1: (a) Strict weighted Turán unit-step increments φm+1(β)−φm(β) > 0 for m = 1, 2, 3, 4
(Theorem 1). (b) Global Tent–Chebyshev dominance ratios: the strictly increasing elementary
majorant Relem(β) certifies W(t; β) < 0 on all of (0, π) throughout the analytic continuum
β ∈(0, 11/5] (Relem(2) ≤0.357), while the exact-Bessel envelope Rexact(β) certifies global
dominance at the benchmark grid up to β = 3 (Rexact(3) ≤0.683).
Define the elementary ratio majorant
Relem(β) :=
1
1 −β4/64
X
1≤m<n
(m,n)̸=(1,2)
1
6 mn(n2 −m2) A
(1)
n (β) Bm(β)
β ∈(0, 2
√
2)

.
(23)
Every term in the numerator is a positive monomial in β of degree ≥4, while the denominator
1 −β4/64 is strictly decreasing and positive on (0, 2
√
2); hence Relem(β) is strictly increasing in
β on (0, 2
√
2) and dominates Rexact(β) pointwise. Splitting (23) at n ≤12 and n ≥13: for all
β ≤3 we have P∞
m=1 Bm(β) ≤1 + 2( 3
4)4 + 3( 3
8)4 + · · · < 2 and 1
6mn(n2 −m2) ≤1
6n4, while the
n-th tail envelope T(n) := 1
3n4A
(1)
n (β) decays by a factor < 1/100 per step for n ≥13, giving
the rigorous tail bound P
n≥13 T(n) ≤100
99 T(13) < 10−16. Exact rational evaluation of the finite
sum (n ≤12) plus this tail bound in verify_bessel_turan_v3.py proves
Relem(2) ≤0.3567369639 < 1,
Relem(11/5) ≤0.6692681922 < 1.
By monotonicity of Relem, we obtain Rexact(β) ≤Relem(β) ≤Relem(11/5) < 1 for every
β ∈(0, 11/5], proving W(t; β) < 0 on all of (0, π).
Part (c) follows identically by evalu-
ating (13) directly over certified rational enclosures of Ij(β) for n ≤16 together with the
same rigorous tail bound for n ≥17, yielding the outward-rounded enclosure Rexact(3) ∈
[0.6822777852, 0.6822777853] < 1 (see Figure 1 and Table 2).
5
Proof of Theorem 4: Positive Bessel Integrals and π-Local
Resolution
Proof of Theorem 4. Part (a).
Because FA(t) = P∞
k=1 Ak sin(kt) is real-analytic and odd
about t = π, we have FA(π) = F ′′
A(π) = 0. Writing Rj := rj(β)2 and substituting (2) into
PN
k=1(−1)kkAk, the product Rm−1Rm appears at k = m with coeﬀicient (−1)mm(m + 1)
and at k = m + 1 with coeﬀicient (−1)m+1(m + 1)m, cancelling identically for every 1 ≤
m ≤N −1 and leaving (15). Since rN(β) ≤(β/2)N/(N + 1)!, this boundary term vanishes
super-exponentially as N →∞, so F ′
A(π; β) = 0. Similarly, differentiating three times gives
8


F ′′′
A (t) = −P∞
k=1 k3Ak cos(kt), so −F ′′′
A (π) = P∞
k=1(−1)kk3Ak. Regrouping the coeﬀicient of
Rm−1Rm yields
(−1)mm3(m + 1) + (−1)m+1(m + 1)3m = (−1)m+1m(m + 1)

(m + 1)2 −m2
= (−1)m+1(2m + 1)m(m + 1),
plus the boundary residual (−1)NN3(N + 1)RN−1RN →0, proving (16). Both exact finite-N
identities (together with the general sine-series regrouping) are proved in Lean 4 (Theorem 3.1,
Table 1).
Part (b). Fix β > 0 and consider the 2π-periodic even smooth generating function given
by the Neumann–Graf addition theorem [3, §11.3] (DLMF 10.23.7 [4]):
H(ϕ) :=
∞
X
n=−∞
In(β)2einϕ = I0

2β cos ϕ
2

,
ϕ ∈[−π, π].
(24)
Termwise differentiation (justified by super-exponential decay of In(β)2) yields for ϕ ∈(−π, π),
using I′
0(z) = I1(z) and I′
1(z) = I0(z) −z−1I1(z):
H′(ϕ) =
∞
X
n=−∞
in In(β)2einϕ = −β sin ϕ
2 I1

2β cos ϕ
2

,
(25)
H′′(ϕ) =
∞
X
n=−∞
(−n2) In(β)2einϕ = β2 sin2 ϕ
2 I0

2β cos ϕ
2

−
β
2 cos(ϕ/2) I1

2β cos ϕ
2

.
(26)
Note that H′ is odd, 2π-periodic, and vanishes at ϕ = ±π (since I1(0) = 0). For ϕ ∈(0, π), we
have ϕ −π ∈(−π, 0), sin((ϕ −π)/2) = −cos(ϕ/2), and cos((ϕ −π)/2) = sin(ϕ/2), whence
H′(ϕ −π) = +β cos ϕ
2 I1

2β sin ϕ
2

> 0
(ϕ ∈(0, π)).
(27)
The Fourier coeﬀicients of H′(· −π) are
\
H′(· −π)(n) = (−1)ninIn(β)2.
Derivation of (17). Applying Parseval’s identity on [−π, π] to H′(ϕ) and H′(ϕ −π) gives
1
2π
Z π
−π
H′(ϕ) H′(ϕ −π) dϕ =
∞
X
n=−∞
(inI2
n) (−1)ninI2n
=
∞
X
n=−∞
(−1)nn2In(β)4 = 2
∞
X
k=1
(−1)kk2Ik(β)4.
Since H′ is odd and 2π-periodic, the product H′(ϕ)H′(ϕ −π) is even in ϕ. Substituting (25)
and (27) on (0, π) and dividing by −2 gives
−I1(β)4F ′
B(π; β) =
∞
X
k=1
(−1)k+1k2Ik(β)4
= β2
2π
Z π
0
sin θ
2 cos θ
2 I1

2β sin θ
2

I1

2β cos θ
2

dθ > 0,
because the integrand is continuous and strictly positive on the entire open interval (0, π).
Derivation of (18). By (16) and the index reflection m 7→−(m + 1) (using I−n = In and
noting the m = 0, −1 terms vanish),
∞
X
m=1
(−1)m+1(2m + 1)m(m + 1) I2
mI2
m+1 =
∞
X
m=−∞
(−1)m+1m2(m + 1) Im(β)2Im+1(β)2.
9


Let G(ϕ) := ie−iϕH′(ϕ −π). Its m-th Fourier coeﬀicient is bG(m) = i(−1)m+1i(m + 1)I2
m+1 =
(−1)m(m + 1)I2
m+1. By Parseval’s identity on [−π, π] applied to H′′ and G,
∞
X
m=−∞
(−1)m+1m2(m + 1) I2
mI2
m+1 =
∞
X
m=−∞
c
H′′(m) bG(m) = 1
2π
Z π
−π
H′′(ϕ) G(ϕ) dϕ.
Since the left-hand side is real and Re G(ϕ) = Re(−ieiϕH′(ϕ −π)) = sin ϕ H′(ϕ −π) is an even
function of ϕ (as is H′′(ϕ)), we obtain
−I1(β)4F ′′′
A (π; β) = 1
π
Z π
0
H′′(ϕ) sin ϕ H′(ϕ −π) dϕ.
Set s = sin(ϕ/2), c = cos(ϕ/2), x = 2βs, and y = 2βc for ϕ ∈(0, π). Using sin ϕ = 2sc, (26),
and (27),
H′′(ϕ) sin ϕ H′(ϕ −π) = β2sc
s2yI0(y)I1(x) −I1(x)I1(y)

.
Symmetrizing under the involution ϕ 7→π −ϕ (which exchanges s ↔c and x ↔y) produces
−I1(β)4F ′′′
A (π; β) = β2
2π
Z π
0
sc
c2xI0(x)I1(y) + s2yI0(y)I1(x) −2I1(x)I1(y)

dϕ.
By the modified Bessel recurrence z(I0(z) −I2(z)) = 2I1(z) and the Pythagorean identity
s2 + c2 = 1 (formalized in Lean 4, Theorem 3.2 in Table 1),
c2xI0(x)I1(y) + s2yI0(y)I1(x) −2(s2 + c2)I1(x)I1(y) = c2xI2(x)I1(y) + s2yI2(y)I1(x).
The two resulting strictly positive terms have equal integrals on (0, π) by ϕ 7→π−ϕ; substituting
x = 2β sin(θ/2) yields (18), which is strictly positive for every β > 0 (Figure 2(a)).
Part (c). Expanding the real-analytic functions FA and FB around t = π using FA(π) =
F ′
A(π) = F ′′
A(π) = 0 and FB(π) = F ′′
B(π) = 0 gives, as ε →0+,
FA(π −ε) = 1
6(−F ′′′
A (π)) ε3 + Oβ(ε5),
F ′
A(π −ε) = −1
2(−F ′′′
A (π)) ε2 + Oβ(ε4),
FB(π −ε) = (−F ′
B(π)) ε + Oβ(ε3),
F ′
B(π −ε) = −(−F ′
B(π)) + Oβ(ε2).
Substituting these expansions into W(π −ε) = 2(F ′
A(π −ε)FB(π −ε) −FA(π −ε)F ′
B(π −ε))
yields
W(π −ε; β) = 2

−1
2 + 1
6

(−F ′
B(π; β))(−F ′′′
A (π; β)) ε3 + Oβ(ε5)
= −2
3(−F ′
B(π; β))(−F ′′′
A (π; β)) ε3 + Oβ(ε5),
proving (19) and hence W(π −ε; β) < 0 for all suﬀiciently small ε > 0 and every β ∈(0, ∞).
6
Formal Verification in Lean 4 and Zero-Float Exact Certifica-
tion
6.1
Standalone Lean 4.36.0 Formalization (14 Declarations, Zero Custom
Axioms)
All algebraic, combinatorial, telescoping, and factorial cores of Theorems 1–4 are machine-
checked in standalone Mathlib-free Lean 4.36.0 (module BesselTuranWronskianV3.lean), com-
piled with -DwarningAsError=true and audited via #print axioms in AuditAxioms.lean with
zero sorry, zero native_decide, and zero custom axioms (Table 1).
10


0.0
0.2
0.4
0.6
0.8
1.0
Normalized angle θ/π
0.0
0.2
0.4
0.6
0.8
1.0
Normalized positive integrand gA(θ; β)/max
θ
gA
(a) Pointwise Positive Integrand for −F000
A (π) (Theorem 4)
gA(θ; β) > 0
β = 1
β = 3
β = 5
0.0
0.2
0.4
0.6
0.8
1.0
Normalized angle t/π
10−2
10−1
100
101
Normalized −W(t)/(4|c1, 2|sin3 t)
(b) Positivity of −W(t)/sin3 t Across (0, π)
β = 1
β = 2
β = 3
β = 5
β = 8
Figure 2: (a) Normalized strictly positive integrand gA(θ; β) from (18) for −I1(β)4F ′′′
A (π; β)
(Theorem 4). (b) Positivity of the normalized Wronskian ratio −W(t; β)/(4|c1,2(β)| sin3 t) across
t ∈(0, π) for β ∈{1, 2, 3, 5, 8}.
Table 1:
Standalone Lean 4.36.0 theorem and certificate inventory.
Axiom abbreviations:
PCQ = [propext, Classical.choice, Quot.sound], PQ = [propext, Quot.sound].
Ref
Lean Declaration
Scope
Axioms
1.1
weighted_turan_exact_factorization
Cleared ∆m identity (∀m, u, x)
PCQ
1.2
amos_calibration_implies_turan_step
P > (2m + 1)c ⇒S > 3c ∧∆m > 0
PCQ
1.3
amos_root_calibration_identity
s2 = a2 + x2, u < U ⇒P > 2a/x
PCQ
1.4
weight_calibration_uniqueness
α = 1 boundary & S-factor rigidity
PCQ
1.5
determinant_ordering_from_phi_chain
φk < φk+1 ⇒cm,n < 0 (∀m < n)
PCQ
2.1
wronskian_exact_antisymmetrization
Exact bilinear WN identity (∀N)
PCQ
2.2
positive_tent_chebyshev_identity
ck > 0, ∆2 telescoping, sharp 1
6 sum
PCQ
3.1
fa_regrouping_and_triple_zero_telescoping
Exact F ′
A(π) & −F ′′′
A (π) regrouping
PCQ
3.2
positive_integral_kernel_cancellation_identity
Pointwise positive I2I1 kernel cancellation
PCQ
4.1
bessel_series_termwise_ratio_bound
(k + 2)(k + 1 + h)! ≤(k + 2 + h)! & product
PQ
4.2
c12_exact_factorization_and_lower_bound
|c1,2| factorization & β ≤2 margin 3/4
PCQ
C1
cert_tent_chebyshev_benchmarks
Concrete tent benchmark sums (decide)
None (0)
C2
cert_bessel_factorial_and_margin
Concrete factorial & margin check (decide)
None (0)
C3
cert_turan_step_rational_witness
Rational Turán witness (1, 1/3, 2) (decide)
None (0)
6.2
Zero-Float Rational Interval Certification and 24/24 Red-Team Audit
All numerical bounds, Bessel evaluations, positive-integral cross-checks, and adversarial tests
run in Python 3 standard-library code (script verify_bessel_turan_v3.py) using exclusively
exact fractions.Fraction arithmetic and integer math.isqrt with outward relative-mantissa
interval rounding. A built-in self-AST auditor confirms ZERO_FLOAT_AST_CLEAN (0 float literals,
0 float() casts, 0 floating transcendental imports). Key certified outputs (Tables 2–3) include:
• Suite A (Theorem 1): 96 unit steps (m ∈{1, . . . , 12}, β ∈{1/5, 1/2, 1, 2, 3, 5, 8, 10}) and
all 528 pairwise determinants cm,n(β) < 0 certified strictly with outward-floored lower
bounds min(Pm −(2m + 1)/β) ≥0.0165208490, min(Sm −3/β) ≥1.2419167997, and
min(φm+1 −φm) ≥0.1169933430.
• Suite B (Theorem 2): All 66 pairs 1 ≤m < n ≤12 and 330 exact rational Chebyshev
evaluations verified with zero discrepancy, plus exact rational diff 0 for W10 antisymmetriza-
tion and FA telescoping.
• Suite C (Theorem 3): Continuum elementary dominance Relem(β) < 1 certified on
(0, 11/5] and exact-Bessel dominance Rexact(β) < 1 certified at the benchmark grid through
β = 3 (Table 2).
11


• Suite D (Theorem 4): Strictly positive certified enclosures for −F ′
B(π), −F ′′′
A (π), and
C3(β) across all 8 values β ∈[0.2, 10], matching pure-rational quadrature of the posi-
tive integrals (17)–(18) with outward-ceiled maximum relative discrepancy ≤10−12, plus
72/72 certified W(t; β) < 0 points spanning t ∈{π/6, π/3, π/2, 2π/3, 5π/6} and π −ε
(ε ∈{0.05, 0.1, 0.2, 0.4}) (Table 3).
• Suite E (Adversarial Red Team): 24/24 live mathematical mutations (violated Amos
bound, miscalibrated α ∈{0, 2}, corrupted tent weights or constants, flipped Wronskian or
determinant signs, broken Bessel recurrence, over-threshold β = 5/2 elementary claim, and
wrong integral prefactors) deterministically caught and rejected.
Table 2: Certified Tent–Chebyshev dominance ratios (Theorem 3, zero-float rational arithmetic;
directed outward rounding to 10 decimal digits: ceiling for upper bounds, floor/ceiling for
intervals).
β
Elementary Upper Bound Relem(β)
Exact Bessel Enclosure Rexact(β)
Global W(t) < 0 Certified
1/2
0.0008695701
[0.0008422923, 0.0008422924]
Yes (continuum)
1
0.0142827689
[0.0124561417, 0.0124561418]
Yes (continuum)
3/2
0.0811503585
[0.0569095171, 0.0569095172]
Yes (continuum)
2
0.3567369639
[0.1618603513, 0.1618603514]
Yes (continuum)
11/5
0.6692681922
—
Yes (continuum)
5/2
> 1
[0.3584888930, 0.3584888931]
Yes (exact Bessel)
3
> 1
[0.6822777852, 0.6822777853]
Yes (exact Bessel)
Table 3: Certified π-boundary derivatives, leading cubic coeﬀicient C3(β), and W(π−0.1; β) < 0
upper bounds (Theorem 4; directed outward rounding: floor for (lo), ceiling for (hi) and errors).
β
−F ′
B(π) (lo)
−F ′′′
A (π) (lo)
C3(β) (lo)
W(π −0.1; β) (hi)
Quad. Rel. Err.
1/5
0.9999751659
0.0149499595
0.0099663921
−0.0000099166
≤10−12
1/2
0.9990629896
0.0917884533
0.0611349644
−0.0000608302
≤10−12
1
0.9867073565
0.3434981704
0.2259547811
−0.0002248413
≤10−12
2
0.8620891423
1.0264455001
0.5899250139
−0.0005874247
≤10−12
3
0.6144103759
1.3979048029
0.5725914770
−0.0005713304
≤10−12
5
0.1917471476
0.9143544320
0.1168832361
−0.0001177236
≤10−12
8
0.0176203810
0.1553990653
0.0018254604
−0.0000018917
≤10−12
10
0.0029079971
0.0337040972
0.0000653409
−0.0000000696
≤10−12
7
Reproducibility, Provenance, and Governance
All Lean 4 proofs, the zero-float verifier, automated pytest suite (4/4 passing), and figure
scripts are publicly archived under the MIT License at https://github.com/lluiseriksson/
bessel-turan-wronskian-v3 (release v1.0.0). The canonical verification JSON artifact in
results/ carries deterministic fingerprint
master_sha256 = a18fc004e0f5a9ee05028fd882420e06ea551f8402c23dbd4546be99f2a45b51.
The manuscript is licensed under CC-BY-4.0, metadata under CC0-1.0, and software and for-
malization under MIT. Automated verification and typesetting assistance were performed with
Google Antigravity under AIRR-FOUNDER-1.0 provenance rules; all theorems, proofs, and claims
were audited independently by Lean 4.36.0 and zero-float rational certificates.
12


References
[1] D. E. Amos, Computation of modified Bessel functions and their ratios, Math. Comp. 28
(1974), no. 125, 239–251.
[2] J. Segura, Bounds for ratios of modified Bessel functions and associated Turán-type inequal-
ities, J. Math. Anal. Appl. 374 (2011), no. 2, 516–528.
[3] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, Cambridge, 1944.
[4] NIST Digital Library of Mathematical Functions, https://dlmf.nist.gov/10.23, Release
1.2.0 (2024).
13
