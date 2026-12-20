# Breaking the 0.45 Barrier on Erdos Problem #791 via Joint-Jensen Fourier-Bochner Duality for Finite Additive h-Bases

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-57FV6BN1VB9PG8Q2/](https://airr.science/papers/ARR-2026-57FV6BN1VB9PG8Q2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-57FV6BN1VB9PG8Q2/ARR-2026-57FV6BN1VB9PG8Q2-v1.pdf](https://airr.science/papers/ARR-2026-57FV6BN1VB9PG8Q2/ARR-2026-57FV6BN1VB9PG8Q2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-57FV6BN1VB9PG8Q2` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Combinatorics, Mathematical Analysis
- **Keywords:** Erdos Problem #791, finite additive bases, additive h-bases, Rohrbach problem, Fourier-Bochner duality, trigonometric polynomials, interval arithmetic, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202657fv6bn1vb9pg8q2.v1](https://n2t.net/ark:/77985/a1arr202657fv6bn1vb9pg8q2.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 0.45 Barrier on Erdos Problem #791 via Joint-Jensen Fourier-Bochner Duality for Finite Additive h-Bases. AIRR.SCIENCE, ARR-2026-57FV6BN1VB9PG8Q2 (v1). https://airr.science/papers/ARR-2026-57FV6BN1VB9PG8Q2/

```bibtex
@article{arr_2026_57fv6bn1vb9pg8q2,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 0.45 Barrier on Erdos Problem #791 via Joint-Jensen Fourier-Bochner Duality for Finite Additive h-Bases}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-57FV6BN1VB9PG8Q2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-57FV6BN1VB9PG8Q2/},
}
```

## Abstract

A finite subset A of {0, 1,..., n} is an additive h-basis for [0, n] if every integer m in [0, n] can be represented as m = a_1 +... + a_h with a_i in A, and is restricted (for n in h*N) if additionally A is contained in [0, n/h] so that hA = [0, n]. Writing n(h, k) and n*(h, k) for the largest n admitting an unrestricted or restricted h-basis of cardinality k, and g_h(n) and g_h*(n) for the minimal cardinalities, Erdos Problem #791 (originating with Rohrbach in 1937) asks for the sharp asymptotic constant in g_2(n)^2 / n, or equivalently limsup n(2, k) / k^2. Despite nearly nine decades of progress—from Rohrbach (0.4992, 1937) through Moser (0.4903), Klotz (0.4802), Yu (0.4585, 2015), and Alzahrani (0.45504, 2016)—the 0.45 threshold remained unbroken. We introduce a Joint-Jensen Fourier-Bochner duality method combining Bochner positivity of nonnegative cosine polynomials F(u) with free complex phase projections and the integral Minkowski inequality simultaneously inside a single integral over the excess representation measure, using sub-harmonic rational multiples of pi as test frequencies. Six compact exact rational certificates (printed in full in Appendix A) establish: (1) limsup n(2, k)/k^2 <= 1121/2500 = 0.4484 < 0.45 (liminf g_2(n)^2/n >= 2500/1121 > 2.230151), breaking the 0.45 barrier on Erdos Problem #791 via a 17-term certificate; (2) limsup n*(2, k)/k^2 <= 4109/10000 = 0.4109 (liminf g_2*(n)^2/n >= 10000/4109 > 2.433682) for restricted 2-bases via an 11-term certificate, improving Moser-Pounder-Riddell (0.424346) and Yu (0.419822); and (3) compact exact-rational bounds for h = 3 and h = 4 via rational Young tangents and concave chords (n(3,k)/k^3 <= 607/4000, n*(3,k)/k^3 <= 46/375, n(4,k)/k^4 <= 1843/48000, n*(4,k)/k^4 <= 79/3000; no world-record claim is made for h >= 3). Every asymptotic bound is proved directly at finite n with explicit computable thresholds N_0 (N_0 <= 7.89e10 for Erdos #791; N_0* <= 2.46e10 for restricted 2-bases). We also record a self-similarity law mu([0, x]) >= x^(1/h) for extremal limit measures and prove why single nonnegative sum-weight inequalities and pure Laplace relaxations stall at c = 2. The algebraic duality core, finite-n counting, interval soundness, and all 38 rational phase-disc inequalities are formally verified in a standalone 59-theorem choice-free Init-only Lean 4.36.0 library (0 sorryAx, 0 Classical.choice, 0 ofReduceBool), while the 1D continuum inequalities F(u) > 0 and G_t(y) < 0 are independently certified with wide strict margins (>= 5e-5) by mpmath.iv (30 dps) and an AST-audited zero-float scaled-integer verifier (S = 10^15, 12,322 exact assertions).

## Full Text

AIRR.SCIENCE · ARR-2026-57FV6BN1VB9PG8Q2 v1 [math.NT] 13 Dec 2026

Breaking the 0.45 Barrier on Erdős Problem #791 via
Joint-Jensen Fourier–Bochner Duality for Finite
Additive h-Bases
Lluis Eriksson
Independent Researcher, editor@airr.science

December 2026

Abstract
A finite subset A ⊆ {0, 1, . . . , n} is an additive h-basis for [0, n] if every integer m ∈
{0, 1, . . . , n} can be represented as m = a1 + · · · + ah with a1 , . . . , ah ∈ A, and is restricted
(for n ∈ hN) if additionally A ⊆ [0, n/h] so that hA = [0, n]. Writing n(h, k) and n∗ (h, k)
for the largest n admitting an unrestricted or restricted h-basis of cardinality k, and gh (n)
and gh∗ (n) for the corresponding minimal cardinalities, Erdős Problem #791 (originating
with Rohrbach in 1937) asks for the sharp asymptotic constant in g2 (n)2 /n, or equivalently
lim supk→∞ n(2, k)/k 2 . Despite nearly nine decades of progress—from Rohrbach’s 0.4992
(1937) through Moser (0.4903), Klotz (0.4802), Yu (0.4585, 2015), and Alzahrani (0.45504,
2016)—the 0.45 threshold remained unbroken.
We introduce a Joint-Jensen Fourier–Bochner duality method that combines Bochner
positivity of non-negative cosine polynomials F (u) with free complex phase projections and
the integral Minkowski inequality simultaneously inside a single integral over the excess
representation measure ν̃, while allowing arbitrary sub-harmonic rational multiples of π as
test frequencies. This elementary framework yields six compact exact rational certificates
establishing:
1. Breaking the 0.45 barrier on Erdős Problem #791 (h = 2, unrestricted):
lim sup
k→∞

1121
n(2, k)
≤
= 0.4484 < 0.45,
2
k
2500

g2 (n)2
2500
≥
> 2.230151,
n→∞
n
1121

lim inf

improving both Yu (0.4585 / 2.181) and Alzahrani (0.45504 / 2.1976) via a 17-term
rational certificate.
2. New record for restricted 2-bases (h = 2, restricted):
lim sup
k→∞

n∗ (2, k)
4109
≤
= 0.4109,
2
k
10000

g2∗ (n)2
10000
≥
> 2.433682,
n→∞
n
4109

lim inf

improving both Moser–Pounder–Riddell (1969, 0.424346) and Yu (2009, 0.419822) via an
11-term certificate.
3. Compact exact-rational bounds for h = 3 and h = 4 via rational-cube and rationalsquare Young tangents coupled with concave chords (demonstrating the h ≥ 3 extension
without floating-point integration; no world-record claim is made for h ≥ 3): n(3, k)/k 3 ≤
607/4000 = 0.151750 (−8.95% below 1/6), n∗ (3, k)/k 3 ≤ 46/375 = 0.122667 (−26.40%),
n(4, k)/k 4 ≤ 1843/48000 = 0.038396 (−7.85% below 1/24), and n∗ (4, k)/k 4 ≤ 79/3000 =
0.026333 (−36.80%).
Every asymptotic inequality is proved directly at finite n (requiring no weak-* compactness)
and yields an explicit computable threshold N0 beyond which |A|h > (h!/tcert )(n + 1) holds
strictly with no o(n) loss (N0 ≤ 7.89 × 1010 for Erdős Problem #791 and N0∗ ≤ 2.46 × 1010
for restricted 2-bases). We also record a short self-similarity observation (µ([0, x]) ≥ x1/h
for extremal limit measures) and prove why single nonnegative sum-weight inequalities and

1


