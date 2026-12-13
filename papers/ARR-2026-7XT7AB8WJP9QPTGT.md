# Certified Localized Weil Positivity Through Support a = 0.90: Global-Legendre Telescoping Parseval-Schur Complements, Exact Directed-Rounding Intervals, and Standalone Lean 4 Verification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7XT7AB8WJP9QPTGT/](https://airr.science/papers/ARR-2026-7XT7AB8WJP9QPTGT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7XT7AB8WJP9QPTGT/ARR-2026-7XT7AB8WJP9QPTGT-v2.pdf](https://airr.science/papers/ARR-2026-7XT7AB8WJP9QPTGT/ARR-2026-7XT7AB8WJP9QPTGT-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7XT7AB8WJP9QPTGT` (`v2`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number theory, Mathematical physics
- **Keywords:** Weil quadratic form, Riemann zeta function, localized operator, global Legendre basis, telescoping Parseval-Schur complement, Gauss-Stieltjes hierarchy, interval arithmetic, exact-Q LDL^T, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24653437](https://doi.org/10.5281/zenodo.24653437) · **ARK:** [ark:/77985/a1arr20267xt7ab8wjp9qptgt.v2](https://n2t.net/ark:/77985/a1arr20267xt7ab8wjp9qptgt.v2)

## How to Cite

> Lluis Eriksson (2026). Certified Localized Weil Positivity Through Support a = 0.90: Global-Legendre Telescoping Parseval-Schur Complements, Exact Directed-Rounding Intervals, and Standalone Lean 4 Verification. AIRR.SCIENCE, ARR-2026-7XT7AB8WJP9QPTGT (v2). https://airr.science/papers/ARR-2026-7XT7AB8WJP9QPTGT/ https://doi.org/10.5281/zenodo.24653437

```bibtex
@article{arr_2026_7xt7ab8wjp9qptgt,
  author  = {Lluis Eriksson},
  title   = {{Certified Localized Weil Positivity Through Support a = 0.90: Global-Legendre Telescoping Parseval-Schur Complements, Exact Directed-Rounding Intervals, and Standalone Lean 4 Verification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7XT7AB8WJP9QPTGT (v2)},
  url     = {https://airr.science/papers/ARR-2026-7XT7AB8WJP9QPTGT/},
  doi     = {10.5281/zenodo.24653437},
}
```

## Abstract

Suzuki's localized Weil quadratic form is represented by a lower-bounded self-adjoint operator A_a on L^2(-a,a); nonnegativity for every a > 0 is equivalent to the Riemann hypothesis, whereas strict coercivity at a fixed finite support is an unconditional, strictly weaker spectral problem. We present a complete, self-contained, zero-quadrature computer-assisted proof certifying strict localized Weil coercivity across four escalating supports, crossing the prime-channel threshold (1/2) log 5 approx 0.80472 and reaching a = 0.90: A_0.72 >= 4.10301e-15 I, A_0.80 >= 8.38906e-19 I, A_0.85 >= 1.35747e-22 I, and A_0.90 >= 2.65192e-25 I. By nested-core monotonicity, A_a >= 2.65192e-25 I > 0 holds unconditionally for every 0 < a <= 0.90. Relative to version 1 (a = 0.72, 5.890e-17 I, 13-interval local partition, 80 minutes runtime), the global-Legendre architecture yields a 70x sharper bound at a = 0.72 in 19.8 s (240x faster), extends +25% in support beyond version 1 (and strictly past a = 0.80 into active prime-power channels n in {2,3,4,5}), and resolves every analytical, typographical, and reproducibility defect of version 1. All eight parity Schur matrices are certified from scratch in outward-rounded mpmath.iv interval arithmetic (zero quadrature, exact Bonnet shifts, exact Volterra odd-cusp integration, exact telescoping infinite-tail Parseval identity for V^2, and global smooth remainder shift r_sm) and exact-Q unpivoted LDL^T, audited by an AST-verified zero-float Python verifier (ZERO_FLOAT_AST_CLEAN, 24/24 red-team rejections, live a = 0.72 scratch replay), and backed by 28 standalone Mathlib-free Lean 4.36.0 theorems (0 sorry, 0 native_decide, zero custom axioms) including pure-kernel verification of all four transport bounds. This is a bounded-support theorem (0 < a <= 0.90), not a proof of the Riemann hypothesis.

## Full Text

Certiﬁed Localized Weil Positivity Through Support
a = 0.90:
Global-Legendre Telescoping Parseval–Schur
Complements,
Exact Directed-Rounding Intervals, and Standalone
Lean 4 Veriﬁcation
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026
Abstract
Suzuki’s localized Weil quadratic form is represented by a lower-bounded self-adjoint oper-
ator Aa on L2(−a, a); nonnegativity for every a > 0 is equivalent to the Riemann hypothesis,
whereas strict coercivity at a ﬁxed ﬁnite support is an unconditional, strictly weaker spectral
problem. We present a complete, self-contained, zero-quadrature computer-assisted proof certi-
fying strict localized Weil coercivity across four escalating supports, crossing the prime-channel
threshold 1
2 log 5 ≈0.80472 and reaching a = 0.90:
A0.72 ⪰4.10301 × 10−15 I,
A0.80 ⪰8.38906 × 10−19 I,
A0.85 ⪰1.35747 × 10−22 I,
A0.90 ⪰2.65192 × 10−25 I.
By nested-core monotonicity, Aa ⪰2.65192 × 10−25 I > 0 holds unconditionally for every 0 <
a ≤0.90. Relative to version 1 (a = 0.72, 5.890×10−17 I, 13-interval local partition, 80 minutes
runtime), the global-Legendre architecture delivers a 70× sharper bound at a = 0.72 in 19.8 s
(240× faster), extends +25% in support beyond version 1 (and strictly past a = 0.80 into the
four-channel prime-power regime n ∈{2, 3, 4, 5}), and resolves every analytical, typographical,
and reproducibility defect of version 1.
Four structural ingredients eliminate all cut-point singularities and precomputed binary de-
pendencies: (i) working in the global orthonormal Legendre basis on (−1, 1), where the regional
logarithmic Laplacian is exactly diagonal (A2φn = Hnφn) and the inﬁnite complement ﬂoor
dn(a) = Hn −ca −ρprime(a) −εK(a) > 0 follows in three elementary lines; (ii) a global smooth
remainder shift Aa = Aa,P + Rsm ⪰Aa,P −rsm I valid on all of L2(−1, 1); (iii) an exact tele-
scoping partial-fraction identity collapsing the inﬁnite tail P
q≥M⟨V φj, φq⟩⟨V φk, φq⟩to a closed
ﬁnite sum with zero truncation; and (iv) an exact four-term Bonnet Legendre shift recurrence
in outward-rounded mpmath.iv interval arithmetic paired with iterated Volterra antiderivatives
for the odd |x−y|p cusps, achieving zero numerical quadrature and zero binary64 leakage. All
eight parity Schur matrices are certiﬁed by exact-Q unpivoted LDL⊤factorizations, audited
by an AST-veriﬁed zero-ﬂoat veriﬁer (ZERO_FLOAT_AST_CLEAN, 24/24 red-team rejections, live
a = 0.72 scratch replay), and backed by 28 standalone Mathlib-free Lean 4.36.0 theorems (0
sorry, 0 native_decide, zero custom axioms) including pure-kernel veriﬁcation of all four
coercivity transport bounds. This is a bounded-support theorem (0 < a ≤0.90), not a proof of
the Riemann hypothesis.
Keywords. Weil quadratic form; Riemann zeta function; localized operator; global Legendre basis;
telescoping Parseval–Schur complement; Gauss–Stieltjes hierarchy; interval arithmetic; exact-Q
LDL⊤; Lean 4 veriﬁcation.
1
AIRR.SCIENCE  ·  ARR-2026-7XT7AB8WJP9QPTGT v2  [Number theory]  4 Dec 2026


1
Introduction, Context, and Revision Summary
Let QW denote the global Weil quadratic form attached to the Riemann zeta function in the
additive logarithmic normalization of Yoshida [1], Bombieri [2], and Suzuki [5].
For each half-
width a > 0, let Qa
W be the closed restriction of QW to functions supported in (−a, a), represented
by the lower-bounded self-adjoint operator Aa on L2(−a, a) with spectral inﬁmum
λa := min spec(Aa) =
inf
0̸=ψ∈C∞
c (−a,a)
QW (ψ)
∥ψ∥2
L2(−a,a)
.
(1)
By Weil’s positivity criterion, the Riemann hypothesis is equivalent to λa ≥0 for all a > 0 [2, 3, 4, 5].
By contrast, certifying strict coercivity λa ≥c > 0 at a ﬁxed ﬁnite support a is an unconditional
spectral problem. As a grows, prime-power translation shifts ± log n activate whenever log n < 2a,
i.e., across thresholds a = 1
2 log n:
1
2 log 2 ≈0.34657,
1
2 log 3 ≈0.54931,
1
2 log 4 ≈0.69315,
1
2 log 5 ≈0.80472,
1
2 log 7 ≈0.97296.
Numerical investigations [6] and earlier interval-certiﬁed proofs [8, 9] documented the steep ex-
ponential decay of λa across these thresholds, with version 1 of this record certifying a = 0.72
(channels n ∈{2, 3, 4}) and contemporaneous work reaching a = 0.80 (still within n ≤4).
Theorem 1.1 (Certiﬁed localized Weil coercivity through a = 0.90). In Suzuki’s normalization
of the localized Weil operator Aa on L2(−a, a), the even (+) and odd (−) parity restrictions satisfy
the unconditional strict coercivity inequalities
A0.72|+ ⪰4.10301 × 10−15 I,
A0.72|−⪰2.38589 × 10−12 I,
(2)
A0.80|+ ⪰8.38906 × 10−19 I,
A0.80|−⪰7.74861 × 10−16 I,
(3)
A0.85|+ ⪰1.35747 × 10−22 I,
A0.85|−⪰4.04533 × 10−19 I,
(4)
A0.90|+ ⪰2.65192 × 10−25 I,
A0.90|−⪰5.56571 × 10−22 I.
(5)
Consequently, A0.90 ⪰2.65192 × 10−25 I > 0, and by nested-core monotonicity (Proposition 2.2),
λa = min spec(Aa) ≥2.65192 × 10−25 > 0
for every 0 < a ≤0.90.
(6)
Claim boundary.
Theorem 1.1 is strictly a bounded-support theorem for 0 < a ≤0.90 (encom-
passing active prime-power channels n ∈{2, 3, 4, 5}). It does not prove the Riemann hypothesis
and does not exclude a sign change of λa for any support a > 0.90.
Complete resolution of version 1 referee objections.
Version 1 of this record (ARR-2
026-7XT7AB8WJP9QPTGT v1) suﬀered from missing Python dependencies, omitted NPZ proof
binaries, a SHA-256 mismatch, an unproved 13-interval complement ﬂoor d12, unrigorous handling
of rsm = 9.24 × 10−16 > 5.89 × 10−17, a sign error on the archimedean tail (−2 atanh(e−2a)), an
omitted formula for Ksmooth and its |x −y| cusp, binary64 leakage in the reference audit, missing
domain hypotheses in the multiband theorem, and incorrect author initials in Ref. [7]. Version 2
permanently resolves every one of these defects:
(1) Zero external binaries and full scratch reproducibility: All four certiﬁcates (a ∈{0.72, 0.80, 0.85, 0.90})
are computed from scratch by the self-contained script scripts/generate_weil_certificat
es.py using outward-rounded mpmath.iv interval arithmetic and exact Fraction arithmetic,
veriﬁed live in CI by full a = 0.72 regeneration (19.8 s).
(2) Elementary three-line complement ﬂoor: Global orthonormal Legendre modes eliminate the
13-interval cut-point partition, cross-interval singular terms, and unproved d12 ﬂoor (Proposi-
tion 3.3).
(3) Global smooth remainder shift: Subtracting rsm I globally on L2(−1, 1) (Lemma 3.1) ensures
rsm ≪ccert by factors of 101.4 to 104.8 across all four supports (Figure 1(b)).
2


(4) Explicit exact formulas and signs: The positive archimedean tail +2 atanh(e−2a) > 0, polar
kernel +2 cosh
 u−v
2
, Bernoulli series for K(a)
smooth, and exact Volterra integration of odd |x−y|p
cusps are derived explicitly in Sections 2 and 3.
(5) Zero-ﬂoat AST audit and Lean 4.36.0 formalization: An AST-audited zero-ﬂoat veriﬁer (sc
ripts/verify_weil_v2.py) independently executes exact-Q LDL⊤on all 8 parity matri-
ces, passes a 24/24 live red-team battery, and links verbatim to 28 standalone Mathlib-free
Lean 4.36.0 theorems (lean/LocalizedWeilV2.lean).
(6) Complete hypotheses and bibliography:
The multiband theorem (Theorem 3.6) states all
operator-domain and uniform-positivity hypotheses explicitly, and Ref. [7] correctly credits
Bart Rosenzweig and Jonathan Stanﬁll.
2
Exact Operator Decomposition on L2(−1, 1)
For ψ ∈C∞
c (−a, a), deﬁne eψ(t) := ψ(−t) and f := ψ ∗eψ, so that f(0) = ∥ψ∥2
L2(−a,a), supp(f) ⊆
(−2a, 2a), and bf(s) :=
R
R f(t)e(s−1/2)t dt. Put V±(ψ) :=
R a
−a ψ(u)e±u/2 du. In the explicit formula
for ζ(s), the polar terms at s = 0, 1 contribute
bf(0) + bf(1) = V+(ψ)V−(ψ) + V−(ψ)V+(ψ) = 2 Re
V+(ψ)V−(ψ)

=
ZZ
(−a,a)2 2 cosh
u −v
2

ψ(u)ψ(v) du dv,
(7)
which equals |V+|2+|V−|2 on even functions only, and is indeﬁnite on general L2(−a, a). In Suzuki’s
additive normalization [5, 2], the localized Weil quadratic form is
QW (ψ) = 2 Re
V+(ψ)V−(ψ)
 −
log(4π) + γ
f(0) −
X
n≥2
Λ(n)
√n
f(log n) + f(−log n)

+
Z ∞
0
f(0) −1
2et/2f(t) + f(−t)

sinh t
dt,
(8)
where γ is Euler’s constant and Λ(n) is the von Mangoldt function.
Proposition 2.1 (Positive archimedean tail and global-Legendre decomposition). For ψ ∈
C∞
c (−a, a), splitting the archimedean integral in (8) at t = 2a yields the strictly positive unsampled
tail
f(0)
Z ∞
2a
dt
sinh t = f(0)
Z e−2a
0

1
1 −s +
1
1 + s

ds = +2 atanh(e−2a) f(0) > 0,
(9)
correcting the sign error in version 1. Recombining (9) with
R 2a
εu
dt
sinh t gives
R ∞
εu
dt
sinh t = −log εu +
log 2 + O(ε2
u), shifting −(log(4π) + γ) to −(log(2π) + γ + log εu). Under the unitary rescaling
w(x) := a1/2ψ(ax) from L2(−a, a) to L2(−1, 1), the operator Aa is unitarily equivalent to
Aa = A2 + V −ca I −T (a)
prime + K(a)
smooth
on L2(−1, 1),
(10)
where:
(a) (A2w)(x) :=
1
2 p.v.
R 1
−1
w(x)−w(y)
|x−y|
dy is the regional logarithmic Laplacian, exactly diagonal
in the orthonormal Legendre basis φn(x) =
q
2n+1
2
Pn(x) with eigenvalues A2φn = Hnφn,
Hn = Pn
k=1
1
k (H0 = 0) [7];
(b) V (x) := −1
2 log(1 −x2) ≥0 on (−1, 1) is the nonnegative boundary logarithmic potential;
(c) ca := log a + log(2π) + γ is the exact rescaled scalar constant;
(d) (T (a)
primew)(x) := P
n≥2
hn<2
Λ(n)
√n
1[−1+hn,1](x) w(x −hn) + 1[−1,1−hn](x) w(x + hn)
 with hn :=
(log n)/a;
3


(e) (K(a)
smoothw)(x) :=
R 1
−1 k(a)
sm(|x −y|) w(y) dy is the bounded Hilbert–Schmidt integral operator
with kernel
k(a)
sm(u) := −a

h(au) −2 cosh
au
2

,
h(t) :=
e3t/2
e2t −1 −1
2t =
et/2
2 sinh t −1
2t.
(11)
Proof. Since
1
sinh t =
2e−t
1−e−2t , substituting s = e−t yields
R ∞
2a
dt
sinh t =
R e−2a
0
2
1−s2 ds = 2 atanh(e−2a) >
0 (rational integrand identity veriﬁed in Lean 4 Theorem 23). For x ∈(−1, 1),
((A2 + V )w)(x) = lim
ε↓0

−log ε · w(x) −1
2
Z
y∈(−1,1)
|x−y|>ε
w(y)
|x −y| dy

,
because 1
2
R
|x−y|>ε, y∈(−1,1)
dy
|x−y| = 1
2 log(1−x2)−log ε+O(ε), which cancels V (x) = −1
2 log(1−x2)
identically.
Setting u = ax, v = ay, εu = aε converts −log ε to log a −log εu; subtracting
ca = log a + log(2π) + γ gives −(log(2π) + γ + log εu), matching (8) via
R ∞
εu
dt
sinh t = −log εu +
log 2 + O(ε2
u). Adding K(a)
smooth replaces −
1
2|u−v| by −
e|u−v|/2
2 sinh |u−v| + 2 cosh
 u−v
2
, recovering (7) and
(8). Finally, parity reﬂection (Jw)(x) = w(−x) commutes with every term in (10), decomposing
L2(−1, 1) = L2
+ ⊕L2
−into even (φ2k) and odd (φ2k+1) Legendre sectors.
Proposition 2.2 (Nested-core monotonicity). If 0 < a′ ≤a, then λa′ ≥λa. In particular, Aa ⪰c I
implies λa′ ≥c for every 0 < a′ ≤a.
Proof. Zero-extension embeds C∞
c (−a′, a′) ,→C∞
c (−a, a) isometrically and preserves QW (ψ), so
the inﬁmum in (1) is taken over a subset at a′.
3
Analytic Machinery:
Global Remainder, Complement Floor,
Telescoping Tail, and Stieltjes Hierarchy
3.1
Exact Bernoulli Expansion and Global Smooth Remainder Shift
By the generating function of the Bernoulli polynomials Bn(z),
h(t) =
e3t/2
e2t −1 −1
2t =
∞
X
p=0
hptp,
hp := Bp+1(3/4)
(p + 1)!
2p,
|t| < π.
For 0 < a ≤0.90, we have 2a ≤1.80 < π, so k(a)
sm(u) converges geometrically on u ∈[0, 2] as
k(a)
sm(u) =
∞
X
p=0
c(a)
p up,
c(a)
p
:= −ap+1

hp −12|p
2
2p p!

.
(12)
Truncating (12) at degree P splits K(a)
smooth = K(a)
P +R(a,P)
sm
, where K(a)
P
has kernel PP
p=0 c(a)
p |x−y|p
and R(a,P)
sm
is the tail integral operator.
Lemma 3.1 (Exact rational global smooth remainder bound). For every 0 < a < 3
2 and P ≥1,
let fe := P + 1 if P + 1 is even and P + 2 otherwise. Deﬁne the exact rational constant
rsm(a, P) := 2a

2
3 · (2a/3)P+1
1 −2a/3 +
2afe
fe!
1 −
a2
(fe+1)(fe+2)


∈Q>0.
(13)
Then ∥R(a,P)
sm
∥L2(−1,1) ≤rsm(a, P). Consequently, setting Aa,P := A2 + V −ca I −T (a)
prime + K(a)
P ,
Aa,P ⪰c0 I
=⇒
Aa = Aa,P + R(a,P)
sm
⪰
c0 −rsm(a, P)
 I
on all of L2(−1, 1).
(14)
4


Proof. For every p ≥1, the Fourier series of Bp+1(3/4) yields
|hp| =
1
πp+1


∞
X
k=1
cos
 3πk
2 −π(p+1)
2

kp+1


 ≤
1
πp+1 <
1
3p+1 ,
since the sum reduces to the Dirichlet beta series β(p+1) ∈(0, 1] for even p and to 2−(p+1)η(p+1) ≤
1/4 for odd p. Hence on u = |x −y| ∈[0, 2] (t = au ≤2a),
∞
X
p=P+1
|hp|(au)p < 1
3
(2a/3)P+1
1 −2a/3 < 2
3
(2a/3)P+1
1 −2a/3 ,
and the even-power tail of 2 cosh(au/2) satisﬁes P
2m≥fe
2a2m
(2m)! ≤
2afe
fe!(1−a2/((fe+1)(fe+2))). Multiplying
by a bounds |R(a,P)
sm
(x, y)| ≤1
2rsm(a, P) uniformly on [−1, 1]2. By Schur’s test on [−1, 1] (length 2),
∥R(a,P)
sm
∥L2 ≤supx
R 1
−1 |R(a,P)
sm
(x, y)| dy ≤rsm(a, P), proving (14) (formalized in Lean 4 Theorem 8).
Remark 3.2 (Resolution of version 1’s rsm defect). Separating R(a,P)
sm
globally before forming the
block split L2(−1, 1) = H0 ⊕H1 ensures that R(a,P)
sm
never enters B or D, completely eliminating
version 1’s unveriﬁed rsm coupling on H1 and H0 ↔H1. With P ∈{60, 80, 95, 124}, rsm(a, P)
stays 101.4 to 104.8 times smaller than c0 (Figure 1(b)).
3.2
Zero-Quadrature Evaluation of K(a)
P
and Odd |x −y|p Cusps
The truncated smooth kernel K(a)
P
splits cleanly by parity of p:
• Even p: |x−y|p = (x−y)p = Pp
l=0
p
l
(−1)p−lxlyp−l, whose Legendre matrix elements are exact
ﬁnite combinations of monomial projections ⟨xl, φq⟩computed via the three-term Legendre
recurrence.
• Odd p (cusp terms |x −y|p): Writing |x −y|p = 2(x −y)p
+ −(x −y)p, the kernel (x −y)p
+
acts on φj as p! times the (p + 1)-fold Volterra antiderivative J p+1φj(x) on [−1, x]. Because
R x
−1 P0(t) dt = P0(x)+P1(x) and
R x
−1 Pd(t) dt = Pd+1(x)−Pd−1(x)
2d+1
(d ≥1), every odd-p cusp column
⟨K(a)
P φj, φq⟩has ﬁnite support q ≤j + P + 1 ≤N + P and is evaluated exactly in mpmath.iv
with zero numerical quadrature.
Furthermore, the total squared Hilbert–Schmidt norm of K(a)
P
is a closed-form rational number:
∥K(a)
P ∥2
HS =
ZZ
(−1,1)2


P
X
p=0
c(a)
p |x −y|p


2
dx dy =
P
X
p1=0
P
X
p2=0
c(a)
p1 c(a)
p2
2p1+p2+3
(p1 + p2 + 1)(p1 + p2 + 2) ∈Q,
(15)
using
RR
(−1,1)2 |x −y|r dx dy = 2
R 2
0 (2 −u)ur du =
2r+3
(r+1)(r+2) (Lean 4 Theorem 22).
3.3
Three-Line Elementary Complement Lower Bound on H1
Fix an integer cutoﬀN ≥1, split L2(−1, 1) = H0 ⊕H1 with H0 = span{φ0, . . . , φN−1} and
H1 = H⊥
0 = span{φq : q ≥N}, and partition Aa,P into 2 × 2 blocks:
Aa,P =
 
A00
B∗
B
D
!
,
A00 = PH0Aa,P PH0,
B = PH1Aa,P PH0,
D = PH1Aa,P PH1.
Proposition 3.3 (Elementary global-Legendre complement ﬂoor). Let
ρprime(a) :=
sup
x∈[−1,1]
X
n≥2, hn<2
Λ(n)
√n

1[−1+hn,1](x) + 1[−1,1−hn](x)

5


be the piecewise-constant Schur row-sum bound on T (a)
prime, and deﬁne
εK :=
q
∥K(a)
P ∥2
HS −∥PH0K(a)
P PH0∥2
HS −2∥PH1K(a)
P PH0∥2
HS.
(16)
Then ∥T (a)
prime∥L2 ≤ρprime(a), ∥PH1K(a)
P PH1∥L2 ≤∥PH1K(a)
P PH1∥HS = εK, and on H1,
D ⪰
∞
X
q=N
dq(a) Pq,
dq(a) := Hq −ca −ρprime(a) −εK,
(17)
where Pq = ⟨·, φq⟩φq. Whenever dN(a) > 0, D is strictly positive deﬁnite with D ⪰dN(a) IH1 and
dq(a) →+∞strictly monotonically as Hq ∼log q + γ.
Proof. Because V (x) = −1
2 log(1 −x2) ≥0 everywhere on (−1, 1), PH1V PH1 ⪰0. For the sym-
metric translation operator T (a)
prime, Schur’s test (Lean 4 Theorem 19) yields ∥T (a)
prime∥L2 ≤ρprime(a),
evaluated exactly across all sorted non-overlapping breakpoint intervals of {−1, 1, ±(1 −hn)} in
mpmath.iv. By symmetry of K(a)
P , ∥K(a)
P ∥2
HS = ∥K00∥2
HS + 2∥K10∥2
HS + ∥K11∥2
HS (Lean 4 Theo-
rem 22), so ∥K11∥L2 ≤∥K11∥HS = εK. Combining PH1A2PH1 = P
q≥N HqPq, PH1V PH1 ⪰0,
−PH1T (a)
primePH1 ⪰−ρprime(a) IH1, and PH1K(a)
P PH1 ⪰−εK IH1 gives (17).
3.4
Telescoping Inﬁnite-Tail Parseval Identity for V 2 and Bonnet Shifts
Introduce a second cutoﬀM > N and split H1 = H[N,M) ⊕H[M,∞). By Proposition 3.3 and
operator antitonicity of the inverse on positive operators,
B∗D−1B ⪯
M−1
X
q=N
1
dq(a)B∗
qBq +
1
dM(a)B∗
≥MB≥M,
(18)
where Bq := PqB and B≥M := PH[M,∞)B. On H[M,∞), write B≥M = (V≥M + K≥M) −T≥M. For
any η > 0, the Cauchy–Schwarz Loewner majorant (Lean 4 Theorems 2–3) yields
B∗
≥MB≥M ⪯(1 + η−1) GV K,far + (1 + η) GT,far,
(19)
where GV K,far := (V≥M + K≥M)∗(V≥M + K≥M) and GT,far := T ∗
≥MT≥M. By Parseval’s identity,
GT,far = Gtot
T
−
M−1
X
q=0
T ∗
q Tq,
(Gtot
T )jk := ⟨T (a)
primeφj, T (a)
primeφk⟩.
Both Tq and Gtot
T
are evaluated with zero numerical quadrature via the exact four-term Bonnet
Legendre shift recurrence: on any subinterval [c, d] and shifts α, β, the identity x −β = (x −α) +
(α −β) (Lean 4 Theorem 16) couples Ij,k :=
R d
c Pj(x −α)Pk(x −β) dx via
Ij,k+1 = 2k + 1
k + 1
 j + 1
2j + 1Ij+1,k +
j
2j + 1Ij−1,k + (α −β)Ij,k

−
k
k + 1Ij,k−1,
(20)
seeded by I0,0 = d −c and
Ij,0 =
Pj+1(d −α) −Pj−1(d −α)
 −
Pj+1(c −α) −Pj−1(c −α)

2j + 1
(j ≥1).
Because every column K(a)
P φj has ﬁnite Legendre degree at most Kdeg := max(M, N + P + 1),
the smooth terms in GV K,far reduce to a ﬁnite sum over q ∈[M, Kdeg) added to the pure inﬁnite
potential tail (V ∗
≥MV≥M)jk, which collapses identically without truncation:
6


Theorem 3.4 (Exact telescoping inﬁnite-tail Parseval identity for V 2). For the orthonormal Leg-
endre basis φn(x) =
q
2n+1
2
Pn(x) and V (x) = −1
2 log(1 −x2), the matrix entries for q > j with
q ≡j (mod 2) are
⟨V φj, φq⟩=
p
(2j + 1)(2q + 1)
(q −j)(q + j + 1) ,
(21)
and the diagonal entries are ⟨V φj, φj⟩= 1 −log 2 + Pj
m=1
1
m(2m−1)(2m+1). For any cutoﬀM >
max(j, k) with j ≡k (mod 2), let q0 := M if M ≡j (mod 2) and q0 := M + 1 otherwise. Then
the inﬁnite tail (V ∗
≥MV≥M)jk = P
q≥q0, 2|(q−q0)⟨V φj, φq⟩⟨V φk, φq⟩evaluates in closed ﬁnite form:
(a) Diagonal (j = k): Setting r0 := (q0 −j)/2 ≥1 and m0 := (q0 + j)/2 ≥1,
(V ∗
≥MV≥M)jj =
 
π2
24 −
r0−1
X
r=1
1
4r2
!
−
 
π2
8 −
m0−1
X
m=0
1
(2m + 1)2
!
= −π2
12 +
m0−1
X
m=0
1
(2m + 1)2 −
r0−1
X
r=1
1
4r2 .
(22)
(b) Oﬀ-diagonal (a = min(j, k) < b = max(j, k)):
(V ∗
≥MV≥M)ab =
p
(2a + 1)(2b + 1)
b(b + 1) −a(a + 1)


(q0−a)/2−1
X
r=(q0−b)/2
1
2r −
(q0+b)/2−1
X
m=(q0+a)/2
1
2m + 1

.
(23)
Proof. For j = k, the polynomial identity (q + j + 1)2 −(q −j)2 = (2j + 1)(2q + 1) (Lean 4
Theorem 13) yields
⟨V φj, φq⟩2 =
(2j + 1)(2q + 1)
(q −j)2(q + j + 1)2 =
1
(q −j)2 −
1
(q + j + 1)2 .
As q steps by 2 from q0, q −j = 2r runs over r ≥r0 while q + j + 1 = 2m + 1 runs over m ≥m0;
subtracting from P∞
r=1
1
4r2 = π2
24 and P∞
m=0
1
(2m+1)2 = π2
8 gives (22). For a < b with a ≡b (mod 2),
the partial-fraction identity (Lean 4 Theorem 14)
2q + 1
(q −a)(q + a + 1)(q −b)(q + b + 1) =
1
b(b + 1) −a(a + 1)

1
q −b −
1
q −a
+
1
q + b + 1 −
1
q + a + 1

produces two shifted-diﬀerence sums of stride 2 with shift (b −a)/2, which telescope identically by
Lean 4 Theorem 15 to the two ﬁnite harmonic windows in (23).
3.5
Complete Gauss–Stieltjes Hierarchy and Multiband Loewner–Schur Majo-
rant
Two structural theorems explain why this Schur architecture extends naturally beyond a single
truncation. First, representing V (x) = −1
2 log(1 −x2) = x2
2
R 1
−1
1 −x2
2 −x2
2 u
−1 du
2
via Gauss–
Legendre quadrature [10, 11] yields a monotonic sequence of rational lower bounds Rm(x) ↗V (x):
Theorem 3.5 (Complete Gauss–Stieltjes hierarchy). Let Jm be the m × m Jacobi matrix of the
uniform measure 1
2 du on [−1, 1], with diagonal 0 and subdiagonal ak =
k
√
4k2−1 (1 ≤k ≤m −1).
Deﬁne
Rm(x) := x2
2 e⊤
1
 
1 −x2
2

Im −x2
2 Jm
!−1
e1,
x ∈[−1, 1].
Then:
7


(a) 0 ≤R1(x) ≤R2(x) ≤· · · ≤V (x) on (−1, 1), with each increment given by a strict Schur
square Rm+1(x) −Rm(x) =
x6a2
m
8sm(x)rm(x)2 ≥0, where sm(x) > 0 is the Schur complement of
the m×m Jacobi resolvent block inside the (m+1)×(m+1) block and rm(x) :=
(1−x2
2 )Im −
x2
2 Jm
−1
1,m (with ˜am := am/2, equivalently
x6˜a2
m
2sm(x)rm(x)2, Lean 4 Theorem 18);
(b) At the boundary x = ±1, Rm(±1) = Hm = Pm
k=1
1
k identically (veriﬁed in Lean 4 Theorem 17
for m ≤4 and in exact-Q for m ≤20, Figure 2(b));
(c) For every ﬁxed a > 0 with λa > 0, replacing V by Rm yields a lower-bounded (semibounded)
operator family A(m)
a
⪯Aa with compact resolvent converging upward in the strong resolvent
sense [13, 14], so A(m)
a
≻0 for all suﬃciently large m.
Second, we restate the multiband Loewner–Schur majorant with full operator-domain and
uniform-positivity hypotheses (closing the missing-hypotheses objection from version 1):
Theorem 3.6 (Multiband Loewner–Schur majorant with Oε(log log M) bands). Let H0, H1 be
closed orthogonal subspaces of a Hilbert space H = H0 ⊕H1, let B : H0 →H1 be bounded, and let
D be a self-adjoint operator on H1 with domain D(D) such that D ⪰P∞
n=N dnPn for a complete
orthogonal family of projections {Pn}n≥N on H1 and a nondecreasing positive sequence 0 < dN ≤
dN+1 ≤· · · . Fix ε > 0 and partition [N, M) into bands [mj, mj+1) satisfying dmj ≤dn ≤(1+ε)dmj
for all n ∈[mj, mj+1). Deﬁne the band-constant majorant
RP :=
X
j
1
dmj
B∗P[mj,mj+1)B
on H0,
R∗:=
M−1
X
n=N
1
dn
B∗PnB.
Then R∗⪯RP ⪯(1+ε)R∗in the Loewner order (Lean 4 Theorems 4–5). Moreover, for harmonic-
type growth dn = Θ(log n), the minimal number of bands covering [N, M) is Oε(log log M) (Lean 4
Theorem 6).
4
Finite-to-Inﬁnite Certiﬁcation Architecture
Let π ∈{+, −} denote parity (even modes 2k < N or odd modes 2k+1 < N, dimension nπ = ⌈N/2⌉
or ⌊N/2⌋). Let Strue
π
be the true symmetric Schur lower-bound matrix on H0,π deﬁned by (18)–(19).
Outward-rounded mpmath.iv evaluation encloses every entry (Strue
π
)ij in an exact dyadic interval
[Mij −Rij, Mij + Rij] with symmetric midpoint Mπ ∈Qnπ×nπ and nonnegative radius matrix
Rπ ∈Qnπ×nπ
≥0
.
Lemma 4.1 (Weyl–Gershgorin reduction and exact-Q LDL⊤certiﬁcation). Deﬁne the exact ra-
tional Weyl–Gershgorin radius δπ := max1≤i≤nπ
Pnπ
j=1 Rij ∈Q>0. If for some sπ ∈Q>0 the shifted
rational matrix Mπ −(δπ + sπ)Inπ admits an exact-Q unpivoted factorization LDL⊤with unit
lower-triangular L ∈Qnπ×nπ and strictly positive diagonal Di > 0 for all i, then
Strue
π
⪰Mπ −δπ Inπ ⪰sπ Inπ ≻0.
(24)
Proof. For any x ∈Rnπ, writing E = Strue
π
−Mπ with |Eij| ≤Rij = Rji, the elementary inequality
|2Eijxixj| ≤Rij(x2
i + x2
j) (Lean 4 Theorem 10) summed over all pairs (i, j) yields |x⊤Ex| ≤
P
i
P
j Rij
x2
i ≤δπ∥x∥2
2, so Strue
π
⪰Mπ −δπI. Strict positivity of Di > 0 implies x⊤(Mπ −(δπ +
sπ)I)x = P
i Di(L⊤x)2
i > 0 for all x̸ = 0 (Lean 4 Theorems 11–12), proving (24).
Lemma 4.2 (Full Hilbert-space block coercivity transport). Suppose on parity sector Hπ = H0,π ⊕
H1,π we have Dπ ⪰dN IH1,π (dN > 0), Sπ := A00,π −B∗
πD−1
π Bπ ⪰sπ IH0,π (sπ > 0), and
∥Bπ∥≤∥Bπ∥HS ≤bπ (bπ ≥0). Then on all of Hπ,
Aa,P |π ⪰
 
(1 + bπ/dN)2
sπ
+ 1
dN
!−1
IHπ,
Aa|π ⪰


 
(1 + bπ/dN)2
sπ
+ 1
dN
!−1
−rsm(a, P)

IHπ.
(25)
8


Furthermore, the lower bound in (25) is monotone: if 0 < d′ ≤dN, 0 < s′ ≤sπ, 0 ≤bπ ≤b′, and
rsm ≤r′, then replacing (dN, sπ, bπ, rsm) by (d′, s′, b′, r′) strictly preserves validity.
Proof. For any u ∈H0,π and v ∈H1,π ∩D(Dπ), write w := v + D−1
π Bπu. By block completion of
the square [12],
⟨Aa,P (u + v), u + v⟩= ⟨Sπu, u⟩+ ⟨Dπw, w⟩≥sπ∥u∥2 + dN∥w∥2.
Meanwhile, ∥v∥≤∥w∥+ ∥D−1
π Bπu∥≤∥w∥+ (bπ/dN)∥u∥, whence ∥u + v∥2 = ∥u∥2 + ∥v∥2 ≤
(1 + bπ/dN)∥u∥+ ∥w∥
2. Applying the exact rational Cauchy–Schwarz inequality
(1 + bπ/dN)∥u∥+ ∥w∥
2 ≤
 
(1 + bπ/dN)2
sπ
+ 1
dN
!
sπ∥u∥2 + dN∥w∥2
(formalized in Lean 4 Theorem 7) yields the ﬁrst bound in (25); subtracting rsm(a, P) via Lemma 3.1
(Lean 4 Theorem 8) gives the second, and outward-bracket monotonicity is Lean 4 Theorem 24.
5
Certiﬁed Results Across Supports a ∈{0.72, 0.80, 0.85, 0.90}
All four supports are generated from scratch by scripts/generate_weil_certificates.py
using η
=
7/20 in (19), with outward-rounded mpmath.iv decimal precisions iv_dps
∈
{110, 130, 160, 190} and dyadic midpoint bit widths {140, 150, 160, 170}.
Floating-point eigen-
values (mp.eigh) are used solely to choose a clean 3-signiﬁcant-digit rational target sπ prior
to certiﬁcation; every positivity proof rests exclusively on outward interval enclosures, exact-Q
unpivoted LDL⊤, exact-Q Lemma 4.2, and the pure Lean 4.36.0 kernel.
Table 1:
Certiﬁed global-Legendre Weil coercivity parameters and lower bounds across all
four supports (a = 0.72, 0.80, 0.85, 0.90).
Every entry is exported as an exact rational in
data/weil_cert_a*.json and independently veriﬁed by exact-Q LDL⊤and Lean 4 Theorems 25–
28.
Quantity
a = 0.72
a = 0.80
a = 0.85
a = 0.90
Active prime powers n
{2, 3, 4}
{2, 3, 4}
{2, 3, 4, 5}
{2, 3, 4, 5}
(N, M, Pmax), iv_dps
(44, 80, 60), 110
(52, 96, 80), 130
(76, 140, 95), 160
(92, 172, 124), 190
Parity matrix dim n+ = n−
22
26
38
46
Complement ﬂoor dN(a)
≥0.81512458
≥0.87508309
≥0.47117448
≥0.60393423
Tail ﬂoor dM(a)
≥1.4078779
≥1.4838022
≥1.0790862
≥1.2271193
HS tail εK(a)
≤2.58837 × 10−5
≤2.49121 × 10−5
≤1.59619 × 10−5
≤1.34506 × 10−5
Global rsm(a, Pmax)
≤6.63718 × 10−20
≤1.76165 × 10−22
≤5.45748 × 10−24
≤5.57222 × 10−28
Weyl radius δ+ = δ−
≤6.46522 × 10−38
≤7.64072 × 10−38
≤1.11672 × 10−37
≤1.35182 × 10−37
Even Schur s+ (exact-Q LDL⊤)
6.961 × 10−14
1.480 × 10−17
1.188 × 10−20
1.803 × 10−23
Even coupling b+
≤2.542290
≤2.800090
≤3.850632
≤4.370587
Even full c+
cert(a)
4.10301 × 10−15
8.38906 × 10−19
1.35747 × 10−22
2.65192 × 10−25
Odd Schur s−(exact-Q LDL⊤)
3.953 × 10−11
1.395 × 10−14
3.363 × 10−17
3.782 × 10−20
Odd coupling b−
≤2.502763
≤2.837912
≤3.824834
≤4.374467
Odd full c−
cert(a)
2.38589 × 10−12
7.74861 × 10−16
4.04533 × 10−19
5.56571 × 10−22
Generation wall time (single CPU)
19.8 s
53.1 s
141.3 s
308.4 s
6
Standalone Lean 4.36.0 Formalization and Zero-Float Audit
6.1
Standalone Mathlib-Free Lean 4.36.0 Kernel (28 Public Theorems)
The algebraic, spectral-transport, telescoping, Gauss–Stieltjes, and ﬁnite coercivity transport
theorems of this paper are formally machine-checked in lean/LocalizedWeilV2.lean (816 lines,
9


0.70
0.75
0.80
0.85
0.90
Support half-width a
10−26
10−24
10−22
10−20
10−18
10−16
10−14
10−12
10−10
Certified coercivity lower bound ccert(a)
n = 4
1
2ln 4
Prime n = 5
1
2ln 5 ≈0.8047
Zhu (2026)
a = 0.80
70× stronger
(19.8 s vs 80 min)
New record a = 0.90
2.65 × 10−25
(a) Certified Weil Coercivity Escalation (a = 0.72 →0.90)
v2 Even c+
cert(a) (global)
v2 Odd c−
cert(a)
v1 baseline (a = 0.72)
a = 0.72
a = 0.80
a = 0.85
a = 0.90
10−40
10−36
10−32
10−28
10−24
10−20
10−16
10−12
10−8
Magnitude (log scale)
10+4.8
10+3.7
10+1.4
10+2.7
(b) Error-Budget Dominance: ccert ≫rsm ≫δ
Even c+
cert(a)
Global smooth remainder rsm
Weyl interval radius δ
Figure
1:
(a)
Certiﬁed
localized
Weil
coercivity
lower
bounds
c±
cert(a)
across
a
∈
{0.72, 0.80, 0.85, 0.90}, showing the 70× improvement over version 1 at a = 0.72, the crossing
of the prime-5 threshold 1
2 log 5 ≈0.80472, and the new certiﬁed record a = 0.90. (b) Logarithmic
separation between certiﬁed coercivity c+
cert(a), global smooth remainder rsm(a, Pmax), and Weyl
interval radius δ(a).
20
40
60
80
100
120
140
160
180
Legendre degree n
−2
−1
0
1
2
Complement floor dn(a) = Hn −ca −ρprime −εK
(a) Elementary Global-Legendre Complement Floor dn(a)
a = 0.72 (N = 44, dN = 0.815)
a = 0.80 (N = 52, dN = 0.875)
a = 0.85 (N = 76, dN = 0.471)
a = 0.90 (N = 92, dN = 0.604)
0.0
0.2
0.4
0.6
0.8
1.0
Rescaled coordinate x ∈[0, 1)
0.0
0.5
1.0
1.5
2.0
2.5
3.0
3.5
Potential value
(b) Exact Gauss–Stieltjes Hierarchy Rm(x) ↗V(x)
V(x) = −1
2ln(1 −x2)
R1(x), R1(1) = H1 = 1.000
R2(x), R2(1) = H2 = 1.500
R4(x), R4(1) = H4 = 2.083
R12(x), R12(1) = H12 = 3.103
Figure 2: (a) Elementary global-Legendre complement diagonal ﬂoor dn(a) = Hn −ca −ρprime(a)−
εK(a) across all four supports, with ﬁlled dots marking the certiﬁed cutoﬀs N(a). (b) Monotonic
Gauss–Stieltjes resolvent lower bounds Rm(x) ↗V (x) = −1
2 log(1 −x2) with exact endpoints
Rm(1) = Hm.
10


zero external dependencies, zero Mathlib) under Lean 4.36.0 with -DwarningAsError=true.
Every theorem is explicitly audited by lean/AuditAxioms.lean (LEAN_EXIT=0, AUDIT_EXIT=0):
zero sorryAx, zero Lean.ofReduceBool / Lean.trustCompiler (no native_decide), and zero
custom axioms (strictly standard Lean kernel axioms [propext, Quot.sound] or [propext,
Classical.choice, Quot.sound]). Table 2 catalogs all 28 formally veriﬁed theorems.
Table 2: Complete catalog of all 28 standalone Mathlib-free Lean 4.36.0 theorems in lean/Local
izedWeilV2.lean, audited by lean/AuditAxioms.lean with zero sorry, zero native_decide,
and zero custom axioms.
#
Lean 4 Theorem Identiﬁer
Mathematical Content Certiﬁed
1
q_sq_nonneg
Exact rational square nonnegativity x2 ≥0
2–3
cauchy_schwarz_majorant_{scalar,vec}
(x + y)2 ≤(1 + η−1)x2 + (1 + η)y2 (scalar & vector, (19))
4–5
multiband_schur_{term,sum}
Multiband Loewner–Schur bounds R∗≤RP ≤(1 + ε)R∗
(Theorem 3.6)
6
band_count_geometric
Geometric denominator growth =⇒Oε(log log M) bands
7
block_coercivity_transport
Full Hilbert-space coercivity transport (Lemma 4.2)
8
global_smooth_shift_sound
Global smooth remainder subtraction q0 + r ≥(c −rsm)n2
(Lemma 3.1)
9
congruence_transport_sound
Interval congruence–Gershgorin transport bound
10
weyl_gershgorin_entry_sound
Symmetric Weyl–Gershgorin bound |2exixj| ≤r(x2
i + x2
j)
(Lemma 4.1)
11–12
ldl_{psd,strict_pos}_sound
Exact-Q LDL⊤PSD and strict PD soundness (Lemma 4.1)
13–15
telescoping_V2_{diag,offdiag}_identity,
telescoping_shift_partial_sum
Telescoping partial fractions & ﬁnite collapse (Theorem 3.4)
16
bonnet_shift_algebraic_identity
Shift identity x −β = (x −α) + (α −β) for Bonnet (20)
17–18
gauss_stieltjes_endpoint_m1_to_m4,
..._schur_increment
Rm(1) = Hm (m ≤4) & Schur increments (Theorem 3.5)
19
schur_test_symmetric_kernel
Symmetric Schur-test bound ∥T (a)
prime∥≤ρprime(a)
20–21
prime_channel_single_hit,
third_window_13_partition
Single-hit (h > 1) & 7L1 + 4L2 + 2L3 = 2 partition
22
hs_tail_and_smooth_poly_integral
HS tail decomposition and RR
|x −y|r = 2r+3/((r + 1)(r + 2))
(15)
23
archimedean_tail_pos_integrand
1
1−t +
1
1+t =
2
1−t2 > 0 =⇒+2 atanh(e−2a) > 0
(Proposition 2.1)
24
block_coercivity_monotone
Outward-bracket monotonicity linking JSON to Lean kernel
(Lemma 4.2)
25–28
cert_a{072,080,085,090}_transport
Pure-kernel (by decide) coercivity bounds (2)–(5) for all 4
supports
6.2
AST-Audited Zero-Float Veriﬁer, Red-Team Battery, and Reproducibility
Manifest
Independent veriﬁcation is performed by scripts/verify_weil_v2.py, which enforces a strict
zero-ﬂoat AST contract (ZERO_FLOAT_AST_CLEAN, 0 violations): zero ﬂoat literals, zero ast.Div
operators (all rational divisions execute through integer-only q_div), zero imports of math, numpy,
scipy, or mpmath, and zero calls to float() or round(). Running verify_weil_v2.py executes:
(1) Exact-Q recomputation of rsm(a, Pmax) from scratch and verbatim check against all four JSON
certiﬁcates;
(2) Exact-Q veriﬁcation of the outward rational brackets linking JSON parameters (dN, sπ, bπ, rsm)
to Lean 4 Theorems 24–28;
(3) Independent exact-Q unpivoted LDL⊤certiﬁcation of Mπ −(δπ + sπ)I ≻0 on all 8/8 parity
matrices and exact-Q recomputation of Lemma 4.2;
(4) Exact-Q veriﬁcation of Gauss–Stieltjes endpoints Rm(1) = Hm for m = 1, . . . , 20 and telescop-
ing V 2 partial-fraction identities;
(5) A live 24-attack adversarial red-team battery (inﬂated sπ, zeroed/negative δπ, diagonal/oﬀ-
diagonal PD perturbations, dropped/shrunk rsm, negative dN, forged Lean brackets, truncated
matrix rows, and AST ﬂoat/Div/math smuggling), rejecting 24/24 attacks.
In addition, tests/test_weil_v2.py (5/5 pytest passing) checks the Fourier coeﬃcient bound
|hp| < π−(p+1) < 3−(p+1) (p ≤124), directly compares k(0.90)
sm
against (11) to 60 decimal digits, and
11


executes a live end-to-end mpmath.iv regeneration of a = 0.72 from scratch conﬁrming bit-for-bit
equality with data/weil_cert_a072.json. The deterministic cryptographic manifest emitted to
results/verification_certificate.json binds all 8 core proof artifacts under
master_sha256 = 38d7bc4560d9fff0ffa86aa21c00f1b189a45490d94738481164e5fe4e99dafe.
Complete source code, Lean 4 proofs, exact-Q JSON certiﬁcates, and continuous integration work-
ﬂows are archived under MIT license at https://github.com/lluiseriksson/localized-wei
l-positivity-v2 (release v1.0.0).
7
Discussion, Scaling Horizon, and AI Assistance Disclosure
Why does the global orthonormal Legendre basis outperform the 13-interval local partition by
240× in runtime and 70× in certiﬁed margin at a = 0.72? The lowest eigenfunction of Aa vanishes
rapidly near the endpoints ±1 (since V (x) = −1
2 log(1−x2) →+∞at x →±1), so global Legendre
expansions resolve the near-null subspace exponentially fast without introducing artiﬁcial cut-point
ﬂux discontinuities. Moreover, because the Bonnet shift recurrence (20) evaluates translation inner
products on arbitrary subintervals without altering the basis, crossing a new prime-power threshold
such as a = 1
2 log 5 ≈0.80472 (or even a = 1
2 log 7 ≈0.97296 in future high-precision work) requires
only appending one shift channel to T (a)
prime rather than redesigning a combinatorial multi-interval
graph. The exponential decay of λa from 4.10×10−15 at a = 0.72 to 2.65×10−25 at a = 0.90 reﬂects
the genuine spectral compression of the localized Weil operator as support expands, underscoring
why ﬁnite-support coercivity certiﬁcates illuminate spectral structure but cannot by themselves
resolve the asymptotic a →∞limit required by the Riemann hypothesis.
AI assistance disclosure.
Google Antigravity assisted with mathematical refactoring, interval-
arithmetic implementation, Lean 4 formalization, adversarial veriﬁcation, and manuscript prepa-
ration. The author directed the research objectives, reviewed all mathematical proofs, executable
certiﬁcates, and Lean 4 artifacts, and assumes full responsibility for the ﬁnal manuscript and all
claims therein.
References
[1] H. Yoshida, On Hermitian forms attached to zeta functions, in Zeta Functions in Geometry, Adv. Stud. Pure
Math. 21 (1992), 281–325.
[2] E. Bombieri, Remarks on Weil’s quadratic functional in the theory of prime numbers, I, Rend. Lincei Mat. Appl.
11 (2000), 183–233.
[3] A. Connes and C. Consani, Spectral triples and ζ-cycles, Enseign. Math. 69 (2023), 93–148.
[4] A. Connes, C. Consani, and H. Moscovici, Zeta spectral triples, arXiv:2511.22755 (2025).
[5] M. Suzuki, Weil’s quadratic form via the screw function, arXiv:2606.09096 (2026).
[6] T. Kim, Y. Hong, M. Kim, S. Choi, J. Jang, J. Shin, and M. Kim, A numerical realization of Suzuki’s Weil-
quadratic-form operator: the Archimedean spectral law, its universality, and an operator form of Weil’s positivity
criterion, arXiv:2607.24830 (2026).
[7] B. Rosenzweig and J. Stanﬁll, On the fundamental solutions of two nonlocal parabolic equations related to
logarithmic Laplacians, arXiv:2606.04225 (2026).
[8] L.
Eriksson,
Certiﬁed
Localized
Weil
Positivity
Through
Support
0.72:
Multiband
Schur
Comple-
ments and a Complete Stieltjes Hierarchy, AIRR record ARR-2026-7XT7AB8WJP9QPTGT v1 (2026), DOI:
10.5281/zenodo.24653437.
[9] X. Zhu, Weil positivity in compact windows: a ﬁnite reduction, certiﬁed two-sided bounds, and a Landau–Widom
decay law, arXiv:2608.24827 (2026).
[10] G. H. Golub and J. H. Welsch, Calculation of Gauss quadrature rules, Math. Comp. 23 (1969), 221–230.
12


[11] H. Fawzi, J. Saunderson, and P. A. Parrilo, Semideﬁnite approximations of the matrix logarithm, Found. Com-
put. Math. 19 (2019), 259–296.
[12] E. V. Haynsworth, Determination of the inertia of a partitioned Hermitian matrix, Linear Algebra Appl. 1
(1968), 73–81.
[13] B. Simon, A canonical decomposition for quadratic forms with applications to monotone convergence theorems,
J. Funct. Anal. 28 (1978), 377–385.
[14] T. Kato, Perturbation Theory for Linear Operators, Springer, 1995.
13
