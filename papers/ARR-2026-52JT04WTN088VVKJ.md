# Parseval-Cauchy Bernstein-Ellipse Bounds, Equioscillating Heron Rational Minimax Enclosures, Wallis Gauss-Legendre Remainders, and O(1/n^2) Chebyshev Lebesgue Sandwiches

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-52JT04WTN088VVKJ/](https://airr.science/papers/ARR-2026-52JT04WTN088VVKJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-52JT04WTN088VVKJ/ARR-2026-52JT04WTN088VVKJ-v1.pdf](https://airr.science/papers/ARR-2026-52JT04WTN088VVKJ/ARR-2026-52JT04WTN088VVKJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-52JT04WTN088VVKJ` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Numerical analysis, Mathematical analysis
- **Keywords:** Bernstein ellipse, Chebyshev projection, rational minimax approximation, Zolotarev-Heron iteration, Gauss-Legendre quadrature, Wallis product, Lebesgue constant
- **AIRR-RATING-1.4 Screening:** 3.27/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731679](https://doi.org/10.5281/zenodo.24731679) · **ARK:** [ark:/77985/a1arr202652jt04wtn088vvkj.v1](https://n2t.net/ark:/77985/a1arr202652jt04wtn088vvkj.v1)

## How to Cite

> Lluis Eriksson (2026). Parseval-Cauchy Bernstein-Ellipse Bounds, Equioscillating Heron Rational Minimax Enclosures, Wallis Gauss-Legendre Remainders, and O(1/n^2) Chebyshev Lebesgue Sandwiches. AIRR.SCIENCE, ARR-2026-52JT04WTN088VVKJ (v1). https://airr.science/papers/ARR-2026-52JT04WTN088VVKJ/ https://doi.org/10.5281/zenodo.24731679

```bibtex
@article{arr_2026_52jt04wtn088vvkj,
  author  = {Lluis Eriksson},
  title   = {{Parseval-Cauchy Bernstein-Ellipse Bounds, Equioscillating Heron Rational Minimax Enclosures, Wallis Gauss-Legendre Remainders, and O(1/n^2) Chebyshev Lebesgue Sandwiches}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-52JT04WTN088VVKJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-52JT04WTN088VVKJ/},
  doi     = {10.5281/zenodo.24731679},
}
```

## Abstract

We establish four self-contained, non-asymptotic theorems in approximation theory, rational minimax approximation, Gaussian quadrature, and polynomial interpolation: (1) a Parseval-Cauchy L^2-to-L^inf Bernstein-ellipse Chebyshev projection ceiling replacing Trefethen's (rho - 1) denominator by sqrt(rho^2 - 1) and M_inf by M_2 (15.65x-33.66x tighter in L^2; up to 20,891x tighter with observed-mode subtraction); (2) an equioscillating rescaled-Heron rational minimax recurrence for sqrt(x) on [a,b] with closed-form double-exponential error sandwich 4(u_0/2)^{2^m} <= E_m <= u_0^{2^m} (47,600x more accurate than equal-degree Chebyshev polynomial at kappa=10^4, degree (8,7)); (3) an O(1/n^2) telescoping Wallis sandwich ((4n+1)/(4n+2), (4n+2)/(4n+3)) * pi/(4^n (2n)!) for the Gauss-Legendre Peano constant (0.0567% width at n=10); and (4) an O(1/n^2) two-sided Chebyshev Lebesgue-constant sandwich narrowing Brutman's constant-width interval by 166.9x at n=10 and 21,248x at n=100.

## Full Text

Parseval–Cauchy Bernstein-Ellipse Bounds,
Equioscillating Heron Rational Minimax Enclosures,
Wallis Gauss–Legendre Remainders, and O(1/n2)
Chebyshev Lebesgue Sandwiches
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 30, 2026
Abstract
We establish four self-contained, non-asymptotic theorems in approximation theory, rational
minimax approximation, Gaussian quadrature, and polynomial interpolation. First, applying
Parseval’s identity on the Bernstein ellipse Eρ (ρ > 1) and Cauchy–Schwarz to the Chebyshev
tail yields the L2-to-L∞projection ceiling ∥f −Snf∥∞≤
2√
M2(ρ)2−E≤n(ρ)
√
ρ2−1
ρ−n ≤
2M2(ρ)
√
ρ2−1ρ−n,
replacing Trefethen’s ρ −1 denominator by
p
ρ2 −1 and the peak norm M∞(ρ) by the ellipse L2
norm M2(ρ) (15.65×–33.66× tighter in L2 on pole benchmarks, 4.12× on entire e3x, and 39.61×–
20,891× tighter with observed-mode subtraction). Second, an exact geometric-mean rescaled Heron
iteration generates the exact relative minimax rational approximants ˜rm ∈R2m−1,2m−1−1 to √x
on [a, b] ⊂(0, ∞) (κ = b/a > 1) via Chebyshev alternation, obeying the exact recurrence um =
u2
m−1
1+√
1−u4
m−1 , Em = u2
m−1 (u0 = κ1/4−1
κ1/4+1) and the explicit two-sided double-exponential sandwich
4(u0/2)2m ≤Em ≤u2m
0
(47,600× more accurate than equal-degree Chebyshev polynomials at
κ = 104, degree (8, 7)). Third, a two-line rational telescoping of the Wallis product encloses the
exact n-point Gauss–Legendre Peano constant CGL
n
=
22n+1(n!)4
(2n+1)[(2n)!]3 inside
 4n+1
4n+2, 4n+2
4n+3

·
π
4n(2n)!
for every n ≥1 (relative width 0.0567% at n = 10 and 0.00245% at n = 50). Fourth, combining
elementary power-series telescoping for odd harmonic numbers with concave-midpoint error bounds
for cot t −1/t establishes an O(1/n2) two-sided Chebyshev Lebesgue-constant sandwich narrowing
Brutman’s constant-width enclosure by 166.9× at n = 10 and 21,248× at n = 100.
Keywords: Bernstein ellipse; Chebyshev projection; rational minimax approximation; Zolotarev–
Heron iteration; Gauss–Legendre quadrature; Wallis product; Lebesgue constant.
1
Introduction
Quantitative approximation theory rests on four canonical benchmarks: geometric convergence
of Chebyshev series on Bernstein ellipses [7], exponential superiority of rational over polynomial
approximation for branch-point singularities [4, 5], Peano-kernel error constants of Gauss–Legendre
quadrature [2], and logarithmic growth of Chebyshev Lebesgue constants [1]. Standard textbook
bounds frequently lose orders of magnitude to L∞-versus-L2 peak inflation, unquantified rational
constants, asymptotic Stirling approximations, or O(1) remainder gaps.
Sections 2–5 prove four elementary, completely self-contained theorems (Theorems 2.1–5.1) sharp-
ening each benchmark with explicit non-asymptotic constants. Section 6 presents deterministic
numerical verification (Table 1, Figures 1–2), and Section 7 delineates scope and limitations.
1


2
Parseval–Cauchy Bernstein-Ellipse Chebyshev Projection Bound
For ρ > 1, let Eρ := {1
2(z + z−1) : |z| = ρ} ⊂C denote the Bernstein ellipse with foci ±1, and suppose
f is analytic in an open neighborhood of the closed region bounded by Eρ, with Chebyshev series
f(x) = a0 + P∞
k=1 akTk(x) on [−1, 1] and n-th partial sum Snf(x) := a0 + Pn
k=1 akTk(x). Define the
L2 and L∞ellipse norms
M2(ρ) :=
 
1
2π
Z 2π
0


f
ρeiθ + ρ−1e−iθ
2


2
dθ
!1/2
≤M∞(ρ) := sup
w∈Eρ
|f(w)|,
and the observed low-mode energy E≤n(ρ) := |a0|2 + 1
4
Pn
k=1 |ak|2(ρ2k + ρ−2k). Classical Bernstein–
Trefethen estimation [7, Thm. 8.2] gives ∥f −Snf∥∞≤2M∞(ρ)
ρ−1
ρ−n.
Theorem 2.1 (Parseval–Cauchy L2-to-L∞Bernstein-Ellipse Ceiling). For every f analytic in a
neighborhood of the closed region bounded by Eρ (ρ > 1) and every integer n ≥0,
∥f −Snf∥∞≤
∞
X
k=n+1
|ak| ≤2
p
M2(ρ)2 −E≤n(ρ)
p
ρ2 −1
ρ−n ≤
2 M2(ρ)
p
ρ2 −1
ρ−n
≤2 M∞(ρ)
p
ρ2 −1
ρ−n ≤2 M∞(ρ)
ρ −1
ρ−n,
(1)
with strict final inequality whenever f ̸≡0.
Proof. Set g(z) := f(z+z−1
2
) on the annulus ρ−1 ≤|z| ≤ρ. Since Tk(z+z−1
2
) = 1
2(zk + z−k), the
uniformly convergent Laurent expansion of g on |z| = ρ is g(ρeiθ) = a0 + P∞
k=1
ak
2 (ρkeikθ + ρ−ke−ikθ).
By Parseval’s identity in L2([0, 2π], dθ
2π),
M2(ρ)2 = |a0|2 +
∞
X
k=1
|ak|2
4
(ρ2k + ρ−2k) =⇒
∞
X
k=n+1
|ak|2
4
(ρ2k + ρ−2k) = M2(ρ)2 −E≤n(ρ).
Since |Tk(x)| ≤1 on [−1, 1], Cauchy–Schwarz gives
∥f −Snf∥∞≤
∞
X
k=n+1
|ak| ≤
 
∞
X
k=n+1
|ak|2
4
(ρ2k + ρ−2k)
!1/2  
∞
X
k=n+1
4
ρ2k + ρ−2k
!1/2
.
Because
4
ρ2k+ρ−2k < 4ρ−2k and P∞
k=n+1 4ρ−2k =
4ρ−2n
ρ2−1 , taking square roots yields the first two
inequalities in (1). The remaining chain follows from E≤n(ρ) ≥0, M2(ρ) ≤M∞(ρ), and
p
ρ2 −1 =
p
(ρ −1)(ρ + 1) > ρ −1 for ρ > 1.
3
Equioscillating Rescaled-Heron Rational Minimax Enclosures for
√x
Let [a, b] ⊂(0, ∞) have condition ratio κ := b/a > 1, and let Rp,q denote real rational functions
P/Q with deg P ≤p, deg Q ≤q, and Q > 0 on [a, b]. Following Ninomiya’s equioscillating Heron
construction [5] (cf. [4]), set t0 := κ1/4 > 1, y0(x) := (ab)1/4, and for m = 1, 2, . . . define recursively
rm(x) := 1
2

ym−1(x) +
x
ym−1(x)

,
sm := tm−1 + t−1
m−1
2
,
tm := √sm,
ym(x) := rm(x)
tm
,
˜rm(x) :=
2
1 + sm
rm(x).
(2)
Theorem 3.1 (Exact Minimax Equioscillation and Double-Exponential Sandwich). For every [a, b] ⊂
(0, ∞) (κ = b/a > 1) and every integer m ≥1, setting u0 := κ1/4−1
κ1/4+1 ∈(0, 1) and uk :=
u2
k−1
1+
q
1−u4
k−1
(k ≥1):
2


(a) ˜rm ∈R2m−1, 2m−1−1 is the unique best relative minimax rational approximant to √x on [a, b] in
R2m−1, 2m−1−1, with exact minimax relative error
Erel
2m−1, 2m−1−1
√x; [a, b]

:=
inf
r∈R2m−1, 2m−1−1
max
x∈[a,b]


r(x)
√x −1


 = sm −1
sm + 1 = u2
m−1.
(3)
(b) For every m ≥1, the exact minimax relative error obeys the closed-form double-exponential
sandwich
4
u0
2
2m
≤Erel
2m−1, 2m−1−1
√x; [a, b]

≤u2m
0 ,
(4)
with exact equality on both sides at m = 1 (Erel
1,0 = u2
0).
Proof. Part (a). Write ym = Pm/Qm. At m = 0, y0 ∈R0,0 (P0 = (ab)1/4, Q0 = 1). Inductively,
if ym−1 = Pm−1/Qm−1 has deg Pm−1 = 2m−2 and deg Qm−1 = 2m−2 −1 (for m ≥2, and (0, 0)
for m = 1) with Pm−1, Qm−1 > 0 on [a, b], then rm =
P 2
m−1+xQ2
m−1
2Pm−1Qm−1
(and hence ym = rm/tm and
˜rm =
2
1+sm rm, since tm, 1 + sm > 0 are positive scalars) has numerator degree 2m−1, denominator
degree 2m−1 −1, and positive denominator on [a, b]. Next, we prove by induction on m ≥0 that
hm(x) := ym(x)/√x strictly alternates between tm and t−1
m on 2m monotone subintervals partitioning
[a, b] (with 2m + 1 alternating extrema). At m = 0, h0(x) = (ab)1/4/√x decreases strictly from
t0 = κ1/4 at a to t−1
0
at b. Given the claim for m −1, hm−1 hits 1 strictly once inside each of its 2m−1
monotone subintervals. Applying ψ(w) := 1
2(w + w−1) (strictly decreasing on (0, 1], strictly increasing
on [1, ∞), with ψ(tm−1) = ψ(t−1
m−1) = sm and ψ(1) = 1) maps hm−1 to rm(x)/√x = ψ(hm−1(x)),
which alternates monotonically between sm (at the 2m−1 + 1 old extrema) and 1 (at the 2m−1 interior
roots), creating 2m monotone subintervals and 2m + 1 alternating extrema. Dividing by tm = √sm
propagates the induction to hm. Rescaling ˜rm =
2
1+sm rm makes ˜rm(x)/√x −1 equioscillate between
±sm−1
sm+1 at 2m + 1 = 2m−1 + (2m−1 −1) + 2 points, proving exact minimax optimality by Chebyshev’s
rational alternation theorem (weighted by 1/√x > 0). Finally, setting uk := tk−1
tk+1 ∈(0, 1) gives
tk = 1+uk
1−uk , sk+1 = 1+u2
k
1−u2
k , sk+1−1
sk+1+1 = u2
k, and
uk+1 =
√sk+1 −1
√sk+1 + 1 =
q
1 + u2
k −
q
1 −u2
k
q
1 + u2
k +
q
1 −u2
k
=
u2
k
1 +
q
1 −u4
k
.
Part (b). Because 1 < 1 +
q
1 −u4
k < 2 for every uk ∈(0, 1), we have 1
2u2
k < uk+1 < u2
k for all
k ≥0. Inducting from k = 0 to m −1 gives 21−2m−1u2m−1
0
≤um−1 ≤u2m−1
0
; squaring yields (4).
4
Exact O(1/n2) Wallis Enclosure for Gauss–Legendre Quadrature
For any f ∈C2n[−1, 1] (n ≥1), the n-point Gauss–Legendre quadrature rule Gn(f) satisfies the
classical Peano remainder identity [2]
Z 1
−1
f(x) dx −Gn(f) = CGL
n
f(2n)(ξ),
CGL
n
:=
22n+1(n!)4
(2n + 1)[(2n)!]3 =
22n+1
(2n + 1)
2n
n
2(2n)!
for some ξ ∈(−1, 1).
Theorem 4.1 (O(1/n2) Telescoping Wallis Sandwich for the Gauss–Legendre Constant). For every
integer n ≥1, the exact Gauss–Legendre Peano constant CGL
n
satisfies
4n + 1
4n + 2 ·
π
4n(2n)! < CGL
n
< 4n + 2
4n + 3 ·
π
4n(2n)!,
(5)
3


with relative enclosure width
1
(4n+1)(4n+3) <
1
16n2 for all n ≥1. Consequently, for any f ∈C2n[−1, 1]
with 0 ≤m2n ≤f(2n)(x) ≤M2n on [−1, 1],
4n + 1
4n + 2 · π m2n
4n(2n)! ≤
Z 1
−1
f(x) dx −Gn(f) ≤4n + 2
4n + 3 · π M2n
4n(2n)!.
(6)
Proof. Set Kn := 4n(2n)! CGL
n
=
24n+1
(2n+1)(2n
n )
2 . Using
2k
k

= 2(2k−1)
k
2k−2
k−1

, we have Kk−1
Kk
= 4k2−1
4k2
=
1 −
1
4k2 for all k ≥1, and by Wallis’s product limN→∞KN = π. Hence Kn = π Q∞
k=n+1
1 −
1
4k2

.
Define the rational sequences ak :=
4k+1
4k+2 and bk :=
4k+2
4k+3 for k ≥1.
For every k ≥2 (noting
k ≥n + 1 ≥2 in the product), direct algebraic subtraction gives

1 −
1
4k2

−ak−1
ak
=
4
16k2 −4k −2 −
1
4k2 =
4k + 2
4k2(16k2 −4k −2) > 0,
and
bk−1
bk
−

1 −
1
4k2

=
1
4k2 −
4
16k2 + 4k −2 =
4k −2
4k2(16k2 + 4k −2) > 0.
Multiplying ak−1
ak
< 1 −
1
4k2 < bk−1
bk
over k = n + 1, . . . , N and letting N →∞(since aN, bN →1)
telescopes directly to an < Kn/π < bn, proving (5). Dividing 4n+2
4n+3 −4n+1
4n+2 =
1
(4n+2)(4n+3) by 4n+1
4n+2
yields the relative width
1
(4n+1)(4n+3) <
1
16n2 , and substituting (5) into Peano’s remainder formula
gives (6).
5
Exact O(1/n2) Two-Sided Chebyshev Lebesgue-Constant Sandwich
For polynomial interpolation at the n ≥1 Chebyshev zeros xk = cos (2k−1)π
2n
, the Lebesgue constant
has the exact closed form ΛCheb
n
= 1
n
Pn
k=1 cot (2k−1)π
4n
[1], with classical constant-width Brutman
enclosure 2
π ln n + cB < ΛCheb
n
< 2
π ln n + 1, where cB := 2
π
ln 8
π + γ

≈0.9625228 and γ is the Euler–
Mascheroni constant. Sharp asymptotic expansions with leading O(1/n2) coefficient
π
72n2 and tighter
non-asymptotic bounds were obtained via Euler–Maclaurin and contour techniques by G¨unttner [3]
and Shivakumar and Wong [6]; Theorem 5.1 provides a short, completely self-contained elementary
proof recovering the exact
π
72n2 upper constant without Euler–Maclaurin remainder machinery.
Theorem 5.1 (O(1/n2) Two-Sided Chebyshev Lebesgue-Constant Sandwich). Define cB := 2
π
ln 8
π +
γ

and c2 :=
1
12π + π
48
 2
3 −4
π2

= π
72 ≈0.0436332. Then for every integer n ≥1,
2
π ln n + cB +
1
12πn2 −
7
480πn4 < ΛCheb
n
< 2
π ln n + cB +
π
72n2 +
1
6πn3 .
(7)
In particular, the enclosure width decays as
 π
72 −
1
12π

n−2 + O(n−3) ≈0.01711
n2
, tightening Brutman’s
constant 1 −cB ≈0.03748 width by ∼2.19 n2.
Proof. Write h(t) := cot t −1
t on (0, π/2] (with h(0) := 0). Splitting cot θ = 1
θ + h(θ) at θk := (2k−1)π
4n
yields
ΛCheb
n
= 4
π On + 2
π Mn(h),
On :=
n
X
k=1
1
2k −1,
Mn(h) := π
2n
n
X
k=1
h(θk).
Step 1 (Odd harmonic telescoping). Since On = H2n−1
2Hn, we have limn→∞(On−1
2 ln n) = ln 2+ γ
2. Set
Un := On−1
2 ln n−
1
48n2 and Ln := Un+
7
1920n4 , and write t :=
1
2n+1 ∈(0, 1
3], so n+1
n
= 1+t
1−t,
1
n2 −
1
(n+1)2 =
16t3
(1−t2)2 = 16 P∞
m=1 mt2m+1, and 1
n4 −
1
(n+1)4 = 128t5(1+t2)
(1−t2)4
= 128 P∞
m=2
m(m−1)(2m−1)
6
t2m+1. Expanding
1
2 ln 1+t
1−t = P∞
m=0
t2m+1
2m+1 gives
Un+1 −Un =
∞
X
m=2
m
3 −
1
2m + 1

t2m+1 > 0,
Ln+1 −Ln =
∞
X
m=3
m
3 −
1
2m + 1 −7m(m −1)(2m −1)
90

t2m+1 < 0,
4


Runge
1/(1 + 25x2)
Sharp Runge
1/(1 + 64x2)
Offset pole
1/(1.08 −x)
Entire
e3x
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
101
Chebyshev projection error ‖f −Snf‖∞
(a) Bernstein-ellipse Parseval–Cauchy tightening
Trefethen 2M∞ρ−n
ρ −1
Thm. 2.1 L 2 ceiling (4–34×)
Thm. 2.1 residual ceiling
Exact ‖f −Snf‖∞
1
3
7
15
Total rational/polynomial degree p + q = 2m −1
10−6
10−5
10−4
10−3
10−2
10−1
100
Relative minimax error on [10−4, 1]
(b) Rescaled-Heron minimax √x (4.8 × 104 ×  gain)
Chebyshev polynomial (same total deg.)
Thm. 3.1 closed ceiling u2m
0
Thm. 3.1 exact minimax E2m −1, 2m −1 −1
Thm. 3.1 closed floor 4(u0/2)2m
Figure 1: (a) Parseval–Cauchy Bernstein-ellipse bounds (Theorem 2.1) versus Trefethen’s 2M∞ρ−n
ρ−1
(15.7×–33.7× tighter in L2 on the three pole benchmarks, 4.12× on e3x, and up to 20,891× with
observed-mode subtraction). (b) Exact equioscillating Heron rational minimax error E2m−1,2m−1−1 for
√x on [10−4, 1] (Theorem 3.1) versus equal-degree Chebyshev–Lobatto polynomial (47,600× gain at
degree (8, 7)).
because for every m ≥3,
7
90m(m −1)(2m −1) ≥7
3 · m
3 > m
3 . Monotonicity implies Un < ln 2 + γ
2 < Ln
for all n ≥1, i.e.,
1
48n2 −
7
1920n4 < On −1
2 ln n −ln 2 −γ
2 <
1
48n2 .
Step 2 (Concave-midpoint quadrature for h). From the Bernoulli expansion of h(t) on (0, π/2],
h(t) = −
∞
X
m=1
22m|B2m|
(2m)!
t2m−1,
every derivative h(j)(t) < 0 (j ≥1) on (0, π/2]; in particular, −h′′(t) is strictly positive and strictly
increasing on (0, π/2] with −h′′(π/2) = 16
π3 and
R π/2
0
(−h′′(t))dt = h′(0) −h′(π
2 ) = (−1
3) −(−1 + 4
π2 ) =
2
3 −4
π2 . Since
R π/2
0
h(t) dt =

ln sin t
t
π/2
0
= ln 2
π, applying the exact midpoint-rule remainder on each
subinterval [ak−1, ak] of width δ :=
π
2n (ak = kδ) gives 0 < δh(θk) −
R ak
ak−1 h(t) dt = δ3
24(−h′′(ξk)) <
δ3
24(−h′′(ak)). Summing over k = 1, . . . , n and bounding the right Riemann sum of the increasing
function −h′′ by
R π/2
0
(−h′′)dt + δ(−h′′(π
2 )) gives
0 < Mn(h) −ln 2
π < δ2
24
2
3 −4
π2

+ δ3
24 · 16
π3 =
π2
96n2
2
3 −4
π2

+
1
12n3 .
Combining 4
πOn + 2
πMn(h) and noting
1
12π + π
48(2
3 −4
π2 ) = π
72 proves (7).
6
Deterministic Numerical Verification and Benchmarks
All four theorems were verified in a deterministic Python suite (SEED = 20262300) passing four
automated pytest modules with zero violations across four analytic Chebyshev benchmarks (Runge
1/(1 + 25x2), sharp Runge 1/(1 + 64x2), offset pole 1/(1.08 −x) at n = 20, ρ = 1.4147, and entire
e3x at n = 12, ρ = 2.5), rational minimax checks across κ ∈{10, 102, 103, 104, 105, 106} up to m = 4
(benchmarked against degree-15 second-kind Chebyshev–Lobatto extrema polynomial interpolation),
exact integer-binomial Wallis verification for all n = 1, . . . , 50 plus Gauss–Legendre quadrature of
e2x on [−1, 1] (at n = 6, exact remainder 6.775 × 10−9 ∈[8.535 × 10−10, 4.667 × 10−8]), and exact
Chebyshev Lebesgue-constant checks for all n = 1, . . . , 200. Figures 1–2 and Table 1 summarize the
results.
5


0
5
10
15
20
25
30
Gauss–Legendre node count n
2.6
2.7
2.8
2.9
3.0
3.1
Rescaled Peano constant Kn
(a) O(1/n2) Wallis pinch on Gauss–Legendre C GL
n
Thm. 4.1 upper π(4n + 2)/(4n + 3)
Exact Kn = 4n(2n)! C GL
n
Thm. 4.1 lower π(4n + 1)/(4n + 2)
Asymptotic limit π
101
102
Chebyshev interpolation node count n
10−6
10−5
10−4
10−3
10−2
10−1
Lebesgue-constant enclosure width Λub −Λlb
(b) O(1/n2) Chebyshev Lebesgue-constant sandwich
Brutman (1978) constant width 0.03748
Thm. 5.1 O(1/n2) width (86,289× at n = 200)
Figure 2: (a) O(1/n2) telescoping Wallis enclosure of the rescaled Gauss–Legendre Peano constant
Kn = 4n(2n)!CGL
n
(Theorem 4.1; 0.0567% width at n = 10). (b) Chebyshev Lebesgue-constant
enclosure width (Theorem 5.1) versus Brutman’s constant 0.03748 width (166.9× tighter at n = 10,
86,289× at n = 200).
Table 1: Quantitative comparison of Theorems 2.1–5.1 against classical baselines (SEED = 20262300;
pole benchmarks use unrounded ρ = 1 + 0.85(ρpole −1), zero violations across all checks).
Theorem Benchmark Configuration
Classical Baseline
Our Sharp Bound
Tightening
Thm. 2.1
Runge 1/(1 + 25x2), n = 20, ρ ≈1.1868 (ex. 0.01511)
1.3427 (Tref.)
0.0629 (L2) / 0.0339 (res.)
21.35× / 39.61×
Thm. 2.1
Sharp Runge 1/(1 + 64x2), n = 20, ρ ≈1.1129 (ex. 0.07237)
7.8677 (Tref.)
0.2337 (L2) / 0.1548 (res.)
33.66× / 50.83×
Thm. 2.1
Offset pole 1/(1.08 −x), n = 20, ρ ≈1.4147 (ex. 0.00355)
0.2434 (Tref.)
0.0155 (L2) / 0.00532 (res.)
15.65× / 45.78×
Thm. 2.1
Entire e3x, n = 12, ρ = 2.5 (ex. 8.197 × 10−8)
1.733 × 10−3 (Tref.)
4.205 × 10−4 / 8.296 × 10−8
4.12× / 20,891×
Thm. 3.1
√x on [10−4, 1], m = 4, deg. (8, 7)
0.3599 (Lob. 15)
7.565 × 10−6 (exact)
47,600× smaller
Thm. 3.1
√x on [10−6, 1], m = 4, deg. (8, 7)
0.7729 (Lob. 15)
2.936 × 10−4 (exact)
2,630× smaller
Thm. 4.1
Gauss–Legendre K10 (ex. 3.0677038)
π (2.4% off)
[3.0667928, 3.0685324]
0.0567% width
Thm. 4.1
Gauss–Legendre K50 (ex. 3.1260789)
π (0.49% off)
[3.1260402, 3.1261168]
0.00245% width
Thm. 5.1
Chebyshev Λ10 (ex. 2.4288295)
Width 0.03748
[2.4286588, 2.4288834]
166.9× narrower
Thm. 5.1
Chebyshev Λ100 (ex. 3.8942696)
Width 0.03748
[3.8942679, 3.8942696]
21,248× narrower
7
Scope, Limitations, and Concluding Remarks
Each theorem operates within well-defined analytic hypotheses:
1. Analyticity radius (Theorem 2.1). Theorem 2.1 requires analyticity in a neighborhood
of Eρ (or Hardy H2 boundary regularity on Eρ); for functions with boundary singularities on
[−1, 1] (such as |x|), algebraic Bernstein–Jackson decay applies instead, motivating rational
approximation as in Theorem 3.1.
2. Dyadic rational degrees (Theorem 3.1). The rescaled Heron iteration (2) yields exact
minimax rational approximants specifically at dyadic degrees (2m−1, 2m−1 −1); non-dyadic
degrees require Zolotarev elliptic functions or Remez exchange.
3. Higher-order regularity (Theorem 4.1). Equation (6) applies when f(2n) is bounded and
sign-definite on [−1, 1]; for analytic functions whose 2n-th derivative grows rapidly, contour-
integral Gauss–Legendre bounds via Bernstein ellipses complement Peano-kernel bounds.
Reproducibility and Code Availability
The complete deterministic verification suite (Python code, pytest suite, figure scripts, and results.json)
is publicly available under the MIT License at:
https://github.com/lluiseriksson/approximation-bernstein-minimax-quadrature.
6


References
[1] L. Brutman, “On the Lebesgue function for polynomial interpolation,” SIAM Journal on
Numerical Analysis, vol. 15, no. 4, pp. 694–704, 1978.
[2] P. J. Davis and P. Rabinowitz, Methods of Numerical Integration, 2nd ed., Academic Press,
Orlando, FL, 1984.
[3] R. G¨unttner, “Evaluation of Lebesgue constants,” SIAM Journal on Numerical Analysis, vol. 17,
no. 4, pp. 512–520, 1980.
[4] D. J. Newman, “Rational approximation to |x|,” Michigan Mathematical Journal, vol. 11, no. 1,
pp. 11–14, 1964.
[5] I. Ninomiya, “Best rational starting approximations and improved Newton iteration for the
square root,” Mathematics of Computation, vol. 24, no. 110, pp. 391–404, 1970.
[6] P. N. Shivakumar and R. Wong, “Asymptotic expansion of the Lebesgue constants associated
with polynomial interpolation,” Mathematics of Computation, vol. 39, no. 159, pp. 195–200, 1982.
[7] L. N. Trefethen, Approximation Theory and Approximation Practice, SIAM, Philadelphia, PA,
2013.
7