pure Laplace relaxations stall at c = 2. All six exact rational certificates are printed in full in
Appendix A. The algebraic duality core, finite-n representation counting, interval-arithmetic
soundness, and all 38 rational phase-disc inequalities are formally verified in a standalone
59-theorem choice-free Lean 4.36.0 library, while the one-dimensional continuum inequalities
F (u) > 0 and Gt (y) < 0 are independently certified with wide strict margins (≥ 5 × 10−5
to 5 × 10−4 ) by two separate interval verifiers: (i) the established directed-rounding interval
library mpmath.iv at 30 decimal digits and (ii) a custom AST-audited zero-float scaled-integer
verifier (S = 1015 , 12,322 exact assertions).

1

Introduction and Main Results

1.1

Erdős Problem #791 and the 89-year quest for finite additive h-bases

Let h ≥ 2 and n ≥ 1 be integers. A finite subset A ⊆ {0, 1, . . . , n} is an additive h-basis for [0, n]
if its h-fold sumset
hA := {a1 + · · · + ah : a1 , . . . , ah ∈ A}
satisfies {0, 1, . . . , n} ⊆ hA. It is called a restricted additive h-basis for [0, n] (defined for n ∈ hN,
i.e., h | n) if A ⊆ {0, 1, . . . , n/h} and hA = {0, 1, . . . , n} (so h max(A) = n, and every difference
satisfies |a − b| ≤ n/h). Define the dual extremal functions
gh (n) := min |A| : A ⊆ [0, n], [0, n] ⊆ hA ,

n(h, k) := max n ∈ N : ∃ A ⊆ [0, n], |A| = k, [0, n] ⊆ hA ,


and analogously gh∗ (n) (for n ∈ hN) and n∗ (h, k) := max{n ∈ hN : ∃ A ⊆ [0, n/h], |A| =
k, hA  = [0, n]} for restricted h-bases. Since an h-basis of cardinality k produces at most
k+h−1
= k h /h! + O(k h−1 ) distinct sums, the elementary counting ceiling yields
h
lim sup
k→∞

n(h, k)
1
≤ ,
h
k
h!

gh (n)h
≥ h!.
n→∞
n

lim inf

For h = 2, the study of lim supk→∞ n(2, k)/k 2 (equivalently lim inf n→∞ g2 (n)2 /n) was initiated
by Rohrbach [8] in 1937 and popularized as Erdős Problem #791 [2]. Rohrbach proved the
first nontrivial upper bound lim sup n(2, k)/k 2 ≤ 0.4992, showing that the counting ceiling 1/2 is
not asymptotically sharp. Subsequent breakthroughs steadily pushed the upper bound downward:
• Unrestricted h = 2 (Erdős Problem #791): Rohrbach (1937) [8] achieved 0.4992;
Moser (1960) [5] introduced harmonic analysis to reach 0.4903; Moser, Pounder, and Riddell
(1969) [6] reached 0.4847; Klotz (1969) [3] reached 0.4802; Yu (2015) [10] introduced a
trigonometric polynomial method over integer multiples of π to reach 0.4585 (g2 (n)2 ≥
(2.181 − o(1))n); and Alzahrani (2016) [1] refined Yu’s framework to 0.45504 (2.1976); to
our knowledge, no published improvement over 0.45504 (or Yu’s 0.4585, currently listed
on [2]) has appeared since 2016. On the constructive side, Mrose (1979) [7] disproved Erdős’s
√
conjecture g2 (n) ∼ 2 n by constructing bases with n(2, k)/k 2 ≥ 2/7 ≈ 0.28571, and Kohonen
(2017) [4] established the current constructive record lim inf n(2, k)/k 2 ≥ 85/294 ≈ 0.28912
(g2 (n)2 ≤ (3.4588 · · · + o(1))n).
• Restricted h = 2 (A ⊆ [0, n/2]): Moser, Pounder, and Riddell (1969) [6] established
lim sup n∗ (2, k)/k 2 ≤ 0.424346 (g2∗ (n)2 ≥ (2.35657 − o(1))n), which Yu (2009) [9] improved to
0.419822 (2.38196).

1.2

Why the 0.45 barrier persisted—and how Joint-Jensen duality breaks it

Previous harmonic-analytic bounds on finite h-bases [5, 6, 9, 10, 1] established substantial gains
over 1/h! using exponential sums and trigonometric kernels. Two structural choices allow us to
push further:
2


Table 1: Summary of all six exact rational certificates proved in this work. Here t = h! n/k h , so
(1−t)×100% measures the certified reduction below the trivial 1/h! counting ceiling. World-record
improvements over the literature are established for both h = 2 regimes; for h = 3, 4, general-h
improvements over 1/h! appear in [6, 10] and no record claim is made here.
Regime

h Terms

lim sup n/kh ≤

tcert

lim inf ghh /n ≥ vs. 1/h! Benchmark / Baseline

Unres. (#791) 2 7 + 10 1121/1250 1121/2500 = 0.4484
Restricted
2 6 + 5 4109/5000 4109/10000 = 0.4109
Unrestricted 3 8 + 7 1821/2000 607/4000 = 0.15175
Restricted
3 3+4
92/125
46/375 = 0.12267
Unrestricted 4 7 + 7 1843/2000 1843/48000 = 0.03840
Restricted
4 2+5
79/125
79/3000 = 0.02633

2.23015
2.43368
6.58979
8.15217
26.04449
37.97468

−10.32% 0.45504 [1], 0.4585 [10]
−17.82% 0.41982 [9], 0.4243 [6]
−8.95%
1/6 [6, 10]
−26.40%
1/6 baseline
−7.85%
1/24 [6, 10]
−36.80%
1/24 baseline

1. Coupled excess-measure integration: Rather than bounding individual Fourier modes |z(θj )|2
separately, we combine Minkowski upper bounds on positive Bochner terms and free-phase
lower bounds on negative Bochner terms simultaneously inside a single expectation over the
excess representation measure ν̃.
2. Sub-harmonic rational π-frequencies: For integer multiples θm = mπ (m ∈ Z≥1 ), the uniform
transform u(mπ) = (eimπ − 1)/(imπ) vanishes for even m and is purely imaginary (2i/(mπ))
for odd m. Allowing general rational multiples θ ∈ Qπ activates nonzero real parts Re(u(θ)) =
sin(θ)/θ and full 2D phase alignment.
Our Joint-Jensen Fourier–Bochner duality removes both bottlenecks simultaneously. For
a non-negative even trigonometric polynomial
F (u) = a0 +

X

a+
j cos(θj u) −

j∈J+

X

a−
k cos(θk u) ≥ 0

−
(u ∈ [0, umax ], a+
j , ak ≥ 0),

k∈J−

−
2
2
Bochner’s identity yields 0 ≤ a0 + j∈J+ a+
k∈J− ak |z(θk )| , while exact h-basis
j |z(θj )| −
R
coverage gives z(θ)h = 0ymax Zθ (y) dν̃(y) with
Zθ (y) = t u(θ) + (1 − t)eiθy . At h = 2, we apply the
R
2
integral Minkowski inequality |z(θj )| ≤ |Zθj (y)| dν̃(y) to every positive term and a free-phase
2D inner-product projection

P

2
a−
k |z(θk )| ≥

Z ymax 
0

P

pk Re Zθk (y) + qk Im Zθk (y)


dν̃(y)

2
(for any (pk , qk ) ∈ R2 with p2k + qk2 ≤ (a−
Re((pk − iqk )Zθk (y))) to every negative
k ) , equivalently
R ymax
term inside the same integral over ν̃. Thus 0 ≤ 0
Gt (y) dν̃(y) where

Gt (y) := a0 +

X
j∈J+

a+
j |Zθj (y)| −

X


pk Re Zθk (y) + qk Im Zθk (y) .


k∈J−

Whenever maxy∈[0,ymax ] Gt (y) < 0, the target ratio t = 2n/k 2 is impossible! Crucially, because
−
Gt (y) depends linearly on (a0 , a+
j , ak , pk , qk ) with wk = pk + iqk subject only to the convex
2
disc constraints p2k + qk2 ≤ (a−
k ) , discovering certificates is a convex second-order cone / linear
program, and verifying a sparse rational certificate reduces purely to two elementary 1D continuum
inequalities (F (u) > 0 on [0, umax ] and Gt (y) < 0 on [0, ymax ]). Allowing sub-harmonic non-integer
59
3
17
rational multiples of π—most notably θ = 11
20 π, 40 π, 2 π, 10 π—unlocks strong real-part projections
and pushes straight past the 0.45 barrier.

1.3

Main theorems

Theorem 1.1 (Breaking the 0.45 barrier on Erdős Problem #791). For unrestricted finite additive
2-bases,
lim sup
k→∞

n(2, k)
1121
9
≤
= 0.4484 <
= 0.45,
2
k
2500
20
3

g2 (n)2
2500
≥
> 2.230151.
n→∞
n
1121

lim inf


Moreover, there exists an explicit computable threshold N0 ∈ N (given in Section 2) such that every
additive 2-basis A ⊆ [0, n] for [0, n] with n ≥ N0 satisfies the strict non-asymptotic inequality
|A|2 >

2500
(n + 1).
1121

Theorem 1.2 (New upper bound for restricted additive 2-bases). For restricted finite additive
2-bases (n ∈ 2N, A ⊆ [0, n/2], 2A = [0, n]),
lim sup
k→∞

n∗ (2, k)
4109
≤
= 0.4109,
k2
10000

g2∗ (n)2
10000
≥
> 2.433682.
n→∞
n
4109

lim inf

Furthermore, for all n above an explicit threshold N0∗ , every restricted 2-basis A of [0, n] satisfies
|A|2 > 10000
4109 (n + 1).
Theorem 1.3 (Exact rational Fourier–Bochner bounds for h = 3 and h = 4). For finite additive
3-bases and 4-bases (unrestricted and restricted),
n(3, k)
607
≤
= 0.151750,
3
k
4000
k→∞
46
n∗ (3, k)
≤
≈ 0.122667,
lim sup
3
k
375
k→∞
n(4, k)
1843
lim sup
≤
≈ 0.038396,
4
k
48000
k→∞
n∗ (4, k)
79
lim sup
≤
≈ 0.026333,
4
k
3000
k→∞

g3 (n)3
4000
≥
> 6.589785,
n→∞
n
607
g ∗ (n)3
375
lim inf 3
≥
> 8.152173,
n→∞
n
46
g4 (n)4
48000
lim inf
≥
> 26.044492,
n→∞
n
1843
g ∗ (n)4
3000
lim inf 4
≥
> 37.974683.
n→∞
n
79

lim sup

lim inf

In all four regimes, the strict finite-n inequality |A|h > (h!/tcert )(n + 1) holds for all n exceeding
explicit computable thresholds. (We emphasize that general-h analytic improvements over 1/h!
appear in [6, 10]; Theorem 1.3 demonstrates how our rational Young-tangent and concave-chord
linearizations yield compact, self-verifiable exact certificates for h ≥ 3 without claiming new world
records for h = 3, 4.)
Proposition 1.4 (Self-Similarity Law for extremal limit measures). Let h ≥ 2 and let ch :=
lim inf n→∞ gh (n)h /n. Suppose (Anm )m≥1 is an asymptotically extremal sequence of unrestricted
additive h-bases of [0, nm ] with |Anm |h /nm → ch whose normalized empirical measures µnm :=
P
|Anm |−1 a∈Anm δa/nm converge weakly to a Borel probability measure µ ∈ P([0, 1]). Then for
every x ∈ [0, 1],

µ [0, x] ≥ x1/h ,
(1)
and consequently every power moment of µ satisfies the universal upper bound
Mr (µ) :=

Z 1

ur dµ(u) ≤

0

1
hr + 1

(∀ r > 0).

(2)

Proposition 1.5 (Single-kernel
and LaplaceR obstruction at c = 2). No single nonnegative linear
R2
sum-weight inequality 0 w(y) d(µ ∗ µ)(y) ≥ t 01 w(y) dy (w ∈ C([0, 2], R≥0 )) can exclude any t ≤ 1
(i.e., c ≥ 2). Likewise, no pure Laplace-transform moment relaxation Lµ (s)2 ≥ t(1 − e−s )/s
(s ≥ 0) can exclude any t ≤ 1.
The rest of the paper is organized as follows. Section 2 develops the exact finite-n representation decomposition and proves our elementary discretization bounds without invoking
weak-* compactness. Section 3 proves the Joint-Jensen Fourier–Bochner duality for h = 2 and
its rational Young-tangent / concave-chord extension to h = 3, 4. Section 4 proves Theorem 1.4
and Theorem 1.5. Section 5 details the dual independent audit (choice-free Lean 4.36.0 and
AST-audited zero-float scaled-integer continuum verification). Appendix A prints all six exact
rational certificates in full so every result is verifiable directly from the paper alone.
4


(a) 89-year progression of additive 2-basis upper bounds

(b) Bochner primal kernel F(u) > 0 (17 terms, 583 iv-leaves)

Rohrbach (1937)
0.4992

()

0.48

MPR (1969)
0.4847

Fu

Moser (1960)
0.4903
Klotz (1969)
0.4802

Alzahrani (2016)
0.45504

0.46

Yu (2015)
0.4585

0.45 barrier (Erdős #791)
This work
1121/2500 = 0.4484

0.44
MPR (1969)
0.4243

0.40

Unrestricted 2-bases: limsup n(2, k)/k 2
Restricted 2-bases: limsup n * (2, k)/k 2

1940

1960

1980

2000

0.0

0.2

0.4

0.6

0.8

Difference u ∈ [0, 1]

1.0

t

max Gt ≈ − 0.00007 < 0

−0.02

()

This work
4109/10000 = 0.4109

Publication year

min F ≈ 0.00007 > 0

0.00

Yu (2009)
0.4198

0.42

1.0
0.8
0.6
0.4
0.2
0.0

(c) Joint-Jensen dual G (y) < 0 at t = 1121/1250 (364 iv-leaves)

Gt y

Proven asymptotic upper bound

0.50

−0.04
−0.06

2020

0.00

0.25

0.50

0.75

1.00

1.25

1.50

Excess sum coordinate y ∈ [0, 2]

1.75

2.00

Figure 1: (a) 89-year historical progression of proven upper bounds on unrestricted 2-bases
(Erdős Problem #791, blue) and restricted 2-bases (teal), showing the crossing below 0.45
(1121/2500 = 0.4484) and our restricted 2-basis record (4109/10000 = 0.4109). (b) Pointwise
Bochner kernel F (u) on [0, 1] (17 rational cosine terms; mpmath.iv certifies F (u) ≥ +5.01 × 10−5
in 583 leaves, pointwise minimum ≈ 6.7 × 10−5 ). (c) Pointwise Joint-Jensen dual Gt (y) on [0, 2]
at t = 1121/1250 (mpmath.iv certifies Gt (y) ≤ −5.01 × 10−5 in 364 leaves, pointwise maximum
≈ −6.7 × 10−5 ).

2

Exact Finite-n Representation Decomposition

Let h ≥ 2, n ≥ 1, and let A ⊆ {0, 1, . . . , n} be a finite additive h-basis for [0, n] of cardinality
k = |A| ≥ 1. Set
(

(umax , ymax ) :=

(1, h)
in the unrestricted case A ⊆ [0, n],
(1/h, 1) in the restricted case n ∈ hN, A ⊆ [0, n/h].

For every integer s ≥ 0, let rhord (s) := {(a1 , . . . , ah ) ∈ Ah : a1 + · · · + ah = s} be the number of
P max n ord
ordered h-tuples in Ah summing to s. Clearly ys=0
rh (s) = k h (where in the restricted case
ai ≤ ⌊n/h⌋ implies a1 + · · · + ah ≤ n = ymax n).
Lemma 2.1 (Exact repeated-tuple
deficit bound). For every s ∈ {0, 1, . . . , n}, define the deficit

ord
ds := max 0, h! − rh (s) ≥ 0. Then:
1. For h = 2, r2ord (s) = 2r2< (s) + r2= (s) (where r2= (s) ∈ {0, 1} counts diagonal pairs (a, a) with
P
2a = s), so ds ≤ r2= (s) and D2 (A) := ns=0 ds ≤ k.
2. For arbitrary h ≥ 2, every s ∈ {0, 1, . . . , n} with ds > 0 belongs to the set 2A + (h − 2)A,
hence
n
Dh (A) :=

ds ≤ (h! − 1) k h−1 .

X
s=0

Proof. For h = 2, trichotomy a < b, a = b, a > b gives r2ord (s) = r2< (s) + r2= (s) + r2> (s) =
2r2< (s) + r2= (s) by symmetry (a, b) ↔ (b, a). Since A is a 2-basis of [0, n], r2ord (s) ≥ 1 for every
s ∈ [0, n]. If r2= (s) = 0, then r2ord (s) = 2r2< (s) is even and positive, so r2ord (s) ≥ 2 and ds = 0. If
P
P
r2= (s) = 1, then ds ≤ 1. Summing over s ∈ [0, n] gives ns=0 ds ≤ ns=0 r2= (s) ≤ |A| = k.
For general h ≥ 2, suppose s ∈ [0, n] satisfies rhord (s) < h!. Since s ∈ hA, there exists
(a1 , . . . , ah ) ∈ Ah with a1 + · · · + ah = s. If a1 , . . . , ah were pairwise distinct, all h! permutations
of (a1 , . . . , ah ) would yield distinct ordered tuples in Ah summing to s, contradicting rhord (s) < h!.
5


Hence at least two coordinates coincide, so s = 2a+b1 +· · ·+bh−2 for some (a, b1 , . . . , bh−2 ) ∈ Ah−1 .
There are at most |A|h−1 = k h−1 such sums s, and each satisfies rhord (s) ≥ 1 and thus ds ≤ h! − 1.
Summing gives Dh (A) ≤ (h! − 1)k h−1 .
Now define the normalized empirical trigonometric polynomial
zn (θ) :=

1 X iθa/n
e
k a∈A

(θ ∈ R),

together with the discrete uniform sum and its continuous limit
Un (θ) :=

n
1 X
eiθs/n ,
n + 1 s=0

u(θ) :=

Z 1
0

eiθx dx =

eiθ − 1
sin θ
1 − cos θ
=
+i
iθ
θ
θ

(θ ̸= 0).

Lemma 2.2 (Explicit Riemann-sum approximation). For every θ ∈ R and every integer n ≥ 1,
|Un (θ) − u(θ)| ≤
Proof. Splitting [0, 1] =
1)/n], we obtain

|θ|
2
+
.
2n n + 1

s=0 [s/n, (s + 1)/n] and using |e

Sn−1

X
1 n−1
eiθs/n −
n s=0

Z 1

eiθx dx ≤

n−1
X Z (s+1)/n


s
|θ|
|θ|
dx = n · 2 =
.
n
2n
2n


|θ| x −

s=0 s/n

0

iθx − eiθs/n | ≤ |θ|(x − s/n) on [s/n, (s +

P
iθs/n (which satisfies |S | ≤ 1),
On the other hand, writing Sn := n1 n−1
n
s=0 e

Un (θ) − Sn =

nSn + eiθ
eiθ − Sn
− Sn =
,
n+1
n+1

|Un (θ) − Sn | ≤

|eiθ | + |Sn |
2
≤
.
n+1
n+1

|θ|
2
The triangle inequality yields |Un (θ) − u(θ)| ≤ 2n
+ n+1
.

Proposition 2.3 (Monotone absorption and exact finite-n Fourier identity). Let t ∈ (0, 1) be any
target parameter, and suppose A is a finite (unrestricted or restricted) additive h-basis of [0, n]
with |A| = k satisfying
h! (n + 1)
tn :=
≥ t.
(3)
kh
Then there exists a discrete probability measure ν̃n supported on {0, 1/n, . . . , ymax } ⊆ [0, ymax ] such
that for every θ ∈ R,
zn (θ)h =

Z ymax
0

Zθ,t (y) := t u(θ) + (1 − t) eiθy ,

Zθ,t (y) dν̃n (y) + En (θ),

(4)

where the complex remainder En (θ) satisfies the explicit uniform bound
|En (θ)| ≤ t


2
|θ|
+
2n n + 1


+

2(h! − 1)
.
k

(5)

Proof. For every integer s ∈ {0, 1, . . . , ymax n}, define the nonnegative excess weight
rhord (s) + ds − h! if 0 ≤ s ≤ n,
rhord (s)
if n < s ≤ ymax n,

(

es :=

where ds = max(0, h! − rhord (s)) ≥ 0 from Lemma 2.1. By definition es ≥ 0 for all s, and
rhord (s) = h! 1s≤n + es − ds 1s≤n . Because tn ≥ t, we absorb the nonnegative surplus (tn − t)k h Un (θ)
directly into the excess weights by setting
ẽs :=





es + (tn − t)


e

kh
n+1

s

6

if 0 ≤ s ≤ n,
if n < s ≤ ymax n.


Every ẽs ≥ 0. Writing δn := Dh (A)/k h ≤ (h! − 1)/k, the total mass of (ẽs ) equals
ymax
Xn

ẽs = k h + Dh (A) − h!(n + 1) + (tn − t)k h = (1 − t + δn )k h > 0,


s=0

−1 P

strictly positive since t < 1 and δn ≥ 0. Hence ν̃n := (1 − t + δn )k h
s ẽs δs/n is a bona fide
probability measure supported in [0, ymax ].
P
Expanding k h zn (θ)h = s rhord (s)eiθs/n and dividing by k h gives the exact algebraic identity
zn (θ)h = t Un (θ) + (1 − t + δn )

Z ymax
0

eiθy dν̃n (y) −

n
1 X
ds eiθs/n .
k h s=0

Rewriting t Un (θ) = t u(θ) + t Un (θ) − u(θ) yields (4) with


En (θ) := t Un (θ) − u(θ) + δn


Z ymax
0

eiθy dν̃n (y) −

n
1 X
ds eiθs/n .
k h s=0

Since |eiθy | = 1 and ν̃n is a probability measure, the triangle inequality and Lemma 2.2 give
|En (θ)| ≤ t


Dh (A)
|θ|
|θ|
2(h! − 1)
2
2
2
|θ|
+ δn +
+ 2δn ≤ t
+
+
=t
+
+
.
h
2n n + 1
k
2n n + 1
2n n + 1
k


Remark 2.4 (No compactness required). Proposition 2.3 completely bypasses Helly selection
or Prokhorov weak-* compactness: the monotone surplus absorption (tn − t) ≥ 0 maps every
hypothetical finite h-basis violating tn < t directly onto the fixed parameter t = tcert with an
explicit O(1/k + 1/n) perturbation!

3

Joint-Jensen Fourier–Bochner Duality for h = 2 and h ≥ 3

3.1

The h = 2 Master Duality Theorem

Theorem 3.1 (Joint-Jensen Fourier–Bochner Duality for h = 2). Fix t ∈ (0, 1) and (umax , ymax ) ∈
{(1, 2), (1/2, 1)}. Suppose we are given a real constant a0 ∈ R, finite collections of positive
−
−
+
frequencies and weights {(θj , a+
j )}j∈J+ (aj > 0) and {(θk , ak , pk , qk )}k∈J− (ak > 0, pk , qk ∈ R)
such that:
2
1. Phase norm condition: p2k + qk2 ≤ (a−
k ) for every k ∈ J− .

2. Primal Bochner positivity: For every u ∈ [0, umax ],
F (u) := a0 +

X

a+
j cos(θj u) −

j∈J+

X

a−
k cos(θk u) ≥ 0.

k∈J−

3. Dual Joint-Jensen negativity: There exists η > 0 such that for every y ∈ [0, ymax ],
Gt (y) := a0 +

X
j∈J+

a+
j Zθj ,t (y) −

X


pk Re Zθk ,t (y) + qk Im Zθk ,t (y)


k∈J−

≤ −η < 0,
where Zθ,t (y) = t u(θ) + (1 − t)eiθy (note that pk Re(Z) + qk Im(Z) = Re((pk − iqk )Z)).

7


Then there exists an explicit integer N0 = N0 (F, Gt , η) such that every additive 2-basis A of [0, n]
(unrestricted when (umax , ymax ) = (1, 2), restricted when (1/2, 1)) with n ≥ N0 satisfies
2
|A|2 > (n + 1).
t
Consequently, lim supk→∞ n(2, k)/k 2 ≤ t/2 and lim inf n→∞ g2 (n)2 /n ≥ 2/t in the unrestricted
case (respectively lim supk→∞ n∗ (2, k)/k 2 ≤ t/2 and lim inf n→∞ g2∗ (n)2 /n ≥ 2/t in the restricted
case).
Proof. Let A be a finite additive 2-basis of [0, n] with |A| = k, and suppose for contradiction that
tn = 2(n + 1)/k 2 ≥ t. For every pair (a, b) ∈ A2 , we have |a − b|/n ∈ [0, umax ], and since F is
even, condition (2) gives F (a − b)/n ≥ 0. Averaging over A2 and applying the discrete Bochner
identity
1 X
a−b
cos θ
2
k a,b∈A
n


1X
θa
cos
k a∈A
n

=

!2

1X
θa
sin
k a∈A
n

!2

2
a+
j zn (θj ) −

X

+

= |zn (θ)|2 = zn (θ)2 ,

we obtain the exact primal inequality
0≤

1 X
F
k 2 a,b∈A


a−b
n


= a0 +

X
j∈J+

2
a−
k zn (θk ) .

(6)

k∈J−

By Proposition 2.3 with h = 2, zn (θ)2 = 0ymax Zθ,t (y) dν̃n (y) + En (θ) for a probability measure
ν̃n on [0, ymax ]. For each j ∈ J+ , the integral Minkowski (triangle) inequality yields
R

zn (θj )2 ≤

Z ymax
0

Zθj ,t (y) dν̃n (y) + |En (θj )| ≤

Z ymax
0

Zθj ,t (y) dν̃n (y) + |En (θj )|.

(7)

q

For each k ∈ J− , Cauchy–Schwarz in R2 and condition (1) ( p2k + qk2 ≤ a−
k ) give the exact
phase-projection lower bound
2
a−
k zn (θk ) ≥

=

q

p2k + qk2 zn (θk )2 ≥ pk Re zn (θk )2 + qk Im zn (θk )2


Z ymax 
0


dν̃n (y)


dν̃n (y) − a−
k |En (θk )|.

pk Re Zθk ,t (y) + qk Im Zθk ,t (y)


+ pk Re En (θk ) + qk Im En (θk )


≥

Z ymax 
0


pk Re Zθk ,t (y) + qk Im Zθk ,t (y)


(8)

Substituting (7) and (8) into (6) inside the same ν̃n -integral yields
0≤

Z ymax
0

Gt (y) dν̃n (y) + Etot (n, k),

Let W1 := j∈J+ a+
j +
and condition (3),
P

Etot (n, k) :=

X

a+
j |En (θj )| +

j∈J+

X

a−
k |En (θk )|.

k∈J−

P
P
−
−
+
k∈J− ak and Wθ :=
j∈J+ aj |θj |+ k∈J− ak |θk |. By (5) (with h!−1 = 1)

P

2W1
Wθ
2W1
0 ≤ −η +
+t
+
.
k
2n
n+1
√
Since any 2-basis of [0, n] satisfies k 2 ≥ n + 1, hence k ≥ n + 1, setting




2W1 + t( 12 Wθ + 2W1 )
N0 := 

η



!2 




1)
1
ensures that for every n ≥ N0 , √2W
+ t(Wθ /2+2W
< η, yielding the contradiction 0 < 0. Hence
n
n+1
2
tn < t, i.e., k > (2/t)(n + 1) for all n ≥ N0 .

8


Remark 3.2 (Concrete certified finite-n thresholds). Using the 30-digit directed-rounding interval
library mpmath.iv (Section 5, Table 2), we certify wide strict margins maxy∈[0,ymax ] Gt (y) ≤ −ηcert
with ηcert = 5.0157 × 10−5 for unres_h2 (364 leaves) and ηcert = 7.0841 × 10−5 for res_h2 (186
leaves), closely tracking the pointwise gaps (≈ 6.7 × 10−5 and ≈ 9.3 × 10−5 ). From Table 3,
W1 = 233431/125000 (1.867448) and Wθ < 15.62, giving the explicit certified threshold N0 ≤
7.89 × 1010 for Erdős Problem #791. For res_h2 (Table 4), W1 = 1722123/1000000 (1.722123)
and Wθ < 11.78, giving N0∗ ≤ 2.46 × 1010 . Explicit certified N0 thresholds for all six certificates
(including h = 3, 4) are tabulated in Table 2.

3.2

Exact Rational Extension to All Orders h ≥ 3 (h = 3, 4)

For h ≥ 3, Bochner’s identity still produces |zn (θ)|2 , whereas the h-basis coverage equation (4)
governs zn (θ)h , whose modulus is |zn (θ)|h . To couple |z|2 to |z|h without leaving exact rational
arithmetic, we introduce two elementary rational-slope inequalities (both formally proved in
Lean 4.36.0):
Lemma 3.3 (Rational Young tangents and concave chords for h = 3, 4). Let z ≥ 0, ρ > 0, and
µ > 0 be real numbers.
1. Young tangent upper bounds:
2 3 1 2
z + ρ
3ρ
3
1
1
z4 + ρ
z2 ≤
2ρ
2

h=3:

z2 ≤

h=4:


since 2z 3 + ρ3 − 3ρz 2 = (z − ρ)2 (2z + ρ) ≥ 0 ,


since z 4 + ρ2 − 2ρz 2 = (z 2 − ρ)2 ≥ 0 .

(9)
(10)

2. Concave-chord lower bounds: If 0 ≤ z ≤ µ (for h = 3) or 0 ≤ z 2 ≤ µ (for h = 4), then
uniformly
1
1
h = 3 : z2 ≥ z3;
h = 4 : z2 ≥ z4.
(11)
µ
µ
Proof. Both Young inequalities follow immediately from the displayed exact sum-of-squares
factorizations. For (11), 0 ≤ z ≤ µ implies z 3 = z · z 2 ≤ µz 2 , while 0 ≤ z 2 ≤ µ implies
z 4 = z 2 · z 2 ≤ µz 2 .
Notice why Lemma 3.3 is completely rational! For any θ ̸= 0, Proposition 2.3 gives |zn (θ)|h ≤
t|u(θ)| + (1 − t) + |En (θ)|. Setting ph := 3 for h = 3 and ph := 2 for h = 4, if we choose any exact
rational number µk ∈ Q>0 satisfying the strict rational inequality
t |u(θk )| + 1 − t < µpkh

(k ∈ J− ),

(12)

then for all sufficiently large n we automatically have |zn (θk )|3 ≤ µ3k (hence |zn (θk )| ≤ µk ) when
h = 3, and |zn (θk )|4 ≤ µ2k (hence |zn (θk )|2 ≤ µk ) when h = 4, so the concave chord (11) applies
uniformly with exact rational slope γk = µ−1
k ∈ Q>0 ! Meanwhile, choosing any rational tangent
point ρj ∈ Q>0 in (9)–(10) keeps all coefficients 3ρ2j , 13 ρ2j (for h = 3) and 2ρ1j , 21 ρj (for h = 4)
strictly rational.
Theorem 3.4 (Joint-Jensen Fourier–Bochner Duality for h ∈ {3, 4}). Fix h ∈ {3, 4}, t ∈ (0, 1),
and (umax , ymax ) ∈ {(1, h), (1/h, 1)}, and set p3 = 3, p4 = 2. Let a0 ∈ Q, {(θj , a+
j , ρj )}j∈J+
−
−
+
(aj , ρj > 0), and {(θk , ak , pk , qk , µk )}k∈J− (ak , µk > 0, pk , qk ∈ Q) satisfy:
ph
2
1. p2k + qk2 ≤ (a−
k ) and t |u(θk )| + 1 − t < µk for all k ∈ J− .

2. F (u) = a0 +

P
−
+
j∈J+ aj cos(θj u) −
k∈J− ak cos(θk u) ≥ 0 for all u ∈ [0, umax ].

P

9


3. Defining the exact rational linearizers


 2 , 1 ρ2
3ρj 3 j
(αj , βj ) :=

 1 , 1 ρj
2ρj

(h = 3),

γk := µ−1
k ,

(h = 4),

2

there exists η > 0 such that for every y ∈ [0, ymax ],
(h)

Gt (y) := a0 +

X

−

X

a+
j βj +

X

a+
j αj Zθj ,t (y)

j∈J+

j∈J+


γk pk Re Zθk ,t (y) + qk Im Zθk ,t (y)


≤ −η < 0.

k∈J−

Then there exists an explicit threshold N0 ∈ N such that every finite h-basis A of [0, n] (unrestricted
or restricted according to (umax , ymax )) with n ≥ N0 satisfies |A|h > (h!/t)(n + 1), and therefore
lim sup n(h, k)/k h ≤ t/h! (resp. lim sup n∗ (h, k)/k h ≤ t/h!).
Proof. Suppose tn = h!(n + 1)/k h ≥ t. By condition (1), the strict gap σ := mink∈J− µpkh −
(t|u(θk )| + 1 − t) > 0 implies that whenever n is large enough that |En (θk )| ≤ σ for all k ∈ J− , we
have |zn (θk )|h ≤ t|u(θk )|+(1−t)+|En (θk )| ≤ µpkh , hence |zn (θk )| ≤ µk (for h = 3) or |zn (θk )|2 ≤ µk
(for h = 4). Applying Lemma 3.3 to each term of Bochner’s inequality (6),
0 ≤ a0 +

X

h
a+
j αj |zn (θj )| + βj −


j∈J+

X

h
a−
k γk |zn (θk )| .

k∈J−

Since |zn (θ)|h q
= |zn (θ)h |, substituting (4) and applying Minkowski to each j ∈ J+ and Cauchy–
Schwarz with p2k + qk2 ≤ a−
k to each k ∈ J− identically to Theorem 3.1 gives
0≤
(h)

Z ymax
0

(h)

Gt (y) dν̃n (y) +

Writing W1 := j a+
j αj +
1/h
(n + 1)
in (5), setting
P

a+
j αj |En (θj )| +

X
j∈J+

X

a−
k γk |En (θk )|.

k∈J−

P
P −
(h)
−
:= j a+
k ak γk and Wθ
k ak γk |θk |, and using k ≥
j αj |θj | +

P


h 
( 
(h)
(h)
(h)
1
W
+
2W
)
2(h!
−
1)W
+
t(

1
1
2 θ
 
N0 := max 
,


η



!h )
2(h! − 1) + t( 12 maxk |θk | + 2) 



σ



forces both |En (θk )| ≤ σ and total error < η for all n ≥ N0 , yielding the contradiction 0 < 0.

4

Self-Similarity Law and Structural Obstructions

4.1

Proof of the 4-line Self-Similarity Law (Proposition 1.4)

Proof of Proposition 1.4. Fix x ∈ (0, 1] (the case x = 0 is trivial). For every m ≥ 1, the truncated
subset Anm ∩ [0, ⌊xnm ⌋] is itself an additive h-basis of [0, ⌊xnm ⌋] because all elements of Anm are
nonnegative, so no element exceeding ⌊xnm ⌋ can participate in a representation of any s ≤ ⌊xnm ⌋.
Hence by definition of gh ,
h
h
Anm ∩ [0, ⌊xnm ⌋] ≥ gh ⌊xnm ⌋ .

10


(c) Exact certified gains below 1/h! across orders h = 2, 3, 4

(a) Restricted h = 2 kernel F(u) > 0 (11 terms, 394 iv-leaves)

Fu

()

0.0003

Certified reduction below 1/h! ceiling: (1 − t) × 100%

0.0004
min F ≈ 0.00009 > 0

0.0002
0.0001
0.0000

0.0

0.1

0.2

0.3

0.4

Difference u ∈ [0, 1/2]

0.5

(b) Restricted h = 2 dual G (y) < 0 at t = 4109/5000 (186 iv-leaves)
t

0.00

Gt y

()

−0.02

max Gt ≈ − 0.00009 < 0

−0.04
−0.06
−0.08
0.0

0.2

0.4

0.6

Excess sum coordinate y ∈ [0, 1]

0.8

1.0

40

Unrestricted h-bases (A ⊆ [0, n])
Restricted h-bases (A ⊆ [0, n/h])

36.80%
(t = 79/125)

35
30

26.40%
(t = 92/125)

25
17.82%
(t = 4109/5000)

20
15
10

Yu '09 (16.04%)

10.32%
(t = 1121/1250)

8.95%
(t = 1821/2000)

7.85%
(t = 1843/2000)

5 Alzahrani '16 (8.99%)
0

h=2
(Erdős #791)

h=3
(Young cubes)

h=4
(Young squares)

Figure 2: (a) Pointwise Bochner kernel F (u) on [0, 1/2] for restricted 2-bases (11 terms; mpmath.iv
certifies F (u) ≥ +7.02 × 10−5 in 394 leaves, pointwise minimum ≈ 9.3 × 10−5 ). (b) Pointwise
Joint-Jensen dual Gt (y) on [0, 1] at t = 4109/5000 (mpmath.iv certifies Gt (y) ≤ −7.08 × 10−5
in 186 leaves, improving upon Yu (2009) and MPR (1969)). (c) Certified fractional reductions
(1 − t) × 100% below the trivial 1/h! counting ceiling across all six regimes (h = 2, 3, 4, unrestricted
vs. restricted).
Dividing both sides by |Anm |h yields
h

µnm [0, x]

=

|Anm ∩ [0, ⌊xnm ⌋]|h
gh (⌊xnm ⌋)h ⌊xnm ⌋
nm
≥
·
·
.
h
|Anm |
⌊xnm ⌋
nm
|Anm |h

Taking lim inf m→∞ on the right-hand side and lim supm→∞ on the left-hand side (using Portmanteau’s upper semicontinuity lim supm µnm ([0, x]) ≤ µ([0, x]) for the closed interval [0, x]), the
unknown asymptotic constant ch = lim inf n→∞ gh (n)h /n cancels identically:
h

µ [0, x]

≥ ch · x ·

1
= x,
ch

proving µ([0, x]) ≥ x1/h . For any r > 0, integration by parts (layer-cake representation) yields
Mr (µ) =
≤

Z 1
0

Z 1

ur dµ(u) =
r−1

rx
0

Z 1

1−x

0

rxr−1 1 − µ([0, x]) dx


1/h 

dx = 1 −

r
1
=
.
r + 1/h
hr + 1

Remark 4.1. The discrete cancellation step c · pn ≤ kLh q and k h ≤ cn =⇒ pk h ≤ kLh q is formally
verifiedR in Lean 4.36.0 (self_similarity_cancellation).
Notice that for h = 2, (2) immediately
R
forces 01 u dµ(u) ≤ 1/3 and 01 u2 dµ(u) ≤ 1/5 for every extremal limit measure of Erdős Problem
#791!

4.2

Proof of the Single-Kernel Obstruction (Proposition 1.5)

Proof of Proposition R1.5. Suppose w : [0, 2] →
R is any nonnegative continuous weight, and test
R 1 ≥0
2
the linear constraint 0 w(y) d(µ ∗ µ)(y) ≥ t 0 w(y) dy on the Dirac measure µ = δx0 (x0 ∈ [0, 1]),
which satisfies µ ∗ µ = δ2x0 . Because maxx0 ∈[0,1] w(2x0 ) = maxy∈[0,2] w(y) ≥ maxy∈[0,1] w(y) ≥
R1
R2
R1
0 w(y) dy, choosing x0 to maximize w(2x0 ) forces 0 w d(µ ∗ µ) ≥ 0 w(y) dy, so no single
nonnegative sum-weight
inequality can contradict any t ≤ 1 (c ≥ 2). Similarly, for the Laplace
R 1 −sx
transform Lµ (s) = 0 e
dµ(x) (s ≥ 0), the Dirac mass µ = δ0 achieves Lδ0 (s)2 = 1 ≥ (1−e−s )/s
for every s > 0, stalling every pure Laplace moment relaxation at t = 1 (c = 2).
11


Remark 4.2 (Role of sub-harmonic non-integer π-frequencies). When test frequencies are
restricted to integer multiples θm = mπ (m ∈ Z≥1 ), the uniform Fourier transform u(mπ) =
(−1)m −1
vanishes for all even m and is purely imaginary for all odd m. In contrast, our certified
imπ
59
3
17
rational frequencies in Table 3 include sub-harmonic multiples such as θ = 11
20 π, 40 π, 2 π, 10 π,
where Re(u(θ)) = sin(θ)/θ ̸= 0, allowing nontrivial real-part phase components pk ̸= 0 (e.g.,
p = −132097/500000 at θ = 32 π) that drive t down to 1121/1250 = 0.8968 (n/k 2 ≤ 0.4484 < 0.45).

5

Three-Layer Independent Machine Verification

To eliminate any reliance on a single numerical implementation and to keep the scope of every
formalization layer completely transparent, we audit the proof across three independent layers (all
archived at https://github.com/lluiseriksson/erdos791-fourier-bochner-hbases):
Lemma 5.1 (Soundness of the Taylor-midpoint and Mean-Value Form enclosures). Let I =
[m − r, m + r] be any closed sub-interval with midpoint m and half-width r > 0.
−
− 2
+ 2
1. For F (u) = a0 + j∈J+ a+
j∈J+ aj θj + k∈J− ak θk ,
j cos(θj u)− k∈J− ak cos(θk u) and M2 :=
′′
we have |F (u)| ≤ M2 globally, so Taylor’s theorem with Lagrange remainder implies

P

P

P

min F (u) ≥ F (m) − |F ′ (m)| r −
u∈I

P

1
M2 r 2 .
2

(h)

2. For Gt (y) on I, each term y 7→ |Zθ,t (y)| is globally(1 − t)|θ|-Lipschitz (and smooth on I with
derivative (1 − t)θ −(Re Z) sin(θy) + (Im Z) cos(θy) /|Zθ,t (y)| whenever miny∈I
|Zθ,t (y)| > 0),

while each projection term has derivative (1 − t)θ −pk sin(θy) + qk cos(θy) . By the Mean
(h)

Value Theorem, if [Dlo , Dhi ] encloses (Gt )′ (y) over I, then
(h)

(h)

max Gt (y) ≤ Gt (m) + max |Dlo |, |Dhi | r.


y∈I

− 2
2
Proof. Immediate from |F ′′ (u)| = − j a+
k ak θk cos(θk u) ≤ M2 and the Mean
j θj cos(θj u) +
Value Theorem for Lipschitz continuous functions on I. (For direct independent replication,
Certificate 1 has explicit derivative constants M2 < 200 and global Lipschitz bound LG =
(1 − t)Wθ < 1.62, while Certificate 2 has M2 < 104 and LG < 2.10; hence even a uniform grid with
spacing ≤ 2 × 10−5 suffices to certify both certificates with any standard interval library.)

P

P

1. Algebraic core and phase discs in choice-free Init-only Lean 4.36.0 (59 theorems;
zero sorryAx, zero Classical.choice, zero ofReduceBool). Compiled under strict warningsas-errors with zero external dependencies (no Mathlib), this library verifies all algebraic,
combinatorial, and finite rational ingredients (it does not re-implement the continuum
trigonometric bisection of F and Gt , which is independently verified by Layers 2 and 3 below):
• BochnerAndJensenAlgebra.lean (17 theorems): exact discrete Bochner identity for
arbitrary finite lists of 2D phasors, complex-square norm identity, 2D Lagrange and
Cauchy–Schwarz inequalities, exact phase-projection bound, arbitrary-length discrete
Minkowski triangle inequality, and exact SOS proofs of the h = 3, 4 Young tangents and
concave chords (Lemma 3.3).
• FiniteNCounting.lean (15 theorems): exact ordered-pair trichotomy r2ord (s) = 2r2< (s) +
r2= (s), finite-n total representation bound (Lemma 2.1), repeated-tuple bounds for h = 2, 3,
the 4-line self-similarity cancellation law, and linear contradiction closure.
• RationalEnclosures.lean (20 theorems): soundness of interval addition, subtraction,
negation, positive scaling, squaring, midpoint enclosure, alternating-series bracketing, adaptive dyadic bisection, and exact cross-multiplied world-record inequalities (1121/2500 <
9/20, < 45504/100000, < 4585/10000; 4109/10000 < 419822/1000000 < 424346/1000000;
and h = 3, 4 gains).
12


Table 2: Wide-margin continuum certification diagnostics from the independent 30-digit directedrounding mpmath.iv verifier (Layer 2), together with the resulting explicit finite-n thresholds
N0 of Theorems 3.1 and 3.4. Every certificate is independently cross-checked by the zero-float
scaled-integer verifier (Layer 3).
Certificate
unres_h2 (#791)
res_h2 (Res. h = 2)
unres_h3 (h = 3)
res_h3 (Res. h = 3)
unres_h4 (h = 4)
res_h4 (Res. h = 4)

[0, umax ] [0, ymax ] F -leaves G-leaves
[0, 1]
[0, 1/2]
[0, 1]
[0, 1/3]
[0, 1]
[0, 1/4]

[0, 2]
[0, 1]
[0, 3]
[0, 1]
[0, 4]
[0, 1]

583
394
319
78
185
70

364
186
276
224
187
218

Cert. min Flo

Cert. max Ghi

Certified N0

−5

−5

7.89 × 1010
2.46 × 1010
1.46 × 1016
1.62 × 1015
1.36 × 1022
3.25 × 1023

+5.016 × 10
+7.023 × 10−5
+1.535 × 10−4
+5.020 × 10−4
+1.170 × 10−4
+3.290 × 10−4

−5.016 × 10
−7.084 × 10−5
−1.616 × 10−4
−5.024 × 10−4
−4.302 × 10−4
−3.227 × 10−4

• CertificatePhases.lean (7 theorems): kernel-decided (by decide) exact rational veri2
fication of all 38 phase-norm disc inequalities p2k + qk2 ≤ (a−
k ) across all six certificates.
2. Independent continuum certification via established mpmath.iv interval arithmetic
(verify_mpmath_iv.py). Using the standard directed-rounding interval arithmetic library
mpmath.iv at 30 decimal digits (100-bit precision) with zero shared code from Layer 3, this
verifier applies Lemma 5.1 over adaptive dyadic covers of [0, umax ] and [0, ymax ] to certify
wide strict margins (≥ +5.01 × 10−5 / ≤ −5.01 × 10−5 for Erdős #791; ≥ +7.02 × 10−5 /
≤ −7.08 × 10−5 for restricted 2-bases; and 1.1 × 10−4 to 5.0 × 10−4 for h = 3, 4) in only
70–583 leaves per domain (Table 2; report SHA-256 prefix 40139593c16efacf).
3. Cross-check via AST-audited zero-float scaled-integer verifier (verify_additive_
bases.py). Independently re-verifies all six certificates using pure arbitrary-precision integer
arithmetic at fixed-point scale S = 1015 with outward-rounded integer division, Machinformula π bracketing, alternating Taylor enclosures of cos and sin, and math.isqrt upper
bounds, self-auditing its Python AST for zero float literals, zero float() calls, and zero
ast.Div nodes (12,138 continuum leaf assertions, 5 exact world-record comparisons, and 179
finite-n discrete checks including Mrose’s t = 2 basis of [0, 75], totaling 12,322 exact assertions;
report SHA-256 prefix 6f0280b6ed5f8bee).

6

Discussion and Open Problems

Our results cross below 0.45 on Erdős Problem #791 (1121/2500 = 0.4484) and improve the
restricted 2-basis record to 4109/10000 = 0.4109, while leaving several compelling frontier questions
open:
1. Coupling the Self-Similarity Law into Joint-Jensen duality: Theorem 1.4 forces µ([0, x]) ≥ x1/h
for every extremal limit measure, which imposes linear moment constraints on µ (not merely
on µ ∗ µ). Incorporating µ([0, x]) ≥ x1/h directly into a coupled bilinear/SOS relaxation could
plausibly push the Erdős #791 lower bound above 2.28 (n/k 2 < 0.439).
2. Higher-order bases h ≥ 5: Extending Lemma 3.3 via rational h-th-power Young tangents
2
2
2
−(h−2) z h ) applies verbatim to every h ≥ 5,
(z 2 ≤ hρh−2
z h + h−2
h ρ ) and concave chords (z ≥ µ
and promises substantial improvements on the asymptotic postage stamp problem for large h.
3. Closing the gap to Kohonen’s 85/294 ≈ 0.2891: The remaining interval [0.2891, 0.4484]
for Erdős #791 (equivalently c ∈ [2.2301, 3.4588]) invites both higher-degree polynomial
sum-of-squares duals and new multi-layer constructive bases on the lower-bound side.

13


A

Complete Exact Rational Certificates

For complete mathematical self-containment, Tables 3–8 list every exact rational parameter of all
six certificates verified in Theorems 1.1–1.3. Frequencies are given as rational multiples m = θ/π (so
θ = mπ). Under the explicit 2D inner-product convention
of Theorems 3.1 and 3.4, each negative

term contributes −γk pk Re(Zθk ,t (y)) + qk Im(Zθk ,t (y)) (with γk = 1 for h = 2). As an immediate
hand sanity check at u = 0 and y = 0, Certificate 1 gives F (0) = 105/1000000 = +1.05 × 10−4 > 0
and Gt (0) ≈ −0.0539 < 0, while Certificate 2 gives F (0) = 96/1000000 = +9.6 × 10−5 > 0
2
and Gt (0) ≈ −9.9 × 10−5 < 0. In every row, p2k + qk2 ≤ (a−
k ) holds exactly over Q (verified by
CertificatePhases.lean).
Table 3: Certificate 1 (unres_h2, Erdős Problem #791): h = 2, unrestricted, t =
1121/1250 = 0.8968, a0 = 132659/1000000, proving lim sup n(2, k)/k 2 ≤ 1121/2500 = 0.4484 and
lim inf g2 (n)2 /n ≥ 2500/1121 > 2.230151.
Negative terms a−
and phases (pk , qk ) (10 terms)
k

Positive terms a+
j (7 terms)
θj /π

a+
j

ρj

θk /π

a−
k

pk

qk

17/10
9/4
47/12
71/12
95/12
10
71/6

288837/500000
569/50000
1561/10000
78657/1000000
32329/1000000
9721/1000000
793/500000

1
1
1
1
1
1
1

11/20
59/40
3/2
3
19/6
59/12
83/12
7
9
133/12

103497/1000000
59839/1000000
475537/1000000
71003/500000
32123/1000000
13931/125000
5547/125000
4309/500000
17977/1000000
229/50000

23/400
−8311/250000
−132097/500000
27703/1000000
0
32351/1000000
16981/1000000
1681/1000000
2751/1000000
0

43027/500000
24877/500000
197697/500000
139277/1000000
32123/1000000
13331/125000
20499/500000
2113/250000
17743/1000000
229/50000

Table 4: Certificate 2 (res_h2, Restricted 2-bases): h = 2, restricted, t = 4109/5000 = 0.8218,
a0 = 277973/1000000, proving lim sup n∗ (2, k)/k 2 ≤ 4109/10000 = 0.4109 and lim inf g2∗ (n)2 /n ≥
10000/4109 > 2.433682.
Positive terms a+
j (6 terms)

Negative terms a−
and phases (pk , qk ) (5 terms)
k

θj /π

a+
j

ρj

θk /π

a−
k

pk

qk

19/10
39/20
15/4
37/6
10
41/3

76903/500000
368053/1000000
18403/100000
3779/250000
257/250000
9/100000

1
1
1
1
1
1

1
57/20
5
17/2
12

281363/500000
189739/500000
13791/250000
93/40000
307/1000000

0
17697/200000
0
1643/1000000
153/500000

22509/40000
184283/500000
13791/250000
1643/1000000
0

Table 5: Certificate 3 (unres_h3, Unrestricted 3-bases): h = 3, unrestricted, t =
1821/2000 = 0.9105, a0 = 99563/500000, proving lim sup n(3, k)/k 3 ≤ 607/4000 = 0.151750
and lim inf g3 (n)3 /n ≥ 4000/607 > 6.589785.
Positive terms a+
j (8 terms)

Negative terms a−
, phases (pk , qk ), and chords µk (7 terms)
k

θj /π

a+
j

ρj

θk /π

a−
k

pk

qk

µk

15/8
31/8
4
6
49/8
8
25/3
10

473293/1000000
12207/250000
8551/50000
5021/500000
71639/1000000
1593/250000
17911/1000000
2059/1000000

1/2
1/2
1/2
1/2
1/2
1/2
1/2
1/2

9/8
23/8
3
39/8
5
7
9

50029/100000
2141/15625
6467/40000
86059/1000000
13187/250000
4957/100000
6317/500000

−142017/1000000
1591/40000
31541/1000000
32933/1000000
1029/100000
5723/1000000
77/31250

479551/1000000
131123/1000000
19821/125000
19877/250000
25867/500000
24601/500000
12391/1000000

843/1000
661/1000
329/500
74/125
74/125
279/500
537/1000

14


Table 6: Certificate 4 (res_h3, Restricted 3-bases): h = 3, restricted, t = 92/125 = 0.736,
a0 = −1037353/500000, proving lim sup n∗ (3, k)/k 3 ≤ 46/375 ≈ 0.122667 and lim inf g3∗ (n)3 /n ≥
375/46 > 8.152173.
Positive terms a+
j (3 terms)

Negative terms a−
, phases (pk , qk ), and chords µk (4 terms)
k

θj /π

a+
j

ρj

θk /π

a−
k

pk

qk

µk

7/6
6
23/2

2614287/1000000
84547/200000
41129/1000000

7/8
2/3
2/3

10/3
4
49/6
9

39931/100000
8589/20000
6661/62500
12933/200000

−199441/1000000
429449/1000000
−102833/1000000
0

172721/500000
0
−13777/500000
12933/200000

729/1000
643/1000
131/200
683/1000

Table 7: Certificate 5 (unres_h4, Unrestricted 4-bases): h = 4, unrestricted, t =
1843/2000 = 0.9215, a0 = 108419/500000, proving lim sup n(4, k)/k 4 ≤ 1843/48000 ≈ 0.038396
and lim inf g4 (n)4 /n ≥ 48000/1843 > 26.044492.
Positive terms a+
j (7 terms)

Negative terms a−
, phases (pk , qk ), and chords µk (7 terms)
k

θj /π

a+
j

ρj

θk /π

a−
k

pk

qk

µk

15/8
2
4
49/8
8
25/3
10

477991/1000000
5113/250000
40401/200000
66973/1000000
2949/500000
4711/500000
177/125000

1/3
1/3
1/3
1/3
1/3
1/3
1/3

9/8
23/8
25/8
5
57/8
9
28/3

267827/500000
213847/1000000
86041/1000000
1531/12500
4523/125000
749/500000
537/125000

−209/2000
15519/250000
0
3251/250000
−2523/1000000
73/500000
−109/40000

525361/1000000
102319/500000
86041/1000000
121741/1000000
36059/1000000
149/100000
83/25000

77/100
529/1000
257/500
111/250
401/1000
381/1000
183/500

Table 8: Certificate 6 (res_h4, Restricted 4-bases): h = 4, restricted, t = 79/125 = 0.632,
a0 = −2101389/500000, proving lim sup n∗ (4, k)/k 4 ≤ 79/3000 ≈ 0.026333 and lim inf g4∗ (n)4 /n ≥
3000/79 > 37.974683.
Positive terms a+
j (2 terms)

Negative terms a−
, phases (pk , qk ), and chords µk (5 terms)
k

θj /π

a+
j

ρj

θk /π

a−
k

pk

qk

µk

7/6
8

4881301/1000000
80533/250000

4/5
2/3

25/6
13/3
6
23/2
71/6

31693/100000
254007/500000
65603/1000000
54553/1000000
549/10000

−152901/500000
439481/1000000
65603/1000000
−19287/500000
13243/250000

−81939/1000000
50747/200000
0
1543/40000
−14193/1000000

157/250
129/200
76/125
157/250
123/200

15


References
[1] S. M. Alzahrani, The Upper Bound of Finite Additive 2-Bases, Master’s Thesis, Kent State
University, 2016.
[2] P. Erdős and R. L. Graham, Old and New Problems and Results in Combinatorial Number
Theory, Monographies de L’Enseignement Mathématique, No. 28, Université de Genève, 1980.
(Tracked as Erdős Problem #791 at https://www.erdosproblems.com/791.)
[3] W. Klotz, Extremalbasen mit fester Elementeanzahl, J. Reine Angew. Math. 237 (1969),
194–220.
[4] J. Kohonen, An improved lower bound for finite additive 2-bases, J. Number Theory 174
(2017), 518–524.
[5] L. Moser, On the representation of 1, 2, . . . , n by sums, Acta Arith. 6 (1960), 11–13.
[6] L. Moser, J. R. Pounder, and J. Riddell, On the cardinality of h-bases for n, J. London Math.
Soc. 44 (1969), 397–407.
[7] A. Mrose, Untere Schranken für die Reichweiten von Extremalbasen fester Ordnung, Abh.
Math. Sem. Univ. Hamburg 48 (1979), 118–124.
[8] H. Rohrbach, Ein Beitrag zur additiven Zahlentheorie, Math. Z. 42 (1937), 1–30.
[9] G. Yu, Upper bounds for finite additive 2-bases, Proc. Amer. Math. Soc. 137 (2009), no. 1,
11–18.
[10] G. Yu, A new upper bound for finite additive h-bases, J. Number Theory 156 (2015), 95–104.

16
